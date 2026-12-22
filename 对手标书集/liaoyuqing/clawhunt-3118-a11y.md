# 会员空间官网 · 无障碍改造（WCAG 2.1 AA）

ClawHunt 工单 3118 的交付代码：以 WCAG 2.1 AA 为目标完成官网全站无障碍改造，
并把无障碍要求固化为可重复执行的自动化检查。

站点包含 11 个路由，全部数据来自前端内置的虚构样例，不含任何真实企业或个人信息，
运行时也不向外部服务发送数据。

## 1. 环境与依赖

| 项目 | 版本 / 说明 |
| --- | --- |
| Node.js | 20 或更高（本机实测 26.13.1） |
| 包管理器 | npm 11（仓库带 package-lock.json） |
| 前端框架 | React 19 + TypeScript 5 + react-router-dom 7 |
| 组件库 | TDesign React 1.19（仅使用 Button 与 Tag） |
| 构建工具 | Vite 7 |
| 单元测试 | Vitest 3 + Testing Library + jsdom |
| 端到端测试 | Playwright 1.65（chromium） |
| 无障碍扫描 | @axe-core/playwright 4.14（本地 axe-core，不调用远程服务） |

浏览器依赖通过 Playwright 官方渠道安装：`npx playwright install chromium`。

## 2. 安装、启动与检查命令

```shell
npm install                # 安装依赖
npm run dev                # 启动开发服务器（监听 IPv6 回环地址，端口 5178）
npm run typecheck          # TypeScript 类型检查，退出码 0 表示通过
npm run test               # Vitest 单元测试
npm run build              # 类型检查 + 生产构建
npm run test:e2e           # Playwright 端到端测试（axe 扫描、键盘走查、结构检查、截图）
npm run axe                # 只跑 axe 扫描
npm run ci                 # 依次执行 typecheck、test、build、test:e2e
```

端到端测试会自行启动开发服务器，不需要手动先执行 `npm run dev`。

## 3. 目录结构

```
src/
  components/    SkipLink、SiteHeader、SiteFooter、PageHeader、FormField、FormGroup、ErrorSummary、SuccessPanel
  data/          site.ts（虚构内容数据）、routes.ts（11 个受检路由清单）
  api/           mock.ts（本地 mock 提交接口）
  pages/         11 个路由对应的页面组件 + 404 兜底
  styles/        global.css（设计令牌与全部样式，含对比度配对）
  test/          Vitest 单元测试
e2e/             axe.spec.ts、keyboard.spec.ts、keyboard-ac2.spec.ts、structure.spec.ts
public/img/      4 张自绘 SVG 场地插画
docs/evidence/   截图证据
docs/checks/     机器可读检查报告与人工键盘走查记录
scripts/         build-ac-states.mjs（由检查报告汇总 ac-states.log）
```

## 4. 对接点说明

本单无后端依赖。参观预约与入会申请的提交都走 `src/api/mock.ts`：
它在浏览器内存中生成受理编号（预约形如 `BK-2026-1001`、入会申请形如 `AP-2026-2001`），
不发起任何网络请求。接入真实后端时，只需替换该文件里的两个函数，
保持入参与返回值结构不变即可；表单层与无障碍属性不受影响。

## 5. 无障碍改造要点

- 每页第一个可聚焦元素是「跳到主要内容」链接，指向 `#main-content`，
  获得焦点时从屏幕外位移到可视区域并显示 3 像素焦点描边。
- 每页使用 `header` / `nav` / `main` / `footer` 四类地标，`main` 带 `id="main-content"` 与 `tabindex="-1"`。
- 每页恰好一个 `h1`，标题层级不跳级（相邻层级差不超过 1）。
- 表单控件都有关联的 `label`；错误汇总使用 `role="alert"` 并获得焦点，
  单个字段的错误文本通过 `aria-describedby` 与输入框关联，错误态用 `aria-invalid` 标记。
