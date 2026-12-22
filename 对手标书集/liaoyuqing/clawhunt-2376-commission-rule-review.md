# 提成规则版本对比与审批页（会员空间平台 · 工作台）

ClawHunt 订单 #2376 —— 【S6-COMM-018】会员空间平台 · 工作台提成规则版本对比与审批页。

本仓库交付两个页面：

| 路由 | 页面 | 说明 |
| --- | --- | --- |
| `/commission/approvals` | 待审批列表页 | 列出全部待审批版本、提交人与提交时间，按提交时间升序 |
| `/commission/rules/versions/:vid/review` | 版本审批详情页 | 版本信息 + 与当前生效版本的差异视图 + 影响预估 + 批准/驳回/撤回 |

## 1. 技术栈与依赖

| 类别 | 选型 | 版本 |
| --- | --- | --- |
| 视图层 | React + TypeScript | React 18.3.1 / TypeScript 5.6.3 |
| 构建 | Vite | 5.4.8 |
| 路由 | react-router-dom | 6.26.2 |
| 组件库 | TDesign React（样式与图标已引入；本页差异视图用自绘表格以保证差异配色可精确断言） | tdesign-react 1.10.3 / tdesign-icons-react 0.3.5 |
| 组件测试 | Vitest + Testing Library | vitest 2.1.3 / @testing-library/react 16.0.1 / jsdom 25.0.1 |
| 证据截图 | 15 张 PNG | 人眼辅助，不参与 AC 判定 |

**运行环境**：Node.js **18 及以上**（devDependencies 的最低要求：vite 5.4 / vitest 2.1 / jsdom 25），用 **npm** 装依赖与跑脚本。本机实测环境为 Node v26.13.1 + npm 11.20.0（`node -v` 原文，仅为实测记录，**不是最低版本要求**；LTS 20/22 同样适用）。

**依赖装法**：

```bash
# 标准流程：npm 安装（package.json 已锁定全部版本）
npm install
```

开发时另可用本工作区的共享依赖池加速（工程侧只留 junction，`node_modules` 落在共享池的同指纹桶里，只是加速手段，不影响可复现性）：

```bash
node <skill>/scripts/deps-pool.mjs link . --apply
```

共享池方式下 `node_modules` 是指向共享目录的 junction，仓库里只保留 `package.json` 里的版本声明；
用方式二装出来的 `node_modules` 同理不进仓库（见 `.gitignore`）。

**外部依赖与权限**：无。本单不连接数据库、缓存或第三方服务；接口全部是本地 mock（`src/mock/api.ts`），不需要任何账号或密钥。

## 2. 运行

```bash
# 开发服务器（监听本机回环地址 5188，绑定见 vite.config.ts 的 server.host）
npm run dev
# 浏览器打开本机回环地址 5188 端口的 /commission/approvals
```

### 2.1 标准复现（四步，全程离线、不需要浏览器）

```bash
npm install          # 1. 装依赖（版本由 package.json 锁定）
npm test             # 2. 组件测试：14 个文件 45 条
npx tsc --noEmit     # 3. 类型检查
npm run build        # 4. 生产构建
```

四条命令只用 `package.json` 里的 `dependencies` / `devDependencies`，不读 `docs/`、不联网、不启动浏览器、不需要任何密钥或环境变量。运行期配置由 `loadDemoConfig(fetcher = fetch)` 读取，测试直接注入 fixture fetcher，不依赖静态文件服务器。AC 判定以 `npm test` 的 jsdom 断言为准；`evidence/` 下的截图只作人眼辅助，不参与判定。

### 2.2 运行期配置与演示登录

身份与登录码**不写进 JS bundle**（`public/` 目录原样复制为静态文件），App 启动时调用 `loadDemoConfig(fetcher = fetch)` 读取 `public/demo-config.json`（部署时替换该文件即可）；单测传入自造 fetcher 注入同一份 JSON。取不到、HTTP 非 2xx、JSON 解析失败或字段缺失时，应用只渲染「配置缺失」页，不渲染登录表单与业务界面。

`public/demo-config.json` 结构（仓库内为演示值，`DEMO-*` 不是密钥）：

