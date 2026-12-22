# 3003 我的奖励与结算单确认页（微信小程序）

微信原生小程序 + TypeScript + TDesign 小程序组件，页面只用虚构数据：

- `pages/referral/rewards` 我的奖励：顶部三金额（已结算 / 待结算 / 暂缓）、奖励明细（每条显示客户企业名、转化时间、规则版本、金额或积分、状态）、点击展开 calc_trace 三步说明。
- `pages/referral/statement` 结算单确认：期间、明细行、上期结转、代扣税额、实付金额、银行账号后 4 位、确认 / 异议（说明必填）、发票选择校验与上传状态。

> 返修轮补齐：`app.json` / `app.ts` / `app.wxss` / `sitemap.json` 与 TS 编译插件；发票上传接口桩及上传中 / 成功 / 失败状态；奖励「金额或积分」互斥显示；S3-MINI 对接点与带符号税额口径统一。

## 环境与依赖

已实测环境：Windows 11、Node v22.22.2、npm 11.12.1、TypeScript 5.9.3、Jest 29.7.0、tdesign-miniprogram 1.18.0。克隆后请先在仓库根目录执行 `npm install && npm run build:npm`，把 TDesign 的 `miniprogram_dist` 生成为 `miniprogram/miniprogram_npm/tdesign-miniprogram/`（本机 1194 个文件）；该生成目录不入库，导入开发者工具前必须先做这一步。

`package.json` 的 devDependencies：`typescript`、`jest`、`ts-jest`、`@types/jest`、`miniprogram-simulate`、`miniprogram-ci`、`miniprogram-api-typings`、`tdesign-miniprogram`。均为公开 npm 包，无境外第三方 SDK、无网络请求。

## 本地运行与测试

在仓库根目录执行（PowerShell / bash 均可）：

```bash
npm install
npm run build:npm       # 首次导入或跑测试前必做：从 tdesign-miniprogram/miniprogram_dist 生成 miniprogram_npm（生成物不入库）
npm run typecheck       # tsc --noEmit -p tsconfig.json
npm run test:jest       # Jest 29.7.0（ts-jest），输出 PASS=... FAIL=...
npm run check:money     # 纯 Node 金额自检
npm run check:no-math   # _cents 不参与任何四则运算
npm run check:templates # WXML 静态绑定断言
npm run test:evidence   # 先 tsc 编译证据用纯函数到 dist-evidence/，再采集
npm run test:rewards    # 奖励页视图模型实测（页面 .ts 转 CommonJS 后真正执行）
npm run test:pages      # 结算单页视图模型实测（含发票上传三态与失败回退）
npm run verify          # 依次执行以上全部（含 build:npm）
```

最近一次本轮实测（2026-12-17，EXIT 均为 0）：

| 命令 | 真实结果 |
|---|---|
| `npm run typecheck` | `TSC_EXIT=0`（0 错误） |
| `npm run test:jest` | `SUITES=6 PASS=110 FAIL=0`（6 个测试文件：money、format、dispute、rewards、statement、app-shell） |
| `npm run check:money` | `MONEY_CHECK=OK cases=8` |
| `npm run check:no-math` | `no_amount_math=true scanned=15 files=3`（4 条守卫全过） |
| `npm run check:templates` | 15 条模板静态断言，全部通过=true |
| `npm run test:evidence` | 32 条纯函数输出 + 5 条新断言，全部通过=true；输出 `delivery-evidence/run-summary.json` |
| `npm run test:rewards` | 14 条奖励页实测，全部一致=true |
| `npm run test:pages` | 36 条结算单页实测，全部一致=true |
| `npm run build:npm` | `OK: miniprogram_npm/tdesign-miniprogram 已构建（源 miniprogram_dist），文件数 1194，组件 9 个文件齐全` |

最近运行日志与 JSON 原件在 `docs/*-log.txt` 与 `delivery-evidence/`（后者为运行时生成物，已在 `.gitignore`，用上面的命令可一键复跑）。

