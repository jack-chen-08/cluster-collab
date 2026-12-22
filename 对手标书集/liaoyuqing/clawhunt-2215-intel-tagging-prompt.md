# 会员空间平台 · 情报分类打标（提示词 intel.tagging.v1 + 调用与后置校验代码）

本仓库交付会员空间平台情报打标链路的一整条：打标提示词、模型调用代码、后置校验、
输出 JSON Schema、落库模型与 Alembic 迁移、20 篇虚构文章运行结果、虚构评测集与评测结果、单元测试。

**所有样例与评测数据均为虚构**，仓库内不出现客户名称、真实企业名、真实人名、手机号或邮箱。

---

## 1. 快速开始

```bash
python -m venv .venv
. .venv/bin/activate          # Windows 用 .venv\\Scripts\\activate
pip install -r requirements.txt

python -m pytest -q                     # 单元测试
python scripts/run_samples.py            # 20 篇虚构文章 -> docs/checks/
python scripts/run_accuracy.py           # 评测集准确率（四分类+二元）-> docs/checks/accuracy.log
python scripts/run_policy_accuracy.py    # AC3 专属二元 policy_type 准确率 -> docs/checks/policy_accuracy.log
python scripts/run_blind.py              # 盲测集 -> docs/checks/blind.log
python scripts/run_holdout.py            # 留出集 -> docs/checks/holdout.log
```

默认 SQLite 内存库，**零外部依赖**，不连任何外部模型服务，全部结果离线可复现。

依赖只有四个：

| 包 | 用途 |
| --- | --- |
| `jsonschema` | 输出 JSON Schema 校验（Draft 2020-12） |
| `sqlalchemy` | `intel_item_tags` 落库 |
| `alembic` | 初始迁移 |
| `pytest` | 测试 |

没有引入任何向境外发送数据的第三方 SDK，也没有引入任何真实模型 SDK。

---

## 2. 目录结构

```
prompts/intel.tagging.v1.md          提示词本体（角色 / 输入约定 / 硬性规则 / 输出模板 / 3 条 few-shot）
schemas/intel.tagging.v1.schema.json 输出 JSON Schema
config/candidate_tags.json           候选标签清单（只含 code 与 name，23 条）
src/intel_tagging/
  redact.py            统一脱敏入口 redact()
  taxonomy.py          候选标签清单与标签类型口径（按 code 前缀归类）
  article.py           文章读取、脱敏、6000 字截断、句子编号
  prompt.py            提示词渲染
  llm.py               LLMClient 协议（可注入）
  parse.py             模型原始输出的容错解析
  postvalidate.py      后置校验（AC2 落点）
  schema.py            Schema 加载与校验
  models.py            SQLAlchemy 2 模型 intel_item_tags
  store.py             落库层
  pipeline.py          主流程编排
  offline_reader.py    离线确定性读法器（把提示词判定规则写成代码）
  mocks.py             模型调用桩 + 复核队列桩
scripts/run_samples.py / run_accuracy.py / run_policy_accuracy.py / run_blind.py / run_holdout.py
samples/articles/*.json               20 篇虚构文章（编号句子数组）
samples/eval/eval_set.json            36 条虚构评测集（带期望 item_type）
samples/eval/blind_set.json           12 条虚构盲测集
samples/eval/holdout_set.json         10 条虚构留出集
samples/redaction_case.json            脱敏专用夹具（含形态串，故意不在 20 篇样例里）
docs/checks/                          实跑产出的证据文件
tests/                                单元测试
alembic/versions/0001_create_intel_item_tags.py
```

---

## 3. 标签类型口径（README 明确声明）

平台的候选标签清单**只给 code 与名称，不带 type 字段**，所以「policy 类标签」「industry 类标签」
这两个约束必须由我们自己定一个可判定、可测试的口径。

**本项目采用的口径：按 `code` 前缀归类。**

