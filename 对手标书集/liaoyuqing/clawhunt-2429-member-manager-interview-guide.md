# 会员经理岗位半结构化访谈提纲（60 分钟）· 交付仓库

订单 #2429 ｜ Stage i 蓝图与命名 · 模块：调研与访谈工具 ｜ 会员空间平台。

本仓库交付一套可直接拿去执行访谈的工具包：**访谈提纲正文**、**材料索取清单**、**题目与业务流程映射表**，
外加可复跑的生成脚本、验收自检脚本与测试，以及全部机器可读证据。

提纲使用虚构的岗位场景描述，不含任何真实个人信息、企业信息，也不含任何具体金额。

## 1. 交付物清单

| 文件 | 内容 | 规模 |
| --- | --- | --- |
| `guide/interview-guide.md` | 访谈提纲正文：7 个部分、34 题，每题标注提问目的、对应业务流程、追问提示 | 27059 字节 |
| `guide/material-request-list.md` | 材料索取清单：12 份材料，逐份给出索取目的、建议字段、脱敏处理、交付格式 | 7039 字节 |
| `guide/process-mapping.md` | 题目与业务流程映射表：14 条流程，正查（题→流程）与反查（流程→题）两张表 | 9256 字节 |
| `data/questions.json` | 提纲的唯一数据源（题干、目的、流程、追问、区间选项、题型标签） | 34 题 |
| `tools/generate_guide.py` | 由数据源确定性渲染三份交付物；重复运行输出逐字节一致 | — |
| `tools/count_checks.py` | 验收自检：输出机器可读 AC 状态日志与统计 | 19 项检查 |
| `tests/test_guide.py` | pytest 用例：每条 AC 对应用例 + 11 条金额写法参数化用例 + 3 条反向对照 | 35 例 |
| `docs/checks/` | 证据目录：AC 状态日志、金额扫描日志、测试日志、JUnit、命令日志 | 8 个文件 |

## 2. 依赖与运行环境

- 需要：Python 3.11 及以上（实测 3.11.9）、pytest 9.2.0（`requirements.txt` 已锁版本）。
- 不需要：任何后端服务、数据库、网络访问、第三方 API、密钥或环境变量。全部产物由本地文件生成，纯离线可复跑。
- 不需要 Node、不需要浏览器、不生成图片或录屏；所有证据都是文本文件，平台可直接读取。

依赖安装（本地已装可跳过）：

```bash
python -m pip install -r requirements.txt
python -c "import pytest, sys; print(sys.version.split()[0], pytest.__version__)"
```

预期输出：`3.11.9 9.2.0`（版本号可不同，但须为 Python 3.11+ 与 pytest 9.x）。

## 3. 逐条运行与测试命令

全部命令都在仓库根目录执行（bash 或 PowerShell 均可，Windows 下用 `python` 而非 `python3`）。

### 3.1 重新渲染三份交付物

```bash
python tools/generate_guide.py
```

预期输出（字节数固定，若不同说明数据源被改过）：

```
wrote guide/interview-guide.md (27059 bytes)
wrote guide/material-request-list.md (7039 bytes)
wrote guide/process-mapping.md (9256 bytes)
questions=34 parts=7 processes=14 materials=12
```

### 3.2 跑验收自检并生成 AC 证据日志

```bash
python tools/count_checks.py
```

预期输出开头：

```
== count_checks summary ==
total_questions=34
parts=7
part_counts=1:5,2:5,3:4,4:5,5:6,6:5,7:4
quant_questions=9
event_questions=4
price_rule_questions=2
processes=14
materials=12
checks_total=19
checks_passed=19
checks_failed=0
amount_hits=0
all_checks_pass=true
```

退出码 0 表示 19 项检查全部通过；任一不通过则退出码 1，并在表格里给该行追加 `<< FAIL`。
本次运行会把三个证据文件写到 `docs/checks/`：`summary.txt`、`ac-states.log`、`ac-states.json`、`amount-scan.log`。

### 3.3 跑测试

```bash
python -m pytest tests -v
```

预期输出结尾：

```
tests/test_guide.py ...................................                  [100%]
35 passed
```

`pytest.ini` 已配置 `--junitxml=docs/checks/junit.xml`，每次运行都会刷新 JUnit 证据。

### 3.4 一条命令复跑全部（渲染 + 自检 + 测试 + 落证据）

```bash
bash tools/run_all_checks.sh
```