```json
{
  "users": {
    "submitter": { "id": "DEMO-SUBMITTER", "name": "李哲" },
    "reviewer": { "id": "DEMO-REVIEWER", "name": "王磊" },
    "other": { "id": "DEMO-OTHER", "name": "陈可" }
  },
  "codes": {
    "submitter": "DEMO-SUB-2376",
    "reviewer": "DEMO-REV-2376",
    "other": "DEMO-OTH-2376"
  }
}
```

登录流程：

1. 未登录时打开任意路由都先渲染登录页（只有「演示登录码」一个输入框，不展示任何码或身份提示）。
2. 输入的码只与运行期配置里的三个 `codes` 比对；码错误（含空串）统一提示「登录码无效」，不建立会话。
3. 成功后 token 只存**模块级内存变量**，服务层用**内存会话表** `resolveSession(token)` 取当前用户；刷新页面即丢会话，需重新输入登录码。
4. 「退出登录」清空内存 token 与内存表项，回到登录页。

三个演示角色：

| 登录码字段 | 身份 | 权限与行为 |
| --- | --- | --- |
| `codes.reviewer` | 王磊（本单审核人） | 有 `commission.rule.approve`，可批准/驳回 |
| `codes.submitter` | 李哲（本单提交人，与审核人是两个人） | 只显示「撤回提交」，批准/驳回与驳回原因输入都不渲染 |
| `codes.other` | 陈可（第三审批人，既非提交人也非本版本审核人） | 有 `commission.rule.approve`，同样可批准/驳回 |

不支持 `?viewer=` / `?as=` 切身份；**身份不来自 URL、Web Storage 明文、构建期环境变量或代码常量**，只来自运行期配置换取的会话。token 仅存内存，**不写 sessionStorage / localStorage / cookie**，也不存姓名或权限。生产环境由登录会话 `GET /api/v1/me` 注入当前用户。

共 14 个测试文件、45 条用例，全部用 Vitest + Testing Library。运行 `npm test` 的预期结尾输出：

```
 Test Files  14 passed (14)
      Tests  45 passed (45)
```

逐条对应关系（文件 → 用例 → 断言内容 → 提案承诺）：

