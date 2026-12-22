# 会员空间平台 · 工作台：章节时间轴与节目介绍编辑面板

面向「个人 IP 内容助手」工作台的节目介绍（show notes）编辑页：左栏维护章节时间轴，右栏维护标题候选、节目简介、嘉宾介绍、本期要点，顶部是审核状态与转写稿过期提示，底栏只提供人工保存、重新生成、历史版本、提交复核四类动作。**页面不提供任何直接对外发布或发送的入口**，对外发布由平台侧流程完成。

演示数据全部为虚构内容（虚构嘉宾、虚构公司、虚构节目），不含任何真实个人信息或企业信息。

## 技术栈

- React 18.3 + TypeScript 5.6 + Vite 5
- TDesign React 1.19（表单、抽屉、对话框、消息提示）
- 路由：react-router-dom 6（`/workbench/ip/projects/:projectId/show-notes`）
- 测试：Vitest 2 + Testing Library + jsdom
- 截图：Playwright 1.61（Chromium headless）
- 数据层：内存 mock（`src/mock`、`src/api`），接口形状与真实后端一致，替换实现即可接后端

## 环境要求

- Node.js 20 及以上（本仓库在 Node 26.13 上验证）
- npm 10 及以上
- 首次执行 `npx playwright install chromium` 安装截图用浏览器（已安装可跳过）

## 运行

```bash
npm install
npm run dev      # 开发服务器 http://localhost:5183
npm run build    # 先 tsc --noEmit 类型检查，再 vite build 产出 dist/
npm run preview  # 预览构建产物 http://localhost:5184
```

打开 <http://localhost:5183/workbench/ip/projects> 是项目列表，点击任一卡片进入编辑页；也可以直接访问：

| 路由 | 审核状态 | 演示要点 |
| --- | --- | --- |
| `/workbench/ip/projects/ip-2026-101/show-notes` | 草稿 draft | 转写稿已更新（is_stale）警示、嘉宾待确认、可编辑 |
| `/workbench/ip/projects/ip-2026-102/show-notes` | 审核中 in_review | 只读锁定、嘉宾已确认 |
| `/workbench/ip/projects/ip-2026-103/show-notes` | 已通过 approved | 只读锁定 |
| `/workbench/ip/projects/ip-2026-104/show-notes` | 已驳回 rejected | 驳回意见、嘉宾有修改意见、可再次编辑 |

## 测试与自检

```bash
npm test                  # vitest run：时间码解析、表单校验、接口状态流转、页面交互
npm run check:no-publish  # 源码扫描：确认工作台代码里没有发布/发送类入口与外呼请求
npm run shots             # 起 preview 服务，用 Chromium 真实渲染截图并写 docs/checks/ac-states.log
```

`npm run check:no-publish` 支持 `--self-test`：先对内置的反向样例（含「一键发布」文案与 `fetch(` 调用）断言能命中，再扫描 `src`，用于证明规则确实会变红而不是永远返回 0。

## 功能与校验规则

左栏章节时间轴：

- 起始时间支持 `mm:ss` 与 `hh:mm:ss`；秒必须两位且 00-59，分钟在 `mm:ss` 下必须小于 60，小时 00-99。
- 章节按输入顺序必须严格递增，与「上一条能成功解析的时间」比较；格式错、不递增都在输入时即时提示，并把该行标红。
- 章节标题上限 20 字、章节摘要上限 60 字，均有「已用 / 上限」计数，超限标红。
- 可增删章节，最少保留 1 个；新增章节的起始时间自动取最后一个可解析时间 + 3 分钟。
- 点击章节右侧「试听」会跳到该时间点播放原音；本仓库用 WebAudio 提示音模拟（见「已知限制」）。

右栏节目介绍：

- 3 个标题候选单选，可各自改写后选中，选中即作为本期标题。
- 节目简介 120-300 字，低于下限或超出上限时计数标红且保存/提交不可用。
- 嘉宾介绍上限 80 字。
- 本期要点 3-5 条，支持新增、删除、上移、下移。
- 右侧时间轴预览由章节自动生成，只读，随章节变化实时更新。

顶部状态与底栏动作：

