# 商机经理速查卡（S4-TRAIN-016）

A4 双面打印速查卡：正面是商机状态流转、关闭原因、停留时限与引荐前检查；
背面只有员工撮合流程 6 步、撮合证明条件与匹配 Agent 使用规则。

- 打印稿：`deck/quick-ref.pdf`（A4 纵向，2 页，可直接双面打印）
- 可编辑源文件：`deck/quick-ref.pptx`（16:9 关闭，页面即 A4，全部文本可直接改）
- 规则文字版：`docs/spec.md`

## 目录结构

```
.
├─ deck/
│  ├─ quick-ref.pptx      # 可编辑源文件（A4 210×297 mm，2 页）
│  └─ quick-ref.pdf       # 打印稿（由 pptx 导出）
├─ docs/
│  └─ spec.md             # 规则说明：状态流转、关闭原因、时限、检查项、6 步流程、Agent 规则
├─ scripts/
│  ├─ build_deck.py       # 用 python-pptx 从零生成 pptx
│  ├─ check_fonts.py      # 遍历所有 run，断言字号 ≥ 9 pt 并打印最小值
│  └─ verify.py           # 页面尺寸、页数、AC 文案、字号、越界等 15 项校验
└─ evidence/
   ├─ build.log           # 生成 pptx 的日志
   ├─ pdf-export.log      # 导出 PDF 的日志
   ├─ check-fonts.log     # 字号检查日志
   ├─ verify.log          # 综合校验日志
   ├─ page-1.png          # 正面渲染图（120 dpi）
   └─ page-2.png          # 背面渲染图（120 dpi）
```

## 环境要求

- Python 3.11（本机 3.11.9），`python-pptx==1.0.2`、`PyMuPDF==1.26.5`（仅校验用）
- LibreOffice 24.x（`soffice`），用于 pptx → pdf 导出
- Poppler `pdftoppm`（可选），用于把 PDF 转 PNG 预览
- 字体：Microsoft YaHei（Windows 自带）；文件内已把 latin / east-asian / complex-script 三类字体都显式设为该字体

安装依赖：

```bash
pip install python-pptx==1.0.2 pymupdf==1.26.5
```

## 生成与校验

```bash
# 1) 生成 pptx（会覆盖 deck/quick-ref.pptx）
python scripts/build_deck.py

# 2) 导出 PDF（必须带独立的 UserInstallation 目录，避免 LibreOffice profile 锁）
#    soffice -env:UserInstallation=file:///<临时目录>/lo_profile \
#           --headless --convert-to pdf --outdir deck deck/quick-ref.pptx

# 3) 字号下限（AC3）
python scripts/check_fonts.py

# 4) 综合校验（页数/尺寸/文案/字号/越界）
python scripts/verify.py
```

期望输出：`check_fonts.py` 打印 `RESULT: PASS` 且最小字号 9.5 pt；
`verify.py` 打印 `RESULT: PASS (15/15 checks)`，两者退出码均为 0。

预览图：

```bash
pdftoppm -png -r 120 deck/quick-ref.pdf evidence/page
```

## 验收项对照

| 验收项 | 实现位置 | 校验方式 |
| --- | --- | --- |
| 正面含 7 种商机状态流转图 | `deck/quick-ref.pptx` 第 1 页「一、七种商机状态流转」 | `scripts/verify.py` 检查 7 个状态名齐全、6 段向下箭头与虚线转关闭 |
| 正面含 4 种关闭原因 | 第 1 页「关闭原因（4 选 1，必填）」4 个独立选项 | `verify.py` 检查 4 个原因各自独立成块且可被检索 |
| 背面仅员工撮合流程正好 6 步 | 第 2 页「一、仅员工撮合流程」，编号 1–6 | `verify.py` 检查 6 步各出现一次、按序、无第 7 步 |
| 正文字号不小于 9 pt | 全部 99 个文本 run | `check_fonts.py` 断言最小 9.5 pt；`verify.py` 复核 |
| A4 双面 | 页面 210 × 297 mm，PDF 2 页 | `verify.py` 检查 pptx 与 PDF 页面尺寸 |

## 说明

- 文中组织、岗位、人名、编号均为虚构示例，不对应任何真实机构或个人。
- 卡片只放速查要点，完整条文见 `docs/spec.md`；两者不一致时以 `docs/spec.md` 为准。
- 不引入任何外部数据接口或统计 SDK，生成过程完全离线。