# 语气指南排版交付：A4 手册与双面速查卡

品牌语气指南的排版成品与可编辑源文件。手册 A4 竖版 32 页：封面、出版信息、可点击目录、前言、
六章正文（每章四页：导语与要点、正文、是 / 不是对照、落地清单）、两个附录、版本记录、封底。
速查卡为 A4 单页双面两版。屏幕版带书签与内部链接，印刷版为纯 CMYK 且四边各留 3 mm 出血。

## 交付清单

| 文件 | 说明 |
| --- | --- |
| `pdf/manual-screen.pdf` | 屏幕版手册，32 页，RGB，38 条书签，目录 10 条内部链接 |
| `pdf/manual-print.pdf` | 印刷版手册，216 × 303 mm（含 3 mm 出血），纯 CMYK，四角裁切标记 |
| `pdf/card-screen.pdf` | 速查卡屏幕版，A4 双面两页 |
| `pdf/card-print.pdf` | 速查卡印刷版，CMYK，含 3 mm 出血与裁切标记 |
| `docx/manual-source.docx` | 手册可编辑源文件：段落样式 + 品牌名字符样式，文字未转曲 |
| `docx/card-source.docx` | 速查卡可编辑源文件 |
| `doc/样式清单.md` | 段落样式、字符样式与版式令牌清单 |
| `evidence/` | 逐页渲染、联系表、印前检查输出、品牌名替换前后对照等取证图片 |

## 目录结构

```
2679/
  config/brand.json          品牌名、版本、日期
  src/design.py              版心、颜色令牌、字体注册
  src/pdfkit.py              段落排版原语（避头尾、悬挂标点、裁切标记）
  src/content.py             手册与速查卡的全部文字
  src/build_manual.py        手册：屏幕版 + 印刷版
  src/build_card.py          速查卡：屏幕版 + 印刷版
  src/build_docx.py          DOCX 源文件（样式与品牌名 run）
  src/build.py               一键重建全部产物
  src/preflight.py           印前检查（尺寸、TrimBox、颜色算子、字体、书签、链接）
  src/set_brand.py           品牌名统一替换并重建
  src/verify_links.py        目录内链与书签核对
  src/verify_brand_replace.py 品牌名替换前后对照
  src/make_evidence.py       渲染取证图
  src/capture_preflight.py   保存印前检查文本与截图
  tools/check_manual_pdf.py  交付校验（页数、书签、内链、CMYK、出血、速查卡内容）
  pdf/  docx/  doc/  assets/fonts/  build/  evidence/
```

## 构建环境

- Python 3.11，依赖：`reportlab 4.3.0`、`python-docx 1.2.0`、`pypdf 6.x`、`PyMuPDF 1.26.x`、`Pillow`
- 字体已随仓库提供（`assets/fonts/`，SIL OFL 1.1），构建过程不联网
- 无数据库与外部服务依赖；LibreOffice 仅在把 DOCX 转 PDF 供截图时使用，不影响交付产物

## 构建步骤

```bash
cd src
python build.py            # 四份 PDF + 两份 DOCX + 印前检查
python make_evidence.py    # 重新生成 evidence/ 下的渲染图
python verify_links.py     # 目录内链与书签核对
python verify_brand_replace.py  # 品牌名替换前后对照
cd .. && python tools/check_manual_pdf.py --screen pdf/manual-screen.pdf \
    --print pdf/manual-print.pdf --card pdf/card-screen.pdf
```

## 版式与令牌

| 项目 | 取值 |
| --- | --- |
| 成品尺寸 | 210 × 297 mm（A4 竖版） |
| 印刷文件尺寸 | 216 × 303 mm，TrimBox 3 / 3 / 210 / 297 mm，BleedBox 整页 |
| 边距 | 左右 24 mm，天头 33 mm，地脚 30 mm |
| 正文 | Noto Sans SC 10.5 pt / 行距 18.4 pt，首行缩进两字 |
| 主色／强调色 | `#1F2A44`／`#E4572E` |
| 书签 | 38 条：一级 14 条，二级 24 条 |
| 目录 | 10 条内部链接，指向前言、六章、两附录与版本记录 |

屏幕版与印刷版共用同一套排版代码，用 `Palette(mode)` 在 RGB 与 CMYK 两套色板之间切换；
印刷版页面坐标整体偏移 3 mm，深色块按出血区延伸，四角绘制带浅色衬底的裁切标记，
因此不需要二次色彩转换或补充出血。

