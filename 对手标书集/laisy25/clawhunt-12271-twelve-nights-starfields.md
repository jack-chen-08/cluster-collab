# 十二夜星野 · 2026 云岭天文台变星监测手记 —— Visual Coding 出题交付包

一道「**图表切换过渡** · Visual Coding SVG 与动画 · 专家」题：给一份 8 颗虚构变星 × 12 个观测夜（2026-10-16 至 11-07）的 96 次测光，要求用**手写 SVG + 原生 JS** 做一个离线数据故事——同一批 **96 个「变星×观测夜」标记**在 **光变 / 相位 / 色等 / 视宁 / 观测历** 五种视图间**连续变形**（视图 620ms、换夜 480ms，可打断、可播放、可导出），并让读者在同一页上对账：六项 KPI、本期看点、变星档案、数据表、SVG/CSV 导出。

**难度来自真实复杂度**：同一 96 枚标记跨五形态的连续几何（圆点 / 相位点 / 气泡 / 误差点 / 曝光条）、打断后从当前帧重入、相位折叠（MJD/历元/周期，含 0/1 边界）、反向星等轴、变幅与竞争排名（并列跳号）、最亮/最暗并列取较早夜、全场极值跨星并列规则、气泡面积 ∝ 曝光帧数、均值参考线与严格小于象限计数、600ms 级动效与减少动态、深链、自包含 1200×840 SVG 导出、96×14 CSV 导出、390 手机布局与严格 CSP——不是堆页面。

> **交付仓库**：https://github.com/laisy25/clawhunt-12271-twelve-nights-starfields （public；题面、虚构数据、设计稿、参考成品、测试与文档为原创，授权见 `SOURCES.md` 与 `LICENSE`）。
> ClawHunt #12271 ｜ 客户代发「数据采集试点」B1 Visual Coding 造题单 ｜ 场景：图表切换过渡 ｜ 难度：专家 ｜ 预算 $113。

## 一、题目四部分

| 部分 | 位置 | 内容 | 给谁 |
| --- | --- | --- | --- |
| 1 原始需求 | `brief.md` | 三轮演进：R1 五视图 + 口径 + 读数/档案/数据表 → R2 连续变形/打断/播放/键盘/悬停选中/减少动态/URL → R3 复制链接/SVG+CSV 导出/手机/无障碍/工程质量；§4 验收契约（数据口径、派生公式、五视图几何、文案逐字模板、DOM 契约、动效、URL、导出、响应式、不做清单） | 做题者 |
| 2 输入素材 | `input/` | `data/`：`observations.csv`（96 行原始 8 列）、`stars.json`、`meta.json`、数据字典与全部口径；`design/`：`tokens.json`、`design-notes.md`、1440×960 / 390×844 目标参考图、`make_design.py`；`generate.py` 确定性生成器 | 做题者 |
| 3 参考成品 | `reference/` | 离线可运行：`index.html` + `styles.css` + `data.js` + `engine.js`（纯函数口径与布局）+ `app.js`（过渡/交互/导出）；无构建、无外链、无第三方库、严格 CSP | 验收方 |
| 4 验收 rubric | `rubric.md` | 34 项「是 / 否」判定：视觉 V1–V8、功能 F1–F12、定量 Q1–Q9、来源 S1–S5；含反例、P0 达标线、边界样例、验收原文对照、需求→测试映射 | 验收方 |

支撑材料：`tests/`（独立复算 `oracle.py`、43 项验收 `test_story.py`、`conftest.py` 离线夹具 + 虚拟时钟、`capture_evidence.py`、`manifest.py`、`cross_check.py`、`dump_oracle.py`）、`identify.py`、`evidence/`、`SOURCES.md`、`LICENSE`。

## 二、启动参考成品

解压后直接用近期桌面版 Chromium 打开 `reference/index.html`，**零构建、零网络请求、无需安装依赖**。若浏览器对 `file://` 有额外限制，可在包根执行：

```sh
python -m http.server 8046 --bind 127.0.0.1
```

