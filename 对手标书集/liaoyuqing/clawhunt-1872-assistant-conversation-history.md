# 会员空间平台 · 助手会话历史（S5-ASST-015）

会员空间平台「员工 AI 助手」的会话历史模块：本人可见的会话列表、标题搜索、入口与时间范围筛选、分页、
标题重命名、归档与隐藏（隐藏后界面不再显示，审计仍可查），以及左侧可折叠的历史栏（今天 / 近 7 天 / 更早）。

本仓库是工单 1872 的可运行交付件，前后端均可独立复跑。**所有数据均为虚构样例，不含任何真实客户名称。**

---

## 1. 依赖与运行环境

后端实际运行时所需组件（生产）：

| 组件 | 版本 | 用途 |
| --- | --- | --- |
| Python | 3.11+（本机验证 3.11.9） | 运行时 |
| FastAPI | 0.136.1 | HTTP 框架 |
| SQLAlchemy | 2.0.49 | ORM |
| Alembic | 1.18.4 | 迁移 |
| PostgreSQL | 16（pgvector 扩展） | 生产库 |
| Redis | 7.x | 会话缓存（预留，DATABASE_URL/REDIS_URL 均从环境变量读取） |

前端：Node.js 18+（本机验证 v26.13.1）、React 18.3.1、TypeScript 5.6.3、TDesign React 1.11、Vite 5.4.11、Vitest 2.1.8。

**配置与密钥只从环境变量读取**，仓库内无任何硬编码凭据：

| 变量 | 说明 | 未设置时 |
| --- | --- | --- |
| `DATABASE_URL` | 生产 PostgreSQL 连接串 | 回退到本地开发串 `postgresql+psycopg://app:app@localhost:5432/member_space`（不含真实口令） |
| `REDIS_URL` | Redis 连接串 | 空，助手缓存关闭 |
| `IAM_CLIENT_ID` / `IAM_CLIENT_SECRET` | S2-IAM 客户端凭据 | 走请求头桩（见下） |
| `VITE_API_BASE` | 前端真实后端前缀 | 走浏览器内 mock |

### 1.1 后端：装依赖 + 跑测试（逐条命令与预期输出）

```powershell
cd backend
pip install -r requirements.txt                                   # 预期：Successfully installed fastapi-0.136.1 sqlalchemy-2.0.49 ...
$env:PYTHONPATH="."
python -m pytest -q                                              # 预期：47 passed，退出码 0
```

日志：`docs/checks/backend-pytest.log`。

```powershell
cd backend
$env:DATABASE_URL="postgresql+psycopg://app:app@127.0.0.1:5432/member_space"
$env:PYTHONPATH="."
alembic upgrade head                                             # 预期：Running upgrade  -> 0001_assistant_history
python -m uvicorn app.main:app --port 8000                       # 预期：Uvicorn running on http://127.0.0.1:8000
```

无 PostgreSQL 实例时，测试用 SQLite 内存库跑通同一套 SQLAlchemy 模型与服务层逻辑（`backend/tests/conftest.py`），
生产连接串由 `DATABASE_URL` 注入，见 `backend/app/config.py` 与 `backend/alembic/env.py`。

### 1.2 前端：装依赖 + 测试 + 类型检查 + 构建

```powershell
npm install                                                      # 预期：added ~200 packages，退出码 0
npm test                                                         # 预期：2 个测试文件 / 29 个用例全过，退出码 0
npx tsc --noEmit                                                 # 预期：无输出，退出码 0
npx vite build                                                   # 预期：dist/index.html + assets/*.js + assets/*.css，退出码 0
```

日志：`docs/checks/frontend-npm-test.log`、`docs/checks/frontend-tsc.log`、`docs/checks/frontend-build.log`。

### 1.3 哪些是 mock / 桩，对接点在哪

