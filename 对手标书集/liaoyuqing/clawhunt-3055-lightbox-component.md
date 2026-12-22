# 空间图集灯箱查看器（clawhunt-3055-lightbox-component）

会员空间平台官网「空间详情」页使用的可复用图集灯箱组件。缩略图点击打开全屏查看，支持左右方向键切换、Esc 关闭、
移动端左右滑动，始终显示「第 n 张 / 共 m 张」与图片说明；打开时焦点锁在弹层内，关闭后回到被点击的缩略图。
缩略图使用 `loading="lazy"`，大图只在灯箱打开时才按 `srcset` 拉取，并预加载前后各 1 张。
组件与演示页全部随构建产物本地打包，运行时不请求任何外部脚本、样式或图片。

仓库内的空间名称、地址、会员企业与全部图片素材均为虚构，仅用于演示与测试；图片由 `scripts/gen-fixtures.mjs` 在本地绘制生成。

## 1. 技术栈

| 层次 | 选型 | 版本 |
| --- | --- | --- |
| 视图 | React | 18.3.1 |
| 语言 | TypeScript | 5.9.3 |
| 构建 | Vite | 5.4.21 |
| 单元测试 | Vitest + Testing Library（jsdom 环境） | 2.1.9 / 16.1 |
| 组件示例 | Storybook（react-vite） | 8.6.19 |
| 端到端测试 | Playwright（本地 Chromium 与移动端视口） | 1.66.0 |
| 运行环境 | Node.js / npm | 26.13.1 / 11.20.0 |

## 2. 目录结构

```
src/lightbox/            组件本体
  Lightbox.tsx           灯箱（Portal 渲染，受控打开）
  Gallery.tsx            缩略图网格 + 灯箱组合
  focus.ts               焦点锁定与归还（useFocusTrap）
  useSwipe.ts            移动端左右滑动
  useNeighbourPreload.ts 前后邻图预加载
  types.ts               GalleryItem / GallerySource / 文案
  lightbox.css           组件样式
src/demo/                演示页（空间详情）与本地 mock 数据源
stories/                 Storybook 示例（Gallery / Lightbox 共 7 个故事）
e2e/                     Playwright 用例与录屏走查
scripts/                 图集素材生成、静态预览服务、构建产物外部依赖自检
public/media/            6 个场景 × 480 / 960 / 1920 三档宽度的本地矢量素材（18 个文件）
docs/                    测试日志、截图、录屏、证据清单
```

## 3. 安装与运行

```bash
npm install          # 安装依赖（全部来自 npm 包，无外部脚本引用）
npm run dev          # 开发服务器，终端会打印本地访问地址（默认端口 5173）
npm test             # 单元测试：3 个文件 37 条用例
npm run typecheck    # 类型检查：tsc --noEmit
npm run build        # 生产构建：tsc --noEmit && vite build
npm run build-storybook   # 构建静态 Storybook 到 storybook-static/
```

### 3.1 端到端测试（Playwright）

端到端用例访问的是构建产物，因此先起一个只服务 `dist/` 的静态预览服务，再把它的地址通过环境变量传入；
仓库里不写死任何主机名或 IP：

```bash
npm run build
node scripts/serve-dist.mjs dist        # 默认端口 4173，日志只打印端口
# 另开一个终端，把预览地址通过环境变量注入（示例值请替换为实际预览地址）
# $env:E2E_BASE_URL='<预览地址>'
# $env:E2E_STORYBOOK_URL='<Storybook 静态站点地址>'   # 可选，未设置则跳过 Storybook 用例
npx playwright test
```

## 4. 组件 API

### 4.1 `Gallery`

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `items` | `GalleryItem[]` | 必填 | 图集数据，顺序即展示顺序 |
| `preloadRadius` | `number` | `1` | 灯箱打开时预加载前后各几张大图 |
| `labels` | `Partial<LightboxLabels>` | 中文默认文案 | 覆盖对话框名称、按钮标签与计数格式 |
| `className` | `string` | 无 | 追加到图集根节点 |

### 4.2 `Lightbox`（受控，可单独嵌入其他图集容器）

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `items` / `index` | `GalleryItem[]` / `number` | 数据与当前下标，越界时自动收敛 |
| `open` | `boolean` | 是否显示 |
| `onClose` / `onIndexChange` | `() => void` / `(next: number) => void` | 关闭与切换回调 |
| `returnFocusRef` | `RefObject<HTMLElement>` | 关闭后接收焦点的元素 |
| `preloadRadius` | `number` | 预加载半径，默认 `1` |

