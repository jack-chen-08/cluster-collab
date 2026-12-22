# 会员小程序服务类目与资质核对清单（S4-REV-003 / 2999）

本仓库交付一份面向微信小程序会员端提审的《服务类目与资质核对清单》，覆盖 5 类功能：① 会员服务与活动报名 ② 资源信息发布 ③ 在线客服 ④ 音频节目 ⑤ 课程报名。每类给出建议类目、所需资质材料与用户发布内容审核判定，并对音频、课程两类补充资质不全时的替代方案。全部数据均为虚构示例，不含任何真实企业名。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `checklist.md` | 清单正文（Markdown，唯一内容源，含机器可读标记块） |
| `checklist.pdf` | 由 `checklist.md` 生成的可读 PDF（reportlab + STSong-Light，6 页） |
| `tools/build_pdf.py` | Markdown → PDF 生成脚本（可复现） |
| `tools/check_checklist.py` | 把 3 条 AC 变成断言的机检脚本，末行 `RESULT: PASS/FAIL` |
| `tools/negative_check.py` | 反向对照：故意改坏 → 对应 AC 变红 → 还原全绿 |
| `tools/encoding_control.py` | 编码反向验证：旧写法在 cp936 下必崩 UnicodeDecodeError，新写法同条件必 PASS |
| `tools/run_checks.py` | 一键跑全部检查/构建并把真实输出落 `docs/checks/` |
| `docs/checks/*.log` | 真实运行日志（命令、cwd、exit_code、末行 SUMMARY） |
| `docs/checks/pdf-page-*.png` | PDF 成品逐页渲染图（人工核对用） |

## 环境与依赖

- Python 3.11+（开发与验证在 3.11.9 上完成）
- 仅一个第三方包：`reportlab`（生成 PDF）。机检 `check_checklist.py`、`negative_check.py` 只用标准库，无需任何依赖。
- 不需数据库、不需网络、不需任何密钥。

安装：

```
pip install reportlab
```

## 运行与预期输出

```
python tools/check_checklist.py
```
预期末行：`RESULT: PASS`，三行计数分别为 `categories=5 with_category=5 with_license=5`、`ugc_verdicts=5 empty=0`、`audio_fallback=3 course_fallback=3`。

```
python tools/negative_check.py
```
预期末行：`NEGATIVE RESULT: PASS`，三处故意改坏各自变红、还原后全绿。

```
python tools/build_pdf.py
```
预期末行：`built: .../checklist.pdf <n> bytes`。

```
python tools/encoding_control.py
```
预期末行：`RESULT: PASS`，旧写法在 cp936 下复现 `UnicodeDecodeError`，新写法同条件输出 `NEGATIVE RESULT: PASS`。

```
python tools/run_checks.py
```
一键复算上面全部步骤并把真实输出写入 `docs/checks/`，末行 `ALL DONE exit=0`。

## Windows 编码健壮性

本仓库所有脚本对子进程统一用 `encoding="utf-8", errors="replace", env` 注入 `PYTHONIOENCODING=utf-8`，并对 `stdout/stderr` 做 `None` 兜底；每个脚本入口在 `__main__` 里用 `sys.stdout.reconfigure(encoding="utf-8", errors="replace")`。这样即便在简体中文 Windows 的 cp936 控制台、且 `PYTHONIOENCODING` 未设时，父进程按 utf-8 解码子进程输出也不会抛 `UnicodeDecodeError`。`tools/encoding_control.py` 与 `docs/checks/encoding-control.log` 给出旧写法必崩、新写法必过的对照实证。

## 三条 AC 如何被机器断言

| AC | 原文 | 断言 | 期望 |
| --- | --- | --- | --- |
| AC1 | 5 类功能都有建议类目与所需资质 | 解析 `CATEGORY-TABLE` 块，逐行取「建议类目」「所需资质」列非空 | `categories=5 with_category=5 with_license=5` |
| AC2 | 用户发布内容的审核要求写清楚 | 同一表「用户发布内容审核」列以「是/否」开头且带说明；并交叉核对 1.3–5.3 各节「判定：是/否」 | `ugc_verdicts=5 empty=0` |
| AC3 | 音视频与课程功能写明资质不全时的替代方案 | `AUDIO-FALLBACK` 与 `COURSE-FALLBACK` 块内条目数 ≥ 2 | `audio_fallback=3 course_fallback=3` |

## 机器可读标记块

`checklist.md` 内三处 HTML 注释包裹的块是机检锚点：`<!-- BEGIN:CATEGORY-TABLE -->…<!-- END:CATEGORY-TABLE -->`、`<!-- BEGIN:AUDIO-FALLBACK -->…`、`<!-- BEGIN:COURSE-FALLBACK -->…`。改动正文时不要破坏这三对标记，否则机检会如实报 FAIL。

## 说明

- 本清单为提审自查工具，不构成法律意见；类目名与资质名以微信公众平台当期公开规则为准，规则调整频繁，提审前请再次核对。
- 仅使用虚构示例，示例平台一律写「某持证音频平台」「某持证培训机构」等泛称。