## 在微信开发者工具里打开

1. 微信开发者工具 → 导入项目 → 目录选**仓库根目录**（含 `project.config.json` 的这一层，不是 `miniprogram/`）。`project.config.json` 已配：`miniprogramRoot: "miniprogram/"`、`compileType: "miniprogram"`、`appid: "touristappid"`、`libVersion: "3.5.5"`、`setting.useCompilerPlugins: ["typescript"]`。
2. 编译后入口是 `miniprogram/app.json` 注册的第一页 `pages/referral/rewards`；`miniprogram/app.ts` 调 `App({ onLaunch() {} })`；`miniprogram/app.wxss` 提供两页共用基础样式；`sitemap.json` 存在且被引用。两页的 `usingComponents` 引用 TDesign 与本地 `components/step-trace`、`components/amount`，路径都能在仓库解析。
3. 首次导入前在仓库根目录执行 `npm install && npm run build:npm`，确认生成 `miniprogram/miniprogram_npm/tdesign-miniprogram/`（本机实测 1194 个文件、9 个用到的组件文件齐全）。该目录是 npm 构建产物、不入库（避免把第三方全量组件提交进交付仓库）；每次全新克隆都要先生成再导入。开发者工具里可关闭「构建 npm」的自动覆盖，避免覆盖已生成的目录。
4. 若本机开发者工具要求真实 appid、不接受 `touristappid`：在本地把 `project.config.json` 的 `appid` 换成自己的小程序测试号 appid（不要提交这个改动）；这不会改变页面代码与四种数据。项目没有真实网络请求，详情 → 本地设置里无需打开域名校验。
5. 用工具栏「普通编译」下拉框（或编译模式管理）选择 `project.config.json` 已配置的四个模式即可复现：

| 编译模式 | pathName + query | 页面表现 |
|---|---|---|
| A 待确认 | `pages/referral/rewards?scenario=A` | 奖励页：三金额、5 条明细，rr-0002 只显示「480 积分」，rr-0001 只显示「¥1,280.00」；点任一明细行展开 calc_trace 三步；点「查看结算单」进入 `statement?scenario=A`，待确认，有「确认无误」「提出异议」 |
| B 已确认 | `pages/referral/statement?scenario=B` | 结算单已确认：不显示确认 / 异议按钮与 7 天提示 |
| C 已付款 | `pages/referral/statement?scenario=C` | 结算单已付款：显示打款时间 |
| D 负数冲回 | `pages/referral/statement?scenario=D` | 待确认，两条冲回行 `-¥540.00`、`-¥880.00` 带原因，代扣税额 `-¥72.00` |

奖励页也支持 `?scenario=A|B|C|D`（A→pending、B→confirmed、C→paid、D→reversed）：如需看已确认 / 已付款 / 冲回数据下的奖励列表，在编译模式里临时新增一条 `pages/referral/rewards?scenario=B`（或 C / D）即可。页面 `onLoad(query)` 只读取 `scenario`，无其他隐藏入口。

建议的代码走查位置：`miniprogram/pages/referral/rewards.ts:26`（onLoad 场景）、`rewards.ts:44`（展开 calc_trace）、`miniprogram/pages/referral/statement.ts:36`（onLoad）、`:51`（确认）、`:81`（异议）、`:106`（选发票）、`:125`（校验并上传）。

## 金额约定（整数分与符号）

