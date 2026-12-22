# clawhunt-3106-sop-todo-proto

会员空间平台 · 员工工作台 SOP 待办列表（WB-SOP-TODO，`/sop/todos`）的可点击原型。
纯静态页面：HTML + CSS + 原生 JS + 内联 mock 数据，**没有后端、没有数据库、没有构建步骤**。

第二轮返修针对平台预检的两点：AC1 的「四个分段各有画板」改为 **四个独立静态画板文件**（`docs/boards/`，无脚本、打开即显示）；
AC4 的三个状态改为 **独立静态帧文件**（`docs/frames/`）+ **不依赖浏览器的离线断言日志**（`docs/checks/state-frames.log`）。

**第 1 次平台返修（买方驳回）补齐两点**：① AC3 补上**真实操作录屏** `docs/recordings/3106-ac3-checkbox-required-form.mp4`（15 秒，1660x900，H.264，406,660 字节）：在列表勾选含必填表单的 T-3106-07 → 地址变为 `#/sop/todos/T-3106-07/execute` 且该待办未完成；返回列表后勾选无表单的 T-3106-08 → 直接完成、今日角标 6 → 5。同值文本日志 `docs/checks/ac3-recording.log`（26 项断言）与 `docs/checks/ac3-recording.json`。② `docs/interaction-spec.md` 四处说明改成与原型一致（延期弹窗默认值、加载骨架行数、逾期清零按钮文案、重复章节号）。其余已验收内容未改。

## 快速开始

```bash
# 1. 看原型：直接用浏览器打开
index.html

# 2. 跑单元测试（node >= 18，无第三方依赖；用显式文件列表，兼容 Node 22 对目录参数的处理差异）
npm test

# 3. 跑自检（不依赖浏览器，逐条打印证据到 docs/checks/selftest.log 与 state-frames.log）
node scripts/selftest.mjs

# 4. 重新生成四个分段画板与四个状态帧（纯渲染函数，无需浏览器）
node scripts/build-boards.mjs

# 5.（可选）重新生成截图，需要 playwright-core 与本机 Chromium
npm install            # 只装 playwright-core，不下载浏览器
node scripts/capture-screenshots.mjs

# 6.（可选）重新录制 AC3 真实操作录屏，需要 playwright-core、本机 Chromium、ffmpeg 与 ffprobe
node scripts/record-ac3.mjs   # 写出 docs/recordings/3106-ac3-checkbox-required-form.mp4、docs/checks/ac3-recording.log 与 .json

# 7. 把单元测试原始输出写入 docs/checks/unit-tests.log
node scripts/run-tests.mjs
```

> 截图脚本默认从 `node_modules/playwright-core` 找驱动，并自动探测本机 `ms-playwright` 缓存里的 Chromium。
> 若两者都不在默认位置，可用环境变量指定：`PLAYWRIGHT_CORE`（playwright-core 包目录）、`CHROMIUM_PATH`（浏览器可执行文件）。
> 页面以 file 协议直接打开，不需要任何服务端。
> **AC1 / AC4 的判定不依赖截图**：画板与状态帧是仓库里的静态 HTML，`node --test` 与 `node scripts/selftest.mjs` 直接读文件断言，不装浏览器也能核验。

## 目录结构

