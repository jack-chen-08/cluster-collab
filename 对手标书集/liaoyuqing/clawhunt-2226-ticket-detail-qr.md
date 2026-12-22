# 会员空间平台 · 小程序电子票页（pages/ticket/detail）

微信原生小程序 + TypeScript + TDesign 小程序组件实现的电子票页：本地生成二维码、按服务器时间倒计时并在剩余 10 秒时自动刷新、进入页面调高屏幕亮度并在离页时恢复、断网保留最后一张二维码、used / revoked / expired 三态用印章替代二维码。

本仓库对应工单 2226【S3-MINI-058】，页面路由为 `pages/ticket/detail?signup_id=...`。数据来自 `GET /api/mini/tickets/{signup_id}`，当前以可注入 transport 的 mock 实现（需求允许先用接口桩），真实后端对接点见下文「对接真实后端」。

## 技术栈

| 项 | 选型 |
| --- | --- |
| 运行环境 | 微信原生小程序（canvas type="2d"） |
| 语言 | TypeScript 5.7（strict / noUnusedLocals / noUnusedParameters，`noEmit` 只做类型检查） |
| 组件库 | tdesign-miniprogram 1.18.0（`t-tag`） |
| 二维码 | qrcode-generator 2.0.4（MIT，纯 JS，已 vendor 到 `miniprogram/vendor/qrcode-generator/`，运行时零依赖、零网络） |
| 测试 | vitest 5.1.2（node 环境，全部跑在假时钟上，不依赖模拟器） |
| 解码校验 | jsqr 1.4.0（仅 devDependency，测试里把矩阵栅格化后解码，证明二维码真的能扫） |

## 目录结构

```
miniprogram/
  app.ts / app.json / app.wxss / sitemap.json     应用入口
  pages/ticket/detail.{ts,json,wxml,wxss}         本单交付的电子票页
  pages/demo/backdrop.*                           取证用中转页（20 秒后自动返回，制造真实 onHide/onShow）
  controller/ticket-controller.ts                 页面状态机：拉取、倒计时、阈值刷新、可见性、断网、三态
  controller/brightness-controller.ts             亮度保存/调高/恢复（注入 BrightnessApi）
  services/ticket-transport.ts                    契约 + MockTicketTransport + wx.request 适配器
  services/ticket-contract.ts                     响应类型与校验（isTicketResponse）
  utils/qr-code.ts                                qrcode-generator 适配：矩阵、canvas 2d 绘制、栅格化
  utils/request-log.ts                            可注入请求日志（序号/时间/触发原因/结果）
  utils/ticket-format.ts                          倒计时、票号分组、时间窗、时钟偏移计算（纯函数）
  utils/wx-adapters.ts                            wx.request / wx.get·setScreenBrightness 适配
  utils/timers.ts                                 setInterval 注入（测试用假定时器）
  vendor/qrcode-generator/                        MIT 编码器源码（含 UPSTREAM-README.md）
tests/                                            正向单测 + 反向对照 + 证据生成
docs/checks/                                      截图与机读日志（交付证据）
scripts/build-npm.mjs / scripts/vendor-qrcode.mjs 构建辅助
```

## 环境要求

- Node.js 18+（本机实测 v26.13.1），npm 9+（本机实测 11.20.0）
- 微信开发者工具（仅用于本地预览与截图取证，非必需）

## 安装、运行与测试

```bash
npm install
npm run build:npm      # 把 tdesign-miniprogram 的 miniprogram_dist 拷进 miniprogram/miniprogram_npm
npm run typecheck      # tsc --noEmit
npm test               # vitest run，正向 + 反向 + 证据生成
npm run evidence       # 只重跑证据生成，刷新 docs/checks/*.log
npm run verify         # build:npm + typecheck + test 一次跑完
```

开发者工具导入本目录，编译后进入 `pages/ticket/detail`。`miniprogram/miniprogram_npm` 由 `npm run build:npm` 生成，未纳入版本库。

## 演示入口（同一套业务代码，仅换 mock 场景）

