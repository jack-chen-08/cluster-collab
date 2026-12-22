# 联合标识规范 · 合作方标志墙（S2-BRAND-004）

一套可直接落地的联合标识（co-branding）规范：四种并列方式、视觉等高算法、3/6/12/24 格标志墙组件、不规范标志的处理流程，外加一份 10 页可打印规范页。全部标志为虚构占位字标，不含任何真实企业标识。

## 交付物

| 路径 | 说明 |
| --- | --- |
| `spec/2714-co-branding-spec.pdf` | 规范页 PDF，10 页 A4 横向，文字可选中、可搜索 |
| `spec/svg/pages/p01..p10.svg` | 规范页矢量源，逐页可单独使用 |
| `spec/svg/figures/*.svg` | 12 张规范图（4 种并列 + 4 种标志墙 + 替换前后对照） |
| `spec/screenshots/*.png` | 同上内容的位图预览，便于直接贴进邮件/文档 |
| `spec/spec-page.html` | 规范页的打印宿主页（PDF 由它经 Edge 无头打印而来） |
| `figma/manifest.json` + `figma/code.js` | 可导入 Figma 的本地插件，运行即生成「04 联合标识」页面 |
| [在线 Figma 文件](https://www.figma.com/design/7BZ1QOkJCp4lqFZsTN1agh/2714-Co-branding-Spec-Builder) | 真实设计文件（页面「04 联合标识」），共享权限 Anyone with the link → **can view** |
| `figma/2714-co-branding.fig` | Figma 源文件，`File → Save local copy…` 导出，372,424 B，sha256 `028b3b567e2ec7280a125debbe8b6dba913e74e8d40fd7b8cb6099bc726a0322` |
| `out/evidence/figma/*` | 在线文件与 `.fig` 的匿名访问验证输出、组件实例级替换截图（3 / 12 两档） |
| `data/brand-spec.json` | 唯一参数源：H、X、间距、网格、限幅 |
| `data/placeholder-logos.json` | 18 个虚构合作方 + 1 个虚构平台标志的构造数据 |
| `data/visual-height-report.json` | 视觉等高实测表（面积、ρ、s、显示高度） |
| `out/evidence/swap/*` | 四套标志墙的替换前后对比证据：每套 before / after / compare 三张 PNG + 一份逐格几何报告 |
| `tools/` | 生成与自检脚本（纯 Python 3.11 + Pillow） |

## 快速开始

```powershell
cd repo
python tools/build.py            # 重新生成 SVG / PDF / 插件 / 报告
python tools/validate_spec.py    # 29 项自检，全 PASS 才返回 0（tools/verify.py 等价）
python tools/visual_height.py --check   # 复算 18 个标志的等高系数
python tools/screenshots.py      # 另存 14 张 PNG 预览
python tools/make_swap_evidence.py      # 生成 3/6/12/24 四套替换前后证据与逐格报告
```

实测（Python 3.11 / Pillow / Microsoft Edge 无头打印）：

```
$ python tools/validate_spec.py
PASS 1X 定义 = H/2                                    X=32 H/2=32.0
PASS 并列间距均为 X 的倍数                                   A 1X / B 0.75X / C 0.75X
PASS 分隔线 1px 内含于 1X 净距（两侧各 15.5px）                  两侧 15.5px + 线 1px = 1X
...
PASS 四套替换证据几何差异为 0（重算）                    3格:d0/f0 6格:d0/f0 12格:d0/f0 24格:d0/f0
PASS 替换证据文件齐备（12 图 + 4 报告）                 16 个文件
29 项检查，通过 29 项，失败 0 项

$ python tools/visual_height.py --check
目标高度 H = 64px · 基准面积 A平台 = 2091.5 · 目标密度 0.95 · 限幅 0.80–1.15
复算一致：18 行，容差 0.005；触限幅 0 个
```

## 参数口径

| 名称 | 值 | 说明 |
| --- | --- | --- |
| H | 64px | 平台标志的视觉高度，所有尺寸的基准 |
| X | 32px | 并列间距单位，X = H/2 |
| A 横向并列 | 1X = 32px | 中间一条 1px 分隔线，线高 0.75H = 48px，两侧各 15.5px |
| B 上下排列 | 0.75X = 24px | 中间一条 1px 分隔线，线宽 0.5 × 平台标志宽 |
| C「×」联名 | × 高 0.5H，两侧各 0.75X | × 用 ink500，与两侧标志中心对齐 |
| D 三级 | 1 : 0.75 : 0.625 | 主办 / 协办 / 支持，行间 1.5X、1X，层级标签左对齐固定宽度 |
| 安全边距 | 1.5X = 48px | 锁合体四周最小留白 |
| 视觉等高 | s = √(A目标 / A标志) | A目标 = 0.95 × A平台，s 限幅 0.80–1.15 |

## 标志墙替换稳定性证据

`out/evidence/swap/` 下是四套模板的「替换前 / 替换后」成对证据，回答同一个问题：换掉合作方之后，网格还在不在。

| 套数 | 替换前（A 组） | 替换后（B 组） | 证据 |
| --- | --- | --- | --- |
| 3 | 占位清单原名 3 个 | 2 / 11 / 6 字变体 | `3-before.png`、`3-after.png`、`3-compare.png`、`3.md` |
| 6 | 原名 6 个 | 2 / 11 / 6 字变体 | `6-*.png`、`6.md` |
| 12 | 原名 12 个 | 2 / 11 / 6 字变体 | `12-*.png`、`12.md` |
| 24 | 原名 18 个（余 6 格留空） | 2 / 11 / 6 字变体 | `24-*.png`、`24.md` |

- **怎么证明没变**：单元格矩形不是「按设计稿写死」，而是渲染完从图元里反查（`extract_cells`），A / B 两组逐格比对 x / y / w / h，差异必须为 0；字号按模板固定（标志高 = 0.34 × 单元格高，中文 0.44 × 标志高），与名称长度无关，font_diff 也必须为 0。
- **超长名字怎么办**：B 组特意混入 10–11 字的长名，四套分别有 1 / 2 / 4 / 6 个单元格触发省略号——只截字加「…」，不缩字号、不改格位。
- **compare 图**：左右并排，红框标出每个单元格边界（左实线、右虚线），底部写明网格 / 单元格 / 内边距 / 间距 / 字号均未改变。
- 机器断言在 `python tools/validate_spec.py` 里重算一遍，报告里的 `逐格几何差异：0` 与 `断言：通过` 也会被校验。

## 在 Figma 里使用

**看成品（不需要安装任何东西）**：[在线 Figma 文件](https://www.figma.com/design/7BZ1QOkJCp4lqFZsTN1agh/2714-Co-branding-Spec-Builder)，只读 can view，页面「04 联合标识」（页面 node-id `1:2`）。

**拿源文件**：`figma/2714-co-branding.fig` 用 Figma 文件浏览器导入（或拖进窗口）即可打开，结构与在线文件一致（`canvas.fig` 头为 `fig-kiwi`，`meta.json` 里的 `file_name` / `exported_at` 见 `out/evidence/figma/fig-extract/`）。

**自己重跑插件**：

1. Figma 桌面版或网页版，菜单 `Plugins → Development → Import plugin from manifest…`，选择本仓库的 `figma/manifest.json`。
2. 运行插件 `2714 Co-branding Spec Builder`，它会在当前文件里新建（或复用）页面「04 联合标识」，写入 4 种并列规范图、视觉等高五步、4 个标志墙组件、处理流程与 18 行清单。
3. 标志墙是嵌套组件：`Cell/*` 是单元格，`Wall/3|6|12|24` 由单元格实例拼成。换内容时只替换实例里的 `slot`，网格参数不动。
4. 插件不联网，所有数据内联在 `code.js`；改数据后重跑 `python tools/build.py` 即可重新生成。

> **返修轮 1 说明（v1 结论有误，已更正）**：v1 判断「键盘输入进不了 Figma 画布」不成立——真实原因是中文输入法吞掉了空格与字母（键入 `2714 Co-branding Spec Builder` 会掉成 `Co-brandingSpecBuilder`）。改用剪贴板粘贴（`Ctrl+V`）后输入正常，插件随即在本机 Figma 桌面版里真实跑通，页面「04 联合标识」由插件生成；随后用 `Share → Anyone with the link → can view` 取得只读链接、`File → Save local copy…` 导出 `.fig`。匿名校验与截图见 `out/evidence/figma/README.md`。
>
> 顺带修掉一个真实缺陷：插件在 `documentAccess: "dynamic-page"` 下调用 `figma.currentPage = page` 会抛 `Cannot call with documentAccess: dynamic-page. Use figma.setCurrentPageAsync instead.`，已改为按名查页 + `await figma.setCurrentPageAsync(page)` 的幂等写法，`figma/src/plugin.js` 与构建产物 `figma/code.js` 同步更新。

## 虚构数据声明

平台方「汇屿空间」与 18 个合作方（示例科技、示例资本、星桥数据、蓝湾实业、云杉咨询、拓远物流、明澜传媒、恒穗农业、北辰医疗、澄合教育、屿见文旅、森野食品、拓朴能源、汇川智造、青禾生物、有余金融、白鹭设计、三川零售）均为虚构名称，图形由 `tools/spec_lib.py` 的图形构建器按参数生成，与任何真实企业标识无关。`tools/validate_spec.py` 会扫描规范页文本，确认真实企业名不出现。

## 字体与许可

代码与规范页正文：MIT（见 `LICENSE`）。字体：Noto Sans SC（SIL Open Font License 1.1），只使用本机已安装的字体文件，不随仓库分发字体文件本身，详见 `NOTICE-fonts.md`。

## 已知限制

- PDF 由 Microsoft Edge 无头打印 HTML 得到，需要本机装 Edge；没有 Edge 时 `python tools/build.py --no-pdf` 仍会生成全部 SVG。
- 视觉等高用二值化面积法，密集细笔画（如 grid、cog）在 16px 下仍需人工复核，规范页第 5 步给了复核清单。
- Figma 插件用 `createNodeFromSvg` 还原标志图形，字体若本机缺失会依次回退到 Source Han Sans CN / Microsoft YaHei / Inter。
