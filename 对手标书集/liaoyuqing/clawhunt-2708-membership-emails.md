# 会员空间平台 · 上线阶段 4 封邮件（HTML + 纯文本）

品牌占位名「会员空间平台」。基于统一邮件基础框架（单栏 600px、表格布局、内联 CSS，组件含页眉、标题、正文、主按钮、信息卡片、页脚）制作上线阶段 4 封邮件，每封均为 HTML 与纯文本双版本。

## 目录结构

```
.
├─ index.html                 Vite 预览入口
├─ src/
│  ├─ components/EmailKit.tsx 共享组件：EmailShell / Header / Footer / Title / Paragraph /
│  │                          PrimaryButton / InfoCard / StepList / FeatureList / QrSlot
│  ├─ emails/
│  │  ├─ memberLaunch.tsx       ① 会员上线公告
│  │  ├─ memberActivation.tsx   ② 会员账号激活邀请
│  │  ├─ staffWorkspace.tsx     ③ 员工工作台开通通知
│  │  └─ activationReminder.tsx ④ 激活提醒
│  ├─ catalog.tsx             四封邮件统一入口（定义 + 组件），单一事实源
│  ├─ App.tsx / main.tsx      本地预览（React + TypeScript + TDesign 外壳，浅/深色切换）
│  └─ tdesign.css
├─ scripts/
│  ├─ build-emails.mjs        渲染 out/ 下模板（保留变量）与示例（填充虚构数据）+ 纯文本 + manifest
│  ├─ screenshot.mjs          无头 Edge/Chrome 对示例 HTML 截图（浅色/深色）
│  ├─ verify.mjs              逐条断言 AC1..AC5 与卫生项，输出 docs/checks/ac-states.log
│  └─ make-qr.py              生成示例二维码占位图 assets/qr-demo.png
├─ assets/qr-demo.png         示例二维码（虚构演示链接）
├─ docs/
│  ├─ subjects-and-previews.md 主题行与预览文本表
│  ├─ variables-and-triggers.md 变量清单与触发条件
│  ├─ screenshots/            8 张浅色/深色渲染截图
│  └─ checks/ac-states.log    AC 逐条实测状态日志
└─ out/                       构建产物（模板/示例 HTML、纯文本、manifest.json）
```

## 依赖与运行环境

- Node.js ≥ 18（实测 v26.13.1），Python 3（仅 scripts/make-qr.py 需要 `qrcode`）。
- 运行环境不依赖境外第三方 SDK；邮件正文无任何脚本，仅内联 CSS 与表格。
- 预览外壳使用 React + TypeScript + TDesign（仅本地预览用，不进入邮件产物）。

安装与构建：

```bash
npm install
npm run build:emails     # 生成 out/（模板 + 示例 + 纯文本 + manifest）
npm run screenshots      # 生成 docs/screenshots（需本机 Edge/Chrome；可用 BROWSER_BIN 指定）
npm run verify           # 逐条校验 AC，输出 docs/checks/ac-states.log，退出码 0=全通过
npm run typecheck        # tsc --noEmit
npm run build            # 类型检查 + vite 打包本地预览
```

`scripts/make-qr.py` 仅用于重新生成示例二维码：`python scripts/make-qr.py`。

## 邮件清单与触发

| # | 邮件 | 文件（模板 / 纯文本） | 触发条件 | 发送时机 |
| --- | --- | --- | --- | --- |
| ① | 会员上线公告 | out/member-launch/template-*.html / plain.txt | 会员企业完成开通、平台正式发布 | 上线当日 10:00 定时，仅一次 |
| ② | 会员账号激活邀请 | out/member-activation/template-*.html / plain.txt | 管理员为成员开通会员账号后 | 即时；72h 未激活转④ |
| ③ | 员工工作台开通通知 | out/staff-workspace/template-*.html / plain.txt | 企业为员工开通工作台账号后 | 即时；未设密码 7 天内提醒 |
| ④ | 激活提醒 | out/activation-reminder/template-*.html / plain.txt | 激活邀请后 72h 仍未激活 | 第 72 小时，仅一次 |

主题行（≤25 字，各附 2 个备选）、预览文本（≤40 字）、变量清单见 `docs/subjects-and-previews.md` 与 `docs/variables-and-triggers.md`。

## 设计与实现要点

- **单栏 600px**：外层 `<table width="100%">` 居中，内层卡片 `width=600 style="width:600px;max-width:600px"`；窄屏 `@media (max-width:620px)` 令卡片铺满。
- **表格布局 + 内联 CSS**：所有视觉样式内联；`<style>` 仅保留窄屏自适应与 `prefers-color-scheme: dark` 深色降级，保证 Outlook 等客户端不丢样式。
- **共享页眉/页脚**：四封邮件都调用同一 `Header` 与 `Footer` 组件，输出 `data-block="email-header"` / `data-block="email-footer"` 标识；`verify.mjs` 断言四封邮件的页眉、页脚 HTML 片段逐字符一致。
- **深浅色**：两种主题在构建时各渲染一份（`template-light.html` / `template-dark.html`），并以 `prefers-color-scheme` 供真实客户端按系统主题自动切换。
- **暗色不靠纯黑**：深色卡片 `#1e293b`、页面 `#0f172a`，文字对比度满足可读性。
- **二维码图片位**：①中用 `<img src="{{qr_code_image_url}}">` 占位，配操作步骤；示例用 `assets/qr-demo.png`。
- **员工通知不放密码明文**：③只提供 `{{set_password_url}}` 设置密码链接，正文声明“不会显示任何初始密码”。

## 数据与合规

- 示例收件人“张三（虚构）”、企业“示例科技有限公司”，所有链接使用 `example.com` 预留域名，无真实电话/邮箱/客户名。
- 仅有虚构测试数据；`verify.mjs` 的 AC5 行断言示例无真实邮箱、手机号、座机号。

## 对接点（Mock/桩）

本单为纯前端邮件模板，不依赖其他工单接口。邮件变量由上游邮件/账号系统在发送时注入；如需与真实发送网关对接，对接点为：变量字典（见 `docs/variables-and-triggers.md`）、模板文件 `out/<id>/template-*.html`、纯文本 `out/<id>/plain.txt`。当前未接入任何外部接口，全部为本仓库内置 mock/占位数据。

## 证据与复现

- AC 逐条实测：`docs/checks/ac-states.log`、`docs/checks/verify-result.json`（命令 `npm run verify`，退出码 0）。
- 渲染截图：`docs/screenshots/*.png`（8 张，浅色/深色各 4）。
- 构建与类型检查日志：`docs/checks/`。
