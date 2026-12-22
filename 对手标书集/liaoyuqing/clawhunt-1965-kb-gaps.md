# 知识缺口与纠错处理页（/kb/admin/gaps）

会员空间运营后台的「知识缺口与纠错处理」页。左侧「知识缺口」页签收集用户反复问、但知识库答不好的问题；右侧「纠错」页签处理用户对已有回答的纠正。两个页签各自带状态/类别筛选，缺口列表默认按提问次数从高到低排。

接口是 mock，但返回形状与真实后端一致（`Promise` + 分页壳 `{ items, total, page, pageSize }` + 业务错误码 `REASON_REQUIRED` / `DOC_REQUIRED` / `OWNER_REQUIRED`），后续把 `src/services/mock/client.ts` 换成真实请求即可，页面与测试不用改。

## 环境要求

| 项 | 版本 |
| --- | --- |
| Node.js | 20 LTS 及以上（本次实测 v26.13.1） |
| npm | 10 及以上（本次实测 11.20.0） |
| 浏览器（仅截图/取证脚本用） | Playwright 自带 Chromium |

## 技术栈与依赖版本

工作台统一技术约定是 **React + TypeScript + TDesign**，因此界面组件全部来自 TDesign React，不自造控件：

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| react / react-dom | 18.3.1 | 视图层 |
| react-router-dom | 7.18.7 | 路由（`/kb/admin/gaps`） |
| **tdesign-react** | **1.19.0** | Tabs、Table、Select、Button、Dialog、Input、Textarea、Tag、CheckTag |
| **tdesign-icons-react** | **0.6.12** | 图标（TDesign 组件内部依赖） |
| vite | 7.3.8 | 构建与预览 |
| typescript | 5.9.3 | 类型检查 |
| vitest / @testing-library/react / jsdom | 3.2.7 / 16.3.3 / 26.1.0 | 测试 |
| playwright | 1.65.1 | 截图与浏览器取证 |

第三方库一共只装了上面这些，没有引入 antd / MUI 之类的第二个组件库。样式分两层：

- `tdesign-react/es/style/index.css`（`src/main.tsx` 引入）—— 组件自身的全部外观；
- `src/styles/gaps.css` —— 只剩页面级排版（页头、面板容器、单元格内复合排版、文档列表行），**不再重写任何组件内部样式**。

`npm install` 之后不需要额外下载字体或图标文件。

### TDesign 组件替换范围

| 位置 | 换成了 | 说明 |
| --- | --- | --- |
| `index.tsx` 页签 | `Tabs` + `Tabs.TabPanel` | 页签标题里的计数用 `label` 插槽渲染 |
| `GapTab.tsx` / `CorrectionTab.tsx` 列表 | `Table`（`PrimaryTableCol<T>[]`） | 行级证据锚点走 `rowAttributes` 挂到真实 `<tr>` |
| 状态列 | `Tag`（theme 随状态变化） | 待处理 warning / 已指派 primary / 已解决 success / 不处理 default |
| `Filters.tsx` 两个下拉 | `Select`（由 `components/FieldSelect.tsx` 薄封装） | 原生 `select` 已全部移除 |
| 表格行内动作、弹窗底部按钮、清除筛选 | `Button`（`tag="button"`） | 必须渲染真 `<button>`，否则 `disabled` 不是原生属性 |
| 五个弹窗 | `Dialog`（`visible` + `footer`） | 由组件自己渲染遮罩与 portal，不再手写 `.kb-dialog-mask` |
| 文档搜索框 | `Input` | 用组件 ref 拿真实 `<input>` 挂测试锚点 |
| 原因输入（不处理 / 驳回） | `Textarea`（`maxLength`） | 200 字上限由组件属性 + 纯函数双重保证 |
| 文档多选 | `CheckTag` | 选中态由 `checked` 驱动 |

## 安装与本地运行

```bash
npm install
npm run dev        # 开发服务器，端口 5195
# 打开 http://localhost:5195/kb/admin/gaps
```

生产构建与本地预览（截图和取证脚本都对着预览端口跑）：

```bash
npm run build      # tsc --noEmit && vite build，产物在 dist/
npm run preview    # 预览服务器，端口 4195
```

`npm run build` 成功时的末行输出形如：

```
dist/index.html                   0.42 kB │ gzip:  0.31 kB
dist/assets/index-*.css         206.63 kB │ gzip: 22.74 kB
dist/assets/index-*.js          714.12 kB │ gzip: 221.50 kB
✓ built in 25.87s
```

**证据构建。** 验收脚本要读「点了之后到底发了几次请求」，但生产包不该挂任何 `window` 钩子，所以把采集能力放进独立的构建模式：

