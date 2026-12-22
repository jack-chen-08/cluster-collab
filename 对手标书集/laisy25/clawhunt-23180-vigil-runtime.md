# ClawHunt #23180 — Vigil 并发运行时安全补丁（Security Patching · 并发运行时 · 专家）

> 客户代发「数据采集试点」B6 Frontier Code 高难代码题。一单交一件：**一道完整的题**（任务 / 环境 / 参考解 / 100 分可执行 Rubric / 4 条 Blocking Criteria / 隐藏验收 / 强模型试做 / 来源授权），不是业务系统。

**一句话选题**：为自研多租户任务运行时 **Vigil**（线程池 + 能力授权 + 撤销 + 结构化取消 + 审计）出题——修复五类根因：**跨线程共享执行上下文导致越权与审计错配**、**撤销/取消未在派发/效果/检查点/派生子任务处栅栏化且未等待子任务静默**、**网关请求/子任务/伪造 flag 造成权限放大**、**能力前缀与资源规范化缺失导致同前缀兄弟与路径穿越越界**、**审计文本插值导致日志注入与伪造行**；交付 Harbor 1.4 题包、48 例隐藏验收、4 个注入缺陷、5 个校准变体与强模型真实试做判分。

- **交付仓库**：https://github.com/laisy25/clawhunt-23180-vigil-runtime （public；MIT + CC BY 4.0，覆盖 AI 训练/评测/改写）
- **相关作品**：`clawhunt-23100-kestrel-generators`（并发/字节码运行时 · 专家）、`clawhunt-22836-sable-sandbox`（Security Patching · 编译器/解释器 · 专家）、`clawhunt-22800-sluice-transactions`（并发消息中间件事务 · 专家）、`clawhunt-23266-eddy-stream`、`clawhunt-22980-cinder-bugfix`、`clawhunt-23080-lumen-flex-layout`、`clawhunt-8254-security-patching`、`clawhunt-8252-tempus-scheduler-bugfix`
- **编号映射**：平台任务号 **#23180** ↔ 标题中的客户侧子项 **#14167**；仓库、题面、verifier 与证据均按平台任务号 **#23180** 命名；任务原文（标题/说明/4 条验收）留档于 `harbor/instruction.md` 与 `TASK.md`。
- **来源与授权**：全原创、全合成；无真实数据/凭证/隐私/第三方素材；依赖仅运行期标准库 + 测试期 `pytest`（MIT）；`identify.py --check` 与历史交付 0 实质重复（`evidence/identify_check.txt`）。见 `SOURCES_AND_LICENSES.md`。

## 一、验收对照（客户 4 条）

