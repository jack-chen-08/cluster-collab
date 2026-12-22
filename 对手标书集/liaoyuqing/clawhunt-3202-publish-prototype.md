# 会员空间平台 · 发布动态原型（S1-PROTO-030）

会员小程序「发布分流弹层 + 发布动态页（pages/feed/publish）」的可点击静态原型。纯 HTML/CSS/原生 JS，**零 npm 运行时依赖**，双击即可在 Chrome / Edge 打开，file:// 下无需起服务。全部示例内容为虚构测试数据，不含真实企业、个人信息、密钥或任何网络地址。

- 页面：14 个 HTML（12 个主画板 = 4 个页面 + 8 个状态帧，另 2 个独立弹层页），`proto/publish/pages.json` 与 `.html` 一一对应
- 核心断言：`node tools/check.mjs --all` → **TOTAL 101 · PASS 101 · FAIL 0 · EXIT 0**（只依赖 Node，见「二、依赖与运行」）
- 可选浏览器复核：`python tools/capture.py` → **TOTAL 60 · PASS 60 · FAIL 0 · EXIT 0**，22 张真实截图
- 数据：`assets/mock-publish.json`（话题、图片样例、敏感词样例、文案）
- 规则：`assets/publish-core.js`（浏览器与 Node 共用的同一份规则实现）
- AC1 真实浏览器录屏：`python tools/record-flow.py` → `docs/evidence/publish-sheet-flow.webm`（Playwright recordVideo 原始录屏，420×900 VP9 约 9.28 秒）与 `.mp4`（同一录屏 H.264 放大 2 倍便于查看），断言日志 `docs/checks/record-flow.log`（TOTAL 14 · PASS 14 · FAIL 0 · EXIT 0）

## 一、目录

| 路径 | 说明 |
| --- | --- |
| `proto/publish/sheet.html` | 画板 01 发布分流弹层（3 个选项 + 取消） |
| `proto/publish/publish.html` | 画板 02 发布动态编辑页（正文/图片/话题/可见范围/身份/提交/草稿） |
| `proto/publish/resource-supply.html` | 画板 03 发布供给资源（占位页） |
| `proto/publish/resource-demand.html` | 画板 04 发布需求资源（占位页） |
| `proto/publish/state-empty-body.html` | 画板 05 正文为空 · 发布置灰 |
| `proto/publish/state-upload-fail.html` | 画板 06 图片上传失败 · 单张重试 |
| `proto/publish/state-submit-fail.html` | 画板 07 提交失败 · 内容保留 |
| `proto/publish/state-draft-dialog.html` | 画板 08 退出编辑 · 草稿询问 |
| `proto/publish/state-network.html` | 画板 09 网络异常 · 重试 |
| `proto/publish/state-submitted.html` | 画板 12 提交成功 · 「已提交，审核通过后可见」（审核中） |
| `proto/publish/state-identity-disabled.html` | 画板 13 企业身份不可用 · 置灰 + 原因 + 去认证 |
| `proto/publish/state-identity-authorized.html` | 画板 14 企业身份已授权 · 个人/企业可切换并以企业身份发布（演示态） |
| `proto/publish/modal-sensitive.html` | 画板 10 敏感词提示 · 高亮位置（2 处 mark） |
| `proto/publish/modal-draft.html` | 画板 11 草稿弹层（保存草稿 / 放弃） |
| `proto/publish/pages.json` | 页面清单：id、文件、类型（page/state/modal）、锚点、对应 AC |
| `assets/publish.css` | 共享样式（390×844 手机框，无外部字体/CDN） |
| `assets/publish-core.js` | 规则层：计数、边界、图片上限/大小、排序、话题上限、敏感词区间 |
| `assets/publish-app.js` | 交互层：输入、上传模拟、指针拖动排序、提交、草稿弹窗、分流弹层 |
| `assets/mock-publish.json` | 唯一数据源（8 个话题、9 张图片样例、敏感词样例等） |
| `tools/build-pages.mjs` | 从 mock 生成 14 个页面与 pages.json（--check 只比对不写，漂移为 0） |
| `tools/check.mjs` | 断言脚本（零依赖，Node 内置 + publish-core） |
| `tools/verify-file-protocol.mjs` | file:// 直开自验证：真实 Chromium + DevTools 协议逐页采集 console/pageerror/requestfailed/远程请求 |
| `tools/capture.py` | Playwright(chromium) 真实浏览器复核与截图 |
| `tools/record-flow.py` | AC1 真实浏览器录屏（Playwright recordVideo，可选 C 档；可选 ffmpeg 转码 mp4） |
| `screenshots/` | 22 张真实渲染截图（名称见下） |
| `docs/checks/` | 实跑日志：check-all.log / check-groups.log / browser-check.log / file-protocol.log / record-flow.log |
| `docs/evidence/` | `publish-sheet-flow.webm`（原始录屏）、`publish-sheet-flow.mp4`（同录屏转码放大版）、`README.md`（录屏说明与复跑命令）、`ac-evidence.md`（AC → 命令 → 日志行 → 截图 对照） |

