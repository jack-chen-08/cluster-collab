# 会员空间平台 · 小程序「商机」tab 列表页（pages/resource/index）

微信原生小程序 + TypeScript + TDesign 小程序组件实现的会员空间「商机」tab 列表视图。
本页覆盖顶部搜索（≥2 字、500ms 防抖、本地缓存最近 10 条搜索历史、一键清空）、类型切换
（全部 / 我有资源 / 我要找资源）、排序（最新 / 热门 / 匹配度，匹配度仅已认证用户可见）、
筛选按钮的已选条件数、列表 / 地图切换（本单只实现列表）、资源卡片、游标分页与加载更多、
下拉刷新、首屏骨架、无结果空态以及悬浮发布按钮的认证拦截。上游列表接口在本仓库内以
mock 形式提供。

## 技术栈

| 项 | 选型 |
| --- | --- |
| 运行环境 | 微信原生小程序（原生 tabBar，未启用自定义 tabBar） |
| 语言 | TypeScript 5.7（`strict` / `noUnusedLocals` / `noUnusedParameters`，`noEmit` 仅做类型检查） |
| 组件库 | tdesign-miniprogram 1.18.0（`t-search` / `t-tag` / `t-icon` / `t-button`） |
| 测试 | vitest 5.1.2（node 环境，纯逻辑单测，不依赖模拟器） |

## 目录结构

```
miniprogram/
  app.ts / app.json / app.wxss          应用入口，onLaunch 读取并校验运行环境
  sitemap.json
  assets/tab-*.png                      四个 tabBar 图标（由脚本生成，可复现）
  pages/resource/index.{ts,json,wxml,wxss}   本单交付的「商机」列表页
  components/resource-card/index         资源卡片组件（入参 card / showScore）
  pages/home/index                       首页简化页（tabBar 第 1 项）
  pkg-resource/detail/index              资源详情页（路由落点桩）
  pkg-resource/publish/index             资源发布页（路由落点桩）
  controller/resource-controller.ts      页面控制器：查询状态、分页、搜索历史、视图归约
  services/resource.ts                   列表接口的传输层与 mock 实现
  mock/resource-data.ts                  20 条虚构资源
  store/search-history.ts                搜索历史本地缓存（可注入存储适配器）
  store/session.ts                       会话级演示场景
  utils/resource-query.ts                纯函数：搜索历史、排序可见性、过滤、排序、相对时间、卡片视图模型、游标分页
  utils/list-state.ts                    纯函数：骨架 / 列表 / 空态 / 加载更多的四态归约
  utils/verification.ts                  发布前的认证拦截纯函数
  utils/routes.ts                        路由表
  utils/debounce.ts                      带 cancel / flush 的防抖
  types/resource.ts                      领域类型（对接真实后端时以此为准）
tests/                                   正向单元测试
tests/negative/                          反向对照用例（故意构造错误实现，断言检查必须判红）
scripts/                                 构建、环境注入、素材与自检脚本
docs/screenshots/                        模拟器截图取证
docs/checks/                             机读证据（AC 状态表、测试与反向对照日志）
```

## 环境要求

- Node.js 18 及以上（本机实测 v26.13.1）
- npm 9 及以上（本机实测 11.20.0）
- 微信开发者工具（仅用于本地预览与截图取证，非必需）

## 安装与运行

```bash
npm install
npm run build:npm      # 把 tdesign-miniprogram 的 miniprogram_dist 拷进 miniprogram/miniprogram_npm
npm run typecheck      # tsc --noEmit
npm test               # vitest run（正向用例）
npm run verify         # build:npm + typecheck + test 一次跑完
node scripts/negative-control.mjs   # 反向对照（故意构造错误实现，断言必须判红）
node scripts/mutation-check.mjs     # 变异测试（改坏实现，正向套件必须变红）
```

开发者工具导入本目录后，编译进入 `pages/resource/index`。`miniprogram/miniprogram_npm`
由 `npm run build:npm` 生成，不纳入版本库。

用开发者工具打开本工程时的路径与开关：

| 项 | 值 | 说明 |
| --- | --- | --- |
| 导入目录 | 仓库根目录（与 `package.json` 同级） | 不是 `miniprogram/` 子目录 |
| `project.config.json` 的 `miniprogramRoot` | `miniprogram/` | 代码根目录 |
| `packNpmManually` / `packNpmRelationList` | `true` / `./package.json` → `./miniprogram/` | 与 `npm run build:npm` 产出的目录一致 |
| `useCompilerPlugins` | `["typescript"]` | 由工具编译 `.ts`，仓库不提交编译产物 |
| 本单页面 | `pages/resource/index` | 也可从首页 tab 切入 |

## 配置只从环境变量读取

`miniprogram/config/config.ts` 只做校验与暴露，本身**不设任何默认值**：
`REQUIRED_ENV_KEYS = ['RESOURCE_API_BASE_URL', 'RESOURCE_API_ENV']`，任一缺失或为空即抛
`ConfigError`（异常携带 `missingKeys` 数组），并由 `app.ts` 的 `onLaunch` 直接抛出。

