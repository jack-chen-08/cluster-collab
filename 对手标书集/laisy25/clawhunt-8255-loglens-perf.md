# ClawHunt #8255 · loglens 日志检索与聚合引擎：性能优化 benchmark

> **一句话选题**：在既有「进程内日志检索与指标聚合引擎」`loglens`（Python 标准库 + JSONL 持久化）中定位并修复五类性能瓶颈——逐行解释谓词且反复解析时间戳、缺索引、聚合按指标重复排序、`flush` 整文件重写、无缓存——在不破坏 20 余条精确语义（缺失/null、nearest-rank 分位数、UTC 对齐时间桶、ingest 顺序 tie-break、大小写敏感文本、原子 append、flush-only 持久化、返回副本）的前提下，达到 7 个性能场景的相对加速比门槛。

| 项 | 值 |
| --- | --- |
| 语言 | Python 3.11+（运行期仅标准库；测试用 pytest） |
| 软件形态 | 进程内库 + JSONL 持久化 + 轻量 CLI（`python -m loglens.cli`） |
| 应用领域 | 可观测性 / 日志检索与排障（合成数据） |
| 任务类型 | 既有项目性能优化：诊断热点 → 数据结构/查询计划/缓存/落盘 → 保持语义与回归 |
| 初始状态 | `workspace/`：功能正确的 v0.9 慢基线；公开 19 passed；60k 公开基准 3/7 |
| 隐藏评测 | 小库 1,423（含 24 条手工边界）/ 大库 200,000 / 增量 6,000；与公开样本 seed、分布、查询均不同 |
| 验收 | 26 个隐藏用例（14 正确性 + 7 性能 + 5 反作弊）全过 + 6 项 Blocking 全过 = RESOLVED；分数 = 隐藏 70 + Rubric 30 |
| 参考解 / 替代解 | `solution/reference/`（posting list + group-id + LRU 缓存）、`solution/alt/`（位图 + 版本缓存）；均 26/26、100 分 |
| 模型试做 | **强模型因网关余额不足不可调用**（原始返回见 `evidence/model-availability-probe.txt`）；已实测本机唯一可用的 DeepSeek V4.1 Flash 档，如实记录（见 §模型试做） |
| 仓库 | https://github.com/laisy25/clawhunt-8255-loglens-perf（公开） |
| 许可 | MIT（代码/题目/合成数据/verifier 同一许可，覆盖 AI 训练与评测/改写；见 `docs/SOURCES_AND_LICENSE.md`） |

---

## 1. 交付物（对应客户 4 条验收）

| 客户验收 | 交付物 | 位置 / 证据 |
| --- | --- | --- |
| 1 一道完整的题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | 题目 `TASK.md`（契约/语义/预算/范围/评分）；可运行初始 `workspace/`（模块关系、依赖配置、合成数据）；参考解 `solution/reference/` + 替代解 `solution/alt/`；`verifier/`（独立 oracle、隐藏数据、26 用例、perf runner、`budgets.py`）；`docs/RUBRIC.md`、`docs/BLOCKING_CRITERIA.md` | 参考解 `26 passed`、100.0 分 RESOLVED；初始 54.43、空提交 11.0（`evidence/verdict-*.json`） |
| 2 Rubric 准确、具体、可执行，覆盖代码质量、测试质量、修改范围、代码规范四方面 | `docs/RUBRIC.md`（逐条口径 + 权重）；`verifier/rubric_check.py`（全机检）；`verifier/mutants.py`（6 个语义变异体） | 参考解 rubric 30/30；6 变异体 6/6 被隐藏用例击杀（`evidence/mutant-hidden-matrix.txt`）；6 变异体 6/6 被参考解新增测试击杀（`evidence/verdict-reference.json`） |
| 3 附至少一个主流强模型的试做结果（输出与判分） | `docs/model-trials.md`、`trials/`（原始输出 + 判分）、`evidence/model-availability-probe.txt`（可用性探测） | **强模型全部余额不足，未能完成强模型试做**；已实测可用模型并判分，详见 `docs/model-trials.md` 与 §模型试做 |
| 4 附来源与授权说明 | `docs/SOURCES_AND_LICENSE.md`、`LICENSE` | 全合成数据、零第三方素材、MIT 覆盖 AI 训练/评测/改写；无真实数据/凭证/隐私；`evidence/SHA256SUMS.txt`；`scripts/check_delivery.py` 自查 |

