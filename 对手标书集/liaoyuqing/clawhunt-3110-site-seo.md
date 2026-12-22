# 会员空间平台 · 官网 SEO 技术实现（3110）

Next.js App Router 站点，演示会员空间平台的官网在**元信息、结构化数据、sitemap、robots 与 404** 四方面的技术实现。
仓库内所有空间、活动、会员与联系方式均为**虚构测试数据**，不对应任何真实企业或个人信息。

## 1. 目录结构

```text
repo/
├─ README.md                    本文件：运行、测试、对接点与技术选型
├─ docs/
│  ├─ checks/                   六份真实命令证据日志（首行 # command:，末行 # exit code:）
│  │  ├─ typecheck.log          npx tsc --noEmit
│  │  ├─ lint.log               npm run lint
│  │  ├─ unit.log               npx vitest run
│  │  ├─ build.log              npm run build
│  │  ├─ e2e.log                npx playwright test --reporter=line
│  │  └─ seo-checks.log          node scripts/seo-checks.mjs
│  └─ seo-samples/              四类 JSON-LD 的实际输出样例
│     ├─ organization.json      首页 Organization
│     ├─ about-page.json        关于页 AboutPage
│     ├─ place.json             空间详情 Place
│     └─ event.json             活动详情 Event
└─ site-web/                    Next.js 14 应用（App Router + React 18 + TypeScript）
   ├─ app/
   │  ├─ layout.tsx             根布局，generateMetadata 设定 metadataBase
   │  ├─ (site)/layout.tsx      站点外壳：导航与页脚
   │  ├─ (site)/page.tsx        首页，generateMetadata + Organization JSON-LD
   │  ├─ (site)/about/          关于页，输出 AboutPage JSON-LD
   │  ├─ (site)/spaces/         空间列表 + 详情（Place JSON-LD、notFound 分支）
   │  ├─ (site)/events/         活动列表 + 详情（Event JSON-LD）
   │  ├─ (site)/visit/          参观预约；visit/manage 为预约管理页（generateMetadata + noindex）
   │  ├─ (site)/apply/          入会申请表单桩
   │  ├─ preview/[slug]/        预览页（noindex，仅带 preview_token 时可看草稿）
   │  ├─ not-found.tsx          404 页面，自带 noindex 声明
   │  ├─ sitemap.ts             生成 sitemap.xml
   │  └─ robots.ts              生成 robots.txt
   ├─ components/JsonLd.tsx     统一的 JSON-LD 注入组件（转义 <，防脚本提前闭合）
   ├─ lib/
   │  ├─ site.ts                站点名、站点地址、默认分享图的读取与绝对地址拼接；生产缺配抛错
   │  ├─ types.ts               空间/活动/页面记录的类型定义（均含可选 og_image）
   │  ├─ format.ts              日期、容量等展示格式化
   │  ├─ mocks/content.ts       内容接口的 mock 实现（含 getPageByPath，对接点见第 4 节）
   │  └─ seo/
   │     ├─ metadata.ts         buildMetadata：title/description/canonical/Open Graph
   │     ├─ page-metadata.ts    已发布页面元信息：按路径取 og_image 后交给 buildMetadata
   │     ├─ public-routes.mjs   公开地址唯一推导来源（页面 + 已发布空间 + 公开活动）
   │     ├─ public-routes.d.mts 推导模块的类型声明
   │     ├─ jsonld.ts           四类结构化数据构造函数
   │     └─ window.ts           sitemap 活动时间窗（-6 个月 ~ +12 个月）计算
   ├─ data/seed.json            虚构种子数据：6 个已发布空间、1 个草稿、6 个页面、6 场活动；页面与活动可带 og_image
   ├─ public/                   默认图、空间图、4 张页面图与 3 张活动图（脚本生成的 PNG）
   ├─ scripts/
   │  ├─ make-og.mjs            生成 9 张分享图 PNG（零依赖，用 node:zlib 手写）
   │  ├─ seo-checks.mjs         自起生产服务并断言的 SEO 检查脚本（动态公开路由）
   │  └─ collect-checks.mjs     依次执行六条命令并写出 docs/checks/*.log（注入 .env.example 演示值）
   └─ tests/
      ├─ unit/                  Vitest 单元测试（metadata/jsonld/sitemap/robots/数据筛选/站点配置/公开路由/页面元信息）
      └─ e2e/                   Playwright 端到端测试（seo.spec.ts 覆盖四条验收）
```

## 2. 环境变量

| 变量 | 用途 | 示例 |
| --- | --- | --- |
| `NEXT_PUBLIC_SITE_NAME` | 站点名，拼在 title 尾部 | 云栖会员空间 |
| `NEXT_PUBLIC_SITE_URL` | 站点绝对地址，canonical / sitemap / robots 的基准 | https://www.member-space.example |
| `NEXT_PUBLIC_DEFAULT_OG_IMAGE` | 缺省分享图路径 | /og-default.png |

