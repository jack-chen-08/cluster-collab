# clawhunt-2752-wayfinding-brand-spec

订单 **#2752 / S2-BRAND-016**：会员空间平台 · 品牌规范——空间导视层级、尺寸、视距字高与安装规范。

本仓库交付一套可直接用于施工交底的导视规范：四级导视层级、十种标准牌型立面图、四档视距—字高计算表、八方向箭头组件、虚构楼层导览图、安装验收表，以及由同一份数据生成的 15 张图版、PNG 渲染图和 24 页规范 PDF。Figma 源文件已在真实 Figma Desktop 中导入核对并由其原生另存替换（见第 5 节）。全部空间、房间与编号均为虚构示例。

## 1 依赖与运行环境

| 项目 | 实测值 | 说明 |
| --- | --- | --- |
| 操作系统 | Windows 10/11 x64 | 开发与验证环境 |
| Python | 3.11.9 | 只用标准库；无 pip 依赖 |
| Node.js | v26.13.1 | 仅在仓库发布流程使用，本工程运行不需要 |
| Microsoft Edge | 158.0.4370.61 | 无头渲染 PNG 与打印 PDF；默认路径或通过 EDGE_PATH 指定 msedge |
| 字体 | Microsoft YaHei | SVG 与 PDF 中文字体 |
| Figma Desktop | 126.12.8 | 仅用于返修 2 的真实导入、核对与 `Save local copy`；不是构建依赖 |

可选：`PyMuPDF` 仅用于 `scripts/validate.py` 统计 PDF 页数；未安装时该项记为 unknown，不影响校验结论。

### 安装

无需安装依赖。克隆仓库后进入目录即可：

```powershell
cd clawhunt-2752-wayfinding-brand-spec
python --version   # 预期 Python 3.11.x
```

Edge 不在默认路径时，用环境变量覆盖：

```powershell
$env:EDGE_PATH = "D:\path\to\msedge.exe"
```

### 生成与验证（按顺序执行）

```powershell
python scripts/build.py
# 预期：built signs=10 reference_sheets=5 scale_rows=4 contrast_pairs=6 arrows=8

python scripts/md2html.py
# 预期：wrote .../docs/spec/spec-book.html chars=18285

python scripts/render.py
# 预期：rendered_png=15 failures=0 edge=...
# 同时生成 docs/spec/16-space-wayfinding-spec.pdf（24 页：8 页竖版正文 + 16 页横版图版）

python scripts/validate.py > docs/checks/validate.log 2>&1
# 预期：checks=31 failures=0，退出码 0

python -m unittest discover -s tests -v > docs/checks/tests.log 2>&1
# 预期：Ran 24 tests ... OK，退出码 0
```

`scripts/render.py` 需要 Edge；缺 Edge 时会打印 `EDGE_NOT_FOUND` 并以退出码 2 结束，其余脚本仍可运行。该脚本自己写 `docs/checks/render.log`，请勿用 shell 重定向指向同一路径（Windows 会因文件被占用报 PermissionError）。

复跑说明：`build.py`、`md2html.py`、`validate.py` 的输出逐字节确定（生成文件统一 LF 换行，`.gitattributes` 固定 `eol=lf`）；`render.py` 每次重写 PDF 会更新文件内的创建时间元数据，因此 PDF 字节不同但页数与页面内容一致；`docs/checks/tests.log` 记录当次测试耗时。

### 离线可复现自检（无需 Edge / 无网络 / 无系统字体）

```powershell
python scripts/selftest.py
# 预期：selftest: OK checks=49，退出码 0
```

`scripts/selftest.py` 只用 Python 标准库：先把仓库复制到临时目录，在该目录重跑 `build.py` 与 `md2html.py`，把生成的 23 个文件（16 个 SVG、6 个 `spec/data/*`、1 个 `spec-book.html`）与已提交版本逐字节比对；再在临时目录跑 `validate.py`（checks=31 failures=0）与 `unittest`（24 条 OK）；最后校验已提交 PDF（`%PDF-` 头、24 页、>1,200,000 字节）与 15 张 PNG 的 IHDR 尺寸。任一项不通过会打印 `selftest: FAIL <项>` 并退出 1。它不写仓库内任何文件，完整 PDF 重生成（`scripts/render.py`）保持可选，已提交的 PDF 可直接做结构校验。

