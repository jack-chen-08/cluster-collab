# clawhunt-2703-logo-color-versions

会员空间平台 · 品牌规范第三页「03 标志色彩」的交付仓库：**12 个标志色彩版本 SVG**、**色彩版本 × 背景 允许/禁止矩阵**（每格对比度，低于 3:1 标「禁止」）、**12 条错误用法示例**（红叉 + 一句说明）、**HEX / RGB / CMYK / 专色 色值表**、**特殊工艺最小线宽**，以及可编辑源文件、一键重建脚本与逐条校验脚本。

示例品牌名为虚构的 SPACEHUB。文中机构、人名、电话、邮箱、域名均为虚构（example.com / example.invalid），不含任何客户名称与真实个人信息。

## 交付物一览

| 交付物 | 路径 | 验收标准 |
| --- | --- | --- |
| 12 个标志 SVG（横版 6 + 纯图形 6） | `logo/horizontal/spacehub-horizontal-<色彩版本>.svg`、`logo/symbol/spacehub-symbol-<色彩版本>.svg` | AC1 |
| 背景矩阵（36 格） | `spec/matrix/background-matrix.svg` | AC2 |
| 错误用法 12 例（总览 + 单例） | `spec/misuse/misuse-overview.svg`、`spec/misuse/misuse-01…12-*.svg` | AC3 |
| 色值表 | `spec/color/color-table.svg`、`spec/color/color-versions.json` | AC4 |
| 特殊工艺与最小线宽 | `spec/special-finish/special-finish.svg` | 范围内 |
| 规范页导出 | `dist/03-logo-color-spec.pdf`（11 页 A3 横版，全矢量）、`dist/03-logo-color-spec.docx`（可编辑文字） | 交付物 |
| 组件库（对应 Figma 页面 03） | `source/components.figma.json` + 12 个 SVG | 交付物 |
| 数据源（单一真相） | `source/tokens.json`、`source/logo-colors.json`、`source/glyphs.json` | — |

六个色彩版本：`full-color`（全彩，浅色背景用）、`full-color-reverse`（全彩反白，深色背景用）、`mono-black`（单色黑）、`mono-white`（单色白）、`mono-brand`（单色品牌主色）、`grayscale`（灰度）。

## 运行与测试

只需要 Python 3.9+ 标准库即可重建全部 SVG / JSON 与运行全部校验；PDF 与 DOCX 另需 `PyMuPDF` 与 `python-docx`（可选，缺省时自动跳过）。

```bash
python tools/build.py        # 一键重建：12 个 SVG、矩阵、12 个错误用法、色值表、工艺图、组件库、PDF、DOCX
python tools/check_all.py    # 逐条校验，日志写 docs/checks/*.log，汇总写 docs/checks/summary.json
```

Windows 上中文输出建议加 `-X utf8`（`python -X utf8 tools/check_all.py`）。`check_all.py` 退出码 0 表示 34 条判据全部通过。

## 校验判据（可脚本判定）

| AC | 判据 | 校验脚本 |
| --- | --- | --- |
| AC1 | 仓库内恰好 12 个标志 SVG；文件名同时含组合（horizontal / symbol）与色彩版本（6 个 id）；根元素 `data-lockup`/`data-version` 与文件名一致；无位图、无外链；上色只用本版本色板 | `tools/check_logo_svgs.py` |
| AC2 | 矩阵 36 格（6 版本 × 6 背景）每格印一个 `N.NN:1`；印刷值与 `tools/contrast.py` 按 WCAG 2.1 重算的值一致；低于 3:1 的 21 格有「禁止」标记且用红色禁止框（#E03131，4px），≥3:1 的 15 格用允许框（#0E1B33，2px），每格恰有一个框 | `tools/check_matrix.py` |
| AC3 | 不少于 12 个错误用法；12 类错误（拉伸、旋转、改色、加描边、加投影、加渐变、重排元素、换字体、小于最小尺寸、侵入安全空间、杂乱背景、低对比度）齐全；每例一个红色叉号（#E03131）与一句说明；12 个单例 SVG 均可独立打开 | `tools/check_misuse.py` |
| AC4 | 6 个色彩版本都在色值表；每行同时给出 HEX、RGB、CMYK；三者互相换算一致；SVG 中实际印出 9 组 HEX / RGB / CMYK / 专色 | `tools/check_colors.py` |
| 交付物 | 规范页 11 页、全矢量（>1000 个绘图指令、0 张位图）；DOCX 有 ≥7 个绑定到段落样式的可编辑文字属性、≥40 段、≥100 个文本 run | `tools/check_pdf_docx.py` |

## 关键数值

- 对比度：WCAG 2.1 相对亮度公式，`ratio = (L_light + 0.05) / (L_dark + 0.05)`，四舍五入两位；阈值为 `< 3:1` 一律禁止（等于 3.00 也禁止）。
- 矩阵：21 格禁止、15 格允许，例如全彩/浅色 4.46:1 允许、全彩/深色 1.00:1 禁止、全彩反白/深色 3.85:1 允许、单色白/浅色 1.00:1 禁止、单色白/深色 17.17:1 允许。
- 照片背景：统一叠 #000000 遮罩，不透明度 60%–80%，按遮罩后的有效背景色参与计算（60% → #666666，80% → #333333）。
- 最小尺寸：横版 24 mm（120 px），纯图形 10 mm（48 px）；留白不小于图形高度的 0.5 倍。
- 特殊工艺最小线宽：烫金/烫银 0.35 mm、单色丝印 0.25 mm、激光雕刻 0.5 mm、刺绣 1.2 mm（刺绣字高不足 10 pt 改用纯图形）。

## 特殊工艺说明

低于最小线宽的细笔画与镂空一律去除，间隙按工艺放大；刺绣需在 1.2 mm 线宽下重绘笔画，小于 10 pt 字高的字标改用纯图形标志。四种工艺的最小线宽、最小间隙与最小字号见 `spec/special-finish/special-finish.svg` 与 DOCX 第八节。

## 与 Figma 页面的对应关系

本仓库没有真实 Figma 文件，`source/components.figma.json` 等价描述 Figma 组件集 `ColorVersion` 的 12 个变体（`Lockup/{horizontal|symbol}/{色彩版本}`）、变量绑定 `versionBindings`（mark / accent / wordmark）、图层顺序与几何尺寸；SVG 内 `<g id="symbol">`、`<g id="wordmark">` 即图层，可直接导入 Figma 或 Illustrator 后另存为组件。

## 仓库结构

```
logo/           12 个标志 SVG（horizontal / symbol）
spec/           矩阵、错误用法、色值表、特殊工艺
source/         tokens.json（单一真相）、logo-colors.json、glyphs.json、components.figma.json
tools/          build.py、contrast.py、brand.py、bg_matrix.py、misuse.py、sheets.py、export_pdf.py、export_docx.py、check_*.py
tests/          pytest 冒烟测试
docs/checks/    校验日志与 summary.json、build.log
dist/           规范页 PDF 与 DOCX
```

## 字体

字标 SPACEHUB 以 DejaVu Sans Bold 转为轮廓存放在 `source/glyphs.json`（DejaVu 字体许可允许嵌入与再分发轮廓），修改字形时用 `python tools/make_glyphs.py <font.ttf>` 重新导出。本仓库不附带字体文件。

## 许可

交付物版权归委托方所有；示例品牌 SPACEHUB 为虚构内容，仅用于本单演示。