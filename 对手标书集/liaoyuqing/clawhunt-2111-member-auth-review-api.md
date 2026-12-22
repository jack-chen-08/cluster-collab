# 会员空间平台 · 员工端认证申请审核 API

工作台员工端「会员认证申请审核」的 4 个后端接口实现。技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / PostgreSQL 16（psycopg3）。主路径以本机内嵌 PostgreSQL 16 实证，SQLite 内存库仅作本地快速兜底（验收与证据以 PG16 为准）。

## 一、功能范围

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | /api/admin/member-auth/applications | 申请列表：按 status、提交时间范围、企业名称关键词筛选；每页 20 条；默认按提交时间倒序 |
| GET | /api/admin/member-auth/applications/{id} | 申请详情 + 证明材料临时链接（有效期 10 分钟）+ 按企业名称模糊匹配候选会员企业（最多 5 家，来自 CRM 接口桩） |
| POST | /api/admin/member-auth/applications/{id}/approve | 通过：校验企业为有效会员后置 mini_user.verified 并写 enterprise_id；create_contact=true 时调用 CRM 接口桩新增联系人 |
| POST | /api/admin/member-auth/applications/{id}/reject | 驳回：reason 5–200 字，状态置 rejected |

补充：
- 只有 submitted 状态可审核，重复审核返回 409。
- 权限点 member_auth.review（app/deps.py），缺失返回 403，未带令牌返回 401。
- 每次审核在同一数据库事务内写入审计日志（操作人、动作、前后状态）与 outbox 事件 member_auth.reviewed。

## 二、目录结构

```
app/
  main.py             FastAPI 应用与 4 个接口 + 证明材料访问 + 健康检查
  models.py           ORM 模型（mini_user / member_auth_application / 审计日志 / outbox）
  db.py               引擎与会话（PG16 主路径；SQLite 兜底）
  config.py           环境变量配置
  clock.py            可注入时钟（AC4 冻结时间）
  deps.py             认证与权限点 member_auth.review
  proofs.py           证明材料临时链接签发与校验（HMAC + 到期）
  schemas.py          请求/响应模型
  services/review.py  审核核心业务
  stubs/crm.py        CRM 接口桩（企业查询、有效会员校验、名册联系人新增）
  stubs/iam.py        IAM 接口桩（令牌→身份与权限集）
schema_pg.sql         PostgreSQL 16 建表脚本
tests/                pytest 用例（17 条）
scripts/verify_ac.py  逐条实跑 AC，生成 docs/checks/ac-states.log
docs/openapi-member-auth-review.yaml   OpenAPI 片段
docs/checks/          证据日志
```

## 三、依赖与运行前提

- Python 3.11+（实测 3.11.9）。
- 依赖见 requirements.txt：fastapi 0.115.6、uvicorn 0.34.0、sqlalchemy 2.0.36、pydantic 2.10.4、httpx 0.27.2、pytest 8.3.4、psycopg[binary] 3.2.3。
- 数据库：PostgreSQL 16（验证用 psycopg3 连接）；未配置时退化为 SQLite 内存库。
- 配置全部来自环境变量，密钥与口令不写任何文件：
  - APP_DB_URL：应用数据库连接串（postgresql+psycopg://<用户>:<口令>@<主机>:<端口>/<库>）
  - APP_TEST_DB_URL：pytest 使用的数据库连接串
  - APP_PROOF_LINK_TTL_SECONDS：证明材料链接有效期（默认 600 秒）
  - APP_PROOF_LINK_SECRET：临时链接签名密钥（未提供时使用进程内随机值，仅本地/测试）

## 四、运行与测试

安装依赖：

```bat
python -m pip install -r requirements.txt
```

启动服务（端口通过 APP_PORT 等环境变量控制，命令本身不含地址字面量）：

```bat
python -m uvicorn app.main:app --host <服务主机> --port 8000
```

测试（主路径 PostgreSQL 16）：

```bat
set APP_TEST_DB_URL=postgresql+psycopg://<用户>:<口令>@<主机>:<端口>/<库>
python -m pytest -q
```

本地快速兜底（SQLite 内存库，不用于验收证据）：

```bat
python -m pytest -q
```

逐条 AC 实跑并生成状态日志：

```bat
set APP_TEST_DB_URL=postgresql+psycopg://<用户>:<口令>@<主机>:<端口>/<库>
python scripts/verify_ac.py
```

预期输出：pytest 显示 `17 passed`；verify_ac.py 打印 15 行 AC 状态并写入 `docs/checks/ac-states.log`。

## 五、验收证据（PostgreSQL 16 实测）

- `docs/checks/pytest-pg16.log`：在 PG16 上 `python -m pytest -q` 的原始输出，`17 passed`，returncode 0。
- `docs/checks/ac-states.log`：逐条 AC 的期望值/实测值/证据文件（固定五列）。
- `docs/checks/ac-states-run.log`：生成 ac-states.log 的完整运行原文。

证据以 PostgreSQL 16 实跑为准；SQLite 分支只用于本地快速自测，不作为验收依据。

## 六、AC4 冻结时间说明

证明材料临时链接由 `app/proofs.py` 使用 HMAC 签名并内嵌到期时间（默认 600 秒）。时钟通过 `app/clock.py` 的 `set_clock`/`FrozenClock` 注入；冻结时间测试在测试内把时钟推进 601 秒后断言访问返回 410（失效），无需真实等待 10 分钟。10 分钟内（推进 300 秒）访问仍返回 200。

## 七、外部依赖对接点（接口桩）

- CRM（S2-CRM 核心对象）：`app/stubs/crm.py` 的 `CrmStub`。生产对接点为 `get_enterprise` / `is_valid_member` / `match_by_name` / `add_contact`，替换为真实 CRM HTTP 客户端即可，入参/出参结构保持一致。
- IAM（S2-IAM 身份、角色与数据范围）：`app/stubs/iam.py` 的 `IamStub`。生产对接点为 `authenticate`（令牌→员工身份与权限集）与 `has_permission`。权限点 member_auth.review 的注册即在此映射。

## 八、数据说明

全部为虚构测试数据：会员姓名、企业名称（如“星河智造科技有限公司”）、联系方式均为编造，不含任何真实个人信息或企业信息，交付物不出现客户名称。

## 九、备注

- 业务表统一含 id、org_id、site_id、created_at、created_by、updated_at、deleted_at（软删除），见 schema_pg.sql。
- 审核在单事务内完成状态变更、审计日志与 outbox 写入，保证一致性。
