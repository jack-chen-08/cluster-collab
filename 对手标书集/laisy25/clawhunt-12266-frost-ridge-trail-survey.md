# 霜岭雪道巡检志 · 2026 开板前 96 段雪况与风险清查 —— 题包交付（ClawHunt #12266）

> **一句话**：一道「图表切换过渡 · Visual Coding SVG 与动画 · 困难」题——虚构雪场「霜岭雪场 · FROST RIDGE」在开板前对 **8 条雪道 × 12 个桩段 = 96 段**做雪况与风险巡检；同一批 **96 枚标记**在 **雪道图 / 纵剖面 / 雪深柱阵 / 风矢场 / 巡检台账** 五种视图间连续变形（600ms、可打断、可逐道巡完、可导出 SVG/CSV），并在一页里对账六 KPI、雪道档案、桩段档案、12 枚桩段图例、数据表与复制/导出。
> **客户要的**：一道完整的题（原始需求 / 输入素材 / 参考成品 / 验收 rubric 四部分）——不是业务系统。
> **状态**：交付包已就绪（`main` 已推送；基线 commit 与校验值见 §九）；本机实跑 **45 passed in 131.88s**（`evidence/tests.txt`，末轮实跑）；fresh clone 复核见 §五 与 `evidence/fresh-clone.txt`。
> **选题与去重**：雪场雪道（虚构）；与同批已占用的票房、潮汐、窑火、轨交、精酿啤酒节、天文台变星、城镇宜居指数、风电场、城市声景均不同；视图 id `trail / profile / pulse / vane / ledger` 与同批 55 个题包 **0 交集**（`evidence/cross-check.txt`）。

---

## 一、一眼看懂（四部分对照）

| 四部分 | 落点 | 内容 |
| --- | --- | --- |
| 1. 原始需求 | [`brief.md`](brief.md) | 虚构委托「霜岭山地运营中心 · 雪季编务组」的三轮演进：**R1** 静态五视图与口径 → **R2** 连续变形与交互（客户点评「切换要像剪辑，不像翻页」）→ **R3** 导出、分享、手机、无障碍与工程质量（点评「能带走、能上手、能过审」）；§1–§3 需求，§4 可判定契约，§5 交付与自测 |
| 2. 输入素材 | [`input/`](input/) | `input/data/`：8 条雪道 + 12 个桩段 + 96 条原始读数（`readings.csv`）+ 规则 `rules.json` + 视图文案 `meta.json` + `README.md` 数据字典；`input/design/`：视觉 token、设计说明、两张目标参考图（`design-desktop.png` 1440×960、`design-mobile.png` 390×844）；`input/generate.py` 固定常量生成器（`--check` 逐字节复算） |
| 3. 参考成品 | [`reference/`](reference/) | 离线单页：`index.html` + `styles.css` + `data.js`（只含原始读数/元数据/规则） + `engine.js`（模型/文案/五视图几何/海报/CSV） + `app.js`（补间/播放/键盘/深链/导出/响应式）；**零构建、零网络、零第三方库**，`file://` 直开 |
| 4. 验收 rubric | [`rubric.md`](rubric.md) | **40 条是 / 否**：视觉与可用性 V1–V9、功能与交互 F1–F12、定量结果 Q1–Q10、来源合规与交付 S1–S5、去重与边界 D1–D4；每条含判定问题、达标条件、反例、对应测试/证据；附「验收原文 ↔ 条目 ↔ 测试」映射、注入式自检反例、边界锚点表 |

附带：`rubric-index.csv`（40 条 rubric 的 CSV 索引：编号/类别/级别/判定问题/达标条件/反例/对应测试，便于逐条勾选）、`tests/`（独立 oracle + 45 项离线验收 + 证据采集 + 去重 + 清单）、`evidence/`（实跑输出、截图、导出样例、去重、清单）、[`SOURCES.md`](SOURCES.md)（来源 / MIT 逐句授权 / 改写示例 / 限制）、[`LICENSE`](LICENSE)（MIT 正文 + 授权范围说明）、`identify.py`（题目指纹）。

