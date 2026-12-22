# 活动上下文组装器（EventContextBuilder）

会员空间平台 · Stage v AI 辅助工具 · 运营辅助模块。实现 `EventContextBuilder.build(event_id) -> dict`，把活动、报名与 CRM 标签数据组装成方案与文案模板可直接渲染的统一变量。AI 只能原样引用费用文字（`fee_text`），不做金额或折扣计算。

## 一、依赖与环境

- Python 3.11+
- 仅测试期依赖：`pytest`、`pytest-cov`（见 `requirements.txt`）
- 运行期只用标准库，无第三方运行时依赖；时区用固定 +08:00 偏移，不依赖 tz 数据库
- 不连数据库、不连缓存；活动模块与 CRM 标签均通过接口桩（stub）获取数据

安装（Windows PowerShell，uv 示例）：

```powershell
uv venv .venv --python 3.11 --seed
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```

## 二、运行命令

```powershell
.venv\Scripts\python.exe -c "import json;from ops.event_context.builder import EventContextBuilder;from ops.event_context.sources import ActivitySource,CrmSource;p=json.load(open('fixtures/event_context/case_01_full_salon/input.json',encoding='utf-8'));e={p['event']['event_id']:p['event']};a=ActivitySource(events=e,past_activities=p['past_activities']);c=CrmSource(rows=p['crm_rows']);print(json.dumps(EventContextBuilder(a,c).build(p['event']['event_id']),ensure_ascii=False,indent=2))"
```

预期输出：打印 case_01 的变量字典，`missing_fields` 为 `[]`。

## 三、测试命令与预期输出

```powershell
.venv\Scripts\python.exe -m pytest -q --cov=ops --cov-report=term-missing
```

预期：`43 passed`，整体覆盖率约 87%（`ops` 包），退出码 0。

## 四、逐条测试与预期输出（对应验收标准）

| 验收标准 | 测试文件 | 预期输出 |
| --- | --- | --- |
| AC1 缺场地与嘉宾 -> 变量为「待确认」且 missing_fields 含这两项 | `tests/test_missing_fields.py` | 4 个用例全通过；成对断言 `{venue_name, speakers}` |
| AC2 输出变量不含会员企业名称 | `tests/test_no_company_names.py` | 各用例通过；对样例企业名子串命中 0，键集合恰为 `{industry, company_count}` |
| AC3 fee_text 与票务配置格式化结果逐字一致 | `tests/test_fee_text.py` | 逐字相等；改配置两者同变；组装器源码 fee 算术行命中 0 |
| AC4 3 组虚构样例输出变量文件存在 | `tests/test_samples.py` | 恰 3 组，逐组 build 与 expected_output.json 一致 |
| 截断与时间格式 | `tests/test_truncate_and_time.py` | 按码点截断、emoji 不切半、+08:00、跨零点次日 |
| 接口桩行为 | `tests/test_sources.py` | 各桩调用 1 次、超时抛不可用、多余键被白名单丢弃 |

完整测试与证据见 `docs/checks/pytest.log`、`docs/checks/ac-evidence.log`。

## 五、对接点（依赖工单的接口桩/mock 位置）

本单依赖 S2-CRM（CRM 核心对象）与活动模块，先用接口桩：

- `ops/event_context/sources.py`
  - `ActivitySource`：替换为活动模块客户端。`get_event(event_id)` 返回活动载荷（字段见下）；`get_past_stats(event_type)` 返回近 6 个月同类型活动列表。
  - `CrmSource`：替换为 S2-CRM 客户端。`get_industry_distribution()` 返回 CRM 标签行（至少含 `industry`，`company_name` 仅供输出层泄露兜底，不进变量）。
- 活动载荷允许字段（白名单，多余键自动丢弃）：`event_id`、`event_title`、`event_type`、`start_at`、`end_at`、`venue_name`、`capacity`、`signup_mode`、`ticket_config`、`speakers`。
- 票务：`ops/event_context/format_fee.py` 的 `format_fee(ticket_config)` 代表活动票务模块的格式化函数，`fee_text` 直接取它的返回值，组装器不拼接、不算折扣。

接口超时或不可达时抛 `EventContextUnavailable`，调用方应映射为 503（不产出半份变量）。

## 六、变量说明

| 变量 | 说明 |
| --- | --- |
| event_title / venue_name | 文本，按模板 max_len（默认 40 / 30）按码点截断，超出加省略号 |
| event_type | 沙龙 / 闭门会 / 路演 / 参访 / 资源对接会 |
| start_at / end_at | Asia/Shanghai 的 ISO 8601，带 +08:00 偏移 |
| capacity | 数字；缺失时填「待确认」，绝不写成 0 |
| signup_mode | 公开 / 会员专享 / 需审核 |
| fee_text | 由票务配置格式化好的费用文字，模型原样引用 |
| speakers | 姓名、头衔、单位列表 |
| target_industries | 行业分布，只给「行业 + 企业数」，不给企业名单 |
| past_stats | 近 6 个月同类型活动的平均报名数与到场率 |
| signup_link_placeholder | 固定为 {{signup_link}} |
| missing_fields | 缺失字段名列表，供前端提示 |

缺失字段统一填「待确认」（`MISSING_PLACEHOLDER`）并计入 `missing_fields`；非缺失字段绝不出现「待确认」字样。

## 七、环境变量

无。运行期不读取任何环境变量、密钥或数据库口令；所有数据来自接口桩与 `fixtures/` 下的虚构数据。

## 八、目录结构

```
ops/event_context/   builder.py format_fee.py truncate.py timeutil.py stats.py sources.py
fixtures/event_context/  三组虚构输入 input.json 与期望输出 expected_output.json
tests/             test_missing_fields.py test_no_company_names.py test_fee_text.py
                   test_samples.py test_truncate_and_time.py test_sources.py helpers.py conftest.py
scripts/           generate_expected.py ac_evidence.py
docs/checks/       pytest.log ac-evidence.log compile.log
```

所有测试数据均为虚构，不涉及任何真实个人信息或企业信息。
