# 会员空间平台 · 情报条目原文链接强制校验（source-url guard）

落实「没有原文链接的条目不生成」：条目在入库、生成、审批、发布四个环节各有一道闸，
外加一个只给主管看的丢弃统计接口。全部逻辑用虚构样例数据跑通，测试零外网依赖。

## 运行环境

- Python 3.11+
- FastAPI 0.115 / SQLAlchemy 2.0 / Alembic 1.14 / Pydantic 2
- 默认 SQLite（零外部依赖），可切 PostgreSQL 16；连接串只从环境变量读取

```bash
pip install -r requirements.txt
python -m pytest -v          # 全量用例
python tools/run_evidence.py # 四条 AC 的端到端证据
```

### 环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `INTEL_DATABASE_URL` | `sqlite+pysqlite:///./intel_guard.db` | 数据库连接串；PostgreSQL 形如 `postgresql+psycopg://<user>:<password>@<host>:<port>/<dbname>`，口令只在运行时注入 |
| `INTEL_TITLE_SIMILARITY_THRESHOLD` | `0.6` | 页面标题与条目标题的相似度阈值 |
| `INTEL_ROBOTS_POLICY` | `respect` | robots 判定策略开关 |
| `INTEL_DISCARDS_VIEW_ROLES` | `supervisor` | 丢弃统计接口的可见角色，逗号分隔；默认只有主管 |
| `INTEL_FETCH_TIMEOUT_SECONDS` | `10` | 线上抓取超时 |

## 五道闸

### 1. 入库门槛（`app/intel/validation.py`）

正文提取后校验 `source_url`，校验纯函数返回 `(ok, discard_reason, detail)` 三元组：

| discard_reason | 触发条件 |
| --- | --- |
| `no_source_url` | 为空、不是绝对 http/https 地址、缺少主机 |
| `host_mismatch` | 主机不在来源 `allowed_hosts` 白名单内（比对忽略大小写与端口） |
| `not_article_page` | 命中来源 `entry_urls` 入口列表页，或路径命中 `search_path_patterns` 站内搜索规则 |

不合格的条目落库为 `status=discarded` 并写 `discard_reason`，同时在 `intel_discard_log`
留一条 `raw_source_url` 与 `rule_detail`。

### 2. 生成门槛（`app/intel/generation.py`）

打标、摘要、条件抽取、匹配四个入口都先走 `require_valid_source_url`，不满足就抛
`MissingSourceUrlError`——断言在调用模型之前，所以模型一次都不会被调用。
测试用 `RecordingModelClient` 记录调用次数并断言其为 0。

### 3. 审批前复检（`app/intel/approval.py`）

审批时用 `safe_fetch` 重访原文链接（先判 robots，再调可注入的 fetcher）。返回 404 / 410
直接判为断链；200 时比对页面标题与条目标题的相似度（`difflib.SequenceMatcher.ratio`，
阈值 0.6），低于阈值同样判为断链。断链条目被标记 `link_broken=true`，接口返回 409，
不允许审批通过。

### 4. 发布门槛（`app/intel/publishing.py`）

简报编排与提醒生成前再次断言每条都有有效原文链接，任何一条不合格就整体拒绝。

### 5. 丢弃统计接口

`GET /api/intel/discards?reason=&from=&to=` 返回丢弃记录列表与按原因分组的计数；
`GET /api/intel/discards/stats` 只返回计数。**仅主管可见**：角色由 `X-Role` 头给出，
`supervisor` 放行，其余角色（operator / viewer / auditor）一律 403，无凭据 401。
可见角色集合可用环境变量 `INTEL_DISCARDS_VIEW_ROLES` 扩展（如 `supervisor,auditor`），
不改代码；若客户口径是「仅主管」，保持默认值即可。

## 数据表

三张业务表统一带 `id(UUID)` / `org_id` / `site_id` / `created_at` / `created_by` /
`updated_at` / `deleted_at`（软删除）：

- `intel_sources`：来源配置，`allowed_hosts` / `entry_urls` / `search_path_patterns`
- `intel_items`：情报条目，`title` / `source_url` / `host` / `status` / `discard_reason` / `link_broken`
- `intel_discard_log`：丢弃日志，`item_id` / `discard_reason` / `raw_source_url` / `rule_detail` / `discarded_at`

初始迁移在 `alembic/versions/0001_initial_schema.py`：

```bash
export INTEL_DATABASE_URL=sqlite+pysqlite:///./intel_guard.db
python -m alembic upgrade head
python tools/check_migration.py   # 临时库上跑一遍 upgrade/downgrade 自检
```

## 对外接口

| 方法 | 路径 | 角色 | 说明 |
| --- | --- | --- | --- |
| GET | `/healthz` | 公开 | 健康检查 |
| GET | `/api/intel/discards` | supervisor | 丢弃记录 + 按原因统计，支持 `reason` / `from` / `to` |
| GET | `/api/intel/discards/stats` | supervisor | 只返回按原因分组计数 |
| POST | `/api/intel/approval` | supervisor / operator | 审批前复检原文链接，断链返回 409 |

## 测试与证据

```bash
python -m pytest -v                # 46 条用例
python tools/run_evidence.py       # 四条 AC 的端到端过程
python tools/ac_matrix.py          # 每条 AC 的用例名与实测末行
python tools/ac_states.py          # AC / 状态项 / 期望值 / 实测值 / 证据文件
python tools/scan_forbidden.py     # 禁词与疑似密钥扫描
```

实测日志在 `docs/checks/`：

- `pytest-output.log`：全量用例输出
- `evidence.log`：四条 AC 的端到端证据
- `ac-matrix.log`：逐条 AC 的用例名与末行
- `ac-states.log`：机器可读的 AC 状态表
- `migration-check.log`：迁移 upgrade/downgrade 自检
- `hygiene-scan.log`：禁词与密钥扫描

抓取器一律用桩（`tests/conftest.py` 的 `StubFetcher`），测试过程不发起任何外网请求。
反向对照也做了：链接合格时模型恰好被调用 1 次、200 且标题一致时审批通过、扫描器对
人为植入的 key 能报 FAIL，证明这些断言不是恒真。

## 对接点说明

本单是独立服务，与其他工单的接口以桩方式对接：

- **抓取层**：`app/intel/fetching.py` 的 `Fetcher` 协议。线上用 `http_fetcher()`，测试注入桩。
  若与既有采集工单对接，用其抓取结果实现同一协议即可。
- **模型层**：`app/intel/model_client.py` 的 `ModelClient` 协议（只有一个 `complete` 方法）。
  生产实现接入既有模型网关，测试用 `RecordingModelClient`。
- **身份层**：`app/security.py` 的 `get_principal` 现在从 `X-Role` 头取角色，接 IAM 后替换该
  依赖即可，角色集合与 403 语义不变。
- **robots 判定**：`AllowAllRobotsPolicy` 是放行默认实现，接入 robots.txt 解析时实现
  `RobotsPolicy` 协议替换即可。

全部样例数据均为虚构，仓库与文档中不含任何真实企业名称、人名、联系方式。