### 目录结构

```
clawhunt-12266/
├── brief.md                 原始需求（R1–R3 + §4 契约 + 交付与自测）
├── rubric.md                验收 rubric（40 条是/否 + 反例 + 映射 + 自检反例）
├── SOURCES.md               来源与授权（MIT 逐句映射 / 改写示例 / 去重口径 / 限制）
├── README.md                本文件
├── LICENSE                  MIT 正文 + 授权范围说明
├── identify.py              题目指纹（brief / data / key 三列 SHA-256）
├── pytest.ini               离线验收配置
├── input/                   给做题者的输入素材
│   ├── README.md            素材说明与运行环境
│   ├── generate.py          固定常量 → input/data/* + reference/data.js（--check）
│   ├── data/                trails.json / segments.json / rules.json / meta.json / readings.csv / README.md
│   └── design/              tokens.json / design-notes.md / design-desktop.png / design-mobile.png / make_design.py
├── reference/               参考成品（可离线运行的单页）
├── tests/                   conftest.py / oracle.py / test_story.py（45 项） / capture_evidence.py / cross_check.py / manifest.py / dump_oracle.py
└── evidence/                实跑输出、五视图+选中态+手机截图、导出 SVG/CSV/渲染图、去重、清单
```

---

## 二、运行参考成品

- **环境**：任意近期桌面 Chromium（本机实测 **151.0.7922.34**，Windows 11 x64）。不需要 Node、构建、网络、账号或环境变量。
- **启动**：直接以 `file://` 打开 `reference/index.html`（或双击）。控制台应零报错；约 0.2s 内 `body[data-ready="true"]`，96 枚标记就绪。
- **最小验收动作**（纯浏览器 5 步）：
  1. 首屏应见：品牌「霜岭雪场 · FROST RIDGE」、标题「霜岭雪道巡检志」、六 KPI、五视图 tab、8 枚雪道按钮、播放/速度、图表、提示/看点、12 枚桩段图例，以及右栏「雪道档案 / 桩段档案 / 带走这一页」。
  2. 点五个视图 tab（雪道图 / 纵剖面 / 雪深柱阵 / 风矢场 / 巡检台账）：96 枚标记连续变形（600ms），标题、副题、读图提示、看点、静态层、播报同步。
  3. 点一条雪道按钮或图例 `S5`：雪道高亮/行带、桩段强调（橙描边 + 其余 0.30）、档案与 URL hash 同步；`清除桩段` 或 `Esc` 取消。
  4. 点 `▶ 巡完全程`：逐道播放，`1×` 1400ms/道、`2×` 700ms、`0.5×` 2800ms，`t8 → t1` 回绕；`⏸ 暂停` 即停。
  5. 点 `导出当前视图 SVG` / `导出数据表 CSV` / `复制当前链接`：分别得到 1200×840 自包含海报、96 行 × 12 列 CSV、当前规范 URL + toast/状态提示。
- **键盘**：视图 tab 与雪道按钮 `←/→/Home/End`；图表区聚焦后 `1–5` 切视图、`←/→` 换道、`Home/End`、`Space`/`P` 播放暂停、`Esc` 取消桩段；焦点可见 `2px` 湖蓝描边；首个 Tab 为「跳到主内容」。
- **深链**：`#view=<trail|profile|pulse|vane|ledger>&trail=<t1..t8>[&seg=<s1..s12>]`（顺序固定）；非法项逐项回退并写回规范 hash（如 `#seg=s3&trail=t8&view=vane` → `#view=vane&trail=t8&seg=s3`）。
- **减少动态**：`prefers-reduced-motion: reduce` 下全部切换瞬时完成、无补间；播放固定 1200ms/道、速度不改变节拍。
- **零网络验证**：断网/离线上下文打开，所有请求均为 `file://`；`test_offline_boot_no_network` 断言无外部请求、零控制台报错。

---

## 三、数据与口径（摘要；完整字典见 `input/data/README.md` 与 `brief.md` §4.1）

