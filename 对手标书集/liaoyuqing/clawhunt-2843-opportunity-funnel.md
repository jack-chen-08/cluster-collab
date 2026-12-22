# 会员空间平台 · 商机列表与漏斗汇总（S2-CRM-030）

`GET /api/crm/opportunities`：按 13 个条件筛选商机，返回分页列表与**同一口径**的漏斗汇总（家数、金额合计、加权金额合计、按阶段的子聚合）。

- 技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16 / pg_trgm。
- 金额一律以「分」为整数存储与计算；加权金额在 SQL 内用整数运算四舍五入到分，全程不经过浮点。
- 所有查询强制带 `org_id`，并排除软删除（`deleted_at` 非空）与已合并（`merged_into_id` 非空）的商机。

## 目录

```text
app/
  api/opportunities.py      列表与汇总路由，参数解析、分页、排序白名单
  services/opportunity_query.py  筛选条件、排序、汇总、按阶段聚合、派生列
  models.py                 companies / opportunities 两张表
  db.py  config.py  clock.py  deps.py  schemas.py  main.py
migrations/                 0001_opportunity_funnel.py（建表 + pg_trgm 扩展 + GIN 索引）
tests/                      pytest 用例（AC1 整数对齐、AC2 冻结时间、AC3 逐参数覆盖、范围与排序）
docs/evidence/              真实运行日志
docs/checks/                逐条 AC 的取值对照
scripts/run_tests.ps1       测试入口（读取环境变量）
```

## 配置：只从环境变量读取

| 变量 | 必需 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | 是 | SQLAlchemy 连接串，口令中的特殊字符按 URL 规则转义 |
| `APP_ENV` | 否 | 默认 `stub`，表示身份走接口桩 |
| `CLAWHUNT_TEST_DATABASE_URL` | 测试时 | pytest 使用的库；未设置时回退到 SQLite 文件 |
| `ALEMBIC_DATABASE_URL` | 迁移时可选 | 未设置时回退到 `DATABASE_URL` |

仓库里没有任何口令、令牌或连接串；示例命令只用变量名引用。

## 准备数据库（PostgreSQL 16）

1. 创建库（示例库名 `clawhunt_2843`）。
2. 执行迁移：

```powershell
$env:ALEMBIC_DATABASE_URL = $env:DATABASE_URL
python -m alembic upgrade head
```

迁移会 `CREATE EXTENSION IF NOT EXISTS pg_trgm` 并建立两个 GIN 三元组索引（`opportunities.name`、`companies.name`），供关键字 `q` 的模糊匹配使用。若部署账号没有建扩展权限，需要由 DBA 预先在该库安装 `pg_trgm`，否则迁移在第一步报权限错误（不会静默退化成全表扫描）。

不依赖云数据库时可用 SQLite 回退：把 `DATABASE_URL` 指向一个本地文件（如 `sqlite+pysqlite:///./local.db`），迁移会自动跳过扩展与 GIN 索引、改为普通 B-tree 索引；接口、筛选、汇总逻辑完全一致，仅 `q` 的模糊匹配没有三元组索引加速。

## 启动

```powershell
$env:DATABASE_URL = "<PostgreSQL 连接串>"
python -m uvicorn app.main:app --port 8000
```

`GET /healthz` 返回 `{"status": "ok"}`。接口文档在 `/docs`。

## 鉴权（S2-IAM 接口桩）

本单依赖 S2-IAM（身份、角色与数据范围）。落地前用接口桩：请求头 `X-Stub-Org-Id` 与 `X-Stub-User-Id` 各带一个 UUID，分别作为当前组织与当前用户；缺失或非法时返回 401。

对接点只有一个函数：`app/deps.py::get_auth_context`。接入真实 S2-IAM 时把它替换为「校验访问令牌 → 返回 `AuthContext(org_id, user_id, data_scope)`」，下游路由、筛选与汇总不需要改动。`data_scope` 预留给数据范围（本人/团队/全组织）裁剪，目前固定为组织级。

