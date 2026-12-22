# 会员空间平台 · 标签组件与多选标签面板（tag / tag-picker）

微信原生小程序 + TypeScript + TDesign 小程序组件实现的工单 2090 交付物：基础标签组件 `components/tag`
与分组多选标签面板 `components/tag-picker`，供「资源筛选」「资源发布表单」「企业资料维护」三处复用。

- 仓库：https://github.com/liaoyuqing/clawhunt-2090-tag-picker
- 技术栈：微信原生 WXML/WXSS + TypeScript（`useCompilerPlugins: ["typescript"]`）+ TDesign 小程序组件 1.18
- 单元测试：Jest 29 + ts-jest，10 个测试文件 63 条用例全部通过（含 mock `wx.createSelectorQuery` 真实执行折叠分支的 6 条）
- 演示数据全部为虚构企业/资源标签，不含任何真实企业或个人信息，也不请求任何后端接口
- **仓库不携带任何真实 AppID/AppSecret**：`project.config.json` 的 `appid` 为官方游客值 `touristappid`，导入开发者工具后请填写自己账号的 AppID（或用测试号），仓库与全部提交历史中均无真实小程序 AppID/AppSecret。

## 1. 目录结构

```
./
├── app.json / app.ts / app.wxss / sitemap.json   小程序入口（三个演示页）
├── project.config.json                           开发者工具工程配置（npm 构建、TS 编译插件）
├── tsconfig.json / jest.config.js                类型检查与单测配置
├── package.json                                  依赖与脚本
├── components/
│   ├── tag/
│   │   ├── index.ts / index.wxml / index.wxss / index.json
│   │   └── style.ts                              类型/尺寸归一化、配色表、class 生成
│   └── tag-picker/
│       ├── index.ts / index.wxml / index.wxss / index.json
│       └── logic.ts                              纯函数层：归一化、过滤、选择、折叠度量、防抖
├── pages/
│   ├── index/index.*                             导航页
│   ├── tag/index.*                               tag 三配色 × 两尺寸 × 三态演示
│   └── picker/index.*                            tag-picker 演示（回显、上限 toast、搜索）
├── tests/                                        Jest 用例（10 个文件 63 条）
└── docs/
    ├── test-output.txt                           `npm test` 原始输出
    ├── checks/typecheck.log                      `npm run typecheck` 输出（0 字节 = 无错误）
    ├── checks/ac-states.log                      AC 状态项 · 期望值 · 实测值 · 证据文件
    └── evidence/*.png                            模拟器截图（441×951）
```

## 2. 环境要求

- Node.js ≥ 18（本次实测 Node 26.13.1 / npm 11，Windows 11）
- 微信开发者工具稳定版（本次实测 1.06 系列，用于构建 npm 与模拟器截图）
- 无需任何服务端、数据库或网络接口，组件是纯前端受控组件
- 依赖闭源锁定：`tdesign-miniprogram` 精确锁 `1.18.0`（不带 `^`/`~`），`package-lock.json` 含 `integrity` 哈希并入库

## 3. 安装与构建

```bash
npm ci               # 按 lock 复现安装（实测 EXIT 0，282 个包）；也可 npm install
npm test             # 运行 63 条单元测试（等价 npx jest --ci --runInBand）
npm run typecheck    # tsc --noEmit 全量类型检查
```

### 3.1 供应链说明

- `tdesign-miniprogram` 精确锁定 **1.18.0**——这是 npm registry 当前的 `latest`（`npm view tdesign-miniprogram version` 实测输出 `1.18.0`，`dist-tags.latest` 同为 `1.18.0`）。
- `package-lock.json` 记录了每个包的 `resolved` 与 `integrity`（sha512）哈希，`npm ci` 校验后安装，可复现且防篡改；实测 `npm ci` 退出码 0，安装 282 个包。
- 本项目 `package.json` 无 `postinstall` / `preinstall` / `prepare` 脚本，`.npmrc` 未配置自定义 registry（使用默认公共 registry），无额外二进制下载步骤。
- 仓库为 **public**：ClawHunt 平台交付核对要求匿名可读的公开仓库；代码著作权随交付转移给客户，客户验收后可随时将其转为私有或迁入自有 Git 服务。

### 3.2 仓库不入库的构建产物

`miniprogram_npm/`（由开发者工具「构建 npm」生成的 TDesign 小程序组件产物）与 `node_modules/` 均在 `.gitignore` 中，不入库。**这是必须的**：小程序 npm 包需要开发者工具按当前基础库版本重新构建，且 TDesign 组件的真实渲染行为只能在其构建产物 + 真实小程序运行时下验证（本仓库单测只覆盖纯逻辑层与本仓库组件代码，不 vendor、不修改 TDesign 源码）。

