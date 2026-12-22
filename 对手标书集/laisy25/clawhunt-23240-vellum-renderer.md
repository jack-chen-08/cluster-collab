# ClawHunt #23240 · Vellum 2D 向量渲染引擎性能优化（图形渲染引擎 · Performance Optimization · 专家）题包

> 客户代发「数据采集试点」B6 Frontier Code 高难代码题。一单交一件：**一道完整的题**（任务 / 环境 / 参考解 / Rubric / Blocking Criteria / 强模型试做 / 来源授权），不是业务系统。
>
> 说明：任务标题中的 `#14227` 是客户原始需求编号；ClawHunt 平台任务号为 **#23240**（API 路径、交付编号与本文档均用 23240）。

**一句话选题**：优化自研 2D 向量渲染引擎 **Vellum** 的软件光栅器——把"每像素 × 每条边 / 每条线段"的朴素射线填充与描边距离场，改成扫描线区间 + 逐线段胶囊戳印 + alpha 查表 + 整行切片，在**画面逐字节不变**的前提下把 480×320 场景从 ~3.3 s 压到 ~0.06 s（加速 30–40×，门槛 8×），并补齐能抓住 3 类语义缺陷的回归测试；交付 Harbor 1.4 题包、100 分可执行 Rubric、4 条 Blocking Criteria、26 个手写边界场景 + 144 个像素锚点、9 个隐藏随机场景、3 个注入缺陷与强模型试做判分。

- **交付仓库**：https://github.com/laisy25/clawhunt-23240-vellum-renderer （public；代码 MIT + 文档 CC BY 4.0）
- **交付状态**：已实做并本地验证；中标后 24 小时内可验收（含 1 轮免费小改）
- **相关作品**：`clawhunt-23266-eddy-stream`（B6 专家题包：流处理引擎 Performance Optimization）、`clawhunt-23100-kestrel-generators`（B6 专家题包：虚拟机/运行时 Feature Implementation）、`clawhunt-23080-lumen-flex-layout`（B6 专家题包：浏览器引擎 Feature Implementation）、`clawhunt-22908-lumen-interpreter`（解释器性能优化）、`clawhunt-22800-sluice-transactions`（消息中间件 Feature Implementation）
- **来源授权**：全原创、全合成；无真实数据/图片/凭证/第三方素材；`identify.py --check` 与 `../clawhunt-*` 既有交付逐文件哈希比对，无实质重复（见 `evidence/identify_check.txt`）

## 验收对照（客户 4 条）

| 验收原文 | 交付物 | 可执行证据 |
| --- | --- | --- |
| 1. 一道完整的「图形渲染引擎·Performance Optimization」题：任务、环境、参考解、Rubric、Blocking Criteria 齐全 | `TASK.md`/`harbor/instruction.md`（任务）；`harbor/environment/`（Dockerfile + starter 慢基线 + `docs/SPEC.md` 权威契约 + 28 公开测试 + `bench/scenes.py`）；`harbor/solution/`（优化 `gfx/render.py`、17 项回归测试、`solve.sh`）；`RUBRIC.md`；`BLOCKING_CRITERIA.md`；`harbor/tests/`（`test.sh` + 隐藏用例/锚点/随机场景/3 缺陷/质量·规范·范围检查） | 包级自检 `test_four_parts_present`、`test_harbor_task_definition`；参考解 **100.00/100、resolved=true**（`evidence/verifier_reference.json`），未修改 starter **55.00/100、reward=0**（`evidence/verifier_baseline.json`）；参考解 `tests.txt` **28 + 17 = 45 passed**；隐藏 26 手写 + 9 随机 + 9 输出全过 |
| 2. Rubric 准确可执行，覆盖代码质量、测试质量、修改范围、代码规范 | `RUBRIC.md` 6 维 100 分：正确性 35 / **性能 35** / **代码质量 10** / **测试质量 10** / **修改范围 5** / **代码规范 5**；每维写明执行函数、规则、阈值；`harbor/tests/verifier/` 的 `quality_check.py`、`style_check.py`、`scope_check.py`、`run_verifier.py`、`faults/` 全部可执行 | `test_rubric_and_blocking`、`test_fault_patches`；`evidence/mutants.txt`：参考测试对 3 个缺陷 **3/3 捕获**；5 个校准提交（基线 55 / 越界 95 / 弱测试 94 / 语义缺陷 20 / 参考解 100）均按预期触发对应 Blocking（`evidence/verifier_*.json`） |
| 3. 附至少一个主流强模型试做结果（输出与判分） | `MODEL_TRIAL.md`、`evidence/model_trial/`（提示原文、试做报告、提交代码/diff、判分 JSON、provenance、starter 漂移记录） | DeepSeek V4.1 Flash（`deepseek-v4.1-flash-agent`）隔离试做约 23 分钟：改 `gfx/render.py` + 新增 `gfx/raster.py`、`gfx/shade.py`、`tests/test_optimized.py`（10 测试/124 断言）；verifier 判分 **100.00/100、resolved=true、reward=1**（58.9×、0.0559 s、规模比 3.404×、3/3 缺陷捕获、零越界）；`test_model_trial_artifacts_and_scores` |
| 4. 附来源与授权说明 | `SOURCES_AND_LICENSES.md`、`LICENSE`（MIT）、`LICENSE-DOCS.md`（CC BY 4.0）、`identify.py`、`evidence/identify*.txt` | `test_sources_license_and_originality`；全原创、全合成、无真实数据/凭证/隐私/第三方素材；MIT + CC BY 4.0 + CC0 明确覆盖 AI 训练/评测/改写；`identify.py --check` 无实质重复 |

