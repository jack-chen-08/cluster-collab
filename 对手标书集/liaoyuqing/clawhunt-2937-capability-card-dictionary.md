# 企业能力卡字段字典（S1-DD-015）

面向会员空间平台「资源大厅 / 商机匹配」的企业能力卡：**27 个字段、17 项属性、9 个计权内容字段（合计 100%）、9 类字典**，附带完成度计算、逐条校验错误码、FastAPI 接口桩与 PostgreSQL 16 DDL。所有示例企业、案例、证书与联系人角色均为虚构演示数据。

## 交付内容

| 交付物 | 位置 |
| --- | --- |
| 能力卡字段字典（人读版） | `docs/capability-card-field-dictionary.md` |
| 字段字典（机器可读） | `schema/field_dictionary.json`、`schema/dictionaries.json` |
| 完成度计算说明 | `docs/completion-calculation.md` |
| 接口契约 | `docs/api-contract.md` |
| 逐条验收对照 | `docs/checks/acceptance.md` |
| 运行证据 | `evidence/`（真实命令输出） |
| 库表 DDL | `sql/001_capability_card.sql` |

## 快速开始

要求 Python 3.11+。

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q                 # 74 个用例
python tools/check_dictionary.py    # 字典/权重/示例自检，退出码 0
python tools/check_sql.py           # DDL 语法与关键列/约束静态检查
```

启动接口桩：

```bash
python -m uvicorn app.main:app --port 8000
```

启动后访问 `/docs` 可交互调试；数据来自 `examples/capability_cards.json`，不连接数据库。

## 命令行

```bash
python -m capability_card.cli weights       # 9 个计权字段，合计 100.00%
python -m capability_card.cli completion --file examples/capability_cards.json --today 2026-12-09
python -m capability_card.cli validate --file examples/capability_cards.json --today 2026-12-09
python -m capability_card.cli dict          # 字典规模与版本
```

## 完成度口径（摘要）

```text
score = round_half_up( Σ weight_bp × ratio ÷ 100 )，Σ weight_bp = 10000
权重：能力标签 20%、代表案例 20%、一句话定位 10%、服务行业 10%、
      服务地域 10%、合作方式 10%、资质认证 10%、团队规模 5%、联系人角色 5%
分档：90–100 完整 / 70–89 较完整 / 40–69 待完善 / 0–39 草稿
发布门槛：完成度 ≥ 70、能力标签 ≥ 3、联系人角色 ≥ 1、会员已确认
```

权重与限额只维护在 `schema/field_dictionary.json`，文档由 `python tools/render_docs.py` 生成，测试会断言文档与源文件一致。

## 目录结构

```text
capability_card/      # 模型、完成度、校验、字典装载、CLI
app/main.py           # FastAPI 接口桩
schema/               # 字段字典与 9 类字典（唯一数据源）
docs/                 # 两份交付文档、接口契约、验收对照
examples/             # 3 张虚构能力卡
sql/                  # PostgreSQL 16 DDL
tools/                # 自检、文档生成、接口自测、SQL 静态检查
tests/                # 74 个 pytest 用例
evidence/             # 真实执行日志
```

## 关键约束

- 核心能力标签 1–5 个，只能取自 `capability_supply_types` 字典；第 6 个返回 `E-202`，字典外返回 `E-201`，重复返回 `E-203`。
- 多值字段与枚举字段一律做字典封闭校验，不做静默丢弃。
- 任意文本命中手机号、邮箱、微信号模式即 `E-501`，阻断保存；联系人只保留角色，不存姓名与联系方式。
- 示例数据不包含任何真实企业名称、个人信息或客户名；企业名称统一带「（虚构）」后缀。
- 业务表统一含 `id / org_id / site_id / created_at / created_by / updated_at / deleted_at`。

## 版本

字段字典 `1.0.0`（2026-12-09），9 类字典合计 118 个代码项。字典升级遵循只增不改，废弃代码保留 180 天。
