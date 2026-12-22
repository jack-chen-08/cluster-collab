# 回澜台 · 江口潮汐纪念馆 —— 建筑漫游 · Visual Coding 3D 场景 · 专家

> **ClawHunt #12870** ｜ 客户代发「数据采集试点」B1 Visual Coding 造题单 ｜ 场景：建筑漫游 ｜ 难度：专家 ｜ 交付仓库：`deliveries/clawhunt-12870/`（公开镜像：<https://github.com/laisy25/clawhunt-12870-huilang-terrace>）

## 0. 60 秒验收（干净环境）

```bash
cd deliveries/clawhunt-12870
python -m pytest -q                                  # 预期：53 passed in ~89 s
python -m http.server 8080 --bind 127.0.0.1          # 打开 http://127.0.0.1:8080/reference/index.html
# 或直接双击 reference/index.html（file:// 可开）
```

预期：`53 passed in ~89 s`；页面 1 s 内就绪（默认黄昏海堤，无外链/无控制台报错）。环境版本/开关见 `evidence/ENVIRONMENT.md`，证据索引见 `evidence/INDEX.md`；人工 5 分钟复核见 `rubric.md` §6。

要的**不是业务系统，而是一道题**：为「建筑漫游 · Visual Coding 3D 场景 · 专家」造一道完整、可判定、可复现的题——原始需求（三轮演进）、输入素材（参数化建筑数据/平面图/视觉规范/8 张参考图/文案）、参考成品（可运行的零依赖 WebGL2 建筑漫游）、验收 rubric（V/F/Q/S 共 38 项是/否判据）——四部分同仓，另附独立 oracle 与 53 项自动验收。

## 1. 四部分在哪里

| 客户要求的四部分 | 交付物 | 位置 |
| --- | --- | --- |
| ① 原始需求（像真实委托，可含多轮演进） | 委托背景 + **R1 立项 → R2 评审改稿 → R3 终版验收口径** + §4 可验收契约（21 条需求 → rubric/用例映射） | [`brief.md`](brief.md) |
| ② 输入素材（参考图/设计稿/数据/文档） | `building.json`（22×22 m 序厅、30×15 m 镜池、塔、亭、导览、三档光照、界面文案）、`exhibits.json`（5 件虚构展品）、`palette.json`、`copy.md`（文案规范）、`design/plan.svg`（总平面 1:320）、`design/VISUAL_SPEC.md`（相机/投影/接口/小地图/HUD 规范）、`reference/ref-01..08.png`（8 张目标画面） | [`input/`](input/README.md) |
| ③ 参考成品（可运行完整代码 + 构建说明） | 零构建/零依赖/零外网的单页 WebGL2 建筑漫游：自研渲染器（阴影贴图 + 平面反射 + 剖切 + 程序化图集 + 海面）、5 站自动导览、剖面、三档光线、5 件展品与档案、8 分区足迹与小地图、桌面+移动端 HUD；`file://` 直开可运行 | [`reference/`](reference/README.md) |
| ④ 验收 rubric（视觉/功能/定量，是/否判定） | **V 视觉 10 条 / F 功能 14 条 / Q 定量 10 条 / S 来源合规 4 条**（合计 100 分）+ 6 项阻断闸门 + 五条客户验收原文对照 + 反例 + 人工复核清单 | [`rubric.md`](rubric.md) |

**正式发题给作答者时，只给 `brief.md` + `input/` + `rubric.md`**；`reference/`、`tests/`、`scripts/`、`evidence/` 由验收方保管（同仓便于交付与复核）。

### 1.1 需求 → rubric → 用例映射（摘要）

| 需求轮次 | 内容 | rubric 项 | 代表用例 |
| --- | --- | --- | --- |
| R1 立项 | 离线可开、场景还原、自由漫游/碰撞、参考图、确定性 | V1–V4、F1–F4、S1、Q2 | `test_app_boots_clean_without_external_requests`、`test_free_roam_wasd_speed_and_wall_collision`、`test_collision_and_zones_match_oracle_grid` |
| R2 评审改稿 | 5 站导览、剖面、三档光线、镜池倒影、展品/文字、观潮亭收尾 | V4–V9、F5–F8、F12、Q3–Q5 | `test_tour_timeline_poses_match_oracle`、`test_cutaway_hides_roof_and_restores_exactly`、`test_pool_reflection_mirrors_scene` |
| R3 终版验收 | 数据驱动、展品档案、设计数据、足迹小地图、移动端、错误态、参考图复现、离网、来源授权 | V10、F9–F14、Q1、Q6–Q10、S1–S4 | `test_variant_data_driven_stats_and_style`、`test_data_modal_matches_oracle_stats`、`test_mobile_layout_no_overflow`、`test_reference_images_match_current_render`、`test_sources_and_licenses_cover_training_and_rewrite` |

