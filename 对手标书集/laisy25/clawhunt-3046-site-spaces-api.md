# 会员空间平台 · 官网公开空间接口（S4-SITE-013 / ClawHunt #3046）

官网与小程序共用的两个只读接口：空间列表（类型筛选、容量筛选、分页）与空间详情（图集、设施中文名、
同类型相邻推荐）。代码在 FastAPI + SQLAlchemy 2 + Alembic 上实现，数据跑真实 PostgreSQL 16；
`pytest` 58 条用例全绿，仓库内 `docs/openapi.json` / `docs/openapi.md` 由应用生成并由测试守住不过期。

所有数据均为虚构样本（空间名、`cdn.example.test` 图片地址、描述文本），不含客户名称、真实企业或个人
信息；本单只读公开数据，不需要任何生产凭据。

## 交付物索引

| 交付物 | 位置 |
| --- | --- |
| 列表接口 | [app/api.py](app/api.py) `GET /api/site/spaces` |
| 详情接口 | [app/api.py](app/api.py) `GET /api/site/spaces/{slug}` |
| 查询 / 装配分层 | [app/repository.py](app/repository.py)、[app/services.py](app/services.py) |
| 设施中文名字典 | [app/facility_dict.py](app/facility_dict.py) + 数据迁移 [alembic/versions/0002_facility_dict.py](alembic/versions/0002_facility_dict.py) + 29 码对照表 [docs/facility-dictionary.md](docs/facility-dictionary.md) |
| 表结构迁移 | [alembic/versions/0001_initial.py](alembic/versions/0001_initial.py) |
| pytest（58 条） | [tests/](tests/) |
| 测试结果 | [evidence/tests.txt](evidence/tests.txt) |
| OpenAPI（机器可读） | [docs/openapi.json](docs/openapi.json)（`python scripts/export_openapi.py` 生成） |
| OpenAPI（评审可读） | [docs/openapi.md](docs/openapi.md) |
| 契约与错误码 | [docs/contract.md](docs/contract.md) |
| 端到端冒烟证据 | [evidence/smoke.json](evidence/smoke.json)、[evidence/http-transcript.txt](evidence/http-transcript.txt)、[evidence/verify.txt](evidence/verify.txt) |
| CI（GitHub Actions + postgres:16） | [.github/workflows/tests.yml](.github/workflows/tests.yml) |

## 快速开始

```bash
python -m pip install -r requirements-test.txt

# 1. 配置：只从环境变量读，仓库里没有 DSN 与口令
export DATABASE_URL="postgresql+psycopg://<user>@<host>:5432/clawhunt3046"
export SITE_DEFAULT_ORG_ID="11111111-1111-1111-1111-111111111111"
export SITE_DEFAULT_SITE_ID="aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa"

# 2. 建表 + 设施字典（字典在迁移里，跑完就有中文名）
alembic upgrade head

# 3. 可选：写入 73 条虚构样本（67 条已发布 + 草稿/归档/定时/软删/他租户）
python -m scripts.seed --reset

# 4. 启动
python -m uvicorn app.main:create_app --factory --host 127.0.0.1 --port 8046

# 5. 测试（需要可写的 PostgreSQL 16；测试库不存在会自动建）
export TEST_DATABASE_URL="postgresql+psycopg://<user>@<host>:5432/clawhunt3046_test"
python -m pytest

# 6. 端到端冒烟（对已启动的服务）
BASE_URL=http://127.0.0.1:8046 python scripts/smoke.py

# 7. 重新生成 OpenAPI 与设施对照表
python scripts/export_openapi.py
python scripts/export_facility_dict.py
```

## 接口

### `GET /api/site/spaces`

| 参数 | 说明 |
| --- | --- |
| `space_type` | 可多选：重复参数（`?space_type=a&space_type=b`）或逗号分隔。取值 `meeting_room` / `event_hall` / `training_room` / `private_office` / `lounge` / `studio`；未知值 422，不静默当无筛选 |
| `capacity` | 至少要容纳的人数，按 `capacity_max >= capacity` 过滤；负数 422 |
| `page` | 页码，从 1 开始；小于 1 返回 422 |
| `page_size` | 默认 12，最大 50；超过 50 按 50 处理，小于 1 按 1 处理 |

返回：`items[]`（`slug`、`name`、`space_type`、`capacity_min`、`capacity_max`、`summary`、`cover{url,width,height}`、`facility_codes[]`）
以及 `page`、`page_size`、`total`、`total_pages`、`has_next`。只包含已发布（`status=published` 且
`published_at <= now()`）、未软删除、且属于当前 org/site 的空间；封面优先 `is_cover`，没有图时为 `null`。

### `GET /api/site/spaces/{slug}`

返回详情字段、`space_type_label`、`cover`、按 `sort_order` 升序的 `gallery[]`、按字典顺序给出的
`facilities[]`（`code`、`name_zh`、`name_en`、`category`、`icon`），以及同类型按 `sort_order` 前后相邻的
最多 2 个 `recommendations[]`。slug 不存在、未发布、已归档、定时未到、已软删除、不属于当前站点，
一律 **404**，响应体 `{"detail": {"code": "SPACE_NOT_FOUND", "slug": ...}}`。

