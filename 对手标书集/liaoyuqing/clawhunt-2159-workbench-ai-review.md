# 工作台 AI 复核队列（Clawhunt 2159）

会员空间平台工作台中的「AI 复核队列」页面，包含列表页 `/workbench/ai-review` 与详情页 `/workbench/ai-review/:id`。

数据处理链路：S5-GW-028 模型网关生成原稿 → 本页由复核人 / 审批人人工确认 → 仅在系统内生效，不会自动对外发送。

## 一、技术栈

| 关注点 | 选型 |
| --- | --- |
| 视图 | React 18.3.1 + TypeScript 5.9 |
| 组件库 | TDesign React 1.19.0（`tdesign-react` + `tdesign-icons-react`） |
| 构建 | Vite 5.4 |
| 路由 | React Router 6.30 |
| 单元 / 组件测试 | Vitest 2.1 + Testing Library + jsdom |
| 端到端测试 | Playwright 1.55 |

## 二、快速开始

```bash
npm install
cp .env.example .env.local   # 四个 VITE_APP_* 变量全部必填
npm run dev                  # 开发服务
npm run build                # 类型检查 + 生产构建
npm run preview              # 预览构建产物
```

### 配置：只从环境变量读取，缺失即 ConfigError

`src/config/env.ts` 中的 `loadConfig` 不做任何默认值兜底：任意一项缺失或为空白字符串，都会抛出 `ConfigError` 并在页面上直接展示错误（`data-testid="config-error"`）。

| 变量 | 含义 | 示例 |
| --- | --- | --- |
| `VITE_APP_API_BASE_URL` | S5-GW-028 网关接口前缀 | `/api/v1/ai-review` |
| `VITE_APP_CURRENT_USER_ID` | 当前登录用户 id（由 S2-IAM 提供） | `usr-1001` |
| `VITE_APP_DATA_SOURCE` | 数据来源，仅允许 `mock` 或 `api` | `mock` |
| `VITE_APP_REQUEST_TIMEOUT_MS` | 网关请求超时（正整数毫秒） | `15000` |
| `PW_BASE_URL` | E2E 预览服务地址，**仅测试期使用**，必须由运行者提供 | 由运行者按本机端口填写 |

`.env.local` 已在 `.gitignore` 中，不入库。

## 三、目录结构

```text
src/
  api/           AiReviewApi 契约、mock 实现、HTTP 实现
  components/    级别标签、状态标签、顶部固定提示、原稿对比、操作区、意见表单
  config/        环境变量读取与 ConfigError
  domain/        标签页口径、权限矩阵、字段级 diff
  mock/          虚构数据集
  pages/         列表页、详情页
  utils/         展示格式化
  test/          Vitest 环境准备（ResizeObserver / matchMedia 桩）
tests/           单元与组件测试
e2e/             Playwright 端到端用例
docs/checks/     测试输出与截图证据
```

## 四、页面能力

### 4.1 列表页 `/workbench/ai-review`

固定 5 个标签页（`src/domain/tabs.ts` 的 `REVIEW_TABS`，顺序即展示顺序）：

1. 待我复核 —— 状态为待复核，且复核人是我
2. 待我审批 —— 状态为待审批，且审批人是我
3. 我发起的 —— 起草人是我
4. 已生效 —— 已生效（只读）
5. 已退回 / 驳回 —— 已退回与已驳回合并为一个标签页（需求列举 6 个状态，验收要求 5 个标签页，故合并）

表格列：标题（可点击进入详情）、功能、级别标签、状态、起草人、提交时间、距过期天数。

级别标签三色固定：L0 灰（`#8a8a8a`）、L1 蓝（`#0052d9`）、L2 橙（`#d54900`），同时保留 `data-level` 便于断言。

筛选：功能（下拉）+ 级别（单选：全部 / L0 / L1 / L2），两者可叠加，一键重置。

### 4.2 详情页 `/workbench/ai-review/:id`

- 顶部固定提示：`AI 生成内容，确认或批准后仅在系统内生效，不会自动对外发送`（`position: sticky`，滚动时保持可见）。
- 左栏 AI 原稿只读、右栏当前稿可编辑；逐字段做差异比对，变化字段整行高亮并列出「差异路径」。
- 右栏按 schema 渲染表单：`text` / `textarea` / `number` / `select` / `boolean` 各自控件，`json` 类型退化为 JSON 编辑器（语法正确时实时回写，语法错误时只提示不污染当前稿）。
- 操作按钮按「状态 + 角色」渲染：

| 状态 | 复核人 | 审批人 | 起草人 | 可见操作 |
| --- | --- | --- | --- | --- |
| 待复核 | 是 | — | — | 复核通过、退回 |
| 待审批 | — | 是且审批人≠起草人 | — | 批准、驳回 |
| 待审批 | — | 是且审批人=起草人 | — | 仅驳回（不渲染「批准」并提示原因） |
| 待审批 | — | — | 是（且非审批人） | 无可用操作，提示「起草人不能自批，请改派审批人」 |
| 已退回 / 已驳回 | — | — | 是 | 重新提交 |

