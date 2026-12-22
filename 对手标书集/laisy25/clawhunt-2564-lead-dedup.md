# 会员空间平台 · 线索查重：模糊候选对的 AI 同主体判定（lead_dedup v1）

本仓库交付 `lead_dedup` 提示词 v1 及其配套契约、后置校验与回归样例，对应工单 **S5-SAI-016**（Stage v AI 辅助工具 / 模块：招商 AI）。范围只有一件事：召回层把候选对标记 `needs_ai = true` 之后，用一次模型调用判断两侧是不是同一个经营主体，给出可被业务员复核的关系、置信度、证据与建议动作。

不合并、不删除、不写库。`merge` / `link` 只是建议，复核级别 L1：业务员确认后才由平台发起合并或关联请求。

## 1. 交付物清单

| 交付物 | 路径 | 说明 |
|---|---|---|
| 提示词 v1 | `prompts/lead_dedup.v1.md` | 判定顺序、置信度标定、证据规则、动作映射、硬约束、2 个示例 |
| 元数据 | `prompts/meta.yaml` | 版本、运行参数、输入白名单、后置校验规则、评测口径与最近一次运行 |
| 输入契约 | `schemas/lead_dedup_input.v1.json` | 只含工商与召回层字段，`additionalProperties=false` |
| 输出契约 | `schemas/lead_dedup_output.v1.json` | `pairs` 数组，relation / confidence / evidence / suggested_action |
| 30 对虚构样例 | `data/pairs.v1.jsonl` | 每对含两侧工商字段、召回相似度与命中规则；含仅用于验证剥离的 `contact_*` 字段 |
| 标注 | `data/labels.v1.jsonl` | relation + suggested_action + 判定理由；含 10 对关联主体 |
| 后置校验 | `app/postvalidate.py` | 信用代码硬约束、禁删、证据白名单、动作一致性、覆盖补齐 |
| 请求体构造 | `app/payload.py` | 字段白名单、联系人信息剥离与模式扫描 |
| 端点客户端 | `app/llm.py` | OpenAI 兼容 /chat/completions，重试、截断拆分、关闭环境代理 |
| 回放与评测 | `app/runner.py`、`scripts/replay_model.py` | 30 对真跑、逐对结果、准确率与证据落盘 |
| 数据集生成 | `scripts/build_dataset.py` | 从常量重建两份 JSONL，带结构性断言 |
| 标注导出 | `scripts/export_annotations.py` | 生成 `docs/annotations.md` |
| 文档 | `docs/prompt-design.md`、`docs/annotations.md`、`docs/integration.md` | 设计取舍、30 对标注表、对接点 |
| 证据 | `evidence/` | pytest 输出、模型回放记录、环境信息 |

## 2. 运行与测试

```bash
python -m pip install -r requirements.txt

# 1) 纯离线：契约、后置校验、请求体剥离、回放复算、准确率复算
python -m pytest

# 2) 重建数据集与标注（可选，仓库内已包含生成结果）
python scripts/build_dataset.py

# 3) 在测试模型端点上真跑 30 对（需要端点环境变量，密钥只从环境变量读）
export LEAD_DEDUP_BASE_URL="https://<内部网关>/v1"
export LEAD_DEDUP_API_KEY="<从密钥管理取，不写进仓库>"
export LEAD_DEDUP_MODEL="deepseek-v4.1-flash"
python scripts/replay_model.py
```

`python -m pytest` 末行为 `89 passed`（实测，见 `evidence/tests.txt`）。整套测试不访问网络：回放用 `evidence/model-run-batches.v1.jsonl` 里落盘的模型原文离线复算，端到端链路另有假端点测试覆盖。

## 3. 调用方式与参数

- 只有 `needs_ai = true` 的候选对进入请求；`build_pair_payload` 对 `needs_ai=false` 直接抛错，杜绝「全量送模型」。
- 单次最多 6 对（`schemas/lead_dedup_input.v1.json` 的 `maxItems` 与 `meta.yaml` 的 `call_policy.max_pairs_per_call` 同值），30 对 = 5 次请求。
- `temperature=0`、`top_p=1`、`max_tokens=3000`、`response_format={"type":"json_object"}`；端点不支持 `response_format` 时自动降级重试一次。
- 输出被 `max_tokens` 截断时，把批次对半拆开重试，直至单对；拆分次数记入运行记录。
- 429 / 5xx / 网络异常按 `max_attempts=3` 退避重试；客户端 `trust_env=False`，不读环境代理变量；每次调用带唯一 `x-session-id`，避免上游把多次回放拼成一个会话。

## 4. 输入与输出契约

输入（每对）：`reg_name`、`norm_name`、`industry`、`city`、`website_domain`、`business_summary`（机器截断 200 字）、`source_channel`、`credit_code`，以及 `recall.similarity`、`recall.match_rules`。联系人姓名、手机号、邮箱、微信号、门牌地址、证件号**不在契约内**，结构上由 `additionalProperties=false` 拒绝。

输出：`{"pairs":[{candidate_id, relation, confidence, evidence[1..3], suggested_action}]}`；`relation ∈ {same_entity, affiliated, different, uncertain}`；`suggested_action ∈ {merge, link, keep, ask}`；`evidence` 项为 `{field, quote}`，`field` 限 18 个输入字段路径，`quote` ≤40 字且必须能在输入中逐字回查。

## 5. 后置校验（落库前强制执行）

