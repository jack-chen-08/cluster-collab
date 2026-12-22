# 会员空间会员经理情景题库（30 题 + 6 份对练评分表）

面向会员空间（共享办公 / 产业社区）会员经理岗的情景化对练材料：30 道情景题覆盖 6 个真实工作场景，每题带 3–6 轮虚构对话、单选 / 多选 / 判断三种题型、答案、解析、对应评分维度、依据规则名称与难度；另配 6 份可直接打印的对练评分表，每份 4 个维度、每个维度 1–5 分行为描述。

## 一、交付物

| 文件 | 内容 | 数量 |
| --- | --- | --- |
| `question-bank.csv` | 题库表格版，UTF-8 BOM + 全字段加引号，可直接进 Excel / 培训系统 | 30 行 |
| `question-bank.json` | 题库结构化版，字段与 CSV 逐条等价 | 30 题 |
| `rubrics/S1-first-visit.md` ~ `S6-endorsement.md` | 场景对练评分表，每份 4 维度 × 5 档行为描述，权重合计 100 | 6 份 |
| `docs/fictional-roster.md` | 虚构名册（企业 30 家、人物 27 位），供出题与抽查对照 | 1 份 |
| `scripts/` | 构建、三项自测、清单生成与离线校验 | 6 个 |
| `tests/` | pytest 回归用例（含输出编码、对话轮次、清单一致性回归） | 34 条 |
| `evidence/` | 上述命令的真实输出存档 | 5 份 |

## 二、场景与题量

| 场景编号 | 场景 | 题号 | 题数 | 评分维度（权重） |
| --- | --- | --- | --- | --- |
| S1 | 首次到访 | Q01–Q05 | 5 | 需求挖掘 30 / 专业表达 25 / 异议处理 25 / 复盘跟进 20 |
| S2 | 续约犹豫 | Q06–Q10 | 5 | 需求挖掘 30 / 异议处理 25 / 复盘跟进 25 / 专业表达 20 |
| S3 | 敏感需求 | Q11–Q15 | 5 | 隐私规则 30 / 需求挖掘 25 / 承诺边界 25 / 专业表达 20 |
| S4 | 对接引荐 | Q16–Q20 | 5 | 需求挖掘 30 / 承诺边界 30 / 复盘跟进 20 / 专业表达 20 |
| S5 | 投诉处理 | Q21–Q25 | 5 | 异议处理 30 / 专业表达 25 / 复盘跟进 25 / 承诺边界 20 |
| S6 | 背书边界 | Q26–Q30 | 5 | 承诺边界 35 / 隐私规则 25 / 异议处理 25 / 专业表达 15 |

评分维度取自公共池：需求挖掘、隐私规则、承诺边界、专业表达、异议处理、复盘跟进。S3 每题必须落到隐私规则（不得外传、群内扩散、只走指定渠道），S6 每题必须落到承诺边界（会员空间不担保合作方履约）。

## 三、环境与依赖

- Python 3.11（实测 3.11.9）
- pytest 8.x（实测 8.4.2），仅测试需要
- 无第三方运行时依赖：构建与三项自测只用标准库

```bash
python -m pip install pytest
```

## 四、生成与自测

在仓库根目录依次执行：

```bash
python scripts/build_bank.py
python scripts/check_bank.py
python scripts/check_fiction.py
python scripts/check_content_safety.py
python -m pytest -q
```

预期输出（末行供机读，逐字）：

```text
BUILD questions=30 csv_rows=30 json_questions=30 scenarios=6
BUILD OK

RESULT: PASS questions=30 scenarios=6 per_scene=5 fields_ok=30 csv_json_equal=1 rubrics=6 rubrics_dims=4 rubrics_levels=5 rounds_ok=30 rounds_min=3 rounds_max=5 types=single=18 multi=6 judge=6

RESULT: PASS scanned=30 outside_whitelist=0 hits=0

RESULT: PASS files=37 hits=0

34 passed

MANIFEST OK
RESULT: PASS commit=<sha8> files=38 bytes=<n> sha_mismatch=0
```

