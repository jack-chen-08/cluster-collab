# 回款对账 · 人工核对工作台（S4-FIN-013 交付）

会员空间平台财务侧的人工核对工作台：把银行流水逐笔与应收分期对上，支持确认系统建议、手动拆分核销、标记忽略与撤销核销。仓库是可直接运行的前端演示工程（React 18 + TypeScript + TDesign），接口层用 MSW 在浏览器内拦截，数据全部为虚构样例。

## 验收条款对照

| 条款 | 落地位置 |
| --- | --- |
| 截图含筛选、匹配建议、拆分核销 3 个界面状态 | `docs/screenshots/recon-filter.png`、`recon-suggestion.png`、`recon-split.png`（另有 `recon-no-permission.png`） |
| 拆分合计超过流水金额时提交按钮不可用 | `src/lib/allocate.ts` 的 `validateAllocations` + `src/components/SplitAllocationEditor.tsx` 的 `disabled={!check.ok}`；测试 `tests/allocate.test.ts`、`tests/split-allocation-editor.test.tsx`、`tests/reconciliation-page.test.tsx` |
| 撤销核销后分期 received_cents 回滚 | `src/mock/db.ts` 的 `revokeFlow`（按 allocation 记录的 `received_before_fen` 回滚）+ `src/services/reconciliation.ts` 的 `revokeFlow`；测试 `tests/reconciliation-api.test.ts` |
| 非财务角色访问该路由显示无权限页 | `src/components/RoleGate.tsx` + `src/components/NoPermission.tsx`；测试 `tests/reconciliation-page.test.tsx` 断言不渲染筛选/列表且不请求流水接口 |
| 非财务不能靠改 URL 提权 | 角色只来自 mock 会话（`src/mock/session.ts`），7 个财务接口在 `src/mock/handlers.ts` 统一由 `requireFinance()` 返回 403；测试 `tests/reconciliation-api.test.ts` 与 `tests/split-allocation-editor.test.tsx` |

## 技术栈

- React 18.3 + TypeScript 5.6 + Vite 5.4
- TDesign React 1.11（表格、日期区间、下拉、弹窗、进度条）
- React Router 6.30（筛选条件写入查询串，便于回到同一笔流水）
- MSW 2.7（浏览器 Service Worker 拦截 `/api/*`，Node 侧 `setupServer` 供测试复用同一套 handler）
- Vitest 2.1 + Testing Library（jsdom 环境）

## 目录结构

```
src/
  components/           页面组件：筛选、流水表、详情、建议卡、拆分编辑器、忽略/撤销弹窗、权限门
  lib/                  纯函数：金额分/元转换、拆分校验、操作可用性矩阵、查询串解析
  mock/                 MSW handler、内存数据（12 笔流水、8 个分期）、会话与 403 鉴权
  pages/                路由页面组装
  services/             fetch 调用层与类型定义（对接真实后端只改这一层）
tests/                  Vitest 用例（7 个文件 37 个用例）与测试服务端
scripts/screenshots.mjs Playwright 截图脚本
docs/screenshots/       交付截图
docs/checks/            实跑校验输出
```

## 运行

```bash
npm install
npm run dev        # 启动开发服务器，浏览器打开终端打印的地址
npm run build      # 类型检查 + 生产构建 + 生产包 mock 扫描
npm run preview    # 预览构建产物（构建产物不含 mock，需真实接口）
```

默认是未登录访客（无财务权限，只能看到无权限页）。演示/截图时用两种方式给 mock 会话注入角色，都不会改动业务代码：

```powershell
# 方式 A：开发服务器构建期变量（适合手工演示）
$env:VITE_MOCK_ROLE='finance'; npm run dev
# bash/zsh 下等价写法：VITE_MOCK_ROLE=finance npm run dev
```

```js
// 方式 B：Playwright 在页面脚本执行前注入（scripts/screenshots.mjs 即这样做）
window.__MOCK_SESSION__ = { user_id: 'U-9001', name: '陈晓（财务）', roles: ['finance'] };
```

**URL 查询串不再参与权限判断**：`?role=finance` 对页面没有任何作用。真实系统里 `roles` 来自服务端会话（HttpOnly Cookie / SSO），每个财务接口在服务端校验；本仓库的 `requireFinance()` 就是对这一层的 mock，前端 `RoleGate` 只决定渲不渲染。

## 测试与校验

```bash
npm run typecheck  # tsc --noEmit
npm run lint       # eslint .
npm run test       # vitest run，7 个文件 37 个用例
npm run build      # tsc + vite build + verify:bundle
npm run verify:bundle  # 只扫描 dist，检查 mock 标识并删除 dev-only worker
```

当前实跑结果见 `docs/checks/verification.log`：typecheck 0 错误，lint 0 问题，测试 7 文件 37 用例全通过（连跑 3 次统计一致），构建成功。生产包扫描输出见 `docs/checks/prod-bundle.log`。该日志含 `npm ci`、`npm run typecheck`、`npm run lint`、`npx vitest run`、`npm run build`、`node scripts/screenshots.mjs` 的完整命令行与末段真实输出，可离线逐条复算；单独跑某一层用 `npx vitest run tests/split-allocation-editor.test.tsx` 或 `npx vitest run tests/allocate.test.ts`。

## 截图

截图由 Playwright 驱动真实 Chromium 打开开发服务器抓取，不是拼图：

```bash
npm run dev                                  # 终端 A
npm run screenshots                          # 终端 B
```

