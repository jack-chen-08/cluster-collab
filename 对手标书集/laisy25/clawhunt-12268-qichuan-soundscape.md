# 听城 · 栖川夏至二十四小时声景志 —— Visual Coding 出题交付包

一道「**图表切换过渡** · Visual Coding SVG 与动画 · 专家」题：给 8 个虚构采样点 × 12 个两小时时段（2026 夏至 00:00–24:00）共 **96 段声景**的读数，要求用**手写 SVG + 原生 JS** 做一个离线单页数据故事——同一批 **96 个「声景片段」标记**在**声纹墙 / 声压曲线 / 声谱图 / 事件谱 / 声景榜**五种视图间**连续变形**（600ms，可打断、可播放、可导出），并让读者在同一页上对账：KPI、看点、站点档案、数据表、SVG/CSV 导出。

**难度来自真实复杂度**：同一标记跨五种图形语言的连续几何、打断后从当前帧重入、竞争排名（并列跳号）、限值严格大于（55.0 / 65.0 不超标）、频段边界（250 归中频、2000 归高频）、均值 half-up（50.75→50.8、49.85→49.9）、对数频率轴与站点微移、600ms 动效与减少动态、深链、自包含 SVG 导出、96 行 × 14 列 CSV、390 手机布局与严格 CSP——不是堆页面。

> **交付仓库**：https://github.com/laisy25/clawhunt-12268-qichuan-soundscape （public；题面、虚构数据、设计稿、参考成品、测试与文档为原创，授权见 `SOURCES.md` 与 `LICENSE`）。

## 一、题目四部分

| 部分 | 位置 | 内容 | 给谁 |
| --- | --- | --- | --- |
| 1 原始需求 | `brief.md` | 三轮演进：R1 五视图 + 口径 + 读数/数据表 → R2 连续变形/打断/播放/键盘/悬停选中/减少动态/深链 → R3 复制链接/SVG+CSV 导出/手机/无障碍/工程质量；§4 验收契约（数据口径、派生公式、五视图几何、DOM 契约、动效、URL、导出、响应式、不做清单） | 做题者 |
| 2 输入素材 | `input/` | `data/`：`soundscape.csv`（96 行 × 7 列原始字段）、`sites.json`、`events.json`、`slots.json`、`meta.json`、数据字典与边界样例；`design/`：`tokens.json`、`design-notes.md`、1440×960 / 390×844 目标参考图、`make_design.py`；`generate.py` 确定性生成器 | 做题者 |
| 3 参考成品 | `reference/` | 离线可运行：`index.html` + `styles.css` + `data.js` + `engine.js`（纯函数口径与布局）+ `app.js`（过渡/交互/导出）；无构建、无外链、无第三方库、严格 CSP | 验收方 |
| 4 验收 rubric | `rubric.md` | 36 项「是 / 否」判定：视觉 V1–V8、功能 F1–F12、定量 Q1–Q10、来源 S1–S6；含反例、验收原文对照、需求→测试映射、P0 达标线、关键边界样例 | 验收方 |

支撑材料：`tests/test_story.py`（44 项：12 项题包/数据 + 32 项离线 Playwright）、`tests/oracle.py`（独立复算）、`tests/conftest.py`（离线夹具 + 虚拟时钟）、`tests/capture_evidence.py`、`tests/dump_oracle.py`、`tests/manifest.py`、`tests/cross_check.py`、`tests/dedup.py`（第三方复核入口）、`identify.py`、`evidence/`、`SOURCES.md`、`LICENSE`。

## 二、启动参考成品

解压后直接用近期桌面版 Chromium 打开 `reference/index.html`，**零构建、零网络请求、无需安装依赖**。若浏览器对 `file://` 有额外限制，可在包根执行：

```sh
python -m http.server 8046 --bind 127.0.0.1
```

浏览器访问 `http://127.0.0.1:8046/reference/`；关闭服务按 Ctrl+C。

**最小启动验收（不需要 Python / Playwright，只用浏览器）**：

