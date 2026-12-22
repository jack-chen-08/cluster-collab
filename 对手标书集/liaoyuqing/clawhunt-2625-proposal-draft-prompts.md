# 招商方案书 AI 章节 · 起草提示词与 Schema（v1）

四章招商方案书正文的起草提示词、输出 Schema 与后置校验。每章独立调用，可以只重写其中一章；所有素材引用都带 `ref_id`，越界引用、金额与折扣、承诺性用语都在生成之后被拦下。

运行环境：Python 3.11+，`jsonschema`、`PyYAML`；测试用 `pytest`。不需要数据库、不需要模型密钥。

## 1. 快速开始

```bash
python -m pip install -r requirements.txt
python -m pytest
```

预期输出（离线、无模型调用）：

```
71 passed in ~3s
```

跑一家虚构企业的四章，结果落 JSON：

```bash
python -m proposal_draft run --org org_a_starharbor --json docs/checks/run-org_a.json
python -m proposal_draft rewrite --org org_b_cloudnest --section benefits
```

`run` 跑全部四章，`rewrite` 只重跑一章（局部重写的入口）。两条命令默认走离线回放：`fixtures/<org>/expected/*.json` 被当作模型返回，喂进与线上完全相同的提示词渲染、Schema 校验、引用校验、词表扫描与复核级别判定。

## 2. 目录结构

| 路径 | 作用 |
| --- | --- |
| `prompts/meta.yaml` | 四章元数据：顺序、名称、允许素材类型、L2/L3 复核级别、词表位置 |
| `prompts/01-understanding.md` | 第 1 章「我们理解的需求」提示词 v1 |
| `prompts/02-space-plan.md` | 第 2 章「推荐空间方案」提示词 v1 |
| `prompts/03-benefits.md` | 第 3 章「会员权益串联说明」提示词 v1 |
| `prompts/04-resource-plan.md` | 第 4 章「产业资源对接计划」提示词 v1 |
| `schemas/section.schema.json` | 章节输出 Schema（draft 2020-12） |
| `guardrails/commitment_words.yaml` | 承诺词表 + 重试策略 + 重试修复指令 |
| `guardrails/money_words.yaml` | 金额 / 折扣 / 优惠词表与正则 |
| `proposal_draft/validator.py` | 后置校验：Schema、ref_id、金额、承诺词、复核级别 |
| `proposal_draft/pipeline.py` | 单章生成与重试编排 |
| `proposal_draft/sections.py` | 章节元数据、按章裁剪输入、提示词渲染 |
| `proposal_draft/wordlists.py` | 词表加载、全角归一、扫描 |
| `proposal_draft/llm.py` | 模型客户端：回放用 `ScriptedLLM`，`--live` 用标准库 HTTP |
| `proposal_draft/samples.py` | 虚构企业样例加载 |
| `proposal_draft/cli.py` | 命令行入口 |
| `fixtures/` | 3 家虚构企业的完整输入与期望输出 |
| `tests/` | 回归测试（71 个用例） |
| `docs/checks/` | 实测证据：pytest 日志、回放结果、逐条 AC 证据 |

## 3. 每章调用与输入裁剪

`meta.yaml` 给每章声明 `allowed_material_kinds`。第 1、2 章只能看到 `space_intro` 与 `resource_category`；第 3 章只能看到 `benefit_entry` 与 `space_intro`；第 4 章只能看到 `resource_category` 与 `space_intro`。`build_section_input()` 按这份声明裁剪，其它章节的素材根本不会出现在提示词里，所以"引用越界"在输入端就被压窄了，后置校验再兜一层。

通用输入四个部分：线索行业与需求（`lead`）、已确认纪要摘要（`minutes`）、报价项的产品与数量（`quote_items`，结构上就没有金额字段）、本章允许引用的素材（`materials`，每条带 `ref_id` 与 `status`）。

## 4. 输出 Schema 与后置校验

章节输出固定五个字段：`section_key`、`paragraphs`（3–6 段，每段 ≤200 字）、`bullets`（可选，≤8 条）、`cited_refs`（≥1，必须来自本章输入）、`claims_needing_check`。Schema 用 `additionalProperties: false` 关死，多写字段直接判非法。

后置校验顺序固定，任一步失败都不会被后面的步骤掩盖：

1. Schema 校验，并核对返回的 `section_key` 与请求的那一章一致（防止模型串章）。
2. `cited_refs` 里每个 ref_id 都必须存在于本章输入（`unknown_ref`）。
3. 金额与折扣扫描（`money_hit`）——确定性规则，不重试。
4. 承诺词扫描（`commitment_hit`）——命中后重试一次。
5. 复核级别：默认 L2（招商主管）；`cited_refs` 命中 `status != published` 的素材时升级为 L3（招商总监）。

第 5 步只升级级别、不判失败：未发布的权益出现在内稿里是可以的，但它不能由招商主管签字放行。

## 5. 重试策略

