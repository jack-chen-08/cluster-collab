# 会员空间平台 · 小程序「我的」页（pages/mine/index）

微信原生小程序 + TypeScript + TDesign 小程序组件实现的会员空间「我的」tab 页。
页面覆盖认证状态徽标、本企业卡片、功能入口列表与 tabBar 角标同步，两路上游接口在本仓库内以 mock 形式提供。

## 技术栈

| 项 | 选型 |
| --- | --- |
| 运行环境 | 微信原生小程序（自定义 tabBar 未启用，使用原生 tabBar） |
| 语言 | TypeScript 5.7（`strict` / `noUnusedLocals` / `noUnusedParameters`，`noEmit` 只做类型检查） |
| 组件库 | tdesign-miniprogram 1.18.0（`t-avatar` / `t-tag` / `t-badge` / `t-icon` / `t-button`） |
| 测试 | vitest 5.1.2（node 环境，纯逻辑单测，不依赖模拟器） |

## 目录结构

```
miniprogram/
  app.ts / app.json / app.wxss        应用入口，onLaunch 注入 tabBar 角标适配器
  pages/mine/index.{ts,json,wxml,wxss}  本单交付的「我的」tab 页
  components/enterprise-card/index     企业卡组件（入参 enterprise / role / size，支持 size="compact"）
  pages/home/index                      首页简化页（tabBar 第 1 项）
  pkg-member/auth/index                 认证申请页（含 mock 审核操作）
  pkg-member/posts|connections|profile|enterprise/index   四个功能入口落地页
  controller/mine-controller.ts         页面控制器：拉取契约、派生视图、写角标
  services/mine.ts                      两路上游接口的路径与传输层（当前为 mock 实现）
  services/certification.ts             mock 认证状态流转
  store/tabbar.ts                       tabBar 角标 store（适配 wx.setTabBarBadge）
  store/session.ts                      会话级演示场景
  mock/mine-data.ts                     6 个演示场景的虚构数据
  utils/mine-view.ts                    纯函数视图派生（徽标 4 态、入口列表、角标计数）
  utils/tabbar-badge.ts                 角标文本换算与一致性判定
  utils/routes.ts                       路由表与「企业资料」编辑/只读路由
  types/mine.ts                         两路接口的响应类型（对接真实后端时以此为准）
tests/                                  单元测试（正向）
tests/negative/                         反向对照用例（故意构造不一致，断言必须判红）
scripts/                                构建与自检脚本
docs/screenshots/                       模拟器截图取证
docs/checks/                            机读证据（AC 状态表、日志）
```

## 环境要求

- Node.js 18 及以上（本机实测 v26.13.1）
- npm 9 及以上（本机实测 11.20.0）
- 微信开发者工具（仅用于本地预览与截图取证，非必需）

## 安装与运行

```bash
npm install
npm run build:npm      # 把 tdesign-miniprogram 的 miniprogram_dist 拷进 miniprogram/miniprogram_npm
npm run typecheck      # tsc --noEmit
npm test               # vitest run（正向用例）
npm run verify         # build:npm + typecheck + test 一次跑完
```

开发者工具打开：导入本目录，编译后进入 `pages/mine/index`。`miniprogram/miniprogram_npm` 由 `npm run build:npm` 生成，未纳入版本库。

## 演示场景

页面通过 query 参数选择 mock 场景，便于逐态验收：

```
pages/mine/index?scenario=unverified        未认证（无企业卡，显示「去认证」）
pages/mine/index?scenario=pending           审核中
pages/mine/index?scenario=verified_admin    已认证 · 企业管理员（企业资料进编辑页）
pages/mine/index?scenario=verified_member   已认证 · 普通成员（企业资料进只读页）
pages/mine/index?scenario=rejected          已驳回（显示驳回原因与「去认证」）
pages/mine/index?scenario=guest             游客态（登录失败，显示提示与重试按钮）
```

不带参数时回落到 `verified_admin`。认证状态可在 `pkg-member/auth/index` 上通过「提交认证申请 / 模拟审核通过 / 模拟审核驳回」三个按钮切换，返回「我的」页时由 `onShow` 重新拉取。

## 数据契约

页面只需要两路上游接口，路径集中在 `miniprogram/services/mine.ts` 的 `MINE_ENDPOINTS`：

