# 七日银幕 · 2026 春节档票房解剖 —— Visual Coding 出题交付包

一道「**图表切换过渡** · Visual Coding SVG 与动画 · 专家」题：给一份 8 部虚构影片 × 7 天（2026 春节档初一至初七）的票房数据，要求用**手写 SVG + 原生 JS** 做一个离线数据故事——同一批 **56 个「影片×日」标记**在**日榜 / 走势 / 份额 / 价座 / 名次**五种视图间**连续变形**（600ms，可打断、可播放、可导出），并让读者在同一页上对账：KPI、看点、影片档案、数据表、SVG/CSV 导出。

**难度来自真实复杂度**：同一标记跨视图的连续几何、打断后从当前帧重入、竞争排名（并列跳号）、最大余数法份额（合计恒 100.0%）、撤档零值、价座气泡面积/参考线、100% 堆叠、名次并列同 y、600ms 动效与减少动态、深链、自包含 SVG 导出、390 手机布局与严格 CSP——不是堆页面。

> **交付仓库**：https://github.com/laisy25/clawhunt-12278-seven-days-box-office （public；题面、虚构数据、设计稿、参考成品、测试与文档为原创，授权见 `SOURCES.md` 与 `LICENSE`）。

## 一、题目四部分

| 部分 | 位置 | 内容 | 给谁 |
| --- | --- | --- | --- |
| 1 原始需求 | `brief.md` | 三轮演进：R1 五视图 + 口径 + 读数/数据表 → R2 连续变形/打断/播放/键盘/悬停选中/减少动态/URL → R3 复制链接/SVG+CSV 导出/手机/无障碍/工程质量；§4 验收契约（数据口径、派生公式、五视图几何、DOM 契约、动效、URL、导出、响应式、不做清单） | 做题者 |
| 2 输入素材 | `input/` | `data/`：`box-office.csv`（56 行原始 5 列）、`films.json`、`meta.json`、数据字典与全部口径；`design/`：`tokens.json`、`design-notes.md`、1440×960 / 390×844 目标参考图、`make_design.py`；`generate.py` 确定性生成器 | 做题者 |
| 3 参考成品 | `reference/` | 离线可运行：`index.html` + `styles.css` + `data.js` + `engine.js`（纯函数口径与布局）+ `app.js`（过渡/交互/导出）；无构建、无外链、无第三方库、严格 CSP | 验收方 |
| 4 验收 rubric | `rubric.md` | 33 项「是 / 否」判定：视觉 V1–V7、功能 F1–F11、定量 Q1–Q10、来源 S1–S5；含反例、验收原文对照、需求→测试映射、P0 达标线、关键边界样例 | 验收方 |

支撑材料：`tests/test_story.py`（41 项：11 项题包/数据 + 30 项离线 Playwright）、`tests/oracle.py`（独立复算）、`tests/conftest.py`（离线夹具 + 虚拟时钟）、`tests/capture_evidence.py`、`tests/manifest.py`、`tests/cross_check.py`、`identify.py`、`evidence/`、`SOURCES.md`、`LICENSE`。

## 二、启动参考成品

解压后直接用近期桌面版 Chromium 打开 `reference/index.html`，**零构建、零网络请求、无需安装依赖**。若浏览器对 `file://` 有额外限制，可在包根执行：

```sh
python -m http.server 8045 --bind 127.0.0.1
```

浏览器访问 `http://127.0.0.1:8045/reference/`；关闭服务按 Ctrl+C。

**最小启动验收（不需要 Python / Playwright，只用浏览器）**：

