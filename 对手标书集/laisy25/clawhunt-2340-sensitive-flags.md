# 会员空间平台 · IP 敏感标记处置接口与项目发布门槛

本仓库对应工单 **S5-IP-025**：个人 IP 内容助手的敏感标记处置接口、产出失效联动、
审计留痕与项目发布就绪门槛。技术栈按统一约定：Python 3.11+ / FastAPI / SQLAlchemy 2 /
Alembic / PostgreSQL 16。**不含任何真实企业或个人信息**，演示数据全部虚构。

## 1. 本单交付范围

| 能力 | 入口 |
| --- | --- |
| 标记列表（原文片段 + 前后文 + 过滤 + 分页） | `GET /api/ip/projects/{project_id}/sensitive-flags` |
| 员工手工补录漏标 | `POST /api/ip/projects/{project_id}/sensitive-flags` |
| 处置 keep / remove / need_license | `POST /api/ip/sensitive-flags/{flag_id}/dispose` |
| 登记「补授权已完成」（仅主管） | `POST /api/ip/sensitive-flags/{flag_id}/license-grant` |
| 发布就绪校验 | `GET /api/ip/projects/{project_id}/readiness` |
| 项目状态变更（ready 门槛在此拦截） | `PATCH /api/ip/projects/{project_id}`（兼容 `/status`） |
| 处置审计（只读） | `GET /api/ip/sensitive-flags/{flag_id}/audit` |

关键规则（实现位置见第 6 节）：

1. 处置为 `remove` 的片段若仍出现在四类产出（章节 / 节目介绍 / 金句 / 切片字幕）正文中，
   对应产出 `is_stale=true`；片段被撤销删除后失效位自动回落。
2. `need_license` 标记在补授权登记完成后，**只能由主管**改为 `keep`；内容编辑调用返回 403。
3. 项目存在 `pending` 或 `need_license` 标记时，`PATCH` 到 `ready` 返回 **409**，
   并给出 `details.undisposed_count` 与按状态拆分的数量。
4. 每次实际状态变更写一条审计：操作人、角色、前后处置状态、前后授权状态、时间、备注。
5. `keep` 与 `need_license` 必须填写至少 5 个字符的说明；`remove` 可空。
6. 数据范围只来自 IAM 上下文的 `org_id`，跨组织访问一律 404。

## 2. 目录结构

```
ipflags/
  api/            app.py（装配/异常映射）deps.py（会话、IAM、时钟）routes.py（8 个路由）
  services/       flags.py（处置/失效/门槛）readiness.py（唯一计数口径）audit.py（只追加审计）
  models.py       4 张表：ip_project / ip_output / ip_sensitive_flag / ip_flag_audit
  iam.py          S2-IAM 桩（请求头 → Actor），真实接入只改这里
  config.py       环境变量配置；clock.py（可注入时钟）；seed.py（虚构演示数据）
migrations/       Alembic：0001_sensitive_flags（4 表 + 11 索引，含部分唯一索引）
tests/            81 条 pytest，全部跑真实 PostgreSQL 16.9
scripts/          init_db / export_openapi / migrate_check / refresh_evidence / http_probe
evidence/         tests.txt、http-probe.txt、pg-migration.txt、openapi.json
docs/openapi.md   由 OpenAPI 生成的接口与错误码说明
```

## 3. 运行

```bash
python -m venv .venv && . .venv/Scripts/activate      # Windows
pip install -r requirements-dev.txt

export DATABASE_URL='postgresql+psycopg://postgres@127.0.0.1:5432/ip2340'
python scripts/init_db.py                             # alembic upgrade head + 虚构种子
python -m uvicorn ipflags.api.app:app --host 127.0.0.1 --port 8095
```

配置只从环境变量读取（见 `.env.example`），代码中无凭据、无外发 SDK。
数据库统一以 UTC 存取（连接参数 `-c timezone=UTC`），接口时间带 `+00:00`。

### 本地调用的身份头（S2-IAM 桩）

```bash
curl -s http://127.0.0.1:8095/api/ip/projects/11111111-2222-4333-8444-555555552340/sensitive-flags \
  -H 'X-Actor-Id: aaaaaaaa-1111-4111-8111-111111111111' \
  -H 'X-Actor-Role: content_editor' \
  -H 'X-Org-Id: 8f1c1b7a-0000-4000-8000-000000000001'
```

处置示例：

```bash
curl -s -X POST http://127.0.0.1:8095/api/ip/sensitive-flags/<flag_id>/dispose \
  -H 'Content-Type: application/json' \
  -H 'X-Actor-Id: bbbbbbbb-2222-4222-8222-222222222222' \
  -H 'X-Actor-Role: supervisor' \
  -H 'X-Org-Id: 8f1c1b7a-0000-4000-8000-000000000001' \
  -d '{"disposition":"keep","note":"授权已归档，保留原句"}'
```

> 桩只用于一期联调。生产必须由网关校验 JWT 后注入上述上下文，并禁止客户端直连；
> 否则任何人都能自称主管。接入方式见第 7 节。

## 4. 测试与证据

