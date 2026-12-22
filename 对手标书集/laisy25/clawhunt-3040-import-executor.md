# 会员空间平台 · 导入框架 · 正式导入执行器（S2-IMP-005）

把 `dry_run_ready` 批次正式写入业务表：**500 行一个事务分块提交、检查点断点续传、Redis 来源锁、逐行变更日志**。
本仓库可直接跑：`pytest` 18 个用例全绿，`python -m scripts.demo_smoke` 端到端冒烟通过。

## 目录

```
import_framework/
  config.py       全部参数与环境变量（IMPORT_ 前缀），代码里没有任何连接串
  models.py       业务表桩 member_company + import_batch / import_batch_row / import_change_log
  executor.py     正式导入执行器（校验 → 加锁 → 分块 → 检查点 → 收尾）
  redis_tools.py  来源锁（SET NX + TTL + 续期 + 接管）与进度键
  change_log.py   seq 分配与变更日志写入
  fingerprint.py  暂存行规范化指纹
  tasks.py        队列（arq）任务与 inline 调试模式
  api.py / main.py FastAPI 接口
  cli.py          不依赖队列的命令行入口
migrations/       Alembic 迁移（0001 建四张表 + 约束 + 索引）
tests/            18 个用例：4 条验收各至少 1 个，另有接口层与边界用例
scripts/          demo_smoke.py 冒烟、make_evidence.py 生成 evidence/
evidence/         tests.txt（pytest 原样输出）、smoke.txt、schema.txt
```

## 环境变量

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `IMPORT_DATABASE_URL` | 是 | SQLAlchemy + psycopg3 连接串，例如 `postgresql+psycopg://user@host:5432/db` |
| `IMPORT_REDIS_URL` | 是 | 例如 `redis://127.0.0.1:6379/0` |
| `IMPORT_CHUNK_SIZE` | 否 | 每块行数，默认 500 |
| `IMPORT_LOCK_TTL_SECONDS` | 否 | 来源锁 TTL，默认 1800（30 分钟） |
| `IMPORT_LOCK_HEARTBEAT_SECONDS` | 否 | 心跳键 TTL，默认 30（进程被杀后最长 30 秒即可续跑接管） |
| `IMPORT_MAX_FAILED_CHUNKS` | 否 | 失败块上限，默认 3 |
| `IMPORT_ROLLBACK_WINDOW_HOURS` | 否 | 回滚窗口，默认 72（`rollback_deadline = committed_at + 72h`） |
| `IMPORT_QUEUE_MODE` | 否 | `arq`（默认）或 `inline`（仅本地调试，进程内跑完） |

`IMPORT_TEST_DATABASE_URL` 只给测试用，指向一个空库即可（测试会自己建表、每次用例前 TRUNCATE）。

## 队列选型：arq

- 任务本身就是 `async`（FastAPI 同栈 asyncio），arq 原生 asyncio，不需要在工作线程里再套一层；
- arq 自带 `job_timeout`、失败重试、结果保留，导入任务超时被杀后按「检查点 + 锁 TTL」续跑即可，不需要额外的重试框架；
- Windows 上没有 fork，RQ 的 `fork()` worker 模型不适用，arq 不受影响；
- 任务幂等由我们自己保证（检查点 + 唯一索引），因此不用 Celery 那套复杂的 ack/重投语义。

启动 worker：

```bash
pip install -r requirements.txt          # 含 arq
IMPORT_DATABASE_URL=... IMPORT_REDIS_URL=... arq import_framework.tasks.WorkerSettings
```

`arq` 不是硬依赖：没装时 `import import_framework.tasks` 仍然成功，只是 enqueue 会返回 `QUEUE_UNAVAILABLE`；
本地复现用 `IMPORT_QUEUE_MODE=inline` 或 CLI，完全不经过队列：

```bash
IMPORT_DATABASE_URL=... IMPORT_REDIS_URL=... python -m import_framework.cli run <batch_id> --skip-error-rows
```

## 正式导入怎么走

1. **准入**：批次 `status` 必须是 `dry_run_ready`；把暂存行按 `row_no` 规范化后取 sha256，与 `import_batch.preview_fingerprint` 比对，
   不一致 → `FINGERPRINT_MISMATCH`（预演之后有人补行/改字段/改顺序，必须重新预演）。
2. **错误行**：`skip_error_rows` 默认 `false`。存在 `row_status='error'` 的行且为 `false` → `HAS_BLOCKING_ERRORS`（409，带错误行数与样例行号）；
   为 `true` 时这些行标记 `skipped`，不写业务表、不写变更日志，其余照常写入。
3. **来源锁**：`SET NX import:lock:{org_id}:{source_type}`，TTL 30 分钟，值里带 `batch_id` 与本次 `token`。
   同一 `org_id + source_type` 已有别的批次在 `committing` → `IMPORT_LOCKED`。每块提交后 `EXPIRE` 续期并刷新心跳键。
4. **分块**：从 `last_committed_row_no + 1` 开始，每 500 行一个事务，块内一次性完成「upsert 业务表 + 写 `import_change_log` + 推进检查点 + 累加计数」，
   提交后才更新 `import:progress:{batch_id}`（`processed` / `total` / `percent`，另附 `created` / `updated` / `skipped` / `failed_chunks`）。
