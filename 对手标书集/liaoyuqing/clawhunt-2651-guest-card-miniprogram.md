# 节目页嘉宾卡组件 · podcast-guest-card

会员空间平台「创始人播客栏目」模块的小程序自定义组件：展示嘉宾身份与企业能力，点击企业区域进入企业能力卡页。
本仓库同时带示例页、虚构 mock 数据、微信开发者工具真实截图与可复跑的证据脚本。

- 技术栈：微信原生小程序 + TypeScript；能力标签、认证徽章用 TDesign 小程序 `t-tag`，企业 logo 用 `t-image`
- TDesign 依赖 `tdesign-miniprogram@1.18.1`（版本锁定在 `package-lock.json`），构建产物随仓库提交
- 数据全部虚构：人名、企业名、能力标签、logo 均为编造，与任何真实企业或个人无关
- 截图均为微信开发者工具内置模拟器的真实渲染；旧版浏览器等效 HTML 预览和截图已删除，不再作为证据

## 一、目录结构

```
miniprogram/
  app.json / app.ts / app.wxss / sitemap.json      小程序入口
  config/routes.ts                                路由常量（企业能力卡页路径只在这里定义）
  components/podcast-guest-card/                  本单组件：index.wxml / index.wxss / index.ts / index.json + logic.ts
  components/podcast-guest-strip/                 多嘉宾横向滚动容器
  pages/demo/                                     组件示例页（5 张单卡 + 1 组横排）
  pages/company-card/                             企业能力卡页（跳转落点）
  mock/guests.ts                                  虚构嘉宾与企业数据
  assets/logos/                                   虚构企业 logo（5 张 PNG，脚本可重生成）
  miniprogram_npm/tdesign-miniprogram/           微信开发者工具「构建 npm」产物（随仓库提交）
tests/                                            44 条 node:test 用例
scripts/                                          logo、测试日志、证据、卫生检查脚本
docs/
  screenshots/                                    5 张微信开发者工具真实截图（L0/L1/L2/L3/非会员）
  checks/                                         测试、运行日志、运行期探针、截图复核、证据与卫生日志
  design/tdesign-mapping.md                       TDesign 实际使用字段与样式映射
```

## 二、环境与安装

| 用途 | 要求 |
| --- | --- |
| 跑测试 / 证据脚本 | Node 22.18 以上（使用内置 TypeScript 类型剥离与 node:test） |
| 运行、截图与交互复核 | 微信开发者工具 2.02.0（本次实测）；导入仓库根目录，`project.config.json` 已指向 `miniprogram/` |
| 重新构建 TDesign | 已安装 Node/npm 时可在仓库根执行 `npm ci`，再在开发者工具中执行「工具 → 构建 npm」 |

直接克隆后**无需安装 node_modules 即可导入开发者工具**：`miniprogram/miniprogram_npm/tdesign-miniprogram` 已包含构建产物（1191 个文件，约 1.55 MB，103 个组件目录），`.gitignore` 仅忽略源码依赖 `node_modules/`、工具私有配置和临时文件。重新构建时才需要 `npm ci`；不要提交 `node_modules/` 或 `project.private.config.json`。

## 三、运行与验证

```
npm test              跑 44 条单元测试（视图模型、路由、mock、源码结构/TDesign 使用与示例页）
npm run test:log      同上，并把逐条结果写进 docs/checks/test.log
npm run evidence      生成 docs/checks/ac-states.log（AC 与返修项的期望/实测/证据同源生成）
npm run hygiene       卫生扫描：密钥前缀 / 鉴权头 / 完整提交摘要 / 回环地址 / 裸 IP / 保留词
npm run verify        logos → test → evidence → hygiene；不生成截图（截图需真实开发者工具）
```

预期输出（真实运行结果，完整日志见 `docs/checks/`）：

```
$ npm test
# tests 44
# pass 44
# fail 0

$ npm run hygiene
hygiene scan: files=61 text_scanned=44 rules=7
excluded: vendor=miniprogram/miniprogram_npm (TDesign devtools build); local=project.private.config.json
rule=platform_token_prefix hits=0
rule=bearer_header hits=0
rule=full_commit_digest hits=0
rule=loopback_hostname hits=0
rule=loopback_address hits=0
rule=bare_ipv4 hits=0
rule=reserved_word hits=0
result=clean
```

## 四、在微信开发者工具中打开与截图

