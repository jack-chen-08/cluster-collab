# ClawHunt 工单 2455 · 新会所开通配置包目录结构与字段规范

本仓库交付 ClawHunt 工单 **2455**（S6-PLAN-006）：会员空间平台「新会所开通」的配置包目录结构与字段规范。

内容包含 8 类文件的 JSON Schema、字段说明、虚构示例包与校验器，并按买方验收标准（AC.1–AC.3）逐条给出复现步骤与实测数字。

全部名称、编码、金额均为**虚构测试数据**，不含任何真实个人信息、企业信息或客户名称。

## 目录结构

    clawhunt-2455-site-config-package/
    ├── spec/
    │   ├── schemas/            # 8 份 JSON Schema（draft 2020-12）
    │   ├── field-reference.md  # 字段说明表（77 个字段）
    │   ├── config-package.md   # 规范文档
    │   └── reference-data/     # 平台主数据只读参考数据（引用校验用）
    ├── examples/
    │   └── site-002/           # 虚构示例包（恰好 8 类文件）
    ├── scripts/
    │   ├── validate_package.py # 配置包校验器
    │   ├── negative_checks.py  # 负例对照校验
│   ├── verify_min.py       # 最小可复现校验器（与交付正文内联源码逐字相同）
    │   └── enum_audit.py       # 枚举标注审计
    ├── tests/
    │   └── test_pricing_schema.py  # AC.1-AC.3 pytest 证据
    ├── reports/               # 校验器原始输出与示例包 zip
    │   ├── validate_output.txt    # AC.2 校验原始 stdout
    │   ├── negative_tests.txt     # 反例对照原始输出
    │   ├── site-002.zip           # 虚构示例包打包
    │   └── zip-manifest.txt       # zip 清单
    ├── evidence/               # 校验与测试输出日志
    └── README.md               # 本文件

## A.2-1 依赖与运行环境

仅需 Python 与两个第三方库，不访问网络、不连接数据库、不需要任何密钥。

### 环境版本（实测）

| 组件 | 版本 |
| --- | --- |
| Python | 3.11.9 |
| jsonschema | 4.26.0 |
| PyYAML | 6.x |
| pytest | 9.2.0 |

### 安装与自检命令

命令（在仓库根目录执行）：

    python --version
    python -m pip show jsonschema PyYAML
    python scripts/validate_package.py --schemas-only

预期输出：

    Python 3.11.9
    schemas=8 draft=2020-12 required_ok=True
    fields=77 documented=77 missing=0
    RESULT PASS
    （退出码 0）

## A.2-2 逐条复现步骤（每条 AC：怎么验 → 看到什么 → 证据文件）

### AC.1 8 类文件均有 JSON Schema 与字段说明，必填项与枚举已标注

- 怎么验：检查 `spec/schemas/` 下 8 份 Schema 均为 draft 2020-12、均声明 `required`；字段说明表 `spec/field-reference.md` 覆盖全部字段；运行 `python scripts/validate_package.py --schemas-only`。
- 看到什么：`schemas=8 draft=2020-12 required_ok=True`、`fields=77 documented=77 missing=0`、`RESULT PASS`，退出码 0。8 份 Schema 文件：`site/spaces/roles/sop_templates/kb_scope/pricing/brand/mini_program`，字段说明见 `spec/field-reference.md`。
- 证据：`evidence/01-schemas-only.txt`、`evidence/06-schema-enums.txt`；pytest 用例 `tests/test_pricing_schema.py::test_ac1_all_eight_schemas_present_and_valid` 与 `::test_ac1_field_reference_documents_every_field`。

### AC.2 虚构示例包能通过全部 Schema 校验

- 怎么验：运行 `python scripts/validate_package.py examples/site-002`。
- 看到什么：8 个文件逐条 `[ok]`、3 条引用 `[ok]`、`RESULT PASS files=8 refs=3 errors=0`，退出码 0。
- 证据：`evidence/02-full-validation.txt`；pytest 用例 `::test_ac2_example_package_passes_all_schemas`。

### AC.3 pricing.yaml 中金额字段在 Schema 里约束为非负整数，单位为分

- 怎么验：查看 `spec/schemas/pricing.schema.json` 的 `$defs/money`（`type: integer`、`minimum: 0`），三个金额字段均引用 `$defs/money`；运行负例校验（把 `unit_price_cents` 改成浮点或负数、把引用改错）与 pytest。
- 看到什么：正例 `pricing.money_fields=3 all_integer_min0=True unit=cents`；浮点负例报 `pricing.yaml:8 unit_price_cents expected integer`，负数负例报 `pricing.yaml:16 deposit_cents minimum: 0`，坏引用报 `ref spaces.yaml:12 booking_rule_code=RB-999 not found`，均为 `RESULT FAIL`、退出码 1。
- 证据：`evidence/04-negative-tests.txt`；pytest 用例 `::test_ac3_money_schema_is_nonnegative_integer`、`::test_ac3_example_prices_are_nonnegative_integer_cents`、`::test_ac3_float_price_is_rejected`、`::test_ac3_negative_price_is_rejected`、`::test_ac3_bad_ref_is_rejected`，以及结构用例 `::test_ac2_package_contains_exactly_eight_file_types`、`::test_ac2_extra_file_is_rejected`。

