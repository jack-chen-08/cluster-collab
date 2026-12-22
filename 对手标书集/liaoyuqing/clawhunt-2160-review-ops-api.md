# 会员空间平台 · 复核操作接口（工单 2160）

面向员工的复核队列接口：草稿列表、详情、内容修改，以及七个状态机动作
（确认 / 提交审批 / 审批通过 / 退回 / 驳回 / 撤回 / 采纳）。所有写操作都带
lock_version 乐观锁，全部按 org + site 数据域隔离。

技术栈：Python 3.11、FastAPI 0.115、SQLAlchemy 2.0、Alembic 1.14、PostgreSQL 16。

## 1. 接口清单

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | /api/review/drafts | 列表，支持 status / level / feature_code / box / page |
| GET | /api/review/drafts/{id} | 详情，含 ai_content、current_content、字段级差异、动作时间线 |
| PATCH | /api/review/drafts/{id}/content | 修改内容，仅 pending_review |
| POST | /api/review/drafts/{id}/confirm | 确认 |
| POST | /api/review/drafts/{id}/submit-for-approval | 提交审批 |
| POST | /api/review/drafts/{id}/approve | 审批通过 |
| POST | /api/review/drafts/{id}/return | 退回 |
| POST | /api/review/drafts/{id}/reject | 驳回 |
| POST | /api/review/drafts/{id}/withdraw | 撤回 |
| POST | /api/review/drafts/{id}/adopt | 采纳 |

box 取值：to_review（待我复核，即 pending_review）、to_approve（待我审批，即
pending_approval）、drafted_by_me（我起草的）。

OpenAPI 文档：docs/openapi.json，由 scripts/dump_openapi.py 生成；服务启动后也可
在 /docs 查看交互式文档。

## 2. 状态机

    draft --confirm--> pending_review --submit_for_approval--> pending_approval
                                  |                                   |
                                  |                          approve --> approved --adopt--> adopted
                                  |                          return  --> returned --confirm--> pending_review
                                  |                          reject  --> rejected
                                  +--withdraw--> withdrawn   （pending_approval 同样可 withdraw）

每个动作在 app/state.py 的 TRANSITIONS 里显式声明「允许的源状态集合 + 目标状态」，
当前状态不允许该动作时返回 HTTP 409、错误码 INVALID_STATE。

## 3. 权限矩阵

矩阵是 4 行 × 7 个动作 = 28 格：三个可登录角色，加上「其他 site 的员工」。
下表由 scripts/render_matrix.py 从 app/permissions.py 渲染，文档与代码同源：

| 角色 \ 动作 | 确认 | 提交审批 | 审批通过 | 退回 | 驳回 | 撤回 | 采纳 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 普通员工 | 允许 | 允许 | 403 | 403 | 403 | 允许 | 403 |
| 主管 | 允许 | 允许 | 允许 | 允许 | 允许 | 403 | 允许 |
| 网关管理员 | 允许 | 允许 | 允许 | 允许 | 允许 | 允许 | 允许 |
| 其他 site 的员工 | 404 | 404 | 404 | 404 | 404 | 404 | 404 |

28 格中 16 格允许、5 格拒绝、7 格跨 site 返回 404。每一格都有独立测试，见
tests/test_permission_matrix.py；用例按 role-action 参数化，末行打印
MATRIX_CELLS=28 / PASSED=28 供核对。

「其他 site 的员工」这一行撞的是数据域隔离而不是角色权限：请求先按 org + site
查草稿，查不到就直接 404 NOT_FOUND，不会走到权限判定，所以期望是 404 而不是 403。
该行 7 个动作各有一条参数化用例，与其余 21 格一起计入 28 格。

## 4. 错误码

| 状态码 | code | 场景 |
| --- | --- | --- |
| 401 | UNAUTHENTICATED | 请求头缺失身份或桩目录里查不到 |
| 401 | INVALID_ACTOR_TOKEN | 令牌格式不对，或签名与声明不匹配 |
| 401 | ACTOR_TOKEN_EXPIRED | 令牌时间戳超出允许的时钟容差 |
| 403 | FORBIDDEN | 角色无权执行该动作 |
| 404 | NOT_FOUND | 资源不存在，或不在本 org / 本 site 数据域内 |
| 409 | VERSION_CONFLICT | lock_version 与库中当前值不一致 |
| 409 | INVALID_STATE | 当前状态不允许该动作 |
| 422 | CONTENT_SCHEMA_INVALID | 修改后的内容未通过 schema 校验 |

