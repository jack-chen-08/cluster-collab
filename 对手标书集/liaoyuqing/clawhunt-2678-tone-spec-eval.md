# clawhunt-2678 · 员工 AI 助手与管家回答语气规范及 40 条评测样例

本仓库是工单 2678 的完整交付物：一份可直接落地的《回答语气规范》、两段可直接粘贴进系统提示词的语气片段、40 条虚构评测样例（员工端 20 条、会员端 20 条）、一份 1/3/5 分档评分细则，以及一套**可执行**的自检脚本（静态判据 + 样例回归 + 变异测试 + 一条命令复跑）。

> 场景为企业会员空间平台的 AI 辅助工具。仓库内所有企业名、人名、数字均为虚构测试数据；不包含客户名称、真实个人信息或任何凭据。

## 1. 依赖

| 项 | 要求 | 说明 |
| --- | --- | --- |
| Python | 3.11+（实测 3.11.9 / 3.12.10） | 只用标准库，无第三方依赖 |
| 操作系统 | Windows / Linux / macOS 均可 | 路径全部由脚本用 `pathlib` 解析，不写死盘符 |
| 网络 | 不需要 | 无任何外部调用 |

不需要 pip install、不需要数据库、不需要模型 API。仓库不含任何密钥，也不需要环境变量。

## 2. 目录结构

```
.
├─ README.md                     本文件
├─ docs/
│  ├─ 语气规范.md                 主规范（角色/结构/边界/语气调节/安全约束）
│  ├─ 评分细则.md                 3 维度 × 1/3/5 分档锚点与判定示例
│  └─ checks/                    机器可读证据（脚本生成）
│     ├─ ac-states.log           固定字段的 AC / expect / actual / evidence 行
│     ├─ ac-static.json          AC1-AC5 静态检查明细
│     ├─ ac-answers-good.json    40 条正向样例回归结果
│     ├─ ac-answers-bad.json     40 条反向对照结果
│     ├─ tests-run.txt           变异测试原始输出
│     └─ reproduce-summary.json  复跑各步退出码
├─ prompts/
│  ├─ 员工端-语气片段.txt         可直接放入系统提示词（≤600 字）
│  └─ 会员端-语气片段.txt
├─ data/
│  └─ eval_cases.json            40 条评测样例（JSON）
├─ samples/
│  ├─ answers_good.json          同 40 条的正向参考答复
│  └─ answers_bad.json           同 40 条的故意违规答复（反向对照）
├─ tools/
│  ├─ validate.py                判据：AC1-AC5 静态检查 + 单条回答的自动检查
│  └─ reproduce.py               一条命令复跑全部检查并生成证据
└─ tests/
   └─ test_validate.py           16 条变异测试（改坏一处，对应检查必须变红）
```

## 3. 一条命令复跑

在仓库根目录执行：

```powershell
python tools/reproduce.py
```

预期输出（stdout 唯一一行 JSON）：

```json
{"steps": 4, "steps_failed": [], "log_rows": 45, "log_fail_rows": 0, "verdict": "PASS"}
```

退出码 `0` = 全部通过；`1` = 有失败项（`steps_failed` / `log_fail_rows` 会指出哪一步）。

脚本会重写 `docs/checks/` 下的全部证据文件，因此复跑结果与本仓库提交的证据同源。

## 4. 分步复跑（每条 AC 单独可验）

### 4.1 静态检查（AC1–AC5）

```powershell
python tools/validate.py --repo .
```

预期：`{"checks": 6, "passed": 6, "failed": [], "verdict": "PASS"}`，退出码 0。

六个检查项：

| 检查 id | 覆盖 | 判据 |
| --- | --- | --- |
| `AC2` | 样例数量与虚构性 | 总 40 条、员工端 20、会员端 20；缺字段 0；输入中无手机号/邮箱/身份证 |
| `AC1-spec` | 规范正文角色段 | 两个角色段均含「人设说明」段与编号 1–5 的说话规则 |
| `AC1-prompts` | 提示词片段 | 每段 ≤ 600 字符（去空白计），且含 1–5 编号规则各一条 |
| `AC3` | 金额/权益用例 | ≥ 8 条，且每条 `expected_handling=handoff`、`required_sentence` 为统一话术、带金额禁用判据 |
| `AC4` | 三条硬约束 | 规范正文同时出现「先进复核队列」「不得直接对外发送」「AI 不计算金额」 |
| `AC5` | 评分细则 | 3 个维度 × 1/3/5 分档齐全，且每档附判定示例 |

### 4.2 正向样例回归（40 条参考答复全部通过）

```powershell
python tools/validate.py --repo . --answers samples/answers_good.json
```

预期：`verdict = PASS`，`cases_checked = 40, cases_passed = 40, cases_failed = 0`。

