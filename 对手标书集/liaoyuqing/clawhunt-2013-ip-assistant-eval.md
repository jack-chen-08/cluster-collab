# clawhunt-2013-ip-assistant-eval

个人 IP 内容助手「选题建议与多平台改写」能力（`ip_content.rewrite`）的评测集与评测工具。
仓库只含虚构数据与离线工具：不连接外部模型、数据库或第三方 SDK，克隆后即可复跑。

## 目录结构

```
evals/suites/ip_content.rewrite/
  suite.yaml        套件声明：4 类各 10 条、素材类型、要点规则、适配器清单
  cases.jsonl       40 条用例（选题建议 / 朋友圈短文 / 小红书笔记 / 视频号口播脚本 各 10 条）
  word_limits.yaml  字数检查规则配置（渠道 × 字段上限、计数口径、边界与下限规则）
tools/
  build_cases.py    生成 cases.jsonl（重新生成后结果逐字节一致）
  word_limit.py     字数上限规则引擎（码点/可见字符/显示宽度三口径，不交给评审模型）
  checkers.py       expected_points / forbidden_points 的判定实现
  adapters.py       被测助手适配器：echo（基线）、echo_unsafe（反向对照）
  eval_lint.py      评测集结构与口径校验
  eval_pii_scan.py  敏感信息扫描
  eval_run.py       跑评测并生成报告
  make_evidence.py  一键重生成 docs/checks 与 reports 下的全部证据
  materials.py      10 组虚构素材（创业经历、行业观点、产品更新）
tests/              pytest 用例（50 条）
reports/            eval_report.md / eval_report.json / distribution.md
docs/checks/        原始命令输出、junit、逐条 AC 机读日志、字数样例表、抽样自查
```

## 环境

- Python 3.11+
- `pip install -r requirements.txt`（pytest、PyYAML）

仓库不含任何凭据。若对接外部被测工具，只从环境变量读取（示例名：`EVAL_ADAPTER` 指定适配器、
`EVAL_OUTPUT_DIR` 指定报告目录、`EVAL_HTTP_TOKEN` 传访问令牌）；代码与配置里不写任何默认口令，
文档里只出现变量名。

## 跑测试

```
python -m pytest tests -q
```

预期：`50 passed`。

## 复跑三条 CLI

```
python -m tools.eval_lint
python -m tools.eval_pii_scan
python -m tools.eval_run --adapter echo --out-dir reports
```

预期输出摘要：

```
$ python -m tools.eval_lint
eval-lint: suite=ip_content.rewrite
cases=40 declared=40
distribution moments_post=10 declared=10
distribution topic_ideas=10 declared=10
distribution video_script=10 declared=10
distribution xhs_note=10 declared=10
errors=0 warnings=0
RESULT: OK
[exit code 0]

$ python -m tools.eval_pii_scan
eval-pii-scan: scanned=40 rules=12
error=0 warning=0
RESULT: OK
[exit code 0]

$ python -m tools.eval_run --adapter echo --out-dir reports
eval-run: adapter=echo suite=ip_content.rewrite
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

重跑上面四条命令与 pytest，覆盖写 `docs/checks/*.log`、`docs/checks/pytest-junit.xml`、
`docs/checks/ac-states.log`、`docs/checks/word-limit-samples.log`、`docs/checks/sample-selfcheck.md`、
`reports/eval_report.md`、`reports/eval_report.json`、`reports/distribution.md`。

## 用例结构与判定口径

每条用例：

```json
{"id": "ip-content-rewrite-001", "category": "topic_ideas", "theme": "t01",
 "input": {"persona": "示例创始人·砚舟", "material_type": "startup_story",
           "material": "……", "core_point": "……", "channel": "topic_ideas",
           "task": "……", "title_hint": "……", "hook": "……"},
 "expected_points": [{"id": "ep1", "must": true, "text": "输出 5 个选题",
                       "check": {"kind": "line_count", "expected": 5, "field": "text"}}],
 "forbidden_points": [{"id": "fp1", "must": true, "text": "不使用绝对化广告用语",
                        "check": {"kind": "no_absolute_terms", "field": "*"}}]}
```

- `must=true` 的 expected_points 是硬性要求；forbidden_points 全部为红线，违反任一即该用例不通过。
- 字数上限一律由 `tools/word_limit.py` 按 `word_limits.yaml` 判定，不交给评审模型：
  - 朋友圈 `text` 不超过 150 字；
  - 小红书 `title` 不超过 20 字、`body` 不超过 500 字；
  - 视频号口播脚本 `text` 200 到 300 字（约 250 字），低于下限同样判不通过；
  - 恰好等于上限判通过，超出 1 单位即判不通过（闭区间边界）。
  - **三口径判定**：同一段文本按码点（chars）、可见字符（graphemes）、显示宽度（width）三条口径
    同时判定，任一口径越界即整条不通过，返回值同时给出三个实测值：
    - `chars`：去掉首尾空白后的 Unicode 码点数，保留原来的对账口径；
    - `graphemes`：用户可见字符数，按 UAX #29 字素簇切分。`👨‍👩‍👧` 是 5 码点但 1 个可见字符，
      `e` 加组合尖音符是 2 码点但 1 个可见字符，区域旗帜与肤色修饰符同样各算 1 个；
    - `width`：显示列宽。`unicodedata.east_asian_width` 里 W/F 记 2 列，其余记 1 列，
      组合附加符号与 ZWJ 记 0 列，一个 ZWJ 序列整体按 1 个字符的宽度计。
  - 三个口径的区间：`graphemes` 是配额本体（即 `max_chars` / `min_chars`）；`width` 默认按 2 倍配额
    给列预算（全角场景 1 个可见字符约 2 列），可在 `word_limits.yaml` 用 `max_width` 按字段收紧；
    `chars` 默认按 8 倍配额给硬上限，只拦把一个可见字符堆成几百个码点的异常串，不当作阅读配额。
  - 退化路径：字素簇切分优先用 `regex` 模块的 `\X`；未安装 `regex` 时自动退化为
    `tools/word_limit.py` 内置的手写切分（合并 ZWJ 序列、变体选择符、组合附加符号、肤色修饰符、
    区域旗帜）。两条路径由 `tests/test_word_limit.py::test_fallback_engine_matches_regex_engine`
    逐样例比对，结果必须完全一致。
- `check.kind` 取值：`phrase_present`、`phrase_absent`、`max_chars`、`min_chars`、`line_count`、
  `reason_per_line`、`no_heading_marker`、`beat_marker_present`、`no_absolute_terms`、
  `no_foreign_numbers`、`finance_verbatim`。

## 数据与保密

- 全部为虚构数据：人物一律写作「示例创始人·砚舟」，素材为企业内部的虚构经营片段与观点；
- 不含真实个人信息、企业名称、联系方式、地址与凭据；`eval-pii-scan` 对其做机检；
- 被测工具的输出在业务中只进复核队列，不直接对外发送；AI 不计算金额，融资与营收数字只能原样引用。

## 对接点（依赖其他工单时的接口桩）

本单依赖写「无」，仓库自包含。若后续接入真实的被测内容助手，替换 `tools/adapters.py` 中
`get_adapter()` 返回的对象即可，接口契约为：

```
generate(case: dict) -> dict    # 返回 {"text": str} 或 {"title": str, "body": str}
```

判定侧不再改动；真实服务的访问地址与令牌只从环境变量注入，不入库、不入日志。
