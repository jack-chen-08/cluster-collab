# 房源侧栏原型（会员空间平台 · S1-PROTO-021）

静态 HTML 可点击原型：模拟房态页点击房源色块后打开的 480px 房源侧栏，覆盖房源详情、预留/锁定/释放/延长、并发预留冲突与多种边界状态（含独立的「报错」态、预留到期自动释放、状态历史最近 10 条）。

纯静态实现，零第三方依赖、零构建、零后端、零数据库。全部数据为虚构演示数据（园区、房源编号、人名、线索、企业名均为虚构示例），不含任何真实个人信息或企业信息。

## 1. 依赖与运行环境

| 项目 | 要求 |
| --- | --- |
| 运行时 | Node.js 18 或更高（仅测试与截图脚本需要；原型页面本身不需要 Node） |
| 浏览器 | Chromium 内核浏览器（Microsoft Edge 或 Google Chrome） |
| 第三方包 | 无。`node_modules` 不存在，仓库内无 `package.json` 依赖树 |
| 后端服务 | 无。数据来自仓库内的 `app/assets/mock-data.js` |
| 数据库 | 无 |

打开原型（三种等价方式，任选其一）：

1. 直接用浏览器打开仓库里的 `app/index.html`（双击即可，`file://` 协议下全部功能可用，左侧房态页现在有 9 个房源色块）。
2. 或打开 `app/sidebar.html`（单页直开侧栏，配合地址参数直达某个状态）。
3. 或打开 `app/boards.html`（画板总览页，11 块侧栏并排）。

无需启动任何服务，无需执行安装命令。若只想静态托管，把仓库根目录整体拷到任意静态文件服务器下即可。

## 2. 目录结构

```
app/
  index.html              房态页：9 个房源色块 + 右侧 480px 侧栏
  sidebar.html            单页直开侧栏（配合 ?listing= 参数）
  boards.html             画板总览：11 块侧栏并排
  assets/
    domain.js             领域规则（预留天数、延长上限、到期自动释放、状态历史、权限判定、错误码）
    mock-data.js          虚构测试数据（9 个房源、3 个账号、3 条线索，history 约定最新在前）
    mock-api.js           接口桩（服务端状态独立，模拟并发抢占与详情加载失败）
    app.js                渲染与交互层（含报错侧栏与重试入口）
    styles.css            自绘样式（配色对齐 TDesign 基础色板）
tests/
  unit.test.cjs           领域规则单元测试（node --test tests/unit.test.cjs）
  dom-harness.html        DOM 交互测试台（无头浏览器里真实点击）
  run-dom-tests.cjs       DOM 交互测试运行器（Chromium DevTools 协议）
  take-screenshots.cjs    截图生成器（Chromium DevTools 协议）
scripts/
  run-all.cjs             一键复跑全部校验并落盘日志
  make-ac-log.cjs         生成 AC 状态同值日志
docs/
  checks/                 测试日志与 AC 状态同值日志
  screenshots/            17 张真实截取截图与清单
  interaction-spec.md     交互说明
```

## 3. 复现全部校验

```bash
node scripts/run-all.cjs
```

预期输出（四步全部成功，进程退出码 0）：

```
[OK] unit-tests  EXIT=0  → docs/checks/unit-tests.log
[OK] dom-tests  EXIT=0  → docs/checks/dom-tests.log
[OK] screenshots  EXIT=0  → docs/checks/screenshots.log
[OK] ac-states  EXIT=0  → docs/checks/ac-states-run.log

步骤总数: 4  失败: 0
```

单步执行与预期输出：

| 命令 | 预期输出 | 日志 |
| --- | --- | --- |
| `node --test tests/unit.test.cjs` | `# tests 30` / `# pass 30` / `# fail 0`，退出码 0 | `docs/checks/unit-tests.log` |
| `node tests/run-dom-tests.cjs` | `用例总数: 122  通过: 122  失败: 0`，退出码 0 | `docs/checks/dom-tests.log` |
| `node tests/take-screenshots.cjs` | `截图总数: 17  失败: 0`，退出码 0 | `docs/checks/screenshots.log` |
| `node scripts/make-ac-log.cjs` | `AC 状态日志: docs/checks/ac-states.log（122 行用例，失败 0）`，退出码 0 | `docs/checks/ac-states.log` |

截图与 DOM 测试需要本机存在 Chromium 内核浏览器。脚本按环境变量 `ProgramFiles`/`ProgramFiles(x86)`/`LOCALAPPDATA` 依次查找 Edge 与 Chrome，找不到时退出码 2 并提示，不会静默跳过。

