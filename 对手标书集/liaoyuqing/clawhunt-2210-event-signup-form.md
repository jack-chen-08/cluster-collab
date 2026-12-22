# 会员空间 · 活动报名表单页（微信原生 + TypeScript + TDesign）

会员空间平台的活动报名表单页：进入页面自动带出会员档案资料，按活动下发的 `custom_questions` 渲染三种题型，前端完成必填校验与滚动定位，提交后按接口返回切换四种结果视图。数据全部为虚构样例，页面不采集也不展示手机号与邮箱。

## 技术栈

- 微信小程序原生（WXML / WXSS / TypeScript，`useCompilerPlugins: ["typescript"]`）
- TDesign 小程序组件 `tdesign-miniprogram`（t-input / t-textarea / t-radio-group / t-checkbox-group / t-checkbox / t-button / t-tag）
- 单元测试 Vitest + TypeScript 5，类型检查 `tsc --noEmit`

## 目录结构

```
miniprogram/
  app.ts / app.json / app.wxss
  components/result-view/          结果视图组件（confirmed / waitlisted / pending_review）
  mock/events.ts                   4 场虚构活动与报名表单数据
  mock/api.ts                      mock 接口（含 404 / 422 错误分支）
  pages/event/detail/              活动详情页（报名入口、详情刷新计数）
  pages/event/signup/              报名表单页（本单主体）
  services/signup-api.ts           接口层：GET signup-form / POST signups
  services/subscribe.ts            订阅消息授权调用点
  utils/types.ts                   请求与响应类型
  utils/validate.ts                必填校验、错误 Map、首个错误项定位
  utils/submit-gate.ts             单飞闸门（同一时刻只放行一个提交）
  utils/signup-controller.ts       校验 + 闸门 + 服务层的提交编排
  utils/result-view.ts             接口结果到视图文案的映射
tests/                             5 个测试文件、28 个用例
evidence/                          验收截图、帧序列、机器可读验收日志
docs/reproduce.md                  复现验收证据的步骤
```

## 运行与测试

```
npm install
npm run typecheck   # tsc --noEmit
npm test            # vitest run
```

小程序预览：微信开发者工具导入本仓库根目录（`project.config.json` 已指向 `miniprogram/`），首次需执行「工具 - 构建 npm」，生成 `miniprogram/miniprogram_npm/`。

## 页面行为

1. **资料自动带出**：`prefill` 数组渲染为 4 个 `t-input`；`editable=false` 的字段只读并标注「自动带出」，可编辑字段（职位）参与校验。
2. **三种题型**：`text` 用 `t-textarea` 并显示「已输入字数 / max_length」实时计数；`single` 用 `t-radio-group`；`multi` 用 `t-checkbox-group`。题型标签写在标题右侧（填空 / 单选 / 多选）。
3. **必填校验**：点击「提交报名」时按「会员资料 → 自定义问题 → 同意勾选」顺序收集错误，逐项标红并写入 `errorMap`，同时把 `scrollIntoView` 设为第一个错误项的 id（`pf-*` / `q-*` / `consent`），由 `scroll-view` 的 `scroll-into-view` 完成滚动；底部同步提示「还有 N 项待完善」。
4. **审核制活动**：`need_review=true` 时顶部固定显示「提交后由工作人员审核，结果将通过订阅消息通知」。
5. **同意勾选**：`consent_text` 渲染为 `t-checkbox` 文案，未勾选时前端拦下请求，服务端 mock 也会再拒绝一次。
6. **提交与防重复**：提交中按钮 `loading` 且文案变「提交中…」；`createSubmitGate` 保证在途期间只放行一次请求。
7. **四种结果**：`confirmed` → 「报名成功」+「查看电子票」；`waitlisted` → 「已加入候补，第 N 位」；`pending_review` → 「申请已提交，等待审核」；HTTP 409 → 页内弹窗说明（已报名 / 已满 / 已截止），确认后调用上一页 `refreshDetail()` 并返回详情页。
8. **订阅消息**：结果视图渲染成功后调用 `requestSignupResultSubscribe()`，模板未配置时返回 `skipped`，不阻塞主流程。

