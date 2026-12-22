# 参观预约日历与签到 · 到访结果登记（sales/visits）

会员空间平台销售工作台的参观预约页：周/日两种日历视图、五种预约状态的区分样式、新建预约抽屉（线索只列本人名下、时段冲突在抽屉内提示且不落库）、预约详情抽屉（签到 / 标记完成 / 改期 / 取消），以及标记完成后弹出的到访结果登记（意向等级、意向工位数、意向入驻月份、顾虑标签、到访小结不少于 20 字）。

界面按 TDesign 设计语言实现（品牌色 #0052D9、8px 圆角、浅灰分割线、告警条样式），组件库依赖 `tdesign-react` 只用于标签与提示条，日历块与抽屉保持同一套状态色表。

## 技术栈

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| react / react-dom | 18.3.1 | 页面渲染 |
| typescript | 5.6.3 | 类型检查（`tsc --noEmit`） |
| vite | 5.4.8 | 开发服务器与打包 |
| @fullcalendar/core · timegrid · interaction · react | 6.1.15 | 周/日时间网格（MIT） |
| dayjs | 1.11.x | 时间计算与展示 |
| tdesign-react | 1.10.3 | 状态标签、演示提示条 |
| vitest + jsdom | 2.1.3 / 25.0.1 | 单元与组件测试 |
| @testing-library/react / user-event | 16.0.1 / 14.5.2 | 组件交互断言 |
| playwright-core | 1.65.2 | 截图取证（复用本机 Chromium 内核浏览器） |

## 目录

```
src/
  api/visitsApi.ts          接口层：8 个方法 + 内存 mock 实现（含 409 冲突与校验）
  api/leads.ts              线索数据层：fetchMyLeads(ownerId) 先按归属过滤再匹配关键字
  components/
    VisitEventContent.tsx   日历块：五态配色、删除线、compact 小尺寸排布
    StatusLegend.tsx        图例：五态文案 + 出现条数
    NewVisitDrawer.tsx      新建预约抽屉：线索搜索、时段、时长、接待人、空间多选、冲突提示
    VisitDetailDrawer.tsx   详情抽屉：签到 / 标记完成 / 改期 / 取消（原因必填）
    VisitResultForm.tsx     到访结果登记：意向等级、工位数、入驻月份、顾虑标签、小结校验
  pages/sales/visits/       /sales/visits 页面：周/日切换、主管筛选、深链还原
  mocks/visits.ts           虚构数据：18 条一周预约、10 条线索、8 个空间单元
  statusStyle.ts            五种状态的颜色与线型集中表
  calendarAdapter.ts        预约 → 日历事件、空白点击吸附到 30 分钟刻度
  utils/week.ts             周一/区间/格式化
  __tests__/                AC1–AC4 组件测试 + 适配器与详情操作测试
scripts/capture-shots.mjs   Playwright 截图与状态日志
docs/screens/               周视图、日视图、冲突提示、小结校验截图
docs/checks/                测试日志、AC 状态日志、AC 证据索引
```

## 安装与运行

```bash
npm install          # 安装依赖（Node 18+，实测 Node 26.13.1 / npm 11.20.0）
npm run dev          # 开发服务器，默认 5193 端口
npm run build        # tsc --noEmit 类型检查 + vite 打包到 dist/
npm run preview      # 预览打包产物
npm test             # 一次性跑完全部用例（32 条）
npm run test:watch   # 监听模式
```

页面入口：`/sales/visits`（`src/pages/sales/visits/index.tsx`）。深链参数便于复核与截图：

| 参数 | 作用 | 示例 |
| --- | --- | --- |
| `view` | `week`（默认）/ `day` | `?view=day` |
| `role` | `advisor`（默认，只看本人日程）/ `supervisor`（看团队并可按接待人筛选） | `?role=supervisor` |
| `at` | 打开新建抽屉并预填开始时刻（ISO 字符串） | `?at=2026-12-07T02:00:00.000Z` |
| `lead` | 预选线索 | `?lead=L-2026-0101` |
| `visit` | 打开某条预约的详情抽屉；`first` 取第一条已到访预约 | `?visit=first` |
| `result` | 配合 `visit` 直接打开到访结果登记 | `?visit=first&result=1` |

## 截图取证

```bash
npm run build
npm run shots        # 需要 Chromium 内核浏览器；可用 SHOT_CHROME 指定可执行文件
```

脚本会临时起一个静态服务（监听 0.0.0.0，访问地址由 `os.networkInterfaces()` 在运行时探测），依次产出：

- `docs/screens/week.png`：主管视角周视图，18 条预约，五种状态齐全
- `docs/screens/day.png`：日视图
- `docs/screens/conflict.png`：新建抽屉提交撞时段后的抽屉内提示
- `docs/screens/summary-validation.png`：小结 12/20、提交按钮禁用、提示还需 8 字
- `docs/screens/result-form.png`：小结补到 22 字后的可提交状态

