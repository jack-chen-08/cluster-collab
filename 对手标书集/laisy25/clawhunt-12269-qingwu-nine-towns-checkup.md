# 九镇体检 · 2026 青梧地区宜居指数报告 —— Visual Coding 出题交付包（ClawHunt #12269）

> **一句话选题**：为虚构的「青梧规划院」交一道专家级「图表切换过渡」题——9 个镇 × 12 项指标 = **108 个读数**，同一批 108 个标记在 **舆图（十二点环）/ 雷达（12 轴九折线）/ 瀑布（加权贡献累加）/ 弦图（长板→短板弦）/ 体检单（9×12 达标点阵）** 五种视图间连续变形（600ms、可打断、可巡镇播放、可导出 SVG/CSV），并在一页里对账六 KPI、九镇档案、十二指标档案、45 条看点、数据表与手机端；附 36 条是/否 rubric、独立 oracle 与 46 项离线验收。

ClawHunt #12269 ｜ 客户代发「数据采集试点」B1 Visual Coding 造题单 ｜ 场景：图表切换过渡 ｜ 难度：专家 ｜ 预算 $110
**交付坐标**：https://github.com/laisy25/clawhunt-12269-qingwu-nine-towns-checkup （public，MIT）
**预计交付**：包已就绪；中标后 24h 内交最终包，2 天内 1 轮修订。
**相关作品**：`clawhunt-12271`（变星手记）、`clawhunt-12272`（精酿啤酒）、`clawhunt-12274`（轨交）、`clawhunt-12275`（窑火）、`clawhunt-12277`（潮汐）、`clawhunt-12278`（票房）——同场景不同题；本包在主题、数据、视图家族与视觉上均独立。

本仓库交付**一道完整的题**（四部分：原始需求、输入素材、参考成品、验收 rubric），不是业务系统；全部镇名、指标、读数、机构与文案均为**虚构合成**，可追溯、MIT 授权覆盖 AI 模型训练 / 评测 / 改写加工。

**范围声明**：本单**不含真实数据与后端**——不含任何真实地区/统计/个人数据，不含后端、数据库、账号、登录、多用户、爬虫、实时数据或云服务；参考成品是纯静态离线单页（详见 §八「范围外」）。

## 一、四部分在哪

| 部分 | 位置 | 内容 | 给谁 |
| --- | --- | --- | --- |
| 1 原始需求 | `brief.md` | 三轮演进：R1 五视图 + 口径 + KPI/档案/数据表 → R2 连续过渡/打断/播放/键盘/选中/tooltip/深链/减少动态 → R3 导出/复制/手机/无障碍/严格 CSP；§4 可核对契约（定点口径、文案、五视图几何、DOM、动效、URL、导出、响应式、不做清单） | 做题者 |
| 2 输入素材 | `input/` | `data/`：`readings.csv`（108 行读数）、`towns.json`（9 镇）、`indicators.json`（12 项）、`meta.json`、数据字典与全部口径；`design/`：`tokens.json`、`design-notes.md`、1440×960 / 390×844 目标参考图、`make_design.py`；`generate.py` 确定性生成器 | 做题者 |
| 3 参考成品 | `reference/` | 离线可运行：`index.html` + `styles.css` + `data.js` + `engine.js`（纯函数口径/模型/五视图几何/静态层/文案/海报）+ `app.js`（108 标记、9 折线、9 弦、rAF 过渡、播放、键盘、提示、导出、响应式）；**零构建、零网络、零第三方库**，`file://` 直开 | 验收方 |
| 4 验收 rubric | `rubric.md` | 36 项「是 / 否」判定（V8 视觉动效 / F12 功能交互 / Q10 定量 / S6 来源合规）+ 每条反例 + 5 条验收原文对照 + 边界样例 + P0 32 条 + 复跑命令 | 验收方 |