## 2 目录

```text
assets/signs/       10 张牌型立面图（01-entrance-main.svg … 10-rules.svg）
assets/sheets/      5 张参考图版（00 层级、11 字高、12 箭头、13 平面、14 色彩）
assets/arrows/      arrows-8.svg（8 个 symbol）与 arrows.json
scripts/            wayfinding.py 数据与计算；build*.py 生成 SVG；md2html.py；render.py；validate.py；selftest.py（离线自检）
spec/               规范正文 Markdown；data/ 计算数据（CSV/JSON）
docs/screenshots/   15 张 1600×1200 PNG（04 为 1600×1520）
docs/spec/          规范 HTML 与 PDF
docs/checks/        校验日志（type-scale / contrast / spec-validation / text-fit / ac-states / assets / hygiene / render / validate / tests / figma-file / figma-desktop-roundtrip）
docs/figma/         Figma Desktop 实际窗口截图（单帧可见页名与 Assets 的 8 个 Local components；来源与裁剪边界见第 5 节）
figma/              Figma 源文件 2752-space-wayfinding.fig（真实 Figma Desktop 126.12.8 原生另存；页面 16 空间导视规范：15 画板 + 8 Arrow 组件）、page-map.json 与说明
tests/              unittest 测试套件
```

## 3 逐条 AC 与证据

| AC | 交付物 | 复现命令 | 证据 |
| --- | --- | --- | --- |
| 1. 10 种牌型各有立面图，标注成品尺寸、安装高度、材质 | `assets/signs/01-…10-*.svg` 共 10 张；每张含尺寸标注、安装高度示意或叠加图、材质图例、规格表 | `python scripts/build.py`；`python scripts/validate.py` | `docs/screenshots/*.png`（10 张牌型图）；`docs/checks/spec-validation.log` 的 `[AC1]` 段；`spec/data/sign-types.json` |
| 2. 视距字高表含 4 个档位并注明标准编号 | `assets/sheets/11-viewing-distance.svg`；规范正文 4.2 表；`spec/data/type-scale.csv` | `python scripts/wayfinding.py`；`python scripts/validate.py` | `docs/checks/type-scale.log`；`docs/checks/spec-validation.log` 的 `[AC2]` 段 |
| 3. 8 方向箭头以组件交付，箭头与文字间距用数值标注 | `assets/arrows/arrows-8.svg`（8 个 `<symbol>`）；`assets/sheets/12-arrows.svg` 8 格各绘箭头并标注 `0.5a / 25 mm`；正文 6.2 表 | `python scripts/build.py`；`python scripts/validate.py` | `spec/data/arrows.json`；`docs/checks/spec-validation.log` 的 `[AC3]` 段（含 rendered_glyphs=8）；`tests/test_wayfinding.py::ArrowTests` |
| 4. 楼层导览图使用虚构平面，含「您在此处」与朝向说明 | `assets/signs/03-floor-plan.svg`（牌面）；`assets/sheets/13-floor-plan.svg`（1:200 示例） | `python scripts/build.py`；`python scripts/validate.py` | 两张 SVG 内文本可 grep：`您在此处`、`NORTH IS UP`、`虚构`；`docs/checks/spec-validation.log` 的 `[AC4]` 段 |

### 视距—字高复算

依据 GB/T 20501.1-2013 8.5.1 与附录 A 表 A.1：`a = 0.01D`，中文 ≥0.3a，英文 ≥0.23a，设计值再按 `D/250` 复核并向上取 0.5 mm。

