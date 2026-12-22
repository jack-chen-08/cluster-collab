# clawhunt-2516-ops-staff-handbook

会员空间平台 · 运营辅助（方案、文案、会后总结）员工材料包。全部示例与截图使用虚构数据（示例科技有限公司），不含任何真实企业或个人信息。

## 内容

- `docs/操作手册.md` / `docs/操作手册.docx`：覆盖活动方案、渠道文案、会后总结三个功能，每个功能 3 张 mock 截图（共 9 张）；含复核级别说明、禁止事项、常见报错与处理。
- `docs/主管审批检查清单.md` / `docs/主管审批检查清单.docx`：正好 10 条，每条可逐项勾选。
- `docs/培训课件.md` / `docs/培训课件.pptx`：共 18 页（区间 15–20）。
- `docs/考核题与答案.md` / `docs/考核题与答案.docx`：10 道考核题，每题有答案。
- `docs/assets/screenshots/`：9 张真实生成的 PNG mock 截图。
- `docs/checks/`：机读证据 `ac-states.log`、截图字节数日志、各脚本原始日志、反向对照日志。
- `tools/check_docs.py`：统计功能数 / 每功能截图数 / 清单条数 / 课件页数 / 题数 / 报错种类，并写出机读证据。
- `tools/reverse_control.py`：反向对照，故意破坏素材验证校验会变红。

## 环境与依赖

- Python 3.11
- 依赖见 `requirements.txt`：`python-docx`、`python-pptx`、`Pillow`、`pytest`

```
python -m pip install -r requirements.txt
```

## 生成素材（截图 / Word / PPTX）

```
python tools/build_assets.py
```

预期输出：生成 9 张 PNG 与 4 个 Office 文件，并打印每个文件字节数；退出码 0。

## 运行文档校验（数条目 / 页数 / 题数 / 报错种类）

```
python tools/check_docs.py
```

预期输出：逐项打印 AC 实测值，末尾 `RESULT: PASS`；同时写出 `docs/checks/check_docs.json` 与 `docs/checks/ac-states.log`；退出码 0。

## 反向对照（证明校验会变红）

```
python tools/reverse_control.py
```

预期输出：4 项故意破坏各自落到预期降级值（2 张截图 / 9 条清单 / 14 页课件 / 4 种报错），全部被判不合格，末尾 `REVERSE_CONTROL: PASS`；退出码 0。

## 运行测试

```
python -m pytest -q
```

预期输出：13 个用例全部通过（含正向断言与反向对照断言）；退出码 0。

## 机器可读证据

`docs/checks/ac-states.log` 固定 5 列：`AC编号|状态项|期望值|实测值|证据文件`，逐条 AC 至少一行，且每条期望值等于实测值。

## 对接点

演示材料不依赖真实后端；AI 复核队列用 mock 流程表达（生成结果一律先进入复核队列，系统不直接对外发送）。