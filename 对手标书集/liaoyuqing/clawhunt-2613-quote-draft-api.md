# 会员空间平台 · 招商 AI 报价单草稿接口（S5-SAI-035）

面向商务会员空间招商场景的报价单草稿接口闭环：招商人员按线索（lead）发起报价，系统入队 AI 草稿任务，
校验 AI 输出（禁止 AI 直接给金额）后由定价服务按价目表计算金额，生成草稿报价单；草稿可修改数量、租期、
起租日期与说明文字，保存即重算；提交复核时按规则判定 L2 / L3，L3 需招商主管与财务双人审批；审批通过前
导出被拦截，驳回后自动回到草稿并保留驳回意见。

- 技术栈：Python 3.11 / FastAPI / SQLAlchemy 2 / Alembic / Pydantic 2；自动化测试默认 SQLite 临时文件，
  设置 `SAI_TEST_DATABASE_URL` 后在 PostgreSQL 16 专用 schema 上实跑全部用例（回退方式保留）。
- 金额一律以「分」存整数；所有业务表含 id(UUID)、org_id、site_id、created_at、created_by、updated_at、deleted_at。
- 仓库内全部为虚构数据，不含任何真实企业、个人信息或客户名称；配置只从环境变量读取，不保存凭据。

## 1. 快速开始

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"

# 初始化本地数据库（SQLite 文件）
$env:SAI_DATABASE_URL = "sqlite+pysqlite:///./var/sai_quote.db"
python -m alembic upgrade head

# 启动服务（默认仅监听本机，生产由反向代理转发）
python -m uvicorn app.main:app --port 8080
```

不设置 `SAI_DATABASE_URL` 时默认使用 `sqlite:///./var/sai_quote.db` 并在启动时建表，便于本地试跑；
生产环境请显式设置 PostgreSQL 连接串并只通过 Alembic 迁移建表。

### 环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `SAI_DATABASE_URL` | `sqlite:///./var/sai_quote.db` | 数据库连接串；生产使用 PostgreSQL 16 |
| `SAI_QUOTE_L3_THRESHOLD_FEN` | `20000000`（20 万元） | 合计金额达到该值即升级 L3 |
| `SAI_QUOTE_VALIDITY_DAYS` | `30` | 报价有效期天数（valid_until） |
| `SAI_AI_MODEL_VERSION` | `sai-quote-draft-stub-v1` | 草稿桩输出的模型版本标识 |
| `SAI_TEST_DATABASE_URL` | 未设置（测试回退到临时 SQLite 文件） | 测试专用 PostgreSQL 连接串（`postgresql+psycopg://...`）；口令经 `PGPASSWORD` 或 URL 提供 |
| `SAI_TEST_DATABASE_SCHEMA` | 未设置 | 测试专用 schema（须已执行 `alembic upgrade head`；不得使用 `public` 等系统 schema） |

业务时区固定 UTC+08（无夏令时），单号与有效期按该时区取「业务日」。

### 身份模拟（S2-IAM 对接点）

本单不实现登录，由网关注入以下请求头模拟已认证身份与数据范围：

- `X-Actor-Id`：操作人 UUID
- `X-Org-Id`：组织 UUID（数据范围隔离键）
- `X-Site-Id`：站点 UUID
- `X-Actor-Roles`：逗号分隔角色，取值 `sales_rep`、`sales_director`、`finance`

角色要求：创建、修改、提交需 `sales_rep` 或 `sales_director`；详情三者皆可；复核按复核单要求的角色；
导出需 `sales_director` 或 `finance`。缺失或非法请求头返回 401，角色不符返回 403。

## 2. 接口

| 方法 | 路径 | 作用 |
| --- | --- | --- |
| POST | `/api/sai/quotes` | 创建草稿：入队 `quote_draft` 任务，校验 AI 输出后算价，返回 201 与报价单 |
| GET | `/api/sai/quotes/{id}` | 详情：报价项、只读金额、假设与待确认问题、复核状态与历史、导出状态 |
| PATCH | `/api/sai/quotes/{id}` | 修改数量 / 租期 / 起租日期 / 说明文字；请求含金额字段返回 422；保存后重算 |
| POST | `/api/sai/quotes/{id}/submit` | 提交复核：判定 L2 / L3，推送复核队列并进入 `pending_review` |
| POST | `/api/sai/quotes/{id}/review-decisions` | 复核回调：审批或驳回；驳回后回到 `drafting` 并记录意见 |
| POST | `/api/sai/quotes/{id}/export` | 导出守卫：仅 `approved` 可导出，否则 409 |

