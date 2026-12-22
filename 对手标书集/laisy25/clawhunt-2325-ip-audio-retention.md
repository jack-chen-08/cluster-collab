# 个人 IP 内容助手 · 原始录音保留期到期自动清理（ip.purge_expired_audio）

会员空间平台 Stage v「AI 辅助工具 / 个人 IP 内容助手」的独立工单实现。
每日定时清理到期音频：删除对象存储里的原始录音、预处理 WAV 与切块，
保留转写稿与已审核产出，到期前 7 天写提醒，主管可延期但不能越过嘉宾授权，
全部动作留审计（只有文件数与字节数）。

技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16 / S3 兼容对象存储（MinIO）。
所有业务表带 `id(UUID) / org_id / site_id / created_at / created_by / updated_at / deleted_at`。
配置与密钥只从环境变量读取；数据全部为虚构样例，不含任何真实个人信息或企业信息。

## 目录

```
app/
  config.py             环境变量配置（pydantic-settings）
  db.py                 engine / session
  models.py             ip_projects / ip_guests / ip_audio_files / ip_notices /
                        ip_transcripts / ip_outputs / ip_audit_logs
  services/
    retention.py        有效截止日 = min(retention_until, 最早嘉宾授权 valid_until)
    purge.py            每日清理任务 + 提醒 + 审计 + 幂等 + advisory lock
    storage.py          S3/MinIO 封装（删除幂等、预签名播放地址）
  api/routes.py         延期接口、播放能力位、提醒/审计列表、手工触发
  jobs/purge.py         命令行入口（单次 / --loop 常驻）
alembic/                迁移（0001 建表、索引、部分唯一索引）
tests/                  49 条用例：真 PostgreSQL + S3（本地 moto HTTP / CI 真 MinIO）
evidence/               本机与 CI 的实跑输出
```

## 快速开始

```bash
python -m venv .venv && . .venv/Scripts/activate      # Windows
pip install -r requirements-test.txt

# 1) 数据库（PostgreSQL 16）
createdb -h 127.0.0.1 -p 5432 -U postgres ip_purge

# 2) 配置：只走环境变量
export DATABASE_URL="postgresql+psycopg://postgres:postgres@127.0.0.1:5432/ip_purge"
export S3_ENDPOINT_URL="http://127.0.0.1:9000"
export S3_BUCKET="ip-audio"
export S3_ACCESS_KEY_ID="minioadmin"
export S3_SECRET_ACCESS_KEY="minioadmin"

# 3) 建表
alembic upgrade head

# 4) 跑一次清理（bucket 不存在会自动创建）
python -m app.jobs.purge
python -m app.jobs.purge --date 2026-12-11      # 按指定日期补跑
python -m app.jobs.purge --loop --at 03:00      # 常驻，每天 03:00 本地时区执行

# 5) 起 HTTP 服务
uvicorn app.main:app --host 0.0.0.0 --port 8080
```

输出是一行 JSON 报告（`run_date / projects_scanned / purged_projects / files_deleted /
bytes_freed / audits_written / notices_created / locked / errors`），可直接接日志采集。

## 定时调度

生产上三种任选其一，任务本身幂等，重复触发不会重复记审计：

```cron
# crontab：每天 03:10
10 3 * * * cd /srv/ip-assistant && /srv/ip-assistant/.venv/bin/python -m app.jobs.purge >> /var/log/ip-purge.log 2>&1
```

```ini
# systemd timer
[Unit]
Description=ip purge expired audio
[Timer]
OnCalendar=*-*-* 03:10:00
Persistent=true
[Install]
WantedBy=timers.target
```

```powershell
# Windows 任务计划（服务器版）
schtasks /Create /SC DAILY /ST 03:10 /TN "ip-purge" /TR "C:\srv\ip\.venv\Scripts\python.exe -m app.jobs.purge"
```

## 清理规则（逐条对应本单范围）

1. **有效截止日**：`min(项目 retention_until, 项目内所有未删除嘉宾的 consent_valid_until)`。
   授权比保留期更早时，按授权日期清理，原因记 `consent_expired`；否则记 `retention`。
   两者相等时按 `retention` 记（不存在额外约束）。
2. **删除范围**：`ip_audio_files` 下该项目的 `original` / `wav` / `chunk` 三类对象的
   `storage_key` 全部删除；每行写 `storage_deleted_at = purge 时刻`、`purge_reason`，
   并置 `deleted_at` 做软删除；`storage_key / byte_size / duration_ms / checksum` 等元数据保留。
