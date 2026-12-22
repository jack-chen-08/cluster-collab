# 会员空间平台 · 招商闭环 E2E：领取上限与 7 天未跟进回收公海

本仓库是 ClawHunt 订单 2801（【S4-E2E-029】）的交付物：招商线索闭环的端到端测试用例、
可控时钟用法说明、Playwright 截图与运行报告。

被测业务口径（写死在 `app/domain.py`，用例与自检共用同一套纯函数）：

| 口径 | 取值 |
| --- | --- |
| 同时在跟上限 | 30 条（`DEFAULT_CLAIM_LIMIT`） |
| 在跟口径 | 只算 `status == "following"` 且未软删的线索；`closed` 不计入 |
| 回收窗口 | 7 天（`DEFAULT_RECYCLE_WINDOW_DAYS`），窗口起点 = 最后一次**有效跟进**的时间，没有有效跟进则从领取时间起算 |
| 有效跟进类型 | `call`（电话）、`visit`（拜访）、`wecom_chat`（企业微信沟通） |
| 无效跟进 | `sms`、`system_message`、`email`；以及 `is_system = true` 的任意类型；以及已软删（`deleted_at` 非空）的记录 |
| 回收判定 | **严格大于**：`now > deadline` 才回收 |

> **口径声明：恰好满 7 天不回收。**
> `recycle_deadline = window_start + 7 天`，判定用的是 `now > deadline`（严格大于），
> 因此 `now == deadline`（恰好 7 天）**不**回收，`now == deadline + 1 秒` 才回收。
> 这条口径由 `tests/e2e/test_lead_claim_and_recycle.py::test_ac2_exactly_7_days_is_not_recycled` 与
> `scripts/offline_selfcheck.py` 的 `exactly_7_days_not_recycled` 双重锁定。

## 验收标准与用例对照

| AC | 原文 | 用例 | 证据 |
| --- | --- | --- | --- |
| AC1 | 第 31 条领取返回 409 与错误码 LEAD_CLAIM_LIMIT | `test_ac1_31st_claim_returns_409_lead_claim_limit`、`test_ac1_claim_limit_counts_only_following_status`、`test_ac1_claim_same_lead_twice_returns_already_claimed` | 接口 409 + 错误码；Playwright 截图 `docs/shots/claim-limit-toast.png` |
| AC2 | 7 天边界前后两次回收结果断言通过 | `test_ac2_recycle_before_and_after_7_day_boundary`、`test_ac2_exactly_7_days_is_not_recycled`、`test_ac2_one_second_before_7_days_is_not_recycled`、`test_ac2_recycle_job_is_idempotent` | 回收任务返回的 `outcomes`（`within_window` / `no_effective_followup_7d`）+ 库内 owner/status |
| AC3 | 有有效跟进的线索不被回收 | `test_ac3_lead_with_effective_followup_is_not_recycled`、`test_ac3_system_message_only_lead_is_recycled`、`test_ac3_sms_only_lead_is_recycled`、`test_ac3_soft_deleted_followup_does_not_protect_lead` | 回收任务 `recycled` 计数 + 线索归属 |
| AC4 | 回收通知与回收记录各 1 条 | `test_ac4_one_recycle_log_and_two_notifications`、`test_ac4_recycle_is_idempotent_for_notifications`、`test_ac4_missing_manager_notifies_consultant_only` | `lead_recycle_logs` 1 行 + 通知桩 2 次调用（顾问 + 主管） |

机器可读的证据汇总在 `docs/checks/ac-states.log`（每行一条 JSON，字段 `source` / `ac` / `status` / `name`）。

## 环境要求

- Python 3.11+（已在 3.11.9 上验证）
- 依赖：`fastapi`、`uvicorn`、`sqlalchemy`、`alembic`、`psycopg`、`httpx`、`pytest`
- 零依赖自检脚本 `scripts/offline_selfcheck.py` 只用标准库，不需要装任何包
- UI 用例额外需要 Node.js 与 Playwright（`tests/ui/package.json`）

安装（示例）：

```bash
pip install fastapi uvicorn sqlalchemy alembic psycopg httpx pytest
```

## 环境变量

配置与密钥只从环境变量读取，代码里不写任何口令、地址或密钥。

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `LEAD_E2E_APP_ENV` | `test` | `test` 时才注册 `/api/v1/__test` 可控时钟路由 |
| `LEAD_E2E_DATABASE_URL` | 仓库内 SQLite 文件 | 连接串；接 PostgreSQL 16 时填 `postgresql+psycopg://...` |
| `LEAD_E2E_REDIS_URL` | 空 | 预留（本单未用到） |
| `LEAD_E2E_CLAIM_LIMIT` | `30` | 同时在跟上限 |
| `LEAD_E2E_RECYCLE_WINDOW_DAYS` | `7` | 回收窗口天数 |
| `LEAD_E2E_ORG_ID` / `LEAD_E2E_SITE_ID` | `org-e2e-001` / `site-e2e-001` | 机构与场地维度 |
| `LEAD_E2E_NOTIFICATION_LOG` | 空 | 设置后通知投递会追加成 JSONL，供跨进程用例断言 |
| `LEAD_E2E_BASE_URL` | 空 | 指向**真实被测系统**时使用；不设则本机起参考实现 |
| `LEAD_E2E_PORT` | `8971` | 参考实现监听端口 |
| `LEAD_E2E_CONSULTANT_ID` | 空 | UI 用例要用的顾问 A 的 ID |

