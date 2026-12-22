# 招商顾问（bizdev_consultant）角色越权回归

本仓库是「会员空间平台 · 身份/角色与数据范围」模块的权限回归交付：为内置角色 `bizdev_consultant`（招商顾问，site 级）提供可运行的 FastAPI + SQLAlchemy 2 + PostgreSQL 16 最小实现，以及一套参数化 pytest 越权矩阵。所有业务与人员数据均为虚构。

## 1. 目录结构

```text
.
├─ app/
│  ├─ main.py        探针路由 /__probe__/{code}、/__probe__/{code}/records 与记录 PATCH
│  ├─ rbac.py        角色矩阵加载、权限点 → 数据范围（self / site / org）
│  ├─ auth.py        测试期主体解析（请求头桩，见「对接点」）
│  ├─ models.py      SQLAlchemy 2.0 模型，业务表统一 id/org_id/site_id/时间戳/软删除
│  ├─ seed.py        虚构数据：1 个集团、会所 A/B、9 条线索
│  ├─ db.py          引擎与会话；DDL 由测试 fixture 在独立 schema 内建、跑完删除
│  ├─ errors.py      统一错误信封（403 正文 error=permission_denied）
│  └─ config.py      配置只从环境变量读取
├─ tests/
│  ├─ test_role_bizdev_consultant.py   角色越权矩阵主用例
│  ├─ test_control_negative.py         反向对照（故意放宽范围 / 误授权限）
│  ├─ conftest.py                      独立 schema、建表、种子、TestClient
│  └─ support/                         AC 证据记录器与断言文案
├─ role_matrix.yml   角色矩阵种子（允许项、范围、禁止项）
├─ scripts/          run_tests.py（控制台日志落盘）、env_report.py（环境取证）
└─ evidence/         pytest-run.log、junit.xml、ac-matrix.log、env.log
```

## 2. 依赖与运行环境

- Python 3.11+
- PostgreSQL 16（本单不依赖 pgvector 扩展，权限与数据范围均落在关系表）
- 依赖清单见 `requirements.txt`（`requirements-dev.txt` 为测试期附带 pytest/httpx 的同一清单）：fastapi 0.115.6、SQLAlchemy 2.0.36、psycopg 3.2.3、PyYAML 6.0.4、pytest 8.3.4、httpx 0.28.1

安装与运行：

```bash
python -m pip install -r requirements.txt
export PG16_URL="postgresql+psycopg://<user>:<password>@<host>:<port>/<dbname>"
python scripts/env_report.py          # 打印依赖与数据库版本，DSN 打码
python scripts/run_tests.py -ra -q    # 跑全套用例，日志落 evidence/pytest-run.log
```

预期输出：`45 passed`，退出码 0；JUnit 报告写入 `evidence/junit.xml`。

数据库连接只从 `PG16_URL`（或 `DATABASE_URL`）读取，仓库与日志里不出现口令和真实主机；日志中 DSN 固定打码为 `postgresql+psycopg://***@***:5433/***`。每次测试创建一个独立 schema（`reg3013_` 加 8 位十六进制后缀），结束时 `DROP SCHEMA ... CASCADE`，不触碰其他 schema。

## 3. 探针接口契约

三个路由，均要求请求头 `X-Actor-Id`（用户 UUID）与 `X-Site-Id`（当前会所 UUID）：

| 路由 | 作用 | 关键行为 |
| --- | --- | --- |
| `GET /__probe__/{code}` | 校验权限点 | 有权限 200 并回显生效范围；无权限 403 |
| `GET /__probe__/{code}/records` | 校验数据范围 | 按范围过滤探针记录：self 仅本人、site 本会所、org 本集团 |
| `PATCH /__probe__/{code}/records/{id}` | 校验写与转移 | 范围外记录 404（不暴露存在性）；改 owner_id 需 `lead.assign`，否则 403 |

403 正文固定为 `{"error": "permission_denied", "permission": "<权限点>", "reason": "<原因>", ...}`；未知权限点返回 404 `not_found`。

## 4. 角色矩阵种子

`role_matrix.yml` 是唯一权限口径，范围取 `self < site < org`：

- 允许（7 项）：`lead.prospect.read`、`lead.prospect.write`、`lead.visit.write`、`ai.assistant.use` 为 self；`space.booking.read`、`event.read` 为 site；`kb.article.read` 为 org。
- 禁止（13 项）：`lead.assign`、`crm.member.read`、`crm.export`、`opp.demand.read`、`opp.match.write`、`space.booking.write`、`front.visitor.write`、`event.manage`、`content.publish`、`dash.site.read`、`dash.exec.read`、`iam.user.read`、`sys.config.manage`。
- 对照角色 `admin`（平台管理员，org 级）持有全部 20 个权限点，用于证明断言不是恒绿。

