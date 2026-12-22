# clawhunt-3030 · 会员空间平台 · 归属与奖励计算的属性测试及端到端结算测试

对应工单 S6-REF-020（渠道与转介绍结算模块）。本仓是**测试工程 + 一份自包含的参考实现（reference implementation）**：
17 条属性断言与 10 条契约用例都只依赖 `src/refattr/protocol.py` 定义的四个纯函数，参考实现让断言今天就能独立跑：
hypothesis 属性测试覆盖归属、奖励上限、确定性、冲回上界、多期结算守恒五条性质，pytest 端到端测试
跑通「渠道方申请 → 审核 → 报备 → 归属受理 → 签约回款 → 奖励计算 → 月度结算单 → 收款方确认 →
财务审批 → 登记付款 → 退款冲回 → 下期抵扣」，外部模块 S2-IAM / S2-CRM 全部用接口桩。

金额一律是整数分（fen），任何环节都不出现浮点数。测试数据全部虚构。

**参考实现声明**：`src/refattr` 不是需求定义本身，而是一份满足 AC 不变量、可替换的参考实现——它让验收判据今天就有
可执行对象。测试验证的是「这份参考实现对 AC1/AC2 不变量的满足」，不是「桩自洽」：变异测试里五个只违反一条 AC 不变量的
错误实现全部被同一批断言杀死；固定金额冲回表之类的替代实现只要守住 `0 <= 冲回 <= 原奖励` 就能通过——按比例精确
冲回只是本参考实现的选择，写在 `docs/spec.md`「参考实现的算术选择（非 AC）」一节，不是验收条件。替换契约是
`protocol.py` 的四个纯函数；接入真实的 S6-REF 模块只改 `engine.py` 门面一行 + fixture 注入一行（见「替换步骤」）。

端到端 16 步的每一行都带 `spec` 字段（S1..S9），`docs/evidence/e2e-report.md` 的表头即「步骤 → 规格 → 断言」，
与 `docs/spec.md` 末节的对应表一致。

测试总量 33 条：17 条属性测试（每条 250 例 × 2 种子）+ 10 条契约用例 + 5 条变异用例 + 1 条端到端链路。

## 一分钟复跑

```
pip install -r requirements.txt
python -m pytest tests/property -q      # P1..P5 属性测试
python -m pytest tests/e2e -q           # 端到端结算链路
python -m pytest tests/mutation -q      # 变异测试：同一批断言必须抓住 5 个错误实现
python -m pytest tests -q               # 全量 33 passed
python scripts/count_examples.py        # 每条属性实际跑了多少样例
python scripts/ci_local.py              # 开发机自查回放，写 docs/evidence/ci-local-replay.md（非 CI 依据）
python scripts/run_properties.py        # 零 pytest 独立入口：只用 hypothesis 跑 5 条属性，打印 PASS/FAIL
```

`scripts/run_properties.py` 不需要 pytest（只要 `requirements.txt` 里的 hypothesis），供评审在最小依赖下复现 AC1 的五条不变量。

Python 3.11+。运行完毕证据写到 `docs/evidence/`：

| 文件 | 内容 |
| --- | --- |
| `property-examples.md` / `.json` | 每条属性每个测试实际生成的样例数（两个种子各跑一次） |
| `property-marks-11.log` / `-23.log` | 逐测试的样例数与耗时原始记录 |
| `e2e-report.md` / `.json` | 端到端每一步的角色、状态、金额（整数分） |
| `ci-log.md` / `.json` | CI 各步骤耗时与 job 总耗时对照 10 分钟预算 |
| `mutation-report.json` | 5 个变异体被同一批断言抓住的逐条结果 |

## 五条属性

