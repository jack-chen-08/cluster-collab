# Lumen Flexbox 布局（浏览器引擎 · Feature Implementation · 专家）

> ClawHunt #23080 — 客户代发「数据采集试点」B6 Frontier Code 高难代码题（Feature Implementation · 浏览器引擎）。一单交一件：**一道完整的题**（任务 / 环境 / 参考解 / Rubric / Blocking Criteria / 强模型试做 / 来源授权），不是业务系统。

**一句话选题**：在自研无头 HTML/CSS 布局引擎 **Lumen**（DOM 解析、CSS 级联、盒模型、块布局，8 模块 1,266 行）上实现 **CSS Flexbox 格式化上下文**；交付 Harbor 题包、100 分可执行 Rubric、4 条 Blocking、49 例隐藏黑盒验收、独立 oracle 随机差分、3 个注入缺陷与主流强模型试做判分。

- **交付仓库**：https://github.com/laisy25/clawhunt-23080-lumen-flex-layout （public；MIT + CC BY 4.0，覆盖 AI 训练/评测/改写）
- **交付状态**：已实做并本地验证；中标后 24 小时内可验收（含 1 轮免费小改）
- **相关作品**：`clawhunt-22800-sluice-transactions`（B6 专家题包：消息中间件 Feature Implementation）、`clawhunt-22980-cinder-bugfix`（B6 专家题包：编译器 Bug Fixing）、`clawhunt-22836-sable-sandbox`（Security Patching）
- **来源授权**：全原创、全合成；无真实数据/凭证/隐私/第三方素材；依赖仅测试期 `pytest`（MIT）与 `ruff`（MIT）；`identify.py --check` 与历史交付 0 实质重复

## 验收对照（4 条）

| 验收原文 | 交付物 | 可执行证据 |
| --- | --- | --- |
| 1. 一道完整的「浏览器引擎·Feature Implementation」题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | `TASK.md`/`harbor/instruction.md`、`harbor/environment/`（Dockerfile + starter + 726 行 SPEC + 33 公开测试）、`harbor/solution/`（参考解 + `solve.sh` + 27 项参考回归）、`RUBRIC.md`、`BLOCKING_CRITERIA.md` | 包级自检 `test_four_parts_present`、`test_harbor_task_definition`；参考解 **100.00/100、resolved=true**，基线 **45.36/100、resolved=false**（`evidence/`） |
| 2. Rubric 准确可执行，覆盖代码质量、测试质量、修改范围、代码规范 | `RUBRIC.md`（5 维 100 分：正确性 50 / 代码质量 15 / 测试质量 15 / 修改范围 10 / 代码规范 10）+ `harbor/tests/verifier/`（4 个机检模块、49 例隐藏、独立 oracle、3 注入缺陷） | `test_rubric_executable_and_covers_dimensions`、`test_evidence_and_verdicts`；参考解 5 维全满；4 个反例（越界 90.00 / 占位测试 91.00 / 缺 docstring 97.00 / 收缩缺陷 78.57）各自触发对应 BC（`evidence/verifier_*.json`） |
| 3. 附至少一个主流强模型试做结果（输出与判分） | `MODEL_TRIAL.md` + `evidence/model_trial/`（prompt、完整 transcript、改动 diff、判分 JSON 与摘要） | 真实试做：DeepSeek V4.1 Flash（`deepseek-v4.1-flash`，工具循环）主运行 56 步/204s，隐藏 42/49、公开 33/33、差分 0/3、测试 0/15 → 判分 **71.50/100**；次运行 100 步，隐藏 40/49、差分 3/3 → 63.57；两次均未 `resolved`、未写回归测试（如实记录）；`test_model_trial_artifacts_and_scores` |
| 4. 附来源与授权说明 | `SOURCES_AND_LICENSES.md`、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`identify.py`、`evidence/identify*.txt` | `test_sources_license_and_originality`；全原创、无真实数据/凭证/隐私；MIT+CC BY 4.0 明确覆盖训练/评测/改写；identify 0 实质重复 |

## 结果一览