## 运行方法

### 1. 离线自检（零依赖，10 秒内出结果）

```bash
python scripts/offline_selfcheck.py
```

输出 12 条口径断言（AC1 上限边界、AC2 7 天边界、AC3 有效跟进判定、AC4 一记录两通知口径），
最后一行是 `checks=12 passed=12 failed=0`，退出码 0 表示全部通过。

### 2. E2E 用例（pytest + httpx，默认走仓库内 SQLite）

```bash
python -m pytest tests/e2e/test_lead_claim_and_recycle.py -v
```

期望输出：`14 passed`。用例会自己起一个 uvicorn 子进程跑参考实现，
再通过 httpx 打真实 TCP 端口，不是进程内 ASGI 调用。

接 PostgreSQL 16 时：

```bash
export LEAD_E2E_DATABASE_URL="postgresql+psycopg://<user>:<password>@<host>:5432/<db>"
python -m pytest tests/e2e/test_lead_claim_and_recycle.py -v
```

### 3. UI 用例（Playwright 截图）

先造前置数据（顾问 A 名下在跟 29 条 + 公海 3 条 + 一名主管）：

```bash
python scripts/seed_ui_scenario.py
# 输出 CONSULTANT_ID / MANAGER_ID / POOL_LEAD_IDS / FOLLOWING_COUNT
```

再起服务（要与上面同一个库）：

```bash
export LEAD_E2E_PORT=8971
export LEAD_E2E_APP_ENV=test
python scripts/serve.py
```

最后跑 Playwright（在 `tests/ui` 目录下执行，脚本会把截图写到仓库的 `docs/shots`）：

```bash
cd tests/ui
npm install
export LEAD_E2E_BASE_URL="http://<host>:8971"
export LEAD_E2E_CONSULTANT_ID="<上一步输出的顾问 ID>"
npx playwright test --config playwright.config.ts
```

期望输出 `1 passed`；截图落在 `docs/shots/claim-limit-toast.png`，
UI 证据落在 `docs/checks/ui-ac1.jsonl`。

### 4. 汇总 AC 证据

```bash
python scripts/collect_ac_evidence.py
```

它会真实跑一次 E2E 用例，再把 Playwright 证据与离线自检结果合并写进
`docs/checks/ac-states.log`（每行一条 JSON），退出码 0 表示全部为 PASS。

### 5. 数据库迁移

```bash
export LEAD_E2E_DATABASE_URL="postgresql+psycopg://<user>:<password>@<host>:5432/<db>"
python -m alembic upgrade head
```

`alembic/env.py` 同样只从环境变量读连接串，未设置时回落到仓库内 SQLite。

## 可控时钟用法说明

回收判定完全依赖「现在几点」，所以用例必须能拨钟。两种方式：

**方式一（推荐，E2E 用例用这个）：接口拨钟。**

服务在 `LEAD_E2E_APP_ENV=test` 时注册测试专用路由：

```bash
curl -X POST http://<host>:<port>/api/v1/__test/clock \
  -H "Content-Type: application/json" \
  -d '{"now": "2026-03-01T10:00:00+00:00"}'

`{"now": ...}` 把应用时钟钉到该时刻；`{"clear": true}` 恢复真实时间。
GET /api/v1/__test/clock 读回当前时钟。

用例侧封装在 `tests/fixtures/clock.py` 的 `ClockController`：

```python
from fixtures.clock import ClockController

clock = ClockController(base_url)
clock.set(BASE_MOMENT)                      # 拨到 T0
clock.set(BASE_MOMENT + timedelta(days=6, hours=23))   # 边界前
clock.set(BASE_MOMENT + timedelta(days=7, hours=1))    # 边界后
clock.clear()
```

`ClockController` 优先走接口；接口不可用时自动降级为 `freezegun` 冻结进程时间，
因此同一套用例既能打真实服务，也能在进程内跑。

**方式二：纯函数推演（离线自检用这个）。**

`app/domain.py` 里的 `followup_window_start` / `recycle_deadline` / `should_recycle`
都是纯函数，直接对具体时刻求值，不依赖任何时钟实现：

```python
from app.domain import recycle_deadline, should_recycle

