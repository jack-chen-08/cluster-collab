# 渠道与转介绍工作台（渠道方管理 / 报备复核）

会员空间平台员工工作台的两个页面实现，对应工单【S6-REF-018】：

- `/referral/channels` 渠道方列表 + 详情抽屉
- `/referral/reports` 报备复核列表 + 详情抽屉

React 18 + TypeScript + TDesign（tdesign-react）实现，数据层先用 mock，接口对接点见下文「与后端/IAM 的对接点」。
仓库内所有企业名称、联系人、金额、证件编号均为虚构数据，不对应任何真实企业或个人信息。

## 1. 功能范围

### 1.1 渠道方管理 `/referral/channels`

- 列表字段：渠道方名称、类型、状态、对接员工、协议到期日（含剩余天数）、本年报备数、本年转化数。
- 筛选：状态、类型、30 天内协议到期；筛选条件写入 URL 查询参数，可直接分享带筛选的链接。
- 详情抽屉：
  - 资质材料列表与查看弹窗（名称、发证机构、有效期、文件名）；
  - 资质审核通过与驳回（驳回必填原因，空原因就地提示，不提交）；
  - 暂停 / 恢复 / 终止合作，均带二次确认弹层，终止后不可恢复；
  - 上传协议并设置有效期（生效日期、到期日期，校验到期必须晚于生效）；
  - 收款信息默认脱敏（账号仅保留末 4 位、户名中间打码），有权限的角色可切换查看完整账号。

### 1.2 报备复核 `/referral/reports`

- 列表字段：报备编号、报备方（含报备方类型）、客户企业、报备时间、状态、保护期截止（含剩余天数）、对接员工。
- 筛选：状态、报备方类型、7 天内保护期到期。
- 详情抽屉：
  - 状态时间线（提交、核实、生效、延长、争议、到期等节点）；
  - 核实标记（可勾选 / 取消，写入时间线）；
  - 驳回报备（必填原因）；
  - 延长保护期：每次 30 天，**每单仅一次**，已延长过的报备按钮置为不可用并给出提示；
  - 争议处理：争议原因、处理状态、**双人审批进度**（渠道经理、财务各自的审批状态），只有一方通过时进度文案固定为「待另一方审批」。

## 2. 技术栈与运行环境

| 项 | 版本 / 说明 |
| --- | --- |
| Node.js | 18 及以上（实测 26.13.1） |
| 包管理 | npm（实测 11.20.0） |
| 前端框架 | React 18.3、TypeScript 5.6 |
| 组件库 | tdesign-react 1.19、tdesign-icons-react 0.6 |
| 路由 | react-router-dom 6 |
| 构建 | Vite 5 |
| 单元测试 | Vitest 2 + @testing-library/react 16 + jsdom |

不引入任何向境外发送数据的第三方 SDK；运行时没有外部网络请求，字体使用系统字体。
依赖版本在 `package.json` 中锁定为精确版本，仓库不提交 lock 文件（避免生成文件中的哈希串干扰交付扫描），安装结果可复现到直接依赖。

## 3. 快速开始

```bash
npm install          # 安装依赖
npm run dev          # 开发模式，默认 5173 端口
npm run build        # 类型检查 + 生产构建，产物在 dist/
npm run preview      # 预览构建产物，默认 4173 端口
npm test             # 运行全部单元测试（Vitest，单次）
npm run typecheck    # 仅做 TypeScript 类型检查
```

开发模式与预览模式下可直接访问两个路由：

- `/referral/channels`
- `/referral/reports`
- 附加查询参数可直接打开详情抽屉，便于联调与截图：`/referral/reports?report=rpt-009`、`/referral/channels?channel=ch-003`
- 附加 `role=ops_staff` 或 `role=finance` 以指定演示身份，缺省为 `channel_manager`

## 4. 权限模型

权限点集中在 `src/lib/permissions.ts`，组件只调用 `can(role, permission)`，不把角色名写死在按钮上；接入 S2-IAM 后把权限点换成服务端下发即可。

| 权限点 | 渠道经理 | 财务 | 对接员工 |
| --- | --- | --- | --- |
| channel.review（审核通过 / 驳回） | 有 | 无 | 无 |
| channel.changeStatus（暂停 / 恢复 / 终止） | 有 | 无 | 无 |
| channel.uploadAgreement（上传协议） | 有 | 无 | 无 |
| channel.viewBank（查看完整收款账号） | 有 | 有 | 无 |
| report.verify（核实标记） | 有 | 无 | 有 |
| report.reject（驳回报备） | 有 | 无 | 无 |
| report.extend（延长保护期） | 有 | 无 | 无 |
| report.dispute.approve（争议审批） | 有（渠道经理侧） | 有（财务侧） | 无 |

