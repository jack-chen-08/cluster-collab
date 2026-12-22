# clawhunt-2382-simulator — 工作台提成试算器页 /commission/simulator

ClawHunt 订单 2382 交付：会员空间平台「提成规则表」模块的试算器页面。
React 18 + TypeScript（strict）+ TDesign + Vite，接口全部走内存 mock，不发起任何网络请求。

## 功能

- 左侧 11 项参数：签约日期、交易类型、会员等级、空间类型、租期月数、线索来源、折扣率%、
  本笔回款金额、其中不计提金额、当月此前累计回款、合同已计提合计、协助人数 0–2；
  规则编辑者额外可见「试算草稿版本」下拉（业务员视图不渲染该控件）。
- 右侧结果：命中版本与规则行、每人金额卡片、逐步计算过程（每步一行公式）、
  跨档时用分段条形图展示每段金额与费率。
- 「复制计算过程」把与页面逐行一致的纯文本写入剪贴板。
- 「保存为样例」只写 localStorage（最多 20 条，第 21 条挤掉最早一条），不上传服务器。
- 参数变化后 500 ms 防抖自动试算（含首屏）。

## 运行与测试

环境：Node.js 20+（实测 Node 26.13.1、npm 11.20.0）、Windows/pwsh 或任意 POSIX shell。

```bash
npm install                 # 安装依赖
npm run typecheck           # tsc --noEmit，期望退出码 0，无输出
npm test                    # vitest run，期望 26 passed / 5 files
npm run build               # 类型检查 + vite build，期望 dist/ 产物且退出码 0
npx vite preview --port 5273 --strictPort   # 另一个终端，静态服务 dist/
npm run e2e                 # Playwright：截三张图并写 docs/checks/ac-states.log
```

`npm run e2e` 读取环境变量 `BASE_URL`（默认地址即 `npx vite preview` 给出的预览地址，端口 5273），需要本机已装 Playwright 的 chromium。

## 目录

| 路径 | 说明 |
| --- | --- |
| `src/pages/CommissionSimulator.tsx` | 页面：参数状态、500 ms 防抖试算、复制、保存样例 |
| `src/pages/SimulatorRoute.tsx` | `/commission/simulator` 路由入口，装配身份（IAM 对接点） |
| `src/components/ParamForm.tsx` | 左侧 11 项参数表单 + 草稿版本选择 |
| `src/components/SegmentBar.tsx` | 跨档分段条形图（每段带 data-amount-fen / data-rate-bp） |
| `src/components/StepList.tsx` | 逐步计算过程，一行一步 |
| `src/components/ShareCards.tsx` | 每人金额卡片 |
| `src/lib/calc.ts` | 纯函数计算引擎（分、基点、分段、分人） |
| `src/lib/rules.ts` | mock 规则表（版本、分档、费率） |
| `src/lib/mockApi.ts` | mock 接口层：规则命中 + 调用计数 |
| `src/lib/clipboard.ts` | 复制文本的唯一来源 + 剪贴板写入 |
| `src/lib/storage.ts` | 「保存为样例」本地存储（上限 20） |
| `src/hooks/useDebouncedEffect.ts` | 尾部防抖 hook |
| `e2e`, `scripts/e2e.mjs` | Playwright 证据脚本 |
| `docs/checks/` | 真实运行日志、截图、ac-states.log |

## 计算规则（mock 口径）

金额一律以「分」为整数存储与计算（1 元 = 100 分），比率一律用基点（1 基点 = 1/10000），
唯一的取整是每段末尾的 `Math.floor(金额 × 基点 / 10000)`。

1. 可计提基数 = 本笔回款 − 其中不计提金额。
2. 按租期选阶梯档：第 1 档 1–12 个月（档内折扣上限 5%、超档系数 7500/10000）、第 2 档 13–23 个月（8%、6000/10000）、第 3 档 24–36 个月（12%、5000/10000）。
3. 超档费率由档内费率推导，不是另写一个绝对值：`超档费率 = floor(档内费率 × 该档超档系数 / 10000)`。默认样例第 1 档、银卡 550 基点 → `550 × 7500 ÷ 10000 = 412 基点`。
4. 折扣率超过该档上限即跨档：基数里被折扣让掉的前 5% 那部分按档内费率、其余部分按超档费率。
   默认样例（银卡、6 个月、折扣 7%、回款 200000 分）→ 档内 10000 分 × 550 基点 = 550 分，超档 190000 分 × 412 基点 = 7828 分，合计 8378 分（加权 419 基点）。
5. 分段计提后按月计提上限 500000 分封顶，超出部分记入 capCutFen。
6. 应付金额按「本人 + 协助人」用最大余数法均分，每份都是整数分且合计等于应付金额。

## 配置与密钥

- 配置只从环境变量读取（Vite 只暴露 `VITE_` 前缀）：见 `.env.example` 的 `VITE_API_MODE`、`VITE_API_BASE`、`VITE_IAM_PROBE_PATH`。
- 仓库不含 `.env`（`.gitignore` 已忽略）。
- 本单前端不持有任何密钥；localStorage 只存「保存为样例」的业务数据，不是密钥，也不含任何凭据。

## 对接点

| 依赖工单 | 现状 | 替换位置 |
| --- | --- | --- |
| S2-IAM 身份与角色 | `src/lib/session.ts` 用 URL 参数 `?role=rule-editor` 模拟角色 | 改为从工作台 shell 注入的会话上下文读取 `canPreviewDraft` |
| S2-WB 工作台前端框架 | 独立 Vite 应用 + react-router | 挂到框架的路由表 `/commission/simulator` |
| S3-COMM 提成规则接口 | `src/lib/mockApi.ts` 内存 mock | 保持 `selectRule()` 签名，换成 fetch |

## 测试与证据

| 文件 | 内容 |
| --- | --- |
| `docs/checks/vitest.log` | 单元测试原始输出（26 passed） |
| `docs/checks/typecheck.log`、`build.log` | 类型检查与构建原始输出 |
| `docs/checks/e2e.log` | Playwright 运行原始输出（含退出码） |
| `docs/checks/ac-states.log` | 五列 AC 状态表 + 三张截图字节数 |
| `docs/checks/ac2-clipboard.txt` | 实测剪贴板全文 |
| `docs/checks/screenshots/*.png` | AC1 跨档条形图、AC2 复制后状态、AC3 业务员视图 |

## 已知边界

- 规则表与身份均为 mock；草稿版本没有任何权限接口做二次校验，权限判断只在 mock 层与页面渲染层。
- 未做 i18n、暗色主题与移动端适配（工作台为桌面场景）。
- 所有数据为虚构测试数据，不含任何真实企业或个人信​息。
