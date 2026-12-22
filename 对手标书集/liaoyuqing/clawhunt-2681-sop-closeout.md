# clawhunt-2681-sop-closeout

「商机撮合 SOP·结项段」文档交付：**结项检查清单、满意度回访问卷、案例授权确认书模板**，外加两份引用式原因字典与一套可复算的断言测试。

纯文档仓库：没有服务端代码、没有数据库、没有外部服务依赖；所有断言由本地脚本对 Markdown / YAML 做静态与结构检查，克隆即可复算。

## 1. 交付物清单

| 文件 | 内容 | 对应 AC |
| --- | --- | --- |
| [`sop_closeout.md`](sop_closeout.md) | 结项段主文档：结果分类（成交 / 未成交 / 搁置）三类判定与逐条处理步骤、未成交原因字典引用规则、成交金额由双方决定的三步流程、满意度回访组织规则、案例沉淀与授权流程、**20 条结项检查清单（四组 G1–G4）**、异常处理、字段契约、相邻 SOP 对接点 | AC1 |
| [`survey.md`](survey.md) | 满意度回访问卷：成交版 5 题、未成交版 2 题（**均不超过 5 题**），各有 1–5 分满意度题；含甲方卷 / 乙方卷区分、代填规则、未响应口径 | AC2 |
| [`authorization.md`](authorization.md) | 案例授权确认书模板：展示范围（6 个渠道逐项勾选）、展示期限、脱敏要求（4 条）、**撤回方式（入口 + 5 个工作日下线）**、同意 / 不同意双选项、双方各签一份 | AC3 |
| [`authorization.docx`](authorization.docx) | 同一份确认书的可打印签署版（由 `scripts/make_docx.py` 从固定结构生成） | AC3 |
| [`data/no_deal_reason.yaml`](data/no_deal_reason.yaml) | 未成交原因字典（8 个编码，含 `ND-OTHER`），带版本号与变更记录 | AC1 |
| [`data/on_hold_reason.yaml`](data/on_hold_reason.yaml) | 搁置原因字典（6 个编码），带续搁次数上限与默认跟进天数 | AC1 |
| [`docs/checks/ac-states.log`](docs/checks/ac-states.log) | **机器可读 AC 状态表**：AC / 状态项 / 期望值 / 实测值 / 证据文件，31 行断言逐行给出实测值 | AC1–AC3 |
| [`docs/checks/ac-states.json`](docs/checks/ac-states.json) | 同上，JSON 形态（含每条断言的 `ok` 布尔） | AC1–AC3 |
| [`docs/checks/survey-metrics.json`](docs/checks/survey-metrics.json) | 问卷题数、1–5 分题编号、量表档位、诱导性措辞扫描结果；授权模板渠道数、脱敏条数、撤回时限；SOP 步骤数、字典编码比对 | AC1–AC3 |
| [`docs/checks/pytest.log`](docs/checks/pytest.log) | 测试运行原始输出 | 全部 |
| [`docs/checks/checker.log`](docs/checks/checker.log) | 机检脚本原始输出（31/31 PASS） | 全部 |

## 2. 运行与测试

依赖：Python 3.11+；`pip install -r requirements.txt`（仅 PyYAML、pytest、python-docx 三项）。

**`authorization.docx` 已作为二进制文件提交在仓库里**，克隆后即存在，不需要任何生成步骤。下面三条命令彼此独立、无先后依赖，可以按任意顺序单独执行（`make_docx.py` 只是「万一想改条款后重新生成同一份 docx」的可选路径）：

```text
pip install -r requirements.txt
python scripts/check_deliverables.py      # 只读 Markdown/YAML + 重写 docs/checks/*，不碰 docx
python -m pytest -q                       # 直接读已提交的 authorization.docx 做结构比对
python scripts/make_docx.py               # 可选：重建 docx（输出与已提交文件同构）
```

即：`check_deliverables.py` 与 `pytest` 都不依赖 `make_docx.py` 先运行；只有在修改了确认书条款、需要重新出图时，才需要先改 `scripts/make_docx.py` 再跑它，然后重跑 `pytest` 让 `test_docx_mirrors_markdown_template` 重新校验一致性。

预期输出（实测见 `docs/checks/`）：

```text
$ python scripts/check_deliverables.py
PASS AC1 | 结果分类恰为 3 种（成交/未成交/搁置） | expected 3 | actual 3
...（共 31 行 PASS）
31/31 checks passed

$ python -m pytest -q
31 passed
```

