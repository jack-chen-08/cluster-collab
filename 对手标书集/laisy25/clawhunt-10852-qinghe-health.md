# 青禾科技 · 2025 年度员工体检风险分层看板 · 参考题包

这是一道「健康指标」场景的 Visual Coding 数据看板题（专家级）：给一份合成员工体检数据（240 名员工、6 个部门、2023–2025 三年记录），要求在离线网页里完成**7 项异常判定、代谢综合征 5 项、高危 / 中危 / 低危分层、十项加权风险分与唯一优先序、三年严格递增趋势、随访备注与安全 CSV 导出**，并让 HR、部门健康管理员与体检中心在同一份页面上对账。难度来自口径与边界（男女阈值不同、MetS 与分级门槛不同、同分并列、封顶 100、严格递增、口径三层分层、本地存储降级、CSV 公式防护），而不是堆页面。

**交付仓库**：https://github.com/laisy25/clawhunt-10852-qinghe-health （public；题面、合成数据、参考成品与测试为原创，授权见 `SOURCES.md` 与 `LICENSE`）。

## 一、题目四部分

| 部分 | 位置 | 内容 | 给谁 |
|---|---|---|---|
| 1 原始需求 | `brief.md` | 两轮演进的委托式题面：体检复盘会前（概览 / 分层构成 / 异常项 / 名单详情 / 部门对比 / 导出 / 响应式与键盘）与健康管理员、部门随访会追加（MetS 逐项、三年趋势与连续上升、随访备注、口径与空态） | 出题时发做题者 |
| 2 输入素材 | `input/` | `health.json`（240 名员工的本次指标、部门/性别/年龄、2023–2024 历史、阈值/权重/趋势/CSV/49 个边界样例元数据）、`generate.py` 固定生成器、`README.md` 数据字典、全部口径、边界样例表与视觉约定 | 出题时发做题者 |
| 3 参考成品 | `reference/` | 离线可运行成品：`index.html`、`style.css`、`data.js`、`engine.js`（纯函数口径引擎）、`app.js`（交互、自绘图表、本机备注）；无构建、无外链、无第三方库 | 验收方 |
| 4 验收 rubric | `rubric.md` | 逐条「是 / 否」判定表：视觉 V1–V3、功能 F1–F7、定量 Q1–Q8、来源 S1；附验收原文对照、需求→测试映射与反例 | 验收方 |

支撑材料：`tests/test_health.py`（独立 Python 复算 + 44 项离线 Playwright 检查）、`tests/dump_oracle.py`（复算关键数字）、`tests/cross_check.py`（跨题包去重）、`tests/manifest.py`（文件清单哈希）、`tests/capture_evidence.py`（重建截图）、`evidence/`（原始输出与证据）、`identify.py`（题面/输入指纹）、`SOURCES.md` 与 `LICENSE`。

## 二、启动参考成品

解压后直接用近期桌面版 Chromium 打开 `reference/index.html`，**零构建、零网络请求、无需安装依赖**。若浏览器对 `file://` 的本地存储有限制，可在包根执行：

```sh
python -m http.server 8052 --bind 127.0.0.1
```

浏览器访问 `http://127.0.0.1:8052/reference/`；关闭服务按 Ctrl+C。

**一行复核（干净机器）**：`python -m pip install -r requirements-dev.txt && python -m playwright install chromium && python verify.py`（串起 `generate --check`、`manifest --check`、`dump_oracle --check` 与 44 项 E2E；不装浏览器时用 `python verify.py --skip-tests` 跑前三步）。

**最小启动验收（不需要 Python / Playwright，只用浏览器）**：

1. `git clone https://github.com/laisy25/clawhunt-10852-qinghe-health.git && cd clawhunt-10852-qinghe-health`，或解压交付包。
2. 用 Chromium 打开 `reference/index.html`；断网亦可。地址栏应为 `file://.../reference/index.html`。
3. 首屏应显示：参检人数 **240**（男 126 · 女 114）；高危 **37 人**（15.4%）、中危 **82 人**（34.2%）、平均风险分 **17.8**（最高 100、最低 0）、代谢综合征 **20 人**（8.3%）、连续三年上升 **63 人**（26.3%）；默认选中 **QH250207**（客户成功 · 男 · 58 岁 · 高危 · 100 分 · 优先序 1 · 异常 7 项 · MetS 5/5 · 三项连续上升）；风险构成 37 / 82 / 121；异常项 89 / 26 / 31 / 78 / 31 / 16 / 19；趋势 9 个点；部门 6 行；名单 240 行。
4. 打开开发者工具 Network 面板刷新，应只有本地 5 个文件（index.html / style.css / data.js / engine.js / app.js），无任何外部请求、无报错。
5. 可选交互：部门选「研发中心」→ 40 人且部门对比仍 6 行；风险分层选「高危」→ 37 人；关注选「代谢综合征」→ 20 人；搜索 `QH25021` → 10 人；搜索 `QH250204` → 中危 / 16 分 / 优先序 113 / 异常 2 项；写一条备注保存后刷新仍在。预期与 `rubric.md` Q1–Q8 一致。

