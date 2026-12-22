# 会员空间平台 · 注销申请页（pages/me/deactivate）

微信小程序原生 + TypeScript + TDesign 小程序组件库实现的「隐私与注销」三步流程与状态视图。
接口当前由本地 mock 承接，接入后端时只需替换 `miniprogram/services/deactivate-api.ts` 里的四个函数体。

## 入口与流程

- 入口路径：我的 → 设置（`pages/me/settings/settings`）→ 隐私与注销（`pages/me/deactivate/deactivate`）
- 第一步「注销须知」：5 条注销后果 + 15 天冷静期说明 + 4 段须知正文；**必须滚动到内容底部**「下一步」才可点
- 第二步「前置检查」：调用 `GET /api/mini/me/deactivate/precheck`，逐项展示 blockers 与 warnings；
  每个 blocker 的「去处理」按钮按 code 跳转（未结束报名 → `pages/me/signups/signups`、未关闭咨询 → `pages/me/consults/consults`、
  企业管理员 → 弹窗说明后转人工 `pages/me/service/service`）；blockers 未清零不能进入第三步
- 第三步「确认提交」：选择注销原因（不再使用 / 账号重复 / 隐私顾虑 / 其他+文字说明），
  输入短语「确认注销」后提交按钮才可点；点击提交时**先调 `wx.login` 取新 code** 一并提交，
  同时调用 `wx.requestSubscribeMessage` 申请「注销进度」订阅消息授权
- 提交成功后切状态视图：「注销申请已提交，将于 X 月 X 日完成」+ 剩余天数 + 「撤回申请」（二次确认后调撤回接口）
- 再次进入按 `GET /api/mini/me/deactivate` 返回的 status 直接渲染：`submitted` / `processing` / `rejected`（含不通过原因）

## 目录结构

```
miniprogram/
  app.ts / app.json / app.wxss            小程序入口，app.ts 注入订阅消息模板 id
  pages/me/deactivate/                    注销申请页（页面只做渲染与编排）
  pages/me/settings/                      设置页（注销入口）
  pages/me/signups/                       未结束报名的处理页（blocker 跳转目标）
  pages/me/consults/                      未关闭咨询的处理页（blocker 跳转目标）
  pages/me/service/                       管家团队转人工页（企业管理员 blocker 跳转目标）
  components/step-notice/                 第一步：注销须知正文（纯展示）
  components/step-precheck/               第二步：前置检查阻断项与提醒
  components/step-confirm/                第三步：原因选择 + 确认短语 + 订阅授权状态
  components/status-view/                 状态视图：submitted / processing / rejected
  utils/notice-gate.ts                    纯逻辑：滚动到底判定与按钮门禁（AC1）
  utils/precheck.ts                       纯逻辑：阻断项拦截与「去处理」路由映射（AC2）
  utils/confirm-gate.ts                   纯逻辑：确认短语门禁与请求体构造（AC3/AC4）
  utils/status-view.ts                    纯逻辑：状态视图映射与剩余天数（AC5）
  utils/deactivate-flow.ts                纯逻辑：提交编排（订阅 + wx.login + 提交）
  utils/types.ts                          领域类型定义
  services/deactivate-api.ts              接口服务层（当前 mock，注释标出真实对接点）
  services/wx-sdk.ts                      wx.login / 订阅消息授权封装
  mock/deactivate-data.ts                 虚构会员、须知文案、阻断项、三种状态记录
  mock/api.ts                             四个接口的 mock 实现（含错误分支）
tests/                                    vitest 单元测试（node 环境跑纯逻辑）
evidence/                                 模拟器真实渲染截图
docs/checks/ac-states.log                 AC × 状态项 × 期望值 × 实测值 × 证据文件
docs/reproduce.md                        从零复现（安装/测试/编译/截图）步骤
```

## 运行

```bash
npm install --registry=https://registry.npmmirror.com
npm run typecheck        # tsc --noEmit
npm run test             # vitest run
```

微信开发者工具：导入本目录（`project.config.json` 已配置 `miniprogramRoot: miniprogram/`、
`useCompilerPlugins: ["typescript"]`、`packNpmManually` 与 `packNpmRelationList`），然后「工具 → 构建 npm」，
编译后进入 `pages/me/deactivate/deactivate`。`project.config.json` 的 `condition` 里预置了 5 个编译模式：
`state=none`、`state=submitted`、`state=processing`、`state=rejected`、`step=precheck`。

