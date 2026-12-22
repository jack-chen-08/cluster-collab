# 管理层访谈提纲与模块优先级排序卡

面向商务会员空间管理层的半结构化访谈工具包：8 个部分、30 道题的管理层访谈提纲（Markdown + Word），
8 个模块的优先级排序卡（A4 单页 PDF + Markdown），30 行题目与蓝图议题映射表（CSV + Markdown），
以及三个可复跑、可自证的校验脚本。

所有示例、企业名与人物均为虚构；不包含任何真实个人信息或企业信息，也不包含客户名称。

## 一、交付物

| 文件 | 说明 | 关键判据 |
| --- | --- | --- |
| `outline.md` | 访谈提纲 Markdown 版，8 部分 30 题 | questions 30、parts 8 |
| `outline.docx` | 访谈提纲 Word 版，与 Markdown 同源生成 | docx_md_identical 1 |
| `card.md` | 排序卡 Markdown 版（可编辑） | card_rows 8、card_cols 3 |
| `card.pdf` | 排序卡 A4 单页打印版 | card_pages 1、margin_mm 15.0 |
| `mapping.csv` | 题目与蓝图议题映射表（30 行六列） | mapping_rows 30、mapping_cols 6 |
| `mapping.md` | 映射表 Markdown 版 | md_csv_consistent 1 |
| `data/questions.json` | 单一数据源：30 题、8 部分、议题名称 | 所有产物都由它生成 |
| `scripts/verify_outline.py` | 提纲校验（含 Word 与 Markdown 逐字比对） | 见第四节 |
| `scripts/verify_card.py` | 排序卡校验（页数、版式、字号、灰度） | 见第四节 |
| `scripts/verify_topics.py` | 映射表校验（议题体系与逐字一致） | 见第四节 |
| `reports/*.txt` | 各脚本真实输出日志 | 与命令一一对应 |
| `evidence/card-preview.png` | 排序卡 PDF 第 1 页的打印预览渲染图 | 与 `card.pdf` 同源 |
| `evidence/docx-preview.png` | Word 版第 1 页的预览渲染图 | 仅作预览，不参与校验 |

## 二、目录结构与依赖

```
.
├── data/questions.json      # 30 题数据（题干、目的、议题、是否举例）
├── scripts/                   # 4 个生成脚本 + 3 个校验脚本 + 反向对照 + 一键脚本
├── reports/                 # 校验日志（真实命令输出）
├── evidence/                # 排序卡打印预览图
├── outline.md / outline.docx
├── card.md / card.pdf
└── mapping.csv / mapping.md
```

运行环境：Python 3.11 及以上（实测 3.11.9）。依赖只有三个纯 Python 库：

- `python-docx`（生成 Word 版）
- `reportlab`（生成排序卡 PDF）
- `PyMuPDF`（打开 PDF 做页数与版式断言，并渲染打印预览图）

不连接数据库、不连接缓存、不调用任何外部服务，安装后即可离线跑完。

### 安装

```
python -m pip install -r requirements.txt
```

预期输出：`Successfully installed python-docx-... reportlab-... PyMuPDF-...`；
若环境中已有这些依赖，则会打印 `Requirement already satisfied: ...` 若干行，两条都算成功。

## 三、运行命令与预期输出

### 一键重建并自检

```
python scripts/run_all.py
```

依次执行 4 个生成脚本、3 个校验脚本和 1 个反向对照，全部写入 `reports/test-log.txt`。
预期结尾恰好是这一行：

```
汇总：8/8 步 EXIT=0
```

### 分步命令

```
python scripts/build_outline.py --out outline.md
python scripts/build_mapping.py --csv mapping.csv --md mapping.md
python scripts/build_card.py --md card.md --pdf card.pdf
python scripts/build_docx.py --out outline.docx

python scripts/verify_outline.py --src outline.md --docx outline.docx --map mapping.csv
python scripts/verify_card.py    --card card.md --pdf card.pdf --pages 1
python scripts/verify_topics.py  --map mapping.csv --md mapping.md --src outline.md

python scripts/negative_control.py
```

每条校验命令成功时打印各自判据串并以 `RESULT: PASS` 收尾、退出码 0；不满足时打印 `RESULT: FAIL` 与具体问题、退出码 1。

## 四、校验方式（脚本实际检查什么）

`verify_outline.py` 解析 `outline.md` 与 `outline.docx`，再读 `mapping.csv`，检查：

- 题量落在 25–35，且部分数正好 8；每部分标题声明的题数与实际题数一致；
- 每题都非空题干、非空提问目的、符合 `B{部分}-{序号}` 格式的议题编号；
- 题号必须是 `Q01`–`Q30` 连续；
- 映射表行数与提纲题数一致、题号顺序一致；
- Word 与 Markdown 的题号、题干、提问目的、议题四个字段逐字相同（30 题 × 4 字段 = 120 次比对）；
- AI 部分按题干关键词识别可起草、禁止、对外复核、数据边界四类，各类至少 1 题；
- 题干含「请举一个具体例子」的题至少 3 道。

