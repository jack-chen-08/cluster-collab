# 青芦竞渡 · 2026 青芦江龙舟公开赛分段志（ClawHunt #12265 · B1 Visual Coding「图表切换过渡」· 困难）

> 一道**完整的 Visual Coding 出题包**：给做题者一份真实委托（原始需求）+ 输入素材 + 视觉设计稿；给验收方一份可离线运行的参考成品 + 36 条是/否 rubric + 37 项自动验收 + 证据。
> 一句话：**九支虚构龙舟队 × 十二个计时点 = 108 个分段读数；同一批标记在「河道 / 分段 / 配速 / 追逐 / 总榜」五视图间连续变形（600ms、可打断、可逐段回放、可导出 SVG/CSV），每一段用时、名次与罚时都能在页面、档案、数据表与独立 oracle 之间拆开对账。**
> 题材避让：与同批的票房 / 潮汐 / 窑火 / 轨交 / 精酿啤酒节 / 天文台变星 / 城镇宜居指数 / 风电场 / 声景 / 雪道均不同（见 `evidence/cross-check.txt`：55 个同批包逐文件 0 相同、视图 id 与主题词 0 命中）。

## 一、这是什么（题包四部分地图）

| 部分 | 位置 | 内容 |
| --- | --- | --- |
| ① 原始需求 | `brief.md` | 虚构委托方「青芦江龙舟协会 · 竞渡志编辑部」；三轮演进 R1 静态五视图 → R2 动效交互 → R3 发布收口；§4 验收契约（口径 / 文案 / 几何 / 海报 / CSV / 边界） |
| ② 输入素材 | `input/` | `data/`：108 个原始读数（`splits.csv`，4 列）+ 队伍 / 赛段 / 规则 / 视图元数据 + 数据字典；`design/`：`tokens.json`、`design-notes.md`、两张设计稿（1440×960 / 390×844）、`make_design.py` |
| ③ 参考成品 | `reference/` | `index.html + styles.css + data.js + engine.js + app.js`（5 个本地文件，零构建、零外链、零第三方库，`file://` 直开）；运行与交互见 §二–§三 |
| ④ 验收 rubric | `rubric.md` | 36 条：视觉 V1–V8、功能 F1–F12、定量 Q1–Q10、来源 S1–S6；每条「是 / 否」判定 + 证据 + 反例；含 11 条注入式反例抽检与五条验收对照 |

**验收方**另持：`tests/`（独立 oracle `oracle.py` + 37 项 pytest）、`evidence/`（实跑、截图、导出、指纹、跨包去重、清单）。**做题者**只拿 `brief.md` + `input/`（+ 可选 README §二/§三 的启动说明），不需要看 `reference/`。

**交付坐标**：仓库 `https://github.com/laisy25/clawhunt-12265-qinglu-regatta`（public，MIT；最终 commit 与克隆复核见 `evidence/fresh-clone.txt`）。**一句话选题**：为虚构的「青芦江龙舟协会」交一道困难档「图表切换过渡」题——9 队 × 12 段、108 个标记在河道散点 / 分段桨条 / 配速折线 / 追逐名次 / 总榜堆叠加罚时五视图间连续变形，一页对账六 KPI、九队档案、十二段档案、45 条看点、108×13 数据表与 CSV，附 36 条 rubric、独立 oracle 与 37 项离线验收。

## 二、怎么跑

**运行参考成品（零依赖、离线）**：用桌面 Chromium 直接打开 `reference/index.html`（`file://` 即可，不需要服务器 / 构建 / 安装）。默认态 = 河道 · 赤鳞 · 第 12 段。

**开发 / 验收环境**（本机实跑）：Windows 11 + Chromium 151.0.7922.34 + Python 3.14.0 + pytest 9.2.0 + Playwright 1.62.0；**仅承诺桌面 Chromium**（`file://`），详见 §八。

**复跑验收（包根）**：

