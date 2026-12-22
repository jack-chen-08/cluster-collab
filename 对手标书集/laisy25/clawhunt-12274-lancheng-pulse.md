# 岚城脉搏 · 2026 线网运行图鉴 —— Visual Coding 出题交付包（ClawHunt #12274）

> **一句话选题**：为虚构的「岚城轨交」交一道专家级「图表切换过渡」题——8 条线、12 站序的 **96 个站席**（80 座车站 / 16 座换乘站）在 **12 个两小时时段**里，于**线网图 / 断面负荷 / 通勤冲积 / 潮汐差 / 满载榜**五种视图间连续变形（600ms 可打断、420ms 换时段、260ms 选中，可播放一天、可导出 SVG/CSV），并在一页里对账六 KPI、线路/站席档案、60 条看点、数据表与移动端；附 37 条是/否 rubric、独立 oracle 与 42 项离线验收。
>
> ClawHunt #12274 ｜ 客户代发「数据采集试点」B1 Visual Coding 造题单 ｜ 场景：图表切换过渡 ｜ 难度：专家 ｜ 预算 $113
> **交付坐标**：https://github.com/laisy25/clawhunt-12274-lancheng-pulse （public，MIT）
> **预计交付**：包已就绪；中标后 24h 内交最终包，2 天内含 1 轮修订。
> **相关作品**：`clawhunt-12278-seven-days-box-office`（票房：日榜/走势/份额/价座/名次）、`clawhunt-12277-egret-bay-tide-yearbook`（潮汐：年轮/潮线/潮历/潮位/温潮）、`clawhunt-12275-qinglan-kiln-chronicle`（窑火：窑膛/窑火/窑期/窑温/成色）、`clawhunt-11679-sunset-2026`（SVG 数据动画）。

本仓库交付**一道完整的题**（四部分：原始需求、输入素材、参考成品、验收 rubric），不是业务系统；全部线路、车站、去向、客流、负荷、品牌与文案均为**虚构合成**，可追溯、MIT 授权覆盖 AI 模型训练 / 评测 / 改写加工。

**范围声明**：本单**不含真实数据与后端**——不含任何真实城市/地铁/运营商/个人数据，不含后端、数据库、账号、登录、多用户、爬虫、实时数据或云服务；参考成品是纯静态离线单页（详见 §八「范围外」）。

## 一、四部分在哪

| 部分 | 位置 | 内容 | 给谁 |
| --- | --- | --- | --- |
| 1 原始需求 | `brief.md` | R1 五视图 + 口径 + KPI/档案/数据表 → R2 连续过渡/打断/播放/键盘/选中/提示/深链/减少动态 → R3 导出/复制/手机/无障碍/严格 CSP；§4 可自动核对的契约（数据属性、几何常量、文案格式、导出、不做清单） | 做题者 |
| 2 输入素材 | `input/` | `data/`：`stations.csv`（96 行站席：线路/站序/站名/车站编号/换乘/去向/占比/u,v）、`hourly.csv`（96 × 12 = 1,152 行进站/出站/负荷）、`network.json`（8 线 + 16 换乘 + 坐标框架）、`destinations.json`、`slots.csv`、`meta.json`、数据字典与全部口径；`design/`：`tokens.json`、`design-notes.md`、1440×960 / 390×844 目标参考图、`make_design.py`；`generate.py` 确定性生成器 | 做题者 |
| 3 参考成品 | `reference/` | 离线可运行：`index.html` + `styles.css` + `data.js` + `engine.js`（纯函数口径/模型/五视图布局/静态与动态层/导出海报）+ `app.js`（96 标记、96 飘带、96 支杆、rAF 过渡、播放、键盘、tooltip、导出、响应式）；**零构建、零网络、零第三方库**，`file://` 直开 | 验收方 |
| 4 验收 rubric | `rubric.md` | 37 项「是 / 否」判定（V8 视觉 / F12 功能 / Q10 定量 / S7 来源合规）+ 每条反例 + 5 条验收原文对照 + 需求→用例映射 + P0 达标线 + 9 组边界样例 | 验收方 |

