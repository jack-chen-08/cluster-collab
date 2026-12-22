# clawhunt-2384-sales-pool

业务员工作台的「公海线索」模块：公海列表页、领取线索、放弃到公海。工单号 **2384**（前端类，React + TypeScript + TDesign）。

本仓库是纯前端交付物：接口未就绪时全部走同契约的 mock，切换真实后端只需改运行时参数 + 配置一个环境变量，页面与测试代码一行不用动。

## 技术栈

- React 18 + TypeScript 5.9 + Vite 7
- TDesign React 1.19（表格 / 弹窗 / 表单 / 消息提示）
- Vitest 3 + @testing-library/react 16 + jsdom（组件与接口契约测试）
- playwright-core（无头浏览器实拍截图，不生成占位图）

## 快速开始

```bash
npm install        # 首次安装依赖
npm run dev        # 开发模式（Vite 默认 5173 端口）
npm run build      # 类型检查 + 生产构建，产物在 dist/
npm run preview    # 预览构建产物（固定 4684 端口）
npm test           # 46 个用例，7 个测试文件
npm run typecheck  # 仅类型检查
```

路由：

| 路由 | 说明 |
| --- | --- |
| `/sales/pool` | 公海列表页（默认首页，`/` 会重定向到这里） |
| `/sales/leads/:leadId` | 线索详情页，右上角「更多」菜单里挂「放弃到公海」 |

运行时 URL 参数（只影响演示，不影响业务代码）：

| 参数 | 取值 | 作用 |
| --- | --- | --- |
| `api` | `mock`（默认）/ `http` | 切换数据来源 |
| `mock` | `ok` / `already_claimed` / `daily_limit` / `holding_limit` / `cooldown` | 复现四种领取失败 |
| `stage` | `new` / `contacting` / `contracting` / `won` / `lost` | 强制详情页线索阶段，用于演示 contracting 禁用态 |

例：`/sales/pool?mock=cooldown`。禁用态演示固定用 `/sales/leads/ld-1003`；阶段覆盖只在测试里注入，不开放 URL 参数。

## 功能

### 1. 公海列表 `/sales/pool`

列：企业名、行业、来源渠道、进入公海时间、进入原因（自动回收 / 主动放弃 / 未分配）、历史回收次数、操作。

- 带「新留资」标签的线索整体置顶（`src/domain/poolSort.ts`），组内按进入公海时间正序（等待最久优先）；标签在列表行内直接可见。
- 筛选：行业、来源渠道、进入公海时间区间、关键词（企业名 / 行业 / 来源），查询与重置按钮。
- 顶部信息条：今日已领取 X / 上限 Y、当前持有 X / 上限 Y，超出上限时进度条转红（`src/components/PoolInfoBar.tsx`）。

### 2. 领取线索

点击行内「领取」→ 调用领取接口：

- 成功：Toast「已领取，7 天内需完成有效跟进」，并跳转线索详情页。
- 失败：四种业务错误码各自映射为中文提示，同时以 Toast + 页内提示条呈现；冷却期提示带可再次领取的具体日期。

| 错误码 | 中文提示 |
| --- | --- |
| `POOL_ALREADY_CLAIMED` | 该线索已被其他业务员领取，请刷新列表后再试。 |
| `POOL_DAILY_LIMIT` | 今日领取已达上限（上限 10 条），请明日再领取。 |
| `LEAD_HOLDING_LIMIT` | 当前持有线索已达上限（上限 30 条），请先跟进或放弃部分线索后再领取。 |
| `POOL_RECLAIM_COOLDOWN` | 该线索处于回收冷却期，最早可于 2026-12-15 再次领取。 |

映射集中在 `src/domain/poolErrors.ts`；未知错误码回落为「领取失败，请稍后重试或联系主管。」，不把后端英文码暴露给业务员。

### 3. 放弃到公海

入口在线索详情页右上角「更多」菜单（`src/components/MoreActionsMenu.tsx`）：

- 弹窗（`src/components/AbandonToPoolDialog.tsx`）：放弃原因必选（五选一），补充说明选填、最多 200 字；选择「其他」时补充说明变为必填。
- `contracting`（合同签订中）阶段：菜单项禁用（`disabled` + `aria-disabled="true"`），并在菜单内与页面顶部同时给出禁用原因，点击不打开弹窗。
- 放弃成功：Toast 提示并回到公海列表，该线索不再出现在公海。

