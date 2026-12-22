# 会员空间平台 · 开放平台首批对外 API（合同草稿 + 可执行校验）

订单 2533【S6-PLAN-019】的交付工程：把「开放平台首批对外 API 清单 + OpenAPI 3.1 草稿 + 权限/限流/版本策略」做成**可运行、可复现**的仓库，而不是只交一份 YAML。

- 合同：`openapi/openapi.yaml`（OpenAPI **3.1.0**，12 个接口，统一 `/open/v1` 前缀）
- 文档：`docs/api-inventory.md`（接口清单说明、权限矩阵、限流、版本策略、错误码表、幂等/金额/分页约定、S2-IAM/S2-CRM 对接点）
- 静态文档：`docs/redoc.html`（**单文件、0 外部资源引用**，双击即可离线打开）
- 校验：Spectral 自定义规则集 + 契约自检脚本 + 反向对照 + 27 个 pytest 用例
- 桩服务：`service/openapi_stub`（FastAPI，内存数据，验证合同里的幂等/金额/分页/限流语义）

## 1. 交付物与 AC 对应

| AC | 要求 | 产物 | 证据 |
| --- | --- | --- | --- |
| 1 | 12 个接口 + Spectral 0 error | `openapi/openapi.yaml`、`openapi/ruleset.yaml`、`openapi/functions/*.js` | `docs/checks/spectral.log`、`docs/checks/contract.log` |
| 2 | 每接口 scope/错误码/示例，示例虚构 | 同上（21 schemas、7 类错误响应、每个 2xx 与错误示例） | `docs/checks/contract.log`、`docs/checks/ac-states.log` |
| 3 | 写接口 Idempotency-Key；金额 integer 分 | 5 个写接口（含 DELETE）声明头；8 个 `*_cents` 金额字段 | `docs/checks/contract.log`、`docs/checks/pytest.log` |
| 4 | Redoc 静态 HTML 本地可开 | `docs/redoc.html`、`scripts/build_redoc.py` | `docs/checks/redoc-build.log`、`docs/checks/redoc-offline.log`、`docs/checks/browser.log`、`docs/checks/redoc-render.png` |

四个校验脚本本身也被反向对照检验：`scripts/negative_control.py` 会故意破坏合同 7 次，要求校验器每次都变红（`docs/checks/negative-control.log`）。

## 2. 目录

```text
openapi/openapi.yaml          # 合同正文（OpenAPI 3.1.0）
openapi/ruleset.yaml          # Spectral 规则集：spectral:oas + 5 条项目自定义规则
openapi/functions/*.js        # 自定义规则实现（前缀/scope/契约/幂等/金额）
scripts/check_contract.py     # 契约自检：把 4 条 AC 拆成 16 项断言
scripts/negative_control.py   # 反向对照：7 个破坏用例必须让校验器变红
scripts/build_redoc.py        # 生成离线单文件 Redoc（内联 bundle、去 CDN/字体外链）
scripts/verify.py             # 一条命令跑完全部校验并产出 docs/checks/*.log
service/openapi_stub/         # FastAPI 桩服务（内存数据 + 幂等/限流/分页/金额语义）
tests/                        # 27 个 pytest 用例
docs/api-inventory.md         # 接口清单说明（交付物之一）
docs/redoc.html               # 静态文档（交付物之一）
docs/checks/                  # 全部校验日志与 AC 状态表（生成物，已入库便于复核）
```

## 3. 运行环境

- Python **3.11+**（本机实测 3.11.16）
- Node.js **18+**（本机实测 v22，用于 Spectral / Redocly）
- 浏览器**可选**：Edge/Chrome 仅用于第 6 步断网渲染取证；缺失时该步自动 `[SKIP]`，其余 6 步照常、整体仍 `RESULT: PASS`
- 不需要数据库、不需要网络：桩服务纯内存；静态文档已内联全部资源

依赖版本固定在 `requirements.txt` 与 `package.json`：fastapi 0.115.6 / uvicorn 0.34.0 / pydantic 2.10.4 / httpx 0.28.1 / pytest 8.3.4 / PyYAML 6.0.2 / jsonschema 4.23.0；@stoplight/spectral-cli 6.17.1 / @redocly/cli 1.34.25 / redoc 2.5.3。

