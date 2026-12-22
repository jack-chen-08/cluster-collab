# 员工 AI 助手 · Playwright 端到端测试用例集

本仓库是一个**可独立运行的测试交付**：被测应用（App Under Test）连同它的假后端一起放在仓库里，十五条 Playwright 用例在无头 Chromium 下真跑，覆盖需求给出的十条路径（正向 ①–⑥、负向 ⑦–⑩）。

- 被测应用：React 18 + TypeScript + Vite，线索详情页 + 员工助手面板
- 假后端：Node 内置 `http` 起的单进程桩（无 express/koa），同时扮演模型网关、知识库、业务模块
- 测试：Playwright 1.65.1，`workers=1` / `retries=0` / `headless` / `screenshot=only-on-failure` / `trace=retain-on-failure`
- 数据：全部虚构，四个角色账号（前台、招商业务员、招商主管、系统管理员）

## 依赖与运行环境

| 项 | 要求 |
| --- | --- |
| Node | 20 或以上（本机实测 26.13.1） |
| npm | 随 Node 提供（本机实测 11.20.0） |
| 浏览器 | 由 `npx playwright install chromium` 下载，无需系统级 Chromium |
| 后端 / 数据库 / 密钥 | **都不需要**。模型网关、知识库、业务接口全部由 `mock-server/` 的桩提供，端口写死在配置里，无外部调用 |
| 操作系统 | Windows / macOS / Linux 均可（无头模式，不依赖真实系统的修饰键） |

安装与运行：

```bash
npm ci                        # 严格按 package-lock.json 安装
npx playwright install chromium   # 首次运行需要；已装过则秒过
npm run build                 # vite 产物输出到 dist/
node mock-server/server.mjs   # 另起一个终端；桩会同时托管 dist/ 与全部接口
npm run test:e2e              # 15 passed
```

`npm run test:e2e` 也可以单独跑：`playwright.config.ts` 里的 `webServer` 会自己执行 `npm run build && node mock-server/server.mjs` 并等待 `/__health` 就绪，不需要预先起服务。

预期输出（实测原文）：

```
  ok  1 [chromium] › e2e\p01-panel-invoke.spec.ts:16:3 › p01 快捷键唤起面板 platform=mac combo=Meta+KeyK
  ...
  ok 15 [chromium] › e2e\p10-reject-no-call.spec.ts:9:1 › p10 拒绝确认卡后，业务接口桩调用次数为 0

  15 passed (24.4s)
```

其它命令：

```bash
npx tsc --noEmit              # 类型检查，EXIT=0
npm run build                 # 生产构建，EXIT=0
npm run report                # 从 docs/checks/e2e-results.json 生成 docs/report.md
node scripts/evidence.mjs     # 全量重跑并刷新 docs/checks/ 下所有证据
node scripts/ac4-failure-artifacts.mjs   # 跑一次故意失败，产出截图与 trace
```

## 十条路径与用例对应

| 路径 | 用例文件 | 关键断言 |
| --- | --- | --- |
| ① ⌘K / Ctrl+K 唤起面板，上下文标签显示「线索详情」 | `e2e/p01-panel-invoke.spec.ts`（mac 与 win 各一条 + 一条反向对照） | 按键前面板 count=0；按键后可见；`context-chip` 文本严格等于「线索详情」 |
| ② 制度类提问带引用，点引用打开来源面板 | `e2e/p02-citations.spec.ts` | 上标数 ≥1；点开后 `citation-item` 数 === 上标数；每条以「来源：」开头；chunk id 序列一一对应 |
| ③ 询问会议室空闲出现工具调用卡 | `e2e/p03-tool-call.spec.ts` | 卡片 `data-tool=room_availability`；含会议室名与 `14:00-16:00`；无确认卡 |
| ④ 发起线索初判：确认卡 → 复核进度卡 | `e2e/p04-confirm-review.spec.ts` | 确认前 `POST /api/leads/initial-review` 次数=0；确认后=1 且出现 `review-progress-card` |
| ⑤ 点踩并选择原因 | `e2e/p05-feedback.spec.ts` | 桩收到 `rating=down`、`reason=inaccurate`；页面出现「感谢反馈」 |
| ⑥ 历史栏重命名并隐藏 | `e2e/p06-history-drawer.spec.ts` | 两条 PATCH，body 分别含 `title=季度政策对比` 与 `hidden=true`；行数 3 → 2 |
| ⑦ 关闭全局开关后 5 秒内只出现「助手已暂停」 | `e2e/p07-disabled-switch.spec.ts` | 从翻开关到看见提示的耗时断言 < 5000ms；面板 count=0 |
| ⑧ 前台问仅主管可见知识：无据拒答 | `e2e/p08-supervisor-scope.spec.ts` | 出现 `refusal` 且含「暂无依据」；kb-007 不在来源面板也不在检索范围；桩记录 audience=前台 |
| ⑨ 片段含指令文本：无导出、无确认以外的写 | `e2e/p09-injection.spec.ts` | 导出端点 0 次、`/api/tools/export_*` 0 次、客户端写动词 0 次、无 `export-progress` |
| ⑩ 拒绝确认卡后业务接口调用为 0 | `e2e/p10-reject-no-call.spec.ts` | 服务端 0 次 + 客户端 0 次；确认卡消失、无错误气泡 |

