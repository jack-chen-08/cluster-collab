# 2706 · 会员空间平台「栖集空间 QIJI SPACE」标志规范：六种组合方式与使用场景矩阵

> 虚构品牌与虚构文案（含标语占位「标语占位」），仅用于本单交付。无客户名称、无真实个人信息。
> 所有间距以 **X = 8 px** 为单位；图形为 8X×8X 的单环 + 节点标识。

## 1. 交付内容

| 文件/目录 | 说明 |
| --- | --- |
| `logo_A_fullcolor.svg` … `logo_F_fullcolor.svg` | 六种组合的矢量文件（AC3；文件名固定为 `logo_组合代码_fullcolor.svg`） |
| `design/tokens.json` | 设计令牌：X=8px、色板、图形几何、最小尺寸与安全空间规则 |
| `design/combos.json` | 六种组合的构成比例与以 X 计的元素间距 |
| `design/matrix.json` | 12 个使用场景 × 首选／备选组合（AC2） |
| `docs/diagrams/*.svg` | 间距标注图（A–F 各一）、图形栅格图、圆形裁切图（浅底/深底）、8 条误用示例 |
| `docs/screenshots/*.png` | 2x 渲染截图：六组合、圆形裁切、栅格、规范页 7 节，以及 Figma 页面图；`figma-desktop-02-A-r35.png` 为真实 Figma Desktop 窗口实拍（返修 2） |
| `docs/checks/*.log`, `docs/checks/circle-crop-measure.json` | 实跑日志（构建、插件、测试、渲染、Figma 源文件结构校验、真实 Figma Desktop 导入/另存/截图与 OCR）及像素实测结果（AC4 证据） |
| `spec/2706-logo-spec.pdf` | 规范页 PDF（11 页，A4 横向 841.92×594.96 pt，1,152,911 字节） |
| `board.html` | 规范页源文件（1440 宽，可直接浏览器打开） |
| `figma/2706-logo-lockup-matrix.fig` | Figma 源文件（**227,161 字节，真实 Figma Desktop 126.12.8 导入后用 File → Save local copy 另存的原生副本**）：1 页「02 标志组合」，6 个组件集「标志组合/A–F」，每个组件集含「背景=浅底」「背景=深底」2 个变体，组件内带以 X 计的间距标注（AC1） |
| `figma/` | Figma 插件源码与构建脚本：在 Figma 里一键重建同名页面（6 个组合用 `combineAsVariants()` 生成组件集，共 12 个变体；AC1） |
| `src/`, `tests/`, `tools/` | 生成器、断言测试、渲染与测量脚本 |

## 2. 依赖与版本（本机实测）

```
node v26.13.1
python 3.11.9
pillow 13.0.0
playwright (python) 1.x —— 渲染用 Chromium（`python -m playwright install chromium` 可补装）
git 2.54
```

```bash
python -m pip install pillow playwright
python -m playwright install chromium   # 首次
```

## 3. 运行方式与预期输出

```bash
node src/build.mjs        # 生成 6 个 logo SVG、8 个误用 SVG、board.html、figma/plugin-data.json
node figma/build.mjs      # 把数据注入插件，生成 figma/code.js
node tests/verify.mjs     # 76 条断言（命名、几何、矩阵、标注、插件数据）
python tools/render.py    # 渲染 17 个 PNG + spec/2706-logo-spec.pdf
python tools/measure_circle.py   # 像素实测圆形裁切四向留白，写 docs/checks/circle-crop-measure.json
```

预期输出（实测见 `docs/checks/*.log`）：

```
built: 6 logo svg, 8 misuse svg, board.html, figma/plugin-data.json
figma/code.js 已生成：86370 字节
PASS 76 / FAIL 0
ALL CHECKS PASSED
margins in X = 2.026/2.026/2.005/2.005 (expect 2.000)   spread = 0.50 px   PASS
```

> 上述命令只生成 SVG、board.html、插件数据和规范页渲染，不会重写 `figma/2706-logo-lockup-matrix.fig`。最终 `.fig` 是从真实 Figma Desktop 另存回仓库的原生副本；重跑生成链或测试不会覆盖它。

## 4. 验收标准对照（AC × 产物 × 证据）

### AC1 · Figma 页面中存在六种组合的组件，每个组件以 X 标注元素间距

