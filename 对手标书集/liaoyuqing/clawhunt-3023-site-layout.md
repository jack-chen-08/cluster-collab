# site-web 公共布局组件（SiteHeader / SiteFooter / Button / Card / SectionTitle / Tag）

会员空间平台官网（site-web）的全站公共组件与设计令牌。React 19 + TypeScript + Vite，样式全部由 `src/styles/tokens.css` 里的 12 个 CSS 变量驱动；组件本身不写任何颜色字面量，改一个 `--color-primary` 就能让全站 primary 按钮、品牌字标、强调标签一起换色。

## 1. 依赖与运行环境

| 项 | 版本/说明 |
| --- | --- |
| Node.js | 20 及以上（本单实测 26.13.1） |
| npm | 10 及以上（本单实测 11.20.0） |
| 运行时依赖 | react 19.2、react-dom 19.2 |
| 开发依赖 | vite 7、typescript 5.9、vitest 3、jsdom 26、@testing-library/react 16、storybook 9.1、playwright-core 1.55 |
| 外部服务 | 无。不连数据库、不连后端、不引用任何第三方 CDN 或境外字体服务 |
| 浏览器（仅取证脚本需要） | 本机 Chromium 内核浏览器（Edge 或 Chrome）；可用 `BROWSER_EXECUTABLE` 指定可执行文件 |

安装（在仓库根目录执行）：

```bash
npm install
```

预期输出：末尾出现 `added N packages` 与退出码 0。

## 2. 常用命令与预期结果

```bash
npm run typecheck      # tsc --noEmit，无输出即通过，退出码 0
npm test              # vitest run，8 个测试文件 33 个用例全绿，退出码 0
npm run build         # vite build，产物在 dist/，退出码 0
npm run build-storybook   # 静态 Storybook 产物在 storybook-static/，仅本地，不上传境外托管
npm run storybook     # 本地 Storybook 开发服务器，按终端提示的地址打开
npm run dev           # 本地演示页，按终端提示的地址打开（默认端口 5173）
node scripts/shots.mjs            # 需要先 build-storybook：生成 6 个组件的 22 张状态截图
node scripts/hamburger-check.mjs  # 需要先 build-storybook：375px 汉堡开合与 Esc 关闭实机断言
node scripts/token-swap-shots.mjs # 改 --color-primary 前后对比截图，跑完自动还原 tokens.css
```

三个取证脚本会启动一个只绑定回环地址的临时静态服务器，端口随机，运行结束即关闭；它们只用于生成 `docs/evidence/` 下的截图与 `docs/checks/` 下的日志，不参与构建。

## 3. 目录结构

```text
src/
  components/
    SiteHeader/    页头：Logo、6 项主导航、当前页高亮、小于 992px 折叠汉堡、Esc 关闭
    SiteFooter/    页脚：站内导航、ICP 与公安备案号槽位、隐私政策、版权年份取当年
    Button/        primary / secondary / ghost，loading 与 disabled
    Card/          卡片：媒体区、内容区、底部操作区，可交互态
    SectionTitle/  段落标题：eyebrow、描述、层级、对齐、右侧操作
    Tag/           标签：neutral / accent / outline，可关闭
  styles/tokens.css   12 个设计令牌（唯一颜色来源）
  styles/global.css   基础排版与容器
  styles/demo.css     演示页布局（仅演示页使用）
  lib/currentYear.ts  版权年份取值函数
  lib/viewport.ts     992px 折叠判定
  lib/css-guard.ts    样式字面量颜色扫描器（测试用）
  hooks/useNarrowViewport.ts  视口宽度订阅
  config/site.ts      导航项与站点文案
scripts/              截图与实机校验脚本
docs/checks/          命令输出与逐条检查日志
docs/evidence/        截图证据
```

## 4. 设计令牌与品牌替换方法

`src/styles/tokens.css` 的 `:root` 里是全部 12 个令牌，当前是品牌模块（S3-BRAND）令牌未到位时的灰阶基线值：

| 令牌 | 当前值 | 用途 |
| --- | --- | --- |
| `--color-primary` | `#3f3f46` | primary 按钮底色、品牌字标、强调标签、当前页下划线 |
| `--color-primary-strong` | `#27272a` | primary 按钮悬停/按下 |
| `--color-on-primary` | `#ffffff` | 主色上的文字 |
| `--color-text` | `#18181b` | 正文 |
| `--color-text-muted` | `#52525b` | 次要文字 |
| `--color-surface` | `#ffffff` | 卡片与页头底色 |
| `--color-border` | `#d4d4d8` | 描边与分隔线 |
| `--font-size-h1` | `40px` | 一级标题（窄视口自动乘 0.72） |
| `--font-size-h2` | `28px` | 二级标题 |
| `--font-size-body` | `16px` | 正文与按钮 |
| `--space-unit` | `8px` | 间距基数，倍数用 `calc()` 派生 |
| `--radius-control` | `8px` | 控件圆角，容器用 `calc()` 派生 |

