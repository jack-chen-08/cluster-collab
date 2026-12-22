# 浮沫志 · 2026 澄川精酿啤酒节 —— Visual Coding 出题交付包（ClawHunt #12272）

> **一句话选题**：为虚构的「浮沫 FLOAT & FOAM」交一道专家级「图表切换过渡」题——8 家虚构酒厂 × 12 个月 = **96 款月度限定酒**，同一批 **96 枚六边形令牌**在**酒单墙（六边形华夫格）/ 色阶带（按 SRM 升序的排序色带）/ 配方三角（三元图）/ 六轴场（平行坐标，六边形展开为六顶点折线）/ 盲评场（六风格蜂群）**五种视图间连续变形（600ms，可打断、可播放一年、可导出），并在一页里对账六 KPI、12 个月酒单、酒厂/酒款档案、数据表与 SVG/CSV 导出；附 **46 条是/否 rubric**（V8/F21/Q10/S7）、独立 oracle 与 **47 项离线验收**。
>
> ClawHunt #12272 ｜ 客户代发「数据采集试点」B1 Visual Coding 造题单 ｜ 场景：图表切换过渡 ｜ 难度：专家 ｜ 预算 $110
> **交付坐标**：https://github.com/laisy25/clawhunt-12272-fumozhi-beer-festival （public，MIT）
> **预计交付**：包已就绪；中标后 24h 内交最终包，2 天内含 1 轮修订。
> **相关作品**：`clawhunt-12274`（轨交线网五视图）、`clawhunt-12275`（柴窑五视图）、`clawhunt-12277`（潮汐五视图）、`clawhunt-12278`（票房五视图）、`clawhunt-11679`（SVG 数据动画）。

本仓库交付**一道完整的题**（四部分：原始需求、输入素材、参考成品、验收 rubric），不是业务系统；全部酒厂、酒款、评分、票数、配方、主理人与文案均为**虚构合成**，可追溯、MIT 授权覆盖 AI 模型训练 / 评测 / 改写加工。

**范围声明**：本单**不含真实数据与后端**——不含任何真实酒厂/品牌/生产数据，不含后端、数据库、账号、登录、多用户、爬虫、实时数据或云服务；参考成品是纯静态离线单页（详见 §六「范围外」）。

## 一、四部分在哪

| 部分 | 位置 | 内容 | 给谁 |
| --- | --- | --- | --- |
| 1 原始需求 | `brief.md` | R1 五视图 + 口径 + 六 KPI / 酒单 / 档案 / 数据表 → R2 连续变形 / 打断 / 播放 / 键盘 / 选中 / tooltip / 深链 / 减少动态 → R3 导出 / 复制 / 手机 / 无障碍 / 严格 CSP；§4 可自动核对的契约（DOM、几何常量、动效、文案、导出、响应式、不做清单） | 做题者 |
| 2 输入素材 | `input/` | `data/`：`beers.csv`（96 行 × 16 列原始字段）、`breweries.json`（8 家虚构酒厂）、`meta.json`、数据字典与全部口径；`design/`：`tokens.json`、`design-notes.md`、1440×960 / 390×844 目标参考图、`make_design.py`；`generate.py` 确定性生成器 | 做题者 |
| 3 参考成品 | `reference/` | 离线可运行：`index.html` + `styles.css` + `data.js` + `engine.js`（纯函数口径/几何/看点/CSV）+ `app.js`（96 令牌、rAF 变形、播放、键盘、tooltip、深链、导出、响应式）；**零构建、零网络、零第三方库**，`file://` 直开 | 验收方 |
| 4 验收 rubric | `rubric.md` | **46 条「是 / 否」**判定（V8 视觉动效 / F21 功能交互 / Q10 定量结果 / S7 来源合规）+ 每条反例 + 5 条验收原文对照 + 12 组边界样例 + P0 达标线 + 复核方式 | 验收方 |

支撑材料：`tests/test_story.py`（47 项：12 项题包/数据/文档 + 35 项离线 Playwright）、`tests/oracle.py`（只读原始数据的独立复算：60 条看点、CSV、数据表、五视图几何含错层）、`tests/conftest.py`（离线夹具 + 虚拟时钟）、`tests/dump_oracle.py`、`tests/capture_evidence.py`、`tests/manifest.py`、`tests/cross_check.py`、`identify.py`、`evidence/`、`SOURCES.md`、`LICENSE`。

