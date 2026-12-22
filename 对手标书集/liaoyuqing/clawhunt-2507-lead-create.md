# SL-LEAD-NEW 新建线索原型（录入表单 · 实时查重 · 归属提示）

招商业务工作台「新建线索」页面的**可点击前端原型**：13 个字段的录入表单、失焦实时查重、公海/他人私海/已签约会员三类归属提示与处理动作、查重失败降级保存、必填与格式校验、保存成功后的线索详情页。所有状态与交互由真实 React 状态机驱动，数据来自本地 mock，不依赖后端。

- 交付形态：Vite + React 18 + TypeScript，构建产物为**单文件静态 HTML**，双击即可打开，无需服务器。
- 唯一页面：`SL-LEAD-NEW`（新建线索），保存后进入同页内的线索详情视图。
- 演示数据全部为虚构企业、虚构联系人与 `139` 开头的示例号码，不含任何真实企业或个人信息。

## 1. 直接体验（单文件内联全部 JS/CSS，离线打开，无需安装依赖）

打开 `prototype/sl-lead-new.html`（单文件，CSS/JS 已内联，约 191 KB）。
推荐窗口宽度 ≥ 1280px。右侧「原型调试」面板可强制切换查重结果与保存结果，便于逐一复现验收画面。
AC-1 附录屏见 `docs/recordings/lead-referral-toggle.mp4`（同一表单内来源渠道切到「转介绍」→ 选一家在驻会员企业 → 切回别的渠道，转介绍人字段出现又消失；说明见第 8 节「录屏」）。

## 2. 本地开发与验证

```bash
npm ci               # 依赖版本由 package.json + package-lock.json 双重锁定
npm run dev          # 开发服务器
npm run build        # 类型检查 + 构建 + 内联单文件
npm run preview -- --port 4180 --host 127.0.0.1   # 预览构建产物
npm run typecheck    # 仅类型检查
npm run test         # 单元测试（vitest）
npm run e2e          # 端到端测试（自动先构建）+ 截图 + 证据日志（playwright）
```

实测输出（完整日志见 `docs/evidence/`）：

| 命令 | 关键输出 | 日志 |
| --- | --- | --- |
| `npm run build` | `✓ 44 modules transformed`，`[inline] prototype/sl-lead-new.html 191.5 KB`，`EXIT=0` | `docs/evidence/build.log` |
| `npm run test` | `Test Files 2 passed (2)` / `Tests 20 passed (20)`，`EXIT=0` | `docs/evidence/unit-test.log` |
| `npm run e2e` | `11 passed (1.1m)`，18 张截图与 `ac-states.log`（41 条断言）落盘，`EXIT=0` | `docs/evidence/e2e.log` |
| `npm run offline-deps` | 单文件外部引用计数 `script_src=0` / `link_href=0` / `w3.org=12`（均为 SVG 等 XML 命名空间常量）；断网渲染 12/13 字段、`non_file_requests=0`、`EXIT=0` | `docs/evidence/offline-deps.log` |

安装实测（干净解包目录，无 `node_modules`）：`npm ci` → `added 104 packages in 4s`、`EXIT=0`；`npm ci --dry-run` → `up to date in 470ms`、`EXIT=0`；换全新空缓存目录重跑 `npm ci` 仍 `EXIT=0`。

依赖锁定：仓库根 `package.json`（10 个依赖逐项写死版本）+ `package-lock.json`（lockfileVersion 3，75798 字节，151 个包全部带 `resolved` 与 `integrity`，来源为公共 npm 源）双重锁定。干净解包目录实测 `npm ci` 退出码 0（安装 104 个包），`npm ci --dry-run` 退出码 0。

E2E 需要本机已安装 Playwright Chromium（`npx playwright install chromium`）。`webServer` 会**先执行 `npm run build` 再启动 `vite preview`**（本机 4180 端口），因此干净 clone 解包后无需手动构建，`npm ci` 之后直接 `npm run e2e` 即可。

