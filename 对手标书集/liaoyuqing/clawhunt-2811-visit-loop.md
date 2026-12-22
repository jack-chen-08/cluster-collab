# 会员空间平台 · 招商参观闭环（工单 2811）

面向会员空间招商场景的参观预约闭环：顾问在「预约参观」阶段的商机下创建参观预约，
系统同时给前台发一条企业微信、给来访主联系人发一条带访客码的短信；
前台在自己的工作台看到当天预约并核销访客码、标记参观完成；取消预约后访客码立即失效。
全部业务数据为虚构演示数据。

- 工单：S4-E2E-032（会员空间平台 · 招商闭环：预约参观通知前台与访客码核销）
- 形态：Python 3.11 + FastAPI + SQLAlchemy 2 + Alembic + PostgreSQL 16
- 页面：`/front-desk/visits`（服务端渲染，TDesign 视觉规范）
- 验收：4 条 AC 全部有自动化用例，企业微信/短信以本地桩收件箱取证

## 1. 目录结构

    app/
      main.py            应用装配（配置、引擎、路由、错误信封、时钟注入）
      config.py          六个必需环境变量，缺失或非法直接失败
      clock.py           时钟抽象（生产 SystemClock，测试/演示 FrozenClock）
      models.py          opportunity / visit_reservation / visit_visitor / visitor_code /
                         notification / stub_message / opportunity_timeline
      services/visits.py 创建、核销、完成、取消、当天列表、时间线
      services/notifications.py 通知编排与幂等
      services/timeline.py 商机时间线事件与展示文案
      adapters/          企业微信桩、短信桩、模板渲染
      api/json_api.py    JSON 接口
      api/pages.py       前台工作台页面（登录、列表、核销、完成、取消）
      templates/         Jinja2 模板
    migrations/          Alembic 迁移（0001 初始结构）
    fixtures/actors.json 五个虚构账号（顾问、前台、接待人、邻站点顾问、同站点非负责人）
    tests/               pytest + httpx + Playwright 用例
    scripts/             演示数据、截图、OpenAPI 导出
    docs/evidence/       真实浏览器截图、演示数据摘要
    docs/checks/         运行报告（环境、测试、页面状态、匿名可读性）

## 2. 运行环境

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| Python | 3.11.9 | 运行与测试 |
| FastAPI | 0.115.6 | HTTP 层 |
| SQLAlchemy | 2.0.36 | ORM，同步 Session |
| Pydantic | 2.10.4 | 请求/响应模型，多余字段一律拒绝 |
| Alembic | 1.14.0 | 迁移，`alembic upgrade head` 后 revision 为 59a89ebc49b9 |
| psycopg | 3.2.3 | PostgreSQL 驱动 |
| PostgreSQL | 16.16 | 事务与约束（服务器同时提供 pgvector 0.8.7，本单表结构未使用向量列） |
| uvicorn | 0.34.0 | 服务进程 |
| pytest / httpx | 8.4.2 / 0.27.2 | 接口与端到端用例 |
| Playwright | 1.64.1 | 前台页面真实浏览器用例与截图 |

本单闭环没有队列与缓存读写，因此未接入 Redis；约定中的 Redis 留给后续需要异步任务或缓存的工单。
所有密钥只从环境变量读取，仓库里没有任何口令、令牌或连接串字面量。

## 3. 六个环境变量

| 变量 | 用途 | 取值要求 |
| --- | --- | --- |
| DATABASE_URL | 数据库连接 | 必须以 `postgresql+psycopg://` 开头 |
| APP_ENV | 运行环境 | dev / test / prod |
| APP_TZ | 业务时区 | IANA 时区，例如 Asia/Shanghai |
| APP_ACTOR_SIGNING_KEY | 账号令牌与表单令牌签名 | 至少 32 个字符 |
| APP_STUB_TOKEN | 读取桩收件箱的令牌 | 至少 16 个字符 |
| APP_VISIT_CODE_WINDOW_HOURS | 访客码有效期半径（小时） | 1 到 12 的整数，本单验收场景用 2 |

