# 合作方式标签字典（Cooperation Mode Dictionary）

面向会员空间平台的供需条目、能力卡与商机，提供统一的合作方式标签体系：16 项合作方式，每项 6 个属性，定义不超过 40 字。交付 xlsx 与 JSON 两种载体，并附 JSON Schema、校验脚本、自动化测试和机器可读检查记录。

## 交付物

| 路径 | 说明 |
| --- | --- |
| `data/cooperation_mode_dictionary.json` | 机器可读字典，顶层为 `dictionary` 元信息与 `items` 条目数组 |
| `data/cooperation_mode_dictionary.xlsx` | 交付用表格，3 个工作表：合作方式字典、字段说明、元信息 |
| `data/schema/cooperation_mode_dictionary.schema.json` | JSON Schema（Draft 2020-12），约束 6 个属性、条目数下限与定义字数 |
| `docs/cooperation-mode-dictionary.md` | 人读版字典文档（由 JSON 生成） |
| `docs/checks/ac-states.log` | 按 AC 分组的机器可读检查记录 |
| `docs/checks/test-run.log` | pytest 实跑输出与退出码 |
| `scripts/` | 构建与校验脚本 |

## 运行环境

- Python 3.11+（实测 3.11.9）
- 依赖：openpyxl 3.1.5、jsonschema 4.26.0、pytest 8.4.2，见 `requirements.txt`
- 不连接数据库、缓存或外部服务，生成与校验全部在本地完成

## 快速开始

```
python -m pip install -r requirements.txt
python scripts/build_xlsx.py
python scripts/build_docs.py
python scripts/validate_dictionary.py
python -m pytest -q
```

预期输出：

- `build_xlsx.py`：`已生成 data/cooperation_mode_dictionary.xlsx，16 条 × 6 列，3 个工作表：合作方式字典、字段说明、元信息`
- `build_docs.py`：`已生成 docs/cooperation-mode-dictionary.md，16 条`
- `validate_dictionary.py`：11 行 `AC=... | 状态项=... | 期望值=... | 实测值=... | 结果=PASS | 证据文件=...`，末行 `汇总：PASS 11 / FAIL 0 / 合计 11`，退出码 0
- `pytest`：`15 passed`，退出码 0

## 目录结构

```
.
├─ data/
│  ├─ cooperation_mode_dictionary.json
│  ├─ cooperation_mode_dictionary.xlsx
│  └─ schema/
│     └─ cooperation_mode_dictionary.schema.json
├─ docs/
│  ├─ cooperation-mode-dictionary.md
│  └─ checks/
│     ├─ ac-states.log
│     ├─ build-run.log
│     ├─ validate-run.log
│     └─ test-run.log
├─ scripts/
│  ├─ build_xlsx.py
│  ├─ build_docs.py
│  └─ validate_dictionary.py
├─ tests/
│  └─ test_dictionary.py
├─ requirements.txt
└─ README.md
```

## 字典字段

每个条目恰含 6 个属性（JSON 中不允许出现额外键，Schema 与校验脚本同时约束）：

| 字段键 | 中文字段 | 类型 | 约束 |
| --- | --- | --- | --- |
| `code` | 编码 | string | 大写字母开头，3 至 32 位，仅含大写字母、数字与下划线，全表唯一 |
| `name` | 名称 | string | 中文简称，2 至 8 字 |
| `definition` | 定义 | string | 不超过 40 字 |
| `typical_cycle` | 常见周期 | string | 时间跨度与频次，不写具体日期 |
| `pricing_mode` | 常见计价方式 | string | 只写计价方式，不写金额 |
| `applicable_demand_types` | 适用的需求类型示例 | array[string] | 1 至 5 条虚拟示例 |

16 项合作方式：采购、外包、联合研发、代理分销、渠道合作、战略投资、股权合作、联合营销、技术授权、人才合作、资源置换、场地合作、生态伙伴认证、供应链协同、联合体投标、服务转介。

## 验收标准对照

| AC | 要求 | 实现 | 证据 |
| --- | --- | --- | --- |
| AC1 | 不少于 12 项，每项 6 个属性完整 | 16 项；每项恰含 6 个属性且均非空；采购等 12 类必备合作方式全部覆盖 | `data/cooperation_mode_dictionary.json`、`docs/checks/ac-states.log` 中 AC=1 的三行 |
| AC2 | 定义不超过 40 字 | 16 条定义逐条按 `len(definition)` 计数（含句末标点），最长 33 字，分布区间 22 至 33 字 | `docs/checks/ac-states.log` 中 AC=2 的两行 |
| AC3 | JSON 可解析且编码唯一 | 文件为 UTF-8 无 BOM，`json.loads` 解析通过；16 个编码互不重复且符合格式约束；Schema 校验 0 处结构错误 | `docs/checks/ac-states.log` 中 AC=3 的各行、`docs/checks/validate-run.log` |

## 与平台对接点

- 供需条目、能力卡、商机三类业务记录只引用 `code` 作为外键，界面展示 `name`；一条记录可挂多个合作方式标签，标签之间不互斥。
- 建议业务表新增 `cooperation_mode_code`（string，外键到字典）或独立多值关联表；字典本体若落库，使用统一业务字段：`id`（UUID）、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`（软删除），`applicable_demand_types` 用 JSONB 存储。
- 本单不依赖其他工单，未连接数据库；后续字典服务可用接口桩先行，返回结构与 `items` 数组一致，例如 `GET /api/v1/dict/cooperation-modes` 返回 `{"items": [...]}`。
- 金额相关字段不在本字典内：计价方式只描述方式，实际金额由业务单据以「分」为单位存储。

## 数据与保密

全部为虚构标签与示例需求类型，不含真实个人信息、企业名称与客户名称。

## 校验与质量

- 15 个 pytest 用例：12 个正向断言覆盖解析、条目数、6 属性、定义字数、编码唯一与格式、必备类目、计价方式不含金额、Schema、整体校验、xlsx 与 JSON 一致、重复构建字节一致、Markdown 覆盖；3 个反向对照分别注入重复编码、41 字定义、缺失属性，证明校验器会变红。
- 检查记录使用固定字段：`AC`、`状态项`、`期望值`、`实测值`、`结果`、`证据文件`，可直接被脚本解析。
- 生成类脚本幂等：对同一 JSON 重复执行 `build_xlsx.py`、`build_docs.py`，产物字节一致（xlsx 的 zip 时间戳与文档属性已固定，由 `test_xlsx_build_is_deterministic` 守护）。
