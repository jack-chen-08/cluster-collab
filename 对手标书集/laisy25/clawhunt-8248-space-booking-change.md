# 「栖木空间」共享会议室预约系统 —— 需求变更 benchmark（ClawHunt #8248）

> **一句话选题**：在已上线的共享会议室预约系统 v1 上，按三轮真实用户反馈连续改造计费、退款、设备加租、缓冲期与前端报价预览，并保证既有功能与历史数据不被破坏。
>
> **语言**：Python 3.11+（FastAPI + SQLAlchemy 2 + SQLite）、Jinja2 模板 + 原生 JavaScript/CSS。
> **软件形态**：B/S 全栈 Web 应用（REST API + 服务端渲染页面 + 浏览器端交互），单进程可独立启动。
> **应用领域**：联合办公 / 共享空间 SaaS：会议室预约、计价、取消退款与运营看板。
> **任务类型**：全栈 Coding · 需求变更（既有项目、多轮用户反馈、保留已有功能）。

本仓库是一道**完整的 benchmark 题**：任务说明 + 初始 workspace + 参考解 + 独立 verifier + 来源与授权说明 + 全部实跑证据。

## 1. 交付内容

| 路径 | 内容 |
| --- | --- |
| `task/TASK.md` | 给解题者的任务说明：背景、运行契约、最终接口/错误码/前端 `data-testid` 契约、验收方式 |
| `task/feedback/round-1.md` ~ `round-3.md` | 三轮用户反馈（需求变更原文）；后轮更正前轮（退款 2h→4h 等），按时间顺序阅读 |
| `initial/` | **初始 workspace**：v1 完整可运行项目（会员/房间/预约/页面/31 条基线测试）、固定种子数据 `data/seed.json`、v1 存量库 `data/app.db` |
| `solution/` | **参考解**：v2 完整实现（计价/报价、阶梯退款、设备加租、15 分钟缓冲期、存量库升级、前端报价预览与退款提示），56 条测试 |
| `verifier/` | **独立 verifier**：70 项检查 / 权重 121；独立 oracle、随机对账、真实浏览器、存量库夹具、8 个变异体、替代实现、5 项验收自检 |
| `docs/SOURCES_AND_LICENSES.md` | 来源、合成数据声明、第三方依赖许可证与核验方式、离线/预装前提、授权范围（含 AI 训练/评测/改写） |
| `docs/VERIFIER_REVIEW.md` | verifier 独立复核记录：复核人/日期/签署、规格追溯、歧义审计、假阳性/假阴性分析、变异与替代实现结果、验收自检 → 日志映射 |
| `verifier/REVIEW_CHECKLIST.md` | 70 项检查 × 权重 × 参考解/初始结果 × 捕获它的变异体（自动生成，供逐项勾选） |
| `verifier/mutations/MUTANTS.md` | 8 个变异体清单：改写文件、改写内容、预期/实际失败检查 |
| `verifier/variant/VARIANT.md` | 替代实现逐文件差异清单 |
| `evidence/` | 全部原始运行记录（参考解 PASS / 初始 FAIL / 空提交 FAIL / 变异体 / 替代实现 / pytest / 自检）；`evidence/INDEX.md` 为验收 1–5 到日志/命令的映射 |
| `README.md` | 本文件：怎么跑、验收对照、证据索引 |

## 2. 怎么跑

```bash
# 依赖（本机已装；全新环境执行）
pip install -r initial/requirements.txt -r initial/requirements-dev.txt
pip install httpx pytest playwright && python -m playwright install chromium

# ① 初始 workspace（v1 基线，31 passed）
cd initial && python -m pytest && cd ..

# ② 参考解（v2，56 passed）
cd solution && python -m pytest && cd ..

# ③ verifier：参考解应 70/70 PASS（约 3.5 分钟；每项独立起真实服务）
python verifier/run_verifier.py --workspace solution --json evidence/verifier-reference.json

# ④ verifier：初始状态应 FAIL；空提交应 FAIL
python verifier/run_verifier.py --workspace initial --json evidence/verifier-initial.json
mkdir -p /tmp/empty-submission && python verifier/run_verifier.py --workspace /tmp/empty-submission --json evidence/verifier-empty.json

# ⑤ 反规避：8 个变异体（参考解逐个改坏）都应被 verifier 抓出
python verifier/mutations/run_mutants.py

# ⑥ 公平性：另一种正确实现（Decimal 计价 + SQL EXISTS 冲突查询 + 事件委托/防抖 JS + 卡片式 DOM）应 70/70 PASS
python verifier/variant/apply_variant.py solution ../_variant-tmp
python verifier/run_verifier.py --workspace ../_variant-tmp --json evidence/verifier-variant.json

# ⑦ 客户 5 条验收自检（5 passed）
python -m pytest verifier/test_package.py -q
```

