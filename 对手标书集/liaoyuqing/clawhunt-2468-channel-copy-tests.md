# 渠道文案单元测试（S5-OPS-029 · 工单 2468）

会员空间平台「渠道文案」功能的最小可测实现与 pytest 测试套件：4 个渠道模板渲染、4 个渠道 Schema、管线（X-Feature-Code 与 L2 复核级别、lint 结果写回）、4 渠道并行批量（单渠道失败隔离、父任务状态聚合）、改写事实保持与 1 次重试、源稿不变，以及断网可跑与白名单外出站断言。

全部数据为虚构的演示活动（`ops/channel_copy/fixtures.py`），不访问真实模型、不连接真实网络；模型网关与 AI 复核队列用可注入的 mock 后端（`tests/fakes.py`）替代。

## 1. 环境与安装

- Python 3.11+（实测 3.11.9）
- 依赖：`pydantic==2.14.4`、`pytest==8.4.2`、`pytest-cov==6.0.0`

```
python -m pip install -r requirements.txt
```

## 2. 运行与验证

```
python -m pytest -q
python -m pytest -q --cov=ops.channel_copy --cov-report=term-missing
python -m pytest -q tests/test_offline.py
python scripts/collect_evidence.py
```

预期：

- 全量：`80 passed`，退出码 0；
- 覆盖率：`TOTAL 390 0 100.0%`，退出码 0；
- 断网全量：`80 passed`，退出码 0（`tests/conftest.py` 会话级禁用 socket）；
- `scripts/collect_evidence.py` 重新生成 `reports/ac1.log`、`reports/ac2.log`、`reports/ac3.log`、`reports/cov.txt`、`reports/htmlcov-summary.txt` 与 `reports/summary.json`，并回填真实退出码。

模板快照在 `tests/snapshots/*.txt`，仅在有意修改模板后重新生成：

```
python scripts/gen_snapshots.py
```

## 3. 目录

```
ops/channel_copy/
  brief.py        不可变事实简报（品牌/主题/时间/地点/席位/权益）与事实 token
  fixtures.py     虚构演示数据
  definitions.py  4 渠道、X-Feature-Code、复核级别 L2
  templates.py    4 个确定性渠道模板（纯函数）
  schemas.py      4 个渠道 Schema 与可机读的校验结果
  checker.py      3 条检查规则（21 字标题上限、含外链、残留脱敏标记）
  outbound.py     唯一出站收口：只允许白名单主机 + https
  gateway.py      模型网关与复核队列客户端（S5-GW 对接点）
  rewrite.py      改写事实保持校验 + 最多重试 1 次
  pipeline.py     单渠道管线：渲染→生成→事实校验→校验→检查→L2 复核→lint 写回
  batch.py        4 渠道并行、单渠道失败隔离、父任务状态聚合
tests/
  test_templates.py  组 1：4 渠道渲染快照
  test_schemas.py    组 2：4 渠道合法/非法样例
  test_pipeline.py   组 3：X-Feature-Code、L2、lint 写回
  test_batch.py      组 4：并行、失败隔离、父任务聚合
  test_rewrite.py    组 5：事实保持正反例、重试 1 次、源稿不变
  test_checker.py    组 6：21 字标题、外链、残留脱敏标记
  test_offline.py    组 7：显式断网组与出站白名单（全量断网由 conftest 会话级保证）
  fakes.py           脚本化 mock 网关/复核队列（含并发与失败注入）
  snapshot_tools.py  快照格式化与读取
  snapshots/         4 个渠道模板快照
reports/             三段 AC 日志、覆盖率报告、机器可读 summary.json
scripts/             快照生成、证据采集
```

## 4. 管线与字段映射

| 渠道 | X-Feature-Code | 复核级别 | Schema 关键约束 |
| --- | --- | --- | --- |
| xiaohongshu（小红书） | CC-XHS-001 | L2 | 标题 1–21 字、正文 20–800 字、标签 1–8 个 |
| wechat_moments（朋友圈） | CC-WXG-002 | L2 | 标题 0–30 字、正文 10–300 字、标签 0–4 个 |
| weibo（微博） | CC-WB-003 | L2 | 标题 1–40 字、正文 1–280 字、标签 1–6 个 |
| douyin（抖音） | CC-DY-004 | L2 | 标题 1–30 字、正文 1–220 字、标签 1–6 个 |

单渠道流程：`render` → Schema 校验 → `ChannelGateway.generate`（请求头带该渠道 `X-Feature-Code`）→ 事实 token 校验，缺失则带 `retry=True` 再请求 1 次，仍缺失抛 `FactPreservationError` → 改写稿 Schema 校验 → `lint_copy` 得到 lint 问题 → `ReviewQueue.enqueue(level="L2")` → `ReviewQueue.write_lint_issues(task_id, issues)` 写回。源稿（`ChannelResult.source_copy`）与最终稿（`final_copy`）是两份独立对象，改写不会动源稿。

批量：`BatchGenerator` 用 4 线程并发跑 4 渠道；每个渠道的异常在各自 future 内捕获，写入 `failures`，不打断其他渠道；父任务状态为 `succeeded`（全成功）/`partial_failed`（部分失败）/`failed`（全失败）/`empty`（未指定渠道）。

## 5. 与 S5-GW 的对接点（本单用 mock）

- 模型生成：`POST /v1/channel-copy/generate`，请求头 `X-Feature-Code: CC-XHS-001` 等；返回 `{"copy": {...}, "request_id": "..."}`。
- 复核入队：`POST /v1/reviews`，body 含 `channel`、`level`、`items`；返回 `{"task_id": "...", "level": "L2"}`。
- lint 写回：`POST /v1/reviews/{task_id}/lint-issues`，body 为 `{"issues": [...]}`；返回 `{"written": N}`。
- 出站：所有请求经 `ops.channel_copy.outbound.Transport`，只允许 `gw.member-space.internal` 与 `review.member-space.internal` 两个 https 主机；不在白名单直接抛 `OutboundBlocked`，且不产生调用记录。接入真实网关时替换 `Transport(opener=...)` 的 opener 即可，测试用 `tests/fakes.py` 的 `ScriptedBackend`。
- 线程安全：`Transport` 的调用日志由同一把 `threading.Lock` 保护，4 线程批量并发时 `calls` 不丢记录；`tests/test_offline.py` 用 8 线程 × 25 次调用断言总数恰为 200。

## 6. 检查规则（检查器联动）

| 规则 ID | 触发条件 | 级别 |
| --- | --- | --- |
| `E_TITLE_MAX_21` | 小红书标题去空白后超过 21 字 | error |
| `E_URL_PRESENT` | 标题或正文含 `http(s)://` 或 `www.` | error |
| `E_MASK_RESIDUE` | 标题或正文残留 `{{...}}`、`[脱敏…]`、`【脱敏…】`、连续 3 个以上星号 | error |

## 7. 已知边界

- 4 个 Schema 的长度与标签数量是演示口径，真实渠道限制变化时改 `schemas.py` 一处即可；
- 检查器覆盖本单要求的 3 条规则，未做重复句、敏感词与平台词库；
- 批量用线程池（4 并发）演示并行与隔离，生产可替换为异步任务队列；
- 复核队列为内存 mock，未接真实持久化；单测不依赖数据库。
