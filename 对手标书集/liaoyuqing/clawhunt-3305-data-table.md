# DataTable&lt;T&gt; 泛型数据表格（TDesign React）

面向会员空间平台后台的通用表格组件：列定义即查询条件，筛选、排序与分页全部交给服务端；查询条件、
排序、页码与每页条数写入地址栏；列的显示隐藏、拖拽排序与左右固定在 `localStorage` 中按 `tableKey` 持久化；
缺少权限码的列在渲染前被过滤；加载骨架、空态、错误态与重试开箱即用。

演示页内置 1000 条虚构会员企业数据，用于验证上述全部能力。

## 技术栈

| 依赖 | 版本 |
| --- | --- |
| React / React DOM | 18.3 |
| TDesign React | 1.19 |
| TypeScript | 5.9（`strict`） |
| Vite | 5.4 |
| Vitest + Testing Library | 2.1 / 16.x |

Node.js 22 与 pnpm 11 为验证环境；npm 亦可安装依赖。

## 安装与运行

```bash
pnpm install --prefer-offline
pnpm dev        # 开发服务器，终端会打印本地访问地址
pnpm build      # 类型检查 + 生产构建，产物在 dist/
pnpm preview    # 预览构建产物
```

演示页位于 `/demo/table`；在地址后追加 `?fail=1` 可以让首次请求失败，用于观察错误态与重试。

## 测试与类型检查

```bash
pnpm test                 # Vitest：单元与集成测试（jsdom）
pnpm typecheck            # tsc --noEmit，包含正向类型用例
pnpm typecheck:negative   # 负向类型门禁：dataIndex 不是 T 的字段时必须编译失败
pnpm verify               # 依次执行以上三步与生产构建
```

`pnpm typecheck:negative` 的语义与其他脚本相反：`tests/types/invalid-data-index.tsx` 中的列把
`dataIndex` 写成 `companyName`（`Organization` 上不存在），编译必须报错才算通过。脚本会打印真实的
`TS2322` 诊断并以退出码 0 结束；若该文件意外编译成功，脚本以退出码 1 失败。

## 目录结构

```text
src/
  components/DataTable/
    DataTable.tsx          组件主体：工具栏、查询区、批量栏、表格、错误/骨架/空态
    QueryForm.tsx          由列定义生成的查询区，超过 3 个条件折叠
    ColumnSettingsPanel.tsx 列设置面板：显示隐藏、拖拽排序、左右固定
    DataTableSkeleton.tsx  首屏骨架
    useTableUrlState.ts    URL 状态同步（读取、写回、popstate）
    useColumnSettings.ts   列设置的 localStorage 持久化
    urlState.ts            地址栏参数的解析与序列化（纯函数）
    columnSettings.ts      顺序、隐藏、固定的纯函数与归一化
    searchFields.ts        从列定义推导查询字段
    permissions.ts         权限码判定
    types.ts               全部公开类型
    index.ts               barrel 导出
  demo/
    DemoTablePage.tsx      演示页
    data/organizations.ts  1000 条虚构数据（固定种子）
    mock/tableService.ts   服务端分页/筛选/排序的模拟实现
  App.tsx / main.tsx / styles.css
tests/
  unit/                    纯函数与查询区测试
  integration/             AC1–AC4 的组件级测试
  types/                   正向与负向类型用例
docs/checks/               可复跑命令的真实输出
docs/screenshots/          演示页、列设置、错误态的浏览器截图
scripts/                   verify 与负向类型门禁
```

## DataTable 属性

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `columns` | `DataTableColumn<T>[]` | 必填 | 列定义，`dataIndex` 只能是 `T` 的字段 |
| `request` | `(params) => Promise<{ list, total }>` | 必填 | 服务端数据源，收到 `page`、`pageSize`、`sort`、`query` |
| `rowKey` | `keyof T` | 必填 | 行唯一键 |
| `tableKey` | `string` | 必填 | 列设置的持久化命名空间 |
| `title` / `description` | `string` | 无 | 工具栏标题与说明 |
| `selectable` | `boolean` | `false` | 开启多选列与批量操作栏 |
| `permissions` | `string[]` | `[]` | 当前用户持有的权限码，`*` 表示全部 |
| `pageSizeOptions` | `number[]` | `[10, 20, 50, 100]` | 每页条数选项 |
| `defaultPageSize` | `number` | `20` | 默认每页条数 |
| `onExport` | `(params) => void` | 无 | 点击导出时回调，参数为当前查询条件 |
| `exportLabel` | `string` | `导出` | 导出按钮文案 |
| `batchActions` | `ReactNode` | 无 | 批量操作栏中的自定义动作 |
| `onSelectionChange` | `(rows: T[]) => void` | 无 | 选中行变化回调 |
| `emptyText` / `errorTitle` | `string` | 暂无数据 / 数据加载失败 | 空态与错误态文案 |

## 列定义属性