```bash
npm run build:evidence    # tsc --noEmit && vite build --mode evidence，产物仍在 dist/
npm run preview:evidence  # 预览证据构建，端口 4195
```

`PROBE_ENABLED = import.meta.env.MODE === "evidence"` 在生产构建里是编译期常量 `false`，探针模块整个被 tree-shaking 摇掉；实测生产包 grep 不到 `__kbProbe` / `__kbCalls` / `__kbLastPayload` 任何一个字符串，体积也比证据构建小 1.04 kB（714.12 kB vs 715.18 kB）。

## 测试

```bash
npm test           # vitest run，单元 + 组件测试
npm run typecheck  # 只跑 tsc --noEmit
```

9 个测试文件、50 条用例，全部通过时的末行：

```
 Test Files  9 passed (9)
      Tests  50 passed (50)
```

### 测试文件与覆盖点

| 文件 | 覆盖 |
| --- | --- |
| `tests/no-reason-block.spec.tsx` | AC2：空原因/全空白 disabled、强行点击后调用次数为 0、填 1 字后同路径调用 1 次、200 字上限截断、纯函数与服务端闸门 |
| `tests/resolve-needs-doc.spec.tsx` | AC3：未选文档 disabled 且调用 0、搜「会员」有结果、300ms 防抖只发 1 次、多选 payload 长度、搜不到空态且禁用、服务端 DOC_REQUIRED |
| `tests/assign-owner.spec.tsx` | 指派：未选负责人不可提交、选中后状态与负责人同步、终态行无操作按钮、OWNER_REQUIRED |
| `tests/sort-by-count.spec.tsx` | 排序：纯函数降序、同次数按最近提问时间倒序、渲染层 DOM 顺序严格不增 |
| `tests/filter-state.spec.tsx` | 筛选：状态/类别、两页签互不影响、清除筛选、下拉选项来自真实数据、选不存在的选项不会改值（走 TDesign 的「点开浮层→点选项」路径） |
| `tests/correction-adopt-reject.spec.tsx` | 纠错：采纳、驳回原因必填、终态行 0 个操作、被引片段 `<mark>` 高亮、超 3 行快照折叠 |
| `tests/tabs-and-render.spec.tsx` | AC1：两个页签列结构与行数 |
| `tests/probe.spec.ts` | 证据探针：生产构建不写 window、快照是副本（改原对象不影响）、白名单外字段不外泄、数组也复制 |
| `tests/tdesign-render.spec.tsx` | 组件约束：表格确实是 `div.t-table` 内的 table 且无裸 `<table>`、行锚点在真 `<tr>` 上、下拉是 `.t-select` 且全页 0 个原生 `select`、弹窗是 `.t-dialog` 且无手写遮罩、按钮是真 `<button class="t-button">`、状态是 `Tag` 且主题随状态变化 |

## 截图与浏览器取证

截图（对证据构建跑，端口 4195）：

```bash
npm run build:evidence && npm run preview:evidence   # 另开一个终端，保持运行
npm run shots        # Playwright 1440x1080，输出 docs/screenshots/*.png + docs/checks/screenshots-dom.json
```

浏览器取证要同时看两个构建：证据构建（4195）跑 52 条 AC 断言，生产构建（4196）先做「一个钩子都没有」的反向断言。

```bash
npm run build && Copy-Item dist dist-prod -Recurse -Force      # 生产构建留一份
npm run build:evidence                                        # dist 换成证据构建
npm run preview:evidence                                      # 4195：证据构建
npx vite preview --outDir dist-prod --port 4196 --strictPort   # 4196：生产构建
$env:PROD_URL="http://localhost:4196"; $env:BASE_URL="http://localhost:4195"
npm run evidence     # 先打印 PROBE_ABSENT_IN_PRODUCTION_BUILD=true，再跑 52 条
```

`docs/screenshots/` 下 8 张图：`gap-tab.png`、`correction-tab.png`、`resolve-dialog.png`、`no-reason-error.png`、`assign-dialog.png`、`reject-dialog.png`、`doc-search-empty.png`、`filter-select.png`。其中前四张是 AC 主图，`filter-select.png` 专门拍「TDesign 下拉浮层已展开、当前值=待处理、可见行 5 条」这一现场。另在 `shots/` 下放了同名四张副本以对齐提案里写的 `shots/{gap-tab,correction-tab,resolve-dialog,no-reason-error}.png` 路径。每张图配套的同值 DOM 数值在 `docs/checks/screenshots-dom.json`（含 `uiKit` / `tTable` / `tButtons` / `tDialogs` 这几项组件现场事实）。

