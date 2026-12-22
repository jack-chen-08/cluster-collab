# 合同详情页「回款与开票」标签页

会员空间平台销售工作台的一个标签页：`/sales/contracts/{id}?tab=finance`。顶部六张汇总卡，下面是分期回款表（含六种状态、逾期高亮、发起开票、到账明细、计划版本切换、导出 xlsx），右侧权限按角色收敛。

技术栈：React 18.3 + TypeScript 5.9 + TDesign React 1.19 + Vite 6，测试用 Vitest 3 + Testing Library + jsdom。

## 1. 运行

环境：Node 20 以上（实测 Node 26.13.1 / npm 11.20.0），Windows 与 macOS 均可。

```bash
npm install
npm run dev        # http://localhost:5173/sales/contracts/3f7a1c62-8d4b-4f2e-9a51-6c0d2b7e9f13?tab=finance
npm run typecheck  # tsc --noEmit
npm test           # vitest run，5 个测试文件 16 个用例
npm run build      # tsc --noEmit && vite build，产物在 dist/
npm run preview    # 预览构建产物，http://localhost:4173
npm run verify:ac  # 离线逐条核对 AC，不启浏览器、不联网
```

演示账号用右上角下拉切换，也可以直接带参数打开，例如 `?tab=finance&mock_user=sales-other`：

| 账号 key | 角色 | 与合同的关系 |
| --- | --- | --- |
| `finance`（默认） | 财务 | 全部合同可读可操作 |
| `sales-owner` | 招商顾问 | 是本合同的负责人，只读 |
| `sales-other` | 会员经理 | 不是负责人，进入即无权限页 |
| `admin` | 管理员 | 只读，可看全部合同 |

## 2. 目录

```text
src/
  pages/ContractDetailPage.tsx      页面装配：取合同、取分期、切版本、导出、权限分流
  components/finance/
    SummaryCards.tsx                六张汇总卡（loading / error / 重试）
    InstallmentTable.tsx            分期表：列定义、逾期行 class、操作列开关
    InvoiceActions.tsx              发起开票（幂等键 + 连点保护）、到账明细入口
    PlanVersionSwitch.tsx           v1 / v2 下拉
    VersionBanner.tsx               历史版本提示条
    StatusTag.tsx                   六种状态与颜色（唯一色值来源）
    NoPermission.tsx                无权限页
  services/contractFinance.ts       四个接口的调用与统一错误对象
  mock/{finance,session,server}.ts  虚构数据、演示账号、fetch 层桩
  utils/{money,overdue,permission,planVersion,versionBanner,invoiceStatus,urlState,xlsx,datetime}.ts
tests/                              5 个测试文件 + setup + helpers
scripts/screenshots.mjs             截图脚本（Playwright）
scripts/verify-ac.mjs               离线 AC 自测（Vite SSR 加载源码，不联网）
scripts/verify-export.mjs           导出文件回读校验
docs/screenshots/                   6 张验收截图
docs/exports/                       截图流程里真实下载的 xlsx
docs/checks/                        测试、导出、截图的实跑记录
```

## 3. 接口契约（后端对接点）

前端只认下面四个接口，全部走 `src/services/contractFinance.ts`，请求头 `X-Demo-User` 仅用于演示身份，接真实鉴权时换成 Cookie / Token 即可。

| 方法 | 路径 | 说明 | 关键返回 |
| --- | --- | --- | --- |
| GET | `/api/sales/contracts/{id}` | 合同主档 | `id, no, title, owner_id, my_role, current_plan_version, plan_versions[]` |
| GET | `/api/sales/contracts/{id}/finance?plan=v2` | 某版本的分期与汇总 | `summary{6 项}`、`installments[]` |
| POST | `/api/sales/contracts/{id}/invoices` | 发起开票 | `{ invoice_id }`，body：`{ installment_ids, idempotency_key }` |
| GET | `/api/finance/payments?installment_id={id}` | 到账明细 | `{ items: [{ id, paid_at, amount_fen, channel, remark }] }` |

