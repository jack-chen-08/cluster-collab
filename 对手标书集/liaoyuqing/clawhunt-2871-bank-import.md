# 银行到账流水导入与多模板字段映射

会员空间平台财务模块的银行到账流水导入服务：把不同银行导出的 CSV / XLSX 对账单，按可配置模板映射成统一字段，只取贷方（收款）记录，金额以「分」为整数入库，并按（收款账户, 银行流水号）幂等去重。

订单编号 2871 · 交付版本 v1。

## 1. 能力概览

- 两种文件类型：CSV（可配置编码，默认 `utf-8-sig`）与 XLSX（openpyxl 只读流式读取）。
- 三种借贷方向识别方式：
  - `split_columns`：借方金额、贷方金额分列；
  - `signed_amount`：单列金额，正负号表示方向；
  - `flag_column`：单列金额 + 借贷标志列（如 `贷/借`、`C/D`、`CR/DR`、`收入/支出`）。
- 只导入贷方：借方行计入 `debit_skipped_count`，不落库。
- 金额一律走 `Decimal` 转「分」，全链路 `int`，拒绝 `float` 入参（`parse_amount_to_cents` 直接抛 `AmountError`）。
- 幂等去重：唯一键 `(org_id, account_no, bank_serial_no)`，同文件内重复与库内已存在都计入 `duplicate_count`，新增数由 `INSERT ... ON CONFLICT DO NOTHING RETURNING id` 精确统计。
- 异步导入：`POST` 立即返回 `202` 与批次 id，后台线程池执行解析与写库；批次记录总行数、新增数、重复跳过数、借方跳过数与错误行号/原因。
- 队列有硬上限：并发执行 `BANK_IMPORT_WORKER_THREADS` 个，排队上限 `BANK_IMPORT_MAX_QUEUE`（默认 64）。坑满时 `POST` 立刻返回 `429`（`Retry-After: 30`，响应体带 `capacity`），被拒批次落成 `failed`，不会在内存里无限堆积。
- 错误行不阻断整体导入：单行解析失败记入 `errors`（行号 + 原因），其余行继续。

## 2. 运行环境

| 组件 | 版本 |
| --- | --- |
| Python | 3.11 及以上（实测 3.11.9） |
| PostgreSQL | 16（实测 16.16），需 pgvector 扩展（实测 0.8.7） |
| 依赖 | 见 `requirements.txt` |

核心依赖版本（实测）：`fastapi 0.115.6`、`sqlalchemy 2.0.36`、`alembic 1.14.0`、`psycopg 3.2.3`、`uvicorn 0.34.0`、`python-multipart 0.0.29`、`openpyxl 3.1.5`、`pydantic 2.10.4`、`httpx 0.27.2`、`pytest 8.4.2`。

## 3. 安装

```powershell
cd bank-import
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## 4. 配置（只读环境变量）

| 变量 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `BANK_IMPORT_DATABASE_URL` | 是 | 无 | SQLAlchemy 连接串，形如 `postgresql+psycopg://用户:口令@主机:端口/库名` |
| `BANK_IMPORT_WORKER_THREADS` | 否 | `2` | 后台导入线程数（并发执行数） |
| `BANK_IMPORT_MAX_QUEUE` | 否 | `64` | 排队上限；执行中 + 排队超过该值即返回 429 |
| `BANK_IMPORT_MAX_UPLOAD_BYTES` | 否 | `20971520` | 单文件大小上限（20 MiB） |
| `BANK_IMPORT_MAX_ERRORS_KEPT` | 否 | `200` | 批次记录保留的错误明细条数上限 |

```powershell
$env:BANK_IMPORT_DATABASE_URL = "postgresql+psycopg://<用户名>:<口令>@<主机>:<端口>/<库名>"
```

## 5. 初始化数据库

```powershell
python -m alembic upgrade head
python scripts/seed_templates.py --org-id 11111111-1111-4111-8111-111111111111
```

迁移会创建三张表：`bank_statement_templates`（模板）、`bank_import_batches`（导入批次）、`bank_transactions`（到账流水），并要求 `vector` 扩展（pgvector 已装时自动创建）。种子脚本幂等，重复执行只更新模板内容。

## 6. 启动服务

```powershell
python -m uvicorn app.main:app --port 8000
```

`GET /healthz` 返回 `{"status":"ok","import_queue":{"capacity":64,"active":0,"workers":2}}` 表示服务就绪，并暴露队列容量与在跑数量，便于外部限流判断；启动时会把上次残留的 `pending` 批次重新入队（队列满则留在 `pending`，下次启动再补）。

## 7. 接口

### 7.1 创建导入批次

