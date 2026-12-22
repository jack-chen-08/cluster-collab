# 会员空间平台 · 导入治理模块（S2-IMP-010）

会员空间平台的数据导入模块：CSV 批次上传、字段映射、预览校验、提交、强制重导、回滚与取消，
配套权限码、组织/站点隔离、敏感字段脱敏、操作审计与原始数据保留期清理。

本仓库是**可独立运行的后端服务**（FastAPI + PostgreSQL 16），身份、统一审计、导入落库等
跨工单依赖均以显式接口桩实现，见「与其他工单的对接点」。

## 目录结构

```
app/
  main.py            FastAPI 应用、统一错误信封、request id、/healthz
  config.py          仅从环境变量读取配置
  db.py              SQLAlchemy 2 engine / session
  constants.py       表 schema、标准字段、批次状态
  models.py          ImportBatch / ImportRow / ImportAuditEvent
  errors.py          401/403/404/409/413/415/422 错误类型
  context.py         请求上下文（IP、User-Agent、request id）
  schemas.py         OpenAPI 响应模型
  cli.py             运维命令：cleanup-raw / forward-audit
  api/
    deps.py          依赖：数据库会话、身份、权限码
    routes_imports.py 11 个导入接口
  security/
    permissions.py   6 个权限码与默认角色映射
    identity.py      header 身份桩（S2-IAM 对接点）
    scopes.py        组织与站点数据范围
    pii.py           手机号/邮箱/统一社会信用代码脱敏
  services/
    parsing.py       CSV 解码、表头/行校验、标准字段归一化
    batches.py       批次状态机与审计写入
    audit.py         审计事件与转发 outbox（统一审计对接点）
    retention.py     原始数据过期清理
alembic/             迁移脚本（schema imp）
tests/               139 个 pytest 用例（真实 PostgreSQL 16）
scripts/             selftest.sh（Docker 全量）与 selfcheck_offline.py（无数据库离线断言）
docs/checks/         测试、迁移、启动冒烟与离线自检证据日志
```

## 技术栈

- Python 3.11+
- FastAPI + Uvicorn
- SQLAlchemy 2（同步 Session）+ Alembic
- PostgreSQL 16（本模块所有表位于独立 schema `imp`，不写 `public`）
- pytest + httpx TestClient

## 安装

```bash
python -m venv .venv
. .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
```

## 环境变量

全部配置来自环境变量，仓库内没有任何密钥、账号或连接串。

| 变量 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `IMPORT_DATABASE_URL` | 是 | — | `postgresql+psycopg://USER:PASSWORD@HOST:PORT/DB`；回退 `DATABASE_URL` |
| `IMPORT_STORAGE_DIR` | 否 | `./var/imports` | 上传源文件的落盘目录（需可写） |
| `IMPORT_RAW_RETENTION_DAYS` | 否 | `90` | 提交后原始文件/raw_payload 保留天数，最小 1 |
| `IMPORT_MAX_UPLOAD_BYTES` | 否 | `5242880` | 单文件大小上限（5 MiB） |
| `IMPORT_MAX_ROWS` | 否 | `5000` | 单批次数据行上限 |
| `IMPORT_AUDIT_FORWARD_URL` | 否 | 空 | 统一审计 HTTP 接收地址；空则走本地日志桩 |
| `IMPORT_AUDIT_FORWARD_TIMEOUT_SECONDS` | 否 | `3` | 审计转发超时 |
| `IMPORT_AUTH_MODE` | 否 | `stub` | 本交付仅支持 `stub`，S2-IAM 接入后替换 |
| `IMPORT_IDENTITY_MODE` | 否 | `gateway` | `gateway`：生产默认，身份头必须配合 `X-Gateway-Token`；`dev_headers`：仅测试/本地，免令牌 |
| `IMPORT_GATEWAY_TOKEN` | 否 | 空 | 网关共享令牌。`gateway` 模式下为空会让所有请求 401（fail closed），必须由部署环境注入 |

复制 `.env.example` 并按需填写，然后在启动进程前导入环境变量。

## 数据库与迁移

