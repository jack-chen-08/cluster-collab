# 报价审批可点击原型 · SL-APPROVAL（工单 S1-PROTO-019 / pid 2519）

会员空间平台「报价审批」模块的**可点击静态原型**（Stage i 蓝图与命名）。
覆盖审批列表（`/sales/approvals`，分「待我审批」「我发起的」「已处理」三个标签页）与审批详情页，
含分级审批流程条、驳回重提、版本对比（V1 / V2 变化字段高亮）、超时标记与全部状态画板。

- **交付形态**：纯静态 HTML / CSS / 原生 JS，无后端、无数据库、无构建步骤、无 npm 依赖。
- **技术栈说明**：订单统一约定的工作台前端为 React + TypeScript + TDesign。
  本单属「可点击原型」类交付物（category=other，Stage i 蓝图），交付物要求为「Figma 链接或静态 HTML」，
  因此用**零依赖静态 HTML** 实现，以保证任何审阅者双击即可打开、无需安装任何运行时。
  视觉规范按 TDesign 的配色与组件语义手绘（主色 #0052d9、圆角 4–6px、状态色语义一致），
  业务规则层（`assets/rules.js`）已独立成**无 DOM 依赖的纯函数模块**，后续接入 React + TDesign 时可原样复用。
- **数据**：全部虚构（企业、空间、账号、金额、时间），不含任何真实个人信息或企业信息；不出现客户名称。
- **金额口径**：一律以「分」存整数，展示层除以 100 格式化。
- **外部依赖**：无。规则模板来自 S1-RULE，本原型用**接口桩 / mock**（静态数据 + 纯函数规则），
  对接点见下方「对接点说明」。

---

## 1. 快速开始

### 方式 A：直接双击打开（零安装）

```
打开仓库根目录的 `index.html` 即可（双击或拖进浏览器）。
```

### 方式 B：本地起一个静态服务器（推荐，hash 路由更稳）

```
cd <仓库根目录>
python -m http.server 8080
```

然后用浏览器打开该地址下的 `index.html`（端口号 8080 是本机静态服务端口，仅示例）。

### 方式 C：跑测试与重新生成证据

```
cd <仓库根目录>
node scripts/run-tests.mjs         # 业务规则单测（node:test，零依赖），并把真实输出以 UTF-8 写入 evidence/test-run.log
node scripts/capture-evidence.mjs  # 重新截取全部画板并做 DOM 断言
python scripts/record-reject.py    # 真鼠标点击 / 键盘输入重录驳回流程并写逐步状态日志（需 playwright）
```

退出码说明见下方；`record-reject.py` 全部断言通过时退出 `0`，否则非 `0`。

预期输出（尾部）：

```
[summary] boards=15 failed=0
[summary] evidence=<本工程目录>/evidence
```

退出码：`run-tests.mjs` 全通过为 `0`（透传 `node --test` 的退出码）；`capture-evidence.mjs` 有断言未命中时为 `1`，找不到浏览器时为 `2`。

---

## 2. 目录结构

