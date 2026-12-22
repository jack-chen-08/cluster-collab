# 会员空间平台 · 小程序会员端「我的报名」接口

订单 **2241**（编号 S3-MINI-063）：`GET /api/mini/me/signups` —— 进行中 / 历史分组、
候补位次实时计算、审核结果对外说明、会后问卷状态，以及「只返回本人记录」的隐私边界。

- 技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（兼容 SQLite 本地演示）
- 交付形态：可独立运行的服务 + 数据库迁移 + 一份可复现的演示场景 + 覆盖四条验收判据的自动化测试

---

## 1. 接口契约

### 1.1 请求

```
GET /api/mini/me/signups?group=upcoming|history&cursor=<opaque>

请求头 Authorization 采用 Bearer 方案，值是小程序登录态令牌（Bearer + 空格 + 令牌）。
```

| 参数 | 必填 | 说明 |
| --- | --- | --- |
| `group` | 是 | `upcoming`（进行中）/ `history`（历史）。缺失或其它值返回 422 |
| `cursor` | 否 | 上一页返回的 `next_cursor`；首页留空。无法解析返回 400，`detail.code = invalid_cursor` |

分页固定**每页 20 条**（`app/config.py` 的 `PAGE_SIZE`），返回 `has_more` 与
`next_cursor`，不提供 offset 参数。

### 1.2 响应

```jsonc
{
  "items": [
    {
      "signup_id": "50000001-0000-4000-8000-000000000001",
      "status": "confirmed",
      "status_label": "已确认",
      "event": {
        "id": "e0000001-0000-4000-8000-000000000001",
        "title": "城市漫步 · 老码头",
        "cover_url": "https://cdn.example.com/covers/event_upcoming.png",
        "start_at": "2026-12-08T09:00:00Z",
        "end_at": "2026-12-08T12:00:00Z",
        "venue_name": "老码头艺术区",
        "access_level": "member"
      },
      "waitlist_position": null,
      "can_cancel": true,
      "ticket_available": true,
      "checked_in_at": null,
      "survey": { "state": "none", "survey_id": null, "deadline": null }
    }
  ],
  "next_cursor": null,
  "has_more": false,
  "counts": { "upcoming": 2, "history": 4, "pending_survey": 1 }
}
```

- `review_note` 只在 `status = rejected` 时才出现在条目里（其余状态下该键不出现，不是 `null`），
  值为审核员的**对外说明**；内部备注字段永远不进响应。
- `waitlist_position` 只在 `status = waitlisted` 时有值。
- `counts` 是「我的」页角标：进行中条数、历史条数、待填问卷条数；与列表使用同一套判定条件。

### 1.3 分组与排序规则

| 分组 | 条件 | 排序 |
| --- | --- | --- |
| `upcoming` | 活动**未结束**（`end_at > now`）且状态 ∈ {`confirmed`, `waitlisted`, `pending_review`} | 活动开始时间升序 |
| `history` | 活动**已结束**（`end_at <= now`）**或** 状态 ∈ {`cancelled`, `rejected`} | 活动开始时间降序 |

边界一律取「含等号」：活动结束时刻 `end_at == now` 即算已结束；报名一旦变成
`cancelled` / `rejected`，无论活动是否结束都立刻进入 history。

### 1.4 单条记录的计算字段

| 字段 | 规则 |
| --- | --- |
| `status_label` | 已确认 / 候补中 / 审核中 / 已取消 / 未通过 |
| `waitlist_position` | 同活动内「排在本条之前的未取消候补人数 + 1」，按 `waitlist_seq` **实时**计算 |
| `can_cancel` | 状态仍为三态之一、活动未结束、且当前时间距活动开始 ≥ 取消时限（默认 24h） |
| `ticket_available` | `status = confirmed` 且票未被作废（`ticket_voided_at` 为空） |
| `review_note` | 仅 `rejected` 返回审核员的对外说明 |
| `survey.state` | `none` / `pending` / `submitted` / `closed`，见下 |