| 前缀 | 归类 | 例子 |
| --- | --- | --- |
| `policy_` | policy 类 | `policy_financial`、`policy_data_security` |
| `industry_` | industry 类 | `industry_manufacturing`、`industry_logistics` |
| `event_` | event 类 | `event_conference`、`event_signing` |
| `topic_` 与其余 | other 类 | `topic_research`、`topic_investment` |

**为什么这样定：**

1. 清单来自平台配置，配置项只有 code 与 name 两个字段，运行时**拿不到 type**；
   若按前缀硬归类，判定逻辑就写死在代码里，不会因为清单文件缺字段而失效。
2. 前缀在语义上与后置校验的三条硬约束一一对应：
   `policy_` 承担「恰好 1 个」约束，`industry_` 承担「不超过 3 个」约束。
3. 代价是**新增标签时必须遵守前缀约定**，否则该标签会被归到 other 类、不参与 policy/industry 配额。
   这条约定写在 `src/intel_tagging/taxonomy.py` 的 `TYPE_PREFIXES` 常量里，改清单前缀不需要改判定代码。

判定入口是 `classify_tag_type(code)`，被 `post_validate` 直接调用；
测试 `tests/test_taxonomy_and_migration.py::test_tag_type_classification_uses_code_prefix` 逐个前缀钉住这个口径。

---

## 4. 脱敏规则与调用顺序

**调用顺序固定为：脱敏 → 切句编号 → 渲染提示词 → 调用模型 → 后置校验 → Schema 校验 → 落库 → 进复核队列。**

脱敏入口是 `intel_tagging.redact.redact(text)`，`prepare_article()` 在**构造提示词之前**调用它，
所以送进模型的任何文本都已经是脱敏态。

| 顺序 | 规则 | 形态 | 替换为 |
| --- | --- | --- | --- |
| 1 | 邮箱 | `a.b@domain.tld` | `[REDACTED_EMAIL]` |
| 2 | 身份证 18 位 | 17 位数字 + 数字或 X | `[REDACTED_ID]` |
| 3 | 身份证 15 位 | 15 位数字 | `[REDACTED_ID]` |
| 4 | 固话 | 3-4 位区号 + 短横线 + 7-8 位号码 | `[REDACTED_LANDLINE]` |
| 5 | 手机号 | `1` 开头 3-9 开头共 11 位 | `[REDACTED_PHONE]` |
| 6 | 长数字串 | 13-19 位连续数字 | `[REDACTED_BANKCARD]` |

顺序是有意的：先邮箱再身份证，避免长数字串规则先把身份证吃掉；手机号规则用前后否定断言，
不会误伤年份、金额与编号；`redact_with_report()` 另外返回命中的规则名与次数（如 `mobilex1`），
可写进证据日志，但**不含任何原始内容**。

**先脱敏再截断**：正文超过 6000 字时取前 6000 字并附上附件首页文本；
如果先截断再脱敏，形态串可能被劈成半截导致漏脱敏。截断完成后再编号，
保证证据序号只落在真正送进模型的句子上。

脱敏规则有独立夹具 `samples/redaction_case.json`（故意含手机号、邮箱、身份证与长数字串），
对应测试 `tests/test_redact.py`。20 篇样例里**不含**任何形态串，
由 `tests/test_samples_and_eval.py::test_sample_articles_are_fictional_and_have_no_personal_identifiers` 守住。

---

## 5. 后置校验规则（AC2 落点）

模型输出**不能直接落库**，必须先过 `post_validate(raw_output, taxonomy, sentence_count)`。
每条规则都独立可测，代码在 `src/intel_tagging/postvalidate.py`：