```
<仓库根目录>/
├─ index.html                  # 原型入口（单页应用，按 hash 路由）
├─ assets/
│  ├─ app.css                  # 全部样式（TDesign 风格手绘）
│  ├─ rules.js                 # 业务规则纯函数模块（无 DOM 依赖，可被 node:test 单测）
│  ├─ mock-data.js             # 虚构测试数据 + 接口桩（派生值统一由 rules.js 计算）
│  ├─ app.js                   # 工具函数 + 路由外壳 + 审批列表页
│  ├─ views.js                 # 审批详情页（报价摘要 / 超权限明细 / 流程条 / 审批意见 / 记录）
│  ├─ views2.js                # 版本对比页 + 画板索引页
│  └─ main.js                  # 路由分发与全部交互绑定
├─ scripts/
│  ├─ boards.mjs               # 画板清单（入口 hash / 截图文件名 / 必须命中的关键文案）
│  ├─ capture-evidence.mjs     # 逐张截图 + DOM 断言 + 生成证据日志（含 UTF-8 运行日志）
│  ├─ run-tests.mjs            # 跑 node:test 并把真实输出写入 evidence/test-run.log（UTF-8）
│  ├─ test-reporter.mjs        # 零依赖自定义测试 reporter：逐条 ok N - 名称 + 结尾 # tests/# pass/# fail 汇总
│  ├─ record-reject.py         # Playwright 真实操作录屏：驳回必填流程（录屏 + 逐步 DOM 状态日志）
│  └─ anon-check.mjs           # 无 token 匿名访问复核（仓库与关键文件 HTTP 200）
├─ test/
│  └─ rules.test.js            # 业务规则单测（20 个用例）
├─ docs/
│  └─ INTERACTION.md           # 交互说明（逐页面 / 逐操作的入口→操作→预期；含驳回录屏说明）
└─ evidence/
   ├─ screenshots/             # 15 张画板截图（真实截取本原型页面）
   │  ├─ board-01-list-pending.png
   │  ├─ board-02-list-mine.png
   │  ├─ board-03-list-done.png
   │  ├─ board-04-detail-supervisor.png
   │  ├─ board-05-detail-director.png
   │  ├─ board-06-detail-gm.png
   │  ├─ board-07-reject-reason-required.png
   │  ├─ board-08-version-diff.png
   │  ├─ board-09-overtime.png
   │  ├─ board-10-empty-pending.png
   │  ├─ board-11-conflict.png
   │  ├─ board-12-submit-failed.png
   │  ├─ board-13-loading.png
   │  ├─ board-14-error.png
   │  ├─ board-15-effective-pdf.png
   │  └─ index.json            # 画板 → 截图 → 断言清单（机器可读）
   ├─ ac-states.log            # AC × 状态 × 期望 × 实测 × 证据文件（同值文本日志）
   ├─ dom-assert.log           # 每张画板的截图字节数与 DOM 断言结果
   ├─ test-run.log             # node --test 真实输出（UTF-8）
   ├─ capture-run.log          # 截图脚本真实输出（UTF-8，脚本自写）
   ├─ reject-flow-recording.webm # AC2 驳回必填流程的真实操作录屏（Playwright recordVideo，1440×900）
   ├─ reject-flow-steps.log    # 录屏同值的逐步文本证据：URL / 弹窗 / 提示 / 输入值 / toast 状态
   └─ anon-check.log           # 匿名访问复核真实输出（UTF-8）
```

---

## 3. 画板与验收标准对照