支撑材料：`tests/test_story.py`（42 项：11 项题包/数据/文档 + 31 项离线 Playwright）、`tests/oracle.py`（只读原始数据的独立复算，含 60 条看点/CSV/档案/五视图几何）、`tests/conftest.py`（离线夹具 + 虚拟时钟）、`tests/dump_oracle.py`、`tests/capture_evidence.py`、`tests/manifest.py`、`tests/cross_check.py`、`identify.py`、`evidence/`、`SOURCES.md`、`LICENSE`。

## 二、启动参考成品（干净环境）

解压后直接用近期桌面版 Chromium 打开 `reference/index.html`，**零构建、零网络请求、无需安装依赖**。若浏览器对 `file://` 有额外限制，可在包根执行：

```bash
python -m http.server 8047 --bind 127.0.0.1
# 浏览器访问 http://127.0.0.1:8047/reference/ ；关闭服务按 Ctrl+C
```

**最小启动验收（不需要 Python / Playwright，只用浏览器）**

1. `git clone https://github.com/laisy25/clawhunt-12274-lancheng-pulse.git && cd clawhunt-12274-lancheng-pulse`，或解压交付包；用 Chromium 打开 `reference/index.html`（断网亦可），地址栏应为 `file://.../reference/index.html`，hash 应为 `#view=network&slot=5`。
2. 首屏（1440×960）应显示：墨黑顶栏「岚城轨交 · LANCHENG TRANSIT」+ 8 段线路色带 + 信号黄主视觉「岚城脉搏.」/「2026 线网运行图鉴」；六 KPI——全日进站 **1,428,916** 人次（8 线 · 96 站席 · 16 换乘站）、早高峰峰值 **08–10**（进站 281,443 人次）、晚高峰峰值 **18–20**（进站 256,141 人次）、最高负荷 **128%**（梧桐巷 / 石鼓 并列 · 08–10）、最大卧城 **云栖里**（早高峰净进站 +5,788 · 黛瓦线）、最大就业核 **金融城**（早高峰净进站 -5,894 · 金桂线）；图表为「线网图 · 08–10」：4 横 4 纵 8 条彩线、16 个白底胶囊、96 枚圆点（云栖里最大；换乘站两枚小圆点分居胶囊左右）；右栏默认「线路档案 · 金桂线（L2）」。
3. 打开开发者工具 Network 面板刷新：应只有本地 5 个文件（index.html / styles.css / data.js / engine.js / app.js），无任何外部请求、无报错。
4. 可选交互（预期与 `rubric.md` 一致）：
   - 点「负荷」→ 8×12 热力格（L5-05 梧桐巷 128 深红、L7-08 石鼓 128、L6-10 茶山 120、L3-06 望海 100、L1-03 荷塘 99、L4-08 风铃渡 101）；点「冲积」→ 96 条飘带与左右 8+8 节点（08–10 通勤客流 194,996；大学城 35,448 最多）；点「潮汐」→ 96 根双向柱（云栖里 +5,788 最高、金融城 −5,894 最深）；点「满载榜」→ 两栏点图（梧桐巷/石鼓 128 并列最右，南浦 110 在 18–20 登顶）；
   - 点「18–20」→ 全线进站 256,141、最高负荷 110% 南浦、通勤客流 178,041、净进站 +486、满载榜前三 南浦/茶亭/鼓楼；KPI 不变（全日口径）；
   - 点图例「L7 潮生线」→ 其他线压到 0.22、飘带 0.70/0.09；点圆点「云栖里」→ 选中 + 墨边 + 点名 + 站席档案；点换乘站「北门」→ 两席同亮、档案含「同站换乘 L5 暮山线（L5-03）」；`Esc` 清除；
   - 点「▶ 播放一天」→ 12→1 循环；速度 1×/2×/0.5×；点「导出当前视图 SVG」→ `lancheng-pulse-2026-<view>-s5.svg`（1200×840，可独立打开）；点「导出数据 CSV」→ `lancheng-pulse-2026-stations.csv`（97 行 × 15 列，BOM + CRLF + 全引号）；点「复制链接」→ 写入含 hash 的 URL；
   - 缩到 390 宽（或手机打开）→ 单栏、KPI 2 列、图表紧凑 346×460、时段 6×2、图例换行、表格卡内横滚、无整页横滚。
5. 键盘：点页面空白后 `1–5` 切视图、`←/→` 换时段、`Space`/`P` 播放、`Esc` 清除；tab 聚焦后 `←/→/Home/End` 在 5 视图与 12 时段间移动。