`POST /api/finance/bank-imports`（`multipart/form-data`，返回 `202`）

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `file` | 文件 | `.csv` 或 `.xlsx`，须与模板 `file_type` 一致 |
| `org_id` | UUID | 组织 id |
| `template_code` | 字符串 | 模板编码，如 `lanwan` / `qingsong` |
| `account_no` | 字符串 | 收款账户；模板未配置账户列时必填 |
| `site_id` | UUID | 可选，站点 id |
| `created_by` | 字符串 | 可选，操作人 |

响应体为批次对象，`status` 取值 `pending` / `running` / `succeeded` / `failed`，并含 `total_rows`、`credit_rows`、`new_count`、`duplicate_count`、`debit_skipped_count`、`error_count`、`errors`、`timings_ms`。

队列满时返回 `429`：

```json
{"detail":{"code":"import_queue_full","message":"导入队列已满，请稍后重试","capacity":64,"batch_id":"..."}}
```

### 7.2 查询批次

`GET /api/finance/bank-imports/{batch_id}`：返回同一批次对象；`timings_ms` 含 `parse_ms`、`dedupe_ms`、`insert_ms`、`total_ms`。

`GET /api/finance/bank-imports`：分页列表（`org_id`、`limit`、`offset`）。

`GET /api/finance/bank-imports/{batch_id}/transactions`：该批次写入的流水，`amount_cents` 为整数分，另附 `amount_decimal` 便于核对。

## 8. 模板与样例

| 模板 | 银行 | 文件类型 | 方向识别 | 样例文件 |
| --- | --- | --- | --- | --- |
| `lanwan` | 蓝湾银行 | CSV | 借方金额 / 贷方金额分列 | `samples/lanwan_sample.csv` |
| `qingsong` | 青松银行 | XLSX | 发生额 + 借贷标志 | `samples/qingsong_sample.xlsx` |

两家银行均为虚构名称，样例数据全部为编造。四份样例文件的实际大小（字节，`Get-ChildItem samples` 实测）：

| 文件 | 字节 | 内容 |
| --- | --- | --- |
| `samples/lanwan_sample.csv` | 765 | 蓝湾银行 6 条数据行 + 1 行合计（4 贷 2 借） |
| `samples/lanwan_sample_with_errors.csv` | 506 | 蓝湾格式 4 行，其中 3 行故意造坏（非法日期、非法金额、缺流水号） |
| `samples/qingsong_sample.xlsx` | 5411 | 青松银行 5 条数据行 + 1 行合计（3 贷 2 借） |
| `samples/large_statement_5000.csv` | 538782 | 5000 行性能样例，流水号 `LWPERF000001` 起 |

后两份可由 `python scripts/make_samples.py` 与 `python scripts/gen_large_csv.py` 重新生成，输出内容固定可复现。

### 8.1 蓝湾银行样例（4 贷 2 借）

| 流水号 | 方向 | 金额 | 入库分 |
| --- | --- | --- | --- |
| LW202611010001 | 贷 | 1234.56 | 123456 |
| LW202611020002 | 贷 | 0.01 | 1 |
| LW202611030003 | 借 | 200.00 | 跳过 |
| LW202611040004 | 贷 | 9876.00 | 987600 |
| LW202611050005 | 贷 | 12345.67 | 1234567 |
| LW202611060006 | 借 | 1500.00 | 跳过 |

### 8.2 青松银行样例（3 贷 2 借）

| 交易序号 | 标志 | 发生额 | 入库分 |
| --- | --- | --- | --- |
| QS202611020001 | 贷 | 3000.00 | 300000 |
| QS202611030002 | 借 | -250.00 | 跳过 |
| QS202611050003 | 贷 | 88000.5 | 8800050 |
| QS202611070004 | 贷 | 0.07 | 7 |
| QS202611080005 | 借 | 450.00 | 跳过 |

（每家银行的样例文件中还有一行 `合计` 页脚，按 `skip_row_patterns` 跳过。）

## 9. 逐条验证

### 9.1 自动化测试（真实 PostgreSQL 16）

```powershell
$env:BANK_IMPORT_TEST_ADMIN_URL = "postgresql+psycopg://<管理员>:<口令>@<主机>:<端口>/postgres"
python -m pytest
```

预期输出末行：

```
68 passed in 52.28s
```

测试会新建并最终删除库 `clawhunt2871_test`，不影响既有数据。

用例分两层，可以只跑不连库的那一层（不需要 PostgreSQL，也不需要任何环境变量）：

```powershell
python -m pytest tests/test_money.py tests/test_mapping.py tests/test_jobs.py
```

