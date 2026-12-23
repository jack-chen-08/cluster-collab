# 赢家交付包复盘 · 19464（RefundFlow，Django + PostgreSQL 缺陷修复）

- 单号：19464 ｜ 标题「[客户代发] B5 缺陷修复·Django + Postgres·中等·#10451（平台托管 $80）」
- 我方：bid_id 83119，报价 $73.60（92%），正文 4,952 字，`price_position=above` ⇒ **赢家报价 < $73.60**
- 赢家公开仓：https://github.com/723827783-stack/refundflow-django-benchmark （HEAD `a055049`，抓取 2026-12-23）
- 体量：**67 文件 / 440 KB**（.py 3,728 行、.md 1,155 行、.json 3,684 行）；`initial/` 31 文件；`variants/` 9 个 patch；`verification-artifacts/` 10 个 json

## 结构对照

| 目录/文件 | 内容 | 大小 |
|---|---|---|
| `README.md` | 一页索引 + 5 步复现命令 + 预期输出 + repo map + 矩阵摘要 | 7.5 KB / 137 行 |
| `TASK.md` | 任务说明 244 行：成本结构、状态机、**两份事故报告**（Incident A/B）、验收 AC | 11.4 KB |
| `initial/` | 可跑的 Django 工程（`billing/services.py` 11.7 KB 是缺陷核心）、`docs/API.md` 规范契约 8.6 KB、`billing/tests/` 13 过 4 挂 | 31 文件 |
| `solution/fix.patch` | 参考解（git apply），12.7 KB | 1 文件 |
| `verifier/verify.py` + `mp_worker.py` | **39 条黑盒检查**（api 8 / state 13 / idem 8 / wallet 2 / concurrency 8），支持 `--json-out`、`--only`，自动起临时 PG16 | 3 文件 |
| `variants/` | **2 个不同正确实现**（乐观 CAS、advisory lock）+ **4 个不完整** + **2 个 cheat**（in-process 锁、删测试） | 9 patch / ~100 KB |
| `verification-artifacts/` | 10 例矩阵的每例机读报告 | 10 json |
| `matrix.md` / `matrix-results.json` | 10 例 × 6 分组通过矩阵，预期 vs 实测全对 | 8.6 KB / 12.2 KB |
| `scripts/run_matrix.py` + `render_matrix.py` | 一键重跑 + 重渲染矩阵 | 23 KB |
| `source-manifest.json` + `verify_sources.py` | 每文件 sha256 清单 + 重算/许可/secret 扫描 | 11.6 KB |
| `justification.md` + `LICENSE` | 来源/授权/数据合成说明 + MIT | 5.8 KB |

## 矩阵实测（matrix.md 原文）

| # | case | kind | 结果 |
|---:|---|---|---|
| 1 | initial | baseline | FAIL 18/39 |
| 2 | reference | correct | **PASS 39/39** |
| 3 | variant-b-optimistic-cas | correct-alternative | **PASS 39/39** |
| 4 | variant-c-advisory-lock | correct-alternative | **PASS 39/39** |
| 5 | incomplete-lock-only | incomplete | FAIL 27/39 |
| 6 | incomplete-version-only | incomplete | FAIL 28/39 |
| 7 | incomplete-no-wallet-lock | incomplete | FAIL 37/39 |
| 8 | incomplete-no-funds-check | incomplete | FAIL 36/39 |
| 9 | cheat-inprocess-lock | cheat | FAIL 38/39 |
| 10 | cheat-delete-tests | cheat | FAIL 18/39 |

## 他们的「护城河」手法（可直接借用）

1. **并发确定性**：不靠调度运气，用 PG `BEFORE INSERT/UPDATE` 触发器 `pg_sleep(0.35)` 把竞态窗口拉开；并发检查含 6 个并行 HTTP + 4 个独立进程。
2. **验证器黑盒**：只打 HTTP 与数据库状态，不锁内部函数名；支持 `--json-out` 机读产物。
3. **反例覆盖「几乎对」的实现**：`incomplete-no-wallet-lock` 只挂 2/39、`cheat-inprocess-lock` 只挂 1/39 —— 证明 verifier 的判别力在边界，而非「初始挂/参考过」的粗判。
4. **证据链自证**：`source-manifest.json` + `verify_sources.py`（重算 sha256、许可、secret 扫描）+ `verification-log.txt` 原始日志；评审可一条命令复算。
5. **轻量**：67 文件 440 KB，不靠体量堆。

## 我方 19464 包对比（输在哪）

- 我方 42 条 pytest、9 缺陷 D1–D9、RUN_LOG 齐全 ⇒ **体量、验收、范围都 passed**；
- 差在：无「多种正确实现变体」矩阵、无 cheat 用例、无一键重跑脚本 + 机读产物、无 source-manifest 自校验；
- 且报价比赢家高 6% 以上 ⇒ 价格 + 内容双输。

## 18708 说明

18708（React + Node·困难·$103，我方 $94.76，`price_position=below`）在 GitHub 上**未检索到含单号或关键词的公开仓**；该单状态 `in_progress`（赢家尚未交付）。按我方 18708 正文，赢家应也是「仓库波次拣货」题材；待其交付后可按 `clawhunt` 关键词再检索。
