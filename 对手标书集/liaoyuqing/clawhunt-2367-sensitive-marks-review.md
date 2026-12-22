# 敏感内容标红视图与逐条处置（clawhunt-2367-sensitive-marks-review）

会员空间平台工作台页面 `/workbench/ip/projects/:id/sensitive` 的前端实现。左侧为转写全文，敏感片段按类型不同底色 + 图标标红；右侧为可筛选的标记列表与逐条处置面板。全部数据为虚构 mock，不含任何真实个人信息或客户名称。

本仓库为**公开仓库**（匿名可 clone / 浏览，无需邀请或凭据）；仓库内无 token、私钥、访问密钥，运行不需要任何外部账号。如需私有交付，可由订单方另行转移所有权。

## 技术栈

- React 18 + TypeScript + Vite 5
- TDesign React 组件库与图标（tdesign-react / tdesign-icons-react）
- 测试：Vitest 2 + Testing Library（jsdom）
- 取证：Playwright（仅用于截图与录屏，非运行依赖）

## 依赖与运行环境

- Node.js 18 及以上（本机实测 Node 26）。
- 安装依赖：`npm install`（或使用工作区共享依赖池 `deps-pool.mjs link` 后即有 node_modules）。
- 本地开发：`npm run dev`（Vite 开发服务器，端口 5273，仅本机回环）。
- 生产构建：`npm run build`，产物输出到 `dist/`。
- 类型检查：`npm run typecheck`，期望输出为空并按退出码 0 结束。
- 单元测试：`npm test`，期望 `Test Files 4 passed / Tests 21 passed`。
- 预览构建产物：`npm run preview`（端口 5273）。

## 目录结构

```text
src/
  pages/SensitivePage.tsx          页面装配、状态、快捷键与处置编排
  components/SensitiveTextViewer   左侧全文与高亮渲染（span 数组，不用 innerHTML）
  components/MarkList              右侧标记列表
  components/MarkFilterBar         类型 / 处置状态 / 只看待处置 筛选
  components/DispositionPanel      保留 / 删除 / 需补授权 / 改为保留
  components/LegendBar             四类图例
  components/SelectionAddDialog    全文选词新增标记
  components/ReadyBanner           全部处置后的发布就绪横幅
  components/TypeIcon              四类专属图标
  services/session.ts              运行期签发随机令牌的内存会话表（401 来源）
  services/ipSensitive.ts          接口桩（内存 mock 后端，契约见下；每次调用先校验令牌）
  lib/segment.ts                   区间求交切片纯函数
  lib/marks.ts                     状态机与可用操作判定
  lib/typeMeta.ts                  配色、优先级、标签常量
  hooks/useMarkNavigation.ts       J/K 跳转
  mock/sensitive.ts                虚构转写与 16 条标记（四类各 4 条，含跨类型重叠与已处置）
docs/tests/                        四组单元测试 + setup
docs/checks/                       实跑测试日志与 ac-evidence.log
evidence/screenshots/              五张 Playwright 真实截图
evidence/recordings/               J/K 录屏（external Playwright 录制）
scripts/capture.cjs                Playwright 取证脚本（截图 + 录屏）
scripts/ac-log.cjs                 由 capture-report.json 生成 docs/checks/ac-evidence.log
scripts/measure-log.cjs            由测试/构建产物与 capture-report.json 生成 docs/checks/measure.log
scripts/regen-checks.cjs           一键重跑 tsc/build 并重生成上述日志与 ac-evidence.log
```

## 接口契约（mock 同此实现）

- 所有接口都带会话令牌（`Authorization: <token>` 语义）；令牌无效或缺失一律 401，不做匿名兜底。
- `GET /api/ip/projects/{id}/transcript` → `{ project_id, text, marks[] }`
- `PATCH /api/ip/marks/{markId}` body `{ next:'keep'|'delete'|'need_license', note }` → `{ mark }`
- `POST /api/ip/marks` body `{ project_id,start,end,type,reason }` → `{ mark }`（区间已存在返回 409）
- `GET /api/iam/me/permissions` → `{ permissions:[] }`，含 `ip.sensitive.override_license` 即为主管；权限集合由服务端按令牌角色下发
- 错误码：`UNAUTHENTICATED`（401，令牌缺失/未知）、`OVERRIDE_FORBIDDEN`（403，非主管改保留）、`NOTE_TOO_SHORT`（422，说明不足 5 字）、`MARK_EXISTS`（409）

marks 元素：`{ id,start,end,type:'pii'|'commercial'|'brand'|'other', source:'rule'|'model'|'both'|'manual', reason, confidence, status:'pending'|'kept'|'deleted'|'need_license', note, updated_by, updated_at }`。

## 四类配色与图标（底色 + 图标双重区分，不只靠颜色）

| 类型 | 中文名 | 底色 | 边框 | 图标 |
| --- | --- | --- | --- | --- |
| pii | 他人信息 | #FEF2F2 | #DC2626 | 用户 User |
| commercial | 未公开商业数据 | #FFF7ED | #EA580C | 柱状图 ChartBar |
| brand | 未授权品牌 | #F5F3FF | #7C3AED | 标签 Tag |
| other | 其他 | #EFF6FF | #2563EB | 信息 InfoCircle |

每个高亮节点 `span` 内含 `data-icon=<type>` 图标元素；四类底色由 `getComputedStyle` 去重后为 4 种。

## 区间求交与优先级规则

