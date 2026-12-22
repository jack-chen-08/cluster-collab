# 商机经理常见问题 FAQ（32 问）

ClawHunt 订单 **#3161 / S4-TRAIN-019**（会员空间平台 · 商机经理常见问题：撮合证明、洽谈室与双方确认）的交付仓库。

仓库内容是一份可直接照着答复一线商机经理的 FAQ：32 个问题，按 4 类组织（商机流转 8、匹配与引荐 10、敏感需求与保密 6、洽谈室与结案 8），每题固定 5 个字段（问题 / 标准答复 / 依据 / 升级条件 / 升级岗位），标准答复均不超过 150 字（按 Unicode 码点计）。规则与 SOP 名称、示例企业、人物、金额全部为虚构。

## 目录结构

```
.
├── README.md                     本说明
├── docs/
│   ├── faq.md                    交付正文：32 问（固定 5 字段）+ 字数统计附录
│   ├── faq.json                  同内容结构化版：唯一数据源，供自检与验收解析
│   └── checks/
│       ├── faq-characters.log    逐条字数表 + 最大值 + ≤150 断言
│       └── selfcheck.log         自检完整输出（8 项断言与末行结论）
└── scripts/
    ├── build_faq_md.py           由 faq.json 生成 faq.md（勿手改 md）
    └── selfcheck.py              8 项验收自检，失败退出码 1
```

## 依赖与运行环境

- Python 3.8+，**只用标准库**（json / pathlib / re），无需 pip install、无第三方依赖。
- 实测环境：Windows 11 + Python 3.11.9；命令均在仓库根目录执行。
- 文件全部为 UTF-8；`docs/faq.md` 由脚本生成，修改内容请改 `docs/faq.json` 后重新生成。

## 运行方式

```bash
# 1) 由 JSON 重新生成 Markdown（可选，仓库内已含生成结果）
python scripts/build_faq_md.py
# 预期: WROTE docs/faq.md (32 questions, max_chars=92)

# 2) 跑验收自检（会刷新 docs/checks/ 两份日志）
python scripts/selfcheck.py
# 预期末行: FAQ OK (total=32 categories=8/10/6/8 fields=5 max_chars=92 coverage=5/5)
# 退出码: 0；任一断言失败则打印 FAQ FAIL (...) 并以 1 退出
```

本次实测输出（`docs/checks/selfcheck.log`）：

```
== order #3161 S4-TRAIN-019 FAQ self-check ==
run_at=2026-12-13T01:47:31Z
json=docs\faq.json md=docs\faq.md

[1/8] AC1 total questions == 32: PASS (total=32)
[2/8] AC1 category split == 8/10/6/8: PASS [('close', 8), ('flow', 8), ('match', 10), ('secret', 6)]
[3/8] AC2 5 fields non-empty (x32): PASS
[4/8] AC3 mandatory coverage == 5/5: PASS
[5/8] AC4 every answer <= 150 chars: PASS (max_chars=92)
[6/8] ids unique, numbers 1..32: PASS
[7/8] docs/faq.md sync (32 entries, 5 fields each): PASS
[8/8] no secrets / placeholder text: PASS

SUMMARY checks=8/8 char_log=docs\checks\faq-characters.log
FAQ OK (total=32 categories=8/10/6/8 fields=5 max_chars=92 coverage=5/5)
```

## 验收条款对照（AC1–AC4）

| 验收条款 | 实现位置 | 自检证据 |
| --- | --- | --- |
| AC1 共 32 问，4 类分别 8/10/6/8 | `docs/faq.json` 的 `items` 与 `meta.categories`；`docs/faq.md` 四个分类章节 | 自检 `[1/8]`、`[2/8]`；字数表 32 行 |
| AC2 每题都有标准答复、依据、升级条件、升级岗位 4 项 | 每题 5 字段（另有「问题」字段），JSON 键 `answer`/`basis`/`escalation_condition`/`escalation_role` | 自检 `[3/8]`；`[7/8]` 校验 Markdown 与 JSON 逐字段一致 |
| AC3 5 个必覆盖问题均有对应条目 | Q03（同商机多人跟进）、Q10（候选方不愿引荐）、Q14（匹配 Agent 推竞争对手）、Q19（索要联系方式）、Q28（撮合证明开给未成交） | 自检 `[4/8]` 按关键词命中 5/5 |
| AC4 每条标准答复 ≤150 字（附字数统计） | `docs/faq.md` 末尾字数表；`docs/checks/faq-characters.log` | 自检 `[5/8]`；实测最大值 92 字 |

5 个必覆盖问题与条目对应：

| 必覆盖问题 | 条目 | 关键结论 |
| --- | --- | --- |
| 候选方不愿被引荐怎么办 | Q10 | 尊重意愿、记录拒因、标记 90 天、改推备选，不向需求方透露名称与拒因 |
| 需求方要求直接拿候选方联系方式 | Q19 | 未经书面同意不提供；可代转达/三方通话/洽谈室；坚持则升级主管书面回复 |
| 同一商机多名员工想跟进归谁 | Q03 | 首次有效建档者主责，其余转协作；2 个工作日内提交撞单说明，由商机运营组裁决 |
| 撮合证明能否开给未成交项目 | Q28 | 可开「撮合过程证明」并标注「未成交」，不得开「成交证明」或作结算依据 |
| 匹配 Agent 推荐了需求方竞争对手 | Q14 | 进人工复核队列；确认冲突不进对外清单；AI 输出不得直接对外发送；AI 不计算金额，金额人工确认 |

## 数据结构（便于二次解析）

`docs/faq.json`：

```json
{
  "meta": { "order": "#3161 S4-TRAIN-019", "total": 32, "max_answer_chars": 150,
            "categories": [{"key": "flow", "name": "商机流转", "expected": 8}, ...] },
  "coverage": [{"id": "cov-1", "item": "B2", "keywords": ["候选方", "不愿", "引荐"]}, ...],
  "items": [{ "id": "A1", "no": 1, "category": "商机流转", "category_key": "flow",
              "question": "...", "answer": "...", "basis": "...",
              "escalation_condition": "...", "escalation_role": "..." }, ...]
}
```

`docs/faq.md` 中每题是二级标题 `### QNN 问题` 加 5 行 `- **字段名**：内容`，段落与字段顺序固定，可用正则 `^### Q(\d{2}) ` 切分。

## 已知限制

- 依据中的《商机流转管理办法 v2》《AI 匹配助理使用规范 v1》等规则与 SOP 均为虚构名称，仅用于示例统一口径，不对应真实制度文件；落地时替换为贵司现行制度编号即可。
- 回答面向平台内部商机经理，不含对外法律意见；涉及合同、佣金与竞争合规的判断一律以升级岗位的结论为准。
- 字数按 Unicode 码点计（Python `len()`），若贵司按「汉字 + 英文单词」计字，需要另设规则。
