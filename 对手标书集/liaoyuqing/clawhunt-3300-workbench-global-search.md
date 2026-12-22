# ClawHunt 工作台外壳：顶栏全局搜索

订单 3300【S2-WB-009】的交付仓库。实现顶栏全局搜索框、分组结果下拉、搜索结果页，并提供可扩展的本地搜索源注册接口。

- 技术栈：React 18 + TypeScript + Vite 5 + React Router 6 + TDesign React + MSW + Vitest
- 零外网依赖：接口由 MSW 在浏览器里拦截，测试用同等 handler；`npm install` 后即可离线构建、测试、截图

## 快速开始

```bash
npm install
npx msw init public --save   # 仓库已带 public/mockServiceWorker.js，一般不必重跑
npm run dev        # http://127.0.0.1:5173，顶栏即搜索框
npm run typecheck  # tsc --noEmit
npm test           # vitest run，11 个测试文件
npm run check:no-dsh   # 源码检索：确认没有 HTML 注入属性
npm run build      # tsc -b && vite build -> dist/
npm run preview    # http://127.0.0.1:4173 预览构建产物
npm run shots      # 需要先 preview；输出 docs/screenshots/*.png
```

## 目录结构

```text
src/
  layout/AppLayout.tsx        顶栏 + 内容区，搜索框挂在顶栏中间插槽
  search/
    SearchBox.tsx             组合输入框与下拉，快捷键与焦点管理
    SearchDropdown.tsx        分组结果、三态、最近搜索、查看全部
    useGlobalSearch.ts        防抖、取消、拼装分组、键盘索引
    searchClient.ts           GET /api/search 客户端（AbortController + 错误分类）
    highlightRanges.ts        区间归一化、命中计算、文本切片
    Highlight.tsx             用文本节点 + <mark> 渲染高亮
    providerRegistry.ts       registerSearchProvider 注册表
    pageProvider.ts           内置「页面」源：只匹配当前用户可见菜单
    recentSearches.ts         最近搜索按用户存 localStorage，上限 10
    typeMeta.tsx              类型图标与中文分组名
  pages/SearchResultsPage.tsx 结果页：类型标签页 + 分页
  mocks/                      MSW handler、内存数据、server/browser
tests/                        Vitest + Testing Library，逐条覆盖 AC
scripts/                      源码检索与截图脚本
docs/screenshots/             下拉与结果页截图
docs/checks/                  typecheck / test / scan / build 的完整输出与退出码
session-id.txt                交付会话标识（平台回填用）
```

## 接口契约

`GET /api/search?q=<关键词>&types=<逗号分隔类型>&limit=<每组上限>`：

```json
{
  "groups": [
    {
      "type": "company",
      "items": [
        {
          "id": "c-01",
          "type": "company",
          "title": "云启智能科技",
          "subtitle": "智能制造 · 上海",
          "url": "/companies/c-01",
          "highlights": [{ "start": 0, "end": 2, "field": "title" }]
        }
      ]
    }
  ]
}
```

`highlights[].start/end` 是 UTF-16 下标（与 `String.prototype.slice` 一致），由服务端给出；前端只负责切片渲染。`types` 缺省表示全部类型，`limit` 缺省 5。

## 最近搜索

按用户隔离：键名 `clawhunt.recentSearches:<userId>`，最多 10 条，最新在前；重复关键词置顶并保留最新大小写；单条删除、整表清空；读到损坏 JSON 时降级为空列表。

## 扩展本地搜索源

```ts
import { registerSearchProvider } from './search/providerRegistry';

const unregister = registerSearchProvider({
  type: 'contract',          // 结果归属的分组类型
  labelKey: 'local.contracts', // 同一 type 下多个来源的去重键
  search: (keyword) => [
    {
      id: 'local:c-1',
      type: 'contract',
      title: '云启智能科技 · 年度服务合同',
      subtitle: '本地缓存',
      url: '/contracts/c-1',
      highlights: [],
    },
  ],
});

unregister(); // 组件卸载时调用
```

