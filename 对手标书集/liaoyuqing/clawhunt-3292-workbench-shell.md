# 会员空间平台 · 工作台外壳（S2-WB-003）

登录页、令牌静默刷新与多标签页登录态同步。React 18 + TypeScript + TDesign + Vite，认证接口由 MSW 提供 mock。

## 快速开始

```bash
npm ci            # 安装依赖（锁定 package-lock.json）
npm run dev       # 本地开发，MSW 拦截 /api/*
npm run typecheck # tsc --noEmit
npm test          # Vitest，AC1–AC5 全部断言
npm run build     # 类型检查 + 生产构建
```

演示账号（虚构数据）：`demo.member / Demo#2026`（全权限）、`readonly.member / Demo#2026`（只读）、`locked.member / Demo#2026`（锁定，返回 ACCOUNT_LOCKED）。

## 目录结构

```
src/
  api/http.ts              401 单飞刷新 + 重放；ApiError 错误码
  api/authApi.ts           login / refresh / me / logout
  auth/store.ts            内存会话（access token 只在闭包里）
  auth/hooks.ts            useAuth() / usePermission(code)
  auth/broadcast.ts        BroadcastChannel 封装（可注入假实现）
  auth/sessionSync.ts      跨标签页 login / logout 处理
  auth/tokenLifecycle.ts   过期前 60 秒静默刷新排期
  auth/useIdleTimeout.ts   空闲超时 + 倒计时
  auth/storageGuard.ts     Storage 令牌扫描（AC5 断言复用）
  app/sessionRuntime.ts    统一退出流程（清状态 + 清缓存 + 广播 + 跳转）
  app/App.tsx              路由与标签页装配
  pages/LoginPage.tsx      登录页
  pages/WorkbenchPage.tsx  工作台
  mocks/                   MSW handlers（/api/auth/*、/api/workbench/orders）
  test/                    Vitest 用例与假 BroadcastChannel
docs/evidence/             实跑日志
```

## 与 S2-IAM 身份权限模块的接口对接点

| 方法 | 路径 | 请求 | 响应 | 前端约定 |
| --- | --- | --- | --- | --- |
| POST | /api/auth/login | `{ account, password }` | `{ access_token, expires_in, user }` | token 只进内存；同时下发 httpOnly refresh cookie |
| POST | /api/auth/refresh | 无 body，依赖 refresh cookie | `{ access_token, expires_in }` | 401 单飞调用；失败即会话过期 |
| GET | /api/auth/me | `Authorization: Bearer <token>` | `{ user_id, display_name, org_id, site_ids, roles, permissions }` | 401 时刷新后重放一次 |
| POST | /api/auth/logout | 无 body | 204 | 前端无论成败都完成本地退出 |

错误码约定：`INVALID_CREDENTIALS` / `ACCOUNT_LOCKED` / `TOO_MANY_ATTEMPTS` / `CAPTCHA_REQUIRED` / `REFRESH_INVALID` / `TOKEN_EXPIRED`；未知错误码回落为通用提示。
refresh cookie 必须为 `HttpOnly; Secure; SameSite=Lax`，前端不读不写，仅通过 `credentials: 'include'` 携带。

## 运行时配置

部署时由 `public/runtime-config.js` 注入 `window.__APP_RUNTIME_CONFIG__`，优先级：运行时配置 > `VITE_*` 构建期变量 > 默认值。

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| idleTimeoutMinutes | 30 | 无操作多少分钟后进入空闲提示 |
| countdownSeconds | 60 | 空闲提示出现后的自动退出倒计时 |
| refreshLeadSeconds | 60 | access token 过期前多少秒静默刷新 |

## 验收对照

| AC | 断言位置 | 用例 |
| --- | --- | --- |
| AC1 并发 401 只刷一次并重放 | src/api/http.ts | src/test/ac1-refresh-single-flight.test.ts |
| AC2 刷新失败跳 /login?redirect= | src/app/sessionRuntime.ts | src/test/ac2-refresh-failed-redirect.test.tsx |
| AC3 跨标签页退出广播 | src/auth/sessionSync.ts | src/test/ac3-broadcast-logout.test.tsx |
| AC4 空闲超时倒计时退出 | src/auth/useIdleTimeout.ts | src/test/ac4-idle-timeout.test.tsx |
| AC5 Storage 无 access token | src/auth/storageGuard.ts | src/test/ac5-token-storage.test.tsx |

## 安全要点

- access token 只存在于 `src/auth/store.ts` 的模块闭包中，不落 localStorage / sessionStorage / cookie，也不进 React state 快照。
- 401 刷新用单飞 Promise，避免多个并发请求各自刷新导致 refresh token 轮换失效。
- 退出统一走 `endSession()`：清内存状态 → `queryClient.clear()` → 广播 → 跳转，避免上个账号的缓存数据泄漏到下一个账号。
