# 播客嘉宾引荐申请接口（S6-POD-021）

面向「请平台引荐嘉宾」场景的后端实现：已认证会员在节目页发起嘉宾引荐申请，
平台按会员 / 非会员嘉宾分流（撮合模块 or 员工待办），并通过撮合回调同步本地状态。
响应体只包含请求 ID 与状态，任何接口都不会返回嘉宾的手机号、微信或邮箱。

## 目录

```
app/                     FastAPI 应用（路由、服务、模型、校验、依赖）
app/integrations/        身份模块桩、撮合模块桩（含 live 替换点）
alembic/versions/        0001 初始迁移（5 张表）
tests/                   pytest 用例（独立 schema，真实 PostgreSQL 16）
scripts/                 seed_demo.py 演示数据 / verify_schema.py 迁移一致性校验
evidence/                真实执行日志（alembic、pytest）
```

## 依赖与运行环境

- Python 3.11+
- FastAPI 0.115.6、SQLAlchemy 2.0.36、Alembic 1.14.0、psycopg 3.2.3、pydantic 2.10.4
- PostgreSQL 16（测试与演示均在 PG16 上执行）
- 测试依赖：pytest 8.3.4、httpx 0.28.1

```bash
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt      # Linux/macOS: .venv/bin/pip
```

环境变量见 `.env.example`，关键项：

| 变量 | 说明 |
| --- | --- |
| `INTRO_DATABASE_URL` | `postgresql+psycopg://...` 连接串，只从环境读取 |
| `INTRO_DB_SCHEMA` | 可选，指定 schema（迁移与运行共用） |
| `IAM_MODE` | `stub`（默认）/ `live` |
| `IAM_INTROSPECT_URL` | 身份模块 introspect 地址（live 模式） |
| `MATCH_MODE` | `stub`（默认）/ `live` |
| `MATCH_BASE_URL`、`MATCH_API_TOKEN` | 撮合模块地址与令牌（live 模式） |
| `MATCH_CALLBACK_SECRET` | 回调 HMAC-SHA256 密钥；未配置时回调返回 503 |
| `INTRO_DAILY_LIMIT` | 每人每日申请上限，默认 5 |
| `INTRO_DUPLICATE_WINDOW_DAYS` | 重复申请窗口天数，默认 30 |
| `INTRO_QUOTA_TZ` | 配额自然日时区，默认 `Asia/Shanghai` |

```bash
python -m alembic upgrade head
python -m uvicorn app.main:app --port 8000
```

演示令牌（仅 stub 模式）：`demo-member-a-token`、`demo-member-b-token`、
`demo-member-pending-token`（未认证会员）、`demo-visitor-token`（访客）。

## 接口

### POST /api/mini/podcast/episodes/{episode_id}/guest-intro-requests

请求头 `Authorization: Bearer <token>`，请求体：

```json
{"guest_id": "uuid", "purpose": "cooperation", "message": "20-300 个字符的说明"}
```

`purpose` 取值：`cooperation`、`consulting`、`invite_talk`、`other`。
成功返回 `201`，响应只有两个字段：

```json
{"request_id": "uuid", "status": "submitted"}
```

错误统一为 `{"error": {"code": "...", "message": "...", "details": {...}}}`：

| HTTP | code | 场景 |
| --- | --- | --- |
| 401 | `UNAUTHENTICATED` | 无令牌、令牌无效或访客身份 |
| 403 | `MEMBER_NOT_VERIFIED` | 会员未完成认证 |
| 404 | `EPISODE_NOT_FOUND` / `GUEST_NOT_FOUND` | 节目或嘉宾不存在 / 不属于同一机构 |
| 409 | `DUPLICATE_INTRO_REQUEST` | 同一会员 30 天内对同一嘉宾已有未关闭申请，`details.existing_request_id` 给出原申请 |
| 422 | `VALIDATION_ERROR` | 字段缺失、枚举非法、message 长度不在 20–300 |
| 429 | `DAILY_QUOTA_EXCEEDED` | 同一会员当日第 6 条，附 `Retry-After` 与当日窗口 |

### GET /api/mini/podcast/guest-intro-requests?episode_id=

只返回当前会员自己的申请（可按节目过滤），字段包含 `request_id`、`episode_id`、
`guest_id`、`purpose`、`status`、`created_at`、`status_updated_at`，不含任何嘉宾联系方式。

### POST /api/internal/match/callback

