# 会员空间平台 · 转写稿校对编辑接口

工单 2298（【S5-IP-011】个人 IP 内容助手）的后端交付：员工校对 ASR 转写稿所需的
分段读取、乐观锁编辑、按字符拆段、与下一段合并、修订历史，以及转写稿被修改后
把项目已有的章节 / 金句 / 切片产出标记为过期（is_stale）。

仓库内所有数据均为虚构示例，不含任何真实个人信息或企业信息。

## 1. 交付范围与接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/ip/transcripts/{transcript_id}` | 分页读取分段（说话人、置信度、是否自动修改）；`limit` 上限 200 |
| PATCH | `/api/ip/transcripts/{transcript_id}/segments/{segment_id}` | 修改 `text` 或 `speaker_id`，带 `base_version`，版本不符 409 |
| POST | `/api/ip/transcripts/{transcript_id}/segments/{segment_id}/split` | 按字符位置拆段，时间按字数比例分配 |
| POST | `/api/ip/transcripts/{transcript_id}/segments/{segment_id}/merge` | 与下一段合并；说话人不同 422 |
| GET | `/api/ip/transcripts/{transcript_id}/revisions` | 修订历史，分页，最新版本在前 |

每次成功的写操作都会：`ip_transcripts.version + 1`、追加一条 `ip_transcript_revisions`、
把该项目未删除的 `chapter` / `quote` / `clip` 产出置为 `is_stale = true`。以上动作在同一个
数据库事务内完成。

## 2. 技术栈

- Python 3.11+、FastAPI 0.115、Pydantic 2
- SQLAlchemy 2.0（`Mapped` 声明式模型）、Alembic 1.14
- PostgreSQL 16（本单使用 16.16 实测），服务器提供 pgvector 0.8.7；本单不新增向量列，
  扩展留给需要语义检索的模块使用
- Redis 7（可选）：转写稿分段读的 cache-aside，未配置时直接读数据库

## 3. 目录结构

```
app/
  api/ip_transcripts.py      HTTP 路由与缓存接入
  services/transcripts.py    业务规则（锁、版本、拆合段、stale）
  models.py                  SQLAlchemy 模型（5 张业务表）
  schemas.py                 请求 / 响应模型（OpenAPI 来源）
  iam.py                     身份与角色解析（S2-IAM 对接点）
  db.py / config.py          引擎、会话、环境变量配置
  cache.py                   Redis cache-aside（可选，失败降级）
migrations/                  Alembic 环境与 0001_init 迁移
tests/                       pytest 用例（必须在 PostgreSQL 16 上运行）
scripts/                     OpenAPI 导出、演示数据、环境取证、测试库重建
docs/openapi.json            导出的 OpenAPI 3.1 文档
docs/checks/                 实测日志（alembic / pytest / 环境 / 演示数据）
```

## 4. 配置（只从环境变量读取）

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | 是 | `postgresql+psycopg://<user>:<password>@<db-host>:<db-port>/<database>`；拒绝 SQLite |
| `DB_SCHEMA` | 否 | 把连接与迁移限定在一个 schema 内；未设置时使用数据库默认 search_path |
| `REDIS_URL` | 否 | 分段读缓存；不设置或连接失败时自动回退数据库 |
| `CACHE_TTL_SECONDS` | 否 | 缓存 TTL，默认 60 |

示例（值按部署环境替换）：

```
export DATABASE_URL='postgresql+psycopg://<user>:<password>@<db-host>:<db-port>/<database>'
export DB_SCHEMA='ip_transcript'
export REDIS_URL='redis://:<password>@<redis-host>:<redis-port>/0'
```

## 5. 安装、迁移与启动

```
python -m venv .venv
. .venv/bin/activate            # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --port 8000
```

`alembic.ini` 不含数据库地址，`migrations/env.py` 从 `DATABASE_URL` / `DB_SCHEMA` 读取。
升级到最新版本：`alembic upgrade head`；回退一步：`alembic downgrade -1`。
启动后可访问 `/docs` 或 `/openapi.json` 查看接口文档。

## 6. 数据模型

| 表 | 用途 |
| --- | --- |
| `ip_transcripts` | 转写稿头：`project_id`、`title`、`language`、`duration_ms`、`version`、`status` |
| `ip_transcript_segments` | 分段：`seq`、`start_ms`、`end_ms`、`text`、`speaker_id`、`speaker_name`、`confidence(4,3)`、`is_auto_edited` |
| `ip_transcript_revisions` | 追加式修订：`version`、`action(edit/split/merge)`、`actor_id`、`payload`（JSONB，before/after 快照） |
| `ip_outputs` | 下游产出：`project_id`、`kind(chapter/quote/clip)`、`is_stale`、`stale_reason`、`stale_at` |
| `iam_memberships` | S2-IAM 的本地桩：`user_id`、`role(viewer/content_editor/supervisor)` |