## A.2-3 实测数字（全部真实运行得到）

| 项 | 命令 | 实测结果 |
| --- | --- | --- |
| Schema 自检 | `python scripts/validate_package.py --schemas-only` | `schemas=8 draft=2020-12 required_ok=True`、`fields=77 documented=77 missing=0`、`RESULT PASS`，退出码 0 |
| 全量校验 | `python scripts/validate_package.py examples/site-002` | `RESULT PASS files=8 refs=3 errors=0`，退出码 0 |
| 测试数 | `python -m pytest tests/test_pricing_schema.py -v` | **12 passed**，退出码 0 |
| 最小校验器 | `python scripts/verify_min.py examples/site-002 spec/schemas` | `files=8 errors=0`，退出码 0（与交付正文 4.1 节内联源码逐字同源） |
| 枚举标注 | `python scripts/enum_audit.py` | `RESULT PASS files=8 enum_blocks=10`，退出码 0 |
| 负例·浮点金额 | `python scripts/negative_checks.py` 负例1 | `RESULT FAIL files=7 refs=3 errors=1`，退出码 1 |
| 负例·字符串金额 | `python scripts/negative_checks.py` 负例2 | `RESULT FAIL files=7 refs=3 errors=1`，退出码 1 |
| 负例·负数金额 | `python scripts/negative_checks.py` 负例3 | `RESULT FAIL files=7 refs=3 errors=1`，退出码 1 |
| 负例·坏引用 | `python scripts/negative_checks.py` 负例4 | `RESULT FAIL files=8 refs=2 errors=1`，退出码 1 |
| 负例·多余第 9 类文件 | `python scripts/negative_checks.py` 负例5 | `RESULT FAIL files=8 refs=3 errors=1`，退出码 1 |
| 负例对照汇总 | `python scripts/negative_checks.py` | `NEGATIVE_CHECKS PASS cases=5 not_intercepted=0`，退出码 0 |
| 示例包 zip | `python -m zipfile -c reports/site-002.zip examples/site-002` | `site-002.zip` 实测 **3292 字节**、11 个条目（9 文件 + 2 目录），小于 2 MB |

## 证据文件清单

- `reports/validate_output.txt`：AC.2 校验原始 stdout。
- `reports/negative_tests.txt`：AC.3 与反例对照原始输出（5 条负例全被拦截）。
- `reports/site-002.zip`：虚构示例包打包，实测 3292 字节，小于 2 MB。
- `reports/zip-manifest.txt`：zip 内文件清单。
- `evidence/01-schemas-only.txt`：AC.1 的 Schema 自检输出。
- `evidence/02-full-validation.txt`：AC.2 的示例包全量校验输出。
- `evidence/03-pytest.txt`：**12 个用例**的 pytest 输出（`-v`，逐条 PASSED）。
- `evidence/04-negative-tests.txt`：AC.3 的三类负例校验输出。
- `evidence/05-clean-clone.txt`：干净克隆复核（Schemas 自检 + 全量校验 + pytest + 负例）输出。
- `evidence/06-schema-enums.txt`：8 份 Schema 的 `enum` 块审计输出（10 个枚举块及全部取值）。

## 对接点（平台主数据引用）

配置包中的跨文件引用指向平台既有主数据，本地校验对照 `spec/reference-data/` 下三份只读参考数据（不联网、不读数据库）；平台侧主数据变更时替换这三个文件即可，Schema 与校验器无需改动：

- `booking-rules.yaml`：`rules[].code`，供 `spaces.yaml` 的 `booking_rule_code` 引用。
- `permissions.yaml`：`permission_templates`，供 `roles.yaml` 的 `permission_template` 引用。
- `sop-templates.yaml`：`templates[]`，供 `sop_templates.yaml` 的 `template_code` + `version` 引用。

## 平台技术约定

本交付物面向会员空间平台，遵循平台统一约定：后端 Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL / Redis；前端 React + TypeScript + TDesign；业务表统一含 `id`(UUID) / `org_id` / `site_id` / `created_at` / `created_by` / `updated_at` / `deleted_at`（软删除）；配置与密钥只从环境变量读取；不引入向境外发送数据的第三方 SDK；仅使用虚构测试数据。详见 `spec/config-package.md` 第 6 节。