# 线索详情页 · 阶段进度条 / 跟进时间线 / 写跟进抽屉

会员空间平台业务员工作台的线索详情页（订单 #2373）。React 18 + TypeScript + TDesign React，
Vitest + Testing Library 组件测试，Playwright 真实渲染截图。数据全部虚构。

## 运行

```bash
npm install        # 或使用依赖共享池链接后的 node_modules
npm run dev        # 本地预览，默认端口 5191
```

## 标准复现（五步，全程离线、不需要浏览器）

```bash
npm install            # 安装依赖
npm test               # vitest run：9 个文件 31 个用例
npx tsc --noEmit       # 类型检查，无输出即通过
npm run build          # tsc --noEmit && vite build
npm run verify:shots   # 证据完整性：字节数 + SHA-256，打印 16/16 evidence files verified
```

第 5 步只读文件、只算哈希，不联网、不启浏览器、不依赖任何第三方包，用来确认
`docs/screens/` 与 `evidence/` 下的 8 张截图与提交时逐字节一致。任一条不符会打印
`MISSING` / `BYTES` / `SHA256` 差异并以 1 退出。

## 证据完整性

- `docs/screens/*.png`（8 张）与 `evidence/*.png`（8 张）是**随仓库提交的证据产物**，不是构建时生成物。
- 清单 `docs/checks/shots-manifest.json` 由脚本现场计算 16 条记录的 `{file, bytes, sha256}` 写入，未手写。
- 校验命令：`npm run verify:shots`（实现见 `scripts/verify-shots.mjs`，仅用 node:fs / node:crypto / node:path）。
- 重出截图：`scripts/capture-shots.mjs` 用 Playwright 加载 `dist/` 真实渲染（默认写 `docs/screens` 与 `evidence`，可用 `--out` 指定目录、`--dist` 指定产物目录）。该脚本**需要 playwright-core + 本机 Chromium，不在 package.json 的 dependencies / devDependencies 里，不属于标准复现链，不参与任何 AC 判定**。

演示入口用查询参数切换状态：

| 参数 | 作用 |
| --- | --- |
| `?lead=L-2026-0112` | 切到公海线索（脱敏 + 领取） |
| `?lead=L-2026-0099` | 切到已超时 5 小时的线索（页头红色「已超时 5 小时」） |
| `?tab=visits|quotes|owner-log` | 切到参观记录 / 报价与合同 / 归属日志 |
| `?drawer=1` | 打开写跟进抽屉 |
| `?stage=4` | 首帧触发第 4 阶段的 stage-check 弹层 |

## 目录

```
src/pages/sales/leads/detail/index.tsx   页面容器：顶部信息、阶段条、四个 Tab、抽屉
src/components/StageBar.tsx              6 阶段横向进度条 + 缺失前置条件浮层
src/components/Timeline.tsx              跟进时间线（倒序、类型图标、图片缩略、作废置灰）
src/components/FollowDrawer.tsx          写跟进抽屉（类型/发生时间/内容/结果/下次时间/图片）
src/components/LeadHeader.tsx            企业名、负责人、报备时间、距回收天数、当前阶段停留
src/components/PublicPoolView.tsx        公海视图（脱敏信息 + 领取）
src/components/tabs/                     参观记录 / 报价与合同 / 归属日志
src/utils/mask.ts                        手机号脱敏（服务端取数边界调用）
src/utils/text.ts                        字数统计与 10 字有效跟进判定
src/utils/leadTime.ts                    发生时间 48 小时下界（server_time 口径）
src/utils/image-guard.ts                 图片类型校验（文件头 magic bytes，拒 SVG/GIF/HTML）
src/mocks/leads.ts                       3 条线索（含原始号码，仅服务端记录）
src/mocks/stages.ts                      6 阶段定义 + 缺失前置条件规则
src/mocks/follows.ts                     14 条跟进（含 8 张图、2 条作废）
src/mocks/leadDetail.ts                  取数入口 fetchLeadDetail（返回前脱敏）
src/__tests__/                           AC1-AC7 组件测试 + 脱敏严格校验 + 安全回归
scripts/verify-shots.mjs                 证据完整性校验（离线，字节数 + SHA-256）
scripts/capture-shots.mjs                        截图重出脚本（可选，需 Playwright + Chromium）
docs/checks/ac-evidence.log              AC 机器可读证据日志
docs/checks/shots-manifest.json          16 条证据文件的字节数与 SHA-256 清单
docs/test-log.txt                        vitest 原始输出
docs/screens/                            8 张真实渲染截图
evidence/                                同 8 张截图（交付证据目录）
```

## 关键口径

- 内容按 `trim` 后字符数判定，**严格小于 10** 才提示「不计入有效跟进，不会重置回收计时」，提示不阻止保存。
- 发生时间下界 = `server_time - 48h`，**严格早于**才禁用；48 小时整可选。日期用 `disableDate` 整日禁、当天用 `disableTime` 按时分秒禁，`onChange` 再兜底校验一次。
- 未到达阶段点击调用 `GET /api/sales/leads/{id}/stage-check?target_seq=N`，返回缺失前置条件并在浮层列出。
- 页头超时标记：`serverTime > nextFollowDeadline` 时渲染红色徽标「已超时 N 小时」（`floor` 取整小时，不足 1 小时为「已超时 1 小时内」），时间口径只用 `lead.serverTime`，不读本机时钟。
- 公海线索的号码在服务端取数函数 `fetchLeadDetail` 里脱敏后才返回，类型 `ClientLeadDetail` 无 `phoneRaw` 字段，网络响应与 React DevTools 里只有 `****5678`，页面上只有「领取」。
- 下次跟进时间默认 `server_time + 24h`，不得早于 `server_time`（相等允许）：选择器整日/时分秒置灰，`onChange` 与提交时各兜底一次。
- 图片最多 9 张：选中超过 9 张只保留前 9 张并提示「最多上传 9 张图片，已选 9 张」，已选列表逐张可删。
- 上传只认文件头：PNG（89 50 4E 47）、JPEG（FF D8 FF）、WebP（RIFF....WEBP）放行，SVG/GIF/HTML 一律拒绝并提示「只支持 PNG/JPEG/WebP 图片」；通过后才生成预览地址，删除或卸载时释放。
- 跟进内容以文本节点渲染（`white-space: pre-wrap` 保留换行），全仓不存在直接注入 HTML 的写法；注入 HTML 只会原样显示为文字。

## 截图

`docs/screens/` 下 8 张：tab-timeline、tab-visits、tab-quotes、tab-owner-log、follow-drawer、stage-check、public-pool、overdue-badge。
截图由 Playwright 加载 `vite build` 产物真实渲染，viewport 1280x900，deviceScaleFactor 2。