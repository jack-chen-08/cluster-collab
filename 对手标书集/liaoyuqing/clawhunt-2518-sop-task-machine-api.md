# 会员空间平台 · SOP 待办状态机与执行接口（S3-SOP-009）

后端 API 实现：SOP 待办任务的状态机、执行接口、流转事件记录与审计日志。
技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（pgvector）/ Redis。

## 1. 交付范围

| 交付物 | 位置 |
| --- | --- |
| 状态机代码 | `app/sop/state_machine.py` |
| 执行接口 | `app/sop/service.py` + `app/api/routes.py` |
| `sop_task_event` 迁移（独立 revision） | `migrations/versions/0001_sop_task_event.py` |
| 本地替身表（独立前置 revision，不属于本单新增） | `migrations/versions/0000_sop_local_stubs.py` |
| 测试 | `tests/`（pytest，真实 PostgreSQL 16） |
| 实测日志 | `docs/checks/` |

## 2. 依赖与安装

```bash
python -m venv .venv
.venv/Scripts/pip install -r requirements.txt      # Windows
pip install -r requirements-dev.txt                # 含 pytest-cov
```

`requirements.txt` 固定版本：`fastapi==0.115.6`、`uvicorn==0.34.0`、`SQLAlchemy==2.0.36`、
`alembic==1.14.0`、`psycopg[binary]==3.2.3`、`pydantic==2.10.4`、`redis==5.2.1`、
`httpx==0.27.2`、`pytest==8.4.2`。无任何向境外发送数据的第三方 SDK。

## 3. 配置（只从环境变量读取）

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `SOP_DATABASE_URL` | 是 | SQLAlchemy 连接串，`postgresql+psycopg://<user>:<password>@<host>:5432/<db>` |
| `SOP_TEST_DSN` | 测试用 | 与 `SOP_DATABASE_URL` 同格式；不设置则 PG 相关用例跳过 |
| `SOP_REDIS_URL` | 否 | Redis 连接串，需要认证时把口令写在 userinfo 段；不设置或不可达则缓存降级为直连数据库 |
| `SOP_AUDIT_MODE` | 否 | `db`（默认，本地 `audit_log` 表落库）/ `http`（S2-AUDIT 对接桩） |
| `SOP_AUDIT_BASE_URL` | 否 | `http` 模式下的审计服务地址 |
| `SOP_OUTPUT_VALIDATOR_MODE` | 否 | `local`（默认，本地表单校验）/ `http`（S3-SOP-010 对接桩） |
| `SOP_OUTPUT_VALIDATOR_BASE_URL` | 否 | `http` 模式下的输出表单服务地址 |
| `SOP_IDENTITY_HMAC_SECRET` | 生产必填 | 身份断言 HMAC 密钥；未配置时写接口一律 503 `identity_secret_missing`（fail closed） |
| `SOP_AUDIT_TIMEOUT_SECONDS` | 否 | 审计 HTTP 桩超时，默认 3.0 秒 |
| `SOP_VALIDATOR_TIMEOUT_SECONDS` | 否 | 输出表单 HTTP 桩超时，默认 3.0 秒 |
| `SOP_ALLOW_INSECURE_HTTP` | 否 | 默认 `false`：外部服务地址必须是 https，置 `true` 才允许 http（仅内网联调） |
| `SOP_SKIP_LOCAL_STUBS` | 否 | 迁移用：置 `1` 时 `0000_sop_local_stubs` 不创建任何本地替身表（严格集成模式）；默认逐表检测，已有表自动跳过 |

参考 `docs/design/state-machine.md` 的「对接点」一节了解外部依赖边界。

## 4. 数据库迁移

```bash
export SOP_DATABASE_URL='postgresql+psycopg://<user>:<password>@<host>:5432/<db>'
python -m alembic upgrade head
python -m alembic downgrade base   # 仅限本地独立运行的可丢弃库
```

`migrations/env.py` 只从 `SOP_DATABASE_URL` 读取连接串，`alembic.ini` 内不写连接串。
迁移链为三个 revision，各管各的表：

