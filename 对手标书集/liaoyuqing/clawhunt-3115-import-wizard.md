# 会员空间平台 · 数据导入（批次列表 / 六步向导 / 回滚入口）

S2-IMP-028 的前端实现：React 18 + TypeScript + Vite + TDesign React，接口按「导入任务 REST 接口」约定由 MSW 在浏览器内 mock。
演示数据全部虚构，不访问任何外部网络，不引入任何第三方 SDK。

## 快速开始

```bash
npm ci                 # 按 package-lock.json 安装（需能访问 npm registry）
npm run dev            # 开发服务器（默认端口见 vite.config.ts）
npm run build          # 生产构建，产物在 dist/
npm run preview        # 预览构建产物
```

演示角色切换：页面右上角下拉框，或 URL 参数 `?role=admin|operator|viewer`。

## 测试

```bash
npm test               # Vitest + Testing Library，19 个用例
npm run typecheck      # tsc --noEmit
```

| 用例文件 | 覆盖 |
| --- | --- |
| `tests/mapping-step.test.tsx` | AC1 第 3 步缺失必填映射时下一步禁用（组件测试） |
| `tests/job-polling.test.tsx` | AC2 轮询间隔 2000ms、完成后停止轮询并回调（假定时器） |
| `tests/wizard-flow.test.tsx` | AC2 六步走通：轮询完成后自动进入第 6 步（真实计时） |
| `tests/rollback-dialog.test.tsx` | AC3 批次号前 8 位不匹配时确认按钮不可点击 |
| `tests/detail-rollback.test.tsx` | AC4 无 import:rollback 权限时不渲染回滚按钮；时间线/对账项 |
| `tests/list-page.test.tsx` | 批次列表加载骨架、空态、数据行、接口失败重试 |

## 截图取证

需要本机已安装 Playwright Chromium（`npx playwright install chromium`）。

```bash
npm run build
npm run preview -- --port 4191 --strictPort   # 另开终端
# 先把该预览地址（协议 + 本机地址 + 端口 4191）写入环境变量 BASE_URL，再运行：
npm run evidence:screenshots   # evidence/01..07 六步 + 详情
npm run evidence:states        # evidence/08..14 各状态
npm run evidence:manifest      # 依据实际 PNG 重新计算宽高/字节/sha256 并写 evidence/MANIFEST.md
```

截图清单与宽高/字节/sha256 见 `evidence/MANIFEST.md`；逐状态文本日志见 `docs/checks/ac-states.log`。

## 目录说明

```
src/api/            接口类型与 fetch 客户端（ApiError、统一错误消息）
src/mocks/          MSW handlers（data.ts 种子数据、handlers.ts 路由、browser.ts worker）
src/components/     AppShell、StatusTag、RollbackCard、RollbackDialog
src/components/wizard/  六步向导组件：StepSource / StepUpload / StepMapping / StepPreview /
                        StepCommit / ImportJobPanel / StepReport
src/pages/          ImportListPage、ImportWizardPage、ImportDetailPage
src/lib/            格式化、微路由、状态字典、字段字典、权限上下文、对账图标
tests/              Vitest + Testing Library 组件测试
scripts/            Playwright 截图与状态取证脚本
evidence/           截图与 MANIFEST
docs/checks/        运行日志与 ac-states 文本日志
public/             mockServiceWorker.js、reports/import-report-sample.xlsx（示例对账报告）
```

## 页面与能力

- `/data/imports` 批次列表：批次号前 8 位、来源类型、文件名、状态标签、新增/更新/错误计数、操作人、创建时间；
  按来源类型、状态、创建时间区间筛选；加载骨架、空结果、接口失败重试三种状态。
