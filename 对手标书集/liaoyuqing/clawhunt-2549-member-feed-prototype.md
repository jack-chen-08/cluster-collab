# 会员动态信息流原型（S1-PROTO-029 · 工单 2549）

会员小程序 `pages/feed/index` 的**可点击高保真原型**：375 × 812 单页，纯静态 HTML/CSS/JS，无任何外部依赖与网络请求，全部数据为虚构 mock。

## 1. 如何打开

| 方式 | 操作 | 说明 |
| --- | --- | --- |
| 直接双击 | 用 Chrome / Edge / Safari 打开仓库根目录的 `index.html` | 不依赖服务器，`file://` 即可运行 |
| 本地静态服务（可选） | 在仓库根目录执行 `python -m http.server 8080`，再在浏览器访问本机 8080 端口的 `index.html` | 只为方便；不是必需 |
| 画板墙 | 打开 `boards.html` | 18 帧 375×812 静态画板，含推荐/关注/本楼层三个独立帧 |
| AC2 录屏 | 打开 `docs/screens/report-flow.mp4`（11.867 秒，H.264/MP4，750×1624） | 本机 Edge（headless）真实点击 + 实时抓帧：点「⋯」→ 举报 → 4 个原因 → 选「不实信息」→ 提交 → 「已提交，感谢反馈」→ 该动态从列表消失 |

`index.html` 右侧说明栏可以直接跳到任意状态（关注为空 / 无动态 / 加载骨架 / 评论发送失败 / 网络异常 / 审核中 / 被驳回 / 已折叠 / 举报弹层 / 评论浮层 / 发布浮层），也可以点「重置演示数据」。
截屏取证用 `?bare=1` 隐藏桌面说明栏，只留手机画面（例如 `index.html?bare=1&state=mine-rejected`）。

## 2. 文件结构

```
index.html            可点击原型入口（手机外壳 + 操作说明 + 状态直达）
boards.html           画板墙：18 帧 375×812（含三频道独立帧，AC 逐条对应）
assets/data.js        12 条虚构动态 + 本人动态 + 推荐关注企业（全部 mock）
assets/ui.js          纯渲染函数（状态 → HTML），图标全部内联 SVG
assets/app.js         交互控制器（点赞/评论/举报/关注/发布/删除，本地 state）
assets/boards.js      画板墙渲染（与原型共用 ui.js，不是另画的贴图）
assets/app.css        样式（系统字体 + CSS 渐变，无外部字体/图片文件）
scripts/selfcheck.mjs 浏览器自检：headless 真实点击 + 断言 + 截图（需 Chromium）
scripts/record-report-flow.mjs AC2 举报流程录屏：headless Edge 真实点击 + CDP 实时抓帧，ffmpeg 编码 MP4
scripts/staticcheck.mjs 无浏览器静态复核：结构/数据/状态名/画板帧（纯 Node，无依赖）
docs/screens/         22 张截图（21 张 375×812 @2x 状态帧 + 1 张画板墙总览）+ report-flow.mp4（AC2 录屏，11.867 秒）
docs/checks/          interaction-check.log（45 项断言）、ac-states.log（AC 对照）、static-check.log（26 项静态检查）、report-flow.log（录屏步骤/断言/ffprobe）、report-flow-verify.log（解码/抽帧核验）、report-flow-frames.png（录屏 6 关键帧拼版）
```

## 3. 12 条虚构动态

`assets/data.js` 的 `FEED_DATA.posts` 共 **12 条**，发布人、企业名、互动数全部虚构（`沈知远 / 星野云图科技`、`苏晚 / 澜川智造` 等，均为杜撰，不对应任何真实企业或个人信息）。

| # | 发布人 / 企业 | 内容类型 | 图片 | 角标 | 互动（赞/评/分享） |
| --- | --- | --- | --- | --- | --- |
| 1 | p01 | 沈知远 / 星野云图科技 | 产品发布（长文） | 9 | 置顶 + 官方 | 1286 / 96 / 42 |
| 2 | p02 | 苏晚 / 澜川智造 | 产线改造 | 3 | 经营 | 342 / 28 / 11 |
| 3 | p03 | 陈默 / 禾木新材 | 招聘 | 4 | — | 88 / 12 / 5 |
| 4 | p04 | 周予安 / 泊屿设计 | 空间设计 | 1 | — | 76 / 9 / 2 |
| 5 | p05 | 顾清和 / 恒序供应链 | 活动回顾 | 6 | 经营 | 210 / 33 / 7 |
| 6 | p06 | 许砚 / 拾光文化 | 年度回顾（长文） | 0 | 官方 | 460 / 54 / 21 |
| 7 | p07 | 江晏 / 拓野精密 | 设备升级 | 9 | — | 155 / 18 / 4 |
| 8 | p08 | 温言 / 清源环境 | 绿色低碳 | 2 | — | 64 / 6 / 3 |
| 9 | p09 | 陆停云 / 南屿数科 | 数据治理 | 3 | — | 122 / 15 / 3 |
| 10 | p10 | 白露 / 和序企服 | 企业服务 | 0 | — | 39 / 4 / 1 |
| 11 | p11 | 邵川 / 磐石安全科技 | 安全培训 | 1 | — | 97 / 8 / 6 |
| 12 | p12 | 林知远 / 云汀医疗 | 产品发布 | 4 | — | 273 / 26 / 9 |

