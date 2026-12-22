# 会员空间平台 · 活动方案输出 Schema（S5-OPS-009）

本仓库交付运营辅助工具「活动方案」输出的 JSON Schema（draft 2020-12），以及虚构样例、校验测试、网关 Schema 注册表种子条目与登记脚本。Schema 校验后的内容只进入复核队列，不直接对外发送；本仓库不调用任何外部服务，不需要账号或密钥。

## 目录结构

```
.
├─ schemas/ops/event_plan.v1.json      # Schema 本体（draft 2020-12）
├─ samples/valid/valid_01..05.json     # 5 份合法虚构样例
├─ samples/invalid/invalid_01..05.json # 5 份非法虚构样例
├─ tests/test_schema.py                # 校验测试（覆盖 AC1-AC4）
├─ scripts/register_schema.py          # 把种子条目登记到本地 mock 注册表
├─ scripts/negative_control.py         # 反向对照：三处变异必须让测试变红
├─ registry/schema_registry.seed.json  # 注册表种子条目
├─ registry/registry.json              # 登记脚本生成的 mock 注册表
├─ docs/field-reference.md             # 字段说明表
├─ docs/checks/ac-states.log           # 机读证据（AC编号|状态项|期望值|实测值|证据文件）
├─ docs/checks/pytest.log              # 测试原始输出
├─ docs/checks/negative-control.log    # 反向对照原始输出
└─ docs/checks/register.log            # 登记脚本原始输出
```

## 依赖与运行环境

- Python 3.11.9（实测）
- jsonschema 4.23.0（实测）
- pytest 8.3.4（实测，仅测试用）

安装依赖：

```bash
pip install "jsonschema>=4.18" pytest
```

运行全部测试：

```bash
python -m pytest tests -v
```

预期：`15 passed`，退出码 0。

## 5 份非法样例失败原因

| 样例 | 失败原因 | 命中关键字 |
| --- | --- | --- |
| samples/invalid/invalid_01.json | agenda 只有 2 项，低于最小 3 项 | minItems @ agenda |
| samples/invalid/invalid_02.json | kpis[0].target_value 写成小数 60.5，非整数 | type @ kpis/0/target_value |
| samples/invalid/invalid_03.json | materials[0] 增加了 price 字段，物料项不接受该字段 | additionalProperties @ materials/0 |
| samples/invalid/invalid_04.json | risks 只有 2 项，低于最小 3 项 | minItems @ risks |
| samples/invalid/invalid_05.json | promotion_plan[0].channel 取值不在枚举内 | enum @ promotion_plan/0/channel |

合法样例为 samples/valid/valid_01..05.json，全部可通过。

## 注册表登记

```bash
python scripts/register_schema.py
```

脚本读取 `registry/schema_registry.seed.json`，按 `path` 重新计算 Schema 文件的 sha256 前 12 位与种子比对，一致后合并写入 `registry/registry.json`，打印登记结果并输出 `REGISTER_OK`。种子条目字段：`schema_id=ops.event_plan`、`version=1.0.0`、`path=schemas/ops/event_plan.v1.json`、`checksum_sha256_12`、`status=active`。

## 反向对照

```bash
python scripts/negative_control.py
```

三处故意改坏：materials 的 additionalProperties 改 true、risks 的 minItems 改 0、agenda 的 maxItems 改 999；每处只跑对应测试节点，必须非 0 退出（变红）；未改动基线全量测试必须 0 退出（全绿）。全部命中的退出码为 0，并打印 `RESULT: ALL_MUTANTS_CAUGHT`。

## 对接点（S5-GW 网关）

本单依赖 S5-GW（模型网关与 AI 复核队列），可先用接口桩或 mock。此处以 `registry/` 下的本地 mock 注册表模拟「Schema 登记到网关注册表」这一步：`scripts/register_schema.py` 与 `registry/schema_registry.seed.json` 定义了登记所需的 schema_id、version、path、校验和与 status。正式对接时，将登记脚本对本地文件的写入替换为网关注册接口调用，其余字段结构保持不变。

## 约束说明

- 全部样例数据均为虚构，不含真实企业名、人名、手机号或邮箱。
- 物料项 `additionalProperties: false`，因此不会出现价格字段，AI 不计算金额。
- 顶层 `lint_issues` 为可选属性，由系统入队前写入，提示词要求模型不输出该字段。
- Schema 校验后的内容只进入复核队列，不得直接对外发送。
