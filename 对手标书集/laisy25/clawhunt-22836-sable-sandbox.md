# ClawHunt #22836 — Sable 能力沙箱逃逸与路径越界修复（编译器/解释器 · Security Patching · 专家）

一件完整的 **Security Patching · 编译器/解释器 · 专家** 题目包：任务、环境、参考解、100 分可执行 Rubric、3 条 Blocking Criteria、43 个隐藏验收用例、3 个注入缺陷、强模型真实试做与全部证据。

**一句话选题**：给自研规则脚本编译器/字节码虚拟机 **Sable**（能力沙箱：`emit`/`read`/`list`/`net`/`vault`）出题——从根因修复「未授权能力可被源码或手写字节码包加载调用」「嵌套 `$fn` 与常量池未被完整验证」「`read`/`list` 可逃出 `--root` 租户根」三类安全缺陷；交付 TASK/环境/参考解/43 例隐藏验收/强模型试做判分。

- **交付仓库**：https://github.com/laisy25/clawhunt-22836-sable-sandbox （public；MIT + CC BY 4.0，覆盖训练/评测/改写）
- **相关作品**：`clawhunt-22980-cinder-bugfix`（同批 B6 编译器/解释器 · Bug Fixing）、`clawhunt-23266-eddy-stream`、`clawhunt-8252-tempus-scheduler-bugfix`
- **预计交付**：已实做跑绿，中标后 24h 内可验收（含 1 轮小改）
- **来源授权**：全原创、全合成；无真实数据/凭证/隐私/第三方素材；`identify.py --check` 与全部历史交付 0 实质重复（见 `evidence/identify_check.txt`）

## 四部分（同一仓库）

| 部分 | 位置 | 内容 |
| --- | --- | --- |
| **任务** | `TASK.md` / `harbor/instruction.md`、`docs/SPEC.md`、`docs/SECURITY_ADVISORY.md` | 修复 3 类安全缺陷并补回归测试；SPEC 为语言/字节码/验证器/沙箱/API 权威口径；公告给发现 1–3 与 R1–R4 最小复现 |
| **环境** | `harbor/environment/` | `Dockerfile`（python:3.12-slim + pytest 9.2.0，无外网）；starter 含 15 模块 Sable 实现（约 2,700 行）、公开 28 项、报告 4 项、规范与公告 |
| **参考解** | `harbor/solution/` | 4 文件 114 行（`host.py` 11 / `runner.py` 3 / `verifier.py` 96 / `vm.py` 4）+ `solve.sh` + 16 项/44 断言参考回归 |
| **验收** | `RUBRIC.md`、`BLOCKING_CRITERIA.md`、`harbor/tests/verifier/` | 6 维 100 分全机检；3 条 Blocking；43 例隐藏（escape 12 / malformed 14 / traversal 7 / legit 7 / api 3）；3 个注入缺陷；范围/质量/规范/聚焦检查；`MODEL_TRIAL.md` + `evidence/` |

## 实测结果（可复跑）

| 对象 | 总分 | resolved / reward | 隐藏 43 例 | 公开+报告 32 项 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 参考解 | **100.00** | true / 1 | 43/43 | 32/32 | 16 函数/44 断言、3/3 缺陷捕获、4 文件 114 行 |
| 未修改基线 | **63.13** | false / 0 | 13/43 | 29/32 | 3 类缺陷均复现；无回归测试 |
| 注入缺陷 1 `fault_caps_entry_only` | 86.91* | false / 0 | 40/43 | 32/32 | 回归测试失败 2 项 |
| 注入缺陷 2 `fault_nested_not_verified` | 81.33* | false / 0 | 32/43 | 32/32 | 回归测试失败 4 项 |
| 注入缺陷 3 `fault_read_prefix_only` | 85.51* | false / 0 | 38/43 | 32/32 | 回归测试失败 4 项 |
| **强模型试做** DeepSeek V4.1 Flash Agent（56 步） | **100.00** | **true / 1** | 43/43 | 32/32 | 56 步/454s、4 文件 99 行、15 函数/41 断言、3/3 缺陷捕获 |
| 强模型对照（收紧 28 步） | 81.00 | false / 0 | 43/43 | 32/32 | 代码已改对，但未写回归测试 + 遗留 `probe_tmp.py`（BC-2/BC-3 失败） |