```bash
python scripts/refresh_evidence.py   # 真 PG 16.9 上跑 pytest，写 evidence/tests.txt
python scripts/migrate_check.py      # 独立库 upgrade→校验→downgrade，写 evidence/pg-migration.txt
python scripts/http_probe.py         # 真 uvicorn + httpx，写 evidence/http-probe.txt
python scripts/export_openapi.py     # 写 evidence/openapi.json 与 docs/openapi.md
```

实测结果（见 `evidence/`）：`python -m pytest` → **81 passed**；真 HTTP 冒烟 **11/11**；
迁移自检 **8/8**。测试覆盖四条验收标准、权限矩阵、跨组织隔离、幂等、审计链路与失效联动。

## 5. 数据模型

四张表都带统一字段 `id(UUID) / org_id / site_id / created_at / created_by / updated_at /
deleted_at`（审计表只追加，故无 updated_at/deleted_at）。

| 表 | 关键字段 | 说明 |
| --- | --- | --- |
| `ip_project` | `status(draft/ready/published/archived)`、`ready_at`、`version` | 状态变更走门槛校验 |
| `ip_output` | `output_type`、`content`、`is_stale`、`stale_flag_ids`、`stale_reason` | 四类产出；失效位只由服务重算 |
| `ip_sensitive_flag` | `flag_type`、`snippet`、`context_before/after`、`disposition`、`note`、`license_status`、`snippet_hash` | 部分唯一索引约束「同项目+同类型+同片段」仅一条有效行 |
| `ip_flag_audit` | `action`、`actor_id/role`、`before/after_disposition`、`before/after_license_status`、`at`、`detail` | 只读；无修改/删除入口 |

## 6. 一致性与并发

- **锁顺序统一**：处置、补授权登记、手工新增、状态变更都先 `SELECT … FOR UPDATE` 锁项目行，
  再改标记/产出。这样「remove 提交」与「ready 校验」不会交错成竞态；同一项目内的写操作串行。
- **幂等**：目标处置与当前状态相同直接返回 `changed=false`，不重复写审计、不刷新处置时间；
  重复登记补授权返回 409 `LICENSE_ALREADY_GRANTED`。
- **去重**：手工补录先按 `(project_id, flag_type, snippet_hash)` 查重返回 409；
  并发下由部分唯一索引 `uq_ip_flag_active_snippet` 兜底（只约束 `deleted_at IS NULL` 的有效行）。
- **失效重算**：每次处置后按项目内所有 `remove` 片段重扫四类产出，`is_stale` 与
  `stale_flag_ids` 全量替换，撤销删除会清空失效位；重算只发生在事务内，失败整体回滚。
- **失败语义**：未处置 409 带数量；缺说明/片段不合法 422；权限不足 403；跨组织 404；
  数据库异常 500 且不产生脏数据。
- **性能**：列表查询走 `(project_id, disposition)` 与 `(project_id, flag_type)` 索引；
  计数与列表同事务；项目内产出按百级估算，失效重算为项目范围扫描，不随租户总量增长。

## 7. S2-IAM 对接点

当前 `ipflags/iam.py` 是可替换桩：把 `X-Actor-Id / X-Actor-Role / X-Org-Id / X-Site-Id`
换算成 `Actor(actor_id, role, org_id, site_id)`。真实接入时：

1. 网关（或 FastAPI 依赖）校验 Bearer JWT，读取 claims：`sub` → `actor_id`，`role` → `role`，
   `org_id` / `site_id` 来自数据范围 claim；
2. 把 `resolve_actor` 的入参换成 claims dict，保持 `Actor` 结构与两个角色名
   （`content_editor` / `supervisor`）不变；
3. 关闭请求头直连（网关层拒绝外部携带这四个头）；
4. 角色映射：IAM 的「内容编辑」→ `content_editor`，「主管/内容负责人」→ `supervisor`。

业务代码只依赖 `Actor`，改 IAM 不需要动路由与服务。

## 8. 与其他工单的对接点

- **内容助手（同阶段）**：`ip_project` / `ip_output` 由内容生产工单写入，本单只读产出正文并回写
  `is_stale`、`stale_flag_ids`、`stale_reason`；字段与统一约定一致，可直接建外键。
- **AI 检测**：检测任务写入 `ip_sensitive_flag(source='ai')`，本单负责处置与失效联动；
  若检测尚未上线，可用 `POST …/sensitive-flags` 手工补录（`source='manual'`）。
- **S2-IAM**：见第 7 节；未接入前用桩，不阻塞本单验收。
- **审计归档**：`ip_flag_audit` 只追加，可按月归档到对象存储；本单不做归档任务。

## 9. 不含项

批量处置、标记自动分类模型、跨项目报表、导出 PDF/Word、撤销已发布项目的失效联动、
IAM 真实登录与令牌签发、审计归档任务。

## 10. 证据索引

- `evidence/tests.txt`：81 passed（真 PostgreSQL 16.9）
- `evidence/http-probe.txt`：uvicorn 真 HTTP 11/11
- `evidence/pg-migration.txt`：Alembic upgrade/downgrade 8/8
- `evidence/openapi.json`、`docs/openapi.md`：接口与错误码
- `docs/acceptance.md`：验收标准逐条对照与复跑命令
