# 会员空间平台 · 小程序消费方契约（#2831）

把会员小程序（`/api/mini/*`）**实际消费**的请求参数与响应字段固化成 JSON Schema 契约，
用 pytest 对测试环境逐个接口发真实 HTTP 请求，再用 `jsonschema` 校验响应：

- 必需字段缺失 → 失败，报页面名 + 字段路径；
- 字段类型变化（含嵌套对象）→ 失败；
- `signup_state` 等枚举值多出或缺失 → 失败，并列出受影响页面名。

12 个页面各 1 份契约、1 组用例；契约必需字段与小程序源码使用点一一对应，
对照表见 `docs/page-field-map.md`。

> 说明：S3-MINI 会员小程序尚未交付，`mini/` 是按任务书「可先用接口桩或 mock」搭建的接口桩消费方——页面骨架、取数适配器与字段使用点都是真实可跑的 TS 代码，接入正式小程序后替换 `mini/src/api/client.ts` 的基址与登录态即可；页面渲染字段变化时重新生成对照表并跑 `pytest` 复核。

## 交付物

| 交付物 | 位置 |
| --- | --- |
| 契约文件（12 份，JSON Schema 2020-12） | `contracts/mini/*.json` |
| 校验用例 | `tests/test_page_contracts.py`、`tests/test_enum_drift.py`、`tests/test_consumer_sync.py` |
| 页面与字段对照表 | `docs/page-field-map.md`（由 `tools/render_field_map.py` 生成） |
| 运行报告 | `docs/run-report.md`、`evidence/http-demo.txt` |
| 测试结果 | `evidence/tests.txt` |
| 被测方接口桩 | `app/`（FastAPI + 内存虚构数据） |
| 小程序消费方 | `mini/src`（微信原生 + TypeScript，页面级字段适配器） |

## 12 个页面与接口

| 页面 | 路由 | 接口 | 契约 |
| --- | --- | --- | --- |
| 首页 | `pages/home/index` | `GET /api/mini/home` | `contracts/mini/home.json` |
| 活动列表 | `pages/activity-list/index` | `GET /api/mini/activities` | `activity-list.json` |
| 活动详情 | `pages/activity-detail/index` | `GET /api/mini/activities/{activity_id}` | `activity-detail.json` |
| 报名结果 | `pages/activity-signup-result/index` | `GET /api/mini/activities/{activity_id}/signup-result` | `activity-signup-result.json` |
| 需求广场 | `pages/demand-square/index` | `GET /api/mini/demands` | `demand-square.json` |
| 需求详情 | `pages/demand-detail/index` | `GET /api/mini/demands/{demand_id}` | `demand-detail.json` |
| 发布需求 | `pages/demand-publish/index` | `GET /api/mini/demands/form-options` + `POST /api/mini/demands` | `demand-publish.json`（含 `x-submit`） |
| 认证 | `pages/profile-verify/index` | `GET /api/mini/me/verification` | `profile-verify.json` |
| 我的 | `pages/profile-me/index` | `GET /api/mini/me` | `profile-me.json` |
| 我的需求 | `pages/my-demands/index` | `GET /api/mini/me/demands` | `my-demands.json` |
| 我的报名 | `pages/my-signups/index` | `GET /api/mini/me/signups` | `my-signups.json` |
| 管家对话 | `pages/butler-chat/index` | `GET /api/mini/butler/messages` + `POST` 发送 | `butler-chat.json` |

响应统一信封：`{"code":0,"message":"ok","data":{...}}`；契约校验的是 `data`，
信封三元组由 `tests/test_page_contracts.py::test_page_response_matches_contract` 一并校验。
金额一律「分」整数（`fee_fen`、`budget_fen`、`min_fen`），时间为 ISO 8601 带时区。

## 契约与代码如何保持一一对应

- `mini/src/types/api.ts` 是消费方模型：**非可选字段 = 页面渲染必需**，字面量联合类型 = 页面已处理的枚举全集。
- `mini/src/api/endpoints.ts` 登记「页面 → 契约 → 消费方类型 → 契约内位置」，例如
  `ActivityDetail@''`、`Venue@'venue'`、`ActivityDigest@'items[]'`、`ButlerCard@'messages[].card'`。
- `tools/contract_audit.py` 扫描页面源码里绑定到这些类型的变量（`detail.venue.name`、`item.signup_state`），
  要求：契约必需字段 = TS 非可选字段、契约枚举 = TS 字面量联合类型、每个必需字段至少有 1 处真实使用点。
- 契约里的 `x-enum-source` 标明该 enum 来自后端哪个注册表（`app/mini/enums.py`），
  三处（后端注册表 / 契约 / TS 联合类型）任一不一致都会让用例失败。

## 页面 → 契约 → 用例矩阵