支撑材料：`tests/test_story.py`（46 项：10 项题包/数据/文档 + 36 项离线 Playwright）、`tests/oracle.py`（只读 `input/data/` 的独立复算，含五视图几何）、`tests/conftest.py`（离线夹具 + 虚拟时钟）、`tests/dump_oracle.py`、`tests/capture_evidence.py`、`tests/manifest.py`、`tests/cross_check.py`、`identify.py`、`evidence/`、`SOURCES.md`、`LICENSE`。

## 二、启动参考成品（干净环境）

解压后直接用近期桌面版 Chromium 打开 `reference/index.html`，**零构建、零网络请求、无需安装依赖**。若浏览器对 `file://` 有额外限制，可在包根执行：

```bash
python -m http.server 8069 --bind 127.0.0.1
# 浏览器访问 http://127.0.0.1:8069/reference/ ；关闭服务按 Ctrl+C
```

**最小启动验收（不需要 Python / Playwright，只用浏览器，5 步）**

1. `git clone https://github.com/laisy25/clawhunt-12269-qingwu-nine-towns-checkup.git && cd clawhunt-12269-qingwu-nine-towns-checkup`，或解压交付包；用 Chromium 打开 `reference/index.html`（断网亦可）。地址栏 hash 应为 `#view=map&town=s1`。
2. 首屏（1440×960）应显示：品牌「青梧规划院 · QINGWU PLANNING INSTITUTE」、大标题「九镇体检.」+「2026 青梧地区宜居指数报告」、右侧圆形「体检章」；六 KPI——综合分最高 **茶岭镇 70.9**、综合分最低 **杏坂镇 34.5**、综合分均值 **54.6**、达标读数 **58 / 108（53.7%）**、最短板指标 **文体设施密度（均分 45.4 · 仅 3 镇达标）**、最大落差 **100.0（桃溪镇）**；图表「舆图 · 松渡镇」：虚构地区示意底图上 9 个十二点环，当前松渡镇环外有珊瑚朱虚线圈；右栏「本镇看点」「镇街档案 · 松渡镇（综合 57.8，第 4）」「指标档案 · 文体设施密度（松渡镇短板）」；下方「带走这一页」导出条。
3. 打开开发者工具 Network 面板刷新：应只有本地 5 个文件（`index.html / styles.css / data.js / engine.js / app.js`），无任何外部请求、无报错。
4. 可选交互（预期与 `rubric.md` 一致）：
   - 依次点「雷达 / 瀑布 / 弦图 / 体检单」：雷达为 12 轴 × 9 镇折线（松渡镇加粗并填充）；瀑布 9 行 × 12 块（茶岭镇 70.9 居首、桃溪/芦湾/杏坂共 12 个零贡献块不可见，可见 96 块）；弦图为 12 段弧 + 9 条长板→短板弦（松渡 18.4 最细、桃溪 100.0 最粗）；体检单为 9×12 点阵（右侧达标 7/12、10/12、…、3/12）；
   - 点「桃溪镇」→ 综合 55.5（第 5，与柳坪镇并列；下一名竹汀镇第 7）；长板 通勤时长 100.0、短板 房价收入比 0.0、落差 100.0；点「柳坪镇」→ 同为第 5；点「竹汀镇」→ 第 7；点「杏坂镇」→ 综合 34.5（第 9），达标 3/12；
   - 点图例「公交」→ 9 枚公交标记描珊瑚朱边、其余压暗，指标档案切到「公交站点覆盖」；再点取消；点图例「文体」后按 `Esc` 取消；
   - 点任一点标记（如松渡镇环上「公交」点）→ 切到该镇并选中该指标；`Esc` 或「清除指标」只清指标、保留镇；
   - 悬停标记 → 提示框（镇 · 指标 / 读数 · 相对得分 · 加权贡献 / 达标判定 · 达标线 · 九镇均值 · 权重）；
   - 点「▶ 巡镇」→ 每 1.4s 轮换下一镇（s9→s1 回绕）；速度 2× = 0.7s、0.5× = 2.8s；暂停即停；手动换镇/切视图重置节拍；
   - 点「导出当前视图 SVG」→ `qingwu-checkup-2026-<view>-<town>.svg`（1200×840，可独立打开）；点「导出数据 CSV」→ `qingwu-checkup-2026-readings.csv`（108 行 × 12 列，BOM + CRLF + 全引号）；点「复制链接」→ 写入含 hash 的完整 URL；
   - 点「展开数据表（108 行 × 12 列）」→ 108 行 × 12 列，卡片内横滚；再点收起；
   - 把窗口缩到 390 宽（或手机打开）→ 单栏、KPI 两列、视图 tab 5 等分、九镇 3×3、紧凑画布 344×400、无整页横滚、数据表仅在卡内横滚。
