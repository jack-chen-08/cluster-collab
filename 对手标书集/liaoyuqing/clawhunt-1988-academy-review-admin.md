# 学院评价管理接口（/api/admin/academy/reviews）

会员空间平台 · 学院 v1 · 后台课程评价管理：筛选、隐藏、恢复、审核与员工回复。
FastAPI + SQLAlchemy 2 + Alembic + PostgreSQL 16。

## 接口一览

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | /api/admin/academy/reviews | 列表：课程 / 课期 / 讲师 / 评分区间 / status / 是否有文字 / 时间段；排序与分页 |
| GET | /api/admin/academy/reviews/{id} | 单条详情 |
| POST | /api/admin/academy/reviews/{id}/hide | 隐藏评价，body 必填 `hidden_reason`（≤100 字） |
| POST | /api/admin/academy/reviews/{id}/restore | 恢复展示 |
| POST | /api/admin/academy/reviews/{id}/approve | 通过 pending 评价 |
| POST | /api/admin/academy/reviews/{id}/reject | 驳回 pending 评价 |
| PUT | /api/admin/academy/reviews/{id}/reply | 员工回复（≤300 字），返回 `reply_label = 学院回复` |

所有路由都要求 `academy.review.moderate` 权限；评价正文（`rating_overall`、`comment`）不可写，
请求体带这两个字段一律 422（`review_body_immutable`）。

## 环境变量

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `ACADEMY_REVIEW_DATABASE_URL` | 是 | SQLAlchemy URL，例：`postgresql+psycopg://postgres:<password>@<db-host>:<db-port>/<db-name>` |
| `ACADEMY_REVIEW_REDIS_URL` | 否 | 可选 pub/sub 侧通道，不填则只写 outbox |
| `ACADEMY_REVIEW_EVENT_PREFIX` | 否 | 事件频道前缀，默认 `academy:review` |
| `ACADEMY_REVIEW_MAX_PAGE_SIZE` | 否 | 列表页大小上限，默认 50 |

口令、主机与端口一律从环境变量读取，仓库内不出现任何真实连接串。

## 运行

```
python -m pip install -r requirements.txt
export ACADEMY_REVIEW_DATABASE_URL='postgresql+psycopg://postgres:<password>@<db-host>:<db-port>/<db-name>'
python -m alembic upgrade head
python -m uvicorn app.main:app --host <bind-host> --port <bind-port>
```

## 测试

测试直接连真实 PostgreSQL 16（无 SQLite 替身）：每个用例建一个临时 schema、
跑一次 `alembic upgrade head`，用例结束即 DROP。

```
python -m pip install -r requirements-dev.txt
export ACADEMY_REVIEW_DATABASE_URL='postgresql+psycopg://postgres:<password>@<db-host>:<db-port>/<db-name>'
python -m pytest
```

预期输出 `58 passed`（实测约 5 分 22 秒，见 `docs/checks/pytest-full.log`）。证据日志见 `docs/checks/`。

## 模块

| 路径 | 职责 |
| --- | --- |
| `app/routes.py` | 路由与请求体守卫（`review_body_immutable`） |
| `app/services.py` | 筛选、状态流转、审计写入、事件发出 |
| `app/events.py` | 事务性 outbox + 可选 Redis 发布 |
| `app/schemas.py` | 严格请求体（`extra=forbid`） |
| `app/iam.py` | S2-IAM 接口桩：员工身份与 `academy.review.moderate` |
| `app/models.py` | 评价、审计日志、事件 outbox 三张表 |
| `alembic/` | 迁移 |

## 对接点与桩说明

- **S2-IAM**：本期以 `app/iam.py` 的 `current_staff` 从网关注入的请求头构造员工主体。
  正式 IAM 上线后，只要把该依赖换成真实实现、保留 `academy.review.moderate` 权限名即可，
  路由与服务层签名不变。
- **S2-INFRA 实时通道**：`academy.review.changed` 先写 `academy_review_event_outbox` 表，
  由投递进程（本单范围外）读取并转发；`app/events.py` 的 `RedisPublisher` 是可选的即时镜像。
- **小程序端**：回复以 `reply` 字段与 `reply_label = 学院回复` 返回，由小程序渲染在评价下方。

## 数据

测试与示例数据全部为虚构的课程、讲师与会员标识，不含任何真实个人信息或企业信息。