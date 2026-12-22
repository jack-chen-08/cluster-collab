# 运营工作台 · 前端工程脚手架（S2-WB-001）

可运行、可交付的前端工程骨架：**Vite 5 + React 18 + TypeScript 5（strict）+ TDesign React + React Router 6 + TanStack Query + Zustand**，配套 ESLint / Prettier / husky + lint-staged / Vitest + Testing Library + jsdom / MSW。

仓库只提供骨架与一个示例页（外加一个业务空态页、一个 404 页），不含任何业务实现；接口由 MSW 在浏览器与测试中接管，**没有后端也能完整运行**。

## 1. 技术栈与版本

| 分类 | 选型 | 版本 |
| --- | --- | --- |
| 构建 | Vite / @vitejs/plugin-react | 5.4.21 / 4.7.0 |
| 框架 | React / React DOM | 18.3.1 |
| 语言 | TypeScript（strict + noUncheckedIndexedAccess） | 5.7.3 |
| 组件库 | TDesign React | 1.15.9 |
| 路由 | React Router | 6.30.6 |
| 服务端状态 | TanStack Query | 5.108.7 |
| 客户端状态 | Zustand | 5.1.0 |
| 国际化 | i18next / react-i18next | 23.16.8 / 15.7.4 |
| 测试 | Vitest / @vitest/coverage-v8 / Testing Library / jsdom | 2.1.9 / 2.1.9 / 16.3.3 / 25.0.1 |
| 接口 Mock | MSW | 2.15.0 |
| 代码质量 | ESLint（flat config）/ Prettier / husky / lint-staged | 10.17.0 / 3.10.2 / 9.1.7 / 16.4.0 |

依赖版本全部钉死（不使用 `^`），配合 `pnpm-lock.yaml` 保证任何机器装出同一棵依赖树。

## 2. 环境要求

- Node.js **20.19.0 及以上**（`package.json` 的 `engines` 有约束；本仓库实测环境为 Node 26.13.1）
- pnpm **10 及以上**（脚手架按 pnpm 11 生成 lockfile 与 `pnpm-workspace.yaml`；实测 pnpm 11.28.5）
- 无需数据库、无需后端服务；端口默认 5173（`strictPort`，被占用会直接失败而不是换端口）

## 3. 快速开始

```bash
pnpm install
cp .env.example .env.local   # Windows: copy .env.example .env.local
pnpm dev
```

启动后浏览器打开终端打印的本地地址即可看到工作台外壳：左侧导航、顶部搜索与通知、示例页。`Ctrl + K`（macOS 为 `Cmd + K`）唤起命令面板，`Esc` 关闭。

## 4. 环境变量

环境变量只在 `src/utils/env.ts` 读取一次，其余模块统一从 `appEnv` 取值。`.env.example` 里只有非敏感项：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `VITE_APP_TITLE` | `Workbench` | 应用标题文案 |
| `VITE_API_BASE_URL` | `/api` | 请求层前缀，后端就绪后改为真实网关前缀 |
| `VITE_USE_MOCK` | `false`（`.env.example` 为 `true`） | 为 `true` 时由 MSW 接管接口请求 |

> `VITE_` 前缀变量会被打包进前端产物，因此这里只允许放非敏感配置；密钥类配置一律由后端持有。

## 5. 脚本

| 命令 | 作用 |
| --- | --- |
| `pnpm dev` | 启动开发服务器（5173） |
| `pnpm build` | 先 `tsc --noEmit` 做全量类型检查，再执行 Vite 生产构建（含产物体积报告） |
| `pnpm preview` | 预览 `dist/` 产物（4173） |
| `pnpm lint` | ESLint 检查全部源码，`--max-warnings 0` |
| `pnpm typecheck` | `tsc --noEmit` 类型检查 |
| `pnpm test` | Vitest 跑一遍测试 |
| `pnpm test:coverage` | Vitest + v8 覆盖率（text / html / lcov / json-summary） |
| `pnpm format` | Prettier 格式化 |
| `pnpm format:check` | Prettier 只检查不写入 |

## 6. 目录约定

### 6.1 仓库根目录

| 路径 | 用途 |
| --- | --- |
| `src/` | 应用源码，按 6.2 的分层组织 |
| `public/` | 原样拷贝到产物根的静态资源：`favicon.svg`、MSW 的 `mockServiceWorker.js` |
| `scripts/` | 仓库自用的 Node 脚本，目前只有 `prepare-husky.mjs`（无 `.git` 时跳过钩子安装，保证源码包解压也能 `pnpm install`） |
| `evidence/` | 本单验收命令的真实原始输出（安装 / 类型检查 / Lint / 测试 / 覆盖率 / 构建） |
| `.husky/` | Git 钩子：`pre-commit` 调 `lint-staged` |
| `index.html` | Vite 入口 HTML |
| `vite.config.ts` | 构建、别名、开发服务器与 Vitest（含覆盖率）配置 |
| `tsconfig.json` | TypeScript 严格模式配置与 `@/*` 路径别名 |
| `eslint.config.js` | ESLint 10 flat config |
| `pnpm-workspace.yaml` | pnpm 11 设置：允许 `esbuild`/`msw` 执行安装脚本、供应链冷却白名单 |
| `.prettierrc.json` / `.prettierignore` / `.editorconfig` | 格式化与编辑器一致性 |
| `.gitattributes` | `* -text`，固定 LF 换行，避免 Windows 上 CRLF 污染 diff |
| `.env.example` | 非敏感环境变量模板 |

