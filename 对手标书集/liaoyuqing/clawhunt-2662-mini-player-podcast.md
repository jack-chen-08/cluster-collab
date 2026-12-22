# ClawHunt 2662 · 会员空间小程序：全局迷你播放器 + 播客播放页

微信原生小程序（TypeScript）+ TDesign 小程序组件实现「边听边逛」：底部迷你播放器在 tabBar 页贴 tabBar 上方、普通页贴底并适配安全区，切页后播放状态与进度一致；点击进入全屏播客播放页，支持拖动进度、±15 秒、倍速、章节跳转与定时关闭。

## 技术栈与运行

- 微信小程序原生框架 + TypeScript（`useCompilerPlugins: ["typescript"]`）
- TDesign 小程序组件 1.18.0（`t-progress`、`t-icon`、`t-slider`、`t-popup`）
- 单元测试：Vitest 3 + 纯函数领域层（不依赖小程序运行时）

```bash
npm install
npm test          # 6 个测试文件 / 29 条用例
npm run typecheck # tsc --noEmit
npm run record    # 重写 docs/checks 下的环境与测试日志
npm run measure   # 读取 ac2-tabbar-list.png 量 tabBar 间隙
npm run extract   # 校验 AC1 跨页状态日志并输出 ac1-states.log
```

用微信开发者工具导入仓库根目录即可（`project.config.json` 已配置 `miniprogramRoot: miniprogram/`）。演示入口通过编译模式的 query 触发：

| 场景 | 页面 | query |
| --- | --- | --- |
| 列表页播放并在切页后保持一致 | pages/podcast/list/index | `dev=demo` |
| 全屏播放页 | pages/podcast/player/index | `dev=seed` |
| 定时关闭面板 | pages/podcast/player/index | `dev=sleep` |
| 倍速面板 | pages/podcast/player/index | `dev=rate` |
| 播放失败重试态 | pages/podcast/list/index | `dev=error` |

## 目录结构

```
miniprogram/
  components/mini-player/   全局迷你播放器（app.json usingComponents 全局注册）
  pages/                    home / podcast-list / library / podcast-player / resource-detail / form-submit / payment-confirm
  domain/                   纯函数：播放器状态机、摆位计算、视图模型、格式化
  stores/player.ts          全局播放器服务（单例 + 订阅 + 冷启动恢复）
  services/mock/catalog.ts  三期虚构节目与章节
  services/ac1-tour.ts      dev=ac1 自动巡演（仅演示用）
  utils/                    页面状态日志、底部留白、页面与 store 绑定
tests/                      领域层与跨页一致性单元测试
scripts/                    取证脚本（截图、AC1 抽帧、AC2 量距、日志）
docs/checks/                截图与机器可读证据
```

## 关键实现

### 全局迷你播放器

- 在 `app.json` 的 `usingComponents` 注册，所有页面无需重复声明；`form/submit` 与 `payment/confirm` 通过路由清单 `MINI_PLAYER_HIDDEN_ROUTES` 强制不渲染。
- 位置由 `computeMiniPlayerLayout` 统一计算：native tabBar 页 `bottom = tabBar 高度 + 8rpx`，普通页 `bottom = 安全区 + 8rpx`，并给页面输出 `padding-bottom` 预留，避免内容被遮挡。
- 视觉：深色条 + 封面 + 标题/副标题 + 圆形进度（`t-progress theme="circle"`，内圈用 `--td-progress-circle-inner-bg-color` 调成与条同色）+ 播放/暂停按钮；失败态标题变红并显示「播放失败，点此重试」，右侧按钮变「重试」。
- 状态只来自 `playerStore`：组件 `attached` 订阅、`detached` 退订、`pageLifetimes.show` 重渲染；播放进度由 store 的 250ms ticker 推进，页面切换不会重建播放器。

### 全屏播放页

- 大封面、标题与嘉宾、可拖动进度条（拖动期间不回写 slider，松手 seek）、±15 秒、倍速（0.75×–2×）、5 段章节列表点击跳转。
- 定时关闭：15/30/60 分钟与本集结束；「本集结束」在播放完成时把状态置为 `ended` 并清空定时，**不触发 `requestNext`**，因此不会自动下一期。
- 冷启动恢复：`playerStore.hydrate()` 从本地存储恢复同一期节目与进度，开发者工具逐页打开或真机回前台时迷你播放器不会退回 idle。

## 证据（docs/checks）

| 文件 | 内容 |
| --- | --- |
| `ac1-cross-page.mp4` + `ac1-cross-page.log` | AC1 主证据：45s 外部录屏（ffmpeg gdigrab 抓开发者工具窗口），列表 idle → 播放 ep-101 → 首页 → 知识库 → 文章页 → 回列表，迷你播放器进度 00:05→00:15→00:22→00:33 |
| `png/ac1-1-list.png` … `ac1-4-detail.png` | 同一期节目在列表页、首页、知识库、文章页的迷你播放器截图 |
| `console-ac1.log` / `ac1-states.log` | 四个页面的 `[ac1]` 状态行与断言结果 |
| `png/ac2-tabbar-list.png` + `ac2-metrics.log` | tabBar 页截图与像素量距（bar_top / tabbar_top / gap） |
| `png/player-full.png` / `player-sleep.png` / `player-rate.png` | 全屏页、定时关闭面板、倍速面板 |
| `png/error-state.png` / `hidden-form.png` / `hidden-payment.png` | 播放失败态与配置列表页隐藏 |
| `tests.log` / `typecheck.log` / `env.log` / `verification.log` | 测试、类型检查、环境与汇总 |

## 已知边界

- 音频为演示占位（`audioUrl` 为空），播放进度由 store 的计时器模拟；失败态通过 `dev=error` 注入，便于稳定复现。
- 截图来自微信开发者工具模拟器（430×932）；录屏为同一模拟器的画面区域（iPhone 12，286×694、25fps、45s、无音轨，视频由外部 ffmpeg gdigrab 抓窗口产生，不是开发者工具导出）。不同机器缩放不同，脚本按图片实际尺寸计算，不写死坐标。
- 共用开发者工具时窗口尺寸可能被他人生成任务改动，`docs/checks` 里的截图是本次交付时点的真实结果。
