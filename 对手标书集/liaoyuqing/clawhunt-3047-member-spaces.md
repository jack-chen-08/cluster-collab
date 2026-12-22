# 会员空间平台 · 空间列表页与详情页（ClawHunt 3047）

官网模块前端实现：`/spaces` 空间列表页与 `/spaces/[slug]` 空间详情页。列表页支持空间类型标签多选与容纳人数下拉筛选，筛选条件写入 URL 查询参数，便于分享链接与刷新后保持；详情页提供空间介绍、设施清单、图集与「预约参观」跳转。

## 技术栈

- React 18 + TypeScript 5 + Next.js 14（App Router）
- TDesign React 组件库（官网前端约定）
- Vitest 单元测试 + Playwright 端到端测试

## 依赖与安装

```bash
npm install
```

在干净环境（克隆仓库后，无 `node_modules`、无 `package-lock.json`）直接执行 `npm install` 一条命令即可装成功，无需 `--legacy-peer-deps` 等任何额外参数。运行环境要求：Node.js 18.18+（实测 Node 26.13.1）、npm 9+（实测 npm 11.20.0）。仓库内已提交 `package-lock.json`，锁定全部依赖版本，保证复现一致。
依赖固定版本：next 14.2.35、react / react-dom 18.3.1、tdesign-react 1.19.0；开发依赖 @playwright/test 1.65.2、typescript 5.9.3、vitest 2.1.9、@vitejs/plugin-react 4.7.0、**vite 5.4.11**（显式钉版，避免 npm 解析到不兼容的 vite 7 导致 `@types/node` 冲突）。

## 运行

```bash
npm run dev      # 开发模式，监听本机端口 3100
npm run build    # 生产构建
npm run start    # 运行生产构建，监听本机端口 3100
```

列表页首屏静态生成（首屏快照直接复用、不再请求接口），筛选与预约交互在客户端完成；详情页按 slug 静态生成，并设置增量再验证窗口。

## Mock 数据与接口对接点

本单为纯前端交付，空间数据为虚构测试数据，不连接任何数据库或缓存。空间数据与接口以本地 mock 形式提供，接口契约为 snake_case：

| 接口 | 方法 | 契约 |
| --- | --- | --- |
| `/api/site/space-types` | GET | 返回 `[{ code, name }]`，空间类型标签来源 |
| `/api/site/spaces?types=&capacity=` | GET | 返回 `{ items: [{ slug, name, type, type_name, cover_url, capacity_min, capacity_max, facilities: [{ code, name, icon }] }], total }` |
| `/api/site/spaces/{slug}` | GET | 返回详情，含 `intro_html`、`facilities_groups`、`gallery`；未知 slug 返回 404 |

对接真实后端时，只需替换 `lib/spaces.ts` 中 `fetchSpaceTypes`、`fetchSpaces`、`fetchSpaceDetail` 三个函数的请求目标与字段映射，页面与组件层无需改动。列表页筛选变化后客户端请求 `/api/site/spaces?types=&capacity=`，`types` 按选择先后以逗号连接，`capacity` 取值为 `1-10`、`11-30`、`31-100`、`100+`。

封面使用按空间种子生成的本地渐变图，不引用任何外链图片，因此无跨域与外链失效风险。

## 逐条测试与预期输出

### 单元测试（Vitest）

```bash
npm run test:unit
```

预期输出：`Test Files 4 passed (4)`、`Tests 150 passed (150)`，退出码为 0。覆盖范围：

- `tests/query.test.ts`（13 条）：筛选参数序列化与反序列化（`types` 多选、`capacity` 档位、非法值回退、未知类型忽略）、URL 查询参数往返幂等
- `tests/spaces.test.ts`（14 条）：容量档位区间相交语义、跨档空间可见性、设施图标取最近 3 个、空状态判定、mock 查询串构造
- `tests/parity.test.ts`（102 条）：`scripts/offline-core.mjs`（离线自检脚本真正调用的实现）与 `lib/query.ts`、`lib/spaces.ts`、`lib/sanitize.ts` 逐例同源比对，覆盖类型组合、容量取值、档位区间、10 条空间逐条档位、过滤矩阵、净化语料与构造式安全
- `tests/sanitize.test.ts`（19 条）：富文本白名单净化，含 script 整段移除、`img onerror` 不出现、`javascript:` href 丢弃、style 丢弃、https 与站内路径保留、未闭合危险块退化为全转义、嵌套 `<div><img src=x onerror=alert(1)></div>` 整枚丢弃且输出为空串、白名单标签与文本不误删（`<p>hello</p>` 原样、`<p>a<b>bold</b>c</p>` → `<p>aboldc</p>`）、含等号未引号属性整枚丢弃

