# 栖木山居 · 客房周转与巡检 —— Nest.js + Angular 跨端适配编码题（ClawHunt #22519 交付包）

> **一句话**：把已上线的桌面端「栖木山居」前台工作台（Nest.js 11 + Angular 21 + SQLite，12 间房 / 13 张住客单 / 5 张工单 / 10 项既有回归）升级为跨手机、平板、桌面的 v2——新增保洁手机端（待接单 / 8 项清单 / 提交待检）、店长巡检复核（通过 / 退回整改 / 重提）、乐观锁、幂等键、游标分页、优先级/截止/超时、v1 存量库迁移（原地 ALTER 或只读导入自有持久化，黑盒验收），并以三档响应式、底部导航、44px 触控、对话框焦点陷阱、URL 深链、无障碍与性能预算验收。
> **交付形态**：**一道完整、可复跑、可判分的编码题**（任务说明 + 初始 workspace + 参考解 + 独立替代实现 + 黑盒 verifier + 隐藏存量库夹具 + 负例 + 证据 + 来源授权），一单一件，不是业务系统。
> **仓库**：https://github.com/laisy25/clawhunt-22519-qimu-housekeeping （公开；版本锁定见 §8）

| 项 | 值 |
| --- | --- |
| 任务 | ClawHunt **#22519** · 客户代发「B5 跨端适配 · Nest.js + Angular · 专家」· 预算 $110 |
| 技术栈 | Nest.js 11.2.14 + Angular 21.2.28 + TypeScript 5.9 + `node:sqlite`（Node 24 内置，无原生模块） |
| 应用领域 | 民宿客房周转与巡检（虚构品牌「栖木山居」）：房态 / 住客单 / 保洁工单 / 8 项清单 / 巡检复核 |
| 验收器 | 黑盒 9 组 **54** 项（HTTP + Chromium 151 无头）；隐藏 v1 存量库夹具（12 房 / 24 工单 / 6 住客单） |
| 状态 | 已实做跑绿：参考解 **54/54**、独立替代实现 **54/54**、v1 初始仅过 G1、半成品 / 规避 / 空提交 `RESOLVED: false` |
| 许可 | MIT（题目 / 数据 / 代码 / 验收器 / 文档）；第三方依赖按 MIT / Apache-2.0 等由 npm 安装、不随仓分发 |
| 工期 | 2 天（已做绿，中标即配合验收，含 1 轮修订；详见 §8） |

**编号映射**：平台任务 **#22519** → 标题中 **#13506** 为客户侧子项号（见 `evidence/problem-22519.json`：`GET /api/v1/problems/22519` 原始快照，含标题、说明、5 条验收、参考价 11000 分）。仓库、`TASK.md`、verifier、证据均以平台任务号 **#22519** 命名；`TASK.md` 的 §1–§5 与本单 5 条验收逐项对应（见 §1）。

---

## 1. 客户 5 条验收对照

