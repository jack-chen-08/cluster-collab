# 渠道文案面板（/workbench/ops/channel-copy）

运营辅助工具的前端页面：一次填写活动与卖点，按渠道批量生成草稿，逐渠道显示进度、
检查器问题与字数对比，草稿复核通过后才允许复制使用。

- 技术栈：React 18 + TypeScript 5 + Vite 5 + TDesign React 1.19 + Vitest 2
- 路由：`/workbench/ops/channel-copy`（其余路径重定向到这里）
- 本仓库**只含前端页面与 mock 数据**，不连后端、不读环境变量、不需要密钥。
  页面里所有活动、卖点、草稿正文均为虚构演示内容。

## 一、依赖与运行环境

| 项 | 要求 |
| --- | --- |
| Node.js | 20 或以上（本仓库在 Node 26.13.1 上实测） |
| 包管理器 | npm（仓库带 `package-lock.json`，请用 `npm ci` 复现） |
| 浏览器 | 任意现代浏览器；截图脚本使用 Playwright 自带的 Chromium |
| 后端 / 数据库 / 密钥 | **不需要**。接口全部是 mock，见下文「与 S5-GW 的对接点」 |

```bash
npm ci                # 安装依赖（首次约 2 分钟，214 个包）
npm run typecheck     # tsc --noEmit，预期无输出、退出码 0
npm test              # vitest run，预期 6 个文件 / 54 个用例全部通过
npm run build         # 产出 dist/，预期「built in ~26s」
npm run dev           # 开发服务器，打开 http://localhost:5273/workbench/ops/channel-copy
```

截图（可选，先 `npm run build && npm run preview` 起一个静态服务器）：

```bash
SHOT_BASE_URL=http://localhost:5273 npm run shot   # 产物写到 ../artifacts/
```

> Windows PowerShell 下用 `$env:SHOT_BASE_URL='http://localhost:5273'; npm run shot`；
> 不设这个变量时默认也是这个地址。截图脚本只在本机跑，不向任何外部服务发送数据。

## 二、页面结构

| 区域 | 内容 |
| --- | --- |
| 顶部横幅 | 固定提示「AI 草稿，需主管审批，系统不会自动发布或发送」，`position: sticky`，滚动 500px 后仍在视口内 |
| 输入区 | 内容来源（选择活动 / 手动填写二选一）、活动下拉或主题输入、3 条卖点（各带 `n/50` 计数）、语气单选（正式 / 轻松 / 亲切）、4 个内容渠道复选框 + 站内通知复选框、勾选通知后出现通知类型下拉 |
| 结果区 | 每个渠道一张卡片：正文预览、`标题 18/20` 形式的字数对比、检查器问题列表（error 红 / warn 黄）、改写菜单（更正式 / 更轻松 / 缩短 / 扩写）、去复核、复制正文 |
| 汇总条 | 渠道总数、完成 / 失败计数、已轮询次数与上限、可复制篇数 |

## 三、判定口径（写死在代码里，测试逐条断言）

| 规则 | 落点 |
| --- | --- |
| 渠道与字数上限 | `src/ops/channel-copy/channels.ts` 的 `CHANNELS`：朋友圈 30/300、群发 40/400、小红书 20/1000、短信 15/70、站内通知 30/120 |
| 能否生成 | `can.ts` 的 `canGenerate(form)` / `blockReason(form)`，按「选活动 → 填卖点 → 卖点不超 50 字 → 通知类型已选 → 至少一个渠道」顺序取第一个不满足项 |
| 能否复制 | `can.ts` 的 `canCopy(draft)`，仅 `draft.status === 'effective'` 为真 |
| 字数对比 | `limit.ts` 的 `limitView(text, limit)` 返回 `{len, limit, over}`，`over = len > limit`；`len` 用 `Array.from` 计，emoji 算一个字 |
| 轮询 | `poll.ts` 的 `pollChannels`：每 2000ms 一次、最多 30 次（第 31 次不发请求），全部渠道离开 `pending` 即结束 |
| 部分失败 | 服务端对单个渠道返回 `status: 'failed'` + 中文 `reason`，其余渠道照常 `done`；前端按渠道独立渲染 |

## 四、与 S5-GW（模型网关与 AI 复核队列）的对接点

本单依赖 S5-GW 的父任务轮询接口与复核状态，当前全部走 mock。换成真实接口时只需要改两处：

1. **请求层**：`src/ops/channel-copy/mocks/api.ts` 的 `createTask` / `getTaskSnapshot` / `rewriteDraft` /
   `submitForReview` / `requestCopy` 五个函数，替换为 `fetch` 到网关地址。页面组件只依赖函数签名，不依赖实现。
2. **字段映射**：`ChannelState` 与 `ChannelDraft`（`types.ts`）到网关响应的映射，
   失败原因取网关的 `reason` 字段（中文文案由服务端给，前端原样展示不翻译）。

网关需要提供的能力：

```
POST /gateway/channel-copy/tasks                 -> { task_id, channels: ChannelKey[] }
GET  /gateway/channel-copy/tasks/{id}            -> { task_id, status: running|finished, channels: ChannelState[] }
POST /gateway/channel-copy/drafts/{ch}/rewrite   body { kind: formal|casual|shorter|longer }
POST /gateway/channel-copy/drafts/{ch}/review
```

活动下拉复用平台既有活动接口（当前 mock 两条虚构活动），换成真实接口时替换
`src/ops/channel-copy/mocks/data.ts` 里导出的 `MOCK_ACTIVITIES` 数据源即可。

## 五、测试与证据

| 文件 | 覆盖 |
| --- | --- |
| `src/ops/channel-copy/__tests__/can.test.ts` | 生成门禁（含通知类型）、复制前置条件 |
| `src/ops/channel-copy/__tests__/limit.test.ts` | 字数对比的边界（不足 / 正好 / 超一字 / emoji） |
| `src/ops/channel-copy/__tests__/poll.test.ts` | 2 秒间隔、30 次上限、部分失败继续轮询、增量合并 |
| `src/ops/channel-copy/__tests__/card.test.tsx` | 卡片：失败原因、字数标红、复制禁用、改写菜单、去复核 |
| `src/ops/channel-copy/__tests__/notify.test.tsx` | 勾选通知未选类型时按钮禁用（组件层）、卖点计数联动 |
| `src/ops/channel-copy/__tests__/flow.test.tsx` | 端到端：输入 → 生成中 → 结果、部分失败场景、顶部横幅 |

跑测试的原始输出在 `docs/checks/` 下（`vitest.log`、`tsc.log`、`build.log`、`ui-checks.log`），
截图在 `artifacts/` 下。截图与日志里的数值都是脚本现跑现写的，没有手写数字。

## 六、已知范围与不做的事

- 不实现生成接口与复核队列本身，只消费 S5-GW 的接口（当前 mock）。
- 不实现发布与发送：页面顶部横幅已经写明系统不会自动发布或发送，代码里也没有任何发送能力。
- 第 4 个渠道按**短信**实现（`bodyLimit: 70`）；若改为公众号，只需改 `channels.ts` 里 `sms` 那一条常量，其余逻辑不动。