```bash
python input/generate.py --check            # 数据与 reference/data.js 逐字节复现（6 个文件）
python input/design/make_design.py --check  # 两张设计稿与参考成品默认态逐字节一致（2 个文件）
python -m pytest -q                         # 37 项自动验收（离线 Playwright + 独立 oracle）
python tests/manifest.py --check            # 交付清单（确定性文件）校验
python tests/oracle.py --evidence           # 重新生成 evidence/oracle.txt（独立复算全部口径与边界）
python tests/capture_evidence.py            # 重新采集截图 / 导出 / 独立渲染图
```

- **干净环境定义（可判定）**：全新 clone / 解压本仓库 → 无额外环境变量、无缓存、无旧 `evidence` 依赖 → `python -m pytest -q` 全绿；浏览器仅需近期桌面 Chromium（下限：ES5 + SVG + CSS Grid + `prefers-reduced-motion` 支持；实测 151.0.7922.34）；`file://` 直开 `reference/index.html` 即可人工核对。**不需要** Docker、云 CI、数据库、账号或网络。
- 依赖：Python 3.10+（本机 3.14）、pytest、Playwright（Chromium）、Pillow（仅 `test_design_tokens_and_notes` 校验设计稿尺寸）；均为本机已有，无新装第三方业务库。

## 三、五视图与交互

| 视图 | 看什么 | 标记几何 | 静态层 |
| --- | --- | --- | --- |
| 河道 `river` | 9 条水道 × 12 个计时点；圆点越大该段越快 | 圆点半径 3.4–7.8px（紧凑 2.8–6.0）∝ 分段速度；同队尾迹线；选中队加粗 | 9 条道线、12 条虚线门、里程标签（桌面 12 个 / 紧凑 5 个）、`1 赤鳞..9 归雁` |
| 分段 `split` | 9 行 × 12 列桨条；条宽 = 用时、颜色 = 分段名次 | 圆角条：宽 = 列宽 55%–100%（45.0–56.0 秒线性）、高 = 行高 48%、色 = 9 档名次色阶 | 行列细线、段号 1–12、道次队名 |
| 配速 `pace` | 每队一条 12 段速度折线 | 圆点落在 (段, 3.2–4.6 米/秒) 上；选中队加粗 | 5 条速度网格 + 轴题「分段速度（米/秒）」+ 段号 |
| 追逐 `chase` | 每个计时点的途中累计名次（不含罚时） | 圆点落在 (段, 累计名次 1–9) 上；折线上升 = 超位 | 9 条名次线 + 轴题「累计名次」+ 段号 |
| 总榜 `podium` | 最终名次（含罚时、末段决胜）；12 段堆叠 | 每队 12 段圆角条首尾相接（x ∝ 累计用时，宽 ∝ 分段用时，总长 ∝ 途中用时）；罚时以浅红虚线延长块 +「＋x.x 罚时」 | 行线、名次+队名、总用时标签、0–600 秒刻度 + 轴题 |

**交互清单**：视图 tab / 数字键 1–5；九队按钮（radiogroup）；点标记同时选中队与段；悬停标记显示 tooltip（队名 · 段 · 分段 / 名次 / 速度 / 桨频 / 累计 / 罚时 / 总用时 / 最终名次）；焦点环 + 焦点注记 + 行带 + 段带；键盘 ←/→ 换段（回绕）、↑/↓ 换队、Home/End 首末段、Space/P 回放、Esc 隐藏提示；`▶ 逐段回放`（1× 960ms / 2× 480ms / 0.5× 1920ms，12→1 回绕，手动操作重置节拍）；复制链接（失败降级手动复制）；导出当前视图 SVG（1200×840 海报）；导出 CSV（108×13）；数据表折叠/展开；深链 `#view=…&team=…&leg=…`；`prefers-reduced-motion` 瞬时 + 固定 1200ms 回放；390 手机布局与触点；严格 CSP。

## 四、口径与边界（摘要）

