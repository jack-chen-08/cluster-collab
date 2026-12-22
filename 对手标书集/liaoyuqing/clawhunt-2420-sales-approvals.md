# 报价审批中心 · /sales/approvals

会员空间平台 · 业务员工作台 v1 的报价审批中心页（工单 S3-SALES-032）。
React + TypeScript + TDesign，前端为本单范围，后端接口用 mock 先行。

> 本仓库全部数据为**虚构测试数据**（示例公司名、示例联系人），不含任何真实个人信息或企业信息。

## 1. 依赖与运行环境

| 项目 | 版本 |
| --- | --- |
| Node.js | 18+（开发机实测 v26.13.1） |
| npm | 10+（实测 11.20.0） |
| 浏览器 | Chromium / Edge / Chrome（截图脚本用 Playwright 自带 Chromium） |
| Python（仅截图脚本） | 3.10+，需 `playwright`（实测 3.11.9） |

运行时依赖：`react`、`react-dom`、`react-router-dom`、`tdesign-react`、`tdesign-icons-react`、`dayjs`。
开发依赖：`vite`、`typescript`、`vitest`、`@testing-library/react`、`@testing-library/jest-dom`、`jsdom`。

**不依赖**：后端服务、数据库、Redis、外部账号、任何第三方云 SDK。本单可完全离线运行。

### 安装与启动

```bash
npm install
npm run dev          # http://127.0.0.1:5173/ ，自动跳转到 /sales/approvals
npm run build        # tsc --noEmit && vite build → dist/
npm run preview      # 预览构建产物 http://127.0.0.1:4173/
```

预期输出（`npm run build`）：

```
dist/index.html                   0.41 kB │ gzip:   0.33 kB
dist/assets/index-<hash>.css    202.31 kB │ gzip:  22.34 kB
dist/assets/index-<hash>.js     708.07 kB │ gzip: 217.29 kB
✓ built in ~40s
```

### 环境变量（配置与密钥只从环境变量读取）

| 变量 | 作用 | 默认 |
| --- | --- | --- |
| `VITE_APPROVALS_API_BASE` | 设置后走真实 HTTP 后端，不设置则走 mock | 未设置（= mock） |
| `VITE_APPROVALS_NOW_MS` | 固定 mock 的服务端时钟（epoch ms），用于截图/演示可复现 | 未设置（= `Date.now()`） |

源码中没有任何硬编码的地址、账号或口令。

## 2. 接口对接点（接口未就绪时用 mock）