deadline = recycle_deadline(window_start, 7)
should_recycle(deadline, deadline)                      # False：恰好 7 天不回收
should_recycle(deadline + timedelta(seconds=1), deadline)  # True
```

**基准时刻约定**：用例用 `BASE_MOMENT = 2026-03-01T10:00:00Z` 作为 T0（`tests/fixtures/leads.py`），
所有边界（6 天 23 小时 / 恰好 7 天 / 7 天 1 小时 / +1 秒）都是相对 T0 算的，
不用真实“现在”，所以结果与运行日期无关。

## 对接点说明（依赖 S3-SALES · 业务员工作台 v1）

本单依赖 S3-SALES 提供「业务员工作台 v1」的领取/跟进/回收能力。
按需求允许的「先用接口桩或 mock」，本仓库自带一份**可运行的参考实现**（`app/`），
用例默认打这份参考实现；接入真实被测系统时不需要改用例，只改环境变量：

| 对接点 | 参考实现里的位置 | 真实系统对接方式 |
| --- | --- | --- |
| 领取线索接口 | `POST /api/v1/leads/{lead_id}/claim`（`app/api/leads.py:70`） | 同路径同入参；409 时按 `{"code","message","data"}` 返回 |
| 公海列表接口 | `GET /api/v1/leads/pool`（`app/api/leads.py:64`） | 同路径 |
| 在跟条数查询 | `GET /api/v1/consultants/{consultant_id}/following-count`（`app/api/leads.py:94`） | 同路径 |
| 写跟进记录 | `POST /api/v1/leads/followups`（`app/api/leads.py:106`） | 同路径；`type` 取 `call` / `visit` / `wecom_chat` / `sms` / `system_message` |
| 回收任务 | `POST /api/v1/jobs/lead-recycle`（`app/api/jobs.py:20`） | 同路径；返回 `scanned` / `recycled` / `outcomes` |
| 通知列表 | `GET /api/v1/notifications`（`app/api/notifications.py:19`） | 同路径 |
| 领取按钮页面 | `GET /ui/leads/pool`（`app/api/ui.py:101`） | 真实前端页面上的「领取」按钮；提示文案同样取 409 的 `code` + `message` |
| 通知投递 | `app/notifications.py` 的 `NotificationGateway` 协议 | 真实系统换成站内信/企业微信通道；接口形状不变 |
| 回收留痕表 | `lead_recycle_logs`（`app/models.py:128`） | 由真实系统落库；本仓库只做断言 |

**接口桩**：通知投递被抽象成 `NotificationGateway`（`app/notifications.py:46`）。
测试时用 `FileRecordingNotificationGateway` 把每次投递追加成一行 JSON，
用例进程读这个文件来断言「通知被调用 2 次、收件人分别是顾问与主管」——
这是**跨进程**的真实证据（服务在子进程里，投递发生在服务侧），不是进程内替身。

## 目录结构

```
app/
  domain.py          # 口径纯函数（上限、窗口、有效跟进判定）
  models.py          # 业务表（统一含 id/org_id/site_id/created_at/... ）
  services/          # claim.py / recycle.py / recycle_job.py / followup.py
  api/               # leads.py / jobs.py / notifications.py / testing.py / ui.py
  notifications.py    # 通知网关协议 + 记录型桩
  clock.py           # 可控时钟
alembic/             # 数据库迁移
docs/
  checks/            # ac-states.log、ui-ac1.jsonl（机器可读证据）
  shots/             # claim-limit-toast.png（Playwright 截图）
reports/
  e2e-lead-recycle.md # 运行报告
scripts/
  offline_selfcheck.py  # 零依赖离线自检
  collect_ac_evidence.py# 汇总 AC 证据
  seed_ui_scenario.py   # UI 用例前置数据
  serve.py              # 起服务
tests/
  e2e/test_lead_claim_and_recycle.py  # 14 条 E2E 用例
  fixtures/leads.py                   # 虚构数据夹具
  fixtures/clock.py                   # 可控时钟夹具
  ui/test_claim_limit_toast.spec.ts   # Playwright 截图用例
```

## 数据与保密

全部测试数据都是虚构的：公司名形如「虚构测试企业-07」，联系人形如「测试联系人-07」，
电话使用 139 段测试号段；仓库内不含任何真实个人信息、真实企业名或客户名称。
仓库内不含任何口令、连接串或密钥；连接串只通过环境变量注入。

## 已知边界

- 参考实现只覆盖本单四条 AC 涉及的接口（领取 / 跟进 / 回收 / 通知 / 公海列表），
  其余业务员工作台能力（客户管理、业绩看板等）不在本单范围。
- 回收任务按扫描全量在跟线索实现，没有做分片或分布式调度；真实系统里应改为定时任务 + 分批。
- 通知只落到 `notifications` 表（站内信），未接企业微信/短信等外部通道。
- 未做鉴权与多租户隔离的端到端覆盖；`org_id` / `site_id` 只在数据层带上。
- UI 用例验证的是「提示条文案 + 接口 409」这一层，不做像素级视觉回归。