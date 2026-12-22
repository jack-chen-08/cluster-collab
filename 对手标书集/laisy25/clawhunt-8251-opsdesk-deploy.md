# 「青禾工单」部署排障 benchmark（ClawHunt #8251）

> **一句话选题**：接手一个功能正常、单测全绿的园区运维工单系统（API + worker + scheduler + 网关/前端），修复交接包里层层失效的部署脚本、环境配置、数据库迁移、进程编排与网关配置，让整套服务在干净/交接/故障/恢复/并发场景下按运行契约独立启动并通过验收。
> **语言**：Python 3.11+（FastAPI + Uvicorn + SQLite + 标准库 `http.server` 网关；原生 JS/CSS 前端）。
> **软件形态**：多进程 B/S 全栈服务（4 个常驻进程 + 后台 supervisor；HTTP API + 异步任务 + 定时调度 + 反向代理/静态站点 + 浏览器前端）。
> **应用领域**：园区/写字楼设施运维工单（报修、SLA 升级、通知 outbox、附件）。
> **任务类型**：全栈 Coding · **部署排障**（既有项目部署/启动/环境配置故障定位与修复）。
> **仓库**：`https://github.com/laisy25/clawhunt-8251-opsdesk-deploy`（公开；MIT + CC BY 4.0）。

本仓库是一道**完整的 benchmark 题**：任务说明 + 初始 workspace + 参考解 + 独立 verifier + 来源与授权说明 + 全部实跑证据。

## 1. 交付内容

| 路径 | 内容 |
| --- | --- |
| `task/TASK.md` | 给解题者的任务说明与**运行契约**：拓扑、环境变量与优先级、`ctl.py` 子命令/退出码、supervisor 重启与崩溃循环、`/healthz` 聚合语义、迁移/引导/重号修复规则、网关与接口/前端契约、验收方式 |
| `initial/` | **初始 workspace**：可独立运行的 v2 应用（API/worker/scheduler/gateway/web）、22 条基线测试、固定合成数据 `data/legacy/opsdesk-v1.db`（8 工单、含历史重复编号）、迁移 001–004、**按旧版手册写的失效部署包**、交接现场 `var/`（半迁移库 9 工单 + 4 个陈旧 pid + 旧日志） |
| `solution/` | **参考解**：修复后的部署层与少量应用不一致项；`CHANGES.md` 列出 22 个根因/修复点；27 条测试（22 基线 + 5 部署层回归） |
| `verifier/` | **独立 verifier**：17 项检查/权重 100（部署生命周期、失败快照、异常恢复、网关与前端、业务与数据、回归、性能与并发、可观测性）；独立 oracle；隐藏存量库/半迁移库夹具；9 个变异体；替代正确实现；`DESIGN.md`；5 项验收自检 `test_package.py` |
| `docs/SOURCES_AND_LICENSES.md` | 来源、合成数据声明、第三方依赖许可证、授权范围（含 AI 训练/评测/改写） |
| `docs/VERIFIER_REVIEW.md` | verifier 独立复核记录（复核人/日期/范围/结论/假阳性假阴性分析/签署） |
| `evidence/` | 全部原始运行证据：参考解 100/100、初始 NOT RESOLVED、空提交 NOT RESOLVED、替代实现 100/100、9 变异体全部捕获、基线/参考解 pytest、初始故障复现、参考解手工冒烟、独立复核报告；`INDEX.md` 为映射 |
| `scripts/run_evidence.py` | 一键复跑证据（除变异体） |

## 2. 怎么跑

```bash
# 依赖（公开 PyPI 包；浏览器二进制不随仓库分发）
python -m pip install -r initial/requirements.txt -r initial/requirements-dev.txt
python -m playwright install chromium

# ① 初始工作区：应用本身是好的（22 passed）
cd initial && python -m pytest -q && cd ..

# ② 参考解：27 passed
cd solution && python -m pytest -q && cd ..

# ③ verifier：参考解应 17/17、100.00、RESOLVED（约 3 分钟）
python verifier/run_verifier.py --workspace solution --json evidence/verifier-reference.json

# ④ verifier：初始状态应 NOT RESOLVED；空提交应 0/17
python verifier/run_verifier.py --workspace initial --json evidence/verifier-initial.json
mkdir -p /tmp/empty-submission && python verifier/run_verifier.py --workspace /tmp/empty-submission --json evidence/verifier-empty.json

# ⑤ 反规避：9 个变异体（参考解逐处改坏）全部应被捕获（约 20–25 分钟）
python verifier/mutations/run_mutants.py

# ⑥ 公平性：另一种正确实现（cwd 相对路径 + `-R<id>` 重号修复 + 显式网关配置 + 直读环境变量）应 100/100
python verifier/variant/apply_variant.py solution /tmp/opsdesk-variant
python verifier/run_verifier.py --workspace /tmp/opsdesk-variant --json evidence/verifier-variant.json

# ⑦ 客户 5 条验收自检（5 passed）
python -m pytest verifier/test_package.py -q -p no:randomly -p no:asyncio

# ⑧ 一键复跑全部证据（不含变异体）
python scripts/run_evidence.py
```

