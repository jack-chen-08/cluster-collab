# contract.signed 签约联动（S3-SALES-040 · 工单 2443）

FastAPI + SQLAlchemy 2 实现 `contract.signed` 事件处理器：在一个数据库事务里完成合同签署、
租约生成、预留转已租、报价 accepted、线索漏斗推进到 `signed`、写入 outbox `sales.contract_signed`，
事务提交后通知负责人与其主管（通知为桩）。所有示例数据均为虚构的演示数据。

## 1. 运行环境

- Python 3.11+（实测 3.11.9），FastAPI / SQLAlchemy 2 / Pydantic 2 / pytest 8
- 测试与演示默认使用 SQLite（`:memory:`），不依赖 PostgreSQL；生产可把 `DATABASE_URL` 换成 `postgresql+psycopg://...`
- 全部配置只从环境变量读取（见 `contract_signed/config.py`），不引入任何向境外发送数据的 SDK

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | `sqlite+pysqlite:///:memory:` | 数据库连接串 |
| `CONTRACT_SIGNED_MAX_ATTEMPTS` | `5` | 允许的连续失败次数，第 6 次失败进入死信表 |
| `CONTRACT_SIGNED_RETRY_BASE_SECONDS` | `2` | 退避基数：2/4/8/16/32…，封顶见下一项 |
| `CONTRACT_SIGNED_RETRY_MAX_SECONDS` | `300` | 退避上限 |
| `NOTIFY_TRANSPORT` | `stub` | 通知通道，当前只有桩实现 |

## 2. 安装、测试、启动

```bash
python -m venv .venv && . .venv/Scripts/activate      # Windows；Linux 用 .venv/bin/activate
git clone https://github.com/liaoyuqing/clawhunt-2443-contract-signed-outbox && cd clawhunt-2443-contract-signed-outbox
python -m pip install -r requirements.txt
python -m pytest -v --no-header          # 本机与匿名 clone 均为 23 passed
python tools/make_reports.py             # 重新生成 reports/ac1..ac4.log 与 reports/summary.json
python -m contract_signed                # 起 HTTP 服务，监听 PORT（默认 8000）
```

投递事件（curl 或签名服务的 webhook）：`POST /webhooks/contract.signed`，body 为下列信封；
重复投递同一 `message_id` 返回 `outcome=duplicate`，不会重复写租约/outbox。

```json
{"message_id": "msg-001", "topic": "contract.signed",
 "payload": {"contract_id": "<uuid>", "signed_at": "2026-12-09T10:30:00Z",
             "start_date": "2027-01-01", "end_date": "2027-12-31"}}
```

## 3. 处理流程（同一事务）

1. `sales_contracts.status=signed`、`signed_at=签署完成时间`、清空 `needs_manual_review`
2. 对合同下每个 `sales_contract_units` 生成一条 `sales_leases`（`contract_id/unit_id/workstation_ids/start_date/end_date/status=active`）；
   租约表由房态模型工单定义，此处按接口桩建表，唯一约束 `(contract_id, unit_id)`
3. 该报价名下、该单元的 `held` 预留改为 `converted`，写 `converted_at`
4. 关联报价 `status=accepted`
5. 漏斗状态机 `FunnelStateMachine.esign_signed()` 把线索推进到 `signed`（`trigger=esign`），同时置 `recycle_eligible=False`、
   `timeout_scan_eligible=False`（回收/超时扫描以这两个标志过滤）；`move(stage='signed')` 直接抛 `SIGNED_REQUIRES_ESIGN`
6. 写 `outbox_events`：`topic=sales.contract_signed`，`dedupe_key=contract_id`，唯一约束 `(topic, aggregate_id, dedupe_key)`
7. 提交后再做：通知负责人（`template=contract_signed_success`, `role=owner`）与主管（`role=supervisor`），再发布 outbox（置 `published_at`）

失败处理：

- 幂等：`inbox_messages.message_id` 唯一；已 `done` 的重复投递只累加 `deliveries`；换 `message_id` 重复投递同一合同也不会多出租约/outbox
  （`tests/test_ac2_idempotent.py` 两类投递都有断言：同 `message_id` 3 次、同合同换 3 个 `message_id`）
