# 活动邮件模板四件套（9 个变体）

会员空间平台「上线物料与语气指南」模块下的活动生命周期邮件模板。覆盖公开活动、会员专享、闭门会三种活动类型的差异，共 9 个变体（邀请 2 + 报名结果 4 + 提醒 2 + 感谢 1），每个变体都有 HTML 与纯文本两份。

所有活动、地点、人物、地址、票号均为虚构示例值；变量标记统一写作 `{{snake_case}}`，发送端注入真实值。

## 1. 变体清单

| # | 变体 | 类别 | 适用活动类型 | 主题行 | 主按钮 |
| --- | --- | --- | --- | --- | --- |
| 1 | `invite-general` | invitation | public + member + closed_door | 邀请｜示例产业沙龙（虚构） | 立即报名 |
| 2 | `invite-closed-door` | invitation | closed_door | 闭门会邀请｜示例产业沙龙（虚构） | 提交申请 |
| 3 | `result-confirmed` | ② 报名结果 | public + member + closed_door | 报名成功｜示例产业沙龙（虚构） | 加入日历 |
| 4 | `result-waitlist` | ② 报名结果 | public + member + closed_door | 已进入候补｜示例产业沙龙（虚构） | 确认继续候补 |
| 5 | `result-pending` | ② 报名结果 | public + member + closed_door | 申请已提交｜示例产业沙龙（虚构） | 查看申请状态 |
| 6 | `result-rejected` | ② 报名结果 | public + member + closed_door | 关于您的申请｜示例产业沙龙（虚构） | 浏览其他活动 |
| 7 | `reminder-24h` | ③ 开始前提醒 | public + member + closed_door | 明日开始｜示例产业沙龙（虚构） | 查看签到码 |
| 8 | `reminder-2h` | ③ 开始前提醒 | public + member + closed_door | 即将开始｜示例产业沙龙（虚构） | 查看签到码 |
| 9 | `thankyou` | ④ 会后感谢 | public + member + closed_door | 感谢出席｜示例产业沙龙（虚构） | 下载资料 |

邀请 2 版：`invite-general` 是通用版，一份覆盖公开活动、会员专享、闭门会三类，会员差异由 `{{member_note}}` 与 `{{event_type_label}}` 承载；`invite-closed-door` 是闭门会专用版，**不展示嘉宾与议程**，地点延后披露，按钮为「提交申请」。

| 活动类型 | 邀请 | 报名结果 | 提醒 | 感谢 |
| --- | --- | --- | --- | --- |
| 公开活动 | `invite-general` | 四态任选其一 | `reminder-24h` / `reminder-2h` | `thankyou` |
| 会员专享 | `invite-general`（`{{member_note}}` + `{{event_type_label}}`） | 四态任选其一 | 同上 | 同上 |
| 闭门会 | `invite-closed-door`（无嘉宾与议程） | 四态任选其一 | 同上 | 同上 |

## 2. 目录结构

```
templates/           9 个 .html + 9 个 .txt 源模板，变量标记未替换
  manifest.json      唯一事实源：变体、主题行、预览文本、变量、触发事件、时机
  rendered/          渲染快照（变量已替换为虚构示例值），供截图与人工核对
scripts/
  render.mjs         用 manifest 的示例值填充变量标记，生成 rendered/
  check.mjs          校验脚本，69 条用例，即 npm test
  check-inline.mjs   独立复核：只读 templates/，不读 manifest、不 import 仓库脚本
  screenshot.mjs     CDP 驱动 headless Edge/Chrome，按 desktop / mobile 两种视口截图
  gen-docs.mjs       从 manifest 生成 docs/subjects.md 与 docs/variables.md
  audit-templates.mjs 静态安全审计：协议/主机白名单、空 href、禁内联事件与表单脚本
  run-negative.mjs   20 条定向篡改，要求指定用例逐条变红
config/allowed-hosts.example.json 主机白名单示例（部署时用 EMAIL_HOST_POLICY_FILE 注入）
.env.example         环境变量样例（EMAIL_HOST_POLICY_FILE / EMAIL_HOST_POLICY）
docs/
  subjects.md        主题行与预览文本表（含实测字数）
  variables.md       逐变体的变量清单、触发事件与发送时机
  email-headers.md   发送侧安全响应头（CSP / X-Frame-Options / nosniff / List-Unsubscribe）
  ics-attachment.md  .ics 附件字段说明与完整示例
  screenshots/       18 张 PNG（9 变体 × desktop/mobile）
  checks/            测试日志、负例日志与 AC 状态表
examples/
  offline-selfcheck/ 可整目录拷走的离线自检包（templates/ 19 个文件逐字节副本 + run.mjs + README）
assets/
  checkin-qr-sample.png  示例签到二维码（虚构票号）
```

