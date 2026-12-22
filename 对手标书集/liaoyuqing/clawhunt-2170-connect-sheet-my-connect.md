# 会员空间平台 · 对接意向弹层与「我的对接」页

微信原生小程序（TypeScript + TDesign 小程序组件 1.18.0）实现两个交付件：

- `components/connect-sheet`：对接意向半屏弹层（资源标题、对方企业简称、对接诉求 10-300 字、实时字数、3 条参考话术、期望方式单选、平台联系说明、成功态、409/422 错误提示）。
- `pkg-resource/my-connect/index`：我的对接分包页（五个状态 Tab、列表项、撤回二次确认、上拉加载、下拉刷新、空态引导）。

接口按后端契约先行 mock，路径集中在 `miniprogram/services/connect.ts`，替换传输层实现即可对接真实后端。

## 运行与验证

```bash
npm install
node scripts/build-npm.mjs   # 把 TDesign 同步到 miniprogram/miniprogram_npm（等价于开发者工具的「构建 npm」）
npx tsc --noEmit             # 类型检查
npx vitest run               # 单元测试
node scripts/mutation-check.mjs  # 反向对照：故意改坏实现，确认单测变红后逐字节还原
node scripts/selftest.mjs        # 一次跑完上面五步，把真实退出码写进 docs/checks/selftest.log
```

干净副本（复制仓库、排除 `node_modules` 与构建产物后从零 `npm install`）复跑同一套命令同样全部 exit 0，日志见 `docs/checks/clean-run.log`（`npm install` 实测 `added 41 packages in 4s`，其余四步与下表一致）。

本机实测（Node v26.13.1 / npm 11.20.0，仓库根目录）：`npm install` 退出码 0、`build-npm` 退出码 0（files 1191, bytes 1533408）、`tsc --noEmit` 退出码 0（无输出即无错误）、`vitest run` 退出码 0（Test Files 4 passed，Tests 49 passed）、`mutation-check` 退出码 0（4 个变异点全部变红并逐字节还原）。原始输出见 `docs/checks/selftest.log`（由 `scripts/selftest.mjs` 实跑生成，末行 `RESULT | PASS`）与 `docs/checks/mutation-check.log`。

### 逐条测试与预期输出

| 命令 | 预期末行 | 本机实测 |
| --- | --- | --- |
| `node scripts/build-npm.mjs` | `[build-npm] files 1191, bytes 1533408` | 一致，exit 0 |
| `npx tsc --noEmit` | 无输出 | 无输出，exit 0 |
| `npx vitest run` | `Tests  53 passed (53)` | 一致，exit 0 |
| `node scripts/mutation-check.mjs` | `RESULT | PASS | mutations=4 | all_turned_red=true | restored_all=true | final_exit_code=0` | 一致，exit 0 |
| `node scripts/selftest.mjs` | `RESULT | PASS | steps=5 | failed=0` | 一致，exit 0 |

四个测试套件与覆盖点：`tests/connect-view.spec.ts`（16 条，字数校验、状态标签、Tab 过滤、409/422/404 文案映射）、`tests/connect-sheet.spec.ts`（14 条，弹层填写、参考话术、提交成功、409 重复提交、409 仍通知页面、422 联系方式拦截、连点只发一次、提交中态）、`tests/my-connect.spec.ts`（18 条，五个 Tab、列表字段、分页、下拉刷新、总空态与筛选空态、撤回二次确认、撤回成功、撤回接口失败与网络异常）、`tests/resource-detail.spec.ts`（5 条，按钮文案与已提交状态）。

用微信开发者工具打开本目录即可（`project.config.json` 已设置 `miniprogramRoot` 为 `miniprogram/`、`packNpmManually` 为 true），若菜单里的「构建 npm」不可用，直接跑 `node scripts/build-npm.mjs`。

## 接口契约（mock 先行）

| 用途 | 方法与路径 | 说明 |
| --- | --- | --- |
| 提交对接意向 | `POST /api/mini/resources/{id}/connect-requests` | 请求体 `{ intent, expectedWay }`；409 `DUPLICATE_REQUEST` 提示「你已提交过意向」，422 `CONTACT_NOT_ALLOWED` 提示勿填写联系方式 |
| 我的对接列表 | `GET /api/mini/me/connect-requests?status={tab}&page={n}` | 返回 `{ items, page, pageSize, hasMore, total }` |
| 撤回对接意向 | `POST /api/mini/me/connect-requests/{id}/withdraw` | 仅「已提交」「员工跟进中」可撤回，成功后状态为「已撤回」 |

替换方式：实现 `ConnectTransport`（`fetchResource` / `submitConnectRequest` / `fetchConnectRequests` / `withdrawConnectRequest`）后，把 `miniprogram/services/connect.ts` 里的 `connectTransport` 换掉即可，页面与控制器无需改动。

