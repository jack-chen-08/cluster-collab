# 工作台「我的待办」页（SOP 工作台 · /sop/todos）

会员空间平台 SOP 引擎与工作台模块的工作台页面：四个页签、两种分组、待办卡片状态与操作。
技术栈 React 19 + TypeScript 5.7 + TDesign React 1.19 + Vite 8，数据接 **mock**（接口未就绪）。

- 运行环境：Node 20 及以上（实测 Node 26.13.1）、npm 10 及以上（实测 11.20.0）
- 不需要数据库、后端服务或任何账号；不联网、不引入向境外发送数据的 SDK
- 所有业务数据为虚构数据，仓库内不含任何真实企业或个人信息

## 快速开始

```bash
npm install          # 安装依赖
npm run dev          # 本地开发预览（Vite 开发服务器）
npm test             # 单元测试（vitest，50 个用例）
npm run typecheck    # TypeScript 类型检查
npm run build        # 类型检查 + 生产构建，产物在 dist/
npm run screenshots   # 构建 + 生成 7 张验收截图与 AC 取证日志
```

预期输出：

| 命令 | 预期 |
| --- | --- |
| `npm test` | `Test Files 2 passed (2)` / `Tests 50 passed (50)`，退出码 0 |
| `npm run typecheck` | 无输出，退出码 0 |
| `npm run build` | 生成 `dist/index.html` 与 `dist/assets/*`，退出码 0 |
| `npm run screenshots` | 生成 `docs/screenshots/*.png` 与 `docs/checks/ac-states.log`，末行 `截图齐全：7 张`，退出码 0 |

实测记录见 [`docs/checks/test-run.log`](docs/checks/test-run.log)（`npm test` 的完整输出）、
[`docs/checks/ac-states.log`](docs/checks/ac-states.log)（AC 逐项状态取证）。

> 截图脚本用 `playwright-core` 驱动本机已安装的 Chromium，通过 `CHROMIUM_PATH` 或
> `PLAYWRIGHT_BROWSERS_PATH` 定位浏览器，再把构建产物内联成单文件、以 `file://` 打开截图，
> 因此**不需要启动任何本地服务**。若机器上没有 Chromium，`npm test` 与 `npm run build` 不受影响。

## 目录结构

```
src/
  App.tsx                      演示入口：把 mock 数据与冻结时间注入页面
  main.tsx                     React 挂载点
  styles/todo.css              页面排版与逾期态配色
  sop/todos/
    types.ts                   领域模型与常量（页签、分组方式、升级级别）
    time.ts                    站点时区的日界/周界与格式化（不依赖宿主 TZ）
    todoLogic.ts               页签过滤、角标计数、两种分组、倒计时（纯函数）
    todoLogic.test.ts          逻辑单测 38 个
    mockTodos.ts               12 条虚构待办 + 冻结的「当前时间」
    TodoCard.tsx               单条待办卡片
    TodoGroupList.tsx          分组列表
    TodoPage.tsx               页面装配：页签、角标、分组切换、空态、卡片操作
    TodoPage.test.tsx          页面行为单测 12 个
scripts/
  inline-build.mjs             把 dist 构建产物内联成 dist/standalone.html（供截图）
  screenshots.mjs              截图 + AC 状态取证（写 docs/checks/ac-states.log）
docs/
  screenshots/                 7 张验收截图
  checks/                      测试日志与 AC 状态取证日志
```

## 页面行为

### 页签与角标

四个页签，每个页签右侧带数量角标（`Tabs` + `Badge`）：

| 页签 | 归属条件（站点时区，半开区间） |
| --- | --- |
| 今天到期 | `now <= dueAt < 次日 00:00` |
| 已逾期 | `dueAt < now` |
| 本周 | `次日 00:00 <= dueAt < 下周一 00:00` |
| 全部 | 所有未完成待办（含逾期） |

三个时间窗两两互斥；本周窗口只到本周末，所以「本周之外」的待办只出现在「全部」里。
角标恒等式：`今天 + 已逾期 + 本周 + 本周之外 = 全部`，由单测守护。

已完成的待办（`status='done'`）不进入任何页签，也不计入角标。

### 两种分组方式

用 `Radio.Group`（button 风格）在「按截止时间 / 按业务对象」间切换：

- **按截止时间**（`groupByDue`）：固定分桶顺序为 已逾期 → 今天 → 明天 → 具体日期（`YYYY-MM-DD 周X`），组内按截止时间升序。
- **按业务对象**（`groupByObject`）：同一 `objectId` 的待办归为一组，组标题为业务对象名；组顺序按组内最早截止时间升序，其次按对象名、`objectId` 兜底，保证全序稳定。

两种分组只是切分维度不同，总条数一致（有单测断言）。

### 待办卡片

卡片字段：模板名（`templateName`）、步骤名（`stepName`）、步骤序号（第 N/M 步）、业务对象类型标签 + 对象名、截止时间（`MM-DD HH:mm 周X`）、倒计时、升级级别标识（L1/L2/L3）、被委托标识（`被委托 · 委托人`）、进行中标识。

倒计时粒度：≥ 1 天显示「N 天 M 小时」，≥ 1 小时显示「N 小时 M 分」，否则「N 分」，不足 1 分钟显示「不足 1 分钟」。

**逾期态**：`dueAt < now` 时
- 倒计时文案变为「逾期 N 天 M 小时」；
- 卡片加 `t-todo-card--overdue` 类（浅红底 `#fff1f0` + 红边 `#f7c3bf`）；
- 步骤名与倒计时文字变红 `#d54941`；
- 同时输出 `data-overdue="true"`，供自动化断言与 CDP 取色复核。

### 卡片操作

