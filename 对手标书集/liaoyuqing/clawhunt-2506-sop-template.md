# sop-template · SOP 模板规范、导入导出与 sop-lint

会员空间平台的 SOP 模板基础设施，包含四件东西：

1. `sop-template.schema.json`：Draft 2020-12 的 JSON Schema，定义模板、步骤、触发配置、输出表单、检查项与关联资产的完整结构；
2. HTTP 接口 `POST /api/sop/templates/import` 与 `GET /api/sop/templates/{id}/export`，导入落库为草稿、导出原样返回；
3. 命令行 `sop-lint <文件或目录>`，可在 CI 中直接跑，有诊断时退出码非 0；
4. 七个首批 SOP 模板、十一个错误样例、测试与可复现的检查日志。

## 目录结构

```
sop-template.schema.json     模板格式的唯一事实来源
sop_template/                可安装的 Python 包
  config.py                  环境变量与默认路径
  documents.py               Schema 加载与校验
  catalogs.py                岗位 / 文档 / 事件 / 日历 / 字段路径目录
  references.py              引用收集与解析
  conditions.py              条件表达式解析（自研 tokenizer + 递归下降）
  due_rules.py               due_rule 语义校验
  lint.py                    七类检查的引擎
  cli.py                     sop-lint 命令
  models.py / db.py          SQLAlchemy 模型与引擎
  repository.py              草稿与导入审计记录的持久化
  service.py                 导入 / 导出服务
  api.py / asgi.py           FastAPI 应用
catalogs/                    五个目录桩数据，接口与真实目录服务一致
examples/templates/          七个首批 SOP 模板
examples/bad/                十一个错误样例，每个只注入一类缺陷
tests/                       84 个测试
scripts/acceptance_demo.py   往返与 warnings 的端到端演示
docs/checks/                 本机实测日志
```

## 安装

```
python -m pip install -e ".[test]"
```

需要 Python 3.11 及以上。运行依赖 FastAPI、SQLAlchemy 2、jsonschema；测试额外需要 pytest 与 httpx。

## 命令行 sop-lint

```
sop-lint examples/templates                 # 七个首批模板，期望 0 错误、退出码 0
sop-lint examples/bad                      # 错误样例目录，期望 11 条诊断、退出码 1
sop-lint examples/bad/04-seq-duplicate.json  # 单文件定位到 steps[1].seq
sop-lint --format json examples/bad        # 机器可读输出，便于 CI 解析
sop-lint --fail-on-warning examples/templates  # 把 warning 也当作失败
```

输出形如：

```
examples/bad/04-seq-duplicate.json: 1 error(s), 0 warning(s)
  seq.duplicate  steps[1].seq  seq 1 is already used by steps[0]
linted 1 file(s): 1 error(s), 0 warning(s)
```

退出码：`0` 无诊断；`1` 存在错误（或加了 `--fail-on-warning` 且存在警告）；`2` 用法问题（路径不存在、schema 缺失、目录数据不可读）。

## 检查项与错误码

| 错误码 | 检查内容 |
| --- | --- |
| `json.invalid` | 文件不是合法 JSON |
| `schema.invalid` | 不满足 JSON Schema（必填、类型、枚举、编码格式、未知属性） |
| `position.unknown` | 岗位编码不在岗位目录 |
| `document.unknown` | 知识文档编码不在文档目录 |
| `event.unknown` | 触发事件或事件资产不在事件目录 |
| `due_rule.invalid` | due_rule 结构或语义不合法（工作日缺日历、绝对时间无偏移等） |
| `seq.duplicate` | 步骤 seq 重复 |
| `depends_on.unknown` | depends_on 指向不存在的 seq |
| `depends_on.cycle` | depends_on 成环 |
| `condition.invalid` | 条件表达式语法错误 |
| `condition.field_unknown` | 条件引用的字段路径不在对应 scope 的字段目录 |

## HTTP 接口