数据库需为 PostgreSQL 16。每个测试库中的 `imp` schema 会被测试整体重建，**不要指向有真实数据的库**。

```bash
export IMPORT_DATABASE_URL='postgresql+psycopg://USER:PASSWORD@HOST:PORT/DATABASE'
python -m alembic upgrade head
python -m alembic current
python -m alembic downgrade base     # 仅用于验证可回滚
```

迁移会创建 schema `imp`（若不存在）、三张表及其索引/检查约束：

- `imp.import_batch`：批次、源文件哈希/大小/路径、`raw_payload`、映射、状态、run_no、各时间戳
- `imp.import_row`：行级原始快照、归一化结果、校验状态与错误
- `imp.import_audit_event`：8 类动作审计，兼作转发 outbox（`forward_status`/`forwarded_at`/`forward_attempts`）

## 启动

```bash
export IMPORT_DATABASE_URL='postgresql+psycopg://USER:PASSWORD@HOST:PORT/DATABASE'
python -m uvicorn app.main:app --host 127.0.0.1 --port 8080
```

- 健康检查：`GET /healthz` → `{"status":"ok","database":"ok"}`（数据库不可用时 503）
- OpenAPI：`/docs`、`/openapi.json`
- 端口、TLS、网关由部署环境决定；服务默认只信任网关注入的身份头

## 测试

测试使用真实 PostgreSQL 16（不是 SQLite/mock），会执行 Alembic 迁移后按用例重置数据：

```bash
export IMPORT_TEST_DATABASE_URL='postgresql+psycopg://USER:PASSWORD@HOST:PORT/TEST_DB'
python -m pytest -q
python -m pytest -rA
```

- `IMPORT_TEST_DATABASE_URL`：主测试库。会话开始时 `DROP SCHEMA IF EXISTS imp CASCADE`，再 `alembic upgrade head`。
- 迁移往返用例默认在同一个测试库执行（`IMPORT_TEST_MIGRATION_DATABASE_URL` 可覆盖），并由 `conftest.py` 强制排到最后收集，
  因此 `downgrade base` 不会影响其他用例；跑完后 schema 会重新 upgrade 到 head。
- 每个用例结束后 `TRUNCATE` 三张表并清理测试存储目录。
- 测试统一使用 `IMPORT_IDENTITY_MODE=dev_headers`（`tests/conftest.py` 强制设置），生产默认的 gateway 模式另由专门用例覆盖。

本机实测（PostgreSQL 16.16，2026-12-10）：

```
139 passed in 114.11s
```

完整日志见 `docs/checks/`：

| 文件 | 内容 |
| --- | --- |
| `pytest-q.log` | 全量 `pytest -q` |
| `pytest-rA.log` | 全量 `pytest -rA`（逐用例结果，139 passed in 118.47s） |
| `pytest-cov.log` | `pytest --cov=app` 覆盖率（CLI 与 retention 以子进程方式被用例调用，覆盖率统计显示 0%，行为由 AC5 用例实测覆盖） |
| `alembic-roundtrip.log` | `upgrade head` → `downgrade base` → `upgrade head` 往返与 schema 校验 |
| `uvicorn-smoke.log` | 真实 uvicorn 启动后的 /healthz、gateway 令牌握手与未认证 401 |

## 离线自检（不需要数据库）

```bash
python scripts/selfcheck_offline.py
```

不连接 PostgreSQL、不访问网络、不使用 TestClient，只 import 应用模块并断言：
权限码到角色的映射（数据管理员 6 项、运营仅 read、角色别名）、三类 PII 脱敏规则、
审计事件字段构造与 8 类动作、gateway 令牌常量时间校验（缺失/错误/服务端未配置一律拒绝）、
保留期天数解析（默认 90、显式 30、非法值拒绝）、Alembic 迁移三表必需列、11 条路由。

当前输出：`OFFLINE SELF-CHECK OK (27 checks)`；任一断言失败打印 `OFFLINE SELF-CHECK FAILED` 并退出 1。
只用标准库与项目已有依赖，不新增依赖，适合无 Docker、无数据库、无网络的离线沙箱。

## 完整自检（Docker）

新机器上不需要预装 PostgreSQL，只要 Docker（Compose v2）与 Python 依赖：

