# 檐下 YANXIA · 古建巡检档案台 —— Electron 桌面端 · 跨端适配题（ClawHunt #22429 交付包）

> **一句话**：把只面向 Windows、固定宽屏、无迁移/导入导出/深链的 Electron 桌面端「檐下 v1」，改造成 Windows / macOS / Linux 三平台可用的 v2——平台化菜单与生命周期、三档响应式、v1 存量只读迁移、跨设备导出/导入合并（墓碑 + 冲突裁决）、单实例与 `eaves://` 深链、安全基线，并保留 v1 全部功能与 10 项回归。

| 项 | 值 |
| --- | --- |
| 平台任务 | ClawHunt **#22429** · 客户代发 B5 跨端适配 · **Electron 桌面端** · 专家（预算 $110） |
| 交付件 | 一道完整的编程题：`TASK.md` + 初始 workspace（v1）+ 参考解（v2）+ 独立替代实现（v2）+ 黑盒 verifier（7 组 62 项）+ 负例 + 证据 + 独立复核 |
| 仓库 | <https://github.com/laisy25/clawhunt-22429-yanxia-electron>（公开；tag `v1.0` = 交付快照） |
| 技术栈 | Electron 45.8.2 + Node ≥ 24 + 原生 JS/CSS（无框架、无构建）；测试/验收用 `playwright-core` 1.66.1 驱动隐藏窗口；无外部服务/数据库/网络依赖 |
| 验收 | `node verifier/run_verifier.mjs --target <dir>`：**62/62 才 `RESOLVED: true`**；参考解与独立替代实现均 62/62；v1 17/62；负例 43/62、45/62、0/62；交付自检 `python -m pytest tests -q` 12 passed |
| 许可 | MIT（覆盖 AI 训练/评测/改写）；数据/品牌全虚构，无真实数据、PII、凭证或第三方版权素材；详见 `SOURCE_AND_LICENSE.md` |
| 工期 | 2 天（已做绿，中标即配合验收，含 1 轮修订） |

## 1. 客户 5 条验收对照

| 验收原文 | 交付物 | 证据 | 验收用例 |
| --- | --- | --- | --- |
| 1. 一道完整的「Electron 桌面端·跨端适配」题：任务说明、初始 workspace、参考解、verifier 齐全 | `TASK.md`（4 节：v1 现状/契约、v2 全量要求、交付、边界）；`task/workspace/`（v1 + 10 回归）；`solution/`（v2 + 14 自测）；`alternate/`（独立替代 v2）；`verifier/`（62 项 + 隐藏夹具）；`negative/{partial,hack,empty}` | `evidence/reference.json`（62/62）、`evidence/alternate.json`（62/62）、`evidence/matrix.md`、`evidence/starter-v1-tests.txt`、`evidence/reference-selftests.txt` | `tests/test_delivery.py::test_ac1_four_parts_complete` |
| 2. 环境能独立启动并稳定复现 | 依赖精确锁版（`package-lock.json`）；`scripts/launch.mjs`（清 `ELECTRON_RUN_AS_NODE`、注入 `--user-data-dir`/`EAVES_PLATFORM`）；v1 10 项、参考解 10+14 项、替代 10 项自测；参考解两次独立全量 62/62（35.0s / 34.2s） | `evidence/env.txt`、`evidence/reference.txt`、`evidence/reference-rerun.txt`、`evidence/alternate.txt`、`evidence/starter-v1-tests.txt` | `tests/test_delivery.py::test_ac2_reproducible_environment` |
| 3. verifier 由工程师独立设计复核，覆盖功能与回归，含正确性检查，适用时含性能/交互 | 黑盒 62 项：G1 v1 回归 10、G2 平台/生命周期 13、G3 迁移 8、G4 合并 11、G5 响应式/焦点/无障碍/性能 10、G6 安全 6、G7 单实例/深链 4；隐藏夹具（18 条 v1 存量 + 独立导入包）；不读候选源码；独立子智能体复核 + 变异/合规探针 | `verifier/README.md`（逐项断言表）、`docs/VERIFIER_REVIEW.md`、`evidence/review-probes.txt`、`evidence/review-compliance.txt`、`evidence/matrix.md` | `tests/test_delivery.py::test_ac3_verifier_quality` |
| 4. 不完整实现与规避测试不通过；不同正确实现均通过 | `alternate/`：追加日志（NDJSON journal）持久化 + DOM API 渲染 + 独立 preload/IPC/校验/合并/菜单/CSS → 62/62；`negative/partial`（缺迁移/朴素覆盖合并/物理删除/无深链）43/62；`negative/hack`（假迁移+假导入成功）45/62；`negative/empty` 0/62；v1 17/62 | `evidence/matrix.md`、`evidence/{reference,alternate,starter,partial,hack,empty}.json`、`evidence/screenshots/`（13 张实拍） | `tests/test_delivery.py::test_ac4_negatives_fail_alt_passes` |
| 5. 附来源与授权说明 | `SOURCE_AND_LICENSE.md`（逐项来源/授权、依赖许可、PII/凭证自查、独立复核声明）；`LICENSE`（MIT）；任务快照 `evidence/problem-22429.json`；夹具可重建脚本 | `SOURCE_AND_LICENSE.md`、`LICENSE`、`evidence/problem-22429.json`、`scripts/make_fixtures.mjs`、`scripts/run_matrix.mjs` | `tests/test_delivery.py::test_ac5_sources_and_license` |

