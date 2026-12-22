# ClawHunt #23266 · EDDY 流处理引擎 · Performance Optimization（专家）题包

**一句话选题**：在一个可正确运行的事件时间流处理引擎 **EDDY**（去重 + 滚动窗口聚合与迟到修正 + 流-流连接归因）上，定位并消除 5 类性能/内存瓶颈（线性去重、全量窗口/连接扫描、窗口重算、全量事件留存），在**逐事件 8 步输出顺序完全不变**的前提下达到 ≥8× 加速（参考解 ~65×）并把状态压到随水位有界，同时交付可执行的 100 分制 Rubric、4 条 Blocking Criteria、独立隐藏 verifier、3 个语义缺陷注入与强模型试做判分。

- **交付仓库**：https://github.com/laisy25/clawhunt-23266-eddy-stream （public）
- **交付形式**：一道完整的「流处理引擎 · Performance Optimization · 专家」题（Harbor 格式），不是业务系统
- **来源与授权**：全部原创，无第三方代码/数据/素材/真实用户数据；代码 MIT、文档 CC BY 4.0、合成数据 CC0（见 `SOURCES_AND_LICENSES.md`）
- **环境**：Python ≥3.10（参考 3.14）、pytest 9.2.0、ruff 0.17.6；运行期零第三方依赖

## 一、验收对照（客户 4 条）

| 验收原文 | 交付物 | 证据 / 判分 |
| --- | --- | --- |
| 1. 一道完整的「流处理引擎·Performance Optimization」题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | `TASK.md` / `harbor/instruction.md`（任务）；`harbor/environment/`（Dockerfile + starter 工作区）；`harbor/solution/`（优化参考解 + 回归测试 + `solve.sh`）；`RUBRIC.md`；`BLOCKING_CRITERIA.md`；`harbor/tests/`（Harbor verifier 入口 + 独立 oracle + 隐藏用例/负载/golden + 3 个注入缺陷） | 参考解 verifier **100/100、resolved=true**（`evidence/verifier_reference.json`）；基线 **53/100、reward=0**（`evidence/verifier_baseline.json`）；`tests.txt` 30 passed（22 公开 + 8 新增）；`evidence/verifier_reference.txt` |
| 2. Rubric 准确可执行，覆盖代码质量、测试质量、修改范围、代码规范 | `RUBRIC.md` 7 维 100 分：正确性 35 / 性能 25 / 状态有界 10 / **代码质量 10** / **测试质量 10** / **修改范围 5** / **代码规范 5**；每项给判定函数、反例、参考解实测 | `harbor/tests/verifier/{quality_check,style_check,scope_check,run_verifier}.py` 全部可执行；参考解 100、基线 53、强模型试做 95（仅修改范围 0）；证据 `evidence/verifier_*.json`、`evidence/mutants.txt`（3/3 缺陷被参考测试捕获） |
| 3. 附至少一个主流强模型试做结果（输出与判分） | `MODEL_TRIAL.md`、`evidence/model_trial/`：提示原文、模型报告、提交代码与 diff、题包 verifier 判分、回滚复评 | DeepSeek V4.1 Flash（agent 模式，~18 分钟）：正确性 30/30、加速 79.4×、内存 1.98/4.17 MB、测试质量 10（20 测试/3 缺陷全捕获）；原样提交 95/100 因越界改 `pyproject.toml` → **reward 0**；回滚该行后 **100/100、resolved=true**。判分见 `evidence/model_trial/verifier_result.json` / `reverted_pyproject_result.json` |
| 4. 附来源与授权说明 | `SOURCES_AND_LICENSES.md`、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`identify.py`、`evidence/identify*.txt`、`evidence/MANIFEST.sha256` | 全原创；授权明确覆盖 AI 训练、评测与改写加工；无真实生产数据/凭证/隐私；`identify.py --check`：打包时点 25 个既有交付、3,257 个文件哈希比对，**0 实质重复**（`evidence/identify_check.txt`） |

## 二、题目设计：难在哪

EDDY 消费乱序到达的曝光/点击事件流，做三件互相耦合的事，且**输出顺序被逐事件 8 步算法钉死**（`harbor/environment/workspace/docs/SEMANTICS.md`）：

