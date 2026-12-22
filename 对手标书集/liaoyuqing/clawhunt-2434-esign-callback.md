# GoEssl 电子签回调网关（Sales E-Sign Callback）

接单号 2434 的交付工程。目标：把第三方电子签服务商的 webhook 回调做成**验签严格、幂等、秒回**的入口，业务处理全部异步化；并提供同逻辑的**对账补偿任务**，解决回调丢失导致的合同状态停摆。

- 技术栈：Python 3.11 / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（所有表都在同一 schema 下，默认 `esign_callback`）
- 回调入口：`POST /api/sales/esign/callback`
- 异步队列：`sales_esign_events` 表 + `FOR UPDATE SKIP LOCKED` 租约领取（不依赖 Redis / 境外 SDK）
- 补偿任务：每 15 分钟扫 `signing` 且 > 2 小时无事件的合同，`get_flow` 后走与回调完全相同的状态机

## 1. 目录

```text
app/
  api/            callback.py（回调）/ worker_api.py（运营与查询）/ dev.py（仅测试）
  esign/          base.py（协议与验签）/ mock_provider.py / http_provider.py / registry.py
  services/       callback.py 入口 / processing.py 状态机 / queue.py 队列 / compensation.py 补偿 / notify.py 通知桩
  models.py       sales_contracts / contract_signers / sales_esign_events / contract_attachments /
                  dead_letters / internal_outbox / esign_notices / compensation_runs
  worker.py       独立工作进程：队列循环 + 补偿调度
migrations/       0001 建表迁移（全部对象带 schema 前缀）
tests/            46 个用例（单测 + ASGI 并发 + 端到端补偿）
docs/checks/      acceptance.md（逐条 AC 对照）、README 说明的证据索引
evidence/         真实运行日志（pytest、alembic、演示脚本）
scripts/          demo_walkthrough.py（HTTP 演示，产出 evidence/demo-walkthrough.log）
```

## 2. 安装与运行

```bash
python -m venv .venv          # 已有 Python 3.11 时可跳过
python -m pip install -r requirements.txt -r requirements-dev.txt
```

环境变量（全部来自环境变量，详见 `.env.example`）：

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `ESIGN_DATABASE_URL` | 是 | PostgreSQL 16 DSN，例如 `postgresql+psycopg://<user>:<pwd>@<host>:<port>/<db>` |
| `ESIGN_SCHEMA` | 否 | 本服务独占 schema，默认 `esign_callback` |
| `ESIGN_CALLBACK_SECRET` | 是 | 与服务商共享的 webhook 签名密钥 |
| `ESIGN_PROVIDER` | 否 | 当前只有 `mock`（真实适配器留给接入时实现） |
| `ESIGN_ADAPTER_MODE` | 否 | `inprocess`（默认，注册 Mock）/ `http`（注册 HTTP 适配器骨架） |
| `ESIGN_SIGNING_IDLE_HOURS` | 否 | 判空窗口，默认 2（小时） |
| `ESIGN_COMPENSATION_SCAN_INTERVAL_SECONDS` | 否 | 补偿扫描间隔，默认 60；**生产设为 900 即每 15 分钟** |
| `ESIGN_DEV_TOOLS` | 否 | `true` 时挂载 `/api/dev/*` 造数与造静默接口，默认关闭 |
| `ESIGN_OPS_TOKEN` | 否 | 设置后运营接口要求带该令牌的 Authorization 头 |
| `ESIGN_ATTACHMENT_BUCKET_DIR` | 否 | 签章 PDF 落盘目录，默认 `./var/esign-bucket` |

执行迁移与启动：

```bash
export ESIGN_DATABASE_URL='postgresql+psycopg://<user>:<pwd>@<host>:<port>/<db>'
export ESIGN_CALLBACK_SECRET='<shared secret>'
python -m alembic upgrade head        # 建表，期望末行 running upgrade  -> 0001_esign, init_esign_callback
python -m alembic check               # 期望：No new upgrade operations detected.
uvicorn app.main:app --host 0.0.0.0 --port 8000
python -m app.worker                  # 另起进程：队列消费 + 补偿调度
```

健康检查：`GET /health` → `{"status":"ok"}`。

## 3. 回调协议

请求头：`X-Esign-Signature`（HMAC-SHA256 hex）、`X-Esign-Timestamp`、可选 `X-Esign-Provider`。签名原文 = `timestamp + "." + 原始报文`，密钥 = `ESIGN_CALLBACK_SECRET`。

响应：

| 场景 | 状态码 | body / 头 |
| --- | --- | --- |
| 验签通过、首次落库 | 200 | `{"accepted":true,"duplicate":false,"code":"accepted"}`，`X-Esign-Result: accepted` |
| 同一 `event_id` 再次投递 | 200 | `{"duplicate":true,"code":"duplicate"}` |
| 未知 `event_type` | 200 | `code=ignored` |
| 验签失败 / 缺签名头 | 401 | `{"detail":{"code":"invalid_signature"}}`，仅写告警日志，不落任何业务数据 |
| 报文超限（默认 256 KB） | 413 | `code=payload_too_large` |

回调只做「验签 → 解析 → 去重 → 落 `sales_esign_events` → 200」，不做任何业务写入；业务由 `app.worker` 异步消费。

## 4. 状态机

