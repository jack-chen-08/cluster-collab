# 工作台通用组件库 · Workbench UI Kit

面向后台工作台场景的反馈、权限与格式化组件集合，基于 Vite + React 18 + TypeScript + TDesign 构建。
10 个组件全部支持浅色 / 深色主题，所有文案走 i18n 词条（简体中文 / English），并附带一个可直接运行的演示页 `/demo/components`。

## 特性

- 10 个开箱即用组件：空状态、骨架屏、结果页、危险确认、权限包裹、权限按钮、复制文本、状态标签、省略文本、相对时间。
- 主题：语义化 CSS 变量，`:root` 与 `:root[theme-mode='dark']` 两套色板，由 `ThemeProvider` 统一切换，也可跟随系统偏好。
- 国际化：`I18nProvider` 加类型化词条表，支持 `zh-CN` / `en-US`，参数插值使用 `{name}` 形式，漏翻译在编译期就会报错。
- 可访问性：气泡使用 `role="tooltip"`，复制结果使用 `role="status"`，禁用按钮保留原生 `disabled` 属性。
- 测试：Vitest + Testing Library，覆盖危险确认的输入校验、权限按钮两种模式、相对时间 60 秒刷新与演示页完整性。

## 快速开始

```bash
npm install
npm run dev       # 启动开发服务器
npm run build     # 类型检查 + 生产构建，产物在 dist/
npm run preview   # 预览构建产物
npm test          # Vitest 一次性运行
npm run typecheck # 只做类型检查
```

演示页路由为 `/demo/components`（开发服务器根路径会自动跳转过去），可用 `?theme=light` 或 `?theme=dark` 指定初始主题。

## 目录结构

```
.
├── index.html
├── package.json
├── vite.config.ts             # Vite 与 Vitest 共用配置
├── scripts/
│   ├── screenshot.mjs         # 用 playwright-core 驱动本机 Chromium 截图
│   └── evidence.mjs           # 依次执行安装/类型检查/测试/构建并把输出写入 evidence/
├── evidence/                  # 验收证据：截图、命令输出、浏览器控制台日志
└── src/
    ├── App.tsx                # 路由表
    ├── main.tsx               # 入口与各类 Provider 的组合
    ├── components/            # 10 个组件，每个目录含 types.ts、实现、index.ts
    ├── i18n/                  # 词条表、Provider、useT
    ├── pages/                 # 演示页与 404 页
    ├── styles/                # theme.css 语义变量 + app.css 布局
    ├── test/                  # 测试环境与渲染辅助
    └── theme/                 # ThemeProvider
```

## 主题与语言

- `ThemeProvider` 在 `<html>` 上写 `theme-mode` 属性并同步 `color-scheme`；初始值依次取 `?theme=`、`localStorage`、`prefers-color-scheme`。
- 组件样式只引用 `src/styles/theme.css` 里的 `--wb-*` 变量，不写死颜色，因此新增主题只需补一套变量。
- 文案全部来自 `src/i18n/messages.ts`，`useT()` 返回带类型的 `t(key, params)`。

## 组件清单

| # | 组件 | 主要能力 |
| - | ---- | -------- |
| 01 | `EmptyState` | `type` 取 `noData` / `noSearchResult` / `noPermission` / `error`，可带一个操作按钮 |
| 02 | `PageSkeleton` | `variant` 取 `list` / `detail` / `form` 三种骨架版式，`loading` 为假时渲染内容 |
| 03 | `ResultPage` | `status` 取 `success` / `fail` / `info`，含标题、说明与操作区 |
| 04 | `confirmDanger` | 命令式危险确认，`requireInput` 有值时用户必须逐字输入才能确认 |
| 05 | `Auth` | 权限包裹，缺权限时不渲染子树或渲染 `fallback` |
| 06 | `AuthButton` | 缺权限时 `mode="hidden"` 不渲染，`mode="disabled"` 置灰并用气泡说明所需权限 |
| 07 | `CopyText` | 点击复制并在 2 秒内提示已复制 |
| 08 | `StatusTag` | 传状态码加映射表，颜色取语义色变量 |
| 09 | `Ellipsis` | 单行或多行省略，悬停显示全文 |
| 10 | `RelativeTime` | 相对时间，每 60 秒自动刷新，悬停显示绝对时间 |

## 组件用法

### 01 EmptyState 空状态

```tsx
<EmptyState type="noSearchResult" actionText="清除筛选" onAction={resetFilters} />
```

`title` / `description` 可覆盖默认词条，`icon` 可替换内置图标，`size="small"` 用于卡片内。

### 02 PageSkeleton 骨架屏

```tsx
<PageSkeleton variant="detail" loading={loading}>
  {content}
</PageSkeleton>
```