## 印前检查

`python src/preflight.py` 的实际输出（完整输出见 `evidence/preflight.txt`，截图见 `evidence/preflight.png`）：

```
文件: manual-print.pdf  页数: 32
页面尺寸(mm): [216.0, 303.0]  TrimBox(mm): [3.0, 3.0, 210.0, 297.0]  BleedBox(mm): [216.0, 303.0]
出血(左/右/上/下 mm): {left: 3.0, right: 3.0, top: 3.0, bottom: 3.0}
颜色算子: {RGB填充: 0, RGB描边: 0, CMYK填充: 8300, CMYK描边: 192}
字体: NotoSansSC-Regular / -Bold，全部嵌入（子集）
书签: 38  内部链接注释: 10
判定:CMYK 算子 8492 个,R光 0 个 -> PASS
判定:出血 3mm -> PASS
```

屏幕版手册：32 页、书签 38 条、目录内链 10 条、字体全部嵌入（PASS）。
速查卡两版：各 2 页，印刷版 CMYK 且四边出血 3 mm（PASS）。

## 目录跳转验证

```
$ python src/verify_links.py
目录页内链数量: 10
  第01章 品牌个性与语气光谱 -> 物理页 5  PASS
  ...
目录内链校验: 10/10
书签条目: 38
  L1 第01章　品牌个性与语气光谱  页 5  PASS
```

## 品牌名统一替换

品牌名只挂在字符样式 `品牌名` 上（封面、出版信息表格、页眉、页脚、速查卡页眉共 5 处 run）。替换一步完成：

```bash
python src/set_brand.py --name "新品牌名"
```

脚本先更新 `config/brand.json`，再遍历正文、表格、页眉页脚中所有套用该样式的 run 改写文本，最后重建四份 PDF。
`python src/verify_brand_replace.py` 对副本执行替换并生成前后对照图 `evidence/qa/brand-replace-before-after.png`
（实测替换 5 处，页眉与封面同步变化）。

## 文档样式

| 样式 | 用途 |
| --- | --- |
| `Heading 1` / `Heading 2` / `Heading 3` | 章、节、小节标题，带大纲级别，可生成目录 |
| `正文 中文` | 正文段落，10.5 pt、行距 1.75、首行缩进两字 |
| `导语` | 章首导语与前言开场 |
| `清单项` | 要点、清单与步骤 |
| `引文` | 章节一句话与强调句 |
| `说明` | 注释、括注与表下说明 |
| `表格文字` | 表格单元格 |
| `品牌名`（字符样式） | 品牌名的统一入口 |

明细见 `doc/样式清单.md`。全部文字保持可编辑文本，没有转曲或转图；目录是 Word 的 TOC 域，
打开后按 F9 更新页码。

## 取证

`evidence/` 内图片均由产物直接渲染，未做修饰：

- `preflight.png` / `preflight.txt`：印前检查原始输出
- `qa/contact-sheet.png`：32 页联系表
- `qa/page-01.png` … `qa/page-32.png`：封面、出版信息、目录、章首页、正文页、对照页、清单页、附录、封底
- `qa/card-01.png`、`qa/card-02.png`：速查卡正反面
- `qa/print-page-05.png`、`qa/print-page-32.png`：印刷版出血与裁切标记
- `qa/print-card-01.png`、`qa/print-card-02.png`：速查卡印刷版
- `qa/docx-page-01.png`、`qa/docx-page-04.png` 等：DOCX 经 LibreOffice 转 PDF 后的版面
- `qa/brand-replace-before-after.png`：品牌名替换前后对照

## 已知限制

- 正文为示例文案，用于验证版式与样式；定稿文字到位后按段落样式替换即可，版式、页码与书签无需改动。
- 手册正文页与对照页保留部分空白，为定稿文字留出版面余量。
- DOCX 的目录域需在 Word 中按 F9 更新；LibreOffice 打开时可选择更新索引。
- 深色出血块上的裁切标记带 1.6 pt 浅色衬底，属于可读性处理，不影响裁切位置。

## 字体许可

Noto Sans SC 以 SIL Open Font License 1.1 授权，声明与链接见 `assets/fonts/LICENSE-FONTS.md`。
