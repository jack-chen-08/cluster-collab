# SOP 模板编辑器 · 触发配置、预览、发布与 JSON 导入导出

会员空间平台「SOP 引擎与工作台」模块的模板编辑器前端（工单 S3-SOP-026）。
React 18 + TypeScript + TDesign 的工作台页面，覆盖四块：触发配置、整模板预览、发布弹窗（含版本差异）、JSON 导入导出。
所有后端接口都用 mock，不需要真实后端、数据库或任何密钥即可完整跑通。

---

## 一、依赖与运行环境

**需要什么**

- Node.js 20 或更新（本机实测 26.13.1）与 npm 10+（实测 11.20.0）
- 一个现代浏览器（Chromium / Edge / Firefox）；截图脚本自带 Chromium 路径探测

**不需要什么**

- 不需要后端服务、数据库、Redis，也不需要任何账号、令牌或密钥；页面里所有数据都来自 `src/mock/`（浏览器内 Mock Service Worker + 进程内 mock 后端两层）
- 不引用任何会向境外发送数据的第三方 SDK；不加载外部字体、CDN 或统计脚本，构建产物完全自包含
- 不含任何真实企业、客户或个人信息，示例模板与会员数据全部虚构

**装依赖**

```
npm install
```

**开发模式**

```
npm run dev
```

预期末行形如 `Local: /  ready in ...`，打开本地预览地址（默认 5173 端口）即可看到页面标题「SOP 模板编辑器 · 触发与发布」。

**生产构建 + 静态预览**

```
npm run build
npm run preview
```

`build` 会先跑 `tsc --noEmit` 再打包到 `dist/`；`preview` 默认监听 4173 端口。

**测试**

```
npm test
```

**截图取证（可选，需要先起 preview 或 dev 服务）**

```
node tools/capture-screenshots.mjs http://localhost:4173
```

脚本用一个真实 Chromium 打开页面，按用户路径点开发布弹窗、上传不合法 JSON，写出 `docs/screenshots/*.png` 与 `docs/checks/ac-states.log`。
浏览器路径按 `CHROMIUM_PATH` 环境变量 → 本机 ms-playwright 目录 → 系统 Edge 的顺序探测。

---

## 二、功能与代码位置

| 模块 | 文件 | 要点 |
| --- | --- | --- |
| 触发配置 | `src/components/sop/TriggerConfigSection.tsx` | 事件 / 定时 / 手动三选一；三份配置各存一份，切换不互相覆盖，只提交选中那份 |
| 事件条件行 | `src/components/sop/ConditionRows.tsx` | 对象 → 字段两级级联选点路径，运算符闭集 eq / ne / in / gte / lte / exists，in 走多值标签输入 |
| cron 构造器 | `src/components/sop/CronBuilder.tsx` + `src/lib/cron.ts` | 每日 / 每周 / 每月 / 自定义四种预设拼成标准 5 段表达式，自写校验覆盖段数、取值范围、`*/n`、`a-b`、`?` 只允许出现在日与周 |
| 整模板预览 | `src/components/sop/TemplatePreview.tsx` | 执行页样式只读渲染全部步骤，与执行页共用 `StepReadonly`，顶部标注「预览（未保存）」 |
| 发布弹窗 | `src/components/sop/PublishDialog.tsx` | release_notes 必填；版本差异按新增 → 删除 → 修改固定顺序分组，修改项做字段级左右对照 |
| 版本差异算法 | `src/lib/template-diff.ts` | 优先按 step_key 配对，避免中间插入一步导致后面全部误判为「修改」；无 key 时按序号配对 |
| JSON 导入导出 | `src/components/sop/JsonIO.tsx` | 导出走稳定序列化；导入先本地解析与结构校验，再叠加服务端 sop-lint，错误与警告分两组全量列出 |
| 序列化与校验 | `src/lib/sop-json.ts` | 导出文档固定顶层键序、步骤按序号排序、键递归排序，保证同内容两次导出字节一致 |
| 接口客户端 | `src/api/sop.ts` | 九个接口的契约写在文件头部；MSW 不可用时自动回落进程内 mock |
| mock | `src/mock/` | 事件目录 8 条、业务对象 3 个、命名查询 4 条、已发布 v1 与草稿 v2 两份模板、一份故意写错的导入样本 |

### 接口契约（对接后端时改这里）

