# 会员空间平台小程序 · 双列瀑布流活动卡片组件

工单 2196【S3-MINI-048】的可复用组件交付：双列瀑布流活动卡片 `components/event-waterfall`
（含子组件 `components/event-card`），按图片实际高度把活动分配到左右两列，并保证两列高度差在阈值内。

- 技术栈：微信原生小程序 + TypeScript + TDesign 小程序组件（只用 t-tag / t-image / t-icon）
- 布局算法：纯函数层 `miniprogram/utils/waterfall-layout.ts`，不依赖任何小程序运行时 API
- 测试：vitest 3，24 条用例覆盖高度分配、追加稳定性、空列表与异常输入
- 数据：30 条虚构 mock 活动（`miniprogram/utils/mock-events.ts`），不含任何真实企业或个人数据

## 1. 目录结构

```
miniprogram/
  components/
    event-waterfall/       双列瀑布流容器（分列 + 骨架态 + 触底结束态）
    event-card/            活动卡片（封面、角标、标题、时间、空间名、剩余名额、锁形图标）
  utils/
    waterfall-layout.ts    纯逻辑层：封面高度、标题行数、卡片高度、双列分配、展示文案
    mock-events.ts         示例页用的 30 条虚构活动
  pages/
    event-waterfall-demo/  示例页：30 条 mock 卡片、触底追加第二页、骨架与结束态
  assets/covers/           6 张示例封面 + 占位图 + 1 个故意损坏的封面
tests/
  waterfall-layout.test.ts 高度分配函数单元测试
scripts/
  render-layout-report.mjs 生成布局报告与机器可读 AC 状态日志
docs/checks/
  layout-report.md         左右列分配明细（人读）
  ac-states.log            逐条 AC 的机器可读状态日志
  layout.json              分配结果原始数据（机读）
```

## 2. 依赖与运行环境

| 项 | 值 |
| --- | --- |
| Node.js | 18 及以上（开发环境实测 v26.13.1） |
| npm | 10 及以上（开发环境实测 11.20.0） |
| TypeScript | 5.9.3 |
| vitest | 3.2.7 |
| tdesign-miniprogram | 1.18.0 |
| miniprogram-api-typings | 5.3.1（仅类型检查用） |
| 微信开发者工具 | 基础库 3.18.2（实测），AppID 使用测试号 |

安装依赖：

```bash
npm install
cd miniprogram && npm install && cd ..
```

小程序侧的 `miniprogram_npm/` 是「构建 npm」产物，不入库。集成方 clone 后在微信开发者工具里
执行「工具 → 构建 npm」即可重建（`miniprogram/package.json` 已声明 tdesign-miniprogram 依赖）。

## 3. 运行与测试

```bash
npm run typecheck   # tsc --noEmit，类型检查
npm test            # vitest run，24 条用例
npm run build:mp    # tsc -p tsconfig.build.json，产出 dist/
npm run report      # 生成 docs/checks/ 三份证据
npm run verify      # 以上四步串起来
```

期望输出（实测）：

- `npm test`：Test Files 1 passed，Tests 24 passed (24)，退出码 0
- `npm run typecheck`：无输出，退出码 0
- `npm run report`：`AC1 高度差 531 rpx ≤ 最高卡片 699 rpx → PASS`、`AC2 追加后前 10 张位置不变 → PASS`

## 4. 布局规则（需求原文对应）

| 规则 | 实现位置 | 说明 |
| --- | --- | --- |
| 两列，列间距 16rpx | `components/event-waterfall/index.wxss` | `gap: 16rpx` |
| 卡片宽度 =（屏幕宽 − 48rpx）/ 2 | `utils/waterfall-layout.ts` `calcCardWidth` | 750rpx 基准下为 351rpx |
| 封面高度 = cover_h / cover_w，比例限制 0.75–1.5 | `calcCoverHeight` | 超出按 aspectFill 裁切 |
| 逐条放入当前累计高度更低的一列 | `assignColumns` | 累计高度 = 封面高度 + 标题行数 × 行高 + 固定文字区 + 内边距 |
| 已渲染卡片位置不因追加而改变 | `assignColumns` 的前缀稳定性 + `isAppendStable` | 见下方第 5 节 |
| 标题最多两行，超出省略 | `calcTitleLines` + `event-card/index.wxss` 的 `-webkit-line-clamp: 2` | |
| remaining ≤ 5 显示「仅剩 N 席」 | `formatRemaining` | 阈值常量 `LAYOUT_CONST.remainingThreshold` |
| locked=true 显示锁形图标 | `event-card/index.wxml` | t-icon name="lock-on" |
| 封面懒加载，失败显示占位图 | `event-card/index.wxml` | t-image `lazy` + `slot="error"` |
| 点击卡片触发 tap 并带出 id | `event-card` → `event-waterfall` → 页面 | `triggerEvent('tap', { id })` |