```
index.html                     原型入口（交互版，hash 路由）
assets/
  app.css                      全部样式（含无障碍对比度配比）
  mock-data.js                 24 条虚构待办 + 8 家企业 + 8 名员工 + 12 个表单定义
  core.js                      纯逻辑：时间/分段/筛选/排序/勾选分流/转交/延期校验
  views.js                     纯渲染：Tab、筛选、行、状态帧、弹窗、执行页
  app.js                       hash 路由与事件装配
docs/boards/                   四个分段的独立静态画板（无脚本）
  board-today.html             今日分段：角标 6 = 6 行
  board-overdue.html           逾期分段：角标 5 = 5 行（均显示已逾期时长）
  board-week.html              本周分段：角标 8 = 8 行
  board-all.html               全部分段：角标 24 = 24 行
  manifest.json                画板清单（角标、行数、字节数）
docs/frames/                   状态帧的独立静态文件（无脚本）
  state-empty.html             今日已清空
  state-loading.html           加载中（骨架 + aria-busy）
  state-error.html             加载失败（错误码 + 重试）
  state-overdue-zero.html      逾期为 0（附加状态）
tests/                         node:test 用例（43 条：原 36 条覆盖 AC1-AC4 + 排序 + 数据卫生；新增 tests/rework.test.cjs 7 条覆盖录屏与说明一致性）
scripts/
  build-boards.mjs             生成 docs/boards/ 与 docs/frames/ 的静态文件
  selftest.mjs                 无浏览器自检，输出 selftest.log 与 state-frames.log
  run-tests.mjs                跑 node --test 并把原始输出写入 docs/checks/unit-tests.log
  capture-screenshots.mjs      无头 Chromium 逐画板截图，写 docs/checks/screenshots.log
  record-ac3.mjs               有头 Chromium 真实操作 + ffmpeg gdigrab 录制 AC3 录屏，写 docs/checks/ac3-recording.log/.json
  contrast.mjs                 配色与 WCAG 对比度计算
docs/
  interaction-spec.md          交互说明（状态流转、字段、排序、角标口径）
  recordings/3106-ac3-checkbox-required-form.mp4   AC3 真实操作录屏（15 秒）
  screenshots/*.png            24 张画板/状态/弹窗截图
  checks/*.log                 自测与截图证据日志（UTF-8 无 BOM）
```

## 画板与截图

### 四个分段的独立画板文件（AC1）

| 画板文件 | 内容 | 截图 |
| --- | --- | --- |
| `docs/boards/board-today.html` | 今日分段，角标 6 = 6 行 | `docs/screenshots/17-board-file-today.png`（385902 B） |
| `docs/boards/board-overdue.html` | 逾期分段，角标 5 = 5 行，均显示已逾期时长 | `docs/screenshots/18-board-file-overdue.png`（357140 B） |
| `docs/boards/board-week.html` | 本周分段，角标 8 = 8 行 | `docs/screenshots/19-board-file-week.png`（469757 B） |
| `docs/boards/board-all.html` | 全部分段，角标 24 = 24 行 | `docs/screenshots/20-board-file-all.png`（1155859 B） |

画板文件不含 `<script>`，直接双击打开即可看到该分段的角标与完整行列表，不依赖 tab 切换；交互入口仍是根目录 `index.html`。
每个画板内有一行 `data-testid="board-check" data-count="N" data-rows="N"` 的校验标记，供测试直接读取。

### 状态帧与其余截图

| 文件 | 内容 |
| --- | --- |
| `docs/frames/state-empty.html` + `docs/screenshots/21-frame-empty-today.png` | 今日已清空（AC4） |
| `docs/frames/state-loading.html` + `docs/screenshots/22-frame-loading.png` | 加载中（AC4） |
| `docs/frames/state-error.html` + `docs/screenshots/23-frame-error.png` | 加载失败（AC4） |
| `docs/frames/state-overdue-zero.html` + `docs/screenshots/24-frame-overdue-zero.png` | 逾期为 0（附加状态） |
| `docs/screenshots/01`-`04` | 交互版四个分段画板（tab 切换后截图） |
| `docs/screenshots/05`-`08` | 转交/延期弹窗（空原因禁用、填齐可用） |
| `docs/screenshots/09` | 延期提交后该行「延期待批」 |
| `docs/screenshots/10`-`11` | AC3 静态佐证截图：勾选后执行页（地址 `#/sop/todos/T-3106-07/execute`）、必填未填被拒（不能单独证明操作过程，过程由下方录屏证明） |
| `docs/screenshots/12`-`15` | AC4 三态 + 逾期为 0（交互版） |
| `docs/screenshots/16` | 配色对比度自检画板 |

每张图的字节数见 `docs/checks/screenshots.log`（由截图脚本生成，与文件一一对应）。

## 验收对照