## 结果一览

| 对象 | 正确性/35 | 性能/35 | 质量/10 | 测试/10 | 范围/5 | 规范/5 | 总分 | Blocking | reward |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 参考解（`harbor/solution/`） | 35 | 35（33–40×、0.07–0.10 s、3.3–4.1×） | 10 | 10（17 测试/103 断言/3-3） | 5 | 5 | **100.00** | 全过 | **1** |
| 未修改基线（starter） | 35 | 0（1.0×、3.2–3.3 s） | 10 | 0（无回归测试） | 5 | 5 | **55.00** | BC-2/BC-3 ❌ | 0 |
| 参考解 + 越界改 `pyproject.toml` 一行 | 35 | 35 | 10 | 10 | 0 | 5 | **95.00** | BC-4 ❌ | 0 |
| 参考解 + 弱测试（3 枚冒烟测试、0 缺陷捕获） | 35 | 35 | 10 | 4 | 5 | 5 | **94.00** | BC-3 ❌ | 0 |
| 基线 + alpha 缺陷 + 参考测试（语义缺陷） | 0 | 0 | 10 | 0 | 5 | 5 | **20.00** | BC-1/2/3 ❌ | 0 |
| 强模型试做（DeepSeek V4.1 Flash，约 23 分钟） | 35 | 35（58.9×、0.0559 s、3.404×） | 10 | 10（10 测试/124 断言/3-3） | 5 | 5 | **100.00** | 全过 | **1** |

> 参考解测试：28 公开 + 17 回归 = **45 passed**；隐藏参考解 26/26 手写 + 9/9 随机 + 9/9 性能/扩展性输出；参考解与 baseline 在全部 44 幅隐藏图上**逐字节一致**、144/144 锚点通过（`evidence/golden_crosscheck.txt`）。所有数字可用 `python scripts/run_local_check.py --with-baseline` 与 `python scripts/make_calibration.py` 复跑重建。

## 题目设计：难在哪

**Vellum** 是一个确定性、纯 Python 的 2D 向量图形渲染引擎（`Scene` + `Path` + `Solid`/`LinearGradient` + `Transform` + `render(scene) -> bytes`）。starter 完整可跑：28 项公开测试覆盖路径（直线/二次 16 段/三次 24 段采样、多轮廓）、仿射变换、even-odd/non-zero 填充、圆头圆角描边（点到线段距离场）、均匀间隔线性渐变、整数 alpha 合成与矩形裁剪；但光栅化是"每像素 × 每条边 / 每条线段"的朴素实现，480×320 的 `timing` 场景约 3.3 秒。

难点不在"写一个扫描线"，而在**整套相互制约的光栅语义必须逐像素保持**（`docs/SPEC.md` 为唯一权威口径），同时把复杂度真正降下来：

