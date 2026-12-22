# 会员空间平台 · 官网公开接口服务（`/api/site`）

工单 **#3020**（Stage iv · 官网与入会申请）的后端交付物：新增 `site` 路由组，只服务匿名可读的公开数据，
外加一个匿名的入会申请写接口。

- 技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16 / Redis
- 实测环境：PostgreSQL **16.9**（真实实例）、Python 3.14、FastAPI 0.141.1
- 测试：**62 passed**（`evidence/tests.txt`），全部跑在真 PostgreSQL 上，不用 SQLite 顶替
- 活体冒烟：`evidence/smoke.txt`（真 uvicorn 进程 + 真库，17 条断言全过）

---

## 1. 这单做了什么

| # | 交付点 | 落地位置 |
|---|--------|----------|
| 1 | 统一响应 `{code, message, data}` | `app/envelope.py`、`app/errors.py`（404/405/422/429/500 全部走同一信封） |
| 2 | 公共查询过滤器（后续页面接口复用） | `app/public_query.py`：`PublicScope` / `public_clause()` / `PublicRepository` |
| 3 | `Cache-Control: public, max-age=300` + `ETag`，`If-None-Match` 回 304 | `app/middleware/http.py::ETagMiddleware` |
| 4 | 按 IP 的 Redis 限流：GET 120/min、POST 10/min，超限 429 + `Retry-After` | `app/middleware/http.py::RateLimitMiddleware` |
| 5 | CORS 只放行 `SITE_ALLOWED_ORIGINS` | `app/main.py`（Starlette CORSMiddleware，空配置=不放开） |
| 6 | `org_id` / `site_id` 只从环境变量取，忽略前端同名参数 | `app/deps.py::public_scope` + `app/public_query.py` |
| 7 | `GET /api/site/healthz` | `app/routers/site.py::healthz` |
| 8 | pytest + OpenAPI | `tests/`（62 个用例）、`openapi/site-openapi.json`、`scripts/export_openapi.py` |
| 9 | Alembic 迁移 | `alembic/versions/df5a9c3f62eb_site_public_schema.py` |

### 接口清单（7 条）

| 方法 | 路径 | 说明 | 限流 |
|------|------|------|------|
| GET  | `/api/site/healthz` | 依赖探活（DB + Redis），不查业务表 | 豁免 |
| GET  | `/api/site/pages` | 官网页面列表，分页 `limit`(≤50)/`offset` | 120/min |
| GET  | `/api/site/pages/{slug}` | 按 slug 取详情 | 120/min |
| GET  | `/api/site/announcements` | 公告列表，置顶优先 | 120/min |
| GET  | `/api/site/announcements/{id}` | 公告详情 | 120/min |
| GET  | `/api/site/plans` | 会员方案（价格以**分**存整数） | 120/min |
| POST | `/api/site/applications` | 入会申请（唯一匿名写接口） | 10/min |

---

## 2. 环境变量

配置全部来自环境变量（前缀 `SITE_`），仓库里没有任何凭据。`SITE_ORG_ID` / `SITE_SITE_ID`
**必填**：缺了服务直接启动失败，而不是退化成"不过滤"。

| 变量 | 必填 | 默认 | 说明 |
|------|------|------|------|
| `SITE_ORG_ID` | 是 | — | 数据租户；忽略请求里的同名参数 |
| `SITE_SITE_ID` | 是 | — | 站点；同上 |
| `SITE_DATABASE_URL` | 否 | `postgresql+psycopg://postgres@127.0.0.1:55432/site_public` | SQLAlchemy DSN |
| `SITE_REDIS_URL` | 否 | `memory://` | `redis://…` 生产；`memory://` 挂 fakeredis，仅本地/CI |
| `SITE_ALLOWED_ORIGINS` | 否 | 空（不放开跨域） | 逗号分隔，只允许列出的域名 |
| `SITE_ALLOWED_METHODS` | 否 | `GET,POST,OPTIONS` | 预检允许的方法 |
| `SITE_RATE_LIMIT_GET_PER_MINUTE` | 否 | `120` | GET 配额 |
| `SITE_RATE_LIMIT_POST_PER_MINUTE` | 否 | `10` | POST 配额 |
| `SITE_RATE_LIMIT_FAIL_OPEN` | 否 | `true` | Redis 挂了是否降级放行 |
| `SITE_TRUST_PROXY` | 否 | `false` | 是否信任 `X-Forwarded-For`（默认不信任，防伪造 IP 绕过限流） |
| `SITE_CACHE_MAX_AGE` | 否 | `300` | `Cache-Control` 的 max-age（秒） |
| `SITE_APPLICATION_PHONE_SALT` | 否 | 开发占位 | 手机号去重哈希的盐，生产必须改 |
| `SITE_ENV` | 否 | `dev` | 出现在 healthz 里 |

> ⚠️ `SITE_TRUST_PROXY=false` 时所有请求视为同一个 `client host`。上生产如果前面有
> Nginx/SLB，必须把它设成 `true` 并确保网关**覆盖**（而不是追加）`X-Forwarded-For`，
> 否则任何人都能靠伪造该头换新配额。

