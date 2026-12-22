# 官网媒体库页面与 MediaPicker（订单 3107 · S4-SITE-040）

会员空间平台官网管理端的媒体库页面 `/site-admin/media`，以及供区块编辑器复用的选择弹窗 `MediaPicker`。
本仓库是纯前端工程：所有数据来自 `src/lib/mockApi.ts` 的内存桩，页面不发起任何真实网络请求，
接口契约、计数器和引用关系表都在这个文件里，替换成真实 fetch 封装即可对接后端。

## 1. 技术栈与依赖版本

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| react / react-dom | 18.3.1 | 视图层 |
| tdesign-react | 1.19.0 | TDesign 组件（Dialog / Button / Input / Progress / Alert / Tag / Tooltip / Checkbox） |
| vite | 6.3.5 | 开发服务器与构建 |
| typescript | 5.7.3 | 类型检查 |
| vitest | 3.2.4 | 单元测试 |
| @testing-library/react | 16.1.0 | DOM 断言与交互 |
| @testing-library/user-event | 14.6.1 | 真实输入事件 |
| jsdom | 26.1.0 | 测试 DOM 环境 |
| playwright-core | 1.61.1 | 无头 Chromium 截图（复用本机已安装的 Chromium） |

运行环境：Node 18 以上（本仓库在 Node 26 上实测），npm 9 以上。

## 2. 安装、开发、构建、预览

```bash
npm install                 # 安装依赖
npm run dev                 # 开发模式，终端会打印本地访问地址
npm run typecheck           # tsc --noEmit，预期退出码 0
npm run build               # 先类型检查再 vite build，产物在 dist/
npm run preview             # 预览构建产物，终端会打印访问地址
```

构建期环境变量（只从环境变量读，不写死、不入库）：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `VITE_MAX_UPLOAD_MB` | `5` | 单文件上限（MB）；AC2 用 6MB 文件必然触发超限 |
| `VITE_API_TOKEN` | 空 | 接口令牌，只在构建期注入，代码内不做任何浏览器存储 |
| `VITE_UPLOAD_STEP_MS` | `350` | 演示用进度步长（毫秒） |

## 3. 测试命令与预期输出

| 命令 | 覆盖 | 预期输出 |
| --- | --- | --- |
| `npm run test` | 全部 7 个 spec | `Test Files 7 passed (7)` / `Tests 28 passed (28)`，退出码 0 |
| `npm run test:ac1` | AC1 替代文本空禁用 | `Tests 4 passed (4)`，退出码 0 |
| `npm run test:ac2` | AC2 6MB 超限拦截 | `Tests 5 passed (5)`，退出码 0 |
| `npm run test:ac3` | AC3 删除被引用媒体 | `Tests 4 passed (4)`，退出码 0 |
| `npm run typecheck` | TypeScript 严格模式 | 无输出，退出码 0 |
| `npm run reverse` | 4 处反向对照 | 每处 `exit=` 非 0，末尾 `ALL 4 CONTROLS WENT RED`，退出码 0 |
| `npm run evidence` | 证据自检 | `EVIDENCE OK`，退出码 0 |

单条用例与 AC 的对应关系写在 `src/__tests__/` 下的文件名与 describe 标题里：

- `ac1-alt-disabled.spec.tsx`：替代文本为空/纯空白 → 上传按钮 `disabled`；填写后恢复可用；计数器与 60 字上限。
- `ac2-size-limit.spec.tsx`：6MB 文件被立即拦截并提示、上传请求计数为 0；5MB 边界通过、5MB+1 字节被拦截；拖拽同样拦截。
- `ac3-delete-references.spec.tsx`：删除被引用媒体时弹窗逐条列出「关于我们」「活动详情-1123」「招聘页」，删除按钮禁用且删除请求计数为 0；未被引用媒体可正常删除。
- `upload-progress.spec.tsx`：注入假进度源确定推进到 100%，分片计数、失败原因与重试。
- `crop-presets.spec.tsx`：预设数量为 4（16:9 / 4:3 / 1:1 + 自由比例）、切换后裁剪框比例、裁剪参数随上传请求提交，页面不含 canvas。
- `media-grid.spec.tsx`：网格字段、文件名搜索、类型筛选、MediaPicker 回传。
- `safety-guards.spec.ts`：源码级守卫（无浏览器存储、无 HTML 注入入口、无真实网络请求、令牌只来自环境变量）。

