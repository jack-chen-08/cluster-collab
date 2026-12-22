# 活动全流程泳道图（选题立项 → 审批 → 报名签到 → 复盘沉淀）

面向商务会员空间「活动」业务的全流程泳道图与配套表格：**7 条岗位泳道、25 个主流程步骤、
2 个排他网关、3 个提醒定时事件、4 条闭门会保密规则**。

交付物全部是可直接打开的真实文件，不是截图拼接：

| 文件 | 说明 |
| --- | --- |
| docs/event-swimlane.drawio | 可编辑源文件，draw.io / diagrams.net 直接打开 |
| docs/event-swimlane.png | 12850 × 2475 像素，RGB，中文无乱码 |
| docs/event-swimlane.pdf | 6168 × 1188 pt 单页矢量 PDF，文本层可选中可检索 |
| docs/step-table.xlsx | 步骤说明表 + 报名状态枚举 + 提醒节奏 + 保密规则（4 个工作表） |
| docs/registration-states.md | 报名 7 状态定义、13 条流转触发条件、状态机图 |
| docs/reminder-cadence.md | 三档提醒节奏与幂等 / 失败语义 |
| docs/confidential-rules.md | 闭门会保密规则 4 条与执行要点 |
| docs/sources.md | 需求原文 → 图节点 → 说明表行的来源矩阵 |
| docs/checks/*.log | 全部校验与测试的真实输出（含退出码） |

## 1. 环境与依赖

- Python 3.11+（实测 3.11.9）
- 依赖 `requirements.txt`，安装 `python -m pip install -r requirements.txt`
- 中文字体按 `msyh.ttc` → `simhei.ttf` → `simsun.ttc` 顺序探测；三个都缺失时脚本直接报错退出，不会输出方框乱码。
- **不需要 draw.io Desktop**。PNG / PDF 由 `scripts/build_pdf.py` + `scripts/build_assets.py` 生成：ReportLab 画矢量 PDF，
  PyMuPDF 按 150 dpi 栅格化成 PNG；drawio 与 PDF 共用 `scripts/layout.py` 的同一套坐标函数，
  所以三种格式布局一致，改一处三处同步。

## 2. 目录结构

```
.
├── README.md
├── requirements.txt
├── docs/
│   ├── event-swimlane.drawio     可编辑源文件
│   ├── event-swimlane.png        位图
│   ├── event-swimlane.pdf        矢量 PDF
│   ├── step-table.xlsx           四张表
│   ├── registration-states.md
│   ├── reminder-cadence.md
│   ├── confidential-rules.md
│   ├── sources.md
│   └── checks/                   校验与测试真实输出
├── scripts/
│   ├── model.py        唯一数据源（泳道 / 节点 / 连线 / 状态 / 提醒 / 规则）
│   ├── layout.py       坐标计算（drawio 与 PDF 共用）
│   ├── build_drawio.py 生成 drawio
│   ├── build_pdf.py    ReportLab 画矢量 PDF（含标签碰撞避让）
│   ├── build_assets.py PyMuPDF 把 PDF 栅格化成 PNG
│   ├── build_docs.py   openpyxl 生成 Excel + 四份 Markdown
│   ├── build_all.py    按依赖顺序串起上面四个
│   ├── validate.py     18 项结构断言
│   └── capture_checks.py 跑全部检查并把日志写进 docs/checks/
└── tests/
    └── test_acceptance.py  AC1–AC4 + 资产可打开，共 16 条用例
```

## 3. 一条命令重建全部产物

`python scripts/build_all.py`

实测输出：

```
$ python scripts/build_all.py
== build_drawio.py (drawio 源文件)
drawio written: <repo>/docs/event-swimlane.drawio (38384 bytes, 91 ids)
== build_pdf.py (矢量 PDF)
pdf written: <repo>/docs/event-swimlane.pdf (233934 bytes, 6168x1188 pt)
== build_assets.py (PNG 位图)
png written: <repo>/docs/event-swimlane.png (12850, 2475) RGB dpi=150
== build_docs.py (Excel 与 Markdown 文档)
xlsx written: <repo>/docs/step-table.xlsx (15533 bytes)
markdown docs written
== all artifacts rebuilt
exit code 0
```

只想改流程内容时只改 `scripts/model.py`：泳道 `LANES`、节点 `NODES`、连线 `EDGES`、
步骤说明 `STEP_DETAIL`、状态 `STATES`、提醒 `REMINDERS`、保密规则 `RULES` 全在里面。
Excel 四张表与四份 Markdown 都从它派生，不会出现「图改了表没改」。

重建后重跑第 4、5 节命令即可刷新证据日志 `python scripts/capture_checks.py`。

## 4. 逐条验收（AC1–AC4）

命令一律在仓库根目录执行。

### AC1 泳道 ≥ 7、步骤 ≥ 18、审批与报名两个排他网关、三个提醒定时事件

    python scripts/validate.py
    python -m pytest tests -k ac1 -v

validate.py 的 AC1 段实测输出（完整见 `docs/checks/validate.log`）：

```
PASS  泳道数 >= 7（实测 7）                                             OK  
PASS  非泳道业务节点 >= 18（实测 30）                                       OK  
PASS  排他网关 == 2（实测 2）                                            OK  G01,G02
PASS  定时事件 == 3（实测 3）                                            OK  N13,N14,N15
PASS  两个网关各自独占一列（互斥分流点）                                          OK  
PASS  定时事件覆盖活动前 3 天 / 1 天 / 2 小时                                 OK  3 天 / 1 天 / 2 小时
合计 18 项断言：通过 18，失败 0
ALL CHECKS PASSED
```

### AC2 报名状态枚举 7 个状态，每条流转写明触发条件

    python -m pytest tests -k ac2 -v

Excel 工作表「报名状态枚举」结构：第 3–9 行是 7 个状态定义（进入条件 / 离开条件 / 负责岗位），
第 10–22 行是 F01–F13 共 13 条流转（当前状态 → 触发事件 → 触发条件 → 目标状态 → 负责岗位），
测试逐行断言「触发条件」列非空且不少于 8 个字符。实测 3 条用例全部 PASSED，例如 `test_ac2_every_transition_has_trigger PASSED`，说明 13 条流转逐行通过；另有 `test_ac2_seven_states_in_excel PASSED`、`test_ac2_state_markdown_matches PASSED`。

### AC3 AI 草稿连到「复核队列」且标注不得直接对外发送

    python -m pytest tests -k ac3 -v

图里 N24（员工 AI 助手泳道）有一条实线指向 N25（运营泳道的「复核队列」），
连线文字是「草稿送审（不得直接对外发送）」，N24 节点正文第二行也写明同一约束；
测试同时断言复核队列落在人工泳道 L1，防止被画回 AI 泳道变成自审。实测 3 条用例全部 PASSED：`test_ac3_ai_draft_links_to_review_queue PASSED`、`test_ac3_ai_marked_not_send_directly PASSED`、`test_ac3_review_queue_is_human_lane PASSED`。

### AC4 闭门会保密规则 ≥ 3 条并在图中对应步骤处标注

    python -m pytest tests -k ac4 -v

图中有 4 个便签形状的保密标注（M1–M4），分别虚线挂到活动发布 / 活动执行 / AI 生成草稿 /
复核队列四个步骤，标注编号与 `docs/confidential-rules.md` 的保密①–④ 一一对应。实测 2 条用例全部 PASSED：`test_ac4_confidential_notes PASSED` 断言便签 ≥ 3 且每条都有连线，`test_ac4_rules_doc_has_three_rules PASSED` 断言规则文档含 4 条。

## 5. 资产自检（PNG / PDF / Excel 真的能打开）

    python -m pytest tests -k "png or pdf or xlsx" -v

```
test_png_opens_and_is_large   PIL 解码 + 尺寸断言（宽 ≥ 6000、高 ≥ 1200）
test_pdf_opens_and_has_cjk_text  pypdf 读页数 == 1，文本层必须抽到「运营 / 复核队列 / 定时事件 / 保密」
test_xlsx_four_sheets         openpyxl 回读四个工作表名与步骤行数
```

抽到中文同时说明字体嵌的是真 TrueType 子集，不是画出来的方框。实测：

3 条用例全部 PASSED：PNG 12850×2475 RGB、PDF 1 页且文本层含中文、Excel 4 个工作表。

## 6. 边界与失败语义

- **排他网关互斥**：GW-01 按预算档位二选一（≤ 2,000,000 分走运营主管，> 2,000,000 分走管理层），
  两条分支不会同时激活，驳回虚线回到立项；GW-02 的报名三分支互斥，同一报名记录只落
  已报名 / 待审核 / 候补中 之一，三者在图中是三个不同出口。
- **提醒幂等**：以（活动 id，用户 id，档位）为幂等键，重复触发不重复发送；发送失败
  5 / 15 / 45 分钟三次退避，仍失败进失败队列，T3 后前台按名单电话确认。
- **状态非法流转**：已拒绝 / 已取消 / 已签到 / 未到场为终态，除「重新报名（生成新记录）」
  与前台改判（必须留痕）外不接受变更，非法流转返回 409 并写审计。
- **AI 边界**：AI 只产草稿，草稿一律进复核队列，未经运营确认不得对外发送；AI 不参与任何
  金额计算，图中与表中金额都是人工录入的整数「分」。
- **闭门会**：名单、纪要、AI 输入、对外发布四层各自受限，见 `docs/confidential-rules.md`，缺一层标注即视为未完成。

## 7. 与外部系统的对接点

- 活动 / 报名 / 消息 / 统计 / 知识库五个服务在图中是「会员空间平台」泳道的自动步骤，
  接口未定稿时按接口桩先行，只要保持第 6 节的幂等键字段名不变即可平滑替换。
- 依赖工单 **S1-INT（调研与访谈工具）**：本单不硬依赖。若其交付访谈纪要或 SOP 卡片，
  按 `docs/sources.md` 的规则修订并在图中打「[修订]」前缀、在该文件登记修订来源。
- 小程序会员端（报名、取消、签到码）与工作台（审核、复核队列、复盘）属其他工单，
  本单只交付流程图与表格，不含运行时业务代码。

## 8. 测试

    python -m pytest tests -v

```
16 passed in 1.43s   (exit code 0)
```

## 9. 已知限制

- 图内活动名、企业、人名、金额一律虚构，仅用于说明字段口径，不是真实业务数据。
- 排他网关阈值 2,000,000 分（2 万元）是示例口径。落地时改 `scripts/model.py` 里 N04 / N05 文案
  与 GW-01 分支标签，重跑第 3 节命令即可，其他文件无需手改。
- drawio 文件由 mxGraph XML 手工生成，未用 draw.io Desktop 导出；draw.io 网页版与 Desktop
  均可打开编辑，属性按 v24 兼容写法输出。
- PNG 为 150 dpi 栅格化结果，需要更高分辨率改 `scripts/build_assets.py` 里的 dpi 后重跑第 3 节。