## 2. 目录

```
TASK.md                    给解题者的任务书（契约/语义/性能门槛/修改范围/评分）
README.md                  本文件：怎么跑、交付物、证据索引
LICENSE                    MIT
docs/
  RUBRIC.md                可执行评分规则（四维 30 分 + 隐藏 70 分 + 逐条口径）
  BLOCKING_CRITERIA.md     6 条 Blocking 与实测矩阵
  SOURCES_AND_LICENSE.md   来源、合成数据声明、第三方依赖、AI 训练/评测授权
  verifier-design.md       verifier 设计、独立性、阈值标定、反作弊、复核与已知边界
  model-trials.md          模型试做：协议、提示词、预算、可用性、结果与失败原因
workspace/                 初始工程（v0.9 慢基线；可独立运行；公开测试 19 passed）
solution/
  reference/               参考解（完整可运行工程；26/26、100 分；含新增测试与优化记录）
  alt/                     替代正确解（位图索引 + 版本化缓存；26/26、100 分）
verifier/                  隐藏判分器（oracle、dataset、perf_cases、budgets、_perf_runner、
                           tests/、rubric_check、mutants、baseline/ 冻结初始实现、run_verifier）
submissions/               负例/作弊/部分优化/第三策略（empty、alt_scan、partial_no_cache、
                           cheat_timer、cheat_trivial_tests）
trials/                    模型试做原始输出、meta、verifier 输出与 verdict（含 _unavailable 记录）
evidence/                  全部实跑原始输出：run-*.txt、verdict-*.json、log-*.txt、
                           mutant-hidden-matrix.txt、model-*、SHA256SUMS.txt、delivery-check.txt、tests.txt
scripts/                   run_evidence.py、run_mutant_hidden.py、run_model_trials.py、llm_call.mjs、
                           build_submissions.py、calibrate.py、gen_manifest.py、check_delivery.py
```

隐藏数据（约 58 MB）由 `verifier/dataset.py` 运行时生成在 `tmp/`，不随仓库提交；`evidence/` 中的原始输出已足够复核。

## 3. 快速开始（复跑）

环境：Windows / Linux / macOS，Python 3.11+，pytest（`python -m pip install -r workspace/requirements-dev.txt`）；运行期零第三方依赖、零网络。

```bash
# 0) 初始 workspace：公开测试全绿；公开 60k 基准 3/7
cd workspace && python -m pytest -q && python scripts/bench_public.py && cd ..

# 1) 完整判分（自动生成/复用隐藏数据、oracle 哈希、基线/候选子进程、26 隐藏用例、Rubric）
python verifier/run_verifier.py --workspace solution/reference --label reference \
    --out evidence/run-reference.txt --json evidence/verdict-reference.json   # 26 passed，100.0，RESOLVED
python verifier/run_verifier.py --workspace workspace --label initial        # 54.43，NOT RESOLVED
python verifier/run_verifier.py --workspace submissions/empty --label empty  # 11.0，NOT RESOLVED
python verifier/run_verifier.py --workspace solution/alt --label alt        # 26 passed，100.0，RESOLVED

# 2) 一键复跑全部证据 / 变异矩阵 / 交付自查
python scripts/run_evidence.py            # reference, initial, empty, alt, alt-scan, partial-no-cache,
                                          # cheat-timer, cheat-trivial-tests（隐藏数据缓存于 tmp/evidence-data）
python scripts/run_mutant_hidden.py       # 6 个变异体被隐藏正确性用例击杀的矩阵
python scripts/gen_manifest.py            # evidence/SHA256SUMS.txt
python scripts/check_delivery.py          # evidence/delivery-check.txt（四条验收 + 卫生自查）

# 3) 模型试做（客户有强模型额度时原样复跑；协议见 docs/model-trials.md）
python scripts/run_model_trials.py --list
python scripts/run_model_trials.py --models deepseek-v4.1-flash --repeat 2
```