- **全部原创虚构**：8 条雪道（白桦径、云杉道、松针坡、寒星道、雪狐径、鹰嘴崖、雾凇岭、极光道）、12 个 100 m 桩段（S1 0–100 m … S12 1100–1200 m）、96 条巡检读数、品牌/巡检员/机构均为原创建模虚构；不含真实雪场、真实测量、个人隐私或凭证。由 `input/generate.py` 固定常量表生成，`--check` 可逐字节复算（5 份数据 + `reference/data.js` 共 6 个文件）。
- **原始字段（9 个定点整数，落在 `readings.csv`）**：`trail, segment, elev_m` 海拔(m)、`slope_tenths` 坡度(0.1°)、`snow_cm` 雪深(cm)、`hardness` 雪面硬度(0–100)、`wind_tenths` 风速(0.1 m/s)、`wind_dir_deg` 风向(0–359°，气象约定：风吹来的方向，0°=正北)、`vis_tenths` 能见度(0.1 km)。**派生值不落盘**：风险等级、需压雪、综合判定、难度、安全率、排名、均值、KPI、档案文案全部由参考成品与独立 oracle 实时计算。
- **判定规则（阈值全部含端点，按「高风险 → 注意 → 安全」短路）**：
  - 高风险：风速 ≥ 12.0 m/s，或能见度 ≤ 0.8 km，或雪深 < 20 cm，或硬度 ≥ 85，或（坡度 ≥ 22.0° 且雪深 < 30 cm）；
  - 注意：风速 ≥ 9.0 m/s，或能见度 ≤ 1.2 km，或雪深 < 30 cm，或硬度 ≥ 78，或硬度 ≤ 30，或坡度 ≥ 20.0°；
  - 需压雪：硬度 ≥ 78 或雪深 < 25 cm；
  - 综合判定：高风险 ≥ 1 段 → 暂缓开放；否则 注意 ≤ 4 且 需压雪 ≤ 2 且 平均雪深 ≥ 30.0 cm → 可开放；其余 整改后可开放；
  - 难度（按该道最大坡度）：< 12.0° 初级；< 18.0° 中级；< 24.0° 高级；否则 专家；
  - 安全率 = 安全段数 ÷ 12 × 100（1 位小数半入）；排名 = 1 + 安全率更高者数量（并列同名次、后续跳号）；关注段 = 风险最高、并列取桩段序小者；风向八方位 = `floor(((deg + 22.5) mod 360) / 45)`（展示加「风」）。
- **金值（与 oracle 逐字核对）**：

| 指标 | 值 | 说明 |
| --- | --- | --- |
| 可开放雪道 | `2 / 8` | 整改 3（t2、t5、t8）· 暂缓 3（t4、t6、t7） |
| 高风险桩段 | `8 / 96` | 占比 8.3% · 涉及 3 条雪道（t4、t6、t7） |
| 安全桩段 | `43 / 96` | 占比 44.8% |
| 需压雪桩段 | `23 / 96` | 占比 24.0% |
| 平均雪深 | `36.5 cm` | 最浅 鹰嘴崖 S2 · 18 cm |
| 最大风速 | `13.6 m/s` | 鹰嘴崖 S4 · 西南风（风向 240°） |
| 安全率/排名 | t1/t3 83.3% 第 1；t2 50.0% 第 3；t4 41.7% 第 4；t5–t8 25.0% 第 5 | 并列同名次、后续跳号 |
| 极值 | 最浅 t6-s2 18 cm；最大风/最陡 t6-s4（13.6 m/s、27.5°） | 唯一 |

- **边界锚点（节选；全量见 `evidence/oracle.txt` 与 `rubric.md` 边界表）**：风速 `12.0`→高风险、`11.9`→注意；能见度 `0.8`→高风险、`0.9`→注意；雪深 `18`→高风险+压雪、`24`→注意+压雪、`25`→注意不压雪、`29`→注意不压雪、`30`→安全；硬度 `87`→高风险、`84`→注意+压雪、`78`→注意+压雪、`30`→注意、`31`→安全；坡度 `26.6° + 雪深 29`→高风险、`22.3° + 雪深 32`→仅注意、`18.3°`→安全；风向 `22°`→北、`23°`→东北、`67°`→东北、`68°`→东、`337°`→西北、`338°`→北。
- **复算**：