逐条（21 条需求 → rubric 项 → 用例）：`brief.md` §5 契约表 + §5.1 编号速查；`rubric.md` §5.1 一页映射；`evidence/mapping.csv`（21 行机器可读）；人工验收：`evidence/MANUAL_ACCEPTANCE.md`。

> **计数口径**：`rubric.md` 38 项判据（V 10 / F 14 / Q 10 / S 4，100 分）+ 6 项阻断闸门；自动验收 53 个测试函数（`test_site.py` 39 + `test_package.py` 14）。二者非一一对应（一个测试可覆盖多条判据，一条判据也可由多个测试支撑）；`test_rubric_decidable_and_mapped` 校验每条判据 ≥1 个真实用例、无未被引用的测试。点位与阈值明细：`evidence/QUANT_POINTS.md`。

## 2. 最短验收（复制即跑）

环境：Windows 11 x64、Python 3.14（实测）、pytest 9.2、Playwright 1.62 + Chromium（WebGL2 / SwiftShader）；无需 Node、无需联网。参考成品本身**不需要** Python/Node。

```bash
cd deliveries/clawhunt-12870
python -m pytest -q                       # 53 passed（约 89 s；见 evidence/tests.txt）
python tests/oracle.py                    # 独立复算：统计/导览时间线/碰撞抽查/对比度（evidence/oracle.txt）
python scripts/sync_data.py --check       # input ↔ reference/data 镜像一致
python scripts/build_plan.py --check      # plan.svg 由数据复现
python identify.py --check                # 题包指纹与 evidence/identify.txt 一致
python scripts/make_evidence.py --check   # oracle/identify/cross-check/MANIFEST 与仓库一致
```

手动看参考成品：

```bash
# 方式 A：直接双击 reference/index.html（file://，内嵌数据兜底）
# 方式 B：起本地静态服务
python -m http.server 8080 --bind 127.0.0.1
# 打开 http://127.0.0.1:8080/reference/index.html
#   1) 默认黄昏起点 → 看镜池、檐廊、潮汐塔、石碑；
#   2) 点「开始导览」/ T → 5 站（海堤望楼→镜池栈桥→檐廊听潮→潮汐序厅→观潮亭）；
#   3) 点「剖面」或 C → 拖到 1.6 m 露出序厅；「夜」看星空与塔灯；
#   4) 走进序厅靠近展品按 E 看档案；「设计数据」核对 12 行；
#   5) 窗口缩到 390×844 试摇杆与底部抽屉。
```

换数据（不改代码）：

```bash
# 同一服务下打开：
# http://127.0.0.1:8080/reference/index.html?test=1&building=../tests/fixtures/variant-building.json&exhibits=../tests/fixtures/variant-exhibits.json&palette=../tests/fixtures/variant-palette.json
# 期望：26×18 m 序厅 / 8 柱 / 34×13 m 镜池 / 4 站 · 32.5 s / 4 件展品（EX-01 回声钟）/ 色板换为 #e6a15c
```

## 3. 包里有什么

| 路径 | 内容 |
| --- | --- |
| `brief.md` | 原始需求（R1–R3）与 §4 可验收契约 |
| `rubric.md` | 验收 rubric（38 项是/否，100 分；6 项阻断闸门） |
| `input/` | 输入素材：3 份 JSON、`copy.md`、`design/plan.svg`、`design/VISUAL_SPEC.md`、`reference/ref-01..08.png`、`README.md` |
| `reference/` | 参考成品：`index.html`、`styles.css`、`src/{math,model,atlas,geometry,gl,app}.js`、`data/*`、`README.md` |
| `tests/` | `oracle.py`（独立复算）、`test_site.py`（38 条浏览器验收）、`test_package.py`（14 条题包/来源验收）、`fixtures/`（换数据变体） |
| `scripts/` | `sync_data.py`、`build_plan.py`、`make_variant.py`、`render_reference.py`、`capture_evidence.py`、`make_evidence.py` |
| `evidence/` | `tests.txt`、`oracle.txt`、`identify.txt`、`cross-check.txt`、`peer-compare.txt`、`cross-browser.txt`、`ENVIRONMENT.md`、`MANIFEST.sha256`、`INDEX.md`、`screenshots/`（25 张验收截图） |
| `SOURCES.md`、`LICENSE`、`LICENSE-DOCS.md`、`identify.py` | 来源/授权（覆盖 AI 训练、评测与改写）、MIT + CC BY 4.0 + CC0、内容指纹 |

## 4. 参考成品实测（本机 Windows 11 / Chromium 137 / SwiftShader）