| 事件 | 合同 | 副作用 |
| --- | --- | --- |
| `signer_notified/viewed/signed` | 不变 | 签署方状态只前进（`pending→notified→viewed→signed`），全签完则 signed |
| `signer_rejected` | `rejected` | 记录拒绝原因，通知合同负责人（桩） |
| `flow_expired` | `expired` | 通知合同负责人（桩） |
| `flow_cancelled` | `draft` | 已 signed 的不降级 |
| `flow_completed` | `signed` | 下载签章文件 → 校验非空且 `%PDF-` → 存附件 `type=signed_pdf` → 写 `contract.signed` 内部事件（幂等键 `contract.signed:<合同 ID>`） |

`signed / rejected / expired` 是终态：后到的非终态事件只记日志，不改状态；事件本身仍记为 `processed`。

失败重试：1、5、15 分钟退避（第 4、5 次仍 15 分钟），第 5 次失败入 `dead_letters` 并通知技术负责人（桩）。

## 5. 补偿任务

`python -m app.worker` 每 `ESIGN_COMPENSATION_SCAN_INTERVAL_SECONDS`（生产 900 秒）扫描 `sales_contracts.status='signing'` 且 `last_event_at` 为空或早于 `now-2h` 的合同，调用服务商 `get_flow`，与回调走同一个 `EsignProcessor`：状态、签署方、签章附件、内部事件全部一致，且终态合同不会被补偿复活。每次扫描写一条 `compensation_runs` 记录（扫描数、变更数、错误数、明细）。

## 6. 测试

测试需要一台 PostgreSQL 16（用例会 `DROP SCHEMA IF EXISTS <ESIGN_TEST_SCHEMA> CASCADE` 后重建，**务必用专属 schema**）：

```bash
export ESIGN_TEST_DATABASE_URL='postgresql+psycopg://<user>:<pwd>@<host>:<port>/<db>'
export ESIGN_TEST_SCHEMA='esign_it'
export ESIGN_CALLBACK_SECRET='test-secret'
python -m pytest -q
```

期望输出（实测）：

```text
tests\test_callback_contract.py ........                                 [ 17%]
tests\test_compensation.py ......                                        [ 30%]
tests\test_concurrency.py .....                                          [ 41%]
tests\test_out_of_order.py .....                                         [ 52%]
tests\test_policy.py ..                                                  [ 56%]
tests\test_processing.py ...........                                     [ 80%]
tests\test_signature.py .........                                        [100%]
======================== 46 passed in 63.67s (0:01:03) ========================
```

| 文件 | 覆盖 |
| --- | --- |
| `tests/test_signature.py` | 验签、缺头、篡改、常量时间比较、未知事件 |
| `tests/test_processing.py` | 状态机逐条、终态保护、附件校验、退避与死信 |
| `tests/test_callback_contract.py` | 幂等、200 响应时长、退避区间、死信通知 |
| `tests/test_concurrency.py` | 同一事件并发 3 次只处理 1 次、伪造签名并发 3 次零写入、慢服务商下回调仍 < 1s、报文原样存 |
| `tests/test_out_of_order.py` | AC3：先 completed 后 viewed/cancelled/expired 仍 signed |
| `tests/test_compensation.py` | AC4：端到端补偿（HTTP 入口 + 真实队列 + 真实 PG） |
| `tests/test_policy.py` | 退避 1/5/15 分钟 × 5 次、补偿 15 分钟 / 2 小时窗口常量 |

每条 AC 的判据命令、期望值、边界值与失败长相见 [docs/checks/acceptance.md](docs/checks/acceptance.md)。

## 7. 演示（可复现）

`python scripts/demo_walkthrough.py` 会：建临时 schema → 跑迁移 → 起 TestClient → 依次演示伪造签名 401、重复投递、乱序事件、停发回调后补偿同步，并把结果写到 `evidence/demo-walkthrough.log`。默认不会碰任何共用 schema（脚本自建自删 `esign_demo`）。

## 8. Mock 对接点（接入真实服务商时改这里）

真实服务商不在此交付范围内，代码用 `MockEsignProvider` 打通全链路。接入时需要替换/补充的点：

1. `app/esign/base.py`：`EsignProvider` 协议（`verify_callback` / `parse_callback` / `get_flow` / `download_signed_file`）。
2. `app/esign/http_provider.py`：HTTP 适配器骨架，按服务商文档实现 `get_flow`、`download_signed_file` 的鉴权与字段映射。
3. `app/esign/registry.py`：把新适配器注册为 `ESIGN_PROVIDER` 的值；`main.create_app` 在 `ESIGN_ADAPTER_MODE=http` 时注册 HTTP 适配器。
4. `app/services/notify.py`：`Notifier` 协议是通知端口，现为桩（记录到 `esign_notices` 与内存列表）；接入企业 IM/邮件时实现同名方法即可，调用方无需改动。
5. 金额字段（如后续增加）一律以**分**为单位的整数存储；本单表结构不含金额列。

## 9. 安全

- 回调验签用 `hmac.compare_digest`，签名缺失、时间戳缺失、签名不匹配全部 401，且**不写任何行**（只有一条 warning 日志，含事件 ID、字节数与失败原因）。
- 运营接口可选令牌校验（`ESIGN_OPS_TOKEN`，常量时间比较）；`/api/dev/*` 仅在 `ESIGN_DEV_TOOLS=true` 时挂载，生产默认关闭。
- 仓库内不含任何真实密钥、真实客户数据；测试数据全部虚构。