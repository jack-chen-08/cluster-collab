# 品牌文档模板套装：报告 / 会议纪要 / 方案

面向同一套品牌规范的三类 Word 模板（.dotx），共用一份样式集与多级编号，另附 pandoc 用 reference.docx、样例 Markdown 与转换结果。三套模板只引用共享样式，不各自复制格式；改一处样式，三类文档同时生效。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `templates/report.dotx` | 报告模板：封面、自动目录、正文（1-4 级标题）、附录 |
| `templates/minutes.dotx` | 会议纪要模板：封面、自动目录、会议信息表、议题、讨论要点、决议、待办事项表 |
| `templates/proposal.dotx` | 方案模板：封面、修订记录表、自动目录、正文 |
| `templates/reference.docx` | pandoc 参考文档，样式集与三套模板完全一致 |
| `samples/sample.md` | 虚构样例，含 1-4 级标题、列表、引用、表格、代码块、图片 |
| `samples/figure.png` | 样例插图（虚构数据的柱状图） |
| `demo/*.docx` | 由模板实例化并填充演示内容的成品，用于截图与页码核对 |
| `docs/style-list.md` / `.csv` | 样式清单：样式名、字体、字号、段前段后、行距、编号绑定 |
| `docs/pandoc-map.md` | Markdown 元素与模板样式的对应关系 |
| `docs/images/` | 各页渲染截图（13 张） |
| `docs/pdf/` | 演示文档与 pandoc 结果的 PDF 渲染 |
| `docs/test-styles.txt` / `test-pages.txt` / `test-pandoc.txt` / `test-summary.txt` | 自检输出与汇总 |

## 快速使用

1. 在 Word 中双击任一 `.dotx`，即按模板新建文档；也可「新建 → 个人/自定义」选用。
2. 封面填标题、副标题、文档编号、部门、版本、日期；密级为下拉内容控件，可选 公开 / 内部 / 保密。
3. 正文用「标题 1 / 2 / 3 / 4」样式写作，编号（1、1.1、1.1.1、1.1.1.1）自动生成，增删标题后自动重排。
4. 目录页的目录域：`Ctrl+A` 后按 `F9`，或右键目录 → 更新域 → 更新整个目录。
5. 页脚为「第 X 页 / 共 Y 页」，用 PAGE 与 NUMPAGES 域；封面使用首页独立页眉页脚：页眉留空、页脚同样显示页码，因此封面显示「第 1 页 / 共 N 页」，其余页依次连续编号。
6. 图表题注使用「图注 / 表注」样式，插入题注时选「图」或「表格」，编号形如 图 3-1、表 2-1（章号取自标题 1 的编号，序号用 SEQ 域）。

## 目录结构

```
templates/   三套 .dotx 与 reference.docx
samples/     sample.md 与插图
demo/        演示文档与 pandoc 转换结果（.docx）
scripts/     生成、渲染与自检脚本
docs/        样式清单、pandoc 对照、截图、PDF、自检输出
```

## 样式与编号

- 共用样式集共 35 个样式，其中自定义 26 个、沿用 Word 内置 9 个；完整清单见 `docs/style-list.md`。
- 多级编号定义在 numbering.xml 的 numId 90：`%1` / `%1.%2` / `%1.%2.%3` / `%1.%2.%3.%4`，标题 1-4 分别绑定 ilvl 0-3，并设置大纲级别 0-3（自动目录据此收集 4 级）。
- 列表：项目符号用 numId 91，编号列表用 numId 92。
- 正文中文宋体、西文 Times New Roman、10.5 pt、1.5 倍行距；标题黑体，一级 16 pt、二级 14 pt、三级 12 pt、四级 10.5 pt。
- 表格样式 `品牌表格`：表头 1F4E79 底、白色加粗字，数据行斑马纹（F2F6FA），单元格左右内边距 0.19 cm，表格整体不跨页拆分。
- 代码块 `代码块` 样式：Consolas 9 pt、浅底纹 F2F4F7、灰色细边框、左对齐。
- 页眉：左侧为「标志」示意位（可直接替换为公司标志图片或文字），右侧为文档标题域（TITLE）。

