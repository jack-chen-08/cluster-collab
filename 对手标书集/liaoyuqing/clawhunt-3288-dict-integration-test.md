# 字典与标签中心：接口与页面集成测试

本仓库交付「字典中心接口与页面集成测试」：一套可离线复现的后端集成测试（PostgreSQL 16 + Alembic + FastAPI）、
三个前端页面的组件测试，以及一条在 5 分钟内跑完的 GitHub Actions 流水线。所有数据均为虚构，
不包含任何客户真实名称；配置与口令只从环境变量读取。

## 一、需求与实现的对应

| 验收项 | 落点 |
| --- | --- |
| 导入 → 提议 → 复核（含改别名）→ 合并 → 停用 → 只读读取，六环节全通过 | `backend/tests/test_dict_flow.py`，6 个环节各一个测试，断言逐条登记到 `docs/checks/stage-report.md` |
| 契约与守卫（迁移一致性、入参校验、租户隔离、状态机） | `backend/tests/test_contract.py` |
| 三个页面各有组件测试且通过 | `frontend/tests/tag-tree.test.tsx`、`edit-drawer.test.tsx`、`review-queue.test.tsx` |
| CI 运行时间 ≤ 5 分钟 | `.github/workflows/ci.yml`，两个并行 job，实测时长见提交说明与 Actions 运行记录 |

## 二、目录结构

```
backend/
  app/db.py            # 引擎与会话，连接串只从 DICT_DATABASE_URL 读
  app/models.py        # dict_draft / dict_tag / dict_alias / dict_review / dict_event
  app/service.py       # 六环节领域逻辑与错误码
  app/routers/admin_dict.py  # 管理端路由
  app/routers/mp_dict.py     # 小程序只读路由（只挂 GET）
  alembic/versions/0001_dict_center_dict_center_init.py
  tests/conftest.py    # 一次性库 + alembic upgrade head + 环节统计插件
  tests/assertions.py  # check(stage, ok, label, detail) 断言登记
frontend/
  src/pages/TagTreePage.tsx     # 页面一：标签树
  src/pages/EditDrawerPage.tsx  # 页面二：编辑抽屉
  src/pages/ReviewQueuePage.tsx # 页面三：复核队列
  src/api/client.ts             # 与后台的唯一对接点（3 个端点）
  tests/*.test.tsx              # 三个页面的组件测试
  e2e/screenshots.spec.ts       # Playwright 截图脚本
docs/checks/stage-report.md     # 每环节断言数与耗时（pytest 插件生成）
docs/screenshots/*.png          # 页面截图证据
```

## 三、后端：跑测试

需要 Python 3.11+ 与一个可写的 PostgreSQL 16 空库（测试会 drop/create 全部表）。

```bash
cd backend
python -m venv .venv && . .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DICT_TEST_DATABASE_URL='postgresql+psycopg://USER:PASSWORD@HOST:PORT/DBNAME'
python -m pytest -q
```

- 未设置 `DICT_TEST_DATABASE_URL` 时 pytest 直接退出（returncode=2），不会误连生产库。
- 夹具先 `drop_all` 再 `alembic upgrade head`，因此每次运行都从迁移脚本建表，迁移与模型漂移会立刻暴露；
  `test_contract.py::test_alembic_matches_models` 还会逐表比对列、索引与唯一约束。
- `required` 的口令一律走环境变量，仓库里没有任何连接串与密钥。
- 金额字段按「分」存整数（本单字典域无金额字段，约定在 `app/models.py` 注释与测试基线中保持一致）。

### 接口清单（管理端前缀 `/api/v1/dict`）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | /drafts/import | 导入初稿，`batch_key` 幂等（201 新建 / 200 重放 / 409 batch_conflict） |
| POST | /tags/proposals | 提议新标签 |
| GET | /tags/{id} | 读取单个标签 |
| POST | /tags/{id}/review | 复核（approve/reject），自审 409 self_review |
| PUT | /tags/{id}/aliases | 覆盖别名，8 个上限、大小写不敏感查重 |
| POST | /tags/merge | 合并，源标签转 merged 并转移别名 |
| POST | /tags/{id}/deprecate | 停用，仍有 active 子标签时 409 has_children |
| GET | /api/v1/mp/dict/tags | 小程序只读树，`X-Client-Id: mp-mini` 之外一律 403 |

租户头：`X-Org-Id`、`X-Site-Id`、`X-Actor` 必填，缺失或类型不符返回 422；组织维度在所有查询里强制带上。

## 四、前端：组件测试与截图

```bash
cd frontend
npm ci
npx vitest run        # 13 个组件测试
npx tsc --noEmit      # 类型检查
npx vite build        # 产物在 dist/
```

截图（需要 Chromium，首次执行 `npx playwright install chromium`）：

```bash
cd frontend
npx vite build
npx playwright test   # 图片写到 ../docs/screenshots
```

`playwright.config.ts` 的 webServer 用 `vite preview --host 127.0.0.1 --port 5199` 托管已构建产物，
因此截图跑的是生产 bundle，不是 dev server。四张图分别是：标签树、编辑抽屉、复核队列、驳回弹窗（理由长度门槛）。

### 对接点

`src/api/client.ts` 是唯一与后台耦合的文件，三个函数对应后台三个端点：
`fetchTree` → `GET /api/v1/mp/dict/tags`，`fetchReviewQueue` → `GET /api/v1/dict/tags?status=proposed`，
`review`/`saveTag` → 复核与别名接口。组件测试通过 props 注入假实现，因此不联网、不依赖后台启动。

## 五、CI

`.github/workflows/ci.yml` 两个 job 并行：

1. `backend`：`postgres:16` service 容器 + `python -m pytest -q`，并用 `date +%s` 打印本步耗时。
2. `frontend`：`npm ci` → `tsc --noEmit` → `vitest run` → `vite build`。

Playwright 截图不进 CI（需要额外下载浏览器，且图片已随仓库提交），避免把 5 分钟预算花在浏览器安装上。

## 六、说明

- 本机验证使用的是 PostgreSQL 16.16 实例（`select version()` 输出见交付正文），未使用 SQLite 替代。
- 所有组织、标签、人名（`u-ops-1` 等）均为虚构；测试数据只用固定 UUID，便于复现。
- 前端不引入任何向境外发送数据的第三方 SDK；`tdesign-react` 与 `vitest` 均在本机与 CI 内运行。
