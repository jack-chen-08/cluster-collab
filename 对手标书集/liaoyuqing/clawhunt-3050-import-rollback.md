# 导入批次回滚服务（import rollback）

按批次回滚数据导入结果：新增行软删、更新行按快照恢复、删除行复活、冲突明细入报告，并用「后进先出」守卫拒绝会覆盖更晚批次的回滚。

技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（pgvector 构建）/ psycopg 3。数据库使用真实 PostgreSQL 16 验证，不依赖 SQLite 或内存替身。

## 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/import/batches/{batch_id}/rollback` | 执行回滚，200 返回回滚报告；失败返回 404/409 |
| GET | `/api/import/batches/{batch_id}` | 查看批次状态与回滚时间戳 |
| GET | `/healthz` | 存活检查 |

回滚报告同时写库（`import_rollback_report.report`）并作为响应体返回：

```json
{
  "batch_id": "7ade46b8-b690-41ba-8189-afba383c8bb3",
  "org_id": "68d8ff86-705e-4592-a80d-464a60ed23d7",
  "status": "rollback_partial",
  "soft_deleted": 2,
  "restored": 1,
  "revived": 0,
  "already_deleted": 0,
  "conflicts": [
    {
      "seq": 3,
      "table": "crm_company",
  ...
```

完整示例见 `docs/rollback-report.example.json`，由 `python scripts/demo_rollback.py` 在真实库上生成。

## 回滚规则

**资格判定**（任一不满足即拒绝，且不改批次状态）：

| 场景 | HTTP | code | detail |
| --- | --- | --- | --- |
| 批次不存在或已删除 | 404 | `BATCH_NOT_FOUND` | batch_id |
| 状态 `rolling_back` | 409 | `ROLLBACK_IN_PROGRESS` | status、rollback_started_at |
| 状态不属于 `committed` / `partially_failed` | 409 | `ROLLBACK_NOT_ALLOWED` | status、rolled_back_at |
| `now > committed_at + IMPORT_ROLLBACK_DAYS`（默认 7 天） | 409 | `ROLLBACK_EXPIRED` | committed_at、rollback_deadline、now、rollback_days |
| 更晚的活跃批次改动同一业务行，或引用本批次新增行 | 409 | `LATER_BATCH_EXISTS` | later_batch_ids、reason、touched_batch_ids、referenced_batch_ids、sample |

**逐条变更处理**：按 `import_change_log.seq` 倒序（后进先出）。

- `op=insert`：`deleted_at = now` 软删，不物理删除；已删则计 `already_deleted` 跳过，保持幂等。
- `op=update`：当前行 `updated_at` 与 `after_snapshot.updated_at` 相等时，用 `before_snapshot` 恢复 `SNAPSHOT_FIELDS` 白名单内字段并还原 `updated_at`；不等则判为导入后被人工修改，跳过并记 `MODIFIED_AFTER_IMPORT` 冲突，`diff` 只列差异字段。更新必须命中 1 行，否则整单失败回滚。
- `op=delete`：按 `before_snapshot` 复活并恢复白名单字段，`updated_at` 复位。
- `import_external_ref`：本批次新登记的键软删；被本批次覆盖的键恢复上一版本 `last_row_hash` / `last_batch_id`。

**状态机**：`committed` / `partially_failed` → `rolling_back` → 无冲突 `rolled_back`，有冲突 `rollback_partial`；过程中未预期异常则整个事务回滚并单独置 `failed`，业务数据保持回滚前状态。

**后进先出守卫**先于任何写操作计算：扫描 seq 更大的活跃批次是否改动过同一业务行（按 `table_name` + `row_id`），或通过 `REFERENCE_COLUMNS` 声明的外键引用本批次新增的行；两者任一命中即拒绝，`later_batch_ids` 同时包含相关批次。

## 目录结构