`src/api/index.ts` 按环境变量二选一：
- 未设置 `VITE_APPROVALS_API_BASE` → `MockTransport`（`src/api/mockTransport.ts`），数据来自 `src/mocks/seed.ts`。
- 设置后 → `HttpTransport`（`src/api/httpTransport.ts`），按下列契约请求：

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/sales/approvals?tab=pending\|initiated\|processed` | 列表，返回 `{ success, items[], total, server_now }` |
| GET | `/sales/approvals/{id}` | 详情，返回 `{ success, data, server_now }` |
| POST | `/sales/approvals/{id}/approve` | body `{ comment }` |
| POST | `/sales/approvals/{id}/reject` | body `{ comment }` |
| POST | `/sales/approvals/{id}/withdraw` | 提交人撤回 pending 审批 |

**409 契约**：任一接口返回 HTTP 409 且 body 中 `code === "QUOTE_CHANGED_SINCE_SUBMIT"` 时，前端显示「报价已变更，请刷新后重新审阅」并自动重新拉取详情。该判定集中在 `src/api/httpTransport.ts`，mock 侧由 `MockTransport.simulateQuoteChanged(id)` 复现同一路径。

后端对接方需要保证的字段见 `src/types.ts`（`ApprovalItem` / `ApprovalChainStep` / `QuoteDiff` / `LeadFollowUp`）。
金额字段一律为 **整数分**（`*_cents`），让利率为 **万分之几整数**（`discount_bps`，1250 = 12.50%）。

## 3. 页面结构

- 路由 `/sales/approvals` → `src/pages/ApprovalsPage.tsx`
- 三个 Tab：待我审批（带角标数量）、我发起的、已处理
- 列表列：企业名、报价编号/版本、档位、让利率、合同总额、首年金额、提交人、提交时间、已等待时长、状态、操作
- 已等待时长：> 24 小时标橙，> 48 小时标红（严格大于；恰好 24h 正常、恰好 48h 为橙）
- 点击行或「去审批/查看」打开审批详情抽屉：`src/components/ApprovalDrawer.tsx`
  - 报价摘要 → 每行明细（标准月租 → 规则月租 → 成交月租 三段对比）→ 路由说明 → 审批链时间线（含被跳过步骤的原因）→ 与上一版本差异（让利率与成交月租变化）→ 线索最近 3 条跟进
- 操作：同意（意见可选）、驳回（意见不少于 10 字，不足时提交按钮禁用）、我发起的可撤回 pending
- **不提供批量同意**：无选择列、无勾选框、无批量按钮；每张审批必须打开详情后单独操作

## 4. 逐条测试与预期输出

```bash
npm test                 # vitest run（等价于下面一行，但只输出到终端）
node scripts/run-tests.mjs   # 同上，并把 UTF-8 日志写到 evidence/
```

`node scripts/run-tests.mjs` 预期输出（实测）：

```
EXIT=0 testFiles=5 tests=24 passed=24 failed=0 skipped=0 wallClockMs=~31000
```

| 测试文件 | 覆盖 | 用例数 | 预期 |
| --- | --- | --- | --- |
| `tests/ac1-waited-red.test.tsx` | **AC1** 等待 >48h 标红、>24h 标橙、边界（恰好 48h/24h） | 3 | 全 PASS |
| `tests/ac2-reject-min-chars.test.tsx` | **AC2** 驳回意见 <10 字时提交按钮禁用 | 4 | 全 PASS |
| `tests/ac3-no-batch-approve.test.tsx` | **AC3** 页面无批量同意入口 | 4 | 全 PASS |
| `tests/ac4-409-refetch.test.tsx` | **AC4** 409 提示 + 自动重新拉取详情 | 4 | 全 PASS |
| `tests/scope-drawer.test.tsx` | 本单范围：3 个 Tab、九列、抽屉六区块、跳过原因、版本差异、最近 3 条跟进、撤回 | 9 | 全 PASS |

合计 **5 个测试文件 / 24 个用例**。真实运行日志见 `evidence/vitest.log`，机读结果见 `evidence/vitest-report.json` 与 `evidence/test-summary.json`。

## 5. 截图（真实 Chromium 渲染，非伪造）

```bash
node scripts/build-shots.mjs       # 以固定时钟 VITE_APPROVALS_NOW_MS 构建 dist/
python scripts/capture-screenshots.py   # Playwright 起 headless Chromium，1440x900，截图 + 断言
node scripts/emit-ac-states.mjs     # 汇总成 evidence/ac-states.log
```

`capture-screenshots.py` 在截图前会对真实渲染的 DOM 做断言（行数、`data-overdue` 行数、`getComputedStyle` 取到的颜色、抽屉六个区块、409 提示文案与 `data-refetched`），任一项不符即以退出码 1 失败。实测 `captured 7 screenshots, 0 assertion failures`，EXIT=0。

| 文件 | 画面状态 |
| --- | --- |
| `evidence/tab-pending.png` | 「待我审批」Tab：角标 **6**；6 行；最后两行的已等待时长显示为红底红字「2天1小时 超时」「2天13小时 超时」且整行有红色左边框与浅红底；第 3、4 行为橙色「1天6小时 预警」「1天12小时 预警」；其余为普通黑字 |
| `evidence/ac1-wait-over-48h-red.png` | 上表裁切版，聚焦列表，用于看清红/橙单元格 |
| `evidence/tab-initiated.png` | 「我发起的」Tab：3 行，提交人均为当前用户，状态分别为审批中/已同意/已驳回 |
| `evidence/tab-processed.png` | 「已处理」Tab：4 行，状态为已同意/已驳回 |
| `evidence/ac1-detail-drawer.png` | 详情抽屉（Q-2026-0417 v3）：报价摘要、每行明细三段价格对比表、路由说明、审批链时间线（含「大区经理 · 跳过」及黄色跳过原因）、与上一版本差异表（+3.00pp / -¥820.00）、线索最近 3 条跟进；底部有「驳回 / 同意 / 关闭」 |
| `evidence/ac2-reject-disabled.png` | 驳回模式：输入「太贵」(2/10)，「提交驳回」按钮为浅色禁用态 |
| `evidence/ac4-quote-changed.png` | 强制 409 后：抽屉顶部橙色提示「报价已变更，请刷新后重新审阅」，同时详情已重新渲染（`data-refetched=1`） |

同值机读日志：`evidence/ac-states.log`（字段 `AC | 状态项 | 期望值 | 实测值 | 证据文件`），由 `scripts/emit-ac-states.mjs` 从上面两个机读产物生成，无手填值。

## 6. 数据与保密

- 全部数据为虚构：公司名统一以「示例」开头，联系人为虚构姓名。
- 金额为整数分，展示时才格式化为「¥x,xxx.xx」。
- 业务实体字段遵循统一约定：`id / org_id / site_id / created_at / created_by / updated_at / deleted_at`（软删除）。
- 仓库内不含任何平台密钥、令牌或第三方凭据。
