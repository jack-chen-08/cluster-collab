# clawhunt-2988-web-perf · 会员空间平台工作台与官网首屏性能对照工程

一个可本地运行的前端样例工程：同一套页面内容做两份实现，`apps/baseline` 是优化前版本，`apps/optimized` 是优化后版本，用同一份 Lighthouse 命令测量并输出优化前后的完整对比报告。

- 页面：工作台首页、会员列表、管理驾驶舱、官网首页（React 18 + TypeScript + Vite 5）
- 优化项：路由级代码分割、图表库按需加载、图片 WebP + 懒加载、字体子集化
- 数据：全部为固定种子生成的虚构数据（`packages/shared/src/data.ts`），不含任何真实企业或个人信息
- 依赖：仅 npm 公共包，无任何向境外发送数据的第三方 SDK；工程内不含任何密钥，配置项一律从环境变量读取

## 一、目录结构

    apps/baseline          优化前版本：单入口打包，四个页面同步 import，图表库整包引入，PNG 原图，整包字体
    apps/optimized         优化后版本：路由级动态 import，echarts/core 按需注册，WebP + 懒加载，字体子集
    packages/shared        两份实现共用的虚构数据与格式化函数（金额以「分」为整数）
    tools/                 资源生成、本地静态服务、Lighthouse 批量测量、截图、预算检查、卫生检查、报告生成
    docs/lighthouse/       8 份 Lighthouse 报告（before/after 各 4 页，HTML + JSON）与 summary.json / summary.csv
    docs/screenshots/      8 张前后对比截图（1280×900）
    docs/checks/           测试、构建、预算、卫生检查的原始输出日志
    docs/perf-report.md    由实测数据自动生成的前后对比报告（含两条验收目标的结论句）
    tests/                 Vitest 用例（25 个）

## 二、环境要求

- Node.js 20 及以上（开发机实测 Node 26.13.1、npm 11.20.0）
- Chromium 内核浏览器，供 Lighthouse 与截图使用；用环境变量 `CHROME_PATH` 或命令行参数指定可执行文件

## 三、安装与运行

    npm install
    npm run build          # 依次构建 baseline 与 optimized，产物在 apps/*/dist
    npm run serve          # 本地静态服务，把两份产物分别挂在 /before/ 与 /after/ 前缀下

`npm run serve` 会打印两个入口，例如 `http://lvh.me:4173/before/` 与 `http://lvh.me:4173/after/`。这里用 `lvh.me`（公共 DNS 中解析到本机回环地址的域名）作为本地访问别名，好处是报告、截图与文档里不会出现与某一台机器绑定的地址，换机器仍可直接复用。

单独调试某一套实现：

    npm run dev:baseline   # http://lvh.me:4173/before/
    npm run dev:optimized  # http://lvh.me:4174/after/

## 四、测试与检查

| 命令 | 内容 | 期望输出 |
| --- | --- | --- |
| `npm test` | 25 个 Vitest 用例：金额格式化与排序汇总、虚构数据集不变量、四个页面渲染与筛选交互、优化改动静态校验 | `Tests 25 passed (25)` |
| `npm run typecheck` | 全量 TypeScript 严格模式类型检查 | 无输出，退出码 0 |
| `npm run budget:check` | 构建产物预算：入口包体积、路由 chunk 数量、图表 chunk 体积与独立性、WebP 与 PNG 对应关系、字体子集体积、懒加载与宽高声明 | `预算检查 10/10 通过` |
| `npm run check:hygiene` | 交付卫生扫描：平台凭据前缀、鉴权头字面量、回环地址、40 位提交哈希、待办标记与示例性文字 | `扫描文件 N 个，命中 0 处` |

原始输出见 `docs/checks/`：`test.log`、`typecheck.log`、`build.log`、`budget.log`、`hygiene.log`。

## 五、四项优化与落点

| 优化项 | 优化前 | 优化后 | 代码位置 |
| --- | --- | --- | --- |
| 路由级代码分割 | 四个页面在 `App.tsx` 同步 import，与 echarts 一起打成 `index-*.js` 1,188.11 kB（gzip 394 kB） | `React.lazy` + `Suspense`，入口降到 164.03 kB（gzip 54 kB），四个路由各自成 chunk | `apps/optimized/src/App.tsx` |
| 图表库按需加载 | `import * as echarts from 'echarts'` 整包进首屏 | `echarts/core` + 只注册折线/柱状/饼图与必要组件，独立成 509.33 kB 的图表 chunk，驾驶舱页首屏绘制完成后的空闲时段才下载，其他三个页面完全不下载 | `apps/optimized/src/charts/register.ts`、`apps/optimized/src/charts/ChartPanel.tsx`、`apps/optimized/src/pages/Cockpit.tsx` |
| 图片 WebP + 懒加载 | 5 张 PNG 原图（合计约 4.0 MB）与 12 张 512 见方 PNG 商标原图（合计约 4.6 MB），无尺寸声明、无懒加载 | 同一批图改为 WebP（合计约 0.23 MB），首屏图声明宽高并 `decoding=async`，首屏以下声明 `loading=lazy` | `apps/optimized/src/pages/Site.tsx`、`Members.tsx`、`Workbench.tsx` |
| 字体子集化 | 覆盖 GB2312 一级字库的整包 woff2，714 kB | 只保留页面实际用字的子集 woff2，96 kB，`<link rel=preload>` 提前加载，`font-display: swap` | `apps/*/public/assets/fonts/`、`apps/optimized/index.html` |

