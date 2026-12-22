# 创始人播客生产发布与听众转化流程泳道图（S1-BP-018）

把「创始人播客」从选题到听众转化的一次完整生产链路，画成一张可直接贴进需求评审的泳道图，并把每一步的输入、输出、承接系统、角色职责与判定口径写成可核对的表格。

本仓库交付的是流程设计文档与可复现的作图工程：泳道图有 Mermaid 源、drawio 源与 SVG/PNG/PDF 三种渲染件，说明文档与图中的节点同源于一份模型文件（`src/podcast_swimlane/model.py`），改一处不会出现图文打架。

## 一、交付物

| 文件 | 内容 |
|---|---|
| `diagram/podcast-swimlane.mmd` | Mermaid 源文件（泳道即 subgraph，29 个步骤、2 个排他网关、2 个定时事件节点、1 个子流程、1 个复核队列、1 条红线标注） |
| `diagram/podcast-swimlane.svg` / `.png` / `.pdf` | 渲染件，由 `src/podcast_swimlane/render.py` 按模型坐标绘制；PNG 同时给出像素尺寸，便于核对清晰度 |
| `diagram/podcast-swimlane.drawio` | 纯 XML 的 drawio 工程文件，可直接在 draw.io 打开继续编辑 |
| `docs/02-roles-and-stages.md` | 7 个角色（含职责边界与步骤数）与 7 个阶段（含阶段带、步骤列、主导岗位、阶段交付物） |
| `docs/03-step-io.md` | 32 个节点的输入、输出、承接系统、交接说明与对应验收条款 |
| `docs/04-program-states.md` | 10 个节目状态、进入/离开条件与 16 条状态迁移 |
| `docs/05-funnel-metrics.md` | 12 个转化漏斗指标的定义、公式、数据来源、统计时点、责任岗位与口径提醒 |
| `docs/06-guest-authorization.md` | 嘉宾授权要点清单（10 条判定 + 撤回与下架机制） |
| `docs/07-revisions.md` | 修订登记表、开放项与数据声明 |
| `docs/08-verification.md` | 复现命令与预期输出 |

## 二、目录结构

```
podcast-swimlane/
  src/podcast_swimlane/
    model.py           单一事实源：泳道、节点、连线、阶段、状态、迁移、指标
    render.py          按模型坐标渲染 SVG/PNG/PDF（matplotlib）
    emit_mermaid.py    生成 Mermaid 源
    emit_drawio.py     生成 drawio XML
    export_docs.py     由模型生成说明文档表格
    funnel.py          漏斗指标计算（只依赖标准库）
    stub_s1int.py      外部系统接口桩（不联网、不读写真实业务库）
  scripts/
    build_artifacts.py 一键生成图与文档，并打印字节数
    check_model.py     打印模型规模与自检问题数
    list_artifacts.py  列出制品字节数、PNG 像素与 SVG 点尺寸
    trace_ac.py        按 AC 逐条打印可核验证据
  data/funnel_fixture.json  6 期虚构样本数据
  docs/                     说明文档
  diagram/                  图源与渲染件
  tests/                    模型契约、制品、指标三类测试
```

## 三、依赖与运行环境

- Python 3.11 及以上；第三方依赖只有 `matplotlib` 与 `pytest`（见 `requirements.txt`）。
- 生成 Mermaid 与 drawio 源文件不需要 Node、不需要 Graphviz、不需要 mmdc。
- 渲染 SVG/PNG/PDF 不需要浏览器：本工程用 matplotlib 直接绘制，中文字体优先取 Microsoft YaHei，缺失时回退 SimHei / Noto Sans CJK SC。
- 说明：本机没有安装 mmdc，且 mmdc 渲染 PNG 需要本地 Chromium 或 Puppeteer；本工程改为按模型坐标渲染，输出的 SVG 与 Mermaid 源在节点、网关、定时事件、子流程上一一对应，由测试逐项断言。
- 外部依赖 S1-INT（调研与访谈工具）尚未交付，选题来源采集与修订来源回填两处用 `src/podcast_swimlane/stub_s1int.py` 接口桩先行，联调时只替换实现，不改流程图结构。

## 四、生成与校验

```bash
# 1) 生成全部图与文档（在仓库根目录执行）
python scripts/build_artifacts.py

# 2) 打印模型规模与自检问题数
python scripts/check_model.py

# 3) 跑测试（模型契约 + 制品 + 指标）
python -m pytest -q

# 4) 单独算一遍漏斗指标（按路径执行，不依赖 PYTHONPATH）
python src/podcast_swimlane/funnel.py data/funnel_fixture.json
```

