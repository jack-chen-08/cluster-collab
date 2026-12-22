# SOP 执行页 · 步骤输出表单渲染（订单 2568）

会员空间平台 SOP 工作台里的「步骤执行」页面：按 S3-SOP-010 的字段格式渲染步骤输出表单，
提交时展示服务端字段级错误，并提供「跳过」「标记受阻 / 解除受阻」三个动作。渲染器是独立组件，
模板编辑器的预览页复用同一个组件（只读模式）。后端接口全部由本地 mock 提供，不依赖网络。

## 技术栈

- React 18.3.1 + TypeScript 5.6.3（严格模式）
- TDesign React 1.19.0（表单控件、Dialog、Alert、Tag、DatePicker、InputNumber）
- Vite 6.3.5 构建，Vitest 3.2.4 + Testing Library（jsdom）做单元测试

## 前置依赖

- Node.js ≥ 20（实测 v26.13.1），npm ≥ 10（实测 11.20.0）
- 无需数据库、无需后端服务、无需 Docker；mock 在本进程内存里运行
- 依赖安装源可用默认 npm registry，也可用镜像：`npm install --registry=https://registry.npmmirror.com`

## 安装与运行

仓库提交了 `package-lock.json`（lockfileVersion 3，锁定 244 条依赖记录），干净环境请用 `npm ci` 安装：

```bash
npm ci                 # 按 lockfile 精确安装（实测 193 个包，首次约 170 秒，含下载）
npm install            # 开发时也可用；它会按 package.json 更新 lockfile
npm run dev            # 开发模式，本机 5173 端口
npm run build          # 类型检查 + 生产构建，产物在 dist/
npm run preview        # 预览构建产物，默认 4173 端口
npm test               # 单元测试（vitest run）
npm run typecheck      # 只跑 tsc -b
```

`npm ci` 本机实测输出（Node v26.13.1 / npm 11.20.0，干净目录）：

```
$ npm ci
added 193 packages
NPM_CI_EXIT=0
```

`npm run build` 里已经包含 `tsc -b`，构建失败会直接报类型错误。

### 可复现性

- 依赖版本由 `package-lock.json` 锁定，`npm ci` 在空目录可直接装出同一棵依赖树（实测量见上）。
- 构建产物文件名带内容哈希（`dist/assets/index-<hash>.js`），哈希由源码与构建工具链版本共同决定，
  跨机器、跨 Node/npm 版本可能不同。本仓库只保证「同一 lockfile + 同一 Node 大版本下
  `npm ci` → `tsc -b` → `vitest run` → `npm run build` 全部成功、测试 20/20 通过」，
  不主张产物的字节或哈希一致。
- 单元测试不依赖网络：mock 接口在内存中运行，`setMockLatency(0)` 关闭人为延迟。

### 演示场景（截图与验收用）

页面通过查询参数切换初始状态，便于一张图证明一个验收点：

| URL | 场景 |
| --- | --- |
| `/?scene=default` | 10 种字段全部填好，正常态 |
| `/?scene=error` | 服务端返回字段级错误后的状态 |
| `/?scene=skip` | 跳过弹窗，原因只有 4 个字，确认按钮禁用 |
| `/?scene=block` | 受阻弹窗，原因已填、预计解除日期为空 |
| `/?scene=blocked` | 受阻态：顶部横幅 + 「解除受阻」按钮 + 表单只读 |
| `/?scene=relation` | 关联企业 combobox 展开态（输入「星」后过滤候选） |
| `/?scene=preview` | 模板编辑器预览（同一个渲染器，只读） |

## 目录结构