另有三类样例：

- **本人动态**（`FEED_DATA.mine`，4 条）：审核中、被驳回（带驳回原因）、被运营折叠（带折叠原因）、已发布——用于 AC3。
- **关注流**：澜川智造、拾光文化、南屿数科 3 家已关注企业的 3 条动态（频道切换后只剩这 3 条）。
- **推荐关注企业**（`recommendCompanies`，3 家）：关注为空时展示，带「+ 关注」按钮。

## 4. AC 逐条对应

**AC1 动态卡包含全部元素、样例不少于 12 条**

入口：`index.html` 推荐频道。动态卡（`assets/ui.js` 的 `card()`）包含：头像、昵称、企业名称、认证标识（盾牌「认证」）、发布时间、正文（超过 6 行 `-webkit-line-clamp:6` 折叠 + 「展开全文 / 收起」）、图片九宫格（1/2/4/9 宫格布局，单卡最多 9 张）、话题标签、点赞 / 评论 / 分享数、「查看全部评论」、置顶 / 官方 / 经营角标、右下角发布按钮。
实测（`docs/checks/interaction-check.log`）：卡片 12 张；画板 18 帧且推荐/关注/本楼层三帧卡片数为 12/3/4；头像/昵称/企业/认证/时间各 12；置顶 1、官方 2、经营 2；九宫格 10 个、单格最多 9 张；话题 21 个；卡片内「+ 关注」9 处；卡片评论区二级回复 2 处；折叠 142px → 展开 260px 且按钮切换。证据：`docs/screens/01-feed-recommended.png`、`02-expanded.png`；画板三频道帧见 `docs/screens/23-boards-overview.png`。

**AC2 举报 4 个原因可见，提交后该动态从本人列表隐藏**

入口：动态卡右上「⋯」→ 举报（评论浮层底部也有「举报该动态」企业号入口）→ 弹层列出 **广告营销 / 不实信息 / 侵权 / 其他** 四个单选 → 选中后「提交举报」可点 → 提交后该动态从列表移除、顶部 toast「已提交，感谢反馈」，并把 `{postId, reason, at}` 写入本地 state（`window.__APP.state.reports`，`hidden` 同步记录）。
实测：原因 4 个、未选中时提交按钮 disabled；提交后卡片 12 → 11，toast 文案一致，`state.hidden=["p01"]`、`state.reports[0].reason="不实信息"`。证据：`docs/screens/08-report-sheet.png`、`10-report-submitted.png`、`11-after-removal.png`。
录屏（返修 1 补证）：`docs/screens/report-flow.mp4`，11.867 秒 H.264 MP4（750×1624，30 fps，349944 字节）。成片完整拍到点「⋯」→ 菜单「举报」→ 4 个原因可见（未选中不可提交）→ 选「不实信息」→ 「提交举报」→ toast「已提交，感谢反馈」→ 该动态从列表消失（12→11，首卡变为 p02 苏晚）。录制方式与步骤时间戳见 `docs/checks/report-flow.log`；解码抽帧见 `docs/checks/report-flow-verify.log` 与 `docs/checks/report-flow-frames.png`。

**AC3 「审核中」与「被驳回」各一帧，驳回画板显示原因**

入口：底部导航「我的」→「我的动态」（筛选：全部 / 审核中 / 已发布 / 被驳回 / 已折叠），或直接 `index.html?bare=1&state=mine-reviewing` / `?state=mine-rejected`。审核中卡片带橙色「审核中」角标 + 说明条「审核通过后才对其他会员可见」；被驳回卡片带红色「被驳回」角标 + 「驳回原因：…」全文与「去修改」入口。两种状态的动态都不出现在公开信息流（断言 0 条）。
实测：两帧均命中 `data-badge=reviewing|rejected` 与 `data-notice`。证据：`docs/screens/13-mine-reviewing.png`、`14-mine-rejected.png`；补充 `15-mine-folded.png`（被运营折叠 + 折叠原因，仅本人可见）。

**AC4 关注为空、无动态、评论发送失败 3 种状态各一帧**

