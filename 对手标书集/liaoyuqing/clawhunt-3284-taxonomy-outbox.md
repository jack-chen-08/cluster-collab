# 字典变更事件发布（taxonomy change events · transactional outbox）

会员空间平台的字典（taxonomy）与标签（tag）在**生效、修改、停用、合并**时，需要把变更可靠地通知给
匹配引擎与搜索索引。本仓库把「业务写入」和「事件发布」用事务性 outbox 解耦：

* 业务变更与 outbox 事件在**同一个数据库事务**里提交，回滚时事件不会残留（AC2）；
* 后台发布器异步把事件投递给下游，失败按指数退避重试，超过上限进入死信（不丢事件、可观测）；
* 消费方按 `event_id` 幂等去重、按 `tag.version` 连续排序，解决 at-least-once 投递带来的重复与乱序。

技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（测试套件亦可在 SQLite 上运行）。

## 验收项对照

| 验收项 | 实现 | 证据 |
| --- | --- | --- |
| AC1 四类事件在对应操作后进入 outbox | `TaxonomyService.activate_tag / update_tag / deprecate_tag / merge_tags` 调用 `outbox.enqueue()`；草稿创建不发事件 | `tests/test_events.py`（四类事件逐条断言）、`evidence/demo-pg16.log` 的 `event type counts` |
| AC2 业务事务回滚时事件不落库 | 事件与业务写入共用同一 `Session`，服务层从不 `commit()`，事务边界在请求/调用方；回滚即一起回滚 | `tests/test_transactionality.py`、`evidence/demo-pg16.log` 的 `rollback probe outbox delta: 0` |
| AC3 事件结构文档写明每个字段 | `docs/event-schema.md` 字段级表格 + `docs/event-schema.json`（JSON Schema 2020-12）+ `docs/examples/*.json`；`scripts/check_schema_doc.py` 双向比对文档与 Schema，测试校验真实事件通过 Schema | `evidence/schema-doc-check.log`、`tests/test_schema_doc.py`、`tests/test_events.py` |
| 消费示例 | 两个订阅方实现 `search-index` / `matching-engine`，同一套幂等 + 版本排序协议 | `src/taxonomy_outbox/consumers/versioned.py`、`docs/consumer-guide.md`、`evidence/redis-e2e.log` |

## 数据流

```text
HTTP 请求 / 服务调用
        │  (同一事务)
        ▼
taxonomy_tag ──INSERT──► outbox_event(status=pending)
        │                        │
        │ COMMIT                 │ 后台发布器轮询（claim → publish → mark）
        ▼                        ▼
  业务表生效            下游通道：JSONL 文件 / Redis pub-sub
                                 │
                                 ▼
                     consumer_processed_event（幂等账本）
                     consumer_tag_state / consumer_pending_event（版本排序）
                     consumer_tag_projection（搜索索引 / 匹配引擎本地投影）
```

失败路径：`publish()` 抛错时记录 `last_error`、`attempts += 1`，按 `base * 2^(attempts-1)` 退避（封顶 `cap`）；
`attempts >= max_attempts` 时置 `status=dead` 并写 `dead_at`，保留在 outbox 供人工重放，不会静默丢弃。

## 目录结构

```text
src/taxonomy_outbox/
  config.py       环境变量配置（唯一配置来源，无硬编码）
  db.py           engine / session 工厂
  models.py       taxonomy / tag / outbox_event / consumer_* 表（SQLAlchemy 2）
  events.py       事件信封 Pydantic 模型 + build_event（序列化唯一入口）
  schema.py       JSON Schema 加载与 validate_event
  outbox.py       outbox 写入（与业务同事务）
  service.py      字典/标签领域操作，四类事件的生产者
  publisher.py    后台发布器：claim / publish / 退避 / 死信
  sinks.py        FileSink（默认 JSONL）、RedisSink、MemorySink
  api.py          FastAPI 路由（字典操作 + outbox 查询 + 手动触发发布）
  cli.py          命令行发布器（无 HTTP 场景）
  consumers/      版本化幂等消费者（search-index / matching-engine）
docs/             事件契约（Markdown + JSON Schema）与四类事件样例
migrations/       Alembic 版本（0001 初始结构）
scripts/          demo_flow.py、redis_e2e.py、check_schema_doc.py
tests/            pytest 套件（33 个用例）
evidence/         本次交付的真实运行日志
```

