# 会员空间平台 · 资源发布与编辑接口

会员端发布资源的三个接口：新建（存草稿 / 直接提交）、编辑本企业指定状态的资源、提交审核。
提交审核时按固定顺序做四项准入检查，并接入审核队列（当前为可替换的桩实现）。

技术栈：Python 3.11+ / FastAPI / SQLAlchemy 2 / Pydantic 2。默认用 SQLite 独立复跑，
零外部依赖；切换 PostgreSQL 只需改 `DATABASE_URL` 环境变量。

## 接口

| 方法 | 路径 | 作用 |
| --- | --- | --- |
| POST | `/api/mini/resources` | 新建资源，`action=save_draft` 存草稿，`action=submit` 直接提交 |
| PUT | `/api/mini/resources/{id}` | 编辑本企业 `draft` / `rejected` / `offline` 资源 |
| POST | `/api/mini/resources/{id}/submit` | 提交审核，支持 `?force=true` |

认证用可注入的当前企业上下文，请求头 `X-Org-Id` / `X-Site-Id` / `X-Actor`，
缺少前两个返回 401。测试全部使用固定虚构企业，不含任何真实租户数据。

## 状态机

```
draft ──submit──> pending_review ──员工审核──> published / rejected / offline
                     ▲                              │
                     └──────── 重新提交 ◀───────────┘
```

编辑与重新提交只允许 `draft`、`rejected`、`offline`；对 `pending_review`
或 `published` 的资源做这两种操作返回 409 `RESOURCE_NOT_EDITABLE`。

## 字段校验

校验器在 `app/mini/resources/validation.py`，失败统一返回 422，
`detail.code=VALIDATION_ERROR`，`detail.errors[]` 里逐项给出**具体命中的字段名与错误码**：

| 字段 | 规则 | 错误码 |
| --- | --- | --- |
| `type` | 必填非空 | `MISSING_TYPE` |
| `category` | 必填且属于 8 个分类 | `MISSING_CATEGORY` / `INVALID_CATEGORY` |
| `title` | 5–30 字 | `INVALID_TITLE_LENGTH` |
| `description` | 20–1000 字 | `INVALID_DESCRIPTION_LENGTH` |
| `industry_tags` | ≤5 个且在标签字典中 | `TOO_MANY_INDUSTRY_TAGS` / `INVALID_INDUSTRY_TAGS` |
| `images` | ≤6 张且必须是本人上传的文件 id | `TOO_MANY_IMAGES` / `INVALID_IMAGE_FILE` |
| `expire_days` | 只能是 30 / 60 / 90 | `INVALID_EXPIRE_DAYS` |

`prefill_log_id` 可选；提交成功后回填对应预填记录 `adopted=true`。

## 提交时的四项检查（按序短路）

1. **联系方式检测** —— 标题与描述匹配手机号 / 座机 / 邮箱 / 微信号 / QQ 号五类模式，
   命中返回 422 `CONTACT_NOT_ALLOWED`，响应里带 `fields`（命中哪个字段）与
   `categories`（命中哪几类）。
2. **微信 msgSecCheck** —— 可注入客户端，命中返回 422 `CONTENT_RISKY`。
3. **每日提交频率** —— 同一企业每天最多 5 条，第 6 条返回 429 `RATE_LIMITED`。
4. **标题相似度** —— 与本企业 30 天内已发布资源比对，`difflib.SequenceMatcher` 比值
   ≥ 0.9 返回 409 `DUPLICATE_SUSPECTED`；带 `force=true` 可再提交，成功后资源上
   `force_submitted=true`，提交日志 `force_flag=true` 留痕。

顺序即短路顺序：前一项不通过不会消耗后面的检查，也不会写提交日志或触发审核队列。

### 频率限制口径

**存草稿不计入提交次数。** 计数只读 `mini_resource_submit_log`，该表只在
「提交审核成功」时写入一条（`action=submit` 新建或 `/submit` 提交）。因此同一企业
一天内可以先存任意多条草稿，再用满 5 次提交额度。日期口径取服务端时间
`date.today().isoformat()`，落在 `submit_date` 列上。

## 表结构

