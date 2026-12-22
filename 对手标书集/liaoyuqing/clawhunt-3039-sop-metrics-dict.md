# 会员空间平台 · SOP 执行数据指标口径与数据字典

本仓库交付 ClawHunt 工单 S6-SOPR-001 的**指标口径定义 + 可执行 SQL + 虚构样例数据 + 手算核对表**。
全部数据为虚构样例（三家虚构会所、四个虚构 SOP 模板、二十个虚构实例），不含任何真实企业或个人信息。

- 统计周期：2025-03-03 00:00 至 2025-03-17 00:00（Asia/Shanghai，左闭右开）
- 统计时点 as_of：2025-03-17 00:00（Asia/Shanghai）
- 落库时间统一 UTC 文本；业务展示时区 Asia/Shanghai（UTC+8）

## 快速开始

```bash
python scripts/build_sample_data.py      # 1. 生成 canonical 虚构样例 CSV
python scripts/to_workbench.py           # 2. 转换成工作台物理结构样例（参考实现）
python scripts/build_db.py               # 3. 装出 build/canonical.db 与 build/workbench.db
python scripts/verify_metrics.py         # 4. 三路核对（canonical SQL / 工作台映射 SQL / 独立 Python 复算）
python scripts/check_pg_sql.py           # 5. PostgreSQL 版 SQL 语法校验（需要 pglast）
python -m pytest -q                      # 6. 测试套件
```

第 4 步同时把明细账写到 `docs/checks/`：`metrics-results.csv`、`metrics-by-dimension.csv`、
`detail-instances.csv`、`detail-steps.csv`、`expected-vs-actual.csv`、`verify-metrics.log`。

### PostgreSQL 16 实测（需要可用的 PostgreSQL 16 实例）

连接串只经环境变量 `PG16_DSN` 临时注入，不写入仓库或日志：

```bash
pip install -r requirements-pg.txt
export PG16_DSN="postgresql://<user>:<password>@<host>:<port>/<database>"
python scripts/verify_metrics_pg.py
```

脚本只在专用 schema（默认 `r3039_metrics_verify`）中执行 `sql/canonical/schema.postgres.sql`，以
`COPY ... FROM STDIN WITH (FORMAT csv, HEADER true)` 导入 `data/canonical/` 五份 CSV，再用 SQLAlchemy
`text()` 命名绑定运行 7 份指标 SQL 与 2 份维度 SQL，逐值比对 `data/expected/metrics_expected.csv`，
结束后自动 `DROP SCHEMA ... CASCADE`。原始输出见 `docs/checks/pg16-verify.log`：PostgreSQL 16.16、
导入 105 行、7 指标 7/7、手算表 21/21、全量维度与 SQLite 基线 157/157、退出码 0。

## 指标结果（样例数据，实跑输出）

| 指标 | 分子 | 分母 | 结果 | 单位 |
| --- | ---: | ---: | ---: | --- |
| M01 实例完成率 | 11 | 15 | 73.3333 | % |
| M02 实例超时率 | 6 | 14 | 42.8571 | % |
| M03 步骤超时率 | 3 | 42 | 7.1429 | % |
| M04 步骤跳过率 | 4 | 50 | 8.0 | % |
| M05 实例平均耗时 | 919.5 | 11 | 83.5909 | 小时 |
| M06 实例耗时 P50 | 位次 6 | 11 | 81.0 | 小时 |
| M07 实例耗时 P90 | 位次 10 | 11 | 103.0 | 小时 |

## 目录结构

