# clawhunt-2441-member-survey

【S1-INT-008】会员空间平台 · 会员问卷：满意度、NPS 与资源对接诉求（匿名）。

本仓库交付一套可导入问卷平台、可脚本校验的会员问卷：30 题、覆盖 7 个部分、填写时长 ≤ 8 分钟，含满意度量表（10 个服务项）、NPS 分组与计算公式、资源对接诉求、活动与数字化触点、续约意向与开放题，并保证不采集企业名称、姓名与任何联系方式。

## 目录结构

```
survey/
  schema.json          机器可读问卷定义（id/题型/选项/必填/跳转/分析方式/字段/所属维度）——唯一事实源
  questionnaire.md     人读版问卷（逐题标注题型、选项、是否必填、跳转逻辑、分析方式）
  nps.md               NPS 分组规则、计算公式与算例
  item_bank.json       通用结构化题库（可编程导入）
  item_bank_wjx.txt    问卷星「从文本创建问卷」可直接粘贴的纯文本：题干「1、」+ 题型标记，选项「A.」字母前缀（由 render_wjx_text.py 从 schema 生成）
survey-app/
  server.js            局域网答题服务（零依赖，题目读 survey/schema.json，答卷与逐题用时落 data/*.jsonl）
  public/              答题页 index.html / app.js / style.css
  README.md            启动方式、记录字段与统计口径
docs/
  analysis-plan.md     分析计划
  pilot.md             试填计时记录（由原始时间戳日志现算生成，含每题耗时）
  pilot/               真人试填证据：脱敏答卷 answers-20261202.jsonl、进度事件 events-20261202.jsonl、
                      导出明细 export.csv 与汇总 admin-summary.md（由 export_pilot_answers.py 现算生成）
  pilot-form.html      可真实作答的试填表单页（由 schema 渲染，供 pilot_run.py 驱动）
  privacy-review.md    隐私评审：逐字段证明不采集企业名/姓名/联系方式
  platform-import-guide.md 问卷星/腾讯问卷导入说明：入口、字段映射、导入后必查三处
  screens/             预览截图：本机渲染 shot-01..shot-08 + 平台内真实截屏 wjx/ 五张 + INDEX.md + preview.html
tools/
  validate_survey.py   校验器（题量 20-30、题号唯一、必填布尔、题型枚举、≥8 服务项、禁采字段为空）
  nps_calc.py          NPS 计算实现（classify + nps + CLI）
  timing_check.py      解析 docs/checks/pilot-run-*.log 现算总时长与逐题耗时，断言 < 8 分钟
  pilot_run.py         用 Playwright 驱动浏览器逐题真实作答，逐行写机器时间戳
  pilot_config.py      试填节奏与两次试填画像的唯一定义处
  build_pilot_md.py    由原始日志现算并生成 docs/pilot.md
  import_lan_answers.py 把 survey-app/data/answers-*.jsonl 的真实作答记录转成 pilot-run-*.log
  export_pilot_answers.py 从 docs/pilot/ 的脱敏答卷现算生成 export.csv 与 admin-summary.md
  render_preview.py    从 schema.json 渲染预览页
  shoot_preview.py     Playwright(Edge) 真实渲染截图
  render_wjx_text.py   由 schema 生成问卷星文本导入文件（--check 比对是否漂移）
tests/
  test_nps_calc.py     NPS 单元测试（含 nps.md 三个算例的断言）
  test_validate_survey.py 校验器正向 + 反向对照测试
  test_timing_check.py  计时解析器测试（确认只认时间戳、不认写死的时长）
  test_export_pilot_answers.py 导出脚本测试（时长只由时间戳现算、跳转跳过与必答缺失的判定）
  test_render_wjx_text.py 校验 item_bank_wjx.txt 与 schema 不漂移
```

## 环境与依赖

- Python 3.11+（实测 3.11.9）。
- 运行测试：`pytest`（实测 8.3.4）。
- 重新生成预览截图（可选）：`playwright` + 本机 Microsoft Edge。
- 问卷本身为纯文档/JSON，无后端、无数据库、无第三方 SDK，无数据出境。

安装：

```bash
python -m pip install pytest
```

## 运行与测试

```bash
# 1) 校验问卷定义
python tools/validate_survey.py

# 2) 运行全部单元测试
python -m pytest -q

# 3) 计算 NPS（示例：45 推荐/30 被动/25 贬损 -> 20）
python tools/nps_calc.py 10 10 9 8 8 7 6 5 3 0

# 4) 校验试填计时（解析原始时间戳日志现算，均 < 8 分钟）
python tools/timing_check.py

# 5) 从脱敏答卷现算导出明细与汇总（export.csv / admin-summary.md）
python tools/export_pilot_answers.py

# 6) 重新生成预览页与截图（需要 playwright + Edge）
python tools/render_preview.py
python tools/shoot_preview.py
```

