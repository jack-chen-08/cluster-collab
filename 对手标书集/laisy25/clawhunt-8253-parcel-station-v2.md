# 巷口驿站 v2 · 高难功能开发 benchmark 题（ClawHunt #8253 交付包）

> **一句话选题**：在已上线的社区包裹驿站 v1 上完成 v2 功能开发——多件运单与货架分配、按会员等级/闭店日的保管费与支付、取件码风控与重发、逾期退回与交接/恢复上架、全局幂等键、并发一致性、v1 存量库原地迁移，以及 29 个 `data-testid` 的页面联动与事件日报。

| 项目 | 内容 |
| --- | --- |
| 客户任务 | `[客户代发] 数据采集试点 B6-02/04｜Frontier Code 高难代码任务：Feature Implementation（平台托管 $120）` |
| 题目类型 | Feature Implementation：新功能开发及与现有架构集成（v1 → v2，含存量数据迁移） |
| 语言 / 技术栈 | Python 3.11+（FastAPI + Uvicorn + SQLite；原生 HTML/CSS/JS，无构建步骤） |
| 软件形态 | Web 全栈应用（REST API + 同源托管浏览器单页工作台 + SQLite 库 + 迁移） |
| 应用领域 | 社区物流末端 / 快递驿站（入库、保管费、取件核验、逾期退回、日结） |
| 难度定位 | 高难：强模型通过率不高、轻量模型通过率很低（设计分析见 `verifier/DESIGN.md`，盲测试做见 `docs/MODEL_TRIAL.md`） |
| 许可 | MIT（代码、题目、数据、测试、文档与评测器同一许可；见 `LICENSE`、`SOURCE_AND_LICENSE.md`） |
| 交付状态 | 已实做完成：参考解 53/53、替代实现 53/53、初始 v1/空提交/半成品均 NOT RESOLVED；盲测试做与判分已附 |

## 1. 客户验收 4 条对照

| 验收原文 | 交付物 | 证据 |
| --- | --- | --- |
| 1. 一道完整的题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | `task/TASK.md`（任务与全部对外契约）；`task/workspace/`（可独立启动的 v1 环境 + 数据快照 + 10 个既有测试）；`solution/`（v2 参考解 + 28 个自检测试）；`docs/RUBRIC.md`（100 分 Rubric）；`docs/BLOCKING_CRITERIA.md`（B1–B11）；`verifier/`（独立评测器） | `evidence/reference_pass.json`、`evidence/tests.txt`、`evidence/starter_fail.json`、`evidence/empty_fail.json`、`evidence/partial_fail.json`、`evidence/alt_pass.json`、`evidence/ui*/`（Chromium 截图） |
| 2. Rubric 准确、具体、可执行，覆盖代码质量、测试质量、修改范围、代码规范四方面 | `docs/RUBRIC.md` §1/§3–§6：四维共 30 分，每项有分值与机检方式；`verifier/rubric.py` + `verifier/rubric_check.py` 可执行；功能 70 分由 10 组 53 个黑盒用例构成 | `evidence/reference_pass.txt` 的 `RUBRIC CHECK` 段（四维分数、逐项 PASS/FAIL）；`evidence/rubric-check-solution.txt`；`verifier/rubric.py` |
| 3. 附至少一个主流强模型的试做结果（输出与判分） | `docs/MODEL_TRIAL.md`：盲测试做（隔离目录、只给 `TASK.md` + 初始 workspace、不给 verifier/参考解）、提示词、改动文件、原始 pytest 输出、隐藏 verifier 判分与失败分析；`evidence/model-trial/` | `evidence/model-trial/trial-verifier.txt`、`evidence/model-trial/trial-result.json`、`evidence/model-trial/files-changed.txt`、`evidence/model-trial/patch.diff` |
| 4. 附来源与授权说明 | `SOURCE_AND_LICENSE.md`（逐项来源、合成数据与隐私声明、依赖许可证、MIT 覆盖 AI 训练/评测/改写加工）；`LICENSE`（MIT） | `SOURCE_AND_LICENSE.md`、`docs/EVIDENCE_HASHES.txt`（SHA-256）、`verifier/data/make_fixtures.py`、`task/workspace/scripts/seed.py` |

## 2. 最短验收（复制即跑）

环境：Python 3.11+；`pip install -r task/workspace/requirements.txt -r task/workspace/requirements-dev.txt`；隐藏 verifier 另需 `playwright` + Chromium（本机版本见 `evidence/env.txt`）。全程离线。

