# 一湾潮水 · 2026 鹭湾潮汐年鉴 —— Visual Coding 出题交付包（ClawHunt #12277）

> **一句话选题**：为虚构的「鹭湾海洋观测站」交一道专家级「图表切换过渡」题——6 个站点 × 12 个月的 72 个潮差标记，在**年轮（极坐标）/ 潮线（折线）/ 潮历（网格）/ 潮位（高低带）/ 温潮（气泡）**五种视图间连续变形（600ms、可打断、可播放、可导出），附 37 条是/否 rubric、独立 oracle 与 42 项离线验收。
>
> ClawHunt #12277 ｜ 客户代发「数据采集试点」B1 Visual Coding 造题单 ｜ 场景：图表切换过渡 ｜ 难度：专家 ｜ 预算 $113
> **交付坐标**：https://github.com/laisy25/clawhunt-12277-egret-bay-tide-yearbook（public，MIT）
> **预计交付**：包已就绪；中标后 24h 内交最终包，2 天内含 1 轮修订。
> **相关作品**：`clawhunt-12278-seven-days-box-office`（同场景不同题：票房五视图）、`clawhunt-11679-sunset-2026`（年度日落数据动画）。

本仓库交付**一道完整的题**（四部分：原始需求、输入素材、参考成品、验收 rubric），不是业务系统；全部数据、站点、机构与事件均为**虚构合成**，可追溯、MIT 授权覆盖 AI 模型训练 / 评测 / 改写加工。

**范围声明**：本单**不含真实数据与后端**——不含任何真实潮汐/海域/机构/个人数据，不含后端、数据库、账号、登录、多用户、爬虫、实时数据或云服务；参考成品是纯静态离线单页（详见 §八「范围外」）。

## 一、四部分在哪

| 部分 | 位置 | 内容 |
| --- | --- | --- |
| 原始需求 | `brief.md` | R1 静态五视图 → R2 连续过渡/打断/播放/键盘/URL → R3 分享/导出/手机/无障碍；§4 可自动核对的契约（口径、几何、文案、DOM、导出） |
| 输入素材 | `input/` | `data/tide-2026.csv`（72 行 × 8 原始字段）+ `stations.json` + `meta.json` + 数据字典；`design/tokens.json` + `design-notes.md` + 两张目标参考图 + `make_design.py`；`generate.py` 为唯一数据源（`--check` 逐字节） |
| 参考成品 | `reference/` | 离线单页：`index.html` + `styles.css` + `data.js` + `engine.js`（纯计算）+ `app.js`（渲染/动效/交互）；**零构建、零网络、零第三方库**，`file://` 直开 |
| 验收 rubric | `rubric.md` | 37 条「是 / 否」判定（V10 视觉动效 / F12 功能交互 / Q10 定量 / S5 来源合规）+ 每条反例 + 5 条验收原文对照 + 需求→用例映射 + P0 达标线 + 边界样例 |

辅助：`tests/`（独立 oracle + 42 项离线 Playwright/数据/文档测试）、`evidence/`（实跑输出、截图、导出样例、指纹、跨包比对、清单）、`README.md`、`SOURCES.md`、`LICENSE`、`identify.py`。

## 二、快速开始（干净环境）

环境（**已验证版本，固定于下列版本；非最低版本承诺**）：Windows 11 + Python 3.14.0 + pytest 9.2.0 + Playwright 1.62.0 + Chromium 151.0.7922.34（headless）。未测试更早的 Python / pytest / Playwright / Chromium 版本；参考成品仅需支持 ES5+、SVG、CSS Grid 的近期桌面 Chromium，自动化验收固定于上述版本。**参考成品本身不需要 Python**，任意近期桌面 Chromium `file://` 打开即可。

```bash
# 1) 纯浏览器（零依赖）：直接打开 reference/index.html
#    或在干净机器上：
python -m http.server 8000          # 可选；file:// 亦可，仅用于演示
# 2) 数据 / 设计稿 / 清单复跑（包根）
python input/generate.py --check
python input/design/make_design.py --check
python -m pytest -q                  # 期望：42 passed（离线 Chromium；无需网络）
python tests/manifest.py --check     # 期望：[ok] MANIFEST.sha256 与磁盘一致（NN 个文件）
python identify.py                   # brief / data / key 三列指纹
```