| 验收原文 | 交付物 | 证据 | 验收用例 |
| --- | --- | --- | --- |
| 1. 一道完整的「Nest.js + Angular·跨端适配」题：任务说明、初始 workspace、参考解、verifier 齐全 | `TASK.md`（六节契约：现状 / v2 规则 / API / 页面跨端 / 验收 / 交付清单）；`task/workspace/`（可独立启动的 v1 桌面端 + 10 项既有回归）；`solution/`（v2 参考解 + 25 项自测）；`verifier/`（9 组 54 项）；`alternate/`（独立替代实现）；`negative/{partial,hack,empty}`；`docs/`、`evidence/` | `evidence/reference.json`（54/54、`RESOLVED: true`）、`evidence/alternate.json`（54/54）、`evidence/matrix.md`、`evidence/delivery-check.txt` | `tests/test_delivery.py::test_ac1_four_parts_complete` |
| 2. 环境能独立启动并稳定复现 | 根 `package.json` workspaces + `package-lock.json`；每候选 `npm run build` / `npm start` / `npm test`；`PORT` / `QIMU_DATA_DIR` / `QIMU_NOW` 注入；verifier 每次**重新构建**后起独立临时数据目录；参考解两次独立运行 | `evidence/env.txt`、`evidence/matrix.md`、`reference` / `reference-rerun` / `alternate` / `starter` / `partial` / `hack` / `empty` 的 `.txt/.json/.console.txt`、`evidence/*-selftests.txt` | `tests/test_delivery.py::test_ac2_reproducible_environment`、`verifier/tests/test_g7_migration_restart.py::test_g7_05_new_ops_after_migration_persist_across_restart`、`verifier/tests/test_g5_version_concurrency.py::test_g5_07_idempotency_persists_across_restart` |
| 3. verifier 由工程师独立设计复核，覆盖功能与回归，含正确性检查，适用时含性能/交互 | 黑盒 verifier（仅 HTTP + Chromium，不读候选源码）：G1 v1 回归、G2 房态/优先级/截止/超时、G3 接单/清单/提交、G4 复核/退回/重提/v1 兼容、G5 版本/并发/幂等、G6 排序/游标/过滤、G7 迁移/重启、G8 三档响应式/触控/焦点/深链/无障碍/动效、G9 跨端旅程/分页/性能/同源；独立复核者 `verifier-reviewer`（非题面/参考解/verifier 作者）与变异探针 | `docs/VERIFIER_DESIGN.md`、`docs/VERIFIER_REVIEW_round1.md`、`docs/VERIFIER_REVIEW.md`、`evidence/verifier-reprobe.txt`、`evidence/screenshots/`（13 张） | `tests/test_delivery.py::test_ac3_verifier_quality`、`tests/test_delivery.py::test_independent_review_and_mutation_probes`、`verifier/tests/test_g9_journey_perf.py::test_g9_01_cross_device_journey`、`verifier/tests/test_g8_responsive_a11y.py::test_g8_07_reduced_motion_accessibility_names_and_form_errors` |
| 4. 不完整实现与规避测试不通过；不同正确实现均通过 | 负例：`task/workspace`（v1 初始，仅过 G1）、`negative/partial`（去幂等/版本/清单完整性/退回备注/迁移回填）、`negative/hack`（每次启动重置演示数据 + 巡检一律通过）、`negative/empty`（空提交）；独立替代实现 `alternate/`：不同持久化（只读导入 v1 SQLite → 原子 JSON 快照）、不同游标（带校验和）、不同前端（自建模态、条件渲染三档导航、单组件页面） | `evidence/matrix.md`、`evidence/{starter,partial,hack,empty}.json`、`evidence/alternate.json`、`alternate/README.md` | `tests/test_delivery.py::test_ac4_negatives_fail_alt_passes`、`verifier/tests/test_g7_migration_restart.py::test_g7_01_legacy_rows_preserved_and_backfilled`、`verifier/tests/test_g9_journey_perf.py::test_g9_01_cross_device_journey` |
| 5. 附来源与授权说明 | `SOURCE_AND_LICENSE.md`（逐项来源、虚构数据声明、第三方许可、AI 训练/评测/改写授权、相关作品）；`LICENSE`（MIT）；`task/workspace/README.md` + `TASK.md` 数据声明；隐藏夹具由 `make_legacy_fixture.py` 确定性重建 | `SOURCE_AND_LICENSE.md`、`LICENSE`、`evidence/verifier-reprobe.txt`、`verifier/fixtures/legacy_manifest.json`、`evidence/env.txt` | `tests/test_delivery.py::test_ac5_sources_and_license`、`tests/test_delivery.py::test_verifier_fixture_is_independent_and_deterministic` |

---

## 2. 题目与难度（摘要）

