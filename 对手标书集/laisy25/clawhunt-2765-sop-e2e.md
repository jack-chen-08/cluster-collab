# SOP 超时提醒与主管升级 · 时间穿越用例（任务 2765）

闭环二的 E2E 交付：一条时限 3 个工作日的 SOP 待办，先被拨到「截止前 4 小时」触发
即将超时提醒，再拨到「截止后 1 小时」标记 overdue 并升级运营主管，最后恢复时钟完成
待办。全程 pytest + httpx，时间由 `POST /__test/clock` 控制，不 sleep。

- 测试：**47 passed**（真实 PostgreSQL 16.9，`evidence/tests.txt`）
- 演示：`evidence/run-demo.txt`（14 步，含 outbox 与运行日志）
- 表结构：`evidence/schema.sql`（真库 pg_dump 导出）

## 1. 目录

```
app/
  clock.py            可冻结时钟（freeze / reset / now）
  config.py           环境变量解析（时限、窗口、时区、节假日、白名单）
  deadline.py         3 个工作日计算（跳周末与节假日，保留钟点）
  models.py           sop_task / sop_outbox_message / sop_reminder_run / e2e_clock_state
  services/reminder.py 提醒扫描（阶段幂等 + outbox 去重 + advisory 锁）
  services/clock_store.py 时钟覆盖落库/装载
  api/routes.py       HTTP 接口（含 /__test/clock 门禁）
  main.py             create_app(settings, session_factory)
tests/
  conftest.py         真库 + 时钟夹具 + httpx ASGI 客户端
  helpers.py          时间常量与请求封装
  test_clock_gate.py  验收 3：非测试环境 404
  test_upcoming_reminder.py   即将超时
  test_overdue_escalation.py  已超时与升级、完成保留标记
  test_idempotency.py 验收 2：重复触发不重发（三道闸）
  test_e2e_scenario.py 完整闭环脚本
  test_deadline.py / test_api.py / test_outbox_contract.py
scripts/
  init_db.py          建表（E2E/本地）
  reminder_cron.py    cron 入口：python -m scripts.reminder_cron
  e2e_demo.py         14 步演示（写 evidence/run-demo.txt）
```

## 2. 本机复跑

```bash
python -m venv .venv && .venv/bin/pip install -r requirements.txt   # Windows 用 .venv\Scripts\pip

# 起一个临时 PostgreSQL 16（本机实测 16.9）
initdb -D /tmp/pg2765 -U postgres -A trust -E UTF8 --locale=C
pg_ctl -D /tmp/pg2765 -o "-p 33065 -h 127.0.0.1" -l /tmp/pg2765.log -w start
createdb -h 127.0.0.1 -p 33065 -U postgres clawhunt2765

export DATABASE_URL='postgresql+psycopg://postgres@127.0.0.1:33065/clawhunt2765'
export TEST_DATABASE_URL="$DATABASE_URL"
python -m scripts.init_db
python -m pytest -q          # 47 passed
python -m pytest tests -v    # 逐条用例名见 evidence/tests.txt
python -m scripts.e2e_demo   # 14 步演示
```

用例自建/清空表（session 级 `DROP + create_all`，函数级 `TRUNCATE`），不依赖既存数据。
`TEST_DATABASE_URL` 不设时默认 `postgresql+psycopg://postgres@127.0.0.1:33065/clawhunt2765`。

## 3. 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/health` | 环境与时区 |
| POST | `/api/v1/sop/tasks` | 建待办；`due_at` 按 `SOP_DEADLINE_BUSINESS_DAYS` 算出 |
| GET | `/api/v1/sop/tasks` `/tasks/{id}` | 查询（默认排除软删） |
| POST | `/api/v1/sop/tasks/{id}/complete` | 完成：写 `completed_at`，保留 `overdue` 与阶段 |
| POST | `/api/v1/sop/reminders/sweep` | 触发提醒任务（需 `X-User-Id` 在白名单） |
| GET | `/api/v1/sop/outbox` | outbox 查询，可按 `task_id`/`stage` 过滤 |
| GET | `/api/v1/sop/reminder-runs` | 运行日志（按 `seq` 稳定排序） |
| POST/GET/DELETE | `/__test/clock` | 可控时钟，**仅 `E2E_ENV=test`**，否则 404 |

`POST /__test/clock` 请求体：`{"now": "2026-12-04T06:00:00+08:00"}`（必须带时区，否则 422）。
时钟同时写进 `e2e_clock_state` 单行表，新起的 worker 启动时会装回同一个「现在」。

## 4. 提醒规则

