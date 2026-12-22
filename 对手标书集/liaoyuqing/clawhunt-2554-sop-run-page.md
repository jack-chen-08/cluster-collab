# SOP 执行页：步骤进度、指引与检查项

会员空间平台「知识库与 SOP 工作台」中的 SOP 实例执行页实现。路由 `/sop/runs/:runId`，支持 `?task=<stepId>` 参数定位到指定步骤。

技术栈：React 18 + TypeScript 5.6 + TDesign（tdesign-react 1.10.3），构建与测试用 Vite 5 / Vitest 2。接口全部走本地 mock，不依赖后端、数据库与任何密钥。

## 一、依赖与运行环境

### 环境要求
- Node.js 18 及以上（实测 Node 26.13.1、npm 11.20.0）
- 无需数据库、无需后端服务、无需任何环境变量或密钥

### 安装与运行

```bash
npm install
npm run dev
```

`npm install` 的预期输出末尾为：

```
added 219 packages
```

`npm run dev` 的预期输出：

```
VITE v5.4.11  ready in 598 ms
➜  Local:   http://localhost:5173/
```

浏览器打开本地地址后访问下列三条路由（端口以终端输出为准）：

| 状态 | 路由 | 说明 |
| --- | --- | --- |
| 进行中 | `/sop/runs/run-1001` | 10 个步骤，已完成 4 个，进度 40% |
| 进行中（定位某一步） | `/sop/runs/run-1001?task=step-202` | 直接打开「填写服务范围确认单」 |
| 只读 | `/sop/runs/run-1001` + 非执行人身份 | 见下方「切换登录身份」 |
| 全部完成 | `/sop/runs/run-1002` | 6 个步骤全部完成或跳过，进度 100% |

### 切换登录身份（mock 登录）

页面右上角有一个「演示登录身份（仅 mock）」下拉框，切换即调用 mock 层的 `mockSignIn(userId)`（等价于后端写会话），然后重新拉取实例数据。

可选身份（均为虚构）：`林澄`（执行人，默认）、`周聿`（被委托人）、`许南`（无实例权限的财务专员，用于只读态演示）、`闻笙`（业务对象负责人，非执行人）。

**权限不靠这个下拉框**：它只改变会话身份，能不能操作由服务层 `authorizeWrite()` 判定；页面上的按钮禁用只是体验层，绕过界面直接调用写接口同样会被 403 拒绝（见 `src/mock/service.auth.test.ts`）。

### 构建、类型检查与测试

```bash
npm test              # vitest run，预期 8 个测试文件 / 62 个用例全部通过
npx tsc --noEmit      # 预期无输出、退出码 0
npx vite build        # 预期产物在 dist/，退出码 0
```

## 二、实现要点

### 页面结构
- **顶部**：模板名与版本号（`会员企业入驻服务 SOP` / `v2.3.0`）、实例状态标签、业务对象卡片（名称、负责人、对象类型）、实例进度条（已完成 / 总数 + 百分比 + 六态分布图例）。
- **左侧**：按阶段（4 个阶段）列出全部步骤，每步显示状态图标、步骤编号、标题与截止时间；逾期且未完成的步骤截止时间标红。状态图标同时用**形状 + 颜色 + 文字**区分待办 / 进行中 / 完成 / 跳过 / 受阻 / 取消六种状态，不做单一颜色编码。
- **中间**：当前步骤的富文本指引、检查项（必填项带红色星号）、「开始」「完成本步骤」「标记受阻」三个操作。
- **只读**：当前用户不是执行人或被委托人时，页面上所有操作控件（三个按钮、左侧步骤选择、检查项复选框）全部禁用，并显示只读原因提示条。
- **权限不靠界面**：`src/mock/service.ts` 的 `authorizeWrite()` 是唯一的写操作入口，先判会话（401）、再判成员关系（403）、再判实例终态（409），最后判步骤状态；页面上的按钮禁用只是体验层，绕过界面直接调用写接口同样被拒。页面组件不接收任何身份参数，也不从 URL / localStorage 读取角色。

