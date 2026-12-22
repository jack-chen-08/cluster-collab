# MicroFS — 日志文件系统崩溃一致性与元数据修复题（ClawHunt #23040）

> 交付仓库：https://github.com/laisy25/clawhunt-23040-microfs （public，MIT + CC BY 4.0）
> 题包类型：**B6 Frontier Code 高难代码题 · Bug Fixing · 文件系统 · 专家**（一单交一题）
> 客户预算：$113；本包为**一道完整题**：任务 / 环境 / 参考解 / 可执行 Rubric / Blocking Criteria + 强模型试做与判分。

## 一句话选题

在微型日志文件系统 **MicroFS**（1024 字节块、superblock、inode 表、位图、目录项、redo journal、fsck）上修复 5 类真实缺陷——崩溃提交/检查点顺序与校验、块回收、多块目录扫描、非法子树 rename、fsck 位图漏元数据——并新增黑盒回归测试；30 个隐藏验收（逐写下标崩溃矩阵、撕裂写、恢复中断、坏日志、随机模型差分、fsck 修复幂等/崩溃安全、CLI）与 100 分可执行 Rubric 共同判分。

## 交付内容（四部分齐全）

| 部分 | 文件 | 说明 |
| --- | --- | --- |
| 1. 任务 | `TASK.md`、`harbor/instruction.md`、`harbor/task.toml` | 题面、约束、验收、评分口径；Harbor 1.4 任务定义（expert / bug-fixing / filesystems / `/app` / 无网络） |
| 2. 环境 | `harbor/environment/Dockerfile`、`harbor/environment/workspace/` | `python:3.12-slim` + `pytest==9.2.0`；starter：12 模块约 1,409 行 + `docs/SPEC.md` + `docs/BUG_REPORT.md` + 28 公开测试 + 5 报告复现 + `tests/support.py` 崩溃辅助 |
| 3. 参考解 | `harbor/solution/`（`microfs/` + `tests/test_regression.py` + `solve.sh`） | 5 文件、+23 行（新增+删除合计 23 行）修复全部根因；11 回归测试 / 104 断言点；实测 100.00 |
| 4. 判分 | `RUBRIC.md`、`BLOCKING_CRITERIA.md`、`harbor/tests/verifier/`、`harbor/tests/test.sh` | 100 分 6 维（A 正确性 40 / B 测试质量 15 / C 代码质量 15 / D 修改范围 15 / E 代码规范 10 / F 修复聚焦 5）；4 条 Blocking；30 隐藏用例；3 注入缺陷；A–F 全部由确定性脚本判定 |
| 证据 | `evidence/`、`MODEL_TRIAL.md`、`SOURCES_AND_LICENSES.md`、`identify.py`、`SHA256SUMS` | 参考解/基线/缺陷/弱测试/越界/质量底线/模型试做原始 JSON 与日志；去重与指纹；许可证 |

### 仓库结构

```
TASK.md  RUBRIC.md  BLOCKING_CRITERIA.md  README.md  MODEL_TRIAL.md  SOURCES_AND_LICENSES.md
LICENSE  LICENSE-DOCS.md  identify.py  pytest.ini  SHA256SUMS
harbor/
  instruction.md  task.toml
  environment/Dockerfile
  environment/workspace/  （starter：microfs/、docs/、tests/、README.md、pyproject.toml、.gitignore）
  solution/               （参考解 microfs/、tests/test_regression.py、solve.sh）
  tests/test.sh
  tests/verifier/         （run_verifier.py、hidden_cases.py×30、hidden_support.py、hidden_runner.py、
                           quality_check.py、scope_check.py、style_check.py、manifest.json、
                           baseline_microfs/、reference_microfs/、baseline_tests/、faults/×3）
scripts/  （make_starter.py、make_faults.py、make_manifest.py、run_local_check.py、model_trial_runner.mjs、
           make_sha256sums.py、counterexamples/weak_tests.py）
tests/test_package.py    （包级验收 12 项）
evidence/                （verifier_*.json、mutants.txt、scenarios.json、tests.txt、identify*.txt、model_trial/）
```

## 题目与缺陷设计（专家难度）

- **领域真实性**：文件系统镜像格式（superblock / inode / 位图 / 目录项 / redo journal / fsck）全部按真实文件系统语义设计，但纯用户态、纯标准库、无 POSIX 专有调用，Windows/Linux 行为一致，可完全确定性复跑。
- **5 类种子缺陷**（`scripts/make_starter.py` 可重复生成 starter）：
  1. **journal 协议**：提交先写 header 再写 payload；恢复不校验 payload CRC；checkpoint 先清 header 再写 home；mount 在重放前校验被撕裂的 home superblock；
  2. **块回收**：`release_inode_blocks` 只释放首块 → 多块 unlink/overwrite/rename 替换泄漏空间，ENOSPC 提前；
  3. **多块目录**：`iter_entries` 只扫首块 → 第 2 块起条目 listdir 丢失、lookup/unlink/rename 失败；
  4. **rename 校验**：缺少“目录不得移入自身子树”检查 → 形成不可达环；
  5. **fsck 位图**：重建位图漏掉 0–23 元数据块 → 健康镜像被误报、修复后元数据被标空闲并被后续分配覆盖。
