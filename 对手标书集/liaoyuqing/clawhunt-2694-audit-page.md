# 工作台审计查看页（/admin/audit）

会员空间平台「数据与权限底座 · 审计日志」模块的查看页面，React 18 + TypeScript + TDesign。
本单只做前端页面与 mock 接口：筛选栏、结果表格、行内变更摘要、导出申请与审批列表、完整性校验卡片，以及空态 / 加载 / 报错三态与无权限页。

## 快速开始

```bash
node -v            # 需要 Node 20 或以上
npm ci
npm run dev        # 开发模式，http://localhost:5177/admin/audit
npm run build      # 类型检查 + 生产构建到 dist/
npm run preview    # 预览构建产物，http://localhost:4177/admin/audit
```

## 测试与证据（全部可复跑）

```bash
npx playwright install chromium   # 首次运行需要一次
npm test                           # 6 条 Playwright 端到端用例（自动拉起 preview）
npm run shots                      # 生成 9 张截图 + evidence/ac-events.json + evidence/ac-states.log
npm run check                      # 独立校验截图尺寸、断言数量与结果
```

- `npm run shots` 需要先有构建产物（`npm run build`）并保证 4177 端口可用；脚本会自己连 `http://localhost:4177/admin/audit`。
- `npm test` 已配置 `webServer`，会自动执行 `npm run preview`，无需手工起服务。
- 本仓库最后一次运行结果见 `docs/checks/playwright.log`、`docs/checks/capture.log`、`docs/checks/check_evidence.log`、`docs/checks/build.log`。

## 页面能力

| 能力 | 说明 |
| --- | --- |
| 筛选 | 时间范围（含近 7 天 / 近 30 天快捷项）、操作人（可搜索）、操作类型（多选）、对象、敏感级；查询后写回 URL（`from`/`to`/`actor`/`actions`/`target`/`sensitivity`），可复制分享 |
| 结果表格 | 6 列：时间、操作人（含部门）、操作（含动作编码）、对象、摘要、敏感级标签；默认 10 条/页 |
| 行内展开 | 点击任意行展开「变更摘要」：请求号、变更字段数、逐字段变更前后对照，删除值红底、新增值绿底 |
| 导出申请 | 抽屉内展示导出范围与预计条数，理由少于 8 字不可提交；提交后进入下方「导出审批」列表，状态为待审批；同一范围重复提交返回 409 并提示 |
| 完整性校验卡片 | 展示最近校验时间、覆盖区间、已复核记录数与结论（通过 / 异常） |
| 三态 | 空态、加载态（骨架屏）、报错态（含重试） |
| 无权限页 | 403 页，展示所需角色与申请入口，不发起任何列表请求 |

## mock 与调试开关

接口集中在 `src/api/audit.ts`，当前全部走 `src/mocks/auditMock.ts`；接真实后端时只替换这一个文件即可，页面组件不需要改。

| 开关 | 作用 |
| --- | --- |
| `?state=empty` / `?state=loading` / `?state=error` | 强制表格进入空态 / 加载态 / 报错态；`error` 首次请求失败，点「重试」后恢复 |
| `?integrity=anomaly` | 完整性校验结论改为「异常」 |
| `?role=viewer` | 以无审计权限的角色进入，渲染 403 页 |
| `window.__auditStats()` | 读取 mock 调用计数：`listCalls` / `detailCalls` / `exportPosts` / `integrityCalls` / `lastQuery`，用于断言请求次数与最近一次筛选条件 |

mock 数据为 22 条虚构审计记录、5 名虚构操作人（姓名与部门均为编造）、6 种操作类型，不包含任何真实企业或个人信息。

## 目录结构

```
src/
  api/audit.ts                 接口层（唯一 mock 切换点）
  mocks/fixtures.ts            虚构数据与动作字典
  mocks/auditMock.ts           mock 实现（筛选、分页、详情缓存、导出、完整性）
  pages/admin/audit/           页面、筛选栏、表格、差异面板、导出抽屉、审批列表、三态、403 页
  main.tsx                     入口，挂载 window.__auditStats()
tools/
  capture.mjs                    截图与交互证据脚本（Playwright）
  check_evidence.py            独立证据校验脚本
tests/e2e/audit.spec.ts        端到端用例
docs/screenshots/              9 张截图（列表、筛选、展开、导出、完整性异常、加载、空、报错、403）
docs/checks/                   构建、测试、截图、证据校验的运行日志
evidence/                      ac-events.json（逐条断言）与 ac-states.log（汇总）
```

## 验收标准对照

| AC | 实现 | 证据 |
| --- | --- | --- |
| 1. 筛选、展开、导出申请三种交互各有截图 | 筛选栏、行内变更摘要、导出抽屉三处交互均可操作 | `docs/screenshots/au-filter.png`、`au-expand.png`、`au-export.png` |
| 2. 无权限角色访问时显示无权限页（测试通过） | `?role=viewer` 渲染 403 页，且不请求列表接口 | `docs/screenshots/au-forbidden.png`；`tests/e2e/audit.spec.ts` 中「无审计权限时显示 403 页，且不发起任何列表请求」用例 |
| 3. 表格空态、加载、报错三种状态都有截图 | `?state=empty/loading/error` 三个开关 | `docs/screenshots/au-empty.png`、`au-loading.png`、`au-error.png` |

## 已知边界

- 无后端：所有数据来自 mock，刷新页面后新增的导出申请会重置；分页、筛选、导出审批都在前端内存里完成。
- 权限判定来自 URL 参数 `?role=`，仅用于演示无权限页；真实环境应由后端下发角色并做接口级鉴权。
- 导出申请只生成审批记录，不产出实际文件，也没有下载入口（需求未要求）。
- 变更摘要的字段差异由 mock 直接给出，未做真实 JSON 深比较。
- 时间统一按北京时间（UTC+8）展示，跨时区场景未处理。