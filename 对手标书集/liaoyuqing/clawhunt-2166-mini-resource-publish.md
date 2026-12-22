# 园区资源平台 · 资源发布页（微信小程序原生 / TypeScript / TDesign）

订单 2166 交付仓库：从一句话描述出发，由 AI 预填生成完整资源表单的两步发布页，附带「我的发布」列表与提交成功页。接口层全部由 mock 实现，不依赖任何外部服务即可完整跑通。

## 页面与能力

| 页面 | 路径 | 能力 |
| --- | --- | --- |
| 资源发布页 | `miniprogram/pkg-resource/publish/index` | 第 1 步一句话描述（10–200 字实时计数、3 条虚构示例可点填、「AI 帮我填写」「跳过，手动填写」）；第 2 步表单（类型 / 分类 / 标题 / 描述 / 行业标签 / 图片最多 6 张 / 有效期 30-60-90 天）、AI 标记「AI 已填写，请核对」、缺失字段高亮、降级提示、联系方式报错、409 疑似重复弹窗、每 10 秒本地自动保存 |
| 提交成功页 | `miniprogram/pkg-resource/publish/success?id=` | 「审核通过后将在资源大厅展示」+ 资源编号 + 「查看我的发布」 |
| 我的发布页 | `miniprogram/pkg-resource/mine/index` | 已发布 / 待审核列表；点「编辑」带 `resourceId` 直接进第 2 步回显 |

## 目录结构

```text
miniprogram/
  app.json app.ts app.wxss              小程序入口与全局样式
  pkg-resource/publish/index.*          资源发布页（两步表单）
  pkg-resource/publish/success.*        提交成功页
  pkg-resource/mine/index.*             我的发布页
  domain/form.ts                        一句话与表单校验、AI 标记增删（纯函数）
  domain/publishModel.ts                页面状态机：预填/降级/编辑回显（纯函数）
  domain/autosave.ts                    10 秒定时自动保存控制器（可注入定时器）
  domain/prefill.ts                     AI 预填 10 秒竞速超时（可注入定时器）
  domain/submit.ts                      提交与 409 force 重试流程（可注入传输层）
  domain/contact.ts                     联系方式文本与字段扫描（纯函数）
  domain/types.ts                       共享类型
  config/env.ts                         环境变量配置装载（缺失即 ConfigError）
  services/resourceApi.ts               服务层（唯一数据出入口，mock 与真实接口替换点）
  services/errors.ts                    ApiError 错误模型
  services/entry.ts                     页面入口 query 解析（纯函数）
  mock/data.ts                          虚构示例与预填样本
  mock/resourceService.ts               mock 接口：prefill / submit / loadRecord
tests/                                  单元测试（vitest，node 环境直调纯函数）
docs/checks/                            类型检查、单元测试、反向对照、开发者工具原始日志
docs/screenshots/                       5 张验收截图 + INDEX.md 逐张文案抄录
scripts/build-npm.mjs                   构建 npm 组件产物
```

## 依赖与环境

- Node.js ≥ 18（本地实测 v26.13.1），npm ≥ 9（实测 11.20.0）
- 微信开发者工具（用于模拟器预览与截图；纯跑测试不需要）
- 运行时依赖：`tdesign-miniprogram` 1.18.0
- 开发依赖：`typescript` 5.7.2、`vitest` 5.1.2、`miniprogram-api-typings` 5.3.1、`@types/node` 26.6.11

安装：

```powershell
npm install
```

预期输出：安装过程无 error，结束后生成 `node_modules` 与 `package-lock.json`，末尾出现 `added N packages` 一类统计行。

## 构建 npm 产物

```powershell
npm run build:npm
```

该脚本把 `node_modules/tdesign-miniprogram/miniprogram_dist` 复制到 `miniprogram/miniprogram_npm/tdesign-miniprogram`。预期输出：

```text
[build-npm] tdesign-miniprogram@1.18.0 → <repo>/miniprogram/miniprogram_npm/tdesign-miniprogram
[build-npm] 产物文件数 1191，总字节 1533408
```

## 类型检查