缺任意一项启动即报 `ConfigError`，不会回退到代码内默认值（见 `tests/test_config.py`）。

## 4. 启动

    python -m pip install -r requirements.txt
    alembic upgrade head
    python -m uvicorn app.main:app --port 8000

- 健康检查：`GET /healthz` → `{"status":"ok",...}`
- 接口文档：`GET /docs`，或 `python scripts/dump_openapi.py` 导出 `docs/checks/openapi.json`
- 前台工作台：`GET /front-desk/login`，用页面上的「前台·测试乙」进入

## 5. 演示数据与截图

    python scripts/demo_seed.py
    python scripts/shots.py

- `demo_seed.py`：清空业务表后写入 5 条当天预约（待到访、已到场、参观完成、已取消、已过期），
  数字全部虚构，摘要写到 `docs/evidence/demo-state.json`
- `shots.py`：真实 Chromium 打开前台页面，走一遍登录 → 核销 → 完成 → 过期拒绝 → 已取消，
  截图写到 `docs/evidence/`，页面状态写到 `docs/checks/front-desk-states.log`

两条命令都需要先导出第 3 节的六个环境变量，并且数据库已经执行过迁移。

## 6. 测试

| 档位 | 命令 | 依赖 |
| --- | --- | --- |
| 配置守卫（无外部依赖） | `python -m pytest --offline -q` | 无 |
| 接口与业务闭环 | `python -m pytest -q` | 真实 PostgreSQL 16 |
| 追加前台页面用例 | `RUN_E2E=1 python -m pytest -q` | 再加 Chromium |

- 测试进程会自己起一个真实的 uvicorn 服务，用 httpx 走真实 HTTP；每个用例前清空并重跑迁移，
  用例之间互不影响。
- 时间边界用注入的 FrozenClock 拨动，不依赖机器当前时间。
- 汇总末行打印 `AC_COVERAGE AC1=... AC2=... AC3=... AC4=...`，用于肉眼核对每条 AC 的用例数。
- 浏览器用例标记为 `e2e`，默认跳过，只有 `RUN_E2E=1` 才执行。

## 7. 接口一览

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | /healthz | 健康检查 |
| POST | /api/_auth/dev-session | 本地身份桩：用 fixtures/actors.json 的账号换令牌 |
| GET | /api/opportunities/{id} | 商机详情（含阶段） |
| GET | /api/opportunities/{id}/timeline | 商机时间线（预约、核销、完成、取消） |
| POST | /api/opportunities/{id}/visits | 创建参观预约（仅顾问，201） |
| GET | /api/front-desk/visits?date=YYYY-MM-DD | 前台当天预约列表 |
| GET | /api/visits/{id} | 预约详情 |
| POST | /api/visits/{id}/check-in | 核销访客码（仅前台） |
| POST | /api/visits/{id}/complete | 标记参观完成（仅前台） |
| POST | /api/visits/{id}/cancel | 取消预约并吊销访客码 |
| GET | /api/_stubs/{channel}/messages | 查看企业微信/短信桩收件箱（X-Stub-Token） |
| DELETE | /api/_stubs/messages | 清空桩收件箱 |

## 8. 逐条验收对应

| AC | 验收内容 | 实现要点 | 用例 |
| --- | --- | --- | --- |
| AC1 | 企业微信与短信桩各收到 1 条，模板变量正确 | 创建预约时按站点前台账号发企业微信、按主联系人手机号发短信；`notification.dedupe_key` 唯一索引保证重复调用不重发 | `tests/test_ac1_notifications.py`、`tests/test_e2e_flow.py` |
| AC2 | 有效期外核销被拒、期内成功 | 访客码 `valid_from = 预约时间 - N 小时`、`valid_until = 预约时间 + N 小时`，闭区间；边界逐秒对照 | `tests/test_ac2_window.py` |
| AC3 | 取消预约后核销失败 | 取消即把访客码置为 revoked，核销先判预约状态再判码状态，返回 409 `VISIT_CANCELLED` | `tests/test_ac3_cancel.py`、`tests/test_front_desk_page.py` |
| AC4 | 商机时间线出现参观记录 | 预约、核销、完成、取消各写一条时间线事件，带预约单号、来访人、接待人与展示文案 | `tests/test_ac4_timeline.py`、`tests/test_e2e_flow.py` |

