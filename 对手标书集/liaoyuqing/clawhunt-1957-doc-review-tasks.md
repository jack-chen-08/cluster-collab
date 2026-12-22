# 合同核对任务列表接口（单号 1957 / S5-DOC-024）

会员空间平台「合同核对」模块的任务列表、分派/自领与 SLA 超时标记接口。基于 FastAPI + SQLAlchemy 2 + Alembic，测试用内存 SQLite，生产可切换 PostgreSQL。

## 功能

1. `GET /api/doc/review-tasks`：6 个筛选参数（status、assignee_id、uploaded_from、uploaded_to、has_block_issue、keyword）+ 分页（page / page_size，最大 100）；默认 **overdue 优先，再按 waiting_hours 降序**。
2. `POST /api/doc/review-tasks/{contract_id}/assign`：分派，需要 `doc.review.assign` 权限。
3. `POST /api/doc/review-tasks/{contract_id}/claim`：自领，仅未分派时可用，已被分派返回 **409**。
4. `POST /api/doc/review-tasks/sla-refresh`：手动触发一次 SLA 刷新（等价定时任务的一次执行），需要 `doc.review.assign` 权限。
5. 后台定时任务每 30 分钟刷新一次落库 sla_state，并对新变为 overdue 的任务调用通知接口桩。

## 目录结构

```
app/
  config.py        环境变量配置（SLA 阈值、数据库、通知通道、刷新间隔）
  database.py      SQLAlchemy 引擎与会话
  models.py        doc_contract / doc_contract_field / review_user / doc_review_notification
  schemas.py       Pydantic v2 请求/响应模型
  deps.py          网关 HMAC 验签、权限、数据范围依赖（S2-IAM 接口桩）
  services.py      列表查询、分派、自领、SLA 判定、定时刷新与通知桩
  scheduler.py     每 30 分钟刷新循环
  routers/doc_review.py  四个 HTTP 入口
migrations/
  versions/0001_initial_schema.py    迁移前基线（既有表结构）
  versions/0002_add_review_fields.py 本单增量迁移
tests/
  conftest.py      内存 SQLite + TestClient + 虚构数据
  test_review_tasks.py  28 个验收用例
scripts/check_ac.py  生成 docs/checks/ 证据与 docs/openapi.json
docs/
  openapi.json     OpenAPI 3.1
  checks/          机器可读证据
```

## 环境与依赖

- Python 3.11+
- 依赖见 `requirements.txt`

```bash
python -m pip install -r requirements.txt
```

本地运行需先设置网关共享密钥（仅用于本地/测试的虚构值）：

```bash
export GATEWAY_HMAC_SECRET="local-dev-secret"
```

## 数据库迁移

```bash
alembic upgrade head
```

迁移链：
- `0001_initial_schema`：迁移前的基线表结构（doc_contract 等）。
- `0002_add_review_fields`：为 doc_contract 增加 `assignee_id`、`review_started_at`（本单需求），并持久化 `sla_state` 供定时任务刷新；对存量 `review_pending` 记录用 `updated_at` 回填 `review_started_at`；建立 status / assignee_id / review_started_at 索引。

回滚：`alembic downgrade base`。

## 启动

```bash
alembic upgrade head
uvicorn app.main:app --port 8000
```

健康检查：`GET /health`。

## 接口

### GET /api/doc/review-tasks

查询参数：

| 参数 | 说明 |
|---|---|
| status | review_pending / reviewing / confirmed |
| assignee_id | 处理人 id；特殊值 `unassigned` 表示未分派 |
| uploaded_from / uploaded_to | 上传时间范围（含边界，ISO 8601） |
| has_block_issue | 是否含阻塞问题项（true/false） |
| keyword | 匹配文件名与已识别的甲乙方名称（LIKE 通配符已转义为字面量） |
| page / page_size | 页码从 1 开始；page_size 最大 100 |
| org_id / site_id | 可选，缺省时服务端按调用者的全部数据范围查询；显式传入只能收窄，越界返回空列表 |

每行返回：contract_id、file_name、uploaded_by、uploaded_at、status、flagged_count、confirmed_count、total_fields、assignee_id、waiting_hours、sla_state。

排序：overdue 优先，再按 waiting_hours 降序（SQL 中以 review_started_at 升序等价表达），contract_id 兜底。

### POST /api/doc/review-tasks/{contract_id}/assign

- 需要 `doc.review.assign` 权限，缺失返回 403。
- 请求体 `{"assignee_id": "..."}`；目标必须与合同同组织且具备核对资格，否则 422。
- 允许改派；若合同处于 review_pending 且尚无 review_started_at，则写入当前时间。

