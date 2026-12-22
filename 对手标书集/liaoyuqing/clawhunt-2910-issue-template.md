# 会员空间平台 · 问题单模板与状态机

试运行与值守期统一问题单规范的可执行版本：一份 Markdown 说明、一份机器可读 spec、两个可直接放进 `.github/ISSUE_TEMPLATE/` 的 Issue 表单，外加一个把三者绑在一起的校验器与单元测试。

规范不是写给人看完就算的文档：字段约束、状态迁移、关闭条件、标签体系都以 `spec/*.json` 为唯一事实源，文档与模板由测试反向比对，改一处漏改另一处会直接测试失败。

## 交付物

| 内容 | 文件 | 说明 |
| --- | --- | --- |
| 字段说明 | `docs/issue-fields.md` | 标题规范、38 个字段的时机与约束、P0–P3 分级标准、模块清单 |
| 状态机图与规则表 | `docs/state-machine.md` | mermaid 状态图 + 23 条转换规则（触发角色、必填字段、约束） |
| 标签清单 | `docs/labels.md` | 4 类 25 个标签（level/module/env/status）与打标签规则 |
| 缺陷模板 | `.github/ISSUE_TEMPLATE/bug.yml` | 27 个字段，11 个必填 |
| 数据问题模板 | `.github/ISSUE_TEMPLATE/data-issue.yml` | 33 个字段，14 个必填，含回滚方案与验证 SQL |
| 机器可读 spec | `spec/issue-fields.schema.json`、`spec/state-machine.json`、`spec/labels.json` | 校验器与测试的唯一输入 |
| 校验器 | `scripts/validate_issue.py` | spec 自洽、模板结构、单张问题单、单步迁移 |
| 预览渲染 | `scripts/render_preview.py`、`scripts/capture_preview.ps1` | 同一份 YAML 渲染 HTML 并截图，产出 `docs/preview/` |
| 标签下发 | `scripts/apply_labels.py` | 按 spec 打印或执行 `gh label create` |
| 测试 | `tests/` | 132 个 unittest 用例，覆盖 spec、模板、状态机、标签、校验器 CLI、预览与文档一致性 |

## 快速开始

```powershell
pip install -r requirements.txt
python scripts/validate_issue.py all
python -m unittest discover -s tests -t . -v
```

`validate_issue.py` 有四个子命令与三个退出码：

```powershell
python scripts/validate_issue.py check-spec                 # spec 自洽性
python scripts/validate_issue.py check-templates            # 两个 Issue 表单
python scripts/validate_issue.py validate --issue tests/fixtures/issue-closed-valid.json
python scripts/validate_issue.py transition --issue tests/fixtures/issue-pending-verify.json --to closed --role qa
```

退出码 `0` 通过、`1` 校验失败、`2` 用法或文件错误。`check-*`、`validate` 加 `--json` 输出机器可读结果；`transition` 固定输出 JSON（含迁移编号），便于接入值守机器人。

## 表单预览

GitHub 新建 Issue 页面需要登录，自动化无法直接截取线上页面；`scripts/capture_preview.ps1` 用同一份 YAML 离线渲染成 GitHub 表单样式，再用无头浏览器截图，只证明字段与必填项可完整渲染，不代表登录态页面。

| 模板 | 预览图 | 渲染结果 |
| --- | --- | --- |
| 缺陷问题单 | `docs/preview/bug-form.png` | 27 字段 / 11 必填 / schema 字段缺 0 |
| 数据问题单 | `docs/preview/data-issue-form.png` | 33 字段 / 14 必填 / schema 字段缺 0 |

重新生成：`powershell -ExecutionPolicy Bypass -File scripts/capture_preview.ps1`（需要本机有 Edge，找不到时用 `-EdgePath` 指定）。

## 验收标准对照

| 标准 | 覆盖方式 | 复核命令 |
| --- | --- | --- |
| AC1 六个主状态 + 四个分支状态，每个转换写明触发角色与必填字段 | `spec/state-machine.json` 23 条迁移；`docs/state-machine.md` 同表；测试逐条比对 | `python -m unittest tests.test_state_machine tests.test_docs -v` |
| AC2 两个 YAML 模板语法正确，新建时能渲染全部必填字段 | `check-templates` 校验结构与必填项；离线渲染截图留证 | `python scripts/validate_issue.py check-templates` |
| AC3 标签覆盖级别、模块、环境、状态四类 | `spec/labels.json` 25 个标签；测试校验数量、命名、颜色与枚举一一对应 | `python -m unittest tests.test_labels -v` |
| AC4 「暂不修复」必须填理由并由产品负责人确认 | 四条入边均要求 `branch_reason` + `po_confirm` + `po_confirmed_at`，缺项报 `CONFIRMATION_REQUIRED` | `python scripts/validate_issue.py transition --issue tests/fixtures/issue-wontfix-blank.json --to wontfix --role module_owner` |

## 目录结构

```
.github/ISSUE_TEMPLATE/   bug.yml、data-issue.yml、config.yml
.github/workflows/        spec-check.yml（push 时跑校验与测试）
spec/                     字段 schema、状态机、标签清单
docs/                     字段说明、状态机、标签、验收证据、预览页
scripts/                  校验器、预览渲染、截图、标签下发
tests/                    单元测试与 fixtures
logs/                     最近一次全量测试输出
```

## 维护规则

1. 改字段先改 `spec/issue-fields.schema.json`，再改两个表单与 `docs/issue-fields.md`。
2. 改流程先改 `spec/state-machine.json`，再同步 `docs/state-machine.md` 的规则表与 mermaid 图。
3. 每次改动跑 `python scripts/validate_issue.py all` 与全量 unittest，两者都绿才算完成。
4. 新增状态必须同时给 `status/*` 标签，否则 `check-spec` 报 `LABEL_STATUS_STATE`。

## 已知缺口

- 截图来自离线渲染而非登录态页面，理由与边界见上一节；线上渲染差异（主题、按钮文案）不影响字段与必填项结论。
- 校验器不依赖 `jsonschema` 库，只实现本项目用到的 JSON Schema 子集（type/enum/pattern/minLength/format/minimum/required/additionalProperties）；换成完整库时需同步 `SCHEMA_*` 错误码。
- 标签只提供生成与下发脚本，仓库内没有真实标签状态；`--apply` 需要已登录且有写权限的 `gh`。
- 问题单编号 `ISS-xxxx` 依赖托管平台序号映射，仓库内不保存真实 Issue 数据。
