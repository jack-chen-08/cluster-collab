# 会员空间平台 · 各环节 SLA 定义表（SLA-MSP-2026 v1.0.0）

本仓库交付「各环节 SLA 定义表」模板：**12 个业务环节 × 12 列**的 Excel 定义表，外加同源生成的 Markdown 说明、CSV 镜像，以及一套可复跑的校验/计算代码。

> **虚构声明**：表中全部时限目标（分钟）、预警阈值、工作时间（工作日 09:00–18:00，每日 540 分钟）与升级对象均为**虚构示例值**，仅用于模板、评审与联调，不代表任何真实服务水平承诺。该声明同时写在 Excel 首行表头（第 2 行）与本文档。

---

## 一、交付物清单

| 文件 | 说明 |
| --- | --- |
| `dist/sla_definition.xlsx` | **主交付物**。四张工作表：`SLA定义表`（12 环节 × 12 列）、`计时重入规则`、`工作时间日历`、`统计口径说明` |
| `dist/sla_definition.csv` | 主表 CSV 镜像（UTF-8 BOM，Excel 直接双击可读），便于 diff 与程序读取 |
| `docs/SLA_SPEC.md` | 由同一份 YAML 生成的 Markdown 说明，杜绝「文档与表格漂移」 |
| `sla/definition.yaml` | **单一真值源**。改数值只改这里，三份产物一次性重生成 |
| `src/model.py` | 12 列数据模型 + 全部硬断言（缺列、空格、占位符、阈值不复算、事件无字段 → 直接构建失败） |
| `src/build_xlsx.py` | 生成器：YAML → xlsx / csv / md |
| `src/metrics.py` | 计时日历换算、暂停扣时、达成率计算（可直接搬进后端服务） |
| `tests/` | 51 个测试，覆盖验收标准 1–4 的逐条可核验证据 |
| `reports/` | 实际跑测的输出存档（`pytest-full.txt`、`build.log`、`xlsx-inspect.txt`） |

## 二、运行方法

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt

