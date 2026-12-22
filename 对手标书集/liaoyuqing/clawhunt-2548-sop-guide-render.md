# SOP 步骤指引与关联资产的变量渲染接口

`GET /api/sop/tasks/{id}/guide`：返回 SOP 任务当前步骤的指引与关联资产。话术与模板类资产正文里
的变量用虚构业务对象上下文填充；取不到值的变量保留变量标记并列入 `missing_vars`；写入的变量值做
HTML 转义；`kb_doc` 类资产按当前用户的可见范围过滤；每次渲染按模板版本与步骤累计资产使用次数。

技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（默认回归走 SQLite）。
全部业务对象、话术、模板与知识文档均为虚构测试数据，不含真实企业或个人信息。

## 目录

```
app/sop/guide/router.py           两个 GET 接口
app/sop/guide/renderer.py         渲染：替换变量、保留缺失变量、收集 missing_vars
app/sop/guide/variable_parser.py  变量标记解析（{变量名} 语法）与五个已知变量清单
app/sop/guide/html_escape.py      变量值 HTML 转义（变量级，不动模板结构）
app/sop/guide/context_loader.py   业务对象 -> 五个变量的映射
app/sop/guide/usage_counter.py    渲染时累计使用次数
app/sop/clients/crm_client.py     CRM 接口桩（S2-CRM 对接点）
app/sop/clients/kb_client.py      知识库接口桩（S3-KB 对接点，含可见范围过滤）
app/sop/models/                   sop_task / sop_asset / sop_asset_usage
app/sop/repo/usage_repo.py        使用次数读写
app/sop/schemas/guide.py          响应模型
fixtures/                         虚构业务对象、变量定义、资产与知识文档引用
alembic/versions/0001_sop_asset_usage.py
tests/                            35 条用例，覆盖 AC1-AC4 与解析器/统计的反例
scripts/demo_ac.py                端到端取证，写 docs/checks/
```

## 运行

```
python -m venv .venv
.venv/Scripts/activate           # Linux/macOS 用 . .venv/bin/activate
pip install -r requirements.txt
export PYTHONPATH=.               # Windows PowerShell: $env:PYTHONPATH="."
python -m alembic upgrade head
python -m uvicorn app.main:app --port 8000
```

预期输出：Alembic 打印 `Running upgrade -> 0001_sop_asset_usage`，uvicorn 打印 `Application startup complete`。

连接串只从环境变量读：优先 `PG16_URL`，其次 `DATABASE_URL`，都没有时退回本地 SQLite 文件。
应用与 Alembic 走同一个读取函数，仓库内不存任何地址或口令。

```
export PG16_URL="postgresql+psycopg://<user>:<password>@<host>:<port>/<db>"
python -m alembic upgrade head
```

## 接口

`GET /api/sop/tasks/{id}/guide`

可选 query `render_date`（ISO 日期）把「日期」变量钉成固定值，便于测试；缺省取当天。
请求头 `X-User-Id` / `X-Org-Id` / `X-Role` 表示当前用户，缺省 `user-1` / `org-1` / `member`。
任务不存在、已软删除或不属于当前 org 一律 404（`detail.code = TASK_NOT_FOUND`）。

```json
{
  "task_id": "…",
  "step_id": "greeting",
  "guide_text": "<h2>步骤：开场问候</h2><p>接待蓝湾科技的陈晨，活动：秋季会员沙龙…</p>",
  "assets": [
    {
      "asset_id": "…",
      "kind": "script",
      "title": "开场话术",
      "rendered_body": "<p>您好陈晨，欢迎参加秋季会员沙龙。</p>",
      "missing_vars": []
    }
  ],
  "missing_vars": []
}
```

`GET /api/sop/tasks/{id}/usage`：返回按 `template_version` + `step_id` 聚合的资产使用次数，
可用 `template_version` / `step_id` 过滤；没有匹配时返回空数组而不是报错。

## 变量清单

五个变量定义在 `app/sop/guide/variable_parser.py` 的 `KNOWN_VARIABLES`，
`fixtures/variables.json` 与本节同源，只有这一处清单：