### 4. 公海不展示联系方式

`src/api/adapters.ts` 里 `toPoolLead()` **逐字段白名单赋值**，后端返回的 `contact`（联系人 / 手机号 / 邮箱）不会进入列表模型；页面也没有联系方式列。即使接口把手机号塞进列表响应，渲染结果里也不会出现——组件测试对整个容器做 11 位手机号正则断言。

### 5. HTML 转义与注入面

- 所有业务字段（企业名、行业、来源、备注等）只通过 React 文本节点与属性渲染，框架默认转义；`title` 属性直接输出常量原文，不做 HTML 实体编码。
- 全仓不使用 `dangerouslySetInnerHTML`，也无 `innerHTML` 赋值；`tests/safety.test.tsx` 扫描 `src/**/*.{ts,tsx}` 断言该 API 零出现。
- 补充说明等用户输入只进入受控 `textarea` 与请求体，不回显成 HTML。
- 回归用例：以 `<img src=x onerror=...>&gt;` 作为企业名渲染，断言单元格 `textContent` 与输入逐字相同、DOM 中没有 `img` 节点、`innerHTML` 中为 `&lt;img`，且不发生脚本执行；同时断言 `title` 属性不含 `&gt;` / `&lt;` 实体残留。

## 测试

```bash
npm test
```

7 个文件、46 个用例（`docs/evidence/vitest.txt` 为真实运行输出）：

| 文件 | 用例数 | 覆盖 |
| --- | --- | --- |
| `tests/poolErrors.test.ts` | 8 | 四个错误码 → 中文提示一一映射、冷却期日期、缺日期兜底、未知码兜底、ApiError 解包 |
| `tests/poolPage.test.tsx` | 10 | 信息条数值、新留资置顶、无手机号渲染、领取成功 Toast + 跳转、四种错误码（Toast + 提示条 + `data-error-code`）、冷却期日期、行业筛选 |
| `tests/leadDetail.test.tsx` | 6 | contracting 菜单项禁用 + 原因、contacting 可用、原因必填、选「其他」必填说明、放弃成功回列表、测试注入强制阶段 |
| `tests/mockPoolApi.test.ts` | 11 | mock 与后端同契约：置顶、字段白名单、领取成功、四种错误码、冷却期日期、四类筛选、contracting 拒绝放弃、原因必填、强制阶段 |
| `tests/httpPoolApi.test.ts` | 4 | snake_case → 领域模型、联系方式剥离、pool-settings/stats 字段映射、`details.available_at` 归一化 |
| `tests/poolSort.test.ts` | 3 | 新留资置顶、组内时间正序、排序不修改入参且可复现 |
| `tests/safety.test.tsx` | 4 | contact 白名单剥离（列表/详情均无 11 位号码）、富文本按文本渲染不被解析、title 属性无实体残留、`dangerouslySetInnerHTML` 零使用 |

## 截图（无头浏览器实拍）

`docs/screenshots/`：

| 文件 | 内容 |
| --- | --- |
| `01-pool-list.png` | 公海列表页全景（信息条 + 筛选 + 列表 + 新留资标签） |
| `02-claim-success.png` | 领取成功：Toast「已领取，7 天内需完成有效跟进」+ 已跳转线索详情 |
| `03-error-already-claimed.png` | POOL_ALREADY_CLAIMED 中文提示 |
| `04-error-daily-limit.png` | POOL_DAILY_LIMIT 中文提示 |
| `05-error-holding-limit.png` | LEAD_HOLDING_LIMIT 中文提示 |
| `06-error-cooldown.png` | POOL_RECLAIM_COOLDOWN 中文提示（含具体日期） |
| `07-new-inquiry-first.png` | 列表前四行均为「新留资」线索（置顶证据） |
| `08-contracting-abandon-disabled.png` | contracting 阶段「放弃到公海」菜单项禁用 + 禁用原因 |
| `09-abandon-dialog.png` | 放弃到公海弹窗（原因必选 + 补充说明计数） |

重新实拍（需要先启动预览服务，再把它打印出的地址传进 `PREVIEW_URL`）：

```bash
npm run preview
# 另开一个终端
PREVIEW_URL=<预览服务地址> node scripts/screenshots.mjs
```