服务启动：

```
uvicorn sop_template.asgi:app --port 8080
```

数据库默认是工作目录下的 `sop_templates.db`，用环境变量 `SOP_DATABASE_URL` 覆盖；`SOP_SCHEMA_PATH` 与 `SOP_CATALOGS_DIR` 分别覆盖 schema 与目录路径。

导入（请求体就是模板文档本身，查询参数带组织与作者）：

```
curl -X POST "http://sop-service.example:8080/api/sop/templates/import?org_id=org-demo&site_id=site-1&created_by=user-ops" \
  -H "Content-Type: application/json" \
  --data-binary @examples/templates/01-member-onboarding.json
```

```json
{
  "id": "0f5f0b1e-6f0e-4a0e-9d5b-2b0f3f7c9d11",
  "org_id": "org-demo",
  "template_code": "MBR-ONBOARD-001",
  "status": "draft",
  "version": 1,
  "warnings": []
}
```

文档不满足 Schema 时返回 422，`detail` 里是错误码与逐条缺陷：

```json
{"detail": {"code": "schema_invalid", "defects": [{"code": "schema.invalid", "path": "$.steps[0].seq", "message": "0 is less than the minimum of 1"}]}}
```

导出：

```
curl -OJ "http://sop-service.example:8080/api/sop/templates/0f5f0b1e-6f0e-4a0e-9d5b-2b0f3f7c9d11/export?org_id=org-demo"
```

响应体是导入时提交的那份文档，逐字段相同，响应头带 `Content-Disposition: attachment; filename="MBR-ONBOARD-001.json"`。另有 `GET /api/sop/templates/{id}` 看元数据、`GET /api/sop/templates?org_id=...` 看列表、`GET /healthz` 探活。

### 往返保真的两条硬规则

- 导出不做任何补全：文档里没有的可选字段，导出结果里也没有；表和视图只负责存原文。
- 导入不丢弃引用：岗位、知识文档、事件按编码解析，解析不到时整条引用原样保留，同时在 `warnings` 里回报 `{code, kind, path, reference, message}`，并写入导入审计表。

这两条是往返测试能证明东西的前提：如果导出顺手补默认值、导入把解析不到的引用清空，`export → import → export` 会恒等，但什么都没验证。

## 数据模型

- `sop_template`：`id`、`org_id`、`site_id`、`template_code`、`status`、`version`、`document`（JSON 原文）、`created_at`、`created_by`、`updated_at`、`deleted_at`；`(org_id, template_code, version)` 唯一。
- `sop_template_import`：每次导入一条审计记录，`template_id`、`org_id`、`warnings`、`created_at`、`created_by`。

软删除只写 `deleted_at`，读取一律过滤。

## 与上下游工单的对接点

`catalogs/` 下五个 JSON 是桩数据，结构与真实目录服务一致：`positions.json`（岗位）、`documents.json`（知识文档）、`events.json`（事件目录）、`calendars.json`（工作日历）、`fields.json`（条件字段路径，按 `trigger` / `step` 两个 scope 分组）。

接入真实目录时替换 `Catalogs.load` 的实现即可，`codes_for(kind)` 与 `fields_for(scope)` 两个方法保持不变，其余代码无需改动。数据库迁移目前由 `init_db` 建表，接入 PostgreSQL 时改用 Alembic 迁移，表结构不变。

## 测试与证据

```
python -m pytest -v
python scripts/acceptance_demo.py
```

`tests/` 覆盖 Schema 校验、条件表达式、due_rule、十一个错误样例逐一命中、CLI 三组退出码、导入导出往返逐字段相等、可选字段不被补全、未解析引用进 warnings 且导出不变。

`docs/checks/` 下是本机实测日志：`python-version.log`、`pip-freeze.log`、`pytest.log`、`lint-valid.log`、`lint-bad.log`、`lint-single.log`、`acceptance.log`，每份都含命令、原始输出与退出码。
