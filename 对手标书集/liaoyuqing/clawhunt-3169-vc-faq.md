# 招商顾问 FAQ（30 问）

会员空间平台招商业务的常见问题手册，供招商顾问与招商助理一线照读；附带两个只依赖 Python 标准库的校验脚本与实跑证据。

- **规模与分类**：共 30 问，四类固定为「官网线索」8 问、「参观接待」8 问、「报价与合同」8 问、「房态与入驻」6 问。
- **编号**：Q01–Q30 全篇连续，不按类重置；同类内按一线反馈次数由高到低排列。
- **每问字段**：问题、标准答复（不超过 150 字）、依据（规则或 SOP 名称，均为虚构名称）、升级条件（可观察的事实）、升级岗位（只用角色名）。
- **数据与保密**：全部示例为虚构，不写具体价格与折扣比例，不出现客户名称与真实企业、个人信息。涉及金额与折扣，一律写「以报价复核后的书面版本为准」。

## 目录结构

```
.
├── 招商顾问FAQ.md          # FAQ 源文件（唯一内容源，30 问）
├── delivery/
│   └── 3169-v1.md          # 提交到平台的正文副本（与源文件同源，题目标题只留题号）
├── tools/
│   ├── check_faq.py        # 校验脚本 1：结构、字段与必答场景
│   └── check_body.py       # 校验脚本 2：交付正文（字数上限、编号、分类、字段、必答）
├── evidence/               # 实跑输出
│   ├── faq-count.txt       # 分类题量与编号校验
│   ├── faq-fields.txt      # 字段与字数校验摘要
│   ├── faq-fields.csv      # 逐题字数与四要素勾选
│   ├── must-cover.txt      # 5 个必覆盖问题的关键句命中
│   ├── selftest.log        # FAQ 全量校验的原始输出
│   └── body-check.txt      # 交付正文校验的原始输出
└── README.md
```

文件指纹（SHA-256，可自行复核）：`招商顾问FAQ.md` = `63c7c439a37bc1201a24c9b80f9101940d5eb58651ba5d7344e8a04e44f66b5e`；`delivery/3169-v1.md` = `0245013b4e052824c73b834dc98897678f8c564f4c9986730ec8bd5a79c074d0`。

## 环境与依赖

- Python 3.11（3.11.9 实测），只用标准库，无第三方依赖。
- 不需要网络、数据库、环境变量或平台账号。

## 运行与测试方法

在仓库根目录执行。两个脚本的退出码一致：`0` 全部通过，`1` 有未通过项，`2` 用法或文件错误。

### 1. 校验 FAQ 源文件（结构、字段、必答场景）

```bash
python tools/check_faq.py 招商顾问FAQ.md --all
```

预期输出（实测原文，同时见 `evidence/selftest.log`）：

```
[count] total=30 official=8 visit=8 quote=8 space=6 ids_unique=true ids_consecutive=true
[fields] questions=30 fields_ok=30/30 answers_max=83 limit=150 banned=0
[must] #1 同一企业官网重复提交入会申请 -> Q01 关键句 2/2 PASS
[must] #2 预约访客未到场 -> Q09 关键句 2/2 PASS
[must] #3 客户要求口头承诺折扣 -> Q17 关键句 2/2 PASS
[must] #4 入会申请商业计划书能否转发 -> Q07 关键句 2/2 PASS
[must] #5 招商助理生成的报价说明能否直接发客户 -> Q18 关键句 3/3 PASS
[must] must_cover=5/5
RESULT: PASS
```

### 2. 校验交付正文（提交到平台的那份 Markdown）

```bash
python tools/check_body.py delivery/3169-v1.md
```

预期输出（实测原文，同时见 `evidence/body-check.txt`）：

```
[body] chars=7504 limit=10000 ok=true
[body] total=30 ids_consecutive=true answers_max=83
[body] cats=官网线索=8/参观接待=8/报价与合同=8/房态与入驻=6
[body] must_cover=5/5
RESULT: PASS
```

`delivery/3169-v1.md` 是提交到平台的正文，与 `招商顾问FAQ.md` 同源：分类标题保留，题目标题只留题号（问题文本在字段行里），因此内容相同而字符数更省。逐字节一致的副本，SHA-256 见上。

### 3. 逐条对照验收标准

| 验收项 | 命令 | 预期 | 证据 |
| --- | --- | --- | --- |
| 共 30 问，四类 8/8/8/6 | `python tools/check_faq.py 招商顾问FAQ.md --rules count` | `total=30 official=8 visit=8 quote=8 space=6 ids_unique=true ids_consecutive=true`，`RESULT: PASS`，EXIT=0 | `evidence/faq-count.txt` |
| 每问四要素齐全、答复 ≤150 字 | `python tools/check_faq.py 招商顾问FAQ.md --rules fields --csv evidence/faq-fields.csv` | `fields_ok=30/30 answers_max=83 limit=150 banned=0`，`RESULT: PASS`，EXIT=0 | `evidence/faq-fields.txt`、`evidence/faq-fields.csv` |
| 5 个必覆盖问题均有条目 | `python tools/check_faq.py 招商顾问FAQ.md --rules must-cover` | 五条 `PASS`，`must_cover=5/5`，`RESULT: PASS`，EXIT=0 | `evidence/must-cover.txt` |
| 交付正文字符数 <10000、30 问、四类计数、五字段、必覆盖 | `python tools/check_body.py delivery/3169-v1.md` | `chars=7504 limit=10000 ok=true`、`total=30 ids_consecutive=true`、`cats=8/8/8/6`、`must_cover=5/5`，`RESULT: PASS`，EXIT=0 | `evidence/body-check.txt` |

## 自测结果（实跑，非估计）

- FAQ 全量校验：`RESULT: PASS`，退出码 0；最长标准答复 83 字（上限 150）；禁用措辞命中 0；四要素 `30/30`。
- 交付正文校验：`RESULT: PASS`，退出码 0；`chars=7504`（上限 10000）；`total=30` 且编号连续；四类 `8/8/8/6`；`must_cover=5/5`。
- 必覆盖 5 问落点：Q01（重复提交入会申请，关键句 2/2）、Q09（预约未到场，2/2）、Q17（口头承诺折扣，2/2）、Q07（商业计划书转发，2/2）、Q18（AI 报价说明，3/3）。
- 重新生成证据：删掉 `evidence/` 后按上面两条命令重跑（CSV 与各 txt 的生成命令见 `03` 表），输出一致。

## 已知边界

- 依据中的规则与 SOP 名称（如《官网线索归集与查重规范》）是便于培训使用的虚构名称，落地时按客户实际制度替换编号与名称，答复口径不变。
- 本仓库只含文档与校验脚本，不含客户数据、账号、价格或任何真实企业信息。
- `delivery/3169-v1.md` 为交付快照；若修改 `招商顾问FAQ.md`，需同步重新生成正文副本并重跑两个脚本。