1. **去重**：按 `event_id`，TTL 以水位计（`W + dedup_ttl`），重复事件**不推进水位**；过期后同 id 重放算新事件。
2. **滚动窗口**：迟到事件在 `end` 后、`end+allowed_lateness` 前被接受并触发**累计重发**（version 2/3/…）；关闭后丢弃；窗口关闭与否不影响它进入连接缓冲。
3. **流-流连接**：点击在 `W >= click.ts + join_grace` 时结算，匹配缓冲中同 user、`[ts-lookback, ts]` 内 `(ts, event_id)` 最早的曝光；迟到曝光只要在结算前到达且未过 `expiry` 仍可匹配；expiry 与窗口关闭互不干扰。
4. **状态有界**：只保留仍可能影响未来输出的状态；全量事件日志/全量 id 表/全量窗口表都不允许。
5. **测试质量**：做题者新增的 `tests/test_optimized.py` 必须能抓出 3 个注入语义缺陷中的 ≥2 个（不是"跑通即得分"）。

基线是"直观正确但昂贵"的实现：线性查重、每条事件扫全部窗口/曝光/待结算点击、窗口发射时重扫原始事件、每次点击结算全量扫描曝光、保留全量 `_event_log`。参考解改为：`dict` + 队列/堆做去重、增量窗口聚合 + `(wstart, campaign)` 发射堆 + 关闭堆、每用户有序曝光表（`bisect`）+ 过期堆、待结算点击堆（`(ts, id, 到达序)`）。

## 三、目录结构

```
clawhunt-23266/
├── README.md                    本文件
├── TASK.md                      题面（= harbor/instruction.md）
├── MODEL_TRIAL.md               强模型试做摘要
├── RUBRIC.md                    100 分制可执行 Rubric（7 维）
├── BLOCKING_CRITERIA.md         4 条硬闸门 + 阈值校准 + 判定表
├── SOURCES_AND_LICENSES.md      来源、授权、可追溯性与未实跑项
├── LICENSE / LICENSE-DOCS.md    MIT（代码）/ CC BY 4.0（文档）
├── identify.py                  内容指纹 + 跨交付去重
├── pytest.ini                   包级测试配置（testpaths=tests）
├── tests/test_package.py        包级验收测试（四部分/Manifest/证据/试做/授权）
├── scripts/run_local_check.py   一键本地复跑（pytest/ruff/bench/verifier/identify）
├── evidence/                    原始输出与证据（INDEX.md 索引 + MANIFEST.sha256）
│   ├── tests.txt                参考解 pytest（22 + 8 = 30 passed）与 ruff
│   ├── bench.txt                参考解 vs 基线 bench（12k/join_heavy/30k/90k）
│   ├── verifier_reference.json  参考解 100/100（resolved=true, reward=1）
│   ├── verifier_baseline.json   未修改基线 53/100（resolved=false, reward=0）
│   ├── golden_crosscheck.txt    13 个 golden 摘要（基线 == 参考解）
│   ├── mutants.txt              3 个注入缺陷均被参考测试捕获
│   ├── model_trial/             强模型试做：提示/报告/提交/diff/判分/回滚复评
│   ├── identify.txt / identify_check.txt
│   └── MANIFEST.sha256          evidence 文件哈希
└── harbor/                      Harbor 1.4 题包（schema_version = "1.4"）
    ├── task.toml                元数据 + verifier/agent/environment 配置
    ├── instruction.md           下发给做题者的题面
    ├── environment/
    │   ├── Dockerfile           python:3.12-slim + pytest 9.2.0 + ruff 0.17.6
    │   └── workspace/           starter：eddy/、tests/、bench/、docs/、README、pyproject
    ├── solution/
    │   ├── solve.sh             把参考解复制进 /app
    │   ├── eddy/                优化引擎（__init__.py/config.py/engine.py）
    │   └── tests/test_optimized.py   参考回归测试（8 项，3 缺陷全捕获）
    └── tests/
        ├── test.sh              verifier 入口 → /logs/verifier/reward.txt + rubric.json
        └── verifier/            run_verifier.py、oracle.py、hidden_cases.py、
                                 hidden_spec.py、workloads.py、baseline_eddy/、
                                 faults/（3 个注入缺陷）、quality/style/scope_check.py、
                                 manifest.json
```

## 四、本机实测（Windows 11 x64 / Python 3.14.0 / 单核）

