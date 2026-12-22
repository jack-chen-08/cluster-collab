# 合同核对任务列表页 /doc/contracts

会员空间平台 · 文档自动化模块的前端页面：五个 Tab 的任务列表、筛选、识别进度轮询、上传队列与行操作权限。
React 18 + TypeScript + TDesign，全部接口由内置 mock 提供，**不需要后端、数据库与任何密钥**即可运行与取证。

## 运行环境

- Node.js 20 及以上（实测 Node 26.13.1）
- npm 10 及以上（实测 npm 11.20.0）
- 无需 Python、数据库、Redis 或任何外部服务；页面不引入任何向境外发送数据的第三方 SDK。

## 安装与启动

```bash
npm install          # 安装依赖（约 260 个包，1 分钟）
npm run dev          # 开发服务器，默认 5173 端口
npm run build        # 产出 dist/
npm run preview      # 预览构建产物，默认 4173 端口
```

启动后访问页面路由：

- `/doc/contracts` —— 合同核对任务列表（默认 Tab：待核对）
- `/doc/contracts/:id/review` —— 「开始核对」的跳转目标（核对画布由后续工单提供）

演示用查询参数（只影响 mock 与展示，不改业务逻辑）：

| 参数 | 作用 |
| --- | --- |
| `?tab=pending\|reviewing\|confirmed\|rejected\|failed` | 直接打开指定 Tab |
| `?caps=noassign` | 以「无分派权限」的 mock 用户渲染（分派按钮不渲染） |
| `?caps=readonly` | 以「只读」的 mock 用户渲染 |
| `?now=2026-11-28T10:00:00+08:00` | 固定时钟，让等待时长与 SLA 三档可复现 |

## 复跑验证

```bash
npm run typecheck    # tsc --noEmit
npm test             # vitest run，5 个测试文件
npm run build        # vite build
node scripts/screenshots.mjs   # Playwright 重出 docs/screenshots/ 下全部截图
npm run checks       # 上面四步串起来跑，原始输出写 docs/checks/
```

截图的完整流程（尤其是轮询停止那张）需要等满 5 分钟，因此 `npm run checks` 整条链路约 8 分钟。

## 接口契约（mock 与真实后端共用同一结构）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/doc/contracts?tab&from&to&assignee&has_blocking&q&page` | 列表，返回 `{items,total}` |
| GET | `/api/doc/contracts/summary` | 五个 Tab 的计数，切 Tab 不重复请求 |
| GET | `/api/doc/contracts/{id}/job` | 识别进度快照 `{status,stage,progress,error_code}` |
| POST | `/api/doc/contracts/{id}/assign` | body `{assignee_id}` |
| POST | `/api/doc/contracts/{id}/claim` | 领取 |
| POST | `/api/doc/contracts/{id}/retry` | 重新识别（仅识别失败） |
| GET | `/api/doc/contracts/{id}/download` | 返回 `{url}` 签名地址，10 分钟有效 |
| POST | `/api/doc/contracts/upload` | multipart 单文件；201 成功，413 / 415 / 409 为错误 |
| GET | `/api/me/capabilities` | 返回 `{codes:[]}` |
| GET | `/api/org/members/search?q` | 返回 `{items:[{id,name,has_contract_perm}]}` |

行数据字段：`id, file_name, file_size, uploader_name, uploaded_at, status, stage, progress, red_fields, total_fields, assignee, assigned_at, job_id, blocking_count, error_code`。

### 对接点（本单只做前端，接口先按要求用 mock）

- 列表、角标、进度轮询按 DOC-003 的结构实现；上传与错误码按 DOC-008；分派与权限按 DOC-024。
- 切到真实后端只需把 `src/app/api-context.tsx` 里的 `createMockApi()` 换成 `createHttpApi(基地址)`，页面与测试代码不改。
- 真实接口未就绪前，`src/mocks/api.ts` 是唯一的数据来源，所有筛选、分派、领取、重试、上传都在浏览器内存里完成。

## 轮询停止语义

- 只有 `status=reviewing` 且带 `job_id` 的行参与轮询；多个行由**一个** `setInterval` 汇总，5 秒一轮。
- **最多 60 轮**（300000ms）。计数按轮次而不是请求数；达到上限即 `clearInterval`，不再发任何请求。
- 停止后表格上方出现提示「仍在处理中，请稍后手动刷新」与「刷新」按钮；点击后计数归零并重新发起。
- 行进入终态（已确认 / 已驳回 / 识别失败）即从轮询集合移除，全部终态自动停止。
- `document.hidden` 为真时跳过该轮（不发请求、不计轮次），页面恢复可见时立即补一次。

