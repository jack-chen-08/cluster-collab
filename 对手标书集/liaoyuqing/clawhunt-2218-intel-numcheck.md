# clawhunt-2218-intel-numcheck

会员空间平台 · 摘要数字/日期/机构与原文对齐校验及核对项生成（工单 2218，S5-INTEL-021）。

- 仓库：https://github.com/liaoyuqing/clawhunt-2218-intel-numcheck
- 交付快照：首次交付提交 `2038b1065ade`；修订基线 `9bac56f697e9`；当前 HEAD 的短 sha 见平台交付正文（提交无法包含自身 sha，故本行记录父提交）
- 运行形态：纯函数抽取与对齐 + SQLAlchemy 2 写库函数 + Alembic 迁移；默认离线 SQLite，另支持 PostgreSQL 16。
- 数据：全部为虚构示例，不含任何客户真实名称或个人信息。

## 1. 功能范围

`build_check_items(item)` 从情报条目的摘要、适用对象、关键条件、截止日期四个字段中抽取：

1. 数字与数量（含万/亿乘数、千分位、中文数字）；
2. 百分比（`30%`、`百分之三十`、`12.5%`、`百分之十二点五`）；
3. 金额（`￥1,200`、`RMB1200`、`1.2万元`、`3亿元`、`人民币壹仟贰佰元`），统一换算为分；
4. 日期（`2026年11月3日`、`2026-11-03`、`2026/11/3`、`2026.11.3`、`26年11月3日`、`二〇二六年十一月三日`）；
5. 发布机构名称（标签、强后缀、带发布语境的弱后缀）。

每个抽取项归一化后在原文 `source_text` 的句子中定位，生成一条核对项：`highlighted_text` 为原文中的高亮片段，`source_sentence_idx` 为原句序号，`source_sentence` 为原句。

结果状态：

| 状态 | 含义 | 产生条件 |
|---|---|---|
| `pending` | 待人工核对 | 归一化值在原文中找到 |
| `wrong` | 与原文不一致 | 归一化值在原文中找不到，备注固定为“原文未找到” |
| `correct` | 人工确认一致 | 核对人调用 `set_check_result` 写入 |

`submission_gate` 在存在 `wrong` 时返回 `allowed=False` 并给出阻塞项的 `check_key`；`pending` 不阻塞但会计数提示。把摘要修正为原文可定位的值后重建，旧 `wrong` 项软删除，新项重新进入 `pending`；仅原句措辞变化而值未变时，已核对结果按 `check_key` 保留。

## 2. 依赖

- Python 3.11+
- SQLAlchemy 2.0（`>=2.0,<2.1`）
- Alembic 1.13+
- psycopg 3（仅 PostgreSQL 连接需要）
- pytest 8（开发与测试）

不引入任何向境外发送数据的第三方 SDK；运行期没有网络调用。

## 3. 安装与运行

```bash
python -m venv .venv
. .venv/bin/activate
pip install -e ".[dev]"
python examples/demo.py
```

Windows PowerShell 激活命令为 `.venv\Scripts\Activate.ps1`。`examples/demo.py` 使用内存 SQLite，输出 6 条核对项与 `gate` 结果。

## 4. 测试

离线默认套件（SQLite 内存库，1 条 PostgreSQL 用例自动跳过）：

```bash
python -m pytest
```

实测结果：`110 passed, 1 skipped`，完整输出见 `docs/checks/pytest.txt`。

构造用例单独运行：

```bash
python -m pytest tests/test_cases.py -v
python scripts/rule_coverage.py
python scripts/case_matrix.py
```

40 组构造用例的逐条结果见 `docs/checks/cases.txt` 与 `docs/checks/case-matrix.md`；14 行归一化规则覆盖见 `docs/checks/rule-coverage.txt`。

### PostgreSQL 16 跑法

`DATABASE_URL` 只从环境变量读取，仓库与命令示例中不写任何口令：

```bash
pip install "psycopg[binary]>=3.1"
$env:DATABASE_URL = "postgresql+psycopg://<用户>:<口令>@<pg-host>:<端口>/<数据库>"
alembic upgrade head
alembic downgrade base
```