## 三、参考成品怎么用

- **五视图（`data-view`）**：
  - `network` 线网图：4 横（L1 赤霞/L2 金桂/L3 松风/L4 沧浪）+ 4 纵（L5 暮山/L6 绯樱/L7 潮生/L8 黛瓦）；16 个十字换乘站；圆点半径 `5.2–10.5`，∝ `√(当前时段进站 / 当前时段最大进站)`；换乘站两枚小圆点 `±8.2px` 落在 36×24 白底胶囊内；桌面 16 个站名 + 8 个线标 + 说明。
  - `load` 断面负荷：8 行 × 12 列；6 档色 `<70 / 70–84 / 85–99 / 100–109 / 110–119 / ≥120`；桌面 96 个格内数字 + 8 个「均 x% · 峰 y%」。
  - `flow` 通勤冲积：左 8 条线（96 块令牌按站序堆叠）、右 8 个去向；96 条同宽曲面飘带，带宽 = 当前时段 `round(进站 × 主去向占比 / 100)`；左右总高均 = 可用高。
  - `tide` 潮汐差：96 根双向柱；纵轴全天固定 ±6,000；上 = 净进站、下 = 净出站；08–10 与 18–20 正负镜像。
  - `stress` 满载榜：两栏（L1–L4 / L5–L8）× 4 行；每线 12 席按负荷降序（同值按站席号）；圆点 + 支杆；80/100/120% 参考线。
- **连续变形**：96 枚标记是同一批 `<path>`；视图 600ms / 时段 420ms / 选中 260ms，`easeOutCubic`；`body[data-anim-t]` 暴露缓动进度；打断从当前插值帧继续；收束后无残留 rAF；切换视图时填充直接切目标语义色。
- **播放**：1× 1400ms / 2× 700ms / 0.5× 2800ms 每时段；12→1 循环；手动改时段/切视图/选中重置节拍；暂停即停；减少动态时瞬时且固定 1200ms/时段。
- **选中与聚焦**：点标记 = 选站席 + 聚焦该线；换乘站两席同亮；再点取消选中；图例聚焦/取消；`Esc`/「清除选择」全清；压暗规则见 `brief.md` §2.3。
- **深链**：`#view=<v>&slot=<1-12>[&line=<L1..L8>][&seat=<站席号>]`；`replaceState` 不堆历史；非法值逐项回退并写回规范 hash。
- **导出**：SVG 1200×840 自包含海报（标题/看点/图表/8 线图例/来源与 MIT 行；无脚本/图片/外链/`url()`/内联样式）；CSV 97 行 × 15 列（BOM + CRLF + 全引号，与状态无关）；文件名固定。
- **数据表**：默认折叠；展开 15 列 × 96 行（L1→L8 × 站序 01→12）；手机仅卡片内横滚。
- **响应式**：`<560` 图表紧凑（346×460）；`≤1080` 单栏；`≤720` 手机单栏 + KPI 2 列 + 时段 6×2；尺寸变化瞬时重排、保留状态/hash。

## 四、自动检查

网页本身不需要 Python。可选验收环境：Python 3.14、pytest 9.2.0、Playwright 1.62.0（含 Chromium）、Pillow（设计稿尺寸）。首次安装需要联网或离线缓存；测试在 `offline=True` 上下文中运行，不访问网络。以包根为工作目录：

```bash
python -m pip install pytest==9.2.0 playwright==1.62.0 pillow
python -m playwright install chromium
python -m pytest -q
```

`tests/test_story.py` 共 **42 项**（11 + 31）：