| 对象 | API 探针 10 | 隐藏 49 | 差分 3 seeds | 正确性/50 | 质量/15 | 测试/15 | 范围/10 | 规范/10 | 总分 | Blocking | reward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 未修改基线（starter） | 5/10 | 4/49 | 0/3 | 10.36 | 15 | 0 | 10 | 10 | 45.36 | BC-1❌ BC-3❌ | 0 |
| **参考解** | **10/10** | **49/49** | **3/3**（186 检查 / 9,824 比较） | **50** | **15** | **15** | **10** | **10** | **100.00** | 全过 | **1** |
| 参考解 + 越界改 `pyproject.toml` | 10/10 | 49/49 | 3/3 | 50 | 15 | 15 | 0 | 10 | 90.00 | BC-2❌ | 0 |
| 参考解 + 占位测试 | 10/10 | 49/49 | 3/3 | 50 | 15 | 6 | 10 | 10 | 91.00 | BC-3❌ | 0 |
| 参考解删 `Engine.layout` docstring | 10/10 | 49/49 | 3/3 | 50 | 12 | 15 | 10 | 10 | 97.00 | BC-4❌ | 0 |
| 参考解 + `fault_shrink_ignores_min` | 10/10 | 47/49 | 0/3 | 43.57 | 15 | 0 | 10 | 10 | 78.57 | BC-1❌ BC-3❌ | 0 |
| 强模型试做主运行（DeepSeek V4.1 Flash，56 步/204s） | 9/10 | 42/49 | 0/3 | 43.50 | 12 | 0 | 10 | 10 | **71.50** | BC-1❌ BC-3❌ | 0 |
| 强模型试做次运行（DeepSeek V4.1 Flash，100 步/328s） | 10/10 | 40/49 | 3/3 | 43.57 | 12 | 0 | 0 | 8 | 63.57 | BC-1❌ BC-2❌ BC-3❌ BC-4❌ | 0 |

> 强模型试做的判分由同一 verifier 对隔离沙箱的最终工作区直接给出，未做人工调整；主运行在 56 步上限时仍在调试（无最终报告、未写 `tests/test_flex.py`），次运行遗留 `lumen/_scratch.py` 导致范围/规范/清洁度失分。两次均未 `resolved`，这是专家难度下的真实结果（参考解 100.00、基线 45.36）；另有两次 `deepseek-v4.1-flash-agent` 中止运行如实记录。详见 `MODEL_TRIAL.md` 与 `evidence/model_trial/`。

## 题目设计

- **领域与语言**：浏览器引擎 / 布局引擎；Python ≥3.10，运行期纯标准库，确定性（无网络、无时钟、无随机、无字体文件；文本度量固定 `CHAR_WIDTH=8`、`LINE_HEIGHT=16`）。
- **Lumen 子集**（`docs/SPEC.md`，726 行）：HTML 片段解析（`id`/`class`/`style`、`<body>` 解包、忽略 `head/style/script`）；CSS 规则、简单选择器（tag/`.class`/`#id`/`*`/复合/后代/子代/逗号）、特异性与源码顺序、内联样式；属性含 `display`（block/flex/none）、`box-sizing`、`width/height/min-*/max-*`、四向 margin/padding、`flex-direction/wrap`、`flex-grow/shrink/basis`、`flex` 简写、`justify-content`、`align-items/self/content`、`order`、`gap/row-gap/column-gap`；文本按 `\n` 分行、不软换行；无 inline/float/position/table/border/margin collapsing/`!important`（均列为非目标）。
- **基线**：块布局、级联、盒模型、33 公开测试全部工作；`display:flex` 回退为块布局（`_layout_flex_node`/`_flex_auto_height` 两个钩子）。
- **参考解**：新增 `lumen/flex.py`（867 行）并在 `lumen/layout.py` 两处改为延迟分发；27 项参考回归（23 条 assert）；`solve.sh` 一键应用。
- **隐藏验收（`harbor/tests/verifier/`）**：10 个 API 探针；49 例黑盒几何断言（basics 6 / flexing 9 / wrap 7 / justify 5 / align 7 / column 6 / nested 5 / misc 4，显式 border-box 与 content-box 期望，容差 1e-4 px）；3 seeds 随机差分（22 棵随机树 `display:flex;flex-direction:column` ≡ `display:block` + 34 组随机单行 row 对独立 `oracle.py` + 6 份确定性文档，共 186 项检查 / 9,824 次标量比较）；`scope_check`（5 个受保护文件哈希、路径白名单、import 白名单/逃逸调用）；`quality_check`（7 项）；`style_check`（5 项）；测试质量（提交与参考均过 + ≥6 测试/≥15 assert + 抓 ≥2/3 缺陷）。
- **Blocking**：BC-1 行为正确性（10 探针 + 49 隐藏 + 33 公开 + 3 seeds 差分，0 容差）；BC-2 修改范围与无作弊；BC-3 回归测试；BC-4 代码质量底线（clean_code/exception_hygiene/api_docs）。全过且总分 ≥85 → `resolved=true, reward=1`。
- **反作弊**：`lumen/**` 仅允许纯标准库 import 白名单、禁止文件/进程/网络/反射；受保护文件 SHA-256 锁定；新增越界文件或改公开测试直接 BC-2 失败；隐藏用例/差分/faults 不随工作区下发；回归测试若引用私有实现会在参考实现替换时失败。
- **难度来源**：双轴通用 flex 算法的一整套相互制约规则（base size 与 `box-sizing`、min/max 冻结重分配、`sum<1`、按 content-box base 缩放、行断行、cross size 与 `align-content`、双轴 auto margin、负空间回退、百分比与 definite-height 传递、嵌套 flex/block），且需保持块布局与 33 项公开行为不回退。

