# 招商工作台首页 · 会员空间平台

招商顾问登录后的默认页 `/sales`：第一行 7 张待办卡片，第二行本月指标，第三行是线索漏斗条形图与今日参观时间线，右上角提供新建线索、写跟进、预约参观三个快捷操作。数据来自 `GET /api/sales/dashboard?scope=self`，接口未就绪时使用仓库内的 mock，可在 mock 与真实接口之间切换。

## 技术栈

- Next.js 14（App Router）+ React 18 + TypeScript 5.7
- **TDesign React 1.19.0**（待办卡片、指标卡片、快捷操作、抽屉/弹窗、时间线、状态标签与列表表格均用 TDesign 组件；`next.config.mjs` 里 `transpilePackages: ["tdesign-react"]` 让服务端与客户端共用同一份 React 运行时）
- Tailwind CSS 3.4（仅做栅格与间距等布局辅助，不引入任何外部 CDN 资源）
- Vitest 2 + Testing Library（jsdom）做组件测试
- Playwright 仅用于本地截图，运行时不加载任何第三方脚本

## 环境要求

- Node.js 20 及以上；本次验证环境 `node -v` 原样输出 `v26.13.1`，`npm -v` 原样输出 `11.20.0`
- npm 10 及以上

## 安装与启动

```bash
export NEXT_TELEMETRY_DISABLED=1   # 关闭 Next.js 官方遥测，构建与运行都不外发数据
npm install
npm run dev        # 开发模式，默认监听 3000
npm run build      # 生产构建
npm start          # 以构建产物启动
```

启动后访问 `/` 会重定向到 `/sales`。

## 命令一览

| 命令 | 作用 |
| --- | --- |
| `npm run dev` | 启动开发服务器 |
| `npm run typecheck` | `tsc --noEmit` 类型检查 |
| `npm run lint` | ESLint（next/core-web-vitals，零告警） |
| `npm run test` | Vitest 组件与单测，一次跑完 |
| `npm run build` | 生产构建 |
| `npm run shots` | 按 1366×768 与 1920×1080 截图到 `docs/screenshots/` |

截图脚本需要开发服务器地址，先把 `npm run dev` 打印出的访问地址赋给环境变量 `SHOT_BASE_URL`，再执行 `npm run shots`。脚本会同时断言 1366×768 下前两行完整可见，不满足时以非零码退出。

## 目录说明

```text
src/
  app/
    layout.tsx                       根布局与全站样式
    page.tsx                         根路径重定向到 /sales
    icon.svg                         站点图标
    sales/page.tsx                   工作台首页（服务端取数，客户端负责自动刷新）
    sales/leads/page.tsx             线索列表，支持 ?follow_up_today / ?will_recycle_soon / ?stage_overdue
    sales/visits/page.tsx            参观列表，支持 ?date=today
    sales/visits/[visitId]/page.tsx  参观详情
    sales/funnel/page.tsx            漏斗看板，支持 ?stage= 定位列并高亮
    sales/approvals/page.tsx         待我审批
    sales/contracts/page.tsx         合同签署，支持 ?expiring=true
    sales/handovers/page.tsx         待交接
    api/sales/dashboard/route.ts     GET /api/sales/dashboard?scope=self
  components/
    layout/AppHeader.tsx             顶部导航与当前用户
    sales/DashboardView.tsx          首页装配、自动刷新与可见性控制
    sales/TaskCardGrid.tsx           7 张待办卡片，数量为 0 时置灰
    sales/MetricCardRow.tsx          本月指标卡片，签约额标注首年金额口径
    sales/FunnelChart.tsx            漏斗横向条形图，点击进入看板对应列
    sales/VisitTimeline.tsx          今日参观时间线，点击打开参观详情
    sales/QuickActions.tsx           新建线索 / 写跟进（先选线索）/ 预约参观
    sales/QueueListView.tsx          列表页共用表格外壳与筛选标签
    sales/ScrollToStage.tsx          漏斗看板定位列
    ui/                              抽屉、弹窗、站内链接等基础件
  lib/
    types.ts                         接口数据类型与参观状态字典
    task-cards.ts                    7 张卡片的标题、说明与跳转地址
    lead-filters.ts                  列表筛选参数的解析与过滤
    format.ts                        金额（分）、时间与数量格式化
    dashboard-service.ts             mock / 真实接口切换与降级
    mock/dashboard-mock.ts           首页 mock 数据
    mock/queues-mock.ts              列表、审批、合同与参观 mock 数据
docs/screenshots/                    1366×768 与 1920×1080 截图
scripts/capture-screenshots.mjs      Playwright 截图与首屏断言
```

