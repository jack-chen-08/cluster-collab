# 会员空间平台 · 微信小程序会员端外壳原型

一个零依赖、纯静态、可点击的微信小程序会员端外壳原型：375 × 812 画板，中保真灰度线框（唯一主色 #07C160），覆盖启动、微信授权登录、会员认证三步、认证四态、五项 TabBar、访客遮罩、列表三态与两个浮层，共 19 帧画板。全部企业、人员、活动、动态均为虚构演示数据。

## 从哪里看

| 文件 | 用途 |
| - | - |
| [index.html](index.html) | 交付总览：19 帧清单、跳转关系图（SVG）、验收点对照、交互要点 |
| [app.html](app.html) | 可点击原型播放器：手机框、画板下拉、上一帧/下一帧、演示入口 |

打开方式二选一：

1. 双击 `index.html`（或 `app.html`）用浏览器打开，无需安装任何依赖、无需构建。
2. 起一个静态服务器（便于固定地址分享）：

```
python -m http.server 8080
```

然后用浏览器访问本机 8080 端口的首页。两种方式渲染结果一致。

## 点击路径（验收主流程）

启动页 →（点击任意处，或等 1.5 秒）→ 微信授权登录 →（勾选协议，按钮由置灰变可点）→ 手机号快捷登录 → 首页 → 去认证 → 认证步骤 1 选择企业 → 下一步 → 步骤 2 填写姓名与职务 → 提交 → 步骤 3 等待企业管理员确认 →「返回首页」看到审核中提示 → 我的页看到「认证审核中」卡片。

单帧直达：`app.html#/frame/state-verified`、`app.html#/frame/error` 等，帧 id 见 [docs/pages.md](docs/pages.md)。

## 目录结构

```
.
├─ index.html                 交付总览、跳转关系图（SVG）、验收点对照
├─ app.html                   原型播放器（手机框 + 画板切换）
├─ assets/
│  ├─ app.css                 画板样式：375×812、状态栏、导航、TabBar、遮罩、骨架屏
│  └─ app.js                  19 帧注册、状态机、事件委托、Toast 与弹窗
├─ docs/
│  ├─ pages.md                19 帧逐帧要素
│  ├─ nav.md                  页面清单与跳转关系（Mermaid + 逐个控件跳转表）
│  ├─ interaction.md          交互说明：状态机、逐画板行为、反馈时序、对接点
│  ├─ checks/                 6 份机器可读校验日志（AC1–AC5 + 结构）
│  └─ screenshots/            25 张实拍截图（750×1624，2 倍像素密度）
├─ tools/
│  └─ verify_ui.py            自动化校验脚本（Playwright，真实点击 + 断言 + 截图）
└─ reports/
   ├─ verify.txt              校验全量输出（含每条断言的实测值）
   └─ shot-index.txt          截图清单与字节数
```

## 画板清单（19 帧）

| 分类 | 画板 |
| - | - |
| 入口 | 启动页、微信授权登录 |
| 认证三步 | 选择所属会员企业、填写姓名与职务、等待企业管理员确认 |
| 认证四态 | 未认证、审核中、已认证、被驳回 |
| TabBar 五项 | 首页、资源、活动、动态、我的 |
| 通用三态 | 列表空态、骨架屏加载、网络异常整页（含重试） |
| 浮层 | 弱网 Toast、登录过期弹窗 |

逐帧要素见 [docs/pages.md](docs/pages.md)，跳转关系见 [docs/nav.md](docs/nav.md)，交互规格见 [docs/interaction.md](docs/interaction.md)。

## 验收点对照（AC → 产物 → 证据）

| AC | 入口 | 操作 | 预期 | 实测 | 证据 |
| - | - | - | - | - | - |
| 1. 启动页可点击走完「授权 → 认证三步 → 审核中」 | `app.html`（默认启动页） | 启动页点击 → 勾选协议 → 手机号快捷登录 → 去认证 → 选企业 → 下一步 → 填姓名职务 → 提交 | 9 步后停在认证步骤 3，`authState=reviewing`，首页/我的页显示审核中 | 9 步全部通过；未勾选时按钮 `disabled=true` 且填充 `rgb(204,204,204)`；勾选后可点并进入首页；未选企业时「下一步」置灰、未填完时「提交」置灰；提交后 `authState=reviewing` | flow-01…flow-09 共 9 张截图；`docs/checks/ac1-flow.log` |
| 2. 四种认证状态各一帧 | `app.html#/frame/state-none` 等四帧 | 逐个打开四帧 | 未认证/审核中/已认证/被驳回各一帧，驳回页有原因与重新提交 | 四帧徽标、标题、按钮文案逐字匹配；重新提交回到步骤 1 且保留企业与姓名 | state-none / state-reviewing / state-verified / state-rejected；`docs/checks/ac2-states.log` |
| 3. 访客态资源与动态均有「认证后可见」遮罩 | 资源 Tab、动态 Tab | 未认证时看两个 Tab，再切到已认证复看 | 4 态 × 2 Tab 共 8 格：仅已认证两格无遮罩，其余六格有遮罩与去认证 | 矩阵 8/8 符合；遮罩标题为「认证后可见」；遮罩下去认证按钮各 1 个；列表 `pointer-events=none` | guest-res / guest-feed / verified-res / verified-feed；`docs/checks/ac3-mask.log` |
| 4. 空态、骨架屏、网络异常整页各一帧，异常页含重试 | `app.html#/frame/empty`、`#/frame/skeleton`、`#/frame/error` | 打开三帧并在异常页点重试 | 三帧各一；异常页有「重试」，重试后进入骨架屏再恢复列表 | 三帧均存在；空态文案「暂无资源，稍后再来看看」；骨架 4 行 2 卡片且 0 条真实数据；异常页 TabBar 五项可切；重试 → 骨架屏 → 1.5 秒后列表 3 条 | tristate-empty / tristate-skeleton / tristate-error；`docs/checks/ac4-tristate.log` |

