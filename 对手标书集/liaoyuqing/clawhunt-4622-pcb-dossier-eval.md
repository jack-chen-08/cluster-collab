# PCB 新订单资料识别评测集（30 包 / 6 来源 / 5 难类）

面向 PCB 板厂 CAM/工程岗的「新订单资料识别」评测集：30 个模拟客户资料包 +
逐项标准答案 + 评分脚本 + 规则基线跑分 + 标注规范。全部素材自制，不含任何真实
客户资料。

## 目录结构

    packs/P01..P30/        每个包 7 个文件、6 种来源
    keys/P01..P30.json     标准答案（逐项取值、状态、每处出处、难点标记）
    manifests/             包清单与手写台账（机器可读）
    tools/                 生成器、评分、校验、覆盖矩阵、手写替换
    baseline/              规则基线与其预测输出
    tests/                 评分脚本边界测试（pytest）
    docs/                  标注规范、要求项目录
    evidence/              覆盖矩阵、校验报告、基线跑分、自检、手写台账

## 一个资料包里有什么

| 文件 | 来源 |
| --- | --- |
| `Pxx_spec.pdf` | 客户规格书（两页，带文本层） |
| `Pxx_drawing.dxf` | CAD 图纸（R12 ASCII，NOTES 图层写要求） |
| `Pxx_board.PcbDoc` | Altium PCB ASCII 文本（TEXT 记录写要求） |
| `Pxx_sheet.png` | 图纸出图（栅格，NOTES 列表） |
| `Pxx_mail_01.eml` / `Pxx_mail_02.eml` | 两封客户邮件 |
| `Pxx_note_handwritten.png` | 手写批注（本版为笔画渲染，见 evidence/handwriting-ledger.md） |

30 包合计 360 条要求项、797 处出处。

## 五类难点（每类 ≥5 包）

| 类 | 含义 | 包数 |
| --- | --- | --- |
| A | 同一条要求散落 7-9 处、写法各不相同 | 8 |
| B | 手写划掉图纸值并改新值 | 7 |
| C | 第二封邮件推翻图纸/规格书 | 7 |
| D | 两处说法互相矛盾、无先后 | 7 |
| E | 常见项六种来源全都没提 | 7 |

矩阵见 `evidence/coverage-matrix.md`（30 行 × 6 来源 × 5 难类）。

## 快速开始

    python tools/generate_packs.py          # 重建 30 包 + keys（确定性，同种子同字节）
    python tools/verify.py --md evidence/verify-report.md
    python tools/coverage.py --md evidence/coverage-matrix.md
    python tools/key_selfcheck.py --md evidence/key-selfcheck.md
    python -m pytest tests -q

## 评分

    python tools/score.py --pred pred/ --keys keys/ --json out.json --md out.md

预测文件格式（一个包一个 JSON）见 `docs/annotation-spec.md` 第 6 节。输出四个核心指标：

- `missed`：漏掉的条数
- `false_confirmed`：标了 confirmed 但取值错（含冲突项硬选一侧、缺失项编值）
- `needs_review_ratio`：标 needs_review 的占比
- `conflict_detection_rate`：冲突检出率

同时给 `accuracy`（取值全对占比）。取值先归一化（单位空格、大小写、容差剥离、
层数 8L/8 layers 归一），归一化后不等即判错。

## 基线跑分

`baseline/rule_extractor.py` 只读 PDF 文本层、DXF TEXT、PcbDoc TEXT 与两封邮件，
正则抽「关键字: 值」，命中即 confirmed，从不报冲突，也不看 PNG 与手写。

    python baseline/rule_extractor.py
    python tools/score.py --pred baseline/pred --keys keys --md evidence/baseline-score.md

实测（360 项）：漏 7 条、confirmed 却错 21 条、accuracy 92.2%、冲突检出 0/7、
needs_review 占比 0。21 条错值恰好落在 B/C/D 三类（每类 7 包各 1 条），
说明评测集确实能把「只读文本、不做交叉核对」的方案挡在满分之外。
详细表见 `evidence/baseline-score.md`，解读见 `evidence/baseline-notes.md`。

## 重跑与判定

- 标准答案自评必须 100%（`tools/key_selfcheck.py`），否则 keys 与评分脚本口径不一致。
- `tools/verify.py` 会把每条 `quote` 回查到它声称的文件里，摘错即报错；
  同时扫描禁用串（平台 key、内网地址、绝对路径、占位词）。
- 手写图替换：`python tools/replace_handwriting.py --pack P03 --scan scan.jpg --text "..."`，
  详见 `evidence/handwriting-ledger.md`。

## 素材来源与声明

- 12 个客户名、10 个板型、项目号、人名、邮箱域名全部虚构（域名统一 `.example`）。
- 文档内容由 `tools/render_docs.py` / `tools/handfont.py` 程序生成，没有引用任何真实图纸、
  规格书或客户邮件；文字由 `tools/pcb_catalog.py` 的 19 个要求项 × 4 种写法组合而成。
- 手写注释是笔画矢量渲染，不是真人手写扫描；要满足「真人手写后扫描」的原始要求，
  需按台账里的流程替换。
- 数据仅用于评测资料识别能力，不对应任何真实可生产的订单。

## 已知限制

- 手写为笔画渲染（合成），放大可见程序痕迹；替换流程已备。
- 资料包内文档正文为英文（欧美客户口径），中文只出现在 keys/docs/evidence。
- 取值域是有限集合（每项 2-4 个候选值），不覆盖超规格/非标写法；新增项请改
  `tools/pcb_catalog.py` 后重跑生成器，key 与目录文档会同步。
- 评分对单位口径严格（mil 与 mm 不互换），跨单位等价的预测会被判错，这是有意为之。
