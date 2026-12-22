# 会员空间平台 · 招商 / 空间 / 经营侧基线指标口径定义

工单 **S1-BP-024** 的交付仓库。内容是一套可直接落库、可逐格复核的指标口径定义：18 个指标、每个 14 个字段、7 组可复算算例、17 条口径易错点，外加一个对真实 Excel 做断言的校验脚本和一份纯函数参考实现。

- 指标口径表（Excel，5 个页签）：`deliverables/招商空间经营侧指标口径表.xlsx`
- 可得性与采集说明：`deliverables/可得性与采集说明.md`
- 口径易错点清单：`deliverables/口径易错点清单.md`
- 算例与复算：`deliverables/算例与复算.md`

## 1. 为什么是 18 个指标

工单点名 13 个指标，其中「应收账龄分布」按 4 个账龄段拆成 4 行、「出租率」按面积与按工位拆成 2 行，因此主表是 **18 行**（M01–M18，账龄 4 段合并为 M14–M17 一组）。工单要求「不少于 14 个指标」，18 行满足；主表同时给出 14 个字段，覆盖验收条款里写的 12 个字段（12 个是 14 个的子集，多出「英文标识」与「业务侧」两列）。

| 编号 | 指标名 | 英文标识 | 业务侧 |
| --- | --- | --- | --- |
| M01 | 新增线索数（按来源拆分） | `new_lead_count_by_source` | 招商 |
| M02 | 线索首次响应时长 | `lead_first_response_hours` | 招商 |
| M03 | 线索到参观转化率 | `lead_to_visit_conversion_rate` | 招商 |
| M04 | 参观到报价转化率 | `visit_to_quote_conversion_rate` | 招商 |
| M05 | 报价到签约转化率 | `quote_to_contract_conversion_rate` | 招商 |
| M06 | 平均成交周期 | `avg_deal_cycle_days` | 招商 |
| M07 | 报价审批时长 | `quote_approval_hours` | 招商 |
| M08 | 出租率（按面积） | `occupancy_rate_by_area` | 空间 |
| M09 | 出租率（按工位） | `occupancy_rate_by_seat` | 空间 |
| M10 | 平均空置天数 | `avg_vacancy_days` | 空间 |
| M11 | 会议室使用率（按可用时段） | `meeting_room_utilization_rate` | 空间 |
| M12 | 账单准时支付率 | `bill_on_time_payment_rate` | 经营 |
| M13 | 逾期率 | `overdue_rate` | 经营 |
| M14 | 应收账龄 0–30 天占比 | `receivable_aging_0_30_ratio` | 经营 |
| M15 | 应收账龄 31–60 天占比 | `receivable_aging_31_60_ratio` | 经营 |
| M16 | 应收账龄 61–90 天占比 | `receivable_aging_61_90_ratio` | 经营 |
| M17 | 应收账龄 90 天以上占比 | `receivable_aging_over_90_ratio` | 经营 |
| M18 | 单会员企业月均收入 | `arpu_monthly_per_member` | 经营 |

## 2. 全局口径（所有指标共用）

| 项 | 约定 |
| --- | --- |
| 时区 | `Asia/Shanghai`；跨时区数据先归一到该时区再切日 |
| 统计区间 | 左闭右开 `[start, end)`；月度 = 当月 1 日 00:00 至次月 1 日 00:00 |
| 金额 | **一律以「分」存整数**（BIGINT），全程整数运算，只在展示层 ÷100 保留 2 位小数 |
| 比率 | 保留 1 位小数（如 75.0%）；时长保留 2 位小数（如 3.75 小时、42.1 天） |
| 排除项 | 测试数据（`is_test`）、内部自用房间/工位（`usage_type='internal'`）、已作废账单（`status='void'`）三类固定排除 |
| 企业口径 | 企业级指标按 `org_id` 去重；同一企业多次动作只计 1 家 |
| 归因窗口 | 线索→参观 30 自然日、参观→报价 60 自然日、报价→签约 45 自然日；超窗不计入分子 |
| 含税 | 收入类（M18）不含税，账单类（M12/M13/M14–M17）含税 |
| 可得性 | 18 个指标统一标「上线后采集」：本次未取得系统盘点表与访谈纪要，不做「当前可得」的假设性宣称；每行附置信度与首个可得时点 |

## 3. 目录结构

```
data/metrics/        指标定义的唯一数据源（Excel 与 API 都从这里生成）
  01-acquisition.json   M01–M07 招商侧
  02-space.json         M08–M11 空间侧
  03-operation.json     M12–M18 经营侧
data/pitfalls.json   17 条口径易错点
data/examples.json   7 组可复算算例（E1–E7）
scripts/build_artifacts.py   由上面的 JSON 生成 Excel 与三份 Markdown
scripts/validate_metrics.py  对生成后的 Excel 做 20 项断言（本仓库的自检门）
app/calc.py          18 个指标的纯函数参考实现（金额全部 *_cents 整数）
app/fixtures.py      复现 E1–E7 全部数字的虚构数据
app/models.py        SQLAlchemy 2.0 模型
app/api.py           FastAPI：定义层 / 值层两个端点
sql/schema.sql       PostgreSQL 16 参考 DDL（实现单转 Alembic 迁移）
tests/               25 个用例：18 个算例断言 + 7 个 API 断言
deliverables/        Excel 与三份 Markdown 交付物
docs/checks/         校验与测试的实跑输出
```