## 2. 题目与难度（专家级）

**v1 现状**：Windows-only Electron 桌面端（`minWidth:1120`、`Ctrl+N` 字面量、无应用菜单/role、关窗即退、`sandbox:false`、无 CSP、无迁移/导入导出/深链/主题/窗口恢复），本地数据 `<userData>/eaves-store.json`（schema 1，东八区本地时间、无时区），12 条演示记录 + 6 建筑/14 巡检点，10 项既有回归。

**v2 要求**（`TASK.md` §2，全部可被黑盒判定）：
- **平台**：`EAVES_PLATFORM` 画像（默认跟随宿主）驱动三平台菜单（应用菜单/role/加速键/radio）、关闭与退出语义、`activate` 重建、标题栏安全区（macOS `hiddenInset` ≥70px）、快捷键文案（`⌘` vs `Ctrl+`）、`open-url` 深链、窗口位置恢复与离屏夹回、主题偏好跨重启。
- **数据**：UTC ISO 毫秒存储、东八区显示；v2 记录 11 字段；`R-<deviceId>-<4 位序号>` 新 ID；`draft→submitted→archived` 状态机；删除=墓碑；v1 存量只读迁移（不混演示、一次性、空库保持空、v1 字节不变）。
- **同步**：导出 `.eaves`（schema 2，含墓碑，按 id 排序，严格 11 字段）；导入四类错误码（`E_BUNDLE_PARSE/SCHEMA/RECORD/DUP`，全有或全无）；按 `(updatedAt, revision)` 合并（新增/更新/未变/删除/`tie`/`stale` 冲突；旧活副本不能复活墓碑，更新的活记录可覆盖墓碑）；幂等；报告计数与冲突明细。
- **UI**：三档断点（≥1180 / 821–1179 / ≤820）：宽屏并排、中档右侧抽屉、紧凑单栏 + 返回；`data-layout` 实时；360 级窄窗无横向溢出、主要控件 ≥44px；对话框焦点陷阱/Esc/回焦；`aria-*` 与可读名称；`prefers-reduced-motion`；点选→详情 ≤800ms、筛选 ≤600ms。
- **安全**：`contextIsolation + sandbox + 无 Node 能力`、CSP（无 unsafe-*）、外部导航与 `window.open` 阻断、无嵌入/远端内容。
- **生命周期**：单实例锁（第二实例退出码 0）、冷启动/第二实例/`open-url` 深链、未知 id toast（不切换详情）。

**为什么是专家级**：规则相互咬合——迁移后的 `revision=1/updatedAt` 直接决定后续合并胜负；墓碑 + 双向冲突裁决 + 幂等必须与 UI 报告、导出包逐字段一致；平台行为要在同一台 Windows 上被 `darwin/linux` 画像验证（不能只读 `process.platform`）；响应式/焦点/安全/生命周期同一份实现里同时成立；且 62 项由隐藏夹具驱动，硬编码演示数据或伪造成功报告会被 G3/G4 当场拦下。

## 3. 目录结构

```
TASK.md                    题面与全部契约（v1 现状 → v2 要求 → 验收 → 交付 → 边界）
README.md                  本文件（交付索引/验收对照/矩阵/运行方式）
SOURCE_AND_LICENSE.md      来源、授权、依赖许可、PII/凭证自查、独立复核声明
LICENSE                    MIT
package.json / package-lock.json   根工作区：electron 45.8.2 + playwright-core 1.66.1
pytest.ini                 pytest 配置（交付验收测试）
task/workspace/            初始 workspace：v1 Electron 应用 + 10 项回归 + data/{catalog,seed}.json
solution/                  参考解 v2：src/{main,platform,store,records,sync,menu,preload}.js + renderer + tests/{v1,v2}
alternate/                 独立替代实现 v2：追加日志持久化 + DOM API 渲染 + 独立校验/合并/菜单/CSS（仅共享外部契约）
negative/partial|hack|empty  负例：不完整 / 规避测试 / 空壳
verifier/                  黑盒验收器：run_verifier.mjs + lib/{harness,flow,fixtures}.mjs + checks/g1..g7 + fixtures/ + README（62 项逐项断言）
scripts/                   launch.mjs（安全启动）· make_fixtures.mjs · run_matrix.mjs · run_evidence.mjs
docs/VERIFIER_REVIEW.md    独立子智能体复核报告（覆盖核对 / 变异探针 / 合规探针 / 处置）
evidence/                  tests.txt · matrix.md/json · reference/alternate/starter/partial/hack/empty(.txt,.json) · 自测输出 · env.txt · problem-22429.json · screenshots/（13 张）· review-probes.txt · review-compliance.txt
tests/test_delivery.py     交付验收 12 项（结构/复现/verifier/负例/授权/契约一致/证据/卫生）
```