`lib/segment.ts` 的 `buildSegments(text, marks)` 将所有标记区间端点排序，切分为互不重叠的相邻片段；每片段收集覆盖它的全部标记：

- 取色与图标按类型优先级 `他人信息 > 未公开商业数据 > 未授权品牌 > 其他`；
- 节点 `data-mark-ids` 挂出覆盖该片段的**全部**标记 id（跨类型重叠时多个）；
- 全部覆盖标记均已处置（保留 / 删除）时片段不透明度降为 0.55 并加「已处置」角标，仍保留底色便于复核；
- 脏数据（起点≥终点、超出文本长度、完全重复区间、重复 id）在 `normalizeMarks` 内裁剪去重，不抛错导致白屏；全部裁掉时列表与全文显示空态。

渲染使用 `span` 数组而非 `innerHTML` / `dangerouslySetInnerHTML`：转写文本与标记理由均为外部输入，直接用危险 HTML 注入会带来脚本注入风险，故按片段拼装 React 元素，文本自动转义。

## 权限矩阵

| 操作 | 普通员工 | 主管 |
| --- | --- | --- |
| 保留（说明 ≥ 5 字） | 可 | 可 |
| 删除（二次确认） | 可 | 可 |
| 需补授权（说明 ≥ 5 字） | 可 | 可 |
| need_license 改为保留 | 按钮不渲染 | 可 |

## 会话与演示账号（安全模型）

- 仓库内**不含任何固定令牌或口令明文**：`src/services/session.ts` 在登录时用 `crypto.randomUUID()` 现场签发令牌，只存在进程内存的 `Map` 里，进程重启即失效；登出调用 `revokeSession` 从表中删除。
- 演示账号（用户名 / 是否主管）来自运行期配置 `public/demo-config.json`；仓库同时提交了同结构的 `public/demo-config.example.json`，其中 `code` 字段为**演示值**，正式部署改由环境注入，不入库。
- 角色只存在于服务端会话表：客户端只持有一个不透明令牌，无法声明自己的角色。页面顶部没有账号下拉，只有只读徽标 `session-badge`（`当前登录：周敏（主管）`）与文本链接「切换演示账号」。
- 「切换演示账号」先 `revokeSession` 当前令牌，再以另一个演示账号重新登录，指向的是**更低权限**账号；构造 URL 也拿不到主管身份——令牌不是前端能拼出来的。
- 前端不保存 `isSupervisor` 布尔量：按钮可见性来自 `getPermissions(session)` 返回值，越权拦截来自服务层 `updateMark`（401/403）。
- 服务层每次写调用重新走 令牌 → 角色 → 状态机；请求体里伪造的 `role` / `isSupervisor` 字段被忽略。
- 非主管会话下 `override-to-keep` 节点不渲染（不是置灰）；即使绕过 UI 直调服务层仍返回 403。
- 演示环境使用内存会话表，生产替换为真实会话服务，接口语义不变。

## 快捷键

- `J`：跳到下一条待处置标记；`K`：跳到上一条；到首条/末条即停住，不循环（`nextPendingIndex` 把目标下标夹在 `[0, len-1]`）。
- 初始未选中时：`J` 落到第一条待处置标记，`K` 不选中任何条目（`nextPendingIndex` 对 `curIdx < 0` 反向返回 -1）。
- 焦点在 `input` / `textarea` / contenteditable 时不响应，避免与说明输入冲突。
- 卸载组件时移除 `keydown` 监听。

## 证据与复跑

- 截图：`evidence/screenshots/`（01 四类高亮含图例与只读会话徽标、02 筛选后列表、03 保留说明不足按钮禁用、04 低权限令牌与主管令牌对照、05 全部处置后就绪横幅）。
- 录屏：`evidence/recordings/jk-navigation.webm`。**视频为外部录屏（Playwright 对真实浏览器页面录制），非任何平台导出**，时长以容器计 8.56 秒（`ffprobe` 现测 `duration=8.560000`）、以页面报告计 8.613 秒（`capture-report.json` 的 `ac4_video.durationMs=8613`，含页面加载与停顿的墙钟时间），先按 K 两次（停住不动）再连按 J 至末条、末条再按 J 停住，可见高亮在待处置条目间移动并跳过已处置条目。
- 机器可读日志：`docs/checks/ac-evidence.log`（AC / 状态项 / 期望值 / 实测值 / 证据文件）；`docs/checks/vitest-output.log`（真实测试输出）；`docs/checks/measure.log`（测试数、退出码、构建产物、文件大小、录屏时长的命令行现算结果）。
- 重新取证：先 `npm run build` 并启动 `npm run preview`，再用环境变量 `BASE_URL` 指定预览地址、`PW_PATH` 指向本地 Playwright 安装目录，运行 `node scripts/capture.cjs`；随后依次运行 `node scripts/ac-log.cjs` 与 `node scripts/measure-log.cjs` 重新生成同值文本日志。脚本不内置任何主机地址，未设 `BASE_URL` 时直接报错退出。
- 日志里的路径一律写仓库相对形式（`vitest-output.log` 首行记为 `RUN v2.1.9 <repo-root>`），不含本机绝对路径。

## 已知说明

- 全部数据来自 `src/mock/sensitive.ts`，接口为内存接口桩，尚未对接真实后端；令牌表同样是内存演示数据，生产必须换真实会话服务。
- 客户名称、真实个人与企业信息一律未出现，示例手机号/证件号/邮箱均为虚构或掩码。