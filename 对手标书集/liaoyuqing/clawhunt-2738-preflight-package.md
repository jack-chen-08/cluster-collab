# 上线物料印前检查与交付总包

一套可直接复跑的上线物料交付包：18 件物料（13 件印刷品 PDF、5 件数字媒介 SVG + PNG）、
4 个单色版（专色 / 刀版）、18 项印前检查、324 条逐件检查记录，以及五个可独立运行的校验脚本。
仓库里没有任何设计协作平台的链接，交付的是**源文件加校验脚本**：改一处源文件，重跑脚本，记录自动更新。

## 快速开始

```
python src/build.py            # 重新生成全部物料、清单与记录骨架
python checks/verify.py        # AC1 / AC2 / AC5 尺寸与结构核对，写 records/prepress-records.csv
python checks/qr_scan.py       # AC5 二维码解码与模块尺寸
python checks/check_filenames.py   # AC4 命名合规
python checks/compliance_scan.py   # AC3 品牌与个人信息扫描
python checks/sample-contents.py   # 逐件内容完整性
python src/package.py          # 清单 + 签核 + 99-archive 压缩包
```

每个脚本都以 `RESULT: PASS` 或 `RESULT: FAIL` 结尾，失败时返回退出码 1；
输出同时写入 `docs/checks/<name>.txt`，便于逐条核对。

## 目录

| 目录 | 内容 |
| --- | --- |
| `01-specs/` | 版式规格与物料索引 |
| `02-sources/` | 可编辑母版（PDF 印刷件 / SVG 数字件） |
| `03-print/` | 印刷就绪 PDF，`seps/` 下为专色版与刀版 |
| `04-export/` | 数字成品 PNG |
| `05-records/` | 建构记录、检查总览、清单、签核 |
| `99-archive/` | 每次发布的压缩包 |
| `delivery/` | `master-materials.csv`：18 行 × 12 列物料总清单 |
| `docs/` | 命名规范、印前检查表、标识替换指引、校验输出 |
| `records/` | 逐件检查记录、二维码扫码记录、品牌合规记录 |
| `checks/` | 五个校验脚本与两个反向对照件 |
| `src/` | 生成器（`spec.py` 物料规格、`render.py` 印刷件、`screen.py` 数字件、`build.py` 编排） |

## 验收项与证据

| 验收项 | 交付物 | 校验脚本 | 判定口径 |
| --- | --- | --- | --- |
| AC1 物料总清单覆盖全部类别、每行 12 字段齐全 | `delivery/master-materials.csv` | `checks/verify.py` | 12 列顺序固定、18 行、空格值 0、状态值在允许集合内、9 个类别由文件名类别码反推 |
| AC2 印前检查 ≥15 项且每件印刷物料有逐项记录 | `docs/prepress-checklist.md`、`records/prepress-records.csv` | `checks/verify.py` | 18 项检查 × 18 件物料 = 324 行，行集合与物料×检查的笛卡尔积完全一致 |
| AC3 品牌合规：无真实品牌 / 人名 / 地址 / 电话 / 邮箱 | `records/brand-compliance.csv` | `checks/compliance_scan.py` | 9 类模式扫描 18 件物料源文件与印刷件，命中 0；对照件必须命中 5 类 |
| AC4 命名 100% 合规 | `docs/naming-convention.md` | `checks/check_filenames.py` | 40 个物料文件全部匹配命名规则，无未登记与孤立文件，版本一致 |
| AC5 二维码替换为可扫码测试码并有扫码记录 | 各物料成品 | `checks/qr_scan.py`、`checks/verify.py` | 18/18 解码成功且内容等于约定链接，模块 ≥4px（印刷件另需 ≥0.34mm），2px/模块对照件被拦下 |

## 校验是怎么做的

不是目测，而是从成品文件反读数值：

- 尺寸与出血：`pypdf` 读 `MediaBox` / `TrimBox`，四边出血分别计算，与清单声明值比对。
- 分辨率：`fitz` 取置入图片的像素宽高与实际摆放尺寸，反算每英寸像素数。
- 字体：遍历 `/Font`、`/FontDescriptor`、`/DescendantFonts`，统计 `FontFile*` 是否存在；只统计内容流真正用 `Tf` 选中并出字的字体。
- 单色黑：解析内容流颜色算子，统计出字前的填充色，四色黑必须为 0、单黑必须 >0。
- 安全边距：`fitz` 文本块与图片框到成品线的距离，逐页取最小值。
- 专色 / 刀版：读页面 `/ColorSpace` 里的 Separation 名称，并核对 `03-print/seps/` 下确有单色版。
- 二维码：从成品文件栅格化后用 OpenCV 解码，模块尺寸由解码框除以模块数得到。
- 数字件：解析 SVG 文本节点，用字体度量算出每行宽度，检查右边界与安全边距。

## 反向对照

`checks/fixtures/` 下有两个故意做错的对照件：

- `defect-rgb-nobleed-v1.pdf`：RGB 图片、无出血、低分辨率。
- `low-module-qr-v1.png`：每模块 2px 的二维码。
- `planted-text-v1.pdf`：植入 5 处真实风格的公司名、人名、地址、电话、邮箱。

合规扫描必须在对照片上命中 5 类，二维码检查必须把 2px/模块对照件判为不合格，
否则脚本自己判 FAIL——这排除了“检查恒为通过”的可能。

## 环境

- Python 3.11，依赖 `pypdf`、`PyMuPDF`、`Pillow`、`reportlab`、`qrcode`、`opencv-python`。
- 字体：`assets/fonts/` 下的思源黑体（SIL Open Font License），由 `src/render.py` 注册并嵌入 PDF。
- 全部生成过程离线可复跑，不需要任何在线服务。

## 数据说明

全部文字、编号、日期、机构名均为虚构示例，品牌名统一写作「会员空间平台」；
二维码指向保留测试域名 `example.invalid` 下的路径，不指向任何真实站点。

## 边界

- 印刷件按 300dpi（大幅面 150dpi）生成，未做实际打样与色差测量，颜色以 CMYK 数值为准。
- 专色只保证单色版与 Separation 名称正确，实际墨色需印厂按色卡确认。
- 数字件为 72dpi 成品与可编辑 SVG，未覆盖暗色模式与多语言排版。
