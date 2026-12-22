# 会员空间平台 · 工作台外壳与 ⌘K 命令面板

面向会员空间运营人员的工作台外壳：侧边栏菜单、空间切换、今日概览，以及一个支持**中文 / 全拼 / 拼音首字母**的 ⌘K 命令面板。命令通过统一注册接口登记，权限与 `when` 条件共同决定可见性；面板具备二级列表、最近使用、全局搜索兜底与焦点锁定。

## 技术栈与运行

- React 18.3 + TypeScript 5.9（`strict`）+ Vite 7
- TDesign React 1.19（按钮、标签、基础样式）
- pinyin-pro 3.29：**本地拼音转换，运行期不发起任何网络请求**
- Vitest 5 + Testing Library + jsdom（36 个测试）
- playwright-core：仅用于可选的截图脚本，可使用本机 Edge / Chrome

```bash
npm install
npm run dev        # 开发服务器
npm run build      # tsc --noEmit && vite build
npm run preview    # 预览构建产物
npm test           # 全量测试
npm run test:ac1   # AC1 拼音首字母
npm run test:ac2   # AC2 权限过滤
npm run test:ac3   # AC3 空间二级列表
npm run test:ac4   # AC4 500 命令性能
npm run test:ac5   # AC5 焦点锁定
npm run screenshots # 需 PREVIEW_URL，可选 BROWSER_PATH
```

截图脚本读取 `PREVIEW_URL`（指向 `vite preview` 输出的地址）与可选的 `BROWSER_PATH`，以 1440×900 打开页面，生成 `docs/screenshots/` 下的三张图与 `capture.json`。

## 目录结构

```text
src/
  commands/
    types.ts        # Section / AppContext / CommandDefinition 等类型
    i18n.ts         # zh-CN / en-US 文案词典与 t()
    registry.ts     # registerCommand + CommandRegistry（校验、去重、按语言缓存索引）
    builtins.ts     # 内置命令：导航、创建、操作、设置、空间二级列表
  search/
    pinyin.ts       # 原文 / 全拼 / 首字母 / 音节索引
    match.ts        # 三级匹配：完全前缀 > 词首 > 模糊
    filter.ts       # 权限过滤、打分排序、空输入最近使用、全局搜索兜底
    recents.ts      # 最近使用（localStorage，最多 20 条）
  components/
    CommandPalette.tsx  # 面板交互、二级列表、键盘与焦点管理
    icons.tsx           # 内联 SVG 图标，无外部图标请求
  demo/catalog.ts   # 虚构的菜单、空间、设置分区与权限集合
  App.tsx           # 工作台外壳与内置命令注册
tests/              # AC1–AC5、注册表契约、匹配器、工作台集成测试
docs/               # 性能说明、AC 对照、日志与截图
```

## 命令注册接口

```ts
import { registerCommand } from './commands/registry';

const dispose = registerCommand(registry, {
  id: 'action.export-members',
  titleKey: 'cmd.exportMembers',
  keywords: ['导出会员', 'export', 'daochu'],
  section: '操作',
  icon: 'copy',
  shortcut: '⌘E',
  permissions: ['member.read'],
  when: (ctx) => ctx.route.startsWith('/members'),
  run: (runtime) => runtime.notify('已创建导出任务'),
});

dispose(); // 注销命令，索引缓存同步失效
```

`CommandDefinition` 字段：

| 字段 | 说明 |
| --- | --- |
| `id` | 全局唯一，匹配 `^[a-z0-9][a-z0-9._-]*$`，重复注册抛错 |
| `titleKey` | 文案键；词典缺失时按字面量显示 |
| `keywords` | 额外检索词，参与同一套中文 / 全拼 / 首字母匹配 |
| `section` | `导航` / `创建` / `操作` / `设置` |
| `icon` / `shortcut` | 展示用图标名与快捷键提示 |
| `permissions` | 所需权限，缺一不可 |
| `when` | 动态可见性；返回 `false` 或抛错均视为不可见 |
| `run` / `to` / `submenu` | 执行动作、跳转路由、二级列表，三者至少一个 |

