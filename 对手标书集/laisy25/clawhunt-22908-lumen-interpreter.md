# ClawHunt #22908 · Lumen 解释器性能优化（编译器/解释器 · Performance Optimization · 专家）题包

> 客户代发「数据采集试点」B6 Frontier Code 高难代码题 —— 一单交一件：**一道完整的题**（任务 / 环境 / 参考解 / Rubric / Blocking Criteria / 强模型试做 / 来源授权），不是业务系统。

**一句话选题**：把自研脚本语言 **Lumen**（整数、布尔、字符串、可变列表、一等闭包）的树遍历解释器重写为「字节码编译器 + 局部槽/超指令栈式 VM」，在 stdout、错误文案、错误行号、副作用顺序与 128 层递归上限逐字节不变的前提下，隐藏 9 个基准总体加速 **2.85–2.9×**、单程序 **2.2–3.7×**；交付 Harbor 题包、100 分可执行 Rubric、4 条 Blocking、66 个隐藏语义/错误用例、20 个 fuzz 差分程序、3 个注入缺陷与强模型试做判分。

- **交付仓库**：https://github.com/laisy25/clawhunt-22908-lumen-interpreter （public；代码 MIT + 文档 CC BY 4.0 + 合成基准/用例 CC0，覆盖 AI 训练/评测/改写）
- **交付状态**：已实做并本地验证；中标后 24 小时内可验收（含 1 轮免费小改）
- **相关作品**：`clawhunt-23266-eddy-stream`（B6 专家题包：EDDY 性能优化）、`clawhunt-22980-cinder-bugfix`（编译器/解释器 Bug Fixing 专家题）、`clawhunt-8255-loglens`、`clawhunt-8250-orderlens`（GitHub `laisy25`）
- **来源授权**：全原创、全合成；无真实数据/凭证/隐私/第三方素材；运行期零依赖，测试期仅 `pytest`（MIT）；`identify.py --check` 对比 39 个历史交付、36,887 个文件，**0 实质重复**（`evidence/identify_check.txt`）

## 验收对照（客户 4 条）

| 验收原文 | 交付物 | 可执行证据 |
| --- | --- | --- |
| 1. 一道完整的「编译器/解释器·Performance Optimization」题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | `TASK.md`/`harbor/instruction.md`、`docs/SPEC.md`、`harbor/environment/`（Dockerfile + starter + 44 公开测试 + 6 公开基准 + 冻结基线）、`harbor/solution/`（编译器+窥孔+VM、21 项回归、`solve.sh`）、`RUBRIC.md`、`BLOCKING_CRITERIA.md` | 包级自检 `test_four_parts_present`、`test_harbor_task_definition`；参考解 **100/100、resolved=true**，基线 **67.5/100、reward=0**；`evidence/tests.txt` 44+21 passed |
| 2. Rubric 准确可执行，覆盖代码质量、测试质量、修改范围、代码规范 | `RUBRIC.md`（7 维 100 分：正确性 35 / 性能 25 / 错误与健壮 10 / 代码质量 10 / 测试质量 10 / 修改范围 5 / 规范 5）+ `harbor/tests/verifier/`（`quality_check.py`、`style_check.py`、`scope_check.py`、3 个注入缺陷、66 隐藏用例、20 fuzz、9 基准） | `test_rubric_executable_and_covers_dimensions`、`test_scope_check_passes_starter_and_rejects_tampering`；参考 100、基线 67.5；3 缺陷 3/3 被参考回归捕获；改受保护文件被拒 |
| 3. 附至少一个主流强模型试做结果（输出与判分） | `MODEL_TRIAL.md`、`evidence/model_trial/`（提示、报告、提交源码/diff、verifier 判分 JSON） | DeepSeek V4.1 Flash（agent 模式，隔离工作区，约 33 分钟）：93.5/100、resolved=true、reward=1；隐藏 29/29+37/37+20/20、公开 44/44、总体 2.41×（单程序 1.85–3.14×）、3 缺陷 3/3 捕获；仅失性能满分 5 分与质量 D3（嵌套 8）1.5 分；`test_model_trial_artifacts_and_scores` |
| 4. 附来源与授权说明 | `SOURCES_AND_LICENSES.md`、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`identify.py`、`evidence/identify*.txt` | `test_sources_license_and_originality`、`test_manifest_matches_starter`；全原创、无真实数据/凭证/隐私；39 交付 0 实质重复；20 受保护文件哈希一致 |

## 结果一览