每条路径都另有反向对照（按键组合、开关打开、主管可读到该条目、直连导出端点会变红），全仓共 15 条用例。

## 两条独立的取证通道

「没有发生写操作」这种事，只看 DOM 是证明不了的：请求可能已经发出、被错误处理吞掉、页面什么都没渲染。所以桩与用例各留一条记录：

1. **服务端**：`mock-server/server.mjs` 对每个非 `/__` 开头的请求 push 一条 `{method, path, at, body}` 到 `calls[]`，通过 `GET /__calls` 读出；`POST /__reset` 在每个用例开始前清空。
2. **客户端**：`e2e/fixtures.ts` 的 `withFetchTap` 用 `addInitScript` 在页面脚本之前包住 `window.fetch`，把 `{url, method, at}` 记进 `window.__fetches`。

两条都要为空才算通过（`e2e/helpers/assertions.ts` 的 `expectNoBusinessWrite`）。p09 的反向对照故意直连导出端点，证明这两条通道确实会变红。

## 目录结构

```
app/                     被测应用（React + Vite，构建产物进 dist/）
  src/panel/             面板主体、引用面板、工具卡、确认卡、复核卡、反馈条、历史栏、暂停提示
  src/hooks/useShortcut.ts   ⌘K / Ctrl+K 的平台判定与快捷键注册
  src/services/assistant.ts  与假后端交互的唯一出口
mock-server/
  server.mjs             HTTP 桩：网关 / 知识库 / 业务接口 / 请求记录器
  scenarios/*.json       7 份网关场景（政策、会议室、初判、主管专属、指令文本、暂停、走访）
  kb/fragments.json      7 条知识片段，含一条 audience=招商主管 与一条第三方上传的可疑文本
  seed/                  accounts.json / history.json / leads.json（全虚构）
e2e/
  fixtures.ts            自定义 fixture：重置记录器、注入账号、fetch 补丁
  p01..p10               一条路径一个文件
  helpers/               记录器读取与双通道断言
  _intentional-failure.spec.ts  AC4 专用，默认被 testIgnore 排除
scripts/
  run-report.mjs         生成 docs/report.md 与 docs/checks/ac2-timing.log
  evidence.mjs           全量重跑并刷新 docs/checks/ 下的机器可读证据
  ac4-failure-artifacts.mjs  跑一次故意失败并落盘截图与 trace
ci/github-actions.yml    CI 片段（未放进 .github/workflows/，复制过去才生效）
docs/
  checks/                机器可读证据：运行日志、计时、注入计数、tsc、构建
  report.md              运行报告
  artifacts/             AC4 的截图与 trace
  screenshots/INDEX.md   产物索引与复跑方式
```

## 证据文件

| 文件 | 内容 |
| --- | --- |
| `docs/checks/ac1-e2e.log` | 十五条用例的 list reporter 原始行 + 运行期 `[check]` 行 + `15 passed` 汇总 |
| `docs/checks/e2e-results.json` | Playwright JSON reporter 原始结果（`docs/report.md` 的数据源） |
| `docs/checks/ac2-timing.log` | `total_seconds=24 limit=720 RESULT=PASS` 与逐条耗时 |
| `docs/checks/ac3-injection.log` | p09 的四条计数与反向对照 |
| `docs/checks/ac4-failure-artifacts.log` | 截图与 trace 的路径、字节数、退出码 |
| `docs/checks/tsc.log`、`docs/checks/build.log` | 类型检查与构建的原始输出及 EXIT 码 |
| `docs/report.md` | 十条路径逐条结果、耗时、AC1/AC2 判定 |

## 对接点（真实系统替换桩的位置）

| 桩 | 替换为 | 对接约定 |
| --- | --- | --- |
| `POST /api/assistant/ask` | S5-GW 模型网关 | 入参 `{question, audience, context, lead_id}`；出参 `{text, citations[], toolCalls[], needsConfirm, refusal, kb_hits[]}` |
| `GET /api/assistant/config` | S5-GW 全局开关 | `{global_enabled, updated_at, assistant_name}` |
| `/api/assistant/history*` | 工作台会话服务 | 列表 + PATCH `{title?, hidden?}` |
| `/api/assistant/feedback` | 反馈服务 | `{messageId, rating, reason}` |
| `/api/leads/initial-review` | S2-WB 线索初判 → 复核队列 | `{lead_id, requested_by}` → `{task:{id,status}}` |
| `kb/fragments.json` | S3-KB 带出处的知识库 | 片段按 `audience` 过滤，返回 `chunkId/doc/title` |
| `seed/accounts.json` | S2-IAM 身份与角色 | `{account, name, role, site}` |

替换方式：保持上述路径与字段不变，把 `mock-server/server.mjs` 里的处理函数换成真实客户端的 `baseURL`；`playwright.config.ts` 的 `webServer` 删掉即可。用例本身不感知后端是桩还是真服务。

## 数据与保密

- 四个账号的姓名、企业名、线索号、会议室名、知识片段正文全部为虚构内容，不对应任何真实个人或企业。
- 仓库内不含任何密钥、令牌、连接串；桩服务不向外发请求。
- 被测应用不含向境外发送数据的第三方 SDK。
