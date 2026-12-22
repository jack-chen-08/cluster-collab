# 会员空间平台 · 工作台:情报逐条核对界面(订单 2239)

React 18 + TypeScript + TDesign + Vite 实现的页面 `/workbench/intel/items/{id}/review`(路径与 id 由宿主路由决定,本仓独立运行时固定渲染这一份 mock 情报;演示可访问 `/`)；`?force=<高亮项 id>` 会预先把焦点定位到该项,仅用于录屏与截图:左栏加工结果逐项核对,右栏原文按句显示,两侧用同色编号对应;全部核对完成前「提交审批」不可用。

## 目录

| 路径 | 内容 |
| --- | --- |
| `src/ReviewPage.tsx` | 页面主体:顶部进度/领取锁/提交按钮,左栏加工结果与核对项,右栏原文与附件 |
| `src/lib/review.ts` | 判据核心:编号分配、进度计数、提交门禁、剔除原因校验、金额分转元 |
| `src/mock/intelItem.ts` | 虚构政策文章、12 个高亮项、5 个匹配会员(全部自拟,无真实机构) |
| `src/styles.css` | 颜色编号 `.mk-c0..c5` 与 `PALETTE_HEX` 一一对应 |
| `tests/` | Vitest 单测与渲染用例(共 32 条) |
| `tools/playwright-record.mjs` | Playwright 录屏 + 截图 + 生成 `docs/checks/ac-states.log` |
| `docs/checks/` | 原始运行日志、截图、webm 录屏、`ac-states.log` |

## 运行

```
npm ci                # 或 npm install(依赖均为公开 npm 包)
npm run dev           # 开发服务:端口 5239(vite.config.ts 中 server.port)
npm run preview       # 预览已构建产物:端口 4239
```

`npm run e2e`(即 `node tools/playwright-record.mjs`)会自行以 `vite preview --host 127.0.0.1 --port 4239` 拉起服务,无需手工起服务;首次使用 Playwright 需要 `npx playwright install chromium`。

## 测试

```
npm run typecheck     # tsc --noEmit,期望 EXIT 0
npm run test          # vitest run,期望 4 个文件 32 条用例全绿
npm run build         # vite build,期望 EXIT 0,产物在 dist/
npm run e2e           # 录屏 + 截图 + ac-states.log,最后一行应为 ALL_ASSERTIONS_PASS
```

## 判据(关键规则)

1. **编号**:只给「能在原文找到出处」的高亮项编号,按出现顺序 1,2,3,4,5,6,1,2…(`assignCodes`)。左栏角标与右栏命中句子用同一编号、同一颜色;原文缺失的项不编号,显示红色「原文未找到」。
2. **核对进度**:`done = 已完成项数`,`total = 高亮项总数`;其中 `isItemChecked` 只在「正确」或「已修正且修正说明非空」时为真,「有误」与未勾选都算未完成。
3. **提交门禁**:`canSubmit` = 每一项都 `isItemChecked`,并且至少有一个核对项;进度计数与门禁同源,不存在「进度满了但按钮灰着」或反过来的情况。
4. **剔除会员**:`validateRemovalReason` 去掉首尾空白后至少 2 个字,否则弹窗内报错且不写入。
5. **金额**:一律以「分」存整数(`formatCents` 断言入参为整数),展示时除以 100 保留两位小数。

## 与后端/其他工单的对接点

本单按需求只用 mock:数据来自 `src/mock/intelItem.ts`,`IntelItem` 即接口契约(字段:title、issuer、publishDate、sourceUrl、summarySegments、conditionSegments、audience、tags[].needsHuman、deadline、highlights[]、members[]、doc、attachments)。接入真实接口时替换该模块的导出即可,页面与判据不改。领取锁剩余秒数(`lockSecondsLeft`)应由服务端下发,客户端只做展示倒计时,到期显示「领取锁已过期」;本单不做续锁请求。核对结果与剔除原因目前只保存在组件状态里,提交时未调用任何后端接口(需求要求先用 mock)。

## 证据

- `docs/checks/vitest.log`、`docs/checks/tsc.log`、`docs/checks/build.log`、`docs/checks/e2e-record.log`:原始命令输出与退出码(日志末行即对应命令的退出码)。
- `docs/checks/screenshots/*.png`:各状态截图。
- `docs/checks/video/ac1-date-click.webm`:AC1 的真实录屏(Playwright `recordVideo`)。
- `docs/checks/ac-states.log`:五列机器可读证据(AC编号|状态项|期望值|实测值|证据文件)。

## 保密

全部数据为虚构;无客户名称、无真实个人信息;页面不引入任何第三方 SDK、不发起任何外部请求,原文链接指向保留顶级域 `example.invalid` 下的虚构地址(仅演示 `target="_blank"`,不会被解析)。
