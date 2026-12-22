# 订阅消息授权组件与通知设置页（微信原生小程序 · TypeScript · TDesign）

本工程实现会员小程序 v1 的订阅消息授权能力：一个按业务触发点解析模板组合的 `requestSubscribe(trigger)` 工具模块、一次被永久拒绝后的引导条处理，以及一个列出 9 类通知与剩余次数的通知设置页。所有服务端调用当前为接口桩（mock），页面与工具模块不感知 mock 与真实实现的差异。

## 1. 运行环境与安装

| 项目 | 值 |
| --- | --- |
| 运行方式 | 微信开发者工具打开仓库根目录（`miniprogramRoot` 为 `miniprogram/`） |
| 基础库 | 3.17.5 |
| 组件库 | TDesign 小程序组件 1.18.0（由 `npm run build:npm` 复制到 `miniprogram/miniprogram_npm/`） |
| 语言 | TypeScript（开发者工具开启 TypeScript 编译插件） |
| Node | 18 及以上（本次实测 26.13.1） |

```bash
npm install          # 安装依赖
npm run build:npm   # 把 tdesign-miniprogram 复制进 miniprogram/miniprogram_npm
npm run typecheck   # tsc --noEmit
npm test            # vitest run
npm run verify      # build:npm + typecheck + test 一条龙
```

真实测试输出见 `docs/checks/typecheck.log` 与 `docs/checks/test.log`（均为 UTF-8 无 BOM）。逐条验收状态见 `docs/checks/ac-states.log`，仓库匿名可访问性实测见 `docs/checks/repo-access-evidence.json`。

## 2. 目录结构

```
miniprogram/
  config/subscribe-triggers.ts   9 个模板目录 + 6 个触发点的模板组合（唯一事实来源）
  utils/subscribe.ts              requestSubscribe / requestSingleTemplate / 上报体构造 / 引导条状态
  utils/settings.ts               9 类通知的剩余次数、按钮文案、主开关解析
  utils/signup.ts                 报名提交与订阅请求的同步编排
  pages/signup/index.*            报名页（触发点 signup_submit 的真实入口）
  pages/me/notify-settings/index.*  通知设置页（9 类通知 + 主开关 + 引导条）
  mock/subscriptions.ts           接口桩：GET grants / POST grants / 提交报名
  services/subscriptions.ts       服务边界（换成真实 wx.request 时只改这一个文件）
tests/                            6 个 vitest 用例文件
shots/                            模拟器截图证据
record/                           模拟器录屏证据
docs/checks/                      机读证据日志
scripts/build-npm.mjs             TDesign 组件复制脚本
```

## 3. 六个触发点与模板映射

| 触发点 | 场景 | 模板 key | 模板名 | 单次模板数 |
| --- | --- | --- | --- | --- |
| `signup_submit` | 报名提交（普通） | `signup_result` + `waitlist_result` | 报名结果 + 候补结果 | 2 |
| `signup_submit` | 报名提交（闭门会） | `review_result` + `waitlist_result` | 审核结果 + 候补结果 | 2 |
| `ticket_reminder` | 电子票页「开启活动提醒」 | `event_reminder` + `survey_invite` | 活动提醒 + 问卷邀请 | 2 |
| `handoff_submit` | 转人工提交 | `handoff_reply` | 人工回复 | 1 |
| `butler_chat` | 管家对话 | `butler_reply` | 管家回复 | 1 |
| `post_publish` | 发布动态 | `post_review` | 动态审核结果 | 1 |
| `deactivation_submit` | 提交注销 | `deactivation_progress` | 注销进度 | 1 |

约束：微信单次订阅授权最多 3 个模板。`config/subscribe-triggers.ts` 在模块加载时执行 `assertTriggerRules()`，一旦某个触发点模板数超过 3、出现重复、引用未知模板或目录里有模板没有被任何触发点使用，直接抛错而不是静默截断。

## 4. 为什么必须同步调用 wx.requestSubscribeMessage

微信规定 `wx.requestSubscribeMessage` 只能在**用户点击事件的处理函数内同步调用**。一旦放进 `await` 之后、Promise 回调里或 `setTimeout` 里，调用会被判定为「用户手势已失效」，接口直接失败。

本工程的写法（`miniprogram/pages/signup/index.ts` 的 `onSubmit`）：