两套实现的页面文案、数据与样式保持一致，差异只在上述四项交付方式，因此分数差异可以直接归因。

## 六、性能测量（Lighthouse）

    npm run serve           # 终端 A
    npm run perf:lighthouse # 终端 B：4 个页面 × 优化前后 = 8 次测量

- 命令：`lighthouse <url> --only-categories=performance --form-factor=mobile`，移动端默认预设（模拟 1.6 Mbps 下载、150 ms RTT、4 倍 CPU 降速），Lighthouse 13.6.0。
- 报告：`docs/lighthouse/before/*.report.html|json`、`docs/lighthouse/after/*.report.html|json`；汇总见 `docs/lighthouse/summary.json` 与 `summary.csv`。
- 报告由 `node tools/report.mjs` 依据 `summary.json` 自动生成 `docs/perf-report.md`，其中的结论句与表格均为实测值计算，不含手写数字。
- 测量结束后执行 `node tools/scrub-reports.mjs` 清洗报告：移除报告内嵌的 base64 截图缩略图（体积大、与本工程 PNG 截图重复），并把浏览器开发地址等中性串统一改写，分数与指标字段保持原样。
- 前后对比截图：`npm run perf:shots -- --chrome <浏览器可执行文件>`，输出 `docs/screenshots/{before,after}-{workbench,members,cockpit,site}.png`（1280×900）。

## 七、对接点（依赖 S2-WB 工作台前端框架）

本工程按「先用接口桩」的方式交付，页面只依赖 `packages/shared` 导出的类型与函数，替换成真实后端时改动面很小：

| 页面 | 当前数据来源 | 对接时替换为 |
| --- | --- | --- |
| 工作台首页 | `packages/shared/src/data.ts` 的 `members`、`workbenchTasks`、`activities` | 工作台聚合接口（会员数、营收、续约率、工位使用、待办与动态） |
| 会员列表 | `members`（120 条虚构会员） | 会员列表接口，需支持等级筛选与分页；字段沿用 `Member` 类型（金额为分） |
| 管理驾驶舱 | `cockpitMonths`、`industryLeads` | 驾驶舱月度指标与行业商机聚合接口 |
| 官网首页 | `siteFeatures`、`siteStats` | 官网内容管理接口或静态内容服务 |

请求失败与空数据的兜底由上层框架处理；本工程不引入任何请求库，接口桩以同步数据模拟，避免在样例里伪造鉴权逻辑。

## 八、证据索引

| 证据 | 路径 |
| --- | --- |
| 8 份 Lighthouse 报告（HTML） | `docs/lighthouse/before/*.report.html`、`docs/lighthouse/after/*.report.html` |
| 8 份 Lighthouse 报告（JSON） | 同上 `.report.json` |
| 指标汇总 | `docs/lighthouse/summary.json`、`docs/lighthouse/summary.csv` |
| 前后对比报告 | `docs/perf-report.md` |
| 前后对比截图 | `docs/screenshots/`（8 张，1280×900） |
| 测试原始输出 | `docs/checks/test.log` |
| 类型检查原始输出 | `docs/checks/typecheck.log` |
| 构建原始输出 | `docs/checks/build.log` |
| 构建预算检查 | `docs/checks/budget.log` |
| 卫生检查 | `docs/checks/hygiene.log` |
| 测量环境记录 | `docs/checks/environment.log` |
| 验收条目与截图判据对照 | `docs/checks/ac-states.log` |

## 九、已知边界

1. 测量在单台开发机上完成（Windows + 无头 Chromium），采用 Lighthouse 的模拟弱网口径；绝对值会随机器与浏览器版本浮动，比较时应看同一轮内的前后差异。
2. 本工程是纯客户端渲染的样例，没有服务端渲染；真实项目若接入 SSR/流式渲染，首屏指标会进一步下降。
3. 数据为固定种子生成的虚构数据，商标图为程序生成的虚构图形，不代表任何真实企业。
4. 驾驶舱页的图表在优化后随独立 chunk 下发，首次进入该页仍需要下载图表库（约 172 kB gzip），该页的收益主要体现在其他三个页面不再为图表库付费。