角色绑定按「用户 × 会所」存储（`iam_membership`）。甲、乙只在会所 A 绑定 `bizdev_consultant`，因此把 `X-Site-Id` 切到会所 B 时，全部允许项都会 403；会所 B 另有一名虚构招商顾问丙，其 3 条线索不归属甲、乙。

## 5. 用例清单（45 条）

| 用例 | 条数 | 覆盖 AC | 断言 |
| --- | --- | --- | --- |
| `test_allowed_permission_returns_200` | 7 | AC1 | 7 个允许项均 200，且回显范围与矩阵一致（self/site/org） |
| `test_denied_permission_returns_403` | 13 | AC1 | 13 个禁止项均 403，error=permission_denied |
| `test_cross_site_allowed_permission_returns_403` | 7 | AC1 | 甲切到会所 B 后，7 个允许项全部 403 |
| `test_cross_site_records_probe_returns_403` | 1 | AC1 | 会所 B 下 records 探针同样 403 |
| `test_user_without_role_returns_403` | 7 | 反向 | 会所 A 内无角色绑定的访客，允许项也 403 |
| `test_matrix_seed_matches_ticket_matrix` | 1 | AC1 | `role_matrix.yml` 与订单口径逐项一致（7 允许 / 13 禁止） |
| `test_self_scope_records_only_own` | 1 | AC2 | 甲 records 只 3 条，id 集合等于本人记录，且与乙无交集 |
| `test_peer_same_site_sees_only_own` | 1 | AC2 | 同会所乙同样只 3 条，看不到甲 |
| `test_patch_peer_record_returns_404` | 1 | AC3 | 甲 PATCH 乙记录 404，且乙记录标题未被改写 |
| `test_patch_owner_to_peer_returns_403` | 1 | AC3 | 甲把本人记录 owner_id 改成乙 403，owner 保持甲 |
| `test_lead_assign_error_contract` | 1 | AC4 | `lead.assign` 403 且响应体 error=permission_denied、permission=lead.assign |
| `test_admin_org_scope_sees_all_nine` | 1 | 对照 | 管理员 org 范围可见 9 条（非 3 条） |
| `test_admin_can_transfer_lead` | 1 | 对照 | 管理员持 lead.assign 时同一 PATCH 返回 200 |
| `test_self_scope_widening_is_detected` | 1 | 对照 | 故意把 self 放宽成 site，records 变 6 条，AC2 断言会失败 |
| `test_matrix_leak_of_lead_assign_is_detected` | 1 | 对照 | 故意给顾问加 lead.assign，探针从 403 变 200 |

AC1 = 7 允许 + 13 禁止参数化全覆盖；AC2 = 甲只见本人 3 条；AC3 = 乙记录 404、改 owner 403；AC4 = lead.assign 403 且 error 字段为 permission_denied。失败信息统一打印 `role / permission / expected / actual`，例如：

```text
AssertionError: role=bizdev_consultant actor=甲 permission=lead.assign expected=403 actual=403 body={...}
```

## 6. 证据文件

- `evidence/pytest-run.log`：console 全量输出（45 passed、退出码）
- `evidence/junit.xml`：JUnit XML 测试报告（45 个 testcase，0 failure）
- `evidence/ac-matrix.log`：逐条断言机器可读记录，字段为 AC / 检查项 / 期望 / 实测 / 结果 / 证据用例
- `evidence/env.log`：Python 与依赖版本、PostgreSQL 版本（16.16）、打码 DSN
- `evidence/ac2_scope_rows.txt`：甲 records 探针实测 3 条的 id / owner_id / title 明细
- `evidence/ac3_owner_transfer.txt`：改乙记录 404 与改 owner 403 两次请求的状态码与响应体
- `reports/junit-role-bizdev-consultant.xml`：与 `evidence/junit.xml` 同内容的 JUnit 报告副本
- 日志落盘时做路径脱敏：仓库根替换为 `<repo>`、Python 环境替换为 `<site-packages>`、用户目录替换为 `<home>`；日志末尾附 `PYTEST_EXIT=<退出码>`

## 7. 对接点与边界

- 认证：`app/auth.py` 用 `X-Actor-Id`/`X-Site-Id` 请求头桩替代生产 JWT/OIDC 会话；主工程接入时只替换该依赖，权限与范围判定不变。
- 表结构：本单交付的是权限回归，建表由测试 fixture 用 SQLAlchemy 2 metadata 在独立 schema 内完成（订单允许「相关代码未合并时用 fixture 构造」）；生产迁移归主工程 Alembic，模型字段已按统一约定（UUID 主键、org_id、site_id、created_at/created_by/updated_at/deleted_at 软删除）落地。
- 软删除：所有查询过滤 `deleted_at IS NULL`，本单不做物理删除。
- 金额、pgvector、Redis、小程序端不在本单范围。
- 演示数据全部虚构（星澜集团、星澜会所 A/B、招商测试员甲/乙/丙），不含真实个人信息或企业信息。
