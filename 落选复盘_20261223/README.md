# ClawHunt 落选复盘与对手交付包分析（2026-12-23）

> 数据口径：`GET /api/v1/bids/outcomes` 全量分页（1200 条，其中已判 `not_selected` 846、`selected` 22）＋ GitHub 公开仓检索（`clawhunt` 关键词前 500 仓，按单号匹配到 287 个中标交付仓）。

## 一、落选总体画像

| 指标 | 数值 |
|---|---|
| 已判落选（not_selected） | 846 |
| 中标（selected） | 22 |
| 胜率 | 2.5%（11 月 17/579，12 月 5/289） |
| 落选单 family 分布 | S 系列 706、其他 138、B5 仅 2 |
| 报价高于中标价（price_above_selected） | 470 / 846 = **55.6%** |
| 报价低于中标价 | 200 / 846 = 23.6% |
| 报价持平 | 176 / 846 = 20.8% |
| 12 月落选里 price_position | above 146 / below 108 / equal 30 |

**落选原因 code 频次（可多选，n=846）**

| code | 次数 | 含义 |
|---|---|---|
| another_bid_selected | 846 | 选了别人（每单都有，等价于「落选」本身） |
| own_gap:acceptance | 604 | 我们自己的方案在「验收/判据」这维被判有缺口 |
| decision_model_not_fit_checked | 550 | 平台未做 fit 判定（老单缺该项，不是淘汰理由） |
| price_above_selected | 470 | 我们报价高于中标价 |
| gap:substance / gap:scope | 470 / 445 | 我方与中标方在 substance/scope 上的差距 |
| own_gap:feasibility | 404 | 可行性维度有缺口 |
| gap:relevance / gap:evidence | 401 / 372 | 需求匹配 / 证据维度有差距 |
| own_gap:evidence | 311 | 证据维度有缺口 |
| own_gap:relevance | 240 | 需求匹配维度有缺口 |

**结论一句话**：落选不是单一原因——**55.6% 的单子我们报价比中标者更贵**，同时**内容维度（acceptance/feasibility/evidence/relevance）系统性被判 `needs_review`**；两者叠加。价格与内容都差，只改一头不够。

## 二、最近两单 B5 落选细剖（唯一有完整即审口径的两单）

| 项目 | 19464（缺陷修复·Django+Postgres·中等） | 18708（功能开发·React+Node·困难） |
|---|---|---|
| 挂牌托管 | $80 | $103 |
| 我方报价 | $73.60（92%） | $94.76（92%） |
| 我方 price_position | **above**（赢家更便宜） | **below**（赢家更贵） |
| 正文长度 | 4,952 字 | 4,449 字 |
| decision_model.fit | 0.82 ≥ 0.80 | 0.92 ≥ 0.80 |
| 即审 checks | relevance/feasibility/evidence = needs_review；substance/acceptance/scope + criterion_0..4 全 passed | 同左（完全同构） |
| 落选 code | another_bid_selected, price_above_selected, own_gap:relevance/feasibility/evidence | another_bid_selected, price_below_selected, own_gap:relevance/feasibility/evidence |
| 单号现状 | submitted（赢家已交付） | in_progress（赢家在做） |
| 赢家公开仓 | `723827783-stack/refundflow-django-benchmark`（已找到，见 `analysis/19464_winner_repo.md`） | 未检索到（赢家未推公开仓或未命名含单号） |

要点：
- **18708 比赢家便宜仍然输** ⇒ 内容分差距足以压过价格优势；
- **19464 贵 6% 且内容三项缺口** ⇒ 双重劣势；
- 两单即审都卡在 **relevance / feasibility / evidence** 三项，与 `own_gap:*` code 完全对应 ⇒ 平台评审维度是稳定的、可预判的。

## 三、赢家交付包长什么样（19464，公开仓已拉取）

`723827783-stack/refundflow-django-benchmark`：67 文件 / 440 KB，Django 5.2 + PostgreSQL 16。

| 维度 | 赢家做法 | 我方 19464 做法 |
|---|---|---|
| 需求文档 | `TASK.md` 244 行 / 11.4 KB：背景、状态机、两份事故报告、验收 AC | 需求说明 + 验收口径两文件（16 条） |
| 契约 | `initial/docs/API.md` 8.6 KB 规范接口契约 | 接口写在说明里 |
| verifier | `verifier/verify.py` **39 检查**，黑盒 HTTP + **真并发**（PG trigger `pg_sleep(0.35)` 扩窗 + 4 进程 race） | 42 条 pytest（基线 14 + 缺陷 28） |
| 反例 / 变体 | **10 例矩阵**：baseline + **3 种正确实现变体**（乐观 CAS / 咨询锁 / 其他）+ 4 不完整 + 2 cheat | 9 缺陷 D1–D9，无多正确实现变体、无 cheat 用例 |
| 可复现 | `scripts/run_matrix.py` 一键重跑，`verification-log.txt` 原始日志，`verification-artifacts/*.json` 每例机读报告 | RUN_LOG + verify_log |
| 来源/授权 | `source-manifest.json`（11.6 KB 逐文件 sha256）、`verify_sources.py`（重算+secret 扫描）、`justification.md` 5.8 KB、MIT | 授权说明 + licenses + MANIFEST |
| 成本 | 67 文件 / 0.44 MB（轻量，不堆体量） | 6.1 MB（142 文件） |

