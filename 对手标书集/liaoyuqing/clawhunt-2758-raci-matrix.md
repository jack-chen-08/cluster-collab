# 会员空间平台 · 关键流程岗位职责 RACI 矩阵与负荷校验

面向会员空间运营团队的 RACI 责任矩阵交付：18 条关键流程拆成 63 个关键动作/决策点，覆盖 7 个岗位列，
逐行用 Excel 公式校验「A 恰好 1 个、R 至少 1 个」并对违规行整行标红；另附岗位负荷统计、空档与冲突清单，
以及 18 页可打印确认的 RACI 一页摘要 PDF。

> 全部数据为虚构样例，不含真实客户名称、真实业绩或个人信息，可直接用于工作坊打印与逐岗位确认。

## 交付物

| 文件 | 内容 |
| --- | --- |
| `artifacts/raci_matrix.xlsx` | RACI 矩阵（含 COUNTIF 校验公式、条件格式、数据验证）、岗位负荷、空档与冲突、校验演示、说明与图例 |
| `artifacts/raci_summary.pdf` | 18 条流程各一页的 RACI 摘要，便于打印给对应岗位签字确认 |
| `artifacts/raci_matrix_render.pdf` | 工作簿的 PDF 渲染件（LibreOffice 导出），用于复核条件格式的实际着色 |
| `docs/screenshots/` | 矩阵首页、违规行标红、岗位负荷标黄、空档与冲突四张取证截图 |
| `docs/checks/` | 构建、结构自检、公式重算、S1-INT 适配器测试的真实运行日志（EXIT 0） |

## 环境与安装

- Python 3.10+
- 依赖：`python -m pip install -r requirements.txt`（openpyxl / reportlab / PyMuPDF / pypdf）
- 可选：LibreOffice（仅「渲染截图 + 公式重算」需要）。装在非默认目录时设置 `SOFFICE_BIN`，
  或把 `soffice` 加入 PATH；未安装时 `build.py` 仍会生成 xlsx 与 PDF，只跳过截图刷新步骤。
- 可选：PDF 中文字体。默认读取 `%WINDIR%/Fonts/simhei.ttf`，缺失时自动回退到 reportlab 内置 `STSong-Light`；
  也可用 `RACI_PDF_FONT` 指定字体文件。

## 快速开始

```bash
python -m pip install -r requirements.txt
python -X utf8 build.py
```

预期输出（LibreOffice 已就绪时）：

```text
xlsx saved: artifacts/raci_matrix.xlsx rows=63 flows=18
conflicts: 16 -> 无人负责=5, 职责重叠=8, 缺少制衡=3
pdf saved: artifacts/raci_summary.pdf
screenshots ok: render_pages=7 pages={'demo': 6, 'load': 4, 'conflicts': 5}
```

## 目录结构

```text
build.py             生成 xlsx + 18 页 PDF + 渲染截图
raci_data.py         虚构数据集：7 个岗位、18 条流程、63 个动作/决策点
s1int_adapter.py     S1-INT 导出适配器（解析、角色/编码校验）
mock/                S1-INT 接口桩与导出样例（partial 形状示例）
selfcheck.py         结构自检：流程数/行数/公式/条件格式/PDF 页数/渲染着色
verify_formulas.py   用 LibreOffice 重算工作簿并回读 K/L/M 与负荷页的实际值
test_s1int.py        适配器契约测试（含非法角色、非法编码、双 A 拒绝）
office_env.py        LibreOffice 定位（SOFFICE_BIN → PATH）
artifacts/           xlsx、18 页 PDF、渲染 PDF
docs/screenshots/    取证截图    docs/checks/ 运行日志
```

## 工作簿结构

1. **RACI矩阵**（主表，第 2–64 行共 63 行）
   - 列：序号 / 流程 / 关键动作或决策点 / 前台 / 运营 / 会员经理 / 招商 / 招商主管 / 财务 / 管理层 / A计数 / R计数 / 校验结果
   - `K` 列 `=COUNTIF($D2:$J2,"A")`，`L` 列 `=COUNTIF($D2:$J2,"R")`，`M` 列 `=IF(AND($K2=1,$L2>=1),"PASS","FAIL")`
   - 条件格式 `A2:M64` 公式 `=OR($K2<>1,$L2<1)`：不满足「A=1 且 R≥1」时整行红底红字
   - `D2:J64` 设 A/R/C/I 下拉验证，手工改码不会写出非法值
2. **岗位负荷**：7 个岗位的 R/A/C/I 计数与占比；`B11` 为矩阵总行数（COUNTA 公式），`B12` 为 30% 过载阈值，
   A 占比 > 阈值时该行整行标黄（条件格式 `=$H2>$B$12`），`K/L` 列输出「是/否」与「过载/正常」
3. **空档与冲突**：16 条由矩阵计算得出的问题，分「无人负责 / 职责重叠 / 缺少制衡」三类，含行号、判定依据与建议动作
4. **校验演示**：2 行故意违规（2 个 A、0 个 R；1 个 A、0 个 R）+ 1 行合规对照，证明公式与红色条件格式真的生效
5. **说明与图例**：编码含义、公式位置、负荷与冲突页的口径说明

