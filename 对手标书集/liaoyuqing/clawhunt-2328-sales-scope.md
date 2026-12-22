# 招商数据范围控制（会员空间平台 · 招商业务员工作台 v1）

本模块实现招商数据的**读取范围过滤**：所有线索 / 跟进 / 参观 / 报价 / 合同的查询
都必须经过 SQLAlchemy 查询助手 `apply_sales_scope(stmt, user, entity)` 与 FastAPI 依赖
`get_sales_scope`。顾问只能看到本人名下线索与公海线索，公海线索的手机号只显示后 4 位；
越权按 id 访问统一返回 404；跨 org 一律不可见。

技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16。
业务表统一 7 字段：`id`(UUID) / `org_id` / `site_id` / `created_at` / `created_by` /
`updated_at` / `deleted_at`(软删除)；金额一律以「分」存整数（`amount_cents`）。
配置与密钥只从环境变量读取；不引入任何向境外发送数据的第三方 SDK。

---

## 1. 安装

    python -m pip install -r requirements.txt

需要 Python 3.11 及以上。测试额外依赖 `pytest`（已在 requirements.txt 内）。

## 2. 运行

    # 设置环境变量（连接串从环境变量读，代码与配置里不写死任何凭据）
    set SALES_SCOPE_DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:<port>/<dbname>
    set SALES_SCOPE_PG_SCHEMA=clawhunt_2328

    # 建表（迁移）
    alembic upgrade head

    # 起服务
    uvicorn app.main:app --host <host> --port <port>

    # 冒烟
    curl http://<host>:<port>/healthz

环境变量说明见 `.env.example`。**不要**把真实连接串写进仓库。

## 3. 测试

    # 默认用内存 SQLite，离线可跑，不需要数据库
    python -m pytest -q

    # 指定 PostgreSQL 16 测试库（真实迁移 + 真实 SQL）
    set SALES_SCOPE_TEST_DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:<port>/<dbname>
    set SALES_SCOPE_TEST_PG_SCHEMA=clawhunt_2328_test
    python -m pytest -q

    # 打印 5 角色 x 4 对象权限矩阵（每格 1 个真实用例）
    python scripts/matrix_report.py

矩阵表见 `docs/permission-matrix.md`。

## 4. 权限规则

| 角色 | 线索 | 跟进 / 参观 / 报价 / 合同 | 公海手机号 |
| --- | --- | --- | --- |
| `sales_rep` 顾问 | 本人 `owner_id` + `pool_status=public` 公海 | 挂在上述线索下的记录 | 仅后 4 位明文 |
| `sales_supervisor` 主管 | 本团队成员（部门 + 汇报线）名下 + 公海 | 同上 | 仅后 4 位明文 |
| `site_manager` 会所负责人 | 本 `site_id` 下全部 | 同上 | 不脱敏（内部角色） |
| `member_manager` 会员经理 | 只读：已交接给本人**且已签约**的企业线索 | 只读已签约合同；跟进 / 参观 / 报价不可见 | 不适用 |
| `sys_admin` 系统管理员 | 本 `org_id` 下全部 | 同上 | 不脱敏 |

公海脱敏是**整条链路**的：`/leads` 与子记录接口（`/follow-ups`、`/visits`、`/quotations`、`/contracts`）走同一套判定 —— 子记录出口前先按 `lead_id` 取所属线索，若该线索对当前用户属于公海脱敏，则子记录里的 `contact_phone` 同样只保留后 4 位明文。只在线索接口脱敏、子记录透明文属越权（本单返修 1 已修复并补回归用例）。

三条横贯所有角色的硬规则：

1. **跨 org 一律不可见**：`apply_sales_scope` 永远先加 `org_id == user.org_id`。
2. **软删除不可见**：`deleted_at` 非空的记录对所有角色都查不到。
3. **越权按 id 访问一律 404**：路由层拿不到记录就返回 404，响应体与「id 不存在」完全一致，
   不暴露记录是否存在。

## 5. 对接点

### 5.1 身份模块（S2-IAM）接口桩

本单依赖的 S2-IAM **尚未就绪**，因此用接口桩先行。桩实现见 `app/iam/stub.py`，
虚构测试数据见 `app/iam/fixtures/stub_users.json`（全部为虚构数据，不含任何真实个人信息
或企业信息）。

桩的令牌格式是 `stub:<user_uuid>`，解析出该用户的角色、org、site、部门、汇报线，
并按汇报线展开出团队成员集合。真实身份模块就绪后，只需把环境变量切过去：

    set SALES_SCOPE_IAM_PROVIDER=http
    set SALES_SCOPE_IAM_BASE_URL=<身份模块服务地址>
    set SALES_SCOPE_IAM_TOKEN=<服务间令牌>

业务代码、查询助手、路由都不需要改动。

**真实身份模块需要提供的两个接口**（本单只消费，不实现，见 `app/iam/http_client.py`）：

| 方法 | 路径 | 返回 | 用途 |
| --- | --- | --- | --- |
| GET | `/api/v1/iam/users/me` | 用户档案：`id` / `org_id` / `site_id` / `role` / `department_id` / `reports_to_user_id` | 解析当前用户 |
| GET | `/api/v1/iam/users/{user_id}/team` | `{"member_ids": [...]}` | 主管的团队成员集合（部门 + 汇报线） |

### 5.2 上游业务表

本单自带 `sales_lead` / `sales_follow_up` / `sales_visit` / `sales_quotation` /
`sales_contract` 五张表的模型与迁移（`app/models/sales.py`、`alembic/versions/0001_init.py`），
用于独立可跑。接入平台主库时，把 `app/models/sales.py` 的模型指向平台既有表即可，
`apply_sales_scope` 只依赖以下列名：`org_id` / `site_id` / `deleted_at` / `owner_id` /
`pool_status` / `handed_over_to` / `lead_id` / `status`。

### 5.3 会员经理的「签约企业」判定

「已交接给本人且已签约」由 `handed_over_to == 本人` 且该线索下存在
`status = 'signed'` 且未软删除的合同共同判定。合同表若在平台里叫别的名字或状态枚举不同，
只需改 `app/scope/query.py` 里 `_signed_contract_exists()` 一处。

## 6. 目录结构

    app/
      api/            FastAPI 依赖 get_sales_scope + 读取路由
      iam/            身份模块接入（stub / http 两种实现，接口一致）
      models/         业务模型（统一 7 字段 + 软删除）
      scope/          范围过滤核心：policy / query / masking
    alembic/          迁移
    docs/             权限矩阵表
    scripts/          matrix_report.py：把矩阵跑成表打印
    tests/            单元测试（矩阵 20 格 + AC2/AC3/AC4 + 反向对照 + 接口层）

## 7. 安全说明

- 仓库与本文档不含任何真实个人信息、企业信息或凭据；测试数据全部虚构（企业名统一以
  「虚构企业」开头，手机号使用 `000-0000-xxxx` 测试号段）。
- 所有连接串、令牌、密钥只从环境变量读取，代码内无硬编码。
- 未引入任何向境外发送数据的第三方 SDK；依赖仅限 FastAPI / SQLAlchemy / Alembic / psycopg /
  pydantic / httpx / pytest 这些通用库。
