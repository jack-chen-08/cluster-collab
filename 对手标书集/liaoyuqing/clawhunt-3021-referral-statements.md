# 转介绍结算（S6-REF-019 · 工单 3021）

工作台财务结算页：结算明细核对、代扣税录入、付款清单导出。前端 React 18 + TypeScript + TDesign，Vite 构建，vitest 单元测试。

页面路由：`/referral/statements`（列表 + 汇总 + 详情抽屉），`/referral/statements/:id/print`（单张结算单打印版）。

## 快速开始

```bash
npm ci
npm run verify          # 一条命令：vitest run && tsc --noEmit && vite build
npm run dev             # 本地开发服务器
npm run export:xlsx     # 生成当期付款清单 xlsx（exports/payment-list-2026-11.xlsx）
npm run shots           # 用本机 Chromium 截 8 张状态图并打印 PDF（screenshots/、exports/）
npm audit --omit=dev --audit-level=high   # 生产依赖已知高危漏洞检查（当前 0 条）
```

`npm run shots` 依赖 `playwright-core` 与本机已安装的 Chromium（脚本内按 `CHROMIUM_PATH` 环境变量或默认安装路径查找，不下载浏览器）。

## 依赖与安全

| 依赖 | 版本 | 说明 |
| --- | --- | --- |
| `xlsx`（SheetJS） | `0.20.3` | 从 SheetJS 官方 CDN 的固定 tarball 安装（`https://cdn.sheetjs.com/xlsx-0.20.3/xlsx-0.20.3.tgz`，`package-lock.json` 记录 integrity）。npm 上的最后一个版本是 0.18.5，受 CVE-2023-30533（原型污染，Critical，0.19.3 修复）与 CVE-2024-22363（ReDoS，0.20.2 修复）影响，0.20.3 同时包含两个修复。 |
| `react-router-dom` | `7.18.7` | 6.30.x 的 `react-router` 6.0.0–7.18.2 存在高危通告（GHSA-wrjc-x8rr-h8h6 等），升级到 7.18.7 后清零。 |
| `tdesign-react` | `1.19.0` | 1.11.1 传递依赖 `validator<=13.15.20` 有高危通告，升级后清零。 |

`npm audit --omit=dev --audit-level=high` 在 CI 的 `test` job 里是**阻断步骤**（没有 `|| true`、没有例外清单），本地实测输出 `found 0 vulnerabilities`。

## 目录结构

```text
src/
  api/statements.ts          列表/详情/动作接口封装（mock 与真实 REST 同形）
  components/                详情抽屉、代扣税录入、查看完整账号
  domain/statementActions.ts 8 种状态 → 可用操作按钮的唯一事实来源
  export/paymentList.ts      付款清单 xlsx 导出（列头固定、金额单位元两位小数）
  hooks/useRevealAccount.ts  查看完整账号 + 30 秒自动恢复脱敏
  mocks/statements.ts        虚构结算单数据与假后端（含服务端汇总）
  pages/                     列表页、打印页
  test/                      全局测试垫片、前端不做金额求和的静态扫描
  types/statement.ts         领域类型（金额均为整数分）
  utils/money.ts             元 → 分（字符串解析，不用浮点）
  utils/format.ts            分 → 元显示、账号脱敏、状态/类型字典
scripts/capture.mjs          真实浏览器截图与 PDF 打印
scripts/export-xlsx.ts       付款清单 xlsx 生成脚本
screenshots/                 8 张状态截图
exports/                     导出的 PDF 与 xlsx 真实产物
```

## 八种状态与可用操作按钮

下表是 scope 描述的操作矩阵，`src/domain/statementActions.ts` 的 `STATUS_ACTIONS` 与之一一对应，单元测试会解析本表逐行比对，UI 只从这张表渲染按钮。

| 状态 | 名称 | 可用操作按钮 |
| --- | --- | --- |
| `draft` | 草稿 | 发出确认、作废 |
| `pending_confirm` | 待确认 | 作废 |
| `confirmed` | 已确认 | 审批、作废 |
| `approved` | 已审批 | 录入代扣税额、作废 |
| `tax_recorded` | 已录税 | 核对发票、作废 |
| `invoice_checked` | 已核票 | 登记付款、作废 |
| `paid` | 已付款 | 无 |
| `voided` | 已作废 | 无 |

状态流转：草稿 → 待确认 → 已确认 → 已审批 → 已录税 → 已核票 → 已付款；任意未结束状态可作废（必填原因）。

## 关键业务规则

