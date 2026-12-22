# 招商顾问速查卡（A4 双面 · 线索分级 / 跟进时限 / 报价审批）

会员空间平台「招商条线」分岗培训材料中的一页速查卡：正面给线索分级、官网线索时限与 8 个状态推进条件，背面给报价审批 4 级路径、房态预留、电子签 5 步与 AI 助理使用规则。交付物是可直接送印的 A4 双面 PDF，加一份可继续编辑的 PPTX 源文件；版式与文案的验收条件由仓内脚本自动断言。

卡片只讲流程与岗位，不载任何具体价格与折扣比例，涉及价格处统一写「见当期价目表」。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `dist/招商顾问速查卡-A4双面.pdf` | 打印稿，A4 纵向 2 页（正面 1/2、背面 2/2），可直接双面打印 |
| `dist/招商顾问速查卡-A4双面.pptx` | 可编辑源文件，PowerPoint / WPS / LibreOffice 均可改字改色 |
| `docs/evidence/front.png`、`docs/evidence/back.png` | 由 PDF 渲染的页面预览（150 dpi），用于快速核对版面 |
| `docs/checks/` 下的 `build.log`、`export.log`、`verify.log`、`render.log` | 构建、导出、自检与预览的真实命令输出 |

## 目录结构

```
├─ src/
│  ├─ content.py      全部业务文案（单一事实源：改字只改这里）
│  ├─ build_card.py   版式与渲染：厘米级坐标、表格、流程条、页眉页脚
│  ├─ export_pdf.py   PPTX → PDF（调用 LibreOffice headless）
│  ├─ verify_card.py  31 项验收断言（读成品 PPTX 与 PDF）
│  └─ render_png.py   可选：PDF → PNG 预览
├─ dist/              交付件
└─ docs/
   ├─ checks/         构建与自检日志
   └─ evidence/       页面预览图
```

## 环境要求

- Python 3.11 及以上
- `python-pptx` 1.0.x（构建）、`pypdf` 6.x（校验 PDF）
- LibreOffice 24.x（把 PPTX 导出 PDF；仅 `export_pdf.py` 需要）
- 可选：`PyMuPDF`（生成预览图）
- 字体：Microsoft YaHei（微软雅黑）。缺字体时系统会回退到其它中文字体，字宽会变，需重新目检版面

```bash
python -m pip install python-pptx pypdf
# 可选：python -m pip install pymupdf
```

## 运行与测试

```bash
python src/build_card.py            # 生成 dist/...pptx，并打印每页内容底线坐标
python src/export_pdf.py            # 生成 dist/...pdf（需 LibreOffice）
python src/verify_card.py           # 31 项断言，全绿退出码 0，有失败退出码 1
python src/render_png.py            # 可选：导出 docs/evidence/*.png
```

`export_pdf.py` 的 LibreOffice 查找顺序：环境变量 `SOFFICE_BIN` → PATH 上的 `soffice` / `libreoffice` → Windows / macOS / Linux 常见安装目录。找不到时以退出码 3 结束并提示安装。

`build_card.py` 会按字数估算每行高度并自己排版；若内容超出可打印区（页脚线 28.25cm），脚本以退出码 2 结束并指出页码，避免改完文案后静默压字。

## 验收自检（真实输出）

`python src/verify_card.py` 直接读成品 PPTX 与 PDF 断言，不读文案字典，因此改了版式而丢内容也会被抓到。当前 `docs/checks/verify.log` 的完整结果：

```
[PASS] S0-01 幻灯片数为双面 2 页: slides=2
[PASS] S0-02 页面为 A4 纵向 21.00 x 29.70 cm: size=21.00 x 29.70 cm
[PASS] AC1-01 正面分级表存在（表头含判断标准与跟进时限）且为表头加三级: rows=4
[PASS] AC1-02 三级依次为 A 级 / B 级 / C 级: levels=['A 级', 'B 级', 'C 级']
[PASS] AC1-03 每级都写了判断标准，且每行不少于 12 个字: criteria_chars=35,37,26
[PASS] AC1-04 A 级跟进时限为当天: A 级=当天跟进：当日 24:00 前完成首次有效触达并写入 CRM
[PASS] AC1-05 B 级跟进时限为 3 个工作日内: B 级=3 个工作日内首次跟进，此后每 7 天跟进一次
[PASS] AC1-06 C 级跟进时限为每月 1 次: C 级=每月 1 次：每月首个工作周内完成一次触达
[PASS] AC1-07 正面写明官网线索首次联系时限为 1 个工作日内: count_1workday=2
[PASS] AC1-08 正面列出 8 个线索状态及其推进条件: data_rows=8
[PASS] AC1-09 已到访状态的推进条件为须有到访记录: row=['已到访 Visited']
[PASS] AC1-10 方案中状态的推进条件为方案已发出: row=['方案中 Proposal']
[PASS] AC2-01 背面审批表为 4 级（表头加 4 行）: rows=5
[PASS] AC2-02 四级编号连续为 1 至 4: labels=['1 级 标准价', '2 级 权限内折扣', '3 级 超权限折扣', '4 级 特殊条款']
[PASS] AC2-03 每级都写明审批人岗位（含岗位名）: posts=无需审批（招商顾问本人提交） / 招商顾问本人 / 招商主管 / 法务专员（财务复核金额口径）
[PASS] AC2-04 四级情形与审批人岗位一一对应: per_row=[True, True, True, True]
[PASS] AC2-05 背面写明房态预留最长 7 天且到期自动释放: count_7day=3
[PASS] AC2-06 背面写明电子签合同 5 步: step_marks=5
[PASS] AC2-07 背面写明 AI 助理三条规则（复核队列 / 不得直接外发 / 不计算金额）: three_rules=all matched
[PASS] AC3-01 全卡不含具体价格与折扣比例数字: hits=0 by_kind={} sample=[]
[PASS] AC3-02 全卡不使用百分号字符: percent=0
[PASS] AC3-03 全卡统一以《当期价目表》指代价格: occurrences=7
[PASS] AC4-01 全部文字 run 都显式设定了字号: runs_without_size=0 runs=141
[PASS] AC4-02 源文件最小字号不小于 9pt: min_pt=9.00 runs=141
[PASS] AC4-03 不存在小于 9pt 的文字: below_9pt=0
[PASS] S0-03 所有形状都在页面范围内: overflow=[]
[PASS] PDF-01 PDF 打印稿为 2 页: pages=2
[PASS] PDF-02 每页为 A4 尺寸 595.3 x 841.9 pt: boxes=[(595.3, 841.9), (595.3, 841.9)]
[PASS] PDF-03 第 1 页渲染出正面内容（线索分级 / 线索状态）: chars=1213
[PASS] PDF-04 第 2 页渲染出背面内容（报价审批 / 电子签）: chars=1120
[PASS] PDF-05 打印稿同样不含价格与折扣比例数字: hits=[]
------------------------------------------------------------------------
checks=31 passed=31 failed=0
```

