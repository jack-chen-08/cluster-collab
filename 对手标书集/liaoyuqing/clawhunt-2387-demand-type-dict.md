# 需求类型标签字典（S1-DD-020）

会员空间平台 · Stage i 蓝图与命名 / 模块：数据字典与标签字典初稿。

本仓库交付「需求类型标签字典」与「典型描述样例表」两种产物，均提供 Markdown 与 xlsx 两种格式。
需求类型描述会员企业发布的需求属于哪一类，并与 S1-DD-019 的「能力供给类型编码」配对使用。

## 产物一览

| 类别 | 文件 | 说明 |
| --- | --- | --- |
| 需求类型字典（Markdown） | docs/demand-type-dictionary.md | 分组概览 + 逐类型明细 |
| 需求类型字典（xlsx） | exports/demand-type-dictionary.xlsx | 两个工作表：分组概览、需求类型明细 |
| 典型描述样例表（Markdown） | docs/demand-description-examples.md | 每个类型 1 条虚构描述样例 |
| 典型描述样例表（xlsx） | exports/demand-description-examples.xlsx | 一行一个类型，含配对能力名称 |
| 典型描述样例表（csv） | exports/demand-description-examples.csv | 便于核对/导入的纯文本版 |
| 需求×能力对接映射（Markdown） | docs/capability-mapping.md | 逐条核对 AC3：能力编码都在 S1-DD-019 |
| 需求×能力对接映射（csv） | exports/demand-capability-crosswalk.csv | 同上，机器可读 |
| 附录 A：能力编码清单 | docs/appendix-a-capability-codes.md | S1-DD-019 的 72 个能力编码（编码/名称/分组），由脚本生成 |
| 附录 B：类型到编码映射 | docs/appendix-b-capability-mapping.md | 57 个需求类型各自的 capability_code，含去重后的 50 个编码 |
| 附录 C：类型全量清单 | docs/appendix-c-demand-types.md | 57 个类型 × 7 字段的表格版，与交付正文附录 C 同源 |
| 数据源（单一事实源） | data/demand_types.json | 字典与样例均由它渲染 |

## 规模

- 分组：8 个（找客户、找供应商、找技术方案、找资金、找人才、找合作伙伴、找场地、找专业服务），严格采用工单列出的 8 个方向
- 需求类型：57 个，每组 6–8 个（要求每组 4–8 个），分布 8/8/8/6/6/8/6/7
- 典型描述样例：57 条，覆盖全部类型
- 每个类型的固定字段：类型编码、名称、所属分组、定义（≤40 字）、典型描述样例、capability_code、match_priority（建议的匹配优先级：1 最高，数值越大匹配越靠后，同分组内可并列）
- 匹配优先级实测分布：1 = 23 个类型、2 = 22 个、3 = 12 个，合计 57 个（validate 脚本会打印「匹配优先级分布」并按 7 字段逐条断言 `ASSERT fields ok: 57/57`）

## 运行环境与依赖

- Python 3.11+
- 导出 xlsx 需要 openpyxl（data/JSON、Markdown、csv 与校验零第三方依赖）
- 安装：`pip install -r requirements.txt`（仅 openpyxl==3.1.5）

## 目录结构

```
data/demand_types.json          需求类型字典数据（唯一事实源）
data/capability_ref.json        S1-DD-019 能力供给编码参照快照（只读，对接用）
scripts/dictionary_lib.py       载入/校验/样例构建/导出 xlsx
scripts/appendix_lib.py         附录 A/B/C 的生成逻辑（编码清单、类型映射、正文内联清单）
scripts/render_dictionary.py    渲染 Markdown / xlsx / csv
scripts/validate_dictionary.py  逐条核对 AC，打印 PASS/FAIL 并按退出码返回
scripts/dump_appendix.py        一键生成附录 A/B/C（表格版落盘；--emit-inline 打印正文内联版）
scripts/measure.py              规模与文件字节数测量（正文实测值来源）
scripts/verify_xlsx.py          回读两个 xlsx 打印工作表/行数/表头
scripts/hygiene_check.py        交付卫生扫描（密钥/本机地址/占位词）
tests/test_dictionary.py        单元测试（含反向对照用例）
docs/, exports/                 交付产物
docs/checks/                    全部检查的原始日志（证据）
```

## 生成产物与自测（逐条复现）

在仓库根目录执行（Windows PowerShell 下建议先 `chcp 65001` 并使用 UTF-8）：

1. 生成全部产物：
   ```
   python scripts/render_dictionary.py
   ```
   预期输出：打印 rendered 清单，退出码 0。

2. 逐条核对验收标准（AC）：
   ```
   python scripts/validate_dictionary.py
   ```
   预期输出：AC1 分组数 8（要求 = 8，即工单列出的 8 个方向）、类型总数 57（要求 >= 40）；
    每组 4-8 约束 最小 6 最大 8；AC2 含样例 57/57；
    AC3 能力编码存在 57/57；字段齐全（7 字段）57/57；匹配优先级分布 1=23, 2=22, 3=12；
`ASSERT fields ok: 57/57`；`RESULT: PASS`，退出码 0。

   AC3 想一步看到全部证据，加上 `--dump-codes`：
   ```
   python scripts/validate_dictionary.py --dump-codes
   ```
   预期输出先打印「AC3 核对清单 A」（14 行、覆盖 72 个能力编码）与「AC3 核对清单 B」
   （8 行、覆盖 57 个类型及其 capability_code），随后照常输出 AC 核对与 `RESULT: PASS`。