> 测试依赖：`pip install pytest==9.2.0 playwright==1.62.0` + `python -m playwright install chromium`；不依赖 Docker、云 CI 或任何账号/密钥/网络。`input/data` 与 `reference/data.js` 由 `generate.py` 确定性生成；`evidence/tests.txt` 为实跑输出，`evidence/fresh-clone.txt` 为 fresh clone 复核输出。
>
> **实跑环境（仅此，不放大）**：Windows 11 + Python 3.14.0 + pytest 9.2.0 + Playwright 1.62.0 + Chromium 151.0.7922.34（headless，`offline=True`，`file://`）→ **42 passed**；fresh clone（`git clone` 后按 §八 命令）→ **42 passed**（`evidence/fresh-clone.txt`）。**Linux / macOS、Firefox / WebKit、真机未验证**，不提供其“实跑记录”；参考成品无平台相关代码，验收方可在 Linux/macOS 按 §八 同命令复跑（预期 42 passed），或按 §八 纯浏览器 5 步最小验收，详见 §八「兼容性与降级声明」。

## 三、题包导览

- **数据**：6 站（外海、北岬、灯塔、盐田、白鹭渡、内湾）× 12 月 = 72 站月；71 有效、1 缺测（盐田站 8 月，`valid_days=0`、原始字段留空）。原始字段仅 `station_id, month, high_tide_m, low_tide_m, sst_c, spring_days, storm_surges, valid_days`；派生值由 `reference/engine.js` 实时算，不写进数据。
- **五视图**：年轮（极坐标径向胶囊，6 环 × 12 月）/ 潮线（6 线 + 圆点）/ 潮历（6×12 圆角格 + 热力 + 数字）/ 潮位（每月 6 根高低胶囊）/ 温潮（气泡散点 + 两条湾均参考线 + 四象限）。切换只改目标几何，同一批 72 个 `path` 图元连续变形。
- **参考成品结构**：`engine.js` = 口径/几何/文案/CSV/导出 SVG（纯函数）；`app.js` = 72 标记 + 6 线 + 5 静态层 + 3 动态层（月带/月楔/缺测格）+ 潮历数字 + rAF 插值 + 播放 + 键盘 + tooltip + URL + 导出；`styles.css` = 纸本视觉与响应式；严格 CSP（`default-src 'none'; style-src 'self'; script-src 'self'; img-src 'self' data:`），无内联脚本/样式/事件。
- **自动化**：`tests/oracle.py` 只读 `input/data/` 独立复算（Python + Decimal 半入）；`tests/test_story.py` 42 项（31 项离线 Playwright + 11 项数据/文档/证据），含 60 组看点/描述、20 组两两视图切换、冻结时钟中帧/打断/播放、导出逐字节、缺测语义、390 手机、无障碍。
- **rubric**：37 条，其中 P0 硬门槛 34 条；总分 ≥34 且 P0 全「是」通过（非 P0：V8、F4、S4）；允许人工复核的仅视觉气质项（V1/V2/V10），其余全部自动。

## 四、验收对照（ClawHunt #12277 五条）