- 批准按钮的可见性是 AC4 硬约束：`visible = isApprover && !isDrafter && !selfApproval`，即当前用户是起草人时一律不渲染「批准」，不能只靠 `isApprover === false` 偶合隐藏；拦截文案在 `planActions` 的 `approveBlockReason` 中给出。
- 退回、驳回必须填写意见：意见为空或纯空白时提交按钮不可用，提交入口再做一次校验（双保险）。
- 已生效单据右栏只读，保存按钮不可用。

## 五、对接 S5-GW-028

数据访问契约集中在 `src/api/types.ts` 的 `AiReviewApi`，两种实现共用：

| 方法 | HTTP 实现 | 说明 |
| --- | --- | --- |
| `listTasks()` | `GET {apiBaseUrl}/tasks` | 复核单列表 |
| `getTask(id)` | `GET {apiBaseUrl}/tasks/{id}` | 单条详情（404 时返回 null） |
| `saveDraft(id, draft)` | `PATCH {apiBaseUrl}/tasks/{id}/draft` | 保存当前稿 |
| `performAction(id, action, payload)` | `POST {apiBaseUrl}/tasks/{id}/actions` | 动作与意见 |
| `listUsers()` | `GET {apiBaseUrl}/iam/users` | 用户目录（S2-IAM 桩） |

请求头携带 `X-User-Id`（取自 `VITE_APP_CURRENT_USER_ID`），并按 `VITE_APP_REQUEST_TIMEOUT_MS` 做超时中断。

把 `VITE_APP_DATA_SOURCE` 置为 `api` 即切到真实网关；置为 `mock` 时使用 `src/mock/tasks.ts` 的虚构数据，页面顶部会标注「数据来源：内置虚构数据（mock）」。

## 六、测试与证据

```bash
npm test          # Vitest：单元 + 组件测试，共 45 个用例
npm run typecheck # tsc --noEmit
npm run build     # 类型检查 + 生产构建
npm run test:e2e  # Playwright：需先设置 PW_BASE_URL
```

- 单元 / 组件测试不需要 `.env.local`，也不依赖任何 `VITE_APP_*` 环境变量：测试直接渲染页面组件并传入 props，不挂载会调用 `loadConfig(readViteEnv())` 的 `App`；配置用例则把显式构造的 env 对象传给 `loadConfig`（`tests/config.test.ts`）。因此 `npx vitest run` 在未配置环境变量的干净机器上同样全绿。
- `docs/checks/unit-tests.log`：Vitest 全量输出（含每个用例名）。
- `docs/checks/e2e-run.log`：Playwright 全量输出（8 个用例）。
- `docs/checks/*.png`：列表页、已退回 / 驳回标签页、L0 / L1 / L2 详情页、审批人=起草人的截图。

E2E 说明：`playwright.config.ts` 在缺少 `PW_BASE_URL` 时直接抛 `ConfigError`，不提供默认地址；设置 `PW_CHANNEL` 可复用本机已安装的浏览器通道（例如 `msedge`），避免额外下载。

## 七、验收对照

| 验收项 | 实现 | 证据 |
| --- | --- | --- |
| AC1 列表页可见 5 个标签页与 3 种颜色的级别标签 | `ReviewListPage` + `LevelTag` | `docs/checks/list-page.png`；`tests/review-list.test.tsx`；E2E 用例 1 |
| AC2 详情页左右对比、差异高亮、顶部「不会自动对外发送」提示 | `ReviewDetailPage` + `DraftCompare` + `NoticeBanner` | `docs/checks/detail-l2.png`；`tests/review-detail.test.tsx`；E2E 用例 4 |
| AC3 退回、驳回意见为空时无法提交 | `OpinionForm` + `validateOpinion` + mock 接口二次校验 | `tests/opinion-form.test.tsx`；E2E 用例 8 |
| AC4 当前用户为起草人时 L2 详情页不渲染「批准」并提示原因 | `planActions`：`visible = isApprover && !isDrafter && !selfApproval`，起草人分支给出拦截文案 | `docs/checks/detail-l2-self-approval.png`；`tests/review-detail.test.tsx`；E2E 用例 6 |

每个 AC 都配了反向对照用例（填写意见后可提交、审批人≠起草人时「批准」存在、未变化字段不高亮、已退回与驳回确实合并在同一标签页），确保断言不是空转。

## 八、虚构数据声明

`src/mock/tasks.ts` 中的企业名、人名、金额、时间全部为虚构，仅用于演示与测试，不含任何真实企业或个人信息。时间以模块加载时刻为锚点相对生成，保证「距过期天数」始终有正有负。

## 九、已知未覆盖项

1. 仅实现前端与 mock / 契约层，未接入真实 S5-GW-028 网关实例（无可用联调环境），接口联调待网关就绪后按第五节的路径对接。
2. 未实现附件上传、富文本编辑、批量操作与导出。
3. 未实现服务端分页：列表一次取回全部复核单，数据量增大后需要补充分页与虚拟滚动。
4. 权限以 `src/domain/permissions.ts` 的纯函数为准，未接入 S2-IAM 的真实鉴权中间件（当前用户 id 由环境变量注入）。
5. 移动端只做了基础响应式（窄屏下两栏折叠为单栏），未做移动端专项适配。