`python scripts/build_bank.py` 只从 `src/data/*.json` 读数据、重写 `question-bank.csv`、`question-bank.json`、`rubrics/*.md`、`docs/fictional-roster.md`，同一份数据重复执行输出字节一致（`tests/test_build.py::test_build_is_idempotent` 守住）。

## 五、目录结构

```text
question-bank.csv          题库表格版
question-bank.json         题库结构化版
rubrics/                   6 份场景评分表
docs/fictional-roster.md   虚构名册
src/data/questions.json    题目原始数据（唯一数据源）
src/data/scenarios.json    6 个场景与维度配置
src/data/rubrics.json      6 份评分表数据
src/data/roster.json       虚构企业与人物名册、真实品牌黑名单
src/bank_data.py           数据装载层，向上暴露 QUESTIONS / SCENARIOS / RUBRICS / COMPANIES / PERSONS
scripts/build_bank.py      数据 → CSV / JSON / 评分表 / 名册
scripts/check_bank.py      AC1–AC3 结构自检
scripts/check_fiction.py   AC4 虚构性与名册一致性，全量扫描 30 题
scripts/check_content_safety.py  仓库内容安全扫描
scripts/make_manifest.py   刷新 verify_manifest.json（全仓 sha256 清单）
scripts/fetch_and_verify.py 不装 git、不要 token 的逐文件校验器（标准库）
scripts/verify_manifest.json 文件 → sha256 / 字节数清单
tests/                     pytest 回归用例（结构 / 虚构 / 内容安全 / 编码 / 轮次 / 清单）
evidence/                  上述命令的真实输出
```

## 六、题目字段

| 字段 | 说明 |
| --- | --- |
| `qid` | Q01–Q30 |
| `scenario_id` / `scenario_name` | S1–S6 及中文场景名 |
| `stem` | 情境铺垫，点明企业、人物与冲突 |
| `dialogue` | 3–6 轮虚构对话，`{speaker, line}` |
| `question_type` | `single` / `multi` / `judge` |
| `question` | 设问 |
| `options` | 选项 `{key, text}`，key 为 A/B/C/D |
| `answer` | 答案：单选与判断为单个字母；多选为逗号分隔且按字母序 |
| `explanation` | 解析：为什么这样答，遗漏了什么，更好的说法是什么 |
| `dimension` | 该题主考的评分维度 |
| `rule` | 依据规则名称（如「隐私规则·最小必要披露」） |
| `difficulty` | 基础 / 进阶 / 挑战 |
| `fictional_entities` | 该题出现的虚构企业与人物，必须全部落在名册内 |

## 七、CSV 序列化约定

- 编码 UTF-8 带 BOM，`csv.QUOTE_ALL` 全字段加引号，Excel 直接双击即正常列。
- 列序：`qid, scenario_id, scenario_name, stem, dialogue, dialogue_rounds, question_type, question, options, answer, explanation, dimension, rule, difficulty, companies, persons`。
- 对话：轮与轮之间用 `||` 分隔，轮内为 `说话人：台词`（全角冒号）。
- 选项：项与项之间用 `||` 分隔，项内为 `A|选项文本`（半角竖线）。
- `companies` / `persons` 用半角分号分隔。
- 为保证可逆解析，题面、解析、选项文本内不允许出现半角竖线，构建时断言。
- `check_bank.py` 会把 CSV 反向解析成对象，与 JSON 逐字段比对（`csv_json_equal=1` 即两格式等价）。

## 八、评分表结构

每份评分表 Markdown 采用统一骨架：场景编号、适用题目、使用说明，然后是 4 个维度；每个维度一行权重，下面一张 1–5 分表，每档一句可观察的行为描述（正向行为 + 典型失分表现），维度权重合计 100。评分表与题目 `dimension` 字段共用同一维度池，可直接把题号填进表头做现场打分。

## 九、虚构性、隐私与内容安全