在微信开发者工具中：

1. 导入本目录（`project.config.json` 已就位，`appid` 为官方游客值 `touristappid`，请改成自己账号的 AppID）；
2. 菜单「工具 → 构建 npm」（或 CLI `build_npm`），生成 `miniprogram_npm/tdesign-miniprogram`；
   `miniprogram_npm/` 与 `node_modules/` 均不入库，必须本地构建一次。

## 4. 演示页

| 页面 | 路径 | 内容 |
| --- | --- | --- |
| 导航 | `pages/index/index` | 跳转两个组件演示页 |
| tag 演示 | `pages/tag/index` | industry / resource / status 三配色，small / medium 两尺寸，默认 / 选中 / 可关闭 / 禁用四态，点击与关闭事件回显 |
| tag-picker 演示 | `pages/picker/index` | 行业（多选，max 5）、资源类别（单选）、状态（多选，max 5）三组；搜索、展开收起、重置、确定；工具栏可一键「载入回显示例」「清空回显」，底部输出 confirm / change 事件 JSON |

## 5. tag 组件 API

| 属性 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `type` | `'industry' \| 'resource' \| 'status'` | `'industry'` | 三套配色：industry 蓝、resource 绿、status 橙 |
| `size` | `'small' \| 'medium'` | `'medium'` | 字号/内边距/高度两档 |
| `closable` | `boolean` | `false` | 显示关闭按钮，点击 emit `close` |
| `selected` | `boolean` | `false` | 选中态：实心底色 + 白字 |
| `disabled` | `boolean` | `false` | 置灰、不响应点击与关闭 |

| 事件 | 载荷 | 触发时机 |
| --- | --- | --- |
| `click` | `{ type, selected, disabled }` | 点击标签主体（`disabled` 时仍会派发，由宿主决定是否忽略；tag-picker 内部对 count=0 自行拦截） |
| `close` | `{ type }` | 点击关闭按钮 |

插槽：默认插槽为标签文案（`<tag type="status" size="small">招募中</tag>`）。

配色常量见 `components/tag/style.ts` 的 `TAG_PALETTE`：industry `#0052d9`/`#ecf2fe`、resource `#0e7a3f`/`#e8f8ef`、status `#8c5a00`/`#fff5e5`。

## 6. tag-picker 组件 API

### 6.1 属性

| 属性 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `groups` | `PickerGroup[]` | `[]` | 分组数据，见 6.3 |
| `value` | `Record<string, string[]>` | `{}` | 回显值：`{ [groupKey]: string[] }`；单选组取数组首项 |
| `showSearch` | `boolean` | `true` | 是否显示顶部搜索框 |
| `showFooter` | `boolean` | `true` | 是否显示底部「重置 / 确定」 |
| `collapseRows` | `number` | `2` | 每组默认显示行数，超出折叠并提供「展开全部 / 收起」 |
| `searchPlaceholder` | `string` | `'搜索标签'` | 搜索框提示文案 |
| `confirmText` / `resetText` | `string` | `'确定'` / `'重置'` | 底部按钮文案 |
| `emptyText` | `string` | `'无匹配项'` | 搜索无结果提示文案 |

### 6.2 事件

| 事件 | 载荷 | 触发时机 |
| --- | --- | --- |
| `change` | `{ [groupKey]: string[] }` | 任一选项选择变化、重置后 |
| `confirm` | `{ [groupKey]: string[] }` | 点击「确定」，仅返回有选中值且存在的分组 |
| `reset` | `{ [groupKey]: string[] }`（全空） | 点击「重置」，同时清空搜索词与折叠态 |
| `expand` | `{ key, expanded }` | 某组展开 / 收起 |

### 6.3 数据结构

```ts
interface PickerOption { value: string; label: string; count?: number } // count 省略=不限；0=置灰不可选
interface PickerGroup {
  key: string;            // 分组唯一键，同时是 value 的键
  title: string;          // 分组标题
  options: PickerOption[];
  mode?: 'single' | 'multiple'; // 每组的单选/多选，缺省 single
  multiple?: boolean;     // 兼容写法，mode 缺省时生效
  max?: number;           // 多选上限，缺省 5；单选组恒为 1
  type?: 'industry' | 'resource' | 'status'; // 该组标签配色，缺省 industry
}
```

