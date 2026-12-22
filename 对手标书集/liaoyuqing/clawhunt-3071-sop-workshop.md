# 招商与签约交接主题 SOP 萃取工作坊 · 引导材料包

面向商务会员空间平台第一期「蓝图与命名」阶段的第三场 SOP 萃取工作坊，主题为招商、报价与签约交接。本仓库提供可直接开场的完整引导材料：工作坊议程、引导师逐段话术与提问卡、三份分组任务单、审批权限矩阵空白表、例外场景提示卡、物料清单与线上备选方案。

- 场次时长：210 分钟（三个半小时，精确到分钟）
- 参与规模：6 至 10 人，分三组
- 目标产出：三张 SOP 卡片（线索跟进与参观接待、报价与审批、签约后交接）
- 数据要求：全部示例均为虚构内容，不含任何真实企业或个人，不含任何具体价格、折扣或金额

## 交付物索引

| 序号 | 文件 | 内容 | 对应验收 |
| --- | --- | --- | --- |
| 1 | `docs/00-workshop-agenda.md` | 工作坊议程，逐环节分钟数与累计分钟 | AC1 |
| 2 | `docs/01-facilitator-script.md` | 引导师逐段话术、提问卡与过渡语 | AC1 |
| 3 | `docs/02-task-cards/G1-lead-and-visit.md` | 第一组任务单：线索跟进与参观接待 | AC1 |
| 4 | `docs/02-task-cards/G2-quote-and-approval.md` | 第二组任务单：报价与审批 | AC1 |
| 5 | `docs/02-task-cards/G3-handover-after-signing.md` | 第三组任务单：签约后交接 | AC1 |
| 6 | `docs/03-approval-matrix-blank.md` | 审批权限矩阵空白表（四行审批事项、四列岗位） | AC2 |
| 7 | `docs/04-exception-cards.md` | 例外场景提示卡八张 | AC3 |
| 8 | `docs/05-materials-checklist.md` | 物料清单与场地布置 | AC1 |
| 9 | `docs/06-online-fallback.md` | 线上备选方案说明，含线上安全与权限控制勾选清单 | AC1、SEC |
| 10 | `docs/07-sop-card-format.md` | 通用 SOP 卡片格式与填写示例 | AC1 |
| 11 | `scripts/verify_workshop.py` | 一键复跑的交付校验脚本 | AC1-AC4、SEC |
| 12 | `docs/checks/` | 真实运行日志与逐条验收证据 | AC1-AC4、SEC |

## 目录结构

```text
.
+-- README.md
+-- docs
|   +-- 00-workshop-agenda.md
|   +-- 01-facilitator-script.md
|   +-- 02-task-cards
|   |   +-- G1-lead-and-visit.md
|   |   +-- G2-quote-and-approval.md
|   |   +-- G3-handover-after-signing.md
|   +-- 03-approval-matrix-blank.md
|   +-- 04-exception-cards.md
|   +-- 05-materials-checklist.md
|   +-- 06-online-fallback.md
|   +-- 07-sop-card-format.md
|   +-- checks
|       +-- verify.log
|       +-- ac-evidence.log
|       +-- negative-control.log
|       +-- security-scan.log
|       +-- inventory.log
+-- scripts
    +-- verify_workshop.py
```

## 运行环境

- Python 3.9 及以上，只用标准库，无第三方依赖，无需安装步骤
- 无需数据库、网络或外部账号
- 在仓库根目录执行，脚本按相对路径读取 `docs/` 下的材料

## 运行校验

在仓库根目录执行：

```bash
python scripts/verify_workshop.py
```

预期输出（全部通过时最后一行固定为 PASS，进程退出码为 0）：

