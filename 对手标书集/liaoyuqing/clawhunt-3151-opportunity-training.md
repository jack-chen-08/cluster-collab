# 商机经理培训课件（S4-TRAIN-015）

面向「会员空间平台」商机经理的 100 分钟分岗培训课件，产出 PPTX + PDF，共 32 页，每页带讲师备注。
内容覆盖 8 个章节与 7 种商机状态的完成标准，并用一条虚构商机 `OP-2026-0187` 串完需求、匹配、引荐、洽谈、结案 5 个环节。

公司、人员、编号、金额、界面全部为虚构示例，界面为线框示意图，不对应任何真实客户系统。

## 交付物

| 路径 | 说明 |
| --- | --- |
| `deck/opportunity-manager-training.pptx` | 课件源文件，32 页，每页讲师备注已写入 notes |
| `deck/opportunity-manager-training.pdf` | 同版 PDF，32 页，16:9（959.95 × 540 pt） |
| `wireframes/opportunity-pool.svg` | 商机池列表页线框源文件（1200 × 750） |
| `wireframes/opportunity-detail.svg` | 商机详情页「匹配候选」页签线框源文件（1200 × 750） |
| `deck/assets/*.png` | 由 SVG 渲染、嵌入 PPT 的两张线框图 |
| `build/` | 生成与校验脚本（可复跑） |
| `docs/evidence/` | 页数统计、每页备注摘要、PDF 页数、校验脚本真实输出 |

## 页面结构（32 页）

| 页 | 内容 | 页 | 内容 |
| --- | --- | --- | --- |
| 1 | 封面 | 17 | 第 4 章扉页：引荐简报与双方确认 |
| 2 | 课程目标与 100 分钟时间表 | 18 | 简报五段结构与写作纪律 |
| 3 | 目录（8 章 + 页码） | 19 | 双方确认与留痕五要素 |
| 4 | 第 1 章扉页：商机来源 | 20 | 第 5 章扉页：仅员工撮合流程 |
| 5 | 四类来源与合格信号 | 21 | 敏感需求判定四条 + 隔离五步 |
| 6 | 需求卡 8 字段 + 3 条录入纪律 | 22 | 第 6 章扉页：洽谈室安排与陪谈 |
| 7 | 线框①商机池列表页（7 列） | 23 | 排期清单 + 陪谈五动作 + 会后 24 小时 |
| 8 | 第 2 章扉页：状态流转与完成标准 | 24 | 第 7 章扉页：结案与撮合证明 |
| 9 | 7 状态总表 + 流转路径 + 跳步禁令 | 25 | 结案六件套 + 撮合证明字段与边界 |
| 10 | 完成标准清单 A（待分配 / 跟进中） | 26 | 第 8 章扉页：商机运营与匹配 Agent |
| 11 | 完成标准清单 B（匹配中 / 待引荐） | 27 | 两个 Agent 的输入输出 + 三条红线 |
| 12 | 完成标准清单 C（洽谈中 / 已成交 / 已关闭） | 28 | 案例 1/5 需求：一条需求怎么进池 |
| 13 | 第 3 章扉页：匹配候选复核 | 29 | 案例 2/5 匹配：三个候选，两个能谈 |
| 14 | 三看复核法（理由 / 能力卡 / 冲突） | 30 | 案例 3/5 引荐：简报 v1.1 与两份确认 |
| 15 | 线框②详情页「匹配候选」页签 | 31 | 案例 4/5 洽谈：三次会谈 |
| 16 | 利益冲突四类情形与处置动作 | 32 | 案例 5/5 结案：签约、撮合证明与复盘 |

7 个状态各有独立完成标准：第 9 页总表逐行给出「完成标准（一句话）」，第 10–12 页按状态逐项列出 5 条核对项 + 出口 + 常见卡点。

## 依赖

- Python 3.10+（本机实测 3.11.9）
- `python-pptx`（实测 1.0.2）— 生成 PPTX、写入讲师备注
- `pypdf`（实测 7.2.0）— 读取 PDF 页数
- `Pillow` — 线框图渲染兜底
- `PyMuPDF` — 可选，SVG→PNG 的兜底渲染器
- 线框图栅格化：Microsoft Edge（headless），或 PyMuPDF 兜底
- 导出 PDF：LibreOffice（`soffice`），或 Microsoft Office / WPS 的 PowerPoint COM