占比口径：R/C/I 占比 = 该岗位该项计数 ÷ 该岗位 R+A+C+I 合计；A 占比 = 该岗位 A 计数 ÷ 矩阵总行数（63），
因此 7 个岗位的 A 占比之和为 100%，30% 阈值即「A 超过总行数的三成」。

## 逐条验收与验证命令

| 验收条款 | 操作 | 预期 | 实测值 | 证据 |
| --- | --- | --- | --- | --- |
| AC1 覆盖 18 条流程、≥60 行、7 个岗位列 | `python -X utf8 selfcheck.py` | `PASS 18 flows` `PASS >=60 rows` `PASS matrix header 7 role columns` | 18 条流程 / 63 行 / 7 列 | `docs/checks/selfcheck.log` |
| AC2 每行 A 恰好 1、R≥1，校验公式生效、违规行标红 | `python -X utf8 verify_formulas.py` | `PASS recalculated 校验结果 PASS=63 FAIL=0`，演示行 2 条 FAIL | 重算回读 PASS=63 FAIL=0；演示行 `K=2 L=0 FAIL`、`K=1 L=0 FAIL` | `docs/checks/verify_formulas.log`、`docs/screenshots/demo_red_row.png` |
| AC2（着色）违规行确实被染红 | `python -X utf8 selfcheck.py` | `PASS red bands on 2 offending demo rows` | 渲染件实测 2 条红色整行（y=96、121） | `docs/checks/selfcheck.log`、`artifacts/raci_matrix_render.pdf` 第 6 页 |
| AC3 岗位负荷 R/A/C/I 数量与占比、过载标黄 | `python -X utf8 verify_formulas.py` | `PASS load page 过载岗位命中公式`，`运营 A 占比 31.7% > 30%` | 运营 A=20/63=31.7% 判为过载并标黄，其余 6 岗正常 | `docs/screenshots/load_page.png`、`docs/checks/verify_formulas.log` |
| AC4 空档与冲突覆盖三类 | `python -X utf8 verify_formulas.py` | `PASS conflicts cover 3 categories` | 无人负责 5 条、职责重叠 8 条、缺少制衡 3 条，共 16 条 | `docs/screenshots/conflicts_page.png` |
| 18 条流程一页摘要 | `python -X utf8 selfcheck.py` | `PASS summary pdf 18 pages` `PASS one flow per page` | 18 页，每页仅含 1 条流程且页眉为「流程 n/18」 | `artifacts/raci_summary.pdf` |
| S1-INT 适配 | `python -X utf8 test_s1int.py` | `S1-INT TESTS OK` | 8 项契约测试通过；`RACI_FLOW_SOURCE=mock` 重建结果同为 18 流程 / 63 行 | `docs/checks/test_s1int.log`、`docs/checks/build_mock_source.log` |

逐条重跑（LibreOffice 就绪时四条命令均为 EXIT 0）：

```bash
python -X utf8 build.py            # 生成 xlsx / 18 页 PDF / 截图 / 渲染件
python -X utf8 selfcheck.py        # 结构 + 公式 + 页数 + 渲染着色，全部 PASS 后输出 SELFCHECK OK
python -X utf8 verify_formulas.py  # LibreOffice 重算回读，输出 FORMULA VERIFY OK
python -X utf8 test_s1int.py       # S1-INT 适配器契约测试，输出 S1-INT TESTS OK
```

## 与 S1-INT（调研与访谈工具）的对接点

本交付不依赖线上 S1-INT 即可完整复现：`raci_data.py` 内置虚构数据集，`mock/s1int_stub.py` 以同一份数据
模拟上游返回，`mock/s1int_export.partial.json` 给出导出 JSON 的形状示例。接入真实工具时只需两步：

1. 按同一契约产出导出文件（或用 HTTP 客户端替换 `mock/s1int_stub.fetch_flows`）：

```json
{"flows": [{"name": "会议室预订",
            "steps": [{"action": "预订申请受理与资格核验",
                       "assign": {"前台": "A", "运营": "R", "会员经理": "C"}}]}]}
```

2. `set RACI_FLOW_SOURCE=<导出文件路径>` 后重跑 `build.py`；设为 `mock` 则走接口桩。
   `s1int_adapter.validate()` 会拦下未知岗位、非法编码、缺 A 或多 A 的行，不会把坏数据写进矩阵。

若核心团队提供访谈纪要或工作坊产出，以其为准，并在 `raci_data.py` 的流程定义处标注来源与日期。

## 数据与合规

- 仅使用虚构岗位分工与虚构流程数据；无客户名称、无真实个人信息、无联系方式。
- 仓库内不含任何凭据、口令、内网地址或本机绝对路径。
- 证据截图与日志均可匿名复核：日志中的路径均为仓库相对路径。

## 许可

交付方保留署名权；委托方可内部自由使用、修改与二次分发。