```
GET  /api/sop/event-catalog                  -> { items: [{ event_type, label, group, description }] }
GET  /api/sop/business-objects               -> { items: [{ object, label, fields: [{ field, label, type, options? }] }] }
GET  /api/sop/named-queries                  -> { items: [{ key, label, description, sql_summary }] }
GET  /api/sop/templates/{id}                 -> TemplateRecord（含 published_version 与 template）
GET  /api/sop/templates/{id}/published       -> { published_version, template }
POST /api/sop/templates/diff    { template } -> { from_version, to_version, added[], removed[], modified[] }
POST /api/sop/templates/dry-run { trigger }  -> { matched_count, resolved_filter, sample[], generated_at }
POST /api/sop/templates/lint    { template } -> { errors:[{path,code,message}], warnings:[...] }
POST /api/sop/templates/{id}/publish { release_notes, template } -> { published_version, published_at, ... }
```

对接真实后端时只需要两件事：把 `src/api/sop.ts` 顶部的 `BASE_URL` 指向真实服务（或设 `VITE_SOP_API_BASE` 环境变量），再把 `src/main.tsx` 里的 `VITE_ENABLE_MSW` 设成 `false` 关掉 mock。组件层不需要改动。

模板 JSON 的顶层结构固定为 `schema_version / meta / trigger / steps / output_schema`；步骤字段为 `seq / step_key / title / assignee_role / estimated_minutes / outputs / description`。

### sop-lint 错误码

| 码 | 含义 |
| --- | --- |
| META_KEY_EMPTY / META_KEY_FORMAT | 模板标识为空或不符合小写字母数字下划线 |
| META_NAME_EMPTY | 模板名称为空 |
| META_OWNER_EMPTY（警告） | 未指定负责人角色 |
| STEPS_EMPTY / STEPS_NOT_ARRAY / STEPS_TOO_MANY（警告） | 步骤数组为空、类型错、超过 50 条 |
| STEP_SEQ_INVALID / STEP_SEQ_DUPLICATE | 步骤序号非正整数或重复 |
| STEP_KEY_EMPTY / STEP_KEY_DUPLICATE | 步骤标识为空或重复 |
| STEP_TITLE_EMPTY / STEP_ASSIGNEE_EMPTY | 步骤标题或负责人角色为空 |
| STEP_DURATION_UNSET（警告） | 未填预计时长 |
| STEP_OUTPUT_EMPTY（警告） | 该步骤未声明输出字段 |
| OUTPUT_NOT_DECLARED（警告） | 输出字段未在 output_schema 中声明 |
| TRIGGER_KIND_INVALID | 触发方式不在 event / schedule / manual 内 |
| EVENT_TYPE_EMPTY / EVENT_OBJECT_EMPTY | 事件触发缺事件类型或业务对象 |
| CONDITION_PATH_EMPTY / CONDITION_IN_NOT_LIST | 条件行路径为空，或 in 运算符取值不是列表 |
| CRON_INVALID | 定时触发的 cron 不合法 |
| NAMED_QUERY_EMPTY（警告） | 未选命名查询 |
| SCHEMA_VERSION_UNSUPPORTED | schema_version 不是 sop.template/1.0（服务端规则） |
| CATEGORY_UNKNOWN（警告） | 分类不在平台登记的模板分类中（服务端规则） |
| STEPS_TOTAL_TOO_LONG（警告） | 全部步骤合计超过 480 分钟（服务端规则） |
| JSON_PARSE_ERROR / FILE_TOO_LARGE / FILE_READ_ERROR | 上传文件层面的问题 |

---

## 三、逐条复现步骤与验收证据

### AC1 release_notes 为空时发布按钮不可用（单元测试）

1. 打开页面，点右上角「发布」
2. 弹窗底部「确认发布」按钮在输入框为空时为禁用态（灰色、带 disabled 属性），下方显示「请填写本次发布说明」
3. 只输入空格仍然禁用；输入任意一个非空白字符后按钮变可用（`npm test` 中 `tests/publish-dialog.test.tsx` 覆盖空串、纯空格、纯换行、清除后回退四种情形）

判定谓词只有一处：`src/components/sop/PublishDialog.tsx` 的 `isReleaseNotesValid(notes) => notes.trim().length >= 1`，按钮的 `disabled={!notesValid}` 与单测断言的是同一个函数。

证据：`docs/checks/vitest.log`（`tests/publish-dialog.test.tsx` 6 条用例通过）、`docs/checks/ac-states.log` 中 AC1 四行状态项、截图 `docs/screenshots/ac1-publish-notes-filled.png`。

### AC2 发布弹窗中的版本差异展示（截图）