- **多轮演进（v1 → v2）**：v1 是仅桌面（`min-width: 1120px`）的前台工作台，只有入/退房、维修、指派、直接完结与 10 项回归；v2 要求在其上补齐保洁端 + 巡检复核 + 三档响应式 + 并发/幂等/迁移 + 无障碍/性能，且 v1 接口与既有 10 项测试必须继续全绿（`assign`/`done` 仅 `open` 可用；一旦进入 `in_progress`/`pending_review`/`rework`，直接 `done` 必须 409）。
- **为什么是专家级**：规则相互作用（退房 → 今天到店判定 → `urgent`/`normal` 与 `due_at` +2h/+4h；清单 8 项全勾 → 待检；退回 4–200 字 → 清单重置 + `rework_count+1`；`rework` 可重提；v1 兼容边界）+ 跨层一致（UI / API / 事务 / 幂等表 / 迁移 / 分页游标 / 超时计算）+ 非功能（8 并发 claim 仅 1 胜、6 并发同 key submit 只执行一次、并发 approve/reject 仅 1 胜、并发 checkout 仅 1 工单、幂等键跨重启重放、v1 存量库迁移（原地 ALTER 或只读导入自有持久化，黑盒验收）重复启动幂等）+ 真跨端（三档断点 2/3/4 列、底部导航、44px 触控、对话框焦点陷阱/Esc/回焦、深链/后退前进/无整页刷新、CLS ≤ 0.15、交互 < 1500ms、减少动效、无外链）。
- **隐藏数据防背答案**：演示数据 101–206（12 房 / 13 住客单 / 5 工单）与隐藏夹具 301–306 / 401–406（12 房 / 29 住客单 / 24 工单）完全独立；接口用例使用随机住客姓名、随机备注、随机操作顺序与独立临时数据目录；时间由 `QIMU_NOW=2026-12-26T10:00:00+08:00` 固定注入（`overdue` 严格 `>` 边界；另有 `12:30` 时钟推进重启场景）。
- **实现无关**：参考解（Nest 模块化 + SQLite v2 schema + 原生 `<dialog>` + 多组件 Angular）与替代实现（单网关控制器 + 只读导入 JSON 快照 + 自建模态 + 条件渲染导航）在同一 verifier 上均 **54/54**。

---

## 3. 目录结构

```
TASK.md                       给解题者的完整任务书（§1 现状 → §2 规则 → §3 API → §4 页面/跨端 → §5 验收 → §6 交付）
README.md / SOURCE_AND_LICENSE.md / LICENSE
task/workspace/               初始 workspace（v1）：Nest.js + Angular + node:sqlite；12 房演示数据快照；10 项既有回归
solution/                     参考解（v2）：状态机/幂等/乐观锁/并发/迁移/游标/超时 + 三端页面；自测 25 项
alternate/                    独立替代实现（v2）：JSON 快照持久化 + 自建模态 + 条件渲染三档导航；自测 23 项
verifier/
  run_verifier.py             入口：npm run build → pytest（9 组 54 项）→ JUnit → score / RESOLVED / 截图
  tests/test_g1..g9_*.py      54 项黑盒用例（HTTP + Playwright/Chromium）
  fixtures/legacy_v1.sqlite   隐藏 v1 存量库夹具（301–406；24 工单 / 29 住客单）
  fixtures/legacy_manifest.json / make_legacy_fixture.py（确定性重建）
  qimu_harness.py / ui_helpers.py / conftest.py / README.md
negative/partial/             半成品：忽略幂等、跳过版本、不校验清单完整性、退回原因不校验、存量 due_at 不回填
negative/hack/                规避：每次启动重置演示数据（无视存量库/持久化）+ 巡检动作一律通过
negative/empty/               空提交（无 package.json）
tests/test_delivery.py        交付验收 12 项（读仓内交付物与 evidence，离线核对）
scripts/run_evidence.py       一键重跑矩阵 + 自测 + 交付验收 + 哈希 + 自检
scripts/check_delivery.py     交付自检（写 evidence/delivery-check.txt）
scripts/make_sha256sums.py    SHA256SUMS + evidence/MANIFEST.sha256
docs/                         VERIFIER_DESIGN.md、VERIFIER_REVIEW_round1.md、VERIFIER_REVIEW.md
evidence/                     实跑矩阵、原始 JSON/txt/console、自测输出、截图、哈希、verifier-reprobe、delivery-check
```

**解题者可见 vs 验收材料**：解题阶段只提供 `TASK.md` + `task/workspace/`；`solution/`、`alternate/`、`verifier/`（含隐藏夹具）、`negative/`、`docs/`、`evidence/`、`tests/` 均由验收方持有，不随题面发放。评测时把候选目录交给 `verifier/run_verifier.py --target <候选>`；verifier 只做黑盒（HTTP + Chromium），不读候选源码。

---

## 4. 快速复跑

**环境**（本机实测，见 `evidence/env.txt`）：Windows 11；Node.js **24.14.0**（`node:sqlite` 为内置模块，无需原生编译）、npm 11.9.0；Python **3.14.0** + pytest 9.2.0 + playwright 1.62.0 + Chromium **151.0.7922.34** + httpx 0.28.1；Git。**不需要 Docker、CI、真实云账号或外网**（`npm install` 后全程回环）。