## 二、依赖与运行（按档可选，核心零依赖）

| 档位 | 命令 | 需要什么 | 不满足时 |
| --- | --- | --- | --- |
| **核心（验收主路径）** | `node tools/check.mjs --all` | Node 18+（只用 fs/path/url 等内置模块） | —— 这一档不装 npm 包、不联网、不需要浏览器 |
| 可选 A：真实浏览器截图 + DOM 复核 | `python tools/capture.py` | Python 3.11 + playwright + chromium | 跳过即可，不影响核心校验；仓库已入库 22 张截图与 `docs/checks/browser-check.log` |
| 可选 B：file:// 直开自证 | `node tools/verify-file-protocol.mjs` | Node 22+（内置 WebSocket）+ 本地 Chromium/Chrome/Edge | 打印 SKIP 并以退出码 3 结束（不算失败）；仓库已入库 `docs/checks/file-protocol.log` |
| 可选 C：AC1 真实浏览器录屏 | `python tools/record-flow.py` | Python 3.11 + playwright + chromium；ffmpeg/ffprobe 可选（有则多产一份 mp4 放大版并记时长/分辨率） | 跳过即可，不影响核心校验与截图；仓库已入库 `docs/evidence/publish-sheet-flow.webm`、`.mp4` 与 `docs/checks/record-flow.log` |

**零构建**：不需要 `npm install`、不需要打包步骤。HTML 由 `tools/build-pages.mjs` 从 `assets/mock-publish.json` + `assets/publish-core.js` 生成，生成结果已全部入库；改数据后运行 `node tools/build-pages.mjs` 重生成，`node tools/build-pages.mjs --check` 只比对不写（实测 `pages=14 drift=0`）。

**直接打开（推荐）**：双击 `proto/publish/sheet.html`，Chrome / Edge / Firefox 均可。页面是 390×844 的手机框画板，每个画板顶部有一行画板编号与文件名，便于对照截图。

file:// 直开之所以成立：页面只用同目录相对路径的 <link rel="stylesheet"> 与 <script src>，没有 fetch/XHR、没有模块导入，也没有 CDN、第三方 SDK、统计脚本、远程字体或远程图片。实跑证据（`docs/checks/file-protocol.log`）：

```text
[PASS] file:// proto/publish/sheet.html  console_errors=0 console_warnings=0 pageerrors=0 requestfailed=0 requests=4(document+css1+js2) remote_requests=0
...
[PASS] file:// proto/publish/state-identity-disabled.html  console_errors=0 ... remote_requests=0
TOTAL 14 · PASS 14 · FAIL 0 · EXIT 0
```

只有在要跑可选 A / B / C 时才需要装依赖（A/C 共用 Playwright，B 用本机 Chromium）：

