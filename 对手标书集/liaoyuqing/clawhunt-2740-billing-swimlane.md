# S1-BP-016 会员空间平台 · 账单生成与逾期催缴流程泳道图

泳道图（drawio + PNG + PDF）+ 步骤说明表 + 账单状态枚举表（9 态）+ 逾期分级催缴规则表（1 / 7 / 30 天）。
泳道到岗位：**会员空间平台 / 财务 / 会员经理 / 企业管理员（会员企业）/ 管理层**。
图内所有名称、金额、单据均为虚构示意数据；标注「待客户确认」的取值均为建议值。

## 目录

```
diagram/bill_swimlane.drawio   # 可编辑源文件（drawio / diagrams.net 直接打开）
diagram/bill_swimlane.png      # 位图，5200x3000（2 倍超采样，清晰可打印）
diagram/bill_swimlane.pdf      # 矢量 A 幅面，2600x1500 pt，文字可检索
docs/steps.md                  # 步骤说明表（27 步）
docs/status-enum.md            # 账单状态枚举表（9 态，含部分支付 / 作废流转条件）
docs/dunning-rules.md          # 逾期分级催缴规则表（到期前 3 天 / 逾期 1 / 7 / 30 天）
docs/tables.xlsx               # 上面三张表 + 通用规则，四个工作表
docs/fonts.md                  # 字体与许可证说明（仓库不含字体文件）
docs/design-notes.md           # 设计口径、假设与建议值清单
src/spec.py                    # 唯一数据源：仅数据常量（泳道 / 节点 / 连线 / 文案）
src/geometry.py                # 版面几何与正交折线
src/scene.py                   # 图元序列（shape/text）
src/render_png.py              # PNG 后端（Pillow，2x 超采样）
src/render_pdf.py              # PDF 后端（reportlab 矢量）
src/drawio.py                  # drawio 生成器（含泳道 / 节点 / 连线 / 图例）
src/tables.py                  # 三张表的 markdown + xlsx 生成器
src/build.py                   # 一键重建全部产物
src/verify.py                  # 自检：结构、数量、文案、正交、产物、敏感串
tests/test_deliverables.py     # pytest 回归（调用 verify）
evidence/                      # 构建与验证日志、manifest.sha256 产物哈希清单
```

## 环境与依赖

- Windows 10/11 + PowerShell 5.1，或任意带中文字体的 Python 3.11 环境
- Python 3.11.9，依赖见 `requirements.txt`：Pillow、reportlab、openpyxl、pypdf、lxml、pytest
- 中文字体：脚本会依次寻找 Microsoft YaHei（Windows 自带）与 Noto Sans SC / Source Han Sans（开源）
  ，也可用环境变量 `CLAWHUNT_FONT_DIR` 指定字体目录。字体不随仓库分发，见 `docs/fonts.md`。
- 不依赖 Docker、Graphviz、drawio CLI 或任何在线服务，全部离线生成。

## 构建

```powershell
cd src
pip install -r ../requirements.txt
python build.py            # 重新生成 drawio / png / pdf / md / xlsx
```

构建输出示例（同一份 spec 一次生成全部格式，三者内容一致）：

```
diagram\bill_swimlane.drawio    45069 bytes
diagram\bill_swimlane.png     607690 bytes
diagram\bill_swimlane.pdf     205487 bytes
docs\steps.md                   4374 bytes
docs\status-enum.md             1957 bytes
docs\dunning-rules.md           1782 bytes
docs\tables.xlsx               12395 bytes
evidence\manifest.sha256         362 bytes
```

## 自检与测试

```powershell
cd src
python verify.py           # 20 项检查，0 失败时退出码 0；报告写入 evidence/verify-report.txt
cd ..
python -m pytest -q        # 回归测试，全部用例通过
```

`verify.py` 覆盖的检查：

