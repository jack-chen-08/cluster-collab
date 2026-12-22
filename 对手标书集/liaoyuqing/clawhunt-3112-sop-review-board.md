# 【S6-SOPR-009】会员空间平台 · SOP 复盘看板页面与版本对比视图

订单 #3112 的交付仓库。`/sop-review` 页面用 React 19 + TypeScript + TDesign 实现：顶部筛选栏
（模板 / 版本号 / 会所 / 周期 / 日期区间）同步到 URL 查询参数并在刷新后保持；四张指标卡带与上一周期
的差值；完成率趋势折线；步骤明细表按超时率降序、>= 20% 红 / 10%–20% 橙、点击行展开跳过原因分布；
跳过原因 Top 10 条形图；导出数据包按钮每 3 秒轮询、最多 40 次；版本对比时指标卡并排展示两版数值与差值。
加载中、空数据、接口报错、无权限四种状态各有独立视图与截图。

后端 S6-SOPR-006（复盘读接口）与 S6-SOPR-007（导出服务）不在本仓库内。仓库自带 MSW 桩层，
离线即可完整跑通页面与全部测试；对接真实后端只改环境变量，不改页面代码。

## 1. 技术栈

| 层 | 选型 | 实测版本 |
| --- | --- | --- |
| UI 框架 | React + TypeScript | react 19.3.1 / typescript 7.0.2 |
| 组件库 | TDesign React | tdesign-react 1.19.0 / tdesign-icons-react 0.6.12 |
| 图表 | ECharts（本地打包，按需注册） | echarts 6.1.0 |
| 路由 | react-router-dom | 7.18.7 |
| 构建 | Vite | 8.4.1 |
| 单元测试 | Vitest + Testing Library + jsdom | vitest 5.1.2 / jsdom 31.0.1 |
| 截图证据 | Playwright（Chromium） | @playwright/test 1.65.2 |
| 联调桩 | MSW | msw 3.0.9 |

## 2. 目录结构

```
src/
  api/client.ts            接口封装：ApiError(status, code)、403 判定、URL 拼接
  api/types.ts             与 S6-SOPR-006/007 对齐的响应类型
  lib/filters.ts           URL 查询参数 <-> 筛选条件（parseFilters / applyFilters）
  lib/format.ts            百分比、时长、差值（pp）格式化
  lib/options.ts           模板 / 版本 / 会所下拉选项（虚构数据）
  hooks/useFilterState.ts  以 URL 为唯一真源的筛选状态
  hooks/useReviewData.ts   三接口并发加载 + loading/ready/empty/error/forbidden 状态机
  hooks/useExportPackage.ts 导出任务：3 秒轮询、最多 40 次、超时终止
  components/FilterBar.tsx     筛选栏（TDesign Select / Radio.Group / DateRangePicker）
  components/MetricCards.tsx   四张指标卡 + 周期差值 + 对比版本行
  components/TrendChart.tsx    完成率趋势折线（ECharts）
  components/StepTable.tsx     步骤明细表：降序、阈值配色、行展开跳过原因
  components/SkipReasonChart.tsx 跳过原因 Top 10 条形图
  components/ExportPanel.tsx   导出按钮与 done/failed/timeout 提示
  components/StateViews.tsx    加载中 / 空数据 / 报错 / 无权限四态视图
  components/EChart.tsx        ECharts 按需注册 + 无 canvas 环境的降级
  routes/SopReviewBoard.tsx    页面装配与区块编排
  mocks/                       MSW 桩：fixtures / handlers / scenario / browser / server
  test/setup.ts                jsdom 环境垫片（matchMedia / ResizeObserver / jest-dom）
e2e/screenshots.spec.ts    对真实构建产物截图的 Playwright 用例
scripts/check-dist-cdn.mjs AC4 检查脚本（CDN 域名 / 远程资源引用）
scripts/sha256-list.mjs    证据文件 SHA256 清单
docs/screenshots/          证据截图（8 张）
docs/checks/               AC4 输出、构建输出、测试输出等文本证据
```

## 3. 环境与离线复现

实测环境：Windows 11 + PowerShell 5.1，Node v26.13.1，npm 11.20.0，git 2.54.0.windows.1，
npm registry 指向 https://registry.npmmirror.com/。全程不访问任何外部 CDN；依赖安装后可断网运行。

```bash
# 1) 安装依赖（package-lock.json 已提交，可复现）
npm ci
# added 179 packages in 2m

# 2) 单元测试（Vitest + Testing Library，离线，接口全部走 MSW）
npm run test
#  Test Files  4 passed (4)
#       Tests  21 passed (21)
#    Duration  33.40s (transform 70%, import 17%, environment 5%, tests 5%, setup 2%)

# 3) 真实构建产物（mock 模式，VITE_MSW=1）
npm run build:mock
# ✓ built in 940ms

# 4) AC4 检查
node scripts/check-dist-cdn.mjs dist
# RESULT: PASS - 未发现外部 CDN 引用

# 5) 证据截图：Playwright 会先 build:mock，再起 vite preview (127.0.0.1:4173) 后截图
#    首次需要浏览器：npx playwright install chromium
npm run e2e
#   8 passed (2.6m)
```