```bash
python -m pip install playwright
python -m playwright install chromium
# 可选 B 也可复用本机浏览器：
$env:CHROME_PATH = "C:\Program Files\Google\Chrome\Application\chrome.exe"
```

可选静态服务（仅影响 URL 形态，行为一致，作为兜底）：

```bash
python -m http.server 8000 --directory proto/publish
# 打开 http://<host>:8000/sheet.html
```

## 三、测试

规则断言（零依赖，Node 18+）：

```bash
node tools/check.mjs --all
```

实测输出（`docs/checks/check-all.log`，101 条全部 PASS，节选）：

```text
-[PASS] pages :: pages.json 与磁盘 HTML 一一对应（差集为 0）  ->  disk=14 listed=14
[PASS] sheet :: 两类资源分别跳不同占位页（且首项去编辑页）  ->  hrefs=publish.html|resource-supply.html|resource-demand.html
[PASS] body :: 4 个字符：canPublish=false（按钮置灰）  ->  len=4 canPublish=false
[PASS] body :: 5 个字符：canPublish=true（按钮可用）  ->  len=5 canPublish=true
[PASS] images :: 10.0MB 恰好通过（边界含等于）  ->  10.0MB -> ok=true
[PASS] images :: 10.1MB 被拒且提示带文件名  ->  IMG_1010.jpg 超过 10MB，请压缩后重试
[PASS] sensitive :: 区间与人工逐字计数一致 [[14,16],[32,34]]  ->  actual=[[14,16],[32,34]]
[PASS] sensitive :: 高亮标注的字符起点与区间一致（15/33）  ->  starts=15,33
-[PASS] states :: 八帧 data-state 与期望集合对称差为 0  ->  states=draft-dialog,empty-body,identity-authorized,identity-disabled,network,submit-fail,submitted,upload-fail
[PASS] states :: 提交失败：正文长度 == mock 原文长度（内容保留）  ->  mock=34
TOTAL 101 · PASS 101 · FAIL 0 · EXIT 0
```

按分组单跑（对应提案里的判据命令）：

```bash
node tools/check.mjs --pages   # 页面清单与一一对应
node tools/check.mjs --sheet   # 分流 3 项与 2 个跳转
node tools/check.mjs --body    # 4/5/1000/1001 边界
node tools/check.mjs --images  # 9 张、10MB、进度、排序、删除
node tools/check.mjs --topics  # 话题 8 选 3、可见范围 3、身份 2
node tools/check.mjs --sensitive
node tools/check.mjs --states
node tools/check.mjs --identity  # 画板 14 已授权演示态（授权账号/默认个人/切换/企业身份发布）
node tools/check.mjs --wiring
node tools/check.mjs --hygiene
node tools/check.mjs --evidence  # AC1 录屏文件 + record-flow.log + 授权演示态截图 + evidence README
```

file:// 直开自验证（可选，零 npm 依赖，用本机 Chromium / Chrome / Edge 的 DevTools 协议逐页加载 14 个 HTML）：

```bash
node tools/verify-file-protocol.mjs
```

实测输出（docs/checks/file-protocol.log）：14 页全部 console_errors=0 pageerrors=0 requestfailed=0 remote_requests=0，
每页 requests=4(document+css1+js2) 全部来自同目录文件；sheet 页跑弹层开合、publish 页跑输入计数、三个图片页跑指针拖动、state-submitted 校验成功文案、state-identity-disabled 校验点击置灰项无效、state-identity-authorized 校验个人→企业切换、按钮文案与成功弹层中的企业身份回显。

浏览器真实复核与截图（可选 A，需要 Python 3.11 + playwright + chromium；本仓库 22 张截图即由它产生）：

```bash
python tools/capture.py
```

实测输出（`docs/checks/browser-check.log`，节选）：

