# 工作台内容风险复核页（工单 2629）

面向播客剪辑下游的「内容风险复核」工作台页面：AI 预标红的隐私、绝对化用语、版权素材、合规表述、品牌口径五类风险，由员工逐条试听、判定、处理；框选转写文本还能手动补标。全部接口为本地 mock，页面不发送任何内容、不改节目、不计算金额。

![默认状态](docs/screenshots/01-default-open8-no-submit.png)

## 功能与需求对应

| 需求 | 实现 |
| --- | --- |
| 左侧转写稿按 risk_type 不同底色高亮 | 5 类风险 5 种底色，图例与角标可对照；命中文本用 `mark.risk-mark` 包裹 |
| 每条标红标注来源 | 角标「AI 草稿」/「员工」，颜色取自风险类型 |
| 右侧标红队列 | 8 条虚构标红，可按全部/待处理/已处理筛选；每条显示时间码、来源、状态与结论 |
| 点击条目从 start_sec 前 3 秒播放 | 播放器 `currentTime = start_sec - 3`（下限 0），播到 end_sec 自动暂停；条目同时高亮并滚动到转写稿命中处 |
| 已在剪辑中删除 / 已补授权 / 误报 | 三种处理方式；授权必须选一份授权书，误报必须填不少于 5 字的说明，否则确认按钮不可用 |
| 员工框选手动新增标红 | 同段内框选 → 弹窗确认 risk_type → 新增「员工」来源标红并进入待处理队列 |
| 顶部 open 数与提交门禁 | open 为 0 才出现「提交下一步」；未清零时显示「还有 N 条标红待处理」 |
| 固定提示 | 「AI 标红仅供参考，需员工复核」，并说明不直接对外发送、不自动改节目、不计算金额 |

## 技术栈

React 18 + TypeScript + Vite 6 + TDesign React 1.19 + react-router-dom 6；测试用 Vitest 3 + Testing Library + jsdom；截图/录屏脚本用 Playwright。

```
src/
  api/           类型与 mockApi（90/70/120ms 延迟，内存态）
  mock/episode.ts 1 份虚构转写稿（14 段 / 480 秒）与 8 条标红、3 份授权书
  lib/           time（3 秒回退、mm:ss、字符→时间）、selection（框选换算）、riskMeta、mockAudio
  hooks/         useEpisodePlayer（起播、到点暂停、状态机）
  components/    NoticeBanner / RiskLegend / AudioPlayer / TranscriptPanel /
                 RiskListPanel / HandleRiskDialog / ManualRiskDialog / ReviewHeader
  pages/         PodcastReviewPage
scripts/         capture-screenshots.mjs、record-demo.mjs、layout-probe.mjs
docs/screenshots 7 张验收截图；docs/media 录屏；docs/checks 真实命令日志
```

## 运行

要求 Node 18+（本次实测 Node v26.13.1 / npm 11.20.0）。

```bash
npm install
npm run dev       # 开发服务器
npm run build     # tsc -b 类型检查 + vite build
npm run preview   # 预览生产构建
npm test          # Vitest 全量单测
```

页面路由：`/podcast/episodes/ep-2629/review`。演示场景可用查询参数 `?scene=playing|auth|done|select|manual-created` 直接进入对应状态（仅用于截图/录屏）。

## 测试（真实输出）

命令：`npm test`，日志全文见 [docs/checks/01-npm-test.log](docs/checks/01-npm-test.log)。

```text
 ✓ src/lib/time.test.ts (4 tests) 7ms
 ✓ src/lib/selection.test.ts (3 tests) 48ms
 ✓ src/pages/review.ac1.test.tsx (4 tests) 780ms
 ✓ src/pages/review.ac2.test.tsx (2 tests) 822ms
 ✓ src/pages/review.behaviour.test.tsx (5 tests) 1234ms
 ✓ src/pages/review.ac3.test.tsx (2 tests) 1821ms

 Test Files  6 passed (6)
      Tests  20 passed (20)
   Start at  21:15:57
   Duration  32.60s (transform 9.64s, setup 2.54s, collect 75.32s, tests 4.71s, environment 5.55s, prepare 1.17s)
```