对接点（依赖上游工单）：资源详情本身由资源详情页提供，本单只消费 `resourceId`、资源标题与对方企业简称三个字段。

## 目录结构

```text
miniprogram/
  components/connect-sheet/   对接意向半屏弹层（wxml/wxss/ts/json）
  pkg-resource/my-connect/    我的对接分包页
  pages/resource-detail/      资源详情页（对接入口 + 弹层宿主）
  pages/resource-hall/        资源大厅（空态引导落点）
  controller/                 三个控制器：弹层、我的对接、资源详情
  services/connect.ts         接口路径与 mock 传输层
  utils/connect-view.ts       字数校验、状态标签、Tab 过滤、错误映射
  mock/connect-data.ts        虚构演示数据
tests/                        4 个 vitest 套件，共 53 个用例
scripts/                      build-npm / mutation-check / selftest
docs/checks/                  自检日志、AC 状态对照日志、反向对照日志
docs/screenshots/             10 张模拟器截图（AC1/AC2/AC3 证据）
```

## 演示入口参数

页面通过公开入口参数切换演示场景，走的都是同一套校验与渲染路径，不绕过任何判定：

- `pages/resource-detail/index?id=res-demo-0101`：指定资源；`res-demo-0102` 为「已经提交过意向」的资源，用于演示 409。
- `pages/resource-detail/index?id=res-demo-0101&sheet=1`：进入即展开弹层。
- `pages/resource-detail/index?id=res-demo-0101&sheet=1&intent=demo`：展开弹层并预填第一条参考话术。
- `pkg-resource/my-connect/index?scenario=empty`：我的对接空态（无数据）。

除上述演示参数外，全部数据均为虚构，不含任何真实企业名称、人员姓名或联系方式；示例数据里的企业简称统一为「示例XX」。

## 截图证据

| 文件 | 内容 |
| --- | --- |
| `docs/screenshots/ac1-sheet-filling.jpg` | 弹层填写态：资源标题、对方企业简称、0 / 300 计数、3 条参考话术、期望方式单选、平台说明文案 |
| `docs/screenshots/ac1-sheet-filled.jpg` | 点击参考话术后填入，字数 31 / 300 |
| `docs/screenshots/ac1-sheet-success.jpg` | 提交成功态：提交成功 + 「平台工作人员将在 2 个工作日内联系你，协助双方对接」+ 查看我的对接 |
| `docs/screenshots/ac1-sheet-duplicate-409.jpg` | 重复提交：表单顶部红底提示「你已提交过意向」 |
| `docs/screenshots/ac2-detail-button-requested.jpg` | 提交成功后详情页按钮变为「已提交意向」 |
| `docs/screenshots/ac1-my-connect-tabs.jpg` | 我的对接：全部、进行中、已促成、未促成、已撤回五个 Tab 与列表项 |
| `docs/screenshots/ac1-my-connect-tab-ongoing.jpg` | 切换到进行中 Tab，列表按状态过滤 |
| `docs/screenshots/ac1-my-connect-empty.jpg` | 空态：暂无对接记录 + 去资源大厅看看 |
| `docs/screenshots/ac3-withdraw-confirm.jpg` | 撤回二次确认弹窗 |
| `docs/screenshots/ac3-withdrawn-state.jpg` | 确认后列表项状态标签变为「已撤回」，撤回入口消失 |

截图在微信开发者工具模拟器中实拍（iPhone 6/7/8 尺寸，2026-12-04）。模拟器不支持导出视频，因此没有录屏；按钮文案切换由单元测试与截图双重覆盖。

## 已知缺口

1. 接口全部为 mock，未连真实后端；`services/connect.ts` 已留出传输层替换点。
2. 未做真机验证，截图来自微信开发者工具模拟器（iPhone 6/7/8 尺寸）。
3. 「已提交意向」的按钮在本次运行内由本地状态维持；跨会话回填依赖 `GET` 资源详情返回的对接状态，接入真实后端时以服务端为准。
4. 未接入登录、企业认证与权限校验，`connectState` 的 `need_auth`、`own_resource` 分支已预留文案但无对应业务数据。
5. 撤回失败（409 `NOT_WITHDRAWABLE`、404 `REQUEST_NOT_FOUND`、网络异常）不会把列表项改成本地「已撤回」，而是保留原状态与撤回入口并提示失败原因；失败之后不做自动重拉，需要用户下拉刷新。
6. 五个 Tab 的计数未在 Tab 上展示（需求只要求状态筛选），如需 badges 需后端在列表接口额外返回分状态计数。
7. 「全部」无数据与「筛选无结果」用两套文案（`暂无对接记录` / `该状态下暂无对接记录`），都带同一个「去资源大厅看看」引导，避免把筛选空结果说成没有对接记录。
8. 409 重复提交除了在弹层提示「你已提交过意向」，也会让详情页按钮切到「已提交意向」，因为服务端确实已有这条意向；此时弹层留在填写态不切成功态，用户能看清提示。