仓库只提交 `.env.example`（演示值），真实取值一律从环境变量读取；本地覆盖时复制成 `.env.local`，该文件已在 `.gitignore` 中。
`NEXT_PUBLIC_SITE_NAME` 与 `NEXT_PUBLIC_SITE_URL` 在生产环境（`NODE_ENV=production`）是必配项：缺失或为空白时，`lib/site.ts` 直接抛出 `Missing required environment variable in production: <变量名>`，避免 canonical、sitemap 与 Open Graph 静默指向演示域名。
开发与测试环境（`next dev`、Vitest、Playwright）保留演示缺省值，克隆后不配置也能直接开发与跑单元测试。`next build` 与 `next start` 属于生产模式，构建前必须显式提供这两个变量；`npm run collect` 会自动从 `.env.example` 注入演示值（已存在的进程环境变量优先）。密钥类配置不进仓库。

## 3. 运行与测试

安装依赖（在 `site-web/` 下）：

```powershell
npm install
```

| 命令 | 说明 | 预期结果 |
| --- | --- | --- |
| `npm run dev` | 开发服务器 | 输出 `Ready in` 并监听 3100 |
| `npm run typecheck` | 类型检查 | 无输出，退出码 0 |
| `npm run lint` | ESLint（零警告策略） | 退出码 0 |
| `npm test` | Vitest 单元测试 | `Tests  71 passed (71)` |
| `npm run build` | 生产构建 | `✓ Compiled successfully`，10 个静态页 |
| `npx playwright test` | 端到端测试（自动起生产服务，端口 3100；AC1 动态遍历 17 条公开地址） | `32 passed` |
| `npm run checks` | SEO 断言脚本（自动起生产服务，默认端口 3110，可用 `CHECK_PORT` 覆盖） | `RESULT: 89 checks passed, 0 failed` |
| `npm run collect` | 依次跑上述六项并写 `docs/checks/*.log` | 六份日志末行均为 `# exit code: 0` |

端到端与断言脚本都会自己启动 `next start`，因此跑之前先执行一次 `npm run build`，并在构建环境里提供 `NEXT_PUBLIC_SITE_NAME` 与 `NEXT_PUBLIC_SITE_URL`（例如先在 PowerShell 中 `$env:NEXT_PUBLIC_SITE_NAME='云栖会员空间'`、`$env:NEXT_PUBLIC_SITE_URL='https://www.member-space.example'`）。`npm run collect` 已内置这一步。
端到端固定使用端口 3100；SEO 断言脚本默认端口 3110，可用环境变量 `CHECK_PORT` 覆盖。本机端口已被占用时请改端口或先停掉占用进程。

## 4. 对接点（mock 说明）

内容层全部收敛在 `site-web/lib/mocks/content.ts`，页面与 sitemap 只依赖这几个函数：

| 函数 | 语义 | 真实后端对接建议 |
| --- | --- | --- |
| `getPublishedPages()` | 全部已发布静态页面（路径、更新时间、变更频率、权重、可选 og_image） | GET /api/pages?status=published |
| `getPageByPath(path)` | 按路径取已发布页面记录（含 og_image），未命中返回 null | GET /api/pages/{path}，404 时返回 null |
| `getPublishedSpaces()` | 全部已发布空间 | GET /api/spaces?status=published |
| `getSpaceBySlug(slug)` | 按 slug 取已发布空间，未命中返回 null | GET /api/spaces/{slug}，404 时返回 null |
| `resolveSpaceForView(slug, token)` | 详情页取数：未发布空间仅在 token 与记录一致时可见 | 服务端校验预览令牌 |
| `getPublicEvents(from, to)` | 时间窗内的公开活动 | GET /api/events?from=&to=&visibility=public |
| `getEventBySlug(slug)` | 按 slug 取公开活动 | GET /api/events/{slug} |

替换方式：新建 `lib/content/client.ts` 实现同签名函数，把 `lib/mocks/content` 的导入改成它即可，页面与 `sitemap.ts` 不需要改动。真实后端上线时，`lib/seo/public-routes.mjs` 的输入也应改为同一数据源，保证 e2e 遍历集合与页面可见性一致。
种子数据用**相对天数**（`starts_in_days`/`ends_in_days`）而不是绝对日期，保证任意时间跑测试，sitemap 的活动集合都稳定。

## 5. 技术选型说明

