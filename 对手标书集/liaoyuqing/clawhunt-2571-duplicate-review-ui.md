# 会员空间平台 · 疑似重复处理弹窗与分配建议卡片（工单 2571）

招商 AI 模块的两个前端界面，全部数据来自本地 mock，可离线运行：

1. **疑似重复处理弹窗**：线索详情页标题旁的「疑似重复 N」徽标 → 打开 TDesign Dialog，左右对比当前线索与候选主体的 6 个登记字段，差异字段高亮；顶部展示 AI relation、置信度与证据，规则精确命中的候选显示「规则命中」而非 AI 标签；底部「申请合并 / 建立关联 / 不是重复 / 稍后处理」四个动作，候选为已签约客户时「申请合并」旁出现「需主管审批」。
2. **分配建议卡片**：复核页（`/workbench/review/:itemId`，`item_type=lead_assign`）展示 AI 推荐前 3 名候选的头像占位、工号、5 项因子贡献值条形图与 AI 理由；主管可单选其一，或展开「手动指定他人」（原因必填）后提交，提交调用复核审批接口（mock）。

## 技术栈

- React 18 + TypeScript 5.8（strict）+ TDesign React 1.19
- Vite 6 构建，Vitest 3 + Testing Library 组件测试（jsdom）
- Playwright（`playwright-core`）驱动本机 Chromium 生成状态截图，静态产物通过请求拦截在内存中提供，不启动本地服务器
- 页面不请求任何外部地址、不引入向境外发送数据的 SDK；示例企业与人员信息均为虚构

## 运行

```bash
npm ci
npm run dev        # 本地开发预览（控制台会打印实际地址）
npm run test       # 组件测试（16 条）
npm run typecheck  # tsc --noEmit，strict
npm run build     # 类型检查 + 生产构建，产物在 dist/
```

生成状态截图（先构建，或让脚本自动构建）：

```bash
npm run build
npm run screenshots
```

截图脚本按 `CF_CHROMIUM` 环境变量查找 Chromium；未设置时自动在 Playwright 的浏览器缓存目录中挑选已安装的 `chromium-*`，找不到则回退到 `playwright-core` 自带解析逻辑。

## 真实测试输出

`npm run test`（完整日志见 [docs/checks/test-run.log](docs/checks/test-run.log)）：

```text
 RUN  v3.2.4

 ✓ tests/duplicate-badge.test.tsx (3 tests) 136ms
 ✓ tests/duplicate-dialog.test.tsx (8 tests) 495ms
 ✓ tests/assign-card.test.tsx (5 tests) 1826ms
   ✓ AssignSuggestionCard > AC2: manual assignment stays disabled until a reason is filled in  683ms
   ✓ AssignSuggestionCard > AC2: submits the manual assignee with the trimmed reason  587ms
   ✓ AssignSuggestionCard > keeps the submit button disabled when the item has no candidates and nobody is picked manually  376ms

 Test Files  3 passed (3)
      Tests  16 passed (16)
   Duration  23.09s (transform 8.03s, setup 1.12s, collect 33.75s, tests 2.46s, environment 2.30s, prepare 346ms)
```

`npm run build`（日志见 [docs/checks/build.log](docs/checks/build.log)）：

```text
> tsc --noEmit -p tsconfig.app.json && vite build
vite v6.3.5 building for production...
✓ 3903 modules transformed.
dist/index.html                   0.42 kB │ gzip:  0.32 kB
dist/assets/index-DS9CbXGM.css   93.16 kB │ gzip: 10.90 kB
dist/assets/index-BqWkehSC.js   285.76 kB │ gzip: 93.31 kB
✓ built in 26.87s
```

`npm run screenshots`（日志见 [docs/checks/ac-states.log](docs/checks/ac-states.log)，机器可读版本 [docs/checks/ac-states.json](docs/checks/ac-states.json)）：

```text
captured 01-duplicates-empty.png (624 ms)
captured 02-duplicates-three.png (748 ms)
captured 03-duplicates-rule-hit.png (1253 ms)
captured 04-duplicates-needs-approval.png (1056 ms)
captured 05-assign-three-candidates.png (1088 ms)
captured 06-assign-manual-reason-required.png (1076 ms)
captured 07-assign-empty.png (949 ms)

wrote docs/checks/ac-states.log and 7 screenshots
```

