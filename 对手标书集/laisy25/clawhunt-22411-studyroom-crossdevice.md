# 松间书房 · 社区共享自习室预约 —— FastAPI + React 跨端适配编码题（ClawHunt #22411 交付包）

> **一句话**：把已上线的桌面端「松间书房」前台工作台升级为跨手机/平板/桌面使用的 v2——新增居民自助预约、我的预约、签到码/续时、可约查询、游标分页、幂等键、乐观锁、并发与 v1 存量库原地迁移，并以三档响应式、底部标签栏/底部抽屉、44px 触控、焦点陷阱、URL 深链、无障碍与性能预算验收。
> **交付形态**：**一道完整的题**（任务说明 + 初始 workspace + 参考解 + 独立 verifier + 替代实现 + 负例 + 证据 + 来源授权），一单一件，不是业务系统。

| 项 | 值 |
| --- | --- |
| 任务 | ClawHunt #22411 · 客户代发「B5 跨端适配 · FastAPI + React · 专家（平台托管 $110）」 |
| 交付 | 一道可复跑、可判分的编码题（9 组 53 项隐藏用例 + 24 项参考解自检 + 10 项 v1 回归） |
| 技术栈 | Python 3.11+（FastAPI + Uvicorn + SQLite）；React 18.3.1 + htm（随仓 UMD，离线免构建）+ 原生 CSS |
| 应用领域 | 社区共享自习室：16 座 / 6 时段 / 预约 / 签到码 / 续时 / 前台到店 / 日统计 |
| 仓库 | https://github.com/laisy25/clawhunt-22411-studyroom-crossdevice （public） |
| 许可 | MIT（题目 / 数据 / 代码 / 评测器 / 文档）；React（MIT）与 htm（Apache-2.0）随仓附许可证 |
| 状态 | 已实做跑绿：参考解 **53/53**、独立替代实现 **53/53**、v1 初始仅过 G1、半成品 43/53、硬编码假 UI 2/53、空提交 0/53；证据见 `evidence/` |
| 工期 | 2 天（已做绿，中标即可配合验收，含 1 轮缺陷修订） |

**编号映射**：平台任务 **#22411** ↔ 客户侧子项 **#13398**（见任务标题 `[客户代发] B5 跨端适配·FastAPI + React·专家·#13398`）；任务原文（含标题、价格、说明与 5 条验收）留档在 `evidence/problem-22411.json`；本仓库 / `TASK.md` / `verifier` / 证据均以平台任务号 **#22411** 命名，`TASK.md` 的 §2–§6 与本单 5 条验收逐项对应。

## 1. 客户 5 条验收对照

