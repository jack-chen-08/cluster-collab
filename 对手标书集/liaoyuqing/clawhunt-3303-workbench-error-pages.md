# 会员空间平台 · 工作台错误页与全局错误兜底（工单 3303）

React 18 + TypeScript + Vite 实现的工作台前端外壳与错误兜底：4 个错误页（403 / 404 / 500 / 维护页）、两层错误边界、chunk 加载失败的一次性自动刷新、503 MAINTENANCE 维护拦截与 60s 健康检查自动恢复、design tokens 浅色/深色两套主题、zh/en 两套词条。

演示数据全部为虚构内容；不引入任何会向境外发送数据的第三方 SDK，也没有引入 antd / TDesign 等重组件库（样式完全由 CSS 变量驱动，保证测试与截图可复现）。

## 1. 环境与命令

> Node.js >= 20（开发验证使用 Node 22.22.2 / npm 11.12.1）。Playwright 浏览器复用本机 `%USERPROFILE%\AppData\Local\ms-playwright`，安装时设置 `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1`，不会重新下载浏览器。

```bash
# 安装依赖（不下载 Playwright 浏览器）
$env:PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD="1"   # PowerShell; bash: export PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1
npm install

# 开发服务器，默认 http://127.0.0.1:5173
npm run dev

# 单元 / 集成测试（vitest + jsdom + @testing-library/react）
npx vitest run          # 或 npm run test

# 类型检查与生产构建
npx tsc --noEmit
npx vite build

# 先构建，再真实启动 vite preview + Playwright 截 8 张图
npm run build
node scripts/screenshots.mjs
```

### 截图脚本做了什么

`scripts/screenshots.mjs` 会：

1. 检查 `dist/index.html` 是否存在（不存在则报错提示先 `npm run build`）；
2. 用 `vite preview --port 4173 --strictPort` 起一个本地预览服务并等待就绪；
3. 用 Playwright Chromium（headless，viewport 1280×800）依次打开 `/403`、`/404`、`/500`、`/maintenance`，每次通过 `?theme=light|dark` 切换主题；
4. 断言 `document.documentElement[data-theme]` 与请求一致、浅深两套 `body` 背景色不同，然后写入 `docs/screenshots/<page>-<theme>.png`；
5. 打印每张图的字节数与背景色，任何一步失败都以非 0 退出码结束。

## 2. 目录结构

```text
3303/
├─ index.html                     # 首屏内联脚本：先按 ?theme= → localStorage → 系统偏好确定主题，避免闪白
├─ vite.config.ts                 # Vite + Vitest（jsdom / setupFiles / silent）
├─ scripts/screenshots.mjs        # Playwright 真截图脚本
├─ docs/
│  ├─ screenshots/                # 8 张 PNG：403/404/500/maintenance × light/dark
│  └─ evidence/                   # build.log / vitest.log / screenshots.log（含 exit_code）
├─ src/
│  ├─ main.tsx                    # 入口：initTheme + 全局错误监听 + RouterProvider
│  ├─ App.tsx                     # createBrowserRouter 路由表（data router）+ 错误路由
│  ├─ components/
│  │  ├─ AppShell.tsx             # 外壳：TopBar + SideNav 在内容区之外；内容区包 ContentErrorBoundary
│  │  ├─ ContentErrorBoundary.tsx # class 组件错误边界：兜底 UI + 重试 + 错误编号 + 上报
│  │  ├─ RouteErrorPage.tsx       # 路由 errorElement 兜底（两层捕获的第二层）
│  │  ├─ ErrorFallbackView.tsx    # 兜底展示（内容区 / 路由共用）
│  │  ├─ ErrorPageShell.tsx       # 独立错误页外壳（品牌栏 + 主题切换 + 页脚）
│  │  ├─ UpdateBanner.tsx         # 「系统已更新，请刷新页面」提示条
│  │  ├─ TopBar.tsx / SideNav.tsx / ThemeToggle.tsx
│  ├─ pages/
│  │  ├─ Forbidden403.tsx         # /403，dev 模式显示路由 state 里缺少的权限码
│  │  ├─ NotFound404.tsx          # /404 与未匹配路径（在内容区内渲染）
│  │  ├─ ServerError500.tsx       # /500，请求 ID + 一键复制（clipboard）
│  │  ├─ Maintenance.tsx          # 维护页，展示 detail.estimated_recovery_at
│  │  └─ Workbench.tsx / Orders.tsx / Settings.tsx
│  ├─ lib/
│  │  ├─ chunkRecovery.ts         # handleChunkError + sessionStorage 标记 + 更新提示条状态
│  │  ├─ maintenance.ts           # wrapFetch / 维护状态仓库 / MaintenanceHost（60s 轮询 healthz）
│  │  ├─ errorReporter.ts         # 错误上报桩（可注入）+ 错误编号生成
│  │  ├─ globalHandlers.ts        # window error / unhandledrejection 接入 chunk 恢复与上报
│  │  ├─ theme.ts / format.ts / api.ts
│  ├─ i18n/index.tsx              # zh / en 词典 + t() + useT()（类型约束两套 key 一致）
│  ├─ styles/tokens.css           # design tokens：:root 浅色、[data-theme='dark'] 深色
│  ├─ styles/app.css              # 布局与组件样式（全部通过 var(--token) 取色）
│  └─ test/setup.ts               # jest-dom + 每个用例后清理 storage
└─ README.md
```

