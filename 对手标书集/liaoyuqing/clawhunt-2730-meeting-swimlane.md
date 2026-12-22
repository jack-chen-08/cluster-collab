# 会议室预订流程泳道图（S1-BP-014）

会员空间平台的会议室预订流程泳道图交付物：**冲突校验 → 权益额度判断（三分支排他）→ 签到 / 自动释放 → 使用与延长 / 换房 → 计费账单 → 取消与爽约**。

图的单一数据源是 `tools/model.py`（32 个活动节点、36 条连线、5 条岗位泳道），drawio / PNG / PDF 三份产物与 `docs/` 下的三张表全部由它派生，改一处即可保证图、表、产物不打架。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `diagram/swimlane-meeting-room.drawio` | 可编辑源文件（drawio/mxGraph），原生泳道容器；节点带 `stepId` / `kind` / `lane` 语义属性，定时事件带 `timerEvent=1`，额度网关带 `exclusiveGateway=1` 与 `branchCount=3` |
| `diagram/swimlane-meeting-room.png` | 2400×3665 位图，便于评审直接查看 |
| `diagram/swimlane-meeting-room.pdf` | 1728×2639pt 矢量、文本可检索，适合打印与批注 |
| `docs/swimlane-steps.md` | 32 行步骤说明表：步骤ID / 泳道 / 步骤 / 触发与输入 / 处理规则 / 输出与状态 / 涉及数值 |
| `docs/booking-status-enum.md` | 8 个预订状态枚举 + 15 条状态流转（逐条写触发条件、执行方、图示步骤） |
| `docs/cancellation-noshow-rules.md` | 取消规则 5 条、爽约规则 6 条、关联阈值 7 条，每个数值逐项标注「待客户确认」 |
| `docs/acceptance-map.md` | 验收点与证据的逐条对应 |
| `mock/sop-rules.sample.json` | 规则与状态的示例配置（阈值下发、状态机、三分支定义） |

## 图怎么读

- 五条泳道自上而下：会员企业员工 / 企业管理员 / 前台 / 财务 / 会员空间平台。
- 圆角矩形＝活动；菱形＝排他网关（XOR，同一时刻只激活一条分支）；双圈＝定时事件（timer）；胶囊＝起点与终点；虚线＝中断或异常路径。
- 节点左上角编号（S01…S32）对应步骤说明表；状态标注形如 `状态=已释放`，对应状态枚举表。
- `S06 权益额度判断` 是三分支排他网关：`① 额度内` / `② 超额度` / `③ 需企业审批`。
- 两个定时事件：`S12`（开始前 15 分钟提醒）与 `S17`（未签到 15 分钟超时），后者触发 `S19` 自动释放并记爽约。
- 前台泳道的 `S02 前台代客预订`、`S14 代客签到`、`S18 现场调换房间`、`S28 代客取消` 即是前台代订与现场处理的入口。

## 依赖

- Python 3.9+（实测 3.11.9）
- `Pillow`（PNG）、`reportlab`（PDF）、`PyMuPDF`（校验 PDF 文本，可选，仅 `tools/verify.py` 的 PDF 检查用到）
- 中文字体：脚本会自动探测 Windows（`WINDIR` 下的 msyh/simhei）与 Linux/macOS 常见路径；探测不到时用环境变量 `DIAGRAM_FONT` / `DIAGRAM_FONT_BOLD` 指定 TTF/TTC 文件
- 无需 drawio 桌面版、无需 Graphviz / Inkscape / Docker：所有产物由 Python 直接生成

```bash
pip install pillow reportlab pymupdf
```

## 重新生成与自检

```bash
python tools/build.py     # 布局自检 + 重渲染三份产物，日志写入 docs/checks/build.log
python tools/verify.py    # 16 项机检，日志写入 docs/checks/verify.log 与 verify.json
```

Windows 控制台中文乱码时先执行 `set PYTHONIOENCODING=utf-8`（PowerShell：`$env:PYTHONIOENCODING="utf-8"`）。

`verify.py` 覆盖：drawio 结构与语义属性、五条泳道、三分支排他网关、两个定时事件、步骤表逐行对应、8 状态枚举与流转触发条件、规则数值逐项标注、前台代订可见性、图中阈值标注、布局重叠与正交、PNG/PDF 成品可读、示例配置与文档一致、仓库卫生、重渲染逐字节一致。

## 目录

```text
diagram/   drawio + PNG + PDF 三份产物
docs/      三张说明表、验收对照、机检日志（docs/checks）
mock/      规则与状态示例配置
tools/     model.py（数据源）与四个渲染/校验脚本
```

## 已知边界

- 图中所有阈值（提醒 15 分钟、签到窗口 15 分钟、免扣额度 2 小时、提前 14 天、爽约 3 次 / 限制 7 天等）均为**建议值**，逐项标注「待客户确认」；以访谈纪要与 SOP 卡片为准修订。
- `T16 审批超时自动关闭` 只在状态枚举表中作为图外补充规则列出，图中未展开该路径（属于审批时限规则的独立议题）。
- 企业管理员泳道在本流程中只有「审批预订申请」一个活动；审批开关、额度与房型范围的配置属于流程外的前置配置，不在本图范围。
- 计费只到「超额费用按价目表计算并生成账单明细」为止，支付、开票、对账属于财务系统的既有流程。
- 日历同步、门禁联动、设备控制等外部系统集成不在本图范围。