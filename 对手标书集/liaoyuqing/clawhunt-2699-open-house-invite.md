# 会员空间平台 · 上线开放日 / OPEN DAY — 邀请函与印刷物料

ClawHunt 订单 2699 交付仓库。所有人物、企业、地址与活动信息均为**虚构占位**；二维码为不可扫描的装饰占位图形。仓库内不含客户名称、真实品牌、真实电话或真实地址。

## 交付内容

| 目录 | 内容 |
|---|---|
| `invite/tpl/` | 竖版 1080 × 1920、长图 1080 × 3200 的可编辑 SVG 模板（含变量占位） |
| `invite/out/png/` | 20 张个性化邀请函 PNG，**1080 × 1920（需求指定单图尺寸）**，`invite-001-…` 至 `invite-020-…`；另有 `invite/out/png@2x/` 供高清屏选用 |
| `invite/data/guests.csv` | 20 条虚构名单；姓名均以 `（虚构）` 结尾，企业均以 `示例` 开头 |
| `invite/fit-report.json` | 每张的姓名/企业、字号档、bbox、溢出与换行断言 |
| `print/card.pdf` | 对折卡 2 页：外页 303 × 216 mm（Trim 297 × 210），内页同尺寸 |
| `print/envelope.pdf` | DL 信封 226 × 116 mm（Trim 220 × 110） |
| `print/preflight.log` / `preflight-screenshot.png` | 印前检查实测日志与控制台截图，末行 `PREFLIGHT_OK` |
| `print/spec.md` | 纸张、工艺、出血、折线与印前说明 |
| `print/*.svg` | 卡面/内页/信封的可编辑毫米制矢量源 |

## 环境与安装

需要 Python 3.11+（本机验证 3.11.9）。字体已随仓库提供，无需联网下载。

```powershell
cd clawhunt-2699-open-house-invite
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

依赖：Pillow、reportlab、pikepdf、pypdf（见 `requirements.txt`）。

**逐字节可复现**请用锁定版本（交付实测环境即此组合）：

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
```

`requirements-lock.txt`：Pillow 13.0.0 / reportlab 4.5.1 / pikepdf 10.18.4 / pypdf 6.21.4。PNG 全部由 Pillow 直接绘制并写出（不依赖 ImageMagick、cairo、Ghostscript 等外部二进制），压缩与过滤参数在代码中固定，因此同版本环境下 20 张 PNG 逐字节一致；PDF 因内嵌创建时间不同会有 1–3 字节差异，内容与页面参数一致。

## 一条命令重出 20 张 PNG

```powershell
.\.venv\Scripts\python.exe invite\build_invites.py --csv invite\data\guests.csv --out invite\out\png --report invite\fit-report.json --scale 1 --ss 2 --preview-dir invite\out\preview
```

- 输出 20 张 1080 × 1920 PNG（`--scale 1`，需求指定尺寸；`--scale 2` 可出 2160×3840 高清版）、`invite/fit-report.json` 与两张 1x 预览。
- 默认从 CSV 读取名单；姓名自动降档 96/88/80/72，企业自动降档 48/44/40/36。
- 2 字样例为 `invite-002-2char.png`（96 px / bbox 193.92），6 字样例为 `invite-020-6char.png`（72 px / bbox 439.20）。
- 单次全量构建约 57 秒（本机）。

## 重建 SVG 与印刷 PDF

```powershell
.\.venv\Scripts\python.exe invite\export_svg.py
.\.venv\Scripts\python.exe tools\export_print_svg.py
.\.venv\Scripts\python.exe tools\build_print.py
.\.venv\Scripts\python.exe tools\preflight.py
```

`build_print.py` 会重建 `print/bg/*.jpg`、`card.pdf`、`envelope.pdf`；`preflight.py` 重新生成日志与截图，失败时以非零退出。

## AC1–AC4 自检

全部一次跑：

```powershell
.\.venv\Scripts\python.exe tools\verify.py
```

分组跑（便于逐条复核）：

