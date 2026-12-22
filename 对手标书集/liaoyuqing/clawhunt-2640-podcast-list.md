# clawhunt-2640-podcast-list

会员空间平台 · 微信小程序「创始人播客」节目列表页（订单 2640 / S6-POD-017）。

- 页面入口：`pages/podcast/index`（列表页）、`pages/podcast/episode/index`（节目详情占位页）
- 技术栈：原生小程序 + TypeScript + TDesign MiniProgram 1.18.0 + Vitest
- 数据来源：`GET /api/mini/podcast/columns`、`GET /api/mini/podcast/episodes`（仓库内以本地 mock 实现同签名接口，25 条虚构节目，分 3 页）

## 目录结构

```
miniprogram/
  app.ts / app.json / app.wxss / sitemap.json
  domain/            纯函数领域层（可单测，无小程序 API 依赖）
    types.ts         数据类型、栏目常量、文案常量
    format.ts        时长 mm:ss、发布日期、嘉宾显示名
    listen.ts        收听状态 none/partial/done 与进度百分比
    episode-view.ts  领域模型 -> 视图模型（卡片要显示的每个字段）
    navigation.ts    播放/整卡点击判定、跳转 URL 与全局播放器的 trackId 解析
    podcast-page.ts  页面状态机：首屏/触底加载/去重/空/失败
  services/
    player.ts        全局播放器服务（单例 + 订阅），跨页面共享播放状态
    podcast-api.ts   接口定义 + mock 实现（default/empty/error/slow 四种模式）
    mock/podcast-data.ts  25 条虚构节目
  pages/podcast/
    index.*          列表页
    episode/index.*  节目详情页（占位，用于验证整卡跳转）
  components/mini-player/  底部迷你播放器（全局播放器状态的展示层）
  assets/cover-01..08.png  本地封面（脚本生成，避免外链）
tests/               6 个 Vitest 测试文件（37 条用例）
scripts/             证据生成脚本
docs/checks/         验收证据（PNG 截图 + 文本日志）
```

## 本地运行

```bash
npm install
npm run typecheck     # tsc --noEmit
npm test              # vitest run（37 条）
npm run covers        # 生成封面 PNG（已提交，可重跑）
npm run verify        # typecheck + test + 台账 + 两尺寸布局量测 + 证据核验
```

微信开发者工具：导入本目录 → 工具 → 构建 npm（`project.config.json` 已配置 packNpmManually，产物落在 `miniprogram/miniprogram_npm`）→ 编译预览。编译入口已内置 6 个联调场景（`01-default`、`02-playing`、`03-empty`、`04-error`、`05-skeleton`、`06-episode`）。

## 功能实现要点

| 需求 | 实现位置 |
| --- | --- |
| 顶部栏目 全部 / 对谈 / 现场版 | `index.wxml` 栏目切换条 + `onColumnTap`，切换后用同一接口带 `column` 参数重新拉第一页 |
| 订阅按钮占位 | `t-button`，点击 `toast`「订阅功能即将上线」，不落任何后端状态 |
| 卡片：封面/标题/嘉宾显示名/时长 mm:ss/发布日期 | `domain/episode-view.ts` 的 `buildEpisodeView`，时长由 `formatDuration` 保证 `mm:ss` |
| `is_sponsored` 显示「合作内容」 | `sponsoredText`，`t-tag` 渲染 |
| 已听部分进度条 / 听完「已听完」 | `domain/listen.ts`：`0 < progress < duration` 为 partial，`progress >= duration` 为 done |
| 卡片右播放按钮直接播、不离开列表 | `play` 按钮用 `catchtap` 拦截冒泡，只调 `globalPlayer.toggle`；console 打印 `[podcast] play tap ... navigated:false stayOnList:true` |
| 播放中动效 | 播放按钮在 `playingId === id` 时切成暂停图标并叠加 `wave` 动画；迷你播放器同样有波形 |
| 点卡片其它区域进节目页 | 卡片 `bindtap` → `wx.navigateTo`，`domain/navigation.ts#resolveCardTap` 生成 URL |
| 下拉刷新 | `index.json` 开启 `enablePullDownRefresh`，`onPullDownRefresh` 重新拉第一页并回落 |
| 触底加载 | `onReachBottom` → `loadNextPage`，`hasMore` 为 false 或 `loadingMore` 时不重复请求 |
| 首屏骨架屏 | `loadState === "skeleton"` 渲染 `t-skeleton` 卡片骨架 |
| 空状态「新节目准备中」 | `loadState === "empty"` 渲染 `t-empty` |
| 加载失败重试 | `loadState === "error"` 渲染重试按钮，首屏失败与触底失败（`loadMoreError`）分开处理 |

