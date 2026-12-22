# 租约台账对账 · LeaseLedgerMapper.reconcile()

会员空间平台「历史数据清洗与导入」模块的单工单实现：在租约台账导入后对账，
追加 6 个检查项，输出可下载的「租约台账对账单」xlsx。全部数据为虚构样例。

## 交付物与代码位置

| 交付物 | 文件 |
|---|---|
| reconcile() 钩子（6 个检查项） | `app/lease_ledger.py` |
| 租期重叠检测函数 | `app/overlap.py`（`detect_period_overlaps`） |
| 对账单 xlsx 生成函数 | `app/xlsx_report.py`（`build_ledger_workbook`） |
| 含预埋冲突的虚构样例 | `samples/*.json` + `app/sample_fixtures.py` |
| pytest 测试 | `tests/` |
| HTTP 接口（FastAPI） | `app/api.py` |
| 数据模型与迁移 | `app/models.py`、`migrations/versions/0001_initial_schema.py` |

## 技术栈

Python 3.11+、FastAPI 0.115、SQLAlchemy 2.0（2.0 声明式）、Alembic、PostgreSQL 16（pgvector 镜像）、
openpyxl、pytest。前端不在本单范围。

业务表统一含 `id(UUID)`、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`（软删除）；
金额以「分」存整数（`*_cent`），面积以「0.01 ㎡」存整数（`*_centi_sqm`）；配置与连接串只从环境变量读取。

## 安装

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

## 配置（只从环境变量读）

| 变量 | 必填 | 说明 |
|---|---|---|
| `LEASELEDGER_DATABASE_URL` | 是 | 形如 `postgresql+psycopg://app_user@db-host:5432/member_space`；口令由部署环境密钥注入，不写入仓库 |
| `LEASELEDGER_DB_SCHEMA` | 否 | 独立 schema（默认使用连接 search_path）；多租户共享库时建议指定 |
| `LEASELEDGER_ENV` | 否 | 运行环境标记，默认 `dev` |
| `LEASELEDGER_XLSX_DIR` | 否 | 对账单默认输出目录，默认 `out` |
| `LEASELEDGER_TEST_DATABASE_URL` | 否 | pytest 用库；不设置时退化为临时 SQLite（仅本地快速回归，正式验收请在 PG16 上跑） |
| `LEASELEDGER_TEST_DB_SCHEMA` | 否 | 测试 schema，默认 `lumen3097_test` |

示例见 `.env.example`。

## 数据库初始化

```bash
alembic upgrade head
```

`alembic` 只读取 `LEASELEDGER_DATABASE_URL` / `LEASELEDGER_DB_SCHEMA`。演示脚本 `tools/run_reconcile.py`
会额外执行 `create_all`，方便空库直接跑通（生产以 Alembic 为准）。

## 运行

```bash
# 装载虚构样例 -> 对账 -> 生成对账单（带 unit_inventory）
python tools/run_reconcile.py --xlsx out/lease-ledger-report.xlsx

# 不装载 unit_inventory，验证出租率检查 skipped
python tools/run_reconcile.py --no-inventory --xlsx out/lease-ledger-report-no-inventory.xlsx

# HTTP 接口
uvicorn app.main:app --port 8000
# POST /api/v1/lease-ledger/reconcile  {"batch_no": "BATCH-2024-12-001"}
# GET  /api/v1/lease-ledger/reconcile/{batch_no}
```

## 测试

```bash
python -m pytest -q
# 逐条复现验收条款（AC1-AC4）
python -m pytest -v --no-header -p no:asyncio -k ac1
```

`--no-header` 用于去掉输出里的本机路径，`-p no:asyncio` 用于跳过无关的异步插件告警；不加这两个参数结果一致。

一条命令跑完「pytest + 两轮对账 + xlsx 结构自检」：

```bash
python tools/run_all.py
```

末行 `RUN_ALL OK ...` 表示全部通过。

## 6 个检查项

| # | code | 级别 | 判定 |
|---|---|---|---|
| 1 | `row_conservation` | error | 暂存行数与入库行数一致，租约编号集合与源行号逐行一致，无重复 |
| 2 | `active_unit_count` | error | 导入日当天「在租」单元集合，源文件与入库结果一致 |
| 3 | `amount_totals` | error | 面积合计（0.01 ㎡ 整数）与月租金合计（分）差额都为 0 |
| 4 | `period_overlap` | error | 同一 `unit_code` 的时间区间两两不重叠（含系统内已有租约），列出全部重叠对与区间 |
| 5 | `occupancy_snapshot` | info | 按楼层「在租单元数 ÷ 单元总数」；未上传 `unit_inventory` 时 skipped 并写明原因 |
| 6 | `cross_reference` | warning | ① 工位/办公室合同无对应租约；② 合同已到期但租约仍为在租 |