```bash
python input/generate.py --check     # 6 个文件逐字节一致（5 份数据 + reference/data.js）
python tests/oracle.py               # 只读 input/data/ 独立复算：KPI/档案/40 条看点/边界
python -m pytest -o addopts= -q      # 45 项离线验收
```

---

## 四、题包结构与测试

- **独立复算**：`tests/oracle.py` 只读 `input/data/`（`trails.json`、`segments.json`、`rules.json`、`meta.json`、`readings.csv`），不引用 `reference/` 的派生实现；几何、文案、档案、KPI、CSV 与 `reference/engine.js` 为双实现，任何口径改动必须两边同步。
- **rubric 索引**：`rubric-index.csv`（UTF-8 BOM + CRLF，40 行 = V1–V9 / F1–F12 / Q1–Q10 / S1–S5 / D1–D4；列为 `编号,类别,级别,判定问题,达标条件（是）,反例（否）,对应测试/证据`）与 `rubric.md` 同源；`rubric.md` §九 另有人工条目复判示例 9 条。
- **45 项测试**（`tests/test_story.py`）：

| 层 | 项数 | 覆盖 |
| --- | --- | --- |
| A. 题包 / 数据 / 文档 / 证据（不启浏览器） | 10 | 四部分齐全；README 命令/限制；生成器复算与原始值不落盘；数据完整性与自洽；oracle 边界/并列/阈值；rubric 40 条是/否与映射；SOURCES/LICENSE 授权；设计 token 与设计稿逐字节；跨包去重；证据包与 MANIFEST |
| B. 参考成品离线验收（Playwright + Chromium） | 35 | 离线启动零网络；默认态文案；五视图几何 + 静态层；换道/并列；40 条看点；选段/清除；点标记；tooltip；复制成功/失败；深链 7 例；hashchange；历史只 replace；tab/雪道键盘；图表快捷键；600/420/260/280ms 与中帧；打断与无残留；播放五档；减少动态；五视图导出 SVG + 独立渲染；CSV 逐字节；数据表；手机 390×844；桌面 1440×960 首屏；尺寸变化；无障碍；CSP/工程约束；静态层内容；20 组视图两两切换；压力连点 |

- **复跑**：

```bash
python -m pytest -o addopts= -q      # 本机实跑 45 passed in 131.88s（末轮；见 evidence/tests.txt）
python input/generate.py --check     # 复算一致（6 个文件）
python input/design/make_design.py --check   # 设计稿与默认态逐字节一致（2 个文件）
python tests/manifest.py --check     # 清单与磁盘一致
python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-*   # 逐文件 SHA-256 去重
python identify.py                   # 题目指纹
```

> 注：`pytest.ini` 的 `addopts` 已含 `-p no:asyncio -ra --strict-markers`；加 `-o addopts= -q` 可看到 `N passed in Xs` 汇总行。仅用于验证的工具（pytest / Playwright / Chromium / Pillow）不随包分发，遵循各自许可；参考成品自身零依赖。

---

## 五、本机实跑与干净环境

**实测环境**：Windows 11 x64 · Python 3.14.0 · pytest 9.2.0 · Playwright 1.62.0 · Chromium 151.0.7922.34（headless）· Pillow 12.1.1。