通用约定：`id` 为 UUID（`gen_random_uuid()`），每张业务表都有 `org_id`、`site_id`、
`created_at`、`created_by`、`updated_at`、`deleted_at`（软删除）；金额字段按分存整数，
本单没有金额列。`ip_transcript_segments` 的 `(transcript_id, seq)` 唯一键是
`DEFERRABLE INITIALLY DEFERRED`，因此拆段时可以在同一事务里平移后续段的 `seq`。

## 7. 接口细节

所有接口都要求两个头：`X-Actor-Id: <actor-id>` 与 `X-Org-Id: <org-id>`。
通用错误体：

```json
{"detail": {"code": "version_conflict", "message": "base_version is stale; reload the transcript and retry", "current_version": 2, "base_version": 1}}
```

### 7.1 读取分段

`GET /api/ip/transcripts/<transcript-id>?from_seq=1&limit=50`

- `from_seq` 默认 1，包含该 seq；`limit` 默认 50，范围 1–200，超过 200 返回 422。
- 响应按 `seq` 升序，`has_more` / `next_from_seq` 用于翻页；`segment_count` 是整篇可见段数。
- 响应头 `X-Transcript-Version` 是当前版本，可直接作为下一次写的 `base_version`。
- 响应头 `X-Cache` 为 `hit` / `miss`；缓存命中时仍会先做组织范围内的权限校验。

```json
{
  "id": "<transcript-id>",
  "org_id": "<org-id>",
  "site_id": "<site-id>",
  "project_id": "<project-id>",
  "title": "示例转写稿",
  "language": "zh-CN",
  "status": "draft",
  "duration_ms": 12000,
  "version": 1,
  "segment_count": 2,
  "from_seq": 1,
  "limit": 50,
  "has_more": false,
  "next_from_seq": null,
  "segments": [
    {"id": "<segment-id>", "seq": 1, "start_ms": 0, "end_ms": 6000, "text": "示例文本。", "speaker_id": "<speaker-id>", "speaker_name": "说话人 甲", "confidence": 0.93, "is_auto_edited": false}
  ]
}
```

### 7.2 修改分段（乐观锁）

`PATCH /api/ip/transcripts/<transcript-id>/segments/<segment-id>`

```json
{"base_version": 1, "text": "校对后的文本。", "speaker_id": "<speaker-id>"}
```

- `text`、`speaker_id`、`speaker_name` 至少给一个；只改说话人时不需要重新提交文本。
- `base_version` 必须等于当前版本，否则 409 并返回 `current_version`。
- 成功后返回新版本、修订 id、被标记过期的产出数量，以及受影响分段的完整快照。
- 手工修改会把该段 `is_auto_edited` 置为 `false`。

### 7.3 拆段

`POST /api/ip/transcripts/<transcript-id>/segments/<segment-id>/split`

```json
{"base_version": 2, "split_at": 6}
```

- `split_at` 表示前一段保留的字符数（按 Unicode 码点计），必须满足 `1 <= split_at < len(text)`。
- 时间边界：`boundary = start_ms + round(duration_ms * split_at / len(text))`，并夹在
  `(start_ms, end_ms)` 之间，保证两段 `end_ms == start_ms`、不重叠、并集等于原区间。
- 新段紧跟原段，原段之后的段 `seq` 依次 +1；说话人、置信度复制自原段。
- 文本不足 2 个字符、时间跨度不足 2ms 时返回 422（无法切出两段合法区间）。

### 7.4 合段

`POST /api/ip/transcripts/<transcript-id>/segments/<segment-id>/merge`

```json
{"base_version": 3, "next_segment_id": "<optional-next-segment-id>"}
```

- 合并对象是当前段之后最近的一个未删除段；没有下一段返回 422。
- 说话人不同返回 422（比较 `speaker_id`；两段都没有 id 时比较 `speaker_name`）。
- 时间取并集：`start = min(start)`、`end = max(end)`；文本按 CJK 规则拼接（两侧都是
  CJK 时不加空格，否则加一个空格）。合并后 `confidence` 取两段中非空最小值。
