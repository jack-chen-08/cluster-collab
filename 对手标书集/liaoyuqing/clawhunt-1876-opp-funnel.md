# 商机漏斗面板（S3-DASH-012）

会员空间平台工作台的商机漏斗面板：北极星指标卡（有效连接数 + 12 周迷你趋势 + 环比）、五阶段横向漏斗条形图（每段标数量与到下一段的转化率）、各阶段平均停留时长条形图（超 SLA 既换色又写「超出时限」）、三档拆分维度切换（员工 / 需求类型 / 来源）、未成交原因条形图，以及点击漏斗任一段跳转商机看板对应列。

面板路由：`/workbench/dashboard/opp-funnel`；跳转落点：`/opps/board?stage=<阶段键>&dimension=<维度键>`。

全部数据为虚构的演示数据，不含任何真实企业或个人信息。接口按工单要求先用 mock，替换 `src/mocks/funnel.ts` 即可接工作台数据服务，组件层不需要改。

## 一、依赖与环境

| 项 | 版本 / 说明 |
| --- | --- |
| Node | 22 及以上（本机实测 Node 26.13.1） |
| React | 18.3.1 |
| react-router-dom | 7.18.7 |
| tdesign-react | 1.19.0（只用 RadioGroup 一种控件，样式随包内 CSS 一并打包） |
| Vite | 7.3.8（构建） |
| TypeScript | 5.9.3（严格模式，`strict` / `noUnusedLocals` 全开） |
| Vitest | 3.2.7 + jsdom 26.1.0 + Testing Library 16.3.3（单元与组件测试） |
| Playwright | 1.65.1（截图与 DOM 取证的 Chromium） |

**不需要**：后端服务、数据库、缓存、任何账号或密钥。面板只读本地 mock 模块，`npm install` 之后即可独立运行。

图表全部用纯 div + CSS 宽度百分比与 inline SVG 折线绘制，**没有引入 echarts / recharts / d3 等图表库**，因此不产生额外的第三方运行时依赖。

### 安装与运行

```bash
npm install          # 安装依赖，预计 ~55 s，末尾出现 added 196 packages
npm run dev          # 开发服务器，端口 5196
```

开发服务器起在 5196 端口，打开根路径会自动重定向到面板路由 `/workbench/dashboard/opp-funnel`。

预览构建产物：

```bash
npm run build        # 生产构建，产物在 dist/
npm run preview      # 预览服务器，端口 4196
```

## 二、目录结构

```
src/
  main.tsx                        入口，挂载路由与全局样式
  App.tsx                         路由表：面板路由 + 商机看板落点
  pages/OppFunnelPanel.tsx        面板主页面（维度状态、跳转、卡片编排）
  components/
    NorthStarCard.tsx             北极星指标卡：大数字 + 环比 + 迷你趋势
    Sparkline.tsx                 12 周 inline SVG 折线（12 个点，端点加粗）
    FunnelBars.tsx                五阶段横向漏斗，每段可点击
    StageDurationBars.tsx         平均停留时长条形图，超 SLA 换色 + 文字标注
    LostReasonBars.tsx            未成交原因条形图（降序 + 条长归一 + 空态）
    DimensionSwitch.tsx           员工 / 需求类型 / 来源三档切换
    TopicCard.tsx                 卡片外壳
  utils/funnel.ts                 阶段枚举、转化率、百分比、SLA 判定、URL 构造
  mocks/funnel.ts                 三份维度数据集 + 12 周趋势 + SLA 配置
  types/funnel.ts                 数据类型
  styles/opp-funnel.css           面板样式
tests/                            4 个测试文件，86 条用例
scripts/                          截图、自检、日志与流水线脚本
docs/screenshots/                 6 张真跑的截图
docs/checks/                      机器可读的验收日志与流水线输出
```

## 三、阶段枚举与看板列的映射

漏斗五段与商机看板的五列使用同一套键，点击时通过 `stage` 查询参数传给看板：

| 顺序 | 阶段键 | 中文名 | 看板列 |
| --- | --- | --- | --- |
| 1 | `lead` | 线索 | 线索列 |
| 2 | `qualified` | 需求确认 | 需求确认列 |
| 3 | `proposal` | 方案沟通 | 方案沟通列 |
| 4 | `negotiation` | 商务谈判 | 商务谈判列 |
| 5 | `won` | 成交 | 成交列 |

跳转地址形如 `/opps/board?stage=proposal&dimension=staff`。阶段键是枚举字面量而不是数组下标，因此调整展示顺序不会让跳转错列。

## 四、mock 数据与手算口径

三个拆分维度的五段商机数（相邻两段之比即转化率）：

| 维度 | 线索 | 需求确认 | 方案沟通 | 商务谈判 | 成交 |
| --- | --- | --- | --- | --- | --- |
| 员工 | 120 | 75 | 48 | 21 | 12 |
| 需求类型 | 96 | 54 | 31 | 14 | 9 |
| 来源 | 143 | 88 | 52 | 26 | 15 |

