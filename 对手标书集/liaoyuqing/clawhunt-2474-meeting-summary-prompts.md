# 会后总结两级提示词 · 分段摘要 + 全场汇总（ops.meeting.map / ops.meeting.reduce）

会员空间平台「运营辅助 · 会后总结」的两个提示词模板，配两份完全虚构的会议纪要样例、
可执行的输出校验脚本与复跑证据。本仓库只交付提示词与校验，不含任何真实个人或企业信息，
也不含客户名称。

## 目录

    prompts/ops/meeting_map/v1.md        分段模板（feature_code=ops.meeting.map）
    prompts/ops/meeting_reduce/v1.md     汇总模板（feature_code=ops.meeting.reduce）
    schema/map_output.schema.json        分段输出的 JSON Schema
    schema/meeting_summary.schema.json   汇总输出的 JSON Schema（$defs + $ref）
    samples/meeting-01-channel-coop/     样例一：渠道合作月度沟通会（有会议日期）
    samples/meeting-02-member-event-review/ 样例二：会员活动复盘会（会议日期缺失）
    tools/prompt_loader.py               front-matter / 变量闭环 / schema 引用校验 + 渲染
    tools/load_prompt.py                 模板加载器校验入口（验收标准 1）
    tools/jsoncheck.py                   JSON Schema 校验封装（jsonschema 优先，内置子集兜底）
    tools/validate_output.py             输出校验入口（验收标准 2/3/4）
    tools/run_checks.py                  一键复跑并生成 docs/checks/*.log
    tests/                               pytest 用例（正向 + 缺陷注入 + 双引擎对拍）
    docs/design.md                       设计说明：去重与合并规则、日期换算、冲突处理
    docs/checks/                         真实运行输出（由 run_checks.py 生成，非手写）

样例目录结构：

    samples/<slug>/transcript.md         虚构纪要原文（分段用 --- 分隔，段号 S-01…）
    samples/<slug>/meta.json             会议元信息（标题、类型、日期、参会角色）
    samples/<slug>/map/S-0N.json         该段的分段结果（对应 meeting_map 输出）
    samples/<slug>/reduce.json           全场汇总结果（对应 meeting_reduce 输出）

## 运行与测试

需要 Python 3.11+。本仓库在 Windows + CPython 3.11.9 上验证。

    python -m pip install -r requirements.txt
    python -m pytest -q                      # 46 passed
    python tools/load_prompt.py               # 验收标准 1：模板加载器校验
    python tools/validate_output.py           # 验收标准 2/3/4：样例输出校验
    python tools/run_checks.py                # 一次跑完上面全部，并写 docs/checks/*.log

预期最后一行分别是 `RESULT=PASS templates=2`、`RESULT=PASS`、`RESULT=PASS`。
`run_checks.py` 会把每个阶段的命令、退出码与原始输出写进 `docs/checks/`，
其中 `05_acceptance.log` 是脚本从 02/03/04 的真实输出里汇总出的 AC1–AC4 对照，不是手写结论。

## 验收标准对照

| 验收标准 | 落地方式 | 证据 |
| --- | --- | --- |
| 1. 2 个模板均通过加载器校验（附运行输出） | tools/prompt_loader.py 校验 front-matter 字段、路径与 feature_code 一致、变量声明与正文占位双向一致、output_schema 的 $defs/$ref 可解析，然后渲染 | docs/checks/02_loader.log |
| 2. 汇总样例中每条要点、决议、行动项都带至少 1 个 segment_id | validate_output.py 的 ac2 检查：遍历五类条目，要求 segment_ids 非空且与来源条目并集一致 | docs/checks/04_validate.log（ac2 行） |
| 3. 无会议日期的样例中相对日期保留原词并标「待确认」 | 样例二 meeting_date=null，due_raw 保留「下周」「下周二」，due_status=pending_relative，due=待确认；脚本按四态枚举逐条判定 | docs/checks/04_validate.log（ac3 行）+ samples/meeting-02-member-event-review/reduce.json |
| 4. 汇总样例中没有出现分段结果里不存在的人名代号 | ac4 检查：分别收集分段结果与汇总结果里的 S 代号集合，求差集必须为空 | docs/checks/04_validate.log（ac4 行） |

验收标准 3 另有一条人工核对记录，见下文「相对日期核对」一节。

## 设计要点（详见 docs/design.md）

- **两级流水线**：meeting_map 只处理一个分段，输出条目一律带 segment_ids（恒等于所在段）；
  meeting_reduce 只吃分段结果，不读原文，从物理上保证「不新增事实」。
- **可溯源**：汇总条目必须带 source_item_ids（形如 KP-S02-1）与 evidence_quotes（≤60 字原文），
  segment_ids 必须等于来源条目的并集，否则校验失败。
- **相对日期四态**：explicit / resolved_relative / pending_relative / pending_unspecified。
  只有「下周X」这类能换算到具体星期的相对日期，在给出会议日期时才换算；「下周」「这个月内」等一律保留原词并标「待确认」。
- **冲突成对保留**：同一事实在两段里给出不一致信息时，两条都保留并共享 conflict_group，
  不擅自择一；组内少于 2 条视为错误。
- **金额只引用**：¥ 金额逐字保留，schema 层面没有任何求和、合计字段，校验器额外扫描求和类字段名。
- **L1 草稿护栏**：draft_level=L1、direct_send_allowed=false、review.status=pending_review
  三个常量写进 schema，任何试图直接对外发送的改动都会在 schema 校验阶段失败。

## 相对日期核对（验收标准 3 的人工核对记录）

样例二 meeting_date=null，会议原文含两处相对日期：

| 条目 | 原文 | due_raw | due_status | due |
| --- | --- | --- | --- | --- |
| AC-03 | 「下周二之前把场地锁下来」 | 下周二 | pending_relative | 待确认 |
| AC-04 | 「下周把物料清单发我」 | 下周 | pending_relative | 待确认 |

两处都保留了原词、都没有换算，符合「未给会议日期不得换算」的约定。
对照样例一（会议日期 2026-11-18，周三）：「下周三」换算为 2026-11-25、「下周二」换算为 2026-11-24、
「11月30日」为 explicit 2026-11-30，而「这个月内」因为是区间而非具体某天，仍为 pending_relative。

## 对接点（依赖 S5-GW）

本仓库只产出提示词与校验器，不调用模型。接入模型网关与 AI 复核队列时：

1. 用 prompt_loader.load_template() 渲染任意分段，得到 rendered 文本发给网关；
2. 网关返回的 JSON 先过 jsoncheck.validate()（schema），再过 validate_output 的同款断言
   （把单段结果与原文一起校验）；
3. 汇总结果写库时固定 review.status=pending_review，由复核队列消费；direct_send_allowed=false 在 schema 层不可覆写。

复核队列当前用桩：review.queue=ai_review_queue 只是字段约定，未连接真实队列。

## 数据与保密

samples/ 下两份纪要与全部人名代号均为虚构，参会者只以 S1/S2… 代号出现，
不含真实个人信息、企业信息与客户名称。

## 许可

交付给委托方的定制内容，未附开源许可。