| 视距 | a | 中文最小 | 英文最小 | 中文设计 | 英文设计 |
| --- | --- | --- | --- | --- | --- |
| 3 m | 30 mm | 9.0 mm | 6.9 mm | 12.0 mm | 9.5 mm |
| 5 m | 50 mm | 15.0 mm | 11.5 mm | 20.0 mm | 15.5 mm |
| 10 m | 100 mm | 30.0 mm | 23.0 mm | 40.0 mm | 31.0 mm |
| 20 m | 200 mm | 60.0 mm | 46.0 mm | 80.0 mm | 62.0 mm |

`docs/checks/type-scale.log` 逐档复算，偏差超过 0.5 mm 即失败。

### 箭头组件用法

```html
<svg viewBox="0 0 200 200" style="color:#10222E">
  <use href="assets/arrows/arrows-8.svg#arrow-e" width="100" height="100"/>
</svg>
```

默认间距 0.5a（允许 0.3a–0.75a）：3 m 档 15 mm、5 m 档 25 mm、10 m 档 50 mm、20 m 档 100 mm。箭头不单独使用、不指向文字、不加投影或渐变。

### 楼层导览图

虚构 3F 平面 54 m × 36 m，比例 1:200；图面上方为北，入口在图面下方，电梯厅居中偏右。红点双环为「您在此处」，铜金虚线为无障碍路线。详见规范第 7 节。

## 4 设计约束

- 对比度：正文/底色 ≥4.5:1，主文字组合 ≥7:1；铜金不作浅色文字底色（暖白/铜金仅 2.11:1）。
- 门牌中心 1.4–1.6 m；吊挂底边 ≥2.2 m；落地牌顶边 ≤2.2 m。
- 材质限定：亚克力、铝板烤漆、拉丝不锈钢、UV 打印、可替换插片。
- 消防安全标志按 GB 13495.1 标准原图制作，不重新设计。
- 双语：中文在上/左，英文在下/右；英文全大写、不缩写。

## 5 Figma 对接

需求要求 Figma 页面「16 空间导视规范」。仓库提供 `figma/2752-space-wayfinding.fig`（374,646 字节；由真实 **Figma Desktop 126.12.8** 打开后经 `File → Save local copy…` 原生另存并替换；ZIP 容器，可由 OpenPencil 0.18.0 解码）：仅 1 页 `16 空间导视规范`，顶层 15 个画板（名称与 `figma/page-map.json` 一致，1600×1200，04 方向牌 1600×1520，4 列网格排布）与 8 个 `Arrow / N…NW` 组件（100×100、2 条 VECTOR 描边、权重 12、#10222E，y=5790）、1 行组件库标题文本；节点统计 FRAME 23 / VECTOR 613 / TEXT 901 / GROUP 55 / COMPONENT 8。

### 返修 2：真实 Figma Desktop 往返（2026-12-20）