- 所有 `*_cents` 字段都是**整数分**（number）；前端只做「分 → 元」的字符串拆位与格式化（`miniprogram/utils/money.ts:29` `formatYuan`），不做加、减、乘、除、四舍五入、比例换算或求和；金额都由后端算好。`formatYuan(-54000) === "-¥540.00"`，`formatYuan(-7200) === "-¥72.00"`。
- `amount_cents`：奖励 / 明细金额；正数为收入，负数表示冲回。冲回行同时带 `status: "reversed"` 与 `reverse_reason`，前端用 `formatMoney(amount_cents).negative` 加负号样式与原因文案；不把负数翻正。
- `tax_cents`：代扣税额，**带符号**；扣减类传负数分。四种 mock 的 `tax_cents` 为 `-6400`（A/B/C，显示 `-¥64.00`）与 `-7200`（D，显示 `-¥72.00`）。前端原样格式化、不取反、不重算。模板绑定 `st.taxTextNegative`（`view.ts:118`，`formatNegatedYuan` 只拼符号字符串，对负数同样得到 `-¥64.00`，不会出现 `-¥-64.00`）；同时 `st.taxText`（`view.ts:114`，`formatYuan(st.tax_cents)`）与之相等，测试逐场景断言二者一致。
- `carry_prev_cents`（上期结转）与 `payable_cents`（实付）同样按接口返回的带符号整数分原样显示；前端不判断正负业务含义。
- `value_kind: "cents"` 的 calc_trace 取值是整数分；`value_kind: "milli"` 是千分位整数（1200 = 1.2 倍）；比例用 `bp`（600 = 6%）；系数、比例也只做字符串格式化（`miniprogram/utils/format.ts`）。
- `reward_type`：`"cash"` 只展示 `amount_cents` 格式化后的金额（`valueText`，如 `¥1,280.00`）；`"points"` 只展示 `points` 组成的 `480 积分`；两类的 `amountText` / `pointsText` 互斥为空，WXML 只绑定一个 `item.valueText`。旧数据缺 `reward_type` 时按「points 为正数且 amount_cents 为 0 → points，否则 cash」兜底（`view.ts:48 resolveRewardKind`）。
- 金额守卫：`miniprogram/utils/money.ts` 只做字符串处理；`tools/check-no-amount-math.js` 扫描 `view.ts` 与两个页面，`_cents` 参与四则运算命中 0 处，`toStatementView` 四个金额字段都直接是 `format*(st.<field>)`。

## S3-MINI 对接点

当前 `miniprogram/utils/contract.ts` 是**不访问网络的接口桩**：数据来自 `miniprogram/mock/referral-mock.ts`，接口形状与字段按 S3-MINI 对接约定预留。真实接入时替换 `contract.ts` 里五个函数体（用 `wx.request` / `wx.uploadFile`），页面与视图模型不改；登录态、鉴权头、组织 / 站点归属由 S3-MINI 与真实后端负责。

**演示参数与真实参数的区别**：编译模式的 `scenario=A|B|C|D` 是前端演示入口；`contract.ts` 里以 `SLOT_BY_SCENARIO` 映射到 mock 槽位 `pending|confirmed|paid|reversed`（注释中的 `?slot=xxx` 是这个意思）。真实接口不应信任客户端传来的 scenario / slot 来取业务数据，应按登录用户 / 结算单 id 读取，并把演示入口留在 mock 实现中。

### 1) 奖励列表

- 桩函数：`fetchRewards(scenario: string): Promise<RewardListResp>`（`contract.ts:18`），页面在 `rewards.ts:34` 调用。
- 请求：演示用 `GET /api/v1/referral/rewards?slot=<pending|confirmed|paid|reversed>`（mock 注释）；真实接入改为 `wx.request({ url, header: { Authorization: ... } })`，由后端根据登录用户 / site 返回，不需要前端传金额条件。
- 响应 `RewardListResp`（`types/referral.ts:30-62`）：