### 进度口径
- 已完成 = 状态为 `done` 的步骤数 + 状态为 `skipped` 的步骤数（跳过视为处理完毕，计入进度）。
- 百分比 = 四舍五入(已完成 / 总数 × 100)，总数 0 时返回 0，不做除零。
- `blocked` / `cancelled` / `todo` / `in_progress` 不计入已完成。

### 权限模型
- 权限判定集中在 `src/utils/permissions.ts`：`isOperator(run, viewer)` 只比对服务端下发的 `run.executor.id` 与 `run.delegatees[].id`，**不读取 URL 参数、localStorage 或任何前端可改写的位置**，因此改地址栏无法提权。
- `isReadOnly(run, viewer)` 在无权限之外，还把`实例已全部完成`与`实例已取消`两种终态一并判为只读。
- 前端禁用只是体验层。**鉴权在服务层**：`src/mock/service.ts` 的 `authorizeWrite(runId, stepId)` 是所有写接口的唯一入口，依序判 会话(401) → 成员关系(403) → 实例终态(409) → 步骤存在性(404)；即使拿掉界面直接调用 `startStep` / `completeStep` / `toggleChecklistItem`，非执行人一样被拒且数据不变（`src/mock/service.auth.test.ts` 10 个用例覆盖）。接真实后端时，这套校验必须原样落在服务端。
- 页面组件 `SopRunPage` 不接受任何身份入参，也不读 URL / localStorage / 构建期环境变量来决定「我是谁」；身份只来自服务层会话。

### 富文本安全
- 步骤指引以受限 HTML 渲染，渲染前经 `src/utils/sanitize.ts` 白名单清洗：只保留 `h3/h4/p/ul/ol/li/strong/em/code/br/table/thead/tbody/tr/th/td/blockquote/span/div` 与 `class` 属性，剥离脚本、事件属性、内联样式、iframe 与外部链接。指引即使被模板维护人写入恶意内容也不会在浏览器执行。

## 三、Mock 对接点

页面只通过 `src/mock/service.ts` 取数与写数，接入真实后端时替换该文件的实现即可，组件无需改动。这一层同时承担鉴权（`authorizeWrite()`：先判会话 401、再判成员关系 403、再判实例终态 409），因此换后端时权限校验依旧在服务端完成。逐条对接点如下（同时见 `mock-api.example.ts`，那里是可直接替换的 fetch 版本）：

| # | 函数（src/mock/service.ts） | 建议的真实接口 | 方法与返回 |
| --- | --- | --- | --- |
| 1 | `fetchViewer()` | `/api/v1/auth/session` | GET，返回服务端认定的当前登录人；未登录返回 401 |
| 2 | `fetchRunDetail(runId)` | `/api/v1/sop/runs/{runId}` | GET，返回 `{ run, viewer, serverTime }`；`viewer` 由服务端会话决定，页面不接受任何身份入参 |
| 3 | `startStep(runId, stepId)` | `/api/v1/sop/runs/{runId}/steps/{stepId}/start` | POST，返回更新后的 `run`；非执行人 403 |
| 4 | `completeStep(runId, stepId)` | `/api/v1/sop/runs/{runId}/steps/{stepId}/complete` | POST，服务端再次校验必填检查项，未勾齐返回 422；非执行人 403 |
| 5 | `toggleChecklistItem(runId, stepId, itemId, checked)` | `/api/v1/sop/runs/{runId}/steps/{stepId}/checklist/{itemId}` | PATCH，返回更新后的 `run`；非执行人 403 |
| 6 | `blockStep`（页面「标记受阻」按钮当前只弹提示，待接） | `/api/v1/sop/runs/{runId}/steps/{stepId}/block` | POST，body 含受阻原因；见 `mock-api.example.ts` |

写接口统一的错误语义（mock 层已按此实现，真实后端照此返回即可）：`401` 未登录、`403` 非执行人且非被委托人、`404` 实例或步骤不存在、`409` 实例已终态或步骤状态不允许该操作、`422` 必填检查项未勾齐。

mock 数据全部是虚构测试数据（`src/mock/data.ts`）：会员企业名与人名均为编造，不含任何真实企业或个人信息，交付物中不出现客户名称。