| 场景 | 未修改基线 | 参考解 | 强模型试做（DeepSeek V4.1 Flash） |
| --- | --- | --- | --- |
| `default` 12,000 条（bench median） | 2.41 s（~4.8k events/s） | 0.054 s（~227k events/s，≈45×） | 0.048 s（≈55× 自测） |
| 隐藏 timing 15,000 条（verifier） | 4.42–5.04 s | **0.068 s（≈65×）** | **0.057 s（≈79×）** |
| 16k→64k 规模比 | 4.13× | 4.0–4.4× | 4.15–4.31× |
| memory 30k / 90k 峰值（tracemalloc） | 14.99 / 43.56 MB | **1.99 / 4.18 MB** | **1.98 / 4.17 MB** |
| 隐藏正确性（30 例 + 12 摘要 + 公开 22） | 全过 | 全过 | 全过 |
| 代码质量 / 测试质量 / 修改范围 / 规范 | 8 / 0 / 5 / 5 | **10 / 10 / 5 / 5** | **10 / 10 / 0 / 5** |
| verifier 总分 | **53/100**（reward 0） | **100/100**（reward 1） | **95/100**（reward 0；越界改 `pyproject.toml`） |
| 回滚越界一行后的复评 | — | — | **100/100**（reward 1） |

阈值（`hidden_spec.py` / `BLOCKING_CRITERIA.md`）：加速 ≥8× 且中位 ≤1.2 s；规模比 ≤5.0；30k 峰值 ≤8 MB、90k ≤12 MB；正确性与 12 个输出摘要零容差。参考解余量：时间 17×、加速门槛 8×、内存 2.3×、规模比 ~15%；基线被 3 条性能/内存闸门拦下，试做被修改范围闸门拦下。

## 五、复跑

```bash
# 0) 包级验收（四部分/Manifest/Rubric/证据/试做/授权；约 5 s）
python -m pytest -q

# 1) 一键复跑：复制 starter → 应用参考解 → pytest/ruff/bench/verifier/identify → 写 evidence/（约 80 s）
python scripts/run_local_check.py
#    追加未修改基线的 verifier（约 +5 min；基线慢是预期的）
python scripts/run_local_check.py --with-baseline

# 2) 单独看参考解（在临时副本里）
cp -r harbor/environment/workspace /tmp/eddy-ref && cp harbor/solution/eddy/* /tmp/eddy-ref/eddy/ \
  && cp harbor/solution/tests/test_optimized.py /tmp/eddy-ref/tests/
cd /tmp/eddy-ref && python -m pytest -q            # 30 passed
python bench/bench.py --profile default --repeat 3
python bench/bench.py --profile memory --events 90000 --memory

# 3) 隐藏 verifier（对任意工作区副本；与 Harbor 中 tests/test.sh 同一入口）
python harbor/tests/verifier/run_verifier.py --submission /tmp/eddy-ref \
  --out /tmp/rubric.json --reward-dir /tmp/reward

# 4) Harbor（需 Docker；本机未实跑，见下）
harbor run -p harbor -a oracle        # 参考解应 reward=1
harbor run -p harbor -a <agent> -m <model>
```

依赖：Python ≥3.10、pytest、ruff（可选，自检用）；运行期零第三方依赖。Harbor 环境为 `python:3.12-slim` + `pytest==9.2.0` + `ruff==0.17.6`，`environment.network_mode = "no-network"`，`workdir = "/app"`。

### 验收方一步判定（4 条验收各一条命令 + 期望输出）

| 验收 | 一步命令 | 期望输出（本机实测） |
| --- | --- | --- |
| 1. 完整题（任务/环境/参考解/Rubric/Blocking） | `python -m pytest -q` | `7 passed`（`tests/test_package.py`：四部分、Harbor 结构、Manifest、Rubric、证据、试做、授权）；再看 `evidence/verifier_reference.json` 的 `rubric_score = 100.0`、`resolved = true` |
| 2. Rubric 可执行（代码质量/测试质量/修改范围/代码规范） | `python scripts/run_local_check.py --with-baseline`（约 6 分钟；不想等基线可去掉 `--with-baseline`，约 80 s） | 末尾：`pytest(public) rc=0; pytest(optimized) rc=0; pytest(all) rc=0; ruff rc=0`、`verifier(reference) rc=0` → `rubric=100.00/100 resolved=True reward=1`、`verifier(baseline) rc=0` → `rubric=53.00/100 resolved=False reward=0`；`evidence/mutants.txt` 3/3 `caught : YES` |
| 3. 强模型试做（输出+判分） | `python -m pytest -q -k "model_trial or evidence"` | `2 passed`；`evidence/model_trial/verifier_summary.txt`：原样 `95/100 resolved=False`（`scope_changed=['pyproject.toml']`、performance 25、test_quality 10）、回滚后 `100/100 resolved=True`；`verifier_result.json` / `reverted_pyproject_result.json` 为原始判分 |
| 4. 来源与授权 | `python identify.py --check` 与 `python -m pytest -q -k "sources or manifest"` | `identical-content matches: 0 (substantive: 0)`、`no substantive overlap`；`2 passed`；`SHA256SUMS` 锁定关键文件哈希 |