## 验收条件对照

| 验收条件 | 卡片落点 | 断言 |
| --- | --- | --- |
| 1. 正面列出 A、B、C 三级的判断标准与跟进时限 | 正面 ① 分级表：三条判断标准 + 当天 / 3 个工作日内 / 每月 1 次 | `AC1-01`~`AC1-06` |
| 2. 背面审批路径为 4 级，每级写明审批人岗位 | 背面 ④ 审批表：标准价 → 本人 → 主管 → 法务，逐级写岗位与留痕 | `AC2-01`~`AC2-04` |
| 3. 卡片中不出现具体价格与折扣比例数字 | 全卡价格一律指向《当期价目表》；无百分号、无货币符号、无「N 折」 | `AC3-01`~`AC3-03` |
| 4. 正文字号不小于 9pt（源文件检查） | 正文 10.6pt、表格 9.6–10.2pt、注释与页脚 9pt | `AC4-01`~`AC4-03` |

需求另要求：官网线索首次联系 1 个工作日内（正面 ②，`AC1-07`）、8 个线索状态推进条件（正面 ③，`AC1-08`~`AC1-10`）、房态预留最长 7 天到期自动释放（背面 ⑤，`AC2-05`）、电子签 5 步（背面 ⑥，`AC2-06`）、AI 助理三条规则（背面 ⑦，`AC2-07`）。

## 版式规范

- 页面：A4 纵向 21.0 × 29.7 cm，左右边距 1.1 cm，内容宽 18.8 cm，页脚线在 28.12 cm
- 字号：主标题 26pt，区块标题 13pt，正文 10.6pt，表格 9.6–10.2pt，注释与页脚 9pt（9pt 为下限，`AC4` 会拦住任何更小的字号）
- 色彩：墨绿 `#0E5E5E` 主色，A/B/C 级分别用红、琥珀、灰蓝，审批 4 级用绿、青、琥珀、红；正文墨色 `#1F2A30`
- 表格行高按「字数 ÷ 列宽」估算后自动给出，重建时若溢出会报错而不是压字

## 修改指引

1. 只改 `src/content.py` 的文案；版式代码不含业务措辞。
2. 依次运行 `build_card.py` → `export_pdf.py` → `verify_card.py`。
3. 若改文案后 `build_card.py` 报 `content overflows printable area`，说明该区块变高：缩短文案，或在对应 `table(...)` 调用里调小 `min_row_h` / `cell_pad`。
4. 想换配色或字体，改 `build_card.py` 顶部常量；换字体后务必重新渲染 PNG 目检（字宽不同会改变换行）。

## 已知限制

- PDF 由 LibreOffice 导出，与 PowerPoint 自带导出在字距与表格行高上可能有细微差异；送印前建议用 Acrobat 或打印机驱动再确认一次分页仍是 2 页。
- 字体固定为 Microsoft YaHei；未安装该字体的机器打开 PPTX 会回退字体，文字可能重新换行，属正常现象。
- 表格行高是估算值，不是 PowerPoint 的实际排版结果；`build_card.py` 只保证内容底线不越过页脚线，单元格内极长文案仍需人工目检。
- 卡片是培训材料，不含任何价格、价目表数据或系统实现；实际报价、审批与房态操作以平台系统与《当期价目表》为准。
- 未接入真实业务数据（本单无外部依赖），卡片中的状态名、字段名是平台约定的示例口径，后续如与系统字段不一致，改 `content.py` 重出即可。

## 数据与保密

- 全部企业、单元、人名均为虚构示例，不含任何真实个人信息或企业信息，卡片不含客户名称。
- 仓库内不含密钥、口令、令牌，也不含部署环境地址。