```powershell
npm run typecheck
```

等价于 `npx tsc --noEmit`，覆盖 `miniprogram/` 与 `tests/` 全部 TypeScript 源文件（strict、noUnusedLocals、noUnusedParameters 全开）。预期输出：无任何输出，退出码 0。

## 单元测试

```powershell
npm test
```

等价于 `npx vitest run`。七个测试文件、51 个用例：

```text
 ✓ tests/form.spec.ts (12 tests)
 ✓ tests/ai-mark.spec.ts (8 tests)
 ✓ tests/autosave.spec.ts (7 tests)
 ✓ tests/submit.spec.ts (6 tests)
 ✓ tests/prefill.spec.ts (5 tests)
 ✓ tests/config.spec.ts (7 tests)
 ✓ tests/entry.spec.ts (6 tests)

 Test Files  7 passed (7)
      Tests  51 passed (51)
```

逐用例清单见 `docs/checks/unit-tests.log`；`docs/checks/reverse-control.log` 是四条反向对照（故意改坏 → 变红 → 还原 → 变绿）。

## 一键自检

```powershell
npm run verify
```

依次执行 `build:npm`、`typecheck`、`test`，三步都返回 0 即工程可交付。

## 页面入口参数

`pkg-resource/publish/index` 支持以下 query（只做入口解析与场景注入，不改变页面内校验规则）：

| 参数 | 取值 | 作用 |
| --- | --- | --- |
| `resourceId` | 资源编号 | 编辑模式：从「我的发布」进编辑，直接进第 2 步并回显该记录 |
| `text` | 任意文案 | 预填一句话描述，仍停留在第 1 步，用于展示第 1 步已输入状态 |
| `autofill` | `1` | 自动执行一次「AI 帮我填写」，从第 1 步进入第 2 步并带 AI 标记 |
| `prefill` | `normal` / `degraded` / `slow` | AI 预填场景；`degraded` 触发「AI 暂时不可用，请手动完善」；`slow` 故意超过 10 秒触发前端超时降级 |
| `submit` | `ok` / `contact` / `duplicate` | 提交场景；`contact` 返回 CONTACT_NOT_ALLOWED，`duplicate` 首次返回 409 |
| `autosubmit` | `1` | 进入后自动点一次「提交审核」，用于演示联系方式报错与提交成功页 |
| `latency` | 毫秒整数 | mock 接口延迟，仅演示用 |

所有参数最终都会走与手输完全相同的校验与状态迁移函数，不绕过任何业务规则。

## 与真实接口的对接点

- 所有数据出入口收敛在 `miniprogram/services/resourceApi.ts` 的 `resourceApi`（及 `createLiveClient(env)`），替换内部实现即可接入真实后端，页面无需改动。
- `POST /api/mini/resources/prefill` 的请求/响应形状见 `miniprogram/domain/types.ts` 的 `PrefillResult`（`fields` / `missingFields` / `degraded`）。
- `POST /api/mini/resources` 的请求体为 `{ form, force }`；首次 `force=false`，收到 `409 DUPLICATE_SUSPECTED` 且用户确认后以 `force=true` 重提。
- 配置只从环境变量读取（`RESOURCE_API_BASE_URL` / `RESOURCE_APP_ID` / `RESOURCE_REQUEST_TIMEOUT_MS`），任一缺失或为空即抛 `ConfigError` 并中止启动，**不设任何默认值**。
- 页面不展示任何联系方式；`miniprogram/domain/contact.ts` 的 `textHasContact` / `scanContactFields` 用于本地预检与单元测试，证明校验口径。

## 证据

`docs/checks/` 是逐条命令的原始日志：`typecheck.log`、`unit-tests.log`（51 个用例逐行）、`verify.log`、`reverse-control.log`（4 条反向对照）、`devtools.log`（开发者工具 import / 编译 / console / network 抓取记录）、`build-npm.log`。

`docs/screenshots/` 是微信开发者工具模拟器实拍截图，文件名前缀即验收点编号；每张图的入口参数与画面文案原文逐条抄录在 `docs/screenshots/INDEX.md`。
