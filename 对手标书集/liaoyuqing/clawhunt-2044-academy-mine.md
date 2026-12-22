# 会员空间平台「我的学习」页（订单 #2044 / S6-ACAD-042）

## 一、工程说明

- 交付物为微信原生小程序的「我的学习」页，入口路径 `pages/academy/mine/index`。
- 页面采用 TypeScript 编写：`project.config.json` 的 `useCompilerPlugins` 为 `["typescript"]`，`tsconfig.json` 使用 target ES2020、module ESNext、strict。
- 界面使用 TDesign 小程序组件（`t-tabs` / `t-tab-panel` / `t-empty` / `t-tag` / `t-steps` / `t-step-item` / `t-dialog` / `t-button`），构建产物位于 `miniprogram_npm/tdesign-miniprogram`。
- 测试使用 Vitest + miniprogram-simulate（含 jsdom）。
- 页面结构：顶部统计卡 + 三个 Tab（待上课 / 学习记录 / 我的申请）+ 取消报名二次确认弹窗；接口全部为 mock，字段统一 snake_case，权益与金额只透传接口数值、前端不做计算。
- 自研文件：`pages/academy/mine/index`、`components/{stat-card,lesson-card,record-item,application-item,cancel-dialog}`、`services/academy.ts`、`hooks/useTabs.ts`、`utils/{signup,format}.ts`、`mocks/academy.ts`。

## 二、截图对照表（8 张）

截图由微信开发者工具模拟器产生，截图前先打开页面并等待渲染完成。空数据状态是正常渲染的提示文案，与编译错误页、空白页严格区分。截图是本单唯一验收载体。

| 文件 | 对应 AC | MD5 |
| --- | --- | --- |
| member-pending.jpg | AC1 有数据-待上课 | FBCBC81706FDAEBA181BAB6AE0C38671 |
| member-records.jpg | AC1 有数据-学习记录 | 6387BBB204C9CCBECC34D34879F1A19D |
| member-applications.jpg | AC1 有数据-我的申请 | C92B2B70FB4A1D4EB92BDE6DCC3A7BEC |
| empty-pending.jpg | AC1 空态-待上课 | 676C2FA67C7D737C9D8B7312227E4494 |
| empty-records.jpg | AC1 空态-学习记录 | 34F16DED766FBFC2B841D37F061CEE78 |
| empty-applications.jpg | AC1 空态-我的申请 | 66C5198A64F0333A83EF30D8ECC8388E |
| cancel-warn.jpg | AC2 | D04BADC845174E5768112220E1C9D333 |
| nonmember-stat.jpg | AC3 | 7E75E5ACB97564B80F0E5E57B0BCA2BB |

## 截图预览

![member-pending](docs/screenshots/member-pending.jpg)

![member-records](docs/screenshots/member-records.jpg)

![member-applications](docs/screenshots/member-applications.jpg)

![empty-pending](docs/screenshots/empty-pending.jpg)

![empty-records](docs/screenshots/empty-records.jpg)

![empty-applications](docs/screenshots/empty-applications.jpg)

![cancel-warn](docs/screenshots/cancel-warn.jpg)

![nonmember-stat](docs/screenshots/nonmember-stat.jpg)

## 三、复现步骤

1. 用微信开发者工具导入工程目录 `E:\AI接单\Clawhunt-4\delivery\work\2044\repo`。
2. 打开入口页 `pages/academy/mine/index`，通过查询参数预填场景后观察渲染：
   - 有数据：`scenario=member&tab=pending`、`scenario=member&tab=records`、`scenario=member&tab=applications`
   - 空状态：`scenario=empty&tab=pending`、`scenario=empty&tab=records`、`scenario=empty&tab=applications`
   - 已过免费取消时间弹窗：`scenario=member&tab=pending&cancel_signup_id=SU-2044-001`
   - 非权益会员：`scenario=nonmember`
3. 命令行复现测试与类型检查：
   - `npm install`
   - `npx vitest run`（5 个测试文件、50 个用例全部通过）
   - `npx tsc --noEmit`（退出码 0）

## 四、数据声明

本工程全部数据均为虚构测试数据，不包含任何真实个人或企业信息。截图由微信开发者工具模拟器产生，是本单唯一验收载体。