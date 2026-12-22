# clawhunt-2759-podcast-distribution-ui

工单 2759（S6-POD-035）· 会员空间平台 · 工作台「外部平台分发矩阵」页：分发状态、链接回填与导出包。

页面路由：`/podcast/distribution`（应用启动后自动归一化到该路径）。

## 1. 交付概览

| 项目 | 内容 |
| --- | --- |
| 页面入口 | `src/pages/PodcastDistributionPage.tsx` |
| 技术栈 | React 18 + TypeScript 5（strict）+ Vite 6 + TDesign React 1.19 |
| 数据来源 | 本地 mock 接口 `src/api/mockApi.ts`，10 期虚构节目、40 个分发单元、6 种状态 |
| 测试 | Vitest 3 + Testing Library + jsdom，9 个测试文件 |
| 证据 | `docs/evidence/` 截图、`docs/checks/` 机器可读日志、`docs/*.log` 实跑输出 |
| 依赖的其它工单 | 仅 S2-IAM（登录与组织上下文），见第 4 节 |

## 2. 运行、构建与测试

环境要求：Node.js 20 或更高版本、npm 10 或更高版本（开发与取证使用 Node 26 与 npm 11 完成）。

```bash
npm install          # 安装依赖
npm run dev          # 本地开发服务，固定端口 5273
npm run typecheck    # TypeScript 类型检查，无输出即通过
npm run build        # 生产构建，产物在 dist/
npm run preview      # 预览已构建产物，固定端口 5273
npm run test         # 全量单元测试（Vitest，jsdom 环境）
npm run screenshots  # 用无头浏览器截图（需先启动预览服务，见下）
npm run verify       # 证据自检：日志、截图、对照表、卫生扫描
```

截图脚本读取两个环境变量：`PREVIEW_ORIGIN`（已启动的预览服务地址，含协议、主机名与端口 5273）与可选的 `EDGE_PATH`（浏览器可执行文件位置）。地址只存在于执行者的环境变量里，仓库不保存该值，脚本只把截图与同屏同值文本写入 `docs/`。

```bash
npm run preview      # 终端一：启动预览服务
npm run screenshots  # 终端二：PREVIEW_ORIGIN 已在环境中给出，脚本据此取图
npm run verify
```

页面与接口都用相对路径，换主机与端口不需要改代码。

## 3. 页面功能

1. **分发矩阵**：行为节目（节目标题、发布时间、节目状态标签、嘉宾与时长），列为小宇宙、喜马拉雅、Apple Podcasts、其他四个平台。每个单元格同时用颜色与文字表达状态，颜色只是辅助，文字始终可读。
2. **六种分发状态**：未提交、已提交、已上线、被驳回、待下架、已下架；状态为「已上线」的单元格额外显示外链图标，图标是独立链接，点击不会误开抽屉。
3. **顶部筛选**：「只看待下架（pending_takedown）」与「只看已提交超过 7 天（submitted > 7 天）」。待下架的行无论筛选与否都置顶，并整行标红；超期行显示「已提交 N 天」。两个条件同时勾选时给出空状态并提示重置。
4. **单元格抽屉**：点单元格从右侧打开抽屉，可改分发状态、回填外部链接、写备注。链接实时校验：必须是 https、主机名命中该平台白名单（允许子域名）、不得携带账号密码；状态改为「已上线」时链接必填。备注上限 200 字，超出即被截断并在计数器上体现。
5. **生成导出包**：每行「生成导出包」按钮打开对话框，按平台勾选（默认勾选该期已上线的平台，没有已上线时全选），调用导出接口后轮询任务状态，完成后给出 CSV 下载链接（文件名如 `podcast-export-ep-101-20261213-1000.csv`），并展示行数与字节数。
6. **栏目 Feed**：页头列出三条栏目的订阅 Feed，一键复制到剪贴板，复制成功后按钮变为「已复制」。
7. **接口调用记录**：页面底部与导出对话框内都展示本地 mock 接口的调用记录（方法、路径、状态码、摘要、时间），便于验收时确认页面确实走接口取数。

