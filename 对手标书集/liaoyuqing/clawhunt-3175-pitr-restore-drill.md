# 会员空间平台 · 时间点恢复演练工具包（PITR Restore Drill Kit）

把生产数据库按任意时间点恢复到一个**新的临时实例**，然后逐表比对恢复结果与
演练前快照，输出 PASS / FAIL 报告。原实例永远不会被覆盖。

```bash
bash ops/restore/pitr_restore.sh --env test \
    --target-time 2026-12-11T13:33:17+08:00 \
    --new-instance-name drill-20261211
python ops/restore/verify_restore.py --snapshot var/drill/snapshot.json --instance drill-20261211
bash ops/restore/delete_instance.sh --instance drill-20261211
```

最小的零前置验证（不需要 PostgreSQL、不需要云账号、不需要任何已有状态，
只依赖 Python 标准库；`tables.yml` 可选）：

```bash
cd <仓库根目录>
python examples/quickstart.py
# QUICKSTART source_rows=8 snapshot_ok=1 verdict_pass=PASS verdict_fail=FAIL failed_table=audit_events cleanup=1
# QUICKSTART_EXIT=0
```

它只 import 仓库自带的 `ops/restore/rlib`（脚本自己把 `ops/restore` 插到 `sys.path`），
所以从仓库根执行即可：不需要 `PYTHONPATH=.`，不需要 `pip install`，也不需要先建 `var/`。

另有一个**不启动 PostgreSQL 的编排层自检**，同样只依赖 Python 标准库（秒级）：

```bash
python ops/restore/offline_pitr_selftest.py
# OFFLINE_PITR_SELFTEST: PASS
# ASSERT_COUNT: 35  ASSERT_PASSED: 35  ASSERT_FAILED: 0
```

`scripts/` 下保留了同名薄封装（`runpy` 转调 `ops/restore/` 里的实现），旧命令仍可用。

`source_rows=8` 表示 8 张表都建表并写入，`TABLES_CHECKED` 也恒为 8（**不是 4 表**；
若看到 4 说明没有加载表清单，不是本工具行为）：有 `ops/restore/tables.yml` 时优先用它，
没有时用 `rlib/tables.py` 内置的同一份 8 表清单，不读外部文件、不需要 PyYAML。quickstart
与 PG 原生演练共用同一套校验口径。

清理是确定性的，不是碰运气：所有 SQLite 句柄显式关闭，临时目录由
`rlib/fsutil.py` 的 `remove_tree` 删除（Windows 上文件仍被占用时重试），
`cleanup=1` 表示两个临时实例和临时目录都已清空。连跑 10 次的实测结果见
`docs/evidence/quickstart-repeat.log`。

完整的季度演练步骤见 [docs/restore-drill.md](docs/restore-drill.md)，
最近一次演练记录见 [docs/evidence/drill-record.md](docs/evidence/drill-record.md)。

## 目录结构