金额字段只出现在响应 `amounts` 与 `items[].*_fen` 中，且 `amounts.read_only=true`。PATCH 请求体
`extra=forbid`，同时由依赖项扫描任意层级键名（amount / price / fen / subtotal / total / tax / fee），
命中即 422。

### 主要错误码

`AUTH_REQUIRED`(401)、`ROLE_REQUIRED`(403)、`QUOTE_NOT_FOUND`(404)、`QUOTE_NOT_EDITABLE`(409)、
`QUOTE_NOT_SUBMITTABLE`(409)、`REVIEW_NOT_PENDING`(409)、`REVIEW_ALREADY_DECIDED`(409)、
`ROLE_NOT_IN_REVIEW`(403)、`ROLE_ALREADY_DECIDED`(409)、`REVIEW_ROLE_AMBIGUOUS`(409)、
`REJECTION_COMMENT_REQUIRED`(422)、`REVIEW_REQUIRED`(409，审批通过前不能导出；已导出再次导出同样返回此码)、`AI_DRAFT_INVALID`(422)、
`PRICE_BOOK_MISSING`(422)、`EMPTY_PATCH` / `EMPTY_ITEM_PATCH` / `DUPLICATE_ITEM` / `ITEM_NOT_IN_QUOTE`(422)。

## 3. 关键业务规则

- **单号**：`Q-年月-4 位流水`，如 `Q-202603-0001`；按组织 + 年月在事务内取号，跨月重置。
- **有效期**：业务日 + 30 天（可配置），写入 `valid_until`。
- **定价**：单价来自 `sai_price_book`（按 product_code，组织内唯一）；行金额 = 单价 × 数量 × 租期，
  再按特批折扣（bps）计算折扣；合计 = 小计 − 折扣。AI 输出只允许商品编码、数量、租期等，出现金额字段即拒绝，
  金额全部由服务端 `app/services/pricing.py` 计算。
- **复核级别**：默认 L2（招商主管单人）；命中任一条件升级 L3（招商主管 + 财务双签）：
  1) `special_discount_bps > 0`（特批折扣）；2) 付款条款非标准（非 `NET_30` / `NET_60` / `PREPAID_50_50` / `MILESTONE_3`）；
  3) 合计 > `SAI_QUOTE_L3_THRESHOLD_FEN`（严格大于）。升级原因写入复核单 `escalation_reasons`。
- **状态机**：`drafting → pending_review → approved → exported`；`pending_review → rejected → drafting`；
  任意非终态可 `voided`。非法迁移返回 409。每次迁移写 `sai_quote_transition` 流水（含操作人、时间、意见）。
- **导出**：仅 `approved` 可导出；导出后状态 `exported`，生成 `EXP-{quote_no}` 引用并记录导出时间。
- **驳回**：必须填写驳回意见（422），驳回后报价单回到 `drafting`，`review.last_rejection` 展示最近一次意见，
  `review.history` 保留全部轮次，可修改后再次提交（轮次 +1，队列引用带轮次后缀）。

## 4. 对接点与桩（依赖工单）

| 依赖 | 本单实现 | 替换点 |
| --- | --- | --- |
| S2-CRM 核心对象 | `app/integrations/crm_stub.py`：固定虚构线索/拜访数据与价目表种子 | 替换 `require_lead` / `require_visit` / 价目表查询为 CRM 客户端 |
| S5-GW 模型网关 | `app/services/ai_gateway.py`：确定性草稿桩（`generate_raw`），并强制校验 AI 输出不含金额 | 保留 `validate_draft` 校验层，将 `generate_raw` 换为网关 HTTP 客户端 |
| S5-GW 复核队列 | `app/integrations/review_queue.py`：本地生成 `RQV-{quote_no}-R{轮次}` 引用与载荷快照，不发起网络请求 | 替换 `push_quote_review` 为队列生产者；回调仍走 `review-decisions` |
| S2-IAM | `app/security.py`：信任网关注入的 `X-Actor-*` 请求头 | 网关已认证时无需改动；自建网关时在此解析令牌 |