问卷状态机（`app/services/signups.py: survey_state`）：

1. 该活动没有启用中的问卷 → `none`
2. 本人已有提交记录 → `submitted`（优先级最高）
3. 本人未签到，或报名已 `cancelled` / `rejected` → `none`（无填写义务）
4. 已签到但已过截止时间 → `closed`
5. 已签到且仍在开放窗口内 → `pending`，并返回 `deadline`

---

## 2. 目录结构

```
app/
  config.py              配置（只从环境变量读取，含 PAGE_SIZE / 取消时限）
  db.py                  Base、UTCDateTime、引擎与会话工厂
  deps.py                依赖注入：配置、会话、时钟（测试可替换时钟）
  auth.py                登录态校验（接口桩，替换点收敛在 resolve_principal）
  models.py              会员/活动/报名/问卷/问卷提交/登录态六张表
  schemas.py             响应模型（无任何联系方式字段）
  services/signups.py    分组、排序、游标、候补位次、问卷状态、序列化
  api/mini_me.py         GET /api/mini/me/signups
  main.py                应用工厂 create_app
alembic/                 数据库迁移（DATABASE_URL 从环境变量读取）
scripts/
  demo_scenario.py       演示数据集（固定 UUID、固定时钟，输出可对照）
  seed_demo.py           把演示数据写进 DATABASE_URL 指向的库
  ac_state_demo.py       逐条跑四条验收判据，打印真实响应
docs/checks/ac-states.log  上面脚本的真实输出（UTF-8）
tests/                   62 个用例：分组边界、候补位次、问卷状态、隐私、分页、取消、契约
```

---

## 3. 快速开始

### 3.1 本地零依赖（SQLite）

```bash
python -m pip install -r requirements.txt

# 写入演示数据（自动建表；--reset 可先清空）
python scripts/seed_demo.py

# 启动服务
uvicorn app.main:app --reload --port 8000
```

把下面示例里的 `$BASE_URL` 换成你的服务地址：

```bash
export BASE_URL='http://<你的服务地址>:8000'
export TOKEN='demo-token-member-a'

# --oauth2-bearer 会自动带上登录态请求头，不用手写头部
curl -s --oauth2-bearer "$TOKEN" "$BASE_URL/api/mini/me/signups?group=upcoming"
curl -s --oauth2-bearer "$TOKEN" "$BASE_URL/api/mini/me/signups?group=history"
```

`seed_demo.py` 会打印两个演示令牌（会员 A / 会员 B）以及可直接复制的 curl 命令。

### 3.2 生产/联调（PostgreSQL 16 + Alembic）

```bash
export DATABASE_URL='postgresql+psycopg://<用户>@<主机>:<端口>/<库名>'
# 口令走 PGPASSWORD 等 libpq 环境变量，不要写进 URL 或代码
export PGPASSWORD='<口令>'

python -m alembic upgrade head      # 建表
python scripts/seed_demo.py         # 可选：演示数据
uvicorn app.main:app --port 8000
```

建表只走 Alembic（`alembic/versions/20261205_0001_init_signup_tables.py`），不要在线上
用 `Base.metadata.create_all`；该函数只服务于本地演示脚本。

### 3.3 其他环境变量

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | 本地 SQLite 文件 | 数据库连接串 |
| `SIGNUP_CANCEL_CUTOFF_HOURS` | `24` | `can_cancel` 的取消时限 |
| `APP_ENV` | `local` | 环境标记，出现在 `GET /healthz` |

---

## 4. 自测与验收

```bash
python -m pytest -p no:warnings     # 62 passed（SQLite，零外部依赖）
python scripts/ac_state_demo.py     # 四条验收判据逐条打印真实响应，退出码 0
```

`scripts/ac_state_demo.py` 会自建临时库、写入固定场景、用真实 HTTP 客户端（`TestClient`）
请求接口，逐条断言并打印 JSON；`docs/checks/ac-states.log` 是它的原始输出。