1. `git clone https://github.com/laisy25/clawhunt-12278-seven-days-box-office.git && cd clawhunt-12278-seven-days-box-office`，或解压交付包。
2. 用 Chromium 打开 `reference/index.html`（断网亦可）；地址栏应为 `file://.../reference/index.html`。
3. 首屏（1440×960）应显示：品牌「银幕观察」、大标题「七日银幕.」、六张 KPI——总票房 **207,540.0** 万元、总人次 **45,643,724**、加权均价 **45.5** 元、单日最高 **8,420.0** 万元（初一《长夜将明》）、冠军《长夜将明》累计 46,090.0 万元、撤档《雾港》初三后撤档累计 6,280.0 万元；图表为「日榜 · 初一（2/17）」：**8 根横条**（长夜将明最长 8,420.0 万）与图例 8 枚（累计降序：长夜将明、山海之间、小满的春天、铁轨上的风、第七封信、霓虹之下、雪落无声、雾港）；右侧「本期看点 / 影片档案（档期冠军·长夜将明）/ 带走这一页」。
4. 打开开发者工具 Network 面板刷新：应只有本地 5 个文件（index.html / styles.css / data.js / engine.js / app.js），无任何外部请求、无报错。
5. 可选交互（预期与 `rubric.md` 一致）：
   - 点「走势」→ 52 个点、8 条线（雾港止于初三）；点「份额」→ 7 行 100% 堆叠、选中行段标签（初一：21.9% / 17.9% / 14.6% / 13.3% / 11.1% / 9.0% / 4.8% / 7.4%）；点「价座」→ 52 个气泡、虚线 45.5 元 / 30.4%；点「名次」→ 初五/初七《第七封信》《霓虹之下》并列第 5 同 y；
   - 点「初四」→ 日榜 7 条 + 第 8 行「《雾港》已撤档」；点「初五」→ 7 条、两个 #5；
   - 点图例《第七封信》→ 描白边、线加粗、档案切换；`Esc` 取消；悬停条形看 tooltip；
   - 点「导出当前视图 SVG」→ `silver-screen-2026-<view>-d<day>.svg`（1200×840，可独立打开）；点「导出数据 CSV」→ 56 行 × 13 列；点「复制链接」→ 写入含 hash 的 URL；
   - 把窗口缩到 390 宽（或手机打开）→ 单栏、图表紧凑（高 380）、无整页横滚、数据表卡片内横滚。

## 三、参考成品怎么用

- **五视图**（`data-view`）：
  - `race` 日榜：当日已开画影片横条（同一 0–9,000 万比例尺），行序=当日名次；并列同名次相邻；初四起第 8 行撤档占位；金额超右界时条内右对齐深色字。
  - `trend` 走势：8 条折线 + 52 个点（雾港 3 点），选中日大点 + 竖带；同一 0–9,000 万比例尺。
  - `share` 份额：7 行 100% 堆叠，段序=累计降序；最大余数法；选中行宽段（≥34px，紧凑 28px）显示段内份额。
  - `value` 价座：x=均价 36–56 元、y=上座率 14–48%、面积∝票房；虚线=加权均价 45.5 元 / 加权上座率 30.4%；四象限文字；选中日满透明、其余 0.24。
  - `bump` 名次：y=名次（1 在顶）；并列同 y；雾港 3 点 + 注记「《雾港》初三后撤档」。
- **连续变形**：56 个标记是同一批 SVG `<path>`，切换视图/日期时 `x/y/w/h/r/opacity` 连续插值（600ms，easeOutCubic）；线条 `d` 每帧由当前标记中心重算；坐标轴/网格/注记交叉淡入淡出；选中日色带与撤档占位同步移动/淡入淡出；**打断时从当前插值帧继续**；收束后无残留 rAF。
- **日期与播放**：7 个日期按钮（`←/→/Home/End` 回绕）；播放/暂停 + 0.5×/1×/2×（1400/700/2800ms/天，初七→初一循环，手动改日期重置计时）；减少动态时切换 0ms、播放 1200ms/天。
- **选中与提示**：悬停标记出 tooltip（片名/日期/票房/份额/名次/均价/上座率/累计）；点击标记选中该片并把日期定位到该日；再点同一标记或 `Esc` 取消；图例可选中/取消；选中片五视图描白边、线宽 3.2、价座各日满透明；档案卡显示累计、累计名次、最高单日、均价/上座率区间、开画天数、导演，撤档片注明。
- **键盘**：视图 tablist `←/→/Home/End`；日期 radiogroup `←/→/Home/End`；图表区可聚焦：`←/→` 切日期、`1–5` 切视图、`Space`/`P` 播放暂停；`Esc` 取消选中；焦点可见（2px 金色描边）。
- **深链**：`#view=<v>&day=<1-7>[&film=<f1..f8>]`；`replaceState` 不堆历史；`hashchange` 生效；非法值逐项回退（race/1/无影片）并写回规范 hash。
- **导出**：SVG 为 1200×840 自包含海报（只含可见标记：日榜 8/7、其余 52；线条仅走势/名次；日榜行标签/份额段标签/图例/来源行/虚构声明；无脚本/图片/外链）；CSV 为 56 行 × 13 列、UTF-8 BOM + CRLF + 全字段引号，与视图/日期无关。
- **数据表**：默认折叠；展开后 13 列 × 56 行（日期→名次→撤档置后）；撤档行显示「撤档」「—」；卡片内局部横滚。
- **响应式**：图表容器 < 700 → 紧凑布局（宽=容器宽、高 380）；视口 ≤ 720 → 单栏 + KPI 两列 + tab 5 等分 + 日期 7 等分；721–900 → 单栏 + 侧栏两列；≤ 1180 → KPI 3 列；尺寸变化瞬时重排、保持状态与 hash。

