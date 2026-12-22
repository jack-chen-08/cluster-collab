# intel.summary.v1 · 附原文链接的 150 字情报摘要

> 会员空间平台「情报简报」模块的摘要提示词与调用层。输入一篇文章（标题、发布机构、
> 发布日期、带句子序号的脱敏正文），输出三段 JSON：`summary`（不超过 150 字）、
> `sentence_refs`（摘要每句对应的原文句子序号）、`applicable_to`（适用对象，不超过 60 字）。
> 原文链接由程序从 `source_url` 附加，模型不输出任何 URL。

## 一、依赖

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| Python | 3.11+（实测 3.11.9） | 运行时 |
| `jsonschema` | 4.26.0 | JSON Schema（Draft 2020-12）校验 |
| `pytest` | 8.4.2 | 单元测试 |

数据库、缓存、消息队列、任何外部模型服务都不是本单依赖：默认适配器是确定性离线
mock，不联网、无随机数、无时间依赖，同样输入永远得到同样输出。

```bash
python -m pip install -r requirements.txt
```

`requirements.txt` 只用 ASCII 字符书写：Windows 上 pip 读取需求文件时按系统 ANSI 代码页
解码，含中文注释会直接报 `UnicodeDecodeError`。README 与源码不受此限制。

## 二、快速运行

```bash
# 1) 对 20 篇虚构文章生成摘要（写入 out/summaries.json）
python cli.py summarize

# 2) 对已生成摘要复跑 JSON Schema 与全部业务规则（只读，不重新调用模型）
python cli.py check

# 3) 导出 L1 草稿复核队列（写入 out/review-queue.jsonl）
python cli.py queue

# 4) 20 篇摘要的可读表格（写入 docs/samples/20-summaries.md）
python tools/sample_report.py

# 5) 全量单元测试
python -m pytest -v

# 6) 一键复跑全部检查并刷新 docs/checks/ 下的日志与 ac-states.log
python tools/run_checks.py
```

预期输出：

```text
summaries=20 ok=20 needs_human=0 out=<仓库>/out/summaries.json
checked=20 schema_and_rules_pass=20 failures=0
queue=<仓库>/out/review-queue.jsonl total=20 l1_draft=20 needs_human=0
samples=20 out=docs\samples\20-summaries.md
54 passed
steps=8 failures=0
```

每个命令的退出码：`0` = 全部合格；`1` = 有不合格条目或检查失败。真实退出码记录在
`docs/checks/EXITCODES.log`。

## 三、目录结构

| 路径 | 内容 |
| --- | --- |
| `prompts/intel.summary.v1.txt` | 提示词正文：三段输入、三段输出、8 条硬性规则、3 条虚构 few-shot 示例 |
| `prompts/CHANGELOG.md` | 提示词版本变更约定 |
| `schemas/intel.summary.v1.schema.json` | 输出 JSON Schema（Draft 2020-12，`additionalProperties: false`） |
| `intel_summary/sanitize.py` | 统一脱敏入口：`source_url` 校验、联系方式兜底掩码、句子序号解析 |
| `intel_summary/service.py` | 主链路：脱敏 → 渲染 → 调用 → 解析 → 校验 → 重试 1 次 → `needs_human` |
| `intel_summary/validator.py` | 后置校验：Schema、字数、URL、联系方式、评价词、数字照抄、序号越界 |
| `intel_summary/rules.py` | 全部阈值与正则集中定义 |
| `intel_summary/schema.py` | Schema 加载与 jsonschema 校验入口（与仓库内 schema 文件互相校验） |
| `intel_summary/clients/` | 模型客户端：`base.py` 协议、`offline_mock.py` 默认离线适配器、`http_json.py` 真实对接点 |
| `intel_summary/review_queue.py` | L1 草稿复核队列状态机（不得直接对外发送） |
| `intel_summary/api.py` | 框架无关的 HTTP 处理层（状态码/错误码契约） |
| `data/articles.json` | 20 篇虚构文章 |
| `out/summaries.json` | 20 篇摘要的真实运行产物（随仓库提交） |
| `docs/samples/20-summaries.md` | 20 篇摘要的可读表格（字数由脚本现算） |
| `docs/checks/` | 真实执行日志与机读证据，含 `ac-states.log`，索引见该目录 README |
| `tools/` | 检查编排、禁词扫描、反向对照、AC 状态生成、样例表格渲染 |
| `tests/` | 54 个单元测试，按 AC 分文件 |

