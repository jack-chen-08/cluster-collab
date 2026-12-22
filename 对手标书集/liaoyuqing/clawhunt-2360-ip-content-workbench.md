# 新建内容项目（个人 IP 内容助手）

React + TypeScript + TDesign 实现的三步式建项目流程：项目信息 → 嘉宾授权 → 录音分片上传。
仓库自带内存版 mock 接口，`npm run dev` 后无需后端即可完整走通三步，并可切换场景复现验收用例。

## 页面与流程

路由：`/workbench/ip/projects/new`（列表页 `/workbench/ip/projects`）。

1. **项目信息**：标题、栏目类型（对谈 / 现场版 / 讲座）、主持人、嘉宾显示名列表（可增删，至少 1 位）、录制日期、热词（标签输入，≤ 50 个）、已授权品牌白名单（标签输入）。
2. **嘉宾授权**：每位嘉宾一张授权卡，填写授权书编号、授权范围（声音 / 肖像 / 节目 / 切片，多选）、有效期起止，上传授权书扫描件（PDF / JPG / PNG，≤ 10MB）。卡片右上角实时显示授权是否有效。
3. **录音上传**：选择录音后调用分片上传接口，显示整体进度与当前分片；支持暂停 / 继续；失败分片自动重试 3 次；422 错误按错误码显示中文提示。「开始处理」在授权不完整时置灰并列出缺失清单（与后端 409 响应字段一致）。

跨步骤约束：

- 有未完成上传时离开页面（刷新、关闭标签、站内跳转）会弹确认。
- 授权有效期必须覆盖录制日期，否则视为授权不完整。
- 授权不完整时「开始处理」不可点击，缺失清单按嘉宾聚合展示。

## 技术栈

- React 18.3 + TypeScript 5.9（strict）
- react-router-dom 6.30（`createBrowserRouter`）
- TDesign React 1.19
- Vite 7 构建，Vitest 3 + Testing Library + jsdom 做单元测试
- Playwright（playwright-core）驱动本机 Edge 抓验收截图 / 录屏，均为开发期脚本，不进入运行时依赖

## 快速开始

```bash
npm install
npm run dev        # http://localhost:5173
npm test           # 39 条单元测试
npm run typecheck  # tsc --noEmit
npm run build      # 类型检查 + 生产构建
```

Node 18+ 即可，无数据库、无外部服务。

## Mock 接口

默认 `VITE_USE_MOCK` 未设为 `false` 时，`src/main.tsx` 会安装内存 mock（`src/api/mock/installMock.ts`），接管 `/api/v1/ip/*` 请求。
关掉 mock 时通过 `VITE_API_BASE_URL` 指向真实网关（默认同源）。

页面 query 参数：

| 参数 | 取值 | 作用 |
| --- | --- | --- |
| `preset` | `empty` / `ac1` / `authorized` | 预填草稿。`ac1` 为现场版 3 位嘉宾、其中 1 位授权不完整（验收用例 1） |
| `step` | `1` / `2` / `3` | 直接打开某一步 |
| `scenario` | `normal` / `audio-too-long` / `unsupported-format` / `flaky-chunks` / `guest-auth-409` | 切换 mock 行为，页面上也有下拉可随时切换 |
| `mockLatency` | 毫秒数 | 给每个 mock 响应加延迟，便于观察进度、暂停与重试 |

