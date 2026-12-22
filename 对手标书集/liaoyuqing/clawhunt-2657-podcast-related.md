# 会员空间平台 · 节目相关推荐区块

节目详情页底部的相关推荐组件：读取节目详情接口的 `related_items`（最多 6 条），渲染活动、课程、公开商机三类卡片，并承担曝光与点击埋点、按类型跳转、已下线内容兜底提示。

## 目录结构

```
miniprogram/
  components/podcast-related/   组件本体（index.wxml / index.wxss / index.ts / index.json）
  domain/related-items.ts       数据归一化、卡片视图模型、埋点载荷构造
  domain/related-controller.ts  模块级曝光去重、点击分发、跳转与下线提示
  domain/tracking-port.ts       埋点上报适配器接口（TrackingProvider）
  config/routes.ts              item_type 到页面路由的映射
  services/episode-api.ts       节目详情接口（仓库内为 mock 实现）
  services/tracking.ts          收听埋点上报通道（仓库内为内存 mock，实现 TrackingProvider）
  mock/episodes.ts              演示数据：三类型、空数组、已下线
  pages/                        节目详情页与活动 / 课程 / 商机落地页
tests/                          单元测试 4 个文件 30 例
docs/checks/                    截图与实测日志
scripts/                        截图取证与交付物自检脚本
```

## 数据契约

```json
{
  "episode_id": "ep-mixed",
  "title": "会员企业如何把一次对谈变成长期连接",
  "published_at": "2026-12-07T02:00:00Z",
  "related_items": [
    { "item_id": "act-2001", "item_type": "activity", "title": "会员企业智能制造专场对接会",
      "start_at": "2026-12-18T11:30:00Z", "mode": "offline", "signup_status_text": "报名中" },
    { "item_id": "crs-3001", "item_type": "course", "title": "AI 产品经理实战课（第 3 期）", "lesson_count": 12 },
    { "item_id": "opp-4001", "item_type": "opportunity", "title": "华东区域渠道合作商机",
      "industry_tags": ["智能制造", "企业服务"] }
  ]
}
```

- 缺 `item_id`、缺 `title`、`item_type` 不属于三类、`item_id` 重复的条目一律丢弃；最多保留 6 条。
- `offline: true` 表示内容已下线：卡片照常展示，点击只提示不跳转。

## 三类卡片

| 卡片 | 展示字段 |
| --- | --- |
| 活动 | 标题、开始时间（`YYYY-MM-DD HH:mm`）、线上 / 线下、报名状态文字 |
| 课程 | 标题、`N 课时` |
| 公开商机 | `公开商机` 标识、标题、行业标签 |

`related_items` 为空或全部非法时，区块整体不渲染（`wx:if` 为 false），页面不保留空白块。

## 曝光与点击

- 曝光：`wx.createIntersectionObserver` 以 0.1 阈值观察区块，只放行首次可见；滚出再滚回不重复上报。去重表放在模块级 Set，键为 `${episode_id}:${item_type}:${item_id}`，组件销毁重建、同页多实例、页面来回切换都共享同一张表，重建后仍不重复。载荷为 `{ episode_id, item_type: "related_block", item_id: <episode_id>, source: "podcast_episode", item_ids, item_count }`。
- 点击：先上报 `{ episode_id, item_type, item_id, source: "podcast_episode" }` 四个字段，再按 `item_type` 跳转；已下线项提示「内容已下线」并停留原页。
- 上报统一走 `services/tracking.ts` 的收听埋点通道（`/api/v1/mini/podcast/listening-events`），仓库内提供内存 mock，回执与内存日志可直接断言。上报边界由 `domain/tracking-port.ts` 的 `TrackingProvider` 接口定义，接入真实接口只需实现该接口并调用 `configureTracking(provider)`，控制器与组件不需要改动；事件不做本地持久化。

## 路由映射

| item_type | 目标页面 |
| --- | --- |
| activity | `/pages/activity/detail/index` |
| course | `/pages/course/detail/index` |
| opportunity | `/pages/opportunity/detail/index` |

跳转附带 `?id=<item_id>&from=podcast_episode`，落地页据此展示对应条目。

## 本地验证

```bash
npm install
npm run typecheck   # tsc --noEmit
npm test            # vitest run --reporter=verbose
npm run evidence    # 校验截图与日志是否齐全
npm run capture     # 用微信开发者工具重新采集截图（需工具已启动并登录）
```

实测结果：

- `npm run typecheck` 退出码 0，无诊断信息，见 `docs/checks/typecheck.log`。
- `npm test`：Test Files 4 passed，Tests 30 passed，见 `docs/checks/test.log`。
- `npm run capture`：三类卡片、空数组、同屏、已下线提示的页面状态与截图见 `docs/checks/ac-states.log` 与 `docs/checks/capture.log`。

## 截图

| 场景 | 文件 |
| --- | --- |
| 活动卡 | `docs/checks/ac1-activity.png` |
| 课程卡 | `docs/checks/ac1-course.png` |
| 公开商机卡 | `docs/checks/ac1-opportunity.png` |
| 空数组不渲染 | `docs/checks/ac1-empty.png` |
| 三类同屏 | `docs/checks/ac1-mixed.png` |
| 已下线提示 | `docs/checks/ac3-offline-toast.png` |

## 演示场景

`ep-mixed`、`ep-activity`、`ep-course`、`ep-opportunity`、`ep-empty`、`ep-offline`，可在开发者工具编译模式或页面 query 中切换。

## 已知边界

- 节目详情与埋点均为仓库内 mock，接入生产时替换 `services/episode-api.ts` 与 `services/tracking.ts` 的实现即可，组件与控制器不需要改动。
- 曝光去重为模块级（应用运行期内有效），键为 `${episode_id}:${item_type}:${item_id}`；同一 episode 的区块整个应用生命周期只上报一次，进程重启后才会重新计。
- 埋点上报为内存 mock，是工单未提供后端接口时的交付形态；mock 只把事件留在内存，进程退出即丢失，不做本地持久化。
- `miniprogram/miniprogram_npm/` 是开发者工具构建 npm 的产物，不纳入版本库。
