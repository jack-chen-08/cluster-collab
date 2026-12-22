# 在用系统与工具清单盘点表 · 模板（S1-INT-009）

给商务会员空间做数据分散度摸底用的 Excel 模板，配套取值字典、填写说明与一张系统间数据流向图模板（draw.io）。盘点对象是 SaaS、本地软件、共享表格、微信群、纸质台账五类在用系统与工具。

全部内容为虚构示例，不含任何真实企业名、人名或客户名称。表内不设金额类字段：续费周期只记周期本身。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `deliverables/it-inventory-template.xlsx` | 系统盘点表模板：19 个字段、12 个下拉列、5 条条件格式规则（3 条风险规则 + 2 条整行提示） |
| `deliverables/it-inventory-demo-filled.xlsx` | 在模板副本上再填 3 行不同风险组合的数据，用来证明标色由条件格式自动套用 |
| `deliverables/data-flow-template.drawio` | 系统间数据流向图模板，draw.io 可直接打开 |
| `docs/screenshots/` | 条件格式效果截图与流向图预览 |
| `docs/checks/` | 读回工作簿得到的结构化校验日志、AC 状态日志 |
| `docs/filling-guide.md` | 填写说明的 Markdown 版本，便于直接分发或贴进访谈纪要 |

## 模板结构

工作簿三个页签：

- **盘点表**：第 1 行标题，第 2 行标色图例，第 3 行字段表头（已冻结），第 4-6 行是 3 行虚构示例，第 7 行起为空白填写区，预置到第 204 行。已开启自动筛选，A3:S204 为筛选与条件格式范围。
- **取值字典**：每个下拉字段一列，共 12 列 66 个取值；下半部分是 3 条条件格式规则的触发条件与设置依据。
- **填写说明**：19 个字段逐行写明填写岗位、填写口径、取值来源、常见错填、是否必填。

### 字段（19 个）

| # | 字段 | 下拉 | # | 字段 | 下拉 |
| --- | --- | --- | --- | --- | --- |
| 1 | 系统编号 | | 11 | 可否导出及格式 | 是 |
| 2 | 系统名称 | | 12 | 续费周期（不记金额） | 是 |
| 3 | 类型 | 是 | 13 | 上下游数据流向 | |
| 4 | 用途 | | 14 | 已知问题 | |
| 5 | 使用岗位 | 是 | 15 | 迁移优先级 | 是 |
| 6 | 使用人数区间 | 是 | 16 | 承接建议 | 是 |
| 7 | 管理员岗位 | 是 | 17 | 盘点人岗位 | 是 |
| 8 | 账号归属 | 是 | 18 | 盘点日期 | |
| 9 | 数据量级区间 | 是 | 19 | 复核状态 | 是 |
| 10 | 数据存放位置 | 是 | | | |

需求原文列出的 16 个字段全部在内；另加 3 个过程字段（盘点人岗位、盘点日期、复核状态），用来回溯谁在什么时候填的、有没有复核。

### 条件格式

| 规则 | 触发 | 效果 |
| --- | --- | --- |
| CF-01 | 账号归属 = 个人账号 | 该格红底白字加粗，整行淡红底 |
| CF-02 | 数据存放位置 = 境外 | 该格红底白字加粗，整行淡红底 |
| CF-03 | 可否导出及格式 = 无法导出 | 该格橙底黑字加粗，整行淡橙底 |

单元格规则优先级高于整行提示规则，所以同一行既有风险字段又无法导出时，风险格保持红底、导出格保持橙底，行底取先命中的那条。全部靠条件格式自动判断，**不需要手工填色**，新增行复制格式即生效。

## 怎么用

1. 打开 `deliverables/it-inventory-template.xlsx`，另存为本次盘点的正式文件（例如按批次命名）。
2. 先把第 4-6 行示例整行删掉或改成本单位第一条真实记录（示例仅用于说明口径）。
3. 按岗位分工填写：业务字段由盘点人（各岗位本人）填，账号归属 / 数据存放位置 / 可否导出由 IT 或系统管理员判定，续费周期由行政填，迁移优先级与承接建议由盘点负责人评定。逐行依据见「填写说明」页签。
4. 系统编号按 `SYS-` 加三位序号发放，全表唯一；「上下游数据流向」里只引用编号，不写系统名称，避免改名后引用失效。
5. 填完把 `deliverables/data-flow-template.drawio` 用 draw.io 打开，按盘点表里出现的系统重画节点，节点底色照搬盘点表的标色，导出 PNG 随表归档。

