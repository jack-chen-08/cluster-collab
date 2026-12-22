# 会员空间平台 · 官网活动详情页（/events/[id]）

官网活动详情页：展示活动信息，报名统一引导到会员小程序（桌面端小程序码 / 移动端跳转小程序链接），会员专享活动引导入会，已结束活动隐藏全部报名入口，并提供纯前端生成的 .ics 日历文件。

技术栈：Next.js 15（App Router，静态生成）+ React 19 + TypeScript；测试：Vitest（jsdom 渲染）+ Playwright。

## 目录

```text
src/app/events/[id]/page.tsx   详情页与 generateStaticParams / dynamicParams=false
src/app/not-found.tsx          活动不存在时的 404 页
src/app/join/page.tsx          入会申请落地页（跳转目标）
src/components/EventDetail.tsx 页面主体（双分支报名面板 + CSS 媒体查询、添加到日历）
src/lib/enrollment.ts          报名入口展示规则（纯函数，四种分支）
src/lib/ics.ts                 .ics 生成（纯函数、白名单字段、CRLF、时区、折行）
src/lib/time.ts                按活动时区格式化时间与名额状态
src/lib/data/events.ts         活动 mock 数据（5 条，覆盖全部展示分支）
src/lib/mock/mini-program.ts   【接口桩】mini_program_link，对接 S3-MINI
src/lib/mock/qrcode.ts         小程序码 mock（确定性 SVG data URI）
public/img/*.svg               封面图
tests/unit/*.test.ts(x)        Vitest 用例（39 项）
tests/e2e/*.spec.ts            Playwright 用例（7 项，截图写入 docs/screenshots）
docs/checks/                   机器可读证据（ac-states.tsv、sample-evt-101.ics、static-checks.log）
docs/screenshots/              状态截图
```

## 安装与运行

```bash
npm install          # Node 20+，本项目在 Node 26.13.1 / Windows 上实测
npm run build
npm start            # 访问 /events/evt-101（端口默认 3000，可用 E2E_PORT 覆盖）
```

视口切换不做任何 JS 判定：`/events/[id]` 的静态 HTML 里同时渲染桌面分支（`data-testid=enroll-desktop`：小程序码 + 扫码说明）与移动分支（`data-testid=enroll-mobile`：跳转按钮或退化二维码），组件内内联一小段样式 `.enroll-mobile{display:none}` 与 `@media (max-width:899px){.enroll-desktop{display:none}.enroll-mobile{display:block}}`；脚本执行前首帧就已是正确分支。

「当前时间」由 `SITE_DEMO_NOW` 决定（默认 `2026-12-10T10:00:00+08:00`），用于稳定判定活动是否已结束，截图与测试因此可复现。

## 测试

```bash
npm run typecheck                # tsc --noEmit
npm test                         # Vitest：39 项
npm run build                    # 静态生成 5 个活动页 + 404
node scripts/static-checks.cjs   # 产物级检查：静态路径、无 fallback、已结束页无报名入口
npx playwright install chromium  # 首次需要浏览器
npx playwright test              # 端到端 + 截图（需先 build，webServer 起 next start）
```

e2e 分 desktop / mobile 两个 project（移动端用例只扫入 mobile）。若本机只有完整版 Chromium（没有 Playwright 的 headless_shell），配置已设 `headless: false`，需在有图形界面的环境跑。

## mock 与对接点

| 位置 | 现在 | 对接时替换为 |
| --- | --- | --- |
| `src/lib/mock/mini-program.ts` | `fetchMiniProgramLink(eventId)` 返回 mock 链接 | 调小程序模块的链接生成接口（S3-MINI），签名不变 |
| `src/lib/mock/qrcode.ts` | 由活动 id 生成确定性 SVG data URI | 小程序模块下发的小程序码图片 URL |
| `src/lib/data/events.ts` | 内存 mock 活动 | 中台活动服务的服务端读取（S1-PROTO 接口） |
| `/join` | 静态落地页 | 入会申请模块的正式表单 |

## 约束

- 只用虚构测试数据，不含任何真实企业或个人信息。
- .ics 只写标题、起止时间、空间名称，不含报名号、链接、参会人等报名字段。
- 不引入任何第三方 SDK，不向外部发送数据。