5. **断点续传**：进程被杀后检查点就是最后一块的末行号，重启从下一行继续，已提交的块不会被重写；
   锁仍被自己的 `batch_id` 持有但心跳已过期（心跳 TTL 30 秒）时允许同批次接管，别的批次永远不能接管，只能等 TTL。
6. **收尾**：全部成功 → `committed`；有分块失败 → `partially_failed`，`failed_chunks` 记录
   `[start_row_no, end_row_no]` 与异常摘要，检查点推过失败块（不会卡在同一块上无限重试）。两种收尾都写 `committed_at` 与 `rollback_deadline`。
7. **变更日志**：每次业务表写入都记 `op`（create/update）、`before_snapshot`、`after_snapshot`、`seq`。
   `seq` 在分块事务里对 `import_batch` 行加 `SELECT ... FOR UPDATE` 后一次性分配，批次内从 1 连续递增，回滚按 `seq` 倒序重放。

## 来源锁：键、值、接管语义（显式写清，不只有一句 SET NX）

| 键 | 类型 | 内容 | TTL |
| --- | --- | --- | --- |
| `import:lock:{org_id}:{source_type}` | string(JSON) | `{"batch_id": "<批次 UUID>", "token": "<本次执行 token>", "acquired_at": "<ISO8601>"}` | 1800 秒，每块提交后 `EXPIRE` 续回 1800 |
| `import:lock:hb:{org_id}:{source_type}` | string | 同一个 `token` | 30 秒，每块提交后刷新 |
| `import:progress:{batch_id}` | hash | `processed` / `total` / `percent` / `created` / `updated` / `skipped` / `failed_chunks` / `updated_at` | 7 天 |

加锁与接管的判定顺序（`SourceLock.acquire`）：

1. `SET lock value NX EX 1800` 成功 → 拿到锁，写心跳键；
2. 失败则读 holder：`holder.batch_id` **不等于**自己的批次 → `IMPORT_LOCKED`（`details.batch_id` 是持有者），只能等 TTL；
3. `holder.batch_id` 等于自己，但心跳键还在 → `IMPORT_LOCKED`（原进程可能还活着），**禁止立即接管**；
4. `holder.batch_id` 等于自己且心跳键已过期（进程已死，最长 30 秒）→ 先比对锁值未被别人改过再 `DEL`，重新 `SET NX`；抢不到 → `IMPORT_LOCKED`。

因此：**同一批次恢复延迟的上界就是心跳 TTL（30 秒）**，不同批次永远要等锁 TTL（30 分钟）。
`renew()` 每块提交后校验锁值里的 `token` 仍是自己的，否则立刻抛 `IMPORT_LOCKED` 停止写入，不会出现两个进程同时写。

## 生产启动清单（可复制）

```bash
# 1) 依赖
pip install -r requirements.txt

# 2) 环境变量（默认值见上面表格）
export IMPORT_DATABASE_URL="postgresql+psycopg://user:password@db:5432/member_space"
export IMPORT_REDIS_URL="redis://redis:6379/0"
export IMPORT_CHUNK_SIZE=500
export IMPORT_LOCK_TTL_SECONDS=1800
export IMPORT_LOCK_HEARTBEAT_SECONDS=30
export IMPORT_MAX_FAILED_CHUNKS=3
export IMPORT_ROLLBACK_WINDOW_HOURS=72
export IMPORT_QUEUE_MODE=arq

# 3) 建表
python -m alembic upgrade head

# 4) arq worker（队列选型见上）
arq import_framework.tasks.WorkerSettings
```


## 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/v1/import/batches/{batch_id}/commit` | 请求体 `{"skip_error_rows": false}`；202 返回 `task_id`，准入失败按错误码返回 409 |
| GET | `/api/v1/import/batches/{batch_id}` | 状态、检查点、计数、`failed_chunks`、`committed_at`、`rollback_deadline` |
| GET | `/api/v1/import/batches/{batch_id}/progress` | 优先读 Redis 进度键；键过期时用库里的检查点兜底（响应里 `source` 字段标明来源） |
| GET | `/healthz` | 探活 |

错误统一信封 `{"code": "...", "message": "...", "details": {...}}`，错误码：
`HAS_BLOCKING_ERRORS` / `IMPORT_LOCKED` / `FINGERPRINT_MISMATCH` / `BATCH_NOT_READY` / `BATCH_NOT_RESUMABLE` / `BATCH_PARAMS_MISMATCH` / `QUEUE_UNAVAILABLE`。

## 复现命令（可直接复制）

先准备一个空库（示例用本机 55440 端口的 PostgreSQL 16.9，库名 `imp3040`；换成你们的环境只改 DSN 即可）：

```bash
createdb -h 127.0.0.1 -p 55440 -U postgres imp3040
pip install -r requirements.txt
export IMPORT_TEST_DATABASE_URL="postgresql+psycopg://postgres@127.0.0.1:55440/imp3040"
python -m pytest -v                      # 期望最后一行：18 passed
```