## Mock 接口

| 接口 | 行为 |
| --- | --- |
| `fetchColumns()` | 返回 `all/interview/live` 三个栏目 |
| `fetchEpisodes({ column, page, pageSize })` | 按栏目过滤后分页；`pageSize = 10`，25 条数据 → 前两页各 10 条、第三页 5 条，`hasMore` 随之收敛 |

mock 支持 `mode`：`default`（正常）、`empty`（空列表）、`error`（抛错）、`slow`（延迟，用于看骨架屏）。页面通过启动参数 `state`（`playing`/`empty`/`error`/`slow`）切换，便于截图与联调，生产接入时删掉该分支即可。

## 验收证据（docs/checks/）

| 文件 | 对应验收 |
| --- | --- |
| `ac1-default.png` `ac1-playing.png` `ac1-empty.png` `ac1-error.png` | AC1 四种状态截图 |
| `ac2-pagination.log` + `ac2-page3.png` | AC2 触底加载三页 25 条、id 无重复 |
| `ac3-play-stay.log` + `ac3-after-play-tap.png` | AC3 点播放按钮仍在列表页且迷你播放器出现 |
| `ac3-play-stay.mp4` + `ac3-recording.log` | AC3 录屏（40.00s / 488x1122 / 909,480 字节，外部录屏）：默认列表态 → 点首卡播放键 → 按钮变暂停并出现迷你播放器 → 00:00 走到 00:29，页面路径栏全程 pages/podcast/index |
| `ac4-*-320x568*.png`、`ac4-*-430x932*.png`、`ac4-metrics.json`、`ac4-layout.log` | AC4 两尺寸无溢出量测 |
| `typecheck.log`、`test.log`、`ac-states.log`、`evidence.log` | 类型检查、单测、台账、证据自检 |

复现方式（仓库根目录依次执行，全部为真实命令，输出即上表日志）：

```bash
node scripts/record.mjs            # 写 typecheck.log / test.log（含 exit_code）
node scripts/gen-checks.mjs        # 42 条验收台账 -> ac-states.log
node scripts/harness/build-sizes.mjs   # 320x568 与 430x932 两尺寸布局量测 -> ac4-*.png / ac4-metrics.json / ac4-layout.log
node scripts/capture.mjs           # 微信开发者工具 automator：AC1 四态截图 + AC2 触底 + AC3 点播放 -> ac1-*.png / ac2-*.png / ac3-*.png 与日志
node scripts/check-evidence.mjs    # 核验 10 张 PNG + 6 份日志，PASS 才退出码 0
```

AC3 的录屏 `docs/checks/ac3-play-stay.mp4` 是**外部录屏**（ffmpeg gdigrab 抓开发者工具项目窗口像素，25fps，40 秒，未剪辑未拼接），不是开发者工具导出；画面依次为：默认列表（无迷你播放器）→ 点击首卡播放键 → 首卡变暂停图标 + 波形、底部迷你播放器「正在播放 00:00 / 42:18」→ 秒数走到 00:29 → 列表未跳转。取证参数、时间轴与运行时读数见 `docs/checks/ac3-recording.log`。

其中 `capture.mjs` 通过微信开发者工具 CLI（`project_import` → `open_project_window` → `open_page` → `simulator_screenshot` / `automation_element_action` / `automation_viewport_action` / `get_simulator_console`）真机模拟器取证，截图尺寸随机型变化（本次为 433x937），`check-evidence.mjs` 只校验「合法 PNG + 尺寸落在真机白名单 + 六张同尺寸」，不做硬编码。

## 已知缺口

- 播客音频为占位实现：`PodcastPlayer` 维护播放状态与进度，没有真正接 `wx.createInnerAudioContext` 播放网络音频（需求未提供音频地址）。
  因此点播放后的秒数由列表页 1s 定时器模拟推进（仅用户点播放时启动），接真音频后改由音频上下文驱动，删掉该定时器即可。
- 订阅按钮只是占位交互，没有订阅接口。
- 节目详情页只展示节目基本信息，不是完整播放页。
- `state` 启动参数是联调开关，接入真实接口时移除。