```html
<tag-picker
  groups="{{groups}}"
  value="{{value}}"
  bind:change="onChange"
  bind:confirm="onConfirm"
  bind:reset="onReset"
/>
```

### 6.4 行为规则（均可在 `components/tag-picker/logic.ts` 找到纯函数实现）

- **单选**：点选新值即替换旧值（组内最多 1 项）。
- **多选上限**：达到 `max`（默认 5）后继续点未选项，不改变选择集，只弹 toast「最多选择 5 个」（文案由 `limitMessage(max)` 生成，随 `max` 变化）。
- **count = 0**：选项置灰，点击不改变选择集、不派发 `change`、不弹 toast（`toggleOption` 返回 `effect.type = 'blocked'`、`reason = 'count-zero'`，且先于任何状态变更判定）。
- **搜索过滤**：按 `label` 包含匹配（`trim` + 大小写不敏感），输入防抖 200ms；无命中显示「无匹配项」。
- **折叠**：渲染后用 `createSelectorQuery` 测量每个选项的 `rect.top`，按 1px 容差去重得到行数；行数大于 `collapseRows` 时计算第 3 行首项与第 1 行首项的差值作为裁剪高度，只显示前 `collapseRows` 行并给「展开全部」。
- **回显**：`value` 变化时按 `selectionFromValue` 重建选择集，自动丢弃未知选项、`count = 0` 选项与超上限的多余项（单选取第一个）。
- **重置**：清空选择、搜索词与折叠态，并连续派发 `reset` 与 `change`。

## 7. 验收标准对照

| AC | 要求 | 实现 / 证据 |
| --- | --- | --- |
| AC1 | 单测覆盖单选、多选上限提示、搜索过滤、重置、回显 5 场景且全部通过 | `tests/tag-picker.single.test.ts`(6)、`tests/tag-picker.limit.test.ts`(6)、`tests/tag-picker.search.test.ts`(10)、`tests/tag-picker.reset.test.ts`(5)、`tests/tag-picker.value.test.ts`(8)，合计 35 条；折叠分支另由 `tests/tag-picker.fold-runtime.test.ts`(6) 在 node 内 mock `wx.createSelectorQuery` 真实执行；全量 63 条见 `docs/test-output.txt` |
| AC2 | count=0 选项点击无效（单测断言） | `tests/tag-picker.count-zero.test.ts`(6)：选择集前后相等、`changed=false`、`effect.type='blocked'`、不派发事件、回显丢弃 |
| AC3 | tag 三种配色 + tag-picker 展开/收起截图 | `docs/evidence/01-tag-colors.png`（industry/resource/status × small/medium × 默认/选中/可关闭）、`docs/evidence/02-picker-collapsed.png`（2 行 + 展开全部）、`docs/evidence/03-picker-expanded.png`（展开 + 收起）；折叠分支单测 `tests/tag-picker.fold-runtime.test.ts`(6) |

辅助证据：`docs/evidence/04-picker-echo.png`（回显 5 项）、`docs/evidence/05-picker-selected5.png`（已选 5/5）、`docs/evidence/06-limit-toast.png`（toast「最多选择 5 个」+ change JSON）、`docs/evidence/00-index.png`。全部截图为 441×951 PNG，字段级实测值见 `docs/checks/ac-states.log`。

## 8. 对接点（依赖 S1-PROTO 的 mock 说明）

需求注明依赖 S1-PROTO（可点击原型）。本组件不发起任何网络请求，对接面是纯数据契约：

- 宿主把 `groups` 按 6.3 的结构喂入，`options[].count` 由后代接口（资源计数聚合）填充；未就绪时省略 `count` 即可保持可选。
- `value` 建议由页面持有（受控用法），在 `bind:confirm` 里落库或调保存接口，再回填 `value` 完成回显。
- 演示数据位于 `pages/picker/index.ts`，只用于展示，与任何真实接口无关。

## 9. 已知限制

- 折叠依赖渲染后测量：组件在 `createSelectorQuery` 回调里把 rect 交给纯函数 `foldViewGroups`；无渲染环境（拿不到 rect）时 `overflow` 为 `false`，等价于全部展开。该分支已由 `tests/tag-picker.fold-runtime.test.ts` 在 node 内 mock `wx.createSelectorQuery` 真实覆盖，不依赖真机。
- 折叠态在 `groups` / `value` 变化时重置为全部展开（避免测量结果与旧状态错配），展开态不跨页面保持。
- 单选组不弹上限提示（上限恒为 1，点击即替换，符合单选语义）。
- 组件未内置「全选 / 反选」，按本单范围不引入。