## mock 与真实接口

`miniprogram/mock/events.ts` 提供 4 场虚构活动，分别命中四种返回：

| 活动 id | 名称 | 返回 |
| --- | --- | --- |
| evt-1001 | 产业链资源对接沙龙 | confirmed（电子票号 TK-2026-0188） |
| evt-1002 | 闭门圆桌：供应链金融合规 | pending_review（need_review=true） |
| evt-1003 | 会员开放日：场馆运营体验 | waitlisted（候补第 7 位） |
| evt-1004 | 年度会员峰会 | 409 closed（报名已截止） |

接入真实后端时只替换 `miniprogram/services/signup-api.ts` 中三个函数的函数体：`fetchSignupForm`、`fetchEventDetail`、`submitSignup`；页面与校验逻辑无需改动。

## 验收证据

全部截图取自微信开发者工具模拟器，均为运行态真机渲染；`evidence/acceptance-log.md` 与 `evidence/acceptance-log.json` 逐项记录「AC / 状态项 / 期望值 / 实测值 / 证据文件」。

| 证据文件 | 画面内容 |
| --- | --- |
| ac1-01-question-types-top.png | 表单首屏：标题、时间地点、4 个会员资料字段（只读项下有「自动带出」）、text 题型与计数 0/60 |
| ac1-02-question-types-mid.png | 中段：text 计数 0/60、single 题型（3 个选项）、multi 题型（4 个选项） |
| ac1-03-question-types-bottom.png | 底段：可选 text 计数 0/120、报名须知、同意勾选、提交按钮 |
| ac1-04a-before-submit.png | 提交前：页面停在底部，无任何标红 |
| ac1-04-validation-first-error.png | 点击提交后：4 项标红、底部「还有 4 项待完善」、视图滚动到首个错误项「用餐偏好」 |
| ac1-06-validation-scroll.mp4 / .gif / frames/frame-01..04.png | 过渡帧序列：底部无错误 → 点击提交 → 标红并滚动到首个错误项（含 toast「还有 4 项待完善」） |
| ac1-05-filled-consent.png | 必填齐全并勾选同意后的可提交状态 |
| ac3-01-need-review-banner.png | 闭门会顶部「审核制」提示条 |
| ac4-01-confirmed.png | confirmed 结果视图：报名成功 + 查看电子票 + 电子票号 |
| ac4-02-waitlisted.png | waitlisted 结果视图：已加入候补，第 7 位 + 候补编号 |
| ac4-03-pending-review.png | pending_review 结果视图：申请已提交，等待审核 + 申请编号 |
| ac4-04-conflict-409.png | 409 弹窗：已截止 + 返回详情页刷新 |
| ac4-05-detail-refreshed.png | 返回详情页后「详情最近刷新 23:58:53（第 2 次）」，证明确实刷新 |

### 关于「录屏」

`ac1-06-validation-scroll.mp4` 由同一次交互中连续采集的 4 帧屏幕截图合成（相邻帧间隔约 1.5 秒），不是实时录屏。原因：本机桌面抓取对本项目窗口只产出静态首帧，无法得到连续画面。文件内每一帧都是模拟器在该时刻的真实渲染，未做拼接篡改；`ac1-04a` / `ac1-04` / `frames/` 三份原始 PNG 一并保留，可逐帧核对。

## 已知限制

- 接口为 mock 实现，延迟固定 220ms / 520ms，真实环境需替换服务层。
- 订阅消息模板 id 未配置，`requestSignupResultSubscribe()` 目前返回 `skipped`，接入模板后自动生效。
- 结果视图的「查看电子票」只做提示，票券列表属于其它单。
