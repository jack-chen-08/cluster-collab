# ClawHunt #8252 · Tempus 定时作业调度器 Bug Fixing（Frontier 高难代码题）

> **一句话选题**：修复 Tempus 调度器在 **cron 组合语义、作业时区与 DST、misfire 补跑、租约 fencing、重试退避、历史查询、CSV 导出、作业生命周期** 八类根因上的系统性缺陷。

| 项 | 内容 |
| --- | --- |
| 任务 ID | ClawHunt #8252（数据采集试点 B6-01/04｜Frontier Code 高难代码任务：Bug Fixing） |
| 语言 | Python 3.11+（运行时仅标准库 + `tzdata`；开发/评测：`pytest`、`ruff`） |
| 软件形态 | 后端调度引擎/服务层 + SQLite 持久化 + CLI（可嵌入、可确定性回放） |
| 应用领域 | 多租户定时作业调度与运行台账（SRE / 数据平台 / 计费批处理） |
| 任务类型 | Bug Fixing：复杂问题定位、根因分析、完整修复 |
| 交付形式 | **完整任务包**：题面 + 初始 workspace + 参考解 + 109 项隐藏测试 + 可执行 Rubric/Blocking 判分器 + 8 个单根因变体 + 强模型试做 + 证据 + 来源授权；另附 Harbor 风格任务包（`harbor/`） |
| 仓库 | `https://github.com/laisy25/clawhunt-8252-tempus-scheduler-bugfix`（公开） |
| 授权 | MIT + AI 训练/评测/改写授权（见 `LICENSE`、`SOURCES.md`） |
| 交付日期 | 2026-12-21 |

---

## 1. 交付物 ↔ 客户验收 4 条

| 客户验收 | 交付物 | 位置 / 证据 |
| --- | --- | --- |
| 1. 一道完整的题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | 题面 `TASK.md`；初始 `workspace/`（v0.4.0，可运行、公开测试 11 passed）；参考解 `solution/reference/`（11 文件修复 + 11 条回归测试）；`RUBRIC.md` + `BLOCKING.md`；可执行判分器 `grading/`；Harbor 包 `harbor/` | `evidence/reference-pass.txt`（109 passed）、`evidence/initial-fail.txt`（27 passed / 82 failed）、`evidence/empty-fail.txt`（0 passed）、`evidence/grade-reference.json`（resolved=true, 100.0） |
| 2. Rubric 准确、具体、可执行，覆盖代码质量、测试质量、修改范围、代码规范四方面 | `RUBRIC.md`：5 维 100 分（行为 50 / **代码质量 15** / **测试质量 15** / **修改范围 10** / **代码规范 10**），每项对应 `grading/grade.py`、`checks.py` 的可执行检查与阈值；`BLOCKING.md` 6 条硬门槛 | `python grading/grade.py --workspace <提交>` 输出逐项分数、违规明细、`resolved`；参考解 100.0；初始 44.4；8 变体 8/8 检出（`evidence/variant-matrix.json`） |
| 3. 附至少一个主流强模型的试做结果（输出与判分） | `trials/`：2 次 agentic 试做（DeepSeek V4.1 Flash Agent，工具栏，只给题面 + 初始 workspace）+ 2 次强模型单轮 API（DeepSeek V4 Pro）+ 2 次轻模型单轮（DeepSeek Flash）；每次含模型原始输出、改动补丁、`grade.json`（109 项隐藏 + Blocking + Rubric + 分根因矩阵） | `trials/SUMMARY.md`、`evidence/trials-summary.md`、`trials/api/*`、`trials/agentic/*` |
| 4. 附来源与授权说明 | `SOURCES.md`（来源清单、数据合成声明、第三方依赖/许可证表、授权范围、合规自查）；`LICENSE`（MIT + AI Training/Evaluation/Modification Grant）；`evidence/source-hashes.txt`（关键产物 SHA-256） | 全原创/全合成；无真实数据/凭证/隐私/未授权第三方；无 Docker/Harbor 实跑已在 §7 如实声明 |

