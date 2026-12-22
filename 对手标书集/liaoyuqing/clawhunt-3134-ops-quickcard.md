# 运营专员速查卡（活动发布检查清单 / 当天与会后要点）

订单 #3134 · 【S4-TRAIN-007】会员空间平台 · 分岗培训材料。
一张 A4 双面速查卡：正面「活动发布前检查清单」20 项分 4 组；背面「活动当天与会后」，含签到异常处理 5 条、复盘必填指标 6 项、会后 48 小时内必做的 4 件事。正文字号不小于 9pt。

## 目录结构

    repo/
    ├─ source/
    │   └─ ops-quickcard.docx      # 可编辑 Word 源文件（生成脚本产物）
    ├─ dist/
    │   └─ ops-quickcard-A4.pdf    # A4 双面 PDF 打印稿
    ├─ scripts/
    │   ├─ generate.py             # 生成 docx 源文件（可复现）
    │   ├─ verify.py               # 自检脚本：项数/分组/字号断言
    │   └─ scan.py                 # 内容扫描：禁用词与密钥/地址特征
    ├─ docs/
    │   └─ checks/
    │       ├─ ac-states.log       # 逐条 AC 状态记录
    │       ├─ verify-run.log      # verify.py 实跑输出
    │       └─ scan.log            # scan.py 实跑输出
    └─ README.md

## 运行前提

- Python 3.11+
- python-docx（生成与读取 docx）
- pdfplumber（读取 PDF 字号，用于交叉校验）
- 生成 PDF 使用 LibreOffice 转换；本机若无独立 soffice，可用 DSH 的文档转换工具 document_convert 完成 docx→pdf

安装依赖：

    pip install python-docx pdfplumber

## 生成命令

    python scripts/generate.py

生成 source/ops-quickcard.docx。随后转 PDF：

    # 有 LibreOffice 时
    soffice --headless --convert-to pdf --outdir dist source/ops-quickcard.docx
    # 或用 DSH 文档工具把 source/ops-quickcard.docx 转为 pdf，另存为 dist/ops-quickcard-A4.pdf

## 验证命令

    python scripts/verify.py          # 全部通过打印 VERIFY_OK 并 exit 0
    python scripts/scan.py            # 无禁用词/密钥特征打印 SCAN_OK 并 exit 0

verify.py 的断言项：

| 断言 | 期望 |
| --- | --- |
| 正面检查清单项（以「☐ 两位序号」开头的行） | == 20 |
| 正面分组（以① ② ③ ④ 开头的行） | == 4 |
| 签到异常处理条数（该小节内「数字. 」行） | == 5 |
| 复盘必填指标（该小节内「☐ 指标 N：」行） | == 6 |
| 会后 48 小时事项（该小节内「数字. 」行） | == 4 |
| docx 正文最小字号 | >= 9pt |
| PDF 页数 | == 2（A4 双面） |
| PDF 字符最小字号 | >= 9pt |

## 字号与项数校验方法

- 项数：verify.py 读取 docx 段落文本，按正则「☐ 空格 两位序号」统计正面清单、按开头圆圈数字统计分组，背面各小节先用起止标记切段再按行首编号统计。
- 字号：先遍历 docx 所有 run 的 font.size 取最小值；再用 pdfplumber 读取 PDF 每个字符的 size 取最小值，两者都需 >= 9pt 才算通过。正文基准为 9pt，标题 11–15pt。

## 内容约束

- 全部为虚构示例，不含任何真实企业或个人信息，不出现客户名称。
- 字段名称对应演示系统「活动 → 新建活动」表单，用于内部培训。
