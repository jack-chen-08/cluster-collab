# enterprise-card · 微信小程序企业卡片组件

工单 **2086【S3-MINI-005】企业卡片组件 enterprise-card（不展示联系方式）** 的交付工程。
微信原生小程序自定义组件（TypeScript），演示页 + 单元测试 + 真机模拟器截图。
所有数据均为虚构，仓库不含任何真实个人信息或企业信息。

## 目录结构

```
miniprogram/
  components/enterprise-card/
    index.ts       组件逻辑（properties / observers / onCardTap）
    index.wxml     组件模板
    index.wxss     组件样式（normal / compact 两套尺寸）
    index.json     组件声明
    logic.ts       纯函数：白名单 viewModel、id 哈希配色、标签截断
  pages/demo/      演示页（4 条虚构企业，size 通过 query 切换）
  app.json / app.ts / app.wxss
tests/
  logic.test.ts      纯函数单测
  component.test.ts  组件渲染单测（miniprogram-simulate）
docs/
  screenshots/       normal.png / compact.png 模拟器实拍
  checks/shots.log   截图字节数与复现说明
  checks/ac-states.log  AC 逐条状态-期望-实测对照
```

## 组件属性（props）

| 属性 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `enterprise` | Object | `{}` | 企业数据，见下表字段。**只读取白名单字段**，phone/email 等一律忽略。 |
| `size` | `'normal' | 'compact'` | `'normal'` | 尺寸。compact 用于地图底部弹层与首页推荐位。 |
| `clickable` | Boolean | `false` | 可选，默认 **false**（遵循小程序 Boolean 属性默认值）；仅当显式传入 true 时才触发 `tap` 并携带 `detail.id`，事件显式声明 `{ bubbles: true, composed: false }`。 |

`enterprise` 允许字段：`id`、`name`、`short_name`、`logo_url`、`industry_tags`、`street_name`、`member_level`、`resource_count`、`verified`。
上游即使误传 `phone` / `mobile` / `email` / `wechat` / `contact`，组件也不会读取或渲染（见 `logic.ts` 的 `buildViewModel` 白名单拷贝）。

## 事件

- `tap`：仅当 `clickable === true` 时点击卡片触发（未传或为 false 一律不触发），`event.detail = { id }`。触发时显式声明事件参数 `{ bubbles: true, composed: false }`：可冒泡但不可跨组件边界穿透。

## 展示规则

- Logo 缺失：用企业简称首字生成色块头像，底色由 `id` 哈希固定（6 色板 `AVATAR_PALETTE`，同 id 同色）。
- 企业简称超出 1 行省略（wxss `text-overflow: ellipsis`）。
- 行业标签最多显示 3 个，超出显示 `+N`。
- 显示所在街道、会员等级角标、已认证标记与「在架资源 N 条」。
- 图片 `mode=aspectFill`、`lazy-load`。

## 运行与测试

```bash
npm install            # 安装 devDependencies（jest / miniprogram-simulate / typescript）
npm test               # jest --runInBand，运行全部单元测试
npm run typecheck      # tsc --noEmit，类型检查
```

单元测试用 `miniprogram-simulate` 在 jsdom 下渲染真实 WXML，共 25 条，覆盖色块头像、标签 +N、
clickable 三种取值（true 触发 / false 不触发 / 未传按默认 false 不触发）、size 类名、同 id 同色、
以及 phone/email 永不出现在文本与属性中。

## 截图复现

用微信开发者工具打开本仓库根目录（`project.config.json` 已指向 `miniprogram/`），
在模拟器打开 `pages/demo/index?size=normal` 与 `?size=compact` 分别截图即可；
`docs/checks/shots.log` 记录了两张截图的实际字节数。

## 依赖对接点

本单依赖 S1-PROTO（可点击原型），当前用演示页的本地虚构数据代替；接入真实数据时只需把
`pages/demo/data.ts` 换成上游接口返回的企业列表，组件 props 契约不变。

