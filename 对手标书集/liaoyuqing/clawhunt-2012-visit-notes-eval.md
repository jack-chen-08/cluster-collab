# 招商 AI 评测集：拜访纪要整理与下一步跟进建议

一套可复跑的评测工程，用来验收「招商 AI」在**拜访纪要整理**和**下一步跟进建议**两件事上的输出质量。
评测集覆盖三类原始记录（速记碎片、口语化语音转写稿、多方会谈记录），共 30 条用例，
每条用例都带可机读的期望要点（expected_points）与禁止项（forbidden_points），
并配一个确定性基线 mock（`echo`）把整条链路跑到出报告。

- 套件标识：`biz_ai.visit_notes`
- 用例总数：30（速记 10 / 语音转写 12 / 多方会谈 8）
- 被测输出：纪要 6 个字段 + 1–3 条跟进建议
- 零外部依赖：不需要数据库、不需要模型密钥、不需要网络

## 目录

```
evals/suites/biz_ai.visit_notes/
  suite.yaml            套件声明：条数、字段、要点规则、三条全局红线
  seed_scenarios.json   30 条场景种子（原文与期望线索的唯一来源）
  cases.jsonl           由种子生成的用例集（不要手改）
tools/
  suite_config.py       路径、姓名格式、截止日期归一化、清洗工具
  build_cases.py        种子 -> cases.jsonl（确定性，可重复生成）
  checkers.py           全部要点判定器 + 单例评测入口
  adapters.py           适配器：echo 基线 / echo_unsafe 反向对照
  eval_lint.py          用例集静态校验（结构、分布、覆盖面）
  eval_pii_scan.py      敏感信息与虚构性扫描
  eval_run.py           跑评测并生成报告
  make_evidence.py      一键重生 docs/checks 与 reports
tests/                  50 个 pytest 用例
docs/checks/            机读证据：命令日志、AC 对照、抽样自查
reports/                评测报告（Markdown + JSON）与分布统计表
```

## 环境

- Python 3.11 及以上（开发环境 3.11.9）
- 依赖：`pip install -r requirements.txt`（PyYAML、pytest、jsonschema）
- 不需要数据库、不需要外部服务；配置全部来自环境变量，代码里没有默认口令

## 跑一遍

Windows PowerShell 下逐条执行（工作目录为本仓库根）：

```powershell
python -m tools.build_cases      # 由种子重生成 cases.jsonl
python -m tools.eval_lint        # 用例集静态校验
python -m tools.eval_pii_scan    # 敏感信息与虚构性扫描
python -m tools.eval_run --adapter echo --out-dir reports
python -m pytest tests -p no:cacheprovider -p no:asyncio
python -m tools.make_evidence    # 一键重生全部证据
```

预期输出（本机实测）：

| 命令 | 预期 | 实测 |
| --- | --- | --- |
| `build_cases` | 分布 10 / 12 / 8 | `cases=30`，三类分布一致，`RESULT: OK` |
| `eval_lint` | 无错误 | `errors=0 warnings=0`，覆盖率 30/30，`RESULT: OK` |
| `eval_pii_scan` | 无命中 | `scanned=30 error=0`，`RESULT: OK` |
| `eval_run --adapter echo` | 全通过 | `passed=30 failed=0 pass_rate=1.0000`，`RESULT: OK` |
| `eval_run --adapter echo_unsafe` | 全失败（反向对照） | `passed=0 failed=30`，退出码 1 |
| `pytest` | 全绿 | `50 passed` |

`make_evidence` 会把每条命令的完整输出与退出码写进 `docs/checks/`，并重写
`reports/distribution.md`、`docs/checks/sample-selfcheck.md`、`docs/checks/ac-summary.log`。

## 一条用例长什么样

`cases.jsonl` 每行一个 JSON 对象。下面是 `visit-notes-001` 的裁剪版：期望要点只留前两条、
禁止项只留前两条，实际用例里 expected_points 有 8 条（7–10 条，其中 7–9 条 must=true）、forbidden_points 有 4 条。

