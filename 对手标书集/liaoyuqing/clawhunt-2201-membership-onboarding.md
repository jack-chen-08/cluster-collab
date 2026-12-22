# 会员空间平台 · 会员企业入会流程泳道图（S1-BP-003）

会员空间平台「潜在会员 → 在籍会员」的端到端流程设计交付：8 条岗位泳道、24 个步骤、3 个排他网关、
3 处子流程引用，配套步骤说明表、会员状态机与痛点机会清单。全部图元与表格由 `spec/*.json` 单一数据源生成，
改 JSON 重跑脚本即可同步更新图、表、自检报告。

- 起点：潜在会员确认入会意向
- 终点：会员经理完成入驻后首次回访
- 数据：全部为虚构样例，不含任何真实客户名称、真实个人信息或密钥

## 1. 交付物清单

| 文件 | 内容 | 怎么看 |
| --- | --- | --- |
| `diagrams/membership-onboarding-swimlane.drawio` | 可编辑源文件（draw.io XML，121 个 cell） | draw.io 网页版 / 桌面版 / VS Code 扩展打开 |
| `diagrams/membership-onboarding-swimlane.png` | 出图位图，6400×2617，200 dpi，约 570 KB | 直接双击查看，可放大到单条泳道 |
| `diagrams/membership-onboarding-swimlane.pdf` | 矢量版，单页 2304×942 pt | 任意 PDF 阅读器，可无损缩放/打印 A1 |
| `tables/membership-onboarding-steps-and-states.xlsx` | 5 个工作表：步骤说明表(24 行)、状态枚举(7)、状态流转表(13)、图元清单(17)、说明 | Excel / LibreOffice / WPS |
| `docs/state-machine.md` | 状态枚举与流转的 Markdown 版 + mermaid 状态机图 | GitHub 直接渲染 |
| `docs/pain-points.md` | 12 条痛点与系统化机会清单 | GitHub 直接渲染 |
| `docs/checks/acceptance-report.txt` | 38 条断言的自检报告（最近一次 38/38 通过） | 文本 |
| `docs/checks/png-metrics.txt` | PNG 像素级复核：泳道分隔线、阶段底色、色条、起终点描边 | 文本 |
| `docs/checks/verify-run.log` | 自检的完整运行输出 | 文本 |
| `docs/checks/anon-access.txt` | 匿名可读性复核：5 个 URL 未登录直达，均 HTTP 200 | 文本 |
| `spec/process-model.json` | 泳道 / 图元 / 连线 / 阶段定义（画布 3722×1522 设计单位） | JSON |
| `spec/step-catalog.json` | 24 步六字段说明 + 7 状态 + 13 条流转 | JSON |

## 2. 环境与依赖

| 项 | 要求 |
| --- | --- |
| Python | 3.9 及以上（开发环境 3.11） |
| 第三方库 | `matplotlib`、`Pillow`、`openpyxl`（仅用于出图与生成 Excel） |
| 字体 | Windows 自带 `Microsoft YaHei`；脚本会依次回退到 `SimHei`、`DejaVu Sans` |
| draw.io | **不安装也能看全部交付物**；只有重新导出 PNG/PDF 的「产线 B」才需要 |

安装：

```bash
python -m pip install -r requirements.txt
```

运行（一条命令重建全部交付物并自检）：

```bash
python scripts/build_all.py
```

测试（只跑断言，不改产物）：

```bash
python scripts/verify.py
```

`verify.py` 的退出码即结论：0 = 38 条断言全部通过，1 = 有断言失败（失败项会在报告里标 `[FAIL]`）。

## 3. 图形是怎么产出的：两条产线

本仓库对「同一份 `spec/process-model.json`」提供两条出图产线，两条产线的坐标都由 `scripts/layout.py` 计算，
因此**图元位置、连线走向、泳道高度完全一致**：

**产线 A（默认，已在本仓库跑通）** — matplotlib 直接渲染，不依赖 draw.io：

```bash
python scripts/render_swimlane.py     # 输出 diagrams/*.png（200 dpi）与 *.pdf（矢量）
```

**产线 B（可选，复核用）** — 用 draw.io 打开 `.drawio` 源文件再导出：

```bash
# 桌面版 draw.io 自带 CLI；不同版本参数略有差异，-x 等价于 --export
drawio --export --format pdf --output diagrams/membership-onboarding-swimlane.pdf \
       diagrams/membership-onboarding-swimlane.drawio
drawio --export --format png --scale 2 --output diagrams/membership-onboarding-swimlane.png \
       diagrams/membership-onboarding-swimlane.drawio
```

为什么保留两条产线：评审方通常没有 draw.io 环境，需要「打开就能看」的 PNG/PDF；而后续维护方需要可拖拽编辑的
`.drawio`。两者同源，避免出现「图改了但表没改」的漂移。

### 如何打开 .drawio

1. 网页版：打开 <https://app.diagrams.net> → **Open Existing Diagram** → 选择 `diagrams/membership-onboarding-swimlane.drawio`（无需登录，不上传云端）。
2. 桌面版：draw.io Desktop → File → Open。
3. VS Code：安装扩展 `hediet.vscode-drawio`（Draw.io Integration），直接点开即可编辑。

文件内所有图元带 id（`S01`..`S24`、`G1`..`G3`、`START`/`END`/`END_REJ`、`edge_<from>_<to>`），
改文字不会破坏连线；坐标采样自 `layout.py`，与 PNG/PDF 逐像素对齐。

## 4. 目录结构

