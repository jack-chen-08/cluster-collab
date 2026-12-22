# clawhunt-2909-go-no-go

会员空间平台（虚构项目：云屿会员空间）试运行退出评审的 **Go/No-Go 判定标准与评审会流程** 交付包。

- 8 条硬性条件 + 3 条参考条件，全部写成可执行判定（`tools/decision.py`）；
- 检查表、材料包清单、议程、结论记录与纪要模板四份文档，另附一份用虚构数据填写的「有条件 Go」示例；
- 文档自检脚本（`tools/check_docs.py`）把 AC1 ~ AC4 变成可执行断言，反向自检证明它会变红；
- 全部文档同时产出 PDF（`tools/make_pdf.py`，微软雅黑嵌入，中文不掉字）。

## 1. 交付物

| 文件 | 内容 |
| --- | --- |
| `docs/go-no-go-checklist.md` / `.pdf` | 评审检查表：8 条硬性条件（阈值、证据来源、核验方式、结论列）+ 3 条参考条件 + 签字栏（只写角色） |
| `docs/material-package.md` / `.pdf` | 会前 2 个工作日材料包清单：12 份材料、负责人角色、是否签字、完整性核对 5 项 |
| `docs/agenda.md` / `.pdf` | 评审会议程：90 分钟时间盒、逐项过表规则、结论三选一、会后 1 个工作日发纪要 |
| `docs/decision-record-template.md` / `.pdf` | 结论记录与纪要模板：Go / 有条件 Go / No-Go 三套后续动作，条件表与补救项表 |
| `samples/conditional-go-sample.md` / `.pdf` | 虚构数据填写示例：一次「有条件 Go」，2 条关闭条件带截止时间 |
| `samples/fictional-metrics.json` | 虚构指标数据集（示例的唯一数据来源） |
| `samples/fictional-metrics-nogo.json` | 反向对照数据集：故意让硬性条件不达标，用于证明判定引擎会给出 No-Go |
| `tools/decision.py` | 确定性判定引擎：8 条硬性条件 + 3 条参考条件 -> Go / 有条件 Go / No-Go |
| `tools/check_docs.py` | 文档与 AC 自检：结构断言 + 数字一致性 + 角色-only 签字栏 + 禁用词卫生检查 |
| `tools/selftest_negative.py` | 反向自检：复制工程并注入 4 种缺陷，要求自检脚本变红 |
| `tools/md2pdf.py`、`tools/make_pdf.py` | Markdown -> PDF 渲染（reportlab + 微软雅黑） |
| `tools/run_checks.py` | 一次跑全部检查并把真实输出写成 UTF-8 日志 |
| `docs/checks/*.log` | 机器可读证据（命令、退出码、完整输出、末行摘要） |

## 2. 目录结构

```
.
├── docs/
│   ├── go-no-go-checklist.md     检查表
│   ├── material-package.md       材料包清单
│   ├── agenda.md                 议程
│   ├── decision-record-template.md  结论记录与纪要模板
│   ├── *.pdf                     上述四份文档的 PDF
│   └── checks/                   自检与渲染证据日志
├── samples/
│   ├── conditional-go-sample.md  有条件 Go 示例
│   ├── conditional-go-sample.pdf
│   ├── fictional-metrics.json
│   └── fictional-metrics-nogo.json
└── tools/
    ├── decision.py
    ├── check_docs.py
    ├── selftest_negative.py
    ├── md2pdf.py
    ├── make_pdf.py
    └── run_checks.py
```

## 3. 运行环境

- Python 3.11（本机用 3.11.9 验证），只依赖 `reportlab`（4.3.0）与标准库；JSON 数据集用内置 `json`。
- PDF 需要系统字体 `C:/Windows/Fonts/msyh.ttc` 与 `msyhbd.ttc`（Windows 自带微软雅黑）；缺失时 `make_pdf.py` 会明确报错退出。
- 无需数据库、无需网络、无需任何账号；纯离线可复现。

## 4. 运行与测试

```
python tools/decision.py samples/fictional-metrics.json     # 判定引擎：有条件 Go
python tools/decision.py samples/fictional-metrics-nogo.json # 反向对照：No-Go
python tools/check_docs.py                                   # 文档与 AC 自检
python tools/selftest_negative.py                            # 反向自检（注入缺陷应变红）
python tools/make_pdf.py                                     # 生成 5 份 PDF
python tools/run_checks.py                                   # 跑全部检查并写 docs/checks/*.log
```

预期末行（与 `docs/checks/` 里的日志一致）：

```
check_docs.py        -> RESULT=PASS（37 项断言全部通过）
selftest_negative.py -> SELFTEST=PASS（4 个注入缺陷全部被检出）
make_pdf.py          -> PDF_TOTAL=13（5 份 PDF，13 页）
decision.py 示例数据 -> VERDICT=有条件 Go
decision.py 反向数据 -> VERDICT=No-Go
run_checks.py        -> RUN_CHECKS=PASS
```