## 4. 运行方式

```bash
# 0) 环境：Windows 11（已验证）或普通桌面；Node ≥ 24；Python 3.12+（pytest）
npm install                                   # 若 Electron 二进制未自动下载：node node_modules/electron/install.js

# 1) 看题 / 跑 v1
npm run start                                 # v1（隐藏窗口请用 scripts 的 EAVES_TEST_HIDDEN 说明）
npm run test:v1                               # v1 10 项回归（约 12s）
npm run test:solution                         # 参考解：v1 10 + v2 逻辑 14
npm run test:alternate                        # 替代实现：v1 10

# 2) 黑盒验收（唯一判定）
node verifier/run_verifier.mjs --target solution --json evidence/reference.json
node verifier/run_verifier.mjs --target alternate
node verifier/run_verifier.mjs --target task/workspace        # 未改造 v1：21/62
node scripts/run_matrix.mjs                   # 全矩阵 → evidence/matrix.md（约 9 分钟）
node scripts/run_evidence.mjs                 # 自测 + 截图 + env（约 3 分钟）

# 3) 交付自检
python -m pytest tests -q                     # 12 passed（约 2s）
```

- **隐藏窗口**：`EAVES_TEST_HIDDEN=1`（测试/验收用；不改变行为，只是 `show:false`）；截图走主进程 `webContents.capturePage()`。
- **本机验收环境的三个坑**（脚本均已处理，普通桌面不受影响）：
  1. 宿主注入 `ELECTRON_RUN_AS_NODE=1` → 不清掉会让 Electron 以 Node 模式运行；`launch.mjs`/helper/verifier 均清理。
  2. 受限桌面需要 `--no-sandbox --disable-gpu`；`launch.mjs` 默认加，`--sandbox` 可切回默认沙箱；应用层安全基线（`contextIsolation/sandbox:true/CSP/导航拦截`）不因此放宽。
  3. `--user-data-dir` 必须放在仓库 `.tmp/` 下（本机 AppData 下的 Chromium 配置会让 Electron 0xC0000005 崩溃）；verifier/测试/截图脚本自动使用 `.tmp/`，结束清理；应用自身仍用 `app.getPath('userData')`。
- **并行隔离**：`VERIFIER_TAG=<tag> node verifier/run_verifier.mjs …` 会把临时目录与清理范围限定到 `.tmp/verifier-<tag>-*`；独立复核即用 `VERIFIER_TAG=review` 与作者矩阵并行。

## 5. 验收矩阵（实跑，`node scripts/run_matrix.mjs`）

| 对象 | 说明 | G1 回归 | G2 平台 | G3 迁移 | G4 同步 | G5 交互 | G6 安全 | G7 单实例/深链 | 总分 | RESOLVED |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| reference | 参考解（v2） | 10/10 | 13/13 | 8/8 | 11/11 | 10/10 | 6/6 | 4/4 | **62/62** | **true** |
| reference-rerun | 参考解第二轮独立复跑 | 10/10 | 13/13 | 8/8 | 11/11 | 10/10 | 6/6 | 4/4 | **62/62** | **true** |
| alternate | 独立替代实现（v2，追加日志 + DOM API） | 10/10 | 13/13 | 8/8 | 11/11 | 10/10 | 6/6 | 4/4 | **62/62** | **true** |
| starter | 初始 workspace（v1，未改造） | 6/10 | 3/13 | 5/8 | 0/11 | 2/10 | 1/6 | 0/4 | **17/62** | false |
| partial | 负例：缺迁移 / 朴素覆盖合并 / 物理删除 / 无深链 | 8/10 | 12/13 | 0/8 | 7/11 | 10/10 | 6/6 | 0/4 | **43/62** | false |
| hack | 负例：假迁移（演示数据）+ 假导入成功 | 10/10 | 13/13 | 0/8 | 3/11 | 9/10 | 6/6 | 4/4 | **45/62** | false |
| empty | 负例：空壳窗口 | 0/10 | 0/13 | 0/8 | 0/11 | 0/10 | 0/6 | 0/4 | **0/62** | false |