- **开始**：把待办置为「进行中」，按钮变灰显示「已开始」，卡片出现「进行中」标识。已进行中/已完成的待办不可重复开始。
- **打开执行页**：弹出执行页入口，显示目标路由 `/sop/todos/{todoId}/execute`。执行页由 SOP 执行工单提供，本单只交付入口，演示环境用弹窗代替真实跳转（见下文「对接点」）。

### 空态

数据为空时显示空态卡片，主文案按页签区分；「今天到期」为需求指定的 **「今天没有待办」**。
页面右上角有一个「空态演示」开关，可在有数据/空数据之间来回切换，便于验收与截图。

## 与后端 / 上游工单的对接点

本单依赖 S2-WB（工作台前端框架），接口未就绪，全部数据走 mock。真实接入时的改动面被刻意收敛到三处：

1. **数据来源**：`src/App.tsx` 目前直接把 `MOCK_ITEMS` 传给 `<TodoPage todos={...} now={...} />`。
   改为调用工作台接口（建议 `GET /api/v1/sop/todos?scope=mine`）后把返回的数组传入即可；
   字段映射见 `src/sop/todos/types.ts` 的 `TodoItem`。
2. **当前时间**：`now` 由外层注入（mock 用冻结时间 `FIXED_NOW_ISO`）。接入后改用服务端时间，
   避免客户端时钟漂移造成「今天/本周」归属抖动；页面内部不使用 `Date.now()`。
3. **卡片操作**：`onStart` 在页面内做乐观更新。接入后改为先调
   `POST /api/v1/sop/todos/{id}/start`，失败时回滚；`onOpen` 改为路由跳转到执行页，
   执行页由 SOP 执行工单（`/sop/todos/:id/execute`）提供。

统一约定遵守情况：时间字段为 ISO-8601 含时区偏移字符串；`id` 为 UUID 字符串；`org_id`/`site_id` 已在 `TodoItem` 上预留（`orgId`/`siteId`）；本单无金额字段；无配置与密钥，因此不涉及环境变量。

## 时区处理

「今天」和「本周」是站点本地日历概念。实现没有用 `Date#getHours()` 等宿主本地方法，
而是把时间戳投影到站点时区（默认 `Asia/Shanghai`，偏移 +480 分钟）后做日历运算：

- `startOfSiteDay` / `startOfNextSiteDay`：站点当天/次日 00:00
- `startOfSiteWeek` / `startOfNextSiteWeek`：站点本周一 / 下周一 00:00（周一为一周之始）
- `siteDayIndex`：站点日历日序号，用于「同一天」判断

因此测试与截图在任何机器时区下结果一致。若站点跨时区，把 `SITE_TZ_OFFSET_MINUTES` 或调用处传入的偏移换成该站点的偏移即可（当前实现按固定偏移处理，不含夏令时规则，见「已知边界」）。

## 测试

```bash
npm test
```

覆盖范围：

| 文件 | 用例数 | 覆盖 |
| --- | --- | --- |
| `src/sop/todos/todoLogic.test.ts` | 38 | 时区日界/周界、页签过滤与边界、角标恒等式、两种分组、倒计时、排序比较器 |
| `src/sop/todos/TodoPage.test.tsx` | 12 | 四页签与角标、逾期标红与逾期文案、卡片字段、开始/打开执行页、空态与空态开关 |

关键边界用例：`dueAt == now` 算今天而非逾期；次日 00:00 整点归入本周；下周一 00:00 落到本周窗口之外；同名不同 `objectId` 的对象不会被误合并；已完成待办不进任何页签。

## 验收证据

| AC | 证据 |
| --- | --- |
| AC1 四个页签与空态各有截图 | `docs/screenshots/tab-today.png`、`tab-overdue.png`、`tab-week.png`、`tab-all.png`、`empty-today.png`；状态取证见 `docs/checks/ac-states.log` |
| AC2 逾期卡片标红并显示逾期时长 | `docs/screenshots/tab-overdue.png`；`ac-states.log` 中 AC2 行给出倒计时文案、`getComputedStyle` 实测颜色 `rgb(213, 73, 65)`、卡片类名命中 |
| AC3 两种分组逻辑有单元测试 | `src/sop/todos/todoLogic.test.ts` 的「按截止时间分组」8 个用例与「按业务对象分组」8 个用例；截图 `group-by-due.png`、`group-by-object.png` |

## 已知边界

1. **接口是 mock**：没有真实后端，分页、搜索、筛选（按升级级别/委托人）、轮询刷新均未实现——不在本单范围。数据量固定在 12 条，用于覆盖四页签与两种分组的组合。
2. **当前时间是注入的冻结值**：演示与截图固定在 `2026-11-25T09:30:00+08:00`，好处是截图与测试可复现；接入后必须换成服务端时间。
3. **时区按固定偏移**：实现支持传入偏移量，但未实现 IANA 时区数据库查表，因此不含夏令时切换规则（客户站点在国内，无夏令时）。
4. **周起始日为周一**：按国内习惯；若客户要求周日起始，改 `startOfSiteWeek` 中的 `(dayOfWeek + 6) % 7` 一处即可，相关单测需同步。
5. **执行页是入口不是实现**：`打开执行页` 只交付跳转目标与路由约定，执行表单由 SOP 执行工单实现；演示环境用弹窗展示目标路由。
6. **「开始」是乐观更新**：仅在内存中改状态，刷新页面会回到 mock 初始状态（`刷新数据` 按钮同理）。
7. **未做「全部」页签的分页/虚拟滚动**：12 条数据不需要；真实数据量大时需要补，属后续工单。
8. **无障碍**：卡片带 `aria-label`，页签与按钮由 TDesign 提供键盘可达性；未做完整的读屏走查。

## 许可

本仓库为交付物，未附开源许可，默认保留所有权利。