## SLA 阈值表

| 等待时长 | 等级 | 颜色 | 等待时长起算点 |
| --- | --- | --- | --- |
| 0 ≤ t ≤ 4h | 正常 | 灰 | 待核对：`uploaded_at` |
| 4h < t ≤ 8h | 即将超时 | 橙 | 核对中：`assigned_at` |
| t > 8h | 已超时 | 红 | 其余状态不计 |

标签同时给颜色与文字，不靠颜色单独传达状态；等待时长超过 24 小时显示「1 天 2 小时」。

## 错误码文案映射

| 状态码 | 文案 |
| --- | --- |
| 413 | 文件超过 50MB，请压缩或拆分后重试 |
| 415 | 不支持的文件格式，仅支持 PDF、Word、JPG、PNG |
| 409 | 同名文件已存在，如需重新识别请先在列表中删除旧记录 |

映射集中在 `src/lib/errors.ts`，测试与界面引用同一常量。提交前本地先校验扩展名与体积给即时提示，服务端返回的 413/415/409 仍按上表兜底。

## 目录

```
src/
  app/            路由与接口注入
  components/     Tab 角标、筛选栏、表格、上传弹窗、分派弹窗、SLA 标签
  hooks/          useJobPolling（轮询）、useUploadQueue（上传队列）
  lib/            类型、错误码映射、SLA、阶段文案、格式化、时钟
  mocks/          虚构数据与内存版接口
  pages/doc/contracts/  列表页与核对承接页
tests/            Vitest 用例与替身
scripts/          静态服务、截图、一键复核
docs/screenshots/ 交付截图
docs/checks/      复跑日志
```

## 截图

全部截图为 1440×1000 视口、2 倍像素密度，时间用 `?now=` 固定为 2026-11-28 10:00（东八区）。

### 五个 Tab（角标与 mock 数据一致）

**待核对，角标 9**

![待核对 Tab](docs/screenshots/01-tab-pending.png)

**核对中，角标 6**

![核对中 Tab](docs/screenshots/02-tab-reviewing.png)

**已确认，角标 5**

![已确认 Tab](docs/screenshots/03-tab-confirmed.png)

**已驳回，角标 3**

![已驳回 Tab](docs/screenshots/04-tab-rejected.png)

**识别失败，角标 3**

![识别失败 Tab](docs/screenshots/05-tab-failed.png)

### 上传错误文案

**415：不支持的文件格式，仅支持 PDF、Word、JPG、PNG**

![上传 415](docs/screenshots/06-upload-415.png)

**409：同名文件已存在，如需重新识别请先在列表中删除旧记录**

![上传 409](docs/screenshots/07-upload-409.png)

### 补充证据

**无 `doc.contract.assign` 权限：操作列只有开始核对 / 领取 / 下载原件，分派按钮数量 0**

![无分派权限](docs/screenshots/08-no-assign-permission.png)

**轮询 60 轮后停止：表格上方提示「仍在处理中，请稍后手动刷新（已轮询 60 次）」与刷新按钮**

![轮询停止](docs/screenshots/09-poll-stopped.png)

## 测试覆盖

| 文件 | 覆盖 |
| --- | --- |
| `tests/list.test.tsx` | 五个 Tab 角标与 mock 数据一致、切 Tab 行数一致、九列表头 |
| `tests/polling.test.tsx` | 5000ms 首轮、60 轮 300000ms、第 65 轮后请求数不变、停止提示与刷新归零、终态移除 |
| `tests/upload.test.tsx` | 415 / 409 / 413 文案逐字、本地校验、失败不打断其余 |
| `tests/permission.test.tsx` | 无 `doc.contract.assign` 时分派按钮不渲染、有权限时可打开分派弹窗 |
| `tests/sla.test.ts` | SLA 三档边界（4h / 8h 恰好等于）、等待时长格式、错误码映射、文件名兜底 |

## 数据与保密

仓库内所有合同名、人名、机构名均为虚构测试数据，不含任何真实企业或个人身份信息，也不出现客户名称。配置与凭证一律从环境变量读取，本仓库不含任何凭证常量。