## 5. 验收标准逐条对照

### AC1 · 高度分配函数单元测试

判据命令：`npm test`
期望值：`Tests 24 passed (24)`，退出码 0；其中「给定 10 条已知宽高的数据，左右列总高度差不超过最高的单张卡片高度」用例断言
`columnHeightDiff(assignColumns(TEN_ITEMS, 351)) ≤ maxCardHeight(...)`。
实测值：高度差 531 rpx ≤ 最高单张卡片 699 rpx，PASS。
证据：`tests/waterfall-layout.test.ts`、`docs/checks/layout-report.md`、`docs/checks/layout.json`。

失败长相：若某张卡片的估算高度依赖了它在列表中的位置（例如把「当前列剩余高度」算进卡片高度），
则 `isAppendStable` 与逐步不变量两条用例会同时变红，报
`expected 531 to be less than or equal to 300` 一类的差值断言失败。

### AC2 · 追加第二页数据后第一页卡片位置不变

判据命令：`npm test`
期望值：`isAppendStable(20 条数据, pageSize=10)` 为 true；前 10 张卡片的 `column`、`estimatedHeight`、
`coverHeight`、`titleLines` 与「只分配第一页」时逐项相等。
实测值：全部一致，PASS。
证据：`tests/waterfall-layout.test.ts` 的「验收标准 2」分组三条用例、`docs/checks/layout-report.md` 的第二张对照表。

失败长相：若分配改成「按序号奇偶分列」或「每页重新平衡」，前 10 张里至少有一张的 `column` 会翻转，
断言 `expect(full.cards[i].column).toBe(headOnly.cards[i].column)` 报
`expected 1 to be 0`。

### AC3 · 截图中能看到闭门会角标、「仅剩 N 席」提示、锁形图标三种状态

判据命令：`npm test`（文案与判定逻辑）+ 微信开发者工具模拟器截图（见交付正文的截图清单）
期望值：`isClosedDoor` 对「闭门会」为 true、对「公开课」为 false；`formatRemaining(3) === '仅剩 3 席'`、
`formatRemaining(30) === ''`；`locked` 为 true 时卡片右上角渲染 t-icon。
实测值：三条断言全部通过；模拟器截图里可见闭门会角标、「仅剩 N 席」红色提示与右上角锁形图标。
证据：`tests/waterfall-layout.test.ts` 的「展示文案」分组、`docs/checks/ac-states.log`、
截图 `docs/screenshots/iphone-se-events-states.png`（iPhone 6/7/8 = 375×667）与
`docs/screenshots/iphone-15-pro-max-list.png`（iPhone 15 Pro Max = 430×932）。

失败长相：若阈值写成 `remaining < 5`，则 `formatRemaining(5)` 会返回空串，
「仅剩 N 席」用例报 `expected '仅剩 5 席' to be ''`。

### AC4 · 封面加载失败时显示占位图

判据命令：模拟器打开示例页，第 4 条 mock 的封面地址指向故意损坏的 PNG
期望值：t-image 触发 error 事件，`slot="error"` 渲染 `/assets/covers/placeholder.png`，卡片高度不变。
实测值：截图中该卡片显示灰底占位图与「封面加载失败」提示，其余 11 条正常显示封面。
证据：`docs/screenshots/iphone-se-cover-fallback.png`（iPhone 6/7/8）、
`docs/screenshots/iphone-15-pro-max-list.png`、`miniprogram/assets/covers/placeholder.png`、
`miniprogram/assets/covers/broken-cover.png`。

实现要点：`t-image` 必须**同时**满足两个条件才会渲染自定义 error 插槽 ——
① 组件上挂 `error="slot"`；② 子节点写 `<view slot="error">`。只写 slot 而不传 `error="slot"`，
`t-image` 会走默认分支，只渲染一个灰色的 `t-icon name="close"` 叉号，占位图与「封面加载失败」文案都不出现。

失败长相：若漏掉 `error="slot"`，截图里封面区只剩灰底 + 一个叉号，看不到占位图与提示文案；
若删掉 `slot="error"` 整段，则同一位置同样只剩叉号。

## 6. 对接点

本单只依赖 `GET /api/mini/events` 的返回结构，字段为
`id / title / cover_url / cover_w / cover_h / start_at / venue_name / event_type / access_level / remaining / badge / locked`。
示例页用 `miniprogram/utils/mock-events.ts` 的 30 条虚构数据代替真实接口；
接真实接口时只需把 `pages/event-waterfall-demo/index.ts` 里的 `createMockEvents()` 换成
`wx.request` 取数，其余渲染与分列逻辑不用改。分页追加请在 `onReachBottom` 里把新一页
`concat` 到 `items`，组件会自动重新分配并保持已有卡片位置不变。

## 7. 敏感信息

本仓库不含任何平台密钥、口令、本机地址或真实客户信息；示例数据全部虚构。