1. `git clone https://github.com/laisy25/clawhunt-12268-qichuan-soundscape.git && cd clawhunt-12268-qichuan-soundscape`，或解压交付包。
2. 用 Chromium 打开 `reference/index.html`（断网亦可）；地址栏应为 `file://.../reference/index.html`。
3. 首屏（1440×960）应显示：品牌「栖川声景实验室」、大标题「听城.」、六张 KPI——全天均值 **56.9** dB(A)（夜 49.3 / 昼 60.7）、最响片段 **76.8**（环线立交 · 18–20 · 车流）、超标片段 **27** 段（夜 8 / 昼 19）、峰值最高 **91.9**（环线立交 · 14–16 · 施工，Δ19.5）、主导事件 **车流 18 段**、最静片段 **34.2**（山脚竹径 · 04–06 · 虫鸣）；图表为「声纹墙 · 18–20」：8 条站点轨道（山脚竹径 43.2 … 环线立交 68.2）× 12 个时段，96 根声纹柱 + 96 个横帽；右侧「此刻看点 / 站点档案（最闹站点·环线立交）/ 带走这一页」。
4. 打开开发者工具 Network 面板刷新：应只有本地 5 个文件（index.html / styles.css / data.js / engine.js / app.js），无任何外部请求、无报错。
5. 可选交互（预期与 `rubric.md` 一致）：
   - 点「声压曲线」→ 8 条站点折线 + 96 点 + 55/65 阶跃限值（夜间 55 / 昼间 65）；点「声谱图」→ 96 个气泡按对数频率 63–6300 Hz 落在低频/中频/高频三段；点「事件谱」→ 8 行事件（车流 18 … 风叶 7）× 12 时段；点「声景榜」→ 3 列 × 32 行，72.6 两段并列 `#4`、58.4 三段并列 `#44`、末位 34.2 为 `#96`；
   - 点「04–06」→ 色带左移；声纹墙最静柱 34.2；点「16–18」→ 时段均值 63.5、4 段超标；点「22–24」→ 夜间限值 55，石桥码头 55.8 超标；
   - 点图例「老城早市」→ 12 段满透明 + 白描边，其余 0.22；`Esc` 取消；点图中「环线立交 18–20」→ 选站点并把时段定位到 18–20；
   - 悬停「环线立交 18–20」→ tooltip：76.8 / 84.2 / Δ7.4 / 车流 × 64 / 80 Hz · 低频 / 65.0 dB(A) · 超标 / #1；
   - 点「导出当前视图 SVG」→ `qichuan-soundscape-2026-<view>-h<slot>.svg`（1200×840，可独立打开）；点「导出数据 CSV」→ 96 行 × 14 列；点「复制链接」→ 写入含 hash 的 URL；
   - 把窗口缩到 390 宽（或手机打开）→ 单栏、图表紧凑（338×380）、榜单 4 列 × 24 行、无整页横滚、数据表卡片内横滚。

## 三、参考成品怎么用

- **五视图**（`data-view`）：
  - `wave` 声纹墙：8 条站点轨道 × 12 时段；柱高 = LAeq（30–80 dB 线性），上下横帽 = Lmax（>80 dB 封顶），颜色 = 主导事件；选中时段色带；左侧站点名 + 全天均值；顶部时段段标签（夜/晨/昼/暮/夜）。
  - `curve` 声压曲线：8 条站点折线（12 点）+ 96 个点；y = 30–80 dB；琥珀阶跃虚线：00–06 为 55、06–22 为 65、22–24 为 55；选中站点线宽 3.0 / 其余 0.16。
  - `spectrum` 声谱图：x = 时段 + 站点微移，y = log(63–6300 Hz)；气泡半径随 LAeq；高频/中频/低频三段底色与带底标签；8 个频率刻度。
  - `score` 事件谱：8 行 = 主导事件（段数降序：车流、人声、虫鸣、水声、鸟鸣、施工、音乐、风叶）；圆角方块半边长随 √count；行名 + 段数；列分隔线。
  - `board` 声景榜：96 段按 LAeq 降序；桌面 3 列 × 32 行（手机 4 列 × 24 行）；`#名次` + 横条（条长 ∝ LAeq）+ 条内站点简称 + 条右 dB；并列同名次、后续跳号。