| 项目 | 实测结果 |
| --- | --- |
| 自动验收 | **53 passed / 88.9 s**（原始日志 `evidence/tests.txt`；39 条浏览器验收 + 14 条题包/来源验收） |
| 跨浏览器冒烟 | Chromium 151 / Firefox 153 / WebKit 26.5（Playwright headless）各 8 项检查全过（`evidence/cross-browser.txt`）；真机/硬件 GPU 未跑 |
| 独立 oracle 对拍 | 导览 40 个时刻误差 <2e-3；碰撞/分区 300+ 点 0 失配；变体 4 站/32.5 s；对比度 8.4–14.5:1 |
| 参考图复现 | 8 张参考图与当前渲染一致（桌面逐像素；移动端仅 0.1% 像素 1px 字体 hinting 差异） |
| 视觉 | 三档光线（夜亮度 35.7 vs 黄昏 94.1 vs 午后 127.3）；S5 落日/夜月投影落在 oracle 位置；剖面 2.6 m 关掉后逐像素还原；镜池反射只影响池面且柱/墙镜像落在 oracle 落点 |
| 数据驱动 | 变体（26×18 m 厅、8 柱、34×13 m 池、4 站、4 展品、换色板）不改代码全自适应；统计/碰撞/导览/展品/样式均切换 |
| 移动端 | 390×844 无滚动溢出；摇杆/拖拽/导览/抽屉/弹窗全通过；无重叠 |
| 离网/零依赖 | `file://` 直开可用；运行期 0 外部请求；无第三方库/字体/图片 |
| 规模 | 场景约 1.2 万三角形；参考成品源码 3,428 行（HTML 159 / CSS 341 / JS 2,928）；测试+oracle+脚本约 3,600 行；题包约 9.0 MB（含 8 张参考图与 25 张截图） |

## 4.1 验证范围与降级口径

- **正式验收**：Windows 11 x64 + Chromium 151（Playwright 1.62，WebGL2 via SwiftShader）执行 `scripts/run_tests.py`（53 项）；8 张参考图与当前渲染逐像素比对。
- **跨浏览器冒烟**：同机 Playwright headless 的 Chromium 151 / Firefox 153 / WebKit 26.5 各跑起点→S2 桥站→导览步进→展品档案，8 项状态/WebGL 错误/控制台检查全过（`evidence/cross-browser.txt`，截图 `evidence/screenshots/{chromium,firefox,webkit}-*.png`）。
- **未实跑**：真机（iOS/Android）、硬件 GPU、Linux/macOS；无平台相关代码，构建/运行只依赖标准 WebGL2 + Canvas 2D + DOM。真机/硬件 GPU 列为**可选补充证据/后续计划**（按 `evidence/MANUAL_ACCEPTANCE.md` §3 在实体设备手测），不纳入本单验收；版本与开关清单见 `evidence/ENVIRONMENT.md`。
- **降级判定**：数据缺失/不可读 → 错误卡片 + `state().error`（不白屏）；WebGL2 不可用 → 错误卡片；`prefers-reduced-motion` → 关闭过渡并冻结水波；`localStorage` 禁用 → 仅本页足迹。`file://` 直开使用 `reference/data/embedded.js` 内嵌数据。
- **证据索引**：`evidence/INDEX.md`（原始验收日志 `evidence/tests.txt`、oracle、指纹、去重对照、清单、25 张截图）。启动测量：Chromium 0.66 s / Firefox 1.05 s / WebKit 0.73 s 就绪、12 个同源请求、0 外部请求（`evidence/boot-profile.txt`）；交付快照：仓库 `git log -1` + `evidence/MANIFEST.sha256`（55 文件哈希）。
- **跨单去重复核步骤**（平台侧可核）：① 按场景标签检索「建筑漫游 / Visual Coding 3D / 专家」；② 对候选交付运行 `python identify.py` 比对 52 文件指纹，并跑 `python scripts/peer_compare.py` 自动比对同批交付（`evidence/peer-compare.txt`）；③ 对照 `evidence/cross-check.txt`、`evidence/UNIQUENESS.md` 与 `tests/fixtures/README.md` 的选题/数据/代码来源；④ 本单只交付原创指纹清单与自检结果（`evidence/identify.txt`、`evidence/unique-check.txt`），全局去重由平台按已收录清单比对：`python scripts/verify_unique.py --peers --write`（或 `--platform <平台导出指纹清单>`）。

## 5. 许可与来源

- **原创/合成**：虚构的「江口」「回澜台」、全部数据/文字/代码/参考图均为本项目原创或程序生成；不含真实生产数据、隐私、凭证或第三方素材。
- **授权覆盖 AI 模型训练、评测与改写**：代码 MIT（`LICENSE`）；文档/题面/数据/图片 CC BY 4.0（`LICENSE-DOCS.md`），素材与合成数据同时以 CC0 1.0 放弃权利。详见 [`SOURCES.md`](SOURCES.md)。
- **不与其他单重复**：见 `evidence/cross-check.txt`（与 #8246–#8255、#10047、#10718、#11679、#12309 等对照，本单指纹唯一、场景/素材/代码无复用）。
