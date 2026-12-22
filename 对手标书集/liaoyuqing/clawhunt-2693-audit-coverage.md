# 会员空间平台 · 审计接入检查清单与覆盖率测试

本仓库是【S2-AUDIT-012】的交付物：一份**接入审计的检查清单**、一套**审计覆盖率测试工具**，
以及一份**带原因的审计豁免配置**。工具用 AST 静态扫描业务代码，列出所有写接口，
判断它们是否真的产出了审计事件，未接入的进入"审计缺失报告"。

## 目录

| 路径 | 内容 |
| --- | --- |
| `docs/audit-checklist.md` | 检查清单：哪些接口要审计、action 命名规则（含 7 个示例）、字段约定、风险场景 |
| `audit_coverage/` | 覆盖率测试工具（扫描 / 命名校验 / 白名单 / 报告 / CLI） |
| `whitelist.yaml` | 审计豁免配置，每项含 reason / owner / expires_on |
| `examples/member_space/` | 被测示例工程：CRM、知识库、附件、招商、只读框架、小程序端、探针 |
| `tests/` | 33 个 pytest 用例，含"新增未接入写接口 -> 检查失败"的对照实验 |
| `scripts/ac_states.py` | 生成 `docs/checks/ac-states.log`（逐条 AC 的期望值与实测值） |
| `docs/checks/` | 机器可读证据：覆盖率报告 JSON/Markdown、测试原始输出、AC 状态日志 |

## 环境

- Python 3.11+（实测 3.11.9）
- 依赖：`pip install -r requirements-dev.txt`（fastapi 仅用于示例工程的类型标注，测试本身不启动服务）

## 运行

在仓库根目录执行（Windows PowerShell 与 Linux shell 命令一致）：

1. 安装依赖：`python -m pip install -r requirements-dev.txt`
2. 跑测试：`python -m pytest`，预期 `33 passed`
3. 跑覆盖率检查：`python -m audit_coverage.cli --root examples/member_space --whitelist whitelist.yaml`
   预期打印覆盖率表格、结论 PASS，退出码 0
4. 生成 AC 状态日志：`python scripts/ac_states.py`

> 覆盖率检查是纯静态扫描，不需要数据库、Redis 或任何密钥；示例工程里没有任何真实个人信息，
> 也没有出现客户名称。审计 SDK 本体是接口桩（`examples/member_space/app/audit_sdk.py`），
> 真实实现由审计日志工单提供，对接点在桩文件的 docstring 里写明；接入后本工具无需改动。

## AC 对应关系

| AC | 交付物 | 验证 |
| --- | --- | --- |
| 1. 检查清单写明 action 命名规则并附 5 个示例 | `docs/audit-checklist.md` 第 2 节（7 个示例 + 4 个反例） | `tests/test_naming.py` 逐个校验示例合规、反例不合规 |
| 2. 新增未接入审计的写接口时覆盖率测试失败 | `tests/test_coverage_gate.py` | 真实写入一个新路由文件后断言 passed 变 False、缺失报告点名、CLI 退出码 1；对照组接入后仍通过 |
| 3. 白名单豁免需要写明原因 | `whitelist.yaml` + `audit_coverage/whitelist.py` | `tests/test_whitelist.py`：缺 reason / reason 过短 / 缺 owner / 日期非法 / 重复项全部报错 |

## 报告字段

`coverage.json` 结构：`passed`、`summary`（总写接口数 / 已接入 / 豁免 / 缺失 / 覆盖率）、
`missing[]`（缺失项，含 module、function、reasons）、`exempted[]`、`audited[]`、`naming_issues[]`。
CLI 退出码：0 通过、1 有缺失或命名不合规、2 白名单配置错误——可直接接 CI。
