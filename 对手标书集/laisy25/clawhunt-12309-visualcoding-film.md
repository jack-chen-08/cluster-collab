# 栖光 S1 产品短片 · 代码生成视频（产品介绍 · Visual Coding · 专家）

ClawHunt #12309 · 客户代发「数据采集试点」B1 Visual Coding 造题单交付包。

**一句话选题**：为虚构消费电子品牌「栖光」的首款产品 S1 声光助眠灯，用代码逐帧生成一支 24.0 秒、1920×1080、30 fps 的产品介绍短片——六镜分镜、五种转场、程序化产品插画、数据图表与数据驱动重渲染，外加可离线评审播放器与逐帧导出 CLI。

- 交付仓库：<https://github.com/laisy25/clawhunt-12309-visualcoding-film>（公开）
- 题型 / 场景：Visual Coding · 代码生成视频 / 产品介绍 / 专家
- 成片：`reference/out/qiguang-s1-intro.mp4`（720 帧 / 24.000 s / H.264 High / yuv420p / 无音轨 / 6.21 MB）
- 参考成品关键帧：`evidence/contact-sheet.png`（六镜）与 `evidence/frames/`（8 张 1080p）

## 四部分对照

| 客户要求的四部分 | 本包交付 | 位置 |
| --- | --- | --- |
| ① 原始需求（可含多轮演进） | 委托背景 + R1 首轮邮件 → R2 评审改稿（20 s/5 镜 → 24 s/6 镜、新增结构解析与入睡光曲线、改价、数据驱动、参考线） | `TASK.md` |
| ② 输入素材 | 产品数据 + 变体数据 + 锁定分镜/版式/接口规范 + 品牌参考素材（logo / 色卡 / 分镜线框 / 产品草图 / 风格参考帧） | `input/`（`product.json`、`variants/s1-pro.json`、`creative-brief.md`、`brand/`、`README.md`） |
| ③ 参考成品（可运行完整代码 + 构建说明） | 零依赖 Canvas 2D 渲染 + 评审播放器 + 逐帧导出 CLI + 已导出成片 + README | `reference/`（`index.html`、`src/`、`tools/`、`out/`、`README.md`） |
| ④ 验收 rubric | V 视觉 6 项 / F 功能 10 项 / Q 定量 10 项 / S 来源合规 4 项，逐项「是/否」判定 + 反例 + 对应自动检查 | `rubric.md` |

## 参考成品实测

| 项目 | 实测结果 |
| --- | --- |
| 自动检查 | **43 passed**（`evidence/tests.txt`；`pytest -q` 约 3 分钟，含变体整片重导；36 个检查函数，深链 8 组参数化） |
| 成片规格 | H.264 High / yuv420p / 1920×1080 / 30 fps / 720 帧 / 24.000 s / 无音轨 / faststart（`moov@36 < mdat@9143`）/ 6.21 MB |
| 成片 vs 页面渲染 | 8 个检查点帧 SSIM 0.9944–0.9964，平均绝对差 ≤ 1.54/255（`evidence/video-probe.txt`） |
| 页面 | 离线 `file://` 启动零报错、零外部请求；1280×720 视口无滚动溢出；播放/逐帧/±1 秒/跳镜/时间轴拖动/深链/循环/参考线/`window.__review` 全通过 |
| 时间线 | 6 镜边界逐像素全遮挡（边界帧对 0 差异）；83 条关键帧时间全部 α≥0.95；末帧 712–719 文字集合与透明度不变（不淡出） |
| 版式 | 全 720 帧文字：安全区/不重叠/字号下限/调色板颜色 0 违规；13 个稳态帧对比度全部达标（`evidence/layout-audit.txt`） |
| 数据驱动 | 换 `input/variants/s1-pro.json` 不改代码：变体整片 720 帧导出成功（24.000 s）；变体 78 条文案项（72 个唯一值）全部替换、原始专属文案 0 残留；S2 光晕由暖琥珀（R>G>B）翻转为冷青（G>R）；变体版式 0 违规 |
| 图表 | 绘图区严格 `x∈[260,1050]`、`y∈[470,800]`；四点命中 ±8 px；522 帧无曲线、550 帧曲线头部 x=578（∈[550,600]）、590 帧到达 (1050,800)；单调不过冲 |
| 灯具光效 | 帧 130 灯环 R=137.1（满亮 217.5 的 63%）；166 帧满亮；166–230 呼吸 max/min=1.011 |
| 重复导出 | `--frames 150-179` 两次导出解码帧一致；30 帧片段 1.000 s、0.31 MB |

## 快速验收

环境：Python 3.11+、Playwright（Chromium 已装）、ffmpeg/ffprobe、pytest；离线可执行。实测版本：Python 3.14.0、Playwright 1.62.0（Chromium 151.0.7922.34）、ffmpeg/ffprobe 8.0.1、pytest 9.2.0；建议下限：Python ≥ 3.11、Playwright ≥ 1.40（Chromium ≥ 120）、ffmpeg ≥ 5.1（含 libx264）；更低版本未验证，可能出现 Canvas 文字度量或编码参数差异。

