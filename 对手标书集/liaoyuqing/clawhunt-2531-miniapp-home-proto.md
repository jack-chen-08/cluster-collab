# 会员空间平台 · 小程序首页原型（375 × 812）

Banner、金刚区与内容推荐区块的**可点击静态原型**。整站离线自足：纯本地 CSS / JavaScript / 内联 SVG，**不引用任何 CDN、外部字体、外部图片，也不发起任何网络请求**。所有站点、企业、活动、资源、人物与播客内容均为虚构演示数据。

对应页面：会员小程序 `pages/home/index`。

---

## 1. 依赖与运行环境

| 项 | 说明 |
| --- | --- |
| 运行依赖 | **无**。不需要 Node、不需要 npm install、不需要构建、不需要后端接口、不需要任何密钥或账号 |
| 浏览器 | 任意现代浏览器（Chromium / Edge / Chrome / Safari / Firefox 近三年版本） |
| 网络 | **不需要联网**。断网状态下全部页面与交互正常 |
| 字体 | 只用系统字体栈（PingFang SC / Microsoft YaHei / system-ui），不下载字体 |
| 图形 | 全部为内联 SVG 或 CSS 渐变，仓库内没有一份位图用于页面渲染 |
| 可选：重新生成截图 | Python 3 + playwright（`pip install playwright && playwright install chromium`） |
| 零依赖单文件版 | `standalone/` 下 5 个**单文件**页面，样式与脚本全部内联，目录里不放任何 css / js / 图片——单独把这 5 个文件拷进任意空文件夹也照样正常渲染 |
| 可选：跑静态自检 | Node.js 18+（仅用内置 `node:fs` / `node:path`，不装任何包） |

## 2. 怎么看

```
git clone https://github.com/liaoyuqing/clawhunt-2531-miniapp-home-proto.git
cd clawhunt-2531-miniapp-home-proto
```

然后**直接双击 `index.html`**（或在浏览器里拖进去）。总览页会列出 6 个状态画板与全部 20 个跳转目标页的直达链接。

不需要起本地服务器：所有跳转都是相对路径指向具体文件，`file://` 协议下正常（已在 Chromium 156 实测）。

**只想看单帧、不想带目录？** 用 `standalone/` 里的 5 个文件：`standalone/home-authed.html`、`home-guest.html`、`home-skeleton.html`、`home-error.html`、`home-empty-block.html`。这 5 个文件把样式与脚本全部内联进 HTML，**单独拷进一个空文件夹也能正常打开**。已实测：把它们单独拷进一个没有任何 css / js / 图片的空目录，画板仍为 375×812、金刚区仍为 8 个入口、console 错误 0。

### 各页面直达

| 文件 | 说明 |
| --- | --- |
| `index.html` | 总览导航页 |
| `home-authed.html` | 首页 · 已认证态（375×812） |
| `home-guest.html` | 首页 · 访客态 / 未认证（375×812） |
| `home-skeleton.html` | 首屏骨架屏（375×812，7 个骨架块） |
| `home-error.html` | 网络异常整页重试（375×812） |
| `home-empty-block.html` | 空区块整块隐藏前后对比（两帧 375×812 并排） |
| `ph-01-zhiyuan-dating.html` … `ph-20-boke-bofangye.html` | **20 个静态跳转占位页**，一个入口一张，文件名即去向，目标名写死在 HTML 里 |
| `placeholder.html` | 占位页模板（读 query 参数 `name` / `kind` / `back`）；上面 20 张静态页由它生成，保留作模板 |

## 3. 逐条复现步骤（按验收标准）

### 验收 1｜金刚区 8 个入口名称一致，均可点击跳转占位页

