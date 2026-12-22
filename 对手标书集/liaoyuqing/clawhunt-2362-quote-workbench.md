# 金句候选挑选与金句卡预览面板（工单 2362 交付）

会员空间平台 · 个人 IP 内容助手的工作台页面：从访谈转写里挑选 3–5 条金句、按区间听原声、查看前后各 2 段上下文、对入选金句做轻微文字修改，并在右侧用 4 个模板实时预览金句卡；未审核的预览带「草稿」水印，审核通过后可批量渲染 PNG 并打包为 zip 下载。

页面路由：`/workbench/ip/projects/{projectId}/quotes`（演示项目 `prj-2026-001`）。

## 技术栈

- React 18 + TypeScript（strict）+ Vite 7
- TDesign React 1.19（组件与图标）
- Vitest 3 + jsdom + Testing Library（单元与页面级测试）
- JSZip（批量 PNG 打包）、Canvas 2D（1080×1440 金句卡渲染）
- playwright-core（仅用于生成本仓库的截图与录屏证据，不是运行时依赖）

接口全部由 `src/api/mockApi.ts` 的 mock 实现提供，没有外部服务依赖，也没有任何真实企业或个人信息；示例访谈内容与人物均为虚构。

## 安装与运行

```bash
npm install
npm run dev        # 本地开发，打开终端提示的地址 + 页面路由
npm run build      # 类型检查（tsc --noEmit）+ 生产构建到 dist/
npm run preview    # 预览构建产物
```

## 测试

```bash
npm test           # vitest run，11 个测试文件 / 76 个用例
npm run typecheck  # tsc --noEmit
```

实跑结果（完整输出见 `docs/checks/test-run.log`，日志首行的工作目录已替换为 `<repo>`，其余为原始输出）：

```
 Test Files  11 passed (11)
      Tests  76 passed (76)
   Duration  47.51s
```

测试分布：

| 文件 | 覆盖点 |
| --- | --- |
| `src/lib/selection.test.ts` | 3–5 条判据、边界值、非整数、第 6 条拒绝、取消、敏感标记剔除、人工修改判定 |
| `src/lib/rangePlayer.test.ts` | 播放起点=startMs、区间内推进、越过 endMs 暂停并夹紧、切换、停止、日志 |
| `src/lib/quoteArchive.test.ts` | zip 文件名、卡片文件名、manifest 内容、PNG 条数 |
| `src/api/mockApi.test.ts` | 工作台/上下文/提交/审核接口与错误码 |
| `src/App.test.tsx` | 路由解析（合法/非法路由） |
| `src/components/SubmitBar.test.tsx` | 提交按钮可用性与文案 |
| `src/pages/QuoteWorkbenchPage.selection.test.tsx` | AC1 页面级：0/2 条不可用、3/4/5 条可用、第 6 条被拒 |
| `src/pages/QuoteWorkbenchPage.sensitive.test.tsx` | AC2：pending / remove 置灰、复选框禁用、点击无效 |
| `src/pages/QuoteWorkbenchPage.preview.test.tsx` | AC3：草稿水印、审核后水印消失、批量下载按钮出现/禁用条件、模板切换 |
| `src/pages/QuoteWorkbenchPage.audio.test.tsx` | AC4：起点跳转、区间推进、终点夹紧、切换、重复点击停止 |
| `src/pages/QuoteWorkbenchPage.editSubmit.test.tsx` | 上下文展开 2 段、人工修改标注、还原、提交弹窗 |

## 验收标准对照

| 验收标准 | 实现 | 证据 |
| --- | --- | --- |
| AC1 入选少于 3 或多于 5 条时提交按钮不可用（单元测试） | `src/lib/selection.ts` 的 `canSubmitSelection`；`SubmitBar` 与页面 `handleSubmit` 双重校验 | `src/lib/selection.test.ts`、`src/pages/QuoteWorkbenchPage.selection.test.tsx`（`npm test` 通过）；`docs/screenshots/06-ac1-selection-ready.png` |
| AC2 敏感 pending 候选置灰且不可勾选（截图） | `isSelectable` 判定，卡片加 `candidate--muted`、`data-selectable=false`，复选框 `disabled` | `docs/screenshots/02-ac2-sensitive-muted.png`（q-005 pending、q-007 remove 均已置灰） |
| AC3 未审核带草稿水印、审核通过后出现批量下载（截图） | `CardPreview` 水印层（12 个「草稿」单元）；审核通过后水印移除、`batch-download` 按钮出现 | `docs/screenshots/03-ac3-draft-watermark.png`、`docs/screenshots/07-ac3-approved-batch-download.png` |
| AC4 「听原声」只播放该金句起止区间（录屏） | `RangePlaybackController`：播放前 `currentTime = startMs/1000`，60ms 轮询越界即 `pause()` 并夹到 endMs | `docs/recordings/ac4-audio-range-recording.mp4`；`docs/screenshots/04-ac4-audio-range-playing.png`、`05-ac4-audio-switch.png` |

## 证据复现

截图与录屏由 `scripts/capture-evidence.mjs` 驱动本机 Playwright Chromium 生成，脚本同时把实测值写入 `docs/checks/evidence-run.json`：

```bash
npm run build
# 另开终端启动预览服务器，把终端打印的地址记下来
npx vite preview --port 4318 --strictPort
# 在仓库根目录执行（BASE_URL 为上面打印的地址）
$env:BASE_URL='<上一步打印的地址>'; npm run evidence
```

脚本会：勾选前先断言敏感候选不可选 → 播放 q-001 并采样播放头 → 切换到 q-003 验证跳转 → 再点一次停止 → 勾选 3 条验证提交按钮 → 审核通过后验证水印消失与批量下载可用，并输出 7 张 PNG（1440×900 视口、2 倍缩放，均不小于 1280×800）与 1 段 MP4 录屏。

`docs/checks/evidence-run.json` 中的关键实测值（同一脚本每次运行会重新采样）：

```json
"ac4": { "audioTimeAfterPlayMs": 72000, "playbackRangeText": "01:12.0 – 01:29.0（17,000 ms）", "switchAudioTimeMs": 220491 }
"ac3": { "watermarkCellsBefore": 12, "batchButtonBeforeApprove": 0, "watermarkAfterApprove": 0, "batchButtonEnabledAfterApprove": true }
"ac2": { "pendingCheckboxDisabled": true, "removeCheckboxDisabled": true }
```

## 目录结构

```
src/api/         类型与 mock 接口
src/components/  候选卡、上下文、模板选择、预览卡、播放监控、提交条
src/lib/         选择规则、区间播放器、模板、卡片渲染、zip 打包、格式化
src/mocks/       虚构访谈转写与 8 条候选金句
src/pages/       工作台页面及其按验收标准拆分的测试
scripts/         证据采集脚本（截图 + 录屏 + 实测值）
docs/screenshots、docs/recordings、docs/checks  交付证据
```

## 已知边界与取舍

- 接口为 mock：数据在内存中，刷新页面即重置；审核通过、提交入选都只影响当前会话。
- 原声为 600 秒静音占位音轨（`public/mock-media/interview-mock.mp3`），仅用于验证区间播放行为，不含真实人声。
- 「听原声」依赖浏览器音频解码与自动播放策略；被策略拒绝时播放头停在 startMs 并在界面提示，不会越界播放。
- 上下文固定展开前后各 2 段（首段金句实际只有 1 段前置），与需求一致。
- 批量渲染在浏览器端用 Canvas 2D 逐张生成 PNG 再打包 zip，金句文字较长时按卡片宽度自动换行并截断，未做分页。
