# 会员空间平台 · 工作台外壳：设置页框架

工作台设置中心的参考实现：左侧导航由**可运行时注册的区块注册表**驱动，右侧内容区承载五个内置板块（个人资料、偏好、通知偏好、快捷键、安全）。默认接入 MSW 模拟接口，克隆后无需后端即可离线运行、测试与截图。

## 技术栈

- React 18 + TypeScript 5.9 + Vite 8
- TDesign React 1.19（UI 组件与图标）
- React Router 6（`/settings/:sectionKey` 路由）
- Vitest 5 + Testing Library + jsdom（单元/集成测试）
- MSW 3（Service Worker 层接口模拟）
- playwright-core（截图脚本，复用本机 Edge/Chromium）

## 快速开始

```bash
npm install
npm run dev        # 默认 http://localhost:5173，自动注册内置区块与模拟接口
npm run typecheck  # tsc --noEmit
npm test           # vitest run，13 个用例
npm run build      # 先 typecheck，再 vite build 产出 dist/
npm run preview    # 预览构建产物（模拟接口同样生效）
```

> 演示数据全部为虚构内容（示例用户「林可」、示例工作空间、示例设备），不含任何客户名称。

## 目录结构

```text
src/
  settings/
    types.ts          # SettingsSection 契约
    registry.ts       # registerSettingsSection / 订阅 / 权限过滤
    builtins.tsx      # 五个内置区块的注册（含 order）
    SettingsLayout.tsx# 左侧导航 + 右侧内容 + 离开确认对话框
    SectionHost.tsx   # 按 :sectionKey 解析并渲染区块
    guard.tsx         # useUnsavedChanges：脏状态上报
    sections/         # 五个板块组件
  hooks/usePreferences.ts # 偏好读写、乐观更新与失败回滚
  api/                # 请求封装与类型
  mocks/              # MSW handlers、内存数据与 worker/server
  commands/registry.ts# 命令与快捷键注册表（快捷键板块数据源）
  i18n.ts             # 中/英词条与语言切换
  test/               # 测试 setup 与渲染工具
```

## 区块注册表

任意业务模块都可在运行时插入设置页，无需改动外壳代码：

```tsx
import { registerSettingsSection } from './settings/registry';

const unregister = registerSettingsSection({
  key: 'billing',
  titleKey: 'settings.billing',   // 若词条缺失，直接显示 key
  path: '/settings/billing',
  permissions: ['settings:billing:read'], // 当前身份缺少权限时不渲染导航
  order: 60,
  component: BillingSection,
});
```

- 同一 `key` 重复注册会覆盖旧定义（返回的 `unregister` 只移除本次注册）。
- `getSettingsSections()` 按 `order` 升序返回不可变快照，`useSettingsSections()` 通过 `useSyncExternalStore` 订阅变更。
- 注册时会校验 `key`、`titleKey`、`path`（必须以 `/settings/` 开头）与 `component`，非法输入直接抛错，避免静默失效。

## 五个内置板块

| 板块 | 路径 | 要点 |
| --- | --- | --- |
| 个人资料 | `/settings/profile` | 头像上传占位、显示名/职位可编辑、手机号与邮箱只读且脱敏（`138****2046`、`l****@member-space.example`） |
| 偏好 | `/settings/preferences` | 语言（中/英）、主题（浅色/深色/跟随系统）、默认工作空间、12/24 小时制、表格密度（紧凑/默认/宽松） |
| 通知偏好 | `/settings/notifications` | 类别 × 渠道（站内/邮件/短信）矩阵；系统必收项固定开启且不可关闭，并标注「系统必收」 |
| 快捷键 | `/settings/shortcuts` | 只读列表，数据来自命令注册表；支持按命令名/快捷键过滤 |
| 安全 | `/settings/security` | 修改密码（≥10 位且同时含字母与数字，实时列出不满足原因）；登录设备列表与「退出其他设备」 |

偏好与通知保存在同一份 `GET/PUT /api/me/preferences` 资源上，保存采用乐观更新：先改界面，`PUT` 失败时整份回滚到修改前的值并给出提示；期间若离开板块会触发未保存确认。

## 模拟接口与真后端切换

`src/mocks/handlers.ts` 覆盖以下端点（均为相对路径，交由网关转发）：

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET/PUT | `/api/me/preferences` | 偏好与通知矩阵，PUT 全量替换 |
| GET/PUT | `/api/me/profile` | 个人资料，显示名为空返回 400 |
| GET | `/api/me/sessions` | 登录设备列表 |
| POST | `/api/me/sessions/logout-others` | 退出其他设备，返回 `{ revoked }` |
| POST | `/api/me/password` | 修改密码 |

生产联调时设置 `VITE_MOCK=off` 启动/构建，`main.tsx` 不再加载 Service Worker，全部请求走同源网关。

## IAM 对接点

外壳不内置任何身份实现，以下位置是与 IAM/统一登录对接的边界：

1. **身份来源**：`src/session.ts` 目前导出演示用的 `CURRENT_USER` 与 `CURRENT_PERMISSIONS`。接入时改为在路由渲染前调用 `GET /api/me`（网关基于 IAM 会话 Cookie 或 `Authorization: Bearer` 解析身份），把返回的 `user` 与 `permissions` 注入同一模块或 React Context。
2. **会话建立**：登录跳转、回调与续期由 IAM 统一处理；前端不写入 token 到 `localStorage`，仅依赖 HttpOnly Cookie。未登录（401）时由 `api/client.ts` 统一抛出 `ApiError`，可在路由层集中跳转登录页。
3. **权限码**：导航与区块均按 `permissions` 过滤，现有约定为 `settings:read`、`settings:profile:write`、`settings:security:read`、`settings:security:write`、`settings:notifications:write`。后端仍需在每个接口上二次校验，前端过滤只用于展示。
4. **密码修改**：`POST /api/me/password` 由网关转发 IAM 密码服务；失败统一提示「密码更新失败，请检查当前密码后重试」，不回显后端细节，避免枚举。
5. **设备与会话**：`GET /api/me/sessions` 读取 IAM 会话中心；`POST /api/me/sessions/logout-others` 吊销除当前会话外的全部会话，返回吊销数量。
6. **头像上传**：当前为占位交互（选择文件后仅本地预览）。接入时向 IAM/对象存储申请预签名 URL 直传，再把返回的 `avatarUrl` 通过 `PUT /api/me/profile` 保存。
7. **退出登录**：设置页不实现全局登出，由外壳顶栏调用 IAM 单点登出；设置页只负责板块内的会话与密码操作。

## 验收项与证据

| AC | 证据 |
| --- | --- |
| 注册区块出现在左侧导航 | `src/settings/__tests__/registry.test.tsx` |
| 偏好保存失败回滚并提示 | `src/settings/__tests__/preferences-rollback.test.tsx` |
| 新密码不足 10 位/缺少数字时提交禁用并说明原因 | `src/settings/__tests__/security.test.tsx` |
| 有未保存修改时切换板块弹确认框 | `src/settings/__tests__/unsaved-guard.test.tsx` |
| 五个板块截图 | `docs/screenshots/*.png`，可用 `npm run screenshot` 重新生成 |

## 已知边界

- 数据仅存于浏览器内存（MSW），刷新后回到初始演示数据；这是刻意的离线演示设计。
- 主题切换只写入偏好并由样式类驱动，未提供完整深色主题令牌。
- 头像上传为占位，不发起真实上传。