3. **不删什么**：`ip_transcripts`（转写稿）与 `ip_outputs`（已审核产出）不动；
   工作台「播放原音」通过 `GET /api/v1/ip/projects/{id}/playback` 的 `available` 位自动失效，
   单个音频的 `playback-url` 在清理后返回 `410 audio_purged`。
4. **到期提醒**：有效截止日落在 `[今天, 今天+7]` 的项目，写 `ip_notices(project_id, notice_type,
   due_date)`；`notice_type` 为 `retention_expiring` 或 `consent_expiring`。
   部分唯一索引 `uq_ip_notices_active` 保证同一项目同类型同日期只有一条有效提醒。
5. **主管延期**：`PATCH /api/v1/ip/projects/{id}/retention`。新日期必须晚于当前保留期，
   且不得晚于最早嘉宾授权有效期，超出返回 `422`；非主管返回 `403`；跨租户返回 `404`。
   延期本身也写一条 `retention_extend` 审计（0 文件、0 字节，note 记旧值→新值）。
6. **审计**：每次真实删除写一条 `ip_audit_logs`，含 `file_count`、`byte_count`、`purge_reason`、
   `occurred_on`；不含文本内容。部分唯一索引 `uq_ip_audit_purge_day(project_id, occurred_on)
   WHERE action = 'audio_purge'` 保证同一天只有一条，补跑走 UPDATE 累加计数。

## 索引与幂等细节

| 索引 | 定义 | 作用 |
| --- | --- | --- |
| `uq_ip_audit_purge_day` | `UNIQUE (project_id, occurred_on) WHERE action = 'audio_purge'` | 同一项目同一天只有一条清理审计 |
| `uq_ip_notices_active` | `UNIQUE (project_id, notice_type, due_date) WHERE deleted_at IS NULL` | 同一提醒不重复写入 |

重复执行时，若该项目已经没有待删文件（`ip_audio_files.storage_deleted_at IS NULL` 的行），
任务只把项目计入 `already_purged`，既不新增审计也不修改既有审计的 `file_count` / `byte_count`；
只有在真的又删了文件时才对当天那条审计做 UPDATE 累加（例如上次提交失败后补跑）。

## 幂等与并发

- 同一事务内先 `pg_try_advisory_xact_lock(23250001)`，拿不到锁的实例直接返回
  `locked: true`、不做任何删除，避免两个调度实例同时清理同一批对象。
- 删除对象对「本来就不存在」视为成功（对象先被删、数据库后写失败的重跑场景）。
- 对象存储瞬时断连（MinIO 回收 keep-alive 连接）由 `ObjectStorage._retry` 重试 4 次，
  重试用尽才抛 `StorageError`，任务以退出码 1 失败而不是静默跳过。
- 审计/提醒都有唯一索引兜底；重复执行只会命中已有记录。
- 单个项目处理包在 SAVEPOINT 里，一个项目失败不影响其他项目，错误进 `errors` 并以退出码 1 结束。

## 接口

| 方法 | 路径 | 角色 | 说明 |
| --- | --- | --- | --- |
| PATCH | `/api/v1/ip/projects/{id}/retention` | supervisor / admin | 延长保留期，超过授权有效期 422 |
| GET | `/api/v1/ip/projects/{id}` | 任意登录用户 | 项目详情：保留期、最早授权、有效截止日、播放能力 |
| GET | `/api/v1/ip/projects/{id}/playback` | 任意登录用户 | 工作台「播放原音」能力位；清理后 `available=false` |
| GET | `/api/v1/ip/audio/{id}/playback-url` | 任意登录用户 | 预签名播放地址；清理后 410 |
| GET | `/api/v1/ip/projects/{id}/notices` | 任意登录用户 | 到期提醒列表 |
| GET | `/api/v1/ip/projects/{id}/audits` | 任意登录用户 | 清理/延期审计 |
| POST | `/api/v1/ip/purge/run` | supervisor / admin | 手工触发一次清理（幂等，联调用） |
| GET | `/healthz` `/readyz` | - | 存活/就绪 |

身份头由统一登录/网关注入（本单用桩）：`X-User-Id`、`X-Org-Id`、`X-Role`。

## 测试

对象存储自检：`python scripts/minio_smoke.py`（PUT/GET/DELETE 往返；CI 在跑 pytest 前先执行）。

