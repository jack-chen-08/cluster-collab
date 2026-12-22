# IT 运维速查卡（A4 双面 · 打印稿 + 可编辑源文件）

面向会员空间平台 IT 管理员与值班工程师的单页速查卡：正面是每日巡检 10 项与 HTTPS 证书续期，
背面是故障排查决策树、数据库恢复 6 步与密钥泄露应急 5 步。内容由脚本生成，产物与生成脚本同仓。

## 产物

| 文件 | 说明 | 规模 |
| --- | --- | --- |
| `artifacts/IT-Ops-Quick-Reference-Card.pdf` | 交付打印稿，A4 双面共 2 页，中文字体内嵌 | 2 页 / 约 336 KB |
| `artifacts/IT-Ops-Quick-Reference-Card.pptx` | 可编辑源文件，A4 竖版 2 页幻灯片，正文 9pt | 2 页 / 约 37 KB |
| `artifacts/preview-front.png` | 正面 110dpi 预览图，用于快速核对版面 | 910×1287 |
| `artifacts/preview-back.png` | 背面 110dpi 预览图 | 910×1287 |

## 环境

- Python 3.11（Windows 上实测 3.11.9）
- 依赖：`reportlab==4.3.0`、`python-pptx==1.0.2`、`PyMuPDF==2.2`、`pytest==8.4.2`（见 `requirements.txt`）
- 中文字体：优先使用系统微软雅黑（`msyh.ttc` / `msyhbd.ttc`），缺失时回退黑体，再回退 reportlab 内置 CJK 字体

## 一条命令复现

`powershell
python -m pip install -r requirements.txt; python generate.py; python scripts/verify.py; python -m pytest -q
`

在 bash 下等价写法把分号换成 `&&`。只跑校验：

`powershell
python scripts/verify.py      # 逐条打印 ACn PASS/FAIL，末尾 SUMMARY passed=N failed=M，有 FAIL 则退出码 1
python -m pytest -q           # 17 条用例，覆盖 AC1–AC4 与扩展约定
`

## 目录结构

`
repo/
├─ content.py                 速查卡内容源（PDF / PPTX / 验证共用，改内容只改这里）
├─ generate.py                生成 PDF、PPTX 与预览图；PPTX 排版按字宽估算，超界时报错
├─ cardlib.py                 PDF/PPTX 解析工具（取文本、字号、字体、分段）与扫描规则
├─ scripts/verify.py          AC 断言，逐条打印 PASS/FAIL
├─ tests/test_card.py         pytest 用例（内容模型 + 渲染结果 + 生成确定性）
├─ requirements.txt
└─ artifacts/                      产物：PDF、PPTX、两张预览图
`

## 编号体系

| 前缀 | 含义 | 条目 |
| --- | --- | --- |
| 01–10 | 正面每日巡检项 | 磁盘、数据库连接数、Redis 内存、备份、证书、队列、错误日志、登录失败、API 异常率、对象存储 |
| C1–C5 | HTTPS 证书续期 | 核对到期 → 申请签发 → 部署证书 → 平滑重载 → 验证归档 |
| T1–T5 | 故障排查决策树 | 页面打不开 → Nginx → 后端健康检查接口 → 数据库 → Redis |
| R1–R6 | 数据库恢复 | 冻结写入 → 选定备份 → 恢复到临时库 → 校验数据 → 切换生产 → 复核留痕 |
| K1–K5 | 密钥泄露应急 | 吊销 → 轮换 → 排查调用日志 → 通知相关岗位 → 复盘 |
| P1–P3 | 越界分级 | P1 业务不可用或数据风险、P2 单点异常可降级、P3 观察项 |

## 验收对照

| AC | 原文要点 | 可执行断言 | 位置 |
| --- | --- | --- | --- |
| AC1 | 正面日常巡检正好 10 项，每项都有阈值 | 内容源 10 条；PDF 正面 10 个巡检项名各出现 1 次，10 条阈值文本与 10 条越界动作各命中 1 次，「建议阈值」表头唯一 | `scripts/verify.py` 的 check_ac1、test_ac1_* |
| AC2 | 数据库恢复包含先恢复到临时库校验 | 6 条步骤齐全；「恢复到临时库」在 R3、「校验数据」在 R4、「切换生产」在 R5，索引严格递增 | check_ac2、test_ac2_* |
| AC3 | 不出现真实主机名、IP 与密钥 | 扫描 PDF 两页、PPTX 两页与全部源码：IPv4、IPv6、密钥与令牌形态、回环地址、主机名形态命中数均为 0 | check_ac3、test_ac3_* |
| AC4 | 正文字号不小于 9pt | pymupdf 提取全部文本 span，最小字号 9.0pt；PDF 2 页且页面尺寸为 A4；中文字体内嵌可提取 | check_ac4、test_ac4_* |

扩展断言（X1–X5）：证书续期 5 步、决策树 5 节点且每节点有「下一分支」、应急 5 步顺序正确、
PPTX 2 页且所有文本 run ≥ 9pt、产物与源码无填充词；X6 校验生成确定性（重建 PDF 与仓库内 PDF 字节一致）。

## 设计约定

- 阈值取近 30 天 P95 作为基线，每季度复核；单项抖动先观察，连续两天越界才升级。
- 主机与域名不写实名：一律用「生产 Web 服务器（虚构）」这类描述词，页脚标注「虚构示例」。
- 巡检优先只读命令（`df -h`、`systemctl status`、`nginx -t`、`curl -I` 等），处置动作须登记变更单。
- 阈值、动作、分支条件都写在 `content.py`，改完重跑 `python generate.py` 即同步到 PDF 与 PPTX。

## 已知限制

1. 阈值为虚构示例值，上线前需按各环境近 30 天基线重算并替换。
2. 字体优先取系统微软雅黑；无该字体的环境回退内置 CJK 字体，字宽变化会让 PDF 断行位置略有不同（页数与字号断言仍成立）。
3. PPTX 行高按字符宽度估算并留 4% 余量，在 PowerPoint 中替换字体后可能轻微重排，打印以 PDF 为准。
4. 决策树覆盖到 Redis 五层，未展开负载均衡、DNS 服务商与消息队列等旁路分支。
5. 「无 IP、无密钥」由正则扫描判定，覆盖常见形态，不等同于安全审计结论。