**关于网络**：`prototype/sl-lead-new.html` 单文件内联全部 JS 与 CSS，**没有任何 `<script src>` / `<link href>` 外部引用**；文件里 12 处 `w3.org` 只是 React DOM 内联代码里的 SVG / XHTML / MathML / XML 命名空间常量（另有 1 处 `reactjs.org` 是 React 报错提示文本），都不会发起网络请求，因此以 `file://` 直接打开即可离线使用。断网实测见 `docs/evidence/offline-deps.log`（`context offline:true` 下渲染 12/13 字段，非 `file://` 请求数 0）。但要重跑脚本重新生成证据（`npm run e2e` / `npm run offline-evidence` / `npm run offline-deps`）需要先执行一次 `npm ci`，这一步需要联网下载依赖（版本由 `package.json` + `package-lock.json` 双重锁定）。装好之后，构建、单测、E2E 与离线证据脚本都只访问本机预览服务与本地文件。

## 3. 目录结构

```
├─ package.json               依赖清单（10 个依赖逐项写死版本）
├─ package-lock.json          依赖锁（lockfileVersion 3，供 npm ci 使用）
├─ prototype/sl-lead-new.html   单文件原型（构建产物，可直接打开）
├─ index.html                   开发入口
├─ src/
│  ├─ App.tsx                   页面状态机：查重、保存、详情、调试开关
│  ├─ components/               Field / LeadForm / DupCard / Modal / ReferrerPicker / DetailView / DebugPanel
│  ├─ lib/fields.ts             13 个字段规格、下拉选项、标签映射
│  ├─ lib/validate.ts           字段校验与错误文案
│  ├─ lib/dupcheck.ts           查重 mock：三种命中 + 失败 + 未命中
│  ├─ lib/save.ts               保存 mock：成功 / 500 报错
│  ├─ data/mock.ts              虚构会员企业、已有线索、示例表单
│  └─ styles.css                浅色后台风格样式（自写，无 UI 库依赖）
├─ scripts/inline-html.mjs      把构建产物内联为单文件 HTML
├─ scripts/offline-evidence.mjs 断网驱动单文件原型，产出 offline.log
├─ scripts/offline-deps.mjs      统计单文件外部引用并在断网下渲染，产出 offline-deps.log
├─ scripts/record-referral-toggle.mjs  Playwright 真机操作录屏（转介绍人字段联动），产出 webm
├─ tests/unit/                  vitest 单元测试（校验规则、查重与保存）
├─ tests/e2e/prototype.spec.ts  playwright 用例：逐条 AC + 截图 + ac-states.log
├─ docs/recordings/             录屏成品：lead-referral-toggle.mp4（H.264）与同名 .webm（原始录制）
└─ docs/                        截图（18 张）、证据日志（build/unit-test/e2e/offline/offline-deps/ac-states/recording）、交互说明
```

## 4. 表单字段（13 项）

| # | 字段 | 必填 | 规则 |
| --- | --- | --- | --- |
| 1 | 线索类型 | 是 | 企业 / 个人，默认企业；个人线索不校验企业名称 |
| 2 | 企业名称 | 企业线索必填 | 2–60 字；失焦触发查重 |
| 3 | 统一社会信用代码 | 否 | 填写后校验 18 位数字/大写字母 |
| 4 | 联系人姓名 | 是 | 2–30 字 |
| 5 | 职务 | 否 | ≤ 30 字 |
| 6 | 手机号 | 是 | `^1[3-9]\d{9}$`；失焦触发查重 |
| 7 | 来源渠道 | 是 | 官网申请 / 活动收集 / 转介绍 / 电话进线 / 地推 |
| 8 | 转介绍人 | 条件必填 | **仅来源=转介绍时出现**，必须从在驻会员企业中选择 |
| 9 | 意向空间类型 | 是 | 独立办公室 / 共享工位 / 整层 / 商铺 |
| 10 | 意向面积区间 | 是 | 正整数，下限 ≤ 上限 ≤ 20000 ㎡ |
| 11 | 预计入驻时间 | 是 | 年月，不早于当前月 |
| 12 | 预算区间 | 是 | 五档月租区间 |
| 13 | 备注 | 否 | ≤ 200 字，带字数计数 |

顶部实时显示「可见 N / 规格 13」，来源切到「转介绍」时 N 由 12 变 13。

## 5. 查重 mock 规则（演示用）