- **连续变形**：96 个标记是同一批 SVG `<path>`，切换视图/时段时 `x/y/w/h/r/opacity` 连续插值（600ms，easeOutCubic）；站点折线每帧由当前标记中心重算；峰值帽/榜单标签/色带/静态层交叉淡入淡出；**打断时从当前插值帧继续**；收束后无残留 rAF。
- **时段与播放**：12 个时段按钮（`←/→/Home/End` 回绕）；播放/暂停 + 0.5×/1×/2×（2800/1400/700ms/时段，22–24→00–02 循环，手动改时段重置计时）；减少动态时切换 0ms、播放 1200ms。
- **选中与提示**：悬停标记出 tooltip（站点/时段/LAeq/Lmax/峰均差/主导事件×次数/主导频率·频段/限值·超标/全天名次·本时段第 N 响）；点击标记选中该站并把时段定位到该段；再点同一标记或 `Esc` 取消；图例可选中/取消；选站点时该站 12 段满透明 + 白描边、其余 0.22；未选站点时选中时段满透明、其余 0.62（榜单全部 1）；档案卡显示全天均值、夜/昼均值、最高/最低、超标（夜/昼）、主导事件与当前时段读数。
- **键盘**：视图 tablist `←/→/Home/End`；时段 radiogroup `←/→/Home/End`；图表区可聚焦：`←/→` 切时段、`1–5` 切视图、`Space`/`P` 播放暂停；`Esc` 取消站点；焦点可见（2px 薄荷描边）。
- **深链**：`#view=<v>&slot=<1-12>[&site=<s1..s8>]`；`replaceState` 不堆历史；`hashchange` 生效；非法值逐项回退（wave/10/无站点）并写回规范 hash。
- **导出**：SVG 为 1200×840 自包含海报（品牌、标题、副题、当前视图静态层、色带、站点线/峰值帽/榜单标签按视图、图例、来源行、虚构声明；无脚本/图片/外链）；CSV 为 96 行 × 14 列、UTF-8 BOM + CRLF + 全字段引号，与视图/时段无关。
- **数据表**：默认折叠；展开后 12 列 × 96 行（时段→站点），逐格与 oracle 一致；27 个超标行标记；卡片内局部横滚。
- **响应式**：图表容器 < 700 → 紧凑布局（宽 = 容器宽、高 380）；视口 ≤ 720 → 单栏 + KPI 两列 + tab 5 等分 + 时段 6 列 × 2 行；≤ 900 → 单栏 + 侧栏两列；≤ 1180 → KPI 3 列；尺寸变化保持状态与 hash、瞬时重排。

## 四、自动检查

网页本身不需要 Python。可选验收环境：Python 3.14、pytest 9.2.0、Playwright 1.62.0（含 Chromium）、Pillow（截图/设计稿尺寸校验）。首次安装需要联网或离线缓存；测试在 `offline=True` 的浏览器上下文中运行，不访问网络。以包根为工作目录：

```sh
python -m pip install pytest==9.2.0 playwright==1.62.0 pillow
python -m playwright install chromium
python -m pytest -q
```

`tests/test_story.py` 共 **44 项**：

- **题包与数据层（12 项，不启动浏览器）**：四部分齐全、`generate.py --check` 可复现且 `data.js` 只含原始字段、独立 oracle 的并列/限值/频段/峰均差/均值 half-up 边界、KPI/CSV/表格期望、rubric 36 项是/否与用例映射、来源/授权/无外链/严格 CSP、设计稿与 token 一致、指纹与跨包去重、证据清单与 `MANIFEST --check`、README 验收与限制声明、数据自洽、brief 契约。
- **参考成品层（32 项，离线 Playwright）**：`file://` 零请求启动；默认态与 KPI；声纹墙/声压曲线/声谱图/事件谱/声景榜几何逐项对 oracle；换时段与色带；站点选中与五视图高亮；tooltip；键盘（tablist/radiogroup/1–5/Space/P/Esc）；播放/暂停/速度/循环/重置；连续过渡时长与中帧（easeOutCubic）；打断与快速切换、无残留；减少动态瞬时；深链/hashchange/非法回退/不堆历史；复制链接成功与失败降级；SVG 导出（声纹墙 + 其余四视图 + 选中站点，独立打开渲染）；CSV 逐格；数据表逐格；5 视图 × 6 时段 × 站点态看点；8 站点档案；390×844 手机布局与触控；1440×960 首屏布局；无障碍契约与焦点可见；尺寸变化重排；选中高亮；任意两两视图切换（20 组）；换时段中帧；图层可见性；DOM 身份与标记清单；图例/控件顺序。
- 参考输出见 `evidence/tests.txt`（`44 passed`）。