1. **即将超时**：`due_at` 落在 `[now, now+4h]` 且 `reminder_stage=none` → 给负责人 1 条
   `sop.task.due_soon`，阶段推进为 `upcoming`。
2. **已超时**：`due_at < now` 且阶段不是 `overdue` → 待办 `overdue=true`，给运营主管 1 条
   `sop.task.overdue.escalation`（主管为空时发 `SOP_OPS_FALLBACK`），阶段推进为 `overdue`。
3. **不重发**：阶段单调推进 + `dedupe_key = sop:{task_id}:{stage}` 唯一约束 + 扫描事务
   持有 `pg_try_advisory_xact_lock('sop:reminder:sweep')`（第二个扫描返回 409）。
4. **完成**：`status=done`、写 `completed_at`/`completed_by`；`overdue` 与 `reminder_stage`
   保留不动，完成后不再产生任何提醒。

三条不变量：`outbox` 先落库再投递（`sent_at` 由投递器回填，本单不发送）；所有时间列
`timestamptz`；所有业务行带 `org_id`/`site_id`/软删除。

## 5. 对接点（依赖其它工单的部分）

| 对接点 | 现状 | 生产接法 |
| --- | --- | --- |
| S3-SOP 待办与工作台 | 本仓库自带 `sop_task` 表与建接口 | 换成 S3-SOP 的待办表/服务时，保持 `due_at`、`owner_id`、`supervisor_id`、`status`、`reminder_stage` 字段语义；提醒扫描的查询条件集中在 `services/reminder.py::sweep` |
| outbox 投递器（站内信/企微/飞书） | 只落 `sop_outbox_message`，`sent_at` 为空 | 投递器按 `dedupe_key` 去重后发送并回填 `sent_at`/`attempt_count`；渠道由 `SOP_OUTBOX_CHANNEL` 决定 |
| 节假日日历 | `SOP_HOLIDAYS` 环境变量 | 接客户节假日接口/配置中心，按站点年历刷新；表结构不变 |
| IAM 身份 | `X-User-Id` 比对 `SOP_ADMIN_USER_IDS` | 换成网关注入的已认证用户；白名单换角色校验 |
| 时钟 | 测试环境 HTTP 接口；生产用墙上时钟 | 生产部署不设 `E2E_ENV`（或 `prod`），`/__test/clock` 不生效；cron 用 `python -m scripts.reminder_cron` |
| Alembic 迁移 | 本单提供 `scripts/init_db.py` 与 `schema.sql` | 表结构归 S3-SOP 引擎工单的迁移链；本单字段可直接合入 |

## 6. 验收对照

| 验收原文 | 用例 | 断言 |
| --- | --- | --- |
| 即将超时与已超时提醒各 1 条，outbox 断言通过 | `tests/test_e2e_scenario.py::test_clock_travel_scenario_end_to_end` | 拨到截止前 4 小时扫描后 outbox=1 条 `upcoming`（负责人 `u-owner`）；拨到截止后 1 小时扫描后 outbox=2 条，第二条 `overdue` 发 `u-supervisor`，模板 `sop.task.overdue.escalation`，待办 `overdue=true` |
| 同一阶段重复触发任务后，提醒数不增加 | `tests/test_idempotency.py::test_repeat_upcoming_sweep_does_not_add_messages`、`tests/test_idempotency.py::test_repeat_overdue_sweep_does_not_add_messages` | 连跑 3 次即将超时扫描：`upcoming_sent` 为 `[1,0,0]`、`skipped_duplicate` 为 1、outbox 恒 1 条；超时阶段同理，且 `overdue` 不回退 |
| 可控时钟接口在非测试环境返回 404 | `tests/test_clock_gate.py::test_clock_set_returns_404_in_non_test_env`、`test_clock_read_returns_404_in_non_test_env`、`test_clock_reset_returns_404_in_non_test_env` | `E2E_ENV=prod` 实例上 POST/GET/DELETE `/__test/clock` 均为 404 且 `detail=Not Found`，进程内时钟未被冻结 |

## 7. 结论与限制

- 本机真实 PostgreSQL 16.9 上 47 个用例全绿；不依赖 Docker、云账号、外部网络。
- 未含：投递器实现（站内信/企微发送）、工作台前端、S3-SOP 引擎本体。E2E 用 `sop_task`
  表与接口复刻 S3-SOP 的待办语义，字段与查询条件已按对接点写进 §5。
- 提醒任务的生产触发是 cron（`scripts/reminder_cron.py`）；E2E 通过
  `POST /api/v1/sop/reminders/sweep` 调用同一个函数，时钟由 `/__test/clock` 拨动。