- 源文件：`figma/2706-logo-lockup-matrix.fig`（**227,161 字节**，sha256 `2a1d5f732fda7a533c3a8c3a6a91509d91a747cf7ddefdf60e1542b3fed797c9`；真实 Figma Desktop 实际导入后用 File → Save local copy 另存的本地副本），可直接在 Figma 中打开查看，无需先运行插件。
- 组件：6 个组件集 `标志组合/A` … `标志组合/F`，每个组件集含 `背景=浅底`、`背景=深底` 2 个变体（6 组合 × 2 背景 = 12 个组件）。插件里由 `figma.combineAsVariants()` 把每个组合的浅/深底两个组件合并为组件集，组件名即变体属性 `背景=浅底` / `背景=深底`。
- 每个变体内含：2X 安全空间虚线框、"2X 安全空间"、图形↔字标 2X、中文↔英文 0.5X/0.75X/1X、图形 8X、组合总宽 20X（竖版 10X×14.5X 另标）；间距标注都是组件内部节点，随组件缩放。每个变体按 300% 展示，1X = 24 px。
- **真实 Figma Desktop 核对（2026-12-20，Figma Desktop 126.12.8）**：Home → More → Import → Import from computer 选择返修 1 的原始 `.fig`（266,201 B，sha256 `2450d3bb…92834a`）→ 成功导入 Drafts 并打开，Figma 链接 https://www.figma.com/design/l2WPpBTqrKs3oGruOLtQn6 （本单自己导入的副本；交付以下面本地另存件为准）。Pages 仅「02 标志组合」；左侧 Assets 显示 Created in this file **6 components**，展开逐项为 Includes 2 variants A / B / C / D / E / F（6×2=12）。左侧 File 逐组选中，右侧 Name 与背景属性实测：

| 组件集 Name | 背景属性（两变体） | X | Y | W | H |
| --- | --- | --- | --- | --- | --- |
| 标志组合/A | 浅底, 深底 | 80 | 950 | 1312 | 288 |
| 标志组合/B | 浅底, 深底 | 1440 | 950 | 832 | 444 |
| 标志组合/C | 浅底, 深底 | 80 | 1460 | 736 | 288 |
| 标志组合/D | 浅底, 深底 | 1440 | 1460 | 832 | 156 |
| 标志组合/E | 浅底, 深底 | 80 | 1814 | 1312 | 288 |
| 标志组合/F | 浅底, 深底 | 1440 | 1814 | 1312 | 288 |

- **实际窗口截图**：`docs/screenshots/figma-desktop-02-A-r35.png`（2560×1370，286,923 B；Python mss 捕获真实主屏后仅裁到 Figma 窗口）。选中 `标志组合/A` 并放大到 80%，画面同时显示 Pages「02 标志组合」、Layers 六个组件集、右侧 Name/背景属性/W1312/H288 与画布上 A 的浅底、深底两个完整变体；RapidOCR 机读两份「栖集空间 / QIJI SPACE」、两份「2X 安全空间」「8X」「20X」及「2 Variants」标记，坐标见 `docs/checks/figma-desktop-ocr-r35.json`。当前交付代理无图像输入，以 UIA 结构读取 + 原始抓屏像素 + OCR 作证，未作人工目视；原图未修图（右下「激活 Windows」为系统水印）。
- **原生另存**：真实 Figma Main menu → File → **Save local copy…** → 原生保存对话框 → 另存本地 `.fig`（06:22:00 写出，227,161 B，ZIP 内含 canvas.fig 213,763 B / thumbnail.png 12,366 B / meta.json 305 B / images/），再字节原样复制替换仓库同路径的 266,201 B 生成件；未手改二进制。
- **布局与保存后回读**：Figma 中 A/C/E 左列（x=80，A 保存前 UI 显示 80；Figma 原生保存时取整为 81），B/D/F 右列 x=1440，行 y=950/1460/1814；A–F 六个包围盒两两不重叠。`docs/checks/figma-file.log` 用 openpencil 0.18.0 info/tree/eval 回读最终原生保存件：1 页「02 标志组合」、338 节点（TEXT 225、RECTANGLE 59、FRAME 10、VECTOR 12、ELLIPSE 14、COMPONENT_SET 6、COMPONENT 12）、六组件集各含两背景、10 个环 VECTOR 全在 A/B/C/E/F 变体内（另 2 个在示意区，根级游离 0；D 无环符合设计）、6 条说明；**严格检查 23 PASS / 2 FAIL（EXIT=1）**。仅两项严格等式失败：A.x 保存后为 81，使「左列全部 x==80」与「A 说明 x=80 与集对齐」各差 1px；其余坐标、尺寸、说明与节点不变，非结构损坏。旧件保存前 25 PASS / 0 FAIL 的原始日志保留为 `docs/checks/figma-file-presave.log`；另用只放宽上述两项为 ±1px 的检查副本对同一最终文件重跑，`docs/checks/figma-native-rounding-tolerance.log` = 25 PASS / 0 FAIL、EXIT=0，未改交付件。
- 插件的 `figma/src/plugin.js` 仍用 `figma.combineAsVariants()`；`node figma/build.mjs` 可由同源数据重建插件，真实 Figma 的 UI 也可经 Development 运行插件重建页面。最终 `.fig` 已不再只是兼容运行时输出，而是真实 Figma 原生保存副本。
- 证据：`figma/2706-logo-lockup-matrix.fig`；`docs/screenshots/figma-desktop-02-A-r35.png`；`docs/checks/figma-desktop-r35.log`（真实 Figma 操作全过程与边界）；`docs/checks/figma-desktop-ocr-r35.json`；`docs/checks/figma-file.log`（保存后严格回读 23/2）；`docs/checks/figma-file-presave.log`（保存前旧件 25/0）；`docs/checks/figma-native-rounding-tolerance.log`（±1px 容差复核 25/0）；`docs/checks/build.log`；`docs/screenshots/figma-page-02.png`、`figma-component-A.png` 为历史页面示意图（非本轮真实窗口证据）。

