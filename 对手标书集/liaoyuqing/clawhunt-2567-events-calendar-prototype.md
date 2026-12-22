# 会员空间 · 官网活动日历原型（/events）

纯静态、可点击的官网活动日历页，用于 Stage i 蓝图评审。桌面端为月视图 / 列表视图，移动端把月视图换成周视图并支持横滑；活动详情为弹层，报名统一跳转微信小程序，官网不做直接报名。

- 页面路径：`/events` → `events/index.html`；`/apply` → `apply/index.html`
- 技术栈：原生 HTML + CSS + JavaScript，无构建步骤、无第三方库、无 CDN、无任何外网请求
- 数据：`events/data/events.json`，2 个月共 20 场虚构活动
- 所有图片均为本地生成或本地截图，仓库内自带

## 目录结构

```text
index.html                  原型入口，链接到日历与入会申请
events/
  index.html                活动日历页（/events）
  styles.css                全部样式，桌面与移动两套断点
  app.js                    视图渲染、筛选、弹层、状态与键盘交互
  data/events.json          20 场虚构活动
  data/events.inline.js     由 events.json 生成的同内容副本，供 file:// 直接打开时使用
  assets/cover-01..06.png   场次封面（本地生成）
  assets/qr-miniapp.png     小程序码示意图（本地生成，非真实码，不跳转）
apply/index.html            入会申请页（/apply），静态表单不提交数据
docs/
  interaction-notes.md      交互说明
  screenshots/              验收截图（14 张真 PNG，四类弹层与四种状态各一帧）
  video/ac1-day-expand.webm AC1 展开当日列表的屏幕录制
  checks/                   真实命令输出日志（图片校验、数据校验、状态断言）
tools/                      资源生成与自检脚本（零依赖）
```

## 运行方式

方式一：直接双击 `events/index.html` 或 `index.html`。数据走 `events.inline.js` 副本，浏览器不会去读本地 JSON 文件。

方式二：用任意静态文件服务器托管仓库根目录，让 `/events` 指向 `events/`、`/apply` 指向 `apply/`；此时页面通过 `fetch` 读取 `events/data/events.json`，与线上接口行为一致。

两种方式下页面都没有外部请求：字体用系统字体，图片全部在 `events/assets/`，小程序码是本地生成的示意图。

## 数据与接口桩

- 活动字段：`id`、`title`、`type`（public / member / closed / live）、`tags`、`date`、`start`、`end`、`venue`、`intro`、`guests`、`quota`、`cover`。
- 覆盖月份：2026-12（12 场）与 2027-01（8 场），合计 20 场；2026-12-12 一天 4 场，用于验证「+N」。
- 正式接入时把 `fetch` 换成 `GET /api/v1/public/events?month=YYYY-MM`，返回结构保持 `{ events: [...] }` 即可，其余渲染逻辑不用改。
- `events.inline.js` 由 `tools/embed-data.mjs` 从 JSON 生成，`tools/check-data.mjs` 校验两份内容一致。

## 交互要点

- 月视图：每格最多 2 个活动标题，超出显示「+N」，点击格子或 +N 打开当日全部活动列表。
- 列表视图：按日期分组，组头显示日期、星期与场次数。
- 筛选：活动类型单选（全部 / 公开活动 / 会员专享 / 闭门会 / 线上直播），主题标签多选，两个维度可叠加。
- 月份切换：左右箭头、键盘 ← →（桌面）、「回到今天」。
- 移动端：月视图换成周视图，横向滑动切换周，周内点选日期查看当日列表。
- 详情弹层：封面、标题、时间、地点简称、类型、简介、嘉宾、名额状态。
- 报名规则：公开活动与线上直播显示「微信扫码报名」（桌面为二维码，移动为「打开小程序报名」按钮）；会员专享与闭门会显示「仅限会员」并链接到 `/apply`；已结束活动显示「查看回顾」。

## 状态与调试参数

页面支持用查询参数复现验收状态，便于逐帧核对：

| 参数 | 作用 | 示例 |
| --- | --- | --- |
| `month` | 指定初始月份 | `month=2026-11` |
| `view` | `month` 或 `list` | `view=list` |
| `type` | 活动类型筛选 | `type=closed` |
| `tags` | 主题标签，逗号分隔 | `tags=品牌增长` |
| `state` | `loading` 停留在加载态，`error` 首次加载失败 | `state=error` |
| `event` | 打开指定活动弹层 | `event=ev-1212-a` |
| `day` | 打开指定日期的当日列表 | `day=2026-12-12` |
| `today` / `now` | 固定日历锚点，用于截图复现 | `today=2026-12-06` |
| `still` | 关闭动画与过渡 | `still=1` |

## 验证命令与预期输出

```text
node tools/check-data.mjs     期望 failures=0，输出 events=20 months=2 types=4 tags=5
node tools/verify-png.mjs     期望 images=21 failures=0，逐行输出 PNG 魔数与尺寸
node tools/embed-data.mjs     重新生成 events.inline.js
node tools/gen-assets.mjs     重新生成封面与小程序码示意图
```

`docs/checks/` 内是上述命令的真实输出，以及截图脚本对页面状态的断言（`ac-states.log`、`capture.log`）。

截图清单（桌面 1440×1180，移动 390×844）：`desktop-month`、`desktop-day-expanded`、`desktop-list`、`desktop-modal-public`、`desktop-modal-member`、`desktop-modal-closed`、`desktop-modal-live`、`desktop-modal-ended`、`state-loading`、`state-empty`、`state-filter-empty`、`state-error`、`mobile-week`、`mobile-modal-public`。

## 已知边界

- 这是可点击原型，没有后端：活动来自本地 JSON，报错与加载态由查询参数驱动，重试会重新拉取同一份数据。
- 小程序码是本地生成的示意码，图案不可扫描，也不唤起小程序；移动端「打开小程序报名」按钮不跳转。
- 入会申请表不提交数据，提交按钮只在页面上给出提示文案。
- 封面图是本地生成的渐变色块，没有使用任何外部图片素材。
