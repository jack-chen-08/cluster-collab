# 会员空间平台 · 报价单编辑与预览页

招商工作台的报价单编辑页：左侧编辑报价项与逐条核实 AI 假设，右侧实时预览对客文档。金额一律由「服务端」（本仓库用内存 mock 模拟）以整数分计算，前端页面只做格式化，不做金额算术。

## 技术栈

- Vite 6 + React 18 + TypeScript
- TDesign React 1.19（表格、按钮、标签等）
- Vitest 3 + Testing Library + jsdom
- ESLint 9 + 自定义规则 `quote/no-money-arithmetic`
- 截图脚本：本机 Chromium headless（Playwright 自带 chromium 即可）

## 快速开始

```bash
npm install
npm run dev          # http://localhost:5173/?state=drafting
```

演示状态通过查询参数切换，无需登录：

- `http://localhost:5173/?state=drafting`（草稿）
- `http://localhost:5173/?state=pending_review`（待复核）
- `http://localhost:5173/?state=approved`（已审批）
- `http://localhost:5173/?state=rejected`（已驳回）

也可以直接用深链接：`http://localhost:5173/workbench/quotes/Q-2026-0101?state=approved`。

生产构建与本地预览：

```bash
npm run build
npm run preview      # http://localhost:4173/?state=drafting
```

## 自测命令

```bash
npm test                 # 15 个用例：金额格式化 6 个 + 页面交互 9 个
npm run lint             # ESLint 9，页面/组件启用自定义金额只读规则
npm run check:money      # 规则生效性反向对照 + 页面源码扫描，写 docs/checks/money-arithmetic.log
npm run screenshots      # 构建后用本机 Chromium 截 4 种状态，写 docs/checks/ac-states.log
```

截图脚本会优先读取环境变量 `CHROME_PATH`，否则在 `%LOCALAPPDATA%\ms-playwright\chromium-*` 下寻找 `chrome.exe`。

## 验收点与证据

### AC1 金额格式化：`123456` 分 → `1,234.56`，`0` → `0.00`

`src/utils/money.ts` 的 `formatCents()` 全程整数运算：`Math.trunc` 取整、`padStart` 补两位、字符串切片分组千分位，不做浮点除法。

- 用例：`src/utils/money.test.ts`（边界：0、负数、无小数位、超大金额）
- 页面级：`src/pages/QuoteEditorPage.test.tsx` 断言金额单元格文本为 `182,400.00`、`183,676.80` 等，并断言合计单元格内没有 `input`

### AC2 页面组件内无金额算术

- 自定义 ESLint 规则：`eslint-rules/no-money-arithmetic.js`，命中金额字段（`*Cents`、`unitPrice` 等）参与 `+ - * / % **`、复合赋值、自增自减即报错
- 只对 `src/pages/**` 与 `src/components/**` 生效（`eslint.config.js`），金额计算集中在 `src/mocks/calc.ts` 模拟服务端
- `npm run check:money` 做两件事：① 页面/组件 lint 必须为 0；② 对 `lint-fixtures/subtotal-add.tsx` 的反向对照必须报 `quote/no-money-arithmetic`，证明规则不是空转；③ 源码正则扫描 0 命中
- 证据日志：`docs/checks/money-arithmetic.log`

### AC3 有未处理假设时「提交复核」禁用并显示剩余条数

- `QuoteEditorPage` 计算 `unhandled`，按钮文案为「提交复核（N 条待核实）」，`disabled` 同时考虑状态、重算中、忙碌
- 假设可「已核实」勾选或「改写」保存，两种操作都会让剩余条数递减；全部处理后按钮恢复可点
- 提交成功后 mock 返回 `pending_review`，按钮再次禁用
- 用例：`src/pages/QuoteEditorPage.test.tsx` 的「AI 假设逐条核实」三个用例

### AC4 四种状态截图 + 未审批水印

- `npm run screenshots` 用相对路径构建后以 `file://` 打开 `dist/index.html?state=...`，Chromium headless 1600×1200 截图
- 产物：`docs/screenshots/quote-drafting.png`、`quote-pending-review.png`、`quote-approved.png`、`quote-rejected.png`
- 预览区在 `status !== "approved"` 时渲染「草稿·未审批」水印（`QuoteEditorPage.test.tsx` 的「四种状态」用例覆盖）
- 截图记录：`docs/checks/ac-states.log`（含文件尺寸）

## 目录结构

```text
src/
  components/      报价表、状态栏、AI 假设面板、文档预览
  mocks/           内存 mock 接口、金额计算、预览模板、示例数据
  pages/           报价单编辑页
  utils/           金额格式化、状态文案、预览 HTML 白名单清洗
  test/            Vitest setup
eslint-rules/      自定义金额只读规则
lint-fixtures/     故意违规的反向对照样例
scripts/           金额审计、四状态截图
docs/checks/       自测日志
docs/screenshots/  四状态截图
```

## Mock 行为与边界

- 接口为内存实现（`src/mocks/quoteServer.ts`），刷新页面回到示例数据；没有后端、数据库与鉴权
- 金额计算模拟：`小计 = 单价 × 数量 × 租期`，租期 ≥ 12 个月享 95 折，税额 6%；仅用于演示「前端不算金额」
- 数量、租期、起租日期变更后 260ms 防抖调用重算接口，期间显示「重新计算中」；金额以下一次接口返回为准
- 预览为模板函数拼接 HTML（`src/mocks/previewTemplate.ts`），渲染前经 `src/utils/preview.ts` 白名单清洗（标签白名单 + 去属性，script/iframe/svg/on* 一律剔除），测试覆盖 script/onerror 注入；生产环境仍建议服务端模板/PDF 渲染
- 未实现：审批流、权限、批量导入、导出 PDF、并发编辑冲突处理
