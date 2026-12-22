# 会员空间平台 · 房态平面网格页（/sales/space-status）

会员空间平台「招商业务员工作台 v1」的房态页：顶部会所 / 楼栋 / 楼层 Tab / 房态日期筛选，汇总卡片（在租口径与签约口径出租率，均显示分子 / 分母），按单元 `plan_x / plan_y / plan_w / plan_h` 用 CSS Grid 还原的楼层平面，状态图例固定在右上角，悬停 Tooltip 与点击抽屉。

前端栈：React 18 + TypeScript + TDesign（tdesign-react 1.19），测试 vitest + @testing-library/react，构建 vite。

![楼层视图](docs/screenshots/01-floor-color.png)

## 功能

- **顶部筛选**
  - 会所下拉 → 楼栋下拉 → 楼层 Tab 三级联动；
  - 房态日期默认今天，可选今天起未来 180 天（`min` / `max` 与运行时校验一致，超范围提示且不发请求）；选择未来日期即查看届时房态。
- **汇总卡片**（按工位数统计，配套空间不计入）
  - 出租率（在租口径）= 在租工位 / 可租工位，卡片显示百分比与「分子 / 分母」；
  - 出租率（签约口径）= 在租 + 待起租 / 可租工位，同样显示分子 / 分母；
  - 在租、待起租、预留、空置、30 天内到期工位数。
- **楼层平面**
  - 单元按 `planX / planY / planW / planH` 生成 `grid-column: start / span w`、`grid-row: start / span h`，网格尺寸由数据算出；
  - 工单要求的 4 种状态配色——已租 ■、空置 ○、预留 ◆、不可租 ▨——再按同一套规则补一档「待起租 ◐」（已签约尚未起租，用于角标），**共 5 类，每格都同时有颜色、图案符号和文字标签**；
  - 30 天内到期（租赁到期或预留到期）叠加斜纹；待起租再叠右上角标「起」；
  - 工位区单元显示各状态数量的迷你条形 + `■已租3 ◐待起租1 ◆预留2 ○空置4` 文字计数；
  - 图例固定在平面右上角，逐项列出 5 类状态、斜纹含义、待起租角标与迷你条形图例；
  - 页面右上角「灰度自查（关闭颜色）」开关对整个页面应用 `filter: grayscale(1)`，用于证明关闭颜色后仍能区分状态。
- **Tooltip**：单元号、类型、工位数、状态详情（已租显示企业名与到期日，待起租显示企业与起租日，预留显示保留期），30 天内到期追加提醒；**他人预留在顾问视角下只显示「他人预留」**。
- **抽屉**：工位明细表；空置单元额外提供「为我的线索预留」（选择本人线索 + 预留天数，调用预留接口）与「用此单元报价」（跳转报价编辑页，URL 带 `unitId`）。

## 运行

要求 Node 18+。

```bash
npm install
npm run dev        # 开发预览（本地调试端口 5188，部署由统一网关代理）
npm run build      # tsc -b + vite build
npm run test       # vitest run，组件与领域测试
npm run typecheck  # 仅类型检查
```

测试预期输出（节选，完整日志见 `docs/test.log`）：

```
 Test Files  4 passed (4)
      Tests  33 passed (33)
```

## 截图与机器可读证据

截图由 `scripts/screenshots.mjs` 用 Playwright 对构建产物真实渲染后截取：

```bash
node scripts/build-shots.mjs     # 生成可直接以静态方式打开的前端产物 dist-standalone/
node scripts/screenshots.mjs     # 输出 docs/screenshots/*.png 与 docs/checks/ac-states.log
```

| 文件 | 画面 |
| --- | --- |
| `docs/screenshots/01-floor-color.png` | 7 层彩色平面：4 种状态 + 不可租、斜纹、待起租角标、图例、迷你条形 |
| `docs/screenshots/02-tooltip-reserved-by-other.png` | 悬停他人预留单元 A7-10 的 Tooltip：单元号 / 类型 / 工位数 / 状态「他人预留」 |
| `docs/screenshots/03-drawer-vacant-unit.png` | 空置单元 A7-05 抽屉：工位明细、预留表单、报价按钮与跳转 URL |
| `docs/screenshots/04-floor-grayscale.png` | 灰度（关闭颜色）楼层视图 |
| `docs/screenshots/05-drawer-grayscale.png` | 灰度下的抽屉 |
| `docs/screenshots/06-quote-page-prefilled.png` | 报价编辑页演示壳读取 URL 中的 unitId 后预选单元 |
| `docs/checks/ac-states.log` | 上述截图的同值文本日志（AC、状态项、期望值、实测值、证据文件） |

