# 会员空间平台 · 空间列表与详情公开接口

官网无需登录的空间目录接口：带 `space_type` 多选与 `capacity` 最少容纳筛选的分页列表；以及带设施中文名、按 `sort_order` 排序的图集、同类型 2 个相邻空间推荐的详情。只对外暴露已发布且未软删的空间。

## 需求原文

【本单范围】实现 GET /api/site/spaces：参数 space_type（可多选）、capacity（最少容纳人数）、page、page_size（默认 12，最大 50，超出按 50 处理）；返回 slug、name、space_type、capacity_min、capacity_max、summary、cover（URL 与宽高）、facility_codes。实现 GET /api/site/spaces/{slug}：返回详情、设施列表（含后端字典提供的中文名）、按 sort_order 排序的图集、同类型的 2 个相邻空间推荐。只返回已发布空间；slug 不存在或未发布均返回 404。附 pytest 与 OpenAPI。

## 快速开始

```bash
python -m venv .venv
.venv/Scripts/pip install -e .[dev]
# 连接串只从环境变量读，绝不落盘；这里不带 options，schema 由 --schema / DB_SCHEMA 指定
set DATABASE_URL=<驱动+账号@主机:端口/库名>
.venv/Scripts/python -m app.seed --schema site_space_demo   # 写入演示目录（6 个已发布空间；--schema 必填）
set DB_SCHEMA=site_space_demo                                # 应用把 search_path 钉到这个 schema
.venv/Scripts/python -m uvicorn app.main:app --port 8000
```

可选环境变量：`SITE_ASSET_BASE_URL`（CDN 前缀，对象键拼成 `cover.url` 的绝对地址）、`CORS_ALLOW_ORIGINS`（逗号分隔的官网源）。

## 接口

### GET /api/site/spaces

| 参数 | 说明 | 默认 |
| --- | --- | --- |
| `space_type` | 空间类型，可重复传或逗号分隔；未知值返回空页 | 全部 |
| `capacity` | 最少容纳人数，按 `capacity_max` 匹配（含等号边界） | 不限 |
| `page` | 页码，从 1 起 | 1 |
| `page_size` | 每页条数，**上限 50，超出按 50 返回而不是报错**（先夹到 50 再进 SQL，请求多大的值都不会放大内存） | 12 |

响应为 `{items, meta}`，`meta = {page, page_size, total, total_pages, has_next}`。列表项字段：`slug / name / space_type / capacity_min / capacity_max / summary / cover / facility_codes`；`cover` 是 `{url, width, height}`（卡片只需要地址与固有宽高，不带媒体 id / alt / 排序），取图集里 `sort_order` 最小的一张，没有图时为 `null`；图集 `gallery` 仍是完整图片对象 `{id, url, width, height, alt, sort_order}`。排序为编辑位 `sort_order` 升序，再按 `capacity_max` 降序、`slug` 升序，翻页不会抖动。

`page` 与 `page_size` 两者都按「先补默认值，再夹取上限，下限小于 1 才报 422」的顺序处理，所以 `page=2&page_size=100` 拿到的是第 2 页每页 50 条。

### GET /api/site/spaces/{slug}

详情在列表项基础上追加 `description / floor_label / area_sqm / facilities / gallery / related`：

- `facilities`：`[{code, name}]`，中文名只从后端字典 `app/facility_dict.py` 取。库里出现字典外的 code 是录入事故：该条不返回（不把裸 code 或未翻译标签漏给访客），其余设施照常展示，缺的 code 写服务端 warning 日志供内容团队修数据。
- `gallery`：按 `sort_order` 升序的图集。
- `related`：同类型相邻空间最多 2 个，首尾位置从同类池补齐，`relation` 区分 `previous_sibling` / `next_sibling`。
- `draft`、`archived`、软删、不存在的 slug 一律 404，不区分原因，避免被用来探测资源是否存在。

错误统一 `{"error": {"code", "message", "details"?}}`；分页参数非法为 422 `invalid_pagination`；校验失败为 422 `validation_error` 并带 `details`。