- 原始值：`split` 单位 0.1 秒（`48.9` → 489）；`stroke` 次/分；罚时：赤鳞 +2.0、石桥 +4.0（`teams.json`）。
- 速度：`speedC = floor((400000 + s) / (2·s))`（0.01 米/秒）；名次：`1 + #{更小}`（并列同名次、跳号）；累计：`Σ split`（不含罚时）；总用时：`累计 + 罚时`；最终名次按 `(总用时, 第 12 段, 队序)` 唯一；队均桨频 `floor((20·Σ+12)/24)`（half-up）；破 50 = 严格 `< 50.0` 秒；最快单段 / 最大逆袭 / 最高桨频并列规则见 `brief.md` §4.1。
- **已知边界全部固化在数据里**（`evidence/oracle.txt` 逐条复算）：云帆 / 归雁总用时同为 617.3 秒 → 末段 49.2 < 50.4 分 6 / 7；赤鳞途中 612.3（不罚第 4）+2.0 = 614.3 → 第 5；第 6 段白鹭 / 墨鳍并列 49.6 → 并列第 5、赤鳞第 7；第 4 段三方并列 51.4 → 并列第 3；最快单段 46.8 并列（金鼓第 9 段 / 墨鳍第 12 段）→ 段序取先金鼓 · 第 9 段；破 50 共 22 段、50.0 整 3 段不计；最大逆袭金鼓 8→2（↑6）、石桥 1→9（净降 8）；第 12 段累计名次 ≠ 最终名次（赤鳞 4→5、云帆/归雁并列 6→6/7）；赤鳞 72.75→72.8；罚时合计 6.0 秒 / 2 队；冠军墨鳍 606.8 秒、亚军金鼓 608.9 秒。
- 全部派生值实时计算，**不写入** `input/data/*` 与 `data.js`；`tests/oracle.py` 与 `reference/engine.js` 双实现、互不引用。

## 五、复跑与验证

本机实跑（2026-12-22，Windows 11 + Chromium 151 + Python 3.14）：

```text
$ python input/generate.py --check
[ok] input/data/* 与 reference/data.js 均与生成器一致（6 个文件）
$ python input/design/make_design.py --check
[ok] 设计稿与参考成品默认视图逐字节一致（2 个文件）
$ python -m pytest -q
37 passed in <见 evidence/tests.txt>
$ python tests/manifest.py --check
[ok] MANIFEST.sha256 与磁盘一致（<见 evidence/MANIFEST.sha256> 个文件）
```

- 37 项构成：10 项数据 / 文档 / 证据 / 去重（不启浏览器）+ 27 项离线 Playwright（几何逐标记对账、过渡中帧与打断、时长、回放、键盘、深链、复制、导出、数据表、桌面 / 手机 / 尺寸变化、无障碍、CSP、20 组视图对、压力）。
- 虚拟时钟：过渡 / 打断 / 回放用 Playwright Clock；几何对账容差 0.03px；CSV 逐字节比对；导出 SVG 在独立页面重新打开验证。
- 实跑原文：`evidence/tests.txt`；独立复算全文：`evidence/oracle.txt`；完整清单与校验值：`evidence/summary.md`。

## 六、证据清单（`evidence/`）

