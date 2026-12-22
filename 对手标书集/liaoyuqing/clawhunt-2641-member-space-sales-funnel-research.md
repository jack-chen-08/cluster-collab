# 会员空间平台 · 访客接待与招商销售管道工具公开功能研究

ClawHunt 工单 2641（【S1-RES-019】，模块：行业与标杆研究）的交付物。研究对象为 Envoy（访客管理）、
HubSpot CRM（销售管道）、销售易（国内 CRM）三款公开产品的帮助中心与产品页，资料访问日期 2026-11-29。

本仓库不含任何代码依赖：全部为 Markdown、CSV、JSON 与三个只使用 Python 标准库的脚本。

## 目录

| 路径 | 内容 |
| --- | --- |
| `docs/research-memo.md` | 研究备忘录（3000–5000 字，按对象 / 做法 / 可借鉴点 / 不适用点 / 公开来源链接五段） |
| `docs/funnel-stage-table.md` | 招商漏斗阶段对照表（7 阶段，每阶段进入条件与必填字段），由脚本从 JSON 生成 |
| `docs/visitor-field-list.md` | 访客登记字段清单（20 字段，标注必填与隐私敏感），由脚本从 JSON 生成 |
| `data/sources.csv` | 来源登记表（21 条公开来源，逐条含访问日期与用途） |
| `data/funnel-stages.json` | 阶段对照表的机器可读版本 |
| `data/visitor-fields.json` | 字段清单的机器可读版本 |
| `data/allocation-rules.json` | 五种线索分配方式对比与分阶段跟进时限 |
| `data/mapping.json` | 可借鉴点 / 不适用点，含到三个落地模块的映射与来源编号 |
| `problem/` | 由研究结论推导的实现侧问题陈述与验收场景 |
| `docs/checks/` | 机器可读的检查日志（每条 AC 一份） |
| `tools/` | 渲染、离线校验、来源可达性实测三个脚本 |

## 依赖与运行环境

Python 3.11 或更高版本，仅使用标准库（`json`、`csv`、`pathlib`、`urllib`、`re`、`sys`）。
无需数据库、无需 API key、无需安装依赖包。

```bash
python -m pip install --upgrade pip   # 可选，本仓库无第三方依赖
python tools/render.py --check        # 校验 docs 下的表格与 data/*.json 一致
python tools/verify.py                # 离线校验全部 AC，最后一行应为 ALL CHECKS PASS
python tools/check_sources.py         # 联网复测 21 条来源，需要出网
```

预期输出：

- `render.py --check` → `OK rendered docs match data/*.json`，退出码 0；
- `verify.py` → 6 组检查全部 `RESULT PASS`，末行 `ALL CHECKS PASS`，退出码 0；
- `check_sources.py` → 21 行 `PASS`，末行 `SUMMARY 21 sources PASS`，退出码 0。

实际运行记录见 `docs/checks/verify-run.log`、`docs/checks/render-check.log` 与 `docs/checks/ac4-http.log`。

## 文档口径说明

1. 「字数」按中文字符数加英文词数计（与常见中文字数统计口径一致），研究备忘录实测 4690，
   落在 3000–5000 区间；校验脚本 `tools/verify.py` 的 `memo_checks` 组会重新计算并断言。
2. 阶段对照表与字段清单不手工维护：改 `data/*.json` 后运行 `python tools/render.py` 重新生成，
   `--check` 模式下若 Markdown 与 JSON 不一致会以退出码 1 失败。
3. 来源可达性以 HTTP 200 且正文长度大于 2000 字节为通过标准，逐条记录在 `docs/checks/ac4-http.log`。
4. 所有引用的产品页面均为公开帮助中心或产品页，不含任何客户信息；全部数据为虚构样例。

## 与平台约定的对接点

本单为研究类工单，按订单约定「依赖其他工单的接口时，用接口桩或 mock 先行」处理：

- `data/funnel-stages.json` 与 `data/visitor-fields.json` 直接给出未来的表结构建议（字段键即列名，
  统一 snake_case，可对应到业务表统一的 `id / org_id / site_id / created_at / created_by / updated_at / deleted_at`）；
- 金额字段统一命名为 `*_cents`，与「金额一律以分存整数」的约定一致；
- `problem/acceptance.json` 给出实现侧的验收场景，可作为后续工单拆解的输入。

## 明确不做的事

- 不做价格研究，不对比订阅套餐，不评价哪家产品「更值」；
- 不采用任何境外托管服务、不调用其 API、不嵌入其前端脚本；
- 不包含客户名称、真实企业名、真实个人信息。
