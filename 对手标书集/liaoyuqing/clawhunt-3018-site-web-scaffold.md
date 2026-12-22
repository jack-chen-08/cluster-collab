# site-web · 会员空间平台官网（前端工程脚手架）

Next.js 14（App Router）官网骨架：11 条路由占位页、静态生成（SSG）为主、活动日历与预约时段客户端请求。
**本仓库只做脚手架与占位页，不含任何页面业务实现**；所有示例数据均为虚构数据，不含真实企业或个人信
息，页面与代码中不出现任何客户名称。

## 1. 环境要求

| 项目     | 版本                                             |
| -------- | ------------------------------------------------ |
| Node.js  | 20.x（CI 用 20，开发机实测 26.13.1）             |
| npm      | 10.x / 11.x                                      |
| 操作系统 | Windows / macOS / Linux 均可，CI 用 ubuntu-22.04 |

## 2. 环境变量表

| 变量                        | 必填 | 说明                                                       | 缺失时行为                                           |
| --------------------------- | ---- | ---------------------------------------------------------- | ---------------------------------------------------- |
| `NEXT_PUBLIC_SITE_API_BASE` | 是   | 站点接口基地址，页面所有接口地址都从它拼接（`lib/env.ts`） | `npm run build` 直接失败，退出码 1，错误信息含变量名 |
| `NEXT_TELEMETRY_DISABLED`   | 是   | 固定为 `1`，关闭 Next.js 构建与运行期遥测                  | 未设置时 Next.js 会尝试上报匿名构建信息              |

本地开发：

```bash
cp .env.example .env.local     # Windows: Copy-Item .env.example .env.local
# 按需修改 NEXT_PUBLIC_SITE_API_BASE，NEXT_TELEMETRY_DISABLED 保持为 1
```

## 3. npm scripts

| 命令                                        | 作用                                                             |
| ------------------------------------------- | ---------------------------------------------------------------- |
| `npm run dev`                               | 开发服务器（`next dev`）                                         |
| `npm run build`                             | 生产构建（`next build`），构建期校验 `NEXT_PUBLIC_SITE_API_BASE` |
| `npm start`                                 | 启动生产产物（`next start`）                                     |
| `npm run lint`                              | ESLint（`next lint --max-warnings=0`）+ Prettier 格式检查        |
| `npm test`                                  | Vitest 单测（29 个用例）                                         |
| `npm run typecheck`                         | `tsc --noEmit` 严格模式类型检查                                  |
| `npm run format`                            | Prettier 写入格式化                                              |
| `npm run har:capture` / `npm run har:check` | 录制 HAR / 校验 HAR 里的 host 白名单                             |
| `npm run shots`                             | 11 条路由 + 404 的占位页截图                                     |

## 4. 目录约定

```
app/                     路由（App Router），一目录一页
  layout.tsx             根布局：本地字体、全局样式、页头页脚
  page.tsx               / 首页占位
  about|spaces|events|industries|visit|join|privacy/
  spaces/[slug]/         空间详情（generateStaticParams 预渲染）
  events/[id]/           活动详情（generateStaticParams 预渲染）
  not-found.tsx          自定义 404
  error.tsx              路由级错误边界（自定义 500）
  global-error.tsx       根布局级兜底
  error-preview/         500 版式的可视验收入口（/error-preview）
  fonts.ts               next/font/local 本地字体声明
  globals.css            全局样式
components/              可复用组件（页头、页脚、占位提示、客户端日历/时段面板）
lib/                     环境变量校验（env.ts）、API 封装（api/）、mock 出口、路由清单
content/mock/            虚构 mock JSON（空间 / 活动 / 产业 / 预约时段）
public/fonts/            Inter + Noto Sans SC 的 woff2 与 SIL OFL 1.1 许可证
scripts/                 取证与自检脚本（截图、HAR、构建断言、接口桩）
tests/                   Vitest 用例
reports/                 本次交付的证据产物（截图、HAR、日志）
```

`lib/routes.json` 是 11 条路由的单一清单：页面存在性、截图、HAR 录制、构建断言都以它为输入，
避免多处手写路由导致口径漂移。

## 5. 启动与构建