同时把每项实测值写进 `docs/checks/ac-states.log`（列：AC | 状态项 | 期望值 | 实测值 | 证据文件）。

## 五种预约状态

| 状态码 | 中文 | 底色 | 文字色 | 边框 | 其他 |
| --- | --- | --- | --- | --- | --- |
| `scheduled` | 待确认 | `#EAF1FF` | `#1D4ED8` | `#2563EB` 实线 | 左侧蓝点 |
| `checked_in` | 已到访 | `#E6F7F0` | `#047857` | `#059669` 实线 | 左侧绿点 |
| `completed` | 已完成 | `#F1F2F4` | `#6B7280` | `#9CA3AF` | 灰底灰字、无删除线 |
| `no_show` | 未到访 | `#FDECEC` | `#B91C1C` | `#DC2626` 实线 | 红底红字、无删除线 |
| `cancelled` | 已取消 | `#F7F8FA` | `#9CA3AF` | `#D1D5DB` 虚线 | 删除线 + 透明度 0.7 |

需求正文里的五个状态码与上表一一对应：`scheduled` 即「待确认/已确认」这一档（提交后等待客户确认），`checked_in` 为签到后的「已到访」，`completed` 为登记完成的「已完成」，`no_show` 为「未到访」，`cancelled` 为「已取消」。

## 关键交互口径

- 线索下拉：过滤前移到数据层 `src/api/leads.ts` 的 `fetchMyLeads(ownerId)`，按归属过滤后才返回；组件与网络响应都拿不到他人 lead id，搜同事线索得到空态「未找到本人名下线索」。
- 时段冲突：接口层 `findConflicts` 按「同一接待人」或「同一空间单元」且时间相交判定（忽略已取消、已完成），冲突时抛 `SlotConflictError`（对应 HTTP 409 SLOT_CONFLICT）。抽屉捕获后在顶部黄色提示条列出冲突企业名与时段，保留已填内容、不自动重发，预约不落库。
- 空白处点击新建：时间吸附到 30 分钟刻度（向下取整），并夹在 09:00–20:30 营业时段内。
- 到访小结：`countChars(text.trim())` 统一按 Unicode 码点计字符（emoji 记 1 个，10 个 emoji 不会因码元翻倍而误判达标），不足 20 字提交按钮禁用并提示还需几字；服务端 `submitResult` 复用同一函数二次校验。
- 取消预约：原因必填（不少于 2 字），已取消的预约不能再签到或改期。

## 接口约定（当前为 mock，可原样替换）

| 方法 | 说明 |
| --- | --- |
| `listVisits(range, hostId?)` | 按周/日区间与接待人过滤 |
| `getVisit(id)` | 单条详情 |
| `createVisit(input)` | 新建，冲突抛 `SlotConflictError` |
| `checkIn(id)` | 签到 |
| `cancel(id, reason)` | 取消（原因必填） |
| `reschedule(input)` | 改期（重走冲突校验） |
| `submitResult(input)` | 结果登记（小结 ≥ 20 字） |
| `fetchMyLeads(ownerId, keyword?)` / `searchLeads({ keyword, ownerId })` | 线索查询：过滤在数据层完成（`src/api/leads.ts`），响应里不含他人线索；`listSpaces()` 返回 mock 的 8 个空间单元 |

`src/api/visitsApi.ts` 的 `createMockApi(seed)` 返回内存实现，页面用的是导出的单例 `api`；接真实后端时只需替换该模块的 8 个方法实现，组件无需改动。

## 测试

```
src/__tests__/ac1-status-styles.test.tsx   6 条  五态样式、图例、事件映射
src/__tests__/ac2-conflict.test.tsx        3 条  409 抽屉内提示、不重试、表单校验
src/__tests__/ac3-summary.test.tsx         7 条  20 字门槛、trim、emoji 码点计数、禁用态
src/__tests__/ac4-leads.test.tsx           6 条  数据层 ownerId 过滤、只列本人线索、空态
src/__tests__/ac5-detail-actions.test.tsx  5 条  签到、取消原因、改期冲突、标记完成
src/__tests__/ac6-calendar-adapter.test.ts 5 条  吸附刻度、营业时段、时长换算
```

最近一次运行见 `docs/checks/test.log`：6 个文件、32 条用例全部通过。

## 已知边界

- 数据全部为虚构 mock，刷新即按「本周周一」重新生成，不落数据库。
- 房态接口未就绪，空间单元为 mock 的 8 个单元；房态实时占用与展示冲突不做判定。
- 未做登录态与权限拦截，主管/顾问视角由页面开关切换（对应 `?role=`）。
- 拖拽改期未接入（改期走详情抽屉表单），日历仅保留点击交互。