| # | 验收原文 | 交付物 / 证据 | 主要用例 |
| --- | --- | --- | --- |
| 1 | 一道完整的「图表切换过渡·Visual Coding SVG 与动画·专家」题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库 | `brief.md` + `input/` + `reference/` + `rubric.md`；README；`MANIFEST.sha256` | `test_four_parts_present`、`test_readme_acceptance_and_commands`、`test_evidence_bundle` |
| 2 | 参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准 | 离线成品 + `evidence/tests.txt`（42 passed）+ 五视图桌面截图 + 三张手机整页 + 五份导出 SVG + CSV + `oracle.txt` | `test_offline_boot_no_network`、`test_initial_ring_geometry_matches_oracle`、`test_line_geometry_matches_oracle`、`test_calendar_geometry_and_heat`、`test_range_geometry_matches_oracle`、`test_scatter_geometry_and_reference_lines`、`test_transition_continuity_and_timing`、`test_transition_all_pairs` |
| 3 | rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件 | `rubric.md` 37 条 + 反例 + 验收原文对照 + 需求映射 + P0 + 边界样例 | `test_rubric_has_yes_no_items_in_three_families_and_test_mapping` |
| 4 | 附素材来源与授权说明（覆盖训练并允许改写） | `SOURCES.md`、`LICENSE`（MIT）；全部虚构/原创；无真实数据/外链/第三方库/字体/图片 | `test_sources_license_and_compliance`、`test_design_assets_and_tokens` |
| 5 | 属指定场景与题型，不与其他单重复 | 场景=图表切换过渡；主题=虚构潮汐年鉴；机制=72 标记五视图连续变形；`SOURCES.md` §3 差异表；`evidence/cross-check.txt`（31 个同批题包 0 个逐字节相同）；`identify.py` 三列指纹 | `test_identify_and_dedup`、`test_data_reproducible_from_generator` |

**42 项测试 ↔ 5 条验收对照（验收方速查；每项用例的逐条 rubric 见 `rubric.md` §二）**

| 验收 | 对应测试（42 项全量归组，无遗漏） |
| --- | --- |
| 1 四部分齐全 / 一个目录或仓库 | `test_four_parts_present`、`test_readme_acceptance_and_commands`、`test_evidence_bundle`、`test_sources_license_and_compliance`、`test_design_assets_and_tokens`、`test_identify_and_dedup`、`test_rubric_has_yes_no_items_in_three_families_and_test_mapping` |
| 2 干净环境可运行 / 逐条对应需求 / 可交付 | 31 项离线 Playwright：`test_offline_boot_no_network`、`test_default_state_and_kpis`、`test_initial_ring_geometry_matches_oracle`、`test_line_geometry_matches_oracle`、`test_calendar_geometry_and_heat`、`test_range_geometry_matches_oracle`、`test_scatter_geometry_and_reference_lines`、`test_month_switch_focus_and_wrap`、`test_missing_record_contract`、`test_tooltip_content_and_hide`、`test_mark_click_and_legend_selection`、`test_selected_station_highlight_all_views`、`test_keyboard_tabs_and_months`、`test_play_pause_speed_and_loop`、`test_transition_continuity_and_timing`、`test_transition_interruption_and_rapid_switch`、`test_transition_all_pairs`、`test_reduced_motion_instant`、`test_hash_deeplink_and_history`、`test_copy_link_and_fallback`、`test_export_svg_ring`、`test_export_svg_all_views_and_station`、`test_export_csv_exact`、`test_data_table_matches_oracle`、`test_insights_match_oracle_all_views`、`test_station_detail_all_stations`、`test_desktop_viewport_layout`、`test_mobile_layout_and_touch`、`test_accessibility_contract`、`test_skip_link_and_focus_styles`、`test_resize_relayout` |
| 3 rubric 视觉 / 功能 / 定量各有是/否判定 | `test_rubric_has_yes_no_items_in_three_families_and_test_mapping`、`test_oracle_boundaries_ties_and_missing`、`test_oracle_formats_and_kpis` |
| 4 素材来源与授权（覆盖训练 / 允许改写） | `test_sources_license_and_compliance`、`test_design_assets_and_tokens` |
| 5 指定场景题型 / 不与其他单重复 | `test_identify_and_dedup`、`test_data_reproducible_from_generator`、`test_data_integrity_and_dates` |

**关键数字**：湾年均潮差 `3.61 m`；年最大潮差 `4.86 m`（外海 1 月 / 北岬 9 月并列）；最高潮位 `5.36 m`（北岬 9 月）；最低潮位 `0.12 m`（内湾 4 月）；最暖站月 `29.4 ℃`（外海 / 灯塔 8 月并列）；风暴潮 `15 次`；8 月湾均按 5 站 `3.74 m`；站年均 4.07 / 4.06 / 3.65 / 3.53 / 3.43 / 2.90。
**证据**：`evidence/` 含 `tests.txt`、`fresh-clone.txt`、`repro.txt`、`oracle.txt`、`identify.txt`、`cross-check.txt`、`summary.md`、`MANIFEST.sha256`、5 张 1440×960 桌面截图、3 张 390 宽手机整页、5 份 1200×840 导出 SVG、1 份选中站导出 SVG、`export-sample.csv`（73 行）、`export-scatter-render.png`（导出 SVG 独立渲染）。