页面用查询参数选择 mock 场景，便于逐态验收。因为开发者工具命令行传 query 时 `&` 会在 cmd 层被截断，页面同时接受一个免 `&` 的 `demo` 参数：

```
pages/ticket/detail?demo=valid     正常票（二维码 + 倒计时，60 秒有效期）
pages/ticket/detail?demo=used      已签到（灰色印章「已签到 13:58」，无二维码）
pages/ticket/detail?demo=revoked   已作废（「已作废」，无二维码）
pages/ticket/detail?demo=expired   活动已结束（「活动已结束」，无二维码）
pages/ticket/detail?demo=offline   断网（首次成功渲染，倒计时到 10 秒的刷新失败，保留最后一张二维码并提示）
pages/ticket/detail?demo=fast      14 秒有效期的正常票（4 秒即命中 10 秒阈值，便于现场观察刷新）
pages/ticket/detail?demo=away      打开 1.5 秒后跳到中转页，20 秒后自动返回（真实 onHide/onShow）
```

`demo` 存在时会自动打开页面底部调试面板：显示 `scenario`、刷新阈值、计时状态、亮度状态、累计请求数，以及最近 8 条请求日志（序号 / 时刻 / 触发原因 / 结果 / 状态码 / 耗时 / 方法 / 路径）。`signup_id` 缺省为 `SIGNUP-DEMO-0001`。

## 数据契约

`miniprogram/services/ticket-contract.ts`：

```ts
type TicketStatus = 'valid' | 'used' | 'revoked' | 'expired';

interface TicketResponse {
  signup_id: string;
  status: TicketStatus;
  activity: { title: string; starts_at: string; ends_at: string; site_name: string };
  holder: { name: string; company: string };
  ticket_no: string;
  qr_token: string;
  qr_expires_at: string;   // ISO8601，服务器时钟
  server_time: string;     // ISO8601，同一次响应的服务器时钟
  checked_in_at?: string;  // status=used 时给出，用于「已签到 HH:mm」
}
```

请求路径集中在 `TICKET_API_PREFIX = '/api/mini/tickets/'`，一次请求即 `GET /api/mini/tickets/{signup_id}`。

## 对接真实后端

页面只依赖 `TicketTransport` 接口（`fetchTicket(signupId, reason)`）。默认装配 `MockTicketTransport`；把 `miniprogram/config/app-config.ts` 的 `API_BASE_URL` 换成真实网关地址（配置来自环境/构建注入，不进仓库），并使用仓库内已提供的 `HttpTicketTransport`（`utils/wx-adapters.ts` 的 `wxRequester` 适配 `wx.request`）即可，页面与控制器无需改动：

```ts
// 现成实现，位于 services/ticket-transport.ts
new HttpTicketTransport({ baseUrl: API_BASE_URL, log, requester: wxRequester, header: {} })
```

日志层只记录路径（不记录 host），因此 `log.externalRequests()` 始终为空即代表「没有任何非本接口的请求」。

## 关键实现

- **本地二维码**：`utils/qr-code.ts` 调用 vendored 的 qrcode-generator（纯 JS），`createQrMatrix()` 编码、`drawQrOnCanvas()` 在 canvas 2d 上按整数 cell 绘制并留 4 模块静区。全程同步、无网络、无 webview、无第三方生成服务。
- **消除手机时钟偏差**：`computeRemainingMs(expiresAt, serverTime, receivedAtLocal, nowLocal)` 只用「本次响应内的服务器时间差」减去「本机单调流逝时间」，手机时钟本身偏多少都不影响。
- **10 秒阈值刷新**：控制器每秒 tick；`remaining <= 10` 时立刻 `refresh('countdown')`，并用 `refreshRequested` 保证同一代二维码只触发一次；新响应到达后倒计时按新的 `qr_expires_at - server_time` 归位。
- **onHide / onShow**：`onHide` 停 ticker、释放亮度、保留状态；`onShow` 立即 `refresh('onShow')`（首次进入是 `initial`），然后重新计时。隐藏期间没有任何定时器，因此不可能发出请求。
- **三态不渲染二维码**：控制器只在 `status === 'valid'` 时调用 `renderQr`，其余状态调用 `clearQr`、停表，页面用 `wx:if="{{view.qrVisible}}"` 包住 canvas，`wx:elif="{{view.statusText}}"` 显示印章。
- **亮度**：`BrightnessController` 进入时读一次原值并写 1，`release()` 恢复原值；重复 acquire 不再读、重复 release 只恢复一次；读失败则不写屏（避免把用户亮度改成 1 后无法恢复）。
- **断网**：请求失败时保留当前二维码与倒计时，按错误类型显示「网络异常，二维码可能已过期」或「票务服务暂时不可用，二维码可能不是最新」；倒计时继续走，归零显示「二维码已过期」，但同一代二维码不会无限重试。
- **无保存入口**：页面不调用 `wx.saveImageToPhotosAlbum` / `wx.canvasToTempFilePath`，也没有保存按钮；静态扫描用例会检查这一点。