```bash
# 1) 有 Docker：真实 MinIO + PostgreSQL 16
docker compose -f docker-compose.test.yml up -d
TEST_DATABASE_URL="postgresql+psycopg://clawhunt:clawhunt@127.0.0.1:55441/ip_purge_test" \
S3_ENDPOINT_URL="http://127.0.0.1:9000" python -m pytest

# 2) 没有 Docker：同一个用例集，S3 端自动退化为 moto 的 S3 HTTP 服务
TEST_DATABASE_URL="postgresql+psycopg://postgres@127.0.0.1:55441/ip_purge_test" python -m pytest
```

测试库名必须以 `_test` 结尾；`tests/conftest.py` 会重建该库并执行
`alembic upgrade head`，所以迁移本身每次都被验证。当前本机实跑结果见
`evidence/tests.txt`，CI 上真实 MinIO 容器的运行记录见 `evidence/ci-minio-run.md`。

CI 实跑（真实 MinIO 容器 + PostgreSQL 16.16，49 passed、无跳过）：
https://github.com/laisy25/clawhunt-2325-ip-audio-retention/actions/runs/47596803494

运行细节（含两次连接抖动问题的修复记录）见 `evidence/ci-minio-run.md`。

一次性依赖：PostgreSQL 16（必需）、MinIO 或任何 S3 兼容存储（必需）、
Python 3.11+。不引入任何会向境外发送数据的第三方 SDK；boto3 只在
`S3_ENDPOINT_URL` 指向的对象存储上读写。

## 验收对照

| 验收原文 | 交付物 | 用例 | 断言 | 复跑命令 |
| --- | --- | --- | --- | --- |
| 1. 授权 valid_until 早于 retention_until 时，按授权日期删除（有测试） | `app/services/retention.py`、`app/services/purge.py` | `test_retention_deadline.py`、`test_purge_consent.py` | 截止日取授权日；`purge_reason=consent_expired`；早一天不删 | `python -m pytest tests/test_purge_consent.py` |
| 2. 删除后对象存储中原始文件、WAV 与切块文件均不存在（MinIO 集成测试） | `app/services/storage.py`、`app/services/purge.py` | `test_purge_storage.py` | 三类 key 的 `head_object` 均 404；转写稿/产出仍在 | `python -m pytest tests/test_purge_storage.py` |
| 3. 延长保留期超过授权有效期返回 422（有测试） | `app/api/routes.py` | `test_retention_extension.py` | 422 且提示授权日期；未落库；范围内 200 | `python -m pytest tests/test_retention_extension.py` |
| 4. 同一天重复执行任务不报错，审计记录不重复 | `app/services/purge.py`、`app/models.py` | `test_idempotency.py` | 第二次 0 删除、审计仍 1 条、计数不翻倍 | `python -m pytest tests/test_idempotency.py` |

## 对接点（与被其他工单覆盖的部分先用桩）

| 对接点 | 现状 | 上线替换方式 |
| --- | --- | --- |
| 统一登录/组织上下文 | `X-User-Id` / `X-Org-Id` / `X-Role` 头桩 | 网关验签后注入同名头，`app/api/deps.py` 一处改 |
| 工作台「播放原音」 | `GET .../playback` 能力位 + 预签名地址 | 前端按 `available` 置灰按钮，无需改本服务 |
| 提醒中心 | `ip_notices` 表 + `GET .../notices` | 提醒工单直接读表或调接口 |
| 对象存储 | MinIO（S3 协议） | 换成客户云厂商 S3 兼容存储只改环境变量 |
| 转写/审核产出 | `ip_transcripts` / `ip_outputs` 两张表 | 由转写与内容工单写入，本服务只读不动 |

## 安全与合规

- 只用虚构测试数据；仓库内不含客户名称、真实人名、手机号、企业信息。
- 密钥只从环境变量读取，`.env` 已在 `.gitignore`。
- 审计只存文件数与字节数，不存对象内容、不存转写文本。
- 清理是软删除 + 对象删除，误删可从备份恢复元数据；对象本身按保留期策略不可恢复（符合授权要求）。

## 已知边界

- 对象存储删除不是事务性的：极端情况下对象已删、数据库提交失败，下次运行会把元数据补齐
  （对象不存在视为成功），审计计数按实际删除累加。
- 通知只落库供工作台展示，不主动发短信/邮件（本单范围未要求，避免引入外部通道）。
- `--loop` 常驻模式适合单机小规模；多实例部署建议用 cron/systemd 触发，靠 advisory lock 互斥。