## 四种状态与截图

| 状态 | 截图 | 画面要点（脚本实测） |
| --- | --- | --- |
| 0 个候选 | [01-duplicates-empty.png](docs/screenshots/01-duplicates-empty.png) | 弹窗显示「暂无疑似重复主体」；申请合并/建立关联/不是重复 均禁用，稍后处理可点；详情页不出现徽标 |
| 3 个候选 | [02-duplicates-three.png](docs/screenshots/02-duplicates-three.png) | 三个候选标签页；当前候选与线索的「负责人、创建时间」两行差异高亮（橙色底 + 「差异」角标）；AI relation 与置信度 94% |
| 规则命中 | [03-duplicates-rule-hit.png](docs/screenshots/03-duplicates-rule-hit.png) | 绿色「规则命中」标签 + 规则说明；同页不出现 AI 标签、不出现置信度；登记名称/官网/创建时间三行差异高亮 |
| 需主管审批 | [04-duplicates-needs-approval.png](docs/screenshots/04-duplicates-needs-approval.png) | 候选为已签约客户，「申请合并」右侧出现「需主管审批」；三个候选标签页；差异 3 项 |
| 分配建议（3 名） | [05-assign-three-candidates.png](docs/screenshots/05-assign-three-candidates.png) | 3 张候选卡：头像占位、工号、5 条因子条形图、AI 理由，默认选中第 1 名 |
| 分配建议（手动指定未填原因） | [06-assign-manual-reason-required.png](docs/screenshots/06-assign-manual-reason-required.png) | 选择「孟迟」后「分配原因 必填」提示出现，提交按钮禁用 |
| 分配建议（0 名） | [07-assign-empty.png](docs/screenshots/07-assign-empty.png) | 「暂无分配建议」空态，仅可手动指定，提交按钮禁用 |

`ac-states.log` 中每条记录都由脚本在渲染后的 DOM 上读取（徽标文案、标签页数量、`data-diff` 逐行取值、规则命中标签、置信度元素是否存在、审批标签、按钮 disabled 状态），不是人工填写。

## 验收条款对照

| AC | 实现 | 证据 |
| --- | --- | --- |
| 1. 4 种状态各有截图，差异字段高亮可见 | `DuplicateDialog` 用 `diffFields()` 归一化比对 6 个字段，差异行加 `data-diff="true"`、`cf-diff__cell--changed`（橙底 + 左侧色条 + 「差异」角标）；4 个场景由 `scripts/capture-screenshots.mjs` 逐屏截取 | 截图 01–04；`ac-states.log` 中 `rows=[...]` 逐字段列出 true/false；组件测试校验 `data-diff` 与「差异 N 项」文案 |
| 2. 手动指定他人且未填原因时提交按钮不可点 | `AssignSuggestionCard`：`reasonMissing = manualMode && reason.trim() === ""`，`canSubmit` 同时要求已选人且原因非空；按钮 `disabled`，并显示「手动指定他人时必须填写原因」 | `tests/assign-card.test.tsx` 的 AC2 用例：选择业务员 → 按钮 disabled；只输入空格 → 仍 disabled；输入原因 → enabled 且提交载荷为 `mode: "manual"`、原因已 trim |
| 3. 规则精确命中的候选不显示 AI 置信度，显示「规则命中」 | `MatchSummary` 按 `matchSource` 分支：`rule` 只渲染「规则命中」标签 + 规则说明，不渲染 AI 标签与置信度节点；`ai` 才渲染 relation 与 `置信度 NN%` | `tests/duplicate-dialog.test.tsx` 的 AC3 用例：断言「规则命中」存在、`confidence-*` 节点为 null、页面不含「置信度」与「AI relation」；切换标签页后同样成立 |

## 目录

