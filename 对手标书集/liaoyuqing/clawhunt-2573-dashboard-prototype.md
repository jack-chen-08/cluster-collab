# 会员空间平台 · 管理驾驶舱总览原型

纯静态、零依赖、零构建的驾驶舱总览页原型，对应需求单 S1-PROTO-037。打开即用，不发起任何外部网络请求。

## 快速开始

1. 直接用浏览器打开仓库根目录的 `index.html`，会自动跳到 `/dashboard`。
2. 或直接打开 `dashboard/index.html`；下钻页在 `dashboard/drill/index.html`。
3. 无需安装依赖、无需打包。若用静态服务器，把仓库根目录设为站点根即可。

## 页面清单

| 路径 | 说明 |
|------|------|
| `index.html` | 入口，跳转到驾驶舱 |
| `dashboard/index.html` | 驾驶舱总览（8 卡 + 2 图 + 4 类预警） |
| `dashboard/styles.css` | 全部样式，含 1180px / 820px 两档响应式 |
| `dashboard/app.js` | 虚构数据、指标计算、手写 SVG 图表、状态机、自检采集 |
| `dashboard/drill/index.html` | 4 类预警共用的下钻列表页 |
| `dashboard/drill/drill.js` | 列表页数据与列定义 |
| `docs/metric-definitions.md` | 8 个指标的计算口径 |
| `docs/interaction.md` | 交互说明、URL 参数、状态机 |
| `docs/checks/` | 实测日志、测量 JSON、8 张真实 PNG 截图 |
| `scripts/check.mjs` | 布局与 AC 断言（无头浏览器驱动） |
| `scripts/capture.mjs` | 按画板尺寸截图并校验 PNG |
| `scripts/lib/cdp.mjs` | 最小调试协议客户端，不监听任何网络端口 |

## 两种画板

- 1920 × 1080：4 列指标卡，图表与预警完整落在首屏，无纵向滚动。
- 1440 宽：同一套 DOM 由 CSS 断点收敛栅格与间距，仍保持 4 列指标卡、首屏完整。

## 验证

```bash
node scripts/check.mjs      # 58 项断言，涵盖 AC1–AC4、8 卡、双图、4 预警、状态页、无外链
node scripts/capture.mjs    # 生成 8 张 PNG 并校验魔数与像素尺寸
```

两个脚本都需要本机安装 Chromium 内核浏览器（Edge 或 Chrome）。默认自动探测常见安装路径，也可用环境变量 `BROWSER_BIN` 指定可执行文件。脚本通过调试管道驱动浏览器，不监听端口、不依赖第三方包。

## 数据说明

所有站点、企业、金额、人数均为虚构演示数据；页面页脚与下钻页均有声明。接入真实系统时，替换 `dashboard/app.js` 顶部 `BASE`、`SERIES`、`DELTA`、`WARN_COUNT` 即可，渲染与交互不变。

## 状态复现

- 单卡暂无数据：`dashboard/index.html?missing=sop`
- 站点负责人视角：`dashboard/index.html?role=site`
- 空态：`dashboard/index.html?state=empty`
- 报错与重试：`dashboard/index.html?state=error`
- 加载骨架：`dashboard/index.html?state=loading`
- 下钻列表：`dashboard/drill/index.html?type=expiring&role=gm&site=ALL&n=9`

## 约束

- 不引用 CDN、字体服务、埋点或任何外部资源。
- 图表为运行时手写 SVG，不引入图表库。
- 无构建步骤，源码即产物。