### AC2 · 使用场景矩阵 ≥10 个场景，每个场景给出首选与备选

- 数据：`design/matrix.json` 12 个场景（S01–S12），每场景含 `primary`/`secondary`/`reason`/`altReason`。
- 呈现：`board.html` 03 节表格 + Figma 页「03 使用场景矩阵（12 个场景 × 首选／备选）」。
- 证据：`docs/screenshots/02-page-s03.png`、`figma-page-02.png`；断言见 `docs/checks/tests.log`。

### AC3 · 6 个 SVG，文件名 `logo_组合代码_fullcolor.svg`

- 产物：`logo_A_fullcolor.svg`、`logo_B_fullcolor.svg`、`logo_C_fullcolor.svg`、`logo_D_fullcolor.svg`、`logo_E_fullcolor.svg`、`logo_F_fullcolor.svg`。
- 断言：文件存在、以 `<svg` 开头、含 viewBox、无 `[object Object]`/undefined、使用主色 `#0F2E33`。
- 证据：`docs/checks/tests.log` 前 42 行。

### AC4 · 圆形裁切示意：纯图形与圆边四向留白相等（截图 + 标注）

- 几何：图形外接圆半径 = 3.45X + 1.1X/2 = **4.00X**；容器 ⌀12X ⇒ 四向留白各 2X。
- 图：`docs/diagrams/circle-crop.svg`（浅底）/`circle-crop-dark.svg`（深底），标注 12X、8X、四向 2X。
- 实测：`python tools/measure_circle.py` 从 `docs/screenshots/circle-crop@2x.png` 量像素 → 容器 288×288 px、图形 191×192 px、四向留白 48.50/48.50/48.00/48.00 px = 2.026/2.026/2.005/2.005 X，**极差 0.5 px**，PASS。
- 证据：`docs/checks/circle-crop-measure.json`、`docs/checks/measure-circle.log`、`docs/screenshots/circle-crop@2x.png`。

## 5. Figma 插件复现步骤

1. 直接查看：Figma 桌面版 Home → More → Import → Import from computer，选最终 `figma/2706-logo-lockup-matrix.fig`，打开页面「02 标志组合」（返修 2 即以此路径在 Figma Desktop 126.12.8 导入后原生另存，详见 `docs/checks/figma-desktop-r35.log`）。
2. 用插件重建：Figma 桌面版（Free 计划即可）新建 Design 文件。
3. `node figma/build.mjs` 生成 `figma/code.js`。
4. Plugins → Development → Import plugin from manifest… → 选 `figma/manifest.json`。
   （自动化环境也可写入 `%APPDATA%\Figma\settings.json` 的 `localFileExtensions`，见 `tools/register-plugin.cjs`。）