复核结果回写入口：`POST /api/sai/quotes/{id}/review-decisions`，队列消费方拿到审批结果后调用该接口。

## 5. 数据模型与迁移

7 张表：`sai_price_book`、`sai_quote`、`sai_quote_item`、`sai_ai_task`、`sai_quote_review`、
`sai_quote_transition`、`sai_quote_sequence`。迁移脚本 `alembic/versions/0001_sai_quote_draft.py`
覆盖升级与回退；`tests/test_schema_migration.py` 会真实执行 upgrade/downgrade 并比对列类型。

```powershell
$env:SAI_DATABASE_URL = "sqlite+pysqlite:///./docs/evidence/_scratch/alembic_demo.db"
python -m alembic upgrade head
python -m alembic current
python -m alembic downgrade base
```

PostgreSQL 离线 SQL（不连接数据库，供 DBA 审阅）：

```powershell
$env:SAI_DATABASE_URL = "postgresql+psycopg://quote_app@pg.example.invalid:5432/sai_quote"
python -m alembic upgrade head --sql
```

PostgreSQL 16 在线迁移与全量测试（在专用空 schema 上执行，结束后由脚本 DROP；连接串与口令只从环境变量读取，
下面尖括号内的连接字段由实际环境注入，不要写入仓库）：

```powershell
$env:SAI_TEST_DATABASE_URL = "postgresql+psycopg://<user>@<host>:<port>/<database>"
$env:SAI_TEST_DATABASE_SCHEMA = "r2613_rew1"
$env:PGPASSWORD = "<password>"
python scripts/postgres_evidence.py
```

该脚本只创建/使用/DROP 指定的专用 schema：先 `python -m alembic upgrade head`，再对同一 schema 运行全量 pytest，
并查询服务端版本与落库行，生成 `docs/evidence/10`–`15` 日志。手动等价步骤：

```powershell
# 1) 先创建专用空 schema（名称自定，不能是 public 等系统 schema）
# 2) 迁移；SAI_DATABASE_URL 把 search_path 限定到该 schema（%3D 为 = 的 URL 编码）
$env:SAI_DATABASE_URL = "postgresql+psycopg://<user>@<host>:<port>/<database>?options=-csearch_path%3Dr2613_rew1"
python -m alembic upgrade head
python -m alembic current
# 3) 全量测试；两个 SAI_TEST_* 变量缺一不可
$env:SAI_TEST_DATABASE_URL = "postgresql+psycopg://<user>@<host>:<port>/<database>"
$env:SAI_TEST_DATABASE_SCHEMA = "r2613_rew1"
python -m pytest -q
```

未设置 `SAI_TEST_DATABASE_URL` 时，测试自动回退到每条用例一个临时 SQLite 文件；两条 PostgreSQL 行锁/唯一约束并发用例
会明确显示为 skipped。PostgreSQL 模式下，测试夹具先校验 `alembic_version` 为 head 且 7 张业务表齐全，再在用例前清空业务表，
迁移升降级用例各自创建并清理独立的临时 schema。

## 6. 测试与证据

```powershell
python -m pytest -q
python -m ruff check app tests scripts
python scripts/run_test_evidence.py   # SQLite 回退的 06/07/08
python scripts/postgres_evidence.py   # 需设置 SAI_TEST_DATABASE_URL / SAI_TEST_DATABASE_SCHEMA / PGPASSWORD
python scripts/demo_quote_flow.py
```

实测结果（2026-12-20，Windows，Python 3.11.9，依赖版本见 `01-environment.log`）：

- **SQLite 回退**（未设置 `SAI_TEST_DATABASE_URL`）：**166 passed, 2 skipped**，EXIT=0；2 条 PG 并发用例明确 skipped；
  `--collect-only -q` 收集 168 条；`app` 覆盖率 1168 语句、28 未覆盖、98%。