```
app/config.py              环境变量解析（DSN、回滚窗口）
app/db.py                  引擎与会话依赖
app/models.py              批次、变更日志、外部键、报告、业务表演员
app/importing/snapshot.py  快照白名单、序列化、时间戳与 diff
app/importing/rollback.py  资格判定、LIFO 守卫、逐条回滚、状态收尾
app/importing/stubs.py     上游导入执行器替身：写变更日志与快照（替换点）
app/api/import_batches.py  HTTP 接口
alembic/versions/           初始迁移（六张表与索引）
tests/importing/            pytest：AC1–AC4、LIFO、幂等、失败回滚、迁移
scripts/                    版本取证与示例报告生成
evidence/                   原始 pytest 输出与数据库版本取证
docs/                       回滚报告示例
```

## 依赖与运行

```
pip install -r requirements.txt
```

| 变量 | 必填 | 默认 | 说明 |
| --- | --- | --- | --- |
| `PG16_URL` | 是 | — | SQLAlchemy DSN，`postgresql+psycopg://<user>:<password>@<host>:<port>/<database>`；也可用 `DATABASE_URL` |
| `IMPORT_ROLLBACK_DAYS` | 否 | `7` | 回滚窗口天数，非负整数 |
| `PG16_SCHEMA` | 否 | `public` | 迁移与连接使用的 schema |

凭据只通过环境变量注入，仓库内不含任何口令；`.env.example` 只演示变量名。

```
alembic upgrade head
uvicorn app.main:app --port 8080
```

## 与上游导入执行器的衔接

`app/importing/stubs.py` 是本切片与真实导入器的替换点：正式接线时，导入器在**同一事务**内每写一行业务数据就调用一次 `apply_insert` / `apply_update` / `apply_delete` / `apply_external_ref_upsert`，由这些函数把前后快照写入 `import_change_log` 并维护 `import_external_ref`。批次提交时把 `status` 置为 `committed` 并写 `committed_at`。回滚只依赖这两张表，不反查上游日志。

## 测试

```
python -m pytest tests/importing -v
```

结果：**24 passed**（真实 PostgreSQL 16.16，单次运行 35.41s）。原始输出见 `evidence/pytest.txt` 与 `evidence/pytest-quiet.txt`，数据库版本见 `evidence/pg16-version.txt`（PostgreSQL 16.16，pgvector 0.8.7）。

| 用例 | 覆盖 |
| --- | --- |
| `test_ac1_immediate_rollback.py` | 导入后立即回滚，业务表逐行等于导入前快照，新增行 `deleted_at` 非空，报告计数与落库一致 |
| `test_ac2_manual_edit.py` | 人工改 1 行后回滚：该行保留人工值并进入冲突明细，其余 49 行恢复 |
| `test_ac3_lifo_guard.py` | 更晚批次改动同一行 / 引用本批次新增行，两条子场景均 409 且业务行 `updated_at` 未被触碰 |
| `test_ac4_expired_and_gates.py` | 超期 409、窗口为 0、404、四种非法状态、`rolling_back` |
| `test_rollback_behaviour.py` | LIFO 链 A→B→C 回到 A、重复回滚幂等、已删跳过、删除复活、外部键恢复、事务中途失败置 `failed` 且数据不动 |
| `test_snapshot_unit.py` | 白名单、时间戳序列化、diff |
| `test_migration.py` | 迁移 upgrade/downgrade 在独立 schema 内可逆 |

测试自带 schema（`imp3050_test`），执行前请确保连接账号可建 schema；不会污染业务 schema。

## 已知边界

- 变更日志必须由导入器在同一事务内写入；先提交业务数据再补日志的接入方式无法保证回滚一致。
- LIFO 的「引用」判定依赖 `app/importing/rollback.py` 中的 `REFERENCE_COLUMNS`，新增外键关系时需要同步登记。
- 更新行的恢复以 `updated_at` 相等为前提，因此业务写入必须显式赋值 `updated_at`（不使用数据库触发器或 ORM `onupdate` 隐式刷新）。
- 本切片只做软删：不物理删除任何业务行，也不清理历史变更日志。
- 鉴权、限流与审计由平台网关与上游服务承担，此仓库只暴露内部接口约定。
- pgvector 已在目标库启用并验证，本切片的数据模型未使用向量列。