替换步骤：

1. 拿到品牌模块交付的令牌表后，只改 `src/styles/tokens.css` 的 `:root` 取值，不改任何组件样式。
2. `npm test` 仍应全绿；`src/styles/tokens.test.ts` 会校验令牌恰好 12 个、`--color-primary` 只声明一次、组件样式里没有写死颜色。
3. `node scripts/token-swap-shots.mjs` 会用「改前 / 改后」两组截图与逐元素 computed style 证明 primary 按钮全部跟随（脚本跑完会把 `tokens.css` 还原成运行前的原文）。
4. 新增品牌色阶时请扩展 `:root` 变量而不是在组件里写色值，否则令牌测试会失败。

## 5. 组件接口

```ts
SiteHeader  { items?, currentId?, brandName?, brandShort?, sticky?, defaultOpen?, onNavigate? }
SiteFooter  { items?, brandName?, brandShort?, icp?, police?, privacyHref?, privacyLabel? }
Button      { variant?: 'primary' | 'secondary' | 'ghost', size?: 'md' | 'lg', loading?, block?, ...buttonProps }
Card        { tone?: 'surface' | 'muted', interactive?, media?, footer?, as?: 'article' | 'div' | 'li' }
SectionTitle{ title, eyebrow?, description?, level?: 1 | 2 | 3, align?: 'left' | 'center', action?, titleId? }
Tag         { tone?: 'neutral' | 'accent' | 'outline', size?: 'sm' | 'md', onDismiss?, dismissLabel? }
```

`src/index.ts` 统一导出，宿主页面按需引入：`import { SiteHeader, SiteFooter, Button } from './src'`。

## 6. 无障碍与交互约定

- 汉堡按钮带 `aria-expanded`、`aria-controls` 与中英文可读的 `aria-label`（打开/关闭主导航），展开时 `aria-busy` 之外不改变语义。
- 菜单展开后焦点留在触发按钮，按 Esc 收起并把焦点交还按钮；窄视口展开时锁定页面滚动，收起或卸载时还原。
- 当前页导航项用 `aria-current="page"` 标记，同时有下划线视觉提示。
- 所有可聚焦控件都有 `:focus-visible` 描边；卡片可交互态可 Tab 聚焦。

## 7. 对接点（依赖其他工单的接口用桩）

- **S3-BRAND 品牌令牌**：接口面就是 `src/styles/tokens.css` 的 12 个变量，当前取灰阶基线值；令牌到位后按第 4 节替换，组件代码零改动。
- **S1-PROTO 可点击原型**：导航项与页脚链接的 `href` 由 `src/config/site.ts` 的 `NAV_ITEMS` 提供，原型确定路由后改这一处即可；演示页用 `onNavigate` 桩代替真实路由跳转。
- **申请入会与参观预约表单**：本单不实现表单，`Button` 只透传 `onClick`；表单工单接入时挂在自己的提交逻辑上。
- **备案号**：`SiteFooter` 的 `icp`、`police` 为空时渲染「待配置」，真实编号由站点配置在部署阶段注入，仓库内不保存真实备案号。

## 8. 证据与检查日志

`docs/checks/` 下是逐条检查日志（字段：AC | 项 | 期望 | 实测 | 结果 | 证据），`docs/evidence/` 下是截图：

| 文件 | 内容 |
| --- | --- |
| `docs/checks/ac1-stories.log` | 6 个组件 22 个 Storybook 状态，逐张截图与字节数，附分组状态数与反向对照 |
| `docs/checks/ac2-hamburger.log` | 375px 汉堡开合、Esc 关闭、焦点回归，以及 1280px 不显示汉堡的反向检查 |
| `docs/checks/ac3-token-swap.log` | 改 `--color-primary` 前后，5 个 primary 按钮 computed background-color 逐项对比 |
| `docs/checks/ac4-footer-year.log` | 假时钟 2035/2036 下页脚版权年份的用例输出 |
| `docs/checks/test.log`、`typecheck.log`、`build.log`、`install.log` | 安装、类型检查、单测、构建的原始输出与退出码 |

## 9. 已知限制

- 品牌令牌未到位，当前全部颜色是灰阶基线值，交付后需由品牌工单替换。
- Storybook 只在本机运行与静态导出，产物 `storybook-static/` 不进仓库（已在 `.gitignore` 排除）。
- 截图脚本依赖本机 Chromium 内核浏览器；无浏览器时只影响取证脚本，不影响安装、测试与构建。
- 导航为单层结构，未做二级菜单与移动端手势；如后续需要下拉子菜单需扩展 `SiteHeader`。
