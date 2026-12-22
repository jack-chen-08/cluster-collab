# 会员空间平台 · 官网首页（工单 3032 / S4-SITE-008）

Next.js 14 App Router + TypeScript（strict）实现的官网首页：hero → highlight_stats → featured_events → space_teaser → join_cta 纵向区块，
构建时静态生成、`revalidate = 600` 增量再生，数据先用仓库内 mock JSON。

> 全部内容为虚构演示数据（虚构企业名/活动/空间），不含任何真实客户名称或个人信息。

## 快速开始

```bash
npm install            # 依赖（registry 可用 npmmirror）
npm run typecheck      # tsc --noEmit
npm test               # vitest run（5 个文件、24 个用例）
npm run build          # next build（静态产物）
npx next start -p 3032 # 起生产服务，AC1/AC4 取证需要它
```

## 目录

```
app/
  page.tsx                 首页：区块顺序 + null/degraded 隐藏（revalidate=600, force-static）
  layout.tsx               根布局（lang=zh-CN、skip-link、viewport）
  globals.css              全部样式（含 4 档断点与 prefers-reduced-motion 兜底）
  events/[id]/page.tsx     活动详情占位页（卡片点击目标）
  spaces/[slug]/page.tsx   空间详情占位页（卡片点击目标）
  join/page.tsx            入会引导落点
  preview/degraded/        降级预览页：直接吃 mock/site-home.degraded.json
components/
  ResponsiveImage.tsx      srcSet/sizes + 显式宽高 + priority(eager/fetchpriority=high)
  CountUp.tsx              视口内计数动画；prefers-reduced-motion 直接落终值
  sections/*.tsx           hero / highlight_stats / featured_events / space_teaser / join_cta
lib/
  types.ts                 GET /api/site/home 数据契约
  sections.ts              isSectionVisible()：null / degraded / 空列表 -> 隐藏
  links.ts                 eventHref()/spaceHref()：详情路由段白名单 + encodeURIComponent 归一化
  site-data.ts             getSiteHome()：SITE_API_BASE_URL 有值走接口，否则回落 mock
mock/site-home.json        正常数据；mock/site-home.degraded.json 降级数据
tests/*.test.ts(x)         vitest + jsdom（24 用例：首页/区块/计数/响应式图/路由归一化）
tools/capture.mjs          4 档截图 + DOM 溢出断言 + HAR
tools/lighthouse.mjs       移动端 Lighthouse（3 次取 Performance 中位数），JSON/HTML 报告
tools/run-evidence.mjs     一次性跑出 reports/ac1..ac5.log
reports/                   AC 证据（ac*.log、summary.json、截图、HAR、Lighthouse 报告）
```

## 详情路由链接（`lib/links.ts`）

卡片 href 不在组件里用模板串硬拼，统一走 `eventHref(id)` / `spaceHref(slug)`：

| 输入 | 处理 | 输出示例 |
| --- | --- | --- |
| 命中 `[A-Za-z0-9._~-]{1,64}` | 原样拼进路径 | `evt-2026-spring` → `/events/evt-2026-spring` |
| 结构安全但含特殊字符 | `encodeURIComponent` 转义 | `a/b` → `/events/a%2Fb`；`pod?x=1` → `/spaces/pod%3Fx%3D1` |
| 空串 / 纯空白 / 超 64 字符 | 回落首页 | `""` → `/` |
| 含 `://`、`..`、`//`、``、`:`（含 `javascript:` 等 scheme）或控制字符 | 回落首页 | `../etc/passwd` → `/` |

这样即使后端下发的 `events[].id` / `spaces[].slug` 被污染，也不会拼出跨段跳转、查询串注入或 `javascript:` 伪协议链接；
对应用例见 `tests/links.test.ts`（10 个用例，含两个组件级断言）。
## 数据与对接点

`GET /api/site/home` 返回体见 `lib/types.ts` 的 `SiteHome`：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `generated_at` | ISO 时间串 | 数据生成时间 |
| `site` | `{ org_id, site_id, name }` | 站点标识（UUID 与统一业务表一致） |
| `hero` | `HeroSection \| null` | 横幅：eyebrow/title/subtitle/两个 CTA/背景图 |
| `highlight_stats` | `{ title, stats[] } \| null` | 数字条：`value` 为整数，`prefix`/`suffix`/`note` 可选 |
| `featured_events` | `{ title, subtitle, events[] } \| null` | 活动卡片，`events[].id` 为 UUID |
| `space_teaser` | `{ title, subtitle, spaces[] } \| null` | 空间卡片，`spaces[].slug` 为路由段 |
| `join_cta` | `{ title, body, cta, note } \| null` | 入会引导 |
| `degraded` | `string[]` | 后端降级名单，命中的区块不渲染 |