| revision | 表 | 归属 |
| --- | --- | --- |
| `0000_sop_local_stubs` | `sop_task`、`sop_task_dependency`、`sop_step_template`、`audit_log` | **本地替身，不属于本单新增**；为脱离主系统独立运行而建，逐表按需创建 |
| `0001_sop_task_event`（本单交付） | 仅 `sop_task_event` 及其 4 个索引 | 本单新增，唯一依赖 `sop_task.id` 外键 |
| `0002_sop_identity_nonces` | 仅 `sop_identity_nonces` | 本单身份断言防重放新增 |

`sop_task_event` 不与其他替身表混在同一个 revision；`0000` 只是它在本仓库独立运行时的前置。
`0000` 同时安装 pgvector 扩展（已存在则不变）。`audit_log` 是 S2-AUDIT 未就绪时的本地替身，
`sop_task` / `sop_task_dependency` / `sop_step_template` 是为独立运行提供的替身；集成时均以主系统表为准。

独立运行（全新库）的预期输出：

```
INFO  [alembic.runtime.migration] Running upgrade  -> 0000_sop_local_stubs, 仅本地独立运行使用的替身表（不属于本单交付的新增表）。
INFO  [alembic.runtime.migration] Running upgrade 0000_sop_local_stubs -> 0001_sop_task_event, SOP 待办事件表（本单新增表，独立 revision）。
INFO  [alembic.runtime.migration] Running upgrade 0001_sop_task_event -> 0002_sop_identity_nonces, 身份断言 nonce 表
```

### 4.1 集成到已有表的库

若库中已有 `sop_task`、`sop_task_dependency`、`sop_step_template`、`audit_log`（由主系统或其他工单创建）：

1. 确认四张表在当前 `search_path` 可见，且 `sop_task.id` 是 UUID 主键、统一列与 `app/db/models.py` 契约一致；`sop_task_event.task_id` 的外键指向它。
2. 在同一库执行 `SOP_SKIP_LOCAL_STUBS=1 python -m alembic upgrade head`（PowerShell 用 `$env:SOP_SKIP_LOCAL_STUBS='1'`）。严格集成模式下 `0000` 不建任何替身表，只登记 revision；`0001` 只建 `sop_task_event`，`0002` 只建 `sop_identity_nonces`。
3. 未设置 `SOP_SKIP_LOCAL_STUBS` 时也会逐表用内省检测：已存在的表原样跳过、不改列/索引/数据，只创建缺失的替身表。两种方式都不会触发「表已存在」失败。
4. 集成库只做前滚。需要只撤回本单时执行 `python -m alembic downgrade 0000_sop_local_stubs`：只删 `sop_task_event` 与 `sop_identity_nonces`，四张替身表保留。`downgrade base` 仅用于本地可丢弃库；且 `0000` 只删除本 revision 建出的带归属注释的替身表，不会删除外部拥有的表。

迁移契约实测见 `docs/checks/16-migration-contract.log`：全新 schema 的 revision 隔离、已有四表 + 数据保留的集成升级、`SOP_SKIP_LOCAL_STUBS=1` 三种场景。

## 5. 启动服务

```bash
export SOP_DATABASE_URL='postgresql+psycopg://<user>:<password>@<host>:5432/<db>'
python -m uvicorn app.api.app:app --port 8000
```

预期输出（启动后进程持续监听 8000 端口，监听地址由部署环境决定，本文不打印地址）：

```
INFO:     Started server process [12345]
INFO:     Application startup complete.
```

## 6. 运行测试

测试跑在真实 PostgreSQL 16 上（不提供 SQLite 替身）；本轮实测 PostgreSQL 16.16、pgvector 1.0.0。

```bash
export SOP_DATABASE_URL='postgresql+psycopg://<user>:<password>@<host>:5432/<db>'
export SOP_TEST_DSN=$SOP_DATABASE_URL
export SOP_REDIS_URL='redis://redis.internal:6379/0'   # 需要认证时在主机前加 userinfo 段
python -m pytest tests -o addopts= -p no:cacheprovider -q
```

预期输出：

```
189 passed, 2 skipped in 48.51s
```