`docs/checks/` 下另有：`npm-ci.log`、`typecheck.log`、`vitest.log`、`build.log`、`build-evidence.log`、`screenshots.log`、`e2e-evidence.log`（原始命令输出），以及 `ac1-tabs.md`、`ac2-dismiss-reason.md`、`ac3-resolve-doc.md`、`ac4-sort-filter.md`（固定字段 `AC编号｜状态项｜期望值｜实测值｜结论｜证据文件` 的对照表）与 `e2e-raw.json`（原始数据）。

## 目录结构

```
src/
  types.ts                        领域类型（Gap / Correction / DocHit / Member / Paged）
  App.tsx                         路由：/kb/admin/gaps
  main.tsx                        ReactDOM 挂载
  styles/gaps.css                 页面级排版（组件外观由 TDesign 自带样式负责）
  pages/kb/admin/gaps/
    index.tsx                     页面壳：TDesign Tabs 两个页签 + 各自筛选状态
    GapTab.tsx                    知识缺口页签（表格、三操作入口、终态锁定）
    CorrectionTab.tsx             纠错页签（快照折叠、被引片段高亮、采纳/驳回）
    Filters.tsx                   状态/类别筛选（按 scope 复用）
    AssignDialog.tsx              指派负责人
    ResolveDialog.tsx             标记已解决（文档搜索 + 多选，300ms 防抖）
    DismissDialog.tsx             不处理（原因必填，≤200 字）
    RejectReasonDialog.tsx        驳回纠错（原因必填）
  services/mock/
    client.ts                     mock 接口层 + 调用计数 + 请求体快照
    probe.ts                      证据探针：只在 evidence 构建下把快照副本写到 window.__kbProbe
    gaps.json  corrections.json  docs-search.json   种子数据
  utils/
    validators.ts                 三条必填校验的纯函数（对话框/处理器/服务端共用同一判定）
    sort-by-count.ts              次数降序 + 同次数按时间倒序 + id 升序（保证稳定）
    filter-state.ts               筛选谓词与选项推导
  components/
    FieldSelect.tsx               TDesign Select 薄封装（外层带 data-value，供测试与证据读取当前值）
tests/          9 个 vitest 文件（含 tdesign-helpers.ts：点开浮层→点选项的公共动作）
scripts/        screenshot.mjs（截图）、evidence.mjs（浏览器取证）
docs/           screenshots/（PNG）、checks/（日志与对照表）
```

## 关键实现说明

**组件库替换（v2 返修）。** 上一版是三页手写 CSS 的原生控件，与订单要求的 TDesign 不符，本轮按买方点名的 Tabs / Table / Select / Button / Dialog / Input 全部换成 `tdesign-react@1.19.0`。换的时候踩到四个与测试相关的坑，都在代码里留了说明：

1. `Button` 默认渲染 `div[type=button]`，`disabled` 只是 class。必须 `tag="button"` 才是真按钮，否则「未填原因不可提交」在语义上不成立 —— 反例实验里去掉 `tag` 后 `no-reason-block.spec.tsx` 直接红 2 条。
2. `Select` 的 DOM 是「只读 input + 浮层 li」，不是原生 `<select>`：`fireEvent.change` 会抛 `The given element does not have a value setter`，`data-testid` 也不透传到内层。所以包了一层 `FieldSelect`，测试改走「点开浮层 → 点选项」的真人路径（`tests/tdesign-helpers.ts`）。
3. `Table` 的行级锚点必须用 `rowAttributes` 挂到真实 `<tr>`，`data-testid` 直接传给 `Table` 是落在包裹 div 上的；回调参数名是 `rowIndex` 而不是 `index`。
4. `Input` 的 `data-testid` 落在 `.t-input__wrap` 上，要拿真 `<input>` 得用 `ref.current.inputElement`。

断言没有一条是为了变绿而删的：AC2/AC3 的调用次数、payload、空态禁用全部保留，只是把「操作哪个元素」从原生控件换成 TDesign 控件。新增的 `tests/tdesign-render.spec.tsx` 专门守「组件确实是 TDesign」这条，并且是正例+反例成对写的。

**必填校验的三层拦截。** AC2「不处理必须填原因」与 AC3「标记已解决必须先选文档」都不是只把按钮变灰：

1. 按钮 `disabled`——校验不通过时不可点；
2. 提交处理器第一行 `if (!checked.ok) return;`——按钮被程序化触发也不会走提交；
3. mock client 的前置断言——`dismissGap` 收到空原因抛 `REASON_REQUIRED`，`resolveGap` 收到空 `docIds` 抛 `DOC_REQUIRED`。

三层调用的是同一份 `src/utils/validators.ts`，不会出现「按钮说不能提交、处理器却放行」的裂缝。计数 `calls.dismissGap` / `calls.resolveGap` 在**校验之前**自增，因此测试与浏览器取证能区分「请求压根没发出（0 次）」和「发出了但被服务端拒绝（1 次 + 抛错）」。

