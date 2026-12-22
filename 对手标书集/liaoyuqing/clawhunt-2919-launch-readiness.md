# clawhunt-2919-launch-readiness

会员空间平台（虚构项目）**生产上线前业务就绪检查表**交付物：37 项检查表（6 组）、上线当天对外沟通时间表、虚构数据填写示例，以及用真实运行生成的 PDF 与机检日志。

本仓库对应工单「【S4-GO-010】会员空间平台 · 生产上线前业务就绪检查表：数据、权限、内容与通知」。技术检查表（容量、压测、监控、灾备）不在本仓库范围，两份表分开签署。

## 1 交付物

| 交付物 | 文件 | 说明 |
| --- | --- | --- |
| 业务就绪检查表（Markdown） | `docs/business-readiness-checklist.md` | 37 项，6 组（数据 7 项、其余 5 组各 6 项），每项含负责角色、判定方式、证据要求、签字栏 |
| 业务就绪检查表（PDF） | `docs/business-readiness-checklist.pdf` | 由 Markdown 渲染，横向 A4 |
| 上线当天对外沟通时间表（Markdown） | `docs/launch-communications-timeline.md` | 6 类消息，含相对时间与负责角色 |
| 上线当天对外沟通时间表（PDF） | `docs/launch-communications-timeline.pdf` | 同上 |
| 虚构数据填写示例（Markdown） | `examples/filled-sample.md` | 按真实填法把 37 项与时间表填一遍，主体与数字全部虚构 |
| 虚构数据填写示例（PDF） | `examples/filled-sample.pdf` | 便于对照打印 |
| 机检脚本 | `tools/check_docs.py` | 断言项数、分组、抽检格式、AI 三项、时间表、签字栏只含角色 |
| PDF 生成脚本 | `tools/make_pdf.py` | Markdown 转 PDF，中文用系统字体，校验页数与字节数 |
| 统一取证脚本 | `tools/run_checks.py` | 依次跑上面两个脚本并把原始输出写成日志 |
| 机检日志 | `docs/checks/*.log` | 命令、退出码、末行，全部由脚本现跑生成 |

## 2 目录结构

```
clawhunt-2919-launch-readiness/
├── README.md
├── docs/
│   ├── business-readiness-checklist.md
│   ├── business-readiness-checklist.pdf
│   ├── launch-communications-timeline.md
│   ├── launch-communications-timeline.pdf
│   └── checks/
│       ├── check-docs.log
│       ├── make-pdf.log
│       └── repo-hygiene.log
├── examples/
│   ├── filled-sample.md
│   └── filled-sample.pdf
└── tools/
    ├── check_docs.py
    ├── make_pdf.py
    └── run_checks.py
```

## 3 运行环境与依赖

- Python 3.11.9（实测版本；3.10 及以上应可用）
- `reportlab==4.3.0`（生成 PDF）
- `pypdf`（读取页数做校验）
- 中文字体：Windows 自带 `msyh.ttc`（微软雅黑），脚本用 `TTFont(..., subfontIndex=0)` 取第 0 个子字体；非 Windows 环境需把字体路径改成同名字体文件
- 不依赖数据库、缓存、外部账号或网络；纯离线文档工具链

安装：

```
python -m pip install reportlab==4.3.0 pypdf
```

预期输出（末行）：`Successfully installed pypdf-...` 或 `Requirement already satisfied`。

## 4 从零复现

在仓库根目录依次执行，三条命令都是幂等的（重复运行会覆盖 PDF 与日志）：

```
python tools/check_docs.py
```

末行 `RESULT=PASS`，退出码 0。中间会打印检查项总数与分组计数：

```
items=37 groups={'数据': 7, '权限': 6, '内容': 6, '通知': 6, '支持': 6, 'AI 工具': 6}
sampling_template_cols=12 sampling_example_rows=4
ai_keywords={'复核队列': 1, '不直接对外发送': 1, '不计算金额': 1}
name_like_tokens=0
timeline_rows=6 cols=9
RESULT=PASS
```

```
python tools/make_pdf.py
```

末行 `RESULT=PASS`，退出码 0；每份文档打印页数与字节数：

```
[pdf] source=docs/business-readiness-checklist.md -> docs/business-readiness-checklist.pdf pages=6 bytes=367143 tables=13
[pdf] source=docs/launch-communications-timeline.md -> docs/launch-communications-timeline.pdf pages=2 bytes=234014 tables=4
[pdf] source=examples/filled-sample.md -> examples/filled-sample.pdf pages=5 bytes=323599 tables=17
[pdf] files=3 pages_total=13
RESULT=PASS
```

```
python tools/run_checks.py
```

依次执行上面两个脚本，把原始输出、退出码与末行写进 `docs/checks/` 三份日志，最后打印 `RESULT=PASS`。

> 字节数会随字体子集与文本微调变化，页数与 `RESULT` 行稳定；日志中的字节数以本次运行为准。

## 5 检查表怎么用

1. 打印 `docs/business-readiness-checklist.pdf`，按组交给对应角色；每项先由负责角色判定，再由签字栏角色签字。
2. 数据组四类对象各抽 20 条，按第 4 章的抽检记录表填写；差异逐条开差异单，关闭后补检。
3. 签字只写角色（业务负责人、项目经理、数据管理员等），不写个人姓名；示例见 `examples/filled-sample.md`。
4. 六组退出条件全部满足、BLOCK 为 0，由业务负责人签「同意上线」，项目经理记录签署时间。

## 6 设计说明

- **为什么 37 项**：需求要求不少于 30 项、6 组；数据组因为是唯一有「四类各抽检 20 条」硬指标的组，拆到 7 项（主档核对 + 四类抽检各一项 + 字典 + 备份），其余 5 组各 6 项，把「准备、核对、签字、兜底」四类动作铺开，既不注水也不漏项。组名为需求原文的六组：数据、权限、内容、通知、支持、AI 工具。
- **为什么每项都写成可判定句**：检查项采用「动词 + 对象 + 阈值或状态」的写法（例如「缺失 0 条、重复 0 条，字段一致率 100%」），避免「确认无误」这类无法复核的表述。
- **为什么抽检要记随机种子**：抽样可复现是抽检结论可信的前提，种子与时间写进记录表，任何人可重跑。
- **为什么签字栏只写角色**：交付物不得出现个人信息，签字以角色追责，姓名在客户内部台账里对应。
- **AI 三项核验怎么落地**：`复核队列` 看队列配置与最近 20 条生成记录的进入率；`不直接对外发送` 看接口白名单与一条越权指令实测；`不计算金额` 抽 5 条金额类提问看是否全部转人工。

## 7 数据与合规

- 全部内容使用虚构主体、虚构联系人与虚构数字；`examples/filled-sample.md` 顶部有明确声明。
- 不含客户名称、真实个人信息、企业内部资料、账号口令与平台密钥。
- 依赖说明：本单只需 S2-IAM（身份、角色与数据范围）的角色与 `site_id` 语义，检查表按该语义描述判定方式，未接真实系统，也未包含任何接口桩代码；接入时把权限组 P01–P06 的证据换成 IAM 后台导出即可。

## 8 已知边界

- 检查表是判定框架与证据要求，真实结论必须由客户业务角色在上线前按表填写，本仓库不代替客户签字。
- PDF 用系统字体渲染；在无 `msyh.ttc` 的机器上需替换字体路径后再生成。
- 时间表按「T+0 为上线时刻」的相对时间编排，计划时刻仅作排班参考。