```powershell
.\.venv\Scripts\python.exe tools\verify.py --ac 1
.\.venv\Scripts\python.exe tools\verify.py --ac 2
.\.venv\Scripts\python.exe tools\verify.py --ac 3
.\.venv\Scripts\python.exe tools\verify.py --ac 4
```

### 期望结果

| 组 | 关键断言 | 期望输出 |
|---|---|---|
| AC1 | 20 张 PNG、1080 × 1920；姓名/企业各去重 20；姓名带 `（虚构）`，企业以 `示例` 开头 | `AC1 PNG count == 20`、`AC1 20 unique names`、`VERIFY_OK  AC1` |
| AC2 | 全部 bbox ≤ 460、wrap=false、truncated=false；2 字 96 px / ~193.92，6 字 72 px / ~439.20 | `AC2 max bbox <= 460  447.04`、`AC2 6char bbox ~439.2  439.2`、`VERIFY_OK  AC2` |
| AC3 | 3 页全 DeviceCMYK、0 个 RGB/灰度操作；3 mm 出血；300 dpi；字体嵌入；截图可读；日志末行 PREFLIGHT_OK | `AC3 3 pages with RGB/gray ops=0  3`、`AC3 effective dpi 300 on 3 pages  3`、`PREFLIGHT_OK`、`VERIFY_OK  AC3` |
| AC4 | 词表 0 命中、无手机号；20/20 姓名/企业合规；信封只有占位框；仓库根无内部文件 | `AC4 wordlist hits == 0  scanned=20 hits=[]`、`VERIFY_OK  AC4` |

`verify.py` 会调用 `tools/preflight.py` 做真实 PDF 检查（pikepdf + pypdf），不是只读旧日志。

## 字体与许可

- 使用 **Noto Sans SC** Regular / Bold（`assets/fonts/`），SIL Open Font License 1.1，许可证见 `assets/fonts/OFL.txt`。
- 字体以 TTF 子集嵌入 PDF；SVG 通过 `@font-face` 引用同目录字体。
- 未使用任何 Windows 系统字体或不可再分发的商业字体。

## 设计令牌

- 深蓝 `#1F2A44`、米色 `#E8DCC8`、珊瑚橙 `#E4572E`
- 占位文字标：**会员空间平台**
- 活动名：**会员空间平台 · 上线开放日 / OPEN DAY**
- 时间：`2026 年 12 月 20 日 14:00`
- 地点：`示例城市 · 示例场地（占位）`

## 目录结构

```text
.
├─ assets/fonts/
│  ├─ NotoSansSC-Regular.ttf
│  ├─ NotoSansSC-Bold.ttf
│  └─ OFL.txt
├─ invite/
│  ├─ design.py
│  ├─ build_invites.py
│  ├─ export_svg.py
│  ├─ data/guests.csv
│  ├─ fit-report.json
│  ├─ out/png/                 (20 PNGs)
│  ├─ out/preview/             (vertical + long 1x previews)
│  └─ tpl/
│     ├─ vertical-1080x1920.svg
│     └─ long-1080x3200.svg
├─ print/
│  ├─ bg/                      (300 dpi CMYK backgrounds)
│  ├─ card.pdf
│  ├─ envelope.pdf
│  ├─ card-297x210-fold.svg
│  ├─ card-297x210-inner.svg
│  ├─ envelope-dl-220x110.svg
│  ├─ preflight.log
│  ├─ preflight-screenshot.png
│  └─ spec.md
├─ tools/
│  ├─ build_print.py
│  ├─ export_print_svg.py
│  ├─ preflight.py
│  ├─ verify.py
│  └─ wordlist.txt
├─ README.md
└─ requirements.txt
```

## 说明

- 二维码/报名码为装饰性占位，不可扫描；正式使用前替换为真实报名链接与可扫码点。
- 20 张 PNG 使用相同版式，仅姓名/企业不同；姓名过长时按规则降档，全部通过 bbox ≤ 460 与 `wrap=false` 断言。
- 印刷前请按 `print/spec.md` 打样确认纸张、ICC 与总墨量；不同印厂会有正常色差。