小程序运行时没有 `process.env`，因此运行环境记录由构建期脚本 `scripts/gen-env.mjs` 依据
机器上的环境变量生成到 `miniprogram/config/env.generated.ts`。缺变量时该脚本拒绝写入并非 0
退出，仓库内提交的是**未配置记录**（`runtimeEnv` 为空对象），所以未注入环境变量的机器上
启动即抛 `ConfigError`——这正是「缺失即报错、不设默认值」的可复现证据。

```bash
export RESOURCE_API_BASE_URL=...   # 由部署环境提供，仓库内不写任何真实地址
export RESOURCE_API_ENV=...
npm run gen:env
```

## 演示场景

页面通过 query 参数选择 mock 场景，便于逐态验收：

```
pages/resource/index?scenario=list      正常列表（默认）
pages/resource/index?scenario=skeleton  首屏骨架（第一次拉取挂起）
pages/resource/index?scenario=empty     无结果空态
pages/resource/index?scenario=loading   加载更多（第二次拉取挂起）
pages/resource/index?scenario=match     匹配度排序
pages/resource/index?scenario=guest     游客态（排序无匹配度、发布需认证）
```

不带参数回落到 `list`。场景只影响 mock 传输层与认证态，走的仍是同一套校验与渲染路径。

## 数据契约

页面只需要一路列表接口，路径集中在 `miniprogram/services/resource.ts` 的 `RESOURCE_ENDPOINTS`：

| 方法 | 路径 | 用途 | 响应类型 |
| --- | --- | --- | --- |
| GET | `/api/mini/resource/list` | 关键字 / 类型 / 排序 / 游标分页 | `ResourcePage` |

```ts
interface ResourceItem {
  id: string; title: string; summary: string;
  category: string; industry: string;
  direction: 'offer' | 'demand';
  publisherShortName: string; publisherStreet: string;
  viewCount: number; matchScore: number; publishedAt: string;
}
interface ResourcePage { items: ResourceItem[]; nextCursor: string | null; total: number; }
```

对接真实后端只需替换 `MockResourceTransport`：`ResourceTransport` 接口（`fetchPage`）不变，
页面与控制器无需改动。mock 传输默认 160ms 延迟以模拟网络。

## 关键实现

- **搜索（≥2 字 + 500ms 防抖）**：`utils/resource-query.ts` 的 `SEARCH_MIN_LENGTH = 2`、
  `SEARCH_DEBOUNCE_MS = 500`；`controller/resource-controller.ts` 用 `utils/debounce.ts` 的
  `createDebounce` 收敛连续输入，不足 2 字直接回落到全量列表。
- **搜索历史（最多 10 条、一键清空，AC3）**：`SEARCH_HISTORY_LIMIT = 10`，
  `pushSearchHistory()` 去重 + 最新在前 + 截断到 10；`store/search-history.ts` 负责本地缓存
  读写，`clearStoredSearchHistory()` 一次清空并移除缓存键。
- **排序可见性（AC2）**：`visibleSortOptions(certified)` 对游客过滤掉 `match`，控制器
  `onSortChange` 对游客直接拒绝切换到 `match`。
- **筛选条件数**：`utils/list-state.ts` 的 `countSelectedFilters()` 累计分类、行业与最低匹配度
  条件的数量，渲染在筛选按钮角标上；筛选面板本身由筛选面板工单接入，本页保留插槽。
- **四态区域归约**：`deriveListState()` 由 `loading / loadingMore / cardCount / hasMore / total`
  唯一决定骨架、列表、空态、加载更多四个互斥区域。
- **相对时间**：`formatRelativeTime()` 输出「刚刚 / N 分钟前 / N 小时前 / N 天前」，超过一个月
  回落为 `YYYY-MM-DD`。
- **卡片**：`components/resource-card` 渲染类型角标、分类标签、两行截断标题
  （`-webkit-line-clamp: 2`）、摘要、行业标签、发布企业简称 + 街道、浏览量、相对时间；
  `showScore` 为真时额外显示匹配度。
- **发布认证拦截（AC4）**：`utils/verification.ts` 的 `ensureVerified()` 对未认证用户返回
  `needCertify=true` 与提示文案，控制器 `onPublishTap` 据此 toast「完成企业认证后即可发布资源」
  且不跳转；已认证用户跳 `/pkg-resource/publish/index`。
- **游标分页**：`slicePage()` 与 `decodeCursor` / `encodeCursor` 处理不透明游标，控制器在
  `onReachBottom` 追加下一页，`hasMore` 由 `nextCursor !== null` 决定。

## 测试与校验

```bash
npm test                             # 期望 8 个文件 / 88 个用例全绿
node scripts/negative-control.mjs     # 反向对照：12 个用例；故意错误实现必须被判红
node scripts/mutation-check.mjs       # 变异测试：6 处破坏，正向套件必须全部变红
```

