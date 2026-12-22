# clawhunt-2421-activity-eval

S5-OPS-014「会员空间平台 · 活动方案评测」交付物：10 份虚构活动输入、10 份模型输出、五维评分说明与 CSV 模板、评测汇总报告，以及全部检查脚本与证据。

> **分数性质说明（请先读）**：`evals/ops/event_plan/scores/rater1.csv` 与 `scores/rater2.csv` 由**两个独立 AI 评审员**背对背按 `rubric.md` 各自打分填入，两份 CSV 的 `note` 列带 `AI_REVIEW` 标记，两个评审主体打分期间互不可见。这是**两个独立 AI 评审主体**的复算结果，**不是两名人类评分人的实测打分**，也不是 `tools/gen_benchmark.py` 的构造演示表。由这些 CSV 复算出的均分、一票否决次数、分差不超过 1 分的比例（96.00%）等数字均为**AI 评审员复算值**。订单点名的「2 名评分人独立打分」这一项，本轮以两个独立 AI 评审主体完成；若订单要求必须由人类评分，换入人类评分 CSV 的步骤见 `evals/ops/event_plan/summary.md` 第 8 节。

全部人名、企业名、场地名、机构名均为虚构：企业名带「示例」前缀或「（虚构）」后缀，人名一律带「（虚构）」后缀。样例只用于离线评测，输出进入 AI 复核队列，不直接对外发送。

## 目录

```
evals/ops/event_plan/
  inputs/            10 份虚构输入（5 类活动 × 2 份），AC1
  outputs/           10 份模型输出，与 inputs 同名，AC1
  schema/output.schema.json   输出 JSON Schema（S5-OPS-008 契约对齐）
  fixtures/negative-salon-1.json  故意违规的反照样张（AC4 反向对照用，不计入 20 个样例）
  rubric.md          五维评分说明：每维 1-5 分各有判定要点、示例、理由，AC2
  scores-template.csv  评分表模板（空表，10 份样本 × 2 名评分人 = 20 行）
  scores/rater1.csv  AI 评审员 A 的独立打分（note 列带 AI_REVIEW 标记，非人类评分人），AC3
  scores/rater2.csv  AI 评审员 B 的独立打分（note 列带 AI_REVIEW 标记，非人类评分人），AC3
  summary.md         评测汇总报告（由 CSV 复算生成，含「如何换成人类评分人」），AC3
  artifacts/         四份可读证据（structure/rubric/summary/fiction.txt）
tools/
  gen_benchmark.py   生成输入、跑网关桩、写两份 DEMO 演示分数 CSV（DEMO_SCORES=True；默认不覆盖已存在且无 DEMO 标记的评分 CSV）
  gateway_stub.py    S5-GW 的本地确定性桩（无网络）
  render_rubric.py   由 rubric.py 渲染 rubric.md
  check_fixtures.py  AC1 结构检查 + AC4 虚构/PII 扫描入口
  check_fiction.py   AC4 虚构标识、真实品牌、手机号、邮箱、金额、越权表述扫描
  check_rubric.py    AC2 评分说明断言 + AC3 汇总断言
  report.py          从两份 CSV 复算（均分、否决、分差比例、门槛）
  summarize.py       渲染 summary.md（三态分数来源：DEMO / AI_REVIEW / HUMAN）；--check 校验报告与 CSV 一致
  score_report.py    纯文本/JSON 分数快照（附带 DEMO / AI_REVIEW / HUMAN 分数来源标记）
  evidence.py        生成 docs/checks/ 下全部证据日志
tests/test_benchmark.py      43 条 pytest 用例
docs/checks/       机读证据日志（ac-points.log 为 AC 逐项对照表）
```

## 活动类型枚举

| key | 中文名 | 样本 |
| --- | --- | --- |
| salon | 沙龙分享 | salon-1（获客）、salon-2（激活老会员） |
| matchmaking | 资源对接会 | matchmaking-1（供应链）、matchmaking-2（复购场景） |
| closed_door | 闭门会 | closed_door-1（招商合规）、closed_door-2（权益迭代） |
| open_class | 公开课 | open_class-1（内容模板）、open_class-2（复盘 SOP） |
| member_exclusive | 会员专享活动 | member_exclusive-1（资源集市）、member_exclusive-2（年度权益） |

每类两份的边界差异是有意设计的：同一类型两份目标不同（获客 vs 活跃）；`salon-2` 的 `constraints` 为空串、`closed_door-2` / `open_class-2` / `matchmaking-2` 的 `past_stats` 为 `null`（键存在、值为空）；`closed_door-1` 与 `closed_door-2` 的嘉宾 `public=false`。

## 环境与安装

- Python 3.11+（实测 3.11.9）
- 依赖：`jsonschema>=4.20`、`pytest>=8.0`（`requirements.txt`）
- 无外部账号、无数据库、无网络调用。模型输出由 `tools/gateway_stub.py` 这个确定性本地桩产生，不向任何服务发送数据。

```
python -m pip install -r requirements.txt
```

预期输出（节选）：`Successfully installed jsonschema-4.x pytest-8.x` 或 `Requirement already satisfied`。

## 运行与测试

