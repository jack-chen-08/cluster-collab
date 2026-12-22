# 工作台外壳 · Playwright 端到端、视觉与无障碍检查

一套可离线运行的工作台外壳（侧边导航 + 顶栏 + 命令面板 + 全局搜索 + 通知抽屉 + 表格分页），配套 Playwright 端到端测试、视觉快照与 axe-core 无障碍检查。所有接口由浏览器内 MSW（Service Worker）模拟，不依赖任何后端服务，克隆后可完全离线复现。

## 技术栈

| 层 | 选型 |
| --- | --- |
| 框架 | React 18.3.1 + TypeScript 5.6.3 |
| 构建 | Vite 5.4.11（`vite preview` 作为测试用的静态服务器） |
| 路由 | react-router-dom 6.28.0 |
| 接口模拟 | msw 2.7.0（浏览器 Service Worker，`src/mocks/handlers.ts`） |
| 测试 | @playwright/test 1.56.1（Chromium + WebKit） |
| 无障碍 | axe-core 4.10.2 + @axe-core/playwright 4.10.1 |

界面组件为自研的 ARIA 实现（命令面板 `role=listbox`/`option`、抽屉 `role=dialog aria-modal`、搜索框 `role=combobox`），未引入 TDesign 等组件库，以便无障碍基线与视觉快照保持确定性。若需接入 TDesign，替换点在 `src/components/` 下的同名组件：`SideNav`/`Header`/`GlobalSearch`/`CommandPalette`/`NotificationBell`/`MobileNavDrawer`/`Pagination`，页面与测试通过 `data-testid` 与语义角色解耦，无需改动 `e2e/` 用例。

## 环境要求

- Node.js 20 或以上（CI 用 22）
- pnpm 10 或以上（仓库在 pnpm 11 下验证）
- 首次运行需下载浏览器：`pnpm exec playwright install chromium webkit`（Linux CI 追加 `--with-deps`）

## 快速开始

```bash
pnpm install                 # 安装依赖（仓库已含 pnpm-lock.yaml，可用 --frozen-lockfile）
pnpm exec playwright install chromium webkit
pnpm e2e                     # 构建 + 启动预览 + 两个引擎全量跑测（一条命令完成）
```

`pnpm e2e` 等价于 `pnpm build && playwright test`：构建产物进 `dist/`，Playwright 的 `webServer` 自动以 `pnpm run preview` 起静态服务（端口 4311，`--strictPort`），跑完后自动关闭。

其他命令：

| 命令 | 作用 |
| --- | --- |
| `pnpm build` | 类型检查（`tsc --noEmit`）+ 生产构建 |
| `pnpm typecheck` | 仅类型检查 |
| `pnpm e2e:chromium` / `pnpm e2e:webkit` | 只跑单个引擎 |
| `pnpm e2e:spec` | 只跑测试（不重新构建，要求 `dist/` 已存在） |
| `pnpm a11y` | 独立 axe 检查脚本，输出 `docs/checks/a11y-report.json` 与 `docs/checks/a11y-summary.log` |
| `pnpm visual:mutation` | 视觉快照反向对照：故意改动布局间距，验证快照会失败并留下对照图 |

## 端口约定

测试专用端口为 **4311**，`preview` 脚本显式绑定回环 IPv4 并加 `--strictPort`。之所以不用 Vite 默认的 4173，是因为该端口常被本机其他服务占用，且 `vite preview` 默认只绑 IPv6 回环，与 Playwright 访问的 IPv4 回环不一致会导致连接超时。若 4311 被占用，请同时修改 `package.json` 的 `preview` 脚本与 `playwright.config.ts` 的 `PORT`。

## 测试结构

```
e2e/
  01-auth-redirect.spec.ts        场景 1  未登录重定向 → 登录后回跳
  02-permission.spec.ts           场景 2  无权限菜单隐藏 + 直访 /403
  03-command-palette.spec.ts      场景 3  ⌘K/Ctrl+K 命令面板，拼音首字母检索
  04-global-search-keyboard.spec.ts 场景 4 全局搜索下拉，键盘选中跳转
  05-notifications.spec.ts        场景 5  通知抽屉标记已读，角标递减
  06-theme-persistence.spec.ts    场景 6  深色模式刷新后保持
  07-locale-switch.spec.ts        场景 7  切换英文后菜单与分页文案变化
  08-mobile-drawer.spec.ts        场景 8  375px 宽度导航变抽屉
  09-error-boundary.spec.ts       场景 9  渲染异常兜底界面 + 重试
  10-multi-tab-logout.spec.ts     场景 10 同上下文双页，一页退出另一页回登录页
  a11y.spec.ts                    5 个页面的 axe 检查（WCAG 2.1 A/AA）
  visual.spec.ts                  1440px 主布局视觉快照（阈值 0.2%）
  helpers.ts                      登录态注入、账号口令、修饰键适配
  visual.spec.ts-snapshots/       视觉基线（home-1440-chromium-win32.png）
```