| 方法 | 路径 | 用途 | 响应类型 |
| --- | --- | --- | --- |
| GET | `/api/mini/me` | 个人资料、认证状态、所属企业与角色 | `MineProfile` |
| GET | `/api/mini/me/resources/summary` | 审核中/已驳回发布数、对接数 | `ResourceSummary` |

```ts
type CertificationStatus = 'unverified' | 'pending' | 'verified' | 'rejected';
type EnterpriseRole = 'admin' | 'member';

interface MineProfile {
  userId: string;
  nickname: string;
  avatarUrl: string;
  jobTitle: string;
  certificationStatus: CertificationStatus;
  certificationUpdatedAt: string;
  certificationRejectReason?: string;
  enterprise?: { enterpriseId: string; name: string; role: EnterpriseRole; industry: string; memberLevel: string; logoText: string };
}

interface ResourceSummary {
  pendingPublishCount: number;
  rejectedPublishCount: number;
  connectionCount: number;
}
```

对接真实后端只需替换 `MockMineTransport`：`MineTransport` 接口（`fetchProfile` / `fetchSummary`）不变，页面与控制器无需改动。mock 传输带 120ms / 90ms 延迟以模拟网络。

## 关键实现

- **四态认证徽标**：`utils/mine-view.ts` 的 `CERTIFICATION_META` 为每个状态固定 `theme` + `variant` + `icon` + 文案（未认证：default / light-outline / info-circle；审核中：warning / light / time；已认证：success / light / check-circle-filled；已驳回：danger / light / error-circle-filled），四组组合互不相同。
- **「去认证」按钮**：`showCertifyButton = status === 'unverified' || status === 'rejected'`，点击跳 `pkg-member/auth/index`。
- **本企业卡片**：已认证且存在企业时，页面通过 `usingComponents` 引用自建组件 `enterprise-card`，以 `<enterprise-card size="compact" enterprise="{{enterpriseCard.enterprise}}" role="{{enterpriseCard.role}}" />` 渲染紧凑单行卡片（企业名、行业、会员等级、角色）；角色取 `enterprise.role`，展示为「企业管理员 / 成员」。组件入参由 `utils/mine-view.ts` 的 `enterpriseCardProps()` 组装，页面不再内联企业卡标记。
- **功能入口**：「我的发布」角标 = `pendingPublishCount + rejectedPublishCount`（审核中与已驳回之和）；「我的对接」展示 `connectionCount`；「企业资料」按角色路由，管理员进 `?mode=edit`，成员进 `?mode=readonly`。
- **onShow 刷新**：`pages/mine/index.ts` 的 `onShow` 调用 `MineController.refresh()`，每次进入页面都会重新拉取两路契约并重算视图，因此认证通过后返回本页即可见新状态。
- **角标同步**：`MineController.applyData()` 在派生视图后调用 `tabBarStore.setBadge(1, mineBadgeText(summary))`，与入口角标使用同一个计数函数 `publishBadgeCount()`，保证两处恒等；计数为 0 时写入空串以清除角标。
- **游客态**：传输层抛 `GuestError` 时进入游客分支，展示提示文案与「重新加载」按钮，并清除 tabBar 角标。

## enterprise-card 接正式组件时的替换点

本仓库的 `miniprogram/components/enterprise-card/` 是**同契约的组件桩**（需求允许「依赖其他工单的接口时，用接口桩或 mock 先行，并在 README 写明对接点」）。它对外暴露的属性与取值，与后续工单提供的正式 enterprise-card 组件一致：

| 属性 | 类型 | 取值 | 说明 |
| --- | --- | --- | --- |
| `enterprise` | Object | `{ name, industry, memberLevel, logoText }` | 来自 `GET /api/mini/me` 的 `enterprise` 字段；`logoText` 缺省时组件取企业名前两个字 |
| `role` | String | `企业管理员` / `成员`（也接受角色码 `admin` / `member`） | 企业角色，页面取 `enterprise.role` 映射后的中文 |
| `size` | String | `compact` / `medium`（默认 `medium`） | 本页固定传 `compact`：内边距 18rpx 24rpx（默认 32rpx），企业名 27rpx（默认 32rpx） |
| `bind:click` | 事件 | `detail = { name, role }` | 点击卡片；本页用它跳企业资料（管理员编辑页 / 成员只读页） |

替换成正式组件时只需两步，页面无需改造：

