# SOP 超时提醒与主管升级 · 时间旅行 E2E（ClawHunt 2765）

面向“待办 SOP 超时提醒 + 运营主管升级”的可复跑端到端验证工程。全部业务对象、人员、组织均为虚构测试数据。

- 技术栈：Python 3.11 · FastAPI 0.115 · SQLAlchemy 2.0 · Alembic 1.14 · PostgreSQL 16（SQLite 亦可）
- 测试栈：pytest 8.3 · pytest-asyncio · httpx ASGITransport · freezegun
- 无第三方消息中间件依赖：提醒只写 outbox 表，由下游消费者投递

## 1. 覆盖的需求

| 编号 | 验收标准（AC） | 落地位置 |
| --- | --- | --- |
| AC-1 | 即将超时与已超时提醒各 1 条，outbox 断言通过 | `app/reminders.py`、`tests/e2e/test_sop_timeout_escalation.py::TestAc1Reminders` |
| AC-2 | 同一阶段重复触发任务后，提醒数不增加 | `app/keys.py`、`app/reminders.py`、`tests/e2e/test_sop_timeout_escalation.py::TestAc2Idempotency` |
| AC-3 | 可控时钟接口在非测试环境返回 404 | `app/testclock.py`、`app/factory.py`、`tests/e2e/test_sop_timeout_escalation.py::TestAc3ClockIsolation` |

需求场景：一条 3 个工作日 SLA 的待办，时钟推进到 `deadline-4h` 触发提醒任务，应给负责人发“即将超时”；推进到 `deadline+1h` 再触发，待办应被标记逾期，并给运营主管发“已超时”升级提醒；同一阶段重复触发不得重复发送；恢复时钟并完成待办后，逾期标记保留且 `completed_at` 落库。

## 2. 目录结构

```
app/
  settings.py       环境变量配置（E2E_ENV / E2E_DATABASE_URL / 提醒窗口 / SLA 天数）
  workcal.py        工作日历：只跳过周六周日，保留时刻
  stages.py         阶段判定：overdue / about_to_expire / 无
  keys.py           outbox 幂等键 dedupe_key(stage, todo_id, schedule_version)
  clock.py          应用时钟（可注入固定值）
  models.py         org/site 隔离的 users、sop_todos、sop_outbox（唯一约束）
  reminders.py      提醒任务：扫描、判阶段、写 outbox、标记逾期
  api.py            SOP REST 接口（建单、改期、完成、触发任务、查 outbox）
  testclock.py      POST/GET /__test/clock，仅在 E2E_ENV=test 挂载
  factory.py        create_app：按环境决定是否挂测试时钟路由
  seed.py           固定 UUID 的虚构组织/站点/负责人/运营主管
alembic/            初始迁移（users / sop_todos / sop_outbox）
scripts/
  init_db.py        建表并打印方言与表清单
  offline_selfcheck.py  零依赖离线自检（工作日历、阶段、幂等键）
  ac_evidence.py    走真实 HTTP 逐条产出 AC 证据，写 docs/checks/ac-states.log
  live_env_check.py 起两个真实进程验证时钟路由 404/200 隔离
tests/
  support.py        固定时钟基准与 ASGI 客户端
  fixtures/clock.py 可控时钟夹具 + freezegun 兜底
  fixtures/seed_todo.py  SOP 接口客户端封装
  e2e/test_sop_timeout_escalation.py  AC-1..AC-3 与 freezegun 兜底
  unit/             纯函数与 outbox 唯一约束单测
reports/            真实运行日志（pytest / alembic / 自检 / 404 隔离）
docs/checks/        机器可读 AC 证据
```

## 3. 快速开始

```bash
python -m venv .venv
. .venv/Scripts/activate        # Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt

# 全量测试（默认 SQLite，单测 + E2E 共 20 条）
python -m pytest -q

# 零依赖离线自检
python scripts/offline_selfcheck.py

# 逐条 AC 证据（真实 HTTP 调用，输出 docs/checks/ac-states.log）
python scripts/ac_evidence.py
```

### 在 PostgreSQL 16 上跑同一套用例

```bash
export E2E_DATABASE_URL='postgresql+psycopg://<user>:<password>@<host>:5432/<db>'
python -m alembic upgrade head
python -m pytest -q                                   # SQLite 用
export E2E_TEST_DATABASE_URL="$E2E_DATABASE_URL"       # 让夹具改用 PG
python -m pytest -q
```

`conftest.py` 的 `db_engine` 夹具默认用临时 SQLite 文件；设置 `E2E_TEST_DATABASE_URL` 后改为在该库上 `drop_all/create_all`，因此同一套 E2E 可以在 PG16 上复跑。

### 启动服务

```bash
export E2E_ENV=dev
python -m uvicorn app.main:app --host <bind-host> --port <port>
curl http://<bind-host>:<port>/healthz
```

## 4. 环境变量

| 变量 | 作用 | 默认 |
| --- | --- | --- |
| `E2E_ENV` | 运行环境；仅 `test` 挂载 `/__test/clock` | `dev` |
| `E2E_DATABASE_URL` | 数据库连接串（SQLAlchemy URL） | `sqlite+pysqlite:///./var/app.db` |
| `E2E_TEST_DATABASE_URL` | 仅测试：切换夹具到真实 PG | 未设置 |
| `E2E_ABOUT_TO_EXPIRE_WINDOW_HOURS` | 即将超时窗口（小时） | `4` |
| `E2E_SLA_BUSINESS_DAYS` | 默认 SLA 工作日数 | `3` |
| `E2E_LIVE_HOST` | `scripts/live_env_check.py` 绑定/探测的主机名 | 未设置（脚本会提示后退出） |

配置与连接串只从环境变量读取，仓库内不含任何凭据。