`registerCommand(registry, definition)` 等价于 `registry.register(definition)`，返回注销函数。注册或注销会清空该注册表的按语言索引缓存，下一次过滤前重建。

## 内置命令

| 分区 | 命令 | 说明 |
| --- | --- | --- |
| 导航 | 工作台、会员管理、商机流转、知识库、通知中心、设置 | 由菜单配置自动生成，权限跟随菜单；关键词包含路由路径 |
| 创建 | 新建会员、新建商机、新建知识条目 | 分别要求 `member.write`、`opportunity.write`、`knowledge.write` |
| 操作 | 切换主题 | 二级：浅色 / 深色 / 跟随系统 |
| 操作 | 切换语言 | 二级：简体中文 / English |
| 操作 | 切换空间 | 二级：云栖、前滩、南山、未来科技城四个空间 |
| 操作 | 复制当前页面链接、退出登录、审计日志 | 审计日志要求 `audit.read` |
| 设置 | 打开设置 | 二级：个人资料 / 外观 / 通知偏好 / 安全与登录 |

## 匹配与排序

每个命令在**索引构建时**把标题与关键词转换成四元组：`text`（小写去分隔符原文）、`full`（全拼串）、`initials`（首字母串）、`syllables`（音节）。按键时只做字符串比较，不再调用拼音转换。

| 级别 | 规则 | 示例 |
| --- | --- | --- |
| 1 完全前缀 | 原文、全拼或首字母以查询串开头 | `tz` → `tzzx` → 通知中心 |
| 2 词首 | 从第 2 个音节起，全拼后缀或首字母后缀以查询串开头 | `zhongxin` → 通知**中心** |
| 3 模糊 | 查询串是原文、全拼或首字母的子序列 | `tzhx` → **t**ong**zh**i**x**in |

同级别内按 `300/200/100` 基础分 + 标题长度奖励 + 标题完全相等奖励 + 导航分区奖励排序；同分时标题更短者优先，再按注册顺序。结果只保留前 12 条（二级列表 20 条）。

- **空输入**：优先展示最近使用（最多 5 条，来源于 localStorage 中最近 20 条），没有历史时展示前 5 条推荐命令；二级列表展示全部子项。
- **无匹配**：固定返回一项「在全局搜索中查找「关键词」」，回车后提交全局搜索并关闭面板。
- 查询串每次按键只归一化一次；候选用插入式 top-K 选择，避免为 500 条命令全量排序。

## 键盘与无障碍

| 按键 | 行为 |
| --- | --- |
| `⌘K` / `Ctrl+K` | 打开或关闭面板（macOS 显示 ⌘K，其他平台显示 Ctrl+K） |
| 顶栏搜索提示 | 点击打开面板 |
| `↑` / `↓` | 循环移动当前项 |
| `Enter` | 执行当前项 / 进入二级列表 / 提交全局搜索 |
| `Esc` | 关闭面板并把焦点还给顶栏触发器 |
| 空输入 `Backspace` | 在二级列表中返回上一级；有输入时只删除字符 |
| `Tab` / `Shift+Tab` | 焦点在面板内循环，不逃逸到页面其他区域 |

面板使用 `role="dialog"`、`aria-modal="true"`、`aria-labelledby`；输入框为 `role="combobox"`，通过 `aria-activedescendant` 指向当前 `role="option"` 项，列表为 `role="listbox"`。打开后焦点自动进入输入框，点击遮罩或关闭按钮也会关闭。

## 性能

性能测试注册 500 条命令（10 种中文标题 × 50 组、4 个关键词/条），预热 10 轮后对 7 种查询各测 40 次，共 280 个样本：

```text
[perf] commands=500 samples=280 avg=1.027ms p50=0.968ms p95=1.710ms max=2.696ms
```

