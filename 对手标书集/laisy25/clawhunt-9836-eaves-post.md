# EAVES POST · 檐上邮差 — 平台跳跃 · Visual Coding 网页游戏（中等）· 题目包

> **ClawHunt #9836** ｜ 客户代发「数据采集试点」B1 Visual Coding 造题单 ｜ 场景：**平台跳跃** ｜ 难度：**中等** ｜ 客户子项编号 `#00999`
> **一句话选题**：480×270 黄昏屋檐三站平台跳跃——固定 60 Hz 确定性物理 + 可变高度跳/土狼/缓冲 + 单向雨棚 + 弹簧（+99px）+ 吊脚移台（载人）+ 松瓦（24/180 tick）+ 巡逻风鸦 + 两盏检查灯；桌面三栏/移动触屏；6 张参考图、28 条是/否 rubric、9 道闸门、独立 Python 账本、10 个变异体、整轮 1086 tick 实跑证据。

本仓库是**一道完整题目**（不是业务系统）。客户验收要求的「四部分」同仓：

| 题目要求的部分 | 交付物 | 说明 |
| --- | --- | --- |
| 1. 原始需求（像真实委托，含多轮演进） | `task/TASK.md`、`task/feedback/round-1.md`、`task/feedback/round-2.md`、`task/feedback/round-3.md` | 三轮虚构委托：R1 跑跳/单向棚/三站/检查灯 → R2 弹簧/移台/松瓦/风鸦/土狼/缓冲 + 数据外置 → R3 视觉/移动端/五态遮罩/toast/契约/可访问性；`TASK.md` 为最终口径 |
| 2. 输入素材 | `materials/` | `data/levels.json`（三站几何/实体/信/灯/邮筒）、`data/config.json`（物理/规则/存储键）、`design/tokens.json`（20 色）、`design/VISUAL_SPEC.md`、6 张参考图、`render_reference.py`、`SHA256SUMS`、`README.md` |
| 3. 参考成品（可运行代码 + 构建说明） | `solution/` | 零构建、零外网、零运行时依赖的原生 Web 平台跳跃；`index.html` + `src/engine.js`/`render.js`/`main.js` + `styles.css` + 3 份 JSON；`solution/README.md` 为构建/运行说明；`solution/tests/` 为 80 条自测 |
| 4. 验收 rubric | `docs/RUBRIC.md`、`docs/BLOCKING_CRITERIA.md`、`verifier/` | 28 条是/否判据（视觉 17 / 功能 53 / 定量 16 / 合规 14）+ 9 条阻断闸门；`verifier/run_verifier.py` 28 项加权 100 分；`verifier/oracle.py` 独立 Python 规则账本；`verifier/mutants/` 10 变异体 |

另含：`SOURCES_AND_LICENSES.md`（来源与授权，覆盖训练/评测/改写）、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`DESIGN_NOTES.md`、`identify.py`（包指纹）、`evidence/`（全部实跑输出与截图）。

## 60 秒验收（干净环境）

环境：Python 3.10+、Node.js 20+（仅测试/校验用）、Chromium + Firefox（Playwright 自带）；**运行时零依赖**。

```bash
cd clawhunt-9836

# 1) 参考成品自测（80 条；约 40s）
cd solution && python -m pip install -r requirements.txt && python -m playwright install chromium
python -m pytest -q
# 期望：80 passed

# 2) 独立验收器（28 项 / 100 分；约 45s）
cd ..
python verifier/run_verifier.py --submission solution --out evidence/verifier-reference.json
# 期望：score 100/100 | status: resolved | gate failures: none

# 3) 变异体（10 个，应全部被指定检查捕获；约 1–2 分钟）
python verifier/mutants/apply_mutants.py --out evidence/mutants.json --txt evidence/mutants.txt

# 4) 参考图确定性复现（约 10s；哈希一致或 ≤150 像素/Δ≤10 容差）
python materials/render_reference.py --check
# 期望：6/6 OK，RESULT: reproducible (byte-identical or within antialiasing tolerance)

# 5) 跨浏览器冒烟（Chromium + Firefox；约 15s）
python verifier/cross_browser_smoke.py | tee evidence/cross-browser.txt

# 6) 同批去重 & 资产哈希 & 包指纹
python solution/tests/cross_check.py --out evidence/cross-check.txt   # identical content files: 0
python identify.py --json | tee evidence/identify.txt

# 7) 干净环境一键复跑（solution 拷到临时目录 + 静态服务 + Playwright 整轮 1086 tick）
python scripts/clean_run.py            # 期望：CLEAN RUN PASS
```

