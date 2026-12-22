# ORBIT-9 · 星环弹球台 — 弹球 · Visual Coding 网页游戏（困难）· 题目包

> **ClawHunt #11300** ｜ 客户代发「数据采集试点」B1 Visual Coding 造题单 ｜ 场景：**弹球** ｜ 难度：**困难** ｜ 客户子项编号 `#01500`
> **交付仓库**：<https://github.com/laisy25/clawhunt-11300-orbit9>（public）
> **一句话选题**：360×640 深空弹球台——固定 60 Hz 确定性物理 + 两块挡板 + 蓄力发射 + 3 弹柱 / 2 弹射器 / 4 掉落靶 / 3 航道 / 1 跃迁靶，连击×倍率×双球×救球×倾斜×奖球；5 张参考图、30 条是/否 rubric、独立 oracle、9 闸门、12 变异体、全量实跑证据。

本仓库是**一道完整题目**（不是业务系统）。客户验收要求的「四部分」同仓：

| 题目要求的部分 | 交付物 | 说明 |
| --- | --- | --- |
| 1. 原始需求（像真实委托，含多轮演进） | `task/TASK.md`、`task/feedback/round-1..3.md` | 三轮虚构委托：R1 可玩弹球 → R2 计分/双球/救球/倾斜 + 数据外置 → R3 视觉/移动端/契约/可访问性；TASK 为最终口径 |
| 2. 输入素材 | `materials/` | `data/table.json`（几何/规则/分值）、`design/tokens.json`、`design/VISUAL_SPEC.md`、`reference/ref-01..05-*.png`、`render_reference.py`、`SHA256SUMS`、`README.md` |
| 3. 参考成品（可运行代码 + 构建说明） | `solution/` | 零构建、零外网、零运行时依赖的原生 Web 弹球台；`index.html` + `src/engine.js`/`render.js`/`main.js` + `styles.css` + 2 JSON；`solution/README.md` 为构建/运行说明；`solution/tests/` 为 84 条自测 |
| 4. 验收 rubric | `docs/RUBRIC.md`、`docs/BLOCKING_CRITERIA.md`、`verifier/` | 30 条是/否判据（视觉 17 / 功能 57 / 定量 17 / 合规 9）+ 9 条阻断闸门；`verifier/run_verifier.py` 30 项加权 100 分；`verifier/oracle.py` 独立 Python 规则状态机；`verifier/mutants/` 12 变异体 |

另含：`SOURCES_AND_LICENSES.md`（来源与授权，覆盖训练/评测/改写）、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`DESIGN_NOTES.md`、`identify.py`（包指纹）、`evidence/`（全部实跑输出与截图）。

## 60 秒验收（干净环境）

环境：Python 3.10+、Node.js 20+（仅测试脚本/校验用）、Chromium（Playwright 自带）；**运行时零依赖**。

```bash
cd clawhunt-11300

# 1) 参考成品自测（84 条；约 45s）
cd solution && python -m pip install -r requirements.txt && python -m playwright install chromium
python -m pytest -q
# 期望：84 passed

# 2) 独立验收器（30 项 / 100 分；约 35s）
cd ..
python verifier/run_verifier.py --submission solution --out evidence/verifier-reference.json
# 期望：score 100/100 | status: resolved | gate failures: none

# 3) 变异体（12 个，应全部被指定检查捕获；约 1–2 分钟）
python verifier/mutants/apply_mutants.py --out evidence/mutants.json

# 4) 参考图确定性复现（约 15s；哈希一致或 ≤2 级抗锯齿容差）
python materials/render_reference.py --check
# 期望：5/5 OK，RESULT: reproducible (byte-identical or within antialiasing tolerance)

# 5) 同批去重 & 资产哈希
python solution/tests/cross_check.py --out evidence/cross-check.txt   # identical content files: 0
python identify.py --json                                              # 包指纹
```

一次性跑完：`python evidence/run_all.py`（等价于上面 1–5 + 证据刷新；见 `evidence/INDEX.md`）。

## 目录结构

```
clawhunt-11300/
├── README.md                    本文件：验收入口 + 四部分映射
├── SOURCES_AND_LICENSES.md      来源/授权/训练-评测-改写覆盖；零第三方素材
├── DESIGN_NOTES.md              设计取舍、难度分析、确定性、与同批交付差异
├── LICENSE (MIT) / LICENSE-DOCS.md (CC BY 4.0)
├── identify.py                  包指纹 / 关键哈希 / --compare 去重
├── task/
│   ├── TASK.md                  解题者版任务书（§5 规则、§6 DOM/HUD、§7 验收）
│   └── feedback/round-1..3.md   三轮原始委托与反馈
├── materials/
│   ├── data/table.json          唯一事实源（几何/规则/分值/默认值）
│   ├── design/tokens.json       20 语义色 + 字体/圆角/布局
│   ├── design/VISUAL_SPEC.md    视觉规格（布局/元素画法/状态/参考图场景）
│   ├── reference/ref-01..05.png 5 张参考图（1280×720 ×4 + 390×844@2x）
│   ├── render_reference.py      参考图渲染/复核脚本
│   ├── SHA256SUMS               素材哈希清单
│   └── README.md                素材说明
├── solution/                    参考成品（提交根）
│   ├── index.html  styles.css  src/{engine,render,main}.js
│   ├── data/table.json  design/tokens.json
│   ├── README.md                构建/运行/规则摘要
│   ├── pytest.ini  requirements.txt
│   └── tests/                   84 条自测（契约/规则/UI/视觉/题目包）+ cross_check.py
├── docs/
│   ├── RUBRIC.md                30 条是/否判据（含权重、自动检查、反例）
│   └── BLOCKING_CRITERIA.md     9 条阻断闸门（G1–G9）
├── verifier/
│   ├── run_verifier.py          30 项加权验收器（headless Chromium 驱动）
│   ├── oracle.py                独立规则状态机（不 import 参考解）
│   ├── scenarios.py             13 条 oracle 场景 + 自适应 bot + 物理不变量
│   ├── data/                    table.json / tokens.json 基准副本
│   ├── custom_data/             table_rules.json / table_layout.json / tokens_alt.json
│   ├── mutants/apply_mutants.py 12 个语义变异体 + 期望捕获检查
│   └── README.md                验收器说明 / 检查表 / 结果解读
└── evidence/
    ├── tests.txt                参考解 pytest 全量输出（84 passed）
    ├── verifier-reference.json  30/30 · 100 分 · resolved
    ├── verifier-reference.txt   人读摘要
    ├── mutants.json / .txt      12 变异体：全部捕获
    ├── cross-check.txt          同批交付 0 相同内容哈希
    ├── cross-browser.txt        Chromium 全量 + Firefox 冒烟
    ├── screenshots/             参考图副本（5 张）
    ├── env.txt                  环境与命令
    ├── identify.txt             包指纹与关键哈希
    ├── sha256sums.txt           交付物哈希清单
    ├── run_all.py               一键复跑
    └── INDEX.md                 证据索引
```