- **Next.js 14 App Router**：`generateMetadata`、`app/sitemap.ts`、`app/robots.ts`、`notFound()` 都是该版本的原生能力，不需要额外依赖，也就能保证「真实 404 状态码」而不是前端软跳转。
- **不引入第三方 SEO SDK**：元信息与结构化数据都是几十行纯函数，自己实现可控、可测、无外发请求，符合「不向境外发送数据」的要求。
- **Vitest 做单元、Playwright 做端到端**：单元测试锁定 `buildMetadata`/`jsonld` 的纯函数行为；端到端测试从 HTTP 层验证状态码、canonical 数量、sitemap 集合与 robots 规则，避免只测实现不测结果。
- **动态渲染详情页**：详情页用 `export const dynamic = 'force-dynamic'`，保证 404 与 noindex 在每次请求时按真实数据判定；静态页在构建期定型，减少运行时开销。
- **sitemap 时间窗**：活动只纳入「过去 6 个月 ~ 未来 12 个月」，由 `lib/seo/window.ts` 统一计算，页面与测试共用同一份逻辑，避免两处口径漂移。
- **各页 generateMetadata**：全部 10 个 `page.tsx` 与根布局都只通过 `generateMetadata` 输出元信息，不再使用静态 `export const metadata`（单元测试遍历 `app/` 强制约束）。title 统一为「页面标题 | 站点名」，站点名取 `NEXT_PUBLIC_SITE_NAME`；canonical 基于 `NEXT_PUBLIC_SITE_URL` 拼绝对地址；description 必填。
- **分享图来源**：`PublishedPage`、`EventRecord`、`SpaceRecord` 都可带 `og_image`。空间详情读空间记录的 `og_image`；7 个静态页经 `buildPublishedPageMetadata` 按路径取页面记录的 `og_image`；活动详情读活动记录的 `og_image`。任一记录未配置时回落到 `NEXT_PUBLIC_DEFAULT_OG_IMAGE`（默认 `/og-default.png`）。同一取值也用于 JSON-LD 的 `image`。`npm run assets` 生成默认图、1 张空间图、4 张页面图、3 张活动图共 9 张 1200×630 PNG。
- **公开地址动态推导**：`lib/seo/public-routes.mjs` 从 `data/seed.json` 生成全部公开地址 = 6 个已发布页面 + 6 个已发布空间详情 + 5 个公开活动详情 = 17 条；草稿空间与非公开活动不在其中。公开活动的「可访问」以 `is_public` 为准，因此含 sitemap 时间窗之外、仍可匿名访问的 3 场活动（`supply-chain-match`、`legacy-founder-night`、`next-year-expo`）。Playwright（`tests/e2e/constants.ts`）与 `scripts/seo-checks.mjs` 共用该模块，逐页断言恰好 1 个 canonical、description 非空、title 与 og:image，并在日志打印访问地址数；不再维护手写地址表。
- **预览令牌的抓取规则**：草稿既可通过 `/preview/{slug}?preview_token=…` 访问，也保留原有的 `/spaces/{slug}?preview_token=…`（返回 200 且带 noindex，无令牌或令牌错误仍是真实 404）。`app/robots.ts` 除 `Disallow: /visit/manage` 与 `Disallow: /preview` 外，输出两条查询参数规则 `Disallow: /*?preview_token=`（令牌为首个参数）与 `Disallow: /*&preview_token=`（令牌为后续参数），覆盖所有路径下的令牌预览地址；公开无参数地址仍允许抓取。单元测试与 e2e 用 robots 最长匹配求值验证这些 URL 被禁止。

## 6. 验收对照

| 验收项 | 实现位置 | 证据 |
| --- | --- | --- |
| 每页恰好 1 个 canonical、description 非空 | `lib/seo/metadata.ts` + 各页 `generateMetadata`（页面记录 `og_image` 经 `lib/seo/page-metadata.ts`） | e2e AC1（从种子动态生成的 17 条公开路由，逐页断言并打印访问数）、seo-checks AC1（同一来源、89 项断言） |
| sitemap.xml 覆盖全部已发布空间与公开活动 | `app/sitemap.ts` + `lib/mocks/content.ts` | e2e AC2、seo-checks AC2（15 条 URL） |
| 不存在的空间返回真实 404 | `app/(site)/spaces/[slug]/page.tsx` 的 `notFound()` | e2e AC3、seo-checks AC3（每个目标连访 3 次） |
| /visit/manage 与预览页 noindex、robots.txt Disallow（含 preview_token 查询参数规则） | `app/(site)/visit/manage/`、`app/preview/[slug]/`、`app/robots.ts`（`PREVIEW_QUERY_DISALLOWS`） | e2e AC4（断言两条规则并求值匹配草稿令牌预览 URL）、seo-checks AC4、`tests/unit/robots.test.ts` |

## 7. 虚构数据声明

`data/seed.json` 中的空间名、活动名、地址、联系电话、邮箱、示例排期全部为虚构，仅用于演示与测试；页面页脚也标注了这一点。
