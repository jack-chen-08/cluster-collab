# 会员空间平台 · 房态图原型（订单 S1-PROTO-020）

本仓库交付一个可点击的房态图原型：楼层平面色块、六种房源状态、顶部统计、多条件筛选、列表视图与房间侧抽屉。所有数据均为虚构静态快照，不包含任何真实客户或企业信息。

## 技术栈

- React 18 + TypeScript 5.6 + Vite 5
- TDesign React 1.19（组件库）
- Vitest 2 + Testing Library（单元与组件测试）

## 运行环境与命令

| 命令 | 说明 |
| --- | --- |
| `npm install` | 安装前端依赖 |
| `npm run dev` | 启动开发服务器，默认端口 5315 |
| `npm run build` | 类型检查 + 生产构建，输出 `dist/` |
| `npm run preview` | 预览生产构建产物 |
| `npm run typecheck` | 仅执行 `tsc --noEmit` |
| `npm test` | 运行全部单元与组件测试（36 条） |

依赖要求：Node.js 20+，npm 10+。无需数据库或后端进程，数据来自内置静态快照。

## 验收条款对照

| 验收条款 | 实现位置 | 证据 |
| --- | --- | --- |
| 1. 图例包含 6 种房源状态，每种状态至少 1 个色块 | 组件 `src/components/Legend.tsx`，三层楼均覆盖六状态 | `docs/screens/01-3f-plan.png`、`02-5f-plan.png`、`03-6f-plan.png` |
| 2. 顶部 4 个统计项可见，出租率与样例色块数据一致 | 组件 `src/components/StatsBar.tsx`，比率由样例数据现算 | `docs/screens/01-3f-plan.png`、`docs/checks/ac-states.log` |
| 3. 筛选后不匹配的色块显示为灰色 | `src/domain/rooms.ts` 的筛选语义 + `src/components/FloorPlan.tsx` 置灰 | `docs/screens/05-filter-dimmed.png`、`06-filter-no-match.png` |
| 4. 平面图加载失败后降级为列表视图并带提示文案 | `src/App.tsx` 的 `plan-error` 场景 | `docs/screens/07-plan-error-degrade.png` |

## 目录结构

```
src/
  domain/rooms.ts        领域逻辑：状态推导、统计、筛选、格式化
  data/rooms.ts          虚构静态快照（21 个房源，3F/5F/6F）
  components/            图例、统计条、筛选条、平面图、列表、状态栏、骨架屏、侧抽屉
  App.tsx                页面编排与场景状态
  __tests__/             领域与组件测试
docs/
  screens/               验收截图
  checks/                验收命令日志（ac-states.log、capture-facts.log）
  design/                交互规格说明
scripts/
  capture-screens.mjs    截图与 DOM 事实采集脚本（复跑取证用）
```

## 交互要点

1. **楼层切换**：顶部楼层标签切换 3F / 5F / 6F，统计与色块同步切换。
2. **图例**：右侧固定图例列出 6 种状态与实时数量，颜色与色块一致。
3. **统计**：总房源数、空置数、出租率、即将到期数；出租率按「已出租（含即将到期） / 总房源」现算，忽略筛选条件。
4. **筛选**：面积区间、朝向、工位数下限、状态（多选）、到期月份、房源编号搜索；不匹配色块保留在平面图中但置灰，提示栏给出命中数量，筛选无命中时仍保留灰色色块并给出提示。
5. **视图切换**：平面图 / 列表互切；列表包含房源编号、楼层、面积、工位数、状态、当前租户、到期日。
6. **悬停**：色块悬停显示面积、工位数、目录价、状态浮卡。
7. **详情抽屉**：点击色块打开房间侧抽屉，展示房源明细与跟进骨架（详情接口待接入）。
8. **状态画板**：加载骨架屏、楼层空态、数据错误重试、平面图加载失败降级列表。

URL 参数（用于验收画板直达）：`floor`、`view`、`scene`、`areaMin`、`areaMax`、`facing`、`minDesks`、`status`、`lease`、`q`。

## mock / 接口桩与对接点

当前版本为纯前端静态快照，不依赖真实后端。按统一技术约定，正式对接时的数据契约如下，联调接入点已标注：

- 数据源：`src/data/rooms.ts`（前端静态快照，替换为接口返回即可）。
- 建议接口：`GET /api/v1/rooms?floor=3F` 返回房源列表，字段为 `id / org_id / site_id / created_at / created_by / updated_at / deleted_at`，业务表统一软删除；`amount` 类字段以「分」存整数（如目录价 `list_price_cents`）。
- 详情接口：`POST /api/v1/rooms/{id}/detail` 或 `GET /api/v1/rooms/{id}`，当前 `src/components/RoomDrawer.tsx` 中明细区为骨架示例，字段标注「待接入」。
- 后端技术栈约定：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（pgvector）/ Redis。
- 配置与密钥仅从环境变量读取，前端运行不读取任何密钥。

## 取证复跑

验收截图与页面 DOM 事实可由仓库内脚本一键复跑（需先执行 npm run build，并已安装 playwright-core）：

    APP_DIST=dist SHOT_DIR=docs/screens FACT_LOG=docs/checks/capture-facts.log node scripts/capture-screens.mjs

脚本在无图形环境下启动无头 Chromium，按 URL 直达各画板，输出 PNG 截图与关键 DOM 事实（图例数量、色块状态集合、统计数值、置灰底色、降级列表行数等）。

## 测试

npm test 覆盖：状态推导、统计口径、筛选语义、图例六状态、统计项数值、置灰规则、降级列表、列表列、悬停卡、详情抽屉与四类状态画板。