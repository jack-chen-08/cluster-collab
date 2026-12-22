# 3129 · SOP 复盘会议议程与行动项跟踪表模板

会员空间平台（虚构演练场景）SOP 复盘模块的交付物：一份 60 分钟复盘会议标准议程、一份带下拉校验与逾期条件格式的 Excel 行动项跟踪表模板、一份使用说明，以及 8 条虚构示例行动项。所有数据均为虚构。

## 文件清单

| 路径 | 内容 |
| --- | --- |
| `docs/meeting-agenda.md` | 会议议程 Markdown：会前准备（前 2 个工作日出包+质检）、参会角色、60 分钟 6 环节议程、执行分工、会后闭环 |
| `templates/action-tracker.xlsx` | 行动项跟踪表 Excel 模板，三个工作表：行动项跟踪表 / 使用说明 / 示例行动项 |
| `docs/usage-guide.md` | 使用说明 Markdown：字段值域、校验规则、逾期自检步骤、命令行自检、常见问题 |
| `scripts/agenda_data.py` | 议程结构化数据（6 环节、角色、会前要求、分工），议程文档的唯一数据源 |
| `scripts/build_agenda.py` | 由数据源渲染 `docs/meeting-agenda.md` |
| `scripts/build_tracker.py` | 生成 `templates/action-tracker.xlsx`（字段、下拉、条件格式、8 条示例） |
| `scripts/verify.py` | 验收入口：AC1/AC2/AC3 逐项断言 + 字段名 + 参会角色 + 会前要求 |
| `scripts/check_workbook.py` | 只回读 xlsx 断言下拉与逾期规则存在（11 项） |
| `scripts/make_delivery_md.py` | 生成 `docs/example-actions.md`（8 条示例行动项的可读版） |
| `tests/` | pytest 用例：议程、模板、验收端到端、负向对照 |
| `scripts/record_evidence.py` | 重跑全部命令并把原始输出写入 `evidence/` |
| `scripts/check_log.py` | 从 evidence 现读生成 `evidence/checks/ac-states.log` |
| `evidence/` | 本次交付的命令原始输出与 checks 状态日志 |

## 环境与依赖

- Python 3.11+（实测 Python 3.11.9）
- 依赖：`openpyxl>=3.1,<4`、`pytest>=8,<9`（见 `requirements.txt`），均为纯本地库，不联网、无外部账号

```
pip install -r requirements.txt
```

## 运行（顺序是硬约束）

`verify.py` 与 `tests/` 读的是**生成物**（`docs/meeting-agenda.md`、`templates/action-tracker.xlsx`），不是数据源，所以必须先 build、再 verify：

```
python scripts/build_agenda.py      # 1. 渲染 docs/meeting-agenda.md
python scripts/build_tracker.py     # 2. 生成 templates/action-tracker.xlsx
python scripts/make_delivery_md.py  # 3. 生成示例行动项可读版 docs/example-actions.md
```

仓库里的这两个生成物是脚本产出的副本，由 `tests/test_agenda.py::test_rendered_matches_committed_file` 锁定内容一致；跳过上面的 build 直接跑 verify/pytest，只会校验已提交的副本。

## 测试与验收

```
python -m pytest                 # 全量用例 36 个，其中 6 个是负向对照
python scripts/verify.py         # AC1 + 附加议程检查，末行 SUMMARY passed=7 failed=0
python scripts/verify.py --excel # 追加 AC2/AC3 + 字段名检查，末行 SUMMARY passed=12 failed=0
python scripts/check_workbook.py # 仅回读 xlsx，末行 SUMMARY passed=11 failed=0
```

- 必跑顺序即硬约束：先 `build_agenda.py` + `build_tracker.py`，再 `verify.py` / `pytest`。议程渲染是确定性的，渲染结果与仓库副本逐字相等；xlsx 含生成时间戳，字节数每次略有不同，结构与规则由回读断言保证。

## 一键取证

```
python scripts/record_evidence.py   # 按上面的顺序重跑全部命令，写 evidence/summary.txt
```

## 关键设计