- 被合并掉的段软删除（`deleted_at`），不物理删除，历史可追溯。
- 可选 `next_segment_id` 作为并发守卫：如果下一段已经变化，返回 409 `next_segment_changed`。

### 7.5 修订历史

`GET /api/ip/transcripts/<transcript-id>/revisions?page=1&page_size=20`

- 按 `version` 倒序、`created_at` 倒序返回；`page_size` 上限 100。
- 每条记录包含 `action`、`actor_id`、`payload`（修改前后快照），split/merge 的快照是数组 / 多段。

### 7.6 错误码

| HTTP | code | 场景 |
| --- | --- | --- |
| 401 | `unauthorized` | 缺少身份头或头不是 UUID |
| 403 | `forbidden` | 角色只读、或在该组织没有成员关系 |
| 404 | `not_found` | 转写稿 / 分段不存在，或属于其他组织 |
| 409 | `version_conflict` | `base_version` 与当前版本不一致 |
| 409 | `next_segment_changed` | 合段守卫发现下一段已变化 |
| 422 | `speaker_mismatch` | 合段双方说话人不同 |
| 422 | `split_position_out_of_range` / `split_not_possible` / `no_next_segment` | 拆合段参数不可执行 |
| 422 | `validation_error` | 请求体或查询参数不合法（含 limit 超过 200） |

## 8. 乐观锁与 409 规则

- 锁的粒度是「一篇转写稿一个版本号」，与校对场景一致：任何一段的修改都会让整篇版本 +1。
- 客户端读取后必须带回 `base_version`；服务端在事务内 `SELECT ... FOR UPDATE` 锁定转写稿行，
  再比较版本。两个客户端带同一个 `base_version` 并发保存时，后到的事务会等待行锁，拿到锁后
  看到已递增的版本，返回 409 而不是覆盖。
- 409 不会产生修订、不会动 `ip_outputs`；客户端应按「重新 GET → 取新版本 → 重做修改」重试。
- 拆段、合段、修改共用同一把锁和同一个版本号；一次拆段或合段同样只 +1。

## 9. stale 规则

- 触发：任一被接受的 `PATCH` / `split` / `merge`。读取和失败请求不触发。
- 范围：同 `org_id`、同 `project_id`、`kind in (chapter, quote, clip)`、`deleted_at is null` 的 `ip_outputs`。
- 写入：`is_stale = true`、`stale_reason = segment_edited:<segment-id>` / `segment_split:<segment-id>` /
  `segment_merged:<segment-id>`、`stale_at = now()`；响应里的 `stale_outputs` 是本次影响行数。
- 下游重新生成章节 / 金句 / 切片时自行把 `is_stale` 置回 `false` 并刷新内容；本接口只负责标记，
  不做重算，也不阻塞读取。
- 标记与版本递增、修订写入在同一事务内，避免出现「版本变了但产出没标脏」的中间态。

## 10. 权限、组织隔离与 S2-IAM 对接点

- 本单用 `iam_memberships` 作为 S2-IAM 的桩：`viewer` 只读；`content_editor`、`supervisor` 可写。
- 跨组织访问按「不存在」处理：所有查询都带 `org_id` 条件，别的组织的转写稿返回 404，不泄露存在性。
  角色检查在组织内查询之后执行，因此跨组织写也是 404；同组织只读角色写才返回 403。
- 上线对接 S2-IAM 时，替换 `app/iam.py` 的 `get_actor`：从 S2-IAM 的 token introspection 得到
  `user_id`、`org_id`、`role`、`site_id`，保持 `Actor` 结构不变；业务层无需改动。数据范围
  （site / 部门）由 IAM 下发，本模块只按 `org_id` 做隔离，`site_id` 落在每张业务表上供后续细化。

## 11. OpenAPI

`docs/openapi.json` 由 `python scripts/export_openapi.py` 从 FastAPI 应用导出（OpenAPI 3.1），
覆盖 5 个业务接口和 `/healthz`。运行期可直接访问 `/docs` 与 `/openapi.json`。

## 12. 测试

测试强制使用真实 PostgreSQL 16：缺少 `TEST_DATABASE_URL`、URL 是 SQLite、或驱动不是 psycopg 时
直接失败，不存在 SQLite 回退或 `create_all` 建表的路径。会话级夹具会创建独立 schema，执行
`alembic upgrade head`，然后在每个用例前后 `TRUNCATE` 业务表。