- **PostgreSQL 16.16 专用 schema**：`alembic upgrade head` EXIT=0，`alembic current` 为 `0001_sai_quote_draft (head)`；
  全量 `pytest -v --cov=app` 结果 **168 passed in 227.83s（0:03:47）**，EXIT=0；收集 168 条（0.10s）。原有 166 条全部在 PG 上执行并通过，
  另新增 2 条 PG 行锁/唯一约束并发取号用例。
- `ruff check app tests scripts`：All checks passed，EXIT=0。
- 演示脚本三场景（标准 L2 导出 / 特批折扣 L3 双签 / 驳回回草稿再提交）全部通过，EXIT=0。
- 错误码：审批通过前导出（以及已导出后再次导出）返回 409 `REVIEW_REQUIRED`；全仓无旧错误码残留。
- 覆盖：接口创建/详情/修改/复核/导出、鉴权与数据范围、定价与四舍五入、单号并发与跨月、状态机、
  AI 输出校验、任务队列、迁移升级回退；PG 实跑还确认状态机流水可读回、并发取号返回连续单号且序列行落库。

证据文件（均在 `docs/evidence/`）：

| 文件 | 内容 |
| --- | --- |
| `01-environment.log` | Python、平台与依赖版本，配置默认值（不含连接串） |
| `02-ruff.log` | 静态检查输出 |
| `03-alembic-sqlite.log` | SQLite 升级 / current / history / 回退，逐步 EXIT |
| `04-alembic-postgres.sql` | PostgreSQL 离线迁移 SQL |
| `05-demo.log` | 三场景演示输出 |
| `06-pytest-verbose.log` | SQLite 回退：逐条测试名与结果、慢用例耗时 |
| `07-pytest-coverage.log` | SQLite 回退：覆盖率与未覆盖行 |
| `08-test-count.log` | 测试收集条数（168 条） |
| `09-openapi.log` | OpenAPI 导出结果与路径数 |
| `10-postgres-version.log` | PostgreSQL 16 服务端 `select version()` / `show server_version` 原始输出（含 16.16） |
| `11-alembic-postgres.log` | PostgreSQL 16 专用 schema 上真实 `upgrade head` 与 `current`，EXIT=0 |
| `12-pytest-postgres.log` | PostgreSQL 16 上全量逐条测试、覆盖率与耗时 |
| `13-pytest-postgres-count.log` | PostgreSQL 16 上用例收集条数 |
| `14-postgres-state-audit.log` | 完整状态机流程后，独立连接读回 `sai_quote_transition` 与报价状态 |
| `15-postgres-sequence-audit.log` | 3 线程并发首次取号后，独立连接读回 `sai_quote_sequence` 序列行（测试断言返回三个连续单号） |
| `16-hygiene-scan.log` | 提交前敏感信息、本机路径、内网地址与 40 位提交哈希扫描（仅规则类别与命中数，零命中） |
| `openapi.json` | OpenAPI 3.1 文档 |
| `demo-output.json` | 三场景机器可读输出（含金额、队列引用、导出引用） |

测试报告与需求对照见 `docs/TEST-REPORT.md`、`docs/REQUIREMENTS-MATRIX.md`。

## 7. 目录结构

```text
app/
  api/           路由、依赖注入、金额字段拒绝
  models/        SQLAlchemy 模型（统一字段与软删除）
  schemas/       请求 / 响应模型
  services/      定价、单号、复核策略、AI 网关、状态机、报价领域服务
  integrations/  CRM 桩、复核队列桩
  seed.py        虚构价目表种子
alembic/         迁移环境与 0001 版本
scripts/         演示、OpenAPI 导出、环境与迁移取证
tests/           168 条 pytest 用例（其中 2 条仅 PostgreSQL，SQLite 回退时跳过）
docs/            测试报告、需求对照、evidence/
```

## 8. 保密与范围说明

- 所有线索、会员企业、价目、人员均为虚构；不含客户名称、真实个人信息、真实联系方式。
- 本仓库只覆盖本单范围：报价单草稿接口闭环、复核级别、状态机、迁移与测试；CRM、IAM、模型网关、
  复核队列均以桩/mock 先行，替换点见第 4 节。
- 未实现：对外分享链接、Excel/PDF 导出文件生成（仅导出守卫与引用）、跨组织报表。
