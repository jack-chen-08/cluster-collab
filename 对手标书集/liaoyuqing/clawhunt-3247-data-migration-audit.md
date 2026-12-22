# 历史数据迁移抽样核对工具（活动与互动记录）

本仓库是 ClawHunt 工单 3247 的返修版（v2）交付物：对完全虚构的源数据做一次**真实写入 PostgreSQL 16** 的活动/互动迁移，再从迁移后表固定种子抽样 30 场活动、100 条互动逐条核对，并从库内互动独立重算健康分（含历史/不含历史）。全部数据均为程序生成的虚构数据，不含任何真实企业或个人身份信息。

返修要点（v2）：

- **核对对象是 PostgreSQL 16 实表**：Alembic 建 `activities`、`interactions`（含 `id UUID`、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at` 等统一字段）、`health_scores` 以及原始暂存表 `src_activities`、`src_interactions`。
- **导入桩真实映射**：`scripts/import_stub.py` 把源 JSON 暂存到 PG，再在映射/清洗/时间转换过程中触发故障分支并 INSERT 目标表；仓库中**没有任何迁移后 JSON 快照**，`data/source` 只有迁移前虚构源文件。
- **核对脚本直接查库**：从 PG 暂存表按固定种子抽样，直接查询目标表比对，并从 PG `interactions` 独立重算含/不含历史健康分；不再由生成器预先算好结果。
- **原因分类**：每条问题都有 `cause_category` 与 `cause_detail`，报告第四节汇总各原因条数。

## 一、依赖与运行环境

| 项 | 说明 |
| --- | --- |
| 运行时 | Python 3.11+（已在 3.11.9 验证） |
| 数据库 | PostgreSQL 16（已在 16.16 实测；使用独立 schema，不建/删库） |
| 运行时依赖 | SQLAlchemy 2.0+、alembic 1.13+、psycopg 3.1+（含 PostgreSQL 驱动） |
| 测试依赖 | pytest（已在 9.2.0 验证） |

安装：`python -m pip install -r requirements.txt`。

连接只从环境变量读取，**不要**把真实连接串写入仓库、日志或正文：

- `PG16_URL`：SQLAlchemy PostgreSQL URL（含账号口令的本地变量，只在当前进程使用）。
- `PG16_SCHEMA`：迁移和核对专用 schema 名（仅小写字母/数字/下划线）；测试另用 `PG16_TEST_SCHEMA`。
- 口令/连接串/端口不进入代码、日志、证据或交付正文。

## 二、目录结构

```text
repo/
  alembic.ini                    # Alembic 配置（不存连接串）
  alembic/                       # env.py（读环境变量）+ versions/0001_initial_schema.py
  src/main.py                    # 核对入口：python src/main.py --out-dir docs/evidence
  src/migration_audit/
    db.py                        # 环境变量连接、专用 schema、版本查询
    ids.py / faults.py           # 稳定 UUID5 与导入故障分支目录（DRILL / CLEAN）
    models.py                    # 5 张表的 SQLAlchemy 2 模型
    importer.py                  # S2-IMP 导入桩：暂存→映射→目标表→重算健康分
    repository.py                # 核对只读 SQL：抽样源、目标表、从 PG 重算健康分
    config.py / loader.py / sampling.py / diff.py
    activity_audit.py / interaction_audit.py / healthscore_audit.py
    healthscore_stub.py          # 健康分计算桩（含/不含历史口径）
    issues.py / report.py / pipeline.py / cli.py
  scripts/generate_fixtures.py   # 只生成虚构源数据 data/source（42 活动/156 互动）
  scripts/import_stub.py         # 导入桩 CLI（默认 drill，可 --mode clean 反向对照）
  scripts/emit_evidence_log.py   # 生成固定字段 ac-states.log
  data/source/                   # 只有 activities_source.json / interactions_source.json
  tests/                         # 48 个用例（含 4 个真实 PG16 集成用例）
  docs/evidence/                 # 逐条 CSV、报告、JSON、原始运行日志