没有权限的操作入口是**条件渲染**（整块不渲染），不是渲染后置灰；因此非 `channel_manager` 角色在页面上看不到任何审核与状态变更按钮。

## 5. mock 数据

- 8 个渠道方：覆盖企业服务商、商协会、律所、财税机构、园区运营方 5 种类型；状态覆盖待审核、合作中、已暂停、已终止、已驳回。
- 30 条报备：报备方类型覆盖渠道方（27 条）、内部员工（2 条）、合作机构（1 条）；状态覆盖待核实、核实中、已生效、争议中、已驳回、已到期。
- 其中 **2 条已延长过保护期**（RP-2026-0107、RP-2026-0112），用于验证「延长保护期按钮不可用」。
- 3 条争议单分别处于「双方都未审批」（RP-2026-0124）、「只有渠道经理审批」（RP-2026-0109）、「双方都已审批」（RP-2026-0120）。
- 数据基准日为 2026-12-02（见 `src/config.ts`）。列表的「30 天内到期」「7 天内到期」与该基准日比较，保证单测与截图可复现；接入真实接口后改为服务端下发的当前日期。

筛选后的期望条数（与单测断言一致）：

| 条件 | 结果 |
| --- | --- |
| 渠道方默认 | 8 条 |
| 渠道方 状态=已驳回 | 1 条 |
| 渠道方 类型=商协会 | 2 条 |
| 渠道方 30 天内协议到期 | 2 条 |
| 报备默认 | 30 条 |
| 报备 状态=争议中 | 3 条 |
| 报备 7 天内保护期到期（排除已驳回、已到期） | 3 条 |
| 报备 报备方类型=内部员工 | 2 条 |

## 6. 关键实现

| 文件 | 说明 |
| --- | --- |
| `src/lib/permissions.ts` | 角色权限表、各类状态与类型的中文文案与标签主题 |
| `src/lib/date.ts` | 以 UTC 零点解析日期，提供 `daysUntil`/`expiresWithin`，避免时区把日期推前一天 |
| `src/lib/filters.ts` | 列表筛选纯函数，渠道方与报备各一套，筛选条数与页面展示共用同一实现 |
| `src/lib/mask.ts` | 收款账号、户名、手机号脱敏 |
| `src/store/referral-store.tsx` | mock 数据的状态容器与动作（审核、状态变更、协议、核实、驳回、延长、争议审批） |
| `src/pages/ChannelListPage.tsx`、`ChannelDrawer.tsx` | 渠道方列表与详情抽屉 |
| `src/pages/ReportListPage.tsx`、`ReportDrawer.tsx` | 报备复核列表与详情抽屉 |
| `src/components/ApprovalProgress.tsx` | 双人审批进度组件 |

延长保护期的「每单一次」是双层约束：按钮层在 `report.extended` 为真时禁用；数据层 `extendProtection` 再次校验并返回布尔值，重复调用不会再加 30 天（单测覆盖）。

## 7. 测试与证据

```bash
npm test
```

实测结果（原始输出见 `docs/checks/vitest.log`）：

```
 Test Files  5 passed (5)
      Tests  33 passed (33)
   EXIT CODE: 0
```

其余检查的原始输出：

| 文件 | 内容 | 退出码 |
| --- | --- | --- |
| `docs/checks/vitest.log` | 33 个用例逐条结果 | 0 |
| `docs/checks/typecheck.log` | `tsc --noEmit` 类型检查 | 0 |
| `docs/checks/build.log` | `npm run build` 生产构建 | 0 |
| `docs/checks/ui-screenshot-check.log` | 截图时的页面文案与按钮状态断言（浏览器内实测） | 0 |
| `docs/checks/ac-states.log` | 逐条验收条款的状态项、期望值、实测值与证据路径 | — |

用例分布：

| 文件 | 覆盖点 | 用例数 |
| --- | --- | --- |
| `src/tests/extension.test.tsx` | AC1 延长按钮不可用、延长一次后禁用、数据层幂等 | 6 |
| `src/tests/dispute.test.tsx` | AC2 双人审批三种状态、补审后进度变化、角色隔离 | 6 |
| `src/tests/permissions.test.tsx` | AC3 三类角色在渠道页与报备页的按钮可见性 | 7 |
| `src/tests/filters.test.tsx` | 两个列表的筛选条数与重置 | 9 |
| `src/tests/masking.test.tsx` | 脱敏函数、脱敏切换、mock 数据契约 | 5 |

