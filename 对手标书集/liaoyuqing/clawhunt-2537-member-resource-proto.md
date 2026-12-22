# 会员空间平台 · 资源详情与对接申请可点击原型（工单 2537）

微信小程序 `pages/resource/detail` 与「对接申请 → 员工审核 → 对方确认 → 已约见」流程的静态 HTML 可点击原型，共 **15 帧 375×812 画板** + 21 张截图。
无需构建、无需联网、无后端：双击 `index.html` 即可在浏览器中浏览全部画板并点击跳转。全部数据虚构，页面不含任何真实企业或个人信息。

> 依赖分两层，互不冲突：**查看原型零依赖**（任意现代浏览器，离线可开）；**复核脚本**（`tools/` 下的生成、截图、断言）才需要 Node 与 Python + Playwright，且完全可选。

## 运行

### 直接浏览（零依赖）

```
打开 index.html              # 画板总览，iframe 并排 15 帧
打开 frames/detail-other.html  # 单帧，可点击跳转
```

预期输出：总览页显示 15 个画板卡片，每张可「单独打开」；单帧页显示 375×812 设备外壳，底部操作条。

### 重新生成与自测（需要 Node 与 Python）

```bash
node tools/build-frames.mjs    # 由 js/app.js 的数据生成 frames/*.html 与 index.html
python tools/shots.py          # Playwright(Chromium) 逐帧截图到 assets/shots/
python tools/verify.py         # 逐条 AC 的 DOM 断言，退出码 0 表示全部通过
```

依赖版本（本机实测）：Node v26.13.1、Python 3.x + Playwright（Chromium，随 `python -m playwright install chromium` 安装）。生成与截图脚本只用于复核，**不是**查看原型的必要条件。

## 画板清单

| 编号 | 文件 | 场景 | AC |
| --- | --- | --- | --- |
| F01 | `frames/detail-other.html` | 他人资源默认态，底部「我感兴趣，申请对接」 | AC1 AC4 |
| F02 | `frames/detail-applied.html` | 已申请态，底部禁用「已申请」 | AC1 AC4 |
| F03 | `frames/detail-owner.html` | 本人发布，底部「编辑」「下架」 | AC1 AC4 |
| F04 | `frames/detail-fav.html` | 收藏选中态 | AC1 |
| F05 | `frames/detail-offline.html` | 资源已下架 | 状态 |
| F06 | `frames/detail-expired.html` | 资源已过期 | 状态 |
| F07 | `frames/detail-skeleton.html` | 加载中骨架屏 | 状态 |
| F08 | `frames/detail-error.html` | 网络异常 | 状态 |
| F09 | `frames/apply-empty.html` | 申请表单空态 | AC2 |
| F10 | `frames/apply-validation.html` | 意向说明 13 字（<20）校验提示 | AC2 |
| F11 | `frames/apply-fail.html` | 提交失败保留输入 | 状态 |
| F12 | `frames/progress-submitted.html` | 已提交，员工审核中 | AC3 |
| F13 | `frames/progress-normal.html` | 对接中，对方确认 | AC3 |
| F14 | `frames/progress-rejected.html` | 对方确认被拒 + 原因 | AC3 |
| F15 | `frames/org-home.html` | 企业主页占位 | AC4 |

机器可读清单：`frames/manifest.json`。

## 逐条测试与预期输出

### 一条命令跑完

```bash
$ python tools/verify.py
assertions 58 fail 0
$ echo $?
0
```

完整的逐条对照在 `docs/checks/ac-frames.log`，字段为「AC编号｜画板项｜期望值｜实测值｜证据文件｜结果」，58 行全部 PASS。切分到 AC 的口径：

| AC | 断言数 | 关键断言 |
| --- | --- | --- |
| AC1 | 7 | 三种底部按钮文案分别为「我感兴趣，申请对接」「已申请」「编辑\|下架」；三者两两不同；已申请禁用；收藏按钮存在 |
| 详情页必备项 | 12 | 类型角标、标题、企业卡片、认证标识、四个区块、相似资源 3 条、附件 2 条、企业卡片跳转、相似资源同为「供应链资源」 |
| AC2 | 12 | 空态 0/300；**19 字（差 1 字）**触发提示；计数器与提示文案一致；红框生效；停在当前页；空表单点提交按钮可点且真实跳转到校验画板（Playwright 实际 click，落点 `apply-validation.html`）；20 字边界判通过 |
| AC3 | 8 | 三张进度画板的节点顺序均为「已提交→员工审核→对方确认→已约见」；被拒节点标签、拒绝原因区块、原因字数 >10、正常进度无拒绝区块 |
| AC4 | 15 | 9 个页面在手机号 / 座机 / 邮箱 / 显式联系方式四类正则下均「无命中」；详情页声明统一由员工撮合 |
| 状态 | 9 | 已下架、已过期、骨架屏、加载中禁用、网络异常重试、提交失败保留输入 |

