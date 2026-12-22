# 情报条目工作台（/workbench/intel/items）

会员空间平台 · Stage v AI 辅助工具 · 情报简报模块的前端页面。React 18 + TypeScript + TDesign React，
数据来自仓库内的虚构 mock，接口层已抽出可替换的 mock 服务。

## 这个页面做什么

- **7 个状态分栏**：待核对、待审批、已通过、已发布、已过期、加工失败、已丢弃，每栏显示数量。
  分栏数字与列表行数来自**同一个数组**（`mock/items.json`），不存在两处口径。
- **列表列**：标题（含摘要）、发布机构、发布日期、政策类型、截止日期（倒计时，≤ 7 天标橙）、
  匹配会员数（千分位）、高相关标记、当前核对人、状态、操作。
- **筛选**：来源、政策类型、行业、地区层级、发布日期区间、仅看高相关、关键词（检索标题与摘要）；
  全部分页 20 条。所有筛选条件写入 URL 查询参数，刷新/复制链接后保持。
- **领取锁**：条目带 `claimedBy`。已被他人领取时按钮置灰并显示领取人姓名；本人已领取显示「你正在核对」。
  并发领取返回冲突时提示「已被他人领取」并刷新领取人。
- **加工失败**：显示失败步骤与「重跑」按钮，重跑成功该条回到待核对栏，两栏数量同步变化。
- **已丢弃**：显示中文丢弃原因（无原文链接、主机不符、非文章页、全文需登录或付费等），
  未知枚举兜底为「其他原因」，英文枚举串不会出现在界面上；mock 数据只使用五个合法枚举值，未知值由测试运行时构造。

## 环境与依赖

- Node.js 20 及以上（开发机为 Node 26），npm 10 及以上。
- 运行期依赖：react 18.3.1、react-dom 18.3.1、react-router-dom 7.18.7、tdesign-react 1.19.0。
- 开发依赖：vite 7.3.8、typescript 5.9.3、vitest 3.2.7、@testing-library/react 16.3.3、jsdom 26.1.0、playwright 1.65.1。
- 不依赖后端、数据库或任何外部账号；不引入向境外发送数据的第三方 SDK。

## 安装、运行、测试

```bash
npm install
npm run dev          # 开发服务器，端口 5188
npm run typecheck    # tsc --noEmit
npm test             # vitest run，6 个测试文件 32 条用例
npm run build        # 生产构建到 dist/
npm run preview      # 预览构建产物，端口 4318
```

页面入口 `/workbench/intel/items`；根路径会重定向到该页。

预期输出（本机实测）：

```text
Test Files  6 passed (6)
     Tests  31 passed (31)
```

## 截图与机读证据（docs/checks）

截图由真实 Chromium 打开构建产物后抓取，不是占位图：

```bash
npm run build
npm run shots        # 不需要环境变量：脚本自己拉起 vite preview（127.0.0.1:4318），
                     # 轮询就绪后截图，结束时关闭子进程；已有服务时可用 BASE_URL=<地址> 复用
npm run verify:shots # 校验 PNG 签名、尺寸、文件数
```

`docs/checks/` 内容：

| 文件 | 说明 |
| --- | --- |
| `shots/tab-pending-check.png` … `tab-discarded.png` | 7 个分栏各一张，含徽标数量与列表 |
| `shots/claim-locked.png` | 待核对栏表格特写：3 条被他人领取（置灰 + 领取人），1 条本人领取 |
| `shots/discard-reasons.png` | 已丢弃表格特写：中文原因标签清晰可读 |
| `ac-states.log` | 机读日志，字段 `AC编号｜状态项｜期望值｜实测值｜证据文件` |
| `shot-manifest.json` | 截图时从页面 DOM 读到的徽标数、行数、领取状态、丢弃原因 |
| `test.log` / `typecheck.log` / `build.log` / `verify-shots.log` | 命令原始输出与退出码 |

`ac-states.log` 每行五个字段，用全角竖线分隔，例如：

```text
AC1｜分栏「待核对」徽标数量｜9｜9｜docs/checks/shots/tab-pending-check.png
```

## 验收项对照

