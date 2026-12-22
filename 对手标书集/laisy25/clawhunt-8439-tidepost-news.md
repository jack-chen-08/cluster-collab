# ClawHunt #8439 · 潮汐新闻 TIDE POST：新闻资讯门户 · Visual Coding 网站开发（专家）

> **一句话选题**：按客户三轮委托与 8 张设计稿，为虚构的江湾市新闻媒体「潮汐新闻 TIDE POST」交付一个可离线运行的
> 新闻资讯门户——三档响应式版式、栏目筛选与可分享链接、搜索浮层、阅读页、收藏、深色主题、快讯轮播、订阅与
> 骨架屏/失败态，并通过无障碍、转义安全与首屏性能验收；题目、素材、参考成品、rubric 四部分齐全，可复跑、可判定。

| 项 | 值 |
| --- | --- |
| 任务 | ClawHunt #8439 · 客户代发「数据采集试点 B1 Visual Coding 网站开发 · 新闻资讯门户 · 专家」 |
| 交付形态 | **一道完整的题**（原始需求 / 输入素材 / 参考成品 / 验收 rubric），放一个仓库 |
| 技术栈 | 原生 HTML + CSS + ES Modules；参考成品运行仅需 Python 3.9+ 标准库（静态服务器），无框架/无构建/零外链 |
| 场景 / 题型 | 新闻资讯门户 / Visual Coding 网站开发 / 专家 / 前端·创意开发 |
| 仓库 | https://github.com/laisy25/clawhunt-8439-tidepost-news （public） |
| 预估工期 | 2 天（单人约 17–18 小时）；已实做跑绿，中标即可交付验收 |
| 许可 | MIT（题目/数据/插画/设计稿/代码/评测器）；字体 Noto Serif SC / Noto Sans SC 子集按 OFL 1.1 |

## 1. 交付物与客户验收对照

| 客户验收原文 | 交付物 | 证据 | 验收用例 |
| --- | --- | --- | --- |
| 1. 一道完整的题：原始需求、输入素材、参考成品、rubric 四部分齐全，放一个目录/仓库 | `TASK.md` + `task/brief/round-1..3.md`（原始需求）；`task/design/`（设计规范/令牌/契约/8 张设计稿）+ `task/data/news.json`（21 篇）+ 21 张原创封面 + 字体 + 起步骨架（输入素材）；`reference/`（完整可运行参考成品 + 自测）；`rubric/RUBRIC.md` + `rubric/rubric.json` + `verifier/`（rubric 与可执行评测器） | `evidence/delivery-check.txt`、`evidence/verify-reference.json`、`evidence/tests.txt` | `tests/test_delivery.py::test_ac1_complete_question` |
| 2. 参考成品能在干净环境启动运行，与原始需求逐条对应，达可交付水准 | `reference/run.py`（仅标准库）+ `reference/site/`（21 篇数据驱动、7 栏目、头条/列表/精选/专题/订阅、搜索、阅读、收藏、主题、快讯、骨架屏/失败态、三档响应式、无障碍与安全）；`reference/README.md` | 自动验收 **28/28、77/77、RESOLVED true**；`evidence/verify-reference.txt`；`evidence/screenshots/`（15 张实截图，含 7 张与设计稿比对态 + 8 张额外态） | `tests/test_reference.py::test_rubric_checks[V01..Q04]`、`tests/test_delivery.py::test_ac3_controls_and_evidence` |
| 3. rubric 对视觉、功能、定量结果各有可判定（是/否）的达标条件 | `rubric/RUBRIC.md`（28 项自动 + 4 项人工，逐条「是/否」+ 权重 + 判定方法）；`rubric/rubric.json`（机读，由 `verifier/checks.py` 单一来源生成）；`verifier/verify.py` 可对任意候选实跑 | 参考 77/77；半成品负例 **35/77**（15 项失败，逐项命中）；起步骨架 **0/77**；像素阈值标定表（参考 0% / 近忠实 14.8% / 整版位移 22.7% / 手机溢出 36.8%） | `tests/test_delivery.py::test_ac2_rubric_yes_no_three_kinds`、`tests/test_delivery.py::test_ac3_controls_and_evidence` |
| 4. 附素材来源与授权说明（覆盖训练并允许改写） | `SOURCE_AND_LICENSE.md` + `LICENSE`（MIT）+ `docs/LICENSE_MANIFEST.md`（逐类许可清单）+ `task/fonts/OFL-*.txt`；21 篇/封面/设计稿/代码全部原创或合成，可追溯生成脚本；无真实数据/凭证/隐私 | `evidence/SHA256SUMS.txt`（103 个文件哈希）；`evidence/delivery-check.txt`（19/19）；`scripts/gen_*.py` 可重建 | `tests/test_delivery.py::test_ac4_sources_and_license` |
| 5. 属指定场景与题型，不与其他单重复 | 新闻资讯门户（7 栏目 × 3 篇 + 快讯/观点/专题/热读/订阅/阅读页/收藏）；Visual Coding 网站开发；虚构城市「江湾市」与媒体「潮汐新闻 TIDE POST」；**不与其他单重复**（同批 B1 其它场景为舆情数据看板、SVG 动画、贪吃蛇网页游戏、代码生成视频；本单为新闻门户，品牌/数据/代码/设计全部独立；对照见 `docs/TOPIC_UNIQUENESS.md`） | `TASK.md`、`task/brief/`、`task/data/news.json`、`SOURCE_AND_LICENSE.md` §4、`docs/TOPIC_UNIQUENESS.md` | `tests/test_delivery.py::test_ac5_scene_and_type_uniqueness` |