## 3. 关键行为

### 3.1 四个错误页

| 路由 | 行为 |
| --- | --- |
| `/403` | 标题「无权限访问」，正文「请联系管理员开通权限」，返回首页按钮；`import.meta.env.DEV` 为真时显示路由 state 中的 `missingPermissions` 权限码（缺省展示 `member:space:read` 示例），生产构建不输出。 |
| `/404` | 「页面不存在」+ 返回首页 / 返回上一页；未匹配的任意路径（`*`）在内容区内渲染同一个页面，外壳保留。 |
| `/500` | 「服务异常」+ 请求 ID（可由路由 state 传入，否则生成 `req_<base36 时间>_<hex>`）+ 复制按钮，优先 `navigator.clipboard`，不可用时回退 `document.execCommand('copy')`。 |
| `/maintenance` | 展示 `detail.estimated_recovery_at`、维护原因、检测时间；由 `MaintenanceHost` 在维护态时整屏接管。 |

### 3.2 两层错误捕获

- **内容区（第一层，AC1）**：`AppShell` 的 `<main>` 内渲染 `ContentErrorBoundary` 包住 `<Outlet/>`；顶栏与侧栏在 `<main>` 之外。子路由渲染抛错时由 class 组件的 `getDerivedStateFromError` 接住，外壳不受影响；兜底界面含「重试」按钮与 `ERR-...` 错误编号，`componentDidCatch` 调用 `errorReporter`。
- **路由（第二层）**：`createBrowserRouter` 的根路由与外壳路由都配置 `errorElement: <RouteErrorPage/>`，接住 loader / action / 路由级渲染错误，并把错误上报（`source: 'route'`）。外壳路由上的 errorElement 位于 `Outlet` 内，因此外壳同样保留。

### 3.3 chunk 加载失败（AC2）

`src/lib/chunkRecovery.ts` 导出 `handleChunkError(err, deps)`，`deps` 可注入 `{ reload, storage, now, onUpdateAvailable }`：

1. `isChunkLoadError` 识别 `ChunkLoadError`（name）以及 `Failed to fetch dynamically imported module` / `Loading chunk ... failed` / `Importing a module script failed` 等消息，并会沿 `error.cause` 递归判断；
2. 首次失败：写入 `sessionStorage['workbench.chunk.reload-attempt']` 后调用 `reload()` **恰好一次**；
3. 标记已存在：**不再 reload**，改为把 `UpdateBanner` 置为可见（「系统已更新，请刷新页面」），由用户手动刷新；
4. 动态 import 成功后调用 `markChunkLoadSucceeded()` 清除标记，让下一次发布仍能获得一次自动刷新机会。

