# 工作台认证页面（S2-IAM-021）

单页前端应用，覆盖身份认证全链路的六条路由：登录、二次验证、绑定身份验证器、首次改密、扫码回调绑定、账号激活。所有接口由 MSW v2 在浏览器内模拟，克隆仓库后无需后端即可启动、演示与自测。

## 技术栈

| 用途 | 选型 |
| --- | --- |
| 视图层 | React 18.3.1 + TypeScript 5.6.3 |
| 组件库 | TDesign React 1.12.1（`tdesign-react`）|
| 路由 | React Router 6.28.0（`MemoryRouter` 用于测试）|
| 构建 | Vite 5.4.11 |
| 测试 | Vitest 2.1.8 + Testing Library（RTL 16.1 + user-event 14.5 + jest-dom 6.6）+ jsdom 25 |
| 接口模拟 | MSW 2.7.0（组件测试走 `setupServer`，开发与演示走 `setupWorker`）|

## 快速开始

```bash
npm install          # 安装依赖
npm run dev          # 开发模式，终端会打印本地访问地址（默认 5173 端口）
npm test             # 组件测试（vitest run，非交互）
npm run typecheck    # tsc --noEmit
npm run build        # 类型检查 + 生产构建，产物在 dist/
npm run preview      # 预览生产构建（默认 4173 端口）
```

运行时要求 Node 20 或更高。本仓库在 Node 26.13.1 / npm 11.20.0 上完成验证，日志见 `docs/checks/`。

## 路由与对接点

| 路由 | 页面 | 关键交互 | 调用的接口 |
| --- | --- | --- | --- |
| `/login` | 登录 | 集团代码 + 登录名 + 密码；423 锁定倒计时；按配置渲染扫码入口 | `GET /iam/auth/config`、`POST /iam/auth/login`、`POST /iam/auth/qr/:provider/start` |
| `/login/totp` | 二次验证 | 6 位验证码分格输入、粘贴自动拆分并自动提交；恢复码登录；恢复码余量告警 | `POST /iam/auth/totp/verify`、`POST /iam/auth/totp/verify-recovery`、`GET /iam/auth/recovery-codes/remaining` |
| `/login/totp-setup` | 绑定验证器 | 二维码 + 手动密钥（默认脱敏）、确认绑定、一次性展示 10 个恢复码、下载 txt、「我已保存」勾选门禁 | `POST /iam/auth/totp/setup`、`POST /iam/auth/totp/setup/confirm` |
| `/login/change-password` | 首次改密 | 5 条规则实时校验、服务端 422 失败规则回显 | `POST /iam/auth/password/change` |
| `/login/qr-callback` | 扫码回调 | 授权码校验、未绑定身份引导绑定、绑定后建立会话 | `GET /iam/auth/qr/callback`、`POST /iam/auth/qr/bind` |
| `/activate` | 账号激活 | 激活令牌校验、设置密码并复用 5 条规则 | `GET /iam/auth/activate`、`POST /iam/auth/activate` |

接口基址由 `VITE_API_BASE` 提供，缺省为 `/api`；请求默认携带 `credentials: 'include'`，令牌存在时附加 `X-Access-Token` 头。Mock 覆盖 15 个端点，见 `src/mocks/handlers.ts`。

## 验收点与实现位置

| 验收点 | 实现 | 可复现证据 |
| --- | --- | --- |
| AC1：423 倒计时结束按钮恢复可点 | `src/pages/LoginPage.tsx` 的 `lockUntil` + 250ms 轮询，`remaining <= 0` 时清空锁定状态；按钮 `disabled={locked}` | 组件测试 `src/__tests__/login-lock.test.tsx`（3 例）；浏览器截图 `docs/screenshots/login-423-countdown.png` |
| AC2：粘贴 6 位自动拆分并提交 | `src/components/CodeInput.tsx` 的 `onPaste` 提取数字、逐格回填并触发 `onFilled`；`TotpPage` 收到满 6 位立即提交 | 组件测试 `src/__tests__/totp-paste.test.tsx`（4 例）|
| AC3：未勾选「我已保存」时继续按钮不可点 | `src/pages/TotpSetupPage.tsx` 的 `acknowledged` 状态控制 `disabled` | 截图 `docs/screenshots/login-recovery-unchecked.png`；组件测试 `src/__tests__/recovery-ack.test.tsx`（3 例）|
| AC4：访问令牌只存内存 | `src/auth/tokenStore.ts` 模块级变量，无任何 Web Storage 写入 | 组件测试 `src/__tests__/token-storage.test.tsx`（2 例）+ `src/__tests__/storage-guard.test.ts`（2 例）；真实浏览器 `docs/checks/ui-browser-walkthrough.log` |
| 首次改密 5 条规则实时校验 | `src/auth/passwordPolicy.ts` 规则表与后端 `failed_rules` 代码一一对应；`src/components/PasswordRules.tsx` 渲染 | 组件测试 `src/__tests__/change-password.test.tsx`（8 例）；截图 `docs/screenshots/login-change-password.png` |