已有 PostgreSQL 16 实例时，用自建 SSH 隧道或内网地址均可；`tests/test_pg16.py` 通过 `INTEL_PG_URL` 环境变量启用：

```bash
$env:INTEL_PG_URL = $env:DATABASE_URL
python -m pytest tests/test_pg16.py -v
python scripts/pg16_verify.py
```

`scripts/pg16_verify.py` 会创建独立 schema、执行 Alembic `0001`、写入示例核对项、校验 `wrong` 与门禁，再执行降级并删除 schema。

## 5. 目录结构

```text
.
├── alembic/                     # 迁移环境与 0001_create_intel_check_items
├── alembic.ini
├── docs/checks/                 # 实跑证据：pytest、用例矩阵、规则覆盖、PG16
├── examples/demo.py             # 内存 SQLite 演示
├── pyproject.toml               # 依赖、pytest pythonpath
├── scripts/                     # 规则覆盖、用例矩阵、PG16 验证
├── src/intel_check/
│   ├── normalize.py             # 归一化规则与规则表
│   ├── extract.py               # 四类实体抽取、分句、原文匹配
│   ├── build.py                 # build_check_items / check_key
│   ├── models.py                # intel_check_items SQLAlchemy 2 模型
│   ├── persist.py               # 重建保留、结果回写、提交门禁
│   └── db.py                    # 引擎与会话工厂
└── tests/                       # 构造用例、规则、抽取、持久化、迁移、PG16
```

## 6. 归一化规则表

| 规则 | 名称 | 等价示例 |
|---|---|---|
| R01 | 全角转半角 | `２０２６年１１月３日` = `2026年11月3日`；`３０％` = `30%` |
| R02 | 中文数字转阿拉伯数字 | `三十` = `30`；`壹仟贰佰` = `1200` |
| R03 | 口语省略与零位 | `一千五` = `1500`；`两千三` = `2300`；`一百零五` = `105` |
| R04 | 中文数字逐位年份 | `二〇二六` = `2026`（逐位拼接） |
| R05 | 百分比中文写法 | `百分之三十` = `30%`；`百分之十二点五` = `12.5%` |
| R06 | 百分比数字写法 | `30%` = `30.0%`；数字与 `%` 间允许空白 |
| R07 | 日期分隔符等价 | `2026年11月3日` = `2026-11-03` = `2026/11/3` = `2026.11.3` |
| R08 | 日期两位年份展开 | `26年11月3日` = `2026-11-03`；`00-68` 补 `20`，`69-99` 补 `19` |
| R09 | 金额千分位与货币前缀 | `￥1,200` = `1200元` = `RMB1200`，统一按分存储 |
| R10 | 金额万/亿单位 | `1.2万元` = `12000元`；`3亿元` = `300000000元` |
| R11 | 金额中文大写 | `人民币壹仟贰佰元` = `1200元` |
| R12 | 机构名称规范化 | 全角/半角括号、空格、引号、大小写差异视为同一机构 |
| R13 | 空白折叠 | `1.2  万元` = `1.2万元` |
| R14 | 中文小数 | `十二点五` = `12.5`（点后逐位读） |

规则表定义在 `src/intel_check/normalize.py` 的 `RULE_TABLE`，配套 `RULE_EXAMPLES` 由 `tests/test_rules.py` 与 `scripts/rule_coverage.py` 共用。

## 7. 数据模型与重建语义

`intel_check_items` 含统一业务字段 `id/org_id/site_id/created_at/created_by/updated_at/deleted_at`，业务字段 `item_id/field/kind/canonical/display/highlighted_text/source_sentence_idx/source_sentence/occurrence/result/note/check_key/checked_by/checked_at`。

约束：`result in ('pending','correct','wrong')`、`kind in ('number','percent','money','date','agency')`、`field in ('summary','audience','conditions','deadline')`、`wrong` 必须有 `note`；`(org_id,site_id,item_id,check_key)` 唯一。

