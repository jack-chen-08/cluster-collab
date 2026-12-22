# 商机看板前端（五列拖拽 · 受状态机约束）

会员空间平台工作台的 `/opps/board` 商机看板。五列布局，①②列作为入口只读，③④⑤列卡片可拖拽，
落点受状态机约束；拖拽中非法目标列置灰；放下后调用 `advance` 接口，失败则卡片回到原列并提示原因。

技术栈：React 18 + TypeScript + TDesign React + Vite + Vitest + Playwright。

---

## 1. 依赖与运行环境

| 项 | 版本 / 说明 |
| --- | --- |
| Node.js | 18 及以上（开发与验证使用 26.x） |
| 包管理器 | npm（仓库内提供 `package-lock.json`） |
| React / React DOM | ^18.3.1 |
| TDesign React | ^1.19.0 |
| TypeScript | ^5.7.2 |
| Vite | ^5.4.21 |
| Vitest + jsdom | ^2.1.8 / ^25.0.1 |
| Playwright | ^1.49.1（仅截图取证使用，用例不依赖浏览器） |

### 安装

```bash
npm ci
```

预期输出：逐包安装日志，结尾为 `added N packages` 且退出码 0。
首次安装后若需重新取证截图，请执行 `npx playwright install chromium` 准备好浏览器内核。

### 启动开发服务

```bash
npm run dev
```

预期输出：

```
  VITE v5.4.21  ready in xxx ms
  ➜  Local:   http://…:5192/
```

浏览器打开终端打印的地址即可看到看板，页头路径为 `/opps/board`。

### 生产构建与预览

```bash
npm run build     # tsc --noEmit && vite build
npm run preview   # 端口 4192
```

预期输出：`✓ built in …`，`dist/` 下产出 `index.html`、一个 css、一个 js。

### 单元测试

```bash
npm test
```

预期输出末行：`Tests  24 passed (24)`，退出码 0。

### 一键取证

```bash
npm run evidence
```

依次执行类型检查 → 单元测试 → 反向对照 → 构建 → 三态截图，产物落在 `docs/checks/` 与 `docs/shots/`。
退出码 0 表示五步全部通过。

---

## 2. mock 与外部账号说明

本单**不接任何真实后端、不依赖任何外部账号、不需要任何密钥**。

- 接口层集中在 [`src/lib/mockApi.ts`](src/lib/mockApi.ts)，对外只暴露 `api.fetchBoard()` 与 `api.advance()` 两个方法。
- 数据来自 [`mock/opps.json`](mock/opps.json)：44 张商机卡片（③10 张、②8 张、①8 张、④9 张、⑤9 张）、
  3 个会所、4 位负责人、4 种需求类型、4 种来源。企业名、人名均为虚构，不对应任何真实主体。
- `advance` 的业务规则在 mock 内实现，与后端约定一致：③→④ 要求 `partyConfirmed === true`，
  否则返回 `{ ok: false, reason: "双方意愿未全部确认" }`；④→⑤ 直接成功；其它目标列返回非法。
- 接入真实后端时只需替换 `mockApi.ts` 两个函数的实现，组件与用例都不用改：
  `fetchBoard` → `GET /opps/board`；`advance` → `POST /opps/{id}/advance`，请求体 `{ to }`。

---

## 3. 目录结构

```
src/
  types.ts                      领域类型与五列定义
  domain/transitions.ts         状态机迁移表 TRANSITIONS / canDrop / illegalColumnsFor
  lib/boardModel.ts             SLA 判定与格式化、分列、移动、筛选（纯函数）
  lib/mockApi.ts                接口桩（fetchBoard / advance）
  lib/notify.ts                 提示统一出口（便于用例 spy）
  pages/opps/board/index.tsx    看板页装配：拖拽状态、筛选状态、乐观推进
  pages/opps/board/Column.tsx   列容器：dragover / drop 拦截，非法列置灰
  pages/opps/board/OppCard.tsx  卡片：双方企业简称、负责人、SLA 倒计时
  pages/opps/board/FilterBar.tsx 顶部筛选：会所 / 负责人 / 需求类型 / 来源
  pages/opps/board/useAdvance.ts 乐观推进 + 失败回滚
mock/opps.json                  44 张卡片与四组字典
tests/                          5 个用例文件，共 24 个用例
scripts/negative-control.mjs     反向对照：把实现改坏，验证用例会变红
scripts/shots.mjs                三态截图 + PNG 魔数校验 + 机读证据
scripts/evidence.mjs             一键跑完上面全部并把日志落到 docs/checks/
docs/shots/                      三张 png 与 shots.json
docs/checks/ac-states.log        AC1 机读证据（AC编号|状态项|期望值|实测值|证据文件）
```

