# 会员空间平台 · 社交账号形象套件

虚构演示品牌「会员空间平台」的社交账号形象套件：头像、主页横幅、六个精选封面、三档简介文案、员工签名档与头像框模板，附可复跑的矢量生成器与验收判据。
全部数据为虚构示例，不含客户名、真实联系方式与任何密钥。

## 交付清单

| 类别 | 文件 | 规格 |
| --- | --- | --- |
| 头像（圆形） | out/avatar-round-1024.png、out/avatar-round-40.png | 1024x1024 母版 + 40x40 实测 |
| 头像（方形） | out/avatar-square-1024.png、out/avatar-square-40.png | 1024x1024 母版 + 40x40 实测 |
| 主页横幅 | out/banner-1584x396.png、banner-1500x500.png、banner-1200x675.png、banner-900x383.png | 四种尺寸，文件名即像素 |
| 精选封面 | out/cover-01-platform-intro.png 至 cover-06-faq.png | 512x512，六个主题 |
| 简介文案 | brand/bios.json、bios/bios.md | 30 / 70 / 150 字三档 |
| 员工签名档 | out/signature-900x300.png | 含照片示意位与示例字段 |
| 头像框 | out/frame-1024.png | 1024x1024 透明底 |
| 可编辑源文件 | design/*.svg（14 个） | 文字已转轮廓，无字体依赖 |

设计令牌：主色 #1F2A44、辅色 #E8DCC8、强调色 #E4572E，见 brand/tokens.json。

## 环境

- Python 3.11（脚本只用标准库 + 下列三方包）
- PyMuPDF 1.26.5（SVG 转 PNG，无需 Cairo 与浏览器）
- Pillow 13.0.0（缩放与接触表）
- pytest 8.4.2（测试）、fonttools 4.55.0（仅在重新提取字形时需要）

    python -m pip install -r requirements.txt

## 运行

从仓库根目录执行：

    python scripts/build_all.py

输出 14 个 SVG、16 张 PNG、3 张证据图与 preview.html，最后一行是 written 数量。

    python scripts/verify.py

运行 33 条验收判据，逐条打印 PASS/FAIL 与实测值，写 docs/checks/verify.log 与 verify.json；有失败时退出码为 1。

    python scripts/check_deliverables.py

打印每个交付文件的像素尺寸与字节数，写 docs/checks/deliverables.md。

## 测试

    python -m pytest -q

9 条用例：调色板环境变量覆盖、颜色校验、对比度基准、文案字数、手机号与邮箱规则可证伪、横幅命名与像素一致、封面版式一致、字形覆盖、以及全部判据通过的集成用例。

## 配置

可配置项只从环境变量读取，仓库内没有任何密钥或令牌：

| 变量 | 作用 |
| --- | --- |
| KIT_PRIMARY | 覆写主色，十六进制 |
| KIT_SECONDARY | 覆写辅色 |
| KIT_ACCENT | 覆写强调色 |
| KIT_FONT | 重新提取字形时使用的中文字体路径 |
| KIT_UI_FONT | 证据图里说明文字使用的字体 |

覆盖后重跑 scripts/build_all.py 即得到换色版本，无需改代码。

## 验收对照

| 验收标准 | 实现 | 判据 |
| --- | --- | --- |
| 头像 40x40 缩小后标识与文字可辨认，附截图 | 印章字「会」墨迹在 40 px 下高 23.7 px，对比度 10.53:1 | AC1-masters、AC1-40px、AC1-contrast、AC1-glyph-height、AC1-crisp、AC1-fidelity、AC1-crop-safe、AC1-evidence |
| 横幅四种尺寸并以尺寸命名 | 1584x396、1500x500、1200x675、900x383，文件名即尺寸，不写平台名 | AC2-sizes、AC2-vector、AC2-no-platform、AC2-key-visual |
| 六封面风格统一、图标矢量 | 同一底色、同一圆环半径、同一段弧，图标为 12 px 描边路径 | AC3-six、AC3-vector-icons、AC3-uniform、AC3-labels、AC3-sheet |
| 简介 30/70/150 字，不含电话邮箱与真实品牌 | 实测 26/52/103 字，统一「通过会员端联系管家」 | AC4-limits、AC4-no-contact、AC4-brand、AC4-channel、AC4-tone |

完整判据表见 docs/AC-MATRIX.md，证据图见 docs/checks/render/。

## 设计说明

- 文字全部转成轮廓路径，仓库不含字体文件；同一份 SVG 在任何机器上渲染结果一致，避免中文缺字。
- 头像用一枚「会」字印章承担标识与文字，字形外接框在 0.90 半径内，圆形与方形裁切都不会切到笔画。
- 四张横幅共用同一主视觉：拱门状同心弧、沙色印章圆盘与品牌字，四种版式只是重排，不是四套设计。
- 六个封面共用同一骨架，只有图标与标签不同；图标以 12 px 描边加一处强调色细节，保证缩到列表尺寸仍能分辨。
- 简介文案由 brand/bios.json 驱动，docs/tone-of-voice.md 给出五条语气原则与用词对照。

## 目录

    brand/      设计令牌、文案、字形轮廓
    kit/        生成器与判据（tokens / glyphs / svg / layout / render / metrics / build / verify）
    scripts/    构建、验收、清单三个入口
    tests/      pytest 用例
    design/     14 个可编辑 SVG
    out/        16 张导出 PNG
    bios/       文案定稿
    docs/       语气指南、判据矩阵、检查日志与证据图

## 已知边界

- 只提供静态形象物料与生成器，不含社交平台发布接口；尺寸按需求给定的四种横幅与 512 封面固定，改尺寸需改 brand/tokens.json 后重建。
- 印章字为单一汉字「会」，若品牌名更换需重新提取字形并重跑构建。
- 头像框为透明底 PNG，未打包成平台专属格式（如某些平台的边框配置），按图层自行套用。
- 文案中的「约 100 家会员企业」为虚构演示数据，上线前需替换为真实数字。