`verify_card.py` 读 `card.md` 与 `card.pdf`，检查：

- Markdown 表恰好 8 行 3 列，表头为模块 / 排序位 / 理由，八个模块名逐一命中；
- PDF 页数等于 `--pages` 指定的 1 页，页面尺寸为 A4（595×842 点，容差 1.2 点）；
- 从 PDF 内容流取全部文字与图形，实测最小字号不小于 9pt、最小页边距不小于 15mm；
- 所有文字颜色与描边填充都是灰度（黑白打印可辨）；
- 数出 8 个排序位空格与 8 个理由书写栏；用第 3 列的实测列宽换算出 9pt 两行能写多少字，要求不小于 40。

`verify_topics.py` 读 `mapping.csv`、`mapping.md` 与 `outline.md`，检查：

- 六列表头逐字匹配，30 行，每行都是 6 列；
- 议题编号 30 个互不重复、格式合法、B1–B8 全部覆盖且每个部分内序号连续；
- 「是否要求举例」只取「是/否」，取「是」的行数不少于 3 并打印题号；
- 每一行的议题编号与提问目的都与提纲逐字一致，Markdown 版与 CSV 内容完全一致。

`negative_control.py` 是反向对照：把提纲里一道题的提问目的删空、把排序卡 Markdown 删掉一行模块、
把映射表一个议题编号改成体系外编号，然后调用上面三个脚本，确认它们**会变红**（退出码非 0、判据串出现 29/30 之类）。
全绿加上反向对照，才能说明校验不是永远打印 PASS。

## 五、题号规则

- 题号 `Q01`–`Q30`，两位补零，按部分顺序从第一部分到最后一部分连续编排，不跳号、不重号。
- 题号是稳定标识：访谈记录、映射表、蓝图回收都按题号对齐；修订时只增不换，删除的题号留空不用。
- 每部分题量固定为 3、4、4、4、3、4、4、4，合计 30 题，与 60–90 分钟的访谈窗口匹配。

## 六、议题编号规则

- 格式 `B{部分序号}-{部分内序号}`，两位补零，例如 `B1-01` 表示第一部分第 1 个议题。
- 一道题对应且只对应一个议题，30 道题正好覆盖 30 个议题，因此 `B1-01` 到 `B8-04` 连续成体系、无空洞。
- 议题是蓝图阶段回收结论的最小单位：访谈结论按议题编号归档，蓝图按议题编号反向引用题目，
  同一议题在后续调研里继续加题时，沿用原编号并追加新的题号。

## 七、逐条验收对照

| 验收项 | 判据 | 实测值 | 证据 |
| --- | --- | --- | --- |
| 提纲 25–35 题、8 部分、每题有目的与议题 | questions、parts、purpose_filled、topic_mapped、mapping_rows | 30 题、8 部分、30/30、30/30、30 行 | `reports/outline-check.txt` |
| Word 与 Markdown 逐字一致 | docx_md_identical、compared_fields | 1、120 次比对 | `reports/docx-check.txt` |
| 8 模块排序题 + A4 一页排序卡 | card_pages、card_rows、card_cols、rank_boxes | 1、8、3、8 | `reports/card-check.txt` |
| 卡片版式：15mm 边距、≥9pt、黑白 | margin_mm、min_font_pt、gray_only | 15.0、9.0、1 | `reports/card-check.txt` |
| AI 部分至少 4 题、覆盖四类 | ai_questions 与四类计数 | 4 题，四类各 1 | `reports/ai-check.txt` |
| 至少 3 题要求举例 | example_questions、hits | 4 题：Q07/Q11/Q15/Q30 | `reports/example-check.txt` |
| 映射表 30 行六列且与提纲一致 | mapping_rows、mapping_cols、outline_topic_match | 30、6、30/30 | `reports/topics-check.txt` |
| 校验本身有效 | 反向对照三个场景 | 三次都变红，退出码 1 | `reports/negative-control.txt` |

## 八、打印说明

`card.pdf` 为 A4（210×297 毫米）单页，四边页边距 15 毫米，正文最小字号 9pt，全部为灰度线条与文字，
黑白激光打印即可辨认；排序位留空方格，理由栏留两行书写线。
`evidence/card-preview.png` 是 `card.pdf` 第 1 页按 150 dpi 渲染的打印预览图，与 PDF 同源，可直接对照。
`evidence/docx-preview.png` 是把 `outline.docx` 转成 PDF 后渲染的第 1 页，只用来快速核对 Word 版排版，
不属于构建产物，`run_all.py` 不生成它。

## 九、数据与保密

- 提纲与卡片中的所有示例情境、企业类型、岗位描述均为虚构，仅用于说明提问口径。
- 仓库不包含任何真实个人信息、企业名称、账号、密钥或本机地址。
- 访谈执行时只记录受访者公开表述与被访企业的授权信息，不落盘敏感数据。