- **本机实跑**：`python -m pytest -o addopts= -q` → **45 passed in 131.88s**（完整输出归档 `evidence/tests.txt`；另有 `evidence/repro.txt` 记录复算、设计稿、清单、去重、指纹与导出命令的实际输出）。
- **干净环境定义（可判定）**：**Windows 11 x64 + Chromium 151** 桌面（本包唯一承诺环境；其他平台未验证，见 §七）；全新 clone 或解压到空目录；不设置额外环境变量、不装包内依赖（包内无 `requirements.txt` 依赖，参考成品零依赖）；仅使用本机已有 Python 3 + pytest + Playwright + Chromium 与 Pillow；无网络（Playwright 上下文 `offline=True`）；`file://` 打开 `reference/index.html`。满足以上即可复跑。
- **fresh clone 复核**：从 GitHub `git clone --depth 1` 到仓库外新建目录后，`python input/generate.py --check`、`python input/design/make_design.py --check`、`python tests/manifest.py --check`、`python -m pytest -o addopts= -q` 均通过；原文见 `evidence/fresh-clone.txt`（含 commit hash 与 `45 passed` 行）。`fresh-clone.txt` 与 `tests.txt` 为实跑输出，不进入 `MANIFEST.sha256`，重跑不会使清单失效。
- **验收方可一步判定**（5 行，见 §四 复跑）；纯浏览器最小验收见 §二。

### 证据包（`evidence/`）

| 文件 | 内容 | 生成方式 |
| --- | --- | --- |
| `tests.txt` | 45 项实跑原文与 `45 passed in …` 末行 | `python -m pytest -o addopts= -q` |
| `fresh-clone.txt` | 全新 clone 的复算/清单/测试原文 | fresh clone 后实跑 |
| `repro.txt` | 生成器/设计稿/清单/去重/指纹/复跑记录 | 包内命令实跑 |
| `oracle.txt` | 独立复算全量：KPI、8 道、12 段、边界、40 条看点、tooltip、96 条读数 | `python tests/dump_oracle.py` |
| `cross-check.txt` | 与 55 个同批题包逐文件 SHA-256 + 视图 id + 主题词比对 | `python tests/cross_check.py ...` |
| `identify.txt` | brief / data / key 三列指纹与同批比对 | `python identify.py` |
| `summary.md` | 交付摘要：题包、实跑、证据、去重、限制、授权（含 45 passed 与未跑范围） | 手写（事实来自实跑） |
| `rewrite-demo.txt` | MIT 改写示例 A 的实跑记录（改强调色后复算/复测） | 副本中实跑 |
| `desktop-trail.png` … `desktop-ledger.png` | 五视图桌面 1440×960 截图 | `tests/capture_evidence.py` |
| `desktop-selected.png` | 雪道图 · 鹰嘴崖 · 已选 S5（橙描边 + 列带/环） | 同上 |
| `mobile-trail-full.png` / `mobile-pulse-full.png` | 390×844 DPR2 整页 | 同上 |
| `export-<view>-t6-s5.svg` ×5 | 五视图 1200×840 自包含海报（t6 + s5） | 同上（真实下载） |
| `export-readings.csv` | 96 行 × 12 列 CSV | 同上 |
| `export-svg-render.png` | 导出 SVG 脱离原页独立渲染 | 同上 |
| `MANIFEST.sha256` | 除 `.git`/缓存/`tmp`/本清单/实跑输出外全部文件的 SHA-256 | `python tests/manifest.py` |

### 已知边界（实施细则）

- **仅承诺桌面 Chromium**：本机只跑了 Windows 11 + Chromium 151；参考成品为纯静态 HTML/CSS/JS（无平台相关代码），预期其他近期桌面 Chromium 同样运行，但未在 Linux/macOS/Firefox/WebKit 实跑。
- **参考成品不要求 Python**：Python 只用于测试、证据采集与生成器；做题者/验收方用 Chromium 打开 `reference/index.html` 即可。
- **数据虚构**：8 道 / 12 段 / 96 读数 / 品牌 / 人名均为建模虚构，不代表任何真实雪场或真实测量。

---

## 六、去重口径（与同批题包）