| 字段 | 类型 / 说明 |
|---|---|
| `summary` | `{settled_cents, pending_cents, deferred_cents}`，整数分；mock A 为 128000 / 228000 / 63000 |
| `items[].id`,`org_id`,`site_id` | 字符串；奖励 id 与组织 / 站点 |
| `items[].customer_name` | 客户企业名（虚构） |
| `items[].converted_at` | ISO8601 转化时间 |
| `items[].rule_version` | 规则版本 |
| `items[].reward_type` | `"cash"` 或 `"points"`（必填；页面据此二选一） |
| `items[].amount_cents` | 整数分，冲回为负 |
| `items[].points` | 积分数或 `null` |
| `items[].status` / `status_text` | `settled｜pending｜deferred｜reversed` / 展示文案 |
| `items[].reverse_reason` | 冲回原因或 `null` |
| `items[].calc_trace` | `{rule_version, steps}`；每步 `{key, label, formula, value, value_kind, text}`，`key` 为 `first_payment_amount｜tier_factor｜cap`，`value_kind` 为 `cents｜milli` |

### 2) 结算单

- 桩函数：`fetchStatement(scenario: string): Promise<Statement>`（`contract.ts:24`），页面在 `statement.ts:45` 调用。
- 请求：演示用 `GET /api/v1/referral/statements/:id?slot=<...>`（mock 注释）；当前页面经 `scenario` 取 mock 单，桩返回的 `Statement.id`（如 `st-3003-pending`）。接真实后端时需把页面取数入参换成结算单 id（从列表 / 路由 / 登录态取得）并按 `wx.request` 请求该 id，不要把 `scenario` 当业务主键。
- 响应 `Statement`（`types/referral.ts:80-98`）：

| 字段 | 类型 / 说明 |
|---|---|
| `id`,`org_id`,`site_id` | 字符串 |
| `period_start`,`period_end` | 日期 / ISO，前端格式化为期间 |
| `status` | `pending_confirmation｜confirmed｜paid`（待确认 / 已确认 / 已付款） |
| `lines[]` | 每条：`id, reward_id, customer_name, converted_at, rule_version, amount_cents, status, status_text, reverse_reason`；`amount_cents` 带符号，冲回为负 |
| `carry_prev_cents`,`tax_cents`,`payable_cents` | 整数分，带符号；`tax_cents` 扣减为负（mock -6400 / D -7200） |
| `bank_account_tail4` | 银行账号后 4 位字符串 |
| `invoice_required` | 布尔，控制发票上传区域 |
| `auto_confirm_deadline` | 自动确认截止时间 ISO（页面提示 7 天内未处理视为确认） |
| `confirmed_at`,`paid_at` | 时间或 `null` |

### 3) 确认无误

- 桩函数：`confirmStatement(id: string): Promise<DisputeResp>`（`contract.ts:30`），页面 `statement.ts:51 onConfirm` 只在 `st.pending`（`status === "pending_confirmation"`）且未提交中时调用。
- 请求：`POST /api/v1/referral/statements/:id/confirm`，路径 `:id` 为结算单 id；mock 没有请求体，真实接入可在 `wx.request` 里加鉴权头。响应 `{ ok: boolean, message: string }`。
- 成功后页面 toast `message` 并重新 `load()`。当前 mock 重新加载同一个静态场景仍返回待确认数据（仅演示请求成功，不模拟服务端状态机）；真实后端应返回已确认状态 / 新结算单。

### 4) 提出异议

- 桩函数：`submitDispute(payload: DisputePayload): Promise<DisputeResp>`（`contract.ts:35`），页面 `statement.ts:81 onSubmitDispute` 先本地校验再调用。
- 请求：`POST /api/v1/referral/statements/:id/dispute`（`:id` 即 `payload.statement_id`）；JSON 请求体字段：

| 字段 | 类型 / 约束 |
|---|---|
| `statement_id` | 结算单 id 字符串 |
| `reason_code` | `amount_mismatch`（金额不对）｜`missing_item`（少了某笔奖励）｜`wrong_customer`（客户信息不对）｜`reverse_unclear`（冲回扣减看不懂）｜`other`（其他），定义见 `utils/dispute.ts:7` |
| `detail` | 必填说明；去空白后 5–200 个 Unicode 码点，页面提交前去首尾空白 |

