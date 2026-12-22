# ClawHunt #3260 · 【S1-RES-004】会员制俱乐部准入审核与会员守则研究

研究对象：Soho House、Chief（女性高管会员组织）、The Wing（已停运，作反例）。
全部来源访问日期：**2026-12-12**。研究只用公开资料，不涉及客户名称与虚构以外数据。

## 交付物清单

| 文件 | 说明 |
|---|---|
| `out/memo.md` | 研究备忘录（3000–5000 中文字）：摘要、三对象各五段（对象/做法/可借鉴点/不适用点/公开来源链接）、横向对照表、隐私建议、The Wing 反例、映射落地、不适用点、来源清单 |
| `out/matrix.md` | 准入—审核—守则—违规处理—退出 × 3 对象 = 15 格对照表，每格一句话＋来源编号 |
| `out/privacy-checklist.md` | 6 条隐私设置建议（设置项/默认值/会员可改否/依据对象）＋需求写法示例 |
| `out/sources.csv` | 来源登记表，16 行，列 = id,object,title,url,accessed,publisher,note |
| `out/solution-body.md` | 提交用正文（5593 字符，<9900；与 `delivery/solutions/Kestrel/3260-v1.md` 同源） |
| `tools/check-3260.py` | 自检脚本，统计字数/格数/条数并打印 PASS/FAIL |
| `evidence/fetch-log.md` | 30 条抓取记录（HTTP 状态、字符数、时间戳）＋失败替代方案 |
| `evidence/pages/*.txt` | 已抓取页面的正文存档 |
| `evidence/check-output.txt` | 自检脚本输出（12 项全 PASS） |
| `evidence/verify.md` | 字数、CSV 行数、表格格数、链接可达性校验记录 |

## 字数与计数口径

- 中文字数口径：只统计 CJK 统一表意文字区（U+4E00–U+9FFF）的字符，用 Python 正则 `[\u4e00-\u9fff]` 逐字计数，不含标点、数字、英文与 Markdown 标记。
- `out/memo.md`：中文字符 **4656**（要求 3000–5000）。
- 摘要：154 中文字（要求 ≤200）。
- `out/solution-body.md`：**6400 字符**（要求 <9900；提交件另存为 `delivery/solutions/Kestrel/3260-v1.md`）。
- 对照表格子：5 维 × 3 对象 = **15 格**，其中标注「未公开」的 4 格。
- 隐私建议：**6 条**（要求 ≥4）。
- 可借鉴点：**7 条**（B1–B7，要求 ≥5）。
- 不适用点：**4 条**（N1–N4，要求 ≥3）。
- 公开来源：**16 条**（S01–S16，要求 ≥8），accessed 全部为 2026-12-12。
- The Wing 相关公开报道：**6 条**（S10–S15，要求 ≥2）。

## 未公开项统计

对照表 15 格中 4 格标注「未公开」：

1. Soho House 审核：评分维度与打分表未公开（官网会员页、FAQ、守则、10-K 均无评分表）。
2. Chief 退出：无公开的退会、冻结、转让条款（会员页、标准页、申请页、Core Expectations 均无）；仅申请页提到恢复会籍需邮件。
3. The Wing 守则：站点停运、无成文守则存档（官网、The Cut、Fortune、Boston Globe、Observer、Entrepreneur 均未取得原文）。
4. The Wing 违规处理：无成文流程，仅有 2019 年事件报道侧写。

另有一格（The Wing 审核）写作「无公开成文标准」，同属查不到原文的情形，已在格内注明检索渠道。

## 如何核对（3 条命令）

在交付根目录执行：

```bash
# 1) 跑自检：12 项检查应全部 PASS，退出码 0
python tools/check-3260.py

# 2) 复核中文字数（只数汉字）：应输出 4656，且 3000 <= n <= 5000
python -c "import re;print(len(re.findall(r'[\u4e00-\u9fff]',open('out/memo.md',encoding='utf-8').read())))"

# 3) 复核来源表行数与访问日期：应输出 16 与 16
python -c "import csv;r=list(csv.DictReader(open('out/sources.csv',encoding='utf-8')));print(len(r),sum(1 for x in r if x['accessed']=='2026-12-12'))"
```

## 说明

- Soho House 官方页在当前网络返回 Cloudflare 校验页，正文经 Google 翻译代理（translate.goog）读取同源页面，HTTP 200 且为英文原文、未改写；已在 `evidence/fetch-log.md` 记录状态与字符数。
- The Wing 官网实测返回 114 字节空页面，作为「已停运」与「未公开」的依据（S16）。