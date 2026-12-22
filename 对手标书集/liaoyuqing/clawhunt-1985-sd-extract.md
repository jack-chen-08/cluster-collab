# 供需 AI 抽取：提示词模板与输出 JSON Schema（工单 1985 · S3-MATCH-003）

会员空间平台升级为产业资源连接平台后，需要把会员的供需描述自动抽取成结构化草稿。
本仓库交付**提示词模板 v1、输出 JSON Schema、字典注入函数、10 组虚构样例与录制响应、测试**。
输出只是草稿，经 S3-MATCH-004 写入 AI 复核队列、由员工确认，**不得直接发布或对外发送**；
AI 不计算金额；所有样例与数据均为**虚构**，不含任何真实个人信息或企业信息。

## 核心设计：把模型能自由发挥的空间压到零

最典型的失败不是抽错，而是抽出字典里没有的标签（如「企业服务」被写成「企服」），
看着对、下游匹配全落空。三条路一堵一放：

1. **堵**：Schema 的 `enum` 由**代码从字典生成**，不是手抄。字典加一个编码，Schema 自动多一个合法值（`app/sd/dicts.py::build_schema`）。
2. **堵**：提示词里的字典清单由 `render_dict_block(dicts)` **运行时注入**，模板只留 `{{DICT_BLOCK}}` 占位符，不硬编码任何编码。
3. **放**：没有合适项时字段返回 `null`，**且**把原文说法写进 `suggestions`，给「不知道」一条合法出口，同时把原文说法送进新标签建议池。

## 依赖与运行环境

- Python 3.11+
- `jsonschema`（校验输出）、`pytest`（跑测试）
- **不需要** PostgreSQL、Redis、Node，**不连接任何模型 API**

安装：

```
pip install -r requirements.txt
```

预期输出：`Successfully installed jsonschema-... pytest-...`（版本随环境而定）。

## 运行与测试命令

在仓库根目录执行，逐条如下。

生成输出 Schema（Schema 由字典生成，不是手抄）：

```
python tools/gen_schema.py
```

预期输出：

```
wrote schema/sd_extract.v1.json
```

重生成提示词快照（模板变更后必须显式执行，隐式更新等于没有守护）：

```
python tools/regen_snapshot.py
```

预期输出：

```
wrote tests/fixtures/prompt_snapshot.txt (<N> chars)
```

跑全部测试：

```
python -m pytest -q
```

预期输出末行：`31 passed in <N>s`，退出码 0。

重新生成四份机器可读证据日志（数值全部来自本次真实运行）：

```
python tools/gen_evidence.py
```

预期输出：

```
wrote docs/checks/ac1-schema.log (<N> bytes)
wrote docs/checks/ac2-prompt-rules.log (<N> bytes)
wrote docs/checks/ac3-dict-injection.log (<N> bytes)
wrote docs/checks/ac4-evidence.log (<N> bytes)
```

只跑单条验收：

```
python -m pytest tests/test_schema.py -q
python -m pytest tests/test_prompt_rules.py -q
python -m pytest tests/test_dict_injection.py -q
python -m pytest tests/test_evidence.py -q
```

## 目录结构

```
prompts/sd_extract/v1.md           # 提示词模板 v1，含 {{DICT_BLOCK}} 注入点与三条规则段
prompts/sd_extract/CHANGELOG.md    # 版本变更记录（v1 首版，含生效日期与变更说明）
schema/sd_extract.v1.json          # 输出 JSON Schema（由字典生成，可重算）
app/sd/dicts.py                    # load_dicts / render_dict_block / build_schema
app/sd/prompt.py                   # build_prompt / enqueue_draft，PROMPT_VERSION
tests/fixtures/recorded/           # 10 组虚构输入与录制响应
tests/fixtures/prompt_snapshot.txt # 提示词快照
tests/test_schema.py               # AC1
tests/test_prompt_rules.py         # AC2
tests/test_dict_injection.py       # AC3
tests/test_evidence.py             # evidence 机验、金额检测、补充文本上限
docs/checks/                       # 机器可读校验日志
tools/gen_schema.py                # 由字典重算 Schema
tools/regen_snapshot.py            # 显式重生成提示词快照
tools/gen_evidence.py              # 由真实运行生成四份 AC 证据日志
```

## 输出 JSON Schema 字段

`kind`、`title`、`demand_type`、`capability`、`industry_codes`、`market_codes`、
`coop_mode_codes`、`budget_range`、`time_window`、`confidence`、`evidence`、`suggestions`。
字段名与需求一致，不自创。

- 单值字段（`demand_type` / `capability` / `budget_range` / `time_window`）的 `enum` 为「全部编码 + `null`」。
- 数组字段（`industry_codes` / `market_codes` / `coop_mode_codes`）允许 `null` 或空数组，`items.enum` 为编码集合。
- `confidence` 限定 `0 <= x <= 1`。
- `evidence` 必填、非空。

## evidence 的三层校验

1. **Schema 层**：必填、非空、`maxLength` 与输入长度上限一致。
2. **运行时层**：必须是输入文本中的**连续子串**（测试逐条断言 `evidence in input_text`）。
3. **跨字段层**：`demand_type` 的 evidence 必须来自同一句，跨句拼接不算连续原文片段。

## 金额处理

`budget_range` 只能选分档编码，不得输出或计算具体金额；输入里的金额原话写入
`suggestions`，不进入结构化字段。

## 对接点（依赖工单）

- `app/sd/dicts.py::load_dicts` —— 对接 **S2-TAX（字典与标签中心）**，当前用内置默认字典，接口签名与返回结构保持一致。
- `app/sd/prompt.py::enqueue_draft` —— 对接 **S5-GW（模型网关与 AI 复核队列）**，当前用接口桩，仅写入本地草稿记录，不实际外发。

## 反向对照（证明检查真的会变红）

- AC1：字典外 `demand_type`、`confidence` 越界、`evidence` 缺失或空串、`null` 不配 `suggestions`，校验必须 FAILED。
- AC2：三条规则段各自可断言；金额禁令必须含「计算」；`{{DICT_BLOCK}}` 必须在规则段之后；快照不一致必须失败并提示显式更新。
- AC3：不新增编码时 `DT-99` 不在 enum；模板不得硬编码编码；注入块排序稳定；空字典不崩；200 条不截断。
