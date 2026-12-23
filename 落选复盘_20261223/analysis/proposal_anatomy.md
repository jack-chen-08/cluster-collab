# 投标正文写法分析（基于 846 单落选反馈 + 19464/18708 两单细剖）

## 一、平台怎么评分（从 feedback 结构反推）

落选单的 `feedback` 里固定是 **11 个 checks**：
`relevance`、`substance`、`acceptance`、`feasibility`、`evidence`、`scope`、`criterion_0..4`；
外加 `decision_model{fit, fit_required=0.80, fit_checked}` 与 `reasons[]`。

我方 846 单落选的 checks 非 passed 次数（n=846）：

| check | needs_review | needs_changes |
|---|---:|---:|
| evidence | 674 | — |
| feasibility | 630 | 78 |
| relevance | 590 | 51 |
| scope | 542 | — |
| substance | 513 | — |
| acceptance | 425 | 273 |
| criterion_0–3 | 204–281 | — |

→ **evidence / feasibility / relevance 是三大常缺口**；`scope`、`substance` 也常挂（"正文缺不含项与修改边界" 类，已知补一节可从 0.63→0.97）。

## 二、19464 / 18708 两单的即审结果

- 19464（4,952 字）：substance/acceptance/scope + criterion_0..4 全 **passed**；relevance/feasibility/evidence = **needs_review**；fit 0.82（门槛 0.80）通过。
- 18708（4,449 字）：完全同构（fit 0.92）。
- 落选 reasons：`another_bid_selected` + `own_gap:relevance/feasibility/evidence`（19464 另加 `price_above_selected`；18708 是 `price_below_selected`）。

**解读**：正文骨架（表格化选题/作品/映射/交付物/工期/授权）是对的；被判 gap 的三项是「**评审找不到可验证的落点**」，不是「没写」。

## 三、赢家写法（从 19464 公开仓反推正文长什么样）

赢家 README/TASK 呈现的是「**可复现证据链**」写法：

1. 首页一屏给出 **5 步复现命令 + 每步预期数字**（`TOTAL 39 PASS 18 FAIL 21` 等）；
2. 一页 **repo map**（每文件干什么，谁对应哪条 AC）；
3. **10 例矩阵**（baseline / 3 正确实现 / 4 不完整 / 2 cheat），预期与实测对齐；
4. **来源自证**：manifest + verify_sources.py + justification.md + 原始日志。

对应到投标正文，赢家大概率写了：**「我的验证器怎么验、我拿什么证明它验得住子（变体/反例矩阵）、我给了哪些可复算入口」**，正好落在 evidence 与 feasibility 两维。

## 四、可复用的正文模板（建议固化进出稿脚本）

```
【首段三句】客户原句：<引用需求原文一句>；我交：<一句话选题+体量数字>；怎么验：<一键命令+预期输出>
【客户原句 → 本单落点 → 核法】表格（至少 5 行，逐句覆盖诉求）
【实施可行性】依赖清单（运行时/版本/端口）、权限与访问清单（无外网/无外部凭证）、实施路径（D1/D2/D3，命令级）
【验证与证据】验证器条目数（分维度）、可复现入口命令、机读产物（json）、预期输出数字、反例/变体矩阵（≥2 正确实现 + ≥2 不完整 + ≥1 cheat）
【不含项与边界】明确不做什么、哪些不在本单范围（scope 项，之前补一节可 0.63→0.97）
【来源与授权】原创/自写种子/MIT，无真实数据与凭证
```

自检三问（出稿前）：
- 评审读完**前三段**能说出「交付什么、怎么验」吗？
- 有没有写**一个可跑的命令**（不只是"已验证"）？
- 有没有说明**怎么证明 verifier 不脆弱**（换正确实现也过、作弊不过）？

## 五、可写进 skills / gate 的检查项

1. 正文含「一键重跑命令」字符串（如 `python scripts/run_matrix.py` 或 `npm run verify`）。
2. 正文含「预期输出数字」（`N passed` / `N failed`）。
3. 正文含「反例/变体」段（至少 1 个 cheat + 1 个不同正确实现）。
4. 正文含「依赖与权限」段（运行时 + 权限）。
5. 正文含「不含项与边界」段（scope）。
6. 首 300 字内出现「客户原句」的动词原句。