| # | 测试文件 | 用例 | 断言要点 | 对应提案承诺 / AC |
| --- | --- | --- | --- | --- |
| 1 | `tests/approvals-list.test.tsx` | 按提交时间升序渲染全部待审批版本 | 表头 1 行 + 数据 3 行；提交时间列非降序；首行是 mock 里最早提交的 `示例会员服务费规则表 v2` | 提案「待审批列表按 submitted_at 升序」 |
| 2 | `tests/approvals-list.test.tsx` | 列表项带提交人与提交时间，并给出变更条数 | 首行提交人 = 提交时间 = mock 数据，变更条数与 diff 统计一致 | 提案「表格列：版本号、规则表名、提交人、提交时间、变更条数、操作」 |
| 3 | `tests/diff-groups.test.tsx` | 按 新增 → 删除 → 修改 → 仅调序 的顺序渲染四个分组 | `[data-diff-section]` 顺序断言为 added/removed/modified/reordered | 提案「分组顺序固定为 新增 → 删除 → 修改 → 仅调序」 |
| 4 | `tests/diff-groups.test.tsx` | 每组显示条数徽标，空组整组不渲染 | 四组徽标依次为 1/1/2/1 条；清空删除与仅调序后这两组整组消失，且不存在「0 条」 | 提案「每组带条数徽标；某组为空则不渲染整组，不显示「0 条」」 |
| 5 | `tests/diff-groups.test.tsx` | 新增行浅绿底、删除行浅红底并带标签 | 新增行 class 含 `diff-row-added`、标签文案「新增」；删除行 class 含 `diff-row-removed`、标签「删除」、名称有删除线样式 | 提案「新增行 整行浅绿底…删除行 整行浅红底…名称删除线」/ AC1 |
| 6 | `tests/diff-groups.test.tsx` | 仅调序分组显示 旧序 → 新序 | 文本为「旧序 3 → 新序 2」 | 提案「显示 `旧序 {n} → 新序 {m}`」/ AC1 |
| 7 | `tests/modified-compare.test.tsx` | 逐字段显示旧值 → 新值，旧值带删除线样式 | `base_rate` 旧值 300、新值 320；旧值元素 class 含 `diff-old`、新值 class 含 `diff-new` | 提案「修改行 单元格级对比，逐字段显示「旧值 → 新值」」/ AC1 |
| 8 | `tests/modified-compare.test.tsx` | 字段为空时显示破折号而不是空白 | 新值为空时渲染「—」而不是空字符串 | 提案「字段为空时显示「—」而不是空白」 |
| 9 | `tests/modified-compare.test.tsx` | 阶梯多出的一侧标「新增档位」 | 阶梯小表格中存在 `data-marker="新增档位"` 的行并显示标记文案 | 提案「阶梯与折扣系数用小表格两列对照…标「新增档位」」/ AC1 |
| 10 | `tests/modified-compare.test.tsx` | alignTiers 按 from 对齐并标出新增档位 | 纯函数输出 `{from:200, oldRate:null, nextRate:300, marker:'新增档位'}` | 提案「阶梯按 from 对齐」 |
| 11 | `tests/modified-compare.test.tsx` | alignDiscounts 一侧缺行时标「删除档位」 | 纯函数输出 `{from:50, oldFactor:0.9, nextFactor:null, marker:'删除档位'}` | 提案「一方缺行时该侧留空并标「新增档位」或「删除档位」」 |
| 12 | `tests/reject-reason.test.tsx` | 未填原因时确认按钮 disabled，填写后可用 | 空文本域时「确认驳回」disabled；填 4 字仍 disabled；填到 5 字后 enabled | 提案「驳回：弹层内必须有原因…未填时确认按钮 disabled」/ AC2 |
| 13 | `tests/reject-reason.test.tsx` | 未填原因直接点击确认时接口零调用 | 点击 disabled 按钮后 `mockState.actions` 长度为 0（接口零调用） | AC2 + 提案「组件测试：…断言确认按钮 disabled 且接口零调用」 |
| 14 | `tests/reject-reason.test.tsx` | 填写 5 字后确认会调用驳回接口 | `actions` 长度 1，type=`reject`，reason=`阶梯档位不一致` | AC2 + 提案「5 字可提交」 |
| 15 | `tests/submitter-view.test.tsx` | 不显示批准与驳回按钮，只显示撤回提交 | 查询「批准」「驳回」「确认批准」「确认驳回」均查不到；「撤回提交」存在 | AC3 + 提案「提交人本人查看时…批准与驳回都不渲染」 |
| 16 | `tests/submitter-view.test.tsx` | 提交人本人视角的按钮区标记为 submitter 模式 | 操作区 `data-action-mode="submitter"`，且有「审批操作由审核人 <审核人姓名> 执行」说明行（姓名来自运行期配置） | AC3 |
| 17 | `tests/permission.test.tsx` | 底部无操作按钮并提示无审批权限 | 提示「你当前无审批权限」存在；批准/驳回/撤回提交三个按钮都查不到 | 提案「无 `commission.rule.approve` 的被审批人只能查看」 |
| 18 | `tests/approve-flow.test.tsx` | 未确认前不调用接口 | 点「批准」先弹二次确认；未确认时 `actions` 长度 0；点「取消」后仍为 0 | 提案「批准：二次确认弹窗…确认后才提交」 |
| 19 | `tests/approve-flow.test.tsx` | 确认后调用批准接口，弹窗文案含生效日期 | 弹窗含「批准后将在 2026-12-15 自动生效」；确认后 `actions` 长度 1 且 type=`approve` | 提案「批准确认弹窗必须带生效日期」 |
| 20 | `tests/impact-failure.test.tsx` | 显示可重试提示，批准按钮仍可点击 | 预估失败时显示「预估加载失败，可重试」；「批准」按钮 not disabled 且能打开确认弹窗 | 提案「失败显示「预估加载失败，可重试」但不阻塞审批操作」 |
| 21 | `tests/impact-failure.test.tsx` | 点击重试后重新拉取成功 | 恢复后显示「仅为试算，不产生记录」与「300 条回款逐条模拟」，错误提示消失 | 提案「影响预估…加载失败可重试」 |
| 43 | `tests/impact-simulation.test.ts` | 固定样本下 `changedTotal` 与手算值一致 | 两条 100 万元回款、费率 300→320（万分比）：`oldTotal` 60000、`newTotal` 64000、`changedTotal` 4000（=2000×2，注释里写了手算过程），受影响 2 条 / 2 人 / 2 份合同 | 提案「影响预估按 90 天回款新旧规则试算」 |
| 44 | `tests/impact-simulation.test.ts` | 同一份 300 条样本两次模拟结果完全一致 | 两次 `simulateImpact` 结果 `toEqual`；`REPAYMENTS.length` 与 `IMPACT.sample_records` 均为 300 | 提案「数字由逐条模拟得出，可复现」 |
| 45 | `tests/impact-simulation.test.ts` | 目标规则行改回原值后受影响条数随之下降 | 把新版 r-001 的 `base_rate`/`tiers`/`discounts` 换回旧版后，`affectedCount` 小于基线且 `changedTotal` 不同 | 提案「面板数字随规则变化，不是硬编码」 |
| 22 | `tests/diff-rules.test.ts` | 产出新增 / 删除 / 修改 / 仅调序四类分组 | 新增=`r-005`；删除=`r-004`；修改=`r-001,r-002`；仅调序=`r-003`；合计 5 条 | 提案「`utils/diff-rules.ts` 兜底…这层也接受单测」 |
| 23 | `tests/diff-rules.test.ts` | 修改行带旧值 → 新值，且调序附注只出现在修改行 | `base_rate` 300→320；`r-001` 无调序附注；`r-002` 附注「旧序 2 → 新序 3」 | 提案「字段有变又调了序的，仍算「修改」组，调序信息作为附注显示」 |
| 24 | `tests/diff-rules.test.ts` | 阶梯与折扣系数以嵌套小表格行给出 | 阶梯含「新增档位」；折扣第二行 `{oldFactor:0.95, nextFactor:0.92}` | 提案「阶梯与折扣系数用小表格对比」 |
| 25 | `tests/diff-rules.test.ts` | 分组顺序常量为 新增 → 删除 → 修改 → 仅调序 | 常量数组断言 | 提案分组顺序 |
| 26 | `tests/diff-rules.test.ts` | 两版完全相同时产出空分组 | 相同输入产出 0 条差异 | 提案「先判断「字段值全等但 index 不同」再归入调序组」 |
| 27 | `tests/ac3-submitter-view.test.tsx` | mock 数据里提交人与审核人不是同一个人 | `PENDING_VERSION.submitted_by` 等于 `SUBMITTER`，`reviewer` 等于 `REVIEWER`，两者 id 不相等 | AC3 前提：提交人与审核人必须可区分 |
| 28 | `tests/ac3-submitter-view.test.tsx` | 用提交人登录码进入：只有「撤回提交」 | 当前用户 = 提交人；「撤回提交」存在；批准/驳回/确认批准/确认驳回 `queryByRole` 均为 null；驳回原因输入框与批准弹层都不在 DOM；说明行含审核人姓名 | AC3（正面）|
| 29 | `tests/ac3-submitter-view.test.tsx` | 用审核人登录码进入（非提交人）：批准与驳回存在 | 当前用户 = 审核人；「批准」「驳回」存在；「撤回提交」查不到 | AC3（反面，证明按钮不是永久隐藏）|
| 30 | `tests/ac3-submitter-view.test.tsx` | 用第三审批人登录码进入：非提交人且非本版本审核人，同样能审批 | 其 id 既不是提交人也不是 `reviewer`；「批准」「驳回」存在，「撤回提交」查不到 | AC3（审批权只由「非提交人 + 权限位」决定）|
| 31 | `tests/ac3-submitter-view.test.tsx` | URL 上的 `?viewer=reviewer` 不会切换身份 | 提交人码登录后即使带该参数，当前用户仍是提交人，仍只有「撤回提交」 | 安全要求「身份不来自 URL」 |
| 32 | `tests/ac3-submitter-view.test.tsx` | 三个登录身份下四类差异分区仍完整渲染 | 依次登录三种角色，`[data-diff-section]` 顺序均为 added/removed/modified/reordered | AC1 + AC3（差异视图与身份无关）|
| 33 | `tests/demo-config.test.tsx` | 注入 fetcher 返回完整 JSON 时按配置取值 | `config` 等于注入 JSON、`error` 为空；fetcher 以 `/demo-config.json` 调用 | 安全要求「身份来自运行期配置」 |
| 34 | `tests/demo-config.test.tsx` | 缺少任一字段时返回错误并列出字段名，不提供默认身份 | `config` 为 null；`error` 含缺失字段名 | 安全要求「无默认身份兜底」 |
| 35 | `tests/demo-config.test.tsx` | 配置读取失败时 App 只渲染配置缺失页 | 页面含「配置缺失」与 `demo-config.json`；登录表单、待审批列表都不在 DOM | 安全要求「配置缺失不渲染业务界面」 |
| 36 | `tests/reordered-purity.test.ts` | 仅调序组每一行字段值与旧版逐字相同，只有顺序变化 | `r-003` 的 `scalarsEqual` 与 `nestedEqual` 均为 true，`order_index` 3→2，且不同时出现在修改组 | AC1「仅调整顺序」的定义（reordered 行不允许夹带改值） |
| 37 | `tests/reordered-purity.test.ts` | 调序行被改值后归入修改组，伪造的 reordered 分类被自检拒绝 | 把 `r-003.base_rate` 改成 260 后：reordered 不含它、modified 含它且附注「旧序 3 → 新序 2」；硬塞进 reordered 时 `assertDiffClassification` 抛错 `/仅调序/` | AC1 + 5.3.1 分类自检 |
| 38 | `tests/login.test.tsx` | 登录码错误时不建立会话 | 提示「登录码无效」；无待审批列表；`restoreSession()` 为 null；两种存储长度均为 0 | 安全要求「登录码错误即拒绝」 |
| 39 | `tests/login.test.tsx` | 正确登录码建立会话并进入列表 | 列表标题出现；当前用户 = 审核人；`restoreSession()` 非 null | 登录门禁 |
| 40 | `tests/login.test.tsx` | 退出登录清会话 | 回到登录页；`restoreSession()` 为 null；两种存储长度均为 0 | 登录门禁 |
| 41 | `tests/login.test.tsx` | `mockLogin` 对空码与错误码返回统一错误 | 两次都返回 `{ ok:false, error:'登录码无效' }`，不泄露码信息 | 安全要求「不泄露码的任何信息」 |
| 42 | `tests/login.test.tsx` | 登录后 token 只存内存，不写入 Web Storage | `window.sessionStorage.length` 与 `window.localStorage.length` 均为 0；`restoreSession()` 非 null | 安全要求「token 不落浏览器存储」 |

