# clawhunt-2277-faq-support

会员空间平台小程序 · FAQ 客服页。微信原生小程序 + TypeScript + TDesign，全部接口走本地 mock，
不依赖任何后端即可编译运行、跑测试、复现截图。

## 覆盖的需求

| AC | 内容 | 落在哪 |
| --- | --- | --- |
| AC1 | 连续输入时只在停止 400ms 后发出一次搜索请求 | `miniprogram/utils/debounce.ts` + `miniprogram/pages/support/faq/logic.ts` |
| AC2 | 搜索结果中关键词高亮显示 | `miniprogram/utils/highlight.ts` + `components/search-suggest/` |
| AC3 | 点「没用」并选择原因后按钮变已反馈、不能重复提交 | `miniprogram/utils/feedback.ts` + `miniprogram/pages/support/faq-detail/logic.ts` |
| AC4 | 搜索无结果时出现转人工与问问管家两个入口、跳转参数正确 | `miniprogram/utils/query.ts` + `miniprogram/utils/navigation.ts` |

## 目录

```
miniprogram/
  utils/          debounce / highlight / feedback / paging / query / entry / navigation / demo  —— 纯逻辑，无 wx 依赖
  mocks/          types / faq-data（6 分类 54 条，热门 10 条）/ api（搜索、分类分页、详情、相关问题、反馈）
  components/     search-suggest —— 搜索下拉，逐段渲染高亮
  pages/
    support/faq/index            帮助中心首页：搜索框 + 热门 10 条 + 分类浏览
    support/faq-detail/index     问题详情：富文本答案 + 相关问题 + 有用/没用反馈
    support/handoff/index        转人工落地页（桩，回显来源）
    butler/chat/index            管家对话落地页（桩，回显搜索词）
    mine/index                   「我的」入口（帮助中心）
tests/            vitest，9 个 spec / 84 条用例
docs/screenshots/ 模拟器实拍 12 张 + INDEX.md（文件名 / 入口参数 / 画面文案原文）
docs/checks/      verify.log（build:npm + tsc + vitest 完整输出）与 ac1–ac4 分项取证日志、data-and-paging.log
```

## 跑起来

```bash
npm install                 # tdesign-miniprogram 与测试依赖
npm run verify              # build:npm → tsc --noEmit → vitest run，三步全绿再往下
```

三步的预期输出（完整原件见 [`docs/checks/verify.log`](docs/checks/verify.log)）：

```
> node scripts/build-npm.mjs
[build-npm] tdesign-miniprogram@1.18.0 → miniprogram/miniprogram_npm/tdesign-miniprogram
[build-npm] 产物文件数 1191，总字节 1533408

> tsc --noEmit
（无输出即通过）

> vitest run
 Test Files  9 passed (9)
      Tests  84 passed (84)
```

另外有一条取证脚本 `npm run probe`：用 tsc 把 `scripts/ac-logs.ts` 编译到临时目录后直接跑，
把四条 AC 的过程数字打到 stdout，落进 `docs/checks/` 下的分项日志（`ac1-debounce.log` 等）。
它跑的是与单测同一批函数，只是输出成人能读的行。

在微信开发者工具里打开本目录即可编译；`miniprogram_npm` 由 `npm run build:npm` 生成，不进版本库。

## 设计要点

**逻辑与视图分离。** 每个页面的 `logic.ts` 只吃注入的依赖（一组返回 Promise 的 mock），返回一个纯状态对象；
`index.ts` 是薄薄一层 `Page()` 包装，把状态摊平成 `data`。所以「连续输入只发一次请求」「已反馈后不能再提交」
这类时序要求可以在 Node 里用假时钟精确断言，不需要开模拟器。

**反馈是状态机，不是页面上的 if。** `feedback.ts` 定义 idle / picking / submitting / submitted / failed 五态，
`canTap` 只在 idle 与 failed 为真，`submitted` 之后所有转换函数原样返回同一个对象。页面只读状态、不判断，「不能重复提交」是状态机的性质。

**高亮按字面匹配，不走正则。** 用户输入里的 `.`、`(`、`*` 都是普通字符，用 `indexOf` 循环切段，切分前后拼接恒等于原文。

## 截图取证

十二张图都是本机微信开发者工具模拟器实拍（429×926），逐张的入口参数与画面文案原文见
[`docs/screenshots/INDEX.md`](docs/screenshots/INDEX.md)。模拟器的元素级输入指令在本机不可用时，
状态通过页面的 `demo` 入口参数构造，而 `demo` 分支调用的仍是同一套逻辑函数，`tests/screenshots.spec.ts` 守住这一点。
