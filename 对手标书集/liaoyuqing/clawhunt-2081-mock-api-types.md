# clawhunt-2081-mock-api-types

会员小程序 v1（【S3-MINI-003】）第一阶段：**接口类型定义 + 本地 mock 开关**。

本仓库只做三件事，且每件都能被命令验证：

1. 用 TypeScript 类型把 `/api/mini/**` 的接口契约钉死（字段名与后端 Pydantic schema 一致的 snake_case）。
2. 用一份可枚举的 mock 路由表在**没有后端**的情况下把界面渲染出来，开关是 `USE_MOCK`。
3. 用两道门禁把"类型漂移"和"mock 里混入联系方式"挡住：`check:mock-types`、`check:mock-contact`。

## 1. 依赖与运行环境

| 项 | 版本 / 说明 |
| --- | --- |
| Node.js | 26.x（实测 v26.13.1；>=20 即可，脚本用原生 ESM） |
| npm | 11.x（实测 11.20.0） |
| TypeScript | 5.9.3（devDependency，精确版本，不用 ^） |
| Vite | 8.4.0（构建离线演示页与开发服务器） |
| Vitest | 5.1.2（单元测试，node + jsdom 两种环境） |
| 浏览器 | 本机已装的 Chrome 或 Edge（仅截图脚本用，不引入 Playwright） |
| 后端 / 三方账号 | **不需要**。本仓库不发起任何网络请求，mock 全部在本地内存 |

安装：

```bash
npm install
```

预期输出（实测）：added 67 packages，退出码 0。

## 2. 目录结构

```
types/api/            common.ts / auth.ts / home.ts / resource.ts / mock.ts
config/env.ts         USE_MOCK 开关与延迟区间（默认 false，200–600ms 随机）
lib/matchPath.ts      路径模板编译与匹配（/api/mini/resources/{id}）
lib/mockDispatch.ts   方法 + 路径 → mock 分支
lib/request.ts        唯一请求出口：先判 USE_MOCK，命中走 mock，否则走适配器
mock/                 auth.ts / home.ts / resource.ts / index.ts（MOCK_TABLE 汇总）
pages/dev/            mock-home、mock-resources 两个演示页的渲染函数
demo/                 演示页入口与指标条
scripts/              类型门禁、联系方式门禁、证据脚本
tests/                matchPath / request / render 三组单测
docs/                 截图与机读证据（由脚本生成）
```

## 3. 开关语义

`config/env.ts` 里 `USE_MOCK` 的取值顺序：`process.env.USE_MOCK` → `import.meta.env.VITE_USE_MOCK` → 默认 `false`。
真值集合：`true / 1 / yes / on`（大小写不敏感），其余一律按关闭处理。

- 开启：`lib/request.ts` 按"方法 + 路径"查 `MOCK_TABLE`；命中后按分支返回，并模拟 `MOCK_DELAY_MIN_MS=200` ~ `MOCK_DELAY_MAX_MS=600` 的随机延迟。
- 关闭：直接走适配器（默认适配器返回 `NETWORK_ADAPTER_NOT_IMPLEMENTED`，**不发起真实网络请求**）。
- 延迟可注入：测试里注入 0 延迟的 sleep，用例不会真的等几百毫秒。

```bash
# 打开 mock 起开发服务器（默认地址与端口以终端输出为准）
USE_MOCK=true npm run dev
```

## 4. 契约规矩（合入前必须满足）

1. 类型按领域一个文件放 `types/api/`，**字段名一律 snake_case**，与后端 Pydantic schema 同名同义。
2. mock 是**数据**不是分支：所有路由集中在 `MOCK_TABLE`，每项形如 `{ method, path, cases }`。
3. 每个接口至少 3 个分支：1 个正常 + 2 个异常（空列表 / 403 / 422 任选两种）。
4. mock 数据全虚构：企业名只能取自 `mock/auth.ts` 里的 `FICTIONAL_COMPANY_NAMES` 白名单。
5. mock 里**不得出现**手机号、邮箱、微信号；需要展示时只给 `phone_masked` 形态（如 `138****0000`）。
6. 路径模板用 `{name}` 写法，匹配时先精确后模板，先登记先匹配。

## 5. 新增一个接口的步骤

1. 在 `types/api/` 对应领域文件里加请求/响应类型。
2. 在 `mock/` 对应文件里写 3 个分支数据，并用 `satisfies` 约束到类型上。
3. 在 `mock/index.ts` 的 `MOCK_TABLE` 里登记 `{ method, path, cases }`。
4. 在 `scripts/check-mock-types.ts` 里加一行 `satisfies` 点位，让类型门禁覆盖到它。
5. 跑 `npm run check:mock-types` 与 `npm run test`。

## 6. 门禁用法

```bash
npm run typecheck           # tsc -p tsconfig.json（strict，noEmit）
npm run check:mock-types    # 单独用 tsconfig.check.json 校验 mock 数据与类型是否一致
npm run check:mock-contact  # 递归扫 mock/，命中手机号/邮箱/微信号即退出码 1
npm run test                # vitest run，3 个文件 31 个用例
```

`check:mock-types` 的用法要点：只要 `scripts/check-mock-types.ts` 能 import 到全部 mock 与 types，
这个门禁就能在 **CI 里单独跑**——它不依赖前端是否编译通过。

## 7. 一键取证

```bash
npm run evidence
```

顺序：构建离线演示页 → 无头浏览器截图并抓指标条 → 类型门禁三次运行（正常/改错/还原）→ 单元测试 → 联系方式扫描与反向对照 → 写 `docs/checks/ac-states.log`。
产物：`docs/demo/*.html`（离线可打开）、`docs/screens/*.png`、`docs/checks/*.log`。

## 8. 对接点（换真后端时改哪里）

- 只改 `lib/request.ts` 的适配器实现：`NetworkAdapter` 签名不变，mock 与真实实现同源同分支。
- `USE_MOCK` 默认 false，生产构建天然走真实适配器，不需要改代码。
- 后端字段改名时，先改 `types/api/`，再跑 `npm run check:mock-types`，编译期就会指出所有受影响的 mock 点位。

## 9. 已知边界

- 本仓库不包含小程序端渲染，只做契约、mock 与两个演示页；小程序页面接入属于后续单据。
- 演示页只在开发模式可用（`pages/dev/` 下），不会进入生产构建入口。
- 截图由本机浏览器生成，不同机器上字体渲染可能略有差异，机读证据以 `docs/checks/ac-states.log` 为准。
