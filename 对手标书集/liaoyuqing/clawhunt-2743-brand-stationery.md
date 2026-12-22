# MERIDIAN 会员空间 · 品牌信纸与信封套件

A4 信纸（打印 PDF + 电子 .docx 模板）、DL 与 C4 信封印刷文件，以及整套可复跑的生成脚本、
验收脚本与证据日志。品牌、地址、电话、人名全部为虚构示例，不对应任何真实企业或个人。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `out/letterhead_template.docx` | 电子信纸模板（可编辑 .docx），开启「首页不同」，内置「正文」「标题」「小标题」「落款」四种段落样式 |
| `out/letterhead_electronic.pdf` | 上述模板经 LibreOffice 直接导出的 2 页打印版 PDF，首页/续页版式与模板一致，可直接打印 |
| `out/letterhead_a4_print.pdf` | A4 信纸印刷版（矢量绘制，非 DOCX 导出），2 页，210 × 297 mm，用于专业印刷 |
| `out/sample_letter.docx` | 示范信件（2 页），收件方与落款均为虚构 |
| `out/envelope_dl_print.pdf` | DL 信封印刷版，2 页（正面 / 背面），页面 226 × 116 mm，成品 220 × 110 mm |
| `out/envelope_c4_print.pdf` | C4 信封印刷版，2 页（正面 / 背面），页面 235 × 330 mm，成品 229 × 324 mm |
| `out/preview/*.pdf` | 截图与分页核对用的预览 PDF（信纸模板、示范信件） |
| `design/*.svg` | 六个等尺寸矢量源文件，可直接导入 Figma 编辑，导入步骤见 `design/figma-import.md` |
| `docs/checks/` | 验收日志与逐页截图（首页 / 续页 / 信封正反面 / 电子信纸 PDF） |

两种信封的页面尺寸都是成品尺寸四边各加 3 mm 出血，并写入 TrimBox：

* DL：成品 220 × 110 mm，页面 226 × 116 mm，TrimBox `(3, 3, 223, 113)` mm；
* C4：成品 229 × 324 mm，页面 235 × 330 mm，TrimBox `(3, 3, 232, 327)` mm。

## 两条复跑路径

| 路径 | 命令 | 依赖 | 预期输出 |
| --- | --- | --- | --- |
| 验证路径 | `python scripts/verify.py`、`python -m pytest tests -q` | 只需 `pip install -r requirements.txt`（reportlab、python-docx、PyMuPDF、pypdf、Pillow、pytest），**无需 LibreOffice** | `checks: 49, passed: 49, failed: 0`；`24 passed` |
| 重建路径 | `python scripts/build_all.py` | requirements.txt + LibreOffice（`SOFFICE_BIN` 或 PATH） | 重新生成 out/ 全部产物与 docs/checks/render 截图；缺 LibreOffice 时打印 `SKIP docx-export: LibreOffice not found (set SOFFICE_BIN)`，其余产物照常生成并以 0 退出 |

验证路径只读取已提交的产物与日志，不调用 LibreOffice；重建路径负责从零生成产物。
`build_all.py --skip-export` 与「找不到 LibreOffice」的行为一致：都只跳过 DOCX→PDF 导出与相应截图，
保留已提交的 `out/letterhead_electronic.pdf` 与 `out/preview/*.pdf`，退出码仍为 0。

LibreOffice 不在 PATH 时用环境变量指定可执行文件：

```bash
# Windows PowerShell
$env:SOFFICE_BIN = "<LibreOffice 安装目录>/program/soffice.com"
# macOS / Linux
export SOFFICE_BIN=/Applications/LibreOffice.app/Contents/MacOS/soffice
```

## 验收与测试

```bash
python scripts/verify.py            # 49 条判据，逐行打印测量值与期望值
python scripts/check_deliverables.py # 同样的判据，写入 docs/checks/*.log，非零退出即失败
python -m pytest tests -q           # 24 个用例，含负向用例
```

`verify.py` 的每条结果都带实测值、期望值与容差（默认 ±0.3 mm），负向用例证明这些判据确实会失败，
而不是永远为真：

* 没有 `w:titlePg` 的 DOCX → `ac1.titlePg` 失败；
* 只设首页页眉、没有续页页眉 → `ac1.both_headers` 失败；
* 首页标志改成 40 mm → `ac1.first_logo_60mm` 失败；
* 页面等于成品尺寸（没有出血）→ `ac2.dl.page_size` 失败；
* 页面有出血但没有 TrimBox → `ac2.dl.trimbox` 失败；
* 电子信纸打印 PDF 只有 1 页 → `ac5.electronic_pdf_pages` 失败；
* 文本里出现真实品牌或未标注「（虚构）」的姓名 → `ac4.no_real_entities` / `ac4.signature_marked` 失败；
* SVG 页面尺寸写错 → `design.*` 失败；
* 仓库里出现令牌、本机绝对路径或未完成标记 → `hygiene.*` 失败。