1. 打开 `home-authed.html`。
2. 看金刚区第 1～2 行，自上而下、自左而右应为：**资源大厅、资源地图、活动、会议室预订、访客登记、报修、会员动态、我的权益**。
3. 依次点击这 8 个入口。
4. **预期**：每次跳到一个**固定的静态文件**，依次为 `ph-01-zhiyuan-dating.html`、`ph-02-zhiyuan-ditu.html`、`ph-03-huodong.html`、`ph-04-huiyishi-yuding.html`、`ph-05-fangke-dengji.html`、`ph-06-baoxiu.html`、`ph-07-huiyuan-dongtai.html`、`ph-08-wode-quanyi.html`。占位页大字显示该入口名，顶部灰底标签显示「金刚区入口」，底部一行「目标：<入口名> · 进入方式：金刚区入口」。点「返回上一页」或「回到总览」可返回。
5. **关键点：跳转不依赖脚本，也不依赖 query 参数**。8 个入口的 `href` 在 HTML 源码里就是具体文件名，目标页的名称是静态文本。把浏览器 JavaScript 整个关掉再点，跳转与目标名照常显示（`tools/shots.py` 里有一条 `java_script_enabled=False` 的实测断言）。
6. **证据**：`docs/checks/home-authed.png`（8 个入口同框）、`docs/checks/placeholder-entry-1.png` … `placeholder-entry-8.png`（逐个点击后的占位页）。

同页还可复现本单范围里的其他必备元素：
- 顶栏左侧站点名「云栖科创中心」+ 展开箭头 —— 点击弹出 3 个站点的切换面板（`docs/checks/home-authed.png`）。
- 顶栏右侧消息入口 + **未读红点**（`data-badge="3"`）。
- 轮播 Banner **3 张**，3 秒自动切换，右下 3 个指示点；点击整块跳活动详情占位。
- 「本周活动」横滑 **3 张**卡（封面日期块、标题、日期、剩余名额），末尾一张「查看全部」卡。
- 「精选资源」**3 条**（类型角标 + 标题 + 发布企业）。
- 「会员动态」**2 条**摘要。
- 「创始人播客」最新一期卡片（封面 + 标题 + 时长 28:41 + 播放按钮）。

### 验收 2｜访客态画板中资源与动态区块显示「认证后可见」

1. 打开 `home-guest.html`。
2. **预期**：顶部出现暖色认证引导条（「你还未完成会员认证，资源与动态仅认证后可见」+「完成认证」按钮）。
3. 向下滚动到「精选资源」区块：原来 3 条资源卡**整体消失**，替换为虚线框提示卡，大字「认证后可见」，说明「本区资源面向已认证会员开放 / 认证后可查看资源类型、标题与发布企业」。
4. 继续到「会员动态」区块：同样替换为「认证后可见」提示卡。
5. 关键点：**不是置灰** —— 页面上资源卡数量为 0、动态条数为 0，标题与企业名不会泄漏。
6. **证据**：`docs/checks/home-guest.png`。

### 验收 3｜存在某区块无内容时整块隐藏的对比画板

1. 打开 `home-empty-block.html`（画布 800px 宽，两帧 375×812 并排）。
2. 左版 A「有内容（数据 3 条）」：「精选资源」标题 + 3 条资源 + 「查看全部」都在。
3. 右版 B「无内容（数据 0 条）」：整个「精选资源」区块**不存在** —— 标题、列表、「查看全部」一并消失，下方「会员动态」顺势上移。
4. 关键点：**不是只隐藏列表容器**，右版页面文本里搜不到孤立的「精选资源」标题；该区块的「查看全部」链接节点数为 0。
5. 画板底部有一行**脚本现算**的实测数字（`assets/measure.js` 用 `getBoundingClientRect()` 量取后写进 DOM，不是写死的文案）。
6. **证据**：`docs/checks/home-empty-block.png`。

### 验收 4｜首屏骨架屏与网络异常重试各有一帧画板

1. 打开 `home-skeleton.html`：**7 个骨架块**（顶栏 1 + Banner 1 + 金刚区 1 + 活动卡 1 + 列表 3），带扫光动画，**没有任何真实文案**（电话内 `innerText` 长度为 0），也没有任何功能卡。
2. 打开 `home-error.html`：整页居中云朵断线插画 + 「网络开小差了」+「重新加载」按钮 + 错误码 `NET-1024 · 请求超时`；页面上不残留任何旧数据节点。
3. **证据**：`docs/checks/home-skeleton.png`、`docs/checks/home-error.png`。

### 交互（范围要求，非单独 AC）

