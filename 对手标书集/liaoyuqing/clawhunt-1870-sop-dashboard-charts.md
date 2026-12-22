# SOP 执行面板 · 图表与步骤下钻（ClawHunt 1870）

管理驾驶舱模块里的「SOP 执行面板」前端组件：四个图表 + 步骤条形下钻到 SOP 监控页。React 18 + TypeScript + TDesign 工作台前端，接口全部走本地 mock。

所有数据均为虚构测试数据，不含任何真实企业或个人信息；工程中不出现客户名称。

## 面板内容（四个图表）

| 图表 | 组件 | 内容 |
| --- | --- | --- |
| 按模板的表格 | `src/features/sop-dashboard/TemplateTable.tsx` | 执行率 / 超时率 / 跳过率 / 平均耗时四列指标 + 近 12 周迷你趋势线（`Sparkline.tsx`） |
| 超时最多的 5 个步骤 | `src/features/sop-dashboard/TimeoutStepsChart.tsx` | 横向条形图，每条右侧带「N 次（占比）」数值标签，整条可点（鼠标 / Enter 键） |
| 12 周执行率与超时率双折线 | `src/features/sop-dashboard/WeeklyTrendChart.tsx` | 图例（legend）与线尾标签同时标注两条线的末周数值 |
| 按岗位的执行率 | `src/features/sop-dashboard/RoleExecutionChart.tsx` | 横向条形图，每条右侧带执行率数值标签 |

空数据时 `SopDashboardPanel` 切到 `EmptyState`：四个图表位置各自给出明确空态文案（不渲染空白画布）。

## 依赖与运行环境

**需要**：Node.js 20 或更高（实测 26.13.1）、npm 10 或更高（实测 11.20.0）。

**不需要**：后端服务、数据库、Redis、任何 API key、任何环境变量。面板数据来自 `src/features/sop-dashboard/mockData.ts`，不发任何网络请求，也不引入任何向境外发送数据的第三方 SDK（图表全部为手写 SVG，未使用 ECharts / AntV / Chart.js）。

**仅重新生成截图时才额外需要** Python 3.11+ 与 Python 版 Playwright（实测 Python 3.11.9 + Playwright 1.64.1，`pip install playwright && playwright install chromium`）。三张截图已提交在 `docs/shots/`，**查看交付证据不需要装 Python 与浏览器**。

```bash
npm install          # 206 packages，约 1 分钟
npm run dev          # Vite dev server -> http://localhost:5173/dashboard/sop
npm run build        # tsc --noEmit && vite build
npx vite preview --port 4173   # 预览构建产物 -> http://localhost:4173/dashboard/sop
npm test             # vitest run，17 个用例
```

预期输出：`npm test` 末行 `Tests  17 passed (17)`；`npm run build` 末行 `✓ built in ...` 且退出码 0。

## 路由

| 路由 | 说明 |
| --- | --- |
| `/dashboard/sop` | 执行面板（正常数据） |
| `/dashboard/sop?state=empty` | 执行面板（空数据态） |
| `/sop/monitor?template=<id>&step=<id>` | 下钻落地页，回显两个筛选参数 |

## 对接点（S2-WB 工作台框架）

本单接口先用 mock，真实接口由 S2-WB 工作台框架提供 `GET /api/v1/sop/dashboard/overview`，返回结构与 `SopDashboardData` 一致：

```ts
// src/features/sop-dashboard/mockData.ts
export async function fetchSopDashboard(state: PanelState = 'normal'): Promise<SopDashboardData> {
  await new Promise((resolve) => setTimeout(resolve, STUB_LATENCY_MS));
  return state === 'empty' ? EMPTY_DATA : NORMAL_DATA;
}
```

把该函数体换成对真实接口的 fetch（字段形状不变）即可切换到联调；`SopDashboardPage.tsx` 只依赖这个函数签名。`/sop/monitor` 页面本单只做筛选参数回显，监控列表由兄弟工单实现。

## 步骤下钻 URL 约定

`buildMonitorPath(step)` 生成 `/sop/monitor?template=<templateId>&step=<stepId>`，两个参数用 `URLSearchParams` 拼接（模板 id 与步骤 id 各带一次，顺序固定 template 在前）。

## 测试与证据

```bash
npm test                                  # 17 passed，JSON 报告写 docs/checks/vitest-results.json
npx tsc --noEmit                          # 退出码 0
npx vite build                            # 退出码 0，日志 docs/checks/build.log
npx vite preview --port 4173 &            # 另起终端
python scripts/shots.py http://localhost:4173   # 可选：重建三张截图 + 标签抓取（需 Python + Playwright）
```

- `docs/shots/ac1-panel-normal.png` — 正常数据态整页（四个图表 + 全部数值标签）
- `docs/shots/ac2-drilldown-monitor.png` — 点击第一条步骤条形后的监控页（URL 带 `template` 与 `step`）
- `docs/shots/ac3-panel-empty.png` — 空数据态（四个图表位置为空态文案）
- `docs/checks/chart-labels.json` — 截图时从真实 DOM 抓到的全部数值标签（逐条可核对）
- `docs/checks/screenshots.log` — 上述抓取的文本摘要
- `docs/checks/vitest-results.json` — vitest 机器可读报告
- `docs/checks/build.log` — 构建原始输出
- `docs/ACCEPTANCE-EVIDENCE.md` — AC 逐条对应表

## 目录

```
src/features/sop-dashboard/   面板组件、图表、mock、类型与 URL 构造
src/pages/                    /dashboard/sop 与 /sop/monitor 两个页面
tests/                        panel.test.tsx（AC1/AC3 DOM）、drilldown.test.tsx（AC2）
scripts/shots.py              Playwright 截图 + DOM 标签抓取
docs/                         截图、机器可读日志、AC 证据表
```