预期退出码 0；命令与输出逐条记入 `docs/checks/commands.log`，测试输出记入 `docs/checks/pytest.log`。
脚本最后会调用 `tools/sanitize_logs.py`，把日志里出现的本机绝对路径与主机名换成 `<repo>` 与 `<host>`，保证仓库不含本机路径。

## 4. 实测数字（本仓库最后一次运行的原始值）

| 指标 | 实测值 | 证据文件 |
| --- | --- | --- |
| 提问题数 | 34 题（区间 28–38 内） | `docs/checks/summary.txt` 的 `total_questions=34` |
| 部分数 | 7 个（各部分题量 5/5/4/5/6/5/4） | `docs/checks/summary.txt` 的 `part_counts=` |
| 量化题（均带区间选项） | 9 题：Q02、Q03、Q08、Q10、Q12、Q17、Q25、Q26、Q32 | `docs/checks/summary.txt` 的 `quant_ids=` |
| 关键事件题 | 4 题：Q23 成功撮合、Q24 撮合失败、Q30 会员流失、Q18 投诉 | `docs/checks/summary.txt` 的 `event_ids=` |
| 价格规则题（只问规则与层级） | 2 题：Q28、Q29 | `docs/checks/summary.txt` 的 `price_rule_ids=` |
| 业务流程条数 | 14 条，全部至少被一题覆盖 | `guide/process-mapping.md` 第三节 |
| 材料索取清单 | 12 份，逐份带脱敏说明 | `guide/material-request-list.md` |
| 验收自检项 | 19 项，通过 19 项，失败 0 项 | `docs/checks/ac-states.log` |
| pytest 用例 | 35 例，通过 35 例，退出码 0 | `docs/checks/pytest.log`、`docs/checks/junit.xml` |
| 金额字样扫描 | 0 命中 | `docs/checks/amount-scan.log`（表头 + 0 数据行） |
| 提纲正文字节数 | 27059 | `python tools/generate_guide.py` 的输出 |

## 5. 逐条 AC 复现步骤（怎么看、看到什么、证据在哪）

### AC1 · 提纲 28–38 题，分 7 个部分，每题标注提问目的、对应业务流程与追问提示

1. 打开 `guide/interview-guide.md`，看开头的统计表：`题目总数 34 题`、`结构 7 个部分`。
2. 看 1.2 节时间分配表：7 行分别给出第 1–7 部分的题号区间、题量与建议用时，合计 60 分钟。
3. 任取一题（例如 Q23），可见四段固定结构：`题目` / `提问目的` / `对应业务流程` / `追问提示`。
4. 机器可读证据：`docs/checks/ac-states.log` 中 AC1 的 7 行全为 `PASS`，其中「题目总数落在 28–38 区间」实测值 34、「每题都有提问目的、对应业务流程、追问提示」缺项 0 题、「映射表正查行数等于题目数」34 行。
5. 复跑：`python tools/count_checks.py`，退出码 0；`python -m pytest tests -k ac1`，7 passed。

### AC2 · 至少 4 道关键事件题，覆盖成功撮合、撮合失败、会员流失、投诉四种经历

1. 在 `guide/interview-guide.md` 检索「关键事件题」，命中 Q18、Q23、Q24、Q30 四题。
2. Q23 题干为「请回忆最近一次你觉得最成功的撮合」，Q24 为「再说一次没撮合成的事」，Q30 为「请回忆最近一次会员没有续约」，Q18 为「请回忆最近一次会员投诉」。
3. 机器可读证据：`docs/checks/ac-states.log` 的 AC2 两行——关键事件题数量 4 题；四类经历全覆盖一行逐类给出题号 `成功撮合=Q23；撮合失败=Q24；会员流失=Q30；投诉=Q18`。
4. 复跑：`python -m pytest tests -k ac2`，5 passed（1 条数量用例 + 4 条按经历类型参数化的用例）。

### AC3 · 至少 5 道量化题，均给出区间选项

1. 在 `guide/interview-guide.md` 检索「**区间选项**」，命中 9 处，分别对应 Q02、Q03、Q08、Q10、Q12、Q17、Q25、Q26、Q32。
2. 每处都是 5 段区间（A–E），例如 Q02 为 `A. 5 家及以下` 到 `E. 30 家以上`。
3. 机器可读证据：`docs/checks/ac-states.log` 的 AC3 三行——量化题 9 题；每道量化题 ≥3 段区间一行给出 `Q02=5,Q03=5,Q08=5,Q10=5,Q12=5,Q17=5,Q25=5,Q26=5,Q32=5`，缺区间 0 题；区间选项在正文中可见 9 处。
4. 复跑：`python -m pytest tests -k ac3`，3 passed。