DOM 用例运行器与截图生成器都走 Chromium DevTools 协议：启动无头 Edge/Chrome，用随机调试端口连接，按视口尺寸逐页真实渲染后再读取 DOM / 截 PNG（本机 Edge 158 的 `--dump-dom` 与 `--screenshot` 在子进程管道模式下不再产出内容，因此改走协议驱动；协议调试地址只在运行时拼接，仓库内不写回环地址字面量）。

## 4. 页面与画板对应哪条 AC

| 入口 | 打开方式 | 对应 AC |
| --- | --- | --- |
| `app/index.html` | 房态页点色块 | AC1（4 种状态可切换查看，9 个房源） |
| `app/sidebar.html?listing=vacant` | 空置侧栏 | AC1 |
| `app/sidebar.html?listing=reserved` | 已预留（他人）侧栏（默认当前时间 2026-12-11 10:00，剩余 23 小时 30 分钟） | AC1、AC3 |
| `app/sidebar.html?listing=locked` | 已锁定侧栏 | AC1 |
| `app/sidebar.html?listing=leased` | 已出租侧栏 | AC1 |
| `app/sidebar.html?listing=vacant&modal=reserve` | 预留弹窗 | AC2 |
| `app/sidebar.html?listing=vacant&modal=reserve&days=7` | 预留弹窗（7 天） | AC2 |
| `app/sidebar.html?listing=reserved&now=2026-12-11T20:00:00%2B08:00` | 他人已预留（换算后的剩余时间） | AC3 |
| `app/sidebar.html?listing=reserved&now=2026-12-12T09:29:00%2B08:00` | 到期前 1 分钟的对照：仍为已预留、剩余 1 分钟、预留按钮置灰、无到期释放历史 | AC3 |
| `app/sidebar.html?listing=reserved&now=2026-12-12T09:30:00%2B08:00` | 到达到期时刻：自动释放为空置、预留按钮可点、历史最新一条为到期自动释放 | AC3 |
| `app/sidebar.html?listing=reserved_extended` | 已延长 1 次的预留 | AC4 |
| `app/sidebar.html?listing=vacant&conflict=1` | 并发冲突提示 | AC3 |
| `app/sidebar.html?listing=reserved_mine&modal=release` | 释放弹窗 | 范围要求 |
| `app/sidebar.html?listing=photo_missing` | 照片缺失状态 | 范围要求（边界） |
| `app/sidebar.html?listing=history_empty` | 状态历史为空 | 范围要求（边界） |
| `app/sidebar.html?listing=history_long` | 状态历史最近 10 条（原始 12 条，最新在前） | AC5 |
| `app/sidebar.html?listing=vacant&load=error` | 报错：房源详情加载失败（独立状态，侧栏主体错误说明 + 重试加载入口） | AC6 |
| `app/sidebar.html?listing=vacant&error=1` | 操作失败提示条（正常空置侧栏 + 顶部「操作失败」toast，不是报错态） | AC6（对照） |
| `app/boards.html` | 画板总览（11 块并排：原 8 块 + 到期自动释放 + 历史最近 10 条 + 报错） | AC1（画板齐全） |

其它可用参数：`?actor=me|other|supervisor` 切换当前操作人，`?now=<ISO 时间>` 固定「当前时间」以观察剩余时间变化与到期自动释放，`?load=error` 直达详情加载失败的报错态（重试会清掉该故障并恢复渲染），`?error=1` 只弹一次「操作失败」提示条、不影响侧栏状态。

## 5. 截图清单与画面内容

全部 17 张截图由 `node tests/take-screenshots.cjs` 用本机无头浏览器真实打开上表页面截取，文件在 `docs/screenshots/`，机器可读清单在 `docs/screenshots/manifest.json`。

