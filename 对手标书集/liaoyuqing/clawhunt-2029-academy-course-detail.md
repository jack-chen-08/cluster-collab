# clawhunt-2029-academy-course-detail

会员空间平台 · 微信原生小程序「学院课程详情页」。实现课程信息、课期选择、富文本介绍、折叠大纲、学习收获、讲师与企业能力卡、评价摘要，以及按 `signup_state` 切换的 12 种底部报名按钮状态。数据层当前为本地 mock，函数签名已按真实接口预留。

## 技术栈

- 微信原生小程序（WXML / WXSS / TypeScript），无跨端框架
- TDesign Miniprogram 1.18.0（仅 `t-tag`）
- TypeScript 5.9.3 + Vitest 3.2.7 + esbuild 0.25
- 证据链：微信开发者工具 CLI（12 态与讲师变体截图）+ Chromium 320×568 本地渲染（SE 底栏遮挡）+ Node 断言台账

## 目录

```
miniprogram/
  app.ts / app.json / app.wxss
  pages/academy/course/detail/     课程详情页（主页面）
  pages/academy/course/checkout/   报名确认页
  pages/academy/training/apply/    训练营申请页
  pages/auth/login/                授权登录页
  pages/member/join/               会员开通页
  pages/academy/enrollment/detail/ 已报名详情页
  domain/                          纯函数：状态表、视图模型、格式化、导航、分享
  services/                        mock 数据与 fetchCourseDetail 接口边界
  assets/                          本地示意图片（虚构素材）
tests/                             Vitest 单测（7 个文件，42 条）
scripts/                           证据与构建脚本
docs/checks/                       截图、台账、日志
```

## 12 种 signup_state

状态表集中在 `miniprogram/domain/signup.ts`，页面、测试、证据脚本共用同一份定义，不在 WXML 里散落条件。

| # | signup_state | 按钮文案 | 可点 | 提示 | 目标页 |
| --- | --- | --- | --- | --- | --- |
| 1 | can_signup | 立即报名 | 是 | 本期还有名额，开课前 24 小时可取消 | /pages/academy/course/checkout/index |
| 2 | need_auth | 登录后报名 | 是 | 微信授权后即可继续报名 | /pages/auth/login/index?redirect=... |
| 3 | need_member | 会员专享 | 是 | 本期课程面向会员开放 | /pages/member/join/index |
| 4 | no_entitlement | 本期权益已用完 | 否 | 本期权益次数已用完，可联系学院助教 | - |
| 5 | application | 申请加入训练营 | 是 | 该课程需先提交训练营申请 | /pages/academy/training/apply/index |
| 6 | waitlist_available | 加入候补 | 是 | 名额已满，可加入候补队列 | /pages/academy/course/checkout/index?mode=waitlist |
| 7 | sold_out | 名额已满 | 否 | 所有课期名额已满，请关注下期 | - |
| 8 | waitlist_full | 候补已满 | 否 | 候补队列已满，请关注下期 | - |
| 9 | not_started | 报名未开始 | 否 | 报名将于开课前 14 天开放 | - |
| 10 | ended | 报名已结束 | 否 | 本期报名已结束 | - |
| 11 | pending_review | 报名审核中 | 否 | 资料审核中，结果将通过服务通知发送 | - |
| 12 | enrolled | 已报名 | 是 | 已锁定席位，可在「我的课程」查看 | /pages/academy/enrollment/detail/index |

可点态共 6 个（1、2、3、5、6、12），不可点态 6 个；`enrolled` 点击进入报名详情，不重复触发报名。

## 页面组成

