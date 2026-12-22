# 工作台外壳 · 自建前端错误上报与页面埋点

一个 React + TypeScript + TDesign 的工作台演示壳，演示如何在**不接任何第三方监控/统计 SDK** 的前提下，
自建前端错误上报、页面埋点与 Core Web Vitals 采集。所有上报只发往项目自有的 `/api/telemetry/batch`。

## 能力概览

| 能力 | 实现位置 | 说明 |
| --- | --- | --- |
| 全局错误捕获 | `src/telemetry/index.ts` | `window.error`、`unhandledrejection`、React 错误边界三路统一进 `reportError` |
| 错误去重限流 | `src/telemetry/errors.ts` | message + 栈顶帧生成指纹，同一指纹每分钟最多上报 5 次 |
| 隐私过滤 | `src/telemetry/privacy.ts`、`src/telemetry/privacy-blacklist.ts` | 敏感键整字段丢弃；手机号/邮箱/身份证号值掩码 |
| 事件白名单 | `src/telemetry/events.whitelist.json`、`src/telemetry/whitelist.ts` | 未登记事件在开发模式直接抛错 |
| 批量队列 | `src/telemetry/queue.ts` | 内存队列，每 10 秒或满 20 条 POST 一次；页面隐藏/关闭改用 `sendBeacon` |
| 路由埋点 | `src/telemetry/routing.ts`、`src/telemetry/react.tsx` | 切换路由自动 `page_view`，并补记上一页 `route_dwell` 停留时长 |
| 性能指标 | `src/telemetry/performance.ts` | 本地打包的 `web-vitals` 采集 LCP / INP / CLS |
| 请求关联 | `src/telemetry/request-id.ts` | 记录当前请求 ID，错误事件携带 `requestId` |
| 隐藏 source map | `vite.config.ts`、`scripts/check-dist.mjs` | 构建产出 hidden map，但只落在 `dist-internal/`，不随静态资源发布 |

## 目录结构

```text
src/
  App.tsx                       工作台外壳（TDesign 组件、演示动作、上报观察页）
  main.tsx                      启动入口：先 initTelemetry 再渲染
  styles.css                    布局与演示样式
  telemetry/
    index.ts                    createTelemetry / initTelemetry 组装入口
    types.ts                    事件、批量、传输层、句柄类型
    config.ts                   默认配置与运行时配置读取
    events.whitelist.json       事件白名单（唯一登记来源）
    whitelist.ts                白名单校验（开发模式抛错）
    errors.ts                   错误指纹与限流、错误事件组装
    privacy.ts                  PII 掩码与 props 递归过滤
    privacy-blacklist.ts        敏感键名黑名单
    queue.ts                    内存批量队列与 sendBeacon
    transport.ts                fetch / sendBeacon 传输层
    routing.ts                  路由归一化与停留时长
    react.tsx                   RouteTelemetry 路由组件
    ErrorBoundary.tsx           TelemetryErrorBoundary 错误边界
    performance.ts              Core Web Vitals 采集
    request-id.ts               请求 ID 关联
    registry.ts                 全局实例注册表
    version.ts                  构建期版本号
    text.ts                     UTF-8 安全截断
tests/                          Vitest 测试（jsdom）
scripts/check-dist.mjs          构建产物检查脚本
```

## 快速开始

要求 Node.js 20 及以上（开发使用 Node.js 22）。

```bash
npm install        # 安装依赖
npm run dev        # 本地开发（Vite）
npm run typecheck  # TypeScript 严格模式检查
npm test           # Vitest 全量测试
npm run build      # 生产构建（hidden source map）
npm run check:dist # 检查产物没有 .map、没有第三方监控域名
npm run verify     # 依次执行上面四项检查
```

## 事件登记流程

1. 在 `src/telemetry/events.whitelist.json` 的 `events` 中新增一条，键是事件名，值包含 `owner` 与 `description`：

   ```json
   {
     "events": {
       "workbench_ready": { "owner": "workbench-web", "description": "工作台首屏就绪" }
     }
   }
   ```

2. 在业务代码里调用 `telemetry.track("workbench_ready", { step: "first-paint" })`。
3. 开发模式下调用未登记事件会抛出带文件路径的错误，提示先补登记；生产模式只记录一次丢弃计数，不影响页面。
4. 事件名建议使用 `小写 + 下划线`，与已有前缀保持一致（`page_view`、`route_dwell`、`perf_*`）。

白名单在构建时被 `src/telemetry/config.ts` 读取，测试 `tests/whitelist.test.ts` 会校验文件与运行时列表一致。

## 上报数据格式

队列把事件按批发送到 `POST /api/telemetry/batch`（`Content-Type: application/json`）。页面隐藏或关闭时，
同样格式的 JSON 通过 `navigator.sendBeacon` 发送。

```json
{
  "app": "workbench",
  "version": "1.0.0",
  "sessionId": "s_m5x9k2_a1b2c3",
  "sentAt": 1760000000000,
  "events": [
    {
      "type": "page_view",
      "name": "page_view",
      "ts": 1760000000000,
      "route": "/reports",
      "version": "1.0.0",
      "props": { "path": "/reports" }
    },
    {
      "type": "error",
      "name": "error",
      "ts": 1760000000000,
      "route": "/reports",
      "version": "1.0.0",
      "props": {},
      "message": "演示错误：指标渲染失败 (demo)",
      "stack": "Error: 演示错误：指标渲染失败 (demo)\n    at DemoCard (src/demo/DemoCard.tsx:12:3)",
      "stackTruncated": false,
      "userAgent": "Mozilla/5.0 ...",
      "sessionId": "s_m5x9k2_a1b2c3",
      "requestId": "req_demo_3312",
      "source": "window.onerror"
    }
  ]
}
```

