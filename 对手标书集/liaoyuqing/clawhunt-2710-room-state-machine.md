# clawhunt-2710-room-state-machine

会员空间平台（S1-BP-010）房态变更流程与房间工位状态机。本仓库给出可复现的
**房态状态机**、**房态变更泳道图**与**扩租/缩租/换房并行网关**的 BPMN 2.0 蓝图、
drawio/Mermaid 源文件、PNG/PDF 图，以及一个解析 BPMN XML 的**校验脚本**与 pytest 用例。

> 全部数据为虚构示例；仓库中不出现任何真实企业名、人名、手机号或邮箱。

## 交付物清单

| 交付物 | 路径 |
| --- | --- |
| 房态状态机（BPMN 2.0） | `docs/bpmn/room-state-machine.bpmn` |
| 房态状态机图（drawio + PNG） | `docs/diagrams/room-state-machine.drawio` / `.png` |
| 房态变更泳道图（drawio + PNG + PDF） | `docs/diagrams/room-swimlane.drawio` / `.png` / `.pdf` |
| 扩租/缩租/换房并行网关图（PNG） | `docs/diagrams/room-parallel.png` |
| Mermaid 源（状态机/泳道/并行） | `docs/diagrams/*.mmd` |
| 步骤说明表（含触发事件） | `docs/step-table.md` |
| 变更权限表（6 岗位 + 系统自动标注） | `docs/permission-matrix.md` |
| 变更日志字段说明 | `docs/change-log-fields.md` |
| 机读证据（固定 5 列） | `docs/checks/ac-states.log` |
| 原始日志 | `docs/checks/build.log` / `docs/checks/pytest.log` |

## 环境与依赖

- Python 3.11+
- 依赖：`lxml`（解析/生成 BPMN XML）、`matplotlib`（渲染 PNG/PDF）、`pytest`（测试）
- 仅需标准库 + 上述三个包；不连数据库、不调外部服务

```bash
python -m pip install -r requirements.txt
```

`S1-INT`（调研与访谈工具）按需求用接口桩实现，见 `roomstatemachine/integration.py`，
对接点即该类的方法签名，后续替换为真实客户端即可。

## 运行

```bash
# 1) 生成 BPMN、drawio、Mermaid、PNG、PDF、Markdown 文档
python -m roomstatemachine build

# 2) 校验生成的 BPMN XML（8 状态 / 2 定时事件 / 6 并行网关 / 6 岗位）
python -m roomstatemachine check

# 3) 运行状态机演示（含非法转换被拒绝）
python -m roomstatemachine demo

# 4) 生成机读证据 docs/checks/ac-states.log（期望值必须等于实测值）
python tools/run_checks.py
```

`build` 与 `run_checks.py` 正常结束打印 `RESULT : OK` / `mismatches: 0` 并以 0 退出。

## 测试

```bash
python -m pytest -q
```

预期输出：`14 passed`。测试覆盖：

- AC1：8 个房态、每条转换都带触发事件、非法转换在权限表中为“禁止”
- AC2：两个定时事件（预留到期自动释放、到期前 90 天自动标记）及到期判定函数
- AC3：3 个场景各 1 对并行网关（共 6 个），每场景 2 个房间同时变更
- AC4：6 个岗位泳道、系统自动变更单独标注、变更日志 7 个字段
- 反向对照：删掉 1 个房态 → `state_count` 变 7、校验脚本返回 1（失败）；
  清空一条转换的触发事件名 → `trigger_coverage` 小于 1、校验脚本返回 1

## 校验脚本如何计数

`roomstatemachine/validator.py` 直接解析 BPMN XML（而非读取模型），统计：

- `task[id^=State_]` 的数量 = 房态数（期望 8）
- 带 `TRANSITION:` 文档标记的 `sequenceFlow` = 转换数；`name` 即触发事件，覆盖率为 1.0
- 含 `timerEventDefinition` 的 `intermediateCatchEvent` = 定时事件数（期望 2）
- `parallelGateway[id^=Gateway_]` = 并行网关数（期望 6 = 3 场景 × 拆分/汇合）
- `lane` = 泳道岗位数（期望 6）；`task[data-system-auto=true]` = 系统自动变更标注

`tools/run_checks.py` 把上述实测值与期望值逐行写入 `docs/checks/ac-states.log`，
列固定为 `AC编号|状态项|期望值|实测值|证据文件`；任一行期望≠实测即以非 0 退出。

## 模型要点

- 8 个房态：空置可租、预留、已签约待入驻、在租、即将到期、退租中、维修停用、不可租
- 预留最长 7 天，到期自动释放（定时事件）；合同到期前 90 天自动标记即将到期（定时事件）
- 维修完成按“变更前状态”恢复原状态；同一房间同一时段只允许一个有效预留，冲突按申请先后，招商主管裁定
- 6 个岗位：招商、会员经理、前台、运营、财务、会员空间平台；系统自动变更单独标注

## 目录结构

```text
roomstatemachine/   # 模型、BPMN 生成、校验、渲染、模拟、接口桩
tools/run_checks.py # 生成 docs/checks/ac-states.log
tests/              # pytest（含反向对照）
docs/               # bpmn / diagrams / 权限表 / 步骤表 / 日志字段 / checks
```
