# 收听数据日汇总 / Daily listening roll-up

每天 02:00（Asia/Shanghai）把 `listening_events`（明细埋点）汇总成三张日表：
期级 `episode_daily_stats`、栏目级 `column_daily_stats`、全站汇总 `site_daily_stats`。
同一日期重跑结果完全一致（每天一个事务内先删后插），并支持 `--from/--to` 任意区间回填。

## 1. 交付内容

```
app/
  config.py            环境变量（DATABASE_URL / APP_TIMEZONE / APP_ORG_ID / APP_SITE_ID）
  db.py                engine / session 工厂
  models.py            SQLAlchemy 2.0 模型：明细表 + 三张日表
  types.py             可移植列类型（UTCDateTime、JsonbType）
  metrics.py           指标口径的纯函数实现（分母为 0、四舍五入、reach 判定）
  schema.py            用 metadata 建表（测试与本地冒烟）
  jobs/daily_stats.py  汇总任务 + 命令行入口
fixtures/
  spec.py              夹具的声明式描述（3 期节目、2 个栏目、跨零点会话）
  generate.py          生成 fixtures/listening_events.jsonl
  expected.py          纯手算口径的期望值（不调用任务代码）
  export_expected.py   导出 docs/expected-values.csv
  ledger.py            按听众逐条列出一天的事件，人工核对用
  listening_events.jsonl  20029 条明细事件，7 天
migrations/            Alembic 迁移（0001 建全部表、索引、唯一约束）
tests/                 pytest 用例（AC1 / AC2 / AC3 + 迁移）
docs/metrics-spec.md   指标口径文档（每个指标分子分母与算法）
docs/expected-values.csv  手工推算的期望值快照
logs/pytest-output.txt 完整 pytest 输出；logs/pytest.log 任务命令行的实际输出
```

## 2. 运行环境与依赖预留

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| Python | 3.11 | 使用 `zoneinfo`、`uuid5` |
| PostgreSQL | 16 | 生产目标；迁移按 PG16 编写（uuid / jsonb / timestamptz） |
| pgvector | 0.6 及以上 | 预留：订单后续的相似节目推荐需要向量列，本次交付未使用 |
| SQLAlchemy | 2.0.36 | 模型与查询 |
| psycopg | 3.2.3 | PostgreSQL 驱动 |
| alembic | 1.13.3 | 迁移 |
| pytest | 8.3.4 | 测试 |
| pgserver | 0.1.4 | 测试时启动内嵌 PostgreSQL 16 |

连接串只从环境变量 `DATABASE_URL` 读取，例如：

```
DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:<port>/<database>
```

`APP_ORG_ID` / `APP_SITE_ID` 指定本次汇总写入的租户与站点；单站部署也必须显式设置，
未设置时任务会回退到已有节目所属的范围并打印 WARNING。

`APP_TIMEZONE` 默认 `Asia/Shanghai`，用于切分自然日。

## 3. 建表（迁移）

```
export ALEMBIC_DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:<port>/<database>
alembic upgrade head      # 或 python -m alembic upgrade head
alembic downgrade base    # 回滚，删除全部表
```

迁移创建 6 张表：`podcast_columns`、`podcast_episodes`、`listening_events`、
`episode_daily_stats`、`column_daily_stats`、`site_daily_stats`。三张日表统一带
`id`（uuid 主键）、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、
`deleted_at`，并有唯一约束：`uq_episode_daily_stats_episode_date`、
`uq_column_daily_stats_column_date`、`uq_site_daily_stats_site_date`，用于幂等写入。

## 4. 每日运行

```
# 单日
python -m app.jobs.daily_stats --date 2024-05-01
# 区间回填（含首尾）
python -m app.jobs.daily_stats --from 2024-05-01 --to 2024-05-07
```

每个日期一个独立事务：先删除该日期在三张日表中的旧行，再插入新行。
因此重复执行同一天不会重复计数，也不会影响其他日期。
输出示例（stdout）：

```
2024-05-01 episodes=3 columns=2 sites=1 views=536 plays=21 listeners=20
done dates=1
```

调度：cron 或 systemd timer 每天 01:59 调用一次（Asia/Shanghai），任务内部只处理
被点名的那一天，因此 02:00 之外任何时间补跑都安全。

## 5. 测试

```
python -m pytest -v
```

`tests/conftest.py` 在会话开始时用 `pgserver` 拉起一个内嵌 PostgreSQL 16 实例，
为其创建独立数据库，把连接串注入 `DATABASE_URL`，建表后由子进程真正执行
`python -m app.jobs.daily_stats` 命令行，因此测试覆盖的是最终交付的入口，而不是
被替换掉的内部函数。

| 用例文件 | 对应验收点 |
| --- | --- |
| `tests/test_daily_stats_ac1.py` | AC1：夹具汇总结果与手算期望值逐项相等（含 reach 各档、来源拆解） |
| `tests/test_daily_stats_ac2.py` | AC2：同一天重复执行，行数与各字段值完全一致 |
| `tests/test_daily_stats_ac3.py` | AC3：`--from --to` 七天回填，每天恰好一条全站汇总行 |
| `tests/test_migration.py` | 迁移 upgrade / downgrade 与列类型（jsonb、uuid） |

仅在没有 `pgserver` 的机器上，夹具会退化为 `sqlite+pysqlite:///:memory:`，此时
迁移用例中的 PostgreSQL 专属检查会 skip；这是应急路径，不是验收路径。

## 6. 口径

每个指标的分子、分母、取整与边界条件见 [docs/metrics-spec.md](docs/metrics-spec.md)；
代码中的纯函数（`app/metrics.py`）与文档一一对应。
逐行手工推算的期望值见 [docs/expected-values.csv](docs/expected-values.csv)，
由 `python -m fixtures.export_expected` 从 `fixtures/expected.py` 生成，不手工编辑。

## 7. 复现夹具

```
python -m fixtures.generate      # 重新生成 fixtures/listening_events.jsonl
python -m fixtures.export_expected   # 重新生成 docs/expected-values.csv
python -m fixtures.ledger --date 2024-05-01   # 逐听众打印一天的明细，便于人工核对
```

夹具覆盖的边界情况：同一会话两次 `play_start` 只计 1 次 play；一个听众在两条通道各开
一次会话计 2 次 play、1 个听众；没有 complete 事件但播放到 100% 的听众仍计入 reach，
不计入 completes；跨零点会话的 0 点整块只把时长带入次日，不带入播放与观看。