# 会员空间平台 · 问答日志、检索追踪与脱敏留存（1955 / S3-KB-027）

后端模块：知识库问答日志 `kb_qa_log`，负责**脱敏落库、按 trace_id 的全阶段追踪、保留期清理、仅知识管理员可查**。

- 技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（测试用本地 SQLite，无需数据库服务）
- 时间统一存 UTC；金额字段本单不涉及
- 业务表统一字段：`id`(UUID)、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`（软删除）
- 配置与密钥只从环境变量读取，仓库内不含任何真实个人信息、企业名或客户名称，全部为虚构测试数据

## 目录结构

```
app/
  config.py          环境变量：KB_LOG_RETENTION_DAYS（默认 180）、KB_DB_URL、S2_AUDIT_BASE_URL、身份签名开关
  masking.py         手机号 / 证件号 / 邮箱 -> [PHONE] / [ID] / [EMAIL] 正则脱敏
  models.py          KBQALog、KBQAStageTrace 模型
  schemas.py         Pydantic v2 输入输出结构（含逐阶段切片命中 StageHitOut）
  repository.py      写入与查询（含日期、拒答、文档、岗位筛选）
  service.py         落库前脱敏、按 trace_id 取完整追踪
  retention.py       保留期清理（冻结时间可注入、支持 dry-run、0/负数拒绝执行）
  audit_client.py    S2-AUDIT 依赖：真实 HTTP 客户端 + 本地桩
  deps.py            FastAPI 依赖：会话 + 「仅知识管理员可查」鉴权 + 可选身份签名校验
  api.py             GET /api/kb/qa-logs、GET /api/kb/qa-logs/{trace_id}、GET /api/kb/qa-logs/{trace_id}/stages
  main.py            应用入口（含 /healthz）
  tasks/retention_task.py   每日清理任务入口（支持 --dry-run）
alembic/             迁移脚本
scripts/run_checks.py       逐条 AC 机器可读证据生成脚本
tests/                  四类验收用例（pytest）
docs/checks/            实测证据（脚本生成，随仓库提交）
```

## 安装与运行

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

数据库迁移（生产为 PostgreSQL 16）：

```bash
export KB_DB_URL=postgresql+psycopg://user:pwd@db-host:5432/member_space
alembic upgrade head
```

启动服务：

```bash
export KB_DB_URL=sqlite:///./kb_qa_log.db
alembic upgrade head
uvicorn app.main:app
```

未配置 `KB_DB_URL` 时默认使用本地 SQLite 文件 `kb_qa_log.db`。

## 配置项（环境变量）

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `KB_LOG_RETENTION_DAYS` | `180` | 问答日志保留天数，过期记录由每日任务清理；只接受正整数 |
| `KB_DB_URL` | `sqlite:///./kb_qa_log.db` | 数据库连接串；生产为 PostgreSQL |
| `S2_AUDIT_BASE_URL` | 空 | 配置后走真实 S2-AUDIT 鉴权，留空使用本地桩 |
| `KB_ADMIN_USER_IDS` | `u-demo-kb-admin` | 本地桩内的知识管理员用户 id（逗号分隔，仅测试用） |
| `KB_IDENTITY_HMAC_SECRET` | 空 | 配置后强制校验网关注入的身份签名头 `X-Identity-Signature`，防客户端伪造身份 |
| `KB_REQUIRE_SIGNED_IDENTITY` | `false` | 设为 `true` 时即使未配置密钥也强制要求签名头，缺失即 403 |

## 数据模型

`kb_qa_log`：`trace_id`、`user_id`、`job_title`（岗位）、`question_masked`（**脱敏后**提问）、`question_rewritten`（改写后问题）、`refused` / `refuse_reason`（是否拒答与原因）、`answer`、`citations`（引用）、`citation_check_report`（引用校验报告）、`prompt_version` / `model_version`（提示词与模型版本）、`duration_ms`（总耗时）、`feedback`（反馈），以及统一字段。

`kb_qa_stage_trace`：每阶段一行，含 `trace_id`、`stage_name`、`stage_order`、`slice_hits`（该阶段召回的切片命中，逐条含 `slice_id` 与 `score`）、`rerank_result`（重排结果）、`started_at` / `finished_at` / `duration_ms`（各阶段耗时）。

