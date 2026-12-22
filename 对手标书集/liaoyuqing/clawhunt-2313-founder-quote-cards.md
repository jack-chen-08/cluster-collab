# 创始人播客金句卡视觉模板（工单 2313 / S5-IP-018）

4 套「金句卡」排版模板（竖版 1080×1440、方形 1080×1080 × 浅色/深色），每套含 **1 行 / 2 行 / 3 行** 三种正文排版状态，供会员空间平台的个人 IP 内容助手（渲染服务）直接套用。
仓库同时给出：Figma 源文件（.fig，12 个画板）、4 张标注 PNG、模板参数 JSON、字体许可证说明，以及生成这些产物的 Python 渲染器与 Figma 开发插件（同一份 tokens 驱动，避免设计稿与参数漂移）。

示例文案与说话人全部虚构（「林知远（虚构）」「周珂（虚构）」「示例科技有限公司」「虚构资本」），无任何真实个人信息或客户名称。

---

## 1. 交付物与验收对照

| 路径 | 内容 | 对应验收条款 |
| --- | --- | --- |
| `figma/2313-quote-cards.fig` | Figma 源文件：4 个 section × 3 个画板 = 12 个画板（1080 宽） | 条款 1 |
| `tokens/quote-cards.tokens.json` | 模板参数 JSON：坐标 / 字号 / 行高 / 颜色 / 最大行数，4 个模板齐全 | 条款 2 |
| `docs/FONTS.md` + `LICENSES/OFL-1.1.txt` | 字体名称 ↔ 许可证对照 + OFL-1.1 全文 | 条款 3 |
| `docs/screenshots/annotated/*-annotated.png` | 4 张标注稿（安全边距、元素框与编号、240×240 尺寸标注、右侧参数面板）：竖版 1700×1680、方形 1700×1320 | 交付物「标注 PNG」 |
| `docs/screenshots/renders/*.png` | 12 张渲染预览（4 模板 × 3 状态），1080 宽 | 自检 / 与渲染服务对照 |
| `docs/screenshots/states/*.png` | 三状态并排对照板（竖版、方形各一张） | 自检 |
| `renderer/` | 渲染器：字体解析、断行、绘制、标注、CLI | 复现 |
| `tools/build_tokens.py` | 生成 tokens（唯一真源） | 复现 |
| `tools/build_figma_plugin.py` | 由 tokens 生成 Figma 开发插件 | 复现 / Figma 落地 |
| `docs/fonts.lock.json` + `tools/check_fonts.py` | 字体构建锁（版本 + SHA-256）与一键校验 | 条款 3 补充 |
| `tests/` | 40 个契约与回归测试 | 测试结果 |

### 1.1 Figma 在线只读预览

- 链接：<https://www.figma.com/design/63YLlR8YN6yBqsC3Jgq2Z0/2313-Founder-Podcast-Quote-Cards>
- 权限：Share → **Anyone with the link → can view**（匿名可看，不需要登录或受邀；只读，不开放编辑）
- 文件内结构：页面 `2313 Quote Cards` → 4 个 section（竖版·浅色 / 竖版·深色 / 方形·浅色 / 方形·深色），每个 section 一行 3 个画板（1LINE / 2LINE / 3LINE），共 12 个画板
- 可访问性自检：`https://www.figma.com/api/oembed?url=<url-encoded 链接>` 返回 `title = 2313 Founder Podcast Quote Cards` 并给出缩略图 URL；若文件非公开，该接口会返回鉴权错误而不是标题
- 仓库内的 `figma/2313-quote-cards.fig` 是同一文件的本地副本，导入 Figma 即可编辑（File → Import）

---

## 2. 四个模板

| 模板 id | 画板 | 风格 | 调色板 | Figma section 名 |
| --- | --- | --- | --- | --- |
| `portrait-light` | 1080 × 1440 | 浅色 | `light` | 竖版 · 浅色 · portrait-light |
| `portrait-dark` | 1080 × 1440 | 深色 | `dark` | 竖版 · 深色 · portrait-dark |
| `square-light` | 1080 × 1080 | 浅色 | `light` | 方形 · 浅色 · square-light |
| `square-dark` | 1080 × 1080 | 深色 | `dark` | 方形 · 深色 · square-dark |

每个模板在 Figma 里是一行三个画板：`<id> / 1LINE`、`<id> / 2LINE`、`<id> / 3LINE`。

---

## 3. 三档正文排版状态（两种画板同一套字阶）

