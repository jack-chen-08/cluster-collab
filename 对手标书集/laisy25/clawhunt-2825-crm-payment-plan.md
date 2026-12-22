# S2-CRM-024 回款计划期次合计校验、回款状态派生与开票状态流转

会员空间平台 · Stage ii 数据与权限底座 · CRM 核心对象。本仓库只实现本单范围：
回款计划期次的**合计校验**、**回款状态派生纯函数**、**核销**与**开票状态流转**；
合同、身份、会员等对象来自其它工单，本仓库用最小实现 + 接口桩占位（见「对接点」）。

- 后端：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16
- 金额：一律整数「分」，源码内无浮点字面量、无真除法（`tests/test_integer_only.py` 静态扫描断言）
- 配置：只从环境变量读取，仓库不含任何连接串与密钥

## 目录

```
crm/validation/payment_plan.py   合计校验 + 期次序列校验 + derive_payment_status（交付物）
crm/state/invoice.py             开票状态机（4 条合法边，非法 409）
app/models/payment_plan.py       crm_payment_plan / crm_contract 表模型
app/services/payment_plan_service.py  写路径：行锁 + 快照校验 + 落库
app/api/payment_plans.py         接口
migrations/versions/2825a1_payment_plan.py  Alembic 迁移
tests/                           参数化单测 + 接口测试（真 PostgreSQL）
tools/pg_live_check.py           真库冒烟（迁移 + 合计校验 + 核销 + 开票）
tools/http_demo.py               起真 HTTP 服务跑一遍主流程
```

## 状态表

### 回款状态（派生，非人工维护）

`derive_payment_status(plan, today, grace_days=None)` 判定顺序如下，顺序即规则：

| 顺序 | 条件 | 结果 |
| --- | --- | --- |
| 1 | 当前 `status == written_off` | `written_off`（保持不变，后续到账也不改） |
| 2 | 应收为 0，或实收 ≥ 应收 | `paid` |
| 3 | 未结清且 `today > due_date + 宽限天数` | `overdue` |
| 4 | `0 < 实收 < 应收` | `partial` |
| 5 | `today >= due_date` 且实收 = 0 | `due` |
| 6 | 其余 | `pending` |

宽限天数取环境变量 `CRM_PAYMENT_GRACE_DAYS`（默认 7）。到期当天是 `due`，
到期 +7 天仍是 `due`，到期 +8 天才转 `overdue`（`tests/test_derive_payment_status.py`
覆盖到期前、到期当天、第 7 天、第 8 天、部分回款、超收、跨月、闰年共 24 条参数化用例）。

### 开票状态机

| 当前 | 动作 | 目标 |
| --- | --- | --- |
| `not_invoiced` | `apply` | `applied` |
| `red_reversed` | `apply` | `applied`（红冲后可再次申请） |
| `applied` | `issue` | `invoiced` |
| `invoiced` | `red_reverse` | `red_reversed` |

其余组合一律 409 `CRM_INVOICE_INVALID_TRANSITION`。`issue` 时 `invoice_no` 必须是
8 位或 20 位纯数字（10 位等其它长度 422 `CRM_INVOICE_NUMBER_INVALID`），
`invoice_date` 不晚于今天（否则 422 `CRM_INVOICE_DATE_INVALID`）。

## 接口

| 方法 | 路径 | 权限码 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/crm/contracts/{contract_id}/payment-plans` | `crm.payment.read` | 列出未删除期次，带 `plan_total_fen` / `diff_fen` |
| POST | `/api/crm/contracts/{contract_id}/payment-plans/bulk` | `crm.payment.write` | 批量建期次（与已有期次合并校验） |
| PUT | `/api/crm/contracts/{contract_id}/payment-plans` | `crm.payment.write` | 整份替换（重新分期：删旧 + 建新，一次校验） |
| PATCH | `/api/crm/payment-plans/{id}/amount-due` | `crm.payment.write` | 改应收金额（合计仍须相等） |
| DELETE | `/api/crm/payment-plans/{id}` | `crm.payment.write` | 软删除期次（剩余仍须连续且合计相等） |
| PATCH | `/api/crm/payment-plans/{id}/due-date` | `crm.payment.write` | 改到期日（区间 + 不递减校验），改完立即重算状态 |
| POST | `/api/crm/payment-plans/{id}/receipts` | `crm.payment.write` | 登记到账，登记后立即重算状态 |
| POST | `/api/crm/payment-plans/{id}/write-off` | `crm.payment.write_off` | 核销：只允许 `overdue`，成功后 `written_off` |
| POST | `/api/crm/payment-plans/{id}/invoice` | `crm.payment.write` | 开票流转 `apply` / `issue` / `red_reverse` |
| POST | `/api/crm/payment-plans/refresh-statuses` | `crm.payment.write` | 日终批量刷新（与接口同一个纯函数） |

响应统一信封：`{"success":true,"data":...,"error":null}`；
错误：`{"success":false,"data":null,"error":{"code":"...","message":"...","details":{...}}}`。

## 校验规则

1. **合计**：同一合同未删除期次的 `amount_due_fen` 之和必须等于合同 `amount_fen`，
   差 1 分也拒绝：422 `CRM_PAYMENT_SUM_MISMATCH`，
   `details = {contract_amount_fen, plan_total_fen, diff_fen, delta_fen}`。
   `diff_fen` 是差额绝对值（验收要求「相差 1 分时 diff_fen=1」，两个方向都成立），
   `delta_fen` 保留方向（正数 = 期次合计大于合同金额）。
2. **期次号**：从 1 开始连续、不重复，否则 422 `CRM_PAYMENT_PERIOD_SEQUENCE`。
3. **到期日**：随期次号不递减（允许相等），否则 422 `CRM_PAYMENT_DUE_DATE_ORDER`；
   且必须落在 `[start_date - 30 天, end_date + 90 天]`，否则 422
   `CRM_PAYMENT_DUE_DATE_OUT_OF_RANGE`（`details` 带 `lower_bound` / `upper_bound`）。
4. **写路径原子性**：先 `SELECT ... FOR UPDATE` 锁合同行，再用「写后快照」做整体校验，
   校验通过才改实体；失败时事务里没有任何脏写（`test_plan_sum_validation.py`
   的 `test_failed_bulk_create_writes_nothing` 断言）。

## 环境变量

| 变量 | 默认 | 用途 |
| --- | --- | --- |
| `DATABASE_URL` | 无（必填） | PostgreSQL 连接串，例 `postgresql+psycopg://postgres@127.0.0.1:5488/crm2825` |
| `TEST_DATABASE_URL` | 无（必填） | 测试库连接串，跑 pytest 用 |
| `APP_ENV` | `dev` | `dev` / `test` 时允许用 `X-Request-Date` 注入业务「今天」；生产忽略该头 |
| `CRM_PAYMENT_GRACE_DAYS` | `7` | 逾期宽限天数，每次调用现读，改完立即生效 |
| `CRM_PAYMENT_DUE_LEAD_DAYS` | `30` | 期次到期日允许早于合同开始的天数 |
| `CRM_PAYMENT_DUE_LAG_DAYS` | `90` | 期次到期日允许晚于合同结束的天数 |
| `CRM_PAYMENT_WRITE_SCOPE` | `crm.payment.write` | 期次/开票写权限码 |
| `CRM_PAYMENT_WRITE_OFF_SCOPE` | `crm.payment.write_off` | 核销权限码 |

