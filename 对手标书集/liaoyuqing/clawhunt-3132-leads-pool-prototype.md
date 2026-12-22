# ClawHunt 3132 · 会员空间平台「线索与公海」可点击原型

订单 **S1-PROTO-014**（会员空间平台 · 线索与公海原型）。纯前端静态 HTML + 内存态 mock 数据，中文 UI，TDesign 蓝白风格，无构建步骤、无运行时第三方依赖。

> 业务页面路径：`/sales/leads`；原型入口：`app/index.html`。
> 样例共 **30 条虚构线索**（私海 24 + 公海 6），不含任何真实个人信息、企业信息或客户名。
>
> 第 1 次返修（2026-12-18）：仅补 AC3「退回公海」录屏，详见下文「AC3 退回公海录屏」。

## 快速开始

```bash
# 方式一：本地静态服务（推荐，端口 4312）
node scripts/serve.mjs
# 浏览器打开终端打印的本地地址（默认端口 4312 的根路径）

# 方式二：直接双击打开（无需服务）
app/index.html
```

演示控制面板默认收起，点击右下角「演示控制」可切换状态画板与角色；也可用 URL 参数直接进入指定画板：

```text
?scenario=quota-full&tab=public
?scenario=private-empty
?scenario=claim-conflict&tab=public&demo=open
```

将上面的查询串拼在本地服务地址末尾即可直达对应画板。

| 参数 | 取值 | 说明 |
| --- | --- | --- |
| `scenario` | `normal` / `private-empty` / `public-empty` / `loading` / `error` / `quota-full` / `claim-conflict` | 状态画板 |
| `role` | `sales`（默认）/ `supervisor` | 业务员 / 主管；主管可见批量转移 |
| `tab` | `private`（默认）/ `public` | 初始标签页 |
| `demo` | `open` | 展开演示控制面板 |

## 测试

环境：Node.js ≥ 18，Playwright 1.65.2。首次运行需要安装依赖与 Chromium：

```bash
npm install
npx playwright install chromium
npm test
```

`playwright.config.ts` 会自动以 `node scripts/serve.mjs` 启动本机静态服务（端口 4312），串行执行 `tests/e2e/leads.spec.ts`，并重新生成 `docs/screenshots/*.png`、`docs/evidence/*.log` 与 `docs/evidence/e2e-report.json`。

### 测试结果（2026-12-12，实测）

```text
Running 5 tests using 1 worker
5 passed (14.2s)
```

| # | 用例 | 覆盖 |
| --- | --- | --- |
| 1 | AC1 我的线索 8 列、公海 5 列、样例共 30 条 | 列名逐字比对、行数、虚构名称计数 |
| 2 | AC2 私海 80 条上限，领取按钮置灰并提示 | 80/80、横幅、私海 80 行、6 个领取按钮全部 disabled、title |
| 3 | AC3 退回公海必须选择原因 | 未选 disabled + 程序化点击被拦截；选因后可提交；退回落公海 |
| 4 | AC4 四种状态画板 | 领取冲突、私海空、公海空、报错（另含加载中） |
| 5 | 补充规则 | 7 天禁领、24 小时首跟、主管批量、来源筛选 |

证据：

- 机器可读汇总：`docs/evidence/ac-summary.log`
- 分项日志：`docs/evidence/ac1-columns-count.log`、`ac2-quota.log`、`ac3-return.log`、`ac4-states.log`、`rule-checks.log`
- 状态表：`docs/evidence/ac-states.log`
- 截图清单、字节数与 SHA256：`docs/evidence/screenshots.txt`、`docs/evidence/screenshots.sha256`（重跑后执行 `npm run evidence:hash` 刷新）
- Playwright JSON 报告：`docs/evidence/e2e-report.json`
- 录屏与录屏断言：`docs/recordings/ac3-return-flow.mp4`、`docs/evidence/ac3-return-recording.log`

## AC3 退回公海录屏（第 1 次返修补录，2026-12-18）