1. **导入旧版原件**：将返修 1 的 `figma/2752-space-wayfinding.fig`（410,451 字节，SHA-256 `5b5138387a0f602dc005336277d2a63d50722377283b73129467da6d1d64c04c`）在共享 Figma Desktop 中经 `File → Import → Import from computer` 导入；未用 OpenPencil 或模拟图代替 Figma 打开。导入草稿链接：https://www.figma.com/design/KtGGnfhxahkMygalAcqgJU （仅对应账号的 Drafts 可访问，交付不依赖此链接）。
2. **在真实 Figma UI 中核对**：打开导入文件后，Pages 仅有 1 个页面 `16 空间导视规范`；Layers 列出 15 个画板（00–14）与 8 个 `Arrow / N、NE、E、SE、S、SW、W、NW`；切到 Assets → `Created in this file` 后，8 个本地组件按钮全部存在。第 4 行曾被升级推广横幅遮挡，关闭横幅后 8 项全部可见。
3. **原生另存并替换**：通过 `File → Save local copy…` 打开系统保存对话框，将 Figma 另存件落到本单工作区；该文件 374,646 字节、SHA-256 `6ae7eb1f528fe991e23620ed4a6637ca2fed8e9049d0cb67986e997291eb3de7`。用这份 Figma 原生输出逐字节替换仓库同路径旧文件；SVG、PDF、规范正文、HTML 与其他产物均未改。对最终文件重跑 `openpencil info/tree/eval`，页面/节点统计、15 画板名称顺序坐标尺寸及 8 组件布局/描边共 12 项断言全部 PASS，详见 `docs/checks/figma-file.log`。
4. **交付截图**（`docs/figma/figma-page-and-eight-assets.png`，2560×1183，348,801 字节，SHA-256 `20c2e4b5cbf4a656e7f1b69fb089b6d9b9b0feddd20c6d4e1b6800dca0cb0d5e`）：

   ![Figma Desktop 真实窗口：页名与 Assets 的 8 个箭头本地组件](docs/figma/figma-page-and-eight-assets.png)

   - 这是实际桌面窗口的原始像素抓取（mss），不是矢量重绘或合成图；本会话模型不能直接读图，以下视觉事实由 RapidOCR 机器识别与 UI Automation 树交叉确认：页名/显示名 `16空间导视规范`（OCR 会漏空格）、`Assets`、`Created in this file`，以及左侧 2×4 网格 8 个标签 `E、N、NE、NW、S、SE、SW、W`。OCR 在裁剪后的图上把 `SE` 误识为 `3S`；裁剪前全图 OCR 为 `SE`（0.999），UIA 树明确是 `Button "SE"`。
   - **如实说明显示名**：Figma 的 Assets 视图会替换左侧 Pages 栏，无法与 Pages 同时展示。为让单帧同时出现页名与 8 个组件，拍摄前在 Figma 内把**所导入云草稿的显示文件名**从 `2752-space-wayfinding` 改为 `16 空间导视规范`。改名发生在另存之前，因此它体现在云草稿显示名以及随后原生另存归档 `meta.json` 的 `file_name`（`16 空间导视规范`）中；页面名、画板、组件、文字、几何、样式均未改。改名前的 Pages/Layers 已在真实 UI 中核对，另存文件独立解码也证明页面仍为 `16 空间导视规范` 且全部对象仍在。
   - **裁剪边界**：共享实例窗口顶栏有本单之外的文件标签，底部有无关系统水印；交付图从 2560×1440 原始抓取裁到 `(0,42)–(2560,1225)`，只移除了顶部共享标签栏与底部区域，未修改或拼接 Figma 文档区像素。完整时间线、前后哈希、UIA 结论、OCR 与边界见 `docs/checks/figma-desktop-roundtrip.log`。

查看：可在 Figma 中新建 `File → Import` 导入本仓库 `.fig`（Figma 会作为草稿副本），或运行 `openpencil info figma/2752-space-wayfinding.fig --json` 等命令。若修改规范，可重跑 `build.py`/`md2html.py` 后用 `assets/**.svg` 按 `figma/page-map.json` 重建画板，步骤保留在 `figma/README.md`。

## 6 已知限制

- 本单为设计规范，无后端服务与数据库；技术约定中的 FastAPI/PostgreSQL 等不适用于本交付。
- PNG/PDF 由本机 Edge 无头渲染；其他环境需改 `EDGE_PATH` 或安装同版本 Edge。
- PDF 图版页为 A4 横版、正文为 A4 竖版（命名分页），部分阅读器会提示混合页面尺寸。
- Figma 复核范围是真实导入、页面/画板/组件结构与原生另存回归；未把 Figma 渲染与 PDF 做逐像素比对，也未在其他 Figma 版本或账号下穷举导入行为。截图里的页名是改名后的草稿显示名，原生另存归档 `meta.json.file_name` 也随之为该显示名；权威的页面/画板/组件结构以 `.fig` 解码和真实 Pages/Layers 核对为准。

## 7 许可与数据

仅用于本订单验收与内部评审；全部空间、房间、编号为虚构，不含客户名称与真实个人信息。