| 验收原文 | 交付物 | 证据 | 验收用例 |
| --- | --- | --- | --- |
| 1. 一道完整的「FastAPI + React·跨端适配」题：任务说明、初始 workspace、参考解、verifier 齐全 | `TASK.md`（六节契约）；`task/workspace/`（v1 可启动前台 + 12 条合成演示数据 + 10 项既有回归 + seed）；`solution/`（v2 参考解 + 24 项自检）；`verifier/`（9 组 53 项黑盒 + 独立 v1 夹具 + 权威副本） | `evidence/reference.json`、`evidence/tests.txt`、`evidence/delivery-check.txt` | `tests/test_delivery.py::test_ac1_complete_task_four_parts`、`test_task_contract_and_verifier_inventory` |
| 2. 环境能独立启动并稳定复现 | 单进程 `python run.py --port`；`STUDY_DATA_DIR` / `STUDY_NOW` / `STUDY_SEED` 语义固定；v1 旧库/新库/空库三入口；v1 既有 10 项 + 参考解 24 项自检 | `evidence/reference.txt`（53/53、`RESOLVED: true`）、`evidence/reference-selftests.txt`（24 passed）、`evidence/starter-v1-tests.txt`（10 passed）、`evidence/env.txt` | `tests/test_delivery.py::test_ac2_environment_starts_and_reproduces`、`verifier/tests/test_01_v1_regression.py::test_v1_existing_tests_are_kept_and_green`、`verifier/tests/test_06_migration.py::test_restart_is_idempotent_and_writes_persist` |
| 3. verifier 由工程师独立设计复核，覆盖功能与回归、含正确性检查，适用时含性能/交互 | 黑盒 verifier：G1 回归、G2–G4 正确性、G5 幂等/锁/并发、G6 迁移、G7–G9 三端交互/跨端同步/无障碍/性能；独立复核 round1（1 P0 + 10 P1 + 21 P2 + 10 组变异探针）与逐条处置；CLS/时延/触控/几何/焦点/外链断言 | `docs/VERIFIER_DESIGN.md`、`docs/VERIFIER_REVIEW_round1.md`、`docs/VERIFIER_REVIEW.md`、`evidence/verifier-reprobe.txt` | `tests/test_delivery.py::test_ac3_verifier_covers_functionality_regression_correctness_perf`、`verifier/tests/test_09_ui_cross_device_a11y_perf.py::test_resilience_spa_requests_latency_and_cls`、`verifier/tests/test_08_ui_adaptation.py::test_touch_targets_at_least_44px_on_mobile` |
| 4. 不完整实现与规避测试不通过；不同正确实现均通过 | 负例：`task/workspace`（仅 G1）、`negative/partial`（缺幂等/版本/续时冲突/迁移保留）、`negative/hack`（硬编码假 API+假 UI）、`negative/empty`；独立替代实现 `alternate/`（不同后端模块/存储/迁移/幂等/游标 + 不同前端结构/URL 参数/原生 `<dialog>`） | `evidence/matrix.md`、`evidence/alternate.json`（53/53）、`evidence/partial.json`、`evidence/hack.json`、`evidence/empty.json`、`evidence/verifier-reprobe.txt` | `tests/test_delivery.py::test_ac4_incomplete_and_circumvention_fail_alt_passes`、`verifier/tests/test_05_idempotency_version.py::test_concurrent_same_key_and_stale_cancel`、`verifier/tests/test_06_migration.py::test_legacy_db_migration_preserves_history` |
| 5. 附来源与授权说明 | `SOURCE_AND_LICENSE.md`（逐项来源、合成数据、无隐私/凭证、依赖许可证、AI 训练/评测/改写授权）、`LICENSE`（MIT）、`frontend/vendor/LICENSE-*`、夹具与快照可由脚本重建 | `evidence/delivery-check.txt`、`SOURCE_AND_LICENSE.md`、`evidence/SHA256SUMS.txt` | `tests/test_delivery.py::test_ac5_sources_license_and_data_provenance`、`test_evidence_and_self_check_consistency` |

## 2. 题目与难度（摘要）

- **多轮演进（v1 → v2）**：v1 是仅桌面（`min-width: 1120px`）的前台工作台；v2 要求补齐居民端（预约 / 我的预约）与三端适配，并在既有模块、数据与 10 项回归之上持续修改、保留已有功能。
- **为什么是专家级**：规则相互作用（座位/会员冲突、每日上限、取消/签到/爽约时间窗、续时上限与冲突、`allowed_actions` 服务端计算）+ 跨层一致（API/DB/页面/迁移/幂等/版本）+ 非功能（8 并发抢座、同 key 并发、同版本并发取消、重启幂等、v1 存量库原地迁移）+ 真跨端（三档断点、底部标签栏/底部抽屉、44px 触控、焦点陷阱、URL 深链与后退前进、缩放连续性、CLS/交互时延/无整页刷新）。
- **隐藏数据防背答案**：随机手机号/姓名；固定注入业务时间（08:05 / 08:30 / 09:05 / 09:45 / 10:00 / 10:05 等）；独立 v1 存量库夹具（8 条，与演示快照 12 条完全不同）；跨端/刷新/重启交叉验证。
- **实现无关**：参考解与独立替代实现（不同后端存储/迁移/幂等/游标与不同前端结构/URL 参数/原生 `<dialog>`）在同一 verifier 上均 53/53。

## 3. 目录结构

