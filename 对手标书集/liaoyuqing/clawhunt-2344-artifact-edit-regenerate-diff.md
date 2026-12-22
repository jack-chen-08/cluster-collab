# clawhunt-2344 · 个人 IP 产出物编辑 / 单项重新生成 / 版本对比接口

本仓库实现「会员空间平台 · 个人 IP 内容助手」工作台编辑面板所需的产出物接口：
四类产出的列表读取、人工编辑保存（JSON Schema 校验 + 乐观锁）、单项重新生成
（指令脱敏 + 每产出每小时 10 次限流）、版本列表与字段级 diff。

技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / Pydantic v2 / jsonschema。
生产环境数据库为 PostgreSQL 16（模型使用可移植类型）；接口测试在隔离的 SQLite 上运行，
无需任何外部服务或网络。

## 目录结构

```
app/
  main.py              FastAPI 应用工厂（含 CORS、/healthz）
  config.py            配置仅从环境变量读取
  db.py                Engine / Session 与 get_db 依赖
  models.py            SQLAlchemy 2 ORM（统一公共列 + 软删除）
  security.py          S2-IAM 桩：身份头 → Principal，角色/数据范围
  redaction.py         指令脱敏（手机号 / 证件号 / 邮箱）
  validation.py        JSON Schema 校验，错误映射 422
  diffing.py           递归字段级 diff
  generation.py        生成桩（对接提示词服务的集成点）
  schemas/output_schemas.py  四类产出的 JSON Schema + 提示词模板
  routers/outputs.py   五个产出物接口
alembic/versions/0001_initial.py  PostgreSQL 可用的初始迁移
tests/                 21 个 pytest 用例（AC1–AC4 + 权限/范围/并发）
scripts/
  demo_run.py          真实 HTTP 面端到端演示，输出 docs/checks/ac-states.log
  export_openapi.py    导出 docs/openapi.json
docs/
  openapi.json         OpenAPI 3.1 描述（由脚本生成）
  checks/ac-states.log 机器可读的逐条 AC 状态日志
evidence/reports/      测试与演示的真实输出留档
run_all.ps1            一键复跑入口
```

## 依赖与运行环境

- Python 3.11+（实测 3.11.9）
- 依赖见 `requirements.txt`：fastapi、uvicorn、SQLAlchemy 2、pydantic、
  jsonschema、alembic、psycopg（生产 PG 驱动）、pytest、httpx
- 无外部账号、无网络依赖；数据库默认使用本地 SQLite 文件，仅测试或演示

安装：

```bash
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt
```

启动服务（监听 8000 端口；数据库地址从环境变量 IP_DATABASE_URL 读取）：

```bash
uvicorn app.main:app --port 8000
```

## 一键复跑（推荐）

Windows PowerShell：

```powershell
powershell -ExecutionPolicy Bypass -File run_all.ps1
```

脚本依次：建 venv → 装依赖 → `pytest`（22 例）→ `scripts/demo_run.py`（写
`docs/checks/ac-states.log`）→ `scripts/asgi_smoke.py`（ASGI 请求路径冒烟）→
`scripts/check_migration.py`（Alembic 迁移 + ORM 列一致性）→ `scripts/pg16_verify.py`
（未设 `PGSQL_TEST_DSN` 时打印 SKIPPED 并以 0 退出）→ `scripts/export_openapi.py`（写
`docs/openapi.json`）。任一步非零即中止，最后打印 `ALL GREEN`。

已装好依赖的环境可跳过建 venv：`run_all.ps1 -SkipVenv`。

### 在真实 PostgreSQL 16 上重跑同一套用例（可选）

默认用 SQLite，无需外部服务。要在 PostgreSQL 16 上验证同一套 22 个用例：

```powershell
$env:PGSQL_TEST_DSN = "postgresql+psycopg://<user>:<password>@<host>:<port>/<database>"
python scripts/pg16_verify.py
```

脚本在目标库建一个随机命名的临时 schema、把 search_path 指过去、在该 schema 内
执行 Alembic 迁移后跑全套 pytest，最后 `DROP SCHEMA ... CASCADE`，不残留任何对象。
DSN 只从环境变量读取，不写进仓库、不落日志。实测（PostgreSQL 16.16）22 passed。

> 这套 PG 验证抓到过一个真实缺陷：`window_epoch_ms` 早期写成 32 位 `Integer`，
> epoch 毫秒（约 1.7e12）在 PostgreSQL 上溢出报 `NumericValueOutOfRange`；SQLite
> 的动态类型把它掩盖了。已改为 `BigInteger`（见 `app/models.py` 与迁移文件注释）。