浏览器访问 `http://127.0.0.1:8046/reference/`；关闭服务按 Ctrl+C。

**最小启动验收（不需要 Python / Playwright，只用浏览器）**：

1. `git clone https://github.com/laisy25/clawhunt-12271-twelve-nights-starfields.git && cd clawhunt-12271-twelve-nights-starfields`，或解压交付包。
2. 用 Chromium 打开 `reference/index.html`（断网亦可）；地址栏应为 `file://.../reference/index.html`。
3. 首屏（1440×960）应显示：品牌「云岭天文台 YUNLING OBSERVATORY」、大标题「十二夜星野。」、六项 KPI——测光总数 **96 次**、累计曝光 **1,921 帧**、平均视宁 **1.98″**、最亮一测 **8.4 等**（《栖梧》第 2 夜，并列 2 夜）、最暗一测 **14.0 等**（《望舒》第 1 夜）、最大变幅 **1.8 等**（《照夜》）；图表为「光变 · 第 1 夜（10/16）」：96 枚标记（8 星 × 12 夜）与 8 条线，当前夜（第 1 夜）圆点放大；右侧「本期看点 / 变星档案（变幅之首·照夜）/ 带走这一页」；下方 12 夜按钮与 8 枚图例（变幅降序：照夜 1.8、寒铎 1.5、望舒 1.3、流萤 1.0、沉璧 1.0、霜刃 0.9、归雁 0.7、栖梧 0.5）。
4. 打开开发者工具 Network 面板刷新：应只有本地 5 个文件（index.html / styles.css / data.js / engine.js / app.js），无任何外部请求、无报错。
5. 可选交互（预期与 `rubric.md` 一致）：
   - 点「相位」→ 8 条相位升序折线（寒铎第 1/12 夜约 0.00、照夜第 1 夜约 0.99）；点「色等」→ 气泡面积 ∝ 曝光帧数、均值十字线 B−V 0.60 / 星等 10.99 等、四象限；点「视宁」→ 视宁 1.98″ / 误差 0.06 等参考线、四象限；点「观测历」→ 12 夜 × 8 星曝光条矩阵、顶部月相 7%…38%、行序=变幅降序；
   - 点「第 8 夜」→ 光变选中点移到第 8 夜、色带/看点/标题同步；看点在光变第 2 夜写「较上一夜变亮 0.49 等」、第 7 夜写「持平」；
   - 点图例《寒铎》→ 12 枚标记描白边 1.8、线宽 3.2、档案切到寒铎（最亮 10.4 等 · 第 4 夜（并列 3 夜）；最暗 11.9 等 · 第 1 夜（并列 2 夜））；`Esc` 取消；
   - 点「导出当前视图 SVG」→ `yunling-2026-<view>-n<night>.svg`（1200×840，可独立打开）；点「导出数据 CSV」→ 96 行 × 14 列；点「复制链接」→ 写入含 hash 的 URL；
   - 把窗口缩到 390 宽（或手机打开）→ 单栏、KPI 两列、图表紧凑（高 380）、12 夜 6×2、无整页横滚、数据表卡片内横滚。

## 三、参考成品怎么用

- **五视图**（`data-view`）：
  - `light` 光变：12 夜折线 + 圆点；x=观测夜、y=视星等（反向：越小越亮）；8 条线；当前夜圆点放大（7 / 4.6；紧凑 5.5 / 3.6）；色带高亮当前夜。
  - `phase` 相位：x=相位（按 `phase=((mjd−epoch) mod period)/period` 折叠）、y=视星等（反向）；每条折线按相位升序连接 12 次测光（并列按夜序），不跨 0/1 接缝；当前夜圆点放大。
  - `cmd` 色等：x=B−V（0.15–1.10）、y=视星等（8.0–14.5，反向）；气泡半径 `2.0×√帧数`（紧凑 `1.5×√帧数`）；当前夜满透明、其余 0.22；虚线=全场均值 B−V 0.60 / 星等 10.99 等；四象限文字。
  - `seeing` 视宁：x=视宁度（0.95–3.25″）、y=测光误差（0–0.13 等，越上越大）；当前夜 1.0、其余 0.26；虚线=均值视宁 1.98″ / 误差 0.06 等；四象限文字。
  - `log` 观测历：12 夜 × 8 星矩阵；每格圆角「曝光条」，宽 `12+46×t`（紧凑 `5+15×t`，`t=clamp((帧数−8)/20,0,1)`）、高 16（紧凑 10）；行序=变幅降序；顶部月相；当前夜满透明、其余 0.62。
