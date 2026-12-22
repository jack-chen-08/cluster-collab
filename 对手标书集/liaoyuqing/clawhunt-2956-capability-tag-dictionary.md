# 能力供给类型标签字典（Capability Supply Tag Dictionary）

面向商务会员空间平台的能力供给类型标签字典初稿：描述会员企业可以对外提供什么，并给出与需求类型（需求侧编码）的配对表。字典以 JSON 作为单一事实源，配套校验脚本、渲染脚本（Markdown / CSV / XLSX / PostgreSQL 种子）与自动化测试。

## 1. 规模与结论

| 指标 | 实测值 | 判据 |
| --- | --- | --- |
| 分组数 | 14 | 不少于 10 |
| 能力供给类型数 | 72 | 不少于 50 |
| 每组类型数 | 4 - 6 | 每组 4 - 8 |
| 需求类型数 | 25 | 配对表引用的需求类型全集 |
| 供需配对条目 | 99 | 每个类型至少 1 条，且无悬空编码 |
| 定义字数 | 16 - 20（平均 18.2） | 一句话，不超过 40 字 |
| 自动化测试 | 32 项全部通过 | `python -m unittest discover -s tests` |

以上数字均可由 `python scripts/validate_dictionary.py` 与 `python -m unittest discover -s tests` 现场复算。

## 2. 目录结构

```text
data/capability_dictionary.json      单一事实源：分组、能力供给类型、需求类型、配对关系
scripts/dictionary_lib.py            加载、统计与全部校验断言
scripts/validate_dictionary.py       命令行校验入口，打印判据、实测值与结论
scripts/render_dictionary.py         渲染 Markdown、CSV、XLSX 与 PostgreSQL 种子
tests/test_dictionary.py             验收断言、产物一致性与反向对照测试
docs/capability-dictionary.md        字典正文（按分组列出 72 个类型）
docs/demand-types.md                 需求类型字典（25 个）
docs/demand-mapping.md               供需配对总表与按需求反查表
docs/checks/                         命令输出的原始日志与证据清单
exports/capability-types.csv         类型清单（UTF-8 带 BOM，Excel 可直接打开）
exports/demand-capability-pairs.csv  配对清单
exports/capability-type-dictionary.xlsx  五张工作表的交付版本
exports/capability_tag_seed.sql      PostgreSQL 16 建表与种子数据
```

## 3. 环境与安装

- Python 3.11 及以上（本仓库在 Python 3.11.9 上实测）。
- 渲染 XLSX 需要 `openpyxl`；校验、测试与 Markdown/CSV 渲染只依赖标准库。

```bash
python -m pip install -r requirements.txt
```

## 4. 运行与预期输出

校验（退出码 0，末行输出结论）：

```bash
python scripts/validate_dictionary.py
```

预期末行：

```text
结论: PASS（14 分组 / 72 类型 / 25 需求类型 / 99 配对，定义 16-20 字）
```

重新渲染产物（会覆盖 `docs/` 与 `exports/` 下同名文件）：

```bash
python scripts/render_dictionary.py
```

预期输出包含 7 行 `写出 ...` 与末行 `渲染完成：14 分组 / 72 类型 / 25 需求类型 / 99 配对`。

测试（退出码 0）：

```bash
python -m unittest discover -s tests -v
```

预期输出：`Ran 32 tests` 与 `OK`。

## 5. 校验口径

`scripts/dictionary_lib.py` 的 `validate()` 把每条验收标准拆成可失败断言，失败时输出 `check` 编号、定位、期望值与实际值：

| 断言编号 | 含义 | 失败长相 |
| --- | --- | --- |
| `AC1-GROUPS` | 分组数 >= 10 | `分组数不足 (expected=>= 10 actual=9)` |
| `AC1-TYPES` | 类型数 >= 50 | `类型数不足 (expected=>= 50 actual=49)` |
| `AC1-GROUP-SIZE` | 每组 4 - 8 个类型 | `每组类型数不在区间内 (expected=4-8 actual=3)` |
| `AC2-PER-TYPE` | 每个类型至少 1 个需求类型 | `每个类型至少配对 1 个需求类型` |
| `AC2-DANGLING` | 配对编码必须存在于需求类型字典 | `配对编码在需求类型字典中不存在` |
| `AC2-DUP-REF` | 同一类型内需求编码不重复 | `同一类型内需求编码重复` |
| `AC2-REVERSE` | 每个需求类型至少被 1 个类型引用 | `需求类型未被任何能力类型引用` |
| `AC3-LEN` | 定义不超过 40 字 | `定义超过 40 字 (actual=41 字)` |
| `AC3-SENTENCE` | 定义为一句话且以中文句号结尾 | `终止标点出现 2 次，应为 1 次` |
| `X-CODE-FORMAT` / `X-CODE-GROUP` / `X-CODE-SEQUENCE` | 编码格式 `SUP-分组-两位序号`、前缀与分组一致、组内连续 | `编码前缀与所属分组不一致` |
| `X-NAME-UNIQUE` / `X-DEF-UNIQUE` | 名称与定义不重复 | `类型名称重复` |
| `X-DEMAND-CODE` / `X-DEMAND-UNIQUE` | 需求编码 `DEM-语义缩写` 且唯一 | `需求编码格式应为 DEM-语义缩写` |

定义字数按 Unicode 码点计，含标点；一句话指全串只有 1 个终止标点（`。！？!?；;`）且位于结尾。

## 6. 数据模型与对接点

- `groups[]`：`order`、`code`、`name`、`description`。分组编码同时作为能力编码前缀。
- `demand_types[]`：`code`、`name`、`family`、`definition`。本单不依赖其他工单，需求类型作为随交付冻结的参照全集；后续需求侧字典工单若调整编码，需同步更新本文件的 `demand_types` 与各类型的 `demand_codes` 并重跑校验。
- `capability_types[]`：`code`、`group`、`name`、`definition`、`demand_codes`、`example`。配对表由 `demand_codes` 展开，不单独维护第二份数据。
- `exports/capability_tag_seed.sql`：按平台统一字段约定（`id` UUID、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`）建 `capability_tag` 与 `capability_demand_pair` 两张表；主键为 uuid5 确定性生成，重复执行只做 `ON CONFLICT DO NOTHING`。
- 本单为纯数据字典与脚本，不启动服务、不依赖数据库即可完成校验；SQL 种子是给后续工单的对接点，接入时按环境变量注入连接串。

## 7. 维护流程

1. 改 `data/capability_dictionary.json`：新增类型时填写 `group`、`name`、`definition`、至少 1 个 `demand_codes`、一条虚构示例。
2. `python scripts/validate_dictionary.py`，确认 `结论: PASS` 且退出码为 0。
3. `python scripts/render_dictionary.py` 重新生成 Markdown、CSV、XLSX、SQL。
4. `python -m unittest discover -s tests -v`，确认 32 项通过（其中 13 项为反向对照，故意改坏数据要求校验变红）。

## 8. 已知限制

- 需求类型全集为本单随交付定义，编码与后续需求侧字典工单尚未做跨单对账；如对方编码不同，需要一次映射迁移。
- 虚构示例每类型一条，只用于说明使用场景，不构成对任何真实企业能力的判断。
- XLSX 依赖 `openpyxl` 生成；若环境无法安装该依赖，Markdown 与 CSV 已覆盖同等信息。
- SQL 种子未在本仓库内连库执行（无数据库依赖），语法按 PostgreSQL 16 编写，接入工单需在目标库执行一次。
