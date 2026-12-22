# 跳过原因编码表与历史文本关键词归一化（工单 3066）

会员空间平台的历史跳过记录长期以自由文本保存，无法直接统计。本仓库交付：

- **编码表** `sop_skip_reason`：12 个编码、4 个类别，含 Alembic 结构与种子迁移；
- **关键词规则** `rules/skip_reason_rules.yaml`：11 条正则规则 + 1 个兜底编码；
- **归一化脚本** `scripts/normalize_skip_reasons.py`：输入两列 CSV，输出四列 CSV；
- **300 条虚构文本语料** `data/sample_skip_reasons.csv` 与命中率报告；
- **逐条可判定的校验脚本** `tools/check_ac1.py`、`check_ac2.py`、`check_ac3.py`，证据输出到 `docs/checks/`。

## 环境

- Python 3.11+（开发与验证使用 3.11.9）
- PostgreSQL 16 用于验收迁移；本地无数据库时默认回落 SQLite，便于离线复现
- 依赖见 `requirements.txt`（SQLAlchemy 2、Alembic、PyYAML、psycopg、pytest）

```bash
python -m pip install -r requirements.txt
```

## 一键复现

```bash
# 依次执行 AC1/AC2/AC3 校验与全量单元测试，日志写入 docs/checks/
python tools/check_all.py

# 或者只跑测试
python -m pytest -q
```

`check_all.py` 的退出码为 0 表示四项全部通过；`docs/checks/` 下每次运行都会重写 `ac1.log`、`ac2.log`、`ac3.log`、`pytest.log`、`check_all.log`。

## 单独运行

```bash
# 生成 300 条虚构语料（固定随机种子，输出可重复）
python tools/make_corpus.py --out data/sample_skip_reasons.csv --verify

# 归一化，默认读写仓库内相对路径
python scripts/normalize_skip_reasons.py

# 指定输入输出
python scripts/normalize_skip_reasons.py \
  --input data/sample_skip_reasons.csv \
  --rules rules/skip_reason_rules.yaml \
  --output out/normalized_skip_reasons.csv
```

CLI 的默认路径是相对仓库根目录解析的，因此在任意目录下用绝对路径调用脚本也不会把本机路径写进日志。

## 数据库迁移

SQLite（默认，无需外部服务）：

```bash
python -m alembic upgrade head
python tools/db_smoke.py
```

PostgreSQL 16（验收环境）：

```bash
# Windows PowerShell
$env:DATABASE_URL="postgresql+psycopg://user:secret@db-host:5432/dbname"
python -m alembic upgrade head
python tools/db_smoke.py
```

```bash
# bash
export DATABASE_URL="postgresql+psycopg://user:secret@db-host:5432/dbname"
python -m alembic upgrade head
python tools/db_smoke.py
```

连接串只从 `DATABASE_URL` 读取，仓库内不含任何真实地址或口令。`db_smoke.py` 会打印方言、驱动、行数、编码数、类别数以及唯一约束和 CHECK 约束清单，最后一行 `SMOKE RESULT=PASS`。

## 表结构

| 列 | 类型 | 说明 |
| --- | --- | --- |
| `id` | UUID 主键 | 统一主键；种子用固定命名空间派生，迁移可重复执行 |
| `org_id` | UUID 可空 | 预留租户维度；当前编码表为全局参考数据 |
| `site_id` | UUID 可空 | 预留站点维度 |
| `code` | 字符串(64) 非空 | 编码，小写下划线；全局唯一 |
| `label` | 字符串(128) 非空 | 展示名称 |
| `category` | 字符串(32) 非空 | 四类之一：`condition_unmet` / `resource_shortage` / `process_issue` / `other` |
| `is_active` | 布尔 非空 | 是否启用，默认真 |
| `sort_order` | 整数 非空 | 展示排序，`>= 0` |
| `created_at` / `updated_at` | 时间戳 非空 | 统一审计列，服务端默认当前时间 |
| `created_by` | 字符串(64) 可空 | 统一审计列，记录创建者标识 |
| `deleted_at` | 时间戳 可空 | 软删除标记 |

约束：`uq_sop_skip_reason_code`（唯一）、`ck_sop_skip_reason_category`（四值）、`ck_sop_skip_reason_code_lower`（`code = lower(code)`）、`ck_sop_skip_reason_sort_order`（非负）。索引：编码唯一索引、类别、排序。

