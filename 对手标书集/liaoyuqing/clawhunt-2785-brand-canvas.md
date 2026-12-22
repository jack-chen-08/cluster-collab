# 会员空间平台 · 品牌定位画布

一张 A2 横向单页的**品牌定位画布**（7 栏：目标人群 / 核心需求 / 现有替代方案 / 差异化价值 / 能力证明点 / 品牌个性 / 一句话定位），配一套**可执行的检查脚本**：栏数、空值、字数、品牌安全都在本地跑得出来，换一套客户数据可以重填重验。

- 交付画布：[`canvas/canvas.pdf`](canvas/canvas.pdf)（1 页，A2 横向，文本层可选可搜）
- 预览图：[`canvas/canvas-preview.png`](canvas/canvas-preview.png)
- 画布文本镜像：[`docs/canvas.md`](docs/canvas.md)（同一份内容的 Markdown 版，可直接检索）
- 填写说明：[`docs/fill-guide.md`](docs/fill-guide.md)
- 内容数据源：[`data/positioning-canvas.yaml`](data/positioning-canvas.yaml)
- 验收实测日志：[`docs/checks/ac-states.log`](docs/checks/ac-states.log)

## 1. 依赖

Python 3.11+（实测 3.11.9）。第三方依赖只有四个，见 [`requirements.txt`](requirements.txt)：

| 依赖 | 用途 |
| --- | --- |
| `PyYAML` | 读取画布内容与业态白名单 |
| `reportlab` | 生成 PDF（矢量绘制，非截图拼版） |
| `PyMuPDF` | 导出预览 PNG + 读取 PDF 文本层做断言 |
| `pytest` | 用例执行 |

不需要数据库、Redis、网络或任何外部账号；不引入任何会向境外发送数据的 SDK。中文字体优先使用系统自带的微软雅黑，缺失时回退到 `reportlab` 内置的 `STSong-Light` CID 字体（PDF 仍为可选中文本）。

```bash
python -m pip install -r requirements.txt
```

## 2. 运行

```bash
# 结构校验：栏数、空值、每栏字数、定位条数与字数、品牌安全
python tools/canvas_check.py

# 出图：重新生成 canvas/canvas.pdf 与 canvas/canvas-preview.png
python tools/render_canvas.py

# 生成文本镜像：docs/canvas.md
python tools/export_markdown.py

# 一次跑完所有检查并刷新证据（evidence/*.log、docs/checks/ac-states.log）
python scripts/run-checks.py

# 只跑用例
python -m pytest
```

预期输出（实测，见 [`evidence/`](evidence/)）：

```
$ python tools/canvas_check.py
canvas: data\positioning-canvas.yaml
[PASS] C1_sections: 7 sections, orders [1, 2, 3, 4, 5, 6, 7] (expected 7 sections, ids unique, order 1..7)
[PASS] C2_no_empty_cells: 0 empty (expected 0 empty cells)
[PASS] C3_section_depth: 0 below floor (expected every narrative section >= 120 chars)
[PASS] C4_taglines: 3 taglines, lengths [17, 22, 16] (expected 3 taglines, each <= 25 chars)
[PASS] C5_tagline_distinct: 3 distinct (expected 3 distinct taglines)
[PASS] C6_brand_guard: 0 violations (expected 0 brand-safety violations)
brand guard: blocklist=80 latin=0 ngram=7476
RESULT: PASS

$ python tools/render_canvas.py
wrote canvas\canvas.pdf
page: 1683.78 x 1190.55 pt (A2 landscape)
sections drawn: 7
content bottom: 102.15 pt (page margin 44.0)
RESULT: PASS

$ python tools/export_markdown.py
wrote docs/canvas.md (3596 chars)
RESULT: PASS

$ python -m pytest
.....................                                                    [100%]
21 passed
```

`render_canvas.py` 在版面溢出时抛 `LayoutOverflow` 并以退出码 1 结束，不会静默裁切内容。

## 3. 逐条测试与预期输出

`python -m pytest -v` 的 21 条用例，按验收项分组：

### AC1 · 画布 7 个栏目全部填写

| 用例 | 断言内容 | 预期 |
| --- | --- | --- |
| `test_canvas_structure_all_pass` | C1–C6 六项结构检查全绿，且检查项恰为 6 个 | PASS |
| `test_seven_columns_present_and_ordered` | 7 栏，id 顺序固定，`order` 为 1..7 | PASS |
| `test_no_empty_cell_in_any_column` | 每栏有内容，逐字段无空白 | PASS |
| `test_audiences_has_three_personas_with_five_fields` | 目标人群 3 类，每类 5 个字段齐全，成功标准非口号 | PASS |
| `test_needs_cover_three_layers` | 核心需求为功能/情感/社交三层，每层带缺失后果 | PASS |
| `test_pdf_is_single_page_and_keeps_text` | PDF 恰 1 页，含 7 个栏目标题与正文，文本层 > 1500 字 | PASS |
| `test_render_is_deterministic` | 同一数据两次渲染的版面矩形完全一致 | PASS |
| `test_markdown_mirror_is_in_sync` | `docs/canvas.md` 与数据源导出结果逐字节一致（防手改失同步） | PASS |