## 快速开始

```bash
python -m pip install -r requirements.txt

# 1) 配置：只从环境变量读取，参考 .env.example
export TAXONOMY_DATABASE_URL='postgresql+psycopg://user:password@host:5432/taxonomy'

# 2) 建表
python -m alembic upgrade head

# 3) 启动 API（工厂模式，配置在启动时读取）
python -m uvicorn taxonomy_outbox.api:create_app --factory --port 8000

# 4) 端到端演示：四类事件 → outbox → 发布 → 消费 + 回滚对照
python scripts/demo_flow.py

# 5) 测试（默认 SQLite；给出 TEST_DATABASE_URL 则在 PostgreSQL 上跑同一套用例）
python -m pytest -q
TEST_DATABASE_URL='postgresql+psycopg://user:password@host:5432/taxonomy_test' python -m pytest -q
```

> `scripts/demo_flow.py` 会 `drop_all` / `create_all`，请只对一次性测试库执行；生产环境请用 Alembic 迁移。

## 环境变量

| 变量 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `TAXONOMY_DATABASE_URL` | 是 | — | SQLAlchemy URL，生产用 `postgresql+psycopg://` |
| `TAXONOMY_OUTBOX_FILE` | 否 | `./outbox/events.jsonl` | 无 broker 时 JSONL 落盘路径 |
| `TAXONOMY_REDIS_URL` | 否 | 空 | 设置后改用 Redis pub/sub 投递 |
| `TAXONOMY_REDIS_CHANNEL` | 否 | `taxonomy.events` | Redis 频道名 |
| `TAXONOMY_PUBLISHER_BATCH_SIZE` | 否 | `50` | 单批 claim 上限 |
| `TAXONOMY_PUBLISHER_MAX_ATTEMPTS` | 否 | `5` | 超过后进入死信 |
| `TAXONOMY_PUBLISHER_BACKOFF_BASE_SECONDS` | 否 | `2.0` | 指数退避基数 |
| `TAXONOMY_PUBLISHER_BACKOFF_CAP_SECONDS` | 否 | `300.0` | 退避上限 |
| `TAXONOMY_PRODUCER_NAME` | 否 | `taxonomy-service` | 写入事件的 `producer` 字段 |

## HTTP 接口

| 方法 | 路径 | 说明 | 产生事件 |
| --- | --- | --- | --- |
| POST | `/api/v1/taxonomies` | 创建字典 | 否 |
| POST | `/api/v1/taxonomies/{taxonomy_code}/tags` | 创建草稿标签 | 否（version=0） |
| POST | `/api/v1/tags/{tag_id}/activate` | 草稿生效 | `taxonomy.tag_activated` |
| PATCH | `/api/v1/tags/{tag_id}` | 修改名称/描述 | `taxonomy.tag_updated` |
| POST | `/api/v1/tags/{tag_id}/deprecate` | 停用 | `taxonomy.tag_deprecated` |
| POST | `/api/v1/taxonomies/{taxonomy_code}/merge` | 合并（每个源标签一条事件） | `taxonomy.tag_merged` |
| GET | `/api/v1/outbox/events?status=pending` | 查看 outbox（排障） | — |
| POST | `/api/v1/admin/outbox/publish-once` | 手动触发一批发布 | — |
| GET | `/healthz` | 健康检查 | — |

请求头 `X-Org-Id`、`X-Site-Id`、`X-Actor-Id`、`X-Request-Id` 会写入事件的 `org_id` / `site_id` / `actor` / `request_id`，便于多租户与链路追踪。

## 事件契约

字段级契约见 [`docs/event-schema.md`](docs/event-schema.md)，机器可读的 JSON Schema 见 [`docs/event-schema.json`](docs/event-schema.json)，
四类事件的真实样例见 [`docs/examples/`](docs/examples)。四类事件共用一个信封，关键字段：

* `event_id`（幂等键）、`event_type`、`schema_version`、`occurred_at`；
* `taxonomy.{id,code,name}`、`tag.{id,code,version,name,status}`：变更后的标签快照；
* `change.{summary,fields[],reason}`：变更摘要与字段级 before/after；
* `merge.{source_tag_codes,target_tag_code,target_tag_id}`：仅合并事件非空；
* `actor.{id,type}`、`request_id`、`org_id`、`site_id`、`producer`。

