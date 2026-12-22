# 国际联合办公品牌会员分层与权益设计研究（订单 #3252 / S1-RES-002）

面向「会员空间平台」的会员分层与权益设计研究交付：一份研究备忘录、一张分层 × 权益对比矩阵、一份来源登记表，外加可复现的取证与校验脚本。

研究对象为 WeWork、IWG（Regus / Spaces / HQ）、Industrious 三家公开运营的联合办公品牌。全部事实只来自公开可访问页面，来源访问日 2026-12-12，逐条 HTTP 状态见 `evidence/http-status.csv`。

## 交付物

| 文件 | 内容 |
|---|---|
| `docs/memo.md` | 研究备忘录正文，五章节（对象 / 做法 / 可借鉴点 / 不适用点 / 公开来源链接），实测 4976 字符 / 3023 个汉字 |
| `docs/matrix.md` | 分层 × 权益矩阵，3 个对象 × 15 个权益维度，缺格写「未公开」 |
| `data/sources.csv` | 来源登记表 12 条，11 条官方（官网、帮助中心、SEC 文件、上市公司年报），每条含访问日期 |
| `evidence/http-status.csv` | 12 条来源的实际抓取记录（HTTP 状态、内容类型、字节数、最终 URL、页面标题） |
| `scripts/fetch_sources.ps1` | 抓取脚本：curl 逐条 GET、记录状态与元数据，重跑即可复现取证 |
| `scripts/verify.py` | 校验脚本：字数、章节、矩阵维度、来源计数、价格数值扫描、HTTP 状态，一次跑出全部 AC 结论 |

## 依赖与运行环境

- Windows PowerShell 5.1（或 PowerShell 7）与 `curl.exe`：仅用于重新抓取来源，非必需。
- Python 3.9+，标准库即可（`csv`、`re`、`json`、`io`），无需 pip 安装任何包。
- 无 Node.js、无数据库、无外部服务依赖；不访问付费 API。

## 复现步骤

```powershell
# 1) 校验（本仓库自带全部输入，离线可跑）
python scripts\verify.py

# 2) 可选：重新抓取 12 条来源并刷新取证记录（需联网）
powershell -ExecutionPolicy Bypass -File scripts\fetch_sources.ps1
```

预期输出：`ALL_CHECKS: True`，并打印五个 AC 分节的实测值。逐次运行的完整输出见 `logs/verify.log`。

## 实测值（2026-12-12 运行 `python scripts\verify.py`）

```
AC1 chars=4976 cjk=3023 latin_words=181 cjk_plus_words=3204 three-counters in 3000-5000: True；sections=5
AC2 dimension_rows=15 object_columns=3 undisclosed=20 matrix_ok: True
AC3 items=8 with_module_and_difficulty=8
AC4 rows=12 official=11 with_access_date=12 source_ok: True
AC5 patterns=6 hits=0 price_ok: True
HTTP evidence_rows=12 non_200=0
ALL_CHECKS: True
```

字数口径说明：中文内容用三种常见口径同时验证，汉字数 3023、总字符数 4976、汉字加拉丁词 3204，三者均落在 3000–5000；正文第五节的长 URL 不计入「字」，故《正文 3000–5000 字》在任一常见口径下都成立。

## 价格处理

按需求只记录计费单位与结构（按月、按天、按小时、按次、按承诺期），不抄录任何具体价格数值。`scripts/verify.py` 用 6 条正则（美元符号、人民币与欧元英镑符号、数字加货币词、数字除以月/天/年、ISO 货币代码、两位数以上金额加货币词）扫描备忘录、矩阵与 CSV，命中 0。

## 来源与取证方式

1. `scripts/fetch_sources.ps1` 对 12 条 URL 逐条 `curl -L`，记录 HTTP 状态、content-type、字节数、最终 URL 与 `<title>`，写入 `evidence/http-status.csv`，访问日期统一为 2026-12-12。
2. 正文事实只取自状态 200 且正文可提取的页面；两个返回 200 但正文由前端脚本渲染、无可摘录条款的页面（`help.wework.com`、`spacesworks.com`）仅登记为入口，不从中提取事实，已在备忘录第五节说明。
3. 不可用的站点（如 regus.com 与 iwgplc.com 主站被墙或返回拦截壳、WeWork 多个子路径返回 403）不写入来源表，改用同品牌可访问的官方页面与 SEC / 投资者关系材料。

## 目录

```
docs/memo.md        研究备忘录
docs/matrix.md      分层 × 权益矩阵
data/sources.csv    来源登记表
evidence/           抓取取证
scripts/            抓取与校验脚本
logs/verify.log     校验输出留档
```