本轮返修仅补 AC3 录屏：私海 8 列、公海 5 列、30 条样例、80 上限置灰与四态画板沿用原产物，原型业务逻辑与 5 条 e2e 用例未改。

- **录屏文件**：`docs/recordings/ac3-return-flow.mp4`。ffprobe 实测 H.264 High / yuv420p，1440×900，25 fps，419 帧，**16.76 秒**，**553,953 字节**，仅 1 条视频流、无音轨，可直接播放。
- **拍摄内容**（真实 Chromium 以 1440×900 视口打开原型，全程用真实鼠标移动与点击）：
  1. 私海「我的线索」24 条，首行 P01「星澜文创（虚构）」，点击该行「退回公海」；
  2. 退回弹窗出现、未选原因时「确认退回」按钮为灰色 disabled；用鼠标真实点击该按钮，弹窗不关闭、按钮仍禁用、私海仍 24 条，即点击无效；
  3. 鼠标勾选「主动退回」后按钮由灰变蓝可用，点击备注框输入「客户档期调整，先退回公海（演示）」；
  4. 点击「确认退回」提交，顶部出现 toast「已退回公海：星澜文创（虚构）（原因：主动退回）」，页面自动切到「公海」标签；
  5. 公海首行出现 G-P01「星澜文创（虚构）」，进入公海原因「主动退回」，公海 6→7 条、私海 24→23 条；toast 消失后首行仍停留可读。
- **画面叠层**：录制脚本运行时注入红色鼠标位置高亮与底部步骤字幕，仅为录屏可读性的视觉叠层，不写入业务数据、不修改原型代码或业务逻辑；录屏中没有地址栏、密钥、本机绝对路径或客户名。
- **机器可读断言**：`docs/evidence/ac3-return-recording.log`，由脚本在提交前后逐项断言后写入，与视频同一次录制：

```text
[AC3-RECORD] PASS modal_opened=yes unselected_submit=disabled real_click_blocked=yes modal_still_open=yes private_rows=24 unchanged=yes
[AC3-RECORD] PASS reason=主动退回 note_filled=yes selected_submit=enabled
[AC3-RECORD] PASS toast=已退回公海 public_tab_selected=yes first_public_row=G-P01 reason_shown=主动退回 private_count=23 public_count=7
[AC3-RECORD] VIDEO file=docs/recordings/ac3-return-flow.mp4 codec=h264 profile=High width=1440 height=900 pix_fmt=yuv420p duration_s=16.76 bytes=553953 sha256=9c2bf5f4137f4e5feb2ca0e4fa75f05151c419176e930bd69b62db16dabea3b8
```

- **重新录制**：`npm run record`（脚本 `scripts/record-return.mjs`）。需 Node.js ≥ 18、已安装依赖与 Playwright Chromium（`npm install && npx playwright install chromium`），以及 ffmpeg（含 libx264）和 ffprobe 在 PATH 中，或设置环境变量 `FFMPEG_PATH`、`FFPROBE_PATH` 指向对应可执行文件。脚本随机取空闲端口启动 `scripts/serve.mjs`，录制并断言后把 Playwright 原始 webm 留在 `.cache/recordings/`（不入库），用 ffmpeg 转成 H.264 mp4 覆盖 `docs/recordings/ac3-return-flow.mp4`，同时重写 `docs/evidence/ac3-return-recording.log`；时长、字节与 SHA256 以当次实测为准（脚本要求时长 8–20 秒，当前 16.76 秒）。
- **回归复跑**（2026-12-18，干净副本）：`npm test` → `5 passed (8.9s)`，EXIT 0；用例、业务代码、截图与原有 `docs/evidence/*` 未改。

## 验收对照