`slug` 走路径校验（`^[a-z0-9][a-z0-9-]*$`，最长 64）：大写、下划线、空格、以连字符开头这类非法形状在查库之前就 422 `validation_error`，不会进到 SQL；合法形状但查不到的仍走 404 `space_not_found`。`space_type` 不设枚举白名单——未知类型返回空页而不是报错，官网下拉框因此可以自由增删类型，不用等后端发版。OpenAPI 见 `docs/openapi.json`（2 条路径、10 个 schema）。

## 目录结构

```
app/
  main.py           应用工厂、CORS、异常处理器、/healthz
  config.py         环境变量配置（连接串、CDN 前缀、CORS 源）
  constants.py      SpaceStatus / SpaceType 枚举与分页常量
  models.py         Space / SpaceMedia ORM（平台通用审计列 + 软删）
  schemas.py        Pydantic v2 响应模型
  services.py       业务规则：可见性过滤、筛选、分页夹取、相邻推荐补齐
  serializers.py    ORM -> 响应模型，CDN 绝对地址与设施字典翻译
  facility_dict.py  设施 code -> 中文名字典（单一事实来源）
  errors.py         ApiError 与三个异常处理器
  db.py             引擎/会话工厂与 schema 校验
  seed.py           演示目录种子数据
  routers/site_spaces.py  两个公开路由
tests/
  conftest.py       一次性 schema 夹具（会话结束 DROP CASCADE）
  factories.py      虚构目录数据（含草稿/归档/软删/无图空间）
  test_list_spaces.py   列表、筛选、多选、分页与 AC1/AC2（20 条）
  test_detail_space.py  详情、字典、图集、相邻推荐与 AC3（18 条）
  test_contract.py      OpenAPI 快照与常量契约（6 条）
scripts/
  run_checks.py     一条命令跑完全部检查并落 docs/checks/
  site_health.py    活体健康检查：建引擎、灌 3 个空间、实调两个端点
  export_openapi.py 导出 docs/openapi.json
docs/checks/        现场原始输出（命令 + 输出 + 退出码）
```

## 验收对照

| 验收条款 | 用例 | 现场证据 |
| --- | --- | --- |
| AC1 `space_type=meeting_room` 且 `capacity=10` 只返回 `capacity_max >= 10` 的会议室 | `tests/test_list_spaces.py::test_acceptance_1_meeting_room_capacity_10`、`test_acceptance_1_boundary_capacity` | `docs/checks/07-list-spaces.log` |
| AC2 `page_size=100` 实际返回不超过 50 条 | `tests/test_list_spaces.py::test_acceptance_2_page_size_is_capped_at_50`（参数化 51 / 100 / 1000 / 2147483647） | `docs/checks/07-list-spaces.log` |
| AC3 不存在与未发布的 slug 均返回 404 | `tests/test_detail_space.py::test_acceptance_3_unknown_slug_is_404`、`test_acceptance_3_unpublished_or_deleted_slug_is_404` | `docs/checks/06-detail-space.log` |

## 复现（与现场实测同一套命令）

```bash
# 全部检查：活体健康 + 全套 pytest + OpenAPI 导出与核对（脚本自己建一次性 schema 并在结束时 DROP）
DATABASE_URL=<同上> .venv/Scripts/python -u scripts/run_checks.py
# 只看逐用例明细（连接串需带 options=-csearch_path%3D<一次性 schema>，schema 名以 imports3046 开头）
DATABASE_URL=<同上?options=-csearch_path%3Dimports3046_your_schema> .venv/Scripts/python -m pytest -v --no-header -p no:cacheprovider
```

现场结果：`44 passed`（契约 6 / 详情 18 / 列表 20），活体检查对两个端点分别拿到 200 与 404；原始输出见 `docs/checks/`，`docs/checks/00-summary.txt` 是分文件汇总。

## 说明

- 测试库用一次性 schema（名字须以 `imports3046` 开头，否则整批 skip），跑完 `DROP SCHEMA ... CASCADE`，公共 schema 不留表；检查脚本会把 `search_path` 钉成该 schema 独占（不含 `public`），表名不带 schema 前缀也不会落进公共 schema。
- 数据全部虚构（示例空间 A 等），不含任何真实企业或个人信息；交付物不出现客户名称。
- 本仓库只有读接口；后续接 CMS 时在 `services.py` 之上加写路径即可，可见性规则不必改。