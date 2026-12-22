# 导入框架：文件级与行级幂等键及外部引用登记表

【S2-IMP-006】会员空间平台 · Stage ii 数据与权限底座 · 模块：历史数据清洗与导入。

本仓库只实现本单范围：为历史数据导入提供**两层幂等保护**，并交付 `import_external_ref`
模型与 Alembic 迁移。演示业务表用虚构的「会员企业」（`member_company`），全部数据为虚构测试数据。

额外提供两条与幂等直接相关的失败处理能力（不改本单验收口径）：
`on_error=skip` 的部分失败导入（有效行照常落库、失败行留痕）与**错误行 CSV 导出**，
导出文件修正后可直接重新上传，重试仍按行级幂等判重。

## 一、技术栈与目录

Python 3.11+ · FastAPI · SQLAlchemy 2 · Alembic · PostgreSQL 16 · pytest。只用虚构测试数据。

```
app/
  config.py      配置只从环境变量读取（数据库连接串、行数上限、锁超时、force_reason 最小长度）
  canonical.py   row_hash：清洗 → 规范化 → 键名排序的规范 JSON → SHA-256
  models.py      import_batch / import_external_ref / import_row_log / member_company
  sources.py     导入来源登记（列映射、自然键、必填字段、整数列）+ 逐行解析与失败行收集
  importer.py    两层幂等引擎（文件级 409 与 force 重导、行级 create/update/unchanged、skip 部分失败）
  api.py         POST /imports、错误行 JSON/CSV 导出等接口
  main.py        应用工厂
migrations/      Alembic 环境与 0001 迁移
tests/           pytest（真 PostgreSQL + 真 Alembic 建表；含两个独立进程的并发用例）
scripts/         可复跑的证据脚本（demo / verify_loop / concurrency_demo / capture_evidence）
evidence/        实跑输出
```

所有业务表统一含 `id(UUID)`、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、
`deleted_at`（软删除）；金额类字段如需存整数分，本单未涉及金额。

## 二、幂等规则（本单核心）

### 1. 文件级：`file_sha256` + committed 批次

- 幂等键 = 上传原始字节的 SHA-256（字节级一致才算同一文件，不做编码或换行归一）。
- 判定域 = `(org_id, source_type, file_sha256)`，只比对 `status='committed'` 且未软删的批次。
  `partial`（部分行失败但有效行已提交）与 `failed`（全部行失败）**不参与** 409 判定，
  所以同一份文件在修好之前可以直接重试，不需要 force（否则运维要先找原因再申请强制重导）。
- 命中即返回 **409 `FILE_ALREADY_IMPORTED`**，响应体在顶层给出原批次 `batch_id`、`imported_at`
  与 `original_batch`（含行数、三个计数），**不写入任何业务数据**。`imported_at` 统一按 UTC 的
  `…Z` 序列化，与首次 201 响应逐字节一致（不随数据库会话时区变化）。
- 数据管理员可强制重导：`force=true` 且 `force_reason` 不少于 10 个字（长度由
  `APP_FORCE_REASON_MIN_LENGTH` 控制）。原因写入 `import_batch.force_reason`，
  原批次 id 写入 `import_batch.reimport_of_batch_id`，原批次记录保留可追溯。
- 原因缺失或过短返回 **422 `FORCE_REASON_REQUIRED`**，并在响应体回传 `min_length` /
  `actual_length`，调用方不用解析文案。
- 库内可能存在多条 committed 批次（每次 force 重导都会新增一条），**409 取最近一次导入的
  那条**（按 `imported_at` 倒序、`created_at` 倒序取第一条）；force 批次同样算 committed，
  所以强制重导之后再不带 force 上传同一文件，仍然返回 409 并指向那条 force 批次。
  部分唯一索引只约束非强制批次，它的作用是"并发下不会出现两条非强制同文件批次"，
  不参与上面的业务判定。

### 2. 行级：`import_external_ref` + `row_hash`