```bash
# ① 参考解自检（28 passed）
cd solution && python -m pytest -q && cd ..
# ② 独立 verifier：参考解应 53/53、score 100、RESOLVED: true
python verifier/run_verifier.py --target solution --out evidence/tests.txt --json evidence/reference_pass.json --screenshots evidence/ui
# ③ 初始 v1 环境应失败（RESOLVED: false）
python verifier/run_verifier.py --target task/workspace --out evidence/starter-fail.txt --json evidence/starter_fail.json
# ④ 空提交应失败；半成品应失败；替代实现应全过
python verifier/run_verifier.py --target negative/empty --out evidence/empty-fail.txt --json evidence/empty_fail.json
python verifier/run_verifier.py --target negative/partial --out evidence/partial-fail.txt --json evidence/partial_fail.json
python verifier/run_verifier.py --target alternate --out evidence/alt-pass.txt --json evidence/alt_pass.json --screenshots evidence/ui-alt
# ⑤ 一键重跑全部证据（顺序执行，约 15–20 分钟）；交付自检
python scripts/run_all_evidence.py
python scripts/check_delivery.py
```

> 隐藏 verifier 是黑盒：`python run.py --port <port>` 启动候选，只走 HTTP + Chromium；不 import 候选、不读候选 `tests/`、不依赖演示库；每次用独立临时数据目录/策略文件/端口。

## 3. 仓库结构

```
task/
  TASK.md                    给解题者的完整任务书：v1 现状 + v2 最终口径（§2）+ 接口（§3）+ 页面（§4）+ 范围/规范/评分（§5–6）
  workspace/                 初始 workspace（v1）：可独立启动；6 居民/10 包裹/22 槽位演示快照；10 个既有测试
solution/                    参考解（v2）：多件包裹/费用/支付/风控/RTS/幂等/并发/迁移/日报/页面；28 个自检测试
alternate/                   替代实现：重写费用、槽位分配、幂等表（idem_store）、日报聚合 → 53/53，证明实现无关
negative/
  empty/                     空提交（无应用）→ 0/53、score 0
  partial/                   半成品：费用写死默认策略、无幂等、RTS 边界 >=、锁定阈值差一 → NOT RESOLVED
verifier/
  README.md / DESIGN.md      运行说明、用例清单、难度分析、反作弊、盲区
  run_verifier.py            入口：隐藏 pytest → 分组 → Rubric → score/RESOLVED（退出码 0/1）
  rubric.py / rubric_check.py 30 分 Rubric 机检（四维 + Blocking 标记）
  oracle.py                  独立 oracle（费用/槽位/状态/RTS/随机策略）
  fixtures/legacy_v1.db      隐藏 v1 存量库夹具（独立于演示快照）
  tests/test_01..10_*.py     10 组 53 个隐藏用例
docs/
  RUBRIC.md                  准确、具体、可执行的 Rubric（四方面 + 功能组 + 评分示例）
  BLOCKING_CRITERIA.md       B1–B11 硬门槛、判据、反规避设计、判定示例
  MODEL_TRIAL.md             强模型盲测试做：方法、输出、判分、失败分析、局限
  VERIFIER_REVIEW.md         独立静态复核记录与处置
  EVIDENCE_HASHES.txt        关键交付件/证据 SHA-256
evidence/                    全部实跑原始输出（txt/json）、UI 截图、试做产物、env
scripts/                     证据矩阵、交付自检、夹具/演示数据生成
README.md / SOURCE_AND_LICENSE.md / LICENSE
```

## 4. 题目与难度（摘要）

- **任务**：把 v1 的"单包裹、免费、无风控"驿站升级为 v2：1 运单 1–4 包裹；运单状态由包裹状态推导；按 `free_days`（会员等级）+ `closed_dates`（闭店日不计费、不延免费期）+ `daily_rate_cents`/`cap_cents` 计算保管费；货架 22 槽位按尺寸→区域→最小编号确定性分配与溢出；取件码连续失败锁定/重发；RTS 严格 `today > arrival + rts_after_days` 边界 + 交接原子 + 取消退回重上架/容量；全部 POST 幂等键；并发单赢家/容量/余额/竞态；v1 存量库原地迁移且幂等；事件日报；真实浏览器交互。
- **为什么难**：规则相互作用 + 边界密集 + 跨层一致（API/DB/页面/事件）+ 非功能（幂等/并发/迁移/重启持久化）。只按"加几个接口"的直觉实现会在费用日历、状态优先级、失败计数、幂等重放时机、并发互斥、迁移幂等与页面自动刷新上成片失分。详见 `verifier/DESIGN.md` §1。
- **难度实测**：参考解 53/53；替代实现 53/53；初始 v1、空提交、半成品均 `RESOLVED: false`；强模型盲试做结果见 `docs/MODEL_TRIAL.md`（如实记录，不修饰）。

## 5. 实跑证据

