# 官网产业方向统计聚合表（订单 #3061）

会员空间平台官网的「产业方向统计」只使用**聚合数据**：一张 `site_industry_stat` 快照表 + 小样本合并函数 + Alembic 迁移 + pytest 测试 + 字段说明。表内没有任何企业名称、企业 ID、联系人字段，也不保存单个会员企业的记录。

## 一、技术栈与依赖

- Python 3.11+（实测 3.11.9）
- SQLAlchemy 2.0.43（`Mapped` / `mapped_column` 声明式模型）
- Alembic 1.16.5（迁移，PostgreSQL 16 兼容；测试跑 SQLite 内存库）
- pytest 8.4.2
- 连 PostgreSQL 时由部署镜像提供 psycopg 3 驱动，仓库不锁定该驱动版本

本单不访问网络、不连 Redis，也不读取任何企业明细；CRM 侧用接口桩代替。

## 二、目录

| 路径 | 内容 |
| --- | --- |
| `app/models.py` | `SiteIndustryStat` 模型（15 列、检查约束、部分唯一索引） |
| `app/aggregation.py` | 小样本合并、万分比尾差分配、幂等发布、官网查询 |
| `app/crm_stub.py` | CRM 字典与聚合计数接口桩 |
| `migrations/versions/0001_site_industry_stat.py` | 建表迁移（含索引与约束） |
| `migrations/env.py` | 只从环境变量读取数据库 URL |
| `tests/test_industry_stat.py` | 29 条用例（含参数化） |
| `docs/site_industry_stat.fields.md` | 字段、类型、是否必填、取值来源、写入方 |
| `docs/privacy.md` | 一页隐私说明：小于 5 家合并防反推 |
| `tools/ac_states.py` | 生成 AC 实测行（固定字段） |
| `tools/publish_demo.py` | 用虚构计数跑通「同步 → 合并 → 发布 → 查询」 |
| `evidence/` | 真实命令输出与退出码 |

## 三、安装

```powershell
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
```

类 Unix 把第二行换成 `.venv/bin/pip install -r requirements.txt`。

## 四、建库与迁移（PostgreSQL 16）

数据库地址只从环境变量 `SITE_INDUSTRY_STAT_DB_URL` 读取，仓库与 `alembic.ini` 都不写连接串和口令：

```powershell
$env:SITE_INDUSTRY_STAT_DB_URL = "postgresql+psycopg://<user>:<password>@<db-host>:5432/<db-name>"
.\.venv\Scripts\alembic upgrade head
.\.venv\Scripts\alembic current
```

类 Unix 用 `export SITE_INDUSTRY_STAT_DB_URL=...` 与 `.venv/bin/alembic upgrade head`。预期 `alembic current` 输出 `0001_site_industry_stat (head)`。回滚用 `alembic downgrade base`。

测试环境不需要 PostgreSQL：`tests/conftest.py` 用 SQLite 内存库 `create_all`，另一条用例把同一份迁移 `upgrade head` 到临时 SQLite 文件后比对列集合与唯一索引，证明迁移与模型一致。

## 五、跑测试

```powershell
.\.venv\Scripts\python.exe -m pytest -q --no-header -p no:cacheprovider
```

预期 `29 passed`，退出码 0。按 AC 过滤：

```powershell
.\.venv\Scripts\python.exe -m pytest -q -k ac1 --no-header -p no:cacheprovider
.\.venv\Scripts\python.exe -m pytest -q -k ac2 --no-header -p no:cacheprovider
.\.venv\Scripts\python.exe -m pytest -q -k ac3 --no-header -p no:cacheprovider
```

机器可读的逐项实测：

```powershell
.\.venv\Scripts\python.exe tools/ac_states.py
.\.venv\Scripts\python.exe tools/publish_demo.py
```

## 六、规则落地

1. **小样本合并**：`member_company_count < 5` 的方向并入 `other`，`is_merged=true`、`needs_review=true`；等于 5 保留。阈值是 `aggregation.SMALL_SAMPLE_THRESHOLD = 5`。
2. **万分比尾差**：`share_bp` 用最大余数法分配，先取 floor，剩余基点按小数部分降序分配，余数相同按 `industry_code` 升序，保证同一输入同一输出，单快照求和恒为 10000。
3. **每个日期一份快照**：`publish_snapshot` 先软删除同 `site_id + snapshot_date` 的有效行再插入；部分唯一索引 `(site_id, snapshot_date, industry_code) WHERE deleted_at IS NULL` 在数据库层兜底。
4. **发布可见性**：`list_published` 只返回 `published = true AND deleted_at IS NULL` 的行；不传日期取该站点最新已发布日期。
5. **隐私**：表中没有企业级标识，合并阈值防止用「只有 N 家」反推具体企业，详见 `docs/privacy.md`。

## 七、CRM 字典同步对接点

工单 S2-CRM 尚未就位，`app/crm_stub.py` 提供两个待替换函数：

- `fetch_industry_dict() -> {industry_code: industry_name}`：真实实现为 `GET {CRM_BASE_URL}/industry-dict`；
- `fetch_industry_counts(org_id) -> {industry_code: count}`：真实实现为 `GET {CRM_BASE_URL}/industry-stats`，只传聚合计数。

`CRM_BASE_URL` 与服务令牌都从环境变量读取，不写进代码。替换这两个函数后，同步任务只需按下面的方式调用，聚合与查询代码不动：

```python
from datetime import date
from app.aggregation import publish_snapshot
from app.crm_stub import fetch_industry_counts, fetch_industry_dict

counts = fetch_industry_counts(str(org_id))
rows = publish_snapshot(
    session,
    counts,
    org_id=org_id,
    site_id=site_id,
    snapshot_date=date.today(),
    industry_names=fetch_industry_dict(),
)
```

`publish_snapshot` 默认 `created_by="crm_sync"`、`published=True`。

## 八、字段与隐私文档

- 字段说明：`docs/site_industry_stat.fields.md`（15 个字段的类型、必填、默认值、取值来源、写入方，以及约束与索引清单）
- 隐私说明：`docs/privacy.md`

## 九、证据

`evidence/` 下每份日志都记录命令、真实输出与退出码；主要文件：

| 文件 | 内容 |
| --- | --- |
| `pytest-q.log` | 全量测试 `29 passed` |
| `pytest-v.log` | 逐条用例名 |
| `pytest-ac1.log` / `pytest-ac2.log` / `pytest-ac3.log` | 三个 AC 的子集 |
| `ac-states.log` | 固定字段的 AC 实测行 + `ROWS=.. MISMATCH=0` |
| `publish-demo.log` | 虚构计数端到端发布结果 |
| `alembic-upgrade.log` | 迁移 `upgrade head` 到 SQLite 文件 |

## 十、边界

- 迁移按 PostgreSQL 16 语法编写，但本机没有真实 PG 实例；AC 只要求模型与迁移一致，测试在 SQLite 上跑通，生产首次部署仍需 DBA 在 PG 16 试跑一次 `upgrade head`。
- CRM 是接口桩，未与真实 S2-CRM 联调；对接点见第七节。
- 快照发布默认同步即发布（`published=True`）；如需人工复核后再发布，调用时传 `published=False`，复核后重发同一快照即可。

