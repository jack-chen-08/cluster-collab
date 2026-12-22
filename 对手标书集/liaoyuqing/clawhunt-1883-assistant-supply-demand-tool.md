# clawhunt-1883 · 会员供需需求与商机进展查询工具

会员空间平台「员工 AI 助手入口」的一个**只读**工具 `match_lookup`：回答
「有没有会员企业在找做跨境物流的服务商」「示例科技提的融资对接需求进展到哪了」这类问题。

- 三种查询模式：搜需求 / 搜供给 / 查商机进展
- 会员设为「仅对接专员可见」的需求，只返回给有对接专员权限的用户（SQL 层隔离）
- 返回体里**不含任何联系方式**（手机号 / 邮箱 / 微信号），用户索要时改为引导走对接流程
- 不写任何业务表：只读守卫在 SQL 下发前拦截所有 INSERT / UPDATE / DELETE / DDL

---

## 1. 运行环境与依赖

| 项 | 要求 | 说明 |
| --- | --- | --- |
| Python | 3.11+ | 实测 3.11.9 |
| FastAPI / SQLAlchemy / Pydantic / Alembic | 见 `requirements.txt` | 全部为公开包，无任何向境外发送数据的第三方 SDK |
| PostgreSQL 16（pgvector） | **可选** | 生产部署用；本仓库默认跑内存 SQLite，不装数据库也能验完所有验收项 |
| Redis | **不需要** | 本工具是只读查询，不涉及缓存写入与队列 |
| 任何密钥 / 账号 | **不需要** | 配置只从环境变量读（见 `.env.example`），代码里没有内嵌凭据 |

安装：

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

预期输出：以 `Successfully installed` 结尾，无报错。

---

## 2. 三分钟跑通

### 2.1 跑测试（不需要数据库、不需要密钥）

```bash
python -m pytest tests/ -v
```

预期输出（本次实测）：

```
106 passed in 2.52s
```

按验收标准分组跑：

```bash
python -m pytest tests/test_ac1_officer_only_visibility.py -v   # 13 passed  AC1 权限隔离
python -m pytest tests/test_ac2_no_contact.py -v                # 23 passed  AC2 联系方式
python -m pytest tests/test_ac3_stale_days.py -v                # 14 passed  AC3 停滞天数
python -m pytest tests/test_ac4_eight_qa.py -v                  # 12 passed  AC4 八个问答
```

### 2.2 看四个身份的实际差异

```bash
python -m scripts.run_demo
```

预期输出（节选，本次实测）：

```
桩数据规模：{"users": 4, "items": 20, "demands": 12, "supplies": 8, "officer_only": 3, "opportunities": 5, "contact_points": 20}
固定时钟：2026-11-28T12:00:00+00:00

===== 1. 「欧洲专线」在四个身份下的可见性 =====
  member.chen  角色=member_staff     对接专员=False 可见=0 条目=[]
  member.zhao  角色=member_staff     对接专员=False 可见=0 条目=[]
  officer.lin  角色=match_officer    对接专员=True  可见=1 条目=['MD-0003']
  admin.wu     角色=platform_admin   对接专员=True  可见=1 条目=['MD-0003']
```

### 2.3 起 HTTP 服务（接口桩 + 工具端点）

```bash
python -m app.bootstrap
```

启动日志末尾应有 `Uvicorn running on` 与 `Application startup complete`（端口由 `PORT` 环境变量决定，默认 8000）。
随后用本地客户端调工具端点：

```bash
curl -s -H "X-Dev-User: officer.lin" -X POST "$LOCAL_BASE/api/v1/tools/match_lookup" \
     -H "Content-Type: application/json" \
     -d '{"mode":"search_demand","keyword":"欧洲专线"}'
```

> `$LOCAL_BASE` 是本机演示用的基地址（默认 8000 端口），不是交付链接；交付链接只有 `assets[]` 里的那个公开仓库。

### 2.4 生成证据文件

```bash
python -m scripts.render_reports
python -m pytest tests/ -v > reports/pytest.log
```

产物落在 `reports/`：`qa-transcript.md` / `permission-matrix.md` / `demo-output.log` / `ac-evidence.md` / `pytest.log`。