```bash
npm ci                          # 或 npm install
npm run dev                     # http://127.0.0.1:3000

# 生产构建
$env:NEXT_PUBLIC_SITE_API_BASE='https://site-api.example.internal'   # PowerShell
export NEXT_PUBLIC_SITE_API_BASE=https://site-api.example.internal    # bash
$env:NEXT_TELEMETRY_DISABLED='1'
npm run build
npm start
```

构建成功时 `next build` 会列出 15 条 prerender 路由（9 条静态页 + 2 个动态段各 3 个实例）。

### 缺失环境变量时的行为（验收标准 3）

```bash
node scripts/check-build-fails-without-env.mjs
# [ac3] EXIT=1
# [ac3] 错误包含变量名 NEXT_PUBLIC_SITE_API_BASE: true
# [ac3] 命中行: Error: [site-web] 构建中止：必需环境变量 NEXT_PUBLIC_SITE_API_BASE 未设置或为空。…
```

校验点有两处、口径一致：`next.config.mjs` 在加载配置时中断构建（因此 `next build` 第一条命令就失败），
`lib/env.ts` 的 `resolveSiteApiBase()` 在运行期/测试里复现同一规则。

## 6. 测试与取证

```bash
npm test                                  # 29 passed
npm run lint                              # ESLint + Prettier 双检
node scripts/verify-routes.mjs            # 12 条路由 HTTP 状态与 H1（需先 npm start）
node scripts/screenshots.mjs              # 12 张占位页截图 → reports/screenshots
node scripts/verify-ac2.mjs               # 建产物 + 起接口桩 + 录 HAR + 校验 host 白名单
node scripts/check-build-fails-without-env.mjs   # 缺失环境变量时构建失败
node scripts/assert-build-output.mjs      # 构建产物里必须有 11 条路由
```

`verify-ac2.mjs` 之所以会重建产物：`NEXT_PUBLIC_*` 在构建期被内联进客户端 bundle，HAR 里的接口地址必须与
构建期一致，否则录到的是旧地址。它用 `scripts/mock-site-api.mjs` 把 `content/mock/*.json` 暴露成本地
`/site/*` 接口，从而让「活动日历」「预约时段」这两处客户端请求真实发生并被 HAR 记录。

## 7. 字体与外部资源

- 字体全部用 `next/font/local` 从 `public/fonts/` 打包，不使用 Google Fonts；
- Inter（SIL OFL 1.1）与 Noto Sans SC（SIL OFL 1.1）的许可证随字体一起入库；
- 不引任何境外 CDN 脚本、统计 SDK；`tests/no-foreign-assets.test.ts` 会对 `app/` `components/` `lib/`
  做域名黑名单与外链扫描，出现即测试失败；
- 站点运行时只请求 `NEXT_PUBLIC_SITE_API_BASE` 指向的接口（验收标准 2 用 HAR 复核）。

## 8. CI

`.github/workflows/ci.yml` 三个 job：`lint`（ESLint + typecheck）、`test`（Vitest）、`build`（next build +
构建产物路由断言 + 缺失变量构建失败断言）。push 到 `main` 与向 `main` 提 PR 都会触发。

## 9. 对接点（后续工单）

| 位置                   | 现状                                                   | 对接方式                                      |
| ---------------------- | ------------------------------------------------------ | --------------------------------------------- |
| `lib/api/events.ts`    | mock，客户端 GET `/site/events`、`/site/events/{id}`   | 后端提供同路径接口即可，无需改页面            |
| `lib/api/visit.ts`     | mock，客户端 GET `/site/visit-slots`                   | 同上                                          |
| `lib/api/spaces.ts`    | 封装就绪，页面暂用 `content/mock/spaces.json` 静态渲染 | 切换为 SSG 时的 `generateStaticParams` 数据源 |
| `content/mock/*.json`  | 虚构占位数据                                           | 接入真实数据后删除                            |
| `/join`、`/visit` 表单 | 仅流程说明与版式，无提交逻辑                           | 入会申请与到访预约工单实现                    |

## 10. 证据产物

`reports/` 下的 `ac1-*` ~ `ac4-*` 与 `summary.json` 是本仓库自带的实测记录，复现步骤见 `reports/README.md`。
