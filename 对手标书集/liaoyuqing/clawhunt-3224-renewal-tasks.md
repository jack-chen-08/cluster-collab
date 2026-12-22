# 会员空间平台 · 租约续约待办生成（S2-SPACE-009）

每日任务扫描有效租约，对「距到期恰好 60 天」与「距到期恰好 30 天」的租约各生成一条续约待办：

- 指派：会员经理与招商顾问（两位 assignee），运营主管 cc；
- 幂等：同一 `(lease, node)` 只生成一条，重复运行与并发运行都不产生重复；
- 跳过：已续约、确认不续约、已终止、已过期、软删除的租约不生成；
- 待办先写入 outbox（与扫描同一事务），再由可插拔 dispatcher 投递到 SOP 待办模块。

## 技术栈与目录

Python 3.11 · FastAPI · SQLAlchemy 2 · Alembic · PostgreSQL 16 · psycopg 3。

```
app/
  config.py              环境变量配置（pydantic-settings）
  clock.py               可注入时钟（测试冻结时间）
  db.py                  引擎与会话
  models.py              space_leases / renewal_todo_outbox / renewal_job_runs
  services/renewal.py    纯函数规划 + 幂等落库 + 派发 + 跳过统计
  dispatch/              TodoDispatcher 接口与 mock / noop / sop_http 实现
  jobs/renewal_tasks.py  命令行入口（预演与正式运行）
  main.py                健康检查与手工触发端点
migrations/              Alembic 迁移（建表、索引、部分唯一索引）
tests/                   AC1 / AC2 / AC3 与 outbox 重试（真实 PostgreSQL 16）
scripts/                 offline_selfcheck.py（纯函数自检）、seed_demo.py（演示数据）
```

## 配置（全部通过环境变量）

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | 无（必填） | `postgresql+psycopg://<user>:<password>@<host>:<port>/<db>` |
| `RENEWAL_NODES` | `60,30` | 提前天数节点，逗号分隔，1–365 |
| `RENEWAL_WINDOW_DAYS` | `0` | 容差窗口，`0` 表示恰好当天；`2` 表示 58–62 天都算 60 天节点 |
| `RENEWAL_TIMEZONE` | `Asia/Shanghai` | 业务时区，用于「今天」与到期日比较 |
| `RENEWAL_LOCK_KEY` | `3224060300` | PostgreSQL advisory lock 键，串行化并发运行 |
| `RENEWAL_DISPATCHER` | `mock` | `mock` / `noop` / `sop_http` |
| `SOP_TODO_ENDPOINT` | 空 | `sop_http` 时的 SOP 待办接口地址 |
| `SOP_TIMEOUT_SECONDS` | `5` | SOP 调用超时 |
| `DISPATCH_BATCH_SIZE` | `200` | 单批派发条数 |
| `INTERNAL_API_TOKEN` | 空 | 设置后 HTTP 触发需带 `X-Internal-Token` |
| `LOG_LEVEL` | `INFO` | 日志级别 |
| `DATABASE_ECHO` | `false` | 打印 SQL |

## 数据模型与幂等机制

- `space_leases`：租约主数据，`org_id` / `site_id` 做多租户隔离，`expiry_date` 为到期日，`status` 取 `active` / `renewed` / `not_renewing` / `terminated` / `expired`，`deleted_at` 为软删除。
- `renewal_todo_outbox`：待办 outbox，保存 assignee / cc 快照、`status`（`pending` / `dispatched` / `failed`）、`attempts`、`last_error`、`external_todo_id` 与 `payload`。
- `renewal_job_runs`：每次运行的审计记录，含扫描数、创建数、跳过原因分布、派发数与耗时。

幂等由三层共同保证：

1. 事务开始即取 `pg_advisory_xact_lock(RENEWAL_LOCK_KEY)`，同库并发运行被串行化；
2. 部分唯一索引 `uq_renewal_todo_lease_node (lease_id, node_days) WHERE deleted_at IS NULL`；
3. `INSERT ... ON CONFLICT DO NOTHING ... RETURNING id`，冲突行不进入派发列表。

因此同一租约在 60 天节点与 30 天节点各有一条待办，重复运行或并发运行都不会增加。

## 跳过规则（按优先级）

软删除 → 已续约（`status = renewed` 或 `renewed_lease_id` 非空）→ 确认不续约 → 已终止 → 已过期 → 缺少会员经理或招商顾问 → 不在节点窗口内。

每条跳过原因按计数写入 `renewal_job_runs.skipped_by_reason`，便于对账。

## 运行

```bash
export DATABASE_URL='postgresql+psycopg://<user>:<password>@<host>:<port>/<db>'
python -m alembic upgrade head

# 只读预演：只打印将创建多少条，不写库
python -m app.jobs.renewal_tasks --as-of 2026-03-01 --json

# 正式运行：写 outbox 并派发（默认 mock dispatcher）
python -m app.jobs.renewal_tasks --run --as-of 2026-03-01

# 重投失败待办（最多 5 次）
python -m app.jobs.renewal_tasks --run --retry-pending
```