## 接口一览（详见 docs/openapi.json）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | /api/ip/projects/{project_id}/outputs | 4 类产出的当前版本、review_status、is_stale、guest_confirm_status |
| PUT | /api/ip/outputs/{output_id}/versions | 保存人工编辑版本（source=human），Schema 校验 + base_version_no 乐观锁 |
| POST | /api/ip/outputs/{output_id}/regenerate | 单项重新生成，instruction ≤ 200 字且脱敏，每产出每小时 ≤ 10 次 |
| GET | /api/ip/outputs/{output_id}/versions | 版本列表（按 version_no 倒序） |
| GET | /api/ip/outputs/{output_id}/versions/{a}/diff/{b} | 字段级差异 |

四类 output_type：`title_pack` / `bio` / `faq` / `talking_points`，各自有
独立的 JSON Schema（见 `app/schemas/output_schemas.py`）。

## 身份、角色与数据范围（S2-IAM 桩）

S2-IAM 由其他工单交付，本仓库用可替换的桩：调用方以三个请求头传入身份

- `X-Org-Id` 组织 UUID（数据范围）
- `X-User-Id` 用户 UUID
- `X-Role` 角色：`content_editor` | `supervisor` | `employee`

写操作（PUT / POST regenerate）仅 `content_editor` 与 `supervisor` 可用，
其余角色只读；缺头返回 422，未知角色返回 403。资源 org 与调用方不一致时一律 404
（不泄漏他组织数据是否存在）。替换为真实 IAM 时只需替换 `app/security.py` 的
`get_principal` / `require_write`。

## 关键语义

- **版本与乐观锁**：保存/重生成都会把 current_version_no 加一。PUT 必须带
  `base_version_no`，与服务端当前版本不一致返回 409（含 `current_version_no`）。
- **review_status**：任何新版本（人工或 AI）写入后都重置为 `draft`，需重新进入复核队列。
- **is_stale**：当项目的 updated_at 晚于产出的 updated_at 时视为过期。
- **限流**：以每个 output 的滚动 1 小时窗口计数，达 10 次后再调用返回 429，
  响应体给出 `retry_after_seconds`，并带 `Retry-After` 响应头。
- **脱敏**：instruction 中的手机号、证件号、邮箱在入库/入 prompt 前被掩码。

## 逐条验收标准与复现

| AC | 判据 | 测试文件 | 用例数与实测 |
| --- | --- | --- | --- |
| 1 | 不符合 JSON Schema 的内容返回 422 | tests/test_ac1_schema_422.py | 3 例：类型错误 / 缺必填 / 多余字段均 422；合法内容 201 |
| 2 | 同一产出 1 小时内第 11 次重生成返回 429 | tests/test_ac2_rate_limit_429.py | 4 例：前 10 次 200、第 11 次 429；额度按产出隔离；instruction 超 200 字 422；脱敏生效 |
| 3 | diff 返回正确字段级差异 | tests/test_ac3_diff.py | 3 例：changed/added/removed 逐路径断言；相同版本空 diff；不存在的版本 404 |
| 4 | 保存新版本后 review_status 变 draft | tests/test_ac4_review_status.py | 2 例：PUT 后 draft；regenerate 后同样 draft |

其余为横切用例（tests/test_permissions_and_scope.py，10 例）：只读角色 403、主管可写、
跨 org 一律 404（含项目列表）、`base_version_no` 冲突 409、四类产出列表与标志位、
版本倒序、缺请求头 422、is_stale 随项目更新时间翻转。合计 **22 例**。

机器可读状态日志：`docs/checks/ac-states.log`（固定字段
`AC / case / expected / actual / result`，由 `scripts/demo_run.py` 生成）。

## 依赖对接点（README 明确写出）

- **S2-IAM**：用 `app/security.py` 的请求头桩先行，替换点即 `get_principal`。
- **提示词生成服务（Stage v）**：用 `app/generation.py` 的确定性 mock 先生成符合
  schema 的内容；真实生成服务接入时替换 `generate(output_type, instruction)`。
- **素材/嘉宾资料**：is_stale 依赖 project.updated_at，真实数据中台接入前用种子数据模拟。

## 数据与保密

仅使用虚构数据（虚拟嘉宾、示例标题/段落），不含任何真实个人信息或企业信息，
交付物不出现客户名称。
