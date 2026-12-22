# 会员空间平台 · 互动类型与沟通渠道字典（工单 S1-DD-028）

本仓库交付三样东西：**互动类型字典**、**沟通渠道字典**、**有效互动口径说明**，
并附一个可运行的只读字典服务、单文件下游客户端、判定引擎与数据契约，供互动记录与会员健康分计算使用。

## 1. 交付物一览

| 交付物 | 位置 | 规模 |
| --- | --- | --- |
| 互动类型字典 | `docs/interaction-type-dictionary.md` | 10 个互动类型，每条含编码、名称、是否计入有效互动、权重、记录来源、计入条件、说明 |
| 沟通渠道字典 | `docs/channel-dictionary.md` | 8 个沟通渠道（需求点名 7 种 + 视频会议），每条含编码、名称、是否计入有效互动、权重、渠道分组、说明 |
| 有效互动口径说明 | `docs/effective-interaction-policy.md` | 一段话口径（424 字符，单段）+ 9 条规则 + 4 个虚构判定例子 |
| 唯一数据源 | `src/interaction_dict/data/*.json` | 三份 JSON 是唯一真相，Markdown 文档与 HTTP 接口都由它生成 |
| 只读字典服务 | `src/interaction_dict/api.py` | FastAPI，14 个端点：字典查询、口径查询、单条判定、批量计分、编码校验、服务卡 |
| 下游客户端 | `src/interaction_dict/client.py` | 单文件、纯标准库，其他工单直接拷走即可调用 |
| 数据契约 | `src/interaction_dict/db/` + `alembic/` | SQLAlchemy 2 表结构 + Alembic 迁移（默认不连库） |

## 2. 依赖与运行环境

- Python 3.11+（实测 3.11.16）
- 运行时依赖：fastapi、uvicorn、pydantic 2、sqlalchemy 2、alembic
- 测试依赖：pytest、httpx
- **不连数据库、不连 Redis、不引入任何境外第三方 SDK**（本单【依赖】为「无」）
- 配置与密钥只从环境变量读取（`src/interaction_dict/settings.py`），仓库内无任何口令

装依赖（`requirements.txt` 只列 PyPI 公开包，无内网源、无私有包）：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## 3. 运行方法

起服务（默认不依赖数据库与缓存）：

```powershell
$env:PYTHONPATH = "src"
.\.venv\Scripts\python.exe -m uvicorn interaction_dict.api:app --host 127.0.0.1 --port 8099   # 默认只绑回环；跨机验收由客户在内网按需绑定
```

预期输出（实测，见 `evidence/api-smoke.log` 末尾）：

```text
INFO:     Started server process [....]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8099 (Press CTRL+C to quit)
```

命令行工具：

```powershell
$env:PYTHONPATH = "src"
.\.venv\Scripts\python.exe -m interaction_dict.cli docs --target docs   # 由 JSON 重新生成三份文档
.\.venv\Scripts\python.exe -m interaction_dict.cli check                 # 硬约束自检
.\.venv\Scripts\python.exe -m interaction_dict.cli examples              # 回放 4 个口径判定例子
.\.venv\Scripts\python.exe -m interaction_dict.cli summary               # 打印字典摘要 JSON
.\.venv\Scripts\python.exe scripts\export_examples.py                    # 导出 examples.json 给前端
.\.venv\Scripts\python.exe scripts\api_smoke.py                          # 起服务做真实 HTTP 冒烟并写证据
```

### 3.1 部署与访问边界

- 交付形态是代码库（库 + CLI + 可选只读服务），不是常驻公网服务，无对外域名、账号体系或计费入口。
- `--host` 只绑内网地址或回环（示例 `127.0.0.1`）；跨机验收时由客户在内网按需绑定，不默认监听公网。
- 演示接口**无鉴权**，仅供内部验收与对接联调；生产接入由 S2-IAM 网关统一做身份认证、租户隔离与限流。本实现只提供只读查询与无状态判定，不落库、不留存调用方数据。
## 4. 测试方法与逐条预期输出

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

预期输出（实测，共 57 条用例，退出码 0）：

```text
.........................................................                [100%]
57 passed
```

| 测试文件 | 覆盖内容 | 条数 |
| --- | --- | --- |
| `tests/test_dictionary.py` | 字典硬约束：每条都有 counts_as_effective 与 weight；渠道 ≥ 7；需求的 7 个渠道齐备且权重符合建议初值；缺字段必失败（反向对照） | 11 |
| `tests/test_policy.py` | 口径：一段话 + ≥2 例子；4 个例子回放一致；R1–R5 各闸门；渠道不改有效性（反向对照） | 13 |
| `tests/test_api.py` | HTTP 端点状态码与返回体；服务卡；编码校验；权重定点字符串；单文件客户端；举例导出同步 | 17 |
| `tests/test_docs_and_cli.py` | 文档与数据同源（磁盘 docs/ 必须等于重新生成的文本）；五要素齐备；口径单段；CLI check/examples/summary | 10 |
| `tests/test_db_contract.py` | 数据契约：统一字段 id/org_id/site_id/created_at/created_by/updated_at/deleted_at 齐备；品牌词合规 | 6 |

单条用例示例：

```powershell
.\.venv\Scripts\python.exe -m pytest tests/test_docs_and_cli.py::test_generated_docs_on_disk_match_current_data -q
```

预期：`1 passed`。该用例保证「有人改了 JSON 忘了重跑 docs」会直接红掉。

## 5. 验收标准逐条对照