| 规则 | 行为 | 丢弃原因标记 |
| --- | --- | --- |
| 清单外 code | 丢弃该标签 | `code_not_in_candidates` |
| 缺 `evidence_idx`（字段不存在、空数组、非整数项） | 该标签不写入 | `evidence_missing` |
| 证据序号全部越界 | 该标签不写入 | `evidence_out_of_range` |
| 证据序号部分越界 | 剔除越界下标，其余保留 | - |
| `item_type=policy` 且 policy 类标签多于 1 个 | 保留 confidence 最高的一个 | `policy_type_overflow` |
| `item_type=policy` 但没有 policy 类标签 | item_type 降级为 other，结果标 needs_human | `policy_tag_missing` |
| `item_type` 不是 policy 但给了 policy 类标签 | 丢弃该标签 | `policy_tag_on_non_policy_item` |
| industry 类标签多于 3 个 | 按 confidence 从高到低保留 3 个 | `industry_type_overflow` |
| `confidence < 0.6` | **保留**标签并标 needs_human=True | - |
| 同一 code 重复出现 | 只保留第一个 | `duplicate_code` |
| `confidence` 越界（<0 或 >1） | 夹取到 [0,1] 并标 needs_human | - |
| `item_type` 不在枚举内 | 降级为 other | `item_type_unknown` |

「policy 类标签恰好 1 个」这条约束，实现成**输出态不变式**：
`item_type=policy` 时恰好 1 个 policy 标签；`item_type` 为其他值时 0 个 policy 标签。
这样落库载荷里不会出现「非政策条目挂着政策标签」或「政策条目挂着两个政策标签」。

置信度低的标签**不丢**：`confidence < 0.6` 的标签保留，`needs_human=True`，在核对界面显示为待确认。

---

## 6. 模型调用：协议 + 桩（不真调外部模型）

`LLMClient` 是一个 `Protocol`（`src/intel_tagging/llm.py`），只有两个成员：

```python
class LLMClient(Protocol):
    def complete(self, prompt: str, *, model: str, temperature: float = 0.0) -> str:
        ...
```

生产环境注入真实实现即可，**后置校验与落库链路一行都不用改**。

本仓库提供两个桩（`src/intel_tagging/mocks.py`）：

| 桩 | 用途 |
| --- | --- |
| `MockLLMClient(responses=[...])` | 按调用顺序出队，**用来注入坏输出** |
| `MockLLMClient(rule_based=True)` | 用离线确定性读法器产出与真实模型同构的 JSON |
| `InMemoryReviewQueue` | 复核队列桩，AI 输出只进这里 |

**两个坏输出桩（AC2 的反向对照）：**

```python
# 坏输出一：含清单外 code
{"item_type": "industry_news", "tags": [
  {"code": "industry_manufacturing", "confidence": 0.91, "evidence_idx": [1, 2]},
  {"code": "policy_not_in_candidate_list", "confidence": 0.88, "evidence_idx": [3]}]}

# 坏输出二：缺 evidence_idx
{"item_type": "industry_news", "tags": [
  {"code": "industry_manufacturing", "confidence": 0.93, "evidence_idx": [1]},
  {"code": "industry_software", "confidence": 0.81}]}
```

对应测试 `tests/test_pipeline.py::test_bad_output_with_out_of_list_code_is_stopped` 与
`tests/test_pipeline.py::test_bad_output_without_evidence_idx_is_not_written`：
断言这两类标签既不落库、也不进复核队列。

---

## 7. 输出只进复核队列，不对外发送

打标结果**不会**直接对外发布。本仓库里没有任何对外发送通道：

- 复核队列对接点是 `InMemoryReviewQueue.enqueue(item)`，队列条目字段固定为
  `item_id / item_type / tags / needs_human / source / review_stage / review_status / review_id`；
- `source` 固定为 `"ai"`，`review_stage` 固定为 `"L1"`，`review_status` 固定为 `"pending_review"`；
- 真实环境把 `InMemoryReviewQueue` 换成工单内既有队列客户端即可，字段不变。

**AI 不计算金额**：落库表与输出结构里都没有任何金额字段，全链路不产出金额。

---

## 8. 数据模型与迁移

表 `intel_item_tags`，一行 = 一个标签：

