# ClawHunt #8250 · orderlens 订单与回款看板：全栈性能优化 benchmark

> **一句话选题**：在一个既有的「门店订单与回款看板」全栈项目（Python 标准库 WSGI + SQLite + 服务端渲染页面）中，定位并修复列表 N+1、缺索引、全表 Python 聚合、逐单提交导入、看板不分页五类性能瓶颈，在不破坏 20+ 条业务语义（退款按处理日归属、LIKE 转义、稳定分页、导入原子/幂等、缓存失效等）的前提下达到确定性工作量预算。

| 项 | 值 |
| --- | --- |
| 语言 | Python 3.11+（运行时仅标准库；测试用 pytest） |
| 软件形态 | 全栈 Web 应用：WSGI HTTP API + SQLite + 服务端渲染 HTML/JS 看板 |
| 应用领域 | 连锁零售 / 电商中台「订单与退款运营看板」（合成数据） |
| 任务类型 | 既有项目性能优化（正确性 + 回归 + 性能 + 反作弊） |
| 隐藏评测数据 | 30,000 单 / 52,000+ 明细 / 7,300+ 退款 / 6,000 客户 / 400 SKU / 6 门店（seed 不公开，与公开数据不同） |
| 验收 | verifier 35 项全过（24 小库 + 11 大库）；参考解与替代解均 35/35；初始/空提交/7 个部分或作弊变体全部 FAIL |
| 证据 | `evidence/`（三次原始输出 + 替代解 + 变异矩阵 + metrics） |

**证据速览（先看这里，均为原始输出，非自报）**

- 参考解：`evidence/run-reference.txt` → `24 passed` + `11 passed` = **35 passed**；verdict `evidence/verdict-reference.json`（PASS）。
- 初始 workspace：`evidence/run-initial.txt` → `2 failed, 22 passed` + `11 failed` = **22 passed / 13 failed**；verdict `evidence/verdict-initial.json`（FAIL）。
- 空提交（`submissions/empty`，仅 `.gitkeep`）：`evidence/run-empty.txt` → **22 passed / 13 failed**；verdict `evidence/verdict-empty.json`（FAIL）。
- 替代解：`evidence/run-alt.txt` → **35 passed**；verdict `evidence/verdict-alt.json`（PASS）。
- 变异/作弊矩阵：`evidence/mutation-matrix.txt` → 7/7 预期 FAIL；逐项原始输出 `evidence/mutations/*.log`。
- 性能原始数字：`evidence/metrics.json`（参考解 / 初始 / 替代解 × 12 场景的 statements、VM、wall、HTML 字节与行数）。
- 投标检查单读取的 pytest 输出：`evidence/tests.txt`（参考解原始输出）。

## 目录

```
TASK.md                      题目说明（给做题者；含完整 API 契约、语义、性能预算、评分）
README.md                    本文件：怎么跑、交付物、证据索引
LICENSE                      MIT（本仓库自写代码）
docs/
  source-and-license.md      来源与授权说明（数据、代码、素材、第三方依赖）
  verifier-design.md         verifier 设计、独立复核、阈值标定与变异测试
  benchmark-card.md          一页式题目卡（语言/形态/领域/难度/预算）
workspace/                   初始 workspace（v0.9 慢基线；可独立启动；公开测试 11 passed）
solution/
  reference/                 参考解（完整可运行工程；35/35）
  alt/                       替代正确解（不同索引/查询/缓存/导入策略；35/35）
  reference.patch            参考解相对初始 workspace 的 unified diff
  alt.patch                  替代解相对初始 workspace 的 unified diff
verifier/                    隐藏 verifier（oracle、隐藏数据、正确性/性能/反作弊/启动测试、runner）
submissions/                 变异/空提交 overlay（用于证明部分或作弊方案失败）
evidence/                    原始运行输出与 verdict JSON
scripts/                     构建变异、批量取证脚本
```

## 快速开始

环境：Windows / Linux / macOS，Python 3.11+，pytest（`python -m pip install pytest`）。无需联网、无需 Docker、无需外部数据库。

```bash
# 1) 初始 workspace：公开测试（应全绿）与公开基准（应 FAIL）
cd workspace
python -m pytest -q                                  # 11 passed
python -m app.seed --db data/orderlens.db --orders 8000 --seed 8250
python -m app.server --db data/orderlens.db --port 8765   # 打开 http://127.0.0.1:8765/dashboard
python scripts/bench_public.py                       # 30k 公开基准；初始状态多项超预算

# 2) 隐藏 verifier（在仓库根目录执行）
cd ..
python verifier/run_verifier.py --workspace solution/reference --label reference   # PASS 35/35
python verifier/run_verifier.py --workspace solution/alt       --label alt         # PASS 35/35
python verifier/run_verifier.py --workspace workspace          --label initial     # FAIL 22 passed / 13 failed
python verifier/run_verifier.py --workspace workspace --submission submissions/empty --label empty  # FAIL（同初始）
```

`run_verifier.py` 会：复制候选 workspace 到临时目录 → 可选叠加 `--submission` 目录 → 分两个 pytest 进程运行（小隐藏库 24 项；30k 大隐藏库 11 项）→ 打印原始输出并写 verdict JSON。退出码 0 即 PASS。

**一键复跑全部证据**：

