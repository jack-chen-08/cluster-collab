# clawhunt-2125-mini-home

会员空间平台微信小程序 · 首页（pages/home/index）：顶部搜索框、轮播 banners、入口格、推荐资源、推荐活动、数据条。

## 技术栈

- 微信原生小程序 + TypeScript 编译（project.config.json 的 `setting.useCompilerPlugins = ["typescript"]`）
- TDesign 小程序组件（tdesign-miniprogram 1.18.0，已构建到 `miniprogram/miniprogram_npm/`）
- 单元测试 vitest 5，类型检查 tsc 5.9

## 本地运行

```bash
npm install
# 用微信开发者工具导入本目录（miniprogramRoot = miniprogram/），或：
# 已构建好 miniprogram_npm，无需再 build npm；若删除请执行 npm i 后在工具里「构建 npm」。
npm run typecheck   # tsc -p tsconfig.json --noEmit
npm run test        # vitest run
```

## 配置与部署边界（数据主权）

接口基址只从配置读取，仓库默认不指向任何公开静态托管：

1. `wx.getStorageSync('API_BASE')`：运维/本地运行时下发（最高优先级）；
2. 编译期注入的常量 `__API_BASE__`（由构建脚本注入，`miniprogram/config.ts` 用 `declare const __API_BASE__` 声明）；
3. 两者都为空时退化为同源相对路径 `/api`，首屏即请求 `/api/mini/home`。

- GitHub Pages 仅用于本单取证截图的演示注入，地址只出现在 `docs/` 与演示构建变体 `tools/demo-config.ts`（取证时把 `__API_BASE__` 指向它），生产配置不读取它。
- 真实部署由运维注入 `API_BASE`；前端只负责拼接，不硬编码任何托管域名。
- mock 与真实请求显式隔离：`miniprogram/config.ts` 的 `USE_MOCK`（默认 `false`）决定 `services/home.ts` 走 `core/mock-home.ts` 还是 `wx.request`；`tests/page-session.test.ts` 断言 `USE_MOCK=false` 时只调用 `wx.request`。
- 仓库内所有数据均为虚构演示数据，不包含真实企业信息。

## 接口

页面始终走真实 `wx.request`，接口路径由 `core/scenario.ts` 拼接（`API_BASE` + `endpoints`）：

- `GET {API_BASE}/mini/home`：首屏唯一一次请求（下拉刷新追加 `?refresh=1`）
- 失败态 / 空态：页面参数 `?scenario=error` / `?scenario=empty` 分别请求 `/mini/home-error`（404）与 `/mini/home-empty`（推荐区为空）

后端就绪后：运维注入 `API_BASE` 即可，接口路径与页面逻辑无需改动；`services/home.ts` 是唯一对接点，`api/` 目录仅用于本单演示数据。

## 验收对照（截图见 docs/evidence/）

| AC | 内容 | 证据 |
|----|------|------|
| AC1 | 加载中 / 正常 / 接口失败 / 推荐区为空 四态 | ac1-loading.jpg、ac1-normal-15promax.jpg、ac1-error.jpg、ac1-empty.jpg、ac1-empty-scrolled.jpg |
| AC1b | 顶部搜索框点击切到商机 tab 并聚焦搜索 | ac1-search-entry.jpg + tests/search-entry.test.ts |
| AC2 | 未认证点击仅认证会员入口出现提示 | ac2-verify-prompt.jpg + tests/auth.test.ts |
| AC3 | 首屏只发 1 次 /api/mini/home | docs/checks/ac3-network.log（命中数=1）+ docs/checks/ac-states.log + tests/state.test.ts 单飞用例 |
| AC4 | iPhone SE 与 15 Pro Max 无溢出 | ac1-normal-se.jpg、ac4-cards-se.jpg、ac4-events-se.jpg、ac1-normal-15promax.jpg、ac4-cards-15promax.jpg、ac4-events-15promax.jpg |

## 目录

- `miniprogram/pages/home/`：首页页面（wxml/wxss/ts/json）
- `miniprogram/components/home-skeleton/`：加载中 skeleton
- `miniprogram/core/`：状态机、归一化、认证判定、导航、格式化、跨页搜索聚焦标记、mock fixture（mock-home.ts / mock-opportunities.ts，仅由 USE_MOCK 分支使用）
- `miniprogram/services/`：请求与会话（接口对接点）
- `miniprogram/config.ts`：API_BASE 解析、endpoints、USE_MOCK
- `api/mini/`：演示用静态接口数据文件（本单取证，可删）
- `tools/demo-config.ts`：演示构建变体，取证时注入 `__API_BASE__`
- `tests/`：vitest 单测（13 suites / 65 tests）
- `docs/evidence/`：验收截图；`docs/checks/`：测试与网络证据日志