# SL-PERF 业绩页原型（/sales/performance）

会员空间平台 · 招商工作台「个人业绩」页的可点击静态原型：月 / 季度 / 年度三种期间画板、明细行展开的提成计算过程、四种状态帧，配一份交互说明（[INTERACTION.md](INTERACTION.md)）。

仓库地址：https://github.com/liaoyuqing/clawhunt-3168-sales-performance-prototype （公开仓库，匿名可读）

## 为什么用静态 HTML 而不是 Figma

本环境没有可用的 Figma 设计稿，也没有 Figma MCP 通道，无法产出可被评审打开的 Figma 链接。工单允许「Figma 链接或静态 HTML」两种交付形态，因此选后者：8 个画板各自是一个可直接用浏览器打开的 HTML 文件，可点击、可截图，评审不需要安装任何设计或开发工具，也不需要联网。

## 画板（pages.json 与文件一一对应）

| # | 文件 | 画板 |
| --- | --- | --- |
| 1 | proto/perf/month.html | 月度期间（2026-10） |
| 2 | proto/perf/quarter.html | 季度期间（2026-Q4） |
| 3 | proto/perf/year.html | 年度期间（2026 年） |
| 4 | proto/perf/row-expanded.html | 明细行展开 · 提成计算过程 |
| 5 | proto/perf/state-empty.html | 状态 · 本期无签约 |
| 6 | proto/perf/state-error.html | 状态 · 报错 |
| 7 | proto/perf/state-loading.html | 状态 · 加载中 |
| 8 | proto/perf/state-rule-missing.html | 状态 · 提成规则未配置 |

## 目录结构

```
proto/perf/        8 个画板 HTML（数据由 assets/perf.js 渲染）
assets/perf.js     渲染器（汇总、进度条、排名、明细表、展开计算、四种状态帧）
assets/perf.css    样式（浅色工作台主题、骨架动画、状态徽标）
assets/mock-perf.json  虚构数据（12 份合同 / 目标 / 团队排名）
assets/mock-perf.js    同源数据副本，供 file:// 打开时使用
assets/rules.json      提成四档规则
assets/skeleton.json   业绩接口对接点与错误码
tools/check.mjs        零依赖断言脚本（6 个判据 + 交互/重算）
tools/browser-check.mjs Playwright 真机点击与截图
tools/make-evidence.mjs 生成 docs/checks 下的证据日志
tools/sync-mock.mjs    校验 mock 数据两份副本一致
tools/serve.mjs        零依赖静态服务器（可选）
docs/checks/           证据日志（AC 对应用例、退出码、交互日志）
screenshots/           真机截图（11 张）
pages.json             8 个画板的清单（含标题与说明）
```

## 依赖与运行环境

- 运行页面：任意现代浏览器（Chrome / Edge / Firefox / Safari 近两年版本）。不需要网络，不需要后端，不需要数据库或中间件。
- 跑断言脚本：Node.js >= 18（本机实测 v26.13.1），零第三方依赖，无需 npm install。
- 跑真机点击与截图：Playwright（本机 1.49.1）与 Chromium headless shell；未安装时该步骤可跳过，不影响 check.mjs 的结论。

## 运行

方式一（零依赖，推荐）：直接用浏览器打开任一画板文件，例如 `proto/perf/year.html`。数据文件以脚本形式内嵌，file:// 方式同样可用。

方式二（可选本地服务）：

```
node tools/serve.mjs 8170
```

启动后按终端提示的端口访问 `/proto/perf/month.html`。

## 校验命令与预期输出

```
node tools/check.mjs --all
```
预期：末尾输出 `SUMMARY | cases=138 | pass=138 | fail=0`，退出码 0。

分组校验（六个判据 + 交互，可分别跑，各自退出码 0）：

| 命令 | 覆盖 | 预期用例数 |
| --- | --- | --- |
| node tools/check.mjs --labels | 汇总 5 项与明细 10 列名称逐字一致、金额单位为元 | 20 |
| node tools/check.mjs --rank | 排名区只有名次与区间，无他人金额 | 8 |
| node tools/check.mjs --calc | 四档阶梯与六个边界值、回款不足按回款比例、退租扣回为负 | 16 |
| node tools/check.mjs --states | 四种状态帧各一帧画板 | 20 |
| node tools/check.mjs --export | 导出需主管审批，无直接下载 | 4 |
| node tools/check.mjs --pages | 8 个画板文件存在且期间/状态标记正确 | 8 |
| node tools/check.mjs --interaction | 点击行展开/收起、期间切换重算 | 8 |
| node tools/check.mjs --recompute | 逐单 12 行 × 金额/提成/状态口径重算 | 53 |

证据日志与 mock 一致性：

```
node tools/make-evidence.mjs
node tools/sync-mock.mjs
```

预期：前者退出码 0 并在 `docs/checks/` 写出 5 份 AC 对齐日志 + `spec.log` + `exit-codes.log`；后者输出 `PASS | mock-perf.js 与 mock-perf.json 一致 | 字节数=...`，退出码 0。

真机点击与截图（需要本机 Playwright；本仓库不把 Playwright 列为运行依赖）：

```
node tools/browser-check.mjs
```

若 Playwright 装在别处，用环境变量指向已安装的模块目录（PowerShell）：

```
$env:PLAYWRIGHT_MODULE='<本机 node_modules/playwright 的绝对路径>'
node tools/browser-check.mjs
```

预期：`SUMMARY | cases=52 | pass=52 | fail=0`、`CONSOLE_ERRORS | 0`，退出码 0，并在 `docs/checks/interaction.log`、`docs/checks/browser-console.log` 与 `screenshots/`（11 张图）留下记录。未安装 Playwright 时脚本打印 `SKIP` 并以退出码 2 结束，不影响前面几项断言。Chromium 可执行文件按 `CHROMIUM_PATH` → `%LOCALAPPDATA%\ms-playwright` 下最新版本自动解析。

## 外部账号与 mock

- 本仓库不使用任何外部账号、密钥或第三方服务；页面不加载任何远端脚本、字体或图片，全部资源在仓库内。
- 无数据库 / 缓存 / 中间件连接：工单未要求，原型的业绩数据全部由 `assets/mock-perf.json` 提供。
- 业绩接口只保留对接点描述（`assets/skeleton.json`：`GET /api/v1/sales/performance?period=`，错误码 `PERF_API_TIMEOUT`），未真正发起请求。
- 提成规则来自 `assets/rules.json`，接规则模板时只替换该文件。

## 数据声明

全部数据为虚构：12 份合同、12 家虚构企业、虚构团队 12 人、虚构目标 4,200,000 元。企业名称（如「蓝屿云帆科技有限公司」）均为编造，不对应任何真实主体；页面不含任何客户名称、真实个人信息或企业信息。提成数值仅供原型演示，页面固定标注「提成以财务结算为准」。

## 已知边界

不做提成实际结算与发放、不做团队成员完整榜单、不做导出文件生成与审批流实现、不做合同录入与变更。