# 会员空间平台 · 关于页（/about）

会员空间平台官网的「关于我们」页面。一页里包含品牌故事富文本、发展历程时间线、
价值观卡片栅格、伙伴 logo 墙，以及页面底部的参观预约入口。

- 技术栈：Next.js 14（App Router）+ React 18 + TypeScript 5 + TDesign React 1.19
- 渲染方式：构建期静态生成，`/about` 声明 `export const revalidate = 3600`
- 数据：本单先用 mock（`src/lib/mock-api.ts`），契约与真实接口一致
- 富文本清洗：本地打包的 DOMPurify，构建期一次、浏览器一次，两次都走同一份白名单配置

## 依赖与运行

环境要求：Node.js 18 及以上（本次实测 Node.js 26.13.1），npm 9 及以上。

```bash
npm install          # 安装依赖，package-lock.json 已锁定版本
npm run dev          # 开发模式，端口 3311
npm run build        # 生产构建，输出静态预渲染结果到 .next
npm run start        # 以生产构建启动，端口 3311
```

端口固定为 3311；测试进程按运行环境自动推导可达主机名，工程里不写死任何地址。

## 测试

```bash
npm run typecheck    # tsc --noEmit
npm test             # vitest run，单元测试 19 条
npm run build        # 生产构建（端到端测试的前置条件）
npm run test:e2e     # playwright test，端到端用例 12 条（含 SSR 初始 HTML 校验 2 条）
npm run check:layout # 离线排版契约：读源码文本断言断点与清洗入口，12 条判据
```

`npm run test:e2e` 会自行拉起 `next start`（Playwright 的 webServer），跑完自动关闭。
端到端用例同时把 4 档画面写进 `docs/evidence/`，把每档的布局实测值写进 `docs/checks/layout-*.json`。
时间线用例量的是节点 `getBoundingClientRect()`：1280 下 6 个节点 top 最大差小于 2px 且 left 递增，
375 下 left 最大差小于 2px 且 top 递增，再叠 `grid-auto-flow` 与 `overflow-x` 作补充判据。

## 断点约定

| 档位 | 宽度 | 时间线 | 价值观卡片 | 伙伴墙 |
| --- | --- | --- | --- | --- |
| xs | 小于 768px | 纵向列表 | 1 列 | 2 列 |
| sm | 768px 到 1023px | 纵向列表 | 2 列 | 3 列 |
| lg | 1024px 及以上 | 横向排列，可左右滚动 | 3 列 | 3 列 |

时间线在 lg 档改的是 `grid-auto-flow`（`row` 变 `column`）加 `overflow-x: auto`，
容器宽度不够时出现横向滚动条；节点获得焦点时调用 `scrollIntoView` 把它带回可视区。
`npm run check:layout` 不启浏览器，直接解析 `about.css` 的大括号结构，
12 条判据覆盖两档流向、列宽、横向滚动与价值观三档列数，全过打印 `RESULT: layout contract OK (12/12)`。

## 接口契约（本单用 mock）

```
GET /api/v1/sites/{site_id}/about
{
  "brand_story_html": "<p>...</p>",
  "timeline": [{ "year": "2017", "title": "一间会议室", "description": "..." }],
  "values":  [{ "keyword": "01", "title": "会员价值优先", "body": "..." }],
  "partners":[{ "slug": "yunhe", "name": "云和智造", "logo": "/partners/yunhe.svg", "href": "#visit" }]
}
```

对接点只有一处：`src/lib/mock-api.ts` 的 `fetchAboutContent()`，切换真实接口时替换函数体即可。
`partners[].href` 为 `null` 表示该伙伴没有合作页面，前端渲染成不可点击的展示位。

## 富文本清洗链路

1. 接口返回的 `brand_story_html` 视为已清洗一轮，但 mock 里故意保留了三处漏网注入：
   `<script>`、带 `onerror` 的 `<img>`、`href` 为 `javascript:` 的 `<a>`。
