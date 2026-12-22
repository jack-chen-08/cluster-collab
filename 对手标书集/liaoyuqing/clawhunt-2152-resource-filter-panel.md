# 会员空间资源筛选面板（Clawhunt 2152 / S3-MINI-030）

微信原生小程序 + TypeScript + TDesign 小程序组件。实现资源列表页的筛选面板：底部弹层、分组标签选择、计数联动、已选条件条与状态序列化。

## 能力清单

- 筛选面板 `components/resource-filter-panel`：底部弹层（高度 80vh），四组筛选 —— 资源类型（单选）、资源分类（多选）、行业标签（多选，最多 5）、所在街道（按区县分组，多选，最多 10）。
- 标签选择器 `components/tag-picker`：复用 TDesign `t-check-tag`，管单选/多选、上限拦截、0 数量置灰与已选态。
- 共享状态 `stores/resource-filter.ts`：单例 `filterStore`，列表页与地图页共用；支持序列化成页面参数并完整还原。
- 列表页 `pages/resource-list`：已选条件条（横向滚动 + 关闭按钮）、筛选角标、列表刷新计数与最近触发原因。
- 模拟接口 `services/facets-api.ts` / `services/resource-api.ts`：42 条虚构资源，facets 计数与列表 total 同源计算。
- 单测 `tests/`：28 个用例，覆盖 300ms 防抖、分组计数、上限 5/10、置灰拦截、条件条删除刷新、序列化往返（含分隔符转义），以及分组键与 facets 取值白名单。

## 目录

```
miniprogram/
  app.ts|app.json|app.wxss|sitemap.json
  types/filter.ts               筛选类型定义
  mock/catalog.ts              资源类型/分类/行业/区县/街道字典
  mock/resources.ts            42 条虚构资源
  services/facets-api.ts       facets 计算 + 模拟请求
  services/resource-api.ts     列表查询 + 模拟请求
  stores/resource-filter.ts    状态、序列化、刷新回调
  utils/debounce.ts            可 flush/cancel 的防抖任务
  components/tag-picker/          标签选择器
  components/resource-filter-panel/ 底部筛选面板
  pages/resource-list/            列表页
  miniprogram_npm/              TDesign 构建产物（npm run build 生成，不入库）
tests/                          5 个测试文件
scripts/build-npm.mjs           调用开发者工具重新构建 npm
docs/evidence/                  AC1 三张证据图
docs/checks/                    类型检查/单测/构建日志与状态记录
```

## 运行与验证

```
npm install          # 安装依赖
npm run typecheck    # tsc --noEmit，退出码 0
npm test             # vitest run，5 个文件 28 个用例
npm run build        # 调用微信开发者工具 CLI 重新构建 miniprogram_npm
```

`npm run build` 需要本机安装微信开发者工具，默认路径 `E:\微信web开发者工具\wechatide.cmd`，可用环境变量 `WECHATIDE_CLI` 覆盖。首次打开项目前先执行一次，或在开发者工具里用「工具 - 构建 npm」生成 `miniprogram/miniprogram_npm`；该目录属于构建产物，按仓库约定不入库。

打开方式：微信开发者工具「导入项目」，目录选仓库根目录，AppID 使用测试号即可；`project.config.json` 已声明 `miniprogramRoot`、`useCompilerPlugins: [typescript]` 与手动 npm 打包目录。

## 页面参数

| 参数 | 含义 | 示例 |
| --- | --- | --- |
| `f` | 筛选状态序列化串：分组之间 `;`，分组前缀之后 `.`，同组取值之间 `|`；取值内的 `\`、`|`、`;` 前置 `\` 转义 | `f=rt.meeting_room;cat.space_rental|brand_service;ind.digital_economy;st.yunxi_street` |
| `open` | `1` 表示进入页面即展开面板 | `open=1` |
| `anchor` | 面板展开后滚动到指定分组：`category` / `industry` / `street` | `anchor=industry` |

序列化分组前缀：`rt` 资源类型、`cat` 资源分类、`ind` 行业标签、`st` 所在街道。分享路径由 `buildSharePath` 生成（`f` 值整体走 `encodeURIComponent`），`fromPageParams` 解析时会丢弃未知值并把行业裁剪到 5、街道裁剪到 10。

分隔符与转义：`. ` 只在分组前缀之后出现一次，`|` 分隔同组取值，`;` 分隔分组；取值内部若出现 `\`、`|`、`;` 则各自前置 `\` 转义（`a|b` 写成 `a\|b`）。解析先按未转义的 `;` / `|` 切分、再逐段去转义，所以含分隔符的取值也能完整还原。选 `|` 是因为本项目取值都是 `digital_economy` 这类标识符，本就不含 `|`；转义层是第二道保险，脏取值也不会串位。

## 计数与交互规则

- 每个分组的选项计数在「其它分组的当前条件」下计算，自身分组不参与过滤，因此同组多选不会互相清零。
- `count === 0` 且未选中的选项置灰；点击只触发 `blocked` 事件，不改变选择。已选中的 0 计数选项仍可点掉。
- 面板内任一选项变化后防抖 300ms，再请求一次 facets，刷新其它分组计数与页脚总数；连续点击只保留最后一次。
- 页脚「查看 N 条资源」的 N 取接口返回的 total，与列表接口 total 同源。
- 已选条件条每次删除一个标签即调用 `removeCondition`，同步删除 store 条件、触发一次列表刷新（`lastReason = remove-tag`）并累加刷新计数。

## 证据

- `docs/evidence/ac1-panel-expanded.png`：面板展开，四组筛选与页脚。
- `docs/evidence/ac1-zero-count-disabled.png`：已选共享工位 + 数字经济后，0 数量选项置灰、计数重算、页脚显示 7 条。
- `docs/evidence/ac1-selected-bar.png`：已选条件条 5 个可关闭标签、筛选角标 5、列表 3 条与刷新计数。
- `docs/checks/typecheck.log`、`docs/checks/unit-tests.log`、`docs/checks/build-npm.log`：命令原始输出与退出码。
- `docs/checks/ac-states.log`：AC / 状态项 / 期望 / 实测 / 证据文件 五列记录。
- `docs/checks/capture-commands.txt`：取证时使用的开发者工具命令原文。

## 已知边界

- 接口为本地模拟（`services/*` 中的 transport 可替换成 `wx.request`），没有真实后端联调。
- 面板展开定位使用 `scroll-into-view`，面板内容超出一屏时需要手动滚动查看底部街道分组。
- 地图页只共享同一份 store，未在此仓库内实现地图页面本身。
- 本机取证时 `simulator_screenshot` 需先 `close_project_window` 再 `open_project_window`：窗口刚打开时 automator 未就绪，截图会报 `waitForAutomatorReady timeout`；`--query` 经 cmd.exe 包装时 `&` 会被当命令分隔符截断，直调 `E:\微信web开发者工具\微信开发者工具.exe` 可避免，`;` / `|` 分别编码 %3B / %7C。