错误统一为 `{ code, message }`：`FORBIDDEN_NOT_OWNER`（403，非负责人）、`FORBIDDEN_ROLE`（403，角色无操作权）、`INVOICE_EXISTS`（409，该期已开票）、`PLAN_NOT_FOUND`（404，版本不存在）。前端把错误渲染成「消息（CODE）」提示，409 不会清空表格。

金额一律以「分」为整数传输，展示时除 100 并保留两位小数；导出 xlsx 时写数值型单元格（250000 而不是 `¥250,000.00` 文本），结算同事可以直接求和。

## 4. 汇总口径

六张卡由分期行归并而来，规则与后端 `summarize` 一致：

1. 作废（void）行不计入任何统计，但仍在表里显示，方便对账；
2. 减免（waived）行计入合同总额与已开票金额，不计入未收与逾期；
3. 未收 = Σ max(应收 − 已收, 0)；
4. 逾期金额 = 逾期行的未收之和；
5. 最长逾期天数取逾期行的 `overdue_days` 最大值，没有逾期行时显示「—」。

当前版本 v2 的实测值：总额 ¥788,000.00、已收 ¥420,000.00、未收 ¥348,000.00、逾期 ¥168,000.00、53 天、已开票 ¥420,000.00。
历史版本 v1 的实测值：总额 ¥650,000.00、已收 ¥450,000.00、未收 ¥200,000.00、逾期 ¥0.00、最长逾期天数「—」、已开票 ¥250,000.00。

## 5. 状态与颜色

| 状态 | 文案 | 颜色 | 说明 |
| --- | --- | --- | --- |
| `planned` | 待收 | `#475569` | 未到期、未收款 |
| `partial` | 部分已收 | `#2563EB` | 收到一部分 |
| `settled` | 已收齐 | `#059669` | 应收 = 已收 |
| `overdue` | 逾期 | `#DC2626` | `is_overdue` 为真或状态即逾期 |
| `waived` | 减免 | `#7C3AED` | 已核销，不需要开票 |
| `void` | 作废 | `#9CA3AF` | 加删除线，不计入统计 |

逾期行整行浅红底 `#FEF2F2` 加左侧 3px 红边，到期日下方补一行「已逾期 N 天」，颜色只管标签，行高亮只管行，两者互不覆盖。

### 开票状态

分期表的「开票状态」列与导出的第 8 列共用 `src/utils/invoiceStatus.ts` 的同一张映射表，6 种取值都有中文文案：

| 取值 | 文案 | 颜色 |
| --- | --- | --- |
| `none` | 未开票 | 次要灰 |
| `pending` | 开票中 | `#B45309` |
| `partial` | 部分开票 | `#2563EB` |
| `issued` | 已开票 | `#059669` |
| `red_flushed` | 已红冲 | `#DC2626` |
| `voided` | 已作废 | `#9CA3AF` + 删除线 |

v2 的 8 行覆盖已开票、部分开票、已作废、未开票；v1 的 4 行覆盖已开票、已红冲、开票中、未开票。开票中与已开票的行禁用手工重复开票，悬停 title 说明原因。

## 6. 计划版本

- 下拉切版本，URL 同步写 `?tab=finance&plan=v1`，刷新和分享链接都能还原；非法 `plan` 值回落到当前版本。
- 历史版本顶部有橙色提示条：`正在查看历史版本 v1（生效于 2024-03-01，已被 v2 替代），数据为创建时快照，不可发起开票。`
- 历史版本下操作列整体禁用，`title` 为「历史版本不可操作」；导出仍可用，文件名带版本号。
- 导出的文件名：`contract-HT-2025-0031-plan-v1.xlsx`；表内第 1 行是标题，第 2 行标注「当前版本」或「历史版本快照（生效于 …，当前版本 v2）」，第 4 行才是表头。

## 7. 权限

| 角色 | 读合同 | 读分期 | 发起开票 / 到账明细 | 导出 |
| --- | --- | --- | --- | --- |
| 财务 | 全部 | 全部 | 可操作 | 可导出 |
| 管理员 | 全部 | 全部 | 隐藏（只读） | 可导出 |
| 招商顾问 | 仅自己负责 | 仅自己负责 | 隐藏（只读） | 可导出 |
| 会员经理 | 仅自己负责 | 仅自己负责 | 隐藏（只读） | 可导出 |