所有业务表统一带 `id(UUID)` / `org_id` / `site_id` /
`created_at` / `created_by` / `updated_at` / `deleted_at`（软删除）。

| 表 | 用途 |
| --- | --- |
| `mini_resources` | 资源主表，含状态与 `force_submitted` |
| `mini_resource_files` | 本人上传文件登记，校验 `images` 归属 |
| `mini_industry_tags` | 行业标签字典 |
| `mini_prefill_logs` | 预填记录，提交后回填 `adopted` |
| `mini_resource_submit_log` | 提交计数与历史标题比对依据 |

## 对接点（外部依赖用桩先行）

- **微信 msgSecCheck**：`app/msgsec.py` 定义 `MsgSecClient` 协议，默认
  `StubMsgSecClient` 只按给定文本集合判定；接真实服务时替换
  `app.state.msgsec_client` 即可，路由与业务逻辑无需改动。
- **资源审核队列**：`app/review_queue.py` 的 `ReviewQueueStub` 记录收到的资源 id。
  提交成功后写入其审核队列；对接真实资源对接模块时实现同签名 `enqueue(resource_id)` 即可。
- 图片由员工在审核队列中人工审核，本服务只负责把资源推进到 `pending_review`。

## 安装与运行

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host <绑定地址> --port <端口>
```

数据库地址、每日上限、相似度阈值、各项长度上限均从环境变量读取（见 `app/config.py`），
代码里不写死任何密钥。

## 测试

```bash
python -m pytest -v
```

实际结果（本机 Python 3.11.9 / pytest 8.4.2，完整输出见 `docs/test-run.log`）：

```
55 passed, 1 warning in 15.35s
```

联系方式样例集单独跑（完整输出见 `docs/contact-samples.log`）：

```
32 passed, 1 warning in 20.51s
```

有用例全部使用虚构数据：样例号码用 `13800000000` 这类假号段，邮箱一律
`.invalid` 域名，企业、站点、操作人都是 `*-fictional-*` 形式的虚构值。

## 测试覆盖与验收对应

| 验收点 | 测试文件 | 用例 |
| --- | --- | --- |
| 存草稿 | `tests/test_create_and_submit.py` | `test_save_draft_creates_draft_resource` |
| 直接提交 | `tests/test_create_and_submit.py` | `test_direct_submit_creates_pending_review` |
| 编辑驳回资源 | `tests/test_edit_rejected.py` | `test_edit_rejected_resource_succeeds` |
| 6 类字段校验 | `tests/test_field_validation.py` | `test_field_validation_returns_422_with_hit_field`（6 组参数） |
| 单日第 6 条 429 | `tests/test_rate_limit.py` | `test_sixth_submit_returns_429` |
| 草稿不占提交额度 | `tests/test_rate_limit.py` | `test_drafts_do_not_count_toward_submit_quota` |
| 30 条联系方式样例 | `tests/test_contact_detection.py` | `test_contact_detection_sample`（30 组参数） |
| 相似标题 409 / force 通过 | `tests/test_duplicate_title.py` | `test_similar_title_returns_409_then_force_succeeds` |
| 审核队列桩收到资源 id 且状态 pending_review | `tests/test_review_queue.py` | `test_review_queue_stub_receives_resource_id` |
| msgSecCheck 命中 / 不命中 | `tests/test_msgsec.py` | `test_msgsec_hit_returns_422_content_risky` / `test_msgsec_no_hit_passes` |
| 跨企业隔离 | `tests/test_tenant_isolation.py` | `test_other_org_cannot_edit_resource` / `test_other_org_cannot_submit_resource` / `test_images_owned_by_another_org_are_rejected` |

## 目录

```
app/
  main.py            应用装配与桩注入
  config.py          环境变量配置
  db.py              引擎、会话、声明式基类
  models.py          五张业务表
  deps.py            当前企业上下文
  schemas.py         请求 / 响应模型
  msgsec.py          msgSecCheck 客户端与桩
  review_queue.py    审核队列桩
  seed.py            标签字典初始化
  mini/resources/
    routes.py            三个接口
    service.py           业务逻辑与四项提交检查
    validation.py        字段校验
    contact_patterns.py  联系方式正则表
tests/               按验收点拆分的接口测试
docs/                真实测试输出
```