| 属性 | 类型 | 说明 |
| --- | --- | --- |
| `colKey` | `string` | 列唯一标识，列设置与拖拽顺序都基于它 |
| `title` | `string` | 表头文案 |
| `dataIndex` | `Extract<keyof T, string>` | 单元格取值字段，写错字段名直接类型报错 |
| `search` | `{ type, key?, label?, options? }` | 生成查询条件；`type` 为 `text` / `select` / `dateRange` / `numberRange` |
| `sortable` | `boolean` | 开启服务端排序 |
| `copyable` | `boolean` | 单元格显示复制按钮 |
| `permissions` | `string \| string[]` | 需要的权限码，任一命中即渲染 |
| `width` / `minWidth` / `align` / `ellipsis` / `fixed` | TDesign 列属性 | 透传给 TDesign Table |
| `cell` / `render` | TDesign 渲染函数 | 自定义单元格，优先于默认渲染 |

## 最小用法

```tsx
import { DataTable, type DataTableColumn } from './components/DataTable';

interface Member {
  id: string;
  name: string;
  tier: 'gold' | 'silver';
  joinedAt: string;
}

const columns: DataTableColumn<Member>[] = [
  { colKey: 'name', dataIndex: 'name', title: '企业名称', sortable: true, copyable: true, search: { type: 'text' } },
  {
    colKey: 'tier',
    dataIndex: 'tier',
    title: '会员等级',
    search: {
      type: 'select',
      options: [
        { label: '金卡会员', value: 'gold' },
        { label: '银卡会员', value: 'silver' },
      ],
    },
  },
  { colKey: 'joinedAt', dataIndex: 'joinedAt', title: '入驻日期', search: { type: 'dateRange' } },
];

export function MemberTable() {
  return (
    <DataTable<Member>
      columns={columns}
      rowKey="id"
      tableKey="member-list"
      title="会员企业"
      permissions={['org:contact']}
      request={({ page, pageSize, sort, query }) => memberApi.list({ page, pageSize, sort, query })}
    />
  );
}
```

把任意一个列表页换成这段代码即可：查询区、分页、排序、列设置、权限过滤与三态渲染都由组件承担，
页面只需要提供列定义与返回 `{ list, total }` 的 `request`。

## 地址栏参数

| 参数 | 说明 |
| --- | --- |
| 各查询字段的 key（默认取 `dataIndex`） | 文本、下拉值；范围用 `左..右`，空侧留空，例如 `2021-01-01..2021-12-31`、`100..` |
| `page` | 页码，第 1 页省略 |
| `pageSize` | 每页条数，默认值省略 |
| `sort` | `字段:asc` 或 `字段:desc`，不排序时省略 |

非法值不会让页面崩溃：无法解析的页码、非选项内的每页条数、格式错误的排序都会回落到默认值；
页码超出结果总页数时会回落到最后一页并修正地址栏，而不是停在空列表上。

## 列设置的持久化

- 存储键：`clawhunt.datatable.<tableKey>.columns.v1`。
- 内容：`{ order: string[], hidden: string[], fixed: Record<string, 'left' | 'right'> }`。
- 代码中新增列时，用户已有的顺序不会被重置，新列追加在末尾；已删除的列会在下次保存时被清理。
- 权限码不足的列不会出现在表格与列设置面板中；用户重新获得权限后按原有顺序恢复。

## 状态与错误处理

- 首次请求未返回时渲染骨架屏；后续请求期间表格显示 TDesign 的加载遮罩。
- 请求失败渲染错误面板（`role="alert"`），保留当前查询条件；点击重试会以完全相同的参数重新请求。
- 返回空数组时渲染空态文案；`total` 与分页始终以服务端返回值为准。
- 请求带序号，快速切换条件时旧响应不会覆盖新结果。

## 界面截图

| 页面 | 截图 |
| --- | --- |
| 入口页 | ![入口页](docs/screenshots/01-landing.png) |
| 演示表格（展开全部查询条件） | ![演示表格](docs/screenshots/02-demo-table.png) |
| 列设置面板（显示隐藏、拖拽、左右固定） | ![列设置](docs/screenshots/03-column-settings.png) |
| 错误态与重试（`?fail=1`） | ![错误态](docs/screenshots/04-error-retry.png) |

## 演示数据

`createOrganizations(1000, 3305)` 使用固定种子的 PRNG 生成：企业名称、行业、区域、等级、入驻日期、会员人数、
年费与归属部门全部虚构；联系人只保留姓氏与单字名，电话为掩码形式（例如 `139****0184`）。

## AC 对应关系

| AC | 实现 | 测试 |
| --- | --- | --- |
| 1. 筛选条件与第 3 页刷新后保持 | `useTableUrlState` + `urlState.ts` | `tests/integration/urlSync.spec.tsx`、`tests/unit/urlState.spec.ts` |
| 2. 隐藏并拖动列后刷新保持 | `useColumnSettings` + `ColumnSettingsPanel` | `tests/integration/columnSettings.spec.tsx`、`tests/unit/columnSettings.spec.ts` |
| 3. 缺少权限码的列不渲染 | `permissions.ts` + `DataTable` | `tests/integration/permissions.spec.tsx`、`tests/unit/permissions.spec.ts` |
| 4. 请求失败显示错误态，重试重新请求 | `DataTable` 请求状态机 | `tests/integration/errorRetry.spec.tsx` |
| 5. `typecheck` 通过且 `dataIndex` 不匹配时报错 | `DataTableColumn<T>` + 负向门禁 | `tests/types/valid-data-index.tsx`、`tests/types/invalid-data-index.tsx`、`pnpm typecheck:negative` |

复跑输出见 `docs/checks/`：安装、类型检查、负向门禁、测试、构建与干净克隆各一份日志。