### 2.5 数据库迁移（接真实 PostgreSQL 时）

```bash
export DATABASE_URL="postgresql+psycopg://<user>:<password>@<host>:5432/<db>"
alembic upgrade head
```

连接串只从环境变量读，仓库里没有默认口令。`tests/test_migration.py` 会在临时库上真跑一次迁移，
再与模型的表结构逐列比对，防止迁移与模型漂移。

---

## 3. 工具契约

### 3.1 参数

| 参数 | 类型 | 必填 | 边界 | 说明 |
| --- | --- | --- | --- | --- |
| `mode` | enum | 是 | `search_supply` / `search_demand` / `opportunity_status` | 搜供给 / 搜需求 / 查商机进展 |
| `keyword` | string | 否 | 2–50 字 | 匹配标题、摘要、企业名 |
| `industry` | string | 否 | 行业字典编码 | 见 `GET /api/v1/match/dictionaries` |
| `status` | string | 否 | 供需模块状态字典编码 | 需求与供给的状态集合不同（`expired` 只属于供给） |
| `limit` | int | 否 | 1–15，默认 8 | 超出直接报错，不静默截断 |

约束：`opportunity_status` 不接受 `industry` / `status`；三种筛选（`keyword` / `industry` / `status`）
至少要给一个，避免整表扫读，全空时返回 `422 INVALID_ARGUMENT`。

### 3.2 返回

条目（需求 / 供给）：

```json
{
  "item_code": "MD-0002",
  "kind": "demand",
  "company_name": "青禾供应链",
  "summary": "需要覆盖新马泰的跨境物流服务商，月均 300 票，含清关与末端派送。",
  "industry": {"code": "cross_border_logistics", "label": "跨境物流"},
  "status": {"code": "matching", "label": "撮合中"},
  "published_at": "2026-11-15T18:00:00+08:00",
  "contact_officer_role": "match_officer",
  "visibility": "member"
}
```

商机进展：

```json
{
  "opportunity_code": "OPP-2026-0001",
  "company_name": "示例科技",
  "stage": {"code": "in_due_diligence", "label": "尽调排期"},
  "last_activity": {"at": "2026-11-26T23:00:00+08:00", "note": "已完成两家候选机构的初步尽调，估值区间仍在磋商。"},
  "next_step": "安排第三家机构面谈并补齐财务预测。",
  "stale_days": 2,
  "owner_role": "match_officer",
  "stale_level": "normal"
}
```

**停滞天数口径**（同时写在返回体 `stale_days_definition` 字段里）：

> 停滞天数 = 业务时区（UTC+8）当天的日期 − 最近动态在业务时区下的日期（自然日，向下取整）

按自然日而不是按小时；时钟回退（最近动态晚于今天）时按 0 处理，不出现负数。
---

## 4. 三条设计上必须知道的取舍

### 4.1 权限在 SQL 层，不在显示层

无对接专员权限时，`visibility='officer_only'` 的条件直接进 `WHERE`，而不是「查出来再隐藏」。
两个原因：隐藏行会吃掉 `limit`（第一页要 8 条实际只回 5 条）；总数会泄露隐藏条目的数量。

`tests/test_ac1_officer_only_visibility.py` 里两条对照：
`test_visibility_filter_is_in_sql_not_post_filter` 把编译后的 SQL 打出来断言；
`test_limit_not_eaten_by_hidden_rows` 断言会员可见需求恰好 9 条（12 − 3）。

角色只能**降级**：`role=match_officer` 由会员发起会 403 `role_escalation_denied`；
角色头里自称 `is_match_officer=true` 但角色族不是专员时，该标记被忽略。

### 4.2 联系方式的兜底是结构，不是正则

字段白名单比正则可靠：条目与商机的返回字段各是一个固定集合，
`tests/test_ac2_no_contact.py` 断言集合**完全相等**，多一个字段即失败。
正则只做第二道闸：命中即 `CONTACT_LEAK_BLOCKED`，不静默替换成掩码。

**已知边界**：微信号只在带上下文提示词（微信 / wechat / weixin / vx / wx）或 `wxid_` 前缀时识别。
一个光秃秃的字母数字串与订单号无法区分，强行识别会把正常业务标识判成微信号，
所以不猜裸串——这一条写在 `docs/ac-evidence.md` 的 AC2 段落里，不藏。