单测覆盖：3 秒回退与端点、mm:ss 取整、字符偏移线性映射；同段框选换算、跨段拒绝、来源角标不计入偏移；AC1 起播/换条/自动暂停/播放状态；AC2 授权书必选与写入、误报说明必填；AC3 全量处理到 0 的提交门禁；固定提示、5 类底色与来源计数、手动新增标红。

## 构建（真实输出）

命令：`npm run build`，日志见 [docs/checks/02-npm-build.log](docs/checks/02-npm-build.log)。

```text
dist/index.html                   0.43 kB │ gzip:   0.33 kB
dist/assets/index-hu8q8Mg1.css   95.23 kB │ gzip:  11.75 kB
dist/assets/index-BKb_WVos.js   306.07 kB │ gzip: 100.64 kB
✓ built in 35.48s
```

## 逐条验收证据

> 机器可读汇总：[docs/checks/ac-states.log](docs/checks/ac-states.log)（制表符分隔：AC / 状态项 / 期望值 / 实测值 / 证据文件），与下文及截图一一对应。

### AC1 点击标红后从 start_sec 前 3 秒开始播放

- 录屏：[docs/media/ac1-playback-12s-to-18s.webm](docs/media/ac1-playback-12s-to-18s.webm)（真实点击 r01，播放器 00:12 起播，00:18 自动暂停）。
- 截图：[02-ac1-playing-from-start-minus-3.png](docs/screenshots/02-ac1-playing-from-start-minus-3.png)，页面取值：position=`00:12`，并可读到「start_sec 15s − 3s = 12s」「end_sec 18s」。
- 录屏脚本每 700ms 采样一次播放器状态（日志见 [docs/checks/04-record-demo.log](docs/checks/04-record-demo.log)）：`00:12 → 00:13 → 00:14 → 00:15 → 00:16 → 00:17 → 00:18`，`data-playing` 由 `true` 变为 `false`，用时约 7.1 秒。
- 单测 `review.ac1.test.tsx`：断言 `currentTime === 12`、`player-position` 文本 `00:12`、`data-playing=true`；r02 定位 58 秒、r07 定位 397 秒；timeupdate 到 18 秒后 `pause()` 被调用且状态变为已暂停。

### AC2 选「已补授权」但未选授权书不能提交

- 截图：[03-ac2-authorized-without-doc.png](docs/screenshots/03-ac2-authorized-without-doc.png)：已选中「已补授权」，授权书单选为空，出现「请选择一份授权书后再确认（必填）」，确认按钮带 `t-is-disabled` 且标注 `disabled`。
- 页面取值（日志 [docs/checks/03-capture-screenshots.log](docs/checks/03-capture-screenshots.log)）：`confirmDisabled = ""`（属性存在即禁用）。
- 单测 `review.ac2.test.tsx`：未选授权书时断言按钮 disabled、弹窗未关闭、open 仍为 8、对应标红仍为 `data-status="open"`；选中《背景音乐商用授权书》后断言按钮可用、确认后 open 变 7、条目记录授权书名称。
- 说明：TDesign 1.19 的 Button 在 disabled 时渲染为 `div`（而非 `button`），因此业务层在 `canConfirm` 之外同时给出 `disabled` 属性与类名，点击处理函数再判一次前置条件；测试同时覆盖属性与「点击后 open 不变」。

### AC3 open=0 才出现「提交下一步」