- 审核状态徽标：草稿 / 审核中 / 已通过 / 已驳回；驳回时展示驳回意见。
- `is_stale` 为真时展示「转写稿已修改，建议重新生成」警示与转写稿更新时间。
- 嘉宾确认状态：待嘉宾确认 / 嘉宾已确认 / 嘉宾有修改意见，并附说明。
- 底栏：保存人工版本（脏数据才可点）、带说明重新生成（说明 ≤200 字）、历史版本与差异（抽屉内逐字段对比，可切换版本）、提交复核。
- 审核中与已通过的记录只读；提交复核后状态转为审核中。

## 数据与接口

页面只依赖 `src/api/types.ts` 中的 `ShowNotesApi`：

```ts
listProjects(): Promise<ProjectSummary[]>
getShowNotes(projectId: string): Promise<ShowNotes>
listVersions(projectId: string): Promise<VersionRecord[]>
saveManualVersion(projectId: string, draft: ShowNotesDraft): Promise<ShowNotes>
regenerate(projectId: string, note: string): Promise<ShowNotes>
submitForReview(projectId: string, draft: ShowNotesDraft): Promise<ShowNotes>
```

`src/api/index.ts` 的 `createShowNotesApi()` 默认返回 `MockShowNotesApi`（内存 Map、80-320ms 模拟延迟、按审核状态拒绝写入）。接真实后端时，在同一位置换成一个调用 HTTP 的实现即可，页面与组件无需改动；mock 里 `regenerate` 用预置的「重新生成结果」模拟 AI 产出，并把 `is_stale` 复位。

版本历史：每次保存、重新生成、提交复核都会追加一条 `VersionRecord` 快照，历史抽屉按 `version` 倒序列出，选中任意一条即可与当前内容逐字段对比（标题、简介、嘉宾介绍、本期要点、章节时间轴）。

## 目录结构

```
src/
  api/            # ShowNotesApi 契约、内存 mock、单例
  components/     # 状态条、章节编辑、介绍编辑、时间轴预览、底栏、历史抽屉、重生成对话框、试听条
  hooks/          # useShowNotes（加载/校验/脏数据/动作）、useAudioPreview（试听）
  lib/            # 时间码解析、表单校验、草稿转换、字符级 diff、格式化
  mock/           # 4 个虚构项目与版本历史种子数据
  pages/          # 项目列表页、节目介绍工作台页
  styles/         # 全局样式
tests/            # 时间码、校验、接口、页面四组用例
scripts/          # capture.mjs 截图取证、check-no-publish.mjs 发布入口扫描
docs/
  screenshots/    # Chromium 真实渲染截图
  checks/         # ac-states.log：每条 AC 的状态项/期望值/实测值/证据文件
```

## 证据

`npm test`（真实输出摘录）：

```
 ✓ tests/page.test.tsx (4 tests) 1522ms
 Test Files  4 passed (4)
      Tests  19 passed (19)
   Duration  54.24s
```

`npm run shots` 会写 10 张截图与 `docs/checks/ac-states.log`，日志每行固定字段：AC、状态项、期望值、实测值、证据文件。

| 截图 | 内容 |
| --- | --- |
| `01-draft-stale.png` | 草稿状态 + 转写稿过期警示 + 嘉宾待确认 |
| `02-in-review.png` | 审核中，只读锁定 |
| `03-approved.png` | 已通过 |
| `04-rejected.png` | 已驳回，含驳回意见与嘉宾修改意见 |
| `05-intro-over-300.png` | 简介 301 字，计数标红、保存不可用 |
| `06-chapter-time-non-increasing.png` | 第二章时间等于第一章，行内报错 |
| `07-no-publish-buttons.png` | 页面按钮清单，无发布/发送入口 |
| `08-history-diff.png` | 历史版本与逐字段差异 |
| `09-regenerate-dialog.png` | 带说明重新生成对话框（说明计数） |
| `10-project-list.png` | 四个演示项目列表 |

## 已知限制

- 试听用 WebAudio 发出 1 秒提示音表示「跳到该章节时间点」，仓库不包含真实音轨；接入真实播放器时替换 `src/hooks/useAudioPreview.ts` 的实现即可。
- 数据仅存在内存，刷新页面即回到种子数据；真实后端的持久化、权限与审核流转不在本仓库范围内。
- 重新生成由预置的候选内容模拟，不调用任何模型服务。
