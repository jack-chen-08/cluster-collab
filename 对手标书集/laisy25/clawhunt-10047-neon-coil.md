# NEON COIL · 霓虹蛇径 —— 贪吃蛇类 Visual Coding 网页游戏（专家）· 出题交付包

> **ClawHunt #10047** ｜ 客户代发「数据采集试点」B1 Visual Coding 造题单 ｜ 场景：贪吃蛇类 ｜ 难度：专家
> **一句话选题**：在 24×14 霓虹实验室棋盘上实现三扇区贪吃蛇——连击窗口、冷却/过载、脉冲口、相位门、巡游者与数据驱动规则全部逐 tick 精确可复现，并以参考图为准做桌面/移动端视觉；用独立 oracle 与按格取色自动验收。
> **交付坐标**：https://github.com/laisy25/clawhunt-10047-neon-coil（公开）

本仓库是**一道完整题目**（不是业务系统）：原始需求（三轮委托演进）+ 输入素材（参考图/数据/token/规格）+ 参考成品（可运行代码 + 构建说明）+ 验收 rubric（视觉/功能/定量，全是/否判据）+ 独立 verifier + 全部实跑证据。

## 1. 四部分在哪里

| 题目要求的部分 | 交付物 | 说明 |
| --- | --- | --- |
| ① 原始需求（像真实委托，可含多轮演进） | `task/feedback/round-1.md`、`round-2.md`、`round-3.md`；`task/TASK.md` | 三轮客户口吻的委托/试玩/QA 反馈（R1 基础玩法 → R2 三扇区+机关+数据外置 → R3 设计终稿+移动端+验收契约）；`TASK.md` 是整合后的最终契约（§5 逐 tick 规则、§6 DOM/HUD 契约、§7 验收） |
| ② 输入素材（参考图/设计稿/数据/文档） | `materials/`：`reference/ref-01..04-*.png`、`data/sectors.json`、`design/tokens.json`、`design/VISUAL_SPEC.md`、`render_reference.py`、`SHA256SUMS` | 4 张参考图（idle/中局/结算/移动端）、3 扇区 × 规则常量数据、设计 token、视觉规格；全部原创/合成 |
| ③ 参考成品（可运行完整代码 + 构建说明） | `solution/`：`index.html`、`styles.css`、`src/{engine,render,main}.js`、`data/`、`design/`、`tests/`（51 条）、`README.md`、`requirements.txt` | 零构建、零外网、零第三方运行时；`python -m http.server` 即玩；51 条 Playwright/pytest 测试全绿；`?test=1` 手动步进 + `window.__LUMEN__` 钩子 |
| ④ 验收 rubric（视觉/功能/定量，是/否） | `docs/RUBRIC.md`（30 条、4 组权重 100）、`docs/BLOCKING_CRITERIA.md`（7 条核心闸门）、`verifier/`（30 项自动检查 + 独立 oracle + 变异体） | 视觉 17（画布配色/HUD/布局/移动端/遮罩与 token）、功能与交互 52、定量与确定性 20（oracle 对拍/换数据重跑/BEST/同 seed 复现）、启动契约 11；全部是/否 |

**评审侧/解题侧区分**：正式发题时向解题者提供 `task/` + `materials/`（`TASK.md` 已自洽，不依赖 verifier 源码）；`solution/`、`verifier/`、`evidence/` 留在出题/复核侧。

## 2. 快速开始

```bash
# ① 玩参考成品（零构建；需 HTTP 静态服务以读取 data/sectors.json）
cd solution && python -m http.server 8000
#   → http://127.0.0.1:8000/index.html          （?seed=777 指定种子；?test=1 手动步进）

# ② 参考成品测试（51 条）
cd solution && pip install -r requirements.txt && python -m playwright install chromium && python -m pytest -q

# ③ 独立验收器（参考解应为 100/100 · resolved）
python verifier/run_verifier.py --submission solution --out evidence/verifier-reference.json

# ④ 变异体（11 个定点缺陷 + 空提交；约 4 分钟；全部应 resolved=false 且命中预期检查）
python verifier/mutants/apply_mutants.py --out evidence/mutants.json

# ⑤ 跨浏览器冒烟（Chromium + Firefox；需 python -m playwright install firefox）
python verifier/cross_browser_smoke.py

# ⑥ 重渲染参考图（固定 seed/场景/逻辑时间，逐字节可复现）
python materials/render_reference.py
```

