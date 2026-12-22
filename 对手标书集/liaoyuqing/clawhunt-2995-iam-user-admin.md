# 会员空间平台 · 工作台员工管理（S2-IAM-020）

面向平台运营人员的员工账号治理工作台：员工列表（筛选、分页、状态流转）、员工详情（基本信息、按会所分组的角色、最近登录事件、有效会话）、角色分配弹窗（会所级角色强制选会所、可选到期日、必填原因、授予系统管理员时走 TOTP 二次验证）。写操作按钮完全由后端权限点驱动。

- 前端：React 18 + TypeScript 5 + TDesign React + Vite
- 接口：MSW 2 全量 mock，覆盖 403 / 409 / step_up_required / invalid_step_up
- 测试：Vitest + Testing Library（40 条组件测试，8 个文件）
- 取证：Playwright 真实浏览器截图与录屏，14 项产物在 `evidence/`

## 1. 技术栈与版本

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| react / react-dom | 18.3.1 | 视图层 |
| react-router-dom | 6.30.1 | 路由（/admin/users、/admin/users/:id） |
| tdesign-react | 1.19.0 | 表格、抽屉、弹窗、标签、日期选择等组件 |
| tdesign-icons-react | 0.6.12 | 图标 |
| vite | 7.3.8 | 开发与构建 |
| typescript | 5.9.3 | 类型检查 |
| msw | 2.15.0 | 接口 mock（Service Worker 拦截） |
| vitest | 4.1.12 | 测试运行器 |
| @testing-library/react | 16.3.3 | 组件测试 |
| jsdom | 27.4.0 | 测试 DOM 环境 |
| playwright | 1.65.2 | 截图 / 录屏取证 |

Node 18 及以上（本机实测 Node 26.13.1、npm 11.20.0）；包管理器 npm 或 pnpm 均可。

## 2. 目录结构

```text
app
├─ src
│  ├─ api            # 接口适配层：client.ts（唯一对接点）、types.ts、validation.ts、permissions.ts
│  ├─ auth           # PermissionContext：启动即拉取 /api/iam/me/permissions
│  ├─ components     # AppShell、StatusTag、InviteDrawer、ConfirmActionDialog、RoleAssignDialog
│  ├─ mocks          # db.ts（虚构数据与业务规则）、handlers.ts（MSW 处理器）、browser.ts、server.ts、totp.ts
│  ├─ pages          # UserListPage、UserDetailPage
│  ├─ utils          # format.ts：状态元数据、手机号脱敏、时间格式化
│  ├─ App.tsx / main.tsx / styles.css
├─ tests             # 7 个测试文件 + fixtures + helpers + setup
├─ scripts           # screenshots.mjs：真实浏览器取证
├─ evidence          # 截图与录屏产物
├─ docs/checks       # 测试、类型检查、构建、截图运行日志与 AC 状态表
└─ public            # mockServiceWorker.js（MSW 生成）
```

## 3. 安装依赖

仓库内含 `package-lock.json`（lockfileVersion 3，252 个依赖条目），按 lock 安装保证可复现：

```bash
npm ci
```

预期输出：`added 240 packages`，命令退出码为 0；`node_modules/`、`.cache/`、`dist/` 已在 `.gitignore` 中忽略，不会进入仓库。

若需要在没有 lock 的历史快照上安装，可退回 `npm install --cache <本地缓存目录>`。

## 4. 启动与构建

```bash
npm run dev        # 开发服务器，默认端口 5173，控制台输出 Local 地址
npm run build      # 类型检查 + 生产构建，产物 dist/
npm run preview    # 预览生产构建，默认端口 4173
```

预期输出：`dev` 启动后打印 Vite 就绪横幅与访问地址；`build` 打印 `✓ built in ...` 并以退出码 0 结束（仅有 TDesign 整包导致的 chunk 体积提示，不是错误）。

访问 `/admin/users` 为员工列表，`/admin/users/:id` 为员工详情；根路径 `/` 自动跳转到列表。

### 只读权限档位

演示「无 iam.user.manage 权限」的形态改为**运行时从环境变量读取**，不需要单独构建，也不再提供 `build:readonly`：

```bash
VITE_PERMISSION_PROFILE=readonly npm run dev          # macOS / Linux
set VITE_PERMISSION_PROFILE=readonly && npm run dev   # Windows cmd
```

未设置时 mock 下发 `iam.user.read + iam.user.manage + iam.role.assign` 全权限；设为 `readonly` 时只下发 `iam.user.read`，页面隐藏全部写操作。Vite 在构建期把 `VITE_*` 内联进产物，这仍是「从环境变量读取」的官方机制。

全部可配置项都是 `VITE_*` 环境变量，仓库只提供 `.env.example` 说明变量名，不提交任何 `.env` 文件。

### 列表页列清单

列表列顺序：登录名、姓名、手机号（脱敏，`138****0001`）、主会所、角色、状态、最后登录时间、操作。时间统一按 `YYYY-MM-DD HH:mm` 展示；从未登录过的账号（如邀请中员工）显示「从未登录」，不显示空白或占位符。

