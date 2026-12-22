# 会员空间平台 · 工作台外壳（路由 / 懒加载 / 登录与权限守卫）

React 18 + TypeScript + TDesign 的工作台外壳示例：路由集中声明在 `RouteConfig`，页面全部按需分包，
未登录与缺权限在页面组件渲染之前就被拦截，业务模块在自己的目录里调用 `registerRoutes` 注册路由，
外壳路由文件不需要改动。所有数据为虚构演示数据，登录与权限码来自内存 mock，不访问任何外部服务。

## 技术栈

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| react / react-dom | 18.3.1 | UI |
| react-router-dom | 6.28.0 | `createBrowserRouter` / `createMemoryRouter` / `Navigate` |
| tdesign-react | 1.11.5 | Layout、Menu、Button、Tag、Card、Alert |
| vite | 5.4.11 | 开发与构建（`build.manifest` 打开） |
| typescript | 5.6.3 | 严格模式 |
| vitest / @testing-library/react / jsdom | 2.1.8 / 16.1.0 / 25.0.1 | 离线单元与集成测试 |
| @playwright/test | 1.65.1 | 生成截图证据 |

包管理器为 pnpm（实测 11.28.5）。`pnpm-workspace.yaml` 里的 `allowBuilds: esbuild: true` 是 pnpm 11 的
构建脚本白名单，否则 `pnpm install` 会以 `ERR_PNPM_IGNORED_BUILDS` 退出 1。

## 快速开始

```bash
pnpm install          # 安装依赖
pnpm dev              # 开发模式，默认 http://localhost:5173
pnpm typecheck        # tsc --noEmit
pnpm build            # tsc --noEmit && vite build，产物在 dist/
pnpm test             # vitest run（AC3 用例读取 dist/.vite/manifest.json）
pnpm chunks           # 校验每个懒加载页面独立 chunk，输出 docs/checks/ac3-chunks.json
pnpm e2e              # playwright 生成 docs/screenshots/*.png 与 docs/checks/ac-states.log
```

`pnpm e2e` 需要本机 Chromium：`pnpm exec playwright install chromium`（仅首次，需要网络；
Playwright 1.65.1 对应 chromium-1255）。AC3 的两组断言读构建产物，所以先 `pnpm build` 再 `pnpm test`；
`dist/` 不提交，未构建时这 5 个用例自动跳过（`describe.skipIf`），其余 33 个用例离线可跑、无需网络。

## 目录结构

```
src/
  router/
    types.ts            RouteConfig / RouteMeta 类型
    registry.ts         registerRoutes + path 冲突检测 + 归属表
    shell-routes.tsx    外壳路由（登录、403、404、布局、dashboard 占位页 + 模块路由）
    dashboard-route.ts  /dashboard 占位页的 RouteConfig
    guards.tsx          AuthGuard / PermissionGuard
    lazy-page.tsx       React.lazy 包装与骨架屏
    build.tsx           RouteConfig -> RouteObject，createBrowserRouter / createMemoryRouter
    title.tsx           document.title = 翻译后的 titleKey + 后缀
  auth/session.ts       内存会话与权限码（mock，替换 signIn 即可接入真实登录）
  config/runtime.ts     basePath / apiBaseUrl / locale 运行时配置
  layouts/              WorkbenchLayout 与菜单构建
  pages/                dashboard、demo、login、errors/{ForbiddenPage,NotFoundPage}
  modules/              业务模块：demo/routes.ts（示例）、conflict-demo/routes.ts（AC4 演示）
tests/                  vitest 用例
e2e/                    playwright 截图用例
scripts/                check-chunks.mjs、serve-subpath.mjs
docs/                   screenshots/、checks/
```

## RouteConfig 字段

```ts
interface RouteConfig {
  path?: string;              // 子路由可写相对路径；冲突检测按拼接后的完整路径比较
  index?: boolean;            // 索引路由（不参与冲突检测）
  lazy?: () => Promise<{ default: ComponentType<any> }>;  // 动态 import，一个页面一个 chunk
  element?: ReactNode;        // 布局路由或已在别处构造好的元素
  meta?: {
    titleKey?: string;        // i18n 键，document.title = 翻译值 + " - 会员空间平台"
    icon?: string;            // 菜单图标名（预留）
    permissions?: string[];   // 全部持有才放行，缺一个就进 /403
    hideInMenu?: boolean;     // 不进工作台菜单
    breadcrumbKey?: string;   // 面包屑键
    public?: boolean;         // 跳过 AuthGuard（登录、403、404）
  };
  children?: RouteConfig[];
  caseSensitive?: boolean;
}
```

## 新增模块路由

模块只改自己的目录，再在 `src/modules/index.ts` 的清单里加一行：

```ts
// src/modules/crm/routes.ts
import { registerRoutes } from "../../router/registry";

export function registerCrmModule() {
  return registerRoutes({
    module: "crm",
    routes: [
      {
        path: "/crm/members",
        lazy: () => import("../../pages/crm/members"),
        meta: {
          titleKey: "crm.members",
          permissions: ["member:member:read"],
          hideInMenu: false,
          breadcrumbKey: "breadcrumb.crm.members",
        },
      },
    ],
  });
}
```

`registerRoutes({ module, routes })` 返回 `true` 表示全部注册成功。开发模式（`import.meta.env.DEV`）下
发现重复 path 直接抛错：

```
[route-conflict] /demo 已由 demo 注册，crm 重复注册了同一路径
```