测试需要能导入 `src/` 下的包：`tests/conftest.py` 已把 `src` 加入 `sys.path`，直接 `python -m pytest -q` 即可；若从别的目录跑，设 `PYTHONPATH` 指向 `src`。

## 五、图的结构

- **7 条岗位泳道**（与订单要求的岗位一致）：内容负责人（制片）4 步、运营 10 步、会员经理 4 步、嘉宾（会员企业代表／外部嘉宾）3 步、管理层 2 步、员工 AI 助手 3 步、会员空间平台 6 步。
- **7 个阶段 A0–A6**：A0 选题与立项、A1 邀约与授权、A2 录制与后期、A3 AI 草稿与入队、A4 校对·送审·终审、A5 发布与知识库、A6 转化与回收。
- **两条阶段带**：阶段带 A 覆盖 A0–A3（到 AI 草稿入队止），阶段带 B 覆盖 A4–A6（从校对开始）；两层在 P2 复核队列处交接，跨带连线用三折线绕行，不穿过节点。
- **2 个排他网关**：A1 月度选题评审（立项→M1／搁置·回池→P1，2 个分支）、G3 嘉宾审阅并删敏（同意·涉及对外表述→A2／同意·不涉及→P3／要求修改·退回→M4，3 个分支）。
- **2 个定时事件节点**：O7 T+7 天效果回收、O8 T+30 天回收与归档；由 O4 发布节点以定时连线触发，另有 O7→O8 的继续跟踪连线，共 3 条定时连线。
- **1 个子流程**：SP1 招商接待与参观流程，由 P5 线索写入指向，折叠画法；上游链路为 P4 留资表单 → S4 线索初筛 → P5 线索写入 → SP1。
- **1 个复核队列与 1 条红线**：P2 复核队列收纳 I1 文字稿与 I2 shownotes／金句卡草稿；P2 到 N1 的红线标注「AI 草稿不得直接对外发送」。
- 规模：32 个节点、29 个步骤、37 条连线、10 个节目状态、12 个漏斗指标；PNG 像素尺寸与各制品字节数由 `scripts/list_artifacts.py` 现场打印。

## 六、验收条款对照

| 条款 | 订单要求 | 落点 | 实测 |
|---|---|---|---|
| AC1 | 至少 7 条岗位泳道、18 个步骤，含选题评审与嘉宾审阅两个排他网关 | `model.py` 的 LANES／NODES／EDGES；`diagram/podcast-swimlane.mmd`、`.svg`、`.png` | 7 泳道、29 步骤、2 网关；A1 两分支、G3 三分支（`evidence/07-ac-trace.log`） |
| AC2 | AI 生成草稿步骤连到复核队列节点，并标注不得直接对外发送 | I1→P2、I2→P2；P2→N1 红线标注 | 入队连线 2 条、红线 1 条（`evidence/07-ac-trace.log`） |
| AC3 | 节目状态枚举表含 10 个状态；发布后 7 天与 30 天数据回收以定时事件表示 | `docs/04-program-states.md`；O7／O8 定时节点与定时连线 | 10 状态、2 个定时节点、3 条定时连线（`evidence/07-ac-trace.log`） |
| AC4 | 听众留资到招商线索的衔接以子流程符号指向招商接待与参观流程 | P4→S4→P5→SP1；SP1 子流程符号 | 子流程 1 个、入口连线 1 条（`evidence/07-ac-trace.log`） |

## 七、数据与合规

- 示例数据全部虚构：企业名、节目编号、人名一律不出现真实主体；授权台账只存岗位，不存姓名与手机号。
- 不包含任何连接串、口令或密钥；`stub_s1int.py` 只做接口签名与字段校验，不发起网络请求。
- 仓库不含 `.git`、`.venv`、`__pycache__`、`.pytest_cache` 等本地目录，`.gitignore` 已覆盖；渲染件不含本机绝对路径。
- 全流程不做金额计算，AI 也不计算任何金额；金额口径由人工在工单维护。

## 八、已知限制

- 渲染件为静态位图与矢量图，不可拖拽编辑；需要继续排版时用 `diagram/podcast-swimlane.drawio`。
- Mermaid 源未用 mmdc 渲染（本机缺 Chrome），结构以 SVG/PNG/PDF 为准，逐项一致性由测试断言。
- 未包含真实系统截图与真实运营数据，指标示例值只用于验证公式可复算。
- 嘉宾授权清单是流程要点，不替代法务出具的标准授权书文本。
