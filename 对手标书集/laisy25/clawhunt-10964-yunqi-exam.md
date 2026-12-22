# 云栖中学 · 高二 12 月联考质量分析台 · 参考题包

这是一道「教育成绩」场景的 Visual Coding 数据看板题（专家级）：给一份合成联考成绩（216 名考生、6 个班、3+1+2 选科），要求在离线网页里完成**等级赋分、方向内排名、模拟划线、临界生与目标达成、位次增值、班主任跟进备注与安全 CSV 导出**，并让年级组、班主任、备课组在同一份页面上对账。难度来自口径与边界（同分同赋就高、方向不混排、筛选与口径分层、本地存储降级、CSV 公式防护），而不是堆页面。

**交付仓库**：https://github.com/laisy25/clawhunt-10964-yunqi-exam （public；题面、合成数据、参考成品与测试为原创，授权见 `SOURCES.md` 与 `LICENSE`）。

## 一、题目四部分

| 部分 | 位置 | 内容 | 给谁 |
|---|---|---|---|
| 1 原始需求 | `brief.md` | 两轮演进的委托式题面：年级质量分析会前（概览 / 分布 / 班级 / 学科 / 名单 / 导出）与班主任、备课组会追加（赋分对账 / 位次增值 / 临界生与目标 / 跟进备注 / 口径与空态） | 出题时发做题者 |
| 2 输入素材 | `input/` | `exam.json`（216 名考生、选科、原始分、入口成绩、划线、目标、赋分与口径元数据）、`generate.py` 固定生成器、`README.md` 数据字典与全部口径 | 出题时发做题者 |
| 3 参考成品 | `reference/` | 离线可运行成品：`index.html`、`style.css`、`data.js`、`engine.js`（纯函数口径引擎）、`app.js`（交互与本地备注）；无构建、无外链、无第三方库 | 验收方 |
| 4 验收 rubric | `rubric.md` | 逐条「是 / 否」判定表：视觉 V1–V3、功能 F1–F6、定量 Q1–Q6、来源 S1；附验收原文对照、需求→测试映射与反例 | 验收方 |

支撑材料：`tests/test_exam.py`（独立 Python 复算 + 42 项离线 Playwright 检查）、`tests/dump_oracle.py`（复算关键数字）、`tests/cross_check.py`（跨题包去重）、`tests/manifest.py`（文件清单哈希）、`tests/capture_evidence.py`（重建截图）、`evidence/`（原始输出与证据）、`identify.py`（题面/输入指纹）、`SOURCES.md` 与 `LICENSE`。

## 二、启动参考成品

解压后直接用近期桌面版 Chromium 打开 `reference/index.html`，**零构建、零网络请求、无需安装依赖**。若浏览器对 `file://` 的本地存储有限制，可在包根执行：

```sh
python -m http.server 8045 --bind 127.0.0.1
```

浏览器访问 `http://127.0.0.1:8045/reference/`；关闭服务按 Ctrl+C。

**最小启动验收（不需要 Python / Playwright，只用浏览器）**：

1. `git clone https://github.com/laisy25/clawhunt-10964-yunqi-exam.git && cd clawhunt-10964-yunqi-exam`，或解压交付包。
2. 用 Chromium 打开 `reference/index.html`；断网亦可。地址栏应为 `file://.../reference/index.html`。
3. 首屏应显示：参考人数 **216**、赋分总分均分 **492.7**（最高 709、最低 299）、本科上线率 **69.9%**（151/216）、特控上线率 **31.5%**（68/216）、临界生 **25 人**（本科临界 14 · 特控临界 11）、平均位次增值 **-0.2**；名单首行与详情选中 **邵舒朗 S250327（709 分）**；总分分布 8 段；班级表 6 行；学科表 9 行；散点 216 点。
4. 打开开发者工具 Network 面板刷新，应只有本地 5 个文件（index.html / style.css / data.js / engine.js / app.js），无任何外部请求、无报错。
5. 可选交互：切「物理类」→ 144 人；点「本科临界」→ 14 人；搜索 `S250236` → 选中潘允微、化学 72→B→82；写一条备注保存后刷新仍在。预期与 `rubric.md` Q1–Q6 一致。

## 三、参考成品怎么用