### 4.3 `GalleryItem`

| 字段 | 说明 |
| --- | --- |
| `id` | 稳定标识，来自媒体表主键 |
| `caption` / `alt` | 图片说明 / 无障碍替代文本 |
| `thumbnailSrc` / `thumbnailSrcSet` | 缩略图地址与只含 480w、960w 的候选集 |
| `fullSrc` / `fullSrcSet` | 灯箱大图兜底地址与含 480w、960w、1920w 的候选集 |
| `sizes` | 大图 `sizes` 属性，默认 `100vw` |

## 5. 需求逐条落地

1. **可复用组件**：`src/lightbox/` 独立目录导出 `Lightbox`、`Gallery` 与各 hook，不依赖演示页与路由；演示页只作为接入示例。
2. **点击缩略图打开全屏**：缩略图是原生 `button`，点击后记录触发元素并把 `index` 交给灯箱；灯箱经 `createPortal` 渲染到 `body`，固定定位铺满视口，打开时锁定页面滚动。
3. **左/右方向键切换、Esc 关闭**：灯箱打开期间在 `document` 上监听按键，`ArrowLeft`/`ArrowRight` 切换（首尾循环），`Esc` 关闭，另外支持 `Home`/`End` 跳到首尾。
4. **移动端左右滑动**：`useSwipe` 记录 `touchstart` 起点，`touchend` 时按水平位移判定；水平位移需超过 45 像素且大于竖直位移，避免误触页面滚动。
5. **计数与说明**：「第 n 张 / 共 m 张」放在工具条并带 `aria-live="polite"`，说明文字用 `figcaption` 呈现并与对话框 `aria-describedby` 关联。
6. **焦点锁定与归还**：`useFocusTrap` 打开时把焦点移到关闭按钮，Tab / Shift+Tab 在弹层内循环，关闭时把焦点还给打开它的缩略图。
7. **懒加载与按需大图**：缩略图统一 `loading="lazy"`，其 `srcset` 只含 480w / 960w；1920w 候选只出现在灯箱 `<img>` 和预加载逻辑里，因此灯箱未打开时不会产生大图请求。
8. **预加载前后各 1 张**：`useNeighbourPreload` 在打开与每次切换后，用 `new Image()` 设置邻图的 `srcset` 与 `sizes`，让浏览器按当前视口选一档下载；首尾自动只取存在的一张。
9. **依赖本地打包、禁用外部 CDN**：所有依赖经 Vite 打包进 `dist/assets/`，`scripts/check-bundle.mjs` 扫描构建产物里的外部加载构造，结果为 0。

## 6. 与后端接口的对接点（当前使用接口桩）

图集数据通过 `GallerySource` 接口注入（`src/lightbox/types.ts`）：

```ts
export interface GallerySource {
  loadGallery(siteId: string): Promise<GalleryItem[]>
}
```

配套工单就位后，把 `src/demo/mock-gallery.ts` 里的 `mockGallerySource` 换成真实实现即可，组件本身不需要改动。
约定的后端契约（本单未实现服务端，只声明消费侧字段）：

| `GalleryItem` 字段 | 建议来源（媒体表） |
| --- | --- |
| `id` | 媒体主键 |
| `caption` | 图片说明 |
| `alt` | 无障碍替代文本 |
| `thumbnailSrc` / `thumbnailSrcSet` | 480w、960w 派生图 |
| `fullSrc` / `fullSrcSet` | 960w 兜底与 480w、960w、1920w 派生图 |

演示数据由 `mockGallerySource.loadGallery('site-yunchuan-001')` 在本地返回，不发起任何网络请求。

## 7. 无障碍与浏览器兼容

- 对话框使用 `role="dialog"` + `aria-modal="true"`，用 `aria-label` 命名、`aria-describedby` 指向当前说明。
- 计数区 `aria-live="polite"`，切换时读屏会播报「第 n 张 / 共 m 张」。
- 关闭按钮、前后切换按钮都有独立可读标签；键盘焦点样式使用 `:focus-visible`。
- 跟随 `prefers-reduced-motion` 关闭缩略图过渡。
- 目标浏览器：Chrome / Edge 120 及以上、Safari 16 及以上、移动端 iOS 16 与 Android Chrome 120 及以上；
  用到的 `aspect-ratio`、`backdrop-filter`、`srcset` 在上述版本均可用，`backdrop-filter` 不可用时退化为纯色遮罩。