## 4. 三条验收标准的落地与证据

| AC | 入口 | 操作 | 预期 | 实测 | 证据文件 |
| --- | --- | --- | --- | --- | --- |
| AC1 | `/site-admin/media` →「上传媒体」 | 选一张合法图片，替代文本留空 | 上传按钮 `disabled`，并显示禁用原因 | 与预期一致，用例 `AC1 … > 选了合法文件但替代文本为空时…` 通过 | `docs/checks/vitest-ac1.log`、`docs/evidence/02-upload-alt-blank.png` |
| AC2 | 同上对话框 | 选择 6MB 的 PNG | 立即提示超过 5MB 上限，且不发上传请求 | 与预期一致，`uploadMedia` 调用计数 0 | `docs/checks/vitest-ac2.log`、`docs/evidence/04-size-limit.png` |
| AC3 | 媒体库网格 → 某条媒体的「删除」 | 删除被 3 个页面引用的图片 | 弹窗列出引用页面名称，删除被阻止 | 与预期一致，列表含「关于我们」「活动详情-1123」「招聘页」 | `docs/checks/vitest-ac3.log`、`docs/evidence/05-delete-blocked.png` |

机器可读汇总在 `docs/checks/ac-states.log`，每行固定 5 列：`AC编号|状态项|期望值|实测值|证据文件`。
截图清单在 `docs/checks/screenshots.log`，每张都校验了 PNG 魔数 `89504e47`、宽高与字节数。

`npm run evidence` 自检通过时输出 `EVIDENCE OK rows=28 screenshots=7`，日志在 `docs/checks/verify-evidence.log`；
禁用词自查（平台密钥前缀、鉴权头、完整 40 位 sha、本机地址、无意义填充词）命中 0，日志在 `docs/checks/hygiene.log`。

## 5. 关键实现

### 5.1 mock 接口契约（`src/lib/mockApi.ts`）

| 函数 | 入参 | 返回 | 说明 |
| --- | --- | --- | --- |
| `fetchMediaList({ keyword, mimeType })` | 关键词与类型 | `MediaItem[]` | 引用次数按引用关系表实时计算 |
| `uploadMedia({ file, altText, crop })` | 文件、替代文本、裁剪参数 | `MediaItem` | 每次调用把 `uploadRequestCount` 加一，是「未发出上传请求」的唯一判据 |
| `fetchMediaReferences(mediaId)` | 媒体 id | `MediaReference[]` | 引用页面 id / 名称 / 路径 |
| `deleteMedia(mediaId)` | 媒体 id | `{ ok, references }` | 有引用时返回 `ok:false` 并带回引用列表，删除被阻止 |

计数器读取：`getUploadRequestCount()`、`getDeleteRequestCount()`、`getBlockedDeleteCount()`、`getFailedUploadCount()`；`failNextUpload()` 用于制造一次失败以验证重试；`resetMockApi()` 在每条用例前重置内存状态。

### 5.2 上传进度

进度由可注入的 `ProgressDriver` 驱动（`src/lib/progress.ts`）：

- 生产：`createTimerProgressDriver(chunkCount, stepMs)`，按 1MB 分片数推进百分比。
- 测试：`createManualProgressDriver()`，用例里 `driver.advance(33)` / `driver.finish()` 确定推进，不依赖真实时钟。

上传行同时展示百分比与「已完成分片/总分片」，失败时展示失败原因与「重试」按钮。

### 5.3 裁剪预设

预设严格按需求原文四项：16:9 横幅、4:3 卡片、1:1 logo、自由比例。裁剪框用百分比坐标绘制在 3:2 画框上，
实际像素比例 = `宽占比 / 高占比 × 画框比例`；自由比例下可改宽高占比。
**前端不生成派生图**：上传时只把 `{ presetId, ratio, x, y, width, height }` 作为 `crop` 参数提交，页面不含 canvas。