---

## 3. 运行与测试

```bash
# 1) 依赖（本机实测版本见 requirements.txt）
python -m pip install -r requirements.txt

# 2) 建库 + 迁移
createdb site_public
export SITE_DATABASE_URL="postgresql+psycopg://postgres@127.0.0.1:55432/site_public"
python -m alembic upgrade head

# 3) 灌一份虚构演示数据（不含任何真实企业/个人信息）
export SITE_ORG_ID=11111111-1111-4111-8111-111111111111
export SITE_SITE_ID=aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa
export SITE_ALLOWED_ORIGINS="https://site.example.com"
python scripts/seed_demo.py

# 4) 起服务
python -m uvicorn app.asgi:app --host 127.0.0.1 --port 8130
# 文档： http://127.0.0.1:8130/docs    OpenAPI： /openapi.json

# 5) 活体冒烟（另开一个终端）
python scripts/smoke_live.py --out evidence/smoke.txt

# 6) 测试与证据
python scripts/run_tests.py          # 结果写 evidence/tests.txt
python scripts/collect_evidence.py   # 数据库/索引/迁移证据 + OpenAPI 摘要
python scripts/export_openapi.py     # 写 openapi/site-openapi.json 并校验
```

> `scripts/*.py` 里访问本机回环一律 `httpx.Client(trust_env=False)`：否则系统代理会
> 把 `127.0.0.1` 的请求转发出去，冒烟会连到代理而不是 uvicorn。

---

## 4. 关键设计

### 4.1 公共查询过滤器（复用点）

`app/public_query.py` 把"公开可读"收成一个类，后续每加一个页面接口只需两行：

```python
repo = PublicRepository(SiteEvent, scope, session)
rows = repo.list(limit=20, offset=0, order_by=(SiteEvent.sort_order, SiteEvent.id))
```

三条不变量写死在 `public_clause()` 里，任何接口都绕不过去：

1. `status IN ('published',)` —— 草稿、归档不可见；
2. `deleted_at IS NULL` —— 软删除行永不外泄（哪怕 `status` 还是 published）；
3. `org_id` / `site_id` 等于环境变量值 —— 租户边界单条 SQL 内闭合，不靠应用层再筛。

另外两个防呆：

- `PublicRepository.__init__` 拒绝 `PUBLIC_MODELS` 之外的表，防止有人把内部表挂到 `/api/site`；
- 带 `publish_at` 的模型自动加"已到点"条件（定时发布），没这列的模型不加。

### 4.2 缓存与 304

- 只对 `GET` + 状态码 200 + `application/json` 生效；错误响应绝不带 `ETag`；
- `ETag` = 响应体 SHA-256 前 32 位，强校验值；
- `If-None-Match` 按 RFC 9110 §13.1.2 做**弱比较**：`W/"x"`、`"x"`、`*`、逗号列表都能命中；
- 命中返回 304，只带 `ETag` + `Cache-Control`，不带 body（避免和 `Content-Length` 打架）；
- `/api/site/healthz` 豁免：探活结果不该被 CDN 缓存 5 分钟。

### 4.3 限流

- 固定窗口，key = `site:rl:{read|write}:{ip}:{window_start}`；
- 用 Lua 把 `INCR` + `EXPIRE` 合成一次原子调用（`app/middleware/http.py::LUA_INCR`），
  避免"INCR 成功但 EXPIRE 失败 → key 永不过期 → 该 IP 被永久封死"；
- 读写分桶：POST 打满不影响 GET；
- `healthz` 豁免，监控探针不吃匿名配额；
- Redis 不可用：默认 **fail-open** 放行并在响应头回 `X-RateLimit-Status: degraded`，
  让监控看得见"限流暂时失效"，而不是静默裸奔；要严格拒服务则设
  `SITE_RATE_LIMIT_FAIL_OPEN=false`（此时回 503）。

### 4.4 租户隔离与越权参数

`app/deps.py::public_scope` 只从 `Settings` 取 `org_id`/`site_id`，从不读 `request.query_params`
里的同名键。检测到越权参数时：

- 记一条 `WARNING` 日志、`app.state.scope_override_count += 1`；
- 响应头回 `X-Site-Scope-Ignored: org_id,site_id`，`X-Site-Tenant: <site_id>`，方便网关/审计核实。

POST 请求体里的 `org_id`/`site_id` 在反序列化阶段被丢弃（`ApplicationIn` 用
`extra="ignore"`），既不生效也不会把用户挡在 422 门外。

### 4.5 入会申请与个人信息

**唯一的写接口，边界说明**：本单范围是「只服务匿名可读的公开数据」，同时又要求 POST 按
10 次/分钟限流——说明确实需要一个匿名写入口。POST /api/site/applications 就是它：它是
「官网与入会申请」模块的配套，只接受入会申请，不暴露任何读取能力（响应只回自己这条申请的
tracking code 与掩码手机号），也不回写任何可被公开读到的资源。限流验收因此有真实的写路径，
而不是造一个空转的 POST。