`main.tsx` 通过 `installGlobalErrorHandlers()` 把 `window.error` / `unhandledrejection` 接到同一逻辑；`Orders` 页的「加载报表模块」按钮是一个真实的 `import('../features/ReportsPanel')`，可在浏览器里复现该路径。

### 3.4 维护拦截与自动恢复（AC3）

```ts
import { wrapFetch, MaintenanceHost } from './lib/maintenance';

// 1) 所有接口走包装后的 fetch：503 且 body.code === 'MAINTENANCE' → 进入维护态
const apiFetch = wrapFetch((input, init) => fetch(input, init));

// 2) 路由根节点挂 MaintenanceHost：维护态整屏渲染维护页，并每 60s 探测 /api/healthz
<MaintenanceHost fetchImpl={customFetch} pollIntervalMs={60000}>
  <Outlet />
</MaintenanceHost>
```

- `wrapFetch` 只在 `status === 503` 且解析出的 `code === 'MAINTENANCE'` 时进入维护态（其它 503 / 500 原样透传，不误判）；
- 维护页展示 `detail.estimated_recovery_at`、`detail.reason` 与检测时间；原路径写入 `sessionStorage['workbench.maintenance.original-path']`，同时把地址 `replace` 到 `/maintenance`；
- `MaintenanceHost` 每 60s 调 `GET /api/healthz`（`cache: 'no-store'`），`response.ok` 为真时清空维护态并 `navigate(originalPath, { replace: true })` 回到原页面；
- 未恢复则继续下一轮 60s 轮询；组件卸载或维护态结束会清理定时器，不会泄漏。

### 3.5 主题与国际化

- `src/styles/tokens.css` 定义 `--color-bg` / `--color-fg` / `--color-muted` / `--color-primary` / `--color-danger` / `--color-border` / `--color-surface` 等 token；`:root` 为浅色，`[data-theme='dark']` 覆盖为深色；所有组件只引用 token，不写死颜色；
- 主题优先级：URL `?theme=light|dark` → `localStorage['workbench.theme']` → 系统偏好；`index.html` 内联脚本在首屏前设定，避免闪烁；顶栏与错误页右上角均可切换；
- `src/i18n/index.tsx` 的 `zh` / `en` 两套词典用 `Record<MessageKey, string>` 约束，缺 key 会在 `tsc` 阶段报错；页面统一 `const t = useT(); t('errors.403.title')`。

## 4. 与后端的对接点（接口桩）

本工单无后端依赖，下列接口在未就绪时均有桩实现，联调时按此替换即可。

### 4.1 健康检查

```http
GET /api/healthz
```

- 200（任意 JSON）表示已恢复，维护页自动消失并回原页面；非 2xx / 网络错误视为未恢复，继续 60s 轮询；
- 对接方式：`MaintenanceHost` 的 `healthPath`（默认 `/api/healthz`）或替换 `fetchImpl`；
- 若后端健康检查路径不同，只需在路由根节点传入 `healthPath="/api/v1/healthz"`。

### 4.2 维护响应

```http
HTTP/1.1 503 Service Unavailable
Content-Type: application/json

{
  "code": "MAINTENANCE",
  "message": "系统升级中",
  "detail": {
    "reason": "数据库版本升级",
    "estimated_recovery_at": "2026-12-14T02:30:00Z"
  }
}
```

`detail.estimated_recovery_at` 为 ISO 8601，前端按当前语言格式化展示；缺失时显示「待定」。

### 4.3 前端错误上报