**44 项测试 ↔ 5 条验收对照（验收方速查）**：

| 验收原文 | 对应用例（`tests/test_story.py`） |
| --- | --- |
| 1 四部分齐全、一个目录/仓库 | `test_four_parts_present`、`test_data_reproducible_from_generator`、`test_brief_contract_and_requirements`、`test_readme_acceptance_and_commands`、`test_evidence_bundle`、`test_rubric_has_yes_no_items_in_three_families_and_test_mapping` |
| 2 干净环境可运行、逐条对应需求 | 32 项离线 Playwright 全部（启动/默认态/五视图几何/换时段/选中/提示/键盘/播放/过渡与打断/减少动态/深链/复制/导出/数据表/看点/档案/手机/桌面/无障碍/尺寸/高亮/两两切换/换时段中帧/图层/DOM/图例）；代表：`test_offline_boot_no_network`、`test_default_state_and_kpis`、`test_transition_continuity_and_timing`、`test_transition_all_pairs`、`test_export_svg_all_views` |
| 3 rubric 视觉/功能/定量各有是/否条件 | `test_rubric_has_yes_no_items_in_three_families_and_test_mapping`、`test_oracle_boundaries_ties_and_limits`、`test_insights_match_oracle_all_views`、`test_export_csv_exact`、`test_site_detail_all_sites` |
| 4 素材来源与授权（覆盖训练并允许改写） | `test_sources_license_and_compliance`、`test_design_assets_and_tokens`、`test_offline_boot_no_network` |
| 5 属指定场景与题型、不与其他单重复 | `test_identify_and_dedup`、`test_data_reproducible_from_generator`、`test_data_integrity_and_schema` |

**需求逐条 → 断言 / 截图（验收 2 速查）**：