**排序。** `sortByCountDesc` 先比次数降序，次数相等再比最近提问时间倒序，最后按 id 升序兜底；最后一级保证相等元素的顺序稳定，不会随引擎实现漂移。表格行的 `data-count` 让测试直接读真实 DOM 顺序断言「严格不增」，而不是只断言数组。

**筛选。** 两个页签各持一份 `{ status, category }` state，在缺口页签筛成「待处理」后切到纠错，纠错的状态下拉仍是「全部状态」。空串代表「全部」，不是「筛出空状态」。

**文档搜索防抖。** `ResolveDialog` 里 `SEARCH_DEBOUNCE_MS = 300`，输入「会」「会员」「会员权」三次连续变化只发 1 次请求；结果区带 `data-result-count` / `data-searched`，空态显示 `resolve-doc-empty` 并保持提交禁用。

**证据采集与生产隔离。** 计数与最近一次请求体是模块级可变对象，**不**直接挂到 `window` 上。`src/services/mock/probe.ts` 的 `publishProbe` 把「计数器浅拷贝 + 白名单字段（`gap_id` / `dismiss_reason` / `linked_doc_id` / `owner_id` / `correction_id` / `reject_reason`，数组再切一份）」打包成快照写进 `window.__kbProbe`；开关是 `import.meta.env.MODE === "evidence"`，生产构建里是编译期常量 `false`，调用点被摇掉、探针模块不进包。因此默认 `npm run build` 的产物里既没有 `window.__kbProbe`，也没有旧版的 `window.__kbCalls`，不存在「长期持有模块内对象引用」的泄漏面与数据面。单测用第三个参数注入 `enabled`，源码不读 `process.env`。

**纠错页签细节。** 被引原文片段按 `quotedHighlight` 切成普通/高亮两段，高亮用 `<mark>`；回答快照超过 3 行时折叠，初始折叠、点「展开全文」展开；已采纳/已驳回行不渲染任何操作按钮。

## 验收对照（AC × 证据）

| AC | 要求 | 产物 | 机器证据 | 截图 |
| --- | --- | --- | --- | --- |
| 组件库 | 界面跑在 TDesign React 1.19.0 上（买方退返点） | `index.tsx`、`GapTab.tsx`、`CorrectionTab.tsx`、`Filters.tsx`、五个 `*Dialog.tsx` | `docs/checks/e2e-evidence.log` 的 `TDESIGN_UIKIT=true` 与 `TDESIGN_DOM ... 原生select=0`、`tests/tdesign-render.spec.tsx` | 全部 8 张 |
| 0 | 生产构建不暴露任何 window 钩子 | `probe.ts`、`client.ts` | `docs/checks/e2e-evidence.log` 的 `PROBE_ABSENT_IN_PRODUCTION_BUILD=true`、`tests/probe.spec.ts` | — |
| AC1 | 两个页签各自成页、列齐全 | `index.tsx`、`GapTab.tsx`、`CorrectionTab.tsx` | `docs/checks/ac1-tabs.md`（9/9）、`tests/tabs-and-render.spec.tsx` | `gap-tab.png`、`correction-tab.png` |
| AC2 | 不处理必填原因，未填不能提交 | `DismissDialog.tsx`、`validators.ts` | `docs/checks/ac2-dismiss-reason.md`（14/14）、`tests/no-reason-block.spec.tsx` | `no-reason-error.png` |
| AC3 | 标记已解决必须先选关联文档 | `ResolveDialog.tsx`、`docs-search.json` | `docs/checks/ac3-resolve-doc.md`（18/18）、`tests/resolve-needs-doc.spec.tsx` | `resolve-dialog.png`、`doc-search-empty.png` |
| AC4 | 按次数排序、按状态/类别筛选 | `sort-by-count.ts`、`filter-state.ts`、`Filters.tsx` | `docs/checks/ac4-sort-filter.md`（11/11）、`tests/sort-by-count.spec.tsx`、`tests/filter-state.spec.tsx` | `gap-tab.png` |

## 已知限制

- 接口是纯前端 mock（内存数组 + Promise），没有真实后端；分页壳与错误码按真实约定留好，接后端时替换 `src/services/mock/client.ts` 即可。
- 未录制操作视频。本批次的取证方式是「Playwright 真浏览器逐步操作 + 期望/实测对照表 + 截图 + DOM 数值」，没有录屏；如果验收要求视频，需要额外做，这里如实说明。
- 大数据量下的虚拟滚动未做：种子数据 9 条缺口 / 6 条纠错，表格直接渲染全部行。若单页上千行需要再加虚拟列表。