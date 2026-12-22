# 线索详情页可点击原型（SL-LEAD-DETAIL）

会员空间平台销售工作台「线索详情」页（`/sales/leads/{id}`）的可点击静态 HTML 原型。单文件、零外链、离线可用；覆盖头部信息、5 阶段进度条、跟进记录、带看安排、关联报价单，以及阶段推进的两条硬性限制。所有线索、房源、人员与金额均为虚构示例，不含任何真实企业或个人信息。

## 一、打开方式

1. **直接打开**：双击 `prototype.html`（`file://` 下即可完整运行，无需服务器、无需联网）。
2. **带状态深链**：在文件地址后加 `?state=` 参数，例如 `prototype.html?state=empty`；页内顶部「原型状态台」也可一键切换。
3. 若用静态服务器，请以仓库根目录为站点根，访问相对路径 `prototype.html`。

## 二、状态切换方法

| 状态参数 | 状态台按钮 | 画面内容 |
| --- | --- | --- |
| `normal` | 正常（已联系） | 2 条跟进记录、带看已安排、2 张报价单、推进按钮可用 |
| `empty` | 无跟进记录空态 | 新线索 0 条跟进，推进到「已联系」置灰并给出原因 |
| `viewing_none` | 带看未安排 | 带看卡片空态 + 「安排带看」入口，推进到「已带看」置灰 |
| `loading` | 加载中 | 全屏加载遮罩 + 骨架占位（`aria-busy=true`） |
| `savefail` | 保存失败 | 跟进表单已填内容 + 保存失败错误条（可点保存复现失败） |
| `error` | 页面报错 | 整页错误态（`LEAD-DETAIL-5002` + request_id + 重新加载） |

切换只影响页面状态，不会写入任何后端；`?state=` 与状态台按钮等价。

## 三、目录说明

```text
prototype.html              单文件原型（HTML + CSS + JS 全内联，无外部资源）
INTERACTION.md              交互说明：区域、规则、校验、状态机、接口对接点
package.json                仅 devDependency: playwright（用于自动化测试与取证）
tests/static.test.mjs       静态自检（零依赖）：单文件无外链、阶段/原因/规则文案、密钥形态
tests/interaction.test.mjs  交互自检（Playwright）：AC1–AC4 + 两条推进规则，写 evidence/ac-states.log
scripts/shoot.mjs           逐 AC 截图 + 三状态画板 + MANIFEST（宽高/字节/sha256）
scripts/record-invalid.mjs  录制「标记无效」流程（webm→MP4，ffmpeg 转码）并截 3 张过程图
evidence/                   全部证据：PNG、MP4/GIF、日志、MANIFEST.md
```

## 四、运行与测试

```bash
npm install                    # 只装 playwright（devDependency）
npx playwright install chromium  # 首次需要，下载 Chromium
npm test                       # 全量：静态 8 例 + 交互 7 例
npm run test:static            # 零依赖，仅静态自检（不装任何包即可跑）
npm run evidence               # 重新生成截图、录屏与 MANIFEST（需 ffmpeg 在 PATH）
```

实测（本仓库 `evidence/tests.log`）：静态自检 8 例通过、交互自检 7 例通过，末行 `exit 0`；截图为 1440px 宽视口、`?state=` 深链逐帧拍摄；录屏由 Playwright 录制 webm 后用 ffmpeg 转 H.264 MP4（非页面导出）。

## 五、AC 与证据位置