### 5.4 安全姿态

- 令牌只从 `import.meta.env.VITE_API_TOKEN` 读取（`src/lib/config.ts` 的 `readApiToken()`），不写 `localStorage` / `sessionStorage` / cookie。
- 不使用 `dangerouslySetInnerHTML` 与 `innerHTML`；缩略图是内联 SVG data URI，不引用外部图片域名。
- 页面不发真实网络请求：`fetch` / `XMLHttpRequest` / `sendBeacon` 在 `src/` 内命中为 0，由 `safety-guards.spec.ts` 守卫。

## 6. 反向对照（判据不是恒过）

`npm run reverse` 会依次把 4 处判据改坏、跑对应用例、还原、再正向复跑：

| 编号 | 改坏点 | 期望 | 日志 |
| --- | --- | --- | --- |
| 1 | 上传按钮恒为 `disabled={false}` | AC1 用例变红 | `docs/checks/reverse-control-1.log` |
| 2 | 去掉大小预检 `if (file.size > MAX_UPLOAD_BYTES)` | AC2 用例变红 | `docs/checks/reverse-control-2.log` |
| 3 | 删除弹窗恒走「未引用」分支 | AC3 用例变红 | `docs/checks/reverse-control-3.log` |
| 4 | 裁剪框比例写死 | 裁剪用例变红 | `docs/checks/reverse-control-4.log` |

还原后的正向复跑写在 `docs/checks/reverse-control-restore.log`（退出码 0）。

## 7. 截图复跑

```bash
npm run build
npm run preview                                  # 另一终端保持运行
PREVIEW_ORIGIN=<预览地址> npm run screenshots    # 生成 docs/evidence/*.png 与 docs/checks/screenshots.log
```

`PREVIEW_ORIGIN` 由使用者按预览服务实际地址传入，仓库内不写死任何地址；
Chromium 不在默认缓存路径时，可用 `CHROMIUM_EXECUTABLE` 指定可执行文件。

## 8. 对接点（换成真实后端时改这里）

1. `src/lib/mockApi.ts`：把四个函数换成后端请求，保持入参/返回结构不变；`MediaItem`/`MediaReference`/`CropParams` 类型在 `src/types.ts`。
2. 上传接口：`POST /site-admin/media`，`multipart/form-data` 传文件，附加 `alt_text`、`crop_preset`、`crop_ratio`、`crop_x`、`crop_y`、`crop_width`、`crop_height`（均为百分比）。
3. 引用查询：`GET /site-admin/media/{id}/references`，返回 `[{ page_id, page_name, page_path }]`。
4. 删除接口：`DELETE /site-admin/media/{id}`，有引用时返回 `409` 与引用列表，前端据此保持删除阻断。
5. 鉴权：请求头 `x-api-token` 由 `apiAuthHeaders()` 注入，令牌只来自构建期环境变量；接入 S2-IAM 后换成网关下发的短期凭证。

## 9. 已知缺口

- 后端、数据库与真实上传通道不在本单范围，接口为内存桩；上传的分片只用于进度展示，没有真实断点续传。
- 裁剪框为预设与数值输入，不含鼠标拖拽缩放；裁剪参数已按接口约定提交，派生图由服务端生成。
- 媒体选择弹窗只支持单选，批量选择与拖拽排序未实现。
- 列表未做虚拟滚动与分页，mock 数据 8 条；真实数据量下的性能未验证。

## 10. 目录结构

```text
src/
  components/  CropPanel / DeleteDialog / MediaPicker / UploadDialog
  lib/         config / validation / progress / mockApi / display
  pages/       MediaLibraryPage
  __tests__/   7 个 spec
  test/        setup 与 DOM 辅助
scripts/       capture-screenshots / reverse-controls / verify-evidence
docs/
  checks/      测试、构建、类型检查、反向对照日志与 ac-states.log
  evidence/    7 张截图（PNG）
```
