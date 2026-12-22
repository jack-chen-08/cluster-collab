# 闭环一：工作台新建会员企业与联系人 · 端到端用例（Playwright + pytest）

会员空间平台第 iv 阶段「端到端联调与回归测试」的单点用例集。被测链路是员工工作台里
一个完整的业务动作：**登录 → 列表 → 新建企业 → 详情加 2 名联系人（1 名决策人）→ 刷新 →
搜索回查 → 接口对账**，外加一条**必填缺失**的负向链路。

代码在这里；被测系统本身是**接口桩**（stub），不是客户的真实工作台——本单依赖 S2-CRM
核心对象，按需求允许用接口桩先行，对接点见第 6 节。

## 1. 快速开始

```bash
python -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m playwright install chromium

python -m pytest -q                # 62 passed
python scripts/run_three_times.py  # 连续 3 次全量，产出 AC1 证据
python scripts/audit_testids.py    # testid 三方一致性审计
python scripts/capture_evidence.py # 截图与 trace 取证
```

**默认不需要** Docker、PostgreSQL、Redis、Node：桩用 SQLite（`sqlite:///<临时目录>/e2e.db`），
随机空闲端口监听，每个 pytest 进程一套独立库，跑完即弃。唯一的外部前置是 `playwright
install chromium`（一次即可）。

### 1.1 换成生产同款 PostgreSQL 16（同一套用例，零改动）

项目统一技术约定是 PostgreSQL 16，因此测试租户也跑过真库。设置一条环境变量即可切换，
用例、断言、桩代码一行不改：

```bash
# 只换后端，其他命令完全一样
set CRM_E2E_TEST_DATABASE_URL=postgresql+psycopg://<user>@<host>:<port>/<db>
python -m pytest -q                             # 62 passed
python scripts/pg16_evidence.py                 # 约束 + 全套证据，末行 RESULT=PASS
python scripts/run_three_times.py --label pg16  # 三轮日志写到 docs/checks/pg16-run-{n}.log
```

`scripts/pg16_evidence.py` 会先证明两件只可能由服务器保证的事，再跑全套：

1. 部分唯一索引 `uq_crm_company_credit_active` 由 PostgreSQL 拒绝重复的活动信用代码（`UniqueViolation`）；
2. 软删除一行后同一信用代码可再次使用（索引谓词 `deleted_at IS NULL` 真的生效）。

实测输出见 `docs/checks/pg16-run.log`：`SERVER=PostgreSQL 16.4`、`UNIQUE_INDEX_ENFORCED=UniqueViolation`、
`SOFT_DELETE_FREES_CODE=True`、`62 passed`、`RESULT=PASS`；三连跑见
`docs/checks/pg16-three-consecutive-runs.json`（`all_green: true`）。每次运行前 `_isolate()` 会清空两张表，
所以三轮之间同样零残留。

> 没有 PostgreSQL 也不影响复现：默认 SQLite 路径的语义相同（`sqlite_where` 与 `postgresql_where`
> 写同一个谓词），两条路径都有实测证据。

## 2. 环境变量（全部可选，缺省即有可用值；代码只从环境读取，仓库内无任何密钥）

| 变量 | 作用 | 缺省 |
| --- | --- | --- |
| `CRM_E2E_DATABASE_URL` | 桩的数据库连接串 | 临时目录下的 SQLite |
| `CRM_E2E_SECRET` | 会话 cookie 的 HMAC 密钥 | 每次启动随机生成 |
| `CRM_E2E_ORG_ID` / `CRM_E2E_SITE_ID` | 测试租户 | 两个固定 UUID |
| `CRM_E2E_MEMBER_MANAGER_ID` | 会员经理用户 ID（AC3 的期望值） | `33333333-3333-4333-8333-333333333333` |
| `CRM_E2E_MEMBER_MANAGER_NO` / `_PASSWORD` | 登录凭据 | `MM-0001` / 环境内随机 |
| `CRM_E2E_PORT` | 固定端口（不设则自动挑空闲端口） | 随机 |
| `CRM_E2E_TEST_DATABASE_URL` | **用例侧**后端覆盖：设了就连该库（如 PostgreSQL 16），不设则用临时 SQLite | 空 |

