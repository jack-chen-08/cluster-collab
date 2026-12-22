# 前台接待 Pad · 操作录屏脚本（6 段）

面向商务会员空间前台接待岗的录屏脚本：6 段镜头表（画面、操作、旁白全文、字幕要点、时长秒数）+ 虚构演示数据清单，Markdown 为源，另导出同源 DOCX 与 PDF 供录制与培训分发。全部数据为虚构，界面名称按工单原文书写。

## 交付物在哪

| 产物 | 路径 | 说明 |
| --- | --- | --- |
| 脚本源文件（目录与设备检查） | scripts/frontdesk-pad/index.md | 6 段索引、时长合计、录制前设备准备、录制约束 |
| 6 段镜头表 | scripts/frontdesk-pad/segment-01.md 至 segment-06.md | 每段一张表，表头 序号 / 画面 / 操作 / 旁白全文 / 字幕要点 / 时长(秒) |
| 虚构演示数据 | scripts/frontdesk-pad/demo-data.md | 3 个访客、2 个预约、1 场活动，逐行标注虚拟=是 |
| 结构校验器 | scripts/frontdesk-pad/verify_script.py | 通过打印 SCRIPT_CHECK_OK，失败打印 FAIL segment=… shot=… reason=… |
| Word 导出 | docs/exports/frontdesk-pad.docx | 由 Markdown 生成，不手工维护 |
| PDF 导出 | docs/exports/frontdesk-pad.pdf | 由 DOCX 经 LibreOffice headless 转换，18 页 |
| 页预览图 | docs/preview/page-01.png 至 page-18.png | PDF 每页 110 dpi 截图 |
| 机检证据 | docs/checks/checks.log | 固定列 AC / 状态项 / 期望值 / 实测值 / 证据文件 |
| 反向对照 | docs/checks/red_cases.log 与 red_*.log | 4 个故意改坏的副本，校验器必须变红 |

## 依赖与运行环境

| 项 | 版本要求 | 用途 |
| --- | --- | --- |
| Python | 3.11 及以上（实测 3.11.9） | 校验器、DOCX 生成、预览渲染 |
| python-docx | 1.2.0（实测） | 生成 DOCX |
| PyMuPDF (fitz) | 1.26.5（实测） | 渲染页预览、读取 PDF 文本 |
| LibreOffice | 本机安装的 soffice（可选） | DOCX 转 PDF；不装则跳过 PDF 与预览两步 |

无数据库、无缓存、无网络请求、无第三方 SDK：脚本与校验器只读本地 Markdown 文件。界面本身是虚构的，不需要真实后台账号。

安装：

```
pip install python-docx PyMuPDF
```

## 运行与校验

在仓库根目录依次执行：

```
python scripts/frontdesk-pad/verify_script.py
python scripts/make_checks.py
python scripts/build_docx.py
soffice --headless --convert-to pdf --outdir docs/exports docs/exports/frontdesk-pad.docx
python scripts/render_preview.py
```

## 预期输出

verify_script.py（实测退出码 0）：

```
segment=1 seconds=160
segment=2 seconds=155
segment=3 seconds=165
segment=4 seconds=225
segment=5 seconds=150
segment=6 seconds=175
shots_total=38 shots_filled=38
shots_per_segment=1:6 2:6 3:6 4:7 5:6 6:7
demo visitors=3 bookings=2 events=1
SCRIPT_CHECK_OK
```

make_checks.py（实测退出码 0，打印 CHECKS_OK）：

```
red_case=drop_segment03_shot4 exit=1 ...
red_case=blank_duration_segment05_shot3 exit=1 ...
red_case=drop_segment03_invalid_code_text exit=1 ...
red_case=drop_visitor_V03 exit=1 ...
checks_log_rows=17
red_cases=4 red_all_failed=True
CHECKS_OK
```

build_docx.py 打印 DOCX_OK 与实际字节数；render_preview.py 逐页打印 page=NN 与字符数，最后打印 PREVIEW_OK pages=16。

## 逐条测试与预期输出

| 用例 | 命令 | 预期输出 | 实测 |
| --- | --- | --- | --- |
| 结构全量 | python scripts/frontdesk-pad/verify_script.py | 末尾 SCRIPT_CHECK_OK，退出码 0 | 通过，退出码 0 |
| 段数与时长 | 同上，看 segment=N seconds= | 6 行，每行 120 至 240 | 160/155/165/225/150/175 |
| 五列齐全 | 同上，看 shots_total 与 shots_filled | 两数相等 | 38 与 38 |
| 三种异常镜头 | 同上，命中段 3 与段 4 的异常镜头标注 | 段 3 一处、段 4 两处 | 均通过 |
| 演示数据 | 同上，看 demo visitors/bookings/events | 3 / 2 / 1 | 3 / 2 / 1 |
| 反向对照 | python scripts/make_checks.py | 4 个改坏副本全部退出码 1 | 4/4 变红 |
| 同源导出 | build_docx.py 后转 PDF | DOCX 与 PDF 均生成 | DOCX 199420 字节，PDF 974660 字节、18 页 |

## 判定口径

1. 时长列秒数求和，纯数字或 m:ss 均可解析，空值与破折号类空值直接失败。
2. 五个内容列（画面、操作、旁白全文、字幕要点、时长）各自非空才计入 shots_filled。
3. 异常镜头在字幕要点列写 (异常镜头) 标注，段 3 须有 1 处且命中核验码与无效，段 4 须有 2 处分别命中未报名与候补。
4. 演示数据三张表按二级标题分节解析，末列必须为 是；预约引用的访客编号须在访客表中存在，活动名单不超出三人。

## 外部账号与 mock

本单不涉及外部账号、接口与数据库；录屏里的登录页、核验码、扫码结果均为按工单描述的虚构界面，录制时由演示环境呈现，交付物只提供脚本与数据，不提供可运行的界面原型。

## 目录

```
├─ scripts/
│  ├─ frontdesk-pad/   index.md, segment-01..06.md, demo-data.md, verify_script.py
│  ├─ make_checks.py   生成机检证据与反向对照
│  ├─ build_docx.py    Markdown 转 DOCX
│  └─ render_preview.py  PDF 转页预览图
├─ docs/exports/       frontdesk-pad.docx, frontdesk-pad.pdf
└─ docs/
   ├─ checks/          checks.log, verify_script.log, red_cases.log, red_*.log
   └─ preview/         page-01.png 至 page-18.png
```