```

## 三、运行与测试（真实 PG16）

以下命令在仓库根目录执行；先按上表设置当前 shell 的 `PG16_URL` / `PG16_SCHEMA`。

```text
python scripts/generate_fixtures.py                 # 仅重建虚构源 JSON（同种子内容不变）
python -m alembic -c alembic.ini upgrade head       # 在专用 schema 建 5 张表
python scripts/import_stub.py                       # 导入桩：暂存→映射→写目标表→重算健康分
python src/main.py --out-dir docs/evidence           # 核对脚本直接查询 PG16 并写证据
```

实测关键输出（原始日志见 `docs/evidence/migration.log`、`import.log`、`audit_run.log`）：

```text
数据库：PostgreSQL 16.16
schema：r3247_audit_delivery；库内行数：src_activities=42，src_interactions=156，activities=41，interactions=155，health_scores=100
活动：抽样 30，一致 25，差异 4，缺失 1
互动：抽样 100，一致 94，差异 5，缺失 1
健康分：受检企业 83，确认使用历史互动 70
问题清单：共 24 条 (P1=18, P2=5, P3=1)
原因分类：清洗改写=2，整条漏导=2，健康分重算未取历史=13，映射规则错误=5，时间转换=2
```

测试（需设置 `PG16_TEST_SCHEMA`，测试会在该独立 schema 中 Alembic 建表、导入、核对并在 teardown 回退/删除该 schema）：

```text
python -X utf8 -m pytest -v --color=no --no-header -p no:randomly
```

实测 `48 passed`，退出码 0；其中 4 个 PG16 集成用例真实建表、导入、查库。未设置 `PG16_URL` 时这 4 个用例明确 skipped，其余纯函数/静态用例仍运行。反向对照：`python scripts/import_stub.py --mode clean` 使用同一导入桩关闭故障分支，同一套核对得到 `42/156/100` 落库、问题 0 条（`clean_run.log`）。

## 四、迁移与核对口径

- **迁移对象（Alembic `0001_pg16_initial`）**：
  - `src_activities` / `src_interactions`：原始源字段的 PG 暂存表（源时间/主键字符串原样暂存，供固定种子抽样与源值对照）。
  - `activities` / `interactions`：统一业务表，包含 `id UUID` 主键、`org_id UUID`、`site_id UUID`、`created_at/updated_at/deleted_at timestamptz`、`created_by UUID`，以及活动业务列 `activity_type/start_time/registered_count/checked_in_count`、互动业务列 `company_name/contact_name/interaction_type/occurred_at/recorder/recorder_name`。UUID 由源业务键稳定 uuid5 生成，同一源行重跑幂等。
  - `health_scores`：每个企业一行，只落迁移后的健康分 `score_migrated`（不预存重算列）。
- **导入桩（S2-IMP 接口桩）**：`import_source_dir(engine, source_dir, plan=DRILL_PLAN)`。`DRILL_PLAN` 是虚构演练故障目录，只在映射函数内执行：预筛漏行（ACT-0007/INT-0007）、计数/枚举/记录人映射错误、清洗改写、时间转换叠加偏移，以及部分企业健康分重算误走不含历史分支。目标表的值全部在 INSERT 时产生，**不存在先写迁移后 JSON 或事后 UPDATE 改值**；`CLEAN_PLAN` 关闭全部故障分支用于反向对照。
- **抽样**：从 PG `src_activities` / `src_interactions` 按主键排序后以固定种子 `20241213` 抽 30 / 100 条，与旧版一致。抽样源是暂存表，不读 data JSON 快照进入核对。
- **活动核对字段**：报名数、签到数、签到≤报名一致性、活动类型（允许别名口径）、活动时间（容差 30 分钟）。互动核对字段：企业、联系人、互动类型、时间（容差 30 分钟）、记录人。
- **健康分**：`compute_health_score(interactions, include_history) = clamp(60.0 + Σ weight(type), 0, 100)`（桩口径未改）。核对时用 PG `interactions` 的迁移后互动按企业分组，分别独立重算含历史/不含历史分，并只与库内 `health_scores.score_migrated` 比较；与含历史重算差 ≤0.01 为确认使用，>0.01 或含/不含历史无差为疑似。受检 83 家，确认 70，疑似 13（样本内企业），问题清单计 13 条 P1。
- **分级**：P1 阻断（数据错误/整条缺失/健康分未用历史），P2 严重（字段偏差、超容差时间漂移、逻辑疑点），P3 提示（容差内时间偏差）。
- **原因分类**：每条问题除类别/字段/值/现象外，还标 `cause_category` 与 `cause_detail`；`summarize_issues` 返回 `by_cause`。

| 原因类别 | 条数 | 覆盖问题 |
| --- | ---: | --- |
| 整条漏导 | 2 | ACT-0007、INT-0007（导入前预筛整条跳过，未 INSERT） |
| 映射规则错误 | 5 | ACT-0003 报名、ACT-0011 签到、ACT-0015 活动类型、INT-0010 互动类型、INT-0030 记录人 |
| 清洗改写 | 2 | INT-0002 企业名、INT-0006 联系人（清洗规则改写原值） |
| 时间转换 | 2 | ACT-0022 偏移 12 分钟、INT-0018 偏移 180 分钟（导入转换多叠加偏移） |
| 健康分重算未取历史 | 13 | ORG-0003/0010/0017/0024/0031/0038/0045/0059/0066/0073/0080/0087/0094 |
| **合计** | **24** | P1=18、P2=5、P3=1 |

## 五、证据文件（docs/evidence）

| 文件 | 内容 |
| --- | --- |
| `activities_check.csv` | 30 场抽样活动逐条核对（源值/迁移值/状态/最高级别） |
| `interactions_check.csv` | 100 条抽样互动逐条核对 |
| `audit_report.md` | 四节核对报告；第四节每条问题含**原因类别**、原因说明，并汇总原因条数 |
| `audit_result.json` | 完整机读结果（issues 含 `cause_category` / `cause_detail`，summary 含 `by_cause`） |
| `migration.log` | Alembic downgrade base → upgrade head 在 PG16 的原始输出（exit 0） |
| `import.log` | 导入桩 drill 在 PG16 的真实输出：源 42/156，目标 41/155，健康分 100（exit 0） |
| `audit_run.log` / `run_audit.log` | 核对脚本直接查 PG16 的原始输出（exit 0） |
| `pytest.log` | 真实 PG16 集成测试原始输出：48 passed（exit 0） |
| `clean_run.log` | 独立 clean schema：同一迁移/导入/核对在干净映射分支下问题 0 条（exit 0） |
| `ac-states.log` | 固定字段机读证据（需求点/检查项/期望值/实测值/证据文件），含返修 1/2 行 |

## 六、已知边界

- 本单是核对工具交付，不是生产迁移服务：S2-IMP 导入与健康分计算均按订单允许使用接口桩；企业/联系人/活动/互动均为固定种子虚构数据。
- 故障目录 `DRILL_PLAN` 是演练用虚构缺陷，不代表真实生产故障；反向对照 `--mode clean` 证明核对不是恒绿。
- 抽样问题按约定只列抽样命中的记录；ACT-0019（+2h）、INT-0025（+8m）不在 30/100 样本内但确实由导入映射写入目标表，故目标表 41/155 行与库内差异一致，不进入抽样问题清单。
- 运行证据来自 PostgreSQL 16.16；连接口令/端口不入库；交付证据日志中的 schema 为本单专用临时 schema，交付后已清理，不保留数据库数据。
