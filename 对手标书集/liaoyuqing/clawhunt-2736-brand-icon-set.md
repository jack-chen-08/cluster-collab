# 2736 会员空间平台 · 品牌图标组（24 个业务对象 × line / fill）

24 个业务对象图标，每个对象两套风格变体：线性 `ic-<slug>-line` 与面性 `ic-<slug>-fill`，合计 **48 个 SVG**。
全部使用 **24 px 网格**、线性变体 **1.5 px 描边**、颜色只用 **currentColor**；另附概念→图形隐喻说明表、图标清单表、Figma 组件页（24 个组件 × 2 个变体）与三种尺寸总览图。

## 1. 交付物清单

| 交付物 | 位置 | 规模 |
| --- | --- | --- |
| 图形隐喻说明表（24 条，每条一句） | `docs/metaphors.md` | 24 行 |
| 图标清单表（中英文名、slug、两个文件、三处用途） | `docs/icon-catalog.md` | 24 行 / 48 个文件名 |
| 图标设计规范（网格、线宽、去混淆规则） | `docs/icon-spec.md` | 8 节 |
| 线性 SVG | `icons/line/ic-<slug>-line.svg` | 24 个 |
| 面性 SVG | `icons/fill/ic-<slug>-fill.svg` | 24 个 |
| 机器可读清单 | `icons/manifest.json` | 24 条记录 |
| **Figma 源文件（Figma Desktop 原生另存）** | `figma/2736-brand-icon-components.fig` | 121810 字节，SHA-256 `a78fb34a81ad1ffba2fd2c34c9aee4729ee7c2c43831d556ac72bf08d74a1a25`；Figma Desktop 126.12.8 实际导入核对后经 File → Save local copy 另存并替换；1 页，24 组件集（line / fill 双变体）+ 3 个画板 |
| Figma 原生导入 / 变体窗口证据 | `docs/checks/figma-native/` | 窗口截图（2560×1390 PNG）、OCR JSON、UI Automation 原文 |
| `.fig` 复现工具链 | `package.json`、`package-lock.json`、`tools/fig_structure_audit.mjs`、`tools/fig_structure_snapshot.mjs`、`tools/verify_fig_archive.py`、`docs/checks/figma-structure.json` | 固定版本 npm 解析器（`npm ci`）+ 零依赖 Python 容器/快照校验 |
| Figma 组件生成插件（可选重建） | `figma-plugin/{manifest.json,code.js}` | 24 组件集 + 3 个画板 |
| Figma 组件页 / 变体对照 / 三种尺寸总览 截图 | `assets/figma-*.png` | 3 张，2440×1380 |
| 浏览器预览总表 | `preview/index.html` | 自包含，直接双击打开 |
| 验收脚本与日志 | `tests/`、`docs/checks/` | 2 个 Python 验收脚本；实跑日志在 `docs/checks/`（当前：`figma-repro-v4.log`、`figma-native/`；较早的 `figma-file.log` / `figma-repro-v3.log` 保留为历史） |

## 2. 环境与依赖

- Python **3.9+**，只用标准库（`json` / `re` / `pathlib` / `xml.etree`），无第三方包、无虚拟环境要求。
- 浏览器（仅用于打开 `preview/index.html` 目视核对）。
- Figma **桌面版**：本轮已在 Figma Desktop 126.12.8 中实际导入旧版 `.fig`、核对并 Save local copy（见下文「用 Figma 打开」）；`figma/` 源文件、插件源码均随仓库，渲染/解析验证不依赖在线库。
可选：Node.js 18+ 与 npm，仅在复现 `.fig` 语义结构校验时需要（`npm ci` 按 `package-lock.json` 安装固定版本，见第 3 节「复现 `.fig` 结构校验」）；容器 / 哈希 / 快照完整性校验 `python tools/verify_fig_archive.py` 只用 Python 标准库，48 个 SVG 的构建与验收脚本也只用 Python 标准库。
- 不联网、不读写数据库、不调用任何外部服务；仓库内无凭据、无账号信息。

## 3. 运行与测试

```bash
# 1) 生成 48 个 SVG、manifest 与两份表（幂等，重跑结果一致）
python tools/build_icons.py
# 预期：icons: 24 / svg files: 48 / manifest: icons/manifest.json

# 2) 验收脚本：AC1–AC3 + 结构/清单/卫生共 18 项
python tests/verify_assets.py
# 预期：18 total, 18 passed, 0 failed；进程退出码 0

# 3) 生成自包含预览页
python tools/build_preview.py
# 预期：写出 preview/index.html（约 140 KB）

# 4) 把 48 个 SVG 注入 Figma 插件
python tools/build_figma_plugin.py
# 预期：icons injected: 24 / code.js 约 41 KB
```

