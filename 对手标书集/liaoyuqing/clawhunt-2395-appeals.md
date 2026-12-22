# 会员空间平台 · 撞单申诉提交与主管裁决（/sales/appeals）

顾问在销售工作台提交撞单申诉（证据说明 + 附件），主管与会所负责人在「待裁决」页左右对比双方线索后裁决。工程为 React 18 + TypeScript + TDesign React + Vite，默认走内置 mock（可切成真实网关）。

## 1. 快速开始

```bash
npm install          # Node 20+，依赖已锁版本
npm run dev          # 开发服务器，默认 http://127.0.0.1:5173
npm run build        # tsc --noEmit + vite build，产物在 dist/
npm test             # 组件/单元测试（vitest + jsdom）
npm run verify       # 测试 + 生成 docs/checks/ac-states.log
npm run shots        # 构建后由脚本起静态服务器，截取 docs/screenshots/*.png 并断言
```

页面入口固定为 `/sales/appeals`，角色与初始状态通过 URL 参数切换（便于演示与截图）：

| 参数 | 取值 | 说明 |
| --- | --- | --- |
| `role` | `advisor`（默认）/ `supervisor` / `owner` | 顾问视角 / 主管视角 / 会所负责人视角 |
| `matched_lead_id` | 线索编号，如 `L-4101` | 打开「发起申诉」表单并自动带出被撞线索 |
| `open` | 申诉单号，如 `AP-2401` | 直接打开该单的裁决抽屉 |
| `tab` | `collision`（默认）/ `duplicate` | 待裁决页默认 Tab |

示例：`/sales/appeals?role=supervisor&open=AP-2402`。

## 1.1 安全边界（前端只做体验，判定权在网关）

本工程是前端交付，所有准入判定都在网关侧再判一次；页面上的校验只负责让用户在提交前看到原因，不能当作授权或数据边界：

| 环节 | 前端做什么 | 网关必须做什么 |
| --- | --- | --- |
| 身份 | **不发送任何身份头**：真实适配器只带 `Content-Type`，请求 `credentials: "include"` 让会话 Cookie 生效 | 以会话解析操作人与角色；越权返回 403，不依赖前端置灰 |
| 附件 | 逐文件判名额/大小/类型，给逐条原因 | 重新判名额、大小与 MIME，并按内容嗅探；保存前做病毒扫描与去重 |
| 证据说明 | 少于 20 字禁用提交 | 重新校验长度与敏感词 |
| 裁决 | 未填 10 字意见禁用「确认裁决」；负责人视角只读 | 校验角色（仅主管与会所负责人）、意见长度与状态机（同一单只能裁决一次） |
| 数据范围 | 列表查询只带 `scope=mine` | 按会话的 org/site 过滤，未授权返回空集或 403 |

CSP 分两处：`index.html` 的 meta 覆盖可加载资源类指令（`default-src 'self'`、`object-src 'none'`、`base-uri 'self'`、`form-action 'self'`；`img-src` 允许 `blob:` 仅用于本机选中文件的缩略图预览，组件在移除附件与卸载时调用 `URL.revokeObjectURL` 释放）；`frame-ancestors` 按规范只能由响应头下发（meta 中的 `frame-ancestors` 与 `sandbox` 都会被浏览器忽略），因此 `vite.config.ts` 的预览服务器在每个响应上带出完整策略与 `X-Content-Type-Options: nosniff`、`Referrer-Policy: same-origin`、`Cross-Origin-Opener-Policy: same-origin`。

生产部署：静态站点托管在客户自有云上，静态仓库自身无法下发响应头，因此随仓库交付 `deploy/nginx-csp.conf`（nginx / 网关片段，`add_header ... always` 让错误响应也带这些头），由运维在静态站点响应上带出，内容与 `vite.config.ts` 的 `SECURITY_HEADERS` 逐字一致；`npm run selftest` 会校验该文件存在、含 `frame-ancestors 'none'` 与 `nosniff`、不含 `unsafe-eval`，并校验预览头与生产配置里的 CSP 字符串完全相同。

**为什么不下发 `sandbox`**：页面用会话 Cookie 鉴权（请求 `credentials: "include"`），sandbox 想不影响 Cookie 就必须带 `allow-same-origin`；而带 `allow-same-origin` 的 sandbox 对同源文档几乎不产生隔离效果（浏览器仍把它当同源文档处理），只做少量能力减法——收益接近于零，却容易被读成「已有进程级隔离」。因此这里**不使用 sandbox**，改用真正生效的四道控制：① `frame-ancestors 'none'` + `Cross-Origin-Opener-Policy: same-origin` 防点击劫持与窗口引用；② `object-src 'none'`、`base-uri 'self'`、`form-action 'self'` 封住插件、base 标签与表单动作三类注入面；③ 会话 Cookie 由网关设为 `HttpOnly; Secure; SameSite=Strict`，脚本读不到凭据；④ 本工程前端不使用 `localStorage` / `sessionStorage` / `indexedDB` / `document.cookie`（全仓 grep 无命中），XSS 无凭据可外泄。

