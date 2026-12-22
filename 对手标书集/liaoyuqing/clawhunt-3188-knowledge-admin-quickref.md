# 知识管理员速查卡（S4-TRAIN-030）

A4 双面速查卡：正面讲条目入库与出处标注，背面讲到期复审、SOP 小改大改判断与 AI 萃取内容复核。
适用岗位：知识管理员。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `card/kb-admin-quickref-A4-v1.0.pdf` | A4 竖版双面打印稿（2 页，可直接送印） |
| `card/kb-admin-quickref-A4-v1.0.pptx` | 可编辑源文件（python-pptx 生成，2 页 PPTX） |
| `docs/screens/front.png` | 正面渲染图（2480 × 3508 px，A4 @ 300 dpi） |
| `docs/screens/back.png` | 背面渲染图（2480 × 3508 px，A4 @ 300 dpi） |
| `tools/build_card.py` | 生成 PPTX 的脚本（内容、排版、字号全部在此定义） |
| `tools/export_card.py` | 导出 PDF 与两面 PNG 的脚本 |
| `tools/check_card.py` | 机检脚本（AC1/AC2/AC3 + 负向对照） |
| `tools/run_checks.py` | 跑机检与负向对照并落盘日志 |
| `docs/checks/check-card.log` | 机检真实输出（含正向与负向两次运行的末行与退出码） |
| `docs/checks/export.log` | PDF/PNG 导出日志（记录实际使用的导出后端） |
| `docs/evidence/ac-states.log` | 机器可读的逐条 AC 状态表（期望值 / 实测值 / 证据文件） |

仓库地址：<https://github.com/liaoyuqing/clawhunt-3188-knowledge-admin-quickref>

## 内容结构

正面（第 1 面）

1. 条目入库 6 步：选择目录 → 填写元数据 → 撰写正文 → 标注出处 → 设置可见范围与有效期 → 提交审核
2. 出处标注格式：4 类来源（SOP / 会议纪要 / 决策日志 / 外部公开资料）+ 来源名称 + 日期，附标注模板与 4 个完整示例
3. 必填元数据 5 项：标题、适用岗位、可见范围、有效期、负责人

背面（第 2 面）

4. 到期复审 3 种处理：续期 / 修订 / 归档，每种写明判断条件
5. SOP 小改 / 大改判断表：是否改变步骤顺序 / 责任岗位 / 对外口径，三行两列
6. AI 萃取内容复核清单 5 项 + 三条纪律（AI 输出进复核队列、不得直接对外发送、AI 不计算金额）

## 运行与复现

环境：Python 3.11，依赖 `python-pptx`（生成与机检）、`pymupdf`（可选，用于读取 PDF 页数与页面尺寸）。
导出 PDF 另需本机装有 LibreOffice（`soffice`）或 Microsoft PowerPoint 桌面版。

```bash
# 1) 生成 PPTX（可编辑源文件）
python tools/build_card.py

# 2) 导出 PDF 打印稿 + 两面 PNG
python tools/export_card.py

# 3) 机检（AC1 / AC2 / AC3）
python tools/check_card.py

# 4) 机检 + 负向对照，并落盘完整日志
python tools/run_checks.py
```

机检末行格式固定，便于评审核对：

```
RESULT: PASS steps=6 checklist=5 min_font_pt=9.5
```

退出码：0 = 全部通过，1 = 有检查项不通过，2 = 无法读取输入文件。

### 负向对照

```bash
python tools/check_card.py --negative-control
```

该命令复制一份成品 PPTX，把其中一个 run 的字号改成 8pt，再对自己跑一遍机检；
预期内层机检退出码为 1，末行为 `RESULT: FAIL steps=6 checklist=5 min_font_pt=8.0`。
篡改后的副本保存在 `docs/checks/negative-control-8pt.pptx`，它只是对照样张，不是交付物。

## 排版规格

| 项目 | 取值 |
| --- | --- |
| 纸张 | A4 竖版 210 × 297 mm |
| 页边距 | 13 mm |
| 页数 | 2 页（正面 / 背面各自独立成页） |
| 大标题 | 22 pt |
| 小节标题 | 13 pt |
| 正文 | 10.5 pt |
| 表格 | 9.5 pt |
| 页脚 | 9.5 pt：版本 v1.0 ｜ 适用岗位：知识管理员 ｜ 生效日期 |
| 全局最小字号 | 9.5 pt（机检实测 min_font_pt=9.5，阈值 9.0） |

## 验收对应

| AC | 要求 | 机检断言 | 证据 |
| --- | --- | --- | --- |
| AC1 | 正面条目入库流程正好 6 步 | `front_steps` 形状内的编号条目计数 = 6，编号序列 = [1..6]，且 6 个步骤名按要求顺序出现 | `docs/checks/check-card.log` |
| AC2 | 背面 AI 萃取复核清单正好 5 项 | `back_review` 形状内的编号条目计数 = 5，编号序列 = [1..5]，5 个复核项按要求顺序出现；并单独断言「进复核队列 / 不得直接对外发送 / 不计算金额」三条附注存在 | `docs/checks/check-card.log` |
| AC3 | 正文字号不小于 9pt（源文件检查） | 遍历 PPTX 每一个 run 的 `sz`（1/100 pt），断言最小值 ≥ 900，并输出最小字号所在的页与形状 | `docs/checks/check-card.log` |

## 导出后端说明

`tools/export_card.py` 按顺序尝试：先 LibreOffice 无头模式（`soffice --headless --convert-to pdf`），
本机没有 LibreOffice 时回退 PowerPoint COM 自动化；两者都不可用时脚本打印明确错误并以退出码 2 结束，不产出半成品。
本次实际使用的后端记录在 `docs/checks/export.log`。

## 内容说明

- 全部组织名、来源名、文件名、文号均为虚构样例；外部公开资料示例使用保留域名 `example.invalid`，不含任何真实站点、企业或个人。
- 卡片讲的是会员空间平台的知识库运营动作，本身不涉及服务端实现。

## 已知边界

- PDF 与 PNG 在交付者本机导出（PowerPoint COM），不同机器的字体替换可能带来极小的行距差异，文字内容不受影响。
- 字号检查针对源文件 PPTX 的 run 属性，不对 PDF 内字形做二次测量；PDF 内文字由同一份 PPTX 渲染，两者内容一致。
- 复核清单与三条纪律的措辞按培训材料口径撰写，具体审批流以客户内部制度为准。
