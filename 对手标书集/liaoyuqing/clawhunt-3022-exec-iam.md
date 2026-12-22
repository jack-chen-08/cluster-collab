# 【S2-IAM-029】会员空间平台 · 管理层角色越权回归（executive）

针对内置角色 `executive`（管理层，org 级）的权限回归测试：驾驶舱与业务查询只读通过，**全部写操作与未授予权限返回 403**，并在会所 A / 会所 B 两种身份下验证数据范围。

- 允许项 8 个（`dash.exec.read`、`dash.site.read`、`crm.member.read`、`opp.demand.read`、`lead.prospect.read`、`event.read`、`kb.article.read` 范围 org；`ai.assistant.use` 范围 self）
- 禁止项由权限点注册表自动生成：种子状态下 36 - 8 = 28 个，全部期望 403
- 参数化用例 36 个；另有 5 个数据范围与反向对照用例，合计 41 个，全部通过

## 技术栈与目录

Python 3.11+ / FastAPI / pytest / PyYAML。后端统一约定为 FastAPI + SQLAlchemy 2 + PostgreSQL 16，本单依赖「身份、角色与数据范围」的真实数据层尚未合并，按需求允许的方式用接口桩先行（见下文对接点）。

```
app/            权限执行层：注册表、角色矩阵、require_permission 依赖、探针路由
config/         permissions.yml（权限点注册表）与 role_matrix.yml（角色种子）
fixtures/       seed.yml：集团 1 个、会所 A/B、员工 3 名、会员记录 9 条（A 6 条、B 3 条）
tests/          test_role_executive.py、role_cases.py（禁止项生成）、support.py、conftest.py
scripts/        证据采集与演示脚本（AC2 临时注册、反向对照、JUnit 汇总、探针快照）
reports/        junit-executive.xml（主报告）、junit-ac2-new-point.xml（AC2 演示）
evidence/       逐条 AC 的 UTF-8 文本日志
docs/checks/    ac-states.log：AC、命令、实际输出、结论
```

## 安装、运行与测试

```bash
python -m venv .venv
.venv/Scripts/activate            # Linux/macOS 用 source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest tests -v --junitxml=reports/junit-executive.xml
```

预期输出末行：`41 passed`（其中 36 个参数化用例）。JUnit 报告写入 `reports/junit-executive.xml`，可用任意 CI 读取；汇总脚本：

```bash
python scripts/summarize_junit.py reports/junit-executive.xml
```

启动被测服务（仅用于人工看探针响应，测试不依赖它）：

```bash
python -m uvicorn app.main:app
```

## 权限模型与探针

1. **权限点注册表** `config/permissions.yml`：36 个权限点，字段 `code / module / action / scope / label`，`scope` 是该权限点允许授予的最大数据范围（org > site > self）。新增权限点只改这个文件。
2. **角色矩阵** `config/role_matrix.yml`：角色种子。`executive` 级别 org，显式授予上述 8 个权限点；矩阵可以收窄范围但不得放大（加载时校验：未知权限码、重复授予、范围越界都会直接报错）。
3. **鉴权依赖** `require_permission(code)`：从 `X-Actor-Id` 解析员工，查角色矩阵，未授予即 403；`/__probe__/{code}` 系列路由统一经 `require_permission_from_path` 调用它。
4. **数据范围**：org 范围看本集团全部记录（A 6 + B 3 = 9 条）；site 范围只看 `X-Site-Id` 指定会所，跨会所请求 403 `out_of_scope`；self 范围只看本人名下记录。
5. **403 结构**：`{"detail": {"error": "permission_denied", "code": "...", "role": "executive", "site_id": "club-a", "reason": "not_granted", ...}}`，用例同时断言状态码与 `code`。

探针路由：`GET /__probe__/{code}`（单点鉴权）、`GET /__probe__/{code}/records`（数据范围）、`PATCH /__probe__/{code}/records/{record_id}`（写操作）、`GET /__probe__/registry`（注册表快照）。请求头 `X-Actor-Id` 必填，`X-Site-Id` 为请求会所编码（`club-a` / `club-b`）。

## 用例清单

