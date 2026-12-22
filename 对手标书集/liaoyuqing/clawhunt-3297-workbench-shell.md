# 会员空间工作台外壳（Workbench Shell）

面向会员空间平台的**工作台外壳**：路由驱动的侧边菜单（分组 / 权限过滤 / 模块开关 / 外链 / 角标）、
最长前缀激活态、三级面包屑、分组展开状态持久化，以及页面不可见时自动暂停的角标轮询。
技术栈：React 18 + TypeScript + Vite + TDesign React + Vitest。

## 环境要求

- Node.js >= 20（开发与验证使用 22.x）
- npm >= 10
- 无外部 CDN、无境外 SDK 依赖；所有图标为内联 SVG

## 安装与运行

```bash
npm install          # 安装依赖
npm run dev          # 开发模式，默认 http://localhost:5173（自带 mock 接口）
npm run preview      # 预览构建产物，默认 http://localhost:4173（同样带 mock 接口）
npm run typecheck    # tsc --noEmit
npm run test         # vitest run（39 条用例）
npm run build        # 生产构建到 dist/
npm run verify       # typecheck + test + build 串联
```

开发服务器与预览服务器都通过 Vite 插件挂载了两个只读 mock 接口（见下文“对接点”），
因此 npm run dev / npm run preview 打开页面即可看到完整菜单与角标，无需后端。

## 目录结构

| 路径 | 说明 |
| --- | --- |
| src/workbench/menu/menuConfig.ts | 菜单分组与路由配置表（新增菜单只改这里） |
| src/workbench/menu/buildMenu.ts | 菜单生成：隐藏路由、模块开关、权限过滤、排序、空分组剔除 |
| src/workbench/menu/active.ts | 最长前缀匹配计算激活菜单项 |
| src/workbench/menu/breadcrumb.ts | 面包屑：分组 / 父级菜单项 / 当前路由 |
| src/workbench/menu/storage.ts | 展开分组读写 localStorage（key：workbench.sidebar.expandedGroups.v1） |
| src/workbench/menu/types.ts | 配置与节点类型定义 |
| src/workbench/api/workbenchClient.ts | 模块开关与角标接口客户端 |
| src/workbench/featureFlags.tsx | 模块开关 Provider（loading / ready / error，支持重试） |
| src/workbench/badge/useBadgePolling.ts | 60 秒批量角标轮询，页面隐藏时暂停 |
| src/workbench/session.tsx | 演示用组织 / 角色 / 权限集（生产替换为登录态） |
| src/workbench/components/SideMenu.tsx | 侧边菜单组件（分组折叠、激活态、角标、外链） |
| src/workbench/components/WorkbenchLayout.tsx | 外壳布局：顶栏、侧栏、面包屑、模块开关告警 |
| src/App.tsx | 路由表与路由闸门（模块关闭 → /404，权限不足 → /403） |
| src/mocks/fixtures.ts | 组织模块开关与角标 mock 数据 |
| src/mocks/vitePlugin.ts | 开发 / 预览服务器的 mock 接口插件 |
| docs/AC-MATRIX.md | AC 与实现、测试的逐条对应 |
| docs/MENU-PIPELINE.md | 菜单生成流水线与扩展说明 |
| docs/checks/*.log | 各 AC 的可复跑验证记录 |

## 菜单配置写法

### 新增一个菜单项

在 src/workbench/menu/menuConfig.ts 的 routeConfigs 里追加一条（顺序即默认展示顺序，
也可用 order 显式指定）：

```ts
{
  key: 'invoices',                 // 唯一 key，用于激活态与角标
  path: '/invoices',               // 站内路径；external: true 时写完整 https 地址
  titleKey: 'menu.invoices',       // 文案 key，在 src/workbench/i18n.ts 里补中文
  group: 'resources',              // 必须存在于 menuGroups
  module: 'resources',             // 模块开关关闭时整项隐藏，直接访问路由进入 /404
  icon: 'link',                    // 可选，见 MenuIcon 已内置图标
  permissions: ['invoice:read'],   // 可选；需要全部权限码，缺一即隐藏
  badgeKey: 'invoices.pending',    // 可选；角标轮询批量 key
  order: 25,                       // 可选，组内排序
}
```

同一份 routeConfigs 同时用于两件事：生成菜单、注册路由（src/App.tsx 会为每条非外链配置
注册路由）。细节路由不希望在菜单中出现时加 hideInMenu: true，例如 /members/:id/edit；
访问该地址时菜单仍按最长前缀高亮 /members。

### 新增一个菜单分组

在 menuGroups 里追加：

```ts
{ key: 'finance', titleKey: 'group.finance', icon: 'chart', order: 55 }
```

order 决定分组顺序；分组内没有任何可见子项时**整个分组不渲染**。

### 权限与模块开关语义

- permissions 缺省或为空数组 = 所有登录用户可见；配置后要求**全部**权限码命中。
- module 必须在 GET /api/workbench/feature-flags 返回的 modules 列表中，否则菜单隐藏、
  路由被重定向到 /404。
- 权限不足访问既有路由会进入 /403（与“模块关闭”区分，便于排查授权问题）。
- 激活态使用最长前缀匹配且必须落在路径分段边界：/members/123/edit 高亮 /members，
  /members-archive 不会误命中；查询串、hash、末尾斜杠会被忽略。

### 角标

菜单项配置 badgeKey 后，外壳会把当前可见菜单的角标 key 去重收集，**每 60 秒批量请求一次**
GET /api/workbench/badges?org_id=...&keys=a,b,c。页面切到后台（document.visibilityState == 'hidden'）
时定时器暂停，切回可见立即补一次再恢复节奏，避免后台标签页持续打接口。

## 对接点（生产替换）

| 接口 | 方法 | 说明 |
| --- | --- | --- |
| /api/workbench/feature-flags?org_id= | GET | 返回 { orgId, modules: string[], updatedAt }；modules 为本组织启用的模块枚举 |
| /api/workbench/badges?org_id=&keys= | GET | 返回 { orgId, counts: Record<string, number>, fetchedAt }；未知 key 记 0 |

当前两个接口由 src/mocks/vitePlugin.ts 提供假数据（组织 org-demo-001 关闭“活动”模块，
org-demo-002 全开）。接入后端时删除该插件、保留 src/workbench/api/workbenchClient.ts
的请求路径与响应结构即可。演示角色（管理员 / 运营专员 / 只读观察员）位于
src/workbench/session.tsx，生产替换为登录用户与权限集。

## 验收对照

| AC | 场景 | 测试位置 |
| --- | --- | --- |
| AC1 | 只拥有权限 a 的用户只看到要求 a 或无权限要求的菜单项 | buildMenu.test.ts、appShell.test.tsx |
| AC2 | 子项全部被隐藏的分组不渲染 | buildMenu.test.ts、appShell.test.tsx |
| AC3 | /members/123/edit 高亮 /members 菜单项 | active.test.ts、appShell.test.tsx |
| AC4 | 模块关闭的菜单不显示，直接访问路由进入 /404 | featureFlags.test.tsx |
| AC5 | 页面隐藏时角标轮询暂停 | useBadgePolling.test.ts |

逐条证据与复核命令见 docs/AC-MATRIX.md 与 docs/checks/。

## 无外部资源

页面不加载任何第三方字体、图片或脚本；TDesign 样式随构建产物打包，图标为内联 SVG。