- **连续变形**：96 枚标记是同一批 SVG `<path>`，切换视图/夜时 `x/y/w/h/r/opacity` 连续插值（视图 620ms、换夜 480ms，easeOutCubic）；静态层（轴/网格/参考线/四象限/行标签/月相）交叉淡入淡出；线条 `d` 每帧由当前标记中心按目标视图顺序重算；**打断时从当前插值帧继续**；收束后无残留 rAF。
- **播放与键盘**：播放/暂停 + 0.5×/1×/2×（3000/1500/750ms/夜，第 12 夜→第 1 夜循环，手动换夜/切视图重置计时）；减少动态时切换 0ms、播放 1200ms/夜。tablist `←/→/Home/End`；夜次 radiogroup `←/→/Home/End` 回绕；图表区可聚焦：`←/→` 换夜、`1–5` 切视图、`Space`/`P` 播放暂停、`Esc` 取消选中；焦点可见 2px 星金描边。
- **选中与提示**：悬停标记出 tooltip（星名、夜/日期/星期、视星等、误差、B−V、大气质量、视宁度、帧数、相位、变幅、平均星等）；点标记选中该星并把夜定位到该夜；再点同一标记或 `Esc` 取消；图例可选中/取消；选中星白边 1.8、线宽 3.2；档案卡显示变幅序、变幅、平均星等、最亮/最暗（并列说明）、周期、均值、曝光与备注。
- **深链**：`#view=<light|phase|cmd|seeing|log>&night=<1-12>[&star=<s1..s8>]`；`replaceState` 不堆历史；`hashchange` 生效；非法值逐项回退并写回规范 hash；`#main` 锚点不重置状态。
- **导出**：SVG 为 1200×840 自包含海报（品牌/标题/视图/夜/副标题/提示/静态层/色带/线条/96 标记/图例/来源与虚构声明；无脚本/图片/外链/`foreignObject`/样式块）；CSV 为 96 行 × 14 列、UTF-8 BOM + CRLF + 全字段引号，与视图/夜/选中无关。
- **数据表**：默认折叠；展开后 14 列 × 96 行（观测夜升序 → 星表编号升序）；`caption` + `scope="col"`；手机端卡片内局部横滚。
- **响应式**：图表容器 < 700 → 紧凑布局（宽=容器宽、高 380）；视口 ≤ 720 → 单栏 + KPI 两列 + tab 5 等分 + 夜次 6×2；721–900 → 单栏 + 侧栏两列；≤ 1180 → KPI 3 列；尺寸变化瞬时重排、保持状态与 hash。

## 四、自动检查

网页本身不需要 Python。可选验收环境：Python 3.14、pytest 9.2.0、Playwright 1.62.0（含 Chromium）、Pillow（截图/尺寸/像素校验）。首次安装需要联网或离线缓存；测试在 `offline=True` 的浏览器上下文中运行，不访问网络。以包根为工作目录：

```sh
python -m pip install pytest==9.2.0 playwright==1.62.0 pillow
python -m playwright install chromium
python -m pytest -q
```

`tests/test_story.py` 共 **43 项**：