`import_external_ref` 以 `(org_id, source_type, natural_key)` **唯一约束**把外部自然键
映射到目标行（`target_table` + `target_id`），并记下该行最后一次真正写入的
`last_row_hash` 与 `last_batch_id`。

字段清单（便于逐项核对，`alembic upgrade head` 后可用 `\d import_external_ref` 复核）：

- 统一业务字段：`id`、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`
- 业务字段：`source_type`、`natural_key`、`target_table`、`target_id`、`last_row_hash`、`last_batch_id`
- 约束：`uq_import_external_ref_natural_key`（`org_id` + `source_type` + `natural_key` 唯一）；
  `last_batch_id` 外键指向 `import_batch.id`（ON DELETE RESTRICT，批次不可被静默删除）

`row_hash` 计算口径（见 `app/canonical.py`）：

1. 只取该来源登记的业务字段（不含 id / org_id / 时间戳等统一字段），键名去首尾空格并转小写。
2. 值先 `strip`；空串与纯空白归一为 `NULL`，与缺失等价。
3. 哈希口径再做 `casefold`：**仅大小写不同、仅首尾空格不同 → 同一个 row_hash → unchanged**。
   落库仍保留清洗后的原样大小写，不会把数据改成小写。
4. `json.dumps(sort_keys=True, separators=(",",":"), ensure_ascii=False)` 后按 UTF-8 编码，
   取 SHA-256，得到 64 位小写十六进制。

上面第 1–3 条是**实现约定**，本单字面只要求忽略大小写与首尾空格；多做这三条是为了消除
"表头写成 `Name` / ` name `"与"空串 vs NULL"造成的假差异。`tests/test_canonical_hash.py`
里 `test_hash_ignores_case_and_surrounding_spaces`、`test_blank_and_missing_values_hash_the_same`
分别固定了这两类行为。

三态处理：

| 自然键 | row_hash | 动作 | 业务表 | `import_external_ref` |
| --- | --- | --- | --- | --- |
| 不存在 | — | `create` | 插入新行 | 新增一行登记 |
| 存在 | 相同 | `unchanged` | **完全不写**（不改字段、不改 `updated_at`）；仅当目标行已被软删/不存在时重建一行 | 不刷新（`last_batch_id` 仍指向真正写入它的批次）；重建时刷新 |
| 存在 | 不同 | `update` | 更新字段与 `updated_at`（目标行被软删则重建） | 刷新 `last_row_hash` 与 `last_batch_id` |

因此同一文件带 `force` 连续导入两次，第二次 `created_count` 与 `updated_count` 必为 0，
业务表与 `import_external_ref` 逐行一致；只改一行的字段时，仅该行 `action=update`。

**历史遗留业务行（业务表已有、登记表缺行）**：如果目标表在接入本框架之前已有手工录入的同自然键行，
`(org_id, company_code)` 这类业务唯一索引会先于登记表触发。引擎捕获该冲突后按自然键找到那行、
用本次导入值覆盖并补一条 `import_external_ref`（`action=update`，`previous_row_hash` 为空），
之后行级幂等立刻生效。所以给已有数据的库接入本框架不需要先手工补登记表，也不会出现 500 或重复行。

### 3. 部分失败：批次状态、重试与错误行导出

默认 `on_error=abort` 是"全有或全无"：任意一行校验失败 → 整份文件 422，库里不留批次与半行数据
（`tests/test_partial_import.py::test_abort_mode_rejects_file_and_leaves_no_trace`）。

真实历史数据往往"900 行好、3 行脏"，全量打回会让整批反复重来，所以另给 `on_error=skip`：

| 情况 | `import_batch.status` | 业务表 | 文件级 409 |
| --- | --- | --- | --- |
| 没有失败行 | `committed` | 全部有效行已写 | 之后再传同一文件 → 409 |
| 有失败行、也有成功行 | `partial` | 有效行已写，失败行不写 | 不拦，可重试 |
| 全部行失败 | `failed` | 不写 | 不拦，可重试 |

- 失败行写进 `import_row_log`：`action='error'`、`error_column`、`error_code`、`error_message`、
  `raw_row`（源文件该行原始值，JSONB），`target_id` 为空——失败行**从不碰业务表**。
- `GET /imports/{batch_id}/errors` 返回结构化错误行；`GET /imports/{batch_id}/errors.csv`
  下载 CSV：只含源文件列 + `_row_number/_error_column/_error_code/_error_message` 四个元数据列。
  `_` 开头的列不在来源登记里，**解析器会忽略**，所以导出文件修正后可以直接重新上传。
- 重试按行级幂等判重：同一份 partial 文件再传一次，有效行全部 `unchanged`、失败行仍记 error，
  不会重复落库；补齐坏行后整体重传，只有那一行 `create`，其余 `unchanged`，新批次为 `committed`
  （旧的 `partial` 批次保留原状态可追溯，不做状态回写）。
- 导出的 `errors.csv` **本身**就是合法输入：把出错单元格改好即可直接重传，`_` 开头的元数据列
  被解析器忽略（`tests/test_partial_import.py::test_exported_error_csv_bytes_are_reuploadable_after_fixing_the_cell`
  用导出文件的原始字节验证，而不是重新拼一份等价 CSV）。

## 三、接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/v1/imports` | multipart：`file`、`org_id`、`source_type`、`site_id`、`created_by`、`force`、`force_reason`、`on_error`(abort/skip) |
| GET | `/api/v1/imports` | 按 `org_id`(+`source_type`) 列批次，分页 |
| GET | `/api/v1/imports/{batch_id}` | 批次详情 + 逐行动作 + 错误行 |
| GET | `/api/v1/imports/{batch_id}/rows` | 逐行动作，分页 |
| GET | `/api/v1/imports/{batch_id}/errors` | 校验失败的行（行号、列、错误码、原始值），分页 |
| GET | `/api/v1/imports/{batch_id}/errors.csv` | 错误行 CSV 下载（可修正后直接重传） |
| GET | `/api/v1/external-refs` | 自然键 → 目标行映射，便于核对 |
| GET | `/api/v1/healthz` | 存活 + 数据库版本 |

