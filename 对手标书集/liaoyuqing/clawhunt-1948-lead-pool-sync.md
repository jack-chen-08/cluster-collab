# academy_lead_sync — 非会员学院报名写入招商线索池

监听 `academy.enrollment.created` / `academy.application.submitted`，对非会员报名写入招商线索池（source=academy），回填 `lead_id`。

## 运行与测试
```
python -m venv .venv
.venv/Scripts/activate        # Windows
pip install -r requirements.txt
python -m pytest -v
```
实测：**20 passed**，退出码 0（完整输出见 `docs/checks/pytest-output.txt`）。逐条 AC 的机器可读证据见 `docs/checks/ac-states.log`。

## 目录
- `academy_lead_sync/`：app.py（FastAPI 入口）、consumer.py（核心消费逻辑）、phone.py（手机号摘要与加密）、lead_client.py（线索接口协议与 mock）、dlq.py、alerts.py、models.py、db.py、config.py
- `alembic/`、`alembic.ini`：数据库迁移
- `tests/`：AC1 去重合并与回填、AC2 会员不调接口、AC3 重试与死信、载荷与客户端、应用冒烟、迁移

## 迁移
首次建库或升级表结构使用 Alembic：
```
# 连接串由环境变量 ALEMBIC_DATABASE_URL 提供；缺省读取 alembic.ini
alembic upgrade head
```
`alembic/versions/0001_initial.py` 建立与 `models.py` 一致的六张表：lead、lead_follow_up、acad_enrollment、acad_application、dead_letter_message、ops_alert。测试 `tests/test_migrations.py` 断言 `alembic upgrade head` 后六张表齐全且与模型元数据一致。

## 线索接口对接点（生产替换 mock 处）
`LeadClient` 协议三个方法，生产实现应调用 CRM 线索接口 `POST /api/internal/leads`：

| 方法 | 用途 | 请求/返回要点 |
|---|---|---|
| `find_open_lead_by_phone_hash(phone_hash)` | 查同摘要未关闭线索 | 返回 `{"lead_id": ...}` 或 `None` |
| `create_lead(payload)` | 新建线索 | payload 见下；返回 `lead_id` 与 `created` |
| `append_follow_up(lead_id, payload)` | 追加跟进（互动类型=活动） | 返回 `follow_up_id` |

- 新建线索：`POST /api/internal/leads`
- 追加跟进：`POST /api/internal/leads/{lead_id}/follow-ups`

payload 字段：`phone_hash`（仅摘要，不传明文）、`source="academy"`、`source_detail{course_no, session_id, course_category}`、`industry_direction`（课程赛道标签）、`demand="参加学院课程：{课程名}"`。

失败语义：接口抛 `LeadInterfaceError` 视为可重试；重试 `max_attempts` 次（默认 5，指数退避）后入死信并生成运营告警。

## 事件与回填
- `academy.enrollment.created` 回填 `acad_enrollment.lead_id`；`academy.application.submitted` 回填 `acad_application.lead_id`。按事件类型选择目标表，不按 id 猜表。
- `member_flag=true` 的会员报名事件完全不调用线索接口（调用次数为 0）。

## 环境变量
`ACADEMY_DB_URL`、`ACADEMY_LEAD_API_BASE_URL`、`ACADEMY_LEAD_API_PATH`、`ACADEMY_LEAD_API_TOKEN`、`ACADEMY_PHONE_HASH_SALT`、`ACADEMY_PHONE_CIPHER_KEY`（Fernet key，缺失时拒绝加密，避免明文落库）、`ACADEMY_LEAD_MAX_ATTEMPTS`、`ACADEMY_LEAD_BACKOFF_BASE`、`ACADEMY_LEAD_BACKOFF_MAX`。全部配置只从环境变量读取。

## 对接点与边界
- 事件总线未内置订阅器，由中间件消费者调用 `AcademyLeadSyncConsumer.consume(event)`。
- 线索接口为内存 mock，契约与错误码已固定，替换为实现同一协议的真实客户端即可。
- 全部数据虚构，不含真实个人信息或企业信息。