- 金额一律以「分」为整数存储与传输；页面不做任何金额求和：汇总卡片与当期合计直接渲染接口返回的 `summary` 字段，`src/test/noAggregation.test.ts` 静态扫描展示层源码，禁止出现 `reduce`、`parseFloat`、`Math.round`。
- 代扣税额录入使用 `yuanToCents(input: string)` 做字符串解析：先按 `/^\d+(\.\d{1,2})?$/` 校验，再按小数点切分整数位与两位小数，全程整数运算；`12.345`、`12.`、`-1`、`1.005` 一律报格式错误，`12.34` 提交 1234 分。
- 查看完整收款账号必须填写查看原因；`POST .../reveal` 由**服务端**按自己的时钟签发 30 秒一次性凭证（`reveal_token` + `expires_at`），明文只能凭有效凭证通过 `GET .../account?token=` 取得。凭证缺失、过期或与结算单不匹配一律 403（`REVEAL_INVALID` / `REVEAL_EXPIRED`），永不返回明文；客户端定时器只负责把界面切回脱敏，改 `Date.now` 或让 `setTimeout` 不触发都延长不了服务端凭证。每次查看（含原因被拒）都写审计（谁、何时、原因、结算单号）。
- 明文 DOM 只保留到 `expiresAt`：到期后 hook 清空 `plain` 并让节点卸载（不是加遮罩），`pagehide` / `beforeunload` 立即丢弃本地凭证与明文；明文节点上的 `copy` / `contextmenu` 会调用 `POST .../account/copy` 记一条审计事件（只留痕、不保存被复制的内容），界面提示「账号已复制，操作已记录」。
- 导出：单张结算单 PDF（打印样式 + 浏览器打印引擎），当期 `approved` 结算单的 xlsx 付款清单（只含已审批，列头顺序固定，金额单位元且两位小数）。

## 接口对接点

后端由其他工单实现，本仓库以 `src/mocks/statements.ts` 提供同形 mock（`src/api/statements.ts` 内每个函数都注明了对应端点）。对接时把 `src/api/statements.ts` 里的 mock 调用替换为下列 REST 调用即可，DTO 字段保持不变。

| 前端函数 | 方法与端点 | 说明 |
| --- | --- | --- |
| `fetchStatements` | `GET /api/v1/referral/statements?period=&status=` | 返回 `items`、`summary`、`periods`；`summary.byStatus` 为各状态单数与实付合计（分） |
| `fetchStatement` | `GET /api/v1/referral/statements/{id}` | 单张结算单详情（含明细行与计算依据） |
| `sendConfirm` | `POST /api/v1/referral/statements/{id}/send-confirm` | 草稿 → 待确认 |
| `approveStatement` | `POST /api/v1/referral/statements/{id}/approve` | 已确认 → 已审批 |
| `recordTax` | `POST /api/v1/referral/statements/{id}/tax` | 入参 `{ taxCents }`（整数分），已审批 → 已录税 |
| `checkInvoice` | `POST /api/v1/referral/statements/{id}/invoice-check` | 入参 `{ invoiceNo }`，已录税 → 已核票 |
| `registerPayment` | `POST /api/v1/referral/statements/{id}/payment` | 入参 `{ paidAt, serialNo, voucherName }`，已核票 → 已付款 |
| `voidStatement` | `POST /api/v1/referral/statements/{id}/void` | 入参 `{ reason }`，必填原因 |
| `revealBankAccount` | `POST /api/v1/referral/statements/{id}/reveal` | 入参 `{ reason }`，返回 `{ account, revealToken, expiresAt }`，服务端时钟算 `expiresAt = now + 30s` 并写审计 |
| `fetchRevealedAccount` | `GET /api/v1/referral/statements/{id}/account?token=` | 凭证缺失/过期/不匹配返回 403 `{ code, message }`，永不返回明文 |
| `recordAccountCopy` | `POST /api/v1/referral/statements/{id}/account/copy` | 明文被复制/右键时留痕，返回审计条目，不含明文 |