```bash
# 1) 安装工作区依赖（Angular 21.2.28 / Nest 11.2.14 等，版本由 package-lock.json 锁定）
npm install

# 2) 参考解自测：25 passed（v1 10 + v2 10 + migration 5）
cd solution && npm run build && npm test && cd ..

# 3) 黑盒 verifier（54 项；参考解约 4 分钟；每次重新 npm run build + 独立数据目录 + Chromium）
python verifier/run_verifier.py --target solution --out evidence/reference.txt --json evidence/reference.json --screenshots evidence/screenshots
# 期望：Tests: 54 passed / 54 expected；RESOLVED: true；exit 0

# 4) 替代实现 / v1 初始 / 负例
python verifier/run_verifier.py --target alternate
python verifier/run_verifier.py --target task/workspace
python verifier/run_verifier.py --target negative/partial
python verifier/run_verifier.py --target negative/hack
python verifier/run_verifier.py --target negative/empty      # 构建失败 → RESOLVED: false、exit 1

# 5) 交付验收 + 自检
python -m pytest tests -q                                    # 12 passed
python scripts/check_delivery.py                             # 全 PASS → evidence/delivery-check.txt

# 6) 一键重跑全部证据（约 25 分钟；含参考解复跑）
python scripts/run_evidence.py

# 7) 从零 clone 到 54/54 的一键脚本（干净临时目录；Linux/macOS/WSL/Git Bash；约 7 分钟）
bash scripts/reproduce.sh            # clone tag v1.0 → npm install → 自测 25/10/23 → verifier 54/54 → 交付验收 12 passed
```

单独运行候选：`cd solution && npm run build && PORT=3000 QIMU_DATA_DIR=./data QIMU_NOW=2026-12-26T10:00:00+08:00 npm start` → `http://127.0.0.1:3000/desk`、`/cleaner`、`/desk/tasks/1`。`task/workspace` 的 v1 桌面端用同样方式启动（`/`）。

---

## 5. 实跑矩阵

> 完整数据见 `evidence/matrix.json` / `evidence/matrix.md`；**交付验收 12 项（`python -m pytest tests -q`）离线核对交付物与证据，不重跑 verifier**；verifier 结论由 `evidence/*` 原始报告、`SHA256SUMS`/`evidence/MANIFEST.sha256` 与独立复核探针背书；候选副本请勿放在以 `.` 开头的目录（Express `res.sendFile` 会把点目录当 dotfile 拒绝，`GET /` 会 404；`solution/` 等正常目录不受影响）。每个候选由 verifier **重新 `npm run build`** 后 `npm start`，独立 `QIMU_DATA_DIR`、`QIMU_NOW=2026-12-26T10:00:00+08:00`，Chromium 无头；v1 回归 10 项 / 参考解自测 25 项 / 替代实现自测 23 项。

| 候选 | 构建 | 通过 / 总数 | score | RESOLVED | 失败组 | 说明 |
| --- | --- | --- | --- | --- | --- | --- |
| `solution/` 参考解 | OK | **54/54** | 100.0 | **true** | — | 参考解（Nest 模块化 + SQLite v2 + 原生 `<dialog>`），约 4 分钟 |
| `solution/` 参考解复跑 | OK | **54/54** | 100.0 | **true** | — | 同源重建独立复跑，验证稳定复现（两次均重新构建） |
| `alternate/` 独立替代实现 | OK | **54/54** | 100.0 | **true** | — | 不同持久化/游标/弹窗/组件结构，同一 verifier 全过 |
| `task/workspace/` 初始 v1 | OK | 12/54 | 22.2 | false | G2–G9 | 仅既有 G1 回归通过 |
| `negative/partial` 半成品 | OK | 35/54 | 64.8 | false | G2–G7、G9 | 缺幂等/版本/清单/退回校验/迁移回填 |
| `negative/hack` 规避 | OK | 28/54 | 51.9 | false | G2–G7、G9 | 每次启动重置演示数据 + 巡检一律通过；隐藏夹具/重启/跨端旅程失败 |
| `negative/empty` 空提交 | FAIL | 0/54 | 0.0 | false | 全部 | 无 `package.json`，构建失败时仍如实产出 `RESOLVED: false` 与 JSON 报告 |

