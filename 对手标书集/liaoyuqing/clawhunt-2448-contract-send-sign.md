# 合同发起签署向导（ClawHunt 2448）

会员空间运营工作台的前端页面：在合同列表进入 `/sales/contracts/:id/send-sign`，用三步向导（TDesign Steps）完成合同核对、签署人确认与签署邀请发送。技术栈为 React 18 + TypeScript + TDesign React + pdf.js，构建工具 Vite，测试为 Vitest + Testing Library，证据截图由 Playwright 驱动本机浏览器生成。

## 功能范围

- 第 1 步「核对合同」：内嵌 pdf.js 渲染合同 PDF（翻页、跳页、0.5–2 倍缩放），右侧只读展示七项关键条款；当核对接口返回「关联报价已过期」或「空间单元存在租约冲突」时，展示阻断提示并禁用「下一步」。
- 第 2 步「签署方」：签署人姓名、职务、手机号（11 位手机号格式校验，默认从线索联系人带入，可修改）；签署方式说明（签约企业个人签名 + 企业印章、运营方会所负责人在电子签平台确认盖章）；固定签署顺序以只读流程图展示。
- 第 3 步「确认发送」：签署截止天数 3–15（默认 7）、勾选「已与签约企业确认合同内容」后发送；成功跳转合同详情页并提示「已发起签署，签署链接将由电子签平台短信发送」；接口错误码映射为中文提示并保留追踪号。
- 金额在数据层一律以「分」存整数，展示时格式化为千分位两位小数的元。

## 环境与安装

Node.js 18 及以上，npm 9 及以上。

```bash
npm install
```

依赖清单见 `package.json`，主要版本：react 18.3.1、react-router-dom 6.28.1、tdesign-react 1.19.0、pdfjs-dist 4.10.38、vite 6.3.5、vitest 3.2.4、playwright 1.49.1。仓库同时包含 npm 锁文件 `package-lock.json`，`npm ci` 按它可复现安装（干净 checkout 无 node_modules 时实测 226 个包、退出码 0）。

## 命令

```bash
npm run dev          # 本地开发服务器，终端会打印访问地址
npm run typecheck    # tsc --noEmit，退出码 0 表示类型通过
npm run test         # vitest run，36 个用例
npm run build        # vite build，产物在 dist/
npm run screenshots  # 先构建，再用 Playwright 起预览服务并生成 evidence/
npm run make:pdf     # 重新生成虚构合同样例 PDF（public/contracts/contract-sample.pdf）
npm run verify:pdf   # 用 pdfjs-dist 读取样例 PDF 页数，写入 docs/checks/pdf-pages.log
```

## 页面与数据源

路由：

- `/sales/contracts/:id/send-sign`：本单实现的三步向导。
- `/sales/contracts/:id`：合同详情页，发送成功后跳转到此页并展示「签署邀请已发送」。

默认使用内存 mock（`src/mocks/sendSign.ts`）。mock 场景通过 URL 查询参数切换，便于演示与截图：

| 场景 | 查询参数 | 说明 |
| --- | --- | --- |
| 正常 | `?mock=normal` | 报价有效、无租约冲突 |
| 报价过期 | `?mock=expired` | 第 1 步阻断 |
| 单元冲突 | `?mock=conflict` | 第 1 步阻断，提示冲突单元 |
| 两者同时 | `?mock=both` | 两条阻断并列 |
| 发送失败 | `?mock=send-error` | 第 3 步返回电子签平台不可用 |
| PDF 来源拒绝 | `?mock=pdf-origin` | 合同 PDF 地址被指向白名单外域名，第 1 步拒绝加载并提示 |

接入真实后端时，把环境变量 `VITE_DATA_SOURCE` 设为 `http` 并提供 `VITE_API_BASE_URL`，页面会自动改用 `src/api/httpContractsApi.ts`；没有设置时继续走 mock。对接点集中在适配层，页面不感知数据来源：

- `GET /api/sales/contracts/{cid}/review`：返回条款摘要、报价状态、单元冲突标记、合同 PDF 地址与线索联系人。
- `POST /api/sales/contracts/{cid}/send-sign`：请求体为 `signer_name`、`signer_title`、`signer_phone`、`deadline_days`、`confirmed_content`。
- 错误码到中文文案的映射在 `src/api/errorCodes.ts`，新增错误码只需在此表补一行。

## PDF 预览实现说明

`src/components/contract/PdfPreview.tsx` 使用 pdfjs-dist 的 `getDocument` 渲染到 canvas，按容器宽度计算适配缩放，并支持翻页、跳页与 0.5–2 倍缩放。worker 通过 Vite 的 `?url` 导入 `pdfjs-dist/build/pdf.worker.min.mjs` 并设置 `GlobalWorkerOptions.workerSrc`，无需把 worker 复制到 public 目录，也不会在构建时丢失。组件接受可选的 `loadDocument` 注入，测试中用它替换真实网络请求。