### 手工复现（不依赖脚本）

| 步骤 | 操作 | 预期 |
| --- | --- | --- |
| 1 | 打开 `frames/detail-other.html` | 底部按钮为「我感兴趣，申请对接」，点击进入 `apply-empty.html` |
| 2 | 打开 `frames/apply-empty.html`，**不填任何内容**直接点底部「提交对接申请」 | 浏览器跳转到 `frames/apply-validation.html`：红框 + 「至少 20 字」提示 + 计数器 `19 / 300`，不进入进度页。这是原型内的页面导航，且 `tools/verify.py` 用 Playwright 真实点击并断言落点，不是静态死链 |
| 3 | 打开 `frames/detail-applied.html` | 底部按钮为灰色「已申请」且不可点击 |
| 4 | 打开 `frames/detail-owner.html` | 底部为「编辑」「下架」，没有申请入口 |
| 5 | 打开 `frames/progress-rejected.html` | 四节点齐全，第 3 节点红色「已拒绝」并附拒绝原因 |
| 6 | 在任一详情页搜索「1[3-9]」开头的 11 位数字 | 无结果（页面不含手机号） |

## 截图与证据

- `assets/shots/F01..F15-*.png`：15 帧画板截图（deviceScaleFactor=2）。
- `assets/shots/F0x-*-bottom.png`：6 张详情类画板的滚动到底部补充截图，用于证明有效期、附件占位、相似资源 3 条等下半页元素。
- `assets/overview.png`：总览页整页截图。
- `docs/checks/ac-frames.log` / `ac-frames.json`：58 条 AC 断言实测。
- `docs/checks/frames-log.txt` / `frames-log.json`：21 张截图的文件大小、sha256 前 16 位、页面标题与正文字符数，由 `tools/shots.py` 现算。

## 对接点（与后端联调时需替换的 mock）

原型中所有数据来自 `js/app.js` 顶部常量，真实实现时按下表替换：

| 原型位置 | 真实接口（建议） | 说明 |
| --- | --- | --- |
| 详情页资源数据 | `GET /api/v1/resources/{id}` | 返回类型、标题、发布企业、描述、合作方式、有效期、附件、相似资源 id 列表 |
| 企业卡片跳转 | 企业主页路由（占位页 `frames/org-home.html`） | 需返回认证状态与在架资源 |
| 底部按钮三态 | 详情接口返回 `self_org_id`、`my_application`（含 `applied_at`）、`status` | 前端据此计算：本人发布 → 编辑/下架；30 天内有申请 → 已申请；下架/过期 → 对应禁用态 |
| 申请表单提交 | `POST /api/v1/resources/{id}/applications` | 服务端必须二次校验 20—300 字与 30 天唯一性，不能只靠前端 |
| 30 天唯一性 | 服务端唯一约束 `(org_id, resource_id, applied_at 落在 30 天内)` | 前端只展示，服务端兜底 |
| 进度页 | `GET /api/v1/applications/{id}/progress` | 返回 4 个节点状态与 `reject_reason` |
| 期望联系方式 | 枚举 `in_app_message` / `staff_arranged` | 不采集手机号，避免绕过员工撮合 |

## 已知边界（如实说明）

1. 这是**静态原型**，不含真实后端、不发请求、不做持久化；刷新后状态回到初始值。
2. 「提交成功 → 进度页」在原型中是页面跳转；真实的 30 天唯一性、字数校验必须由服务端再校验一次。
3. 「编辑」「下架」「联系会员顾问」「上传附件」「关注企业」以轻提示或可视占位呈现，未实现真实表单。
4. 未做微信小程序真机/模拟器编译：本单交付物要求的是静态 HTML 原型，不是可运行小程序包，因此没有 `.wxss` / `.wxml` 产物。
5. 相似资源为运营人工配置，原型中固定 3 条同分类资源，不含推荐算法。