python -m src.build_xlsx        # 重新生成 xlsx / csv / md
python -m src.build_xlsx --check  # 只校验定义表，不写文件
```

生成成功时输出：

```
[ok] 定义表校验通过：12 个环节 × 12 列
[ok] 已生成 dist\sla_definition.xlsx
[ok] 已生成 dist\sla_definition.csv
[ok] 已生成 docs\SLA_SPEC.md
```

## 三、测试方法

```bash
python -m pytest
```

预期输出（实测，Windows 11 + Python 3.11.9 + pytest 8.3.4，末行即结论；下述耗时取自存档 `reports/pytest-summary.txt`，每次运行略有浮动）：

```
...................................................                      [100%]
51 passed in 0.96s
```

失败时 `--tb=short` 会给出行号与断言表达式；完整跑测日志已存档在 `reports/pytest-summary.txt` 与 `reports/pytest-verbose.txt`。

测试覆盖点与验收标准的对应关系见第五节。

## 四、12 列字段说明

| # | 列名 | 填写要求 | 示例（虚构） |
| --- | --- | --- | --- |
| 1 | 环节编号 | `XX-00` 格式，全局唯一 | `LD-01` |
| 2 | 环节名称 | 与业务口径一致 | 线索首次响应 |
| 3 | 所属模块 | 落到具体工作台/端 | 招商业务员工作台 / CRM 线索 |
| 4 | 计时起点事件 | **必须写出落库字段**（`表.列`）与触发动作 | 线索分配写入 `crm_lead.assigned_at` |
| 5 | 计时终点事件 | 同上，且要能区分「有效完成」与「无效动作」 | `crm_followup.created_at`（自动问候不算） |
| 6 | 时限目标（分钟） | 正整数分钟，唯一存储单位 | `120` |
| 7 | 计时日历 | 工作时间 / 自然时间 | 工作时间 |
| 8 | 暂停条件 | 可判定的系统状态，无则显式写「无」 | 等待客户补充资料 |
| 9 | 责任角色 | 角色码 + 中文名 | 招商业务员（SALES_REP） |
| 10 | 预警阈值（分钟） | = 时限目标 × 0.8，四舍五入到分钟 | `96` |
| 11 | 超时升级对象 | 第一升级人 + 二次升级触发 | 招商主管（SALES_SUPERVISOR） |
| 12 | 统计口径 | 逐环节写清分子分母与剔除规则 | 见下 |

### 统计口径（与表格同源）

- **达成率 = 时限内完成数 ÷ 应完成数 × 100%**
- **应完成数** = 统计窗口内到达计时终点的单据去重数 − 其中状态为已取消的单据数
- **时限内完成数** = 有效耗时 ≤ 时限目标的已完成单据数
- **有效耗时** = 终点事件时间 − 起点事件时间 − 暂停累计分钟，按整分钟向下取整
- **已取消单据（status=CANCELLED 或 cancelled_at 非空）既不进分子也不进分母**；到达终点但缺终点事件的单据记「不计分」，单独计数
- **时限一律以分钟存储**（INT NOT NULL）；「2 小时」「1 个工作日」只是展示层格式化结果，工作日按 540 分钟/日换算

### 计时重入规则（逐环节）

- **重新计时（restart）**：如「线索退回公海后重新分配」「认证被驳回后重新提交」，按最后一次进入事件重算，旧结果留档但不重复计入当期分母
- **累计计时（accumulate）**：如「带看多次改期」「审核多轮补正」「同一审批节点被反复退回」，把同一责任的多段停留时长相加后与时限比较，防止靠重置时钟刷分

两条规则在 `sla/definition.yaml` 中逐环节用 `reentry_mode` 声明，并在 Excel 的 `计时重入规则` 工作表里逐条说明。

## 五、验收标准逐条对照

| # | 验收标准 | 证据 | 自动化断言 |
| --- | --- | --- | --- |
| 1 | 至少 12 个环节，12 列全部填写 | `dist/sla_definition.xlsx` 的 `SLA定义表` 第 6–17 行；CSV 13 行 × 12 列 | `test_model.py::test_ac1_at_least_12_stages`、`test_ac1_exactly_12_columns`、`test_ac1_every_cell_filled`（12 个参数化用例）、`test_ac1_cell_count_is_144`、`test_xlsx.py::test_main_sheet_has_12_columns_and_12_rows` |
| 2 | 起点/终点写成可记录的具体事件 | 每个环节的第 4、5 列都写了 `表.列` 与触发条件，另有 `start_event_field` / `end_event_field` 结构化字段供埋点对接 | `test_ac2_start_end_bound_to_recordable_fields`、`test_ac2_events_are_not_vague_wording` |
| 3 | 说明文档写明达成率公式、取消不计入分母、时限以分钟存储 | `docs/SLA_SPEC.md` 第三节；Excel 的 `统计口径说明` 工作表；`src/metrics.py::compute_achievement` 为公式的可执行实现 | `test_metrics.py::test_achievement_excludes_cancelled_from_denominator`（分母=5、取消=2）、`test_metric_sheet_states_formula_and_cancel_and_minutes` |
| 4 | 时限与工作时间均为虚构值并在表头注明 | Excel 第 2 行 `header_note`、第 3 行参数行；`SLA_SPEC.md` 首段；`definition.yaml` 的 `meta.fiction_notice` | `test_ac4_fiction_declared_in_header`、`test_header_rows_contain_fiction_notice`、`test_calendar_sheet_parameters` |

## 六、集成对接点

- 表结构落地时，12 列映射为一张 `sla_stage_definition` 表；`start_event_field` / `end_event_field` 建议单独成列，作为埋点配置的机器可读来源。
- `src/metrics.py` 不依赖 Web 框架，可直接被 FastAPI 服务 import：`elapsed_minutes()`、`pause_minutes()`、`compute_achievement()`。
- 计时区间与暂停区间都按 `[start, end)` 半开处理，时区固定 UTC+08:00；生产环境若需法定节假日，应叠加独立的节假日日历表（本期未实现，属已知边界）。
- 与「规则模板」「SOP 工作台」等相邻工单的对接点：本质是定义表 + 计算函数的引用关系，不反向依赖任何业务服务，可先用 mock 联调。

## 七、已知边界

1. 法定节假日不单独扣除，工作时间日历只处理周一至周五；生产需叠加节假日表。
2. 预警阈值为固定 0.8 比例，未做逐环节可配置（需求约定默认 80%）。
3. 暂停条件目前是自然语言 + 可判定状态描述，未生成状态机代码；判定逻辑需在业务服务里实现。
4. 达成率计算按「单据去重」口径，跨环节汇总（如整体 SLA 达成率）未在本单范围内。
