# 章节边界校准与时间轴文本生成（Chapter boundary calibration）

把章节模型返回的 `start_seq` / `end_seq` 校准成**可发布的时间轴**：边界吸附到分段边界（优先停顿 ≥ 0.8 s）、空洞并入前一章、重叠以后一章起点为准、过短章节与相邻较短的一章合并、第一章起点固定 00:00，最后输出「mm:ss 标题」文本并写入 `ip_output_versions`。

校准与格式化是**无 I/O 的纯函数**；写库单独一层，由调用方的会话与事务控制。

## 1. 环境与依赖

- Python 3.11+（实测 3.11.9）
- FastAPI 0.115.6、SQLAlchemy 2.0.36、Alembic 1.14.0、psycopg 3.2.3、pytest 8.4.2
- 生产库：PostgreSQL 16（`payload` 用 JSONB）；测试默认内存 SQLite，设 `PG16_TEST_URL` 可整套跑在 PG16 上（PG 下多跑一条隔离级别用例）
- 配置只从环境变量读取：`DATABASE_URL`（服务与迁移）、`PG16_TEST_URL`（测试）

    pip install -r requirements.txt

## 2. 目录结构

    app/ip/chapters/types.py        值对象：Segment / BoundaryPoint / ChapterDraft / Chapter / Transcript
    app/ip/chapters/boundary.py     吸附与合并（纯函数）：candidate_boundaries / snap / merge / assert_covered / clamp_chain
    app/ip/chapters/timeline.py     时间轴文本（纯函数）：format_clock / format_timeline
    app/ip/chapters/calibrate.py    纯函数流水线：吸附 → 合并 → clamp → 断言 → 出文本
    app/ip/chapters/persist.py      写库：write_chapters / chapter_transaction
    app/ip/chapters/model_client.py 章节模型端口 + 确定性桩（失败抛 ModelCallError）
    app/ip/chapters/service.py      步骤编排：模型 → 校准 → 单行写入，失败即 failed
    app/models.py                   SQLAlchemy 2 模型 IpOutputVersion
    app/api.py                      FastAPI 入口 POST /internal/ip/outputs/chapters/calibrate
    migrations/                     Alembic 迁移（0001_ip_output_versions）
    scripts/verify_invariants.py    三条 AC 的机器可读证据
    scripts/migrate.py              迁移包装（日志走 stdout）
    scripts/inspect_schema.py       迁移后的表结构自检
    tests/                          65 个用例（5 个模块）
    evidence/                       真实命令输出

## 3. 运行与测试

    python -m pytest -v

期望末行：`64 passed, 1 skipped`（SQLite）/ `65 passed`（PG16）。默认后端是内存 SQLite；同一套用例跑在 PG16 上：

    # 1) 先迁移，测试会校验表存在（不会偷偷 create_all）
    python scripts/migrate.py upgrade head
    # 2) 指定库再跑
    set PG16_TEST_URL=<postgresql+psycopg URL>
    python -m pytest -v

生成证据：

    python scripts/verify_invariants.py      # AC1/AC2/AC3 逐项打印
    python scripts/inspect_schema.py         # 迁移后的列与索引

## 4. 校准规则

| 规则 | 位置 | 行为 |
| --- | --- | --- |
| 边界吸附 | `boundary.snap` | 距离 ≤ 1500 ms 才吸附；窗口内有停顿点优先停顶点，否则取最近分段边界 |
| 空洞 | `boundary.merge` | 章节按起点重排，第 i 章到第 i+1 章起点为止，空洞自动归前一章 |
| 重叠 | `boundary.merge` | 后一章起点是唯一的切点，重叠区间判给后一章 |
| 过短 | `boundary._merge_short_at` | < 2 分钟与相邻**较短**的一章合并，保留较长者标题 |
| 首章 | `boundary.merge` | 第一段固定从 00:00 开始（模型给的更晚起点只贡献标题） |
| 覆盖断言 | `boundary.assert_covered` | 首 0、末 total、相邻 end==start、无空章 |
| 时间轴格式 | `timeline.format_timeline` | 总长 < 1 小时用 `mm:ss`；≥ 1 小时整份改用 `hh:mm:ss`，小时位补零到两位（`01:00:00`、`00:59:59`），一份文本不混用两种时钟 |

## 5. 失败语义

一个步骤要么写入**一条完整版本**，要么**一行都不写**：

- 模型抛 `ModelCallError` → `StepOutcome(status="failed", reason="model_unavailable: ...")`，不触库
- 校准后章节数 < 2（含模型返回 0 章、总时长非正）→ `insufficient_chapters`，不触库
- 写库异常 → 事务回滚，`persist_failed`；`chapter_transaction` 只在调用方代码块正常结束时提交

## 6. 与上游/下游对接点

- **上游（转写 / 分段）**：`Transcript(total_ms, segments)`。对接点是 `app/ip/chapters/types.py` 的 `Transcript` 与 `Segment`；当前用 `StubChapterModelClient` 提供确定性章节稿，真实实现替换 `app/ip/chapters/model_client.py` 中的 `ChapterModelClient` 即可，失败必须抛 `ModelCallError`。
- **同层（章节模型）**：`generate_chapters(transcript, prompt_version=...)` 返回 `ChapterDraft`（毫秒）。
- **下游（发布 / 工作台）**：读 `ip_output_versions` 中 `output_type='chapters' AND source='ai'` 的最新一行，`payload.chapters` 是毫秒区间，`payload.timeline` 是可直接发布的文本。
- `prompt_version` 约定：`chapters-v<n>`，由调用方传入并原样落库，便于回溯是哪个提示词版本产出的章节。

## 7. 输入校验与事务隔离

- 值对象自带校验：`Segment` / `ChapterDraft` / `Transcript` 在 `__post_init__` 里要求 `start_ms` / `end_ms` / `total_ms` 必须是 `int`（`bool` 与 `float` 抛 `TypeError`），`total_ms < 0` 与 `ChapterDraft.start_ms > end_ms` 抛 `ValueError`。
- `candidate_boundaries` / `snap` / `merge` 入口再各做一次 `int(total_ms)` 与负值拒绝，纯函数不信任调用方。
- `merge` 末尾调用 `assert_all_long_enough`：存活章节多于 1 章时，每个 `duration_ms` 必须 `>= min_chapter_ms`，否则抛 `InvariantViolation`；只剩 1 章时豁免（已是合并终态）。
- `chapter_transaction` 在 PostgreSQL 上以 `REPEATABLE READ` 打开写事务：`session_with_isolation` 先从工厂绑定的 engine 读 dialect，决定是否 fork 出带隔离级别的 engine，再开**一个全新会话**——不产生任何中间会话；SQLite 无该级别，同样返回一个全新且未开事务的会话。隔离级别必须在 BEGIN 之前设定，所以只能在 engine 上 fork。

## 8. 已知限制

- 吸附容差 1500 ms 是经验值，分段很稀疏时会保留模型原值（不硬拽到远处边界）。
- 合并只做一遍最短优先的贪心，不追求全局最优；同一份输入结果可复现。
- 时间轴文本不带序号与时长，格式固定「时刻 标题」。
- `payload` 同时存毫秒与取整秒，秒值向下取整，仅用于展示。