1. 打开页面，点「发布」
2. 弹窗上半部「版本差异」区固定按 新增 → 删除 → 修改 三组展示；修改组内每步一张字段级对照表，上一版本列是红色删除线，当前版本列是绿色高亮
3. 顶部汇总标签给出「新增 1 / 删除 1 / 修改 2」，右侧写明对比基线 v1 → 待发布版本 v2

证据截图：`docs/screenshots/ac2-publish-dialog-version-diff.png`（真实 Chromium 渲染，1360×960 视口、2 倍像素密度）。同一次捕获写下的机器可读状态：`docs/checks/ac-states.log` 中 AC2 六行，实测值分别为「包含季度会员价值复盘」「包含入会 30 天回访」「2 张字段对照表」「4 个 del 元素」「4 个 ins 元素」。

### AC3 导入不合法文件时页面列出全部错误（截图）

1. 页面最下方「JSON 导入导出」卡片，点「选择 JSON 文件导入」
2. 选仓库里的 `samples/broken-member-onboarding.json`
3. 页面显示「校验未通过，导入已阻止」，下面分两组全量列出：错误 11 条、警告 8 条，每条含 JSON 路径、错误码与中文说明；末尾写明「共 11 条错误、8 条警告，全部列出、未截断」

证据截图：`docs/screenshots/ac3-import-error-list.png`（整页）、`docs/screenshots/ac3-import-error-list-crop.png`（错误列表区域放大）。机器可读状态在 `docs/checks/ac-states.log` 的 AC3 五行，条目数与 `sop-lint` 返回值逐一对齐。

### AC4 导出后再导入的模板内容一致（测试）

1. 点「导出 JSON」得到 `sop-member_onboarding-v1.json`；点「校验往返一致」在页面上直接算出结论
2. `npm test` 里 `tests/sop-json.test.ts` 对四份样本做 导出 → 导入 → 再导出 的深比较，四份全部一致
3. 覆盖形态：含中文的多步骤模板、编辑器改动版、含 null 与空串可选字段、outputs 为空数组

往返一致性靠三条规则保证：顶层键固定顺序、步骤按 seq 排序、对象键递归排序（`src/lib/stable-json.ts`）；测试除字符串相等外还做了一次结构化 `toEqual` 深比较，避免「只有序列化碰巧相等、结构已经走样」的假通过。

---

## 四、实测数字（原始输出见 docs/checks/）

| 项目 | 命令 | 结果 |
| --- | --- | --- |
| 依赖安装 | `npm install` | 259 个包，无 peer 冲突，退出码 0 |
| 类型检查 | `npx tsc --noEmit` | 退出码 0，无诊断输出；日志 `docs/checks/tsc.log` |
| 单元与组件测试 | `npx vitest run` | 7 个测试文件、50 条用例全部通过，退出码 0；日志 `docs/checks/vitest.log` |
| 生产构建 | `npx vite build` | 4112 个模块，产物 1.2 MB（JS 719778 + 278584 字节，CSS 233117 字节），退出码 0；日志 `docs/checks/build.log` |
| 截图 | `node tools/capture-screenshots.mjs` | 6 张 PNG，浏览器控制台 0 条错误；日志 `docs/checks/screenshots.log` |

测试文件与用例分布：`tests/cron.test.ts` 11 条、`tests/sop-json.test.ts` 14 条、`tests/template-diff.test.ts` 6 条、`tests/stable-json.test.ts` 3 条、`tests/publish-dialog.test.tsx` 6 条、`tests/import-errors.test.tsx` 6 条、`tests/trigger-config.test.tsx` 4 条。

---

## 五、目录

```
src/components/sop/   触发配置、cron 构造器、条件行、预览、发布弹窗、导入导出、页面壳
src/lib/              稳定序列化、cron 解析与校验、步骤差异
src/mock/             虚构数据、进程内 mock 后端、MSW handlers
src/api/              接口客户端与契约注释
tests/                单元与组件测试
tools/                截图取证脚本
samples/              可直接拖进导入框的两份 JSON 样本（一份合法、一份故意写错）
docs/screenshots/     AC2 / AC3 等真实截图
docs/checks/          ac-states.log、tsc/vitest/build/screenshots 日志
```

## 六、已知边界

- 版本差异与发布走 mock 接口，发布成功只返回回执并在页面提示，不写任何持久化存储；接真实后端时由发布接口负责落库与版本号递增。
- 编辑器只覆盖本单范围的触发与发布区，步骤正文编辑、执行页本身属于其他工单，预览用共享的 `StepReadonly` 组件保证观感一致。
- 定时触发的「每日/每月」在短月缺日时按平台执行器的既有策略顺延，本单只负责表达式构造与校验，不实现调度器。
