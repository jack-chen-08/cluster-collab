# 会员空间平台 · 空间导视系统（24+ 图标 / 4 类指示牌）源文件交付

本仓库是**设计源文件 + 可复跑的度量校验**交付物：27 个 24 栅格导视图标、22 个指示牌实例（4 类 × 4 种安装基准）、
尺寸标注图、字高对照表、材质与安装建议，以及把每一项 AC 都变成可数值判定断言的 `tools/check.py`。

全部图形由 `tools/spec.py` 的单一事实源生成，SVG / 印刷 PDF / A4 手册 / DOCX / CSV 同源同尺寸，不存在"图上一套、文件里另一套"。

## 交付内容

| 路径 | 内容 | 形态 |
| --- | --- | --- |
| `icons/*.svg` | 27 个导视图标，统一 24×24 栅格、线宽 2、单色描边 | SVG（矢量，可编辑） |
| `icons/icon-sheet.svg` | 图标总表（中英文名） | SVG |
| `signs/svg/*.svg` | 22 个指示牌实例，1:10 图框、真实 mm 坐标、文本为 `<text>` 可改 | SVG（可编辑组件） |
| `signs/annotated/*.svg` | 4 类各 1 张尺寸标注图（整体宽高 + 分区 + 字高 + 计算式） | SVG |
| `signs/instances.json` | 22 个实例的结构化规格（尺寸/字高/视距/行数/文案） | JSON |
| `print/plates/*.pdf` | 22 个 **1:1 实际尺寸** 印刷版，含 3 mm 出血、TrimBox/BleedBox | PDF |
| `print/plates-1to1.pdf` | 合订本（22 页，逐页实际尺寸） | PDF |
| `print/proofs/*.png` | 300 dpi 位图取证（像素数 = 出血版面 ÷ 25.4 × 300） | PNG |
| `specs/size-system.csv` | 尺寸体系：4 类 × 4 安装（挂墙 / 吊挂 / 立地 / 贴门） | CSV |
| `specs/char-height.csv` | 字高对照表：7 个观看距离 + 计算依据 | CSV |
| `specs/materials.csv` | 材质与安装建议：面板、厚度、表面、固定方式、固定件、间距 | CSV |
| `docs/manual-A4.pdf` | 设计手册（A4，7 页：原则/尺寸/字高/图标/四类牌/材质/复现） | PDF |
| `docs/delivery-notes.docx` | 交付说明（可二次编辑） | DOCX |
| `docs/checks/report.txt` | 最近一次校验的逐条实测报告 | TXT |

## 复现

```bash
python -m pip install pypdf pymupdf pillow python-docx reportlab
python tools/build.py     # 生成全部 SVG / CSV / 印刷 PDF / 300dpi PNG / 手册
python tools/check.py     # 逐条 AC 断言，打印 PASS 与实测数值，写 docs/checks/report.txt
```

环境：Windows / Python 3.11；`pypdf 6.x`、`PyMuPDF 1.26`、`Pillow 13`、`python-docx`、`reportlab 4.3`。
字体随仓库提供（`assets/fonts/`），不依赖网络与系统字体。

## 校验怎么读

`tools/check.py` 不 import 生成脚本里的布局函数，而是**重新读产物**再独立复算，例如：

- 图标：解析每个 SVG 的 `width/height/viewBox` 与 `stroke-width` 取值集合，并要求渲染后墨迹落在 1–23 mm 安全区内；
  - 无障碍图标：独立解析 `icons/restroom-accessible.svg` 的圆与折线路径，要求头部圆、带轮毂的大轮、前小轮，以及从髋部起笔的前倾躯干—水平大腿—竖直小腿—水平脚踏同时成立，且腿与大轮、脚踏与小轮之间留有净距；
  - 返修同步：要求 `icon-sheet.svg` 与 `icon-grid.svg` 内嵌的无障碍图形与单枚源文件的 `<g>` 图形逐字符一致（各 1 份），总表、栅格矩阵、牌面与标注 SVG 均无旧正面图元；实例登记表中没有牌面引用该图标（0 个），22 个牌面与 4 张标注图复检通过；
- 文本：用 PIL + 仓库内 TTF 实测每段文字的毫米宽度，与牌面宽度比较判断溢出（22 个牌面共 136 条文本）；
- 字高：按 `h = ceil(D·tan17′ / 5)·5` 独立复算 CSV，并逐牌断言 `h_char ≥ h_min(视距)`；
- 标注图：从 SVG 里取出标注线长度与标注文字数值，要求二者相差 ≤ 0.6 mm；
- 印刷件：用 `pypdf` 读 MediaBox / TrimBox / BleedBox 判断 3 mm 出血，用 PNG 像素数 ÷ 25.4 × 300 反算分辨率。

最近一次结果：**41 条断言全部 PASS**（含返修 1 新增的 AC1.8、AC1.9、AC2.11；见 `docs/checks/report.txt`）。

## 设计约定

- 色板：`#1F2A44` 深海军蓝（牌底/文字）、`#E8DCC8` 砂米（浅底/英文副行）、`#E4572E` 陶橙（箭头/强调），白色仅用于深底文字；
- 字体：Noto Sans SC（SIL OFL 1.1，随仓库提供），中文加粗、英文常规，字号比 1 : 0.6；
- 图标：24 栅格、线宽 2（= 1/12 em）、round 端点与转角，牌面放大时按 `size/24` 等比换算线宽；
 - 无障碍洗手间：按通用无障碍设施符号（ISO 7001 / GB/T 10001.9）的惯例，画成面朝右的侧视轮椅使用者——头部圆、自髋部前倾向上的躯干、大腿—小腿—脚踏，以及带轮毂的大轮（后）与前小轮（前）；仍为 24 栅格、线宽 2 的纯描边图形。返修 1 仅重画此图标并重导出内含它的总表、栅格矩阵、手册与说明文档，其余图标与牌面未动；
- 方向指引牌高度：`H = 2 × 留白 + 行数 × 行距`，行距 = 1.75 × 中文字高；
- 会议室门牌：右侧 90 × 50 mm 虚线状态卡位，可插卡切换"使用中/空闲"而无需换牌。

## 目录

```
tools/      spec.py（单一事实源）layout.py render_svg.py render_pdf.py make_docs.py build.py check.py
icons/      27 个图标 SVG + 总表 + 栅格矩阵
signs/      svg/（22 实例）annotated/（4 张标注图）instances.json
print/      plates/ proofs/ plates-1to1.pdf
specs/      size-system.csv char-height.csv materials.csv
docs/       manual-A4.pdf delivery-notes.docx checks/
assets/fonts/ NotoSansSC-Regular.ttf / -Bold.ttf + 许可说明
```

## 许可与素材

图形与文档为本次交付原创；字体为 Noto Sans SC（SIL OFL 1.1，允许随源文件再分发，见 `assets/fonts/LICENSE-FONTS.md`）。
文案中的区域/房间编号（如 `F2-B-07`）与容纳人数均为虚构测试数据，不含真实客户、品牌或联系方式。