## 目录

```
src/
  api/dateUtils.ts      日期工具与 180 天可选范围
  api/types.ts          房态页依赖的接口契约（SpaceStatusApi）
  api/mockApi.ts        mock 适配器（与真实接口同形状）
  api/mockData.ts       虚构 mock：会所/楼栋/楼层/单元/工位，覆盖 4 种状态与 30 天内到期
  api/httpApi.ts        HTTP 适配器（后端对接点）
  domain/meta.ts        状态颜色 + 图案 + 文字元数据
  domain/summary.ts     汇总口径（在租 / 签约、30 天内到期）
  domain/masking.ts     角色脱敏与 Tooltip 文案
  components/UnitCell.tsx     单元格
  components/MiniBar.tsx      工位区迷你条形
  components/Legend.tsx       右上角图例
  components/FloorCanvas.tsx  CSS Grid 平面
  components/SummaryCards.tsx 汇总卡片
  components/UnitDrawer.tsx   抽屉：工位明细 + 预留 + 报价
  pages/SpaceStatusPage.tsx   页面
tests/                  33 个用例
```

## 后端对接点（接口未就绪时使用 mock）

页面只依赖 `src/api/types.ts` 中的 `SpaceStatusApi`。默认使用 `createMockApi()`；后端就绪后把页面 `api` 属性换成 `createHttpApi(import.meta.env.VITE_API_BASE)` 即可。

| 方法 | HTTP 路径 | 说明 |
| --- | --- | --- |
| `listClubs` | `GET /api/v1/sales/clubs` | 会所列表 |
| `listBuildings` | `GET /api/v1/sales/clubs/{clubId}/buildings` | 楼栋 |
| `listFloors` | `GET /api/v1/sales/buildings/{buildingId}/floors` | 楼层 |
| `getFloorPlan` | `GET /api/v1/sales/floors/{floorId}/space-status?date=YYYY-MM-DD` | 平面：单元含 `plan_x/plan_y/plan_w/plan_h`、`status`、`expiring_soon` 与工位明细 |
| `listMyLeads` | `GET /api/v1/crm/leads/mine` | 本人线索（预留下拉用） |
| `reserveUnit` | `POST /api/v1/sales/units/{unitId}/reservations` | body `{lead_id, days}`，1~30 天 |

对接约定：
- 金额一律以「分」为整数；本页不涉及金额。
- 业务表遵循 `id / org_id / site_id / created_at / created_by / updated_at / deleted_at`，前端只消费 `id` 与 `floorId`。
- 角色与权限由平台会话下发；本页按「顾问」角色渲染，他人预留企业名同时做了展示层脱敏（即使接口返回企业名也不会外露）。
- 「用此单元报价」跳转 `/sales/quotes/new?unitId=...&floorId=...&date=...`，报价编辑页由报价工单实现，据 `unitId` 预选单元；`src/quoteDemo.tsx` 只是证明该参数的演示壳。
- 配置与凭据只从环境变量读取（`VITE_API_BASE` 只放网关地址），不引入任何向境外发送数据的第三方 SDK。
- 数据全部为虚构。

## 截图依赖

`scripts/screenshots.mjs` 依赖 `playwright-core`（已在 devDependencies）。脚本按以下顺序自动探测浏览器，无需手工配置：Playwright 缓存目录 `ms-playwright` 下最新的 `chromium-*`→ 本机 Chrome → 本机 Edge；若三者都不存在，执行 `npx playwright install chromium` 后重跑即可。也可用环境变量 `PLAYWRIGHT_CHROME_PATH` 指定任意 Chromium 可执行文件覆盖探测结果。仓库不包含任何浏览器二进制。