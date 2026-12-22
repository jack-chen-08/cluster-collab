# 训练营申请表单（微信小程序 · 动态题型 + 草稿）

会员空间平台「产业加速训练营」的申请表单页。表单由后端模板驱动渲染，支持 7 种题型、必填校验与首错定位、30 秒自动草稿、截止后只读，提交后进入结果页展示「已提交，等待初审」与 5 阶段进度。

- 技术栈：微信原生小程序 + TypeScript（strict）+ TDesign 小程序组件 `tdesign-miniprogram@1.18.0`
- 单测：vitest（判定逻辑全部抽成不依赖 `wx` 的纯函数）
- 数据：内置 mock 服务，契约与真实 HTTP 实现一致，切换只改一个常量

## 需求覆盖

| 需求 | 实现位置 |
| --- | --- |
| 按 `GET /template` 动态渲染，配置驱动 | `miniprogram/domain/template.ts`、`domain/view-model.ts`、`components/question-field` |
| 文本 / 多行文本（字数计数）| `question-field/index.wxml` + `view-model.ts` 的 `charText` |
| 单选 / 多选（可限制最多选项数）| `reducer.normalizeMultiSelection`、`toggleMultiSelection` |
| 数字 / 日期题型 | `validate.parseNumberText`、`isValidDateText`、`picker` 分支 |
| 附件（pdf/jpg/png/pptx，单个 ≤20MB，最多 5 个，进度，可删）| `domain/file-policy.ts`、`reducer.addPickedFiles`、`setFileProgress`、`removeFileById` |
| 必填标星、提交校验、滚动到首个错误项 | `domain/validate.ts`、`pages/.../apply/index.ts` 的 `onSubmit` / `scrollToField` |
| 顶部申请须知与截止时间、倒计时 | `domain/deadline.ts`、`apply/index.wxml` 的 `hero` |
| 每 30 秒自动保存、离开再存一次 | `domain/autosave.ts` + `onHide` / `onUnload` |
| 重进回填草稿，题型配置变更后容错 | `domain/draft.ts`（`restoreDraft` / `coerceAnswer`）|
| 提交成功进结果页 + 5 阶段进度 | `domain/progress.ts`、`components/stage-bar`、`pages/.../result` |
| 截止后只读并提示「申请已截止」| `domain/deadline.isExpired` + 页面 `readonly` |

## 目录结构

```
miniprogram/
  app.ts / app.json / app.wxss          小程序入口与全局样式
  config/index.ts                       接口开关、mock 时延、草稿间隔
  domain/                               纯函数领域层（不 import wx，全部可单测）
    types.ts         题型与模板/答案类型
    template.ts      模板校验与规范化
    validate.ts      单题/整表校验，按模板顺序返回首错
    reducer.ts       答案归约：输入截断、多选裁剪、附件增删与进度
    file-policy.ts   附件规则判定（类型/大小/数量/重复）
    draft.ts         草稿序列化、恢复与旧数据兼容
    autosave.ts      30 秒自动保存调度器（可注入时钟）
    deadline.ts      截止判定、东八区格式化、倒计时
    progress.ts      5 阶段状态与百分比
    view-model.ts    模板 + 答案 → 视图字段
    dev-params.ts    联调入口参数解析（见下）
  services/                             接口层：mock 与 HTTP 两套实现共用契约
  components/question-field/            题型渲染组件（按 field.type 分支）
  components/stage-bar/                 5 阶段进度条
  pages/academy/bootcamp/apply/         申请表单页
  pages/academy/bootcamp/result/        结果页
tests/                                  13 个 spec、123 个用例
docs/checks/                            验收证据：台账、截图、控制台日志、录屏
scripts/                                证据校验、控制台读取
```

## 本地验证

```bash
npm install
npm test          # vitest run：123 个用例
npm run typecheck # tsc --noEmit，strict
npm run evidence  # 校验 docs/checks 台账、证据文件、用例计数、禁词
npm run verify    # 以上三步串联
```

