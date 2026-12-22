# 会员空间平台 · 小程序课程报名确认页与报名结果页

订单 S6-ACAD-040（学院 v1）。交付 `pages/academy/enroll/confirm` 报名确认页与 `pages/academy/enroll/result` 报名结果页，接口层用 mock 提供数据，可独立运行与验收。

微信小程序原生 + TypeScript + TDesign 小程序组件（`tdesign-miniprogram` 1.18.0，精确版本）。页面状态归约逻辑抽成不依赖 `wx` 的纯函数，因此可以脱离模拟器做单元测试；界面交互由 TDesign 的 `t-button` / `t-checkbox` / `t-checkbox-group` / `t-cell` / `t-cell-group` / `t-popup` 承担。

## 目录

```
app.json / app.ts              小程序入口与页面注册
pages/academy/enroll/confirm/  报名确认页（.ts / .wxml / .wxss / .json）
pages/academy/enroll/result/   报名结果页（.ts / .wxml / .wxss / .json）
logic/                         与 wx 无关的纯逻辑：格式化、幂等键、提交闸门、状态归约
mock/                          课期与报名人数据、报名接口 mock（对接点见下）
miniprogram_npm/               TDesign 的 npm 构建产物（导入开发者工具后点一次「构建 npm」生成，不入库）
tests/                         node:test 单元测试与页面交互测试
tools/                         TS 解析钩子、小程序运行时替身、模拟器取证脚本
docs/screens/                  16 张微信开发者工具模拟器截图 + INDEX.md 逐张说明
docs/checks/                   全部检查的原始日志与机器可读断言
```

## 依赖与运行环境

| 用途 | 需要装什么 | 本次实测版本 |
| --- | --- | --- |
| 跑类型检查与单元测试 | Node.js 22.6+（用到 `node:module` 的 `registerHooks` 与原生 TypeScript 类型擦除） | Node.js v26.13.1 |
| 构建组件库 / 看页面 / 重拍截图与断言 | 微信开发者工具（Windows 版）+ 自带基础库；`npm install` 会装 `tdesign-miniprogram` 与 `miniprogram-automator` | 开发者工具 2.02.2608080，基础库 3.18.2，tdesign-miniprogram 1.18.0，miniprogram-automator 0.13.0 |

小程序运行时只依赖 `tdesign-miniprogram` 一个组件库，其余没有网络 SDK、数据库或缓存。`typescript` 与 `miniprogram-automator` 只在开发和取证时用。

组件库以 npm 依赖形式声明（`tdesign-miniprogram` 固定 `1.18.0`），克隆后先 `npm install`，再在开发者工具里点一次「工具 → 构建 npm」生成 `miniprogram_npm/tdesign-miniprogram`（该产物按机器生成，故不入库）；命令行为 `wechatide -c project-action build_npm --project <小程序目录>`。

```
npm install          # tdesign-miniprogram + typescript + miniprogram-automator
npm test             # 45 个用例
npm run typecheck    # strict 模式类型检查，无输出即通过
npm run check:all    # 类型检查 + 单元测试，原始日志写 docs/checks/

# 模拟器取证（需要开发者工具已起 auto 端点，产物写 docs/screens/ 与 docs/checks/）
npm run evidence -- --ws ws://<IDE 自动端口>
```

## 两条页面各自做什么

### 报名确认页 `pages/academy/enroll/confirm/confirm`

- 课期信息五行用 `t-cell-group` / `t-cell` 呈现：课程名、期次、时间、场地、报名人。会员显示「姓名 · 企业简称」，非会员只显示「手机号尾号 6937」这样的后四位形式，不会回退展示姓名。
- `fee_mode=entitlement` 时出现「本次报名将使用 1 门会籍权益，剩余 X 门」；`fee_mode=free` 时整行 `wx:if` 不渲染。
- 免费取消说明的小时数取自接口字段 `cancel_free_hours`，不是写死的常量。
- 需审核的课期展示「提交后需运营审核」。
- 《学员须知》以 `t-popup` 底部弹层展示；`t-checkbox` 勾选同意后，`t-button` 才从置灰变为可用。
- 提交带 `Idempotency-Key`（页面进入时生成一次 UUID v4，整个流程复用），按钮进入 loading 并置灰，重复点击不会二次提交。
- 提交异常时展示具体原因，按钮恢复可点并变为「重新提交」，重试仍复用同一个幂等键，不会在服务端产生第二条记录。