| 输入 | 结果 | 归属处理 |
| --- | --- | --- |
| 手机号尾号 `0001` 或企业名含「泊岸」 | 命中：泊岸文创（拟入驻） | 公海 · 未分配 → 「直接领取」 |
| 手机号尾号 `0002` 或企业名含「恒石」 | 命中：恒石建工 | 他人私海 · 周野 → 「申请协同」 |
| 手机号尾号 `0003` 或企业名含「青梧」 | 命中：青梧科技 | 已签约会员 · 沈栗 → 「转到会员 360」 |
| 手机号尾号 `0009` | 查重服务失败 | 允许保存，线索标记「未完成查重」 |
| 其他 | 未发现重复 | 正常保存 |

查重有约 1.2s 的模拟延迟，用于展示「查重中」状态；保存约 0.9s。右侧调试面板可把结果强制为 idle / checking / hit / clean / error，或让保存固定报错，用于复现任意画面。

## 6. 交互状态机（要点）

- **查重状态**：`idle → checking → hit | clean | error`。企业名称或手机号失焦触发；修改已命中的字段会把结果复位为 idle，避免陈旧命中。
- **命中卡片**：显示已有线索名称、负责人、所在位置、查重时间，并按归属给出唯一主操作（领取 / 申请协同 / 转到会员 360）。
- **命中未处理时保存**：弹二次确认，可选「仍然保存」或返回处理。
- **查重失败**：顶部 chip 变「未完成查重」，字段下方红色横幅说明可继续保存；保存后详情页保留该标记与补查提示。
- **校验**：提交时统一校验，红框 + 错误文案 + 顶部「共 N 项需要修正」；面积区间两个输入合并计为一项。
- **保存**：成功进入线索详情（编号、13 个字段、查重标记、操作记录）；失败显示 banner 且保留全部已填内容，可重试。

更细的状态与文案见 `docs/INTERACTION.md`。

## 7. 验收标准覆盖

| AC | 入口 | 操作 | 预期 | 证据 |
| --- | --- | --- | --- | --- |
| AC-1 13 字段齐全、转介绍人条件出现 | 新建线索表单 | 载入样例；把来源切到「转介绍」并选择转介绍人；或在同一表单切换来源渠道（见录屏） | 默认可见 12 项、切转介绍后 13 项；转介绍人只能选自 6 家在驻会员企业；切回其他渠道后该字段消失 | `01-form-default.png`、`02-form-referral.png`，`ac-states.log` AC-1 行；**录屏 `docs/recordings/lead-referral-toggle.mp4`**（附录屏） |
| AC-2 公海命中 | 企业名称/手机号输入框 | 输入 `13900000001` 后失焦 | 出现「疑似重复 · 公海」卡片（泊岸文创，负责人未分配），提供「直接领取」，点击后按钮变「已领取」 | `03-dup-checking.png`、`04-dup-public.png`、`05-dup-claimed.png` |
| AC-2 他人私海命中 | 同上 | 输入 `13900000002` 后失焦 | 卡片显示「他人私海」、负责人周野，提示可申请协同，弹窗提交后按钮变「协同申请已提交」 | `06-dup-private.png`、`07-dup-collab.png` |
| AC-2 已是会员 | 同上 | 输入 `13900000003` 后失焦 | 卡片显示「已签约会员」，提供「转到会员 360」并弹窗说明跳转 | `08-dup-member.png`、`09-member-modal.png` |
| AC-3 查重失败仍可保存 | 手机号输入框 | 输入 `13900000009` 后失焦，补齐必填并保存 | 顶部 chip 与横幅提示「未完成查重」，保存成功，详情页保留标记与补查提示 | `10-dup-failed.png`、`11-detail-unchecked.png` |
| AC-4 必填缺失与手机号格式错误 | 保存按钮 | 空表单直接保存；再填 `1380000` 保存 | 8 个字段红框 + 错误文案 + 顶部汇总；手机号提示「应为 11 位数字，且以 13-19 开头」 | `12-validation-required.png`、`13-validation-phone.png` |
| 交付物 保存成功 / 失败重试 | 保存按钮 | 样例数据先查重通过再保存；调试面板切「保存报错」后重试 | 详情页显示编号与「查重通过」；报错时 banner 保留内容并可重试成功 | `14-save-success.png`、`15-save-error.png` |

