# 会员空间平台 · 工作台每周情报简报（期次列表 / 预览编辑审批页）

工单：**ClawHunt #2242【S5-INTEL-029】会员空间平台 · 工作台：每周情报简报预览、编辑与审批页**

两个页面：

- `/workbench/intel/briefs` —— 期次列表（期号、周起止、条目数、状态、审批人）
- `/workbench/intel/briefs/{id}` —— 预览编辑页（分节条目卡片、员工版 / 对外版切换、拖拽排序、移出、侧栏加入、审批与导出）

技术栈按工单统一约定：**React 18 + TypeScript + TDesign**；测试用 **vitest + @testing-library/react**；
接口全部走 **MSW mock**，**全部离线可跑**，不连数据库、不需要密钥、不引入向境外发送数据的第三方 SDK。

## 1. 快速开始

```bash
npm ci            # 安装依赖（需要 lockfile，已提交）
npm run dev       # 本地开发，默认 5173 端口
npm run build     # 产出 dist/
npm run preview   # 预览 dist/
```

打开 `/workbench/intel/briefs` 即可。页面启动时会拉起 MSW Service Worker（`public/mockServiceWorker.js`），
所有 `/api/intel/briefs*` 请求都在浏览器内被 mock 拦截。

### 角色与状态切换（调试用 URL 参数）

| 参数 | 取值 | 说明 |
| --- | --- | --- |
| `as` | `staff` / `supervisor` | 当前账号角色 |
| `status` | `draft` / `in_review` / `approved` / `rejected` / `published` | 当前期次状态 |
| `audience` | `staff` / `public` | 预览口径（员工版 / 对外版） |

例：对外版预览 `http://<本机开发地址>:5173/workbench/intel/briefs/brf-2242-001?audience=public`（开发服务器默认监听 5173 端口）。

## 2. 验证命令

```bash
npx vitest run          # 单元测试（8 个测试文件 / 20 条用例）
npx tsc --noEmit        # 类型检查
npm run build           # 生产构建
npm run check:no-send   # 反向校验：源码中不存在任何「直接向会员发送」的入口
npm run screenshots     # 生成截图与录屏（需要先 npm run build）
```

实测输出见 `docs/checks/`：`npm-test.log`、`tsc.log`、`build.log`、`no-send.log`、`screenshots.log`。

## 3. 验收标准逐条对照

| AC | 做法 | 证据 |
| --- | --- | --- |
| 1 切换到对外版后不显示匹配会员 | `AudienceSwitch` 只改前端渲染口径；`visibleSections()` 在对外版过滤 `audience_staff_only` 条目并清空 `matched_member` | 截图 `docs/screenshots/02-public-audience.png`（对照 `02a-staff-audience.png`）；单测 `src/pages/workbench/intel/briefs/__tests__/ac1-public-audience.test.tsx` |
| 2 已过期条目不可从侧栏加入 | 侧栏按 `computeCountdown()` 判定过期，过期项渲染 `disabled` + `aria-disabled` + `data-expired="true"`，点击直接 return | 单测 `src/pages/workbench/intel/briefs/__tests__/ac2-expired-not-addable.test.tsx`；截图 `docs/screenshots/03-expired-sidebar.png` |
| 3 非主管账号看不到通过 / 驳回按钮 | `BriefToolbar` 按 `canApprove(role, status)` 决定是否**渲染**（不是 disabled），员工账号下 DOM 中根本没有这两个按钮 | 单测 `src/pages/workbench/intel/briefs/__tests__/ac3-role-permissions.test.tsx`；截图 `04-staff-toolbar.png` / `05-supervisor-toolbar.png` |
| 4 拖拽调整顺序并保存后，刷新页面顺序保持 | `@dnd-kit` 拖拽 → 本地 state 更新并标脏 → 「保存」`PUT /api/intel/briefs/{id}` 提交分节 `item_ids` 顺序 → mock 落盘 → 刷新重新拉取 | 录屏 `docs/recordings/ac4-drag-reorder.webm`；单测 `src/pages/workbench/intel/briefs/__tests__/ac4-drag-order-persist.test.tsx`；截图 `06-after-reload-order.png` |

