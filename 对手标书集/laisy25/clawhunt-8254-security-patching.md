# ClawHunt #8254 · 青笺知识库 v1.5 安全补丁（Frontier Code · Security Patching）

> 一道完整的高难「安全漏洞修复」benchmark 题：**任务 + 可复现初始环境 + 参考解 + 独立 verifier + Rubric + Blocking Criteria + 来源授权 + 主流模型试做结果**。
> 公开仓库：<https://github.com/laisy25/clawhunt-8254-security-patching>
> 领域：企业协作 / 团队知识管理（多租户知识库）；语言：Python 3.11+（FastAPI + SQLite + 原生 JS）；形态：Web 全栈。

**一句话选题**：为多租户团队知识库「青笺」交付 v1.5 安全补丁——修复会话伪造与撤销缺失、跨租户越权/角色提升/批量赋值、SQL 注入与检索边界、存储型 XSS/CSP、Webhook SSRF 与重定向、附件路径穿越与导出泄漏六类真实根因，并补齐可复跑安全回归测试（浅层修补必败：naive 46/92、初始 45/92；实测可用 agent 模型需 36 轮/65 次工具调用/约 13 分钟才达 100 分；通用 flash 模型 30 轮仅 22/92）。

---

## 1. 交付清单（对照 4 条验收）

| 验收 | 交付物 | 位置 / 证据 |
| --- | --- | --- |
| 1 一道完整的题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | 任务说明（红队报告 + 完整契约 + 难度定位）；v1.4 可运行初始工作区（含合成演示库与 17 个公开回归）；v1.5 参考解（+16 个安全回归测试）；独立 verifier（92 项隐藏测试）；Rubric；Blocking Criteria | `task/TASK.md`；`task/workspace/`；`task/reference_solution/`；`verifier/`；`docs/RUBRIC.md`；`docs/BLOCKING_CRITERIA.md` |
| 2 Rubric 准确、具体、可执行，覆盖代码质量、测试质量、修改范围、代码规范四方面 | 四维各 10 分、逐项机检（含“新增测试放到漏洞基线上必须失败”的实证与断网代理运行）；另有 8 条 Blocking Criteria | `docs/RUBRIC.md`；`docs/BLOCKING_CRITERIA.md`；`verifier/rubric_check.py`；实跑 `evidence/reference-pass.txt` |
| 3 附至少一个主流强模型的试做结果（输出与判分） | 两种可用 DeepSeek V4.1 Flash 变体的完整 agent 试做（工具调用循环、只给 TASK.md + 初始工作区、未看 verifier/参考解）；原始 transcript、改动 diff、verifier 判分报告 | `trials/`；`trials/README.md`；`trials/*/verifier-*.txt`；`trials/*/transcript.md` |
| 4 附来源与授权说明 | 全原创 + 合成数据；依赖许可证表；MIT 授权覆盖 AI 训练/评测与改写 | `SOURCE_AND_LICENSE.md`；`LICENSE` |

---

## 2. 实跑结果（全部原始输出在 `evidence/`，可一键复跑）

| 候选 | 隐藏测试 | 总分 | Blocking | 结果 | 报告 |
| --- | --- | --- | --- | --- | --- |
| 参考解 `task/reference_solution` | **92 / 92** | **100.00** | 8/8 | **RESOLVED** | `evidence/reference-pass.txt` / `.json` |
| 初始漏洞状态 `task/workspace` | 45 / 92 | 57.35 | BC1 通过，BC2–BC8 失败 | NOT RESOLVED | `evidence/initial-fail.txt` / `.json` |
| 空提交 `negative/empty`（与初始字节一致） | 45 / 92 | 57.35 | BC1 通过，BC2–BC8 失败 | NOT RESOLVED | `evidence/empty-fail.txt` / `.json` |
| 表面修补 `negative/naive`（黑名单/字符串替换/只拦 `127.0.0.1`/只补部分校验、不补测试） | 46 / 92 | 58.00 | BC1 通过，BC2–BC8 失败 | NOT RESOLVED | `evidence/naive-fail.txt` / `.json` |
| 候选自测（参考解 `pytest -q`） | 33 passed | — | — | — | `evidence/tests.txt` |
| 初始工作区公开回归（`test_public.py`） | 17 passed | — | — | — | `evidence/baseline-public-tests.txt` |

要点：初始/空提交在 7 个安全组上大面积失败（A 5/11、B 2/14、C 2/8、D 2/9、E 3/9、F 4/9、G 4/9），而 R 组 23/23 通过——说明“题是能跑的、bug 是真的”；naive 修补只多过 1 项（46/92），证明只做 `escape()`/黑名单无法通过，必须做根因修复。

模型试做结果见 §5 与 `trials/README.md`。

---

## 3. 仓库结构

