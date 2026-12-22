# 业绩看板页（/sales/performance）

销售工作台的业绩看板页面：周期切换（月 / 季 / 年）、指标卡片、签约排行榜、最近 12 个周期签约额柱状图、计入业绩的合同明细。
前端 React + TypeScript + TDesign，图表使用 ECharts（Apache-2.0）。所有数据均为虚构演示数据，不含任何真实企业或个人信息。

## 运行环境

- Node.js 18 及以上（实测 Node 26.13.1、npm 11.20.0）
- 依赖见 `package.json`：react 18.3.1、react-dom 18.3.1、react-router-dom 6.26.2、tdesign-react 1.19.0、echarts 5.6.0
- 开发依赖：vite 5.4.11、typescript 5.6.3、vitest 2.1.4、@testing-library/react 16.0.1、@playwright/test 1.65.1、playwright 1.65.1

## 安装与启动

两类命令要分清：`npm ci` 只安装 npm 依赖，**不会下载浏览器二进制**；只有生成截图证据的 `npm run shot` 需要 Chromium，因此在首次截图前必须单独安装浏览器。

```bash
npm ci                                  # 按 package-lock.json 安装 npm 依赖（实测 218 个包）
npx playwright install chromium         # 安装截图用 Chromium（等价于 npm run browser:install）

npm run test                            # 单元/组件测试，不需要浏览器
npm run typecheck                       # tsc --noEmit，不需要浏览器
npm run build                           # 类型检查 + 生产构建，不需要浏览器

npm run shot                            # Playwright 真实浏览器截图 + 断言，需要浏览器
npm run dev                             # 开发服务，端口 5288；终端会打印实际访问地址
npm run preview                         # 预览生产构建
```

可复现顺序固定为：`npm ci` → `npx playwright install chromium`（或 `npm run browser:install`）→ `npm run shot`。只跑测试、类型检查或构建时，第一、二步之后即可，无需浏览器。生产构建：先设置 `VITE_DATA_SOURCE=http`（后端接口地址），再执行 `npm run build`。
打开终端输出的地址后访问 `/sales/performance`。仓库默认 `VITE_DATA_SOURCE=mock`（演示数据源），此时可用 `?view=` 切换演示身份：

| 参数 | 身份 | 范围切换 |
| --- | --- | --- |
| `?view=consultant`（默认） | 顾问 林墨 | 无 |
| `?view=supervisor` | 主管 陈屿 | 本人 / 团队 / 会所，默认团队 |
| `?view=club_leader` | 会所负责人 周启 | 本人 / 团队 / 会所，默认会所 |

启动后预期输出：Vite 打印服务就绪信息与访问地址；浏览器打开页面可见标题「业绩看板」、3 张指标卡片、口径说明、排行榜、柱状图与合同明细。

## 数据源、身份与安全

- 环境变量见 `.env.example`：`VITE_DATA_SOURCE` 选择数据源（`mock` 默认，`http` 为真实后端），`VITE_API_BASE` 是后端基础地址，`VITE_API_ORIGIN` 是后端源，用于内容安全策略。
- `VITE_DATA_SOURCE=mock` 只在开发构建（`npm run dev`，`import.meta.env.DEV`）中可用：此时 `?view=consultant|supervisor|club_leader` 可切换演示身份，便于评审与截图复现。**生产构建（`npm run build`）完全忽略 `?view=`**，角色与可见范围一律取接口登录态。
- `VITE_DATA_SOURCE=http` 时，页面完全忽略 `?view=`，角色与可见范围只取自接口返回的 `viewer` 与 `scope` 字段；接口未返回角色时页面报错而不是降级放行。
- 生产部署必须设置 `VITE_DATA_SOURCE=http` 后重新构建：生产构建如果仍指向 mock 演示源，会在启动时直接报错「生产构建禁止使用 mock 演示数据源」并拒绝渲染，不会以演示身份对外提供服务。mock 数据源仅用于开发与演示。
- 数据范围由后端裁定：页面只发送周期与范围意向，汇总值与明细列表一律使用接口返回值，前端不按本地角色扩大或过滤数据。顾问、主管、会所负责人的可见范围均在服务端校验。
- 内容安全策略：`index.html` 直接声明 CSP，`vite.config.ts` 在构建/开发时按 `VITE_API_ORIGIN` 追加后端源；固定 `default-src 'self'`、`object-src 'none'`、`base-uri 'self'`、`frame-ancestors 'none'`、`form-action 'self'`，`connect-src` 与 `img-src` 在 `'self' data:` 之外仅追加 `VITE_API_ORIGIN` 配置的源，不写死任何主机名。
- 仓库为公开仓库（工单交付方式要求提供仓库链接）。仓库内出现的所有企业名、会所名、员工名、合同编号与金额均为程序生成的虚构演示数据，不来自任何真实企业、组织或个人；公开仓库中不含任何真实个人信息、企业信息、凭据或外部密钥。演示数据包含 45 名虚构员工、4 个虚构会所与若干虚构企业。

## 页面结构与口径

