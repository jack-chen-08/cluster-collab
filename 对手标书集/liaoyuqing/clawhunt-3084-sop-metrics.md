# S6-SOPR-006 SOP 复盘指标只读查询接口

FastAPI + SQLAlchemy 2（异步）+ PostgreSQL 16 实现的 3 个只读接口：复盘指标（周/月）、步骤明细、跳过原因 Top N。
全部为虚构数据；金额/时长按整数存储（时长单位：分钟/秒，不使用浮点参与聚合）。

## 三个接口

| 方法 | 路径 | 参数 |
|---|---|---|
| GET | `/api/sop-review/metrics` | `template_id` `version_no` `site_id?` `period=week\|month`（默认 week）`from` `to` |
| GET | `/api/sop-review/steps` | `template_id` `version_no` `site_id?` `from` `to` |
| GET | `/api/sop-review/skip-reasons` | `template_id` `version_no?` `site_id?` `from` `to` `top`（1–50，默认 10） |

辅助：`GET /api/sop-review/me`（当前用户 org 与有权限会所）、`GET /healthz`、`/docs`、`/openapi.json`。

响应统一 `{success, data, error}`：422 参数非法、401 无身份、403 会所越权/IAM org 不一致、503 IAM 不可用、无数据 200 + `items: []`。

## 运行

```bash
python -m venv .venv && . .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DATABASE_URL='postgresql+psycopg://app_user:<password>@db-host:5432/app_db'
export DB_SCHEMA=sopr_dev        # 表所在 schema，默认 public；建议用独立 schema 隔离
uvicorn app.main:app --port 8091 # 换端口只改 --port；接口路径固定 /api/sop-review/*
```

注意：必须在工程根目录（含 app/、pytest.ini 的那一层）跑 pytest/uvicorn。
上级目录若有别人的 pytest.ini/conftest.py，pytest 会把 rootdir 解析到上层并加载别人的夹具，
此时请显式传 python -m pytest --rootdir . --confcutdir . -q（tests/run_mutation_check.py 已内置这两项）。

## 测试（真实 PostgreSQL 16，不回落 SQLite）

```bash
export DATABASE_URL='postgresql+psycopg://app_user:<password>@db-host:5432/app_db'
export TEST_DB_SCHEMA=sopr_test_demo     # 任意非默认 schema 都可以，不存在会自动创建
python -m pytest -q                      # 56 passed
```

* schema 只从 `TEST_DB_SCHEMA` 或 `DB_SCHEMA` 读取，没有任何写死的库名/schema；两个都不给时用随机 `sopr_test_<6位>`。
* 测试只在**自己的 schema** 内建表、灌数、清理数据；**不会 DROP SCHEMA**，不会碰 `public` 或他人 schema。
* 同一 schema 可重复跑（数据是确定性的；已存在时复用固定模板 ID）。想从零开始请换一个新 schema 名。
* `DATABASE_URL` 未设置时整组跳过并给出原因，不会误连默认库。

## 环境变量

| 变量 | 说明 |
|---|---|
| `DATABASE_URL` | 必填，`postgresql+psycopg://...` 异步驱动 |
| `DB_SCHEMA` | 应用表所在 schema（默认 public）。连接以 `search_path=<该 schema>` 独占，不含 public |
| `TEST_DB_SCHEMA` | 测试用 schema，优先于 `DB_SCHEMA` |
| `IAM_BASE_URL` | 为空 -> 本地桩；非空 -> 调 `GET {IAM_BASE_URL}/api/iam/v1/scope` |
| `IAM_STUB_SITES` | 桩：`用户uuid=会所1,会所2;…` |
| `IAM_STUB_ORGS` | 桩：`用户uuid=org_uuid;…`，用于识别伪造的 `X-Org-Id` |
| `DEV_USER_ID` / `DEV_ORG_ID` | 仅本地无网关时兜底身份 |

## 对接点（依赖工单未就绪的部分）