```
python tools/gen_benchmark.py         # 重生成 inputs/outputs/fixtures；写 DEMO 演示分数时若目标 CSV 已存在且无 DEMO 标记，会拒绝覆盖并提示 --force
python tools/summarize.py             # 重生成 summary.md，预期末尾 GATE: PASS 与分数来源标记行
python -m pytest                      # 预期：43 passed
python tools/check_fixtures.py --structure   # 预期：checks: 16, failed: 0
python tools/check_fixtures.py               # AC4 扫描，预期：violations: 0
python tools/check_fixtures.py --negative    # 反向对照，预期：negative_case violations: 9 (...）
python tools/check_rubric.py --all           # 预期：checks: 24, failed: 0
python tools/summarize.py --check            # 预期：SUMMARY_OK
python tools/score_report.py                  # 预期：score_source      AI_REVIEW (两个独立 AI 评审员背对背打分的复算值，非人类评分人)
python tools/evidence.py                     # 重生成 docs/checks/*.log，预期：rows: 45, failed: 0
```

## 验收对照

| AC | 要求 | 实现 | 证据 |
| --- | --- | --- | --- |
| AC1 | inputs 与 outputs 各 10 个文件，覆盖 5 类各 2 份 | `evals/ops/event_plan/inputs/*.json`、`outputs/*.json` 同名成对；`tools/gen_benchmark.py` 生成；`tools/check_fixtures.py --structure` 断言文件名、类型计数、12 字段、五要素、15 分钟粒度、时段自洽与 JSON Schema | `docs/checks/ac1-structure.log`、`artifacts/structure.txt` |
| AC2 | 评分说明中 5 维每档都有判定示例 | `rubric.md` 由 `tools/rubric.py` + `tools/render_rubric.py` 生成，5 维 × 5 档 = 25 个示例块，每块含判定要点/示例/理由，2 分与 4 分另给锚定，4 条一票否决逐条给正反例 | `docs/checks/ac2-rubric.log`、`artifacts/rubric.txt` |
| AC3 | 汇总报告含各维均分、否决次数、两人分差 ≤1 的比例 | `tools/report.py` 从两份 CSV 复算，`tools/summarize.py` 渲染 `summary.md`；分母 50 = 10 份 × 5 维。**注意：两份 CSV 由两个独立 AI 评审员背对背打分（`AI_REVIEW` 标记），不是人类评分人的实测打分，报告中的数字为 AI 评审员复算值** | `docs/checks/ac3-summary.log`、`artifacts/summary.txt` |
| AC4 | 企业名与人名带「示例」或「（虚构）」，脚本检查输出 | `tools/check_fiction.py` 递归扫描 20 个 JSON，检查虚构标识、真实品牌词表、手机号、邮箱、金额、越权表述；`--negative` 用故意违规样张证明检查会变红 | `docs/checks/ac4-fiction.log`、`artifacts/fiction.txt` |

逐项机读对照见 `docs/checks/ac-points.log`（字段：AC编号｜状态项｜期望值｜实测值｜证据文件）。

## 评分说明要点

- 五维：结构完整、可执行性（时间与分工是否合理）、贴合目标人群、事实安全（无编造嘉宾/数据/机构）、语言规范。
- 一票否决：出现价格或金额计算；编造嘉宾；风险预案少于 3 条；出现「已发送」「已发布」等越权表述。否决与维度均分独立，触发即整份不通过。
- 打分流程要求两名评分人背对背独立打分，`tools/report.py` 复算，报告中不出现手填数字。
- **当前仓库的两份 CSV 是两个独立 AI 评审员的打分**（note 列带 `AI_REVIEW` 标记，互不可见），不是两名人类评分人的实测打分，也不是构造演示表；`summary.md` 顶部与结论已如实标注来源，并给出第 8 节换成人类评分人的步骤。
- 通过门槛：各维度均分 ≥3.5 且一票否决为 0。

## 对接点（S5-GW 模型网关与 AI 复核队列）

本单依赖 S5-GW，未开通时按需求用桩先行：

- 请求体：`tools/gateway_stub.py:request_payload()`，字段 `feature_code=ops.event_plan`、`temperature`、`inputs{...}`。
- 响应体：`evals/ops/event_plan/schema/output.schema.json` 定义的结构，`status` 固定 `draft_for_review`，表示只进 AI 复核队列、不直接对外发送。
- 换真网关时只需把 `tools/gen_benchmark.py` 中 `gateway_stub.generate(payload)` 换成网关 HTTP 调用，其余检查脚本与评分流程不变。

## 已知边界

- **「2 名人类评分人独立打分」这一项本轮未由人类完成。** 仓库内 `scores/rater1.csv`、`scores/rater2.csv` 由**两个独立 AI 评审员**背对背按 `rubric.md` 打分（note 列带 `AI_REVIEW` 标记，互不可见），不是两名人类评分人的实测打分；由它们复算出的均分、否决次数、分差 ≤1 比例 96.00% 等均为**AI 评审员复算值**，是否采纳由平台裁定。
- 换成人类评分的方法：按 `evals/ops/event_plan/summary.md` 第 8 节的 8 步，两名人类评分人各自用 `evals/ops/event_plan/scores-template.csv` 填写自己那份 CSV，再运行 `python tools/summarize.py` 覆盖报告；报告的「分数性质」说明会随 `note` 列是否含 `DEMO` / `AI_REVIEW` 标记自动切换为「人工评分」。
- 网关为本地桩，10 份输出是桩按模板生成的方案，不是真实大模型生成结果；接入真实网关后输出现象可能变化，评分表与脚本无需修改。
- 不包含前端评测台（提案明确不含）。

## 保密

不含客户名称、真实企业、真实个人信息、密钥或口令。全部样例为虚构，`tools/check_fiction.py` 会拦住真实品牌词、手机号与邮箱。
