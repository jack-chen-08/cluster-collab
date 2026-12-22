# SOP 步骤反馈处理页（/sop/feedback）

会员空间平台 · SOP 工作台 · 模板负责人视角的步骤反馈处理页。按「模板 → 步骤」两级分组列出反馈，支持类型 / 状态 / 模板三个维度的筛选、详情抽屉（反馈内容、提出人、所在实例链接、步骤当时的指引快照）、采纳（可勾选「纳入下个版本」）与不采纳（回复必填），已勾选纳入下个版本的反馈会自动进入模板编辑器发布弹窗的 release_notes 草稿。

当前数据全部来自本地 mock 模块，接口层已独立成适配层，替换真实接口时只改一个文件。

## 技术栈

- React 18 + TypeScript 5.9
- TDesign React（`tdesign-react` 1.19）
- Vite 7（开发与打包）
- Vitest 5 + @testing-library/react（单元/组件测试）
- Playwright 1.65（真实浏览器截图）

## 环境要求

- Node.js 20.19+ 或 22.12+（本项目实测于 Node 26）
- npm 10+
- 首次截图需要 Playwright 的 Chromium（`npx playwright install chromium`，本机已装则可跳过）

## 安装与启动

```bash
npm install
npm run dev        # 开发服务，本机 5173 端口
npm run build      # 生产构建，产物在 dist/
npm run preview    # 预览构建产物
```

打开浏览器访问开发服务地址即可看到列表页；点「模板编辑器 · 发布弹窗」按钮可查看 release_notes 草稿。

## 命令与预期输出

| 命令 | 作用 | 预期输出 |
| --- | --- | --- |
| `npm test` | 跑全部单元/组件测试 | `Test Files  3 passed (3)` / `Tests  8 passed (8)` / EXIT=0 |
| `npm run typecheck` | `tsc --noEmit` 类型检查 | 无诊断输出，EXIT=0 |
| `npm run build` | `vite build` 生产构建 | `✓ built in ...` 并生成 `dist/index.html` 与 `dist/assets/*`，EXIT=0 |
| `node scripts/screenshot.mjs --base <预览服务地址>` | 真实浏览器截图 | 打印三行状态，截图写入 `docs/screenshots/`，EXIT=0 |

本仓库的实测日志见 `docs/evidence/npm-test.log`、`docs/evidence/npm-typecheck.log`、`docs/evidence/npm-build.log`、`docs/evidence/screenshots.log`（每份末尾都记录了真实退出码）。逐条 AC 的状态对照见 `docs/checks/ac-states.log`。

## 目录结构

```
src/
  api/feedbackApi.ts        数据适配层（唯一对接点）
  mock/data.ts              模板、步骤、反馈与指引快照的虚构种子数据
  mock/store.ts             内存态 mock 数据库，resetMockDb() 供测试隔离
  components/FilterBar.tsx  类型 / 状态 / 模板三个筛选器
  components/FeedbackList.tsx   「模板 → 步骤」两级分组列表
  components/FeedbackDrawer.tsx 详情抽屉与采纳 / 不采纳操作
  components/ReleaseDialog.tsx   模板编辑器发布弹窗（release_notes 草稿）
  pages/SopFeedbackPage.tsx      页面装配与状态编排
  lib/labels.ts             类型与状态的文案、主题映射
  test/                     Vitest 用例与 jsdom 环境补丁
docs/
  evidence/                 真实命令日志
  screenshots/              真实截图
  checks/ac-states.log      AC 状态对照
scripts/
  screenshot.mjs            Playwright 截图脚本
  gen-evidence.ps1          一键重跑三条命令并落日志
```

## 业务规则

- **分组**：先按模板（模板定义顺序），再按模板内步骤顺序；空组不显示。
- **筛选**：类型（不清楚 / 不适用 / 有更好做法）、状态（待处理 / 已采纳 / 已不采纳）、模板三项同时生效，默认全选。
- **详情抽屉**：反馈内容、提出人（姓名 + 角色 + 提交时间）、所在实例（实例编号 + 会员名称 + 链接）、步骤当时的指引快照（标题、版本、快照时间、正文）。
- **采纳**：可勾选「纳入下个版本」；不勾选则仅置为已采纳，不进入发布草稿。
- **不采纳**：回复必填。输入框为空或只有空白字符时，提交被拒绝，页面给出错误提示且数据不变。
- **release_notes 草稿**：取该模板下「已采纳 且 勾选纳入下个版本」的反馈，按提交时间正序，每行格式为 `[步骤名] 反馈内容`；目标版本号由当前模板版本自增（v3 → v4）。

## 接口对接点（替换 mock）

页面组件只依赖 `src/api/feedbackApi.ts` 导出的函数，不直接读 mock 数据。接真实后端时改这一个文件即可，组件与测试不需要改动：

| 函数 | 建议接口 | 说明 |
| --- | --- | --- |
| `listFeedback(filter)` | `GET /api/v1/sop/feedback?type=&status=&template_id=` | 返回反馈数组 |
| `groupByTemplate(items, templates)` | 也可改由 `GET /api/v1/sop/templates` 提供模板与步骤结构 | 纯前端分组，保留即可 |
| `acceptFeedback(id, { includeInNextVersion })` | `POST /api/v1/sop/feedback/{id}/accept` | body 含 `include_in_next_version` |
| `rejectFeedback(id, reply)` | `POST /api/v1/sop/feedback/{id}/reject` | body 含 `reply`；后端必须同样校验非空 |
| `getReleaseDraft(templateId)` | `GET /api/v1/sop/templates/{id}/release-draft` | 返回 `release_notes` 行与目标版本 |

后端落地时需要注意的点：

- 反馈表按统一约定含 `id`(UUID)、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`（软删除），本页所有查询带 `deleted_at IS NULL`。
- 不采纳的回复校验必须放在服务端（本页只做前端拦截，防止绕过）。
- 指引快照在反馈提交时固化，后续模板改版不应回溯修改快照内容。
- release_notes 的生成放在服务端，避免多渠道发布时草稿不一致。

## 测试覆盖

`src/test/ac2-reject-requires-reply.test.tsx`
1. 抽屉内不填回复点「不采纳」→ 出现错误提示、状态仍为待处理、reply 仍为空。
2. 适配层对纯空格回复返回 `ok=false` 且不落库。
3. 填写回复后提交 → 状态变为已不采纳并写入回复。

`src/test/ac3-release-notes.test.tsx`
1. 勾选「纳入下个版本」后采纳 → 发布弹窗的 release_notes 含该反馈、行首为 `[资质初审]`、目标版本为 v4、共 2 条。
2. 未勾选时采纳 → release_notes 不含该反馈。

`src/test/filter-list.test.tsx`
1. 模板与步骤两级分组顺序、分组计数。
2. 类型 / 状态 / 模板三个筛选条件单独与组合生效。
3. 界面切换到「不适用」后列表只保留对应用户反馈，计数联动。

## 数据说明

种子数据中的会员企业、人员、实例编号、反馈内容全部为虚构，仅用于演示与测试，不含任何真实企业、个人信息或客户名称。