| 编号 | 性质 | 测试文件 |
| --- | --- | --- |
| P1 | 同一客户多条报备任意顺序、任意并发到达，最多一单 accepted，且其 reported_at 是全部有效报备中最早的 | `tests/property/test_p1_attribution.py` |
| P2 | 奖励对任意合法输入都是非负整数分且不超过 cap_fen | `tests/property/test_p2_reward_bounds.py` |
| P3 | 同一输入多次计算（含跨进程、跨引擎实例）结果完全相同 | `tests/property/test_p3_determinism.py` |
| P4 | 单次冲回 0 ≤ 金额 ≤ 原奖励，多次部分退款累计也不超原奖励（不要求等于按比例上界） | `tests/property/test_p4_clawback.py` |
| P5 | 任意多期结算单生成后，已结算 + 结转 + 待结算 = 全部奖励 + 已审批调整 − 冲回 | `tests/property/test_p5_conservation.py` |

所有属性测试使用同一个 profile：`max_examples=250`、`deadline=None`、`derandomize=True`，
因此失败可以用 `--hypothesis-seed` 复现，也可以通过 `HYPOTHESIS_SEED` 换一组样例。

## 断言有杀伤力：变异测试

断言取自工单的五条不变量，只调用 `protocol.py` 的四个函数，不读桩的私有状态。为了证明它们不是
「不变量套不变量」的套套逻辑，仓里放了五个**故意写错**的实现（`src/refattr/mutants.py`，每个只坏一处）：

| 变异体 | 坏在哪 | 违反 |
| --- | --- | --- |
| `m1_last_wins` | 归属改成「最后报备者赢」，推翻「最早者赢」 | S2 / P1 |
| `m2_float_negative` | 金额改成 float、不夹 0 与上限，可为负 | S3 / P2 |
| `m3_over_clawback` | 冲回比已入账奖励多 1 分（只违反上界，不靠比例细节） | S4 / P4 |
| `m4_drops_debt` | 结算单丢掉负数行（结转债务蒸发） | S6 / P5 |
| `m5_order_dependent` | 结算按「余额不为负」的流水轧差，金额随上账顺序变化 | S6、S7 / P5 |

`tests/mutation/test_mutants_are_caught.py` 对每个变异体跑**同一批**断言（`tests/property/assertions.py`）：
先在正常桩上跑要求全部通过，再换变异体要求必须抛 `AssertionError`。实测 5 个变异体全部被抓住，
正常桩全部通过 —— 同一批断言、不同实现，这是断言有杀伤力的可执行证据。

```
python -m pytest tests/mutation -q     # 5 passed，结果写到 docs/evidence/mutation-report.json
```

## 结算口径

```
应得   = 全部奖励金额 + 已审批调整 − 冲回
已结算 = 已确认 / 已审批 / 已付款结算单里的正金额之和
结转   = 每个结算单没能被当期吸收、滚到下一期的负余额之和（负数）
待结算 = 应得 − 已放置（已放置 = 结算单行之和，期初抵扣不是结算行）
```

结算单金额 = 期初抵扣 + 结算行之和；期初抵扣只取上一期还没抵扣完的负余额，抵扣后记入
`Ledger._carried_out`，所以同一笔债务不会被重复计入。每一笔奖励 / 调整 / 冲回恰好落在一条
路径上：已付款的正金额进已结算，负余额进结转，还没上账的进待结算。

## 目录

```
src/refattr/            被测引擎：attribution 归属、rewards 奖励与冲回、settlement 月度结算、engine 门面
src/refattr/stubs/      S2-IAM / S2-CRM / 事件总线接口桩
app/main.py             FastAPI 门面（可选，测试不依赖）
src/refattr/protocol.py 被测接口：accept_winner / compute_reward / clawback / settle 四个纯函数
src/refattr/sut.py      SUT 桩：四个纯函数对参考规则的委托，无可变状态
tests/property/         P1..P5 属性测试与共享策略
tests/contract/         契约用例（只依赖 protocol.py，换实现不改文件）
tests/e2e/              端到端结算链路
tests/mutation/         变异测试：同一批断言对 5 个错误实现必须报错
src/refattr/mutants.py  5 个故意写错的 protocol 实现（每个只坏一处）
tests/property/assertions.py  五条不变量的可复用断言（只依赖 protocol）
scripts/                count_examples.py（样例计数）、ci_local.py（按 CI 步骤计时）、run_properties.py（零 pytest 独立入口）
.github/workflows/ci.yml CI 配置片段
docs/spec.md            被测规格 S1..S9（状态机、归属、金额、冲回、确定性、结算单、守恒、期归属、审计）
docs/evidence/          真实跑出来的证据
```