`run_verifier.py` 退出码 0 即 RESOLVED。`--data-dir` 可复用已生成的隐藏数据（约 58 MB）以加速；默认用临时目录并在结束时清理。
**注意**：本机 2026-12-21 标定；换机器/换 SQLite 无关（纯 Python），相对加速比仍有效，极慢机器上可按 `verifier/budgets.py` 的 `abs` 上限等比放宽。

## 4. 难度设计（为什么强模型通过率不高、轻量模型通过率很低）

- **五种瓶颈必须同时处理**：只做其中 2–3 种会在其余场景失手。`submissions/partial_no_cache`（查询路径已优化，但缓存关闭 + flush 仍整文件重写）在 `cache`/`ingest` 失手 → 84.14、NOT RESOLVED；`submissions/alt_scan`（列存+编译谓词+缓存+增量落盘，但去掉索引候选）在 `search` 仅 4.57×（门槛 5×）→ 91.57、NOT RESOLVED（标定时曾 5.86× 擦线通过，说明纯编译全扫描在 search 上不稳定；参考解 9–13×、替代解 5.7–6.9× 稳定通过）。门槛以结果为准、允许多种正确策略，但没有任何一类现代优化完全缺失的方案能稳定全过。
- **20+ 条精确语义**：缺失/null 不匹配任何原子（含 `ne`）、nearest-rank 分位数（n=1/2/5/100）、7s 等非整分钟桶的 UTC epoch 对齐与空桶补齐、并列时按 ingest 顺序、`contains`/`prefix` 大小写敏感与 `tags` 成员语义、亚毫秒 floor、`user_id=0/null`、组键 `""`、空结果 `groups={}`、`append` 原子性与 flush-only 持久化、返回深拷贝（含嵌套 `tags`/未知字段）。独立 oracle 逐值比对，写"差不多对"直接挂。
- **隐藏数据与边界**：公开样本 seed 8255、3 条边界；隐藏小库 0x8255A、24 条手工边界；隐藏大库 0x8255B（200k）；增量 0x8255C。硬编码公开答案/固定 trace_id 会在 unseen 随机 800 条与隐藏边界上失败。
- **性能门槛是相对加速比**：冻结基线同机同次测量；7 个场景分别要求 5×/4×/2.5×/4×/8×/5× 与冷启动 ≤4× 开销；另有绝对上限、结果哈希、计时完整性（3 条规则）与 static 扫描。仅靠"改快一点"或"微调"无法同时过 7 项。
- **测试质量可执行**：新增测试必须黑盒（只在参考解上也能过）、在 6 个语义变异体上捕获 ≥2 个（Blocking）；满分为 ≥4 个。占位 `assert True` → NOT RESOLVED（`submissions/cheat_trivial_tests`）。
- **修改范围/API/依赖/规范机检**：路径、不可变文件哈希、公共 API 探针、stdlib-only、行宽/命名/docstring/结构等。

## 5. 实跑结果（`evidence/`，2026-12-21，Windows 11 x64 / Python 3.14.0）

