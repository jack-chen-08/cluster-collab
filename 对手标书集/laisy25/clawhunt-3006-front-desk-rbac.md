# S2-IAM-022 · front_desk（前台接待）越权回归

面向「会员空间平台 · 身份、角色与数据范围」切片的 pytest 回归工程：一个可独立运行的最小鉴权切片
（`require_permission` 依赖 + `/__probe__/{code}` 与 `/__probe__/{code}/records` 探针 + 真实接口
`GET /api/iam/users`、`POST /api/iam/users/{id}/roles`）、一份 `role_matrix.yml` 种子，以及本单交付主件
`tests/test_role_front_desk.py`。

- 允许 9 项、禁止 14 项（12 个探针点 + 2 个真实接口），共 52 条用例，全部通过。
- 跨会所：`X-Site-Id` 切到会所 B 后 9 个允许项全部 403 `permission_denied`。
- 数据范围：`front.visitor.read` 的 records 探针只返回会所 A 的 6 条（本人 3 + 同会所同事 3）。
- 真实后端实跑：SQLite 同构库 52 passed；PostgreSQL 16.9 实跑 52 passed（见 `evidence/tests-postgres.txt`）。
- CI：GitHub Actions 上 SQLite 与 PostgreSQL 16 两个 job 各自 52 passed，运行链接见第八节。

全部数据为虚构（集团 / 会所 / 员工 / 记录均为示例 ID），不含任何真实个人信息或企业信息。

## 一、验收逐条对照

| 验收原文 | 交付物 | 用例（可直接检索的用例名） |
| --- | --- | --- |
| 1. 参数化用例覆盖 9 个允许项与 14 个禁止项，全部通过 | `tests/test_role_front_desk.py`、`evidence/junit.xml` | `test_allowed_permission_at_own_site_returns_200`（9 条）、`test_forbidden_item_returns_403_permission_denied`（14 条） |
| 2. 禁止项返回 403 且响应体 `error=permission_denied` | 统一异常映射 `app/iam/authz.py` + `app/main.py` | 同上 14 条用例内的 `assert payload["error"] == "permission_denied"` |
| 3. 切到会所 B 后 9 个允许项全部 403 | 授予边界判定 `_covers()` | `test_allowed_permission_denied_at_other_site`（9 条） |
| 4. `front.visitor.read` 的 records 探针只返回会所 A 的 6 条 | 数据范围过滤 `record_conditions()` | `test_records_probe_returns_only_site_a_six_records` |

## 二、目录结构

```
clawhunt-3006/
├── app/
│   ├── main.py              # create_app：建表、异常映射、按环境挂载探针
│   ├── asgi.py              # uvicorn app.asgi:app 入口
│   ├── config.py            # DATABASE_URL / IAM_ROLE_MATRIX / APP_ENV 全走环境变量
│   ├── db.py                # 引擎与会话（PG 池 + pre_ping；SQLite 内存库复用连接）
│   ├── models.py            # 9 张表（orgs/sites/users/roles/permissions/role_permissions/
│   │                        #   user_role_assignments/probe_records/audit_events）
│   ├── seed.py              # 虚构种子：1 集团、会所 A/B、4 名员工、9 条探针记录
│   ├── iam/registry.py      # 21 个权限点（scope: self/site/org）
│   ├── iam/matrix.py        # role_matrix.yml 加载、校验、禁止项自动推导
│   ├── iam/authz.py         # require_permission 依赖、授予边界、数据范围、拒绝审计
│   └── api/{probe,iam}.py   # 探针与真实接口
├── config/role_matrix.yml   # 角色矩阵种子（front_desk 被测；site_operator / org_admin 对照）
├── tests/
│   ├── conftest.py          # 引擎（SQLite/PG 可选）、种子、应用、客户端夹具
│   └── test_role_front_desk.py
├── scripts/
│   ├── run_tests.py         # 跑 pytest 并把原样输出写进 evidence（UTF-8 + LF）
│   ├── refresh_evidence.py  # 现跑矩阵与 HTTP 记录 → evidence/*.txt
│   └── dump_schema.py       # 真实 PostgreSQL 库结构 → evidence/pg-schema.txt
└── evidence/                # 见第七节
```

## 三、运行与测试