### 依赖的其它工单
本单依赖 **S2-WB（工作台前端框架）**。当前实现未导入该工单的任何包，路由、布局外壳与样式均在本仓库内自洽：`src/App.tsx` 里只注册了 `/sop/runs/:runId` 一条路由，接入工作台外壳时把该路由挂到 S2-WB 的路由表下、并把 `BrowserRouter` 换成外壳提供的路由实例即可，页面组件本身不改。

## 四、验收标准逐条复现

### AC1：进行中、只读、全部完成三种状态各有截图

三张截图均由 `npm run dev` 启动的真实页面用浏览器整页截图得到，位于 `docs/screenshots/`：

| 证据文件 | 路由 | 画面里的关键值 |
| --- | --- | --- |
| `docs/screenshots/01-in-progress.png` | `/sop/runs/run-1001?task=step-202` | 模板 `会员企业入驻服务 SOP` v2.3.0；业务对象「岚屿智能装备（虚构）」负责人「闻笙」；「已完成 4 / 总数 10」40%；左侧 10 步覆盖完成/跳过/进行中/待办/受阻/取消六态；中间为「填写服务范围确认单」的富文本指引、三项检查项（两项带红 `*`）、提示「还有 2 项必填检查项未勾选」，启用的「标记受阻」与被禁用的「完成本步骤」 |
| `docs/screenshots/02-readonly.png` | 同路由，右上角切换登录身份为「许南 · 财务专员（无实例权限）」 | 多出黄色只读条「当前用户「许南」不是该 SOP 实例的执行人或被委托人，页面为只读状态，不可执行任何操作。」；三个按钮与检查项复选框全部灰掉 |
| `docs/screenshots/03-completed.png` | `/sop/runs/run-1002` | 模板 `会员季度服务复盘 SOP` v1.8.2；「已完成 6 / 总数 6」100%；只读条「该 SOP 实例已全部完成，页面为只读状态。」；三个按钮全部禁用 |

机器可读的同值记录见 `docs/checks/ac-evidence.log`（每条 AC 对应的测试名、通过数与截图文件名一一列出）。

### AC2：非执行人打开时所有操作按钮不可用（单元测试）

- 测试文件：`src/pages/SopRunPage.readonly.test.tsx`（8 个用例）+ `src/mock/service.auth.test.ts`（10 个用例）
- 复现步骤：`npm test -- src/pages/SopRunPage.readonly.test.tsx`；界面上打开 `/sop/runs/run-1001` 后把右上角身份切到「许南」
- 应看到：主用例「无关用户打开进行中实例：页面标记 readonly，所有操作控件均不可用」收集页面上全部带 `data-action` 的控件与检查项复选框，断言启用数量为 0；另有反向对照用例断言执行人与被委托人打开同一实例时控件可用，证明只读判定不是恒真。
- 除界面禁用外，`service.auth.test.ts` 绕过页面直接调用 `startStep` / `completeStep` / `toggleChecklistItem`，断言非执行人一律 403、且数据未被改动（`step-202` 仍为 `in_progress`）；未登录 401；已完成实例对执行人也拒绝写入（409）。即权限校验在服务层，不依赖按钮禁用。
- 一处实现细节值得说明：TDesign 的 `Button` 在 `disabled` 时会把 `<button>` 渲染成 `<div>`（带 `disabled` 属性与 `t-is-disabled` 类），因此断言不能只用 `HTMLButtonElement.disabled`，否则恰好漏掉被禁用的那批控件。`src/test-utils.tsx` 的 `isControlDisabled()` 统一按属性与类名判定。

### AC3：必填检查项未勾选时「完成」按钮不可点（单元测试）

- 测试文件：`src/pages/SopRunPage.checklist.test.tsx`（6 个用例）
- 复现步骤：打开 `/sop/runs/run-1001?task=step-202`，观察「完成本步骤」为禁用且下方提示「还有 2 项必填检查项未勾选」；逐个勾选两项必填后按钮转为可点，点击后进度从 4 变 5
- 覆盖的用例：两项必填未勾选时禁用、只勾一项仍禁用、只勾非必填项仍禁用、勾齐后转为可点并可推进进度、未开始的待办步骤不能直接完成（必须先「开始」）

### 附加覆盖：状态图标六态与进度条计算