### 6.2 `src/` 一级目录

| 目录 | 用途 |
| --- | --- |
| `src/app/` | 应用装配层：`App.tsx`（全局 Provider）、`router.tsx`（路由表）、`query-client.ts`（QueryClient 默认策略）、`styles.css`（壳层样式） |
| `src/layouts/` | 页面骨架布局：`WorkbenchLayout` 提供侧边导航、顶部搜索、通知入口、命令面板与 `Outlet` |
| `src/pages/` | 路由页面：示例页 `HomePage`、业务空态页 `ComingSoonPage`、`NotFoundPage`（骨架不实现业务页面） |
| `src/components/` | 与业务无关的通用展示组件：`PageHeader`、`StatusTag` |
| `src/features/` | 按业务能力切分的功能模块：`search`（全局搜索框）、`notifications`（通知入口）、`command-palette`（命令面板） |
| `src/services/` | 请求层与接口定义：`http.ts`（统一 `fetch` 封装与 `ApiError`）、`system.ts`（健康检查契约） |
| `src/stores/` | Zustand 全局客户端状态：`ui-store.ts`（侧边栏折叠、命令面板开关） |
| `src/i18n/` | i18next 初始化与 `locales/` 语言包（`zh-CN`、`en-US`） |
| `src/theme/` | 设计令牌：TDesign CSS 变量覆写与 `tokens.css` |
| `src/mocks/` | MSW：`handlers.ts`（接口 mock 契约）、`browser.ts`（浏览器 worker）、`server.ts`（测试用 server）、`data.ts`（假数据） |
| `src/utils/` | 无副作用工具：`env.ts`（环境变量读取）、`format.ts`（数字/时长/截断）、`cx.ts`（className 合并） |
| `src/test/` | 测试基础设施：`setup.ts`（jest-dom、i18n、浏览器 API stub、MSW 生命周期） |

路径别名 `@` 指向 `src/`（`vite.config.ts` 与 `tsconfig.json` 同步配置），因此 `import { x } from '@/features/search/SearchBox'` 在任何层级都可用。

## 7. 质量门禁

- **TypeScript**：`strict`、`noUncheckedIndexedAccess`、`noUnusedLocals`、`noUnusedParameters` 全开，`build` 前必过一次 `tsc --noEmit`。
- **ESLint 10 flat config**：`@eslint/js` + `typescript-eslint` recommended，`react-hooks` recommended（含 React 19 风格的 `set-state-in-effect` 等规则）、`react-refresh/only-export-components`、`consistent-type-imports`，并把 `no-console` 设为只允许 `warn`/`error`。
- **Prettier**：不含分号、单引号、行宽 100、LF。
- **husky + lint-staged**：提交时只对暂存文件跑 ESLint 与 Prettier。

## 8. Mock 与后端对接点

- 浏览器：`src/main.tsx` 在 `VITE_USE_MOCK=true` 时动态 `import '@/mocks/browser'` 并启动 worker（`public/mockServiceWorker.js`），因此 mock 代码不会进入主包，只作为独立分块按需加载。
- 测试：`src/test/setup.ts` 用 `msw/node` 的 `setupServer` 接管 fetch，`onUnhandledRequest: 'error'`——测试里出现未声明的请求会直接失败，避免假通过。
- 契约集中在 `src/mocks/handlers.ts`：目前只有一个 `GET {VITE_API_BASE_URL}/system/health`，返回字段见 `src/services/system.ts` 的 `HealthPayload`（`status` / `service` / `version` / `requestCount` / `checkedAt`）。
- 接真实后端时：把 `.env.local` 里的 `VITE_USE_MOCK` 改为 `false`，并把 `VITE_API_BASE_URL` 指向网关；接口路径与类型不需要改动，新接口按 `requestJson<T>()` 的写法加在 `src/services/` 下。

## 9. 验收自测（真实输出）

以下输出来自干净副本（复制仓库后排除 `node_modules`、`dist`、`coverage`、`.git`，再执行命令），完整日志见 `evidence/`。

### AC1 `pnpm install` 与 `pnpm build` 在干净环境成功