```text
ops/restore/
  pitr_restore.sh        # 入口：恢复到新临时实例（--env / --target-time / --new-instance-name）
  verify_restore.py     # 一致性校验：行数 / max(updated_at) / 前 1000 行哈希；默认只读会话（--allow-write 才允许写）
  logical_restore.sh    # 入口：下载并解密逻辑 dump，恢复到临时库
  delete_instance.sh    # 入口：删除临时实例
  snapshot_source.py    # 演练前拍源实例快照
  whitelist_check.py    # 断言白名单只含堡垒机网段
  drill_break.py        # 演练用：从快照期望删 1 行（不动只读实例），验证 FAIL 路径
  make_demo_data.py     # 生成虚构数据集 / 基础备份 / 变更日志 / 源实例
  tables.yml            # 参与比对的目标表与主键、时间列、哈希行数
  rlib/                 # 全部逻辑（provider 层、回放、快照、报告、加密、文件清理）
docs/
  restore-drill.md      # 演练手册（每季度一次）
  evidence/             # 最近一次演练的全部日志与报告
examples/quickstart.py  # 零前置最小样例（临时目录自建库，独立入口）
scripts/run_evidence.py # 一键复跑整场演练并重建证据
scripts/preflight_pg.py         # PG16 六二进制/版本/env 预检，缺失非 0
ops/restore/pg_native_drill.py     # AC1 一键原生演练（建源→备份→漂移→恢复→校验→删源；scripts/ 同名薄封装转调）
ops/restore/rlib/aliyun_rds.py      # 阿里云 RDS 2014-08-15 RPC 客户端：SignatureVersion 1.0 HMAC-SHA1
ops/restore/rlib/providers/cloud_rds.py # 默认 cloud 控制面：Clone→回读白名单→Delete
ops/restore/rlib/oss_backups.py     # OSS ListObjects/GetObject，OSS1-HMAC-SHA1 签名
ops/restore/rlib/providers/cloud_stub.py # 仅 --allow-simulated 的离线 JSON 桩
scripts/r33_logical_oss_pg16_evidence.py # 本地真实 PG16 + 环回 OSS 签名桩的证据脚本
ops/restore/offline_pitr_selftest.py # 秒级编排层自检（无 PG/Docker，非物理回放证据；scripts/ 同名薄封装转调）
ops/restore/offline_cloud_cli.py   # 离线演示：--allow-simulated + underlying=sqlite，创建→PASS→FAIL→删除
docs/docker/pg16-drill/Dockerfile # PG16 容器（镜像 digest 固定）
scripts/pg16_in_docker.sh      # 容器内真实 PG16 演练（Docker 一键复跑 AC1）
scripts/mock_cloud_api.py      # 历史 AC3 HTTP 接口桩演示（不是默认 cloud 后端，不触云）
scripts/cloud_api_demo.py      # 创建→回读 SG→断言→删除，可拍 73 截图
scripts/capture_whitelist.py    # headless 浏览器把真实白名单与真实校验输出拍成 PNG
scripts/capture_live_whitelist.py # 读 pitr_restore --bastion-cidr 写入的 pg_hba，起真实 PG16 实例拍 78 号取证
scripts/check_dump_container.py # 解封 RSTOR4 信封，确认内层是 pg_dump -Fc 并跑 pg_restore --list
scripts/check_key_file.py       # 验证口令文件仅属主可读、放宽权限后会被拒绝
scripts/security_selfcheck.py   # 密钥/实例隔离、gitignore、0700/0600 与 cleanup 自检
scripts/check_security_group.py # 云安全组导出对 whitelist 的 PASS/DRIFT 校验
tests/                  # pytest 用例
```

## 后端、真实控制面与数据面

**默认 `cloud` 是真实阿里云 RDS 控制面**（`ops/restore/rlib/providers/cloud_rds.py` + `aliyun_rds.py`）。
它使用阿里云 RDS OpenAPI 2014-08-15（RPC，`SignatureVersion=1.0`、`HMAC-SHA1`、`Format=JSON`），
请求按官方 RPC 规则签名；`--cloud-endpoint`（或 `RESTORE_CLOUD_ENDPOINT`）决定实际请求的
协议、主机与端口，默认 `https://rds.aliyuncs.com`，Region 默认 `cn-chengdu`。调用顺序：

1. `CloneDBInstance`：以 `--base-id`（或 `RESTORE_CLOUD_SOURCE_DB_INSTANCE_ID`）的源实例、
   UTC ISO8601 `RestoreTime`、`PayType=Postpaid` 按时间点恢复成**新的托管临时实例**；
   返回的 `DBInstanceId` 才用于后续步骤。`RESTORE_CLOUD_DB_INSTANCE_CLASS` 等可选参数见环境变量。
2. `DescribeDBInstances` 轮询新实例直到 `DBInstanceStatus=Running`，取 `ConnectionString`/`Port`；
   再调用 `DescribeDBInstanceIPArrayList` 作白名单回读。
3. `ModifySecurityIps`：`DBInstanceIPArrayName=Default`、`ModifyMode=Cover`、`SecurityIps` 只填
   校验过的堡垒机 CIDR（`--bastion-cidr`，多个用逗号）。回读后 Default 必须与该集合完全相等，
   其余非 hidden IP 组必须为空；超集、缺组均 fail-closed，退出码 5。
4. 任一步失败、白名单不合格或本地收尾失败都调用 `DeleteDBInstance` 清理新实例；
   `delete_instance.sh` 也调用它。若清理调用本身失败，保留含云端实例 ID 的记录供重试，
   不把失败写成成功。RDS/OSS 的错误码（如 `InvalidAccountStatus.NotEnoughBalance`）原样带出。