```text
├─ data/
│  ├─ canonical/             canonical 口径四表 + 会所维表的虚构样例 CSV
│  ├─ workbench/             工作台物理结构样例 CSV（参考实现）
│  └─ expected/              手算核对表（21 行：7 指标 × 3 样例）
├─ sql/
│  ├─ canonical/             canonical 权威 DDL（SQLite 可执行版 + PostgreSQL 16 版）
│  ├─ workbench/             工作台物理 DDL + 映射回 canonical 名称的兼容视图
│  ├─ metrics/sqlite|postgres 7 个指标的分子分母 SQL
│  └─ dimensions/            维度展开 SQL（实例级 / 步骤级各一份）
├─ scripts/
│  ├─ build_sample_data.py   生成虚构样例（含边界用例）
│  ├─ to_workbench.py        canonical → 工作台物理结构
│  ├─ build_db.py            装载两个 SQLite 库
│  ├─ verify_metrics.py      三路核对 + 明细账导出
│  ├─ check_pg_sql.py        PostgreSQL 版 SQL 静态语法校验
│  └─ verify_metrics_pg.py   PostgreSQL 16 真实建表 / 导入 / 复算 / 逐值比对
├─ tests/                    pytest 套件（口径、维度、映射、边界、卫生）
└─ docs/
   ├─ metric-dictionary.md   指标字典（主交付物）
   ├─ source-object-mapping.md 来源对象 ↔ 工作台字段映射与差异清单
   ├─ boundary-rules.md      6 条边界规则及实证
   ├─ requirement-trace.md   需求条目 → 产物 → 证据
   ├─ test-report.md         实跑命令、输出摘要与退出码
   └─ checks/                核对产物（CSV / 日志）
```

## 设计要点

1. **口径与物理结构解耦**：指标 SQL 只面向 canonical 逻辑模型（`sop_template` / `sop_template_version` /
   `sop_instance` / `sop_step_run`）。工作台侧的物理结构（`sop_flow_def` / `sop_flow_def_ver` /
   `sop_exec` / `sop_exec_step` + `sys_site`）按依赖工单 S3-SOP 的落库约定建模为参考实现，通过兼容视图 `sql/workbench/views_canonical.sqlite.sql` 与
   `sql/workbench/views_canonical.postgres.sql` 映射，同一套 SQL 两个库结果必须逐位一致。
2. **三路核对**：SQLite 直查、工作台映射库直查、独立 Python 复算三路比对，并与手算核对表比对；
   任何不一致退出码为 1，杜绝只跑通不核对。
3. **分位采用最近秩法**：SQLite 版用位次公式 `k = (q 分子 × n + q 分母 - 1) / q 分母`（整数除法），
   PostgreSQL 版用 `percentile_disc`，两者语义等价，避免 `percentile_cont` 的插值偏差。
4. **边界规则前置**：软删除、暂停、跨周期、无到期时间、重做取末次、取消实例六条规则写进口径本身，
   并在样例数据中各自埋了可辨识的用例（见 `docs/boundary-rules.md`）。

## 对接点（依赖工单 S3-SOP）

本单依赖 SOP 引擎与工作台（S3-SOP）。为不阻塞交付，工作台侧按该模块的常见落库方式建模为参考实现：

1. 物理表名为 `sop_flow_def` / `sop_flow_def_ver` / `sop_exec` / `sop_exec_step` / `sys_site`，状态用整型码（`def_state`、`exec_state`、`step_state`），删除用 `del_flag` 标记位，重做用 `retry_seq` 序号，时间为会所本地时间。
2. 该参考实现的 DDL 与数据在 `sql/workbench/`、`data/workbench/`，只用于证明映射与口径等价，不代表真实库结构。
3. 对接真实工作台时按 `docs/source-object-mapping.md` 的字段级映射逐项核对：表名、主键、状态码字典、删除标记、重做序号、时区口径六处是最可能不一致的地方；差异只需改兼容视图，指标 SQL 不用动。

## 已知限制

- PostgreSQL 16 实测已覆盖 canonical 五表、样例 CSV 导入、7 份指标 SQL 与 2 份维度 SQL（16.16 上
  7/7、21/21、157/157 一致，见 `docs/checks/pg16-verify.log`）；工作台物理结构及兼容视图的 PG 版
  仍只做语法校验（其为参考实现，不连真实 S3-SOP 库），未在 PG 上执行；执行计划与大数据量性能未压测。
- 三家样例会所同为 UTC+8，视图按 `Asia/Shanghai` 单一时区换算；多时区会所需把时区放进会所维表后重写视图。
- 工作台缺少应执行步骤计划表，口径只覆盖已落库的步骤记录；计划未落库的步骤无法进入分母。
- 指标仅覆盖执行过程与耗时，不含会员经营结果类指标（成交、复购），也不含向量检索场景。

## 数据声明

样例数据为本仓库虚构生成，可直接复现；不得当作真实业务数据引用。