\* 注入缺陷作为"提交"单独跑 verifier 时的诊断分（BC-1 失败 → reward 0）；测试质量校准看它们在参考回归测试上的失败数：2/4/4。

复跑（无需 Docker）：

```bash
python scripts/run_local_check.py            # 参考解/基线/3 缺陷 全量复现
python scripts/run_local_check.py --write-evidence
python -m pytest -q                          # 包级自测（8 项）
python -m pytest harbor/environment/workspace/tests -q   # 公开 28 + 报告 4（starter 上 3 failed）
```

## 目录

```text
TASK.md / harbor/instruction.md     题面（一致）
RUBRIC.md                           6 维 100 分可执行 Rubric
BLOCKING_CRITERIA.md                BC-1 正确性 / BC-2 范围 / BC-3 回归测试
SOURCES_AND_LICENSES.md             来源、合成数据、授权与合规
MODEL_TRIAL.md                      强模型试做结果与解读
harbor/
  task.toml, environment/Dockerfile, tests/test.sh, solution/solve.sh
  environment/workspace/            starter（sable/、docs/、tests/、README、pyproject）
  solution/                         参考解（4 文件 + 16 项回归）
  tests/verifier/                   run_verifier.py、hidden_cases.py、quality/scope/style、
                                    manifest.json、baseline_sable/、faults/（3 个）
scripts/                            run_local_check.py、make_sha256sums.py、model_trial_runner.mjs
tests/test_package.py               交付物验收测试（8 项）
evidence/                           verifier 结果、mutants、tests.txt、model_trial/、identify、MANIFEST
```

## 安全设计要点

- **S1 授权封闭**：未授权能力在源码、别名、函数内、`try`、手写包入口/嵌套/未使用常量/空头/多头/未知能力等形态下均不可加载或调用；VM 在 `_cap`/`_invoke_cap` 做运行时纵深防御。
- **S2 声明如实**：`caps` 头必须等于常量池中**全部** `$cap` 名称的集合；`$cap` 必须已知且被 `--grant`。
- **S3 验证先于执行**：入口 + 全部 `$fn` 代码对象与常量在执行任何指令前校验；畸形包 0 副作用、0 traceback、退出码 2。
- **S4 边界**：`read`/`list` 规范化（含符号链接）后必须位于 `--root` 内，越界为可捕获 `E_CAP`；根内规范化路径继续可用。
- **不可硬编码**：隐藏用例使用独立秘密值、文件、包布局与调用形态；报告 4 例只是最小复现。

## 环境与局限

- Python ≥3.10（本机 3.14.0；镜像 3.12-slim）；仅标准库 + pytest；Harbor schema 1.4、无外网。
- **本机无 Docker**：`harbor/` 镜像构建与 `test.sh` 容器内执行未实跑，已用同一 `run_verifier.py` 在本地等价验证（详见 `RUBRIC.md` 盲区）。
- 强模型试做仅运行 DeepSeek V4.1 Flash Agent 两次（56 步：100.00/resolved；28 步对照：81.00/reward 0），未运行/未编造 Claude/GPT 成绩；两次均触达步数上限、未输出最终总结，按原样工作区判分。

## 许可

- 代码：**MIT**（`LICENSE`）；文档与任务文本：**CC BY 4.0**（`LICENSE-DOCS.md`）。
- 两种授权均覆盖 AI 模型训练、评测与改写加工；来源与合规说明见 `SOURCES_AND_LICENSES.md`。