1. 导入本仓库根目录（不要只导入 `miniprogram/`）。`project.config.json` 已设 `miniprogramRoot`、`compileType=miniprogram`、`libVersion=3.18.2`、`useCompilerPlugins=["typescript"]`。项目沿用配置中的 appid；若当前会话无该 appid 权限，可在导入时改用测试号。
2. 直接编译。TDesign 构建产物已在仓库内；若要重新生成，执行 `npm ci` 后点「工具 → 构建 npm」（配置里 `packNpmManually=true`，关系表把仓库根 `package.json` 映射到 `miniprogram/`）。本次实测 CLI 等价命令为 `wechatide -c <client> build_npm --project <repo>`，返回 `ok=true, warnings=[]`。
3. 打开 `pages/demo/index`。不带启动参数是总览：5 张单卡依次展示，末尾另有一组「补充 · 多位嘉宾横向滚动」。聚焦某一种情况时用页面查询参数 `case=case-01` … `case=case-05`；命中单卡后页面隐藏其余单卡和补充横排，只保留聚焦卡。
4. 本次取证使用官方 `wechatide-skill 0.3.16` CLI 驱动已登录的微信开发者工具 2.02.0：`simulator_open_page --project <repo> --page pages/demo/index --query 'case=case-0N'`，等页面完成渲染后 `simulator_screenshot --project <repo> --path <repo>/docs/screenshots/<name>.png --wait 2 --optimize false`。在 IDE 中也可添加编译模式（页面 `pages/demo/index`，启动参数 `case=...`）后手动截图，或用「预览/真机调试」在手机上打开同一页面。

### 拍摄环境（5 张主证据相同）

| 项 | 值 |
| --- | --- |
| 工具 | 微信开发者工具桌面客户端 `ProductVersion 2.02.0`（不是浏览器） |
| 运行位置 | 内置模拟器；未使用真机 |
| 基础库 / 微信版本 | `SDKVersion 3.18.2`；`version 8.0.5`；`brand=devtools`；`mode=default` |
| 设备 | `iPhone 12/13 (Pro)`，390×844，dpr=3，windowHeight=753，statusBarHeight=47 |
| 打开方式 | 仓库根目录为小程序项目；官方 CLI `simulator_open_page` 打开 `pages/demo/index?case=case-0N` 后由 `simulator_screenshot` 直接输出 PNG |
| 输出规格 | 435×939 PNG；5 张均未裁切、未重绘；字节数/时间/命令摘要见 `docs/checks/devtools-run.log` |
| 账号信息 | 会话有效；openid、昵称、头像等身份字段不写入仓库、日志或截图 |

## 五、5 种情况的真实截图

| 文件 | 状态 / 参数 | 画面 | 机器复核 |
| --- | --- | --- | --- |
| `docs/screenshots/l0-unverified.png` | L0 未认证，`case-03` | 陈书泊 / 嘉宾 / 青桥供应链；3 个能力标签 + logo；**没有等级徽章**；有引荐按钮 | 右栏暖色像素 0；运行时 cert=null |
| `docs/screenshots/l1-member.png` | L1 认证会员，`case-05` | 顾明溪 / 澄川科技；3 个能力标签；右侧橙色 outline 「L1」 | 右栏暖色 85 px；放大 OCR=L1(0.999)；运行时 cert=warning/outline/small |
| `docs/screenshots/l2-member.png` | L2 认证会员，`case-01` | 林知远 / 海岚资本；4 个能力标签；橙色 outline 「L2」 | 暖色 51 px；OCR=L2(0.997)；运行时 cert 同上 |
| `docs/screenshots/l3-member.png` | L3 认证会员，`case-04` | 许沐辰 / 北辰智库；5 个标签 + 「+2」；橙色 outline 「L3」 | 暖色 50 px；OCR=L3(0.996)；运行时 5 个 tag + more(default/light) + cert(warning/outline) |
| `docs/screenshots/non-member.png` | 非会员，`case-02` | 仅有「周砚舟 / 独立品牌顾问」；无角色标签、企业区、徽章、按钮 | 右栏暖色 0；视图模型 hasCompany=false 等；无任何 TDesign 子实例 |

五张图的原始 OCR（文本、置信度、坐标为辅助，不替代原图）在 `docs/checks/ocr-five-states.json`；像素统计与放大裁切见 `docs/checks/badge-pixels.json` 和 `docs/checks/badge-l1-member8.png` 等。`docs/screenshots/` 只放上述五张指定情况的真实截图。

## 六、组件 API（保持上一版语义）