## 四、自动检查

网页本身不需要 Python。可选验收环境：Python 3.14、pytest 9.2.0、Playwright 1.62.0（含 Chromium）、Pillow（截图/设计稿尺寸校验）。首次安装需要联网或离线缓存；测试在 `offline=True` 的浏览器上下文中运行，不访问网络。以包根为工作目录：

```sh
python -m pip install pytest==9.2.0 playwright==1.62.0 pillow
python -m playwright install chromium
python -m pytest -q
```

`tests/test_story.py` 共 41 项：

- **题包与数据层（11 项，不启动浏览器）**：四部分齐全、`generate.py --check` 可复现且 `data.js` 只含原始字段、独立 oracle 的并列/份额/撤档/上座率并列/累计边界、KPI/CSV/数据表/档案期望、rubric 33 项是/否与用例映射、来源/授权/无外链/严格 CSP、设计稿与 token 一致、指纹与跨包去重、证据清单与 `MANIFEST --check`、README 验收与限制声明、日期/影片/零值行自洽。
- **参考成品层（30 项，离线 Playwright）**：`file://` 零请求启动；默认态与 KPI；日榜/走势/份额/价座/名次几何逐项对 oracle；日榜换日重排与并列/撤档；标记/图例选中与取消；tooltip；键盘（tablist/radiogroup/1–5/P/Space/Esc）；播放/暂停/速度/循环/重置；连续过渡时长与中帧（easeOutCubic）；打断与快速切换、无残留；减少动态瞬时；深链/hashchange/非法回退/不堆历史；复制链接成功与失败降级；SVG 导出（日榜 + 其余四视图 + 选中影片，独立打开渲染）；CSV 逐格；数据表逐格；5 视图 × 5 日看点文案；8 部影片档案；390×844 手机布局与触控；1440×960 首屏布局；无障碍契约与焦点可见；尺寸变化重排；选中高亮；任意两两视图切换（20 组）；日榜换日中帧。
- 参考输出见 `evidence/tests.txt`（`41 passed`）。

**41 项测试 ↔ 5 条验收对照（验收方速查）**：

| 验收原文 | 对应用例（`tests/test_story.py`） |
| --- | --- |
| 1 四部分齐全、一个目录/仓库 | `test_four_parts_present`、`test_data_reproducible_from_generator`、`test_readme_acceptance_and_commands`、`test_evidence_bundle`、`test_rubric_has_yes_no_items_in_three_families_and_test_mapping` |
| 2 干净环境可运行、逐条对应需求 | 30 项离线 Playwright 全部（启动/默认态/五视图几何/换日/选中/提示/键盘/播放/过渡与打断/减少动态/深链/复制/导出/数据表/看点/档案/手机/桌面/无障碍/尺寸/高亮/两两切换/换日中帧）；代表：`test_offline_boot_no_network`、`test_default_state_and_kpis`、`test_transition_continuity_and_timing`、`test_transition_all_pairs`、`test_export_svg_all_views_and_film` |
| 3 rubric 视觉/功能/定量各有是/否条件 | `test_rubric_has_yes_no_items_in_three_families_and_test_mapping`、`test_oracle_boundaries_ties_and_withdrawal`、`test_insights_match_oracle_all_views`、`test_export_csv_exact` |
| 4 素材来源与授权（覆盖训练并允许改写） | `test_sources_license_and_compliance`、`test_design_assets_and_tokens`、`test_offline_boot_no_network` |
| 5 属指定场景与题型、不与其他单重复 | `test_identify_and_dedup`、`test_data_reproducible_from_generator`、`test_data_integrity_and_dates` |

