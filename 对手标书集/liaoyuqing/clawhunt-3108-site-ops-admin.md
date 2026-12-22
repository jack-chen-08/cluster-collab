# 官网管理 · 参观预约运营台

员工工作台「官网管理」模块的可运行实现：参观排班、预约名单、同步异常三个页签共用一套 mock 数据与接口契约，可直接替换为真实后端。

- 演示日：2026-12-14（周一），mock 当前时间：2026-12-10 20:30
- 排班种子覆盖 2026-12-07 至 2026-12-31 的周一至周六，每天 3 个时段
- 全部访客、企业、电话均为虚构数据，姓名与手机号在界面上始终打码

## 功能

### 1. 参观排班（周视图）

- 7 列周视图，每列展示当天各时段的开放状态、容量与余量；余量 = 容量 − 已确认预约，按周切换（上一周 / 下一周）。
- 顶部统计条展示开放时段数、已确认预约数、已关闭时段数，以及最近一次操作的消息提示。
- 「批量生成时段」弹窗：日期范围、生效星期多选（周一至周日）、可增删的时段模板行（开始 / 结束 / 容量）、节假日多选，实时预览将生成的时段数。生成时跳过已存在时段与命中的节假日。
- 「关闭时段」必须填写原因；时段存在已确认预约时，确认框显示「将取消 n 个预约并短信通知访客。」，关闭后这些预约置为已取消。已关闭时段可重新开放。

### 2. 预约名单

- 列：预约编号、到访时间、访客（打码）、公司、人数、目的、状态、来源、操作。
- 按到访日期与状态（全部 / 已确认 / 已到访 / 未到 / 已取消）筛选。
- 行内「标记到访」「标记未到」，操作后状态列即时更新。
- 「导出当日名单」需二次确认，确认后提示导出条数与文件名，导出内容中的姓名与手机号保持打码。

### 3. 同步异常

- 列出写入招商线索池失败的记录：编号、来源、最后错误、重试次数、最后尝试时间。
- 支持单条「重试」与勾选后「批量重试」，结果以消息条提示（提交 / 成功 / 失败条数），重试成功后该记录从队列移除。
- 组织不可写的记录重试后仍保留在队列中，重试次数累加。

## 技术栈

| 类别 | 选型 | 版本 |
| --- | --- | --- |
| 框架 | Next.js（App Router） | 14.2.15 |
| UI 运行时 | React / React DOM | 18.3.1 |
| 语言 | TypeScript | 5.7.2 |
| 组件库 | TDesign React | 1.19.0 |
| 样式 | Tailwind CSS（仅布局与间距） | 3.4.17 |
| 单元测试 | Vitest + Testing Library + jsdom | 2.1.8 / 16.1.0 / 25.0.1 |
| 截图 | Playwright（仅本地截图，不参与 CI） | 1.65.1 |

`next.config.mjs` 中配置 `transpilePackages: ["tdesign-react"]`，TDesign 样式在根布局统一引入。

## 目录结构

```text
src/
  app/
    layout.tsx                 根布局，引入 TDesign 与全局样式
    page.tsx                   首页，重定向到 /site-ops
    globals.css                Tailwind 三层与 TDesign 品牌变量
    site-ops/page.tsx          工作台页面入口
    api/site-ops/              4 个 Route Handler，形态与真实后端一致
      slots/route.ts           GET 周排班
      bookings/route.ts        GET 当日预约
      sync-exceptions/route.ts GET 同步异常队列
      sync-exceptions/[id]/retry/route.ts  POST 单条重试
  components/
    layout/WorkbenchHeader.tsx 工作台头部
    site-ops/SiteOpsConsole.tsx      三页签容器，可注入 api
    site-ops/ScheduleWeekView.tsx    排班周视图
    site-ops/BatchGenerateDialog.tsx 批量生成弹窗
    site-ops/CloseSlotDialog.tsx     关闭时段确认框
    site-ops/BookingListTab.tsx      预约名单
    site-ops/SyncExceptionsTab.tsx   同步异常
  lib/
    types.ts                   领域类型
    format.ts                  打码、日期与星期工具
    api/site-ops-mock.ts       SiteOpsApi 契约与内存 mock 实现
    mock/site-ops-seed.ts      种子数据与演示时间基准
    __tests__/                 工具与 mock 的单元测试
  components/site-ops/__tests__/ 组件交互测试（含三条验收用例）
scripts/capture-screenshots.mjs   Playwright 截图脚本
docs/checks/                      五份真实命令日志
docs/screenshots/                 四张 1366×768 截图
```