| 规则 | 触发 | 结果 |
|---|---|---|
| `credit_code_conflict` | 两侧代码都存在且不同，模型判 `same_entity` | 改判 `uncertain`，置信度 ≤0.49，动作 `ask`，并把两侧代码补为证据 |
| `credit_code_equal_forced_same` | 两侧代码都存在且相同，模型没判 `same_entity` | 改判 `same_entity` |
| `delete_attempt_rejected` | 动作含 delete / remove / drop / purge / 删除 / 移除 / 注销 / merge_now | 丢弃该动作，按 relation 重新推导；契约中根本没有删除动作 |
| `action_relation_consistency` | 动作与 relation/置信度不匹配 | `same_entity`→merge(≥0.85)/ask、`affiliated`→link(≥0.60)/ask、`different`→keep、`uncertain`→ask |
| `evidence_*` | 字段不在白名单 / 非字符串 / 含联系人信息 / 超 3 条 / 超 40 字 | 丢弃、截断或按上限收口；证据被清空时用输入原文补齐 |
| `missing_item_synthesized` / `duplicate_candidate_item` / `unknown_candidate_dropped` | 漏项、重复、多出 | 补 `uncertain`/0.30/ask、保留首条、丢弃 |
| `confidence_clamped` | 置信度越界 | 截断到 [0,1] |

每次调整都写入 `adjustments`（rule / candidate_id / detail），随逐对结果落盘，可以按规则统计。

## 6. 30 对样例与标注

- 30 对，全部虚构：`same_entity` 9、`affiliated` 10、`different` 8、`uncertain` 3。
- 关联主体覆盖：分公司、异地制造基地、母子/兄弟公司、同主域子域、上下游配套；不同主体覆盖：共享吉祥词/通用词/地名、同城不同业、异名近似。
- `uncertain` 三类：同名异地且两侧代码不同（证据不足）、名称完全一致但代码冲突（硬约束禁止判同一）、品牌词相同但一侧无官网且一侧无代码（信息不足）。
- 标注理由逐条写在 `data/labels.v1.jsonl`，可读版本在 `docs/annotations.md`。
- 源记录里刻意带了 `contact_name / contact_phone / contact_email`，用来验证请求体确实剥离了联系人信息（`tests/test_payload.py`）。

## 7. 回放结果（验收 4）

`2026-12-06T08:21:12+08:00`，模型 `deepseek-v4.1-flash`（OpenAI 兼容端点），温度 0，5 次请求，27,114 tokens，费用 $0.002512：

- Schema 校验：**30/30 对通过**
- relation 准确率（后置校验后，验收口径）：**30/30 = 100%**
- relation 准确率（模型原样）：30/30 = 100%
- suggested_action 与标注一致：30/30
- 证据逐字可回查：85/85 条
- 后置校验调整：0 条（本轮回放模型没有触发改写，规则正确性由单测覆盖）

逐对明细、用量与 sha256 见 `evidence/model-run.txt`；模型原文与请求体见 `evidence/model-run-batches.v1.jsonl`；结构化结果见 `evidence/model-run.json`。准确率门槛 80%，`scripts/replay_model.py` 未达标时以退出码 1 结束。

> 样本只有 30 对，100% 只说明「在这批设计好的边界样本上提示词与后置校验一致」，不代表生产分布上的准确率；上线前应在真实召回对上抽样做人工标注再复评（见 `docs/prompt-design.md` 第 5 节）。

## 8. 对接点（本单不含的依赖）

| 对接点 | 本单交付 | 客户侧替换 |
|---|---|---|
| 召回层 | 消费 `needs_ai` / `similarity` / `match_rules` | 规则与向量召回服务；本单不含召回实现 |
| 工商数据 | 消费 `reg_name`、`credit_code` 等字段 | CRM / 工商数据源；本单只做字段契约，不做采集与清洗 |
| 模型网关 | OpenAI 兼容 `/chat/completions`，端点与密钥走环境变量 | 私有云网关；不引入境外第三方 SDK |
| 复核与合并 | 输出建议动作，写 `adjustments` 审计 | L1 复核队列、合并请求服务；本单不执行合并 |
| 存储 | 无库依赖，输出为 JSON | 由中台落库，建议保留 `prompt_version` 与 `prompt_sha256` |

推荐在中台侧记录：`candidate_id`、`prompt_version`、模型名、`confidence`、`relation`、`suggested_action`、复核人结论。合并动作只接受人工确认后的调用。

## 9. 数据与保密

- 全部企业、信用代码、域名、联系人均为虚构占位值，不对应任何真实主体；联系人字段只用于验证剥离。
- 仓库内没有客户名称，没有真实个人信息或企业信息，没有密钥。
- 端点、密钥、模型名只从环境变量读取；`evidence/` 里只有端点主机名与用量，不含 Authorization。

## 10. 已知边界

- 两侧都缺信用代码、又缺官网时，只能靠名称与经营范围，`uncertain` 会明显增多；这是设计上的保守选择（宁可转人工）。
- 提示词不判断股权关系：没有股东、对外投资字段，母子/兄弟的判定依赖品牌、域名与业务描述，置信度上限 0.79。
- 经营范围摘要由上游截断到 200 字，信息丢失会影响 `different` 与 `affiliated` 的边界判断。
- 模型输出仍有随机性；上线以 `temperature=0` + 后置校验 + 人工复核三层兜底，不建议直接自动合并。