读取各阶段切片命中与得分有两条路径：详情接口 `GET /api/kb/qa-logs/{trace_id}` 直接返回 `stages[].slice_hits`；另有 `GET /api/kb/qa-logs/{trace_id}/stages` 把每个阶段的切片命中逐条展开（`hits[]`，重排阶段额外带 `rerank_score` / `rank`），方便按阶段核对评分明细。

**原始提问不落库**：写入时先脱敏，只有 `question_masked` 进入 `kb_qa_log`。

## 脱敏规则

`app/masking.py` 按 **证件号 → 手机号 → 邮箱** 的顺序替换：

- 18 位证件号 `(?<!\d)\d{17}[\dXx](?!\d)`、15 位证件号 `(?<!\d)\d{15}(?!\d)` → `[ID]`
- 手机号 `(?<!\d)(?:\+?86[\s-]?)?1[3-9]\d{9}(?!\d)` → `[PHONE]`
- 邮箱 `[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}` → `[EMAIL]`

顺序固定很关键：18 位证件号是纯数字串，若先跑手机号规则，其前 11 位会被当作手机号吃掉、剩下 7 位残留。`mask_text()` 末尾用 `residual_matches()` 反向扫描，测试据此断言「替换后无残留」。

## 保留期清理

- 保留天数读环境变量 `KB_LOG_RETENTION_DAYS`，默认 `180`。
- 每日任务入口：`python -m app.tasks.retention_task`，生产由调度器每天调用一次。
- 清理逻辑 `app/retention.py::cleanup_expired()` 以 `created_at < now - retention_days` 判定，删除日志并级联删除阶段追踪行（显式删除，不依赖数据库外键级联，SQLite 与 PostgreSQL 行为一致）。
- `now` 可注入，冻结时间测试用 `freezegun` 冻结时钟后调用，验证过期记录被删、未过期记录保留。
- **防误删**：保留天数为 0 或负数时直接抛错、一条都不删（避免把截止时间推到当前甚至未来而清空全库）；配置层 `KB_LOG_RETENTION_DAYS` 同样只接受正整数。
- **上线前预演**：`python -m app.tasks.retention_task --dry-run` 只统计将清理的日志数与阶段行数（`matched_logs` / `matched_stages`），不执行删除；确认无误后再正式运行。

## 查询接口（仅知识管理员可查）

鉴权依赖 `app/deps.py::require_knowledge_admin`：从请求头读取 `X-User-Id` / `X-Org-Id`，经 S2-AUDIT 查角色，角色不是知识管理员一律返回 **403**（无身份头同样 403）。

身份头由前置统一登录网关注入，客户端不应直接伪造。为防止直连本服务伪造身份，可配置 `KB_IDENTITY_HMAC_SECRET`：此时要求同时携带 `X-Identity-Signature`（对 `user_id + 换行 + org_id` 计算 HMAC-SHA256 的十六进制串），缺失或错误一律 403；`KB_REQUIRE_SIGNED_IDENTITY=true` 可在未配置密钥时也强制要求签名头。本地桩模式不强制签名，便于测试与联调。

```bash
# 列表：按日期、是否拒答、文档、岗位筛选
curl -H "X-User-Id: u-demo-kb-admin" -H "X-Org-Id: org-demo" \
  "http://<服务地址>/api/kb/qa-logs?date=2026-06-02&refused=true&job_title=招商专员&document=doc-9902"

# 详情：按 trace_id 取完整各阶段追踪
curl -H "X-User-Id: u-demo-kb-admin" -H "X-Org-Id: org-demo" \
  "http://<服务地址>/api/kb/qa-logs/trace-ac2-evidence"

# 各阶段切片命中与得分明细（逐条展开）
curl -H "X-User-Id: u-demo-kb-admin" -H "X-Org-Id: org-demo" \
  "http://<服务地址>/api/kb/qa-logs/trace-ac2-evidence/stages"
```