五个规则代码与后端约定完全一致：`too_short`、`too_simple`、`contains_identity`、`weak_list`、`reused`。前端只做即时提示，最终判定以服务端 422 响应为准。

## 访问令牌只驻留内存（AC4）

`src/auth/tokenStore.ts` 只声明模块级变量，读取即从内存取：

```ts
let accessToken: string | null = null;
let expiresAt: number | null = null;

export const tokenStore = {
  set(token: string, expiresInSeconds: number): void {
    accessToken = token;
    expiresAt = Date.now() + expiresInSeconds * 1000;
  },
  get(): string | null {
    return accessToken;
  },
  clear(): void {
    accessToken = null;
    expiresAt = null;
  },
};
```

组件测试在完整登录链路（密码 → 二次验证 → 工作台）之后断言存储为空，并先确认令牌确实存在于内存，避免「没登录成功所以没存」的假通过：

```ts
const token = await signInCompletely();
expect(token).toMatch(/^at_mock_\d+$/);
expect(tokenStore.get()).toBe(token);
expect(window.localStorage.length).toBe(0);
expect(window.sessionStorage.length).toBe(0);
expect(dumpStorage(window.localStorage)).not.toContain(token);
expect(dumpStorage(window.sessionStorage)).not.toContain(token);
expect(document.cookie).not.toContain(token);
```

真实浏览器（Edge headless，全新配置目录）走完同一链路的实测结果，逐行记录在 `docs/checks/ui-browser-walkthrough.log`：

```text
fresh profile baseline: {"localStorageEntries":0,"sessionStorageEntries":0,"keys":[]}
after totp paste: /workbench
storage dump: {"path":"/workbench","localStorageKeys":[],"sessionStorageKeys":[],"localStorageEntryCount":0,"sessionStorageEntryCount":0,"cookieReadableLength":0,"tokenInStorage":false,"tokenState":"内存中存在（未落盘）","workbench":"已登录：示例运营专员（demo.operator）"}
```

`tokenState` 为「内存中存在（未落盘）」说明令牌确实签发并可用，而两种 Storage 的条目数为 0、`document.cookie` 不可读（续期凭据是 HttpOnly）。`src/__tests__/storage-guard.test.ts` 另外对 `src/` 做源码级扫描，禁止出现 Web Storage 写入与 `document.cookie` 赋值，令牌模块本身也不得声明持久化载体。

## 组件测试

```bash
npm test
```

8 个测试文件、33 个用例，原始输出保存在 `docs/checks/vitest.log`（文件前两行为执行的命令与退出码，其后为 `npx vitest run --reporter=verbose` 的原样输出；仅把绝对路径前缀归一化为仓库根 `.`，其余未做编辑）。末尾原文：

```text
 Test Files  8 passed (8)
      Tests  33 passed (33)
```

| 文件 | 覆盖内容 |
| --- | --- |
| `src/__tests__/login-lock.test.tsx` | 三次密码错误触发 423、倒计时文案与按钮禁用、归零后恢复可点、错误提示统一 |
| `src/__tests__/totp-paste.test.tsx` | 粘贴拆分、含空格与连字符的清洗、逐位输入满 6 位自动提交、错误后清空可重输 |
| `src/__tests__/token-storage.test.tsx` | 登录后两种 Storage 与 cookie 均无令牌、整页刷新后回到未登录态 |
| `src/__tests__/storage-guard.test.ts` | 源码级 Web Storage 写入门禁，以及令牌模块只含内存变量 |
| `src/__tests__/recovery-ack.test.tsx` | 恢复码一次性展示 10 个、未勾选时继续按钮禁用、勾选后可离开 |
| `src/__tests__/totp-setup.test.tsx` | 二维码渲染、手动密钥脱敏与显示、不足 6 位时确认按钮禁用 |
| `src/__tests__/change-password.test.tsx` | 5 条规则实时翻绿/翻红、前端拦截、服务端 422 回显、成功态 |
| `src/__tests__/qr-and-activate.test.tsx` | 扫码入口按配置渲染与跳转、绑定流程、激活令牌有效/失效、工作台内存令牌状态 |

