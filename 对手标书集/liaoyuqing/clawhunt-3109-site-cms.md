# 会员空间平台 · 官网内容管理后台（页面列表与区块编辑器）

员工工作台中的「官网管理」模块前端实现：页面列表 + 页面编辑器（区块拖拽排序、8 种 block_type 动态表单、审核流转、SEO 页签、预览令牌）。

- 技术栈：React 18 + TypeScript + TDesign React + Vite
- 数据：全部走前端 mock（localStorage 持久化的内存仓储），无后端依赖
- 单元测试：Vitest + @testing-library/react
- 端到端：Playwright（Chromium）

## 快速开始

```bash
npm install
npm run dev          # 开发服务器，默认端口 5178
npm run build        # 类型检查 + 生产构建
npm run test         # 单元测试（51 条）
npm run e2e          # 端到端测试（22 条，自动拉起 dev server）
npm run lint         # tsc --noEmit 全量类型检查
```

> 端到端测试使用环境变量 `PW_HOST` / `PW_PORT` 指定被测地址（默认 5178 端口）；如端口被占用可 `PW_PORT=5180 npm run e2e`。

## 功能范围

### 页面列表（`/`）

| 列 | 说明 |
| --- | --- |
| 页面名 | 可点击进入编辑页 |
| 页面类型 | page_type，如 home / about / service / pricing / campaign / contact |
| 状态 | 草稿 / 审核中 / 已发布 / 已归档，用不同主题色 Tag 区分 |
| 版本 | 当前版本号 vN |
| 最近编辑人 | last_editor |
| 更新时间 | updated_at |

顶部状态下拉筛选，切换后行数与表格同步刷新。

### 页面编辑（`/pages/:id/edit`）

- 顶部信息条：页面名、page_type、版本号 vN、状态标签，有改动时额外显示「有未保存改动」标记。
- 角色切换：编辑 / 审核人。审核人看到「通过」「驳回」，驳回必须填写理由，驳回后页面回到草稿并在顶部展示驳回理由。
- 左侧区块列表：新增区块（8 种类型选择弹窗）、HTML5 拖拽排序（`draggable` + `dragstart/dragover/drop`）、删除需 Popconfirm 二次确认。
- 右侧动态表单：按 block_type 渲染不同字段（文本框、多行文本、富文本、媒体库弹窗、媒体组、下拉、开关、可增删子条目列表），带字数实时计数与必填/长度/数量校验。
- 富文本编辑器只暴露白名单格式：加粗、斜体、下划线、无序列表、链接；超过 maxLength 时回退到上一版内容。
- SEO 页签：标题 ≤30 字、描述 ≤80 字，实时计数，超限标红并在保存/提交时拦截。
- 按钮：保存草稿（version+1，状态回到草稿）、提交审核（version+1，状态变为审核中）、预览（新窗口打开 `/preview/:id?preview_token=<32 位十六进制随机串>`）。
- 未保存离开拦截：脏状态下点返回、点站内链接、浏览器后退都会弹确认框；干净状态直接放行。

## 八种 block_type

| block_type | 名称 | 字段 | 关键校验 |
| --- | --- | --- | --- |
| `hero` | 首屏横幅 | 主标题(text,40)、副标题(text,80)、背景图(media)、对齐(select) | 主标题必填、≤40 字 |
| `rich_text` | 富文本 | 正文(richtext,2000) | 必填、白名单格式、超限回退 |
| `image` | 单图 | 图片(media)、替代文字(text,60)、图片说明(text,40) | 图片与替代文字必填 |
| `gallery` | 图片组 | 图片(media-list)、排列方式(select) | 必填、2~8 张 |
| `video` | 视频 | 视频地址(text,200)、封面图(media)、自动播放(switch) | 地址必填、≤200 字 |
| `faq` | 问答 | 问答条目(list: 问题 text 60 / 回答 textarea 200) | 至少 1 条、每条第 1 条错误定位 |
| `cta` | 行动号召 | 标题(text,30)、按钮文案(text,12)、按钮链接(text,200)、样式(select) | 三项必填，按钮文案≤12 字 |
| `contact` | 联系方式 | 地址(text,80)、电话(text,20)、邮箱(text,60)、工作时间(text,40) | 地址必填 |

定义集中在 `src/blocks/registry.ts`：`BLOCK_TYPES` 数组驱动类型选择弹窗、表单渲染与校验，新增类型只需追加一项定义。

## 目录结构

