# 会员空间平台 · 前台接待练习题库

面向商务会员空间前台接待岗的 40 题练习题，用于新人知识测验（通过线 80 分）。题库以 CSV 与 JSON 两种格式交付，两者由同一份数据源生成，逐条逐字段一致；另附知识点覆盖表与出题说明，并提供一键复跑的校验脚本与实测日志。

全部内容为虚构设定：6 类空间、4 个 Pad 入口、15 条作业规则均为本单编写的培训设定，不含任何真实企业、真实个人信息或客户名称。

## 一、交付内容与文件索引

| 文件 | 说明 |
| --- | --- |
| `dist/question_bank.json` | 题库 JSON，顶层为数组，40 条，每题 8 个字段 |
| `dist/question_bank.csv` | 题库 CSV，UTF-8 无 BOM，LF 换行，8 列，与 JSON 同源同序 |
| `dist/knowledge_coverage.csv` | 知识点覆盖表的机器可读版本，7 行 |
| `docs/knowledge-coverage.md` | 知识点覆盖表（人读版，含题型分布与规则引用统计） |
| `docs/authoring-guide.md` | 出题说明：岗位能力模型、题型规范、解析写法、难度标定、维护流程 |
| `docs/checks/ac-evidence.log` | 四条验收标准的逐条证据，五列：检查项、方法、预期、实测、证据文件 |
| `docs/checks/anonymous-verify.log` | 匿名公开验证记录：不登录拉取压缩包、在解压副本内复跑校验的完整输出 |
| `docs/checks/verify.log` | 校验脚本完整输出，19 项检查逐项 PASS |
| `docs/checks/consistency.log` | CSV 与 JSON 逐条逐字段比对明细，40 行 |
| `docs/checks/ac2-spotcheck.log` | AC2 抽查 10 题的解析原文与规则名称 |
| `docs/checks/security-scan.log` | 敏感串与占位串扫描结果，命中 0 |
| `docs/checks/pytest.log` | 自动化测试输出，14 项通过 |
| `docs/checks/build.log` | 生成脚本输出，包含题目总数、题型分布、覆盖情况 |
| `build_bank.py` | 生成脚本：读取单一数据源，写出 JSON、CSV 与覆盖表 |
| `verify_bank.py` | 校验脚本：黑盒读取 dist 与 docs，逐条核对四条验收标准，可刷新证据日志 |
| `src/rules_catalog.py` | 规则目录：15 条规则编号与名称、7 个知识点、字段清单 |
| `src/bank_part_a.py` | 数据源分册一：空间与设施 6 题、服务标准 6 题 |
| `src/bank_part_b.py` | 数据源分册二：预约核验与活动签到 6 题、价格口径 5 题 |
| `src/bank_part_c.py` | 数据源分册三：隐私规则 6 题、投诉处理流程 6 题、L1 权限边界 5 题 |
| `src/bank_source.py` | 数据源聚合与自检：题号连续、答案落在选项内、解析必须引用规则 |
| `tests/test_bank.py` | 自动化测试，覆盖 AC1 至 AC4、同源生成与产物一致性 |
| `pytest.ini` | 测试配置，指定测试目录与导入路径 |
| `requirements-dev.txt` | 仅测试所需的第三方依赖 |

## 二、环境与运行

运行环境：Python 3.11 或更高版本。生成与校验脚本只使用标准库，不需要安装任何依赖；只有运行自动化测试需要 `pytest`。

```bash
# 1. 生成题库（JSON、CSV、覆盖表）
python build_bank.py

# 2. 校验并刷新全部证据日志
python verify_bank.py --evidence

# 3. 运行自动化测试（可选，需要 pytest）
python -m pip install -r requirements-dev.txt
python -m pytest -q tests
```

预期输出（与本仓库 `docs/checks` 下日志一致）：

- `build_bank.py`：`题目总数: 40`，`题型分布: 单选 15、多选 10、判断 5、情景 10`，并逐行打印 7 个知识点的题数与题号。
- `verify_bank.py --evidence`：19 项检查全部 PASS，末行为 `RESULT: PASS 19/19 项检查通过`，退出码 0。
- `python -m pytest -q tests`：`14 passed`，退出码 0。

`verify_bank.py` 的退出码：0 表示全部通过，1 表示存在失败项，失败项会在输出中以 FAIL 标出并给出预期值与实测值。

匿名公开验证（不带任何凭据，用于证明结果不依赖本机环境）：

```bash
# 下载公开仓库压缩包并解压
curl.exe -sS -L --http1.1 -o repo.zip https://codeload.github.com/liaoyuqing/clawhunt-3126-frontdesk-quiz/zip/refs/heads/main

# 在解压出来的副本目录内直接复跑校验
python verify_bank.py
```

实测返回 200、63244 字节，解压副本内 19 项检查同样全部 PASS，完整输出见 `docs/checks/anonymous-verify.log`。

## 三、数据格式

每题固定 8 个字段，CSV 表头与 JSON 键名逐字一致且顺序相同：

