# ClawHunt #23220 · EMBER 微型自动微分框架 · Performance Optimization（专家）题包

**一句话选题**：把一个「每个乘加创建一个标量节点 + 全局操作记录永不清理」的纯 Python
自动微分训练框架，在公开 API 与数值语义逐条不变的前提下，优化到 8×+ 训练吞吐（参考解
约 100×、0.05 s / 12 步）并把 900 步训练内存从 64 MB 压到 0.05 MB；交付 Harbor 1.4
题包、7 维 100 分可执行 Rubric、4 条 Blocking、3 个注入缺陷、12 个隐藏摘要与强模型试做判分。

- **交付仓库**：https://github.com/laisy25/clawhunt-23220-ember-ml-framework（公开）
- **相关作品**：#23266 EDDY 流处理引擎、#22908 Lumen 编译器、#23100 Kestrel 虚拟机、
  #23080 浏览器引擎、#8246–#8255 系列（GitHub laisy25）
- **交付时间**：中标后 1 天内（题包、证据与试做均已就绪，可即时验收；含 1 轮小改）
- **来源授权**：全原创，无第三方素材/真实数据/凭证；代码 MIT + 文档 CC BY 4.0 + 合成数据
  CC0（覆盖训练/评测/改写）；`identify.py --check` 与既有 30+ 个交付 0 实质重复。

## 一、验收对照（客户 4 条）

| 验收原文 | 交付物 | 证据 / 判分 |
| --- | --- | --- |
| 1. 一道完整的「机器学习框架·Performance Optimization」题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | `TASK.md` / `harbor/instruction.md`（任务）；`harbor/environment/`（Dockerfile + starter）；`harbor/solution/`（参考解 + 回归测试 + `solve.sh`）；`RUBRIC.md`；`BLOCKING_CRITERIA.md`；`harbor/tests/`（隐藏 verifier + 3 缺陷） | 参考解 verifier **100/100、resolved=true、reward=1**（`evidence/verifier_reference.json`）；基线 **54/100、reward=0**（`evidence/verifier_baseline.json`）；`tests.txt`：22 公开 + 9 回归 = 31 passed、ruff 全过；`test_four_parts_present`、`test_harbor_task_definition` |
| 2. Rubric 准确可执行，覆盖代码质量、测试质量、修改范围、代码规范 | `RUBRIC.md` 7 维 100 分：正确性 35 / 性能 25 / 状态有界 10 / **代码质量 10** / **测试质量 10** / **修改范围 5** / **代码规范 5**；每维给出判定函数、阈值、参考/基线实测；`quality_check.py`、`style_check.py`、`scope_check.py`、3 个注入缺陷 | 参考解 100、基线 54（正确 35 + 质量 9 + 范围 5 + 规范 5）、试做见 `MODEL_TRIAL.md`；`evidence/mutants.txt`：3/3 缺陷被参考解测试捕获；`test_rubric_documents_match_thresholds`、`test_evidence_and_verdicts` |
| 3. 附至少一个主流强模型试做结果（输出与判分） | `MODEL_TRIAL.md`、`evidence/model_trial/`（实际提示、模型报告、提交代码/测试、diff、判分 JSON、provenance） | DeepSeek V4.1 Flash（agent 模式）约 18 分钟隔离单次试做：**100/100、resolved=true、reward=1**（192.14×、0.026 s、3.43×、0.036/0.052 MB、3/3 缺陷）；见 `MODEL_TRIAL.md`；`test_model_trial_artifacts_and_scores` |
| 4. 附来源与授权说明 | `SOURCES_AND_LICENSES.md`、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`identify.py`、`SHA256SUMS`、`evidence/MANIFEST.sha256` | 全原创；无真实数据/凭证；授权明确覆盖 AI 训练、评测与改写加工；`identify.py --check` 0 实质重复；`test_sources_license_and_originality` |

## 二、题目设计：难在哪

**基线（正确但慢且泄漏）**：`ember/scalar.py` 把每个标量乘加变成 `Scalar` 节点并追加到
全局 `_TAPE`（永不清空）；`nn.py` 的线性层逐元素拼标量链；`losses.py` 走标量链；
`optim.py` 逐标量更新；`evaluate` 也建图。默认 12 步负载约 3.4 s（独立进程）/ 5–19 s
（同一进程多轮，泄漏令 GC 变慢），小模型 300→900 步内存 21.5→63.9 MB。

