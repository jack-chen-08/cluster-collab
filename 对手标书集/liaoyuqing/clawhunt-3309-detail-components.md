# 详情类页面通用组件（PageHeader / DetailDrawer / DescriptionList / SectionCard）

会员空间平台工作台前端的详情类页面通用组件库。四个组件覆盖详情页的骨架：页头与 URL 同步标签页、可深链的右侧详情抽屉、标签-值描述列表、可折叠分区卡片。附一个使用虚构企业数据的演示页 `/demo/detail`。

技术栈：Vite 5 + React 18 + TypeScript 5 + TDesign React + react-router-dom 6；测试为 Vitest 2 + @testing-library/react 16 + jsdom。

## 截图

| 截图 | 说明 |
| --- | --- |
| `docs/screenshots/01-page-header.png` | 默认页头：标题、副标题、状态标签、主/次/更多操作、URL 同步标签页 |
| `docs/screenshots/02-drawer-deeplink.png` | 带 `drawer=company:c-1002` 的链接直接打开抽屉并加载该记录 |
| `docs/screenshots/03-description-list.png` | 七种值类型对照：money 显示 1,234.56、负数、空值统一显示破折号 |
| `docs/screenshots/04-phone-no-permission.png` | 无权限码时 maskedPhone 只显示脱敏号码，没有「查看」按钮 |
| `docs/screenshots/05-phone-with-permission.png` | 有权限码点击「查看」后展示完整号码，审计记录新增 1 条 |
| `docs/screenshots/06-drawer-navigate.png` | 抽屉内「上一条 / 下一条」在同列表上下文切换，计数联动 |

## 运行与测试

```bash
npm install          # 安装依赖
npm run dev          # 本地开发服务，默认端口 5180
npm run build        # 类型检查 + 生产构建，产物在 dist/
npm test -- --run    # 一次性跑完全部 Vitest 用例
```

截图可复现：先 `npm run build`，再 `npm run preview`（端口 5181），另开一个终端执行 `npm run shots`，产物写入 `docs/screenshots/`。若预览端口不是 5181，用环境变量 `DEMO_PORT` 指定；若演示页部署在其他地址，用 `DEMO_BASE_URL` 指定完整地址。

演示页路由：`/demo/detail`。

## URL 约定

组件把「当前页面状态」放在地址栏，作为唯一真相源，因此刷新、前进后退、把链接发给同事都能复现同一视图。

| 参数 | 形态 | 行为 |
| --- | --- | --- |
| `tab` | `tab=business` | 页头标签页选中项。选中默认标签（`defaultTab`，默认第一个）时不写参数，保持地址干净；非法值回落到第一个标签且不报错；切换时保留其余参数 |
| `drawer` | `drawer=company:c-1002` | 抽屉打开状态，格式为 `对象类型:id`。缺冒号、空类型、空 id 一律忽略；对象类型不在白名单内不打开；id 不存在时抽屉打开并提示「记录不存在」；Esc 关闭后参数被移除 |

## 组件属性

### PageHeader

| 属性 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | 必填 | 页面标题 |
| `subtitle` | `string` | — | 副标题 |
| `fallbackPath` | `string` | 必填 | 没有浏览器历史时的返回目标 |
| `canGoBack` | `boolean` | 自动判断 | 强制指定能否后退；默认读 `history.state.idx > 0` |
| `onBack` | `() => void` | — | 自定义返回行为，传入后不再执行默认后退 / 回退 |
| `statusBadges` | `StatusBadge[]` | — | 状态标签区，`{ key?, label, theme? }` |
| `primaryAction` | `PageAction` | — | 主按钮，`{ key, label, theme?, variant?, disabled?, onClick? }` |
| `secondaryAction` | `PageAction` | — | 次按钮 |
| `moreActions` | `PageAction[]` | — | 「更多」下拉项 |
| `tabs` | `PageTab[]` | — | 标签页，`{ key, label, content? }`，`content` 由 PageHeader 渲染 |
| `defaultTab` | `string` | 第一个标签 | 默认标签，选中时不写入 URL |
| `tabParamName` | `string` | `tab` | 标签页同步用的查询参数名 |
| `backLabel` | `string` | 返回 | 返回按钮的无障碍名称 |

### DetailDrawer

| 属性 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `objectType` | `string` | 必填 | 本抽屉负责的对象类型，如 `company` |
| `records` | `T[]`（`T extends { id: string }`） | 必填 | 列表上下文，决定上一条 / 下一条是否可用 |
| `titleOf` | `(record: T) => ReactNode` | 必填 | 抽屉标题 |
| `subtitleOf` | `(record: T) => ReactNode` | — | 抽屉副标题 |
| `renderContent` | `(record: T) => ReactNode` | 必填 | 抽屉主体 |
| `renderFooter` | `(record: T) => ReactNode` | — | 底部操作区 |
| `width` | `640 \| 960` | `640` | 抽屉宽度 |
| `paramName` | `string` | `drawer` | URL 参数名 |
| `allowedTypes` | `string[]` | `[objectType]` | 允许打开的对象类型白名单 |
| `notFoundText` | `string` | 记录不存在 | 记录缺失时的提示 |
| `closeOnEsc` | `boolean` | `true` | 是否响应 Esc 关闭 |
| `onClose` | `(target: DrawerTarget) => void` | — | 关闭回调 |
| `onNavigate` | `(target: DrawerTarget, record: T) => void` | — | 上一条 / 下一条切换回调 |

### DescriptionList

