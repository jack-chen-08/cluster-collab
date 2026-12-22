# 员工 AI 助手：引用来源面板与点赞点踩

工单 S5-ASST-014 的交付实现。回答正文里的 `[1]`、`[2,3]`、`[1-3]` 上标可点，点开右侧「引用来源」面板并滚动、高亮到对应条目；每条回答下方有点赞/点踩反馈，点踩必须选原因，选「越权内容」会触发复核队列优先标记与审计通知；无权查看的引用只显示编号、标题、分类与版本，不出现片段原文。

仓库分两半，可以各自独立跑：

| 目录 | 内容 | 测试 |
| --- | --- | --- |
| `frontend/` | React 18 + Vite 的工作台页面、引用面板、高亮解析、反馈弹层 | vitest 40 例（jsdom） |
| `backend/` | FastAPI 反馈接口、引用接口、唯一键 upsert、outbox 副作用 | pytest 32 例（真 PostgreSQL） |
| `scripts/` | 一键校验、证据采集、浏览器截图 | — |
| `docs/checks/` | 每次跑出来的原始日志（数字均从运行结果读回） | — |
| `docs/screenshots/` | Chromium 实拍的五张界面图 | — |

## 界面与交互

- 上标由 `frontend/src/components/AnswerBlock.tsx` 渲染成 `button.citation-mark`，每段回答按 `[n]` 切段，正文其余部分逐字保留。
- 点开引用面板的顺序是固定的四步：`open → frame → scroll → highlight`。面板要等列表有布局之后才能滚动，所以先 `flushSync` 把抽屉同步挂进 DOM，再在 `requestAnimationFrame` 里轮询目标卡片，最多等 40 帧；卡片出现后只调一次 `scrollIntoView`，随后高亮 2000 毫秒。卡片始终不出现时记录为「引用缺失」，不会把面板留在顶部。
- 高亮不是整段染色：`frontend/src/utils/highlight.ts` 先取问题与片段的最长公共短语（长度下限 3、上限 6 个），再把交集区间合并成不重叠的 `<mark>`，未命中的文字原样输出，拼接回去与原文逐字相同。
- 反馈弹层里点踩必须选原因，原因为空时确认键禁用；备注上限 200 字，计数实时显示；提交成功后按钮进入已选态并显示「已反馈：没帮助 · 越权内容」这样的状态文案；失败时恢复原状态并给出重试提示。
- 无权查看的引用显示「该内容已无权查看」，没有片段节点、没有高亮节点、也没有「在知识库中打开」按钮；有更高版本的条目会附「该条目已有新版本」提示与跳转链接，跳转走站内路由而不是整页刷新。

## 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/assistant/messages/{message_id}/feedback` | 提交反馈；同一 (消息, 用户) 重复提交只留最后一条 |
| GET | `/api/assistant/messages/{message_id}/feedback` | 读回当前反馈 |
| GET | `/api/assistant/messages/{message_id}/citations` | 引用列表；无权查看的条目 `snippet` 为空、`masked` 为真 |

写入用一条 `INSERT .. ON CONFLICT (message_id, user_id) DO UPDATE`，`created_at` 不在更新列里，所以首次提交时间不会被后续覆盖。两个并发首次提交会在唯一键上撞车之前先抢同一对 advisory lock，`outbox` 因此只会有一条事件。审计通知不在请求路径上发送，而是落到 outbox 由后台 worker 消费，worker 失败重试三次后记 `failed_at`。

## 本地跑

前端：

```
cd frontend
npm install
npm run dev          # 开发服务
npm run test:run     # 40 例组件与工具测试
npm run typecheck    # tsc --noEmit
npm run build        # 产物到 frontend/dist
```

后端需要一台 PostgreSQL，连接串由 `ASSISTANT_DB_URL` 给出，默认值指向本机 55433 端口的 `assistant_feedback` 库。表结构在启动时由 SQLAlchemy 建好，测试每例会清空数据表。

```
cd backend
python -m pip install -r requirements.txt
python -m pytest tests -q
```

## 证据怎么来

三个脚本按顺序跑，产出的日志与截图都在仓库里，可以对照复核：

```
node scripts/verify-frontend.mjs     # 类型检查 + 测试 + 构建，日志写 docs/checks/01..03
python scripts/record-backend-evidence.py   # 后端测试 + 四个验收点的读回数据，写 04 与 ac2/ac3/ac4
node scripts/screenshot.mjs          # 起静态预览后拍照，写 docs/screenshots 与 shots/dom-evidence.json
node scripts/evidence-logs.mjs       # 把浏览器里的实测值整理成 docs/checks/ac1-scroll.log
```

`screenshot.mjs` 会拦截反馈接口并用桩返回，浏览器部分只验证界面行为；真正的接口行为由后端用例与 `record-backend-evidence.py` 覆盖。`evidence-logs.mjs` 在断言不成立时直接以非零码退出，所以 `RESULT=PASS` 的日志一定是页面真的滚到了、也真的高亮了。

截图脚本在页面加载前改写 `Element.prototype.scrollIntoView` 记账，因此日志里的调用次数与目标卡片编号来自运行时，而不是脚本作者填的常数。

## 当前实测结果

| 项目 | 结果 |
| --- | --- |
| 后端测试 | 32 passed |
| 前端测试 | 5 个文件 40 例全部通过 |
| 类型检查 | 无错误 |
| 生产构建 | 成功，主包 307.93 kB（gzip 102.08 kB），样式 92.02 kB（gzip 10.25 kB） |
| 浏览器控制台 | 五个场景均为 0 条错误 |
| 点击上标 | 步骤依次为 open, frame, scroll, highlight；滚动调用 1 次，目标为第 3 条；高亮卡片 1 张 |
| 重复提交 | 两次提交后表内 1 行，原因为后者，首次时间未变 |
| 越权内容 | 复核队列标记 1 次且为高优先，审计通知经 outbox 投递 1 次；非越权原因两个桩均 0 次 |
| 无权查看 | 响应 4 条引用中 1 条被裁剪，受保护串在响应体中出现 0 次 |

## 约定

- 数据全部虚构，不含真实客户、真实人名与真实业务数字。
- 受保护的片段原文是「季度分成按 7 比 3 结算」，任何层级都不应把它送到无权用户手里。
- 反馈原因枚举固定为：答非所问、引用错误、内容过时、越权内容、其他；英文别名在入库前归一。