## 5. 接口契约与对接点

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/iam/me/permissions` | 当前操作者的权限点，决定全部写操作按钮的可见性 |
| GET | `/api/iam/users` | 列表查询：status、siteId、roleCode、keyword、page、pageSize |
| GET | `/api/iam/users/{id}` | 员工详情（含角色授予、登录事件、有效会话） |
| GET | `/api/iam/sites`、`/api/iam/roles` | 会所字典、角色字典 |
| POST | `/api/iam/users/invitations` | 邀请员工 |
| POST | `/api/iam/users/{id}/status` | 停用 / 启用（必须带原因） |
| POST | `/api/iam/users/{id}/password-resets` | 重置密码 |
| POST | `/api/iam/users/{id}/unlock` | 解除锁定 |
| POST | `/api/iam/users/{id}/sessions/revoke` | 强制下线 |
| POST | `/api/iam/users/{id}/roles` | 分配角色（授予系统管理员需 `X-Step-Up-Token` 头） |
| DELETE | `/api/iam/users/{id}/roles/{grantId}` | 撤销角色 |

**对接真实后端时只改一处**：`src/api/client.ts` 顶部的 `API_BASE`（默认同源、由 `VITE_IAM_API_BASE` 覆盖）与 `request()`。页面与组件全部通过 `iamApi` 调用，不直接写请求。

错误约定：后端返回非 2xx 时按 `{ code, message }` 解析为 `ApiError`，页面统一展示 `message`。已对齐的错误码：`forbidden`（403 缺权限）、`login_name_taken`（409 登录名重复）、`role_exists`（409 重复授予）、`invalid_state`（409 状态不允许解除锁定）、`last_sys_admin`（409 不能撤销最后一名系统管理员）、`step_up_required`（403 需要二次验证）、`invalid_step_up`（403 验证码错误）、`validation_failed`（400 字段校验）。

## 6. mock 与演示数据

- `src/mocks/db.ts`：45 名虚构员工、4 个虚构会所、6 个角色（系统级 / 会所级 / 组织级）；登录名、姓名、手机号、登录事件 IP 全部为虚构数据，手机号在界面一律脱敏展示。
- `src/mocks/handlers.ts`：与真实后端同构的校验与错误码，包含权限校验（无 `iam.user.manage` 的写接口一律 403）。会所筛选按员工主会所匹配，角色筛选按当前持有的角色授予匹配。
- `src/mocks/totp.ts`：**只读**运行时 `VITE_MOCK_TOTP`（6 位数字），未配置或格式非法即返回未配置，mock 返回 403 `step_up_unavailable`（「演示环境未配置 TOTP 通道」），授权不写入；src 中不含任何验证码字面量，也不回落默认码。测试的确定性来自 `tests/fixtures/demo-totp.ts` 夹具 + `tests/setup.ts` 的 `vi.stubEnv` 注入，不依赖 `.env`。
- mock 启用边界：`main.tsx` 只在 `import.meta.env.DEV` 或显式 `VITE_MOCK=on` 时注册 Service Worker。默认 `npm run build` 的生产产物不注册 mock 拦截层（Service Worker 不启动）；以 `VITE_MOCK=on` 构建时页面顶部显示演示横幅（说明验证码由运行时环境变量注入、生产由后端下发并校验）并在控制台告警，避免误带到预发环境。
- 关闭 mock 对接真实后端：用默认生产构建（或 `VITE_MOCK=off`）且不配置 `VITE_MOCK_TOTP`，再设置 `VITE_IAM_API_BASE`。

## 7. 校验规则前后端共用

`src/api/validation.ts` 是唯一规则来源：登录名 4–20 位字母/数字/点/下划线、姓名 2–20 字、手机号 `1[3-9]` 开头 11 位。邀请表单在提交前本地校验，mock 后端收到请求后再次调用同一份 `validateInvite`，保证前端提示与后端拒绝理由一致。

## 8. 测试

```bash
npm run test                                   # 全部组件测试
node node_modules/vitest/vitest.mjs run tests/permissions.test.tsx   # 只跑某个文件
```

覆盖：列表渲染、列清单与筛选分页（10，含手机号/最后登录时间/从未登录、会所/角色/关键字筛选）、权限可见性与 403（4）、AC3 专项组件测试（`tests/permission.test.tsx` 3 条：只读列表页 7 个写操作控件全不在 DOM、全权限对照组全部渲染、只读详情页无分配与撤销）、角色分配与 TOTP 重试（7，含 AC2 与「未配置 TOTP 通道」分支）、TOTP 夹具与解析（`tests/totp.test.ts` 3）、详情页与撤销最后一名管理员 409（7，含 AC4）、邀请表单校验与重复登录名（5）、测试端 MSW 链路自证（`tests/setup-self.test.ts` 1），合计 40 条。

TOTP 可复现机制：`tests/setup.ts` 通过 vitest 的 `setupFiles` 注册，在 `beforeAll` 里执行 `vi.stubEnv('VITE_MOCK_TOTP', FIXTURE_TOTP)`；Vitest 的 `vi.stubEnv` 会同时改写 `process.env` 与 `import.meta.env`，因此测试运行时 `import.meta.env.VITE_MOCK_TOTP` 读到的就是 `tests/fixtures/demo-totp.ts` 里的夹具值，不依赖任何 `.env` 文件或 shell 变量。`tests/totp.test.ts` 第一条用例直接断言 `import.meta.env.VITE_MOCK_TOTP === FIXTURE_TOTP`，这条断言本身就是零配置可复现的证据。

生产源码不含任何 6 位验证码字面量：`src/mocks/totp.ts` 只读 `VITE_MOCK_TOTP`，未配置或格式非法时返回未配置，mock 走 403 `step_up_unavailable`，不回落默认码。

## 9. 截图与录屏取证

```bash
npm run build && npm run shots
```

`scripts/screenshots.mjs` 要求运行前注入 6 位 `VITE_MOCK_TOTP`（脚本只校验格式并透传，仓库源码不含该值；例如 PowerShell `$env:VITE_MOCK_TOTP='<运行时注入>'` 后执行，或写进 gitignore 的 `.env.local`），先以 `vite build --mode demo --outDir dist-demo` 构建演示包（显式 `VITE_MOCK=on`，输出到 gitignore 的 dist-demo，绝不覆盖生产 dist，运行结束删除），再自行拉起预览服务（端口 4173，按需用 `SHOT_PORT` 覆盖），用 Playwright Chromium 打开页面、触发真实交互并将结果写入 `evidence/`，最后经 ffmpeg 转 mp4。除主列表与 AC1 四种状态外，脚本还会拍 `ac1-site.png`（会所筛选）、`ac1-role.png`（角色筛选）、`ac1-keyword.png`（关键字筛选），并在拍摄前断言对应计数文案；AC3 另以 `VITE_PERMISSION_PROFILE=readonly` 单独构建演示包、拍 `ac3-readonly-list.png` / `ac3-readonly-detail.png`，拍摄前断言写操作控件选择器命中数为 0，随后删除临时构建目录。运行日志与产物清单见 `docs/checks/screenshots-run.log`、`docs/checks/screenshots.json`；ffmpeg 不可用时脚本保留 webm 并在日志中说明。

生产产物卫生检查（不需要浏览器）：`npm run build && npm run hygiene` 扫描 dist，断言夹具验证码、MSW worker、`setupWorker` 与 `step_up` 授权逻辑均 0 命中，输出 `docs/checks/hygiene.log`，命中非 0 时退出码 1。

截图是唯一需要浏览器的步骤：首次运行前执行 `npx playwright install chromium`（或让 Playwright 使用本机已装的 Edge / Chromium）。`npm ci`、`npm run test`、`npx tsc --noEmit`、`npm run build` 均不需要浏览器，可在离线 CI 完成；`evidence/` 下的 14 项产物已随仓库提交，离线环境可直接查看，不需要重新截图。

## 10. 证据对照

| 验收项 | 证据文件 |
| --- | --- |
| AC1 四种状态标签 | `evidence/ac1.png`、`evidence/ac1-invited.png`、`evidence/ac1-active.png`、`evidence/ac1-locked.png`、`evidence/ac1-disabled.png` |
| 状态 / 会所 / 角色 / 关键字筛选 | `evidence/ac1-site.png`、`evidence/ac1-role.png`、`evidence/ac1-keyword.png`、`tests/user-list.test.tsx` |
| 列表列清单与最后登录时间 | `evidence/ac1.png`、`tests/user-list.test.tsx` |
| AC2 TOTP 二次验证后重试成功 | `evidence/ac2.png`、`evidence/ac2-success.png`、`evidence/ac2-record.mp4`、`tests/role-assign.test.tsx`、`docs/checks/ac2-test-output.txt` |
| AC3 无权限不显示写操作按钮 | `tests/permission.test.tsx`（主证据）、`tests/permissions.test.tsx`、`docs/checks/ac3-test-output.txt`、`evidence/ac3-readonly-list.png`、`evidence/ac3-readonly-detail.png` |
| AC4 撤销最后一名系统管理员 409 | `evidence/ac4.png`、`tests/user-detail.test.tsx`、`docs/checks/ac4-test-output.txt` |
| 汇总状态表 | `docs/checks/ac-states.log` |

## 11. 数据与合规

- 全部数据为虚构：人名、登录名、手机号、会所均不对应任何真实个人或企业。
- 无金额字段；平台其他模块的金额约定为「以分存整数、展示时千分位」，本模块不涉及。
- 不引入任何向境外发送数据的第三方 SDK；不读取本机环境信息。
- 手机号在列表与详情均脱敏（前 3 位 + 四位星号 + 后 4 位）。

## 12. 已知限制

- 接口为 MSW mock：真实后端就绪后按第 5 节替换 `API_BASE` 并移除 mock 启动即可，页面无需改动。
- 二次验证为演示实现：mock 只模拟 `step_up_required` 与重试；验证码只从运行时 `VITE_MOCK_TOTP` 读取，未配置即返回 `step_up_unavailable`，源码与 mock 不保存、不回落任何验证码。真实环境由后端下发挑战并校验 TOTP，前端不做本地校验。
- 登录事件与有效会话为只读展示，跨页查询与导出不在本次范围。