## 参数表

| 参数 | 类型 | 多值 | 默认 | 说明 |
| --- | --- | --- | --- | --- |
| `stage` | string | 是 | 空 | 阶段：`discovery` `site_visit` `proposal` `negotiation` `won` `lost` |
| `open_only` | bool | 否 | `false` | `true` 时只保留开放阶段（前四个） |
| `owner_user_id` | uuid | 是 | 空 | 负责人；值 `me` 解析为当前用户 |
| `company_id` | uuid | 否 | 空 | 会员企业 |
| `membership_tier` | string | 是 | 空 | 会员等级，取自企业表 |
| `space_type` | string | 是 | 空 | 空间类型，取自企业表 |
| `close_from` | date | 否 | 空 | `expected_close_date >= close_from`（闭区间） |
| `close_to` | date | 否 | 空 | `expected_close_date <= close_to`（闭区间） |
| `amount_min_fen` | int | 否 | 空 | 预计首年金额下限（分，含） |
| `amount_max_fen` | int | 否 | 空 | 预计首年金额上限（分，含） |
| `win_probability_min` | int | 否 | 空 | 赢率下限，0–100 |
| `stale_days` | int | 否 | 空 | 只返回开放阶段且 `stage_changed_at` 早于「今天 − N 天」零点的商机 |
| `q` | string | 否 | 空 | 关键字，对商机名称或企业名称做 `pg_trgm` 模糊匹配 |
| `page` | int | 否 | 1 | 页码，最小 1 |
| `page_size` | int | 否 | 20 | 每页条数，超过 100 按 100 处理并在响应里回显实际值 |
| `sort` | string | 否 | `-updated_at` | 白名单：`expected_close_date`、`-expected_first_year_amount_fen`、`-stage_changed_at`、`-updated_at`；其它值 422 |

多值参数既支持重复传参（`?stage=proposal&stage=won`），也支持逗号分隔（`?stage=proposal,won`），两种写法等价，重复值会去重。

`sort` 的每个选项都以 `id` 升序作为次级排序键，保证翻页稳定、不会跨页重复或漏行。

## 响应

```json
{
  "items": [
    {
      "id": "…", "name": "…", "company_id": "…", "company_name": "…",
      "stage": "proposal", "owner_user_id": "…",
      "expected_first_year_amount_fen": 12000000,
      "weighted_amount_fen": 3960000,
      "membership_tier": "gold", "space_type": "private_office",
      "seats_needed": 24, "expected_close_date": "2027-02-01",
      "days_in_stage": 12
    }
  ],
  "summary": {
    "total_count": 1200,
    "amount_total_fen": 48201300,
    "weighted_total_fen": 16102487,
    "by_stage": [
      {"stage": "discovery", "count": 0, "amount_fen": 0, "weighted_fen": 0}
    ]
  },
  "page": 1, "page_size": 20, "total_pages": 60, "sort": "-updated_at"
}
```

列表项字段与工单一致：`id`、`name`、`company_id`、`company_name`、`stage`、`owner_user_id`、`expected_first_year_amount_fen`、`weighted_amount_fen`、`membership_tier`、`space_type`、`seats_needed`、`expected_close_date`、`days_in_stage`。

## 汇总口径

1. **同一套条件**：列表查询与汇总查询共用 `services/opportunity_query.py` 里的同一个条件列表（`build_conditions`），不存在「列表筛了、汇总没筛」。
2. **不受分页影响**：`total_count`、`amount_total_fen`、`weighted_total_fen` 与 `by_stage` 都在分页之前按全部命中行聚合；`page`/`page_size` 只裁剪 `items`。
3. **加权金额**：`weighted_amount_fen = round_half_up(amount × win_probability / 100)`，在 SQL 内用整数完成：

   ```sql
   CAST(CAST(expected_first_year_amount_fen * win_probability + 50 AS BIGINT) / 100 AS BIGINT)
   ```

   整数除法向零截断，`+50` 后截断即四舍五入；金额与赢率都是非负整数，因此结果与 Python 的 `(amount * probability + 50) // 100` 逐分相等。分母写成 SQL 字面量 `100` 而不是绑定参数，是因为 SQLAlchemy 会把整型除法的除数和被除数转成 `NUMERIC`（真除法），那样拿到的就是小数而不是整数分。