- `/data/imports/new` 六步向导：来源与空间（前置条件不满足禁止下一步）→ 拖拽上传（20 MB 上限、解析中加载态）→
  工作表与列映射（已匹配/未匹配/缺失必填三栏，缺失必填时下一步禁用）→ 预演（五个计数卡、按动作与问题代码筛选、
  更新行展开字段差异、错误行显示问题代码与中文说明）→ 正式导入（确认弹窗含计数与「跳过错误行」，每 2 秒轮询进度，
  离开页面任务继续）→ 对账报告（通过/失败/跳过图标 + XLSX 下载）。
- `/data/imports/:id` 批次详情：状态时间线、对账报告、回滚入口（原因 + 批次号前 8 位二次确认；超过回滚期限按钮置灰并显示期限）。

## 权限码

| 权限码 | 控制点 | 演示角色 |
| --- | --- | --- |
| `import:upload` | 批次列表「新建导入」、向导入口 | admin、operator |
| `import:commit` | 向导第 5 步「开始导入」 | admin、operator |
| `import:rollback` | 详情页回滚卡片 | 仅 admin |

## 依赖对接点（接入后端时替换 mock）

| 前端调用（src/api/client.ts） | 约定接口 | 说明 |
| --- | --- | --- |
| `getMe(role)` | `GET /api/v1/me` | 身份与权限码，来自 S2-IAM；演示时用 `?role=` 模拟 |
| `getSpaces()` | `GET /api/v1/import-spaces` | 所属空间与前置条件（模板已发布、字典已同步、无进行中批次） |
| `listImports(params)` | `GET /api/v1/imports?sourceType&status&dateFrom&dateTo` | 批次列表 |
| `createImport(body)` | `POST /api/v1/imports` | 建批次，返回 `{id, batchNo}` |
| `uploadImport(id, file)` | `POST /api/v1/imports/{id}/upload`（multipart） | 返回工作表与列建议 |
| `previewImport(id, body)` | `POST /api/v1/imports/{id}/preview` | 必填映射缺失返回 400 MAPPING_INCOMPLETE |
| `commitImport(id, body)` | `POST /api/v1/imports/{id}/commit` | 错误行未跳过返回 422 UNSKIPPED_ERROR_ROWS |
| `getJob(id)` | `GET /api/v1/imports/{id}/job` | 进度轮询（2 秒） |
| `getReport(id)` | `GET /api/v1/imports/{id}/report` | 对账检查项与下载地址 |
| `rollbackImport(id, body)` | `POST /api/v1/imports/{id}/rollback` | 409 表示不可回滚（非已完成/超期/已生成下游凭证） |

替换方式：删除 `src/main.tsx` 中的 `worker.start()`，把 `src/api/client.ts` 的 `/api` 前缀改成网关地址即可；
请求/响应类型集中在 `src/api/types.ts`。工作台外壳（S2-WB）接入时，把 `AppShell` 替换为工作台布局，页面组件无需改动。

## AC 证据位置

| AC | 实现 | 自动化证据 | 截图 |
| --- | --- | --- | --- |
| 1 必填映射未解决时下一步禁用 | StepMapping `disabled={missing.length > 0}` | tests/mapping-step.test.tsx | evidence/03-step3-mapping.png |
| 2 2 秒轮询、完成后进第 6 步 | ImportJobPanel `POLL_INTERVAL_MS = 2000` | tests/job-polling.test.tsx、tests/wizard-flow.test.tsx | evidence/06-step6-report.png |
| 3 批次号前 8 位不匹配禁用 | RollbackDialog `codeMatches` | tests/rollback-dialog.test.tsx | evidence/07-detail-rollback.png |
| 4 无权限不渲染回滚按钮 | ImportDetailPage `canRollback` | tests/detail-rollback.test.tsx | — |
| 5 七张截图 | scripts/screenshots.mjs | evidence/MANIFEST.md | evidence/01..07 |

## 说明

- 仅使用虚构的企业、会员与批次数据；不出现客户名称与真实个人信息。
- 密钥只从环境变量读取；本仓库不含任何密钥，也不引入向境外发送数据的 SDK。