## 四、规则与实现位置

| 规则 | 实现位置 | 行为 |
| --- | --- | --- |
| 只写原文事实，不加评价、建议与推断 | `validator.py::_eval_words_in` | 评价词若不在被引用句子里出现即判 `evaluation_in_output`；照抄原文中的「报告建议……」不算违规 |
| 数字、金额、比例、日期照抄，不换算、不求和 | `validator.py` | 摘要中的每个数字都必须出现在所引用的原文句子里，否则判 `number_not_in_source`；程序不做任何算术 |
| 不写联系人与电话 | `validator.py`、`sanitize.py` | 联系类词、手机号、座机、邮箱、证件号一律判 `contact_in_output`；入口处先做兜底掩码 |
| 输出中出现 URL 即不合格 | `validator.py`、`service.py` | 字段值与模型原始文本都扫描；命中判 `url_in_output` |
| 链接由程序附加 | `service.py::SummaryService.summarize` | 结果里的 `source_url` 取自输入，提示词中不出现该链接 |
| 没有有效 `source_url` 不调用提示词 | `sanitize.py::validate_source_url` | 抛 `MissingSourceUrlError`，模型调用次数保持 0 |
| 超 150 字或引用不存在序号时重试 1 次 | `service.py`、`rules.py::MAX_RETRIES` | 首次不合格自动重试 1 次，仍不合格 `status=needs_human` |
| L1 草稿不得直接对外 | `review_queue.py` | 状态机只允许 `l1_draft → staff_reviewed → supervisor_approved`；`brief_ready()` 只返回已审批条目，直接跳到审批会被拒绝 |

## 五、四条验收标准的复跑方式

| AC | 复跑命令 | 期望 | 证据 |
| --- | --- | --- | --- |
| AC1 20 篇摘要 ≤150 字且过 Schema | `python cli.py summarize`、`python cli.py check`、`python -m pytest tests/test_ac1_batch.py -v` | 20/20 合格，4 个用例通过，退出码 0 | `docs/checks/summarize.log`、`docs/checks/check.log`、`docs/checks/pytest.log`、`docs/checks/ac-states.log` AC1 行 |
| AC2 含 URL 判不合格并重试 | `python -m pytest tests/test_ac2_url_retry.py -v` | 7 个用例全部通过，退出码 0 | `docs/checks/pytest.log`、`docs/checks/ac-states.log` AC2 行 |
| AC3 sentence_refs 序号全部存在 | `python cli.py check`、`python -m pytest tests/test_ac3_sentence_refs.py -v` | 20 篇全部落在范围内，越界被判并重试，5 个用例通过 | `docs/checks/check.log`、`docs/checks/ac-states.log` AC3 行 |
| AC4 无 source_url 直接报错且不请求模型 | `python -m pytest tests/test_ac4_source_url.py -v` | 抛 `MissingSourceUrlError` 且 `calls == 0`，9 个用例通过 | `docs/checks/pytest.log`、`docs/checks/ac-states.log` AC4 行 |

`docs/checks/ac-states.log` 为固定五列「AC编号|状态项|期望值|实测值|证据文件」，
共 20 行（AC1 4 行、AC2 6 行、AC3 3 行、AC4 4 行、REQ 3 行），全部期望值等于实测值，
由 `python tools/ac_states.py` 现场计算并自校验（不等则不写文件、退出码 1）。

## 六、反向对照

`python tools/reverse_controls.py` 会依次把实现改坏、跑对应单测（要求退出码非 0）、
逐字节还原（校验 sha256 一致），最后复跑全量用例：

| 场景 | 改坏内容 | 变红的用例 |
| --- | --- | --- |
| `M1-remove-url-check` | 去掉后置校验里的 URL 检查 | `test_url_in_summary_is_rejected_by_validator` |
| `M2-remove-retry` | 重试循环只跑一次 | `test_url_output_retry_recovers_when_second_attempt_clean` |
| `M3-allow-empty-source-url` | 缺链接条目用默认链接兜底并继续调用模型 | `test_invalid_source_url_raises_without_model_call`、`test_batch_skips_model_for_missing_source_url` |

