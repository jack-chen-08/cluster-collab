# 情报简报评测集（intel_brief.summary）

面向会员空间平台「情报简报」工具的事实一致性评测集。给定 3-6 篇原创虚构资讯，被测工具需为每篇输出一条不超过 100 字的摘要、来源编号和与目标会员行业的相关性说明；评分重点是摘要中的数字、日期、发布方是否与原文逐字一致，以及来源编号是否指向正确资讯。

> 本仓库全部资讯、机构、企业、金额、日期、文号均为本项目原创虚构，不对应任何真实主体，不复制任何真实新闻或政策原文。

## 一、目录结构

| 路径 | 作用 |
| --- | --- |
| `data/corpus.jsonl` | 192 篇虚构资讯（8 个行业 × 政策/新闻/融资各 8 篇，按池存放） |
| `data/cases.jsonl` | 评测用例，恰 40 条（政策 16 / 新闻 16 / 融资 8） |
| `suite.yaml` | 评测集声明：结构、分布、模型、检查与评分口径 |
| `scripts/build_dataset.py` | 由固定随机种子生成 corpus 与 cases，可复现 |
| `scripts/consistency_check.py` | 数字、日期、发布方、来源编号一致性检查（核心） |
| `scripts/eval_lint.py` | 评测集结构规范检查（eval-lint） |
| `scripts/pii_scan.py` | PII 与真实主体扫描（eval-pii-scan） |
| `scripts/stats.py` | 分布统计，生成 `docs/checks/distribution.md` |
| `scripts/eval_run.py` | 最小评测运行器，支持 `--model echo` |
| `scripts/run_all.py` | 一键复跑全部检查并生成证据日志 |
| `tests/test_consistency.py` | 一致性检查单元测试，含改动 1 个数字/日期的反向测试 |
| `docs/checks/ac-states.log` | 逐条 AC 的机器可读状态表 |
| `logs/` | 各检查的真实原始输出日志 |

## 二、运行前提

- Python 3.11 及以上（评测脚本只用标准库，无第三方依赖；读取 `suite.yaml` 时可选装 PyYAML）。
- 无需数据库、缓存、外部网络与任何账号凭据；不读取任何环境变量密钥。
- 操作系统不限（Windows / Linux / macOS 均可）。

## 三、运行与验证命令

在仓库根目录执行：

```bash
# 1) 由固定种子重建数据集（可选，仓库已提交结果）
python scripts/build_dataset.py

# 2) 结构规范检查
python scripts/eval_lint.py

# 3) PII 与真实主体扫描
python scripts/pii_scan.py

# 4) 一致性检查（参考简报自检，应 0 错误）
python scripts/consistency_check.py --cases data/cases.jsonl --selfcheck

# 5) 单元测试（含反向测试）
python tests/test_consistency.py

# 6) 分布统计
python scripts/stats.py

# 7) 用 echo mock 跑通评测并生成报告
python scripts/eval_run.py --model echo

# 8) 一键复跑以上全部并写日志到 logs/
python scripts/run_all.py
```

## 四、一致性检查如何判定

`scripts/consistency_check.py` 对每条简报项做四类比对：

1. **日期**：摘要中出现的每个日期都必须能在被引资讯原文（正文或发布日期）中找到；
2. **数字**：摘要中每个带单位的数量（万元、亿元、%、家、万套等）必须与原文完全一致；
3. **发布方**：被引资讯的发布方必须出现在摘要中，且摘要不得出现其它资讯的发布方；
4. **来源编号**：来源编号必须指向 context 中真实存在的资讯，且数量与篇数一致，不得重复；
5. **外部资讯**：摘要中不得引用被引资讯原文之外的标题或发布方。

任一不满足即输出 `(case_id, source_id, kind, message)` 形式的错误，`kind` 取值 `date / number / wenhao / publisher / cross / dup / count`。

## 五、对接真实模型

`scripts/eval_run.py` 的 `MODELS` 字典登记可用模型。接入真实模型只需：
1. 实现一个函数 `generate(case) -> [{source_id, summary, relevance}, ...]`；
2. 在 `MODELS` 中登记，例如 `MODELS["my-model"] = generate`；
3. 以 `--model my-model` 运行。报告与一致性检查逻辑无需改动。

密钥等敏感配置只从环境变量读取，不写入仓库。

## 六、测试结果

见 `docs/checks/ac-states.log` 与 `logs/`：
- `logs/eval-lint.log`：eval-lint 10 项全部 PASS；
- `logs/pii-scan.log`：0 命中；
- `logs/unit-tests.log`：6 项测试全部通过（含改动 1 个数字、1 个日期的反向测试）；
- `logs/eval-run-echo.log`：40 条用例 180 条简报，40/40 用例一致性 0 错误；
- `logs/consistency-negative-number.log`、`logs/consistency-negative-date.log`：改动 1 个数字 / 1 个日期后脚本各自报出 1 条错误并指出 E2018-001/S1；
- `logs/distribution.log`：40 条，政策 16 / 新闻 16 / 融资 8。