| 状态 | 正文字号 | 行高 | 最大行数 | 单行字数 | 容量（字） | 竖版正文 y | 方形正文 y |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1LINE | 64 px | 92 px | 1 | 14 | 14 | 525 | 347 |
| 2LINE | 56 px | 84 px | 2 | 16 | 32 | 487 | 309 |
| 3LINE | 48 px | 74 px | 3 | 18 | 54 | 460 | 282 |

- 容量 = 单行字数 × 最大行数，**覆盖需求区间 12–40 字**：一条 12 字的金句可用 1LINE 单行；40 字金句用 3LINE（40 ≤ 54）。
- 正文块整体在正文区（竖版 248–1056、方形 234–696）内**垂直居中**：`quoteY = regionTop + (regionH − blockH) / 2`，`blockH = 行数×行高 + 说话人间隔 + 姓名行高 + 4 + 身份行高`。
- 说话人只在正文下方 1 处出现，1/2/3 行状态下正文块的纵向位置随之变化（表中「正文 y」即居中后的结果）。

---

## 4. 元素几何（px，原点 = 画板左上角）

### 4.1 竖版 1080 × 1440

| 元素 | layer 名 | x | y | 宽 × 高 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 栏目名 | Header / 栏目名 | 88 | 104 | 420 × 44 | 30 px / 行高 44 / 字距 6 / 左对齐 |
| 期数 | Header / 期数 | 752 | 110 | 240 × 40 | 26 px / 行高 40 / 字距 2 / **右对齐** |
| 分隔线 | Rule / divider | 88 | 164 | 904 × 1 | `rule` 色 |
| 强调条 | Accent / bar | 88 | 200 | 72 × 8 | `accent` 色 |
| 正文区 | — | 88 | 248 | 904 × 808 | 垂直居中区（下边界 1056） |
| 金句正文 | Quote / 正文 `<state>` | 88 | 见表 3 | 904 × 行数×行高 | `quote-bold`，左对齐 |
| 说话人显示名 | Speaker / 显示名 `<state>` | 88 | 正文底 + 68 | 904 × 52 | 38 px / 行高 52 |
| 身份短语 | Speaker / 身份短语 `<state>` | 88 | 姓名底 + 4 | 904 × 38 | 26 px / 行高 38，`inkSecondary` |
| 二维码占位 | QR / 占位 240x240 | 752 | 1112 | 240 × 240 | 程序生成，虚线框占位 |
| 品牌标识占位 | Brand / 标识占位 240x64 | 88 | 1288 | 240 × 64 | 与二维码底边对齐 |

### 4.2 方形 1080 × 1080

| 元素 | layer 名 | x | y | 宽 × 高 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 栏目名 | Header / 栏目名 | 88 | 96 | 420 × 42 | 28 px / 行高 42 / 字距 6 |
| 期数 | Header / 期数 | 752 | 102 | 240 × 38 | 24 px / 行高 38 / 右对齐 |
| 分隔线 | Rule / divider | 88 | 152 | 904 × 1 | |
| 强调条 | Accent / bar | 88 | 186 | 72 × 8 | |
| 正文区 | — | 88 | 234 | 904 × 462 | 垂直居中区（下边界 696） |
| 金句正文 | Quote / 正文 `<state>` | 88 | 见表 3 | 904 × 行数×行高 | |
| 说话人显示名 | Speaker / 显示名 `<state>` | 88 | 正文底 + 56 | 904 × 48 | 34 px / 行高 48 |
| 身份短语 | Speaker / 身份短语 `<state>` | 88 | 姓名底 + 4 | 904 × 36 | 24 px / 行高 36 |
| 二维码占位 | QR / 占位 240x240 | 752 | 752 | 240 × 240 | |
| 品牌标识占位 | Brand / 标识占位 240x64 | 88 | 928 | 240 × 64 | |

### 4.3 边距与栅格

- 安全边距 **88 px**（四边），内容宽 **904 px** = 1080 − 88 × 2。
- 所有文字与占位框都落在安全边距内（`tests/test_tokens.py` 逐元素断言）。
- 期数右边界 752 + 240 = 992 = 1080 − 88，与右边距对齐。

---

## 5. 颜色