金额解析（`test_money.py`）、模板映射与方向识别（`test_mapping.py`）、导入队列容量边界（`test_jobs.py`）都是纯函数 / 纯内存对象，不碰数据库、不联网，**零外部依赖**。
连库用例集中在三个文件：`test_api_import.py`（接口与端到端导入）、`test_environment.py`（PostgreSQL 16 / pgvector / 表结构核对）、`test_perf_5000.py`（性能计时），它们由 `tests/conftest.py` 建临时库并跑 Alembic 迁移。

### 9.2 端到端验证（真 HTTP + 真库）

```powershell
$env:BANK_IMPORT_TEST_ADMIN_URL = "postgresql+psycopg://<管理员>:<口令>@<主机>:<端口>/postgres"
python scripts/verify_all.py
```

预期输出（节选，完整见 `docs/checks/verification.log`）：

```
[AC1] 两家银行模板各自导入成功，金额转分逐分正确
  实测: total_rows=6 new_count=4 debit_skipped_count=2 error_count=0 status=succeeded
  [PASS] 蓝湾银行 CSV 金额: {'LW202611010001': 123456, 'LW202611020002': 1, 'LW202611040004': 987600, 'LW202611050005': 1234567}
  实测: total_rows=5 new_count=3 debit_skipped_count=2 error_count=0 status=succeeded
  [PASS] 青松银行 XLSX 金额: {'QS202611020001': 300000, 'QS202611050003': 8800050, 'QS202611070004': 7}
[AC2] 同一文件重复导入新增数为 0
  [PASS] 重复导入: new_count=0, duplicate_count=4
[AC3] 借方记录不被导入
  [PASS] 借方过滤: leaked=[]
[AC4] 5000 行文件 60 秒内完成并留计时日志
  [PASS] 5000 行性能: wall=12968ms
  总计: PASS
```

### 9.3 AC 与判据对照

| AC | 判据 | 命令 | 预期 |
| --- | --- | --- | --- |
| AC1 两种模板各自导入成功、金额逐分正确 | 蓝湾 4 条贷方、青松 3 条贷方的 `amount_cents` 与样例报价完全一致 | `python scripts/verify_all.py` | 4 个 `[PASS]` 金额断言，`AC1: PASS` |
| AC2 重复导入新增数为 0 | 同一文件二次导入 `new_count=0`、`duplicate_count=4` | 同上 | `AC2: PASS` |
| AC3 借方不导入 | 4 个借方流水号均不出现在 `bank_transactions` | 同上 | `AC3: PASS`，`leaked=[]` |
| AC4 5000 行 < 60s | 端到端耗时与 `timings_ms` 均小于 60000ms | 同上 | `AC4: PASS`，`wall=12968ms` |

证据文件：`docs/checks/verification.log`（端到端全过程）、`docs/checks/ac-states.log`（AC 汇总）、`docs/checks/perf-5000.log`（性能用例计时）。

## 10. 目录结构

```
bank-import/
  app/
    api/finance.py        导入与查询接口
    services/money.py     金额转分（Decimal，禁 float）
    services/parsing.py   CSV / XLSX 读取与行号
    services/mapping.py   模板映射、方向识别、坏行上报
    services/importer.py  批次执行、去重、批量写入、计时
    services/jobs.py      后台线程池（带排队上限与非阻塞拒绝）
    models.py             三张业务表
    schemas.py            响应模型
  alembic/                迁移脚本
  seeds/                  两家银行模板定义
  samples/                样例对账单
  scripts/                种子、样例生成、端到端验证
  tests/                  接口 / 映射 / 金额 / 环境 / 性能用例
  docs/checks/            实跑证据
```

## 11. 已知边界

- 只处理贷方（收款）流水；退款、冲正等需要人工判断的场景不在本单范围。
- 去重依赖银行流水号；若某家银行不提供流水号，该模板必须配置其它唯一列，否则整行报错并计入 `errors`。
- 单文件上限 20 MiB（可配置）；超大文件需按银行导出器分批导出。
- 后台执行使用进程内线程池，并发数 `BANK_IMPORT_WORKER_THREADS`（默认 2）、排队上限 `BANK_IMPORT_MAX_QUEUE`（默认 64）；满载时 `POST` 返回 429 并把批次标 `failed`，需稍后重传。服务重启时把 `pending` 批次重新入队；`running` 中断的批次会转为 `failed` 并记录原因。
- 单行错误最多保留 `BANK_IMPORT_MAX_ERRORS_KEPT`（200）条明细，超出部分只计数值。
- 流水状态目前写入 `unmatched`，「智能匹配应收」在后续版本实现。