```text
[PASS] 01 分流弹层默认打开  ->  sheet visible
[PASS] 12 输入 4 字计数 4/1000  ->  4/1000
[PASS] 13 4 字时按钮仍置灰  ->  disabled=true
[PASS] 16 第 5 个字后按钮可用  ->  enabled=true
[PASS] 22 拖动第 1 张到第 3 位后顺序真实改变  ->  after=IMG_1002>IMG_1003>IMG_1001>IMG_1004
[PASS] 37 点重试后该项转为完成（9/9）  ->  done=9
[PASS] 40 重新提交后出现审核提示且正文未被清空  ->  len=34
[PASS] 43 提交成功画板：data-state=submitted 且文案可见  ->  notice visible
[PASS] 47 点击置灰企业身份无效，仍为个人身份  ->  unchanged
[PASS] 48 已授权画板：data-state=identity-authorized，个人默认选中且企业身份可点  ->  personal selected, enterprise enabled
[PASS] 49 已授权画板：展示授权账号「云栖智造」、已授权徽标与授权说明  ->  account=云栖智造 badge=已授权
[PASS] 50 已授权画板：点企业身份后切换成功，状态文案与发布按钮同步  ->  status=当前以企业身份发布：云栖智造 label=以企业身份发布
[PASS] 51 以企业身份发布：出现「已提交，审核通过后可见」并回显发布身份  ->  published=企业身份 · 云栖智造（已授权）
[PASS] 52 敏感词画板：两处高亮且位置为 15/33  ->  marks=第一@15|顶级@33
[PASS] 56 全流程无未捕获 JS 异常  ->  pageerrors=0
TOTAL 60 · PASS 60 · FAIL 0 · EXIT 0
```

AC1 真实浏览器录屏（可选 C，与截图同一 Playwright + Chromium；本仓库的 webm/mp4 即由它产生）：

```bash
python tools/record-flow.py
```

实测输出（`docs/checks/record-flow.log`，节选）：

```text
[PASS] 04 点底部「发布」唤起弹层，三个选项可见  ->  items=发布动态|发布供给资源|发布需求资源
[PASS] 07 点「发布供给资源」进入 resource-supply.html 占位页  ->  url=resource-supply.html placeholder=visible rows=6
[PASS] 08 浏览器返回 sheet.html  ->  url=sheet.html
[PASS] 09 返回后分流弹层可见（如未恢复则再次点「发布」唤起）  ->  sheet visible
[PASS] 10 点「发布需求资源」进入 resource-demand.html 占位页  ->  url=resource-demand.html placeholder=visible rows=6
[PASS] 14 录屏文件已由 Playwright 保存为 WebM（EBML 头、非空）  ->  file=docs/evidence/publish-sheet-flow.webm bytes=708564 magic=1a45dfa3
TOTAL 14 PASS 14 FAIL 0 EXIT 0
```

录屏：`docs/evidence/publish-sheet-flow.webm`（Playwright recordVideo 原始输出：420×900、VP9、9.28 秒、708,564 字节）；`docs/evidence/publish-sheet-flow.mp4`（同一录屏转码：H.264、等比放大 2 倍到 840×1800、9.28 秒、621,021 字节、未剪辑未配音）。流程：sheet.html 先「取消」→ 点底部「发布」再次唤起（三项可见）→「发布供给资源」→ resource-supply.html → 浏览器返回 →「发布需求资源」→ resource-demand.html → 返回；详细步骤与复跑说明见 `docs/evidence/README.md`。

截图（`screenshots/`，22 张）：01-sheet、02-publish、03-resource-supply、04-resource-demand、05-state-empty-body、06-state-upload-fail、07-state-submit-fail、08-state-draft-dialog、09-state-network、10-modal-sensitive、11-modal-draft、12-body-4-disabled、13-body-5-enabled、14-images-9、15-reorder-after-drag、16-submitted-review、17-draft-dialog-live、18-upload-retry-ok、**19-state-submitted（画板 12：已提交，审核通过后可见）**、**20-state-identity-disabled（画板 13：企业身份置灰 + 原因 + 去认证）**、**21-state-identity-authorized（画板 14：个人默认选中 → 点企业身份后已授权态）**、**22-identity-authorized-submitted（画板 14：以企业身份发布成功弹层，回显「发布身份：企业身份 · 云栖智造（已授权）」）**。

