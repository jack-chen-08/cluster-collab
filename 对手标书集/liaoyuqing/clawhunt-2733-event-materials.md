# 会员空间平台 · 2026 会员大会 现场物料

活动现场小物料全套源工程：席位卡、参会胸牌、议程单、16:9 演示模板、指引台卡。
所有 PDF / PPTX 都由本仓库中的 Python 脚本真实生成，仓库内文件即源文件，可直接改数据重跑。

配色（默认主题）：主色 `#1F2A44`、辅色 `#E8DCC8`、强调色 `#E4572E`。
排版字体为 **Noto Sans SC（思源黑体）2.004-H2 Regular(400) + Bold(700)**，许可证 **SIL Open Font License 1.1**；
两个官方静态 TrueType 字体随仓库放在 `fonts/`，构建时先校验 SHA-256 再由 reportlab 子集化嵌入每一个 PDF。
幻灯片 PDF 由 `scripts/deck_pdf.py` 用 reportlab 按与 PPTX 相同的版式坐标直接绘制，不调用 LibreOffice 或任何外部排版程序。

## 字体、版本与嵌入

| 项目 | 值 |
| --- | --- |
| 字族 | Noto Sans SC（思源黑体） |
| 版本 | 2.004-H2（OpenType 名 `NotoSansSC-Regular` / `NotoSansSC-Bold`，TrueType glyf） |
| 字重 | Regular 400（正文/姓名）、Bold 700（标题/强调） |
| 许可证 | SIL Open Font License 1.1，全文见 [`fonts/OFL.txt`](fonts/OFL.txt)；Copyright 2014-2021 Adobe，Reserved Font Name 'Source' |
| 来源 | Google Fonts 官方 `css2?family=Noto+Sans+SC:wght@400;700`（v41）静态 TTF，原样随仓库分发 |
| 校验清单 | [`fonts/SHA256SUMS`](fonts/SHA256SUMS)，说明见 [`fonts/README.md`](fonts/README.md) |
| PDF 嵌入方式 | reportlab `TTFont` 子集 TrueType，`/FontFile2` + `/ToUnicode`，每页可提取中文文本 |

| 文件 | 字重 | 字节数 | SHA-256 |
| --- | --- | --- | --- |
| `fonts/NotoSansSC-Regular.ttf` | 400 | 10,540,644 | `450625c8d46ab3df97b7904ded955ec2746d17ec76740cb1e91d1ba63a0f89af` |
| `fonts/NotoSansSC-Bold.ttf` | 700 | 10,530,408 | `0066a522a1ac007c1d72bc4fccb114f80ff7294641c78cead9715bd14d43b9ea` |

- `scripts/theme.py` 的 `register_fonts()` 先以 SHA-256 校验两个 TTF，再注册 `Noto Sans SC` 与 `Noto Sans SC Bold` 并调用 `registerFontFamily`；文件缺失或摘要不符直接报错。`font_file()` 返回仓库内已校验的字体路径。
- 每个 `Canvas` 都以 `initialFontName=family(False)` 创建，不再产生未使用的 Helvetica 字体资源；排版度量与绘制字形来自同一注册字体，换字体后 `fits=30` 的姓名适配断言重新实测通过。
- `cards/` 下 11 个印刷 PDF 与 `deck/` 下 2 个幻灯片 PDF（共 **13 个 PDF**，162 页）的字体清单只含 `NotoSansSC-Regular` / `NotoSansSC-Bold` 的 `ttf` 子集，全部已嵌入；不再出现 `STSong-Light`、`UniGB-UCS2-H`、`Helvetica` 或 `Type0` 字体。
- `deck/*.pptx` 的 `ppt/theme/theme1.xml` 中 `majorFont` 与 `minorFont` 的 `latin`、`ea`、`cs` 都为 `Noto Sans SC`；中文脚本映射 `Hans`（简中）与 `Hant`（繁中）也改为 `Noto Sans SC`，主题内不再残留 `宋体`/`新細明體` 缺省字体。每页每个非空文字 run 都以主题字体引用 `+mj-lt/+mj-ea/+mj-cs`（标题/大字号）或 `+mn-lt/+mn-ea/+mn-cs`（正文/标签），不写死字面字体，改主题字体时标题与正文一起跟随。
- `scripts/selfcontained.py` 的单文件生成器同样读取 `fonts/` 两个 TTF、写入主题 `fontScheme` 与 run 的主题字体引用，全部 PDF 均嵌入字体。

## 环境要求

```bash
python -m pip install -r requirements.txt
```

