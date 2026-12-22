# 会员空间平台 · 资源地图原型（#3183 / S1-PROTO-026）

> `pages/resource/map` 的可点击原型：**产业链（产业带分区）视图** 与 **楼层分布视图** 双视图切换，含企业气泡、底部详情卡片、产业带筛选、关键词搜索、图例，以及访客态 / 空态 / 加载中 / 加载失败降级 / 网络异常五种状态。
> **全部企业、产业带、楼层、资源数均为虚构数据**，不含任何客户名称与真实个人信息。

![产业链视图](docs/screenshots/shot-ac1-chain-view.png)

## 1. 技术形态

| 项 | 说明 |
| --- | --- |
| 形态 | 纯静态单页原型：`index.html` + `assets/{data,styles,app}.js/css`，**零构建、零框架、零网络请求** |
| 为什么不用 React | 需求允许静态 HTML；本单验收全部是界面状态与截图，构建链越短复现越稳（团队工程规范仍是 React + TS + TDesign，正式实现时按 `docs/api-contract.md` 对接即可） |
| 画板尺寸 | 390 × 844（iPhone 14 逻辑像素），画板右侧为「状态演示」面板，**不属于小程序界面** |
| 数据来源 | `assets/data.js` 内置 mock，结构与 `GET /api/v1/sites/{siteId}/resource-map` 响应一致 |
| 浏览器要求 | Chromium 内核（本机 Microsoft Edge 158），使用 ES2020 语法，无 polyfill |

## 2. 依赖与运行环境（本机实测）

| 依赖 | 实测版本 / 路径 | 说明 |
| --- | --- | --- |
| OS | Windows（本机开发机） | 无系统级依赖 |
| Node.js | **v26.13.1** | 仅测试脚本使用，原型本身不需要 Node |
| npm | **11.20.0** | 安装 playwright-core 用 |
| playwright-core | **1.66.0** | 测试依赖；**不下载浏览器**，复用本机 Edge |
| Microsoft Edge | **158.0.4370.61**（`C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe`） | Playwright 以 `channel: 'msedge'` 启动 |
| 后端 / 数据库 / 网络 | 无 | 原型不依赖 FastAPI、PostgreSQL、Redis，也不发起任何外部请求 |

## 3. 运行方式

### 3.1 直接查看原型（推荐）

```bash
# Windows
start index.html
# 或在仓库根目录起一个静态服务（可选，两种方式界面一致）
npx --yes serve . -l 4173   # 然后访问 http://localhost:4173/index.html
```

预期结果：出现 390×844 手机画板，标题「资源地图」，默认「产业链视图」，5 个产业带分区内共 16 个企业气泡，右侧演示面板可切换状态与身份。

### 3.2 跑自动化验收测试

```bash
npm install          # 只装 playwright-core@1.66.0，不下载浏览器
npm test             # 等价 node tests/prototype.test.mjs
```

预期输出（真实运行结尾，EXIT=0）：

```text
PASS | RUNTIME | 页面 JS 错误数 | 期望 0 | 实测 0 | docs/screenshots/shot-filter-biotech.png
------------------------------------------------------------
用例/断言: 65 项 · 通过 65 · 失败 0
截图: 11 张（docs/screenshots/）
RESULT: PASS
```

测试会**重新生成** 11 张截图与 3 份证据文件（`docs/checks/ac-states.log`、`docs/checks/measurements.json`、`docs/checks/test-run.log`），失败时 `exit 1`。

> Windows PowerShell 读日志请加 `-Encoding utf8`（文件是 UTF-8，无 BOM）：`Get-Content docs\checks\test-run.log -Encoding utf8 -Tail 20`。

## 4. 目录结构

