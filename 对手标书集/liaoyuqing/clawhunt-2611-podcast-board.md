# 播客制作工作台看板（七步流水线 · 拖拽流转）

会员空间平台工作台里的播客制作看板：把一档节目的选题、嘉宾邀约与授权、录制、转写与剪辑、员工确认、嘉宾确认、发布与分发串成一条七列流水线，卡片可拖动推进阶段，后端拒绝时卡片回弹并显示原因。

全部数据为虚构样例，页面通过 MSW 在浏览器里模拟后端接口，不连接任何真实服务。

## 技术栈

| 层 | 选型 |
| --- | --- |
| 视图 | React 18 + TypeScript（strict） |
| 组件库 | TDesign React（Tag / Select / Button / Loading） |
| 构建 | Vite 5 |
| 单元测试 | Vitest 2 + Testing Library + jsdom |
| 接口模拟 | MSW 2（浏览器 worker + Node server 双端复用同一套 handler） |
| 交互录屏取证 | Playwright（Chromium，recordVideo） |

## 快速开始

```bash
npm install
npm run dev        # 开发服务，打开 /#/podcast/board
npm run build      # tsc -b && vite build
npm run preview    # 预览构建产物，端口 4173
npm run typecheck  # 仅类型检查
npm test           # 单元测试（43 个用例）
npm run e2e        # 起预览服务 + Playwright 录屏与截图取证
npm run checks:counts  # 导出 mock 数据的真实聚合数量
npm run checks:states  # 生成并自检 docs/checks/ac-states.log
```

## 看板模型

七列与状态的映射写在 `src/domain/board.ts`：

| 列 | 列 id | 来源 | 展示条件 |
| --- | --- | --- | --- |
| 选题 | topic | draft + production_stage=topic | 前四列 |
| 嘉宾邀约与授权 | inviting | draft + production_stage=inviting | 前四列 |
| 录制 | recording | draft + production_stage=recording | 前四列 |
| 转写与剪辑 | editing | draft + production_stage=editing | 前四列 |
| 员工确认 | staff_review | status=staff_review | 后三列 |
| 嘉宾确认 | guest_confirming | status=guest_confirming | 后三列 |
| 发布与分发 | publishing | status=ready / scheduled / published | 后三列 |

前四列是同一批 draft 节目按制作阶段分组，拖动只改 `production_stage`；后三列是审核与发布状态机，拖动走流转接口。

### 接口契约（浏览器内置 mock）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/admin/podcast/episodes` | 返回全部节目卡片 |
| PATCH | `/api/admin/podcast/episodes/{id}` | body `{ production_stage }`，仅 draft 可用，非 draft 返回 409 `invalid_status` |
| POST | `/api/admin/podcast/episodes/{id}/transitions` | body `{ to: 'staff_review' \| 'guest_confirming' \| 'publishing' }` |

流转规则：`staff_review` 要求 draft 且授权齐全，授权缺失或过期返回 409 并给出中文原因；`guest_confirming` 要求先在员工确认；`publishing` 要求先在嘉宾确认。

### 卡片字段

- 标题、栏目、负责人、截止日期；截止日期早于今天即标红并显示「逾期 N 天」。
- 授权状态徽标三态：齐全（绿）、缺失（红）、过期（橙）。
- open 事项数：大于 0 时以红点数字显示。

### 拖动与回弹

拖动使用 pointer 事件而不是 HTML5 drag，便于在自动化里稳定复现：位移超过 6px 才进入拖拽态，落点用 `elementFromPoint` 找最近的 `[data-column]`。落列后先乐观移动，再调接口；接口成功用服务端返回的卡片覆盖本地，失败则把快照写回原列，并在页头横幅显示 HTTP 状态码与后端原因。

## 目录结构

```text
src/domain/      类型、列模型、筛选、移动请求与状态容器（纯函数，单测主力）
src/mocks/       12 张虚构卡片、MSW handler、浏览器 worker 启动
src/api/         统一请求封装，返回成功卡片或失败状态与原因
src/components/  授权徽标、卡片、列、筛选栏
src/pages/       PodcastBoard 页面与拖拽逻辑
tests/           单元测试（模型、筛选、状态容器、接口、渲染）
e2e/             Playwright 用例（截图、拖拽录屏、界面筛选）
scripts/         预览服务 + 播放录屏 runner、数量聚合、机读证据生成
docs/            截图、录屏、机读证据
```

## 验收自查

- 看板截图 `docs/screenshots/board-seven-columns.png`：七列均有卡片，可看到授权徽标（齐全/缺失/过期）与红色 open 数。
- 拖拽录屏 `docs/screenrecords/ac2-staff-review-transition.webm`：先成功拖入「员工确认」，再拖入授权缺失卡片触发 409 回弹。
- 机读证据 `docs/checks/ac-states.log`：固定五列，由 `npm run checks:states` 从真实产物生成并自检，期望值与实测值不等即失败。

## 已知边界

- 后端全部为浏览器内 mock，没有真实持久化，刷新后回到初始 12 张卡片。
- 未实现列内排序、批量操作与真实权限校验。
- 录屏取证依赖本机 Chromium，首次运行需要 `npx playwright install chromium`。