| 证据 | 说明 |
| --- | --- |
| `tests.txt` | 实跑原文（`python -m pytest -q`）与复跑命令输出 |
| `oracle.txt` | 独立复算：总账、全部边界、每段统计、六 KPI、45 条看点、逐队 12 段表、CSV 指纹（由 `tests/oracle.py --evidence` 生成） |
| `identify.txt` | 题目三列指纹（brief / data / key） |
| `cross-check.txt` | 同批 `clawhunt-*` 包逐文件 SHA-256 比对（0 相同）、视图 id 与主题词核对、候选池清单 |
| `dedup.csv` | 逐包去重清单（包号 / 文件数 / 逐字节相同数 / 视图 id / 主题词命中 / 他包标题），BOM + CRLF，可由 `cross_check.py` 重算 |
| `cross-env.txt` | 跨环境冒烟：Microsoft Edge（Chromium 159）7 项通过；Linux（WSL Ubuntu，Python 3.12）非浏览器复算通过、无 Playwright 故浏览器项未跑（如实记录） |
| `desktop-{river,split,pace,chase,podium}.png` | 1440×960 五视图实拍 |
| `desktop-selected.png` | 选中金鼓 · 第 9 段（焦点环 / 注记 / 行带 / 段带） |
| `mobile-river-full.png`、`mobile-pace-full.png` | 390×844 整页（DPR2，780 宽） |
| `export-{river,split,pace,chase,podium}-t4.svg` | 五视图 1200×840 导出海报（金鼓 · 第 9 段） |
| `export-sample.csv` | 108 行 × 13 列导出样例（BOM + CRLF） |
| `export-svg-render.png` | 导出的 `export-river-t4.svg` 在独立页面 1200×840 渲染实拍 |
| `MANIFEST.sha256` | 确定性文件清单（51 个；复跑/追加型证据 `tests.txt` / `cross-check.txt` / `dedup.csv` / `cross-env.txt` / `fresh-clone.txt` 与清单自身不在内） |
| `summary.md` | 交付摘要：结构、实跑、去重、授权、限制与复核记录 |
| `fresh-clone.txt` | 从公开 GitHub 仓库全新克隆后的复跑记录（见 §十一） |

## 七、去重

- `python identify.py` → 三列 SHA-256（`evidence/identify.txt`）；`python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-*` → 逐包「文件数 / 逐字节相同数 / 视图 id 集合 / 主题词命中」+ 候选池清单 + 合计；同时写 `evidence/dedup.csv`（逐包清单：包号 / 文件数 / 逐字节相同数 / 视图 id / 主题词命中 / 他包标题）。
- 当前结果（2026-12-22 23:2x 重生成）：比对 **56 个**同批 `clawhunt-*` 目录（含 12266 雪道、12267 风电场、12268 声景、12269 九镇宜居、12271 星野、12272 精酿啤酒节、12274 轨交、12275 窑火、12277 潮汐、12278 票房等），**逐字节相同 0 个**；视图 id `river/split/pace/chase/podium` 与他包无交集；主题词（青芦竞渡 / 青芦江 / 竞渡志 / 赤鳞 / 墨鳍 / 金鼓 / 松涛 / 镇海门 / 芦花渡 / 桨频 / 桨条）**0 命中**（同批目录数会随其他包增减变化，以 `evidence/cross-check.txt` 与 `evidence/dedup.csv` 为准）。
- 复算：`python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-*`（自动跳过本包；逐文件 SHA-256 + 相对路径同时相同才计「逐字节相同」；视图 id 从 `reference/index.html` 与 `reference/app.js` 的 `data-view="..."` 解析；主题词扫 `brief.md`）。
- 语义层面：题面（龙舟 2,400 米分段志）、数据（分段用时 + 桨频 + 罚时）、机制（罚时改位 / 末段决胜 / 累计名次 ≠ 最终名次 / 破 50 严格阈值）、视图（河道 / 分段桨条 / 配速 / 追逐 / 总榜堆叠）、视觉（米纸 + 墨青 + 朱砂印 + 九队九色）、文案（45 条看点模板）均为独立设计。

## 八、已知限制与未验证（不伪造）

- **仅承诺桌面 Chromium**（`file://`）；Windows 11 实跑。最低要求：Chromium ≥ 120（2024 起，支持 ES5 + SVG + CSS Grid + `prefers-reduced-motion`）；实测 151.0.7922.34。
- **跨环境冒烟（如实记录，见 `evidence/cross-env.txt`）**：
  - Microsoft Edge 159.0.4402.72（Chromium 内核，另一构建）：`PW_CHANNEL=msedge` 下 7 项冒烟 **7 passed**（离线启动 / 五视图 108 标记 / 五视图几何对账 / tooltip / 深链 / CSV / 手机 390）；
  - Linux（WSL2 Ubuntu，Python 3.12.3）：`generate.py --check`、`oracle.py`、`identify.py`、`cross_check.py` 通过；WSL 未安装 Playwright/Chromium，**浏览器 27 项未在 Linux 跑**。
