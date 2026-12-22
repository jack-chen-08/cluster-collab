# LANTERN-15 · 上元谜灯弹球 — 弹球 · Visual Coding 网页游戏（困难）· 出题交付包

> **ClawHunt #11296** ｜ 客户代发「数据采集试点」B1 Visual Coding 造题单 ｜ 场景：**弹球** ｜ 难度：**困难** ｜ 客户子项编号 `#01498`
> **一句话选题**：400×700 上元灯会弹球台——固定 60 Hz 确定性物理 + 双挡板/蓄力发射 + **A/B/C 谜底靶与 8 道原创灯谜**（答对换题、连中三元、答对 6 题灯王赠球）+ 两鼓点（4 击齐鸣）+ 走马灯（6 击灯彩 +1）+ 三灯芯（集齐放河灯开双球）+ 灯油续灯 / 轻推灯晃 / 连击档位；配 5 张参考图、30 条是/否 rubric、9 道闸门、独立 oracle、10 个变异体与全量实跑证据。
> **交付仓库**：https://github.com/laisy25/clawhunt-11296-lantern15 （public；题面、数据、灯谜、视觉、参考成品与测试均为原创，授权见 `SOURCES_AND_LICENSES.md`）

本仓库是**一道完整题目**（不是业务系统）：原始需求（三轮委托演进）+ 输入素材（参考图/数据/题库/token/视觉规格）+ 参考成品（可运行代码 + 构建说明）+ 验收 rubric（视觉/功能/定量，全是/否判据）+ 独立 verifier + 全部实跑证据。四部分同仓，一题一交付。

## 1. 四部分在哪里

| 题目要求的部分 | 交付物 | 说明 |
| --- | --- | --- |
| 1. 原始需求（像真实委托，含多轮演进） | `task/feedback/round-1..3.md`、`task/TASK.md` | 三轮虚构委托（「上元灯会组委会」）：R1 猜灯谜弹球主链 → R2 鼓点/走马灯/灯芯河灯/灯油/连击/连中/赠球/轻晃 + 数据外置 → R3 视觉/移动端/契约/rubric；`TASK.md` 为最终口径（§4–§7） |
| 2. 输入素材 | `materials/` | `data/table.json`（400×700 台面：19 段墙含单向门、2 挡板、2 弹射檐、2 鼓、1 走马灯、3 谜底靶、3 灯芯、双球出生点；全部物理/分值/计时/门槛）、`data/riddles.json`（**8 道原创灯谜**）、`design/tokens.json`（20 色 + 字体栈）、`design/VISUAL_SPEC.md`、5 张参考图 `reference/ref-01..05.png`、`render_reference.py`、`SHA256SUMS`、`README.md` |
| 3. 参考成品（可运行代码 + 构建说明） | `solution/` | 零构建、零外网、零运行时依赖的原生 Web 弹球；`index.html` + `styles.css` + `src/engine.js`/`render.js`/`main.js` + 3 份 JSON；`solution/README.md` 为运行/构建说明；`solution/tests/` 为 91 条自测 |
| 4. 验收 rubric（视觉/功能/定量，是/否可判定） | `docs/RUBRIC.md`、`docs/BLOCKING_CRITERIA.md`、`verifier/` | 30 条是/否、权重 100（视觉 16 / 功能 32 / 定量 48 / 合规 4）、9 条阻断闸门；独立 verifier：30 项检查 + 独立 Python oracle（不 import 参考解）+ 19 条脚本场景 + 700 tick 回放 + 换规则 / 换布局 + 题库 + tokens + 10 个语义变异体 |
| 来源与授权 | `SOURCES_AND_LICENSES.md`、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0） | 全原创、零第三方；授权明确覆盖训练/评测/改写；灯谜与参考图来源可追溯 |
| 证据 | `evidence/` | pytest、verifier 100/100、10/10 变异体、Chromium+Firefox 冒烟、参考图复现、同批去重 0、哈希、环境、截图；`evidence/INDEX.md` 为索引 |

## 2. 快速开始（3 步）