| 变量 | 取值来源 |
| --- | --- |
| `{企业名称}` | CRM 业务对象 `company_name`（S2-CRM enterprise.name） |
| `{联系人}` | CRM 业务对象 `contact_name`（S2-CRM contact.name） |
| `{活动名}` | CRM 业务对象 `event_name`（S2-CRM activity.name） |
| `{会员经理}` | CRM 业务对象 `member_manager`（S2-CRM member_manager.name） |
| `{日期}` | 渲染上下文日期，可用 `render_date` 注入固定值 |

扩展一个新变量：在 `KNOWN_VARIABLES` 加名字，在 `context_loader.build_context` 加一条映射，
渲染层与 `missing_vars` 逻辑不用改。

## 缺失变量的处理规则

1. 变量取不到值（`None` 或空串）时，`{变量名}` **原样留在输出里**，并计入 `missing_vars`。
2. **绝不替换成空字符串**，也不用默认值或「未知」之类的兜底文案。空字符串会让业务员以为模板
   本来就没内容，把半成品话术发给客户；留在原地的花括号本身就是提醒。
3. `missing_vars` 按**首次出现顺序去重**，指引正文与各资产的缺失名合并后顺序稳定。
4. 未定义（不在五个变量清单内）的标记同样原样保留并计入 `missing_vars`，不静默丢弃。
5. 全部变量齐全时 `missing_vars` 是空数组。

反例断言：`tests/test_missing_vars.py` 断言正文含 `{联系人}`、`missing_vars` 含 `联系人`，
且标签后紧跟的是变量标记而不是空位（`联系人：{联系人}，` 成立，`联系人：，` 不成立）。

## XSS 策略：变量级转义，而非整篇转义

**只转义替换进来的变量值**（`html.escape(value, quote=True)`：`<` → `&lt;`、`>` → `&gt;`、
`&` → `&amp;`、`"` → `&quot;`、`'` → `&#x27;`），模板自身的静态 HTML 结构原样保留。

选择理由：话术与模板资产的正文本身就是 HTML（标题、段落、列表），整篇转义会把合法标记变成
可见的标签文本，渲染结果直接不可用。变量级转义正好落在「外部数据进入 HTML」的边界上：
模板是可信的作者输入，变量值是 CRM / 知识库来的外部数据，两者的信任级别不同，就该分开处理。

有测试证明模板结构没被破坏：`tests/test_html_escape.py` 断言渲染结果仍以 `<p>` 开头、`</p>` 结尾，
同时断言输出不含裸 `<script` / `<img`、含 `&lt;script&gt;`。

### 模板来源放开时的强制净化（必须遵守）

变量级转义成立的前提是「模板正文由后台管理员在模板编辑器内编写」，属可信作者输入。
**如果将来把模板来源放开给外部上传或第三方导入，则必须在模板入库时做一次标签白名单净化**
（以 `bleach` 允许的标签与属性为准，`script`/`on*` 事件属性/`javascript:` 一律剥离），
而不是靠渲染期的变量转义兜底，否则静态模板字段会成为存储型脚本注入的入口。
## 可见范围规则（kb_doc）

`kb_doc` 类资产先用 `KbClient.fetch_visible(org_id, role)` 取当前用户可见文档字典，
再按资产的 `doc_id` 查表；查不到就整条丢弃，既不返回也不报错。

| 情况 | 判据 | 结果 |
| --- | --- | --- |
| 同 org、角色匹配或文档不限角色 | `org_id ∈ visible_orgs` 且（`visible_roles` 为空或含当前角色） | 返回 |
| 跨 org | `org_id ∉ visible_orgs` | 丢弃 |
| 角色不匹配 | `visible_roles` 非空且不含当前角色 | 丢弃 |
| 全部不可见 | 可见字典为空 | `assets` 为空数组，不是 403 |

过滤发生在组装响应之前，不可见文档的正文不会进入响应体。任务本身同样做 org 隔离：
跨 org 访问任务返回 404。

## 使用次数统计

每次成功渲染一个资产，`usage_counter.count_render` 在 `sop_asset_usage` 表上按
`(org_id, template_version, step_id, asset_id)` 唯一键 `+1`（首个为 1）。
被可见范围过滤掉的文档不渲染，因此也不计数。查询用 `GET /api/sop/tasks/{id}/usage` 或直接查表。