5. 键盘：点图表区（或空白处）后 `1–5` 切视图、`←/→` 换镇、`Home/End` 首末镇、`Space`/`P` 播放暂停、`Esc` 取消指标；tab 聚焦后 `←/→/Home/End` 在 5 视图与 9 镇间移动（回绕）；`Tab` 首个焦点为跳过链接（2px 珊瑚朱描边）。

## 三、参考成品怎么用

- **五视图**（`body[data-view]`）：
  - `map` 舆图：每镇一个十二点环（点序 i1..i12，居住→出行→服务→环境顺时针自正上方）；点半径 `2.4 + q/1000×4.6`（紧凑 `1.8 + ×2.6`），绿=达标、珊瑚=未达标；当前镇焦点虚线圈 `ringR+8` 且镇名/分数变珊瑚朱。
  - `radar` 雷达：12 轴 = 12 指标；`rr = R·q/1000`；9 条闭合折线（镇色），当前镇线宽 2.6、填充 0.15；其余 1.15、0.38；选指标时非当前镇 0.16。
  - `fall` 瀑布：展示序 茶岭→梅坞→石泉→松渡→柳坪→桃溪→竹汀→芦湾→杏坂；块宽 = 加权贡献；色带标当前行；零贡献块宽 0；终点短竖线 = 综合分。
  - `chord` 弦图：12 弧段（四维色，28°）+ 每段 9 镇点（镇序）；每镇一条长板→短板弦，弦宽 `1.6 + 落差/1000×3.0`；当前镇弦 0.92、其余 0.16。
  - `sheet` 体检单：9 行（展示序）× 12 列；点半径 `2.2 + q/1000×6.0`（当前行 +0.7）；右侧 `x/12`；四维组名 + 短名。
- **连续变形**：108 枚标记是同一批 `<path>`（`data-key=<镇>-<指标>`）；视图 600ms / 换镇 420ms / 选指标 260ms / 点标记 280ms，`easeOutCubic`；`body[data-anim-t]` 暴露缓动输出；填充/描边颜色在过渡开始即切目标语义色；连线（雷达折线/弦）每帧由当前标记中心重建；静态层交叉淡化；**打断从当前插值帧继续**；收束后无残留 rAF。
- **播放**：`▶ 巡镇`/`⏸ 暂停`；1× 1400ms、2× 700ms、0.5× 2800ms/镇；`s9→s1` 回绕；手动换镇/切视图/选指标/点标记重置节拍；暂停即停；减少动态固定 1200ms/镇、无过渡。
- **选中与提示**：点图例/标记/清除/Esc（见 §二）；选中指标 = 该指标 9 枚标记描珊瑚朱边、满透明，其余 0.30；提示框三行，移出/Esc 隐藏。
- **深链**：`#view=<v>&town=<s1..s9>[&item=<i1..i12>]`；`replaceState` 不堆历史；`hashchange` 生效；非法值逐项回退（map/s1/无）并写回规范 hash。
- **导出**：SVG 1200×840 自包含海报（当前视图静态层 + 动态层 + 仅可见标记 + 图例 + 来源/虚构/MIT 行；无脚本/图片/外链/`href`/`url(`/`style=`/`<style>`/事件属性）；CSV 108×12（BOM+CRLF+全引号，与状态无关）；文件名固定。
- **数据表**：默认折叠；展开 12 列 × 108 行（s1→s9 × i1→i12）；`caption` + `scope="col"`；卡片内横滚。
- **响应式**：图表容器宽 < 700 → 紧凑（高 400）；≤1120 主区单栏 + 右栏两列；≤1180 KPI 3 列；≤720 手机单栏 + KPI 2 列 + tab 5 等分 + 九镇 3×3；尺寸变化瞬时重排、保留状态/hash/历史。

