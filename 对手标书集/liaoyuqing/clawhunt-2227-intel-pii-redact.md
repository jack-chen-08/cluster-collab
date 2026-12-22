# intel-privacy-redaction

情报正文送模型之前的个人信息脱敏与名单省略（工单 **S5-INTEL-022**）。

平台的情报摘要链路会把外部采集到的正文直接交给模型。正文里经常混着公示名单、
经办人手机号、证件号、收款账号。这些字段既没有必要进入模型上下文，也会把个人信息
留在提示词日志里。本库在**进入模型网关之前**做两件事：

1. 连续 10 行及以上的公示名单表格整体省略为一个标记；
2. 剩下的正文里，手机号、座机、邮箱、身份证号、银行卡号替换为稳定编号的占位符。

纯规则、纯函数、无第三方依赖、不联网：同一份输入永远得到同一份输出。

## 安装与自检

```bash
python -m pip install -e .
python -m pytest -q            # 150 项测试
python scripts/eval_redaction.py   # 逐样本评测表 + 召回/精确率
```

要求 Python 3.11+。运行期依赖为零（`dependencies = []`），测试只需 `pytest`。

## 命令行

```bash
# 脱敏到新文件，并写一份不含原值的报告
intel-redact redact --input notice.txt --output notice.masked.txt --report report.json

# 只看风险，不产出正文；有命中时退出码 1
intel-redact scan --input notice.txt

# 管道用法：正文走 stdout，统计走 stderr
intel-redact redact --input notice.txt | your-gateway-client
```

`scan` 只打印 `kind / rule / line / column / length`，**从不回显命中的原值**，
因此可以安全地贴进工单或日志。退出码约定：`0` 干净、`1` 有命中、`2` 用法错误、
`3` 读文件失败。

## 库接口

```python
from intel_privacy import redact_intel_text, find_pii_spans

result = redact_intel_text(text)
result.text            # 脱敏后的正文
result.counts          # {'PHONE': 2, 'EMAIL': 1}
result.roster_rows     # 被省略的名单行数
result.to_dict()       # 只有计数与偏移，没有原值

find_pii_spans(text)   # 只检测：((Span(kind='PHONE', start=3, end=14, rule='mobile'),),)
```

`Span` 只记录 `kind / start / end / rule`，不保存命中的字符串——审计记录和扫描报告
因此天然不含个人信息。

## 处理顺序与为什么是这个顺序

```text
原文 ──[1] 名单省略──> 保留区段 ──[2] 标识符遮罩──> 送模型的正文
                          │
                          └─ 计数只统计真正出现在输出里的替换
```

先省略名单、再在**保留区段内**检测，是为了让 `counts` 反映输出而不是输入：被省略的
12 行名单里有 12 个手机号，它们会随整块消失，不该出现在报告里假装被逐个替换过。

## 名单省略规则

* 一行算表格行：含 `|` 且切出 ≥2 列；含制表符且 ≥2 列；含逗号且 ≥3 列；或两个以上
  空格切出 ≥3 列。
* 一行算**名单数据行**：某一列像人名（姓氏表 + 2–3 个汉字，或少数民族名的 `·` 形式），
  或某一列像企业名（含有限公司/集团/事务所/银行等后缀）。
* 表头行与 `|---|` 分隔行不算数据行，所以 12 行名单配 1 行表头仍然报 `共 12 行`。
* 连续 ≥10 个数据行才省略；9 行不省略，但其中每个号码仍会被逐个遮罩。
* 机构名单不算：`医院 / 学校 / 学院 / 大学` 不在企业后缀表里；编号散文清单
  `1. 某局` 因为没有第二列，不会被当成表格行。见 `tests/test_roster_elision.py`。
* 省略后的标记固定为 `[名单已省略，共 N 行]`。

## 标识符规则

| 类型 | 触发条件 | 保守侧的处理 |
|---|---|---|
| `PHONE` | 大陆手机 `1[3-9]` 开头、可带 `+86`、可空格/短横分组；座机 `0` 开头 + 7–8 位，可带分机 | `400/800/95588/12345` 等公共服务号不遮 |
| `EMAIL` | 常规邮箱字形，本地段 1–64 字符，域名 1–4 段 | 本地段以点开头/结尾或含 `..` 的畸形字形跳过 |
| `IDCARD` | 18 位（省码 + 生日 + 顺序码 + `[0-9X]`）或 15 位老证件 | 省码不合法 → 当普通数字；**姓日非法仍然遮罩**并标记 `idcard18-date-invalid` |
| `BANKCARD` | 四位分组写法，或 Luhn 通过，或前 20 字符内有 `账号/卡号/收款/开户/转账` 等词 | 裸 16–19 位且三条都不满足 → 保留（通常业务编码） |