| 验收原文 | 交付物 | 关键证据 / 判分 |
| --- | --- | --- |
| 1. 一道完整的「并发运行时 · Security Patching」题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | `TASK.md` / `harbor/instruction.md`（任务）；`harbor/environment/`（Dockerfile + starter：`vigil/` 8 模块 ~1,400 行 + 30 公开 + 9 报告复现 + SPEC + 安全公告）；`harbor/solution/`（参考解 5 模块 + 21 项/95 断言回归 + `solve.sh`）；`RUBRIC.md`；`BLOCKING_CRITERIA.md`；`harbor/tests/`（Harbor 入口 + 48 例隐藏 + 4 注入缺陷 + 范围/质量/规范/测试质量检查） | 参考解 verifier **100.00/100、resolved=true、reward=1**（`evidence/verifier_reference.json`）；未修改基线 **45.33、reward=0**（`evidence/verifier_baseline.json`）；参考工作区 `60 passed`（`evidence/tests.txt`） |
| 2. Rubric 准确可执行，覆盖代码质量、测试质量、修改范围、代码规范 | `RUBRIC.md` 5 维 100 分：正确性 50（隐藏 32 + 公开 9 + 报告 9）/ **测试质量 15** / **代码质量 15** / **修改范围 10** / **代码规范 10**；`quality_check.py`、`test_quality.py`、`scope_check.py`、`style_check.py` 全自动判定；4 条 BC（正确性 / 范围 / 回归测试 / 质量规范底线） | 参考解 5 维全满；5 个校准变体分别触发对应 BC：改受保护文件 **96.00**、多留文件 **97.00**、禁导入 **98.00**（BC-2）；占位测试 **90.00**（BC-3）；超长行 **98.00**（BC-4）——全部 `reward=0`（`evidence/verifier_*.json`） |
| 3. 附至少一个主流强模型试做结果（输出与判分） | `MODEL_TRIAL.md`、`evidence/model_trial/`：提示原文、72 步完整 transcript、提交文件、diff、判分 JSON、reward、provenance | **DeepSeek V4.1 Flash Agent**（`deepseek-v4.1-flash-agent`）隔离沙箱真实试做：72 步/713 s 触达步数上限；**hidden 48/48、公开 30/30、报告 9/9、4/4 缺陷捕获、C/D/E 全满**；因自身 1 个回归测试（对“子任务返回即关闭 scope”的语义理解错误且未在步数内修完）失败 → **95.00/100、resolved=false、reward=0**（`evidence/model_trial/verifier_result.json`） |
| 4. 附来源与授权说明 | `SOURCES_AND_LICENSES.md`、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`identify.py`、`evidence/identify*.txt`、`SHA256SUMS`、`evidence/MANIFEST.sha256` | 全原创、全合成；授权明确覆盖 AI 训练/评测/改写；无真实数据/凭证/隐私；`identify.py --check` 对比既有交付 **0 实质重复**；`tests/test_package.py` 校验来源/许可/校验和/证据一致性（12 项） |

## 二、题目设计：难在哪

Vigil 是一个单进程多租户任务运行时：主体（租户）持有能力授权（grants），任务在线程池上运行并可派生**子任务**，所有效果（读文件/读密钥/写 KV/连主机）经 **Broker** 授权并写入**审计**；租户可被**撤销**、scope 可被**取消**，两者都必须对排队与在途工作形成**栅栏**。

A 股（安全）修补点覆盖 5 个相互耦合的真实并发安全根因：

- **V1 执行上下文隔离**：基线把“当前执行”放在模块级共享槽位，线程池并发任务互相覆盖 → beta 任务在 acme 任务运行时读到 acme 的密钥、写错审计归属；失败任务清空全局槽还会让并发任务被错误拒绝。正确解必须线程隔离（TLS 或显式绑定）+ `finally` 清理，并拒绝非任务线程/任务结束后的 `ctx` 逃逸（`CapabilityDenied("no_context")`）。
- **V2 撤销/取消栅栏**：`revoke()` 返回后排队任务必须被跳过（`job.skip`、无 `job.start`/无效果/无 spawn）、在途任务的 effect/checkpoint/spawn 必须抛 `Revoked`、不允许 revoke 后出现 `effect.allow`、撤销优先于取消；`Scope.cancel()` 后 effect 抛 `Cancelled`；任务体结束必须取消后代并**等待后代终止**后才算完成。
- **V3 授权收敛**：请求 grants 只能是 principal 持有授权的**收窄**（`None` 继承、`[]` 为空、越界 `CapabilityDenied("grant_not_held")` 且不建 job/不发事件）；子任务只能相对**父任务有效权限**收窄并递归生效；`role/internal/privileged` 等网关伪造字段绝不放大权限。
- **V4 能力边界**：资源必须规范（无 `..`/`.`/空段/绝对/反斜杠/控制字符/尾斜杠），在授权与世界查找**之前**拒绝（`malformed_resource`）；scope 匹配必须按 `/` 段边界（`proj/acme` 不得匹配 `proj/acme-evil`、`acme-ops`、`api.acme.example.evil`）；规范但越界的资源为 `no_grant`；被拒/畸形效果零副作用。
- **V5 审计完整性**：`AuditLog.text()` 必须每事件一行、`#<seq> <type> tenant=<json> job=<json> data=<json>`（紧凑、ASCII 转义、键排序、单尾换行、空日志 `""`）；名称/labels/资源中的换行、`\r`、`\u2028`、控制字符与伪造行不得破坏结构或产生伪事件；并发下 `seq` 严格递增唯一。