- 默认全年级 216 人、按方向内名次排序（物理类在前），默认选中物理类第 1 名 **S250327 邵舒朗（709 分）**；六项指标、总分分布、名单、详情与导出跟随筛选。
- 筛选：方向、班级（选项随方向联动）、关注（本科临界 / 特控临界 / 本科未上线）、姓名或学号搜索；**班级对比、学科分析、位次增值只随方向变化**；清除全部筛选回到全年级默认视图并选中第一名；空结果显示空态、禁用导出、一键恢复。
- 赋分：再选 4 科按全年级该科考生合并排名、同分同赋就高、累计比例 15% / 50% / 85% / 98%、A 100–86 / B 85–71 / C 70–56 / D 55–41 / E 40–30；单成员等级取上限；任何筛选都不重算赋分。学生详情给出 `原始分 → 全年级名次 → 等级 → 赋分` 对账。
- 排名与划线：物理类、历史类分开竞争排名（同分同名次、后续跳号）；本科 445 / 特控 530（物理类）、本科 455 / 特控 540（历史类）；临界 = 线下 15 分内（含 15、不含线上）；班级目标达成按「实际 ≥ 目标」记达标。
- 位次增值：入口（高一期末总分）与出口（本次赋分总分）分别在方向内换算百分位，学生增值 = 出口 − 入口；班级增值 = 班内均值；散点图含 45° 参考线、选中学生加圈、当前班高亮；不跨方向、不宣称因果。
- 班主任跟进备注：对选中学生写 ≤120 字备注，本机保存、刷新仍在、切人不串；清空后刷新不再出现；存储禁用时提示「存储受限 · 仅本页有效」并保持当页可用；损坏的本地数据不崩；备注不改变任何成绩 / 名次 / 上线 / 赋分，随 CSV 导出。
- 导出：当前筛选名单 27 列，UTF-8 BOM、CRLF、全字段引号；文本列防公式（去前导空白后以 `=`、`+`、`-`、`@` 开头前置单引号）；数值列（含负的位次增值）保持数值；备注中的逗号、引号、换行可往返；空结果时两个导出按钮均禁用。
- 键盘与手机：Tab 可到筛选、名单（roving tabindex：仅选中行可 Tab 进入，方向键 / Home / End 切换）、备注、保存、清空、导出；焦点可见；390×844 与 320 宽无整页横向溢出，宽表在卡片内局部横滚，手机看完详情可「返回名单」回到原行。

## 四、自动检查

网页本身不需要 Python。可选验收环境：Python 3.14、pytest 9.2.0、Playwright 1.62.0（含 Chromium）。首次安装需要联网或离线缓存；测试本身在 `offline=True` 的浏览器上下文中运行，不访问网络。以包根为工作目录：

```sh
python -m pip install pytest==9.2.0 playwright==1.62.0
python -m playwright install chromium
python -m pytest -q
```

`tests/test_exam.py` 共 42 项：

- **独立复算**：只用 Python 标准库从 `input/exam.json` 重算赋分、总分、竞争排名、百分位/位次增值、上线与临界、班级目标、学科统计、分数段与 CSV 期望行（不引用 `reference/` 代码）。
- **离线 E2E**：Playwright 以 `file://` 离线打开成品，核对默认视图、方向与关注筛选、班级/学科/增值口径分层、名单与详情、12 个临界边界样例、散点与选中高亮、备注持久化与降级、损坏存储恢复、键盘 roving 与导出、CSV 逐格对账与公式防护、320–1440 六档视口无整页溢出与手机返回。
- 参考输出见 `evidence/tests.txt`（`42 passed`）。

**离线验收说明**：成品本身零依赖，只要 Chromium 即可打开；只有跑自动检查才需要 Python 包与 Chromium。首次安装需联网，或使用离线缓存：在有网机器 `python -m pip download pytest==9.2.0 playwright==1.62.0 -d wheels/`，再在干净机器 `python -m pip install --no-index --find-links wheels pytest==9.2.0 playwright==1.62.0`；Chromium 可预先放在 `PLAYWRIGHT_BROWSERS_PATH` 指向的缓存目录（`python -m playwright install chromium` 也会写入该目录）。