`npm run evidence` 会逐条检查 `docs/checks/ac-states.log`：字段格式（`AC编号|状态项|期望值|实测值|证据文件`）、期望与实测是否一致、证据文件是否真实存在、AC1/AC2 的 `.mp4` 录屏是否真实存在且体积合理并带 `ftyp` 容器头、每类题型截图是否齐备、台账里的用例数与 `tests/*.spec.ts` 实际 `it()` 数是否一致、仓库文本是否命中禁词。

## 在微信开发者工具里运行

1. 导入本目录（`miniprogramRoot` 为 `miniprogram/`，AppID 使用接口测试号；可在 `project.config.json` 里换成自己的）。
2. 首次导入后执行一次「工具 → 构建 npm」（或用 CLI：`wechatide -c <隔离位> build_npm --project <本目录>`），生成 `miniprogram/miniprogram_npm`。
3. 编译即可进入申请页；`project.config.json` 内置 5 个编译模式：`apply-default`、`apply-partial`、`apply-expired`、`apply-oversize`、`result-pending`。

## 联调入口（截图与取证用）

模拟器里键盘输入与文件选择不可靠，因此页面提供一组**公开、只影响进入页面时初始状态**的查询参数。它们只调用页面自己的方法（`applyDevFill` → 同一份答案、`onSubmit` → 同一套校验与滚动、`handlePickedFiles` → 同一个附件入口），不绕过任何判定逻辑。参数合并成一个 `dev` 字段，逗号分隔，避免 URL 里出现 `&`：

| 取值 | 作用 |
| --- | --- |
| `reset` | 清空本地草稿，便于固定顺序复跑 |
| `fill:partial` | 预填 6 题（留空多选与附件），并按正式链路保存一次草稿 |
| `fill:full` | 预填 8 题，含一个 1.8MB 演示附件 |
| `files:oversize` | 注入一个 25MB 附件，走真实附件判定 |
| `submit` | 进入 600ms 后调用 `onSubmit`，等价于点击「提交申请」 |
| `scroll:620` | 按像素滚动，仅用于截图取景 |
| `expired` | 使用已截止模板 |

示例：

```
pages/academy/bootcamp/apply/index?dev=reset
pages/academy/bootcamp/apply/index?dev=fill:partial
pages/academy/bootcamp/apply/index?dev=fill:partial,submit
pages/academy/bootcamp/apply/index?dev=reset,files:oversize,scroll:1900
pages/academy/bootcamp/apply/index?dev=expired,scroll:1240
```

早期单参数写法（`devFill` / `devFiles` / `devAction` / `devScroll` / `devReset`）仍然兼容，解析逻辑在 `miniprogram/domain/dev-params.ts`，并有 10 个单测覆盖。

## 接口契约

| 接口 | 说明 | mock 行为 |
| --- | --- | --- |
| `GET /template?scenario=` | 取表单模板 | 返回 8 题（覆盖 7 种题型）；`scenario=expired` 返回已截止模板 |
| `PUT /draft` | 保存草稿 | 记录草稿体，回传 `savedAt` |
| `POST /submissions` | 提交申请 | 生成 `mock-sub-N`，清空草稿 |
| `GET /submissions/{id}` | 查询结果 | 返回该编号的状态与提交时间 |

真实实现见 `miniprogram/services/http.ts`（`wx.request` 适配在 `wx-request.ts`），与 mock 完全同契约。`miniprogram/config/index.ts` 的 `API_BASE_URL` 留空时使用 mock，填上地址即切到真实接口。

## 验收证据

证据分三层，全部可离线复算：

1. **台账** `docs/checks/ac-states.log` —— 每行 `AC编号|状态项|期望值|实测值|证据文件`，由 `npm run evidence` 校验。
2. **截图** `docs/checks/screenshots/` —— 微信开发者工具模拟器实际截图（440×951 JPEG）。
3. **控制台日志** `docs/checks/logs/` —— `get_simulator_console` 读出的原文，含 `[page]` / `[draft]` / `[AC1]` / `[AC3]` / `[submit]` 标记行。
4. **录屏** `docs/checks/recordings/` —— AC1 首错滚动与 AC2 草稿回填两段 16 秒 mp4（模拟器逐帧截图合成，采集方式与起止画面见 `docs/checks/EVIDENCE.md`，实时抓屏失败记录见 `docs/checks/recording-attempt.log`）。

