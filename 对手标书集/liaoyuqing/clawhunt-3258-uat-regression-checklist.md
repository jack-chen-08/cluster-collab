# UAT 回归验证清单（订单 #3258 · S4-UAT-027）

本仓库交付《回归验证清单.xlsx》：按 9 个回归模块列出缺陷修复后每次都必须回归的核心场景，
每条场景写明最少步骤与预期结果，并单独标注「自动化或人工」与「自动化覆盖」，另附自动化覆盖汇总统计。

## 一、交付物

| 路径 | 说明 |
| --- | --- |
| 回归验证清单.xlsx | 交付主文件，含「回归验证清单」与「自动化覆盖汇总」两个工作表 |
| deliverables/回归验证清单.xlsx | 与根目录同名文件的副本，内容一致（校验脚本比对 sha256） |
| scripts/scenarios_data.py | 场景唯一数据源：9 个模块、21 条回归场景、场景与既有自动化用例对应关系 |
| scripts/generate_checklist.py | 用 openpyxl 生成 xlsx（读取上面的数据源） |
| scripts/verify.py | 自检脚本：断言场景数、自动化或人工已填、最少步骤与预期结果非空、9 模块齐全 |
| scripts/scan.py | 仓库文本卫生扫描：禁用词、私有地址、密钥与长提交号 |
| docs/checks/ac-states.log | 逐条 AC 的期望值、实测值与证据文件 |
| docs/checks/verify-run.log | 自检脚本实跑输出 |
| docs/checks/scan.log | 卫生扫描实跑输出 |
| docs/checks/generate-run.log | 生成脚本实跑输出 |
| docs/checks/repo-status.log | 匿名可读实测（raw 拉取关键文件） |

## 二、工作表结构

工作表「回归验证清单」列：场景编号 / 模块 / 场景名称 / 优先级 / 自动化或人工 / 自动化覆盖 / 最少步骤 / 预期结果。

- 「自动化或人工」取值只有两种：自动化、人工；
- 「自动化覆盖」取值三种：已覆盖、部分覆盖、未覆盖，表示该场景当前是否已有自动化用例兜底；
- 「最少步骤」按 1) 2) 3) 编号给出可直接执行的最小路径；
- 「预期结果」写成可判定的断言句，避免「正常显示」这类无法判定的表述。

工作表「自动化覆盖汇总」含三块：按模块的统计表（含合计行）、总体统计（场景总数、模块数、自动化与人工条数及占比、自动化用例覆盖率）、场景与既有自动化用例编号的对应关系表。

## 三、覆盖范围

9 个模块与场景数（合计 21 条，其中自动化 9 条、人工 12 条）：

| 模块 | 场景数 | 自动化 | 人工 |
| --- | --- | --- | --- |
| 登录与权限 | 3 | 2 | 1 |
| 会员 360 | 2 | 1 | 1 |
| SOP 执行 | 2 | 1 | 1 |
| 匹配推荐 | 2 | 1 | 1 |
| 招商报价与审批 | 3 | 1 | 2 |
| 电子签 | 2 | 1 | 1 |
| 活动报名与签到 | 3 | 1 | 2 |
| 知识问答带出处 | 2 | 1 | 1 |
| 驾驶舱指标 | 2 | 1 | 1 |
| 合计 | 21 | 9 | 12 |

## 四、运行前提

- Python 3.11 及以上；
- openpyxl（生成与读取 xlsx）；
- 全流程离线，不连接任何外部服务，不引入向境外发送数据的第三方组件；
- 场景中出现的账号、会员、合同、活动、需求等标识均为虚构演示数据，不含真实主体信息。

安装依赖：

```
pip install openpyxl
```

## 五、生成与验证命令

```
python scripts/generate_checklist.py   # 生成 回归验证清单.xlsx（并同步 deliverables 副本）
python scripts/verify.py                # 断言校验，全部通过打印 VERIFY_OK，退出码 0
python scripts/scan.py                  # 文本卫生扫描，无命中打印 SCAN_OK，退出码 0
```

自检脚本覆盖的断言：工作簿存在且副本一致、必需列齐全、场景总数不少于 9、每行「自动化或人工」已填且取值合法、每行「最少步骤」与「预期结果」非空、每行「自动化覆盖」已填且取值合法、9 个模块齐全且每模块至少 1 条、场景编号唯一、汇总表统计与主表一致。

实测输出见 docs/checks/verify-run.log、docs/checks/scan.log、docs/checks/generate-run.log。

## 六、目录结构

```
回归验证清单.xlsx
deliverables/回归验证清单.xlsx
docs/checks/ac-states.log
docs/checks/generate-run.log
docs/checks/repo-status.log
docs/checks/scan.log
docs/checks/verify-run.log
scripts/generate_checklist.py
scripts/scan.py
scripts/scenarios_data.py
scripts/verify.py
README.md
```

## 七、说明

- 清单描述的是回归执行口径与判定标准，不包含任何客户或企业的真实信息；
- 既有自动化用例编号（E2E- 前缀）为演示用编号，接入真实端到端回归工程时按实际编号替换即可，清单结构与校验脚本不需要改动；
- 需要把场景并入自动化流水线时，按「场景编号」建立映射，由 scripts/scenarios_data.py 的 EXISTING_CASES 统一维护。