```bash
bash scripts/selftest.sh
```

脚本依次执行：

1. `docker compose up -d --wait` 启动 `postgres:16`，宿主端口 `15439`，库 `vf_3059_selftest`（schema `imp`）；
2. 轮询数据库就绪（compose healthcheck + psycopg 连接双保险）；
3. 设置 `IMPORT_TEST_DATABASE_URL` / `IMPORT_DATABASE_URL` 指向该库，执行 `alembic upgrade head`；
4. `python -m pytest -q` 跑全部用例；
5. `trap` 中执行 `docker compose down -v`，删除容器与数据卷。

预期最后一行是 `139 passed`（当前用例数）。沙箱完全离线时，只需提前 `docker pull postgres:16`
或 `docker save/load` 该镜像，不需要访问公网；`POSTGRES_HOST_AUTH_METHOD=trust` 只绑定在宿主
`127.0.0.1:15439`，仅供本机自检，禁止用于任何共享环境。

## 权限模型

权限码（稳定 API 契约）：

| 权限码 | 含义 |
| --- | --- |
| `import:read` | 查看批次、行、报告 |
| `import:upload` | 上传批次、修改字段映射 |
| `import:commit` | 预览、提交、取消未提交批次 |
| `import:rollback` | 回滚已提交批次 |
| `import:force` | 强制重导 |
| `import:view_pii` | 查看未脱敏的行数据/报告 |

默认角色映射：

| 角色 | 权限 |
| --- | --- |
| `data_admin`（数据管理员） | 全部 6 个权限码 |
| `operator`（运营） | 仅 `import:read` |

`import_data_admin` / `data-administrator` / `import_operator` 作为 S2-IAM 常见角色别名被识别。
未知角色不授予任何权限（403），不是 401。

### 身份桩（S2-IAM 对接点）与网关模式

当前用请求头模拟网关完成认证后的身份，并加了一道显式的网关握手：

| Header | 说明 |
| --- | --- |
| `X-Gateway-Token` | 网关共享令牌，`gateway` 模式下必填 |
| `X-User-Id` | 用户 UUID |
| `X-Org-Id` | 当前组织 UUID |
| `X-Roles` | 逗号分隔角色码，可为空 |
| `X-Sites` | 逗号分隔站点 UUID，或 `*` 表示组织内全部站点 |

`IMPORT_IDENTITY_MODE` 决定信任模型：

- `gateway`（**生产默认**）：除身份头外必须带 `X-Gateway-Token`，与 `IMPORT_GATEWAY_TOKEN` 做常量时间比较；
  缺失或不匹配一律 `401 unauthenticated`，即使 `X-User-Id` 等头齐全也不放行；服务端令牌未配置时同样全部拒绝（fail closed）。
- `dev_headers`（**仅测试/本地**）：不校验令牌，测试套件由 `tests/conftest.py` 统一设置该模式。
  该模式可伪造身份，禁止出现在生产部署。

生产部署必须由平台网关完成认证、注入身份头与网关令牌，并在入口剥离客户端自带的所有同名头；
网关令牌通过环境变量 `IMPORT_GATEWAY_TOKEN` 注入并定期轮换，不得写入代码或仓库。
接入 S2-IAM 时替换 `app.api.deps.get_principal` 为令牌校验，`Principal`
（user_id/org_id/roles/site_ids/all_sites/permissions）是稳定的内部接口。

## 接口清单（11 个，前缀 `/api/v1/imports`）

| 方法 | 路径 | 所需权限 | 说明 |
| --- | --- | --- | --- |
| GET | `/batches` | `import:read` | 分页列出本组织批次，可按 site/status 过滤 |
| POST | `/batches` | `import:upload` | multipart 上传 CSV（`site_id` + `file`），201 |
| GET | `/batches/{id}` | `import:read` | 批次详情（不含 raw_payload） |
| GET | `/batches/{id}/rows` | `import:read` | 行分页；无 view_pii 时脱敏 |
| GET | `/batches/{id}/report` | `import:read` | 校验报告；无 view_pii 时 `masked=true` |
| PUT | `/batches/{id}/mapping` | `import:upload` | 设置源列→标准字段映射 |
| POST | `/batches/{id}/preview` | `import:commit` | 解析并校验行，生成预览 |
| POST | `/batches/{id}/commit` | `import:commit` | 提交批次 |
| POST | `/batches/{id}/force` | `import:force` | 对已提交/已回滚批次强制重导（run_no+1） |
| POST | `/batches/{id}/rollback` | `import:rollback` | 回滚已提交批次 |
| POST | `/batches/{id}/cancel` | `import:commit` | 取消未提交批次 |

