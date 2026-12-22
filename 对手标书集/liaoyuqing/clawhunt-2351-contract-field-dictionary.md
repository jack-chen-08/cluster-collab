# 合同对象字段字典 · 会员空间平台（S1-DD-008）

「合同」对象（会员入驻与会籍合同）的字段字典与电子签状态枚举，**同时提供 Markdown 与 Excel 两种格式**，两者由同一份机器可读数据源生成，不会互相漂移。

## 交付物一览

| 交付物 | 路径 | 说明 |
|---|---|---|
| 合同字段字典（Markdown） | `docs/contract_field_dictionary.md` | 41 个字段 × 9 列属性 + 27 条校验规则 + 原件存储与访问章节 |
| 电子签状态枚举（Markdown） | `docs/esign_status_enum.md` | 4 个状态 + 6 条迁移（4 允许 / 2 显式禁止）+ 与合同状态的映射 |
| 合同字段字典（Excel） | `dist/contract_field_dictionary.xlsx` | 4 个工作表：合同字段字典 / 电子签状态枚举 / 校验规则 / 说明与约定 |
| 机器可读数据源 | `spec/contract_fields.py` | 字段、枚举、迁移、规则的唯一定义处 |
| 规则实现 | `spec/validators.py` | 统一社会信用代码、金额勾稽、付款节点、对象键等判定函数 |
| 临时签名实现 | `spec/presign.py` | 对象键生成、HMAC-SHA256 短时签名、脱敏渲染 |
| AC 机器可读证据 | `docs/checks/ac-states.log` / `.json` | 25 行，固定列「AC编号｜状态项｜期望值｜实测值｜证据文件」，值全部现算 |
| 测试原始日志 | `docs/checks/pytest.log` | pytest -v 原始输出，62 passed；同目录 `junit.xml` 为机器可读结果 |
| 构建与测试退出码 | `docs/checks/build.log` | 三个构建步骤的命令与 EXIT 码 |

## 依赖

- Python 3.11+（实测 3.11.9）
- `openpyxl==3.1.5`（生成 xlsx）
- `pytest==8.3.4`（测试）

不需要数据库、不需要网络、不需要任何账号或密钥；所有示例数据均为虚构。

```bash
python -m pip install -r requirements.txt
```

预期输出（已装则跳过）：`Successfully installed openpyxl-3.1.5 pytest-8.3.4`。

## 逐条运行与测试命令

三条命令都必须 EXIT=0，且都在仓库根目录执行。

### 1. 生成 Markdown 两篇

```bash
python scripts/build_md.py
```

预期输出：

```
wrote docs/contract_field_dictionary.md 14129 chars
wrote docs/esign_status_enum.md 1806 chars
```

### 2. 生成 Excel 工作簿

```bash
python scripts/build_xlsx.py
```

预期输出：

```
wrote dist/contract_field_dictionary.xlsx 18888 bytes
sheets: 4, fields: 41, states: 4, rules: 27
```

### 3. 重算 AC 证据

```bash
python scripts/verify_ac.py
```

预期输出：

```
wrote docs/checks/ac-states.log rows=25
wrote docs/checks/ac-states.json entries=25
total_chars=1394
```

### 4. 跑测试

```bash
python -m pytest tests -v
```

预期输出末尾：`62 passed`，EXIT=0。测试覆盖：字段数量与唯一性、8 项属性是否齐全、AC 点名的 19 个字段是否都在、xlsx 与 Markdown 是否逐行一致、4 个电子签状态与 6 条迁移、统一社会信用代码正反例、金额勾稽、付款节点、对象键拒绝公开链接、临时签名有效期与篡改拒绝、AC 证据日志与产物是否对得上。

## 目录结构

```
spec/contract_fields.py    字段 / 枚举 / 迁移 / 规则数据
spec/validators.py         规则判定函数
spec/presign.py            对象键与短时签名
scripts/build_md.py        Markdown 渲染
scripts/build_xlsx.py      Excel 渲染（openpyxl）
scripts/verify_ac.py       AC 证据日志生成
tests/test_contract_fields.py
samples/sample_contract.json   虚构示例合同（全部校验通过）
docs/                      交付 Markdown + 证据
dist/                      交付 Excel
```

## 三条验收标准的落点

1. **字段不少于 18 个、属性完整**：实际 41 个字段，每个字段 8 项属性（列名 / 中文名 / 数据类型 / 必填 / 取值域 / 说明 / 敏感级别 / 校验规则），见 `docs/contract_field_dictionary.md` 第 3 节与 `dist/contract_field_dictionary.xlsx` 的「合同字段字典」页。
2. **电子签状态 4 个、写明流转条件**：`not_initiated` / `signing` / `signed` / `revoked`，6 条迁移逐条给出 guard 与副作用，见 `docs/esign_status_enum.md`。
3. **原件只存对象存储路径、访问时临时签名**：`original_object_key` 的取值域显式禁止以 http 或 https 开头、禁止携带查询片段；数据库另有 CHECK 约束兜底；读取一律现签 300 秒临时地址且签名不入库。见 `docs/contract_field_dictionary.md` 第 6 节与 `spec/presign.py`。

## 数据与合规

- 全部示例为虚构数据（`samples/sample_contract.json` 中的企业名称为「示范」「示例」前缀），不含任何真实企业、个人信息或客户名称。
- 仓库内不含任何真实凭证；签名用的密钥由环境变量提供，源码只出现占位形参。
- 字段命名与枚举值可直接用于建表与接口定义，英文常量入库、中文标签只在展示层。