Windows 下 `python` 若指向 3.11+ 可直接运行；脚本内路径全部相对仓库根目录，不写绝对路径。

### 用 Figma 打开 `.fig` 源文件（已实际执行并原生回存）

2026-12-20 本地时间（UTC+8）在 **Figma Desktop 126.12.8** 中实际执行：Home → Import → Import from computer，选择首轮交付的 `.fig`（当时 150358 字节，SHA-256 前缀 `2f7ad58c7faca16c`），导入后成为独立文件 `2736-brand-icon-components`。页面面板只列 1 页「2736 图标组件」，图层树可见 3 个顶层画板：

1. `component-page-24-objects-line-fill`（1760×760）：24 个组件集 `ic-<slug>`，每个组件集 `Style` 属性含 `line` 与 `fill` 两个变体；
2. `variants-matrix-48-line-fill`（1760×560）：24 组 × line / fill 两个实例（48 个实例）的对照；
3. `three-sizes-overview-24-48-96`（1760×720）：24 / 48 / 96 px 三档尺寸总览（每档 24 个实例，共 72 个实例）。

在导入后的真实窗口里用 Figma 的 Find 搜 `ic-enterprise`：得到 3 条（该组件集及其两个子变体），画布标出 `2 Variants`，右侧属性面板显示 `Style · line, fill`；UI Automation 原文另见 `docs/checks/figma-native/figma-native-enterprise-variants.uia.txt`。随后在 Figma 中执行 **File → Save local copy…**，把另存文件（**121810 字节，SHA-256 `a78fb34a81ad1ffba2fd2c34c9aee4729ee7c2c43831d556ac72bf08d74a1a25`**）替换仓库的原 `.fig`。

- 窗口截图：`docs/checks/figma-native/figma-native-enterprise-variants.png`（2560×1390，真实 Figma 窗口 100%）。它是 2560×1440 桌面显示区域的原始窗口截图，仅裁去顶部 50 px 的无关标签栏，未改动画布；同目录 `.ocr.json` 是 RapidOCR 的文字识别记录（机器 OCR 可能有误，截图是主证据）。
- 回存后重新解码：`openfig-core@0.4.1` 得 `storedNodes: 578`、`header: fig-kiwi 101`；`@open-pencil/cli@0.18.0` 得 `totalNodes: 1299`、`COMPONENT_SET 24`、`COMPONENT 48`、`INSTANCE 120`（48 + 72）、`TEXT 103`，字体 Noto Sans SC。三画板仍为 1760×760 / 1760×560 / 1760×720，逐组件集仍为 `Style=[line, fill]`。原生回存没有改变结构，但改变了文件身份（字节数/SHA-256/容器内成员），当前仓库是**回存后的文件**。

### 复现 `.fig` 结构校验（固定版本依赖 + 零依赖容器校验）

以下命令均在仓库根目录执行。两条线互不依赖：

- **语义解码（需 Node.js 18+ 与 npm）**：`package.json` 的 `devDependencies` 精确固定 `@open-pencil/cli@0.18.0`（开源 OpenPencil 项目的 npm 包，bin 名 `openpencil`，项目仓库 <https://github.com/open-pencil/open-pencil>）与 `openfig-core@0.4.1`（独立 `.fig` 解析器，项目仓库 <https://github.com/OpenFig-org/openfig-core>）。`package-lock.json`（lockfileVersion 3，192 个包条目含根）锁定全部传递依赖的版本与 sha512 完整性；`npm ci` 只按 lock 安装，不再解析版本范围。二者都是第三方开源解析器，**不是 Figma 官方校验器**；Figma Desktop 实际导入/另存证据是独立一层，见上一节。它们对当前文件重跑，验证的是原生回存后的同一份字节。
- **容器 / 哈希 / 快照完整性（零 npm 依赖）**：`python tools/verify_fig_archive.py` 只用 Python 标准库（`zipfile` / `hashlib` / `struct` / `json`）。