## 测试

```bash
npx vitest run
```

最近一次结果：7 个测试文件 / 47 条用例全部通过（exit 0），`npx tsc --noEmit -p tsconfig.json` 无错误。
四类验收项对应的用例：

| AC | 测试文件 | 用例名 |
| --- | --- | --- |
| AC1 | `tests/notice-gate.test.ts` | AC1-a 未滚动（scrollTop=0）时下一步不可点；AC1-b 滚动到一半仍在 8px 容差之外时不可点；AC1-c 滚到底部（含容差）后下一步可点，提示切换为已读；AC1-d 差 1px 到容差边界时按容差放行，差得更多则拒绝；AC1-e 内容短于一屏视为可读（scrollHeight 为 0 的未测量态不放行）；AC1-f 非法滚动尺寸一律不放行（保守失败） |
| AC2 | `tests/precheck.test.ts` | AC2-a 存在 blockers 时不能进入第三步；AC2-b blockers 清零后才允许进入第三步；AC2-c 加载中或检查失败时一律不放行；AC2-d 未结束报名 → /pages/me/signups/signups；AC2-e 未关闭咨询 → /pages/me/consults/consults；AC2-f 企业管理员 → 转人工入口 /pages/me/service/service 并带移交说明；AC2-g 三个跳转目标都在 app.json 的 pages 里真实存在；AC2-h 视图模型把待处理数量写进标题，warnings 全量保留 |
| AC3 | `tests/confirm-gate.test.ts` | AC3-a 空输入时提交按钮不可点；AC3-b 输入近似但不相同的文案时提交按钮仍不可点；AC3-c 输入「确认注销」且已选原因时提交按钮才可点；AC3-d 未选原因时即便短语正确也不可点；选「其他」需补充说明；AC3-e 提交在途时按钮保持不可点，防重复提交；AC3-f 首尾空白不改变判定，reasonReady 覆盖四种原因 |
| AC4 | `tests/submit-flow.test.ts` | AC4-a 提交请求体带 wx.login 新 code、选中原因与订阅授权结果；AC4-b 每次提交都现取 code，不复用上一次的 code；AC4-c 点击提交会调用订阅消息授权，请求体记录授权结果；AC4-c2 模板未配置时授权调用点返回 skipped，提交照常完成；AC4-d wx.login 失败时不发提交请求，也不吞掉订阅授权异常；AC4-e 短语不匹配或未选原因时不取 code、不发请求；AC4-f 订阅授权异常按 error 记录，提交仍继续；mockSubmitDeactivate 拒绝缺失 code 与不匹配短语 |
| AC5 | `tests/status-view.test.ts`、`tests/withdraw-flow.test.ts` | 状态视图：submitted / processing / rejected / none 四态映射、时间格式与剩余天数、撤回二次确认文案、三步流程步骤门禁；撤回交互：AC5-w1 取消二次确认不调用撤回接口（withdraw 调用 0 次、返回 cancelled）、AC5-w2 确认后按申请单号调一次撤回接口（入参 DA-2026-0917、返回 ok）、AC5-w3 撤回接口异常归约为 failed 不抛、AC5-w4 二次确认自身异常按取消处理 |
| 装配 | `tests/page-contract.test.ts` | 页面已注册、四个本地组件挂载且 4 件套齐全、按 step 与 mode 互斥渲染、TDesign 组件前缀声明 |

## 截图取证

截图由微信开发者工具模拟器（iPhone 12/13 Pro，CSS 视口 390x844，dpr 3）真实渲染，PNG 原始尺寸 435x939。
命令模板（`-c <客户端隔离位>` 换成本机可用的位号）：

```
wechatide -c <client> simulator_open_page --project <项目绝对路径> --page pages/me/deactivate/deactivate --query "step=notice"
wechatide -c <client> simulator_screenshot --project <项目绝对路径> --path evidence/ac1-01-notice-top.png --optimize false
wechatide -c <client> automation_element_action --project <项目绝对路径> --action scrollTo --selector "#notice-scroll" --x 0 --y 99999
wechatide -c <client> simulator_screenshot --project <项目绝对路径> --path evidence/ac1-02-notice-bottom.png --optimize false
```

