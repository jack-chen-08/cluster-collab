# 会员空间平台 · 权限点注册表与路由声明检查（S2-IAM-014）

一个可直接运行的 FastAPI 子系统：**代码侧权限点注册表**（单一事实源）、**permissions 表与 Alembic 迁移**、
**启动时 DB ↔ 代码双向一致性校验**、**路由权限声明检查 CLI**、pytest 用例与可复现证据脚本。

- 技术栈：Python 3.11、FastAPI、SQLAlchemy 2、Alembic、pytest
- 生产语义按 PostgreSQL 16 编写；**测试与演示在无 PostgreSQL 的机器上用 SQLite 跑通**
- 金额一律为「分」整数（本子系统不涉及金额）；配置与密钥只从环境变量读取
- 全部样例数据为虚构，不含任何真实企业、个人信息与内网地址

## 1. 快速开始

### 1.1 SQLite 模式（零外部依赖，评审推荐）

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt

python -m app.permissions.seed            # 建表（开发模式）+ 写入 36 条权限点
python -m app.permissions.lint            # 路由声明检查，期望 RESULT: OK
python -m pytest -q                       # 全量用例（SQLite，无 PG 也能跑）
uvicorn app.main:app --port 8000           # 启动后访问 /docs
```

默认数据库为仓库根 `./app.db`（已 gitignore）。可用环境变量覆盖：

```bash
export APP_DATABASE_URL=sqlite:///./var/app.db   # PowerShell: $env:APP_DATABASE_URL='sqlite:///./var/app.db'
```

### 1.2 PostgreSQL 16 模式

```bash
export APP_DATABASE_URL='postgresql+psycopg://demo:demo@127.0.0.1:5432/member_space'
alembic upgrade head                          # 建 permissions 表
python -m app.permissions.seed --no-create-schema   # 只灌种子，不 create_all
python -m app.permissions.lint
```

两种模式的差异只有两处，均已在代码中按后端分支：

| 差异点 | PostgreSQL 16 | SQLite |
| --- | --- | --- |
| 建表方式 | `alembic upgrade head` | `alembic upgrade head` 亦可；开发模式启动/种子会 `create_all` |
| 布尔默认值 / 时间戳 | `boolean DEFAULT false`、`timestamptz DEFAULT now()` | 同语义，SQLite 以 `DEFAULT false` / `CURRENT_TIMESTAMP` 落地 |

本子系统不含 JSONB、部分索引等 PG 专属结构；若后续新增，请按 `APP_DATABASE_URL` 前缀分支，不在迁移里写死方言。

## 2. 命名规范

权限点 code 形式为 `<域>.<对象>.<动作>`；对象可省略或多段（如 `event.read`、`crm.member.read_basic`）。

- 正则：`^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*){1,3}$`（2~4 段，小写，段内允许数字与下划线）
- 域（13）：`front` `space` `event` `content` `crm` `opp` `lead` `kb` `ai` `dash` `iam` `sys` `audit`
- 动作（10）：`read` `read_basic` `read_sensitive` `write` `manage` `publish` `assign` `export` `approve` `use`
- 敏感（`is_sensitive=true`）4 类：导出（`crm.export`）、敏感读取（`crm.contact.read_sensitive`）、角色分配（`iam.role.assign`）、系统配置（`sys.config.manage`）

域 / 动作白名单与正则都写在 `app/permissions/registry.py`，`assert_registry_valid()` 在 import 时自检；
测试 `tests/test_ac1_seed.py` 另有断言，防止有人偷偷改注册表却不改规范。

## 3. 权限点清单（36 条）

下表由脚本从注册表生成，**请勿手改**；改动注册表后重新生成：

```bash
python scripts/gen_readme_table.py           # 就地重写下面的表格块
python scripts/gen_readme_table.py --check   # CI：表格漂移则非 0 退出
```

<!-- PERMISSIONS-TABLE:START -->
| code | 名称 | 是否敏感 |
| --- | --- | --- |
| `front.visitor.read` | 访客记录读取 | 否 |
| `front.visitor.write` | 访客登记写入 | 否 |
| `front.checkin.write` | 签到登记写入 | 否 |
| `space.booking.read` | 场地预约读取 | 否 |
| `space.booking.write` | 场地预约写入 | 否 |
| `space.resource.manage` | 场地资源管理 | 否 |
| `event.read` | 活动读取 | 否 |
| `event.manage` | 活动管理 | 否 |
| `content.publish` | 内容发布 | 否 |
| `crm.member.read_basic` | 会员基础信息读取 | 否 |
| `crm.member.read` | 会员档案读取 | 否 |
| `crm.member.write` | 会员档案写入 | 否 |
| `crm.contact.read_sensitive` | 会员联系人敏感信息读取 | 是 |
| `crm.followup.write` | 跟进记录写入 | 否 |
| `crm.export` | 会员数据导出 | 是 |
| `opp.demand.read` | 商机需求读取 | 否 |
| `opp.demand.write` | 商机需求写入 | 否 |
| `opp.match.write` | 商机匹配写入 | 否 |
| `opp.assign` | 商机分配 | 否 |
| `lead.prospect.read` | 线索读取 | 否 |
| `lead.prospect.write` | 线索写入 | 否 |
| `lead.visit.write` | 拜访记录写入 | 否 |
| `lead.assign` | 线索分配 | 否 |
| `kb.article.read` | 知识库文章读取 | 否 |
| `kb.article.write` | 知识库文章写入 | 否 |
| `kb.article.publish` | 知识库文章发布 | 否 |
| `kb.sop.manage` | SOP 管理 | 否 |
| `ai.assistant.use` | AI 助手使用 | 否 |
| `ai.review.approve` | AI 结果审核通过 | 否 |
| `dash.site.read` | 站点看板读取 | 否 |
| `dash.exec.read` | 经营驾驶舱读取 | 否 |
| `iam.user.read` | 用户读取 | 否 |
| `iam.user.manage` | 用户管理 | 否 |
| `iam.role.assign` | 角色分配 | 是 |
| `sys.config.manage` | 系统配置管理 | 是 |
| `audit.log.read` | 审计日志读取 | 否 |
<!-- PERMISSIONS-TABLE:END -->

## 4. 启动时的双向一致性校验

`app/main.py` 的 lifespan 启动钩子调用 `app.permissions.drift.check_registry_drift()`：

| 情况 | 行为 |
| --- | --- |
| DB 多出代码未声明的 code | 输出 `WARNING`（含该 code 与 `not deleted`），**记录保留不删** |
| 代码声明了 DB 没有的 code | 输出 `WARNING`，并默认自动插入补齐（`APP_PERMISSION_DRIFT_AUTO_INSERT=0` 时只告警并提示跑种子） |
| 两侧一致 | `INFO` 一行，不打扰 |

环境变量：

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `APP_DATABASE_URL` | `sqlite:///./app.db` | 数据库连接串 |
| `APP_AUTO_CREATE_SCHEMA` | `1` | 启动时是否 `create_all`（生产请置 0，用 Alembic） |
| `APP_PERMISSION_DRIFT_AUTO_INSERT` | `1` | 代码有 DB 无时是否自动插入 |
| `APP_AUTH_MODE` | `mock` | 鉴权桩模式（见第 8 节） |