| 文件 | 画面内容 |
| --- | --- |
| `01-state-vacant.png` | 空置侧栏：房源基础信息、4 个实景照片位、目录价 24,000 元/工位·月、状态历史 3 条、底部「预留 / 延长预留 / 释放 / 创建报价并锁定」四个按钮 |
| `02-state-reserved.png` | 已预留（他人）侧栏：状态徽标「已预留」，提示区显示预留人「周明轩（演示账号）（他人）」与剩余时间 23 小时 30 分钟，「预留」按钮为灰色禁用态 |
| `03-state-locked.png` | 已锁定侧栏：状态徽标「已锁定」，提示区显示关联报价编号 QT-2026-1187 与「创建报价时自动锁定」说明 |
| `04-state-leased.png` | 已出租侧栏：状态徽标「已出租」，提示区显示租户企业「虚构企业·南屿智能（示例）」与合同到期日 2027-03-31 |
| `05-reserve-modal.png` | 预留弹窗：关联线索下拉（3 条虚构线索）、预留天数 1-7 天共 7 个单选项且默认高亮第 3 项、摘要显示「将被预留 3 天」与到期时间 |
| `06-reserve-modal-7days.png` | 预留弹窗切到 7 天：单选高亮第 7 项，摘要改为「将被预留 7 天」，到期时间顺延 7 天 |
| `07-reserved-other-locked.png` | 他人已预留（把演示当前时间设为 2026-12-11 20:00，剩余时间随当前时间算成 13 小时 30 分钟）：「预留」按钮灰色禁用，底部写明「该房源已被 周明轩（演示账号） 预留，无法再次预留」 |
| `08-extend-disabled.png` | 已延长 1 次的预留：「延长预留」按钮灰色禁用，提示区「延长次数 1 / 1」，底部写明「该预留已延长过 1 次，不能再次延长」 |
| `09-release-modal.png` | 释放弹窗：确认释放房源 甲-A-1207 的预留，展示当前预留人，说明释放后回到空置 |
| `10-conflict-toast.png` | 并发冲突：模拟他人抢先预留后，后提交者看到「已被他人预留」提示条，含预留人与剩余时间 |
| `11-photo-missing.png` | 照片缺失状态：4 个照片位中 2 个显示虚线「照片缺失」提示 |
| `12-history-empty.png` | 状态历史为空：历史区块显示「暂无状态变更记录」空态 |
| `13-error-toast.png` | 仅「操作失败」提示条（`?error=1`）：顶部 toast 显示「操作失败 / 操作失败：服务暂时不可用，请稍后重试」；侧栏仍是正常的空置房源（基础信息、价格、状态历史、可点的预留按钮都在），没有进入报错侧栏 |
| `14-boards-overview.png` | 画板总览（2000×5300）：11 块 480px 侧栏并排，原 8 块 + 画板 9 到期自动释放（2026-12-12 09:30 结算后的空置与到期释放历史）+ 画板 10 状态历史最近 10 条（原始 12 条，最新在前）+ 画板 11 报错（房源详情加载失败、主体错误说明 + 重试加载入口） |
| `15-load-error.png` | 报错态（`?load=error`，独立于操作失败提示条）：侧栏状态徽标为红色「报错」，主体只有错误标记、标题「房源详情加载失败」、错误说明、错误码「LOAD_FAILED · HTTP 503」与「重试加载」按钮；不渲染基础信息/价格/状态历史/底部操作按钮，也没有顶部 toast |
| `16-reservation-expired.png` | 到期自动释放（`?listing=reserved&now=2026-12-12T09:30:00%2B08:00`，到达到期时刻）：原他人预留已过期，状态回到空置，顶部徽标「空置」，预留按钮可点（不再置灰），状态历史最新一条为「2026-12-12 09:30 系统（到期自动释放） 预留到期自动释放（原预留人：周明轩（演示账号）） 已预留 → 空置」，原两条历史紧随其后 |
| `17-history-long.png` | 状态历史最近 10 条（`?listing=history_long`，原始 12 条）：画板只展示最近 10 条且最新在前，第一条 2026-12-10 16:05 释放预留，第 10 条 2026-11-19 10:30 预留 2 天，最早的 2 条（2026-11-18 更新配套说明、房源上架）被截掉 |

## 6. 领域规则要点

* 预留天数可选 1-7 天，默认 3 天；到期时间 = 提交时刻 + 天数。
* **到期自动释放由规则层实现**：`domain.js` 的 `isExpired` / `applyExpiry` 在每次读取、判断和操作前按当前时间结算；`now >= expiresAt`（到期时刻本身即算到期）时状态回到空置、原预留信息清空、预留按钮可点；预留、延长、释放、锁定、操作按钮判定与接口桩 `snapshot` / `isReservedByOther` / `reserve` 都先按同一 `now` 结算，所以过期后本人或他人都能直接重新预留（不再 409），过期后延长/释放返回 `NOT_RESERVED`，锁定按空置处理。
* 到期结算幂等：同一条过期预留只追加一条状态历史（时间为 `expiresAt`，操作人为「系统（到期自动释放）」，动作写明原预留人，状态变化「已预留 → 空置」），重复读取不会重复记账。
* 同一房源已被他人预留（且未到期）时，预留按钮置灰并显示预留人与剩余时间；到期前 1 分钟仍为已预留、剩余 1 分钟。
* 两人同时预留时，后提交者看到「已被他人预留」提示（接口桩先做并发检查，不做前端写死）。
* 延长预留最多 1 次；只有预留人本人可延长；达到上限后按钮置灰。
* 释放仅预留人或主管可操作。
* 创建报价时自动锁定房源，侧栏显示关联报价编号。
* 状态历史只保留最近 10 条且**最新在前**：`mock-data.js` 的 `history` 约定新→旧，`domain.js` 的 `pushHistory` 把新记录插到最前并截前 10 条，`buildView` 直接取前 10 条、不再反转；超过 10 条时丢弃最早记录。示例房源 `history_long` 原始 12 条，画板只显示 2026-12-10 16:05 到 2026-11-19 10:30 这 10 条。
* **两种「失败」分开**：①「报错」= 房源详情加载失败（`?load=error`），是侧栏自身状态：状态徽标红色「报错」，主体只显示错误说明、错误码 `LOAD_FAILED` / HTTP 503 与「重试加载」入口，不渲染基础信息、价格、历史与底部按钮；点击重试会清除故障并恢复空置侧栏，出现「已重新加载」提示条。②「操作失败」= 正常侧栏上的顶部提示条（`?error=1`）：toast 标题「操作失败」，说明「操作失败：服务暂时不可用，请稍后重试」，侧栏状态与按钮不受影响。
* 金额以「分」为整数存储，展示时换算为元；目录价支持按工位·月与按平方米·月两种计价。