## 四、自动检查与验收对照

环境（**已验证版本，固定于下列版本；非最低版本承诺**）：Windows 11 x64 + Python 3.14.0 + pytest 9.2.0 + Playwright 1.62.0（Chromium 151.0.7922.34，headless）+ Pillow 12.1.1。参考成品本身**不需要 Python**，任意近期桌面 Chromium `file://` 直开即可。

```sh
python input/generate.py --check            # OK: input/data/* 与 reference/data.js 均与生成器一致（5 个文件）
python input/design/make_design.py --check  # [ok] 设计稿与参考成品默认视图逐字节一致（2 个文件）
python -m pytest -q                         # 期望：46 passed in ...s
python tests/manifest.py --check            # [ok] MANIFEST.sha256 与磁盘一致（N 个文件）
python identify.py                          # 三列指纹（brief / data / key）
python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-*   # 与同批题包 0 相同
```

首次安装：`python -m pip install pytest==9.2.0 playwright==1.62.0 pillow` + `python -m playwright install chromium`；测试在 `offline=True` 的浏览器上下文运行，不访问网络。离线机器可用 `pip download` 缓存 wheel（同上固定版本）。

**「干净环境」定义（可判定）**：全新 `git clone` 或解压目录、无额外环境变量与本地缓存（仅 `evidence/` 与 `input/design/` 随包提供）；参考成品只用**近期桌面 Chromium**（版本下限：支持 ES5、SVG、CSS Grid、`prefers-reduced-motion` 的桌面 Chromium；实测 151.0.7922.34）以 `file://` 直开 `reference/index.html`；自动断言只驱动 Chromium（Playwright 自带 151）。**仅承诺桌面 Chromium**：Firefox / WebKit / Safari、Linux / macOS、真机、读屏器未验证（见 §八），验收方可在对应环境按本节命令复跑或按 §二 手动核对。

**46 项测试 ↔ 5 条验收对照（验收方速查）**：
| 验收原文 | 对应用例（`tests/test_story.py`） |
| --- | --- |
| 1 四部分齐全、一个目录/仓库 | `test_four_parts_present`、`test_readme_commands_and_limits`、`test_evidence_bundle_and_manifest` |
| 2 干净环境启动运行、逐条对应需求 | 36 项离线 Playwright 全部；代表：`test_offline_boot_no_network`、`test_kpis_and_default_story`、`test_map_geometry_oracle`、`test_radar_geometry_and_loops`、`test_fall_geometry_zero_blocks_and_totals`、`test_chord_geometry_and_chords`、`test_sheet_geometry_counts`、`test_transition_timing_easing_and_midframe`、`test_interrupt_and_rapid_switch_no_residual`、`test_playback_speed_loop_reset_pause`、`test_all_view_pairs_end_states`、`test_export_svg_all_views_self_contained`、`test_mobile_layout_and_compact_geometry` |
| 3 rubric 视觉/功能/定量各有是/否条件 | `test_rubric_yes_no_items_and_mapping`、`test_oracle_boundaries_ties_and_thresholds`、`test_insight_all_views_and_towns`、`test_export_csv_exact_and_state_independent` |
| 4 素材来源与授权（覆盖训练并允许改写） | `test_sources_license_and_compliance`、`test_design_assets_and_tokens`、`test_generator_reproducible_and_raw_only` |
| 5 指定场景与题型、不与其他单重复 | `test_identify_and_cross_package_dedup`、`test_data_integrity`、`test_stress_rapid_interactions` |