## 5. 路由声明检查 CLI

```bash
python -m app.permissions.lint            # 主入口
python -m app.iam.permissions lint        # 兼容需求原文路径
python scripts/permission_lint.py         # 脚本包装
python -m app.permissions.lint --json     # 机器可读输出
```

判定口径：遍历 FastAPI 全部 `APIRoute`（含惰性 include 的子路由），凡不在白名单的路由，其依赖树中必须出现
`Depends(require_permission("..."))`；缺失即违规，逐条打印 `METHOD /path [reason]`，**退出码 1**。
声明了注册表之外的 code 同样算违规（`unknown_permission_code`）。

- 白名单：`/healthz`、`/api/iam/auth/*`（登录、刷新、登出——登录前没有主体）
- 退出码：0 = 全部已声明；1 = 存在未声明/未知权限点路由
- CI 接法：`- run: python -m app.permissions.lint`

## 6. 测试与证据

```bash
python -m pytest -q                    # 全部用例
python scripts/run_evidence.py         # 生成 reports/ 下逐 AC 日志与 summary.json
python scripts/run_evidence.py -v      # 同时打印每步尾部输出
```

证据文件（`reports/`，均随仓库提交）：

| 文件 | 内容 |
| --- | --- |
| `reports/ac1-seed-36.log` | 种子 CLI 输出 + 36 条计数 + 命名正则断言 + 非法样例被拒 |
| `reports/ac2-lint-undeclared.log` | 未声明路由存在时 lint 的 stdout 与非 0 退出码 |
| `reports/ac3-drift-warning.log` | 启动钩子对 DB 多出 `iam.legacy.purge` 的 WARNING 与「记录未删」 |
| `reports/ac4-readme-table.log` | README 表格解析：表头、36 行、code 集合一致 |
| `reports/ac5-authz.log` | 无权限 403、敏感权限 step-up 403/200 |
| `reports/all-pytest.log` | 全量 pytest 输出 |
| `reports/summary.json` | 每个用例一行 JSON（case / exit_code / ok / machine_lines / log） |

