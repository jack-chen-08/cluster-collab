# 会员空间价格规则表维护页（React + TypeScript + TDesign）

会员空间平台「业务员工作台 / 设置 / 价格规则」页面：左侧版本列表，右侧六组可编辑规则表；支持新建草稿（可从任一版本复制）、二次确认发布、接口 422 错误按 path 回填到单元格标红、两个版本的差异对比，以及按身份收口的只读控制。

## 环境要求

- Node.js >= 20（实测 v26.13.1）
- npm >= 10（实测 11.20.0）

## 安装与运行

```bash
npm install          # 安装依赖
npm run dev          # 开发服务器，终端会打印本地访问地址
npm run build        # 类型检查 + 生产构建，产物在 dist/
npm run preview      # 预览生产构建，终端会打印本地访问地址
```

页面路由为 `/sales/settings/price-rules`，根路径会自动跳转到该路由。

## 测试与取证

```bash
npm run typecheck    # tsc --noEmit
npm test             # vitest run，7 个测试文件 43 个用例
npm run test:verbose # 逐用例输出
npm run evidence     # Playwright 截图 + 实测值，写入 docs/screens 与 docs/checks
```

`npm run evidence` 会先用 `vite build` 产出 dist，再用程序化的 `vite preview` 起静态服务，由服务返回的地址驱动 Chromium 截图；本仓库不写死任何主机名或端口。

## 页面能力

| 区域 | 能力 |
| --- | --- |
| 版本列表 | 版本号、状态（草稿 / 生效中 / 已归档）、生效日期、发布人、发布时间；点击切换当前编辑版本 |
| 新建草稿 | 仅 `sys_admin` 与会所负责人可用；可选「空白模板」或复制任一已有版本，自动生成下一版本号 |
| ① 产品单价 | 4 种产品类型 × 计价单位（小时 / 天 / 月）、标准月单价、底价、最短 / 最长租期；金额按元展示 2 位小数，提交转整数分 |
| ② 租期折扣档 | 起始月数与折扣百分比，可增删行，起始月数按档递增 |
| ③ 付款周期调整 | 月付 / 季付 / 半年付 / 年付，允许负数（负数表示加价），范围 -50 到 50 |
| ④ 数量折扣档 | 起始数量与折扣百分比，可增删行 |
| ⑤ 免租规则 | 每满 N 月赠 X 天、单次赠送封顶天数 |
| ⑥ 押金月数 | 按标准月单价的倍数收取，0 表示不收押金 |
| 发布 | 二次确认后提交；本地格式校验先行，接口 422 时把每个 path 映射到对应单元格标红并在顶部汇总处数 |
| 版本对比 | 选左右两个版本调用 diff 接口，两栏同时高亮变化单元格并显示旧值与新值，覆盖新增 / 移除档位 |

## 权限矩阵

| 身份 | 新建草稿 | 编辑草稿 | 可见版本 |
| --- | --- | --- | --- |
| 系统管理员 `sys_admin` | 是 | 是 | 全部 |
| 会所负责人 | 是 | 是 | 全部 |
| 招商顾问 | 否 | 否 | 仅生效中 |
| 招商主管 | 否 | 否 | 仅生效中 |

已发布版本（生效中 / 已归档）整页只读：所有输入控件、下拉、增删行按钮与发布按钮均为禁用态。

## 校验与金额换算

- 前端只做格式校验：金额必须是不超过 2 位小数的非负数；整数项必须是整数。
- 元与分：`parseYuanToCents('12.34') === 1234`，提交的 `monthlyAmountCents`、`floorAmountCents` 都是整数分；回显时 `centsToInput(1234) === '12.34'`。字符串解析不经过浮点乘法。
- 规则判定在 mock API 层（`src/api/mockServer.ts` 的 `validateRuleSet`，:44-121）：底价需低于标准月单价、租期折扣 0 到 90%、起始月数递增、付款调整 -50 到 50、数量折扣 0 到 60%、封顶天数不小于赠送天数、押金 0 到 6；违规时 `publish` 返回 422 与 `errors[].path`，前端只做错误路径到单元格的映射与展示。
- 422 的 path 与前端单元格一一对应，例如 `products[1].floorAmountCents`、`termTiers[1].discountPct`、`freeRent.capDays`；映射不到时在错误区展示原始 path，不会静默丢弃。

## 目录结构

```
src/
  api/          mockServer（内存接口 + 业务校验）、seed、client
  components/   版本列表、规则分组、错误汇总、发布确认、版本对比、新建草稿弹窗
  pages/        PriceRulesPage 页面装配
  utils/        金额、整数、错误路径、权限、发布载荷、扁平化对比
  test/         vitest + @testing-library/react 的全局桩
scripts/
  capture-evidence.mjs  Playwright 截图与实测值输出
docs/
  screens/      7 张截图证据
  checks/       测试日志、构建日志、AC 取证
```

## 接口契约

页面通过 `src/api/client.ts` 的 `PriceRuleApi` 访问数据，当前注入的是内存 mock（30ms 模拟延时）：

- `listVersions()` → `PriceRuleVersion[]`
- `createDraft({ fromVersionId, effectiveDate })` → 新草稿
- `publish(versionId, payload)` → `{ ok: true }` 或 `{ ok: false, status: 422, errors: { path, message }[] }`
- `diff(leftId, rightId)` → `{ left, right, changes: { path, leftDisplay, rightDisplay }[] }`

切换真实后端时只需替换注入实现，页面与测试无需改动。

## 已知边界

- 数据为内存态，刷新页面会回到种子版本；这是演示用 mock，不是持久层。
- 版本对比按单元格展示，不提供按整行折叠或导出。
- 生效日期使用原生日期输入，未接入日历组件。