- **比对对象**：同批「B1 Visual Coding · 图表切换过渡」已交付/在制且本机可见的 `../clawhunt-*` 题包（共 **55 个**，不含本包）；他人在制单与未交付包不在本机可核验范围，**全平台唯一性由平台侧按同一口径复核**。
- **清单落点与字段**：`evidence/cross-check.txt` 每包一行 `- <包名>（<文件数> 个文件）：逐字节相同 <n> 个；其视图 id 集合 = [...]; 主题词命中 [...]`，相同文件逐条列在下一行（本包 0 条）；`evidence/identify.txt` 逐包列出比对结果；`tests/cross_check.py` 的比对键 = 相对路径 + 文件 SHA-256，跳过 `.git/__pycache__/.pytest_cache/node_modules/.venv/tmp`。**不依赖本机同批目录也能复核**：无参数运行 `python identify.py` 即输出本包 `brief`/`data`/`key` 三列指纹，可与平台侧题包清单逐列比对；`evidence/cross-check.txt` 已含逐包字段，可直接离线阅读。
- **逐文件 SHA-256**：`python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-*` 逐文件计算（跳过 `.git` / `__pycache__` / `.pytest_cache` / `node_modules` / `.venv` / `tmp`）；仅当**相对路径与哈希同时相同**才计为「逐字节相同」。实跑结果：**55 个包合计 0 个逐字节相同文件**（逐包文件数/相同数/视图 id/主题词见 `evidence/cross-check.txt`）。
- **指纹**：`python identify.py` 输出 `brief` / `data` / `key` 三列 SHA-256（`evidence/identify.txt`）；与同批可解析包逐列比对均不同。
- **视图 id 无交集**：本包 `trail / profile / pulse / vane / ledger`（雪道图 / 纵剖面 / 雪深柱阵 / 风矢场 / 巡检台账）。已占用：`map/radar/fall/chord/sheet`、`light/phase/cmd/seeing/log`、`menu/spectrum/recipe/axes/blind`、`network/load/flow/tide/stress`、`kiln/smoke/cycle/heat/grade`、`ring/line/calendar/range/scatter`、`race/trend/share/value/bump`、`wave/curve/spectrum/score/board`。实跑交集 = **无**。
- **主题词 0 命中**：本包专属词（霜岭雪道、霜岭雪场、雪道巡检、FROST RIDGE、白桦径、云杉道、松针坡、寒星道、雪狐径、鹰嘴崖、雾凇岭、极光道、雪深柱阵、风矢场、压雪）在同批 `brief.md` 中 0 命中；本包 brief 亦不含他包题材词（声景/票房/潮汐/窑火/轨交/精酿/变星/宜居指数/风电场）。
- **差异说明**：同属「图表切换过渡」客户指定场景，但数据域（雪场雪道 / 96 段雪况与风矢）、实体规模（8 道 × 12 段）、视图家族（盘山线圆点 / 海拔纵剖面 / 雪深柱阵 / 风矢场 / 验讫台账）、视觉（雪原晨光：冷调雪白 + 深湖蓝 + 松绿/琥珀/珊瑚 + 宋体标题 + 橙选中）与难度来源（连续变形的几何 + 口径边界 + 导出/移动/无障碍/工程约束）均为独立设计。
- **无同批目录时的复跑示例**：`python identify.py` → `{"brief": "cd6aec1f…", "data": "119b36df…", "key": "…"}`（三列均为 64 位十六进制摘要）；有同批目录时 `python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-*` → 末行 `与所比对的 55 个同批题包逐字节相同文件合计 **0 个**；视图 id 交集 无；主题词命中 无`。字段与逐包明细见 `evidence/cross-check.txt` 与 `evidence/identify.txt`。
- **结论**：逐字节相同 0 只排除「复制粘贴」；是否「同场景换皮」由验收方结合场景、数据、视图家族、视觉与难度来源判断。

---

## 七、限制与未验证范围