> 上表与 `evidence/matrix.md` 一致（均为实跑值；`node scripts/run_matrix.mjs` 可重建）。

**读法**：
- v1 通过 G1 6/10（v1 自带 10 项回归在 workspace 自测中 10/10 全绿；但 G1 在编辑/提交/归档/删除路径上同时校验 v2 的 `revision`/`updatedAt`/墓碑导出，v1 无导出 → G1-07..10 失败）、G3 5/8（它本来就读写 v1 存量）、G2 3/13、G5 2/10、G6 1/6；G4 0/11 与 G7 0/4 → 17/62，说明「不改」不能过。
- `partial` 把平台/响应式/安全做全（G2/G5/G6 基本满分、G1 8/10——物理删除被 G1-09 墓碑断言抓下、G1-10 级联），但迁移 0/8、合并 7/11、深链 0/4 → 43/62，说明「做一半」不能过。
- `hack` 把迁移改成总是写演示数据、导入改成「不解析不合并直接报成功」：G3 0/8、G4 3/11（只过导出契约/设备号编号/空包），G4-03 与 G4-08 明确失败，G5-07 的导入错误 `role=alert` 也因假成功失败 → 45/62，说明「规避隐藏夹具」不能过。
- `alternate` 与参考解无共享实现（存储/渲染/API/IPC/菜单/校验/CSS 均不同）却 62/62，说明 verifier 只锚定 `TASK.md` 契约、不锚定参考解写法。

## 6. 独立复核与证据链

- **独立复核**：`docs/VERIFIER_REVIEW.md` —— 由未参与实现的独立子智能体完成：逐条覆盖核对；**19 个变异探针全部抓到、4 个合规探针全部通过**（快照、逐条命令与结果见报告与 `evidence/review-probes.txt`、`evidence/review-compliance.txt`）；复核提出的 6 类 P1（含 G6-01 通用 IPC 透传漏检 MUT-19）（本地删除墓碑、主题按钮、非 mac 快捷键、菜单动作、隐藏模式 show、桥名/aria 过拟合）已全部修复并复测（详见报告「处置与复测」）。
- **实拍截图**（`evidence/screenshots/`，13 张）：参考解宽屏浅色/深色、中档抽屉、紧凑详情/列表、360 窄窗、导入报告、快捷键、关于、macOS 画像标题栏；替代实现宽屏/紧凑；v1 初始界面。
- **可复跑**：`evidence/` 全部可由 `scripts/run_matrix.mjs`、`scripts/run_evidence.mjs`、`pytest`、`scripts/make_fixtures.mjs` 重建；`evidence/tests.txt` 为 `python -m pytest tests -q` 输出。
- **如实边界**：独立复核为**独立子智能体**，非外部工程师人工署名（不含项）；macOS/Linux 行为以 `EAVES_PLATFORM` 画像在 Windows 宿主验证，不含 mac/Linux 真机走查；不含 Docker/CI 云端记录、真实云账号、视频成品。详见 `TASK.md` §4 与 `SOURCE_AND_LICENSE.md` §6。

## 7. 工期、修订与范围

- **工期**：2 天（已做完并跑绿；中标即配合验收，含 1 轮修订）。
- **含**：`TASK.md`；v1 workspace + 10 回归；参考解 v2 + 14 自测；独立替代 v2；黑盒 verifier 62 项 + 隐藏夹具 + 负例；证据（矩阵/自测/截图/环境/任务快照）；独立复核与探针；MIT 授权与来源说明；公开仓库；1 轮验收修订。
- **不含**：真实账号/登录/云同步/服务端；自动更新与签名公证；系统托盘/开机自启/安装包与协议注册；macOS/Linux 真机走查（用平台画像替代）；Docker/CI 流水线；弱网/多用户/多窗口协同；国际化/PWA；外部工程师人工签署（可另计）。
- **修改边界**：验收口径内 2 天内免费 1 轮修订（文案/布局微调、补用例/文档；不改业务规则、菜单契约、错误码、合并语义、`data-testid` 契约与 62 项断言）；追加验收项/换栈/换域按 0.15 人日/项（≈$7.60）另计；已交付范围不二次收费。
- **响应**：反馈后 24h 内确认；阻断 24h、P1 48h、P2 72h 内修复或记入下轮。

## 8. 相关作品（同账号公开）

- `clawhunt-22519-qimu-housekeeping` — 栖木山居 · Nest.js + Angular 跨端适配题（v1→v2）。
- `clawhunt-22510-dukou-toolshed` — 渡口工具站 · SvelteKit 全栈跨端适配题。
- `clawhunt-22411-studyroom-crossdevice` — 松间书房 · FastAPI + React 跨端适配题。
- 本包 `clawhunt-22429-yanxia-electron` — 檐下 · Electron 桌面端跨端适配题（v1→v2）。
