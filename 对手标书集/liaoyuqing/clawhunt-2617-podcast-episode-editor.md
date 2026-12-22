# 会员空间平台 · 工作台节目编辑页

订单 2617 / S6-POD-013 的前端交付：`/podcast/episodes/:id/edit` 页面，四个标签（基本信息、音频、章节、嘉宾）各自保存，published 状态下除节目介绍与相关推荐外全部只读，有未保存修改时离开页面要弹确认。

技术栈：React 18 + TypeScript + Vite + TDesign（tdesign-react）。测试用 Vitest（组件 + 纯函数）与 Playwright（端到端、截图、录屏）。接口按「接口未定先用 mock」处理，mock 服务是本仓库内的内存实现，替换成真实后端只需要改 `src/api/client.ts` 一个文件。

全部示例数据（节目、会员企业、授权书、音频文件）均为虚构，不对应任何真实个人或企业。

## 环境要求

- Node.js >= 18（实测 v26.13.1）
- npm >= 9（实测 11.20.0）
- 可选：ffmpeg，仅在需要把录屏转成 mp4 时用到（`npm run recording:mp4`），可用环境变量 `FFMPEG_PATH` 指定可执行文件位置

## 安装与运行

```bash
npm ci
npm run dev
```

`npm ci` 实测输出：

```
added 217 packages in 43s

32 packages are looking for funding
  run `npm fund` for details
```

若 npm 提示 esbuild 的 postinstall 未执行，跑一次 `npm rebuild esbuild` 即可（Vite 依赖它的原生二进制）。

`npm run dev` 会启动 Vite 开发服务器并打印访问地址（默认 5274 端口）。编辑页路径是 `/podcast/episodes/6f1c9d2a-3b44-4c1f-9a10-58d0c7e2b001/edit`；在地址后加 `?demoState=published` 可以切到已发布状态，用于查看只读效果。

## 测试

```bash
npm test              # Vitest：单元 + 组件测试
npm run typecheck     # tsc --noEmit
npm run build         # 类型检查 + 生产构建
npx playwright test   # Playwright：端到端、截图、录屏
```

`npm test` 实测输出：

```
 RUN  v2.1.4

 ✓ tests/chapterValidation.test.ts  (21 tests)
 ✓ tests/shared.test.ts  (14 tests)
 ✓ tests/episodeEdit.test.tsx  (13 tests)

 Test Files  3 passed (3)
      Tests  48 passed (48)
```

`npx playwright test` 实测输出（浏览器未安装时先跑一次 `npx playwright install chromium`）：

```
Running 4 tests using 1 worker
  ok 1 ... AC2 published 只读 › 标题输入框只读，四个标签各自留档截图 (3.9s)
  ok 2 ... AC2 published 只读 › published 下节目介绍仍可编辑（白名单对照） (2.1s)
  ok 3 ... AC1 界面侧留档：四类章节错误同时点亮 (2.9s)
  ok 4 ... 有未保存修改时切换路由弹确认框：取消留在原页，确认才离开 (5.8s)
  4 passed (20.9s)
```

Playwright 会自动拉起开发服务器（`reuseExistingServer: true`，已有实例时直接复用）。端口与主机可用 `E2E_PORT` / `E2E_HOST` 覆盖。

## 关键行为

### 章节校验：一份实现，三处复用

四条业务规则写在 `src/shared/chapterValidation.ts:17`（错误码）与 `:67`（判定逻辑）：

1. 首章必须是 00:00，`00:01` 也算违规；
2. 时间必须严格递增，比上一行小即判倒序；
3. 同一秒值只能出现一次，重复行只报 DUPLICATE、不再重复报倒序；
4. 秒值超出音频时长即越界，恰好等于时长合法；音频时长未知时跳过这条。

章节表格（`src/pages/episode-edit/tabs/ChaptersTab.tsx:34`）每次输入都重算，行内直接显示命中的规则，表头四条规则各带一个计数。保存时 mock 后端调用的是同一个函数（`src/mocks/server.ts:121`），命中就返回 422 并把逐条 issue 带回前端，不存在前后端两套口径。

### published 只读边界

白名单在 `src/shared/permissions.ts:11`，只放 `intro_markdown` 与 `related_recommendations` 两个字段，其余一律只读——包括标题、副标题、栏目、季/期号、封面、合作开关、披露文案、音频、章节、嘉宾。组件里不写死状态判断，统一走 `isFieldEditable(field, status)`。新增字段默认只读，必须显式加进白名单才会放开。

### 未保存修改的离场确认