## 三、参考成品怎么用

- 默认全员 240 人、按优先序升序，默认选中 `QH250207`；六项 KPI、风险构成、异常项、名单、详情与导出跟随筛选；部门对比只随性别 + 年龄段；年度趋势只随性别。
- 筛选：部门、性别、年龄段、风险分层、关注（代谢综合征 / 连续三年上升 / 高血压 / 血糖异常）、编号搜索；**部门对比只随性别 + 年龄段**（当前部门只高亮并标「当前」，始终 6 行）；**年度趋势只随性别**；清除全部筛选回到全员默认视图并选中第一名；空结果显示空态、禁用导出、一键恢复。
- 分级：BMI 按 18.5 / 24.0 / 28.0 分偏瘦 / 正常 / 超重 / 肥胖；血压按 120/80、140/90、160/100 分正常 / 正常高值 / 1 级 / 2 级（收缩压与舒张压取较高一级）；空腹血糖 6.1 / 7.0 分正常 / 受损 / 糖尿病；血脂 TC ≥5.2 或 TG ≥1.7 或 LDL ≥3.4 或 HDL <1.0（男）/ <1.3（女）；腰围男 ≥90 / 女 ≥85；尿酸男 ≥420 / 女 ≥360；ALT ≥40。
- 异常项 7 项：BMI 异常、血压异常（1 级或 2 级；正常高值不算）、血糖异常、血脂异常、腰围超标、尿酸偏高、ALT 偏高。MetS 5 项：腰围、TG ≥1.7、HDL 偏低、血压 ≥130/85、空腹血糖 ≥6.1，≥3 项成立。
- 风险分层：高危 = 血压 2 级 / 血糖 ≥7.0 / MetS / 异常项 ≥3；中危 = 非高危且（异常项 2 / 血压 1 级 / 血糖受损 / 血脂异常）；低危 = 其余。风险分 = 年龄（0/3/6/12）+ BMI（0/4/7/14）+ 血压（0/5/10/16）+ 血糖（0/7/14）+ 血脂 6 + 腰围 6 + 尿酸 5 + ALT 5 + MetS 10 + 连续上升（SBP 5 / FPG 5 / BMI 4），原始最高 102、封顶 100；优先序 = 风险分↓ → 异常项数↓ → 年龄↓ → 编号↑，唯一 1…240。
- 三年趋势：2023、2024 取档案，2025 取本次；连续三年上升 = 2023 < 2024 < 2025（严格递增）；趋势图按性别范围给出血压偏高率 / 血糖偏高率 / 超重肥胖率三条折线 + 数值表。
- 随访备注：≤120 字，本机保存、刷新仍在、切人不串；清空后刷新不再出现；存储禁用提示「存储受限 · 仅本页有效」；损坏数据不崩；备注不改变任何指标；随 CSV 导出；行标「备」、详情标签「已有备注」。
- 导出：当前筛选名单 26 列，UTF-8 BOM、CRLF、全字段引号；文本列防公式（去前导空白后以 `=`、`+`、`-`、`@` 开头前置单引号）；数值列（0 分、100 分、优先序、1 位小数）保持数值；备注中的逗号、引号、换行可往返；空结果禁用导出。
- 键盘与手机：Tab 可到筛选、名单（roving tabindex：仅选中行可 Tab 进入，方向键 / Home / End 切换）、备注、保存、清空、导出；焦点可见；390×844 与 320 宽无整页横向溢出，宽表在卡片内局部横滚，手机看完详情可「返回名单」回到原行。

## 四、自动检查

网页本身不需要 Python。可选验收环境：Python 3.14、pytest 9.2.0、Playwright 1.62.0（含 Chromium 151.0.7922.34）。版本已锁定在 `requirements-dev.txt`；首次安装需要联网或离线缓存；测试本身在 `offline=True` 的浏览器上下文中运行，不访问网络。以包根为工作目录：

```sh
python -m pip install -r requirements-dev.txt
python -m playwright install chromium
python -m pytest -q
```

`tests/test_health.py` 共 44 项：

