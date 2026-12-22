# 1951 · S3-KB-022 问答编排接口 `POST /api/kb/ask`

会员空间平台的问答编排服务：一次请求内完成「鉴权取用户上下文 → 问题改写 → 带可见范围过滤的混合检索 → 重排 → 证据充分性判定 → 带引用生成 → 引用校验 → L0 复核登记」。

- 强制引用：**没有任何通过校验的引用的回答一律不返回**；证据不足时直接拒答，拒答同样登记复核队列。
- 每阶段独立超时，整体预算 `TOTAL_BUDGET_MS=8000`；单用户每分钟 30 次限流，超出返回 `429`。
- 不写核心业务数据、不对外发送任何内容（复核队列桩 `external_sends` 恒为 0）、AI 不计算金额（响应 schema 与 ORM 均无金额字段）。
- 测试语料全部虚构（虚构企业、虚构制度文本），不含任何真实客户名称。

## 目录

```
app/
  main.py            FastAPI 应用：POST /api/kb/ask、GET /api/kb/chunks/{chunk_id}、GET /api/kb/spaces、/healthz
  orchestrator.py    编排主流程 + 引用标记策略 + 降级复核
  repository.py      可见范围谓词与混合检索（pgvector 余弦 + ts_rank + RRF）
  ratelimit.py       固定窗口限流（Redis Lua，失败自动降级为 INCR）
  schemas.py         请求/响应契约（pydantic v2）
  models.py          SQLAlchemy 2 ORM（统一 id/org_id/site_id/created_at/created_by/updated_at/deleted_at 软删除）
  ports.py           依赖接口（S2-IAM、S3-KB-015..021、S5-GW）
  stubs.py           上述接口的进程内桩实现
  embed.py           确定性 64 维向量 + 中文 bigram 倒排索引
  config.py          全部配置来自环境变量
db/schema.sql        规范 DDL（PG16 + pgvector）
migrations/          Alembic（versions/0001_kb_ask.py 与 schema.sql 等价）
scripts/init_db.py    建 schema + 灌入虚构语料
scripts/collect_evidence.py  真实跑一遍并把机器可读证据写进 docs/checks/
tests/               48 个测试（集成 + 合同）
docs/checks/         机器可读证据（由上面的脚本生成）
```

## 依赖与运行环境

- Python 3.11+（实测 3.12.10）、PostgreSQL 16（必须启用 `vector` 扩展）、Redis 7+（未配置时回退 fakeredis，仅限本地）。
- 运行依赖见 `requirements.txt`，测试依赖见 `requirements-dev.txt`；全部为纯 Python/本地库，不含任何向境外发送数据的第三方 SDK（`tests/test_contract_no_money.py::test_no_outbound_sdk_is_imported` 静态断言导入表）。

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt

export DATABASE_URL="postgresql+psycopg://<db_user>@<db_host>:<db_port>/<db_name>"
export REDIS_URL="fakeredis://"        # 生产改为 redis://<host>:<port>/<db>
export KB_SCHEMA="kb1951"              # 测试与本地默认 schema

python scripts/init_db.py --drop       # 建表 + 灌入虚构语料
uvicorn app.main:app --host <bind_host> --port <port>

pytest -q                              # 48 passed
python scripts/collect_evidence.py     # 重新生成 docs/checks/*.json
```

Alembic（等价于 `db/schema.sql`，用于正式迁移）：

```bash
export KB_DATABASE_URL="$DATABASE_URL"
python -m alembic upgrade head
```

所有配置只从环境变量读取（`DATABASE_URL`、`REDIS_URL`、`RATE_LIMIT_PER_MINUTE`、`STAGE_*_MS`、`TOTAL_BUDGET_MS`、`IAM_BASE_URL`、`S5_GATEWAY_BASE_URL`、`KB_SERVICE_BASE_URL`、`APP_ENV`），见 `.env.example`。代码中不存在硬编码的地址、账号或密钥。

## 接口

### `POST /api/kb/ask`

请求：

```json
{"question": "取消场地预约要提前多久？",
 "history": [{"role": "user", "content": "我想改预约"}],
 "space_ids": ["aaaaaaaa-0000-4000-8000-000000000001"]}
