# EVT-09 / EVT-10 · 线下活动管理系统：角色权限、外部分享、审计日志与数据保护

本仓库交付两件事：

- **EVT-09**：活动级角色权限、字段级授权、定向外部分享链接、六类关键操作审计日志；
- **EVT-10**：按留存期清理联系方式的数据保护任务，保留聚合指标与审计记录，留存天数与清理周期可配置。

技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16；前端 React 18 + TypeScript + Vite，界面文字为简体中文，现场与参与者页面按 375 宽竖屏优先设计。

## 目录

```
app/                 FastAPI 应用：权限、分享、导出、审计、留存清理
  security.py        口令散列、令牌摘要、手机号/邮箱脱敏（单点实现）
  perms.py           权限点、角色、字段可见性判定
  deps.py            鉴权与授权依赖（403/404 语义、原因必填）
  audit.py           审计写入与查询（唯一写入入口）
  shares.py          定向分享令牌：摘要存储、主题绑定、过期/撤回校验
  exports.py         导出登记表与 CSV 生成
  retention.py       留存期清理与聚合指标
  api.py             HTTP 接口
alembic/             迁移脚本（0001_init 建 17 张表与审计防改触发器）
tests/               运行于 PostgreSQL 16 的接口级测试（38 例）
stubs/               给其他 EVT 工单调用的接口桩与自检脚本
web/                 React + TypeScript 前端（管理端与三个公开页）
docs/                对接说明与验收日志
```

## 环境变量

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | 是 | `postgresql+psycopg://<用户>:<口令>@<主机>:<端口>/<库名>` |
| `APP_SCHEMA` | 否 | 默认 `evt4571`，迁移与连接都把 `search_path` 固定到该 schema |
| `INTERNAL_TOKEN` | 否 | 内部调用头 `X-Internal-Token` 的比对值；不设则内部接口一律 403 |
| `SEED_DEMO_PASSWORD` | 否 | 演示数据口令，默认 `demo-2026` |
| `SESSION_TTL_HOURS` | 否 | 登录会话有效期，默认 12 小时 |
| `DEFAULT_RETENTION_DAYS` | 否 | 留存天数默认值，默认 30 天 |
| `DEFAULT_CLEANUP_INTERVAL_DAYS` | 否 | 清理周期默认值，默认 7 天 |

数据库连接串只从环境变量读取，仓库内不保存任何真实口令。

## 快速开始

```bash
python -m venv .venv
. .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 1. 建 schema（与其他工单隔离，勿共用 public）
psql "$DATABASE_URL" -c 'CREATE SCHEMA IF NOT EXISTS evt4571'

# 2. 迁移
export APP_SCHEMA=evt4571
alembic upgrade head

# 3. 演示数据（全部虚构）
python -m app.seed --fixture evt09_demo

# 4. 起服务（前端构建产物由同一进程挂载）
cd web && npm ci && npm run build && cd ..
uvicorn app.main:app --host 0.0.0.0 --port 8791
```

服务启动后：`/login` 登录，`/` 为活动列表，`/events/<id>` 为单个活动的权限与审计面板，`/settings` 为数据保护配置；公开页为 `/p/<eventId>/guide`（参与者指南）、`/b/<participationId>`（电子胸牌）、`/s/<token>`（定向分享）。

演示账号（口令 `demo-2026`）：`林知远` 工作区管理员；`苏晴` 云栖大会负责人；`何舟` 商务；`唐可` 运营；`罗一` 现场组长；`郑小满` 志愿者；`沈墨` 评委；`陈屿` / `韩星` 两家合作方。

## 验证

```bash
# 后端接口测试：必须在 PostgreSQL 16 上跑，测试会自建并清理 evt4571 schema
export DATABASE_URL=postgresql+psycopg://<用户>:<口令>@<主机>:<端口>/<库名>
pytest -q tests/

# 接口桩自检（不连数据库）
python -m stubs.verify

# 清理任务预演：只统计、写库前回滚
python -m app.jobs.cleaner --dry-run
```

`make verify` 依次执行：桩自检、迁移、后端测试、前端构建。

## 权限模型

权限点按 `<资源>.<动作>` 命名，角色只在活动范围内生效：

| 角色 | 关键权限 |
| --- | --- |
| `event_lead` 负责人 | 活动发布、角色授予、字段授权、名单导出、分享管理、审计查看 |
| `ops_editor` 运营 | 议程、名单读取、导出、签到撤销 |
| `business_editor` 商务 | 合作权益读写、接受权益、分享创建 |
| `onsite_lead` 现场组长 | 签到核验、胸牌读取 |
| `volunteer` 志愿者 | 签到核验（仅本活动） |
| `judge` 评委 | 评分更正、本人草稿 |