## 4. 怎么跑

```
python scripts/build_artifacts.py     # 生成 deliverables/ 下的 Excel 与 Markdown
python scripts/validate_metrics.py    # 20 项断言，全过才退出码 0
python -m pytest -q                   # 25 个用例
uvicorn app.api:app --port 8000       # 定义层与值层端点
```

依赖：Python 3.11、openpyxl、FastAPI、SQLAlchemy 2、pytest。密钥只从环境变量读取，仓库内不含任何凭据。

## 5. 关键数字（与 Excel 逐格一致）

| 算例 | 内容 | 结果 |
| --- | --- | --- |
| E1 | ARPU：8,640,000 分 ÷ 6 家会员企业 | 1,440,000 分 = 14,400.00 元/家·月（含税对照 1,526,400 分 = 15,264.00 元） |
| E2 | 线索 42 条按 `org_id` 去重 36 家；18 家 30 日内到访 | 18 ÷ 36 = 50.0% |
| E2 | 参观记录 20 条去重 18 家，9 家出报价 | 9 ÷ 18 = 50.0%；报价 9 家签 4 家 = 44.4% |
| E2 | 成交周期 156 天 ÷ 4 单 | 39.0 天（中位数 37.5 天） |
| E3 | 出租率（按面积）4,275.0 ÷ 5,700.0 平方米 | 75.0%（分母已剔 180.0 内部自用 + 90.0 维护 + 30.0 测试） |
| E3 | 出租率（按工位）214 ÷ 276 个工位 | 77.5%（分母已剔 12 + 8 + 4 个工位） |
| E4 | 账龄 3,000,000 / 1,500,000 / 900,000 / 600,000 分 | 50.0% / 25.0% / 15.0% / 10.0%，合计 100.0% |
| E4 | 逾期率 6,000,000 ÷ 24,000,000 分 | 25.0%；准时率 9,200,000 ÷ 10,000,000 分 = 92.0% |
| E5 | 会议室 5 间 × 30 天 × 12 小时 − 20 小时闭馆 | 分母 1,780.0 小时；712.0 ÷ 1,780.0 = 40.0% |
| E6 | 空置面积·天 56,880.0 ÷ 可租面积 1,350.0 平方米 | 42.1 天（按面积加权，不是 29.0 天的算术平均） |
| E7 | 首次响应中位数 3.8 小时 / 均值 7.1 小时 / P90 15.3 小时 | 4 小时内响应 62.5%；报价审批中位数 15.0 小时、P90 31.0 小时、SLA 83.3% |

## 6. 自检结果

`scripts/validate_metrics.py` 对生成后的 Excel 逐格断言（页签、14 字段非空、标识唯一且 snake_case、转化率行含归因窗口与去重、账龄四段合计 100%、金额类含「分」与含税、E1–E7 数值复算、工作簿与 data 源一致）：

```
20 checks, 20 passed, 0 failed
metrics=18 fields=14 field_cells=252 pitfalls=17 examples=7
```

`python -m pytest -q`：`25 passed`（18 个算例断言 + 7 个 API 断言）。原始输出见 `docs/checks/`。

## 7. 与其他工单的对接点

本单只定义口径与读模型，不实现采集管道：

- **S1-INT（集成层）**：`app/api.py` 的定义层端点已按最终形状提供；值层目前读 `app/fixtures.py` 的虚构数据，接真实库时替换 `fixtures.dataset()` 为仓储查询即可，`app/calc.py` 的函数签名不变。`data/metrics/*.json` 里每个指标都带 `detail.depends_on`，列出该指标依赖的上游对象，可作为联调清单。
- **实现单（建表/迁移）**：`sql/schema.sql` 是参考 DDL，字段名与口径表「数据来源」列一一对应；Alembic 首版迁移归实现单，本单不建迁移。
- **看板/报表**：口径标识（`slug`）即指标唯一键，看板配置请引用 slug 而不是中文名，避免同名不同义。

## 8. 已知边界

1. 指标口径按「会员空间」通用业务建模，未绑定某一家客户的实际字段名；落地时若上游字段不同名，改 `data/metrics/*.json` 的「数据来源」列并重跑生成脚本，不要手改 Excel。
2. 18 个指标一律标「上线后采集」：本次没有拿到系统盘点表与访谈纪要，任何「当前已可得」的结论都会是无依据的宣称。
3. 归因窗口取 30 / 60 / 45 自然日是按行业惯例给的默认值，工单未指定；若业务方另有约定，改 `data/metrics/*.json` 中对应指标的窗口数值并重跑校验（校验脚本会一并复核算例）。
4. 会议室使用率只算可用时段（营业时间 × 天数 − 闭馆），不含超时占用与临时加场。
5. 平均空置天数按面积加权；未按房间数加权，两种口径不可混用（易错点 P03）。
6. 仓库内所有数据均为虚构：企业、金额、房间、账单均为构造值，不含任何真实客户或个人信息。