手工体验：

```bash
cd solution
APP_CLOCK=2027-03-10T09:00:00 APP_DB_PATH=data/app.db python -m uvicorn app.main:app --port 8000
# 打开 http://127.0.0.1:8000/ ：看板 / 新建预约（设备 + 实时报价）/ 会员管理
# 另可验证 v1 存量库升级：APP_DB_PATH=data/app.db 直接启动即可（无需 seed）
```

## 3. 题目设计：为什么是「需求变更」难题

**初始状态**是真实可用的 v1：任意分钟预约、按小时折算计价、免费取消、只查同房间重叠。三轮反馈叠加后：

1. **R1 计费**：30 分钟对齐、30 分钟–4 小时、半小时单价、premium 9 折 half-up、`/api/quote` 与创建金额必须一致、v2 计价快照、**历史 9 笔订单不得重算**。
2. **R2 取消与冲突**：阶梯退款（先 24h/2h）、非 booked/已开始不可取消、`cancelled_at`/`refund_cents`/`cancel_reason`、**会员跨房间时段冲突**（首尾相接允许）。
3. **R3 更正与扩展**：退款 50% 档 **2h→4h**（前轮口径作废）、设备加租（固定价、不打折、去重/固定顺序/未知设备 422）、**15 分钟缓冲期**（首尾相接不再允许、历史非整点预约同样占用）、前端报价预览与退款提示、**v1 存量库启动自动升级**。

难点不在单条规则，而在**交互与边界**，且每一轮都会踩到前一轮的假设：

- 金额：`subtotal×10%`、`total×50%`、v1 计价都要求 half-up；折扣只作用于场地费，设备费不打折，退款基数却含设备费；退款基数必须取落库 `total_cents`（历史订单不重算）。
- 时间：对齐/时长/营业时间/过去时间/跨日/缓冲期/会员冲突的校验顺序；`start == now` 允许预约但不可取消；缓冲期对历史非整点预约（10:10、14:15）的 10 分钟拒绝 / 恰好 15 分钟允许；取消释放房间与缓冲。
- 兼容：v1 9 笔历史订单（含 80 分钟非整点、v1 总额 6467/9133）在列表、取消、升级、重启后都不得被改写；`data/app.db` 旧表结构启动时自动、幂等补列；`scripts/seed.py` 与旧库两条路径都要通。
- 全栈：后端 quote 与前端实时预览必须一致（折扣/加租/非法时间错误清空金额）；看板取消按钮仅对 `booked && start_at > now` 显示，取消后就地更新并显示退款金额；`data-testid` 契约是页面验收的唯一耦合点。
- 多轮：只读 R2 会用 2 小时档；只读 R3 会漏掉 R1/R2 的约束；漏做会员冲突、缓冲期、历史快照、前端预览中的任一项都会 FAIL。

**难度目标**：强模型通过率不高、轻量模型通过率很低。verifier 采用「全部 70 项通过才 PASS」+ 随机 oracle 对账 + 真实浏览器 + 存量库，因此「大部分做对、漏一两个边界」也判 FAIL；只做后端或只改接口的方案会在 `F`/`L` 组失败；硬编码示例值会被随机用例抓出（见变异体 M7）。

## 4. 客户 5 条验收对照

| 客户验收 | 对应交付与证据 |
| --- | --- |
| 1 一道完整的题：任务说明、初始 workspace、参考解、verifier 齐全 | `task/`、`initial/`、`solution/`、`verifier/`；`verifier/test_package.py::test_acceptance_1_complete_problem_package`；`evidence/package-selfcheck.txt` |
| 2 环境能独立启动并稳定复现 | 初始 31 passed、参考解 56 passed、真实 uvicorn + 固定 `APP_CLOCK` + 固定种子 RNG；`test_acceptance_2_environment_starts_and_reproduces`；`evidence/tests.txt`、`evidence/baseline-tests.txt`、`evidence/solution-tests.txt` |
| 3 verifier 由工程师独立设计并复核，覆盖功能与回归测试，含正确性检查；适用时含性能、视觉交互检查 | `verifier/DESIGN.md`、`docs/VERIFIER_REVIEW.md`；70 项分 7 组（回归 14 / 计费 14 / 取消 15 / 加租缓冲 14 / 存量库 6 / Playwright 交互 5 / 性能 2）；独立 oracle + 3 组随机对账；`test_acceptance_3_...` |
| 4 不完整实现和规避测试的方案不能通过；满足需求的不同正确实现都能通过 | 初始 FAIL（48 项失败 / 22 项通过）、空提交 FAIL（70 项全失败）、8 个变异体全部被捕获；替代实现（Decimal/SQL EXISTS/不同 JS 与 DOM/额外字段/不同文案）70/70 PASS；`evidence/verifier-*.txt`、`evidence/mutants-summary.txt`、`test_acceptance_4_...` |
| 5 附来源与授权说明 | `docs/SOURCES_AND_LICENSES.md`：全部原创、合成数据、无第三方素材、无凭证/隐私、依赖许可证、MIT + CC BY 4.0 且明确覆盖 AI 训练/评测/改写；`test_acceptance_5_sources_and_license` |