**任务**：保持 `docs/SPEC.md` 的 6 个公开 API、数值公式、`random.Random` 调用顺序、
异常类型与返回结构逐条不变，把训练吞吐与状态有界同时做到。参考解要点：

1. `Tensor` 改为平铺行优先 `list[float]`（`__slots__` 8 字段），`+`/`*` 用 `zip` 紧循环；
2. `matmul` 用列切片 + `sum(map(mul, row, col))`（保持 k 递增累加顺序，与 oracle 差异
   ~1e-15）；反向 `dA = G @ B^T`、`dB = A^T @ G` 均用同一内核；
3. 线性层融合成单节点：前向 `sum(map(mul, x_row, w_row)) + b`，反向一次算 `dW`、`db`、
   `dx`（不再物化中间 matmul/add 节点）；
4. softmax+交叉熵融合：概率只算一次，前向 `log(sum exp) - (logit_y - max)`，反向
   `(p - onehot)/n` 直接写入 logits 梯度；
5. 反向只在**局部**字典持有当前步梯度，叶子累计梯度随 `zero_grad()` 清空；无全局
   `_TAPE`、无跨步缓存 —— 900 步峰值 0.05 MB；
6. `SGD` 原地更新，动量缓冲与 oracle 同式 `v = m*v + g; p = p - lr*v`。

**隐藏 verifier**（`harbor/tests/verifier/run_verifier.py`）：
范围（9 文件 SHA-256 + 导入/调用白名单）→ 正确性（11 项 API 契约 + 9 项梯度专项 +
13 个隐藏训练用例 + 22 项公开测试）→ 性能（基线同机实测：≥8×、≤1.2 s、12→48 步
≤5.0×；每个输出对 oracle 容差比对 + 12 个摘要）→ 状态有界（300/900 步 tracemalloc
≤8/≤12 MB + 输出一致）→ 代码质量 → 测试质量（3 个注入缺陷捕获 ≥2）→ 代码规范。

**实测（本机 Windows 11 x64 / Python 3.14.0 / 单核）**：

| 场景 | 未修改基线 | 参考解 | 强模型试做 |
| --- | --- | --- | --- |
| 隐藏 timing（12 步，中位） | 4.97 s（verifier 同进程；独立进程 3.4 s；bench 3 次重复 6.44 s） | **0.052 s（95.09×）** | **0.026 s（192.14×）** |
| 12 → 48 步规模比 | —（慢到不测） | **3.51×** | **3.43×** |
| memory 300 / 900 步峰值 | 21.5 / 63.9 MB | **0.037 / 0.052 MB** | **0.036 / 0.052 MB** |
| 公开测试 / 隐藏正确性 | 22/22 绿 / 全过 | 22/22 绿 / 全过 | 22/22 + 61 passed / 全过（11+9+13） |
| 代码质量 / 规范 / 范围 / 测试质量 | 9 / 5 / 5 / 0 | **10 / 5 / 5 / 10** | **10 / 5 / 5 / 10**（3/3 缺陷） |
| verifier 总分 / reward | **54/100 / 0** | **100/100 / 1** | **100/100 / 1**（一次通过） |

## 三、目录结构

```
clawhunt-23220/
├── README.md                    本文件
├── TASK.md                      题面（= harbor/instruction.md）
├── MODEL_TRIAL.md               强模型试做摘要
├── RUBRIC.md                    100 分可执行 Rubric（7 维 + 校准样本量 + 验收对照）
├── BLOCKING_CRITERIA.md         4 条硬闸门 + 阈值 + 判定矩阵
├── SOURCES_AND_LICENSES.md      来源、授权、可追溯性与未实跑事项
├── LICENSE / LICENSE-DOCS.md    MIT（代码）/ CC BY 4.0（文档）
├── identify.py                  内容指纹 + 跨交付去重
├── pytest.ini                   包验收 pytest 配置（testpaths=tests）
├── SHA256SUMS                   全部交付文件哈希（scripts/make_sha256sums.py 重建）
├── scripts/                     run_local_check.py、make_golden.py、check_golden.py、
│                                make_manifest.py、make_sha256sums.py
├── tests/test_package.py        包验收测试（四部分/Rubric/试做/授权/证据/硬件）
├── evidence/                    原始输出与证据（INDEX.md + MANIFEST.sha256）
│   ├── tests.txt / bench.txt / verifier_reference.json / verifier_baseline.json
│   ├── golden_crosscheck.txt（12 摘要 × oracle/基线/参考解）/ mutants.txt（3 缺陷）
│   ├── reward_reference/ · reward_baseline/
│   └── model_trial/             试做提示、报告、提交、diff、判分、provenance
└── harbor/                      Harbor 1.4 题包
    ├── task.toml                元数据 + verifier/agent/environment 配置
    ├── instruction.md           下发给做题者的题面
    ├── environment/
    │   ├── Dockerfile           python:3.12-slim + pytest 9.2.0 + ruff 0.17.6
    │   └── workspace/           starter：ember/（慢基线）、tests/（22 公开 + oracle）、
    │                            bench/（负载/基准）、docs/SPEC.md、README.md
    ├── solution/                参考解 ember/（6 模块）+ tests/test_optimized.py（9 项）+ solve.sh
    └── tests/
        ├── test.sh              verifier 入口 → /logs/verifier/reward.txt + rubric.json
        └── verifier/            run_verifier.py、oracle.py、hidden_cases.py、hidden_spec.py、
                                 golden.json、workloads.py、manifest.json、
                                 quality_check.py、style_check.py、scope_check.py、
                                 baseline_ember/、faults/（3 个注入缺陷）
```