### AC2 · 一句话定位备选 3 条，每条不超过 25 字

| 用例 | 断言内容 | 预期 |
| --- | --- | --- |
| `test_taglines_three_and_under_25_chars` | 恰 3 条，每条去空格后 ≤ 25 字，互不重复，各带使用场景说明 | PASS |
| `test_tagline_length_counter_matches_rule` | 规则里的上限与实测字数一致；实测 17 / 22 / 16 | PASS |

### AC3 · 文中不出现任何真实品牌名

| 用例 | 断言内容 | 预期 |
| --- | --- | --- |
| `test_alternatives_name_categories_only` | 替代方案的类型全部取自 7 类业态白名单 | PASS |
| `test_shipped_canvas_is_clean` | 交付画布全文过品牌检查，0 违规 | PASS |
| `test_brand_guard_catches_real_names` | **反向对照**：把真实机构名放进参照表后必须被判不通过 | PASS |
| `test_cjk_ngram_of_blocked_name_is_caught` | 名称以 2–10 字 n-gram 形式出现在句中同样被拦 | PASS |
| `test_reference_list_hit_is_flagged` | 命中哈希参照表即判不通过 | PASS |
| `test_latin_token_outside_allowlist_is_flagged` | 白名单外的拉丁词（品牌/产品/域名）判不通过 | PASS |
| `test_organisation_suffix_is_flagged` | 有限公司/集团/研究院等后缀判不通过 | PASS |
| `test_email_phone_and_url_are_flagged` | 邮箱、手机号、URL 判不通过 | PASS |
| `test_unfinished_content_markers_are_flagged` | 未完成内容的标记词（待办符号、样例填充文字）判不通过 | PASS |
| `test_hash_is_stable_and_case_insensitive` | 哈希稳定且大小写无关，长度 16 | PASS |
| `test_plain_category_text_passes` | 纯业态描述 + 允许缩写的正常文案不受误伤 | PASS |

反向对照的意义：只证明「干净文本能过」不足以说明检查有效，必须有「脏文本会被拦」的同批用例，两者都过才算这套检查真的在工作。

## 4. 目录结构

```
.
├── canvas/
│   ├── canvas.pdf              # 交付画布（A2 横向，1 页）
│   ├── canvas-preview.png      # 预览图
│   └── canvas-layout.json      # 渲染后每栏实际矩形，供排版回归比对
├── data/
│   ├── positioning-canvas.yaml # 七栏内容与规则（唯一的文案来源）
│   ├── category-terms.yaml     # 业态白名单 + 允许的拉丁缩写
│   └── brand-blocklist.tsv     # 机构名哈希参照表（只存 SHA-256 前 16 位）
├── docs/
│   ├── canvas.md               # 画布文本镜像（与 PDF 同源同内容）
│   ├── fill-guide.md           # 填写说明（逐栏标准、一致性检查、重填流程）
│   └── checks/ac-states.log    # 逐条验收状态日志（机器生成）
├── evidence/                   # 每次运行的真实原始输出
├── scripts/run-checks.py       # 一条命令跑完校验/渲染/用例并刷新证据
├── tests/                      # 21 条 pytest 用例
└── tools/
    ├── brand_guard.py          # 品牌安全检查（白名单 + 哈希参照表 + 结构规则）
    ├── canvas_check.py         # C1–C6 结构检查
    ├── render_canvas.py        # PDF 渲染（测量式排版，溢出即报错）
    ├── export_markdown.py      # 由同一份数据生成 Markdown 文本镜像
    └── build_blocklist.py      # 由私有明文清单生成哈希参照表
```

## 5. 这份交付的取舍说明

**为什么画布用 PDF 而不是 Figma。** 画布是给内部对齐和对外物料复用的，一页 PDF 可以直接打印、贴墙、附在提案里；同时 PDF 带文本层，内容能被检索和断言（`test_pdf_is_single_page_and_keeps_text` 就是在断言这一点）。内容与排版分离在 YAML + 渲染脚本里，改文案不用重新排版。

**为什么品牌安全做成可执行检查。** 「不出现真实品牌名」这类要求，靠人工通读一遍很难保证——尤其是标杆对比那一栏，写着写着就会滑向具体机构。这里把它拆成三层可执行规则（业态白名单 / 拉丁词白名单 / 哈希参照表），再用反向用例证明它真的会拦。哈希参照表只存摘要，所以交付物里既能「有清单可校验」，又不会因为列清单而泄漏名称。

**数据全部虚构。** 画布中的人群、场景、数字均为演示用虚构内容，不对应任何真实企业或个人；标杆对比只写业态类型。

## 6. 已知边界

- 本单只交付画布与填写说明，不含品牌命名、VI、官网文案等下游物料。
- 05 栏的目标值为首年经营口径的示例值，落地时应替换为客户的实际基线（填写说明第三节给出了替换时的核算口径）。
- PDF 使用系统字体渲染；在无中文字体的 Linux 环境会回退到内置 CID 字体，字形与预览图不同但文本层一致。