四条验收判据与用例的对应关系：

| 验收判据 | 覆盖用例 | 演示脚本输出 |
| --- | --- | --- |
| 活动刚结束 / 报名刚取消的分组归属 | `tests/test_grouping.py` | AC1 段落 |
| 前序候补者取消后位次实时减 1 | `tests/test_waitlist.py` | AC2 段落 |
| 已签到 + 问卷开放 = pending，提交后 submitted | `tests/test_survey.py` | AC3 段落 |
| 不含其他会员报名、递归无 phone/email/wechat 键 | `tests/test_privacy.py` | AC4 段落 |

---

## 5. 实现要点

1. **分组是两条互斥的 SQL 条件，不是内存过滤。** `_scoped_stmt` 直接把
   「状态集合 + `end_at` 与当前时刻比较」下推到数据库，配合
   `ix_signup_member_status`、`ix_event_start_at` 走索引，数据量大时也不会全表拉取。
2. **键集游标而不是 offset。** `next_cursor` 是 `base64url(JSON)`，记录上一页末条的
   （活动开始时间, 报名 id），翻页条件为严格大于/小于该组合，避免并发下重复或漏项；
   游标与 `group` 绑定，串组使用直接 400。
3. **候补位次一条 SQL 算完。** `waitlist_positions` 用窗口函数
   `row_number() over (partition by event_id order by coalesce(waitlist_seq, 1e9), created_at, id)`，
   且只统计 `status = 'waitlisted'` 的未软删记录——前序候补者取消后，后续位次自然减 1，
   不需要缓存或后台任务。
4. **隐私白名单落在序列化层。** `app/schemas.py` 里没有任何 phone / email / wechat 字段，
   `serialize_rows` 逐字段赋值，会员表与活动表的敏感列根本没有出口；查询条件里固定带
   `member_id = 当前登录会员` 且 `org_id` 一致。
5. **时钟是依赖注入的。** `get_now` 从 `app.state.now_provider` 取时间，测试和演示脚本
   固定在同一个时刻，分组边界与问卷截止的断言不随真实时间漂移。
6. **软删除贯穿所有查询。** 六张表都有 `deleted_at`，取数与计数都带上
   `deleted_at is null`，且计数与列表共用同一段条件，角标不会和列表对不上。

---

## 6. 与其他工单的对接点

| 依赖 | 当前实现 | 替换方式 |
| --- | --- | --- |
| 小程序登录态（签发/校验） | `app/auth.py` 的 `resolve_principal`：Bearer 令牌取 sha256 摘要查 `mini_access_token` | 换成 JWT 校验或 Redis 会话查询，只改这一个函数；`require_principal` 与路由不用动 |
| 问卷提交（写侧） | 本单只读，提交记录由 `survey_submission` 表体现；演示脚本直接插一条 | 问卷提交工单写入同一张表即可，本单判定逻辑不变 |
| 取消报名（写侧） | 本单只读，只负责算出 `can_cancel` | 取消接口按同一时限规则校验，写 `status = cancelled` + `cancelled_at` |
| 活动/报名数据 | 本单提供表结构与读侧 | 活动发布、报名创建工单写 `event` / `signup` 表 |

所有跨工单表都带 `org_id` / `site_id`，查询时按登录态里的租户过滤，不存在跨租户串数据。

---

## 7. 已知限制

- 只实现了读接口；报名、取消、问卷提交的写侧属于其它工单（本单只计算 `can_cancel` 与问卷状态）。
- 每页固定 20 条，未开放 `limit` 参数（需求原文固定值）。
- 时间统一按 UTC 存储与返回（ISO 8601 带 `Z`），前端按用户时区本地化展示。
- 未接 Redis 缓存：`counts` 每次请求实时聚合，数据量大时可在此处加缓存层，接口契约不变。
- 未做限流与幂等（读接口无副作用）。
- 演示脚本使用固定 UUID 与固定时钟，仅用于复现与验收，不代表线上数据。
