# clawhunt-2498-meeting-tests

会后总结（ops/meeting）的 pytest 测试工程：分段汇总模板快照、Schema 正反例、管线调用次数与并发上限、失败段重跑、引用校验器 5 条规则、回顾稿过滤与闭门会 409、导出开关 409、全链路无白名单外出站。

工单编号 2498 / S5-OPS-039。所有数据为虚构样本，不含任何真实企业或个人信息。

## 1. 这个仓库自带被测实现

需求范围 ①–⑧ 针对 `ops/meeting` 包，但本单依赖的 S5-GW（模型网关与 AI 复核队列）尚未交付，客户明确允许「用接口桩或 mock 先行」。因此本仓库包含两层内容：

| 层 | 位置 | 作用 |
| --- | --- | --- |
| 被测实现 | `ops/meeting/` | 最小可运行的会后总结内核：模板、Schema、管线、引用校验、回顾稿投影、导出开关、网关客户端与出站闸门 |
| 测试套件 | `tests/` | 164 条用例，逐条对应范围 ①–⑧ 与 AC1–AC3 |

自带实现的目的**不是**替代客户代码，而是让测试有真实代码路径可打：`ops/meeting` 行覆盖率 100%，并发峰值、分层切分、失败段重跑都是对真实运行的观测量，而不是对 mock 断言的空转。接入真实实现时，只需保持 `ops/meeting` 的公开符号与行为契约不变，`tests/` 可原样迁移；若真实实现的符号不同，按第 5 节替换适配层。

### 与真实 S5-GW 的对接点

| 本仓库 | 生产环境 | 说明 |
| --- | --- | --- |
| `ops/meeting/gateway.py::RecordingGateway` | S5-GW 的 HTTP 客户端 | 生产实现实现同一个 `Gateway` 协议（`async def complete(task, body) -> GatewayResponse`）。`build_request()` 定义了请求体形状：`model` / `task` / `messages` / `meta` / `response_format` / `temperature` |
| `gateway.load_allowed_hosts()` | 真实网关域名（`OPS_MEETING_ALLOWED_HOSTS`） | 出站白名单的唯一来源。每次调用现读环境变量，未设置或不可解析时返回空集（fail closed），生产部署时注入网关域名，不要在代码里写死 |
| `gateway.EgressGuard` | 运行时网络策略 | 测试期的 socket 层绊线，用于证明除网关外零出站。生产以容器网络策略或出口代理落实同一约束 |
| `pipeline.enqueue_summary` 写本地 list | AI 复核队列（Redis） | 生产把 `QueueRecord.as_dict()` 投递到队列，`priority` 字段值 `L1` 不变 |
| `ops/meeting/api.py` | 客户 FastAPI 应用 | 三个路由（summary / retro / export）演示错误码映射（409/422/400） |

## 2. 依赖与运行环境

- Python 3.11 及以上（实测 3.11.9）
- 不依赖 PostgreSQL、Redis、网络或任何真实模型：全部在进程内完成，网关为 `RecordingGateway`

```
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt
.venv/Scripts/python -m pytest -q
```

预期输出（实测）：

```
164 passed in 1.21s
```

带覆盖率：

```
.venv/Scripts/python -m pytest --cov=ops.meeting --cov-report=term-missing -q
```

预期输出（实测，末行）：

```
TOTAL                        585      0   100%   （带覆盖率运行 1.85s）
```

一条命令重算全部证据文件（`docs/checks/*.log`，每份末行 `RESULT=PASS`）：

```
.venv/Scripts/python tools/make_checks.py
```

反向对照（逐一注入 13 处缺陷，确认测试会变红）：

```
.venv/Scripts/python tools/mutation_check.py
```

## 3. 目录结构

```
ops/meeting/__init__.py      包导出面
ops/meeting/templates.py     map / reduce 两个模板与严格渲染
ops/meeting/schema.py        会后总结与回顾稿 JSON Schema、validator（返回 JSON Pointer）
ops/meeting/pipeline.py      分段→map→reduce、并发上限、分层汇总、L1 入队、失败段重跑
ops/meeting/citations.py     引用校验器 5 条规则
ops/meeting/retro.py         回顾稿白名单投影、闭门会 409
ops/meeting/export.py        导出开关与 409
ops/meeting/gateway.py       网关协议、RecordingGateway、EgressGuard
ops/meeting/errors.py        领域异常与 HTTP 映射
ops/meeting/api.py           FastAPI 三个路由
tests/conftest.py            虚构夹具（中文姓名样本、录制网关、TestClient）
tests/test_templates.py      范围①  12 条
tests/test_schema.py         范围②  28 条
tests/test_pipeline.py       范围③  20 条
tests/test_concurrency.py    范围③   9 条
tests/test_retry.py          范围④  10 条
tests/test_citations.py      范围⑤  17 条
tests/test_retro.py          范围⑥  12 条
tests/test_export.py         范围⑦  18 条
tests/test_egress.py         范围⑧  12 条
tests/test_api.py            端到端 HTTP  9 条
tests/test_support_paths.py  防御分支 17 条
tests/snapshots/map.txt      分段模板快照
tests/snapshots/reduce.txt   汇总模板快照
docs/checks/                 机器可读日志
tools/make_snapshots.py      重新生成快照
tools/make_checks.py         重算 docs/checks
tools/mutation_check.py      缺陷注入反向对照
```