依赖：Python 3.11+、`pytest`、`playwright`（+ Chromium）、`pillow`；本机实测版本见 `docs/SOURCES_AND_LICENSES.md` §3。参考成品本身零依赖。

## 3. 对照平台 5 条验收标准

| # | 验收标准（原文） | 交付物 | 证据 / 一步核验 |
| --- | --- | --- | --- |
| 1 | 一道完整的「贪吃蛇类 · Visual Coding 网页游戏 · 专家」题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库 | 本仓库；四部分见 §1 | `README.md` §1；`evidence/INDEX.md`；`git log` |
| 2 | 参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准 | `solution/`（零构建原生 Web，`python -m http.server` 即跑）；`task/TASK.md` §4 的 R1/R2/R3 需求 → 51 条测试 + 30 项 verifier 逐条覆盖 | `evidence/tests.txt`：`51 passed`；`evidence/verifier-reference.json`：`100/100 · resolved`；`solution/README.md` 构建/运行/测试说明；三次委托见 `task/feedback/` |
| 3 | rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件 | `docs/RUBRIC.md`：30 条是/否（视觉 17 / 功能与交互 52 / 定量与确定性 20 / 启动契约 11）；`docs/BLOCKING_CRITERIA.md`：7 条核心闸门 | 每条判据给出权重、对应 verifier 检查项与判定方法（DOM/快照/像素采样/几何/对比度）；`evidence/verifier-reference.json` 逐项 `pass/detail` |
| 4 | 附素材来源与授权说明（覆盖训练并允许改写） | `docs/SOURCES_AND_LICENSES.md`、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`materials/SHA256SUMS` | 全原创/合成、零第三方素材；代码 MIT + 文档 CC BY 4.0 + 数据/图 CC0；明确覆盖 AI 训练/评测/改写；`materials/SHA256SUMS` 校验；`evidence/sha256sums.txt` |
| 5 | 属指定场景与题型，不与其他单重复 | `docs/DESIGN_NOTES.md` §1/§2：贪吃蛇类 Visual Coding 网页游戏；三扇区 + 脉冲口/相位门/巡游者 + 冷却/过载 + 连击窗口 + 逐 tick oracle 的原创规则组合 | 与既有全栈/性能/安全/部署类交付（#8246–#8255 等）无代码/数据/场景复用；本包无外部素材、无同类模板痕迹 |

## 4. 实跑证据一览

| 证据 | 文件 | 关键结果 |
| --- | --- | --- |
| 参考解测试 | `evidence/tests.txt` | `51 passed in ~19s`（pytest + 无头 Chromium；LF/UTF-8） |
| 参考解验收 | `evidence/verifier-reference.json` / `.txt` | `100/100`，`status=resolved`，30/30；6 组全过 |
| 变异测试 | `evidence/mutants.json` / `mutants.txt` | 12 个变体（11 缺陷 + 空提交）全部 `resolved=false`，预期检查 12/12 命中；空提交 0 分；缺陷变体 88–97 分（均被扣分/闸门拦下） |
| 参考图 | `materials/reference/ref-01..04-*.png`；`evidence/screenshots/` | 1280×720 ×3 + 780×1688（390×844@2x）；`render_reference.py` 可逐字节复现 |
| 参考解截图 | `evidence/screenshots/` | idle / 中局 / 结算 / 移动端（与参考图同源）；另含 Chromium / Firefox 冒烟截图 |
| 跨浏览器冒烟 | `evidence/cross-browser.txt` | Chromium 1234 与 Firefox 1538 状态一致（启动/2 tick/暂停/重开/0 报错）；WebKit 在 Windows 不支持，列为已知限制 |
| 来源/哈希 | `materials/SHA256SUMS`、`evidence/sha256sums.txt` | 覆盖数据/token/参考图/源码/验收器 |
| 证据索引 | `evidence/INDEX.md` | 验收 1–5 → 检查项 → 命令 → 原始输出 |