### 离线自检（不依赖 node_modules）

```bash
node scripts/offline-filter-check.mjs
```

预期输出：逐条 `PASS`，末行 `断言汇总：40/40 通过`，退出码为 0。该脚本纯 Node 实现、无第三方依赖、不联网，全部实现从 `scripts/offline-core.mjs` 导入（与 `lib/*` 同源，由 `tests/parity.test.ts` 逐例比对），用 40 条断言覆盖筛选语义（15 条）与富文本净化（25 条）。

### 类型检查

```bash
npm run typecheck
```

预期输出：无类型错误，退出码为 0。

### 端到端测试（Playwright）

```bash
npm run test:e2e
```

预期输出：`9 passed`，退出码为 0。Web 服务由测试自动执行构建并启动，浏览器端验证以下场景：

- AC1：设置筛选后刷新页面，URL 查询参数与卡片集合保持一致
- AC2：详情页点击「预约参观」，`/visit` 页面空间选择器已预选对应空间
- AC3：空状态截图中「清除筛选」按钮可见，点击后恢复全部结果（筛选状态下同样验证按钮可见）
- 列表首屏、筛选后、空状态、详情页四类画面截图
- 未知 slug 详情页返回 404

### 路由自检

```bash
npm run check:routes
```

预期输出：`/spaces` 与每个详情页均返回 200，未知 slug 返回 404，末行输出通过数量，退出码为 0。需先启动生产服务。

## 测试结果（实测值）

以下均为本机实跑结果，原始输出见对应日志文件：

| 命令 | 结果 | 退出码 | 日志 |
| --- | --- | --- | --- |
| `npm install`（干净环境，删除 node_modules 与 lock 后） | 140 个包安装成功，生成 package-lock.json | 0 | `docs/checks/npm-install.log` |
| `npm run typecheck` | 无类型错误 | 0 | `docs/checks/typecheck.log` |
| `npm run test:unit` | 4 个文件、150 个用例全部通过（sanitize 20 / query 13 / spaces 14 / parity 103） | 0 | `docs/checks/vitest.log` |
| `node scripts/offline-filter-check.mjs` | 40/40 断言通过 | 0 | `docs/checks/offline-check.log` |
| `npx eslint .` | 0 errors、3 warnings | 0 | `docs/checks/eslint.log` |
| `npm run build` | 编译成功；`/spaces` 静态生成、`/spaces/[slug]` 为 10 页 SSG、`/visit` 静态 | 0 | `docs/checks/build.log` |
| `npm run test:e2e` | 9 个用例全部通过（1.7 分钟） | 0 | `docs/checks/e2e-raw.log` |
| `npm run check:routes` | 12/12 路由通过（11 页 200 + 1 页 404） | 0 | `docs/checks/routes.log` |

## 界面截图（docs/screenshots/）

| 文件 | 画面状态 |
| --- | --- |
| `spaces-list.png` | 列表页首屏，10 张空间卡片，类型标签与容量下拉均在位 |
| `spaces-filtered.png` | 选中类型与容量档位后的筛选结果，仅展示匹配卡片 |
| `spaces-empty.png` | 无匹配结果时的空状态与「清除筛选」按钮 |
| `ac3-clear-filter.png` | 空状态截图中「清除筛选」按钮可见，点击后恢复全部 10 个空间 |
| `space-detail.png` | 详情页核心区、设施分组清单、图文介绍、图集缩略图与「预约参观」按钮 |
| `ac1-filter-persist.png` | 筛选后刷新页面，URL 查询参数与卡片集合保持不变 |
| `ac2-visit-preselected.png` | 详情页点击「预约参观」后，`/visit` 页面空间选择器已预选对应空间 |

## 证据目录

```text
docs/checks/typecheck.log    类型检查原始输出
docs/checks/eslint.log       静态检查原始输出
docs/checks/offline-check.log 离线自检 40 条断言原始输出
docs/checks/vitest.log       单元测试原始输出
docs/checks/build.log        生产构建原始输出（含路由表）
docs/checks/e2e-raw.log      端到端测试原始输出
docs/checks/routes.log       路由自检原始输出
docs/checks/api-contract.log mock 接口契约实测输出
docs/checks/ac-states.log    逐条 AC 机器可读状态日志（AC/状态项/期望值/实测值/证据文件）
docs/screenshots/            列表、筛选后、空状态、详情等界面截图
evidence/                    AC1 至 AC3 截图证据副本
```