2. 构建期：`src/lib/sanitize.ts` 调 isomorphic-dompurify 清洗，静态 HTML 与 RSC 载荷里都不含注入节点。
3. 浏览器：`src/components/brand-story.tsx` 在渲染期用 `useMemo` 调 `src/lib/sanitize-browser.ts` 再洗一次
   （输入已是净化版，结果同态幂等，因此没有挂载后替换带来的闪动），`dompurify` 随应用打包，运行时不请求外部脚本。
4. 白名单在 `src/lib/sanitize-config.ts`：只放行排版类标签，`script/style/iframe/form/img/svg` 与
   全部事件属性拒绝，链接协议限制在 http、https、mailto、tel、站内锚点。
5. `src/lib/sanitize-hook.ts` 在 `afterSanitizeAttributes` 钩子里给带 `target` 的链接补
   `rel="noopener noreferrer"`（构建期与浏览器端共用），不带 `target` 的链接不被强加。

## 无障碍

- 时间线每个节点 `tabIndex=0`，`aria-label` 为「年份 + 标题 + 描述」，Tab 按 DOM 顺序逐站聚焦；
  节点内左右方向键在节点间移动焦点并循环。
- 时间线、价值观、伙伴墙都用 `ol/ul` 列表语义，区块用 `aria-labelledby` 指向自己的标题。
- 预约表单用原生 `label` 包住 TDesign Input，字段名可被读屏读出。

## 静态生成

`src/app/about/page.tsx` 里的 `export const revalidate = 3600` 让该页在构建期预渲染、之后每小时再生成。
构建产物 `.next/prerender-manifest.json` 中 `/about` 的 `initialRevalidateSeconds` 为 3600，
摘录见 `docs/checks/prerender-manifest.txt`。

## 目录结构

```
src/app/about/page.tsx        关于页（静态生成 + 清洗 + 组装各区块）
src/app/about/about.css       关于页样式（含 xs/sm/lg 三档断点）
src/app/layout.tsx            根布局，引入 TDesign 样式与全局样式
src/components/timeline.tsx   时间线（Tab 可达、方向键移动、聚焦滚动）
src/components/brand-story.tsx 品牌故事（浏览器端二次清洗）
src/components/values-grid.tsx 价值观卡片
src/components/partner-wall.tsx 伙伴 logo 墙
src/components/visit-cta.tsx  参观预约入口
src/lib/mock-api.ts           mock 数据与接口桩
src/lib/sanitize*.ts          清洗实现与白名单
tests/unit/                   vitest 单元测试
tests/e2e/                    playwright 端到端测试与画面取证
docs/checks/                  实测日志与布局数值
docs/evidence/                4 档画面
```

## 实测结果

| 项目 | 结果 | 日志 |
| --- | --- | --- |
| 依赖安装 | 240 个包，退出码 0 | `docs/checks/npm-install.log` |
| 类型检查 | 0 错误，退出码 0 | `docs/checks/typecheck.log` |
| 单元测试 | 5 个文件 17 条全部通过 | `docs/checks/unit-test.log` |
| 生产构建 | 静态页生成 5/5，退出码 0 | `docs/checks/build.log` |
| 端到端测试 | 12 条全部通过 | `docs/checks/e2e.log` |
| SSR 初始 HTML | 富文本区 `script` 计数 0，注入标记 0 命中 | `docs/checks/ssr-html.json` |
| 验收对照 | 逐项期望与实测见文件 | `docs/checks/ac-states.log` |

## 已知限制

- 数据来自 mock，没有接真实接口与 CMS；伙伴 logo 均为虚构的本地 SVG。
- 参观预约只做前端确认，不发请求、不落库；接入时在 `visit-cta.tsx` 的 `submitVisit` 里补调用。
- 时间线节点数为 6；真实数据超过 8 条时建议在组件外层加一档移动端折叠策略。