- **题包与数据层（12 项，不启动浏览器）**：四部分齐全；`generate.py --check` 可复现且 `data.js` 只含原始字段；数据完整性与日期/星期/月相/粒度；独立 oracle 的相位/变幅/并列/竞争排名/极值边界；KPI/均值/象限/CSV 格式；60 条看点与 8 份档案；rubric 34 项是/否与映射；来源/授权/无外链/严格 CSP；设计稿与 token 一致；指纹与跨包去重；证据清单与 `MANIFEST --check`；README 验收与限制声明。
- **参考成品层（31 项，离线 Playwright）**：`file://` 零请求启动；默认态与六项 KPI；光变/相位/色等/视宁/观测历几何逐项对 oracle；换夜半径/色带/标题/看点；60 条看点逐字；点标记/图例选中与档案（8 星）；tooltip；键盘（tablist/radiogroup/图表区/Esc）；播放/暂停/速度/循环/重置；620ms 过渡中帧与收束；打断与快速多切；20 组两两切换；换夜 480ms 中帧；减少动态；深链/历史/非法回退；复制链接成功与失败降级；SVG 导出（五视图 + 选中 + 独立打开渲染）；CSV 逐格/字节；数据表逐格；390 手机布局与触控；1440 首屏布局；无障碍与焦点可见/跳过链接；尺寸变化重排；五视图选中高亮。
- 参考输出见 `evidence/tests.txt`（`43 passed`）。

**43 项测试 ↔ 5 条验收对照（验收方速查）**：

| # | 验收原文 | 对应用例（`tests/test_story.py`） |
| --- | --- | --- |
| 1 | 四部分齐全、一个目录/仓库 | `test_four_parts_present`、`test_data_reproducible_from_generator`、`test_readme_acceptance_and_commands`、`test_evidence_bundle`、`test_rubric_has_yes_no_items_in_three_families_and_test_mapping` |
| 2 | 干净环境可运行、逐条对应需求 | 31 项离线 Playwright 全部（启动/默认态/五视图几何/换夜/选中/tooltip/键盘/播放/过渡与打断/减少动态/深链/复制/导出/数据表/看点/档案/手机/桌面/无障碍/重排/两两切换/中帧/高亮）；代表：`test_offline_boot_no_network`、`test_default_state_and_kpis`、`test_transition_view_continuity_and_timing`、`test_transition_all_pairs`、`test_export_svg_all_views_and_selection`、`test_mobile_layout_and_touch` |
| 3 | rubric 视觉/功能/定量各有是/否条件 | `test_rubric_has_yes_no_items_in_three_families_and_test_mapping`、`test_oracle_boundaries_ties_and_extremes`、`test_oracle_formats_and_kpis`、`test_oracle_all_insights_and_profiles`、`test_insights_match_oracle_all_views`、`test_export_csv_exact` |
| 4 | 素材来源与授权（覆盖训练并允许改写） | `test_sources_license_and_compliance`、`test_design_assets_and_tokens`、`test_offline_boot_no_network`、`test_data_integrity_and_dates` |
| 5 | 属指定场景与题型、不与其他单重复 | `test_identify_and_dedup`、`test_data_reproducible_from_generator`、`test_design_assets_and_tokens` |

**离线验收说明**：成品本身零依赖，只要 Chromium 即可打开；只有跑自动检查才需要 Python 包与 Chromium。首次安装需联网，或使用离线缓存：在有网机器 `python -m pip download pytest==9.2.0 playwright==1.62.0 pillow -d wheels/`，再在干净机器 `python -m pip install --no-index --find-links wheels pytest==9.2.0 playwright==1.62.0 pillow`；Chromium 可预先放在 `PLAYWRIGHT_BROWSERS_PATH` 指向的缓存目录（`python -m playwright install chromium` 也会写入该目录）。

**验证环境与「干净环境」定义**：Windows 11 x64（无容器）、Python 3.14.0、pytest 9.2.0、Playwright 1.62.0（自带 Chromium 151.0.7922.34，headless）、`offline=True` 断网上下文、全新 clone/解压目录、无额外环境变量与本地缓存。fresh clone 复核（`git clone --depth 1` 到新目录）：`generate.py --check`、`make_design.py --check`、`manifest.py --check` 与 `python -m pytest -q` 均通过（43 passed）；原文见 `evidence/fresh-clone.txt`。Linux / macOS、Firefox / WebKit、真机未实跑（见 `SOURCES.md` §5）。

