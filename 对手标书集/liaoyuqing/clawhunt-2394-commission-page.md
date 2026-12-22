# 我的提成与月结单确认页（/commission/mine）

会员空间平台 · 招商业务员工作台 · 工单 2394【S6-COMM-021】

业务员视角的「我的提成」页：顶部四个数字卡、提成记录列表、单笔计算过程详情页、
当期月结单确认区（六种状态）、规则说明抽屉。

- 前端栈：React 18 + TypeScript 5.9 + **TDesign React 1.19** + Vite 7 + Vitest 3 + Playwright 1.65
- 数据：**全部为接口桩（mock）**，见 `src/api/mock.ts`；数据全部虚构，不含任何真实企业或个人信息
- 金额单位：内部一律用「分」（整数），展示层才换算成元（`formatYuan`）

---

## 1. 目录结构

```
src/
  domain/commission.ts          域纯函数：sumByMonth / workdaysRemaining / stateToActions / validateReason / groupRulesForSales / formatYuan
  api/mock.ts                   接口桩：记录 / 月结单 / 规则行 / 单笔详情
  components/
    StatCards.tsx               顶部四个数字卡（TDesign Card；值节点用 formatYuan，不叠 Statistic）
    MonthPicker.tsx             月份切换器（TDesign Select）
    RecordTable.tsx             提成记录列表（TDesign Table）
    SettlementPanel.tsx         月结单区：状态标签 + 倒计时 + 确认/异议（TDesign Tag/Button/Dialog/Textarea）
    RuleDrawer.tsx              规则说明抽屉（TDesign Drawer），按交易类型分组
  pages/commission/
    Mine.tsx                    列表页 /commission/mine
    Detail.tsx                  单笔计算过程详情页 /commission/mine/:id
  styles/commission.css          工作台视觉样式
  App.tsx / main.tsx / types.ts  路由与入口
tests/
  commission-domain.spec.ts     域纯函数单测（20 条）
  mine-page.spec.tsx            页面组件测试（17 条，含 AC1 状态用例表 / AC2 / AC3）
  tdesign-render.spec.tsx       TDesign 反向对照 + 详情页 + 数字卡回归（9 条）
  tdesign-helpers.ts            TDesign Select 的真实交互辅助
  setup.ts                      jsdom 环境准备
scripts/
  screenshot.mjs                Playwright 截图 + DOM 事实抓取（10 张）
docs/
  checks/                       typecheck / vitest / build / shots 日志、ac-states.log、browser-checks.json
  screenshots/                  截图 PNG
```

## 2. 安装与运行

```bash
npm install
npm run dev        # 开发服务器（端口 5194）
npm run typecheck  # tsc --noEmit
npm test           # vitest run（46 条用例）
npm run build      # tsc --noEmit && vite build，产物在 dist/
npm run preview    # 预览构建产物（端口 4194）
npm run shots      # Playwright 截图 + DOM 事实抓取（需先 build）
```

预期输出：

- `npm run typecheck` → 无输出，退出码 0
- `npm test` → `Test Files 3 passed (3)` / `Tests 46 passed (46)`
- `npm run build` → `✓ built in xx s`，产出 `dist/index.html` 与 `dist/assets/*`
- `npm run shots` → `DONE shots=10 failures=0`，写出 `docs/screenshots/*.png` 与 `docs/checks/browser-checks.json`

## 3. 页面口径（与需求原文一一对应）

### 3.1 顶部四个数字卡

口径全部由纯函数 `sumByMonth(records, period, salesId)` 计算（`src/domain/commission.ts:130`）：

| 卡片 | 口径 | 2026-12 本人实测值（分） | 展示 |
| --- | --- | --- | --- |
| 本月已计提 | 当期正数金额之和 | 4 200 000 | 42,000.00 |
| 本月扣回 | 当期负数金额之和 | -260 000 | -2,600.00 |
| 本月合计 | 当期全部金额之和 ＝ 已计提 + 扣回 | 3 940 000 | 39,400.00 |
| 上月结转 | 上一期净额（上期合计），负数即负余额 | −2 100 000 | -21,000.00 |

负数一律用半角减号渲染（`formatYuan`，`src/domain/commission.ts:111`），不用括号。

### 3.2 记录列表

列：回款日期 / 企业简称 / 合同编号 / 角色 / 类型 / 金额 / 状态。点行进入 `/commission/mine/:id`。
每行的 `data-amount-cents` 挂在真实 `<tr>` 上（`RecordTable.tsx` 的 `rowAttributes`），
所以「列表金额合计 == 顶部本月合计」是读 DOM 做的机器断言，不是肉眼比对。

### 3.3 月结单区