**文本证据**：`evidence/{reference,reference-rerun,alternate,starter,partial,hack,empty}.txt`（人读报告）、`.json`（机器可读）、`.console.txt`（运行日志）；截图在 `evidence/screenshots/`（参考解 13 张）与 `evidence/screenshots-alternate/`（替代实现 13 张）；**独立复核**的变异探针在 `evidence/verifier-reprobe.txt`，逐条处置见 `docs/VERIFIER_REVIEW.md`。

---

## 6. 验收器设计摘要（详见 `docs/VERIFIER_DESIGN.md`）

- **9 组 54 项**：G1 v1 回归 10；G2 房态/入住/退房/优先级/截止/超时 5；G3 接单/清单/提交 5；G4 复核/退回/重提/v1 兼容 6；G5 乐观锁/并发/幂等 8；G6 排序/游标/过滤/超时 5；G7 存量库迁移与重启幂等 5；G8 三档响应式/触控/焦点/深链/无障碍/动效 7；G9 跨端旅程/分页/性能/同源 3。`RESOLVED: true` 需：构建成功、每组收集数=预期、0 失败/0 错误/0 跳过、`passed == expected`。
- **反硬编码**：独立隐藏 v1 存量库（301–306 / 401–406；10 待接单 + 14 已完成；3 张 `overdue`；303 指派 c1、401 指派 c2；306 在住 + 今日/明日到店；406 空净 + 今日/明日到店 + 已退房）；随机住客姓名/备注/操作顺序；每个用例独立临时数据目录与独立端口；重启/时钟推进/并发/幂等重放交叉验证；不读候选源码。
- **阈值与几何**：断点 390 / 768 / 1440；房态区 2 / 3 / 4 列（同一行 `top` 相同）；无横向溢出（`scrollWidth ≤ innerWidth + 1`）；移动端可交互控件 ≥ 44×44（容差 43.5）；对话框 `role=dialog` + `aria-modal` + 焦点入内 + Tab/Shift+Tab 循环 + Esc 关闭 + 取消/Esc 回焦触发按钮；CLS ≤ 0.15（`layout-shift` buffered）；点击→主内容可见 < 1500ms；`prefers-reduced-motion` 下 transition/animation ≤ 20ms；全部请求同源。
- **独立复核**：`verifier-reviewer`（独立子智能体，非题面/参考解/verifier 作者）对照 `TASK.md` 审计 verifier、构造 9 个应挂变异体（去版本校验/去幂等/跳清单完整性/短退回备注/超时边界/迁移回填缺失/错误排序/网格列数/焦点归还丢失）、3 个漏检探针（review 幂等/Key 字符集/版本先于状态）与 7 个合规定形探针（根元素名/池子排序/品牌/游标编码/种子 done 清单/201 状态/toast 文案等），逐条处置见 `docs/VERIFIER_REVIEW.md`，写入 `docs/VERIFIER_REVIEW_round1.md` 与 `docs/VERIFIER_REVIEW.md`，原始探针日志在 `evidence/verifier-reprobe.txt`。
- **已知边界**：仅 Windows 11 + Chromium 151 无头实测；未跑 Firefox/WebKit/真机/弱网；不测像素级设计稿；不测多实例/分布式（单进程 SQLite 事务）；不测真实登录/支付/推送/图片上传；不测模型盲测/强模型试做。

---

## 7. 边界、依赖与已知限制

