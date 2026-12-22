# PULSE-04 · 沉默用户召回推送实验复盘题包（A/B 实验 · Visual Coding 数据看板 · 专家）

「回声 ECHO」增长实验室的 A/B 实验复盘题：给定预注册分析协议、合成实验数据（12,000 名册 +
24,046 行推送日志）、设计参考与两轮真实委托，用代码交付一个**离线、可交互、可校验**的
数据看板，并按「SRM → 有效口径 → 顺序检验 → CUPED / Holm → 护栏 → 决策矩阵 → 修订导入」
给出周会结论。本仓库是**一道完整题目**（不是业务系统）：原始需求、输入素材、参考成品、
验收 rubric 四部分同仓。

## 0. 快速复跑（3 步）

> **验收基线**：`git tag v1.0`（锁定验收时提交；`git clone --branch v1.0 https://github.com/laisy25/clawhunt-11272-echo-pulse04.git` 可复现）。
> 环境、命令与实跑输出见 `evidence/ENV.txt`；`git tag -l` 可核对。

```sh
git clone https://github.com/laisy25/clawhunt-11272-echo-pulse04.git && cd clawhunt-11272-echo-pulse04
python input/generate.py --check      # 数据与生成器逐字节一致（不需要浏览器）
python -m pytest -q                   # 50 passed；需 pytest 9.2.0 + Playwright 1.62.0 + Chromium 151.0.7922.34
```

首次运行测试前安装工具（依赖已锁在 `requirements-test.txt`）：

```sh
python -m pip install -r requirements-test.txt && python -m playwright install chromium
```

`requirements-test.txt` 锁定 `pytest==9.2.0`、`playwright==1.62.0`，实测 Chromium 构建号
`151.0.7922.34`。**运行参考成品本身不需要安装它们**，用 Chromium 151（或任意现代浏览器）打开
`reference/index.html` 即可。测试以 `offline=True`、`file://` 运行，无外网请求；本机实跑与
fresh clone 复核（`MANIFEST --check` 31 文件一致、`generate --check` 通过、`pytest -q` 50 passed）均通过。
环境与版本的一键核对：`python -c "import pytest, playwright; print(pytest.__version__, playwright.__version__)"`。

## 1. 四部分在哪

| 部分 | 位置 | 说明 |
| --- | --- | --- |
| 原始需求（两轮） | `brief.md` | R1 2026-11-09 的周会看板诉求；R2 2026-12-08 全量口径被质疑后按预注册协议重做 |
| 输入素材 | `input/` | `experiment.json`（唯一数据源）、`ANALYSIS_PROTOCOL.md`（口径契约）、`generate.py`（确定性生成器）、`design/`（tokens + 线框 + 说明） |
| 参考成品 | `reference/` | `index.html` + `style.css` + `engine.js` + `app.js` + `data.js`；纯静态、无依赖、无构建、离线直开 |
| 验收 rubric | `rubric.md` | V1–V5 / F1–F8 / Q1–Q9 / S1–S4，逐条「是/否」+ 需求映射 + 反例 + 复跑命令 |
| 来源与授权 | `SOURCES.md`、`LICENSE` | 全原创合成；MIT，覆盖 AI 训练、评测与改写加工 |

## 2. 两步打开参考成品

```sh
# 1) 解压/克隆后，直接双击 reference/index.html（file:// 即可，不需要服务器）
# 2) 若所在环境限制 file:// 脚本，可在包根起本地静态服务：
python -m http.server 8127 --bind 127.0.0.1
#    然后打开 http://127.0.0.1:8127/reference/
```

- 无需 `npm install`、无构建步骤、无后端、无网络请求；数据由 `reference/data.js`
  （等价于 `input/experiment.json`）随页面加载，所有计算在浏览器内完成。
- 默认视图：**L4（末次周会）· 有效分析人群 · 基线数据**。结论：`暂不全量 · 护栏未过`。
- 页面包含：决策横幅、节点/口径切换、6 张 KPI、顺序检验图与逐节点表、入组周次图与表、
  CUPED、次要指标与 Holm、护栏、分层矩阵、SRM 与清洗瀑布、判定路径、周会摘要、导出/导入/恢复。

### 最小启动验收（不需要 Python / Playwright，只用浏览器）

1. 打开 `reference/index.html`；首屏应显示：`暂不全量 · 护栏未过`；有效样本 `3,580 / 3,580`；
   主指标 `A 18.04% → B 18.44%`、`+0.39 pp`、`95% CI -1.40 pp ~ +2.18 pp`、`z +0.43`；
   护栏 `1 / 2 通过`；SRM `iOS 剔除`。
2. 打开 DevTools → Network，刷新：只应看到本地 `index.html / style.css / data.js / engine.js / app.js`，
   **0 个外网请求**；Console 无报错。