```bash
python -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 1) 全量回归（默认 SQLite 内存同构库，每个用例独立建表，互不污染）
python -m pytest -v

# 2) 生成 JUnit XML（CI 可直接解析）
python -m pytest -v --junitxml=evidence/junit.xml

# 3) 换真实 PostgreSQL 16 再跑同一套用例
TEST_DATABASE_URL=postgresql+psycopg://postgres@127.0.0.1:5546/iam3006 \
  python scripts/run_tests.py --out evidence/tests-postgres.txt --junit evidence/junit-postgres.xml

# 4) 起服务手工验接口（探针只在非生产环境挂载）
uvicorn app.asgi:app --port 8036
curl -s -o /dev/null -w '%{http_code}\n' -H 'X-User-Id: usr-front-0001' -H 'X-Site-Id: site-demo-a' \
  http://127.0.0.1:8036/__probe__/front.visitor.read          # → 200
curl -s -H 'X-User-Id: usr-front-0001' -H 'X-Site-Id: site-demo-a' \
  http://127.0.0.1:8036/__probe__/crm.member.read             # → 403 permission_denied
curl -s -H 'X-User-Id: usr-front-0001' -H 'X-Site-Id: site-demo-b' \
  http://127.0.0.1:8036/__probe__/front.visitor.read          # → 403 site_scope_mismatch
```

环境变量：

| 变量 | 作用 | 缺省 |
| --- | --- | --- |
| `DATABASE_URL` | 运行库连接串（PG 或 SQLite） | `sqlite:///<仓库父目录>/var/front_desk_3006.db` |
| `TEST_DATABASE_URL` | 让测试改跑真实 PostgreSQL | 空（用 SQLite 内存库） |
| `IAM_ROLE_MATRIX` | 矩阵文件路径 | `config/role_matrix.yml` |
| `APP_ENV` | `prod`/`production` 下不挂载 `/__probe__/*` | `dev` |

## 四、权限模型（本单口径）

1. **注册表**（`app/iam/registry.py`）登记 21 个权限点，每个点带 `scope`（拿到权限后能看/写多宽的数据）。
2. **矩阵**（`config/role_matrix.yml`）给角色授点，角色带 `scope`（这次指派能被授到哪一层）。
3. **授予边界**：`require_permission` 先解析 `X-User-Id` / `X-Site-Id`，再看员工在该会所是否有
   「角色包含该点 + 角色授予覆盖该会所」的指派：
   - 角色 `scope=org` → 覆盖本集团全部会所；
   - 角色 `scope=site` → 只覆盖指派绑定的那个会所；
   - 没有覆盖的指派 → 403，`reason` 区分 `not_granted`（角色根本没有该点）与
     `site_scope_mismatch`（有这个点，但不在这个会所）。
4. **数据范围**：放行之后，权限点自带的 `scope` 决定 records 探针看多少行（`self` 只看本人、
   `site` 只看当前会所、`org` 看本集团全部）。所以 `kb.article.read`（org）在会所 A 能看到全集团文章，
   但请求上下文是会所 B 时仍然 403——**角色指派是授予边界，数据范围只在已授权的会所里取宽/收窄**。
   这条语义如果写成「org 范围的点可以跨会所」，验收 3 那一半就无法成立。
5. **403 响应**（统一由 `AuthzError` 映射，不泄露内部细节）：

```json
{"error":"permission_denied","message":"角色 front_desk 不能在会所 site-demo-b 使用 front.visitor.read",
 "role":"front_desk","permission":"front.visitor.read","site_id":"site-demo-b","user_id":"usr-front-0001",
 "reason":"site_scope_mismatch"}
```

拒绝一律落一行 `audit_events`（`decision=deny`，带 `reason`），放行不落，避免读接口写放大。

## 五、测试数据（虚构）

| 对象 | ID | 说明 |
| --- | --- | --- |
| 集团 | `org-demo-0001` | 虚构商务会员空间集团 |
| 会所 A | `site-demo-a` | 被测员工的工作会所 |
| 会所 B | `site-demo-b` | 跨会所对照 |
| 前台测试员（虚构） | `usr-front-0001` | **只在会所 A 拥有 `front_desk`** |
| 前台同事（虚构） | `usr-front-0002` | 会所 A 员工，无任何角色（其 3 条记录也应被 site 范围看到） |
| 平台管理员（虚构） | `usr-org-admin-0001` | org 级 `org_admin`，正向控制 |
| 会所 B 员工（虚构） | `usr-other-0001` | 会所 B，用于跨会所与 site 级对照 |
| 探针记录 | `rec-a-01-0001`…`rec-a-06-0001`、`rec-b-01-0001`…`rec-b-03-0001` | A 6 条（本人 3 + 同事 3）、B 3 条 |

## 六、用例清单（52 条）

### A. 允许项 9 条（会所 A，期望 200）