**离线验收说明**：成品本身零依赖，只要 Chromium 即可打开；只有跑自动检查才需要 Python 包与 Chromium。首次安装需联网，或使用离线缓存：在有网机器 `python -m pip download pytest==9.2.0 playwright==1.62.0 pillow -d wheels/`，再在干净机器 `python -m pip install --no-index --find-links wheels pytest==9.2.0 playwright==1.62.0 pillow`；Chromium 可预先放在 `PLAYWRIGHT_BROWSERS_PATH` 指向的缓存目录（`python -m playwright install chromium` 也会写入该目录）。

**验证环境与「干净环境」定义**：Windows 11 x64（无容器）、Python 3.14.0、pytest 9.2.0、Playwright 1.62.0（自带 Chromium 151.0.7922.34，headless）、`offline=True` 断网上下文、全新 clone/解压目录、无额外环境变量与本地缓存。fresh clone 复核（`git clone --depth 1` 到新目录）：`manifest --check`、`generate.py --check`、`make_design.py --check` 与 `python -m pytest -q` 均通过（41 passed）；原文与顶层目录树见 `evidence/tests.txt` 末尾。Linux / macOS、Firefox / WebKit、真机未实跑（见 `SOURCES.md` §5）。

**一步判定（验收方，复制即用）**：

```sh
git clone https://github.com/laisy25/clawhunt-12278-seven-days-box-office.git && cd clawhunt-12278-seven-days-box-office
python -m pip install pytest==9.2.0 playwright==1.62.0 pillow
python -m playwright install chromium
python input/generate.py --check && python input/design/make_design.py --check && python -m pytest -q && python tests/manifest.py --check
# 预期末四行：
# OK: input/data/* 与 reference/data.js 均与生成器一致（4 个文件）
# [ok] 设计稿与参考成品默认视图逐字节一致（2 个文件）
# 41 passed in ...s
# [ok] MANIFEST.sha256 与磁盘一致（52 个文件）
```

只做浏览器验收（不装 Python 包）：clone 后直接打开 `reference/index.html`，按 §二「最小启动验收」5 步核对读数与 Network；或运行 `python -m http.server 8045 --bind 127.0.0.1` 后访问 `http://127.0.0.1:8045/reference/`。

**跨环境说明（为什么未跑 Linux/macOS/Firefox/WebKit）**：本机为 Windows 11 + Chromium 151，无 Linux/macOS 与 Firefox/WebKit 运行环境；任务要求本机等价实跑、不要求 Docker/CI，因此如实声明未跑而不伪造记录。参考成品为纯静态 HTML/CSS/JS（无平台相关代码）；验收方在 Linux/macOS 复跑只需执行上方「一步判定」命令（Linux 需 `python3`/`pip` 对应解释器），预期同样 `41 passed`；Firefox/WebKit 未纳入自动断言（`tests/` 只驱动 Chromium），若需跨浏览器验收，请以 `reference/index.html` 手动核对 §二 最小验收步骤。

**交付与工期**：仓库已就绪，中标即可验收；正式交付后 24h 内配合验收，2 天内完成 1 轮修订。

## 五、独立复算与重建

```sh
python input/generate.py --check                    # 数据与生成器一致（不写盘）
python tests/dump_oracle.py                         # 重建 evidence/oracle.txt（rubric Q1–Q10 对照）
python input/design/make_design.py --check          # 设计稿与参考成品默认视图逐字节一致
python tests/capture_evidence.py                    # 重建截图、导出样例、渲染图、identify.txt（需 Playwright）
python tests/manifest.py                            # 重建 evidence/MANIFEST.sha256
```

- `input/generate.py` 用固定常量表生成 `input/data/*` 与 `reference/data.js`（无随机、无外部依赖）；`--check` 逐字节校验。
- `tests/oracle.py` 只读 `input/data/` 原始字段独立复算（不引用 `reference/` 代码）；`tests/dump_oracle.py` 输出与 `rubric.md` Q1–Q10 逐项对应。
- `input/design/make_design.py` 从参考成品默认状态重建两张设计稿；`--check` 逐字节比对。
- `tests/capture_evidence.py` 在离线上下文中截取桌面五视图 + 初四、手机两视图全页、五份 SVG 导出、CSV 样例与渲染海报，并写 `evidence/identify.txt`。