```
src/
  sop/form/                 步骤输出表单渲染器（可复用组件，不含页面逻辑）
    StepOutputForm.tsx      按 schema 渲染字段；mode=edit|preview、disabled、errors
    FieldControl.tsx        10 种字段类型的控件实现（relation = 可搜索单选 combobox）
    textSafety.ts           文本清洗：控制字符剔除 + maxLength 截断 + 提示文案
    useDictOptions.ts       字典接口加载 + 进程内缓存（含 clearDictCache 供测试隔离）
    SkipStepDialog.tsx      跳过弹窗 + validateSkipReason 纯函数
    BlockStepDialog.tsx     受阻弹窗 + validateBlockDraft、daysFromNow 纯函数
    BlockedBanner.tsx       受阻横幅 + 「解除受阻」按钮
    types.ts                FieldType / FieldSchema / StepSchema / FieldErrors
    index.ts                对外导出（组件、校验函数、类型）
  api/
    types.ts                SopApi 接口与各接口返回结构
    mock/fixtures.ts        演示步骤 schema、字典、企业主数据、初始值
    mock/mockApi.ts         内存版 mock 实现（含服务端字段级校验）
  pages/StepExecutionPage.tsx   执行页：状态、动作、错误回填
  preview/TemplateEditorPreview.tsx  模板编辑器：左侧字段列表 + 右侧复用渲染器
  test/setup.ts             vitest 环境（jest-dom）
scripts/capture-screenshots.mjs  用无头浏览器批量截图
docs/screenshots/          已生成的验收截图
docs/checks/               测试、构建、npm ci 复现的原始输出（tests.log / build.log / ci.log / ac-states.log）
package-lock.json          锁定依赖版本，npm ci 依据它安装
```

## 字段类型（S3-SOP-010）

| type | 控件 | 值类型 |
| --- | --- | --- |
| `text` | TDesign Input | `string` |
| `textarea` | TDesign Textarea | `string` |
| `number` | TDesign InputNumber | `number` |
| `date` | TDesign DatePicker（YYYY-MM-DD） | `string` |
| `datetime` | TDesign DatePicker（YYYY-MM-DD HH:mm） | `string` |
| `single_select` | Radio.Group，选项来自 `dictCode` 字典接口 | `string` |
| `multi_select` | Checkbox.Group，选项来自 `dictCode` 字典接口 | `string[]` |
| `attachment` | 自定义上传（mock），文件列表 + 移除 | `AttachmentItem[]` |
| `relation` | 可搜索单选 combobox：聚焦弹出候选、输入过滤、点选回填「名称 + id」、清除按钮、键盘上下 + 回车 | `RelationItem`（单值） |
| `switch` | TDesign Switch | `boolean` |

字典型字段在挂载时调用 `fetchDict(code)`，同一 `dictCode` 共享一次请求（`useDictOptions`），
接口失败时字段下方显示错误文案而不是白屏。

## 输入安全（文本类字段）

- 单行/多行文本在写入表单状态前统一过 `sanitizeText(value, maxLength, multiline)`：剔除 C0/C1 控制字符
  （多行保留换行与制表符），超出字段 `maxLength` 时按字符截断，并在字段下方给出可见提示
  「已剔除 N 个不可见控制字符」「已按字段上限 N 字截断」。
- 渲染只走 React 文本节点，全仓库无 `dangerouslySetInnerHTML`；即使服务端字符串包含
  `<img src=x onerror=alert(1)>`，文本字段只会把它当值显示，关联对象 chip 只会把它当文本节点显示，
  不会生成 `img/script/iframe` 元素（用例 `renders text payloads as inert text and never injects markup`）。
- 这是前端渲染层防御；真实后端仍应在入库前做同样的清洗与长度校验。

## mock 接口契约

`src/api/types.ts` 的 `SopApi` 是唯一接口面，真实后端接上后只要换掉 `mockApi` 的实现：

```ts
fetchDict(code)                        -> DictOption[]
fetchStepSchema(stepId)                -> StepSchema
searchRelations(objectType, keyword)   -> RelationItem[]
uploadAttachment(file)                 -> AttachmentItem   // 单文件 ≤ 10 MB
submitStep(stepId, values)             -> { ok, message, fieldErrors? }
skipStep(stepId, reason)               -> { ok, message }   // 服务端也校验 ≥ 5 字
blockStep(stepId, reason, date)        -> { ok, message, blocked?, fieldErrors? }
resolveBlock(stepId)                   -> { ok, message }
```

`fieldErrors` 以字段 key 为键，前端只负责把它渲染到对应字段下方，不做二次加工。
`setMockLatency(ms)` 可调延迟（测试里设为 0），`clearDictCache()` 用于测试间隔离字典缓存。

## 验收点与实现位置

