# clawhunt-3029-home-blocks

会员空间平台官网 · 首页内容区块定义（S4-SITE-006）：基于通用内容表 `site_page` / `site_block`，
为首页定义 5 种区块的 payload 结构、长度/必填校验与默认排序，并附带一套虚构首页种子数据。

- 技术栈：Python 3.11+ / Pydantic v2 / SQLAlchemy 2 / Alembic / PostgreSQL 16
- 交付物：5 个 Pydantic schema（`app/site/home/blocks.py`）、首页种子脚本（`scripts/seed_home.py`）、
  校验测试（`tests/`）、字段说明文档（`docs/home-blocks.md`）、证据目录（`evidence/`）

## 1. 目录结构

```
app/site/home/blocks.py      5 个区块模型 + 判别联合 HomeBlockPayload + validate_home_block() 入口
app/site/home/seed_data.py   虚构首页种子内容（5 个区块，企业名一律「示例科技…」类）
app/models.py                ORM：site_page / site_block（公共字段 id/org_id/site_id/created_at/created_by/updated_at/deleted_at）
app/db.py                    DSN 只从环境变量 HOME_DB_DSN 读取
alembic/versions/0001_site_page_site_block.py   最小迁移（S4-SITE-003 合入后删除）
scripts/seed_home.py         种子脚本：先校验再清后插，幂等
scripts/query_home_blocks.py 通用查询：按 slug='home' 关联读出 block_type 与 sort_order
scripts/collect_evidence.py  一次性生成 evidence/ 下的原始输出
tests/test_home_blocks.py    schema 矩阵 / 边界 / 入口用例（49 条）
tests/test_seed_home.py      种子写入 + 通用查询 + 幂等（5 条，需 PostgreSQL）
verify/home_blocks.sql       AC4 的 psql 版通用查询
docs/home-blocks.md          字段说明与错误示例
evidence/                    真实测试与实跑日志（见第 5 节）
```

## 2. 依赖与安装

```bash
python -m pip install -r requirements.txt   # pydantic 2.x / SQLAlchemy 2.x / alembic / psycopg / pytest
```

运行环境只需要一个环境变量：

```bash
# Linux / macOS：按 HOME_DB_USER / HOME_DB_PASSWORD / HOME_DB_HOST / HOME_DB_NAME 四个变量拼出连接串
export HOME_DB_DSN="postgresql+psycopg://$(printf %s "$HOME_DB_USER")@$HOME_DB_HOST:5432/$HOME_DB_NAME"
# Windows PowerShell：同样由本机变量拼出，形如 postgresql+psycopg://仅用户名@主机:端口/库名
```

连接字符串由本机环境变量拼出，仓库和代码里没有任何真实凭据。表结构来自 Alembic 迁移：

```bash
python -m alembic upgrade head
```

> `alembic/versions/0001_site_page_site_block.py` 是 S4-SITE-003 尚未合入时的最小迁移；
> **S4-SITE-003（site_page / site_block 通用内容表）合入后删除本迁移**，并保证 block_type CHECK 仍含 5 个取值。

## 3. 运行

```bash
make migrate       # = python -m alembic upgrade head
make seed-home     # = python scripts/seed_home.py --print-blocks
make verify-home   # = python scripts/query_home_blocks.py（count=5 且 sort_order 严格递增时退出 0）
make test          # = python -m pytest -q
make evidence      # = python scripts/collect_evidence.py --out evidence
```

种子脚本幂等：重复执行会先删掉该页面下既有区块再重新插入，页面行只创建一次。
未设置 `HOME_DB_DSN` 时脚本以退出码 2 给出明确报错，不会写任何数据。

## 4. 默认排序

`HOME_BLOCK_ORDER = {hero:10, highlight_stats:20, featured_events:30, space_teaser:40, join_cta:50}`，
种子脚本与测试引用同一常量，间隔 10 便于日后插位。

## 5. 逐条测试与预期输出

命令均在仓库根目录执行；完整原始输出见 `evidence/`（每份文件末尾带 `EXIT=` 行）。

| 验收项 | 命令 | 预期 | 证据文件 |
| --- | --- | --- | --- |
| AC1 5 种区块各有通过与失败用例 | `python -m pytest -v tests/test_home_blocks.py -k "test_hero_ok or test_hero_title_too_long or test_highlight_stats_ok or test_highlight_stats_value_and_ref_both_empty or test_featured_events_ok or test_featured_events_auto_with_ids or test_space_teaser_ok or test_space_teaser_one_slug or test_join_cta_ok or test_join_cta_button_too_long"` | `10 passed` | `evidence/schema-matrix.txt` |
| AC2 主标题超过 24 字失败且错误含 title | `python -m pytest -v tests/test_home_blocks.py -k title` | `8 passed`（24 字通过、25 字报 `string_too_long` 且 `loc=title`） | `evidence/title-boundary.txt` |
| AC3 value 与 stat_ref 都为空时失败 | `python -m pytest -v tests/test_home_blocks.py -k stats` | 三格 + 项数 3/2/6/7 全通过 | `evidence/stats-boundary.txt` |
| AC4 种子后通用查询读出 5 个区块且 sort_order 递增 | `python scripts/seed_home.py --print-blocks` → `python scripts/query_home_blocks.py` → 再跑一次种子与查询 | `count=5`、`sort_orders=10,20,30,40,50`、`strictly_increasing=True`、两次一致 `count = 5` | `evidence/seed-query-run1.txt`、`seed-query-run1-query.txt`、`seed-query-run2.txt`、`seed-query-run2-query.txt`、`count-after-run1.txt`、`count-after-run2.txt` |
| 全量 | `python -m pytest -v` | `54 passed` | `evidence/pytest.txt` |
| 种子写库用例 | `python -m pytest -v tests/test_seed_home.py` | `5 passed` | `evidence/seed-tests.txt` |

未设置 `HOME_DB_DSN` 时 `tests/test_seed_home.py` 的 5 条会 skip，其余 49 条仍全绿。

## 6. 对接点（已用桩/mock，不依赖其他工单）

| 对接方 | 本单用法 | 说明 |
| --- | --- | --- |
| S4-SITE-003 通用内容表 | `app/models.py` + `alembic/versions/0001_*` | 只复用 `site_page` / `site_block` 两张表；迁移在本单未合入时提供，合入后删除 |
| 媒体库（背景图） | `hero.bg_media_id` 存媒体 UUID | 媒体库接口未接入，种子使用固定 UUID，渲染时由前端按 UUID 取图 |
| 产业方向统计接口 | `highlight_stats.items[].stat_ref` 只存字段名 | 接口实现不在本单范围；前端按字段名取值，取不到时必须报错而不是渲染 0 |
| 活动中心 | `featured_events` 存 mode 与手选 `event_ids` | auto 模式由活动服务返回最近 3 场公开活动，本单只校验「auto 不得带手选」 |
| 空间目录 | `space_teaser.slugs` | 空间 slug 由空间服务维护，本单只校验格式与 2–4 个的数量 |

## 7. 错误结构

`validate_home_block()` 校验失败抛 `ValidationError`，用 `errors_as_dicts(exc)` 得到
`{block_type, loc, code, message}` 四段；`loc` 去掉判别联合前缀（`hero.title` → `title`），
`highlight_stats` 的项级错误定位到 `items.<下标>`。未知 `block_type` 或 payload 与入参类型不一致时抛 `HomeBlockError`。

## 8. 保密

全部内容为虚构示例数据（「示例科技」类企业名、example.com 链接、虚构活动 ID 与空间 slug），不含客户名称与真实企业/个人信息。