| AC | 判据 | 机器行（`docs/evidence/ac-summary.log`） | 截图 / 录屏 |
| --- | --- | --- | --- |
| 1 | 8 列 + 5 列名称与本单一致；样例 30 条 | `[AC1] PASS private_cols=8 public_cols=5 private_rows=24 public_rows=6 total=30 fictional=30` | `ac1-private-8cols.png`、`ac1-public-5cols.png` |
| 2 | 私海 80 条时领取置灰并提示 | `[AC2] PASS quota_used=80/80 claim_buttons=6 disabled=6 banner=visible summary=可领取0条 private_rows=80` | `ac2-quota-full.png` |
| 3 | 未选原因不能提交 | `[AC3] PASS unselected_submit=disabled submit_attempt_blocked=yes selected_submit=enabled returned_public_row=G-P01` | `ac3-return-unselected.png`、`ac3-return-selected.png`、`docs/recordings/ac3-return-flow.mp4` |
| 4 | 冲突 / 私海空 / 公海空 / 报错各一帧 | `[AC4] PASS conflict=frame private_empty=frame public_empty=frame error=frame loading=frame shots=5` | `ac4-claim-conflict.png`、`ac4-private-empty.png`、`ac4-public-empty.png`、`ac4-error.png`、`ac4-loading.png` |

补充规则证据：`[RULES] PASS lock_7days=disabled first_follow_24h=shown supervisor_batch=visible filter_source_官网申请=7`，截图 `rule-return-lock-7days.png`、`rule-claim-success-24h.png`、`role-supervisor-batch.png`。

## 功能范围

- **我的线索**：8 个数据列（名称 / 来源 / 意向空间类型 / 意向面积 / 阶段 / 负责人 / 最近跟进时间 / 距回收剩余天数）+ 操作列；筛选来源、阶段、意向空间类型、创建时间区间，支持重置。
- **公海**：5 个数据列（名称 / 来源 / 进入公海原因 / 进入公海时间 / 历史跟进人数）+ 操作列；每行「领取」。
- **规则（虚构数值）**：私海上限 80 条；被退回线索原负责人 7 天内禁领；领取后 24 小时内完成首次跟进；最近跟进 15 天进入回收倒计时。
- **操作**：退回公海（必须选择原因，可填备注）；批量转移（仅主管可见，多选后出现）。
- **7 天锁说明**：规则提示条右侧「查看 7 天锁」打开只读弹窗，展示处于锁定期的线索、原负责人、剩余天数与退回/解锁时间。
- **状态**：正常、私海为空、公海为空、领取冲突（他人先领）、加载中、加载失败、私海已满。

详细交互与状态说明见 [`docs/INTERACTION.md`](docs/INTERACTION.md)。

## 目录结构

```text
app/                    原型静态站点（index.html / styles.css / app.js / data.js）
REQUIREMENT.md          平台需求原文、验收标准与 mock 对接点摘录
scripts/serve.mjs       零依赖静态服务（端口 4312）
scripts/record-return.mjs AC3 录屏脚本（Playwright recordVideo + ffmpeg）
tests/e2e/leads.spec.ts Playwright 验收用例
playwright.config.ts    截图尺寸 1440×1400 @1.5x，locale zh-CN
docs/INTERACTION.md     交互说明
docs/screenshots/       验收截图（13 张）
docs/recordings/         AC3 退回公海录屏（H.264 mp4，16.76 秒）
docs/evidence/          机器可读日志、状态表、JSON 报告
```

## 数据与隐私

- 所有名称、来源、面积、时间均为人造样例，名称统一带「（虚构）」后缀；规则数值 80 / 7 天 / 24 小时 / 15 天为演示配置。
- 数据仅存在浏览器内存，刷新或重置即恢复初始 30 条；无网络请求、无持久化、无真实客户数据。
- 原型时钟固定为 `2026-12-11 20:00`，保证截图与断言可复现。

## 已知限制

- 单页原型，无后端、无登录；角色切换仅用于演示「批量转移」的权限可见性。
- 领取、退回、转移均为内存态 mock，不产生服务端记录。
- 领取冲突为演示场景（公海 G05 被周野抢先），用于可复现地展示冲突提示。
