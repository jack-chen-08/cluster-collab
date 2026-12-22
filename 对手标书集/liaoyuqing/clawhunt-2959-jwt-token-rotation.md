# S2-IAM-008 JWT 访问令牌：签发、校验与签名密钥轮换

本仓库实现会员空间平台「身份、角色与数据范围」模块中的访问令牌单元：RS256 JWT 的签发与校验、
JWKS 公钥发布、current/previous 双密钥轮换，以及 `users.token_version` 失效控制。
权限点不进入令牌，由服务端按数据库中的角色实时计算。

范围边界：登录、刷新令牌、会话存储、角色管理界面不在本单，属于其他工单；本仓库通过
`issue_access_token()` 与 `users` / `user_roles` 两张表的读取接口与它们对接（见「集成点」）。

## 目录结构

```
app/
  main.py               FastAPI 应用装配
  config.py             环境变量配置（Settings.from_env）
  deps.py               FastAPI 依赖：密钥、数据库会话、Redis 缓存
  db/models.py          users / user_roles 最小模型（UUID、org_id、软删除、审计列）
  db/session.py         引擎与会话工厂（URL 由外部注入）
  iam/keys.py           密钥加载、RFC 7638 kid、JWKS 渲染
  iam/tokens.py         签发 issue_access_token()、校验 verify_access_token()
  iam/token_version.py  token_version 查询与 60 秒 Redis 缓存、递增与失效
  iam/permissions.py    角色到权限点的服务端计算
  iam/router.py         JWKS、/me、/permissions 路由
scripts/gen_keys.py     生成/导出 RSA 密钥（开发与轮换用）
tests/                  74 个 pytest 用例
docs/key-rotation.md    密钥轮换与应急处置操作说明
docs/checks/acceptance.md  验收条款逐条对照（命令、边界、失败长相）
evidence/               真实执行输出（pytest 日志、JWKS 响应、claim 样例）
```

## 技术选型：为什么是 RS256

- 只有一种非对称算法：`RS256`（RSASSA-PKCS1-v1_5 + SHA-256）。校验时 `algorithms=["RS256"]` 写死，
  且解码前先比对 header 的 `alg`，`alg=none` 与 HS256 在两层都被拒绝。
- 选择 RS256 而不是 EdDSA 的原因：JWKS 消费方（网关、工作台、其他语言服务）对 RSA 公钥的支持面更广，
  `n`/`e` 两个 JWK 成员即可重建公钥；RSA 2048 满足当前合规基线，密钥由运维侧 KMS/密钥文件托管，
  HSM 与多数云 KMS 的 RS256 签名接口也更通用。EdDSA 的令牌更短，但本平台令牌不含大量声明，
  体积不是瓶颈，互通性优先。
- 密钥标识 `kid` 取公钥的 RFC 7638 SHA-256 thumbprint，不手工配置，轮换时不会出现 kid 与密钥不一致。

## 环境变量

| 变量 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `APP_JWT_ISSUER` | 是 | 无 | `iss` 值，校验时精确匹配，末尾斜杠会被去掉 |
| `APP_JWT_KEY_DIR` | 是 | 无 | 密钥目录，含 `current.pem`，可选 `previous.pem` |
| `APP_DATABASE_URL` | 是 | 无 | SQLAlchemy URL，生产为 PostgreSQL 16 |
| `APP_REDIS_URL` | 生产必填 | 无 | token_version 缓存；缺失时启动失败 |
| `APP_JWT_ACCESS_TTL_SECONDS` | 否 | 900 | 访问令牌有效期，允许 60–86400 |
| `APP_JWT_TV_CACHE_TTL_SECONDS` | 否 | 60 | token_version 缓存秒数，允许 1–300 |
| `APP_JWT_AUDIENCE` | 否 | `workbench` | `aud` 值 |
| `APP_ALLOW_IN_MEMORY_CACHE` | 否 | `0` | 仅本地开发：用进程内缓存替代 Redis |

时钟偏差固定 30 秒（`app/config.py` 的 `CLOCK_SKEW_SECONDS`），不随环境漂移。密钥与口令只从环境变量与
挂载文件读取，仓库内没有任何真实密钥、口令或客户数据。

## 准备密钥并启动

```bash
python -m venv .venv
. .venv/bin/activate            # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python scripts/gen_keys.py --out keys/current.pem   # 打印派生 kid
export APP_JWT_ISSUER=https://iam.workbench.internal
export APP_JWT_KEY_DIR=./keys
export APP_DATABASE_URL=postgresql+psycopg://iam_app@postgres:5432/iam
export APP_REDIS_URL=redis://redis:6379/0
uvicorn app.main:app
```

健康检查 `GET /healthz` 返回 `{"status":"ok"}`。表结构由迁移工单负责；本地可用
`Base.metadata.create_all()` 建表（测试即如此）。

## 测试

```bash
python -m pytest -q                 # 默认 SQLite + 进程内缓存
APP_TEST_DATABASE_URL=postgresql+psycopg://... APP_TEST_REDIS_URL=redis://... \
  python -m pytest -q               # 同一套用例跑在 PostgreSQL 16 + Redis 7 上
```

预期输出（本机实测，见 `evidence/`）：