## 二、启动参考成品（干净环境）

解压后直接用近期桌面版 Chromium 打开 `reference/index.html`，**零构建、零网络请求、无需安装依赖**。若浏览器对 `file://` 有额外限制，可在包根执行：

```bash
python -m http.server 8048 --bind 127.0.0.1
# 浏览器访问 http://127.0.0.1:8048/reference/ ；关闭服务按 Ctrl+C
```

**最小启动验收（不需要 Python / Playwright，只用浏览器）**

1. `git clone https://github.com/laisy25/clawhunt-12272-fumozhi-beer-festival.git && cd clawhunt-12272-fumozhi-beer-festival`，或解压交付包；用 Chromium 打开 `reference/index.html`（断网亦可）；地址栏应为 `file://.../reference/index.html`，hash 应为 `#view=menu&month=1`。
2. 首屏（1440×960）应显示：暖米黄纸本 + 琥珀色品牌圆标「沫」+ 顶栏「浮沫 FLOAT & FOAM / 澄川精酿啤酒节 · 年度酒单档案」；大标题「浮沫志.」；六个 KPI——年度总品鉴票 **124,200** 票（8 家酒厂 · 96 款月度限定）、加权盲评均分 **89.9**、年度最高分 **96.8**（白夜·极夜）、年度票王 **2,460** 票（泡沫公社·晨雾）、年度最苦 **96** IBU（苦昼·铁锚、松针·松脂 并列）、年度最烈 **11.6** %vol（苦昼·黑潮）；图表为「酒单墙 · 一月」：8 行 × 12 列六边形杯垫（行：泡沫公社→半醒；列：1月→12月；一月列有浅琥珀色带；泡沫公社 12 月「小满」为深棕色、苦昼 4 月「黑潮」最深）；右侧「本月看点」为「一月酒单：8 款新酒，合计 11,880 票，均分 89.0；票王 泡沫公社·晨雾（2,460 票）；评分最高 泡沫公社·晨雾、野渡·渡口（各 91.8 分）；最苦 苦昼·苦丁（72 IBU）。」；「本月酒单 · 一月」8 行（1 晨雾 2,460 / 2 月光 1,620 / 3 苦丁 1,520 / 3 渡口 1,520 / 5 松塔 1,480 / 6 青穗 1,280 / 7 初雪 1,120 / 8 早安 880）；「酒厂档案」默认显示年度票王酒厂 山雀酿造（18,180 票 · 第 1；均分 91.0；最高分 95.6 · 云雾；票王 云雾（1,980 票）；风格构成 小麦 4 · 酸啤 5 · 赛松 3）。
3. 打开开发者工具 Network 面板刷新：应只有本地 5 个文件（index.html / styles.css / data.js / engine.js / app.js），无任何外部请求、无报错。
4. 可选交互（预期与 `rubric.md` 一致）：
   - 依次点「色阶带 / 配方三角 / 六轴场 / 盲评场」：色阶带为 4 行 × 24 款的排序色带（第 1 行 SRM 3–5、第 2 行 6–7、第 3 行 7–9、第 4 行 9–66；分界线「SRM 9 琥珀 / SRM 21 红棕 / SRM 41 墨黑」）；配方三角三顶点「麦芽 100% / 酒花 100% / 辅料 100%」，8 家酒厂沿三边聚成簇；六轴场 6 根轴（酒精度/苦度/色度/原麦汁/盲评分/品鉴票），当月 8 条高亮折线；盲评场 6 行蜂群（IPA × 12 款 均分 91.0、世涛 × 13 款 90.1、小麦 × 21 款 88.3、拉格 × 14 款 86.8、酸啤 × 16 款 89.9、赛松 × 20 款 89.8；虚线「年度加权均分 89.9」）。
   - 点「18–20」不适用；点「八月」→ 酒单墙色带移到 8 月，看点变为「八月酒单：8 款新酒，合计 12,160 票，均分 91.0；票王 白夜·极夜（2,140 票）；评分最高 白夜·极夜（96.8 分）；最苦 苦昼·重炮（88 IBU）。」。
   - 点令牌「苦昼·黑潮」（酒单墙 4 月列 / 苦昼行）→ 选中该款并定位到四月，右侧酒款档案显示 11.6%vol / 72 IBU / SRM 66 / 24.6°P / 盲评分 91.2 / ¥62 / 1,680 票 / 当月票数第 2、盲评第 3 / 配方 麦芽 50% · 酒花 42% · 辅料 8%（麦芽占比最高 50%）；`Esc` 或再点一次取消。
   - 点图例「苦昼」→ 本厂 12 款高亮、其余压暗；再点取消；点「本月酒单」任意行选款。
   - 点「▶ 播放一年」→ 12→1 循环；速度 1×/2×/0.5×；点「导出当前视图 SVG」→ `fumo-2026-<view>-m<month>.svg`（1200×840，可独立打开）；点「导出数据 CSV」→ `fumo-2026-beers.csv`（97 行 × 16 列，BOM + CRLF + 全引号）；点「复制链接」→ 写入含 hash 的 URL。
   - 缩到 390 宽（或手机打开）→ 单栏、KPI 2 列、图表紧凑 340×430、月份 6×2、tab 5 等分、图例换行、表格卡内横滚、无整页横滚。