```ts
const start = beginSignupSubmit({
  closedDoor: this.data.closedDoor,
  grants: this.data.grants,
  wxApi,
  report: (body) => subscriptionApi.reportGrants(body),
  submit: () => subscriptionApi.submitSignup({ ... }),   // 报名请求在订阅请求之后才开始
});
```

`beginSignupSubmit`（`miniprogram/utils/signup.ts`）内部顺序固定为：先 `requestSubscribe(trigger)`（同步调用 `wx.requestSubscribeMessage`），再 `deps.submit()` 发起报名请求；中间没有任何 `await`、`.then` 或定时器。`tests/trigger-combo.spec.ts` 用调用序号断言了「subscribe 在 submit 之前」这一时序。

## 5. 拒绝后的引导条

`GET grants` 返回 `always_rejected=true` 的模板不会再进入弹窗请求：

- 组合里全部模板都被拒绝 → 完全不调用 `wx.requestSubscribeMessage`，直接显示引导条；
- 组合里部分模板被拒绝 → 被拒绝的模板从 `tmplIds` 中剔除，只请求剩余模板，同时给出引导条。

引导条文案固定为「你已关闭此类通知，可在设置中开启」，点击操作按钮调用 `wx.openSetting({ withSubscriptions: true })`。

## 6. 通知设置页

- 列出 9 类通知：报名结果、审核结果、候补结果、活动提醒、问卷邀请、人工回复、管家回复、动态审核结果、注销进度；
- 每行显示剩余可接收次数（`剩余 N 次`；为 0 时显示 `已用完`）与按钮（有次数为「再订阅一次」，为 0 为「重新授权」）；
- 页面顶部说明「一次性订阅：每授权一次可接收一条通知」；
- 用 `wx.getSetting({ withSubscriptions: true })` 读取并显示订阅消息主开关状态；
- 底部按钮调用 `wx.openSetting({ withSubscriptions: true })`；
- 每行「再订阅一次」只请求该行对应的一个模板，成功后剩余次数 +1。

## 7. 验收标准与证据对照

| AC | 内容 | 代码 | 测试 | 证据 |
| --- | --- | --- | --- | --- |
| AC1 | 6 个触发点模板组合与配置一致且每次不超过 3 个 | `miniprogram/config/subscribe-triggers.ts` | `tests/trigger-combo.spec.ts`、`tests/max-three.spec.ts` | `docs/checks/ac-states.log` |
| AC2 | `always_rejected=true` 时不调用 `wx.requestSubscribeMessage` 而显示引导条 | `miniprogram/utils/subscribe.ts` | `tests/always-rejected.spec.ts` | `shots/notice-bar.png` |
| AC3 | 上报请求体与 wx 回调结果一致 | `miniprogram/utils/subscribe.ts`、`miniprogram/services/subscriptions.ts` | `tests/report-body.spec.ts` | `docs/checks/ac-states.log` |
| AC4 | 设置页截图中能看到 9 类通知与各自剩余次数 | `miniprogram/pages/me/notify-settings/` | `tests/settings-list.spec.ts`、`tests/main-switch.spec.ts` | `shots/settings.png` |
| AC5 | 提交报名后弹出订阅授权框 | `miniprogram/pages/signup/index.ts` | `tests/trigger-combo.spec.ts`（时序断言） | `record/simulator-subscribe-flow.mp4`、`shots/subscribe-dialog-demo.png`（**模拟器录屏，非真机**） |

## 8. 对接点（当前为接口桩）

`miniprogram/services/subscriptions.ts` 是唯一的服务边界，三个方法当前转发到 `miniprogram/mock/subscriptions.ts`：

| 方法 | 目标接口 | 说明 |
| --- | --- | --- |
| `getGrants` | `GET /api/mini/subscriptions/grants` | 返回 `{ templates, updatedAt }`，`templates[key] = { remaining, alwaysRejected }` |
| `reportGrants` | `POST /api/mini/subscriptions/grants` | 请求体 `{ trigger, results, ts }`，`results` 的键是模板 id |
| `submitSignup` | 报名接口 | 返回 `{ ticketId }` |

接入真实后端时只需替换该文件的三个实现为 `wx.request`，页面与工具模块无需改动。模板 id 当前使用本地模板代号（`TMPL_*`），接入真实账号时替换为微信后台签发的模板 id。

