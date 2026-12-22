# 会员空间平台 · 会员 360「时间线」原型

订单 3098 的可点击前端原型：会员 360 详情页的「时间线」标签，覆盖 5 类事件展示、类型多选与时间范围筛选、
「记录互动」抽屉、4 种状态（空态 / 筛选无结果 / 加载失败 / 提交失败）、以及对接事件与活动事件的跳转落点。

全部数据为内存桩（`src/lib/mockApi.ts`），不发起任何真实网络请求，不含真实客户信息。
运行要求 **Node ≥ 20.19**（Vite 7 的下限）：`npm run check:ac1-coverage` 用 `tsx` 加载 `src/lib/*.ts`，`tsx` 已声明在 `devDependencies`（`^4.23.15`），`npm install` 后即可运行，不需要更老的 Node 上做额外配置。

## 技术栈

| 类别 | 选型 | 版本 |
| --- | --- | --- |
| 框架 | React + TypeScript | 18.3.1 / 5.9.3 |
| 组件库 | TDesign React + 图标 | 1.19.0 / 0.6.12 |
| 路由 | react-router-dom（HashRouter） | 6.30.1 |
| 构建 | Vite | 7.3.8 |
| 测试 | Vitest + Testing Library + jsdom | 3.2.7 / 16.3.3 / 26.1.0 |
| 截图取证 | playwright-core 驱动本机 Edge | 1.65.2 |
| 录屏取证 | 本机 Edge + ffmpeg（gdigrab 采集），合成为 GIF | ffmpeg 6+ / playwright-core 1.65.2 |

## 运行与验证

```bash
npm install          # 安装依赖（版本已锁定在 package.json）
npm run typecheck    # 类型检查
npm test             # 20 条用例：AC1/AC2/AC3/AC4 + 筛选 + 分页 + AC1 覆盖自检
npm run build        # 生产构建，产物在 dist/
npm run preview      # 本地预览构建产物
```

截图与证据日志（需要本机 Edge，且先把 preview 打印出的本地地址写进环境变量）：

```bash
$env:PREVIEW_ORIGIN='<preview 打印出来的本地地址>'
npm run screenshots  # 写入 docs/evidence/*.png 与 docs/checks/*.log
```

AC4 的点击跳转录屏（`docs/evidence/13-ac4-clickthrough.gif`）由 `scripts/record-ac4-clicks.mjs` 现场录制：
脚本用 playwright-core 以有头窗口驱动本机 Edge，发出真实的指针移动与按下事件，同时用 ffmpeg 的
`gdigrab` 采集浏览器窗口区域（含地址栏，跳转后的 hash 路由直接可见），最后合成 GIF 并写出逐帧取值日志。

```bash
$env:PREVIEW_ORIGIN='<preview 打印出来的本地地址>'
$env:FFMPEG_PATH='<ffmpeg 可执行文件>'   # 若 ffmpeg 已在 PATH 可省略
node scripts/record-ac4-clicks.mjs       # 写入 docs/evidence/13-ac4-clickthrough.gif 与 docs/checks/ac4-recording.log
```

录制脚本要求：Windows 可交互桌面、已安装 Edge、ffmpeg 带 `gdigrab` 采集支持。录制时脚本会向页面注入
一层跟随指针的高亮圆环与点击波纹（仅用于看清点击位置，产品代码与页面本身不含该层，日志中亦有声明）。

这段录屏完整覆盖 AC4 要求的两条路径：① 对接事件「与云栖材料完成首批撮合」展开后点「查看商机详情」→ 商机示意页；
② 活动事件「报名「产业对接沙龙（第 12 期）」」点卡片主体 → 活动示意页。两次跳转的地址栏 hash 与落地页标题都在同一段录屏里。

## 分页与计数口径（8 / 32）

时间线接口按分页返回：会员 M-2001 共 32 条事件、每页 8 条。首屏只渲染第 1 页 8 条，列表底部常驻
`已加载 8 / 32 条 · 每页 8 条` 与「加载更多」；续取到 16、24 条，第四次取满 32 条后显示「已全部加载」。

- 加载失败（`?scenario=loadError`）时点「重新加载」**只重取第 1 页 8 条**，错误态正文直接写明「每页 8 条」，
  余下 24 条仍走「加载更多」，不会一次给全；筛选条件与已填草稿不丢。
- 该口径由 `src/__tests__/load-more.spec.tsx`（8 → 16 → 24 → 32）与 `src/__tests__/ac3-states.spec.tsx`
  （重试后 `已加载 8 / 32 条`，再点三次到 32）双向断言，不靠文案自证。