**竞标时要求提供的 4 项**：① 相关作品/过往项目 → §8；② 一句话选题 → 本页顶部；③ 预计交付时间 → **已交付、可立即验收**；Harbor 对齐与 1 轮小改预计 1 个工作日内完成；④ 素材与代码来源 → §7 与 `SOURCES.md`。

---

## 2. 快速开始（复跑）

```bash
# 环境：Python 3.11+（本机 3.14.0）、pytest、ruff、tzdata；无 Docker、离线可跑
python -m pip install -r workspace/requirements-dev.txt

# 1) 初始项目（v0.4.0：公开测试全绿，隐藏测试仅 27/109）
cd workspace && python -m pytest -q -p no:cacheprovider        # 11 passed
python -m tempus jobs                                          # 5 个作业
python -m tempus export --out runs.csv                         # 18 条 run 的 CSV
cd ..

# 2) 参考解判分（109/109 → resolved=true, score=100.0）
python grading/run_verifier.py --workspace solution/reference --label reference
python grading/grade.py --workspace solution/reference --json evidence/grade-reference.json

# 3) 初始状态 / 空提交（均应 resolved=false）
python grading/run_verifier.py --workspace workspace --label initial
mkdir -p /tmp/empty-ws && python grading/grade.py --workspace /tmp/empty-ws

# 4) 8 个单根因变体矩阵 + 全量证据（约 2 分钟）
python grading/run_variants.py --json evidence/variant-matrix.json
python scripts/run_evidence.py

# 5) 试做判分与汇总
python trials/run_api_trials.py --list
python scripts/grade_trials.py
```

环境细节：本机无 Docker；`PYTEST_DISABLE_PLUGIN_AUTOLOAD=1` 可屏蔽无关插件；隐藏测试通过 `TEMPUS_WORKSPACE` 注入被测 workspace，不写被测目录；所有时间由测试显式注入（不依赖本机时区/当前时间）。

---

## 3. 实跑结果（原始输出见 `evidence/`）

| 场景 | 命令 | 隐藏测试 | Blocking | Rubric | resolved | 原始文件 |
| --- | --- | --- | --- | --- | --- | --- |
| **参考解** | `grade.py --workspace solution/reference` | **109/109** | **6/6** | **100.0** | ✅ `true` | `reference-pass.txt`、`grade-reference.json` |
| **初始 v0.4.0** | `run_verifier.py --workspace workspace` | 27/109 | 4/6（B1/B5 不过） | 44.4 | ❌ `false` | `initial-fail.txt`、`grade-initial.json` |
| **空提交** | `run_verifier.py --workspace evidence/empty-submission` | 0/109 | 0/6 | 0.0 | ❌ `false` | `empty-fail.txt`、`grade-empty.json` |
| **8 个单根因变体** | `run_variants.py` | 每个变体自身隐藏模块失败（8/8 检出） | — | — | — | `variant-matrix.txt/.json` |
| 公开测试（初始/参考解） | `pytest tests/test_public.py` | 11/11、11/11 | — | — | — | `tests.txt`、`reference-public-tests.txt` |
| 代码规范（初始/参考解） | `ruff check` + `ruff format --check` | 0 错 / 已格式化 | — | — | — | `style-initial.txt`、`style-reference.txt` |

初始失败分布（27 通过 / 82 失败）：R1 cron 5、R2 时区/DST 3、R3 misfire 6、R4 租约 9、R5 重试 6、R6 查询 21、R7 导出 7、R8 生命周期/校验 25。初始工程可运行、公开测试全绿，但八类根因全部存在——不是"一眼可见的错字"，也不是无法运行的半成品。参考解 11 文件、860 行增删；`grading/run_variants.py` 的 8 个单根因变体全部被对应隐藏模块检出（`evidence/variant-matrix.txt`）。