标准字段：`name`、`company`、`phone`、`email`、`uscc`、`site_name`；`name` 必填。

统一错误信封：

```json
{"error": {"code": "invalid_state", "message": "...", "details": {}, "request_id": "..."}}
```

## 隔离与失败路径

检查顺序固定为：身份（401）→ 权限码（403）→ 组织内查询（404）→ 站点范围（403）。

- 跨组织访问批次（调用者持有该路由所需权限时）：9 个带 `{id}` 的接口一律 `404 batch_not_found`，响应体与「批次不存在」完全同构，
  不返回对方 org、文件名或 id，也不区分「无权」与「不存在」；缺权限的调用者在更早的 403 阶段被拦，根本不会触达组织查询。
- 批次属于本组织但站点不在调用者范围：`403 site_out_of_scope`。
- 权限码先于数据查询，但只拦「缺权限」的调用者：运营没有 `import:upload/commit`，访问跨组织写接口在权限层得到 403，不触达组织查询；
  运营持有 `import:read`，访问跨组织批次的详情/行/报告会通过权限层、进入带 `org_id` 条件的查询，得到与「批次不存在」完全同构的 404 `batch_not_found`。
  两条路径都由测试固定（`test_permission_check_precedes_org_lookup` 与 `test_operator_with_read_permission_gets_404_for_foreign_batch`）。
- 列表接口默认按 `org_id` 过滤；`site_id` 参数不在可访问站点时 403。
- 状态机只接受合法迁移，其余返回 `409`（如 `already_committed`、`invalid_state`）；
  行校验不通过时提交返回 `422 rows_invalid`，批次保持 `previewed`。

批次状态：`uploaded → mapped → previewed → committed → rolled_back`，
`uploaded/mapped/previewed → cancelled`，`committed/rolled_back → committed`（force，`run_no` 递增）。

## 脱敏

无 `import:view_pii` 时，行数据与报告按**字段名**识别并脱敏（中英文常见别名均覆盖）：

| 字段 | 规则 | 示例 |
| --- | --- | --- |
| 手机号 | 前 3 位 + `****` + 后 4 位（先去掉 +86 与分隔符） | `13812345678 → 138****5678` |
| 邮箱 | 本地部分首字符 + `***` + 完整域名 | `zhangsan@example.com → z***@example.com` |
| 统一社会信用代码 | 仅保留后 6 位，其余替换为 `*` | `91310000MA1K3XYZ12 → ************3XYZ12` |

行接口返回 `masked` 标志；报告返回 `masked` 且错误明细只有行号与错误消息。脱敏是字段名驱动的，
映射到标准字段的列名会被识别；自定义列名（例如「联系方式」）不会自动识别，需在映射时落到标准字段。
手机号位数不足以保留前 3 后 4 时整体显示 `****`。

## 审计

8 类成功动作各写一条 `imp.import_audit_event`，与业务变更在同一事务提交：

| action | 触发接口 |
| --- | --- |
| `upload` | POST /batches |
| `mapping_update` | PUT /mapping |
| `preview` | POST /preview |
| `commit` | POST /commit |
| `force_reimport` | POST /force |
| `rollback` | POST /rollback |
| `cancel` | POST /cancel |
| `report_download` | GET /report |

字段：`actor_id`、`action`、`batch_id`、`ip`、`user_agent`、`occurred_at`、`detail`(JSON)，
另有 `org_id`/`site_id` 用于隔离查询。`detail` 只放计数、哈希、状态等元数据，不含姓名/手机号/邮箱/信用代码。
被拒绝的请求（401/403/404/409/422）不写审计。