## 4. 验收标准对照

| AC | 要求 | 实现与证据 | 实测 |
| --- | --- | --- | --- |
| AC1 | pytest 全部通过（附运行输出） | `docs/checks/pytest.log` 完整输出，`docs/checks/ac1-pytest.log` 汇总（退出码、通过数、失败数、错误数） | 164 passed / 0 failed / 0 error，退出码 0 |
| AC2 | ops/meeting 包行覆盖率不低于 80% | `docs/checks/coverage.log`（`--cov-report=term-missing` 原始输出），`docs/checks/ac2-coverage.log` 汇总 | 585 语句 / 0 未覆盖 = 100%，阈值 80% |
| AC3 | 发往 mock 网关的全部请求体中搜索不到虚构样本里的发言人姓名 | `docs/checks/ac3-no-speaker-name.log`（5 条专项用例）；断言方式为把每个请求体 `json.dumps` 后逐个姓名做 `not in`，并同时断言 `S1` 在体中出现 | 覆盖 map / reduce / 失败重跑 / HTTP 四条路径，共 28 个请求体，0 泄露 |

### 范围逐条

| 范围 | 落点 | 用例数 | 关键断言 |
| --- | --- | --- | --- |
| ① 模板渲染快照 | `tests/test_templates.py` + `tests/snapshots/*.txt` | 12 | 渲染结果与落盘快照逐字相等；模板拒绝 `speaker_names` 等姓名字段 |
| ② Schema 正反例 | `tests/test_schema.py` | 28 | 非法样例覆盖缺必填、类型错、枚举越界、多余字段，断言到 JSON Pointer（如 `/action_items/0/owner`） |
| ③ 管线 | `tests/test_pipeline.py`、`tests/test_concurrency.py` | 29 | 3 段 → map=3 / reduce=1；10 段峰值 = 4；25 段 → 分层 20+5，map=25、reduce=3；入队 `priority=L1`；请求体只出 S 代号 |
| ④ 失败段重跑 | `tests/test_retry.py` | 10 | 3 段中第 2 段失败，重跑后 map 累计 4 次，且第 1、3 段调用次数仍为 1 |
| ⑤ 引用校验器 | `tests/test_citations.py` | 17 | 5 条规则各 1 正 1 反，反例断言规则码 `anchor_unknown` / `anchor_reversed` / `quote_not_in_transcript` / `segment_not_visible` / `duplicate_citation` |
| ⑥ 回顾稿 | `tests/test_retro.py` | 12 | 请求体不含不公开分段、`resource_leads`、`action_items`；闭门会经真实路由返回 409 |
| ⑦ 导出 409 | `tests/test_export.py` | 18 | 开关关闭时 409（并断言不是 500、不是空 200），开关打开时 200 |
| ⑧ 无外出站 | `tests/test_egress.py` | 12 | 全链路 `socket.connect` 与 `getaddrinfo` 均为零次；反向对照故意拨号，断言绊线响并记录被拦主机；白名单未配置时为空集（fail closed） |

### 反向对照（每块都能变红）

`docs/checks/mutation.log` 记录 13 处注入缺陷的执行结果，13/13 被判红。示例：

| 注入缺陷 | 期望 | 实测 |
| --- | --- | --- |
| 并发上限改成 64 | 套件变红 | 红（`test_concurrency.py`） |
| 分层阈值改成 10000 | 套件变红 | 红（`test_pipeline.py`） |
| 转写不再脱敏 | 套件变红 | 红 |
| 请求 meta 混入真实姓名 | 套件变红 | 红 |
| 重跑改为全部段 | 套件变红 | 红 |
| 删除引用规则 R3 | 套件变红 | 红 |
| 关闭闭门会闸门 | 套件变红 | 红 |
| 导出开关恒真 | 套件变红 | 红 |
| 出站闸门恒放行 | 套件变红 | 红 |

## 5. 接入真实实现时怎么换

1. 用真实 `Gateway` 实现替换 `RecordingGateway`（`create_app(gateway=...)` 或 `summarize_meeting(..., gateway)` 注入点）。
2. 真实实现的 `ops.meeting` 若符号不同，在 `tests/conftest.py` 增加适配层，保持测试断言语义不变。
3. 出站白名单由 `load_allowed_hosts()` 从 `OPS_MEETING_ALLOWED_HOSTS` 现读：生产设为真实网关域名，测试里用 `EgressGuard` 断言零外泄；未配置时白名单为空集，任何主机都不可达。
4. 队列从本地 list 换成 Redis：`enqueue_summary` 的 `priority` 仍写 `L1`。

## 6. 数据说明

全部样本为虚构：`tests/conftest.py` 中的中文姓名仅用于证明脱敏生效，不指向任何真实个人；`org_id` / `site_id` / `meeting_id` 为随机 UUID 形态的假值。仓库不出现客户名称。