- 响应 `{ ok: boolean, message: string }`。`ok=false` 时页面把 `message` 写入 `disputeError` 并 toast，弹层不关闭；本地校验失败（含只填空白）不会发请求。

### 5) 发票上传

- 页面流程：`statement.ts:106 chooseInvoice` 调 `wx.chooseMessageFile({ count: 1, type: "file", extension: ["pdf","jpg","jpeg"] })`，拿到 `tempFiles[0]` 的 `name, size, type, path` 后交给 `applyInvoiceFile(file)`（`statement.ts:125`）。
- 校验：`utils/invoice.ts:24 validateInvoiceFile`，仅 `.pdf / .jpg / .jpeg` 且大小 1B–10485760B（≤10MB）通过；超过 10MB、错误类型、空文件均置 `invoiceStatus="error"`、清空 `invoiceFile` / `invoiceFileKey` / `invoiceOk`、显示错误文案与 toast，**不调用上传接口**。上传中再次点击按钮被 `if (invoiceStatus === "uploading") return`、`loading` 与 `disabled` 拦住。
- 上传调用（校验通过后）：`uploadInvoiceFile(options)`（`contract.ts:68`），入参与 `wx.uploadFile` 对齐：

| 入参 | 值 / 说明 |
|---|---|
| `url` | `/api/v1/referral/statements/<statementId>/invoice`（POST，multipart/form-data） |
| `filePath` | `wx.chooseMessageFile` 的临时路径 `tempFiles[0].path`；单测中缺省时为 `mock-temp/<name>` |
| `name` | `"file"`（文件字段名） |
| `header` | `{ "content-type": "multipart/form-data" }`（真实接入可再加鉴权头） |
| `formData` | `{ statement_id: <id>, file_name: <原文件名>, file_size: "<字节数>" }` |
| `timeout` | 可选，页面当前未传 |

- 返回：`Promise<{ statusCode: number; data: string; errMsg?: string }>`，`data` 是 JSON 字符串 `{ ok: boolean; file_key?: string; message: string }`。页面仅在 `200 ≤ statusCode < 300 且 body.ok === true` 时置 `invoiceStatus="success"`、`invoiceFileKey=body.file_key`、`invoiceOk="上传成功：" + 文件名` 并 toast「发票上传成功」；非 2xx / `ok !== true` / JSON 解析失败置 `error`，优先显示 `body.message`，否则「发票上传失败，请重试」；Promise reject 置 `error` 显示「发票上传失败，请检查网络后重试」。
- 状态字段：`invoiceStatus` 取 `idle｜uploading｜success｜error`；`invoiceOk` 写「上传中…」/「上传成功：文件名」；`invoiceError` 写校验或上传错误；`invoiceFileKey` 只在成功时有值，WXML 在 `success` 时显示「回执 file_key：…」。
- 当前桩（不联网、不读文件）：成功返回 `{ statusCode: 200, data: '{"ok":true,"file_key":"invoices/<statement_id>/<safeName>","message":"发票上传成功"}', errMsg: "uploadFile:ok" }`，`file_key` 的文件名只保留 `[A-Za-z0-9._-]` 并去掉前导点；当 `filePath` 或 `formData.file_name` 含 `mock-fail` 时返回 `{ statusCode: 500, data: '{"ok":false,"message":"发票上传失败，请检查网络后重试"}', errMsg: "uploadFile:fail mock-fail" }`，用于演示失败状态（例如临时给文件路径命名带 `mock-fail`，或按 `tests/statement.test.ts` 的 mock-fail 用例）。
- 接真实对象存储 / S3-MINI 时，把 `contract.ts:68 uploadInvoiceFile` 的函数体替换为：

```ts
return new Promise((resolve, reject) => {
  wx.uploadFile({
    ...options,
    success: (res) => resolve({ statusCode: res.statusCode, data: res.data, errMsg: res.errMsg }),
    fail: reject,
  });
});
```

