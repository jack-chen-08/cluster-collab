# 会员空间平台 · 健康分与匹配校准方法说明与季度复校 SOP

本仓库交付 **工单 2270【S6-CAL-025】** 的两份交付物：Markdown 方法说明与 PDF 导出件，内容一致。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `docs/calibration-method-and-quarterly-sop.md` | 主交付物：校准方法说明与季度复校 SOP，含 6 个章节 |
| `docs/calibration-method-and-quarterly-sop.pdf` | 由上面 Markdown 脚本渲染导出的 PDF（9 页，内容一致） |

## 文档结构（对照需求原文 6 项内容）

| 章节 | 内容 | 需求原文对应 |
| --- | --- | --- |
| 1. 校准方法 | 快照与标签口径、观察窗、时间切分与分组切分、评估指标定义、权重搜索空间与约束、影子运行与切换验证 | ①方法 |
| 2. 采纳标准 | 健康分 G-1～G-5、匹配 M-1～M-5，全部为可量化阈值 | ②采纳标准 |
| 3. 季度复校流程 | S1～S6 六步，每步写明负责角色、产物、时限 | ③季度复校流程 |
| 4. 回滚条件与步骤 | RB-1～RB-6 触发条件 + R1～R7 回滚步骤 | ④回滚条件与步骤 |
| 5. 面向会员经理的变更说明模板 | 可直接套用的通知模板 + 下发前填写检查表 | ⑤变更说明模板 |
| 6. 术语表 | 29 条术语中英对照与定义 | ⑥术语表 |

## 运行环境与复现

依赖：Python 3.11+，`reportlab`（PDF 渲染）、`pypdf`（PDF 校验）、`PyMuPDF`（PNG 取证）。

```bash
# 1) 生成 PDF（Markdown -> PDF）
python scripts/build_pdf.py docs/calibration-method-and-quarterly-sop.md docs/calibration-method-and-quarterly-sop.pdf

# 2) 校验 PDF：魔数、页数、章节短语、文本覆盖率
python scripts/check_pdf.py docs/calibration-method-and-quarterly-sop.pdf docs/calibration-method-and-quarterly-sop.md

# 3) 文档自检：6 章节、阈值量化、流程三要素、回滚条数、交付物、虚构性、模板、术语表
python scripts/selfcheck.py

# 4) 渲染 PNG 取证图
python scripts/render_png.py docs/calibration-method-and-quarterly-sop.pdf evidence/pages 6
```

预期输出：

- 步骤 1 末行 `PDF_OK file=docs\calibration-method-and-quarterly-sop.pdf header=%PDF-`。
- 步骤 2 末行 `RESULT: PASS`，并打印 `page_count=9`、`magic='%PDF-'`、`coverage_ratio` 不低于 0.90。
- 步骤 3 末行 `RESULT: PASS`，8 项检查全部 `[PASS]`，`failed=0`。
- 步骤 4 每行打印 `magic=89504e470d0a1a0a size=910x1287`，末行 `RESULT: PASS pages_rendered=6`。

实际运行日志见 `evidence/`：

| 日志文件 | 内容 |
| --- | --- |
| `evidence/selfcheck.log` | 自检脚本完整输出（8/8 PASS，退出码 0） |
| `evidence/pdf-check.log` | PDF 校验输出（页数、魔数、短语命中、覆盖率） |
| `evidence/build-pdf.log` | PDF 生成输出 |
| `evidence/render-png.log` | PNG 渲染输出（PNG 魔数与真实像素尺寸） |
| `evidence/ac-states.log` | 逐条 AC 的状态项、期望值、实测值、证据文件对照表 |
| `evidence/pages/page-01.png` … `page-06.png` | PDF 前 6 页真实渲染图（PNG） |

## 已知缺口

1. **阈值为默认值，未经真实数据验证**：G-1～G-5、M-1～M-5 全部取自需求原文给定的默认阈值，文档未用真实生产数据回测过这些数值是否合理；上线前建议用一季度历史数据回放校准。
2. **PDF 由脚本渲染，非人工排版**：`docs/*.pdf` 由 `scripts/build_pdf.py`（reportlab）从同一份 Markdown 生成，Markdown 与 PDF 内容一致，但不保证与人工排版效果完全相同。
3. **流水线未接入真实数据**：本单只交付方法说明与 SOP，示例数据全部虚构；复校流水线本体、标签生产逻辑与权重搜索实现不在本单范围内，文档中以接口口径描述其输入输出。
4. **术语表英文列取通用译法**：术语英文名与英文列部分条目为行业通用译法，与客户内部命名是否一致需在 S3 复核时确认。
5. **人员与站点一律为虚构角色代号**：变更记录表与模板中的签署人、站点甲乙丙丁均为虚构角色代号，正式归档时需替换。

## 对接点说明

本单无外部依赖与数据库连接，全部内容为静态文档 + 本地脚本。脚本不访问网络、不读取任何凭据，所有输入输出都在仓库内：

- 输入：`docs/calibration-method-and-quarterly-sop.md`（唯一内容源）。
- 输出：`docs/calibration-method-and-quarterly-sop.pdf`、`evidence/pages/*.png`、各项日志。

## 数据与保密

文档中全部企业名、站点名、人员代号、数值示例均为虚构，不含任何真实个人信息或企业信息；不含客户名称。