| AC | 实现 | 测试/证据 |
| --- | --- | --- |
| AC1 七个分栏各有截图、数量与 mock 一致 | `StatusTabs.tsx` + `countsByStatus()` | `tests/tabs-counts.spec.tsx`（5 条）；7 张 `shots/tab-*.png` |
| AC2 已被他人领取置灰并显示领取人 | `ClaimButton.tsx` 三态 | `tests/claim-lock.spec.tsx`（5 条）；`shots/claim-locked.png` |
| AC3 筛选写入 URL、刷新保持 | `urlState.ts` + `useSearchParams` | `tests/url-filters.spec.tsx`（8 条，含「关键词只出现在摘要中」的单独证明） |
| AC4 已丢弃栏中文原因 | `DiscardReason.tsx` + `discardReasonLabel()` | `tests/discard-reason.spec.tsx`（5 条，含「mock 原因全在合法枚举内」与运行时构造未知值的兜底）；`shots/tab-discarded.png`、`shots/discard-reasons.png` |

另有 `tests/deadline-7d.spec.tsx`（截止倒计时 7/8 天边界、已过期文案、高相关、千分位、排序）与
`tests/rerun.spec.tsx`（失败步骤、重跑、跨栏计数、防重复提交）。

## 数据与 mock 契约

`mock/items.json` 共 57 条，7 种状态：待核对 9、待审批 5、已通过 4、已发布 26、已过期 3、加工失败 4、已丢弃 6。
条目字段：

```text
id, title, summary, publisher, source, pubDate, policyType, industry,
regionLevel, regionName, deadline, matchedMembers, highRelevance, status,
claimedBy{id,name}|null, failedStep|null, discardReason|null, rerunCount
```

数据由 `scripts/gen-mock.mjs` 以固定随机种子生成，重跑得到同一份文件：

```bash
npm run gen:mock
```

演示时钟固定在 `2026-12-01`（`src/lib/clock.ts` 的 `DEMO_TODAY`），因此倒计时与截图可复现；
接入真实接口后把 `todayKey()` 换成服务端日期即可，签名不变。

## 对接点（替换 mock）

`src/api/intelApi.ts` 暴露四个函数，页面只依赖这四个：

| 函数 | 现状 | 真实接口应返回 |
| --- | --- | --- |
| `listItems()` | 返回内存副本 | 分页查询结果（或全量，由前端筛选） |
| `claimItem(id, user)` | 内存写入；已被他人领取抛 `ClaimConflictError` | 409 冲突，body 带当前领取人 |
| `rerunExtraction(id)` | 状态改回待核对、`rerunCount+1` | 重跑任务受理结果 |
| `simulateConcurrentClaim(id, user)` | 仅测试/演示用 | 不需要 |

`ClaimConflictError.code = 'CLAIM_CONFLICT'`，页面据此提示「已被他人领取」并刷新该行领取人。

## 目录

```text
src/pages/workbench/intel/items/
  index.tsx          页面容器：URL 状态、筛选、分页、领取/重跑编排
  StatusTabs.tsx     7 个状态分栏与数量徽标
  ItemTable.tsx      列表列与操作列
  DeadlineCell.tsx   截止日期与倒计时（≤7 天标橙）
  ClaimButton.tsx    领取锁三态
  DiscardReason.tsx  丢弃原因中文展示
  FilterBar.tsx      筛选控件（写 URL）
  urlState.ts        URL 参数解析/序列化、筛选、分页
src/lib/             类型、状态与原因字典、时钟、格式化
src/api/intelApi.ts  mock 服务（对接点）
mock/items.json      57 条虚构条目
tests/               6 个测试文件 32 条用例
scripts/             mock 生成、截图、截图校验
docs/checks/         截图与机读证据
```

## 说明与边界

- 所有机构、政策、人名、地区均为虚构演示数据，不含真实个人信息或企业信息，不含客户名称。
- 本单不实现核对页、抓取与解析流水线、审批流引擎；「进入核对」按钮仅表示可进入，目标页由另单提供。
- 领取锁与重跑为前端 mock 行为，真实并发由后端 409 兜底；页面已处理该分支并有测试覆盖。
- 构建产物有单 chunk 体积告警（TDesign 全量样式与组件），不影响功能；按需引入可在后续优化。
