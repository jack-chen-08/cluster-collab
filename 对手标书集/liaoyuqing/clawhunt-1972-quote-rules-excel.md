# clawhunt-1972-quote-rules-excel

报价规则表 Excel 导入校验、差异对比与版本发布服务。运营人员用 Excel 维护报价规则表，
系统负责模板下载、整份校验入库、与当前生效版本做差异对比、按生效日期发布新版本，以及任一版本导出。

技术栈：Python 3.11 / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16 / openpyxl。
不使用任何在线表格服务，xlsx 读写全部由 openpyxl 在本进程内完成。

## 1. 五个接口

| 方法 | 路径 | 说明 | 权限 |
| --- | --- | --- | --- |
| GET | `/api/doc/quote-rules/template` | 下载空白 xlsx 模板，含「服务项」「阶梯价」「折扣规则」3 个 sheet、表头说明与下拉数据验证 | 无需鉴权 |
| POST | `/api/doc/quote-rules/import` | 上传 xlsx，整份校验通过后生成 draft 版本；任一错误则整份不入库并返回错误清单 | `doc.quote.rule.manage` |
| GET | `/api/doc/quote-rules/{id}/diff?against=published` | 与当前生效版本对比：新增、删除、改价、阶梯变化、折扣变化 | 登录 |
| POST | `/api/doc/quote-rules/{id}/publish` | 发布 draft 版本，设置 `effective_from`，旧版本 `effective_to` 自动截止到前一天；已发布版本只读 | `doc.quote.rule.manage` |
| GET | `/api/doc/quote-rules/{id}/export` | 任一版本导出为 xlsx | 登录 |

辅助接口（便于复核，不属于验收范围）：`GET /api/doc/quote-rules/{id}` 读版本摘要，
`PATCH /api/doc/quote-rules/{id}` 改草稿备注/生效日期（对已发布版本返回 409），`GET /healthz` 健康检查。

## 2. 运行环境

- Python 3.11+
- PostgreSQL 16（本单使用 16.16 实例，测试库独立 schema，不写 public）
- 依赖见 `requirements.txt` / `pyproject.toml`：fastapi、uvicorn、SQLAlchemy 2、alembic、psycopg 3、openpyxl、PyJWT、python-multipart；测试另需 pytest、httpx

### 环境变量（唯一配置来源，代码里没有任何默认口令）

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | 是 | SQLAlchemy 连接串，示例 `postgresql+psycopg://<user>:<password>@<host>:<port>/<db>` |
| `AUTH_JWT_SECRET` | 是 | HS256 校验密钥，由部署侧注入 |
| `AUTH_JWT_ALGORITHM` | 否 | 只接受 `HS256`，默认 `HS256` |
| `DB_SCHEMA` | 否 | 业务表所在 schema，默认 `public`；测试用 `quote_rules_1972` |
| `MAX_UPLOAD_BYTES` | 否 | 上传上限，默认 5242880 |

缺任一必填变量时 `quote_rules.config.load_settings()` 直接抛 `SettingsError`，不会回退到内置值。
参见 `.env.example`（只有占位符）。

### 安装与迁移

```
python -m pip install -r requirements.txt
python -m alembic upgrade head      # 读取 DATABASE_URL / DB_SCHEMA
python -m uvicorn quote_rules.main:app --app-dir src
```

迁移创建 4 张业务表，全部带 `id(UUID) / org_id / site_id / created_at / created_by / updated_at / deleted_at`：
`quote_rule_version`、`quote_rule_service_item`、`quote_rule_price_tier`、`quote_rule_discount`。
金额字段一律整数分（`unit_price_cents`），折扣用基点（`discount_bp`，0–10000）。

### 跑测试

```
# PowerShell：连接串与密钥只在运行时从环境变量注入
$env:TEST_DATABASE_URL = "postgresql+psycopg://<user>:<password>@<host>:<port>/<db>"
$env:AUTH_JWT_SECRET  = "<runtime-secret>"
python -m pytest -v
```

测试强制要求 PostgreSQL 16：`tests/conftest.py` 会执行 `select version()`，不是 16 就直接失败退出，
**不支持 SQLite 替代**（金额转分、约束、`ON DELETE CASCADE` 行为需要真实 PG 语义）。

## 3. 工作簿格式

三个 sheet 固定名称与顺序：`服务项`、`阶梯价`、`折扣规则`。第 1 行是标题，第 2–3 行是填写说明，
**第 4 行是表头**，第 5 行起是数据行（5–204 行都带数据验证）。