## 5. 证据索引（`evidence/`）

| 文件 | 内容 |
| --- | --- |
| `baseline-tests.txt` | `initial/` v1 基线 pytest 原始输出（31 passed） |
| `tests.txt` | `solution/` 参考解 pytest 原始输出（56 passed） |
| `verifier-reference.txt` / `.json` | 参考解 → verifier 原始输出（70/70 PASS） |
| `verifier-initial.txt` / `.json` | 初始 workspace → verifier 原始输出（FAIL，48 项失败 / 22 项通过） |
| `verifier-empty.txt` / `.json` | 空提交 → verifier 原始输出（FAIL，0/70 通过） |
| `verifier-variant.txt` / `.json` | 替代正确实现 → verifier 原始输出（70/70 PASS） |
| `mutants-summary.txt` / `mutants.json` / `mutants/*.txt` | 8 个变异体的 verifier 原始输出与捕获汇总 |
| `package-selfcheck.txt` | `verifier/test_package.py` 5 项验收自检（5 passed） |

**5 条验收 → 自检用例 → 日志 → 复跑命令**：

| 客户验收 | 自检用例（`verifier/test_package.py`） | 原始日志 | 复跑命令 |
| --- | --- | --- | --- |
| 1 题目完整 | `test_acceptance_1_complete_problem_package` | `package-selfcheck.txt` | `python -m pytest verifier/test_package.py -q` |
| 2 环境独立启动/复现 | `test_acceptance_2_environment_starts_and_reproduces` | `baseline-tests.txt`、`tests.txt`、`package-selfcheck.txt` | `cd initial && python -m pytest`；`cd solution && python -m pytest`；`python verifier/run_verifier.py --workspace solution` |
| 3 verifier 质量 | `test_acceptance_3_verifier_covers_function_regression_correctness_interaction` | `verifier-reference.txt`/`.json`、`verifier/DESIGN.md`、`docs/VERIFIER_REVIEW.md` | `python verifier/run_verifier.py --workspace solution --json evidence/verifier-reference.json` |
| 4 反规避 + 不同正确实现 | `test_acceptance_4_incomplete_and_evasive_solutions_fail_alternatives_pass` | `verifier-initial.*`、`verifier-empty.*`、`mutants-summary.txt`、`mutants/*.txt`、`verifier-variant.*` | `python verifier/run_verifier.py --workspace initial`；`python verifier/mutations/run_mutants.py`；`python verifier/variant/apply_variant.py solution ../_variant-tmp && python verifier/run_verifier.py --workspace ../_variant-tmp` |
| 5 来源与授权 | `test_acceptance_5_sources_and_license` | `docs/SOURCES_AND_LICENSES.md`、`LICENSE`、`LICENSE-DOCS.md` | `python -m pytest verifier/test_package.py -q` |

说明：本仓库**不配置 CI**，所有证据来自本机真实运行（真实 uvicorn 进程 + SQLite + Chromium 浏览器），命令与日志一一对应、可复跑；
仓库公开可访问（提交历史与文件可核对）。Playwright 浏览器二进制不随仓库分发，首次运行前端检查前执行 `python -m playwright install chromium`
（本机为 Playwright 1.62.0 + Chromium，安装位置为 Playwright 默认 cache；应用本身运行时不访问外网）。

## 6. 来源与授权

全部代码、题目、反馈、页面与数据均为原创；数据全部为合成数据；无真实生产数据、有效凭证、个人隐私或无权交付的第三方内容；未引入第三方图片/字体/模板/代码。第三方运行时依赖不随仓库分发，许可证见 `docs/SOURCES_AND_LICENSES.md`。授权：代码 MIT、文档/题目/verifier CC BY 4.0，明确允许用于 AI 模型训练、评测、改写加工与商业交付。

## 7. 仓库

`https://github.com/laisy25/clawhunt-8248-space-booking-change`（公开） · ClawHunt #8248 · 2026-12-21