## 复现实测

环境：Python 3.11 + Playwright（headless Chromium），Node 与包管理器均不需要。

```
python -m http.server 8080
# 另开终端，在仓库根目录
python tools/verify_ui.py
```

脚本用真实点击与真实键盘输入驱动 19 帧，断言 42 条并重截 25 张图。最近一次运行结果（完整输出见 `reports/verify.txt`）：

```
SUMMARY 断言=42 通过=42 失败=0 截图=25 截图字节=2404067
EXIT 0
```

结构校验：19 帧全部渲染、每帧画板恰好 375 × 812 且 `document.scrollWidth = 375`（无横向溢出）、主流程 `pageerror = 0`、非法 `authState` 抛出 `INVALID_AUTH_STATE`。

## 截图索引（25 张，750 × 1624）

| 文件 | 画面 |
| - | - |
| `flow-01-splash.png` | 启动页：品牌方块「示例」、应用名「示例空间」、版本信息 |
| `flow-02-login-unchecked.png` | 登录页未勾选：按钮置灰不可点，勾选框为空 |
| `flow-03-login-checked.png` | 登录页已勾选：按钮变为主色可点 |
| `flow-04-home.png` | 访客首页：未认证提示条 + 去认证、三张指标卡、四个快捷入口、近期活动 |
| `flow-05-auth-step1.png` | 认证步骤 1：三家虚构企业待选，未选中时「下一步」置灰不可点 |
| `flow-06-auth-step2.png` | 认证步骤 2：姓名「李四（虚构）」、职务「招商经理」已填，「提交」由置灰变可点 |
| `flow-07-auth-step3.png` | 认证步骤 3：等待企业管理员确认，四行只读回执与审核时效 |
| `flow-08-home-reviewing.png` | 首页审核中：提示「认证审核中，资源与动态暂不可见。」 |
| `flow-09-me-reviewing.png` | 我的页审核中卡片：「认证审核中」+ 提交时间 +「刷新状态」 |
| `state-none.png` | 认证态画板：未认证卡片 +「立即认证」 |
| `state-reviewing.png` | 认证态画板：审核中卡片 +「刷新状态」 |
| `state-verified.png` | 认证态画板：已认证会员卡片，所属企业与职务回显 +「查看权益」 |
| `state-rejected.png` | 认证态画板：认证未通过 + 驳回原因 +「重新提交」 |
| `guest-res.png` | 资源 Tab 访客遮罩：「认证后可见」+ 去认证，整列表被覆盖 |
| `guest-feed.png` | 动态 Tab 访客遮罩：「认证后可见」+ 去认证 |
| `verified-res.png` | 资源 Tab 已认证：遮罩消失，三条资源可读 |
| `verified-feed.png` | 动态 Tab 已认证：遮罩消失，三条动态可读 |
| `tristate-empty.png` | 列表空态：「暂无资源，稍后再来看看」+ 刷新 |
| `tristate-skeleton.png` | 骨架屏加载：4 条骨架行 + 2 个骨架卡片块 |
| `tristate-error.png` | 网络异常整页：「网络连接失败」+ 重试 + 返回首页 |
| `toast-weaknet.png` | 弱网 Toast：「网络较慢，正在加载…」 |
| `dialog-expired.png` | 登录过期弹窗：「取消」「重新登录」 |
| `tab-act.png` | 活动 Tab：三场虚构活动与报名按钮 |
| `tab-me.png` | 我的 Tab 未认证：认证卡片、四个菜单行、演示入口 |
| `index-overview.png` | index.html 整页：画板清单、跳转关系图、验收点对照 |

## 机器可读校验日志

`docs/checks/` 下 6 份日志按固定字段输出，每行一条检查，便于机器复核：

```
AC=1 状态项=protocol-unchecked 期望值=disabled-and-grey 实测值=disabled=true,rgb(204,204,204) 结果=PASS 证据=flow-02-login-unchecked.png
```

字段依次为 AC 编号、状态项、期望值、实测值、结果、证据文件。AC1 覆盖九步流程，AC2 覆盖四态与草稿保留，AC3 覆盖 4 × 2 遮罩矩阵，AC4 覆盖三种列表态与重试链路，AC5 覆盖弱网 Toast 与登录过期弹窗，帧级结构校验单列一份。

## 设计约定

- 画板固定 375 × 812，状态栏 44px、导航栏 44px、TabBar 52px，内容区在浏览器内可滚动。
- 中保真灰度线框：灰阶为主，唯一主色 #07C160 只出现在主按钮、选中态与已认证标签上。
- 交互全部走事件委托，画板与状态解耦：切换画板不改 `authState`，认证状态只由流程与显式操作改变。
- 无障碍：可点元素均为 `button` 或带 `role`/`aria-label`，勾选框暴露 `aria-checked`。

## 接真实小程序时的替换点

1. `assets/app.js` 的 `login` 动作：替换为微信登录与手机号授权，成功后写入真实认证状态。
2. `assets/app.js` 里资源、活动、动态三处静态数组：替换为真实请求，并把成功/失败分别映射到列表态与网络异常态。

## 边界

- 纯前端原型，不发起真实微信授权、不读取真实手机号、不请求后端。
- 不含企业后台、管理员审核页、支付与消息通知，这些不在本单范围。
- 企业、人员、活动、动态均为虚构数据，画板与本文档均标注虚构。
