# clawhunt-2634-space-ops-research

会员空间平台 · 空间运营管理软件研究。工单 2634 / S1-RES-017。对象是 Nexudus、OfficeRnD Flex 与 Cobot，聚焦房态、合同、账单、门户、集成与报表。

本仓库是研究型交付：一份可读的研究备忘录、三张可解析的对照表（状态 / 功能 / 来源）以及一个零依赖自检脚本。不含任何第三方 SDK、不接入被研究产品的服务。

## 目录

| 路径 | 内容 |
| - | - |
| `docs/研究备忘录.md` | 主报告，按对象 / 做法 / 可借鉴点 / 不适用点 / 公开来源五段展开 |
| `docs/资源与房态状态枚举对照表.md` | 统一六状态 × 三款产品，逐状态含义、进入条件、可流转下一状态 |
| `docs/功能清单对比表.md` | 30 项功能逐项对比，每项三款产品均有结论或「未公开」 |
| `data/sources.csv` / `sources.json` | 40 条公开来源，含类型、URL、访问日期与用途 |
| `data/state_enums.csv` / `.json` | 18 行统一房态映射（6 状态 × 3 产品） |
| `data/native_enums.csv` | 三款产品原生枚举（资源 / 合同 / 预订 / 隐式状态） |
| `data/feature_matrix.csv` / `.json` | 30 项功能矩阵 |
| `scripts/build_data.py` | 由内置数据重新生成 `data/` 下的 CSV 与 JSON |
| `scripts/validate.py` | 自检：字数、结构、行数、状态码、结论前缀、来源日期、引用一致性 |
| `tests/test_validate.py` | pytest 用例，覆盖上述检查 |

## 环境

- Python 3.11（仅标准库，无需 pip install）
- pytest（可选，仅跑测试用）

## 运行

```bash
python scripts/build_data.py
python scripts/validate.py
python -m pytest -q tests
```

`build_data.py` 可重复执行，输出确定；`validate.py` 成功时最后一行是 `ALL CHECKS PASSED`，失败时逐条打印原因并以非零码退出。

## 数据字典

**sources.csv**：`source_id, product, source_type, title, url, access_date, used_for, note`。`source_type` 取「帮助中心」或「API文档」；全部 `access_date` 为 2026-12-07。

**state_enums.csv**：`product, state_code, state_zh, native_ref, meaning, entry_criteria, next_states, source_ids, note`。`state_code` 固定 S1–S6，`next_states` 为逗号分隔的状态码，`source_ids` 用 `|` 分隔。

**native_enums.csv**：`product, enum_scope, native_value, meaning, next_values, source_ids`，保留三款产品自己的枚举原值，便于回溯映射依据。

**feature_matrix.csv**：`no, category, feature, nexudus, officernd, cobot, source_ids`。三列结论必须以「支持 / 部分 / 未公开 / 不支持」开头。

## 统一六状态口径

| 码 | 状态 | 判定 |
| - | - | - |
| S1 | 空置 | 无生效合同、无占位预订、未停用 |
| S2 | 预留 | 存在未确认预订或未来合同占用 |
| S3 | 已签约待入驻 | 合同已生效或已签署，起租日在未来 |
| S4 | 在租 | 合同生效且已过起租日、未到结束日 |
| S5 | 即将到期 | 结束日进入 30 天提醒窗口 |
| S6 | 维修停用 | 运营停用标记 |

状态由合同、预订与停用标记推导，落库只存事实；计算服务输出「状态 + 依据 + 计算时间」，便于解释。

## 主要结论

- 房态：OfficeRnD 有 6 个显式资源状态；Nexudus 由合同状态、In service 与预订推导；Cobot 无房态枚举，只能由 can_book / hidden / membership 推导。
- 合同：Nexudus 与 OfficeRnD 均有独立合同对象、支持一客户多合同；Cobot 以 membership + plan 计费，未公开独立合同对象。
- 账单：三家均支持周期出账、按量预订、预付额度与逾期提醒；打印按量只有 Nexudus 明确。
- 报表：Nexudus 覆盖出租率、到期续约与债龄；OfficeRnD 有 Occupancy 与 AR Aging；Cobot 四张核心报表不含出租率与账龄。

## 边界

1. 三款产品均为境外 SaaS，涉及数据出境；本仓库只借鉴数据模型与流程设计，**不接入其服务、SDK、webhook 或云端 API**。
2. 海外支付（Stripe / GoCardless / PayPal）与税务规则不适用，支付与发票按境内要求实现。
3. 不记录任何价格、套餐或折扣；金额相关能力只记录「是否支持」。
4. 「未公开」表示本次查阅的官方文档未覆盖，不代表产品不具备该能力；未登录试用产品，结论以公开文档为准。
5. 合同模板、隐私政策与 SLA 不可复制，只参考结构。
