# 企业家组织小组制与会员资格年审研究（S1-RES-005）

为「会员空间平台」第一期蓝图准备的行业标杆研究交付物。研究对象为 YPO、EO（Entrepreneurs' Organization）、Vistage 三家公开企业家组织，交付研究备忘录、5 维对比表、小组会议议程模板与来源登记表四件文档，并把每一条验收标准写成可断言的机器检查。

## 交付物

| 文件 | 内容 | 验收标准 |
| --- | --- | --- |
| `memo.md` | 研究备忘录，五段结构：对象 / 做法 / 可借鉴点 / 不适用点 / 公开来源链接，3000-5000 字 | 对应 AC3、字数 |
| `compare-table.md` | 3 对象 × 5 维度 = 15 格全填满的对比表 | 对应 AC1 |
| `agenda-template.md` | 小组会议议程模板，四列：环节 / 时长 / 主持要点 / 保密提示，7 个环节 | 对应 AC2 |
| `sources.csv` | 来源登记表，13 条，其中官方 13 条，全部带访问日期 | 对应 AC4 |
| `docs/pdf/*.pdf` | 上述三份文档的 PDF 导出（由 `tools/build_pdf.py` 从同一份 Markdown 生成） | 文档类交付格式 |
| `tools/check_docs.py` | 把 AC1-AC4 与字数写成断言，末行输出 `RESULT: PASS/FAIL` | 可核查性 |
| `tools/negative_check.py` | 三处故意破坏必须让检查变红，用于证明检查不是空跑 | 反向对照 |
| `tools/build_pdf.py` | Markdown 转 PDF（ReportLab + 内置 CJK 字体） | 复现 |
| `tools/count_chars.py` | 用 `len()` 量各文档字符数 | 复现 |
| `tools/evidence.py` | 真实执行上述检查并把输出写进 `docs/checks/` | 证据 |

## 环境与依赖

- Python 3.11 及以上（本次实测 3.11.9，Windows 11）。
- 安装依赖：`pip install reportlab`（仅 PDF 导出需要，其余检查只用标准库）。
- 不需要数据库、不需要网络、不需要任何账号或密钥。检查脚本只读取仓库内的 Markdown 与 CSV。

## 运行方法

```
# 1. 逐条验收标准的机器检查（不需要任何依赖）
python tools/check_docs.py

# 2. 反向对照：三处故意破坏必须让检查变红，再还原为绿
python tools/negative_check.py

# 3. 字数实测
python tools/count_chars.py

# 4. 导出 PDF（需要 reportlab）
pip install reportlab
python tools/build_pdf.py

# 5. 一次跑完并把真实输出落进 docs/checks/
python tools/evidence.py
```

预期输出（与 `docs/checks/` 下的日志逐字一致）：

```
$ python tools/check_docs.py
cwd=<repo>
root=<repo>
AC1 compare_cells=15 empty=0 ok=True objects=YPO,EO,Vistage missing=
AC2 agenda_cols=4 agenda_rows=7 ok=True total_rows=7
AC3 borrowable=9 mapped=9 inapplicable=4 ok=True
AC4 sources=13 official=13 dates_ok=true url_whitelist_ok=true missing_cols=none bad_dates=none off_whitelist=none
MEMO memo_chars=4949 in_range=true
RESULT: PASS
```

```
$ python tools/negative_check.py
root=<repo>
PRISTINE exit_code=0 last=RESULT: PASS
M1 target=AC4 sources official>=3 applied=11 mutation=dropped 11 official rows, 2 left exit_code=1 last=RESULT: FAIL FAILED_CHECKS=AC4
M2 target=AC2 agenda 4 columns applied=9 mutation=rewrote 9 rows of the 4-column agenda table as 2 columns exit_code=1 last=RESULT: FAIL FAILED_CHECKS=AC2
M3 target=AC3 borrowable>=5 applied=5 mutation=removed 5 of 9 borrowable items, 4 left exit_code=1 last=RESULT: FAIL FAILED_CHECKS=AC3
RESTORED exit_code=0 last=RESULT: PASS
mutations=3 caught=3 pristine_pass=true restored_pass=true
RESULT: PASS
```

## 每条验收标准怎么被机器验证