页面只认 `statusCode + data + errMsg`，因此服务端按上表字段实现 multipart 接收（字段名 `file`）并返回 `{ ok, file_key, message }` JSON 即可；上传失败时返回非 2xx 或 `ok:false` 都会进入失败态。发票回执 `file_key` 仅保存在页面数据里用于展示 / 后续结算单关联，当前 mock 不实现把回执提交到结算单的接口。

## 目录

```
project.config.json              miniprogramRoot、TS 编译插件、A/B/C/D 编译模式
miniprogram/
  app.json app.ts app.wxss      小程序入口、两页注册、全局基础样式
  sitemap.json
  pages/referral/rewards.*      奖励页（三金额 / 明细二选一 / calc_trace 展开）
  pages/referral/statement.*    结算单页（确认 / 异议 / 发票校验 + 上传状态）
  components/step-trace/        calc_trace 三步骤组件
  components/amount/            金额展示组件（负数样式）
  types/referral.ts             接口类型（整数分 / 带符号税额 / 奖励类型）
  utils/money.ts                整数分 → 元（纯字符串拆位）
  utils/format.ts               milli / bp / 日期格式化
  utils/view.ts                 接口数据 → 视图模型
  utils/dispute.ts              异议说明校验与原因枚举
  utils/invoice.ts              发票类型与大小校验
  utils/contract.ts             五个接口桩（含 uploadInvoiceFile）
  mock/referral-mock.ts         四种情况的虚构数据（含 reward_type 与负数 tax_cents）
  miniprogram_npm/tdesign-miniprogram/  npm run build:npm 生成的 TDesign 组件（生成物不入库）
tests/                          Jest 用例：money / format / dispute / rewards / statement / app-shell
tools/                          证据采集、静态断言、页面实测、miniprogram_npm 生成
docs/                           最近运行日志与模拟器截图
delivery-evidence/              每次实测生成的 JSON（gitignore，可复跑）
```

## 证据分层与最近截图

1. **L1 视图模型层**：`tests/*.test.ts` 与 `tools/simulate-pages.js`、`tools/simulate-rewards.js` 直接执行页面 `.ts`（转 CommonJS 后跑真实 `onLoad` / `onToggleTrace` / `onConfirm` / `onSubmitDispute` / `applyInvoiceFile`），断言 `setData` 写出的字段。页面实测 36 / 14 条，Jest 110 条。
2. **L2 静态层**：`*.wxml` 绑定 token 与「模板里不调用方法」断言（`tools/check-templates.js` 15 条）；`tools/check-no-amount-math.js` 断言 `_cents` 不参与 `+ - * /`（`no_amount_math=true scanned=15 files=3`）。
3. **L3 纯函数层**：`tools/capture-evidence.js` 32 条输出 + 5 条断言（含 `uploadInvoiceFile` 成功与 mock-fail 回执），见 `docs/evidence-log.txt`、`docs/dist-evidence-log.txt`。
4. **L4 模拟器截图**：`docs/screenshots/` 7 张 JPEG，其中 6 张 435×939 由微信开发者工具模拟器自动化桥（本机测试号 appid，非 touristappid）直接截取，另 1 张 `D-statement-detail.jpg`（870×1060）由当轮 `D-statement-actions.jpg` 的明细/合计区域裁切后 2× 放大，属派生图；覆盖 A 奖励页、A 展开 calc_trace、B 已确认、C 已付款、D 待确认整页、D 操作区及其明细特写；本轮重拍原因与每张核对点见 `CRITERIA.md` 的截图证据一节及 `docs/screenshot-evidence.md`。

验收条款 → 实现位置 → 证据命令 → 实测结果的完整对照见 `CRITERIA.md`。返修轮变更与最终提交信息由交付复核包 `delivery/work/3003/REVIEW.md` 记录（不随仓库提交）。
