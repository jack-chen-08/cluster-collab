# 社群朋友圈文案 Schema（ops.community_copy.v1）

会员空间平台运营辅助模块的文案输出契约：把 AI 生成的短 / 中 / 长三档文案、提醒节点、建议发布时段
固化成一份可被校验的 JSON Schema（draft 2020-12），并配套注册表、语义校验器、mock 复核队列与 HTTP 接口。

> 本仓库全部样例、字段值、机构与人名均为虚构，不包含任何真实个人信息或企业信息。

## 目录

| 路径 | 说明 |
| --- | --- |
| `schemas/ops/community_copy.v1.json` | 交付的 JSON Schema（draft 2020-12，版本 1.0.0，状态 draft） |
| `community_copy/schemas/community_copy.v1.json` | 包内同一份 Schema 的副本（离线安装时使用，测试保证与上面字节一致） |
| `community_copy/registry.py` | Schema 注册表：id、版本、状态、文件路径、sha256 摘要 |
| `community_copy/validator.py` | 语义校验：Schema 校验 + R-101 ~ R-110 规则，输出结构化 issues |
| `community_copy/pipeline.py` | 校验通过只投递到复核队列（mock），无外发通道 |
| `community_copy/api.py` | FastAPI 应用：查 Schema、校验、入队 |
| `community_copy/converter.py` | 把运营草稿 Markdown 转成 payload（缺档位直接报错，不补空） |
| `community_copy/cli.py` | 批量校验样例并打印结果表 |
| `samples/community_copy_v1/` | 5 份合法 + 5 份非法虚构样例 |
| `docs/schema-fields.md` | 字段说明表（含“只供员工参考、不得自动发送”的边界说明） |
| `docs/checks/` | 验收对照、测试输出、HTTP 端到端日志、变异测试日志 |

## 安装

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -e .
```

需要 Python 3.11 及以上。核心依赖：`jsonschema`、`fastapi`、`uvicorn`。

## 运行

```bash
# 启动 HTTP 接口
uvicorn community_copy.api:app --host 127.0.0.1 --port 8000

# 批量校验 10 份样例，打印 SAMPLE/EXPECT/VALID/RESULT/RULES 表
python -m community_copy.cli samples/community_copy_v1
```

HTTP 路由：

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/healthz` | 存活探针 |
| GET | `/api/v1/schemas/ops.community_copy.v1` | 取注册表条目与 Schema 原文 |
| GET | `/api/v1/schemas` | 列出已登记 Schema |
| POST | `/api/v1/ops/community-copy/validate` | 校验 payload，返回 valid 与 issues |
| POST | `/api/v1/ops/community-copy/enqueue` | 校验通过才进 mock 复核队列，否则 422 |

## 测试

```bash
python -m pytest                     # 73 个用例：AC 单元用例 + 集成用例 + Schema 契约用例 + 端到端用例
python scripts/check_acceptance.py   # 逐条 AC 汇总，输出 json 与日志
python scripts/e2e_http.py           # 真起 uvicorn 子进程，用 httpx 打接口
python scripts/mutation_check.py     # 变异测试：故意改坏 Schema/实现，验证用例会变红
python scripts/parallel_check.py     # 多线程并发：校验结果与串行一致、入队从不 auto_sent
python scripts/collect_evidence.py   # 上面几条全部重跑一遍，把输出写进 docs/checks/*.log
```

结果落在 `docs/checks/`，其中 `acceptance.md` 是 AC 逐条对照表。

## 契约速览

- 顶层 `variants` / `reminders` / `suggested_slots` 必填，`lint_issues` 可选，所有对象 `additionalProperties=false`。
- `variants.short` ≤ 60、`medium` ≤ 150、`long` ≤ 300 个 Unicode 码位，三者都必须给。
- `reminders` 3~4 条，`day` 只能取 T-3 / T-1 / T-0 / T+1 且不能重复，`suggested_time` 必须是 HH:MM，`text` ≤ 80 字。
- `suggested_slots` 1~4 条，`channel` 取 社群 / 朋友圈，`day` 形如 T-2 或 T+3，`time` 必须是 HH:MM。
- `suggested_time` 与 `suggested_slots` 只供员工参考排期，任何模块都不得据此自动发送。

## 对接点（依赖工单 S5-GW：模型网关与 AI 复核队列）

本单不实现模型网关与真实复核队列，用 `community_copy/pipeline.MockReviewQueue` 顶替，正式联调时的替换点：

1. `MockReviewQueue.submit(payload, *, schema_id)` → 换成调用 S5-GW 复核入队接口，返回真实 task id。
2. `EnqueueReceipt` 的 `state` 字段直接沿用复核队列的状态机（pending_review 等），`auto_sent` 恒为 false。
3. 网关若回传改写后的文案，需重新走 `validate()`；校验失败不得回退为“直接外发”。
4. 网关密钥只从环境变量读取（例如 `S5GW_API_KEY`），不进仓库、不写日志。

## 数据边界

- 样例全虚构；`scripts/gen_samples.py` 可重新生成，字段 `_sample` / `_expect` / `_why` 是样例自述，校验前会被剔除。
- 校验器显式拒绝金额类字段（R-110），AI 不计算金额。
- 平台统一技术栈中的 SQLAlchemy / Alembic / PostgreSQL 16 本单未使用：本单只做 Schema 校验与队列入队，
  不落业务表；如后续需要持久化复核记录，再按平台约定补表与迁移。

## 许可

内部交付件，仅用于本单验收。