AK/SK 只从进程环境读取：`ALIBABA_CLOUD_ACCESS_KEY_ID` / `ALIBABA_CLOUD_ACCESS_KEY_SECRET`
（或 `ALIYUN_ACCESS_KEY_ID` / `ALIYUN_ACCESS_KEY_SECRET`；可选 STS 安全令牌），不写仓库、
状态文件或日志。真实 RDS 不创建本地 data 目录；`verify_restore.py --backend cloud` 连接
`DescribeDBInstances` 回读的地址，需要另配 `RESTORE_CLOUD_DB_PASSWORD` 等数据库凭据。

| 后端 | 用途 | 临时实例是什么 |
| --- | --- | --- |
| `cloud`（默认） | 真实 RDS 控制面；`CloneDBInstance` 恢复托管新实例并回读其白名单 | 云端新实例，API 返回 endpoint；本工具只写最小状态/记录 |
| `local` / `postgres` | 不上云控制面，在本机 PG16 上物理 WAL 恢复 | 新 data 目录 + 新端口，`pg_basebackup` 副本 + 归档 WAL 回放 |
| `sqlite` | 直接 `--backend sqlite` 的离线 demo | `var/restore/instances/<name>/instance.db` |

选择方式：默认 `cloud`；`--backend local`（或 `postgres`）走本机 PG16；`--backend sqlite` 只做离线 demo，
也可用 `RESTORE_BACKEND`。**只有显式 `--allow-simulated`（或 `RESTORE_ALLOW_SIMULATED=1`）**
才选 `cloud_stub.py`：它只在本地写带 `simulated:true` 的 JSON，不发任何云 API 请求；此时
`RESTORE_CLOUD_UNDERLYING=postgres` 挂本地 PG16 数据面，`=sqlite` 挂 SQLite 数据面。
这些是标注清楚的离线演示，绝不是云上结果。

**恢复机制（照实写）**：本地 `postgres` 走原生物理 PITR——`pg_basebackup -X stream` 拍源集群，
副本放进新 data 目录，写 `restore_command`（由 `RESTORE_PG_ARCHIVE_DIR` 取归档 WAL）、
`recovery_target_time`、`recovery_target_action = pause` 后在新端口启动；回放后停在 archive recovery
（`pg_is_in_recovery()=t`），再做一致性校验，源集群只读。实现见 `rlib/providers/local_pg.py` 的
`_provision()` 与 `rlib/pgcluster.py`。托管 `cloud` 的恢复由 RDS 自己执行 `CloneDBInstance`，
不在本机生成 PostgreSQL data 目录，也不声称本工具实现了 RDS 的 WAL 恢复。

`sqlite` 后端没有 WAL，用「基础备份 + 变更日志回放」（`rlib/replay.py` 的 `materialize()`），
只用于无 PostgreSQL 环境的离线复跑。删除本地临时库时先看服务器版本：13 及以上用
`DROP DATABASE ... WITH (FORCE)`，更老的先 `pg_terminate_backend` 再普通 `DROP`
（10.x 没有 `WITH (FORCE)`）。

## WAL 级 PITR 与托管恢复的边界

本地 `postgres` 后端已实跑物理 WAL 恢复：`Provider.supports_wal_recovery()` 返回 `True`，
`manifest_kind()` 为 `pg_basebackup`，`_provision()` 复制基础备份、写 `restore_command`/
`recovery_target_time`、等待 pause，实例物理只读。实现见 `rlib/providers/local_pg.py`。

真实 `cloud` 后端走 `CloudRdsProvider.create()`：调用 RDS `CloneDBInstance(RestoreTime)`，
记录 `recovery_mechanism` 为托管按时间点恢复，返回 RDS 回读的 endpoint；不会启动本地 PG16，
也不会把托管恢复描述成 kit 自己做了 WAL 回放。它继承的 `supports_wal_recovery()` 为 `False`。
`delete_instance.sh --backend cloud` 调 `DeleteDBInstance`。

`scripts/cloud_sg_check.py` 只做本地一致性检查：读取记录里的 `response.security_group` 与
`whitelist.json` 中的同名字段并逐字比较；AWS 形状导出只是兼容旧报告的本地格式，
**不是 AWS 调用，也不是阿里云 RDS 安全组对象**。RDS 的堡垒机白名单权威来源是
`DescribeDBInstanceIPArrayList` 的 IP 数组回读（`security_group_source` 已注明）。