- 默认环境：`72 passed, 2 skipped`（跳过的是真实栈集成用例）；
- PostgreSQL 16.16 + Redis 7.2.14：`74 passed`。

测试数据全部为随机 UUID 的虚构用户，不含任何真实个人信息或企业信息。

## claims 表

| claim | 类型 | 示例 | 来源 | 说明 |
| --- | --- | --- | --- | --- |
| `iss` | string | `https://iam.workbench.internal` | `APP_JWT_ISSUER` | 校验精确匹配 |
| `aud` | string | `workbench` | 配置，默认 workbench | 校验精确匹配 |
| `sub` | string (UUID) | `11111111-1111-4111-8111-111111111111` | `users.id` | 令牌主体 |
| `org` | string (UUID) | `22222222-2222-4222-8222-222222222222` | `users.org_id` | 组织隔离 |
| `sites` | array<string> | `["33333333-..."]` | 用户可访问会所 | 最多 50 个，去重保序 |
| `sites_truncated` | bool | `true` | 截断时写入 | 仅当会所超过 50 个才出现 |
| `roles` | array<string> | `["sales"]` | 角色代码 | 仅展示/引导，鉴权以库为准 |
| `tv` | int | `7` | `users.token_version` | 与库比对，递增即失效 |
| `sid` | string | `44444444-...` | 会话 ID | 支持按会话踢下线 |
| `jti` | string (UUID) | 每个令牌唯一 | 签发时生成 | 重放检测/撤销清单的钩子 |
| `iat` | int | epoch 秒 | 签发时间 | — |
| `nbf` | int | epoch 秒 | 等于 `iat` | 允许 30 秒时钟偏差 |
| `exp` | int | epoch 秒 | `iat + TTL` | 默认 900 秒 |
| `amr` | array<string> | `["pwd","otp"]` | 登录方式 | 仅允许 `pwd`/`otp`/`qr` |

超过 50 个会所时，`sites` 只放主会所并写入 `sites_truncated=true`；客户端据此调用会所目录接口
重新拉取，不把截断列表当全量。

## 校验流程（verify_access_token）

1. 读取未验签 header，`alg` 必须严格等于 `RS256`，否则 `alg_not_allowed`；
2. header 必须有 `kid`，且命中 current 或 previous 公钥，否则 `unknown_kid`；
3. `jwt.decode(..., algorithms=["RS256"])` 验签，并显式要求 13 个必需 claim；
4. 校验 `iss`、`aud`、`exp`/`nbf`（30 秒 leeway）；
5. 结构性校验：`sites` 数量与截断标志、`roles`/`amr` 取值、`tv` 非负整数；
6. 拒绝携带 `perms`/`permissions` 声明的令牌（权限点不允许进入令牌）；
7. 读取 `users.token_version`（Redis 60 秒缓存）并与 `tv` 比对，用户不存在或软删除同样拒绝。

每个拒绝路径都有稳定的 `code`（`alg_not_allowed`、`unknown_kid`、`signature_invalid`、`token_expired`、
`token_not_yet_valid`、`issuer_mismatch`、`audience_mismatch`、`claim_missing`、`claim_invalid`、
`permission_claim_present`、`token_version_mismatch`、`subject_unknown`），HTTP 层以 401 返回
`{"detail":{"code":...,"message":...}}`。

## JWKS 与轮换

`GET /api/iam/.well-known/jwks.json` 只返回公钥成员 `kty/use/alg/kid/n/e`，
`Cache-Control: public, max-age=300`。轮换期间同时返回 current 与 previous 两把公钥，签发永远只用
current。完整步骤（含紧急轮换、时间窗口计算、回滚）见 [`docs/key-rotation.md`](docs/key-rotation.md)。
密钥文件变化会在下一次请求被检测到（按 mtime 重建 KeyStore），无需重启即可切换。

## 权限点实时计算

`GET /api/iam/permissions` 校验令牌后，从 `user_roles` 读取当前角色并计算权限点；令牌里的 `roles`
只作为 `token_roles` 诊断字段返回。角色调整后无需重发令牌，下一次请求立即生效，避免「令牌带旧权限」。

## 集成点

- 登录服务：构造 `AccessTokenSubject`（user_id、org_id、site_ids、primary_site_id、roles、token_version、
  session_id、amr）后调用 `issue_access_token()`，不自行拼 JWT。
- 会话/风控服务：踢下线或改密时调用 `bump_token_version(db, cache, user_id)`，旧令牌立即失效。
- S2-INFRA：镜像只需注入环境变量并挂载密钥目录；健康检查 `/healthz`，无需额外启动参数。
- 角色管理：写 `user_roles` 表即可；权限点映射在 `app/iam/permissions.py`，替换为配置表时只改该模块。

## 已知边界

- 单元测试默认 SQLite 以便脱环境运行；真实栈用例在 PostgreSQL 16 + Redis 7 上跑过，日志见 evidence。
- 本仓库不包含登录页、刷新令牌、MFA 流程与角色管理 UI，这些属于同阶段的相邻工单。
- `scripts/gen_keys.py` 用于开发与轮换辅助；生产私钥应由 KMS/密钥管理服务托管后写入 `current.pem`。