`app/config.py` 只有 `load_settings()` 一个入口，全部走 `os.environ.get`，没有 `.env` 文件，
也没有任何默认密钥写死在代码里；`tests/meta/test_suite_hygiene.py::test_environment_only_configuration`
把这条规则变成断言。

## 3. 用例清单（62 条）

### 3.1 `tests/e2e/test_loop1_company_create.py`（27 条，浏览器驱动）

| 用例 | 覆盖 |
| --- | --- |
| `test_loop1_company_create_round1/2/3` | **AC1**：同一正向场景连跑三轮，每轮独立数据、独立清理 |
| `test_negative_credit_code_required_keeps_total` | **AC2**：不填信用代码 → 保存失败 + 必填提示可见 + 企业总数不变；随后**反向对照**：填上即可成功且总数 +1 |
| `test_negative_each_required_field`（5 参数） | AC2 家族：五个必填字段逐一缺失，错误挂在各自节点上且总数不变 |
| `test_credit_code_format_rejected` | 18 位规则的格式校验 |
| `test_duplicate_credit_code_rejected` | 同租户内信用代码重复被拒 |
| `test_api_contract_created_by_and_fields` | **AC3 的接口侧**：`created_by` 精确等于夹具用户 ID |
| `test_contacts_two_with_single_decision_maker` | 联系人数 2、决策人 1 |
| `test_contact_form_validates_name_and_title` | 联系人表单自身校验 |
| `test_refresh_keeps_contacts` | 刷新后联系人仍在 |
| `test_search_by_partial_name` | 名称片段搜索命中 |
| `test_deleted_company_leaves_the_list` | 软删除后从列表与总数里消失 |
| `test_unauthenticated_redirects_to_login` | 未登录被挡回登录页 |
| `test_detail_card_shows_what_was_saved` | 详情卡六项渲染值与接口回读逐项相等（AC3 的界面侧） |
| `test_create_form_starts_clean_and_keeps_input_after_rejection` | 新表单无残留错误；被拒后已填内容不丢，补全即可保存 |
| `test_company_business_error_surfaces_without_navigating` | 重复信用代码停在原页并报错，不静默跳转 |
| `test_contacts_body_and_empty_state` | 联系人表体与空状态；加一条后空状态隐藏、返回列表可用 |
| `test_contact_phone_and_second_decision_maker_rejected` | 手机号格式、第二名决策人被拒且计数不变 |
| `test_login_page_reports_bad_credentials` | 错误口令在登录错误槽显示且不放行 |
| `test_list_header_names_the_signed_in_employee` | 页头显示登录人，使 `created_by` 可核对 |
| `test_cancel_returns_to_the_list_without_creating` | 取消返回列表且不写库 |
| `test_form_marker_and_industry_select_are_reachable` | 表单容器与产业方向下拉真实可用 |

### 3.2 `tests/api/test_crm_stub_api.py`（15 条，纯 HTTP）

登录拒绝错误口令、`/api/auth/me` 返回夹具身份、未登录读被拒、baseline 幂等、创建写入 `created_by`、
缺信用代码被拒且总数不变、空白信用代码等同缺失、18 位格式、重复信用代码、两联系人一决策人、
第二名决策人被拒（422 且 `field=decision_maker`）、联系人姓名与职务必填、软删除后从列表与总数消失、
子串搜索、未知企业 404。

### 3.3 `tests/meta/test_suite_hygiene.py`（7 条，把规则变成断言）

禁 XPath / 禁 `time.sleep` / 只允许 `get_by_test_id` 定位、夹具必须虚构、inventory 与用例互相对齐、
缺失项必须带 owner 与理由、模板里不得出现密钥样式的字面量、配置只能读环境变量。

这些用例是**给未来的自己上的锁**：任何人往套件里塞一条 `page.locator("//div")` 或一个 `time.sleep`，
CI 立刻变红。

### 3.4 `tests/meta/test_destructive_guard.py`（9 条，锁住唯一会删表的动作）

