# 匹配权重切换影响验证（cal verify-match-switch）

用最近 30 天的需求卡快照，比较新旧两版权重下的推荐结果，回答三个问题：

1. 推荐结果变了吗（前 10 重合率、Kendall tau、Top-1 是否变化）；
2. 会员经理的复核队列会被压垮吗（高于展示阈值的候选数变化 → 日均负载变化）；
3. 有企业被悄悄雪藏或异常放大吗（供给侧曝光比值）。

三项门槛任一不满足时输出 `FAIL` 与原因，供审批人判断。**脚本不自动阻止或放行切换**：
它只读快照、只写 `--out` 与 `--report` 指定的文件，不写 active 版本、不改权重配置、
不调用任何切换接口，也没有任何后台副作用。

## 环境与安装

- Python 3.11 及以上（实测 3.11.9）
- 依赖：`PyYAML`（读权重与门槛配置）、`pytest`（跑测试）；标准库完成其余全部工作
- 不连接数据库、不连接 Redis、不访问网络、不调用模型接口

```
python -m pip install pyyaml pytest
python -c "import yaml, pytest; print(yaml.__version__, pytest.__version__)"
```

预期输出示例（版本号以实际安装为准）：

```
6.0.2 8.3.4
```

## 运行

### 1. 对比两版权重并写出 JSON 与报告片段

```
python tools/cal_verify_match_switch.py verify-match-switch --from v1 --to v2 \
    --out samples/output-example.json --report samples/report-example.md
```

预期输出（数值取自仓库内这份虚构快照）：

```
verify-match-switch v1 -> v2
window=2026-10-31..2026-11-29 days=30 cards=42 k=10
overlap_median=0.9 kendall_tau_median=0.7778 top1_changed=2
load_old=1.9 load_new=2.0 load_growth=0.0526 watchlist_ratio=0.027
verdict=PASS reasons=-
json=samples/output-example.json
report=samples/report-example.md
```

退出码 0 表示跑完且三项门槛全部满足。

### 2. 同一版本自比（校验指标实现的自洽性）

```
python tools/cal_verify_match_switch.py verify-match-switch --from v1 --to v1
```

预期：`overlap_median=1.0`、`load_growth=0.0`、`kendall_tau_median=1.0`、
`top1_changed=0`、`verdict=PASS`、`self_compare=true`、退出码 0。

### 3. 可选参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--from` | 必填 | 旧版权重版本名，对应 `data/weights/<版本>.yaml` |
| `--to` | 必填 | 新版权重版本名 |
| `--cards` | `data/cards.json` | 需求卡快照 |
| `--catalog` | `data/catalog.json` | 企业目录 |
| `--weights-dir` | `data/weights` | 权重目录 |
| `--thresholds` | `config/verify_thresholds.yaml` | 门槛与口径配置 |
| `--out` | 不写文件 | JSON 结果输出路径 |
| `--report` | 不写文件 | Markdown 报告片段输出路径 |

### 4. 退出码

| 退出码 | 含义 |
| --- | --- |
| 0 | 跑完且 verdict=PASS |
| 1 | 跑完且 verdict=FAIL。**这不是错误**，是正常结论 |
| 2 | 输入错误：文件缺失、版本不存在、字段缺失、配置非法、卡片超出 30 天窗口 |

## 测试

```
python -m pytest -q
```

预期末行：`37 passed`（完整日志见 `docs/checks/pytest.log`）。

证据再生成（会重写 `docs/checks/` 与 `tools/reports/` 下的同名证据文件）：

```
python tools/run_checks.py
```

## 目录结构

```
config/verify_thresholds.yaml      三项门槛与两个口径参数
data/cards.json                    最近 30 天需求卡快照（42 张，虚构）
data/catalog.json                  供给侧企业目录（37 家，虚构，只用假名）
data/weights/v1.yaml               现行权重
data/weights/v2.yaml               拟切换权重
docs/checks/                       AC1/AC2/AC3 与 pytest 的机器可读证据
samples/output-example.json        真实跑出的 JSON 结果样例
samples/report-example.md          同一次运行渲染出的报告片段
tests/test_verify_match.py         37 条用例
tools/cal_verify_match_switch.py   命令行入口
tools/run_checks.py                证据再生成脚本
tools/reports/                     与 docs/checks 同内容的证据副本
tools/verify/loader.py             输入加载与校验
tools/verify/scoring.py            确定性打分
tools/verify/metrics.py            重合率、tau、负载、关注清单
tools/verify/thresholds.py         三项门槛判定
tools/verify/report.py             Markdown 报告渲染
tools/verify/fixtures.py           合成夹具（测试与证据共用）
tools/verify/scan.py               输出脱敏扫描
```

## 输入数据

### 需求卡 `data/cards.json`

```
{ "snapshot_date": "2026-11-29",
  "cards": [ { "card_id": "CARD-0001", "created_at": "2026-11-01",
               "display_threshold": 0.66, "pseud_id": "C-9001",
               "industry": "智能制造", "region": "浦东", "stage": "growth",
               "wants": ["供应链", "投融资"] } ] }
```

