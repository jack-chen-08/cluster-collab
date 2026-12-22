# 会员空间平台 · 招商闭环 E2E：签约后房态改为已租与出租率按工位重算

工单 2819（【S4-E2E-037】）的端到端联调用例与最小可运行服务实现。

本仓库把「签约事件 → 房态置为已租 → 出租率按工位重算 → 重复出租 409 → 房态图已租色」
这条闭环做成一套可重复运行的 FastAPI + PostgreSQL 用例，并提供零依赖离线自检脚本。

## 1. 目录结构

```
app/
  domain/            纯标准库领域逻辑：口径计算 / 冲突判定 / 状态演算
    occupancy.py        出租率口径（rentable / shared 分类，工位聚合）
    conflicts.py        冲突判定（整间 / 工位粒度）
    apply.py            签约与退租的房态演算
  services/          数据库读写层
    room_state.py       房态读取与单房间详情
    metrics.py          出租率指标（驾驶舱与业务看板共用同一实现）
    signing.py          签约处理器（行锁 + 幂等 + 409 冲突）
    termination.py      退租（释放占用，出租率回落）
  ui/room_map.html  房态图页面（供 Playwright 截图用例访问）
  seed.py            楼层与房源构造数据（全部虚构）
  main.py            FastAPI 接口层
alembic/            数据库迁移（0001_init_space_lease_schema）
tests/
  fixtures/floor3_rooms.py   楼层与房源构造数据与期望值
  e2e/                      端到端用例（AC1/AC2/AC3 + 边界）
  ui/test_room_map_shot.py  房态图 Playwright 截图用例（AC4）
  ui/artifacts/             截图产物
scripts/
  offline_selfcheck.py      零依赖离线自检（不需要数据库）
  collect_evidence.py       采集 AC1-AC3 实测证据
  capture_room_map.py       采集 AC4 截图证据
  run_all_tests.bat         一键：离线自检 + 全量 pytest
reports/room-status-run.md  运行报告
docs/evidence/              实测日志与截图
```

## 2. 依赖与运行环境

- Python 3.11+
- PostgreSQL 16（推荐 16.x，本仓库在 16.16 上验证通过）
- 依赖见 `requirements.txt`：fastapi / uvicorn / sqlalchemy 2 / alembic / psycopg / pydantic 2 / httpx / pytest / playwright / pillow

安装：

```bash
pip install -r requirements.txt
python -m playwright install chromium
```

配置：连接串与组织标识**只从环境变量读取**，仓库内没有任何默认口令或服务器地址。

| 环境变量 | 必填 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | 是 | PostgreSQL 连接串，例如 `postgresql+psycopg://<user>:<password>@<host>:5432/<db>` |
| `DEFAULT_ORG_ID` | 否 | 组织标识，缺省 `ORG-001` |
| `REDIS_URL` | 否 | 预留的事件缓存（当前实现不依赖） |
| `E2E_SCHEMA_MODE` | 否 | `alembic`（默认，走迁移）或 `create_all` |

未设置 `DATABASE_URL` 时服务与用例会直接报错退出，不会静默连到任何默认库。

## 3. 运行与测试方法

### 3.1 零依赖离线自检（不需要数据库）

```bash
python scripts/offline_selfcheck.py
```

预期输出（16 项断言全部通过）：

```text
[PASS] 基线：可租工位 300 — rentable_seats=300
[PASS] 基线：已租工位 180 — leased_seats=180
[PASS] 基线：出租率 60.0% — rate=60.0
[PASS] 301 状态 reserved → leased — status=leased
[PASS] 301 到期日 = 合同结束日 — lease_end=2026-12-31
[PASS] 301 租户 = 签约企业 — tenant=CO-SIGN
[PASS] 301 已租工位 8 — leased=8
[PASS] 3F-A 已租 20 → 24 — leased=24
[PASS] 3F-A 只按明细加 4 个工位 — delta=4
[PASS] 全楼已租 192 — leased_seats=192
[PASS] 分母仍为 300（共享空间不计） — denominator=300
[PASS] 出租率 64.0% — rate=64.0
[PASS] 重复出租 301 判定为冲突 — conflicts=[('ROOM_ALREADY_LEASED', '301')]
[PASS] 冲突房间编号为 301 — rooms=['301']
[PASS] 重复出租已租工位判定为冲突 — conflicts=[('ROOM_ALREADY_LEASED', '3F-A', '3F-A-21')]
[PASS] 与可租工位重叠不冲突 — conflicts=0

checks: 16, failed: 0
RESULT: OK
```

### 3.2 全量用例（需要 PostgreSQL）

```bash
# Linux / macOS
export DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:5432/<db>
python scripts/offline_selfcheck.py && python -m pytest -v

# Windows
set DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:5432/<db>
scripts\run_all_tests.bat
```

预期结尾：

```text
======================= 32 passed, 2 warnings in 35.08s =======================
=== EXITCODE 0 ===
```

### 3.3 单独跑某一组

```bash
python -m pytest tests/e2e -v        # AC1 / AC2 / AC3 与边界用例
python -m pytest tests/ui -v         # AC4 房态图截图用例
```

### 3.4 采集 AC 证据与截图

```bash
python scripts/collect_evidence.py    # 产出 docs/evidence/ac-states.log、api-snapshots.json
python scripts/capture_room_map.py    # 产出 docs/evidence/301-leased.png、301-leased-dark.png
```

