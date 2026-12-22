# 会员空间平台 · 品牌规范「字体与排版」三端修订

对应工单 S6-BRAND-003。覆盖工作台、微信小程序会员端、官网三端，交付物为：字体与排版章节（Markdown）、三端 8 级字号层级、rpx 换算表、token JSON、已落盘的 Figma 文字样式文件（24 条 Text Style）与可复现插件、可截图取证的静态样张、以及把这些串起来的一致性校验脚本。

仓库内不含任何真实企业或个人数据；示例文案均为虚构。

## 交付物一览

| 交付物 | 路径 | 说明 |
| --- | --- | --- |
| 字体与排版章节 | `docs/brand-typography.md` | 正式章节：假设基线、字体栈与许可证、三端 8 级、金额格式、中英混排、截断、修订前后对照、对接点 |
| rpx 换算表 | `docs/rpx-conversion.md` | 750 设计宽公式、375/390/414 三档、取整策略、机器校验说明 |
| Token JSON | `tokens/typography.tokens.json` | Tokens Studio 可导入；4 个集合、128 个 token；小程序含 rpx 与 px@375 双值 |
| Figma 文字样式 | `figma/2123-brand-typography.fig` + `tools/figma-text-styles/` | 已落盘的 Figma 本地副本：24 条 Text Style（Workbench/*、Site/*、MiniApp/*）+ 24 行样张页，随仓库公开分发；插件可从 token 重新生成同样 24 条。面板与样张截图在 `docs/screenshots/`，对应表见 `docs/figma-styles.md` |
| 静态样张 | `specimens/index.html` + `specimens/tokens.css` | 浏览器直接打开，三端 8 级、金额、混排、截断同页展示，可截图 |
| 一致性校验 | `tools/verify.mjs` | 31 项检查：token 结构、rpx 换算、章节 ↔ token 对应、样张 CSS 同源、插件与 token 同步、`.fig` 容器与截图 |
| 金额格式化参考实现 | `tools/money-format.mjs` + `tools/test/money-format.test.mjs` | 把「分」渲染成规范文本，5 组单测 |
| 证据日志 | `docs/checks/` | 四次真实运行的原样输出（一致性校验、金额单测、插件单测、插件生成物同步检查） |

## 环境要求

| 依赖 | 版本 | 必需 |
| --- | --- | --- |
| Node.js | ≥ 20（实测 v26.13.1） | 校验脚本、单测、CSS 生成 |
| 浏览器 | 任意现代浏览器 | 打开样张、截图 |
| Figma | 桌面端或网页版 | 仅导入插件时需要 |
| Python 3.11 + fonttools | 可选 | 仅启用自托管字体子集化时需要，本仓库不携带字体二进制 |

无 npm 依赖，**不需要 `npm install`**；仓库不含 `package.json`，脚本全部使用 Node 内置模块。

## 快速开始

```bash
node tools/verify.mjs                         # 31 项一致性校验
node --test tools/test/                       # 金额格式单测（5 组）
node tools/figma-text-styles/test-plugin.mjs  # Figma 插件单测（11 项）
node tools/build-figma-plugin.mjs --check     # 插件生成物与 token 是否同步
node tools/build-specimen.mjs                 # 重新生成 specimens/tokens.css
```

打开样张：直接双击 `specimens/index.html`，或在浏览器地址栏打开该文件。

## 测试与真实输出

### 1. 一致性校验（31 项）

```text
$ node tools/verify.mjs
## token 结构
PASS  token JSON 可解析且声明 4 个集合  (core > web-workbench > web-site > mini-program)
PASS  三端集合各含 8 级且无多余层级  (3 端 × 8 级)
PASS  每级恰好 5 个属性：字号/行高/字重/字间距/styleName  (24 级 × 5 属性)
PASS  styleName 与「端前缀/层级」一一对应且 24 个唯一  (24 个样式名)
PASS  token 叶子总数 128（5 core + 3 端字体族 + 120 级属性）  (128 个)
PASS  字号/行高为合法 px 且行高不小于字号、比例不超过 2.5
PASS  字重仅 400/600，字间距为 em 且绝对值不超过 0.2
PASS  小程序 rpx 与 px@375 严格 2:1，且均为整数 rpx  (16 组双值)
PASS  Web 端不携带 rpx 扩展（避免与小程序混淆）

## 字体栈与许可证
PASS  Web 字体栈为系统字体且无 url()/外域请求  (8 级回退)
PASS  小程序字体 token 为 inherit（系统默认）
PASS  文档含许可证表与自托管子集化方案

## Markdown 章节 ↔ token 一致性
PASS  章节包含 6 项要求的全部小节  (6 项要求全覆盖)
PASS  24 个 Figma 样式名全部出现在章节中  (24 个)
PASS  24 个 token 路径全部出现在章节中
PASS  修订前后对照表至少 12 行且与假设基线编号对应  (12 行)

## rpx 换算表
PASS  文档含换算公式与 750 基准说明
PASS  字号换算表 8 行 × 3 档宽度全部等于公式重算值  (24 个单元格)
PASS  行高换算表 8 行 × 3 档宽度全部等于公式重算值  (24 个单元格)

## 样张与 CSS
PASS  specimens/tokens.css 与 token 文件同源（可重建一致）  (7663 字符)
PASS  样张页引用 tokens.css 并覆盖 24 个文字样式

## Figma 插件与 .fig 落盘
PASS  manifest.json 合法（无 UI、不联网、动态页面）  (ClawForge 2123 Typography Styles)
PASS  code.tpl.js 保留 __TOKENS__ 占位（模板可再生成）  (7416 字符)
PASS  code.js 与 tokens/typography.tokens.json 同步（生成物未过期）  (同步)
PASS  figma/2123-brand-typography.fig 是合法 .fig（ZIP 容器含 canvas.fig 与 meta.json）  (84262 B canvas + meta.json)
PASS  docs/figma-styles.md 的 24 行表格与 token 样式名逐条一致  (24 行)
PASS  四张 Figma 取证截图存在且非空  (4 张)
PASS  code.js 语法可编译（vm.Script）  (16571 字符)
PASS  插件 buildSpecs 产出的 24 个样式名与 token 完全一致  (24 条)
PASS  插件说明含 Figma 导入步骤与字体近似声明

## 金额格式化
PASS  工具输出与文档第 5 节示例逐条一致  (6 条)

SUMMARY: 31 passed, 0 failed
RESULT: PASS
```

原样日志：`docs/checks/verify-output.txt`。

### 2. 金额格式单测（5 组）

```text
$ node --test tools/test/
✔ 标准符号样式：千分位 + 两位小数 + ¥ 前缀 (1.5466ms)
✔ 负数：减号前缀与括号两种样式 (1.924ms)
✔ 后缀样式：数字后一个半角空格再接「元」 (0.4799ms)
✔ 紧凑样式：万元 / 亿元阈值与进位 (0.3321ms)
✔ 非法输入必须抛错，不做静默兜底 (1.3218ms)
ℹ tests 5
ℹ suites 0
ℹ pass 5
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 445.4336
```

原样日志：`docs/checks/test-money.txt`。

### 3. Figma 插件逻辑（11 项）

```text
$ node tools/figma-text-styles/test-plugin.mjs
PASS  插件导出 buildSpecs / SPECS / lsPx  (ok)
PASS  内联 token 恰好 3 端，无多余集合  (web-workbench,web-site,mini-program)
PASS  样式总数 24（3 端 × 8 级）  (24)
PASS  样式名与预期 24 个逐字一致且无重复  (24/24)
PASS  每端 8 级顺序与 token 层级一致  (display→overline)
PASS  字号/行高/字重/字间距逐条等于 token 值  (24 × 5 属性)
PASS  buildSpecs(仓库 token) 与内联 SPECS 完全一致（防数据漂移）  (24 条一致)
PASS  字号字符串解析为像素数值  (40px→40)
PASS  em 字间距换算为像素（Figma PIXELS 单位）  (0.08em@12=0.96px)
PASS  小程序 rpx 与插件 px 值换算自洽（rpx = px × 2，375 屏宽）  (8 级一致)
PASS  样式名命名规则统一（端/层级，无空格）  (24/24)

SUMMARY: 11 passed, 0 failed
```

原样日志：`docs/checks/test-figma-plugin.txt`。

### 4. 插件生成物与 token 同步

```text
$ node tools/build-figma-plugin.mjs --check
OK: code.js 与 tokens/typography.tokens.json 同步（24 条样式数据）
```

原样日志：`docs/checks/figma-plugin-check.txt`。

## 目录结构

```text
.
├── README.md
├── .gitattributes                    # 文本统一 LF 行尾
├── docs/
│   ├── brand-typography.md          # 正式章节（含假设基线、对照表、验收对照）
│   ├── rpx-conversion.md            # rpx ↔ px 换算表与取整策略
│   ├── figma-styles.md              # 24 条 Figma 样式名 ↔ token 对应与复现步骤
│   ├── mocks/s1-brand.json          # S1-BRAND 接口桩
│   ├── screenshots/                 # Figma 样式面板与样张页取证截图（4 张）
│   └── checks/                      # 四次真实运行日志
├── figma/
│   └── 2123-brand-typography.fig    # Figma 本地副本：24 条 Text Style + 样张页
├── tokens/
│   └── typography.tokens.json       # Tokens Studio 格式，128 个 token
├── tools/
│   ├── verify.mjs                   # 31 项一致性校验
│   ├── build-specimen.mjs           # token → specimens/tokens.css
│   ├── build-figma-plugin.mjs       # token → 插件 code.js（--check 校验同步）
│   ├── money-format.mjs             # 金额格式化参考实现
│   ├── test/money-format.test.mjs   # 金额单测
│   └── figma-text-styles/           # Figma 插件（manifest/code.tpl/code/README/单测）
└── specimens/
    ├── index.html                   # 静态样张
    └── tokens.css                   # 由 token 生成的 CSS 变量与样式类
```

## 三端 8 级速览

| 层级 | 工作台 px | 官网 px | 小程序 rpx（px@375） |
| --- | --- | --- | --- |
| display | 40 / 48 | 56 / 64 | 72 / 88（36 / 44） |
| h1 | 32 / 40 | 40 / 48 | 56 / 72（28 / 36） |
| h2 | 24 / 32 | 32 / 40 | 44 / 60（22 / 30） |
| h3 | 20 / 28 | 24 / 32 | 36 / 52（18 / 26） |
| body-lg | 16 / 26 | 18 / 30 | 32 / 48（16 / 24） |
| body | 14 / 22 | 16 / 28 | 28 / 44（14 / 22） |
| caption | 12 / 20 | 14 / 22 | 24 / 36（12 / 18） |
| overline | 12 / 16 | 12 / 18 | 22 / 32（11 / 16） |

格内为「字号 / 行高」；字重工作台与官网同为 display~h3 600、body-lg/body/caption 400、overline 600，小程序一致。字间距见 `docs/brand-typography.md` 第 4 节。

## 在项目里消费这套 token

### Web（工作台与官网）

`specimens/tokens.css` 是可直接引入的产物，包含 CSS 变量与 24 个 `.text-*` 类：

```css
@import url("./specimens/tokens.css");

:root {
  --td-font-family: var(--font-family-web); /* 工作台主题入口，组件内不再覆写字体族 */
}
```

| 本项目变量 | 用途 |
| --- | --- |
| `--font-family-web` | 全局字体栈（TDesign 主题 `--td-font-family` 的值） |
| `--wb-<层级>-size` / `-line` / `-weight` / `-track` | 工作台单级四属性 |
| `--site-<层级>-*` | 官网单级四属性 |
| `--mp-<层级>-size-rpx` / `-line-rpx` | 小程序 rpx 原值（另有 px 值供桌面预览） |

TDesign 各版本组件级字号变量名不同，本仓库只规定四属性取值；接入时把组件字号映射到上表变量，不新增第五套数值。

### 微信小程序

```css
/* app.wxss：只注入变量，不声明 font-family（保持系统默认字体） */
:root, page {
  --mp-body-size: 28rpx;
  --mp-body-line: 44rpx;
}

