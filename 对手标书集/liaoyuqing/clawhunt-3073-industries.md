# 会员空间平台 · 产业方向统计页（/industries）

按产业方向展示会员企业占比、数量与近 12 个月增长：环形图 + 横向条形图 + 折线图，
**每张图表下方都有一张数字完全一致的数据表**，供屏幕阅读器读取，也作为图表加载失败时的兜底。
页面静态生成，`revalidate = 86400`（24 小时后台再验证一次）。

## 技术栈

- Next.js 15（App Router，静态生成 + ISR）、React 19、TypeScript（strict）
- TDesign React 1.19（Card / Tag / Skeleton）
- ECharts 5.6，**按需引入**（`echarts/core` + 饼图/条形图/折线图 + 网格/提示/图例 + Canvas 渲染器），随应用本地打包
- Vitest 3 + Testing Library（jsdom）、Playwright 1.61（仅用于截图取证，不参与运行时）

## 起步

```bash
npm install
npm run dev          # 开发服务器，端口 3073
npm run typecheck    # tsc --noEmit
npm run test         # vitest run
npm run build        # 生产构建，构建日志里 /industries 会标为 ISR（1h）
npm run start        # 生产服务器，端口 3073
npm run shots        # 先构建，再由脚本自起服务，用 Playwright 生成 docs/evidence 下的截图
```

## 路由

| 路由 | 说明 |
| --- | --- |
| `/industries` | 正式页面，mock 快照有数据 |
| `/industries/empty` | 同一页面组件的无数据分支（mock 返回 null），用于验收「统计数据更新中」并留存截图；`noindex`，上架前可整体删除该目录 |
| `/api/industries` | mock 接口端点，返回 `{ code, message, data }`，静态生成 |

## 数据结构与 mock 对接点

页面只依赖 `lib/industries-api.ts` 一个入口：`fetchIndustries()` 返回 `IndustriesPayload | null`。
接真实后端时，把这个函数换成对 `GET /v1/industries` 的请求即可，页面、图表、数据表都不用改。

```ts
interface IndustriesPayload {
  orgId: string;            // 组织 id
  siteId: string;           // 站点 id
  snapshotDate: string;     // 快照日期 YYYY-MM-DD
  caliberNote: string;      // 口径说明，页面底部原样展示
  totalMembers: number;     // 会员企业总数 = 各方向之和
  industries: Array<{       // 按企业数降序
    id: string;
    name: string;           // 产业方向
    memberCount: number;    // 会员企业数（家）
    sharePct: number;       // 占比（%），两位小数，合计 100.00
    colorToken: string;     // 设计令牌配色键 industry-1..6
  }>;
  trend: Array<{            // 近 12 个月
    month: string;          // YYYY-MM
    newMembers: number;     // 当月新增
    totalMembers: number;   // 月末累计
  }>;
}
```

契约由 `assertPayload()` 校验：企业数之和 = 总数、占比 = 企业数/总数、方向按降序、
趋势 12 个月且累计数逐月自洽、末月累计 = 总数。字段不自洽时构建期直接抛错，不会把错数画进图里。

mock 数据在 `mock/industries.json`，全部为虚构的产业方向与计数，不含任何真实企业或个人。

## 图表与数据表的一致性

- `lib/chart-options.ts` 是纯函数，输入同一份 mock，输出 ECharts option；
- 三张数据表用同一份数据渲染，测试逐行比对单元格文本与 mock 字段；
- 图表 `animation: false`，截图与测试都稳定；
- 图表 `role="img"` + `aria-label` 概述，`aria-describedby` 指向下方数据表。

## 配色与设计令牌

`lib/tokens.ts` 是唯一来源，服务端渲染成 CSS 变量注入 `:root`，页面样式与图表配色都从这里取。
六个产业方向配色按环形图扇区顺序排列，**相邻扇区（含首尾相接）对比度均 ≥ 3:1**，
由 `tests/contrast.test.ts` 按 WCAG 2.1 相对亮度公式逐对验证。

## 外部资源边界

- 页面源码中没有任何 `http(s)` 外链（`tests/static-assets.test.ts` 扫描 `app/ components/ lib/ mock/`）；
- 不引入远程字体、远程图片、CDN 脚本、埋点或上报 SDK；
- 运行时只需访问本站自身，`docs/evidence/network-requests.json` 记录了页面加载的全部请求与唯一 Host。

## 证据文件

| 文件 | 内容 |
| --- | --- |
| `docs/evidence/01-industries-desktop.png` | 有数据桌面版（1440 宽，含三图三表与口径页脚） |
| `docs/evidence/02-industries-empty.png` | 无数据分支「统计数据更新中」 |
| `docs/evidence/03-industries-mobile.png` | 移动端 390×844 |
| `docs/evidence/04-network-same-origin.png` | 页面 + Playwright 捕获的请求清单（取证叠加层） |
| `docs/evidence/network-requests.json` | 原始请求清单与 Host 集合 |
| `docs/checks/ac-states.log` | AC / 状态项 / 期望 / 实测 / 证据文件 |

## 已知限制

- 数据全部来自 mock，没有真实后端与真实会员数据；
- 单个方向的占比合计依赖接口给两位小数，合计与 100% 的尾差在 ±0.01 以内；
- ECharts 按需引入后仍有约数百 KB 的图表运行时，首屏以动态加载之外的静态分包交付；
- 移动端为响应式单列布局，图表高度固定 268/300px，不随屏宽缩放；
- `/industries/empty` 只是验收用的静态分支，接入真实接口后应删除。
