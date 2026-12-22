# 会员 360 · 权益与合同（可点击原型）

会员 360 页「权益与合同」标签页的交互原型。React 18 + TypeScript + Vite 实现，所有状态与交互由真实 JS 驱动，没有静态图拼贴。

- 直接打开：`prototype/member-360-benefits.html`（单文件，双击即可在浏览器打开，无需安装、无需起服务）
- 源码运行：`npm install` 后 `npm run dev`，按终端提示的本地地址访问
- 构建产物：`npm run build` 先类型检查再打包，并把 JS/CSS 内联成上面那个单文件

## 页面覆盖

| 区域 | 内容 |
| --- | --- |
| 顶部演示条 | 7 个状态切换：正常合同 / 90 天内到期 / 30 天内到期 / 无合同 / 权益未配置 / 加载中 / 加载失败，另有「重置演示数据」 |
| 合同摘要卡 | 合同编号、租赁空间、起止日期、月租金额（元）、付款周期、到期剩余天数；90 天内橙色、30 天内红色、已到期单独标记 |
| 会员权益用量 | 会议室小时数 / 活动名额 / 资源对接次数 / 访客次数四项，总额、已用、剩余、进度条；会议室一项用超 6 小时，显示「已超额 6 小时」 |
| 权益使用明细 | 日期、权益项、消耗量、关联单据编号，可按权益项筛选 |
| 历史合同 | 默认折叠，展开后两条已结束合同 |
| 续约提醒 | 按钮 → 确认弹窗 → 生成 SOP 待办 + 成功提示；同一合同再次发起会置灰 |
| 申请调整权益 | 表单校验（调整项 / 数量 / 原因）→ 提交后「待审批」；同一权益项重复申请会被拦截 |
| 状态帧 | 无合同空态、权益未配置、加载骨架、报错 + 重试 |

## 运行与测试

环境：Node 18 及以上（实测 Node 26.13.1），依赖见 `package.json`。React 与 Vite 均由 npm 安装，运行时页面不发起任何外部网络请求。

```bash
npm install
npm run typecheck    # tsc --noEmit
npm run test         # vitest，纯函数与状态机单测
npm run build        # tsc + vite build + 内联成单文件
npm run e2e          # Playwright 打开单文件、逐条断言 AC 并出图与日志
```

E2E 使用本机已安装的 Playwright Chromium；如需指定浏览器，设置 `CHROMIUM_PATH` 指向 chrome 可执行文件，或先 `npx playwright install chromium`。

### 实测输出

`npm run test` 末行（28 个用例全过）：

```text
 Test Files  5 passed (5)
      Tests  28 passed (28)
```

`npm run build` 末几行：

```text
dist/index.html          0.38 kB │ gzip:   0.29 kB
dist/assets/style.css    9.69 kB │ gzip:   2.75 kB
dist/assets/app.js     165.77 kB │ gzip: 53.63 kB
✓ built in 596ms
[single] wrote prototype/member-360-benefits.html
[single] bytes=178425
[single] external assets=0
```

`npm run e2e` 末行（18 条断言全过）：

```text
[e2e] console errors=0
[e2e] video bytes=545771
[e2e] TOTAL=18 PASS=18 FAIL=0
[e2e] ALL CHECKS PASS
```

完整日志在 `docs/evidence/`：`test.log`、`build.log`、`typecheck.log`、`e2e.log`、`ac-states.log`，以及续约流程录屏 `renewal-flow.webm`。

## 目录

```text
index.html                      Vite 开发入口
src/App.tsx                     页面组装与状态编排
src/components/                 合同卡、权益表、明细、历史合同、两个弹窗、状态帧、待办/申请列表、Toast
src/lib/                        金额、日期与到期分级、权益用量计算、表单校验、SOP 与申请单构造（均有单测）
src/data/mock.ts                虚构会员、合同、权益、流水数据与 7 个演示状态
scripts/build-single.mjs        把 dist 的 JS/CSS 内联为单文件
scripts/e2e.mjs                 Playwright 断言 + 截图 + ac-states.log + 录屏
docs/interaction.md             交互说明：状态机、金额规则、mock 契约、对接点
docs/screenshots/               18 张画板
docs/evidence/                  机器可读证据与录屏
prototype/member-360-benefits.html  可直接打开的单文件原型
```

## 数据与保密

页面里的会员、合同、金额、单据号全部是虚构样例（合同 HT-DEMO-0001、月租 9,600 元），不含任何真实企业或个人信息；交付物不出现客户名称；不引入任何会向境外发送数据的第三方 SDK 或外部字体、CDN。

## 对接点（接真实后端时替换）

当前所有数据来自 `src/data/mock.ts` 的纯函数，页面不写库。接真实接口时替换这些位置，字段与页面一一对应：

| 位置 | 现实现 | 目标接口（建议） |
| --- | --- | --- |
| 合同摘要 | `buildScenario()` 的 `contract` | GET 会员当前合同（含合同编号、空间、起止、月租分、付款周期） |
| 权益额度 | `buildScenario()` 的 `entitlements` | GET 合同周期权益额度（total / used） |
| 使用明细 | `buildScenario()` 的 `usage` | GET 权益扣减流水（日期、权益项、数量、单据号） |
| 历史合同 | `historyContracts()` | GET 该会员历史合同列表 |
| 续约提醒 | `buildRenewalTodo()` + 本地 state | POST 生成 SOP 待办，返回待办编号与负责人 |
| 权益调整 | `buildAdjustRequest()` + 本地 state | POST 权益调整申请，返回申请单号与状态 |

金额始终以整数分传输与存储，展示时用 `formatYuan()` 换算成元；到期分级用 `cardLevel(daysUntil(endDate, today))`，边界为 90 天转橙、30 天转红。

## 已知边界

- 纯前端原型：数据是内存态，刷新页面即回到正常合同与空待办；「发起意向合同」「去配置权益」只展示入口，不产生写入。
- 审批落库、SOP 系统对接、权限与鉴权不在本单范围，按上表留了对接点。
- 时间以浏览器本地日期为零点计算剩余天数，因此截图里的合同起止日期会随打开日期浮动，天数口径不变。
- 桌面端优先（1360×900 画板）；窄屏会折叠成单列，但未针对手机做专门排版。