用例之间通过 `seedSession(page, 'admin' | 'member')` 在页面脚本执行前写入 `localStorage` 登录态；演示账号 `admin` / `member`，口令 `demo1234`，令牌 `tok-admin` / `tok-member` 均只存在于 MSW 模拟层。

配置要点（`playwright.config.ts`）：`retries: 1`、`trace: 'retain-on-failure'`、`screenshot: 'only-on-failure'`、`locale: 'zh-CN'`、`timezoneId: 'Asia/Shanghai'`、`expect.toHaveScreenshot.maxDiffPixelRatio: 0.002`；报告输出 `docs/reports/html`（HTML）与 `docs/reports/results.json`（JSON）。

### 视觉快照维护

基线按平台命名（Playwright 默认追加 `-win32` / `-linux` 等后缀）。当前基线在 Windows + Chromium 下生成，因此 CI 使用 `windows-latest`，避免跨平台字体渲染差异造成误报。更换操作系统或字体环境后，用 `pnpm exec playwright test e2e/visual.spec.ts --project=chromium --update-snapshots` 重新生成基线，并连续跑两次确认稳定。

反向对照（证明快照测试真的会失败）：`pnpm visual:mutation` 会把 `src/styles/tokens.css` 中的 `--wb-sider-width` 从 232px 改为 280px、重新构建并运行快照，期望失败并把 `-actual.png` / `-diff.png` / `-expected.png` 归档到 `docs/evidence/`；随后自动还原源码、重新构建并复跑，期望恢复通过。脚本退出码 0 表示两个方向都符合预期。

## 无障碍检查

`e2e/a11y.spec.ts` 用 `@axe-core/playwright` 对登录页、首页、设置页、搜索结果页、403 页执行 WCAG 2.1 A/AA 规则集，断言不存在 `serious` / `critical` 级问题，并把每页结果写入 `docs/checks/axe/*.json`。`pnpm a11y` 是等价的独立脚本（直接用 axe-core 注入页面），额外产出汇总报告 `docs/checks/a11y-report.json` 与 `docs/checks/a11y-summary.log`，便于归档与人工复核。

## 构建与测试产物

| 路径 | 内容 |
| --- | --- |
| `docs/reports/html/` | Playwright HTML 报告（`pnpm exec playwright show-report docs/reports/html` 打开） |
| `docs/reports/results.json` | 机器可读结果（已 gitignore） |
| `docs/checks/pnpm-e2e.log` | 一次全量 `pnpm e2e` 的控制台输出留档 |
| `docs/checks/a11y-*.{json,log}` | axe 检查结果 |
| `docs/checks/visual-mutation.log` | 视觉反向对照记录 |
| `docs/evidence/visual-mutation-*.png` | 反向对照的期望图、实际图与差异图 |

## 持续集成

`.github/workflows/e2e.yml` 在 push / pull_request / 手动触发时运行：`windows-latest` + Node 22 + pnpm 11，执行 `pnpm install --frozen-lockfile` → `pnpm exec playwright install chromium webkit` → `pnpm e2e`，并把 `docs/reports/html` 作为 artifact 上传（保留 14 天）。失败时 Playwright 的 trace 与截图在 `test-results/` 中，由 runner 日志定位。

## 目录结构

```
src/
  main.tsx            先启动 MSW 再渲染，保证首屏请求即被拦截
  App.tsx             主题/语言/登录态 Provider 与路由（/login 独立，其余在 ProtectedShell 内）
  nav.ts              导航项定义与命令面板检索（含拼音首字母关键词）
  components/         AppShell、Header、SideNav、GlobalSearch、CommandPalette、NotificationBell、MobileNavDrawer、Pagination、ProtectedShell、RequirePermission、ErrorBoundary
  pages/              Login、Home、Members、Resources、Settings、SearchResults、Forbidden、Admin、NotFound、Dashboard
  lib/                类型、i18n 文案、会话存取、请求封装
  state/              auth / theme / locale 三个 Provider
  mocks/              MSW 数据与 handlers
  styles/             tokens.css（设计变量）与 app.css（布局与组件样式）
scripts/
  a11y-audit.mjs      独立 axe 检查
  visual-mutation.mjs 视觉快照反向对照
```

## 已知约定

- 路由：`/login` 公开；`/`、`/dashboard`、`/members`、`/resources`、`/settings`、`/search`、`/403` 需登录；`/admin` 额外要求 `system:manage` 权限。
- 会话存 `localStorage.wb.session`（`{ token, user }`），退出登录会清除并广播到其他标签页，因此场景 10 中第二个页面会自动回到登录页并带 `?redirect=`。
- 命令面板支持中文名与拼音首字母（如 `hygl` → 会员管理），`Esc` 关闭，无匹配显示空态。
- 主题与语言分别写 `localStorage`（`wb.theme`、`wb.locale`），刷新后保持；深色主题通过 `html[data-theme='dark']` 切换变量。