生产模式不再崩溃：用 `options.strict = false`（或构建后的 DEV=false）走降级分支，`console.error` 打印同一行，
保留先注册者、丢弃冲突路由，其余路由照常注册。冲突检测同时覆盖外壳路径（`/login`、`/dashboard` 等）、
模块之间的完整嵌套路径（`/crm` + `members` 与 `/crm/members` 视为同一路径）以及同一模块内部的重复声明。
`resetRouteRegistry()` 只给测试与热重载使用，会清空模块清单与归属表。

## 守卫语义

- `AuthGuard`：`status !== "authenticated"` 时跳到 `/login?redirect=<encodeURIComponent(pathname+search)>`。
  未编码的 `?redirect=/dashboard` 会被某些反向代理二次解码成 `//dashboard`（协议相对地址），因此斜杠必须编码为 `%2F`。
  登录页读取 `redirect` 参数，只接受以单个 `/` 开头的站内路径，登录成功后 `navigate(redirect, { replace: true })`。
- `PermissionGuard`：`meta.permissions` 是 AND 关系，`missingPermissions` 返回非空即 `<Navigate to="/403" replace state={{ from, missing, required }} />`。
  被拦截的页面组件不会渲染，其 `lazy` 动态 import 也不会被触发（用例 `ac2_page_chunk_is_not_requested_when_permission_is_missing`）。
- `/403`、`/404`、`/login` 标记 `meta.public = true`，未登录也能直接访问，避免重定向环。

## 懒加载与分包

每个页面在 `RouteConfig.lazy` 里写 `() => import(...)`，`createLazyElement` 把它包成 `React.lazy` + `Suspense`
（骨架屏 `data-testid="route-skeleton"`）。不要在外壳里静态 `import` 页面组件，否则 Rollup 会把它并进主包。
`vite.config.ts` 打开 `build.manifest`，产物命名固定为 `assets/[name]-[hash].js`。

`pnpm chunks` 读取 `dist/.vite/manifest.json`，校验 `/dashboard`、`/demo`、`/login`、`/403` 均为
`isDynamicEntry`、文件名互不相同、与主入口不同，并检查主入口源码里不含页面独有标记
（`dashboard-page-marker`、`demo-page-marker`）。输出示例见 `docs/checks/ac3-chunks.json`。

## 运行时配置与 basePath

`index.html` 通过相对路径 `./config.js` 加载部署侧配置，`src/config/runtime.ts` 在启动时合并
`window.__APP_CONFIG__` 与可选的 `GET {apiBaseUrl}/config/runtime`（接口未就绪时静默回退到静态配置）。
`basePath` 会归一化成不带尾斜杠的形式（`console`、`/console/` 都变成 `/console`），作为
`createBrowserRouter` 的 `basename`；尾斜杠会让子路由匹配成 `/console//dashboard`，刷新即 404。
`vite.config.ts` 的 `base: "./"` 让静态资源走相对路径，同一份构建可以挂在任意子路径下。

`pnpm serve:subpath`（`scripts/serve-subpath.mjs`，端口 4190）把 `dist/` 挂在 `/console` 下并重写 `config.js`，
用于验证子路径部署；`pnpm e2e` 会在该服务上截图 `docs/screenshots/shell-subpath-dashboard.png`。

## 标题

`meta.titleKey` 经 `src/i18n` 翻译后加后缀：`工作台首页 - 会员空间平台`。词条在
`src/locales/zh-CN.ts`，缺失的键原样输出（`route.unknown - 会员空间平台`），不会出现空白标题。
标题由 `RouteTitle` 在路由匹配时设置，页面 chunk 还在加载时标题已经正确。

## 测试与证据

```bash
pnpm test      # 38 个用例：AC1 7、AC2 6、AC4 9、外壳 11、AC3 构建产物 5
```

| 文件 | 覆盖 |
| --- | --- |
| `tests/auth.guard.test.tsx` | AC1：编码重定向、带查询串、登录后回跳、已登录直进、登录页公开 |
| `tests/permission.guard.test.tsx` | AC2：缺码进 403、全码放行、多码 AND、缺码不请求 chunk、公开页 |
| `tests/registry.conflict.test.tsx` | AC4：开发抛错与错误文案、外壳路径、嵌套路径、同模块重复、生产降级 |
| `tests/router.shell.test.tsx` | 标题、404、根路径跳转、菜单、basePath、配置归一化、骨架屏 |
| `tests/build.chunks.test.ts` | AC3：manifest 中每个懒加载页独立 chunk、主包不内联页面标记 |

`pnpm e2e` 生成 6 张截图与 `docs/checks/ac-states.log`（字段：AC、检查项、期望、实测、证据文件）。
截图为真实 Chromium 渲染，底部深色条是 e2e 注入的证据角标（`data-evidence-stamp`），显示当时的
`location.href` 与 UTC 时间，便于核对地址而不必相信图注。AC3 的证据是构建日志与 manifest 校验输出，
不是截图：`docs/checks/ac3-build.log` 与 `docs/checks/ac3-chunks.json`。

## 离线与对接点

- 运行期不发起任何跨域请求；`/api/config/runtime` 取不到就用 `public/config.js`，无第三方 SDK、无遥测。
- 登录：把 `src/auth/session.ts` 的 `signIn` 换成真实登录接口，返回体里取出 `user.permissions` 即可；
  守卫只读 `useSession()/usePermissions()`，不关心 token 存放方式。
- 权限码：`meta.permissions` 使用后端下发的字符串（示例：`workbench:dashboard:read`、`workbench:demo:read`），
  新增页面时与后端权限字典对齐。
- 菜单：`buildMenuItems` 从已注册路由推导，`hideInMenu` 的页面不出现；接真实菜单接口时可替换这一层。
- 国际化：`titleKey` 走 `src/locales/zh-CN.ts`，新增语言只需加一份字典。