实测结果：三处改坏全部被对应单测捕获（退出码 1），还原后 sha256 与改坏前一致，
全量用例复跑 `54 passed`、退出码 0。证据：`docs/checks/reverse-control.log`（人读）、
`docs/checks/reverse-control.json`（机读）。

## 七、真实模型对接点

调用层只依赖 `intel_summary/clients/base.py::ModelClient` 协议（`complete(prompt) -> str`）。
替换后端时改一行装配即可：

```python
from intel_summary.clients.http_json import HttpJsonClient
from intel_summary.service import SummaryService

client = HttpJsonClient(endpoint, model_name)   # 或 HttpJsonClient.from_env()
service = SummaryService(client)
```

`HttpJsonClient` 是 OpenAI 兼容的 chat completions 适配器，`temperature=0`。
启用前需设置三个环境变量（配置与密钥只从环境变量读取，仓库内无任何凭据）：

| 环境变量 | 含义 |
| --- | --- |
| `INTEL_SUMMARY_MODEL_ENDPOINT` | 企业网关上的 chat completions 地址 |
| `INTEL_SUMMARY_MODEL_NAME` | 模型名 |
| `INTEL_SUMMARY_MODEL_HEADERS` | 可选，网关约定的请求头，JSON 对象，只存在进程内存 |

上线前必须确认：网关在客户自有云账号内、不向境外发送数据；真实模型替换后重跑
`python tools/run_checks.py`——mock 下的确定性断言在真实模型下会失效，需按
`docs/checks/ac-states.log` 的五个状态项逐项人工复核一遍并留新的日志。

## 八、接入方式（本单不引入 FastAPI 依赖）

`intel_summary/api.py` 返回 `(状态码, JSON 体)` 元组，与框架无关。挂到 FastAPI 的写法：

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from intel_summary.api import handle_summarize_request
from intel_summary.clients import build_default_client
from intel_summary.service import SummaryService

app = FastAPI()
service = SummaryService(build_default_client())

@app.post("/api/intel/summary")
async def summarize(request: Request):
    code, body = handle_summarize_request(await request.json(), service)
    return JSONResponse(status_code=code, content=body)
```

状态码契约：`200` 合格进入 L1 草稿、`202` 转人工、`400` 缺 `source_url`（未调用模型）、
`422` 输入格式错误。

## 九、数据与保密

- `data/articles.json` 的 20 篇文章、五家虚构机构（星桥产业研究院、和衡商业观察、
  远澜会务研究院、青梧产业研究中心、云枢商务智库）、链接与数字全部虚构；链接域名
  使用保留域 `.example`，不对应任何真实站点。
- 提示词中的 3 条 few-shot 示例同样虚构，文中已注明。
- 仓库不含客户名称、真实企业名、手机号、邮箱、身份证号；`docs/checks/hygiene.log` 为
  禁词扫描实测结果（0 命中）。
- 不引入向境外发送数据的第三方 SDK：默认 mock 不联网；`HttpJsonClient` 使用标准库
  `urllib`，端点由部署方指定。

## 十、已知边界

1. 默认 mock 是抽取式规则实现，不是语言模型：它验证链路、校验器与重试逻辑，不代表
   真实模型的摘要质量。真实模型下的字数、事实性与数字照抄需要按第七条重新取数并留证。
2. 评价词与数字规则基于词表和字符串比对，是保守拦截：宁可多拦一次让人工看一眼，
   也不放过模型自行换算的数字。真实模型接入后可能需要在 `rules.py` 调整词表。
3. 复核队列是进程内状态机 + JSONL 落盘，没有数据库持久化；与 CRM/工作台的真实对接
   属于其他工单范围，本单只交付状态机与闸门。
4. `applicable_to` 由 mock 按标题关键词查表得出；真实模型下应由提示词自行判断。
5. 统一脱敏入口在本仓库内是「兜底掩码 + 格式校验」，上游正式的脱敏服务属其他工单，
   接入时把 `SanitizeGateway.prepare` 替换为上游返回值即可，其余链路不变。