| 位置 | 类型 | 说明 | 上线对接点 |
| --- | --- | --- | --- |
| `backend/app/iam.py`（`get_principal`） | **桩** | 从 `X-Actor-Id` / `X-Actor-Role` / `X-Org-Id` / `X-Site-Id` 请求头解析主体，不做令牌校验 | 换成 S2-IAM 校验：用 `IAM_CLIENT_ID` / `IAM_CLIENT_SECRET` 调 IAM 的令牌内省接口，把返回的 user/org/site/role 装进同一个 `Principal` 数据类，路由层无需改动 |
| `backend/app/iam.py`（`require_audit_role`） | 真实逻辑 | 非审计角色访问审计接口返回 403 | —— |
| `src/mocks/mockApi.ts` | **前端 mock** | 浏览器内内存实现四个接口 + 审计查询，供纯前端演示与组件测试 | 设置 `VITE_API_BASE` 后 `src/pages/AssistantPage.tsx` 用 `HttpAssistantApi`（`src/lib/api.ts`）打真实后端，接口路径与 mock 完全一致 |
| `src/mocks/conversations.ts` | 虚构数据 | 7 条会话 + 3 组消息，日期以加载当天为锚（0/0/3/5/6/30/45 天前） | —— |
| 工作台（S2-WB）入口参数 `entry` | 桩 | 接受 `workbench` / `miniapp` / `dashboard` / `site` 四个枚举值 | 由 S2-WB 在发起会话时写入，后端只做等值筛选 |
| 助手回答来源 | 桩 | 本模块只管历史与轨道动作，不生成回答 | 由助手服务在写 `assistant_messages` 时回填 |

---

## 2. 接口契约

基址：`/api/assistant/conversations`。全部接口只返回**当前主体本人**的数据；他人的会话与消息一律 404（不返回 403，避免探测存在性）。

### 2.1 `GET /api/assistant/conversations`

| 参数 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `q` | string ≤100 | 空 | 标题关键词，大小写不敏感（`ILIKE`），`%` 与 `_` 按字面量转义 |
| `entry` | enum | 空 | `workbench` / `miniapp` / `dashboard` / `site` |
| `from` / `to` | date | 空 | 按 `last_message_at` 的日期区间，闭区间 |
| `page` | int ≥1 | 1 | 页码，超出范围返回空数组 |
| `page_size` | int 1–20 | 20 | 服务端上限 20，超过按 20 处理 |

过滤条件：`owner_id = 当前主体` **且** `org_id = 当前组织` **且** `deleted_at IS NULL` **且** `hidden_by_user = false` **且** `status IN ('active','archived')`，
按 `last_message_at DESC, id DESC` 稳定排序。

```json
{
  "items": [
    {
      "id": "8f1c…", "title": "季度会员增长复盘", "entry": "workbench",
      "status": "active", "last_message_at": "2026-11-26T10:15:00+00:00",
      "message_count": 8, "created_at": "2026-11-26T09:50:00+00:00"
    }
  ],
  "total": 7, "page": 1, "page_size": 20, "has_more": false
}
```

### 2.2 `GET /api/assistant/conversations/{id}/messages`

`page` / `page_size`（默认 20，上限 100），按 `seq ASC` 返回。非本人或不存在 → 404 `{"detail":{"code":"conversation_not_found"}}`。

### 2.3 `PATCH /api/assistant/conversations/{id}`

请求体（`extra="forbid"`）：`{"title": "1–30 字"}` 或 `{"status": "archived"}`（也接受 `"active"`，用于恢复）。
标题先去首尾空白，空串或超过 30 字 → 422，`loc` 指向 `body.title`。至少提供其中一个字段。成功返回更新后的会话对象。

### 2.4 `DELETE /api/assistant/conversations/{id}`

软隐藏：置 `hidden_by_user = true`、`hidden_at = now()`，写一条 `audit_log`（`action = assistant.conversation.hide`），
**不物理删除**，返回 204。重复删除幂等（仍 204）。列表接口随后不再返回该会话。

### 2.5 审计接口（只读，仅审计角色）

`GET /api/audit/assistant/conversations/{id}`，带会话、消息与轨道记录。非 `audit` 角色 → 403。
管理员与主管**不能**通过上面 4 个接口读取他人会话，他人会话只能由审计角色经此接口查看。

---

## 3. 可见性与数据规则

