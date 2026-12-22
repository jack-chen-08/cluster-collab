# 空间单元与工位字段字典（S1-DD-010）

面向会员空间运营平台的数据字典交付：**空间单元**与**工位**的字段定义、编码规则、状态机，以及可复算的**工位出租率口径**。

- 版本：v1.0（2026-12-08）
- 数据：全部为虚构样例，不含任何客户名称、真实站点或真实合同
- 同源交付：Markdown（人读）、JSON（机读）、Word / PDF（评审归档）
- 可执行证据：50 项字典断言 + 12 个负例自检 + 15 个单元测试

## 交付物

| 路径 | 说明 |
| --- | --- |
| `docs/data-dictionary/space-unit-and-desk.md` | 字段字典正文（人读源） |
| `docs/data-dictionary/space-unit-and-desk.json` | 同一字典的机器可读版本（枚举与约束的裁决源） |
| `docs/data-dictionary/space-unit-and-desk.docx` | Word 版，A4，22 张表 |
| `docs/data-dictionary/space-unit-and-desk.pdf` | PDF 版，9 页，页脚含版本与页码 |
| `fixtures/campus-sample.json` | 虚构样例：1 个站点、8 个空间单元、44 个工位 |
| `scripts/check_dict.py` | 字典校验器（仅标准库），50 项断言 + 12 个负例 |
| `tests/test_dictionary.py` | 15 个单元测试（unittest） |
| `scripts/build_docs.py` | 由 Markdown 重建 docx / pdf |
| `scripts/preview_pdf.py` | 将 PDF 逐页渲染为 PNG，便于目检 |
| `docs/checks/` | 实测输出、验收对照、PDF 逐页预览图 |

## 快速开始

校验器与测试只依赖 Python 标准库（Python 3.9+）。重建 Word/PDF 需要 `python-docx`、`reportlab`、`pypdf`；渲染预览图需要 `PyMuPDF`。

```bash
# 1. 全量校验：结构与三组验收标准
python -X utf8 scripts/check_dict.py

# 2. 负例自检：证明校验器真的会拒绝坏数据
python -X utf8 scripts/check_dict.py --self-test

# 3. 单元测试
python -X utf8 -m unittest discover -s tests -v

# 4. 由 Markdown 重建 Word / PDF（可选）
python -X utf8 scripts/build_docs.py
```

`check_dict.py` 另有 `--dict`、`--md`、`--fixture` 三个参数，可对任意同结构字典运行。

## 验收标准对照

| 验收标准 | 落点 | 机器校验 |
| --- | --- | --- |
| 1. 空间单元类型 6 种，逐类写明是否计入出租率 | 正文第 4 节；JSON `unit_types` | `AC1` 11 项断言：类型恰为 6 种、每类有布尔标记、仅 `OPEN_DESK_AREA` 为 true、样例单元标记与类型默认值一致 |
| 2. 工位编号规则附 3 个虚构示例 | 正文第 6 节；JSON `desk_code_rule` | `AC2` 12 项断言：3 个示例互异、全部匹配 `^DESK-\d{2}-\d{2}-\d{2}$`、可在样例数据中复算、反例确实被拒绝 |
| 3. 出租率写明分子、分母与排除项 | 正文第 7 节；JSON `rent_ratio` | `AC3` 17 项断言：公式、分子、分母、排除项、分母为 0 返回 null、ROUND_HALF_UP、算例 14/19=73.7% 复算 |

正文附录 B 给出同样的对照表，方便评审直接翻到对应章节。

## 核心口径

**六种空间单元类型**（只有开放工位区计入工位出租率）：

| code | 中文名 | 计入出租率 | 说明 |
| --- | --- | --- | --- |
| `INDEPENDENT_OFFICE` | 独立办公室 | 否 | 整间按套出租，按「间」计量 |
| `OPEN_DESK_AREA` | 开放工位区 | **是** | 按工位长期出租，是工位出租率的唯一计量对象 |
| `MEETING_ROOM` | 会议室 | 否 | 共享空间，按小时预约 |
| `NEGOTIATION_ROOM` | 洽谈室 | 否 | 共享空间，按小时预约 |
| `MULTI_FUNCTION_HALL` | 多功能厅 | 否 | 共享空间，活动与培训场地 |
| `RECORDING_ROOM` | 录音间 | 否 | 共享空间，按小时预约 |

**工位编号**：`DESK-{楼层2位}-{单元序号2位}-{工位序号2位}`，例如 `DESK-03-02-07`。正则 `^DESK-\d{2}-\d{2}-\d{2}$`；单元序号取 `unit_code` 后两位，工位序号从 01 连续分配。

**工位出租率**：

```
出租率 = 已租工位数（LEASED） / 可租工位数（VACANT + RESERVED + LEASED）
```

- 停用（`DISABLED`）工位不进分子也不进分母
- 四类共享空间与独立办公室下的工位整体排除（`count_in_rent_ratio = false`）
- 分母为 0 时返回 `null`，不写 0%
- 保留 1 位小数，`ROUND_HALF_UP`

## 虚构样例

`fixtures/campus-sample.json` 覆盖全部 6 种类型：

- 站点：2 个开放工位区合计 26 个工位，其中已租 16 个、预留 4 个、空置 4 个、停用 2 个
- 站点级出租率：`16 / 24 = 66.7%`
- `SU-0301` 单元级：`14 / 19 = 73.7%`
- 另含 2 个独立办公室（18 个工位）与 4 类共享空间（0 个工位），共 44 个工位
- 被排除工位 18 个 = 独立办公室 18 个

## 实测证据

| 文件 | 内容 |
| --- | --- |
| `docs/checks/validation-output.txt` | `check_dict.py --self-test` 的真实输出：50/50 通过、12/12 负例通过 |
| `docs/checks/unittest-output.txt` | `unittest` 的真实输出：Ran 15 tests, OK |
| `docs/checks/build-output.txt` | Word/PDF 重建的真实输出：133 段落、22 表格、9 页 |
| `docs/checks/ac-matrix.md` | 每条验收标准的判据、边界与失败长相 |
| `docs/checks/pdf-p1.png` … `pdf-p9.png` | PDF 逐页预览，用于目检中文、表格与分页 |

## 目录结构

```text
.
├─ docs/
│  ├─ data-dictionary/     # md / json / docx / pdf
│  └─ checks/              # 证据与预览图
├─ fixtures/
│  └─ campus-sample.json
├─ scripts/
│  ├─ check_dict.py
│  ├─ build_docs.py
│  └─ preview_pdf.py
├─ tests/
│  └─ test_dictionary.py
├─ README.md
└─ .gitignore
```

## 设计取舍与已知限制

- **JSON 是枚举与约束的裁决源**，Markdown 与其同源；两者冲突时以 JSON 为准，并由 `check_dict.py` 的校验结果判定。
- **独立办公室不计入工位出租率**，按「间」另列指标；如果客户后续要把独立办公室折算进同一指标，只需改类型默认值并同步算例，不需要改表结构。
- 第 7.7 节的参考 SQL 是**口径示意，未在真实库执行**；本次交付不包含数据库连接与性能验证。
- Word/PDF 由脚本生成；生成环境没有 Microsoft Word，因此版式通过 PDF 渲染逐页目检，Word 文件仅做结构与内容校验。
- 校验器覆盖订单验收标准与本文档声明的约束，不等同于完整的 JSON Schema 校验器。