## 目录结构

```text
brand/brand-tokens.json   品牌令牌：颜色（含 CMYK）、网格、字体回退、信封参数、联系信息
scripts/brandkit.py       字体注册、标志与裁切标记等矢量 helper（对外一律用毫米）
scripts/pdf_tools.py      TrimBox/BleedBox 写入、页面尺寸与截图
scripts/make_*.py         各产物生成器（标志位图、信纸、信封、DOCX、SVG、DOCX→PDF）
scripts/verify.py         验收判据，供 CLI、日志脚本与 pytest 共用
scripts/build_all.py      一键构建
design/                   六个等尺寸 SVG（信纸首页/续页、DL 正反面、C4 正反面）
docs/checks/              summary.log 与逐条 AC 日志、逐页 PNG 截图
tests/                    pytest：正向用例读产物，负向用例造坏样本
```

## 逐条验收对照

| AC | 判据 | 证据 |
| --- | --- | --- |
| 1. DOCX 首页与续页页眉不同 | `ac1.*` 共 11 条：`w:titlePg`、两个 header part 不同、首页标志 60 mm、续页标志 9 mm 且带 PAGE/NUMPAGES 字段、页脚联系信息只在首页 | `docs/checks/ac1-docx-headers.log`、`docs/checks/render/letterhead-docx-p1.png` / `-p2.png` |
| 2. 信封页面 = 成品 + 3 mm 出血 | `ac2.*` 共 6 条：MediaBox = 成品 + 6 mm、TrimBox 偏移 3 mm 且等于成品、四角裁切标记落在出血区内 | `docs/checks/ac2-envelope-bleed.log`、`sizes.log` |
| 3. 示范信件自动套用续页版式 | `ac3.*` 共 7 条：单 section + `titlePg`、导出 2 页、第 2 页页眉为「第 2 页 / 共 2 页」、第 2 页标志 9 mm、第 2 页无联系信息条 | `docs/checks/ac3-sample-pagination.log`、`render/sample-letter-p1.png` / `-p2.png` |
| 4. 收件方与落款均为虚构 | `ac4.*` 共 6 条：收件方「示例科技有限公司」、落款「张三（虚构）」、所有「张三」都带虚构标注、无真实品牌、邮箱只出现 example.com、电话为 000-0000 0000 | `docs/checks/ac4-fiction.log` |
| 5. 电子信纸导出为可直接打印的 PDF | `ac5.*` 共 3 条：2 页、210 × 297 mm、`%PDF-` 头与 `%%EOF` 尾、首页/续页版式不同且文本层含品牌名与虚构标记 | `docs/checks/ac5-electronic-pdf.log`、`docs/checks/render/letterhead-electronic-p1.png` / `-p2.png` |

另有 `letterhead.*`（A4 精确尺寸、矢量标志）、`design.*`（六张 SVG 尺寸与纯矢量）与 `hygiene.*`
（密钥、绝对路径、未完成标记、依赖目录）三组附加判据。

## 已知边界

* **Figma**：`design/` 下六个等尺寸 SVG 是可直接导入 Figma 编辑的矢量源文件（1 用户单位 = 1 mm，
  尺寸已按 mm 校验），文字仍为文本节点，导入与检查步骤见 `design/figma-import.md`。
* **刷新字段**：Word 首次打开时页码字段可能显示缓存值，`Ctrl+A` 后按 `F9` 刷新即可；LibreOffice
  导出会自行计算，`out/preview/` 中即为计算后的结果。
* **页眉标志横向位置**：LibreOffice 导入内联图片时会在左侧附加约 3.2 mm 的图文间距，因此预览里标志
  比版心左边缘右移 3.2 mm；Word 中标志与正文左边缘对齐（20 mm）。印刷版信纸 PDF 的标志精确落在 20 mm。
* **字体**：脚本在本机字体目录中按「微软雅黑 → PingFang SC → Noto Sans SC」「宋体 → Songti SC →
  Noto Serif SC」的顺序查找；缺字体时 `build_all.py` 会以明确文件名报错，不会静默替换。
* 所有联系信息、公司名、人名均为虚构示例，仅用于版式演示。