## 3. 运行与测试

需要 Node.js 20 以上。脚本只依赖 Node 内置模块，无第三方依赖，因此没有 `npm install` 步骤。

```bash
npm test             # 69 条校验用例，输出落 docs/checks/test.log
npm run verify       # 独立复核 templates/（等价 scripts/check-inline.mjs）
npm run audit        # 静态安全审计：协议/主机白名单、空 href、禁内联事件与表单脚本
cd examples/offline-selfcheck && node run.mjs   # 离线自检：只需 node，断网可跑
npm run render       # 重新生成 templates/rendered/
npm run screenshots  # 重新截图，需要本机有 Edge 或 Chrome
npm run gen-docs     # 重新生成 docs/subjects.md 与 docs/variables.md
npm run shotgun      # 重新生成 docs/checks/screenshot-index.log
npm run negative     # 反向对照：20 条篡改，要求逐条变红
npm run ac-states    # 重新生成 docs/checks/ac-states.log
```

`examples/offline-selfcheck/` 可以整目录拷到任意位置、断网运行，只读该目录内的 `templates/`（9 份 `.html` + 9 份 `.txt` + `manifest.json`）。

## 4. 注入约定（务必遵守）

模板是静态资产，变量标记未替换。**必须经 `scripts/render.mjs` 注入**：

- 文本类变量走 `escapeHtml`：转义 `&` `<` `>` `"` `'` 五种字符，注入 `<img src=x onerror=alert(1)>` 只会变成纯文本。
- `_url` 结尾的变量（含 `checkin_qr_url`）走 `safeUrl`：只放行 `https://` 绝对地址，且先过四道形态检查——长度 ≤1024、无控制字符、**无 userinfo**、路径无空段 `//`，再过主机白名单。
- 二维码只认 `image_hosts`、`.ics` 只认 `calendar_hosts`，两者**不继承** `static` / `parents`，避免图片位借道通用清单。
- **白名单只从环境变量读，缺失即拒绝工作（fail-closed）**：未注入 `EMAIL_HOST_POLICY` / `EMAIL_HOST_POLICY_FILE` 时直接抛错，不落任何默认值。
- 缺变量直接抛错，不会静默留空或保留标记。

## 5. 邮件框架约定

- **600px 固定宽**：容器 `<table role="presentation" width="600">`，窄屏由媒体查询切到 100%。
- **table 布局**：只用 `role="presentation"` 的表格，不用 `div` 做栅格，Outlook Word 渲染引擎不会塌陷。
- **移动端媒体查询**：`@media(max-width:600px){table{width:100%}}` 写在 head 内唯一 `<style>` 里。
- **隐藏预览文本**：`<body>` 首个元素是 `display:none;max-height:0;overflow:hidden` 的 div，每个变体只有一处。
- **图片位**：二维码固定 168×168，带 `alt="签到二维码"` 与 `referrerpolicy="no-referrer"`。
- **外链**：所有 `<a>` 都带 `target="_blank"` 与 `rel="noopener noreferrer"`；正文里不内置 CSP meta（会被邮箱客户端剥离）。

