# 课程评价页（微信小程序 · pages/academy/review）

会员空间平台学院模块的课程评价页。入口为「我的学习」的去评价按钮与评价邀请订阅消息，
路由 `pages/academy/review`。支持总体评分必选、三项分项评分选填、预设短语最多 5 个、
文字评价 300 字上限、匿名开关，并按「可修改 / 只读 / 已截止」三种状态切换界面。

- 技术栈：微信原生小程序 + TypeScript（strict）+ TDesign 小程序组件 `tdesign-miniprogram@1.18.0`
- 单测：vitest（判定逻辑全部抽成不依赖 `wx` 的纯函数，Node 环境直接跑）
- 数据：内置 mock 服务，契约与真实 HTTP 实现一致，切换只改一个常量（见「接口对接点」）

## 需求覆盖

| 需求 | 实现位置 |
| --- | --- |
| 课程名与期次 | `pages/academy/review/index.wxml` 顶部卡片，数据来自 `GET /reviews/{id}` |
| 总体评分 5 星必选 | `domain/review.ts` 的 `isSubmitEnabled`、页面 `t-rate` + 按钮 `disabled` |
| 内容 / 讲师 / 组织三项分项评分（可选） | 页面三个 `t-rate`，对应 `controller.setSubRating` |
| 预设短语多选最多 5 个，选项从接口取 | `GET /review-phrases`；上限在 `togglePresetTag` |
| 文字评价 ≤300 字带计数 | `applyTextLimit` + `countTextChars`，页面右下角计数 |
| 匿名开关与说明文案 | 页面 `t-switch`，「匿名后讲师与其他学员看不到你的姓名」 |
| 提交成功页 | `pages/academy/review/index.wxml` 的 `rv__success` 分支 |
| 提交时按钮 loading | `submitting` → `t-button loading`，期间不再触发提交 |
| 接口错误按错误码显示文案 | `domain/errors.ts` 的 `resolveErrorMessage` |
| 24 小时内可修改一次 / 超过只读 / 窗口关闭显示已截止 | `resolveReviewState` |

## 目录结构

```
miniprogram/
  app.ts / app.json / app.wxss          小程序入口与全局样式
  config/index.ts                       接口开关与 mock 时延
  domain/
    types.ts        页面与接口共用的类型
    review.ts       评分必选、文字上限、短语上限、三态判定（纯函数）
    errors.ts       错误码 → 文案
    controller.ts   页面状态收敛（加载/提交/三态/计数），不碰 wx
    dev-params.ts   联调入口参数解析（见下）
  services/
    types.ts        接口契约与 ApiError
    api.ts          页面唯一取接口入口（mock / 真实网关切换点）
    mock/api.ts     内置 mock：上下文、预设短语、提交与错误码
  pages/academy/review/                 课程评价页（index.ts/wxml/json/wxss）
tests/                                  4 个 spec、70 个用例
docs/checks/                            台账、截图、日志（见「验收证据」）
scripts/                                台账生成、证据校验、反向对照、截图采集
```

## 本地验证

```bash
npm install
npm run typecheck   # tsc --noEmit -p tsconfig.json
npm test            # vitest run --reporter=verbose
npm run evidence    # 校验台账格式、期望/实测一致、证据文件存在、禁词
npm run reverse-control  # 反向对照：拆掉两处校验后对应用例必须变红
npm run verify      # typecheck + test + evidence 串起来
```

预期输出（本机实测，逐字见 `docs/checks/logs/`）：

| 命令 | 预期结果 |
| --- | --- |
| `npm run typecheck` | 无输出，退出码 0 |
| `npm test` | `Test Files  4 passed (4)`、`Tests  70 passed (70)`，退出码 0 |
| `npm run evidence` | `台账行数=52`、`evidence check passed`，退出码 0 |
| `npm run reverse-control` | 两处改动均 `RED_AS_EXPECTED`、`RESTORE ok`、`BASELINE_AFTER_RESTORE exit=0` |

## 在微信开发者工具里运行

1. 导入本目录（`miniprogramRoot` 为 `miniprogram/`）。`project.config.json` 里的 AppID 为接口测试号，
   可换成自己的；`setting.useCompilerPlugins` 已开启 TypeScript 编译。
2. 首次导入后执行一次「构建 npm」，生成 `miniprogram/miniprogram_npm`（CLI：`build_npm`）。
3. 编译进入评价页；`project.config.json` 的 `condition` 里预置了 6 个编译模式：
   `review-default`、`review-editable`、`review-readonly`、`review-closed`、`review-filled`、`review-maxtext`。

## 联调入口（截图取证用）

模拟器内键盘输入不稳定，因此页面提供一组**公开的、只影响进入页面时初始状态**的查询参数。
它们只调用页面与 controller 自己的方法（`setOverallRating` / `setText` / `submit`），
走的仍是同一套校验、计数与渲染路径，不绕过任何判定逻辑。参数合并进一个 `dev` 字段，逗号分隔：

| 取值 | 作用 |
| --- | --- |
| `state:editable` / `state:readonly` / `state:closed` | 指定初始三态（内部改写时间轴后重跑同一个状态函数） |
| `rating:4` | 预选总体评分 |
| `rate:content:5`、`rate:teacher:4`、`rate:organization:3` | 预选三项分项评分 |
| `tags:2` | 按顺序预勾 2 个预设短语 |
| `text:full` | 填入恰好 300 个字的演示文本 |
| `text:maxtext` | 填入 301 个字，用于观察第 301 字被拦截 |
| `anonymous` | 打开匿名开关 |
| `seed:submitted` | 预置一条已提交评价，用于造只读/已截止的回填内容 |
| `submit` | 进入页面后调用页面自身的 `onSubmit` |
| `error:ACAD_REVIEW_WINDOW_CLOSED` | 让 mock 提交返回该错误码 |
| `delay:900` | 提交前等待毫秒数，便于观察 loading |