`display_threshold` 是该卡的展示阈值：一张卡上得分不低于它的候选会进入会员经理的复核队列。

### 企业目录 `data/catalog.json`

```
{ "snapshot_date": "2026-11-29",
  "companies": [ { "pseud_id": "C-0001", "joined_at": "2024-03-12",
                   "industry": "智能制造", "region": "徐汇", "stage": "growth",
                   "capabilities": ["供应链", "数字化改造"], "activity": 0.62 } ] }
```

目录里可以带 `company_name`、`contact_phone`、`contact_email`、`credit_code` 等联系字段，
但加载器不会读取它们，因此它们不会参与打分，也不会出现在任何输出里（见 `tools/verify/scan.py`
与 AC3 用例）。企业编号一律是 `C-` 加至少三位数字的假名。

### 权重 `data/weights/<版本>.yaml`

```
version: v1
weights:
  industry: 0.22
  stage: 0.14
  region: 0.28
  capability: 0.26
  activity: 0.10
```

五个维度都必须出现（缺省按 0 处理），加载时会归一化到和为 1，因此写百分比或小数都可以。

### 门槛 `config/verify_thresholds.yaml`

```
version: 1
top_k: 10
exposure_ratio: 3.0
thresholds:
  overlap_median: 0.5
  load_growth: 0.2
  watchlist_ratio: 0.05
```

未知字段会直接报错（退出码 2），避免拼错的键被静默忽略。

## 指标口径

### 前 10 重合率

`overlap_rate = |A ∩ B| / K`，分母固定为 `K`（默认 10），不是 Jaccard。
两次都只召回 4 个候选时结果是 0.4（两次都漏了六成）；Jaccard 会给出 1.0，看着完全一致。
判定值取所有需求卡的中位数，门槛 `>= 0.5`。

### Kendall tau

只在两版都出现的候选上计算序对一致性：`tau = (一致 - 不一致) / (n * (n - 1) / 2)`。
共同候选少于 2 个时返回 null 并计入 `tau_pairs_insufficient`，不用 0 或 1 冒充结论。
该指标只报告，不参与三项门槛判定。

### Top-1 变化

逐卡比较两版 Top-1 的假名；两侧都为空时 `top1_old`/`top1_new` 记 null 并计入 `empty_cards`。

### 复核队列日均负载

每张卡的“高于展示阈值的候选数”= 得分不低于该卡 `display_threshold` 的企业数；
日均负载 = 所有卡的超阈值候选数总和 / 30，展示时保留 1 位小数；
增幅 = `(新 - 旧) / 旧`，旧值为 0 时记 null 并标注 `load_growth_undefined`，不除零、不返回无穷。
门槛 `<= 0.2`。

### 供给侧曝光与关注清单

曝光次数 = 该企业出现在所有卡 Top-K 里的次数（新旧各算一份）。
`ratio = 新 / 旧`；旧为 0 而新大于 0 属于新增曝光，不记为风险；旧大于 0 而新为 0 记 `ratio = 0.0`
并标 `flag = disappeared`；`ratio > 3.0` 标 `amplified`。
清单项只有 `company_pseud_id` 与 `ratio`（`disappeared` 多一个 `flag`），按 ratio 降序、同值按假名升序。
占比 = 清单企业数 / 目录企业总数，门槛 `<= 0.05`。

### 新会员曝光占比

新会员 = `joined_at` 在快照最后一天往前 90 天内的企业。占比 = 新会员曝光次数 / 全部曝光次数，
输出新旧占比与百分点差值。需求没有把它列进门槛，因此**只报告、不判定**。

## 与真实系统的对接点

本工程的打分函数 `tools/verify/scoring.py::score` 是本地复算实现，用于在没有在线服务时
得到完全确定的结果。接入真实 S3-MATCH 打分服务时，只需替换 `score(weights, card, company)`：

- 输入仍然是「一版权重 + 一张需求卡 + 一家企业」，输出是 0 到 1 的分数；
- 保持纯函数语义（同输入同输出），否则 AC2 的自比基准会失效；
- 展示阈值来自需求卡上的 `display_threshold`，本工程不从线上接口读取，需要由导出程序写入快照。

## 只读保证

- 只读 `--cards`、`--catalog`、`--weights-dir`、`--thresholds` 指向的文件；
- 只写 `--out` 与 `--report` 指定的路径，不写数据库、不写配置、不写 active 版本；
- 不执行切换、不回滚版本、不修改权重文件；
- 结果只描述差异并给出 PASS/FAIL 与原因，是否切换由审批人决定。

## 未覆盖项（如实说明）

- 不做可视化图表，报告是 Markdown 表格片段；
- 不做权重调优，也不生成新权重；
- 不做自动切换或自动回滚；
- 未接入真实 S3-MATCH 服务，使用本地确定性打分替代（对接点见上）。

## 数据说明

仓库内全部需求卡、企业、权重与门槛均为虚构测试数据：企业只有假名编号，目录里的名称与
联系方式也是编造的，且不会进入任何输出。