脚本除了截图还会现场断言：新留资确实排在最前、页面文本里没有 11 位手机号、四种错误码与冷却期日期、contracting 菜单项 `aria-disabled="true"`、浏览器控制台零报错，任一不通过即以非 0 退出。

截图脚本的前置条件：需要本机存在一个 Chromium 内核浏览器（Edge 或 Chrome 均可），脚本按以下顺序自动探测，任一可用即继续：

1. `BROWSER_EXECUTABLE`：浏览器可执行文件绝对路径（最高优先级）
2. `EDGE_PATH`：同上，兼容旧用法
3. `BROWSER_CHANNEL`：playwright 通道名，如 `msedge` / `chrome` / `chromium`
4. 常见安装路径：`C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe` 等

若机器上没有任何 Chromium 内核浏览器，可改用完整版 playwright 并下载浏览器（本项目运行时依赖仍是 `playwright-core`，此步骤仅用于复现截图）：

```bash
npm i -D playwright
npx playwright install chromium
BROWSER_CHANNEL=chromium PREVIEW_URL=<预览服务地址> node scripts/screenshots.mjs
```

全部探测失败时脚本会打印上述安装指引并以 exit 2 退出，不会静默产出占位图。注意：`npm test` 的 46 个用例是纯 jsdom，不需要任何浏览器；浏览器只影响截图与现场断言脚本。

## mock 与真实接口对接点

页面只依赖 `PoolApi` 接口（`src/api/poolApi.ts`），mock（`src/api/mock/mockPoolApi.ts`）与 HTTP 适配器（`src/api/httpPoolApi.ts`）可互换。切真实后端：

```bash
VITE_API_BASE_URL=<后端地址> npm run build   # 或写进 .env.local
# 访问时加 ?api=http
```

约定接口（与工单技术约定一致：后端 FastAPI，字段 snake_case，时间 ISO 8601 带时区，金额以分存整数）：

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/sales/pool-settings` | 公海规则：`daily_claim_limit`、`holding_limit`、`reclaim_cooldown_days`、`page_size` |
| GET | `/api/sales/pool-stats/me` | 本人统计：`claimed_today`、`holding_count` |
| GET | `/api/sales/pool-leads` | 公海分页列表；查询参数 `industry`、`source_channel`、`entered_from`、`entered_to`、`keyword`、`page`、`page_size` |
| POST | `/api/sales/pool-leads/{id}/claim` | 领取，成功返回 `{ lead_id, follow_up_due_in_days: 7, claimed_at }` |
| GET | `/api/sales/leads/{id}` | 线索详情（公海/跟进中都可读） |
| POST | `/api/sales/leads/{id}/abandon-to-pool` | 放弃到公海，体 `{ reason_code, note }` |

错误响应统一为 `{ "code": "POOL_DAILY_LIMIT", "message": "...", "details": { ... } }`，HTTP 状态码 4xx/5xx 均可；`details` 支持 `limit` 与 `available_at`（适配器会把 `available_at` 归一化成 `availableAt` 供提示层取日期）。若后端字段命名不同，只需改 `src/api/httpPoolApi.ts` 里的映射，组件与测试不受影响。

## 目录结构

```
src/
  api/           接口契约、HTTP 适配器、字段白名单映射、mock
  app/           运行时配置（URL 参数）、接口实例工厂、React Context
  components/    信息条、筛选栏、列表、错误提示条、放弃弹窗、更多菜单
  domain/        领域类型、字典（行业/来源/原因/阶段）、格式化、错误码映射、排序
  pages/         公海列表页、线索详情页
tests/           组件测试 + 接口契约测试（jsdom）
scripts/         无头浏览器截图脚本
docs/            截图与实跑证据
```

## 数据与安全约定

- 演示数据全部虚构，不含任何真实客户名称或个人信息；contact 字段用 `PLACEHOLDER_PHONE` 这类占位符验证「不渲染」，永不进入列表模型。
- 列表 DTO 为白名单字段，联系方式在适配器层即被丢弃。
- 密钥、令牌不写入仓库；真实接口地址通过环境变量注入，不进源码。

## 已知限制

- 只做前端与 mock，未包含后端实现；真实联调需要按上表接口就绪后加 `?api=http`。
- 列表为整页渲染（12 条演示数据），生产数据量大时应由后端分页并接表格分页器。
- 打包产物单 chunk 约 787 kB（gzip 约 243 kB），主要来自 TDesign 全量样式；生产可做按需引入与代码分割。