## 5. 目录结构

```
clawhunt-10047/
├── README.md                  # 本文件
├── LICENSE / LICENSE-DOCS.md  # 代码 MIT；文档 CC BY 4.0
├── task/
│   ├── TASK.md                # 解题者任务书（最终契约：规则/DOM/HUD/验收）
│   └── feedback/round-1..3.md # 三轮原始委托/反馈（需求演进）
├── materials/                 # 输入素材（给解题者）
│   ├── data/sectors.json      #   3 扇区 + 规则常量（权威数据）
│   ├── design/{tokens.json, VISUAL_SPEC.md}
│   ├── reference/ref-01..04-*.png
│   ├── render_reference.py    #   参考图生成（固定场景/逻辑时间）
│   ├── README.md / SHA256SUMS
├── solution/                  # 参考成品（可运行 + 51 条测试）
│   ├── index.html / styles.css / src/{engine,render,main}.js
│   ├── data/sectors.json / design/tokens.json
│   ├── tests/ + pytest.ini + requirements.txt + README.md
├── verifier/                  # 独立验收器（oracle + 30 项 + 变异体）
│   ├── run_verifier.py / oracle.py / scenarios.py
│   ├── data/ / custom_data/ / mutants/apply_mutants.py / README.md
├── docs/
│   ├── RUBRIC.md              # 30 条是/否 rubric
│   ├── BLOCKING_CRITERIA.md   # 7 条核心闸门 + 验收流程
│   ├── SOURCES_AND_LICENSES.md
│   └── DESIGN_NOTES.md        # 难度来源/独立性/反作弊/边界
└── evidence/                  # 全部原始运行输出 + INDEX + 截图 + 哈希
```

## 6. 验收怎么判（买家 3 步）

1. `python verifier/run_verifier.py --submission <提交根> --out result.json`（约 20–30 秒）。
2. 看 `result.json`：`status=resolved`（30/30）→ 通过；`gate_failed`（`A1/A2/A3/B2/B3/B11/E1` 之一失败）→ 按 `checks[].detail` 指出反例、退回；`partial`（仅一般项失败）→ 按 `failed_checks` 与分数决定收/返工。
3. 可选：按 `docs/RUBRIC.md` §2 的「人工视觉复核」5 项对照 `materials/reference/ref-02-gameplay.png`。

**通过线**：`resolved` = 30 条全过（100/100）；核心闸门任一失败 → `gate_failed`；其余 → `partial`。参考解 100；空提交 0；11 个变体均未达标（见 §4）。

## 7. 范围与边界

- **含**：完整题目四件套；3 扇区 + 7 类实体 + 连击/计时器/里程碑；确定性引擎与 18 场景 oracle 对拍；数据驱动（换数据重跑）；桌面/移动端响应式与键盘/按钮/dpad/滑动；遮罩四态与 toast；BEST/音效持久化；参考图 4 张；51 条测试；30 项 verifier；11 个变异体；全部证据。
- **不含**：模型试做/排行榜（本单验收未要求）；真实后端/账号/多人/云存档；音频文件（WebAudio 合成，仅验开关/持久化）；Firefox/WebKit 全量自动验收（Firefox 仅冒烟，WebKit 未验）；真实设备真机测试（移动端用 Chromium 390×844 模拟）。
- **修改边界**：`docs/RUBRIC.md` 的权重、`evidence/` 重跑、文档措辞可随复核小改；改动 `task/TASK.md` §5 规则语义、`data/sectors.json` 内容或验收闸门视为换题，需重新评估。

## 8. 许可

代码 MIT（`LICENSE`）；文档 CC BY 4.0（`LICENSE-DOCS.md`）；数据/token/参考图/证据 CC0-1.0。全部覆盖 AI 模型训练、评测与改写加工；详见 `docs/SOURCES_AND_LICENSES.md`。