| 验收点 | 实现 | 证据 |
| --- | --- | --- |
| 10 种字段渲染 | `FieldControl.tsx`、`StepOutputForm.tsx` | `docs/screenshots/01-step-output-all-fields.png`；`StepOutputForm.test.tsx` 断言 10 个 `data-field-type` 互不相同 |
| 服务端字段级错误显示在对应字段下方 | `StepOutputForm.tsx` 的 `FieldRow`（错误节点在控件兄弟位之后）、`StepExecutionPage.handleComplete` | `02-server-field-error.png`；`StepExecutionPage.test.tsx › shows the server field error under the matching field` |
| 跳过原因 ≥ 5 字才能提交 | `SkipStepDialog.tsx`，`validateSkipReason` + 计数器 + 禁用按钮 | `03-skip-dialog-validation.png`；`dialogs.test.tsx › keeps confirm disabled until the reason has at least five characters` |
| 受阻必须填预计解除日期 | `BlockStepDialog.tsx`，`validateBlockDraft` + 禁用按钮 | `04-block-dialog-validation.png`；`dialogs.test.tsx › keeps confirm disabled when the expected resolve date is missing` |
| 受阻后显示「解除受阻」 | `BlockedBanner.tsx` + `StepExecutionPage.handleResolve` | `05-blocked-state-resolve.png`；`StepExecutionPage.test.tsx › blocks the step and shows the resolve button` |
| 渲染器供模板编辑器复用 | `StepOutputForm` 的 `mode="preview"` | `06-template-editor-preview.png`；`TemplateEditorPreview.test.tsx` |
| 关联对象是单值选择器 | `FieldControl.tsx` 的 `RelationControl`（combobox） | `07-relation-combobox.png`；用例 `starts empty and filters relation candidates...`、`replaces the selected relation instead of appending and clears it back to empty` |
| 文本字段防注入 | `textSafety.ts` + `TextControl` | 用例 `strips control characters and enforces the field maxLength...`、`renders text payloads as inert text ...`；全仓库无 `dangerouslySetInnerHTML` |

## 截图脚本

`scripts/capture-screenshots.mjs` 用无头 Chromium 打开上面 7 个场景并保存 PNG。它不绑定本机路径：

```bash
# 先起一个静态服务
npm run build && npm run preview -- --port 4173
# 另开终端执行（BROWSER_BIN 是 Chromium/Edge/Chrome 可执行文件）
node scripts/capture-screenshots.mjs
```

可用环境变量：`PREVIEW_URL`（默认指向本机 4173 端口的预览服务）、`BROWSER_BIN`（不填则尝试系统 PATH 里的
`msedge`/`chrome`/`chromium`）、`OUT_DIR`（默认 `docs/screenshots`）。截图窗口高度按场景调整，
保证一张图能完整看到该验收点。

## 已知边界

- 附件上传是前端 mock：把 File 转成 `{ uid, name, size, mime }` 记录，不落盘也不发网络请求；
  接真实对象存储时替换 `uploadAttachment` 即可。
- 关联对象是单选 combobox，候选来自 `searchRelations(objectType, keyword)`（本机 mock 返回 6 家示例企业，
  已内置 120 ms 输入防抖）；接真实接口时需要补分页与大候选集虚拟滚动，接口已按 objectType 预留参数。
- 服务端校验用 mock 复刻了必填、金额区间、日期不得早于今天、重复提交四条规则，仅用于演示
  服务端错误回填；真实规则以后端为准。
- 数字字段用分存储（整数），页面不负责元/分换算。
- 浏览器兼容性按 TDesign 1.19 的基线（Chrome/Edge 90+、Safari 14+），未在旧版 IE 内核验证。

## 测试范围

`npm test` 覆盖：10 种字段渲染与类型集合、字典接口调用、字段错误位置、附件 mock 上传、
关联对象单选 combobox（初始为空 / 输入过滤 / 点选替换而非追加 / 清除 / 键盘选择）、
文本字段控制字符剔除与 maxLength 截断、XSS 载荷只以文本呈现、服务端错误回填与修正后清除、
跳过原因边界（4 字禁用 / 5 字可提交）、受阻弹窗两个必填项、受阻态横幅与解除受阻、
模板编辑器复用只读渲染器。