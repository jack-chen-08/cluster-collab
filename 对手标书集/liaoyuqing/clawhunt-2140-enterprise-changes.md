# 企业资料变更确认页（员工工作台）

React + TypeScript + TDesign 实现的「企业资料变更确认」页面，覆盖列表、详情抽屉、逐字段采纳、确认通过 / 全部驳回与权限只读。

所有企业名称、地址、联系人、证照图片均为虚构测试数据，与真实企业或个人无关。

## 技术栈与依赖

| 类别 | 选型 |
| --- | --- |
| 框架 | React 18 + TypeScript 5 |
| 组件库 | TDesign React 1.19（含 tdesign-icons-react） |
| 构建 | Vite 6 |
| 测试 | Vitest 3 + @testing-library/react + jsdom |
| 截图取证 | Playwright（devDependency，仅重拍验收截图时使用） |

运行时无外部服务依赖：接口全部走内存 mock（`src/api/reviewApi.ts`），不发起任何网络请求，不引入向境外发送数据的第三方 SDK。

## 安装与运行

```bash
npm install          # 安装依赖
npm run dev          # 本地开发服务，默认端口 5173
npm run typecheck    # tsc --noEmit 类型检查
npm run test         # vitest run，30 个用例
npm run build        # 类型检查 + 生产构建，产物在 dist/
```

预期输出：`npm run test` 结束时打印 `Test Files 5 passed (5)` 与 `Tests 30 passed (30)`；`npm run build` 打印 `built in ...` 并以退出码 0 结束。

重拍验收截图：`npm run build && npm run evidence`（脚本自带零依赖静态服务器读取 `dist/`，用 Playwright 驱动 Chromium 截四张图，首次需 `npx playwright install chromium`）。

只读态演示：访问页面时追加查询参数 `?role=viewer`，即以「无 `enterprise_change.review` 权限」的员工身份打开，页面与抽屉全部降级为只读。

## 页面能力

| 能力 | 实现位置 |
| --- | --- |
| 状态 Tabs（待确认 / 已通过 / 部分通过 / 已驳回 / 已撤回） | `src/pages/EnterpriseChangesPage.tsx` |
| 企业名称、提交时间筛选 | `src/pages/EnterpriseChangesPage.tsx` + `src/utils/filter.ts` |
| 列表五列：企业简称、提交人、修改字段数、提交时间、状态 | `src/pages/EnterpriseChangesPage.tsx` |
| 详情抽屉逐字段「当前值 / 申请值」对比 | `src/components/ChangeDrawer.tsx` + `src/components/FieldDiff.tsx` |
| 文本按字符高亮、标签绿新增红移除、图片左右并排 | `src/components/FieldDiff.tsx` + `src/utils/diff.ts` |
| 逐字段勾选（默认全选，取消勾选必填原因） | `src/components/ChangeDrawer.tsx` |
| 确认通过携带 accepted_fields | `src/components/ChangeDrawer.tsx` + `src/api/reviewApi.ts` |
| 409 STALE_CHANGE 弹窗与刷新 | `src/components/ChangeDrawer.tsx` |
| 全部驳回 5-200 字校验 | `src/components/ChangeDrawer.tsx` |
| 无权限只读 | `src/api/permissions.ts` |

## 目录结构

```text
src/
  api/reviewApi.ts        内存 mock 接口与 409 语义
  api/permissions.ts      权限点与只读会话
  mock/dataset.ts         虚构变更单数据
  components/FieldDiff.tsx  文本 / 标签 / 图片差异渲染
  components/ChangeDrawer.tsx 详情抽屉与审核表单
  pages/EnterpriseChangesPage.tsx 列表页
  utils/diff.ts           字符级差异与标签差异
  utils/filter.ts         状态、关键字、时间区间筛选
  utils/format.ts         时间与字数工具
  test/fixtures.ts        测试夹具
  test/setup.ts           jsdom 环境补齐
docs/evidence/            四张验收截图
docs/checks/ac-states.log 验收状态与实测值
scripts/capture-evidence.mjs 截图取证脚本
scripts/serve-dist.mjs   零依赖静态服务器（截图脚本用它托管 dist/）
public/assets/            虚构营业执照示例图
```