3. 点「L3」：结论变 `继续收集数据`；有效样本 `2,685 / 2,685`；SRM 说明显示 iOS 触发、剔除 3,342 人；
   周次图只剩 W1–W3。
4. 切到「全量参考 · 仅对照」：横幅变纸底虚线 `参考口径 · 不参与决策`，`#decision` 内不再出现
   「暂不全量」；分层表 6 行（含 iOS）；顺序图参考 z 在 L4 越界并标「仅参考」。
5. 点「导出明细 CSV」：下载 `PULSE-04-detail-valid-L4.csv`（7,160 行 + 表头；UTF-8 BOM、CRLF、全引号）。
6. 点「复制周会摘要」：出现「已复制」或「复制受限，已选中摘要文本」反馈；摘要 8 行。
7. 点「导入修订数据」选择 `tests/` 造出的修订 JSON（或任意把 300 名 iOS B 的 `failed` 改为
   `delivered` 的同结构 JSON）：版本变「修订数据」、SRM 全通过、结论变 `暂不全量 · 证据不足`；
   点「恢复基线」还原。
8. 切到 390×844 视口：无整页横向滚动；KPI 两列；宽表/图仅容器内横滚；键盘 ←/→/Home/End
   可切换节点与口径。

## 3. 自动复算与测试

首次准备测试工具（仅测试需要；运行网页不需要）：

```sh
python -m pip install -r requirements-test.txt   # pytest==9.2.0、playwright==1.62.0
python -m playwright install chromium            # 实测 Chromium 151.0.7922.34
```

在包根执行：

```sh
python input/generate.py --check      # 生成器与 experiment.json / data.js 逐字节一致
python tests/oracle.py                # 独立复算（只读 input/experiment.json，不引用 reference/ 代码）
python -m pytest -q                   # 自动测试：oracle + 离线 Playwright（file://、零外网）
python tests/capture_evidence.py      # 重建 evidence/wide.png 与 mobile.png
python tests/make_manifest.py --check # evidence/MANIFEST.sha256 校验
python identify.py                    # brief / data / key 三列 SHA-256
python tests/cross_check.py           # 与同批题包逐字节查重
```

**干净环境定义**：Windows 11 x64、Python 3.14.0、pytest 9.2.0、Playwright 1.62.0（Chromium
headless）、全新解压/克隆、无额外环境变量与缓存；页面以 `file://` 打开、`offline=True`。
运行网页只需 Chromium；`evidence/` 下保存最近一次实跑输出与整页截图（`wide.png` 为 1440 视口、
`mobile.png` 为 390 视口）。未起 Docker / 云 CI（本单不要求）；未在 Firefox / WebKit / 真机
触屏上实跑；不依赖任何后端、账号、密钥或环境变量。

## 4. 这道题考什么（难度来自真实复杂度）

- **数据清洗**：名册 + 推送日志 join；重复日志、名册外行、D0/D3 合并、bot、未送达；
  「合格人群」与「有效人群」不是一回事。
- **SRM 与有效口径**：整体 + 分平台卡方（df=1，p<0.001）；iOS 的送达失衡在 L3 才触发，
  故 L1/L2 有效口径 = 全量、L3/L4 = Android；参考口径永远只做对照。
- **顺序检验**：4 次周会的累计 z 与 Haybittle–Peto 边界（3.0/3.0/3.0/1.96）；有效轨迹从未越界，
  参考轨迹在 L4 越界但不得用于决策——「全量看起来显著」与「按协议该不该放量」是两回事。
- **CUPED**：θ 在当前口径内合并估计；参考口径原始收听差 +2.78 min（z 2.42），调整后 +0.75 min
  （z 0.72），有效口径 +0.72 min（z 0.58）——基线构成差异被校准，但 CUPED 不能修复 SRM。
- **Holm 与护栏**：次要指标家族 2 项（校正后均不显著）；护栏用 95% CI 上限对容差做非劣性：
  有效口径投诉率 +0.38 pp > +0.30 pp 未过，参考口径因 iOS 稀释却 +0.26 pp 通过——不能拿参考口径的
  「通过」覆盖有效口径的「未过」。
- **决策矩阵与修订**：按协议顺序判定；修订数据修复 300 条 iOS B 日志后 SRM 全通过、有效=全部平台，
  结论从「护栏未过」变「证据不足」；非法导入必须原子回滚。
- **工程与视觉**：离线零网络、严格 CSP、无 `innerHTML`/内联脚本；10 个面板、3 张自绘图、
  1 份可复制摘要、1 份防公式 CSV；1440×960 与 390×844 响应式、全键盘可达；所有数字与
  `oracle.py`、CSV、摘要三方一致。

## 4.1 需求逐条对应（R1/R2 → 成品位置 → 测试）