| 交互 | 怎么试 | 预期 |
| --- | --- | --- |
| 下拉刷新 | 在 `home-authed.html` 内容区顶部按住向下拖 60px 再松开 | 顶部出现「正在刷新…」+ 旋转指示器，1 秒后变「已更新 · 刚刚」再淡出 |
| 站点切换 | 点顶栏站点名 | 底部弹出 3 个站点面板，当前站点标「当前」 |
| Banner 轮播 | 停留 3 秒 / 点击 | 自动切到下一张；点击跳活动详情占位 |
| 各区块「查看全部」 | 点 4 个区块右上角 | 分别跳 活动列表 / 资源大厅 / 会员动态 / 播客列表 占位 |

## 4. 自检与复跑

### 4.1 静态自检（不需要浏览器）

```
node tools/selfcheck.mjs
```

预期输出末行：`结果：44 passed, 0 failed, 共 44 条断言`，退出码 `0`。完整输出存档在 `docs/checks/selfcheck.log`。

覆盖：13 个交付文件存在性、8 个入口名称逐字比对、8 个入口的跳转目标在仓库里真实存在、20 个静态目标页齐全且目标名写死在 HTML 里、全站不再出现 query 形态的占位链接、Banner / 活动 / 资源 / 动态 / 播客数量、访客态零泄漏、骨架块数量、异常帧文案与零残留、HTML/CSS/JS 内零外部 URL。

### 4.2 截图与 DOM 断言复跑（需要 playwright）

```
pip install playwright
playwright install chromium
python tools/shots.py
```

预期输出末行：`FAIL 0`，退出码 `0`；同时重写 `docs/checks/ac-states.log`（49 行）与 14 张截图。
脚本对每个状态项做真实 DOM 断言，期望值与实测值不一致就以非 0 退出码结束。

### 4.3 机器可读证据 `docs/checks/ac-states.log`

每行一条，字段用全角竖线 `｜` 分隔：`AC编号｜状态项｜期望值｜实测值｜证据文件`。
文件末尾的 `ALL｜页面 console 错误数｜0｜0` 说明所有页面在 Chromium 里零 console error。

## 5. 目录结构

```
.
├── index.html                  总览导航
├── home-authed.html            已认证态
├── home-guest.html             访客态
├── home-skeleton.html          骨架屏
├── home-error.html             网络异常
├── home-empty-block.html       空区块对比（两帧并排）
├── ph-01-zhiyuan-dating.html   20 个静态跳转占位页（8 金刚区 + 4 查看全部
├── …                              + 1 Banner + 3 活动 + 3 资源 + 1 播客）
├── ph-20-boke-bofangye.html
├── placeholder.html            占位页模板（静态页由它生成）
├── assets/
│   ├── app.css                 全部样式（含内联 SVG 尺寸与骨架屏动画）
│   ├── app.js                  轮播 / 站点面板 / 下拉刷新 / 占位页参数
│   └── measure.js              对比画板的实测数字量取
├── samples.json                虚构数据集（站点 / Banner / 入口 / 活动 / 资源 / 动态 / 播客）
├── interaction.md              交互说明
├── tools/
│   ├── selfcheck.mjs           静态自检（40 条断言）
│   └── shots.py                playwright 截图 + DOM 断言 + 写 ac-states.log
└── docs/checks/                全部截图与日志证据
```

## 6. 设计口径与反例

| 项 | 采用做法 | 刻意避免的反例 |
| --- | --- | --- |
| 空区块 | 区块整体由数据非空决定是否渲染（标题 + 内容 + 「查看全部」一并消失） | 只隐藏列表容器，页面留下孤立标题 |
| 访客态 | 资源与动态区域整体替换为认证提示卡 | 把卡片置灰（`opacity`），仍泄漏标题与企业名 |
| 骨架屏 | 纯灰块，无任何文案 | 复用真实 DOM，闪烁时透出假数据 |
| 网络异常 | 整页替换为异常态 | 保留半截旧数据 |

## 7. 数据与合规

- 所有站点、企业、活动、资源、人物、播客均为**虚构**，见 `samples.json` 顶部说明，不对应任何真实机构或个人。
- 仓库内不含任何凭证、账号、密钥、客户名称或真实个人信息；页面不发起网络请求。
- 页面渲染不依赖任何位图：`docs/checks/` 下的 PNG 只是证据截图，删掉也不影响原型运行。
