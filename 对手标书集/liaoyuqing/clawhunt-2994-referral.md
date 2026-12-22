# clawhunt-2994-referral

微信小程序（TypeScript + TDesign）实现会员空间平台的客户报备三页：**报备提交**、**我的报备**、**报备详情**。接口由本地 mock 实现，覆盖需求约定的全部提交结果与列表状态，可直接在微信开发者工具里跑通、验收。

## 功能范围

- `pages/referral/report` 报备提交：企业名称（必填）、统一社会信用代码（选填，前端按 GB 32100 校验 18 位与校验位）、联系人姓名、手机号、意向产品（会籍/办公空间/活动合作/其他）、备注（≤500 字，实时计数）。点击提交先弹确认框：**「归属以首次报备时间为准，提交后客户信息不能修改。」**确认后才发请求。
- 提交结果 5 种，全在页面内呈现：受理成功（显示保护期截止日期）、重复报备（显示首次报备时间）、平台已跟进、信息不通过（带具体原因）、今日次数用尽（429）。成功后可直接跳到「我的报备」。
- `pages/referral/reports` 我的报备：5 个标签页（全部/保护中/已转化/已失效/未通过），卡片显示企业名、提交时间、状态标签、保护期剩余天数；支持下拉刷新与空态。
- `pages/referral/report-detail` 报备详情：状态时间线、报备信息、按状态显示操作——仅「保护中」可撤回；仅「未通过」可提出异议（页面写明只受理系统判断错误类异议）。
- 统一的状态映射集中在 `miniprogram/utils/referral-status.ts`（`canWithdraw`：`status === 'accepted' && !convertedAt`），避免各页判断漂移。

## 目录

```
miniprogram/
  api/            transport 抽象 + referral 接口封装（mock/真实后端可替换）
  mock/           fixtures（7 条样例报备）、内存服务、场景开关、transport 实现
  pages/referral/ report / reports / report-detail 三页（wxml/wxss/ts/json）
  utils/          信用代码校验、日期格式化、状态映射、演示数据、布局审计
tests/unit/       vitest 单元测试（校验位、撤回规则、结果映射、mock 接口）
scripts/          capture-evidence.ps1（模拟器全量取证）、audit-layout.ps1（双机型宽度审计）
evidence/         截图与终端日志（见 evidence/README.md）
docs/checks/      acceptance.md：交付验收条款逐条对照
```

## 安装与运行

前置：Node.js ≥ 20、微信开发者工具（测试号 appid 即可）、微信开发者工具 CLI 已加入 PATH。

```bash
npm install
npm run typecheck   # tsc --noEmit
npm test            # vitest run，4 个文件 28 个用例
```

在微信开发者工具中导入本仓库根目录（`project.config.json` 已配置 `miniprogramRoot: miniprogram/`、`useCompilerPlugins: ["typescript"]`、`packNpmManually: true`）。首次打开后执行「工具 → 构建 npm」，把 `tdesign-miniprogram` 构建到 `miniprogram/miniprogram_npm/`。

命令行构建 npm（可选，等价于菜单操作）：

```bash
# 需要开发者工具已登录并开启服务端口
& "<微信开发者工具安装目录>\cli.bat" build-npm --project "<本仓库路径>"
```

## 演示入口（mock 场景）

页面通过 query 参数预填并触发固定结果，方便逐条验收；所有请求都走 `miniprogram/api/transport.ts` 的 mock 实现，控制台会打印 `[mock-api] METHOD path -> status`。

| 入口 | 预填 | 结果 |
| --- | --- | --- |
| `/pages/referral/report/report?demo=accepted` | 合法信用代码 | 201 → 保护期截止日期 |
| `?demo=duplicate` | 同企业 | 409 → 该客户已被报备（首次报备时间） |
| `?demo=existing_customer` | 同企业 | 409 → 该客户已由平台跟进 |
| `?demo=invalid` | 同企业 | 422 → 未通过原因 |
| `?demo=rate_limited` | 同企业 | 429 → 今日报备次数已用完 |
| `?demo=badcode` | 末位校验位错误 | 前端拦截，**不发请求** |
| `/pages/referral/reports/reports?tab=accepted&demo=1` | 直接进入指定标签 | 5 个标签均可 |
| `/pages/referral/report-detail/report-detail?id=rr-1001` | 指定报备 | 详情 + 状态操作 |

`?audit=1` 为开发期布局探针：页面渲染后测量所有可见块，输出 `[layout-audit] {page, device, windowWidth, maxRight, overflow, nodes}`，用于 AC4 的双尺寸宽度核验。

## 测试

```bash
npm test
# ✓ tests/unit/credit-code.test.ts (5 tests)
# ✓ tests/unit/can-withdraw.test.ts (5 tests)
# ✓ tests/unit/submit-flow.test.ts (10 tests)
# ✓ tests/unit/mock-api.test.ts (8 tests)
# Test Files  4 passed (4)，Tests  28 passed (28)
```

## 证据与验收

- `evidence/screens/`：5 种提交结果、确认弹窗、校验位错误、5 个列表标签、4 种详情状态、双尺寸整页截图。
- `evidence/logs/`：模拟器 console（mock 请求状态码、layout-audit JSON）、`automation_page_action getData` 的页面数据快照。
- `docs/checks/acceptance.md`：验收条款逐条对照（判据、边界值、失败长相、证据文件）。
- `evidence/README.md`：截图/日志清单与复现命令。

## 关于机型

开发者工具内置机型清单中没有 iPhone SE 条目；最接近的 375×667 逻辑视口为 `Mac 13-inch and below`（`iPhone SE` 的逻辑分辨率同样是 375×667）。因此本仓库的双机型验收采用 **375×667（等价 SE 视口）+ iPhone 14/15 Pro Max 430×932**，并在 `evidence/logs/` 保留机型清单与两档 `layout-audit` 输出，不做机型伪装。

## 数据说明

`miniprogram/mock/fixtures.ts` 中的企业名、信用代码、联系人均为虚构样例，仅用于演示与测试；mock 每日配额为 3 条（与应用内文案一致）。