| sheet | 列（左到右） | 下拉 |
| --- | --- | --- |
| 服务项 | 服务项编码、服务项名称、计价单位、标准单价(元)、币种、启用状态、备注 | 计价单位 = 次/小时/天/月/件/人天；币种 = CNY；启用状态 = 启用/停用 |
| 阶梯价 | 服务项编码、阶梯序号、区间起(含)、区间止(含)、阶梯单价(元)、备注 | 无（数值列） |
| 折扣规则 | 规则编码、适用服务项、数量起(含)、数量止(含)、折扣基点、折扣基数、是否启用、备注 | 折扣基数 = 按订单金额/按服务项金额；是否启用 = 是/否 |

每个表头单元格带批注说明必填性与取值范围；`阶梯价` 的区间止留空表示上不封顶。

## 4. 校验规则（`POST /import`）

任一单元格不通过整份拒绝，返回 422 与错误清单（`errors.items[]` 每条含 `sheet`、`row`、`column`、
`column_letter`、`reason`、`value`），**数据库不写任何行**。

1. 三个 sheet 必须同时存在，表头文字必须与原模板完全一致
2. `item_code` / `rule_code` 非空、字母数字与 `_-`、2–32 位、同 sheet 内唯一
3. 单价非负、最多 2 位小数，导入时转为整数分；3 位小数直接报错而不是四舍五入
4. 同一服务项的阶梯区间从 1 开始、连续、不重叠，最后一条区间止必须留空（上不封顶）
5. 折扣基点在 0–10000；折扣规则引用的 `item_code`（非空时）必须存在于「服务项」

`阶梯价` 的行级字段与区间布局分开校验：即使某行 `item_code` 不存在，连续性错误也会一并报出，
不会因为一个错误掩盖其他错误。

## 5. 版本与发布语义

- 每次成功导入生成一个 `draft` 版本，`version_no` 按 org+site 递增
- `POST /{id}/publish` 把 draft 置为 `published`，`effective_from` 取请求值（缺省用草稿上的日期）
- 发布同时把**上一条仍生效的版本**置为 `archived`，其 `effective_to = 新版本 effective_from - 1 天`
- 新版本 `effective_to` 为 `NULL`（无终止日期）
- 新版本 `effective_from` 必须严格晚于当前生效版本的 `effective_from`，否则 422
- 对已发布版本做 `PATCH` 或重复 `publish` 一律返回 **409**，行内容不变

数据库层还有兜底约束：`ck_quote_rule_version_window`（`effective_to >= effective_from`）、
`ck_quote_rule_version_status`、`uq_quote_rule_version_no`、子表唯一键与价格非负检查。

## 6. 导出一致性

导出复用与模板相同的 grid 构建函数：同样的表头、说明行、下拉验证、列宽和数字格式（单价 `0.00`，
整数 `0`）。序列化时把 `docProps/core.xml` 的时间戳与 zip 条目时间固定，因此同一版本多次导出字节相同。

## 7. 目录

```
src/quote_rules/      config / db / models / schema / security / workbook / service / api / main
migrations/           Alembic 环境与 0001 初始迁移
tests/                pytest：AC1–AC4 + diff 用例 + 逐格比对工具
scripts/              make_samples / evidence / reverse_control / migrate_check
samples/              模板、正确样例、错误样例各 1 份（全虚构数据）
docs/checks/          机读证据：pytest.log、alembic.log、ac-states.log、各 AC JSON、导出件
```

## 8. 鉴权与对接点

- 鉴权用 Bearer JWT（HS256），claims 需含 `sub`、`org_id`、`site_id`、`permissions`。
  `permissions` 里必须有 `doc.quote.rule.manage` 才能 import/publish/patch，否则 403；缺 token 401。
- **对接点（本单全部为本仓内实现，无外部依赖）**：
  - 统一登录/权限中心：本单以 JWT 验签 + claims 内权限码的方式对接，真实网关只需签发同结构 token，
    不需要改本服务代码；测试与证据脚本用 `tests/conftest.py::make_token` 现场签发。
  - 组织/站点：`org_id`、`site_id` 来自 token，不做跨组织查询（所有查询都带这两个条件）。
  - 配置中心/密钥：只读环境变量，无 SDK、无内置口令。
- 没有 mock 的第三方服务；openpyxl 在进程内读写 xlsx，不外发任何数据。

## 9. 样例文件

| 文件 | 用途 |
| --- | --- |
| `samples/quote-rules-template.xlsx` | 空白模板，3 sheet + 表头批注 + 下拉 |
| `samples/quote-rules-sample-ok.xlsx` | 3 服务项 / 6 阶梯 / 3 折扣规则，导入应成功 |
| `samples/quote-rules-sample-error.xlsx` | 在正确样例上注入 7 处错误（负价、3 位小数、重复编码、阶梯不从 1 开始、区间重叠、折扣基点越界、引用不存在的服务项） |

重新生成：`python scripts/make_samples.py`。所有数据均为虚构示例（会员空间、工位、洽谈室等），
不含任何真实企业或个人信息。