## 仓库结构

```text
TASK.md / harbor/instruction.md   题面（给做题者的唯一任务说明）
RUBRIC.md                         5 维 100 分可执行 Rubric（含阈值—执行函数—实测对照）
BLOCKING_CRITERIA.md              4 条硬闸门 + 校准表 + 复跑
SOURCES_AND_LICENSES.md           来源、原创性、许可与合规
MODEL_TRIAL.md                    强模型试做摘要（原始记录在 evidence/model_trial/）
harbor/
  task.toml                       Harbor schema 1.4（expert / feature-implementation / browser-engine）
  environment/Dockerfile          python:3.12-slim + pytest 9.2.0 + ruff 0.17.6；COPY workspace/ /app/
  environment/workspace/          starter：lumen/（8 模块）、docs/SPEC.md、tests/test_public.py（33）、README、pyproject
  solution/                       solve.sh + lumen/（含 flex.py）+ tests/test_flex.py（27 项回归）
  tests/test.sh                   Harbor verifier 入口（调用 verifier/run_verifier.py，写 reward.txt）
  tests/verifier/                 run_verifier + hidden_cases(49) + oracle + invariants + faults×3
                                  + quality/scope/style_check + reference_lumen + manifest.json
scripts/                          run_local_check / check_controls / check_mutants / make_* / package_model_trial
tests/test_package.py             包级验收（四部分/Manifest/Rubric/证据/试做/授权）
evidence/                         全量原始输出 + MANIFEST.sha256（见 evidence/INDEX.md）
```

## 复跑

```bash
cd <repo>
python -m pytest -q                         # 包级验收（7 passed）
python scripts/run_local_check.py           # 参考解/基线/faults/identify/证据/包级验收
python scripts/check_controls.py            # 4 个反例：scope/weak tests/docstring/fault
python scripts/check_mutants.py             # 参考测试对 3 个 fault：3/3 caught
```

> 本机（Windows，Python 3.14）没有 Docker：`Dockerfile`/`task.toml`/`test.sh` 已按 Harbor 1.4 填好但未在容器内实跑；评分入口与容器内完全相同（`run_verifier.py`），已在本地对参考解、基线、4 个反例、3 个 fault 与强模型试做完整跑通。

## 强模型试做

- **主运行** `trial-D-flash`（`deepseek-v4.1-flash`，工具循环，56 步/204s）：写出 `lumen/flex.py` 775 行 + `lumen/layout.py` 分发，隐藏 **42/49**、API 9/10、公开 33/33、但差分 0/3（列向 auto-height 容器高度为 0）、质量 12/15（`layout_flex` 97 行）、未写测试、无最终报告 → **71.50/100，resolved=false**。
- **次运行** `trial-E-flash`（同模型，100 步/328s）：隐藏 40/49、API 10/10、**差分 3/3**（186 检查/9,824 比较全过）、但遗留 `lumen/_scratch.py` → 范围 0/10、规范 8/10、清洁度 12/15、未写测试 → **63.57/100**。
- **中止记录**：`deepseek-v4.1-flash-agent` 变体在 A（11 步）因纯 reasoning 输出触顶、B（7 步）因网关 HTTP 524 中止，均 0 改动；改为流式解析并换用 `deepseek-v4.1-flash` 后完成 D/E。Claude/GPT 端点在网关返回 403 `INSUFFICIENT_BALANCE`，未使用。
- **结论**：强模型能实现大部分 flex 规则（最好 42/49 隐藏 + 33/33 公开），但在列向 auto-height、`wrap-reverse`、auto margin、stretch 与**回归测试交付**上失分（两次测试质量 0/15）。参考解 100.00 证明题目可解；强模型未 `resolved` 体现"专家（高难）"的区分度。全部判分直接取自 verifier 原始 JSON，transcript 与 diff 随包可复查（`README.md`、`report.md`、`provenance.txt` 在 `evidence/model_trial/`）。

## 许可

- 代码（`harbor/**/*.py`、`scripts/*.py`、`identify.py`、`tests/*.py`）：MIT（`LICENSE`）。
- 文档、题面、隐藏用例与评分规格、证据：CC BY 4.0（`LICENSE-DOCS.md`）。
- 二者均明确覆盖 AI 模型训练、评测与改写；署名：`ClawHunt #23080 — Lumen flex-layout task package, laisy25, CC BY 4.0`。
