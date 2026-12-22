# 会员空间平台 · 新会员欢迎礼盒（ClawHunt #2719）

一套可直接下厂的新会员欢迎物料源文件：天地盖礼盒刀版与画面、8 枚模切贴纸、单色帆布袋、
A5 笔记本、100×100 mm 无缝图案单元，全部矢量、CMYK、3 mm 出血，并附带可复跑的验收脚本。

品牌为虚构的「会员空间平台」，色板 #1F2A44 / #E8DCC8 / #E4572E，全案不含真实品牌名或第三方商标。

## 目录

| 路径 | 内容 |
| --- | --- |
| `box/` | 礼盒刀版 1:1、面纸 306×226（TrimBox 300×220）、盒盖与内盖画面 |
| `stickers/` | 8 个贴纸源文件（art + diecut 双图层）、模切线汇总页 |
| `tote/` | 帆布袋 380×420 正面 / 反面 |
| `notebook/` | A5 封面与扉页（入驻日期、我的第一个对接需求） |
| `pattern/` | 无缝图案单元、反例、2×2 拼接测试图 |
| `press/` | 全部印刷用 PDF（CMYK、出血、TrimBox、可选图层） |
| `renders/` | 150–200 dpi 预览图与整套接触印相 |
| `docs/spec.md` | 每件物品的材质、工艺、颜色数、印刷方式 |
| `docs/checks/` | 验收脚本的输出留档 |
| `src/` | 生成脚本（reportlab + PyMuPDF） |
| `tools/check.py` | 验收断言，逐条打印 PASS 与实测数值 |
| `assets/fonts/` | Noto Sans SC（SIL OFL 1.1） |

## 复现

```bash
python -m pip install -r requirements.txt
python src/make_all.py     # 重新生成 box/ stickers/ tote/ notebook/ pattern/ press/ renders/
python tools/check.py      # 跑全部验收断言，输出 docs/checks/*.txt
```

`tools/check.py` 退出码 0 表示全部断言通过；它直接读 PDF 与 SVG，不做人工判读：

- 页面尺寸读 MediaBox / TrimBox 并换算成毫米，出血取两者之差；
- 对 8 个贴纸与 2 个图案印刷 PDF 逐文件核对 MediaBox / TrimBox（成品 + 每边 3 mm），并把 PDF 按 300 dpi 渲染，检查四边最外沿的像素确有画面抵达；
- 折线数、模切线数、内衬卡位数从矢量路径与图层里数；
- 单色性统计 PDF 内容流里实际出现的 CMYK 值个数，并确认不含 RGB 与透明度；
- 无缝性把 100×100 mm 单元按 2×2 拼接后按 300 dpi 栅格化，比较接缝处相邻像素与内部像素；
- 规格表逐行比对 `docs/spec.md` 的颜色数与 SVG 实测色值。

## 规格

- 礼盒外尺寸 300×220×60 mm：盖 45 mm + 底 28 mm − 搭接 13 mm = 60 mm；底盒内空按 1.5 mm 间隙放 297×217 mm。
- 内衬卡位 6 处（60×6 mm 与 6×60 mm 各三处），刀版图标注折线、出血与卡位位置。
- 贴纸：7 枚圆 60 mm + 1 枚椭圆 90×50 mm，每枚独立模切线图层，画面相对模切线外扩 3 mm 做出血，印刷页 = 成品 + 每边 3 mm（圆 66×66 mm、椭圆 96×56 mm）。贴纸 03 为白底，出血区用同版藏青细环把画面带到出血线，模切后不留在成品上。
- 帆布袋 380×420 mm，单色 #1F2A44，正反两面各一稿。
- 图案单元 100×100 mm，元素跨越单元边界并在相邻单元重复，2×2 拼接后接缝像素差与内部一致；印刷稿 `press/pattern-2x2.pdf`（206×206 mm）与 `press/pattern-wrap.pdf`（606×606 mm）为成品尺寸 + 每边 3 mm 出血，图案在出血区按同一周期继续循环。
- 字体 Noto Sans SC，SIL OFL 1.1，许可证随附于 `assets/fonts/OFL.txt`。

## 说明

交付为源文件而非 Figma 链接：印刷厂直接使用 `press/` 下的 PDF，设计修改用 `src/` 重跑即可，
矢量源为 SVG（不提供 .ai，Illustrator 可直接打开 SVG）。预览图为平面展开示意，非 3D 效果图。