| # | 画板 | 对应 AC | 入口 | 截图文件 |
|---|------|---------|------|---------|
| 01 | 审批列表 · 待我审批（运营总监视角，3 条） | AC5 / 列表 | `#/sales/approvals?tab=pending&role=C-004` | `evidence/screenshots/board-01-list-pending.png` |
| 02 | 审批列表 · 我发起的（招商专员视角，3 条） | AC5 / 列表 | `#/sales/approvals?tab=mine&role=A-107` | `evidence/screenshots/board-02-list-mine.png` |
| 03 | 审批列表 · 已处理（运营总监视角，2 条） | AC5 / 列表 | `#/sales/approvals?tab=done&role=C-004` | `evidence/screenshots/board-03-list-done.png` |
| 04 | 审批详情 · 超出 0-5 个百分点 → 招商主管（该单等待 48.8 小时，顶部同时显示动态超时提醒） | **AC1 / AC4** | `#/sales/approvals/QT-2026-00417` | `evidence/screenshots/board-04-detail-supervisor.png` |
| 05 | 审批详情 · 超出 5-10 个百分点 → 运营总监 | **AC1** | `#/sales/approvals/QT-2026-00423` | `evidence/screenshots/board-05-detail-director.png` |
| 06 | 审批详情 · 超出 10 个百分点以上 → 总经理 | **AC1** | `#/sales/approvals/QT-2026-00438` | `evidence/screenshots/board-06-detail-gm.png` |
| 07 | 驳回弹窗 · 未填写原因必填提示（静态截图；真实点击过程见录屏 `evidence/reject-flow-recording.webm`） | **AC2** | `#/sales/approvals/QT-2026-00417?modal=reject&demo=error` | `evidence/screenshots/board-07-reject-reason-required.png` |
| 08 | 版本对比 · V1 与 V2 变化字段高亮 | **AC3** | `#/sales/approvals/QT-2026-00417/versions` | `evidence/screenshots/board-08-version-diff.png` |
| 09 | 超时标记 · 超过 48 小时未处理并提示已通知上级（`QT-2026-00402`，已等待 121 小时） | **AC4** | `#/sales/approvals/QT-2026-00402` | `evidence/screenshots/board-09-overtime.png` |
| 10 | 无待审批空态 | **AC5** | `#/sales/approvals?tab=pending&role=B-012&mode=empty` | `evidence/screenshots/board-10-empty-pending.png` |
| 11 | 审批已被他人处理的冲突提示 | **AC5** | `#/sales/approvals/QT-2026-00436?mode=conflict` | `evidence/screenshots/board-11-conflict.png` |
| 12 | 提交失败提示 | **AC5** | `#/sales/approvals/QT-2026-00436?mode=submit-fail` | `evidence/screenshots/board-12-submit-failed.png` |
| 13 | 加载骨架屏 | 范围要求 | `#/sales/approvals?tab=pending&role=C-004&mode=loading` | `evidence/screenshots/board-13-loading.png` |
| 14 | 报错状态 | 范围要求 | `#/sales/approvals?tab=pending&role=C-004&mode=error` | `evidence/screenshots/board-14-error.png` |
| 15 | 审批通过 · 报价单「已生效」并可导出 PDF | 规则 | `#/sales/approvals/QT-2026-00391` | `evidence/screenshots/board-15-effective-pdf.png` |

截图均由无头 Chromium（优先取 Playwright 安装的 `chrome-headless-shell`，也可用环境变量 `PROTO_BROWSER` 指定浏览器）**真实截取本原型页面**生成（`scripts/capture-evidence.mjs`），
每张同时做 DOM 断言：关键文案必须全部出现在渲染后的 DOM 中；带 `absent` 断言的画板（05 / 06 不应出现超时提醒）若命中了这些文案同样判 FAIL，并使脚本退出码为 1。

### 3.1 真实操作录屏：驳回必填原因（AC2 返修）

- **文件名**：`evidence/reject-flow-recording.webm`（VP9，1440×900，25 fps，时长 12.64 秒，约 2.1 MB）。它是用 Playwright 驱动真实 Chromium 打开本原型、用鼠标点击与键盘输入走完流程时由 `recordVideo` 录下的**真实操作录屏**，不是静态图片拼接或对既有截图的二次加工；脚本见 `scripts/record-reject.py`。
- **录屏画面与步骤**：
  1. 打开 `#/sales/approvals/QT-2026-00417` 审批详情页（顶部可见红色「超时提醒」，底部有「驳回」按钮）。
  2. 点「驳回」→ 弹出「驳回报价审批 · QT-2026-00417」弹窗，「驳回原因」输入框为空并自动聚焦。
  3. 不填原因直接点「提交驳回」→ **弹窗不关闭**，输入框边框变红，下方出现红字「驳回原因必填，未填写无法提交」。
  4. 点输入框，用键盘逐字输入驳回原因 → 红字提示随输入消失。
  5. 再点「提交驳回」→ **弹窗关闭**，出现绿色 toast「驳回已提交，原因：…（已通知发起人）」，页面回到审批详情。
