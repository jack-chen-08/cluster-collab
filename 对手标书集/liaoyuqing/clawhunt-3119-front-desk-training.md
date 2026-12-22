# 会员空间平台 · 前台接待岗入职培训课件

本仓库是工单 3119 的交付物：一套面向前台接待岗的入职培训课件（授课约 90 分钟，共 29 页幻灯片，每页附讲师备注），含 PPTX 源文件、PDF 导出、线框示意图源文件与自检脚本。

## 交付物

| 路径 | 说明 |
| --- | --- |
| `output/前台接待岗入职培训课件.pptx` | PPTX 源文件（29 页，每页含讲师备注） |
| `output/前台接待岗入职培训课件.pdf` | PDF 导出（由 `export_pdf.py` 调用本机 PowerPoint 自动化生成，29 页） |
| `output/preview/slide-01.png` … `slide-29.png` | 每页 PNG 预览（由 PDF 渲染） |
| `assets/wireframe_visitor_registration.png` | 访客登记流程线框示意图 |
| `assets/wireframe_reservation_verify.png` | 预约核验流程线框示意图 |
| `assets/wireframe_event_checkin.png` | 活动签到流程线框示意图 |
| `assets/wireframe_pad_home.png` | 前台接待 Pad 首页布局线框示意图 |
| `build_deck.py` | 生成课件与全部线框示意图的源码（python-pptx + Pillow） |
| `deck_content.json` | 全部页面文案与讲师备注的结构化内容 |
| `export_pdf.py` | 将 PPTX 导出为 PDF 的脚本（soffice 优先，回退 PowerPoint COM） |
| `precheck_deck.py` | 自检脚本，逐条校验验收标准，并写出 `docs/checks/ac_selfcheck.txt` |
| `render_preview.py` | 用 PDF 渲染每页 PNG 预览 |
| `docs/checks/ac_selfcheck.txt` | 自检脚本原始输出日志（UTF-8） |

## 运行与测试方法

环境：Python 3.11，依赖 `python-pptx`、`Pillow`、`PyMuPDF`；PDF 导出另需 `pywin32`（本机 PowerPoint 自动化）或安装了 LibreOffice。

```
pip install python-pptx Pillow PyMuPDF pywin32
python build_deck.py      # 生成 output/前台接待岗入职培训课件.pptx 与 assets/ 四张线框图
python export_pdf.py      # 导出 PDF（soffice 优先，回退 PowerPoint COM；失败会明确提示）
python precheck_deck.py   # 逐条自检，末行输出 RESULT: PASS/FAIL，日志写入 docs/checks/ac_selfcheck.txt
python render_preview.py  # 将 PDF 每页渲染为 output/preview/slide-NN.png
```

PDF 为脚本可复现产物：`python export_pdf.py` 全自动完成导出，无需手工操作。

## 验收自检

`precheck_deck.py` 覆盖全部验收标准：

- AC1：读取 PPTX，统计页数（25–30），逐页检查讲师备注非空。
- AC2：断言 8 个章节标题各至少出现在一页；并对目录页按版面位置逐行解析「章节名 + 页码」，断言 8 个章节与案例走查均列出页码，且所列页码确实指向包含该章节的页面。
- AC3：断言访客登记、预约核验、活动签到三张线框示意图页与对应 PNG 源文件均存在（另有首页布局图）。
- AC4：扫描全部幻灯片文本，断言出现「示例科技有限公司」「访客甲（虚构）」，且含「线框示意图 / 非真实截图」声明，无真实截图标识。

最近一次运行结果：`RESULT: PASS 页数=29 图片页=4`（完整输出见 `docs/checks/ac_selfcheck.txt`）。

## 内容结构（29 页）

1. 封面
2. 课程目标与学习地图
3. 目录（列出 8 章与案例走查页码）
4. 前台接待 Pad 首页布局（线框示意图：4 个大按钮、右上角当日到访预约数、右下角接待助理入口）
5–8. 第一章 岗位职责与服务标准（迎宾、参观讲解与需求初判、投诉受理）
9–10. 第二章 空间与设施讲解要点（6 类虚构空间、参观动线与话术）
11–14. 第三章 访客登记流程（字段规范 + 线框示意图）
15–17. 第四章 预约核验（三种状态与确认到访 + 线框示意图）
18–20. 第五章 活动签到（三种结果与处理 + 线框示意图）
21–22. 第六章 需求初判与转交
23–24. 第七章 认证 L1 能做与不能做
25–26. 第八章 新人导师与接待助理的用法（AI 复核队列、不算金额、价格以价目表为准）
27–28. 案例走查：访客甲（虚构）到访示例科技有限公司
29. 课程总结与考核要点

## 数据与保密

全部示例企业、人物、事件均为虚构：示例企业统一为「示例科技有限公司」，访客统一为「访客甲（虚构）」。所有界面均为自绘线框示意图，不含任何真实系统截图，不含任何真实个人信息或企业信息。