所有非 2xx 响应统一信封：{"error": {"code": ..., "message": ..., "detail": {...}}}。

## 5. 配置（全部来自环境变量，无代码内默认值）

| 变量 | 说明 |
| --- | --- |
| DATABASE_URL | 数据库连接串，驱动为 postgresql+psycopg |
| REVIEW_IAM_MODE | 目前只接受 stub（S2-IAM 未上线） |
| REVIEW_IAM_STUB_FILE | 身份桩目录 JSON 路径 |
| REVIEW_CONTENT_SCHEMA_FILE | 内容 JSON Schema 路径 |
| REVIEW_PAGE_SIZE | 默认每页条数 |
| REVIEW_MAX_PAGE_SIZE | 每页条数上限 |
| REVIEW_ACTOR_SIGNING_KEY | 调用方令牌的 HMAC 密钥，长度必须 >= 32，无默认值 |
| REVIEW_ACTOR_CLOCK_TOLERANCE_SECONDS | 令牌时钟容差，取值 1..300 秒 |

缺任何一项、或取值非法，app/config.py 都会抛 ConfigError 让进程启动失败，
不会带着猜测的默认值跑起来。

## 5.1 调用方身份怎么验

请求头 X-Review-Actor 是单头自证格式，三段用点号分隔：

    <actor_id>.<ts>.<sig>

ts 是 unix 秒；sig 是 HMAC_SHA256(REVIEW_ACTOR_SIGNING_KEY, actor_id + "|" + ts)
的小写 hex。校验顺序是格式 -> 时钟容差 -> 签名，签名用 hmac.compare_digest
做常量时间比对；任何一步不过都是 401，响应体里不回显期望签名或密钥。

只带 actor_id 的明文头一律 401，不会退化成「相信调用方自报身份」。验签通过后
才去 S2-IAM 接口桩里查 org / site / roles，因此桩文件本身不构成身份凭据。

签名密钥只从环境变量读，代码里没有默认值；令牌的签发与吊销仍属于 S2-IAM，
本工单只做校验侧。

## 6. 依赖对接点（S2-IAM）

身份、角色与数据范围由 S2-IAM 工单提供，本单先用接口桩
app/iam.py 的 StubIdentityService：从 REVIEW_IAM_STUB_FILE 指向的 JSON 读取
actor_id / org_id / site_id / roles。换成真实服务时只需替换该类的 resolve 实现，
调用方 app/deps.py 的 get_principal 不变。

调用方身份通过请求头 X-Review-Actor 传入并**在本服务内验签**（见 5.1）；
真实环境下令牌由 S2-IAM 或网关注入。

## 7. 运行与测试

    pip install -r requirements-dev.txt
    alembic upgrade head
    python -m scripts.dump_openapi
    python -m pytest

启动服务：

    uvicorn app.main:app --host <监听地址> --port <端口>

测试需要 8 个环境变量（见第 5 节），缺失时 pytest 直接报 UsageError 并列出缺项，
不会静默跳过。

### 7.1 离线自检（不连数据库、不读环境变量）

    python -m pytest -m "not db" --offline
    python scripts/offline_check.py

第一条跑 76 条纯逻辑用例：--offline 关掉环境变量硬检查与迁移 / 清库夹具，
-m "not db" 只选不请求 client / engine 的用例；第二条只依赖标准库，断言状态机
9 组合法迁移、28 格权限矩阵、8 个必填变量缺失即 ConfigError、令牌签名错误与过期
两条拒绝路径，末行打印 OFFLINE CHECK: PASS。需要 PostgreSQL 的 57 条由
tests/conftest.py 自动打 db 标记，去掉 --offline 即恢复 133 条全量。

## 8. 测试结果

最近一次在本机 PostgreSQL 16 上全量运行：133 passed，末行
MATRIX_CELLS=28 PASSED=28；离线子集 76 passed, 57 deselected，自检脚本
OFFLINE CHECK: PASS。逐条命令与真实末行见 docs/checks/（01–09 需库，10–11 离线）。
反向对照（改坏权限矩阵、去掉乐观锁条件更新、把验签改成恒真）均为先变红、
还原后变绿。

## 9. 数据

全部为虚构数据（fixtures/iam_stub.json 与测试里的样例内容），不含任何真实
个人信息或企业信息。
