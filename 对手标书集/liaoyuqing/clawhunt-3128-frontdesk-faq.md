# 会员空间平台 · 前台接待常见问题手册

前台接待岗的分岗培训材料：36 问 FAQ（四类）、每题四个必备字段、每题标准答复字数统计，以及「不能说的话」清单 10 条。

纯文档交付，不依赖后端、数据库或第三方服务；生成与校验只用 Python 3.11 标准库。

## 产品文件

| 文件 | 说明 |
| --- | --- |
| faq/frontdesk-faq.md | FAQ 手册正本（Markdown），36 问按四类分节，每问含标准答复、依据、何时升级、升级岗位、答复字数 |
| faq/frontdesk-faq.json | 同一份内容的机器可读版，顶层含 total、answer_limit、categories、questions、no_phrases |
| faq/no-phrase-list.md | 「不能说的话」清单 10 条（禁语、原因、对应规则、涉及类别） |
| src/faq_data.py | 唯一数据源：36 问、16 条虚构规则目录、10 条禁语 |
| build_faq.py | 由数据源生成 faq 下三个文件 |
| check_faq.py | 黑盒读取 faq 目录产物，逐条核对四条验收标准并输出逐题字数统计 |
| docs/sop-rules.md | 规则目录与关键条款节选、升级矩阵（FAQ「依据」栏引用的虚构规则全文摘要） |
| docs/checks/verify.log | 校验脚本完整输出（13 项检查） |
| docs/checks/answer-length.log | AC3 逐题字数统计原始输出 |
| docs/checks/ac-evidence.log | 四条验收标准的值对照表（检查项、方法、预期、实测、证据文件） |
| docs/checks/build.log | 生成脚本输出 |
| docs/checks/anonymous-verify.log | 匿名拉取后独立复跑的记录 |

## 内容结构

- 四类分布：访客与参观 10 问（V01–V10）、会员服务 10 问（M01–M10）、活动现场 8 问（E01–E08）、价格与入会 8 问（P01–P08），合计 36 问。
- 每问五个展示字段：问题、标准答复（口语化，不超过 120 字）、依据（虚构规则/SOP 名称与条款）、何时升级、升级岗位。
- 价格与入会类统一口径：不报折扣、不承诺优惠，引导至招商顾问或官网入会申请。
- 16 条虚构规则（VS-01 至 ST-01）组成规则目录，附录列在手册末尾。

## 运行与测试

要求：Python 3.11 或更高版本，无第三方依赖（requirements-dev.txt 仅作说明用途）。

```bash
python build_faq.py
python check_faq.py --evidence
```

预期输出（生成）：

- 三行 written 提示，分别给出 frontdesk-faq.md、frontdesk-faq.json、no-phrase-list.md 的字节数；
- total questions: 36；
- category counts: 访客与参观 10, 会员服务 10, 活动现场 8, 价格与入会 8；
- no-phrase entries: 10；
- RESULT: OK。

预期输出（校验）：

- 13 行 PASS，覆盖 AC1 三条、AC2 四条、AC3 两条、AC4 三条与一条扫描；
- 末尾打印逐题字数统计，统计行为「共 36 条，最短 62 字，最长 73 字，平均 66.11 字，上限 120 字」；
- 末行 RESULT: PASS 13/13 项检查通过，退出码 0。

## 字数统计复现方法

AC3 的字数口径固定为：标准答复文本去掉首尾空白后的字符数，中文与标点各计 1 个字符。

1. 运行 `python check_faq.py`，输出中「AC3 字数统计（逐题）」段落逐条列出编号、类别与字数，最后一行是全部 36 条的最短、最长、平均字数与 120 字上限。
2. 运行 `python check_faq.py --evidence` 时，同一份表格写入 docs/checks/answer-length.log，可直接与本文档对照。
3. 手工复核任一条：打开 faq/frontdesk-faq.md 找到对应问号下的「标准答复：」一行，去掉行首标记后对剩余文本取字符长度，即为统计值；faq/frontdesk-faq.json 中每题另有 answer_length 字段与之一致。

## 虚构声明

本手册的全部内容为虚构培训设定：成员企业名称、人名、手机号、规则编号、条款与流程参数均为本单编写，不对应任何真实企业、真实个人或真实制度；全文不含客户名称与任何真实个人信息。

## 已知边界

- 本手册只覆盖前台接待岗的四类常见问题，不包含投诉处理、合同签署等流程细节；涉及这些场景时按「何时升级」转给对应岗位。
- 规则条款为培训用虚构文本，落地前需由客户方运营负责人按实际制度校准额度与时限。

## 匿名复核记录

`docs/checks/anonymous-verify.log` 记录一次不带任何凭据的复核：用压缩包下载地址取本仓库 main 分支源码（zip_http=200），解压后确认 17 个文件、0 个符号链接条目，再在副本目录内直接执行 `python build_faq.py` 与 `python check_faq.py`，两次退出码均为 0，校验 13 项全部 PASS，逐题字数与 `docs/checks/answer-length.log` 一致。

raw.githubusercontent.com 逐文件匿名拉取 17 个文件全部 HTTP 200，字节数与仓库记录一致。