## 五、口径与边界速查

- **半入 2 位**：灯塔站 `43.74/12 = 3.645 → 3.65`；北岬 `48.75/12 = 4.0625 → 4.06`；3 月湾均 `20.55/6 = 3.425 → 3.43`；湾年均 `256.08/71 → 3.61`。
- **并列**：年最大 4.86 m = 外海 1 月 / 北岬 9 月；最暖 29.4 ℃ = 外海 8 月 / 灯塔 8 月；5 月 3.88 m = 灯塔 / 盐田；站内峰值并列取较早月（灯塔 5 月）。
- **缺测**：盐田站 8 月不参与湾均/年聚合/最暖/风暴潮；潮线断为 1–7 月 + 9–12 月（11 点）；潮历斜线格「缺测」；年轮/潮位/温潮不画该标记（DOM 保留 72 个，缺测 `opacity=0`）。
- **零距平**：内湾 6 月 `2.90 − 2.90 = 0.00`；样例距平：外海 1 月 `+0.79`、北岬 9 月 `+0.80`、灯塔 5 月 `+0.23`、盐田 9 月 `+0.21`。
- **动效**：视图 600ms / 月份 480ms / 选站 260ms / 点标记 280ms（easeOutCubic）；播放 1600 / 800 / 3200ms 每月；减少动态 0ms + 固定 1600ms/月。
- **导出**：SVG `1200×840`，仅 71 个可见标记，无脚本/外链/`foreignObject`/`xlink`；CSV 73 行（表头 + 72）× 12 列，UTF-8 BOM + CRLF + 全字段引号，缺测行 5 空 + `valid_days=0` + 2 空。

## 六、去重与指纹

- 三列指纹（`identify.py`）：`brief = SHA-256(brief.md)`；`data = SHA-256(stations.json || meta.json || tide-2026.csv)`；`key = SHA-256(brief_hex || data_hex)`；结果见 `evidence/identify.txt`。
- 与 `deliveries/` 下**全部 31 个同批已交题包**逐文件 SHA-256 比对：**0 个逐字节相同**（`evidence/cross-check.txt`）；与 `#12278`（七日银幕 · 票房五视图）三列指纹均不同，主题、数据、视图、视觉与代码为独立内容，差异表见 `SOURCES.md` §3。
- 语义差异：本包场景同为「图表切换过渡」，但主题为虚构潮汐年鉴（6 站 × 12 月），首次引入极坐标年轮、6×12 热力潮历、高低潮位带与温潮散点，并以「缺测断线 / 半入并列」替代 12278 的「撤档 / 最大余数份额 / 名次」；纸本手账视觉与深色影院视觉截然不同。

## 七、授权与来源

- 全部数据、站点、机构、事件、代码、设计稿与文案为原创/虚构，无真实海域、机构、个人数据、凭证或无权交付的第三方内容；未使用任何第三方库、图表/动画库、外部字体、图片或 CDN。
- `LICENSE` = MIT（Copyright 2026 鹭湾海洋观测站（虚构）· ClawHunt #12277 交付包）；`SOURCES.md` 明确授权覆盖 **AI 模型训练、评测与改写加工**，并逐项列出素材来源、生成方式与追溯命令。
- 引用范围：`reference/` 与 `input/` 可供做题者学习/改写；保留版权与许可声明即可再分发。

## 八、环境、验证与限制（如实声明）