---

## 4. 题目与难度设计

**场景**：Tempus 是多租户 cron 调度器：作业按自身 IANA 时区墙钟触发；`tick` 把到期/错过的计划物化为 run（misfire 策略）；worker 用租约认领并 `complete`/`fail`；失败指数退避重试；运维用分页查询与 CSV 导出对账。v0.4.0 已上线，但 SRE/数据/财务集中反馈"跑错时间、重复跑、卡死、被覆盖、补跑风暴、账对不上"。

**8 类根因（真实缺陷簇，不是一眼可见的错字）**：

| 编号 | 根因 | 初始缺陷（要点） |
| --- | --- | --- |
| R1 | cron 解析与组合 | `dow=7` 被拒；DOM/DOW 用 AND（应 OR）；`a/n` 只取 `a`；脏表达式抛 `ValueError` |
| R2 | 时区与 DST | 按 UTC 逐分钟扫描再比本地字段：春季前跳整次跳过；秋季回拨跑两次 |
| R3 | misfire | 宽限边界 `>=`（恰好等于算 missed）；skip/coalesce 逐条建 run 而非合并为最早一条；on-time `available_at` 错用 `now` |
| R4 | 租约/fencing | 不回收过期租约；认领按 id 而非 `(available_at, scheduled_for, id)`；complete/fail/renew 不校验 token/状态/过期；`update_run_if` 形同虚设 |
| R5 | 重试/退避 | `attempt < max_retries`（少一次）；`2**attempt`（指数偏大）；退避锚点用 `scheduled_for` 而非失败时刻 |
| R6 | 历史查询 | 按 run id 排序；忽略 `status`；`to` 闭区间；`total` 全表；offset 游标；非法参数不校验；错误码不统一 |
| R7 | CSV 导出 | 手拼逗号不转义（逗号/引号/换行即错列）；`scheduled_local` 用 UTC；截断 50 行；忽略过滤；排序错 |
| R8 | 生命周期/校验 | update 不重算游标；disable 不取消 pending；enable 不重算；校验宽松/抛底层异常；naive 时间被接受；`job_not_found` 不统一 |

**为什么是 Frontier**：同一批根因在 11 个文件、4 个层次（cron/时区 → 调度器/规划 → 存储/租约/重试 → 读模型/导出/生命周期）产生 80+ 表面失败；边界（DST 前跳/回拨、宽限期恰好等于、租约恰好到期、尝试次数 `R+1`、半开区间、`>50` 行、逗号/引号/换行）无法靠"看着差不多"通过；`resolved` 还要求 109/109 + 公开测试不变 + 回归测试可移植且覆盖 8 类根因 + lint 0 错。强模型容易漏掉其中若干项（见 §5 与 `trials/SUMMARY.md`）；轻量模型通常只能修掉少数显性点。

**多解兼容**：隐藏测试只观察公开 API 行为（不查内部函数/SQL/模块结构）；`TASK.md` 已明示测试可移植性要求；参考解 860 行改动、S2 预算 1.5×（≤1,290 行）给足重构空间。agentic 试做给出与参考解不同的实现，按同一判分器评分（`trials/agentic/*/changes.patch`）。

---

## 5. 强模型试做结果（摘要）

完整方法、原始输出与判分见 [`trials/SUMMARY.md`](trials/SUMMARY.md) 与 `trials/README.md`。**如实说明**：本环境可用的模型为 DeepSeek V4 Pro（强）与 DeepSeek Flash（轻）；中转端列出的 Claude/GPT 别名实测余额不足（`403 INSUFFICIENT_BALANCE`），未调用、未编造结果。

