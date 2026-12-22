# 会员空间平台 · 名片版式与可编辑印刷模板

两套名片版式（方案 A / 方案 B）、中英文双面印刷 PDF（含 2 mm 出血）、可编辑模板（SVG 文字图层 + Word 段落样式源文件）、**已在 Figma Desktop 126.12.8 实际运行的本地开发插件、真实 `.fig` 导出、三张物理界面截图与机器可读组件规格（v2 返修新增）**、长文本压力测试与印刷规格说明。全部内容为虚构占位数据。

## 环境

- Python 3.11+（只用标准库与 PyMuPDF，PyMuPDF 仅用于复核与预览渲染）
- Node.js 18+（仅用于加载/检查 Figma 插件的纯模型与生成后的 `code.js`，无 npm 依赖）
- 输出目录：`print/`（印刷 PDF）、`template/svg/`（可编辑 SVG）、`template/word/`（段落样式源文件）、`figma/plugin/`（Figma 插件）、`specs/`（组件规格）、`docs/checks/`（自检结果）、`docs/preview/`（预览 PNG）、`docs/screenshots/`（Figma 实测截图）

## 一键复现

```bash
python tools/build.py                 # 生成 6 个印刷 PDF、15 个可编辑 SVG、Word 模板、build-manifest，以及 Figma 插件与规格
python tools/check_ac1_geometry.py    # AC1：页面 94x58 mm、TrimBox 90x54 mm、DeviceCMYK、无 RGB/灰度/位图
python tools/check_ac2_editable.py    # v1 的 AC2 可编辑模板检查：SVG/Word 至少 7 个可编辑文字属性
python tools/check_ac3_safe_area.py   # AC3：12 页文本包围盒全部落在安全区内，字号 >= 6 pt
node tools/check_figma_plugin.mjs     # v2 新增 AC2：Figma 插件静态 + 纯模型检查（128 项），写 ac2-figma.json
node tools/check_figma_evidence.mjs   # v2 新增 AC2：Figma 真实运行证据的存在性、字节数、SHA-256、PNG 尺寸与 .fig ZIP 校验（50 项）
node tools/figma_plugin/smoke.mock.mjs # 可选：模拟 Figma API 的冒烟（47 项），非 Figma 运行时
python tools/evidence_pdf_properties.py  # 导出 PDF 页面属性文本、JSON 与 PNG 截图（需 PyMuPDF、Pillow）
```

任一脚本失败即以非零码退出，可直接接入 CI。

## 产物

| 路径 | 内容 |
| --- | --- |
| `print/p1-scheme-a.pdf`、`print/p1-scheme-b.pdf` | 虚构人员 1（林知远，典型长度）双面印刷文件，方案 A/B |
| `print/p2-scheme-a.pdf`、`print/p2-scheme-b.pdf` | 虚构人员 2（欧阳若溪）双面印刷文件 |
| `print/stress-scheme-a.pdf`、`print/stress-scheme-b.pdf` | 长文本压力测试样例（中文职务 2 行、英文职务/部门超长） |
| `template/svg/*.svg` | 可编辑模板：每个字段是一个命名文字图层（`field-<name>`），带 `data-field` / `data-max-chars` / `data-max-lines` / `data-fit` 元数据 |
| `template/svg/_guides/*.svg` | 带安全区、裁切线、出血线辅助框的空版，仅供排版校核 |
| `template/word/card-template.docx` | 段落样式源文件（`Card / Name zh / Name en / Title / Dept / Contact` 等 15 个样式），正文无占位符 |
| `template/spec/fields.json` | 15 个可编辑字段的名称、字数上限、行数上限、字号下限与缩放规则 |
| `figma/plugin/manifest.json` + `code.js` + `README.md` | v2 新增：可导入的 Figma 本地开发插件；已在 Figma Desktop 126.12.8 运行，生成方案 A/B 名片组件（2 个组件集、4 个变体）与 TEXT 属性 |
| `figma/2735-card-components.fig` | v2 新增：上述插件在 Figma Desktop 运行后以 Save local copy 导出的真实本地副本（110063 字节），不是手制或将其他格式改后缀；元数据仍为 `Untitled`、`exported_at` 为 2026-12-19 17:20:48（+08:00） |
| `specs/figma-component-spec.json` | v2 新增：机器可读组件规格：两组属性及默认值、四变体文字层绑定、坐标/字号/颜色、二维码行段 |
| `docs/screenshots/figma-properties-scheme-a.png`、`figma-properties-scheme-b.png`、`figma-canvas.png` | v2 新增：本机 Figma 物理桌面界面的三张真实截图（均 2560×1440），分别选中方案 A、选中方案 B、画布同时查看 A/B；右侧 Properties 面板可见属性 |
| `tools/figma_plugin/`、`tools/build_figma_plugin.py`、`tools/check_figma_plugin.mjs`、`tools/check_figma_evidence.mjs` | v2 新增：纯函数模型、插件模板、生成器、静态/模型检查（128 项）与真实证据完整性检查（50 项） |
| `docs/FIGMA-IMPORT.md` | Figma 本地开发插件的安装/运行步骤、字段与属性清单、真实运行方法与取证局限；v1 的 SVG 拖入重建步骤已由真实插件流程取代 |
| `docs/checks/*.json` | 验收自检的机器可读结果；v2 新增 `ac2-figma-run.json`（真实运行记录、哈希、OCR 观察与局限）、`ac2-figma.json`（静态/模型）、`ac2-figma-evidence.json`（证据复核）、`ac2-figma-simulated.json`（模拟 API，非 Figma） |
| `docs/PRINT-SPEC.md` | 印刷规格：色域、出血、安全区、最小字号、纸张克重、工艺建议 |
| `docs/evidence/pdf-properties.*` | AC1 要求的文件属性证据（文本 + PNG） |
| `docs/checks/ac2-figma-run.json` | v2 新增：Figma 实测运行记录：时间、方法、manifest id、code.js SHA-256、实际 TEXT 属性计数依据、四件二进制证据的大小/SHA-256/解析结果、OCR 观察及局限 |