```
pip install -r requirements-dev.txt
export TEST_DATABASE_URL='postgresql+psycopg://<user>:<password>@<db-host>:<db-port>/<database>'
export TEST_DB_SCHEMA='clawhunt_2298'
export REDIS_URL='redis://:<password>@<redis-host>:<redis-port>/0'   # 可选：启用缓存用例
python -m pytest tests -v
```

实测：**45 passed, 1 warning**（PostgreSQL 16.16，pgvector 0.8.7 可用，Redis 用例开启），
原始输出见 `docs/checks/pytest.log`；数据库与服务器事实见 `docs/checks/pg16-environment.log`；
迁移日志见 `docs/checks/alembic-upgrade.log`（含 `Context impl PostgresqlImpl.`）。

### 12.1 AC 与用例对照

| AC | 用例 | 断言要点 |
| --- | --- | --- |
| AC1 同 `base_version` 后保存者 409 | `tests/test_optimistic_lock.py::test_second_writer_with_same_base_version_gets_409`、`tests/test_concurrency.py::test_only_one_of_two_concurrent_writers_wins` | 先写 200 / 版本 2，后写 409 且 `detail.current_version == 2`；两个真实会话并发时只产生 1 条修订 |
| AC2 拆段首尾相接不重叠、合段为并集 | `tests/test_split_merge.py::test_split_spans_touch_and_do_not_overlap`、`test_split_distributes_time_by_character_ratio`、`test_merge_span_is_the_union_and_texts_are_joined` | `first.end_ms == second.start_ms`，总时长不变；合段 `start = 0`、`end = 10000` |
| AC3 修改后 `ip_outputs.is_stale = true` | `tests/test_stale_outputs.py`（5 个用例） | 三种产出全部置脏且 `stale_reason` 正确；其他项目与软删除产出不受影响；split / merge 同样触发 |
| AC4 只读 403、跨组织 404 | `tests/test_permissions.py`（8 个用例） | viewer 的 PATCH / split / merge 均 403；跨组织 GET / PATCH / revisions 均 404；缺头 401 |

### 12.2 证据文件

| 文件 | 内容 |
| --- | --- |
| `docs/checks/pytest.log` | 45 个用例逐条 PASSED，含夹具打印的 alembic 输出、`server_version=16.16`、`version()=PostgreSQL 16.16 ...`、pgvector 可用版本、search_path、表清单 |
| `docs/checks/alembic-upgrade.log` | `Context impl PostgresqlImpl.` 与 `Running upgrade -> 0001_init` |
| `docs/checks/pg16-environment.log` | 服务端版本、schema、迁移版本、表清单、pgvector 可用版本 |
| `docs/checks/reset-schema.log` | 测试库 schema 重建 |
| `docs/checks/seed-demo.log` | 演示数据写入与示例请求 |
| `docs/checks/openapi-export.log` | OpenAPI 3.1 导出结果（6 paths / 11 schemas） |
| `docs/checks/ac-states.log` | AC、状态项、期望值、实测值、证据文件的机器可读对照 |

## 13. 演示数据

```
export DATABASE_URL='postgresql+psycopg://<user>:<password>@<db-host>:<db-port>/<database>'
export DB_SCHEMA='ip_transcript'
alembic upgrade head
python scripts/seed_demo.py
```

脚本会写入一个虚构项目（3 段转写稿 + 3 个产出）并打印 `X-Actor-Id` / `X-Org-Id` 与示例 curl。

## 14. 已知边界

- 写并发以「一篇转写稿」为粒度串行（行锁），满足校对场景；不做段落级并行写入。
- 没有实时协同（WebSocket / 冲突合并 UI），没有批量编辑接口；409 由客户端重试。
- 拆段按字符位置，不做词边界或静音对齐；时间分配是字数比例的近似值，并强制落在原区间内。
- 软删除的分段仍占用 `seq`（唯一键包含软删行），因此 seq 不回收，只保证升序与不重复。
- 修订历史只追加、不回滚，不提供「撤销到某一版」接口。
- Redis 缓存是可选的加速层：失败自动回退数据库；命中与否不影响权限判断和最终一致性。
- 本单不包含转写稿上传 / ASR 接入、章节金句切片的重算逻辑、S2-IAM 的真实调用，均通过桩或
  对接点说明（见第 10 节）。

## 15. 数据与保密

- 仓库、测试与演示数据全部为虚构内容，不含客户名称、真实企业或个人信息。
- 数据库地址、账号、口令、Redis 口令只从环境变量读取，不写入代码、配置和日志。
- 测试日志只打印服务端版本、schema、表名，不打印 DSN。