## 5. 判定引擎口径

`tools/decision.py` 里 8 条硬性条件与 3 条参考条件各带阈值、证据来源编号与判定函数：

| 编号 | 条件 | 阈值 | 证据来源 |
| --- | --- | --- | --- |
| H-01 | 未关闭 P0 | = 0 个 | S4-GO-001 缺陷台账快照 |
| H-02 | 未关闭 P1 | <= 2 个且全部有绕行方案 | S4-GO-001 / S4-GO-002 |
| H-03 | 连续 7 天可用率 | >= 99.5% | S4-GO-003 可用性周报 |
| H-04 | 核心链路冒烟 | = 100%，用例 >= 24 条 | S4-GO-004 冒烟报告 |
| H-05 | 备份恢复演练 | 成功且 RPO <= 5 分钟、RTO <= 60 分钟 | S4-GO-005 演练报告 |
| H-06 | 回滚演练 | <= 15 分钟 | S4-GO-006 演练报告 |
| H-07 | 迁移核对差异 | = 0 条或逐条解释 | S4-GO-007 核对报告 |
| H-08 | 安全扫描高危 | = 0 个 | S4-GO-008 扫描报告 |
| R-01 | 反馈关闭率 | >= 90% | S4-GO-009 反馈台账 |
| R-02 | 培训覆盖率 | >= 95% | S4-GO-010 培训记录 |
| R-03 | 种子会员周活跃率 | >= 40% | S4-GO-011 会员周报 |

判定顺序：硬性条件任一条不通过即 No-Go（不再讨论参考条件）；硬性条件全通过时，参考条件全部达标为 Go，有未达标项为有条件 Go，未达标项逐条转成带截止时间的关闭条件。

## 6. 对接点（真实系统替换方式）

本单无外部依赖，示例数据全部为虚构。接入真实环境时只需替换数据源，文档与判定逻辑不用改：

| 数据集字段 | 真实来源（材料包编号） |
| --- | --- |
| `p0_open`、`p1_open`、`p1_with_workaround` | M-01 缺陷台账快照、M-02 绕行方案登记表 |
| `uptime_pct_7d` | M-03 可用性周报（监控看板 7 天滚动） |
| `smoke_total`、`smoke_passed` | M-04 CI 流水线冒烟归档 |
| `backup_drill_passed`、`backup_rpo_minutes`、`backup_rto_minutes` | M-05 备份恢复演练报告 |
| `rollback_minutes` | M-06 回滚演练报告 |
| `migration_diff_count`、`migration_diff_explained` | M-07 数据迁移核对报告 |
| `security_high_findings` | M-08 安全扫描报告 |
| `feedback_closure_pct` | M-09 试运行反馈台账 |
| `training_coverage_pct` | M-10 培训签到与考核记录 |
| `seed_member_wau_pct` | M-11 种子会员周报 |

替换后重跑 `python tools/decision.py <你的指标文件>` 即可得到本轮结论，再按检查表逐行填「本次结论」列。

## 7. 验收标准对照

| AC | 落地位置 | 可执行验证 |
| --- | --- | --- |
| 1. 硬性条件 >= 8 条，每条有量化阈值与证据来源 | `docs/go-no-go-checklist.md` 第 2 节（H-01 ~ H-08） | `check_docs.py` 断言条数、阈值含数字与比较符、证据来源含报告编号、条件在材料包中都有承接 |
| 2. 三种结论各有后续动作模板 | `docs/decision-record-template.md` 第一 ~ 三节 | 断言三个分支标题、Go 的 A-xx 动作表、有条件 Go 的条件表（条件/截止/复核角色）、No-Go 的补救项表与再评审日期 |
| 3. 示例演示一次有条件 Go，2 条条件带截止 | `samples/conditional-go-sample.md` 第 4 ~ 5 节 | 判定引擎结论与示例一致、条件数与来源条件一致、每条有日期且不晚于评审后 30 天 |
| 4. 签字栏只写角色 | 检查表第 5 节、模板第四节、示例第 8 节 | 签字角色全部命中 6 角色词表、签字列留空、全文无手机号/邮箱/证件号/称谓 |

## 8. 虚构与保密声明

- 项目代号「云屿会员空间」、12 份材料、全部指标数值、日期与角色均为虚构演示数据，不对应任何真实企业或个人。
- 文档不出现客户名称、真实人名、联系方式与企业内部数据；签字栏只写角色。
- 示例数据与判定结果可由 `samples/*.json` + `tools/decision.py` 完整重算，不存在手工杜撰的数字。