1. 把 `miniprogram/pages/mine/index.json` 的 `usingComponents["enterprise-card"]` 从 `../../components/enterprise-card/index` 改成正式组件的路径（例如 `tdesign-miniprogram/enterprise-card/enterprise-card` 或对应工单给出的包路径）；
2. 删除本仓库 `miniprogram/components/enterprise-card/` 目录。

`pages/mine/index.wxml` 里的 `<enterprise-card size="compact" enterprise="{{enterpriseCard.enterprise}}" role="{{enterpriseCard.role}}" bind:click="onEnterpriseTap" />`，以及 `utils/mine-view.ts` 的 `enterpriseCardProps()` 组装的入参，都不需要改动。**若正式组件的属性名或取值与本表不一致，改的也只是这一个页面文件里的属性绑定与 `enterpriseCardProps()` 的映射，不涉及页面结构与业务逻辑。**

反向验证：`tests/enterprise-card.spec.ts` 断言页面 json 注册了该组件、wxml 以 `size="compact"` 使用它、内联卡片标记已移除、组件实例的 properties 与 `enterpriseCardProps()` 一致；`scripts/mutation-check.mjs` 的第 4 个变异会把 wxml 里的 `size="compact"` 改坏，套件必须变红。

## 测试与校验

```bash
npm run typecheck              # 期望 exit 0
npm test                       # 期望 4 个文件 / 42 个用例全绿
node scripts/negative-control.mjs   # 反向对照：故意构造不一致，期望 6 个用例判红通过
node scripts/mutation-check.mjs     # 变异测试：4 处真实破坏，期望正向套件全部变红
```

本机实测（详见 `docs/checks/selftest.log`）：

| 命令 | 退出码 | 结果 |
| --- | --- | --- |
| `node scripts/build-npm.mjs` | 0 | 1191 files / 1533408 bytes |
| `npx tsc --noEmit` | 0 | 无输出 |
| `npx vitest run` | 0 | 4 files / 42 tests passed |
| `node scripts/negative-control.mjs` | 0 | 6 tests passed |
| `node scripts/mutation-check.mjs` | 0 | 4 个变异全部使正向套件变红 |

反向对照不是「没崩」：`tests/negative/` 里故意构造「漏算已驳回数」「角标文本陈旧」「角标计数与入口不一致」等错误输入，断言一致性判定必须返回不一致；`scripts/mutation-check.mjs` 则直接改坏 `publishBadgeCount()`、徽标文案、角标写入与页面传给企业卡的 `size="compact"`，验证正向套件确实会变红，跑完逐字节还原源文件。

## 取证材料

| 文件 | 内容 |
| --- | --- |
| `docs/checks/ac-states.log` | AC 状态取证表，固定 5 列 `AC编号\|状态项\|期望值\|实测值\|证据文件`，每行期望值=实测值 |
| `docs/checks/selftest.log` | 构建 / 类型检查 / 单测 / 反向对照 / 变异测试的退出码 |
| `docs/checks/negative-control.log` | 反向对照原始输出 |
| `docs/checks/mutation-check.log` | 变异测试原始输出 |
| `docs/checks/ac2-onshow.log` | 认证前后 onShow 刷新的模拟器实测记录 |
| `docs/checks/ac1-enterprise-card.log` | enterprise-card 组件实例与其 properties（size / role / enterprise.*）的模拟器实测记录 |
| `docs/checks/ac3-badge.log` | 入口角标与 tabBar 角标一致性的模拟器实测记录（含反向对照） |
| `docs/screenshots/ac1-*.png` | 未认证 / 审核中 / 已认证企业管理员 / 已认证普通成员 / 已驳回 / 游客 6 种状态截图 |
| `docs/screenshots/ac2-*.png` | 认证前 → 认证页 → 认证通过后返回本页 3 张截图 |
| `docs/screenshots/ac3-*.png` | 角标一致、强制陈旧角标、onShow 恢复 3 张截图 |

## 已知缺口

- 两路上游接口均为 mock（`MockMineTransport`），未接入真实后端；契约类型已按 `types/mine.ts` 固化，替换传输实现即可对接。
- 认证申请的提交/审核接口不在本单范围内，认证页用本地 mock 状态驱动状态流转。
- 未提供真机录屏：微信开发者工具模拟器不支持导出视频，AC2 以单测 + 模拟器页面数据实测记录取证（见 `docs/checks/ac2-onshow.log`）。
- 「我的对接」「个人资料」「我的发布」三个落地页为简化页，仅用于验证路由可达，业务内容不在本单范围内。
