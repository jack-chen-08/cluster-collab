# 知识管理员培训课件（知识库结构、条目质量、SOP 版本与题库审定）

一套可直接授课的知识管理员培训材料：29 页课件、逐页讲师备注、PDF 版与 9 张线框示意图源文件。
课件内容对应 8 个章节、90 分钟授课，覆盖条目 5 种状态、3 种可见范围、4 条质量标准、SOP 小改与大改、
题库双审定与知识萃取复核队列。全部界面、企业名、人名、编号与日期均为虚构示例。

## 交付物

| 文件 | 说明 |
| --- | --- |
| release/knowledge-admin-training-3181.pptx | 课件源文件，29 页，每页含讲师备注 |
| release/knowledge-admin-training-3181.pdf | 同版 PDF，29 页，用于打印与分发 |
| speaker-notes/speaker-notes.md | 讲师备注逐页导出，可直接打印给讲师 |
| docs/wireframes/wf-01 至 wf-09.png | 9 张线框示意图，16:9，纯矢量绘制 |
| wireframes/wireframes.py | 线框示意图源文件（matplotlib） |
| generator/deck_content.py | 课件内容与讲师备注的单一数据源 |
| generator/build_deck.py | 生成 PPTX 的脚本 |
| generator/export_pdf.py | 调用本机 PowerPoint 导出 PDF |
| generator/export_notes.py | 从 PPTX 导出讲师备注 Markdown |
| scripts/verify_pptx.py | 一键校验脚本，逐条对应 AC1 至 AC4 |

## 环境与依赖

- Python 3.11 及以上
- python-pptx 1.0.2、matplotlib 3.10、Pillow 13（生成课件与线框图）
- pywin32（仅 Windows 导出 PDF 时需要，没有 Office 可跳过，PPTX 本身即为源文件）

安装：

    python -m pip install -r requirements.txt

## 一键复现

    python wireframes/wireframes.py --out docs/wireframes
    python generator/build_deck.py
    python generator/export_notes.py
    python generator/export_pdf.py
    python scripts/verify_pptx.py

前四条命令重新生成线框图、PPTX、讲师备注与 PDF；最后一条做全量校验，输出
docs/checks/verify.log 与 docs/checks/ac-evidence.log，全部通过时退出码为 0。

校验脚本读取的是真实 PPTX 文件，不复用生成脚本里的数据结构，因此能发现内容与产物不一致的情况。

## 目录结构

    generator/            课件内容、生成脚本、PDF 与备注导出
    wireframes/       线框示意图源文件（matplotlib）
    scripts/          校验脚本
    release/             PPTX、PDF 与页级清单 deck-manifest.json
    speaker-notes/    讲师备注 Markdown
    docs/wireframes/  线框图 PNG
    docs/checks/      校验日志与 AC 证据

## 逐条验收对照

### AC1 课件 25 至 30 页，每页都有讲师备注

- 入口：release/knowledge-admin-training-3181.pptx
- 实测：29 页；29 页全部有备注，最短 100 字，合计 3476 字（数字由 scripts/verify_pptx.py 现算）
- 证据：docs/checks/verify.log 的 C1 与 C2 两项；docs/checks/ac-evidence.log 第 1 行

### AC2 5 种条目状态与 3 种可见范围逐一说明

- 状态：草稿、待审、已发布、待复审、已归档，各有一页专页（第 17 至 21 页），
  另有第 16 页的流转线框图作为总览
- 可见范围：全员、指定岗位、指定人，各有一页专页（第 12 至 14 页），
  另有第 15 页的编辑页线框图展示三种范围的选中状态
- 证据：docs/checks/verify.log 的 C3 与 C4 两项

### AC3 条目质量标准不少于 4 条，每条配 1 个虚构正例与 1 个反例

- 四条标准：有出处、有适用岗位、有有效期、一条只讲一件事，各占一页（第 8 至 11 页）
- 每页左栏为正例（虚构），右栏为反例（虚构），页脚给出该条的落地动作
- 证据：docs/checks/verify.log 的 C5 项，逐条列出正例段与反例段的字数

### AC4 8 个章节均有对应页面，目录页列出页码

- 章节首页：第 1 章第 4 页、第 2 章第 6 页、第 3 章第 8 页、第 4 章第 12 页、
  第 5 章第 16 页、第 6 章第 23 页、第 7 章第 25 页、第 8 章第 27 页
- 目录页（第 3 页）列出 8 章与页码，校验脚本解析目录条目并与章节首页逐条比对
- 证据：docs/checks/verify.log 的 C6 与 C7 两项

## 线框示意图

9 张线框图全部由 wireframes/wireframes.py 用 matplotlib 绘制，无外部图片素材，可改参数重新生成。

![知识库列表与目录树](docs/wireframes/wf-01-knowledge-list.png)

| 文件 | 画面 |
| --- | --- |
| wf-01-knowledge-list.png | 知识库列表：左侧空间与目录树，右侧条目表格与 5 种状态徽章 |
| wf-02-ai-answer.png | 员工 AI 助手回答与出处卡片 |
| wf-03-naming.png | 目录树四层结构与命名规则正反例 |
| wf-04-visibility.png | 条目编辑页的三种可见范围与敏感信息提示 |
| wf-05-state-flow.png | 5 种状态流转与三条硬规则 |
| wf-06-review-reminder.png | 待复审工作台与到期前 14 天提醒 |
| wf-07-sop-version.png | SOP 版本历史、小改与大改判定、变更通知 |
| wf-08-quiz-review.png | 题库列表与三级审定链 |
| wf-09-extract-queue.png | 知识萃取复核队列与四条红线 |

## 数据与保密

- 所有企业名、人名、编号、日期、金额均为虚构示例，不指向任何真实主体
- 仓库内不含任何密钥、口令或访问凭据，配置一律不写死
- 课件中不出现任何客户名称与本机路径

## 已知限制

- PDF 由本机 PowerPoint 导出，非 Office 环境只能得到 PPTX，需要时可用其他工具转换
- 课件中的界面为线框示意图，不是可交互原型，也没有真实后端接口
- 校验脚本只覆盖结构与内容要点，不评价授课效果与文字风格