错误统一为扁平 JSON：`{"error_code": "...", "message": "...", ...补充字段}`。

错误码：`FILE_ALREADY_IMPORTED`(409)、`IMPORT_CONFLICT`(409)、`IMPORT_RETRYABLE_CONFLICT`(503)、
`FORCE_REASON_REQUIRED`(422)、`UNKNOWN_SOURCE_TYPE`(422)、`SOURCE_FILE_INVALID`(422)、
`DUPLICATE_NATURAL_KEY`(422)、`EMPTY_FILE`(422)、`BATCH_NOT_FOUND`(404)、`INVALID_ON_ERROR`(422)、
`REQUEST_VALIDATION_ERROR`(422)、`NOT_FOUND`(404)、`METHOD_NOT_ALLOWED`(405)、`INTERNAL_ERROR`(500)。

`IMPORT_RETRYABLE_CONFLICT` 是数据库层并发冲突（咨询锁/行锁等待超时 55P03、死锁 40P01）的出口：
事务已回滚、库里没有半份数据，响应带 `Retry-After: 1` 与 `retry_after_seconds`，调用方用同一文件
重试即可（重试会命中 409 或继续做行级判重）。`REQUEST_VALIDATION_ERROR` 是 FastAPI 请求参数
校验失败（如 `org_id` 不是 UUID、缺 `file` 字段）的出口，`errors` 数组同样放在这个信封里；
`INTERNAL_ERROR` 是未预期异常的兜底，只返回 JSON 文案、不吐堆栈；未知路由 / 方法不允许分别是
`NOT_FOUND` / `METHOD_NOT_ALLOWED`。**所有错误都是同一套 JSON 信封，不会出现裸 500 文本**。

### 输入校验（脏数据不进数据库）