直接依赖只有 `python-pptx`、`reportlab`（`reportlab>=4.0,<6`；实测 Python 3.11.9、reportlab 4.3.0、PyMuPDF 1.26.5）。字体已随仓库提供，**不需要系统安装中文字体、LibreOffice 或网络**。`PyMuPDF` 是可选取证依赖，只被 `scripts/render.py` 与 `scripts/font_audit.py` 用来栅格化/检查刚生成的 PDF；`build_all.py --no-render` 或 `SKIP_RENDER=1` 跳过 PNG 渲染但 PDF / PPTX 照常产出。`selfcheck.py` 只把需要栅格化的封面像素比对记为 skip（无 PyMuPDF 时），其余断言照常执行。
虚拟环境可建在仓库内（`.venv`）：`selfcheck.py` 统计字体二进制时忽略 `.venv`、`site-packages`、`__pycache__` 等目录，不会把环境内字体算作仓库文件。

## 快速开始与复跑命令

```bash
sha256sum -c fonts/SHA256SUMS
python scripts/build_all.py --data data/attendees.csv --theme default
python scripts/font_audit.py --root . --log docs/checks/font-audit.log
python scripts/selfcheck.py
python scripts/metrics_proof.py
python scripts/crosscheck_deck.py
python scripts/selfcontained.py out
sha256sum -c docs/checks/SHA256SUMS
```

- `build_all.py` 重出全部 PDF、PPTX 与 `docs/evidence/` PNG 证据图，并写 `docs/checks/build.log`、`build.json`、`deck-sync.log` 与 `font-audit.log`；末行 `BUILD OK`。
- `font_audit.py` 用 PyMuPDF 逐个检查 `cards/` 与 `deck/` 的 13 个 PDF：只允许 `NotoSansSC-Regular/Bold` 的 `ttf` 嵌入字体、`/FontFile2` 存在、可提取中文字符；同时解析 2 个 PPTX 的主题 `majorFont/minorFont`（`latin/ea/cs` 与 `Hans/Hant`）与所有 slide XML 的 run 引用。末行 `FONT AUDIT OK (pdfs=13, pages=162, pdf_font_resources=28, faces=NotoSansSC Regular+Bold embedded ttf, pptx=2, theme latin+ea+cs+Hans/Hant=Noto Sans SC, theme_runs=228, literal_font_runs=0)`；逐 PDF 行见 `docs/checks/font-audit.log`。
- `selfcheck.py` 做尺寸、页数、版式、批量覆盖、换色、字体校验/嵌入日志与跨格式一致性断言，末行 `SELFCHECK OK (85 checks, skipped=0)`（无 PyMuPDF 时为 `skipped=1`）且退出码 0。它还会在临时目录完整重建全部产物并用绘图操作 tap 断言 30/30 姓名、胸牌四类标签与 64 个 PPTX 段落全部落到 PDF。
- `metrics_proof.py` 只依赖标准库 + reportlab + 仓库字体，两次独立测量输出同一 SHA-256，证明姓名适配与主题令牌可离线复现。
- 两种主题总是一起生成；`--theme` 决定哪版 PDF 作为工作稿。`deck/member-space-platform-default.pptx` 主色 `#1F2A44`，`deck/member-space-platform-alt.pptx` 主色 `#7A1F2B`。

## 零网络单文件复现

`scripts/selfcontained.py` 只用标准库 + reportlab 与仓库 `fonts/` 两个 TTF（不 import `python-pptx`、不联网、无外部程序）。它写出 `out/theme-default.xml` 与 `out/theme-alt.xml`（DrawingML `clrScheme`），从这两个文件读 `dk1/lt1/accent1` 生成 `out/default/` 与 `out/alt/`；再把 default 的 `accent1` 改为 `B23A1F` 生成 `out/retheme/`。每套含 10 个 PDF（席位卡 30 页、胸牌 30 页、议程 A5/长条各含 3 项与 10 项单页及 2 页合并版、9 页 16:9 幻灯片、4 页 A4 台卡，共 81 页）与 `deck-nine-layouts.pptx`（9 页、27 个 OOXML 部件、主题含 `fontScheme` 且 run 引用 `+mj-*`）。

```bash
python scripts/selfcontained.py out
# SELF-CONTAINED OK (themes=2 layouts=9 synced=9 seats=30 badges=30 agenda=6 deck=9 signage=4 fits=30 roles=9/13/6/2 retheme=9 pptx_ok=9 fonts=Noto Sans SC 2.004-H2 embedded)
```

该脚本强制要求 `fonts/` 两个已校验 TTF 存在，不再有 Helvetica/ASCII 降级路径。输出目录必须位于当前工作目录内，写入失败以 `[fail] write failed` 退出码 3 结束。日志见 `docs/checks/selfcontained.log`，对应封面证据由新字体重新渲染为 `docs/evidence/ac3-selfcontained-{default,alt,retheme}.png`。

## 仓库校验清单与日志

```bash
curl -L -o repo.tar.gz https://codeload.github.com/liaoyuqing/clawhunt-2733-event-materials/tar.gz/refs/heads/main
tar -xzf repo.tar.gz
sha256sum -c docs/checks/SHA256SUMS
```