样例合同 PDF 位于 `public/contracts/contract-sample.pdf`，是 3 页虚构合同，作为离线确定性 PDF 预览测试的固定夹具：AC4 的翻页、末页/首页按钮禁用、跳页钳制与加载失败重试都基于它。`npm run verify:pdf` 会用 pdfjs-dist 读取页数并写入 `docs/checks/pdf-pages.log`（实测 3 页）；`npm run make:pdf` 可重新生成该文件。

## 安全与合规

- **PDF 地址来源白名单**：`src/lib/pdfSource.ts` 提供纯函数 `isAllowedPdfUrl` / `assertAllowedPdfUrl`。加载前先校验地址：只允许与页面同源的地址，或在 `VITE_ALLOWED_PDF_ORIGINS`（逗号分隔的 origin 列表）中显式配置的外部域；白名单为空时只放行同源，不会退化成放行全部。`javascript:`、`data:`、`file:` 等非 http(s) 协议与协议相对地址一律拒绝。校验在 `PdfPreview` 的加载副作用里先于 `getDocument` 执行，`pdfLoader` 再断言一次作为兜底，不通过时只显示中文提示「合同文件地址不在允许的来源范围内，请联系管理员」，URL 不会交给 pdf.js。
- **手机号传输与展示**：签约企业签署人手机号只进入同源业务接口 `POST /api/sales/contracts/{cid}/send-sign` 的请求体，走 HTTPS，不写入 URL 查询串、不写日志、不传给任何第三方 SDK；只读摘要与错误提示用 `maskPhone` 脱敏为 `138****0001`，页面与测试断言都不输出完整号码（签署人输入框是操作者本次录入的可编辑字段，需保留完整号码以便核对修改）。
- **无第三方外发**：页面不加载第三方统计、遥测、外部字体或境外 CDN 脚本，构建产物与运行时不向境外发送数据，符合工单「不得引入向境外发送数据的第三方 SDK」。

## 测试与证据

组件测试覆盖四类验收点：AC1 阻断与「下一步」禁用（报价过期、单元冲突、两者同时、无阻断四种边界），AC2 未勾选确认项时发送禁用且不发起请求，AC3 截止天数 2 / 16 / 3 / 15 / 空值 / 小数的校验，AC4 PDF 翻页、末页与首页按钮禁用、跳页钳制、缩放重绘、加载失败重试。另有签署人预填与手机号校验、只读签署顺序、金额分转元、发送成功跳转与 Toast、错误码中文映射等用例；安全相关 13 个用例覆盖 PDF 白名单（同源放行、白名单外部域放行、白名单外拒绝、空白名单只同源、javascript:/data:/file:/协议相对地址拒绝、配置项清洗）与手机号脱敏（只读摘要为 `138****0001`，错误提示与 console 输出不含完整号码）。

证据文件：

- `evidence/ac1.png`：报价过期阻断，第 1 步「下一步」禁用；`evidence/ac1-conflict.png`：单元租约冲突阻断。
- `evidence/ac2.png`：未勾选确认项，发送按钮禁用。
- `evidence/ac3.png`、`evidence/ac3-16.png`：截止天数 2 与 16 的校验错误。
- `evidence/ac4.png`：点击「下一页」后页码变为第 2 / 3 页且 canvas 重绘。
- `evidence/step1.png`、`step2.png`、`step3.png`：三个步骤的完整界面。
- `evidence/ac5-sent.png`：发送成功后的合同详情页；`evidence/send-error.png`：错误码映射提示。
- `evidence/ac-s3-pdf-origin.png`：`?mock=pdf-origin` 时第 1 步拒绝白名单外 PDF 地址，画布未创建。
- `docs/checks/ac-states.log`：机器可读状态表（AC | 状态项 | 期望值 | 实测值 | 证据文件）。

## 目录结构

```text
src/
  api/            接口适配层、HTTP 实现、错误码文案
  components/contract/   PDF 预览、条款摘要、阻断提示、签署顺序流程图
  lib/            金额格式化、pdf.js 加载器
  mocks/          mock 数据与场景切换
  pages/sales/contracts/ 发起签署向导、合同详情
  __tests__/      Vitest 组件测试
scripts/          样例 PDF 生成、PDF 校验、截图脚本
evidence/         Playwright 实测截图
docs/checks/      测试、构建、类型检查与状态日志
```

## 说明

- 所有企业、人员、合同与金额均为虚构测试数据，不含真实客户信息。
- 电子签平台、短信通道与真实合同 PDF 由后端与第三方提供，本仓库只负责工作台前端与接口对接点。
