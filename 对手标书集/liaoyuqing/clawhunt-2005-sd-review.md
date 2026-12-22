# 供需审核工作台（依据高亮与查重提示）· clawhunt-2005-sd-review

会员空间平台的审核侧页面，对应工单 2005 /【S3-MATCH-011】。路由 `/match/sd/review`。

左侧是待审核队列（类型、标题、发布企业、提交时间、审核时限倒计时，超过 1 个工作日整行转红）；
右侧是单条详情：原始描述里按字段配色高亮 AI 依据片段，AI 抽取值与可编辑字段并排并标注置信度，
下面是候选重复面板（相似度、命中规则、「合并到已有条目 / 不是重复」）、可见范围选择，
底部三个动作「通过并发布 / 驳回 / 要求修改」。

AI 抽取值只是待复核草稿：渲染详情不会写任何标签，只有点「通过并发布」才把（可能是审核员改过的）值组成标签提交。

## 技术栈

- React 18.3.1 + TypeScript 5.6.3 + Vite 5.4.10
- 组件库 **TDesign React 1.19.0**（`tdesign-react` + `tdesign-icons-react`），表格、按钮、对话框、输入、标签、单选组、文本域全部用库组件
- 单元测试 Vitest 2.1.8 + Testing Library（jsdom）
- 截图与浏览器断言 Playwright（`playwright-core` 驱动本机 Chromium）

## 安装

```bash
npm ci
```

首次安装约 3 分钟、211 个包；成功时末行形如 `added 211 packages in 3m`。

## 运行

```bash
npm run dev        # 开发服务器，浏览器打开终端里打印的地址 + /match/sd/review
npm run build      # tsc --noEmit && vite build，产物在 dist/
npm run preview    # 预览构建产物
```

`npm run build` 的预期末行：

```text
dist/index.html                   0.41 kB │ gzip:   0.34 kB
dist/assets/index-*.css         196.88 kB │ gzip:  21.40 kB
dist/assets/index-*.js          663.72 kB │ gzip: 203.85 kB
✓ built in 27.40s
```

（js 体积偏大是 TDesign 全量样式与组件所致，只有 chunk size 警告，不影响构建结果。）

## 测试

```bash
npm run typecheck   # tsc --noEmit，无输出即通过
npm test            # vitest run
```

`npm test` 的预期末行：

```text
 Test Files  7 passed (7)
      Tests  83 passed (83)
```

用例分布：`highlight` 8、`sla` 20、`review` 17、`actions` 10、`fixtures` 6、`tdesign-render` 10、`review-workbench` 12。

## 截图与浏览器断言

```bash
npm run build
npm run shots
```

`npm run shots` 用 Playwright 打开 `dist/` 的构建产物，产出：

- `docs/screenshots/01-queue-overdue.png` —— 待审核列表，两条超时条目整行红色
- `docs/screenshots/02-detail-highlight.png` —— 详情页，原文五色高亮 + 抽取值与可编辑框并排 + 可见范围 + 候选重复
- `docs/screenshots/03-duplicate-panel.png` —— 候选重复面板特写
- `docs/checks/browser-checks.json` —— 同一次运行里的机器可读断言（色值用 `getComputedStyle` 实测）

脚本不连任何常驻服务：页面挂在虚拟主机 `app.local` 名下，`page.route`（Playwright 请求拦截）
把请求直接映射到本地 `dist/` 文件，因此仓库里不出现、也不需要任何本机地址或端口。Chromium 位置按顺序取环境变量 `CLAWHUNT_CHROMIUM`、
Playwright 默认缓存目录里的 `chromium-1255`、`chromium-1248`；都找不到时脚本以退出码 2 提示。

## 目录