员工维度的四段转化率：120→75 = **62.5%**、75→48 = **64.0%**、48→21 = **43.8%**、21→12 = **57.1%**。

SLA 配置（小时）：线索 4、需求确认 24、方案沟通 48、商务谈判 72、成交 12。判定口径为**严格大于**才算超时，恰好等于 SLA 算未超时。

员工维度实测停留时长：线索 3.2h（未超）、需求确认 26.4h（超 24h）、方案沟通 61.2h（超 48h）、商务谈判 68.5h（未超 72h）、成交 9.4h（未超）。

北极星：有效连接数 **2,847**，上期 2,533，环比 **+12.4%**，趋势 12 个点，末点等于当前值。

## 五、逐条运行与测试命令

| 命令 | 作用 | 预期输出 |
| --- | --- | --- |
| `npm run typecheck` | TypeScript 严格模式类型检查 | 无输出，退出码 0 |
| `npm test` | Vitest 监听模式 | 交互式 |
| `npm run test:run` | Vitest 单次运行 | `Test Files 4 passed (4)` / `Tests 86 passed (86)` |
| `npm run build` | Vite 生产构建 | `✓ built in ~23s`，dist 下生成 index.html 与 assets |
| `npm run verify` | 串跑类型检查 → 测试 → 构建，逐步落日志到 `docs/checks/` | 末行 `VERIFY=PASS` |
| `npm run shots` | Playwright 真跑真截 6 张图，并把同刻 DOM 证据写成 `shots/dom-evidence.json` | 6 行 `SHOT ...`，末行 `WROTE ...` |
| `npm run verify:shots` | 复核截图魔数、字节数、控制台错误、三张维度截图数字互不相同、超 SLA 双通道、五段跳转参数 | 末行 `VERIFY_SHOTS=PASS` |
| `npm run evidence` | 由 DOM 证据生成 `docs/checks/ac1-dimensions.log`、`ac2-sla.log`、`ac3-nav.log` | `WROTE ac1-dimensions.log / ac2-sla.log / ac3-nav.log` |
| `npm run evidence:shots` | 依次跑截图 → 复核 → 生成日志，三步输出落 `docs/checks/04..06` | 三步 `EXIT=0` |

截图与自检需要先有一个在跑的预览服务：`npm run build && npm run preview`。

## 六、验收标准对应的证据

| AC | 证据 |
| --- | --- |
| 1. 三种拆分维度各有截图 | `docs/screenshots/ac1-by-staff.png`、`ac1-by-demand-type.png`、`ac1-by-source.png`；三张图的第一段数量分别为 120 / 96 / 143，第一段转化率分别为 62.5% / 56.3% / 61.5%，数字互不相同；机器可读记录见 `docs/checks/ac1-dimensions.log` |
| 2. 超出 SLA 的阶段既换色又有文字标注 | `docs/screenshots/ac2-sla-over.png`：需求确认与方案沟通两条为红条（`rgb(213, 73, 65)`）且右侧带红底白字「超出时限」；线索、商务谈判、成交为蓝条（`rgb(0, 82, 217)`）且无该标签；逐段实测见 `docs/checks/ac2-sla.log` |
| 3. 点击漏斗段跳转的 URL 带正确的阶段参数 | `tests/funnel.spec.ts` 对五个阶段逐值断言 `buildBoardUrl`；`tests/panel.spec.tsx` 逐段点击断言地址栏；真实浏览器逐段点击记录见 `docs/checks/ac3-nav.log` 与 `docs/screenshots/ac3-board-arrival.png` |

测试输出的原始文本在 `docs/checks/02-tests.log`，构建输出在 `docs/checks/03-build.log`。

## 七、对接点（后续替换 mock）

- 数据入口只有一个：`src/mocks/funnel.ts` 的 `getDataset(dimension)` 与 `NORTH_STAR`。接真实接口时把这两个导出换成请求即可，`FunnelBars` / `StageDurationBars` / `LostReasonBars` 的 props 形状不变。
- SLA 规则集中在 `src/mocks/funnel.ts` 的 `SLA_HOURS`，判定函数在 `src/utils/funnel.ts` 的 `isOverdue`，文案常量 `OVERDUE_LABEL` 与配色 `BAR_COLOR_NORMAL` / `BAR_COLOR_OVERDUE` 也都在该文件里，改规则不需要动组件。
- 商机看板页属另一工单，本仓库只在 `src/App.tsx` 放了承接 `stage` 参数的落点页，用于验证跳转链路；接入真实看板时替换该路由的 element。
- 工作台外壳（S2-WB）接入时，把 `AppRoutes` 里的面板路由挂到外壳的二级路由下即可，面板本身不依赖具体外壳。