| AC | 验证方式 |
| --- | --- |
| AC1 四个分段各有独立画板，角标 = 列表条数 | 四个 `docs/boards/board-*.html` + 截图 `17`-`20`；`tests/boards.test.cjs`；`node scripts/selftest.mjs` 的 (a2) 段与 `selftest.log` 的 (a) 表 |
| AC2 ≥20 条，5 条显示逾期时长 | `docs/checks/selftest.log` 的 (b) 逐条清单；`02-board-overdue.png` |
| AC3 含必填表单勾选跳执行页而非直接完成 | 录屏 `docs/recordings/3106-ac3-checkbox-required-form.mp4` + 文本日志 `docs/checks/ac3-recording.log`；`10`/`11` 静态佐证；`tests/checkbox.test.cjs`；`tests/rework.test.cjs`；selftest (c) 对照组 |
| AC4 空态/加载/报错各一帧 | 三个 `docs/frames/state-*.html` + 截图 `21`-`23`；`tests/boards.test.cjs`；`node scripts/selftest.mjs` 的 (d2) 段与 `docs/checks/state-frames.log` |

## AC3 真实操作录屏（第 1 次平台返修新增）

- 文件：`docs/recordings/3106-ac3-checkbox-required-form.mp4`（MP4 / H.264 yuv420p，1660x900，25 fps，15 秒，364 帧，406,660 字节；`ffprobe -count_frames` 实测可读）。
- 录制方式：`node scripts/record-ac3.mjs` 用有头 Chromium 真实打开 `index.html`（file 协议，无服务端），以真实鼠标移动/点击操作页面；ffmpeg `gdigrab` 采集浏览器窗口所在桌面区域（draw_mouse=1，鼠标指针可见），浏览器地址栏随 hash 路由变化。录屏为真实操作录屏。
- 画面步骤（视频内大致时间）：
  1. 0:00–0:02 今日列表，地址栏末尾为 `#/sop/todos?seg=today`，今日角标 6、逾期 5、本周 8、全部 24；
  2. 0:02–0:04 鼠标悬停在含「需填表」标签的 T-3106-07「续约意向回访：到期前 30 天首次触达」行，移到行首勾选框并点击；
  3. 0:04–0:07 地址栏变为 `#/sop/todos/T-3106-07/execute`，画面出现执行页：横幅「该步骤含必填表单：在列表里勾选不会直接完成，必须在本页填写并提交。」、三个必填项（回访方式、续约意向、回访纪要）与「提交并完成」按钮，均未填写；toast 提示已跳转执行页；
  4. 0:07–0:09 点击「← 返回 SOP 待办」回到今日列表：T-3106-07 仍在列表中、勾选框未勾、今日角标仍为 6（含必填表单的待办未被直接完成）；
  5. 0:09–0:12 鼠标移到无「需填表」标签的 T-3106-08「活动物料准备：主视觉与桌卡清点」行首勾选框并点击：该行消失，出现 toast「已完成：活动物料准备：主视觉与桌卡清点」；
  6. 0:12–0:15 今日角标由 6 变为 5（全部 24 → 23），列表只剩 5 行且 T-3106-07 仍在其中、仍为待处理。
- 同值文本证据：`docs/checks/ac3-recording.log`（脚本逐步写出的鼠标动作、`location.hash`、执行页/列表可见性、T-3106-07/T-3106-08 的 status 与 completedAt、今日角标与 DOM 行数、ffprobe 字段、26 条断言全部 PASS）与 `docs/checks/ac3-recording.json`（机器可读事件与状态快照）。
- 说明：仓库内 24 张 PNG 仅为静态截图；可播放的过程证据以本 MP4 为准。

## 数据与边界

- 数据全部虚构：8 家企业、8 名员工、24 条待办，无真实主体或个人信息。
- 基准时间固定为 2026-12-11 10:00（周五，UTC+8），时间文案由该基准实时计算，保证任何时区打开结果一致。
- 原型不含后端、不做持久化：刷新页面即回到初始数据；转交/延期/完成只改变内存状态。
- 静态画板/状态帧是按同一份渲染函数在构建时生成的快照；数据变化后需重跑 `node scripts/build-boards.mjs`。
- 未覆盖：真实权限（谁可转交给谁）、审批流回调、消息通知、批量操作、导出、分页（24 条一次渲染）。