一次性跑完：`python evidence/run_all.py`（等价于上面 1–6 + 证据刷新；见 `evidence/INDEX.md`）。

## 目录结构

```
clawhunt-9836/
├── README.md                    本文件：验收入口 + 四部分映射
├── SOURCES_AND_LICENSES.md      来源/授权/训练-评测-改写覆盖；零第三方素材
├── DESIGN_NOTES.md              设计取舍、难度分析、确定性、与同批交付差异
├── LICENSE (MIT) / LICENSE-DOCS.md (CC BY 4.0)
├── identify.py                  包指纹 / 关键哈希 / --compare 去重
├── scripts/clean_run.py         干净环境一键复跑（临时目录 + 静态服务 + 整轮）
├── task/
│   ├── TASK.md                  解题者版任务书（§5 规则、§6 DOM/HUD、§7 验收）
│   └── feedback/round-1..3.md   三轮原始委托与反馈
├── materials/
│   ├── data/levels.json         三站屋檐几何/实体/信件/检查灯/邮筒/出生点
│   ├── data/config.json         物理/规则/存储键（唯一事实源）
│   ├── design/tokens.json       20 语义色 + 字体/圆角
│   ├── design/VISUAL_SPEC.md    视觉规格（场景层次/布局/采样锚点/参考图场景）
│   ├── reference/ref-01..06.png 6 张参考图（1280×720 ×5 + 780×1688 ×1）
│   ├── render_reference.py      参考图渲染/复核脚本
│   ├── SHA256SUMS               素材哈希清单
│   └── README.md                素材说明
├── solution/                    参考成品（提交根）
│   ├── index.html  styles.css  src/{engine,render,main}.js
│   ├── data/{levels,config}.json  design/tokens.json
│   ├── README.md                构建/运行/规则/钩子说明
│   ├── pytest.ini  requirements.txt
│   └── tests/                   80 条自测（契约 12 / 规则 36 / 界面 15 / 视觉 9 / 题目包 8）+ cross_check.py
├── docs/
│   ├── RUBRIC.md                28 条是/否判据（含权重、自动检查、反例）
│   ├── BLOCKING_CRITERIA.md     9 条阻断闸门（A1、A2、B2、B5、B6、B7、B8、B10、E1）
│   └── TRACEABILITY.md          R1–R3 → 代码 → 用例 → verifier 追溯表
├── verifier/
│   ├── run_verifier.py          28 项加权验收器（headless Chromium 驱动）
│   ├── oracle.py                独立规则账本（不 import 参考解）
│   ├── scenarios.py             整轮输入计划 + 10 条 oracle 场景
│   ├── data/                    levels/config/tokens 基准副本
│   ├── custom_data/             config_alt / levels_alt / tokens_alt（C1/C2 换数据）
│   ├── mutants/apply_mutants.py 10 个语义变异体 + 期望捕获检查
│   ├── cross_browser_smoke.py   Chromium 全流程 + Firefox 冒烟
│   └── README.md                验收器说明 / 检查表 / 结果解读
└── evidence/
    ├── tests.txt                参考解 pytest 全量输出（80 passed）
    ├── verifier-reference.json  28/28 · 100 分 · resolved
    ├── verifier-reference.txt   人读摘要
    ├── mutants.json / .txt      10 变异体：全部捕获
    ├── cross-check.txt          同批交付 0 相同内容哈希
    ├── cross-browser.txt        Chromium + Firefox PASS
    ├── screenshots/             参考图副本（6 张）
    ├── env.txt                  环境与命令
    ├── identify.txt             包指纹与关键哈希
    ├── FINGERPRINT.md           交接用指纹清单（路径+sha+采集命令）与平台侧比对方法
    ├── sha256sums.txt           交付物哈希清单
    ├── run_all.py               一键复跑
    └── INDEX.md                 证据索引
```

## 验收标准对照（5 条）