```bash
npm ci                               # 按 package-lock.json 安装固定版本；node_modules/ 已被 .gitignore 忽略
npm run verify:fig                   # openfig-core：storedNodes 578，header fig-kiwi 101
npm run audit:fig                    # openpencil info + query //COMPONENT_SET：1 页 / totalNodes 1299 / count 24
npm run snapshot:fig                 # 用固定版本解析器重建 docs/checks/figma-structure.json
python tools/verify_fig_archive.py   # 38 项 PASS：.fig 身份、ZIP 成员、PNG、header、快照交叉断言
```

以上命令在干净副本中的实测输出（`npm ci` 安装结果、`verify:fig` 的 `storedNodes: 578`、`audit:fig` 的 `totalNodes: 1299`、`snapshot:fig` 写出结果、`verify_fig_archive.py` 的 38/38）见 `docs/checks/figma-repro-v4.log`；`figma-file.log` 与 `figma-repro-v3.log` 是前两轮（150358 字节原文件）的历史记录，不作为当前哈希依据。

- **`verify:fig` 预期**（`tools/fig_structure_audit.mjs`，约 25 行，导入 `parseFig`）：`{"file":"figma/...","bytes":121810,"header":{"prelude":"fig-kiwi","version":101},"storedNodes":578,"types":{"CANVAS":2,"DOCUMENT":1,"FRAME":127,"INSTANCE":120,"SYMBOL":48,"TEXT":103,"VECTOR":177}}`。
- **`audit:fig` 预期**：`info --json` 输出 1 页、`totalNodes: 1299`、`types`（FRAME 171 / TEXT 103 / COMPONENT_SET 24 / COMPONENT 48 / GROUP 176 / VECTOR 657 / INSTANCE 120）与字体 `Noto Sans SC`；`query` 返回 `count: 24` 个 `COMPONENT_SET`。
- **`docs/checks/figma-structure.json`（约 11.7 KB，550 行）**是语义解码快照：`source.sha256` 绑定 `.fig` 字节；`page.name` 为「2736 图标组件」；`artboards[]` 列出三张画板的名字、类型、尺寸、子节点数、实例数、实例尺寸分布；`componentSets.items[]` 列出 24 个组件集及各自的 `Style=line` / `Style=fill` 两个 `COMPONENT` 变体（每个 24×24）；`allHaveStyleLineAndFill: true`；`sceneCounts` 为场景图遍历口径（1299 节点），`storedCounts` 为 openfig-core 存储口径（578 节点，header 101）。它由 `npm run snapshot:fig` 重建，预期写回内容与仓库内一致。
- `python tools/verify_fig_archive.py` 把提交的 `.fig` 字节（SHA-256 `a78fb34a81ad1ffb...`，121810 字节）与快照、`icons/manifest.json`、`package.json`、`package-lock.json` 逐项交叉断言；它**不做** fig-kiwi 语义解码、不验证显示效果；截图/UIA 与解析器输出另行佐证。
- 节点口径仍有两种：`totalNodes: 1299` 是 OpenPencil 的场景图遍历计数（含 120 个 `INSTANCE` 展开后的子树 724 个，非实例 575 个）；`openfig-core` 的 `storedNodes: 578` 是文件内实际存储节点（含 DOCUMENT 1 / CANVAS 2，不展开实例；`SYMBOL` 48 对应场景图 `COMPONENT` 48）。两者不是同一口径。
- 原生回存后的 ZIP 成员（`python tools/verify_fig_archive.py` 实测）：`canvas.fig` 110372 字节 / `thumbnail.png` 10410 字节 / `meta.json` 332 字节 / `images/` 空目录 0 字节；`canvas.fig` 头为 `fig-kiwi` + 小端 uint32 101，`thumbnail.png` 的 IHDR 为 320×400，`meta.json` 的 `client_meta.thumbnail_size` 同为 320×400，并记录 `file_name: 2736-brand-icon-components`、`exported_at: 2026-12-19T22:34:19.974Z`。

### 在 Figma 中重建组件页

```text
Figma 桌面版 → 新建设计文件 → 右侧主菜单 Plugins → Development → Import plugin from manifest…
选择仓库内的 figma-plugin/manifest.json → 运行插件 “2736 Icon Set Builder”
```
插件在当前文件中新建页面「2736 图标组件」并生成三个画板（重复运行会先清空同页内容，结果幂等）：

1. `component-page-24-objects-line-fill`：24 个组件集，每个组件集含 `Style=line` 与 `Style=fill` 两个变体；
2. `variants-matrix-48-line-fill`：48 个实例的变体对照（左 line / 右 fill），用于目视确认两套风格同源；
3. `three-sizes-overview-24-48-96`：24 个线性图标在 24 / 48 / 96 px 三档下的总览。

