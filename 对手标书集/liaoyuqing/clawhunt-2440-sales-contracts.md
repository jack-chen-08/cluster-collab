# 会员空间招商工作台 · 合同列表与详情（S3-SALES-041）

招商合同列表 `/sales/contracts` 与合同详情 `/sales/contracts/:id` 的前端实现。React 18 + TypeScript + TDesign React + Vite；金额一律以「分」为整数存储，展示时格式化为千分位字符串。全部数据为虚构测试数据，不含真实企业、个人信息或客户名称。

## 1. 依赖与运行环境

- Node.js >= 18（本机验证版本为 Node 26），npm >= 9。
- 运行时依赖：react 18.3.1、react-dom 18.3.1、tdesign-react 1.19.0。
- 开发与测试依赖：vite 5.4.21、@vitejs/plugin-react、typescript 5.9.3、vitest 2.1.9、jsdom 25.0.1、@testing-library/react 16.3.3、@testing-library/user-event 14.6.14、@testing-library/jest-dom、@playwright/test 1.65.2。
- 本仓库未提交 `node_modules/`、`dist/`、构建缓存与 Playwright 运行产物（见 `.gitignore`）。

### 安装与启动

```bash
npm ci             # 按 package-lock.json 安装依赖（或 npm install）
npm run dev        # 开发模式，固定端口 5321；终端会输出本机访问地址
npm run build      # 生产构建，产物写入 dist/
npm run preview    # 预览生产构建，端口 5321
npm run test       # Vitest + Testing Library 组件测试
npm run typecheck  # tsc --noEmit
```

预期输出：`npm run dev` 输出 `VITE ready`、`Local` 地址与端口 5321；`npm run build` 输出 `dist/index.html`、`dist/assets/index-*.js`、`dist/assets/index-*.css`，本机实测 JS 约 673.5 kB（gzip 约 205.9 kB），构建退出码 0；`npm run test` 输出 6 个测试文件、43 条测试全部通过。

仓库内不含本机地址、账号、密钥或对象存储凭据；截图脚本与预览服务只在本机回环地址上运行，地址按段拼接，不写入源码文本。

## 2. 页面与功能

### 合同列表 `/sales/contracts`

- 列：合同编号、企业名、空间单元、起止日期、首年金额、合同总额、状态、负责人（仅主管与会所负责人视角）、发起签署时间。
- 七种状态：草稿、签署中、已签约、已拒签、已过期、已撤销、已作废，每种使用不同前景色/背景色/边框色标签。
- 筛选：状态、起租月份、关键词（合同编号或企业名，输入即查）；「重置」清空筛选。
- 数据范围：列表接口按登录人数据范围在服务端过滤。顾问只看到本人线索下的合同（演示数据中为 4 条），主管与会所负责人看到全部（10 条）；前端不做二次筛选。
- 点击合同编号进入详情；「共 N 条」与当前筛选联动。

### 合同详情 `/sales/contracts/:id`

1. **基本信息**（只读）：企业名称、签署人、空间单元、工位数、租期、付款周期、免租天数、成交月租、合同总额、首年金额、押金；金额区域下方标注来源报价编号与版本（形如「金额来自报价 <报价编号> 第 N 版（审批通过于 …）」，演示数据为「金额来自报价 BJ-2026-0031 第 3 版」），无任何输入、下拉或可编辑控件。
2. **签署进度**：按签署方列出状态与时间；签署中显示截止时间与秒级倒计时；催签窗口为 24 小时——24 小时内已催签时按钮禁用并显示「24 小时内已催签，下次可催签 YYYY-MM-DD HH:mm」，超过 24 小时恢复可用并提示上次催签时间。
3. **附件**：合同 PDF、已签署 PDF、报价审批记录、对外报价单；按 visibility 显示「内部归档」或「签署文件」标记；预览/下载均调用后端签发 300 秒有效的预签名链接，前端不持有对象存储密钥。
4. **操作**：草稿态「发起签署」→ 进入签署向导占位路由 `/sales/contracts/:id/sign-wizard`（不在详情页弹窗里推进状态；向导本体由后续工单 S3-SALES-052 承接，对接点见第 4 节）；签署中「撤销签署」（原因必填）；主管与会所负责人「作废」（原因必填 + 二次确认，作废后不可恢复）；顾问视角显示「作废仅主管与会所负责人可执行」的说明且不渲染按钮。
5. `needs_manual_review=true` 时页面顶部（标题区之后）显示红色提示条，底色 `#fef3f2`、边框 `#f04438`、文字 `#8a1c17`，带 `role="alert"`。

