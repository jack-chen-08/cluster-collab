# 3180 · S4-TRAIN-026 运营主管速查卡

会员空间平台「运营主管速查卡」：A4 双面速查卡 PDF + A4 竖版可编辑源文件（PPTX）。
本仓库是确定性、可复现的小工程：全部卡片内容只来自唯一结构化数据源
content/card.yaml，PDF 与 PPTX 都从它渲染，验收脚本也从它核对页面文本，
防止「数据源有、PDF 没有」。

## 目录结构

    repo/
    |-- content/
    |   +-- card.yaml          唯一结构化数据源（正面 5 类审批、L1 四项检查、AI 三条边界；
    |                          背面 3 类风险、L1/L2/L3 检查表、三级干预）
    |-- scripts/
    |   +-- generate_card.py   确定性生成脚本：渲染 PDF + PPTX
    |   +-- verify.py          验收脚本：每条 AC 一个可执行断言
    |-- tests/
    |   +-- test_card.py       pytest 用例
    |-- output/
    |   +-- card.pdf           A4 双面速查卡（正反面各一页）
    |   +-- card.pptx          A4 竖版可编辑源文件（两页）
    +-- README.md

## 运行环境

Windows + Python 3.11，依赖：PyYAML、reportlab、python-pptx、PyMuPDF、pytest。
中文字体使用系统 msyh.ttc / msyhbd.ttc（缺失时回退 reportlab 内置 CJK 字体），
PDF 内嵌字体，中文可被提取。

## 一条命令跑通

    python scripts/generate_card.py ; python scripts/verify.py

## 分步命令

1. 生成产物（确定性，无随机、无时间戳，同一数据源重复运行结果一致）：

       python scripts/generate_card.py

2. 验收（逐条打印 AC1..AC14 的 PASS/FAIL，末尾打印 SUMMARY；任一 FAIL 退出码 1）：

       python scripts/verify.py

3. 单元测试：

       python -m pytest -q

## 验收标准对照

| AC | 判据 | 对应实现 |
| --- | --- | --- |
| AC1 | 正面 5 类审批各写明审批要点与时限 | card.yaml front.approvals（5 类，每类 points + sla） |
| AC2 | 背面认证评估检查表覆盖 L1/L2/L3，每级 3–4 项 | card.yaml back.certification |
| AC3 | 正文字号不小于 9pt（源文件检查） | verify.py 断言 PDF 与 PPTX 最小字号 ≥ 9.0 |

## 硬口径

- 全卡不出现任何金额数字：verify.py 用 \d+\s*(元|万元|美元|USD|%?) 扫描，本卡连「元」字都不出现。
- 正面 5 类审批、L1 四项检查、AI 三条边界；背面 3 类风险 + 升级条件、三级检查表、三级干预，
  均由 verify.py 从 card.yaml 解析后核对 PDF 文本，而不是硬编码字符串。
- 输出全部为虚构内容，不含任何真实企业名、人名、主机名、IP、密钥或手机号。