Figma 不支持 `currentColor`，插件按规范把路径颜色绑定为单色 `#131822`；交付到代码侧时以 SVG 中的 `currentColor` 为准（`docs/icon-spec.md` 第 3 节）。

## 4. 验收标准逐条证据

### AC1 隐喻说明表覆盖 24 个图标，每项有一句隐喻说明

- 入口：`docs/metaphors.md`（由 `tools/build_icons.py` 从 `tools/icon_defs.py` 生成）。
- 实测：`python tests/verify_assets.py` 前 4 项检查，`rows=24`、`parsed=24`、每句以句号收尾、24 条互不相同，全部 PASS（`docs/checks/verify-assets.log`）。
- 示例：资源对接 = 两个圆节点由一条横线相连；合同 = 文档页右下压一枚圆形印章；租约 = 文档页旁放一把钥匙。

### AC2 交付 48 个 SVG，文件名与清单表一一对应（脚本比对，差集为空）

- 入口：`icons/line/`、`icons/fill/`、`icons/manifest.json`。
- 操作：`python tests/verify_assets.py` 用集合差比对磁盘与清单。
- 实测：`svg file count == 48`、`on-disk minus manifest is empty [extra=[]]`、`manifest minus on-disk is empty [missing=[]]`、`naming convention ic-<slug>-(line|fill).svg [bad=[]]`，4 项均 PASS。
- 命名规则：`ic-<slug>-line.svg` / `ic-<slug>-fill.svg`，slug 全小写、连字符分隔。

### AC3 所有 SVG 的 viewBox 为 0 0 24 24 且颜色为 currentColor

- 操作：`python tests/verify_assets.py` 逐个解析 48 个文件（文本检索 + XML 解析双路）。
- 实测：`AC3 all 48 svg use 0 0 24 24 + currentColor only [problems=[]]` PASS；同时校验 `width/height="24"`、无写死十六进制色值、`fill`/`stroke` 只允许 `currentColor` 或 `none`、线性变体描边统一 1.5、面性变体使用 `fill-rule="evenodd"` 负形。

### AC4 Figma 中 24 个组件都有 line 与 fill 两个变体，并附三种尺寸总览图

- 入口与主证据：**Figma Desktop 实际导入、核对并经 File → Save local copy 原生回存的 `figma/2736-brand-icon-components.fig`**（121810 字节，SHA-256 前缀 `a78fb34a81ad1ffb`；详见第 3 节）。首轮交付的 150358 字节原文件已由该回存件替换。
- 原生操作（2026-12-20，UTC+8）：Figma Desktop 126.12.8 → Home → Import → Import from computer 导入旧 `.fig`；打开后是独立文件，页面面板仅 1 页「2736 图标组件」；Find `ic-enterprise` 得 3 条（组件集 + 2 子变体），画布有 `2 Variants`，右侧属性面板为 `Style · line, fill`。随后 File → Save local copy… 另存并替换仓库文件。
- 原生窗口证据：`docs/checks/figma-native/figma-native-enterprise-variants.png`（2560×1390，真实 Figma 窗口 100%；截图只裁去顶部 50 px 无关标签栏，未改画布）；同目录 `.ocr.json`（RapidOCR，辅助检索）与 `.uia.txt`（UI Automation 原文，含变体数 2、`Style ・line, fill` 与 Style=fill 组件定义行）。
- 回存后结构（两个固定版本第三方开源解析器重跑）：`figma-structure.json` 记录 1 页，`component-page-24-objects-line-fill` 内 `COMPONENT_SET` 24、`COMPONENT` 48，每个组件集恰有 `Style=line` 与 `Style=fill` 两个 24×24 变体，`allHaveStyleLineAndFill: true`；另有 `variants-matrix-48-line-fill` 的 48 个实例与 `three-sizes-overview-24-48-96` 的 24/48/96 px 三档各 24 个实例（共 72 个）；全文件 120 个实例、`totalNodes: 1299`、`storedNodes: 578`。命令与预期字段见第 3 节，实际输出见 `docs/checks/figma-repro-v4.log`。
- 完整性：`python tools/verify_fig_archive.py` 对当前原生回存文件及其快照交叉断言 38/38 PASS；它验证容器/哈希/快照一致性，语义解码由上述两个固定版本解析器完成。`docs/checks/figma-file.log`、`figma-repro-v3.log` 是前两轮原文件时期的历史日志。
- 可选重建（不替代原生回存证据）：`figma-plugin/` 与 `assets/figma-component-page.png`、`figma-variants-matrix.png`、`figma-three-sizes.png` 3 张插件运行截图；`python tests/verify_figma_plugin.py` 校验插件载荷/画板定义并核对 3 张截图为 2440×1380 PNG（19/19 PASS）。
- 插件构建数字：24 个组件集、48 个变体组件、72 个尺寸实例（24 图标 × 3 档）。

