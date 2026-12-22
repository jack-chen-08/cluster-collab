# 活动日历页（会员空间平台 · /events）

React + TypeScript + TDesign 实现的活动日历页，包含月历视图、列表视图与筛选切换；数据由本地 mock 接口提供。

## 技术栈
- React 18 + TypeScript 5
- TDesign React 组件库
- Vite 5 构建，Vitest 2 + Testing Library 测试
- Playwright（devDependency）用于截图取证

## 目录结构
```
src/
  api/mockApi.ts           mock 事件接口（含失败/成功注入）
  components/              Toolbar / MonthCalendar / EventList / EventTags / Skeleton / ErrorRetry
  hooks/useEvents.ts       数据请求 hook（loading/success/error + reload）
  pages/EventsPage.tsx     页面装配、URL 参数同步
  utils/calendar.ts        月历网格、月份加减、日期工具
  utils/capacity.ts        名额状态推导
  utils/initialState.ts    初始视图（宽度优先）与月份解析
  constants.ts, types.ts
tests/                     Vitest 用例（22 个）
scripts/shoot.mjs          Playwright 截图脚本
docs/evidence/             截图
docs/checks/               ac-states.log 与命令日志
```

## 安装与运行
```
npm install
npm run dev        # 开发服务器，打开终端打印的本地地址
npm run build      # tsc --noEmit && vite build
npm run preview    # 预览构建产物
```

## 测试与类型检查
```
npx tsc --noEmit   # 退出码 0
npx vitest run     # 退出码 0，4 个测试文件、22 个用例全部通过
```

## 截图取证
先启动预览服务（`npm run build` 后 `npm run preview`），再把该服务的基址通过环境变量传入截图脚本：
```
BASE_URL=<预览服务地址> node scripts/shoot.mjs
```
脚本会写入 `docs/evidence/*.png` 与 `docs/checks/ac-states.log`。脚本中不固化任何主机地址。

## 功能与验收映射
- 月历视图：7 列网格，周一为每周第一天；某日有活动时最多显示 2 个标题，超出显示「+n 场」；点击日期在网格下方展开当日活动列表。
- 列表视图：按日期分组的卡片，含封面、时间、类型标签（公开 / 会员专享）、名额状态（报名中 / 名额紧张 / 已满 / 已结束）。
- 视图切换写入 URL 参数 `view`（month / list）；月份写入 `month`，筛选写入 `type` / `industry`。
- 宽度小于 576px 时默认列表视图。
- 加载中显示骨架屏，请求失败显示重试按钮，点击重新发起请求。
- 月份翻页到接口允许范围边界（当前月前 2 个月 / 后 3 个月）时禁用对应翻页按钮。

## Mock 接口与对接点
`src/api/mockApi.ts` 导出 `fetchEvents(params)`，返回 `{ month, events, range }`：
- `events[]`：`id, title, date, startTime, endTime, type('public'|'member'), industry, capacity, registered, ended`
- `range`：`{ minMonth, maxMonth }`，供翻页边界禁用。

接入真实后端时，只需用相同签名的 HTTP 实现替换该模块（请求参数 `month`/`type`/`industry`），页面与组件无需改动。失败注入：`window.__eventsMock.setFailOnce(n)` 令接下来 n 次请求失败；URL 参数 `fail=1` 亦可在首屏注入一次失败，便于取证重试流程。

## 说明
- 全部数据为虚构测试数据，不含任何真实企业或个人信息。
- 运行时纯前端本地 mock，不向任何第三方或境外发送数据。
