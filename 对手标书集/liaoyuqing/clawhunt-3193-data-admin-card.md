# 会员空间平台 · 数据管理员速查卡（S4-TRAIN-036 / 3193）

A4 双面（2 页）打印速查卡，面向前台数据管理员的日常操作：批量导入与校验错误修正、查重合并与撤销、导出审批、脱敏规则、AI 清洗建议边界。界面名称统一使用虚构的「数据」菜单。

| 正面 | 背面 |
| --- | --- |
| ![正面](docs/preview/page1.png) | ![背面](docs/preview/page2.png) |

## 交付物

| 文件 | 说明 |
| --- | --- |
| `build/3193-data-admin-card.docx` | 可编辑源文件（Word），原生表格与文字，无图片、无文本框 |
| `build/3193-data-admin-card.pdf` | 打印稿，A4 纵向 2 页（正面 / 背面），文字可复制 |
| `scripts/build_card.py` | 生成 docx 的脚本（python-docx），可重跑复现 |
| `scripts/verify_card.py` | 自检脚本，17 项断言，末行输出 `CARD_CHECK_OK` |
| `docs/checks/verify_card.log` | 自检原始输出 |
| `docs/preview/page1.png`、`page2.png` | 150 dpi 预览图 |

## 打开与编辑

- Word 2016+ 或 WPS 直接打开 `build/3193-data-admin-card.docx`；全部内容为段落与表格，没有自动缩放、嵌套文本框或图片。
- 修改文案：直接在表格单元格里改字；表格行高会随文字自动调整，若新增行请保持正文 10pt、脚注 9pt。
- 产品菜单名可在 Word 中全局替换「数据 > 」前缀（例如换成实际的一级菜单名），不影响版式。
- 重新导出 PDF：

```bash
# LibreOffice（Windows 自带 soffice.com 即可）
soffice --headless --convert-to pdf --outdir build build/3193-data-admin-card.docx
```

  或 Word 中「另存为 → PDF」，页面设置保持 A4、缩放 100%。

## 版面规格

- 纸张：A4 纵向 210 × 297 mm；页边距上 11 / 下 9 / 左右 12 mm；共 2 页。
- 字体：微软雅黑（Windows 内置），全部文字显式指定字号，不依赖样式继承。
- 字号：主标题 17pt、分区标题 12pt、表头与正文 10pt、脚注与口径说明 9pt；最小 9pt。
- 表格列宽（mm）：
  - 导入 5 步 / 查重 6 步：12 / 58 / 116
  - 8 类校验错误：# 8、错误类型 32、报错文案 66、修正方法 80
  - 导出审批：26 / 160；脱敏规则：18 / 48 / 42 / 78

## 内容结构

- 正面：① 批量导入 5 步（下载模板 → 填写 → 上传 → 查看校验报告 → 修正失败行后重传）；② 8 类常见校验错误（手机号格式、统一社会信用代码校验位、枚举值、日期格式、必填项、文件内重复行、字段超长、文件编码），每条含典型报错文案与修正方法。
- 背面：③ 查重合并 6 步 + 30 天撤销时限；④ 导出审批四要素（谁能申请 / 谁审批 / 文件有效期 / 文件水印）；⑤ 脱敏规则（手机号、微信号、证件号的默认打码与例外）；⑥ AI 清洗建议三条边界（进复核队列、不得直接对外、不计算金额）。

## 自检

依赖 Python 3.11、`python-docx`、`PyMuPDF`：

```bash
pip install python-docx pymupdf
python scripts/verify_card.py
```

脚本逐项断言并在末行输出 `CARD_CHECK_OK`（任一失败则为 `CARD_CHECK_FAILED` 且退出码 1），完整输出同时写入 `docs/checks/verify_card.log`。断言范围：

| # | 检查 | 判据 |
| --- | --- | --- |
| 1 | 文件存在 | docx 与 pdf 均可读 |
| 2 | 纸张 | docx 页面 210 × 297 mm |
| 3 | 字号显式 | 可见 run 全部有显式字号 |
| 4 | 最小字号 | 源文件最小字号 ≥ 9pt |
| 5–8 | PDF 版面 | 页数 = 2；每页 595 × 842 pt（±2）；文本可提取 |
| 9 | PDF 字号 | 排版后 span 最小 9pt |
| 10 | 导入 5 步 | 步骤表 5 行且顺序正确 |
| 11 | 8 类错误 | 8 行齐全且修正列非空 |
| 12 | 查重 6 步 | 6 行且含「30 天」「撤销」 |
| 13 | 导出审批 | 四要素齐全 |
| 14 | 脱敏 | 手机号 / 微信号 / 证件号三行及打码示例格式 |
| 15 | AI 规则 | 复核队列、不得直接对外、不计算金额 |
| 16 | 合规 | 无真实企业名、无未打码手机号/证件号/邮箱、无密钥 |
| 17 | 分页 | 正面只有导入与校验，背面只有查重及之后章节 |

## 复现构建

```bash
python scripts/build_card.py
soffice --headless --convert-to pdf --outdir build build/3193-data-admin-card.docx
python scripts/verify_card.py
```

`build_card.py` 负责页面尺寸、页边距、表格列宽、字号与配色；改动后重跑即可得到同版式的 docx。

## AC 对照

| AC | 要求 | 落点 | 证据 |
| --- | --- | --- | --- |
| 1 | 正面 8 种校验错误，每种有修正方法 | 正面 ② 表，8 行「错误类型 ｜ 典型报错文案 ｜ 修正方法」 | `docs/checks/verify_card.log` 的 `front.8_errors_with_fix` |
| 2 | 背面脱敏表覆盖手机号、微信号、证件号 | 背面 ⑤ 表，含默认打码、示例、例外 | `back.masking_3_fields`，示例 138****5678、wxid_a****、110101********1234 |
| 3 | 正文字号不小于 9pt（源文件） | 全文件 run 显式字号 | `docx.min_font_ge_9pt`，min_font_pt=9.0，正文 10pt |

## 数据与合规

卡片中的企业名、单号、手机号、证件号全部为虚构演示数据（如 138****5678、wxid_a****、110101********1234），不含任何真实个人信息或企业信息；仅用于内部培训与排版演示。
