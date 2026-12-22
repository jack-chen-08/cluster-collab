# clawhunt-3298-price-examples

共享办公会员空间平台「按工位 + 会议室」报价规则的**可复算示例集**：15 个虚构报价示例、7 类边界覆盖对照表，以及一份可作为单元测试期望值使用的 CSV。

所有企业名称、目录价与金额均为虚构，仅用于演示计算口径；仓库不含任何真实客户信息、真实价格表或本机路径。

## 1. 计算口径（全部为虚构规则）

成交单价 = 目录价 × 付款方式系数 × 长租系数 × (1 − 折扣率)，结果精确到「分」并按 ROUND_HALF_UP 四舍五入。

| 项目 | 规则 |
| --- | --- |
| 付款方式系数 | 月付 1.00（首期 1 个月）、季付 0.98（3 个月）、半年付 0.96（6 个月）、年付 0.93（12 个月） |
| 长租系数 | 租期 ≥ 24 个月 0.92，≥ 12 个月 0.95，未满 12 个月 1.00 |
| 折扣权限 | 折扣率 0%–15% 可直接出价；超过 15% 按 DISCOUNT_OVER_LIMIT 拒绝 |
| 会议室 | 连续 0.5–10 小时、0.5 小时步长；≥ 4 小时按半天价封顶 = 4 × 成交小时价 × 0.85；≥ 8 小时按全天价封顶 = 8 × 成交小时价 × 0.78 |
| 押金 | 月租 × 2 个月 |
| 首期物业费 | 380.00 元/工位·月 × 工位数 × 首期月数（纯会议室报价不计物业费） |
| 首期应付 | 首期租金（月租 × 首期月数）+ 押金 + 首期物业费 |
| 拒绝规则 | 年付且租期 < 12 个月 → ANNUAL_TERM_TOO_SHORT，金额一律记 0 分 |

目录价（分/单位）见 [`pricing/rules.py`](pricing/rules.py)，规则实现见 [`pricing/engine.py`](pricing/engine.py)。

## 2. 环境与安装

- Python 3.10+（开发验证使用 3.11.9）。
- **零第三方依赖**：只用标准库 `decimal`、`dataclasses`、`csv`、`unittest`，无需安装步骤，也无需联网。
- 仓库自带 Windows / macOS / Linux 一致的纯文本产物，换行由生成脚本固定为 `\n`。

```bash
git clone <仓库地址>
cd clawhunt-3298-price-examples
python -m unittest discover -s tests -v   # 全部自测，无需安装
```

## 3. 运行与复现

```bash
# 1) 由引擎重新生成三份文档（Markdown / CSV / 边界表）
python scripts/generate_docs.py

# 2) 一致性核对：Markdown ↔ CSV ↔ 引擎 三方逐行比对，并抽查 5 行
python scripts/check_docs.py

# 3) 四个审计脚本（分别对应 4 条验收标准）
python scripts/audit_cases.py         # AC1：15 个示例与结构
python scripts/audit_boundaries.py    # AC2：7 类边界逐类覆盖
python scripts/check_docs.py          # AC3：CSV 与 Markdown 一致
python scripts/check_fictional.py     # AC4：虚构数据与卫生扫描

# 4) 一次性重跑全部检查并刷新证据日志
python scripts/make_logs.py

# 5) 全部单元测试
python -m unittest discover -s tests -v
```

`scripts/make_logs.py` 会把每条命令的真实输出写入 [`docs/checks/`](docs/checks)，每份日志都带命令行、UTC 时间与 `EXIT=` 退出码。

## 4. 15 个示例与 7 类边界

- 示例正文：[`docs/QUOTE-EXAMPLES.md`](docs/QUOTE-EXAMPLES.md)（每个示例含场景、覆盖边界、输入参数表、逐步计算、以分为单位的结果表、取整说明与机器可读的核对锚点）。
- 期望值：[`docs/expected-values.csv`](docs/expected-values.csv)（24 列 = 输入列 + 期望输出列，15 行）。
- 边界对照：[`docs/boundary-coverage.md`](docs/boundary-coverage.md)（B1–B7，每类至少 1 个示例）。

| 边界 | 类型 | 示例 |
| --- | --- | --- |
| B1 | 会议室连续 4 小时以上按半天价封顶 | E06、E09 |
| B2 | 租期恰好 12 与 24 个月的系数临界 | E05（12 个月）、E04（24 个月） |
| B3 | 折扣率为 0 | E01、E07、E11、E13 |
| B4 | 折扣率恰好等于个人权限上限 15% | E10 |
| B5 | 结果出现 0.5 分的四舍五入 | E08（117,771.5 → 117,772 分） |
| B6 | 多行混合（工位 + 会议室） | E09、E12 |
| B7 | 年付但租期不足 12 个月被拒绝 | E15 |

## 5. 目录结构

```text
pricing/     # 规则表、金额取整、计算引擎、文档渲染
examples/    # 15 个示例请求、虚构企业注册表、7 类边界定义
scripts/     # 文档生成、一致性核对、四个审计、证据日志
tests/       # 标准库 unittest：金额、规则、示例、文档、虚构性
docs/        # 生成的三份交付文档 + checks/ 证据日志
```

## 6. 验收标准与证据

| 验收标准 | 复跑命令 | 证据 |
| --- | --- | --- |
| AC1：15 个示例，各含输入表、逐步计算、以分为单位的结果 | `python scripts/audit_cases.py` | `docs/checks/ac1-examples.log` |
| AC2：7 类边界至少各对应 1 个示例 | `python scripts/audit_boundaries.py` | `docs/checks/ac2-boundaries.log` |
| AC3：CSV 每行期望值与 Markdown 结果一致（抽查 5 行） | `python scripts/check_docs.py` | `docs/checks/ac3-csv-markdown.log` |
| AC4：企业名与金额全部虚构 | `python scripts/check_fictional.py` | `docs/checks/ac4-fictional.log` |
| 回归测试 | `python -m unittest discover -s tests -v` | `docs/checks/tests-unittest.log` |

## 7. 虚构数据声明

- 15 个企业名（砚青教育、栖梧设计、澜石数据、叠翠生物、舟野供应链、微澜机器人、望舒文化、青桁医疗、灰鲸资本、缓山物流、星槎网络、半亩农业、拾光建筑、临江智造、汀州企业服务）均为「虚构品牌 + 行业 + 有限公司」构造，不存在对应真实主体。
- 目录价、系数、折扣上限、物业费单价等全部为虚构数值，与任何真实平台的定价无关。
- 示例中的金额由本仓库脚本现算，未引用真实合同、发票或客户报价。

## 8. 已知边界与取舍

- 示例按「单一工位明细 + 单一会议室明细」组织；CSV 的输入列因此各保留一列，多行混合用同一租期与付款方式合并计算（E09、E12 即为两行）。
- 未做图形界面与并发计算：订单要求是文档与脚本核对，引擎为纯函数、可重复运行，输出与顺序无关。
- 舍入只发生在成交单价、成交小时价、单场金额三处；月租、首期租金、押金、物业费都由取整后的整数分相乘，避免二次舍入误差。
