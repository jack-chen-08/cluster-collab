# clawhunt-2459-activity-sop-workshop

第二场 SOP 萃取工作坊（主题：活动与社群运营）的引导材料包。本仓库是**文档类交付**：
工作坊议程、引导师逐段话术与提问卡、3 份分组任务单、A0 活动时间轴空白画布 PDF、例外场景提示卡、物料清单、线上备选方案，用 Markdown + PDF 交付。不含服务端代码，不需要数据库或外部服务。

所有示例企业与人物均为虚构，仅用于演练，不含任何真实客户或个人资料。

## 目录结构

```
clawhunt-2459-activity-sop-workshop/
  README.md
  requirements.txt
  docs/
    agenda.md                 工作坊议程（精确到分钟）
    agenda.json               议程机读数据（含每段 minutes 与 questions）
    facilitator-script.md     逐段话术 + 提问卡（每段 >=3 问）
    group-tasks/
      01-sop-1.md             活动立项与审批 任务单
      02-sop-2.md             报名审核与现场签到 任务单
      03-sop-3.md             活动复盘与内容沉淀 任务单
    exception-cards.md        例外场景提示卡（8 张）
    materials-checklist.md    物料清单
    online-fallback.md        线上备选方案说明
    sop-card-template.md      通用 SOP 卡片格式
    checks/                   机检与反向对照的真实运行日志
  assets/
    activity-timeline-a0.pdf  A0 活动时间轴空白画布（841x1189mm）
  tools/
    content_data.py           内容数据源（单一事实来源）
    gen_docs.py               生成 docs 下文档与 agenda.json
    make_timeline_a0.py       生成 A0 PDF 画布
    check_docs.py             机检（断言落盘产物）
    mutation_check.py         反向对照（改坏必须变红）
    make_checks.py            重算证据日志
    make_ac_states.py         生成 AC 状态机读日志
```

## 环境与依赖

- Python 3.11+（实测 3.11.9）
- 依赖固定在 `requirements.txt`：reportlab（画 A0 PDF）、pymupdf（机检读取 PDF 尺寸与文本）
- 中文字体使用系统自带微软雅黑 `C:/Windows/Fonts/msyh.ttc`；`TTFont` 必须带 `subfontIndex=0` 才能正确显示中文

安装：

```
python -m pip install -r requirements.txt
```

## 运行与复现

```
# 1) 生成全部文档与 agenda.json
python tools/gen_docs.py
# 预期末行: RESULT=PASS

# 2) 生成 A0 空白画布 PDF
python tools/make_timeline_a0.py
# 预期末行: RESULT=PASS  page_size_mm=(841.0, 1189.0) weeks=7

# 3) 机检（断言议程和=210、时间轴 7 周、例外卡>=6、每段提问>=3、3 个 SOP 齐）
python tools/check_docs.py
# 预期末行: RESULT=PASS  SUMMARY checks=16 passed=16 failed=0

# 4) 反向对照（把产物改坏必须变红，还原必须变绿）
python tools/mutation_check.py
# 预期末行: RESULT=PASS  SUMMARY mutations=4 detected_red=4 restore_green=True

# 5) 一次性重算全部证据日志到 docs/checks/
python tools/make_checks.py
```

## 测试与证据口径

- 机检脚本 `tools/check_docs.py` 只读落盘产物，不依赖生成脚本的内存状态；任一断言失败即 `RESULT=FAIL`、退出码 1。
- 反向对照 `tools/mutation_check.py` 逐一把 agendas/话术/任务单/例外卡改坏，要求机检变红，证明断言不是恒真式。
- `docs/checks/` 下的 `.log` 均为真实运行输出（含 command / cwd / exit_code 与原始 stdout），`summary.json` 汇总各步退出码，`ac-states.log` 为逐条 AC 的机读状态表。

## 本单与客户系统的对接点

本单是流程文档与可打印物料，不接入客户后端。若后续要把这些材料做进知识库与 SOP 工作台，可把 `docs/agenda.json` 作为议程结构化数据源、把 `docs/group-tasks/*.md` 与 `sop-card-template.md` 作为卡片模板的初始版本导入；这些均为纯文本，无外部依赖。