## 验收标准与复现方法

每条 AC 都有可运行命令、期望值、边界与反向对照。汇总日志见 `docs/checks/`。

### AC1 剩余 10 秒自动刷新（并在刷新后归位）

```bash
npx vitest run tests/controller-refresh.spec.ts   # 4 用例
npm run evidence                                  # 生成 docs/checks/ac1-countdown-refresh.log
```

期望：49 秒时 `remaining=11` 且请求数仍为 1；第 50 秒 `triggers=[10]`、请求 #2 的 `reason=countdown`；刷新后 `remaining` 回到 60、二维码 token 变化、文案回到「60 秒后自动刷新」。三个周期后 `triggers=[10,10,10]`、请求 4 条（initial + 3×countdown）。

模拟器现场：`?demo=fast`（14 秒 TTL，4 秒命中阈值），`docs/checks/fast-refresh.png` 里倒计时 13 秒、请求 #2/#3 都是 `countdown`。

失败长相：阈值写成 11 秒 → `triggers=[11]`，`ac1Pass()` 返回 false（`tests/negative/negative-control.spec.ts` 断言必须变红）；每代二维码重复触发 → 请求数 > 4。

### AC2 隐藏期间不发请求、回前台立即刷新

```bash
npx vitest run tests/controller-visibility.spec.ts  # 4 用例
npm run evidence                                     # docs/checks/ac2-hide-show.log
```

期望：`onHide` 后假定时器 `activeCount=0`、亮度恢复；隐藏 120 秒请求数仍为 1；`onShow` 后请求 #2 的 `reason=onShow`、`remaining=60`、计时恢复。判定窗口取半开区间 `[hide, show)`，`onShow` 自身那条请求不算隐藏期请求。

模拟器现场：`?demo=away` 触发真实页面切换，`docs/checks/ac2-away-return.png` 的请求日志显示 `#1 10:22:45 initial`、`#2 10:23:10 onShow`，中间 25 秒没有任何请求行。

失败长相：隐藏期间定时器没停 → 隐藏窗口内出现 `request.startedAt`；`onShow` 不刷新 → 第二条请求缺失或 reason 不是 `onShow`。

### AC3 used / revoked / expired 不出现二维码

```bash
npx vitest run tests/controller-status.spec.ts   # 5 用例
npx vitest run tests/page-structure.spec.ts      # 6 用例（canvas 必须在 qrVisible 分支内）
npm run evidence                                 # docs/checks/ac3-status-render.log
```

期望：三态 `renderQr=0`、`qrVisible=false`、`clearQr` 恰好 1 次、计时器 0、请求 1 条（不再轮询）；印章文案分别为「已签到 13:58」「已作废」「活动已结束」。反向对照：valid 必须 `renderQr=1`。

截图：`docs/checks/used.png`、`revoked.png`、`expired.png` 里票面只有印章，没有 canvas；`valid.png` 有二维码可扫。

### AC4 离页后亮度恢复

```bash
npx vitest run tests/brightness.spec.ts          # 8 用例，全部注入 mock wx API
npm run evidence                                 # docs/checks/ac4-brightness.log
```