| 编号 | 检查内容 |
| --- | --- |
| C01 | 5 条岗位泳道，名称与岗位一致 |
| C02 | 节点 / 连线数量（31 / 33） |
| C03 | 4 个排他网关，含「财务审核」「是否有异议」 |
| C04 | 5 个定时事件，逾期分级写明处理岗位 |
| C05 | 金额口径：注释卡与流程节点都必须写明规则计算、以分为整数、不由 AI 计算 |
| C06 | 「待客户确认」标注数量 |
| C07–C08 | 9 个状态枚举；部分支付 / 作废流转条件 |
| C09–C10 | 催缴 4 级含处理岗位；步骤表 27 行 |
| C11–C12 | 文本不超框；连线全部正交（无斜线） |
| C13–C14 | PNG 尺寸 5200x3000；PDF 单页 2600x1500 |
| C15 | drawio 可解析，单元 / 连线 / 泳道数量与 spec 一致，无悬空引用 |
| C16–C17 | 文档产物存在；markdown 表行数与源数据一致 |
| C18 | 全仓扫描敏感串与占位符（令牌前缀、内部地址、占位词）无命中 |
| C19 | drawio 中 `P_RULE` 节点文案含「规则计算」「分为整数」「非 AI」三短语，且父泳道为会员空间平台、有入边与出边 |
| C20 | 4 个二进制 / 表格产物的 sha256 与 `evidence/manifest.sha256` 完全一致 |

## 单一数据源与产物哈希

`src/spec.py` 只放数据常量：泳道名称、节点字典（含全部图中文案）、连线字典（含折点与标签位置）、
状态与催缴表文案、图例文字，以及页面尺寸。它没有条件分支、没有 I/O、没有渲染逻辑——
图上的每一句话、每个框和每条线都来自这些常量，可以直接在 JSON/YAML 里逐条核对。
把常量变成图与表的代码集中在 `src/geometry.py`、`src/scene.py`、`src/render_png.py`、
`src/render_pdf.py`、`src/drawio.py`、`src/tables.py`，生成链 `build.py` → `verify.py` 全部在本仓库内。

`build.py` 在写完产物后计算 4 个文件的 sha256 并写入 `evidence/manifest.sha256`：
drawio 源文件、PNG、PDF、`docs/tables.xlsx`。`verify.py` 的 C20 会重新计算并逐条比对，
因此匿名下载的压缩包可以直接证明「跑的就是看到的字节」：

```text
python src/verify.py   -> C19 规则计算节点 入 1 / 出 1，三短语齐全
                       -> C20 产物 sha256: 4/4 与 evidence/manifest.sha256 一致
```

## 图中体现的要点（对应验收标准）

1. **5 条岗位泳道**，含「财务审核」「是否有异议」两个排他网关（diamond 形状 + 「排他网关」标注）。
2. **逾期 1 / 7 / 30 天**均为定时事件（圆形时钟图标，标注「定时事件」与建议值），分别写明处理岗位：
   逾期 1 天 → 会员空间平台自动提醒；逾期 7 天 → 会员经理沟通；逾期 30 天 → 管理层决策。
3. **账单状态枚举 9 态**：草稿、待审核、已发布、有异议、部分支付、已支付、逾期、已核销、已作废；
   部分支付保留剩余应收、作废需填原因留痕，流转条件见 `docs/status-enum.md`。
4. **金额口径是流程节点而非旁注**：会员空间平台泳道有独立任务节点「按合同规则生成草稿」，
   节点正文写明「合同计费规则 + 使用记录」「金额 = 规则计算」「以分为整数存储」「非 AI 计算」，
   上游接「汇总费用项」、下游接「校验合计与明细」，入边与出边都画在图上；
   「金额口径」注释卡与图例说明保留为补充，步骤表第 2 步同步同一口径。

其余必备要素：出账日（每月 1 日，建议值）、按合同规则生成草稿、财务审核排他网关（通过 / 调整，调整必须填原因留痕）、
发布、企业查看与异议、到期前 3 天提醒、收款登记（线上回调 / 线下财务确认）、部分支付保留应收、开票、核销关闭。

## 已知限制

- 所有时间口径（每月 1 日出账、到期日 = 出账日 + 15 天、提前 3 天提醒、1 / 7 / 30 天分级）均为建议值，需客户确认后修订；
  修订只改 `src/spec.py` 与 `src/tables.py` 重跑构建即可，三种格式保持同步。
- 未接入真实计费规则、支付渠道或消息模板；图为流程设计稿，不含实现代码。
- drawio 文件为纯 mxGraph XML（泳道 + 节点 + 连线 + 图例），未使用 drawio 专有多页/标签容器特性。
- PNG 为 2 倍超采样位图，用于打印；需要无限缩放时用 PDF 或 drawio 源文件。
- `evidence/manifest.sha256` 固定的是当前提交内产物的字节；重新运行 `build.py` 会连同 manifest 一起更新，
  提交时两者必须同批提交，否则 C20 会失败。

## 许可

交付物按客户项目使用。字体不随仓库分发，见 `docs/fonts.md`；代码依赖均为 BSD/MIT/Apache 等宽松许可。
