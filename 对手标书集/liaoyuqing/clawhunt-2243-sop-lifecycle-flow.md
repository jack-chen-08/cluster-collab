# SOP 生命周期泳道图（虚构示例）

会员空间平台知识库中 SOP 文档「编写 → 审核 → 会签 → 发布 → 复审 → 修订/废止」全生命周期的泳道图交付物。图中 SOP 内容、岗位分工与日期均为虚构示例，不含任何真实企业、客户或个人信息。

同一份数据源驱动三种格式与两张说明表，因此 drawio、PNG、PDF 的节点、连线、文字与编号逐项一致；三者都内嵌数据源 sha256，校验脚本会逐项比对。

## 1. 交付物

| 文件 | 说明 |
| --- | --- |
| build/sop-lifecycle.drawio | 可编辑源图（mxGraph XML，draw.io / app.diagrams.net 直接打开） |
| build/sop-lifecycle.png | 4960 × 2920 像素位图（2 倍缩放） |
| build/sop-lifecycle.pdf | 单页矢量 PDF（1860 × 1095 pt） |
| docs/steps.md | 步骤说明表（14 步，含岗位、输入、动作与判定、输出/状态） |
| docs/status-enum.md | SOP 状态枚举表（7 个状态）与流转表（12 条） |
| docs/version-and-review-rules.md | 版本号规则与定期复审规则 |
| docs/checks/ac-states.log | 逐条验收标准的机器可读检查记录（42 项，末行汇总） |
| build/manifest.json | 构建清单：数据源哈希、产物字节数与哈希、数量统计 |

## 2. 环境与依赖

- Python 3.11+（实测 3.11.9）。
- 依赖：PyYAML、Pillow、reportlab；测试用 pytest。
- 中文字体：Windows 下自动使用系统字体目录中的微软雅黑（msyh.ttc / msyhbd.ttc）或黑体（simhei.ttf）；其他平台请用环境变量指定字体文件：
  - SOP_FONT：正文字体文件
  - SOP_FONT_BOLD：粗体字体文件
- 不需要数据库、外部账号或网络；不引入任何向境外发送数据的第三方 SDK。

安装与构建：

    python -m pip install -r requirements.txt
    python scripts/build_diagram.py

预期输出（节选）：

    built build/sop-lifecycle.drawio 27706 bytes e316431930ba
    built build/sop-lifecycle.png 446103 bytes 279aac74f6b5
    built build/sop-lifecycle.pdf 161116 bytes 25ae12ef0f29
    counts lanes=6 nodes=19 edges=23 steps=14 statuses=7 transitions=12
    RESULT: OK

机器校验与测试：

    python scripts/validate_diagram.py
    python -m pytest -q

预期输出：校验脚本逐条打印 AC1–AC4 与产物一致性检查，末行 RESULT: PASS（42 项）；pytest 输出 7 passed。

## 3. 数据源与重建方法

所有内容都在 data/sop_lifecycle.yaml：

- meta：画布尺寸、泳道起点与高度、标题；
- lanes：6 条岗位泳道（内容负责人、员工 AI 助手、会员空间平台、部门主管、管理层、相关岗位员工）；
- nodes：节点（起始/结束、处理、复核队列、定时事件、排他网关、注释），带绝对坐标与步骤号；
- edges：连线折线坐标、标签、虚线标记；
- steps：步骤说明表数据；
- statuses / transitions：7 个状态与 12 条流转（含触发条件与操作岗位）。

改流程时只改 YAML，然后重新运行 python scripts/build_diagram.py，三种格式与两张表会一起更新；脚本对同一数据源是确定性的（同一输入两次构建字节完全一致，测试 test_build_is_deterministic 覆盖）。

## 4. 三种格式的一致性保障

1. 单一数据源：节点坐标、文字、连线折线只写一处，三个渲染后端（drawio XML、Pillow 位图、ReportLab 矢量）读取同一份坐标。
2. 同源哈希：manifest.json 记录数据源 sha256；drawio 在 mxGraphModel 上写 dataSourceSha256 并加一条 XML 注释；PNG 写入 tEXt 块 SourceSha256；PDF 写入 Subject。校验脚本要求三者都等于当前数据源哈希。
3. 数量核对：drawio 中每个节点与连线都能解析，连线端点必须存在；PNG 尺寸必须等于画布 2 倍；PDF 必须为 1 页 1860 × 1095 pt。
4. 结构核对：7 个状态从「草稿」全部可达、「已废止」无出边、12 条流转均带触发条件与岗位、6 条泳道齐全、G1/G2 两个排他网关各有 2 条以上出边。

## 5. 与验收标准的对应

| AC | 图中位置 | 校验检查 |
| --- | --- | --- |
| 1. 至少 6 条岗位泳道，含主管审核与管理层会签两个排他网关 | 六条横向泳道；部门主管泳道菱形 G1（×，通过/退回）、管理层泳道菱形 G2（×，通过/否决） | AC1 共 9 项：泳道数、六条泳道名、网关数、两个网关的出边数与 × 标记 |
| 2. AI 起草连到复核队列，标注不得直接发布、金额由人工填写 | 员工 AI 助手泳道「生成草稿」→ 会员空间平台泳道「复核队列」；旁注「AI 产出只是草稿，不得直接发布；价格与金额只能由人工填写，AI 不计算金额」 | AC2 共 6 项：队列节点、AI 草稿→队列连线、连线起点泳道、两条标注、人工补全节点 |
| 3. 定期复审以定时事件表示，6 个月与关联流程变更两种触发 | 会员空间平台泳道时钟图标「定时事件：满 6 个月 / 或关联流程变更触发」，由发布节点虚线连入，接「置待复审」 | AC3 共 4 项：定时节点、6 个月文案、关联流程变更文案、发布→定时连线 |
| 4. 7 个状态枚举表，每条流转写明触发条件与操作岗位 | docs/status-enum.md（由数据源生成） | AC4 共 7 项：状态数、状态名、流转数、触发条件与岗位完整、端点合法、可达性、终态 |

## 6. 目录结构

    data/sop_lifecycle.yaml          唯一数据源
    scripts/build_diagram.py         生成 drawio/PNG/PDF 与两张表
    scripts/validate_diagram.py      机器校验 AC1–AC4 与三格式同源
    scripts/collect_evidence.py      重采集 evidence/ 日志（UTF-8 直写）
    tests/test_deliverable.py        7 个自检用例
    docs/                            说明表、规则说明、检查记录
    build/                           drawio / PNG / PDF / manifest
    evidence/                        构建、校验、测试的真实运行日志

## 7. 已知限制

- drawio 文件使用非压缩 mxGraph XML，任何 draw.io 版本均可打开；节点为绝对坐标，不依赖容器嵌套，便于脚本稳定生成。
- PDF 为中文字体嵌入的矢量图（字体子集嵌入），不依赖阅读器本地字体。
- 图中不包含真实业务数据：金额字段在节点上标注为「人工填写」，示例版本日期仅为演示。