环境：Python 3.10+（实测 3.14）、Node 仅用于工具脚本；运行时零依赖。测试/验收另需 `pytest`、`playwright`（Chromium；跨浏览器冒烟另需 Firefox）、`Pillow`：`pip install -r solution/requirements.txt && python -m playwright install chromium`。

```bash
# 1) 玩参考成品（零构建）
cd solution && python -m http.server 8000 --bind 127.0.0.1
#    浏览器打开 http://127.0.0.1:8000/index.html

# 2) 参考解自测（91 条；约 55 秒）
cd solution && python -m pytest -q

# 3) 独立验收（30 项 / 100 分 / 9 闸门；约 50 秒）
python verifier/run_verifier.py --submission solution --out evidence/verifier-reference.json
```

其余复跑命令（参考图复现、变异体、跨浏览器、去重、指纹、一键重建证据）见 `evidence/INDEX.md` 与 `verifier/README.md`；**原始需求条目 → 实现 → testid → 自动检查 → pytest 用例**的逐条映射见 `docs/REQUIREMENT_MAP.md`。

**验收基线**（作者自测，待验收方在独立环境复跑；环境与版本见 `evidence/env.txt`、`solution/requirements.txt`）：

| 项 | 结果 | 证据 |
| --- | --- | --- |
| pytest | **91 passed**（`evidence/tests.txt`） | 契约 20 / 规则 40 / UI 9 / 视觉 9 / 题目包 13 |
| 独立 verifier | **100/100 · resolved**，30/30、9/9 闸门 | `evidence/verifier-reference.json`、`.txt` |
| 独立 oracle | 19 场景 + 700 tick 回放：**0 差异**；双页一致；restart 一致 | `evidence/verifier-reference.json` B11 |
| 变异体 | **10/10 捕获** | `evidence/mutants.json`、`.txt` |
| 跨浏览器 | Chromium 全流程 PASS + Firefox 冒烟 PASS | `evidence/cross-browser.txt` |
| 参考图复现 | 5/5 `OK`（同环境字节一致或 ≤24 级圆角抖动） | `evidence/render-check.txt` |
| 同批去重 | `identical content files: 0`（对比 #11300/#10047/#10014/#9836/看板等全部兄弟包） | `evidence/cross-check.txt`、`identify.txt` |
| 授权 | MIT + CC BY 4.0 + CC0（素材声明），覆盖训练/评测/改写 | `SOURCES_AND_LICENSES.md` |

## 3. 题目长什么样

- **玩法**：读灯谜卡上的谜面，把球打向 A/B/C 三面谜底靶。答对换题、+500×灯彩×连击档位；答错不扣分但熄灯 30 tick、清连击与连对、不换题。连对 3 题「连中三元」+1200；累计答对 6 题「灯王赠球」+1 球（每局一次，末球也能救）。
- **台面**：两鼓（4 击「鼓点齐鸣」+800）、走马灯（6 击「走马灯转」+1500 且灯彩 +1，上限 ×5）、三灯芯（集齐「放河灯」+1500 并放第二球，最多 2 球）、两弹射檐。每球开始灯彩/走马灯/鼓点/灯芯归零；题目进度与灯油跨球保留。
- **容错**：灯油 2 盏，掉球自动续灯（保留灯彩/走马灯/鼓点/灯芯/连对/题目进度）；用尽后掉球换球。轻推 150 tick 内 3 次「灯晃」直接结束本球（不耗灯油）。
- **三球一局** → 结算 `得分 x · 最佳 y`；BEST 与音效存 `localStorage`。
- **视觉**：上元夜灯会——深靛蓝夜空、朱红灯笼谜底靶、暖金鼓与走马灯、青玉灯芯、梅红弹射檐、河蓝挡板、纸白谜面；桌面三栏 + 移动单列（灯谜卡在桌台上方、触屏四键首屏可达）。
- **难度来源**（真实复杂度，不靠堆长度）：连续物理（4 子步胶囊挡板/圆/线段碰撞）与离散规则在同一 tick 对齐；答题锁/连击窗口/灯晃窗口三种不同计时语义；球权状态机（灯油续灯/换球/多球/奖球/灯晃）；双随机源纪律（仅双球 `vx` 用 `mulberry32`）；数据全外置后换规则/换布局/换题库仍须一致。