非负责人进来只发一次合同主档请求就渲染无权限页，不会请求分期接口，页面上不出现合同号、金额与分期数据。

权限判断先于取数：合同主档返回后立刻算 `canViewContract`，未通过时分期 effect 直接返回，且会把此前可能加载过的汇总、表格与到账面板状态清空；只有 `viewable && effectivePlan !== null && tab === "finance"` 同时成立才调用 finance 接口。

## 8. 测试

```bash
npm test
```

实测 5 个文件、16 个用例全部通过（约 15 秒）：

| 文件 | 覆盖 | 用例数 |
| --- | --- | --- |
| `tests/summary.test.tsx` | 六张卡与分期行独立复算一致、无逾期时「—」、已开票为 0 的边界 | 3 |
| `tests/plan-version.test.tsx` | 默认 v2 首行 ¥240,000.00、切 v1 后 ¥250,000.00、提示条、URL 保持、非法版本回落、xlsx 快照与数值单元格 | 4 |
| `tests/status.test.tsx` | 一屏 6 种状态 6 个色值、逾期行 2 行、逾期天数文案 | 2 |
| `tests/invoice-status.test.tsx` | 6 种开票状态文案、v2 每行文案与 data 值、v1 已红冲/开票中 | 3 |
| `tests/permission.test.tsx` | 非负责人只发 1 次主档请求且 0 次财务请求、负责人只读、财务连点只发 1 次 POST、财务切非负责人后清空且不再取数 | 4 |

测试里的期望值由测试自己按口径 reduce 出来，不复用页面里的 `summarize`，避免同源错误互相印证。

## 9. 截图与导出证据

`docs/screenshots/` 下是真实浏览器（Playwright + Chromium/Edge，1440×900）跑出来的 6 张图：

| 文件 | 内容 | 对应验收 |
| --- | --- | --- |
| `01-finance-current-v2.png` | 当前版本 v2：六张卡 + 八期分期 | 汇总卡、表格列 |
| `02-plan-v1-history.png` | 切到 v1：橙色历史提示 + 四期旧数据 | 版本切换 |
| `03-overdue-and-six-status.png` | 表格特写：2 行逾期高亮 + 6 色状态标签 | 逾期高亮与六色 |
| `04-no-permission.png` | 会员经理访问：403 无权限页 | 权限 |
| `05-export-xlsx.png` | 导出历史版本 xlsx 后的成功提示 | 导出 |
| `06-invoice-status-column.png` | v1 表格特写：「开票状态」列的已开票 / 已红冲 / 开票中 / 未开票 | 开票状态列（历史版本） |

重新生成截图需要本机有 Playwright 与浏览器（未写进 dependencies，避免安装时下载几百 MB 浏览器）：

```bash
npm i --no-save playwright && npx playwright install chromium
npm run build && npm run preview   # 另开一个终端
BASE_URL=http://localhost:4173 npm run shots
npm run verify:export              # 回读 docs/exports 里的 xlsx 做 8 项断言
npm run verify:ac                  # 离线跑 35 项 AC 断言，退出码 0 表示全过
```

`docs/checks/` 里保存了这次交付的实跑记录：`tests.txt`（测试输出）、`build.txt`（构建输出）、`verify-ac.txt`（离线 AC 自测输出）、`export-v1.txt`（导出文件回读结果）、`screenshots.txt`（截图与浏览器控制台检查）。

## 10. 接真实后端

1. 删掉 `src/main.tsx` 里安装 mock fetch 的那段（`import.meta.env.VITE_USE_MOCK`），或设 `VITE_USE_MOCK=false`；
2. 把 `src/services/contractFinance.ts` 里的相对路径换成网关前缀；
3. `X-Demo-User` 头换成真实会话；`src/mock/` 整个目录可以删除，页面代码不用改。

## 11. 已知边界

- 概览标签页只有说明文案，本仓库只交付「回款与开票」；
- 表格不分页，单版本超过 2000 行时导出会直接报错并提示按版本分批，避免浏览器卡死；
- 开票成功只更新被操作的那一行与已开票金额，不重拉整个列表；接真实后端时以接口返回为准可以改成重拉；
- 到账明细是表格下方的内联面板，没有做分页与凭据下载。
