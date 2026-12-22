# EVT-07 线上社媒宣发排期 · 宣发日历

线下活动管理系统「内容与宣发」板块的宣发日历工单（EVT-07/10）。提供发布任务建档、两种计划时间、审核流、到点提醒与逾期判定、改期预览与确认、取消活动处置、单场日历 / 团队周历、回执与效果登记汇总，以及与 EVT-01/02/06/09 的对接点。系统只做排期与留痕，**不代发任何平台内容**。

- 后端：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（测试与本地演示用 SQLite 一键跑通）
- 前端：React 18 + TypeScript + Vite，简体中文桌面端管理页，8 屏
- 演示数据全部虚构，不含任何真实个人信息或机构信息

## 目录结构

```
repo/
├─ backend/
│  ├─ app/
│  │  ├─ config.py             # 仅从环境变量读取配置
│  │  ├─ database.py           # SQLAlchemy 引擎/会话（SQLite 与 PG16 通用）
│  │  ├─ models.py             # 业务表：统一含 id/created_at/created_by/updated_at/deleted_at/event_id
│  │  ├─ schemas.py            # Pydantic v2 请求/响应
│  │  ├─ schedule_service.py   # 相对日期派生、冲突检测、改期预览/确认
│  │  ├─ notifier.py           # 可替换提醒通道：InAppNotifier / WebhookNotifier(桩)
│  │  ├─ jobs.py               # reminder_tick / overdue_tick（幂等定时任务）
│  │  ├─ reminder_scheduler.py # APScheduler 装配（生产）
│  │  ├─ deps.py               # EVT-09 鉴权桩 + EVT-01 开关守卫
│  │  ├─ main.py               # FastAPI 应用与路由挂载
│  │  └─ routers/              # events/accounts/posts/review/receipts/metrics/reschedule/calendar/cancel/integrations
│  ├─ alembic/                 # 迁移 0000_event → 0001_channel_account → 0002_post → 0003_receipt_metric_reminder → 0004_templates_actions
│  ├─ scripts/seed_demo.py     # 虚构演示数据
│  └─ tests/                   # 各 AC 可复跑 pytest 用例
├─ frontend/
│  └─ src/                     # App.tsx（8 屏）、api.ts、styles.css、main.tsx
└─ docs/screenshots/           # 8 张真实渲染截图
```

## 环境变量

见 `backend/.env.example` 与 `frontend/.env.example`。所有配置与密钥只从环境变量读取，仓库不提交 `.env`。

| 变量 | 说明 | 默认 |
| --- | --- | --- |
| `DATABASE_URL` | 数据库连接串 | `sqlite+pysqlite:///./clawhunt_4569.db` |
| `REMIND_LEAD_MINUTES` | 提醒提前量（分钟） | 60 |
| `OVERDUE_GRACE_MINUTES` | 逾期宽限（分钟） | 0 |
| `NOTIFIER_BACKEND` | 提醒通道：`inapp` / `webhook` | inapp |
| `NOTIFIER_WEBHOOK_URL` | webhook 通道地址（桩） | 空 |
| `AUTH_STUB` | EVT-09 鉴权桩开关 | true |
| `ENABLE_SCHEDULER` | 是否启动 APScheduler | false |
| `VITE_API_BASE`（前端） | 后端 API base | `http://localhost:8000/api/v1` |

## 运行与验证

### 1. 后端测试（无需 PostgreSQL，一条命令复现）

```bash
cd backend
python -m pip install -r requirements.txt
python -m pytest -q
```

测试用 `sqlite+pysqlite`（`StaticPool` 内存库）跑，按 AC 命名可单独复跑，例如：

```bash
pytest -k multi_channel_weekly
pytest -k reschedule_preview
pytest -k account_conflict
pytest -k review_and_overdue
pytest -k cancel_activity
pytest -k metrics_aggregate
pytest -k calendar_switch
```

实测输出（12 passed）：

```
tests/test_cancel_activity.py .                                          [  8%]
tests/test_account_conflict.py .                                         [ 16%]
tests/test_integrations.py ..                                            [ 33%]
tests/test_calendar_switch.py .                                          [ 41%]
tests/test_review_and_overdue.py .                                       [ 50%]
tests/test_metrics_aggregate.py .                                        [ 58%]
tests/test_multi_channel_weekly.py .                                     [ 66%]
tests/test_reschedule_preview.py .                                       [ 75%]
tests/test_planning_and_templates.py ..                                  [ 91%]
tests/test_reminder_channel.py .                                         [100%]
============================= 12 passed in 1.68s ==============================
```