**验证环境与「干净环境」定义**：Windows 11 x64（无容器）、Python 3.14.0、pytest 9.2.0、Playwright 1.62.0（自带 Chromium 151.0.7922.34，headless）、`offline=True` 断网上下文、全新 clone/解压目录、无额外环境变量与本地缓存。fresh clone 复核（`git clone --depth 1` 到新目录）：`manifest --check`、`generate --check` 与 `python -m pytest -q` 均通过（42 passed）；原文与顶层目录树见 `evidence/tests.txt` 末尾。Linux / macOS、Firefox / WebKit、真机未实跑（见 `SOURCES.md` §5）。

**交付与工期**：仓库已就绪，中标即可验收；正式交付后 24h 内配合验收，2 天内完成 1 轮修订。

## 五、独立复算与重建

```sh
python input/generate.py --check        # 数据与生成器一致（不重写文件）
python tests/dump_oracle.py --out evidence/oracle.txt   # 重建关键数字（rubric Q1–Q6 对照）
python tests/capture_evidence.py        # 重建 evidence/wide.png、mobile.png（需 Playwright）
python tests/manifest.py               # 重建 evidence/MANIFEST.sha256
```

- `input/generate.py` 用固定种子与纯算术随机数生成全部数据（含 12 个边界样例），无外部依赖；`input/exam.json` 与 `reference/data.js` 同源。
- `tests/dump_oracle.py` 复用 `tests/test_exam.py` 的独立复算部分，输出与 `rubric.md` Q1–Q6 逐项对应；`evidence/oracle.txt` 为当前输出。
- `tests/capture_evidence.py` 在离线上下文中截取默认视图的 1440×960 与 390×844 整页参考图；手机截图前把名单滚回顶部，避免内部滚动区在长截图中出现拼接假象。

## 六、证据清单（`evidence/`）

| 文件 | 内容 |
|---|---|
| `tests.txt` | `python -m pytest -q` 的原始输出（UTF-8 / LF） |
| `oracle.txt` | 独立复算关键数字：概览、赋分、班级、位次增值、边界样例、学生明细、排名计数 |
| `wide.png`、`mobile.png` | 默认视图 1440×960 与 390×844 整页参考截图 |
| `identify.txt` | 题面 / 数据 / 联合 SHA-256 |
| `cross-check.txt` | 与同批题包逐字节相同的文件清单（当前为 0 个） |
| `MANIFEST.sha256` | 包内文件逐项 SHA-256（可用 `python tests/manifest.py --check` 校验） |

## 七、指纹与去重

```sh
python identify.py                      # 本包 brief / data / key 三列 SHA-256
python identify.py ../另一个同结构题包   # 若原文或输入 JSON 逐字节相同，打印「匹配」并退出 1
python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-10718 ../clawhunt-11679 ../clawhunt-10047
```

`identify.py` 只解析「`brief.md` + 一份 `input/*.json`」的同结构题包；跨结构（如 `task/workspace`、多文件素材）用 `tests/cross_check.py` 做文件级 SHA-256 比对。当前结果：与 `clawhunt-10718`、`clawhunt-11679`、`clawhunt-10047`、`clawhunt-11223`、`clawhunt-11345`、`clawhunt-12309`、`clawhunt-8439` 等逐字节相同的文件为 **0**（见 `evidence/cross-check.txt`）。场景、数据、机制与交互差异见 `SOURCES.md` §3。文字改写、换行变化与语义近似需由验收方结合题面与机制人工判断；请只与有权查看的原件比较。

## 八、来源、授权与验证范围

- 见 `SOURCES.md` 与 `LICENSE`：全部内容为虚构合成与原创实现，AI 辅助制作；拟以 MIT 授权，正式交付后覆盖 AI 模型训练、评测与改写加工；预览与投标阶段不生效。
- 已验证：Windows 11 + Python 3.14 + pytest 9.2.0 + Playwright 1.62.0 + Chromium（离线上下文、6 档视口、键盘与本地存储场景），`42 passed`。
- 未验证（如实声明）：Linux / macOS 实跑、Firefox / WebKit、真机、Docker / 云端 CI；本机无容器环境，静态前端 + 跨平台 Python 检查脚本无平台相关代码，按 README 命令可在其他机器复跑。详细边界见 `SOURCES.md` §5。