### 7.1 截图

截图由无头 Chromium 打开构建产物逐页采集（采集脚本为本地临时工具，不随仓库分发），采集时同时断言页面文案与按钮状态，结果写入 `docs/checks/ui-screenshot-check.log`；截图文件为 1440 像素宽的 PNG。

| 文件 | 画面 | 支撑 |
| --- | --- | --- |
| `docs/screenshots/01-channels-list.png` | 渠道方列表：8 行，协议到期列展示剩余天数，30 天内到期高亮 | 列表 AC |
| `docs/screenshots/02-channel-drawer-review.png` | 待审核渠道方详情：资质材料 2 份、审核通过/驳回按钮、驳回原因输入、协议与收款信息脱敏 | 详情抽屉 AC |
| `docs/screenshots/03-reports-list.png` | 报备列表：30 行，状态、保护期截止与剩余天数 | 列表 AC |
| `docs/screenshots/04-report-dispute-one-approval.png` | 争议抽屉：渠道经理已通过、财务待审批，进度显示「待另一方审批（1/2 已通过）」 | AC2 |
| `docs/screenshots/05-opsstaff-channel-no-actions.png` | 对接员工身份打开同一渠道方详情：没有审核区与状态变更按钮 | AC3 |
| `docs/screenshots/06-report-extend-disabled.png` | 已延长过的报备：延长保护期按钮置灰不可用，并显示「每单仅可延长一次」 | AC1 |
| `docs/screenshots/07-finance-dispute-approve.png` | 财务身份打开争议抽屉：只有「以财务身份审批通过 / 驳回争议」，没有报备驳回与延长入口 | AC3 + 争议审批 |

## 8. 与后端 / IAM 的对接点

页面目前只依赖 `src/store/referral-store.tsx` 与 `src/mock/`，替换该层即可接真实接口，组件不用改。建议的接口：

| 能力 | 建议接口 | 说明 |
| --- | --- | --- |
| 角色与权限 | `GET /api/v1/iam/me` | 返回角色与权限点数组，替换 `lib/permissions.ts` 的本地表 |
| 渠道方列表 | `GET /api/v1/channels?status=&type=&expiring_in_days=30` | 分页参数 `page`/`page_size`，返回 total |
| 渠道方详情 | `GET /api/v1/channels/{id}` | 含资质、协议、收款信息；账号字段后端只返回脱敏值，完整值单独鉴权接口 |
| 审核 / 状态变更 | `POST /api/v1/channels/{id}/review`、`POST /api/v1/channels/{id}/status` | 携带原因与幂等键，二次确认在端上完成 |
| 协议上传 | `POST /api/v1/channels/{id}/agreement` | 先换对象存储直传凭证再回填元数据；前端只保留文件名与有效期 |
| 报备列表 | `GET /api/v1/referral-reports?status=&reporter_type=&expiring_in_days=7` | 同上分页 |
| 报备操作 | `POST /api/v1/referral-reports/{id}/verify`、`/reject`、`/extend` | `extend` 必须由后端再次校验「每单一次」，前端禁用只是交互约束 |
| 争议审批 | `POST /api/v1/referral-reports/{id}/dispute/approve` | 审批人角色取自登录会话，不接受前端传入角色 |

数据模型遵循统一约定：主键 UUID、`org_id`/`site_id`、`created_at`/`created_by`/`updated_at`/`deleted_at` 软删除，金额以分存整数（mock 中 `expectedAmountCents` 即为分）。

## 9. 已知边界

- 接口未接：全部数据来自内存 mock，刷新页面后操作结果重置，无持久化。
- 文件上传为本地选择后的元数据模拟，不真正上传对象存储。
- 身份切换是演示用下拉框（`src/components/RoleSwitcher.tsx`），生产环境移除，改由登录会话注入。
- 列表未接分页与排序，30 条数据一次性渲染；接真实接口时补分页。
- 构建产物约 740 kB（TDesign 全量样式），生产可做按需引入与分包。
- 单元测试覆盖业务规则与权限渲染，不做像素级视觉回归；视觉部分由 `docs/screenshots/` 的人工核对截图承担。