# 招商线索对象字段字典与公海规则字段（工单 2893）

会员空间平台招商模块「线索」对象的数据字典交付物：字段字典、6 个状态的状态枚举、6 种来源枚举、防撞单与自动退回公海的字段依赖说明，外加一个机械自检脚本与它的单元测试。

全部内容为文档与校验脚本，无服务端运行时依赖，不连接数据库，不需要网络。文中企业名称、联系人、手机号均为虚构测试数据。

## 交付物

| 文件 | 内容 |
| --- | --- |
| `docs/01-lead-field-dictionary.md` | 字段字典：48 个字段，分公共列、企业与需求、评估、分配与跟进、公海与结果五组，含敏感级与必填规则 |
| `docs/02-status-enum.md` | 状态枚举表：6 个状态，逐条写明进入条件、触发者、来源状态、可去往、终态标记，附流转矩阵与 8 条状态不变量 |
| `docs/03-pool-rules-dependency.md` | 防撞单与自动退回公海的依赖字段表，逐字段说明为什么被依赖、缺失时如何降级，附判定语句与 7 条边界 |
| `docs/04-source-enum.md` | 来源枚举表：6 种来源，含写入方式、附加必填字段、幂等键与归因口径 |
| `docs/lead-ddl.sql` | PostgreSQL 16 参考建表语句，枚举、检查约束与索引 |
| `schema/lead-fields.json` | 字段清单的机器可读版本 |
| `schema/status-enum.json` | 状态枚举的机器可读版本 |
| `schema/source-enum.json` | 来源枚举的机器可读版本 |
| `schema/pool-rules.json` | 两条规则的依赖字段与原因 |
| `scripts/check_dictionary.py` | 机械校验脚本，见下节 |
| `tests/test_dictionary.py` | 校验脚本的单元测试，含 6 个故意破坏内容的反向用例 |
| `docs/checks/` | 真实运行日志与逐条验收证据 |

## 环境要求

- Python 3.11 及以上，只用标准库，无第三方依赖。
- 不需要数据库、缓存或任何服务。

## 运行校验

```bash
python scripts/check_dictionary.py
```

预期输出最后一行：

```text
RESULT: OK (60 checks, 0 failures)
```

脚本执行的检查分三类：

1. 结构校验：字段数不少于 40、状态恰好 6 个且名称与约定一致、来源恰好 6 个、编码唯一、必填标记与敏感级取值合法、终态恰好 2 个。
2. 文档一致性：Markdown 表格行数与 schema 一一对应、每个字段在文档中以代码格式出现、状态表与来源表的名称顺序与 schema 一致、每条状态的进入条件非空且不少于 8 字、依赖字段表的每个原因不少于 10 字。
3. 卫生检查：全仓库扫描保留词与鉴权串前缀、40 位十六进制串、点分地址；DDL 覆盖字段字典中的全部字段。

## 运行测试

```bash
python -m unittest discover -s tests -v
```

预期 7 个用例全部通过。其中 6 个是反向用例：分别删掉一个状态、把进入条件改短、改掉来源名称、删掉字段表格行、写入保留词、移除一个公海依赖字段，然后断言校验脚本退出码为 1 并命中对应的检查项。这组用例用于证明校验脚本不是恒真。

## 验收标准映射

| 验收项 | 交付位置 | 机器校验项 |
| --- | --- | --- |
| AC1 状态枚举 6 个，每个写明进入条件 | `docs/02-status-enum.md` 第 1 节总表与第 2 节逐状态说明 | `doc.status.row_count`、`doc.status.entry_filled`、`schema.status.entry_len` |
| AC2 防撞单与自动退回公海分别依赖哪些字段 | `docs/03-pool-rules-dependency.md` 第 2.2 与 3.2 节依赖字段表 | `doc.dep.fields_listed`、`schema.dedup.dep_coverage`、`schema.pool.dep_coverage` |
| AC3 来源枚举不少于 6 种 | `docs/04-source-enum.md` 第 1 节枚举总表 | `doc.source.row_count`、`doc.source.names` |

逐条证据与原始日志见 `docs/checks/ac-evidence.md`。

## 目录结构

```text
clawhunt-2893-lead-field-dict/
  README.md
  docs/
    01-lead-field-dictionary.md
    02-status-enum.md
    03-pool-rules-dependency.md
    04-source-enum.md
    lead-ddl.sql
    checks/
  schema/
    lead-fields.json
    status-enum.json
    source-enum.json
    pool-rules.json
  scripts/
    check_dictionary.py
  tests/
    test_dictionary.py
```

## 关键约定

- 手机号拆为密文、检索哈希、掩码三列，业务查询只用哈希与掩码。
- 报备时间是全系统唯一的时间锚点：防撞单窗口由它起算，首次跟进截止时间等于它加 7 天。
- 状态只能通过状态机变更，`status` 同时被防撞单与公海扫描依赖，直接改库会让两条规则同时失效。
- 金额一律以分为单位的整数存储。

## 已知边界

- 本文只覆盖线索对象与两条规则所需的字段，不含商机、合同、账单等其他对象。
- 判定语句按 PostgreSQL 16 语法书写，未在其他数据库上验证。
- 文档中的示例数据均为虚构，不指向任何真实企业或个人。