```text
src/
  lib/highlight.ts        splitHighlight：按 indexOf 字面切片，字段配色表
  lib/sla.ts              工作时窗口、isOverdue、倒计时文案、队列排序
  lib/review.ts           驳回/修改意见校验、合并请求、通过时组装标签
  lib/actions.ts          四个动作的唯一出口（界面与脚本共用，绕过界面也拦得住）
  api/reviewClient.ts     ReviewApi 接口定义 + 可记录调用的 mock 实现
  components/             HighlightText / FieldEditor / DuplicatePanel / ReviewQueue
  screens/ReviewWorkbench.tsx  页面装配
  mock/fixtures.ts        5 条虚构供需数据与固定基准时刻
tests/                    83 条用例，7 个文件
scripts/screenshot.mjs    Playwright 截图 + 断言
docs/screenshots/         3 张截图
docs/checks/              本 README 各命令的真实日志与机读断言
  typecheck.log            npx tsc --noEmit
  vitest.log               npx vitest run（Test Files 7 passed / Tests 83 passed）
  vite-build.log           npx vite build（3904 modules，built in 27.40s）
  screenshot.log            node scripts/screenshot.mjs（各项断言 + 截图字节数）
  browser-checks.json      同一次截图运行的机读断言（含 getComputedStyle 色值）
  ac-states.log            验收项 → 期望值 → 实测值 → 证据文件 对照表
  negative-control.log     故意改坏实现后用例变红的证据（M1/M2/M3）
```

## 与后端对接（mock 对接点）

接口层只有一处：`src/api/reviewClient.ts` 里的 `ReviewApi`。

```ts
export type ReviewApi = {
  listPending(): Promise<ReviewSubmission[]>;
  getDetail(id: string): Promise<ReviewSubmission>;
  approve(submissionId: string, payload: ApprovePayload): Promise<DecisionAck>;
  reject(submissionId: string, reason: string): Promise<DecisionAck>;
  requestRevision(submissionId: string, comment: string): Promise<DecisionAck>;
  mergeInto(request: MergeRequest): Promise<MergeAck>;
  dismissDuplicate(submissionId: string, candidateId: string): Promise<DecisionAck>;
  setVisibility(submissionId: string, scope: VisibilityScope): Promise<DecisionAck>;
};
```

现在注入的是 `createMockReviewApi(REVIEW_FIXTURES)`；接真后端时写一个同签名的 fetch 实现替换 `src/main.tsx` 里的那一行即可，
页面组件、`lib/` 纯函数与全部用例都不用改。建议的端点与字段：

| 方法 | 建议端点 | 请求体 | 说明 |
|---|---|---|---|
| listPending | GET `/api/v1/sd/submissions?status=pending` | — | 返回待审核条目 |
| getDetail | GET `/api/v1/sd/submissions/{id}` | — | 含 fields[] 与 duplicates[] |
| approve | POST `/api/v1/sd/submissions/{id}/approve` | `{tags:[{key,value}], visibility}` | 通过后才写标签 |
| reject | POST `/api/v1/sd/submissions/{id}/reject` | `{reason}` | reason 非空 |
| requestRevision | POST `/api/v1/sd/submissions/{id}/request-revision` | `{comment}` | comment 非空 |
| mergeInto | POST `/api/v1/sd/submissions/{id}/merge` | `{targetId, rules, similarity}` | **targetId 是候选条目 id，不是当前条目** |
| dismissDuplicate | POST `/api/v1/sd/submissions/{id}/duplicates/{candidateId}/dismiss` | — | 不是重复 |
| setVisibility | PATCH `/api/v1/sd/submissions/{id}/visibility` | `{scope}` | org_only / platform / invited |

后端实现时按【统一技术约定】：业务表带 `id(UUID)`、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`；
金额一律以「分」存整数（前端展示同时给出元与分）；配置与密钥只从环境变量读取。

## 依赖工单

工作台外壳（导航、登录态、统一页头）来自 S2-WB，本仓库不实现，页面以独立根节点渲染；
接入外壳时把 `<ReviewWorkbench api now />` 挂到 `/match/sd/review` 路由即可。

## 数据说明

`src/mock/fixtures.ts` 的 5 条数据全部虚构：企业名以「示例甲…戊」开头，没有任何真实联系人、电话、地址或企业名称；
金额随附「分」的等价写法；提交时间是固定字面量，配合 `FIXED_NOW` 让截图与用例可复现。

## 证据怎么读

`docs/checks/ac-states.log` 是验收对照表（Tab 分隔）：每一行给出 AC、状态项、期望值、实测值、证据文件。
`docs/checks/negative-control.log` 记录了三处「故意改坏实现」的负向对照：分别改坏空白规整、超时阈值、合并目标，
对应的用例立刻变红（改坏空白规整红 10 条、改坏超时阈值红 6 条、把 target_id 写成自身红 6 条），还原后 83 条全绿，
说明这些用例不是空跑。三张截图的画面事实与 `browser-checks.json` 里的数值一一对应。