- 前后对比：[01-default-open8-no-submit.png](docs/screenshots/01-default-open8-no-submit.png)（open=8，无提交按钮，提示「还有 8 条标红待处理」）与 [04-ac3-open0-submit-visible.png](docs/screenshots/04-ac3-open0-submit-visible.png)（open=0，按钮出现）。
- 提交后：[05-ac3-submitted-next-step.png](docs/screenshots/05-ac3-submitted-next-step.png)，结果区显示「已提交下一步（剪辑执行单）／复核单 RV-ep-2629-01」。
- 单测 `review.ac3.test.tsx`：逐条处理 8 条后断言按钮从无到有、open=0、点击后出现 `submit-result` 与复核单号；另一用例断言只处理 1 条时按钮仍不存在、提示为「还有 7 条标红待处理」。

### 其余显性要求

- 固定提示与「不发送 / 不改节目 / 不算金额」：`review.behaviour.test.tsx` + 截图。
- 5 类底色：代码中 privacy `#ffe9e6`、claim `#fff6d6`、copyright `#e6f0ff`、compliance `#f1e9ff`、brand `#e2f6ee`；单测断言 8 个 mark 的 `data-color` 去重后为 5 种。
- 来源：8 条中 5 条「AI 草稿」、3 条「员工」（r03/r07/r08 为员工历史标红），单测断言计数为 5/3。
- 手动框选：[06-manual-select-dialog.png](docs/screenshots/06-manual-select-dialog.png) 显示选区「先填满再说」、时间轴 00:42–00:45、字符位置 22 → 27；[07-manual-created-employee-mark.png](docs/screenshots/07-manual-created-employee-mark.png) 显示新增「员工」标红、open 变 9、toast 提示。

## mock 数据

- 转写稿：14 段、480 秒，说话人「主持人 / 嘉宾」，内容为虚构的产业园招商访谈；标红偏移在构建时用 `indexOf` 从段落文本计算，避免手写偏移漂移。
- 标红：8 条（r01–r08），覆盖 5 类风险；r01 手机号 15–18 秒、r02 绝对化用语 61–66 秒、r03 员工历史标红 119–123 秒、r07/r08 为员工来源。
- 授权书：3 份（肖像与内容、背景音乐商用、品牌视觉素材），各带日期与适用范围。
- 音频：运行时用脚本生成 8kHz/8bit 单声道 WAV（说话段双音、静音段留白），通过 Blob URL 挂到 `<audio>`，全程离线、无外部请求，便于试听行为可复现。

## 截图与录屏复现

截图与录屏脚本通过环境变量 `APP_ORIGIN` 接收 `npm run preview` 打印的地址（仓库内不写死任何地址）：

```bash
npm run build
npm run preview
# 另一个终端，APP_ORIGIN 设为预览命令打印的地址
node scripts/capture-screenshots.mjs   # 7 张截图
node scripts/record-demo.mjs           # AC1 录屏 + 播放状态采样
node scripts/layout-probe.mjs          # 1440×960 布局几何
```

Playwright 使用本机 Chromium，录屏为 webm、无音轨；录屏中的时间码与暂停状态来自真实播放器事件。

## 已知边界

- 纯前端 mock：数据在内存中，刷新即重置；「提交下一步」只返回固定复核单号，不调用任何真实接口。
- 授权书为虚构条目，仅用于演示「必须选择」的约束；未接入文件上传或授权状态同步。
- 合成音频不是人声，仅用于验证起播/暂停行为；页面也不做真实转写或 AI 推理。
- 响应式在 1440×960 与 1280×800 下验证，更窄屏会切为单栏（样式中有断点），未做移动端手势适配。
- 浏览器验证以 Chromium 为主；Firefox/WebKit 未纳入自动化。
- 无真实鉴权与多用户并发控制；多人同时复核同一节目的冲突不在本期范围。

## 目录与日志

- 截图：`docs/screenshots/01..07`
- 录屏：`docs/media/ac1-playback-12s-to-18s.webm`
- 真实命令日志：`docs/checks/01-npm-test.log`、`02-npm-build.log`、`03-capture-screenshots.log`、`04-record-demo.log`、`05-layout-probe.log`；AC 状态汇总 `docs/checks/ac-states.log`