**一步判定（验收方，复制即用）**：

```sh
git clone https://github.com/laisy25/clawhunt-12271-twelve-nights-starfields.git && cd clawhunt-12271-twelve-nights-starfields
python -m pip install pytest==9.2.0 playwright==1.62.0 pillow
python -m playwright install chromium
python input/generate.py --check && python input/design/make_design.py --check && python -m pytest -q && python tests/manifest.py --check
# 预期末四行：
# OK: input/data/* 与 reference/data.js 均与生成器一致（4 个文件）
# [ok] 设计稿与参考成品默认视图逐字节一致（2 个文件）
# 43 passed in ...s
# [ok] MANIFEST.sha256 与磁盘一致（N 个文件）
```

只做浏览器验收（不装 Python 包）：clone 后直接打开 `reference/index.html`，按 §二「最小启动验收」5 步核对读数与 Network；或运行 `python -m http.server 8046 --bind 127.0.0.1` 后访问 `http://127.0.0.1:8046/reference/`。

**跨环境说明（为什么未跑 Linux/macOS/Firefox/WebKit）**：本机为 Windows 11 + Chromium 151，无 Linux/macOS 与 Firefox/WebKit 运行环境；任务要求本机等价实跑、不要求 Docker/CI，因此如实声明未跑而不伪造记录。**验收范围**：自动验收 = 桌面 Chromium（1440×960 与 390×844 视口）；Linux/macOS 与 Firefox/WebKit 不在自动验收范围，也不承诺跨浏览器兼容。参考成品为纯静态 HTML/CSS/JS（无平台相关代码）；验收方在 Linux/macOS 复跑只需执行上方「一步判定」命令（Linux 需 `python3`/`pip` 对应解释器），预期同样 `43 passed`；最简复核可只跑 `python -m pytest -q -k offline_boot`（验证 `file://` 启动、5 个本地文件零外链、无报错）。Firefox/WebKit 未纳入自动断言（`tests/` 只驱动 Chromium），若需跨浏览器验收，请以 `reference/index.html` 手动核对 §二 最小验收步骤。

**交付与工期**：仓库已就绪，中标即可验收；正式交付后 24h 内配合验收，2 天内完成 1 轮修订。

## 五、独立复算与重建

```sh
python input/generate.py --check                    # 数据与生成器逐字节一致（不写盘）
python tests/dump_oracle.py                         # 重建 evidence/oracle.txt（独立复算；对应 rubric Q1–Q9）
python input/design/make_design.py --check          # 设计稿与参考成品默认视图逐字节一致
python tests/capture_evidence.py                    # 重建截图、导出样例、渲染图、identify.txt（需 Playwright）
python tests/manifest.py                            # 重建 evidence/MANIFEST.sha256
```

- `input/generate.py` 用固定常量表 + 确定性公式生成 `input/data/*` 与 `reference/data.js`（无随机、无外部依赖）；`--check` 逐字节校验。
- `tests/oracle.py` 只读 `input/data/` 原始字段独立复算（不引用 `reference/` 代码）；`tests/dump_oracle.py` 输出与 `rubric.md` Q1–Q9 逐项对应。
- `input/design/make_design.py` 从参考成品默认状态重建两张设计稿；`--check` 逐字节比对。
- `tests/capture_evidence.py` 在离线上下文中截取桌面五视图 + 第 8 夜观测历、手机两视图全页、五份 SVG 导出、CSV 样例与渲染海报，并写 `evidence/identify.txt`。

## 六、证据清单（`evidence/`）