`brief.md` 的每条要求都能落到具体文件/面板与具名测试（验收时可按号勾选）：

| 需求 | 成品位置 | 用例 |
| --- | --- | --- |
| R1-1 整体结果（样本/率/差值/区间） | `engine.js` `analyze`；`#kpi-primary`、`#looks-tbody` | `test_default_banner_and_kpis`、`test_primary_and_sequential_match_oracle` |
| R1-2 周次趋势与衰减（只算成熟） | `renderWaves`；`#panel-waves`、`#wave-decay` | `test_wave_chart_and_table` |
| R1-3 平台与活跃分层 | `tierBreakdown`；`#panel-tiers` | `test_tiers_and_exclusions_panel`、`test_tiers_and_decay_match_oracle` |
| R1-4 护栏（独立判定） | `guardrail`；`#panel-guard` | `test_guardrail_panel` |
| R1-5 投屏/手机/键盘/导出/修订/离线 | `app.js`、`style.css`、`index.html` | `test_responsive_viewports`、`test_keyboard_navigation_and_focus`、`test_import_revision_updates_all_panels`、`test_export_csv_default` |
| R1-6 分母/空态/口径/无框架 | `scope-note`、`renderTiers`、CSP、`file://` | `test_offline_boot_no_network_no_errors`、`test_scope_toggle_reference_and_isolation` |
| R2-1 SRM 与有效口径 | `srmReport`/`validPlatforms`；`#panel-srm`、`#waterfall` | `test_srm_and_quality_panel`、`test_guardrails_and_srm_match_oracle` |
| R2-2 参考口径隔离（不残留） | `buildDecision`；`#decision`、`#tier-tbody`、`#meeting-summary` | `test_scope_toggle_reference_and_isolation` |
| R2-3 顺序检验与轨迹 | `sequential`；`#seq-chart`、`#seq-legend`、`#looks-tbody` | `test_seq_chart_and_looks_table`、`test_decision_matches_protocol` |
| R2-4 CUPED 与 Holm | `cuped`/`holm`；`#panel-cuped`、`#panel-secondary` | `test_cuped_panel_and_plot`、`test_secondary_holm_panel`、`test_cuped_and_holm_match_oracle` |
| R2-5 护栏非劣 | `guardrail`；`#guard-tbody` | `test_guardrail_panel`、`test_guardrails_and_srm_match_oracle` |
| R2-6 决策矩阵与判定路径 | `buildDecision`/`trace`；`#decision`、`#trace` | `test_trace_panel`、`test_decision_matches_protocol` |
| R2-7 探索性标注 | `tierBreakdown`/`waveBreakdown`；`#tier-note`、`#wave-note` | `test_tiers_and_exclusions_panel`、`test_wave_chart_and_table` |
| R2-8 数据质量面板 | `hygiene`；`#srm-tbody`、`#waterfall`、`#hygiene-note` | `test_srm_and_quality_panel`、`test_data_contract_counts` |
| R2-9 修订导入与回滚 | `validatePayload`；`#file`、`#import-alert` | `test_import_revision_updates_all_panels`、`test_import_invalid_inputs_keep_previous_valid_state`、`test_import_preserves_look_scope_and_reset` |
| R2-10 导出与摘要 | `csvText`/`summaryText`；`#export`、`#copy`、`#meeting-summary` | `test_export_csv_default`、`test_export_follows_look_scope_and_revision`、`test_summary_and_copy` |
| R2-11 整页一致性 | `analyze`→`render` 全量重算；`#app` 状态 | `test_look_switch_updates_all_panels`、`test_scope_toggle_reference_and_isolation` |
| R2-12 视觉与可达 | `style.css`、`renderDecision`、`renderSeq`、`renderWaves` | `test_responsive_viewports`、`test_keyboard_navigation_and_focus`、`test_design_tokens_and_assets` |

## 5. 关键口径速查（详见 `input/ANALYSIS_PROTOCOL.md`）

| 项 | 口径 |
| --- | --- |
| 合格人群 | 名册 `bot=0` 且至少一条 `delivered` 日志；D0/D3/重复日志只计 1 人；名册外忽略 |
| SRM | 合格 ∩ 成熟；整体 + 分平台；1:1 卡方 df=1；p < 0.001 触发；触发平台从有效口径剔除 |
| 主指标 | D14 回访率（ITT）；B−A 百分点；Wald 95% CI；合并 z 双侧 p |
| 顺序检验 | L1–L3 边界 3.0，L4 边界 1.96；有效口径任一已完成节点越界即终止 |
| CUPED | Y=listen14_min，X=pre60_min；θ=Cov/Var（当前人群合并）；调整差值 + VR |
| 次要指标 | CUPED 收听、D14 订阅转化；Holm（m=2，α=0.05）；仅支持性证据 |
| 护栏 | 通知关闭上限 ≤ +0.50 pp；投诉上限 ≤ +0.30 pp；仅有效口径、末次决策纳入 |
| 决策 | 整体 SRM→平台剔除→越界→非末次继续→末次护栏/证据；参考口径不产出决策 |
| 导入 | 同结构、同一批 user_id、同一 meta；日志/结果可修订；失败原子保留上一版 |
| 导出 | 当前口径 ∩ 成熟周次的合格用户；12 列；BOM+CRLF+全引号；文件名带口径/节点/-rev |