## 验收标准对照（5 条）

| 客户验收原文 | 本包对应 | 证据 |
| --- | --- | --- |
| 1. 一道完整的「弹球·Visual Coding 网页游戏·困难」题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库 | 上表四部分同仓；`test_four_parts_present_in_one_repository` 断言 40+ 文件在位 | `evidence/tests.txt`、`evidence/INDEX.md` |
| 2. 参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准 | 零构建/零外网/零运行时依赖；`python -m http.server` 即玩；R1–R3 需求逐条落到测试与检查；100/100 分见 verifier | `evidence/verifier-reference.json`（100/100 · resolved）、`evidence/tests.txt`（84 passed） |
| 3. rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件 | `docs/RUBRIC.md` 30 条全是否二值（视觉 17 / 功能 57 / 定量 17 / 合规 9），每条给「是：…；否：…」、检查 id、反例；9 闸门 | `evidence/verifier-reference.json`、`evidence/mutants.json`（12/12 捕获） |
| 4. 附素材来源与授权说明（覆盖训练并允许改写） | `SOURCES_AND_LICENSES.md`、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`materials/SHA256SUMS`；全原创/合成、零第三方素材/真实数据/凭证 | 文档 + `identify.py` 指纹 + `evidence/cross-check.txt` |
| 5. 属指定场景与题型，不与其他单重复 | 全工作区唯一「弹球」题；规则/几何/视觉/代码/素材与 `#10014` `#10047` `#12870` `#8439` `#11272` 等同批交付 0 相同内容哈希 | `evidence/cross-check.txt`（0）、`DESIGN_NOTES.md` §6 |

## 结果摘要（参考解实测）

| 项 | 结果 |
| --- | --- |
| pytest（`solution/`） | **84 passed**（契约 20 / 规则 32 / UI 8 / 视觉 8 / 题目包 16） |
| verifier（`verifier/run_verifier.py`） | **100/100 · resolved**；9 闸门全过；30/30 检查通过 |
| oracle 对拍 | 13 条脚本场景 + 700 tick 自适应回放 + restart 重放，**0 差异**；事件 100+ 条 |
| 物理不变量 | 1200 tick：0 越界 / 0 超速 / 0 回发射道 / 场均 ≤2 球 |
| 变异体 | 12/12 被期望检查捕获（`evidence/mutants.json`） |
| 换数据 | C1 改规则 12 项、C2 改布局 + tokens，参考解仍过 |
| 参考图 | 5/5 确定性复现（哈希一致；偶发 ≤15 像素 ±1 级抗锯齿抖动按容差判定）；sha256 记录在 `materials/SHA256SUMS` |
| 跨浏览器 | Chromium 全量通过；Firefox 冒烟通过（`evidence/cross-browser.txt`） |
| 同批去重 | 相同内容哈希 0 |

## 报价与范围（对应投标）

- 报价见投标方案（本包为**已就绪**交付：题面/素材/成品/验收/证据均已完成并实跑）。
- **含**：四件套、参考解、84 条自测、30 项 verifier、oracle、9 闸门、12 变异体、5 参考图与渲染脚本、来源授权、公开仓库与证据；验收口径内 2 轮免费小改。
- **不含**：模型试做/排行榜；真实后端/账号/多人在线/云存档；WebKit/Safari 与真机；音频文件（WebAudio 合成）；帧率/手感基准；跨操作系统逐像素一致（参考图哈希仅针对本机素材）。

## 许可

- 代码（`solution/`、`verifier/`、`materials/render_reference.py`、`identify.py`、测试）：**MIT**，见 `LICENSE`。
- 文档、题面、数据、token、参考图：**CC BY 4.0**（数据可视为 CC0），见 `LICENSE-DOCS.md` 与 `SOURCES_AND_LICENSES.md`。
- 覆盖 AI 模型训练、评测与改写加工；无第三方素材、无真实个人数据/凭证。

---

*ClawHunt #11300 · ORBIT-9 · 交付仓库 <https://github.com/laisy25/clawhunt-11300-orbit9> · 2026-12*