## 2. 关键数字

- **题目**：3 轮客户委托（上线首版 → 互动增强 → 上线前加固）；8 张设计稿（1440/834/390 首页、阅读页、搜索态、深色首页、收藏页、整页长图）；1 份设计规范 + 令牌 + 页面契约。
- **数据**：21 篇合成新闻稿（7 栏目 × 3）、3 条快讯、21 张原创 16:9 插画（1024×576，约 70 KB/张）、2 套内嵌字体子集（Noto Serif/Sans SC，OFL 1.1）、品牌标 2 枚。
- **参考成品**：约 4,830 行（HTML 309 + CSS 3,273 + JS 1,250）；89 个 `data-testid`（覆盖契约全部必需项与语义辅助）；**28 项自动检查全过（77/77）**，人工自评 23/23；首屏 1.71 MB；FCP≈0.3s、DCL≈0.02s、load≈0.3s、CLS=0、DOM 552；交互 53–190ms；零跨源请求、零控制台错误。
- **验收**：自动 28 项 77 分 + 人工 4 项 23 分 = 100；RESOLVED = 28 项自动全过；分档 ≥90 优秀 / 80–89 良好 / 70–79 合格 / <70 未达标。
- **对照**：参考 77/77（RESOLVED true）｜半成品 35/77（13/28，RESOLVED false）｜起步骨架 0/77（0/28，RESOLVED false）。
- **测试**：`pytest` 34 项（28 项参考自测 + 6 项交付验收），`evidence/tests.txt` 全绿。

## 3. 快速复跑（约 7–9 分钟全量；单跑参考验收约 70 秒）

```bash
# 环境（干净环境两步）：Python 3.9+；参考成品运行本身只需标准库
python -m pip install -r requirements-dev.txt
python -m playwright install chromium          # 安装 Playwright 自带 Chromium（实测 151.0.7922.34 / Playwright 1.62.0）

# ① 参考成品：28/28、77/77、RESOLVED: true（约 70 秒）
python verifier/verify.py --target reference --out evidence/verify-reference.txt \
  --json evidence/verify-reference.json --screenshots evidence/screenshots --manual-score 23

# ② 负例对照：半成品 35/77、起步骨架 0/77（预期退出码 1）
python verifier/verify.py --target negative/broken  --out evidence/verify-broken.txt  --json evidence/verify-broken.json
python verifier/verify.py --target negative/starter --out evidence/verify-starter.txt --json evidence/verify-starter.json

# ③ 测试套件：34 passed（28 参考自测 + 6 交付验收）
python -m pytest tests -q

# ④ 一键全量证据（环境/验收/负例/像素标定/额外截图/pytest/交付自检+哈希，约 7–9 分钟）
python scripts/run_evidence.py
```