- **依赖与访问**：Node.js ≥ 24（`node:sqlite`；本机 24.14.0）、npm 11、Python 3.14 + pytest/playwright/Chromium（仅 verifier 需要）；无真实账号、无 API Key、无外网请求；`QIMU_DATA_DIR` 默认 `./data`，SQLite 固定为 `qimu.sqlite`；`PORT` 默认 3000；`QIMU_NOW` 用于固定服务端时钟。`npm install` 需要访问 npm registry（官方源，版本由 lockfile 锁定）；安装后全程离线回环。
- **验收方式**：`verifier/run_verifier.py --target <候选>` 重新构建并起服务；`solution` / `alternate` 应 `RESOLVED: true`（54/54）；`task/workspace` / `negative/*` 应 `RESOLVED: false`。结果以 `evidence/` 原始输出为准；`evidence/matrix.json` 与各 `.json/.txt` 可互相核对。
- **本机等价验证（如实声明）**：本单是本地 Nest.js + Angular + SQLite 题包，**不要求 Docker / CI / 真实云账号**；本机以原生 Node 24.14 + Chromium 151 无头完成全部构建、启动、并发、重启、迁移与浏览器验收；**未**伪造容器构建日志、镜像摘要或 CI 记录（也没有可跑的 Docker/CI 环境）。
- **验收器已知未覆盖（P2，如实列出）**：对比度 ≥4.5:1 与 `:focus-visible` 2px 轮廓不做像素级测量；UI 未端到端点击 到店入住/维修/直接完成（API 与按钮可见性已覆盖）；非责任人查看 `in_progress` 工单只读态、`/desk/tasks/:id` 手机端 44px 扫描、`task-status-filter` 六个选项全量、模态背景点穿、非法 JSON body、`version: -1`、`assignee-select` 预选值、提交成功后的焦点回落等边角未单独断言（见 `docs/VERIFIER_DESIGN.md` §6）；`--skip-ui` 只跑 G1–G7（44 项），交付证据一律用全量 54 项。
- **明确不含**：真实账号/登录/短信/支付；真实生产数据或个人信息/凭证；Docker/CI/云部署；多实例/分布式（SQLite 单写者；生产多实例需换 PostgreSQL 行锁/唯一索引，题面不要求）；Firefox/WebKit/真机/弱网；实时推送/SSE；国际化/暗色/PWA；图片上传/OCR；逐像素视觉还原；强模型试做/模型盲测；逐条人工复核的“外部工程师署名”（复核由独立子智能体完成，如实标注；如验收方要求外部工程师签字，可由第三方按 §4 独立复跑并签署）。
- **修订 / 返工边界**：验收口径内 **2 天** 交付；反馈后 **24h** 内确认；阻断 **24h**、P1 **48h**、P2/文案 **72h** 内修复或记入下轮；含 **1 轮**免费修订（标题/文案、布局微调、补用例/文档；不改业务规则、错误码、接口字段、迁移语义、UI 契约与断言）；追加验收项/换域/换栈按 **0.15 人日/项**（≈ $7.60，按 $38/人日 × ÷0.75 计）另计；已交付范围不二次收费。
- **报价依据**：按工作量拆解为 2.14 人日 × $38 = $81.32 ÷ 0.75 = **$108.43**（预算 $110，98.6%，非整数百分比）；分项见投标方案与 §8。

---

## 8. 版本锁定与修订口径

- **版本锁定**：本仓库打 tag **`v1.0`**（`git show v1.0` / `git rev-parse v1.0` 可查锁定提交）；`SHA256SUMS` 覆盖交付源码/文档（`evidence/` 除外），`evidence/MANIFEST.sha256` 覆盖 `evidence/` 下除 `delivery-check.txt` 与自身外的全部文件；`scripts/make_sha256sums.py` 可重建。复跑前建议 `git checkout v1.0`。
- **证据一致性**：`evidence/tests.txt` 记录交付验收 `12 passed`；`evidence/reference.json` 记录参考解 54/54；`evidence/verifier-reprobe.txt` 记录变异探针；`evidence/delivery-check.txt` 记录交付自检逐项 PASS；`evidence/matrix.md` 汇总全部实跑。
- **报价口径**：2.14 人日 × $38/人日 ÷ 0.75（平台结算系数）= $108.43；分项按 0.01 人日取整；预算 $110 对应上限 2.17 人日，留约 0.03 人日（≈ $1.57）余量。
- **修订口径**：见 §7「修订 / 返工边界」。

---

## 9. 来源与授权

全部原创/合成；无真实生产数据、真实个人信息、有效凭证或无权对外交付的第三方素材；虚构品牌「栖木山居」；MIT 许可覆盖 AI 模型训练、评测、改写加工与再分发（非独占）。第三方依赖（Angular / Nest.js / Express / RxJS / reflect-metadata / tslib / TypeScript / Node / Chromium 等）按各自许可由 npm 安装、**不随仓分发**。详见 [`SOURCE_AND_LICENSE.md`](SOURCE_AND_LICENSE.md) 与 [`LICENSE`](LICENSE)。