## 与后端接口的对接点

真实后端就绪后，把 `src/api/reviewApi.ts` 的 `createMockApi()` 换成基于 `fetch` 的实现即可，页面只依赖 `ReviewApi` 这四个方法，签名与「员工确认企业资料变更接口」一致：

| 方法 | 说明 | 关键字段 |
| --- | --- | --- |
| `listChanges(query)` | 列表查询 | `status`、`keyword`、`dateFrom`、`dateTo` |
| `getChange(id)` | 详情 | 返回字段级 `currentText / requestedText`、`currentTags / requestedTags`、`currentImage / requestedImage` |
| `approveChange(id, payload)` | 确认通过 | `accepted_fields: string[]`、`reason: string \| null`、`version` |
| `rejectChange(id, payload)` | 全部驳回 | `reason: string`（5-200 字）、`version` |

错误语义：后端返回 409 且业务码为 `STALE_CHANGE` 时，页面弹窗「企业资料已被其他人修改，请刷新后重新确认」并提供刷新按钮；`version` 与后端不一致即视为过期。

业务表统一字段 `id / org_id / site_id / created_at / created_by / updated_at / deleted_at` 已在 `src/types.ts` 的 `ChangeApplication` 中体现，软删除用 `deleted_at` 为空表示未删除；页面不涉及金额。

## mock 数据说明

- 共 8 条变更单，覆盖五种状态；「云栖禾木」这条样例带有 `concurrent_edit_on_submit` 标记，打开详情后第一次提交会模拟「已被他人改动」，用于复现 409 流程；刷新后版本前进即可正常通过。
- 权限先用 mock：`src/api/permissions.ts` 只有 `enterprise_change.review` 一个权限点，真实环境由 S2-IAM 注入。

## 测试覆盖

| 文件 | 用例数 | 覆盖点 |
| --- | --- | --- |
| `src/utils/diff.test.ts` | 7 | 字符级差异、标签差异、公共前后缀不误标、空值与完全相同的边界 |
| `src/utils/filter.test.ts` | 5 | 状态 / 关键字 / 时间区间筛选与状态计数 |
| `src/components/ChangeDrawer.test.tsx` | 10 | 默认全选与三类差异渲染、取消勾选必填原因（确认按钮不可用）、accepted_fields 与勾选一致、全选时 reason 为 null、409 弹窗与刷新、驳回 5-200 字、只读 |
| `src/components/FieldDiff.test.tsx` | 2 | 图片只有一侧、当前值与申请值完全相同时不高亮 |
| `src/pages/EnterpriseChangesPage.test.tsx` | 6 | 五个 Tabs 与五列、Tab 切换、关键字筛选、打开抽屉、只读页、加载失败 |

## 取证

`docs/evidence/` 下四张真实浏览器截图，由 `scripts/capture-evidence.mjs` 驱动 Chromium 对本地生产构建（`dist/`，经仓库自带静态服务器托管）拍摄：

| 文件 | 画面 |
| --- | --- |
| `ac1-list.png` | 待确认列表：五个状态 Tabs、筛选条、五列表格 |
| `ac1-drawer-diff.png` | 详情抽屉：文本字符级红绿高亮、标签新增绿 / 移除红、图片左右并排 |
| `ac1-reason-required.png` | 取消勾选「资质标签」后原因为空，确认按钮置灰且提示必填 |
| `ac1-conflict-409.png` | 409 冲突弹窗与「刷新」按钮 |

截图脚本无需任何外部服务：Playwright 是普通 devDependency，`npm run build && npm run evidence` 会自行拉起 `scripts/serve-dist.mjs`（读 `dist/`）再重拍四张图；也可用 `EVIDENCE_BASE_URL` 指向已启动的服务复用同一脚本。

`docs/checks/ac-states.log` 以「AC / 状态项 / 期望 / 实测 / 证据文件」五列记录每个验收状态点的实测值。