安装：

```bash
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt   # PowerShell: .\.venv\Scripts\python.exe -m pip install -r requirements.txt
npm install
```

## 4. 一条命令复现全部校验

```bash
python scripts/verify.py
```

依次执行并写日志（每份日志都带实际命令与 EXIT）：

1. `npx spectral lint openapi/openapi.yaml --ruleset openapi/ruleset.yaml -f json` → `docs/checks/spectral.log`
2. `python scripts/check_contract.py` → `docs/checks/contract.log`
3. `python -m pytest -q` → `docs/checks/pytest.log`
4. `python scripts/build_redoc.py` → `docs/checks/redoc-build.log`（产物 `docs/redoc.html`）
5. 对 `docs/redoc.html` 做静态离线自查（0 外部资源引用）→ `docs/checks/redoc-offline.log`
6. Edge/Chrome headless 断网渲染 + 截图 → `docs/checks/browser.log`、`docs/checks/redoc-dom.html`、`docs/checks/redoc-render.png`（**可选步骤**：未找到浏览器或浏览器不支持 `--host-resolver-rules` 时自动 `[SKIP]`，由第 5 步 0 外部资源兜底，整体仍 `RESULT: PASS`/EXIT=0；也可 `python scripts/verify.py --no-browser` 主动跳过）
7. `python scripts/negative_control.py` → `docs/checks/negative-control.log`

最后汇总成 `docs/checks/ac-states.log`：每行 `AC | 状态项 | 期望值 | 实测值 | 证据文件`，值全部来自本次运行的真实输出，不手写。

单独跑某一步：

```bash
npx spectral lint openapi/openapi.yaml --ruleset openapi/ruleset.yaml
python scripts/check_contract.py      # RESULT: PASS / FAIL 与 16 项明细
python -m pytest -q                   # 27 passed
python scripts/build_redoc.py         # docs/redoc.html，0 外部资源引用
```

## 5. 起桩服务（可选，用来手工打接口）

```bash
$env:OPEN_PLATFORM_TOKENS_FILE='service/openapi_stub/tokens.demo.json'  # 虚构 demo 租户（随机 UUID，不对应真实企业）
$env:OPEN_CURSOR_SECRET='local-dev-only'
python -m uvicorn openapi_stub.main:app --app-dir service --port 8080
# 另一个终端（token 取 tokens.demo.json 中的虚构值 tok_demo）
curl -H "Authorization: Bearer tok_demo" http://127.0.0.1:8080/open/v1/events
```

配置只从环境变量读取，仓库不落任何真实密钥：`OPEN_PLATFORM_TOKENS`（内联 JSON 数组，token→应用/企业/scope，生产由 S2-IAM 注入）或 `OPEN_PLATFORM_TOKENS_FILE`（指向 JSON 文件；仓库内 `service/openapi_stub/tokens.demo.json` 是虚构 demo 租户，UUID 随机生成、不对应真实企业，仅本地演示用）、`OPEN_CURSOR_SECRET`、`RATE_LIMIT_MAX`(120)、`RATE_LIMIT_WINDOW_SECONDS`(60)、`CURSOR_TTL_SECONDS`(86400)、`IDEMPOTENCY_TTL_SECONDS`(86400)、`SLOT_MINUTES`(30)、`SERVICE_FEE_BPS`(500)、`BOOKING_MAX_DAYS_AHEAD`(60)、`BOOKING_MIN_MINUTES`(30)、`BOOKING_MAX_MINUTES`(240)、`WEBHOOK_DOMAIN_ALLOWLIST`、`PAGE_DEFAULT_LIMIT`(20)、`PAGE_MAX_LIMIT`(100)。

`uvicorn openapi_stub.main:app` 依赖 `create_app()` 从环境变量装配 Settings；生产环境换成真实 IAM 校验即可，业务路径与合同不变。

## 6. 关键约定（合同与桩服务一致）