| 验收标准 | 证据 | 断言要点 |
| --- | --- | --- |
| 5 种题型各有截图 | `screenshots/01-apply-default.jpg`（文本）、`02-apply-scroll-620.jpg`（多行文本、单选、多选）、`03-apply-scroll-1240.jpg`（数字、日期、附件）| 页面按 `field.type` 渲染出 7 种题型，5 种必考题型均可见 |
| 必填缺失时滚动到首个错误项 | `recordings/rec1-scroll-first-error.mp4`、`screenshots/06-apply-submit-scroll-error.jpg`、`logs/06-apply-submit-scroll-error.log` | `errors=2 first=q_resources`；`scroll-first-error {"targetTop":1061,"fromTop":0,"scrolled":true}`；截图停在第 5 题，红框 + 「请选择「希望对接的资源（最多 3 项）」」 |
| 填一半退出再进入草稿回填 | `recordings/rec2-draft-restore.mp4`、`screenshots/04-apply-partial-filled.jpg`、`05-apply-draft-restored.jpg`、`logs/05-apply-draft-restored.log` | 保存时 `answered=6/8`；重新进入 `reason=restored restored=6`，页面「已填写 6/8」与答案齐备 |
| 25MB 文件提示超限且不上传 | `screenshots/07-apply-oversize-reject.jpg`、`logs/07-apply-oversize-reject.log` | `code=too_large size=26214400 message=文件大小 25.0 MB，超出单个上限 20 MB attached=0`；页面内联提示且附件列表仍为空 |
| 截止后只读 | `screenshots/08-apply-expired-readonly.jpg`、`09-apply-expired-bottom.jpg`、`logs/08-apply-expired-readonly.log` | `expired=true readonly=true`；顶部横幅「申请已截止」，底部「申请已截止，表单为只读状态」，提交按钮不存在 |

结果页（提交成功）另有 `screenshots/10-result-after-submit.jpg`：`已提交，等待初审`、`mock-sub-1`、5 阶段进度条停在「初审中 30%」。

## 证据复跑

```bash
# 1. 单测 + 类型 + 台账校验
npm run verify

# 2. 逐状态截图（Windows，需本机微信开发者工具已登录）
$env:USERPROFILE="C:/Users/Administrator"
wechatide -c dsh-3 simulator_open_page --project <本目录> --page pages/academy/bootcamp/apply/index --query "dev=reset"
wechatide -c dsh-3 simulator_screenshot --project <本目录> --path docs/checks/screenshots/01-apply-default.jpg

# 3. 读回控制台日志（脚本只做解码与行过滤）
node scripts/read-console.mjs --project <本目录> --pattern "draft|page|AC|submit" 
```

其余状态的入口见「联调入口」表；每个状态的截图与控制台日志在 `ac-states.log` 里逐条对应。

## 已知限制（如实说明）

- 录屏是**模拟器逐帧截图合成**（每帧 2 秒、共 16 秒），不是实时屏幕录制：实时抓屏试过 gdigrab（抓取区域超出桌面 / 抓到无关窗口）、PrintWindow（DWM 缓存帧不刷新，连续 30 帧字节完全相同）、BitBlt（抓到桌面合成结果含无关窗口）三种方式均失败，真实命令与输出见 `docs/checks/recording-attempt.log`；成片时长不代表真实耗时，状态顺序与画面内状态栏时钟一致。
- 模拟器内键盘输入、`chooseMessageFile` 不稳定，因此上述 `dev` 入口用于造初始状态；真实选择文件、真实输入仍走同一个 `handlePickedFiles` / `onFieldChange`。
- 附件上传为**本地进度模拟**（`startMockUpload` 每 120ms 推进 20%），没有真实对象存储；`PUT /draft`、`POST /submissions` 默认走 mock。
- 未接入真实后端与鉴权；错误分支（HTTP 非 2xx）只由单测覆盖 `services/http.ts`，页面侧仅做 toast 兜底。
- 倒计时与截止时间按东八区展示，固定 UTC+8，不随设备时区变化。
- 演示数据（「林一舟」「青禾空间服务」等）为虚构占位内容，不含任何真实个人信息或客户名称。

## 许可

本仓库为交付演示工程，可自由查看与复跑；示例数据均为虚构。