```text
.\
├─ index.html                  单页原型（画板 + 演示面板）
├─ assets/
│  ├─ data.js                  mock 数据：5 产业带 / 18 家企业（2 家不在地图展示）/ 6 层
│  ├─ styles.css               全部样式（气泡、分区、楼层、卡片、骨架屏）
│  └─ app.js                   状态机与渲染（视图/身份/状态/搜索/筛选/缩放/卡片）
├─ tests/prototype.test.mjs    Playwright + Edge 端到端断言（65 项）
├─ docs/
│  ├─ api-contract.md          正式实现时的接口契约与对接点
│  ├─ checks/ac-states.log     AC × 状态实测日志（自动生成）
│  ├─ checks/measurements.json 气泡直径 / 分区 / 截图清单等机器可读实测值
│  ├─ checks/test-run.log      完整测试输出（自动生成）
│  └─ screenshots/*.png        11 张验收截图
├─ INTERACTION.md              交互说明（点击流、状态机、缩放替代方案）
└─ package.json                仅测试脚本与 playwright-core 依赖
```

## 5. 验收条件对照（AC × 产物 × 证据）

入口统一为：打开 `index.html`（http://localhost:4173/index.html 同理）；「演示面板」指画板右侧深色面板。

| AC | 入口 / 操作 | 预期结果 | 实测值 | 证据文件 |
| --- | --- | --- | --- | --- |
| **AC1** 5 个产业带分区 + 图例可见，气泡大小随资源数不同 | 默认进入「产业链视图」，不做任何操作 | 分区 = 智能硬件 / 生物医药 / 企业服务 / 文化创意 / 新能源（5 个）；图例含 5 个产业带色块 + 3 档气泡尺寸样例；气泡直径按 `24 + 7 × √资源数` 递增 | 分区 5、图例产业带 5、尺寸样例 3；16 个气泡直径 **40 ~ 71 px**（16 种各不相同），公式与渲染直径误差 ≤ 1 px；单调性检查通过 | `docs/screenshots/shot-ac1-chain-view.png`；`docs/checks/ac-states.log` AC1 段 16 项 |
| **AC2** 点气泡 → 底部卡片含名称 / 行业 / 3 个能力标签 / 2 个按钮 | 点「衡石咨询」气泡（45 项） | 底部卡片滑出：名称「衡石咨询」、行业「管理咨询」、3 个标签（组织诊断 / 薪酬体系 / 战略规划）、已发布资源 45 项、「查看资源」「申请认识」两个按钮 | 名称、行业、3 标签、资源数、2 按钮逐项断言通过；点按钮出 toast；点遮罩（空白处）收起 | `docs/screenshots/shot-ac2-company-card.png`；`ac-states.log` AC2 段 10 项 |
| **AC3** 未认证访客态只显示分区与企业数量，不显示企业名称 | 演示面板「身份」→ 未认证访客 | 5 个分区仍在，气泡全部消失，每个分区显示「N 家企业」；页面文本不含任何企业名称 | 气泡 0；分区 5；计数 = 4/3/3/3/3 家；18 个企业名逐个检查，**泄露 0 个**；图例尺寸样例同时隐藏 | `docs/screenshots/shot-ac3-guest-view.png`；`ac-states.log` AC3 段 5 项 |
| **AC4** 加载失败降级为企业列表，且带提示文案 | 演示面板「状态」→ 加载失败 | 地图区域换成企业列表；提示文案同时含「地图加载失败」与「企业列表」；列出去重后的 16 家企业（名称 + 行业 + 产业带 + 楼层 + 资源数）；点「重试」恢复地图 | 降级面板可见、画布隐藏；提示文案校验通过；列表 16 条；重试后恢复 16 个气泡 | `docs/screenshots/shot-ac4-fallback-list.png`；`ac-states.log` AC4 段 7 项 |

### 5.1 扩展要求（同一批断言覆盖）