解析阶段就把"数据库一定会拒绝的值"变成行级 422，避免落到 `INSERT`/`UPDATE` 时变成裸 500：

| 输入 | 处理 | 错误码 |
| --- | --- | --- |
| 文本字段超过目标列长度（如 `name` > 255） | 行级 422；`on_error=skip` 时记为该行错误，其余行照常提交 | `SOURCE_FILE_INVALID` |
| 字段含 NUL（0x00） | 行级 422；`skip` 时留痕的原始值会去掉 NUL，保证错误行可写入 JSONB、可导出 | `SOURCE_FILE_INVALID` |
| 整数列超出 int4 范围（-2147483648 ~ 2147483647） | 行级 422 | `SOURCE_FILE_INVALID` |
| CSV 单个字段超过 `csv` 模块上限（131072 字符）或引号损坏 | 文件级 422（没有可靠行号），响应带 `field_size_limit` | `SOURCE_FILE_INVALID` |
| 文件名超过 `file_name` 列宽（255） | 截断到 255 后入库（文件名只是审计元数据，不参与幂等） | — |
| 行数超过 `APP_IMPORT_MAX_ROWS` | 文件级 422 | `SOURCE_FILE_INVALID` |

这些校验都在取咨询锁、写批次之前（或按行失败即回滚整份事务），所以 422 不会留下批次或半行数据；
`errors.csv` 导出的错误行修正后可直接重传。回归用例见 `tests/test_bad_inputs.py`。

## 四、数据与配置来源

| 配置 / 数据 | 来源 | 获取方式 |
| --- | --- | --- |
| 数据库连接串 | 环境变量 `APP_DATABASE_URL` | 部署时注入，代码与 `alembic.ini` 都不保存口令 |
| 单文件行数上限 | 环境变量 `APP_IMPORT_MAX_ROWS`（默认 5000） | `app/config.py` 读取后传入解析器 |
| 锁等待上限 | 环境变量 `APP_LOCK_TIMEOUT_MS`（默认 8000） | 每次导入前 `set_config('lock_timeout', …)` |
| force 原因最小长度 | 环境变量 `APP_FORCE_REASON_MIN_LENGTH`（默认 10） | 校验 `force_reason` |
| 接口前缀 | 环境变量 `APP_API_PREFIX`（默认 `/api/v1`） | `create_app()` 挂载路由 |
| 待导入数据 | 调用方上传的 CSV（UTF-8，首行表头） | `POST /api/v1/imports` 的 `file` 字段 |
| 来源字段映射 / 自然键 / 必填列 | 代码内登记表 `app/sources.py::SOURCES` | 新增来源加一条 `SourceSpec`，引擎不改 |
| 文件级幂等判定对象 | 表 `import_batch`（`file_sha256`、`status`、`org_id`、`source_type`） | SQL 查询 committed 批次，命中即 409 |
| 行级幂等判定对象 | 表 `import_external_ref`（`natural_key`、`last_row_hash`） | 唯一约束 + `SELECT … FOR UPDATE` |
| 逐行动作留痕 | 表 `import_row_log` | 成功行写 create/update/unchanged；失败行写 action=error + 原始值 |
| 数据库结构 | `migrations/versions/0001_import_idempotency.py` | `alembic upgrade head`（只看 `APP_DATABASE_URL`） |

## 五、运行与测试

