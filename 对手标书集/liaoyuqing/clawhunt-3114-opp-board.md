# WB-OPP-BOARD · 商机看板可点击原型（返修 r2）

员工工作台「商机看板」页（`/opportunities`）的可点击原型：6 阶段列、20 张虚构商机卡片、HTML5 拖拽流转、
关闭原因 / 撮合结果弹框、禁止拖回、保存失败回弹，以及加载 / 报错 / 空看板状态。

> 本轮返修三处：① 新增真实录屏 `docs/recordings/close-reason-flow.mp4`（及 webm）；② 提交可离线直接打开的
> 单文件静态产物 `site/index.html`；③ 改写两张带金额的示例标题，并把不显示金额的检查扩到全部 20 张卡片。

全部数据为虚构样例（20 张商机、4 名员工、11 家虚构企业），不含真实企业名、金额或个人信息。
头像用姓名首字色块生成，不引用外部 CDN、字体与图片。

## 直接打开静态交付物（免安装、免构建）

- **方式一（推荐）**：下载或克隆仓库后，双击打开 `site/index.html`（地址栏显示 `file:///.../site/index.html`），
  用 Chrome / Edge 即可点击操作，无需 `npm install`、无需本地服务器。也可以只拷走这一个文件离线使用。
- **方式二**：把 `site/` 作为根目录交给任意静态服务器托管，访问 `index.html`；URL 参数仍然可用，
  如 `index.html?view=list`、`index.html?state=loading`。
- `site/index.html` 是 `npm run build` 的构建产物（197,263 字节，SHA-256 `132F9938…EA2E9`），JS 与 CSS 全部内联，
  无 `<script src>`、无 `<link href>`、无 `/src/main.tsx` 开发入口；已提交入库，不在 `.gitignore` 中。
- 端到端用例 `e2e/static-html.spec.ts` 通过 `file://` 打开这份构建产物，真实拖拽并走完关闭流程；
  实测 `httpRequests=[]`、`pageErrors=[]`，见 `docs/evidence/e2e.log` 与 `docs/evidence/static-html.log`。
- 本交付选择「静态 HTML」路线（验收允许 Figma 或静态 HTML 二选一），不包含 Figma 文件。

## 技术栈

| 层 | 选型 |
| --- | --- |
| 视图 | React 18.3.1 + TypeScript 5.6（strict） |
| 构建 | Vite 7.1.12 + vite-plugin-singlefile 2.3.4（JS/CSS 内联为单文件） |
| 单测 | Vitest 3.2.4 + jsdom + @testing-library/react |
| 端到端 | Playwright 1.65.2（Chromium；用例视口 1440×900、deviceScaleFactor 1.5） |
| 样式 | 手写 CSS（`src/index.css`，无 UI 库） |

## 开发、构建与预览

```bash
npm ci                 # 安装依赖（仅开发 / 重跑测试时需要）
npm run dev            # Vite 开发服务器（package.json 中端口 4414）
npm run build          # tsc -b && vite build，输出 site/index.html
npm run preview        # 预览构建产物（package.json 中端口 4415）
```

`npm run build` 的 `vite.config.ts` 设置了 `base: './'`、`build.outDir: 'site'`，并把全部 JS/CSS 内联进同一个
`site/index.html`。仓库直接提交 `site/`（而不是被 .gitignore 忽略的 `dist/`），确保评审拿到的就是可打开成品。

## 测试与真实结果（2026-12-17 本机实跑）

```bash
npm run typecheck      # npx tsc -b --pretty false → EXIT=0
npm test               # vitest run → Test Files 3 passed (3)，Tests 39 passed (39)
npm run test:e2e       # playwright test --reporter=list → 11 passed (42.7s)
npm run negative       # 两个变异均被测试抓住，还原后 tests_passed=39
npm run verify:static  # 8 项静态产物检查全部 PASS
```

- 端到端共 11 条：`e2e/board.spec.ts` 9 条 + `e2e/ac-states.spec.ts` 1 条量测 + `e2e/static-html.spec.ts` 1 条
  `file://` 直开验收。`playwright.config.ts` 的 `webServer` 会先 `npm run build` 再 `vite preview --port 4416`，
  `e2e/board.spec.ts` 与 `e2e/ac-states.spec.ts` 对新构建的 `site/index.html` 跑真实鼠标拖拽。
- 重跑 e2e 需要 Playwright Chromium；新机器可先执行 `npx playwright install chromium`。
- e2e 会重新生成 `docs/screenshots/` 的 19 张 PNG 以及 `docs/evidence/ac-states.log`（12 条机器行 + 首行命令 + 末行 EXIT=0）。
- 单测 39 条 = r1 原有 34 条 + 金额守卫新增 5 条（3 条规则/数据扫描 + 2 条看板与列表视图渲染检查）。
- `npm run negative` 故意把「>14 天」改成「>=14 天」、把禁止拖回改成放行，两条变异均返回 exit=1 且命中对应边界用例；
  脚本还原源码后重跑全量单测 39 passed，输出 `ALL_MUTANTS_CAUGHT`。