| 文件 | 内容 |
| --- | --- |
| `tests.txt` | `python -m pytest -q` 原始输出（UTF-8 / LF；`43 passed`） |
| `oracle.txt` | 独立复算：全场汇总/KPI、变幅序、8 份档案、逐夜聚合与象限、96 个相位、60 条看点、CSV 抽查、边界与并列汇总 |
| `desktop-light.png`、`desktop-phase.png`、`desktop-cmd.png`、`desktop-seeing.png`、`desktop-log.png` | 1440×960 五视图默认态截图 |
| `desktop-log-n8.png` | 1440×960 观测历第 8 夜（满月 98%） |
| `mobile-light-full.png`、`mobile-log-full.png` | 390×844（DPR2）光变 / 观测历整页截图 |
| `export-light-n1.svg`、`export-phase-n3.svg`、`export-cmd-n8.svg`、`export-seeing-n9.svg`、`export-log-n8.svg` | 五视图 1200×840 自包含 SVG 海报（含选中态样例） |
| `export-log-render.png` | 导出的观测历 SVG 在浏览器中独立渲染的 1200×840 截图 |
| `export-sample.csv` | 96 行 × 14 列 CSV 样例（BOM + CRLF + 全字段引号） |
| `identify.txt` | brief / data / key 三列 SHA-256 |
| `cross-check.txt` | 与同批题包逐文件 SHA-256 比对（当前 0 个相同文件） |
| `fresh-clone.txt` | `git clone --depth 1` 后的复核记录（generate/make_design/manifest/pytest） |
| `summary.md` | 交付摘要：环境、结果、关键读数、边界、限制 |
| `MANIFEST.sha256` | 包内文件逐项 SHA-256（`python tests/manifest.py --check` 校验） |

## 七、指纹与去重

```sh
python identify.py                              # brief / data / key 三列 SHA-256
python identify.py ../另一个同结构题包          # 若 brief / data / key 相同，打印「匹配」并退出 1
# 对 deliveries/ 下全部同批题包（不含本包）逐一比对：
python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-*
```

`identify.py` 针对本包结构（`brief.md` + `input/data/` 三文件）；跨结构用 `tests/cross_check.py` 做文件级 SHA-256。当前结果：与交付时本机可得的全部 **51 个**同批题包（`../clawhunt-*`，不含本包；2026-12-22 快照）逐字节相同的文件为 **0**（见 `evidence/cross-check.txt`，逐包列出文件数与相同数）；题面、数据、参考成品、测试与文档均为独立内容。场景、数据、视图、交互机制与难度来源的差异见 `SOURCES.md` §3；文字改写、换行变化与语义近似需由验收方结合题面与机制人工判断，请只与有权查看的原件比较。

## 八、来源、授权与验证范围

- 见 `SOURCES.md` 与 `LICENSE`：全部恒星、星座、周期、光变曲线、观测值、月相、文案、设计稿、代码与测试为虚构/原创，AI 辅助制作；正式交付后以 MIT 授权，**明确覆盖 AI 模型训练、评测、改写加工与再分发**；预览与投标阶段不生效。
- 已验证：Windows 11 + Python 3.14.0 + pytest 9.2.0 + Playwright 1.62.0 + Chromium（离线上下文、1440×960 与 390×844、虚拟时钟动画断言、SVG/CSV 导出、键盘与无障碍），`43 passed`。
- 未验证（如实声明）：Linux / macOS 实跑、Firefox / WebKit、真机、Docker / 云端 CI；本机无容器环境，静态前端 + 跨平台 Python 测试脚本无平台相关代码，按 README 命令可在其他机器复跑。屏幕阅读器仅按 ARIA 规范与 DOM 断言验证，未做 NVDA/VoiceOver 实测。

## 九、已知限制

- 参考成品用系统字体栈（Noto Serif/Sans SC、宋体、微软雅黑、苹方、Cascadia Mono/Consolas 等）；不同系统字体回退可能带来像素级差异，视觉判定以 `tokens.json`、`design-notes.md` 与结构断言为准。
- 导出 SVG 使用系统字体栈，跨系统打开时字形可能略有差异；布局、几何、数据与文案不变。
- 数据为虚构合成，仅用于出题与评测；不得当作真实天文数据引用。
- 题目范围为单页离线数据故事，不含后端、数据库、账号、真实采集、地图/3D 或第三方图表库（见 `brief.md` §4.12）。