3. 生成 AC3 附录（表格版落盘；加 `--print` 只打印，加 `--check` 只核对）：
   ```
   python scripts/dump_appendix.py
   ```
   预期输出：写入 docs/appendix-a-capability-codes.md（72 个能力编码）、
   docs/appendix-b-capability-mapping.md（57 个需求类型）、docs/appendix-c-demand-types.md（57 个类型全量清单），
   末行 `APPENDIX: OK`，退出码 0。

   交付正文用的内联版（压缩附录 A 的 14 行编码区间 + 附录 C 的 57 行全量清单）：
   ```
   python scripts/dump_appendix.py --emit-inline
   ```
   预期输出：14 行「分组 名称 N 个：编码区间」+ 57 行「类型编码 名称｜分组｜定义｜样例｜能力编码｜P优先级」，
   末行 `APPENDIX: OK`，退出码 0。这是正文附录 A/C 的唯一来源，禁止手写。

4. 单元测试：
   ```
   python -m unittest discover -s tests -v
   ```
    预期输出：`Ran 26 tests` ... `OK`，退出码 0。其中 FieldCoverageTest 断言 7 字段齐全与优先级分布，
    AppendixTest 与 InlineAppendixTest 断言附录（含正文内联附录 C 的 57 行、附录 A 的 14 行区间展开后 72 个编码）
    与数据逐条一致，DictionaryDataTest 断言分组数严格为 8 且分布为 8/8/8/6/6/8/6/7；
    NegativeGuardTest 为反向对照：故意写入不存在的能力编码、或增加第 9 个分组时校验必须报错。

5. 规模测量：
   ```
   python scripts/measure.py
   ```
    预期输出：分组数 8、需求类型数 57、样例行数 57 及各产物字节数。字节数仅供对照，
    随行尾符/编码/运行环境可能小幅浮动，不作为验收判据；验收以 validate 的 RESULT 与 verify_xlsx 的 XLSX 结论为准。

6. 回读 xlsx：
   ```
   python scripts/verify_xlsx.py
   ```
   预期输出：列出两个 xlsx 的工作表名与行数（分组概览 9 行、明细 58 行、样例 58 行，均含表头），末行 `XLSX: OK`。

7. 交付卫生检查：
   ```
   python scripts/hygiene_check.py
   ```
   预期输出：`HYGIENE: PASS (0 风险项)`，退出码 0。

上述步骤的原始日志均保存在 docs/checks/ 下（render.log、validate.log、dump-codes.log、appendix.log、
appendix-inline.log、unittest.log、measure.log、xlsx-verify.log、hygiene.log）。

## 验收标准对照

| AC | 要求 | 实现 | 证据 |
| --- | --- | --- | --- |
| AC1 | 8 个分组（工单示例的 8 个方向）、每组 4–8 个类型、合计不少于 40 | 8 个分组、57 个类型，分布 8/8/8/6/6/8/6/7，每组均在 4–8 内 | docs/demand-type-dictionary.md、docs/appendix-c-demand-types.md、docs/checks/validate.log |
| AC2 | 每个类型附 1 条虚构描述样例 | 57/57 类型均有样例，均为虚构、不指向真实企业/个人 | docs/demand-description-examples.md、exports/demand-description-examples.xlsx、docs/appendix-c-demand-types.md、tests 用例 |
| AC3 | 对应的能力供给类型编码在 S1-DD-019 中都存在 | 72 个能力编码的参照快照（14 组），本单引用的 50 个能力编码全部命中 | docs/appendix-a-capability-codes.md、docs/appendix-b-capability-mapping.md、docs/appendix-c-demand-types.md、docs/capability-mapping.md、exports/demand-capability-crosswalk.csv、docs/checks/validate.log、docs/checks/appendix-inline.log |

## 与 S1-DD-019 的对接点（接口桩/mock 说明）

本单 AC3 要求需求类型引用的能力供给编码必须存在于 S1-DD-019（能力供给类型标签字典）。
按统一技术约定的「依赖其他工单接口时用接口桩或 mock 先行」要求，本仓库以 data/capability_ref.json
作为 S1-DD-019 能力供给类型编码的**只读参照快照**（72 个编码，含编码、名称、分组），
校验脚本 scripts/validate_dictionary.py 与 tests/test_dictionary.py 均以它为对接口径逐条比对。

正式集成时，此快照替换为读取 S1-DD-019 的在线/数据库编码表即可，字段契约不变：
`capability_types[].code`、`name`、`group`。README 在此写明对接点，便于后续替换为真实接口。

为了让评审不依赖仓库也能核对 AC1/AC2/AC3，交付正文的附录 A 按 14 个分组给出 72 个编码的区间与条数，
附录 C 一行一个类型列出 57 个类型的全部 7 个字段（含 capability_code 与匹配优先级 P 值）；
两处内容均由 scripts/dump_appendix.py（--emit-inline）现算，与 data/ 逐条一致，正文自身即可完成核对。

## 数据与合规

- 全部为虚构测试数据；描述样例不指向任何真实企业或个人信息。
- 交付物不含客户名称。
- 配置与密钥只从环境变量读取；本工程不连接任何数据库/缓存，无外部 SDK 依赖。