```text
[AC1] 议程分钟合计与时间轴 ... PASS (环节 10 个，合计 210 分钟，累计列一致，6 个必备环节齐全)
[AC2] 审批权限矩阵行数与列数 ... PASS (矩阵 2 张，4 行审批事项乘以 4 列岗位，格子全部为档位字母)
[AC3] 例外场景提示卡数量与必备情形 ... PASS (卡片 8 张，含撞单与交接信息缺失两种情形，编号连续无重复)
[AC4] 全文金额与折扣数值扫描 ... PASS (扫描 17 个文本文件，金额、折扣、价格数值命中 0)
[SEC] 线上场次访问控制与保密措施 ... PASS (线上安全小节存在，4 类措施齐全，可勾选条目 8 条)
[HYG] 本地绝对路径与密钥残留扫描 ... PASS (扫描 17 个文本文件，路径与密钥残留命中 0)
SUMMARY checked=17 failed=0 exit=0
PASS
```

其它用法：

```bash
python scripts/verify_workshop.py --json    # 机器可读结果，便于接入流水线
python scripts/verify_workshop.py --selftest # 反向对照：注入缺陷后逐项应变红
```

`--selftest` 在内存副本上注入四组缺陷（改动议程时长、把档位字母改成数字、删掉撞单字样、注入一处金额写法），断言对应检查项由绿转红，且其余检查项仍为绿；退出码为 0 才说明校验器真的有效，不是恒绿。日志见 `docs/checks/negative-control.log`。

## 设计说明

1. **议程可核算**：`docs/00-workshop-agenda.md` 的议程表是本场唯一的时长事实源，每行给出时长与累计分钟，十个环节合计 210 分钟，`scripts/verify_workshop.py` 直接解析该表求和，不做人工背书。
2. **档位只到字母**：审批权限矩阵的行是可复用的审批事项，格子里只填档位字母（A、B、C）与审批人姓名，具体门槛值在会后由管理层单独议定，不进工作坊材料，避免工作坊现场被数值争论带偏。
3. **金额口径**：全部材料不写任何价格、折扣或金额数值；涉及金额的系统字段一律以分为整数存储，属于产品侧约定，与引导材料无关，材料里只描述字段与流程，不出现数值。
4. **线上场的保密与权限**：`docs/06-online-fallback.md` 第二节把访问控制、等候室、禁录屏、受控分发写成会前可逐条勾选的清单，会后回勾留痕；本仓库为公开仓库，因此只保留代号、档位字母与虚构示例，不含真实企业信息与具体数值。
5. **可复用**：三份任务单与例外卡片在第二场、第四场工作坊可直接改名复用，卡片编号不复用，避免引用错位。

## 与平台其它模块的对接点

| 对接点 | 说明 |
| --- | --- |
| 知识库与 SOP 工作台 | 本仓库产出的 SOP 卡片按 `docs/07-sop-card-format.md` 的字段落库；卡片编号规则为 `SOP-招商-序号`，序号由 SOP 工作台分配 |
| 会员数据中台与 CRM | 线索登记、首次响应、带看、交接四个环节的字段名与 CRM 对象一一对应，字段清单见 G1、G3 任务单的产出要求 |
| 招商业务员工作台 | 审批链以 `docs/03-approval-matrix-blank.md` 现场填写的矩阵为蓝本，配置为工作台的审批流模板 |
| 管理驾驶舱 | 痛点投票结果与例外场景清单作为下一阶段需求池的输入 |

## 已知限制

- 材料是引导用的纸面材料，不含任何自动化执行代码，校验脚本只验证材料的结构与口径，不评价引导质量。
- 议程默认全员到场且不超时，若现场人数少于六人，按 `docs/00-workshop-agenda.md` 的人员调整规则合并小组，时长不变。
- 矩阵的档位字母需要现场评审确认后才可落到工作台审批流，本仓库不预置任何阈值。
- 线上方案沿用同一份议程，会议平台的具体入口地址由组织者在会前一天发出，不入库，避免链接失效。

## 许可与使用

材料为本次交付专用，示例企业、人名、房间名均为虚构。