### 统一审计转发桩

`import_audit_event` 同时是 outbox：`forward_status=pending` 的事件由
`app.cli forward-audit` 批量投递，成功置 `forwarded` 并记录 `forwarded_at`，失败保留 pending、
`forward_attempts+1`，达到 5 次置 `failed`。未配置 `IMPORT_AUDIT_FORWARD_URL` 时使用
`LoggingAuditSink`（只写本地日志，不出网）；配置后使用 `HttpJsonAuditSink` POST JSON。
统一审计服务上线后，只需替换 `app.services.audit.build_sink` 或保留 HTTP 接收端，业务代码不改。

## 原始数据保留清理

```bash
python -m app.cli cleanup-raw --dry-run          # 只统计，不删除
python -m app.cli cleanup-raw                    # 按 IMPORT_RAW_RETENTION_DAYS（默认 90）
python -m app.cli cleanup-raw --retention-days 30 --json
```

处理对象：`status=committed`（含已回滚）、`committed_at` 早于 cutoff、尚未清理的批次。动作：

1. 删除 `IMPORT_STORAGE_DIR` 内的源文件；
2. `raw_payload = NULL`、`source_path = NULL`、`raw_purged_at = now()`；
3. 行级 `raw` 快照置空（`--keep-row-snapshots` 可保留）。

`normalized` 业务数据、哈希、大小、映射、状态与审计记录保留，因此清理后仍可审计。
安全边界：只删除 storage 根目录内的文件（解析后路径校验），外部路径计入
`skipped_unsafe_paths` 并让命令以退出码 1 结束，绝不删除根目录外的文件；路径缺失计 `files_missing`。
`--dry-run` 只统计 `files_pending_delete`。建议由平台定时任务每日执行，例如：

```cron
30 3 * * * cd /srv/imports && IMPORT_DATABASE_URL=... python -m app.cli cleanup-raw --json
```

## 与其他工单的对接点（均为桩，本单不实现）

| 依赖 | 现状 | 对接方式 |
| --- | --- | --- |
| S2-IAM 身份/角色/数据范围 | `app/security/identity.py` 的 header 桩 | 网关认证后注入头；或将 `get_principal` 换成令牌校验，保持 `Principal` 字段 |
| 统一审计服务 | `build_sink` + `forward-audit` outbox | 配置 `IMPORT_AUDIT_FORWARD_URL`；接收端按 `AuditEnvelope` JSON 落库 |
| 会员/企业主数据落库、检索 | 未调用 | 提交只改批次与行状态，落地由后续工单消费 `imported` 行或事件 |
| 对象存储 / 病毒扫描 | 本地磁盘 + 扩展名/大小/行数限制 | 替换 `create_batch` 的存储与校验钩子 |
| 通知/消息中心 | 未接入 | 可在状态迁移后发事件，本单不发送任何外部请求 |
| Redis | 未使用 | 本单无缓存/分布式锁需求；如多实例清理任务需互斥，可加 Redis 锁 |

## 已知边界

- 报告只提供 JSON，不生成 Excel/PDF；报告中的错误明细按 200 条截断。
- `force` 只递增 `run_no` 并把行置为 `imported`，不做与上次导入的差异对比。
- 清理只处理 `committed` 批次；未提交批次的源文件由取消/人工策略处理。
- 脱敏按字段名识别，未知列名不保证被脱敏（见上）。
- CSV 仅支持 UTF-8/UTF-8-SIG；表头重复、空列名、行宽超表头、单元格超 512 字符、超行数/列数均拒绝。
- 审计转发为至少一次语义，接收端需按 `event_id` 幂等。
- 单实例部署假设；未实现多实例限流与任务队列。

## 证据

- 测试：`139 passed`（真实 PG16，2026-12-10），日志 `docs/checks/pytest-q.log`、`pytest-rA.log`。
- 迁移：`alembic upgrade head` → `downgrade base` → `upgrade head` 往返通过，见 `docs/checks/alembic-roundtrip.log`。
- 启动：真实 uvicorn 启动，`/healthz` 200、未认证请求 401，见 `docs/checks/uvicorn-smoke.log`。