5. 键盘：点页面空白或标题后 `1–5` 切视图、`←/→` 换月、`Space`/`P` 播放、`Esc` 清除；tab 聚焦后 `←/→/Home/End` 在 5 视图间移动；月份聚焦后 `←/→/Home/End` 在 12 个月间移动。

## 三、参考成品怎么用

- **五视图（`data-view`）**：
  - `menu` 酒单墙：8 行（酒厂 b1→b8）× 12 列（1→12 月）；六边形半径 5.4–10.0（紧凑 4.2–6.9）∝ 盲评分（78.4→96.8）；填充 = SRM 10 档酒色；描边 = 酒厂色；当月列带 `#month-band`；行标签 8 + 月标签 12 + 说明 1 + 7 条行分隔线。
  - `spectrum` 色阶带：96 款按 `(SRM↑, 票数↓, 编号↑)` 排成 4 行 × 24；软底色块 96 个；色区分界 3 条；行左标 `SRM 起–止` 与 `第 a–b 名`；半径 6.2–8.8（紧凑 4.0–5.2）∝ 品鉴票；当月 8 款满透明、其余 0.34；桌面无重叠。
  - `recipe` 配方三角：A=(0.19W,372)/B=(0.81W,372)/C=(W/2,56)（紧凑 46/W−46/68）；重心坐标；3 外框 + 12 网格；三组 20/40/60/80 刻度与轴题注；半径 3.8–5.4（紧凑 2.6–3.4）；允许局部重叠、选中置顶；当月 8 款满透明、其余 0.34。
  - `axes` 六轴场：6 轴（酒精度 3–12 / 苦度 0–100 / 色度 0–70 / 原麦汁 8–26 / 盲评分 76–100 / 品鉴票 0–2,600）；每款 = 6 顶点折线；当月 8 条 0.95/2.2、其余 0.16/1.4；透明命中线 96 条仅本视图启用。
  - `blind` 盲评场：6 行（IPA/世涛/小麦/拉格/酸啤/赛松）× x=盲评分（76–100）；行内贪心错层（桌面 5 层 0,±11,±22、间隙 1.8；紧凑 0,±9,±18、间隙 0.8）；半径 4.2–5.0（紧凑 3.2–4.0）∝ 品鉴票；参考虚线 89.9；桌面 96 枚两两不重叠。