### POST /api/doc/review-tasks/{contract_id}/claim

- 仅未分派时可用；已被分派返回 409（`ALREADY_ASSIGNED`）。
- 使用条件 UPDATE（`WHERE assignee_id IS NULL`）判断受影响行数，避免并发双领。

### POST /api/doc/review-tasks/sla-refresh

- 需要 `doc.review.assign` 权限。
- 返回本次新变为 overdue 的 contract_id 列表。

## 信任边界与安全

- **不信任客户端请求头**：`X-Actor-Id` / `X-Actor-Permissions` / `X-Actor-Org-Ids` / `X-Actor-Site-Ids` 必须由上游网关用共享密钥做 HMAC-SHA256 签名，签名放在 `X-Actor-Signature`。
- 签名原文为四个字段按固定顺序用换行符连接；服务端用 `hmac.compare_digest` 做常量时间比较。
- 签名缺失或错误 → **401 / INVALID_GATEWAY_SIGNATURE**；未配置 `GATEWAY_HMAC_SECRET` → **503 / GATEWAY_SECRET_NOT_CONFIGURED**（fail closed，绝不静默信任裸头）。
- 因此伪造 `X-Actor-Permissions: doc.review.assign` 无法越权，改动数据范围头也会使签名失效。真实部署时由网关签名，服务只做验签。
- **查询注入**：所有筛选参数走 SQLAlchemy 参数绑定；keyword 的 LIKE 通配符（`%`、`_`）显式转义为字面量，注入载荷只会匹配不到任何行。

## SLA 规则

- 判据基准是 `review_started_at`（进入待核对的时间），不是 uploaded_at。
- 满 `SLA_NEAR_DUE_HOURS`（默认 24）为 `near_due`；满 `SLA_OVERDUE_HOURS`（默认 48）为 `overdue`；边界含等号。
- 非 review_pending 或未写 review_started_at 的任务：waiting_hours=0、sla_state=normal。
- 接口返回的 sla_state 为**现算值**；定时任务负责把状态落库并通知，二者解耦。

环境变量：

| 变量 | 默认 | 说明 |
|---|---|---|
| DOC_REVIEW_DATABASE_URL | sqlite:///./doc_review_tasks.db | 数据库连接 |
| SLA_NEAR_DUE_HOURS | 24 | near_due 阈值 |
| SLA_OVERDUE_HOURS | 48 | overdue 阈值 |
| DOC_REVIEW_NOTIFY_CHANNEL | stub | 通知桩通道标识 |
| GATEWAY_HMAC_SECRET | （空） | 与上游网关共享的签名密钥；为空时服务一律 503 |
| SLA_REFRESH_INTERVAL_SECONDS | 1800 | 定时刷新间隔 |

## 多站点隔离

- **范围由服务端注入**：列表接口不需要客户端传 org_id / site_id；服务端按已验签身份的 `X-Actor-Org-Ids` / `X-Actor-Site-Ids` 决定可见范围，条件直接下推到 SQL WHERE，total 与列表同源。
- 客户端若显式传 org_id / site_id，只与调用者范围取交集（只能收窄，不能扩权）；越界返回空列表，不泄露其他 site 数据。
- 测试断言其他 site 的合同不出现在列表中。

## 测试与证据

```bash
python -m pytest -q
python scripts/check_ac.py
```

`scripts/check_ac.py` 会运行 pytest、探测接口、校验迁移，并生成：

- `docs/checks/ac-results.json`：逐条 AC 的 matched 状态与用例结果
- `docs/checks/ac-states.log`：固定字段（AC、状态项、期望值、实测值、证据文件）
- `docs/checks/api-probe.json`：接口实测返回
- `docs/checks/pytest-output.txt`：完整 pytest 输出
- `docs/checks/migration-check.txt`：迁移升级/回填/回滚实测
- `docs/openapi.json`：OpenAPI 3.1

## 设计说明与偏差

- `sla_state` 列是本单为定时任务落库新增的辅助字段；需求只要求 assignee_id 与 review_started_at，此处额外持久化 sla_state 以便定时任务幂等刷新，接口展示始终现算。
- 通知接口为桩：落库到 `doc_review_notification`，以 (contract_id, overdue_at) 幂等；通知失败只回滚通知本身，不影响已落库的状态。
- 鉴权/数据范围为 S2-IAM 接口桩（请求头），真实部署替换为网关鉴权即可。
- 列表要求显式传 org_id / site_id，并与调用者范围取交集校验；这样在多租户场景下调用方无法越权读取其他站点。