## 4. 页面与交互说明

### 4.1 期次列表 `/workbench/intel/briefs`

- 列：期号、周起止、条目数、状态（`draft` 草稿 / `in_review` 审批中 / `approved` 已通过 / `rejected` 已驳回 / `published` 已发布）、审批人（无则 `—`）。
- 筛选：关键词（期号或审批人）、状态多选；默认按周起止倒序，每页 20 条。
- 行点击进入详情页。

### 4.2 预览编辑页 `/workbench/intel/briefs/{id}`

**员工版 / 对外版切换**（`AudienceSwitch`）

- 员工版：显示条目卡片底部的「匹配会员」区块（企业名 / 会员等级 / 对接人），并显示 `audience_staff_only` 的仅员工条目（mock 里 `itm-004` 与独占「内部备忘」节的 `itm-010`）。
- 对外版：**隐藏全部匹配会员区块**，**隐藏仅员工条目**，并把条目被摘光的节整节收掉（不留只剩标题的空壳分节；员工版保留空节，便于往里拖条目），页面顶部出现只读提示「当前为对外版预览，会员信息已隐藏」。
- 口径写入 URL query（`?audience=public`），刷新与分享都保持。

**分节与条目卡片**（`BriefSection` + `BriefItemCard`）

- 标题（两行省略）、来源名 + 来源类型徽标、摘要（点击展开）、标签、截止倒计时。
- 倒计时口径（`src/lib/countdown.ts`）：按 **Asia/Shanghai 当日 0 点** 计算剩余天数。剩余 **≤ 7 天标橙**（`剩 n 天`），**已过期标红**（`已过期`）且不可加入，剩余 > 7 天为灰字。
- 匹配会员区块仅在员工版渲染。

**拖拽排序 / 移出 / 加入**

- 拖拽：`@dnd-kit/core` + `@dnd-kit/sortable`，`PointerSensor` 设 `activationConstraint: { distance: 4 }` 避免误触点击；支持跨节拖拽。
- 键盘可达的等价入口：每张卡片有「上移 / 下移」按钮，与拖拽共用 `shiftItem` / `moveItem` 同一套纯函数，保证两种入口结果一致（这也是 AC4 单测可测的原因）。
- 移出条目：打开 `MoveOutDialog`，**原因必填（≥10 字，实时计数）**，未达字数时确认按钮 `disabled`；提交后条目从当前节移除。
- 侧栏「本周可收录」：按分节分组，顶部有「仅看未过期」开关；已加入的条目置为「已加入」并禁用，避免重复加入。

**顶部操作与权限**（`BriefToolbar`）

| 按钮 | 员工 | 主管 | 状态约束 |
| --- | --- | --- | --- |
| 保存 | ✅ | ✅ | 任意状态 |
| 提交审批 | ✅ | ✅ | 仅 `draft` / `rejected` 可用，其余 `disabled` |
| 通过 | ❌ 不渲染 | ✅ 仅 `in_review` | 非主管账号 **DOM 中不存在该按钮** |
| 驳回 | ❌ 不渲染 | ✅ 仅 `in_review` | 驳回意见必填 ≥10 字 |
| 导出 Markdown | ✅ | ✅ | 任意状态 |
| 导出 PDF | ✅ | ✅ | 任意状态（浏览器打印 + `@media print` 样式） |
| 标记已发布 | ✅ | ✅ | **仅 `approved` 可用**，其余 `disabled` |

> **本页面不提供任何直接向会员发送的按钮。** `npm run check:no-send` 会在源码级反向校验这一点（扫描 36 个源文件，命中「发送会员 / 群发 / sendToMember / publish-to-members」等词即退出码 1）。

## 5. 接口契约（本期由 MSW mock 实现）