- **连续变形**：96 枚令牌 = 96 个 `<path data-testid="mark">`；视图 600ms / 月 420ms / 仅选中 260ms，`easeOutCubic`；六边形 ↔ 六轴折线时 6 个顶点直接插值、`fill-opacity` 1↔0、路径闭合/开折线切换；`body[data-anim-t]` 暴露缓动进度；打断从当前帧继续；收束后无残留 rAF。
- **播放**：1× 1500ms / 2× 750ms / 0.5× 3000ms 每月；12→1 循环；手动改月/切视图/选中重置节拍；暂停即停；减少动态 1200ms/月、切换 0ms。
- **选中与聚焦**：点令牌 = 选款 + 定位发布月 + 聚焦酒厂；再点取消（保留月）；图例选中/取消酒厂；Esc 清除；选中款 `opacity 1`、其余 `0.15`（选厂：本厂 1、其余 0.18）；令牌线宽 2.8 / 六轴 3.2（选厂六轴 2.6）；选中令牌置顶。
- **tooltip**：悬停令牌/六轴命中线显示 12 项（酒厂·酒款、风格、月份、英文厂名、ABV、IBU、SRM、OG、盲评分、价格、品鉴票、配方）。
- **深链**：`#view=<v>&month=<1-12>[&brewery=<b1..b8>][&beer=<B1-01..B8-12>]`；`beer` 自动决定 `brewery`；非法逐项回退并写回规范；`replaceState` 不堆历史；`hashchange` 生效。
- **导出**：SVG 1200×840 自包含海报（当前视图静态层 + 色带 + 96 令牌 + 8 厂图例 + 标题/来源/MIT；只含 `svg/title/desc/g/rect/line/text/path`，无脚本/图片/外链/`url(`/`style=`）；CSV 97 行 × 16 列（BOM + CRLF + 全引号，与状态无关）；文件名 `fumo-2026-<view>-m<month>.svg` / `fumo-2026-beers.csv`。
- **数据表**：默认折叠；展开 13 列 × 96 行（b1→b8 × 月 1→12）；手机卡内横滚。
- **响应式**：`<700` 紧凑（H=430）；`≤1000` 单栏；`>1000` 两栏（图表 + 320 侧栏）；`≤720` 手机单栏/KPI 2 列/月份 6×2/tab 5 等分；`≤1180` KPI 3 列；尺寸变化保留状态与 hash、瞬时重排。

## 四、验收对照（ClawHunt #12272 五条）

| # | 验收原文 | 交付物 / 证据 | 主要用例 |
| --- | --- | --- | --- |
| 1 | 一道完整的「图表切换过渡·Visual Coding SVG 与动画·专家」题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库 | `brief.md` + `input/` + `reference/` + `rubric.md`；README；`evidence/MANIFEST.sha256` | `test_four_parts_present`、`test_data_reproducible_from_generator`、`test_evidence_bundle` |
| 2 | 参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准 | 离线成品 + `evidence/tests.txt`（47 passed）+ 6 张桌面截图 + 2 张手机整页 + 6 份导出 SVG + CSV + `oracle.txt` | `test_offline_boot_no_network`、`test_default_state_and_kpis`、五视图几何 5 项、`test_transition_*`、`test_export_*`、`test_mobile_layout_and_touch` |
| 3 | rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件 | `rubric.md` 46 条（V8/F21/Q10/S7）+ 每条反例 + 验收原文对照 + 12 组边界 + P0 达标线 | `test_rubric_has_yes_no_items_in_three_families_and_test_mapping`、`test_oracle_extremes_ties_and_recipe_sum`、`test_oracle_formats_and_kpis` |
| 4 | 附素材来源与授权说明（覆盖训练并允许改写） | `SOURCES.md`（逐文件 → 生成脚本 → 授权映射）、`LICENSE`（MIT + 训练/评测/改写附加说明）；全部原创虚构 | `test_sources_license_and_compliance`、`test_design_assets_and_tokens` |
| 5 | 属指定场景与题型，不与其他单重复 | 图表切换过渡 + SVG/动画；`evidence/cross-check.txt`：与同批 5 包逐文件 0 相同、视图交集空、18 主题词 0 命中 | `test_identify_and_dedup`、`test_data_integrity_and_months` |

**47 项用例 ↔ 五条验收**：题包/数据/文档 12 项（对应 1/3/4/5）；离线 Playwright 35 项（对应 2：离线启动 1、五视图几何 5、选中/图例/酒单/提示/键盘/月份 6、过渡/变形/打断/全组合 5、减少动态/播放 2、深链/hashchange/复制 3、导出 SVG/CSV/表格 4、选中高亮/六轴点击/静态淡入 3、手机/桌面/无障碍/重排 4、数据与文档 2）。

**需求条目 → 成品位置 → 用例（R1–R3 落点）**：R1 口径/五视图/KPI·酒单·档案·数据表 → `engine.js` + `app.js` → `test_default_state_and_kpis`、五视图几何、`test_month_list_and_brewery_profiles`、`test_data_table_matches_oracle`、`test_oracle_*`；R2 变形/打断/播放/选中/提示/键盘/深链 → `app.js` → `test_transition_*`、`test_play_pause_speed_and_loop`、`test_mark_click_*`、`test_tooltip_*`、`test_keyboard_*`、`test_hash_*`、`test_selection_highlight_all_views`；R3 导出/复制/手机/无障碍/CSP → `app.js` + `styles.css` + `index.html` → `test_export_*`、`test_copy_link_and_fallback`、`test_mobile_layout_and_touch`、`test_accessibility_contract`、`test_offline_boot_no_network`。