## 12 个编码

| 类别 | 编码 | 说明 |
| --- | --- | --- |
| 条件不满足 | `not_applicable` / `member_declined` / `prerequisite_missing` | 不适用、会员拒绝、前置条件缺失 |
| 资源不足 | `staff_shortage` / `venue_unavailable` / `budget_not_approved` | 人手、场地、预算 |
| 流程问题 | `duplicate_step` / `step_unclear` / `system_blocked` | 重复步骤、步骤不清、系统阻塞 |
| 其他 | `customer_request` / `time_conflict` / `other_with_text` | 客户要求、时间冲突、兜底（需 AI 归类） |

## 规则与优先级

YAML 结构：

```yaml
version: 1
default_code: other_with_text
rules:
  - rule_id: SR-CUST-01
    pattern: "客户要求|客户指定|按客户"
    code: customer_request
    priority: 90
```

匹配语义：`pattern` 是 Python 正则，按 `re.search` 在全文中查找，大小写敏感、Unicode；多个关键词用 `|` 并列。**全部命中规则中取 `priority` 最大者**；优先级相同时取 `rule_id` 字典序最小者，保证结果稳定可复现。没有任何规则命中时映射到 `default_code`（`other_with_text`），输出行的 `rule_id` 为空字符串，交给 AI 归类工单。

新增或调整规则：编辑 `rules/skip_reason_rules.yaml`，`python -m pytest -q` 后运行 `python tools/check_ac2.py` 观察命中率与逐编码分布；`check_ac2.py` 在命中率低于 70% 时以非零码退出。

## 归一化输出

输入 CSV 至少包含 `step_run_id` 与 `skip_reason_text` 两列（`data/sample_skip_reasons.csv` 另带 `expected_code`，仅用于评估，脚本忽略它）。输出固定四列、UTF-8 BOM：

| 输出列 | 含义 |
| --- | --- |
| `step_run_id` | 原样透传，对应 `sop_step_run.id` |
| `skip_reason_text` | 原样透传的原始文本 |
| `code` | 映射到的 12 个编码之一 |
| `rule_id` | 命中的规则编号；走兜底时为空 |

## 命中率

300 条语料共命中 260 条，命中率 **86.67%**，高于 70% 的验收阈值；40 条未命中文本落入 `other_with_text`。逐编码分布与复核方法见 `docs/hit-rate-report.md`。

## 与相邻工单的对接

- **S3-SOP 步骤执行**：历史数据导出 `id, skip_reason_text` 两列即可直接喂给本脚本；`step_run_id` 即 `sop_step_run.id`。本仓库不实现该表读写，避免与 S3-SOP 的重叠。
- **AI 归类工单**：`code=other_with_text and rule_id=""` 的行就是待归类队列，按此条件筛选即可。
- 本仓库不使用 Redis 或其他缓存；归一化是一次性批处理。

## 目录

```text
migrations/           Alembic 结构迁移 0001 与种子迁移 0002
src/sop_skip_reason/  编码常量、ORM 模型、规则加载与归一化核心
scripts/              命令行归一化入口
rules/                关键词规则 YAML
data/                 300 条虚构语料
tools/                语料生成、AC 校验、数据库冒烟
tests/                单元测试与迁移测试
docs/checks/          每次校验的真实输出日志
```

## 已知边界

- 语料是按模板生成的虚构文本，命中率反映规则对这批文本的覆盖，**不代表**线上历史库的真实覆盖率；上线前应抽样真实文本复核。
- 关键词以中文为主，英文、方言、错别字文本会更多落入兜底编码，需要补规则或依赖 AI 归类。
- 编码表种子在 `0002` 中冻结以保证可重复升级；新增编码请另加迁移，不要改历史迁移。
- 租户级覆盖（`org_id`/`site_id`）只预留了列，尚未实现按租户覆盖标签或规则的逻辑。
- 归一化脚本按行独立匹配，不做上下文推理；同一 `step_run_id` 多次运行结果一致。

## 测试与证据

- `python -m pytest -q`：42 项通过，覆盖编码常量、规则加载与优先级、归一化映射、语料一致性与迁移幂等。
- `python tools/check_all.py`：AC1/AC2/AC3 + 测试，结果 `all_checks=4/4`。
- 最近一次运行的真实输出保存在 `docs/checks/`。

全部人名、机构名、域名均为虚构；示例域名使用 `example.com` / `example.invalid`。