字段说明：

- `type`：`event` / `page_view` / `route_dwell` / `perf` / `error`。
- `route`：只保留路径，查询串和 hash 在归一化时去掉。
- `stack`：UTF-8 字节截断到 4096 以内，截断时 `stackTruncated` 为 `true`。
- `source`：`window.onerror`、`unhandledrejection`、`error-boundary`、`manual` 之一。
- `requestId`：当前页面最近一次接口请求的关联 ID，未设置时为 `null`。

## 隐私规则

上报前统一走 `sanitizeProps`：

1. 键名命中黑名单直接丢弃（含嵌套层）：`phone`、`mobile`、`tel`、`email`、`mail`、`id_card`、`idcard`、
   `name`、`password`、`token`、`secret`、`address`、`wechat`、`qq` 等；驼峰、下划线、紧凑写法都能命中。
2. 字符串值中的手机号掩码为 `138****1234`，邮箱掩码为 `d***@example.com`，18 位身份证号保留前 4 后 4。
3. 过滤结果是深拷贝：不修改业务对象；循环引用记为 `[circular]`，超深结构记为 `[max-depth]`，数组最多保留 50 项。

## 错误指纹与限流

指纹 = `message`（压缩空白、截断 200 字符）+ 栈顶帧（去掉行列号与构建 hash）的 FNV-1a 哈希。
同一指纹按分钟分桶计数，每分钟最多上报 5 次，超出的次数只累加 `suppressedErrors`，不排队、不发送。
栈顶帧不同（不同文件/函数）视为不同错误，各自独立计数。

## 路由与性能

- `RouteTelemetry` 放在 Router 内部：首屏记录一次 `page_view`；路由变化时先记上一页 `route_dwell`（含 `durationMs`），
  再记新页 `page_view`；页面隐藏时补记最后一段停留时长。
- `performance.ts` 使用本地依赖 `web-vitals` 的 `onLCP`、`onINP`、`onCLS`，转为 `perf_lcp`、`perf_inp`、`perf_cls`，
  数值保留三位小数，CLS 单位是 `score`，其余是 `ms`。全程不加载第三方脚本。

## 采集开关

页面通过 `window.__TELEMETRY_CONFIG__` 注入运行时配置：

```html
<script>
  window.__TELEMETRY_CONFIG__ = { telemetryEnabled: false, endpoint: "/api/telemetry/batch", app: "workbench" };
</script>
```

`telemetryEnabled: false` 时 `createTelemetry` 直接返回 noop 句柄：不注册任何事件监听、不启动定时器、
不创建传输层，因此不会产生任何上报请求。演示壳把开关状态存到 `sessionStorage`，刷新后生效。

## 构建与 source map

- `vite.config.ts` 使用 `build.sourcemap: "hidden"`：产物 JS 末尾没有 `sourceMappingURL` 注释。
- 构建结束插件把 `dist/assets/*.map` 移动到 `dist-internal/sourcemaps/`，并生成 `dist-internal/sourcemap-manifest.json`。
- `dist/` 是可以直接发布的静态目录；`dist-internal/` 只留在构建环境或内部制品库，用于把错误栈还原到源码。
- `npm run check:dist` 会断言：`dist/` 内 `.map` 数量为 0、没有 `sourceMappingURL`、没有第三方监控域名，
  且 `dist-internal/` 内确实保留了 map 与清单。

## 测试与验收

`npm test` 共 10 个测试文件、37 个用例，覆盖：

| 测试文件 | 覆盖内容 |
| --- | --- |
| `tests/privacy.test.ts` | 敏感键丢弃、邮箱/手机号掩码、深拷贝、循环引用、截断 |
| `tests/whitelist.test.ts` | 白名单文件一致性、开发模式抛错、生产模式丢弃 |
| `tests/error-reporter.test.ts` | 1 分钟 10 次只报 5 次（假定时器）、跨分钟恢复、字段完整性、4 KB 截断、全局监听 |
| `tests/queue.test.ts` | 满 20 条立即发送、10 秒定时、上限丢弃、失败重入队、beacon 发送、分片 |
| `tests/transport.test.ts` | fetch POST 参数、非 2xx/网络异常降级、sendBeacon Blob |
| `tests/disabled.test.ts` | `telemetryEnabled: false` 时零请求 |
| `tests/routing.test.ts` | 路由归一化、停留时长、同路径忽略 |
| `tests/performance.test.ts` | LCP/INP/CLS 事件映射与单位 |
| `tests/error-boundary.test.tsx` | 渲染期错误上报 message/stack/componentStack、fallback 重置 |
| `tests/route-telemetry.test.tsx` | 路由切换自动 `page_view` 与 `route_dwell` |

## 安全与合规

- 不引入 Sentry、Google Analytics、Hotjar 等任何第三方监控/统计 SDK；依赖里只有 UI 与性能采集的本地包。
- 不写入任何密钥、令牌或真实用户数据；演示数据均为虚构值。
- 上报地址是可配置的相对路径，默认同源 `/api/telemetry/batch`，由自有后端接收。