2 个 skip 都来自 `tests/test_cache.py`：未设置 `SOP_REDIS_URL` 时 Redis 缓存用例跳过（缓存降级为直连数据库），
其余 189 条全部通过（含 3 条真实 PostgreSQL 迁移契约用例），其中包含需要真实 PostgreSQL 16 的用例。

不连数据库、不设置任何环境变量也能跑的离线套件（只验证状态机矩阵本身）：

```bash
python -m pytest tests/test_state_machine_offline.py -q
```

预期输出：

```
65 passed in 0.22s
```

一键产出全部证据日志（迁移往返 + 分套件测试 + 汇总）：

```bash
python scripts/run_checks.py --pg
```

预期输出：

```
migration-downgrade: exit=0
migration-upgrade: exit=0
ac1: exit=0
ac2: exit=0
ac3: exit=0
ac4: exit=0
ac5: exit=0
suite-api: exit=0
suite-cache: exit=0
ac4-isolation: exit=0
12-identity-assertion: exit=0
14-http-stub: exit=0
16-migration-contract: exit=0
13-offline-state-machine: exit=0
15-all-suite: exit=0
RESULT: PASS
```

其它证据脚本：

```bash
python scripts/report_matrix.py     # -> docs/checks/ac1-matrix.txt
python scripts/report_evidence.py   # -> docs/checks/ac-rules.txt
python scripts/pg_migration_check.py # -> docs/checks/migration-pg.txt
```

## 7. 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| `POST` | `/api/sop/tasks/{id}/start` | todo → in_progress |
| `POST` | `/api/sop/tasks/{id}/complete` | in_progress → done；body `{output, checklist_state}` |
| `POST` | `/api/sop/tasks/{id}/skip` | todo/in_progress → skipped；body `{reason}` |
| `POST` | `/api/sop/tasks/{id}/block` | todo/in_progress → blocked；body `{reason, expected_unblock_date}` |
| `POST` | `/api/sop/tasks/{id}/unblock` | blocked → in_progress |
| `POST` | `/api/sop/tasks/{id}/reopen` | done/skipped → todo；仅主管 |
| `GET` | `/api/sop/tasks/{id}` | 查询任务 |
| `GET` | `/api/sop/tasks/{id}/events` | 流转事件列表 |

### 7.1 身份断言（HMAC 签名，禁止裸 X-Actor-Id 冒名）

写接口要求四个请求头同时出现，缺一不可。头名常量在 `app/identity.py`（`HEADER_ACTOR_ID`、
`HEADER_TIMESTAMP`、`HEADER_NONCE`、`HEADER_SIGNATURE`），服务在 `app/api/deps.py` 的
`verify_identity` 中按下列名称读取：

| 请求头（精确名称） | 说明 |
| --- | --- |
| `X-Actor-Id` | 操作人标识，**独立请求头**；不是 JWT，也不是从签名或其他头解析出来的。服务直接读取该头，只有在 HMAC 校验通过后才信任它（它已被绑定为 canonical 第 3 行） |
| `X-Identity-Timestamp` | Unix 秒级时间戳字符串，允许 ±300 秒偏差 |
| `X-Identity-Nonce` | 随机串（≤128 字符），落库唯一索引，防重放 |
| `X-Identity-Signature` | `HMAC-SHA256(secret, canonical)` 小写 hex，密钥只从环境变量 `SOP_IDENTITY_HMAC_SECRET` 读取 |

canonical 串为 `METHOD\nPATH\nACTOR_ID\nTIMESTAMP\nNONCE`（用换行符 `\n` 连接，METHOD 大写，PATH 为不含查询串的路径）。
签名绑定方法与路径，把 start 的签名用到 skip 上会失败。

**可照抄的签名示例。** 以 `POST /api/sop/tasks/00000000-0000-4000-8000-000000000001/start` 为例，
`actor_id=user-executor-001`、`timestamp=1760000000`、`nonce=8f0c2c1e9b7a4d3e8f6a1b2c3d4e5f60` 时，
canonical 串就是下面 5 行原文（行间各一个换行符，末尾没有换行）：

```text
POST
/api/sop/tasks/00000000-0000-4000-8000-000000000001/start
user-executor-001
1760000000
8f0c2c1e9b7a4d3e8f6a1b2c3d4e5f60
```