| AC | 要求 | 证据文件 | 机器可读断言 |
| --- | --- | --- | --- |
| AC1 | 5 个阶段齐全、当前阶段高亮 | `evidence/AC1-progress-bar.png`（整页）、`evidence/AC1-detail-stages.png`（进度条裁切） | `ac-states.log` 前 3 行：阶段数量 5、当前阶段「已联系」、高亮色 rgb(0, 82, 217) |
| AC2 | 未录跟进时「推进到已联系」置灰并显示原因 | `evidence/AC2-disabled-advance.png`（整页）、`evidence/AC2-detail-actionbar.png`（操作区裁切） | `ac-states.log` 第 4–8 行：按钮文案、`disabled=true`、原因原文、补录后可点并能推进 |
| AC3 | 标记无效 4 个原因可见且必须选择（录屏） | `evidence/AC3-invalid-reasons.mp4`（8.8 秒）、`AC3-invalid-reasons.gif`、`AC3-a-invalid-reasons.png`、`AC3-b-required-error.png`、`AC3-c-marked-invalid.png` | `ac-states.log` 第 11–14 行：原因数量 4、未选拦截、未选不生效、选中后状态变为「已标记无效」 |
| AC4 | 无跟进空态 / 带看未安排 / 保存失败 各一帧画板 | `evidence/AC4-states-artboard.png`（三帧并排，2320×1000）、`AC4-a-empty-followups.png`、`AC4-b-viewing-unscheduled.png`、`AC4-c-save-failure.png` | `ac-states.log` 后 5 行：空态块可见且列表 0 条、带看表单隐藏、保存失败条可见且列表不新增、加载与报错态可复现可恢复 |

补充：`evidence/ac-states.log` 是固定字段（AC / 状态项 / 期望值 / 实测值 / PASS / 证据文件）的机器可读日志，由 `tests/interaction.test.mjs` 实跑后写出，不手写；`evidence/MANIFEST.md` 与 `MANIFEST.json` 记录每个证据文件的宽高、字节与 sha256。

## 六、依赖与对接点

- **运行时依赖：无。** 原型不加载任何外部 JS/CSS/字体/图片，不发任何网络请求（含埋点、CDN、字体），断网可用；`tests/interaction.test.mjs` 会断言页面加载期间没有 `file://` 以外的请求。
- **构建依赖：无。** 没有打包、编译或转译步骤，`prototype.html` 就是交付物本身。
- **开发期依赖：playwright（devDependency，仅用于自动化测试与截图/录屏）。** 不参与页面运行。
- **接口对接点（当前全部为本地模拟数据，接真实后端时替换这 6 处）：**

| 原型位置 | 建议接口 | 说明 |
| --- | --- | --- |
| 页面初始化 `baseData()` | `GET /api/v1/sales/leads/{id}` | 返回线索主体、负责人、来源、回收截止时间、首次响应截止时间 |
| 跟进记录列表 + 新增 | `GET/POST /api/v1/sales/leads/{id}/follow-ups` | 方式枚举 `phone/wechat/meeting/showing`，含 `next_follow_up_at` |
| 带看安排卡片 | `POST/PATCH /api/v1/sales/leads/{id}/viewing` | 时间、意向房源、陪同人员、结果枚举 `satisfied/normal/unsatisfied`、反馈 |
| 关联报价单列表 | `GET /api/v1/sales/leads/{id}/quotations` | 金额字段按「分」存整数，页面按「元」显示两位小数 |
| 推进阶段 | `POST /api/v1/sales/leads/{id}/advance` | 服务端必须重复校验两条硬规则，不能只靠前端置灰 |
| 标记无效 / 退回公海 / 转会员 | `POST /api/v1/sales/leads/{id}/invalidate`、`/return-to-pool`、`/convert-member` | 无效原因枚举 4 值且必填；转会员仅 `signed` 阶段 |

- **金额约定**：数据结构里是 `amountFen`（分，整数），渲染时统一 `金额 / 100` 并按元显示两位小数；原型不出现浮点存钱。
- **无跨境数据链路**：不引入任何向境外发送数据的 SDK，没有第三方脚本。

## 七、数据说明

线索、房源、人员、报价编号与金额全部为编造值（如线索「青禾云创」、房源「A 座 3 层 1802」、负责人「林知远」均为虚构），页面右上与页脚都标注「示例数据 · 全部虚构」。原型不含任何真实客户名称、真实个人信息或真实企业数据；不含密钥，任何凭据都不进入页面。

## 八、已知边界

- 原型只做前端交互与状态呈现，不落库、不做权限校验、不发请求；刷新即回到对应 `?state=` 的初始数据。
- 阶段推进的服务端校验、并发锁与操作日志（真实系统里必须有）不在原型范围内，正文与 INTERACTION.md 已标注为对接点。
- 移动端未适配：本页按工作台桌面宽度（≥1366px）设计，1440px 为取证宽度。