机器可读断言见 `docs/evidence/ac-states.log`（字段：AC 编号 / 状态项 / 期望 / 实测 / 证据文件）。

## 8. 截图清单（`docs/screenshots/`）

| 文件 | 画面 |
| --- | --- |
| 01-form-default.png | 空表单默认态，可见 12 项，来源=官网申请 |
| 02-form-referral.png | 来源切到转介绍，出现第 13 项，转介绍人下拉已选中「云栖文创」 |
| 03-dup-checking.png | 手机号失焦后「查重中」骨架卡片 |
| 04-dup-public.png | 公海命中卡片：泊岸文创、未分配、直接领取 |
| 05-dup-claimed.png | 点击直接领取后按钮变「已领取」与 toast |
| 06-dup-private.png | 他人私海命中卡片：恒石建工、负责人周野、申请协同 |
| 07-dup-collab.png | 申请协同弹窗（目标线索、申请说明、提交） |
| 08-dup-member.png | 已签约会员命中卡片：青梧科技、转到会员 360 |
| 09-member-modal.png | 会员 360 跳转说明弹窗 |
| 10-dup-failed.png | 查重失败：顶部「未完成查重」chip 与可继续保存横幅 |
| 11-detail-unchecked.png | 保存后的详情页，保留未完成查重标记与补查提示 |
| 12-validation-required.png | 空表单保存后的红框与「共 8 项需要修正」汇总 |
| 13-validation-phone.png | 手机号 7 位与面积 -5 的格式错误红框 |
| 14-save-success.png | 查重通过后保存成功，详情页显示编号与「查重通过」 |
| 15-save-error.png | 保存报错 banner、重试按钮与已保留的表单内容 |
| 16-validation-area.png | 面积下限 -1、上限 0，两个输入红框 + 「意向面积须为正整数（单位 ㎡）」 |
| 17-validation-area-range.png | 面积下限 200、上限 100，红框 + 「区间上限不能小于下限」 |
| 18-dup-cleared.png | 命中公海后改手机号（未失焦），旧卡片消失、顶栏回到「未查重」 |

截图由 `npm run e2e` 真机渲染截取（Chromium，1440×1400 视口，deviceScaleFactor 1.5），未做任何后期修饰。

### 录屏（AC-1 附录屏）：`docs/recordings/lead-referral-toggle.mp4`

**同一张「新建线索」表单**内的真实操作录屏，直接回答 AC-1「13 个字段齐全，转介绍人字段仅在来源为转介绍时出现（附录屏）」：

| 项 | 实测值 |
| --- | --- |
| 主文件 | `docs/recordings/lead-referral-toggle.mp4` — H.264 High，`yuv420p`，1440×900，25 fps，738 帧，无音轨（步骤字幕在画面内），`faststart`，**29.52 秒**，**558605 字节** |
| 原始录制 | `docs/recordings/lead-referral-toggle.webm` — Playwright `context.recordVideo` 直接落盘（VP9，1440×900，25 fps，29.52 秒，3809442 字节） |
| 驱动方式 | `scripts/record-referral-toggle.mjs`：Playwright Chromium 以 `file://` 打开本仓库 `prototype/sl-lead-new.html`（未改动原型），用真实鼠标移动/点击与键盘事件操作页面 |
| 断言记录 | `docs/evidence/recording/recording-run.log`（每步带时间戳与实测值，24 条断言全部 PASS）；转码命令、探针与哈希见 `docs/evidence/recording/ffmpeg-transcode.log` |

视频内按时间顺序（时间点取自 `recording-run.log`）：