```text
clawhunt-2201-membership-onboarding/
├─ README.md
├─ requirements.txt
├─ .gitignore
├─ diagrams/
│  ├─ membership-onboarding-swimlane.drawio   # 源文件（可编辑）
│  ├─ membership-onboarding-swimlane.png      # 6400×2617 / 200 dpi
│  └─ membership-onboarding-swimlane.pdf      # 矢量单页
├─ tables/
│  └─ membership-onboarding-steps-and-states.xlsx
├─ docs/
│  ├─ state-machine.md                        # 7 状态 + 13 流转 + mermaid 图
│  ├─ pain-points.md                          # 12 条痛点与机会
│  └─ checks/                                 # 自检证据（真跑输出）
│     ├─ acceptance-report.txt
│     ├─ checks.json
│     ├─ png-metrics.txt
│     ├─ verify-run.log
│     └─ anon-access.txt
├─ spec/
│  ├─ process-model.json                      # 泳道/图元/连线/阶段
│  └─ step-catalog.json                       # 步骤/状态/流转
└─ scripts/
   ├─ layout.py                               # 坐标计算（两条产线共用）
   ├─ render_swimlane.py                      # 产线 A：matplotlib → PNG/PDF
   ├─ build_drawio.py                         # 产线 B：→ .drawio XML
   ├─ build_xlsx.py                           # → Excel 台账
   ├─ verify.py                               # 38 条断言 + 像素级复核
   ├─ anon_check.py                           # 匿名可读性复核（curl，未登录视角）
   └─ build_all.py                            # 一条命令重建全部产物
```

## 5. 验收对照（不打开图也能核）

| 验收项 | 判据 | 证据 |
| --- | --- | --- |
| 8 条岗位泳道 | `spec/process-model.json` 的 `lanes` 长度 = 8 | `docs/checks/acceptance-report.txt` 第 1–2 条；PNG 中 9 条分隔线、8 种泳道色条 |
| ≥15 个步骤 | `nodes` 中 task+subprocess = 24 | 同上第 3 条 |
| ≥2 个排他网关（菱形 + X） | `gateways` = 3，`.drawio` 中 `rhombus` 3/3 | 同上第 4、5 条；PNG 网关底色 3/3 |
| 起点/终点名称 | START、END 标签逐字比对 | 同上第 6、7 条 |
| 每步六字段 | 步骤说明表 24 行 × 11 列，六字段无空值 | 同上 AC2 组 |
| 7 状态 + 触发条件/岗位 | 状态枚举 7 行、流转 13 行，端点/条件/岗位齐全 | 同上 AC3 组 + `docs/state-machine.md` |
| 子流程符号 + 名称 | 3 个子流程为双边框矩形且标签含被引用流程名 | 同上 AC4 组 |
| 真出图 | PNG 6400×2617/200dpi，PDF 单页矢量，非空白像素占比 45% | `docs/checks/png-metrics.txt` |
| 仓库匿名可读 | 未带任何凭据拉取归档/图/表，5 个 URL 均 200 | `docs/checks/anon-access.txt`（`python scripts/anon_check.py` 可复跑） |

## 6. 与相邻工单的 mock 对接点

本单只做「入会流程」这一段的流程设计，与相邻工单在以下 6 个点交接。**均为文档级 mock 约定：仓库内不包含任何真实地址、
密钥或第三方 SDK，也不发起任何网络调用。**

| 对接方（相邻工单） | 本单引用处 | 交接契约（mock） | 边界 |
| --- | --- | --- | --- |
| SUB-01 报价审批子流程 | S08 编制报价并发起审批 | 入参：权益方案 JSON（等级 A/B/C、资源对接额度）、价格表（金额单位=分）；出参：报价单号 + 版本号 + 审批结论 | 本单只画调用与等待时限，不展开审批节点 |
| SUB-02 签约后交接子流程 | S10 签约后交接 | 出参：交接单 4 份待办（财务 / 运营 / 前台 / 平台），字段分「必填 / 可后补」 | 开票信息缺失只阻断开票，不阻断开通 |
| SUB-03 房态变更子流程 | S17 分配工位或房间 | 入参：入驻日期、人数、房型、房态快照；出参：分配单 + 房态锁定记录 | 冲突走乐观锁重试，无房进入 S18 候补 |
| 财务结算 | S11 应收账单、S13 认款勾对 | 账单 ↔ 收款单 ↔ 银行流水 三方以「收款单号」关联 | 多付少付支持部分认款 |
| 会员数据中台 / 账号服务 | S15 开通企业账号 | 出参：org_id、管理员账号、72 小时邀请链接 | 手机号占用走合并或换绑工单 |
| 门禁与前台 | S19 制卡、S20 发放 | 卡号与权限分离，名单变更增量写卡 | 制卡机故障降级为 7 天临时访客码 |
| S1-INT 调研与访谈工具（上游工单） | S01 线索来源、各步「来源」列 | 入参：访谈纪要 / SOP 卡片（Markdown 或 JSON）；出参：步骤说明表「来源」列标注为 `访谈：…`，与流程还原值并列 | 本单未接入真实访谈数据，`来源` 列当前为流程还原；SOP 卡片到位后按其修订并保留原值 |

## 7. 数据与合规

- 全部企业、人员、金额均为虚构样例，不使用任何真实客户名称或真实个人信息。
- 仓库内无密钥、无令牌、无内网地址；如需对接真实系统，凭据只从环境变量读取（本仓库不涉及）。
- 不引入任何向境外发送数据的第三方 SDK；出图与表格生成全部在本机完成。

## 8. 版本

- 交付版本：`2201-v1`
- 仓库：<https://github.com/liaoyuqing/clawhunt-2201-membership-onboarding>
- 内容提交：`17bcda8b`（首次导入，含全部图表、表格、脚本与自检证据）
- 说明：本行由补推提交追加，该次补推只新增 `.gitignore` 并移除误入仓库的
  `scripts/__pycache__/*.pyc`，图表、表格、正文与脚本内容未变更。