本机实测（详见 `docs/checks/`）：

| 命令 | 退出码 | 结果 |
| --- | --- | --- |
| `node scripts/build-npm.mjs` | 0 | 1191 files / 1533408 bytes |
| `npx tsc --noEmit` | 0 | 无输出 |
| `npx vitest run` | 0 | 8 files / 88 tests passed |
| `node scripts/negative-control.mjs` | 0 | 12 tests passed |
| `node scripts/mutation-check.mjs` | 0 | 6 个变异全部使正向套件变红 |
| `node scripts/test-evidence.mjs` | 0 | 生成 `docs/checks/02-test.log`（逐文件用例数 + `Tests 88 passed (88)`） |

反向对照不是「没崩」：`tests/negative/` 里故意构造「历史不封顶」「匹配度对游客可见」「认证据
形同虚设」等错误实现，断言一致性判定必须返回错误；`scripts/mutation-check.mjs` 直接改坏
`SEARCH_HISTORY_LIMIT`、`visibleSortOptions`、`onPublishTap` 传给 `resolvePublishAction` 的认证态、最短关键字长度、
相对时间与页面 `show-score` 绑定，验证正向套件确实会变红，跑完逐字节还原源文件。

## 取证材料

| 文件 | 内容 |
| --- | --- |
| `docs/checks/ac-states.log` | AC 状态取证表，固定 5 列 `AC编号\|状态项\|期望值\|实测值\|证据文件` |
| `docs/checks/selftest.log` | 构建 / 类型检查 / 单测 / 反向对照 / 变异测试的退出码与末行 |
| `docs/checks/negative-control.log` | 反向对照原始输出 |
| `docs/checks/mutation-check.log` | 变异测试原始输出 |
| `docs/checks/02-test.log` | 构建 / 类型检查 / 正向套件 / 反向套件的退出码、逐文件用例数与末行 |
| `docs/checks/simulator.log` | 模拟器实测：场景、页面 data 断言、console 与交互记录 |
| `docs/screenshots/INDEX.md` | 截图索引：逐张的入口参数与画面状态 |
| `docs/screenshots/ac1-list.png` | 正常列表 |
| `docs/screenshots/ac1-skeleton.png` | 首屏骨架 |
| `docs/screenshots/ac1-empty.png` | 无结果空态（含「清空筛选」） |
| `docs/screenshots/ac1-loading-more.png` | 加载更多 |
| `docs/screenshots/ac1-match-sort.png` | 匹配度排序 |
| `docs/screenshots/ac1-search-applied.png` | 搜索关键字「共享」生效后的列表（附加取证） |
| `docs/screenshots/ac2-guest-sort-options.png` | 游客态排序仅「最新 / 热门」 |
| `docs/screenshots/ac3-history-capped-10.png` | 搜索历史最多 10 条 |
| `docs/screenshots/ac3-history-cleared.png` | 一键清空后历史为空 |
| `docs/screenshots/ac4-guest-publish-toast.png` | 未认证用户点发布出现认证提示 |

## 造出各状态的两种方式

1. **query 参数**（验收用，见上表）：`?scenario=...` 只影响 mock 传输层的挂起位置与认证态，
   页面结构、事件绑定、校验分支完全相同，不是调试后门。
2. **真实交互**（等价路径）：进入 `?scenario=list` 后在搜索框输入 2 字以上的关键字并确认，
   即可看到搜索过滤与历史落库；列表滚到底部触发 `onReachBottom` 追加下一页；下拉触发
   `onPullDownRefresh` 回到第一页；切到 `?scenario=guest` 点右下角悬浮按钮即触发认证拦截。

## 已知缺口

- 列表接口为 mock（`MockResourceTransport`），未接入真实后端；契约类型已固化，替换传输实现即可对接。
- 筛选面板、地图视图、资源详情页、资源发布页均为本单范围外，本仓库只保留入口插槽或落点桩。
- 未提供真机录屏：微信开发者工具模拟器不支持导出视频，AC4 以单测 + 模拟器实测（toast 文案 +
  未发生跳转）取证，见 `docs/checks/simulator.log`。

### 未覆盖项（明确不在本单范围）

| 项 | 原因 |
| --- | --- |
| 筛选面板的交互与候选值 | 需求注明「筛选面板由另一个工单提供」，本页只保留按钮与已选条件数 |
| 地图视图的渲染 | 需求注明本单只实现列表视图，地图按钮保留切换态并提示由地图工单接入 |
| 资源详情页与发布页的业务内容 | 只实现路由落点桩，用于验证 `navigateTo` 目标正确 |
| 真实后端联调 | 无可用上游接口，列表接口以 mock 提供；替换传输层即可对接 |
| 企业认证流程本身 | 认证由会员体系负责，本页只消费「是否已认证」这一布尔结果 |
| 真机与 iOS / Android 差异 | 只在开发者工具模拟器取证，未做真机验证 |
