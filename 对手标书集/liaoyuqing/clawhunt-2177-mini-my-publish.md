# 会员空间平台小程序 · 我的发布（pkg-resource/my-publish）

分包页 `pkg-resource/my-publish/index` 的完整实现：六个状态 Tab、按状态区分的操作、二次确认、计数与角标同步、上拉加载与下拉刷新、每 Tab 独立空态。数据全部来自本地 mock，接口约定与真实后端一致，接入时只需替换 `services/resource.ts`。

## 技术栈

- 微信小程序原生（WXML/WXSS/TS），TS 由 `useCompilerPlugins: ["typescript"]` 编译
- TDesign 小程序组件 `tdesign-miniprogram@1.18.0`（tabs / tab-panel / tag / button / icon / loading）
- 单元测试 vitest 2.1.8 + TypeScript 5.6.3

## 运行

```powershell
npm install
npm run build:npm          # 把 tdesign 产物复制到 miniprogram/miniprogram_npm
```

用微信开发者工具导入仓库根目录（`project.config.json` 的 `miniprogramRoot` 为 `miniprogram/`）。工程使用测试号 appid，无需真实 AppID。

配置只从环境变量读取，缺一个就构建失败，没有内置默认值：

```powershell
$env:MINI_APP_API_BASE="https://<接口域名>/v1"
$env:MINI_APP_ENV="dev"      # dev | test | prod
npm run gen:config           # 生成 miniprogram/config.generated.ts（不提交）
```

缺任何一个变量时 `npm run gen:config` 打印 `[ConfigError] 缺少必需的环境变量：...` 并以 1 退出；`MINI_APP_ENV` 不在枚举内、或接口地址不是 https 同样抛 ConfigError。校验逻辑在 `miniprogram/core/config.ts`，由 `tests/config.test.ts` 实测。

## 测试

```powershell
npm run typecheck            # tsc --noEmit
npm test                     # vitest run
npm run verify:reverse       # 反向对照：改坏 → 变红 → 还原 → 变绿
```

当前结果：`Test Files 10 passed (10)`、`Tests 94 passed (94)`；类型检查 exit_code=0。证据在 `docs/checks/`。

## 目录

```
miniprogram/
  core/            纯逻辑（不依赖 wx，全部被单测覆盖）
    constants.ts   六状态、Tab 顺序与各自空态文案、7 天预警阈值、存储键
    types.ts       资源、summary、列表响应、角标类型
    expiry.ts      自然日到期天数计算与橙色预警判定
    status.ts      各状态可用操作与状态流转图
    summary.ts     计数规整、待处理数、角标文案、操作后计数修正
    badge.ts       角标状态构建与写入（存储 + tabBar）
    permissions.ts 同事发布判定
    view-model.ts  列表项展示模型（标签、指标、时间、到期文案）
    paging.ts      分页状态与去重追加
    flows.ts       删除/下架确认文案、下架原因、续期提示
    config.ts      环境变量配置校验（缺一个就抛 ConfigError）
    mock/store.ts  18 条虚构数据与增删改查
  services/        resource / session / badge 的 wx 适配层
  pages/           资源广场与「我的」页
  pkg-resource/    my-publish（本单页面）与 publish-edit（发布第 2 步）
tests/             10 个测试文件
scripts/           build-npm / gen-config / gen-checks / reverse-control
docs/checks/       证据日志
docs/screenshots/  截图
```

## 六个状态 Tab 与单页多入口（如何用入口参数造状态）

六个 Tab 是同一个页面实例的不同状态，页面支持入口参数 `tab`，取值 `draft|reviewing|published|rejected|offline|expired`；缺省或非法值落到 `draft`（`miniprogram/pkg-resource/my-publish/index.ts:50` 的 `isResourceStatus` 守卫）。切换 Tab 与带参进入走同一套渲染与路径（`onLoad` → `refresh` / `onTabChange` → `refresh`），不绕过任何判定，因此截图反映的是真实运行状态，不是写死的静态页。

造状态的三种方式：

1. 开发者工具编译模式：`project.config.json` 的 `condition.miniprogram.list` 已预置 6 条（草稿 / 审核中 / 已上架 / 已驳回 / 已下架 / 已过期），点击工具栏「编译模式」下拉即可直接进入指定状态。
2. 手动改启动参数：在工具栏「添加编译模式」里填页面 `pkg-resource/my-publish/index`，启动参数填 `tab=published` 这类键值对，重新编译即进入该状态。
3. 代码内导航：`wx.navigateTo({ url: '/pkg-resource/my-publish/index?tab=offline' })`。

已驳回与已下架的「查看原因并修改 / 修改后重新提交」会跳到 `pkg-resource/publish-edit/index?step=2&mode=edit&id=<资源 id>`，第 2 步按 id 读回原标题、类型、分类、有效期与驳回原因。

演示数据固定 18 条，六个状态的条数依次为 2 / 1 / 12 / 1 / 1 / 1；已上架 12 条等于「第一页 10 条 + 第二页 2 条」，正好可演示上拉加载与「没有更多了」。

## 接口约定（mock 与真实实现一致）

- `GET /api/v1/resources/mine?status=&page=&page_size=` → `{ items, total, page, pageSize, hasMore, summary }`
- `GET /api/v1/resources/mine/summary` → `{ counts: { draft, reviewing, published, rejected, offline, expired }, updatedAt }`
- `POST /api/v1/resources/{id}/offline`（body：`reason`）、`POST /api/v1/resources/{id}/renew`、`POST /api/v1/resources/{id}/resubmit`、`DELETE /api/v1/resources/{id}`

对接点在 `miniprogram/services/resource.ts`：把 `createResourceService()` 的实现换成 `wx.request` 即可，页面与纯逻辑层不需要改动。

## 证据索引

| 位置 | 内容 |
| --- | --- |
| docs/checks/01-typecheck.log | tsc --noEmit 的命令、exit_code、真实末行 |
| docs/checks/02-test.log | vitest run 的命令、exit_code、文件与用例统计行、真实末行、用例分布 |
| docs/checks/03-ac-states.log | AC 状态台账，固定字段 AC / 检查项 / 期望值 / 实测值 / 证据文件 |
| docs/checks/04-reverse-control.log | 反向对照三条，每条含改坏后的失败断言原文、失败用例数、还原后的通过数 |
| docs/screenshots/INDEX.md | 17 张截图的逐张说明与对应 AC |
| docs/screenshots/*.jpg | 模拟器实拍截图（六状态 Tab、即将到期、同事发布、二次确认、角标同步、空态、分页、第 2 步回显） |

## 反向对照

`npm run verify:reverse` 会在临时副本里逐个改坏三处关键实现（7 天预警阈值、删除确认里的不可恢复措辞、角标写存储），跑对应用例确认转红，再还原确认转绿。记录在 `docs/checks/04-reverse-control.log`。

## 已知边界

- 未接入真实后端与登录态：`services/session.ts` 直接返回演示身份。
- 微信开发者工具模拟器不能导出视频，AC3 用截图 + 页面数据断言替代录屏，同时有单测覆盖。
- 发布页只实现第 2 步回显（本单范围是「已驳回/已下架」进入修改并回显），第 1 步与资源创建不在本单范围。