- **难度来源**：崩溃原子性（所有写下标 + 撕裂写 + 恢复中断）、CRC/头部校验与重放语义、提交/检查点顺序、位图/空闲计数/孤儿/悬空项/修复分批与幂等、目录跨块寻址、rename 校验顺序、ENOSPC 原子性；隐藏用例覆盖**每个写下标**与随机差分，不是只测报告 5 个复现。
- **反作弊**：磁盘格式固定（隐藏用例按 SPEC 偏移直读镜像）；受保护文件 9 个 SHA-256；`microfs/**` 导入白名单/禁逃逸调用；回归测试黑盒 AST 扫描；隐藏件不随工作区下发；注入缺陷/参考实现使用 verifier 自带副本，不依赖提交内测试。
- **参考解规模**：5 个文件（`journal.py`、`fs.py`、`alloc.py`、`directory.py`、`fsck.py`）、23 行改动；新增 `tests/test_regression.py`（11 函数 / 104 断言）。

## 数据与配置来源

| 数据/配置 | 来源 | 获取方式 |
| --- | --- | --- |
| 题目需求与 4 条验收标准 | ClawHunt #23040 任务正文 | `GET /api/v1/problems/23040` → 落实到 `TASK.md` / `RUBRIC.md` / `BLOCKING_CRITERIA.md` |
| SPEC、starter、公开/报告测试 | 原创（全合成，无第三方素材/真实数据） | `harbor/environment/workspace/`；`python -m pytest tests/test_public.py -q` → 28 passed |
| 参考解与回归测试 | 原创 | `harbor/solution/`；`python -m pytest -q` → 44 passed |
| 隐藏验收 30 例、3 注入缺陷、基线/参考副本、反例 | 原创，不随工作区下发 | `harbor/tests/verifier/`；`python scripts/run_local_check.py --write-evidence` |
| 强模型试做 | DeepSeek V4.1 Flash（`deepseek-v4.1-flash-agent`）经本机网关 | `scripts/model_trial_runner.mjs` 隔离沙箱执行；`evidence/model_trial/` 存 prompt / 报告 / 提交 / 判分 |
| 环境镜像 | `python:3.12-slim` + `pytest==9.2.0`（MIT） | `harbor/environment/Dockerfile`；无第三方运行时依赖、运行期无网络 |

详细来源/许可证/授权范围见 `SOURCES_AND_LICENSES.md`。

## 生产可行性（可复跑 / 确定性 / 无外网）

- **单机即可判分**：`run_verifier.py` 只依赖 Python 3.10+ 与 pytest；隐藏用例在独立子进程运行，cwd=提交副本、`PYTHONPATH` 指向副本；候选包无法读取隐藏件。
- **确定性**：无时间/随机/网络依赖（随机差分固定 2 个种子）；同一提交重复判分结果一致；30 个隐藏用例各自独立建镜像/夹具。
- **超时/降级**：隐藏子进程 600s、pytest 300s、单次回归/缺陷运行 150s 超时；超时或 crash 记该分项失败，不中断其余维度；`test.sh` 在 verifier 异常或未产出 `reward.txt` 时兜底写 0。
- **环境变量/权限**：无账号、密钥、环境变量或 root 权限要求；仅需可写临时目录与 `/app`、`/logs`（Harbor 标准）；`network_mode = "no-network"`。
- **成本**：本机参考解判分约 26s、基线约 46s、单场景约 30–50s；全量 8 场景 + 缺陷矩阵约 4.3 分钟。
- **依赖/访问**：运行期只需 Python 3.10+ 与 pytest 9.2.0；阅读/评测方可离线复跑；`gh`/GitHub 仅用于发布仓库。
- **本机验证边界**：本机无 Docker，Docker 镜像与 `harbor/tests/test.sh` 容器内执行**未实跑**；同一 `run_verifier.py` 已在本机等价执行（`evidence/`）。题目无 POSIX 专有调用，Windows/Linux 行为一致；跨 Python 版本（3.10–3.13）未实测。

## 验收对照