## 数据来源与 mock 切换

取数集中在 `src/lib/dashboard-service.ts`：

- 默认使用 mock：不设置环境变量，或 `SALES_DASHBOARD_SOURCE=mock`。
- 使用真实接口：

```bash
SALES_DASHBOARD_SOURCE=api SALES_API_BASE_URL=<后端服务地址> npm run dev
```

Windows PowerShell 用 `$env:SALES_DASHBOARD_SOURCE="api"`、`$env:SALES_API_BASE_URL="..."` 设置后启动。如后端需要鉴权，再设置 `SALES_API_TOKEN`，服务端以 `x-api-key` 请求头发送，密钥只从环境变量读取，不落仓库。

真实接口返回同构 JSON，金额一律以「分」存整数：

```json
{
  "scope": "self",
  "generated_at": "2026-12-10T10:30:00+08:00",
  "tasks": {
    "follow_up_today": 12, "will_recycle_soon": 5, "stage_overdue": 3,
    "visits_today": 4, "pending_approval": 0, "contract_expiring": 2, "handover_pending": 0
  },
  "metrics": {
    "new_leads": 38, "effective_follow_ups": 126, "visits": 17,
    "signed_amount_cents": 486000000, "signed_amount_caliber": "首年金额口径"
  },
  "funnel": [{ "stage": "new", "label": "新线索", "count": 128 }],
  "visits_today": [{
    "id": "VST-20261210-01", "start_time": "2026-12-10T09:30:00+08:00",
    "company": "澜桥智能装备", "status": "checked_in",
    "contact": "行政总监 周敏", "purpose": "二层独立办公区带看", "owner": "招商一组 · 林澈"
  }],
  "lead_options": [{ "id": "LEAD-3107", "company": "澜桥智能装备", "stage": "意向确认" }]
}
```

上游超时或返回结构不完整时，服务端回退到 mock 并把 `meta.degraded` 置为 `true`，页面右上角的数据源标记会显示「本地 mock」。mock 数据全部在 `src/lib/mock/` 下，改数量后页面与截图都随之变化：`pending_approval` 与 `handover_pending` 在初始数据里为 0，用于展示置灰效果。

列表页目前由 `src/lib/mock/queues-mock.ts` 提供行数据，后续接入线索、审批、合同、交接的业务接口时替换这一个文件即可，页面结构不用改。

## 上游地址护栏

本仓库的服务端转发只允许内网目标：`src/lib/upstream-guard.ts` 的 `assertPrivateUpstream` 校验 `SALES_API_BASE_URL`，仅接受 RFC1918（10/8、172.16/12、192.168/16）、回环（127/8、::1、localhost）与 `.internal` / `.local` 内网域名；公网 IP、公网域名、非 http(s) 协议一律拒绝，此时路由不发起任何外呼，直接回退仓库内 mock 并把 `meta.degraded` 置为 `true`。因此即使部署时环境变量被误配成公网地址，也不会把数据发到外部。

## 自动刷新与页面可见性

- 每 5 分钟拉取一次 `/api/sales/dashboard?scope=self`，成功后只更新数据区，不打断当前操作。
- 监听 `visibilitychange`：页面不可见时清除定时器，状态文案变为「自动刷新已暂停（页面不可见）」。
- 重新可见时立即刷新一次，然后重新挂载 5 分钟定时器。
- 同一次刷新未结束前的重复触发会被丢弃，避免并发请求。

## 首屏布局（1366×768）

页面按「顶栏 + 两行卡片 + 第三行左右分栏」排布，卡片高度固定，第三行用 `min-height` 兜底，因此 1366×768 下前两行一定完整可见：