- `docs/checks/SHA256SUMS` 是仓库文件的 SHA-256 清单（不含该清单自身与 `manifest.json`）；`docs/checks/manifest.json` 记录仓库、基线提交、文件数、各类页数与字体清单。
- 生成/自检日志：`docs/checks/build.log`、`build.json`、`deck-sync.log`、`font-audit.log`、`metrics-proof.log`、`selfcheck.log`、`selfcontained.log`。

## 交付物与 AC 证据

| 物料 | 产物 | 页数/规格 | 证据图（`docs/evidence/`，本轮换字体后由脚本重出） |
| --- | --- | --- | --- |
| AC1 胸牌 | `cards/badges/badges-30.pdf`、`badges-30-bleed.pdf` | 30 页，90×120 mm，出血 96×126 mm；四类色条+中英文标签 | `ac1-badge-four-roles.png`、`badge-{guest,member,staff,media}.png` |
| AC2 席位卡 | `cards/venue/seat-cards-30.pdf`、`seat-cards-30-bleed.pdf` | 30 页，三面 200×100 mm，展开 600×100 mm，出血 606×106 mm，折线 x=200/400 mm | `ac2-seat-name-fit.png`、`seat-2chars.png`、`seat-6chars.png`、`seat-6chars-dotted.png`、`seat-tent-imposition.png` |
| AC3 演示模板 | `deck/member-space-platform-{default,alt}.pptx` 与同名 PDF | 每套 9 页、16:9（13.333×7.5 in / 960×540 pt）、9 种版式、2 套主题换色 | `ac3-deck-nine-layouts-{default,alt}.png`、`ac3-deck-theme-comparison.png`、`deck-{default,alt}-01..09.png`、`ac3-selfcontained-{default,alt,retheme}.png` |
| AC4 议程单 | `cards/agenda/agenda-{a5,strip}-{3,10}-items.pdf`、`agenda-range-{a5,strip}.pdf` | A5 148×210 mm 与长条 100×210 mm；3 项、10 项各一份及 3..10 项全区间各 8 页 | `ac4-agenda-a5-3-and-10.png`、`ac4-agenda-strip-3-and-10.png`、`ac4-agenda-range-3-to-10.png`、逐页/逐档 PNG |
| 指引台卡 | `cards/signage/signage-a4.pdf` | 4 页 A4 210×297 mm | `signage-four-boards.png`、`signage-{0..3}.png` |
| 字体目检 | 议程 3 项页局部放大 | 黑体轮廓（非宋体衬线） | `font-check.png` |

议程字号按项数取整数磅值：A5 标题 22/20/18/17/16/15/14/14 pt，长条 20/18/17/16/15/14/14/14 pt；正文行（时间、议题、讲者）一律不低于 14 pt，10 项时压缩行距与内边距而不是缩字。

## 生成链与自检摘要

- `scripts/theme.py`：调色板、`visible_len`、姓名适配与字体注册；`FONT_NAME='Noto Sans SC'`、`FONT_VERSION='2.004-H2'`、`FONT_LICENSE='SIL OFL 1.1'`、`FONT_MODE='embedded'`、`FONT_FILES_SPEC`、`FONT_SHA256`。注册前校验 10,540,644 B 与 10,530,408 B 两个文件摘要，不匹配即报错。
- `scripts/batch.py`、`agenda.py`、`signage.py`、`deck_pdf.py`：所有 reportlab Canvas 传入 `initialFontName=family(False)`；姓名/标题/正文用同一注册黑体度量与绘制。
- `scripts/deck.py`：`apply_theme()` 写主题色并设置 `fontScheme` 的 `majorFont/minorFont` 的 `latin`、`ea`、`cs` 为 `Noto Sans SC`，并把 `Hans`/`Hant` 脚本字体条目同样设为 `Noto Sans SC`；`_theme_font()` 为每个 run 写 `a:latin/a:ea/a:cs` 的 `+mj-lt/+mj-ea/+mj-cs`（≥20 pt 标题/大字号）或 `+mn-lt/+mn-ea/+mn-cs`（正文/标签），不写 `run.font.name` 字面字体；颜色、版式、批量示例与议程单未改动。
- `scripts/font_audit.py`：PyMuPDF 检查 13 个 PDF 的字体清单、嵌入流与中文文本提取；zipfile + ElementTree 检查 2 个 PPTX 主题 `majorFont/minorFont` 的 `latin/ea/cs` 与 `Hans/Hant` 条目均为 `Noto Sans SC`，以及全部 slide run 的主题引用。
- `scripts/selfcheck.py`：85 项检查覆盖 CSV 30 行、姓名 2–6 可见字符、`visible_len` 7 例、30 张席位卡/胸牌、四类角色、议程 3..10 项逐档、14 pt 下限、A4 台卡、两版 9 版式、每版式三主题色、主题字体/嵌入日志、字体文件精确为两个官方 TTF 且摘要吻合、`.venv` 忽略、PPTX 段落与 PDF 文本一致、离线指标复现及 `--no-render` 路径。
- `scripts/metrics_proof.py`：仅标准库 + reportlab + `fonts/`，两次独立结果 sha256 相同，末行 `METRICS PROOF OK (names=30, fits=30, themes=2, sha256=...)`。

