# 招商顾问练习题：首次到访要点与常见异议处理

problem 3172 · 30 道练习题的题库工程。交付物是三份同源文件：`data/question-bank.json`（题库 JSON）、`data/question-bank.csv`（题库 CSV）、`docs/knowledge-coverage.md`（知识点覆盖表）。三者全部由 `tools/bank_*.py` 的题目事实源经 `tools/build_bank.py` 生成，不手工维护副本。

## 交付物一览

| 文件 | 内容 |
| --- | --- |
| `data/question-bank.json` | 题库 JSON：元信息 + 30 题，每题 8 字段 |
| `data/question-bank.csv` | 题库 CSV：表头 + 30 行，字段与 JSON 完全一致 |
| `docs/knowledge-coverage.md` | 知识点覆盖表：每个知识点被哪些题覆盖 |

题型分布：单选 8（SC-01 至 SC-08）、多选 6（MC-01 至 MC-06）、判断 4（TF-01 至 TF-04）、情景 12（SCN-01 至 SCN-12）。

情景题的 12 道里，SCN-01 至 SCN-08 是异议处理（8 道，要求不少于 6 道），每类异议两道：嫌价格高（SCN-01、SCN-02）、通勤不便（SCN-03、SCN-04）、合同期限太长（SCN-05、SCN-06）、想先短租（SCN-07、SCN-08）。其余四道覆盖首次到访需求挖掘（SCN-09）、线索分级与跟进时限（SCN-10）、官网线索处理时限（SCN-11）、报价审批与房态预留（SCN-12）。每道情景题都是 5 轮虚构对话。

## 字段约定

每题固定 8 个字段，JSON 与 CSV 同名同序：

| 字段 | 说明 |
| --- | --- |
| `question_id` | 题号，`SC-`/`MC-`/`TF-`/`SCN-` 前缀区分题型 |
| `type` | 题型：单选 / 多选 / 判断 / 情景 |
| `stem` | 题干 |
| `options` | 选项与对话，逐行数组（JSON）或同序多行单元格（CSV）。情景题以「【对话】」起头，逐轮写「第N轮 说话人：内容」，再接「【提问】」与 A–D 选项 |
| `answer` | 答案字母；多选题用半角逗号连接多个字母（如 `A,C`），其余题型单个字母 |
| `explanation` | 解析：说明为什么对，并逐项说明干扰项错在哪 |
| `knowledge_point` | 知识点编码，取值见 `tools/knowledge_points.py` |
| `difficulty` | 难度：基础 / 中等 / 较难 |

JSON 中 `options` 是字符串数组（一行一个元素，便于程序逐项渲染）；CSV 中同一列是这些行用换行符连成的多行单元格，因此该列几乎每行都带引号；题干与解析里的中文逗号、顿号不触发转义，半角逗号会触发。转义由 Python 标准库 `csv` 模块完成，`tools/validate_bank.py` 第 [8] 节用「读入后按同参数重写、与原文逐字节比对」验证转义正确。

## 依赖与运行环境

- 只依赖 Python 标准库（`json`、`csv`、`pathlib`、`re`、`unittest`、`tempfile`、`shutil`）。不装第三方包、不联网、不连数据库。
- 实测环境：Python 3.11.9 / Windows 11；代码未使用 3.11 专有语法，3.9 及以上可直接运行。
- 文件统一 UTF-8 无 BOM；CSV 行尾为 CRLF（Excel 打开不乱码、不分列错位）。

## 复现命令

在仓库根目录执行：

```
python tools/build_bank.py          # 从事实源重新生成三份交付物
python tools/build_bank.py --check  # 只校验磁盘产物是否与事实源一致
python tools/validate_bank.py       # 题库自检，末行 RESULT: PASS，退出码 0
python -m unittest discover -s tests -v   # 回归测试 9 个用例
```

预期输出：`build_bank.py` 打印 `RESULT: WRITTEN 3 files, 30 questions`；`--check` 打印 `RESULT: IN SYNC (3 files)`；`validate_bank.py` 末行 `RESULT: PASS（0 项不达标）`、退出码 0；`unittest` 末行 `OK`。真实输出见 `docs/checks/`。

## 目录

```
data/question-bank.json      题库 JSON
data/question-bank.csv       题库 CSV
docs/knowledge-coverage.md   知识点覆盖表
docs/rules-reference.md      题目引用的业务规则口径（分级、时限、审批、预留、助理边界）
docs/checks/                 自检与测试真实输出日志
tools/bank_core.py           单选 8 题
tools/bank_multi.py          多选 6 题
tools/bank_tf.py             判断 4 题
tools/bank_scn_obj1.py       情景 SCN-01 至 SCN-04（价格 / 通勤异议）
tools/bank_scn_obj2.py       情景 SCN-05 至 SCN-08（期限 / 短租异议）
tools/bank_scn_other.py      情景 SCN-09 至 SCN-12（首次到访、分级、官网时限、报价与房态）
tools/knowledge_points.py    知识点字典与四类异议映射
tools/build_bank.py          生成器（JSON / CSV / 覆盖表）
tools/validate_bank.py       自检脚本（9 组断言，末行 RESULT）
tests/test_bank.py           回归测试（正常态全绿 + 7 个篡改变红的反向对照）
```

## 数据声明

题库中的人名、企业名、企业邮箱、房号、金额、日期全部为虚构示例；邮箱域名统一为 `example.com`；不出现真实机构名、真实人名与委托方的机构名称。

## 对接点

题库本身不依赖任何外部系统。若需接入 LMS 或考试平台，导入入口即 `data/question-bank.csv`：8 列一一对应平台字段 `question_id`、`type`、`stem`、`options`、`answer`、`explanation`、`knowledge_point`、`difficulty`；`options` 列内含换行，导入时需按带引号的多行单元格解析（Excel、Numbers、Google 表格与 Python `csv` 均可正确识别）。`data/question-bank.json` 适合作为接口数据源，题目数组位于 `questions` 键。

## 已知边界

- 题库是训练材料，不含评分逻辑与判分服务；对练场景「首次到访」的四维评分由外部系统执行，本仓库只提供覆盖该维度的题目与解析口径。
- 规则口径（分级阈值、4 小时时限、审批档位）来自本项目的 SOP 摘要，写入 `docs/rules-reference.md` 供核对；真实上线若 SOP 调整，只需改事实源重跑 `build_bank.py`。
- `tools/validate_bank.py` 与 `tests/test_bank.py` 只校验结构与一致性，不判断题目内容的教学质量；内容质量由人工审阅。