```text
src/
  api/mockApi.ts                 三个 mock 接口（重复列表 / 复核项 / 提交审批）
  mocks/fixtures.ts              虚构线索、候选主体、复核项、业务员与 4 个场景
  components/DuplicateBadge.tsx  「疑似重复 N」徽标
  components/DuplicateDialog.tsx 对比弹窗（标签页 / AI 或规则头部 / 差异表 / 四个动作）
  components/AssignSuggestionCard.tsx 分配建议卡片（候选卡 / 因子条形图 / 手动指定 / 提交）
  components/DemoSwitcher.tsx    仅演示用的场景切换条，集成时删除
  pages/LeadDetailPage.tsx       线索详情页 + 徽标 + 弹窗
  pages/ReviewPage.tsx           复核页 /workbench/review/:itemId
  utils/diff.ts                  字段归一化与差异计算
  styles/app.css                 页面与组件样式（TDesign 变量对齐）
tests/                           16 条组件测试
scripts/capture-screenshots.mjs  构建产物 → 无头 Chromium → 截图 + 状态日志
docs/screenshots/                7 张状态截图
docs/checks/                     测试、构建、状态取证日志
```

## mock 接口与集成点

演示页通过 `src/api/mockApi.ts` 取数，函数签名即后端契约，替换实现即可对接：

| 前端函数 | 建议接口 | 说明 |
| --- | --- | --- |
| `listDuplicates(leadId)` | `GET /api/v1/leads/{leadId}/duplicates` | 返回 `{ total, candidates[] }`，`candidates[].matchSource` 为 `rule`/`ai`；`rule` 带 `ruleLabel`，`ai` 带 `relation`、`confidence`、`evidence[]` |
| `getReviewItem(itemId)` | `GET /api/v1/workbench/review/{itemId}` | `item_type=lead_assign`，返回 `candidates[].factors[5]`、`totalScore`、`aiReason` |
| `listSalesAgents()` | `GET /api/v1/sales/agents` | 手动指定他人的下拉候选 |
| `submitReviewDecision(payload)` | `POST /api/v1/workbench/review/{itemId}/decision` | `{ mode: "candidate" | "manual", assigneeId, reason }`，手动模式原因必填 |

对接注意：

- 徽标数量、候选数量、审批标记全部由接口数据驱动，不在前端写死；
- 已签约客户的「需主管审批」只是提示，真正的审批校验必须在服务端做（前端不可信）；
- 接口返回的 `matchSource=rule` 时前端不会兜底计算置信度，缺失即不展示，避免把规则命中误呈现成 AI 结论。

## 设计说明

- **差异判定**（`utils/diff.ts`）：官网忽略协议、`www` 之外的差异不处理、去掉末尾斜杠并小写；信用代码统一大写；创建时间只比日期部分。双方都为空视为一致，不会产生噪音差异。
- **字段对比**：固定 6 行（登记名称、信用代码、官网、行业、负责人、创建时间），左右两栏逐行对齐，差异行整行着色并在字段名后加「差异」，截图中可直接辨认。
- **四个动作**：0 个候选时只有「稍后处理」可用，避免对空候选做合并/关联；「需主管审批」与「申请合并」同一行，位置固定在按钮右侧。
- **因子条形图**：每个候选严格 5 条（行业匹配、区域匹配、资源重合、历史成交、当前负载），条形长度按本组最高因子归一化，右侧标注原始贡献值（满分 1.00），卡片底部注明归一化口径，避免误读为百分比。
- **手动指定**：下拉为原生 `select`（样式对齐 TDesign 表单控件），原因是该控件需要在不依赖浮层的情况下被组件测试稳定驱动；其余交互均使用 TDesign 组件。

## 已知边界

- 仅前端交付：没有接入真实后端，`mockApi.ts` 之外没有网络调用；真实接口的鉴权、分页、错误码需在集成时补齐。
- 弹窗原型中「申请合并 / 建立关联 / 不是重复」只回调 `onAction`，未实现后续流程（合并工单、关联关系落库），需依赖 S3-SALES 的合并与关联接口。
- 复核页未做角色鉴权，任何访问者都能看到卡片；主管权限需由 S2-WB 的框架层拦截。
- 演示页顶部的场景切换条（`DemoSwitcher`）仅用于验收截图，集成时应删除。
- 头像使用姓名首字的圆形占位，未接成员头像服务。
- 未适配移动端与小屏，最小可用宽度按 1280 设计；未做国际化。

## 数据与保密

仓库内所有企业名称、信用代码、人名、工号、评分均为虚构样例，不含任何真实个人信息或企业信息，也不含客户名称与任何密钥；截图同样来自这些虚构数据。