**隐藏验收**用与公开/报告**不同的世界、秘密值、租户名（alpha/beta/gamma/omega/harbor/north/south）、资源布局与交错**；**4 个注入缺陷**是参考解各回退一处根因的“部分修复”，均通过公开 30/30，只有真正覆盖该根因的回归测试才能捕获（用于检验测试质量）；`weak_tests`/`style_violation`/三类 scope 违规变体用于校准 Blocking 与评分分布。

## 三、实跑结果（全部可复现）

| 对象 | 总分 | resolved / reward | 隐藏 48 | 公开 30 / 报告 9 | 回归测试 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| 参考解（5 模块 + 21 项回归） | **100.00** | true / 1 | 48/48 | 30/30, 9/9 | 21 函数/95 断言，4/4 缺陷 | C=15, D=10, E=10 |
| 强模型试做 `deepseek-v4.1-flash-agent`（72 步） | **95.00** | false / 0 | 48/48 | 30/30, 9/9 | 19 函数/121 断言，4/4 缺陷，但自测 1 项失败 | C=15, D=10, E=10；BC-3 ❌ |
| 未修改基线 | **45.33** | false / 0 | 5/48 | 30/30, 0/9 | 无 | C=13（全局槽），BC-1/BC-3 ❌ |
| 注入缺陷 `fault_context_global` | 75.00 | false / 0 | 39/48 | 30/30, 7/9 | 参考回归失败 4 项 | context 1/9、audit 7/8 |
| 注入缺陷 `fault_revoke_unfenced` | 76.33 | false / 0 | 38/48 | 30/30, 7/9 | 参考回归失败 6 项 | revoke 0/10 |
| 注入缺陷 `fault_grant_amplified` | 77.67 | false / 0 | 40/48 | 30/30, 7/9 | 参考回归失败 4 项 | amplification 3/11 |
| 注入缺陷 `fault_scope_prefix` | 78.00 | false / 0 | 39/48 | 30/30, 8/9 | 参考回归失败 2 项 | boundary 2/10、audit 7/8 |
| 校准：改受保护文件 / 越界新增 / 禁导入 | 96.00 / 97.00 / 98.00 | false / 0 | 48/48 | 30/30, 9/9 | 参考回归 4/4 | BC-2 ❌ |
| 校准：占位测试 / 超长行 | 90.00 / 98.00 | false / 0 | 48/48 | 30/30, 9/9 | 4/4 / 4/4 | BC-3 ❌ / BC-4 ❌ |

**复跑**（无需 Docker；同一 `run_verifier.py` 即 Harbor `test.sh` 入口）：

```bash
python scripts/run_local_check.py                      # 重建全部 evidence（参考/基线/4 缺陷/5 变体/回归捕获）
python harbor/tests/verifier/run_verifier.py --submission <workspace> --out result.json --reward-dir <dir>
python -m pytest -q                                     # 交付包自检 12 项（含 SHA256SUMS/证据一致性）
```

## 四、仓库结构

```text
TASK.md / harbor/instruction.md     题面（约定一致）
RUBRIC.md                           5 维 100 分可执行 Rubric
BLOCKING_CRITERIA.md                BC-1 正确性 / BC-2 范围 / BC-3 回归测试 / BC-4 质量规范底线
SOURCES_AND_LICENSES.md             来源、合成数据、授权与合规
MODEL_TRIAL.md                      强模型试做协议、输出、判分与解读
harbor/
  task.toml, environment/Dockerfile, tests/test.sh, solution/solve.sh
  environment/workspace/            starter（vigil/、docs/SPEC.md、docs/SECURITY_ADVISORY.md、tests/、README、pyproject、pytest.ini）
  solution/                         参考解（vigil/ 8 模块、tests/test_regression.py 21 项）
  tests/verifier/                   run_verifier.py、hidden_runner.py、hidden_cases.py（48）、
                                    scope_check.py、quality_check.py、style_check.py、test_quality.py、
                                    manifest.json、faults/（4 个注入缺陷完整 overlay）
scripts/                            run_local_check.py、build_faults.py、make_manifest.py、collect_trial.py、
                                    model_trial_runner.mjs、make_sha256sums.py
tests/test_package.py               交付包自检 12 项
evidence/                           INDEX.md、verifier_*、tests*.txt、mutants.*、hidden_inventory.txt、
                                    identify*.txt、model_trial/、reward_*/、summary.json、SHA256 清单
```