要点：

1. 没有任何活动授权的人读活动详情返回 **404**，不暴露活动是否存在；
2. 有活动但缺权限点返回 **403**，错误码形如 `forbidden_permission:export.list`；
3. 现场身份（志愿者、评委）**不派生**后台权限，后台权限只来自 `event_grant`；
4. 字段级授权默认关闭：无 `amount` 授权时响应里**不出现** `amount_cents` 键；无 `contact` 授权时手机号显示 `138****1234`、邮箱显示 `h***@example.com`；
5. 仅本人可读的草稿被他人读取返回 403 `draft_owner_only`，并记一条拒绝审计。

## 审计日志

审计写入只有 `app/audit.py:write` 一个入口，记录操作人、时间、对象、前后值、原因、决策与路径。六类关键操作各有一条成功审计：

| 动作 | 触发接口 |
| --- | --- |
| `event.publish` | `POST /api/v1/events/{id}/publish` |
| `permission.change` | `POST /api/v1/events/{id}/grants` |
| `export.list` / `export.download` | 名单导出与下载 |
| `share.create` / `share.revoke` | 定向分享创建与撤回 |
| `checkin.revoke` | `POST /api/v1/checkins/{id}/revoke` |
| `score.correct` | `PATCH /api/v1/scores/{id}` |

拒绝访问同样入账（`decision=denied`），例如志愿者访问导出接口会得到 403 并留下 `export.list` 拒绝记录。原因字段为空时接口返回 422 `reason_required`。

数据库层用触发器 `audit_log_no_change` 阻止对 `audit_log` 的 UPDATE / DELETE，只有插入可用。

## 定向分享

- 令牌形如 `sht_<随机串>`，数据库只存 `sha256` 摘要，明文只在创建响应中出现一次；
- 令牌绑定事件、资源（合作摘要）、受众主体与过期时间；访问时必须带 `X-Subject-Id`，且与绑定主体一致；
- 撤回或过期后**立即失效**：`POST /api/v1/shares/{id}/revoke` 后同一令牌返回 403 `token_revoked`；
- 导出记录独立于令牌：撤回分享不会删除任何导出记录，导出记录仍能查到操作人、时间、范围与文件摘要。

## 数据保护（EVT-10）

`python -m app.jobs.cleaner [--dry-run]` 或 `POST /api/v1/admin/retention/run` 触发清理：

- 只处理 `archived_at` 早于 `now - retention_days` 的已归档活动；
- 清空参与记录的手机号与邮箱，并写入 `cleared_at`；
- 人员档案只有在**所有**相关活动都已归档且都超过留存期时才清理，仍有未归档活动的人保持原样；
- 聚合指标与审计记录不清理；每次执行写 `cleanup_run` 与 `retention.cleanup` 审计；
- 重复执行幂等：第二次清理数为 0；修改留存天数后下一次执行立即生效。

## 与其他 EVT 工单的对接点

本服务同时是 EVT 系列的活动权限与审计底座，对外提供两个内部接口（需 `X-Internal-Token`）：

| 接口 | 用途 |
| --- | --- |
| `POST /api/v1/internal/audit` | 其他工单写入统一审计（动作、对象、事件、前后值、原因必填） |
| `POST /api/v1/internal/events/{id}/archived` | 订阅 EVT-01 的归档事件：置归档时间并触发一次清理 |

约定的数据口径：EVT-01 负责活动与议程，EVT-03 负责报名，EVT-05 负责签到，EVT-08 负责评分，本工单负责权限判定、字段可见性、分享、导出与审计，EVT-10 的清理任务由本工单提供。其他工单不应自行拼接脱敏或审计写入逻辑，统一调用 `stubs/evt_auth_stub` 描述的同名能力。

## 接口桩

`stubs/evt_auth_stub` 提供不依赖数据库的参考实现，供并行工单在没有本服务时联调：`require`、`field_visible`、`own_draft`、`audit_write`、`issue_share`、`resolve_share`、`revoke_share` 与 `grant`。语义与真实实现一致（默认拒绝、主体绑定、摘要存储）。

```bash
python -m stubs.verify   # 输出 OK 1/8 … OK 8/8 与 SMOKE 8/8 passed
```

## 已知限制

- 会话令牌为不透明随机串，服务端只存摘要，未实现刷新令牌；
- 导出文件按请求实时生成 CSV，不落地对象存储，导出记录保存摘要与范围；
- 清理任务由外部调度触发（cron 或内部接口），进程内不内置定时器。