- **同值文本证据**：`evidence/reject-flow-steps.log` 是录屏同一轮操作逐步读真实 DOM 写下的状态快照（6 个 STEP 行：URL / 弹窗 aria / 弹窗是否可见 / mask 数 / 输入值 / 错误提示可见性与文字 / toast 文字；末尾 `ASSERTIONS=14 passed=14 failed=0`、`RESULT PASS`），因为平台通常不解析视频，这些数值就是录屏内容的机器可读对照。
- **静态截图对照**：`evidence/screenshots/board-07-reject-reason-required.png` 是直接带 `demo=error` 参数进入的校验错误态**静态截图**，只用来看画面样式；「点了提交才报错、弹窗没关」的因果由上面的录屏与逐步日志证明。
- **复现**：`python scripts/record-reject.py`（Playwright Python 同步 API + Chromium headless，录完把系统临时目录里的 `.webm` 原样拷入 `evidence/`，同时重写逐步日志；不改页面代码，仅在录制时注入鼠标红圈与步骤字幕辅助层）。录后可用 `ffprobe evidence/reject-flow-recording.webm` 核对时长与编码。

---

## 4. 业务规则（虚构示例值）

| 规则 | 取值 | 实现位置 |
|------|------|---------|
| 发起人授权上限 | 整体折扣率上限 1.00 个百分点 | `assets/rules.js` `STARTER_CAP` |
| 分级阈值 | 超出 0-5 个百分点 → 招商主管；5-10 → 运营总监；>10 → 总经理 | `assets/rules.js` `BANDS` / `levelByExcess` |
| 审批流程条 | 恒定 4 节点：发起人 → 招商主管 → 运营总监 → 总经理；任一档位下 4 个节点名称与状态文字都完整可见，当前层级蓝色「待审批」，本次不经过的层级标「本次审批不经过本层级」（不隐藏、不禁用） | `assets/rules.js` `flowNodes` + `assets/views.js` `flowFor` |
| 流程条可见性自检 | 页面渲染后用 `getComputedStyle` + `offsetWidth` 实测每个 `.flow-node` 的 display / visibility / 文字对比度（WCAG），结果写入隐藏节点 `#flow-selfcheck`（`FLOWCHECK nodes=4 visible=4 readable=4 …`），供无头截图断言校验 | `assets/main.js` `flowSelfCheck` |
| 驳回 | 原因必填，非空校验通过后才允许提交 | `assets/rules.js` `validateRejectReason` |
| 审批人约束 | 不能是发起人本人 | `assets/rules.js` `canBeApprover` |
| 超时 | 未处理时长 **超过** 48 小时（严格 `>`）显示超时标记并提示已通知上级；列表行与详情页都只由 `isOvertime(waitingHours)` 动态判定，数据里没有手写超时字段 | `assets/rules.js` `OVERTIME_HOURS` / `isOvertime` → `assets/app.js` `isRowOvertime`、`assets/views.js` `overtimeBanner` |
| 审批通过 | 报价单状态变为「已生效」，可导出 PDF | `assets/views.js` `opinionCard` + 审批记录 |
| 版本对比 | 同字段 V1 / V2 取值不同即判为变化字段并高亮 | `assets/rules.js` `diffChanged` / `diffLines` |

---

## 5. 对接点说明（真实工单对接时替换）

本单依赖 **S1-RULE（规则模板）**，当前用接口桩先行。对接点如下：