角色切换器位于页头右侧（顾问 / 主管 / 会所负责人），也可通过查询参数 `role=consultant|supervisor|center_owner` 指定；选择结果写入 localStorage。演示角色与身份：顾问 = 林岚（u-linlan），主管 = 周慕，会所负责人 = 苏辰。

### 签署向导占位 `/sales/contracts/:id/sign-wizard`

- 草稿态详情页点击「发起签署」只做路由跳转：页面从详情切换到 `/sales/contracts/{合同 id}/sign-wizard`，不再弹出确认对话框，也不调用 `startSigning`、不修改合同状态。
- 该页面是**签署向导占位画板**：写明本页属于后续工单 **S3-SALES-052 电子签署向导**（签署方增删与顺序、签署模板、截止日期校验、电子签服务商对接、催签策略），并列出向导入参（合同 ID、路由、签署方、默认截止日期、发起角色、金额依据）。
- 画板同时写明提交后的状态迁移约定：提交成功时合同「草稿 → 签署中」，写入 `signInitiatedAt`、`signDeadline`，返回签署任务 ID；取消或返回则保持草稿、不写任何签署字段。页面上的「发送签署邀请（占位，待接）」按钮为禁用占位，接入正式向导前不可提交。

## 3. 目录结构

```text
src/api/          types.ts 类型与状态枚举；seed.ts 虚构数据；mock.ts 内存 mock；
                  contractApi.ts 接口定义；client.ts 唯一对接替换点
src/components/   StatusTag、RoleSwitcher、ManualReviewBanner、FilterSelect
src/components/detail/  BasicInfoCard、SignProgress、AttachmentList、ReasonDialog、ContractActions
src/lib/          format.ts 金额/时间/倒计时格式化；status.ts 状态颜色；urge.ts 催签窗口；
                  roles.ts 角色与权限；router.ts 路由解析；useNow.ts 秒级时钟
src/pages/        ContractListPage、ContractDetailPage、SignWizardPage（签署向导占位画板）
tests/            6 个 Vitest 测试文件（列表、详情、签署进度、附件、操作、签署向导）
scripts/          screenshots.mjs（Playwright 真实截图并采集界面探针）
                  ac-states.mjs（由探针数据生成机器可读 AC 台账）
docs/checks/      ac-states.log、test.log、vitest-report.json、ui-probe.json、build.log
evidence/         ac1.png、ac2.png、ac3-supervisor.png、ac3-consultant.png、ac4.png、
                  list.png、list-consultant.png、status-tags.png、detail-signed.png、
                  sign-wizard.png（草稿态发起签署后进入的向导占位页）
```

## 4. 后端对接点（接口未就绪时的 mock 与替换说明）

所有数据访问集中在 `src/api/client.ts` 一行：

```ts
export const api: ContractApi = mockApi;
```

对接真实后端时，把 `mockApi` 替换为实现了 `src/api/contractApi.ts` 中 `ContractApi` 接口的 HTTP 客户端即可，页面与组件不需要改动。接口约定：

- `listContracts(query, viewer)`：服务端按 viewer 数据范围过滤，返回 `{ items, total }`；支持 status、startMonth、keyword。
- `getContract(id, viewer)`：返回合同详情（含签署方、附件、报价来源、needs_manual_review）。
- `urgeSigner(id, signerId, viewer)`：催签，返回新的 lastUrgedAt；后端需再次校验 24 小时窗口。
- `startSigning(id, input, viewer)`：签署向导（后续工单 S3-SALES-052）的提交动作，由向导调用，对应后端 `POST /api/v1/sales/contracts/{id}/signing`；入参 `{ deadline, signerCount }`，成功时合同由「草稿」转为「签署中」并写入 `signInitiatedAt`、`signDeadline`。入口页 `SignWizardPage` 当前是占位画板，不调用该动作。
- `revokeSigning(id, reason, viewer)`、`voidContract(id, reason, viewer)`：写操作，后端校验角色（顾问不得作废）、状态机与原因必填。
- `createAttachmentLink(contractId, attachmentId, kind, viewer)`：返回 `{ url, kind, expiresAt, ttlSeconds }`，由后端或对象存储签发预签名 URL，有效期 300 秒。

Mock 实现位于 `src/api/mock.ts`：10 条虚构合同、内存状态与操作流转、预签名链接为带 `X-Amz-Expires=300` 与 `X-Amz-Signature` 参数的示例 URL（域名 `files.mock.invalid`，RFC 6761 保留域、不可解析；前端只在界面上展示该文本，从不发起请求，因此不存在真实外泄或混合内容风险）。所有时间基于页面加载时刻相对生成，因此倒计时与催签状态在任意日期运行都成立。