- 提交结果使用 `role="status"` 与 `aria-live="polite"` 播报，并在提交后获得焦点。
- 内容图片提供描述性替代文本；纯装饰的图形使用 `aria-hidden="true"` 与空的替代文本。
- 正文文字对比度不低于 4.5:1，大字与交互控件边界不低于 3:1，配对值由单元测试按 WCAG 公式计算。
- 页面在 200% 缩放下不产生横向滚动，正文也不丢失：`e2e/structure.spec.ts` 把 1280 CSS 像素宽的版式按 200% 缩放折算成 640 像素宽的布局视口，对 11 个路由逐条断言 `scrollWidth <= clientWidth`、`main` 内部不横向溢出，并断言 `h1` 与 `main` 的 `boundingClientRect` 宽高均大于 0、横向不越出 640 视口、`h1` 整体落在首屏内；实测横向溢出 0 像素，明细见 `docs/checks/reflow-report.json`。

## 6. 自动化检查与证据

| 检查 | 命令 | 产物 |
| --- | --- | --- |
| axe 扫描 11 个路由 | `npm run axe` | `docs/checks/axe-report.json` |
| axe 反向对照 | `npm run axe` | `docs/checks/axe-negative-control.json` |
| 标题与地标结构 | `npm run test:e2e` | `docs/checks/heading-report.json` |
| 200% 缩放重排（640 像素视口，11 个路由） | `npm run test:e2e` | `docs/checks/reflow-report.json` |
| 首次 Tab 跳过链接 | `npm run test:e2e` | `docs/checks/keyboard-skip-link.log` |
| 参观预约键盘走查 | `npm run test:e2e` | `docs/checks/keyboard-booking.log` |
| 入会申请键盘走查 | `npm run test:e2e` | `docs/checks/keyboard-apply.log` |
| 验收状态汇总 | `node scripts/build-ac-states.mjs` | `docs/checks/ac-states.log` |

`docs/checks/ac-states.log` 是五列文本表（AC / 状态项 / 期望 / 实测 / 证据文件），
每条截图类验收都有同值的文字记录，便于不渲染图片的环境直接核对。

## 7. 持续集成

`.github/workflows/ci.yml` 在每次推送与合并请求上执行：依赖安装 → 类型检查 →
单元测试 → 生产构建 → 端到端测试。端到端阶段会安装 chromium 并执行 axe 扫描，
一旦 11 个路由出现 serious 或 critical 级违规，CI 立即失败。

## 8. 证据截图与录屏

`docs/evidence/` 共 30 个文件（28 张 png + 2 段 webm）：

- `route-01-home.png` 至 `route-11-accessibility.png`：11 个路由的整页截图。
- `ac4-skip-link-first-tab.png`：首次按 Tab 后「跳到主要内容」链接可见。
- `ac4-skip-link-after-enter.png`：回车后焦点进入主内容区域。
- `ac2-booking-form-keyboard.png` / `ac2-booking-submitted.png`：参观预约键盘填写与提交成功。
- `ac2-apply-form-keyboard.png` / `ac2-apply-submitted.png`：入会申请键盘填写与提交成功。
- `reflow-200/reflow-200-route-01-home.png` 至 `reflow-200/reflow-200-route-11-accessibility.png`：11 个路由在 640 像素宽视口（1280 的 200% 缩放、整页高度）下的截图，逐张对应 `docs/checks/reflow-report.json` 中同路由的 `scrollWidth`、`h1` 与 `main` 矩形实测值。
- `ac2-booking-keyboard.webm`：参观预约整段键盘操作录屏（约 6 秒，vp9，960x600）。
- `ac2-apply-keyboard.webm`：入会申请整段键盘操作录屏（约 7 秒，vp9，960x600）。

录屏由 `e2e/keyboard-ac2.spec.ts` 录制（`test.use({ video: ... })`），每段对应的用例、录制时间、时长、末帧可见内容与逐步骤清单见 `docs/checks/keyboard-video.log`。

截图尺寸、录屏码率与耗时随机器不同而变化，可复现的判据以 `docs/checks/` 中的文本与 JSON 报告为准。