`src` 下共 25 个源文件（19 个生产文件 + 6 个测试文件）。

## 安装与启动

要求 Node.js >= 20（本机实测 v26.13.1），包管理器使用 npm。

```bash
npm install
npm run dev        # 开发模式，监听 3108 端口
npm run build      # 生产构建
npm start          # 启动生产构建，监听 3108 端口
```

启动后用浏览器打开终端打印的本地地址即可，默认端口为 3108。

## 命令表

| 命令 | 作用 | 对应日志 |
| --- | --- | --- |
| `npm install` | 安装依赖 | — |
| `npm run dev` | 本地开发（端口 3108） | — |
| `npm run build` | 生产构建 | `docs/checks/build.log` |
| `npm start` | 运行生产构建（端口 3108） | — |
| `npm run typecheck` | `tsc --noEmit` 类型检查 | `docs/checks/typecheck.log` |
| `npm run lint` | ESLint，`--max-warnings=0` | `docs/checks/eslint.log` |
| `npm test` | Vitest 全量测试 | `docs/checks/vitest.log` |
| `npm run shots` | Playwright 截四张图到 `docs/screenshots/` | `docs/checks/shots.log` |

截图前需先启动服务（`npm run dev` 或 `npm start`）；脚本默认连接 3108 端口，也可用环境变量 `SHOT_BASE_URL` 指向其他地址。首次截图需 `npx playwright install chromium`。

## Mock 与真实接口对接点

组件依赖 `SiteOpsApi` 接口（`src/lib/api/site-ops-mock.ts`），默认注入 `siteOpsApi` 单例：

| 方法 | 说明 |
| --- | --- |
| `listSlots(weekStart)` | 读取一周的时段与已确认预约数 |
| `closeSlot(slotId, reason)` | 关闭时段，返回被取消的预约数 |
| `reopenSlot(slotId)` | 重新开放时段 |
| `generateSlots(input)` | 按日期范围、星期、模板、节假日批量生成 |
| `listBookings(date, status)` | 按日期与状态读取预约 |
| `markBooking(bookingNo, status)` | 标记到访 / 未到 |
| `exportDailyBookings(date)` | 导出当日名单（返回条数与文件名） |
| `listSyncExceptions()` | 读取同步异常队列 |
| `retrySyncException(id)` | 重试单条，返回成功与否 |

同一批数据也通过 Next Route Handlers 暴露，替换后端时可保留路径与方法：

- `GET /api/site-ops/slots?week=2026-12-14`
- `GET /api/site-ops/bookings?date=2026-12-14&status=confirmed`
- `GET /api/site-ops/sync-exceptions`
- `POST /api/site-ops/sync-exceptions/SYNC-20261210-091/retry`

对接真实接口有两种方式：

1. 新建一个实现 `SiteOpsApi` 的模块（内部用 `fetch` 调真实后端），替换 `SiteOpsConsole` / `ScheduleWeekView` 的 `api` 属性默认值；
2. 保留现有组件，把 `src/app/api/site-ops/**/route.ts` 的处理逻辑改为转发真实后端，并用真实数据替换 `src/lib/mock/site-ops-seed.ts`。

真实实现只需遵守接口契约与返回结构，组件与测试无需改动。

## 业务规则

- 姓名打码：保留首字与末字，中间用 `*` 替代；单字姓名显示为 `*`。
- 手机号打码：保留前 3 位与后 4 位，中间固定 4 个 `*`。
- 余量：`capacity - confirmed`，余量小于等于 1 时以琥珀色提示。
- 关闭时段：原因必填，未填写时「确认关闭」按钮不可用；存在已确认预约时必须展示「将取消 n 个预约并短信通知访客」。
- 批量生成：日期范围与星期取交集，命中节假日的日期跳过，已存在的时段计入跳过数。
- 同步重试：每次重试累加 `retryCount` 并刷新「最后尝试时间」，成功后从队列移除，失败保留。

## 三条验收标准的复现方式

### AC1 关闭含已确认预约的时段，确认框给出取消数量

1. 打开 `/site-ops`，在周视图找到 2026-12-14 的 09:30–11:00 时段（显示「已确认 2 个预约」）。
2. 点击「关闭时段」，确认框应出现「将取消 2 个预约并短信通知访客。」。
3. 原因留空时「确认关闭」不可用；填写原因后可关闭，关闭后顶部提示取消数量并发送短信。

