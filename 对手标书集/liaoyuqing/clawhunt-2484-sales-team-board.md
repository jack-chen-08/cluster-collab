# 主管团队看板（S3-SALES-054）

会员空间平台「业务员工作台 v1」里的招商主管团队看板。单页路由 `/sales/team`，只对招商主管与会所负责人开放，顾问进来渲染 403 页。

页面四块：成员负荷表（七列、任一列可排序、阶段超时数 > 0 的单元格标红）、按成员拆分的漏斗堆叠条形图（每名顾问一行，按五个阶段分段着色）、转化概览（默认近 90 天，各阶段转化率与平均停留天数）、超时与即将回收清单（含转派弹窗与就地更新）。顶部范围切换只给会所负责人：可在某个主管团队与全会所之间切。

全部数据为虚构的演示数据，仅用于本单功能演示，不承载任何真实业务记录。后端接口未就绪，本单按需求用 mock 先行。

## 一、依赖与环境

| 项 | 版本 / 说明 |
| --- | --- |
| Node | 22 及以上（本机实测 Node 26.13.1） |
| React | 18.3.1 |
| react-router-dom | 7.18.7 |
| tdesign-react | 1.19.0（引入其样式包，页面控件以原生语义实现） |
| Vite | 7.3.8（开发与构建） |
| TypeScript | 5.9.3（`strict` / `noUnusedLocals` / `noUnusedParameters` 全开） |
| Vitest | 3.2.7 + jsdom 26.1.0 + Testing Library 16.3.3（单元与组件测试） |
| Playwright | 1.65.1（截图与 DOM 取证的 Chromium） |

**不需要**：后端服务、数据库、缓存、账号或密钥。看板只读本地 mock 模块，`npm install` 之后即可独立运行。

图表用纯 div + CSS 高度百分比绘制堆叠条，**没有引入 echarts / recharts / d3 等图表库**。

### 安装与运行

```bash
npm install          # 安装依赖，预计 ~55 s，末尾出现 added 196 packages
```

```bash
npm run dev          # 开发服务器，端口 5196（strictPort）
```

开发服务器起在 5196 端口，根路径会自动重定向到 `/sales/team`。

预览生产构建：

```bash
npm run build        # 生产构建，产物在 dist/，约 27 s
npm run preview      # 预览服务器，端口 4196（strictPort）
```

### 测试与取证

```bash
npm run typecheck    # tsc --noEmit，预期 EXIT=0 且无输出
npm run test:run     # vitest run，预期 Test Files 8 passed / Tests 76 passed
npm run verify       # 一条命令跑完 类型检查 → 测试 → 构建，原始输出落 docs/checks/
```

`npm run verify` 的预期末尾输出：

```
[01-typecheck] EXIT=0
[02-tests] EXIT=0        Tests  76 passed (76)
[03-build] EXIT=0        built in 29.60s
VERIFY=PASS
```

截图与画面数值取证（需要先 `npm run build` 并另开一个 `npm run preview`）：

```bash
npm run shots        # Playwright 真跑真截 8 张 PNG + shots/dom-evidence.json
npm run verify:shots # 断言画面数值，末行应为 VERIFY_SHOTS=PASS
npm run evidence     # 生成 docs/checks/ac*.log 逐条 AC 日志
npm run evidence:shots # 上面三步串起来跑
```

## 二、渲染安全与依赖边界

数据一律走 React 的文本子节点渲染，没有一处绕过转义。源码里不存在 `dangerouslySetInnerHTML`、不存在 `innerHTML` / `outerHTML` 赋值、不存在 `eval(` 与 `new Function`、不存在 `document.write`；`tests/security.spec.tsx` 另有两条例证把 `<script>alert(1)</script><img src=x onerror="alert(2)">` 这种形态的数据喂给成员表与超时清单，断言它被当**纯文本**显示、DOM 里不出现任何 `script` 或 `img` 节点。

运行时依赖只有 4 个（React 18.3.1、ReactDOM 18.3.1、react-router-dom 7.18.7、tdesign-react 1.19.0，全部 MIT）。`src/services/api.ts` 里唯一的网络常量是同源相对路径 `API_BASE = "/api"`，mock 模式下连 `fetch` 都不调用；全部 `src` 源码经正则扫描不含任何外部主机地址与裸 IP。逐条清单、许可证与出网边界见 [`docs/dependencies.md`](docs/dependencies.md)。

## 三、目录结构