- `src/components/StatusIcon.test.tsx`（8 个用例）：六种状态逐一渲染图标 + 文字，六种标签与颜色两两不同
- `src/utils/progress.test.ts`（10 个用例）：完成/跳过/进行中/受阻/取消/待办各自计数、合计等于总数、跳过计入已完成、百分比四舍五入、空实例不除零
- `src/utils/permissions.test.ts`（7 个用例）：执行人、被委托人、负责人、无关人员、未登录、已完成实例、移除被委托人七种情形
- `src/utils/sanitize.test.ts`（5 个用例）：清洗保留排版标签、剥离脚本/事件属性/内联样式/iframe/外链
- `src/pages/SopRunPage.render.test.tsx`（8 个用例）：顶部信息、阶段分组、六态图标、截止时间、富文本与检查项渲染、`?task=` 定位、100% 进度、实例不存在时的错误页

## 五、实测数字

以下数字均为本机真实跑出的结果，原始输出在 `docs/checks/`：

| 项目 | 数值 | 证据文件 |
| --- | --- | --- |
| 测试文件数 | 8 | `docs/checks/test.log` 第「Test Files 8 passed (8)」行 |
| 测试用例数 | 62（全部通过，0 失败） | `docs/checks/test.log` 第「Tests 62 passed (62)」行 |
| 单元测试退出码 | 0 | `docs/checks/test.log` 末行 `TEST_EXIT=0` |
| 单元测试耗时 | 35.95s（transform 12.65s / collect 85.28s / tests 2.45s） | `docs/checks/test.log` |
| `tsc --noEmit` 退出码 | 0（无错误输出） | `docs/checks/tsc.log` 末行 `TSC_EXIT=0` |
| `vite build` 退出码 | 0（构建 35.28s） | `docs/checks/build.log` 末行 `BUILD_EXIT=0` |
| 构建产物 | JS 417.99 kB（gzip 134.45 kB）、CSS 119.91 kB（gzip 13.56 kB）、HTML 0.40 kB，dist 合计 542,922 字节 | `docs/checks/build.log` |
| 截图数量 | 3 张 PNG（139,599 / 145,176 / 99,741 字节） | `docs/screenshots/` |
| 干净克隆复跑 | npm install / npm test / tsc / vite build 四条退出码均为 0 | `docs/checks/clean-clone.log` |

## 六、目录结构

```
src/
├─ App.tsx                     路由注册（/sop/runs/:runId）
├─ main.tsx                    入口，引入 TDesign 主题样式
├─ types.ts                    SOP 实例 / 阶段 / 步骤 / 检查项 / 身份类型
├─ components/
│  ├─ RunHeader.tsx            顶部：模板与版本、业务对象卡片、进度条
│  ├─ StepList.tsx             左侧：按阶段的步骤列表（六态图标 + 截止时间）
│  ├─ StepDetail.tsx           中间：指引、检查项、操作按钮（只读时全禁用）
│  └─ StatusIcon.tsx           六态状态图标
├─ pages/SopRunPage.tsx        执行页容器：取数、渲染、操作编排（不接收身份入参）
├─ mock/
│  ├─ data.ts                  虚构测试数据（两个实例、四个身份）
│  ├─ service.ts               mock 服务层 = 后端对接点 + 鉴权（authorizeWrite）
│  └─ service.auth.test.ts     服务层鉴权用例：非执行人写操作 401/403/409/422
├─ utils/
│  ├─ permissions.ts           执行人 / 被委托人 / 只读判定
│  ├─ progress.ts              进度计算与当前步骤定位
│  ├─ status.ts                六态元数据（标签、颜色、是否计入完成）
│  ├─ sanitize.ts              富文本白名单清洗
│  └─ time.ts                  时间格式化与逾期判定
└─ styles/app.css              页面样式
docs/
├─ screenshots/                三张验收截图
└─ checks/                     测试、类型检查、构建的原始输出
mock-api.example.ts            真实后端 fetch 版对接示意（不参与构建）
```

## 七、已知边界

- 「标记受阻」按钮当前只弹出一条提示，接口见上文对接点 5，属未接后端的功能位，不影响本次三条验收标准。
- 指引富文本为只读渲染，未实现模板端的富文本编辑器（不在本单范围）。
