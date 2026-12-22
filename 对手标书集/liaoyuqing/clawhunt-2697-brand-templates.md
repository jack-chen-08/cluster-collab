# 会员空间平台 · 多图轮播与活动报名长图模板

订单 2697 交付物：一套可复跑的品牌模板工程。方图 1080×1080、3:4 竖图 1242×1656 各 5 种页型；活动报名长图宽 1080、高 3000–5000 px 自适应；社群转发小图 800×800 两款；外加 1 页套用说明。

所有内容均为虚构示例（活动名、时间、地点、嘉宾称呼），不出现真实人物与企业信息；二维码只画占位框。

## 快速开始

```bash
npm ci          # 只依赖 @resvg/resvg-js 2.6.2（本地渲染 PNG，不联网、不加载系统字体）
npm run build   # 写 SVG 源文件 + 渲染 PNG + 生成 manifest.json
npm run verify  # 逐条打印 AC 状态 + 每张 PNG 实测 MEASURE 行，写 docs/checks/ac-states.log 与 sizes.txt
npm test        # node --test，14 条用例把 AC 固化成断言
npm run check   # build + verify + test 一次跑完
```

Node 18+（实测 v26.13.1）。首次构建如果 `assets/fonts/` 下缺子集字体会调用 `python scripts/subset_fonts.py`（需要 fonttools），仓库已带好三档子集字体，正常不用重跑。

## 目录

```
src/            生成器：tokens 设计令牌 / text 度量换行 / components 组件 / pages 5 页型 / long 长图 / social 小图 / guide 说明页 / build 构建
content/        每张图的虚构内容示例（改这里就能换文案）
templates/      SVG 可编辑源文件（Illustrator、Figma、Inkscape 均可直接打开改）
exports/        PNG 成品，按内容命名
assets/fonts/   Noto Sans SC 子集（SIL OFL 1.1，可商用），每档约 150 KB
docs/           usage.md 与 checks/ac-states.log、checks/sizes.txt（PNG 实测尺寸）
tests/          node --test 用例
scripts/        verify 核对脚本、字体子集脚本
manifest.json   构建产物清单：画幅、页型、文件路径、长图高度与模块坐标
```

## 交付物对照

| 需求 | 产物 |
| --- | --- |
| 方图轮播 1080×1080 · 5 页型 | `templates/square/01-cover … 05-ending.svg`、`exports/square-*.png` |
| 3:4 竖图 1242×1656 · 5 页型 | `templates/portrait/01-cover … 05-ending.svg`、`exports/portrait-*.png` |
| 组件化活动报名长图 | `templates/long/*.svg`：议程 3 项（公开）、8 项（会员专享）、4 项（闭门会）三份导出 |
| 社群转发小图 800×800 两款 | `templates/social/social-preview.svg`（活动预告）、`social-deadline.svg`（报名截止提醒） |
| 1 页套用说明 | `templates/guide-1p.svg` / `exports/usage-guide.png` |

## 怎么改

- **换文案**：改 `content/*.json`，重跑 `npm run build`。轮播张数 3–9，长图议程 3–8 项，越界构建会直接报错。
- **换颜色**：`src/tokens.mjs` 里的 `BRAND`，改一处三画幅同步生效。
- **换页型排版**：`src/pages.mjs` 的 `LAYOUT`（每种画幅一组锚点）与 `FORMATS.*.type`（字号表）。
- **长图模块增删**：`src/long.mjs` 的 `composeLong` 里模块数组；每个模块返回 `{ key, height, draw }`，高度按内容算，整图高度夹在 3000–5000 px。

## 视觉与合规

- 主色 #1F2A44、辅色 #E8DCC8、强调色 #E4572E、浅底 #F7F3EC、深底 #141B2E。
- 字体 Noto Sans SC（SIL OFL 1.1，可商用），Regular 400 / Medium 500 / Bold 700。
- 嘉宾全部是几何剪影 + 「嘉宾 A（虚构）」这类称呼；SVG 里没有任何 `<image>`、base64 或真实照片。
- 活动类型标签三种：公开（砂底深字）、会员专享（深底砂字描边）、闭门会（透明底橙字橙边）。

## 对接点

本单只交付设计模板，不接后端与数据库，因此没有接口桩需要 mock。若后续要接活动数据，只需把 `content/*.json` 换成接口返回的同等结构（见下），渲染层无需改动：

```json
{
  "act": { "name": "…", "time": "…", "place": "…", "badge": "public|member|closed" },
  "agenda": [{ "time": "14:00", "title": "…", "speaker": "…" }],
  "guests": [{ "name": "嘉宾 A（虚构）", "note": "…" }],
  "notes": ["…"]
}
```

## 许可

模板代码与 SVG 可自由用于本项目交付；字体为 Noto Sans SC，遵循 SIL OFL 1.1，随附 `assets/fonts/`。