对接时只改 `lib/site-data.ts`：设置环境变量 `SITE_API_BASE_URL`（例如 `http://127.0.0.1:8000`），
`getSiteHome()` 会 `fetch` 该地址的 `/api/site/home` 并带上 `next: { revalidate: 600 }`；
接口不可用或未配置时自动回落 `mock/site-home.json`，构建不中断。

### 区块可见性规则（`lib/sections.ts`）

1. 数据整体为 `null` → 全部隐藏；
2. 区块字段为 `null`/`undefined` → 隐藏该区块；
3. 区块键出现在 `degraded` → 隐藏该区块；
4. 列表型区块（活动/空间/数字）列表为空 → 隐藏（不留空壳）；
5. 活动区块被隐藏时，hero 里指向 `#featured-events` 的次级 CTA 一并摘掉，避免死锚点。

任何一条命中都只是「不渲染」，页面不抛错（`app/page.tsx` 无 try/catch 需求，判定是纯函数）。

### 字段/事件映射

| 数据字段 | UI 元素 | 交互 |
| --- | --- | --- |
| `hero.image` | `<ResponsiveImage priority>` → `loading=eager` + `fetchpriority=high` | — |
| `hero.primary_cta.href` | 主按钮 | → `/join` |
| `highlight_stats.stats[].value` | `<CountUp>` | 进入视口 35% 后 1200ms easeOutCubic；`prefers-reduced-motion: reduce` 直接终值 |
| `featured_events.events[].id` | 卡片链接 | → `/events/{id}` |
| `space_teaser.spaces[].slug` | 卡片链接 | → `/spaces/{slug}` |
| `join_cta.cta.href` | 底部主按钮 | → `/join` |

## 测试

```bash
npm test     # 14 passed
```

| 用例 | 覆盖 |
| --- | --- |
| `tests/home-page.test.tsx` | 区块顺序；**featured_events=null 不渲染活动区块**；degraded 隐藏；空列表隐藏；hero 优先加载；卡片链接路由 |
| `tests/reduced-motion.test.tsx` | **reduced-motion 下直接终值、不请求 rAF、不注册 IntersectionObserver**；未开启时进入视口才启动动画 |
| `tests/sections.test.tsx` | `isSectionVisible` 纯函数边界（null/undefined/degraded/空数组） |
| `tests/responsive-image.test.tsx` | `srcSet` 生成、priority 与 lazy 属性 |

## 证据（reports/）

| 文件 | 内容 |
| --- | --- |
| `ac1.log` | 4 档截图脚本输出：每档 status/clientWidth/scrollWidth/overflowX/越界元素数 |
| `ac2.log` | AC2 用例真实输出 |
| `ac3.log` | AC3 用例真实输出 |
| `ac4.log` | Lighthouse 移动端分数 |
| `ac5.log` | tsc / vitest / next build 全量门禁 |
| `summary.json` | AC → 命令 → 输出 → 结论 |
| `screenshots/home-{375,768,1280,1920}.png` | 4 档全页截图 |
| `screenshots/home-degraded-1280.png` | 降级预览页截图 |
| `har/home-*.har` | 4 档网络 HAR |
| `lighthouse-mobile.report.{json,html}` | Lighthouse 移动端报告 |

复现：

```bash
npm install
npx next build
npx next start -p 3032 &        # 另开终端
node tools/run-evidence.mjs     # 出 reports/ac1..ac5.log
```

`tools/lighthouse.mjs` 默认复用 Playwright 的 Chromium（`%LOCALAPPDATA%\ms-playwright\chromium-1255\chrome-win64\chrome.exe`），
也可用 `CHROME_PATH` 指定本机 Chrome。

## 已知边界

- 活动/空间详情页与 `/join` 为待接入页，等对应工单的接口；对接点见 `lib/site-data.ts`。
- 图片为仓库内 SVG 示意图，接入真实素材时替换 `public/images/*` 与 mock 的 `image/sources` 即可。
- 未做 i18n 与暗色主题，不在本单范围。