本地已验证：`ops/restore/pg_native_drill.py` 用 PG16 的 `pg_basebackup` + 归档 WAL +
`recovery_target_time` 跑通整条链（见 `docs/evidence/drill-record.md`）。R33 的真实 RDS 控制面
仅完成实现和 mock transport 契约测试，未在阿里云实例执行，原因见下节。

`pg_native_drill.py` 在干净机器上不设路径即可运行，默认工作目录 `var/drill/native`、源
`var/drill/native/source`、归档 `var/drill/native/wal`（自动创建）、实例
`var/drill/native/state/instances`；PG16 bin 按 `RESTORE_PG_BIN_DIR` → `PATH` →
`C:\pgsql16\bin` → `/usr/lib/postgresql/16/bin` 探测。找不到时转 `preflight_pg.py` 输出安装
指引并非 0 退出，**不会静默退回逻辑回放**；只有 `--allow-logical` 或
`RESTORE_DRILL_ALLOW_LOGICAL=1` 才跑并用日志标题标注“逻辑演示，非 AC1 证据”。

白名单是恢复命令自身的一步：`pitr_restore.sh --bastion-cidr <CIDR>`（或 env
`RESTORE_BASTION_CIDR`，未给则报错退出）在实例启动前写 `pg_hba.conf`——只允许
`local` + 回环 IPv4 + 回环 IPv6 + `host all all <CIDR> scram-sha-256` 共 4 行，全部
`scram-sha-256`（无 `trust`/`hostnossl`/`md5`/`password`）；启动前自检不过就删掉刚复制的
data 目录并退出 3，实例不会起来。生成的 `pg_hba.conf`/`postgresql.auto.conf`/
`recovery.signal`/`whitelist.json`/`*.pgpass` 一律 0600/属主专属且不含口令赋值，
口令只经环境变量或 libpq pgpass 传递。`--whitelist-out` 输出实际片段与服务端回报的
`pg_hba_file_rules`。

## 诚实声明（真实与桩的边界）

* **RDS 控制面已实现，但未在真实阿里云实例执行。** `--backend cloud` 默认进 `CloudRdsProvider`，
  调用 `CloneDBInstance(RestoreTime)` → `DescribeDBInstances` → `ModifySecurityIps` →
  `DescribeDBInstanceIPArrayList` 回读 → `DeleteDBInstance`。交付环境中没有可用的阿里云
  AccessKey/STS 凭据，故未发过真实 RDS HTTP 请求；证据是官方签名向量与 mock transport/
  本地 HTTP 测试，不是云上输出。没有把 `simulated` 记录改名为云结果。
* **OSS 下载链路已实现，但未连接真实 OSS 桶。** `logical_restore.py` 默认按日期列举并 GET
  backups 桶对象（签名 v1）；交付环境无可用 OSS 凭据/真实对象，未声称从真实 OSS 下载。
  R33 证据使用环回 OSS 兼容 HTTP 桩独立重算并校验 `OSS1-HMAC-SHA1`（不是阿里云 OSS 响应）；
  桩后面是真实 `pg_dump -Fc`、RSTOR4 加解密、真实 `pg_restore` 到 PostgreSQL 16 临时库。
  详见 `docs/evidence/r33-logical-oss-pg16.json`、`r33-oss-stub-requests.json` 与 `r33-*.log`。
* **离线演示必须显式开启。** `--allow-simulated`/`RESTORE_ALLOW_SIMULATED=1` 才选
  `cloud_stub.py`；其记录带 `"simulated": true`，日志含 `OFFLINE SIMULATION`、
  `CLOUD_API_HTTP_CONTACTED: false`。`RESTORE_CLOUD_UNDERLYING=postgres` 时它在本地拉起
  PG16 回放，`=sqlite` 只跑零依赖编排；二者都不是云端恢复。旧证据 83–88 等属于该离线模式，
  不能当作 RDS/OSS 实跑证据。
* **历史真实云调用仅到 ECS 安全组。** `docs/evidence/cloudapi-20261212/` 记录了此前在 cn-chengdu
  创建 VPC/交换机/安全组并用 `DescribeSecurityGroupAttribute` 回读后删除的真实调用，以及
  开实例时收到的 `InvalidAccountStatus.NotEnoughBalance`；这不是 RDS 调用，也不证明 RDS 实例
  已跑通。截图 `screenshots/92-cloudapi-sg.png`。
