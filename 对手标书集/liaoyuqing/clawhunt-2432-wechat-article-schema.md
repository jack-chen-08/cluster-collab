# 公众号推文输出 Schema（会员空间平台 · 运营辅助）

工单 S5-OPS-017：为「公众号推文」这一 AI 辅助能力定义模型输出结构，并登记到模型网关的 Schema 注册表。
交付物：draft 2020-12 Schema、字段说明表、5 份合法 + 5 份非法虚构样例、校验测试、网关注册脚本（接口桩）。

## 1. 目录

| 路径 | 内容 |
| --- | --- |
| `schemas/ops/wechat_article.v1.json` | 主交付物：draft 2020-12 Schema |
| `schemas/ops/wechat_article.v1.fields.md` | 字段说明表、长度口径、与后置检查器的分工 |
| `fixtures/ops/wechat/valid-1..5.json` | 5 份合法虚构样例 |
| `fixtures/ops/wechat/invalid-1..5.json` | 5 份非法虚构样例，每份只违反一条约束 |
| `tests/test_wechat_schema.py` | 校验测试（pytest + jsonschema `Draft202012Validator`） |
| `tools/ops/register_schema.mjs` | 把 Schema 登记到网关注册表，支持回读比对 |
| `tools/ops/gateway_stub.mjs` | 网关注册表接口桩（依赖工单 S5-GW，可替换为真实调用） |
| `tools/ops/validate_samples.mjs` | Node 侧独立实现的等价校验，交叉验证十份样例 |
| `tools/ops/length_report.py` | 输出每份样例的字段字符数与全文字数 |
| `tools/ops/ac_report.py` | 生成逐条验收标准的机器可读实测日志 |
| `tools/ops/hygiene_scan.py` | 交付前卫生扫描（密钥、本机地址、遗留标记词） |
| `evidence/` | 真实运行日志（含退出码） |

## 2. 依赖与安装

- Python 3.11+（实测 3.11.16）；两个依赖：`jsonschema==4.26.0`、`pytest==8.4.2`。
- Node 20+（实测 v26.13.1）；注册脚本与交叉校验脚本只用 Node 内置模块，**无需 npm 安装**。
- 不连数据库、不连缓存、不访问外部网络；样例数据全部虚构，不含任何真实企业或个人信息。

```
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
```

类 Unix 环境把第二行换成 `.venv/bin/pip install -r requirements.txt`。
已装好这两个包的环境可直接用系统 `python`，无需虚拟环境。

## 3. 逐条运行与预期输出

### 3.1 全量测试

```
.venv\Scripts\python.exe -m pytest -q --no-header -p no:cacheprovider
```

预期：`37 passed`，退出码 0。真实输出见 `evidence/pytest-q.log`；
逐条用例名见 `evidence/pytest-v.log`。

### 3.2 AC1 —— titles 正好 3 项

```
.venv\Scripts\python.exe -m pytest -q --no-header -p no:cacheprovider -k titles_exactly_three
```

预期：`2 passed, 35 deselected`，退出码 0。
两条分别断言唯一错误的字段路径是 `titles`、触发关键字是 `minItems` / `maxItems`，并断言 3 项样例通过。
反向对照 `test_titles_upper_bound_is_effective` 把 `maxItems` 去掉后 4 项会被放行，证明这条红是上界约束挣来的。

### 3.3 AC2 —— link_placeholder 常量

```
.venv\Scripts\python.exe -m pytest -q --no-header -p no:cacheprovider -k link_placeholder_const
```

预期：`4 passed, 33 deselected`，退出码 0。四种错值（`{{link}}`、`{{signup_url}}`、空串、大小写变体 `{{Signup_Link}}`）全部失败，
失败路径均为 `signup_block.link_placeholder`，关键字 `const`；正确记号 `{{signup_link}}` 通过。

### 3.4 AC3 —— 十份样例

```
.venv\Scripts\python.exe -m pytest -q --no-header -p no:cacheprovider -k "valid_samples or invalid_samples or samples"
node tools/ops/validate_samples.mjs
```

预期：pytest `11 passed, 26 deselected`；Node 侧十行结论后输出 `MATCH_EXPECTATION=true`，退出码 0。
五份非法样例的失败路径固定为：

| 样例 | 违反的约束 | 失败路径 | 关键字 |
| --- | --- | --- | --- |
| `invalid-1` | titles 只有 2 项 | `titles` | `minItems` |
| `invalid-2` | titles 有 4 项 | `titles` | `maxItems` |
| `invalid-3` | 报名记号写成 `{{link}}` | `signup_block.link_placeholder` | `const` |
| `invalid-4` | kind 写成 `registration` | `sections[2].kind` | `enum` |
| `invalid-5` | 小节正文 1501 字 | `sections[1].body` | `maxLength` |

每份非法样例都断言**只触发一条**约束，避免「因别的原因失败」掩盖真实问题；
`test_fixture_counts_and_isolation` 再把受测字段还原成合法值，断言样例转为通过。
真实输出见 `evidence/node-validate-samples.log`。

