# 会员空间平台 · 退租与会员退出流程泳道图

订单 2207（【S1-BP-005】）交付物：会员退租与退出流程的业务蓝图，覆盖挽留沟通、退租申请、验房清点、财务结算、管理层排他审批、退款/补缴、权益关闭与数据归档全链路。

所有企业、联系人、金额均为虚构测试数据，不含任何真实客户名称、真实企业名、手机号、邮箱或身份证号；不引入向境外发送数据的第三方 SDK；配置与密钥只从环境变量读取（本单无需任何密钥）。

## 交付物

| 交付物 | 路径 | 说明 |
| --- | --- | --- |
| 流程泳道图（可编辑源） | `docs/exit-blueprint.drawio` | 标准 mxfile/mxGraphModel/mxCell XML，可导入 diagrams.net 编辑 |
| 流程泳道图（PNG） | `docs/exit-blueprint.png` | 同源数据程序化渲染的高分辨率位图 |
| 流程泳道图（PDF） | `docs/exit-blueprint.pdf` | 同源数据程序化渲染的矢量文档 |
| 步骤说明表（Excel） | `docs/exit-blueprint-steps.xlsx` | 5 个工作表：步骤说明表 / 退出状态枚举 / 流失原因枚举 / 数据保留期建议表 / 排他网关与分支 |
| 退出状态枚举 | `docs/enums/exit-status.md` | 6 个状态及流转条件 |
| 流失原因枚举 | `docs/enums/loss-reasons.md` | 6 项流失原因 |
| 数据保留期建议表 | `docs/enums/retention.md` | 5 类数据的保留期与依据 |
| 步骤说明（Markdown） | `docs/enums/steps.md` | 与 Excel 同源的步骤说明 |

## 渲染方式说明

本机没有 drawio CLI。为保证「可编辑源 + 位图/矢量」一致，采用**单一数据模型同源生成**：

- `tools/blueprint_data.py`：唯一数据源（泳道、25 个节点、边、三个枚举面板）。
- `tools/gen_drawio.py`：把数据源写成标准 `.drawio` XML（mxCell 结构，可被 diagrams.net 直接打开编辑）。
- `tools/render_graphic.py`：用 matplotlib 从**同一数据源**绘制 PNG 与 PDF。
- `tools/build_enums.py`：用 openpyxl 从同一数据源生成 Excel 与 Markdown 枚举表。

即 PNG/PDF 与 .drawio 由同一份数据生成，几何、文案、枚举完全一致；若需用官方 drawio 重新导出位图，可在 diagrams.net 打开 `docs/exit-blueprint.drawio` 后导出 PNG/PDF，结果与仓库内文件同构。

## 依赖与运行

```
Python 3.11+
matplotlib>=3.7      # 绘制 PNG/PDF
openpyxl>=3.1        # 生成 Excel
```

安装：

```
pip install -r requirements.txt
```

一键重建全部交付物并运行校验：

```
python tools/gen_drawio.py        # 生成 .drawio
python tools/render_graphic.py    # 生成 .png / .pdf
python tools/build_enums.py       # 生成 .xlsx 与 docs/enums/*.md
python tools/check_blueprint.py   # 从 .drawio 解析并断言四条 AC
```

预期：前三条打印 `wrote ...`；`check_blueprint.py` 打印 8 行 `[PASS]`、`RESULT: ALL PASS`，退出码 0，并写出 `docs/checks/ac-states.log`（5 列：AC编号|状态项|期望值|实测值|证据文件）。

## 校验脚本与反向对照

`tools/check_blueprint.py` 用 `xml.etree` 解析 `docs/exit-blueprint.drawio` 的 mxCell，逐项断言：

- AC1：岗位泳道数 ≥ 7、流程步骤节点数 ≥ 14、存在 XOR 排他网关。
- AC2：流失原因枚举 ≥ 6 项，且 6 项全部出现在挽留步骤（step-02）文本里。
- AC3：退出状态恰好 6 个，且每个状态都有流转条件。
- AC4：保留期表覆盖企业档案、联系人、合同、账单、聊天与工单记录 5 类数据。

反向对照 `tools/negative_control.py` 故意改坏 4 处（删泳道、删流失原因、把排他网关改成普通网关、删一类保留期数据），每处都应让校验脚本退出码非 0，最后还原并复跑全绿。日志见 `docs/checks/neg*.log`。

## S1-INT（调研与访谈工具）对接点

本单依赖 S1-INT，目前无访谈纪要或 SOP 卡片，按需求原文实现。对接约定：

- 若 S1-INT 后续提供访谈纪要/SOP 卡片，以其为准修订本蓝图，并在 `docs/enums/` 对应表中标注修订来源字段（`source=interview:<id>` 或 `source=sop:<id>`）。
- 现阶段 `tools/blueprint_data.py` 中 `LOSS_REASONS`、`EXIT_STATUSES`、`RETENTION`、`STEPS` 即修订锚点；替换数据后重跑 `gen_drawio.py`/`render_graphic.py`/`build_enums.py` 即可整体刷新。
- mock：`blueprint_data.py` 作为 S1-INT 的输出桩，接口等价于「读取调研结论 -> 产出结构化蓝图数据」。

## 目录结构

```
.
├─ README.md
├─ requirements.txt
├─ tools/
│  ├─ blueprint_data.py     # 单一数据源
│  ├─ gen_drawio.py         # 生成 .drawio
│  ├─ render_graphic.py     # 生成 .png/.pdf
│  ├─ build_enums.py        # 生成 .xlsx 与 .md
│  ├─ check_blueprint.py    # 校验四条 AC
│  └─ negative_control.py   # 反向对照
└─ docs/
   ├─ exit-blueprint.drawio
   ├─ exit-blueprint.png
   ├─ exit-blueprint.pdf
   ├─ exit-blueprint-steps.xlsx
   ├─ enums/*.md
   └─ checks/*.log
```
