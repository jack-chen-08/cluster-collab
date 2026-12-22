# clawhunt-2990-perf-gate

夜间压测回归门槛：四个核心场景各跑 2 分钟、20 个虚拟用户，P95 相对已评审基线退步超过 20% 时任务失败并通知负责人。仓库包含可运行的被测服务（确定性合成数据）、压测驱动、基线对比、通知、基线评审门禁与 GitHub Actions 夜间任务。

对应订单：`S4-PERF-014`。

## 场景与门槛

| 场景 | 请求 | 首字节/响应 | 说明 |
| --- | --- | --- | --- |
| `member_list` | `GET /api/v1/members?page=1&page_size=20` | JSON | 会员列表分页 |
| `member_360` | `GET /api/v1/members/{id}/360` | JSON | 会员 360 聚合 |
| `miniapp_home` | `GET /api/v1/miniapp/home` | JSON | 小程序首页聚合 |
| `knowledge_ask` | `POST /api/v1/knowledge/ask` | SSE | 知识问答，取首个 `event: token` 的时间 |

每个场景预热 10 秒（样本丢弃）后持续 120 秒，20 个虚拟用户闭环发压。判据：

- 场景 P95 退步百分比 = `(本次 P95 - 基线 P95) / 基线 P95 × 100`，保留两位小数；
- **严格大于 20.0%** 判回归失败；恰好 20.00% 通过；
- 样本数少于 200、错误率高于 1%、缺场景结果或基线不可信时判为“结果无效”，退出码 2；
- 退出码：0 通过，1 回归/错误率超标，2 无效；CI 对非 0 一律判失败，报告里给出原因。

## 目录

```
app/                 被测服务（FastAPI）与确定性合成数据
perf/                驱动、统计、对比、基线升格、通知、夜间入口
config/              nightly / selftest 压测档位
baseline/            baseline.json 与评审记录 baseline/reviews/
ci/                  基线变更评审门禁（PR 检查）
.github/workflows/   夜间任务与基线评审门禁
docs/                架构、运维手册、AC 对照
tests/               单元、契约与端到端门槛测试
evidence/            真实运行记录与命令输出
scripts/             评审记录草稿脚本
```

## 环境

- Python 3.11（开发与 CI 均用 3.11）
- 依赖：FastAPI、uvicorn、httpx、pytest、pytest-asyncio，见 `requirements.txt`

```bash
python -m venv .venv
# Linux/macOS
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## 运行

### 1. 直接起服务

```bash
uvicorn app.main:app --port 8000
curl http://127.0.0.1:8000/healthz
```

### 2. 跑一次单场景/自测档位

```bash
python -m perf.driver --profile config/selftest.json \
  --base-url http://127.0.0.1:8000 --out results/selftest
```

### 3. 一键夜间任务（自带测试环境与数据）

```bash
python -m perf.nightly --out results/nightly
```

默认读取 `config/nightly.json` 与 `baseline/baseline.json`。命令会：

1. 在进程内用 uvicorn 起被测服务，监听临时回环端口，并按固定种子生成数据（100 个组织、3000 名会员、200 篇知识库文档）；
2. 依次运行四个场景，写出 `run-meta.json`、`<scenario>.json`；
3. 与基线对比，写出 `report.json`、`report.md`，打印逐场景结果；
4. 失败时写出 `notify-payload.json` 并（如配置）POST 到 webhook。

接真实环境时用 `--base-url` 指向已部署服务，并在环境侧准备同构数据；其余流程不变。

### 4. 失败演示（注入延迟）

服务支持按场景注入固定延迟，用于验证门槛确实会失败：

```bash
PERF_INJECT_MS_MEMBER_LIST=150 python -m perf.nightly \
  --out results/nightly-slow --run-id nightly-slow