* **旧手册与旧日志保留原文，由本节取代其云/默认路径表述。** `docs/restore-drill.md`、
  `docs/drill-record-template.md` 和 `docs/evidence/83-*`、`cloud-api.json`、`drill-record.md` 等
  是 R32 及之前的离线演示资料（本次返修按要求不改手册、模板或旧日志）。其中的
  `rds:RestoreDBInstanceToPointInTime`、把 `cloud_stub` 说成默认入口或把旧记录说成云响应的文字
  都不是 R33 控制面，也不是云实跑结果；请以本 README、`cloud_rds.py`、`oss_backups.py` 与
  `docs/evidence/r33-*` 为准。旧日志自身标有 `simulated:true` 或离线模式。
* **真实数据面证据仍是本地 PostgreSQL 16。** 本地物理 WAL 演练、逻辑恢复等日志有明确范围；
  R33 的 `r33-logical-oss-pg16.json` 标注 `alibaba_cloud_rds_called:false`、
  `alibaba_cloud_oss_called:false`，并记录目标库已由 kit 删除。数据集由 `make_demo_data.py`
  虚构生成，不含真实用户数据。

## 环境变量

```text
# 云控制面：AK/SK 只在进程环境中；不要把值写进仓库、记录或日志
ALIBABA_CLOUD_ACCESS_KEY_ID / ALIBABA_CLOUD_ACCESS_KEY_SECRET   # 或 ALIYUN_ACCESS_KEY_ID / _SECRET
ALIBABA_CLOUD_SECURITY_TOKEN / ALIYUN_SECURITY_TOKEN           # 可选 STS 临时令牌
RESTORE_BACKEND=cloud|local|postgres|sqlite
RESTORE_REGION=cn-chengdu
RESTORE_CLOUD_ENDPOINT=https://rds.cn-chengdu.aliyuncs.com  # 或 --cloud-endpoint；真实决定请求地址
RESTORE_CLOUD_SOURCE_DB_INSTANCE_ID=<source-rds-id>       # 或 --base-id / RESTORE_SOURCE_DB_INSTANCE_ID
RESTORE_CLOUD_DB_INSTANCE_CLASS=<class>                  # CloneDBInstance 可选规格参数
RESTORE_CLOUD_DB_INSTANCE_STORAGE / RESTORE_CLOUD_ZONE_ID / RESTORE_CLOUD_INSTANCE_NETWORK_TYPE
RESTORE_CLOUD_VPC_ID / RESTORE_CLOUD_VSWITCH_ID / RESTORE_CLOUD_PRIVATE_IP_ADDRESS
RESTORE_CLOUD_POLL_INTERVAL=10                           # 秒；DescribeDBInstances 轮询间隔
RESTORE_CLOUD_WAIT_SECONDS=1800                           # 等 Running 的超时
RESTORE_CLOUD_DB_USER / RESTORE_CLOUD_DB_PASSWORD / RESTORE_CLOUD_DB_NAME / RESTORE_CLOUD_DB_SSLMODE
                                                         # 仅真实 RDS verify_restore 所需数据库凭据
# 逻辑恢复的 OSS backups 桶：Buckets/Prefix 必填，凭据复用上面的 AK/SK
OSS_BACKUPS_BUCKET=<backups-bucket>
OSS_BACKUPS_PREFIX=<prefix>                              # 可空；按 <prefix>/<env>/ 下日期文件名列举
OSS_ENDPOINT=https://oss-cn-chengdu.aliyuncs.com        # 可覆盖；测试可指环回 HTTP 桩
OSS_ADDRESSING_STYLE=virtual|path                         # 可选；环回地址自动 path-style
OSS_TIMEOUT=30
# 离线演示（不是云结果）
RESTORE_ALLOW_SIMULATED=1                                # 与 --allow-simulated 等价，显式选用 JSON 桩
RESTORE_CLOUD_UNDERLYING=postgres|sqlite                 # 仅离线桩的数据面
# 本机 PostgreSQL 16 / 恢复状态
RESTORE_STATE_DIR=var/restore          # 临时实例落盘位置
RESTORE_BACKUP_DIR=backups             # 基础备份；显式 --bucket-dir 时可为离线镜像
RESTORE_BASTION_CIDRS=10.20.5.0/24     # 默认允许的堡垒机网段（可逗号分隔）
RESTORE_RETENTION_DAYS=7               # 可恢复窗口
RESTORE_HEAD_ROWS=1000                 # 每表哈希行数
RESTORE_PG_HOST / RESTORE_PG_PORT / RESTORE_PG_USER / RESTORE_PG_PASSWORD / RESTORE_PG_ADMIN_DB
RESTORE_PG_DB_PREFIX=restore_drill_
RESTORE_PG_BIN_DIR=<本地 PG16 bin 目录>       # 可省略；未设自动探测
RESTORE_PG_ARCHIVE_DIR=var/drill/native/wal  # 可省略；drill 默认此目录并自动创建
RESTORE_PG_DRILL_WORK=var/drill/native        # 可省略；pg_native_drill 工作目录
RESTORE_DRILL_ALLOW_LOGICAL=1          # 只有显式设为 1 才允许 SQLite 逻辑演示
RESTORE_DUMP_KEY=...                   # dump 口令，或改用仓库外的 --key-file
RESTORE_KEK_FILE=<仓库外 KEK 文件路径> # 本地 KEK 必须显式且在仓库外；或配 KMS
```