| 页面 | 契约文件 | 用例 |
| --- | --- | --- |
| 首页（`home`） | `contracts/mini/home.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[home]`` |
| 活动列表（`activity-list`） | `contracts/mini/activity-list.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[activity-list]`` |
| 活动详情（`activity-detail`） | `contracts/mini/activity-detail.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[activity-detail]`` |
| 报名结果（`activity-signup-result`） | `contracts/mini/activity-signup-result.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[activity-signup-result]`` |
| 需求广场（`demand-square`） | `contracts/mini/demand-square.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[demand-square]`` |
| 需求详情（`demand-detail`） | `contracts/mini/demand-detail.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[demand-detail]`` |
| 发布需求（`demand-publish`） | `contracts/mini/demand-publish.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[demand-publish]` + `test_submit_result_contract`` |
| 认证（`profile-verify`） | `contracts/mini/profile-verify.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[profile-verify]`` |
| 我的（`profile-me`） | `contracts/mini/profile-me.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[profile-me]`` |
| 我的需求（`my-demands`） | `contracts/mini/my-demands.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[my-demands]`` |
| 我的报名（`my-signups`） | `contracts/mini/my-signups.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[my-signups]`` |
| 管家对话（`butler-chat`） | `contracts/mini/butler-chat.json` | `tests/test_page_contracts.py::`test_page_response_matches_contract[butler-chat]`` |

## signup_state 枚举与受影响页面

任一值被后端删除时，`tests/test_enum_drift.py::test_each_signup_state_removal_is_detected` 会失败，
并点名下列页面（这些页面的契约 `x-enum-source` 指向 `SIGNUP_STATES`）：

| 枚举值 | 含义 | 受影响页面 |
| --- | --- | --- |
| `pending_review` | 待审核 | `activity-list`、`activity-detail`、`activity-signup-result`、`my-signups` |
| `confirmed` | 已确认 | `activity-list`、`activity-detail`、`activity-signup-result`、`my-signups` |
| `waitlisted` | 候补 | `activity-list`、`activity-detail`、`activity-signup-result`、`my-signups` |
| `checked_in` | 已签到 | `activity-list`、`activity-detail`、`activity-signup-result`、`my-signups` |
| `cancelled` | 已取消 | `activity-list`、`activity-detail`、`activity-signup-result`、`my-signups` |
| `rejected` | 未通过 | `activity-list`、`activity-detail`、`activity-signup-result`、`my-signups` |

枚举「多出」的情形由运行期拦截：响应里出现契约未声明的值时，
`test_runtime_response_with_unknown_enum_value_fails` 让 `jsonschema` 的 `enum` 校验失败。
## 测试环境

用例默认在 `127.0.0.1` 随机空闲端口起本仓库的接口桩（S3-MINI 未交付时的等价测试环境），
跑完即关。接客户/联调环境时只需设两个环境变量，用例、契约、断言都不改：

```bash
export MINI_BASE_URL="https://mini-test.example.internal"
export MINI_TOKEN="<测试环境登录态>"
python -m pytest
```

- `MINI_BASE_URL`：`/api/mini/*` 的基址（不带尾斜杠），就绪探针打 `/api/mini/healthz`；
- `MINI_TOKEN`：请求头 `X-Mini-Token` 的登录态；未设时用接口桩内置令牌。
- 本机回环请求一律 `trust_env=False`，不经过系统代理；超时 10s，环境未就绪 40s 内报错退出。

## 运行与测试

```bash
python -m pip install -r requirements.txt

# 全量用例（自动在 127.0.0.1 随机端口起 uvicorn，跑完即关）
python -m pytest

# 只跑契约主用例 / 枚举漂移用例
python -m pytest tests/test_page_contracts.py
python -m pytest tests/test_enum_drift.py

# 重新生成对照表与运行报告（会再起一次真实 HTTP 服务）
python tools/render_field_map.py
python tools/run_contract_report.py
```

契约草稿由 `tools/build_contracts.py` 从页面模型里写出（`python tools/build_contracts.py`），
生成后即为冻结的交付物；改字段请同时改契约、`types/api.ts` 与页面代码，否则 `pytest` 会失败。

## 枚举漂移演练（验收 2）

后端把 `SIGNUP_STATES` 里的 `cancelled` 删掉后：

- `tests/test_enum_drift.py::test_backend_removing_cancelled_fails_and_names_pages` 失败，
  报错信息点名 `activity-list`、`activity-detail`、`activity-signup-result`、`my-signups`；
- `tests/test_enum_drift.py::test_runtime_response_with_undeclared_enum_value_fails` 覆盖运行期路径：
  响应里出现契约未声明的枚举值时，`jsonschema` 的 `enum` 直接拦截并报页面名；
- `signup_state` 的 6 个值逐个删除都有参数化用例（`test_each_signup_state_removal_is_detected`），每个枚举注册表也各删一值验证；
- `tools/run_contract_report.py` 生成的报告里有同一演练的结论表。

（这两条用「删掉注册表里的值」模拟后端改动，不改生产代码；每个枚举注册表都做了同样的漂移检查。）

## 对接点

- **S3-MINI 会员小程序**：本仓库 `mini/` 是页面与取数的接口桩消费方，真实小程序接入后
  替换 `mini/src/api/client.ts` 的 `baseUrl` 与登录态即可；页面字段使用点变化时重新生成对照表。
- **S2-IAM / 微信登录**：`app/mini/routes.py::require_token` 是登录态桩（`X-Mini-Token`），
  真实网关接入后只替换该依赖，契约不变。
- **数据库**：数据层在 `app/mini/store.py`（内存虚构数据）。接真实 PostgreSQL 16 时替换
  `activity_by_id / demand_by_id / signups_for_member` 等读取函数，路由与契约不变；
  金额字段保持整数分、时间保持带时区 ISO 8601。
- **数据合规**：全部为虚构企业/会员数据（如「示例智能装备有限公司」），无真实个人信息；
  不引入任何向境外发送数据的第三方 SDK。

## 修改边界

- 验收范围内的问题（必需字段判定、枚举集合、页面覆盖、失败信息是否点名页面）免费返工。
- 不含：小程序 UI 视觉稿、真实微信登录与扫码、后端业务接口实现（S3-MINI 工单）、
  客户云环境部署与压测。
