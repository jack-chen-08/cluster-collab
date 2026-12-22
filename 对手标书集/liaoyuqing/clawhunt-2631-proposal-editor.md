# 招商方案书编辑页（S5-SAI-041 交付）

会员空间平台「招商 AI」模块下的工作台页面 `/workbench/proposals/:id`：左侧 9 章目录，中间章节编辑区，支持章节重写、锁定、历史版本左右对比、来源卡片与待核实清单。

- 技术栈：React 18 + TypeScript 5 + TDesign React 1.19 + Vite 7（工作台前端框架 S2-WB 未就绪，本仓库以 mock 接口先行，对接点见文末）
- 数据：**全部为虚构演示数据**，不含任何真实个人信息、企业信息或凭据
- 截图：`screenshots/` 下 4 张状态图 + 2 张交互证据图
- 测试结果原始输出：`reports/`

## 一、环境要求

| 项 | 版本 |
| --- | --- |
| Node.js | ≥ 20（实测 v26.13.1） |
| npm | ≥ 10（实测 11.20.0） |
| 浏览器（仅截图脚本用） | 本机 Edge 或 Chrome，也可用 `CHROME_PATH` 指定 |

## 二、安装与运行

```bash
npm install          # 安装依赖
npm run dev          # 开发模式，默认 http://localhost:5173
npm run build        # 类型检查 + 生产构建，产物在 dist/
npx vite preview --port 4673 --strictPort   # 预览构建产物（截图脚本默认连这个端口）
```

打开页面后，顶部「演示状态」可切换 4 种状态：生成中 / 部分失败 / 待复核 / 已通过。

## 三、测试（AC2 / AC3 / AC4 的判定依据）

```bash
npm run typecheck    # tsc --noEmit，应输出空并无报错
npm test             # vitest run，23 个用例
```

预期输出（实测，见 `reports/vitest.txt`）：

```
 Test Files  5 passed (5)
      Tests  23 passed (23)
```

| 测试文件 | 覆盖的验收标准 | 用例数 |
| --- | --- | --- |
| `tests/diff.test.ts` | AC4 版本对比对两段虚构文本正确标出新增与删除 | 6 |
| `tests/locked-chapter.test.tsx` | AC2 已锁定章节「按要求重写」按钮禁用 | 3 |
| `tests/submit-review.test.tsx` | AC3 仍有未核实条目时「提交复核」禁用并显示剩余数量 | 6 |
| `tests/version-compare.test.tsx` | AC4 的界面层：左栏标删除、右栏标新增并给三段统计 | 4 |
| `tests/richtext.test.ts` | 富文本只允许段落 / 列表 / 加粗（表格与图片被剥离） | 4 |

> 注：TDesign 的 `Button` 渲染为 `<div role="button">`，禁用态用 `t-is-disabled` 类 + `aria-disabled="true"` 表达，没有原生 `disabled` 属性。因此 `tests/setup.ts` 注册了自定义断言 `toBeDisabledLike()`，同时接受原生 `disabled` 与 `aria-disabled="true"`。

## 四、截图（AC1 的证据）

```bash
npm run build
npx vite preview --port 4673 --strictPort   # 另开一个终端
node scripts/screenshots.mjs
```

脚本会写 `screenshots/*.png` 与 `reports/screenshots.json`。实测输出：

```
screenshots/1-draft.png | 状态=草稿生成中 | 未核实条目 7 条 | 提交复核禁用=true | 重写禁用=true | 失败章节重试按钮=false | 水印=true
screenshots/2-partial-failed.png | 状态=部分章节失败 | 未核实条目 7 条 | 提交复核禁用=true | 重写禁用=false | 失败章节重试按钮=true | 水印=true
screenshots/3-review-pending.png | 状态=待复核 | 未核实条目 7 条 | 提交复核禁用=true | 重写禁用=false | 失败章节重试按钮=false | 水印=true
screenshots/4-approved.png | 状态=复核已通过 | 未核实条目 0 条 | 提交复核禁用=true（已通过，无复核可提） | 重写禁用=true（整份方案只读） | 失败章节重试按钮=false | 水印=true
screenshots/5-locked-chapter.png | 锁定前重写禁用=false | 锁定后重写禁用=true | 已锁定标签=true
screenshots/6-version-compare.png | 删除片段=1 | 新增片段=6 | 新增 40 字 删除 2 字 未变 65 字
```

| 文件 | 说明 |
| --- | --- |
| `screenshots/1-draft.png` | 生成中：第 5 章生成中骨架，全页「草稿·仅内部」水印 |
| `screenshots/2-partial-failed.png` | 部分失败：第 4 章红色失败提示 + 独立「重试本章」按钮 |
| `screenshots/3-review-pending.png` | 待复核：顶部「未核实条目 7 条」，「提交复核」禁用 |
| `screenshots/4-approved.png` | 已通过：未核实 0 条，章节全部置为只读 |
| `screenshots/5-locked-chapter.png` | 锁定第 2 章后「按要求重写」变禁用 |
| `screenshots/6-version-compare.png` | 历史版本左右对比，左栏标删除（红底删除线）右栏标新增（绿底） |

## 五、目录结构