全量测试并行运行时同脚本输出 `avg=0.995ms p50=0.947ms p95=1.557ms max=3.884ms`。两种运行方式下 p95 与最大值均低于 16ms。测试同时断言 `p95 < 16` 与 `max < 16`，在断言前打印上述指标。方法与环境说明见 [docs/perf.md](docs/perf.md)，原始输出见 [ac4-performance.log](docs/evidence/ac4-performance.log)。

## 测试与证据

| AC | 验收点 | 测试文件 | 断言要点 | 证据 |
| --- | --- | --- | --- | --- |
| AC1 | 拼音首字母匹配 | `tests/ac1-pinyin.test.tsx` | `tz` 命中通知中心且排第一、`aria-activedescendant` 指向该项；另覆盖全拼、中文原文与完全前缀排序 | [ac1-pinyin.log](docs/evidence/ac1-pinyin.log) |
| AC2 | 无权限命令不出现 | `tests/ac2-permissions.test.ts` | 缺 `member.read` 时结果不含会员相关命令、只剩全局搜索项；授权后恢复；`when` 返回 false/抛错均隐藏 | [ac2-permissions.log](docs/evidence/ac2-permissions.log) |
| AC3 | 切换空间二级列表 / 退格返回 | `tests/ac3-submenu.test.tsx` | 进入后 4 个空间、空输入 Backspace 回上级、有输入时只删字符、选择后写入空间并关闭 | [ac3-submenu.log](docs/evidence/ac3-submenu.log) |
| AC4 | 500 命令单次过滤 ≤ 16ms | `tests/ac4-performance.test.ts` | 280 样本 p95 与最大值均 < 16ms，并打印实测值 | [ac4-performance.log](docs/evidence/ac4-performance.log) |
| AC5 | Tab 焦点不离开面板 | `tests/ac5-focus-trap.test.tsx` | 连续 9 次 Tab 后焦点仍在 dialog 内、Shift+Tab 从输入框回绕到面板末项、`aria-activedescendant` 随上下键更新 | [ac5-focus-trap.log](docs/evidence/ac5-focus-trap.log) |

全量 8 个测试文件、36 个测试：`Test Files 8 passed (8)`、`Tests 36 passed (36)`，见 [test-all.log](docs/evidence/test-all.log)。类型检查 `EXIT=0`，生产构建 `EXIT=0`，见 [typecheck.log](docs/evidence/typecheck.log) 与 [build.log](docs/evidence/build.log)。

### 面板截图

输入 `tz` 后仅命中「通知中心」，体现首字母匹配与当前项高亮：

![命令面板输入 tz 命中通知中心](docs/screenshots/command-palette.png)

「切换空间」二级列表（空输入 Backspace 返回上一级）：

![切换空间二级列表](docs/screenshots/command-palette-space.png)

工作台外壳（侧边栏、空间卡、概览与顶栏入口）：

![工作台外壳](docs/screenshots/workspace-shell.png)

截图由 [scripts/screenshots.mjs](scripts/screenshots.mjs) 生成，1440×900，浏览器为 Microsoft Edge（headless），采集信息见 [capture.json](docs/screenshots/capture.json)。

## 已验证边界与已知限制

- 本仓库是纯前端演示：登录态、菜单、空间与权限均由 `src/demo/catalog.ts` 中的虚构数据驱动，不连接真实后端。
- 「复制当前页面链接」依赖浏览器剪贴板权限；被拒绝时提示手动复制，不影响其他命令。
- 最近使用按浏览器 localStorage 记录，最多保留 20 条，清空站点数据后回到推荐列表。
- 构建产物单包约 554.66 kB（gzip 224.63 kB），主要来自 TDesign 组件库；未做路由级拆包。
- 截图脚本依赖本机浏览器可执行文件；可通过 `BROWSER_PATH` 指向其他 Chromium 内核浏览器。