- **鉴权**：OAuth 2.1 `client_credentials` 换 bearer token（`https://auth.member-space.test/oauth2/token`），token 绑定「应用 + 已授权企业」，不接受参数切换企业；越权 403 `insufficient_scope`。
- **scope**：10 个，按接口声明（见 `docs/api-inventory.md` 权限矩阵），每个 operation 都有 `x-required-scope`，Spectral `operation-scope` 规则强制。
- **错误信封**：`{"error":{"code","message","request_id","details"}}`，`code` 15 项枚举，客户端按 code 分支，不解析 message。
- **幂等**：5 个写接口（POST registrations / POST bookings / PATCH profile / POST webhook subscriptions / DELETE subscription）**全部**声明 `Idempotency-Key`（因 DELETE 也改状态，按「所有写接口」从严要求）；首次 201（POST）或 200，同 key 重放 200 且 `Idempotency-Replayed: true`，同 key 不同 body 409 `idempotency_key_reuse`。
- **金额**：一律整数「分」，字段名 `_cents`，`type: integer, format: int64`；共 8 个金额字段；服务费 = 小计 × `SERVICE_FEE_BPS`/10000（默认 5%），整数运算不出现浮点。
- **分页**：cursor（不透明、HMAC 签名、默认 TTL 24h）+ limit（默认 20，最大 100）；过期游标 400 `cursor_expired`。
- **限流**：按 `app + endpoint` 计数，120 次/60 秒；超限 429 `rate_limited` + `Retry-After` + `X-RateLimit-Reset`。
- **版本**：路径版本 `/open/v1`，破坏性变更升 `/open/v2`；`info.version` 用 `0.1.0-draft` 表示草稿。

## 7. 与 S2-IAM / S2-CRM 的对接点（本仓库用桩）

| 依赖 | 桩位置 | 生产替换点 | 说明 |
| --- | --- | --- | --- |
| S2-IAM 身份与 scope | `service/openapi_stub/config.py` 的 `Principal` + `OPEN_PLATFORM_TOKENS` / `OPEN_PLATFORM_TOKENS_FILE`（仓库内 demo 为虚构数据）；`main.py` 的 `current_principal()` | 校验真实 bearer token，回填 `org_id/site_id/scopes`；`require_scope()` 不改 | 合同只约定 401/403 语义与 10 个 scope，不绑定 IAM 内部实现 |
| S2-IAM 数据范围 | 桩内按 `org_id`/`site_id` 过滤（跨企业访问返回 403 `member_not_authorized`） | 换成 IAM 下发的数据范围策略 | 接口不接受 `org_id` 参数，范围只来自 token |
| S2-CRM 企业档案 | `store.py` 的 `FakeData.profile`（内存） | `GET/PATCH /open/v1/company/profile` 读写 CRM | `PATCH` 用 `if_version` 做乐观锁，冲突 409 `version_conflict` |
| 活动/空间/预订/知识库/Webhook | `store.py` 的 `FakeData` | 各业务域服务 | 合同不依赖具体存储 |

## 8. 数据虚构声明

`openapi.yaml` 中所有示例（21 个 schema、每个接口的 2xx 与错误示例、共 27 处示例体）、`service/openapi_stub/tokens.demo.json` 的 demo 租户（org/site UUID 随机生成）与桩服务内存数据**全部虚构**：企业/活动/空间名称均为占位（如 `Example Org`、`Demo Space`），邮箱用 RFC 6761 保留域（示例取 `.test`），主机名用 `*.member-space.test`，不含任何真实客户名、真实手机号或真实域名。`scripts/check_contract.py` 里有一条断言专门守这个（邮箱域名白名单 + 手机号正则，失败明细已脱敏）；`scripts/scan_pii.py` 对 `git ls-files` 全量文本做同口径扫描（邮箱仅 `.test`/`.example`，无 11 位手机号、无 `+86` 号码）。

## 9. 已知边界

- 合同是**草稿**：`info.version = 0.1.0-draft`，未冻结，首批只覆盖 12 个接口。
- 桩服务不落库、不实现真实 OAuth 发 token 流程（只按 token 查 Principal），不实现真实 webhook 投递。
- `docs/checks/redoc-render.png` 是 headless Edge 在 `--host-resolver-rules` 断网下渲染的截图，用于证明「本地直接打开」；不同机器字体略有差异。