| 对象 | 隐藏核心 29 | 隐藏错误 37 | fuzz 20 | 公开 44 | 隐藏基准 | 缺陷捕获 | Rubric | Blocking | reward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 未修改基线（starter） | 29/29 | 37/37 | 20/20 | 44/44 | 0.86–1.03× | 0/3（无回归测试） | 67.5 | BC-2 ❌ / BC-4 ❌ | 0 |
| **参考解** | **29/29** | **37/37** | **20/20** | **44/44** | **2.17–3.68×，总体 2.82–2.90×** | **3/3** | **100.00** | 全过 | **1** |
| 强模型试做（DeepSeek V4.1 Flash） | 29/29 | 37/37 | 20/20 | 44/44 | 总体 2.41×（1.85–3.14×） | 3/3 | **93.5** | 全过 | **1** |
| 注入缺陷 `fault_short_circuit` | — | — | — | 44/44（仍通过） | — | 被参考回归 4 failed 捕获 | 校准用 | — | — |
| 注入缺陷 `fault_closure_snapshot` | — | — | — | 44/44（仍通过） | — | 被参考回归 6 failed 捕获 | 校准用 | — | — |
| 注入缺陷 `fault_negative_division` | — | — | — | 44/44（仍通过） | — | 被参考回归 4 failed 捕获 | 校准用 | — | — |

> 隐藏基准为同机 fresh-process 测量（基线 best-of-3 vs 提交 median-of-5，`evidence/bench.txt`）；相对加速与机器主频无关（±10%）。

## 题目设计

- **语言**：Lumen v1.0（规范 `docs/SPEC.md`，~330 行）——手写 lexer / 递归下降 parser / AST / 树遍历求值；5 类值（int 任意精度、bool、string、可变 list、一等闭包）；块作用域、`let` 初始化先求值后绑定、提升 `fn`（支持互递归）、闭包按引用捕获共享绑定、`while`/`break`/`continue`、128 层调用深度上限、30+ 精确错误文案与行号、`print` 显示规则（嵌套字符串加引号转义）。纯 Python 标准库，运行期零依赖、完全确定性。
- **基线（慢但正确）**：`lumen/` 6 模块（lexer/parser/ast_nodes/interpreter/errors/`__init__`），字典链作用域 + 每块新建 Env + 按节点分派；是隐藏对拍的可执行 oracle。
- **参考解**：`compiler.py`（静态作用域/提升/捕获装箱/Cell/常量折叠/短路与不可达裁剪）+ `peephole.py`（28 类融合规则）+ `opcodes.py`（71 个 opcode，按频率分 7 组）+ `vm.py`（显式帧栈、局部别名二级分派、行号 bisect）+ `vm_support.py`/`runtime.py`/`interpreter.py`；`tests/test_optimized.py` 21 项黑盒回归（44 断言）；`solve.sh` 一键应用。
- **隐藏 verifier**（`harbor/tests/verifier/run_verifier.py`）：**范围**（20 受保护文件 SHA-256、导入白名单、禁 I/O/反射/越界）→ **正确性**（29 核心 + 37 错误 + 20 fuzz + 44 公开 + 9 基准输出，全部与基线/golden 逐字节比对）→ **性能**（9 基准：总体 ≥2.0×、单程序 ≥1.8× 阻断，≥2.5× 满分；4× 规模比 ≤5.0；1300 语句编译 ≤max(0.5 s, 10× 基线)）→ **代码质量**（函数 ≤90 行，唯一分发循环 ≤900；模块 ≤1000；嵌套 ≤4；无调试残留/裸 except/吞异常；API 文档与类型；无全局可变状态）→ **测试质量**（存在/通过/黑盒/≥4 测试 ≥10 断言/3 缺陷捕 ≥2）→ **规范**（行宽 ≤100、LF、docstring、import 置顶、无通配）。
- **Blocking**：BC-1 正确性（API+核心+错误+fuzz+公开+基准输出+无泄漏/确定性）；BC-2 性能（总体 ≥2.0× 且单程序 ≥1.8×）；BC-3 修改范围/无作弊；BC-4 回归测试（通过 + 黑盒 + 捕 ≥2 缺陷）。四条全过且总分 ≥85 → `resolved=true, reward=1`。
- **反作弊**：`lumen/**` 导入白名单 + 禁用 `eval/exec/compile/__import__/open/globals/…` + 禁 dunder 反射；受保护文件哈希；隐藏用例/golden/缺陷不下发；基准 fresh process 防缓存，隐藏程序与公开程序不同；测试必须黑盒（不得读源码/引内部模块/写文件）。
- **故障注入**：3 个只改一处语义的基线变体（短路恒求值 RHS；闭包创建时快照绑定；`/` 截断、`%` 随被除数）——三者均通过 44 公开测试，只能被做题者自己的回归测试捕获。

## 仓库结构

