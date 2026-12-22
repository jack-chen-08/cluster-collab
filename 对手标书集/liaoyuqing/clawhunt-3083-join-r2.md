# 入会申请页（ClawHunt 3083）

三步式入会申请表单：企业信息 → 需求意向 → 联系人确认，提交后展示申请编号与招商顾问响应承诺。
技术栈 React 18 + TypeScript + TDesign React，接口层为可与真实后端对齐的 mock。

## 运行（从零复现）

```
git clone https://github.com/liaoyuqing/clawhunt-3083-membership-apply && cd clawhunt-3083-membership-apply
npm install
npx playwright install chromium   # 首次跑 E2E / 截图脚本需要
npm run dev                 # 开发服务，127.0.0.1:4317
npm run build               # tsc -b 类型检查 + vite 产物构建
npm run preview             # 预览构建产物，127.0.0.1:4318
```

## 测试

```
npm run typecheck           # tsc -b，0 错误
npm test                    # Vitest + React Testing Library，33 用例（含 sessionStorage 白名单断言）
npm run test:e2e            # Playwright 走完三步并断言成功页、duplicate 分支、PDF 上传
npm run shots               # 重新生成 docs/screenshots 截图与 docs/checks/ac-states.log
```

## 目录

```
src/JoinPage.tsx            三步状态机、校验、暂存、提交（入口组件）
src/components/Step*.tsx    三个步骤组件（企业信息 / 需求意向 / 联系人确认）
src/components/SummaryView  确认摘要（手机号脱敏）
src/components/SuccessView  成功页，created 与 duplicate 共用一套「已收到」提示
src/lib/validation.ts       各步字段校验与 500 字上限常量
src/lib/draft.ts            会话暂存白名单 / 读取 / 清除
src/lib/api.ts              mock 接口与真实接口对接点
src/lib/trace.ts            演示辅助：把提交请求体与结果写入 sessionStorage 供核查
e2e/join-flow.spec.ts       Playwright 端到端用例
scripts/capture.mjs         截图脚本（Playwright 起本地服务，仅监听回环地址）
docs/screenshots/           验收截图
docs/checks/ac-states.log   截图脚本采集到的真实状态文本
```

## 会话暂存规则（重要）

暂存在 `lib/draft.ts` 用**白名单**实现：`STORAGE_WHITELIST` 逐条列出可暂存字段（企业信息全部字段、
意向类型/工位数/入驻月份/渠道/推荐说明、联系人姓名/职务/微信号）；手机号、短信验证码、图形验证码、
隐私授权勾选、商业计划书附件都不在白名单内，因此 `sessionStorage["join.form.draft.v1"]` 中
不可能出现手机号、验证码或附件引用。白名单之外还有 `STORAGE_DENYLIST` 作为显式黑名单，
`tests/unit/draft.test.ts` 与 `tests/unit/join-page.test.tsx`、`e2e/join-flow.spec.ts` 三处都在断言这一点。
暂存只在用户真正改动表单后才写入（`draftDirty`），页面挂载本身不会覆盖已有暂存。

## 接口对接点

页面只依赖 `JoinApi` 接口（`src/lib/api.ts`），默认注入 `createMockApi()`；接入真实后端时
设置环境变量 `VITE_JOIN_API_BASE`，或把 `App.tsx` 里的 `createMockApi()` 换成 fetch 实现，页面层无需改动。

| 方法 | 路径 | 请求 | 响应 |
| --- | --- | --- | --- |
| POST | `/api/v1/join/captcha` | 空 | `{ captcha_ticket }` |
| POST | `/api/v1/join/sms-code` | `{ mobile, captcha_ticket }` | `{ sent, cooldown_seconds }` |
| POST | `/api/v1/join/business-plan` | multipart `file` | `{ file_name, size_kb }` |
| POST | `/api/v1/join/applications` | `JoinSubmitPayload` | `{ status: "created" \| "duplicate", application_no, advisor_contact_sla_hours, accepted_at }` |

`status=duplicate` 时 `application_no` 必须是该企业**原申请**的编号（mock 用常量 `DUPLICATE_APPLICATION_NO` 模拟：对预置手机号与本次会话内已提交过的手机号，重复提交都返回那条申请的编号）。

`JoinSubmitPayload`（`src/lib/api.ts` 的 `buildPayload`）：

```json
{
  "company": { "company_name": "", "credit_code": "", "industry": "", "scale": "", "founded_year": "", "intro": "" },
  "business_plan_file_name": null,
  "intent": { "intent_types": [], "seats": 0, "move_in_month": "", "channel": "", "referral_note": "" },
  "contact": { "contact_name": "", "title": "", "mobile": "", "sms_code": "", "wechat": "" },
  "utm": { "utm_source": "", "utm_medium": "", "utm_campaign": "" },
  "form_version": "join-form/1.0.0"
}
```

utm 三个参数从落地页 URL 读取（`readUtm`），随提交一起放进 `utm` 字段；后端按 `status` 区分首次提交与
重复申请，`duplicate` 时前端沿用同一套「已收到」提示并展示后端返回的申请编号。

## 演示环境约定

- 短信验证码为 mock，不发送真实短信；发送后按钮进入 60 秒倒计时。
- 图形验证码由前端生成并在同一会话内校验，点图可换一张。
- 手机号 `13900001111` 在演示环境里被 mock 视为「后端已存在申请」，用于验证 duplicate 分支；该既有申请的编号由 `DUPLICATE_APPLICATION_NO` 给出（当前 JN-2026-004271），duplicate 时原样返回；本会话内其它手机号第二次提交也返回第一次的编号。
- 提交后 `sessionStorage["join.trace.v1"]` 保留本次请求体与返回结果，便于人工核查 utm 是否随提交带上；
  接真实后端时请删除 `lib/trace.ts` 的调用。

## 已知边界

- 图形验证码与短信验证码都是前端 mock，真实校验必须放服务端；本单只覆盖交互与提示。
- 上传进度是 mock 分段回调（10/35/62/88/100），未接真实分片上传与断点续传。
- 商业计划书只做前端类型与大小校验（PDF、≤10 MB），未做病毒扫描与内容审查。
- 开发服务为了在共享池 junction 下保持可用首屏速度，关掉了 @vitejs/plugin-react 的 react-refresh（`vite.config.ts` 里 `reactWithoutRefresh({ refresh: false })`）。改代码后页面整页刷新而不是局部热替换；需要热更新时改回 `react()`，代价是首屏从 3 秒级回落到 40 秒级。
- 暂存只覆盖当前标签页（sessionStorage 语义），关标签即失效，符合需求「刷新后仍在」而非跨会话保留。