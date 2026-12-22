# clawhunt-2273-member-space-persona-card

会员空间平台 · 品牌：定位与主张 · 工单 **PID 2273** 的交付仓库。

产出物是一张 **A4 单页画像卡**（成长期企业创始人）与配套的**待验证假设清单**。画像卡里的
企业、人物、比例与话术全部为虚构设定，不含任何真实人物或机构信息；卡片上用 `[F]`（虚构设定）、
`[H1]`–`[H10]`（待验证假设）、`[推断]`（公开行业研究与常识推论）三种标注区分信息可信度。

## 产物

| 产物 | 路径 | 说明 |
| --- | --- | --- |
| 画像卡（一页 PDF） | `persona-card.pdf` | 仓库根目录，A4 纵向单页，2 栏 × 4 区块，共 8 个栏目 |
| 画像卡源文件 | `docs/persona-card.md` | 同一份内容的 Markdown 版，便于评审与 diff |
| 待验证假设清单 | `docs/assumptions.md` | 10 条假设，逐条给出依据、验证方法、通过判据、观察窗口 |
| 画像数据源 | `data/persona.json` | 单一数据源，PDF 与两份 Markdown 都由它生成 |
| 对接契约 | `mock/persona-contract.json` | 与相邻工单的 mock 对接点（见下文） |

## 目录结构

    data/persona.json            画像数据源：8 个栏目、标注、10 条假设
    tools/make_card.py           PDF 与 docs/persona-card.md 生成器（ReportLab，本地中文字体）
    tools/make_assumptions.py    docs/assumptions.md 生成器
    tools/run_checks.py          一条命令：重建全部产物并跑完全部检查
    tests/test_layout.py         排版单元测试：中文禁则换行、两栏配平、标注词表
    tests/verify_card.py         验收断言：AC1/AC2/AC3 加页面格式与密钥卫生
    mock/persona-contract.json   相邻工单对接契约（消费/提供字段）
    mock/positioning.stub.json   S1-BRAND-001 定位主张的接口桩
    docs/checks/                 实测输出（构建日志、版式测试、验收日志、指标）
    persona-card.pdf             交付用的单页 PDF（仓库根目录）

## 依赖与环境

- Python 3.11+（实测 3.11.9）
- `reportlab` 4.3.0：绘制 PDF
- `pypdf` 6.1.1：读取 PDF、做验收断言
- 中文字体：从本机 `C:/Windows/Fonts/msyh.ttc` 与 `msyhbd.ttc` 读取（Windows 自带）。非 Windows 机器上只需把 `tools/make_card.py` 顶部的 `FONT_DIR` 与字体文件名换成任意中文字体，其余逻辑不变。
- 不访问网络，不引入任何向境外发送数据的第三方 SDK，不需要任何账号或密钥。

安装：

    python -m pip install -r requirements.txt

## 一条命令跑完全部检查

    python tools/run_checks.py

预期输出末尾为：

    == stages ==
    build-card           EXIT=0
    build-assumptions    EXIT=0
    layout-tests         EXIT=0
    verify               EXIT=0

    PDF_PAGES=1
    SECTION_COUNT=8
    ASSUMPTION_COUNT=10
    ...
    ALL_CHECKS=PASS

退出码 0 表示全部通过。该命令会重建 `persona-card.pdf`、`docs/persona-card.md`、
`docs/assumptions.md`，并把每一步的真实输出写进 `docs/checks/`。

## 分步运行

    python tools/make_card.py          # 只重建 PDF 与 docs/persona-card.md
    python tools/make_assumptions.py   # 只重建 docs/assumptions.md
    python tests/test_layout.py        # 排版单元测试（13 项断言）
    python tests/verify_card.py        # 验收断言（19 项检查）

`tests/verify_card.py` 支持 `--log <路径>`，把 UTF-8 报告同时写入文件，便于留证。

PDF 用 ReportLab 的 `invariant=1` 生成：同一份 `data/persona.json` 重复构建得到字节完全相同的文件，
`docs/checks/card-metrics.log` 里记录的 sha256 因此可以作为产物指纹复核。

## 自检怎么做的

`tests/verify_card.py` 用 `pypdf` 抽取 PDF 文本层后断言，不依赖人工看图：