1. 封面标题：封面图、类别胶囊、标题、权益标签（`t-tag`）。
2. 课期单选卡片：时间（日期/星期/起止）、场地、剩余名额、候补人数、满员徽标；点击切换选中项。
3. 富文本介绍：mock 的 `p` / `img` 节点，`img` 注入 `width:100%;height:auto`，图片自适应。
4. 折叠大纲：默认展开第一个模块，每个模块显示节数与总时长，每节显示分钟数。
5. 学习收获：四条要点。
6. 讲师卡：头像、展示名、头衔、简介三行截断 + 展开/收起；有企业能力卡时显示企业简称、行业、能力标签，无企业卡时整块不渲染（`wx:if="{{instructor.hasCompany}}"`）。
7. 评价摘要：均分、评价数、星级、最近 3 条；匿名评价显示「匿名学员」，学院回复显示在评价正文下方。
8. 底部操作栏：`position: fixed`，上方一行提示、下方主按钮；文案、可点、提示均来自状态表。
9. 分享：`onShareAppMessage` 返回课程标题（含类别）与封面图。

## 联调入口

页面只认以下查询参数，全部走同一套 `buildCourseViewModel` / `resolveSignupAction` 路径，不绕过校验：

- `state`：12 种 `signup_state` 之一，非法值回落到 `can_signup` 并在开发日志里提示。
- `instructor=no-company`：切换为无企业能力卡的讲师变体。
- `session=SESSION-XXXX`：预选课期。
- `outline=OUT-X`：预展开指定大纲模块。
- `bio=1`：讲师简介默认展开。
- `auto=action`：页面加载后调用 `onActionTap`（与按钮 `bindtap` 同一处理函数），用于无法注入点击事件时验证跳转。

## 本地验证

```bash
npm install
# 首次在开发者工具中打开前，需构建一次 npm（页面依赖 tdesign-miniprogram/tag）：
# 开发者工具「工具 → 构建 npm」，或 wechatide -c <隔离位> build_npm --project <仓库路径>
npm run typecheck   # tsc --noEmit
npm run test        # 7 个文件 42 条单测
npm run checks      # 12 态文案/可点/提示 -> docs/checks/ac-states.log
npm run harness     # iPhone SE 320x568 渲染、几何量测与截图
npm run record      # 真实 typecheck/test 输出与退出码 -> docs/checks/*.log
npm run capture     # 微信开发者工具截图 12 态 + AC2 + AC3
npm run evidence    # 汇总核验 docs/checks/evidence.log
```

`npm run capture` 需要微信开发者工具已登录，并通过 `WECHATIDE_CLIENT` 指定隔离位（默认 `dsh-5`）。

## 证据

- `docs/checks/states/01..12-*.png`：12 种状态的页面截图，文件名前缀与状态表顺序一致。
- `docs/checks/ac2-need-auth-login.png` + `ac2-navigation.log`：`need_auth` 调用按钮处理函数后落到授权登录页，日志记录真实 `navigate_url` 与 `navigated=true`。
- `docs/checks/ac3-instructor-with-company.png` / `ac3-instructor-no-company.png`：有/无企业能力卡的讲师卡对比。
- `docs/checks/ac4-iphone-se-320x568.png` + `ac4-se-layout.log`：320×568 视口下正文末行与固定底栏的几何量测。
- `docs/checks/ac-states.log`、`action-map.log`、`evidence.log`：断言与核验台账。

## 接入真实接口

只需替换 `miniprogram/services/course.ts` 中 `fetchCourseDetail` 的函数体，保持返回 `Promise<CourseDetail>`；页面与视图模型不改。建议接口：

```
GET /api/v1/mini/academy/courses/{courseId}?session_id={sessionId}
```

返回字段与 `miniprogram/domain/types.ts` 的 `CourseDetail` 对齐；`signup_state` 由服务端按当前用户计算，前端只负责映射文案与目标页。

## 已知缺口

- 数据为 mock，未接真实登录态与报名接口；`need_auth` 的授权登录页仅为占位页，不做真实 `wx.login`。
- 未做骨架屏与图片懒加载；首屏 mock 数据同步返回，真实接口接入后需补 loading 态。
- 分享封面使用包内图片；正式发布需替换为可公网访问的分享图（或小程序码）。
- 未覆盖无障碍读屏与超长文案的压力测试；文案长度以现有中文 mock 为边界。
- 微信开发者工具截图是设备模拟器（441×951），AC4 的 320×568 由独立 Chromium harness 渲染真实 WXML/WXSS 后截图，两者渲染引擎不同，但几何断言只依赖 CSS 布局。