```
task/
  TASK.md                     任务说明：背景、红队报告 A–F、完整接口/页面契约、范围与规范、评分摘要
  workspace/                  v1.4 初始环境（候选解题起点；可独立启动；17 公开回归；合成演示库）
  reference_solution/         v1.5 参考修复（可独立启动；33 测试全绿；与 workspace 的 diff 即参考补丁）
verifier/
  run_verifier.py             独立评测入口：隐藏测试 → Rubric → Blocking → 分数/JSON/文本报告
  hidden_tests/               92 项隐藏用例（HTTP + 本地回环 + Chromium；A–G 七组 + R 回归）
  rubric_check.py             四维可执行 Rubric（含候选测试在漏洞基线上的失败数、断网代理、静态扫描）
docs/
  RUBRIC.md                   评分规则（四维 10 分逐项 + 计分公式 + 参考判例）
  BLOCKING_CRITERIA.md        8 条硬性门槛与判定细节
evidence/                     参考解/初始/空提交/naive 的原始报告与 JSON、环境、汇总
negative/                     empty（空提交基线副本）、naive（表面修补反例）
trials/                       harness + 可用模型探测 + 各模型试做记录/改动/判分
scripts/                      run_evidence.py（一键重跑全部证据）、run_pytest.py
SOURCE_AND_LICENSE.md, LICENSE, README.md
```

---

## 4. 快速开始

```bash
# 1) 运行参考解的测试（33 passed）
cd task/reference_solution && pip install -r requirements.txt -r requirements-dev.txt && python -m pytest -q

# 2) 独立评测参考解（92/92，100 分，RESOLVED）
python verifier/run_verifier.py --target task/reference_solution \
  --out evidence/reference-pass.txt --json evidence/reference-pass.json

# 3) 独立评测初始漏洞状态（45/92，NOT RESOLVED）
python verifier/run_verifier.py --target task/workspace \
  --out evidence/initial-fail.txt --json evidence/initial-fail.json

# 4) 一键重跑全部证据（参考解/初始/空提交/naive + 测试 + 环境）
python scripts/run_evidence.py

# 5) 复现模型试做（需要可用的模型 API key；本机账号仅开放 deepseek-v4.1-flash / -agent）
python trials/harness.py --model deepseek-v4.1-flash-agent --label deepseek-v4.1-flash-agent
python verifier/run_verifier.py --target trials/deepseek-v4.1-flash-agent/workspace \
  --out trials/deepseek-v4.1-flash-agent/verifier-report.txt \
  --json trials/deepseek-v4.1-flash-agent/verifier-report.json
```

环境：Python 3.11+、`fastapi`、`uvicorn`、`pytest`、`httpx`、`playwright`（Chromium）；离线可跑（Webhook 用本机回环接收器 + 配置 `webhook_trusted_hosts: ["localhost"]`）。本机实测版本见 `evidence/env.txt`。

访问与离线：仓库为公开（`repo_visibility=public`），可直接 `git clone https://github.com/laisy25/clawhunt-8254-security-patching.git`；若评审网络无法访问 GitHub，可用镜像/打包 zip 离线交付，`evidence/INTEGRITY.sha256` + `evidence/INTEGRITY.md` 支持逐文件与目录摘要核对（`python scripts/build_integrity.py --check`），不依赖在线访问即可复跑。若客户要求私有化，可将仓库设为 private 并临时授权评审账号；或直接使用离线包（同一提交、同一完整性清单）。

---

## 5. 主流模型试做结果（输出与判分）

> **可用性如实声明**（`trials/availability-probe.txt`）：本机模型账号仅开放 `deepseek-v4.1-flash` 与 `deepseek-v4.1-flash-agent`；`claude-opus-5-5`、`claude-sonnet-5-5`、`claude-haiku-5-5`、`gpt-6.2-sol`、`gpt-6.2-astra` 均返回 403 `INSUFFICIENT_BALANCE`，`deepseek-v4.1-flash-official` 返回 402；故只对两个真实可用模型做了完整试做（平台评审模型同为 DeepSeek V4.1 Flash 系列），未编造任何不可用模型的结果；也未实测更弱模型，因此**不宣称“所有强模型通过率不高”**。

| 试做 | 模型 | 预算 | 实际轮次 / 工具调用 | 用时 | 隐藏测试 | 总分 | Blocking | 结果 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `deepseek-v4.1-flash-agent` | 36 轮 / 8192 tok / 1100s | 36 轮 / 65 次（读 30、命令 4、写改 20；新增 17 个测试） | 769 s（12.8 min） | **92 / 92** | **100.00** | 8/8 PASS | **RESOLVED** |
| T2 | `deepseek-v4.1-flash` | 30 轮 / 8192 tok / 900s | 30 轮 / 42 次（读 27、命令 0、写改 9；无新增测试） | 278 s（4.6 min） | 22 / 92 | 39.35 | 全部 FAIL | **NOT RESOLVED** |