- **AC1 8 个栏目**：数据源栏目数 = 8；8 个栏目标题在 PDF 文本层全部命中；`01`–`08` 编号齐全；markdown 源同 8 个二级标题；契约声明 2 栏 × 4 个。
- **AC2 假设 ≥ 6 条**：数据源 10 条；每条都有非空的验证方法与通过判据；`docs/assumptions.md` 的 `## H#` 条目数与数据源一致；PDF 中出现 10 个不同的 `[H#]` 标注。
- **AC3 全部虚构**：27 个真实人物与机构名做禁名单扫描，命中 0；PDF 含“全部虚构”声明与 `[F]` 标注；数据源含 `F` 图例。
- **格式**：PDF 恰好 1 页、页面 595.28 × 841.89 pt（A4）；正文无未填写的空白标记与待办标记；PDF 文本层可提取且不少于 1500 字；仓库文本无平台密钥串。

`tests/test_layout.py` 守住排版质量：换行不把 `，。、；）` 等标点推到行首、不把 `（「“` 留在行尾、
换行后拼接不丢字、8 个栏目按 4/4 分两栏且两栏高度差小于 2pt、标注词表封闭（只能是 `F`、已知 `H#` 或 `推断`）。

## 从零复现

    git clone https://github.com/liaoyuqing/clawhunt-2273-member-space-persona-card.git
    cd clawhunt-2273-member-space-persona-card
    python -m pip install -r requirements.txt
    python tools/run_checks.py

网络受限、git clone 连不上 GitHub 时，改用匿名打包地址解压后再跑同一条命令：

    curl -L -o card.tar.gz https://codeload.github.com/liaoyuqing/clawhunt-2273-member-space-persona-card/tar.gz/refs/heads/main
    tar -xzf card.tar.gz --strip-components=1 -C ./clawhunt-2273-member-space-persona-card
    cd clawhunt-2273-member-space-persona-card && python -m pip install -r requirements.txt && python tools/run_checks.py

## 与相邻工单的 mock 对接点

`mock/persona-contract.json` 是给下游工单读的契约。画像卡本身不依赖任何外部服务，
所有跨工单依赖都以桩文件或纯数据形式先行。

| 方向 | 工单 | 模块 | 对接内容 |
| --- | --- | --- | --- |
| 消费 | S1-BRAND-001 | 品牌：定位与主张 | 只读 `positioning.statement`（一句话定位）。未就绪时读 `mock/positioning.stub.json` 的空串，卡片照常生成 |
| 提供 | S1-BRAND-004 | 会员分层与权益设计 | 提供 `segment.code = growth_founder` 与 `facets`（阶段/营收带/人数带/行业/目标），下游据此写分层条件 |
| 提供 | S2-GROWTH-002 | 招商业务员工作台 | 提供 `docs/assumptions.md` 的 H1–H10 作为拜访记录里的待验证项，回填结论后写回 CRM |

其余集成点：

- 招商话术脚本读 `sections[key=hooks]`，得到三条话术；
- 小程序会员端引导页读 `sections[key=expectation]`，得到 5 条期待；
- CRM 线索评分读 `facets.revenue_band` 与 `facets.headcount_band`，只用区间代码，不含任何个人信息。

## 已知限制

1. **内容是假设，不是调研结论**。所有比例、区间、话术都是设计约定，`[H#]` 标注的 10 条假设必须按 `docs/assumptions.md` 的方法在真实会员数据与访谈中验证后才能对外引用。
2. **字体取自运行机器**。PDF 从运行机器的 Windows 字体目录读取中文字体，非 Windows 环境需要替换字体路径。
3. **只覆盖一个画像**。本卡不包含招商业务员视角，也不包含会员企业决策链上其他角色（如财务负责人、销售负责人）的画像，这些属于相邻工单范围。
4. **版式为固定双栏**。两栏归属由 `tools/make_card.py` 的配平算法按内容高度自动切分，内容大改后需重跑 `python tools/run_checks.py` 确认仍是单页。

## 许可与数据

仅用于本工单交付与客户内部评审。示例数据全部虚构；仓库不含任何客户名称、真实个人信息、密钥或令牌。