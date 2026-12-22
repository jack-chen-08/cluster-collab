# 会员空间平台 · TDesign 主题 token 同步（工单 #2133）

把品牌色彩与字体 token 同步到两套 TDesign 主题：工作台（TDesign React，CSS 自定义属性）与微信小程序（TDesign 小程序组件，WXSS 自定义属性）。一条命令从 `tokens/brand.json` 生成两份变量文件，两个 demo 页展示 6 个高频组件的全部状态，附修订前后对比截图、WCAG 2.1 AA 对比度检测记录，并且不改动 TDesign 依赖版本与组件源码。

## 目录

| 路径 | 说明 |
| --- | --- |
| `tokens/brand.json` | 唯一真源：88 个 DTCG token（`$value` / `$type`） |
| `build/gen.mjs` | **一条命令**生成 Web 与小程序两份主题变量文件（Style Dictionary） |
| `packages/theme-web/tdesign-theme.css` | 生成物：`:root { --td-* }` |
| `packages/theme-mini/theme.wxss` | 生成物：`page, .theme-root { --td-* }` |
| `spec/state-matrix.json` | 6 组件 × 状态矩阵（34 格，含 5 格明确不适用） |
| `apps/workbench` | Web demo 页（React + TDesign React） |
| `apps/mini` | 小程序 demo 页（原生 + TDesign 小程序组件） |
| `design/specs.json` + `design/build-specs.mjs` | 6 个组件规范页的源数据与生成脚本 |
| `docs/components/*.md` | 生成物：6 个组件规范页（Markdown） |
| `design/spec-sheets/*.svg` | 生成物：6 个组件规范页（可编辑 SVG，文本层可直接改字） |
| `tools/` | 全部校验脚本（对比度、主题一致性、demo 覆盖、规范页、依赖不变） |
| `reports/contrast.{md,csv}` | WCAG AA 对比度检测记录 |
| `shots/` | 修订前后对比截图与逐状态截图 |
| `docs/checks/` | 校验脚本的真实输出（构建日志、demo 覆盖日志、小程序截图日志） |

## 复现命令

```bash
npm install                    # Node 20+
npm run build:theme            # AC1：一条命令生成两份主题变量文件
npm run verify                 # 生成 + 全部校验（对比度、主题一致性、demo 覆盖、规范页、依赖不变）
npm run capture                # Web demo 截图（Playwright，需要浏览器）
python tools/capture-mini.py   # 小程序 demo 截图（Windows + 微信开发者工具 CLI）
```

- `npm run build:theme` 会同时写出 `packages/theme-web/tdesign-theme.css`、`packages/theme-mini/theme.wxss` 与 `docs/checks/theme-build.log`；`node build/gen.mjs --check` 在生成物与 token 不一致时退出码 1。
- 小程序 demo 需要先把 `tdesign-miniprogram` 的发布产物放进小程序目录：`node scripts/prepare-mini-npm.mjs`（该目录是生成物，已 gitignore），再用微信开发者工具打开 `apps/mini`。
- Web demo 的 `before` 态不加载主题文件（TDesign 默认 token），`after` 态加载 `packages/theme-web/tdesign-theme.css`；`?theme=before|after` 切换。

## 校验脚本

| 命令 | 判定 | 输出 |
| --- | --- | --- |
| `node tools/check-contrast.mjs` | 30 组文字/背景（含 1 组装饰性 N/A）逐项满足 WCAG 2.1 AA（4.5:1 / 3:1 / 非文本 3:1） | `reports/contrast.md`、`reports/contrast.csv` |
| `node tools/check-theme-parity.mjs` | 两份主题文件变量名集合与取值完全一致，且与 `tokens/brand.json` 一一对应 | 终端 + 日志 |
| `node tools/check-demo-states.mjs` | Web demo 产物覆盖矩阵 34 格 / 29 个可渲染态 / 5 个不适用 | `docs/checks/ac-states-web.log` |
| `node tools/check-mini-demo.mjs` | 小程序 demo 页覆盖同一矩阵，且只引用生成的主题变量文件 | 终端 |
| `node tools/check-spec-pages.mjs` | 6 个规范页均含用途/变体/状态/尺寸/文案规则/错误用法，状态覆盖矩阵 | 终端 |
| `node tools/check-immutability.mjs` | TDesign 依赖版本锁定值与 `package-lock.json` 一致、`node_modules` 中组件源码未改动、新增文件均在覆盖层白名单内 | 终端 |

## 设计说明

主题只用 CSS/WXSS 自定义属性覆盖实现：`<html>` / `<page>` 上的 `--td-*` 变量被 TDesign 组件内部引用，因此不需要改组件源码，也不需要提升依赖版本。token 名与 TDesign 变量名一一对应（`brand.color` → `--td-brand-color`，`font.size-title-extraLarge` → `--td-font-size-title-extraLarge`，保留驼峰段）。

## 与提案的差异

提案写的是 Figma 交付规范页。本仓库用**可编辑源文件 + 生成脚本**替代 Figma：`design/specs.json` 是唯一源数据，`design/build-specs.mjs` 生成 Markdown 与 SVG 两种规范页，SVG 里的文字是真实 `<text>` 文本层（可直接改字、可 diff），`tools/check-spec-pages.mjs` 逐页统计并校验这些文本层。差异与理由见 `SOLUTION.md`。

## 已知边界

- 小程序截图来自微信开发者工具的模拟器，不是真机；模拟器没有触屏悬停态，悬停/按下在 Web demo 页取证，小程序页逐格标注不适用原因。
- Web demo 的 `before` 态是 TDesign 默认 token 的真实底色，其部分默认组合本身不满足 AA（记账为基线，不作为交付缺陷）；`after` 态全部通过。
- 表格行分割线是装饰性分隔，按 WCAG 1.4.11 不适用（报 N/A）；输入框边框作为控件边界仍按 3:1 判定。

## 虚构声明

示例企业（云岭智造、澜图设计、北辰供应链）与负责人均为虚构，仅用于 demo；仓库不含真实个人信息、客户名称或密钥。