---

## 4. 状态机

```ts
export const TRANSITIONS: Record<ColumnId, ColumnId[]> = {
  c1: [],        // ① 待审供需：入口列，点击进入审核页
  c2: [],        // ② 推荐：入口列，点击打开推荐面板
  c3: ["c4"],    // ③ 意向确认 → ④ 商务洽谈
  c4: ["c5"],    // ④ 商务洽谈 → ⑤ 签约
  c5: [],        // ⑤ 签约：终态
};
```

- 起拖 ③ 列卡片时，非法目标列是 `①②⑤` 共 3 个；起拖 ④ 列时是 `①②③`；起拖 ⑤ 列时是 `①②③④`。
- 非法列的样式：`opacity: 0.45` 加 `filter: grayscale(1)`，并在列容器上打 `data-illegal="true"`。
- 非法列的 `dragover` 不调用 `preventDefault`，`drop` 直接丢弃，**不发起任何接口调用**，只弹一条「不允许停放到 X 列」的提示。
- ①② 列的卡片不带 `data-draggable`，`draggable=false`，点击分别打开「供需审核页」与「推荐面板」入口。

## 5. 乐观推进与回滚

`useAdvance` 的做法：

1. 拖拽放下时先深拷贝整表作为快照；
2. 本地把卡片移到目标列（乐观更新，用户立刻看到结果）；
3. 调 `api.advance`；
4. 失败则 `setCards(snapshot)` 整表回滚 —— 原列顺序与原索引完整还原，目标列数量不变；
5. 同时通过 `notify.error` 弹出提示，文案严格等于后端返回的 `reason`（如「双方意愿未全部确认」），不额外加前缀——提案里承诺了 `toast.error 文案 === payload.reason`，用例用 `toBe` 逐字校验。

## 6. SLA 倒计时

- 剩余 `<= 0` → 逾期，红色 `#E34D59`，文案「逾期 x」
- `0 < 剩余 <= 2 小时` → 即将到期，橙色 `#ED7B2F`
- 其余 → 正常，蓝色 `#0052D9`

页面每 60 秒推进一次倒计时（从剩余毫秒里扣减），不需要刷新。

## 7. 证据

| 文件 | 内容 |
| --- | --- |
| `docs/shots/board.png` | 正常看板：五列、44 张卡片、无置灰 |
| `docs/shots/dragging-illegal.png` | 拖拽中：起拖 ③ 列卡片，①②⑤ 三列置灰（opacity 0.45 / grayscale 1） |
| `docs/shots/advance-fail.png` | 失败提示：③→④ 失败，顶部红色提示「推进失败：双方意愿未全部确认」，⑤列卡片数不变 |
| `docs/checks/ac-states.log` | 上述三态的机读记录，共 20 行数据，字段固定为 `AC编号\|状态项\|期望值\|实测值\|证据文件` |
| `docs/checks/negative-control.log` | 反向对照：把 `illegalColumnsFor` 改成返回空、把回滚删掉，两个用例文件都必须变红 |
| `docs/checks/test.log` | 单元测试完整输出 |
| `docs/checks/build.log` | 构建完整输出 |
| `docs/shots/shots.json` | 截图时的原始读数（各列卡片数、置灰列、计算样式、浮层位置） |

## 8. 已知边界

- ①② 列的「审核页」与「推荐面板」只实现入口与占位说明，页面本体属于其它订单范围。
- mock 的 `advance` 不模拟网络延迟与并发；真实接入时需要补充请求去重。
- 拖拽使用浏览器原生 HTML5 Drag and Drop，未做移动端触摸适配（需求只覆盖桌面工作台）。