**可交付水准的量化阈值（已由用例断言）**：首屏 `chart.bottom ≤ 960`、`wrapW 850–950`、KPI 6 列、`scrollWidth == 1440`；过渡 600/420/260ms、150ms 进度 0.42–0.75、450ms > 0.88、520ms 仍动、620ms 收束、收束后 600ms 几何不变；打断首帧位移 < 全程 25%；五视图逐标记几何误差 ≤ 0.02px（桌面 / 紧凑 / 导出三档）；酒单墙/色阶带/盲评场桌面令牌两两不重叠（间距 ≥ r₁+r₂−0.05）；CSV 逐字节 0 误差；SVG 96 标记、禁用内容 0、bbox > 1100×700；手机 `scrollWidth == 390`、`svgW 300–360`、`svgH == 430`。**未测**：真实渲染耗时/帧率基准（不编造数字；以「首屏完整可见 + 零外部请求 + 离线加载 + 零报错」的可判定条件替代）。

**跨环境说明**：自动断言仅在 Windows 11 + Chromium 151 实跑；Linux/macOS、Firefox/WebKit、真机未跑（见 §六与 `SOURCES.md` §6）。参考成品无平台相关代码；验收方可在其他近期桌面 Chromium 按 §二 手动最小验收，或按 §七 冒烟。

## 五、自动检查与证据

```bash
# 0) 环境（干净环境；本机实跑：Windows 11 x64 + Python 3.14.0 + pytest 9.2.0 + Playwright 1.62.0 + Chromium 151）
python -m pip install pytest==9.2.0 playwright==1.62.0 pillow
python -m playwright install chromium

# 1) 数据 / 设计 / 清单复跑（包根）
python input/generate.py --check          # OK: 4 个文件一致；beers.csv sha256 = 34d41913…
python input/design/make_design.py --check # [ok] 设计稿与参考成品默认视图逐字节一致（2 个文件）
python tests/manifest.py --check           # [ok] MANIFEST.sha256 与磁盘一致（NN 个文件）

# 2) 自动验收（离线 file://；无需网络/Docker/云 CI）
python -m pytest -q                        # 期望：47 passed（约 2–3 分钟）
python tests/dump_oracle.py                # 重建 evidence/oracle.txt
python tests/cross_check.py --out evidence/cross-check.txt  # 去重复核：0 个相同 / 视图交集空 / 0 个出现
python identify.py                         # brief / data / key 三列 SHA-256
```

**一步判定**：`python run_all.py`（数据复现 → 设计稿复现 → 清单校验 → 指纹 → 批内去重 → 47 项离线验收，约 2–3 分钟；`--skip-pytest` 只跑前 5 步数秒）。等价基础命令：`python input/generate.py --check && python input/design/make_design.py --check && python tests/manifest.py --check && python -m pytest -q` → 末四行应为 `OK`/`[ok]`/`[ok]`/`47 passed`（详见 `evidence/repro.txt`）。

**实跑环境（仅此，不放大）**：Windows 11 + Python 3.14.0 + pytest 9.2.0 + Playwright 1.62.0 + Chromium 151（headless，`offline=True`，`file://`）→ **47 passed**；fresh clone（`git clone` 后按 §五 命令）→ **47 passed**（`evidence/fresh-clone.txt`）。Linux / macOS、Firefox / WebKit、真机未验证。

**证据包（`evidence/`）**：`tests.txt`（完整 pytest 原始输出 + fresh clone 输出）、`fresh-clone.txt`、`repro.txt`（一键复跑与预期）、`oracle.txt`（年度/月度/酒厂读数 + 60 条看点 + 边界样例）、`identify.txt`、`cross-check.txt`、`summary.md`、`MANIFEST.sha256`、6 张 1440×960 桌面截图（menu/spectrum/recipe/axes/blind/selected）、2 张 390×844@2x 手机整页（menu/blind）、6 份 1200×840 导出 SVG（五视图 + 六轴选中）、`export-sample.csv`。