5 个接口契约（mock 与真实后端应对齐）：

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/v1/ip/projects` | 创建项目，返回 `{ id }` |
| POST | `/api/v1/ip/projects/{id}/process` | 开始处理；授权不完整返回 409，body `{ code: 'GUEST_AUTH_INCOMPLETE', detail: { missingGuests: [{ guestId, guestName, missingItems }] } }` |
| POST | `/api/v1/ip/uploads/init` | 初始化分片上传，请求 `{ fileName, fileSize, chunkSize, projectId }`，返回 `{ uploadId, chunkSize, totalChunks, uploadedParts }`；`uploadedParts` 用于断点续传 |
| PUT | `/api/v1/ip/uploads/{uploadId}/parts/{n}` | 上传第 n 片，`application/octet-stream`，返回 `{ partNumber, etag }` |
| POST | `/api/v1/ip/uploads/{uploadId}/complete` | 合并分片，请求 `{ parts }`，返回 `{ fileId, durationMs }` |
| POST | `/api/v1/ip/scans` | 上传授权书扫描件（multipart，字段 `file`），返回 `{ scanId, name, size }` |

422 错误码（`code` → 中文提示）：`AUDIO_TOO_LONG` → 录音超过 4 小时；`UNSUPPORTED_FORMAT` → 不支持的音频格式；其余见 `src/lib/apiError.ts`。

## 分片上传行为

- 分片大小 512KB（mock 默认；真实后端以 init 返回的 `chunkSize` 为准）。
- 串行上传，进度条显示整体百分比、当前分片、已完成分片数。
- 单分片失败后自动重试，最多 3 次（合计 4 次尝试），日志逐条显示「第 n 片第 k 次重试（原因）」。
- 暂停：当前分片结束后停止；继续：只上传剩余分片，已完成分片不重复上传。
- 初始化返回的 `uploadedParts` 会直接计入已完成，用于断点续传。
- 整个批次失败后展示错误码与中文提示。

## 离站确认

`src/lib/leaveGuard.ts` 在存在未完成上传时注册 `beforeunload`（`preventDefault` + `returnValue`），浏览器弹出原生「离开此网站？」确认；站内路由跳转由 `useBlocker` 拦截并弹出 TDesign Dialog。上传完成或取消后自动解除。

## 校验规则

| 字段 | 规则 |
| --- | --- |
| 标题 | 必填，≤ 80 字符 |
| 栏目类型 / 主持人 / 录制日期 | 必填 |
| 嘉宾 | ≥ 1 位，显示名非空且不重复 |
| 热词 | ≤ 50 个，单个 ≤ 20 字符，自动去重 |
| 扫描件 | 扩展名与 MIME 双校验，PDF / JPG / PNG，≤ 10MB，非空 |
| 录音 | MP3 / WAV / M4A / AAC / FLAC / OGG，≤ 2GB |

## 目录结构

```text
src/
  api/            # 请求封装、类型、内存 mock
  components/     # 标签输入等通用组件
  features/
    project/      # 步骤 1、开始处理卡片、演示预设
    guest/        # 授权卡、步骤 2
    upload/       # 分片上传器、上传卡片、mock 面板
  lib/            # 校验、授权判定、错误文案、离站确认
  pages/          # 页面
  test/           # 测试初始化
scripts/          # 造演示素材、抓截图、录屏（开发期）
docs/             # 截图、录屏、证据日志
```

## 证据与复现

```bash
npm test                                        # AC3 及校验/授权逻辑
APP_URL=http://localhost:5173 node scripts/capture.mjs      # 3 步截图 + AC1/AC2 截图 + docs/checks/ac-states.log
APP_URL=http://localhost:5173 node scripts/record-ac4.mjs   # AC4 录屏（Windows）
```

- 截图：`docs/screenshots/`（3 个步骤 + AC1 置灰缺失清单 + AC2 两条中文提示 + 重试进度）。
- 证据日志：`docs/checks/ac-states.log`（固定列：AC / ITEM / EXPECTED / ACTUAL / EVIDENCE）。
- 录屏：`docs/video/ac4-beforeunload.mp4`（原生确认框，约 14 秒）；`docs/checks/ac4-dialog-frame.png` 为同一时刻截图，`docs/checks/ac4-video-timeline.log` 为时间线。
- 录屏为浏览器窗口的外部屏幕录制（Windows gdigrab），不是页面内录制；脚本通过 `EDGE_PATH`、`FFMPEG_PATH`、`APP_URL` 环境变量定位浏览器、ffmpeg 与被测地址。

## 已知限制

- mock 为内存态，刷新即丢失；真实环境需接后端。
- 扫描件仅做前端类型 / 大小校验，未做病毒扫描与内容识别。
- 未接入登录态与权限；接口未带鉴权头。
- 录屏脚本依赖 Windows 与已安装的 Edge / ffmpeg，其他平台只提供单测与截图脚本。
