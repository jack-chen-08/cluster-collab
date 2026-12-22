# 商机撮合流程泳道图（S1-BP-007 / 工单 2213）

会员之间、会员与资源方之间的商机撮合全流程：需求发布 → 双向确认 → 对接 → 结果回访。
六条岗位泳道、20 个步骤、2 个排他网关、2 个定时事件、10 个状态枚举，全部由同一份脚本生成，图与表同源。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `assets/opportunity-match-swimlane.drawio` | 可编辑源文件（mxGraphModel，draw.io 24+ 直接打开），画布 3260×2040 |
| `assets/opportunity-match-swimlane.png` | 位图导出，4890×3060（1.5 倍），白底可直接贴进方案 |
| `assets/opportunity-match-swimlane.pdf` | 矢量打印版，1 页，2445×1530pt，A4 横向可缩放打印 |
| `assets/opportunity-match-swimlane.svg` | 中间产物，PNG / PDF 由它与 `_export.html` 渲染，保证三份图内容一致 |
| `assets/opportunity-match-steps.xlsx` | 步骤说明表 + 状态枚举表 + 状态流转规则 + 说明，共 4 个 sheet |
| `docs/state-enum.md` | 状态枚举表与流转规则（md 版，便于评审直接读） |
| `docs/rules-privacy-timeout.md` | 隐私规则、超时规则、AI 边界与金额口径的文字说明 |
| `docs/layout-report.txt`、`docs/tables-report.txt`、`docs/drawio-report.txt` | 三个自检脚本的真实输出（逐条 PASS/FAIL） |

## 图的读法

| 泳道 | 岗位 | 承担步骤 |
| --- | --- | --- |
| 1 需求方会员企业 | 会员企业（需求发起方） | S01 提交、S05 修改后重新提交、S20 查看结果 |
| 2 被引荐方 | 会员企业 / 资源方（供给方） | S12 收到脱敏引荐、S13 同意接受 |
| 3 会员经理 | 平台侧客户经理（撮合责任人） | S02 代录、S03 审核、S06 拒绝、S10 复核确认、S11 发起引荐、S17 回访、S18 登记结果 |
| 4 管理层 | 平台运营负责人 | S04 例外审批、S16 二次匹配决策 |
| 5 会员空间平台 | 系统 / 运营后台 | S07 发布与打标、S14 超时关闭、S15 建通道、S19 关闭归档 |
| 6 员工 AI 助手 | 内部智能体（只出候选） | S08 生成候选名单、S09 写入复核队列 |

- **G1 审核结论**（S03 之后）：通过 → 已发布；退回修改 → 已退回；拒绝 → 已关闭，三选一。
- **G2 确认结果**（S12 之后）：接受 → 已引荐；婉拒 → 未达成，二选一。
- **T1**（3 个工作日）：挂在 S12 卡片右下角，超时自动关闭该条引荐、置未达成并通知需求方。
- **T2**（7 天）：进入对接中后第 7 天提醒会员经理回访（S17）。
- 黄色虚线框是规则标注：隐私规则、AI 不计算金额、不得直接对外发送、状态机总览。

## 复现

环境：Windows 10/11，Python 3.11，openpyxl 3.1，Microsoft Edge（无头导出 PNG/PDF），无需联网。

```bat
pip install openpyxl pillow pymupdf
python build_diagram.py      :: 生成 drawio + svg + steps.json + _export.html
python build_tables.py       :: 生成 xlsx + docs/state-enum.md
python check_layout.py       :: 版式自检（文本框、泳道包含、重叠、标注遮挡、AC 元素计数）
python check_tables.py       :: 表与图一致性自检（10 状态、16 条流转、触发条件与操作岗位）
python check_drawio.py       :: drawio 结构自检（XML 合法、36 顶点、29 连线、关键标签齐备）
```

导出 PNG/PDF（等价于仓库里已提交的那两份）：

```bat
msedge --headless=new --disable-gpu --hide-scrollbars --screenshot="assets\opportunity-match-swimlane.png" --window-size=3260,2040 --force-device-scale-factor=1.5 "file:///<绝对路径>/assets/_export.html"
msedge --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf="assets\opportunity-match-swimlane.pdf" "file:///<绝对路径>/assets/_export.html"
```

## AC 对照

| AC | 结论 | 证据 |
| --- | --- | --- |
| AC1 六泳道 / ≥15 步骤 / 审核与确认两个排他网关 / 超时定时事件 | 满足 | 泳道 6 条；步骤 S01–S20 共 20 个；G1、G2 两个排他网关；T1（3 工作日）、T2（7 天）两个定时事件。`check_layout.py` 输出 AC1-LANES / AC1-STEPS / AC1-GATEWAYS / AC1-TIMERS 全部 PASS |
| AC2 10 个状态枚举，每条流转写触发条件与操作岗位 | 满足 | `assets/opportunity-match-steps.xlsx` 的「状态枚举表」10 行、「状态流转规则」16 行；`docs/state-enum.md` 同内容。`check_tables.py` 输出 STATES-COUNT / STATES-NAMES / TRANS-FIELDS / TRANS-STATES 全部 PASS |
| AC3 AI 候选名单进复核队列并标注两条边界 | 满足 | S08（AI 生成候选名单）→ S09（复核队列，虚线框，标注「不得直接对外发送」）→ S10 人工确认；图内另有「AI 不计算金额（只做匹配）」标注框。`check_layout.py` 输出 AC3-QUEUE / AC3-NOT-SEND / AC3-NO-AMOUNT 全部 PASS |
| AC4 隐私规则写明并在图中标注 | 满足 | 泳道 2 的「隐私规则：确认前互不可见」标注框，及 S11 / S12 / S15 卡片内文字；`docs/rules-privacy-timeout.md` 有完整口径。`check_layout.py` 输出 AC4-PRIVACY PASS |

## 口径

- **隐私**：被引荐方确认前，双方联系方式（手机 / 微信 / 邮箱）互不可见，平台只转发脱敏需求卡片；仅在 S13 双向确认后由 S15 解锁。
- **超时**：T1 = 引荐发出后 3 个工作日（周一至周五 9:00–18:00，法定节假日顺延）未确认 → 自动关闭并通知需求方；T2 = 进入对接中后 7 天提醒回访。
- **金额**：AI 不计算金额、不输出报价或估值；合作金额如有，由会员在对接后自愿填报，以分存整数。
- **示例企业**：需求方「云岚精密」、被引荐方「拓远新材料」，均为虚构，不含真实企业或个人信息。

## 已知缺口

1. 未做业务访谈：流程节点按需求原文与行业通行做法还原，字段口径（如「可见范围」的取值集合）未经客户确认。
2. T1 / T2 只以图元 + 文字说明表达计时口径，未接真实调度系统（无 cron、无任务表、无补偿机制）。
3. Excel 与 md 由脚本生成，版式未经人工精修；未做多语言与无障碍（alt 文本）适配。
4. 图内状态标签为适配卡片宽度使用简写（发布 / 退回 / 关闭），完整名称以状态枚举表为准。
5. 未提供旧系统迁移映射与埋点方案。

## 版本

- v1.0 / 2026-12-06：首版交付。