| 需求条目（brief） | 自动断言 | 证据（可肉眼核对） |
| --- | --- | --- |
| R1 五视图 + 口径 + 读数（KPI/看点/档案/数据表） | `test_data_integrity_and_schema`、`test_oracle_boundaries_ties_and_limits`、`test_oracle_formats_and_kpis`、`test_default_state_and_kpis`、`test_insights_match_oracle_all_views`、`test_site_detail_all_sites`、`test_data_table_matches_oracle` | `evidence/oracle.txt`、`desktop-wave.png`、`desktop-board-s5.png`、`export-sample.csv` |
| R2 连续变形 + 交互 + 播放 + 键盘 + 深链 | `test_transition_continuity_and_timing`、`test_transition_interruption_and_rapid_switch`、`test_transition_all_pairs`、`test_slot_transition_midframe`、`test_site_selection_and_highlight_all_views`、`test_tooltip_content_and_hide`、`test_keyboard_tabs_slots_and_shortcuts`、`test_play_pause_speed_and_loop`、`test_reduced_motion_instant`、`test_hash_deeplink_and_history`、`test_dom_identity_and_mark_inventory` | `evidence/tests.txt`、`desktop-wave-slot9.png`、`desktop-curve-s5.png`、`rubric.md` 八·8 |
| R3 导出 + 手机 + 无障碍 + 工程质量 | `test_export_svg_wave`、`test_export_svg_all_views`、`test_export_csv_exact`、`test_copy_link_and_fallback`、`test_mobile_layout_and_touch`、`test_desktop_viewport_layout`、`test_accessibility_contract`、`test_resize_relayout`、`test_offline_boot_no_network` | `evidence/export-*.svg`、`export-sample.csv`、`export-*-render.png`、`mobile-*-full.png` |
| §4.1–4.4 数据与口径（96 行、并列、严格大于、频段、half-up） | `test_data_integrity_and_schema`、`test_oracle_boundaries_ties_and_limits`、`test_oracle_formats_and_kpis` | `evidence/oracle.txt` §一–§九；`evidence/export-sample.csv` |
| §4.5 五视图几何（声纹墙/曲线/声谱/事件谱/榜单） | `test_wave_geometry_matches_oracle`、`test_curve_geometry_matches_oracle`、`test_spectrum_geometry_matches_oracle`、`test_score_geometry_matches_oracle`、`test_board_geometry_ties_and_labels` | `evidence/desktop-{wave,curve,spectrum,score,board}.png` |
| §4.6 选中/色带/透明度 | `test_slot_switch_and_band`、`test_site_selection_and_highlight_all_views` | `evidence/desktop-wave-slot9.png`、`desktop-curve-s5.png`、`desktop-board-s5.png` |
| §4.7 DOM 契约与图例 | `test_dom_identity_and_mark_inventory`、`test_legend_event_order_and_slot_buttons`、`test_caps_lines_labels_visibility` | `evidence/oracle.txt` §十；页面 `data-testid` 清单见 brief §4.7 |
| §4.8 动效/打断/播放/减少动态 | `test_transition_continuity_and_timing`、`test_transition_interruption_and_rapid_switch`、`test_play_pause_speed_and_loop`、`test_reduced_motion_instant`、`test_transition_all_pairs`、`test_slot_transition_midframe` | `evidence/tests.txt` 实跑输出；`rubric.md` 八·8 打断手测步骤 |
| §4.9 看点/站点档案/tooltip | `test_insights_match_oracle_all_views`、`test_site_detail_all_sites`、`test_tooltip_content_and_hide` | `evidence/oracle.txt`；`desktop-board-s5.png` 右侧档案 |
| §4.10–4.11 深链/复制/导出/数据表 | `test_hash_deeplink_and_history`、`test_copy_link_and_fallback`、`test_export_svg_wave`、`test_export_svg_all_views`、`test_export_csv_exact`、`test_data_table_matches_oracle` | `evidence/export-*.svg`、`export-sample.csv`、`export-*-render.png` |
| §4.12 手机/桌面/无障碍/重排/严格 CSP | `test_mobile_layout_and_touch`、`test_desktop_viewport_layout`、`test_accessibility_contract`、`test_resize_relayout`、`test_offline_boot_no_network` | `evidence/mobile-{wave,board,score}-full.png`、`desktop-*.png` |

**离线验收说明**：成品本身零依赖，只要 Chromium 即可打开；只有跑自动检查才需要 Python 包与 Chromium。首次安装需联网，或使用离线缓存：在有网机器 `python -m pip download pytest==9.2.0 playwright==1.62.0 pillow -d wheels/`，再在干净机器 `python -m pip install --no-index --find-links wheels pytest==9.2.0 playwright==1.62.0 pillow`；Chromium 可预先放在 `PLAYWRIGHT_BROWSERS_PATH` 指向的缓存目录（`python -m playwright install chromium` 也会写入该目录）。

**验证环境与「干净环境」定义**：Windows 11 x64（无容器）、Python 3.14.0、pytest 9.2.0、Playwright 1.62.0（自带 Chromium 151.0.7922.34，headless）、`offline=True` 断网上下文、全新 clone/解压目录、无额外环境变量与本地缓存。fresh clone 复核（`git clone --depth 1` 到新目录）：`manifest --check`、`generate.py --check`、`make_design.py --check` 与 `python -m pytest -q` 均通过（44 passed）；原文与顶层目录树见 `evidence/tests.txt` 末尾。Linux / macOS、Firefox / WebKit、真机未实跑（见 `SOURCES.md` §5）。

**一步判定（验收方，复制即用）**：