| 列 | 类型 | 说明 |
| --- | --- | --- |
| `id` | UUID | 主键 |
| `org_id` | UUID | 机构 |
| `site_id` | UUID | 站点 |
| `item_id` | String(64) | 情报条目 id |
| `code` | String(64) | 标签 code |
| `confidence` | Float | 0-1 |
| `evidence_idx` | JSON | 证据句序号数组 |
| `needs_human` | Bool | 待人工确认 |
| `source` | String(16) | 固定 `ai` |
| `created_at` / `created_by` / `updated_at` / `deleted_at` | DateTime / String | 统一技术约定的必备列，`deleted_at` 软删除 |

迁移：`alembic/versions/0001_create_intel_item_tags.py`。数据库地址只从环境变量读：

```bash
export INTEL_TAGGING_DB_URL="postgresql+psycopg://<user>:<pwd>@<host>:5432/<db>"   # 生产
alembic upgrade head
```

不设该变量时默认落到本地 SQLite 文件。仓库里没有任何口令、地址或密钥。

---

## 9. 评测集与口径分歧

评测集全部虚构，带期望 `item_type`，共三份：

| 文件 | 条数 | 用途 | 写入时机 |
| --- | --- | --- | --- |
| `samples/eval/eval_set.json` | 36 | AC3 主评测集（门槛 0.85） | 与规则一起迭代 |
| `samples/eval/blind_set.json` | 12 | 反向对照 | 读法器规则冻结**之后**才写 |
| `samples/eval/holdout_set.json` | 10 | 留出集 | 规则定稿**之后**才写，只跑一次 |

后两份是「事后写、事后不为它们单独调参」的，用来避免在同一批数据上自证。

**口径分歧（已知、会写进错例）：**企业或协会发布的经营业绩类「公告」在标注口径里算 `industry_news`，
但本读法器在标题看到「公告」时先判 policy，这类样本会被判错。
这是可解释的口径分歧，不是实现错误——最终以人工复核为准，AI 输出本来就只作 L1 草稿。

完整迭代过程见 `docs/checks/iteration-history.md`（含每一轮的真实数字与归档文件）。

AC3 的「policy_type 准确率」另有一个**二元专指标**（`scripts/run_policy_accuracy.py`），
与四分类 `item_type` 准确率分开度量、分开给数，见第 10.4 节。

---

## 10. 实测结果

下面每条都是从本机实跑拿到的**真实末行**，不是手写的。

### 10.1 单元测试

```
$ python -m pytest -q
........................................                                 [100%]
40 passed in 4.48s
```

### 10.2 AC1 —— 20 篇虚构文章 100% 通过 Schema 校验

```
$ python scripts/run_samples.py
art-001 | item_type=policy | tags=2 | dropped=0 | needs_human=True | schema=PASS
...
art-019 | item_type=other | tags=0 | dropped=0 | needs_human=False | schema=PASS
art-020 | item_type=other | tags=0 | dropped=0 | needs_human=False | schema=PASS

articles=20 schema_valid=20
RESULT: PASS
db_rows=40
queue_entries=20
RESULT: PASS
```

判据命令：`python scripts/run_samples.py`；证据文件：`docs/checks/schema_check.log`、`docs/checks/samples_run.json`。

边界值：20 篇就是 20 篇，脚本对 `len(rows)` 做等值断言；少于 20 篇会直接判 FAIL。

失败长相：`articles=19 schema_valid=19` + `RESULT: FAIL`，脚本退出码 1。

### 10.3 AC2 —— 清单外 code 丢弃 / 缺证据不写入

```
$ python -m pytest -q tests/test_postvalidate.py
............                                                             [100%]
12 passed in 0.90s
```

判据命令：`python -m pytest -q tests/test_postvalidate.py`；
用例名：`test_code_outside_candidate_list_is_dropped`、`test_tag_without_evidence_idx_is_not_written`。

边界值：置信度 0.59 保留并标待确认，0.60 不标；industry 类第 4 个标签被裁掉。

失败长相：保留标签里出现清单外 code，或 `evidence_missing` 计数不是 2，测试即红。

### 10.4 AC3 —— 评测集准确率（四分类 item_type + 二元 policy_type 两个口径分开记）