1. **S2-IAM（权限）**：`app/iam.py`。默认 `StubIamClient`，由 `IAM_STUB_SITES` / `IAM_STUB_ORGS` 提供数据范围；
   生产配置 `IAM_BASE_URL` 后走 `HttpIamClient`：`GET /api/iam/v1/scope`，头 `X-User-Id` / `X-Org-Id`，
   期望返回 `{"user_id","org_id","site_ids":[…]}`（带不带 `{success,data}` 信封都能解析）。
   若真实 IAM 字段不同，只改 `HttpIamClient._parse`，接口层不动。IAM 超时/5xx/坏报文 -> 503 `iam_unavailable`。
2. **S6-SOPR-002 / 003（数据源）**：`app/models.py` 的 4 张表是数据源落地表，`app/repo.py` 是唯一的读取入口。
   若上游改为物化视图，只需把 repo 里的 select 换成视图名，接口与 Pydantic 模型不变。
3. **身份头**：由网关（S2-IAM 前置）注入 `X-User-Id` / `X-Org-Id`；应用不做登录。

## 数据模型（全部含 id/org_id/site_id/created_at/created_by/updated_at/deleted_at）

* `sop_template`：模板（`template_code` + `version_no`）
* `sop_review_period`：按日汇总的复盘期（`instance_total/completed/overdue`、`steps_total/skipped`、`session_minutes int[]` 逐会话时长）
* `sop_review_step`：步骤级（`step_no`、`step_total/done/overdue/skipped`、`step_seconds int[]`）
* `sop_review_skip_reason`：跳过原因编码表（`reason_code`、`reason_name`、`skip_count`）

## 口径

* 不传 `site_id` = 统计本 org 全部会所；传 `site_id` 只统计该会所；`site_id` 不在 IAM 数据范围 -> 403。
* 模板不属于当前 org 或已软删除 -> 200 + `items: []`（不 404，不泄漏存在性）。
* 比率保留 4 位小数，分母为 0 时为 `0.0`；分位用最近秩（nearest-rank，升序第 ceil(p·N) 个）。
* steps 按 `overdue_rate` 降序，同率按 `step_no` 升序；skip-reasons 按次数降序，同次数按 `reason_code` 升序。

## 测试用例分布

| 文件 | 条数 | 内容 |
|---|---|---|
| tests/test_acceptance.py | 24 | AC1–AC4：422 校验、403 越权、跨 org 空数组、无数据空数组、OpenAPI |
| tests/test_logic.py | 20 | 周/月聚合值（含 site_id=A1 口径）、分位、排序、Top N、schema 隔离 |
| tests/test_mutation.py | 7 | 故意改坏实现，断言用例会红（反例，防常绿） |
| tests/test_iam.py | 5 | IAM 桩解析、HTTP IAM 正常/异常、503 |

## 证据

`evidence/` 下的日志均为本仓库代码的真实运行输出（2026-12-10 复跑，56 passed）：

| 文件 | 内容 |
|---|---|
| `pytest-fresh-schema.log` | 全新非默认 schema `sopr_review_ev1` 上 56 passed（-v 明细 + rootdir 行） |
| `pytest-rerun-same-schema.log` | 同一 schema 二次运行 56 passed（幂等，不重建 schema） |
| `pytest-db-schema-fallback.log` | 只设 `DB_SCHEMA` 不设 `TEST_DB_SCHEMA` 56 passed（证明没写死 schema） |
| `pytest-no-database-url.log` | 不给 `DATABASE_URL` 时整组 skip，不假装通过 |
| `mutation-detected.log` | 2 个变异（比率互换、会所过滤失效）均被用例抓红，复原后 56 passed |

复跑命令（Linux/macOS 把 set 换成 export）：

```bat
set DATABASE_URL=postgresql+psycopg://app_user:<password>@db-host:5433/app_db
set TEST_DB_SCHEMA=sopr_review_selfcheck
python -m pytest --rootdir . --confcutdir . -q
python tests/run_mutation_check.py
```