版本规则：草稿 `version=0` 不发事件；首次生效为 `1`；此后每次状态或内容变更 `+1`。
消费方据此要求「版本连续」——`applied_version + 1` 才应用，跳跃则缓冲等待。

文档不会漂移：`scripts/check_schema_doc.py` 把 Markdown 字段表与 JSON Schema 双向比对（缺字段、多字段都会失败），
`tests/test_schema_doc.py` 把它作为测试执行；同一套 Schema 也校验 `docs/examples/*.json` 与运行时真实事件。

## 消费方接入

完整说明与可复制代码见 [`docs/consumer-guide.md`](docs/consumer-guide.md)。要点：

1. 每条消息先查 `consumer_processed_event(consumer_name, event_id)`，命中即重复投递 → 直接跳过；
2. 事件 `tag.version` 小于等于本地已应用版本 → `stale`，不再重复应用；
3. 恰好 `+1` → 应用并顺序补放缓冲表中的后续版本；跳跃 → 写 `consumer_pending_event` 等缺口；
4. 应用动作是幂等 upsert，投影表 `consumer_tag_projection` 以 `(consumer_name, tag_code)` 为主键。

`matching-engine` 与 `search-index` 是同一套协议的两个实现，新增订阅方只需继承 `VersionedTagConsumer` 并实现 `apply()`。

## 发布器运行方式

* **进程内后台任务**：自定义循环里调用 `OutboxPublisher.publish_until_empty()`；
* **命令行**：`python -m taxonomy_outbox.cli publish`（`--once` 只发一批）；
* **HTTP 触发**：`POST /api/v1/admin/outbox/publish-once`，便于在受限环境里由外部调度器驱动。

## 测试与证据

`tests/` 共 33 个用例，覆盖：四类事件写入与字段、回滚对照、发布成功/失败/退避/死信、消费幂等与版本缓冲、Schema 与文档一致性、HTTP 层事务边界。

`evidence/` 下是本次交付在本机真实执行产生的日志（可直接对照命令复跑）：

| 文件 | 内容 |
| --- | --- |
| `evidence/alembic-pg16.log` | PostgreSQL 16 上 `upgrade → current → downgrade → upgrade` 全链路 |
| `evidence/pytest-pg16.log` | PostgreSQL 16 上 `python -m pytest -q` 的完整结果（33 passed） |
| `evidence/demo-pg16.log` | 四类事件 → outbox → 发布 → 消费，含回滚对照与幂等重放 |
| `evidence/redis-e2e.log` | 真实 Redis 7 broker 上的发布/订阅 + 重放去重 |
| `evidence/schema-doc-check.log` | 文档字段表与 JSON Schema 双向比对结果 |
| `evidence/pytest-sqlite.log` | 默认 SQLite 路径下的同一套用例（33 passed），证明项目不依赖特定数据库 |
| `evidence/demo-outbox.jsonl` | demo 发布出去的真实事件流（JSONL） |

这些脚本只依赖环境变量，可对着任意一次性 PostgreSQL 16 复跑：

```bash
export TAXONOMY_DATABASE_URL='postgresql+psycopg://user:password@host:5432/taxonomy_demo'
python -m alembic upgrade head
python scripts/demo_flow.py
python scripts/check_schema_doc.py
# Redis 端到端（可选）
export TAXONOMY_REDIS_URL='redis://:password@host:6379/0'
python scripts/redis_e2e.py
```

## 设计取舍

* **为什么事件版本从 1 开始而不是 0**：草稿不发事件，若草稿占用版本 0，消费方的「连续版本」协议必须特判 0；让首次生效 = 1 后，规则统一为 `applied_version + 1`。
* **为什么发布在 claim 事务内完成**：先发布后提交可避免「提交了但没发」的丢事件窗口，代价是崩溃时可能重复发送——这正是消费方必须幂等的原因（at-least-once）。
* **为什么合并一源一事件**：下游按 `tag.code` 维护投影，每个源标签都需要自己的一条终态事件；目标标签内容不变，不额外发事件。
* **为什么默认 JSONL**：便于在无 broker 的环境复现与验收；生产只需设置 `TAXONOMY_REDIS_URL` 即切换为 Redis，无需改代码。