内置 mock 只在开发态、或在回环主机名上构建且显式 `VITE_ALLOW_MOCK=1` 时启用，且按**服务端签发的身份表**校验操作人（未知 id 401、角色与签发身份不符 403）；生产构建缺 `VITE_API_BASE` 直接抛错，不会让演示数据冒充真实接口。
## 2. 页面行为

**顾问视角**：`我发起的` 列表展示被撞企业、本人线索、发起时间、状态（待裁决 / 已判给申请人 / 维持原归属 / 已撤回）与裁决意见；`待裁决` 行可撤回（二次确认），已终态只显示「已处理」。`发起申诉` 表单包含本人线索、被撞线索、证据说明（≥20 字）与附件（最多 5 个，图片或 PDF，单个 ≤10MB）；从新建线索页带 `matched_lead_id` 进入时自动带出被撞企业、对方报备时间、报备人、所属团队与阶段。

**主管 / 会所负责人视角**：`待裁决` 分「撞单申诉」与「疑似重复抽查」两个 Tab。抽屉左右并排两张对比卡（报备时间、报备人、团队、阶段、最近 3 条跟进），报备时间较早的一方加高亮描边与「先报备」徽标；下方是申诉证据与附件预览（图片缩略图、PDF 卡片带大小）。

| 单据类型 | 操作 | 约束 |
| --- | --- | --- |
| 撞单申诉 | 判给申请人 / 维持原归属 | 必须填写 ≥10 字裁决意见，否则提示且不提交 |
| 疑似重复抽查 | 确认不同企业 / 合并为同一线索 | 无需裁决意见，提交即进入已处理 |
| 跨团队申诉 | 主管视角只读 | 提示「跨团队申诉，需会所负责人裁决」，两枚按钮禁用；会所负责人可正常裁决 |

## 3. 安全与部署约定

- 页面在 `index.html` 里用 meta 声明 CSP：`default-src 'self'`、`script-src 'self'`、`style-src 'self' 'unsafe-inline'`（TDesign 需要内联样式）、`img-src 'self' data: blob:`（附件预览用对象 URL）、`connect-src 'self' ws: wss:`（开发期 HMR 用）、`object-src 'none'`；`frame-ancestors` 写进 meta 会被浏览器忽略，改由 `vite.config.ts` 的预览中间件以响应头下发：`default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; font-src 'self' data:; connect-src 'self' ws: wss:; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`，并附 `X-Content-Type-Options: nosniff`、`Referrer-Policy: same-origin`、`Cross-Origin-Opener-Policy: same-origin`。不下发 `sandbox` 的原因见 §1.1。
- 前端校验只做即时反馈：附件数量、单个体积、类型白名单与 20 字证据下限在浏览器侧拦截，**真正的准入必须由网关复验**（mock 里 400/409/403 的分支演示了服务端应有的行为，见 `src/api/mock/mockApi.ts`）。
- 裁决意见、附件错误提示放在 `role="alert" aria-live="assertive"` 容器内，状态变化会被读屏播报；禁用按钮同时写 `disabled` 与 `aria-disabled`（TDesign 的禁用按钮渲染成 `div`，只写 `disabled` 属性读屏与测试都会漏判）。
- 真实适配器**不发送任何身份头**，操作人与角色完全由网关按会话 Cookie 解析；仅内置 mock 使用签发身份表 `SERVER_ACTOR_ROLES`（`U-1001` 顾问 / `U-2001` 主管 / `U-3001` 会所负责人），三个写接口入口先 `resolveActor()`：未知 id 401、自称角色与签发角色不一致 403。页面 `role` 参数只决定渲染哪个视角，不构成授权。
## 3. 接口对接

`src/api/http/httpApi.ts` 是真实网关适配器，`src/api/mock/mockApi.ts` 是等价 mock，两者实现同一份 `AppealsApi` 契约（`src/api/contract.ts`）。设置 `VITE_API_BASE` 即切换到网关；`VITE_MOCK_LATENCY` 控制 mock 延迟（默认 280ms）。**生产构建默认不启用 mock**：没有 `VITE_API_BASE` 时 `createApi()` 直接抛错提示配置网关，只有开发模式（`DEV`）或显式设置 `VITE_ALLOW_MOCK=1` 才走内置 mock，避免演示数据被当成真实数据写入。