### 2. 启动后端（本地演示，SQLite）

```bash
cd backend
python scripts/seed_demo.py                       # 写入虚构演示数据
uvicorn app.main:app --host 127.0.0.1 --port 8000 # OpenAPI: /docs
```

### 3. 前端构建与预览

```bash
cd frontend
npm install
npm run build      # tsc -b && vite build，产物在 dist/
npm run preview    # 本地预览
```

实测 `npm run build` 输出摘要：

```
dist/index.html                   0.40 kB │ gzip:  0.33 kB
dist/assets/index-*.css           3.45 kB │ gzip:  1.24 kB
dist/assets/index-*.js          158.38 kB │ gzip: 50.48 kB
✓ built in 619ms
```

### 4. PostgreSQL 16 迁移与联调（生产）

```bash
cd backend
export DATABASE_URL="postgresql+psycopg://postgres:postgres@localhost:5432/clawhunt_4569"
python -m alembic upgrade head
ENABLE_SCHEDULER=true uvicorn app.main:app --host 0.0.0.0 --port 8000
```

迁移链：`0000_event → 0001_channel_account → 0002_post → 0003_receipt_metric_reminder → 0004_templates_actions`。生产用 APScheduler 每 5 分钟跑 `reminder_tick`（临近提醒）与 `overdue_tick`（逾期判定），两个任务均幂等、按各任务自身时区判定；也可用 `POST /api/v1/jobs/reminder-tick`、`POST /api/v1/jobs/overdue-tick` 手动触发或由外部 cron 驱动。

## 数据模型约定

- 业务表统一含 `id(UUID)`、`created_at`、`created_by`、`updated_at`、`deleted_at`（软删除），并带 `event_id`。
- 时间存 UTC，展示按任务/活动时区（`tz` 字段，默认 `Asia/Shanghai`）。
- 计划时间两种模式：`fixed`（绝对时刻 `planned_at`）与 `relative`（`relative_base`=start/end + `relative_offset_days`，`planned_at` 为派生值）；活动日期待定时 `pending_date=true` 且 `planned_at` 为空。
- 逾期不写死状态列，由 `overdue_tick` 原子置 `status=overdue` 并写 `overdue_at`，避免与回执登记竞争。

## EVT 对接点（均以桩先行，README 声明）

| 对接 | 方向 | 实现 |
| --- | --- | --- |
| EVT-01 启用开关 | 读 | `Event.social_enabled` + `deps.require_social_enabled` 守卫；关闭时账号/任务/日历/汇总全 403，无任何宣发入口（`GET /events/{id}/entry`）。开关更新：`POST /events/{id}/social-toggle` |
| EVT-01 改期事件 | 读 | `POST /reschedule/preview`（只返回 diff，不落库）→ `POST /reschedule/confirm`（确认后落库并刷新提醒） |
| EVT-01 取消事件 | 读 | `POST /cancel/{event_id}/preview` → `POST /cancel/{event_id}/apply`（未发逐条处置，已发回执保留） |
| EVT-01 汇总接口 | 读 | `GET /events/{id}/publishing-summary` 与 `GET /integrations/evt01/summary` 返回 `pending_count`/`overdue_count` |
| EVT-02 权益 | 读/写 | 任务可 `benefit_id` 关联；`GET /receipts/{post_id}/benefit-evidence` 供 EVT-02 选回执作权益凭证 |
| EVT-06 素材与影响清单 | 读/写 | `GET /integrations/evt06/impact-list`（按 `material_version_id` 回写影响清单）；`POST /integrations/evt06/material-result`（reissue→标记换素材版本，void→转已取消） |
| EVT-09 鉴权 | 桩 | `deps.current_user`：读取 `X-User-Id` 头，桩模式缺省为 `demo-user` |

## 演示数据说明

`backend/scripts/seed_demo.py` 生成 3 个活动（其中 1 个「未启用宣发」用于验证开关关闭无入口）、5 个渠道账号、8 条发布任务，覆盖：已发布带回执、待发布、待审核、逾期、相对日期倒排，以及跨两个活动共用「公众号 / 未来城市公众号」的账号争用。全部为虚构名称，用于截图与人工核对。

## 截图清单（docs/screenshots/）

`01-accounts.png` 账号登记 · `02-posts.png` 发布任务与详情 · `03-review.png` 审核队列 · `04-single-calendar.png` 单场日历 · `05-weekly.png` 团队周历（含账号争用提示）· `06-receipts.png` 回执与效果登记 · `07-metrics.png` 效果汇总（合计标注未去重）· `08-reschedule.png` 改期预览。