- **题包 / 数据 / 文档层（11 项，不启动浏览器）**：四部分齐全；`generate.py --check` 可复现且 `data.js` 只含原始字段；数据网格/换乘/时段/边界；oracle 的 128% 并列、99/100/101/120 边界、早高峰极值、KPI、线路/站席档案、60 条看点、CSV 逐字节；rubric 37 条四族是/否 + 反例 + 用例映射；来源/授权/虚构/零外链/严格 CSP；设计 token 与 CSS/引擎/oracle 三方一致 + `make_design.py --check`；去重（与 #12275/#12277/#12278 逐文件 0 相同、视图/主题不重叠）；证据链与 `manifest.py --check`；README 启动/复跑/42 项 ↔ 5 条验收映射。
- **参考成品层（31 项，离线 Playwright）**：离线零请求启动；默认态与六 KPI；线网几何/胶囊/标签/半径；负荷 8×12/热力 6 档/99-100-101-120-128 边界/行内统计；冲积 96 飘带与令牌、左右堆叠、去向/线路合计；潮汐双向柱/固定 ±6,000/正负镜像；满载榜降序/支杆/参考线/时段重排；切时段五视图重算；点标记/换乘伙伴/再点取消/清除；图例聚焦与压暗；tooltip；tab 与时段键盘；全局键；播放循环/三速/暂停/重置（虚拟时钟）；视图 600ms 中帧与收束；时段 420ms / 选中 260ms 中帧；打断与快速连切；20 组两两切换；减少动态；深链/非法回退/历史；复制链接成功/回退/失败；五视图 + 选中态 SVG 导出与独立渲染；CSV 逐字节；数据表逐格；60 条看点；8 线路档案 + 4 站席档案；选中/聚焦在五视图的高亮；390×844 手机；1440×960 首屏；无障碍与焦点可见；尺寸重排。
- 参考输出见 `evidence/tests.txt`（`42 passed`；含本地与 fresh clone 记录）。

**42 项测试 ↔ 5 条验收对照（验收方速查）**（37 条 rubric → 5 条验收的显式映射、验收原文 → `brief.md` 章节见 `rubric.md` §五；需求条目 → 成品位置 → 用例见下表）

| 验收原文 | 对应用例（`tests/test_story.py`） |
| --- | --- |
| 1 四部分齐全、一个目录/仓库 | `test_four_parts_present`、`test_readme_acceptance_and_commands`、`test_evidence_bundle` |
| 2 干净环境可运行、逐条对应需求 | 31 项离线 Playwright 全部；代表：`test_offline_boot_no_network`、`test_default_state_and_kpis`、`test_view_transition_midframe`、`test_transition_interruption_and_rapid_switch`、`test_transition_all_pairs`、`test_export_svg_all_views_and_selected`、`test_resize_relayout` |
| 3 rubric 视觉/功能/定量各有是/否条件 | `test_rubric_has_yes_no_items_in_three_families_and_test_mapping`、`test_oracle_boundaries_ties_and_kpis`、`test_oracle_formats_and_insights`、`test_insights_match_oracle_all_views`、`test_export_csv_exact` |
| 4 素材来源与授权（覆盖训练并允许改写） | `test_sources_license_and_compliance`、`test_design_assets_and_tokens`、`test_offline_boot_no_network` |
| 5 属指定场景与题型、不与其他单重复 | `test_identify_and_dedup`、`test_data_reproducible_from_generator`、`test_four_parts_present` |

**需求条目 → 成品位置 → 用例（R1–R3 逐条落点）**

| 需求条目 | 成品 / 素材位置 | 代表用例 |
| --- | --- | --- |
| R1 口径与数据网格（站席/换乘/净潮汐/负荷/通勤客流/并列） | `input/data/*`、`input/data/README.md`、`reference/engine.js` | `test_data_integrity_and_shapes`、`test_oracle_boundaries_ties_and_kpis` |
| R1 五视图几何与颜色（线网/负荷/冲积/潮汐/满载榜） | `reference/engine.js`、`reference/app.js`、`input/design/tokens.json` | `test_network_geometry_and_labels`、`test_load_heatmap_geometry_values_and_thresholds`、`test_flow_alluvial_geometry_and_values`、`test_tide_diverging_geometry_and_axis`、`test_stress_lollipop_order_and_geometry` |
| R1 KPI / 档案 / 看点 / 数据表 | `reference/index.html`、`reference/app.js`、`reference/engine.js` | `test_default_state_and_kpis`、`test_profile_all_lines_and_stations`、`test_insights_match_oracle_all_views`、`test_data_table_matches_oracle` |
| R2 连续过渡 / 打断 / 播放 / 减少动态 | `reference/app.js`、`reference/engine.js`（`MS`） | `test_view_transition_midframe`、`test_slot_and_select_transition_midframe`、`test_play_pause_speed_and_loop`、`test_reduced_motion_instant` |
| R2 选中 / 聚焦 / tooltip / 键盘 / 深链 | `reference/app.js` | `test_mark_selection_profile_and_partner`、`test_line_focus_legend_and_profile`、`test_tooltip_content_and_hide`、`test_keyboard_tabs_and_slots`、`test_global_keys_views_slots_play_esc`、`test_hash_deeplink_and_history` |
| R3 导出 SVG/CSV、复制链接、手机、无障碍、CSP | `reference/app.js`、`reference/engine.js`（`posterSvg`/`csvText`）、`reference/index.html` | `test_export_svg_all_views_and_selected`、`test_export_csv_exact`、`test_copy_link_success_and_fallback`、`test_mobile_layout_and_touch`、`test_accessibility_contract`、`test_offline_boot_no_network` |
| 来源 / 授权 / 去重 / 证据 | `SOURCES.md`、`LICENSE`、`identify.py`、`tests/cross_check.py`、`evidence/` | `test_sources_license_and_compliance`、`test_identify_and_dedup`、`test_evidence_bundle` |