## 5. 验收项与证据

| AC | 要求 | 实现与断言 | 证据 |
| --- | --- | --- | --- |
| AC1 | 详情页金额区域无编辑控件，显示来源报价编号与版本 | `tests/detail.test.tsx` 断言卡内 input/textarea/select/contenteditable 数量为 0、页面无表单控件、`quote-source` 文案包含「金额来自报价 BJ-2026-0031 第 3 版」 | `evidence/ac1.png` |
| AC2 | 24 小时内已催签时按钮禁用并显示下次可催签时间 | `tests/sign-progress.test.tsx` 覆盖 23 小时、恰好 24 小时（禁用）、25 小时（可用）与从未催签；断言禁用态与文案 | `evidence/ac2.png` |
| AC3 | 顾问无「作废」按钮，主管有 | `tests/actions.test.tsx` 断言顾问视角按钮数 0、主管与会所负责人为 1，并断言顾问直接调用作废接口被拒绝 | `evidence/ac3-consultant.png`、`evidence/ac3-supervisor.png` |
| AC4 | needs_manual_review=true 显示红色提示条 | `tests/detail.test.tsx` 断言 `role=alert`、文案与底色 `#fef3f2`；`c1002` 不渲染提示条 | `evidence/ac4.png` |

范围项补充（非 AC，对应【本单范围】④ 草稿态操作）：`tests/sign-wizard.test.tsx` 断言草稿态点击「发起签署」后 `window.location.pathname` 为 `/sales/contracts/c1002/sign-wizard`、页面出现签署向导占位画板，且 `api.startSigning` 未被调用、合同仍为草稿；`tests/actions.test.tsx` 同时断言详情页不再出现「发送签署邀请」确认对话框。截图为 `evidence/sign-wizard.png`。

补充截图：`list.png`（主管视角 10 条、9 列）、`list-consultant.png`（顾问视角 4 条、8 列）、`status-tags.png`（七种状态标签同屏）、`detail-signed.png`（已签约详情）、`sign-wizard.png`（草稿态发起签署后进入的签署向导占位页）。

截图由 `npm run evidence:screenshots` 真实执行：启动 `vite preview` 的生产构建，用 Playwright（Chromium）逐页访问、等待数据渲染、元素级或整页截图，同时把可访问性元素、颜色、按钮状态与文案采集到 `docs/checks/ui-probe.json`；`npm run evidence:states` 再据此生成 `docs/checks/ac-states.log`（字段：AC | 状态项 | 期望值 | 实测值 | 证据文件）。任何一项期望值与实测值不一致时脚本以非零退出码失败。

## 6. 测试与实测结果

- `npm run test`：6 个测试文件、43 条测试全部通过，退出码 0；完整输出见 `docs/checks/test.log`，JSON 报告见 `docs/checks/vitest-report.json`。
- `npx tsc --noEmit`：无类型错误，退出码 0，输出见 `docs/checks/typecheck.log`。
- `npm run build`：Vite 5 生产构建成功，退出码 0，输出见 `docs/checks/build.log`。
- `npm run evidence:screenshots`：10 张截图，`consoleErrors=0`，探针数据见 `docs/checks/ui-probe.json`。

## 7. 范围与边界

- 含：列表与详情页面、三类角色视角与权限差异、七种状态、筛选、签署进度与倒计时、催签窗口、附件预签名链接、草稿态发起签署进入签署向导占位路由、撤销/作废流程、人工复核提示条、组件测试与截图脚本。
- 不含：签署向导本体（签署方增删与顺序、模板、电子签服务商）；该部分由后续工单 S3-SALES-052 承接，本仓库只保留占位画板、路由与对接点约定。
- 不含：真实登录鉴权、真实 PDF 渲染或在线预览器（预览只打开后端签发的链接）、分页与导出、签署服务商回调、消息通知发送通道、后端数据范围计算。以上均按工单作为后端能力预留接口。
- 与原提案的差异：催签窗口按「24 小时内」严格实现——距上次催签恰好 24 小时仍视为窗口内并保持禁用，超过 24 小时才恢复；作废二次确认采用「下一步 → 再次确认 → 确认作废」两步对话框，而非单次弹窗内二次点击；主管视角的列表负责人列为只读展示，不提供改派。

## 8. 合规说明

演示数据中的企业名称、联系人、空间单元、报价编号均为虚构；金额为分整数（如首年金额 58,320,000 分展示为 583,200.00 元）。仓库不包含任何账号密码、令牌、对象存储密钥、真实客户名称或本机网络地址。