```bash
python scripts/run_evidence.py    # 重新生成 run-reference / run-initial / run-empty / run-alt 四份原始输出 + verdict JSON
python scripts/run_mutations.py   # 重新跑 7 个变异/作弊变体，生成 evidence/mutation-matrix.txt
python scripts/collect_metrics.py # 重新采集 12 场景的 statements / VM / wall / HTML 字节，生成 evidence/metrics.json
```

标定环境：Windows 11 x64、Python 3.14.0、SQLite 3.50.4、pytest 9.2.0；标定日期 2026-12-21。换 SQLite 大版本或硬件时，按 `evidence/metrics.json` 的基线/参考值等比复核 `verifier/budgets.py`。

### 参考解怎么验证

```bash
# 参考解本身也可独立运行公开测试与服务
cd solution/reference && python -m pytest -q && python scripts/bench_public.py   # 公开基准全 PASS
```

## 交付物（对应客户 5 条验收）

1. **一道完整的题**：`TASK.md`（任务说明 + 契约 + 语义 + 预算 + 评分）、`workspace/`（初始工程，保留模块关系/依赖/业务数据/服务，可独立启动）、`solution/reference/`（完整优化实现）、`verifier/`（独立 oracle + 隐藏数据 + 正确性/回归/性能/反作弊/启动测试 + runner）。
2. **环境能独立启动并稳定复现**：零第三方运行时依赖；`python -m app.server` 独立监听；verifier 的 `test_http_server_starts_and_serves` 真实起子进程走 TCP；隐藏数据由 `verifier/dataset.py` 固定 seed 生成；性能用 SQLite 语句数 + VM 指令数（与机器快慢无关）为主，墙钟为宽松次上限。
3. **verifier 由工程师独立设计并复核**：`verifier/oracle.py` 不 import 被测应用，直接读库暴力重算；覆盖功能与回归（列表/搜索/分页/排序/汇总/写入/退款/导入/错误码/看板）、正确性（逐字段比对）、性能（12 个预算场景）、反作弊（缓存失效、原子性、幂等、随机新单、隐藏数据、看板实时性）。设计、阈值标定、变异测试与复核记录见 `docs/verifier-design.md`。
4. **不完整/规避测试方案不能通过；不同正确实现都能通过**：`evidence/mutation-matrix.txt` 中 7 个部分/作弊变体全部 FAIL；`solution/alt` 用不同的索引（升序）、查询拆分（批量 IN）、缓存（epoch 版本）与导入（显式 id 分配）策略，同样 35/35 通过。
5. **来源与授权说明**：`docs/source-and-license.md`；无真实生产数据、无凭证、无个人隐私、无第三方素材；代码与合成数据均为本仓库自写，MIT。

## 证据索引（`evidence/`）

| 文件 | 内容 |
| --- | --- |
| `run-reference.txt` | 参考解 → 35 passed（24 small + 11 large）原始输出 |
| `run-initial.txt` | 初始 workspace → 22 passed / 13 failed 原始输出 |
| `run-empty.txt` | 空提交（`submissions/empty`，仅 `.gitkeep`）→ 22 passed / 13 failed 原始输出 |
| `run-alt.txt` | 替代正确解 → 35 passed 原始输出 |
| `mutation-matrix.txt` + `mutations/*.log` | 7 个变异/作弊变体的 verdict 与原始输出 |
| `verdict-*.json` | 机器可读 verdict（passed/failed/errors/groups/耗时） |
| `metrics.json` | 参考解 / 初始 / 替代解在各性能场景的 statements、VM、wall、HTML 字节数 |
| `tests.txt` | 参考解 verifier 原始输出（供投标检查单读取 `N passed`） |

## 题目难度设计

- **广度**：5 类性能瓶颈（列表 N+1 + 缺复合索引 + 全表排序；汇总全表 Python 聚合 + 无缓存；导入逐单 commit + 逐行查重；看板全量渲染；搜索 LIKE 转义）必须同时处理。
- **语义陷阱**：退款按 `processed_at` 归属（跨年、跨月、已取消订单）、`daily` 零填充与数据跨度、`round_half_up`、排序 tie-break、`q` 的 ASCII 大小写与 `%`/`_` 转义、导入跳过行不占用 `order_no`、原子回滚、缓存 key 覆盖全部参数。
- **确定性门槛**：仅靠"改快一点"不够——VM 指令数预算要求真正走索引与 SQL 聚合；热查询预算要求缓存且失效正确。
- **反作弊**：隐藏数据 + 独立 oracle + 写后读 + 随机新单 + 导入原子性，写死答案或跳过功能会直接失败。
- **多解兼容**：预算按结果而非实现路径设定；参考解与替代解均通过。

## 运行记录（本机）

- 参考解 verifier：`35 passed`（small 24 + large 11），约 16 s。
- 初始基线：`22 passed / 13 failed`，约 38 s。
- 替代解：`35 passed`，约 15 s。
- 变异矩阵：7/7 按预期 FAIL。
- 公开测试：初始与参考解均 `11 passed`。

## 许可

本仓库代码、测试、合成数据与文档由本仓库作者原创，采用 MIT License（见 `LICENSE`）。未使用任何第三方代码、图片、字体、模型或数据。详见 `docs/source-and-license.md`。