**一步判定（验收方，复制即用）**

```bash
git clone https://github.com/laisy25/clawhunt-12274-lancheng-pulse.git && cd clawhunt-12274-lancheng-pulse
python -m pip install pytest==9.2.0 playwright==1.62.0 pillow
python -m playwright install chromium
python input/generate.py --check && python input/design/make_design.py --check && python -m pytest -q && python tests/manifest.py --check
# 预期末四行：
# OK: input/data/* 与 reference/data.js 均与生成器一致（7 个文件）
# [ok] 设计稿与参考成品默认视图一致（2 个文件；像素容差：≤200px、通道差 ≤3 的抗锯齿噪声）
# 42 passed in ...s
# [ok] MANIFEST.sha256 与磁盘一致（NN 个文件）
```

只做浏览器验收（不装 Python 包）：clone 后直接打开 `reference/index.html`，按 §二「最小启动验收」5 步核对读数与 Network；或 `python -m http.server 8047 --bind 127.0.0.1` 后访问 `http://127.0.0.1:8047/reference/`。

**验证环境与「干净环境」定义**：Windows 11 x64（无容器）、Python 3.14.0、pytest 9.2.0、Playwright 1.62.0（自带 Chromium 151 headless）、Pillow 12.1.1、`offline=True` 断网上下文、全新 clone/解压目录、无额外环境变量与本地缓存。`evidence/tests.txt` 记录本地实跑（42 passed）与 fresh clone 实跑（42 passed）；`evidence/fresh-clone.txt` 为 fresh clone 原始输出。

**测试实现与复核命令**：动画/播放/打断/中帧断言用 Playwright Clock（`install → pause_at → run_for`）推进虚拟时钟，读取 `body[data-anim-t]` 校验 `easeOutCubic` 进度（`e = 1 − (1 − t)³`）；标记/飘带/支杆为几何与属性断言；数据表/无障碍为 DOM 断言。复核命令：`python input/generate.py --check`（数据逐字节）、`python input/design/make_design.py --check`（设计稿逐字节）、`python tests/dump_oracle.py`（重建 oracle）、`python tests/capture_evidence.py`（重建截图/导出/渲染图/identify）、`python tests/manifest.py --check`（清单）。

**跨环境说明（为什么未跑 Linux/macOS/Firefox/WebKit）**：本机为 Windows 11 + Chromium 151，无 Linux/macOS 与 Firefox/WebKit 运行环境；任务要求本机等价实跑、不要求 Docker/CI，因此如实声明未跑而不伪造记录。参考成品为纯静态 HTML/CSS/JS（无平台相关代码）；验收方在 Linux/macOS 复跑只需执行上方「一步判定」命令（Linux 用 `python3`/`pip` 对应解释器），预期同样 `42 passed`；Firefox/WebKit 未纳入自动断言（`tests/` 只驱动 Chromium）。