真实测试日志见 `logs/` 目录（`npm test` / `npm run typecheck` / `npm run build` 的原始输出，末尾带真实 EXIT）。

> `logs/test.log` 里 vitest 的 `RUN` 行原本打印本机工作目录绝对路径，入库时已归一为 `.`（仅此一处，其余输出与文末 EXIT 保持原样），避免仓库出现本机路径。

> matcher 扩展由 `tests/setup.tsx` 直接 import 注册，不放在 `vitest.setup.ts` 的 `setupFiles` 里——
> `setupFiles` 的相对路径在不同工作目录（工程根目录、嵌套的干净 clone）下会解析到工程外的同名文件。
> 这样在任意目录干净 clone 后直接 `npm test` 都能跑通。

## 4. 目录结构

```
src/
  types.ts                  域模型（规则行、版本、差异、影响预估）
  utils/diff-rules.ts       前端 diff 兜底实现（接口只给两版规则表时用）
  utils/format.ts           金额/比例格式化（分 → 元、万分比 → 百分比）
  lib/impact.ts             影响预估逐条模拟（旧/新规则各算一遍佣金再相减）
  mock/data.ts              虚构 mock 数据（当前生效版本 v2 / 待审批版本 v3 等）
  mock/repayments.ts        300 条 90 天虚构回款样本（固定种子 LCG，结果确定）
  mock/api.ts               接口桩（列表、详情、diff、预估、批准/驳回/撤回）
  components/VersionHeader.tsx  版本信息区（规则表、版本号、生效日期、提交人、变更说明）
  components/DiffView.tsx       差异视图主体（四类分组）
  components/DiffGroups.tsx     四类分组内的行渲染（新增/删除/修改/仅调序）
  components/ImpactPanel.tsx    右侧影响预估（三块数字 + 试算口径 + 「仅为试算，不产生记录」）
  components/ActionBar.tsx      底部操作（批准二次确认 / 驳回必填原因 / 撤回）
  pages/ApprovalsPage.tsx       /commission/approvals
  pages/ReviewPage.tsx          /commission/rules/versions/:vid/review
  session.tsx                   当前用户上下文（登录会话 → React Context，对接 S2-IAM）
  auth/session.ts               登录码校验、token 与内存会话表（mock 登录）
  pages/LoginPage.tsx           演示登录码登录页
  pages/ConfigErrorPage.tsx     运行期配置缺失时的「配置缺失」页
  config/loadDemoConfig.ts      可注入 fetcher 的配置读取与校验（含缺失字段清单）
  config/demoConfig.ts          已校验配置的内存容器与惰性身份引用
  vite-env.d.ts                 Vite 客户端类型引用（本项目不读 import.meta.env）
public/demo-config.json       运行期身份与登录码配置（部署时替换）
tests/                       14 个测试文件、45 条用例（tests/env.ts 注入 fetcher 与 fixture，setup.tsx 同时注册 jest-dom matcher）
evidence/                     15 张截图（人眼辅助，不参与 AC 判定）
docs/checks/ac-evidence.log    机器可读 AC 证据日志
docs/checks/ac-evidence.json   同内容的 JSON 版
logs/                         真实测试日志（test / typecheck / build）
```

