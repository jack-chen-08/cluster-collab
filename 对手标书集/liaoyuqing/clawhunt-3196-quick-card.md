# 管理层速查卡：经营看板 · 风险页 · Agent 质量月报

A4 双面速查卡（正好两页）。正面是管理驾驶舱 7 个核心指标：一句话口径、标注为虚构的示例值、指标异常时先看哪张明细表；背面是风险页 3 类风险的含义与建议动作、Agent 质量月报 4 个指标怎么读、员工 AI 助手 5 个问数示例问法与 5 条使用边界。

所有示例值、阈值与话术均为虚构示例，只用于培训判读，不代表任何真实经营数据。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `deliverables/management-quick-card.pdf` | A4 双面打印稿，正好 2 页，页面尺寸 595.3 x 841.9 pt |
| `deliverables/management-quick-card.docx` | 可编辑源文件（A4，正文最小 9pt），字号可逐 run 核对 |
| `src/build_card.py` | 生成 DOCX 的脚本：版式、颜色、字号、分页都在这里定义 |
| `tools/` | 校验脚本：字号、内容覆盖、PDF 页数、渲染、反向对照、禁词扫描 |
| `docs/checks/` | 全部原始检查日志（每份都带命令行与 EXIT 码）与 `ac-states.log` |
| `evidence/` | 两页渲染 PNG、反向对照用的坏样本 DOCX |

## 环境与依赖

- Python 3.11.x（实测 3.11.9）
- python-docx 1.2.0：生成 DOCX、按表格结构做内容校验
- pypdf 7.2.0：PDF 页数与页面尺寸校验
- PyMuPDF：把 PDF 渲染成 PNG 做人工版式自查（仅渲染用）

```bash
python -m pip install python-docx==1.2.0 pypdf==7.2.0 pymupdf
```

字体：正文与标题统一使用 Microsoft YaHei（DOCX 中同时写入 `w:eastAsia`），Windows 与常见 LibreOffice 环境均可回退渲染。

## 复跑方式

```bash
# 1) 重新生成 DOCX
python src/build_card.py deliverables/management-quick-card.docx

# 2) DOCX 转 PDF（office skill 的 document_convert，format=pdf）
#    转换结果另存为 deliverables/management-quick-card.pdf，页面数 2

# 3) 一键跑完全部检查，重写 docs/checks/ 下的日志与 ac-states.log
python tools/run_checks.py
```

`run_checks.py` 末尾打印 `=== SUMMARY ===`，九个步骤的实测退出码与期望值逐一比对，最后一行应为 `OVERALL: PASS`。

## 逐条 AC 的测试命令与预期输出

### AC1 正面 7 个核心指标，每个都有口径说明与虚构示例值

```bash
python tools/check_content.py deliverables/management-quick-card.docx
```

预期输出（节选，完整输出见 `docs/checks/ac1-ac3-content.log`）：

```text
AC1|front_metrics_table_on_page1|1|1|PASS
AC1|metric_count|7|7|PASS
AC1|metric_names_complete|7|7|PASS
AC1|definition_sentences|7|7|PASS
AC1|fictional_example_values|7|7|PASS
AC1|drilldown_table_pointers|7|7|PASS
checks_total=21 failed=0
RESULT: PASS
```

退出码 0。判据：正面表格必须位于第 1 页（分页符之前）；7 行指标名与清单完全一致；每行「口径」列以 `口径：` 开头且不少于 40 字；「虚构示例值」列同时含 `虚构示例` 与数字；「明细表」列必须命中六张明细表之一（会员明细表、合同房源明细表、合同到期明细表、活动签到明细表、商机漏斗表、新人带教记录表）。

### AC2 背面 Agent 质量月报 4 个指标各有读法说明

```bash
python tools/check_content.py deliverables/management-quick-card.docx
```

预期输出（节选）：

```text
AC2|agent_table_on_page2|1|1|PASS
AC2|agent_metric_count|4|4|PASS
AC2|reading_notes|4|4|PASS
RESULT: PASS
```