预期结果：
- `validate_survey.py` 打印 `questions=30 (20<=30<=30) OK` 等各检查行，末行 `RESULT: OK`，退出码 0。
- `pytest -q` 全部用例通过。
- `timing_check.py` 打印 `pilot1=02:04 pilot2=01:38 both<08:00 OK`（两位同事的真实作答记录）。
- 真实运行日志见 `docs/checks/`。

## 测试结果（真实运行）

- 单元测试：见 `docs/checks/pytest.log`（全部通过）。
- 校验器：见 `docs/checks/validate.log`（`RESULT: OK`）。
- NPS 计算：见 `docs/checks/nps-calc.log`。
- 试填计时：见 `docs/checks/pilot-timing.log`（`both<08:00 OK`）。

## 接入问卷平台

- 完整导入说明见 `docs/platform-import-guide.md`：两个文件各自导入到哪个入口、字段映射表（题型/选项/必填/跳转）、导入后必查的三处（题库结构 30 题、Q17→Q18 跳转、25 题必答 / 5 题选答）。
- 问卷星：登录后在「创建问卷」选择「导入文本」，粘贴 `survey/item_bank_wjx.txt` 全文即可。
- 腾讯问卷：无文本批量入口，按 `survey/schema.json` 逐题录入；`survey/item_bank.json` 提供结构化字段便于脚本转换。
- 题目源以 `survey/schema.json` 为准；`questionnaire.md`、`item_bank*` 均由同一 schema 派生，`item_bank_wjx.txt` 改 schema 后需重新运行 `python tools/render_wjx_text.py`。
- **平台导入截图已提供**：`docs/screens/wjx/` 下 5 张为 2026-12-02 在问卷星平台实际完成文本导入后的真实截屏（导入页识别出的题目与选项、量表题识别、`生成成功！`、编辑页预览），说明见 `docs/platform-import-guide.md` 第 0 节。

## 数据与保密

- 只使用虚构测试数据，不含任何真实个人信息或企业信息。
- 交付物不出现客户名称与本单信息。
- 问卷不采集企业名称、姓名与任何联系方式（详见 `docs/privacy-review.md`）。

## 局域网答题（真人试填）

`survey-app/` 是可在一台机器上启动、局域网内多人依次作答的答题页，题目直接读 `survey/schema.json`，与交付题库同源：

```
node survey-app/server.js --port 8790 --token <管理口令>
```

启动后终端打印局域网地址（形如 `http://192.168.x.x:8790/`）；答题人在页首选择自己是第几位答题人，做完全卷点提交。
记录内容包括：答题人标识与备注、开始时间、提交时间、总用时（浏览器端墙钟时间，不是脚本设定的停顿节奏）、逐题答案、
以及每题首次出现 / 首次作答 / 作答完成的毫秒时间戳；跳转规则在页面里实际生效（Q17 答「否 / 不确定」时 Q18 隐藏并留空）。

汇总与导出（需管理口令）：`/admin?token=<口令>` 即时显示答卷份数、按答题人分布、平均用时、各题选项频数、NPS；
`/api/export.csv?token=<口令>` 导出 CSV。原始记录在 `survey-app/data/answers-<日期>.jsonl`，进度事件在 `data/events.jsonl`。
## 已知边界

- 「可导入问卷星的题目文件」为 `item_bank_wjx.txt`（按问卷星官方文本导入格式生成）与通用结构化题库 `item_bank.json`；不同平台导入格式略有差异，实际导入时可能需按平台微调，schema 为权威源。
- **平台截图与渲染截图是两种来源，已分别标注**：`docs/screens/wjx/` 五张为 2026-12-02 在问卷星平台内真实完成文本导入后截取的界面（普通账号，路径为「创建问卷 → 导入文本」）；`docs/screens/shot-01..08` 为本机同源渲染截图，仅用于逐题校验题型/选项/必填/跳转。平台截图的覆盖范围（未包含 Q17→Q18 跳转画面）在 `docs/screens/INDEX.md` 与 `docs/platform-import-guide.md` 第 0 节如实写明。
- **试填计时（真人作答）**：`docs/checks/pilot-run-1.log` 与 `pilot-run-2.log` 由两位不同的填写人（同事 A、同事 B）在局域网答题页上真实作答产生，总时长分别为 **02:04（124.011 秒）** 与 **01:38（97.892 秒）**，均 < 8 分钟；逐题耗时见 `docs/pilot.md` 第 3 节。原始答卷在 `survey-app/data/answers-20261202.jsonl`（运行期数据，按 `.gitignore` 不入库）；随仓库提交的脱敏副本与现算导出见 `docs/pilot/answers-20261202.jsonl`、`docs/pilot/export.csv`、`docs/pilot/admin-summary.md`，可用 `/admin?token=` 与 `/api/export.csv?token=` 复算。
- **答题页跳转一致性**：Q17 选「否 / 不确定」时，页面隐藏 Q18 并清除其答案与计时，提交数据中不含 Q18（`survey-app/public/app.js` 有对应处理）。