**跨环境最小冒烟（Linux/macOS 或 Firefox/WebKit，验收方可选手动）**：`git clone` 后无需 Node/构建/安装依赖，直接以对应浏览器打开 `reference/index.html`（或 `python3 -m http.server 8047 --bind 127.0.0.1` 后访问 `http://127.0.0.1:8047/reference/`），按 §二「最小启动验收」5 步核对六 KPI、五视图切换/选中/导出与 Network 面板（只应有 5 个本地文件、零外部请求、零控制台报错）；像素级差异以 `tokens.json`、`design-notes.md` 与结构断言为准。自动断言仍只针对 Chromium（如实声明，不伪造其他环境运行记录）。

**交付与工期**：仓库已就绪，中标即可验收；正式交付后 24h 内交最终包，2 天内完成 1 轮修订。修改边界：验收后 1 轮内、属本 brief 范围的缺陷免费返工；新增轮次、换主题/数据、加导出格式或后端按 0.15 人日/项（$5.70 净价）另计；已交付不二次收费。

## 五、独立复算与重建

```bash
python input/generate.py --check              # 数据与生成器逐字节一致（7 个文件）
python tests/dump_oracle.py                   # 重建 evidence/oracle.txt（口径/KPI/60 看点/档案/几何/CSV 样例）
python input/design/make_design.py --check    # 设计稿与参考成品默认状态一致（2 个文件；像素容差）
python tests/capture_evidence.py              # 重建截图、导出样例、渲染图、identify.txt（需 Playwright）
python tests/cross_check.py --out evidence/cross-check.txt   # 与同批题包逐文件比对
python tests/manifest.py                      # 重建 evidence/MANIFEST.sha256
```

- `input/generate.py` 用固定常量表生成 `input/data/*` 与 `reference/data.js`（无随机、无时间依赖）；`--check` 逐字节校验。
- `tests/oracle.py` 只读 `input/data/` 独立复算（不引用 `reference/` 代码）；`tests/dump_oracle.py` 输出 KPI、60 条看点、档案、边界、CSV 样例与五视图几何抽检；`tests/test_story.py` 用同一 oracle 对页面逐字段/逐像素（±0.06px）对账。
- `input/design/make_design.py` 从参考成品默认状态重建两张设计稿；`--check` 像素级比对（抗锯齿容差：≤200px、通道差 ≤3；见 `make_design.py` 注释）。

**去重复核（第三方可自行判定）**：`python identify.py` 打印「主题 / 数据 / 视图家族 / 视觉」三列指纹与 `key`（`sha256(stations.csv, hourly.csv, 视图标签, 线路色, 地图框)`）；`python tests/cross_check.py --out evidence/cross-check.txt` 对 `../clawhunt-12275`、`../clawhunt-12277`、`../clawhunt-12278` 逐文件 SHA-256（相同哈希才计「逐字节相同」）并比对视图标签集合与主题专属词；`evidence/cross-check.txt` 记录 **0 个逐字节相同**、视图交集为空。仓库外 fresh clone 没有同批目录时，`test_identify_and_dedup` 回退读取 `evidence/cross-check.txt`（不影响结论）。

**可交付水准的量化阈值（与 rubric P0 一起判）**

| 维度 | 阈值 | 判定处 |
| --- | --- | --- |
| 首屏 | 1440×960 下图表 `bottom ≤ 960`、宽 `≥820`、KPI 一行 6 列；整页 `scrollWidth == 1440` | `test_desktop_viewport_layout` |
| 过渡 | 视图 600ms / 时段 420ms / 选中 260ms；中帧位置误差 ≤0.06px、缓动 `e=1−(1−t)³`；520ms 仍在动、640ms 收束；收束后 1s 几何不变 | `test_view_transition_midframe`、`test_slot_and_select_transition_midframe` |
| 打断 | 从当前插值帧重入；快速连切后 = 最后目标；无残留 rAF | `test_transition_interruption_and_rapid_switch` |
| 定量 | 六 KPI、60 条看点、8 线路 + 4 站席档案逐字 = oracle；几何 150 组误差 ≤0.06px | `test_insights_match_oracle_all_views`、`test_oracle_boundaries_ties_and_kpis` |
| 导出 | CSV 与 oracle **逐字节 0 误差**；SVG 1200×840、96 标记、禁用元素 0、可独立打开 | `test_export_csv_exact`、`test_export_svg_all_views_and_selected` |
| 手机 | 390×844：`scrollWidth == innerWidth == 390`、SVG 346×460、KPI 2 列、表格卡内横滚 | `test_mobile_layout_and_touch` |
- `tests/capture_evidence.py` 截取桌面五视图 + 选中态、手机两视图整页、五视图 SVG 导出 + 选中态导出、CSV 样例、导出海报独立渲染图与 `identify.txt`。