退出码 0。判据：背面表格 4 行，指标名必须是采纳率、复核退回率、转人工率、差错数；每行读法以 `读法：` 开头且不少于 40 字。

### AC3 背面 5 个问数示例问法

```bash
python tools/check_content.py deliverables/management-quick-card.docx
```

预期输出（节选）：

```text
AC3|risk_type_count|3|3|PASS
AC3|sample_question_count|5|5|PASS
AC3|sample_question_numbering|5|5|PASS
AC3|sample_question_form|5|5|PASS
AC3|sample_question_on_renewal|1|1|PASS
AC3|usage_boundary_count|5|5|PASS
AC3|usage_boundary_keywords|5|5|PASS
RESULT: PASS
```

退出码 0。判据：问法段落以 `问法1｜` 到 `问法5｜` 编号且都以问号结尾，其中至少一条问续约率；边界段落 `边界1｜` 到 `边界5｜` 齐全，并分别命中只读、口径固定、不计算金额、复核队列、不得直接对外发送五个关键词；背面 3 类风险各有以 `含义：` 与 `建议动作：` 开头的段落。

### AC4 正文字号不小于 9pt（源文件检查）

```bash
python tools/check_card.py deliverables/management-quick-card.docx
python tools/check_pdf.py deliverables/management-quick-card.pdf
```

预期输出：

```text
runs_with_text=86
explicit_sz_runs=86 style_inherited_runs=0
min_sz=18 (9.0pt) threshold=18 (9.0pt)
violations=0
RESULT: PASS
```

```text
pages=2 expect=2
page1_size=595.3x841.9pt a4=595.3x841.9pt size_ok=True
RESULT: PASS
```

两条命令退出码均为 0。`check_card.py` 直接解 `word/document.xml`，逐个 run 读 `w:sz`（半磅值，9pt 记作 18），只对含文字的 run 判定；同时解析 `word/styles.xml` 的样式字号作为兜底，实测 86 个 run 全部显式声明字号，无一个走样式继承。

版式人工自查：

```bash
python tools/render_pages.py deliverables/management-quick-card.pdf evidence 150
```

预期输出 `pages=2`，并在 `evidence/` 下生成 `page-1.png`、`page-2.png`（1241 x 1754 px）。两页均已目视检查：正面标题、7 行指标表、页脚导航条完整；背面三张表与两组编号条目完整，无溢出、无被裁切。

## 反向对照（证明判据不是恒过）

字号判据：把「在籍会员企业数」的 run 改成 8pt（sz 16）后，`check_card.py` 必须变红。

```bash
python tools/negctl_font.py deliverables/management-quick-card.docx evidence/negative-control/bad-font-8pt.docx
python tools/check_card.py evidence/negative-control/bad-font-8pt.docx
```

预期输出（`docs/checks/negctl-font.log`）：

```text
min_sz=16 (8.0pt) threshold=18 (9.0pt)
violations=1
  VIOLATION sz=16 (8.0pt) text=在籍会员企业数
RESULT: FAIL
EXIT=1
```

内容判据：删掉「出租率」的口径句后，`check_content.py` 必须变红。

```bash
python tools/negctl_content.py deliverables/management-quick-card.docx evidence/negative-control/bad-content-missing-definition.docx
python tools/check_content.py evidence/negative-control/bad-content-missing-definition.docx
```

预期输出（`docs/checks/negctl-content.log`）：

```text
AC1|definition_sentences|7|6|FAIL
checks_total=21 failed=1
RESULT: FAIL
EXIT=1
```

两次反向对照的退出码都是 1，且只有被改坏的那一项变红，其余判据仍为 PASS，说明断言跟着内容走，不是恒过。

## ac-states.log

`docs/checks/ac-states.log` 每行固定 5 列：`AC编号|状态项|期望值|实测值|证据文件`。它由 `tools/make_evidence.py` 从三份 JSON 结果回填，期望值与实测值逐行比对，任何一行不等即退出码 1。当前 14 行全部相等。