```bash
python -m venv .venv && . .venv/Scripts/activate      # Windows
pip install -r requirements.txt

# 1) 库结构：只读环境变量里的连接串
export APP_DATABASE_URL='postgresql+psycopg://user@127.0.0.1:5432/member_space'
alembic upgrade head
alembic downgrade base        # 可回滚
alembic upgrade head

# 2) 起服务
uvicorn app.main:app --host 127.0.0.1 --port 8000

# 3) 上传（首次 201；同文件再来一次 409；强制重导带原因）
curl -F file=@member_companies.csv -F org_id=11111111-1111-4111-8111-111111111111 \
     -F source_type=member_company http://127.0.0.1:8000/api/v1/imports
curl -F file=@member_companies.csv -F org_id=11111111-1111-4111-8111-111111111111 \
     -F source_type=member_company -F force=true \
     -F force_reason='历史数据修正：补充行业分类与席位口径' \
     http://127.0.0.1:8000/api/v1/imports

# 3.1) 部分失败：有效行照常落库，失败行可导出后修正重试
curl -F file=@member_companies.csv -F org_id=11111111-1111-4111-8111-111111111111 \
     -F source_type=member_company -F on_error=skip http://127.0.0.1:8000/api/v1/imports
curl -OJ http://127.0.0.1:8000/api/v1/imports/<batch_id>/errors.csv

# 4) 测试（需要可建库的 PostgreSQL 账号；用例自己建随机库并用 alembic 建表）
export APP_TEST_PG_DSN='postgresql://postgres@127.0.0.1:5432/postgres'
python -m pytest

# 5) 一键演示：AC1–AC3 + 部分失败/错误行导出 + 库内结果
python scripts/demo_import.py

# 6) 任意输入 + 标准答案可复算：随机样本跑 5 轮，逐行比对独立重算的期望
python scripts/verify_loop.py --rounds 5

# 7) 并发：起真实 uvicorn，再用 2 个独立进程同时导同一文件
python scripts/concurrency_demo.py
```

测试用真实 PostgreSQL 16 + 真实 Alembic 迁移建表（不使用 SQLite，也不 `create_all` 兜底）：
每个测试会话随机建一个库、结束后删库，用例之间清表；迁移用例额外建一个空库单独跑
`upgrade head` → `downgrade base` → `upgrade head`。

`scripts/verify_loop.py` 不读用例里的期望值，也不 import `app.canonical`：它按本单规则在脚本里
独立重算每行的规范 JSON 与 SHA-256，再与接口返回的逐行 `action` 比对。所以验收方换成任何一份
CSV（任何自然键、任何字段值、任何大小写/首尾空格写法）都能复算出标准答案，而不是只对固定样本成立。
它的实跑输出落在 `evidence/loop.txt`；`python scripts/capture_evidence.py` 一次生成
`tests.txt`、`demo-run.txt`、`loop.txt`、`concurrency.txt`、`migration.txt`、`schema.txt` 六份证据。

## 六、故障处理、并发与失败降级

- **并发同文件（已用两个独立 OS 进程验证）**：导入前对 `(org_id, source_type, file_sha256)` 取事务级咨询锁
  `pg_advisory_xact_lock(hashtextextended(key, 0))`，同一文件的多次上传串行执行，
  后到者拿到 409 而不是双写。`tests/test_concurrency.py` 起真实 uvicorn 子进程 + 独立工作进程，
  用 ready/go 文件栅栏放行，断言"恰好一个 201、其余 409、库内只有一个批次"；
  `scripts/concurrency_demo.py` 是同一场景的可粘贴证据（`evidence/concurrency.txt`）。
- **并发撞同一自然键**：`import_external_ref` 的唯一约束是最终防线；插入冲突落在
  SAVEPOINT 内，回滚后重查并转为 update 语义，不会留下半条数据
  （`test_two_processes_with_overlapping_natural_keys_do_not_duplicate_refs`）。
- **加锁顺序确定，避免死锁**：逐行处理前先按 `natural_key` 排序再加 `SELECT … FOR UPDATE`，
  两个自然键重叠、行序相反的文件并发导入时不会交叉等待；返回给调用方的逐行动作仍按源文件行号排序。
  回归用例：`test_two_files_with_reversed_key_order_do_not_deadlock`（两个独立进程，60 个重叠键逆序）。
- **锁冲突不留裸 500**：`lock_timeout`（`APP_LOCK_TIMEOUT_MS`，默认 8000ms）到点或数据库判定死锁时，
  整份事务回滚并返回 503 `IMPORT_RETRYABLE_CONFLICT` + `Retry-After`，用同一文件重试即可
  （`test_advisory_locked_file_returns_retryable_503_then_retry_succeeds`）。