撮合模块回调，请求头 `X-Match-Signature: sha256=<hex>`，签名内容为原始请求体，
密钥为 `MATCH_CALLBACK_SECRET`。事件 `staff_reviewing`、`guest_accepted`、`declined`、`closed`
驱动本地状态；同一 `(match_request_id, event)` 重复回调返回 `200` 且 `applied=false, duplicate=true`，
不重复变更数据；非法状态回退返回 `applied=false`、回执记录 `ignored_transition`。

## 状态机

```
submitted ──► staff_reviewing ──► guest_accepted ──► closed
    │               │                    ▲
    ├───────────────┴──► declined ───────┘
    └──────────────────────────────────► closed
```

未关闭状态：`submitted`、`staff_reviewing`、`guest_accepted`。

## 数据表

| 表 | 用途 |
| --- | --- |
| `podcast_episodes` | 节目（机构隔离） |
| `podcast_guests` | 嘉宾档案；联系方式仅存库内，不进入任何响应 |
| `podcast_intro_requests` | 申请主表：episode_id、guest_id、requester_member_id、purpose、match_request_id、status |
| `podcast_staff_todos` | 非会员嘉宾的员工待办队列 |
| `match_callback_receipts` | 回调回执，`UNIQUE(match_request_id, event_type)` 保证幂等 |

迁移脚本：`alembic/versions/0001_create_podcast_intro_tables.py`；
`python -m scripts.verify_schema` 会把迁移后的库与 ORM 元数据逐表、逐列、逐索引比对。

## 三个对接点

1. **身份模块（IAM）**：`app/integrations/iam_stub.py` 的 `resolve_identity(authorization)`
   返回 `MemberIdentity(member_id, org_id, identity_type, verification_status)`。
   访客返回 `identity_type="visitor"`，接口层固定 401；未认证会员 403。
   **替换方法**：设 `IAM_MODE=live` 并配置 `IAM_INTROSPECT_URL`，桩内改为调用统一身份
   introspect 接口，把返回的用户类型、认证状态映射到 `MemberIdentity` 即可，路由与服务层无需改动。
2. **撮合模块 create_match_request**：当嘉宾属于会员企业（`podcast_guests.member_company_id` 非空）时，
   `app/service.py` 调用 `app/integrations/match_stub.py` 的
   `create_match_request(MatchRequestPayload(...))`，参数为
   `source_type="podcast_episode"`、`source_id=节目 ID`、`target_company_id=嘉宾所属会员企业`、
   `requester_member_id`、`purpose`、`message`、`request_id`；返回的 `match_request_id` 写回本地表。
   **替换方法**：设 `MATCH_MODE=live` 并配置 `MATCH_BASE_URL`、`MATCH_API_TOKEN`，
   桩会调用 `POST {MATCH_BASE_URL}/internal/match/requests`，其余流程不变。
   非会员嘉宾不调用撮合，只写 `podcast_staff_todos`。
3. **回调签名校验**：`POST /api/internal/match/callback` 使用与撮合模块共享的
   `MATCH_CALLBACK_SECRET` 对原始请求体做 HMAC-SHA256，比对 `X-Match-Signature`（兼容
   `sha256=` 前缀）。**替换方法**：密钥换成撮合方下发的生产密钥；若对方改用非对称签名，
   只需替换 `match_stub.verify_callback_signature`，路由与服务层不变。

## 测试

```bash
# PostgreSQL 16（可用测试库；测试会自建并在结束时删除独立 schema）
export INTRO_DATABASE_URL='postgresql+psycopg://***@***:5433/***'
python -m pytest -q
```

- 每个测试会话创建随机 schema（`intro_it_<hex>`），先执行 `alembic upgrade head`，再跑用例，
  结束后 `DROP SCHEMA ... CASCADE`，不污染公共表。
- 用例覆盖 AC1（401 / 409 及窗口过期、已关闭可重申）、AC2（第 6 条 429、次日恢复、按会员隔离、
  重复优先于配额）、AC3（`guest_accepted` 同步、重复回调幂等、非法回退、签名失败、未知撮合单、
  非会员只进待办、create_match_request 入参）、AC4（递归扫描响应键与响应文本，确认无
  phone/wechat/email/mobile/contact）、以及 message 19/20/300/301 边界、枚举、租户隔离、列表过滤。
- 实测日志见 `evidence/`：`alembic-upgrade.log`、`pytest.log`。

## 安全说明

- 嘉宾联系方式仅存于 `podcast_guests`，不参与任何响应模型；
- 连接串、令牌、回调密钥只从环境变量读取，仓库内无真实凭据；
- 日志与证据中的 DSN 一律打码为 `postgresql+psycopg://***@***:5433/***`；
- 所有演示数据（会员、嘉宾、节目）均为虚构。