筛选参数：`date`（YYYY-MM-DD）、`refused`、`document`、`job_title`、`trace_id`、`org_id`、`site_id`、`limit`、`offset`。
`date` / `refused` / `job_title` / `trace_id` / `org_id` / `site_id` 走 SQL；`document` 同时匹配主表 `citations` 与阶段追踪表 `slice_hits` 里的切片 id（两处命中取并集），在内存中合并过滤以保证 SQLite 与 PostgreSQL 行为一致。

## S2-AUDIT 对接点

本单依赖 S2-AUDIT（审计日志），当前用**接口桩**（`app/audit_client.py::StubAuditClient`）先行：角色表来自 `KB_ADMIN_USER_IDS`，缺省仅内置虚构演示管理员 `u-demo-kb-admin`，不联网。

真实对接：配置 `S2_AUDIT_BASE_URL` 后自动切换为 `HttpAuditClient`，调用

```
GET {S2_AUDIT_BASE_URL}/api/v1/audit/users/{user_id}/role?org_id={org_id}
```

期望返回 `{"role": "knowledge_admin"}`。鉴权只依赖该角色判定，无其他耦合。

## 测试与证据

```bash
# 逐条 AC 机器可读证据（写入 docs/checks/）
python scripts/run_checks.py

# 单元/接口测试
python -m pytest -v
```

`docs/checks/` 下的证据（脚本现算，随仓库提交）：

| 文件 | 内容 |
| --- | --- |
| `ac1_masking.log` / `.json` | 原始提问、脱敏结果、原始片段是否仍出现、脱敏后残留扫描、落库值 |
| `ac2_trace.log` / `.json` | 按 trace_id 取到的阶段顺序、召回切片与得分、重排结果、耗时、逐阶段切片命中明细、接口 HTTP 状态 |
| `ac3_retention.log` / `.json` | 冻结时刻、保留天数、清理截止时间、删除日志数/trace_id、级联删除行数、未过期保留、0/负数拒绝执行、dry-run 只统计不删除 |
| `ac4_auth.log` / `.json` | 非知识管理员 / 无身份头 / 知识管理员三类调用的 HTTP 状态（含切片明细接口） |
| `pytest-run.log` | pytest 全量原始输出 |
| `run_checks.log` | 证据脚本完整原始输出 |
| `summary.log` | 固定字段：AC、状态项、期望值、实测值、证据文件 |

## 验收标准对照

| AC | 实现 | 证据 |
| --- | --- | --- |
| AC1 含手机号、证件号、邮箱的虚构提问落库后被替换为 [PHONE]/[ID]/[EMAIL]（测试） | `app/masking.py` + `app/service.py::write_qa_log` 落库前脱敏；`tests/test_ac1_masking.py` 断言替换结果与无残留 | `docs/checks/ac1_masking.log` |
| AC2 按 trace_id 能取到完整的各阶段追踪（测试） | `app/repository.py::get_log_by_trace` + `GET /api/kb/qa-logs/{trace_id}` + `GET /api/kb/qa-logs/{trace_id}/stages`（逐条切片 id 与得分） | `docs/checks/ac2_trace.log` |
| AC3 超过保留期的记录被清理（冻结时间测试） | `app/retention.py::cleanup_expired` + `app/tasks/retention_task.py`，`tests/test_ac3_retention.py` 用 freezegun 冻结时间 | `docs/checks/ac3_retention.log` |
| AC4 非知识管理员调用查询接口返回 403（测试） | `app/deps.py::require_knowledge_admin`，`tests/test_ac4_auth.py` 覆盖成员与无身份头 | `docs/checks/ac4_auth.log` |

## 边界与已知限制（如实说明）

- 测试使用本地 SQLite 内存库，未连真实 PostgreSQL；迁移脚本按 PostgreSQL 16 编写，`alembic upgrade head` 可在 PostgreSQL 上执行。
- S2-AUDIT 为接口桩（mock），未联真实审计服务；对接点与期望返回已在上文写明。
- `document` 筛选在内存中完成（主表 citations + 阶段追踪 slice_hits 取并集），便于跨库一致；数据量大时可改 JSON 查询下推。
- 清理默认物理删除；如需留痕可传 `soft=True` 只置 `deleted_at`；正式跑前建议先 `--dry-run` 核对数量。