```
TASK.md                       给解题者的完整任务书（§1 现状 → §2 业务口径 → §3 接口 → §4 页面/交互 → §5 范围 → §6 评测）
README.md / SOURCE_AND_LICENSE.md / LICENSE
task/workspace/               初始 workspace（v1，可直接启动）
  app/ frontend/ scripts/seed.py data/study.db tests/test_v1_api.py（10 项既有回归）README.md
solution/                     参考解（v2）：app/（service/db/idempotency/main…）+ frontend/（重写响应式）+ tests/test_v2_api.py（14 项）
alternate/                    独立替代实现（v2，另一套前后端结构；README.md 列出与参考解的设计差异）
verifier/
  run_verifier.py             入口：pytest → JUnit → 9 组 53 项 → BLOCKING/score/RESOLVED
  tests/test_01..09_*.py      53 项隐藏用例 + conftest.py + support.py
  fixtures/legacy_v1.db       独立 v1 存量库夹具（8 条；make_fixtures.py 可重建）
  fixtures/canonical_v1/      v1 既有测试权威副本（防掏空/防 conftest 作弊）
negative/
  partial/                    半成品（缺幂等/版本校验/续时冲突/迁移保留）→ 43/53
  hack/                       硬编码假 API + 假 UI → 2/53
  empty/                      空提交 → 0/53
docs/
  VERIFIER_DESIGN.md          用例清单、阈值与几何口径、反作弊、边界
  VERIFIER_REVIEW_round1.md   独立复核（1 P0 + 10 P1 + 21 P2 + 10 组变异探针）
  VERIFIER_REVIEW.md          逐条处置与复测（P0/P1 全部修复/澄清）
tests/test_delivery.py        交付验收测试（读 evidence 实跑产物；9 项）
scripts/run_evidence.py       一键重跑：矩阵 + 自检 + 验收测试 + 交付自检 + 哈希
scripts/check_delivery.py     交付自检（写 evidence/delivery-check.txt）
evidence/                     实跑输出（txt/json）、截图（参考解 13 张 + 替代实现）、tests.txt、matrix.md、SHA256SUMS.txt
```

**解题者可见 vs 答案边界**：解题者拿 `TASK.md` + `task/workspace/`；`solution/`、`alternate/`、`verifier/`（可公开自测，黑盒不泄露答案）、`negative/`、`tests/`、`evidence/`、`docs/` 为交付/验收材料。

## 4. 快速复跑

环境：Python 3.11+；`fastapi`、`uvicorn`、`pytest`、`httpx`、`playwright`（Chromium 无头）；全程离线、仅本机回环、无账号/云服务。本机实跑环境见 `evidence/env.txt`（Windows 11 / Python 3.14 / Chromium / FastAPI 0.141 等）。

```bash
# 参考解自检（24 passed）
cd solution && python -m pytest -q && cd ..

# 参考解应 53/53、score 100、RESOLVED: true、退出码 0（约 2–5 分钟；一步判定命令）
python verifier/run_verifier.py --target solution --out evidence/reference.txt --json evidence/reference.json --screenshots evidence/screenshots

# 替代实现应 53/53；v1 初始仅过 G1；负例均 RESOLVED: false（退出码 1）
python verifier/run_verifier.py --target alternate --out evidence/alternate.txt --json evidence/alternate.json
python verifier/run_verifier.py --target task/workspace --out evidence/starter.txt --json evidence/starter.json
python verifier/run_verifier.py --target negative/partial --out evidence/partial.txt --json evidence/partial.json
python verifier/run_verifier.py --target negative/hack --out evidence/hack.txt --json evidence/hack.json
python verifier/run_verifier.py --target negative/empty --out evidence/empty.txt --json evidence/empty.json

# 一键全量证据（6 个候选矩阵 + 自检 + 验收测试 + 交付自检 + 哈希；约 15–20 分钟，建议勿与重型任务并行）
python scripts/run_evidence.py
python scripts/check_delivery.py
```

参考解/替代实现单独运行：`cd solution && STUDY_NOW=2026-12-26T08:05:00+08:00 python run.py --port 8000` → `http://127.0.0.1:8000/`（`/#/book` 居民预约、`/#/my` 我的预约、`/#/desk` 或 `/` 前台工作台）。

## 5. 实跑矩阵（verifier）

| 候选 | 功能通过 | score | RESOLVED | 失败组 | 证据 |
| --- | --- | --- | --- | --- | --- |
| `solution/` 参考解（v2） | **53/53** | 100.0 | **true** | — | `evidence/reference.{txt,json}` |
| `alternate/` 独立替代实现 | **53/53** | 100.0 | **true** | — | `evidence/alternate.{txt,json}` |
| `task/workspace/` 初始 v1 | 10/53 | 18.9 | false | G2–G9（仅 G1 回归组通过） | `evidence/starter.{txt,json}` |
| `negative/partial` 半成品 | 43/53 | 81.1 | false | G3、G5、G6、G9 | `evidence/partial.{txt,json}` |
| `negative/hack` 硬编码假 UI | 2/53 | 3.8 | false | G1–G8（G9 仅 1 项表面用例） | `evidence/hack.{txt,json}` |
| `negative/empty` 空提交 | 0/53 | 0.0 | false | 全部 | `evidence/empty.{txt,json}` |