| 试做 | 模型 | 方式 | 隐藏测试 | resolved | Rubric | Blocking |
| --- | --- | --- | --- | --- | --- | --- |
| agentic-trial-a | DeepSeek V4.1 Flash Agent | 工具 + shell（25 min） | **109/109** | ✅ true | **100.0** | 6/6 |
| agentic-trial-b | DeepSeek V4.1 Flash Agent | 工具 + shell（25 min） | **109/109** | ✅ true | **100.0** | 6/6 |
| deepseek-v4-pro-1 | DeepSeek V4 Pro | 单轮 API（无执行反馈） | 36/109 | ❌ false | 56.5 | 2/6 |
| deepseek-v4-pro-2 | DeepSeek V4 Pro | 单轮 API（无执行反馈） | 29/109 | ❌ false | 52.3 | 2/6 |
| deepseek-flash-1 | DeepSeek Flash | 单轮 API（轻量） | 0/109（导入失败） | ❌ false | 40.0 | 2/6 |
| deepseek-flash-2 | DeepSeek Flash | 单轮 API（轻量） | 31/109 | ❌ false | 56.2 | 3/6 |
| （基线）初始 v0.4.0 | — | — | 27/109 | ❌ false | 44.4 | 4/6 |
| （基线）参考解 | — | — | 109/109 | ✅ true | 100.0 | 6/6 |

**如实解读**：带工具与执行反馈的强 agentic 模型 **2/2 完整通过**（本题对强 agentic 模型是可解的"广覆盖综合修复"题，约 20 分钟/次）；单轮无执行反馈的强模型 29–36/109；轻量模型 31/109 或导入失败。**未编造任何未实际调用的模型结果**（Claude/GPT 别名因中转余额不足不可用，已如实说明）。若客户要求"强模型通过率不高"的硬门槛，建议将本题定位为中等偏难/广覆盖样本，或在一轮小改内按客户口径叠加约束（更短时限、并发/性能门槛、减少题面提示）；详见 `trials/README.md §4`。

---

## 6. 目录结构

```
clawhunt-8252/
├── README.md                    本文件：交付总览、实跑结果、复跑
├── TASK.md                      题面（解题者只拿 TASK.md + workspace/）
├── RUBRIC.md                    可执行 Rubric（100 分 5 维 + 每项阈值/公式）
├── BLOCKING.md                  6 条 Blocking Criteria + 根因索引
├── SOURCES.md / LICENSE         来源、授权、第三方许可证、合规自查
├── workspace/                   初始 v0.4.0（解题环境）
│   ├── tempus/                  17 个 .py：13 个功能模块（cron/tzutil/schedule/store/query/planner/workers/retry/exporter/validation/scheduler/seed/cli）+ __init__/__main__/errors/models
│   ├── docs/BUSINESS_RULES.md   业务规则与行为契约（唯一需求依据）
│   ├── docs/API.md              公开 API 契约 + 错误层级
│   ├── data/demo.sqlite         合成演示库（5 作业 / 18 run；seed 可重建，字节一致）
│   ├── scripts/seed_demo.py     重建 demo 库
│   ├── tests/                   11 条公开测试（conftest + test_public.py）
│   └── pyproject.toml / requirements*.txt / README.md
├── solution/reference/          参考解（完整 workspace：修复后的 tempus/ + 11 条参考回归测试）
├── grading/
│   ├── hidden_tests/            109 项隐藏测试（8 模块） + conftest
│   ├── grade.py                 可执行 Rubric + Blocking 判分器（入口）
│   ├── run_verifier.py          仅隐藏行为测试（Blocking B1）
│   ├── run_variants.py          8 个单根因变体矩阵
│   ├── variants.py              变体定义（回退文件 ↔ 根因模块）
│   ├── checks.py                范围/完整性/AST/ruff/标注/API 检查
│   ├── harness.py               子进程 pytest + JUnit 解析 + workspace 组合
│   └── pytest_hidden.ini
├── trials/                      试做（api/ 单轮 + agentic/ 工具试做 + SUMMARY.md + 脚本）
├── evidence/                    实跑原始输出、判分 JSON、变体矩阵、哈希、证据索引
├── docs/                        benchmark-card.md、verifier-design.md、independent-review.md
├── harbor/                      Harbor 风格任务包（task.toml/instruction.md/environment/solution/tests）
└── scripts/                     run_evidence.py、grade_trials.py、build_harbor.py
```