## 数据与演示时钟

- 六阶段：需求登记 → 匹配中 → 已引荐 → 洽谈中 → 撮合成功 / 已关闭（唯一终态）。
- 需求类型：融资、采购、合作、人才、场地；价值等级：高 / 中 / 低（只显示等级，不显示金额）。
- 停留天数 = 演示当天 `2026-12-11` 与卡片进入当前阶段日期的自然日差；**> 14 天**才标红，14 天整不标红。
- 初始分布：需求登记 5、匹配中 4、已引荐 4、洽谈中 3、撮合成功 2、已关闭 2（共 20 张，其中 6 张超期）。
- 边界样例：`OPP-2384` 停留 14 天（不红）、`OPP-2394` 停留 13 天（不红）。
- **金额修复**：`OPP-2408` 标题改为「A 轮融资进行中，寻产业资本领投」，`OPP-2381` 改为「新材料产线扩产，寻长期资本支持」。
  `src/lib/money.ts` 的 `MONEY_PATTERN` 匹配货币符号、数字 + 元/万/亿（含小数、千分位、空格）、中文数字 + 万/亿；
  不裸匹配单字「元」（避免把虚构企业「启元新材」误报为金额）。`e2e/ac-states.spec.ts` 扫描运行中全部 20 张卡片的可见文本：
  `cards=20,titles=20,hits=0,byCardHasMoney=false`。

## 演示条与 URL 参数

顶部深色演示条（仅原型使用）提供 5 个开关：`模拟保存失败`、`加载`、`报错`、`空看板`、`重置`。
也可用 URL 直接进入某个状态：`?state=loading`、`?state=error`、`?state=empty`、`?view=list`、`?fail=1`。
根节点 `data-last-drop` 记录最近一次拖拽结果（`ok` / `failed` / `blocked` / `none`），供自动化断言。

## 录屏（返修 #1，真实操作）

| 文件 | 规格 / 内容 |
| --- | --- |
| `docs/recordings/close-reason-flow.mp4` | H.264、1440×1100、25 fps、758 帧、**30.320 s**、1,538,033 字节；推荐播放 |
| `docs/recordings/close-reason-flow.webm` | VP9、同分辨率、25 fps、758 帧、**30.320 s**、8,663,521 字节；Playwright 原始录制 |
| `docs/evidence/recording-meta.json` | 录制来源、视口、时间线、最终状态、0 外链 / 0 页面异常 |
| `docs/evidence/recording.log` | ffprobe 实测、SHA-256、抽帧时间点、命令与 EXIT=0 |
| `docs/recordings/frames/01…06-*.jpg` | 从最终 webm 抽出的 6 张原尺寸回看帧（1440×1100） |

录屏由 `scripts/record-demo.mjs`（Playwright Chromium headless `recordVideo`）在 **`file:// site/index.html`** 上录制，
视口 1440×1100、dsf 1；鼠标按下 / 移动 / 松开与点击均为真实输入，断言 `httpRequests=0`、`pageErrors=0`。
画面底部字幕与指针圆环是录制脚本临时注入的说明叠层，应用源码与构建产物未改动。

| 约视频时刻 | 画面与操作 | 回看帧 |
| --- | --- | --- |
| 0:02.5 | 初始看板 6 列 20 张；目标为「需求登记」的 OPP-2411 | `docs/recordings/frames/01-initial-board.jpg` |
| 0:06.2 | 把 OPP-2411 拖到「已关闭」后弹出关闭原因框，4 个原因选项同时可见 | `docs/recordings/frames/02-close-dialog-four-reasons.jpg` |
| 0:15.8 | 不选原因直接点「确认关闭」被拦下：红字「请先选择关闭原因」，弹框仍在，卡片仍在需求登记列 | `docs/recordings/frames/03-confirm-without-reason.jpg` |
| 0:20.5 | 选中「无合适资源」，提示变为「已选：无合适资源」 | `docs/recordings/frames/04-reason-selected.jpg` |
| 0:24.2 | 确认后 OPP-2411 进入「已关闭」列顶，带标签「关闭：无合适资源」，已关闭 2→3、需求登记 5→4 | `docs/recordings/frames/05-closed-result-with-toast.jpg` |
| 0:29.5 | 全流程完成汇总字幕；卡片仍留在已关闭列并带原因标签 | `docs/recordings/frames/06-final-summary.jpg` |

复现录制：`FFMPEG_PATH=<本机 ffmpeg.exe> npm run record`（需要先 `npm ci` 并构建出 `site/index.html`；已安装 Playwright Chromium）。

## 截图（19 张，e2e 重新生成）

