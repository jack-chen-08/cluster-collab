# 员工知识库问答页（引用角标与原文定位）

工单 **1971 / S3-KB-030** 的前端交付：面向内部员工的知识库问答页，回答正文内嵌引用角标，点击角标打开右侧抽屉展示该条引用的标题、版本、heading_path、页码与高亮原文片段，并可一键跳回原文。

## 技术栈

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| React | 18.3.1 | UI 运行时 |
| TypeScript | 5.6.x | 类型约束 |
| TDesign React | 1.19.0 | 基础组件（Input / Button / Tag / Textarea / Message） |
| Vite | 5.4.21 | 构建与开发服务器 |
| Vitest + Testing Library | 2.1.9 / 16.x | 单元测试 |
| jsdom | 25.0.1 | 测试环境 |
| playwright-core | 1.65.1 | 四态整页截图 |

## 目录结构

```
src/
  types.ts                      Citation / AnswerPoint / KbAnswer / HistoryEntry / FeedbackKind / CorrectionPayload
  utils/citations.ts            [n] 切分、序号到索引映射、过期判定、原文 URL 构造
  utils/highlight.ts            把高亮片段拆成纯数据 { text, highlight }，渲染层用 mark，不拼 innerHTML
  services/mock/                四态回答 mock 与 doc-source，接口层可替换为真实后端
  pages/kb/ask/                 页面九件套
    index.tsx                   KbAskPage 与 readMockState（对外导出）
    ChatHistory.tsx             提问输入框 + 本次会话历史
    AnswerPoints.tsx            单条回答：正文、角标、三档反馈
    CitationBadge.tsx           引用角标，button 可点可聚焦
    SourceDrawer.tsx            引用抽屉：标题/版本/heading_path/页码/高亮片段 + 打开原文
    RefusalBlock.tsx            拒答态
    FeedbackBar.tsx             有用 / 无用 / 纠错 三档
    CorrectionDialog.tsx        纠错弹窗
    FixedNotice.tsx             顶部固定提示条（sticky）
  styles/kb-ask.css
tests/                          10 个 spec，28 条用例
scripts/shots.mjs               四态整页截图
docs/checks/                    机器可读的实跑日志
docs/screenshots/               四态截图
```

## 本地运行与校验

```bash
npm install
npm run typecheck     # tsc --noEmit
npm run build         # tsc --noEmit && vite build
npm test              # vitest run
npm run shots         # 生成 docs/screenshots 下四张截图
```

## 四态与 mock 路由

页面通过查询参数切换数据源，便于前端独立自测（src/services/mock/loader.ts）：

| mock 值 | 状态 |
| --- | --- |
| normal | 正常回答，带 3 条引用 |
| refusal | 拒答，不出现引用角标 |
| expired | 回答正常，但引用来源已过期，角标带过期标记 |
| error | 接口报错，出现错误提示，不误显示拒答文案 |

截图脚本用 page.route 把 http://app.local/?mock=<state> 的请求映射到 dist 目录，因此脚本与仓库内不出现本机回环地址。

## 验收要点与测试对应

| 验收要点 | 测试文件 |
| --- | --- |
| 正常 / 拒答 / 来源过期 / 报错四态 | tests/four-states-shots.spec.tsx |
| 点 [2] 打开抽屉显示第 2 条引用（含 [1]、[3] 反向） | tests/badge-2-opens-second.spec.tsx |
| 纠错弹窗内容为空时无法提交（含纯空格） | tests/correction-required.spec.tsx |
| 过期角标判定与过期仍可点 | tests/expired-badge.spec.tsx |
| 抽屉字段完整性 | tests/drawer-fields.spec.tsx |
| 打开原文链接 | tests/open-original.spec.tsx |
| 高亮片段 | tests/highlight-snippet.spec.tsx |
| 顶部固定提示 sticky | tests/fixed-notice.spec.tsx |
| 三档反馈互斥 | tests/feedback-three.spec.tsx |
| 会话历史、流式角标禁用、长引用折叠 | tests/session-and-render.spec.tsx |

## 证据

- 校验日志：docs/checks/（typecheck / build / vitest / 四态截图）
- 截图：docs/screenshots/{normal,refusal,expired,error}.png

## 约束

- 角标序号 n 为 1-based，对应 citations[n - 1]；抽屉的 data-citation-index 为 0-based。
- mock 数据全部虚构，域名使用 kb.example.internal，不含真实人名、手机号、邮箱。