确认页被截图覆盖的状态：权益课未勾选、免费课未勾选、免费课已勾选、须知弹层展开、权益课已勾选、非会员视角、提交在途、提交成功跳转、提交失败、连点 3 次后，共 10 张。

页面 query 参数（用于演示不同入口，不改变任何判定逻辑）：

| 参数 | 取值 | 说明 |
| --- | --- | --- |
| `courseId` | `crs-2f7a41` / `crs-8c13d9` | 前者是权益课，后者是免费课 |
| `viewer` | `member` / `visitor` | 决定报名人展示姓名+企业简称还是手机号后 4 位 |
| `scenario` | `registered` / `waitlisted` / `pending_review` / `failed_quota_full` / `failed_closed` / `network_error` | 演示 mock 返回哪种结果，缺省 `registered` |
| `latency` | 毫秒数 | 演示用：把 mock 的响应延时拉长，便于观察提交在途的按钮状态 |

### 报名结果页 `pages/academy/enroll/result/result`

| `state` | 画面 |
| --- | --- |
| `registered` | 报名成功 + 订阅课前提醒按钮 |
| `waitlisted` | 候补成功 + 「候补位次 第 N 位」（`pos` 参数） |
| `pending_review` | 已提交待审核 |
| `failed` | 报名未完成 + `signup` 参数对应的失败原因 + 返回课程详情按钮 |

`signup` 支持 `signup_closed` / `quota_full` / `not_eligible` / `duplicate_signup` / `network_error`，未识别的值兜底为网络异常文案；未识别的 `state` 兜底为报名成功，避免空白页。失败原因用 `t-cell` 的 `description` 展示，按钮用 `t-button`。

## 用到的 TDesign 组件

| 组件 | 声明位置 | 承担什么 |
| --- | --- | --- |
| `t-cell` / `t-cell-group` | 两个页面的 `.json` | 确认页五行课期信息、结果页失败原因 |
| `t-checkbox` / `t-checkbox-group` | `confirm.json` | 《学员须知》勾选，`value` 由页面 `termsValue` 单向驱动 |
| `t-button` | 两个页面的 `.json` | 提交 / 重新提交、弹层「我已阅读」、订阅课前提醒、返回课程详情 |
| `t-popup` | `confirm.json` | 《学员须知》底部弹层，含遮罩点击关闭 |

套餐版本固定在 `package.json` 的 `dependencies`（`"tdesign-miniprogram": "1.18.0"`，不带 `^` / `~`）。

## 对接点（切真实后端时要改哪里）

所有 mock 集中在 `mock/`，页面不直接接触 HTTP：

| 文件 | 现实现 | 真实接口 |
| --- | --- | --- |
| `mock/sessionClient.ts` | 返回固定课期与报名人 | `GET /academy/sessions/{courseId}`、`GET /members/me/profile` |
| `mock/enrollClient.ts` | 内存记录请求、按场景返回结果 | `POST /academy/enrollments`，请求头带 `Idempotency-Key` |

`EnrollRequestPayload` 与 `EnrollResponse` 的字段就是后端契约；替换时保持这两个类型不变，页面与测试都不用改。

## 《学员须知》文案

客户正式文案尚未下发。`mock/fixtures.ts` 里的 `SAMPLE_TERMS_TEXT` 是为了让弹层可被真实渲染与断言而自拟的演示文案，共 5 条（报名与名额、出勤与取消、会籍权益、现场要求、信息使用）。页面通过接口字段 `terms_text` 渲染，正式文案下发后整段替换该常量即可，页面、样式与测试都不需要改动。

## 测试结果

最近一次完整执行见 `docs/checks/`：