`check_key = sha256(item_id|field|kind|canonical|occurrence)`，取十六进制前 40 位。key 只由归一化后的“内容”决定，不含原文句子；重建时：

- 已人工核对（`correct`，或 `wrong` 且 `checked_by` 非空）的项按 `check_key` 保留原结果、核对人与核对时间；
- 原句、句序号或高亮片段变化只更新展示字段与 `updated_at`，不改变 key；
- 只有 `canonical`（或 kind/field/occurrence）变化才产生新 key，新项重新进入 `pending`/`wrong`；
- 预置的 `wrong`（`原文未找到`、尚未人工核对）在原文补齐后会重新计算并回到 `pending`，解除门禁；
- 不再出现的旧项写 `deleted_at` 软删除，不物理删除。

同一字段内相同值的多次出现按 `occurrence` 从 1 递增，各自生成一条核对项。

## 8. 与相邻工单的 mock 对接点

本仓库不直接连接会员空间业务库，也不发起外部请求，边界如下：

| 相邻能力 | 对接方式 | 本仓库行为 |
|---|---|---|
| 情报摘要生成工单 | 以 JSON 传入 `item_id/source_text/summary/audience/key_conditions/deadline/org_id/site_id` | `IntelBriefItem.from_mapping` 接收，缺省字段按空串处理 |
| 会员空间/站点 | 调用方传入 `org_id/site_id` UUID | 只做租户隔离与联合唯一约束，不查询租户表 |
| 原文服务 | 调用方把原文放入 `source_text` | 只做本地分句与字符串匹配，无网络调用 |
| 审批/提交工单 | 调用 `submission_gate(org_id, site_id, item_id)` | 有 `wrong` 即拒绝，`pending` 计数提示 |
| 人工核对界面 | `set_check_result(..., checked_by)` | 写 `correct/wrong`、核对人与时间 |
| 通知/消息工单 | 不集成 | 事件由调用方在门禁通过后自行投递 |

## 9. 证据清单（实跑输出）

- `docs/checks/pytest.txt`：离线全套 `110 passed, 1 skipped`；
- `docs/checks/cases.txt`：40 组构造用例 + 数量断言，`41 passed`；
- `docs/checks/test_persist.txt`：重建保留/自动纠错回归，`12 passed`（含句子改写保 key、原文补齐自动转 pending）；
- `docs/checks/case-matrix.md`：40 组用例 / 43 条核对项逐条矩阵；
- `docs/checks/rules.txt` 与 `docs/checks/rule-coverage.txt`：14 行规则全覆盖，`RESULT: OK (14/14 rules covered)`；
- `docs/checks/demo.txt`：内存 SQLite 演示输出与 `gate`；
- `docs/checks/pg16.txt`：PostgreSQL 16.16 + pgvector 0.8.7 上执行 Alembic `0001`、写入 3 条核对项（2 pending + 1 wrong）、门禁 `allowed=False`；
- `docs/checks/pg16_pytest.txt`：`tests/test_pg16.py` 在 PG16 上 `1 passed`；
- `docs/checks/anonymity.txt`：不带凭据实测 codeload tar.gz、raw README、raw 源码均 HTTP 200。

## 10. 已知限制

1. 抽取规则面向会员空间情报摘要的中文写法，未覆盖自由文本中的全部命名实体；机构名依赖标签、强后缀或发布语境，单独出现的通用词不会生成核对项。
2. 原文匹配按“同类型 + 同归一化值”进行，不做语义等价改写（例如“同比”与“环比”不会被视为相同）。
3. 原文匹配是“同类型 + 同归一化值”的字符串级匹配，不做语义改写（“同比/环比”不互通）；原句措辞变化只刷新 `source_sentence`/`highlighted_text` 与 `updated_at`，不改变已核对结果，展示层需提示原句已变化。
4. 日期只接受带年份的完整日期；月份/季度等区间表达不在本单范围。
5. PostgreSQL 用例需要外部实例与 `INTEL_PG_URL`，离线套件默认跳过。

## 11. 许可

交付演示代码，仅供本工单验收与复核使用。