```http
POST /api/client-errors
Content-Type: application/json

{
  "id": "ERR-M8Z1K-4F2Q9A",
  "message": "boom: the orders widget failed to render",
  "stack": "Error: ...",
  "componentStack": "    at Orders ...",
  "source": "boundary",
  "url": "https://example.internal/orders",
  "userAgent": "...",
  "at": "2026-12-14T02:05:11.000Z"
}
```

`source` 取值：`boundary` / `route` / `window` / `unhandledrejection`。默认实现为 `fetch(..., { keepalive: true })` 且吞掉自身异常，绝不阻塞 UI。

联调时替换桩函数：

```ts
import { setErrorReporter } from './lib/errorReporter';

setErrorReporter({
  report(payload) {
    return fetch('/api/client-errors', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
      keepalive: true
    }).then(() => undefined);
  }
});
```

### 4.4 其它业务接口

`src/lib/api.ts` 中 `loadOrders()` 调用 `GET /api/orders`，返回 `{ items: [{ id, member, amountCents, status }] }`；当前无后端，失败时回退到 `FALLBACK_ORDERS`（虚构数据）。金额一律以「分」为整数，页面按元展示。

## 5. 验收标准与测试映射

| AC | 内容 | 测试文件 / 用例 |
| --- | --- | --- |
| AC1 | 抛错时内容区显示兜底、顶栏与导航仍可用 | `src/components/__tests__/ContentErrorBoundary.test.tsx`：「renders the fallback … shell stays mounted」「retries …」「captures route level errors …」 |
| AC2 | 动态 import 失败只自动刷新 1 次 | `src/lib/__tests__/chunkRecovery.test.ts`：「reloads exactly once …」「does not reload a second time …」「clears the reload guard …」 |
| AC3 | 503 MAINTENANCE → 维护页 → healthz 恢复后回原页面（fake timers） | `src/__tests__/maintenanceFlow.test.tsx`：「returns to the original page once healthz is healthy」「keeps polling every 60s …」；单元部分见 `src/lib/__tests__/maintenance.test.ts` |
| AC4 | 8 张浅/深截图 | `docs/screenshots/*.png` + `src/__tests__/screenshots.test.ts`（存在性、字节数、浅深不同） |

错误页文案与交互另见 `src/pages/__tests__/errorPages.test.tsx`（403 文案与权限码、404、500 请求 ID 复制）。

## 6. 截图清单

| 文件 | 说明 |
| --- | --- |
| `docs/screenshots/403-light.png` / `403-dark.png` | 无权限页，浅 / 深 |
| `docs/screenshots/404-light.png` / `404-dark.png` | 页面不存在，浅 / 深 |
| `docs/screenshots/500-light.png` / `500-dark.png` | 服务异常（请求 ID 可复制），浅 / 深 |
| `docs/screenshots/maintenance-light.png` / `maintenance-dark.png` | 维护页（含预计恢复时间），浅 / 深 |

## 7. 设计与实现说明

- 未使用组件库：错误页/外壳为手写 CSS，全部颜色、圆角、间距来自 `tokens.css`，便于客户按设计稿替换 token；
- 路由使用 react-router-dom v6 的 data router（`createBrowserRouter` + `errorElement`）；`/403`、`/404`、`/500`、`/maintenance` 为独立整屏页，其余业务路由共享 `AppShell`；
- chunk 刷新标记的生命周期：第一次失败写标记并刷新 → 刷新后若 chunk 仍失败则只显示提示条（避免刷新死循环）→ 动态 import 成功或用户手动刷新成功后清除标记；
- 维护态优先于业务页面：`MaintenanceHost` 在维护期间以整屏维护页替换子树，但保留 `originalPath`，恢复后 `replace` 回原地址；
- 测试环境为 jsdom，`vitest` 配置 `silent: true` 以屏蔽 ErrorBoundary 故意抛错产生的 React 堆栈噪声，失败仍会由 reporter 输出。

## 8. 数据与保密

仓库内所有会员、订单、账号均为虚构示例数据，不含任何真实企业或个人信息，也不出现客户名称。
