# 空间与租约模块权限与数据范围测试（spacelease-permission-lab）

一个可独立运行的最小 FastAPI 服务，用**接口桩**替代 S2-IAM / 空间中心等外部依赖，演示「会员空间平台」中
空间（工位/单元）与租约模块的角色权限和数据范围，并用参数化测试把权限矩阵逐格钉死。

- 运行时：Python 3.11、FastAPI、SQLAlchemy 2.0 + psycopg 3（PostgreSQL 16，见订单技术约定）
- 测试：pytest + PyYAML；权限矩阵即测试数据
- 代码质量：ruff
- CI：GitHub Actions 跑 pytest、矩阵文档一致性检查与 ruff

## 目录结构

    spacelease/            应用代码（认证桩、权限、模型、种子数据、API）
    tests/permissions/     6 角色 × 13 接口的参数化权限测试与 matrix.yaml
    tests/scope/           跨会所、行级数据范围、写权限、会员端、认证桩测试
    scripts/render_matrix.py  由 matrix.yaml 生成 docs/permission-matrix.md
    docs/permission-matrix.md 权限矩阵文档（生成物，CI 校验不漂移）
    .github/workflows/ci.yml  CI 配置

## 快速开始

要求 Python 3.11（已在 3.11.11 与 3.11.16 上实测）与 PostgreSQL 16（订单统一技术约定）。

数据库地址只从环境变量 `SPACELEASE_DATABASE_URL` 读取，默认
`postgresql+psycopg://postgres:postgres@localhost:5432/spacelease`。测试会在该库上重建表结构
（先 `drop_all` 再 `create_all`），请不要指向含有真实数据的库。演示与冒烟都可用同一变量覆盖。

准备一个 PostgreSQL 16 实例与空库（示例）：

    createdb -U postgres spacelease
    # 如默认口令不是 postgres：改为已有账号，并用 SPACELEASE_DATABASE_URL 指定自己的连接串

    python -m venv .venv
    .venv/Scripts/activate        # Windows；Linux/macOS 用 source .venv/bin/activate
    python -m pip install -r requirements.txt

启动服务：

    uvicorn spacelease.main:create_app --factory --host 0.0.0.0 --port 8000

健康检查：`GET /health` 返回 `{"status":"ok"}`，无需令牌。

跑测试（全部在 PostgreSQL 16 上执行）：

    $env:SPACELEASE_DATABASE_URL = "postgresql+psycopg://postgres:postgres@localhost:5432/spacelease"
    pytest                  # 全量：141 passed
    pytest tests/permissions -q   # 只看 6×13 权限矩阵：78 passed

只想在本机快速冒烟、不接 PostgreSQL 时，可显式指定内存 SQLite（非验收口径）：

    $env:SPACELEASE_DATABASE_URL = "sqlite+pysqlite://"

冒烟检查（对内存实例发 9 个代表性请求，打印 JSON 并返回退出码）：

    python -m scripts.smoke_check

生成 / 校验权限矩阵文档：

    python -m scripts.render_matrix            # 重写 docs/permission-matrix.md
    python -m scripts.render_matrix --check    # 只校验，CI 用

代码风格检查：

    ruff check .

## 认证与演示数据（全部为虚构数据）

认证桩读取请求头 `X-Demo-Token`，映射到 `(角色, 会所, 主体)`。可用 `X-Site-Id` 显式声明会所，
若与会所不一致返回 `403 SITE_MISMATCH`。

| 令牌 | 角色 | 会所 | 说明 |
| --- | --- | --- | --- |
| demo-token-ops-a | ops_manager 运营主管 | 云栖会所 SITE_A | 全所读写 |
| demo-token-invest-a | invest_manager 招商负责人 | SITE_A | 全所读写 |
| demo-token-consultant-1-a | invest_consultant 招商顾问 | SITE_A | 负责企业 A1 |
| demo-token-consultant-2-a | invest_consultant | SITE_A | 负责企业 A2 |
| demo-token-member-manager-1-a | member_manager 会员经理 | SITE_A | 负责会员 A1 |
| demo-token-member-manager-2-a | member_manager | SITE_A | 负责会员 A2 |
| demo-token-reception-a | receptionist 前台 | SITE_A | 只读房态 |
| demo-token-member-app-a | member_app 会员端 | SITE_A | 禁止访问后台接口 |
| demo-token-ops-b | ops_manager | 临江会所 SITE_B | 用于跨会所用例 |

演示数据：云栖会所（A1 云杉科技、A2 澜图设计、A3 未归属企业）、临江会所（B1 青禾商贸）；
租约 L1（A1/WS1，生效中）、L2（A2/WS2，生效中，2 条历史）、L3（A3/WS3，草稿）、LB1（B1/WS4）；
WS5 空闲可用于新建租约。

## 权限模型

能力：`space:read`、`space:write`、`lease:read`、`lease:write`。角色先过能力门，再按行级范围裁剪：

- 运营主管 / 招商负责人：全所可读写。
- 招商顾问：可看房态与本人负责企业（`Company.owner_consultant_id`）的租约；写操作一律拒绝。
- 会员经理：可看本人负责会员企业（`Company.member_manager_id`）的租约；房态与工位单元一律拒绝。
- 前台：只读房态与占用统计；租约、工位/单元写操作一律拒绝。
- 会员端：后台接口一律 `403 BACKEND_ONLY`。

错误约定：角色无能力 `403 FORBIDDEN`；对象在本人数据范围之外或属于其他会所 `404 NOT_FOUND`
（不区分"不存在"和"无权限"，避免枚举探测）；会员端 `403 BACKEND_ONLY`；缺失/无效令牌 `401 UNAUTHENTICATED`。

完整矩阵见 [docs/permission-matrix.md](docs/permission-matrix.md)，由 `tests/permissions/matrix.yaml` 渲染，
两者在 CI 中比对，任何一格不一致都会失败。

## 测试统计

- 全量：141 个用例，其中权限矩阵 6 角色 × 13 接口 = 78 个参数化用例
- 范围与边界：另 63 个用例覆盖跨会所、行级数据范围、写权限与校验、会员端、认证桩、矩阵完整性
- 本地实测：`pytest` 141 passed、`pytest tests/permissions` 78 passed、`ruff check .` 通过、
  `python -m scripts.render_matrix --check` 通过；原始日志在 `evidence/`，汇总见
  [docs/checks/README.md](docs/checks/README.md)

## CI

`.github/workflows/ci.yml` 在 push / pull_request 时用 Python 3.11 安装依赖，并起一个
`postgres:16` service（`SPACELEASE_DATABASE_URL` 指向它），依次执行：

1. `python -m scripts.render_matrix --check`
2. `pytest -q`（在 PostgreSQL 16 上跑全部 141 条）
3. `ruff check .`

## 说明

本项目专门用于权限与数据范围测试：业务逻辑、认证与 IAM 均为桩实现，所有会所、企业、员工、会员与
租约数据均为虚构演示数据，不包含任何真实客户信息或密钥。