### 3.5 AC4 —— draft 2020-12 元模式校验

```
.venv\Scripts\python.exe -m pytest -q --no-header -p no:cacheprovider -k test_meta_schema
```

预期：`1 passed, 36 deselected`，退出码 0。用例调用 `Draft202012Validator.check_schema`（不抛异常即通过），
并断言 `$schema` 等于 `https://json-schema.org/draft/2020-12/schema`。

### 3.6 网关注册（接口桩）

```
node tools/ops/register_schema.mjs --schema schemas/ops/wechat_article.v1.json --readback
```

预期：一行 JSON，`"status":200`、`"feature_code":"ops.wechat"`、`"version":"ops.wechat.v1"`、
`"readback_status":200`、`"readback_match":true`，退出码 0。真实输出见 `evidence/gateway-register.log`。
注册结果落在 `.cache/gateway-registry.json`（已忽略，不入库）。

### 3.7 长度与验收汇总

```
python tools/ops/length_report.py
python tools/ops/ac_report.py
```

预期：长度表十行，`valid-2` 一行显示 `64/11/12`、`120`、`300`、`20`、`1500`、`200`，全部在上限内；
验收汇总输出 23 行状态与 `ROWS=23 MISMATCH=0`，退出码 0。
证据：`evidence/length-report.tsv.log`、`evidence/ac-states.log`。

## 4. 约束清单

| 字段 | 约束 |
| --- | --- |
| `titles` | 正好 3 项，每项 ≤64 字 |
| `summary` | ≤120 字 |
| `lead` | ≤300 字 |
| `sections` | 3–8 项；`heading` ≤20 字、`kind` 六值枚举、`body` ≤1500 字 |
| `signup_block` | `text` ≤200 字；`link_placeholder` 用 `const` 固定为 `{{signup_link}}`；`fee_text` 可选，≤120 字 |
| `cover_image_brief` | ≤200 字 |
| `lint_issues` | 顶层可选，元素 `{code, message}`，系统写入、模型不输出 |
| 所有对象 | `additionalProperties: false`（顶层、section、signup_block、lint_issues 元素） |

长度一律按字符计，不是字节。另加 `minLength: 1` 拒绝空标题与空正文（工单只规定上限，这是补充的非空约束）。

## 5. 与后置检查器的分工

**全文总字数上限 5000 字不在 Schema 内实现**：跨字段求和无法用 JSON Schema 表达，工单也明确要求不重复实现。
该上限、费用文案与运营配置逐字一致、敏感词与真实信息识别，全部由后置检查器负责，字段说明表第六节写明。
`test_total_length_cap_not_in_schema` 构造八小节各 1500 字的内容，断言它仍通过 Schema——这是预期分工，不是漏洞。

## 6. 业务红线

- Schema 校验通过的内容**只进入人工复核队列**，不得直接对外发送。
- **AI 不计算金额**：费用只能由报名区块的 `fee_text` 原样引用运营配置；
  费用字段写到顶层或 section 会被封闭性拒绝（`test_fee_text_only_in_signup_block`）。
- 报名地址由渲染层按固定记号替换，Schema 只保证记号写法正确。

## 7. 对接点（依赖工单 S5-GW）

模型网关尚未就位，注册表用接口桩 `tools/ops/gateway_stub.mjs`：
导出 `putSchema({featureCode, version, schema})` 与 `getSchema({featureCode, version})`，
返回 `{status, feature_code, version, digest}`。真实网关到位后只替换这两个函数的实现，
`register_schema.mjs` 与测试 `test_gateway_registration_stub` 无需改动。
桩在登记前做准入检查：非 draft 2020-12、顶层非对象、顶层未封闭、缺 `required` 一律返回 422。

### 3.8 卫生扫描

```
python tools/ops/hygiene_scan.py
```

预期：`findings=0`，退出码 0。扫描器排除依赖与缓存目录，允许工单写死的字段名 `link_placeholder`，
其余同类标记词、平台密钥、鉴权头、本机地址、裸 IP、长十六进制串一律报出。
真实输出见 `evidence/hygiene-scan.log`。

## 8. 证据文件

| 文件 | 内容 |
| --- | --- |
| `evidence/pytest-q.log` | `python -m pytest -q` 真实输出与退出码 |
| `evidence/pytest-v.log` | 37 条用例逐条 PASSED |
| `evidence/pytest-ac-subsets.log` | 四条 AC 各自的 `-k` 子集运行输出与退出码 |
| `evidence/node-validate-samples.log` | Node 侧十份样例结论 |
| `evidence/gateway-register.log` | 注册返回与回读内容 |
| `evidence/length-report.tsv.log` | 字段字符数与全文字数 |
| `evidence/ac-states.log` | AC × 期望值 × 实测值 × 证据路径 |
| `evidence/env-versions.log` | Python / jsonschema / pytest / Node 版本 |
| `evidence/hygiene-scan.log` | 卫生扫描结论 |

所有样例为虚构内容，用于结构校验，不代表任何真实活动、企业或个人。