- **测试与交付物同源**：议程 Markdown 由 `agenda_data.py` 渲染，`verify.py` 再解析渲染出的 Markdown 断言 6 环节名称、分钟数与三要素，避免「文档写 60 分钟、实际不是」的一致性问题。
- **模板与示例分离**：跟踪表页只有字段名与校验规则（第 2–500 行空行预设校验），示例单独放在示例页，避免虚构数据混入真实台账。
- **逾期判定**：条件格式为公式规则，作用 A2:I500。可判定谓词：`截止日期早于今天（F<TODAY()）且状态已填写（G<>""）且不是「已完成」「已取消」→ 整行 A:I 标红`，否则不标红。状态为空的空白行不会被误标。完整公式原样如下：

```
AND($F2<>"",ISNUMBER($F2),$G2<>"",$F2<TODAY(),$G2<>"已完成",$G2<>"已取消")
```

命中时整行浅红填充（FFC7CE）+ 深红字体（9C0006）。日期列 F 是标准日期值，此处的比较对象是今天（TODAY()），不是数值 0。
- **Excel 列名前缀**：逾期公式里的 `$F2`、`$G2` 是 Excel 列字母引用，与需求字段名无关；字段名以跟踪表第 1 行为准。


## 独立生成脚本（与交付正文第五节同源）

下面的脚本是 `templates/action-tracker.xlsx` 的最小等价物：只依赖 openpyxl，不读仓库内任何文件，`pip install openpyxl` 后 `python gen.py` 即得同款模板（工作表名、9 个字段、D2:D500 与 G2:G500 两个下拉、A2:I500 逾期条件格式、8 条示例完全一致；仓库内那份另含表头配色等样式）。