## 5. 关键设计约定

### 5.1 diff 结构约定

后端接口如果直接给结构化 diff，字段名与 `src/types.ts` 的 `DiffResult` 一致：

```json
{
  "added": [ { "id": "...", "name": "...", "base_rate": 320, "tiers": [], "discounts": [], "order_index": 4 } ],
  "removed": [],
  "modified": [
    {
      "id": "r-001",
      "name": "示例招商·标准提成",
      "business_line": "示例业务线 A",
      "fields": [
        { "key": "base_rate", "label": "基础计提比例", "old": 300, "next": 320, "kind": "scalar" },
        { "key": "tiers", "label": "阶梯", "old": null, "next": null, "kind": "tiers",
          "rows": [ { "from": 0, "oldRate": 300, "nextRate": 320, "marker": "" },
                    { "from": 50000000, "oldRate": null, "nextRate": 450, "marker": "新增档位" } ] }
      ],
      "orderNote": "旧序 2 → 新序 3"
    }
  ],
  "reordered": [ { "id": "r-003", "name": "...", "old_index": 3, "new_index": 2 } ]
}
```

如果接口只给两版完整规则表，前端用 `src/utils/diff-rules.ts` 兜底算出同样的结构，页面渲染逻辑不变。

### 5.2 嵌套字段匹配规则