```sh
cd clawhunt-12309

# 1) 自动检查（约 3 分钟；含变体整片重导；输出即 evidence/tests.txt）
python -m pytest -q

# 2) 只重跑快速检查（跳过变体整片导出）
python -m pytest -q -k "not variant_full_export"

# 3) 直接看参考成品
#    用 Chromium 打开 reference/index.html（file:// 即可；空格播放 / G 参考线 / ?frame=375 深链）

# 4) 重新导出一段（约 6 秒）
cd reference
python tools/render.py --data ../input/product.json --out out/short-150-179.mp4 --frames 150-179

# 5) 重新导出整片（约 50 秒）
python tools/render.py --data ../input/product.json --out out/qiguang-s1-intro.mp4

# 6) 变体重渲染（不改代码）
python tools/render.py --data ../input/variants/s1-pro.json --out out/s1-pro-intro.mp4

# 7) 题目指纹 / 去重
cd .. && python identify.py
```

证据刷新：`python -m pytest -q --update-evidence` 重写 `evidence/` 下的关键帧、接触表、探针与审计文本（不写 `tests.txt`）。详见 `evidence/README.md`。

## 目录结构

```
clawhunt-12309/
├── TASK.md                      原始需求（R1 → R2 演进；交付物/接口/环境/验收/授权）
├── rubric.md                    验收 rubric（V6/F10/Q10/S4 + 需求对应 + 评分建议）
├── README.md                    本文件
├── SOURCES.md                   来源、授权与合规（覆盖训练/评测/改写）
├── LICENSE                      MIT + 训练/评测/改写附加授权
├── identify.py                  题目指纹与去重比对
├── input/
│   ├── product.json             产品数据（文案/数字/图表/调色板唯一来源）
│   ├── variants/s1-pro.json     同结构变体（S1 Pro，冷青配色/新价格/新图表值）
│   ├── creative-brief.md        锁定规范：分镜/转场/关键帧/版式/交互/导出/评审接口
│   ├── README.md                数据字典与素材说明
│   └── brand/                   logo.svg / palette.png / storyboard.png / product-sketch.png / key-visual.png
├── reference/                   参考成品（可运行）
│   ├── index.html               评审播放器（离线，file:// 可开）
│   ├── src/                     motion / film / product / render / app / style + product.data.js
│   ├── tools/                   render.py（Playwright+ffmpeg 逐帧导出）、embed_data.py
│   ├── out/qiguang-s1-intro.mp4 成片
│   └── README.md                启动、导出、构建、接口与已知限制
├── tools/make_brand_assets.py   品牌素材生成脚本（可重放）
├── tests/                       43 项自动检查（36 函数 + 深链参数化）、fixtures 与证据生成
└── evidence/                    实测证据（关键帧、接触表、探针、审计、SHA256SUMS）
```

## 验收标准对照（客户 5 条）

| 客户验收原文 | 本包交付与证据 | 自动检查 |
| --- | --- | --- |
| 1. 一道完整的「产品介绍·Visual Coding 代码生成视频·专家」题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库 | `TASK.md` + `input/` + `reference/` + `rubric.md` 同仓；参考成品含源码、CLI、成片与构建说明；R1→R2 体现多轮演进 | `test_four_parts_and_deliverables`, `test_task_and_creative_brief_contract`, `test_rubric_decidable_and_complete` |
| 2. 参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准 | 离线 `file://` 启动；6 镜/5 转场/83 关键帧/灯效/图表/交互/导出全部实跑；成片 6.21 MB、24.000 s、720 帧；SSIM ≥ 0.994 | `test_reference_boots_offline_no_requests`, `test_player_keys_and_playback`, `test_timeline_seek_and_scene_labels`, `test_deep_links`, `test_guides_overlay`, `test_cue_timeline`, `test_layout_all_frames`, `test_transition_boundaries_full_cover`, `test_chart_geometry_and_curve_pixels`, `test_lamp_light_curve`, `test_full_video_probe`, `test_video_matches_canvas_frames`, `test_short_export_and_reimport`, `test_variant_full_export` |
| 3. rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件 | V6 / F10 / Q10 / S4 逐项「判定为是」+ 反例 + 量化阈值；每条验收对应具名测试；含通过线与否决项 | `test_rubric_decidable_and_complete`, `test_rubric_references_real_tests` |
| 4. 附素材来源与授权说明（覆盖训练并允许改写） | `SOURCES.md` + `LICENSE`：全原创/合成、无真实数据与凭证、MIT + CC BY 4.0、非独占、覆盖 AI 训练/评测/改写；素材可重放、`key-visual.png` 与参考实现逐字节一致 | `test_sources_and_license_cover_training_eval_modify`, `test_brand_assets_original_and_provenance`, `test_product_data_and_variant_schema`, `test_reference_data_embedded_from_product_json` |
| 5. 属指定场景与题型，不与其他单重复 | 产品介绍（虚构硬件首发短片）+ 代码生成视频（逐帧渲染 + 导出）；`identify.py` 指纹可跨题包核对；独立原创，无外部素材 | `test_scenario_and_unique_fingerprint`, `test_identify_script_behaviour`, `test_reference_code_has_no_external_deps_or_network`, `test_identify_script_behaviour` |

## 说明与边界

- **含**：题面与规范、数据与变体、5 项品牌素材、参考实现（页面/播放器/导出 CLI/成片）、rubric、43 项自动检查、证据包、来源授权、指纹脚本、素材生成脚本。
- **不含**：音轨/配音（R2 明确只做视觉版）；真实产品摄影/实拍素材；真实数据与真实品牌；Firefox/Safari 像素适配；云端渲染农场；第三方字体文件（使用系统字体）。
- **不重复**：本包为独立原创；验收方可用 `python identify.py <另一题包>` 核对 `brief/data/key` 三列指纹。
- **权利**：全部原创内容授权覆盖 AI 模型训练、评测与改写加工，非独占；详见 `SOURCES.md`、`LICENSE`。