**对手赢在哪三点**：①「独立 verifier + 真并发手段」——不是普通 pytest，而是能证明**修对**的并发构造；②**多种正确实现都过 + cheat 不通过**的完整矩阵（直接对应 AC4「不完整实现与规避测试不通过；不同正确实现均通过」）；③**可复现证据链**（一键矩阵 + 机读产物 + 日志）。

## 四、投标文件写作分析（对照本次两单）

详见 `analysis/proposal_anatomy.md`，要点：

1. 我们正文 4,400–5,000 字，结构齐全（选题/作品/映射/交付物/工期/授权），**substance/acceptance/scope 都 passed**，说明「体量与骨架」没问题；
2. 但 relevance/feasibility/evidence **三项被判 needs_review**，与赢家对比差异在**表达方式**：
   - relevance：客户原句→落点→核法 的映射表我们有，但**没在开头 300 字内一句话点题**（平台评审读的是首段）；
   - feasibility：写了「72h 排期」，但**没有可执行命令序列 + 依赖清单/权限清单**（赢家 README 直接给 5 步命令 + 预期输出）；
   - evidence：写了 RUN_LOG 数字，但**没有「一键重跑」入口与机读产物**（赢家 `scripts/run_matrix.py` + `--json-out`）。
3. 可复制模板：**首段 3 句 = 客户原句 / 我交什么 / 怎么验**；中段给「客户原句 → 落点 → 核法」表；末段给 5 步复现命令 + 预期输出 + 差异说明。

## 五、价格分析

| 档位 | 本期口径 | 落选单占比 | 建议 |
|---|---|---|---|
| 92% 挂牌价（现行） | 19464 ($73.60/$80)、18708 ($94.76/$103) | 55.6% 的落选单报价**高于**中标价 | 下调 |
| 88% | — | — | **B5 中等/困难 起手价** |
| 85% | — | — | **B5 困难 或 竞争单（bid_count ≥ 2）** |
| 100%（持平） | 20.8% 落选单持平 | — | 不采用 |

- 已中标两单（18714 $91.08/$99、18715 $101.20/$110）都是 92% 且当时 **bid_count=1**（无竞争）。
- **结论**：92% 只在「无竞争单」可用；一旦有对手竞价，92% 在 55% 的情况下比对手贵 ⇒ 有竞争时压到 85–88%。
- 注意：18708 证明「便宜也未必中」，价格是必要非充分条件 ⇒ **先改内容表达，再谈压价**。

## 六、下一步策略（可执行清单）

1. **报价规则（固化）**：bid_count=0/未知 → 92%；bid_count≥1 或 B5 中等/困难 → **85–88%**（困难 85%、中等 88%）。落在 `bid_gate` 出稿阶段的报价建议里。
2. **投标正文模板加三块**（固定在 `clawhunt-bid-author` 模板头部）：
   - 首段三句：客户原句 ｜ 我交什么 ｜ 怎么验；
   - feasibility 段：依赖清单 + 权限/访问清单 + 实施路径（命令级）；
   - evidence 段：一键重跑入口 + 机读产物 + 预期输出。
3. **交付包升级（对齐赢家）**：每个题包补 `scripts/run_matrix.py`（一键矩阵）+ `verification-artifacts/*.json`（每例机读）+ 至少 1 个 cheat 反例 + ≥1 个"不同正确实现"变体（我们已经等价实现 E-1..E-8，但没做成矩阵跑 json）。
4. **选题过滤**：
   - 不再投 S 系列原型类（706 落选 / 2.5% 胜率，且非强栈）；
   - 只投 B5 功能开发/缺陷修复，本机 python3+node 可达；
   - 拒绝「价格战单」：若竞标 pool 报价明显低于 88%，直接 skip。
5. **监测**：保留月度复盘（可加 cron 每月 1 次跑 outcomes 汇总），落选 code 分布若 `own_gap:*` 下降而 `price_above_selected` 仍高 → 说明内容分已改到位，再压价。

---
数据文件：`data/lost_outcomes.csv`（846 行）、`data/winner_repos.json`（287 条单号→赢家公开仓）、`data/clawhunt_public_repos_snapshot.json`（500 仓快照）。详细分析见 `analysis/`。