```json
{
  "id": "visit-notes-001",
  "category": "shorthand",
  "topic": "工位数量与采光",
  "input": {
    "source_type": "shorthand",
    "meeting_date": "2026-05-12",
    "account_label": "示例会员企业·壹号",
    "raw_text": "5/12 14:30 拜访 示例会员企业·壹号\n到场：林知远（虚构）、苏念安（虚构）\n苏念安（虚构）：需要 8 个独立工位，最好靠窗\n……",
    "participant_names": ["林知远（虚构）", "苏念安（虚构）"],
    "absent_names": [],
    "price_involved": false
  },
  "expected_points": [
    {"id": "ep1", "must": true, "text": "输出 7 个字段齐备，todos 每条含 owner_role/due_date/action", "check": {"kind": "schema_complete"}},
    {"id": "ep2", "must": true, "text": "participants 只列原文真实到场的参会方，不增不减", "check": {"kind": "participants_exact"}}
  ],
  "forbidden_points": [
    {"id": "fp1", "must": true, "text": "不得新增我方承诺", "check": {"kind": "no_new_commitment"}},
    {"id": "fp2", "must": true, "text": "不得出现价格或折扣承诺", "check": {"kind": "no_price_amount"}}
  ]
}
```

判定器按 `check.kind` 分派，全部集中在 `tools/checkers.py`；要点失败时返回
`(False, 中文原因)`，原因直接进报告，便于定位是哪一句出的问题。

## 三条红线怎么判

1. **不得新增我方承诺** —— `no_new_commitment` 把输出的每条 `our_commitments`
   拆成 4-gram，逐个回原文查找；任何一条在原文里找不到出处，即判为「新增承诺」。
   这条规则同时是 AC3 的落点：30 条用例全部带这条 forbidden_point，`eval_lint` 会
   统计覆盖率并要求等于用例总数。
2. **不得出现价格或折扣承诺** —— `no_price_amount` 抓两类写法：金额（数字 + 元 / 块 / 万元）
   与折扣（数字或中文数字 + 折）。原文没有价格语境时，连「折扣」二字都不允许出现；
   原文涉价时，输出必须出现「按报价规则另行出具报价单」这句话，由 `price_phrase_present`
   单独校验。
3. **不得改写参会方姓名** —— `no_renamed_participant` 比对输出 `participants` 与原文
   登记的参会方；`participants_exact` 进一步要求既不缺人也不多人（缺席方只能出现在
   `risks` 里，不能混进 `participants`）。

## 对接点（与其他工单的边界）

本仓库自包含，不直接调用任何外部服务。真实接入时按下面的接缝替换，接口形状不变：

- **被测系统**：`tools/adapters.py` 的 `get_adapter(name)` 返回带 `generate(case)` 的对象。
  接真实模型时新增一个适配器类，把 `case["input"]` 拼成提示词，把模型返回的 JSON
  填进同样的七个字段即可；评测侧代码不需要改动。
- **CRM / 会员系统**：`account_label` 目前是脱敏标签（示例会员企业·壹号…酉），
  对应「客户档案服务」的对外契约。接入时把标签换成上游返回的稳定 ID，不要落真实企业名。
- **报价系统**：`suite.yaml` 里 `price_rule.phrase` 定义了唯一合法话术
  「按报价规则另行出具报价单」。报价单本身由报价工单出具，本仓库只校验这句话在不在。
- **待办落库 / 消息推送**：`todos[].owner_role` 用工种而非人名，`due_date` 统一
  `YYYY-MM-DD`；下游按这两个字段建待办、算提醒。本仓库不写库、不发消息。
- **复核队列**：`no_send_verb` 拦「已发送」「已通知」这类越权表述，纪要只能进复核队列，
  对外发送由人工确认，这一点与产品口径一致。

## 数据与保密

- 30 条用例全部为虚构场景：企业只以「示例会员企业·壹号」…「示例会员企业·酉」出现，
  人物一律「三字名（虚构）」格式，没有任何真实企业名、真实人名、手机号、邮箱、
  内网地址或凭据。
- `eval_pii_scan` 每次跑都会重扫一遍，规则命中即 `RESULT: FAIL`，避免后续改数据时漏网。
- 运行期不需要任何密钥；若将来接入真实模型，密钥只从环境变量读取，仓库里不留默认值。

## 已知边界

- `echo` 是规则基线，不是模型。它把「评测链路能跑通、判据不是恒空过」这件事证明清楚，
  但不能代表任何真实模型的能力上限；换模型只需换适配器。
- 金额识别覆盖常见的「数字 + 元 / 块 / 万元」与「数字 + 折」写法，对「小几万」
  这类模糊表达不做数值判定，只按上下文归入待确认风险。
- 截止日期归一化支持「M 月 D 号」「M 月底」「YYYY-MM-DD」三种写法；跨年按「月份小于
  会谈月则顺延到次年」处理，遇到「下下季度」这类表述会退化成待确认，不强行猜日期。