| 用例 | 数量 | 断言要点 |
| --- | --- | --- |
| `test_executive_allowed[...]` | 8 | 允许项 GET 探针 200，`granted=true`，范围与矩阵一致（7 个 org + 1 个 self） |
| `test_executive_forbidden[...]` | 28 | 注册表减去 8 个允许项自动生成；会所 A、B 两种身份都 403，`reason=not_granted` |
| `test_crm_member_read_records_nine_for_both_clubs` | 1 | 会所 A / B 下 records 探针均 `total=9` 且 `items` 长度 9 |
| `test_member_write_patch_is_forbidden` | 1 | 对首条记录 PATCH `crm.member.write` 返回 403 |
| `test_member_write_patch_allowed_for_crm_operator` | 1 | 反向对照：具备该权限的会员运营专员 PATCH 返回 200，证明 403 来自鉴权而非写死 |
| `test_site_operator_records_limited_to_own_club` | 1 | 反向对照：site 级角色本会所 6 条、跨会所 403 |
| `test_registry_matrix_contract` | 1 | 允许项恰为 8 个、禁止项 = 注册表 - 8、两者不相交 |

禁止项生成逻辑在 `tests/role_cases.py`：`forbidden_codes(registry, matrix, role)` 取注册表全部权限码减去矩阵授予，参数化在模块导入时完成。**注册表新增权限点后无需改测试代码**，下一次收集就会多出一个 403 用例（见 AC2）。

## AC 复现

| AC | 复现命令 | 结果 | 证据 |
| --- | --- | --- | --- |
| 1 | `python -m pytest tests -v --junitxml=reports/junit-executive.xml` | 41 passed，参数化 36（8 + 28），失败 0 | `evidence/01-pytest-full.log`、`evidence/02-junit-summary.log`、`reports/junit-executive.xml` |
| 2 | `python scripts/ac2_add_registry_point.py` | 临时加入 `site.incident.manage` 后参数化 36 → 37，`test_executive_forbidden[site.incident.manage]` PASSED；回滚后注册表 sha256 与改动前一致，参数化回到 36 | `evidence/03-ac2-new-permission-point.log`、`reports/junit-ac2-new-point.xml` |
| 3 | `python -m pytest tests -k records_nine -v` | 会所 A、B 均 `total=9` | `evidence/04-probe-snapshot.log` |
| 4 | `python -m pytest tests -k member_write -v` | executive PATCH 403；会员运营专员同路由 200 | `evidence/04-probe-snapshot.log`、`evidence/06-negative-control.log` |

## AC2 演示与反向对照

`scripts/ac2_add_registry_point.py`：在 `config/permissions.yml` 末尾追加一个未授予 executive 的新权限点，分别收集改动前后的用例数，只跑禁止项参数化用例并写 JUnit，最后按原始字节回滚并比对 sha256。演示不修改任何测试文件。

`scripts/negative_control.py`：两次故意注入缺陷（撤销 `dash.exec.read` 授予、把 `crm.member.read` 范围从 org 收窄到 site），用例分别以 `expected=200 actual=403`、`expected=9 actual=6` 变红，回滚后全绿。这证明套件能抓住越权回归，而不是只在现有数据上恒绿。

## 接口桩与对接点

`app/repository.py` 的 `InMemoryRecordRepository` 是数据层接口桩，实现三个方法：`list_members(org_id, site_id, owner_id)`、`get_member(record_id)`、`update_member_tier(record_id, tier)`。真实数据层合并后，用 SQLAlchemy 2 查询（`org_id`、`site_id`、`deleted_at IS NULL`）替换同名方法即可，鉴权与数据范围逻辑无需改动；本单只依赖该接口，不依赖数据库进程。

会员记录只用虚构数据：集团「星澜产业服务集团（虚构）」、会所 A/B、9 家虚构会员企业，无真实企业或个人信息。

## 证据与复跑

- 所有 evidence 日志由脚本以 UTF-8 写入，机器绝对路径归一为 `<repo>` / `<local>`，命令、状态码与断言文本未做其他改动；命令见 `docs/checks/ac-states.log`。
- 干净环境复跑：`git clone` 后按上文安装、`python -m pytest tests -v`，不访问外部网络、不需要数据库或缓存。
- 本仓库只含本单被测代码、测试与证据；过程文件（需求原文、复核包、会话信息）不在仓库内。