业务表字段约定：`id`、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`（软删除），前端 DTO 使用对应 camelCase 字段。

## 测试

| 测试文件 | 覆盖内容 |
| --- | --- |
| `src/utils/money.test.ts` | 元转分：12.34 → 1234、12.345 → 错误、0.01 → 1、12 → 1200、12. → 错误、-1 → 错误、abc → 错误、1.005 → 错误 |
| `src/hooks/useRevealAccount.test.tsx` | 查看完整账号（9 例）：空原因拒绝、凭证有效期内明文、29999ms 仍明文 / 30000ms 恢复脱敏、服务端返回已过期凭证一次都不显示、凭证不匹配 403 保持脱敏、篡改计时（定时器不触发 + 时间已过 30 秒）回到前台立即脱敏、回到前台向服务端复核、hide() 作废本地凭证、pagehide/beforeunload 丢弃凭证、重新查看重新计时 |
| `src/domain/statementActions.test.ts` | 8 种状态按钮表与本文档表格逐行一致 |
| `src/domain/statusActions.test.tsx` | 逐态渲染详情抽屉，断言按钮集合等于 `STATUS_ACTIONS`，且「录入代扣税额」只在 `approved` 出现（其余 7 态 0 命中） |
| `src/components/StatementDrawer.test.tsx` | 明文期间 `copy` 写审计并提示；凭证到期后完整账号从 DOM 消失、节点换回脱敏 |
| `src/mocks/statements.test.ts` | mock 覆盖 8 种状态、金额均为整数分、服务端汇总；服务端签发凭证、审计（成功/被拒）、凭证过期与不匹配一律 403（可注入服务端时钟） |
| `src/export/paymentList.test.ts` | 只导出 approved、列头顺序固定、金额两位小数、文件名 |
| `src/components/TaxInputDialog.test.tsx` | 录入代扣税额的即时校验与按分提交 |
| `src/pages/ReferralStatementsPage.test.tsx` | 汇总取自接口、筛选、抽屉按钮矩阵、录入税额、查看账号 |
| `src/test/noAggregation.test.ts` | 展示层源码不含任何金额求和/浮点换算 |

## 截图与导出产物

| 文件 | 内容 |
| --- | --- |
| `screenshots/status-1-draft.png` | 草稿态：按钮「发出确认」「作废」 |
| `screenshots/status-2-pending_confirm.png` | 待确认态：按钮「作废」 |
| `screenshots/status-3-confirmed.png` | 已确认态：按钮「审批」「作废」 |
| `screenshots/status-4-approved.png` | 已审批态：按钮「录入代扣税额」「作废」 |
| `screenshots/status-5-tax_recorded.png` | 已录税态：按钮「核对发票」「作废」 |
| `screenshots/status-6-invoice_checked.png` | 已核票态：按钮「登记付款」「作废」 |
| `screenshots/status-7-paid.png` | 已付款态：无可用操作 |
| `screenshots/status-8-voided.png` | 已作废态：无可用操作 |
| `screenshots/list-overview.png` | 列表页与 8 个状态汇总卡 |
| `exports/JS-2026-11-0004.pdf` | 单张结算单 PDF（浏览器打印引擎生成） |
| `exports/payment-list-2026-11.xlsx` | 当期已审批结算单付款清单 |

截图由 `scripts/capture.mjs` 用真实 Chromium 渲染页面后截取（`npm run build` 产物 + 本地 HTTP 服务），页面数据来自 `src/mocks/statements.ts`。浏览器按三级回退查找：`CHROMIUM_PATH` → `playwright` / `playwright-core` 的 `chromium.executablePath()`（即 `npx playwright install chromium` 安装的浏览器）→ 都找不到时打印安装指引并以退出码 1 结束，不会静默跳过。

AC3 的**机器可读证据**是 `screenshots/capture-report.json`（每张图对应的状态与按钮文案）+ `src/domain/statementActions.test.ts`（解析本 README 的状态表逐行比对），不依赖像素比对；PNG 截图是人工可读的补充证据。

## CI 与本地复现

`.github/workflows/ci.yml` 在 GitHub Actions 上跑两个 job：

| job | 步骤 |
| --- | --- |
| `test` | `actions/setup-node@v4`（Node 20）→ `npm ci` → `npm audit --omit=dev --audit-level=high` → `npx vitest run` → `npm run build`，任一步失败即 job 失败 |
| `shots` | `npm ci` → `npx playwright install --with-deps chromium` → `npm run build` → `npm run shots` → `actions/upload-artifact@v4` 上传 `screenshots/` 与 `exports/` |

本地一条命令复现全部检查（测试 + 类型检查 + 构建）：

```bash
npm ci
npm run verify        # vitest run && tsc --noEmit && vite build
```

本地生成截图与导出产物（需要 Chromium，见上文三级回退）：

```bash
npx playwright install chromium   # 或设置 CHROMIUM_PATH 指向已安装的 chrome
npm run build && npm run shots
```

## 已知限制

- 后端未实现：列表、动作、审计均为前端 mock，真实接口按上表对接。
- 凭证附件只记录文件名，未接入对象存储上传接口。
- 审批为单级审批，多级审批与权限矩阵不在本工单范围。
- 打印 PDF 由浏览器打印引擎输出，字体渲染依赖本机字体。
- 汇总口径为「当期各状态单数与实付合计」，跨期结转明细在结算单内展示，不参与列表汇总。
- `xlsx` 0.20.3 不在 npm 主库（SheetJS 已停止在 npm 发布），`npm ci` 需要能访问 `cdn.sheetjs.com`；离线环境可把该 tarball 放进内网镜像并改写 `package.json` 的依赖地址。
- 税额录入只在 `approved`（已审批）状态可用：这是状态机约束（税额在审批通过后才有意义），不是覆盖缺口；「覆盖全部 8 种状态」指列表、详情抽屉、状态汇总卡与按钮矩阵覆盖 8 态。

## 数据声明

仓库内所有收款方、账号、流水号、发票号均为虚构示例数据（收款方名称带「虚构」标注），不包含任何真实个人信息或企业信息。
