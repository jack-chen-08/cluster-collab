# 资源图谱存储方案选型对比（关系表 / Apache AGE / 图数据库）

会员空间平台二期的资源图谱存储选型预研产出：三个方案 × 九个维度的对比、可复现实测、推荐结论与迁移步骤草案。

- 主文档：[`docs/selection.md`](docs/selection.md)
- 参考资料：[`docs/references.md`](docs/references.md)
- 迁移草案（8 步）：[`docs/migration.md`](docs/migration.md)
- 实测脚本与原始输出：[`benchmarks/`](benchmarks/)

全部数据为脚本生成的虚构样例，不含任何真实企业或个人信息；文档与代码中不出现客户名称。

## 结论速览

推荐 **方案 A：PostgreSQL 16 关系表（`nodes` / `edges`）+ 递归 CTE + pgvector**。

| 指标（同一份图） | A：关系表 + CTE | B：Apache AGE | C：Neo4j Community |
| --- | --- | --- | --- |
| 两跳（small / scale，ms） | 0.115 / 0.206 | 未能安装，无数据 | 11.971 / 7.109 |
| 三跳（small / scale，ms） | 0.150 / 0.147 | 未能安装，无数据 | 18.574 / 7.088 |
| 新增组件 | 0 | 1 个扩展 + 实例重启 | 1 套数据库集群 / JVM |
| 许可证 | PostgreSQL License | Apache-2.0 | GPL-3.0（Community） |

方案 A 的所有耗时均为服务端 `EXPLAIN (ANALYZE)` 的 Execution Time；方案 C 为同进程嵌入式引擎的端到端耗时。

## 目录结构

```text
.
├── docs/
│   ├── selection.md        # 主文档：3×9 对比、逐维度说明、推荐与边界
│   ├── references.md       # 参考资料清单（访问日期 2026-12-10）
│   └── migration.md        # 迁移步骤草案（8 步 + 回滚策略）
└── benchmarks/
    ├── bench_pg.py         # 方案 A：建表、灌数、五条查询、EXPLAIN、计时、CSV 导出
    ├── sql/
    │   ├── schema_a.sql    # nodes / edges / 索引 / HNSW
    │   └── queries_a.sql   # Q1 两跳、Q2 三跳、Q3 递归 CTE、Q4 向量+两跳、Q5 路径样例
    ├── data/               # small 规模的节点/边 CSV（供方案 C 复用同一份数据）
    ├── age/
    │   ├── attempt_age.py  # 方案 B：扩展可用性探测（失败输出即证据）
    │   └── install_notes.md
    ├── neo4j/              # 方案 C：Maven + 嵌入式 Community 引擎
    │   ├── pom.xml
    │   └── src/main/java/GraphBench.java
    └── raw/                # 原始输出（见下表）
```

## 运行环境

| 项 | 版本 |
| --- | --- |
| PostgreSQL | 16.16（实测 `select version()`） |
| pgvector | 0.8.7（实测 `pg_extension.extversion`） |
| Python | 3.11.9 + psycopg 3.3.9 |
| JDK | Temurin 17.0.20（Neo4j 5.20 支持 Java 17；5.26 LTS 起需 Java 21） |
| Maven | 3.9.11 |

数据库连接全部通过环境变量注入，仓库里没有任何主机、端口、口令：

```bash
export PG_HOST=<PG_HOST>
export PG_PORT=<PG_PORT>
export PG_USER=<PG_USER>
export PG_PASSWORD=<PG_PASSWORD>
export PG_DB=<PG_DB>
```

## 复现步骤

### 方案 A：PostgreSQL + 递归 CTE + pgvector

```bash
cd benchmarks
python bench_pg.py --sizes small,scale --repeat 15 --export-csv data
```

预期输出（节选）：

```text
server: PostgreSQL 16.16
pgvector: 0.8.7
## dataset=small nodes=240 edges=1514 build+load=0.4s
Q1 2-hop supply/demand     rows=10    client_median=  30.913 ms  server_exec=   0.115 ms
Q2 3-hop supplier/resource rows=10    client_median=  31.616 ms  server_exec=   0.150 ms
Q3 recursive CTE depth3    rows=3     client_median=  30.136 ms  server_exec=   0.921 ms
Q4 pgvector + 2-hop        rows=5     client_median=  30.579 ms  server_exec=   0.130 ms
## dataset=scale nodes=12200 edges=101994 build+load=6.4s
```

脚本会重建 `graph_sel` schema（`nodes`、`edges` 两张表，四个 B-tree 索引与一个 HNSW 向量索引），并写出 `raw/pg_bench.txt`、`raw/pg_bench.json`、`raw/explain_small.txt`。

### 方案 B：Apache AGE 可用性探测

```bash
cd benchmarks/age
python attempt_age.py
```

预期输出（本环境）：`CREATE EXTENSION age` 返回 `SQLSTATE 0A000: extension "age" is not available`，`LOAD 'age'` 返回 `58P01`。原因与所需前置条件见 [`benchmarks/age/install_notes.md`](benchmarks/age/install_notes.md)。

### 方案 C：Neo4j Community 嵌入式

```bash
cd benchmarks/neo4j
mvn -B -q -DskipTests package
mvn -B -q dependency:build-classpath -Dmdep.outputFile=cp.txt
java -Xmx2g -cp "target/classes;$(cat cp.txt)" GraphBench run/db_small ../data/nodes_small.csv ../data/edges_small.csv <seed-id> 15
```

`<seed-id>` 取 `raw/pg_bench.json` 中 `runs.small.seed_enterprise`，保证三个方案从同一个节点出发。

预期输出（节选）：

```text
neo4j edition: community (embedded engine)
imported nodes=240 edges=1514 in 4.6s
Q1 2-hop supply/demand     rows=10   median=  11.971 ms  min=7.765 max=38.791
Q2 3-hop supplier/resource rows=10   median=  18.574 ms  min=14.299 max=64.816
```

## 原始输出清单

| 文件 | 说明 |
| --- | --- |
| `benchmarks/raw/pg_bench.txt` | 方案 A 两档规模的逐条结果与耗时 |
| `benchmarks/raw/pg_bench.json` | 同上结构化版本，含种子企业 id 与深度扫描 |
| `benchmarks/raw/explain_small.txt` | 四条查询的 `EXPLAIN (ANALYZE, BUFFERS)` 计划 |
| `benchmarks/raw/age_attempt.txt` | 方案 B 探测输出（含失败 SQLSTATE） |
| `benchmarks/raw/neo4j_small_console.txt` | 方案 C small 规模输出 |
| `benchmarks/raw/neo4j_scale_console.txt` | 方案 C scale 规模输出 |

## 已知边界

1. 方案 B 在目标实例上无法安装（无扩展二进制、无主机重启权限），因此**没有** openCypher 的本地方言实测；报告中 B 的查询能力引用官方文档。
2. 方案 C 使用 Neo4j Community 嵌入式引擎（官方发行包在本网络被 CDN 拒绝，容器运行时不可用）；Bolt/HTTP 服务层与 `neo4j-admin` 备份命令未参与测试。
3. NebulaGraph 未实测（无 Windows 二进制、容器不可用），仅做许可证与部署形态的文档比对。
4. 所有耗时均为单实例、无并发压力下的中位数；未做并发压测。

## 许可证

本仓库的文档与脚本用于选型评估，可自由参考。文中涉及的第三方组件按其各自许可证分发：PostgreSQL 与 pgvector 为 PostgreSQL License，Apache AGE 为 Apache-2.0，Neo4j Community 为 GPL-3.0，NebulaGraph 为 Apache-2.0。