| 验收点 | 实测值 | 证据 |
| --- | --- | --- |
| 楼层分布视图（含「非真实平面图」说明） | 6 层（8F/7F/6F/5F/4F/3F）、16 家企业按楼层分布；楼层视图下企业=16 | `docs/screenshots/shot-floor-view.png` |
| 视图切换 | 产业链 ⇄ 楼层双向切换，分区/楼层画布互斥显隐 | 同上 + `ac-states.log` FLOOR 段 |
| 放大 / 缩小按钮（替代双指缩放与拖拽） | 100% → 140%（两步 20%），`data-zoom=1.4`，画布 `matrix(1.4, …)` 生效；可缩回 100% | `docs/screenshots/shot-ac1-zoom-140.png` |
| 某产业带空态 | 新能源 0 家 0 项，显示「该产业带暂无入驻企业」，其余 4 区仍 4/3/3/3 家 | `docs/screenshots/shot-empty-zone.png` |
| 加载中 | 骨架屏可见，地图隐藏，meta 显示「正在加载…」 | `docs/screenshots/shot-loading.png` |
| 网络异常 | 顶部横幅「网络异常 · 地图数据未能更新…」+ 缓存数据继续展示 16 个气泡 | `docs/screenshots/shot-offline-banner.png` |
| 关键词搜索 | 输入「储能」→ 仅 1 个气泡「岚川储能」，meta 显示「关键词「储能」匹配 1 家企业」 | `docs/screenshots/shot-search-result.png` |
| 产业带筛选 | 点「生物医药」→ 仅 1 个分区 / 3 个气泡；点「全部」恢复 5 区 | `docs/screenshots/shot-filter-biotech.png` |
| 「我的」关闭地图展示的企业不出现 | 数据集 18 家，其中 `hidden: true` 2 家（芯澜微电子 22 项、星轨文创 16 项）；会员态页面文本 0 次命中，气泡数 16 | `ac-states.log` RULE 段 |
| 运行期无 JS 报错 | `pageerror` 与 `console.error` 共 0 条 | `ac-states.log` RUNTIME 段 |

## 6. 虚构数据一览

| 产业带 | 企业（资源数） | 合计 |
| --- | --- | --- |
| 智能硬件 | 方舟智造 38、云枢传感 24、叁合机器人 12、微光围栏 6 | 4 家 / 80 项 |
| 生物医药 | 合序生物 31、沐原诊断 18、青禾药理 9 | 3 家 / 58 项 |
| 企业服务 | 衡石咨询 45、汇桥知产 27、拾阶财税 14 | 3 家 / 86 项 |
| 文化创意 | 木野设计 21、白鹭影业 11、慢岛出版 5 | 3 家 / 37 项 |
| 新能源 | 岚川储能 36、日晷光伏 17、潮汐氢能 8 | 3 家 / 61 项 |
| **不在地图展示**（「我的」中已关闭） | 芯澜微电子 22（5F）、星轨文创 16（6F） | 2 家 / 38 项 |

会员态可展示 **16 家 / 322 项**；含隐藏企业共 18 家 / 360 项。楼层分布：8F 3、7F 3、6F 3、5F 2、4F 3、3F 2。

## 7. 已知限制与对接点

1. **演示面板不是产品界面**：`状态` 与 `身份` 两组按钮用于评审时切换画板，正式实现由接口返回与登录态决定（见 `docs/api-contract.md`）。
2. **访客态只在前端隐藏企业名**：正式实现必须由服务端按角色裁剪响应，不能把企业名下发到端上再隐藏（`docs/api-contract.md` §3 已写明）。
3. **缩放用按钮替代手势**：小程序端如需真实双指缩放/拖拽，可在外层套 `movable-view`，气泡坐标体系与 `zoom` 状态无需改动（`INTERACTION.md` §5）。
4. **未接入真实接口**：`assets/data.js` 为 mock；接口桩的字段、错误码、降级策略见 `docs/api-contract.md`。
5. **无小程序工程**：本单交付物为原型（截图 / 画板 / 交互说明），微信原生工程与 TDesign 组件库接入留待正式实现工单。