.card-title {
  font-size: 36rpx;   /* h3 */
  line-height: 52rpx;
  font-weight: 600;
}
```

### Tokens Studio（Figma）

1. 打开 Figma，运行 Tokens Studio 插件。
2. `Tools → Load from file`（或 Import）选择 `tokens/typography.tokens.json`。
3. 导入后可见 `core`、`web-workbench`、`web-site`、`mini-program` 四个集合；`$metadata.tokenSetOrder` 决定叠加顺序。
4. 需要落到 Figma 本地文字样式时，改用 `tools/figma-text-styles` 插件（Tokens Studio 生成的是变量/样式集合，命名以插件为准）。

### 金额

接口字段固定为 `amount_fen`（整数，单位分）。前端调用 `tools/money-format.mjs`，不自行做除法展示：

```js
import { formatCents } from './tools/money-format.mjs';
formatCents(123456);            // ¥1,234.56
formatCents(-123456);           // -¥1,234.56
```

## 对接点说明

| 依赖 | 状态 | 接口桩 / 契约 |
| --- | --- | --- |
| S6-BRAND-001 偏差清单 | 未下发 | 章节第 2 节「假设基线」以 B1–B12 编号给出自洽旧值，第 8 节对照表基于该基线；收到清单后只替换旧值列，结构与取值不变 |
| S1-BRAND 品牌定位与色彩 | 未下发 | `docs/mocks/s1-brand.json` 提供 `{brand.name, brand.primary_color, brand.font_license_contact, brand.voice}`；本单只读取 `name` 与 `font_license_contact`，色值不进入任何交付物 |
| 金额数据（数据中台） | 未接入 | 字段 `amount_fen:number` 正整数；负数为退款/差额；前端只格式化 |
| 工作台 TDesign 主题 | 已存在 | 通过 `--td-font-family` 注入字体栈；字号按四属性变量覆盖 |
| 小程序 TDesign 组件主题 | 已存在 | `app.wxss` 注入变量；不加载自定义字体 |
| Figma 设计库 | 已落盘（本机草稿） | `figma/2123-brand-typography.fig` 内含 24 条 Text Style 与样张页，命名与 token 逐字一致；从本单草稿文件迁到客户的 Figma 团队库需要对方库的编辑权限，迁移时用同一插件重跑即可 |

本单不调用任何后端接口，也无需数据库/缓存；全部校验可离线执行。

## 验收对照表

| AC | 要求 | 实现位置 | 判据命令 | 实测结果 |
| --- | --- | --- | --- | --- |
| AC1 | 三端各 8 级，每级含字号、行高、字重、字间距、token 名 | `docs/brand-typography.md` 4.1–4.3；`tokens/typography.tokens.json` | `node tools/verify.mjs` 的「三端集合各含 8 级」「每级恰好 5 个属性」「styleName 一一对应」 | 24 级 × 5 属性，全 PASS |
| AC2 | 小程序 rpx 换算表与 Web px 一一对应 | `docs/rpx-conversion.md` 3–4 节；token 的 `rpx`/`pxAt375` 双值 | `node tools/verify.mjs` 的「字号/行高换算表 8 行 × 3 档」 | 48 个单元格按公式重算全部一致，PASS |
| AC3 | 字体栈无境外在线字体，附来源与许可证 | `docs/brand-typography.md` 3.1–3.3；`core.font.family.*` | verify 的「Web 字体栈为系统字体且无 url()/外域请求」「文档含许可证表」 | 8 级系统栈，0 网络字体请求，PASS |
| AC4 | Figma 文字样式命名与 token 名一致 | `figma/2123-brand-typography.fig`；`tools/figma-text-styles/`（模板 + 生成器 + 单测）；`docs/figma-styles.md` | `node tools/figma-text-styles/test-plugin.mjs`（11 项）；`node tools/build-figma-plugin.mjs --check`；`node tools/verify.mjs` 的 `.fig 容器`、`24 行表格`、`四张截图` 三项 | 在 Figma 桌面版草稿里实际建出 24 条样式（提示「样式 24 条（删除旧同名 24 条）· 样张 24/24 行」），面板三组各 8 条截图取证；插件 11 项单测 PASS；`.fig` 为 ZIP 容器（canvas.fig 84,262 B）且样张页缩略图可见；样式名与 token 逐字一致 |

## 已知限制与风险

1. **Figma 样式建在我们自己的草稿文件里，没有进客户 Figma 团队库**：本环境没有客户文件的编辑权限。`.fig` 与截图证明 24 条样式真实存在且命名与 token 一致；迁入客户库由对方设计在自己文件里跑同一插件完成，属一步导入的对接动作，本 README 不声称已经替客户建好。
2. **基线是假设值**：S6-BRAND-001 偏差清单未下发，第 2 节旧值为虚构自洽值；若实际清单取值不同，只需替换对照表旧值列，本次的结构与三级取值仍需业务确认。
3. **Figma 字体是近似**：Figma 文字样式只能绑定单一字体族，插件按 Inter → Roboto → Arial 探测，本次落在 Inter；Inter 不覆盖中文，中文由系统回退（macOS PingFang SC / Windows 微软雅黑）渲染。因此样张证明的是层级/字号/行高/字重/字间距与命名，不等于中文字体已交付，字宽差异以 CSS 系统栈实测为准。
4. **`.fig` 是本地副本，不是云端分享链接**：分享链接要求把文件移进团队/项目，无法保证匿名可访问，故以 `.fig` 源文件随 public 仓库分发；`meta.json` 里文件名仍是 `Untitled`（Figma 草稿默认名），打开后可自行改名，不影响样式与页面内容。
5. **自托管字体的子集化命令未实跑**：本机未安装 fonttools，`pyftsubset` 命令与体积指标是方案性说明；默认方案为系统字体栈，不依赖子集化即可上线。
6. **样张截图为人工步骤**：`specimens/index.html` 可直接打开，截图由评审在浏览器完成；页面数值与 token 由 verify 保证同源。
7. **行尾口径**：`.gitattributes` 固定 LF；`verify.mjs` 读取时把 CRLF 归一化为 LF 再比对，所以 Windows 检出（CRLF）与 Linux（LF）都应 PASS，结论口径是「归一化后一致」，不承诺字节级相同。真实验证：全仓文本换成 CRLF 再跑 `node tools/verify.mjs`，旧版本为 26 passed / 0 failed（`docs/checks/verify-crlf-simulation.txt`，该日志对应加入 Figma 落盘检查之前的脚本）。
8. **Tokens Studio 导入未在真实 Figma 会话验证**：JSON 结构按 Tokens Studio 的 `$metadata.tokenSetOrder` + W3C 风格 token 对象书写，并由 verify 校验完整性；若所用 Tokens Studio 版本对 `$extensions` 严格校验，rpx 双值可改放独立集合，不影响主值。

## 许可证与合规

- 仓库代码（`tools/`、`tools/figma-text-styles/`）采用 MIT 许可；文档（`docs/`）与 `figma/2123-brand-typography.fig` 采用 CC BY 4.0。
- 不包含任何第三方字体二进制，因此不涉及字体再分发许可；字体栈全部为操作系统自带字体。
- 示例数据均为虚构，不含真实企业名、个人信息或客户名称。