| 日志 | 内容 | 实测 |
| --- | --- | --- |
| `docs/checks/typecheck.log` | `tsc --noEmit`（strict） | exit=0 |
| `docs/checks/unit-tests.log` | `node --test tests/` | total=45 pass=45 fail=0 exit=0 |
| `docs/checks/summary.log` | 上述两步汇总 | steps=2 failed=0 |
| `docs/checks/sim-evidence.log` | 开发者工具模拟器：16 个状态、逐状态断言、16 张截图 | phases=16 ok=16 shots=16 assertions=54 passed=54 failed=0 exit=0 |
| `docs/checks/sim-evidence.json` | 模拟器取证的机器可读记录（含 AC3 连点的三次读数） | 见 `rapidClick` 字段 |
| `docs/checks/ac-states.log` | 按 AC1 / AC2 / AC3 / AC4 分组的断言明细 | assertions=54 passed=54 failed=0 |

单元测试分布：确认页交互 12 条、连点闸门 8 条、结果页 7 条、格式化 5 条、提交闸门 5 条、幂等键 4 条、确认页视图模型 4 条。

## 独立复跑验证

把公开仓库的源码压缩包下载到一个空目录后重新执行，确认仓库里的东西是自洽可跑的（不依赖本地残留）：

| 命令 | 实测结果 |
| --- | --- |
| `npm install` | exit=0 |
| `npm run typecheck` | exit=0 |
| `npm test` | `SUMMARY total=45 pass=45 fail=0` |

模拟器取证与截图依赖开发者工具的自动化通道，不在上表的自洽复跑范围内：复跑它需要先在本机导入工程、构建 npm 并起 auto 端点，步骤见 `docs/README-RUN.md`。

## 截图与断言怎么来的

主证据是微信开发者工具模拟器里的 16 张截图，在 `docs/screens/`：

- 工程以 `project_import` 导入开发者工具，`open_project_window` 打开窗口，模拟器编译运行真实的小程序代码（`.ts` 经开发者工具的 TypeScript 编译器插件编译，`.wxml` / `.wxss` 与 `miniprogram_npm` 里的 TDesign 组件直接由模拟器渲染）。
- `tools/sim-evidence.mjs` 通过 `miniprogram-automator` 连接开发者工具的自动化通道，对每个状态单独开会话：`reLaunch` 打开带参数的页面 → 用真实 `tap` 复现点击 → 读页面实例上的 `data` 做断言 → `screenshot` 落图。
- 16 张 PNG 均为 488×1052，是模拟器的真实输出，没有做过裁切或重绘。逐张对应的状态、断言与生成命令见 `docs/screens/INDEX.md`。

AC3「连续快速点击只发一次请求」除了单元测试，还在模拟器里做了页面级复现：同一批次连点 3 次提交按钮（三次 `tap` 合计 17ms），随后三个时间点读数都是 `callCount=1`，三次读到的 `Idempotency-Key` 也一致，原始数字在 `docs/checks/sim-evidence.json` 的 `rapidClick` 字段与 `docs/checks/sim-evidence.log`。

## 数据与保密

仓库内所有课程、场馆、姓名、企业简称、手机号尾号均为虚构测试数据，不指向任何真实个人或企业；不出现客户名称；不含任何账号信息或外部接口地址。`project.config.json` 里的 AppID 是团队自有的接口测试号，仅用于在开发者工具里跑通这两页，客户自有 AppID 导入时替换即可。

## 已知边界

- 结果是 mock 返回，真实的后端幂等去重、候补位次计算、审核流转都没有联调。
- 「订阅课前提醒」当前只切换本地按钮状态并给出提示，真实订阅需要后端消息模板 ID 与用户授权，属后续工单。
- 页面未做骨架屏与首屏缓存；课期详情加载期间只显示一行加载提示。
- 截图与断言都跑在开发者工具的模拟器里（基础库 3.18.2），没有覆盖真机与低版本基础库。
- 确认页比模拟器可视区高时，提交按钮需要滚动到底部才完整可见；`shot-08` 就是滚到底部后截的，页面上没有做固定底栏。
- 模拟器的自动化通道对并发会话不稳定：同一会话里连拍两张偶尔会拿到旧帧，所以 `tools/sim-evidence.mjs` 强制一个状态一个会话、一次只拍一张；单独补拍某张用 `--only <状态名>`。
- TDesign 组件的内部节点跨组件边界，`miniprogram-automator` 取不到自定义组件宿主元素的尺寸；因此确认页在按钮/弹层按钮外面各包了一层原生 `view` 作为点击锚点，真实用户点的仍是 TDesign 按钮本身。