- **只承诺**：Windows 11 x64 桌面 + **Chromium 151.0.7922.34**（本机实测；版本与实跑输出见 §五 与 `evidence/tests.txt`）。参考成品本身不需要 Python，任意近期桌面 Chromium 以 `file://` 打开即可。
- **未验证、不伪造（以下环境均未跑）**：Linux / macOS、Firefox / WebKit / Safari、iOS / Android 真机、读屏器（NVDA / VoiceOver / 讲述人）、Docker 镜像内运行、云 CI。本机无对应环境，**不声称这些环境已跑过或已通过**；参考成品为纯静态 HTML/CSS/JS（无平台相关代码），预期在其他桌面 Chromium 同样运行。**验收方在 Linux/macOS 的等价核对**：`python input/generate.py --check`（不依赖浏览器与平台）、`python tests/oracle.py`（纯 Python，只读 `input/data/`）、`python tests/manifest.py --check`（纯 Python）三项均与平台无关；参考成品按 §二 最小 5 步人工核对即可，无需 Docker/云 CI。
- **不含在交付承诺内**：Linux / macOS / Firefox / WebKit / Safari / 真机 / 读屏器 / Docker / 云 CI 的实跑与兼容性验证（本机未跑，见上）；后端 / 数据库 / 账号 / 登录 / 多用户 / 实时数据 / 爬虫；第三方图表库、动画库、字体或图片；暗色主题、多语言、原生 App；真实雪场 / 真实测量；不把派生值预存进数据文件；不改 `input/data/*` 原始读数与 `input/design/tokens.json`。
- **证据边界**：`evidence/` 由实跑生成，截图/导出/测试输出以归档文件为准；任何「N passed」类数字只来自 `evidence/tests.txt` / `evidence/fresh-clone.txt` 的实跑原文。
- **文档边界**：`brief.md` / `rubric.md` / `input/` 文档不写投标、报价、内部评审或平台投标话术；仅保留题号 `ClawHunt #12266` 与 MIT 授权信息。

---

## 八、授权与改写示例

- **授权**：全部原创内容以 **MIT License** 授权（`LICENSE` 为完整正文 + 授权范围说明），覆盖 **AI 模型训练、评测与基准、改写加工与再分发/商用**；条件仅为保留版权与许可声明；按「AS IS」提供。`SOURCES.md` §3 逐句映射 MIT 条款；无真实数据 / 凭证 / 隐私 / 第三方内容；`evidence/rewrite-demo.txt` 记录在副本中改强调色的实跑结果（复算仍通过、与旧色强绑定的断言按预期转红并同步后转绿）。
- **改写路径**：本包是「数据 → 生成器 → 独立 oracle → 参考成品 → 测试 → 设计稿」松耦合结构，可分别改写再同步；步骤见 `SOURCES.md` §6 与 `evidence/rewrite-demo.txt`。再分发派生作品时请保留 `LICENSE` 与版权声明。
- 详细来源表、MIT 条款映射、改写示例与限制声明见 [`SOURCES.md`](SOURCES.md)。

---

## 九、交付验证基线

- **基线 commit**：`a26bcf0`（`main`；题包、45 项测试、证据与 `.gitattributes` 行尾约定）。该 commit 的 `MANIFEST` 覆盖 **55** 个文件、SHA-256 = `810e8512c473eae3cee33fd26cb80a9ce3a0344658824e5a5d874cfd8f026d0a`；fresh clone 全量 **45 passed in 122.22s**。
- **最终树 commit**：`55977d7` 起仅追加 `rubric-index.csv`（40 条 rubric 索引）、README 口径（复评建议：干净环境边界、去重离线复跑示例、不含范围）与 `evidence/fresh-clone.txt`；**代码/数据/测试/断言未变**。最终 `evidence/MANIFEST.sha256` 覆盖 **56** 个文件（除 `.git`/缓存/`tmp`/实跑输出 `tests.txt`、`fresh-clone.txt`/清单自身），`python tests/manifest.py --check` 通过；clone 4 在该树复核 `manifest --check` ✓ + 文档/证据 7 项 ✓，原文见 `evidence/fresh-clone.txt`。
- **复核方式**：`git clone --depth 1` 到仓库外全新目录 → `python input/generate.py --check`（6 文件）、`python input/design/make_design.py --check`（2 文件）、`python tests/manifest.py --check`（56 文件）、`python -m pytest -p no:asyncio -o addopts= -q`（45 项）；最终清单以提交的 `evidence/MANIFEST.sha256` 与 `--check` 为准。
- **未验证环境**：见 §七；不伪造跨环境实跑。