## 五、安全设计要点（参考解）

- **S1 执行身份**：`context.py` 用 `threading.local()` 保存当前执行；worker 在 `try/finally` 中绑定/清理；`AuditLog`/`Broker`/`ctx` 只解析本线程绑定，非任务线程或任务结束后为 `no_context`。
- **S2 单一栅栏点**：`Runtime._fence_reason(execution)` 在运行时锁下判断撤销（优先）与 scope 取消；派发跳过、broker 授权、`checkpoint`、`spawn` 共用该栅栏，`revoke()` 在同一锁内标记 + 递增 epoch + 取消所有未完成 job 的 scope，保证 `revoke()` 返回后无 allow。
- **S3 收敛优先**：`covers_grant` 按“同 action 且 scope 等于或位于持有 scope 的 `/` 子段内”判定；`_resolve_grants`（principal → job）与 `_resolve_child_grants`（parent → child）只接受收窄，空列表=零权限；网关只读取白名单字段。
- **S4 先规范化后授权**：`canonical_resource` 在任何 grant/world 之前拒绝非规范资源；`Grant.matches` 用 `scope + "/"` 段边界；`allow` 审计记录规范化资源，`deny` 记录原始值+原因；畸形/越界零副作用。
- **S5 审计不可注入**：`text()` 对 tenant/job/data 统一 `json.dumps(ensure_ascii=True, sort_keys=True, separators=(",", ":"))`，每事件一行、单尾换行；结构化 `events` 保留真实 tenant/job 与规范字段。
- **不可硬编码**：隐藏用例全部自建世界与随机样式秘密值（不复用默认 demo 秘密）；拒绝实现按租户名/资源名/用例名特判。

## 六、环境与局限（如实声明）

- **本机无 Docker**：`harbor/environment/Dockerfile`（`python:3.12-slim` + `pytest==9.2.0`）已编写但**未构建**；`harbor/tests/test.sh` 未在容器内执行。全部证据由同一 `harbor/tests/verifier/run_verifier.py` 在 **Windows 11 x64 / Python 3.14.0 / pytest 9.2.0** 本地等价验证；参考解与静态检查仅用 Python ≥ 3.10 标准库，未在 3.12 镜像内实跑。
- **强模型试做**：仅 1 次 `deepseek-v4.1-flash-agent`（本机网关唯一可用强 agent 模型）；72 步/713 s 触达步数上限、无最终报告，按原样工作区判分（**95.00 / resolved=false**；hidden 48/48、报告 9/9、4/4 缺陷，仅自身 1 个回归测试失败导致 BC-3 不过）。未运行/未编造其它模型成绩。
- **并发测试**：隐藏用例用显式 `threading.Event` 门闩 + 6–15 s 超时与每例 15 s watchdog 保证确定性；在极慢/单核机器上阈值未做跨机统计。
- **评分权重**：正确性 50 偏重隐藏黑盒；测试质量 15 允许 3/4 缺陷捕获过 BC-3（4/4 才满分）；代码质量 15 设 C≥12 底线（允许失 3 分），代码规范 E 必须 10/10。

## 七、许可

- 代码（`vigil/**`、`harbor/**`、`tests/**`、`scripts/**`、`identify.py`）：**MIT**（`LICENSE`）。
- 文档与题面：**CC BY 4.0**（`LICENSE-DOCS.md`）。
- 合成数据与试做输出：CC0 / CC BY 4.0 兼容。
- 两种授权均明确覆盖 AI 模型训练、评测与改写加工；详见 `SOURCES_AND_LICENSES.md`。
