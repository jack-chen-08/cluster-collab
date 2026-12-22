# clawhunt-2831-miniapp-contracts

会员空间平台小程序（`/api/mini/*`）的**消费方契约**与比对测试。

契约不描述后端「能返回什么」，而描述小程序「真正消费什么」：每个页面一份 JSON Schema，
`required` 只列该页面代码实际读取的字段，状态类字段带完整枚举。任何一侧漂移
（后端删枚举、加新枚举、字段改类型、必需字段消失，或小程序新增/删除读取点）都会让测试变红。

## 目录

```
contracts/mini/            12 份页面契约 + _registry.json（页面登记表）
backend/                   接口桩（FastAPI，按契约返回可复现的假数据）
miniapp/src/              示例小程序：12 个页面 + enums.ts + utils/request.ts
tools/
  contract_lib.py          契约加载、Schema 校验、内嵌 uvicorn、服务探测
  check_contracts.py       契约校验 CLI（可指向任意环境，产出运行报告）
  usage_matrix.py          契约必需字段 ↔ 小程序使用点 双向比对，生成对照表
  break_enum_demo.py       AC2 演示：删后端枚举值，验证哪些页面变红
tests/                     pytest：逐页请求接口 + jsonschema 校验真实响应
docs/field-usage-matrix.md 自动生成的页面 × 字段对照表与代码行号
reports/                   已跑出的运行报告与 AC2 证据
```

## 快速开始

```bash
python -m pip install -r requirements.txt

# 1) 契约校验：自动起本地接口桩，逐页发真实 HTTP 请求并校验响应
python -m tools.check_contracts --report reports/run-report.md

# 2) 全量 pytest（12 页契约用例 + 契约静态校验 + 字段使用矩阵）
python -m pytest -q

# 3) 契约必需字段与小程序代码使用点比对（不一致时退出码 1）
python -m tools.usage_matrix --check
python -m tools.usage_matrix --write   # 重新生成 docs/field-usage-matrix.md

# 4) AC2 演示：删掉一个 signup_state 枚举值，看哪些页面变红
python -m tools.break_enum_demo --value waitlisted --out reports/ac2-enum-removal.md
```

Python 3.11、Windows/macOS/Linux 均可；除 `requirements.txt` 外无额外依赖，不需要数据库或 Docker。

## 接真实环境

本地接口桩只是让契约测试自洽可跑；指向已部署的 S3-MINI 时不要再起桩：

```bash
python -m tools.check_contracts --base-url https://<host> --report reports/run-report.md
MINI_API_BASE_URL=https://<host> python -m pytest -q
```

`--base-url` 非本机地址时 CLI 会先探 `/healthz`，探活失败直接报错退出，不会把网络问题误报成契约失败。

## 契约怎么写

每份 `contracts/mini/<page>.json` 是标准 JSON Schema（draft 2020-12），外加扩展键：

| 键 | 含义 |
| --- | --- |
| `x-page` | 页面 key，与 `_registry.json` 一致 |
| `x-miniapp` | 小程序页面路径，用于扫描代码使用点 |
| `x-api` | `{method, path, query}`，测试据此发请求 |
| `x-cases` | 用例列表 `{id, path_params, query}`，同一接口的不同分支各一条 |

约定：

- `required` 是该页面**代码真正读取**的字段；没人读的字段不进 required（加字段不破坏契约）。
- `additionalProperties: true`：后端加字段不报错；但枚举增减、类型改变、必需字段缺失必定报错。
- 状态字段枚举取后端全量：报名状态 6 值（pending/approved/rejected/cancelled/attended/waitlisted）、
  需求状态 6 值、认证状态 4 值。页面允许空值时用 `type: ["string","null"]` + `enum: [..., null]`。
- 嵌套 required 会展开成 `venue.name`、`items[].signup_state` 这样的路径参与比对。

## 新增一个页面的流程

1. 在 `miniapp/src/pages/<key>/index.ts` 写页面适配器，只读它真正需要的字段；
2. 新建 `contracts/mini/<key>.json`，`x-miniapp` 指向该文件；
3. 在 `contracts/mini/_registry.json` 登记；
4. `python -m tools.usage_matrix --check` 报缺什么就补什么，直到 0 不一致；
5. `python -m pytest -q` 应全绿。

## 验收对照

| AC | 产物 | 怎么验 |
| --- | --- | --- |
| 1. 12 个页面各 1 份契约与对应用例 | `contracts/mini/*.json`、`_registry.json`、`tests/test_miniapp_contracts.py` | `pytest -q` 中 12 条 `test_page_contract[...]` 全绿；`check_contracts` 表里 12 行 |
| 2. 删一个 signup_state 枚举值必须失败并点名页面 | `backend/enums.py`、`tools/break_enum_demo.py`、`reports/ac2-enum-removal.md` | 跑 `break_enum_demo`：基线 23 passed → 删 waitlisted 后 4 failed，报错文本含「活动列表/活动详情/报名结果/我的报名」 |
| 3. 契约必需字段与小程序使用点一一对应 | `tools/usage_matrix.py`、`docs/field-usage-matrix.md`、`tests/test_usage_matrix.py` | `usage_matrix --check` 输出不一致项 0；矩阵逐行给 `文件:行` |

## 已知边界

- 接口桩按契约造数据，只覆盖契约声明的分支（含 6 种报名状态与 3 页空值状态），不模拟鉴权、限流、分页游标失效等真实故障。
- 契约只校验字段存在性、类型、枚举与格式，不校验数值业务语义（如金额范围、时间先后）。
- 字段使用点靠轻量 AST/正则扫描页面适配器，要求页面用 `d.x` / `列表.map((item) => item.x)` 的直读风格；绕开适配器、把字段塞进深层工具函数会让扫描漏报。
- 未接 CI；命令即验收，按上面四条跑即可复现。

## 证据

- `reports/run-report.md`：契约校验运行报告（12 页 14 用例 165 条必需字段路径，0 失败）
- `reports/ac2-enum-removal.md`：删枚举前后对比与失败原文
- `docs/field-usage-matrix.md`：165 条字段路径 → 代码行号