## 六、证据清单（`evidence/`）

| 文件 | 内容 |
| --- | --- |
| `tests.txt` | 本地实跑 + fresh clone 实跑输出（`42 passed`） |
| `fresh-clone.txt` | fresh clone 原始测试输出与 `--check` 结果 |
| `repro.txt` | 一键复跑命令与预期末四行（含 DSH 环境说明） |
| `oracle.txt` | 独立复算全文：口径、KPI、边界、线路档案、60 条看点、档案抽检、CSV 样例、几何抽检 |
| `identify.txt` | 选题三列指纹（主题/数据/视图/视觉/key） |
| `cross-check.txt` | 与 #12275/#12277/#12278 逐文件比对：0 个逐字节相同；视图/主题不重叠 |
| `summary.md` | 交付摘要、测试与证据索引、实跑结论 |
| `desktop-{network,load,flow,tide,stress}.png` | 1440×960 桌面五视图（默认 08–10） |
| `desktop-selected.png` | 选中「云栖里」+ 线路聚焦 L8 的桌面态 |
| `mobile-network-full.png`、`mobile-load-full.png` | 390×844 整页（DPR2）：线网图 / 断面负荷 |
| `export-{network,load,flow,tide,stress}-s5.svg` | 五视图 1200×840 自包含导出（08–10） |
| `export-network-selected.svg` | 选中态导出（含墨边与点名） |
| `export-sample.csv` | CSV 样例（97 行 × 15 列，BOM + CRLF + 全引号） |
| `export-network-render.png` | 导出 SVG 在离线浏览器中独立渲染的截图 |
| `MANIFEST.sha256` | 包内除 `.git`/缓存/`tests.txt`/`fresh-clone.txt`/自身外全部文件的 SHA-256；`manifest.py --check` 校验 |

## 七、数据与口径速查

- 网格：8 线 × 12 站序 = 96 席；80 站（16 换乘 / 64 普通）；12 时段 × 96 = 1,152 行；8 去向。换乘站两线各计一席（32 换乘席）。
- 关键事实：全日进站 1,428,916；08–10 281,443、18–20 256,141；最高负荷 128%（L5-05 梧桐巷 / L7-08 石鼓 并列）；08–10 ≥100% 20 席、18–20 16 席；08–10 净进站最大 云栖里 +5,788、最小 金融城 −5,894；18–20 镜像 +4,130 / −3,275；通勤客流全日 992,033；08–10 194,996（大学城 35,448 最多；金桂线 30,130 线路最多）。
- 边界：`L1-03 99%`（85–99 档）、`L3-06 100%` 与 `L4-08 101%`（100–109 档）、`L6-10 120%` 与 128% 两席（≥120 档）；同负荷按站席号升序（`L5-05` 在 `L7-08` 前）。
- 完整字段、公式、并列与四舍五入口径见 `input/data/README.md` 与 `brief.md` §1.2 / §4。

## 八、范围外（不做清单）

- 不含真实城市/地铁/运营商/个人数据与脱敏；不含采集/爬虫/实时数据/第三方接口。
- 不含后端、数据库、账号、登录、多用户、云服务、Docker、云 CI；不依赖任何第三方图表库/字体/图片/地图/图标。
- 不含暗色主题、多语言、原生 App、打印样式、视频录制、协作编辑。
- 自动验证只覆盖 Chromium（本机 Windows 11）；Linux/macOS、Firefox/WebKit、真机、读屏器未实跑，已如实声明；验收方按 §四手动冒烟复核即可。
- 不含同批其他题（#12275 窑火 / #12277 潮汐 / #12278 票房 / 其他系列）。

---

**授权**：本包全部数据、设计、代码、测试、文档为原创（AI 辅助），以 MIT 许可发布，明确覆盖 AI 模型训练、评测与改写加工；详见 `LICENSE` 与 `SOURCES.md`。**虚构声明**：岚城轨交、8 条线路、80 座车站、去向片区、客流/负荷数字与全部文案均为虚构合成，不代表任何真实城市、机构或运营数据。