- 阶梯 `tiers`：按 `from` 对齐，一侧缺行时该侧留空并标「新增档位」/「删除档位」。
- 折扣系数 `discounts`：按 `from` 对齐，规则同上。
- 标量字段（名称、业务线、基础计提比例、生效日期）逐字段比较，产出「旧值 → 新值」。
- 字段值为空时统一显示「—」，避免把「未填写」误判为「未改动」。

### 5.3 分组判定顺序

1. 按 `id` 建索引：old 有 new 无 → 删除；new 有 old 无 → 新增。
2. 两侧都有：标量字段有变 **或** 嵌套结构有变 → **修改**（若同时 `order_index` 变了，附注写「旧序 n → 新序 m」）。
3. 字段全等但 `order_index` 不同 → **仅调序**。
4. 渲染顺序固定：新增 → 删除 → 修改 → 仅调序；空组整组不渲染。

### 5.3.1 「仅调序」纯度自检

「仅调序」的定义是**该行全部字段值（标量、阶梯、折扣）与旧版逐字相同，只有顺序变化**；字段有任何差异就必须落到「修改」组，调序信息降级为 `orderNote` 附注。

`src/utils/diff-rules.ts` 在 `diffRules()` 返回前调用 `assertDiffClassification()` 做反向校验：reordered 行若存在字段差异、或顺序其实没变，直接抛错；modified 行若没有任何字段差异也抛错。这样错误分类会在单测与运行时立刻暴露，而不是等到看截图才发现。对应单测见第 3 节第 36–37 条。

