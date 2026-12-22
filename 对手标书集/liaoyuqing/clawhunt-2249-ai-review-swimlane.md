# AI 输出复核流程泳道图（会员空间）

会员空间里的员工用 AI 助手写对客文案、活动通知、招商材料，草稿在事实、承诺、金额、隐私上都可能出错。
本仓库交付一张可执行的流程设计图：AI 只能把草稿写进复核队列，任何对外发送都必须由人工点击，
复核结果、超时作废、留痕与周度回流都在同一张图上定义清楚。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `dist/review-flow.drawio` | 泳道图源文件，draw.io / diagrams.net 直接打开即可编辑导出 |
| `dist/review-flow.png` | 位图版，用于文档与评审 PPT 截图 |
| `dist/review-flow.pdf` | 矢量版，用于打印与正式归档 |
| `docs/step-table.md` | 步骤说明表：28 个步骤的输入、输出、判定规则与对应节点 id |
| `docs/risk-rules.md` | 风险分级规则表：低 / 中 / 高三级排他判据，每级 3 个虚构示例场景与复核配置 |
| `docs/reject-reasons.md` | 驳回原因枚举：7 项，含「涉及金额」 |
| `docs/status-enum.md` | 复核任务状态枚举：7 个状态及其允许转出、终态标记 |
| `data/process.json` | 唯一数据源：泳道、节点、连线、规则表、枚举表都写在这里 |
| `dist/render-manifest.json` | 本次构建的数据源 sha256 与产物字节数，用于证明三份图同源 |

## 快速开始

```bash
python -m pip install -r requirements.txt
python scripts/build_diagram.py        # 重建 drawio / PNG / PDF / 四张说明表
python scripts/validate_diagram.py     # 机器校验四条验收判据，全通过退出 0
python -m unittest discover -s tests -v
```

## 三份图为什么一定一致

`scripts/build_diagram.py` 从 `data/process.json` 读一次数据，分别写成 mxGraph XML、matplotlib 位图与 PDF；
三份产物不各自维护坐标与文字，节点几何由 `scripts/diagram_model.py` 统一计算。构建结束时写入
`dist/render-manifest.json`，记录当前 `data/process.json` 的 sha256 与三份产物的字节数。
`scripts/validate_diagram.py` 会重新计算数据源 sha256 并与清单比对：改了数据却忘记重建，校验会直接 FAIL，
不会出现「图是旧的、表是新的」这种交付。

## 流程要点

- **唯一对外出口**：草稿只能由 AI 泳道写入 `n_queue`（复核队列）；对外发送节点 `n_publish_exec` 只有一条入边，来自人工节点 `n_publish_click`。AI 节点没有任何直达发布、发送节点的连线，校验脚本按路径穷举验证这一点。
- **风险分级是排他网关**：`n_risk` 三个出口分别是低风险（仅内部使用、不对外）、中风险（发送给单个会员）、高风险（公开发布，或涉及承诺、合同、价格），命中高风险后不再降级，必须走管理层二次复核。
- **金额不做推导**：AI 只识别并高亮金额片段，输出 `amount_spans[]`，不换算、不汇总、不报价；复核人逐条核对来源，不一致即驳回并勾选「涉及金额」。
- **超时是定时事件**：入队即开始计时，24 小时到点只提醒复核人、不改状态，72 小时到点直接置为已作废并锁稿。图上两个定时器用沙漏形状（draw.io 中 `shape=mxgraph.flowchart.delay`）、虚线连接，步骤说明表里类型标为「定时事件」。
- **状态与驳回原因枚举**：`review_task.status` 只有 7 个取值，终态不可再流转；驳回必须勾选枚举原因并写批注，`reject_reasons[]` 落库供周度原因分布统计。
- **留痕与回流**：原稿、修改后版本、复核人岗位与时间、复核意见都写 `audit_log`（append-only）；每周统计通过率、修改率与驳回原因分布，回流到提示词与知识库。

## 数据模型

`data/process.json` 顶层四个键：

- `lanes`：5 条泳道，按岗位排列（请求人 / 员工 AI 助手 / 复核人 / 管理层 / 会员空间平台）。
- `nodes`：节点数组，字段 `id`、`lane`（0 起）、`row`（同泳道内纵向顺序）、`kind`（task / event / decision / timer / document / note / end）、`label`（`\n` 换行）、`step`（类型、输入、输出与状态变更、判定规则）；定时器另有 `timer_hours`，对外节点标记 `external`。
- `edges`：连线数组，字段 `id`、`src`、`dst`、`label`、`route`（straight / horizontal / channel / elbow / gutter / side_in / loop_left），可选用 `mid_row`、`side` 控制走线，用 `style: dashed` 画虚线。
- `risk_rules` / `reject_reasons` / `status_enum`：三张规则表的原始数据，说明表由它们渲染，不手写。

改流程只改这个 JSON，然后重跑 `python scripts/build_diagram.py`；不需要手动挪坐标，节点按 `row` 自动排布，连线按 `route` 自动算折点。

## 校验脚本判的是什么

`scripts/validate_diagram.py` 共 33 项断言，分五组：

1. **同源与几何**：drawio 顶点 / 文字 / 连线与数据源一一对应；节点不重叠、连线不穿节点；PNG 尺寸等于画布；PDF 页数正常；`render-manifest.json` 的 sha256 与当前数据一致。
2. **AC1**：规则表低 / 中 / 高每级至少 2 条，且示例场景都带虚构标记；图上风险网关恰好 3 个出口，标签分别含低 / 中 / 高。
3. **AC2**：每个 AI 节点都能到达 `n_queue`；AI 节点没有直达对外节点的边；对外节点只有一个人工入边；AI 到对外节点的每条路径都必须经过队列与人工节点。
4. **AC3**：定时器恰好两个（24 小时、72 小时）；drawio 中为沙漏形状；相关连线为虚线；步骤说明表把两行标为「定时事件」并含 24 / 72；24 小时连到人工节点，72 小时连到已作废。
5. **AC4**：状态表恰好 7 个且名称集合与需求一致，每个状态都有允许转出；驳回原因至少 6 项、含「涉及金额」、编号不重复。

`tests/test_deliverable.py` 在这个基础上做变异测试：往数据里塞一条 AI 直发外部的边、删掉高风险等级、把 72 小时定时器改成普通任务、删掉「已发送」状态、把「涉及金额」改名，
每种改法都必须让校验脚本退出码 1 并打印对应的 FAIL 行——这样「校验通过」才有意义。

## 目录结构

```text
data/process.json            唯一数据源
scripts/diagram_model.py     布局计算：泳道坐标、节点盒子、折线路由、几何自检
scripts/build_diagram.py     drawio / PNG / PDF / 四张说明表的构建入口
scripts/validate_diagram.py  33 项验收断言与退出码
tests/test_deliverable.py    正例 + 五个变异反例
dist/                        drawio、PNG、PDF、清单、构建摘要
docs/                        四张说明表（ASCII 文件名，标题为中文）
evidence/                    构建、校验、测试的真实输出
```

## 示例数据声明

仓库内所有示例企业、会员、金额、活动名称均为虚构，用于演示规则判定，不包含真实个人信息、真实企业名或客户信息。