| 验收原文 | 交付物 | 用例名 / 断言 | 复跑命令 |
| --- | --- | --- | --- |
| 1. 一道完整的「文件系统·Bug Fixing」题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | `TASK.md` + `harbor/instruction.md` + `task.toml`；`harbor/environment/`（Dockerfile + starter）；`harbor/solution/`（参考解 + `solve.sh`）；`RUBRIC.md`；`BLOCKING_CRITERIA.md`；`harbor/tests/` | `test_four_parts_present`、`test_harbor_task_definition`、`test_task_statement_and_spec_contract`、`test_verifier_on_reference_and_baseline`；参考解 `100.00/resolved=true`、基线 `55.48/reward=0` | `python -m pytest -q`；`python scripts/run_local_check.py --write-evidence` |
| 2. Rubric 准确可执行，覆盖代码质量、测试质量、修改范围、代码规范 | `RUBRIC.md`（A–F 六维 100 分）+ `run_verifier.py` + `quality_check.py` + `scope_check.py` + `style_check.py` + 3 注入缺陷 + 反例 | `test_rubric_and_blocking_are_executable_and_complete`、`test_evidence_calibration_matrix`；质量 7 项/范围 4 项/规范 5 项/测试质量 3 项全部脚本化；反例：弱测试 94.00→BC-3 失败、越界 95.00→BC-2 失败、删 docstring 97.00→BC-4 失败、缺陷 82.70/88.00/87.00→BC-1 失败 | `python -m pytest -q -k rubric`；`python scripts/run_local_check.py --write-evidence` |
| 3. 附至少一个主流强模型试做结果（输出与判分） | `MODEL_TRIAL.md` + `evidence/model_trial/flash-agent/`（prompt、transcript、report 缺失说明、submission、diff、判分、provenance） | `test_model_trial_artifacts`；DeepSeek V4.1 Flash 隔离沙箱盲做（40 步 / 10.2 分钟）：协议口径 100.00/resolved=true、原始沙箱 96.00/BC-2 失败，两口径均存档 | `python -m pytest -q -k model_trial` |
| 4. 附来源与授权说明 | `SOURCES_AND_LICENSES.md`、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`identify.py`、`SHA256SUMS`、`evidence/identify*.txt` | `test_sources_licenses_and_originality`、`test_manifest_and_protected_files`；全原创、`identify.py --check` 实质重复 0、无真实数据/凭证/隐私 | `python identify.py --check`；`python -m pytest -q -k sources` |

## 实测分数与校准（全部可复跑）

| 提交场景 | 正确性 | 测试质量 | 质量 | 范围 | 规范 | 聚焦 | 总分 | Blocking | reward | 证据 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 参考解 | 40.00 | 15.00 | 15.00 | 15.00 | 10.00 | 5.00 | **100.00** | 全过 | **1** | `evidence/verifier_reference.json` |
| 未修改基线 | 10.48 | 0.00 | 15.00 | 15.00 | 10.00 | 5.00 | **55.48** | BC-1/BC-3 失败 | 0 | `evidence/verifier_baseline.json` |
| 缺陷 F1 `fault_clear_before_apply` | 33.70 | 4.00 | 15.00 | 15.00 | 10.00 | 5.00 | **82.70** | BC-1/BC-3 失败 | 0 | `evidence/verifier_fault_clear_before_apply.json` |
| 缺陷 F2 `fault_no_checksum` | 39.00 | 4.00 | 15.00 | 15.00 | 10.00 | 5.00 | **88.00** | BC-1/BC-3 失败 | 0 | `evidence/verifier_fault_no_checksum.json` |
| 缺陷 F3 `fault_fsck_orphan` | 38.00 | 4.00 | 15.00 | 15.00 | 10.00 | 5.00 | **87.00** | BC-1/BC-3 失败 | 0 | `evidence/verifier_fault_fsck_orphan.json` |
| 参考解 + 弱回归测试（7 函数/21 断言点） | 40.00 | 9.00 | 15.00 | 15.00 | 10.00 | 5.00 | **94.00** | BC-3 失败 | 0 | `evidence/verifier_weak_tests.json` |
| 参考解 + 越界改 `pyproject.toml` | 40.00 | 15.00 | 15.00 | 10.00 | 10.00 | 5.00 | **95.00** | BC-2 失败 | 0 | `evidence/verifier_scope_violation.json` |
| 参考解删 `statfs` docstring | 40.00 | 15.00 | 12.00 | 15.00 | 10.00 | 5.00 | **97.00** | BC-4 失败 | 0 | `evidence/verifier_quality_floor.json` |
| 强模型试做（DeepSeek V4.1 Flash） | 40.00 | 15.00 | 15.00 | 15.00 | 10.00 | 5.00 | **100.00**（协议口径） | 全过（协议口径）；原始沙箱 96.00 → BC-2 失败 | 1 / 0 | `evidence/model_trial/flash-agent/` |