参考成品单独运行：`cd reference && python run.py --port 8439` → `http://127.0.0.1:8439/`。

## 4. 目录结构

```
TASK.md / README.md / LICENSE / SOURCE_AND_LICENSE.md
task/                         解题者可见的输入素材
  brief/round-1..3.md         三轮客户委托原文（原始需求）
  design/DESIGN_SPEC.md       设计规范（版式/字阶/组件/状态/动效）
  design/CONTRACT.md          页面契约（hash 路由 / localStorage / data-testid / 文案 / 行为 / 定量门槛 / 无障碍）
  design/tokens.json          设计令牌（机器可读）
  design/mockups/             8 张设计稿 + MANIFEST.json（01–07 参与像素比对）
  data/news.json              21 篇合成稿件 + 编排 + 站点信息（内容 oracle）
  assets/                     21 张封面插画 + logo/favicon
  fonts/                      TideSerif/TideSans.woff2 + OFL 授权文本
  starter/                    起步骨架（run.py + 空壳页面；可启动、无实现）
reference/                    参考成品（答案）
  run.py                      零依赖静态服务器（python run.py --port <port>）
  site/                       index.html + css/tokens|base|layout|components|responsive + js/store|format|search|app + data + assets + fonts
  README.md / requirements-dev.txt
rubric/                       RUBRIC.md（人读）+ rubric.json（机读）
verifier/                     verify.py（入口）+ checks.py（28 项检查 + oracle + 像素比较）
tests/                        test_reference.py（28 参数化）+ test_delivery.py（6 验收）+ conftest.py
negative/                     starter/ + broken/ 两套负例（由 scripts/build_negative.py 生成）+ README
scripts/                      gen_content / gen_assets / build_fonts / build_mockups / build_negative / build_rubric /
                              calibrate_pixels / run_evidence / check_delivery
docs/
  VERIFIER.md                 评测器设计、阈值标定、负例对照、已知边界
  REQUIREMENTS_TRACE.md       需求 → 实现 → 自动检查/用例 逐条追溯（三轮委托）
  TOPIC_UNIQUENESS.md         同批 B1 场景对照与本单独立性说明
  LICENSE_MANIFEST.md         逐类资产许可清单（MIT / OFL、训练/评测/改写范围）
evidence/                     实跑证据：verify-*.{txt,json}、tests.txt、pixel-calibration.txt、env.txt、
                              delivery-check.txt、SHA256SUMS.txt、screenshots/（15 张）、manual-review-8439.md
```

**解题者可见 vs 答案边界**：解题者拿 `TASK.md` + `task/`（brief、design、data、assets、fonts、starter）；`reference/`、`rubric/`、`verifier/`、`negative/`、`tests/`、`evidence/` 为交付方/验收方材料（其中 `verifier/` 可公开给解题者自测，不泄露答案——它只读契约/DOM/像素，不读候选源码）。
**不与其他单重复**：选题独立性见 §1 第 5 行与 `SOURCE_AND_LICENSE.md` §4。

## 5. 题目与成品摘要（供快速评审）