## 4. 目录

```
clawhunt-11296/
├─ README.md · DESIGN_NOTES.md · SOURCES_AND_LICENSES.md · LICENSE · LICENSE-DOCS.md · identify.py
├─ task/        TASK.md（最终口径）、feedback/round-1..3.md（三轮委托）
├─ materials/   data/（table.json、riddles.json）、design/（tokens.json、VISUAL_SPEC.md）、
│               reference/（5 张参考图）、render_reference.py、SHA256SUMS、README.md
├─ solution/    index.html、styles.css、src/{engine,render,main}.js、data/、design/、
│               tests/（pytest + Playwright）、README.md、requirements.txt、pytest.ini
├─ docs/        RUBRIC.md（30 条/100 分）、BLOCKING_CRITERIA.md（9 闸门）
├─ verifier/    run_verifier.py（30 项/100 分）、oracle.py（独立规则机）、scenarios.py（19 场景）、
│               cross_browser_smoke.py、mutants/apply_mutants.py（10 变异体）、custom_data/（换规则/布局/题库/tokens）
└─ evidence/    tests.txt、verifier-reference.{json,txt}、mutants.{json,txt}、cross-browser.txt、
                render-check.txt、cross-check.txt、identify.txt、env.txt、sha256sums.txt、INDEX.md、screenshots/、run_all.py
```

## 5. 与同批交付的差异（不重复）

同系列已有 **#11300（ORBIT-9 · 深空星环弹球台）**、#10047（霓虹贪吃蛇）、#10014（潮汐塔防）、#9836（屋檐平台跳跃）等；本题在**选题、玩法、数据、视觉**四个维度均不同：

- **选题**：上元灯会 × 猜灯谜弹球（#11300 为深空观测站弹球台）。
- **玩法**：#11300 是「掉落靶银行 + 三航道 + 跃迁靶双球」；本题是**谜底靶答题**（题库驱动、答对换题、连中三元、灯王赠球）+ 鼓点 + 走马灯 + 三灯芯放河灯 + 灯油续灯；数值/窗口/档位（75 tick / `[1,1,1,2,2,2,3,3,3,3]` / 灯油 2 / 谜题 6 题赠球）也全部不同。
- **数据**：台面 400×700（#11300 为 360×640）、实体集合与坐标全部重新设计；新增同批唯一的 `riddles.json` 原创题库。
- **视觉**：上元夜灯会（靛蓝/朱红/暖金/青玉/梅红/河蓝；纸灯、鼓、走马灯、河灯）对深空霓虹（青/品红/青柠/紫）；20 色 token 与 5 张参考图全部重绘。
- 机器校验：`identify.py` / `solution/tests/cross_check.py` 与全部同批兄弟包逐内容哈希比对，**0 个相同内容文件**；更多说明见 `DESIGN_NOTES.md`。

## 6. 授权与合规

- **全原创、零第三方素材、零真实生产数据、零个人隐私、零凭证**；灯谜、数据、视觉、参考图、题面、rubric、验收器均为本题原创；参考图由参考解渲染，来源可追溯。
- 代码 **MIT**（`LICENSE`）；题目内容与文档 **CC BY 4.0**（`LICENSE-DOCS.md`）；**明确覆盖 AI 模型训练、评测、基准与改写加工/衍生题目生成**，保留署名即可；无「仅限非商业」「禁止衍生」等附加限制。
- 运行时零第三方库/字体/图片/音频；系统字体栈 + Canvas 自绘 + WebAudio 合成音效。

## 7. 不含 / 边界

- 不含模型试做、排行榜与评分服务；不含后端、账号、多人、云存档；不含 WebKit/Safari 与真机验证（仅 Chromium 全量 + Firefox 冒烟）；不含帧率/手感基准；不含跨系统逐像素一致（参考图容差见 `materials/render_reference.py`）。
- 不含任何真实客户信息或第三方素材；三轮委托为虚构模拟，如与真实项目雷同纯属巧合。
- 验收口径以 `task/TASK.md` §4–§7、`docs/RUBRIC.md`、`docs/BLOCKING_CRITERIA.md` 为准；复跑与证据见 `evidence/INDEX.md`。
