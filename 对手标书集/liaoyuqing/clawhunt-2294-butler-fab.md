# 管家悬浮入口组件 butler-fab（会员空间小程序）

单据 2294【S3-MINI-080】的交付仓库：全局悬浮入口组件 `components/butler-fab`、统一注入的 Behavior `butlerFabBehavior`，以及扫描 `app.json` 全部页面的接入检查脚本。

## 一、跑法与结果

```
# 一条命令即得接入检查结果（missing_not_excluded = 0）
npm ci && npm run build && npm run check:pages

npm ci
npm run build          # TypeScript -> 小程序可直接运行的 js（build 产物不入库，先构建）
npm run typecheck      # tsc --noEmit，退出码 0
npm run test           # vitest run，5 个测试文件、42 个用例
npm run check:pages    # 扫描 app.json 的全部页面；脚本对每个页面读 .ts/.js 两种后缀，未接入且不在排除名单即计入 missing
npm run evidence       # 需要本机微信开发者工具与已登录的小程序项目
npm run fresh          # 清干净构建产物后跑 typecheck + test + check:pages + 取证
```

最近一次实测输出（2026-11-30）：

- `npx vitest run` → Tests 42 passed，退出码 0（5 个测试文件）。
- `node scripts/check-adoption.mjs` → `{"scanned":10,"adopted":6,"excluded":4,"missing_not_excluded":0,"missing_pages":[]}`，退出码 0。
- 证据脚本产出的截图与探针 JSON 在 `docs/evidence/`。

## 二、组件与 Behavior

组件位于 `miniprogram/components/butler-fab/`（`butler-fab.ts` / `.wxml` / `.wxss` / `.json`）。圆形 112rpx，管家图标与未读红点；默认距右 32rpx、距底 160rpx（tabBar 与安全区之上）；用 movable-area / movable-view 承载，松手后吸附到较近的一侧边缘，位置写入本地缓存（键为 `butler_fab_position_v1::<站点>::<会话短哈希>`，按站点与会话隔离，换账号不继承上一个人的位置），新页面 attached 时读回；页面传 `bottomOffset` 时可继续抬高，越界值按 0 处理。

Behavior 位于 `miniprogram/behaviors/butler-fab-behavior.ts`，承担三件事：把组件需要的上下文暴露给页面（`getButlerContext()` 由页面实现，只传 id 之类的轻量标识）、按 `butler-fab-exclusions.ts` 判定当前页面是否在排除名单内、以及把长列表滚动的透明度与回到前台时的未读查询串起来。几何换算集中在 `butler-fab-geometry.ts`。

## 三、新页面接入写法

在 `miniprogram/app.json` 里全局注册组件：

```json
{ "usingComponents": { "butler-fab": "/components/butler-fab/butler-fab" } }
```

页面 JS 里挂上 Behavior 并实现上下文：

```
behaviors: [butlerFabBehavior],
methods: {
  getButlerContext() {
    return { id: this.data.eventId };
  }
}
```

页面 WXML 末尾放组件，绑定 Behavior 下发的渲染快照；需要避开底部固定栏时再传 `bottomOffset`：

```html
<butler-fab
  id="butlerFab"
  fab-layer="butler-fab-layer"
  display="{{fabComponent}}"
  bind:layoutchange="onFabLayout"
  bind:dragend="_butlerFabOnDragEnd"
  bind:fabtap="_butlerFabOnTap"
/>
```

- `display` 是 Behavior 每次变化后写入 `page.data.fabComponent` 的渲染快照（可见性、吸附边、间距、距底高度、底部抬高量、entry_page），组件据此绘制；
- `fab-layer` 是页面 WXSS 里定义的定位层样式（fixed 铺满窗口），组件通过 externalClasses 接收，作为 movable-view 的坐标系；
- 底部有固定栏的页面（如活动详情的报名栏）额外传 `bottomOffset="{{fabBottomOffset}}"`，值为「固定栏高度 rpx + 12rpx 间距」；
- 自带上下文的页面实现 `getButlerContext()`（只回传 id），点击时跳 `pages/butler/chat?entry_page=<page>&ctx=<id>`。

接入完成后跑 `npm run check:pages`（等价于 `node scripts/check-adoption.mjs`，不需要事先构建：脚本第一步会自动执行 `node scripts/build.mjs`，且构建幂等），脚本会列出每个页面的 behaviors / 组件 / 状态，`missing_not_excluded` 必须为 0。只想检查、不想要构建产物时加 `--no-build`。

## 四、排除名单

`miniprogram/behaviors/butler-fab-exclusions.ts` 里写死了四类页面，按完整路径精确匹配（带 query 也能识别，同目录下的其它页面不在排除内）：

| 页面路径 | 原因 |
| --- | --- |
| pages/butler/chat | 管家对话页本身 |
| pages/auth/privacy | 隐私首次授权页 |
| pages/ticket/ticket | 电子票页 |
| pages/staff/scan | 员工扫码页 |

## 五、逐条 AC 的证据位置

| AC | 证据 |
| --- | --- |
| 1 检查脚本报未接入且未排除的页面数为 0 | `node scripts/check-adoption.mjs` 输出的 SUMMARY 行；`tests/adoption-check.test.ts` |
| 2 拖动松手吸附最近边缘、跨页面保持 | 探针 `docs/evidence/probe-02-snap-left.json`、`probe-03-cross-page.json`，截图 `shot-02-snap-left-edge.jpg`；`tests/snap-and-cache.test.ts` |
| 3 活动详情页跳转参数含 entry_page 与活动 id | `tests/jump-and-exclusion.test.ts`；探针 `probe-04-event-detail.json`、截图 `shot-04-event-detail-jump.jpg` |
| 4 带底部报名栏的页面中按钮不遮挡报名栏 | 探针 `probe-04-clearance.json`（gapPx 103.99，报名栏高 126px），截图 `shot-05-signup-bar-clearance.jpg` |
| 5 排除名单 4 类页面不显示按钮 | `tests/jump-and-exclusion.test.ts`；截图 `shot-07-excluded-ticket.jpg`、`shot-08-excluded-privacy.jpg`、`shot-09-excluded-butler-chat.jpg` |

## 六、已知边界

1. 小程序页面全部为虚构数据（活动、文章、空间、会员中心均为桩页面），只用来证明组件在真实页面结构下的接入形态与几何位置。
2. 未读红点走 `GET /api/mini/butler/unread` 的 mock 客户端（`miniprogram/services/butler-client.ts`），真实接口接入时替换该层即可，组件与 Behavior 不改。
3. `npm run evidence` 依赖本机微信开发者工具的自动化端口与已登录会话；没有开发者工具的环境只能跑前三步，截图与探针以仓库内已有产物为准。
4. `.js` 编译产物与页面级 json 不入库（见 `.gitignore`），克隆后先执行 `npm run build` 再用开发者工具打开；`npm run fresh` 会清干净产物从头验证一遍。组件声明文件 `components/butler-fab/butler-fab.json` 是唯一入库的 json。
5. 未读接口在 mock 模式下地址为 `https://mock.local/api/mini/butler/unread`（小程序 `wx.request` 要求绝对地址），由 `miniprogram/app-mock.js` 在 build 时挂到 `app.js` 顶部拦截，不会出网；构建时设置环境变量 `BUTLER_API_BASE` 即切到真实网关并关闭 mock。
