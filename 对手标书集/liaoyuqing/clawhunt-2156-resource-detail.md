# 资源详情页 · pkg-resource/detail（微信原生 + TypeScript + TDesign）

会员空间平台会员端小程序「资源详情」页的独立可运行工程，对应工单 2156（S3-MINI-032）。
实现分包页 `pkg-resource/detail/index`：类型/分类标签、标题、发布与有效期、浏览量、
图片九宫格预览、10 行折叠描述、行业标签、发布企业卡片、5 种 connect_state 底部操作栏、
404 空态、分享参数，页面不展示任何联系方式。

> 全部数据为虚构 mock（企业名、图片、描述均编造），不出现任何真实企业或个人信息。

## 目录结构

```
repo/
├─ miniprogram/
│  ├─ app.json / app.ts / app.wxss        小程序入口（tabBar: 资源大厅 / 商机）
│  ├─ pages/
│  │  ├─ index/                            资源大厅（列表入口）
│  │  └─ business/                         商机 tab（承载企业筛选结果）
│  ├─ pkg-resource/detail/                 本单交付：资源详情页（分包）
│  │  ├─ index.ts / .wxml / .wxss / .json
│  ├─ components/enterprise-card/          发布企业卡片（size=normal）
│  ├─ logic/                               纯 TS 逻辑（可单测，不依赖 wx）
│  │  ├─ connect-state.ts                  connect_state → 按钮文案/可点性
│  │  ├─ description.ts                    描述折叠判定（真实测量优先，估算兜底）
│  │  ├─ share.ts                          分享参数（标题/首图/默认封面）
│  │  ├─ business-nav.ts                   企业卡片→商机筛选导航计划
│  │  └─ types.ts                          领域类型
│  ├─ services/
│  │  ├─ mock.ts                           虚构 mock 数据（5 种状态 + 404）
│  │  ├─ api.ts                            数据访问层（真实接口对接点注释）
│  │  └─ auth.ts                           ensureVerified 认证对接点
│  ├─ assets/                              合成示意 PNG（无真实照片）
│  └─ miniprogram_npm/tdesign-miniprogram/ TDesign 组件（已构建，随仓库提交）
├─ tests/                                  vitest 纯 TS 单测（25 条）
├─ docs/
│  ├─ screenshots/                         开发者工具实拍截图（真实）
│  └─ checks/                              unit.log / ac-states.log / console.log / network.log
├─ scripts/gen-assets.mjs                  生成合成示意图
├─ project.config.json / tsconfig.json / vitest.config.ts
└─ README.md
```

## 运行方法

### 1. 单元测试与类型检查（无需开发者工具）

```bash
npm install
npm run typecheck      # tsc --noEmit，预期 EXIT 0
npm test               # vitest run，预期 4 文件 25 用例全通过
```

实测输出见 [docs/checks/unit.log](docs/checks/unit.log)：typecheck exit=0，测试 25 passed。

### 2. 在微信开发者工具中运行

1. 用微信开发者工具「导入项目」，目录选择本 `repo/`（`miniprogramRoot` 已配置为 `miniprogram/`）。
2. `project.config.json` 中 `appid` 为 `touristappid`，正式调试请改成你自己的 AppID（或开发者工具的测试号）。
   编译插件已开启 TypeScript（`useCompilerPlugins: ["typescript"]`），无需额外构建 TS。
3. TDesign 组件已构建并提交到 `miniprogram/miniprogram_npm/tdesign-miniprogram/`，无需再点「构建 npm」。
4. 保存后编译，进入「资源大厅」点任意资源，或直接用「编译模式」自定义进入
   `pkg-resource/detail/index`，参数 `id` 选择 `res-can-connect` 等（见下）。

## mock 与真实接口的对接点

- 页面只依赖 `services/api.ts` 的 `getResourceDetail({ id, mockState })`，其它逻辑（按钮/折叠/分享/导航）
  全在 `logic/` 的纯函数里，替换数据源不影响交互。
- 真实接口：`GET {BASE_URL}/api/v1/resources/{id}?org_id=&site_id=`，响应
  `{ code: 0, data: ResourceDetail, message: "ok" }`，字段口径见 `logic/types.ts`。
  在 `services/api.ts` 内把注释的 `wx.request` 实现替换 mock 即可。
