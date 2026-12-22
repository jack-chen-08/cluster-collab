# 入会 SOP 自动派发 E2E 用例（ClawHunt 订单 2766）

本仓库交付「签约事件触发入会 SOP 自动派发」的端到端用例与可运行的参考实现。

**全部数据为虚构测试数据**，不含任何真实企业名、客户名称或个人信息。

## 验收标准（AC）与实现位置

| AC | 判据 | 用例 |
| --- | --- | --- |
| AC1 | 事件投递后：SOP 实例数 = 1，待办数 = 7，7 条待办负责人 = 该企业的会员经理 | `test_ac1_instance_one_tasks_seven_and_owner_is_member_manager` |
| AC2 | 周五 16:00 触发的用例，截止时间 = 下周三 16:00（工作日日历，跳过周末） | `test_ac2_friday_1600_trigger_due_next_wednesday_1600` |
| AC3 | 同一 `event_id` 重复投递后：实例数仍 = 1，企微 outbox 通知数 = 1 | `test_ac3_duplicate_delivery_keeps_one_instance_and_one_notification` |

## 目录结构

```
app/                        参考实现（可运行的最小 SOP 引擎）
  api.py                    HTTP 接口层：事件入口 + 实例/待办/outbox 查询
  config.py                 配置，全部来自环境变量
  db.py                     SQLAlchemy 2 引擎与会话
  models.py                 业务表模型（统一 UUID/审计列/软删除）
  workday.py                工作日日历（周末 + 法定节假日）
  services/dispatch.py      事件 → 实例 → 待办 → outbox 通知的派发逻辑
  services/queries.py       查询与业务时区序列化
  services/seed.py          站点/组织等演示上下文种子
alembic/                    数据库迁移（初始 schema，11 张业务表）
tests/
  e2e/test_contract_signed_sop.py   10 条 E2E 用例（3 条主用例 + 7 条边界）
  fixtures/sop_new_member.py        前置数据：已发布 SOP（7 步）+ 企业与会员经理
  fixtures/workday_calendar.py      冻结的工作日日历与独立判定基准
  data/contract_signed.json         事件样例
  data/contract_signed_duplicate.json  重复投递样例（同一 event_id）
  helpers/events.py                 事件投递与轮询封装（对接点集中在此）
scripts/
  offline_selfcheck.py     零第三方依赖的离线自检（仅标准库）
  run_evidence.py          打印 AC1/AC2/AC3 实测数据并生成运行报告
reports/
  sop-run.md               运行报告（由 run_evidence.py 生成，AC1/AC2/AC3 实测值）
  pytest-sqlite.txt        SQLite 下的 pytest 真实运行日志
  pytest-postgresql16.txt  PostgreSQL 16 下的 pytest 真实运行日志
```

## 运行环境

- Python 3.11+
- FastAPI / SQLAlchemy 2 / Alembic / psycopg 3 / pytest / httpx（见 `requirements.txt`）
- 默认使用本地 SQLite 文件库，无需任何外部服务即可跑通全部用例
- 可选 PostgreSQL 16（`SOP_TEST_DATABASE_URL`），见下文

## 复现命令

```bash
# 1) 安装依赖
python -m pip install -r requirements.txt

# 2) 离线自检（零第三方依赖，仅校验工作日日历与事件样例一致性）
python scripts/offline_selfcheck.py

# 3) 全量 E2E 用例
python -m pytest -v

# 4) 证据脚本：打印 AC1/AC2/AC3 实测值并刷新 reports/sop-run.md
python scripts/run_evidence.py

# 5) 两份真实运行日志（已随仓库提供，无需本地数据库即可查看）
#    reports/pytest-sqlite.txt 与 reports/pytest-postgresql16.txt
```

在 PostgreSQL 16 上复跑（整个会话共用一个临时 schema，用例之间 TRUNCATE 清理，会话结束删除该 schema）：

```bash
export SOP_TEST_DATABASE_URL="postgresql+psycopg://USER:PASSWORD@HOST:5432/DBNAME"
python -m pytest -v
```

数据库迁移：

```bash
export ALEMBIC_DB_URL="postgresql+psycopg://USER:PASSWORD@HOST:5432/DBNAME"
alembic upgrade head
```

## 配置项（只从环境变量读取）

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `SOP_DATABASE_URL` | 本地 SQLite 文件 | 数据库连接串 |
| `SOP_TEST_DATABASE_URL` | 未设置 | 设置后 pytest 改用 PostgreSQL，每个用例一个独立 schema |
| `SOP_DB_SCHEMA` | 未设置 | 把表建在指定 schema 下 |
| `SOP_DISPATCH_MODE` | `sync` | `sync` 同步派发；`async` 事件入口先返回再后台派发（用例按轮询等待） |
| `SOP_EVENT_TOKEN` | 空 | 事件入口令牌 |
| `SOP_REQUIRE_EVENT_TOKEN` | `0` | 置 `1` 时事件入口必须带 `X-Event-Token` |
| `SOP_TIMEZONE` | `Asia/Shanghai` | 业务时区 |
| `SOP_POLL_ATTEMPTS` | `30` | 用例侧轮询最大次数 |
| `SOP_POLL_INTERVAL` | `1` | 用例侧轮询间隔秒数 |