---

## 7. Harbor 包与已知边界

- `harbor/` 按 Harbor（schema 1.4 风格）布局：`instruction.md`、`task.toml`、`environment/Dockerfile`、`solution/solve.sh`、`tests/test.sh` + `run_grade.py` + 同一套 `grading/` 与 `workspace/`/`solution/reference/` 基线；`reward = 1.0 iff resolved`，连续分写入 `reward.json`/`grade.json`。
- **本机无 Docker，Harbor 容器路径未实跑**；本机 `grading/` 实跑为权威证据。`task.toml` 的 `schema_version`、`artifacts` 与 Docker 构建上下文需按客户 Harbor 版本对齐（`harbor/README.md` 已写明调整点）。
- **盲区（如实声明）**：不做真实多进程竞态压测（认领原子性由 SQLite `BEGIN IMMEDIATE` + 条件 UPDATE 保证，隐藏测试用双实例顺序认领/过期回收集验证）；不设性能预算；无 HTTP 层（判分对象为 `Scheduler` 公开 API）；DST 规则为本题自定义并在契约中写明（`fold=0` 首次出现、前跳顺延同分钟、本地墙钟唯一）。详见 `docs/verifier-design.md §6`。
- 独立复核（未参与编写者）记录见 `docs/independent-review.md`。

---

## 8. 相关作品 / 过往项目（laisy25）

- [`clawhunt-8250-orderlens-perf`](https://github.com/laisy25/clawhunt-8250-orderlens-perf)：零售订单/回款看板全栈性能优化 benchmark（35 项 verifier + 独立 oracle + 7 变异 + 替代解）。
- [`clawhunt-8249-bookshelf-migration`](https://github.com/laisy25/clawhunt-8249-bookshelf-migration)：Flask → FastAPI + SQLAlchemy 2.0 + Alembic 重构迁移题（legacy 行为等价 + 隐藏迁移校验）。
- [`clawhunt-8247-spacebook-bugfix`](https://github.com/laisy25/clawhunt-8247-spacebook-bugfix)：共享办公预约与月结台全栈缺陷修复题（53 隐藏用例 + 独立复核 + 盲解通过）。
- [`clawhunt-2898-opportunity-history`](https://github.com/laisy25/clawhunt-2898-opportunity-history)：商机字段留痕与阶段历程接口（FastAPI + PostgreSQL 16 + Alembic，116 用例）。
- [`space-status-2454`](https://github.com/laisy25/space-status-2454)、[`clawhunt-2825-crm-payment-plan`](https://github.com/laisy25/clawhunt-2825-crm-payment-plan)、[`clawhunt-3182-monitoring-stack`](https://github.com/laisy25/clawhunt-3182-monitoring-stack)：会员空间/CRM/监控栈等交付。

---

## 9. 交付时间、修改边界与返工

- **状态**：已交付、可立即验收（仓库即完整包）。
- **预计对齐/小改时间**：验收口径内 1 个工作日内完成 1 轮（Harbor schema/构建上下文对齐、文档/阈值/补充测试，不动题面语义、根因集合、公开 API 与隐藏测试方向）。
- **修改边界**：免费 2 轮小改（文档/阈值/补测试/环境对齐）；改题面语义、增删根因、换技术栈、重写判分口径或更换隐藏测试方向视为新单（0.10 人日/轮起）；返工 0.10 人日/轮。
- **验收建议路径**：`README.md §2` 复跑 → 对照 `evidence/` 与 `trials/SUMMARY.md` → 用 `harbor/` 在客户 Harbor 环境跑一次容器路径（如需）→ 按 `RUBRIC.md` 抽查 `grading/grade.py` 输出。