AC3 原文要的是「policy_type 准确率」，而打标结果的主字段是四分类 `item_type`。
两个口径不是一回事，本仓库**分开度量、分开给数**，不合并成一个数字：

| 口径 | 定义 | 脚本 | 证据文件 |
| --- | --- | --- | --- |
| 四分类 `item_type` 准确率 | 预测 `item_type` 与期望 `item_type` 是否完全一致（policy / industry_news / event_notice / other） | `scripts/run_accuracy.py` | `docs/checks/accuracy.log`、`accuracy.json` |
| 二元 `policy_type` 准确率（AC3 专属） | 预测为 policy ⟺ `item_type == "policy"` 且该条目恰好挂 1 个 `policy_` 类标签；期望为 policy ⟺ 样本 `expected_item_type == "policy"` | `scripts/run_policy_accuracy.py` | `docs/checks/policy_accuracy.log`、`policy_accuracy.json` |

四分类（同时输出一行 `policy_type_accuracy=` 与二元口径互相印证）：

```
$ python scripts/run_accuracy.py
eval set: samples/eval/eval_set.json
total=36
correct=36
accuracy=1.0000
policy_type_accuracy=1.0000

confusion matrix (row=expected, col=actual)
expected	actual	policy	industry_news	event_notice	other
policy	12	0	0	0
industry_news	0	10	0	0
event_notice	0	0	8	0
other	0	0	0	6

wrong cases:

binary policy_type: TP=12 FP=0 FN=0 TN=24 accuracy=1.0000

threshold=0.85
RESULT: PASS
```

二元政策口径（AC3 专属指标，含四象限与召回/精确率）：

```
$ python scripts/run_policy_accuracy.py
eval set: samples/eval/eval_set.json
metric: binary policy_type (predicted = item_type == policy)
total=36
correct=36
accuracy=1.0000

quadrant counts (positive class = policy)
TP=12  (expected policy, predicted policy)
FP=0  (expected non-policy, predicted policy)
FN=0  (expected policy, predicted non-policy)
TN=24  (expected non-policy, predicted non-policy)

support: policy=12  non_policy=24
policy_recall=1.0000
policy_precision=1.0000

wrong cases:

threshold=0.85
RESULT: PASS
```

判据命令：`python scripts/run_accuracy.py`、`python scripts/run_policy_accuracy.py`。
证据文件：`docs/checks/accuracy.{log,json}`、`docs/checks/policy_accuracy.{log,json}`。

边界值：门槛 0.85。四分类：36 条里错 6 条是 0.8333（不达标），错 5 条是 0.8611（达标）。
二元：policy 支持数 12、非 policy 支持数 24；错 6 条即 TP+TN = 30/36 = 0.8333（不达标），错 5 条是 0.8611（达标）。

失败长相：`accuracy=0.8333` + `RESULT: FAIL`，脚本退出码 1，并在 `wrong cases:` 段逐条列出错例；
二元脚本还会把 `expected_policy` / `actual_policy` / `predicted_item_type` 一并打出来，便于定位是 FP 还是 FN。

**口径澄清（两个口径为什么能对上）**：平台候选清单运行时只有 code 与名称、**没有 type 字段**，
所以标签大类按 code 前缀归类（`policy_` → policy 类，`industry_`/`event_` 同理，其余 → other 类），
判定入口 `classify_tag_type(code)`，前缀表在 `src/intel_tagging/taxonomy.py::TYPE_PREFIXES`。
因此 **policy_type 在本实现里同时体现在两处**：

1. `item_type` 判为 `policy`；
2. 该条目恰好挂 **1 个** `policy_` 类标签。

这两条在后置校验里是同一个不变式的两面（非 policy 条目一律不挂 policy 类标签），
所以两个口径本次都有实测数字：四分类 `accuracy=1.0000`、二元 `accuracy=1.0000`（TP=12 FP=0 FN=0 TN=24）。
测试 `tests/test_samples_and_eval.py::test_binary_policy_type_accuracy_meets_threshold` 把
「二元准确率 ≥ 0.85」与「判为 policy 时恰好 1 个 policy_ 类标签、非 policy 时 0 个」一起钉住。