## 目录结构

```text
.
|-- deliverables/
|   |-- management-quick-card.docx
|   `-- management-quick-card.pdf
|-- docs/checks/            # 每步原始日志（含 EXIT 码）+ ac-states.log + JSON 结果
|-- evidence/
|   |-- page-1.png          # 150 dpi 渲染自查图
|   |-- page-2.png
|   `-- negative-control/   # 反向对照坏样本
|-- src/build_card.py
`-- tools/
    |-- run_checks.py       # 一键复跑全部检查
    |-- check_card.py       # AC4 字号审计（解析 document.xml）
    |-- check_content.py    # AC1/AC2/AC3 内容覆盖审计
    |-- check_pdf.py        # 页数与页面尺寸审计
    |-- render_pages.py     # PDF 渲染 PNG
    |-- negctl_font.py      # 反向对照：把一处字号改成 8pt
    |-- negctl_content.py   # 反向对照：删掉一处指标口径
    |-- make_evidence.py    # 生成 ac-states.log
    `-- scan_banned.py      # 禁词与敏感串扫描
```

## 版式约定

- A4 纵向，页边距上下 1.3 / 1.2 cm、左右 1.5 cm，正好两页：正面一页、背面一页，分页由显式分页符控制。
- 正文字号下限 9pt（页脚说明与版本行），表格正文 9.5 到 10.5pt，标题 17pt，小节标题 11pt。
- 打印友好：不使用大面积深色底，只在小节标题条与表头上用 10% 到 15% 的蓝灰色（`#EAF0F6`、`#DCE6F0`），斑马纹用 `#F7FAFC`；正文深灰 `#1F2A37`，标题深藏青 `#1F3A5F`。
- 所有示例值都带 `虚构示例` 前缀，正反面页脚另有整句声明，避免被当成真实经营数据。

## 与后续工单的对接点

本单是培训材料，不含数据库表、不调用接口，因此不涉及建表与鉴权。卡片里点名的明细表在后续工单中落地，对接关系如下，实现前一律用接口桩或 mock：

| 卡片中的表名 | 归属域 | 预期对接方式 |
| --- | --- | --- |
| 会员明细表 | 会员数据中台 | 按企业状态与到期日筛选的只读查询 |
| 合同房源明细表 | 合同与场地 | 按房源逐间核对出租状态与面积 |
| 合同到期明细表 | 合同与场地 | 按到期日与续签状态筛选 |
| 活动签到明细表 | 活动运营 | 按场次导出签到名单 |
| 商机漏斗表 | 商机流转 | 按来源、阶段与停留天数统计 |
| 新人带教记录表 | 培训与带教 | 按批次与签核节点取数 |
| Agent 质量月报 4 指标 | AI 助手审计 | 采纳率、复核退回率、转人工率、差错数四项月度汇总 |

口径变更时卡片与看板同版本发布，明细表字段命名以各域实际接口为准。

## 数据与保密

- 卡片内所有数字、企业名称、人员与话术均为虚构，不含任何真实企业、个人信息或客户名称。
- 仓库内不含任何凭据、令牌或内网地址，配置一律从环境变量读取（本单无配置项）。

## 已知缺口

1. PDF 由 DOCX 经 office kit 的 `document_convert` 转出，转换时报告缺失 Courier 字体；该字体只影响转换器内部回退，卡片正文与标题实际使用 Microsoft YaHei，两页渲染无替换字形、无缺字。
2. 页数由渲染结果判定（2 页），不同 LibreOffice 版本的换行差异可能导致页脚位置上下浮动 1 到 2 mm；内容量已留出余量，不会溢出到第 3 页。
3. 卡片是静态培训材料，指标示例值写死为虚构数字，不与任何实时数据源联动；口径以看板发布版本为准。
4. 反向对照只覆盖字号与口径句两类判据，未对颜色、字体族做自动化断言，版式靠渲染图人工自查。