### 4.3 停滞天数必须用业务时区

桩数据里 瀚海新材 的最近动态是 `2026-11-27T16:00Z`：
UTC 看是 11-27（差 1 天），业务时间已经是 11-28 00:00（差 0 天）。
`test_utc_based_calculation_would_differ_for_boundary_case` 专门反证这一点——
按 UTC 算会多报一天，这条用例让口径不能被悄悄改回 UTC。

另一个坑：PostgreSQL 的 `timestamptz` 读出来带时区，SQLite 读出来是 naive。
naive 值直接 `astimezone()` 会按**宿主机本地时区**解释，同一份数据换台机器就差一天。
`app/timeutil.py` 统一规定「库里存 UTC，读出的 naive 一律视为 UTC」。

---

## 5. 目录结构

```
app/
  bootstrap.py        装配运行时（建表 + 灌桩数据 + 固定时钟）
  main.py             FastAPI：工具端点 + 供需/商机接口桩端点
  service.py          match_lookup 核心（参数校验、组装返回、出口脱敏闸门）
  tool_registry.py    工具注册与 JSON Schema（只读声明随注册下发）
  iam.py              身份与角色（S2-IAM 接口桩），角色只能降级
  privacy.py          手机号 / 邮箱 / 微信号识别与脱敏
  timeutil.py         时间归一（naive 视为 UTC）
  dictionaries.py     行业 / 状态 / 商机阶段字典
  demo_identity.py    四个演示身份的 claims
  qa.py               8 个虚构问答的用例定义与执行
  db/
    base.py           业务表统一列（id/org_id/site_id/created_at/created_by/updated_at/deleted_at）
    models.py         四张表的模型
    seed.py           20 条供需（12 需求 + 8 供给）+ 5 个商机
    fake_contacts.py  联系方式的生成规则（仓库里不落字面号码）
    readonly.py       只读守卫（SQL 下发前拦截写语句）
    session.py        会话工厂（内存 SQLite 用 StaticPool 复用连接）
  repositories/
    match_repo.py     只读仓储（租户范围 + 软删除 + 可见性，全在 SQL 层）
migrations/           Alembic：0001_initial 建四张表
scripts/
  run_demo.py         四身份对比 + 商机进展 + 联系方式请求的实际返回
  render_reports.py   生成 reports/ 下的证据文件
tests/                106 个用例，按验收标准分文件
docs/ac-evidence.md   四条验收标准的逐条证据索引
reports/              测试日志与运行记录
```

---

## 6. 与真实模块的对接点（依赖 S3-MATCH / S2-IAM）

本单按需求原文「先用接口桩」，两处都是**明确的替换点**，不是散落在代码里的 mock：

| 对接点 | 目前 | 换成真实模块时改哪里 |
| --- | --- | --- |
| 供需、匹配与商机（S3-MATCH） | `app/repositories/match_repo.py` 直查本库，HTTP 形态由 `app/main.py` 的 `/api/v1/match/*` 暴露 | 把仓储方法换成 HTTP 客户端；`MATCH_MODULE_MODE` 从 `stub` 改 `http`，`MATCH_MODULE_BASE_URL` 指真实地址 |
| 身份、角色与数据范围（S2-IAM） | `app/iam.py` 从 claims 构造 `Identity`；演示环境用请求头 `X-Dev-User` 映射固定 claims | 把 `app/main.py` 的 `build_identity` 换成网关解析会话令牌后的 claims；`IAM_MODE` 改 `http` |
| 字典 | `app/dictionaries.py` 内置，HTTP 形态 `GET /api/v1/match/dictionaries` | 改从 S3-MATCH 字典接口拉取，`status_codes_for(kind)` 的签名不变 |

工具层只依赖 `Identity` 与仓储接口，两处替换都不改 `service.py` 与测试。

---

## 7. 数据全是虚构的

20 条供需与 5 个商机的企业名、摘要、人名均为虚构，不含任何真实个人信息或企业信息；
联系方式的值由 `app/db/fake_contacts.py` 按固定规则生成（173 段 + 递增尾号、保留测试域），
**仓库里不落任何一个字面号码或地址**。