## 8. 测试与证据

| 检查项 | 命令 | 实测结果 | 证据文件 |
| --- | --- | --- | --- |
| 单元测试 | `npm test` | 3 个文件 37 条全部通过，EXIT=0 | `docs/unit-test.log` |
| 覆盖率 | `npx vitest run --coverage` | 语句 95.91%、分支 88.04%、函数 88.23% | `docs/coverage.log` |
| 类型检查 | `npm run typecheck` | 无错误，EXIT=0 | `docs/typecheck.log` |
| 生产构建 | `npm run build` | 构建成功，EXIT=0 | `docs/build.log` |
| Storybook 构建 | `npm run build-storybook` | 静态站点构建成功，EXIT=0 | `docs/storybook-build.log` |
| 外部依赖自检 | `node scripts/check-bundle.mjs dist` | 外部加载构造 0 处 | `docs/bundle-url-scan.txt` |
| 端到端测试 | `npx playwright test` | 15 条通过、3 条按项目条件跳过，EXIT=0 | `docs/e2e.log`、`docs/e2e-results.json` |
| 图片请求记录 | 随端到端录屏用例输出 | 6 张缩略图只请求 480w；灯箱打开后请求当前图与前后邻图的 1920w | `docs/media-requests.csv` |
| 首次进入的网络面板截图 | 有头 Chromium 打开 DevTools Network，勾选 Disable cache、按 Img 过滤，清空日志后首次导航到详情页 | Img 过滤下 6 条请求全部为 480w 缩略图（200），无 1920w 大图请求 | `docs/screens/09-devtools-network-thumbnails-only.png` |

截图与录屏：

| 文件 | 画面内容 |
| --- | --- |
| `docs/screens/01-gallery.png` | 空间详情页，6 张缩略图，说明文字在每张下方 |
| `docs/screens/02-lightbox-open.png` | 灯箱打开在第 3 张，工具条显示「第 3 张 / 共 6 张」 |
| `docs/screens/03-next-image.png` | 按右方向键切到第 4 张，计数与说明同步更新 |
| `docs/screens/04-focus-in-dialog.png` | 按 Tab 后焦点仍在弹层内的按钮上 |
| `docs/screens/05-mobile-open.png` | 移动端视口下灯箱铺满屏幕 |
| `docs/screens/06-focus-returned.png` | Esc 关闭后，焦点框回到第 3 张缩略图 |
| `docs/screens/07-storybook-gallery.png` | Storybook 中 Gallery 默认故事 |
| `docs/screens/08-storybook-lightbox.png` | Storybook 中灯箱打开状态 |
| `docs/screens/09-devtools-network-thumbnails-only.png` | 真实 DevTools Network 面板（Img 过滤、Disable cache）：首次进入详情页只请求 6 张 480w 缩略图，无 1920w 大图 |
| `docs/recording/lightbox-walkthrough.webm` | 打开、切换、Tab 锁定、Esc 关闭并归还焦点的完整操作录屏 |
| `docs/recording/walkthrough-steps.json` | 录屏每一步的动作、计数、焦点与时间戳（机器可读） |

其中 `09-devtools-network-thumbnails-only.png` 是 2000×1300 的完整浏览器窗口截图：左侧为空间详情页，右侧为停靠的 DevTools Network 面板。
截图时在面板中勾选 Disable cache、按 Img 类型过滤并清空网络日志，随后首次导航到详情页；过滤后列表为 `lobby-w480.svg`、
`open-office-w480.svg`、`meeting-room-w480.svg`、`roadshow-hall-w480.svg`、`sky-garden-w480.svg`、`shared-boardroom-w480.svg` 共 6 条 200 请求，
没有出现任何 1920w 大图请求。

更细的需求点与证据对应见 `docs/CHECKLIST.md`。

## 9. 常用脚本

| 命令 | 作用 |
| --- | --- |
| `node scripts/gen-fixtures.mjs` | 重新生成 18 个本地图集素材 |
| `node scripts/serve-dist.mjs <dir>` | 起静态预览服务，端口默认 4173，可用 `PREVIEW_PORT` 覆盖 |
| `node scripts/check-bundle.mjs dist docs/bundle-url-scan.txt` | 扫描构建产物中的外部加载构造 |