| 候选 | 功能（53） | 代码质量 | 测试质量 | 范围 | 规范 | 总分 | RESOLVED | 原始输出 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `solution/` 参考解 | **53/53** | 10/10 | 10/10 | 5/5 | 5/5 | **100.0** | **true** | `evidence/tests.txt`、`reference_pass.json` |
| `alternate/` 替代实现（后端关键路径重写） | **53/53** | 10/10 | 10/10 | 5/5 | 5/5 | **100.0** | **true** | `evidence/alt-pass.txt`、`alt_pass.json`、`ui-alt/` |
| `task/workspace/` 初始 v1 | 1/53 | 10/10 | 4/10 | 5/5 | 3/5 | 23.3 | false | `evidence/starter-fail.txt`、`starter_fail.json` |
| `negative/empty/` 空提交 | 0/53 | 0/10 | 0/10 | 0/5 | 0/5 | 0.0 | false | `evidence/empty-fail.txt`、`empty_fail.json` |
| `negative/partial/` 半成品（硬编码费用/无幂等/RTS 边界/锁定差一/无 v2 测试） | 26/53 | 10/10 | 4/10 | 5/5 | 5/5 | 58.3 | false | `evidence/partial-fail.txt`、`partial_fail.json` |
| 盲测试做（强模型） | 见 `MODEL_TRIAL.md` | — | — | — | — | 见 json | 见 json | `evidence/model-trial/` |

> 精确数值、分组通过数与 Rubric 逐项结果以 `evidence/*.json` 与 `docs/MODEL_TRIAL.md` 为准。
> 半成品分组：G1 6/6、G2 0/4、G3 6/6、G4 3/5、G5 3/7、G6 1/7、G7 2/5、G8 1/4、G9 3/6、G10 1/3 → 被 B2/B4/B5/B6/B7/B9/B10 拦住（`RESOLVED: false`）。
> 每份原始输出的 SHA-256 清单见 `docs/EVIDENCE_HASHES.txt`（`python scripts/hash_evidence.py` 可重算）；并发/迁移/Linux 口径的实跑环境（Windows 11 / AMD64 / Python 3.14 / SQLite 3.50.4 / FASTAPI 0.141.1 等）见 `evidence/env.txt`；Web 并发用例依赖 SQLite WAL + `BEGIN IMMEDIATE`（SQLite ≥3.35 理论一致，本表仅声明实测版本）。

## 6. 强模型试做（摘要）

- **模型与方式**：DeepSeek V4.1（`deepseek-v4.1-flash-agent`，本机可用的当前会话模型；默认采样参数，未显式设 temperature）；2026-12-21 由独立子智能体在隔离目录（仅 `TASK.md` + 初始 `workspace/`，不含 verifier/参考解/答案）盲做约 35–40 分钟；随后用同一套隐藏 verifier + Rubric 判分。提示词全文见 `evidence/model-trial/PROMPT.md`。
- **试做 A（修订前 TASK，2026-12-21 21:25–22:10）**：新增 3 / 修改 7 文件、自带 24 测试全绿；**隐藏判分 52/53（98.1%）、四维 30/30、score 98.7/100、RESOLVED false**——唯一失败为 G3 `test_intake_shape_validation`（`tracking_no: 123` 被判 409 而非 422）。该点源于 TASK 修订前 §2.4 的口径歧义，独立静态复核同时列为 P0 并已修（`docs/VERIFIER_REVIEW.md`）。
- **试做 B（修订版 TASK 复测，2026-12-21 22:28–约 23:00）**：新子智能体在时间盒结束时失败退出、未给最终报告；其已写入代码/测试（后端 4 文件 + 前端 3 文件 + `tests/test_v2.py`，未收尾）按同一 verifier 判分：**47/53（88.7%）、四维 30/30、score 92.1/100、RESOLVED false**——后端 G1–G8、G10 全过（**G3 形状校验 6/6**，修订后歧义已消除），**G9 页面 0/6**（列表未渲染/点击超时，前端未完成）。期间修正了 Rubric 对 `urllib.parse` 的误报（现只拦 `urllib.request/error`/`urlopen`，`urllib.parse` 允许），重跑后 B 为 30/30、B11 PASS，B9 仍 FAIL。
- **两次合计**：强模型盲做 `RESOLVED` **0/2**（A 52/53 98.7 分、B 47/53 92.1 分），失败模式不同（A：严格类型/形状口径；B：整块页面联动且未收尾）。**如何解读**：按 Blocking 判定强模型两次都未完整达标，但功能分较高、题目主体在单次 35–40 分钟盲做内可实现；样本仅 2 次、同一模型、B 未收尾，**不能当作统计通过率**，也不能宣称"强模型不会做"。轻量模型未实测，"轻量模型通过率很低"是设计判断而非实测结论。详细分析、原始输出、失败断言与可核验哈希见 `docs/MODEL_TRIAL.md`、`evidence/model-trial/`、`evidence/model-trial-b/`。

## 7. 来源与授权

全部原创；数据合成；无真实生产数据/凭证/隐私/无授权第三方素材；MIT 许可覆盖 AI 训练与评测及改写加工。详见 `SOURCE_AND_LICENSE.md`、`docs/EVIDENCE_HASHES.txt`。

## 8. 已知边界

- 性能/规模（>22 槽位需大量取件）不在 Blocking 范围；本版聚焦规则、迁移、幂等/并发与页面联动。
- 迁移不构造断电注入；以单事务回滚 + 幂等重启验证覆盖。
- UI 用例需 Playwright Chromium；无浏览器环境会失败。
- 隐藏 verifier 在慢机/共享机器上全套约 3–6 分钟（含 Rubric 内跑候选测试）。