`guardrails/commitment_words.yaml` 的 `retry_policy` 是唯一来源：`max_retries: 1`、`retry_on_codes: [commitment_hit]`。也就是说只有承诺词允许重试；Schema、ref_id、金额三类是确定性违规，重试只会白烧一次调用，直接判失败。重试时把 `repair_hint` 追加到提示词尾部，要求模型删去承诺表述而不是换同义词。

## 6. 对接点（其他工单的接口桩）

本单不连任何外部服务，三处上游在 `proposal_draft/stubs.py` 里留了接口桩，接真实工单时替换实现即可：

| 桩 | 替换点 | 需要的真实数据 |
| --- | --- | --- |
| `MaterialService.fetch(org_id, section_key)` | 素材服务 | 空间介绍、会员权益条目、资源类别，每条带 `ref_id` 与 `status` |
| `MinutesService.latest_confirmed(org_id)` | 纪要服务 | 已确认的纪要摘要（只取 confirmed） |
| `QuoteService.selected_items(org_id)` | 报价服务 | 产品与数量，**金额字段在出口处剔除** |

接入时保持 `LeadInput` 的字段不变（`lead` / `minutes` / `quote_items` / `materials`），提示词与校验都不需要改。

## 7. 依赖与假设

- 依赖：`jsonschema`（Schema 校验）、`PyYAML`（元数据与词表）。测试另需 `pytest`。没有第三方模型 SDK，`--live` 走标准库 `urllib`。
- 假设：素材服务返回的每条素材都有稳定的 `ref_id` 与 `status`；`status == "published"` 表示已发布，其余取值（`draft`、`pending_review`、`archived` 等）一律视为未发布。
- 假设：金额在进入本模块之前就已剥离，`QuoteItem` 结构上没有金额字段，也不做金额计算。
- 时区与语言：提示词与词表都是中文（zh-CN），全角数字/标点会先归一为半角再匹配。

## 8. 验收对照（AC → 测试）

| AC | 判据 | 测试文件与用例 |
| --- | --- | --- |
| AC1 12 个用例回放全部通过 Schema 校验与金额拦截 | 3 家 × 4 章，逐例断言 `ok`、`schema_valid`、`codes == set()`；另有一个整包 12/12 的汇总用例与一个"短段落必红"的反向对照 | `tests/test_ac1_replay_12_cases.py::test_ac1_replay_case`（12 个参数化用例）、`::test_ac1_all_twelve_in_one_pass`、`::test_ac1_schema_rejects_short_paragraph`；金额侧见 `tests/test_money_guard.py::test_money_sentence_is_blocked`（7 个参数化用例） |
| AC2 引用输入之外的 ref_id 判失败 | 造一个不存在的 ref、一个跨章 ref，断言 `unknown_ref` 且 `ok=False` | `tests/test_ac2_unknown_ref.py::test_ac2_unknown_ref_fails`、`::test_ac2_ref_outside_chapter_scope_fails`、`::test_ac2_verdict_lists_every_bad_ref` |
| AC3 承诺词触发重试，仍命中则失败 | 两次都脏 → `attempt_count == 2` 且失败；先脏后净 → 通过；金额违规 → 只调用一次 | `tests/test_ac3_commitment_retry.py::test_ac3_retry_once_then_fail`、`::test_ac3_retry_succeeds_when_second_draft_is_clean`、`::test_ac3_money_hit_does_not_retry`、`::test_ac3_each_banned_term_is_caught` |
| AC4 引用未发布权益判 L3 | 引用 `status=draft` / `pending_review` 的权益条目后 `review_level == "L3"`；不引用时保持 L2 | `tests/test_ac4_unpublished_benefit_l3.py::test_ac4_unpublished_benefit_escalates_to_l3`（2 个参数化用例）、`::test_ac4_published_only_stays_l2`、`::test_ac4_other_chapters_are_l2` |

其余测试：`tests/test_prompt_contract.py`（15 例，提示词条款、按章裁剪、单章隔离、CLI 只跑一章）、`tests/test_hygiene.py`（10 例，禁本机路径、禁本机地址、禁密钥、禁真实企业名、样例必须标注虚构）。

实测证据见 `docs/checks/pytest.log`（71 passed）与 `docs/checks/ac-matrix.md`（逐条命令与原始输出）。

## 9. 已知限制

- 词表是黑名单，不是语言模型判别：换个没收录的说法仍可能漏过，需要随实际拦截情况补词。`tests/test_money_guard.py` 与 `tests/test_ac3_commitment_retry.py` 里每个被拦的句子都是回归样本。
- 200 字限制按归一化后的字符数计算（去掉首尾空白、折叠内部空白），不是按字节。
- 提示词本身不做事实核查：`claims_needing_check` 是模型自报的不确定项，人工复核仍需逐条读。
- `--live` 只是可选项，回归测试完全不依赖它；没有配置模型时 `--live` 会直接报缺环境变量，不会静默回退到回放。

## 10. 数据说明

`fixtures/` 下三家企业（星海科创、云栖智造、青禾文创）全部为虚构样例，仅用于回归测试；输入里的企业名统一用 `[ORG_1]` 占位，`sample_name` 字段显式标注"虚构样例"。仓库内不含任何真实个人信息、真实企业信息或客户名称。