```text
$ pnpm install --frozen-lockfile
Packages: +421
Progress: resolved 421, reused 421, downloaded 0, added 421, done

dependencies:
+ @tanstack/react-query 5.108.7
+ i18next 23.16.8
+ react 18.3.1
+ react-dom 18.3.1
+ react-i18next 15.7.4
+ react-router-dom 6.30.6
+ tdesign-react 1.15.9
+ zustand 5.1.0

. prepare$ node scripts/prepare-husky.mjs
. prepare: [prepare] 当前目录不是 git 工作副本，跳过 husky 钩子安装。
. prepare: Done
Done in 1m 0.8s using pnpm v11.28.5
EXIT_CODE=0
```

```text
$ pnpm build
vite v5.4.21 building for production...
✓ 4219 modules transformed.
dist/index.html                            0.80 kB │ gzip:   0.38 kB
dist/assets/index-*.css                   20.54 kB │ gzip:   3.75 kB
dist/assets/vendor-tdesign-*.css         497.38 kB │ gzip:  51.26 kB
dist/assets/vendor-query-*.js             45.86 kB │ gzip:  14.20 kB
dist/assets/index-*.js                    65.72 kB │ gzip:  21.89 kB
dist/assets/vendor-react-*.js            195.24 kB │ gzip:  63.86 kB
dist/assets/vendor-tdesign-*.js          234.50 kB │ gzip:  71.24 kB
dist/assets/browser-*.js                 303.27 kB │ gzip: 100.72 kB
✓ built in 43.66s
EXIT_CODE=0
```

产物共 10 个文件、1,377,131 字节。其中 `browser-*.js` 是 MSW 的浏览器分块（`VITE_USE_MOCK=true` 时按需动态加载），不进入主流程首屏；TDesign 的 CSS/JS 单独成块，便于长期缓存。

### AC2 `pnpm lint` 与 `pnpm typecheck` 均为 0 错误

```text
$ pnpm typecheck   # tsc --noEmit，strict + noUncheckedIndexedAccess
EXIT_CODE=0
$ pnpm lint        # eslint . --max-warnings 0
EXIT_CODE=0
```

### AC3 `pnpm test` 通过，`pnpm test:coverage` 产出覆盖率报告

```text
$ pnpm test
 ✓ src/app/__tests__/App.test.tsx (1 test)
 ✓ src/components/__tests__/PageHeader.test.tsx (2 tests)
 ✓ src/features/command-palette/__tests__/CommandPalette.test.tsx (2 tests)
 ✓ src/features/search/__tests__/SearchBox.test.tsx (2 tests)
 ✓ src/pages/__tests__/HomePage.test.tsx (2 tests)
 ✓ src/pages/__tests__/NotFoundPage.test.tsx (1 test)
 ✓ src/services/__tests__/system.test.ts (2 tests)
 ✓ src/stores/__tests__/ui-store.test.ts (2 tests)
 ✓ src/utils/__tests__/format.test.ts (9 tests)

 Test Files  9 passed (9)
      Tests  23 passed (23)
EXIT_CODE=0
```

```text
$ pnpm test:coverage
Coverage report from v8
-------------------|---------|----------|---------|---------|-------------------
File               | % Stmts | % Branch | % Funcs | % Lines | Uncovered Line #s
-------------------|---------|----------|---------|---------|-------------------
All files          |   89.51 |    86.74 |      70 |   89.51 |
-------------------|---------|----------|---------|---------|-------------------
EXIT_CODE=0
```

覆盖率报告会同时写到 `coverage/`（`text`、`html`、`lcov`、`json-summary` 四种），用浏览器打开 `coverage/index.html` 即可查看逐文件明细。

### AC4 README 列出全部一级目录

见第 6 节：仓库根目录 12 项与 `src/` 下 12 个一级目录均已列出用途。

完整原始日志（含命令、耗时、`EXIT_CODE`）：`evidence/01-install.txt`、`02-typecheck.txt`、`03-lint.txt`、`04-test.txt`、`05-coverage.txt`、`06-build.txt`。

## 10. 测试环境说明

- jsdom 自带的 `AbortController` 与 Node 的 `fetch`（undici）不属于同一 realm，直接把 jsdom 的 `AbortSignal` 交给 `fetch` 会抛 `Expected signal to be an instance of AbortSignal`。`src/test/setup.ts` 在 `server.listen()` 之后包一层 `fetch`，测试环境剥掉 `signal`；请求层本身支持取消，浏览器环境下该分支正常工作。
- 示例页的连通性数据来自 MSW，因此 `pnpm test` 不依赖网络与后端；测试超时时间按 Vitest 默认值（5s），当前最慢用例约 1.1s。

## 11. 已知边界

- 只实现骨架与示例页，不包含任何业务页面、权限、路由守卫与真实接口。
- 导航只有“示例页 / 空态页”两个入口，用于验证布局嵌套与路由切换；新增页面时在 `src/app/router.tsx` 与 `src/layouts/WorkbenchLayout.tsx` 的 `NAV_ITEMS` 同步登记即可。
- `evidence/` 里的日志会随代码演进过期，复跑命令见第 9 节，重跑后覆盖即可。