> 精确数值、耗时与逐用例结果以 `evidence/matrix.md` 与 `evidence/*.json` 为准；`evidence/delivery-check.txt` 为交付自检逐项结果。参考解自检 24 passed、v1 既有测试 10 passed（`evidence/reference-selftests.txt`、`evidence/starter-v1-tests.txt`）。
>
> **数字 → 文件映射**：`53/53` → `evidence/reference.json` + `reference.txt`（替代实现 → `alternate.*`）；`24 passed` → `evidence/reference-selftests.txt`；`10 passed` → `evidence/starter-v1-tests.txt`；`43/53` → `evidence/partial.*`；`2/53` → `evidence/hack.*`；`0/53` → `evidence/empty.*`；`10/53`（v1 初始）→ `evidence/starter.*`；`13 张截图` → `evidence/screenshots/`（替代实现 `screenshots-alternate/`）。每个 JSON 含 `at`（运行时刻）/`pytest_rc`/`pytest_tail`（原始 pytest 输出含 `N passed in …`），`evidence/matrix.md` 逐行列出；**无自报跑分**。
>
> **版本固定**：本机实跑环境为 Windows 11 / Python 3.14.0 / FastAPI 0.141.1 / Uvicorn 0.34.0 / httpx 0.28.1 / pytest 9.2.0 / Playwright 1.62.0 / Chromium 151.0.7922.34（`evidence/env.txt`）。换机时请先复跑 `scripts/run_evidence.py` 记录新环境；Chromium 版本差异可能影响几何/时序阈值（阈值已留余量，见 `docs/VERIFIER_DESIGN.md §5`）。离线安装可用 `python -m playwright install chromium`（一次）或离线 wheel + 浏览器包；无浏览器时 G7–G9 失败、`RESOLVED: false`，不会跳过。

## 6. 评测器与独立复核

- **黑盒**：只启动 `run.py` 并经 HTTP + Chromium 访问；不 import 候选、不读候选源码；每个用例独立数据目录/端口/时钟；`verifier/run_verifier.py` 要求收集满 53 项、全部通过、`pytest_rc==0`、9 组非空全过才 `RESOLVED`。
- **独立复核**：`docs/VERIFIER_REVIEW_round1.md`（独立复核者；1 P0 + 10 P1 + 21 P2；10 组变异探针，含“删 5 项契约仍 46/46”的反例）。处置见 `docs/VERIFIER_REVIEW.md`：P0/P1 全部修复或澄清；新增 7 个用例、v1 权威副本、运行器判定加固；复测 6 个正确实现变体不再误杀、`mut-missed`/`mut-tests` 被拦（`evidence/verifier-reprobe.txt`）。
- **复核者与签署记录**：复核由独立子智能体 `verifier-reviewer` 完成（未参与题目 / 参考解 / verifier 编写；不是作者本人）；复核时间 2026-12-22 12:15–12:35（Asia/Shanghai），方法为静态审计 + 在 `solution/` 临时副本上的 10 组变异探针；原始结论与探针记录在 `docs/VERIFIER_REVIEW_round1.md`，处置与复测在 `docs/VERIFIER_REVIEW.md` 与 `evidence/verifier-reprobe.txt`（探针临时目录已按收尾要求清理）。**职责分离声明**：复核者与题目 / 参考解 / verifier 作者为不同会话与不同上下文，且复核过程中未修改交付仓库的 `verifier/`、`TASK.md`、`solution/`、`task/`（仅写 `docs/VERIFIER_REVIEW_round1.md`）。**外部人工复核**：当前未由人类工程师署名；如客户/验收方要求外部工程师复核或签署，可在验收阶段由第三方按 §4 复跑（TASK 与 verifier 可独立运行）并补签，或由交付方另行安排，不改变已有记录与结论。
- **证据口径（时间戳 / 退出码 / 原始输出）**：`evidence/<case>.json` 含 `at`（运行时刻）、`duration_seconds`、`expected_tests`、`pytest_rc`、`pytest_tail`；`evidence/<case>.txt` 为同一次运行的完整日志（含 pytest 原始 `N passed in …` 末行）；`evidence/matrix.md` 逐行列出运行时、退出码与 pytest 末行；`evidence/env.txt` 记录生成时刻与 Python/Chromium 版本；`evidence/SHA256SUMS.txt` 固定关键交付件哈希。复跑命令见 §4（不依赖自报数字）。
- **环境依赖与降级口径**：verifier 需要 Playwright + Chromium（`python -m playwright install chromium`，参考解运行本身只需 Python 3.11+）；若评测机缺 Chromium/Playwright，则 G7–G9（UI/性能/交互）无法执行而失败 → `RESOLVED: false`，**不会默认通过或跳过**；缺 Python 依赖同理（采集失败 → 0/53）。建议验收前先跑 `evidence/env.txt` 同口径的探活（`python -c "from playwright.sync_api import sync_playwright; ..."`）或直接运行 `run_verifier.py`。G1–G6 的 API 用例仍可在无浏览器环境运行并给出部分诊断，但整体 `RESOLVED` 以 53 项全过为准。
- **负例与替代实现**：`negative/partial`（缺幂等/版本/续时冲突/迁移保留）、`negative/hack`（硬编码假 API + 假 UI）、`negative/empty`、`task/workspace` 与独立 `alternate/` 共同标定“不完整/规避不通过、不同正确实现通过”。
- **已知边界**：仅 Chromium/本地回环；不覆盖 Firefox/WebKit/真机/弱网；并发仅单进程多线程；迁移仅 TASK §1.1 的 v1 结构；性能为宽松本地阈值；未做模型盲测试做（本单不要求）。详见 `docs/VERIFIER_DESIGN.md §9`。