凭据只从环境变量或仓库外的 `--key-file` 读取；仓库与工作目录不存任何密钥，也不出现在日志里。

## 从 OSS backups 桶下载并按日期逻辑恢复

`logical_restore.sh` **默认从 OSS 取对象**，不再从本地目录静默找 dump。桶名、前缀、endpoint 与
AK/SK 全从环境变量读（`OSS_BACKUPS_BUCKET`、`OSS_BACKUPS_PREFIX`、`OSS_ENDPOINT`；凭据复用
上面的阿里云变量）。`OssClient` 用 OSS REST 签名 v1（`Authorization: OSS <AccessKeyId>:<sig>`，
HMAC-SHA1）先 `ListObjects`（V1，`prefix=<前缀>/<env>/`、分页 marker）找到目标日期的精确文件名，
再 `GetObject` 取密文；不会把其他日期的对象当目标。可用候选为 `<env>/pg-dump-<date>.dump.enc`
（`pg_dump -Fc` custom，优先）、`<env>/pg-dump-<date>.sql.enc`、`<env>/logical-<date>.sqlite.enc`。
`--dump-uri oss://bucket/key` 走同一签名 GetObject；`https://` 预签名 URL 不带 OSS Authorization
下载，且输出/元数据只保留去掉查询串的 URL。仅显式 `--bucket-dir` 才把本地镜像用于离线演示。

```bash
# 真实目标：已有 PostgreSQL 16 服务，OSS_* 与 RESTORE_PG_* 由环境提供；从不把密钥写进参数/仓库
bash ops/restore/logical_restore.sh --backend postgres --env test --date 2026-12-11 \
    --new-instance-name drill-logical --state-dir var/restore --json var/restore/logical.json
# 仅离线演示：--backend sqlite --allow-simulated --bucket-dir <本地镜像>
```

下载成功后走**同一个真实解密**路径：RSTOR4 信封还原 DEK（本地 KEK 或 KMS 命令）解出明文，
旧格式按口令策略解；校验内层 `PGDMP`/SQL/SQLite 格式后，`--backend postgres` 由 `LocalPgProvider`
在 PostgreSQL 16 创建空临时库，`import_custom()` 把明文经 stdin 流式交给 `pg_restore --no-owner --exit-on-error`。
真实 RDS `--backend cloud` 只做 `CloneDBInstance` PITR，不承载逻辑恢复：不带 `--allow-simulated`
时脚本在下载前报用法错误（exit 2），明确要求 `--backend postgres`（或 `local`）；见证据
`docs/evidence/r33-logical-restore-oss-pg16.log`：`DUMP_SOURCE: oss-dated-list-get`、
`SIGNATURE_VERSION: OSS1-HMAC-SHA1`、`TARGET_SERVER_VERSION: PostgreSQL 16.4 (160004)`、`EXIT=0`。
**这次 OSS 端是环回签名桩，不是生产 OSS；下载之后的解密与 pg_restore 到真实 PG16 已跑通。**

## 逻辑 dump 容器与口令

桶里的 `pg-dump-<日期>.dump.enc` 默认是 RSTOR4 信封（随机 DEK + AES-256-GCM，DEK 由本地 KEK 或 KMS 命令包裹；头部含 key_id/wrapped_dek 并作为 AEAD 关联数据）。旧 RSTOR3/RSTOR2/RSTOR1 仍可解。**信封只包一层，不改内层字节**：

