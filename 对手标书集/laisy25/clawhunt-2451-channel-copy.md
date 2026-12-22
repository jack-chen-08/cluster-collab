# 会员空间平台 · 渠道文案生成接口（S5-OPS-024）

一次受理「单渠道」或「一稿多渠道」的文案生成请求：先落一个父任务与每渠道一个子任务，
子任务用 `asyncio.gather` 并行跑公共生成管线，各自产出一份 L2 草稿进复核队列；
`GET` 聚合接口回报各渠道状态与 `draft_id`。单个渠道失败不影响其他渠道，
接口不提供任何发布/发送参数，费用文案由组装器给出（AI 不计算金额）。

技术栈按项目统一约定：Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16。
本仓库只有虚构测试数据，不含客户名称、真实个人信息与企业信息。

## 1. 交付物

| 交付物 | 位置 |
| --- | --- |
| 生成接口 `POST /api/ops/channel-copy/generate` | `app/api/channel_copy.py`、`app/service.py` |
| 父子任务聚合 `GET /api/ops/jobs/{parent_job_id}` | `app/api/jobs.py`、`app/service.py` |
| 并行生成管线与失败隔离 | `app/copy_pipeline.py`、`app/runner.py` |
| 草稿与复核队列接口 | `app/api/drafts.py` |
| 内部补跑接口（运维） | `app/api/internal.py` |
| 配额（按渠道数）与原子预留 | `app/quota.py` |
| 费用文案组装器 + 金额清洗 | `app/assembler.py` |
| S5-GW 模型网关客户端（OpenAI 兼容） | `app/gateway.py` |
| S5-GW 接口桩（固定延迟/失败注入/并发统计） | `integration/gateway_stub.py` |
| 接口与并发测试（91 条） | `tests/` |
| OpenAPI 描述 | `docs/openapi.json`（`python -m scripts.dump_openapi` 生成） |
| 数据库迁移 | `migrations/versions/04e6f500e3c8_channel_copy_baseline.py` |
| 运行/测试/排障说明 | 本文件 + `docs/RUNBOOK.md` |
| 实跑证据 | `evidence/tests.txt`、`evidence/tests-verbose.txt`、`evidence/http-demo.txt`、`evidence/migration.txt`、`evidence/ci-run.txt` |
| CI | GitHub Actions `tests`：PostgreSQL 16 service + 同一套 pytest，91 passed（[runs/47547375057](https://github.com/laisy25/clawhunt-2451-channel-copy/actions/runs/47547375057)） |

## 2. 快速开始

```bash
python -m pip install -r requirements-dev.txt

# 1) 准备一个 PostgreSQL 16（示例为本机测试实例）
createdb -h 127.0.0.1 -p 15451 -U postgres ops2451
export OPS_DB_DSN='postgresql+psycopg://postgres@127.0.0.1:15451/ops2451'
python -m alembic upgrade head

# 2) 起服务（Windows 必须用这个入口，理由见下）
python -m scripts.serve --port 8000

# 3) 起 S5-GW 桩（另开一个进程；接真网关则跳过，改 OPS_GATEWAY_BASE_URL）
python -c "from integration.stub_server import start_stub; h=start_stub(); print(h.url); h._thread.join()"

# 4) 跑测试（需要一个可写的测试库，DSN 用 OPS_TEST_DSN 覆盖）
python -m pytest
```

> **Windows 事件循环**：Psycopg 3 的异步模式不支持 `ProactorEventLoop`。
> 用 `python -m scripts.serve` 或 `asyncio.run(..., loop_factory=asyncio.SelectorEventLoop)`
> 启动；`tests/conftest.py` 也在导入时切换了策略。Linux 容器里无此限制。

配置全部来自环境变量，见 `.env.example`；代码里没有任何密钥、也没有默认生产口令。

## 3. 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/ops/channel-copy/generate` | 受理生成请求，返回 **202** `{parent_job_id, children:[{channel, job_id}]}` |
| GET | `/api/ops/jobs/{parent_job_id}` | 聚合父任务状态、每渠道状态与 `draft_id`、进度与当日配额 |
| GET | `/api/ops/drafts/{draft_id}` | 读取一份 L2 草稿（标题/正文/标签/CTA/费用文案/复核状态） |
| GET | `/api/ops/review-queue` | 复核队列分页（默认待审，可按渠道过滤） |
| GET | `/api/ops/quota` | 今日渠道配额用量 |
| POST | `/api/internal/jobs/{parent_job_id}/resume` | 运维补跑仍处于 `queued` 的子任务（`X-Internal-Token`） |
| GET | `/healthz` | 健康检查 |

身份走 IAM 桩请求头：`X-Ops-Org`、`X-Ops-Site`、`X-Ops-Subject`（均为必填；
接真 IAM 时只改 `app/identity.py:resolve_identity`）。

### 请求体

```json
{
  "event_id": "55555555-5555-4555-8555-555555555555",
  "channels": ["wechat_article", "xiaohongshu", "community", "notice"],
  "highlights": ["主题分享", "自由交流", "空间体验"],
  "tone": "正式",
  "notice_type": "activity_notice"
}
```

- `event_id` 与 `manual_inputs` **二选一**；
- `channels` 1–4 项、取值 `wechat_article / xiaohongshu / community / notice`、不可重复；
- `highlights` 正好 3 条，每条 ≤50 字；
- `tone` 接受 `正式 / 轻松` 或 `formal / casual`；
- `channels` 含 `notice` 时 `notice_type` 必填；
- 请求体 `extra="forbid"`：`publish`、`send_now`、`auto_publish` 之类字段一律 422；
- 可选请求头 `Idempotency-Key`：同 key 同请求体重放同一个父任务（不重复扣配额），
  同 key 不同请求体返回 409。

### 202 响应与聚合

```json
{ "parent_job_id": "...", "children": [{"channel": "wechat_article", "job_id": "..."}] }
```

`GET /api/ops/jobs/{parent_job_id}` 返回父任务 `status`（`queued/running/succeeded/partial/failed`）、
`progress`（`total/drafted/failed/running/queued`）、每个子任务的 `status` 与 `draft_id`、
失败原因 `error{code,message}`、`duration_ms`，以及当日配额快照。
失败分类：`gateway_timeout`、`gateway_5xx`（可重试）、`gateway_rejected`（4xx 不重试）、
`output_invalid`（L2 JSON 不合法）、`gateway_unreachable`、`internal_error`。

## 4. 表结构

| 表 | 用途 | 关键约束 |
| --- | --- | --- |
| `ops_content_events` | 内容事件（上游工单维护，本单只读） | `status ∈ {scheduled,done,cancelled}` |
| `ops_channel_copy_jobs` | 父任务 | `status ∈ {queued,running,succeeded,partial,failed}`；`channel_count ∈ [1,4]`；`(org_id, idempotency_key)` 部分唯一索引 |
| `ops_channel_copy_tasks` | 子任务（每渠道一行） | `status ∈ {queued,running,drafted,failed}`；`(parent_id, channel)` 唯一；`(parent_id,status)` 索引 |
| `ops_copy_drafts` | L2 草稿 | `review_status ∈ {pending_review,approved,rejected}`；`task_id` 唯一（一渠道一稿） |
| `ops_daily_channel_usage` | 每日渠道配额 | `(org_id, site_id, usage_date)` 唯一；`used_channels >= 0` |
| `ops_fee_items` | 费用条目 | 金额 `amount_cents` 以**分**存整数；`(org_id, site_id, code)` 唯一 |

所有业务表含 `id(UUID)`、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`（软删除）。

## 5. 并行与失败隔离

1. 受理：`create_job` 在同一事务里「预留配额 → 写父任务 → 写 N 个子任务」，任一环节失败整体回滚；
2. 派发：`JobRunner` 为父任务挂一个协程，协程内对子任务 `asyncio.gather(..., return_exceptions=True)`；
3. 抢占：子任务执行前先 `UPDATE ... WHERE status='queued' RETURNING attempt`，
   只有抢到的那次执行会调网关（草稿表对 `task_id` 还有唯一约束兜底），补跑/多实例都不会重复出稿；
4. 隔离：单渠道异常只写自己那行（`failed` + `error_code`），不抛给其他分支；
5. 收口：全部 `drafted` → `succeeded`；部分成功 → `partial`；全部失败 → `failed`。

并发验收不靠「代码里有 gather」，测试同时断言：4 渠道总耗时 < 4 次单渠道串行耗时之和、
网关桩记录 `inflight_max == 4`、4 次调用到达时间落在同一个延迟窗口内。

## 6. 配额与费用

- 每日上限按**渠道数**计（`OPS_DAILY_CHANNEL_LIMIT`，默认 40，按 `OPS_QUOTA_TZ` 切日）；
- 预留用单条 `INSERT ... ON CONFLICT DO UPDATE ... WHERE used + n <= limit RETURNING`，
  多实例并发安全；不够则 429，带 `used/limit/requested` 与 `Retry-After`，且不落半条任务；
- 费用文案只由 `app/assembler.py` 从 `ops_fee_items`（分 → 展示）生成；
  模型正文里若出现金额句，落库前整句剥离并置 `sanitized=true`（兜底，不依赖模型自觉）。

## 7. 复核队列与「无发布入口」

草稿只会以 `review_status=pending_review` 落库，`GET /api/ops/review-queue` 是唯一出口；
仓库里没有发布/发送接口，请求体也没有对应字段（OpenAPI 用例会扫描整个 schema 断言不存在）。
复核通过后的分发属于 S5-GW 复核队列与各渠道发布工单，不在本单范围。

## 8. 对接点

| 对接方 | 现状 | 切换方式 |
| --- | --- | --- |
| S5-GW 模型网关 | `integration/gateway_stub.py` 桩（OpenAI 兼容 `/v1/chat/completions`） | 改 `OPS_GATEWAY_BASE_URL` / `OPS_GATEWAY_MODEL` / `OPS_GATEWAY_API_KEY` |
| S5-GW 复核队列 | 草稿落 `ops_copy_drafts`（`pending_review`）+ 队列查询接口 | 接队列时改为向队列投递并回写 `review_status` |
| S2-IAM | 请求头桩（`X-Ops-Org/Site/Subject`） | 只改 `app/identity.py` |
| 上游内容事件 | `ops_content_events`（本单只读） | 接事件工单时按其 id 直读 |

## 9. 测试与证据

```bash
python -m pytest                    # 91 passed
python -m pytest -v                 # 逐条用例名
python -m scripts.http_demo         # 真 HTTP 演示（起桩 + 起服务，打印全过程）
OPS_DB_DSN=... python -m alembic upgrade head && python -m alembic check
```

| 验收 | 用例 |
| --- | --- |
| 1. 4 渠道并行快于串行，4 子任务 4 草稿 | `tests/test_parallel.py::test_four_channels_beat_serial_sum` |
| 2. 仅小红书失败，其余 3 渠道仍 drafted | `tests/test_partial_failure.py::test_only_xiaohongshu_failure_keeps_other_three_drafted` |
| 3. notice 缺 notice_type → 422 | `tests/test_validation.py::test_notice_channel_without_notice_type_returns_422` |
| 4. channels 重复 → 422 | `tests/test_validation.py::test_duplicate_channels_returns_422` |

另有配额、幂等、超时、重试、输出非法、跨机构隔离、迁移升降级、OpenAPI 契约等用例。

## 10. 生产可行性

- **多实例**：子任务靠条件 UPDATE 抢占，父任务收口按库内状态计算；不需要分布式锁。
  两个实例同时收到同一次派发，也只有一个会真正调网关。
- **幂等**：`Idempotency-Key` + 部分唯一索引；网关调用失败重试上限 `OPS_GATEWAY_MAX_RETRIES`。
- **超时与降级**：单渠道预算 `timeout × (1+重试) + 0.5s`，超时只判该渠道失败；
  整批不会被一个慢渠道拖死；`partial` 状态下其余草稿照常进复核队列。
- **可观测**：子任务记录 `attempt`、`duration_ms`、`error_code`；草稿 `usage` 里带
  `attempts` 与 `removed_money_sentences`，便于看网关质量与清洗频率。
- **数据来源**：配置只来自环境变量；金额只在 `ops_fee_items`（分）里，接口不接收价格；
  没有向境外发送数据的第三方 SDK。

## 11. 不含项与修改边界

- 不含各渠道的真实发布、定时群发、@全体：本单明确不提供，也不在请求体里留钩子；
- 不含 S5-GW 的真实模型接入与复核台 UI（按接口桩/查询接口交付，切换点见第 8 节）；
- 不含前端页面、权限体系、审计报表（由对应工单交付）；
- 修改边界：验收 1–4 相关行为变更不额外计费；新增渠道类型、把配额改成按 token 计量、
  或接入真实发布通道属于新工单。

## 12. 报价口径

按工作量推导，不按预算百分比：3 个实现工作项 + 1 个配额/组装器工作项 + 1 个测试文档工作项，
合计 2.8 人日；2.8 × $38/人日 = $106.40；按平台服务费 25% 折算 ÷0.75 = **$141.87**，
不高于本单预算 $145。