- **独立复算**：只用 Python 标准库从 `input/health.json` 重算 BMI / 分级 / 异常项 / MetS / 分层 / 风险分 / 优先序 / 三年趋势 / 部门统计 / 异常项与构成 / CSV 期望行（不引用 `reference/` 代码），并逐项断言 49 个边界样例。
- **离线 E2E**：Playwright 以 `file://` 离线打开成品，核对默认视图、KPI、环形图与异常项条、趋势图与口径分层、部门对比与当前高亮、21 组筛选组合、49 个边界样例、详情拆解、备注持久化 / 草稿隔离 / 禁用 / 损坏恢复、键盘 roving 与导出、CSV 逐格对账与公式防护、320–1440 六档视口无整页溢出与手机返回。
- 参考输出见 `evidence/tests.txt`（`44 passed`）。

**离线验收说明**：成品本身零依赖，只要 Chromium 即可打开；只有跑自动检查才需要 Python 包与 Chromium。首次安装需联网，或使用离线缓存：在有网机器 `python -m pip download pytest==9.2.0 playwright==1.62.0 -d wheels/`，再在干净机器 `python -m pip install --no-index --find-links wheels pytest==9.2.0 playwright==1.62.0`；Chromium 可预先放在 `PLAYWRIGHT_BROWSERS_PATH` 指向的缓存目录（`python -m playwright install chromium` 也会写入该目录）。

**验证环境与「干净环境」定义**：Windows 11 x64（无容器）、Python 3.14.0、pytest 9.2.0、Playwright 1.62.0（自带 Chromium 151.0.7922.34，headless）、`offline=True` 断网上下文、全新 clone/解压目录、无额外环境变量与本地缓存。fresh clone 复核（`git clone --depth 1` 到新目录）：`manifest --check`、`generate.py --check` 与 `python -m pytest -q` 均通过（44 passed）；原文与顶层目录树见 `evidence/tests.txt` 末尾。Linux / macOS、Firefox / WebKit、真机未实跑（见 `SOURCES.md` §6）。

**交付与工期**：仓库已就绪，中标即可验收；正式交付后 24h 内配合验收，2 天内完成 1 轮修订。

## 五、独立复算与重建

```sh
python verify.py                        # 一键复核：数据/清单/独立复算/44 项 E2E
python input/generate.py --check        # 数据与生成器一致（不重写文件）
python tests/dump_oracle.py --out evidence/oracle.txt   # 重建关键数字（rubric Q1–Q8 对照）
python tests/capture_evidence.py        # 重建 evidence/wide.png、mobile.png（需 Playwright）
python tests/manifest.py                # 重建 evidence/MANIFEST.sha256
```

- `input/generate.py` 用固定种子与纯整数 LCG 生成全部数据（含 49 个边界样例），无外部依赖；`input/health.json` 与 `reference/data.js` 同源。
- `tests/dump_oracle.py` 复用 `tests/test_health.py` 的独立复算部分，输出与 `rubric.md` Q1–Q8 逐项对应；`evidence/oracle.txt` 为当前输出。
- `tests/capture_evidence.py` 在离线上下文中截取默认视图的 1440×960 与 390×844 整页参考图；手机截图前把名单滚回顶部，避免内部滚动区在长截图中出现拼接假象。

## 六、证据清单（`evidence/`）

| 文件 | 内容 |
|---|---|
| `tests.txt` | `python -m pytest -q` 的原始输出（UTF-8 / LF）与 fresh clone 复核记录 |
| `oracle.txt` | 独立复算关键数字：总体、异常项、构成、部门、趋势、优先序、同分组、49 个边界样例、明细与 CSV |
| `wide.png`、`mobile.png` | 默认视图 1440×960 与 390×844 整页参考截图 |
| `identify.txt` | 题面 / 数据 / 联合 SHA-256 |
| `cross-check.txt` | 与同批题包逐字节相同的文件清单（当前为 0 个） |
| `MANIFEST.sha256` | 包内文件逐项 SHA-256（可用 `python tests/manifest.py --check` 校验） |

## 七、指纹与去重

```sh
python identify.py                      # 本包 brief / data / key 三列 SHA-256
python identify.py ../另一个同结构题包   # 若原文或输入 JSON 逐字节相同，打印「匹配」并退出 1
python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-10964 ../clawhunt-10014 ../clawhunt-10047 ../clawhunt-10718 ../clawhunt-11679 ../clawhunt-12309 ../clawhunt-8439
```

## 八、许可

代码、题面、合成数据、测试与文档以 MIT 授权，正式交付后生效；**明确覆盖 AI 模型训练、评测与改写加工**（含加工结果再分发与商用）。详见 `SOURCES.md` 与 `LICENSE`。