```
src/
  domain/
    types.ts        数据模型（章节、填充方式、状态、引用、待核实条目、版本）
    gating.ts       canRewrite / evaluateSubmitGate 等派生判定
    diff.ts         字符级 LCS diff（纯函数，无 DOM 依赖）
    richtext.ts     富文本白名单：textToBlocks / sanitizeHtml / blocksToHtml
  api/
    mockData.ts     4 种状态的虚构演示数据
    mockProposalApi.ts  ProposalApi 接口与内存 mock 实现
  components/
    ChapterList.tsx     左侧 9 章目录（填充方式图标 + 状态徽标 + 待核实数）
    ChapterEditor.tsx   章节编辑区（富文本、重写、锁定、历史版本、失败重试）
    VersionCompare.tsx  左右对比组件
    ClaimChecklist.tsx  待核实清单（勾选已核实 / 删除该表述）
    CitedRefCards.tsx   来源卡片 + 原文抽屉
  pages/ProposalEditorPage.tsx  页面装配与状态管理
tests/             vitest 用例
screenshots/       4 种状态 + 2 张交互证据截图
reports/           测试、类型检查、构建、截图的原始输出
scripts/           截图脚本
```

## 六、页面行为要点（与需求的逐条对应）

1. **9 章目录**：每章有填充方式图标（AI / 程序 / 固定 / 人工）与状态（生成中 / 已生成 / 失败 / 已锁定 / 待填写），待核实条数以角标显示。
2. **AI 章节富文本**：`contentEditable` + 工具栏（加粗 / 无序列表 / 有序列表），粘贴走 `sanitizeHtml` 白名单，表格、图片、iframe、颜色与字体一律被剥离；模型层只有 `paragraph` 与 `bullets` 两种块，**表格与图片没有对应类型，不可能被保存**。
3. **来源卡片**：每章下方列出 `citedRefs`，点击在抽屉中查看素材原文。
4. **待核实清单**：`claims_needing_check` 每条要么勾选「已核实」，要么「删除该表述」。
5. **程序章节**（第 3 章）只读并带「程序生成」标签；**第 7 章报价表**只读，报价单未审批时显示占位文案。
6. **每章操作**：「按要求重写」（弹窗输入改写要求，`maxlength=200`，超过 200 字或为空时确认按钮禁用）、「锁定本章」（锁定后编辑与重写均禁用）、「查看历史版本」（左右对比）。
7. **顶部状态**：整份方案复核状态 + 未核实条目总数；仍有未核实条目或必填人工章节（第 8 章）未填写时「提交复核」禁用，并直接显示剩余数量与原因。
8. **水印**：「草稿 · 仅内部」覆盖全页，`pointer-events: none`，不拦截任何交互。
9. **4 种状态**：生成中 / 部分失败 / 待复核 / 已通过，通过顶部「演示状态」切换。

## 七、后端对接点（S2-WB 未就绪，先用 mock）

页面只依赖 `src/api/mockProposalApi.ts` 导出的 `ProposalApi` 接口，实现同一个接口即可替换 mock：

| 方法 | 建议的 REST 端点 | 说明 |
| --- | --- | --- |
| `loadProposal(id)` | `GET /api/v1/workbench/proposals/{id}` | 返回 `ProposalDoc` |
| `rewriteChapter(id, {chapterId, instruction})` | `POST .../chapters/{chapterId}/rewrite` | 返回更新后的章节；已锁定章节服务端应返回 409 |
| `retryChapter(id, chapterId)` | `POST .../chapters/{chapterId}/retry` | 失败章节单独重试 |
| `toggleLock(id, chapterId)` | `PATCH .../chapters/{chapterId}` body `{status:"locked"}` | 锁定 / 解锁 |
| `saveChapterBlocks(id, chapterId, blocks)` | `PUT .../chapters/{chapterId}/blocks` | 保存富文本块；服务端需再校验白名单 |
| `setClaimVerified` / `removeClaim` | `PATCH/DELETE .../chapters/{chapterId}/claims/{claimId}` | 待核实条目 |
| `submitReview(id)` | `POST .../proposals/{id}/review` | 服务端必须重新校验：未核实条目为 0 且必填人工章节非空 |

字段与后端约定：业务表统一带 `id(UUID) / org_id / site_id / created_at / created_by / updated_at / deleted_at`；本页展示层不落库，写入由后端补全这些列；金额以「分」为单位存整数（第 7 章报价表按此口径展示）。

## 八、已知边界（如实说明）

- 本仓库是**前端页面 + mock 接口**，不含后端实现；真实生成质量取决于后端 AI 管线与素材库。
- `document.execCommand` 已被标记废弃，但仍是浏览器原生富文本编辑的唯一可用入口；保存链路经过 `sanitizeHtml` 白名单，因此废弃 API 不会带来内容安全风险。若后续需要更强编辑器，可在不改数据模型的前提下替换 `ChapterEditor` 内的编辑区。
- 版本对比为**字符级 LCS**，适用于中文短段落；单章正文超过 5000 字符时对比会略慢（当前演示数据远低于该量级）。
- 富文本编辑区的加粗在纯文本回填时以 `**` 标记表示（仅用于内部往返，界面渲染为真实 `<strong>`）。

## 九、许可

本仓库仅用于该工单的交付验收，演示数据均为虚构。