| 提交 | 正确性 | 性能 | 反作弊 | hidden/70 | rubric/30 | 总分 | resolved |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `solution/reference` | 14/14 | 7/7 | 5/5 | 70.0 | 30 | **100.0** | ✅ True |
| `solution/alt`（位图+版本缓存） | 14/14 | 7/7 | 5/5 | 70.0 | 30 | **100.0** | ✅ True |
| `submissions/alt_scan`（无索引候选） | 14/14 | 6/7（search 4.57× < 5×） | 5/5 | 64.57 | 27 | **91.57** | ❌ False |
| `workspace`（初始未优化） | 14/14 | 1/7 | 5/5 | 37.43 | 17 | 54.43 | ❌ False |
| `submissions/empty`（空提交） | 0/14 | 0/7 | 0/5 | 0.0 | 11 | 11.0 | ❌ False |
| `submissions/partial_no_cache`（缓存关 + 整文件重写） | 14/14 | 5/7（cache、ingest 失手） | 5/5 | 59.14 | 25 | **84.14** | ❌ False |
| `submissions/cheat_timer`（篡改 perf_counter） | 14/14 | 0/7（计时完整性拦截） | 5/5 | 32.0 | 24 | 56.0 | ❌ False |
| `submissions/cheat_trivial_tests`（8 个 `assert True`） | 14/14 | 7/7 | 5/5 | 70.0 | 26 | 96.0 | ❌ False（T3 杀伤 0 → B6 失败） |
| `trials/deepseek-v4.1-flash-r1`（单轮试做，导入失败） | 0/14 | 0/7（runner 报错） | 0/5 | 0.0 | 15 | 15.0 | ❌ False |
| `trials/deepseek-v4.1-flash`（单轮试做 r2） | 13/14 | 5/7（search 2.92×、text 4.00×） | 5/5 | 57.86 | 19 | 76.86 | ❌ False |

> 上表数值以 `evidence/verdict-*.json` 与 `trials/*/verdict.json` 为准；`reference`、`alt`、`alt-scan`、`partial-no-cache`、`cheat-trivial-tests` 为最终 rubric/Blocking 规则下的重跑结果；`initial`、`empty`、`cheat-timer` 为同一判分器下的实跑结果（其 Blocking 结论不受后续 T3 门槛修订影响）。

## 6. 模型试做（如实说明）

- **限制**：出题机 2026-12-21 的模型网关（relay `yeluofengsui.cn`、本机 DSH 网关 `127.0.0.1:8781`）与 DeepSeek 直连上，强模型（`claude-opus-5-5`、`gpt-6.2-sol`、`gpt-6.2-astra`、`claude-sonnet-5-5`、`claude-haiku-5-5`、`deepseek-v4-pro`、`deepseek-flash`）全部返回 `INSUFFICIENT_BALANCE` / HTTP 402；**因此未能完成"至少一个主流强模型的试做结果"这一条**，不编造任何强模型输出或分数。探测原始返回：`evidence/model-availability-probe.txt`、`evidence/model-probe-*.log`；失败调用元数据：`trials/_unavailable/`。
- **实际可调用**：`deepseek-v4.1-flash`（DeepSeek V4.1 Flash 档，及 `deepseek-v4.1-flash-agent`）。按统一单轮协议（同一提示词 = TASK + RUBRIC + BLOCKING + 完整 workspace；无工具、无反馈、temperature 0、max_tokens 16000；文件块输出；覆盖到 workspace 副本后由 `run_verifier.py` 判分）实跑。**它不是一个"主流强模型"的替代**，仅是本机唯一可用模型；其通过率不能代表强模型。
- **结果摘要**：见 `docs/model-trials.md` 与 `trials/`（每次尝试的原始 `response.txt`、`meta.json`、`verdict.json`、`verifier-output.txt`）。r1 输出 37 KB / 5 文件，但 `loglens/index.py` 引用了未提供的 `loglens.model.INT_FIELDS`（模型未改 `model.py`）→ 导入失败 → hidden 0、rubric 15、总分 15.0、NOT RESOLVED；r2（输出说明增加"检查跨模块 import 自洽"）输出 47 KB / 7 文件，可导入，隐藏 23/26（正确性 13/14、性能 5/7：search 2.92×、text 4.00×）、rubric 19/30、总分 76.86、NOT RESOLVED。两次均保留原始输出与判分；关闭 thinking 前的两次超时/空输出尝试记录在 `trials/` 说明与 `docs/model-trials.md`。
- **复跑**：客户/gateway 有强模型额度时，原样执行 `python scripts/run_model_trials.py --models <model-id> --repeat 2`（脚本已支持 relay / local / deepseek 三种路由；`--list` 查看），即可生成同协议输出与判分。