**版本锁定**：本仓库以 tag **`v1.0`** 标识本次交付（`git rev-parse v1.0` 得 commit hash；`SHA256SUMS` 为关键文件 SHA-256 清单，`evidence/MANIFEST.sha256` 为 evidence 清单）。**工作量与交付口径**：⑥ 的 2.12 人日是**已累计完成**的工作量（题目/基线/verifier/参考解/试做/证据/发布；题包与证据随本仓库即交），⑦ 的"中标后 1 天内"指**打包移交 + 1 轮小改**的交付窗口，二者不冲突。

## 六、Harbor 打包与未实跑项（如实）

- 按 Harbor 官方文档 schema 1.4 组织：`instruction.md`、`task.toml`、`environment/Dockerfile` + `workspace/`、`solution/solve.sh`、`tests/test.sh`（→ `/logs/verifier/reward.txt` 与 `rubric.json`；shared verifier 模式，任务运行后在工作区 `/app` 上判分）。
- **本机未安装 Docker**：`environment/Dockerfile` 构建、`harbor run`、Linux 容器内 `tests/test.sh` 的路径与权限均**未实跑**；`task.toml` 按 Harbor 1.4 文档填写，首次接入建议先 `harbor run -p harbor -a oracle` 冒烟确认。本地等价验证用同一个 `run_verifier.py` 在 Windows/Python 3.14 上完成（`evidence/` 全部来自实跑）。
- 强模型试做未走 Harbor 容器（在隔离目录用同一 starter + 同一题面完成，并由同一 verifier 判分）；详见 `MODEL_TRIAL.md` 与 `SOURCES_AND_LICENSES.md` §5。

## 七、已知局限与边界

- **单题**：客户"分布广"是组合层面的需求；本单按 `#14253` 只交「流处理引擎 · Performance Optimization · 专家」一题，不覆盖同批其他领域。
- **单模型试做**：仅 DeepSeek V4.1 Flash（本机网关余额限制，GPT-6.2 / Claude 5.5 等不可用）；单次运行约 18 分钟。试做结果证明可解且判分有区分度，不构成多模型难度曲线。
- **oracle 同源**：隐藏 `oracle.py` 与公开 `tests/reference_oracle.py` 是同一可执行规格（公开副本供做题者自检；隐藏副本受保护、做题者不可导入）。题目考的是"优化不改语义"，不是"猜语义"；语义由 `docs/SEMANTICS.md` + 公开 oracle 完整给出。
- **未规定边界**：`(ts, event_id)` 完全相同的两次曝光（仅可能出现在 TTL 过期后重放同 id 且改写 payload 的极端情形）按"先到者胜出"；考例未使用该未定义 tie（参考解与 oracle 已按到达序对齐；试做模型也如此处理）。
- **主机差异**：阈值按本机校准并留余量（见 `BLOCKING_CRITERIA.md`）；`memory` 的 `tracemalloc` 峰值对同一实现可复现；极慢机器上绝对耗时 1.2 s 仍有约 17× 余量。
- **基线 verifier 耗时**：未修改基线跑完整 verifier 约 4–5 分钟（内存负载上 `tracemalloc` + 全量留存很慢）；参考解约 35 s；属预期。
- **参考 `tests/test_optimized.py` 为 8 项**（3 缺陷 3/3 捕获、22 条 assert），非穷举；强模型试做写了 20 项（3 缺陷 3/3 捕获、22 条 assert），说明测试质量分档可区分。

## 八、来源与授权（摘要）

- 题面、语义契约、基线、独立 oracle、负载生成器、隐藏 verifier、参考解、测试、Rubric、Blocking、文档、证据**全部原创**；未使用第三方代码/数据/图片/模型/真实用户数据；无凭证/隐私。
- 授权：代码 **MIT**（`LICENSE`）；文档/题面/Rubric/Blocking/证据叙述 **CC BY 4.0**（`LICENSE-DOCS.md`）；合成数据与输出 **CC0**。明确覆盖 **AI 模型训练、评测与改写加工**、商业使用与再分发（署名即可）。
- 可追溯：`python identify.py` 内容指纹；`evidence/MANIFEST.sha256` 全量哈希；`identify.py --check` 与打包时点 25 个既有交付、3,257 个文件比对 0 实质重复（`evidence/identify_check.txt`）。
- 详见 `SOURCES_AND_LICENSES.md`；全部实跑原始输出见 `evidence/INDEX.md`。