### AC4 · 价格相关题目只问规则与权限层级，提纲中不出现具体金额

1. 打开 `guide/interview-guide.md` 的 Q28「价格与条款调整的规则和权限层级」与 Q29「非价格手段的决策边界」，两题只问「你能自己定到哪一层」「再往上分别要谁批」「哪些情况属于必须上报」，不含任何数值。
2. 1.3 节第 4 条写明操作规则：出现具体数值时访谈员复述为「按你们的分层规则」，记录留空。
3. 机器可读证据：`docs/checks/ac-states.log` 的 AC4 四行全部 `PASS`，其中「全文金额字样扫描」实测 0 命中；`docs/checks/amount-scan.log` 只有 3 行表头、0 行数据。
4. 扫描口径：`元`、`万元`、货币符号、百分数 `%`、折扣 `折`、外币；范围覆盖提纲、材料清单、映射表与数据源四个文件。
5. 复跑：`python -m pytest tests -k ac4`，14 passed；其中 11 条参数化用例逐族证明扫描器对中文单位、英文单位、货币代码、符号、百分数、折扣都能命中，`test_ac4_amount_scanner_ignores_amount_free_text` 则断言不含金额的文本 0 命中，两者合起来证明扫描器不是恒空也不是恒真。

## 6. 反向对照（证明检查能变红）

`tests/test_guide.py` 末尾三条用例故意把数据源改坏，断言检查确实报 FAIL：

| 用例 | 注入的缺陷 | 断言 |
| --- | --- | --- |
| `test_checks_fail_when_question_total_exceeds_range` | 题目追加 10 条，总数 44 题 | AC1「题目总数落在 28–38 区间」为 False |
| `test_checks_fail_when_a_quant_question_loses_ranges` | 某量化题区间砍到 2 段 | AC3「区间选项（≥3 段）」为 False |
| `test_checks_fail_when_a_price_question_leaks_an_amount` | 价格题追问里塞入「8.5 折」 | AC4「价格题内不含任何金额字样」为 False |

这三条与其余 32 条一起跑，实测 35 passed。若把 `tools/count_checks.py` 的区间判断改成恒真，这三条会立刻变红。

## 7. 仓库结构

```
.
├─ README.md                      本文件：依赖、命令、预期输出、AC 复现、实测数字
├─ requirements.txt               pytest 版本锁
├─ pytest.ini                     测试路径与 JUnit 输出配置
├─ data/questions.json            提纲唯一数据源（34 题 / 7 部分 / 14 流程 / 12 材料）
├─ guide/
│  ├─ interview-guide.md          访谈提纲正文（交付物 1）
│  ├─ material-request-list.md    材料索取清单（交付物 2）
│  └─ process-mapping.md          题目与业务流程映射表（交付物 3）
├─ tools/
│  ├─ generate_guide.py           确定性渲染三份交付物
│  ├─ count_checks.py             19 项验收自检 + 证据落盘
│  ├─ run_all_checks.sh           一条命令复跑全部并记命令日志
│  └─ sanitize_logs.py            把证据日志里的本机路径与主机名替换为 <repo> / <host>
├─ tests/test_guide.py            35 条 pytest 用例（含 11 条金额写法参数化与 3 条反向对照）
└─ docs/checks/                   证据目录（文本，平台可直接读）
   ├─ ac-states.log               AC 状态日志，字段：AC编号 | 状态项 | 期望值 | 实测值 | 证据文件 | 结果
   ├─ ac-states.json              同一批检查的 JSON 版（供程序消费）
   ├─ amount-scan.log             金额字样扫描结果（0 数据行）
   ├─ summary.txt                 count_checks 完整输出
   ├─ count_checks-out.txt        同一输出的落盘副本
   ├─ pytest.log                  pytest 原始输出
   ├─ junit.xml                   JUnit 结果
   └─ commands.log                复跑脚本的逐条命令与退出码
```

## 8. 数据源怎么改

提纲内容全部在 `data/questions.json`：`questions[]` 每题含 `id / part / title / tags / question / purpose / process / probes`，量化题另有 `ranges[]`。
改完执行 `python tools/generate_guide.py && python tools/count_checks.py && python -m pytest tests`，三项都过才算改对；
若题数掉出 28–38、量化题少于 5 道或某量化题区间少于 3 段、关键事件四类缺一，`count_checks` 会直接报 FAIL 并以退出码 1 结束。