- `postgres` 后端的内层是标准 `pg_dump --format=custom`（-Fc）归档（明文以 `PGDMP` 开头），
  由 `make_demo_data.py --emit-dump --dump-format custom` 直接调 `pg_dump` 产出；
- 恢复时 `logical_restore.py` 解密后把字节原样流式写入 `pg_restore` 的 stdin
  （`subprocess.Popen(..., stdin=PIPE)`），全程不生成 `.dump`/明文临时文件，强杀也不留
  明文；结束断言 `var/drill/tmp` 不存在或为空，输出 `TEMP_PLAINTEXT_ON_DISK 0`；威胁模型只防其他本机用户；
- `sqlite` 后端的内层是数据库文件本身，`sql` 后端的内层是 `INSERT` 语句。

```bash
# 解封 + 逐字节比对 + pg_restore --list（原始输出落 docs/evidence/pg-restore-list.log）
python scripts/check_dump_container.py --dump var/drill/pg-backups/bucket/test/pg-dump-<日期>.dump.enc \
    --key-file "$USERPROFILE/drill-secrets/dump.key" --list-log docs/evidence/pg-restore-list.log
```

口令文件必须仅属主可读（0600 / Windows 单 ACE）：`rlib/keys.py` 的 `write_key_file` 创建时
即收紧权限，`read_key_file` 读前先断言，权限放宽就抛 `UsageError`（exit 2）。口令不上命令行、
不进日志、不进正文，输出里只有来源和 `sha256:<16 位>` 指纹；`python scripts/check_key_file.py`
会先证明合规文件可读，再放宽权限证明会被拒绝。

## 退出码

| 退出码 | 含义 |
| --- | --- |
| 0 | 成功 / 校验 PASS |
| 1 | 校验 FAIL（数据不一致）或操作失败 |
| 2 | 用法或参数错误（含目标时间不可解析、超保留窗、未来时间） |
| 3 | 同名临时实例已存在（幂等拒绝，绝不复用），或启动前白名单自检不合格（data 目录已清理） |
| 4 | 后端 / 连接问题 |
| 5 | 白名单含堡垒机网段以外的地址 |

## 复现整场演练

```bash
pip install -r requirements.txt
python examples/quickstart.py           # 零前置最小样例（脚本内约 0.1 秒）
python ops/restore/offline_pitr_selftest.py # ① 编排层自检（无 PG/Docker，秒级）
python ops/restore/offline_cloud_cli.py   # ①b 离线演示（--allow-simulated，underlying=sqlite；不是云结果）
sh scripts/pg16_in_docker.sh            # ② 容器内 PG16 真实演练（需 Docker + 拉一次镜像）
python ops/restore/pg_native_drill.py   # ③ 有 PG16 二进制的机器：自动 initdb 建源、随机端口，不预置集群/凭据
python scripts/run_evidence.py          # 重建 docs/evidence/ 下的全部日志与截图
# 可选：额外在可达的 PostgreSQL 上复跑（设置 RESTORE_PG_*），并在本机归档机上产真 -Fc：
# RESTORE_FC_PG_PORT=55433 python scripts/run_evidence.py
python -m pytest tests -ra              # 76 项：74 passed, 2 skipped（缺可选本机 PG 环境/RESTORE_PG_HOST）
# R33 真实本地 PG16 + 环回 OSS 签名桩的证据（不触云，输出 docs/evidence/r33-*）：
python scripts/r33_logical_oss_pg16_evidence.py --pg-bin-dir <PG16 bin> --bash <GNU bash>
```

`scripts/run_evidence.py` 会依次执行：生成数据 → 拍快照 → dry-run → 恢复 →
白名单检查 → 白名单截图 → 口令权限自检 → 校验 PASS → 删 1 行 → 校验 FAIL → 逻辑恢复 →
删除临时实例；若设置了 `RESTORE_PG_*`，再在真 PostgreSQL 上复跑一遍，并额外产出
`-Fc` 归档、解封校验与逻辑恢复（`32-fc-dump-container.log`、`pg-restore-list.log`、
`33-fc-logical-restore.log`、`34-fc-verify.log`）。每步真实输出写入
`docs/evidence/`（首行是实际命令，末行是 `EXIT=n`），最后按日志现算生成
`docs/checks/ac-states.log`。