六种状态：草稿 / 已发送 / 已确认 / 有异议 / 已审批 / 已锁定。
**只有「已发送」显示「确认无误」与「提出异议」**，其余五种状态不渲染任何人工动作按钮
（真值表在 `SETTLEMENT_STATES`，由 `stateToActions` 读取，`src/domain/commission.ts:192`）。

异议说明：必填、≤500 字；为空时提交按钮 `disabled` 且给出红色提示
（`validateReason`，`src/domain/commission.ts:213`）。

自动确认倒计时：显示**剩余工作日数**，跳过周末
（`workdaysRemaining(from, to)`，`src/domain/commission.ts:167`；基准日固定为 2026-12-03，截止日 2026-12-11 → 6 个工作日）。

### 3.4 规则说明抽屉

展示当前生效版本（2026.11）中**与本人相关**的规则行，按交易类型分组（`groupRulesForSales`，`src/domain/commission.ts:243`）。
mock 里 `RULE-LEAD-009` 只对「招商主管」生效，本人角色为「渠道合作」，因此该行不出现在抽屉里。

### 3.5 只展示本人数据

所有取数都带 `salesId=CURRENT_SALES_ID`（S-1007），mock 里另有 3 条 S-2043 的记录；
测试断言页面文本里不出现他人企业简称与合同号，行数只等于本人当期条数。

## 4. 对接点（后端就绪后替换即可）

| 现在（mock） | 目标接口 |
| --- | --- |
| `fetchCommissionRecords(period, salesId)` | `GET /api/v1/commission/mine/records?period=&salesId=` |
| `fetchSettlementsByState(period, salesId, states)` | `GET /api/v1/commission/mine/settlements?period=&salesId=` |
| `fetchCommissionRules(version)` | `GET /api/v1/commission/mine/rules?version=` |
| `fetchRecordDetail(recordId)` | `GET /api/v1/commission/mine/records/{id}` |

身份桩：`CURRENT_SALES_ID` / `SALES_ROLE_MAP`（真实环境由 S2-IAM 下发身份与数据范围）。
`.env` 不入库，本单不涉及任何密钥；配置项全部走环境变量，缺失即 fail-closed。

## 5. 证据

- `docs/checks/typecheck.log` —— `npx tsc --noEmit`，exit_code 0
- `docs/checks/vitest.log` —— `npx vitest run`，46 条全绿
- `docs/checks/build.log` —— `npx vite build`，exit_code 0
- `docs/checks/shots.log` —— `node scripts/screenshot.mjs`，`DONE shots=10 failures=0`
- `docs/checks/ac-states.log` —— 截图时同步抓的 AC 逐条状态断言（AC / 状态项 / 期望值 / 实测值 / 证据文件）
- `docs/checks/browser-checks.json` —— 每张图对应的真实 DOM 事实（按钮可见性、disabled、合计数字、倒计时）
- `docs/checks/negative-control.log` —— 反向对照：故意改坏 → 用例变红 → 还原 → 全绿

### 截图清单（10 张，1440×900@2x）

| 文件 | 画面状态 |
| --- | --- |
| `docs/screenshots/ac1-state-draft.png` | 月结单「草稿」，无人工动作按钮 |
| `docs/screenshots/ac1-state-sent.png` | 月结单「已发送」，有「确认无误」与「提出异议」 |
| `docs/screenshots/ac1-state-confirmed.png` | 月结单「已确认」，无人工动作按钮 |
| `docs/screenshots/ac1-state-disputed.png` | 月结单「有异议」，无人工动作按钮 |
| `docs/screenshots/ac1-state-approved.png` | 月结单「已审批」，无人工动作按钮 |
| `docs/screenshots/ac1-state-locked.png` | 月结单「已锁定」，无人工动作按钮 |
| `docs/screenshots/ac2-dispute-empty-reason.png` | 异议弹窗，说明未填，提交按钮 disabled + 红色提示 |
| `docs/screenshots/ac3-total-matches-list.png` | 列表 5 行金额合计 39,400.00，与顶部「本月合计」一致 |
| `docs/screenshots/extra-rule-drawer.png` | 规则说明抽屉，4 个交易类型分组、4 条与本人相关的规则行 |
| `docs/screenshots/extra-detail-steps.png` | 单笔计算过程详情页，4 步计算过程 |

截图不使用本机回环地址：`scripts/screenshot.mjs` 用 Playwright 的 `page.route` 把虚拟主机
`app.commission.example` 直接映射到 `dist/`，请求在浏览器进程内被 fulfill，不起预览服务。

## 6. 组件约束

界面跑在 TDesign React 上，并有一条反向对照用例同时断言「正例特征存在」与「旧实现已消失」：
原生 `<select>` 数为 0、手写裸 `<table>` 不存在、弹窗是 `.t-dialog`（挂 body portal）、
抽屉是 `.t-drawer`、按钮是真 `<button class="t-button">` 且禁用态落在原生 `disabled` 属性上。