4. **按阶段子聚合**：`by_stage` 固定按 `discovery`、`site_visit`、`proposal`、`negotiation`、`won`、`lost` 的顺序返回；某阶段没有命中行时也会出现且计数为 0。
5. **空结果**：`total_count`、`amount_total_fen`、`weighted_total_fen` 都是 `0`，不是 `null`。
6. **天数**：`days_in_stage = 今天(UTC) − stage_changed_at 的 UTC 日期`，最小 0；「今天」由 `app/clock.py` 统一提供，便于冻结。

## 筛选细节

- `stale_days`：条件等价于 `stage ∈ 开放阶段 AND stage_changed_at < (今天 − N 天) 的 UTC 零点`。整 N 天前那一天不算（严格小于），N=0 表示「今天零点前改过阶段」；`won`/`lost` 永不入选。
- `q`：对商机名称与企业名称做 `lower(col) LIKE lower(%q%)`，`%`、`_`、`\` 会被转义；PostgreSQL 上由 `pg_trgm` 的 GIN 索引支撑。
- 企业侧过滤（`membership_tier`、`space_type`）同时要求企业自身未软删除、`org_id` 与请求一致。
- `open_only=false` 不额外限制阶段（与工单「true 只返回开放阶段」一致）。

## 测试

用例覆盖：AC1（≥1000 条数据下汇总与 Python 整数逐条求和逐值相等、按阶段子聚合、分页不影响汇总、空集与舍入边界）、AC2（冻结时间下 30 天边界、N=0/30/60、只含开放阶段、汇总同口径、时钟可注入）、AC3（13 个筛选参数逐项用例 + 组合交集 + LIKE 转义）、范围与排序（`org_id` 隔离、软删除、已合并、默认与三项显式排序、非法排序 422、`page_size` 上限、派生列、字段契约）。

在 PostgreSQL 16 上（主口径）：

```powershell
$env:CLAWHUNT_TEST_DATABASE_URL = $env:DATABASE_URL
powershell -File scripts/run_tests.ps1
```

不设 `CLAWHUNT_TEST_DATABASE_URL` 时回退到 SQLite 文件，用于离线自查：

```powershell
python -m pytest -v
```

测试前会自动把目标库的 `public` schema 重建（PostgreSQL），再跑 `alembic upgrade head` 建表，因此迁移本身也在覆盖范围内；每个用例开始前清空两张表。

## 证据

| 文件 | 内容 |
| --- | --- |
| `docs/evidence/pg16-pytest.log` | PostgreSQL 16 上全量 pytest 的原始输出（含用例名、耗时、通过数与退出码） |
| `docs/checks/summary-baseline.md` | AC1：Python 整数基准与接口汇总的两行取值 |
| `docs/checks/summary-by-stage.md` | AC1：按阶段子聚合的两侧对照 |
| `docs/checks/stale-cases.md` | AC2：N=0/30/60 的命中与排除 id |
| `docs/checks/filter-coverage.md` | AC3：13 个参数 → 用例 → 断言 |
| `docs/checks/float-scan.txt` | 金额相关代码里没有浮点运算的扫描结果 |

## 不含项与边界

- 不含商机详情、创建、编辑、阶段推进与赢率计算规则；这些属于其它工单。
- 不含前端漏斗图与导出。
- 不含跨组织报表：本接口固定在一个 `org_id` 内。
- 阶段取值按工单约定的六个；出现新阶段时列表不过滤它，但 `open_only` 与 `stale_days` 只认约定的四个开放阶段。
- 数据范围（本人/团队）裁剪留给 S2-IAM 的 `data_scope`，本单按组织级实现。