| 字段 | 类型 | 取值说明 |
| --- | --- | --- |
| `question_id` | 字符串 | `Q001` 至 `Q040`，唯一且连续 |
| `type` | 字符串 | `单选`、`多选`、`判断`、`情景` 四种之一 |
| `stem` | 字符串 | 题干；情景题为一段虚构对话加提问 |
| `options` | 字符串数组 | 每题 4 个选项（判断题 2 个），前缀为 `A. ` 至 `D. ` |
| `answer` | 字符串 | 单选与情景为单个字母；多选为字母升序、半角逗号分隔，如 `A,B,D`；判断 `A` 表示正确、`B` 表示错误 |
| `explanation` | 字符串 | 解析，含结论与理由，并以 `依据：《规则编号 规则名称》第 N 条` 结尾 |
| `knowledge_point` | 字符串 | 7 个知识点之一 |
| `difficulty` | 整数 | 1 易、2 中、3 难 |

CSV 约定（与 JSON 完全一致的实现方式）：

1. 编码 UTF-8、不带 BOM、换行 LF，`csv.DictReader` 可直接读取。
2. `options` 单元格存放等价的 JSON 数组文本，例如 `["A. 开放工位", "B. 独立办公室"]`，因此 CSV 与 JSON 的每个字段都可以逐字比对。
3. `difficulty` 在 CSV 中为数字字符串，读取后转整数即与 JSON 相同。
4. 用 Excel 直接双击打开会因无 BOM 而显示乱码，请在「数据 → 从文本/CSV」中导入并选择 UTF-8；导入后 `options` 单元格会显示方括号与引号，属预期现象。

JSON 顶层为数组，可直接被 `json.load` 解析：

```python
import json
questions = json.load(open("dist/question_bank.json", encoding="utf-8"))
assert len(questions) == 40
assert questions[0]["question_id"] == "Q001"
```

## 四、分布

| 题型 | 题数 |
| --- | --- |
| 单选 | 15 |
| 多选 | 10 |
| 判断 | 5 |
| 情景 | 10 |
| 合计 | 40 |

| 知识点 | 题数 | 题号 |
| --- | --- | --- |
| 空间与设施 | 6 | Q001 至 Q006 |
| 服务标准 | 6 | Q007 至 Q012 |
| 预约核验与活动签到 | 6 | Q013 至 Q018 |
| 价格口径 | 5 | Q019 至 Q023 |
| 隐私规则 | 6 | Q024 至 Q029 |
| 投诉处理流程 | 6 | Q030 至 Q035 |
| L1 权限边界 | 5 | Q036 至 Q040 |

每个知识点均不少于 4 题，逐题题型拆分与规则引用统计见 `docs/knowledge-coverage.md`。

## 五、评分与使用建议

1. 建议每题 2.5 分，满分 100 分；通过线 80 分即答对 32 题。若要按题型加权，可在读取 JSON 后自行调整。
2. 多选题按全对计分，不设部分分，避免新人靠猜得分。
3. 建议限时 40 分钟，情景题可与带岗师傅逐题复盘。
4. 题库只提供题目与答案，判分由使用方的考试工具完成，`answer` 字段即为标准答案。

## 六、四条验收标准与对应证据

| 验收标准 | 检查项 | 证据文件 |
| --- | --- | --- |
| AC1 总数 40，题型 15 / 10 / 5 / 10 | 条目计数、题型计数、题号连续性、题干去重 | `docs/checks/verify.log` |
| AC2 每题有答案与解析，解析写明规则名称 | 答案落在选项内、解析含依据与规则名称、抽查 10 题 | `docs/checks/ac2-spotcheck.log` |
| AC3 七个知识点各至少 4 题 | 按知识点计数、覆盖表与数据交叉核对 | `docs/knowledge-coverage.md` |
| AC4 JSON 可被标准解析器解析，字段名一致 | `json.load` 解析、字段名与顺序、类型检查 | `docs/checks/verify.log` |

五列汇总见 `docs/checks/ac-evidence.log`。CSV 与 JSON 一致性、敏感串扫描等附加检查分别见 `docs/checks/consistency.log` 与 `docs/checks/security-scan.log`。

## 七、虚构数据声明

1. 题库中的空间名称、规则编号、条款内容、示例企业与人物均为虚构，与任何真实机构的制度无关。
2. 不采集、不存储任何真实个人信息；情景对话中的称谓为通用称呼，不指向具体个人。
3. 仓库内不含任何平台凭据、访问令牌、客户名称与本机路径；`docs/checks/security-scan.log` 记录了扫描结果。

## 八、已知限制

1. 只交付题库与说明，不包含在线考试页面、账号体系与判分服务；如需要，可在读取 JSON 后接入既有培训系统。
2. 情景题为客观选择题，按最恰当选项判分，不提供主观评分标准。
3. 规则条款编号（例如第 4 条）为本单设定的培训口径，正式启用前建议由业务负责人逐条确认。
4. 多选答案以字母升序存储，读取端需按逗号拆分，不依赖字母顺序。
5. 校验脚本只核对结构、分布与规则引用，不判断题目在业务上是否恰当；业务正确性需人工评审。
6. 覆盖表由生成脚本产出，请勿手工修改 `dist` 与 `docs/knowledge-coverage.md`；修改需求时先改 `src`，再依次运行生成与校验脚本。