```python
# -*- coding: utf-8 -*-
"""行动项跟踪表模板生成脚本：产出 action-tracker.xlsx。"""
from datetime import date

from openpyxl import Workbook
from openpyxl.formatting.rule import FormulaRule
from openpyxl.styles import Alignment, Font, PatternFill
from openpyxl.utils import get_column_letter
from openpyxl.worksheet.datavalidation import DataValidation

FIELDS = ["action_id", "来源复盘编号", "问题描述", "行动类型", "负责角色",
          "截止日期", "状态", "关联改进提案编号", "完成证据"]
TYPES = ["改 SOP", "培训", "系统需求", "其他"]
STATUSES = ["未开始", "进行中", "已完成", "已取消", "逾期"]
F = 'AND($F2<>"",ISNUMBER($F2),$G2<>"",$F2<TODAY(),$G2<>"已完成",$G2<>"已取消")'
EXAMPLES = [
    ("ACT-001", "RV-2026-11", "会员入会步骤 3 材料核验超时，平均 38 分钟", "改 SOP", "SOP 负责人", date(2026, 12, 20), "进行中", "IMP-011-03", "SOP v2.4 变更记录"),
    ("ACT-002", "RV-2026-11", "招商顾问对新版商机登记表字段理解不一致", "培训", "一线执行代表", date(2026, 12, 15), "已完成", "IMP-011-05", "培训签到表与测评成绩"),
    ("ACT-003", "RV-2026-11", "资源对接发起需手工复制两次企业编号", "系统需求", "系统实施团队", date(2026, 11, 28), "逾期", "IMP-011-08", "需求单 REQ-2077"),
    ("ACT-004", "RV-2026-10", "前台接待话术与新版会员权益表述不一致", "改 SOP", "SOP 负责人", date(2026, 11, 30), "已完成", "IMP-010-02", "话术卡 v3 发放记录"),
    ("ACT-005", "RV-2026-10", "月度会员回访抽样量不足，SOP 未写明抽样下限", "其他", "会所运营负责人", date(2026, 12, 30), "未开始", "IMP-010-04", "抽样细则草案"),
    ("ACT-006", "RV-2026-10", "知识库条目审核缺少双人复核节点", "系统需求", "系统实施团队", date(2026, 12, 25), "进行中", "IMP-010-07", "测试环境复核流回执"),
    ("ACT-007", "RV-2026-11", "一线执行代表反映打卡节点过多，建议合并 2 个节点", "其他", "一线执行代表", date(2026, 12, 10), "已取消", "IMP-011-09", "表决留档：与合规要求冲突"),
    ("ACT-008", "RV-2026-11", "线上活动报名步骤 5 与小程序字段不一致", "培训", "数据记录员", date(2026, 12, 5), "逾期", "IMP-011-12", "字段对照表 v1"),
]
N = 500
WRAP = Alignment(vertical="top", wrap_text=True)


WIDTHS = [11, 14, 46, 11, 18, 13, 10, 17, 30]


def header(ws):
    for i, cell in enumerate(ws[1], start=1):
        cell.fill = PatternFill("solid", fgColor="1F4E79")
        cell.font = Font(color="FFFFFF", bold=True)
        ws.column_dimensions[get_column_letter(i)].width = WIDTHS[i - 1]
    ws.freeze_panes = "A2"


def dropdown(ws, col, options, title, error):
    dv = DataValidation(type="list", formula1='"{}"'.format(",".join(options)),
                        allow_blank=True, showErrorMessage=True,
                        errorTitle="输入值非法", error=error)
    dv.promptTitle = title
    dv.prompt = "从下拉中选择，不得手填自由文本"
    dv.showInputMessage = True
    ws.add_data_validation(dv)
    dv.add("{0}2:{0}{1}".format(col, N))


def body(ws, last_row):
    for row in ws.iter_rows(min_row=2, max_row=last_row, max_col=len(FIELDS)):
        for i, cell in enumerate(row, start=1):
            cell.alignment = WRAP
            if i == 6:
                cell.number_format = "yyyy-mm-dd"


def tracker(wb):
    ws = wb.active
    ws.title = "行动项跟踪表"
    ws.append(FIELDS)
    header(ws)
    dropdown(ws, "D", TYPES, "行动类型", "只能选择：改 SOP / 培训 / 系统需求 / 其他")
    dropdown(ws, "G", STATUSES, "状态", "只能选择：未开始 / 进行中 / 已完成 / 已取消 / 逾期")
    ws.conditional_formatting.add(
        "A2:I{}".format(N),
        FormulaRule(formula=[F], fill=PatternFill(start_color="FFC7CE", end_color="FFC7CE", fill_type="solid"),
                    font=Font(color="9C0006"), stopIfTrue=False))
    body(ws, N)


RULES = [("字段", "填写要求", "值域 / 格式")] + [
    (n, "按字段说明填写", v) for n, v in zip(FIELDS, ("", "RV-年-月", "", "改 SOP / 培训 / 系统需求 / 其他",
    "", "yyyy-mm-dd", "未开始 / 进行中 / 已完成 / 已取消 / 逾期", "IMP-序号-序号", ""))] + [
    ("逾期规则", "截止日早于今天、状态已填且非已完成/已取消则整行标红", ""),
    ("空状态守卫", "状态为空的行不标红", ""),
    ("示例页", "示例只放「示例行动项」页，不要整页复制进跟踪表", "")]


def help_sheet(wb):
    ws = wb.create_sheet("使用说明")
    for row in RULES:
        ws.append(list(row))
    for row in ws.iter_rows(min_row=1, max_row=ws.max_row):
        row[0].font = Font(bold=True)
        for cell in row:
            cell.alignment = WRAP

def example_sheet(wb):
    ws = wb.create_sheet("示例行动项")
    ws.append(FIELDS)
    header(ws)
    for a in EXAMPLES:
        ws.append(list(a))
    body(ws, 1 + len(EXAMPLES))


def main():
    wb = Workbook()
    tracker(wb)
    help_sheet(wb)
    example_sheet(wb)
    wb.save("action-tracker.xlsx")
    print("written action-tracker.xlsx sheets=" + ",".join(wb.sheetnames))


if __name__ == "__main__":
    main()
```
## 对接点

本单不依赖其它工单接口。真实上线时只需替换两处数据来源：复盘数据包（由 SOP 工作台导出）与改进提案编号（来自议程第 5 环节表决记录），模板字段不变。

## 已知限制

- 条件格式与下拉只在本机用 openpyxl 回读断言与公式语义模拟验证，未在安装了 Microsoft Excel 或 WPS 的图形界面上做截图实测；打开后如显示异常，请按 `docs/usage-guide.md` 第 5 节 5 步自检。
- 跟踪表页未加工作表保护，字段可被手工改坏，依赖团队约定与「使用说明」页提示。
- 模板预设 500 行校验范围，超出后新行不再继承下拉，需手工扩展数据验证范围。