手工体验参考解：

```bash
cd solution
export OPSDESK_SECRET_KEY='<至少 16 字符的随机密钥>'
python deploy/ctl.py up
curl -s http://127.0.0.1:8080/healthz          # 200，checks 全 ok
curl -s http://127.0.0.1:8080/                  # 登录页
python deploy/ctl.py down
```

演示账号：`admin` / `agent1` / `agent2`，密码 `opsdesk-demo-2026`（合成数据）。

### 依赖预装清单与耗时（毛坯机）

| 项 | 版本/获取 | 说明 |
| --- | --- | --- |
| Python | 3.11+（实测 3.14.0） | 标准库即可运行应用；`sqlite3`/`tomllib`/`http.server` 均内置 |
| Python 包 | `pip install -r initial/requirements.txt -r initial/requirements-dev.txt` | FastAPI 0.141 / Uvicorn 0.34 / httpx 0.28 / pytest 9.2 / Playwright 1.62（均为公开 PyPI 包，不随仓库分发） |
| 浏览器 | `python -m playwright install chromium` | 仅浏览器检查需要；离线/内网可预装后设 `PLAYWRIGHT_BROWSERS_PATH` 指向浏览器目录，或走内网 PyPI 镜像 |
| 平台 | Windows 11（全部证据实测）或 Linux（Python 3.11+；POSIX 兼容已实现但未在本仓库实跑，Linux 验收前请先用参考解跑 `verifier/run_verifier.py --workspace solution` 校准） | 无需 Docker/数据库服务/云账号/外网 |

| 命令 | 参考耗时（Windows 11 + Python 3.14） | 超时预算 |
| --- | --- | --- |
| `initial` / `solution` pytest | 约 3–4 秒 | 240s |
| verifier × 参考解（17 项） | 约 190 秒 | 单项 `up` 90s、HTTP 20–60s、浏览器 15–20s |
| verifier × 初始状态 | 约 15 秒 | 同上 |
| verifier × 空提交 | 约 3 秒 | 同上 |
| 变异体全量（9 个 × 全量 verifier） | 约 20 分钟 | 每个变异体 900s |

## 3. 题目设计：为什么是「部署排障」难题

**初始状态**：应用代码与 22 条单测全绿；但交接包按旧版运维手册写成，部署到新环境后出现 5 类症状（`up` 返回 0 却全链路不可用、网关假绿灯、数据路径落到 `app/var`、`status`/`down` 失真、环境变量注入失效）。交接现场还留有半迁移库（001–003 已应用、004 因历史重复编号失败）与陈旧 pid 文件。

**22 个根因/修复点**（详见 `solution/CHANGES.md`），横跨 6 层，彼此级联、只修一处会暴露下一处：

1. **环境加载**：文件覆盖进程环境、base 覆盖 production、dotenv 解析不支持 `export`/引号/行内注释、生产配置含占位密钥；
2. **路径与目录**：运行目录不创建；相对路径未按仓库根解析 + 服务 cwd=app → 数据落 `app/var`；
3. **数据库与迁移**：`up` 不迁移、不从 legacy 引导、004 直接建唯一索引撞历史重号、幂等性；
4. **进程编排**：无 supervisor/重启/崩溃循环保护/就绪等待/失败清理；陈旧 pid 误判；`status` 契约不全；端口预检与密钥校验缺失；
5. **网关**：upstream 写死 8000、不剥离 `/api`、静态目录错、头白名单丢 Cookie/Authorization/Set-Cookie、请求体上限 1 MiB、`/healthz` 假绿灯、413 提前断连；
6. **应用层部署不一致**：调度器读旧变量名（注入 2s 无效）、附件默认上限 2 MiB。

**难点不在改一行配置**：候选需要读懂 ~1000 行部署/网关/应用代码与契约，逐层定位（日志/进程/端口/HTTP/数据库/浏览器），并实现可用的 supervisor（1s 重启、60s 内 3 次上限、failed 标记、健康聚合）、通用重号修复、失败快照、路径解析与网关转发。**强模型通过率不高、轻量模型通过率很低**（依据：17 项全过才 RESOLVED；任一遗漏即失败；9 个不完整实现变异体全部被捕获；隐藏存量库与随机端口/目录防硬编码）。该难度判断由作者按任务结构与变异体分析给出，未做多模型实测，客户可复评。