## 证据文件

| 文件 | 说明 |
| --- | --- |
| `docs/checks/typecheck.log` | `tsc --noEmit` 输出与退出码 |
| `docs/checks/build.log` | `vite build` 输出（模块数、产物体积）|
| `docs/checks/vitest.log` | 33 个用例的逐条结果与汇总 |
| `docs/checks/ui-browser-walkthrough.log` | 真实浏览器端到端走查记录 |
| `docs/screenshots/login.png` | 登录页，含集团代码/登录名/密码与两个扫码入口 |
| `docs/screenshots/login-423-countdown.png` | 423 锁定态：橙色提示条「剩余 00:29」与置灰的「账号已锁定（00:29）」按钮 |
| `docs/screenshots/login-totp.png` | 二次验证页：6 个空验证码格、恢复码余量告警 |
| `docs/screenshots/login-totp-setup.png` | 绑定页：二维码、脱敏密钥、未填满时置灰的确认按钮 |
| `docs/screenshots/login-recovery-unchecked.png` | 恢复码页：10 个恢复码、未勾选的「我已保存以上恢复码」、置灰的「继续」 |
| `docs/screenshots/login-change-password.png` | 改密页：`Member#2026` 下 5 条规则里 `too_short` 为红、其余 4 条为绿 |
| `docs/screenshots/login-qr-callback.png` | 扫码回调未绑定态：绑定说明与三个输入项 |
| `docs/screenshots/activate.png` | 激活页：令牌有效时展示账号信息与 5 条规则 |
| `docs/screenshots/workbench.png` | 工作台：`token-state` 显示「内存中存在（未落盘）」 |

截图均为 1280×900 视口、单页无滚动的整屏截图，由无头 Edge 通过 CDP 直接 `Page.captureScreenshot` 生成，未做裁剪或后期处理。

## 目录结构

```text
src/
  api/        client.ts（fetch 封装）、iam.ts（15 个接口方法）、types.ts
  auth/       tokenStore.ts、session.ts、passwordPolicy.ts、navigation.ts
  components/ AuthLayout.tsx、PasswordRules.tsx、CodeInput.tsx
  pages/      六条路由页面 + WorkbenchPage.tsx
  mocks/      handlers.ts、server.ts（测试）、browser.ts（开发）、state.ts（fixture）
  test/       setup.ts、renderApp.tsx、webStorage.ts
  __tests__/  8 个测试文件
```

Mock 账号：`NS-1008` / `demo.operator` / `Initial#2026`（已绑定二次验证，验证码 `123456`，恢复码 `ABCD-EFGH`）；`NS-1008` / `first.login` / `Initial#2026`（首次登录需改密）；激活令牌 `act_demo_2026`。这些全部是虚构数据。

## 运行环境与已知边界

- 接口为本地 Mock：MSW 只在 `VITE_ENABLE_MOCK !== 'false'` 时动态加载；设置 `VITE_ENABLE_MOCK=false` 并配置 `VITE_API_BASE` 即可直接对接真实网关，构建产物中不会注册 Service Worker。
- 扫码登录只负责跳转到服务端返回的授权地址，第三方授权页与回调接收端不在本仓库范围。
- 恢复码下载使用 Blob + `a[download]`，在不支持该 API 的运行时静默跳过，不影响页面其它功能。
- 无设计稿可依，视觉按 TDesign 默认规范手写；截图作为像素级判据，页面内不含任何客户素材或真实人员信息。
- Node 24 及以上在 jsdom 环境会打印 `ExperimentalWarning: localStorage is not available ...` 的运行时提示（Node 自带的存储实现需显式启用），与业务代码无关；测试内通过 `src/test/webStorage.ts` 提供内存实现，测试仍全绿。