### 3.5 迁移

```bash
export DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:5432/<db>
alembic upgrade head
alembic current     # 期望：0001_init_space_lease_schema (head)
```

## 4. 接口清单与对接点

| 方法 | 路径 | 说明 | 对接工单 |
| --- | --- | --- | --- |
| GET | `/api/sales/rooms?floor=3` | 房态列表（按楼层过滤，含工位计数） | S3-SALES 业务员工作台 |
| GET | `/api/sales/rooms/{room_code}` | 单房间详情 | S3-SALES |
| POST | `/api/events/contract.signed` | 投递 `contract.signed` 事件（幂等 + 409） | S2-SPACE 空间与租约 |
| POST | `/api/sales/contracts/{code}/sign` | 签约入口（与事件同一条处理路径） | S3-SALES |
| GET | `/api/dashboard/metrics?code=occupancy_rate` | 管理驾驶舱指标 | S3-DASH 管理驾驶舱 |
| GET | `/api/biz/board/metrics?code=occupancy_rate` | 业务看板指标 | S3-SALES |
| GET | `/api/room-map/floors` | 房态图数据源 | 前端房态图 |
| GET | `/ui/room-map` | 房态图页面（Playwright 截图入口） | 前端房态图 |
| POST | `/api/sales/leases/terminate` | 退租（释放占用，出租率回落） | S2-SPACE |

对接点说明：本单按工单允许的方式，用**接口桩 + 本仓库内的最小可运行实现**先行，
没有直接调用其它工单的线上服务。后续集成时，三个对接面按上表替换即可，用例断言不变：

1. `GET /api/sales/rooms` 的返回字段（`room_code`/`status`/`leased_seats`/`available_seats`/`tenant_company_id`/`lease_end`）
   —— 由 S3-SALES 的房态接口提供；本仓库的 `app/services/room_state.py` 是同一口径的参考实现。
2. `GET /api/dashboard/metrics` 与 `GET /api/biz/board/metrics` 的 `occupancy_rate` 指标
   —— 由 S3-DASH 与 S3-SALES 各自提供；本仓库让两者调用**同一个** `occupancy_metric()`，
   所以「双看板一致」在实现层被强制成立，不依赖缓存失效策略。
3. `contract.signed` 事件 —— 由 S2-SPACE 的签约流程发出；本仓库用 `POST /api/events/contract.signed`
   接收，载荷字段见 `app/schemas.py` 的 `SignedEventIn`。

## 5. 口径定义

- 房源类型：`private_office`（整间）、`open_desk_area`（开放工位区，按工位数）；共享空间 `meeting_room` / `lounge` **不计入分母**。
- 房态：`available` / `reserved` / `leased`。
- 出租率 = `leased_seats / rentable_seats`，保留 1 位小数；分子分母都由工位聚合实时算出，不读缓存。
- 整间出租（`whole_room`）按房间容量计工位数；按工位出租（`seats`）只把合同明细里的工位置为已租，房间状态仍是 `leased`。
- 业务表统一含 `id`(UUID) / `org_id` / `site_id` / `created_at` / `created_by` / `updated_at` / `updated_by` / `deleted_at`（软删除字段已建列）。

## 6. 数据与保密

本仓库所有数据都是虚构测试数据：

- 企业：`FICT-CO-001`「虚构会员企业甲」、`FICT-CO-002`「虚构会员企业乙」；
- 场地：`SITE-001`「虚构会员空间场地」；
- 房源编号 `1F-A`、`101`、`301`、`3F-A` 等均为构造数据，不对应任何真实客户。

连接串、口令、令牌一律只从环境变量读取，仓库内不含任何真实凭据；未引入任何向境外发送数据的第三方 SDK。

## 7. 证据文件

| 文件 | 内容 |
| --- | --- |
| `docs/evidence/ac-states.log` | AC1-AC4 逐条实测值（AC / 状态项 / 期望值 / 实测值 / 结论 / 证据文件） |
| `docs/evidence/api-snapshots.json` | 房态与指标接口的原始响应 |
| `docs/evidence/full-test-run.log` | 全量用例真实运行日志 |
| `docs/evidence/collect-evidence.log` | AC1-AC3 证据采集日志 |
| `docs/evidence/capture-room-map.log` | AC4 截图采集日志 |
| `docs/evidence/301-leased.png` | 房态图浅色截图（301 为已租色） |
| `docs/evidence/301-leased-dark.png` | 房态图深色截图（301 为已租色） |
| `tests/ui/artifacts/301-leased.png` | 用例运行产出的截图 |
| `tests/ui/artifacts/301-leased-dark.png` | 用例运行产出的深色截图 |
| `reports/room-status-run.md` | 运行报告（含 3 楼签约前后快照与 409 响应体） |

## 8. 已知边界

- 事件幂等表 `event_receipts` 已建，重复投递同一 `event_id` 会返回 `duplicated=true` 且不重复改房态；
  本单未接入 Redis，事件缓存 TTL 参数（`EVENT_TTL_SECONDS`）仅预留。
- 退租接口 `POST /api/sales/leases/terminate` 是为了让「出租率可逆」这条边界可断言而提供的最小实现，
  不是工单 AC 要求的正式退租流程。
- 本单不包含房态图 UI 改造与真实楼层数据导入，房态图页面是为截图用例准备的最小页面。