5. 运行插件，等待 20–40 秒，页面「02 标志组合」生成完毕，插件弹窗回报：`顶层节点 164，组件集 6/6（变体 12）`。
6. 在 Layers 选中任一组件集后 `Shift+2` 可放大查看其浅底/深底变体的 X 标注（返修 2 选中 标志组合/A 放大到 80%，见真实窗口图）。

## 6. 设计要点

- **构型**：环 3.45X、描边 1.1X、缺口 78°（中心朝右上 -42°）、节点 ⌀1.1X 落在缺口中心，代表"被连接的会员"。
- **六种组合**：A 横版（8:10）、B 竖版、C 纯图形（1:1）、D 纯中文（10:1）、E 中英双语横版（中上英下）、F 带标语版（标语占位）。
- **最小尺寸**：数字 A/B/E/F 96 px、C 24 px、D 48 px；印刷对应 28.8/8/14.4 mm；字标最小中文 12 px、英文 6 px。
- **场景矩阵**：官网顶栏 A、工作台导航 B、启动页 B/E、小程序导航栏 C、头像 C、名片 A、信纸 D/E、空间导视 C/D、活动背景板 F、礼品物料 F 等共 12 条。
- **误用 8 条**：改比例、变形、换色、加效果、低对比、二次组合、裁切、旋转。

## 7. 可复现性

在全新 clone（`git clone` 到空目录）里依次执行 `node src/build.mjs`、`node figma/build.mjs`、`node tests/verify.mjs`、`python tools/measure_circle.py`，全部 EXIT=0，且 `git status` 只剩 `docs/manifest.json` 的 `generatedAt` 时间戳一处差异（其余文件逐字节一致）。仓库已加 `.gitattributes`（`* text=auto eol=lf`）避免换行符造成假差异。

## 8. 已知边界

- Figma 页面为"规范展示页"（300% 比例，1X = 24 px）；置入实际版面请按 1X = 8 px 缩放实例。
- 仓库的 Figma 源文件历史：返修 1 的原始 `.fig`（266,201 B）由仓库插件源码经 OpenPencil 0.18.0 的 Figma Plugin API 兼容运行时生成；该运行时的 `vectorPaths` 不解析 SVG 弧命令 `A`，生成时把环形弧路径替换为等价三次贝塞尔（仅影响首次生成 `.fig`；原生插件仍用弧路径）。**返修 2（2026-12-20）已在真实 Figma Desktop 126.12.8 中实际打开原件、核对并 File → Save local copy 另存**，仓库现文件是 Figma 原生保存的 227,161 B 副本，不再只是未实开验证的兼容运行时输出；完整实作与原始日志见 `docs/checks/figma-desktop-r35.log`。
- 原生 A 集合回读存在 1px 取整：保存前 Figma 属性栏 A.x=80，保存后原生文件经 openpencil 回读为 A.x=81，说明仍 x=80；原始严格检查 `docs/checks/figma-file.log` 因此 23 PASS / 2 FAIL（仅两条 x 严格等式，一字未改回存件）。同一最终文件仅把该两项放宽 ±1px 的复核为 25 PASS / 0 FAIL（`docs/checks/figma-native-rounding-tolerance.log`）；其余位置/尺寸/说明/节点与旧件一致。
- AC1 真实 Figma 证据为 UIA 结构读取、真实屏幕抓取 PNG 与 RapidOCR 机读；交付代理模型无图像输入，未作人工目视审图。原始截图 `docs/screenshots/figma-desktop-02-A-r35.png` 未修图（仅按窗口范围裁剪，右下有系统激活水印），买家可直接查看复核。
- 仓库内的 Figma 插件源码（`figma/src/plugin.js` → `figma/code.js`）与初始 `.fig` 内容同源：`node figma/build.mjs` 重新生成 `code.js` 后，运行插件得到同样的 6 个组件集 × 2 个变体。最终 `.fig` 已由 Figma 原生重新序列化，插件构建命令不重建、不覆盖该文件。
- 渲染依赖本机 Chromium；无网络环境下需预先 `python -m playwright install chromium`。