- 参考解：隐藏 30/30、公开+报告 33/33、回归 11 函数 / 104 断言点、捕获 3/3 缺陷、改动 5 文件 / 23 行。
- 基线：隐藏 2/30、公开+报告 28/33（R1–R5 全失败）、无回归测试。
- 直接缺陷矩阵（参考回归测试 × 3 缺陷）：3/3 捕获（分别 2/1/2 项失败），见 `evidence/mutants.txt`。

## 强模型试做摘要

- 模型：**DeepSeek V4.1 Flash**（`deepseek-v4.1-flash-agent`），本机网关，隔离沙箱（仅 starter + TASK/SPEC/BUG_REPORT，不含参考解/隐藏件），预算 22 分钟 / 最多 40 步，温度 0。
- 实际：**40 步、614 秒（10 分 14 秒），触及 40 步上限**，未输出最终报告；修改 5 个 `microfs` 模块并新增 `tests/test_regression.py`（13 个 `test_*` / verifier 计 116 断言点）。
- **协议口径**（starter + 允许路径，与 22800/22980 记录口径一致）：**100.00 / 100、resolved=true、reward=1**，隐藏 30/30、公开+报告 33/33、注入缺陷 3/3、质量/范围/规范/聚焦全过（5 文件 / 30 行）。
- **原始沙箱口径**：模型在沙箱根遗留了自写的临时变异检查脚本 `tmp_mut.py`；按原始工作区原样判分则 **96.00 / BC-2 失败、reward=0**。两种口径均存档，未挑选有利结果掩盖另一项。
- 其他模型 `gpt-6.2-astra`、`claude-sonnet-5-5` 经同一网关返回 HTTP 403 `INSUFFICIENT_BALANCE`，未取得有效试做，未编造。
- 详细时间线、隔离边界、逐项判分与诚实性说明见 **`MODEL_TRIAL.md`**、`evidence/model_trial/flash-agent/provenance.txt`。

## 交付工作量（实做，与投标报价口径一致）

| 工作项 | 依据 | 人日 |
| --- | --- | --- |
| 规范 + starter 基线 + 公开/报告测试 | SPEC 约 330 行、12 模块 1,409 行、28 公开 + 5 报告 + 崩溃辅助 | 0.50 |
| 参考解 + 回归测试 | 参考解 5 文件 +23 行、11 回归测试 / 104 断言点、崩溃矩阵与随机差分自测 | 0.40 |
| 隐藏验收 + 可执行判分 + 反例 | 30 例隐藏、3 注入缺陷、6 维 100 分、4 条 BC、8 场景校准 + 缺陷矩阵 | 0.65 |
| 强模型隔离试做与判分 | 沙箱 1 次运行 + 同一 verifier 判分 + 证据归档 | 0.30 |
| 文档 / 证据 / 去重 / 发布 | 7 份主文档、evidence、identify、SHA256SUMS、GitHub 发布 | 0.31 |
| 合计 | 2.16 人日 × $38 = $82.08 ÷ 0.75 = **$109.44**（预算 $113 内，含 1 轮小改） | 2.16 |

## 含 / 不含

**含**：一道完整可运行、可判分的文件系统 Bug Fixing 题（任务/环境/参考解/Rubric/Blocking Criteria/隐藏验收/反例校准/强模型试做与判分/来源授权/去重与指纹）；Harbor 1.4 任务包；本地一键复跑与证据刷新；1 轮交付后小改（题目文本/阈值/文档口径，不改变题面核心与已校准判分）。

**不含**：Docker 镜像构建与 Harbor 容器内实跑（本机无 Docker，已声明，需验收方在 Docker 环境执行 `harbor run` 或 `harbor/tests/test.sh` 复核）；多模型/多次采样试做（网关余额限制）；跨平台与跨 Python 版本矩阵测试；对任意 inode 指针损坏的 fsck 修复；并发/多写者/权限/符号链接/硬链接/时间戳/性能评估；LLM 评分或修复说明文字质量评估；真实生产数据或外部素材授权采购。

**已知边界**：见 `RUBRIC.md` §8 与 `SOURCES_AND_LICENSES.md` §5；隐藏用例为 30 个手写用例 + 2 个固定种子随机序列，不是全量变异测试；测试质量只按 3 个残余缺陷计分；强模型仅单模型单次试做。

## 许可

- 代码（`microfs/`、`harbor/tests/`、`scripts/`、`tests/`）：MIT（`LICENSE`）。
- 文档、题面、Rubric、报告与证据：CC BY 4.0（`LICENSE-DOCS.md`）。
- 全原创、全合成；无真实数据、凭证、隐私或第三方受限素材；`identify.py --check` 与兄弟交付实质重复 0。