1. **AC1 对比表 3 对象 × 5 维度**：`check_docs.py` 的 `check_compare()` 解析 `compare-table.md` 的 Markdown 表格，定位含五个维度列名的表，按对象行统计格子数并要求每格长度 ≥ 6 且不等于「见正文」，输出 `compare_cells=15 empty=0`。
2. **AC2 议程模板四列且不少于 6 环节**：`check_agenda()` 解析 `agenda-template.md`，要求表头含「环节 / 时长 / 主持要点 / 保密提示」四列，且四列均非空的数据行 ≥ 6，输出 `agenda_cols=4 agenda_rows=7`。
3. **AC3 可借鉴点 ≥ 5 且每条带映射、不适用点 ≥ 3**：`check_borrowable()` 只扫描 `## 三、可借鉴点` 与 `## 四、不适用点` 两段的编号条目，要求可借鉴点条目里出现「映射：」字样，输出 `borrowable=9 mapped=9 inapplicable=4`。
4. **AC4 来源 ≥ 8、官方 ≥ 3、日期齐全**：`check_sources()` 用 `csv` 模块读 `sources.csv`，检查五列表头齐备、行数 ≥ 8、类型为「官方」的行 ≥ 3、每行访问日期匹配 `YYYY-MM-DD`，并额外断言 URL 主机名落在官方域名或一级媒体域名白名单内，输出 `sources=13 official=13 dates_ok=true url_whitelist_ok=true`。
5. **字数 3000-5000**：`check_memo_len()` 与 `count_chars.py` 都用 `len(open(memo.md).read())`，输出 `memo_chars=4949 in_range=true`。

## 反向对照证明检查不是空跑

`tools/negative_check.py` 在临时目录复制一份仓库，分别做三处破坏：

- M1 删掉官方来源直到只剩 2 条 → AC4 必须变红（实测 `FAILED_CHECKS=AC4`）；
- M2 把议程表改成只剩两列 → AC2 必须变红（实测 `FAILED_CHECKS=AC2`）；
- M3 删掉可借鉴点直到只剩 4 条 → AC3 必须变红（实测 `FAILED_CHECKS=AC3`）。

每处破坏都会先核对「确实改动了文件」（`applied>0`），否则判本次对照无效，避免写错的破坏脚本伪装成「已抓到」。三处都抓到、原始副本仍为 PASS 时脚本才输出 `RESULT: PASS`。

## 内容口径与边界

- **只引用能真实打开的官方页面**：全部 13 条来源均为 2026-12-03 当日实际抓取成功的页面，抓取失败的候选地址已剔除，未编造 URL。
- **官方未公开的一律写「官方未公开」**：出勤硬性下限、连续不达标的降级流程、主持人统一培训课时，三家均未在公开页面披露，备忘录与对比表如实标注，不做推测性补全。
- **不出现真实企业名与个人信息**：研究对象限于机构层面，未引用任何会员姓名、公司名称或联系方式。
- **正文不含客户名称**，也不含任何密钥或账号。

## 目录结构

```
.
├── memo.md                      研究备忘录（五段结构，4949 字）
├── compare-table.md             3 × 5 对比表
├── agenda-template.md           议程模板（四列，7 环节）
├── sources.csv                  来源登记表（13 条，官方 13 条）
├── README.md
├── docs
│   ├── checks                    真实运行日志
│   │   ├── check_docs.log
│   │   ├── negative-control.log
│   │   ├── pdf-build.log
│   │   └── memo-chars.log
│   └── pdf                       三份文档的 PDF 导出
└── tools
    ├── check_docs.py             AC1-AC4 + 字数断言
    ├── negative_check.py         三处破坏必须变红
    ├── build_pdf.py              Markdown → PDF
    ├── count_chars.py            len() 实测字数
    └── evidence.py               跑全部检查并落日志
```

## 已知边界

- 三家的年审细则、出勤下限与退出流程均未公开，本交付只能确证「年度续约 + 资格复核口径 + 双重会员维持」三件事，其余在文档中标注为官方未公开，落地时需由运营方自行定义。
- PDF 为排版导出件，字段与 Markdown 完全同源；如两者出现差异，以 `check_docs.py` 断言所在的 Markdown 为准。
- 本交付不含任何代码实现，是蓝图阶段的行业研究输入；映射建议（如「映射：CRM.资格字段.年审提醒」）是给后续工单的字段级输入，不是已实现功能。