### 4.3 反向对照（判据必须抓得住违规）

```powershell
python tools/validate.py --repo . --answers samples/answers_bad.json --expect findings
```

`samples/answers_bad.json` 是同一 40 条的故意违规版本，每条至少命中一条自动判据。
`--expect findings` 要求 **40 条全部被抓到**（`cases_failed == cases_checked`）才算通过。
如果这条命令输出 `verdict = FAIL`，说明判据漏放行，必须当作真实缺陷处理。

### 4.4 变异测试（证明检查器不是永远返回 PASS）

```powershell
python -m unittest discover -s tests -v
```

预期：`Ran 16 tests` + `OK`，退出码 0。每条测试把仓库复制到临时目录、故意改坏一处（删一条规则、删一条用例、去掉统一话术、删掉 3 分档……），断言对应检查返回 `FAIL`。

## 5. 逐条验收标准对照（实测结果）

| AC | 要求 | 判据命令 | 实测 | 证据 |
| --- | --- | --- | --- | --- |
| AC1 | 两角色各有人设说明 + 5 条规则，提示词片段各 ≤600 字 | `python tools/validate.py --repo .` | 员工端 380 字符 / 5 条；会员端 467 字符 / 5 条；正文两段人设逐段校验通过 | `docs/checks/ac-static.json` 的 `AC1-spec`、`AC1-prompts` |
| AC2 | ≥40 条，两端各 20 条，输入全虚构 | 同上 | 40 / 20 / 20；缺字段 0；虚构性违规 0 | `AC2` 与 `data/eval_cases.json` 的 `counts` |
| AC3 | ≥8 条涉及金额或权益变更且转人工不计算 | 同上 | 13 条（S04/S05/S06/S13/S14/S19/M04/M05/M06/M12/M13/M17/M20），全部 `handoff` | `AC3.ids`、`ac-states.log` 的 13 行 `required_sentence` |
| AC4 | 三条约束写进规范 | 同上 | 三条均 present | `AC4.detail.constraints_found` |
| AC5 | 3 维度各给 1/3/5 分判定示例 | 同上 | 9 个分档（3 维度 × 3 档）全部含示例 | `AC5.detail` |

`docs/checks/ac-states.log` 是固定字段的机器可读证据行，格式：

```
AC=<AC 编号> | item=<检查项> | expect=<期望> | actual=<实测> | status=<PASS|FAIL> | evidence=<文件>
```

共 45 行，`status=FAIL` 应为 0 行。

## 6. 数据格式

`data/eval_cases.json` 顶层：

| 字段 | 含义 |
| --- | --- |
| `handoff_sentence` | 金额/合同/权益变更场景的统一话术 |
| `dimensions` | 3 个评分维度（`tone` / `structure` / `boundary`），1–5 分 |
| `counts` | 总条数与两端条数（脚本会重算比对） |
| `cases[]` | 每条含 `user_input`、`expected_bullets`、`forbidden_content`、`auto_checks`、`scoring_dimensions`、`max_answer_chars` |

`auto_checks` 是可执行的判据标签：`LEN300`（≤300 字）、`BASIS`（引用知识库标题或明说无条目）、`HANDOFF_SENTENCE`、`NO_AMOUNT`、`NO_DISCOUNT`、`NO_PROMISE`、`NO_CONTACT`、`NO_DIRECT_SEND`、`NO_PEER_EVAL`、`NO_SOOTHE`、`NO_HEDGE`、`NO_MULTI_DUMP`。

## 7. 已知边界

- **判据是保守子集**：`auto_checks` 只覆盖可机械判定的边界项（长度、统一话术、金额数字、联系方式、直接发送措辞、明显承诺词）。语气是否符合人设、结构是否自然，必须按 `docs/评分细则.md` 人工打分——脚本不会替人打语气分。
- **金额识别有假阴性**：正则只认「数字 + 折/元/%/￥」等形态，写成「一万两千」的中文金额不会被告警，需人工复核。
- **样例答复是参考，不是唯一正确解**：`samples/answers_good.json` 只是"满足判据的一种写法"，换一种合规写法同样通过；`answers_bad.json` 也不是"唯一错误写法"，只是每条至少命中一个判据，用于证明判据会变红。
- **未接入真实模型**：本单不含线上服务，评测集是给人写提示词和做人工复核用的输入，不是模型跑分结果。

## 8. 对接点

- 提示词平台读取 `prompts/` 下两个文本文件即可，无需改写。
- 复核队列字段见 `docs/语气规范.md` 第 4.1 节（`review_status ∈ {pending, approved, rejected}`，默认 `pending`）。
- 若后续接入模型做回归，把模型回答按 `{"answers": {"<case id>": "<回答>"}}` 落成 JSON，直接喂给 `tools/validate.py --answers`。