完整字段与示例见 [docs/contract.md](docs/contract.md) 与 [docs/openapi.md](docs/openapi.md)。

## 验收对照

| 验收原文 | 实现要点 | 用例 / 证据 |
| --- | --- | --- |
| 1. space_type=meeting_room 且 capacity=10 时，只返回 capacity_max 不小于 10 的会议室（测试） | `public_conditions` + `Space.space_type.in_()` + `Space.capacity_max >= capacity` | `tests/test_list_spaces.py::test_list_meeting_room_capacity_ten_only_returns_rooms_that_fit`（11 条，逐个断言类型与容量，且 8 人样本被排除；11 条完整清单见投标方案）、`evidence/smoke.json` 的 `AC1` |
| 2. page_size=100 时实际返回不超过 50 条（测试） | `max(1, min(page_size, 50))`，回显实际 `page_size` | `tests/test_pagination.py::test_page_size_hundred_is_clamped_to_fifty`、`tests/test_list_spaces.py::test_list_page_size_zero_is_clamped_to_one`、`evidence/smoke.json` 的 `AC2` |
| 3. 不存在的 slug 与未发布空间的 slug 均返回 404（测试） | 详情统一走同一组公开条件，查不到即 404 | `tests/test_detail.py::test_detail_unknown_slug_returns_404`、`test_detail_unpublished_draft_space_returns_404`，另有归档/定时/软删/他租户 4 条同类用例、`evidence/smoke.json` 的 `AC3` |

## 设计决策

- **容量口径**：`capacity` 是「至少要坐得下多少人」，所以比 `capacity_max`，边界取等号（10 人需求包含
  上限 10 人的空间）；`capacity_min` 只做展示，不参与筛选。
- **分页收敛而非报错**：官网翻页控件传大值时降级为 50 条并回显真实 `page_size`，避免 422 让页面白屏；
  `page` 越界返回空数组但保留 `total`，前端可回跳最后一页。
- **404 不区分原因**：不存在、草稿、归档、定时未到、软删、他租户，对外都是同一个 404 与同一个 code，
  不给爬虫探测「哪些 slug 存在但未发布」的机会。
- **相邻推荐**：以 `(sort_order, slug)` 为稳定次序取前后各一个；某一侧不足时用另一侧次近补齐，
  最多 2 个，绝不会把自己的 slug 推给自己。
- **设施中文名只在字典里**：业务表只存 code，详情页左联 `facility_dict`；字典漏录时 `name_zh` 退化为
  code、`category=unknown`，详情页不会 500（样例 `mixed-facility-space` 的 `sky_deck` 专门覆盖）。
- **无 N+1**：列表整页图片与设施码各一条 SQL 批量取回（`IN (...)`），详情页固定 5 条查询。

## 目录结构

```
app/            config（环境变量）/ db / models / enums / schemas / repository / services / api / main
alembic/        0001 建表 -> 0002 设施字典数据
scripts/        seed.py（虚构数据）、export_openapi.py、export_facility_dict.py、smoke.py、build_evidence.py
tests/          conftest（真 PG + Alembic）+ 6 个测试文件，58 条用例
docs/           openapi.json / openapi.md（生成）、facility-dictionary.md（生成）、contract.md
evidence/       tests.txt、verify.txt、smoke.json、http-transcript.txt、pg-version.txt、alembic.txt、seed-summary.json
.github/        workflows/tests.yml（postgres:16 service + pytest + OpenAPI 漂移检查）
```

## 环境变量

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | 是 | 运行库连接串（SQLAlchemy + psycopg 3） |
| `SITE_DEFAULT_ORG_ID` | 是 | 单站点官网的默认租户 UUID；接入网关后可被请求头覆盖 |
| `SITE_DEFAULT_SITE_ID` | 是 | 默认站点 UUID |
| `SITE_PAGE_SIZE_DEFAULT` | 否 | 默认 12 |
| `SITE_PAGE_SIZE_MAX` | 否 | 默认 50 |
| `TEST_DATABASE_URL` | 测试时 | 专用测试库；缺省回落到 `DATABASE_URL` |

## 与其他工单的对接点

- **租户**：网关鉴权后注入 `X-Org-Id` / `X-Site-Id` 请求头；本单未接真实网关，未传头时用环境变量的
  默认 org/site（`tests/test_tenant.py` 验证按头隔离）。
- **空间主数据**：本单只读；空间的增删改与发布由后台上架工单负责，本单约定 `status=published` 且
  `published_at <= now()` 才对外可见。
- **图片与 CDN**：`cover.url` / `gallery[].url` 由对象存储/CDN 工单返回，本单只透传并在库里存宽高，
  不做裁剪与签名；需要私有桶签名时在网关层加，不改变本接口字段。
- **小程序 / 官网**：两个端点与字段即前端契约，`docs/openapi.json` 可直接生成 TS 类型。

## 已知边界

- 本单没有 Docker / CI 要求；本机用真实 PostgreSQL 16.9（端口 55436）跑通，CI 另用 `postgres:16`
  服务容器复跑，运行链接见 [evidence/ci-run.md](evidence/ci-run.md)。
- 图集未做懒加载字段（如缩略图 URL），按本单验收范围只返回原图 URL 与宽高。
- 推荐只在同类型内取相邻，不做个性化排序；需要人工运营位时另开工单。