| 属性 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `fields` | `DescriptionField[]` | 必填 | 字段列表 |
| `columns` | `1 \| 2 \| 3 \| 4` | `2` | 网格列数 |
| `recordId` | `string` | `''` | 当前记录 id，随审计载荷上报 |
| `canViewPhone` | `boolean` | `false` | 是否具备查看完整手机号的权限码 |
| `onAuditView` | `(payload) => void` | — | 查看动作的审计回调，载荷为 `{ field, recordId, action: 'view_phone' }` |
| `auditOnce` | `boolean` | `true` | 同一字段是否只审计一次 |
| `emptyText` | `string` | `—` | 空值文案 |

`DescriptionField`：`{ key, label, type?, value?, href?, tagTheme?, tags?, span? }`。`type` 取值 `text`（默认）、`money`、`date`、`tag`、`link`、`copyable`、`maskedPhone`；`money` 的 `value` 传整数分，展示时按元保留两位小数并加千分位（`123456` → `1,234.56`）；`span` 为跨列数，超过列数时按列数截断。

### SectionCard

| 属性 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `title` | `string` | 必填 | 卡片标题 |
| `subtitle` | `string` | — | 标题右侧的说明文字 |
| `actions` | `ReactNode` | — | 标题右侧操作区 |
| `collapsible` | `boolean` | `false` | 是否可折叠；折叠按钮带 `aria-expanded` / `aria-controls` |
| `defaultCollapsed` | `boolean` | `false` | 初始折叠 |
| `onToggle` | `(collapsed: boolean) => void` | — | 折叠状态回调 |
| `bordered` | `boolean` | `true` | 是否显示边框 |
| `className` | `string` | — | 外层类名 |

## 类型定义

`src/types/index.ts` 集中导出 `StatusBadge`、`PageAction`、`PageTab`、`PageHeaderProps`、`DrawerTarget`、`DetailDrawerProps`、`DescriptionValueType`、`DescriptionField`、`PhoneAuditPayload`、`DescriptionListProps`、`SectionCardProps`；`src/components/index.ts` 统一再导出，业务页从 `src/components` 一处引入即可。

## 目录结构

```text
src/
  components/PageHeader/       页头 + URL 同步标签页
  components/DetailDrawer/     可深链详情抽屉（含参数解析函数）
  components/DescriptionList/  描述列表与七种值渲染器
  components/SectionCard/      可折叠分区卡片
  components/index.ts          统一出口
  hooks/useUrlState.ts         URL 参数局部更新
  types/index.ts               公共类型
  utils/formatMoney.ts         整数分转元
  utils/maskPhone.ts           手机号脱敏
  utils/formatDate.ts          日期展示
  mock/demoData.ts             虚构演示数据
  pages/demo/DetailDemo.tsx    /demo/detail 演示页
  test/setup.ts                Vitest 环境准备
docs/screenshots/              实跑截图
scripts/capture.mjs            Playwright 截图脚本
```

## 与后续工单的 mock 对接点

本单不依赖其他工单，接入真实接口时改这几处即可：

1. **数据源**：`src/mock/demoData.ts` 的 `demoCompanies` 与 `findCompany` 换成 `GET /api/v1/companies/{id}`。抽屉与服务端对齐的是 `records` 数组（列表上下文），分页列表请传入「当前页」的记录，上一条 / 下一条只在当前页内切换。
2. **权限码**：`canViewPhone` 由 IAM 权限服务下发，当前演示页用开关模拟（`src/pages/demo/DetailDemo.tsx` 中的 `Switch`），接入时替换为权限 hook 的返回值。
3. **审计回调**：`onAuditView` 的载荷是 `{ field, recordId, action: 'view_phone' }`，接到审计服务的写入接口即可；演示页把它记进页面内的审计列表。
4. **列表字段**：`DescriptionField[]` 由页面层拼装，若后端直接下发字段配置，把接口返回映射到该结构即可，组件不需要改。
5. **标签页内容**：`PageTab.content` 由页面层提供，接入真实页面时把各标签页的业务组件传进去。

## 测试

用例按验收标准组织，文件名与用例名带 `AC1`–`AC4` 前缀便于对照：

| 文件 | 覆盖 |
| --- | --- |
| `src/utils/__tests__/formatMoney.test.ts` | AC3 金额格式化（含负数、大额、空值） |
| `src/components/__tests__/DescriptionList.test.tsx` | AC3 渲染断言、AC4 权限与审计 |
| `src/components/__tests__/PageHeader.test.tsx` | AC2 标签页与 URL 双向同步、返回逻辑 |
| `src/components/__tests__/DetailDrawer.test.tsx` | AC1 深链打开、参数解析、Esc、上一条 / 下一条、宽度 |
| `src/components/__tests__/SectionCard.test.tsx` | 折叠与无障碍属性 |
| `src/pages/demo/DetailDemo.test.tsx` | 演示页上的 AC1–AC4 端到端断言 |

## 已知边界

- 抽屉只做右侧、640 / 960 两档；抽屉内不做表单态与未保存拦截。
- 上一条 / 下一条依赖调用方传入的 `records`，不自行请求后续页。
- `maskedPhone` 的脱敏规则固定为保留前 3 后 4，非 11 位号码做通用星号处理。
- 金额展示只做格式化，不做币种与汇率换算；金额一律以整数分传入。
- 折叠卡片的隐藏用 `hidden` 属性而非卸载，表单类内容折叠时不会丢输入。

演示页中的企业、人名、电话、信用代码全部为虚构数据，与任何真实主体无关。