安装：

```powershell
python -m pip install python-pptx pypdf pillow pymupdf
```

## 重新生成

一条命令跑完整链路（线框图 → PNG → PPTX → PDF → 校验）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File build/build_all.ps1
```

只重建 PPTX（无需 Office / LibreOffice）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File build/build_all.ps1 -SkipPdf
```

分步：

```powershell
python build/render_wireframes.py   # 生成 wireframes/*.svg
python build/render_png.py          # SVG -> deck/assets/*.png
python build/build_deck.py          # 生成 deck/*.pptx（含每页 notes）
powershell -File build/export_pdf.ps1   # PPTX -> PDF
python build/verify_deck.py         # 校验页数、备注、章节、状态、案例、PDF
```

实测输出（全部 EXIT 0）：

```
== 3/5 build PPTX (python-pptx, notes on every slide)
slides: 32
saved: deck\opportunity-manager-training.pptx
bytes: 694299
== 4/5 export PDF
pdf pages: 32
page size pt: RectangleObject([0, 0, 959.95, 540])
```

## 校验

```powershell
python build/verify_deck.py
```

脚本逐项断言（任一失败即退出码 1）：

- 页数在 28–32；
- 每一页 `slide.notes_slide.notes_text_frame.text` 非空且 ≥ 60 字符；
- 7 个状态全部出现，且每个状态有 ≥ 5 条带 `✓` 的完成标准清单；
- 案例 5 个环节各有一页（第 28–32 页）；
- 8 章均有页面，扉页为第 4/8/13/17/20/22/24/26 页，且目录页页码与之逐一对齐；
- PDF 存在且页数与 PPT 页数一致；
- 文本中无平台 key、无完整 commit sha、无本机地址、无模板残留标记。

实测结果（见 `docs/evidence/verify-output.txt`）：

```
PASS  AC1 slide count in 28-32  |  slides=32
PASS  AC1 every slide has a non-empty instructor note  |  empty=none
PASS  AC1 notes are substantive (>=60 chars each)  |  short=none
INFO  notes chars: min=119  max=292  avg=223.2  total=7141
RESULT: PASS (0 checks failed)
```

## 证据

| 文件 | 内容 |
| --- | --- |
| `docs/evidence/deck-stats.json` | 页数、PDF 页数、备注字符统计、章节扉页页码、状态分布、文件字节数 |
| `docs/evidence/notes-digest.txt` | 32 页逐页：标题 + 备注字符数 + 备注首行 |
| `docs/evidence/verify-output.txt` | `verify_deck.py` 的完整真实输出 |
| `docs/evidence/pdf-pages.txt` | `pypdf` 读出的 PDF 页数与页面尺寸 |
| `docs/evidence/build-log.txt` | `build_all.ps1` 一次完整运行的真实日志 |
| `docs/evidence/slide-07-pool.png` | 第 7 页渲染图（商机池列表线框图页） |
| `docs/evidence/slide-15-detail.png` | 第 15 页渲染图（详情页匹配候选线框图页） |
| `docs/AC-mapping.md` | 验收条目 × 产物 × 证据对照表 |

## 设计说明

- 版式：13.333 × 7.5 in（16:9），中文微软雅黑，主色深海军蓝 + 铜色强调。
- 每页固定结构：页眉（章节 / 标题 / 导语）+ 正文区 + 页脚（页码）；讲师备注按「讲解分钟数 + 编号要点 + 提问与答案」写，可直接照着讲。
- 线框图先写 SVG（可编辑、可 diff），再由 `render_png.py` 用 Edge headless 以 2 倍缩放截图成 PNG 嵌入；SVG 是唯一事实源。
- 案例数据全部虚构，金额单位与真实系统一致（分），但数值为示例。

## 已知边界

- 线框图为示意版式，非真实系统截图；字段与交互按需求描述简化。
- PDF 由本机 PowerPoint 兼容组件导出，字体替换环境下个别行宽可能与 PPTX 略有差异。
- 备注中的时间分配按 100 分钟课时设计，实际授课可按学员基础压缩第 1 章。
