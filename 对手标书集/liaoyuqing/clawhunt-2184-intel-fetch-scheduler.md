# 情报抓取调度器（会员空间平台 · 情报简报模块）

定时扫描到期情报来源、按主机限速抓取、失败退避与健康判定的后端服务。Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16 / Redis。

调度器只调用注入进来的 `safe_fetch` 与 `robots` 判定，自身不发任何 HTTP 请求；真实实现放在 `app/adapters/http_fetch.py`，测试与集成时换成桩。

## 1. 目录

| 路径 | 内容 |
| --- | --- |
| `app/config.py` | 全部环境变量配置（前缀 `INTEL_`），仓库内不落任何连接串与口令 |
| `app/clock.py` | `Clock` 协议、`SystemClock` 与可推进的 `ManualClock`（时间模拟的基础） |
| `app/models.py` | `intel_sources` / `intel_fetch_runs` / `intel_source_notices` 三张表 |
| `app/ports.py` | `SafeFetch` 与 `RobotsJudge` 两个端口及返回类型 |
| `app/scheduler/policy.py` | 到期判定、退避阶梯、主机最小间隔、提取失败率 |
| `app/scheduler/gate.py` | `HostGate`：同一主机串行 + 请求间隔补足 |
| `app/scheduler/runner.py` | `BatchRunner`：单批次抓取、robots 判定、正文与链接提取、页数上限 |
| `app/scheduler/service.py` | 到期扫描、来源锁、执行批次、写批次记录、健康判定与提醒 |
| `app/scheduler/worker.py` | 队列消费者，全局并发由信号量控制 |
| `app/scheduler/loops.py` | 常驻循环：每 60 秒扫描一次 + worker 持续消费 |
| `app/cache/redis_bus.py` | 到期队列、来源锁、主机槽位、已见链接集合的 Redis 语义 |
| `app/api/routes.py` | 手动触发与批次历史接口、来源与提醒查询、运维接口 |
| `migrations/` | Alembic 迁移（初始版本 `067360bbe2d0`） |
| `scripts/run_ac_checks.py` | 逐条复跑五条验收标准并写出证据行 |
| `docs/checks/` | 实跑输出：单元/集成测试、验收证据 |

## 2. 安装

```bash
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt
```

运行需要的环境变量（<...> 表示需替换为实际地址与账号，按部署环境注入）：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `INTEL_DATABASE_URL` | 本地 SQLite 文件 | 生产用 `postgresql+asyncpg://<user>:<password>@<host>:5432/<db>` |
| `INTEL_REDIS_URL` | `redis://intel-cache:6379/0` | 包含口令时写在 URL 的用户信息段，不进仓库 |
| `INTEL_REDIS_KEY_PREFIX` | `intel` | 键前缀，便于多环境共用实例 |
| `INTEL_FETCH_CONCURRENCY` | `4` | 全局并发上限 |
| `INTEL_SCAN_INTERVAL_SECONDS` | `60` | 到期扫描周期 |
| `INTEL_BATCH_PAGE_LIMIT` | `100` | 单批次最多抓取的页面数 |
| `INTEL_LOCK_TTL_SECONDS` | `1800` | 来源锁超时（30 分钟） |
| `INTEL_MIN_HOST_INTERVAL_SECONDS` | `5.0` | 同主机请求间隔下限 |
| `INTEL_EMPTY_BATCH_THRESHOLD` | `3` | 连续空批次数阈值 |
| `INTEL_EXTRACTION_FAILURE_THRESHOLD` | `0.5` | 单批正文提取失败率阈值 |
| `INTEL_SCHEDULER_ENABLED` / `INTEL_WORKER_ENABLED` | `true` | 是否拉起常驻循环 |

## 3. 迁移

```bash
$env:INTEL_DATABASE_URL = 'postgresql+psycopg://<user>:<password>@<host>:5432/<db>'
python -m alembic upgrade head
```

如需把表放进独立 schema，额外设置 `INTEL_DATABASE_SCHEMA`，迁移会带上 `version_table_schema` 与 `search_path`，不会与同库其他对象的 `alembic_version` 冲突。

## 4. 启动

```bash
uvicorn app.asgi:app --host 0.0.0.0 --port 8000
```

`app/main.py` 的 `build_app()` 支持注入 `clock`、`safe_fetch`、`robots`、`redis_client`、`database`，测试里用 `start_background=False` 关掉常驻循环，也可以直接装配：

```python
from app.main import build_app
app = build_app(start_background=False)
```

## 5. 接口

| 方法与路径 | 说明 |
| --- | --- |
| `POST /api/intel/sources/{id}/runs` | 主管手动触发一个批次。成功 202 返回批次与队列长度；该来源已有批次在执行时 409，响应体 `detail.code = source_run_in_progress` 且带 `lock_ttl_seconds` |
| `GET /api/intel/sources/{id}/runs` | 批次历史，按 `created_at` 倒序，支持 `limit` / `offset` / `status` 过滤 |
| `GET /api/intel/sources` | 来源列表 |
| `GET /api/intel/sources/{id}` | 来源详情（含 `health_flag`、`next_run_at`、`consecutive_failures`） |
| `GET /api/intel/notices` | 工作台提醒（健康恶化时写给来源负责人） |
| `POST /api/intel/ops/scan` | 立刻跑一次到期扫描（运维用；常驻循环每 60 秒自动跑） |
| `POST /api/intel/ops/worker/drain` | 把当前队列消费到空 |
| `GET /healthz` | 进程存活检查 |