## 7. 来源与授权（摘要）

全部原创：题目、v1 初始项目、v2 参考解、独立替代实现、verifier、夹具、演示数据、文档与截图；数据为虚构合成（演示快照手机号 `138000010xx`，隐藏夹具 `139000020xx`，用例随机），**无真实生产数据、真实个人信息、有效凭证、真实品牌或无权对外交付的第三方素材**。原创内容以 **MIT** 发布，覆盖 AI 模型训练、评测、改写加工与再分发（非独占）。React 18.3.1（MIT）与 htm 3.1.1（Apache-2.0）仅按原许可随仓 vendored 并附许可证。详见 `SOURCE_AND_LICENSE.md` 与 `LICENSE`。

## 8. 修订、响应与报价口径

- **修订范围**：验收口径内 2 天内免费 1 轮缺陷修订（标签/文案、布局细节、补充用例/文档；不改业务规则、错误码、接口字段、迁移语义、UI 契约与测试断言）；追加验收项 / 换域 / 换栈 / 新增功能按 0.15 人日/项（≈$7.60）另计；已交付范围不二次收费。
- **响应时限**：收到验收反馈后 **24 小时内确认**；判定为阻断（P0，无法启动/无法复跑/验收标准缺失）24 小时内修复；P1（规则/错误码/迁移/回滚等正确性问题）48 小时内修复；P2（文案/布局细节/文档）72 小时内修复或记入下一轮并说明。
- **报价口径**：分项人日按 0.01 人日取整，合计 **2.12 人日** × $38 = $80.56 ÷ 0.75 = **$107.41**；预算 $110 对应上限 2.17 人日，留约 **0.05 人日**（≈$2.59）余量，不依赖预算百分比定价（报价 97.6%，非整数百分比）。

## 9. 相关作品（能力佐证，不复制其素材/代码）

- `laisy25/clawhunt-8253-parcel-station-v2` — 高难 Feature Implementation 全栈题（53 隐藏用例、参考解与替代实现双通过）
- `laisy25/clawhunt-8254-security-patching` — 安全修复题（92 隐藏用例 + 四维 Rubric + 8 BC）
- `laisy25/clawhunt-8439-tidepost-news` — Visual Coding 新闻门户题（参考成品 + 28 项 rubric + 负例）

本单「松间书房」的领域、业务规则、数据、代码、界面、评测器与夹具均为 #22411 独立原创；仅共享“可复跑、可判分、实现无关”的交付方法。