| 验收标准 | 落点 | 证据 |
| --- | --- | --- |
| 1. 每个互动类型都写明是否计入有效互动与权重 | `counts_as_effective` 与 `weight` 是 pydantic 必填字段，缺一即校验失败；文档每行都渲染这两列 | `docs/interaction-type-dictionary.md`；`tests/test_dictionary.py::test_missing_effective_flag_is_rejected_by_schema` |
| 2. 渠道不少于 7 种 | 渠道 8 条，含面谈、电话、企业微信、个人微信、邮件、小程序消息、活动现场 | `docs/channel-dictionary.md`；`tests/test_dictionary.py::test_channel_dictionary_contains_required_channel_names` |
| 3. 有效互动口径用一段话写清楚，并附 2 个虚构判定例子 | `effective_policy.json` 的 `statement` 是单段文字，`examples` 有 4 个虚构例子，引擎回放全部一致 | `docs/effective-interaction-policy.md`；`evidence/ac-checks.log` |

## 6. 接口清单

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/healthz` | 健康检查（返回当前字典条目数） |
| GET | `/api/v1/meta/services` | 蓝图服务卡：消费者、能力清单、命名规则 |
| GET | `/api/v1/dictionaries/summary` | 两张字典的条目数、计入有效互动数、权重区间 |
| GET | `/api/v1/dictionaries/{interaction_type\|channel}` | 整张字典 |
| GET | `/api/v1/dictionaries/interaction_type/{code}` | 单个互动类型 |
| GET | `/api/v1/dictionaries/channel/{code}` | 单个沟通渠道 |
| GET | `/api/v1/policies/effective-interaction` | 口径段落 + 规则 + 虚构例子 |
| POST | `/api/v1/interactions/judge` | 单条互动是否计入有效互动 |
| POST | `/api/v1/interactions/score` | 批量互动健康分基础指标 |
| POST | `/api/v1/interactions/validate-codes` | 批量校验编码是否存在（防脏数据入库） |
| GET | `/api/v1/interactions/sample-records` | 桩数据源的虚构记录样例 |

权重一律以两位小数的字符串返回（`"3.00"`、`"2.50"`），避免前端拿到浮点表示。

## 7. 对接点（依赖其他工单的桩）

本单【依赖】为「无」，全用桩/mock：

| 桩 | 位置 | 谁来接 | 怎么接 |
| --- | --- | --- | --- |
| 互动记录读取 | `src/interaction_dict/repository.py` 的 `InteractionRepository` 协议 | 会员数据中台与 CRM、招商业务员工作台 | 实现同一协议后替换 `interaction_repository()` 返回值 |
| 字典落库 | `src/interaction_dict/db/models.py` + `alembic/versions/0001_dictionary_tables.py` | 数据中台落库工单 | 设置 `INTERACTION_DICT_DATABASE_URL` 后 `alembic upgrade head` |
| 健康分公式 | `src/interaction_dict/engine.py` 的 `score_interactions` | 管理驾驶舱 | 在其输出上叠加驾驶舱评分公式 |
| 前端渲染 | `src/interaction_dict/data/examples.json`、`client.py` | 微信小程序会员端、工作台前端 | 拷 `client.py` 或直接请求接口 |

迁移命令（本单不执行，仅说明）：

```powershell
$env:INTERACTION_DICT_DATABASE_URL = "<由调用方提供的 PostgreSQL 16 连接串>"
.\.venv\Scripts\python.exe -m alembic upgrade head
```

## 8. 数据与保密

- 全部样例与判定例子均为虚构数据（「云启智能」「星河智造」「禾川新材料」「北辰装备」「拓远科技」均为虚构企业），不含真实个人信息或企业信息。
- 交付物不出现客户名称；仓库内无任何密钥、口令、连接串。

## 9. 目录结构

```text
src/interaction_dict/
  api.py            只读 FastAPI 服务（14 个端点）
  client.py         单文件标准库客户端（下游直接拷走）
  cli.py            命令行入口（docs/check/examples/summary）
  docs.py           由 JSON 生成 Markdown 交付文档
  engine.py         有效互动判定 + 批量计分
  evidence.py       生成 evidence/ac-checks.log 与 ac-checks.json
  formats.py        权重定点格式化
  loader.py         唯一数据源装载与校验
  models.py         pydantic 模型（counts_as_effective/weight 必填）
  repository.py     互动记录读取桩（对接点）
  settings.py       只从环境变量读配置
  data/             三份 JSON 唯一数据源 + examples.json
  db/               SQLAlchemy 2 数据契约
  alembic/          迁移脚本与环境
scripts/            api_smoke.py（HTTP 冒烟）、export_examples.py（例子导出）
tests/              57 条 pytest 用例
docs/               生成的三份交付文档
evidence/           真实运行日志与机器可读证据
```

## 10. 交付自检（本机实跑记录）

```text
[1] .venv\Scripts\python.exe -m pip install -r requirements.txt
    -> 全部依赖均从 PyPI 公开包安装（无内网源、无私有包）
[2] .venv\Scripts\python.exe -m pytest -q
    57 passed in 1.24s   (exit 0)
[3] .venv\Scripts\python.exe -m interaction_dict.cli check
    互动类型 10 条；沟通渠道 8 条；口径规则 9 条；判定例子 4 个 / 全部硬约束通过   (exit 0)
[4] .venv\Scripts\python.exe -m interaction_dict.cli examples
    4 个 [OK]，不一致 0 个   (exit 0)
```

`docs/` 下三份文档由 JSON 数据源生成；用例 `test_generated_docs_on_disk_match_current_data` 断言
磁盘文档与重新生成的文本逐字节相等，改数据忘了重新生成会直接红掉。