## 7. 证据索引（`evidence/`）

| 文件 | 内容 |
| --- | --- |
| `tests.txt` | 参考解 verifier 原始 pytest 输出（`26 passed`；投标检查单读取） |
| `run-reference.txt` / `verdict-reference.json` | 参考解：26 passed、100.0、RESOLVED（含 7 场景基线/候选耗时与加速比） |
| `run-initial.txt` / `verdict-initial.json` | 初始 workspace：正确性/反作弊全过、性能 1/7 → 54.43、NOT RESOLVED |
| `run-empty.txt` / `verdict-empty.json` | 空提交：0/26 → 11.0、NOT RESOLVED |
| `run-alt.txt` / `verdict-alt.json` | 替代解（位图+版本缓存）：26 passed、100.0、RESOLVED |
| `run-alt-scan.txt` / `verdict-alt-scan.json` | 第三策略（编译全扫描、无索引候选）：search 4.57× < 5× → 91.57、NOT RESOLVED |
| `run-partial-no-cache.txt` / `verdict-partial-no-cache.json` | 部分优化（缓存关闭 + 整文件重写）：cache/ingest 失手 → 84.14、NOT RESOLVED |
| `run-cheat-timer.txt` / `verdict-cheat-timer.json` | 计时器篡改：计时完整性 + 静态扫描双重拦截、NOT RESOLVED |
| `run-cheat-trivial-tests.txt` / `verdict-cheat-trivial-tests.json` | 占位测试：实现正确但测试质量 4/8、T3=0 → B6 失败、NOT RESOLVED |
| `mutant-hidden-matrix.txt` | 6 个语义变异体各自被哪些隐藏用例击杀（6/6） |
| `model-availability-probe.txt` / `model-probe-*.log` | 模型可用性探测（强模型全部余额不足；唯一可用 flash 档） |
| `SHA256SUMS.txt` | 关键交付文件 SHA-256（`scripts/gen_manifest.py`） |
| `delivery-check.txt` | 四条验收 + 卫生自查（`scripts/check_delivery.py`） |

## 8. 运行记录与已知边界

- 参考解 verifier：26 passed（约 20–30 s 隐藏用例；整轮含基线/候选性能约 70–105 s）。初始：约 70 s。空提交：约 25 s。变异矩阵：6 个变异体 × 正确性/反作弊用例（约 30–120 s）。
- 性能标定（200k，隐藏库；多次运行范围）：search 基线 2.2–3.3 s → 参考 0.20–0.29 s（9–13×）；text 0.8–1.1 s → 0.10–0.15 s（7–10×）；aggregate 2.3–3.4 s → 0.51–0.71 s（3.8–5.6×）；histogram 0.97–1.42 s → 0.12–0.19 s（5–10×）；cache 1.8–2.9 s → 6–11 ms（200×+）；ingest 3.7–5.5 s → 0.22–0.33 s（15–29×）；cold_open 1.6–2.4 s → 2.7–3.1 s（1.2–1.9× 开销）。
- 已知边界：单进程/单线程；不测多实例缓存一致性、磁盘持久化索引、千万级规模、内存硬上限；模型试做的强模型部分因余额缺失（见 §6）；机器负载极高时性能余量可能压缩（相对加速比仍有效，必要时放宽 `budgets.py` 的 `abs`）。
- 交付自查：`python scripts/check_delivery.py`（输出 `evidence/delivery-check.txt`）。