套件在服务器后端上运行前要清空两张表，而 `CRM_E2E_TEST_DATABASE_URL` 是一条任意连接串。
`tests/utils/safety.py` 因此加了两道闸：**库名必须落在保留命名空间** `crm_e2e_(test|evidence)_[a-z0-9]{6,}`，
或显式设置 `CRM_E2E_ALLOW_DESTRUCTIVE=1`；**只删本工程自建的两张表**（子表先删、不带 CASCADE）。
这 9 条用例分别证明：库名不匹配时拒绝执行、允许变量必须恰好为 `1`、拒绝时那颗库里预先放好的无关表
前后都还在、闸门打开后无关表同样不被波及、报错文案回显库名但不回显口令。

### 3.5 `tests/meta/test_testid_contract.py`（4 条，锁住 testid 契约）

校验 `docs/data-testid-list.md` 里每条 testid 既在载体页面真实渲染、又被用例真实
`get_by_test_id` 使用，且无重复。这样「载体不是真实前端」这件事变成一张可核对的表，
而不是一句口头说明。

## 4. 三条验收标准的落点

| AC | 落点 | 证据 |
| --- | --- | --- |
| 1. 正向用例连续 3 次通过 | 三个独立轮次用例 + `scripts/run_three_times.py` 三个独立 pytest 进程 | `docs/checks/run-{1,2,3}.log`、`docs/checks/three-consecutive-runs.json`（`all_green: true`） |
| 2. 负向断言企业总数不变 | `test_negative_credit_code_required_keeps_total` 双向断言（UI 计数 + 接口总数），并附 +1 反向对照证明断言非恒真 | `docs/checks/evidence-summary.json` 的 `total_before_negative` / `total_after_negative`（同一份 JSON 里取值，当次为 4 / 4） |
| 3. `created_by` 等于夹具用户 ID | 精确相等断言（不是「非空」） | 同上文件 `api_company.created_by = 33333333-3333-4333-8333-333333333333` |

**三轮之间怎么保证不互相污染**：每轮用例自己生成企业名与信用代码（`tests/utils/ids.py` 带随机后缀），
结束后通过 function 级 `cleanup` 夹具软删除本轮创建的企业；`stub_server` 是 session 级、每个 pytest
进程一套全新库（SQLite 用新建临时文件，服务器后端先 `_isolate()` 清空两张表），**进程之间天然零残留**。
所以「连续 3 次」不只是重复执行，而是三次从空库起步的独立验证。

**两种后端都跑过**：SQLite 三轮（`run-{1,2,3}.log`）与 PostgreSQL 16 三轮（`pg16-run-{1,2,3}.log`）
均为 `all_green: true`；PG 那份还额外证明了服务器侧的索引约束（见 1.1）。

**AC2 的计数为什么可信**：断言同时读两个来源——页面上的 `company-total-count` 与 `GET /api/crm/companies`
返回的 `total`，两者必须一致；负向操作后两者都不变；紧接着的反向对照要求两者同时 +1。
若计数逻辑写死或恒真，反向对照会立刻失败。

**基线的数字不是硬编码**：用例里的 `total_before` 一律来自当次运行现场——
页面上读 `company-total-count`、接口上读 `total`，然后断言两者相等；
证据文件里的 4 只是那一次「3 家基线 + 1 家正向企业」的现场值，换库、换轮次就会不同，
所以断言只比较**前后是否相等**，从不比较某个固定数。

## 5. 产物与证据

```
docs/screenshots/        01-login 02-company-list 03-create-form-filled
                         04-detail-empty-contacts 05-two-contacts
                         06-detail-after-reload 07-search-result 08-required-credit-code
docs/traces/             loop1-company-create.zip（Playwright trace，可用 playwright show-trace 打开）
docs/checks/             run-{1,2,3}.log、three-consecutive-runs.json、evidence-summary.json
                         pg16-run.log（PostgreSQL 16 实测）、pg16-run-{1,2,3}.log、
                         pg16-three-consecutive-runs.json
docs/data-testid-list.md testid 契约清单（由 test_testid_contract.py 逐条校验）
tests/testids/           testid-inventory.json（声明源）、DATA_TESTID_INDEX.md（全量对照）、
                         DATA_TESTID_MISSING.md（交前端负责人的 7 条缺口清单）
tests/utils/safety.py    删表闸门（库名白名单 / 显式允许 / 只删自有表）
```