定时执行（部署目录自定）：`0 2 * * * cd <deploy-dir> && python -m app.jobs.renewal_tasks --run`。

也可以起 HTTP 服务手工触发：`uvicorn app.main:app`，然后 `POST /internal/renewal-tasks/run?as_of=2026-03-01`；设置 `INTERNAL_API_TOKEN` 后需带 `X-Internal-Token` 头。

## SOP 对接点

`app/dispatch/base.py` 定义接口 `TodoDispatcher.dispatch(TodoMessage) -> str`，返回 SOP 侧待办 id。生产实现 `HttpSopTodoDispatcher`：

- `POST SOP_TODO_ENDPOINT`，请求体为 `TodoMessage.as_payload()`：`dedupe_key`、`lease_id`、`org_id`、`site_id`、`node_days`、`title`、`due_date`、`assignees`（会员经理、招商顾问）、`cc`（运营主管）、`payload`；
- 请求头带 `Idempotency-Key: <lease_id>:<node_days>`，SOP 侧应以此去重，配合 outbox 的「至少一次」投递实现端到端 exactly-once；
- 响应体依次尝试 `id` / `todo_id` / `data.id` 作为 `external_todo_id`；
- 非 2xx 或超时抛 `DispatchError`，该行留在 outbox 标 `failed` 并记录 `last_error`，之后 `--retry-pending` 重投（`attempts < 5`）。

接入真实 SOP 只实现同一接口，并设置 `RENEWAL_DISPATCHER=sop_http`、`SOP_TODO_ENDPOINT`；测试用 `MockTodoDispatcher`（线程安全、按 dedupe_key 幂等、可注入失败）。

## 测试（真实 PostgreSQL 16，不使用 SQLite）

```bash
export TEST_DATABASE_URL='postgresql+psycopg://<user>:<password>@<host>:5433/<test_db>'
python -m pytest -q -s
```

- 测试启动先校验服务端版本以 `16` 开头，否则直接失败，避免在错误版本上给出假绿；
- 会话级先 `DROP TABLE ... CASCADE` 再 `alembic upgrade head` 建表，每个用例前清空三张业务表；
- 共 8 个用例，约 13–15 秒，逐条打印 `[evidence]` 行对应三条验收标准；
- 纯函数自检不需要数据库：`python scripts/offline_selfcheck.py`。

## 验收标准映射

| AC | 用例 | 证据行 | 机制 |
| --- | --- | --- | --- |
| AC1 冻结时间，60/30 天各一条待办 | `tests/test_ac1_nodes.py::test_nodes_60_and_30_generate_one_todo_each` | `ac1_nodes60_30=2 assigns=member_manager+leasing_advisor cc=ops_lead` | `FixedClock` 注入业务日期；`matched_nodes` 只匹配 60/30；断言两位 assignee 与 cc |
| AC1 容差可配 | `test_tolerance_window_accepts_near_day` | `ac1_tolerance window=2 days_out=58 created=1 node=60` | `RENEWAL_WINDOW_DAYS=2` 时 58 天归 60 天节点 |
| AC2 重复运行不重复 | `tests/test_ac2_idempotency.py::test_rerun_is_idempotent` | `ac2_rerun todos_before=2 todos_after=2 dup=0` | 唯一索引 + `ON CONFLICT DO NOTHING`，两次运行计数不变 |
| AC2 并发运行不重复 | `test_concurrent_runs_do_not_duplicate` | `ac2_concurrent runs=4 todos=2 sop_sends=2` | `pg_advisory_xact_lock` 串行化，SOP 只收到 2 条 |
| AC2 唯一索引有效 | `test_unique_index_rejects_duplicate` | `ac2_unique_index=... duplicate_insert=IntegrityError` | 直接重复插入触发 `IntegrityError` |
| AC3 已续约不生成 | `tests/test_ac3_skip.py::test_renewed_lease_is_skipped` | `ac3_renewed todo=0 skipped_reason=renewed` | 状态与 `renewed_lease_id` 双重判断 |
| AC3 其它终态跳过 | `test_other_terminal_states_are_skipped` | `ac3_skips=deleted:1,expired:1,not_renewing:1,renewed:2,terminated:1` | 按优先级跳过并计数 |
| outbox 失败重投 | `tests/test_outbox_dispatch.py` | `outbox_retry failed_first=1 retried_ok=1 attempts=2` | 派发失败留 `failed`，重投成功转 `dispatched` |

## 已知边界

- outbox 是「至少一次」投递，端到端 exactly-once 依赖 SOP 按 `Idempotency-Key` 去重；
- 扫描范围按 `min(节点) - 容差` 到 `max(节点) + 容差` 收窄，超大规模租约表建议按 `expiry_date` 分区；
- advisory lock 只在单库内有效，多实例部署时写侧是单写者，吞吐受此限制；
- 租约删除后以新 id 重建会被视为新租约（去重键基于 `lease_id`）；
- 未接入真实 SOP 环境，HTTP 客户端按接口契约实现并用 mock 覆盖，联调需替换 endpoint 与鉴权头；
- 仓库内所有租约与人员均为虚构演示数据。