```
src/
  api/        mockApi.ts（页面读写、版本流转、预览令牌）、mediaLibrary.ts（媒体库）、storage.ts（安全存储封装）
  blocks/     registry.ts（8 种 block_type 定义、默认值、校验）
  components/ BlockList.tsx、DynamicBlockForm.tsx、RichTextEditor.tsx、MediaPicker.tsx
  hooks/      useUnsavedChanges.ts（未保存离开守卫）
  utils/      sanitizeRichText.ts（粘贴与外部内容的富文本白名单消毒）
  pages/      PageListPage.tsx、PageEditorPage.tsx、PreviewPage.tsx
  types.ts    PageRecord / BlockRecord / PageStatus 等类型
tests/
  unit/       7 个文件 51 条（动态表单、校验、富文本、消毒、离开守卫、mock API、列表页）
  e2e/        6 个文件 22 条（AC1~AC4 + 列表/SEO/审核/删除/富文本 + 安全用例）
evidence/
  screenshots/ 01-page-list / 02-editor / 03-drag-reorder / 04-reject-dialog
  ac-checks.log / install.log / build.log / lint.log / vitest.log / playwright.log
```

## 安全与边界

### 富文本白名单消毒（`src/utils/sanitizeRichText.ts`）

粘贴与外部内容共用同一个消毒函数，规则是「重建节点」而不是「删标签」：

| 处理 | 标签 / 属性 |
| --- | --- |
| 保留 | `p` `br` `strong` `b` `em` `i` `u` `s` `ul` `ol` `li` `a` |
| 整棵删除 | `script` `style` `iframe` `object` `embed` `img` `svg` `math` `template` `link` `meta` `base` `form` `input` `textarea` `button` `video` `audio` `canvas` `noscript` |
| 展开为文本 | 其余未知标签；块级容器（`div` `h1`~`h6` `blockquote` `pre` `section` 等）展开后补一个 `br` 保留换行 |
| 属性 | 全部丢弃，唯一例外是 `a` 的 `href`，且必须是 `http/https` 开头 |

三处入口：`onPaste` 拦截（取 `text/html` 消毒后插入，无 HTML 时退回纯文本转义插入）、外部 `value` 写入 `innerHTML` 前消毒、预览页 `dangerouslySetInnerHTML` 前再消毒一次。

### 预览令牌（服务端签发 + 服务端校验语义）

- 编辑页点「预览」只调用 `issuePreviewToken(pageId)` 取令牌，前端不自行生成。
- mock 层充当服务端：令牌写入独立令牌表（`pageId → { token, issued_at, expires_at }`），有效期 15 分钟（`PREVIEW_TOKEN_TTL_MS`）。
- 预览页调用 `getPreviewPage(pageId, token)` 校验归属与有效期：令牌缺失、不匹配、跨页复用一律 `invalid_token`；超过 `expires_at` 为 `expired_token`；页面不存在为 `not_found`。任一失败都不返回页面内容，只渲染「预览链接无效或已过期」。
- 生产环境令牌由后端签发并在服务端校验，前端只负责携带；替换 `issuePreviewToken` 与 `getPreviewPage` 即可，视图层不改。
## 接口对接点（替换 mock 的位置）

`src/api/mockApi.ts` 是唯一的数据出入口，全部导出为 async 函数，真实后端接入时逐个替换实现即可，视图层无需改动：

| 函数 | 建议后端接口 |
| --- | --- |
| `fetchPages(status?)` | `GET /api/site/pages?status=` |
| `fetchPage(id)` | `GET /api/site/pages/:id` |
| `saveDraft(id, {blocks, seo})` | `PUT /api/site/pages/:id/draft` |
| `submitReview(id, {blocks, seo})` | `POST /api/site/pages/:id/submit-review` |
| `approvePage(id)` | `POST /api/site/pages/:id/approve` |
| `rejectPage(id, reason)` | `POST /api/site/pages/:id/reject` |
| `issuePreviewToken(id, ttlMs?)` | `POST /api/site/pages/:id/preview-token`（返回 32 位十六进制令牌，15 分钟有效） |
| `getPreviewPage(id, token)` | `GET /api/site/preview/:id?preview_token=`（服务端校验令牌，失败返回 401/410） |

媒体库当前由 `mediaLibrary.ts` 提供 12 个内置示例图（SVG data URI），接入时替换为 `GET /api/media?keyword=` 并在 `MediaPicker` 里换掉数据源。

## 证据与测试

- 单元测试 40 条、端到端 18 条全部通过；截图 4 张由 Playwright `page.screenshot()` 真实生成。
- 逐条验收记录见 `evidence/ac-checks.log`（字段：AC、判据、期望值、实测值、结果、证据文件），各命令原始输出见 `evidence/install.log`、`evidence/build.log`、`evidence/lint.log`、`evidence/vitest.log`、`evidence/playwright.log`。
- 在干净目录按 `npm ci` → `npm run build` → `npm run test` → `npx playwright test` 顺序复跑，四步退出码均为 0，截图由用例重新生成。