| 状态 | 入口 | 实测 | 证据 |
| --- | --- | --- | --- |
| 关注为空（含推荐可关注企业） | 关注频道且未关注任何企业；`?state=empty-follow` | `data-state=empty-follow`，推荐关注 3 家，点「+ 关注」即时变为「已关注」 | `16-empty-follow.png` |
| 无动态空态 | 本楼层频道无内容；`?state=nodata` | `data-state=empty-nodata` | `17-empty-nodata.png` |
| 评论发送失败 | 评论浮层打开「模拟发送失败：开」后点发送；`?state=comment-fail` | `data-error=comment-fail`，草稿保留、可「重试」 | `12-comment-fail.png` |

另附两帧订单提到的其它状态：加载骨架 `18-loading.png`（3 个骨架卡 + shimmer）、网络异常 `19-network-error.png`（带「重新加载」）。

## 5. 其它可交互点

- 频道：推荐 / 关注 / 本楼层（关注 3 条、本楼层 4 条，实测）。
- 点赞 / 取消：1286 → 1287 → 1286，实心红心切换。
- 评论：输入框 `maxlength=200`（粘贴 230 字会被截到 200），计数 200/200，发送后评论数 96 → 97 且浮层关闭。
- 关注企业：动态卡「+ 关注」（9 处）与关注为空页推荐企业均可点，toast「已关注 星野云图科技，动态会出现在关注频道」，关注频道 3 → 4 条（`03-feed-follow.png`）。
- 评论区二级回复：评论卡内「XX 回复：…」缩进展示；浮层最多 3 条（`06-comment-typed.png`）。
- 举报入口两处：卡片「⋯」→ 举报，以及评论浮层底部「举报该动态」→ 同一弹层（4 原因）。
- 本人动态「⋯」→ 删除动态：4 → 3 条、toast「动态已删除」（`24-mine-after-delete.png`）。
- 发布：「+」→ 发布浮层 → 发布后进入「审核中」，我的动态 4 → 5 条。
- 本人动态「⋯」→ 删除动态；他人动态「⋯」→ 不感兴趣 / 举报。
- 图片九宫格点击 → 大图预览（页码 + 圆点指示）。
- 加载更多 → toast「已经到底了，共 12 条动态」。

## 6. 离线约束

- 纯静态 HTML/CSS/JS，**零依赖、零构建**：不依赖第三方静态资源、没有 Web 字体、没有图片文件，图标全部内联 SVG，示意图全部 CSS 渐变。
- 不发起任何外部请求：自检脚本用 `performance.getEntriesByType('resource')` 断言所有资源都是 `file://` 本地文件（结果为空数组）。
- 所有动态、评论、企业、互动数均为虚构 mock 数据（`assets/data.js`），接口桩位置在 `data.js` 顶部注释与本文档第 3 节，接入真实接口时替换 `FEED_DATA` 即可，渲染层无需改动。
- 状态只存在页面内存（`window.__APP.state`）；浏览器允许时会顺带写入 localStorage 便于演示，禁止时静默跳过，不影响功能。

## 7. 自检（两条路径）

有 Chromium 内核浏览器时（增强证据，含真实点击与截图）：

```
node scripts/selfcheck.mjs        # 默认 Edge，可用 EDGE_PATH 指定；45 项断言 + 22 张截图
```

无浏览器时（结构/数据/状态名/画板帧的静态复核，纯 Node 标准库，不需要 Chromium）：

```
node scripts/staticcheck.mjs      # 26 项检查，末行 STATIC OK (26 checks)
```

AC2 录屏复核（可选，需 Edge + ffmpeg/ffprobe）：

```
node scripts/record-report-flow.mjs   # 重录 AC2 流程：写出 docs/screens/report-flow.mp4 与 docs/checks/report-flow.log
ffmpeg -v error -i docs/screens/report-flow.mp4 -f null -   # 全片解码，无输出、退出码 0
```

最近一次录制：11.867 秒 / 356 帧 / 341.7 KB，H.264 High、750×1624、30 fps；ffprobe 与步骤时间戳见 `docs/checks/report-flow.log`。从成片按 1.0 / 3.0 / 5.4 / 7.4 / 9.2 / 11.2 秒抽 6 张关键帧目检：菜单、4 个原因、选中态、提交提示、移除后的 11 条列表均清晰可读（见 `docs/checks/report-flow-verify.log` 与 `docs/checks/report-flow-frames.png`）。

两条路径都读取同一套 `index.html` / `boards.html` / `assets/*.js`。最近一次运行：selfcheck **45 项断言全部 PASS，EXIT=0**，并输出 `docs/checks/interaction-check.log`、截图与「无 JS 运行时错误 / 无控制台错误 / 无外部网络请求」；staticcheck **26 项 PASS，STATIC OK (26 checks)，EXIT=0**，日志 `docs/checks/static-check.log`。

## 8. 已知边界

- 原型不含真实后端：审核、折叠、举报工单都只在前端演示状态流转。
- 「加载更多」是演示性按钮（12 条一次给全），真实接口分页时接 `page/cursor`。
- 配图为 CSS 渐变生成的示意图，不是真实照片素材（本单要求全部虚构）。