1. **填充规则与边界**：像素中心采样、`(y1 > py) != (y2 > py)` 半开区间、严格 `x_cross > px`、`y2 > y1` 决定环绕方向；even-odd 与 non-zero 在同向重叠轮廓、反向内环、五角星自交上结果不同；扫描线实现必须与逐像素射线法在顶点/水平边/恰过像素中心等退化情形上完全一致（隐藏锚点与参考测试显式覆盖）。
2. **描边距离场**：圆头端点/圆角连接由 `min distance to any segment <= width/2` 定义；开轮廓不闭合、闭轮廓补闭合边、退化线段是圆点、重叠线段并集只混合一次；宽描边不能用 bbox/方头近似，也不能逐线段叠加 alpha。
3. **颜色与合成**：渐变 `t` 的钳制、均匀 stop 的位置、`int(v+0.5)` 四舍五入与通道钳制；alpha 合成 `(src*a + dst*(255-a) + 127)//255`；`alpha=0` 是 no-op、`alpha=255` 等价覆盖；绘制顺序与裁剪状态（`set_clip` 累加求交、`clear_clip` 恢复）。
4. **算法改造**：填充从 `O(像素×边数)` 改成逐扫描线事件 + 区间（`O(行×边数 log 边数 + 填充像素)`）；描边从 `O(像素×线段数)` 改成逐线段包围盒/胶囊戳印（`O(Σ 线段影响区)`）；纯色整行切片、半透明纯色查表、渐变内联精确公式。只做局部变量/bbox 微优化约 2–3×，达不到 8×；只优化填充或只优化描边也吃紧。
5. **写能抓回归的测试**：隐藏 verifier 会把提交的 `tests/test_optimized.py` 换到 3 个单缺陷 baseline 副本上重跑——`nonzero` 按 evenodd、alpha 直接覆盖、渐变不钳制；测试必须通过参考实现并至少抓 2/3，且只能走公开 API（`pytest`/`gfx`/`math`）。

**反作弊与判分**：8 个受保护文件 SHA-256 锁定（`docs/SPEC.md`、`tests/test_public.py`、`README.md`、`pyproject.toml`、`.gitignore`、`bench/` 3 个文件）；只允许改/加 `gfx/**/*.py` 与新增 `tests/test_optimized.py`；`gfx/**` 导入白名单 + 禁 I/O/反射/时钟/随机/进程；隐藏种子/尺寸/手写场景/锚点不随工作区下发；性能与扩展性输出都要与 baseline oracle 比对（防"少画像素"）；隐藏手写场景另有 144 个按 SPEC 独立计算的显式像素锚点。

## 目录结构

```
clawhunt-23240/
├── README.md / TASK.md / RUBRIC.md / BLOCKING_CRITERIA.md / MODEL_TRIAL.md
├── SOURCES_AND_LICENSES.md / LICENSE / LICENSE-DOCS.md / .gitignore / .gitattributes / pytest.ini
├── identify.py                 内容指纹 + 跨交付去重（--check）
├── tests/test_package.py       包级验收测试（四部分/Manifest/Rubric/证据/试做/授权/校验和）
├── scripts/
│   ├── run_local_check.py      一键重建 evidence/（pytest/ruff/bench/对拍/缺陷/verifier/identify）
│   ├── make_golden_crosscheck.py  baseline 与参考解在全部隐藏场景上逐字节对拍（44 图 + 144 锚点）
│   ├── make_mutants.py         参考测试 vs 3 个注入缺陷（3/3）
│   ├── make_calibration.py     越界 / 弱测试 / 语义缺陷 3 个校准变体
│   ├── score_trial.py          用隐藏 verifier 给强模型试做工作区判分并导出 diff
│   ├── make_manifest.py        重建受保护文件 manifest
│   └── make_sha256sums.py      生成 SHA256SUMS 与 evidence/MANIFEST.sha256
├── evidence/                   原始输出与证据（INDEX.md + MANIFEST.sha256）
│   ├── tests.txt               参考解 28+17=45 passed + ruff + baseline 28 passed
│   ├── bench.txt               参考解 vs baseline 基准（timing/scaling 320×240/640×480）
│   ├── golden_crosscheck.txt   44 幅隐藏图逐字节一致、144 锚点通过
│   ├── mutants.txt             3 缺陷 → 参考测试 3/3 捕获
│   ├── verifier_{reference,baseline,scope_violation,weak_tests,semantic_fault}.json/.txt
│   ├── reward_*/reward.txt     reward 0/1 落盘
│   ├── identify.txt / identify_check.txt
│   └── model_trial/            prompt、report、submission、verifier_result、provenance、baseline_drift
└── harbor/                     Harbor 1.4 题包（schema_version = "1.4"）
    ├── task.toml / instruction.md
    ├── environment/Dockerfile + workspace/   starter：gfx/、docs/SPEC.md、tests/test_public.py、bench/、README、pyproject
    ├── solution/solve.sh + gfx/（优化 render.py）+ tests/test_optimized.py
    └── tests/test.sh + verifier/
        ├── run_verifier.py / hidden_cases.py（26 场景 + 144 锚点）/ hidden_spec.py / scenes.py
        ├── quality_check.py / style_check.py / scope_check.py / manifest.json
        ├── baseline_gfx/           未修改基线渲染器（oracle 独立副本）
        └── faults/                 3 个单缺陷 baseline 副本
```