```
src/
  main.tsx                        入口，挂载路由与全局样式
  App.tsx                         路由表：/sales/team + 未匹配路径回落
  pages/SalesTeamBoard/
    index.tsx                     页面编排（角色准入、范围状态、数据加载）
    MemberTable.tsx               成员表（七列、三态排序、超时标红）
    FunnelChart.tsx               漏斗堆叠条形图（每名顾问一行）
    ConversionPanel.tsx           转化概览（转化率 + 平均停留天数）
    OverdueList.tsx               超时与即将回收清单（转派 + 就地更新 + 失败回滚）
    ScopeSwitch.tsx               顶部范围切换（仅会所负责人）
    Forbidden403.tsx              403 页
  components/TransferDialog.tsx   转派弹窗（下拉只列同团队顾问）
  services/api.ts                 dashboard / transfer 两个调用（含 mock 开关）
  mocks/
    advisors.ts                   8 名虚构顾问与负荷数据
    funnel.ts                     五阶段分段数据 + 转化概览 + 默认 90 天
    overdue.ts                    7 条超时与即将回收条目
    perm.ts                       演示角色读取（?role= 只能取三个合法值）
  lib/
    perm.ts                       角色判定 canViewTeamBoard / scopeOptions
    sort.ts                       三态排序、数值/金额/文本比较、金额格式化
    chart.ts                      堆叠条几何 buildStackRow
  types/board.ts                  角色、阶段、顾问、清单条目、转化步骤等类型
  styles/board.css                样式（含 --board-danger: #d54941）
tests/                            8 个 spec，76 条用例
  security.spec.tsx               渲染安全与依赖边界（转义、无注入面、依赖白名单、同源请求）
scripts/
  verify.mjs                      类型检查 + 测试 + 构建，产物落 docs/checks/
  screenshot.mjs                  Playwright 截图 + DOM 取证 JSON
  verify-shots.mjs                断言截图与画面数值
  evidence-logs.mjs               从 DOM 取证生成逐条 AC 日志
  evidence-shots.mjs              截图 → 自检 → 日志三步串联
docs/
  screenshots/*.png + INDEX.md    8 张截图与纯文本索引
  checks/*.log                    机器可读日志
shots/dom-evidence.json           截图同源的 DOM 取证（不入库，脚本生成）
```

## 四、口径（与需求逐条对齐）

### 角色与准入（验收标准 1）

三档角色：`consultant` 顾问 / `supervisor` 招商主管 / `site_owner` 会所负责人。`canViewTeamBoard` 只放行后两者；顾问进入 `/sales/team` 时**就地渲染 403 页**——不是重定向到别处，也不是渲染一张空表。403 页有状态码「403」、标题「无权访问」、说明「该页面仅招商主管与会所负责人可访问」，并带 `data-testid="board-403"`。

演示时用 `?role=consultant` 直接复现；`readRoleFromSearch` 只认三个合法取值，其余一律回落到默认角色，非法参数不会提权。

### 超时标红（验收标准 2）

`overdueCount > 0` 的单元格加 `overdue-cell` 类，样式表里：

```css
.board-table td.overdue-cell {
  background: #fdecea;
  color: var(--board-danger); /* #d54941 */
  font-weight: 600;
}
```

组件测试断言该类存在（并由样式表文本断言它确实绑定到 `--board-danger` 的红色）；浏览器里取的 computed color 为 `rgb(213, 73, 65)`。反向对照：`overdueCount === 0` 的单元格（王强、周婷）既没有该类，颜色也是普通黑 `rgb(31, 39, 51)`。

### 转派与就地更新（验收标准 3）

清单行点「转派」→ 弹窗下拉只列**同一团队**的顾问（张伟属主管 A 团队，下拉恰好是李娜 / 王强 / 陈静 3 人，不含本人、不含 B 团队）→ 确认 → 调 `POST /api/transfer`（本单为 mock）→ 成功后**只就地更新这一行的负责人**，清单不重新加载，行数与顺序都不变。请求失败时负责人改回旧值，弹窗内与行上同时给错误提示，弹窗保持打开可再次确认。

### 堆叠条形图（验收标准 4）

每名顾问一行，一行固定 5 段，段序恒为 新线索 → 已联系 → 已到访 → 洽谈中 → 已签约，五段五色。`buildStackRow` 是纯函数：段高按线索数比例分配，**末段用减法补齐**，保证段高之和严格等于传入的条高（120），不因累计舍入漂移。

### 金额口径