重复出现同一个值时复用同一个编号（`[PHONE_1]` 保持是 `[PHONE_1]`），这样下游模型
仍能判断「同一个人」「不同的人」，但看不到值。全角数字在检测前折叠为半角，
折叠是逐字符等长替换，偏移量始终对齐原文。

## 统一入口与静态检查（AC-4）

`src/intel_privacy/gateway.py` 里的 `call_intel_model()` 是唯一允许触达模型传输层的地方，
顺序固定为：脱敏 → 复扫校验 → 写审计 → 调用传输层。复扫若仍有命中，抛
`PrivacyLeakError` 并且**不发出请求**，异常文本只带 `kind/rule/offset`。

`scripts/check_model_entrypoints.py` 用 AST 静态检查保证没有旁路：

```bash
python scripts/check_model_entrypoints.py --json
```

| 规则 | 含义 |
|---|---|
| `E100` | 直接导入供应商 SDK（openai / anthropic / dashscope / zhipuai …） |
| `E110` | 直接使用 HTTP 客户端（requests / httpx / aiohttp / urllib3 / urllib.request） |
| `E120` | 调用供应商客户端链（`chat.completions.create` / `messages.create` / `generate_content` …） |
| `E130` | 硬编码模型端点域名 |
| `E140` | 在 `gateway.py` 之外调用传输层 `.complete(...)` |
| `E200` / `E210` | `gateway.py` 里没有调用 `redact_intel_text` / `assert_masked_clean` |
| `E201` / `E220` | 缺 `gateway.py` / 全模块没有任何经由统一入口的调用点 |

检查器自己也要被检查：`tests/test_static_guard.py` 除了跑真实模块，还把真实模块
复制到临时目录后塞进一个 `side_door.py`（`httpx.post` + 硬编码端点 + 直接调
`.complete`），断言检查器报 `E110/E130/E140`；另有 `hollow_gateway` 断言 `E200/E210`。

## 测试与评测（AC-1 / AC-2 / AC-3）

```text
tests/test_redact_contacts.py    41 条虚构正例：手机/座机/邮箱/证件/银行卡，含全角、+86、分组写法、X 结尾
tests/test_roster_elision.py     12 行省略、10 行边界、9 行不省、表头不计、制表符/逗号、机构表不省
tests/test_preserve_institutions.py  政策文号、机构名、信用代码、公共热线原样保留
tests/test_static_guard.py       AC-4 正向 + 反向对照
tests/test_gateway.py            脱敏之后才传输、审计无原值、复扫命中即拒发、名单在请求内被省略
tests/test_cli.py                redact/scan 两条命令、退出码、报告无原值、示例文档端到端
tests/test_boundaries.py         只像证件/卡号的编号保留、幂等、偏移对齐、长文性能
```

评测脚本 `scripts/eval_redaction.py` 把每条 fixture 的期望值在原文中定位，与
`find_pii_spans()` 给出的 `(kind, start, end)` 逐条比对，输出逐样本表与每类召回/精确率。
当前结果：41/41 逐条精确、6/6 保留用例干净、四类召回与精确率均为 1.00。

## 目录

```text
src/intel_privacy/   detectors.py 规则与校验 / roster.py 名单识别 / redact.py 编排
                     gateway.py 统一入口 / audit.py 审计 / brief.py 消费者 / cli.py 命令
scripts/             check_model_entrypoints.py 静态检查 / eval_redaction.py 评测
tests/               150 项测试与虚构 fixtures
examples/            sample_notice.txt 虚构公示文档
docs/                eval_report.md 评测报告
```

## 已知限制

* 人名识别是姓氏表启发式，只服务于「这一行是不是名单」，不追求 NER 精度；不常见的姓氏
  会让某一行不算数据行，从而少算行数（不会把机构名单误省略）。
* 名单补齐依赖表格形状；纯散文里的姓名不省略，但其中的号码与证件仍会被遮罩。
* 座机规则要求 `0` 开头，境外号码不识别；本库只覆盖工单要求的四类标识符。
* 银行卡的裸数字判定依赖 Luhn 或相邻关键词，两者都不满足时选择保留，宁可少遮也不误遮业务编码。