1. **0–2.5 秒 默认态**：来源渠道未选（非转介绍），表单没有「转介绍人」字段，顶部徽标「可见 12 / 规格 13」，页面字段数 12。字幕「① 默认态」。
2. **约 2.5–7.4 秒 先选普通渠道**：真实点开来源渠道下拉，键盘选「官网申请」；仍没有「转介绍人」字段，可见 12 / 规格 13。字幕「② 非转介绍渠道」。（`check-select-open.png` 是此时下拉展开的真实截帧。）
3. **约 7.4–12.1 秒 切为「转介绍」**：再次点开来源渠道下拉，键盘选「转介绍」；**同一表单出现第 13 个字段「转介绍人」**，带必填星号与标签「来源为转介绍时出现」，可见 13 / 规格 13（实测字段数 13、转介绍人字段 1）。字幕「③ 来源切为「转介绍」」。
4. **约 12.1–20.1 秒 选择在驻会员企业**：点击「转介绍人」输入框，弹出在驻会员企业候选 6 家（云栖文创、青梧科技、恒石建工、澄海数据、南屿设计、拾光教育，均标「虚构」与楼座）；点击选中「云栖文创（虚构）」后候选收起，输入框值为「云栖文创（虚构）」。字幕「④ 选择转介绍人」→「④ 已选转介绍人」。
5. **约 20.1–25.0 秒 切回别的渠道**：再次点开来源渠道下拉，键盘选「电话进线」；**「转介绍人」字段随之消失**（字段数 12、转介绍人字段 0），顶部回到可见 12 / 规格 13。字幕「⑤ 切回其他渠道」。
6. **约 25.0–29.5 秒 收尾**：画面停在「电话进线」且无转介绍人字段的最终状态。

**关于录屏标注（如实说明）**：步骤字幕条、鼠标指针高亮与点击涟漪是录屏脚本在录制会话中注入的 DOM 标注层（`pointer-events:none`），只用于让步骤清晰可辨；它们不写入任何业务状态，不在原型源码与交付 HTML 中，也不属于交付原型界面。画面里所有字段、计数徽标、候选项、选中值与字段消失均由原型自身 React 状态机真实渲染：脚本在每一步读取页面 DOM 实测并写断言，未用脚本改写表单状态。录制视口向下滚动 250px 使「来源渠道 / 转介绍人」位于画面中部，避免字幕条遮挡字段。

**查看方式**：任意支持 H.264 的播放器（浏览器、VLC、PotPlayer 等）直接打开 `docs/recordings/lead-referral-toggle.mp4`；若环境不支持 H.264，可打开同名 `lead-referral-toggle.webm`。两者是同一段录制（webm 为原始落盘，mp4 仅转码封装，未剪辑画面）。

**重录与转码**（需本机已安装 Playwright Chromium）：

```bash
npm ci && npx playwright install chromium
node scripts/record-referral-toggle.mjs   # 重新录制 docs/recordings/lead-referral-toggle.webm 与证据日志
ffmpeg -y -i docs/recordings/lead-referral-toggle.webm -an \
  -vf "fps=25,scale=1440:900:flags=lanczos" -c:v libx264 -preset slow -crf 22 \
  -profile:v high -pix_fmt yuv420p -movflags +faststart \
  -metadata title="SL-LEAD-NEW referral field toggle" docs/recordings/lead-referral-toggle.mp4
```

录屏基于 2026-12-17 的提交短 sha `c2c7754` 的 `prototype/sl-lead-new.html`（196139 字节）；重录脚本只依赖原型 DOM，不修改原型与业务代码。

## 9. 与真实接口的对接点

原型只依赖三个函数，替换实现即可接后端：

- `checkDuplicate({ companyName, phone })` → `{ status: "hit" | "clean" | "error", record?: { id, name, owner, ownerDept, location, source } }`，建议 800ms 超时并允许前端降级为 `error`。
- `saveLead(values, dupResult)` → `{ id, duplicateFlag, savedAt }`；查重失败时携带 `duplicateFlag: true` 落库。
- 会员检索 `MEMBER_COMPANIES` → 真实接口需支持按名称模糊搜索返回在驻会员企业，用于转介绍人下拉。

## 10. 已知边界

- 查重、保存、会员检索均为本地 mock，不发起任何网络请求；无登录、权限、多租户与并发冲突处理。
- 「转到会员 360」只弹窗说明，未真正跳转会员详情页（原型仅覆盖 SL-LEAD-NEW 一页）。
- 「申请协同」「直接领取」只改变前端状态并写操作日志，不落地到公海/私海数据。
- 查重按手机号末位与名称关键字匹配，真实实现应走后端相似度规则；结果卡片字段按常见招商线索模型设计。
- 表单只做前端校验，未覆盖后端唯一性约束、重复提交与草稿保存。
- 浏览器兼容性以 Chromium 为准，未在 Safari/Firefox 实测。
- 移动端未适配（展示宽度按 ≥ 1280px 桌面后台设计）。
