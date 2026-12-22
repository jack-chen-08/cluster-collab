# 招商与营收面板（clawhunt-1891-investment-revenue-panel）

会员空间平台管理驾驶舱中的一个面板：指标卡（签约数、签约额、平均签约周期、季度目标完成度进度条）、
招商漏斗六阶段横向条形图（数量 + 转化率）、月度签约额柱状图叠加目标线（同一坐标系）、两个转化率的月度趋势折线。
金额一律以「分」为整数存储，展示时由金额格式化工具转成带千分位、保留两位小数的「元」，**转换全程只用字符串与整数运算**，不经过浮点路径。

> 本仓库全部为虚构演示数据，不含任何真实企业名、真实人名或真实联系方式；接口按工单要求先用 mock。

## 技术栈

- React 18.3.1 + TypeScript 5.9.3 + TDesign React 1.19.0
- Vite 7.3.8（构建）／ Vitest 3.2.7 + @testing-library/react（单元测试）
- Playwright 1.65.1（截图与 DOM 取证）

## 依赖与运行环境

只依赖 Node.js 与本仓库 `package.json` 里的 npm 包，**不需要后端、数据库或任何密钥**：所有数据来自 `src/mocks/dashboard.ts`。

```bash
node --version        # 预期 v20 及以上（本机验证用 v26.13.1）
npm install           # 安装依赖，完成后出现 node_modules
npm run typecheck     # tsc --noEmit，预期无输出、退出码 0
npm test -- --run     # 单元测试，预期 6 个测试文件全部通过
npm run build         # 生产构建，预期生成 dist/
npm run dev           # 启动本机开发服务器（默认 5191 端口），浏览器打开 /dashboard/investment 查看面板
```

## 目录结构

```
src/
  main.tsx / App.tsx               应用入口与路由
  pages/InvestmentPanel.tsx        页面编排（指标卡 → 漏斗 → 月度柱线 → 趋势）
  components/KpiCards.tsx          四张指标卡 + 季度目标完成度进度条
  components/FunnelBars.tsx        六阶段横向条形（数量 + 转化率）
  components/MonthlyRevenue.tsx    柱 + 目标线（共用一个 svg 与一套 y 比例）
  components/TrendLines.tsx        两个转化率月度趋势折线（断点不连线）
  lib/money.ts                     formatCents + groupThousands（纯整数/字符串）
  lib/chartScale.ts                makeLinearScale / makeBandScale
  lib/funnel.ts                    漏斗转化率（含分母 0 / 第一阶段）
  lib/trend.ts                     趋势序列 + 断点切分
  mocks/dashboard.ts               全部虚构数据
  styles/panel.css                 面板样式
tests/                             money / funnel / trend / kpi / monthly / panel 六个测试文件
scripts/                           verify / screenshot / verify-shots / evidence-logs / index-shots
docs/checks/                       机器可读证据日志（11 个 .log）
docs/screenshots/                  6 张截图 + INDEX.md 索引
```

## 金额格式化（本单核心）

`src/lib/money.ts` 的 `formatCents(cents)`：先把整数转成十进制字符串，按「末两位是分、其余是元」切开，
再对元部分每三位插一个分隔符。**不使用任何本地化格式化接口，也不做除法**，因此大额与负数都逐位可复现：

- `123456789` → `1,234,567.89`
- `-123456789` → `-1,234,567.89`
- `Number.MAX_SAFE_INTEGER` → `90,071,992,547,409.91`

`tests/money.spec.ts` 另有三条反向断言：源码文本不含 `toFixed`、不含 `toLocaleString`、不含 `/ 100` 形式的浮点除法。

## 月度柱与目标线同一坐标系

`MonthlyRevenue.tsx` 里 `const y = makeLinearScale(Math.max(maxMonth, target), H)`，
柱矩形顶边 `y(monthAmount)` 与目标线两端 `y(targetAmount)` 都由这**同一个** `y` 函数算出，且同在一個 `<svg>` 内。
`tests/monthly.spec.tsx` 断言：每根柱的 `y` 等于 `y(月金额)`（容差 0.5px）、目标线两端 `y` 相等且等于 `y(目标额)`、目标线只有一条且与柱的最近公共祖先就是那个 svg。

## 单元测试

```bash
npm test -- --run
```

预期：6 个测试文件、60 条用例全部通过（money 20、funnel 8、trend 9、kpi 8、monthly 7、panel 8）。

## 截图与证据复现

```bash
npm run build
npm run preview          # 另开一个终端，本机预览服务器（默认 4191 端口）
npm run shots            # 生成 docs/screenshots/ 下 6 张 PNG 与 shots/dom-evidence.json
npm run verify:shots     # 复核截图与画面数值，末行 VERIFY_SHOTS=PASS
npm run evidence         # 由 DOM 证据生成 docs/checks/ac1-money.log / ac1-funnel.log / ac3-axis.log / trend.log
npm run evidence:ac2     # 生成 docs/checks/ac2-money-tests.log（money 用例逐条 pass 行 + 汇总）
npm run index:shots      # 生成 docs/screenshots/INDEX.md 并跑两条索引校验，末行 SHOTS_INDEX=PASS
```

一条命令跑完类型检查、单元测试、构建并落日志：`npm run verify`（末行 `VERIFY=PASS`）。

## 接口对接点

面板数据全部来自 `src/mocks/dashboard.ts`；对接工作台数据服务（S2-WB）时，把该文件的导出换成请求即可，组件层无需改动。