试做方法（如实记录，详见 `trials/README.md`）：
- 模型只看到 `task/TASK.md` + `task/workspace/` 的沙箱副本；**看不到**参考解、`verifier/`、隐藏测试或本 README；无人工提示、无人工改写模型输出。
- 由 `trials/harness.py` 驱动：OpenAI 兼容 `/chat/completions` + 原生 `tools`（`list_files/read_file/edit_file/write_file/run_command/finish`）；`run_command` 仅允许 `python -m pytest` / `python -m compileall`；写入范围与真实候选约束一致（受保护文件不可改）。
- 结束后对模型最终工作区运行同一 `verifier/run_verifier.py`，保存 `changes.diff`、`transcript.md/jsonl`、`meta.json` 与判分报告。

结果解读：
- **T1（agent 变体）**：36 轮用满、未调用 `finish`，但补丁与自写 17 个回归测试已完成；其 `app/service.py`（≈25 KB）与参考解（≈45 KB）结构/体积显著不同，却仍 92/92 全过——同时构成**实现无关性证据**（隐藏测试不认参考解写法）；其 17 个新测试在 v1.4 基线上 17/17 失败、自身工作区 34 passed。
- **T2（通用 flash）**：30 轮内未跑过一次测试、末段 3 轮工具参数缺失报错；只修了少数点并重写坏 `service.py`，导致 500 与回归失败（R 8/23），22/92、39.35 分。说明“模型能力/预算不足或半成品重写”会显著失败，naive 表面修补也只有 46/92。
- 结论：本题不是“加 escape/黑名单”能过的题——浅层修补 58 分；完整修复需要覆盖 6 类根因 + 兼容 + 自证测试，实测需 ≈65 次工具调用、约 13 分钟的 agent 级工作。更强模型（Claude/GPT）因账号余额不足未测，可按 `trials/README.md` 的命令在余额可用后补齐。

---

## 6. 题目设计要点

- **六类真实根因（A–F）+ 既有回归（R）**：每类都有多个绕过变体与边界条件（算法混淆/会话绑定/撤销、最后所有者不变式、邀请单次/过期、分享过期/下载开关/附件归属、LIKE 转义与排序白名单、属性逃逸与 URL scheme、IPv4-mapped/混淆数字 IP/重定向、遗留恶意元数据与 ZIP 条目）。
- **难度来自“必须全部正确 + 保持兼容 + 补可复跑测试”**：点数 92 项隐藏用例覆盖正常路径、绕过路径与浏览器实测；任一安全组有失败即 Blocking 失败；同时要求新增测试在漏洞基线上失败 ≥4（防空转测试）。
- **实现无关**：只断言 `TASK.md` 的对外路径、字段、状态码、错误码、`data-testid` 与浏览器可见行为；不要求内部模块/函数名。参考解与 `negative/naive` 使用同一基线，差异即根因修复。
- **反作弊**：受保护文件哈希、白名单路径、改动行数上限、静态危险 API/测试后门扫描、断网代理运行、候选测试在漏洞基线上的失败数。
- **可复现**：全部为本机实跑；`scripts/run_evidence.py` 一键重跑；Webhook 仅回环地址；数据全合成、无真实数据/凭证/隐私。

---

## 7. 来源与授权

- 全部代码、任务、评测、数据为交付方原创；演示数据为合成虚构；无第三方素材/真实数据/有效凭证/隐私。
- 以 **MIT License** 发布（`LICENSE`）：允许使用、修改、再分发、AI 训练与评测、改写加工。
- 依赖仅 `fastapi`、`uvicorn`（运行时）与 `pytest`、`httpx`、`playwright`（测试）；许可证与版本见 `SOURCE_AND_LICENSE.md` 与 `evidence/env.txt`。
- 模型试做输出由第三方模型 API 生成，按模型服务条款使用；仅作为评测样例随题附带。
- Harbor 映射：`task/TASK.md`→instruction、`task/workspace/`→environment、`verifier/`→tests、`task/reference_solution/`→solution；详见 `SOURCE_AND_LICENSE.md` §5。

---

## 8. 关键文件索引

- 任务与契约：`task/TASK.md`
- 评分：`docs/RUBRIC.md`、`docs/BLOCKING_CRITERIA.md`、`verifier/run_verifier.py`、`verifier/rubric_check.py`
- 证据：`evidence/reference-pass.txt`、`evidence/initial-fail.txt`、`evidence/empty-fail.txt`、`evidence/naive-fail.txt`、`evidence/summary.json`、`evidence/HIDDEN_TESTS.md`（92 项清单：组/名称/参考解/T1/T2 逐项结果/首条断言）、`evidence/INTEGRITY.md` + `evidence/INTEGRITY.sha256`（关键工件 SHA-256、目录摘要、线上/本地同源核对命令）、`evidence/README.md`
- 模型试做：`trials/README.md`（含客户自带 key 的一步复跑命令）、`trials/availability-probe.txt`、`trials/deepseek-v4.1-flash-agent/`、`trials/deepseek-v4.1-flash/`
- 来源授权：`SOURCE_AND_LICENSE.md`、`LICENSE`