## 5. 目录结构

```text
icons/            line/ fill/ 各 24 个 SVG + manifest.json
docs/             metaphors.md（隐喻表） icon-catalog.md（清单表） icon-spec.md（规范） checks/（当前实跑日志 figma-repro-v4.log、figma-structure.json、figma-native/ 原生窗口证据；早期日志保留）
figma/            2736-brand-icon-components.fig（Figma 源文件：1 页，24 组件集 × line/fill，3 画板）
figma-plugin/     manifest.json + code.js（含 48 个 SVG 内联载荷，可选重建）
tools/            build_icons.py icon_defs.py svgkit.py build_preview.py build_figma_plugin.py figma_plugin_template.js
                  fig_structure_audit.mjs（openfig-core 存储节点计数） fig_structure_snapshot.mjs（重建结构快照）
                  verify_fig_archive.py（零依赖：容器/哈希/快照交叉校验）
package.json      npm scripts：verify:fig / audit:fig / snapshot:fig / verify:archive；devDependencies 固定两个解析器版本
package-lock.json 锁定传递依赖版本与 sha512 完整性（npm ci 用）
tests/            verify_assets.py（AC1–AC3 + 结构/清单/卫生） verify_figma_plugin.py（AC4 插件载荷与截图）
preview/          index.html（自包含预览，含三档尺寸与深色底对照）
assets/           figma-*.png（组件页 / 变体对照 / 三种尺寸） icon-set-*.png（总览渲染）
```

## 6. 设计要点

- **一套几何、两种表达**：每个图标只在 `tools/icon_defs.py` 里描述一次路径，`-line` 按 1.5 px 描边输出，`-fill` 用同一组轮廓做实心并挖负形，因此两套变体的位置与比例天然一致。
- **隐喻互不混淆**：合同（文档 + 圆印章）/ 租约（文档 + 钥匙）/ 知识库文档（摊开的书）三种文档类图形主体轮廓完全不同；两个 AI 助手分别用「胸像 + 四角星」（员工侧、能力象征）与「戴耳麦的人头 + 话筒臂」（会员侧、在场服务）两套形状语言，均与普通会员的方框头像位拉开距离。完整对照见 `docs/icon-spec.md` 第 4 节。
- **无第三方图形**：48 个图形全部由矩形、圆、线段、折线、箭头、星形等基础几何自绘，不使用任何第三方商标、应用图标或聊天软件气泡轮廓。
- **主题自适应**：颜色只用 `currentColor`，深浅底由宿主文字色决定；次要细节用 35% 透明度分层，不依赖色板。
- **可访问性**：每个 SVG 带 `role="img"` 与 `aria-labelledby` 指向文件内 `<title>`，装饰性复用时由调用方加 `aria-hidden="true"`。

## 7. 已知限制与对接说明

- 仓库提供 `.fig` 源文件（`figma/2736-brand-icon-components.fig`，是 **Figma Desktop 126.12.8 实际导入并 File → Save local copy 另存的结果**）以及插件源码、构建截图；未发布对外托管的 Figma 链接，按第 3 节步骤也可在任意 Figma 桌面版重建同一页面。原生导入/变体的窗口截图、OCR、UI Automation 在 `docs/checks/figma-native/`；语义结构另由 `openfig-core` 与 `@open-pencil/cli` 两个第三方开源解析器（固定版本）验证。本轮在 Windows 的 Figma Desktop 126.12.8 验证，未在 Figma Web、其他操作系统或更多版本重复测试；OCR 系机器识别，仅供检索，窗口截图为主证据。
- Figma 内路径颜色为单色 `#131822`（Figma 无 `currentColor`）；代码侧以 SVG 的 `currentColor` 为准。
- 本组为纯静态图形资产，无后端接口、无数据库依赖；业务侧接入点只有两个：直接引用 `icons/` 下的 SVG，或在 Figma 中引用同名组件集。
- 预览页与截图用于目视核对，不参与自动化断言；自动化断言全部落在 `tests/` 两个脚本上。