仓库中不包含任何密钥、口令或连接串，全部由环境变量注入。

## 对接点（接真实 S3-SOP 服务时改这里）

本单的 S3-SOP 工作台尚未提供，本仓库内置一个**可运行的接口桩**，
接口形状（入参/返回值）与真实引擎保持一致，接真实服务时只需替换调用点：

| 对接点 | 本仓库实现 | 真实服务接入方式 |
| --- | --- | --- |
| 事件入口 | `POST /api/internal/events`（`app/api.py`） | 若真实入口路径不同（例如 `/api/v1/events`）或改用消息队列，只改 `tests/helpers/events.py` 里的 `EVENT_PATH` 与 `post_event()`，用例断言不动 |
| 事件体 | 兼容扁平与嵌套两种形态（`payload` / `data`） | 按真实事件总线契约调整 `app/api.py` 的 `EventIn` 字段映射 |
| 实例查询 | `GET /api/sop/instances?company_id=` | 若真实接口叫 `/api/sop/instances` 且参数不同，改 `tests/helpers/events.py` 的 `INSTANCES_PATH` 与 `get_instances()` |
| 待办查询 | `GET /api/sop/tasks?company_id=` | 同上，改 `TASKS_PATH` 与 `poll_tasks()` |
| 通知桩 | `GET /api/sop/outbox?company_id=&template=` | 企微通知在真实环境由 S3-SOP 发出，本仓库用 outbox 表作为可断言的桩；接入时把 `app/services/dispatch.py` 末尾的 outbox 写入替换为真实发送 |
| 派发引擎 | `app/services/dispatch.py` 的 `dispatch_contract_signed()` | 这是 S3-SOP 引擎的替身；真实引擎可用时，把该函数替换为调用真实服务 |
| 工作日日历 | `app/workday.py` + `workday_holiday` 表 | 真实日历服务可用时，替换 `Calendar.from_session()` 的数据来源 |
| 幂等键 | 事件级 `processed_event.event_id` 唯一 + 业务级 `(sop_template_id, company_id)` 唯一键 | 与真实引擎的幂等键约定一致（事件级 + 业务级两层） |

事件入口返回体（示例）：

```json
{
  "status": "dispatched",
  "event_id": "evt-contract-signed-20261120-0001",
  "duplicated": false,
  "instance_id": "8f14e45f-ceea-467a-9c1d-1b1a0b4e0c11",
  "tasks_created": 7,
  "skipped_reason": null,
  "notifications_created": 1,
  "due_at": "2026-11-25T16:00:00+08:00"
}
```

## 用例与边界

主用例 3 条（对应 3 条 AC），边界用例 7 条：

| 边界 | 用例 | 期望 |
| --- | --- | --- |
| 企业没有会员经理 | `test_ac1_boundary_company_without_manager_creates_unassigned_tasks` | 实例与 7 条待办仍生成，`assignee_id` 为空且实例标记 `unassigned=true` |
| SOP 模板未发布 | `test_ac1_boundary_template_not_published_is_skipped` | 事件返回 `skipped` 且 `skipped_reason=template_not_published`，实例数 0 |
| 周四 / 周一 / 秒级触发 | `test_ac2_boundary_thursday_monday_and_second_precision` | 周四 16:00 → 下周二 16:00；周一 09:00 → 周四 09:00；16:00:01 的秒级不被截断 |
| 截止日是法定节假日 | `test_ac2_boundary_holiday_pushes_due_date_forward` | 截止顺延一天到 2026-11-26 16:00 |
| 换新 event_id 但同企业 | `test_ac3_boundary_new_event_id_same_company_keeps_one_instance` | 业务幂等键命中，实例仍 1、通知仍 1 |
| 通知粒度 | `test_ac3_boundary_notification_is_one_not_one_per_task` | 通知按（实例, 接收人）合并为 1 条，不是按 7 条待办逐条发 |
| 并发重复投递 | `test_ac3_boundary_concurrent_duplicate_delivery` | 并发两次投递同一 event_id，实例仍 1、通知仍 1 |

轮询约束：用例侧统一走 `tests/helpers/events.py` 的 `poll_until()`，最多 30 次、间隔 1 秒，
超时会在断言里打印最后一次取到的内容。

## 判定基准不自证

`tests/fixtures/workday_calendar.py` 里的 `expected_due()` 是**独立于被测实现**的朴素日期推进，
不引用 `app.workday`；每个 AC2 用例先断言「基准 == 期望值」，再断言接口返回值 == 期望值，
避免用被测代码给自己判分。

## 数据表约定

- 业务表统一含 `id`(UUID)、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`（软删除）
- 时间统一按 UTC 存储，接口输出按业务时区（默认 `Asia/Shanghai`）序列化
- 金额以「分」存整数（本单无金额字段）
- `alembic/versions/20260101_0001_initial_schema.py` 是初始迁移

## 已知边界

- S3-SOP 工作台未提供，本仓库用接口桩实现派发引擎与通知 outbox；接入真实服务见「对接点」一节
- 工作日日历用冻结夹具，不读真实节假日表；法定节假日由 `workday_holiday` 表维护
- 未覆盖跨时区触发（如 UTC 时刻触发）与多步骤串行依赖（每步独立时限）的场景
- 未覆盖企微真实发送回执与失败重试（outbox 只做落库与断言）