- **数据库层兜底**：`import_batch` 上有部分唯一索引
  `(org_id, source_type, file_sha256) WHERE status='committed' AND is_forced=false AND deleted_at IS NULL`，
  业务层判断失效时仍不会产生两条同文件批次；命中时返回 409（能定位原批次就给
  `FILE_ALREADY_IMPORTED` 与原批次 id，否则给 `IMPORT_CONFLICT`）。
- **锁等待超时**：`lock_timeout` 到点即失败并回滚，不无限阻塞请求。
- **失败口径（两种，可共存的）**：`on_error=abort`（默认）整份回滚、库里无残留；
  `on_error=skip` 提交有效行、失败行留痕，批次为 `partial`/`failed`，可导出错误行后重试。
  两种口径下 `force_reason` 不合规、文件缺列、自然键重复都在写库前失败。
- **超时 / 重试**：导入接口是幂等写，调用方 5xx 或超时后**直接重试同一文件**是安全的：
  第二次要么拿到 409（说明已成功），要么继续做行级判重；partial/failed 批次不拦重试。
- **软删除**：`deleted_at` 非空的业务行视为不存在，重导会重建一行并改登记 `target_id`。

## 七、与其它工单的对接点

- 本单不依赖其它工单；`member_company` 只是演示用目标表，接入真实清洗产物时在
  `app/sources.py` 增加一条 `SourceSpec`（列映射 + 自然键 + 必填列 + 整数列）即可，
  幂等引擎与迁移无需改动。
- 需要与清洗管线（S2-IMP 其他工单）串起来时，把清洗后的 CSV 交给本服务的 `POST /imports`，
  `source_type` 用同一命名，即可共享同一张 `import_external_ref` 幂等登记表。
- 权限与审计：`created_by` 由网关注入的登录用户填写，本单不自建鉴权（属权限底座其它工单）。

## 八、验收对照

| 验收 | 具名用例 | 证据 |
| --- | --- | --- |
| 1. 不带 force 重复上传同一文件返回 409 与原批次 id | `test_file_level_idempotency.py::test_duplicate_upload_returns_409_with_original_batch`、`::test_409_is_idempotent_across_repeated_attempts` | `evidence/tests.txt`、`evidence/demo-run.txt` 第 2 段 |
| 2. 带 force 连导两次，第二次 created/updated 均为 0 | `test_file_level_idempotency.py::test_force_reimport_twice_second_run_is_all_unchanged` | `evidence/tests.txt`、`evidence/demo-run.txt` 第 4 段 |
| 3. 只改 1 行 1 个字段，仅该行 action=update | `test_row_level_idempotency.py::test_single_field_change_updates_only_that_row` | `evidence/tests.txt`、`evidence/loop.txt`、`evidence/demo-run.txt` 第 5 段 |
| 4. 迁移 upgrade/downgrade 可执行、pytest 全绿 | `test_migration.py`（3 条）+ 全量套件 | `evidence/migration.txt`、`evidence/schema.txt`、`evidence/tests.txt` |

工单要求之外的加固（同在本仓库内可复跑）：两个独立进程并发导同一文件
（`test_concurrency.py`、`evidence/concurrency.txt`）、自然键逆序并发不死锁
（`test_two_files_with_reversed_key_order_do_not_deadlock`）、锁超时返回可重试 503
（`test_advisory_locked_file_returns_retryable_503_then_retry_succeeds`）、历史遗留业务行接管
（`test_legacy_business_row_without_ref_is_adopted`）、软删除后重导重建
（`test_soft_deleted_business_row_is_recreated_on_reimport`）、部分失败可重试与错误行 CSV 导出
（`test_partial_import.py`、`evidence/demo-run.txt` 第 7 段）、异常输入不产生裸 500 且信封统一
（`tests/test_bad_inputs.py`：超长文本、NUL、int4 溢出、CSV 单字段超限、非法 UUID/缺 file）。