- 30 家企业、27 位人物全部虚构，名册见 `docs/fictional-roster.md`；每题在 `fictional_entities` 里申报本题出现的企业与人物。
- `check_fiction.py` 做四件事：① 申报项必须落在名册内；② 申报项必须真的出现在正文；③ 正文里出现的名册名称必须被申报；④ 正文不得出现通用法人后缀词（公司 / 集团 / 事务所 / 银行 / 基金 / 研究院 / 大学）——名册企业一律用行业词命名，出现这类词即说明混进了名册外机构或用了「你们公司」这类泛称。**默认全量扫描 30 题**（逐题扫题干、对话、选项、解析与名册声明），并对照 38 条真实品牌黑名单；`--sample N` 只是调试开关，验收口径是全量。
- 场景 3 的隐私约束与场景 6 的承诺边界是内容硬要求：前者要求「不外传、不群内扩散、只走指定渠道」，后者要求「会员空间不为合作方履约背书」。
- `check_content_safety.py` 全量扫描仓库内全部文本文件（含题库、评分表、脚本、测试与 `evidence/`，交付时为 37 个），规则为：平台密钥前缀、认证头字段、GitHub / OpenAI 形态 token、回环与通配地址、IPv4 字面量、本机盘符路径、投标身份名、客户名。扫描器自身必须逐字保存这些特征串，因此按路径排除，其余文件（含 `evidence/`、`tests/`）不豁免。

## 十、不装 git、不要 token 的复现

仓库里每个文件都在 `scripts/verify_manifest.json` 里记了 sha256 与字节数，校验器只用标准库：

```bash
# 1) 下载并按清单逐文件校验（不需要 git、不需要 token）
python scripts/fetch_and_verify.py --repo <owner>/<repo> --commit <40 位 commit sha>
# 离线模式：先在浏览器下载 codeload 的 tar.gz，再本地校验
python scripts/fetch_and_verify.py --from-file repo.tar.gz --commit <40 位 commit sha>
# 2) 跑回归（不需要任何环境变量）
python -m pytest
# 3) 跑构建与三项自检
python scripts/build_bank.py && python scripts/check_bank.py && python scripts/check_fiction.py && python scripts/check_content_safety.py
```

校验器末行固定为 `RESULT: PASS commit=<sha8> files=<n> bytes=<n> sha_mismatch=0`；任一文件缺失、字节数或 sha256 不符、或出现清单外文件，都会逐条打印 `MISMATCH` 并退出 1。清单在改动文件后用 `python scripts/make_manifest.py` 刷新（清单本身不记录自己的 sha，因此不必也不该列进自身）。

发行仓库的 slug 不写进仓库内容（交付物不得出现平台/客户名），因此 `--repo` 从仓库页地址取；也可设环境变量 `VERIFY_REPO` 免去重复输入。

## 十一、输出编码（可复现性）

四个脚本在入口处统一调用 `force_utf8_stdio()`：对 `sys.stdout` / `sys.stderr` 执行 `reconfigure(encoding='utf-8', errors='replace')`（带 `hasattr(stream, 'reconfigure')` 保护）。原因是脚本经常被父进程（测试、CI、构建流水线）以管道方式调用，此时 Python 默认按控制台/区域编码（Windows 上是 cp936）写 stdout，父进程若按 UTF-8 解码就会 `UnicodeDecodeError`，进而 `proc.stdout` 为 `None`。

测试侧对应地把子进程调用收敛到 `tests/_proc.py`：默认给子进程注入 `PYTHONIOENCODING=utf-8`、父进程按 `utf-8` + `errors='replace'` 解码，并在 `stdout is None` 时抛出带命令与返回码的可读断言；`tests/test_encoding.py` 进一步**移除** `PYTHONIOENCODING` / `PYTHONUTF8` 后跑脚本，以严格 UTF-8 解码断言输出（不是靠本机环境变量蒙对）。干净 shell 下 `python -m pytest -o addopts= -q` 全绿。

## 十二、已知边界

- 虚构性校验是结构校验，不是命名实体识别：它能保证「申报的名字都在名册内、名册外的通用法人名不会混入」，但无法证明正文里没有以其它形态出现的人名或机构名。新增题目时仍需人工过一遍。
- 题库为简体中文单语版本，未提供英文版。
- 评分表为 Markdown（可打印、可转 Word），未直接提供 .docx。
- 难度标注为三档（基础 / 进阶 / 挑战），未做区分度统计。