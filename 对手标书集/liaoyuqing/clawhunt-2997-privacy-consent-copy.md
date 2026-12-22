# 会员空间平台小程序 · 隐私授权弹窗文案与授权流程

S4-REV-002 的交付物：首次隐私授权弹窗（标题、不超过 100 字的摘要、查看完整指引、同意/拒绝按钮）、
六个敏感接口的调用前二次说明文案、拒绝授权后可浏览的页面范围、撤回授权入口说明、
授权流程图与弹窗文案表。

做法上把三条验收条款变成可执行的检查：文案只存一份 JSON，校验器逐条判分，
流程图、文案表、预览页、PDF 都由这份 JSON 生成，单元测试与反向对照组证明「写坏会变红」。

## 快速开始

要求 Node.js 22.6 及以上（仓库零第三方依赖，不需要 npm install）。

    git clone <本仓库地址>
    cd clawhunt-2997-privacy-consent-copy
    node --version
    npm run check

期望与说明：

- npm run check：26 项文案检查，期望末行「合计 26 项：通过 26，失败 0」，退出码 0。
- npm test：27 个测试，期望「pass 27」「fail 0」。
- npm run build：重新生成 docs/copy-table.md、流程图 SVG、预览页与打印页。
- npm run negative：反向演示，期望末行「按预期表现 6 / 6 个场景」。
- npm run render：可选，用本机 Edge 或 Chrome 的 headless 模式出截图与 PDF。

render 脚本按常见路径探测浏览器，其他安装位置用环境变量指定：

    EDGE_PATH=C:/Program Files/Microsoft/Edge/Application/msedge.exe npm run render

生成物落在 evidence/*.png 与 dist/2997-privacy-copy.pdf，并写 evidence/render-check.json。

## 目录

    copy/privacy-copy.json     文案唯一来源：D1 首次授权、D2-D7 二次说明、公开页、撤回
    copy/api-registry.json     敏感接口到文案 copyId 的映射与调用点
    src/validate-copy.js       26 项检查（AC1/AC2/AC3 与结构），纯函数，无 IO
    src/privacy-gate.js        授权状态机与敏感接口门禁（参考实现，可运行）
    src/api-invokers.js        接口到 wx.* 的调用映射
    src/mock-wx.js             测试替身：记录调用顺序，含 clearCache
    src/mock-ui.js             测试替身：按预设决策回放弹窗
    scripts/check-copy.mjs     命令行检查，输出 PASS/FAIL 表与 JSON 报告
    scripts/build-docs.mjs     由 JSON 生成文案表、流程图 SVG、预览页、打印页
    scripts/demo-negative.mjs  反向演示：100 字全绿、101 字变红、缺文案变红、公开页越权变红
    scripts/render.mjs         截图与 PDF，附实测尺寸与页数
    docs/copy-table.md         弹窗文案表（8 个弹窗，生成物）
    docs/assets/authorization-flow.svg  授权流程图（生成物）
    docs/authorization-flow.md 流程说明：状态机、门禁规则、图 A 与图 B 的解读
    docs/withdraw-entry.md     撤回授权入口说明
    docs/integration.md        与微信原生小程序、接口桩的接入说明
    docs/checks/acceptance.md  AC1-AC3 逐条判据、边界值、失败长相
    docs/print.html            打印页（PDF 的源）
    preview/*.html             弹窗预览页（截图与评审用）
    tests/*.test.js            单元、契约、端到端、反向对照
    evidence/                  实测证据：检查报告、测试输出、截图、渲染记录

## 文案怎么改

只改 copy/privacy-copy.json，然后依次：

    npm run check   先看是否越过约束（摘要 100 字、字段齐全、接口一一对应）
    npm run build   再生成文案表与流程图，生成物不要手改
    npm test        最后跑测试，确认门禁行为没退化

meta.copyVersion 变化会使用户重新看到首次弹窗；summaryLimit 固定为 100，并被检查器读取，
不是装饰字段。摘要长度按 Unicode 码点计算，同时检查 UTF-16 长度，避免生僻字与 emoji 误判。

## 参考实现说明

src/privacy-gate.js 是给小程序端落地用的最小状态机，不是对客户线上代码的替换：

- 状态三态：unknown（未决定）、member（已同意当前文案版本）、limited（拒绝或撤回）。
- 只有 member 能调用敏感接口；其余状态返回 consent-required，不触发任何 wx.* 调用。
- 每次调用都先 ui.showSecondConfirm(item)，没有「记住就不再说明」的静默通道。
- 未登记的接口直接抛错，避免新增接口绕过文案。
- 撤回走确认弹窗，确认后清空范围记录、调 wx.clearCache，状态回到 limited。

## 证据

| 文件 | 内容 |
| --- | --- |
| evidence/copy-check.json | 26 项检查的结构化结果（命令退出码 0） |
| evidence/check-copy.txt | 同一次检查的终端输出 |
| evidence/test-output.txt | node --test 的真实输出（27 pass / 0 fail） |
| evidence/negative-demo.txt | 六个场景（1 个边界内、5 个写坏）的实际输出与 FAIL 文本 |
| evidence/shot-d1-first-use.png | D1 首次授权弹窗渲染（430x900） |
| evidence/shot-d2-second-confirm-phone.png | D2 手机号二次说明渲染 |
| evidence/shot-d8-withdraw.png | 撤回确认弹窗渲染 |
| evidence/shot-preview-full.png | 预览页整页渲染（1280x5600） |
| evidence/shot-flow-svg.png | 流程图渲染（1260x1800） |
| evidence/render-check.json | 截图尺寸与 PDF 页数实测 |
| dist/2997-privacy-copy.pdf | 6 页 PDF：文案表、二次说明、公开范围、撤回、流程图 |

## 已知边界

- 本仓库是文案与流程交付，不含真实会员数据、真实后端与真实微信 AppID；
  接口以 mock-wx 替身记录调用顺序，未在小程序真机或微信开发者工具内编译运行。
- 微信侧隐私协议授权由微信客户端管理，小程序只能引导到微信设置页，无法代替用户撤回；
  这一点同时写进文案与 docs/withdraw-entry.md，不制造「撤回成功」的假象。
- 流程图用生成式 SVG（不依赖 graphviz 或 Mermaid），改文案后需重新 npm run build。

## 虚构数据

仓库内企业、活动、空间、会员均为虚构示例，不含任何客户名称或真实联系方式。