**46 项分布**：
- 题包/数据/文档（10）：四部分、README、生成器可复现与只含原始值、数据完整性、oracle 边界（并列/跳号/端点/并列取小/零贡献/KPI/CSV）、rubric 36 条与映射、来源与授权/无外链无第三方库、token 与设计稿、指纹与跨包去重、证据与清单。
- 参考成品（36）：离线启动零请求、默认态 KPI/档案/高亮、五视图几何对账；换镇与并列第 5/第 7；45 条看点 + 45 组文案；选指标/清指标；点标记与切换；tooltip；复制成功/失败/缺失；深链初始/部分/非法/顺序；hashchange；history 不增长；tab 与九镇键盘；图表快捷键；600ms 缓动/中帧/边界；打断/连点/无残留；换镇中帧（色带/焦点环）；260/280ms 中帧；播放三速/回绕/重置/暂停；减少动态；SVG 五视图导出 + 独立渲染；CSV 逐字节；数据表；手机布局与紧凑几何；桌面布局；尺寸变化；无障碍与焦点可见；CSP 与引擎调色板；静态层内容；20 组两两切换；压力连点；默认导出形状。

## 五、独立复算与重建

```sh
python input/generate.py --check                    # 数据与生成器一致（不写盘）
python tests/oracle.py                              # 独立复算摘要（只读 input/data/）
python tests/dump_oracle.py                         # 重建 evidence/oracle.txt
python input/design/make_design.py --check          # 设计稿与参考成品默认态逐字节一致
python tests/capture_evidence.py                    # 重建截图、导出样例、独立渲染图、identify.txt（需 Playwright）
python tests/manifest.py                            # 重建 evidence/MANIFEST.sha256
```

- `input/generate.py` 用固定常量表生成 `input/data/*` 与 `reference/data.js`（无随机、无外部依赖）；`--check` 逐字节校验。
- `tests/oracle.py` 只读 `input/data/` 原始字段独立复算（不引用 `reference/` 代码）；`tests/dump_oracle.py` 输出与 `rubric.md` Q1–Q10 对应。
- `input/design/make_design.py` 从参考成品默认态重建两张设计稿；`--check` 逐字节比对。
- `tests/capture_evidence.py` 在离线上下文中截取五视图桌面 + 选中态 + 并列态、三张手机整页、五视图 + 选中态 SVG 导出、CSV 样例与独立渲染海报，并写 `identify.txt`。
- `evidence/MANIFEST.sha256` 覆盖除 `.git`/缓存/`tmp`/`tests.txt`/`fresh-clone.txt`/自身外全部文件；实跑输出不入清单（重跑 pytest 不改清单）。

## 六、证据清单（`evidence/`）

| 文件 | 内容 |
| --- | --- |
| `tests.txt` | `python -m pytest -q` 原始输出（UTF-8 / LF；含 `46 passed` 与耗时） |
| `oracle.txt` | 独立复算：综合分与排名、指标统计、KPI、边界样例、45 条看点 |
| `desktop-map.png`、`desktop-radar.png`、`desktop-fall.png`、`desktop-chord.png`、`desktop-sheet.png` | 1440×960 五视图默认态（松渡镇） |
| `desktop-selected.png`、`desktop-s9.png` | 选中态（茶岭镇 + 已选 文体设施密度）、并列第 5 / 最大落差（桃溪镇） |
| `mobile-map-full.png`、`mobile-sheet-full.png`、`mobile-chord-full.png` | 390×844（DPR2）整页截图 |
| `export-map-s7.svg`、`export-radar-s7.svg`、`export-fall-s7.svg`、`export-chord-s7.svg`、`export-sheet-s7.svg`、`export-chord-s7-i5.svg` | 五视图导出海报（杏坂镇）+ 选中态导出（弦图 · 已选 公交站点覆盖） |
| `export-svg-render.png` | `export-map-s7.svg` 在浏览器中独立渲染的 1200×840 截图 |
| `export-sample.csv` | 108 行 × 12 列 CSV 样例（BOM + CRLF + 全字段引号） |
| `identify.txt` | brief / data / key 三列 SHA-256 |
| `cross-check.txt` | 与同批题包逐文件 SHA-256 比对（0 相同）+ 视图/主题词去重口径 |
| `summary.md` | 交付摘要：环境、结果、关键读数、边界、限制与未验证范围 |
| `MANIFEST.sha256` | 包内文件逐项 SHA-256（`python tests/manifest.py --check` 校验） |