## 5. AC 证据与判据命令

### AC-1 即将超时 / 已超时各 1 条，outbox 断言通过

```bash
python -m pytest tests/e2e/test_sop_timeout_escalation.py::TestAc1Reminders -v
python scripts/ac_evidence.py   # 看 docs/checks/ac-states.log 中 AC=AC-1 段
```

- 建单后 `deadline_at` 必须是“基准时刻 + 3 个工作日”（周五 + 3 工作日 = 下周三），不是自然日。
- 时钟 = `deadline-4h` 触发任务：outbox 恰有 1 条 `about_to_expire`，收件人是负责人，不产生升级提醒。
- 时钟 = `deadline+1h` 触发任务：outbox 恰有 1 条 `overdue`，收件人是 `operator_manager`；待办 `overdue=true`、`overdue_at` 有值。
- 重复触发同一阶段：新增提醒数为 0，outbox 总条数不变。
- 恢复时钟并 `POST /todos/{id}/complete`：`status=done`、`completed_at` 落库、`overdue` 仍为 `true`。

### AC-2 同一阶段重复触发不增加提醒

```bash
python -m pytest tests/e2e/test_sop_timeout_escalation.py::TestAc2Idempotency -v
```

幂等键为 `{stage}:{todo_id}:{schedule_version}`，并由 `uq_sop_outbox_org_dedupe(org_id, dedupe_key)` 唯一约束兜底；并发/重试时插入冲突被捕获为“已发送”，不会重复计数。改期会递增 `schedule_version`，从而允许每个新阶段版本各发一条；阶段边界值 `deadline-4h`（含）与 `deadline`（含）各有单测覆盖。

### AC-3 可控时钟接口在非测试环境返回 404

```bash
python -m pytest tests/e2e/test_sop_timeout_escalation.py::TestAc3ClockIsolation -v
export E2E_LIVE_HOST=<bind-host>
python scripts/live_env_check.py   # 真实起两个进程：env 未设置/生产 → 404；E2E_ENV=test → 200
```

路由不是靠中间件“拒绝”，而是根本不注册：`create_app()` 只在 `settings.test_clock_enabled`（`E2E_ENV == "test"`）时 `include_router`，因此非测试环境返回框架默认 404，`/docs` 里也不出现该接口。

## 6. 设计要点

- **阶段判定是纯函数**：`classify_stage(now, deadline, window_hours)`；`now >= deadline` 为逾期，`deadline - now <= window` 为即将超时，其余不提醒。边界取等号，避免“差 1 微秒”漏发。
- **工作日历**：`add_business_days` 逐日推进，仅跳过周六周日，保留时分秒；不引入法定节假日表（见已知边界）。
- **org/site 隔离**：所有业务表带 `id/org_id/site_id/created_at/created_by/updated_at/deleted_at`；提醒扫描与唯一约束都带 `org_id`，多租户不会互相串提醒。
- **outbox 只写不投**：提醒任务只落 `sop_outbox`，投递由下游消费者完成，便于断言与重放。
- **时钟注入**：`AppClock` 由应用持有，测试时钟路由只改这个对象；freezegun 兜底用例证明不依赖该路由也能驱动任务。
- **完成保留逾期**：完成只写 `status/completed_at`，不清 `overdue`，保留“是否曾逾期”的审计事实。

## 7. 与 S3-SOP 的对接点

本工程自带一个最小 SOP 待办实现用于独立复跑；接入真实系统时替换以下三处即可，AC 断言不变：

1. `app/api.py` 的建单/改期/完成路由换成真实 SOP 服务调用（保持 `deadline_at`、`schedule_version`、`status`、`completed_at` 语义）。
2. `app/reminders.py::run_reminder_cycle` 的扫描替换为真实待办查询；写 outbox 的字段（`event_type/recipient_id/todo_id/payload`）保持不变。
3. `app/seed.py::seed_org` 替换为真实组织与角色查询；`resolve_manager` 期望角色名 `operator_manager`，先按站点、再按组织兜底。

## 8. 数据库与迁移

```bash
python -m alembic upgrade head
python -m alembic current      # 期望 20260306_0001 (head)
python -m alembic check        # 期望 No new upgrade operations detected.
```

`sop_outbox` 上 `(org_id, dedupe_key)` 唯一约束是 AC-2 的最后防线；`sop_todos` 上 `(org_id, status)` 与 `deadline_at` 有索引供扫描使用。

## 9. 证据文件

| 文件 | 内容 |
| --- | --- |
| `reports/pytest-sqlite.log` | SQLite 全量用例逐条结果 |
| `reports/pytest-postgresql.log` | PG16 全量用例逐条结果 |
| `reports/alembic-postgresql.log` | PG16 迁移执行日志 |
| `reports/alembic-check.log` | 迁移与模型一致性检查 |
| `reports/offline-selfcheck.log` | 零依赖自检输出 |
| `reports/live-clock-404.log` | 双进程时钟路由隔离实测 |
| `docs/checks/ac-states.log` | 机器可读 AC 证据（`AC\|item\|expected\|actual\|result`） |
| `reports/e2e-sop-timeout.md` | 运行报告与逐条 AC 摘录 |

日志为真实执行输出，提交前删除了含本机路径的解释器/工作目录行（仅这两类行被移除，其余原始保留）。

## 10. 已知边界

- 工作日历只处理周末，不含法定节假日与调休；真实排班需注入节假日表。
- “即将超时”窗口固定 4 小时，按需求给定；窗口可通过环境变量调整，但边界语义仍是闭区间。
- 提醒任务按组织串行扫描，未做分页/限流；大数据量需要分批。
- outbox 只保证“写一次”，投递幂等由下游消费者负责。
- 测试时钟路由只改应用内时钟，不修改数据库里的历史时间字段。