开发调试：`npm run dev` 后访问 `http://localhost:5173/sop-review`；生产构建 `npm run build` 产出的
dist 不含 MSW（`main.tsx` 仅在 `import.meta.env.VITE_MSW === '1'` 时加载桩）。

完整的命令原文与末行输出见 `docs/checks/build.txt`、`docs/checks/vitest.txt`、`docs/checks/e2e.txt`。

## 4. 接口对接点

基址取 `import.meta.env.VITE_API_BASE`，默认 `/api/v1`（相对当前 origin 展开，浏览器与 jsdom 行为一致）。

| # | 方法与路径 | 服务 | 说明 |
| --- | --- | --- | --- |
| 1 | `GET /sop-review/summary` | S6-SOPR-006 | 当前周期指标、上一周期指标、可选对比版本指标、完成率趋势 |
| 2 | `GET /sop-review/steps` | S6-SOPR-006 | 步骤明细（执行数、超时数、超时率、跳过数、跳过原因分布） |
| 3 | `GET /sop-review/skip-reasons?limit=10` | S6-SOPR-006 | 跳过原因 Top N 与总跳过次数 |
| 4 | `POST /sop-review/exports` | S6-SOPR-007 | 创建导出任务，返回 `task_id` 与 `status`（running/done/failed） |
| 5 | `GET /sop-review/exports/{task_id}` | S6-SOPR-007 | 轮询任务状态，done 时带 `download_url` |

三个读接口共用同一组查询参数：`template`、`version`、`site`、`period`（week|month）、`from`、`to`
（`YYYY-MM-DD`）；`summary` 额外接受 `compare=<版本号>`。响应体关键字段：

```jsonc
// GET /api/v1/sop-review/summary
{
  "current":  { "period_label": "2026-W49", "instances": 1280, "completion_rate": 0.9231,
                 "overdue_rate": 0.0874, "skip_rate": 0.0312, "p90_seconds": 5180 },
  "previous": { "period_label": "2026-W48", "instances": 1196, "completion_rate": 0.9010, "...": "..." },
  "compare":  { "version": "v2", "metrics": { "completion_rate": 0.8874, "...": "..." } },
  "trend":    [{ "label": "2026-W43", "completion_rate": 0.8812 }, "..."]
}
```

错误码约定：403 `SCOPE_DENIED` 触发「无权限」视图（不是普通错误页），非 403 的失败进入「接口报错」视图
并给出重试按钮，`detail.code` 未提供时以 `HTTP <status>` 兜底。

## 5. MSW 场景开关

加 `?scenario=` 即可切换桩的响应形态（仅用于演示与截图，不影响真实对接）：

| scenario | 行为 | 对应证据 |
| --- | --- | --- |
| 缺省 / `ok` | 正常返回指标、步骤、跳过原因；导出任务第 2 次轮询完成 | `01-ready.png`、`06-compare.png` |
| `loading` | 三个读接口挂起不返回 | `02-loading.png` |
| `empty` | `instances = 0` 且步骤为空 | `03-empty.png` |
| `error` | 500 `AGGREGATION_UNAVAILABLE` | `04-error.png` |
| `forbidden` | 403 `SCOPE_DENIED` | `05-forbidden.png` |
| `export-failed` | 轮询返回 `status=failed` 与失败原因 | `07-export-failed.png` |
| `export-timeout` | 轮询永远 running，直到 40 次上限 | `08-export-timeout.png` |

## 6. AC 覆盖

| AC | 实现要点 | 证据 |
| --- | --- | --- |
| AC1 四态 | `StateViews.tsx` 四个独立视图；`useReviewData` 状态机区分 forbidden 与 error | `docs/screenshots/02-loading.png`、`03-empty.png`、`04-error.png`、`05-forbidden.png`（四张 SHA256 互不相同） |
| AC2 筛选同步 URL | `useFilterState` + `parseFilters/applyFilters`，URL 为唯一真源，非法参数回落默认 | `src/routes/SopReviewBoard.test.tsx`、`src/lib/filters.test.ts` |
| AC3 导出轮询上限 | `useExportPackage`：`setTimeout` 链，第 40 次未完成即 `timeout`，不再发第 41 次 | `src/hooks/useExportPackage.test.tsx`、`08-export-timeout.png` |
| AC4 无外部 CDN | ECharts 按需注册并本地打包；无外链字体/样式/脚本 | `docs/checks/dist-cdn-check.txt`、`docs/checks/dist-cdn-grep.txt` |

单元测试共 21 个用例，覆盖：URL 序列化/解析（6）、导出轮询（4：40 次超时停止、3 秒间隔、done、failed）、
步骤表（3：乱序入参仍降序、阈值配色、点击展开）、页面（8：四类筛选同步、刷新保持、版本对比、四态、就绪渲染）。