```text
TASK.md / harbor/instruction.md   题面（给做题者的唯一任务说明）
RUBRIC.md、BLOCKING_CRITERIA.md   7 维 100 分可执行 Rubric；4 条硬闸门 + 校准表
SOURCES_AND_LICENSES.md、LICENSE* 来源、原创性、MIT + CC BY 4.0 + CC0
MODEL_TRIAL.md                    强模型试做摘要（原始记录在 evidence/model_trial/）
identify.py、SHA256SUMS、pytest.ini、tests/test_package.py（9 项包级自检）
scripts/                          run_local_check.py、calibrate.py、build_verifier_data.py、make_*.py
evidence/                         tests.txt、bench.txt、verifier_{reference,baseline}.json/.txt、
                                  golden_crosscheck.txt、mutants.txt、identify*.txt、model_trial/、
                                  INDEX.md、MANIFEST.sha256
harbor/
  task.toml                       Harbor schema 1.4（expert / performance-optimization / compilers-interpreters）
  environment/Dockerfile          python:3.12-slim + pytest 9.2.0 + ruff 0.17.6；COPY workspace/ /app/
  environment/workspace/          starter：lumen/（6 模块）、docs/{SPEC,PERFORMANCE}.md、
                                  tests/test_public.py（44）、bench/{bench.py,run_program.py,programs/×6,baseline/lumen}
  solution/                       solve.sh + lumen/（compiler/peephole/opcodes/vm/vm_support/runtime/interpreter）+ tests/test_optimized.py
  tests/test.sh                   Harbor verifier 入口（写 reward.txt + rubric.json）
  tests/verifier/                 run_verifier.py、harness.py、hidden_cases.py（66）、fuzz.py（20）、
                                  benchmarks/*.lum（9 + scaling）、baseline/lumen、faults/×3、
                                  quality_check.py、style_check.py、scope_check.py、manifest.json、golden.json
tests/test_package.py             包级验收自检（9 项）
```

## 验收方一步判定（4 条验收各一条命令）

| 验收 | 命令（仓库根目录） | 期望输出 |
| --- | --- | --- |
| 1 完整题 + 参考解 | `python -m pytest -q` | 包级 9 passed；`evidence/tests.txt` 中 44 passed + 21 passed |
| 2 Rubric/Blocking 可执行 | `python scripts/run_local_check.py --with-baseline` | 参考解 **100/100、resolved=True**；基线 **67.5/100、reward=0**；3 缺陷 3/3 |
| 3 强模型试做 | `python -m pytest -q -k "model_trial or evidence"` | 2 passed；`evidence/model_trial/verifier_result.json` 判分见 `MODEL_TRIAL.md` |
| 4 来源与授权 | `python identify.py --check` | `0 substantive` / `no substantive overlap` |

## 复跑（本机无 Docker，以下为本地等价验证）

```bash
python -m pytest -q                                  # 10 package self-tests
python scripts/run_local_check.py --with-baseline    # 测试 + verifier 参考解/基线 + 校准 + identify
python scripts/build_verifier_data.py                # 重建 manifest.json / golden.json（双实现核对）
cp -r harbor/environment/workspace /tmp/ref && rm -rf /tmp/ref/lumen \
  && cp -r harbor/solution/lumen /tmp/ref/lumen \
  && cp harbor/solution/tests/test_optimized.py /tmp/ref/tests/ \
  && python harbor/tests/verifier/run_verifier.py --submission /tmp/ref \
       --out evidence/verifier_reference.json --reward-dir evidence/reward_reference
```

**未实跑项（如实声明）**：本机未安装 Docker，`harbor/environment/Dockerfile` 构建与 `harbor run` 容器内执行**未实跑**；Harbor 结构（`task.toml`、`test.sh`、`solve.sh`、`Dockerfile`）做了静态核对（`test_harbor_task_definition`），判分逻辑用同一 `run_verifier.py` 在本机等价跑通。未做 Linux/多机与多模型横向对比（网关仅 DeepSeek V4.1 Flash 可用）。

## 修改边界与包含范围

- **含**：题面/SPEC；Dockerfile+starter（基线、44 公开测试、6 公开基准、冻结基线、bench 脚本）；参考解（编译器/窥孔/VM、21 项回归、`solve.sh`）；隐藏 verifier 与 golden/manifest；RUBRIC + BLOCKING；强模型试做全套；来源/授权/证据/哈希；公开仓库；复跑脚本；验收口径内 1 轮小改。
- **不含**：Docker 构建与容器内 `harbor run` 实跑；Linux/多机；多模型横向对比；其他领域题目；业务系统/真实数据；排行榜运营。
- **修改边界**：验收口径内免费 1 轮小改（文档、证据、阈值校准、补测试；不改 SPEC 语义、评分维度与 Blocking）；改语义/删维度/换题视为换题；返工 0.15 人日/轮；新增试做或超范围需求另计。