| token | 浅色 | 深色 | 用途 |
| --- | --- | --- | --- |
| `background` | `#F7F2EA` | `#12100E` | 画板底色 |
| `ink` | `#211C17` | `#F3ECE0` | 金句正文、说话人显示名 |
| `inkSecondary` | `#5C5348` | `#C4B8A7` | 身份短语 |
| `inkMuted` | `#8B7F70` | `#8B8073` | 期数、占位框标签 |
| `accent` | `#B24A2E` | `#E3A56A` | 强调条 |
| `rule` | `#DCD1C2` | `#3A342D` | 分隔线 |
| `qrFill` | `#EFE7DA` | `#1C1916` | 二维码占位底 |

对白底（`background`）的对比度（WCAG 2.1）：

| 组合 | 浅色 | 深色 | 结论 |
| --- | --- | --- | --- |
| `ink` | 15.16 : 1 | 16.17 : 1 | AAA（正文） |
| `inkSecondary` | 6.76 : 1 | 9.73 : 1 | AA（小字） |
| `accent` | 4.82 : 1 | 8.91 : 1 | AA |
| `inkMuted` | 3.51 : 1 | 4.91 : 1 | 浅色版作为**辅助提示**（期数 26 px 属大字，达标 3:1）；若验收要求所有小字 AA，把 `palettes.light.inkMuted` 改为 `#5C5348`（6.76:1）后重跑生成命令即可 |

---

## 6. 字体与许可证

| 用途 | 字族 / 字重 | 许可证 |
| --- | --- | --- |
| 金句正文 | 思源宋体 Bold（Source Han Serif SC Bold ≙ Noto Serif SC Bold） | SIL Open Font License 1.1 |
| 说话人显示名 | 思源黑体 SemiBold（≙ Noto Sans SC Bold） | SIL Open Font License 1.1 |
| 栏目名 / 期数 / 占位标签 | 思源黑体 Medium（≙ Noto Sans SC Medium） | SIL Open Font License 1.1 |
| 身份短语 | 思源黑体 Regular（≙ Noto Sans SC Regular） | SIL Open Font License 1.1 |

许可证全文：`LICENSES/OFL-1.1.txt`；字族、回退顺序、安装与再分发义务见 `docs/FONTS.md`。
字体文件不入库：渲染器按 `tokens.fonts.*.files` 在本机查找（`QUOTE_CARD_FONT_DIR` → `fonts/` → 系统字体目录），Figma 插件按可用字族回退（Noto Serif SC / Noto Sans SC 或思源同权）。缺字体时解析阶段直接退出并打印可操作报错（见 `docs/FONTS.md` 第 4 节），不会静默换成商业字体。

**版本可复现**：出图实际使用的 4 个字体文件（文件名、字节数、name 表版本号、SHA-256）记录在 `docs/fonts.lock.json`，一条命令核对：

```bash
python tools/check_fonts.py          # 4 项全 [match] 且退出码 0
python tools/check_fonts.py --json   # 机器可读，适合 CI
```

字体二进制合计约 50 MB，因此不入库；官方下载地址、替代字族顺序、OFL 再分发义务见 `docs/FONTS.md`。

---

## 7. 换行与对齐规则

1. **行首禁则**：闭合标点与尾随符号不出现在行首——`，。、；：？！）】」』》”’…—·,.!?;:)]}%`。
2. **行尾禁则**：开引号与开括号不留在行尾——`（【「『《“‘([{`。
3. **末行不孤字**：最后一行至少 2 个字（`minLastLineUnits = 2`），不足时把上一个字带下来。
4. **拉丁词不断开**：`Founder Podcast`、`EP.018` 这类词整体换行（tokenizer 以词为单位测量）。
5. **溢出即报错**：超过 `maxLines` 或单行宽度抛 `WrapOverflow`，由渲染服务决定降一档字号或人工截断——模板本身不静默截字。
6. **对齐**：金句、姓名、身份左对齐；期数与二维码右对齐；正文块整体在正文区内垂直居中。
7. **字数约束**：金句 12–40 字；说话人显示名 ≤ 8 字（需求给的身份短语上限 16 字用于身份行）。

断行由 `renderer/wrap.py` 的 `wrap_text()` 实现，测试见 `tests/test_wrap.py`（7 项，含禁则、末行孤字、拉丁词完整性）。

---

## 8. 模板参数 JSON 说明

顶层结构：

```
{ meta, fonts, palettes, rules, templates[4] }
```

