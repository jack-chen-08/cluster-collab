# 会员续约流程泳道图（S1-BP-004）

ClawHunt 工单 #2680 交付仓库：会员空间平台的**续约流程泳道图**及其配套表格、校验脚本。
全部内容由 `tools/renewal_model.py` 这一份事实源生成，图与表不会互相漂移。

## 交付物

| 文件 | 说明 |
| --- | --- |
| `diagram/renewal-swimlane.drawio` | 可编辑源文件（draw.io / diagrams.net 打开），泳道、节点、连线均带自定义属性 |
| `diagram/renewal-swimlane.svg` | 矢量图，任意缩放不失真 |
| `diagram/renewal-swimlane.png` | 位图预览（3192×1138，1.3 倍画布） |
| `diagram/renewal-swimlane.pdf` | 按画布比例的单页横向 PDF（宽 2384 pt，约等于 A1 宽，可直接缩放打印） |
| `docs/renewal-process-tables.xlsx` | 6 张表：概览、步骤说明、状态枚举、状态流转、提醒规则、升级规则 |
| `docs/0*-*.csv` | 上述 5 张明细表的 CSV 镜像（UTF-8 with BOM，Excel 可直接打开） |
| `docs/checks/ac-report.{json,md}` | AC 逐条实测报告（脚本生成） |
| `docs/checks/tables-stats.json` | 表格行数等统计（脚本生成） |

## 快速开始（复现全部产物）

```bash
python -m pip install -r requirements.txt
python tools/font_subset.py     # 仅首次或改动文案后需要：生成打包字体子集
python tools/build_diagram.py   # drawio / SVG / PNG / PDF
python tools/build_tables.py    # XLSX + CSV 镜像 + 统计
python tools/check_ac.py        # AC 校验，退出码 0 表示 28 项判据全部通过
python -m pytest tests -q       # 模型不变量 + 产物校验，共 13 个用例
```

也可以一条命令跑完：

```bash
python tools/rebuild.py
```

## 目录结构

```
tools/renewal_model.py    单一事实源：泳道、23 个节点、24 条连线、7 状态、13 条流转、提醒与升级规则
tools/build_diagram.py    读模型，输出 drawio / SVG / PNG / PDF（四者共用同一套坐标）
tools/build_tables.py     读模型，输出 XLSX 与 CSV 镜像
tools/check_ac.py         只解析产物（drawio XML / CSV / XLSX / PNG / PDF），不信任模型，28 项数值判据
tools/font_subset.py      从系统 CJK 字体裁出打包字体子集，保证离线可重建
tools/rebuild.py          一键重建 + 校验
tests/                    pytest：模型不变量、文本不溢出泳道、产物完整性
assets/fonts/             字体子集（约 105 KB × 2），仅供 PNG/PDF 渲染
```

## 图形内容

- **6 条岗位泳道**：会员企业、会员经理、招商主管、财务、管理层、会员空间平台。
- **23 个节点**：13 个步骤、3 个排他网关、4 个定时事件、2 个子流程、1 个结束节点。
- **定时事件**：T-90 生成续约任务、T-60 二次提醒、T-30 一级升级（接收：招商主管）、T-15 二级升级（接收：管理层）。
- **7 个状态**：待跟进、沟通中、方案已提交、审批中、已续约、确认不续约、已升级。
- **不续约分支**：`是否续约?` 判定为「不续约」→ `登记不续约原因` → 双边框子流程 `退租与退出流程`。

## 验收标准对照

| AC | 判据（脚本可判定） | 实测 |
| --- | --- | --- |
| 1. 至少 6 条岗位泳道、14 个步骤，含 90/60/30 天定时事件 | swimlane 顶点 ≥ 6；带 stepNo 节点 ≥ 14；T-90/T-60/T-30 事件齐备 | 6 条 / 23 个 / 4 个定时事件 |
| 2. 两级超时升级（30/15 天）以定时事件表示并写明接收岗位 | 升级规则 2 行；T-30、T-15 各一行；接收岗位为泳道岗位 | 招商主管 / 管理层 |
| 3. 状态枚举表 7 个状态及流转条件 | 状态 7 行；流转 ≥ 7 行且条件非空 | 7 状态 / 13 条流转 |
| 4. 不续约分支以子流程符号指向退租与退出流程 | 子流程节点标题含退租与退出；不续约连线存在 | 双边框子流程，`不续约` 标签 |

完整实测输出见 `docs/checks/ac-report.md`（28/28 PASS）。

## 设计约束

- 所有坐标、文案、规则集中在 `tools/renewal_model.py`；改一处，图与表同时更新。
- drawio 节点带 `kind / stepNo / laneName / receiver / ac` 自定义属性，便于评审按 AC 过滤。
- 文本换行在生成阶段按真实字宽计算，`tests/test_model.py` 断言标题与备注不越出节点边框。
- 仓储内不写本机绝对路径；字体子集随仓库分发，离线机器也能重建 PNG/PDF。

## 字体与许可

`assets/fonts/RenewalSans-*.ttf` 是阿里巴巴普惠体 2.0（Alibaba PuHuiTi 2.0）的字形子集，
仅包含本图用到的约 490 个字符，按该字体免费商用许可使用；子集由 `tools/font_subset.py` 生成，
可随时替换为 Noto Sans CJK / 微软雅黑等任意 CJK 字体后重建。

## 数据与保密

图中出现的会员名称、合同编号、人名、金额均为虚构示例，不含任何真实个人信息或企业信息；
示意图不涉及客户名称。

## 已知边界

- drawio 用内置泳道与正交连线路由，个别连线拐点由模型显式给出；如需在 draw.io 中手工拖动，
  请保持 `kind/stepNo` 属性不丢失，以便再次运行校验。
- PNG/PDF 渲染依赖 CJK 字体子集；新增文案后必须先跑 `tools/font_subset.py`，否则会缺字
  （`build_diagram.py` 会在渲染前检查字符覆盖并报错）。
- 提醒与升级规则中的时限（2 个工作日、48 小时）为流程约定值，落地时需与客户实际 SLA 对齐。