- **已实跑**：本机 Windows 11 + Python 3.14.0 + pytest 9.2.0 + Playwright 1.62.0 + Chromium 151.0.7922.34（headless，`offline=True`，`file://`）；本地 42 passed；fresh clone 42 passed（`evidence/fresh-clone.txt`）。
- **未验证**：Linux / macOS 实机、Firefox / WebKit、真机手机、Safari、触屏手势、Docker / 云 CI（本机无容器）。**不要求 Docker/CI**；参考成品为纯静态单页，`file://` + 离线 Chromium 等价实跑；验收方可在 Linux/macOS 执行同一 `pytest` 命令，预期 42 passed（见下）。
- **跨环境复跑（验收方）**：
  ```bash
  git clone https://github.com/laisy25/clawhunt-12277-egret-bay-tide-yearbook && cd clawhunt-12277-egret-bay-tide-yearbook
  python -m pip install pytest==9.2.0 playwright==1.62.0 && python -m playwright install chromium
  python input/generate.py --check && python input/design/make_design.py --check && python -m pytest -q && python tests/manifest.py --check
  ```
  预期末四行：`[ok] 数据与生成器一致…`、`[ok] 设计稿与参考成品默认视图逐字节一致（2 个文件）`、`42 passed in …s`、`[ok] MANIFEST.sha256 与磁盘一致（NN 个文件）`。
- **纯浏览器 5 步最小验收**：打开 `reference/index.html` → 看年轮 · 9 月 → 依次点「潮线 / 潮历 / 潮位 / 温潮」→ 点 1 月、8 月、12 月 → 点图例「北岬站」、导出 SVG/CSV、复制链接 → 缩到 390 宽看单栏；期望：标记连续变形、8 月盐田缺测、并列与数字与 `brief.md` §4 一致。
- **兼容性与降级声明**：参考成品只依赖标准 HTML/CSS/SVG/ES5+ 与系统字体栈，无平台分支、无第三方库、无网络请求。已实跑仅 Windows 11 + Chromium 151；Linux/macOS 预期通过同一 pytest（未实跑，不提供记录）；Firefox/WebKit 未验证，替代验收为上述纯浏览器 5 步；字体缺失回退通用宋体/无衬线（布局与层级保持，字形略异）；剪贴板 API 不可用/被拒时降级 `execCommand('copy')`，再失败提示手动复制；`prefers-reduced-motion` 生效；非法 URL 参数逐项回退并写回规范 hash。
- **范围外**：后端/数据库/账号/登录/多用户/爬虫/实时数据/地图/多语言/深浅主题切换/原生 App/Docker/CI；不替换真实海域或真实观测；不做与本题无关的额外业务系统。
- **已知限制**：视觉气质（V1/V2/V10）需人工对照参考图；`analysis` 仅覆盖实现所声明的 Chromium 151；系统字体缺失时回退到通用宋体/无衬线，字形会略有差异；导出 SVG 的排版按 1200×840 固定，不随屏幕尺寸变化。

## 九、设计稿与复现

- `input/design/design-desktop.png`（1440×960）与 `design-mobile.png`（390×844）= 默认状态（年轮 · 9 月 · 未选站）的参考成品截图；`python input/design/make_design.py --check` 校验逐字节一致（`evidence/repro.txt`）。
- 设计说明见 `input/design/design-notes.md`（色板、六站色、字体、版式、五视图语言、动效、断点）；token 见 `input/design/tokens.json`（与 `engine.js` 常量、CSS 色值、测试断言三方一致）。

## 十、复跑记录与文件清单

- `evidence/tests.txt`：本地 `python -m pytest -q` 实跑输出（42 passed，0 failed）。
- `evidence/fresh-clone.txt`：fresh clone 复核输出（42 passed）。
- `evidence/repro.txt`：`generate.py --check` / `make_design.py --check` / `manifest.py --check` 实跑输出。
- `evidence/summary.md`：环境、数字、证据目录、去重与限制摘要。
- `evidence/MANIFEST.sha256`：包内全部文件清单（除自身与缓存）；`python tests/manifest.py --check` 校验。
- 修改边界：验收后 1 轮内、属本 brief 范围的缺陷免费返工；新增轮次、换主题/数据、加导出格式或后端按 0.15 人日/项（$5.70 净价）另计；已交付不二次收费。