断言：连续渲染两次后，同一 `(template_version, step_id)` 的 `use_count` 为 2（`tests/test_usage_count.py`，
`docs/checks/ac-states.log` 的 STATS 行）。

## CRM / 知识库对接点

| 依赖 | 现在 | 替换成 | 注意 |
| --- | --- | --- | --- |
| S2-CRM | `app/sop/clients/crm_client.py::CrmStub.fetch_context(task_id, user_id)` 返回 `BusinessObject` | 真实 HTTP 调用，把返回字段映射到 `company_name` / `contact_name` / `event_name` / `member_manager` | 取不到对象时返回 `None`，五个变量就会走缺失分支，不要抛异常 |
| S3-KB | `app/sop/clients/kb_client.py::KbClient.fetch_visible(org_id, role)` 返回 `{doc_id: KbDocument}` | 真实 HTTP 调用，按同一签名返回可见文档 | **可见范围过滤必须留在服务端**，不要改成「取全量再在前端隐藏」 |

替换这两个方法即可，渲染、过滤与统计逻辑不用改。桩数据全部来自 `fixtures/`，均为虚构。

## 测试

```
export PYTHONPATH=.
python -m pytest -v                                        # SQLite 回归
TEST_DATABASE_URL="postgresql+psycopg://…" python -m pytest -v   # 真实 PostgreSQL 16
python scripts/demo_ac.py                                  # 逐条 AC 取证，写 docs/checks/
python scripts/make_reports.py                             # 生成 reports/ 五份证据
```

`scripts/demo_ac.py` 认两个环境变量：`TEST_DATABASE_URL` 有值时改跑真实数据库，
`AC_SUFFIX` 给产物加后缀，所以 PostgreSQL 的一轮写的是 `ac-states-pg16.log` 与
`responses-pg16/`，不会覆盖 SQLite 的证据。

| 文件 | 用例数 | 覆盖 |
| --- | --- | --- |
| `tests/test_variable_fill.py` | 6 | AC1：五个变量填充、标记清空、未定义标记上报、CRM 桩调用、日期注入、响应结构 |
| `tests/test_missing_vars.py` | 6 | AC2：保留标记、列入 missing_vars、不填空串、不用默认值、去重 |
| `tests/test_html_escape.py` | 7 | AC3：script / 引号 / 尖括号转义、全资产生效、模板结构保留 |
| `tests/test_kb_visibility.py` | 6 | AC4：同 org 可见、跨 org 与角色不匹配丢弃、跨 org 任务 404、全不可见返回空数组 |
| `tests/test_usage_count.py` | 3 | 统计：两次渲染计数为 2、按版本与步骤过滤、被过滤文档不计数 |
| `tests/test_renderer.py` | 7 | 解析器与渲染器单元用例 |
| `tests/test_usage_atomicity.py` | 2 | 计数原子性：20 次串行=20、8 线程×5 次=40 且只有一行 |

实测：SQLite 37 passed；PostgreSQL 16 上 37 passed，两轮 `scripts/demo_ac.py` 都是 17 行全通过
（`ALL_AC_PASS= True`）。日志与快照见 `docs/checks/`。

## 证据

- `reports/`：`ac1-variable-fill.txt` / `ac2-missing-vars.txt` / `ac3-html-escape.txt` / `ac4-kb-visibility.txt` / `pytest-sop-guide.txt`，每份是该 AC 的 pytest 输出加对应真实响应快照
- `docs/checks/pytest-sqlite.log` / `docs/checks/pytest-pg16.log`：两套数据库的完整 pytest 输出
- `docs/checks/alembic-sqlite.log` / `docs/checks/alembic-pg16.log`：迁移执行日志
- `docs/checks/ac-states.log` / `docs/checks/ac-states-pg16.log`：AC1-AC4 与统计的逐行 expected/actual 表
- `docs/checks/demo-pg16.out`：PostgreSQL 上跑 demo 的完整输出（含 `DATABASE= postgresql`）
- `docs/checks/responses/*.json` / `docs/checks/responses-pg16/*.json`：对应请求的真实响应快照