都是相对路径与纯文本输出，不涉及任何网络地址或端口。

## 3. AC 与证据的对应

| AC | 要求 | 落在哪里 | 怎么验 |
| --- | --- | --- | --- |
| AC1 | 结果分类 3 种都有处理步骤 | `sop_closeout.md` 第 4.1 节三类判定表 + 4.3 成交 7 步 / 4.4 未成交 6 步 / 4.5 搁置 5 步；未成交原因引用 `data/no_deal_reason.yaml`；金额记录由双方决定见第 6 章 | `docs/checks/ac-states.log` 前 10 行给出三类步骤数与字典比对结果 |
| AC2 | 问卷不超过 5 题，包含 1–5 分满意度题 | `survey.md`：成交版 5 题（第 1/2/3 题为 1–5 分）、未成交版 2 题（第 1 题为 1–5 分） | `docs/checks/survey-metrics.json` 的 `versions.won.question_count=5`、`versions.lost.question_count=2`、`scale_1_5_count` 分别为 3 与 1 |
| AC3 | 案例授权模板写明展示范围与撤回方式 | `authorization.md` 第三条展示范围（CH-1…CH-6）、第四条期限、第五条脱敏、第六条撤回方式 | `docs/checks/ac-states.log` 的 AC3 段落：渠道 6 个、撤回时限 5 个工作日、撤回入口可自助、含「不同意授权」 |

## 4. 设计取向（为什么这样写）

1. **未成交原因必须选字典编码，不接受自由填写**。自由文本的原因无法统计、无法归因，也无法驱动供给侧改进；文本只能作为编码的补充说明。`ND-OTHER` 允许，但必须写不少于 20 字说明，且单独统计占比，超过 20% 触发字典评审。
2. **搁置必须有下次跟进日期**，为空即视为未成交；续搁最多 2 次。否则「搁置」会变成掩盖无人跟进的抽屉，在途商机池失真。
3. **成交与未成交都回访，双方分开记录、不取平均**。只在成交时回访会系统性高估撮合质量；把双方合成一个平均分会让分歧消失。
4. **金额不同意即不记录，用 `null` 而不是 0**。0 是合法成交金额，`null` 才是「双方不同意记录」；报表也不得以行业均值、区间或「约」字回填，空就是空。
5. **案例授权一家一份、含「不同意授权」选项、撤回 5 个工作日内下线**。一份两家合签在实务上无法证明各方自愿；只给「同意」一个选项的确认书不成立；没有撤回入口的授权是单向授权，合规上不完整。
6. **脱敏不止去企业名**。还要求金额、人物、可反向识别细节三条，并做反向识别检查（交由未参与该案例的同事盲读，能指认即不通过）。

## 5. 边界与如实说明

- 本仓库是**文档交付**，不含服务端实现。第 11 章字段契约即为与其他工单的对接点，其他工单按字段建表或建接口桩即可，无需等待本段代码。
- `authorization.docx` 由 `scripts/make_docx.py` 生成，条款与 `authorization.md` 一致；两者冲突时以 Markdown 为准。
- 文中所有企业规模、行业、人名、日期、编号均为**虚构示例**，不指向任何真实企业或个人信息；文档中不出现任何客户名称。
- 机检脚本检查的是「文档结构与关键规则是否存在」，不替代法务审阅，也不验证问卷在真实系统中的投放效果——问卷系统配置不在本单范围。
- 测试中的 3 个反向对照用例（追加第 6 题、引用字典外编码、删除「不同意授权」）证明机检在缺陷出现时会变红，不是恒绿的自我确认。

## 6. 目录

```text
.
├─ sop_closeout.md          # 结项段主文档（含 20 条检查清单）
├─ survey.md                # 满意度回访问卷（成交版 5 题 / 未成交版 2 题）
├─ authorization.md         # 案例授权确认书模板
├─ authorization.docx       # 可打印签署版
├─ data/
│  ├─ no_deal_reason.yaml   # 未成交原因字典
│  └─ on_hold_reason.yaml   # 搁置原因字典
├─ scripts/
│  ├─ check_deliverables.py # 机检：生成 docs/checks 证据
│  └─ make_docx.py          # 生成 authorization.docx
├─ tests/
│  └─ test_deliverables.py  # 28 个结构断言 + 3 个反向对照用例
└─ docs/checks/             # 机器可读证据
```