- **第 1 轮（上线首版）**：报头/工具条/导航/快讯/头条区（1 大 3 小 + 观点）/最新报道（9 篇 + 加载更多）/编辑精选（专题 + 热读）/订阅/页脚；三档响应式；数据驱动；内嵌字体与令牌；离线可启动。
- **第 2 轮（互动增强）**：栏目筛选与 `#/category/*` 分享、搜索浮层（`/`、`Ctrl+K`、160ms 防抖、`<mark>` 高亮、空态、热门词、回焦、滚动锁）、阅读页（`#/article/*`、进度条、正文 p/h2/quote、上下篇、相关 3 篇、复制链接）、收藏（`localStorage` + 收藏页 + 空态 + 计数）、深色主题（跟随系统 + 记忆）、快讯 5s 轮播（悬停暂停、圆点、点选、减少动效停播）、订阅（校验/成功/重复/仅本机）、加载更多 9→15→21、骨架屏/失败重试。
- **第 3 轮（上线前加固）**：skip link、地标与唯一 h1、全键盘可达、`:focus-visible`、alt/可访问名称/ARIA、对比度 ≥4.5:1；搜索/订阅输入转义（XSS 载荷不执行、不注入）、未知路由回退、404、失败重试、零控制台错误；零跨源请求、首屏 ≤2.4MB、懒加载与尺寸、FCP/DCL/load/CLS/DOM 与交互预算；模块化代码与 README。
- **参考成品**：`flask` 等框架 0 依赖；运行只需 `python run.py --port <port>`；无构建步骤；`site/` 纯静态；`js/` 分 store/format/search/app 四模块；`css/` 分 tokens/base/layout/components/responsive 五层。
- **验收器**：黑盒 28 项，覆盖几何/令牌/像素/功能/无障碍/性能/安全；内容 oracle 来自 `news.json`，搜索期望现算，像素阈值经 6 组对照标定；参考解连续多轮 28/28 稳定。

## 6. 相关作品（能力佐证）

- `laisy25/clawhunt-8254-security-patching` — Frontier Code 安全修复题（92 隐藏用例 + 四维 Rubric + 8 BC，参考解 100 分）
- `laisy25/clawhunt-8253-parcel-station-v2` — Frontier Code 功能开发题（53 用例 + 30 分 Rubric，参考解与替代实现双通过）
- `laisy25/clawhunt-8255-loglens-perf` — Frontier Code 性能优化题（26 用例 + 30 分 Rubric）
- 注：以上为同一交付团队的公开仓库，仅作能力引用；本仓库不复制其素材/数据/代码。本单是团队首个 Visual Coding 网站开发题（新闻资讯门户），场景、品牌、数据、插画与设计稿全部为 #8439 独立原创。

## 7. 已知边界与如实声明

1. **无模型试做**：本单验收标准不要求模型试做；交付方未运行「让大模型独立解题」的对照实验（`reference/` 即交付方参考成品本身）。如需，可用 `TASK.md` + `task/` 作为输入、`verifier/verify.py` 判分，属验收后可选加项。
2. **验收环境**：仅 Chromium（Playwright 无头）+ 本机回环、无节流；未覆盖 Firefox/WebKit/真机、弱网/低端机与 Lighthouse 真机审计（见 `docs/VERIFIER.md` §7）。
3. **人工 23 分**：M1–M4 含设计判断，交付方自评 23/23（`evidence/manual-review-8439.md`）仅作对照，最终以验收方复核为准；自动 28 项全部可机检、可复跑。
4. **像素比对范围**：7 个固定状态（浅色首页三视口、阅读页、深色首页、搜索态、收藏态）；hover/滚动后/栏目页/移动阅读等由布局与功能检查兜底，未逐像素比对。
5. **范围外**：真实后端/数据库/账号/支付/真实邮件、SEO/SSR、多语言、PWA/离线缓存、内容管理后台、真实新闻数据接入、IE/旧浏览器。
6. **负例非穷举**：`negative/broken` 为 10 类典型缺陷对照；其他实现缺陷由 28 项检查 + 人工清单覆盖，不保证一一枚举。

## 8. 许可

- 项目内容（题目/数据/插画/设计稿/代码/评测器/文档）：**MIT**，覆盖 AI 模型训练与评测并允许改写加工；见 `LICENSE`。
- 字体 `Tide Serif` / `Tide Sans`：Noto Serif SC / Noto Sans SC 子集，**SIL OFL 1.1**；见 `task/fonts/OFL-*.txt` 与 `SOURCE_AND_LICENSE.md` §3。
- 全部为原创或合成：无真实生产数据、有效凭证、个人隐私或无权对外交付的第三方内容；详见 `SOURCE_AND_LICENSE.md`。