| 区块 | 高度预算 |
| --- | --- |
| 顶栏 | 56px |
| 主内容上内边距 | 20px |
| 页头（标题 24 + 副标题 16） | 40px |
| 区块标题行 | 20px + 8px 间距 |
| 第一行待办卡片 | 96px |
| 行间距 | 16px |
| 指标区块标题行 | 20px + 8px 间距 |
| 第二行指标卡片 | 96px |

合计约 380px；截图脚本在 1366×768 下实测：待办行底部 263px，指标行底部 403px，第三行顶部 403px（第三行内容在 16px 行距之后开始），前两行都落在 768px 视口内，第三行仍余约 349px 可见。7 张卡片等宽铺满一行，1366 宽下每张约 178px，标题、数量与说明三行结构不换行。

## 截图清单

| 文件 | 分辨率 | 字节 |
| --- | --- | --- |
| `docs/screenshots/dashboard-1366x768.png` | 1366×768 | 105,568 |
| `docs/screenshots/dashboard-1920x1080.png` | 1920×1080 | 118,612 |

两张图都是本地启动开发服务器后用 Playwright（本机 Chromium）真实渲染截取，页面无 console 报错。

## 测试

`npm run test` 共 7 个测试文件、23 条用例：

| 文件 | 用例 |
| --- | --- |
| `src/components/sales/__tests__/task-cards.test.tsx` | 7 张卡片顺序；数量为 0 置灰；点击「即将回收」跳转 URL 带 `will_recycle_soon=true` |
| `src/components/sales/__tests__/dashboard-view.test.tsx` | 三行内容渲染与首年金额口径标注；5 分钟自动刷新；页面隐藏停止刷新、恢复可见后立即刷新并重新计时 |
| `src/components/sales/__tests__/funnel-chart.test.tsx` | 条形宽度按最大值等比；点击阶段跳转看板并带 `stage` 锚点 |
| `src/components/sales/__tests__/quick-actions.test.tsx` | 写跟进先弹线索选择再打开抽屉；预约参观抽屉提交后提示 |
| `src/lib/__tests__/lead-filters.test.ts` | 筛选参数解析、非法值忽略、多条件组合与行过滤 |
| `src/lib/__tests__/upstream-guard.test.ts` | 内网地址白名单：接受 RFC1918/回环/`.internal`，拒绝公网 IP、公网域名、区间外 172 地址与非 http(s) 协议 |
| `src/lib/__tests__/dashboard-service.test.ts` | 上游为公网时零外呼并回退 mock；上游为内网时才转发 |

## 验收标准对照

1. 数量为 0 的待办卡片置灰：`TaskCardGrid` 对 0 计数输出 `task-card-zero` 样式与 `data-zero="true"`，截图里「待我审批」「待交接」两张为灰态。
2. 点击「即将回收」跳转 URL 带 `will_recycle_soon=true`：组件测试断言 `router.push` 参数，浏览器实测落到 `/sales/leads?will_recycle_soon=true` 并带「即将回收：是」筛选标签。
3. 页面隐藏停止刷新、恢复可见后恢复：jsdom 下用假定时器与 `visibilitychange` 断言 5 分钟节拍、隐藏期间零请求、恢复后立即请求并重新计时。
4. 1366×768 首屏前两行完整可见：见上表高度预算与截图脚本的布局断言。

## 数据与保密

- 全部企业、联系人、金额均为虚构演示数据，未使用真实个人信息或企业信息，交付物中不出现客户名称。
- 金额以「分」存整数，展示时统一换算；签约额按首年金额口径统计。
- 依赖只有 Next.js、React 与本地构建/测试工具，页面不加载外部字体、埋点或第三方脚本，不向境外发送数据。
- 仓库内不保存任何平台密钥或访问令牌，配置只从环境变量读取。

## 已知边界

- 线索、参观、审批、合同、交接列表只实现筛选入口与只读展示，写操作接口由后续工单接入。
- 写跟进、新建线索、预约参观三个表单只写入页面本地状态并给出提示，不会提交服务端。