```sh
git clone https://github.com/laisy25/clawhunt-12268-qichuan-soundscape.git && cd clawhunt-12268-qichuan-soundscape
python -m pip install pytest==9.2.0 playwright==1.62.0 pillow
python -m playwright install chromium
python input/generate.py --check && python input/design/make_design.py --check && python -m pytest -q && python tests/manifest.py --check
# 预期末四行：
# OK: input/data/* 与 reference/data.js 均与生成器一致（6 个文件）
# [ok] 设计稿与参考成品默认视图逐字节一致（2 个文件）
# 44 passed in ...s
# [ok] MANIFEST.sha256 与磁盘一致（N 个文件）
```

只做浏览器验收（不装 Python 包）：clone 后直接打开 `reference/index.html`，按 §二「最小启动验收」5 步核对读数与 Network；或运行 `python -m http.server 8046 --bind 127.0.0.1` 后访问 `http://127.0.0.1:8046/reference/`。

**验收环境矩阵与已验证边界**：

| 环境 | 状态 | 说明 |
| --- | --- | --- |
| Windows 11 x64 + Chromium 151.0.7922.34（headless） | **已验证** | 44 项测试、`file://` 零请求、截图与导出均在本环境实跑（`evidence/tests.txt`） |
| Linux / macOS + Chromium | 未实跑（本单不含项） | 无对应环境；纯静态页面，按上方「一步判定」复跑预期 44 passed；不伪造记录 |
| Firefox / WebKit | 未实跑（本单不含项） | `tests/` 只驱动 Chromium；可手动按 §二 最小验收 |
| 真机 / Docker / 云 CI | 未实跑（本单不含项） | 本机无容器；任务不要求；参考成品零构建、无需容器 |

**Python 版本与 `file://` 兼容说明**：**Python 3.14.0 为实测推荐版本**（pytest 9.2.0 / Playwright 1.62.0 / Pillow 均在 3.14 实跑）；脚本只用标准库与上述测试依赖，预期 3.11/3.12 兼容（未实跑，遇问题以 3.14 为准）。参考成品在 Chromium 的 `file://` 下以严格 CSP（`style-src 'self'; script-src 'self'`）加载同目录 5 个文件正常；若其他浏览器/环境限制 `file://` 的同源脚本或样式（CORS/CSP 行为差异），改用 `python -m http.server 8046 --bind 127.0.0.1` 访问 `http://127.0.0.1:8046/reference/` 即可，功能与断言不变。

**跨环境说明（为什么未跑 Linux/macOS/Firefox/WebKit；本单不含项）**：本机为 Windows 11 + Chromium 151，无 Linux/macOS 与 Firefox/WebKit 运行环境；任务要求本机等价实跑、不要求 Docker/CI，因此**如实声明未跑而不伪造记录**；Linux/macOS、Firefox/WebKit、真机、Docker/云 CI 均属**本单不含项**。参考成品为纯静态 HTML/CSS/JS（无平台相关代码），**已验证边界 = Windows 11 + Chromium 151**；其他平台/浏览器不在本单验收范围（不承诺）。他机复跑前置：Python ≥3.10（本包在 3.14 验证）、pytest 9.2.0、Playwright 1.62.0、Pillow；Linux/macOS 把命令里的 `python` 换成 `python3`，其余相同，预期同样 `44 passed`；Firefox/WebKit 未纳入自动断言（`tests/` 只驱动 Chromium），如需跨浏览器验收，请以 `reference/index.html` 手动核对 §二 最小验收步骤，或只跑纯浏览器 5 步（不依赖 Python 包）。

**交付与工期**：仓库已就绪，中标即可验收；正式交付后 24h 内配合验收，2 天内完成 1 轮修订。

## 五、独立复算与重建

```sh
python input/generate.py --check                    # 数据与生成器一致（不写盘）
python tests/dump_oracle.py                         # 重建 evidence/oracle.txt（关键读数/边界/并列/CSV 期望）
python input/design/make_design.py --check          # 设计稿与参考成品默认视图逐字节一致
python tests/capture_evidence.py                    # 重建截图、导出样例、渲染图、identify.txt（需 Playwright）
python tests/manifest.py                            # 重建 evidence/MANIFEST.sha256
python tests/dedup.py --others ../clawhunt-* --out evidence/dedup.txt   # 第三方复核：三列指纹 + 逐文件 SHA-256（0 相同）
```