| 文件 | 内容 |
| --- | --- |
| `docs/screenshots/01-board-overview.png` | 看板总览（六列、列头计数、20 张卡，含改写后的两张标题） |
| `docs/screenshots/02-column-counts.png` | 列头数量统计特写 |
| `docs/screenshots/03-stale-red-days.png` | 匹配中列：红色停留天数 |
| `docs/screenshots/04-card-anatomy.png` | 单卡字段特写（17 天标红） |
| `docs/screenshots/05-close-dialog.png` | 关闭原因弹框（4 个原因） |
| `docs/screenshots/06-close-dialog-required.png` | 未选原因点确认的必填提示 |
| `docs/screenshots/07-close-dialog-selected.png` | 选中「无合适资源」 |
| `docs/screenshots/08-close-result.png` | 关闭后卡片落入已关闭列 |
| `docs/screenshots/09-match-dialog.png` | 撮合结果弹框（5 种成功形式 + 日期） |
| `docs/screenshots/10-match-result.png` | 撮合成功后的结果标签 |
| `docs/screenshots/11-closed-drag-forbidden.png` | 已关闭拖回：禁止提示 toast |
| `docs/screenshots/12-save-failure-rollback.png` | 保存失败：卡片回弹 + 错误提示 |
| `docs/screenshots/13-filter-owner.png` | 按负责员工筛选 |
| `docs/screenshots/14-filter-type.png` | 按需求类型筛选 |
| `docs/screenshots/15-only-mine-empty-column.png` | 只看我的 + 已关闭列空态引导 |
| `docs/screenshots/16-list-view.png` | 列表视图（20 行，超期标注） |
| `docs/screenshots/17-loading.png` | 加载骨架屏 |
| `docs/screenshots/18-error.png` | 报错态 |
| `docs/screenshots/19-empty-board.png` | 空看板 |

## 目录

```
site/index.html           单文件静态交付物（直接双击打开）
src/
  App.tsx                 看板状态机：卡片、筛选、视图、弹框、toast、演示开关
  components/Board.tsx    六列看板与拖放目标（dragover 高亮、drop 派发）
  components/OppCard.tsx  商机卡片（draggable、停留天数、已关闭锁标、价值等级）
  components/Dialogs.tsx  关闭原因弹框 / 撮合结果弹框
  components/Toolbar.tsx  负责员工、需求类型、只看我的、清除筛选、看板/列表切换
  components/ListView.tsx 列表视图（20 行，超期标注）
  components/DemoBar.tsx  顶部演示条：模拟保存失败、加载、报错、空看板、重置
  components/StateScreens.tsx 骨架屏 / 错误态 / 空看板
  lib/board.ts            纯函数：停留天数、列计数、筛选、关闭/撮合校验、拖拽判定
  lib/flow.ts             planDrop：一次拖拽的完整决策（含保存失败回弹）
  lib/money.ts            金额检测（MONEY_PATTERN / containsMoney / findMoney）
  data/seed.ts            20 张虚构商机 + 4 名员工（两张标题已去金额）
tests/                    39 条 Vitest 单测（含 5 条金额守卫）
e2e/                      Playwright 用例、拖拽 helper、AC 状态量测、file:// 静态验收
scripts/negative-check.mjs  变异检查失败长相
scripts/record-demo.mjs     真实操作录屏（webm → mp4）
scripts/verify-static.mjs   静态产物自包含 / 数据一致性检查
docs/screenshots/         19 张验收截图（01-… 顺序）
docs/recordings/          录屏 mp4 / webm 与 6 张回看帧
docs/evidence/            typecheck / unit / build / e2e / negative / ac-states / static-html / recording 日志
docs/interaction.md       交互说明、静态产物与录屏说明
```

## 证据日志

`docs/evidence/` 下每份 `.log` 的首行是实际命令，末行是 `EXIT=0`：

- `typecheck.log`：`npx tsc -b --pretty false`
- `unit.log`：`npx vitest run --reporter=verbose`（Test Files 3 passed、Tests 39 passed）
- `build.log`：`npm run build`（40 modules；site/index.html 197.26 kB │ gzip 62.19 kB；built in 1.21s）
- `e2e.log`：`npx playwright test --reporter=list`（11 passed (42.7s)，含 file:// 用例）
- `static-html.log`：`node scripts/verify-static.mjs`（8 项 PASS）
- `negative.log`：`npm run negative`（2 个变异均被抓住，还原后 tests_passed=39）
- `ac-states.log`：验收状态机器行 12 条（AC 编号 / 状态项 / 期望 / 实测 / 证据文件 / PASS）
- `recording.log`：录屏规格、SHA-256、抽帧时间点；`recording-meta.json` 为对应的机器可读时间线

## 已知边界

- 纯前端原型：拖拽结果只存在内存，刷新或点「重置」即回到 20 张初始样例；没有后端与登录。
- 保存失败由演示开关模拟（`simulateFail`），不涉及真实网络请求。
- 键盘可 Tab 聚焦卡片，但换列仍依赖鼠标拖拽（HTML5 drag&drop 的键盘替代未实现）。
- 单页原型仅覆盖「商机看板」一页，左侧导航其余入口为静态装饰、不跳转。
- 关闭原因弹框未选原因时不是把按钮置灰，而是点击「确认关闭」后显示红色提示「请先选择关闭原因」并阻止提交。
- 录屏仅演示关闭原因主流程（AC2）；撮合结果、禁止拖回、保存失败回弹的实测画面见上述 19 张截图与交互说明。