本月签约额是**首年金额口径**，后端返回分。页面显示时除 100、四舍五入到整元并加千分位：`1234500` 分 → `12,345`（表头标注「首年金额，元」）。另有 `formatCentsWan` 提供「1.23 万」写法，本页面表内统一使用元。

### 排序

任一列可点表头，三态循环：降序 → 升序 → 无序。数值列与金额列按**分数值**比较（不是字符串字典序），文本列按中文排序规则；`null` 恒排末尾且不受升降方向影响。

### 范围切换

`site_owner` 看到三档（主管 A 团队 / 主管 B 团队 / 全会所），切换后重新请求 `GET /api/sales/dashboard?scope=team|site&supervisorId=...`；`supervisor` 只有自身团队一档，控件不渲染。

## 五、接口对接点

| 调用 | 本单实现 | 接真实接口时改哪里 |
| --- | --- | --- |
| `GET /api/sales/dashboard?scope=&supervisorId=&rangeDays=` | `src/services/api.ts` 的 `fetchDashboard`，mock 数据来自 `src/mocks/*` | 把 `USE_MOCK` 置 `false` |
| 漏斗统计接口 | 同上，`payload.funnel` 与 `payload.conversion` | 同上（若为独立路径，在 `fetchDashboard` 里加一次请求） |
| `POST /api/transfer` `{leadId,toAdvisorId}` | `transferLead`，mock 里校验目标顾问必须同团队 | 同上 |

组件层只依赖 `DashboardPayload` 结构，接真接口不需要改组件。

## 六、验收标准对照

| # | 验收条文 | 落点 | 证据 |
| --- | --- | --- | --- |
| 1 | 顾问访问该页面显示 403 页（组件测试） | `src/lib/perm.ts` + `Forbidden403.tsx` | `tests/perm.spec.tsx` 4 条；`docs/screenshots/ac1-403.png`；`docs/checks/ac1-403.log` |
| 2 | 阶段超时数大于 0 的单元格标红（截图） | `MemberTable.tsx` + `styles/board.css` | `tests/member-table.spec.tsx` 5 条；`ac2-overdue-red.png`、`ac2-overdue-red-zoom.png`；`docs/checks/ac2-overdue.log` |
| 3 | 在清单中转派成功后该行负责人更新（组件测试） | `OverdueList.tsx` + `TransferDialog.tsx` | `tests/transfer.spec.tsx` 9 条；`ac3-transfer-dialog.png`、`ac3-transfer-after.png`；`docs/checks/ac3-transfer.log` |
| 4 | 堆叠条形图每名顾问一行且分段数等于阶段数（截图） | `lib/chart.ts` + `FunnelChart.tsx` | `tests/chart.spec.tsx` 11 条；`ac4-funnel-stack.png`；`docs/checks/ac4-chart.log` |

## 七、实测数字

| 项 | 值 | 来源 |
| --- | --- | --- |
| 测试文件数 | 8 | `docs/checks/02-tests.log` |
| 测试用例数 | 76 passed | 同上 |
| `tsc --noEmit` | EXIT=0 | `docs/checks/01-typecheck.log` |
| `vite build` | EXIT=0，29.60 s | `docs/checks/03-build.log` |
| 构建产物 | index 21.50 kB / react 179.84 kB / CSS 23.34 kB（gzip 7.28 / 59.28 / 4.40 kB） | 同上 |
| 安全与边界用例 | `tests/security.spec.tsx` 10 条全过（转义、无注入面、依赖白名单、同源请求） | `docs/checks/02-tests.log` |
| 截图 | 8 张 PNG，1440×1080 @2x | `docs/screenshots/INDEX.md` |
| `verify-shots` | VERIFY_SHOTS=PASS，断言 0 失败 | `docs/checks/05-verify-shots.log` |
| 控制台错误 | 全部截图 0 | 同上 |
| 录屏 | 无（未录制，页面交互已由组件测试与真浏览器 DOM 取证覆盖） | — |

## 八、已知边界

- 后端接口未就绪，全部数据取自 `src/mocks/`；转派在 mock 里同步生效，不落库。
- 「查看详情」按钮只做出入口（不跳转），线索详情页属另一工单，本单不实现。
- 时间范围切换按钮未做（需求只要求默认近 90 天展示，未要求可改），`rangeDays` 已在数据结构与接口参数里预留。
- 未录制视频：本机无录屏工具链，页面行为以组件测试 + 真浏览器 DOM 取证（`shots/dom-evidence.json`）自证。