`src/hooks/useUnsavedGuard.ts:29` 用 react-router 的 `useBlocker` 拦截页内路由跳转，`beforeunload` 拦截关标签/刷新。拦截后弹自定义确认框，三个动作：保存并离开（先保存所有脏标签，全部成功才继续；任一失败留在原页并提示）、放弃离开、取消。脏值判定按标签独立（`src/state/episodeStore.tsx:114`），任一标签有改动都会触发。

### 保存语义

四个标签分别保存，路径分开：

| 标签 | 方法 | 路径 |
| --- | --- | --- |
| 基本信息 | PATCH | `/api/v1/podcast/episodes/:id/basic` |
| 封面 | PUT | `/api/v1/podcast/episodes/:id/basic/cover` |
| 音频 | PUT | `/api/v1/podcast/episodes/:id/audio` |
| 章节 | PUT | `/api/v1/podcast/episodes/:id/chapters` |
| 嘉宾 | PUT | `/api/v1/podcast/episodes/:id/guests` |

PATCH 用于基本信息的部分更新，PUT 用于整块替换。published 状态下对白名单外字段发 PATCH 会拿到 409 `FIELD_LOCKED`，不会静默丢字段。

## 对接点（替换 mock 时改这里）

所有网络访问都集中在 `src/api/client.ts`。当前实现直接调用 `src/mocks/` 下的内存服务，函数签名就是将来的 HTTP 契约：

- `fetchEpisode()` → `GET /api/v1/podcast/episodes/:id`，返回节目聚合（basic / audio / chapters / guests）
- `saveBasicFields(patch)` → `PATCH .../basic`，返回 `{ version }`
- `saveCover(file)` → `PUT .../basic/cover`，返回 `{ cover_url, cover_width, cover_height }`
- `saveAudio(input)` → `PUT .../audio`，返回 `{ audio, version }`
- `saveChapters(chapters)` → `PUT .../chapters`，失败时 422 + `{ code: 'CHAPTER_INVALID', errors: [{ index, code, message }] }`
- `saveGuests(guests)` → `PUT .../guests`，返回 `{ version }`
- `fetchMemberOrgs(keyword)` / `fetchAuthorizations()` → 会员企业搜索与授权书列表

嘉宾选择依赖 S2-CRM 的会员企业搜索接口，当前用 `searchMemberOrgs` 桩实现，返回 6 条虚构企业；接真实服务时只替换这一个函数。授权书列表同理。

## 交付物结构

```
src/
  api/            类型定义与客户端（唯一的网络边界）
  components/     常驻试听条、Markdown 预览
  hooks/          未保存修改守卫
  layout/         工作台侧栏骨架
  mocks/          mock 服务、虚构数据、演示状态开关
  pages/episode-edit/  页面容器 + 四个标签
  shared/         章节校验、字段白名单、封面校验、Markdown 解析、时间解析
  state/          节目编辑状态（单一 draft 源）
tests/            Vitest 用例（3 个文件 48 例）
tests/e2e/        Playwright 用例（截图与录屏）
docs/screenshots/ AC2 只读截图、AC1 界面留档
docs/recording/   AC3 录屏（mp4 + 原始 webm）
docs/checks/      每条验收的真实命令与真实输出日志
```

## 取证产物

- `docs/screenshots/ac2-published-basic-readonly.png`：published 状态下基本信息标签，标题输入框灰底只读
- `docs/screenshots/ac2-published-audio.png` / `-chapters.png` / `-guests.png`：其余三个标签同样不可编辑
- `docs/screenshots/ac1-chapters-live-errors.png`：四类章节错误同时点亮（各 1 处不合规）
- `docs/recording/ac3-unsaved-guard.mp4`：改动 → 点侧栏 → 确认框 → 取消留页 → 再点 → 放弃离开，完整来回
- `docs/recording/ac3-unsaved-guard.webm`：浏览器原生录制，mp4 由 `npm run recording:mp4` 转码得到
- `docs/checks/ac-states.log`：类型检查、单测、构建、端到端、录屏体检的 EXIT 码与原始输出

## 已知限制

1. 接口全部走 mock，没有真实后端；PATCH/PUT 的契约按上面「对接点」实现，接真实服务时以对方文档为准调整。
2. mock 状态存在内存里，刷新页面即回到种子数据；`?demoState=` 只影响演示状态，不进业务逻辑。
3. 封面校验只在前端做（比例与短边），没有做文件体积上限与图片内容安全扫描。
4. 音频时长优先读 `<audio>` 元数据，取不到时按「体积 × 8 ÷ 码率」估算，估算值会在界面上标注为估算。
5. 上传进度是模拟的（12 段定时推进），没有接真实分片上传协议。
6. 录屏转 mp4 需要本机有 ffmpeg；仓库里已提交转码后的 mp4，不装 ffmpeg 也能看。