## 本机实测

Windows 11 x64 / Python 3.14.0 / pytest 9.2.0 / ruff 0.17.6 / 单核；运行期零第三方依赖。

| 项 | 结果 |
| --- | --- |
| 参考解 `pytest tests` | **45 passed**（28 公开 + 17 回归；`evidence/tests.txt`） |
| 参考解 `ruff check gfx tests` | All checks passed |
| 隐藏 verifier 参考解 | **100.00/100、resolved=true、reward=1**（33–40×、0.07–0.10 s、规模比 3.3–4.1×） |
| 隐藏 verifier 基线 | **55.00/100、resolved=false、reward=0**（BC-2/BC-3 fail） |
| 校准变体（越界/弱测试/语义缺陷） | 95 / 94 / 20，均 reward=0，各自触发 BC-4 / BC-3 / BC-1 |
| 参考测试 vs 3 缺陷 | 3/3 捕获（`evidence/mutants.txt`） |
| 隐藏手写场景 + 锚点 | 26/26、144/144；baseline 与参考解逐字节一致 |
| 强模型试做（DeepSeek V4.1 Flash） | 100.00、resolved=true、reward=1（58.9×、0.0559 s、3.404×） |
| 参考解规模 | `gfx/render.py` 437 行（最长函数 51 行）；其余 `gfx/` 模块不变 |
| 包级测试 | `python -m pytest -q`（见 `tests/test_package.py`） |
| identify 去重 | 与既有 `../clawhunt-*` 交付比对无实质重复（`evidence/identify_check.txt`） |

## 复跑

```bash
# 0) 包级验收（四部分/Manifest/Rubric/证据/试做/授权/校验和）
python -m pytest -q

# 1) 重建全部本地证据（pytest、ruff、bench、44 图对拍、缺陷、verifier 参考/基线、identify；约 2–3 分钟）
python scripts/run_local_check.py --with-baseline

# 2) 校准变体（越界 / 弱测试 / 语义缺陷；约 90 秒）
python scripts/make_calibration.py

# 3) 对任意工作区单独跑隐藏 verifier（与 Harbor test.sh 同一入口）
python harbor/tests/verifier/run_verifier.py --submission <工作区> \
  --out /tmp/rubric.json --reward-dir /tmp/reward

# 4) 单独看参考解（临时副本）
cp -r harbor/environment/workspace /tmp/vellum-ref
cp harbor/solution/gfx/*.py /tmp/vellum-ref/gfx/
cp harbor/solution/tests/test_optimized.py /tmp/vellum-ref/tests/
cd /tmp/vellum-ref && python -m pytest -q -p no:cacheprovider -p no:asyncio

# 5) 给试做工作区判分（从 starter + submission 重建）
python scripts/score_trial.py --submission <trial workspace>

# 6) 来源/去重与校验和
python identify.py --check
python scripts/make_sha256sums.py
```

依赖：Python ≥ 3.10、pytest 9.2.0、ruff 0.17.6（可选自检）；运行期零第三方依赖。Harbor 环境为 `python:3.12-slim` + `pytest==9.2.0` + `ruff==0.17.6`，`environment.network_mode = "no-network"`，`workdir = "/app"`。

### 验收方一步判定（4 条验收各一条命令 + 期望输出）

| 验收 | 一步命令 | 期望输出（本机实测） |
| --- | --- | --- |
| 1. 完整题（任务/环境/参考解/Rubric/Blocking 齐全） | `python -m pytest -q -k "four_parts or harbor"` | 2 passed；`python scripts/run_local_check.py --with-baseline` 末表：reference **100.00**、baseline **55.00** |
| 2. Rubric 可执行，覆盖四维 | `python -m pytest -q -k "rubric or evidence"` | 2 passed（`evidence/verifier_*.json` 中 5 个校准提交按预期触发 BC；`evidence/mutants.txt` 3/3 CAUGHT） |
| 3. 强模型试做（输出+判分） | `python -m pytest -q -k "model_trial"` | 1 passed；`evidence/model_trial/` 含 `prompt.md`、`report.md`、`submission/`、`verifier_result.json`、`provenance.txt` |
| 4. 来源与授权 | `python -m pytest -q -k "sources or checksums"` | 2 passed（MIT+CC BY 4.0、无实质重复、SHA256SUMS 全量校验通过） |