| # | 对接点 | 本原型的桩实现 | 真实对接建议 |
|---|--------|---------------|-------------|
| 1 | 审批层级规则 | `assets/rules.js` `BANDS` + `levelByExcess(excess)` | 调用规则模板服务传入 `excess`，返回层级枚举 |
| 2 | 发起人权限上限 | `assets/rules.js` `STARTER_CAP`（1.00 个百分点） | 由规则模板按发起人角色与授权范围返回 |
| 3 | 审批列表 | `assets/mock-data.js` `lists` | `GET /api/v1/approvals?tab=pending\|mine\|done` |
| 4 | 审批详情 | `assets/mock-data.js` `quotes` | `GET /api/v1/approvals/{quote_id}` |
| 5 | 提交审批意见 | `main.js` `onAction` | `POST /api/v1/approvals/{quote_id}/decisions`（`agree` / `reject`） |
| 6 | 驳回校验 | `rules.js` `validateRejectReason` + 弹窗前端拦截 | 后端同样做非空校验，前端校验仅作体验 |
| 7 | 版本对比 | `assets/mock-data.js` `diff` | `GET /api/v1/approvals/{quote_id}/versions` 返回 V1 / V2 快照 |
| 8 | 超时判定与通知 | `rules.js` `isOvertime` + 审批记录中的「系统」条目 | 后台任务扫描超 48 小时未处理单并写通知事件 |
| 9 | 冲突检测 | `main.js` `mode=conflict` 画板 | 提交返回 HTTP 409 `APPROVAL_ALREADY_HANDLED` |
| 10 | 导出 PDF | `main.js` `export-pdf` 仅提示 | 由报价单服务生成 PDF 并返回下载地址 |

---

## 6. 数据说明

全部数据为**虚构示例**：

- 会员企业：`潮汐智造`、`木棉文创`、`沧浪教育`、`青屿生物`、`竹里文旅`、`白屿家居`、`河图设计`、`拾光文化`、`澜光传媒`、`星野文旅`（均带「（虚构）」后缀）。
- 空间编号：`SP-A302` / `SP-B1201` / `SP-E209` / `SP-C205` / `SP-D508` / `SP-A401` / `SP-B602` / `SP-D901` / `SP-A702` / `SP-E1101`。
- 账号：`招商专员 · A-107`、`招商主管 · B-012`、`运营总监 · C-004`、`总经理 · D-001`（均为虚构工号）。
- 报价单号：`QT-2026-004xx` 系列（虚构编号段）。

测试脚本 `test/rules.test.js` 内含反例断言，确保数据集中不含邮箱与手机号形态的串。

---

## 7. 逐条测试与预期输出

命令一：业务规则单测

```
node scripts/run-tests.mjs
```

预期：20 个用例全部通过（自定义 reporter 逐条打印 `ok N - 名称`），输出尾部为

```
# tests 20
# pass 20
# fail 0
# cancelled 0
# skipped 0
# result PASS
```

退出码 `0`。真实输出见 `evidence/test-run.log`（脚本 `scripts/run-tests.mjs` 先跑 `node --test` 再把真实 stdout/stderr 原样落盘）。
其中 AC4 的两条新用例直接加载页面脚本、调用真实 `renderList` / `renderDetail` / `overtimeBadge`，断言超时标记只由 `waitingHours` 与 `isOvertime` 决定，并覆盖 48 / 48.01 / NaN 的边界。

命令二：截图与 DOM 断言

```
node scripts/capture-evidence.mjs
```

预期：15 行 `[board] <id> PASS shot=<字节数>B missing=none`，尾部为

```
[summary] boards=15 failed=0
[summary] evidence=<本工程目录>/evidence
```

退出码 `0`。真实输出见 `evidence/dom-assert.log`；同行文本证据见 `evidence/ac-states.log`，其中 04 画面必须命中 `id="overtime-alert"` 与「已等待 48 小时」，01 待我审批必须命中「超时 5 天未处理」，02 我发起的必须命中「超时 2 天未处理」，05 / 06 断言 `absent`（不得出现超时提醒）。

命令三：手工点检（浏览器）

```
打开仓库根目录的 `index.html`，按下表逐条点检。
```