- 顶部：周期类型（月 / 季 / 年）+ 周期选择；主管与会所负责人额外显示统计范围（本人 / 团队 / 会所），顾问视角不渲染该控件。
- 指标卡片：签约额（首年金额口径）、签约合同数、签约工位数；每张卡片显示与上一周期相比的变化（上升绿色 ▲、下降红色 ▼、上一周期为 0 时显示「—」）。
- 口径说明固定一行，原文：「签约额 = 合同首年金额，按签署完成日计入，不含押金；回款与开票不在此统计」。
- 排行榜：名次（前三名奖牌图标）、顾问、签约额、合同数、工位数；本人所在行高亮。
- 趋势图：最近 12 个周期签约额柱状图，悬停显示精确金额（到分）。
- 合同明细：合同编号、企业名、签署完成时间、首年金额、类型；冲回行金额为红色负数。

金额一律以「分」为单位存整数，仅在展示层格式化为千分位字符串（`src/sales/performance/money.ts`）。
页面不做任何求和，卡片、排行榜、趋势与明细全部直接使用接口返回值；聚合只发生在模拟后端的接口桩里。

## 接口对接

唯一对接点在 `src/sales/performance/api/performanceApi.ts` 的 `fetchPerformance(query, signal)`，页面与组件不直接引用 mock。
接口桩按以下契约返回演示数据：

```
GET {VITE_API_BASE}/api/v1/sales/performance?period_type=month|quarter|year&period=2026-12&scope=self|team|club
Response: { periodType, period, periodLabel, scope, viewer, metrics[], leaderboard[], trend[], contracts[] }
```

接入真实服务时只需替换 `fetchPerformance` 的实现（把 `createMockPerformance` 换成真实请求），`types.ts` 中的字段即为前后端约定；其余代码无需改动。顾问视角下页面固定按本人口径请求（`scope=self`）。
接口未就绪时保留接口桩，并保留 180ms 的模拟时延以覆盖加载态。真实模式下取数不做任何前端降级：接口失败即展示错误态并提供重试。

## 测试与取证

```bash
npm run test      # vitest + Testing Library，15 个文件、74 个用例
npm run typecheck # tsc --noEmit
npm run shot      # Playwright 真实浏览器截图，产物写入 evidence/ 与 docs/checks/ac-states.log
```

- 组件测试位于 `src/sales/performance/__tests__/`，覆盖金额格式化、环比、卡片、排行榜、合同明细、周期切换、角色可见性、页面级渲染，以及 http 模式下忽略 URL 身份、CSP 指令集与登录态来源等安全用例。
- 前置条件：`npm ci` 不安装浏览器，执行前必须先运行 `npx playwright install chromium`（或 `npm run browser:install`），否则会因找不到浏览器而失败。
- `npm run shot` 会自行启动开发服务、按 AC 逐条截图并断言页面实测值（口径文字、卡片数量、本人行高亮、冲回金额与颜色、范围切换可见性），同时监听浏览器 page error，出现任何页面运行错误或断言不一致即以非零码退出。
- 证据文件：`evidence/ac1.png`（顾问视角整页）、`evidence/ac2.png`（会所负责人排行榜，本人行高亮）、`evidence/ac3.png`（合同明细，冲回红色负数）、`evidence/supervisor-scope.png`（主管视角整页，含本人 / 团队 / 会所范围切换）、`evidence/trend-tooltip.png`（柱状图悬停提示）、`evidence/ac4-test-output.txt`（顾问视角无范围切换的组件测试日志）、`docs/checks/ac-states.log`（逐条状态表）。
- `npm run checks` 依次执行测试、类型检查、构建与 AC4 定向测试，把真实输出写入 `docs/checks/test-run.log`、`docs/checks/tsc.log`、`docs/checks/build.log`、`evidence/ac4-test-output.txt`，每个文件末尾带 `EXIT_CODE=`；日志中的工程绝对路径已归一为 `.`。

## 目录结构

```
src/sales/performance/
  api/            接口桩与唯一对接点
  chart/          ECharts 按需注册与趋势图 option 构造
  components/     指标卡片、周期工具条、排行榜、趋势图、合同明细、奖牌图标、环比徽标
  __tests__/      组件与页面测试
  constants.ts    口径说明、周期与范围选项、角色权限
  session.ts      数据源判定与演示身份解析（http 模式忽略 URL 身份）
  money.ts        分 → 千分位字符串
  periods.ts      周期计算与标签
  PerformancePage.tsx  页面容器（取数、状态、角色可见性）
scripts/screenshots.mjs  Playwright 取证脚本
scripts/collect-checks.mjs   测试 / 类型 / 构建 / AC4 日志采集脚本
evidence/         截图与测试输出
docs/checks/      机器可读状态日志
```

## 边界说明

- 演示数据由接口桩生成（确定性伪随机），换周期、换范围、换角色都会得到不同但稳定的数值；真实环境应替换为后端数据。
- 权限与可见范围在真实模式下由后端裁定，前端只做展示层的控件可见性（主管与会所负责人可切换范围），不承担鉴权职责。
- 合同明细为接口返回的当期全部合同（演示数据量小，未做分页）；真实环境如分页，卡片与榜单仍取接口统计值。
- 签约合同数按「签约合同」计（冲回不计入）；每位顾问在期内有 1~2 份签约合同，明细金额之和等于其签约额。榜首合同有 20% 金额被冲回，冲回行以负数单列并带「（冲回）」编号后缀。
- 榜单名次与签约额来自接口，前端只排序展示接口给出的顺序。