## 未实跑项与限制（如实声明）

* **Docker / Harbor 未实跑**：本机未安装 Docker，`harbor/environment/Dockerfile` 未做 `docker build`，`harbor run -p harbor -a oracle` 未执行；不提供容器构建日志或镜像 digest。Harbor 1.4 结构由 `test_harbor_task_definition` 静态核对，`harbor/tests/test.sh` 调用的同一个 `run_verifier.py` 已在本机对参考解、基线、3 个校准变体与试做工作区实跑；`test.sh` 本身是 shell 脚本（Windows 本机无 bash 实跑，按 `python:3.12-slim` 标准 bash 编写）。
* **单模型家族**：本机可用的强模型为 DeepSeek V4.1 Flash（`deepseek-v4.1-flash-agent`），未做跨模型横向对比；试做一次通过 100.00，说明当前强模型可完整解出本题，难度定位为"语义细节多、需算法改造且不能越界"，而非"强模型必挂"；8× 门槛与 BC-3/BC-4 对部分尝试仍有区分力（校准变体 55/94/95/20 均 reward=0）。
* **试做 starter 漂移**：试做完成后修正了 `docs/SPEC.md` 的裁剪措辞（与 baseline 的累加求交一致）、新增 1 个公开测试（27→28）与对应隐藏场景/API 检查；试做工作区中这 3 个 starter 文件在最终判分前刷新为交付版本，原始哈希保存在 `evidence/model_trial/baseline_drift/`，试做 agent 的代码/测试未改动且仍全过；详见 `provenance.txt`。
* **判分口径**：verifier 已在参考解、基线、3 个校准变体、3 个缺陷与试做工作区上验证区分度；阈值依据见 `RUBRIC.md` 与 `BLOCKING_CRITERIA.md`。

## 版本锁定

* 仓库：https://github.com/laisy25/clawhunt-23240-vellum-renderer （public）
* 版本：tag **`v1.0`** 指向最终交付提交（含本 README 与全部校验和）；提交哈希用 `git ls-remote --tags <repo>` 或 `git rev-parse v1.0^{commit}` 查询
* `SHA256SUMS` 覆盖全部交付文件（`evidence/` 之外）；`evidence/MANIFEST.sha256` 覆盖全部 evidence 文件；`harbor/tests/verifier/manifest.json` 锁定 8 个受保护 starter 文件与 3 个故障变体
* 复现命令：`python -m pytest -q && python scripts/run_local_check.py --with-baseline && python scripts/make_calibration.py && python identify.py --check`
* **工作量口径**：⑥ 报价中的 2.27 人日为已累计完成的工作量（题包、参考解、verifier、证据与试做随仓库即交）；「中标后 1 天内」指打包移交 + 1 轮小改的交付窗口。

## 含 / 不含（交付边界）

**含**：Harbor 1.4 题包（任务、Dockerfile、starter 慢基线、参考解、`solve.sh`、`test.sh`、隐藏 verifier）；权威 `docs/SPEC.md`；28 项公开测试 + 26 个手写边界场景/144 锚点 + 9 个隐藏随机场景；3 个单缺陷变体；100 分可执行 Rubric 与 4 条 Blocking；3 个校准变体；1 次强模型试做与 provenance；`golden_crosscheck`/`mutants`/`bench`/`identify` 证据；来源/授权/去重/校验和；公开 GitHub 仓库；一键复跑脚本；1 轮验收内小改。

**不含**：Docker 构建与 `harbor run` 容器内实跑（本机无 Docker，已如实声明）；Linux/多机验证；多模型横向对比；其他领域题目；真实业务系统/数据/图像；排行榜或长期运营。

**修改边界**：验收口径内 1 轮免费小改（文档、证据、阈值校准、补测试；不改 SPEC 语义、评分维度与 Blocking）；改语义/删维度/换题视为换题；返工 0.15 人日/轮；新增试做或容器实跑等超范围需求另计。