## 6. 与 S2-CRM 的对接点（换成真实后端时改哪里）

桩实现了本单用到的全部接口，签名与真实 S2-CRM 对齐。换成真实后端时：

1. 把 `tests/conftest.py` 的 `stub_server` 夹具换成「指向已部署环境」的 fixture：只保留
   `base_url` 与 `workdir` 两个键，返回真实地址即可；`api`、`page`、`storage_state` 都不用动。
2. 真实环境若需要图形验证码，补 `login-captcha-input`（见第 7 节缺口清单第 1 条），并在
   `tests/utils/flow.py::login` 里加一步。
3. 真实环境的企业分页超过一页时，`view.read_total` 之外的翻页逻辑需要 `company-pagination`。
4. `POST /api/e2e/baseline` 是桩特有的准备接口；真实后端应由测试数据脚本或租户初始化代替，
   然后把 `tests/fixtures/baseline.py` 的断言改为「已存在这 3 家」。

接口契约以 `tests/api/test_crm_stub_api.py` 为**可执行规格**：只要真实后端让这 15 条全绿，
前端用例即可无缝切换。

## 7. data-testid 清单

`tests/testids/testid-inventory.json` 是唯一声明源（65 条：58 条已提供、7 条缺失），
`scripts/audit_testids.py` 校验「声明 ↔ 模板渲染 ↔ 用例引用」三方一致，任何一侧多一条或少一条都会
让 `tests/meta/test_suite_hygiene.py::test_inventory_and_suite_agree` 变红。

7 条缺口全部带 owner（前端负责人）与理由，见 `tests/testids/DATA_TESTID_MISSING.md`：
验证码输入框、行内编辑按钮、分页器、档位筛选器、全局 toast、联系人编辑/删除按钮——都是**闭环一
范围之外**的元素，本单不驱动它们，先把名字占住，避免后续闭环重复造词。

命名约定：`<对象>-<部位>[-<角色>]`，全小写连字符；行级元素用 `company-row` / `contact-row` 作容器，
内部单元格再带 `company-row-name` / `contact-decision-badge`，便于 `filter(has=...)` 做行内定位。

## 8. 工程结构

```
app/                 被测系统桩：FastAPI + SQLAlchemy 2，静态 HTML 页面 + fetch
  config.py          唯一配置入口，只读环境变量
  db.py              Company / Contact，含软删除与部分唯一索引
  service.py         校验规则与业务写入（必填文案、18 位规则、每企业一名决策人）
  main.py            路由：/api/auth/*、/api/crm/companies*、/api/e2e/baseline、四个页面
  static/            pages/*.html（全部 data-testid）、assets/api.js、app.css
scripts/             run_stub.py 起桩、run_three_times.py 三连跑、
                     pg16_evidence.py PostgreSQL 16 约束实测 + 全套、
                     audit_testids.py 审计、capture_evidence.py 取证
tests/               conftest.py、e2e/、api/、meta/、utils/、fixtures/、testids/
```

## 9. 已知边界

- 桩的页面是**静态 HTML + fetch**，不是 React + TDesign。本单交付的是**用例**，页面只是为了让
  用例能真跑起来的最小载体；真实工作台的组件结构与桩不同，但 `data-testid` 契约不变。
- 分页在桩里固定 `page_size=50`；企业数超一页的翻页用例不在本单范围。
- 时间字段为 UTC（`Z` 结尾），本地展示未做时区转换——不在本单断言范围内。
- 默认后端是 SQLite（为让评审零前置跑通），PostgreSQL 16 需要自带实例；两条路径由同一套 62 条用例
  守住，其中 42 条读写数据行（`tests/e2e` + `tests/api`），20 条检查源码（`tests/meta`，与后端无关）。
  PG 侧另有 `docs/checks/pg16-run.log` 证明服务器约束真的生效。
- 分档口径写在 `docs/checks/*-three-consecutive-runs.json` 的 `backend_facts` 字段里，不靠正文自述。