注册后每次搜索都会调用 `search(q)`，结果与接口结果按 `type` 合并且按 `url` 去重；内置「页面」源就是一个普通注册项，它只从当前用户可见菜单里匹配，隐藏菜单不会出现在结果中。

## 键盘与交互

| 操作 | 行为 |
| --- | --- |
| `/` | 焦点进入搜索框（输入框内不劫持） |
| 输入 ≥2 字 | 防抖 300ms 后请求，新输入立即中止上一请求 |
| ↑ / ↓ | 在下拉条目间移动并循环，滚动跟随 |
| Enter | 有选中项跳到该条 `url`；无选中项进入 `/search?q=` |
| Esc | 关闭下拉，焦点留在输入框 |
| 点击「查看全部结果」 | 进入 `/search?q=<当前词>` |

## 逐条验收对照

| AC | 实现 | 证据 |
| --- | --- | --- |
| 1 连续 3 次输入只有最后一次请求未取消 | `searchClient.ts` 的 AbortController；`useGlobalSearch.ts` 的 effect 清理 | `tests/ac1-cancel.test.tsx`（三条请求的 `signal.aborted` 断言） |
| 2 输入 1 个字不发请求 | `useGlobalSearch.ts` 的 `MIN_QUERY_LENGTH = 2` | `tests/ac2-min-chars.test.tsx` |
| 3 高亮用文本节点拼接，不用 HTML 注入 | `Highlight.tsx` 只产出字符串与 `<mark>`；`highlight.ts` 做区间归一化 | `tests/ac3-highlight.test.tsx`、`tests/ac3-source-scan.test.ts`、`npm run check:no-dsh` |
| 4 上下键 + Enter 跳转 | `SearchBox.tsx` 的 `handleKeyDown` | `tests/ac4-keyboard.test.tsx` |
| 5 最近搜索最多 10 条 | `recentSearches.ts` 的 `RECENT_LIMIT = 10` | `tests/ac5-recent.test.ts` |

补充覆盖：`tests/dropdown-states.test.tsx`（加载/空/失败三态、重试、每组 5 条、类型图标、本地源合并、`/` 与 Esc、最近搜索增删）、`tests/results-page.test.tsx`（标签页、每页 10 条、翻页、参数校验、失败重试）、`tests/page-provider.test.ts`（隐藏菜单不出现）、`tests/msw-integration.test.tsx`（真实 MSW handler 端到端）。

## 截图

`docs/screenshots/` 下五张：`dropdown-groups.png`（分组下拉 + 高亮）、`dropdown-recents.png`（最近搜索）、`results-page.png`（结果页标签页 + 分页）、`results-empty.png`（空结果）、`results-error.png`（失败态）。截图由 `scripts/capture-screenshots.mjs` 用 Playwright 对 `npm run preview` 的实际构建产物截取。

## 实现取舍

- 高亮渲染不拆分嵌套元素：一次遍历把纯文本与 `<mark>` 交错输出，文本始终是文本节点，天然没有 HTML 解析面。
- 防抖与取消分离：防抖只控制“什么时候发”，取消由 effect 清理与客户端 `abort()` 双重保证，因此即使请求已在途也会立刻中断。
- 下拉与键盘共用同一份 `groups` 数据，且每组在进入状态前按 `limit` 截断，避免「看得见 5 条、键盘却能选到第 8 条」。
- 结果页把「全部」标签页放在首位，其余标签按实际返回条数生成，空类型不占位。

## 已知边界

- 结果页分页在前端完成（每页 10 条），因为 mock 接口一次返回该类型的全部命中；真实后端若分页，替换 `toPagedList` 的取数层即可。
- 高亮区间由服务端提供；本地源可以省略 `highlights`，前端会用关键词实时计算一次兜底。