| 字段 | 说明 |
| --- | --- |
| `meta` | 工单号、版本、单位（px）、坐标原点说明 |
| `fonts.<key>` | `family` / `style` / `weight` / `usage` / `license` / `licenseFile` / `files`（回退顺序） |
| `palettes.light` / `.dark` | 7 个颜色 token（见第 5 节） |
| `rules` | 安全边距、金句与说话人字数上限、栏目名与期数模板、断行禁则、末行最少字数 |
| `templates[]` | `id` / `name` / `nameEn` / `orientation` / `size{width,height}` / `palette` / `paletteValues` / `safeMargin` / `elements` / `states[3]` |

`templates[].elements` 每个元素字段：

| 字段 | 含义 |
| --- | --- |
| `layer` | Figma 图层名（与插件生成的名字一一对应，见下表） |
| `x`, `y`, `width`, `height` | 画板内坐标与尺寸（px） |
| `font`, `fontSize`, `lineHeight`, `letterSpacing`, `color`, `align` | 文字元素排版（`font` 引用 `fonts` 的键） |
| `text` | 栏目名 / 期数的示例内容 |
| `fill`, `stroke`, `strokeWidth`, `dash`, `radius` | 色块与占位框样式 |
| `label`, `labelFontSize`, `labelColor` | 占位框内的说明文字 |

`templates[].states[]` 每个状态字段：

| 字段 | 含义 |
| --- | --- |
| `id` | `1LINE` / `2LINE` / `3LINE` |
| `maxLines` | **最大行数**（需求点名字段） |
| `maxCharsPerLine` | 单行字数（= floor(正文宽 / 字号)） |
| `capacityChars` | 容量 = 单行字数 × 最大行数 |
| `quote` | 正文块的 `layer/x/y/width/height/font/fontSize/lineHeight/letterSpacing/color/align/maxLines/maxCharsPerLine/capacityChars/text` |
| `speaker.name` / `speaker.role` | 显示名与身份短语，含 `maxChars`（8 / 16） |

### 8.1 JSON ↔ Figma 图层名对照

| JSON | Figma 图层 |
| --- | --- |
| `elements["header.column"]` | `Header / 栏目名` |
| `elements["header.episode"]` | `Header / 期数` |
| `elements["rule.divider"]` | `Rule / divider` |
| `elements["accent.bar"]` | `Accent / bar` |
| `elements["qr.placeholder"]` | `QR / 占位 240x240` + `label / 二维码 240×240` + `label / 程序生成` |
| `elements["brand.placeholder"]` | `Brand / 标识占位 240x64` + `label / 品牌标识 240×64` |
| `states[i].quote` | `Quote / 正文 1LINE\|2LINE\|3LINE` |
| `states[i].speaker.name` | `Speaker / 显示名 1LINE\|2LINE\|3LINE` |
| `states[i].speaker.role` | `Speaker / 身份短语 1LINE\|2LINE\|3LINE` |
| `elements["background"]` | 画板 fill（无独立图层） |
| `palettes` | 各元素 fill 的十六进制色值（Figma 里已展开为具体填充） |

---

## 9. 复现（渲染器 / 标注 / 插件 / 测试）

环境：Python 3.11+、Pillow ≥ 10、Node.js（只用于 `node --check` 校验生成的插件脚本，可选）。

```bash
python -m pip install -r requirements.txt

# 0) 可选：核对本机字库与 docs/fonts.lock.json（缺字时这一步就会给出可操作提示）
python tools/check_fonts.py

# 1) 由设计常量生成 tokens（唯一真源）
python tools/build_tokens.py

# 2) 渲染 12 张预览 + 4 张标注稿 + 2 张三状态对照板
python -m renderer all

# 3) 由 tokens 生成 Figma 开发插件（code.js + manifest.json）
python tools/build_figma_plugin.py
node --check tools/figma-plugin/code.js   # 可选：语法校验

# 4) 跑测试
python -m unittest discover -s tests -t .
```

产物落点：`docs/screenshots/renders/`、`docs/screenshots/annotated/`、`docs/screenshots/states/`、`tools/figma-plugin/`。

---

## 10. Figma 里怎么用 / 怎么重新生成

1. Figma 桌面版或网页版 → 菜单 **Plugins → Development → Import plugin from manifest…**，选择 `tools/figma-plugin/manifest.json`。
2. 打开任意新设计文件，运行插件 **ClawForge 2313 Quote Cards**：插件会新建 `2313 Quote Cards` 页面，生成 4 个 section（每个 section 一行 3 个 1080 宽画板），并把画板选中、视图缩放到内容。
3. 需要交付源文件时：**File → Save local copy** 导出 `.fig`（本仓库的 `figma/2313-quote-cards.fig` 即由此产出）。