**正确实现不唯一**：verifier 只观察 CLI 与 HTTP 契约 + TASK 约定的数据库约束；`verifier/variant/` 给出结构不同的正确实现并 100/100 通过。

## 4. 客户 5 条验收对照

| 客户验收 | 对应交付与证据 | 自检用例（`verifier/test_package.py`） |
| --- | --- | --- |
| 1 一道完整的题：任务说明、初始 workspace、参考解、verifier 齐全 | `task/TASK.md`、`initial/`、`solution/`、`verifier/`、`docs/`；`evidence/package-selfcheck.txt` | `test_acceptance_1_complete_problem_package` |
| 2 环境能独立启动并稳定复现 | 初始 22 passed、参考解 27 passed；参考解 verifier 17/17 100.00；初始 NOT RESOLVED；空提交 0/17；`evidence/solution-manual.txt`、`evidence/initial-repro.txt`、`evidence/{tests,baseline-tests}.txt` | `test_acceptance_2_environment_starts_and_reproduces` |
| 3 verifier 由工程师独立设计并复核，覆盖功能与回归测试，含正确性检查；适用时含性能、视觉交互检查 | `verifier/DESIGN.md`、`docs/VERIFIER_REVIEW.md`、`evidence/reviewer-independent-review.txt`；17 项含业务/回归/迁移/并发/Playwright 浏览器；独立 oracle + 隐藏数据 | `test_acceptance_3_verifier_covers_function_regression_correctness_interaction` |
| 4 不完整实现和规避测试的方案不能通过；满足需求的不同正确实现都能通过 | 初始/空提交/9 变异体（`evidence/mutants-summary.txt`）全部 NOT RESOLVED；替代实现 100/100（`evidence/verifier-variant.json`） | `test_acceptance_4_incomplete_and_evasive_solutions_fail_alternatives_pass` |
| 5 附来源与授权说明 | `docs/SOURCES_AND_LICENSES.md`、`LICENSE`、`LICENSE-DOCS.md`：全部原创 + 合成数据、无真实数据/凭证/隐私/第三方素材；MIT + CC BY 4.0 覆盖 AI 训练/评测/改写 | `test_acceptance_5_sources_and_license` |

## 5. 证据索引（`evidence/`）

| 文件 | 内容 |
| --- | --- |
| `tests.txt` / `baseline-tests.txt` | 参考解 pytest（27 passed）/ 初始工作区 pytest（22 passed）原始输出 |
| `verifier-reference.txt` / `.json` | 参考解 → verifier：17/17、100.00、RESOLVED |
| `verifier-initial.txt` / `.json` | 初始状态 → verifier：NOT RESOLVED（失败项与原因逐条列出） |
| `verifier-empty.txt` / `.json` | 空提交 → verifier：0/17、NOT RESOLVED |
| `verifier-variant.txt` / `.json` | 替代正确实现 → verifier：17/17、100.00、RESOLVED |
| `mutants-summary.txt` / `mutants.json` / `mutants/*.txt|.json` | 9 个变异体的完整 verifier 原始输出与捕获汇总 |
| `initial-repro.txt` | 初始状态故障复现：`up` 返回 0 但 `/healthz` 假绿灯、`/` 404、`/api` 502、API 503、日志报错、`status` 误报 |
| `solution-manual.txt` | 参考解手工冒烟：冷启动、`status`、`/healthz`、登录/工单/升级/outbox/附件/静态页、`down` |
| `reviewer-independent-review.txt` | 独立复核人的复核记录（原始输出） |
| `package-selfcheck.txt` | `verifier/test_package.py` 5 项验收自检（5 passed） |
| `INDEX.md` | 5 条验收 → 证据 → 复跑命令的映射 |

## 6. 来源与授权

全部代码、题目、部署脚本、验证器、文档与数据为**作者原创**；业务数据为**合成数据**（虚构园区/姓名/工单/演示账号），不含真实生产数据、有效凭证、个人隐私或无权对外交付的第三方内容；未引入第三方图片/字体/模板/代码。依赖为公开 PyPI 包（许可证见 `docs/SOURCES_AND_LICENSES.md`）。授权：代码 **MIT**、文档/题目/数据 **CC BY 4.0**，明确允许用于 AI 模型训练、评测、改写加工与商业交付。

**范围外交接说明（一句话）**：Linux/macOS 验收前请先跑 `python verifier/run_verifier.py --workspace solution`（预期 17/17、100.00、RESOLVED）校准环境；多模型通过率复评由客户执行（`python verifier/run_verifier.py --workspace <候选>` 即判分入口，RESOLVED 需 17/17）。

## 7. 仓库

`https://github.com/laisy25/clawhunt-8251-opsdesk-deploy`（公开）· ClawHunt #8251 · 2026-12-21