可照抄的 Python 签名代码（运行环境需已设置 `SOP_IDENTITY_HMAC_SECRET`，代码中不落密钥）：

```python
import hashlib, hmac, os, time, uuid

method = "POST"
path = "/api/sop/tasks/00000000-0000-4000-8000-000000000001/start"
actor_id = "user-executor-001"
timestamp = str(int(time.time()))
nonce = uuid.uuid4().hex
canonical = "\n".join([method, path, actor_id, timestamp, nonce])
signature = hmac.new(
    os.environ["SOP_IDENTITY_HMAC_SECRET"].encode("utf-8"),
    canonical.encode("utf-8"),
    hashlib.sha256,
).hexdigest()
headers = {
    "X-Actor-Id": actor_id,
    "X-Identity-Timestamp": timestamp,
    "X-Identity-Nonce": nonce,
    "X-Identity-Signature": signature,
}
```

上面的四个 `headers` 键就是一次写请求要带的全套身份头。若沿用旧的 `X-Timestamp` / `X-Nonce` /
`X-Signature` 名称，服务会返回 401 `identity_assertion_missing`，且 `detail.missing_headers` 会列出实际缺少的
`X-Identity-Timestamp`、`X-Identity-Nonce`、`X-Identity-Signature`。

校验顺序与失败语义：

1. `SOP_IDENTITY_HMAC_SECRET` 未配置 → **503 `identity_secret_missing`**（fail closed，绝不降级为信任裸头）；
2. 四个头缺失 → **401 `identity_assertion_missing`**（响应 detail 列出缺哪些头）；
3. 时间戳偏差超过 ±300 秒 → **401 `timestamp_expired`**；
4. 签名不匹配 → **401 `signature_invalid`**；
5. nonce 已用过（唯一索引冲突）→ **401 `nonce_replayed`**。

签名通过后仍按业务权限判定：操作人不是执行人/被委托人/主管，或非主管执行 reopen → **403 `forbidden`**。
401 表示「你不是你声称的人」，403 表示「你是，但没这个权限」，两者不混用。

错误响应体：`{"code": "...", "message": "...", "detail": {...}}`。

| 状态码 | code | 触发条件 |
| --- | --- | --- |
| 409 | `illegal_transition` | 当前状态不允许该动作 |
| 422 | `business_rule_violation` | 原因缺失 / 少于 5 字、必填检查项未勾选、output 不合表单 |
| 403 | `forbidden` | 操作人不是执行人 / 被委托人 / 主管，或非主管执行 reopen |
| 404 | `task_not_found` | 任务不存在或已软删除 |
| 401 | `identity_assertion_missing` / `timestamp_expired` / `signature_invalid` / `nonce_replayed` | 身份断言缺失或校验失败（见 7.1） |
| 503 | `identity_secret_missing` | `SOP_IDENTITY_HMAC_SECRET` 未配置（fail closed） |
| 502/503 | `remote_service_failed` / `remote_service_unavailable` | 审计或输出表单外部服务返回错误 / 不可达 |

## 8. 状态机

```
todo ──start──▶ in_progress ──complete──▶ done
  │                  │
  ├──skip──▶ skipped │──skip──▶ skipped
  ├──block──▶ blocked ◀──block──┘
  │                │
  │                └──unblock──▶ in_progress
  └──reopen(主管)──▶ todo ◀──reopen(主管)── done / skipped
```

合法流转 9 条，非法组合 21 条，全部返回 409。矩阵见 `docs/checks/ac1-matrix.txt`。

## 9. 外部依赖与 mock 边界

| 依赖工单 | 本单做法 | 替换点 |
| --- | --- | --- |
| S2-AUDIT（审计日志） | 本地 `audit_log` 表落库（`app/audit/service.py` `DbAuditSink`） | 置 `SOP_AUDIT_MODE=http` 后由 `HttpAuditSink` 转发到 `POST {base_url}/api/v1/audit/events` |
| S3-SOP-010（步骤输出表单校验） | 本地表单校验器（`app/sop/output_validator.py` `LocalOutputValidator`） | 置 `SOP_OUTPUT_VALIDATOR_MODE=http` 后由 `HttpOutputValidator` 转发到 `POST {base_url}/api/v1/sop/output-forms/validate` |
| Redis | 步骤模板缓存（`app/sop/cache.py`），未配置或不可用时自动降级为直连数据库 | `SOP_REDIS_URL` |

