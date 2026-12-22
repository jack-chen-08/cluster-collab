# 会员空间平台 · 上线物料基础规范（占位版 v1.0）

本仓库是这批上线物料的**单一来源**：占位标识、5 色色板、两款开源字体与 4 级字号、12 栏网格、8 个辅助图形，以及源文件与导出规范。海报、社交媒体模板、邮件、欢迎包、导视、活动物料都从这里取令牌与组件，改一处即全量同步。

所有内容均为虚构占位物料，不含任何真实品牌名、真实企业标识或真实人物肖像；校验脚本会逐文件扫描确认。

## 快速验收

| 事项 | 命令 / 位置 | 期望 |
| --- | --- | --- |
| 规范文档 | docs/brand-spec.md（同源导出 docs/brand-spec.pdf、docs/brand-spec.docx） | 含色板表、对比度表、字号表、标识三组合、辅助图形、命名与导出规范 |
| 一键自检 | `python scripts/verify_spec.py` | 24 条断言全通过，末行 `SPEC_CHECK_OK`，日志 docs/checks/verify_spec.log |
| 一键替换标识 | `python scripts/replace-logo.py --demo` | 副本演示，前后 SHA-256 写入 docs/checks/replace-logo.log |
| 三种标识组合 | logo/logo.svg | 3 个 symbol，页面全用 `<use>` |
| 五色板 | colors/colors.json、colors/colors.csv | 每色 HEX/RGB/CMYK + 7 组 ≥ 4.5:1 对比度 |
| 字体授权 | typography/fonts/licenses/ | 两份 SIL OFL 1.1 原文 |
| 辅助图形 | shapes/shapes.svg | 8 个 symbol，全部矢量 |

## 目录结构

```
logo/            标识母版（5 个 symbol + 示例页）、三个派生文件、轮廓版、exports/
colors/          色板来源 palette.json、生成物 colors.json / colors.csv / palette.svg、exports/
typography/      字体元数据与两款字体的 OFL 原文、四级字号令牌、CSS 变量、字级样张、exports/
shapes/          8 个辅助图形与用途清单 shapes.manifest.json、exports/
layout/          网格参数 grid.json、公式与计算表 grid.md、两张网格示意图
samples/         3 张示例物料（A2 海报、1080 社媒卡、A5 欢迎卡）及其模板
docs/            规范文档 md / docx / pdf、checks/ 下的校验与替换日志
scripts/         全部构建、渲染与校验脚本
```

## 环境

- Python 3.11+；脚本依赖 `python-docx`、`reportlab`、`fonttools`、`pillow`（其余为标准库）。
- PNG 预览用无头浏览器渲染（Edge 或 Chromium），仅用于出图与目检，不是规范的一部分。
- **字体不进仓库**：两款字体均为 OFL 1.1，允许再分发，但为避免仓库体积与版本漂移，构建时按写死的 SHA-256 取回（校验失败即中止）。

## 从零复跑

```
python scripts/fetch_fonts.py        # 按 SHA-256 取回 Noto Sans SC / Inter，并实例化静态字重
python scripts/build_logo_files.py   # 派生 横版 / 竖版 / 单色 三个独立 SVG
python scripts/gen_color_assets.py   # 生成 colors.json / colors.csv / palette.svg（含对比度复算）
python scripts/gen_layout_grids.py   # 生成两张 12 栏网格示意图
python scripts/build_samples.py      # 用模板 + 标识 defs 生成 3 张示例物料
python scripts/build_outlined_logo.py # 生成无字体环境用的轮廓版标识
python scripts/build_doc.py          # 由 brand-spec.md 生成 docx 与 pdf
python scripts/render_png.py --all   # 全部 PNG 导出到各自 exports/
python scripts/verify_spec.py        # 逐条校验 AC1–AC5
```

## 脚本说明

| 脚本 | 作用 | 输入 → 输出 |
| --- | --- | --- |
| fetch_fonts.py | 取回并校验字体，实例化静态字重 | 上游 URL → .cache/fonts/ |
| build_logo_files.py | 从母版派生三个独立标识文件 | logo/logo.svg → logo/*.svg |
| build_outlined_logo.py | 文字标转曲备份 | logo/logo.svg → logo/logo-outlined.svg |
| build_samples.py | 把标识与辅助图形注入模板 | samples/_templates/*.tpl → samples/*.svg |
| gen_color_assets.py | 计算 RGB/CMYK/对比度 | colors/palette.json → colors/* |
| gen_layout_grids.py | 按参数现算网格 | layout/grid.json → layout/poster-grid*.svg |
| build_doc.py | 规范文档排版 | docs/brand-spec.md → docx / pdf |
| render_png.py | 无头浏览器出 PNG | SVG → 各 exports/ |
| replace-logo.py | **一键替换标识** | 新图形/新文字 → 母版 + 全部派生文件 |
| verify_spec.py | AC 逐条断言 | 全仓库 → docs/checks/verify_spec.log |

## 自检输出

```
# 断言 24 条，通过 24 条，失败 0 条
# AC1–AC5: AC1=PASS AC2=PASS AC3=PASS AC4=PASS AC5=PASS
SPEC_CHECK_OK
```

任一条失败即返回非零退出码，并在日志里给出失败项与实测值。

## 替换标识（正式标识确定后）

1. 准备新图形 SVG（任意 viewBox）与新文字标；
2. `python scripts/replace-logo.py --mark-file new-mark.svg --wordmark 新文字标`；
3. 脚本改写 logo/logo.svg 母版里的 symbol，并按新文字宽度重算 viewBox；
4. 自动重跑四个派生脚本，更新 logo-horizontal / vertical / mono、轮廓版、3 张示例物料与 PNG；
5. 校验：`python scripts/verify_spec.py`，并对照 docs/checks/replace-logo.log 的 before → after 哈希。

想先看效果而不动交付物：`python scripts/replace-logo.py --demo`（在 .cache/replace-demo 副本里完整执行一遍）。

## 导出规范（摘要）

| 场景 | 参数 |
| --- | --- |
| 屏幕 | sRGB、PNG-24、@1x/@2x/@3x 从矢量重出、命名 `<物料>-<尺寸>@<倍率>.png` |
| 印刷 | CMYK、PDF/X-4 兼容、出血 3 mm、位图 ≥ 300 dpi、字体嵌入或附轮廓副本、总墨量 ≤ 300% |
| 标识 | 横版/单色最小宽 132 px（印刷 35 mm）、竖版 96 px（26 mm）、四周留图形标高度 0.5 倍安全空间 |

CMYK 为无 ICC 的朴素换算值（公式与偏差声明见规范 3.2 节），印刷前须按印厂 ICC 打样校准。

## 字体授权

- Noto Sans SC：SIL Open Font License 1.1，保留字体名 Source，本仓库未修改字形，仅实例化字重；
- Inter：SIL Open Font License 1.1，可用于商业项目与 PDF 嵌入；
- 授权原文见 typography/fonts/licenses/，字体二进制不随仓库分发。

## 已知限制

- 无 ICC 配置文件，CMYK 为换算值，需打样；
- 本机没有 Word 也没有 LibreOffice，PDF 由 ReportLab 用同一份 Markdown 排版生成，docx 为可继续编辑的母版，两者内容一致但分页不同；
- PNG 预览由无头浏览器渲染，字体走系统兜底，最终印刷以矢量源文件为准。

## 许可

文档与设计资产版权归委托方所有；构建脚本可自由复用；字体遵循各自的 OFL 1.1。