## 4. Mock 接口与对接点

所有接口都在 `src/api/mockApi.ts`，不发起任何真实网络请求。对接真实后端时只替换这三个函数，保持入参/返回类型不变即可（类型定义在 `src/types.ts`）。

| 函数 | 方法与路径 | 入参 | 返回 |
| --- | --- | --- | --- |
| `fetchDistributionBoard()` | `GET /mock-api/podcast/distribution` | 无 | `DistributionBoard`：`serverTime`、`episodes`、`feeds` |
| `createExportJob(request)` | `POST /mock-api/exports` | `{ episodeId, platforms }` | `ExportJob`：`exportId`、`status`、`fileName`、`rowCount` |
| `fetchExportJob(exportId)` | `GET /mock-api/exports/{exportId}` | `exportId` | `ExportJob`，完成时带 `csv` 与 `completedAt` |

约定：导出任务创建后进入 `processing`，页面每 300 毫秒轮询一次、最多 12 次；mock 在 900 毫秒后返回 `done`。测试里通过 `setExportProcessingMs` 可以调成 0，避免等待。

**S2-IAM 对接点**：本页假定用户已登录并处于某个组织的工作台内，登录态、`org_id`、`site_id` 由平台网关注入，页面不直接调用 IAM 接口，因此本单没有 IAM 桩调用；接入真实 IAM 时只需在网关层注入身份，页面无需改动。除 S2-IAM 外不依赖其它工单。

## 5. 数据与时间基准

- `MOCK_SERVER_TIME = 2026-12-13T10:00:00+08:00`，所有「超过 N 天」的判定都以接口返回的 `serverTime` 为准，不使用浏览器当前时间，保证演示与测试可复现。
- 「已提交超过 7 天」用原始毫秒天数比较（`rawAgeInDays`），显示时才保留一位小数；这样刚好 7 天不算超期，7 天零 1 分钟就算超期。
- 时间字符串统一为 `YYYY-MM-DDTHH:mm:ss+08:00`，展示格式为 `2026/12/09 08:30`（直接截取字符串，避免运行时区影响）。

## 6. 统一技术约定落地