完整交互说明见 `docs/interaction-spec.md`。

## 7. 对接点（mock 先行）

本单交付的是 Stage i 可点击原型，无后端与数据库。数据与并发行为由仓库内的接口桩 `app/assets/mock-api.js` 承担。后续后端工单落地时，只需替换这一层适配器，领域规则 `app/assets/domain.js` 与页面 `app/assets/app.js` 不改。

| 对接点 | 桩里的实现 | 生产实现应为 |
| --- | --- | --- |
| 房源快照 | `ProtoApi.snapshot(listingKey, now)`（先按 now 结算到期） | 房源详情查询接口 |
| 房源详情加载 | `ProtoApi.loadDetail(key, now)` → 故障时 `{ok:false, httpStatus:503, code:'LOAD_FAILED', message:ERROR_MESSAGE.LOAD_FAILED}`；无此房源时 404 `NOT_FOUND`；成功 `{ok:true, httpStatus:200, listing}` | 房源详情查询接口，失败时返回错误说明与可重试标识 |
| 详情故障演示 | `ProtoApi.simulateDetailFailure()` / `ProtoApi.clearDetailFailure()`（`?load=error` 触发，重试时清除） | 无需生产实现，仅原型演示用 |
| 预留 | `ProtoApi.reserve(key, payload)` → 冲突时返回 HTTP 409 + `ALREADY_RESERVED` + 预留人 + 剩余时间 | 房源预留接口，服务端在同一事务内做并发检查 |
| 延长预留 | `ProtoApi.extend(key, payload)` | 预留延长接口，服务端校验延长上限与预留人身份 |
| 释放 | `ProtoApi.release(key, payload)` → 无权时返回 HTTP 403 + `FORBIDDEN` | 预留释放接口，服务端校验预留人或主管 |
| 锁定 | `ProtoApi.lock(key, payload)` | 创建报价接口，成功即锁定并回传报价编号 |
| 并发演示 | `ProtoApi.simulateConcurrentReserve(key, opts)` | 无需生产实现，仅原型演示用 |

桩里保留了 HTTP 状态码与业务错误码（`INVALID_DAYS` / `ALREADY_RESERVED` / `NOT_VACANT` / `EXTEND_LIMIT_REACHED` / `EXTEND_NOT_OWNER` / `NOT_RESERVED` / `FORBIDDEN` / `SERVER_ERROR` / `LOAD_FAILED` / `NOT_FOUND`），可直接作为后端接口契约草案；到期结算属于领域规则（`ProtoDomain.isExpired(listing, now)` / `ProtoDomain.applyExpiry(listing, now)`，后者返回 `{released, listing}`），生产后端应在读取与写操作前按同一「当前时间」执行等价结算。

金额字段当前以「分」为整数（`priceCents`）传入领域层，展示层统一换算为元，符合平台统一技术约定。

## 8. 证据目录

| 路径 | 内容 |
| --- | --- |
| `docs/checks/unit-tests.log` | 30 条领域规则单元测试的完整输出与退出码（含到期自动释放、历史截断、报错态接口） |
| `docs/checks/dom-tests.log` | 122 条 DOM 交互用例的完整输出与退出码 |
| `docs/checks/screenshots.log` | 17 张截图生成的完整输出与退出码 |
| `docs/checks/ac-states.log` | AC 状态同值日志：AC / 状态项 / 期望值 / 实测值 / 证据文件（122 行用例） |
| `docs/checks/ac-states-run.log` | `make-ac-log` 步骤的运行输出与退出码 |
| `docs/checks/dom-tests.json` | 122 条 DOM 用例的机器可读结果（含浏览器名、通过数、失败数） |
| `docs/screenshots/` | 17 张 PNG 与 `manifest.json` 清单 |
| `docs/interaction-spec.md` | 交互说明 |