口径说明：

- **在租**：`status = in_lease` 且 `起始日 ≤ 导入日 < 到期日`（到期日为开区间，当天不算占用）。
- **重叠**：半开区间 `[start_date, end_date)` 两两比较；`terminated` 租约不参与占用冲突判断，其余状态（含 `expired`）参与，
  因为历史占用期与新区间相交同样属于事实冲突。
- **金额/面积**：全链路整数运算（分、0.01 ㎡），只在展示层换算，避免浮点误差。
- **交叉核对**：关联键为合同号 `contract_no`；对应租约按系统内全部有效租约判断（不只本批次），已终止租约视为无对应。

整体结论：任一 error 级检查项 failed → `overall_status = failed`；仅 warning 级 failed → `warning`。

## 对账单 xlsx 结构

| 工作表 | 内容 |
|---|---|
| `汇总` | 批次、导入日、对账时间、6 项检查结论、面积/租金合计（源 vs 入库 vs 差额）、口径说明 |
| `明细-<楼层>` | 按楼层分页的租约明细（编号、单元、租户、类型、起止、状态、面积、租金、合同、源行号）与小计 |
| `重叠冲突` | 每个重叠对：单元、双方租约与区间、状态、来源（本批次/系统内已有）、重叠区间与天数 |
| `交叉核对` | 两类清单：无对应租约的合同、合同已到期但租约在租 |

## 虚构样例中预埋的冲突

| 冲突 | 位置 | 说明 |
|---|---|---|
| 重叠组 1 | `W-3F-012` / `L-2024-0004` 与 `L-2024-0005` | 同批次两条租约 2024-06-01 ~ 2024-12-31 重叠 |
| 重叠组 2 | `O-5F-003` / `L-2024-0008` 与系统内已有 `L-2023-0099` | 新区间与历史批次租约重叠 |
| 相邻不重叠 | `W-3F-003` / `L-2024-0003` 与 `L-2024-0010` | 到期日 == 下一份起始日，不应误报 |
| 交叉核对① | 合同 `C-WS-2024-017` | 工位合同无对应租约 |
| 交叉核对② | 合同 `C-OF-2023-004` / 租约 `L-2024-0007` | 合同 2024-11-30 到期，租约仍 in_lease |

租户名称全部为「示例企业甲/乙/…」，单元与合同编号均为虚构编号，不含任何真实企业或个人信息。

## 对接点（mock）

`app/crm_stub.py` 是依赖工单 S2-CRM 的接口桩：`fetch_contracts()` 目前读本地虚构 JSON，
真实实现时替换为 CRM 合同查询（HTTP 或只读视图同步）并返回同样的 `ContractDraft` 列表即可，
`reconcile()` 的交叉核对逻辑不改。合同数据落 `crm_contract` 表，字段与 CRM 合同对象一一对应。

## 仓库结构

```
app/            配置、模型、对账钩子、重叠检测、xlsx、FastAPI、CRM 桩、样例装载
migrations/     Alembic 环境与初始迁移
samples/        虚构样例：源租约、系统已有租约、单元清单、CRM 合同
tests/          pytest：AC1-AC4、检查项行为、xlsx 结构、HTTP 接口
tools/          run_reconcile.py（CLI）、run_all.py（一键全跑）
```

## 证据与验收记录

- `docs/checks/ac-states.log`：AC1-AC4 逐条「命令 → 实际输出 → 结论 → 证据文件」。
- `docs/checks/logs/`：真实执行日志（pytest 全量与逐条 AC、对账 JSON、Alembic 升级/回滚、PG 版本自检、一键校验），全部 UTF-8。
- `docs/samples/lease-ledger-report.xlsx`：由 `python tools/run_reconcile.py --xlsx docs/samples/lease-ledger-report.xlsx` 生成的对账单样例。

## 合规与边界

- 不引入会向境外发送数据的第三方 SDK；依赖均为本地可离线运行的开源库。
- 不含客户名称、真实企业/个人信息；所有编号与名称均为虚构。
- 单批次对账；`lease` 上 `(org_id, lease_no)` 唯一，跨批次重复导入需先清理旧批次。
- 重叠检测在「同一单元」组内两两比较，适合单批次千行级；更大数据量可改为按起始日排序的扫描线。
- 出租率的单元总数目前统计 `unit_inventory` 全部有效单元；若需排除维修/停用单元，可按 `unit.status` 过滤后扩展。
- 交叉核对依赖合同号；合同号缺失的租约不参与「合同—租约」匹配（会在明细页显示为空）。