| 方法 | 路径 | 用途 | 关键字段 / 错误 |
| --- | --- | --- | --- |
| GET | `/sales/appeals?mine=1` | 我发起的申诉 | 返回 `Appeal[]` |
| GET | `/sales/appeals/pending?kind=collision\|duplicate` | 待裁决列表 | 返回 `Appeal[]`，跨团队单带 `crossTeam` |
| GET | `/sales/leads/pairs?leadId=` | 可申诉线索对 | 返回 `LeadPair[]`（用于表单下拉与自动带出） |
| POST | `/sales/appeals` | 提交申诉 | `{ matchedLeadId, leadId, evidence, attachments[] }`；400 证据不足/附件超限，409 同一对线索重复申请 |
| POST | `/sales/appeals/{id}/withdraw` | 撤回 | 仅 `pending` 可撤回，否则 400 |
| POST | `/sales/appeals/{id}/decision` | 裁决 | `{ action, opinion, attachments[] }`；400 意见不足，403 越权或主管裁决跨团队单 |

所有请求带会话 Cookie（`credentials: "include"`），不带任何身份头；错误统一为 `{ status, message }`，前端展示 `message`。

## 4. 角色与 mock 数据

| 角色 | 账号 | 能力 |
| --- | --- | --- |
| 顾问 | 林一舟 | 提交、查看本人申诉、撤回待裁决单 |
| 主管 | 陆衡 | 裁决本团队申诉，查看跨团队单（只读） |
| 会所负责人 | 沈岚 | 裁决全部申诉，含跨团队 |

mock 预置 6 条申诉：同团队且申诉方报备更早（AP-2401）、跨团队且被撞方报备更早（AP-2402）、已判给申请人（AP-2403）、已撤回（AP-2404）、维持原归属（AP-2405），以及两条跨团队疑似重复抽查（AP-2501、AP-2502）。企业名均为虚构。

## 5. 验收对照

| 条款 | 要求 | 证据 |
| --- | --- | --- |
| AC1 | 抽屉中先报备方高亮 | `DecisionDrawer.test.tsx`、`docs/screenshots/06-ac1-earlier-party-highlighted.png`、`08-ac3-cross-team-readonly.png`（高亮随报备时间切换） |
| AC2 | 维持原归属不填意见无法提交 | `DecisionDrawer.test.tsx` 断言提示文案与接口未被调用、`docs/screenshots/07-ac2-opinion-required.png` |
| AC3 | 跨团队申诉主管视角禁用 + 提示 | `DecisionDrawer.test.tsx` 断言 `cross-team-readonly` 与按钮 `aria-disabled`、`docs/screenshots/08-ac3-cross-team-readonly.png`、`09-owner-cross-team-enabled.png` |
| AC4 | 附件超 5 个或单个超 10MB 阻止 | `validation.test.ts` + `AttachmentPicker.test.tsx`、`docs/screenshots/03-ac4-attachment-over-limit.png`、`04-ac4-attachment-too-large.png` |

`npm run verify` 会把每条用例按 AC 归类写入 `docs/checks/ac-states.log`；`npm run shots` 把浏览器断言与截图字节数写入 `docs/checks/screenshots.log`。`npm run selftest` 是不联网、不起服务的离线自检（CSP 策略 + mock 种子 + 核心用例），一条命令复现验收断言，结果直接打印在终端。

## 6. 目录结构

```text
src/
  api/            contract.ts 契约、http/ 网关适配器、mock/ 内存实现与种子数据
  domain/         validation.ts 校验常量与函数、labels.ts 枚举文案
  features/appeals/  列表、表单、附件选择、裁决抽屉与两个视角
  app/App.tsx     工作台外壳与视角切换
  test/           setup、工厂与组件测试
scripts/          screenshots.mjs 截图与断言、ac-report.mjs 验收日志、selftest.mjs 离线自检
docs/             screenshots/ 截图、checks/ 断言日志
```

## 7. 边界与已知限制

- 附件在浏览器端只做数量与体积校验，落地存储依赖网关；页面以对象 URL 预览，刷新后需服务端回源。
- 裁决意见按 Unicode 码点计数，中文、英文、表情混排均按字符计。
- 跨团队判定由接口返回的 `crossTeam` 字段决定，前端不自行推断组织关系。
- mock 数据仅用于演示与测试，不包含任何真实企业与联系人信息。