- **数据范围**：所有查询以 `owner_id = principal.user_id` 为第一条件，管理员/主管角色不放大范围（无 `role in (...) → 放宽 owner` 的分支）。
- **状态**：只有 `active` 与 `archived` 可见；`hidden_by_user` 的会话对本人也不可见。
- **软删除**：业务表统一带 `id(UUID)` / `org_id` / `site_id` / `created_at` / `created_by` / `updated_at` / `deleted_at`；
  `deleted_at` 与 `hidden_by_user` 语义不同：前者是组织级删除，后者是本人隐藏。
- **审计留痕**：隐藏、重命名、归档都写 `audit_log`（`actor_id` / `actor_role` / `action` / `target_type` / `target_id` / `detail` / `occurred_at`）。
- **索引**：`idx_conv_owner_status_lma`（`owner_id, status, last_message_at`）与 `idx_conv_owner_hidden`（`owner_id, hidden_by_user`）支撑列表主查询。
- 金额字段不在本模块；若涉及，统一以「分」存整数（平台约定，本模块无金额）。

---

## 4. 历史栏交互

- 左侧历史栏 280px，折叠后 48px，折叠状态存 `localStorage["assistant.history.collapsed"]`，刷新后保持。
- 分组按**本地自然日**切分（不是滚动 7×86400 秒）：今天 / 近 7 天（1–7 天前）/ 更早（>7 天）；空组不渲染标题。
- 搜索输入 300ms 防抖，结果按同样三组归并，并显示「搜索结果 N 条」。
- 行内重命名：Enter 提交、Esc 取消、超过 30 字标红并提示「超出 30 字，未提交」，不发请求。
- 删除二次确认，文案含「审计仍可查」；乐观更新失败回滚。
- 点击 7 天前的会话：提示「将按你当前的权限重新回答」，右侧同时显示常驻提示条。

---

## 5. 目录结构

```
backend/
  app/api/conversations.py      4 个会话接口
  app/api/audit.py              审计接口
  app/services/conversation_service.py   数据范围、状态、搜索、软隐藏
  app/models/assistant.py       会话 / 消息 / 审计日志
  app/models/base.py            UUID 主键与 org/site/软删除 mixin
  app/schemas/assistant.py      请求与响应模型
  app/iam.py                    S2-IAM 桩（接口见 1.3）
  alembic/versions/0001_assistant_conversation_history.py
  tests/                        test_visibility.py / test_list_and_search.py / test_patch_and_delete.py
src/
  components/assistant/HistorySidebar.tsx, ConversationItem.tsx
  hooks/useConversations.ts
  lib/grouping.ts, api.ts, types.ts
  mocks/conversations.ts, mockApi.ts
  pages/AssistantPage.tsx
  test/grouping.test.ts, history.test.tsx
docs/screenshots/               6 张验收截图
docs/checks/                    四条命令的原始日志
```

---

## 6. 验收截图

| 文件 | 内容 |
| --- | --- |
| `docs/screenshots/01-history-three-groups.png` | 历史栏「今天 / 近 7 天 / 更早」三组与计数（AC4） |
| `docs/screenshots/02-history-collapsed.png` | 折叠态 48px |
| `docs/screenshots/03-history-search.png` | 搜索「会员」→ 搜索结果 2 条 |
| `docs/screenshots/04-row-menu.png` | 行内 ⋯ 菜单（重命名 / 归档 / 删除） |
| `docs/screenshots/05-rename-too-long.png` | 标题 33 字时标红「超出 30 字，未提交」 |
| `docs/screenshots/06-permission-notice.png` | 继续 7 天前会话时提示「将按你当前的权限重新回答」 |

截图复跑（需要 Playwright，仅截图用，不参与构建与测试）：

```powershell
npx vite build
npx vite preview --port 4173 --strictPort           # 另一个终端保持运行
npm i --no-save playwright                          # 首次
node scripts/screenshot.mjs                         # 预期：screenshots done，docs/screenshots 下 6 张 png
```

---

## 7. 合规说明

- 未引入任何向境外发送数据的第三方 SDK：前端仅 React / TDesign / Vite，无统计或埋点依赖；后端无外部上报客户端。
- 所有密钥与配置来自环境变量，仓库历史内无凭据（已用 `git grep` 扫全历史确认）。
- 测试与截图数据全部虚构，不含客户名称。