## 数据源与姓名口径

| 文件 | 内容 |
| --- | --- |
| `data/attendees.csv` | 30 位虚构参会者，列为 `attendee_id,name,company,role,title,table,seat,checkin_code`；`role` 取 `guest` / `member` / `staff` / `media` |
| `data/agenda.json` | 10 项议程（时间、标题、讲者），议程单按 `--items` 截取前 N 项 |
| `tests/test_text_width.py` | `visible_len` 的 7 个用例，pytest 兼容，也可直接 `python tests/test_text_width.py` |

姓名支持 2–6 字，**按用户可见字符计数**（`theme.visible_len`）：组合记号、零宽连接符/空格、VS15/VS16 不增加计数，间隔号算 1 个可见字符。席位卡姓名上限 172 mm、初始 104 pt，按 1 pt 步进自动降字号；胸牌上限 36 pt。换成 Noto Sans SC 后重新实测：30/30 个姓名全部落在 172 mm 内（81.0–104.0 pt；纯 6 汉字姓名 81.0 pt，宽 486.0 pt，上限 487.6 pt）。所有姓名、企业、席位、签到码均为虚构示例数据。

## 命令行

```bash
# 全部物料（两主题一起生成）
python scripts/build_all.py --data data/attendees.csv --theme default
python scripts/build_all.py --data data/attendees.csv --theme alt

# 单独重出一类物料
python scripts/batch.py --kind seat  --data data/attendees.csv --out cards/venue/seat-cards-30-bleed.pdf
python scripts/batch.py --kind badge --data data/attendees.csv --out cards/badges/badges-30-bleed.pdf
python scripts/agenda.py --items 3  --out cards/agenda/agenda-a5-3-items.pdf --layout a5
python scripts/agenda.py --items 10 --out cards/agenda/agenda-strip-10-items.pdf --layout strip
python scripts/signage.py --out cards/signage/signage-a4.pdf
python scripts/deck.py --theme alt --out deck
```

## 目录

```
fonts/         Noto Sans SC 2.004-H2 Regular+Bold 官方 TTF、OFL.txt、SHA256SUMS、README.md
deck/          16:9 演示模板 .pptx（python-pptx）+ 同名 PDF（reportlab 按同一组坐标绘制）
cards/venue/   席位卡：三面各 200 x 100 mm，展开 600 x 100 mm，折线 x=200/400（四边 3 mm 出血 606 x 106 mm）
cards/badges/  胸牌：90 x 120 mm，含 3 mm 出血版
cards/agenda/  议程单：A5 148 x 210 mm 与长条 100 x 210 mm，3 项 / 10 项各一份 + 3..10 全区间各一份
cards/signage/ 指引台卡：A4 四款
scripts/       生成/自检脚本（theme / pdfkit / batch / agenda / signage / deck / deck_pdf / crosscheck_deck / build_all / font_audit / selfcheck / metrics_proof / render / selfcontained）
data/          参会者 CSV 与议程 JSON
tests/         visible_len 的可执行用例（pytest 兼容）
docs/evidence/ AC1–AC4 逐条证据图（PNG，本轮换字体后重出）
docs/checks/   生成日志、自检日志、字体核对日志、跨格式颜色校验、SHA-256 清单与 manifest
```

## 印刷说明

- 席位卡：展开 600 x 100 mm，即三块 200 x 100 mm 面板，沿 x=200 mm 与 x=400 mm 两条虚线折成三角立式；三块面板依次放姓名+企业、品牌标语、纯主色。四边各 3 mm 出血后印刷页 606 x 106 mm（MediaBox 1,717.80 x 300.47 pt）。带裁切线的版本文件名后缀 `-bleed`。
- 胸牌：90 x 120 mm，顶部 14 mm 角色色带，另配 `-bleed` 版（96 x 126 mm）。
- 色彩：全套装帧为 CMYK 友好色，正式付印前请按纸样微调；橙色 `#E4572E` 建议以 Pantone 165 C 近似。

## 许可

- 字体：**Noto Sans SC 2.004-H2** 以 **SIL Open Font License 1.1** 发布（全文 `fonts/OFL.txt`；Copyright 2014-2021 Adobe，Reserved Font Name 'Source'）。两个官方静态 TTF 未修改随仓库分发，PDF 内嵌其子集。
- 仓库内代码与版式可随交付物一并使用。