## 7. AC4：构建产物外部 CDN 检查

检查口径：只把「会被浏览器当作资源加载的远程地址」算命中——CDN 域名、`index.html` 里的远程
`src`/`href`、CSS 里的远程 `url()`/`@import`。库内部的文档链接与 W3C 命名空间常量不是资源请求，
单独列出备查（见 `docs/checks/dist-cdn-check.txt` 末尾参考列表）。

```bash
$ node scripts/check-dist-cdn.mjs dist
== AC4 dist 外部 CDN 检查 ==
扫描目录: dist
文件数: 5
文件清单:
  assets/browser-BXi5ylg_.js  413089 bytes
  assets/index-Days25Jv.css  198466 bytes
  assets/index-vxegCWSE.js  1366692 bytes
  index.html  426 bytes
  mockServiceWorker.js  17333 bytes

检查 1 - CDN 域名命中数: 0
检查 2 - index.html 远程 src/href 命中数: 0
检查 3 - CSS 远程 url()/@import 命中数: 0

RESULT: PASS - 未发现外部 CDN 引用
```

等价的 grep 用法（GNU grep 3.0，退出码 1 表示无匹配，输出为空）：

```bash
$ grep -rEi 'unpkg\.com|jsdelivr\.net|cdnjs\.cloudflare\.com|cdn\.bootcdn\.net|cdn\.staticfile\.org|fonts\.googleapis\.com|fonts\.gstatic\.com|ajax\.googleapis\.com|code\.jquery\.com|esm\.sh|skypack\.dev|lib\.baomitu\.com|npm\.elemecdn\.com' dist
$ echo $?
1
```

空输出与退出码 1 的原文记录在 `docs/checks/dist-cdn-grep.txt`。ECharts 6.1.0 通过
`echarts/core` 按需注册（LineChart / BarChart / Grid / Tooltip / CanvasRenderer），字体使用系统字体栈，
因此不存在运行时去 CDN 拉取脚本或字体的路径。

## 8. 证据清单与 SHA256

`npx playwright test` 对 `vite preview` 起的真实 dist 产物截图（1440x1000，deviceScaleFactor=2）：

| 文件 | 字节 | SHA256 | 对应 AC |
| --- | --- | --- | --- |
| docs/screenshots/01-ready.png | 476078 | 094564a239df4b57ac02d503e74e84a4d3b487353731698cf7576c57ed3eef9d | 就绪态（指标卡/趋势/表格/条形图） |
| docs/screenshots/02-loading.png | 155401 | a8ff991c5ecd64f2981e456dafa671e1d49f22de2835341a42824f4059161238 | AC1 加载中 |
| docs/screenshots/03-empty.png | 171896 | 1db415edf906667caec5f88601a80052d52d229422611402429d4028b1f6efe5 | AC1 空数据 |
| docs/screenshots/04-error.png | 172575 | 39288b29a33fa97fdd3f2f30a78e61964d1cd4a46680a63b0b43d39d5999a785 | AC1 接口报错 |
| docs/screenshots/05-forbidden.png | 214063 | f566e40d4777f71f8fcec330915847279f9a0a935a611b7f47e6524e52368c2f | AC1 无权限 |
| docs/screenshots/06-compare.png | 510466 | 17239a5a64330bec8a0daee0c1dbf081fdcb7ae4f03dda36b468aa99a7703c9b | 版本对比指标卡 |
| docs/screenshots/07-export-failed.png | 495841 | 8cd039c0251ae5c5ffdf6d721b0841b9f0203d17872639dd0b90377bf240c288 | AC3 失败分支 |
| docs/screenshots/08-export-timeout.png | 494168 | 6f89b2c92481e3f2d4da9ba7e4cd8eeba476a70b56837a8bbf2d9c879d3b9510 | AC3 40 次超时分支 |

复算哈希：`node scripts/sha256-list.mjs docs/screenshots`（输出同样存档于 `docs/checks/screenshots-sha256.txt`）。

## 9. 已知限制与取舍

- **包体**：mock 构建的主 chunk 约 1.37 MB（ECharts + TDesign 全量样式），Vite 给出 >500 kB 警告。
  交付物优先保证离线自包含，未做 `manualChunks` 拆包；接入真实后端后可把图表卡拆成异步路由。
- **后端是桩**：本仓库不实现 S6-SOPR-006/007，只按接口契约消费。真实对接设置 `VITE_MSW=0` 与
  `VITE_API_BASE` 即可，页面代码零改动。
- **版本对比只支持两版**：工单要求勾选后选第二版本，指标卡并排显示两版与差值；不做多版本矩阵。
- **导出下载**：桩里 `download_url` 返回站内路径；真实后端返回签名 URL 时页面直接用 `<a>` 打开，无需改动。
- **截图稳定性**：`animations: 'disabled'` + 400ms 稳定等待，避免图表入场动画导致像素抖动。