插件行为要点：

- 只读写当前文件的 `2313 Quote Cards` 页面，重复运行会先清空该页再重建（可反复迭代）。
- 文案与断行直接来自 `tokens` 与 `renderer/wrap.py` 的计算结果，所以 Figma 画板与 PNG 预览逐行一致。
- `networkAccess.allowedDomains = ["none"]`，插件不联网。

---

## 11. 测试结果

```text
$ python -m unittest discover -s tests -t . -v
Ran 40 tests in 1.092s
OK
```

测试覆盖：

| 文件 | 项数 | 覆盖点 |
| --- | --- | --- |
| `tests/test_tokens.py` | 13 | 4 模板齐全、三状态字阶递减、字段完整（含 `maxLines`）、几何在安全边距内、元素不重叠、QR 240×240、样例字数、对比度、许可证字段 |
| `tests/test_wrap.py` | 7 | 行首禁则、行尾禁则、末行不孤字、行宽、溢出抛错、拉丁词完整、1/2/3 行样例 |
| `tests/test_render.py` | 7 | 12 张预览尺寸精确、底色像素、幂等（sha256）、0.5 缩放、QR 与底色不同、标注尺寸、产物齐全 |
| `tests/test_figma.py` | 13 | `.fig` 是合法容器（canvas.fig/thumbnail.png/meta.json）、渲染范围 3640 宽、manifest 合法且离线、插件由 tokens 生成并内嵌同一断行、许可证全文完整、`docs/FONTS.md` 覆盖四个字族、`docs/fonts.lock.json` 字段齐全且 SHA-256 与文档一致、缺字体报错可操作 |

实测输出记录：`docs/checks/test-run.txt`；验收逐条落地：`docs/checks/acceptance.md`。

---

## 12. 已知边界（交付前请知悉）

1. **Figma 里的正文是「预断行文本」**：插件按渲染器算好的换行插入换行符，所以 Figma 内改字号不会自动重排。要改文案/字数，请改 `tokens` 或调用渲染服务重算，再重跑插件。
2. **占位框描边样式差异**：实测的 Figma 桌面构建拒绝对节点设置 `strokeDashes` / `strokeAlign`（抛 `object is not extensible`），插件对这两项做了 try/catch；因此 Figma 内占位框是实线细描边，而 PNG 预览与渲染服务仍按 `dash` 字段画虚线。JSON 字段不变，渲染服务不受影响。
3. **字体依赖本机安装**：仓库不分发字体二进制；Figma 需要本机有 Noto Serif SC / Noto Sans SC（或思源同权），渲染器按 `files` 回退。缺字体时渲染器会给出明确的缺字体报错。
4. **浅色版 `inkMuted` 对白底 3.51:1**：仅用于期数与占位提示（26 px 大字达标 3:1）；若要求所有小字达 AA，把该色改为 `#5C5348` 后重跑 `build_tokens.py` 与渲染命令。
5. **Figma 在线链接是「只读预览」**：链接对匿名访问者开放 can view，不接受编辑；需要编辑请用仓库里的 `.fig` 导入（File → Import）。若链接日后失效（免费空间权限调整），`.fig` 与 `docs/screenshots/renders/` 仍是完整证据。

---

## 13. 目录结构

```text
.
├─ figma/2313-quote-cards.fig          # Figma 源文件（12 画板）
├─ tokens/
│  ├─ quote-cards.tokens.json          # 模板参数 JSON（交付物）
│  └─ samples.json                     # 虚构示例文案与说话人
├─ renderer/                           # 渲染器：fonts / wrap / draw / render / annotate / __main__
├─ tools/
│  ├─ build_tokens.py                  # 设计常量 → tokens
│  ├─ build_figma_plugin.py            # tokens → Figma 开发插件
│  ├─ check_fonts.py                   # 核对本机字库与 docs/fonts.lock.json（SHA-256）
│  └─ figma-plugin/{manifest.json,code.js}
├─ docs/
│  ├─ FONTS.md                         # 字体与许可证说明（交付物）
│  ├─ fonts.lock.json                  # 出图所用字体的版本 + SHA-256（交付物）
│  ├─ screenshots/{renders,annotated,states}/
│  └─ checks/{acceptance.md,test-run.txt}
├─ LICENSES/OFL-1.1.txt                # SIL OFL 1.1 全文
└─ tests/                              # 40 个测试
```