## 四、复跑与验收方一步判定

```bash
# 0) 包验收（四部分/manifest/缺陷/Rubric/摘要/证据/授权；约 15 s）
python -m pytest -q

# 1) 一键本地复现（参考解 100/100、基线 54/100、12 摘要、3 缺陷、identify；约 6–8 分钟）
python scripts/run_local_check.py --with-baseline

# 2) 单独跑参考解/基线 verifier（提交副本放进临时目录即可）
python harbor/tests/verifier/run_verifier.py --submission <workspace 副本> \
  --out evidence/verifier_reference.json --reward-dir evidence/reward_reference
```

| 验收条 | 一步判定命令 | 期望输出 |
| --- | --- | --- |
| 1 完整题 | `python -m pytest -q -k "four_parts or harbor_task or manifest or rubric"` | `4 passed`；证据 `verifier_reference.json`：`rubric_score=100.0, resolved=true, reward=1.0` |
| 2 Rubric 可执行 | `python -m pytest -q -k "rubric or evidence"` | `2 passed`；`evidence/verifier_baseline.json`：54/100、`reward=0`；`mutants.txt` 3/3 捕获 |
| 3 强模型试做 | `python -m pytest -q -k "model_trial"` | `1 passed`；`evidence/model_trial/verifier_result.json` 与 `MODEL_TRIAL.md` 一致 |
| 4 来源授权 | `python -m pytest -q -k "sources or golden"` && `python identify.py --check` | `2 passed`；`substantive: 0`、`no substantive overlap`；`identify.txt` 指纹 |

## 五、环境与限制（如实）

- 本机 Windows 11 x64，**未安装 Docker**：`harbor/environment/Dockerfile` 未真实构建，
  `harbor/tests/test.sh` 未在 Harbor 容器内执行；全部判定由同一份
  `run_verifier.py` 在本机等价实跑（Python 3.14.0、pytest 9.2.0、ruff 0.17.6；镜像为
  Python 3.12 + 同版本 pytest/ruff）。未伪造 Docker 日志/镜像哈希；容器内实跑是唯一
  未验证环节（正确性容差 1e-7 与 6 位小数摘要对 1 ulp 差异不敏感，预计一致）。
- 强模型试做：单模型（DeepSeek V4.1 Flash）、单次运行；网关其它强模型不可用，未做横向对比。
- 基线计时对同进程多轮运行敏感（泄漏使 GC 变慢）：verifier 内基线中位 4.97 s，独立
  进程约 3.4 s，`bench --repeat 3` 因跨重复累积为 6.44 s；各口径下参考解加速均远超
  30× 满分档，不影响判定。
- `bench/workload.py` 与隐藏 `workloads.py` 同源不同参数；隐藏 seed/形状/步数/阈值在
  `hidden_spec.py`，不下发到 starter。

## 六、版本锁定

- 公开仓库：`https://github.com/laisy25/clawhunt-23220-ember-ml-framework`
- tag **`v1.0`**，commit 见仓库 `git log`；`SHA256SUMS` 锁定全部交付文件（`scripts/make_sha256sums.py` 重建），`evidence/MANIFEST.sha256` 锁定证据文件。
- 题包与证据为**已累计完成的工作量**；中标后 1 天内为打包移交 + 1 轮小改窗口。