示例：

```
pages/academy/review/index?dev=state:readonly,seed:submitted
pages/academy/review/index?dev=rating:4,text:maxtext
pages/academy/review/index?dev=rating:5,tags:2,anonymous,submit,delay:900
```

## 接口对接点（依赖 S3-MINI，当前用 mock）

| 接口 | 用途 | mock 行为 |
| --- | --- | --- |
| `GET /reviews/{reviewId}` | 课程、期次、评价窗口关闭时间、已提交内容 | 返回演示课程与 7 天评价窗口；已提交时回填 |
| `GET /review-phrases` | 预设短语选项 | 返回 9 条，分内容/讲师/组织三组 |
| `POST /reviews/{reviewId}` | 提交或修改评价（`isModify` 区分） | 记录 payload，返回提交时间；可注入错误码 |

契约定义在 `miniprogram/services/types.ts`（`ReviewApi`），mock 在 `services/mock/api.ts`。
接真实后端时替换 `services/api.ts` 里的 `getApi()` 返回值并填写 `config/index.ts` 的 `API_BASE_URL`，
页面与领域层无需改动。错误码按 `domain/errors.ts` 的表映射为文案，新增码只需加一行。

## 验收证据

证据分三层，全部可离线复算：

1. **台账** `docs/checks/review-states.log` —— 每行 `AC编号|状态项|期望值|实测值|证据文件`，
   由 `node scripts/gen-checks.mjs` 现算（实测值取自页面同一份判定函数），`npm run evidence` 逐条校验。
2. **截图** `docs/checks/screenshots/` —— 微信开发者工具模拟器实际截图（440×951 JPEG），共 8 张。
3. **日志** `docs/checks/logs/` —— 真实调用结果（提交请求数、计数器取值、错误码映射、短语上限、匿名 payload）。

| 验收标准 | 证据文件 | 画面/断言要点 |
| --- | --- | --- |
| AC1 未选总体评分时提交按钮不可点 | `screenshots/ac1-submit-disabled-unrated.jpg` | 底部按钮浅绿置灰，其下灰字「请先选择总体评分后再提交」 |
| AC1 选 4 星后按钮可点（对照） | `screenshots/ac1-submit-enabled-rated.jpg` | 同一位置按钮变为实心深绿 |
| AC1 不发请求 | `logs/ac1-unrated-submit.log` | `submitEnabled=false`、`POST /reviews/{id} requests=0` |
| AC2 300 字可输入 | `screenshots/ac2-text-300.jpg` | 文本框下方计数 `300/300`，无红色提示 |
| AC2 第 301 字被拦截 | `screenshots/ac2-text-301-blocked.jpg` | 计数停在 `300/300`，其下红字「最多 300 字，已拦截 1 个字」 |
| AC2 计数与拦截数值 | `logs/ac2-text-limit.log` | `input301.count=300 rejected=true rejectedChars=1` |
| AC3 可修改 | `screenshots/ac3-state-editable.jpg` | 评分与短语已填，界面为可编辑表单 |
| AC3 只读 | `screenshots/ac3-state-readonly.jpg` | 顶部灰条「已超过 24 小时修改时限，当前评价为只读」，评分/短语/文字只读展示，无表单 |
| AC3 已截止 | `screenshots/ac3-state-closed.jpg` | 居中卡片「评价已截止」+ 说明 + 课程名，无表单 |
| 提交成功页 | `screenshots/req-submit-success.jpg` | 勾选图标 +「评价提交成功」+ 匿名提示 + 总体评分 5 星 |

截图复跑（Windows，需本机微信开发者工具已登录）：

```bash
node scripts/capture.mjs                    # 全部 8 张
node scripts/capture.mjs ac3-state-closed   # 只重跑某一张
```

脚本按 `simulator_open_page → （需要时）pageScrollTo → simulator_screenshot` 的顺序执行，
每次打开页面后等待 3.5 秒再截图，避免拍到白屏。隔离位与 CLI 路径可用环境变量
`WECHATIDE_CLIENT` / `WECHATIDE_CLI` 覆盖。

## 已知限制（如实说明）

- **没有录屏**：微信开发者工具模拟器不支持导出视频，`simulator_screenshot` 只产出静态图。
  因此 AC1/AC2/AC3 用「模拟器截图 + 同值文本日志」双证据，不用录像替代。
- 截图由本机微信开发者工具模拟器产出（WeChatLib 3.18.2）；模拟器内键盘输入不稳定，
  上述 `dev` 入口只用于造初始状态，真实输入仍走 `onTextChange` → `setText` 同一条链路。
- 提交与查询全部走内置 mock，没有真实后端与鉴权；错误分支由 mock 注入错误码后实测，
  真实网关的错误透传需在接入时按 `ApiError.code` 对齐。
- 24 小时修改窗按设备本地时间计算（`Date.now()`），跨时区场景需服务端下发服务器时间后再判。
- 评价窗口关闭时间由接口下发（`windowClosesAt`），mock 固定为进入页面时刻 + 7 天。
- 演示数据（课程「产业加速营 · 供应链金融专题」、短语文案等）均为虚构内容，不含真实个人信息或客户名称。

## 许可

本仓库为交付演示工程，可自由查看与复跑；示例数据均为虚构。