## 7. AC 对照

| AC | 用例 | 入口 | 证据 |
| --- | --- | --- | --- |
| AC1 种子后恰好 36 条且 code 合规 | `tests/test_ac1_seed.py` | `python -m app.permissions.seed` + pytest | `reports/ac1-seed-36.log` |
| AC2 新增未声明路由时 lint 非 0 并列出 | `tests/test_ac2_lint.py` | `PERMISSION_LINT_SELFTEST=1 python -m app.permissions.lint` | `reports/ac2-lint-undeclared.log` |
| AC3 DB 多一条未声明权限点：告警且不删 | `tests/test_ac3_drift.py`、`scripts/demo_drift_startup.py` | 启动钩子 `app.main._startup_registry_check()` | `reports/ac3-drift-warning.log` |
| AC4 README 表含 code/名称/是否敏感 三列 | `tests/test_ac4_readme.py` | 解析 `README.md` + 生成器 `--check` | `reports/ac4-readme-table.log` |
| 附加：403 与 step-up | `tests/test_ac5_authz.py` | `require_permission` 依赖 | `reports/ac5-authz.log` |

AC2 的自检钩子：设置 `PERMISSION_LINT_SELFTEST=1` 时，`build_app()` 会额外挂一条
`GET /api/demo/undeclared`（不声明权限点），用于复现「新增未声明路由 → lint 失败」。生产不设该变量即不存在。

## 8. 已知边界与 mock 点

1. **鉴权是 mock**：`app/security/principal.py` 从请求头 `X-Mock-User` / `X-Mock-Permissions`（逗号分隔）
   / `X-Mock-Step-Up` 解析调用主体，代替真实 JWT 校验。真实部署应由网关校验令牌后注入 claims，
   本子系统只消费「用户 + 权限点集合 + step-up 标志」。
2. **业务接口是桩**：`app/api/*.py` 的路由只为演示权限声明与 lint 扫描，返回固定字典，不落库、不调下游。
3. **`permissions` 是全局字典表**：按需求原文只含 `code/domain/name/description/is_sensitive/created_at`，
   属于全平台共享的静态字典，不带 `org_id/site_id/created_by/updated_at/deleted_at` 等租户业务字段；
   租户业务表在其它工单中按统一约定建。
4. **启动自动插入的是「代码有 DB 无」的缺失项**；「DB 有代码无」永不删除（需求原文要求）。删除请走人工评审。
5. **没有接 CI、没有接真实的权限缓存/Redis**：校验是同步直查 DB，规模小（36 条）足够；
   若后续权限点数量级上升，再加缓存与增量比对。
6. **locale 注意**：Windows 中文控制台（GBK）下建议 `set PYTHONIOENCODING=utf-8`；
   证据脚本已在子进程里固定 UTF-8 输出。

## 9. 目录结构

```text
app/
  config.py                 # 环境变量配置
  db.py                     # 引擎/会话（SQLite 与 PG 分支）
  models.py                 # permissions 表模型
  main.py                   # FastAPI 装配 + 启动一致性校验
  permissions/
    registry.py             # 36 个权限点的单一事实源（枚举 + 声明 + 自检）
    seed.py                 # 幂等种子
    drift.py                # DB <-> 代码 双向校验
    deps.py                 # require_permission 依赖（403 / step-up）
    lint.py                 # 路由声明检查 CLI
  security/principal.py     # 鉴权桩（mock）
  api/                      # 演示路由（全部显式声明权限点）
  iam/permissions/          # 需求原文 CLI 路径兼容入口
migrations/                 # Alembic（0001_create_permissions）
scripts/                    # 种子/检查包装、README 表格生成、证据脚本
tests/                      # pytest（SQLite）
reports/                    # 证据日志与 summary.json
```