| 截图 | 页面状态 | 命令要点 |
| --- | --- | --- |
| `evidence/ac1-01-notice-top.png` | 第一步，未滚动 | `--query "step=notice"` |
| `evidence/ac1-02-notice-bottom.png` | 第一步，已滚到底 | 先 `scrollTo #notice-scroll` 再截图 |
| `evidence/ac2-01-precheck-blockers.png` | 第二步，3 条阻断项 | `--query "step=precheck"` |
| `evidence/ac3-01-confirm-blocked.png` | 第三步，未填短语 | `--query "step=confirm"` |
| `evidence/ac5-01-submitted.png` | submitted 状态视图 | `--query "state=submitted"` |
| `evidence/ac5-02-processing.png` | processing 状态视图 | `--query "state=processing"` |
| `evidence/ac5-03-rejected.png` | rejected 状态视图 | `--query "state=rejected"` |
| `evidence/ac5-04-withdraw-confirm.png` | submitted 视图点「撤回申请」后的二次确认 | 先 `--query "state=submitted"`，再调页面 `onWithdraw`，等弹窗渲染后截图 |
| `evidence/ac5-05-withdrawn.png` | 确认撤回后回到第一步 | 同上，确认弹窗后等待 1.2s，截图回到须知第一步 |

AC 逐项实测值（含 AC3/AC4 的运行态回读与 AC5 撤回交互）见 `docs/checks/ac-states.log`。

撤回两条截图的命令（弹窗由页面 `onWithdraw` 触发，自动化里直接调页面方法，等价于点击「撤回申请」）：

```
wechatide -c <client> simulator_open_page --project <项目绝对路径> --page pages/me/deactivate/deactivate --query "state=submitted"
wechatide -c <client> automation_evaluate --project <项目绝对路径> --fn-source "<调用页面 onWithdraw 的函数字符串>"
wechatide -c <client> simulator_screenshot --project <项目绝对路径> --path evidence/ac5-04-withdraw-confirm.png --optimize false
```

## mock 接口与对接点

| 方法 | 路径 | 服务层函数 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/mini/me/deactivate` | `fetchDeactivateRecord(state?)` | 返回当前注销记录；status=none 表示未申请 |
| GET | `/api/mini/me/deactivate/precheck` | `fetchPrecheck(scenario?)` | 返回 blockers / warnings / checked_at |
| POST | `/api/mini/me/deactivate` | `submitDeactivate(payload)` | 提交注销申请，请求体见下 |
| POST | `/api/mini/me/deactivate/withdraw` | `withdrawDeactivate(applicationId)` | 撤回冷静期内的申请 |

提交请求体（`DeactivateRequest`）：

```json
{
  "client_request_id": "deact-<base36 时间戳>-<随机串>",
  "reason": "no_longer_use | duplicate_account | privacy_concern | other",
  "reason_text": "选择 other 时的文字说明，其余为空串",
  "confirm_phrase": "确认注销",
  "login_code": "wx.login 当场获取的新 code",
  "subscribe": "accept | reject | skipped | error",
  "cooling_off_days": 15,
  "submitted_at": "ISO 时间戳",
  "client": { "channel": "wechat-mini", "version": "1.0.0" }
}
```

订阅消息：`miniprogram/app.ts` 的 `onLaunch` 里用 `configureSubscribeTmplIds([...])` 注入模板 id；
当前注入的是 mock 模板 id，真实 id 由「订阅消息」配置下发后替换该行即可。未注入时授权调用点返回 `skipped`，提交不中断。

## 已知限制

- 接口全部走本地 mock（有 200ms / 480ms 的人工延迟），未接后端；后端就绪只需替换 `deactivate-api.ts` 四个函数体。
- 订阅消息模板 id 为 mock 值，真机需在小程序后台申请「注销进度」模板后注入真实 id。
- `processing` 状态下的资料清除进度由服务端驱动，前端只按返回的 `expected_complete_at` 展示剩余天数。
- 撤回后的「重新提交」会重置为第一步，重新计算 15 天冷静期（与需求一致）。
- 未接入真实登录态：`wx.login` 的 code 是否有效由服务端校验，mock 只校验非空。

## 数据说明

页面内所有姓名、企业、手机号、单号均为虚构示例数据（如「林舟」「示例企业」「示例会员空间」「DA-2026-0917」），不涉及任何真实客户或个人信息。