## 6. 目录结构

```
clawhunt-11272/
├── brief.md                  # 原始需求（R1 + R2）
├── input/                    # 输入素材
│   ├── experiment.json       # 12,000 名册 + 24,046 行推送日志 + meta
│   ├── generate.py           # 确定性生成器（--check）
│   ├── ANALYSIS_PROTOCOL.md  # 预注册分析协议 v2.0（口径契约）
│   ├── README.md             # 数据字典、字段、复现
│   └── design/               # tokens.json / wireframe.svg / README.md
├── reference/                # 参考成品（离线直开）
│   ├── index.html · style.css · engine.js · app.js · data.js
├── tests/                    # 独立复算 + 离线 Playwright + 证据工具
│   ├── oracle.py · test_pulse.py · capture_evidence.py · make_manifest.py · cross_check.py
├── evidence/                 # tests.txt / ENV.txt / wide.png / mobile.png / oracle.txt / identify.txt / cross-check.txt / MANIFEST.sha256
├── rubric.md                 # 验收表（V/F/Q/S）
├── identify.py               # 三列指纹 + 查重
├── README.md · SOURCES.md · LICENSE
├── requirements-test.txt     # 测试依赖锁（pytest 9.2.0 / playwright 1.62.0 / Chromium 151.0.7922.34）
├── pytest.ini                # testpaths=tests，避免 tmp 下 fresh clone 被误收集
```

## 7. 证据与复核

- `evidence/tests.txt`：最近一次 `python -m pytest -q` 原始输出（UTF-8）。
- `evidence/wide.png`（1440 视口整页）、`evidence/mobile.png`（390 视口整页）：默认视图实拍，可由
  `tests/capture_evidence.py` 重建（脚本内断言零 console error、零外网、无横向溢出）。
- `evidence/oracle.txt`：`python tests/oracle.py` 原始输出（清洗计数、各节点/口径主指标、SRM、CUPED、
  护栏、Holm、分层、周次、决策与顺序轨迹）。
- `evidence/identify.txt`、`evidence/cross-check.txt`：题包指纹与同批题包逐字节查重结果。
- `evidence/MANIFEST.sha256`：除 `evidence/tests.txt` 与清单自身外全部文件的 SHA-256。
- 数字一致性：`rubric.md` 的 Q 组、`evidence/oracle.txt`、页面与导出 CSV 均来自同一份
  `input/experiment.json`；`tests/test_pulse.py` 用独立 oracle 逐项核对。
- `evidence/ENV.txt`：OS/Python/pytest/Playwright/Chromium 版本、验收基线 tag、逐条命令实跑输出与遗留项。

**验收一键命令与预期输出**（在包根执行；对应 rubric 各组）：

```sh
python input/generate.py --check        # 预期：生成器 --check 通过
python tests/make_manifest.py --check   # 预期：MANIFEST OK（33 个文件一致）
python tests/oracle.py                  # 预期：打印各口径读数；Q 组数字与页面一致
python -m pytest -q                     # 预期：50 passed（V/F/Q/S 自动部分）
python tests/cross_check.py             # 预期：相同内容 0 个；未发现逐字节相同内容
python identify.py                      # 预期：brief/data/key 三列 SHA-256；可传另一题包目录复核
```

**遗留项 / 边界**：仅 Chromium 151 headless（offline）验收，Firefox / WebKit / 真机触屏未跑；
Docker / 云 CI 未起（本单不要求）；本机查重样本为可读的 25 个同批题包（3,252 文件），不覆盖平台全库、
已下架或未公开题包，平台全库唯一性由平台侧与验收方用 `identify.py` 复核。

## 8. 修订与边界

- 本包为**一道题**（brief + input + reference + rubric），不包含真实业务系统、真实用户数据、
  采集/爬虫、账号凭证或线上部署。
- 视觉与口径以 `input/ANALYSIS_PROTOCOL.md` 与 `input/design/` 为准；`rubric.md` 为逐条判定表。
- 复核/返工后请重跑：`python input/generate.py --check && python -m pytest -q`，并重建
  `evidence/` 与 `MANIFEST.sha256`；如需修订数据，按协议 §10 构造同结构 JSON（见
  `tests/test_pulse.py` 中的 `make_revision()`）。