脚本默认连 `localhost:5173`，可用环境变量 `SCREENSHOT_BASE_URL` 覆盖；找不到浏览器时用 `PLAYWRIGHT_CHROMIUM_PATH` 指定 Chromium 可执行文件。脚本会断言拆分超限时提交按钮确实处于禁用态，再落盘截图。

## 接口契约（mock 与真实后端一致）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/iam/me` | 当前用户与角色（S2-IAM 对接点） |
| GET | `/api/finance/recon/flows` | 流水列表，参数 `status`（可重复）、`date_from`、`date_to`、`amount_min_fen`、`amount_max_fen`、`counterparty`、`page`、`page_size` |
| GET | `/api/finance/recon/flows/:id/suggestions` | 匹配建议，返回 `rule_name`、`score`、`installment` |
| GET | `/api/finance/recon/installments/search` | 按企业/合同号/期次搜索可核销分期，参数 `q` |
| POST | `/api/finance/recon/flows/:id/match` | 确认建议，body `{ installment_id }` |
| POST | `/api/finance/recon/flows/:id/split` | 拆分核销，body `{ allocations: [{ installment_id, amount_fen }], unallocated_fen }` |
| POST | `/api/finance/recon/flows/:id/ignore` | 标记忽略，body `{ reason_code, reason_text }` |
| POST | `/api/finance/recon/flows/:id/revoke` | 撤销核销，body `{ reason }` |

写操作统一返回 `{ flow, installments }`：`flow` 是更新后的流水，`installments` 是被影响的应收分期（撤销时返回回滚后的值），页面据此就地刷新而不必整页重拉。冲突返回 409，body `{ message }`，例如流水已被他人处理、分期已开票不可撤销。非财务会话访问任一 `/api/finance/*` 返回 403 `{ code: 'forbidden', message: '需要财务权限' }`；`/api/iam/me` 本身不拦，供前端判断是否渲染。

金额一律整数分：列表筛选的金额区间在输入后转分再发请求；展示统一走 `src/lib/money.ts`，组件里禁止 `toFixed`（ESLint 本地规则 `local/no-inline-money-format` 兜底）；拆分编辑器输入按元、两位小数，提交时转分，`unallocated_fen` 由前端显式计算，不会自动摊到某一期。

## 对接真实后端

1. 把 `src/services/reconciliation.ts` 里的请求前缀改为网关地址，或保留相对路径 `/api` 由网关转发；
2. 启动时不要加载 mock：`VITE_USE_MOCK=false npm run dev`，MSW 只在开发模式且该变量不为 `false` 时启用；
3. `src/mock/handlers.ts` 里的状态码与错误文案就是后端需要对齐的契约；
4. S2-IAM 未就绪时 `fetchMe` 用 mock 角色；接入后改为读取真实会话，`RoleGate` 的判定字段是 `roles` 是否包含 `finance`，数据范围（org_id/site_id）由后端查询条件注入，前端不自行拼接。

## mock 的作用域

- **仅 DEV**：`src/main.tsx` 只有 `import.meta.env.DEV` 为真时才动态 `import('./mock/browser')`；生产构建里该分支被常量折叠，`src/mock/*`、MSW 与 fixture 都不进入产物。作为第二道防线，`src/mock/session.ts` 的 `bootstrap()` 与 `setMockSession()` 首行都以 `import.meta.env.DEV` 拒绝，生产恒为访客，`window.__MOCK_SESSION__` 只在 DEV 分支被读取。
- **仅本标签页内存**：12 笔流水、8 个分期和建议只存在当前模块实例里，刷新页面即回到初始 fixture；不写 localStorage、Cookie、IndexedDB，也不跨标签页共享。
- **生产包 grep 0 命中**：`npm run verify:bundle` 递归扫描 `dist/assets/**/*.js`，检查 `__MOCK_SESSION__`、`VITE_MOCK_ROLE`、`mockServiceWorker`、`U-GUEST`、`msw`，任一命中退出码 1；若 `public/mockServiceWorker.js` 被复制进 dist 会先删除。`npm run build` 已串联该检查。
- **真实角色来自服务端会话**：`/api/iam/me` 返回的 `roles` 由服务端签发，前端 `RoleGate` 只决定渲不渲染；真实财务接口必须在服务端校验角色。mock 的 403 只是对同一契约的模拟，不能当作生产鉴权。

## 业务口径

- 拆分：每行金额必须大于 0 且不超过该期剩余应收（应收减已收）；金额最多两位小数，6000.123 这类输入直接拒绝而不是四舍五入；各行合计不得大于流水金额；合计小于流水时差额作为未分配余额随请求提交并展示，不做自动摊平。
- 撤销：只有当日核销且分期均未开票才允许撤销；撤销按记录在 allocation 上的核销前金额回滚，流水回到「有建议」状态，未分配余额清零。
- 忽略：原因码必选；选择「非客户收入误转账」时固定提示走线下退回流程；原因说明 5–200 字。
- 权限：非财务角色访问 `/finance/reconciliation` 直接渲染 403 页，不请求流水接口，侧栏也不渲染「回款对账」入口；即使手工构造请求，mock 服务端也会对财务接口返回 403。

## 已知限制

- 演示数据存在内存里，刷新页面即重置；mock 会话默认访客，需按上文注入 finance 才看得到工作台。生产环境不由前端决定角色，登录态与鉴权都在服务端。
- 「当日」判定基于本机时间，跨天演示撤销限制需要调整 mock 数据时间。
- 生产构建不包含 Service Worker 与 mock 数据，`npm run preview` 需要真实后端才能出数据。
- 截图脚本依赖本机已安装的 Chromium；CI 中可用 `npx playwright install chromium` 后指定路径。