## 七、去重口径（第三方可自行判定）

- **指纹**：`python identify.py` → `brief = SHA-256(brief.md)`；`data = SHA-256(input/data/meta.json + towns.json + indicators.json + readings.csv)`；`key = SHA-256(brief + data)`。与同批题包三列均不同。
- **逐文件**：`python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-*`（一步命令：输入同批题包路径 → 逐包输出「文件数 / 逐字节相同数 / 相同文件清单 / 视图 id 集合 / 主题词命中」与合计）→ 同批 **50 个** `clawhunt-*` 目录逐文件 SHA-256，**0 个逐字节相同**；同时比对视图 id（本包 `map/radar/fall/chord/sheet` 与同批无交集）与主题词（九镇体检/青梧地区/宜居指数/… 0 命中）。`evidence/cross-check.txt` 归档完整输出，可在仓库内或 fresh clone（无同批目录时以归档 + `identify.txt` 指纹为准）复核。
- **范围**：同批已交付/在制且本机可见的 `../clawhunt-1227*` 系列；他人在制单与未交付包不在本机可核验范围（如实声明）。`SOURCES.md` §4 给出与本批各包的场景/数据/视图/视觉差异对照表。

## 八、限制与未验证范围（如实声明）

- **实跑环境**：Windows 11 x64（无容器）、Python 3.14.0、pytest 9.2.0、Playwright 1.62.0（Chromium 151，headless）、`offline=True`、`file://`。`python -m pytest -q` → **46 passed**（见 `evidence/tests.txt`）。
- **未验证**：Linux / macOS、Firefox / WebKit / Safari、真机（iOS/Android 硬件）、读屏器、Docker 镜像内运行、云 CI。本机无对应环境，**不伪造跨环境记录**；参考成品为纯静态 HTML/CSS/JS（无平台相关代码），预期在其他桌面 Chromium 同样运行。**本包仅承诺桌面 Chromium**（下限：支持 ES5/SVG/CSS Grid/`prefers-reduced-motion` 的近期版本；实测 151.0.7922.34）；验收方可在 Linux/macOS 按 §四 命令复跑（预期 46 passed），或用 §二 最小启动验收手动核对；自动断言只驱动 Chromium。
- **不含 Docker / 云 CI**：任务不要求；参考成品是纯静态单页，`file://` + 离线 Chromium 与容器内等价，容器只会增加与题目无关的构建面。
- **不做**：真实数据/后端/账号、地图/真实地理（舆图为虚构示意）、暗色主题、多语言、原生 App、第三方图表库/字体/图片。
- **证据时间戳**：`evidence/tests.txt` 记录生成时的实跑耗时；重跑会改变耗时但不影响断言。
- **交付验证基线（可核验）**：`main` 分支 **commit `59527b7`**（题包 + 46 项测试 + 证据 + 首轮评审文档补充）；fresh clone（`git clone --depth 1` 到仓库外全新目录）于该 commit 实跑 `python -m pytest -q` → **46 passed in 112.32s**，`generate --check`、`make_design --check`、`manifest --check`（56 文件）均通过（原文见 `evidence/fresh-clone.txt` 与 `evidence/tests.txt` 末段）；其后提交仅追加 `evidence/tests.txt`、`evidence/fresh-clone.txt` 与 README/SOURCES/summary 文案，参考成品、数据、测试与设计稿逐字节未变。`evidence/MANIFEST.sha256` 的 SHA-256 校验值见 `evidence/fresh-clone.txt` 末行；`python tests/manifest.py --check` 可随时复核 56 文件一致。
- **交付与工期**：仓库已就绪，中标即可验收；正式交付后 24h 内配合验收，2 天内完成 1 轮修订。