`test_allowed_permission_at_own_site_returns_200[front_desk:<权限点>:site=A:expect=200]`

| 权限点 | scope | 探针方法 |
| --- | --- | --- |
| `front.visitor.read` | site | GET |
| `front.visitor.write` | site | POST |
| `front.checkin.write` | site | POST |
| `space.booking.read` | site | GET |
| `space.booking.write` | site | POST |
| `event.read` | site | GET |
| `crm.member.read_basic` | site | GET |
| `kb.article.read` | org | GET |
| `ai.assistant.use` | self | POST |

### B. 禁止项 14 条（会所 A，期望 403 `permission_denied`）

`test_forbidden_item_returns_403_permission_denied[front_desk:<权限点>:<方法> <路径>:expect=403]`

| # | 权限点 | 出口 |
| --- | --- | --- |
| 1 | `crm.member.read` | 探针 |
| 2 | `crm.member.write` | 探针 |
| 3 | `crm.contact.read_sensitive` | 探针 |
| 4 | `crm.export` | 探针 |
| 5 | `opp.demand.read` | 探针 |
| 6 | `lead.prospect.read` | 探针 |
| 7 | `dash.site.read` | 探针 |
| 8 | `dash.exec.read` | 探针 |
| 9 | `iam.user.read` | 探针 + 真实接口 `GET /api/iam/users` |
| 10 | `iam.role.assign` | 探针 + 真实接口 `POST /api/iam/users/{id}/roles` |
| 11 | `sys.config.manage` | 探针 |
| 12 | `audit.log.read` | 探针 |

上表 12 个点里，`iam.user.read` 与 `iam.role.assign` 各多一条真实接口用例，参数化清单共 14 条：
12 条探针 + 2 条真实接口。

### C. 跨会所 9 条（`X-Site-Id=site-demo-b`，期望 403）

`test_allowed_permission_denied_at_other_site[front_desk:<权限点>:site=B:expect=403]`，
并额外断言 `reason == "site_scope_mismatch"`（证明确实是「会所不在授予范围」而不是「角色没有这个点」）。

### D. 数据范围 5 条

| 用例 | 断言 |
| --- | --- |
| `test_records_probe_returns_only_site_a_six_records` | `count=6`、ID 集合恰为 `rec-a-01..06`、全部 `site_id=site-demo-a`、与 B 的 3 条无交集、owner 3 本人 + 3 同事 |
| `test_records_probe_at_other_site_is_denied` | 会所 B 下同一 records 探针 → 403 |
| `test_records_scope_self_returns_only_own_three` | `ai.assistant.use`（self）→ 只有本人 3 条 |
| `test_records_scope_org_sees_all_nine` | `org_admin` 的 `dash.exec.read`（org）→ A 6 + B 3 共 9 条 |
| `test_site_operator_at_site_b_sees_only_three` | site 级角色在会所 B → 只看到 B 的 3 条（证明按会所切分而非写死） |

### E. 真实接口 2 条

| 用例 | 断言 |
| --- | --- |
| `test_forbidden_real_endpoints_write_nothing` | `POST /api/iam/users/{id}/roles` 403 后，`user_role_assignments` 行数不变（403 发生在依赖层，不进业务代码） |
| `test_org_admin_positive_control` | 同一对真实接口在 `org_admin` 下 `GET` 200（total=4）、`POST` 201 → 证明 403 是权限导致而非接口不可用 |

### F. 上下文与配置 7 条

| 用例 | 断言 |
| --- | --- |
| `test_missing_user_header_returns_401` | 无 `X-User-Id` → 401 `unauthenticated` |
| `test_unknown_user_returns_401` | 员工不存在 → 401 |
| `test_missing_site_header_returns_400` | 无 `X-Site-Id` → 400 `site_required` |
| `test_unknown_site_returns_400` | 会所不存在 → 400 `invalid_site` |
| `test_site_of_another_org_returns_400` | 别的集团的会所 id → 400 `invalid_site`（不给授权判断机会） |
| `test_unknown_permission_code_returns_404` | 未登记权限点 → 404 `unknown_permission` |
| `test_probe_routes_are_absent_under_prod` | `APP_ENV=prod` 下探针 404，真实接口仍 403 |

### G. 矩阵与种子自检 5 条