- 单元冲突：同单元存在其他合同在起租期内重叠的 `active` 租约时，整个业务事务回滚，随后新事务置
  `sales_contracts.needs_manual_review=true` + `manual_review_reason`，通知会所负责人（`template=contract_signed_manual_review`, `role=club_manager`），
  合同保持 `pending_sign`，不作废；该分支不消耗重试次数
- 其它失败（合同不存在、outbox 通道不可用、通知以外的异常）：`attempts+1`，按 `min(cap, base*2^(n-1))` 记 `next_attempt_at`；
  第 6 次失败写入 `dead_letters` 并置 `status=dead`，之后 `process_pending` 返回 `DEAD_LETTERED`

## 4. 下游订阅方的事件结构

`sales.contract_signed` 通过 outbox 发布（至少一次）；订阅方（业绩流水引擎、签约交接工作台）必须按
`headers.idempotency_key` = `sales.contract_signed:<contract_id>` 去重。

```json
{
  "event_type": "sales.contract_signed",      // 固定
  "event_version": 1,                          // 事件结构版本，破坏性变更时 +1
  "event_id": "msg-001",                      // 触发本次事件的入站 message_id
  "occurred_at": "2026-12-09T10:30:00Z",      // 合同签署完成时间（UTC）
  "org_id": "...", "site_id": "...",        // 多租户隔离
  "club_id": "club-hq-01",                    // 会所（业绩归属、交接责任会所）
  "company_name": "演示星河科技（虚构）",       // 签约企业（脱敏后的展示名）
  "contract_id": "...",                       // 合同 id（幂等键）
  "contract_no": "HT-DEMO-2026-0001",
  "quotation_id": "...", "lead_id": "...",
  "first_year_amount_cents": 12800000,        // 首年金额，单位：分，等于合同 first_year_amount_cents
  "currency": "CNY",
  "owner_id": "user-sales-001",              // 负责人（业绩归属人）
  "supervisor_id": "user-mgr-009",           // 负责人主管
  "unit_ids": ["unit-A101", "unit-A102"],     // 本次生成租约的单元
  "workstation_ids": ["ws-A101-1", ...]      // 对应工位
}
```

字段映射到订阅方：业绩流水取 `owner_id/supervisor_id/club_id/first_year_amount_cents/occurred_at`；
签约交接取 `contract_id/company_name/unit_ids/workstation_ids`。平台需重建或新增字段时只增字段不改义，`event_version` 随之递增。

## 5. 对接点（桩）

| 对接点 | 本仓库实现 | 替换方案 |
| --- | --- | --- |
| 房态模型工单 `sales_leases` / 房态占用查询 | `models.Lease` + `service._find_conflict` | 改调房态服务接口，冲突判定口径保持区间重叠 |
| 漏斗状态机 | `funnel.FunnelStateMachine` | 换真实状态机时保证 `signed` 仅 esign 可达、写同样的漏斗事件 |
| 消息中心 | `notify.DbNotifier` + `RecordedNotifier` 桩 | 实现 `NotificationSink.send()` 换成真实通道 |
| MQ 发布 | `outbox.publish_pending()` + 注入的 transport | 换成 Kafka/RocketMQ 生产者，保留 outbox 表与 `published_at` 语义 |

## 6. 证据与复现

- `reports/summary.json`：AC→命令→退出码→结论；`reports/ac1.log`…`ac4.log`、`reports/all.log` 为原始输出
- `reports/clean-run.log`：隔离目录副本 + 全新 venv 的安装、测试、报表生成全流程输出与 EXIT 码
- `reports/clone-run.log`：仓库发布后匿名 `git clone`（无凭据）的 `ls-remote`/`clone`/`pip install`/`pytest` 输出与 EXIT 码
- `python tools/make_reports.py` 的输出已被规范化（耗时、告警汇总、时间戳），因此在任意环境重复执行得到字节一致的 `reports/ac*.log`/`all.log`/`summary.json`
- 测试文件：`tests/test_ac1_integration.py`、`tests/test_ac2_idempotent.py`、`tests/test_ac3_conflict.py`、`tests/test_ac4_outbox.py`，
  补充 `tests/test_failure_retry.py`（退避/死信/漏斗唯一入口/通知失败隔离）、`tests/test_leases_multi.py`（首尾相接续租、区间重叠、无报价合同）