## 对接点（替换桩的顺序）

| 桩 | 文件 | 对接方式 |
| --- | --- | --- |
| S2-IAM 统一身份 | `src/refattr/stubs/iam.py` | 只需实现 `authorize(token, org_id, site_id, role, partner_id)`，返回带 user_id 与角色的主体，越权抛 `UnauthorizedError`；角色为 partner / partner_ops / finance / sales / admin |
| S2-CRM 会员数据中台与 CRM | `src/refattr/stubs/crm.py` | 实现 `upsert_customer`（按 org_id + site_id + external_ref 幂等）、`sync_contract_signed`、`post_payment_event`、`post_refund_event`（按事件 id 幂等） |
| 事件总线 | `src/refattr/stubs/events.py` | 结算相关事件：`application.*`、`referral.*`、`contract.signed`、`payment.posted`、`reward.*`、`adjustment.approved` |

## 替换点（两步把参考实现换成真实模块）

`src/refattr` 是可替换的参考实现，替换契约只有 `src/refattr/protocol.py` 的四个纯函数：
`accept_winner(reports) -> AttributionView`、`compute_reward(policy, base_fen) -> RewardAmount`、
`clawback(reward_fen, payment_fen, refund_fen) -> int`、`settle(partner_id, period, rewards, adjustments, clawbacks) -> StatementView`。
四个函数都是「状态入参、新状态返回」，不写实例字段、不加锁、不做缓存。

1. **实现并指向真实模块**：实现上述四个纯函数，把 `src/refattr/engine.py` 门面（申请、审核、报备、签约、回款、冲回、
   结算单状态机）指向它——只改门面注入这一行，保持同一组方法签名。
2. **改 fixture 一行**：`tests/contract/test_adapter_contract.py` 里只出现 `protocol.AttributionEngine`，把注入对象从
   `ReferenceSut` 换成真实实现。

完成后 `tests/property`（17 条）与 `tests/contract`（10 条）**零改动**复跑；`tests/e2e` 的 16 步按真实模块重放。
S2-IAM / S2-CRM / 事件总线三个接口桩按上文「对接点」替换；`src/refattr/settlement.py` 若真实系统已有持久化结算单，
把内存结算换成表操作、口径不变。

## CI

`.github/workflows/ci.yml` 在 Python 3.11 与 3.12 上并行跑属性测试、端到端测试、样例计数，
job 上设置 `timeout-minutes: 10`。`push` 到 main 即触发。

`timeout-minutes: 10` 是硬上限：任何 job 超过 600 秒会被 GitHub 直接判为失败，所以 CI 耗时不是靠机器速度
「大概够快」，而是有超时兜底的硬约束。

真实运行记录（GitHub Actions，非本机模拟，数据取自 Actions 只读 API）。`docs/evidence/ci-log.md` 与
`docs/evidence/ci-log.json` 逐 run、逐 job、逐 step 记录了 run #1 至 #11：全部 success，最慢 job 73 秒，
距 600 秒上限还有 8 倍余量。本文件写完后平台继续为后续提交自动触发 run，那些 run 见 Actions 页面。

开发机复跑耗时会随 hypothesis 长尾波动（实测 40–170 秒），**不作为 AC 依据**；AC3 只认 Actions 上的 run。

Actions 页面：https://github.com/liaoyuqing/clawhunt-3030-ref-attribution-property-tests/actions ——
最近一次 `push` 触发的 run 即为当前 HEAD 的构建。

配置与密钥只从环境变量读取；本工程不需要数据库，也不引入任何外部 SDK。