## 9. 已知缺口

1. **AC5 未满足真机要求**：本次取证在微信开发者工具模拟器中完成，没有连接真机。原因是本机无 adb / scrcpy / 未接安卓设备，无法产生真机录屏。
2. **授权弹窗是演示适配器**：模拟器所用测试号没有配置任何订阅消息模板，真实 `wx.requestSubscribeMessage` 会直接失败，控制台原文为 `requestSubscribeMessage:fail No template data return, verify the template id exist`。为能完整展示交互，报名页提供了 `demoAuth=1` 入口启用的演示适配器，它与官方 API 保持同样的 `tmplIds` / `success` 契约，但面板上明确标注「模拟器演示面板（非微信官方弹窗）」，页面顶部同样标注「演示模式：授权面板为演示适配器（模拟器取证用，非微信官方弹窗）」。该适配器仅在显式传入 `demoAuth=1` 时启用，默认路径调用的是真实 `wx.requestSubscribeMessage`。
3. **上报接口为 mock**：见第 8 节，尚未对接真实后端。
4. **模板 id 为本地代号**：`TMPL_*` 需要替换为微信后台签发的真实模板 id。

## 10. 复现步骤

```bash
npm install
npm run build:npm
npm run typecheck
npm test
```

在微信开发者工具中导入本仓库后：

- 打开 `pages/me/notify-settings/index` 查看 9 类通知与剩余次数；
- 打开 `pages/me/notify-settings/index?demo=alwaysRejected` 查看引导条状态；
- 打开 `pages/signup/index` 点击「提交报名」触发订阅授权流程；
- 打开 `pages/signup/index?demoAuth=1` 使用演示适配器查看完整授权交互（面板已标注为演示）。

## 11. AC5 前置条件与补录说明

AC5 要求「真机录屏：提交报名后弹出订阅授权框」。本次交付**没有**真机录屏，**AC5 未达成**，卡在两个前置条件上（检测脚本 `tools/check-ac5-prereq.mjs`，原始输出 `docs/checks/ac5-prereq.log`，退出码 1）：

| 缺失前置条件 | 本机实测 | 证据 |
| --- | --- | --- |
| 无安卓真机 | 未安装 adb（PATH 与常见 Android SDK 目录均无 `adb`），`adb devices` 无法枚举、0 台设备；未安装 scrcpy；无任何安卓设备连接 | `docs/checks/ac5-prereq.log` 中「adb 可执行文件」「adb devices 设备数」「scrcpy 可执行文件」三行结论均为 missing |
| 测试号未配置订阅消息模板 | 开发者工具登录的是测试号 `wxe31bc806057b0c24`，该账号未配置任何订阅消息模板，真实 `wx.requestSubscribeMessage` 直接失败，控制台原文 `requestSubscribeMessage:fail No template data return, verify the template id exist` | `docs/checks/console-real-api.log`；`docs/checks/ac5-prereq.log` 中「项目 appid」「订阅消息模板可用性证据」两行结论均为 missing |

关于仓库内已有录屏，明确声明以免误解：

- `record/simulator-subscribe-flow.mp4` 是**微信开发者工具模拟器录屏，不是真机录屏**，不得当作 AC5 达成的证据；它记录的是模拟器里「提交报名 → 弹出订阅面板」的交互过程。
- 片中授权面板是 `demoAuth=1` 启用的**演示适配器**，面板与页面都标注了「非微信官方弹窗」；它只用于展示交互与回调契约，不能替代微信官方弹窗。
- 因此 AC5 的验收状态是**未达成**，`docs/checks/ac-states.log` 的 AC5 各行已按「前置条件缺失 · 已如实标注」记录，未做任何替代性表述。

补齐路径见 `docs/ac5-real-device-recording-guide.md`：设备与账号前置、工程侧模板 id 替换、允许与取消各录一次的步骤、文件命名（`record/real-device-accept.mp4` / `record/real-device-cancel.mp4`）、README 需补的设备型号/系统版本/复现步骤，以及录完后的复验方式。拿到真机与已配置模板的账号后按该清单补录即可，业务代码无需改动（演示适配器由 `demoAuth` 参数切换，默认关闭）。