## 用 pandoc 转换

```bash
python scripts/convert_md.py --input samples/sample.md --output demo/pandoc-sample.docx
```

等价的原生命令（在 Markdown 所在目录执行，图片用相对路径）：

```bash
pandoc sample.md --reference-doc=../templates/reference.docx --from=markdown --to=docx -o ../demo/pandoc-sample.docx
```

转换结果保留模板的 styles.xml 与 numbering.xml，标题仍绑定多级编号，表格套用 `品牌表格`，代码块套用 `代码块`。元素与样式的对应见 `docs/pandoc-map.md`。

## 自检

```bash
python scripts/verify.py
```

脚本依次生成模板与演示文档、样式清单、pandoc 结果，再跑三项检查，输出写入 `docs/`：

- `check_styles.py`：211 项，覆盖样式存在性、标题编号与大纲级别、表格样式与内边距、页眉页脚域、密级内容控件、三套模板样式一致性；
- `check_pages.py`：58 项，基于渲染出的 PDF，核对页数、页码、目录层级与题注；
- `check_pandoc.py`：19 项，核对转换结果的样式与编号保留情况。

渲染步骤需要本机安装 LibreOffice（脚本自动探测，缺失时跳过 PDF 与截图两步），其余检查只依赖 python-docx 与 lxml。

## 截图索引

| 截图 | 内容 |
| --- | --- |
| `docs/images/report-01-cover.png` | 报告封面（密级下拉、页脚第 1 页 / 共 4 页、首页页眉留空） |
| `docs/images/report-02-toc.png` | 报告自动目录，含 1-4 级条目与页码 |
| `docs/images/report-03-body.png` | 报告正文与页脚「第 X 页 / 共 Y 页」 |
| `docs/images/report-04-four-levels.png` | 四级标题 3.1.1.1 与图注、附录术语表 |
| `docs/images/minutes-01-cover.png` | 会议纪要封面（页脚第 1 页 / 共 4 页） |
| `docs/images/minutes-03-info-table.png` | 会议信息表（时间/地点/主持人/参会人/记录人填写位） |
| `docs/images/minutes-04-action-table.png` | 待办事项表（事项/负责人/截止日期/状态） |
| `docs/images/proposal-01-cover.png` | 方案封面（页脚第 1 页 / 共 5 页） |
| `docs/images/proposal-02-revision.png` | 方案修订记录表 |
| `docs/images/proposal-03-toc.png` | 方案自动目录 |
| `docs/images/proposal-05-appendix.png` | 方案附录与多级编号 |
| `docs/images/pandoc-01-headings.png` | pandoc 转换结果的 1-4 级标题与表格 |
| `docs/images/pandoc-02-code-image.png` | pandoc 转换结果的代码块与图注 |

## 环境与依赖

- 生成脚本：Python 3.9+，`python-docx`、`lxml`；渲染与页数核对另需 `PyMuPDF`。
- 转换：pandoc 3.x（脚本按 `PANDOC` 环境变量、PATH、pypandoc 内置副本的顺序查找）。
- 渲染：LibreOffice 7.x 及以上（Windows 默认安装路径会被自动探测，也可用 `LIBREOFFICE_HOME` 指定）。

## 已知限制

- 本机没有 Microsoft Word，全部截图与页数核对基于 LibreOffice 渲染；模板本身是标准 OOXML，Word 打开后的编号、目录、域行为以 Word 为准。
- LibreOffice 忽略 SEQ 域的 `\s 1` 重启开关，因此同一章内第二张表的题注在 LibreOffice 渲染下会连续编号（如 表 5-2），Word 中为 表 5-1。
- 页眉标题使用 TITLE 域而不是标题 1 的交叉引用，这样前置页（修订记录、目录）不会出现引用错误；若要求页眉显示当前章节名，需要为正文单独分节并改用 STYLEREF 域。
- 目录、页码与题注都是域，首次打开请按 `Ctrl+A`、`F9` 更新一次。