### 属性 `guest`（Object）

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| display_name | string | 是 | 嘉宾显示名 |
| title | string | 否 | 头衔；为空则只显示显示名 |
| role | guest \| host \| onstage | 否 | 缺省 guest；未知值按 guest 处理 |
| company | object \| null | 否 | 会员企业；为空表示非会员嘉宾 |
| company.company_id | string | 是 | 企业主键，用于跳转参数 |
| company.short_name | string | 是 | 企业简称，卡片上展示 |
| company.logo | string | 否 | 企业标识图；缺省时用简称前两字兜底 |
| company.capability_tags | string[] | 否 | 能力标签，最多展示 5 个 |
| company.cert_level | string | 否 | 认证等级 L0/L1/L2/L3；未知等级不显示徽章 |

### slot `action`

引荐按钮由页面注入，组件只负责留位置；本次替换 TDesign 未改变 slot 名称或开关：

```html
<podcast-guest-card guest="{{guest}}">
  <view slot="action" class="refer">引荐给会员</view>
</podcast-guest-card>
```

`role=host` 时不渲染该 slot；`company` 为空的非会员卡片同样不渲染。

### 行为矩阵（`logic.ts` 判定不变）

| 输入 | 角色标签 | 企业区 | 能力标签 | 认证徽章 | action slot |
| --- | --- | --- | --- | --- | --- |
| company 有值，role=guest | 显示「嘉宾」 | 显示 | 最多 5 个，其余「+N」 | L1/L2/L3 显示，L0 不显示 | 渲染 |
| company 有值，role=onstage | 显示「台上嘉宾」 | 显示 | 同上 | 同上 | 渲染 |
| company 有值，role=host | 显示「主持人」 | 显示 | 同上 | 同上 | 不渲染 |
| company 为空 | 不显示 | 不显示 | 不显示 | 不显示 | 不渲染 |
| cert_level 未知（如 L9） | 同上 | 同上 | 同上 | 不显示 | 同上 |

联系方式：视图模型只按白名单取字段，输入里即使带了 phone / wechat / email 也不会进入模板；`logic.test.ts` 有脏数据能被检测器命中、视图模型 0 命中的反向用例。

## 七、TDesign 小程序组件的实际使用

`miniprogram/components/podcast-guest-card/index.json` 中 `component=true`，`usingComponents` 为：

```json
{
  "component": true,
  "usingComponents": {
    "t-tag": "tdesign-miniprogram/tag/tag",
    "t-image": "tdesign-miniprogram/image/image"
  }
}
```

| 元素 | 模板实际写法 | TDesign 属性 / 类 | 兜底与保留语义 |
| --- | --- | --- | --- |
| 企业 logo | `<t-image id="company-logo" wx:if="{{vm.showLogoImage}}" ... />` | `src=vm.logoUrl`、`width/height=88rpx`、`mode=aspectFill`、`shape=round`、`t-class=guest-card__logo-img` | 无 logo URL 时仍显示简称前两字的原生文字块 |
| 能力标签 | `<t-tag wx:for="{{vm.capabilityTags}}" ...>` | `size=small`、`theme=primary`、`variant=light`、`t-class=guest-card__tag` | 最多 5 个；间距由组件 t-class 控制 |
| 折叠计数「+N」 | 第二个 `<t-tag wx:if="{{vm.capabilityOverflowLabel}}">` | `size=small`、`theme=default`、`variant=light`、`t-class=guest-card__tag guest-card__tag--more` | 仅溢出的 case-04 显示「+2」 |
| 认证等级徽章 | `<view aria-label="认证等级 ..."><t-tag ...>` | `size=small`、`theme=warning`、`variant=outline`、`t-class=guest-card__cert` | 外层仅承载无障碍全称；L0/未知等级整个容器不渲染 |

角色小标签、右箭头「›」保留原生 text；`action` slot 内的引荐按钮由页面提供，组件不替页面决定按钮样式。完整映射见 `docs/design/tdesign-mapping.md`。

## 八、路由与对接点

企业能力卡页路径只写在 `miniprogram/config/routes.ts`：

```
export const ROUTES = { companyCard: '/pages/company-card/index' } as const;
export function companyCardUrl(companyId: string): string   // 空 ID 返回空串，调用方不跳转
```

组件点击企业区时调用 `wx.navigateTo({ url: companyCardUrl(vm.companyId) })`，组件内不写死路径。真实模拟器点击 case-01 的运行时捕获为 `/pages/company-card/index?company_id=c-8801`，落点页标题「企业能力卡」，详见运行日志。

对接点（后续接入真实接口时只改这三处）：