期望：进入 `getScreenBrightness` 读到 0.42 → `setScreenBrightness(1)`；`onHide` 恢复 0.42；`onShow` 再次调到 1；`onUnload` 再恢复 0.42。调用序列 `[1, 0.42, 1, 0.42]`，最终亮度等于进入前。边界：原亮度为 0 也要正确恢复；重复 acquire 只读一次；重复 release 只恢复一次；读失败不写屏；写失败不标记 boosted。

失败长相：把恢复值写成 `brightness || 1` → 原亮度 0 的用例变红；在 `onHide` 里忘记 release → 序列缺 0.42。

### AC5 生成二维码零外部网络请求

```bash
npx vitest run tests/qr-code.spec.ts             # 8 用例，含 jsQR 解码与静态扫描
npm run evidence                                 # docs/checks/ac5-qr-local-only.log
```

期望：编码前后请求计数不变（1 → 1），`log.externalRequests()` 为 0；3 个 payload 栅格化后 jsQR 解码结果与原文一致。静态扫描确认 `utils/qr-code.ts` 与 vendor 源码中不含 `wx.request` / `wx.downloadFile` / `fetch(`。开发者工具 network 缓冲区见 `docs/checks/devtools-network.log`：本页面不发起 wx.request。

失败长相：把编码换成远端接口 → `externalRequests()` 非空、请求计数增加，`ac5Pass()` 变红（反向用例里有注入外部 URL 的对照）。

## 测试与实测结果

| 命令 | 退出码 | 结果 |
| --- | --- | --- |
| `npm run build:npm` | 0 | 复制 tdesign-miniprogram 到 miniprogram_npm |
| `npm run typecheck` | 0 | 无输出 |
| `npm test` | 0 | 10 个文件 / 64 个用例全部通过（含反向对照） |
| `npm run evidence` | 0 | 刷新 docs/checks 下 6 份机读日志 |

完整输出见 `docs/checks/selftest.log`。

## 证据清单（docs/checks/）

| 文件 | 内容 |
| --- | --- |
| `valid.png` | 正常票：二维码、票号 9F3A 2C9E、倒计时、请求日志 |
| `used.png` | 已签到：印章「已签到 13:58」，无二维码 |
| `revoked.png` | 已作废：印章「已作废」，无二维码 |
| `expired.png` | 活动已结束：印章「活动已结束」，无二维码 |
| `offline.png` | 断网：保留二维码、提示「网络异常，二维码可能已过期」、日志含 countdown 失败 |
| `fast-refresh.png` | 阈值命中：倒计时归位到 13 秒，日志 #2/#3 均为 countdown |
| `ac2-away-return.png` | 真实 onHide→20 秒→onShow：日志 #1 initial、#2 onShow，中间无请求 |
| `ac1-countdown-refresh.log` | AC1 逐秒采样与请求日志 |
| `ac2-hide-show.log` | AC2 隐藏窗口与回前台请求 |
| `ac3-status-render.log` | 三态 renderQr / qrVisible / clearQr 统计 |
| `ac4-brightness.log` | 亮度调用序列 |
| `ac5-qr-local-only.log` | 编码前后请求计数与解码结果 |
| `ac-states.log` | 固定字段（AC / 状态项 / 期望值 / 实测值 / 证据文件）状态表 |
| `devtools-network.log` / `devtools-console.log` | 开发者工具 network / console 抓取（已脱敏） |
| `selftest.log` | 安装、类型检查、测试的完整输出 |

## 已知缺口

1. 后端未接入：数据来自 mock，切换真实后端只需替换 transport（见「对接真实后端」）。
2. 录屏：微信开发者工具模拟器不能导出视频，AC1/AC2 用截屏 + 请求日志 + 单元测试替代，未提供 mp4。
3. `pages/demo/backdrop` 是为取证保留的演示页，只在 `?demo=away` 时被访问；正式集成可删除该页与对应 3 行跳转代码。
4. 小程序页面生命周期在真机上还受系统后台策略影响，本仓库只保证 `onHide/onShow/onUnload` 语义与测试覆盖一致。

## 许可

本仓库代码 MIT。`miniprogram/vendor/qrcode-generator/` 为 Kazuhiko Arase 的 qrcode-generator 2.0.4（MIT），原样保留许可证说明。