### 03 ResultPage 结果页

```tsx
<ResultPage
  status="success"
  title="成员邀请已发送"
  description="已向 12 位成员发送邀请邮件。"
  primaryText="查看详情"
  onPrimary={goDetail}
  secondaryText="返回列表"
  onSecondary={goList}
/>
```

### 04 confirmDanger 危险确认

```tsx
const ok = await confirmDanger({
  title: '删除成员空间',
  content: '删除后空间内的成员、资源与审计记录会一并移除，且无法恢复。',
  confirmText: '删除',
  requireInput: 'DELETE',
});
if (ok) {
  await api.deleteSpace(spaceId);
}
```

`requireInput` 有值时，输入框内容必须与它完全一致，确认按钮才会由禁用转为可用；取消、Esc、点击遮罩都返回 `false`。
需要在组件树上层挂一个 `<ConfirmDangerProvider>`。

### 05 Auth 权限包裹

```tsx
<Auth permission="space:member:delete" fallback={<span className="wb-fallback">无权限</span>}>
  <Button>删除成员</Button>
</Auth>
```

`permission` 可传数组，`match="any"` 表示命中任一即可；不传 `permission` 时总是渲染子树。

### 06 AuthButton 权限按钮

```tsx
<AuthButton permission="space:member:export" mode="hidden">导出成员</AuthButton>
<AuthButton permission="space:member:export" mode="disabled">导出成员</AuthButton>
```

`mode="disabled"` 会渲染一个原生禁用按钮，悬停时气泡显示「需要 space:member:export 权限」，也可用 `disabledHint` 自定义文案。

### 07 CopyText 复制文本

```tsx
<CopyText text={inviteUrl} onCopied={(text, ok) => { if (!ok) notify(text); }} />
```

剪贴板 API 不可用时会退化为选中文本加 `execCommand('copy')`。

### 08 StatusTag 状态标签

```tsx
const map = {
  pending: { text: '待审核', tone: 'warning', dot: true },
  approved: { text: '已通过', tone: 'success', dot: true },
  rejected: { text: '已驳回', tone: 'danger', dot: true },
};

<StatusTag status={row.status} map={map} fallback="未知状态" />
```

`tone` 取 `primary` / `success` / `warning` / `danger` / `neutral`，对应 `--wb-color-*` 语义变量。

### 09 Ellipsis 省略文本

```tsx
<Ellipsis text={description} maxWidth={280} />
<Ellipsis text={description} lines={2} />
```

悬停时气泡与原生 `title` 都给出全文，`tooltip={false}` 可只保留原生提示。

### 10 RelativeTime 相对时间

```tsx
<RelativeTime value={row.updatedAt} />
<RelativeTime value={row.updatedAt} refreshInterval={30000} />
```

内部每 60 秒（可配）重新计算一次文案，悬停显示完整绝对时间，元素为 `<time datetime>`。

## 演示页

`/demo/components` 按 01–10 编号展示全部组件与主要变体，顶栏可切换浅色 / 深色主题与中英文；
每个区块带 `data-component` 属性，便于自动化断言「10 个组件全部可见」。

## 测试

```bash
npx tsc --noEmit   # 类型检查
npx vitest run     # 4 个测试文件、13 个用例
npm run build      # tsc -b 加 vite build
```

| 用例 | 覆盖点 |
| ---- | ------ |
| `confirmDanger.test.tsx`：requireInput 输入不一致时确认按钮保持禁用 | 危险确认的逐字校验 |
| `authButton.test.tsx`：hidden 模式不渲染、disabled 模式禁用并给出权限气泡 | 两种降级表现 |
| `relativeTime.test.tsx`：用假定时器推进 60 秒后文案变化 | 自动刷新 |
| `demo.test.tsx`：演示页渲染全部 10 个区块 | 演示完整性 |

## 验收证据

- `evidence/demo-light.png`、`evidence/demo-dark.png`：1440×2588 全页截图，两种主题下 10 个组件区块均可见。
- `evidence/confirm-dialog-light.png`：输入不匹配时确认按钮处于禁用态。
- `evidence/auth-button-hint-light.png`：disabled 模式的权限气泡。
- `evidence/npm-install.txt`、`typecheck.txt`、`vitest.txt`、`build.txt`：四条命令的真实输出与退出码。
- `evidence/screenshot-report.txt`：截图脚本逐个区块的可见性报告，结尾为 `result: PASS`。

## 约定

- 组件不写死颜色与文案：颜色走 CSS 变量，文案走词条。
- 统一从 `src/components/index.ts` 导入组件与类型。
- 新增组件时补三类文件：`types.ts`、实现文件、`index.ts`，并在演示页加一个带 `data-component` 的区块。