## AC1 子类型覆盖（机器核对）

需求点名的 5 大类 · 16 子类型逐条对到真实事件，复核命令 `npm run check:ac1-coverage`
（等价于 `tsx scripts/report-ac1-coverage.mjs`，写 `docs/checks/ac1-coverage.log`；`npm install` 后即可运行）：

| 类别 | 需求点名子类型 | 事件 id（条数） |
| --- | --- | --- |
| 互动记录 | 拜访 / 电话沟通 / 微信沟通 | ev-i-1901、ev-i-1904（2）；ev-i-1902、ev-i-1905（2）；ev-i-1903、ev-i-1906（2） |
| 活动参与 | 报名 / 签到 / 缺席 | ev-a-1901、ev-a-1904（2）；ev-a-1902、ev-a-1905（2）；ev-a-1903、ev-a-1906（2） |
| 资源对接 | 发起 / 对方接受 / 撮合成功 / 关闭 | ev-m-1903、ev-m-1907（2）；ev-m-1902、ev-m-1906（2）；ev-m-1901、ev-m-1905（2）；ev-m-1904、ev-m-1908（2） |
| 服务工单 | 报修 / 访客登记 / 会议室预订 | ev-s-1902、ev-s-1905（2）；ev-s-1903、ev-s-1906（2）；ev-s-1901、ev-s-1904（2） |
| 合同变更 | 续约 / 扩租 / 退租 | ev-c-1901、ev-c-1904（2）；ev-c-1902、ev-c-1905（2）；ev-c-1903、ev-c-1906（2） |

合计 32 条事件、16 个唯一子类型（每个子类型各 2 条）；断言同时校验「无需求外子类型」「每类 ≥2 条」，逻辑见 `src/lib/coverage.ts`，
用例见 `src/__tests__/ac1-coverage.spec.ts`。运行期无外部服务：`git grep -n "fetch(" -- src ':!src/__tests__'`
0 命中（源码里带 fetch 字样的只有 mockApi 的函数名 `fetchTimeline`），不连数据库、不请求任何域名。

## 原型入口（hash 路由）

| 入口 | 说明 |
| --- | --- |
| `#/members/M-2001/timeline` | 正常数据：32 条事件、5 类齐全、分页 8 条/页 |
| `#/members/M-2999/timeline?scenario=empty` | 新入会会员，0 条事件的空态 |
| `#/members/M-2001/timeline?scenario=loadError` | 首屏取数失败（503），可点「重新加载」 |
| `#/members/M-2001/timeline?scenario=submitError` | 记录互动提交失败，已填内容保留 |
| `#/opportunities/opp-3101?from=M-2001` | 商机详情示意页（资源对接事件落点） |
| `#/activities/act-4101?from=M-2001` | 活动详情示意页（活动事件落点） |
| `#/boards` | 4 种状态画板 + 5 类事件样式示例 + 全部入口 |

页面右上角「演示情景」下拉可直接切换四种情景；切换后地址栏的 `scenario` 参数同步变化，便于分享复现。

## 目录结构

```
src/
  lib/           类型、格式化（金额按分）、校验、演示数据、内存接口桩
  components/    时间线项、筛选条、状态面板、记录互动表单与抽屉、5 类样式示例
  pages/         会员 360 时间线页、画板页、商机与活动示意页
  __tests__/     AC1/AC2/AC3/AC4、筛选、分页用例
  test/          测试环境桩与查询助手
scripts/         capture-screenshots.mjs（截图取证）、record-ac4-clicks.mjs（AC4 录屏）、report-ac1-coverage.mjs（覆盖自检）
docs/checks/     命令行与取值日志
docs/evidence/   截图与 AC4 录屏（13-ac4-clickthrough.gif）
```

## 约定与边界

- 金额一律以「分」为单位存储（`cents` 字段），展示时统一格式化为两位小数，例如 `1280000 分（¥12,800.00）`。
- 事件按发生时间倒序；共 32 条、每页 8 条，首屏 8 条，滚动到底部或点「加载更多」续取（16 → 24 → 32）；重试只重取第 1 页。
- 演示时钟固定为 2026-12-10 10:00（`src/lib/format.ts` 的 `DEMO_NOW`），保证用例与截图可复现。
- 本原型只实现「时间线」标签页；概览、合同、服务、联系人、商机等标签在原型中置灰。
- 商机详情与活动详情为示意页，只保证跳转落点正确，完整页面属于对应业务模块。
- 不引入任何境外 SDK 或外部字体；构建产物除 TDesign 与 React 外无第三方运行时依赖。
