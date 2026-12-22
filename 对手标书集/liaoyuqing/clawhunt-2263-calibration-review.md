# 工作台校准结果评审页（Calibration Review）

会员空间平台 · 健康分与匹配校准工作台的评审界面。把一次校准运行从「跑完」到「生效」之间
需要人工判断的全部信息集中在一页：候选权重好在哪里、匹配质量是否退步、影子运行还剩几天，
以及当前账号在这条链路上究竟能按下哪几个按钮。

数据全部来自仓库内 mock，不连任何后端、不发起任何外部请求，断网可完整运行。

## 快速开始

```bash
npm ci
npm run dev        # http://localhost:5175
npm test           # vitest，33 个用例
npm run typecheck  # tsc --noEmit
npm run build      # tsc --noEmit && vite build
```

## 页面

| 路由 | 内容 |
| --- | --- |
| `/calibration/runs` | 运行列表：类型/数据类型/状态/数据截止日筛选 + 关键指标摘要列 |
| `/calibration/runs/:id` | 详情：健康分区、匹配区、影子运行区、操作区 |
| `/calibration/runs/:id/report` | 完整报告独立页，可从详情页新标签页打开，支持直接打印成 PDF |

`?as=u-3001|u-3002|u-3003` 可切换当前账号（不带参数时读 localStorage，默认 u-3001）。

| 账号 | 服务端能力（不下发给前端） | 用途 |
| --- | --- | --- |
| u-3001 林可 | review, version:create, shadow:start, submit, rollback | 发起人本人，看不到审批 |
| u-3002 周珩 | 同上 + approve | 审批人，能看到审批 |
| u-3003 许澄 | review | 只读复核，只剩一个按钮 |

## 四个区块

- **健康分区**：当前/候选权重对比表（权重、Δ、AUC、95% 置信区间、KS），十分位流失率分组柱状图，
  三套阈值推荐方案（A 保守 / B 均衡 / C 积极）及风险标记。候选 AUC 比当前低超过 0.02 的行会标红，
  避免只盯着平均值、漏掉单特征退化。
- **匹配区**：NDCG@10、Precision@K、供给覆盖率、基尼系数四张指标卡（基尼系数是「越低越好」，
  方向和前三个相反，卡片上写明），以及老会员/新会员曝光对比表。
- **影子运行区**：每日三线折线（平均绝对差、状态变化比例、前 10 重合率，双 Y 轴）+ 剩余观察天数。
  未启动时给出空态与启动入口，无权限账号看到的是提示而不是禁用按钮。
- **操作区**：按能力表渲染。没有对应 capability 的动作**整块不进入 DOM**，不是渲染成 disabled ——
  这样无权限账号即使扒开 DOM 也拿不到入口，服务层还会再拦一次（403）。

## 权限与职责分离：裁剪在服务层，前端只是投影

能力不进前端状态。下发给页面的账号对象只有 `id / name / role`（`src/types.ts:135`），
能力清单留在服务端的会话记录 `AccountRecord.capabilities` 上，只有 `src/services/session.ts`
的 `capabilitiesOf(accountId)` 读得到，页面拿不到这个函数的返回。

`actionsFor`（`src/services/calibration.ts:71`）在服务层把能力裁剪成一条运行动作矩阵
`RunActions`（`src/types.ts:103`）：

`resolveActions`（`src/components/ActionBar.tsx:10`）只做一次浅拷贝，逐项读 `detail.actions`：

- 矩阵里 false 的动作整块不进入 DOM，不是渲染成 disabled —— 扒开 DOM 也拿不到入口。
- 前端没有任何角色字符串判断，也没有 `capabilities` 可读：一个有 rollback 的账号
  从状态里读不出自己有没有 approve，甚至读不出自己是不是被职责分离挡掉了审批。
- 职责分离在服务端算：`approve: has('approve') && detail.initiator_id !== account.id`，
  `approveRun` 用同一判据二次校验，绕开按钮直接调抛 409。
- 无 approve 时，原位置留一行说明「审批入口仅对具备审批权限且非发起人的账号显示」，
  而不是让布局塌掉，也让审阅者知道这里本该有什么。

## 回滚为什么要二次确认

回滚是把线上打分立刻切回旧版本，已生成的会员分层不会自动重算，影响面不是「一次点击」，
而是会连夜影响一批企业的评分口径。所以 `RollbackConfirm`（`src/components/RollbackConfirm.tsx`）
先请求影响面，拿到 `affected_company_count` 才渲染正文；取不到就只显示错误并关闭执行入口，
宁可弹不出来，也不放行一个没有数字的确认框。