| 依赖工单 | 当前实现 | 接入方式 |
| --- | --- | --- |
| S3-MINI 会员小程序 v1 | `mock/guests.ts` 的 `singleCardCases`、`stripGuests` | 节目页把真实嘉宾数组按同一结构传入 `guest`；字段名不变即可 |
| S2-CRM 会员企业对象 | `mock/guests.ts` 的 `findCompanyById` 内存回查 | 换成 CRM 企业查询接口；`company` 字段与本单入参一致 |
| 企业能力卡页 | `pages/company-card/index` 落点页 | 换成 CRM 正式能力卡页，只需同步 `config/routes.ts` 的 `companyCard` |

## 九、mock 数据

`miniprogram/mock/guests.ts` 全部为虚构数据；5 张单卡对应 5 个聚焦状态，横排是独立补充：

| 用例 | 嘉宾 | 企业 | 认证 | 验证点 |
| --- | --- | --- | --- | --- |
| case-01（单卡 L2） | 林知远 | 海岚资本（4 标签） | L2 | 完整信息：logo、简称、标签、徽章、引荐按钮 |
| case-02（单卡非会员） | 周砚舟 | 无 | 无 | 只有显示名与头衔；无角色标签/企业区/按钮 |
| case-03（单卡 L0） | 陈书泊 | 青桥供应链（3 标签） | L0 | 企业区完整，不显示徽章 |
| case-04（单卡 L3） | 许沐辰 | 北辰智库（7 标签） | L3 | 标签折叠为 5 个 + 「+2」，右侧 L3 outline |
| case-05（单卡 L1） | 顾明溪 | 澄川科技（3 标签） | L1 | 新增的 L1 单卡态：logo、3 标签、L1 徽章、按钮 |
| 补充横排 `stripGuests` | 沈未央(host) / 林知远 / 罗景行(onstage) / 陈书泊 | 各自企业 | L1 / L2 / L1 / L0 | 原生 scroll-view 横排；主持人无 action slot；条目标题写明「补充」以区别单卡 case-05 |

企业 logo 为 `scripts/make-logos.mjs` 生成的 96×96 PNG（品牌底色 + 两道白色斜条）；本次新增澄川紫 `chengchuan.png`。

## 十、证据文件

| 文件 | 内容 | 来源 / 命令 |
| --- | --- | --- |
| `docs/checks/devtools-run.log` | 脱敏工具版本、环境、构建 npm、五态截图回执、运行时探针、点击/滚动结果 | 微信开发者工具真实运行摘要 |
| `docs/checks/runtime-five-states.json` | 五态 TDesign 子组件 `is/data` 与视图模型脱敏探针 | `automation_evaluate` 真实运行读取 |
| `docs/checks/runtime-host-no-slot.png` | 主持人卡片（无引荐按钮）的运行期补充证据 | 模拟器真实截图 |
| `docs/checks/runtime-strip-overview.png` / `runtime-strip-after-swipe.png` | 横排初始与触摸横滑后的前后对照 | 模拟器真实截图 |
| `docs/checks/runtime-toast-l1.png` | 点击真实引荐按钮后的 toast | 模拟器真实截图 |
| `docs/checks/ocr-five-states.json` / `badge-pixels.json` / `badge-*-member8.png` | 五张主截图的 OCR、右栏暖色统计与放大裁切 | OCR/像素辅助复核，不替代原图 |
| `docs/checks/test.log` | 整轮 44 条逐条结果 + 分文件计数 | `npm run test:log` |
| `docs/checks/ac-states.log` | AC1–AC14 与 R1-TD 项的期望/实测/证据路径 | `npm run evidence` |
| `docs/checks/hygiene.log` | 7 条卫生规则命中数 | `npm run hygiene` |

## 十一、已知边界

- 真实运行与截图取自 Windows 微信开发者工具 2.02.0 内置模拟器（基础库 3.18.2，mode=default），未上真机；其他开发者工具版本、其他基础库或真机上的像素和系统导航栏高度可能不同。
- TDesign 版本锁定 1.18.1；跨大版本升级需重跑 `npm run test:log`、构建 npm，并用开发者工具重新编译和截图复核。仓库首页所用 `miniprogram_npm` 是官方包经开发者工具构建的产物，不是手写替代组件。
- Node 测试覆盖视图模型、路由、mock、源码结构/TDesign 用法及运行探针一致性；未额外执行 `tsc --noEmit`，TypeScript 由开发者工具编译插件真实编译通过。
- 认证等级枚举以会员数据模块为准，本单只实现 L0–L3 四档与未知等级降级（不显示徽章）。
- 多嘉宾横排由 `podcast-guest-strip` 容器负责，容器不转发 `action` slot；需要逐卡引荐按钮时，页面直接用 `scroll-view` 包 `podcast-guest-card` 并逐卡注入，单卡 slot 行为一致。
