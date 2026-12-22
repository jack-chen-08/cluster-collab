# 会员空间平台 · 工作台外壳（BasicLayout / BlankLayout）

Vite + React 18 + TypeScript + TDesign React 的可运行宿主工程，交付「会员空间平台」工作台外壳：
侧边导航、顶栏（折叠按钮 / 面包屑 / 搜索插槽 / ⌘K / 通知插槽 / 空间切换 / 用户菜单）、内容区与页脚，
以及空白布局（登录页、404）。品牌素材见 `public/brand/logo.svg`（示例图形，可按品牌规范替换）。

## 快速开始

```bash
npm ci            # 按 package-lock.json 安装（复现用；首次安装也可 npm install）
npm run dev        # 开发服务器（默认 5173 端口）
npm run build      # 生产构建，产物在 dist/
npm run preview    # 预览构建产物（4173 端口）
npm test           # Vitest + jsdom，21 条用例
npm run typecheck  # tsc --noEmit
```

一次跑完全部验收证据（会先做类型检查、单测、构建，再跑真浏览器用例与截图）：

```bash
npx playwright install chromium   # 首次需要安装浏览器
npm run verify
```

`npm run verify` 依次执行 `typecheck → test → build → evidence:screenshots → evidence:states`。

## 布局尺寸（唯一来源 `src/layouts/constants.ts`）

| 项 | 值 | 说明 |
| --- | --- | --- |
| 侧栏展开宽度 | 232px | 内联 width，便于断言与截图测量 |
| 侧栏折叠宽度 | 64px | 折叠后只留图标 |
| 顶栏高度 | 64px | sticky，含折叠按钮、面包屑、插槽、空间切换、用户菜单 |
| 内容区内边距 | 24px | `<main data-testid="app-content" data-padding="24">` |
| 页脚高度 | 44px | 构建版本号 + 构建时间 |
| 自动折叠断点 | < 1024px | 进入时强制折叠，不影响宽屏下的手动偏好 |
| 抽屉断点 | < 768px | 侧栏移入 Drawer，顶栏出现汉堡按钮 |

折叠状态写入 `localStorage['member-space.sidebar-collapsed']`（`'1'` / `'0'`），刷新后恢复。
当前空间写入 `localStorage['member-space.site-id']`，所有业务请求经 `src/api/http.ts` 的 `request()` 统一带上 `X-Site-Id`。

## 顶栏插槽

业务方无需改布局代码，注册组件即可插入顶栏；返回值为注销函数：

```tsx
import { registerHeaderSlot } from './layouts/header-slots';

const dispose = registerHeaderSlot('notification', NotificationBell); // 通知位
registerHeaderSlot('search', GlobalSearch);                          // 替换默认搜索框
dispose(); // 注销
```

可用的插槽名：`search`（有默认实现，按 ⌘K / Ctrl+K 聚焦）、`notification`（宿主在 `src/extensions/index.ts` 注册了通知铃铛示例）。

## 面包屑

由路由 `handle.meta.title` 自动生成，最多 4 级；超过 4 级时保留首级与末 3 级，中间显示省略号。
每一级都是可点击按钮，点击调用 `navigate(path)` 返回对应层级。示例：

- `/resources/suppliers/SUP-2048` → 资源对接 / 供应商库 / 供应商详情（3 级）
- `/resources/suppliers/SUP-2048/contracts` → 追加「合同与附件」（4 级）

## 目录

```text
src/
  api/        spaces（空间）、site-store（X-Site-Id 来源）、http（统一请求）、mock（浏览器内 mock）
  layouts/    BasicLayout、BlankLayout、SideNav、HeaderBar、Breadcrumbs、SiteSwitcher、UserMenu、header-slots
  pages/      工作台首页、资源对接、供应商库/详情/合同、知识库、SOP、设置、登录、404
  router/     routes.tsx（路由表与 meta）、route-meta.ts
  tests/      AC1–AC4、插槽、响应式、尺寸常量
scripts/      screenshots.mjs（四宽度截图）、ac-states.mjs（真浏览器逐条验收）
evidence/     测试与浏览器证据（日志、JSON、截图）
```

## 验收证据（`evidence/`）

| 文件 | 内容 |
| --- | --- |
| `evidence/npm-ci.log` | `npm ci` 真实安装输出（255 个包，退出码 0） |
| `evidence/vitest.log` | `npm test` 原始输出（21 passed） |
| `evidence/typecheck.log` | `npm run typecheck` 退出码 0 |
| `evidence/build.log` | `npm run build` 体积输出 |
| `evidence/ac-states.log` | Playwright chromium 逐条 AC 结果 |
| `evidence/screenshots.log` | 四宽度截图命令与测量值 |
| `evidence/browser-metrics.json` | 各宽度实测侧栏/顶栏/内边距/面包屑与请求日志 |
| `evidence/screenshots/desktop-1440.png` | 1440px 工作台 |
| `evidence/screenshots/laptop-1024.png` | 1024px（折叠断点边界，仍展开） |
| `evidence/screenshots/tablet-768.png` | 768px（自动折叠为 64px） |
| `evidence/screenshots/mobile-375.png` | 375px（汉堡 + 抽屉导航） |

![1440px 工作台](evidence/screenshots/desktop-1440.png)

![375px 抽屉导航](evidence/screenshots/mobile-375.png)

## 数据与接口约定

- 工作台数据：`GET /api/v1/workbench/summary`，请求头 `X-Site-Id`，按空间返回不同指标；切换空间后页面自动重新请求。
- 空间列表：`GET /api/v1/me/spaces`（当前由 `src/api/spaces.ts` 提供 3 个演示空间）。
- 演示环境用 `src/api/mock.ts` 在浏览器内拦截 `/api/`，真实后端就绪后删除 `installMockFetch()` 一行即可。
- 金额一律以「分」存整数，展示时用 `src/lib/format.ts` 的 `formatCents` 换算。

## 构建信息

页脚版本号与构建时间由构建期常量注入（`vite.config.ts` 的 `define`）：

```bash
APP_VERSION=1.0.0 APP_BUILD_TIME=2026-01-01T00:00:00.000Z npm run build
```

未设置时分别回退到 `1.0.0` 与构建时刻。

## 说明

- 仓库内数据（空间、供应商、合同、账号）均为虚构演示数据，不含真实客户信息。
- 测试用 jsdom 无法测量真实像素，尺寸断言在 `npm test` 中断言常量与内联宽度，真实像素由 `evidence/screenshots.log` 与 `browser-metrics.json` 提供。