## 数据流向图模板怎么导入

三种方式任选：

1. **桌面版**：draw.io / diagrams.net 客户端 → 菜单 `File` → `Open From` → `Device`，选择 `deliverables/data-flow-template.drawio`。
2. **网页版**：打开 diagrams.net → `File` → `Open From` → `Device`，选同一个文件；或把文件拖进画布。
3. **VS Code**：装 Draw.io Integration 扩展后直接双击 `.drawio` 文件。

文件是标准 `mxfile` / `mxGraphModel` 结构，节点带泳道（招商 / 会员服务与运营 / 行政与归档），连线区分实线（系统自动或半自动流转）与虚线（人工誊抄、人工回填），右下角是画法说明。模板里画的是 6 个系统 7 条流向，替换成实际系统即可。

## 本地复现

需要 Python 3.11+、openpyxl、Pillow、PyMuPDF；截图另需 LibreOffice（转 PDF）与中文字体（微软雅黑）。

```
pip install openpyxl pillow pymupdf
python scripts/build_template.py      # 生成模板工作簿
python scripts/build_demo.py          # 生成 demo 工作簿（多填 3 行）
python scripts/verify_workbook.py     # 读回校验：字段数、数据验证、条件格式规则
python scripts/verify_drawio.py       # 校验 .drawio 的 XML 结构与连线完整性
python scripts/check_ac.py            # 生成 docs/checks/ac-states.log
```

生成截图还需要本机装有 LibreOffice（脚本里 `SOFFICE` 常量指向 `soffice.exe`），然后：

```
python scripts/make_screenshots.py    # 模板三页 → PDF → PNG
python scripts/make_demo_screenshot.py# demo 页 → PNG
python scripts/make_drawio_preview.py # 按 .drawio 坐标重画一张预览图
```

`build_template.py` 与 `make_screenshots.py` 里的绝对路径需要按本机安装位置调整；`verify_workbook.py`、`verify_drawio.py`、`check_ac.py` 与路径无关。

## 校验结果

`docs/checks/workbook-structure.log` 是 `verify_workbook.py` 的完整输出，关键行：

```
field_count 19
required_missing none
dropdown_field_count 12
total_dictionary_values 66
all_dropdowns_covered True
data_validation_count 12
conditional_format_rules 5
example_rows 3
instruction_rows 19
amount_field_names none
freeze_panes A4
```

`docs/checks/drawio-structure.log` 是 `.drawio` 的结构校验：26 个 mxCell、17 个顶点、7 条连线、0 个重复 id、0 条悬空连线。

`docs/checks/ac-states.log` 把四条验收标准逐项对到实测值和证据文件。

## 目录

```
deliverables/   模板、demo、draw.io 源文件
docs/screenshots/  条件格式效果与流向图预览
docs/checks/   结构化校验日志、AC 状态日志
docs/filling-guide.md  填写说明的 Markdown 版
scripts/       生成与校验脚本
```

## 说明与边界

- 示例数据全部虚构，`SYS-001` 至 `SYS-006` 的系统名称、岗位、问题描述均为编写示例，与本单客户无关。
- 表内没有金额、价格、费用、成本类字段；续费周期列只允许月付 / 季付 / 年付 / 多年一签 / 一次性买断 / 不适用六个取值。
- 条件格式的截图来自 LibreOffice 对该工作簿的真实渲染（转 PDF 后截图），不是另画的示意图；`it-inventory-demo-filled.xlsx` 里第 7-9 行是在生成之后用脚本写入的数据，标色同样是条件格式自动产生。
- 流向图预览是用 Pillow 按 `.drawio` 文件里的坐标重画的排版预览，用于评审快速查看结构；正式图形以 draw.io 打开源文件为准。