- 手机号原文入库（运营要回电），但**任何响应只给掩码** `138****1234`；
- 另存 `contact_phone_hash = sha256(salt + phone)`，用于 30 秒内重复提交去重
  （回原记录 + `X-Idempotent-Replay: 1`，状态码降为 200）；
- 校验失败不回显原始输入，只回字段名与原因；
- 演示与测试数据全部虚构，仓库内不含任何真实企业名、真实手机号。

---

## 5. 测试覆盖（62 个用例）

| 文件 | 覆盖 |
|------|------|
| `tests/test_public_filter.py` | 草稿/归档/软删除/未到点的定时页在列表与详情都不可见；三个资源都受同一过滤器约束 |
| `tests/test_rate_limit.py` | 第 11 次 POST → 429 + `Retry-After`；GET 120/min；读写分桶；healthz 豁免；伪造 `X-Forwarded-For` 拿不到新配额 |
| `tests/test_etag_cache.py` | `ETag`/`Cache-Control` 存在；相同/弱/`*`/列表式 `If-None-Match` → 304；内容变更后 `ETag` 变化且旧值不再 304；错误与写响应不带缓存头 |
| `tests/test_tenant_scope.py` | 带别家 `org_id`/`site_id` 仍只返回本租户；别家 slug 404；body 里的 `org_id` 被丢弃；把 `SITE_SITE_ID` 换成 B 侧就看到 B 的数据 |
| `tests/test_envelope_contract.py` | 所有读接口、404/405/422 都是同一信封；手机号掩码；重复提交幂等 |
| `tests/test_health_and_cors.py` | healthz 依赖状态；liveness 不查库；白名单 origin 有跨域头、白名单外没有；空配置不放开 |
| `tests/test_openapi_and_filters.py` | OpenAPI 覆盖 7 条路由、429 说明、`org_id` 不在请求体 schema；过滤器 SQL 含三条不变量；分页边界 422 |

测试之间零耦合：每个用例前 `TRUNCATE` 五张业务表 + `FLUSHALL` 缓存，
所以 `pytest-randomly` 打乱顺序也能稳定 62 passed（已连续两次随机顺序验证）。

---

## 6. 已知边界与对接点

1. **Redis**：本机交付环境没有 redis-server，测试与冒烟用 `fakeredis`（命令集与真 Redis 一致，
   含 `EVAL`/`TTL`）。生产把 `SITE_REDIS_URL` 指向真实例即可，代码路径不变；`eval` 不可用时
   有 `INCR`+`EXPIRE` 的降级分支。
2. **上游数据**：页面/公告/方案由后续「内容管理」工单写入。本单只读，字段契约见
   `openapi/site-openapi.json`；`status` 只认 `draft|published|archived`（CHECK 约束兜底）。
3. **管理员接口**：本单不做。`created_by` 对匿名申请记成 `site-anon:<ip>`，后续接入
   统一登录态时替换即可。
4. **CDN**：`ETag` 基于响应体，若前面挂 CDN，需要它转发 `If-None-Match` 并透传 304；
   跨域时需要把 `etag` 加进 `Access-Control-Expose-Headers`（已配置）。
5. **限流维度**：只按 IP。若上线后发现企业出口 NAT 导致整栋楼共享配额，建议改为
   `IP + 路由` 或引入 `X-Client-Id`（需要客户端配合，不在本单范围）。
6. **`publish_at` 时区**：全部 `timestamptz`，连接串强制 `-c timezone=UTC`，
   到了应用层再按站点时区展示。

---

## 7. 目录结构

```
app/
  main.py            create_app 装配（中间件顺序、CORS、异常处理）
  asgi.py            uvicorn 入口
  settings.py        环境变量（pydantic-settings）
  db.py              引擎/Session
  models.py          5 张表
  schemas.py         出入参模型 + 手机号掩码
  envelope.py        统一信封与业务码
  errors.py          异常 → 信封
  deps.py            租户上下文依赖
  public_query.py    公共查询过滤器（复用点）
  routers/site.py    7 条路由
  middleware/http.py ETag / 限流 / 安全头
alembic/             迁移（一个 revision，含全部表与索引）
tests/               62 个用例
openapi/             导出的 OpenAPI 片段
scripts/             造数、冒烟、导出文档、收集证据
evidence/            tests.txt / smoke.txt / pg-version.txt / openapi.txt
```

---

## 8. 复跑摘要

```
$ python -m pytest
======================= 62 passed, 2 warnings in 10.99s =======================

$ python scripts/smoke_live.py
全部冒烟断言通过   （17 条 [PASS]，0 条 [FAIL]，见 evidence/smoke.txt）
```

两条 warning 都来自第三方（`starlette.testclient` 的 `httpx` 弃用提示、`pytest-asyncio`
的 loop-scope 提示），与本仓库代码无关。