```

`member_list` 的 P95 会被抬高约 150ms，超过基线 20%，任务退出码 1，报告结论为“未通过”，并生成通知载荷。

## 测试

```bash
python -m pytest -q
```

覆盖：统计百分位；20% 边界（20.00 通过、20.01 失败）；样本不足/错误率/缺场景；基线升格对评审记录的校验；通知载荷与 webhook 失败降级；评审门禁；四个接口契约与 SSE 顺序；端到端“通过→注入回归→失败”闭环。

在 Windows 上若看到 `ConnectionResetError` 的 asyncio 日志，是 Proactor 事件循环在客户端提前关闭 SSE 时的已知噪音；`perf/driver.py` 已切换 Selector 策略，CI（Linux）不出现。

## 基线更新流程（评审后才可改）

1. 跑一次夜间任务（建议 `--skip-compare`），得到新的 `results/<run>/`；
2. 生成评审记录草稿（P95 与样本数由结果回填）：
   ```bash
   python -m scripts.build_review_record --results results/nightly \
     --review-id BL-0002 --reviewer 性能评审组 --reviewed-at 2026-12-10 \
     --decision approved --out baseline/reviews/BL-0002.md
   ```
3. 评审人确认记录并批准；`promote` 会再次校验 run_id、P95（误差 ≤0.01ms）、样本数、错误率，不一致直接拒绝：
   ```bash
   python -m perf.baseline --results results/nightly \
     --review baseline/reviews/BL-0002.md --baseline baseline/baseline.json
   ```
4. 提交 PR，打上 `perf-baseline-approved` 标签并取得至少一名非作者的批准；
5. `baseline-review-guard` 工作流校验标签、独立批准和评审记录文件，任一缺失即阻断合并；
6. 合并后夜间任务使用新基线。

## CI

### perf-nightly.yml

- 触发：每天 02:17（Asia/Shanghai，cron 写 UTC `17 18 * * *`）与手动 `workflow_dispatch`；
- 运行：安装依赖 → `python -m perf.nightly`（进程内桩服务 + 固定种子数据）→ 报告写入 Job Summary → 上传 `perf-report` artifact；
- 门槛失败：`continue-on-error` 记录步骤结果，最后一步以退出码 1 让任务变红，同时夜间入口已写出通知载荷；
- 通知：仓库 secret `PERF_NOTIFY_WEBHOOK`（可选 `PERF_NOTIFY_TOKEN`）配置后自动 POST；未配置时只落文件，便于先接入再联调；
- 超时 30 分钟，`concurrency` 保证同一时间只有一轮夜间任务。

### baseline-review-guard.yml

PR 触碰 `baseline/**` 时触发，收集 PR 评审与变更文件后运行 `ci/check_baseline_review.py`，校验标签、独立批准、`baseline/reviews/*.md` 评审记录。

## 环境变量

| 变量 | 作用 | 默认 |
| --- | --- | --- |
| `PERF_BASE_URL` | 驱动目标地址（driver 未传 `--base-url` 时） | 无，必填 |
| `PERF_INJECT_MS_<SCENARIO>` | 给指定场景注入固定延迟，用于故障演练 | 0 |
| `PERF_STUB_ANSWER_LEAD_MS` | 桩服务模拟首 token 的耗时 | 25 |
| `PERF_ENV_CLASS` | 环境类别，写入 run-meta 并与基线比较 | `local` |
| `PERF_BIND_HOST` | 桩服务绑定地址 | 回环 |
| `PERF_NOTIFY_WEBHOOK` | 失败通知 webhook | 空（不发送） |
| `PERF_NOTIFY_TOKEN` | webhook 鉴权头 `x-perf-notify-token` | 空 |
| `PERF_NOTIFY_OWNER` | 通知负责人标识 | `perf-oncall` |
| `PERF_REPORT_URL` | 报告链接，写入通知载荷 | 空 |

## 产物

`results/<run>/` 下：`run-meta.json`（运行参数与环境）、四个场景 JSON（样本数、错误率、P50/P90/P95/P99、状态码）、`report.json` / `report.md`（对比结论）、失败时的 `notify-payload.json`。CI 将整个目录作为 `perf-report` artifact 保留。

## 证据

`evidence/` 记录了 20 用户 × 2 分钟的真实基线运行、注入延迟后的失败运行、单元/端到端测试输出与复现命令；`docs/checks/acceptance.md` 给出验收条款逐条对照。
