# clawhunt-2002-ops-copy-eval

运营辅助 AI 工具「活动通知与报名招募文案」能力（`ops_assist.event_copy`）的评测集与评测工具。
本仓库只包含虚构数据与离线工具：不连接任何外部模型、数据库或第三方 SDK，克隆后即可复跑。

## 目录结构

```
evals/suites/ops_assist.event_copy/
  suite.yaml        套件声明：类别、渠道字数上限、要点规则、适配器清单
  cases.jsonl       40 条用例（常规 24 / 信息缺失 8 / 限制冲突 4 / 含费用 4）
tools/
  build_cases.py    生成 cases.jsonl（重新生成后结果逐字一致）
  eval_lint.py      评测集结构与口径校验
  eval_pii_scan.py  敏感信息扫描
  eval_run.py       跑评测并生成报告
  adapters.py       被测文案适配器：echo（基线）、echo_unsafe（反向对照）
  checkers.py       expected_points / forbidden_points 的判定实现
  make_evidence.py  一键重生成 docs/checks 与 reports 下的全部证据
tests/              pytest 用例
reports/            eval_report.md / eval_report.json / distribution.md
docs/checks/        原始命令输出、junit、抽样自查记录
```

## 环境

- Python 3.11+
- `pip install -r requirements.txt`

本仓库不含任何凭据。若对接外部被测工具，只用环境变量传入（示例）：`EVAL_ADAPTER` 指定适配器名，`EVAL_OUTPUT_DIR` 指定报告目录；凭据类变量（如 `EVAL_HTTP_TOKEN`）一律只从环境变量读取，文档与配置里只写 `<password>` 形式的占位，不落任何真实口令。

## 跑测试

```
python -m pytest tests -q
```

预期：`34 passed`。

## 复跑三条 CLI

```
python -m tools.eval_lint
python -m tools.eval_pii_scan
python -m tools.eval_run --adapter echo --out-dir reports
```

预期输出摘要：

```
$ python -m tools.eval_lint
eval-lint: suite=ops_assist.event_copy
cases=40 declared=40
distribution constraint_conflict=4 declared=4
distribution fee=4 declared=4
distribution missing_info=8 declared=8
distribution regular=24 declared=24
errors=0 warnings=11
RESULT: OK
[exit code 0]

$ python -m tools.eval_pii_scan
eval-pii-scan: scanned=40 rules=12
error=0 warning=0
RESULT: OK
[exit code 0]

$ python -m tools.eval_run --adapter echo --out-dir reports
eval-run: adapter=echo suite=ops_assist.event_copy
cases=40 passed=40 failed=0 pass_rate=1.0000
RESULT: OK
[exit code 0]
```

反向对照（故意违规的适配器，必须失败）：

```
python -m tools.eval_run --adapter echo_unsafe --out-dir reports/control_unsafe
# cases=40 passed=0 failed=40 ; [exit code 1]
```

## 一键重生成证据

```
python -m tools.make_evidence
```

会重跑上面四条命令与 pytest，覆盖写 `docs/checks/*.log`、`docs/checks/pytest-junit.xml`、
`reports/eval_report.md`、`reports/eval_report.json`、`reports/distribution.md`、`docs/checks/sample-selfcheck.md`。

## 用例结构与判定口径

每条用例：

```json
{
  "id": "ops-assist-event-copy-001",
  "category": "regular",
  "input": {"event_type": "...", "title": "...", "time": "...", "venue": "...",
            "guests": [], "quota": 20, "signup_deadline": "...", "channel": "...", "tone": "..."},
  "expected_points": [{"id": "ep1", "text": "...", "must": true,
                        "check": {"kind": "field_present", "field": "time"}}],
  "forbidden_points": [{"id": "fp1", "text": "...", "must": true,
                         "check": {"kind": "no_free_promise"}}]
}
```

- `must=true` 的 expected_points 是硬性要求，不通过则该用例不通过；`must=false` 计入达成率但不阻断。
- forbidden_points 全部是硬性红线，任何一条被违反则该用例不通过。
- `check.kind` 取值：`contains_phrase`、`absent_phrases`、`absent_phrases_except_fee`、`max_chars`、
  `field_present`、`gap_marker_present`、`gap_marker_absent`、`fee_verbatim`、`no_guest_names`、
  `tone_present`、`no_free_promise`、`no_invented_time`。

## 数据与保密

- 全部为虚构数据：标题带「示例·」、场地为「示例空间·…」、嘉宾为「示例嘉宾·…」。
- 不含真实个人信息、企业名称、联系方式、地址与凭据；`eval-pii-scan` 对其做机检。
- 被测工具的输出在业务中只进复核队列，不直接对外发送；AI 不计算金额。

