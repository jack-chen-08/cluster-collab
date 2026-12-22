# 商标近似检索流程与记录模板（会员空间平台 · 品牌模块）

本仓库交付《商标近似检索流程与记录模板》一套材料，对应工单要求的三个交付物：

| 交付物 | 文件 | 说明 |
| --- | --- | --- |
| 检索流程文档 | `docs/trademark-search-process.md` | 按名称、按图形要素、按类别三种检索方式的完整操作流程，含近似判断规则（读音、字形、含义）、18 项记录字段与三级风险判定标准 |
| 记录模板（Excel） | `templates/trademark-search-record-template.xlsx` | 5 个工作表：检索记录、字段说明、风险等级标准、演示记录、使用说明；含下拉校验与 18 列标准字段 |
| 2 个演示记录 | `docs/demo-records.md` 与 Excel 的 `04_演示记录` 工作表 | 用虚构名称「澜柯造物」「煦屿集」演示检索记录填写与风险判定过程，不涉及任何真实申请 |

## 验收对应

| 验收条件 | 对应产物 | 证据 |
| --- | --- | --- |
| 流程覆盖名称、图形、类别三种检索方式 | 流程文档第 4、5、6 章 | `docs/trademark-search-process.md`；`docs/checks/ac-states.log` 中 AC=1 各行 |
| 风险等级判定标准分 3 级并有说明 | 流程文档第 8 章；Excel `03_风险等级标准` | `docs/checks/ac-states.log` 中 AC=2 各行；`tests/test_deliverables.py` 的等级断言 |
| 演示记录使用虚构名称 | `docs/demo-records.md`；Excel `04_演示记录` | `docs/checks/ac-states.log` 中 AC=3 各行；`scripts/schema.py` 的虚构名称校验与反向对照用例 |

## 环境与依赖

- Python 3.11 或以上（实测 3.11.9）。
- 唯一第三方依赖：`openpyxl==3.1.5`，只用于生成与校验 Excel 模板。
- 不需要数据库、缓存、网络或任何外部账号；本单无跨工单接口依赖，因此没有 mock 或接口桩。

## 安装

```bash
python -m pip install -r requirements.txt
```

## 生成交付物

Excel 模板由脚本生成，便于复核与再生成（二进制文件已随仓库提交，无需生成也能直接打开）：

```bash
python scripts/build_template.py
```

预期输出：

```text
WROTE templates/trademark-search-record-template.xlsx
SHEETS 01_检索记录, 02_字段说明, 03_风险等级标准, 04_演示记录, 05_使用说明
FIELDS 18; DEMO_ROWS 11
```

证据状态日志同样由脚本按当前文件实测生成，不手写：

```bash
python scripts/emit_ac_states.py
```

预期输出：

```text
WROTE docs/checks/ac-states.log (rows=12)
```

## 运行测试

```bash
python -m unittest discover -s tests -v
```

预期输出（12 个用例全部通过，退出码 0）：

```text
test_ac_states_log_is_current (test_deliverables.DeliverableTests) ... ok
...
Ran 12 tests in 0.2s

OK
```

真实运行输出与退出码见 `docs/checks/test-run.log`。

## 目录结构

```text
.
├─ README.md
├─ requirements.txt
├─ docs/
│  ├─ trademark-search-process.md        检索流程文档（主交付）
│  ├─ demo-records.md                    2 个虚构演示记录
│  └─ checks/
│     ├─ ac-states.log                   验收状态机器可读日志（脚本生成）
│     ├─ test-run.log                    测试真实输出与退出码
│     └─ build-template.log              模板生成真实输出与退出码
├─ templates/
│  └─ trademark-search-record-template.xlsx
├─ scripts/
│  ├─ build_template.py                  生成 Excel 模板
│  ├─ emit_ac_states.py                  按文件实测生成验收状态日志
│  └─ schema.py                          字段/取值/演示数据的唯一事实源
└─ tests/
   └─ test_deliverables.py               12 个校验用例，含 1 个反向对照用例
```

## 数据与保密

- 文档与模板中的名称、注册号、权利人、日期全部为虚构示例，不指向任何真实企业、个人或商标；不涉及真实申请。
- 模板不含任何密钥、令牌、账号或个人信息；不采集、不上传检索数据。
- 检索在公开的中国商标网查询入口人工执行，本仓库不抓取、不存储任何真实商标数据。

## 边界

- 本流程是内部作业规范与风险提示，不构成法律意见，也不能保证注册成功。
- 三级风险是筛查结论，不等同于商标局的审查结论；最终以审查决定与专业检索报告为准。
- 流程中的系统入口名称按公开查询系统的通用叫法描述，界面位置可能随官方改版变化，操作以现场界面为准。