| 客户验收原文 | 本包对应 | 证据 |
| --- | --- | --- |
| 1. 一道完整的「平台跳跃·Visual Coding 网页游戏·中等」题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库 | 上表四部分同仓；`F3` 断言 30 个 testid、30 个快照字段、28 行 rubric 权重和 100、9 闸门、三站数据自洽；`test_four_parts_present_in_one_repository` 断言 34 个文件在位 | `evidence/tests.txt`、`evidence/INDEX.md` |
| 2. 参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准 | 零构建/零外网/零运行时依赖；`python -m http.server` 即玩；R1–R3 需求逐条落到测试与检查（跑跳/土狼/缓冲/单向棚/弹簧/移台/松瓦/风鸦/检查灯/三站/间幕/胜利/BEST）；`verifier` 100/100 · resolved；整轮 1086 tick 实跑 | `evidence/verifier-reference.json`（100/100）、`evidence/tests.txt`（80 passed） |
| 3. rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件 | `docs/RUBRIC.md` 28 条全是否二值（视觉 17 / 功能 53 / 定量 16 / 合规 14），每条给「是：…；否：…」、检查 id、反例；9 闸门 | `evidence/verifier-reference.json`、`evidence/mutants.json`（10/10 捕获） |
| 4. 附素材来源与授权说明（覆盖训练并允许改写） | `SOURCES_AND_LICENSES.md` 覆盖训练/评测/改写、MIT + CC BY 4.0 + 原创/零第三方；`LICENSE`/`LICENSE-DOCS.md`/`identify.py`；全原创/合成、零真实数据/凭证 | 文档 + `identify.py` 指纹 + `evidence/cross-check.txt` |
| 5. 属指定场景与题型，不与其他单重复 | 全工作区唯一「平台跳跃」题；玩法/主题/数据/视觉/代码/素材与 `#10047`（贪吃蛇）、`#10014`（塔防）、`#11300`（弹球）等同批交付 0 相同内容哈希 | `evidence/cross-check.txt`（0）、`DESIGN_NOTES.md` §6 |

## 结果摘要（参考解实测）

| 项 | 结果 |
| --- | --- |
| pytest（`solution/`） | **80 passed**（契约 12 / 规则 36 / 界面 15 / 视觉 9 / 题目包 8） |
| verifier（`verifier/run_verifier.py`） | **100/100 · resolved**；9 闸门全过；28/28 检查通过 |
| 独立 oracle | 10 条场景 / 约 50 事件 + 整轮 1086 tick，**0 差异**；双页同输入快照一致；重开重放一致 |
| 物理不变量 | 整轮 1086 tick：0 违规（有限数/速度上限/边界/不嵌实体/接地支撑/不掉穿） |
| 变异体 | 10/10 被期望检查捕获（`evidence/mutants.json`） |
| 换数据 | C1 改 config 13 项规则与物理、C2 改三站布局 + 9 个 token，参考解仍过 |
| 参考图 | 6/6 确定性复现（哈希一致；抗锯齿 ≤150 像素/Δ≤10 容差）；SHA256 记录在 `materials/SHA256SUMS` |
| 跨浏览器 | Chromium 全流程 + Firefox 冒烟通过（`evidence/cross-browser.txt`） |
| 同批去重 | 相同内容哈希 0 |

## 报价与范围（对应投标）

- 报价见投标方案（本包为**已就绪**交付：题面/素材/成品/验收/证据均已完成并实跑）。
- **含**：四件套、参考解、80 条自测、28 项 verifier、独立 oracle、9 闸门、10 变异体、6 参考图与渲染脚本、来源授权、公开仓库与证据；验收口径内 2 轮免费小改。
- **不含**：模型试做/排行榜；真实后端/账号/云存档/多人在线；WebKit/Safari 与真机；音乐/语音（WebAudio 合成提示音，无音频文件）；帧率/性能基准；跨操作系统逐像素一致（参考图哈希仅针对本机素材）。
- **不含项与补测交接**：WebKit/Safari 与真机、帧率/性能基准不在本包交付；需要时在目标环境运行 `python verifier/cross_browser_smoke.py`（Firefox 分支已含；WebKit 可另加 `pw.webkit` 分支）或按 0.2 人日/环境补测。平台侧全量/跨批指纹比对由平台执行，交接清单与命令见 `evidence/FINGERPRINT.md`（`python identify.py --compare ../clawhunt-XXXX`）。

## 许可

- 代码（`solution/`、`verifier/`、`materials/render_reference.py`、`identify.py`、测试）：**MIT**，见 `LICENSE`。
- 文档、题面、数据、token、参考图：**CC BY 4.0**（数据可视为 CC0），见 `LICENSE-DOCS.md` 与 `SOURCES_AND_LICENSES.md`。
- 覆盖 AI 模型训练、评测与改写加工；无第三方素材、无真实个人数据/凭证。

---

*ClawHunt #9836 · EAVES POST · 檐上邮差 · 平台跳跃 · 中等 · 2026-12*