| 约定 | 本单落地方式 |
| --- | --- |
| 业务表统一字段（`id`、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at`） | 本页是只读视图，前端只消费 `id`、`publishedAt`、`submittedAt`、`updatedAt`；组织与站点字段由后端按约定返回、由网关注入，不在前端伪造或回写 |
| 金额以分存整数 | 本单不涉及金额 |
| 配置密钥只从环境变量 | 仓库内无任何密钥；截图脚本只读 `PREVIEW_ORIGIN`、`EDGE_PATH` 两个环境变量 |
| 不引入向境外发送数据的第三方 SDK | 依赖只有 React、TDesign、Vite、Vitest、Testing Library、playwright-core（仅本地截图），无统计、无字体或图片 CDN 请求 |
| 依赖其它工单用桩或 mock 并写明对接点 | 见第 4 节；仅 S2-IAM，按「已登录」前提处理 |

## 7. 测试与覆盖

`npm run test` 共 9 个测试文件，覆盖：

| 文件 | 覆盖点 |
| --- | --- |
| `src/__tests__/01-matrix.spec.tsx` | 10 行 × 4 列的矩阵结构、行列头、单元格数量、默认排序、键盘可操作性 |
| `src/__tests__/02-status-cells.spec.tsx` | 六种状态的文字与配色一一对应、图例、每状态都有样例 |
| `src/__tests__/03-live-link.spec.tsx` | 已上线才渲染外链图标、链接属性安全、点击图标不误开抽屉 |
| `src/__tests__/04-drawer-edit.spec.tsx` | 抽屉回填、改状态并回填链接、上线必填、https 校验、白名单报错、备注上限、提交时间写入 |
| `src/__tests__/05-link-validation.spec.ts` | 白名单判定、五种错误码、保存前整体校验 |
| `src/__tests__/06-filters.spec.tsx` | 待下架置顶标红、超 7 天筛选与天数、空状态、重置、7 天边界 |
| `src/__tests__/07-export-package.spec.tsx` | 默认勾选、导出完成与文件名、CSV 内容与十列表头、全选场景、未选平台拦截、接口记录 |
| `src/__tests__/08-feed-links.spec.tsx` | 三条 Feed 展示、复制到剪贴板、复制态切换 |
| `src/__tests__/09-mock-data.spec.ts` | 10 期/40 单元/6 状态、上线单元白名单自洽、备注完整性、无真实企业与个人信息、时间格式 |

实跑输出见 `docs/test.log`、`docs/typecheck.log`、`docs/build.log`（每个文件末行为 `EXIT=0`）。

## 8. 证据

| 文件 | 内容 |
| --- | --- |
| `docs/evidence/01-matrix-overview.png` | 矩阵全景：10 期 × 4 平台、状态图例、接口调用记录 |
| `docs/evidence/02-drawer-open.png` | 点待下架单元格打开抽屉，回填状态、链接、备注 |
| `docs/evidence/03-drawer-http-error.png` | 抽屉里填 http 链接，即时校验报错 |
| `docs/evidence/04-drawer-domain-error.png` | 抽屉里填非白名单域名，报错并列出允许域名 |
| `docs/evidence/05-filter-pending.png` | 只看待下架：2 行置顶标红 |
| `docs/evidence/06-filter-stale.png` | 只看已提交超过 7 天：4 行并标超期天数 |
| `docs/evidence/07-export-download.png` | 生成导出包完成，给出 CSV 下载链接与行数 |
| `docs/evidence/08-feed-copied.png` | 页头 Feed 栏，复制后按钮显示「已复制」 |
| `docs/checks/screenshot-index.log` | 每张截图的场景、同屏同值文本、像素尺寸、字节数 |
| `docs/checks/ac-states.log` | 需求条目 × 状态项 × 期望值 × 实测值 × 证据文件 |
| `docs/checks/verify-report.log` | 证据自检报告，末行 `EXIT=0` |

## 9. 目录结构

```
src/
  api/mockApi.ts            本地 mock 接口（三个函数即对接点）
  components/               矩阵、单元格、抽屉、导出对话框、筛选、Feed、接口记录
  data/mockEpisodes.ts      10 期虚构节目 + 3 条栏目 Feed
  data/platforms.ts         四个平台与域名白名单
  lib/distribution.ts       状态元数据、排序、筛选、导出 CSV
  lib/linkValidation.ts     https 与域名白名单校验
  pages/PodcastDistributionPage.tsx  页面编排
  test/                     测试环境与渲染帮助
  __tests__/                9 个测试文件
scripts/
  capture-screenshots.mjs   无头浏览器截图 + 同值文本索引
  verify-evidence.mjs       证据自检与卫生扫描
docs/                       实跑日志、截图、机器可读证据
```

## 10. 数据真实性与合规

- 全部为虚构演示数据：栏目名（产业会客厅、会员故事、月度圆桌）、10 期节目、嘉宾（统一标注「虚构访客」）、`feed.spaceshow.fm` 演示域名、外链里的节目编号均为编造。
- 不含真实企业名、客户名、个人信息（无姓名、手机号、邮箱、公司全称），测试里也有对应断言。
- 页面不向任何境外服务发送数据；无统计脚本、无远程字体、无图片 CDN。

## 11. 已知限制

1. 状态修改只保存在浏览器内存里，刷新后回到 mock 初始值（本单不含后端写入接口）。
2. 导出包是单个 CSV 文件，不是 ZIP；下载链接由浏览器内存中的 Blob 生成，关闭对话框后失效。
3. 复制依赖浏览器剪贴板权限，被拒绝时给出错误提示并提示手动复制。
4. 未实现登录与权限校验，S2-IAM 以「已登录」为前提（见第 4 节）。