- 认证：`services/auth.ts` 的 `ensureVerified()` 为对接点，真实环境接企业实名认证流程。
- 企业筛选传参：微信 `switchTab` 不支持 query，故经 `getApp().globalData.pendingBusinessFilter` 传递；
  商机页 `onShow` **读取后立即置 null**（读取即清空），资源大厅 `onShow` 亦会清空，保证用户之后手动
  切到商机 tab 时一定是「全部商机」，不残留上一次筛选。
- 对接意向弹层：本页仅通过 `showIntent` 与 `globalData.lastConnectIntent` 抛出对接事件，
  真实弹层由「对接工单」页面实现（本单不含）。

### 5 种 connect_state 的切换（截图复现用）

支持路由 query `mockState` 或直接按 id 切换，便于逐态截图：

| 状态 | 入口 id | mockState 参数 |
| --- | --- | --- |
| can_connect | `res-can-connect` | `mockState=can_connect` |
| requested | `res-requested` | `mockState=requested` |
| own_resource | `res-own` | `mockState=own_resource` |
| need_auth | `res-need-auth` | `mockState=need_auth` |
| closed | `res-closed` | `mockState=closed` |
| 404 空态 | `not-exist-id`（任意不存在 id） | — |

示例：`pkg-resource/detail/index?id=res-can-connect` 或 `...?mockState=requested`。

## 截图索引（均为开发者工具模拟器实拍）

| 文件 | 状态 |
| --- | --- |
| [01-can-connect.png](docs/screenshots/01-can-connect.png) | can_connect：按钮「我想对接」 |
| [02-requested.png](docs/screenshots/02-requested.png) | requested：按钮「已提交意向，查看进度」 |
| [03-own-resource.png](docs/screenshots/03-own-resource.png) | own_resource：按钮「这是我的发布」 |
| [04-need-auth.png](docs/screenshots/04-need-auth.png) | need_auth：按钮「认证后可对接」 |
| [05-closed.png](docs/screenshots/05-closed.png) | closed：按钮「资源已下架」置灰 |
| [06-not-found.png](docs/screenshots/06-not-found.png) | 404 空态 + 「返回资源大厅」 |
| [07-description-collapsed.png](docs/screenshots/07-description-collapsed.png) | 描述折叠（显示「展开」） |
| [08-description-expanded.png](docs/screenshots/08-description-expanded.png) | 描述展开（显示「收起」） |
| [09-business-filtered.png](docs/screenshots/09-business-filtered.png) | 点企业卡片后商机 tab 已按企业筛选 |
| [10-intent-popup.png](docs/screenshots/10-intent-popup.png) | can_connect 点击后对接意向弹层 |

截图抓取方式：`wechatide -c dsh-1 simulator_screenshot --project <repo> --path ...--optimize false`。
console/network 见 [docs/checks/console.log](docs/checks/console.log)、[docs/checks/network.log](docs/checks/network.log)（无 error/warning）。

## 测试命令与结果

| 命令 | 结果 |
| --- | --- |
| `npm run typecheck` | EXIT 0 |
| `npm test` | 4 文件 25 用例全通过 |

用例分组：connect_state→文案/可点性（7）、描述折叠（估算兜底 7 + 真实测量优先 1 + `decideOverflow` 2 + `decideOverflowByHeight` 2 = 12）、分享参数（4）、企业筛选导航（2），合计 25。

## 对接点与边界

- 微信 `switchTab` 不允许携带 query，故企业筛选经 `getApp().globalData.pendingBusinessFilter` 传递，
  商机页 `onShow` 读取后立即清空（不残留）；这是平台限制下的标准做法，见 `logic/business-nav.ts` 注释。
- 图片为合成渐变示意图，正式环境替换为对象存储 URL；`wx.previewImage` 传本地/网络路径均可。
- 描述折叠优先用**真实测量**：`.desc` 旁有隐藏测量节点 `#desc-measure`（与正文同宽/同字号/同行高，
  承载全文）与 `#desc-probe-line`（单行），页面用 `wx.createSelectorQuery().in(this).boundingClientRect()`
  取两者高度，`visibleLines = Math.round(contentHeight / lineHeight)`，再由纯函数
  `decideOverflow(visibleLines, 10)` 判定是否折叠（>10 折叠）。测量不可用（如节点未渲染）时回退到
  「等宽字符栅格」估算（`measureWrappedLines`），两条路径均可在 `docs/checks/unit.log` 的用例中看到。
  CSS 侧另用 `-webkit-line-clamp: 10` 兜底视觉折叠。
- 未接入真实后端、未接认证服务、未实现对接弹层业务（均为其他工单范围），README 已标注对接点。
