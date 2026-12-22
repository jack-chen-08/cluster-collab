# ops-preview · 渠道文案仿真预览组件

只读的渠道文案预览组件，供运营的「渠道文案面板」与「复核队列详情页」复用。四个组件把渠道 Schema 的 JSON 渲染成移动端外观：公众号文章、小红书笔记、社群消息、订阅消息卡片，全部在 **375px** 手机框内渲染，并叠加未发布标识。

- 技术栈：React 18 + TypeScript + TDesign（工作台前端约定）
- 共享包：`packages/ops-preview`（`@ops/preview`）
- 数据来源：只用虚构的演示内容（会员空间、开放日、议题桌这类虚构场景），不含任何真实企业或个人信息

## 目录结构

```
packages/ops-preview/          共享包 @ops/preview
  src/components/              WechatArticlePreview / XhsNotePreview /
                               CommunityMessagePreview / SubscribeMessagePreview
                               PhoneFrame / DraftWatermark / PreviewStamp / LinkStub / ChannelPreview
  src/schemas/channels.ts      四个渠道的 zod Schema 与类型
  src/fixtures/samples.ts      虚构演示数据（正常 / 超长 / 空字段三套）
  src/stories/*.stories.tsx    Storybook 故事（每个组件 3 个）
  src/__tests__/               快照测试、渲染与水印测试、三档切换测试
src/demo/                      截图用的最小宿主页面
scripts/                       截图、静态服务、取证与 AC 台账脚本
docs/checks/                   机器可读的检验日志与 AC 台账
evidence/screenshots/          17 张页面截图
```

## 依赖与安装

Node.js 20 及以上、npm 10 及以上（本项目在 Node 26 / npm 11 下实测）。

```bash
npm install
```

预期输出：安装过程结束于 `added N packages`，无 `ERR!` 行。

## 运行

```bash
npm run dev                 # 截图宿主页面，默认 4312 端口
npm run build:storybook     # 产出 storybook-static/
npm run serve:storybook     # 本地预览 Storybook 静态产物，默认 4310 端口
```

`npm run dev` 后用查询串切换用例：`?component=wechat&case=readable`，`component` 取 `wechat | xhs | community | subscribe`，`case` 取 `readable | long | empty`。

## 测试与构建

四条命令，实测全部 `EXIT=0`（原始输出见 `docs/checks/` 下同名日志）：

| 命令 | 结果 | 原始日志 |
| --- | --- | --- |
| `npm run lint` | EXIT=0，无告警 | `docs/checks/eslint.log` |
| `npm test`（`vitest run`） | EXIT=0，3 个测试文件、27 个用例全通过，8 个快照全匹配 | `docs/checks/vitest.log` |
| `npm run typecheck` | EXIT=0 | `docs/checks/typecheck.log` |
| `npm run build` | EXIT=0，产出 `dist/` 与 `packages/ops-preview/dist/` | `docs/checks/build-vite.log`、`docs/checks/build-package.log` |

一次跑完全部取证（lint、typecheck、两个 build、Storybook 构建、单测、截图、AC 台账）：

```bash
node scripts/verify.mjs          # EXIT=0，汇总写入 docs/checks/verify-summary.log
node scripts/screenshots.mjs     # 重新截 17 张图并重算 375px 溢出实测值
node scripts/check-ac.mjs        # 生成 docs/checks/ac-states.log，134 行断言
```

测试覆盖要点：

- **快照**：四个组件各两条，一条是「可读长文本」，一条是「空字符串 / 空数组」，快照文件在 `packages/ops-preview/src/__tests__/__snapshots__/` 下入库。
- **水印**：四个组件都断言页脚时间戳条可见且文案为「草稿预览，未发布」，同时断言水印层 9 个平铺文字块存在且文案一致（全仓只有这一个水印文案）。
- **不可点击**：`{{signup_link}}` 断言 `tagName === "SPAN"`、`aria-disabled="true"`、`tabindex="-1"`、`closest("a") === null`、点击后 `window.location.href` 不变；另有一条**反向对照**把同样的断言套在真 `<a href>` 上，必须抛错才算通过。
- **三档切换**：社群消息的短 / 中 / 长切换、受控回调、长档滚动样式。

## 复核队列页面如何引入

先装依赖（工作台内作为 workspace 包引用即可），再按下方的 `channel` 字段分发：

```tsx
import {
  ChannelPreview,
  safeParseChannelCopy,
} from "@ops/preview";
import "@ops/preview/dist/styles.css";

/**
 * 复核队列详情页的一个只读预览区块。
 * payload 是后端返回的渠道文案 JSON，必须先过 zod 校验再渲染。
 */
export function ReviewQueuePreview({ payload }: { payload: unknown }) {
  const parsed = safeParseChannelCopy(payload);
  if (!parsed.success) {
    return <p className="preview-error">该条文案的渠道字段不合法，无法预览。</p>;
  }
  return <ChannelPreview data={parsed.data} previewedAt="2026-12-09 15:00" />;
}
```

引入约定：

1. 输入必须是已经通过 `channelCopySchema` 校验的渠道 JSON；组件内部不 catch 未知字段，渲染前请自己校验。
2. 组件**不做任何数据请求**，纯函数式渲染；取数、鉴权、埋点都留在宿主页面。
3. 手机框与水印由组件内部强制包裹，宿主无法关闭；需要对外发送截图时请另走预览接口，不要绕过水印。
4. `previewedAt` 不传时使用固定默认值，保证快照与视觉回归稳定。
5. 只读：四个组件都不修改传入对象，也没有写回接口。

## 对接点（尚未接后端时用 mock）

| 对接点 | 现状 | 说明 |
| --- | --- | --- |
| 渠道文案 JSON 的来源 | mock | 用 `src/fixtures/samples.ts` 的虚构数据；接口就绪后把响应体交给 `safeParseChannelCopy` |
| 报名链接变量 `{{signup_link}}` | 示意 | 真实链接由后端在发布时替换，预览阶段一律渲染为灰色、不可点击的按钮样式 |
| 复核队列详情页 | 未接入 | 页面本体属其他工单，本包只提供 `ChannelPreview` 入口与样式 |

## 证据目录

- `docs/checks/ac-states.log`：AC 台账（AC / 状态项 / 期望值 / 实测值 / 证据文件 / 状态），134 条断言 + 末行 SUMMARY
- `docs/checks/screenshot-measurements.json`：每张截图的 375px 实测数据（`scrollWidth`、`clientWidth`、链接按钮属性）
- `docs/checks/vitest.log`、`vitest-report.json`：单测原始输出与 JSON 报告
- `docs/checks/verify-summary.log`：九步取证的退出码与耗时
- `evidence/screenshots/`：17 张截图 + `inventory.json`（文件名与字节数）

## 已知边界

- 深色模式走 `prefers-color-scheme`，水印与时间戳同步换色；截图取证在浅色模式下完成。
- 社群消息长档超过约 6 行时气泡内滚动，滚动条样式随系统，不做自定义。
- Storybook 仅本地运行，未部署；`npm run build:storybook` 产物为静态站点。