门禁写成三个具名状态（`RollbackConfirm.tsx:38-41`），不用三元表达式堆优先级：

```ts
const impactKnown = impact !== null;
const affectedCompanies = impactKnown ? impact.affected_company_count : null;
const needsAck = affectedCompanies !== null && affectedCompanies > 0;
const confirmDisabled = !impactKnown || (needsAck && !ack);
```

- 影响面**未知**：确认按钮恒为禁用，宁可让入口关着，也不承认一个没有数字的回滚。
- 影响面已知且 **> 0**：大号橙色数字给出受影响企业数，同句给出涉及运行次数，必须手工勾选才解锁。
- 影响面已知且 **= 0**：不渲染勾选框，文案明说「本次回滚不影响任何企业」后可直接确认。
- 作用范围取自 `scope_label`，说明回滚作用在哪个维度上。

前端禁用只是第一道门。`rollbackRun`（`src/services/calibration.ts:134`）要求调用方回执
`{ acknowledged: true, impact_company_count }`，缺确认、缺影响面、企业数对不上都抛 409，
所以绕过 DOM 直接调服务函数同样会被拒（见 `calibration.test.ts` 的「回滚的服务层兜底」4 例）。

## 图表

ECharts 5（`echarts/core` + 按需注册）。`EChart` 组件在拿不到 2D 上下文时（jsdom、无 canvas 的环境）
退化成分组柱条 fallback，所以组件测试和离线 CI 都不需要 canvas 也能断言图形结构。

## 测试

```
src/lib/format.test.ts             4  数值格式化：差值退化、百分比、千分位、天数取整
src/services/calibration.test.ts  11  mock 服务 7 + 回滚服务层兜底 4
src/components/RollbackConfirm.test.tsx  3  门禁三态：未知 / >0 必须勾选 / =0 免勾选
src/components/ActionBar.test.tsx  6  动作矩阵 5 + 回滚二次确认 1
src/components/WeightCompareTable.test.tsx  3  Δ 为零、置信区间、退化标记
src/pages/RunListPage.test.tsx     6  列表页：分页、状态/数据类型过滤、URL query 复原、偏旧标记
```

`npm test` 结果：`Test Files 6 passed (6)` / `Tests 33 passed (33)`。

### 反向对照

`manual-tests/negative-control.test.tsx` 是一条**故意写错期望**的用例：它断言无 approve 权限的账号
**能**看到审批按钮。这条用例在 33 个用例之外单独跑，必须**失败**才算证明有效——
若它通过了，说明能力表压根没生效，前面 AC2 的通过也就不作数。

```bash
npx vitest run --config vitest.negative.config.ts
# 预期：Tests 1 failed (1) → AssertionError: expected null not to be null
```

失败输出的完整记录见 `docs/checks/verify.log` 末节与 `docs/checks/negative-control.log`。
`manual-tests/` 不在主配置 `vite.config.ts` 的 `include`（`src/**/*.test.{ts,tsx}`）里，
所以 `npm test` 永远是绿的，不会被这条对照污染。

## 证据与截图

`docs/screenshots/` 下 11 张 PNG 由 `scripts/shots.mjs` 对 `vite preview` 的真实构建产物拍摄，
`docs/checks/ac-states.log` 是同一次运行里写出的机器可读断言（21 行：AC、状态项、期望、实测、证据文件）。
`docs/recording/ac-flow-demo.webm` 是完整交互录屏。

```bash
npm run build
npm run preview          # 终端 A：固定 4173 端口
npm run shots            # 终端 B：拍图 + 写 ac-states.log
node scripts/record.mjs  # 可选：录屏
```

## 目录

```
src/components/   区块与控件（含 charts/ 的 ECharts 封装）
src/pages/        三个路由页面
src/services/     mock 接口层，对接后端时只换这一层
src/mocks/        虚构数据：6 次运行、3 个账号、7 个特征权重
src/lib/          纯函数（日期与数值格式化）
scripts/          截图与录屏脚本（Playwright）
docs/             截图、断言日志、录屏
```

## 数据说明

页面里的会员企业、权重、指标全部为虚构演示数据，与任何真实客户无关。
接口由 `src/services/` 下的 mock 提供，替换这一层即可对接真实后端，页面组件无需改动。