冒烟（会自己建表、自带 fakeredis，不需要 Redis 服务）：

```bash
createdb -h 127.0.0.1 -p 55440 -U postgres imp3040_demo
export IMPORT_DATABASE_URL="postgresql+psycopg://postgres@127.0.0.1:55440/imp3040_demo"
python -m scripts.demo_smoke            # 期望：HAS_BLOCKING_ERRORS → 中断 → 续跑 → 冒烟通过
```

迁移（`upgrade` / `downgrade` 都验过，DDL 见 `evidence/schema.txt`）：

```bash
createdb -h 127.0.0.1 -p 55440 -U postgres imp3040_mig
export IMPORT_DATABASE_URL="postgresql+psycopg://postgres@127.0.0.1:55440/imp3040_mig"
python -m alembic upgrade head
python -m alembic downgrade base
python -m alembic upgrade head
```

## 测试

```bash
IMPORT_TEST_DATABASE_URL=postgresql+psycopg://postgres@127.0.0.1:55440/imp3040 python -m pytest -v
```

- 真 PostgreSQL 16.9：表由 SQLAlchemy metadata 建，`migrations/` 里是等价的 Alembic 迁移（`alembic upgrade head` / `downgrade base` 都验过，DDL 见 `evidence/schema.txt`）；
- Redis 用 `fakeredis` 顶替：本单只用到 `SET NX` / `EXPIRE` / `TTL` / `GET` / `DEL` / `HSET` / `HGETALL` / pipeline，命令语义与真客户端一致；有真 Redis 时只需把 `tests/conftest.py` 的 `redis_client` 换成真客户端。
- **稳定性与等待时长**：心跳键 TTL 30 秒（`IMPORT_LOCK_HEARTBEAT_SECONDS`），用例不靠 `sleep` 等它过期，而是显式 `DEL` 心跳键模拟「进程已死 30 秒以上」，
  所以整套用例是确定性的，与机器快慢无关（本机 18 个用例约 11 秒跑完）。
  并发用例里两个线程的等待上限是 30 秒（`Event.wait(30)`），只有真的死锁才会触发超时，不会因为机器慢而误报。
- 用例分布：
  - `test_acceptance1_resume.py`：4200 行 / 9 块，第 3 块（1–1500 行）提交后强杀 → 检查点 1500、锁未释放、续跑被 `IMPORT_LOCKED` 挡住 → 心跳过期后接管续跑 → 业务表 4200 行、去重后仍 4200、变更日志 4200 条、seq 1..4200 连续、前 1500 条日志未被重写；
  - `test_acceptance2_lock.py`：两个批次同源并发，B 在 A `committing` 期间拿 `IMPORT_LOCKED`（`details.batch_id` 指向 A），B 仍停在 `dry_run_ready`；A 结束后 B 可进入且全部走 update，不产生重复行；
  - `test_acceptance3_error_rows.py`：3 个 error 行 + `skip_error_rows=false` → `HAS_BLOCKING_ERRORS`，一行不写、锁释放；`true` → 写入 1197 行、错误行不落库；
  - `test_acceptance4_change_log.py`：1200 行（其中 200 家已存在）→ `created_count=1000`、`updated_count=200`、变更日志 1200 条 == 两者之和；
  - `test_executor_edges.py`：指纹不一致、状态门禁、续跑参数不一致、进度百分比、单块失败 → `partially_failed`（区间 501–1000）、锁 TTL 续期与接管规则；
  - `test_api.py`：错误码 → HTTP 409 映射、`skip_error_rows` 走接口、锁冲突、进度键过期回退数据库。

## 与其他工单的对接点

| 对接对象 | 现在怎么处理 | 落地后怎么换 |
| --- | --- | --- |
| 预演工单（S2-IMP-004 预演/校验） | 约定它产出 `status='dry_run_ready'` 的 `import_batch` + 暂存行 + `preview_fingerprint`；本单只读 | 不用改，指纹算法与暂存表结构就在这里 |
| 清洗规则工单（S2-IMP-001/002） | 本单不重算清洗结果，直接消费暂存行 | 同上 |
| 业务表 `member_company` | 桩表，字段为最小集合，`(org_id, external_no)` 唯一（软删除外） | 真实字段清单确定后替换 `models.py` 与迁移的表定义，`BUSINESS_FIELDS` 同步调整 |
| 权限 / 租户 | 接口未做鉴权，留给网关与 IAM 工单；表里已有 `org_id` / `site_id` | 在 `api.py` 接入权限码依赖 |
| 回滚执行 | 本单只负责留痕（`seq` 倒序可重放）并写 `rollback_deadline` | 回滚执行器是另一个工单，读 `import_change_log` 即可 |

## 不含

- 不包含预演/清洗本身（只消费 `dry_run_ready` 批次）；不包含回滚执行器（只留痕与死线）；不包含前端进度页面（进度键与接口已就绪）；
- 不含鉴权、审计以外的合规模块；不含真实客户数据，测试数据全部虚构。

## 保密

仓库内没有客户名称、真实企业信息与真实个人信息；示例企业名、信用代码、电话均为虚构占位。