写接口需要主管身份头 `X-Supervisor`，缺失返回 403 `supervisor_required`。示例：

```bash
curl -X POST https://<host>/api/intel/sources/<source-uuid>/runs -H "X-Supervisor: editor_lead"
curl https://<host>/api/intel/sources/<source-uuid>/runs?limit=20
```

## 6. 调度规则

- **到期判定**：`status=active`、未软删除，且 `max(next_run_at, last_started_at + fetch_interval_minutes)` 已过。每分钟扫一次，逐个幂等入 Redis 队列（同一来源排队期间重复扫描只保留一份）。
- **来源锁**：`SET NX EX 1800`。执行结束（成功或异常）在 `finally` 里释放，队列里的 pending 标记一起清掉。重复触发直接 409。
- **主机限速**：`HostGate` 以主机为键，同一主机同时只允许一个请求，两次请求间隔取 `max(robots 的 Crawl-delay, INTEL_MIN_HOST_INTERVAL_SECONDS)`；不同主机互不阻塞。多进程部署时另有 Redis 主机槽位兜底。
- **全局并发**：`INTEL_FETCH_CONCURRENCY`（默认 4），由 worker 的信号量控制。
- **单批上限**：候选 = 入口页 + backlog，裁到 `INTEL_BATCH_PAGE_LIMIT`，超出部分记 `deferred_pages` 并留在 backlog 里给下一批。
- **失败退避**：连续失败第 1/2/3 次后分别推迟 1 / 4 / 24 小时，第 4 次起保持 24 小时；成功即清零 `consecutive_failures` 并按 `fetch_interval_minutes` 排下一次。
- **健康判定**：连续 3 个批次 0 条新链接，或单批正文提取失败率 ≥ 50%，`health_flag` 置 `needs_attention` 并写一条 `intel_source_notices` 给来源负责人；否则回到 `healthy`。

## 7. 测试

```bash
# 单元 + 时间模拟（默认，不需要外部中间件）
python -m pytest -q

# PostgreSQL 16 集成（迁移建表、真实约束、跨会话锁互斥）
$env:INTEL_TEST_PG_URL = 'postgresql+psycopg://<user>:<password>@<host>:5432/<db>'
$env:INTEL_TEST_PG_SCHEMA = '<隔离 schema>'; python -m pytest tests/test_pg16_integration.py -q

# 真实 Redis 集成（队列幂等、锁 TTL、409 语义）
$env:INTEL_TEST_REDIS_URL = 'redis://:<password>@<host>:6379/5'; python -m pytest tests/test_redis_live.py -q
```

没有设置对应环境变量时，这两组集成用例自动 skip，默认套件仍然全绿。时间模拟统一走 `ManualClock`：`clock.advance_hours(24)` 直接把虚拟时间推一天，没有任何真实 `sleep`。

逐条复跑验收标准：

```bash
python scripts/run_ac_checks.py
```

脚本会打印并写入 `docs/checks/ac-evidence.log`，每行是 `AC= | check= | expected= | actual= | evidence=`。

## 8. 对接点

| 对接对象 | 约定 |
| --- | --- |
| `app/ports.py::SafeFetch` | `async fetch(url, *, user_agent) -> FetchedPage`，`FetchedPage` 带 `status_code`、`text`、`ok`、`error_code`；真实实现 `HttpSafeFetch` 只在 `app/adapters/http_fetch.py` 内构造客户端 |
| `app/ports.py::RobotsJudge` | `async evaluate(url, *, user_agent) -> RobotsDecision`（`allowed`、`crawl_delay`） |
| 内容入库 | 本单只产出抓取结果与链接集合（Redis 去重集合 + `backlog_urls`），条目落库由情报简报的入库工单消费 `intel_fetch_runs` 与 backlog |
| 工作台提醒 | 通知写入 `intel_source_notices`，由工作台待办接口读取；本单不推送外部消息 |
| 会员空间平台身份 | 表已带 `org_id` / `site_id` / `created_by` / `updated_at` / `deleted_at`，接入平台统一软删除与审计约定 |

## 9. 已知限制

- 常驻循环按单进程设计；多副本时依赖 Redis 锁与主机槽位互斥，扫描本身是幂等入队，不会重复抓取。
- backlog 会随发现链接增长，超过 `INTEL_LINK_DISCOVERY_LIMIT` 截断；长期去重靠 Redis 集合，集合过期策略按部署需要另行配置。
- 真实抓取实现只做单页取回与 robots 判定，不负责渲染 JS 页面；需要渲染的来源应替换 `SafeFetch` 实现。