对应用例：`src/components/site-ops/__tests__/schedule-close-slot.test.tsx` → 「关闭含 2 个已确认预约的时段时，确认框显示将取消 2 个预约并短信通知访客」。

### AC2 预约名单中访客姓名与手机号均为打码形态

1. 切换到「预约名单」页签，日期选 2026-12-14。
2. 访客列显示「张*明 / 138****0001」等打码值，页面任何位置都不出现明文手机号。

对应用例：`src/components/site-ops/__tests__/booking-list.test.tsx` → 「列表中的访客姓名与手机号均为打码形态，页面不出现明文手机号」。

### AC3 勾选三条同步异常批量重试，重试请求恰好三次

1. 切换到「同步异常」页签，勾选 SYNC-20261210-091、SYNC-20261210-093、SYNC-20261210-095。
2. 点击「批量重试」，消息条提示「提交 3 条，成功 3 条，失败 0 条」。
3. mock 仅收到这 3 次重试调用，参数分别为上述三个编号。

对应用例：`src/components/site-ops/__tests__/sync-exceptions.test.tsx` → 「勾选 3 条异常并批量重试后，mock 恰好收到 3 次重试请求且参数为这三个编号」。

## 测试清单

`npm test` 共 6 个测试文件、15 个用例，全部通过（日志见 `docs/checks/vitest.log`）。

| 文件 | 用例数 | 覆盖点 |
| --- | --- | --- |
| `src/lib/__tests__/format.test.ts` | 3 | 姓名打码、手机号打码、ISO 星期与周区间 |
| `src/lib/__tests__/site-ops-mock.test.ts` | 3 | 关闭时取消预约计数、按星期与节假日生成、重试计数与失败保留 |
| `src/components/site-ops/__tests__/schedule-close-slot.test.tsx` | 2 | AC1 确认文案与原因必填、无预约时不出现取消提醒 |
| `src/components/site-ops/__tests__/booking-list.test.tsx` | 3 | AC2 打码与无明文手机号、标记到访、导出二次确认 |
| `src/components/site-ops/__tests__/sync-exceptions.test.tsx` | 2 | AC3 批量重试三次且参数正确、单条重试消息 |
| `src/components/site-ops/__tests__/batch-generate-dialog.test.tsx` | 2 | 日期范围 / 星期 / 模板增删 / 节假日、勾选周六后透传 |

## 截图清单

均为 1366×768、PNG，由 `npm run shots` 真实生成，脚本内带断言（7 列周视图、确认数量文案、7 个星期复选框、名单 4 行且无明文手机号、异常 5 行且批量按钮初始禁用）。

| 文件 | 字节数 | 内容 |
| --- | --- | --- |
| `docs/screenshots/01-visit-schedule-week.png` | 92491 | 参观排班周视图（含已确认预约数与已关闭时段） |
| `docs/screenshots/02-batch-generate-dialog.png` | 87654 | 批量生成时段弹窗 |
| `docs/screenshots/03-booking-roster.png` | 72497 | 预约名单（访客打码） |
| `docs/screenshots/04-sync-exceptions.png` | 63567 | 同步异常队列 |

## 校验日志

`docs/checks/` 下五份日志均为真实命令输出，首行记录命令，第二行记录退出码：

| 日志 | 命令 | 退出码 |
| --- | --- | --- |
| `typecheck.log` | `npx tsc --noEmit` | 0 |
| `eslint.log` | `npx eslint . --ext .ts,.tsx --max-warnings=0` | 0 |
| `vitest.log` | `npx vitest run` | 0 |
| `build.log` | `npm run build` | 0 |
| `shots.log` | `npm run shots` | 0 |

## 已知边界

- 数据全部驻留内存：刷新页面或重启进程后回到种子数据，批量生成、关闭时段、标记到访、重试都不会持久化。
- 导出为 mock 行为，返回文件名与条数并弹出提示，不生成真实下载文件。
- 短信通知为界面提示，不接入短信网关，也不产生真实发送记录。
- 节假日为演示用固定选项，未接入节假日服务或调休规则。
- 仅实现周视图，没有月视图与排班模板管理页；无登录、权限与多租户隔离，头部为演示账号展示。
- 时间基准固定为 2026-12-10 20:30、演示日 2026-12-14，便于稳定复现，与真实时钟无关。
- Playwright 仅用于本地截图，不参与构建与测试；截图依赖本机 Chromium，脚本会在 Playwright 默认浏览器缺失时自动扫描本机 ms-playwright 缓存。