## 6. 语气指南

写在 `templates/manifest.json` 的 `tone_guide` 字段，校验脚本会按此扫描：

1. 称「您」，不用「亲」「宝宝」等口语化称呼。
2. 主题行与预览文本不写具体日期时间，改用「明日开始」「即将开始」这类相对说法，具体时间只放在正文变量里。
3. 行动号召动词开头：立即报名 / 提交申请 / 加入日历 / 查看签到码 / 报名下一场。
4. 拒绝类文案先给结论再给理由，不指责收件人，并给一个可去的替代活动。
5. 正文不出现价格、折扣与付款信息。

## 7. 对接点

模板本身不含业务逻辑，发送端需要提供三样东西：

1. **变量值**：按 `docs/variables.md` 的清单逐项填充，空值会导致变量标记原样发出。
2. **触发**：每个变体在 `manifest.json` 的 `trigger` 里写明「状态字段 → 目标值」与触发条件，9 个变体的触发两两不同。

| 变体 | 触发事件（字段 → 目标值） | 发送时机 |
| --- | --- | --- |
| `invite-general` | `signup_state → invited` | 名单确认后 T-14d 起分批发送；活动开始前 7 天对未报名者补发 1 次，同一活动对同一收件人最多 2 封 |
| `invite-closed-door` | `access_mode → invite_only` | 名单确认后 T-21d 起分批发送；申请截止后不再补发，仅对已提交申请者在审核前 1 天提醒 |
| `result-confirmed` | `signup_state → confirmed` | 状态变更后 60 秒内发送；同一报名同一状态只发一次，重发需人工触发 |
| `result-waitlist` | `signup_state → waitlisted` | 状态变更后 60 秒内发送；候补转为 confirmed 或 expired 时另发对应结果邮件，不重复发送本模板 |
| `result-pending` | `signup_state → pending_review` | 提交成功后即时发送；审核结果出来时另发 confirmed 或 rejected 模板 |
| `result-rejected` | `signup_state → rejected` | 审核结论落库后 60 秒内发送；同一报名只发一次，不重复触达 |
| `reminder-24h` | `time_reached → T-24h` | 活动开始前 24 小时（T-24h），按活动开始时间倒推，误差不超过 15 分钟 |
| `reminder-2h` | `time_reached → T-2h` | 活动开始前 2 小时（T-2h），误差不超过 10 分钟；未签到时不再补发 |
| `thankyou` | `event_status → ended` | 活动结束后次日 10:00 发送；未签到者不发，改走「未能到场」单独流程 |

3. **附件**：`result-confirmed` 需附带 `.ics`，字段与坑位见 `docs/ics-attachment.md`。

## 8. 证据

- 校验用例：`docs/checks/test.log`（69 条，全 PASS）
- AC 状态对照：`docs/checks/ac-states.log`，由 `npm run ac-states` 从 manifest 与两份日志生成
- 截图：`docs/screenshots/`，9 个变体各 desktop（720px 视口）与 mobile（375px 视口）两张，共 18 张
- 静态安全审计：`npm run audit` 输出 `OK audit templates=9 hrefs=19 srcs=1 attrs_quoted=yes violations=0`
- 离线自检：`OK offline variants=9 invites=2 results=4 reminders=2 subject<=25 preheader<=40 vars_sync=yes`

## 9. 反向对照（证明校验不是空转）

`npm test` 全绿只能说明当前产物符合规则，不能说明校验本身有效。`scripts/run-negative.mjs` 会按 `docs/checks/neg-cases.json` 逐条对模板做定向篡改，每改一条就重跑全部用例，要求指定用例变红。实测 `SUMMARY negative=20 red=20 unexpected_green=0`，明细见 `docs/checks/negative.log`。

## 10. 截图索引

`docs/checks/screenshot-index.log` 由 `scripts/shot-index.mjs` 读取 PNG 头生成，记录每张图的真实像素尺寸、字节数与对应变体。