- `input/generate.py` 用固定常量表生成 `input/data/*` 与 `reference/data.js`（无随机、无外部依赖）；`--check` 逐字节校验；`--print` 打印派生口径与关键读数。
- `tests/oracle.py` 只读 `input/data/` 独立复算，不引用 `reference/` 代码；`tests/test_story.py` 用它与页面逐项对账。
- `tests/cross_check.py` 与 `deliveries/` 下同批题包逐文件 SHA-256 比对；`identify.py` 给出 brief/data/key 三列指纹。
- `tests/capture_evidence.py` 生成 `evidence/` 的截图、导出样例与渲染图；`evidence/tests.txt` 为 pytest 实跑输出，`evidence/summary.md` 为人工汇总。

## 六、去重与差异

- 选题：**城市声景 / 24 小时声环境**（虚构「栖川声景实验室」、8 采样点 × 12 时段、96 段声景）。
- 视图家族：**声纹墙（声纹柱+峰值帽）/ 声压曲线（阶跃限值）/ 声谱图（时间×对数频率）/ 事件谱（事件×时段）/ 声景榜（96 段竞争排名横条）**——与同批题包的票房、潮汐、窑火、轨交、天文、宜居指数、精酿、风电等题材与视图家族均不同。
- 视觉：**深夜听音室**——深墨蓝 `#08111f`、磷光薄荷 `#5eead4`、琥珀限值 `#fbbf24`、衬线标题 + 等宽数字；与同批题包的影院暖金、海洋蓝、窑火暖橙等视觉语言不同。
- `evidence/cross-check.txt`：与 `deliveries/` 下全部同批题包逐文件 SHA-256 比对，**逐字节相同 0 个**；`identify.py` 三列指纹与同批题包无相同项。
- **第三方复核一条命令**：`python tests/dedup.py --others <同批题包目录...>`（或自动发现 `../clawhunt-*`）——同时输出本包 `brief/data/key` 三列指纹、逐包指纹与逐字节比对、以及「0 个相同」判定；命中任一重复即退出 1。本包实跑结果见 `evidence/dedup.txt`（对照 53 个同批题包，合计命中 0 处）；逐包清单见 `evidence/dedup-matrix.csv`（题号 / 目录 / 场景选题 / 视图家族 / 三列指纹 / 逐字节相同数 / 判定 / 数据获取方式），可用 `python tests/dedup.py --others ../clawhunt-* --matrix evidence/dedup-matrix.csv` 复算。
- **清单可逐件核验**：`evidence/MANIFEST.sha256` 覆盖包内全部 61 个文件（含 `evidence/` 下截图、SVG/CSV、渲染图、oracle、指纹、去重清单），每行 `<sha256>  <相对路径>`；`python tests/manifest.py --check` 逐件核对。

## 七、目录结构

```
clawhunt-12268/
├── brief.md                  # 原始需求（R1–R3 + §4 契约）
├── rubric.md                 # 验收 rubric（36 项是/否 + 反例 + 边界 + P0）
├── README.md / SOURCES.md / LICENSE
├── identify.py               # 三列指纹
├── input/
│   ├── generate.py           # 唯一数据源（固定常量表）
│   ├── README.md
│   ├── data/                 # soundscape.csv + sites/events/slots/meta + README
│   └── design/               # tokens.json、design-notes.md、design-*.png、make_design.py
├── reference/                # index.html / styles.css / data.js / engine.js / app.js
├── tests/                    # oracle.py / conftest.py / test_story.py（44 项）/ 证据与清单脚本
└── evidence/                 # tests.txt、oracle.txt、截图、导出样例、渲染图、指纹、清单、汇总
```

## 八、授权与合规

全部数据、站点、事件、文案、设计、参考成品与测试为**原创虚构**（AI 辅助制作）；不含真实录音、真实位置、个人信息、有效凭证或无权对外交付的第三方内容。代码与内容以 **MIT** 授权，正式交付后覆盖 AI 模型训练、评测与改写加工；详见 `SOURCES.md` 与 `LICENSE`。无外部请求、无第三方库、无真实数据。