| 方法 | 路径 | 请求体 | 响应 |
| --- | --- | --- | --- |
| GET | `/api/intel/briefs` | query: `status`（逗号分隔）、`keyword`、`week_from`、`week_to` | `{ items: BriefListItem[], total }` |
| GET | `/api/intel/briefs/{id}` | — | `BriefDetail` |
| PUT | `/api/intel/briefs/{id}` | `{ sections: [{ id, item_ids: string[] }] }` | `BriefDetail` |
| POST | `/api/intel/briefs/{id}/submit` | — | `BriefDetail` |
| POST | `/api/intel/briefs/{id}/approve` | — | `BriefDetail` |
| POST | `/api/intel/briefs/{id}/reject` | `{ comment }`（≥10 字，否则 422） | `BriefDetail` |
| POST | `/api/intel/briefs/{id}/publish-mark` | —（非 `approved` 返回 409） | `BriefDetail` |
| POST | `/api/intel/briefs/{id}/items/{itemId}/move-out` | `{ reason }`（≥10 字，否则 422） | `BriefDetail` |
| POST | `/api/intel/briefs/{id}/items/{itemId}/add` | `{ section_id }`（过期条目返回 409） | `BriefDetail` |

**对接点说明**（对接真实后端时需要替换的部分）：

1. `src/services/intelBriefs.ts` —— 只需把 `requestJson` 的 base URL 指向真实后端；路径与请求体已按上表约定。
2. `src/mocks/handlers.ts` —— 生产环境删除 `src/mocks/browser.ts` 的 MSW 启动即可，页面组件无需改动。
3. 鉴权 / 权限 —— 当前角色由 `mockState.role` 提供，接真实后端时改为从登录态 / 权限接口读取（`GET /api/iam/me/permissions` 一类的接口）。
4. 倒计时口径（Asia/Shanghai 当日 0 点）与「≤7 天标橙、过期标红」的阈值集中在 `src/lib/countdown.ts`，改一处即可。

## 6. 目录结构

```
src/
├─ app/                      路由与全局 Provider
├─ components/intel/         AudienceSwitch / BriefSection / BriefItemCard /
│                            AvailableSidebar / BriefToolbar / MoveOutDialog / RejectDialog
├─ lib/                      countdown / audience / permissions / briefOrder / briefExport
├─ mocks/                    fixtures（虚构数据）/ handlers（MSW）/ state / persist
├─ pages/workbench/intel/briefs/
│   ├─ index.tsx             期次列表页
│   ├─ [id].tsx              预览编辑页
│   └─ __tests__/            5 组测试（含 AC1–AC4 逐条用例）
├─ schemas/intel-brief.ts    数据契约
├─ services/intelBriefs.ts   接口封装
└─ styles/global.css         全局样式 + @media print
scripts/
├─ screenshots.mjs           Playwright 截图 / 录屏生成
├─ static-server.mjs         静态服务器（供 Playwright 访问 dist）
└─ check-no-send.mjs         反向校验：不存在直接向会员发送的入口
docs/
├─ screenshots/              7 张 PNG + index.json
├─ recordings/               1 段 webm 录屏
└─ checks/                   真实命令输出日志
```

## 7. 数据与合规

- 全部数据为**虚构**：企业名统一以「虚构企业·」开头，人物统一为「对接人 A / 虚构主管·邱敏」，不含任何真实个人信息或企业信息。
- 倒计时基准日取**运行当日 0 点**（Asia/Shanghai）；单元测试用固定参考日 2026-12-07，保证断言可复现。
- 不连数据库、不读环境变量中的密钥、不引入任何向境外发送数据的第三方 SDK；所有依赖均为前端构建与测试所需。

## 8. 已知限制

- 本单为**前端单**，后端为 mock；接入真实后端时按第 5 节的「对接点说明」替换即可。
- PDF 导出使用浏览器打印（`window.print()` + `@media print` 样式），需要用户在打印对话框中选择「另存为 PDF」；未引入 pdf 库以避免额外体积与外部依赖。
- 拖拽的键盘等价入口（「上移 / 下移」按钮）是刻意补充的无障碍增强，AC4 单测走的是这条等价链路；真实鼠标拖拽由 Playwright 录屏覆盖。
- mock 端用 `sessionStorage`（`src/mocks/persist.ts`）保存已保存的顺序以模拟「刷新后保持」：同一标签页内刷新保留，关标签页/换标签页/换浏览器上下文即回到初始数据，避免多人共用浏览器时串味。接真实后端后由后端持久化。