两个 HTTP 桩是**真转发实现**（标准库 `urllib.request`，无第三方 SDK）：

- 地址只允许 https（`SOP_ALLOW_INSECURE_HTTP=true` 才放行 http 内网联调地址）；
- 超时可配（`SOP_AUDIT_TIMEOUT_SECONDS` / `SOP_VALIDATOR_TIMEOUT_SECONDS`，默认 3.0 秒）；
- 失败语义：连接不上/超时 → 503 `remote_service_unavailable`，对方 5xx 或响应不是合法 JSON → 502 `remote_service_failed`；
- 事务回滚：审计或输出校验失败时本次流转整体回滚，任务状态与事件数保持不变（见 `tests/test_http_stubs.py`）。
- 默认 `db` 模式写入的 `audit_log` 是本地替身表（`0000_sop_local_stubs`，S2-AUDIT 未就绪）；接入 S2-AUDIT 的库已有自己的 `audit_log` 时按 4.1 跳过替身，并切到 `SOP_AUDIT_MODE=http`。

测试用 `monkeypatch` 替换 `urllib.request.urlopen`，因此跑测试**零外发**，同时断言了目标 URL、超时值与回滚行为；
默认（未开 http 模式）下一次 `urlopen` 都不应发生，用例以「一调用就抛异常」的假 urlopen 证明这一点。

## 10. 数据表

全部业务表含统一列：`id`(UUID)、`org_id`、`site_id`、`created_at`、`created_by`、
`updated_at`、`deleted_at`（软删除）。金额类字段不在本单范围。

| 表 | 说明 | 归属 / 迁移 |
| --- | --- | --- |
| `sop_task` | 待办任务，状态字段 `status`，被 `sop_task_event.task_id` 外键引用 | 其他工单主表；本仓库为独立运行建了本地替身（`0000_sop_local_stubs`），集成时用已有表 |
| `sop_task_event` | **本单交付新增**：每次流转一条，含操作人、前后状态、原因、时间等 | 本单 `0001_sop_task_event`，独立 revision |
| `sop_task_dependency` | 依赖步骤登记，前置完成/跳过后生成后继待办 | 其他工单主表；`0000` 本地替身 |
| `sop_step_template` | 步骤模板定义（skippable / 必填检查项 / 输出表单） | 其他工单主表；`0000` 本地替身 |
| `audit_log` | 审计日志落库，S2-AUDIT 未就绪时的本地替身实现 | 其他工单主表（S2-AUDIT）；`0000` 本地替身，不是本单新增表 |
| `sop_identity_nonces` | 已用 nonce（`nonce` 唯一索引），用于防重放 | 本单身份断言新增，`0002_sop_identity_nonces` |

`0001_sop_task_event` 只建 `sop_task_event`，不再顺带创建上述四张替身表；集成库的执行步骤见 4.1。

## 11. 数据与保密

测试数据全部虚构（`user-executor-001` / `user-delegate-002` / `user-supervisor-003` 等），
不含任何真实个人信息或企业信息；仓库与文档中不含客户名称、口令或内网地址。

## 12. 目录结构

```
app/
  api/        FastAPI 路由、请求响应模型、依赖（含身份断言）
  audit/      审计日志（本地落库 + HTTP 桩）
  identity.py HMAC 签名与校验（canonical 串、时间窗、nonce）
  db/         声明式模型、会话工厂
  sop/        状态机、执行服务、事件、缓存、输出校验
migrations/  Alembic 迁移（0000 本地替身 → 0001 仅 sop_task_event → 0002 身份 nonce）
scripts/     证据与校验脚本
tests/       pytest 用例（AC1-AC5 + 接口 + 缓存 + PG 专项 + 离线状态机 + 身份断言 + HTTP 桩 + 迁移契约）
docs/checks/ 实测日志与矩阵证据
```