## 六、证据清单（`evidence/`）

| 文件 | 内容 |
| --- | --- |
| `tests.txt` | `python -m pytest -q` 原始输出（UTF-8 / LF；含 fresh clone 复核记录） |
| `oracle.txt` | 独立复算：总览、每日名次与份额、并列与撤档边界、影片档案、KPI、CSV/数据表抽查 |
| `desktop-race.png`、`desktop-trend.png`、`desktop-share.png`、`desktop-value.png`、`desktop-bump.png` | 1440×960 五视图默认态截图 |
| `desktop-race-d4.png` | 1440×960 日榜初四（7 条 + 撤档占位） |
| `mobile-race-full.png`、`mobile-value-full.png` | 390×844（DPR2）日榜/价座整页截图 |
| `export-race-d1.svg`、`export-trend-d4.svg`、`export-share-d5.svg`、`export-value-d1.svg`、`export-bump-d5.svg` | 五视图 1200×840 自包含 SVG 海报 |
| `export-race-render.png` | 导出的日榜 SVG 在浏览器中独立渲染的 1200×840 截图 |
| `export-sample.csv` | 56 行 × 13 列 CSV 样例（BOM + CRLF + 全字段引号） |
| `identify.txt` | brief / data / key 三列 SHA-256 |
| `cross-check.txt` | 与同批题包逐文件 SHA-256 比对（当前 0 个相同文件） |
| `summary.md` | 交付摘要：环境、结果、关键读数、边界、限制 |
| `MANIFEST.sha256` | 包内文件逐项 SHA-256（`python tests/manifest.py --check` 校验） |

## 七、指纹与去重

```sh
python identify.py                              # brief / data / key 三列 SHA-256
python identify.py ../另一个同结构题包          # 若 brief / data / key 相同，打印「匹配」并退出 1
# 对 deliveries/ 下全部同批题包（不含本包）逐一比对；bash 用 ../clawhunt-* 通配，或显式列出目录：
python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-*
```

`identify.py` 针对本包结构（`brief.md` + `input/data/` 三文件）；跨结构用 `tests/cross_check.py` 做文件级 SHA-256。当前结果：与交付时本机可得的 **30 个**同批题包（`../clawhunt-*`，不含本包）逐字节相同的文件为 **0**（见 `evidence/cross-check.txt`，含逐个题包的文件数与相同数）；题面、数据、参考成品、测试与文档均为独立内容。场景、数据、视图、交互机制与难度来源的差异见 `SOURCES.md` §3；文字改写、换行变化与语义近似需由验收方结合题面与机制人工判断，请只与有权查看的原件比较。

## 八、来源、授权与验证范围

- 见 `SOURCES.md` 与 `LICENSE`：全部影片、主创、评分、票房、场次、文案、设计稿、代码与测试为虚构/原创，AI 辅助制作；正式交付后以 MIT 授权，**明确覆盖 AI 模型训练、评测与改写加工**；预览与投标阶段不生效。
- 已验证：Windows 11 + Python 3.14.0 + pytest 9.2.0 + Playwright 1.62.0 + Chromium（离线上下文、1440×960 与 390×844、虚拟时钟动画断言、SVG/CSV 导出、键盘与无障碍），`41 passed`。
- 未验证（如实声明）：Linux / macOS 实跑、Firefox / WebKit、真机、Docker / 云端 CI；本机无容器环境，静态前端 + 跨平台 Python 测试脚本无平台相关代码，按 README 命令可在其他机器复跑。屏幕阅读器仅按 ARIA 规范与 DOM 断言验证，未做 NVDA/VoiceOver 实测。

## 九、已知限制

- 参考成品用系统字体栈（Noto Serif/Sans SC、宋体、微软雅黑、苹方等）；不同系统字体回退可能带来像素级差异，视觉判定以 `tokens.json`、`design-notes.md` 与结构断言为准。
- 导出 SVG 使用系统字体栈，跨系统打开时字形可能略有差异；布局、几何、数据与文案不变。
- 数据为虚构合成，仅用于出题与评测；不得当作真实票房引用。
- 题目范围为单页离线数据故事，不含后端、数据库、账号、真实采集、地图或第三方图表库（见 `brief.md` §4.13）。