## 运行与测试

准备一个 PostgreSQL 16 库（本机验证用的是一次性实例，端口 5488）：

```bash
export DATABASE_URL="postgresql+psycopg://postgres@127.0.0.1:5488/crm2825"
export TEST_DATABASE_URL="$DATABASE_URL"
python -m pip install -r requirements.txt
python -m alembic upgrade head
python -m pytest
```

单文件重跑某一组用例：

```bash
python -m pytest tests/test_derive_payment_status.py -v
python -m pytest tests/test_plan_sum_validation.py -v
python -m pytest tests/test_write_off.py tests/test_invoice_flow.py -v
```

接口冒烟（不需要 TestClient，起真 uvicorn 打回环，脚本内 `trust_env=False`）：

```bash
python tools/pg_live_check.py     # 真库：迁移 + 合计校验 + 核销 + 开票
python tools/http_demo.py         # 真 HTTP：建期次 -> 到账 -> 核销 -> 开票
```

## 对接点（依赖其它工单，本单用桩）

1. **S2-IAM（身份/角色/数据范围）**：`app/api/deps.py` 的 `get_principal` 用请求头桩
   （`X-Acting-Agent-Id` / `X-Acting-Org-Id` / `X-Acting-Scopes`）。IAM 交付后替换为
   token 解析即可，路由只依赖 `Principal.scopes`，不感知来源；401/403 的 code 与
   `details.required_scope` 已稳定，可直接对接。
2. **S2-CRM 合同对象**：`crm_contract` 表是本仓库的最小实现（编号、金额、起止日期）。
   若客户合同表由其它工单提供，只需保证 `validate_plan_set` 拿到的对象有
   `amount_fen` / `start_date` / `end_date` 三个字段，其余不用改。
3. **日终批量刷新**：另一个工单的调度器只需 `import crm.validation.payment_plan` 并调用
   `derive_payment_status(plan, today)`，或调用 `POST /payment-plans/refresh-statuses`
   （该接口内部就是同一函数，返回 `scanned` / `changed` / `counts`，可幂等重试）。
4. **到账登记（收款单）**：本单提供 `POST /payment-plans/{id}/receipts` 作为登记入口；
   若由回款/收款单工单驱动，调用同一服务函数 `register_receipt` 即可。

## 验收对照

| 验收原文 | 用例 |
| --- | --- |
| derive_payment_status 有 ≥12 条参数化用例覆盖宽限期边界与部分回款 | `tests/test_derive_payment_status.py`（24 条 parametrize + 4 条性质用例） |
| 合计相差 1 分时批量建期次 422，details.diff_fen=1 | `tests/test_plan_sum_validation.py::test_bulk_create_short_by_one_fen_returns_422_with_diff` |
| pending 期次核销 409；overdue 核销后 written_off | `tests/test_write_off.py::test_write_off_pending_returns_409`、`test_write_off_overdue_sets_written_off` |
| 开票合法/非法流转；issue 时 10 位号码 422 | `tests/test_invoice_flow.py`（全链路 + 8 条非法流转 + 6 种非法号码） |

## 已知取舍

- `due_date` 允许相等（多期同日到期是真实场景），只禁止递减。
- 一次批量建期次后合计已等于合同金额，因此「再补一期」必然 422；重新分期请用
  `PUT /contracts/{id}/payment-plans` 整份替换，避免用户被规则卡死。
- 超收（实收 > 应收）按 `paid` 处理，多出的金额不在本单冲抵其它期次。
- 开票与回款状态解耦：开票流转不改 `status`，红冲也不会把已 `paid` 的期次改回。