## Figma 组件（v2 返修新增）

`figma/plugin/code.js` 是自包含的 Figma 本地开发插件，运行后在当前 Figma 文件里新建/复用页面 `2735 · 名片组件`，用真实的 `figma.createComponent`、`figma.combineAsVariants` 生成两组组件：

| 组件集 | TEXT 属性数 | 正面绑定的文字层 | 背面绑定的文字层 |
| --- | --- | --- | --- |
| 名片 / 方案 A | **15** | 10 | 10 |
| 名片 / 方案 B | **13** | 7 | 11 |

每个属性由 `setNode.addComponentProperty("字段｜中文名", "TEXT", p1 默认值)` 注册，绑定到变体内 `field-<字段>` 文字子层（`componentPropertyReferences.characters`）。最短安装步骤：Figma 桌面端新建空白文件 → Plugins → Development → Import plugin from manifest… → 选 `figma/plugin/manifest.json` → 运行 ClawHunt 2735 · 名片组件生成器 → 在右侧属性面板逐项改字。字段与排错见 `docs/FIGMA-IMPORT.md`。

**Figma 实测取证（2026-12-19，主会话在 Windows 本机 Figma Desktop 126.12.8 现测）**：新建空白本地文件（仍名 `Untitled`）→ Plugins → Development → Import plugin from manifest… → 选择 `figma/plugin/manifest.json` → 运行 ClawHunt 2735 · 名片组件生成器 → 人工选中组件集查看右侧 Properties 面板 → 用 Save local copy 导出 `.fig`。运行窗口为 17:14–17:22（+08:00）；`.fig` 的 `meta.exported_at` 为 17:20:48，三张截图约 16:59–17:19。实际生成两组组件集 `名片 / 方案 A` 与 `名片 / 方案 B`、4 个 Side=Front/Back 变体；运行时从 `componentPropertyDefinitions` 断言实际 TEXT 属性数（A=15、B=13）通过，三张物理桌面截图的右侧面板及 OCR 观察与该计数一致。截图与 `.fig` 都是本次真实运行产物，证据大小和 SHA-256 见 `docs/checks/ac2-figma-run.json`，`node tools/check_figma_evidence.mjs` 实测 50/50 通过。
**如实说明局限**：没有 Figma 云端链接（这是本机本地文件，不是可共享的在线 Figma 文件）；没有云端 API/MCP 生成，运行时由人工在桌面 UI 导入、点击运行并选层取证；截图是桌面屏幕图而非矢量导出，OCR/人工读图是属性数量的辅助证据，运行时断言是程序内证据；模板的固定文本框/行数不会在 Figma 里自动缩排，改字超限仍需按 `docs/FIGMA-IMPORT.md` 调整；屏幕近似色不等于印刷 CMYK。既有静态/纯模型检查（128/128）与明确标注为模拟的 API 冒烟（47/47）仍不等于 Figma 运行时，真实运行由上述独立证据与 50 项检查记录。

## 结构

```
tools/cardkit/            几何、色板、字体、文本排布、PDF 绘制、SVG 与 DOCX 导出
tools/check_ac*.py        v1 三项验收自检（PDF 几何、SVG/Word 可编辑、安全区）
tools/figma_plugin/       可被 Node require 的纯模型 card-model.js、插件模板、模拟 API 冒烟
tools/build_figma_plugin.py  从 cardkit 数据生成 figma/plugin 与 specs 规格
tools/check_figma_plugin.mjs  Figma 插件静态 + 纯模型检查（128 项）
tools/check_figma_evidence.mjs  Figma 真实运行记录与二进制证据检查（50 项）
figma/plugin/             manifest.json、自包含 code.js、card-data.json、README.md
figma/2735-card-components.fig  Figma Desktop 实测后导出的本地副本
specs/                    figma-component-spec.json（机器可读组件规格）
docs/screenshots/         Figma Desktop 实测三张截图（2 面板 + 1 画布）
data/people.json          虚构人员与字段值（含「全部为虚构」声明）
```

排版逻辑集中在 `tools/cardkit/plan.py`（每套版式的文本框坐标）与 `tools/cardkit/textfit.py`（单行字段缩字号 + 有限字距压缩，多行字段缩字号 + 换行；任何字段都不得低于 6 pt，放不下就抛错而不是溢出）。Figma 插件把同一 `plan.py` 的数据换成 px 并建真实组件；方案 B 正面的居中修复先改 `plan.py`，再由 `tools/build.py` 同时重建印刷 PDF/SVG/Word、规格与插件。

## 设计取舍

- 版面全部落在 `SAFE_RECT=(6,6,86,50)` mm 内，`plan.py` 在构建时断言，越界直接失败。
- 单行字段（姓名、职位、联系方式）优先缩字号，其次在 -1.2 pt 内压缩字距；仍放不下则报错，不做隐形溢出。
- 颜色只用 DeviceCMYK，正文墨色 `C85 M45 Y45 K45`（深青），强调色 `C10 M32 Y72 K08`（黄铜，烫印目标）。插件里的屏幕近似色仅用于 Figma 编辑预览，不替代印刷 CMYK。
- 二维码按矢量模块绘制，指向虚构地址，不引用任何真实页面。

## 许可与数据

全部人名、电话、邮箱、地址、公司名与二维码目标均为编排测试用的虚构内容（见 `data/people.json` 中的声明），可自由替换为真实信息后重新构建。
