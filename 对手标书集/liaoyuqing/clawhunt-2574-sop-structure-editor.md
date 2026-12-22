# SOP 模板编辑器 · 阶段与步骤结构编辑（工单 2574）

会员空间平台 SOP 工作台的 `/sop/templates/:id/edit` **结构编辑区**。范围严格按工单：
阶段增删改、步骤增删、阶段内与跨阶段拖拽排序、前置依赖成环禁用、30 秒草稿自动保存、
未保存离开确认、已发布版本只读并提供「基于此版本新建草稿」。接口用 mock。

技术栈：React 18 + TypeScript 5.6 + Vite 5 + Vitest 2（jsdom + Testing Library），
组件库按订单【统一技术约定】使用 **TDesign React**（`tdesign-react` 1.19.0 + `tdesign-icons-react`）；
拖拽落点与成环判定是自写纯函数，不依赖拖拽库。

## 运行

```bash
npm ci             # 干净环境按 package-lock 安装（已验证 exit 0）
npm install        # 或直接安装
npm run dev        # 本地 5199 端口
npm test           # vitest run
npm run typecheck  # tsc --noEmit
npm run build      # tsc --noEmit && vite build
```

打开页面后地址栏 `#tpl-onboarding-2026` 是可编辑草稿，`#tpl-site-visit-2026` 是已发布只读模板。

## 目录

```
src/
  components/StageEditor/         阶段列表（TDesign List / Input / Button）：改名、删除非空二次确认、拖拽排序
  components/StepEditor/          步骤列表（TDesign List / Input / Button）：新增、删除、阶段内与跨阶段拖拽排序
  components/DependencySelector/  前置依赖（TDesign Checkbox）：会成环的候选 disabled 并标注原因
  components/DraftAutosave/       保存状态条（TDesign Tag / Button）
  components/PublishedReadonly/   已发布只读横幅 + 「基于此版本新建草稿」（TDesign Button）
  components/ConfirmDialog.tsx    二次确认框（TDesign Dialog），删除非空阶段与离开页面共用
  hooks/useAutosave.ts            30 秒定时自动保存（脏才写）
  hooks/useLeaveGuard.ts          beforeunload + 应用内路由守卫
  lib/dnd.ts                      拖拽落点计算（纯函数，可单测）
  lib/format.ts                   时间显示
  mock/                           接口桩：draft + published 两份虚构模板
  screens/TemplateEditScreen.tsx  结构编辑页装配
  store/graph.ts                  依赖图：成环判定、候选分区
  store/ordering.ts               seq 归零与展平顺序
  store/autosave.ts               保存状态机与快照
  store/templateStore.ts          reducer + 提交 payload
  types.ts                        类型与常量
tests/                            Vitest 用例（154 条，8 个文件；tdesign.test.tsx 逐控件钉住组件库）
scripts/capture.mjs               Playwright 截图与浏览器断言
docs/screenshots/                 AC3 只读状态、新建草稿、编辑中、删除确认、离开确认
docs/checks/                      测试日志、tsc/构建日志、浏览器断言 JSON
```

## 结构契约

- **seq 是提交真相**：界面顺序 ← `stages[].seq` 与 `steps[].seq`；任何拖拽后按
  「阶段顺序 → 阶段内顺序」重新从 0 编连续整数，`buildPayload()` 直接把它交给接口。
  跨阶段的步骤移动会让被移动步骤之后的步骤整体平移，保证全局 seq 连续且唯一。
- **成环判定是增量图判定**：给步骤 X 选前置 Y 时，从 Y 出发沿「依赖」边做 BFS，
  若能到达 X 则 `Y → X` 会闭合成环，Y 在下拉中 `disabled` 并显示「会形成循环依赖」。
  移除中间依赖后重新计算，被禁选项自动恢复可选；reducer 里再判一次，双击等竞态也进不去。
- **自动保存只在脏时写**：定时器每 30 秒触发，但只有快照与上次落盘不同才真正调用
  `saveStructure()`，空闲的编辑器不会产生空写。
- **离开守卫双保险**：`beforeunload`（浏览器刷新/关闭）与应用内路由守卫
  （`navigateSignal` 变化）共用同一个脏标记；干净时直接放行，不弹窗。
- **已发布只读**：`status === "published"` 时 reducer 对所有结构编辑动作原样返回 state，
  并禁用全部输入框、拖拽把手、增删按钮，同时显示新建草稿按钮。

## 对接点（S2-WB 工作台框架落地后替换）

`src/mock/client.ts` 定义 `TemplateClient`：

```ts
interface TemplateClient {
  loadTemplate(id: string): Promise<SopTemplate>;
  saveStructure(payload: StructurePayload): Promise<{ ok: true; savedAt: string }>;
  createDraft(templateId: string, baseVersion: number): Promise<{ draftId: string; version: number }>;
}
```

后端接口就绪后只需换掉这个实现，页面与 store 不动。`StructurePayload` 为
`{ templateId, baseVersion, stages[], steps[] }`，其中 `baseVersion` 供乐观锁使用。

## 数据与合规

模板、阶段、步骤全部是虚构样例（`会员企业入驻接待（虚构样例）` 等），不含真实个人或
企业信息，不含密钥；配置无外部读取，无任何向境外发送数据的第三方 SDK。
运行时依赖只有 `react` / `react-dom` / `tdesign-react` / `tdesign-icons-react`，其余均为构建与测试工具。

## 已知边界

- 拖拽为自研鼠标实现（mousedown 抓手 + mouseover 落点），不支持触屏；键盘重排走
  把手上的 Alt+↑ / Alt+↓（`data-keyboard-reorder`），跨阶段移动仍需鼠标拖拽。
- 后端未就绪，mock 保存在内存中，刷新页面回到初始虚构数据。
- 已发布模板的「新建草稿」只返回草稿 id 并展示，不跳转（无路由表可跳）。