### 5.4 影响预估口径

- 样本：`src/mock/repayments.ts` 用固定种子 LCG 生成 300 条 90 天虚构回款（`id/paidAt/amount/planId/tier/salespersonId/contractId`），不用随机数，每次构建结果逐字相同。
- 计算：`src/lib/impact.ts` 的 `simulateImpact(oldRules, newRules, records)` 逐条按版本规则算佣金——阶梯取 `from ≤ amount` 的最大档，再乘对应折扣系数，四舍五入到分；旧/新各算一遍相减得到单条差额。
- 汇总：`changedTotal` 为差额之和，`affectedCount` 为差额非零的条数，业务员与合同用 `Set` 去重，`byTier` 按回款档位聚合，`maxDropTier` 取降幅最大的档位。
- 面板显示四项：总额变化、受影响业务员数、受影响合同数、试算口径（「300 条回款逐条模拟，240 条佣金发生变化，最大降幅 档位 3」）；四个数字全部由 `simulateImpact` 现算，`mock/api.ts` 只给输入样本，不返回硬编码结果。
- 新版本按**反事实**口径参与试算：v3 的 `effective_date` 是 2026-12-15，若按生效日过滤则新规则命中 0 条，因此新侧不做日期过滤（`src/lib/impact.ts` 文件头已注释）。
- 总额变化正数绿色带 `+`、负数红色、为零显示「无变化」；加载中显示骨架屏（3 块灰条），失败显示「预估加载失败，可重试」，**不阻塞**审批操作；面板底部固定说明「仅为试算，不产生记录」。

### 5.5 权限与角色判定

| 判定 | 依据 | 行为 |
| --- | --- | --- |
| 有审批权 | `currentUser.permissions` 含 `commission.rule.approve` | 显示「批准」「驳回」 |
| 提交人本人 | `version.submitted_by.id === currentUser.id` | 只显示「撤回」，批准与驳回**不渲染**（AC3）；`reviewer` 字段只用于展示 |
| 无审批权 | 两者都不满足 | 只读，底部无任何操作按钮，提示「你当前无审批权限」 |

三个分支互斥：提交人本人优先于审批权限判定（自己提交的版本不能自己批）。

## 6. 对接点（接口桩 → 真实接口）

依赖 **S2-IAM**（身份、角色与数据范围）与 **S2-WB**（工作台前端框架），按工单要求先用接口桩/mock 先行。

| 前端调用 | 真实接口 | 桩实现 | 说明 |
| --- | --- | --- | --- |
| `fetchApprovalList()` | `GET /api/v1/commission/approvals` | `src/mock/api.ts` | 返回按 `submitted_at` 升序的 `ApprovalListItem[]` |
| `fetchVersion(vid)` | `GET /api/v1/commission/rules/versions/{vid}` | 同上 | 返回 `RuleVersion` |
| `fetchVersionDiff(vid)` | `GET /api/v1/commission/rules/versions/{vid}/diff` | 同上 | 返回 `DiffResult`；若真实接口只给两版规则表，页面自动落到 `utils/diff-rules.ts` 兜底 |
| `fetchImpact(vid, 90)` | `GET /api/v1/commission/rules/versions/{vid}/impact?days=90` | 同上 | 返回 `ImpactEstimate` |
| `approveVersion(vid)` | `POST /api/v1/commission/rules/versions/{vid}/approve` | 同上 | 批准 |
| `rejectVersion(vid, reason)` | `POST /api/v1/commission/rules/versions/{vid}/reject` | 同上 | 驳回，原因 5–500 字 |
| `withdrawVersion(vid)` | `POST /api/v1/commission/rules/versions/{vid}/withdraw` | 同上 | 撤回 |
| 当前用户 | `GET /api/v1/me` | `src/auth/session.ts` + `src/session.tsx` | 真实环境用服务端会话换用户；演示环境用登录码换 token，再查内存会话表 |

