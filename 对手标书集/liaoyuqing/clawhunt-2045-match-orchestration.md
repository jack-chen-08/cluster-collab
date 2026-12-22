# 会员空间平台 · 匹配任务编排（S3-MATCH-028）

需求发布后立即为该需求生成会员推荐，落入 AI 复核队列，并由会员经理在复核队列里
采纳或驳回。全流程不调用任何对外发送接口（短信、订阅消息、企业微信）：推荐只做
内部提示，对外联系由员工在别的系统里自行完成。

- 一个发布事件 = 一个匹配批次
- 同一需求的批次并发唯一由数据库部分唯一索引保证
- 夜间任务每晚上限 200 条，超出的留到下一晚
- 推荐记录只存得分、因子明细与理由，不复制金额，不生成报价

## 技术栈

Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / pytest / import-linter。
默认落 SQLite 文件（本地开箱即用），设置 `DATABASE_URL` 后走 PostgreSQL 16，
两套方言共用同一套模型与迁移。

## 快速开始

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt

# 建表（SQLite 默认落在 var/match.db，可用 SQLITE_PATH 指定位置）
alembic upgrade head

# 启动服务
uvicorn app.main:app --port 8009
```

接口文档见 `/docs`。核心入口：

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | /api/items | 新建需求（草稿） |
| POST | /api/items/{id}/publish | 发布需求并立即触发匹配批次 |
| GET | /api/items/{id}/matches | 查看该需求的推荐 |
| POST | /api/match/runs | 手动重跑（同需求已有运行中批次时返回 409） |
| GET | /api/match/runs/{id} | 批次详情 |
| POST | /api/match/{id}/accept | 采纳推荐（其余 pending 置为 superseded） |
| POST | /api/match/{id}/reject | 驳回推荐 |
| POST | /api/ops/nightly-run | 触发夜间任务，返回处理数、失败数与剩余数 |
| GET | /api/reviews | 复核队列 |
| GET | /api/notifications | 站内通知 |

## 七步流水

1. 快照：冻结需求的品类、地区、金额区间与负责人，算 16 位指纹写入批次。
2. 召回：同 org、画像有效、品类有交集、金额区间真实重叠、排除黑名单与近 30 天
   被该需求拒绝过的会员、地区可解析。
3. 因子：品类覆盖 0.30、地域距离 0.20（500 公里线性衰减）、金额区间重叠 0.20、
   历史成交 0.20（对数缩放）、活跃度 0.10，全部归一化到 [0, 1]。
4. 排序：加权求和，取前 10 条且总分不低于 0.5，同分按会员代号稳定排序。
5. 理由：把因子得分写成固定格式的一句话，数字固定三位小数。
6. 一致性：用正则把理由里的分数读回来逐项比对，对不上就整批失败、不写库。
7. 落库：写推荐、写 L1 复核项、写站内通知，把需求推进为 matched。

## 并发唯一性

`match_run` 上有部分唯一索引：

```sql
CREATE UNIQUE INDEX uq_match_run_running_item
    ON match_run (source_item_id) WHERE status = 'running';
```

选它而不是 advisory lock 的理由：约束在数据库里，任何写入路径（接口、夜间任务、
运维脚本）都绕不过；只约束运行中的行，历史批次不受影响；SQLite 与 PostgreSQL 16
都支持；advisory lock 是会话级的，连接池复用下容易漏放锁，也无法跨方言复用。

## 夜间任务上限

- 当晚已产生的批次数从 `nightly_cap`（线上 200）里扣除，重试与补跑都不会超限；
- 同一需求 7 天内只被夜间任务跑一次，避免每晚重复处理同一批需求；
- 已采纳的需求不再进入候选；被驳回的会员 30 天内不再向该需求推荐。

## 零外联的双重保险

1. 结构层：`.importlinter` 的 forbidden 契约禁止 `app.match` 引用 `app.outbound`，
   分层契约禁止下层反向引用上层。
2. 运行期：`app.outbound` 只做计数并抛 `NotImplementedError`，测试用 mock 断言
   全流程调用次数为 0。

## 验收标准与用例对照

| 验收标准 | 证据 |
| --- | --- |
| 发布需求后生成 pending_review 推荐与复核项 | `tests/test_publish_e2e.py` 四个用例，端到端经 HTTP 接口 |
| 全流程对外发送调用次数为 0 | `tests/test_zero_outbound.py` + `tests/test_architecture_contracts.py` |
| 同一需求并发触发只产生一个批次 | `tests/test_concurrency_single_batch.py` 四个用例 |
| 夜间任务每晚上限 200 条 | `tests/test_nightly_cap.py` 两个用例 |

## 测试与静态检查

```bash
python -m pytest -q          # 20 个用例，默认 SQLite
lint-imports                 # 三条契约
```

改跑 PostgreSQL：把测试库连接串放进 `TEST_DATABASE_URL` 再执行同一条 pytest 命令。
Windows 终端如果出现中文乱码，设置 `PYTHONUTF8=1` 后重跑（import-linter 与 alembic
读取文件时依赖该设置）。

实测日志在 `docs/checks/`：SQLite 全量、PostgreSQL 全量、import-linter、Alembic 迁移、
运行环境版本。

## 目录结构

```
app/
  api/         HTTP 层：参数校验、事务边界、装配
  adapters/    S5-GW 复核队列与站内通知的本地桩
  match/       匹配引擎：快照、召回、因子、排序、理由、一致性、编排、夜间任务
  ports/       复核队列与站内通知的协议
  outbound/    对外发送通道（只有计数与显式失败）
  models.py    业务模型
  db.py        引擎与会话工厂
migrations/    Alembic 迁移
tests/         pytest 用例（数据全部虚构）
tools/         复核脚本：SQLite 结构导出、PG 结构重置与索引导出
docs/checks/   实测日志
```

## 已知边界

- 发布事件在接口内联执行消费者。生产环境建议改为 outbox + 独立消费者，语义不变：
  一个发布事件只对应一个批次。
- 复核队列（S5-GW）与站内通知当前是写本库的桩实现，替换为 HTTP 客户端即可，
  协议在 `app/ports` 已固定。
- 短信、订阅消息、企业微信只有初始失败实现，本需求不需要真实发送能力。
- 金额只做区间重叠比较，不参与任何加总、定价或报价；推荐出参不含金额字段。
- 夜间任务的上限按「晚」计，不处理跨时区场景：服务器与库均使用 UTC。