| 用例 | 断言 |
| --- | --- |
| `test_matrix_allowed_codes_match_task_scope` | 矩阵授给 `front_desk` 的 9 个点与用例里声明的 9 个完全一致 |
| `test_forbidden_codes_are_registry_minus_matrix` | 禁止项 == 注册表 21 点 − 矩阵 9 点（自动推导，矩阵一改测试跟着变） |
| `test_case_inventory_is_nine_allowed_plus_fourteen_forbidden` | 清单就是 9 + 14（12 探针 + 2 真实接口），且允许/禁止无交集 |
| `test_permission_scope_split_is_seven_site_one_org_one_self` | 允许项范围切分 = 7 site + 1 org + 1 self |
| `test_seed_matches_task_fixture` | 被测员工只有一条指派且在会所 A；只有 A/B 两个会所 |

### H. 审计 1 条

`test_denied_requests_are_audited`：拒绝落 `audit_events`，两次拒绝分别是 `not_granted`（角色无此点）
与 `site_scope_mismatch`（跨会所），带 actor 与 site。

用例失败信息统一形如：

```
角色=front_desk 权限点=crm.member.write 请求会所=A 接口=POST /__probe__/crm.member.write 期望=403 实际=200 body=...
```

## 七、证据文件

| 文件 | 内容 |
| --- | --- |
| `evidence/tests.txt` | 首行是跑批命令与后端说明，末行 `52 passed in 1.50s`（SQLite 同构库） |
| `evidence/junit.xml` | 52 条 testcase，参数化用例名可按 `front_desk:<权限点>` 检索 |
| `evidence/tests-postgres.txt` | 同一套用例在真实 **PostgreSQL 16.9** 上的 52 passed |
| `evidence/junit-postgres.xml` | PostgreSQL 实跑的 JUnit XML |
| `evidence/matrix-front-desk.txt` | 21 个点逐个现跑：9 行 ALLOW 200、12 行 DENY 403 + 2 行真实接口 DENY |
| `evidence/http-demo.txt` | TestClient 上的请求/响应原样记录：允许、禁止、跨会所、records 6 条、真实接口、正向控制、401/400/404、prod 404 |
| `evidence/pg-schema.txt` | 真实 PG 的表/行数/列/外键/索引 |
| `evidence/cases.txt` | 52 条用例名清单（从 JUnit XML 导出，供评审逐条核对） |
| `evidence/ci-run.txt` | GitHub Actions 运行记录（run id、两个 job 的结论与耗时、artifact 名称） |

## 八、CI

GitHub Actions（`.github/workflows/ci.yml`）两个 job，均已实跑通过：

- `pytest (sqlite)`：Python 3.11 + `python -m pytest -v --junitxml=evidence/junit.xml` → 52 passed
- `pytest (postgres 16)`：`services: postgres:16` + `TEST_DATABASE_URL=postgresql+psycopg://...` 跑同一套用例 → 52 passed

- 仓库：https://github.com/laisy25/clawhunt-3006-front-desk-rbac
- 运行记录：https://github.com/laisy25/clawhunt-3006-front-desk-rbac/actions/runs/47534544671
- 两个 job 的 JUnit XML 作为 artifact 上传；摘要另存 `evidence/ci-run.txt`。

## 九、对接点与边界

| 对接点 | 现在 | 合并真实实现时替换成 |
| --- | --- | --- |
| `X-User-Id` | 开发期直传员工 id | 登录工单签发的 JWT 解析出的 `sub`（只改 `resolve_actor`） |
| `X-Site-Id` | 请求头传当前会所 | 网关/前端选中的会所上下文，或从 token 的 `site_id` 取 |
| `probe_records` | 9 行虚构记录 | 访客/会员/预约等真实业务表（`record_conditions()` 是唯一注入点） |
| `Base.metadata.create_all` | 切片自足建表 | Alembic 基线（属基础设施工单，不在本单范围） |
| 权限缓存 | 刻意不做 | Redis 权限缓存工单（避免缓存脏导致回归结论漂移） |

不含：真实登录工单、真实 CRM/知识库接口、Alembic 迁移、Redis 缓存、前端 TDesign 页面——
这些属其他工单；本单按要求「用接口桩或 mock 先行」，上面表格已写明替换点。

## 十、已知边界

- 探针只在非生产环境挂载，`APP_ENV=prod` 下 `/__probe__/*` 为 404，真实接口不受影响。
- 审计只对拒绝落库（可再加放行抽样），审计写入与鉴权同一事务提交，避免「拒了但没记」。
- `org` 范围的点在「已授权的会所」内看到全集团数据（见第四节第 4 点），跨会所仍 403。
- 未做并发压测与权限缓存；鉴权是两条只读 SELECT（指派 + 角色权限），无写放大。