替换方式：只改 `src/mock/api.ts` 的函数体与 `src/session.tsx` 的取用户逻辑，页面组件不需要改。

## 7. 数据与保密

- 全部数据为虚构：规则名一律带「示例」前缀，业务线为「示例业务线 A/B/C」，人员为「李哲（提交人）」「王磊（审核人）」「陈可（第三审批人）」「只读演示用户」等，不指向任何真实企业或自然人。
- 演示身份与登录码只从运行期 `public/demo-config.json` 读取（见 2.2），不写进 JS bundle，仓库内无账号常量、无密钥；配置缺失时只渲染「配置缺失」页。
- 不含任何真实个人信息、企业信息或客户名称。
- 金额一律以「分」存整数（`base_rate` 为万分比，`from` 为分），只在展示层换算为元。
- 不引入向境外发送数据的第三方 SDK；不连接数据库、缓存或外部服务。

## 8. 证据（截图）

以下 15 张截图随仓库提交，来自真实页面渲染，**仅作人眼辅助，不参与任何 AC 判定**。每条 AC 的判定以第 3 节的 jsdom 测试为准。画面状态如下：

| 文件 | 画面状态 |
| --- | --- |
| `ac1-diff-added.png` | 「新增」分区：1 条，示例会员·转介绍提成整行浅绿底 + 绿条 + 「新增」标签 |
| `ac1-diff-removed.png` | 「删除」分区：1 条，示例渠道·维保费提成整行浅红底 + 红条 + 「删除」标签，名称带删除线 |
| `ac1-diff-modified.png` | 「修改」分区：2 条，逐字段「旧值 → 新值」，阶梯与折扣系数为小表格，多出的档位标「新增档位」 |
| `ac1-diff-reordered.png` | 「仅调序」分区：1 条（字段值与旧版逐字相同，仅顺序 3→2），紧凑列表显示「旧序 3 → 新序 2」 |
| `ac1-diff-overview.png` | 整页差异视图，四类分区同屏，顺序为 新增 → 删除 → 修改 → 仅调序 |
| `ac2-reject-empty-reason.png` | 驳回弹层，原因文本域为空，「确认驳回」按钮为禁用态 |
| `ac2-reject-four-chars.png` | 驳回弹层，已填 4 个字，「确认驳回」仍为禁用态 |
| `ac2-reject-five-chars.png` | 驳回弹层，已填 5 个字，「确认驳回」变为可点击 |
| `ac3-submitter-view.png` | 用提交人登录码进入的整页：当前用户为提交人，底部只有「撤回提交」，无批准/驳回 |
| `ac3-submitter-action-bar.png` | 提交人本人视角底部操作区特写（说明行 + 「撤回提交」） |
| `ac3-other-approver.png` | 第三个审批人（用第三登录码进入）视角整页：未绑定为本版本审核人，仍显示「批准」「驳回」，无「撤回提交」 |
| `ac3-submitter-sole-action.png` | 提交人视角近景：顶部提交人与审核人是两个不同的人，底部只有「撤回提交」，无驳回原因输入 |
| `extra-reviewer-view.png` | 用审核人登录码进入的整页：版本信息 + 四类差异 + 右侧影响预估 + 批准/驳回 |
| `extra-readonly-view.png` | 提交人打开他人提交的版本：无审批权限视角，底部提示「你当前无审批权限」，无任何按钮 |
| `extra-approvals-list.png` | 待审批列表页，3 行，提交时间升序 |

机器可读的同值日志见 `docs/checks/ac-evidence.log`（字段：AC、状态项、期望值、实测值、证据文件），JSON 版见 `docs/checks/ac-evidence.json`。



## 9. 已知边界

- 接口全部是本地 mock，未连真实后端；真实接口就绪后按第 6 节替换即可。
- 影响预估的输入是 300 条固定种子的虚构回款，计算由 `src/lib/impact.ts` 逐条模拟得出，不读真实回款表；接真实数据后只需把 `src/mock/repayments.ts` 的样本换成接口返回。
- 驳回原因长度限制在 5–500 字，前后端都应校验；当前只有前端校验。
- 未接入消息通知与审批流水的实时推送；批准/驳回后列表页靠重新挂载重新拉取。