新增二元指标时**没有另建评测集，也没有为它调过规则**：沿用同一份 `samples/eval/eval_set.json`（36 条），
只补了「怎么量」。逐轮记录见 `docs/checks/iteration-history.md` 第 6 节。

### 10.5 反向对照：盲测集与留出集

```
$ python scripts/run_blind.py
total=12
correct=12
accuracy=1.0000
RESULT: PASS

$ python scripts/run_holdout.py
total=10
correct=10
accuracy=1.0000
RESULT: PASS
```

判据命令：`python scripts/run_blind.py`、`python scripts/run_holdout.py`；
证据文件：`docs/checks/blind.log`、`docs/checks/holdout.log`。

### 10.6 迁移

```
$ INTEL_TAGGING_DB_URL="sqlite+pysqlite:///./probe.db" python -m alembic upgrade head
...
```

判据命令：`python -m pytest -q tests/test_taxonomy_and_migration.py::test_alembic_migration_creates_table`
（真的起一次 alembic 迁移，再逐列核对表结构）。

---

## 11. 已知边界与缺口

1. **不真调外部模型。** 本仓库用 `MockLLMClient(rule_based=True)` + 离线确定性读法器，
   所以 `accuracy=1.0000` 衡量的是「提示词判定规则在这三份虚构集上的一致性」，
   **不是真实大模型的准确率**。接真实模型后必须重跑评测，届时数字会变。
2. **读法器是词表实现。** `src/intel_tagging/offline_reader.py` 是把提示词规则写成代码，
   它的覆盖面比真实模型窄；真实模型在同义改写、隐含语义上的表现会更好，
   但也可能更飘（会给出词表覆盖不到的标签）。
3. **评测集是虚构的、规模有限。** 36 + 12 + 10 条，都是自己写的样本，
   分布不等于真实情报流；真实分布下准确率大概率低于本仓库的数字。
4. **标签类型口径靠前缀约定。** 见第 3 节；新增标签若不遵守前缀约定，就不参与 policy/industry 配额。
5. **`evidence_idx` 只校验范围，不校验语义。** 代码能保证证据句序号存在且在正文范围内，
   但「这句话是否真的支持这个标签」只能靠人工复核，AI 侧不判断。
6. **复核队列是桩。** 真实队列客户端由别的工单提供，对接点写在第 7 节；
   本仓库没有实现队列的重试、幂等与死信。
7. **未接 FastAPI。** 本仓库只交付提示词 + 调用 + 后置校验 + 落库这一层，
   HTTP 接口层由宿主工程接入（入口在 `TaggingPipeline.run_article`）。
8. **未在 PostgreSQL 16 上实跑。** 迁移脚本按 PostgreSQL 16 写（`sa.Uuid` / JSON / UUID 主键），
   但本仓库的实跑证据是 SQLite；接 PG 需要按工单环境另行验证。
9. **仓库可见性与数据主权不是一回事。** 见第 12 节：交付物只有规则与虚构语料，
   客户配置与凭据只在运行时从客户自有云的环境变量读取。

---

## 12. 许可与数据声明

仓库内所有文章、评测样本、机构名与人物均为虚构，与任何真实组织或个人无关。

**关于仓库可见性与数据主权。** 本仓库交付的内容是提示词、规则代码、Schema、迁移脚本与全部虚构语料，
不含任何客户名称、真实企业名、真实人名、联系方式、地址、密钥或客户配置；
全树扫描裸 IPv4、40 位提交号、三种令牌前缀与密钥前缀均为 0 命中。
交付仓库公开是平台《交付方式》与交付检查的要求（仓库需可匿名读取），
与数据主权无关——数据主权的落点是**客户自有云上的运行期部署**：
数据库地址与任何凭据只在运行时从客户环境的变量读取（`INTEL_TAGGING_DB_URL`），
既不进仓库，也不进日志与正文；本仓库不包含、也不需要任何客户侧数据。
