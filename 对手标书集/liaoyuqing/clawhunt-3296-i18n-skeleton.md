# Member Space Workbench — i18n skeleton

一个可直接复用的国际化骨架：React 18 + TypeScript + TDesign + i18next / react-i18next，
内置 zh-CN（默认）与 en-US 两种语言、外壳/业务命名空间分层、语言判定、
TDesign 与 dayjs 联动、金额与日期格式化，以及缺失词条检查脚本。
所有数据均为虚构示例数据。

## 环境要求

- Node.js 20+（开发验证于 Node 22）
- pnpm 9+（`packageManager` 声明 pnpm@11.7.0）

## 安装

```bash
pnpm install
```

`pnpm-workspace.yaml` 里用 `allowBuilds` 放行 esbuild 的 postinstall；没有这一步 pnpm 会把 esbuild 的构建脚本标记为 ignored。

国内网络可先设置镜像：`pnpm config set registry https://registry.npmmirror.com`。

## 常用命令

| 命令 | 作用 |
| --- | --- |
| `pnpm dev` | Vite 开发服务器 |
| `pnpm build` | `tsc --noEmit` + 生产构建到 `dist/` |
| `pnpm preview` | 预览生产构建 |
| `pnpm test` | Vitest 全量测试（jsdom） |
| `pnpm typecheck` | 只跑 TypeScript 类型检查 |
| `pnpm i18n:check` | 扫描词条使用情况，缺失/未使用/两语言不齐时退出码非 0 |
| `pnpm i18n:report` | 同上，另把 JSON 报告写到 `docs/checks/i18n-keys.json` |
| `pnpm shots` | 需先 `pnpm build`；用 Chromium 截取中英文工作台并校验分页文案 |

截图脚本使用 `playwright-core`，不下载浏览器，需要机器上已有 Playwright 的 Chromium（`npx playwright install chromium` 或复用现有缓存）。

## 目录

```text
src/
  i18n/
    index.ts             i18next 初始化：外壳词条、回退语言、缺失键处理器
    languages.ts         支持的语言、存储键、BCP 47 归一化
    detect.ts            语言判定：用户设置 → localStorage → 浏览器 → zh-CN
    resources.ts         外壳命名空间的静态词条
    lazy.ts              业务命名空间按需 import + useLazyNamespace
    LanguageProvider.tsx 语言状态、html lang/document.title/dayjs 同步
    tdesign.ts           TDesign globalConfig 与 dayjs locale 映射
    T.tsx                <T k="ns:key" /> 组件，开发态高亮缺失键
  locales/<语言>/         common/layout/auth/errors/settings.json（外壳）
  locales/<语言>/modules/ members.json / opportunities.json（业务，懒加载）
  utils/format.ts        formatDate / formatDateTime / formatNumber / formatMoney
scripts/i18n-check.mjs   词条检查
scripts/screenshots.mjs  浏览器截图 + AC 断言
tests/                   Vitest 用例
docs/checks/             自测命令输出
docs/screenshots/        中英文界面截图
```

## 语言判定与切换

判定顺序（`src/i18n/detect.ts`）：用户设置 → `localStorage['member-space.workbench.language']` → `navigator.languages` → `zh-CN`。
无法识别的标签不会强行落到英文，而是继续向后回退；`zh-Hant-TW`、`en_US` 这类标签会被归一化到 `zh-CN` / `en-US`。

切换语言时同步四件事：

1. `i18next.changeLanguage()`，界面词条立即生效；
2. `document.documentElement.lang`（以及 `data-language`），供无障碍与样式使用；
3. `document.title` 取 `common:app.name`；
4. `ConfigProvider` 的 `globalConfig`（TDesign 内置文案）与 dayjs locale。

## 命名空间

- 外壳：`common` / `layout` / `auth` / `errors` / `settings`，随入口一次性加载。
- 业务：`members` / `opportunities`，放在 `src/locales/<语言>/modules/` 下，通过 `import.meta.glob` 动态 import，构建后会切成独立 chunk；页面用 `useLazyNamespace('members')` 等待词条就绪后再渲染。

键统一写成 `命名空间:区块.键`（例如 `common:actions.submit`）。词条 JSON 使用扁平点号键，i18next 配置 `keySeparator: false` + `nsSeparator: ':'`，避免三层嵌套带来的歧义。

## 格式化

```ts
formatMoney(123456);                  // zh-CN → ¥1,234.56；en-US → CN¥1,234.56
formatDate('2026-03-05T02:15:00Z');   // 2026-03-05（Asia/Shanghai）
formatDateTime('2026-03-05T16:40:00Z'); // 2026-03-06 00:40（Asia/Shanghai）
formatNumber(1234567.891);            // 1,234,567.89
```

`formatMoney` 只接受整数分：用 `Number.isSafeInteger` 校验，元与分用整数除法和取模拆开，不经过浮点运算，也不做四舍五入。`$` 之外还支持负数（`-¥1,234.56`）。
货币符号固定为 `¥`（U+00A5）与 `CN¥`，不依赖运行环境的 ICU 数据。

## 新增词条的流程

1. 在 `src/locales/zh-CN/<命名空间>.json` 与 `src/locales/en-US/<命名空间>.json` 同时加键（业务模块放 `modules/`），键写成 `区块.键`；
2. 源码里用 `t('命名空间:区块.键')` 或 `<T k="命名空间:区块.键" />`，保持字面量，不要拼接；
3. 新命名空间如果是业务模块，放进 `src/locales/<语言>/modules/`，页面用 `useLazyNamespace('名字')` 等就绪后再渲染；
4. 跑 `pnpm i18n:check`：缺失、未使用、两语言不齐、缺少命名空间前缀都会退出码 1；
5. 跑 `pnpm test`，再到界面里切一次语言确认渲染。

## 缺失词条

- 开发态：`<T k>` 检测到 `i18n.exists(k) === false` 时渲染 `<mark class="i18n-missing">`，把键名显示在界面上，并对同一键只 `console.warn` 一次；
- 运行态兜底：`parseMissingKeyHandler` 返回 `⟦key⟧`，`missingKeyHandler` 转发到同一个告警函数；
- 构建前拦截：`pnpm i18n:check` 比对源码中的键与两个语言的词条，出现以下任一情况即退出码 1：缺失键、未被使用的键、只在一个语言里存在的键、缺少命名空间前缀的键。

检查脚本只识别静态字面量（`t('ns:key')`、`<T k="ns:key" />`、`getFixedT(...)('ns:key')`），拼接出来的动态键需要在代码里保持字面量（例如 `IndustryLabel` 用 switch 列出全部键）。

## 测试与证据

| 用例文件 | 覆盖内容 |
| --- | --- |
| `tests/detect.test.ts` | 语言判定顺序、标签归一化、持久化 |
| `tests/format.test.ts` | 金额整数分与 ¥ 符号、日期时区、数字分组、非法入参 |
| `tests/app-language.test.tsx` | html lang 同步、localStorage、document.title、TDesign 分页中英文案、缺失键高亮 |

`docs/checks/` 里是各条命令的真实输出（含退出码）：`test.log`、`typecheck.log`、`i18n-check.log`、`ac1-missing-key.log`、`screenshots.log`。
`docs/screenshots/` 是同一页面在 zh-CN 与 en-US 下的整页截图。

## 已知限制

- 词条检查基于静态扫描，不使用 TypeScript 类型系统；动态拼接的键不会被统计。
- 公司名属于专有名词，示例数据保留中文；行业、等级、状态等枚举都已走词条。
- 截图脚本依赖本机已安装的 Chromium；CI 中需先执行 `npx playwright install chromium`。