| # | 操作 | 预期结果 |
|---|------|---------|
| 1 | 点左侧「审批列表 / 待我审批」 | 列表出现 3 条，标签页计数为 3/0/2 |
| 2 | 点「我发起的」标签 | 切到招商专员视角 3 条，含「V1 已驳回，可修改后提交 V2」 |
| 3 | 点「已处理」标签 | 2 条，含「已同意 · 报价单已生效」 |
| 4 | 点报价单 `QT-2026-00423` | 详情页流程条第 3 个节点（运营总监）为「待审批」，另外 3 个节点仍完整可见（第 2、4 个标「本次审批不经过本层级」） |
| 5 | 点报价单 `QT-2026-00438` | 详情页流程条第 4 个节点（总经理）为「待审批」，另外 3 个节点仍完整可见（其中 2 个标「本次审批不经过本层级」） |
| 6 | 详情页点「驳回」 | 弹出驳回弹窗，驳回原因输入框为空 |
| 7 | 不填原因直接点「提交驳回」 | 弹窗不关闭，红色提示「驳回原因必填，未填写无法提交」 |
| 8 | 在输入框用键盘输入原因（或点「填入」快捷文案）后再点「提交驳回」 | 输入时红字提示消失；再点「提交驳回」弹窗关闭，出现绿色 toast 提示驳回已提交 |
| 9 | 详情页点「打开 V1 / V2 版本对比」 | 进入版本对比页，第 1 行「申请折扣 / 成交价」高亮并标「旧值 / 新值」 |
| 10 | 版本对比页看汇总字段 | 成交总价、整体折扣率、超出幅度标「已变化」；目录总价与审批层级标「未变化」 |
| 11 | 点 `QT-2026-00402` | 顶部红色「超时提醒」，写明已等待 121 小时、系统已通知上级（该单 `waitingHours` 最大，按 `isOvertime` 动态判定超时） |
| 11a | 用运营总监 C-004 看「待我审批」列表，或看招商专员 A-107 的「我发起的」列表 | 00402 状态列显示「超时 5 天未处理」、00417 显示「超时 2 天未处理」，对应行浅橙底；未超时的 00423 / 00436 无此标记 |
| 11b | 打开 `QT-2026-00423`、`QT-2026-00436` 详情 | 顶部没有「超时提醒」条（等待时长未超过 48 小时） |
| 12 | 点左侧「全部画板索引」 | 15 张画板一览，每行给出入口 hash 与截图文件名 |

---

## 8. 交互说明

完整的逐页面 / 逐操作交互说明见 `docs/INTERACTION.md`（含 2.5 驳回录屏、2.7 动态超时判定的小节）。

### 8.1 返修说明（platform rework 第 1 次）

- **AC2（驳回原因必填）**：此前只有 `demo=error` 参数直开的静态错误态截图，看不出「空提交才报错且弹窗不关」的点击过程。本次补了真实操作录屏 `evidence/reject-flow-recording.webm` 与逐步 DOM 状态日志 `evidence/reject-flow-steps.log`（见 3.1 与 `docs/INTERACTION.md` 2.5），并用真实键盘输入原因后第二次提交成功；`board-07` 截图保留为静态样式对照，标题注明「静态截图；真实操作见录屏」。另外输入框的 `input` 事件现在会即时清除红字提示，与交互说明 2.5 一致。
- **AC4（超时标记）**：删除 mock 数据里手写的 `overtime` 字段，列表行（`assets/app.js` `isRowOvertime`）与详情提醒条（`assets/views.js` `overtimeBanner`）统一改为调用 `assets/rules.js` 的 `isOvertime(waitingHours)`（严格大于 48）。于是 `waitingHours=48.8` 的 `QT-2026-00417`（超时线 2026-12-11 09:24 早于原型当前时间 10:10）在 B-012 待我审批列表与详情页都出现超时标记；`board-04`、`board-01`、`board-02`、`board-09` 已重新真实截图，测试与 `evidence/test-run.log` 同步更新。
- **用例数口径**：README 旧文写的 17 个用例与日志 18 个不一致；现在测试实际为 **20 个用例全部通过**，README、日志与正文统一写 20。