页面侧另有 `tests/test_front_desk_page.py`：登录 → 当天列表 → 核销 → 标记完成 → 过期被拒 → 已取消不可核销。

## 9. 关键设计

- **有效期是闭区间**：`[scheduled_at - N 小时, scheduled_at + N 小时]`，两端点都允许核销，
  差 1 秒即拒绝，错误码区分 `VISIT_CODE_NOT_YET_VALID` 与 `VISIT_CODE_EXPIRED`。
- **访客码只存哈希**：库里保存 `sha256(code)` 与掩码（例如 `V****6C29`），明文只经短信桩下发一次，
  创建接口的响应里不返回明文。
- **通知幂等**：每次投递带 `dedupe_key`，数据库唯一索引兜底，重试不会造成「两条企业微信」。
- **时间线跟随事实**：事件里存快照载荷，展示文案在读取时由事件类型与载荷现算，避免文案与状态脱节。
- **身份与数据域**：本地身份桩签发 HMAC 令牌；所有查询强制带 `org_id` / `site_id`，
  跨数据域一律 404，角色不符一律 403。
- **时钟注入**：业务代码不直接调用系统时间，测试与演示可把时钟拨到任意时刻复跑边界。

## 10. 已知边界

- 企业微信与短信是本地桩（写 `stub_message` 收件箱），没有对接真实供应商；接真实通道时只需替换
  `app/adapters/stub_channels.py` 的两个适配器，服务层与模板不变。
- 身份来自 `fixtures/actors.json` 的五个虚构账号，令牌由 `APP_ACTOR_SIGNING_KEY` 派生，
  没有对接统一身份服务；生产接入时替换 `app/auth.py` 的令牌校验即可。
- 前台工作台是服务端渲染页面，没有独立的 React 前端工程；本单验收范围是当天列表与核销动作。
- 通知是同步写桩，没有重试队列与投递回执；真实通道需要补异步重试与失败告警。
- 单进程单实例，未接入 Redis 与分布式锁；同一商机重复预约由数据库唯一索引挡住。
- 演示与测试把时钟固定在 2026-12-05 10:00（北京时间），页面上看到的日期由注入时钟决定。

## 11. 与相邻工单的对接点

| 相邻工单 | 本单里的替身 | 正式接入时替换的地方 |
| --- | --- | --- |
| S2-IAM（统一身份） | fixtures/actors.json 五个虚构账号 + HMAC 令牌（app/auth.py） | 把令牌解析换成 IAM 校验，账号目录换成 IAM 用户接口，其余角色判断不变 |
| S3-SALES（业务员工作台 v1） | 商机数据由测试夹具/演示脚本直接落库，接口契约见 docs/checks/openapi.json | 商机读取换成 S3-SALES 的商机服务，创建入口挂到商机卡详情 |
| 企业微信 / 短信供应商 | app/adapters/stub_channels.py 两个适配器写 stub_message 收件箱 | 换成供应商 SDK，模板变量与 renderer 复用 |
| 门禁访客码 | visitor_code 表 + 9 位码 + sha256 + 有效期窗口 | 换发门禁系统的动态码，核销流程与错误码不变 |

## 12. 交付物

- 用例：`tests/`（AC1-AC4、业务规则与权限、配置守卫、整条闭环、页面浏览器用例）
- 截图：`docs/evidence/01-front-desk-login.png` 至 `06-cancelled-visit.png`
- 运行报告：`docs/checks/00-env.md`、`01-acceptance-matrix.md`、`02-test-run.md`、
  `03-page-states.md`、`04-anonymous-access.md`
- 演示数据与状态：`docs/evidence/demo-state.json`、`docs/checks/front-desk-states.log`