**去重复核（第三方可自行判定）**：`python identify.py` 输出 brief/data/key 三列指纹；一条命令 `python tests/cross_check.py` 对同批已交付 `clawhunt-12274 / 12275 / 12277 / 12278 / 11679` 逐文件 SHA-256（同哈希才计相同）+ 视图标签集合 + 18 个主题专属词，输出「逐文件 0 个相同、视图交集空、0 个主题词命中、结论：不重复」；`evidence/cross-check.txt` 为实跑记录。范围边界：**平台侧全量查重由平台执行**；本包只做本机可核验的同批 5 包逐文件比对 + 可迁移指纹（`identify.py [其他题包路径]` 可对任意同结构包核对，命中即退出 1）；**不含**他人在制单、在投未交付包与更早系列。仓库外 fresh clone 无同批目录时，`tests/cross_check.py` 回退读取 `evidence/cross-check.txt`。**与同批题包的差异对照**：

| 题包 | 场景 / 数据 | 五视图家族 | 视觉 | 标记数 |
| --- | --- | --- | --- | --- |
| #12274 | 岚城轨交 8 线 × 12 站序（96 站席） | 线网图 / 断面负荷 / 通勤冲积 / 潮汐差 / 满载榜 | 墨黑 + 信号黄站牌 | 96 |
| #12275 | 青岚八窑 × 12 窑次（96 窑火） | 窑膛 / 窑火 / 窑期 / 窑温 / 成色 | 瓷白 + 钴蓝 + 朱砂 | 96 |
| #12277 | 鹭湾 6 站 × 12 月（72 潮差） | 年轮 / 潮线 / 潮历 / 潮位 / 温潮 | 海图手账 | 72 |
| #12278 | 8 部影片 × 7 天（56 票房） | 日榜 / 走势 / 份额 / 价座 / 名次 | 暗夜影院 + 金 | 56 |
| #11679 | 2026 日落数据动画（非切换题） | 单动画 | 日落 | — |
| **#12272（本包）** | **澄川精酿 8 厂 × 12 月（96 款月度限定）** | **酒单墙 / 色阶带 / 配方三角 / 六轴场 / 盲评场** | **米黄纸本 + 琥珀 + 酒标** | **96** |

**清单负向自检**：`evidence/manifest-negative.txt` —— 在仓库外副本篡改 `reference/engine.js` 后 `python tests/manifest.py --check` 返回 `[fail] MANIFEST 与磁盘不一致：缺 0、多 0、变 1` 并 `exit 1`，证明清单校验不是空跑通过。

## 六、范围外与限制

**不含**：真实酒厂/品牌/生产数据与脱敏；爬虫与实时数据；后端、数据库、账号、登录、多用户、接口；Docker、云 CI、容器镜像；第三方图表库/字体/图片/图标/CDN；暗色主题、多语言、音效、3D、原生 App；同批其他题；Linux/macOS/Firefox/WebKit/真机适配与实跑记录。

**如实声明**：本机为 Windows 11 + Chromium 151；未跑 Linux/macOS、Firefox/WebKit、真机与读屏器；未做真实性能基准（首屏耗时/帧率）；不提供 Docker/CI 记录（纯静态离线单页，容器内跑与本机 `file://` 等价，容器只增加与题目无关的构建面）。全部轮次、字数与读数以仓库内文件为准。

## 七、跨环境最小冒烟（Linux/macOS 或 Firefox/WebKit，验收方可选手动）

1. 任意近期桌面 Chromium 打开 `reference/index.html`（断网）；确认标题「浮沫志 · 2026 澄川精酿啤酒节」、6 KPI（124,200 / 89.9 / 96.8 / 2,460 / 96 / 11.6）、图表「酒单墙 · 一月」、96 枚令牌、8 图例、12 月份按钮。
2. DevTools Network 刷新：仅 5 个本地文件、零外部请求、零报错。
3. 依次切 5 个视图：均应显示对应图形语言（六边形网格 / 排序色带 / 三元三角 / 平行坐标 / 蜂群），无控制台错误；点令牌可选、Esc 可清；导出 SVG 可独立打开；导出 CSV 首行 16 列、97 行。
4. 若需自动化：安装 Python 3.14 + pytest 9.2.0 + Playwright 1.62.0 + Chromium 后 `python -m pytest -q`，期望 47 passed（非 Chromium 引擎不在自动断言范围）。

## 八、工期与修改边界（与方案一致）

- **工期**：包已就绪；中标后 24h 内交最终包，2 天内含 1 轮修订。
- **修改边界**：验收后 1 轮内、属本 brief 范围的缺陷免费返工；新增轮次、换主题/数据域、加视图/导出格式/后端按 0.15 人日/项（$5.70 净价）另计；已交付不二次收费。