## 四、规则口径

| 规则 | 口径 | 实现位置 |
| --- | --- | --- |
| 正文 | 5–1000 字，按 Unicode 码点计（中文 1 字、单个 emoji 1 字）；<5 发布置灰；>1000 截断并提示 | `publish-core.js` 的 charCount/validateBody/clampBody，`publish-app.js` 的 syncBody |
| 图片 | 最多 9 张；单张 ≤ 10MB（10.0MB 通过、10.1MB 拒绝并回显文件名）；显示 0/45/100 进度；可拖动排序、可删除、失败单张重试 | checkImageSize/canAddImage/moveItem + pointerdown/move/up |
| 话题 | 运营配置 8 个，最多选 3 个，满 3 后其余 5 个置灰，选第 4 个无效 | toggleTopic |
| 可见范围 | 全部认证会员 / 仅本楼层 / 仅关注我的企业，默认第一项 | `mock-publish.json` + 单选 |
| 身份 | 个人 / 企业；**未授权**时企业项置灰不可点，常驻原因「企业认证未通过，暂不可用企业身份发布」+「去认证」（画板 13 固定帧；`publish.html` 仍为未授权默认）；**已授权演示态**（画板 14）：企业管理员授权后企业项可点，从个人切换为企业后状态区变「当前以企业身份发布：云栖智造」、底部按钮变「以企业身份发布」、提交成功弹层显示「发布身份：企业身份 · 云栖智造（已授权）」；授权账号「云栖智造（企业管理员，成员编号 ENT-0001）」，数据来自 mock 的 `identityAuthorized` | `identityAuthorized` + `syncIdentity()` + 画板 14 |
| 敏感词 | 提示「内容包含不适宜词语，请修改后提交」，并按字符位置 mark 高亮（示例第 15-16、33-34 字） | findSensitive/markSegments |
| 提交 | 成功页显示「已提交，审核通过后可见」，附「查看我的动态（审核中）」与「继续发布」（画板 12 固定帧）；在已授权画板 14 以企业身份提交时，成功弹层额外回显「发布身份：企业身份 · 云栖智造（已授权）」 | data-submit-success / data-submit-identity / state-submitted.html |
| 退出 | 正文非空时先询问「保存草稿 / 放弃」（画板 08），保存后 toast「草稿已保存」 | data-draft-dialog |

## 五、接真实接口的替换点

原型不发任何请求，数据与规则集中在两处：

1. `assets/mock-publish.json` → 换成 GET /topics、GET /publish/config（话题、可见范围、上限、文案）。
2. `assets/publish-core.js` 的 findSensitive → 换成服务端 POST /publish/check-text 返回区间；`publish-app.js` 里上传/提交/草稿三处 setTimeout 模拟 → 换成真实上传（分片进度回调）、POST /feed/posts、PUT /drafts。
3. 资源占位页只固定入口与字段骨架，表单提交与类目字典由资源对接模块工单提供。

## 六、边界

- 无后端：图片上传、提交、草稿、网络异常均为前端状态演示（进度条与重试是真实 DOM 状态变化）。
- 敏感词只按 `mock-publish.json` 的样例词表定位，不含词库与匹配策略（运营后台职责）。
- 资源发布只做占位页，不含表单校验与提交。
- 不含审核后台与审核流。
- 截图由 Playwright 真实渲染产生，未使用手绘或合成图；AC1 录屏由 Playwright recordVideo 真实录制（mp4 仅对同段 webm 做等比放大转码，无剪辑、无合成、无配音），测试脚本 `tools/record-flow.py` 已入库。
- 截图脚本、录屏脚本（Playwright）与 file:// 自证脚本（本地 Chromium）属可选复核，验收主路径只需要 Node；三者缺失时以仓库内已入库日志、截图与录屏为准。