```

响应（`answer_mode` ∈ `cited` / `degraded` / `refused`）：

```json
{"trace_id": "<uuid>",
 "answer_markdown": "- 取消预约需在开始时间前二十四小时提交…… [1]",
 "points": [{"n": 1, "text": "……", "citation_ns": [1]}],
 "citations": [{"n": 1, "document_id": "<uuid>", "title": "场地预约与取消规则",
                "version_no": 1, "chunk_id": "<uuid>",
                "heading_path": "第二章 预约与取消 > 2.2 取消规则",
                "page_from": 4, "page_to": 4, "excerpt": "……",
                "expired": false, "verified": true}],
 "refused": false, "refusal_reason": null, "gap_id": null,
 "answer_mode": "cited",
 "stages": {"rewrite_ms": 0, "retrieve_ms": 12, "rerank_ms": 1,
            "sufficiency_ms": 0, "generate_ms": 0, "verify_ms": 0, "total_ms": 15},
 "degradation": {"applied": false, "reason": null, "verifier": "remote"},
 "review_queue": {"level": "L0", "entry_id": "<uuid>"},
 "retrieved_candidates": 6}
```

拒答时 `refused=true`、`citations=[]`、`answer_mode="refused"`、`refusal_reason` 形如 `insufficient_evidence:best_below_floor` 或 `no_citation_passed_verification`，并给出 `gap_id`（供后续知识缺口补录）。

错误码：`401` 缺失/无效凭据；`422` 参数校验；`429` 超限流（带 `Retry-After`、`X-RateLimit-Limit`、`X-RateLimit-Remaining`、`X-RateLimit-Window`）；`504` 某阶段超出预算（`{"error":{"code":"stage_timeout","stage":"...","budget_ms":...}}`）。

### `GET /api/kb/chunks/{chunk_id}`

原文查看接口，AC2 依赖它。返回 `chunk_id`、`document_id`、`title`、`version_no`、`space_id`、`heading_path`、`page_from`、`page_to`、`content`、`expired`。**复用与检索完全相同的可见范围谓词**：越权或不存在都返回 `404 chunk_not_found`，不泄露文档是否存在。

## 可见范围谓词（单点实现：`app/repository.py::_visible_clause`）

检索与原文查看共用同一段 SQL 条件，任一不满足即不可见：

1. `org_id` 与 `site_id` 等于调用者上下文（跨租户不可见）；
2. `deleted_at IS NULL`（软删除）；
3. 所属文档 `status = published`（草稿不进检索）；
4. `document.acl_level <= user.acl_level`；
5. `space_id` 落在「用户可访问空间 ∩ 请求显式指定的 `space_ids`」内——请求里的 `space_ids` 只能收窄，不能放大。

## 阶段预算（合计 6900 ms < 8000 ms 目标）

| 阶段 | 预算 | 说明 |
| --- | --- | --- |
| rewrite | 800 ms | 结合 `history` 改写问题 |
| retrieve | 1500 ms | 向量 TOP40 + 词法 TOP40，RRF(k=60) 融合 |
| rerank | 600 ms | 重排 |
| sufficiency | 200 ms | 证据充分性判定 |
| generate | 3000 ms | 带引用生成 |
| verify | 800 ms | 引用校验 |

任一阶段超时即 `504`；**唯一例外是 verify**：它超时进入降级路径（见下），请求照常返回。

## 强制引用与降级

- 生成后先取校验器接受的 `n` 集合，再由 `app/orchestrator.py::_apply_marker_policy` 逐行过滤：指向未验收标记的行整行丢弃（模型编造的结论不会外泄），保留行去掉非法标记后按存活引用重建编号；`points` 同步重映射。
- 存活引用为 0 → 拒答 `no_citation_passed_verification`，不返回任何无引用的回答。
- verify 超时 → `_local_revalidate()` 用本进程已持有的证据做一次本地复核，响应 `answer_mode="degraded"`、`degradation={applied:true,reason:"verifier_timeout",verifier:"local"}`，引用契约不变。

## 复核队列（S5-GW 桩）

每条回答（含拒答与降级）都通过 `ReviewQueuePort.register_l0` 登记**恰好一条** L0 记录。

生产装配（`app/main.py::build_state` 未注入桩时的默认路径）用的是 `app/stubs.py::OutboxReviewQueue`：**先落库、再下游**——把行写入 `kb_review_queue` 并 `commit()`，之后才调用下游队列（正式对接 S5-GW，本单是桩），两步都在构造 HTTP 响应之前完成。所以不存在「已经返回给用户、但队列里查不到」的窗口；进程若在两步之间崩掉，数据库里留下的是一条可重放的行，而不是丢失的登记。`tests/test_review_queue_durable.py` 直接查表断言这一点（响应返回后行已存在、`trace_id` 与响应一致、拒答与降级同样落库）。

载荷包含 `trace_id / org_id / site_id / user_id / question / answer_markdown / citations / refused / refusal_reason / gap_id / answer_mode / stages / degradation`，与 HTTP 响应逐字段一致。桩只写进程内列表，`external_sends` 恒为 0；正式表结构见 `db/schema.sql` 的 `kb_review_queue`（`CHECK (level IN ('L0'))` 锁死级别）。

## 依赖接口与对接点

本单不依赖上游真实服务，全部以桩先行；换成真实服务时只替换 `app/main.py::build_state` 传入的实现，调用点无需改动（接口定义在 `app/ports.py`）：

| 依赖单 | 接口 | 桩 | 对接点 |
| --- | --- | --- | --- |
| S2-IAM | `IamPort.resolve(bearer_token) -> UserContext` | `StubIam` | `IAM_BASE_URL`；`UserContext` 需含 `user_id/org_id/site_id/role/acl_level/allowed_space_ids` |
| S5-GW | `GatewayPort.rewrite/rerank/sufficiency/generate/verify` | `StubGateway` | `S5_GATEWAY_BASE_URL`；`verify` 返回被接受的引用编号集合 |
| S5-GW | `ReviewQueuePort.register_l0(payload) -> uuid` | `StubReviewQueue` | 同一网关服务，登记 L0 记录 |
| S3-KB-017 | `DocViewerPort.fetch_chunk(chunk_id, user)` | `StubDocViewer` | `KB_SERVICE_BASE_URL`；原文查看 |
| S3-KB-015..021 | 改写/检索/重排/充分性/生成/校验 | 见 `GatewayPort` 与 `repository` | 落地时按单号逐个替换 |

> 除上述端口外本服务没有任何出站调用；它也从不把请求内容转发到部署之外。

## 证据

`docs/checks/` 下每个 JSON 都由 `scripts/collect_evidence.py` 真实调用接口后写出，不是手抄：

| 文件 | 内容 |
| --- | --- |
| `docs/checks/00_environment.json` | Python/PG 版本、pgvector 扩展版本、依赖版本 |
| `docs/checks/01_seed.json` | 虚构语料规模（4 空间 / 8 文档 / 8 版本 / 11 分块） |
| `docs/checks/ac1_normal.json` | 正常路径完整响应 |
| `docs/checks/ac1_refusal.json` | 拒答路径完整响应 |
| `docs/checks/ac1_degraded.json` | 校验降级路径完整响应（`verifier_timeout`） |
| `docs/checks/ac2_citation_view.json` | 每条 citation 的 `chunk_id` 逐个经原文查看接口取回的对照表 |
| `docs/checks/ac3_review_queue.json` | 每条回答对应一条 L0 记录的断言明细 |
| `docs/checks/ac4_rate_limit.json` | 31 次请求的逐次状态码，第 31 次为 429 |
| `docs/checks/05_latency.json` | 20 次请求的耗时样本与 P95 |
| `docs/checks/summary.json` | 上述全部结论的汇总 |

## 测试

```bash
export KB_TEST_DSN="$DATABASE_URL"   # 或 PGHOST/PGPORT/PGUSER/PGPASSWORD/PGDATABASE
pytest -q
```

无 PostgreSQL 时数据库相关用例自动 skip，纯逻辑用例（预算、引用标记策略、契约）仍会执行。测试覆盖：正常/拒答/降级三路径、引用可回取、L0 登记、限流 429、可见范围（草稿/ACL/跨租户/软删除）、阶段预算与 P95、响应契约与「无金额字段」约束。