- **未跑**：macOS、Firefox / WebKit / Safari、真机（iOS / Android 实体设备）、读屏器（NVDA / VoiceOver / TalkBack）、Docker 容器、云 CI —— 本机无这些环境，**不伪造记录**；自动断言默认只驱动 Playwright 内置 Chromium（可用 `PW_CHANNEL=msedge` 切换本机 Edge）。
- 参考成品为纯静态 HTML / CSS / 原生 JS（无构建、无后端、无网络），预期其他近期桌面 Chromium 一致；跨浏览器差异请以验收方环境为准（`rubric.md` V/F 条目按 Chromium 判定）。
- 手机为 390×844 模拟（is_mobile + touch + DPR2）；未在真实微信 / 抖音内置浏览器验证。
- 无数据库 / 多实例 / 并发 / 账号体系（本单是前端可视化题）；因此无行锁 / 幂等写库问题；可复现性由 `generate.py --check`、`make_design.py --check`、`manifest.py --check` 与 `--check` 类测试保证。
- 数据为原创虚构合成；若后续替换为真实赛事数据，需自行取得授权并重做虚构声明与合规审查（`SOURCES.md` §6）。
- 视觉对比基于截图与几何/文字断言；字体渲染随系统字体（Noto Serif SC / SimSun / Microsoft YaHei）略有差异，设计稿以本机 Chromium 为准。

## 九、目录结构

```text
clawhunt-12265/
├── brief.md              原始需求（R1–R3 + §4 契约）        # ①
├── input/                输入素材：data/ + design/            # ②
│   ├── generate.py       唯一数据源（--check）
│   ├── README.md
│   ├── data/{meta,teams,legs,rules}.json、splits.csv、README.md
│   └── design/{tokens.json, design-notes.md, design-desktop.png, design-mobile.png, make_design.py}
├── reference/            参考成品：index.html、styles.css、data.js、engine.js、app.js   # ③
├── rubric.md             验收 rubric（36 条 + 反例 + 对照）    # ④
├── tests/                oracle.py、test_story.py、conftest.py、cross_check.py、manifest.py、capture_evidence.py
├── evidence/             实跑 / 截图 / 导出 / oracle / 指纹 / 去重 / 清单 / summary / fresh-clone
├── README.md、SOURCES.md、LICENSE、identify.py、pytest.ini、.gitignore、.gitattributes
```

## 十、授权与来源

- **全包原创**：虚构数据、设计稿、参考成品代码、rubric、测试与证据；**MIT** 授权，覆盖 AI 模型训练、评测与改写加工（含再分发与商用，保留版权与许可声明）。详见 `LICENSE` 与 `SOURCES.md`（含素材来源表、MIT 条款映射、改写示例与实跑结论）。
- 无真实赛事 / 队伍 / 选手 / 个人数据 / 凭证；无第三方库、外部字体、图片、地图或 API；运行时零网络请求（仅 `http://www.w3.org/2000/svg` 命名空间）。

## 十一、交付验证基线

- 交付仓库：`https://github.com/laisy25/clawhunt-12265-qinglu-regatta`（public，MIT）。
- 验证基线 commit **`cd9f4de`**（初版 `4461086`）：从公开仓库 fresh clone → `generate --check` ✓、`make_design --check` ✓、`pytest -q` **37 passed in 105.48s** ✓、`manifest --check`（51 文件）✓；初版 clone 亦全过（`37 passed in 109.23s`）。原文见 `evidence/fresh-clone.txt`。
- 其后提交仅追加 `fresh-clone.txt` / `summary.md` / `MANIFEST.sha256`（复跑/追加型证据，不改变代码、数据、测试断言）；最终 HEAD 以仓库 `main` 为准，复跑记录见 `evidence/summary.md` §9–§10 与 `evidence/fresh-clone.txt`。
- `python tests/manifest.py --check` 可随时复核当前工作区；复跑顺序：`generate --check` → `make_design --check` → `pytest -q` → `manifest --check`。
