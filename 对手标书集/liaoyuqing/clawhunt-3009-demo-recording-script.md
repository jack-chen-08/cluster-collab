# clawhunt-3009-demo-recording-script

会员空间平台 · 功能演示录屏脚本与按脚本录制的样片（ClawHunt 订单 #3009 交付）。

本仓库交付两样东西：一份覆盖 6 个镜头的录屏脚本，以及严格按这份脚本录制的 150 秒样片。

| 交付物 | 路径 | 说明 |
| --- | --- | --- |
| 录屏脚本（Word） | `deliverables/demo-script.docx` | 6 个镜头，每镜头含序号、时长、操作步骤、画面内容、逐字字幕 |
| 录屏脚本（Markdown） | `deliverables/demo-script.md` | 与 Word 同内容，便于审阅与 diff |
| 机器可读镜头表 | `deliverables/shots.csv` | 6 行 6 列：sequence, shot, duration_sec, action, visual, subtitle |
| 样片 | `deliverables/sample-demo.mp4` | 150.37 秒，720x1280，H.264 High，yuv420p，30fps，无音轨 |
| 时长与规格 | `deliverables/timing.json` | 每个镜头 ffprobe 实测时长、成片规格、录制时间 |

## 一、必读：样片是怎么做出来的

**样片不是真实小程序的录屏。** 会员端小程序（S3-MINI 工单）尚未就位，本单按需求允许的接口桩 / mock 方案执行，样片由三步合成：

1. 自建静态 mock 小程序外壳 `mock-miniapp/`：纯 HTML/CSS/JS，无框架、无网络请求，375x812 逻辑视口，录制时在 720x1280 画布内居中放大；
2. Playwright（Python + Chromium）按镜头脚本的时间线自动点击、滚动、切换页面，逐镜头录屏；
3. ffmpeg 把 6 段录屏转 H.264（yuv420p、30fps、码率上限 1.5Mbps、faststart）并拼接成片。

真实小程序就位后，用同一份 `mock-miniapp/script-data.json` 的时间线对真实页面重录即可替换，脚本本身无需改动。

## 二、6 个镜头与时长（ffprobe 实测）

| 序号 | 镜头 | mock 场景 | 时长（秒） | 累计（秒） |
| --- | --- | --- | --- | --- |
| 1 | 登录与认证 | `s-login` → `s-login-ok` | 24.10 | 24.10 |
| 2 | 浏览资源大厅与发布供需 | `s-hall` | 30.10 | 54.20 |
| 3 | 资源地图 | `s-map` | 22.10 | 76.30 |
| 4 | 活动报名与电子票 | `s-event` → `s-ticket` | 25.97 | 102.27 |
| 5 | 会员动态 | `s-feed` | 22.10 | 124.37 |
| 6 | 管家对话 | `s-butler` | 26.00 | 150.37 |

合计 150.37 秒 < 180 秒。`shots.csv` 的 `duration_sec` 之和与 ffprobe 读到的容器时长 150.366 秒相差 0.004 秒（判据允许 +/-1 秒）。

## 三、字幕怎么入画

不使用 ffmpeg drawtext（会引入中文字体路径依赖），字幕直接作为 mock 页面最底部的字幕条 `.capbar` 渲染：左侧 `#cap-idx` 显示「N / 6」，右侧 `#cap-text` 显示逐字旁白文本。录屏时字幕自然入画，成片自带字幕，无需二次烧制。

`shots.csv` 的 `subtitle` 列与 `mock-miniapp/script-data.json` 里每个镜头的 `cues[].text` 逐字一致（用 ` / ` 连接），由测试断言，保证「脚本写的字幕」就是「样片里出现的字幕」。

## 四、虚构数据清单

| 类别 | 取值 |
| --- | --- |
| 会员账号 | T-1002（账号 + 4 位验证码登录，全片不出现手机号与邮箱） |
| 会员企业 | 青禾文创（本账号企业）、屿川精工、朗岳设计、和序数据、木白空间、星野会展、拾锦供应链 |
| 联系人 | 周予安 |
| 园区 | 滨江园区、城西园区 |
| 电子票 | 票号 EVT-2612-0007，席位 A-12 |
| 活动 | 会员开放日 · 产业链对接（12-18）、设计驱动增长沙龙（12-20） |

以上名称均不对应任何真实工商主体、自然人、园区或票务系统。样片顶部状态栏常驻「演示数据 · 全部虚构」标识；测试用正则扫描镜头表、脚本、mock 页面与 docx 全文，断言不含 11 位手机号、不含邮箱、不含 32 个常见真实品牌名。

## 五、环境与复现

环境：Python 3.11.9、Playwright 1.64.1 + Chromium 156.0.8078.4（playwright chromium revision 1248）、ffmpeg/ffprobe N-126574。版本钉死在 `requirements.txt`（`==`），浏览器与 ffmpeg 的实测版本见 `evidence/env.txt`。

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m playwright install chromium
```

复现（ffmpeg/ffprobe 用 `FFMPEG_DIR` 指定目录，或确保已在 PATH 中）：

```
set FFMPEG_DIR=C:\path\to\ffmpeg\bin
python scripts\record_demo.py      # 录制 6 个镜头并合成样片，约 3 分钟
python scripts\build_docs.py       # 由 script-data.json + timing.json 生成 docx / md / csv
python -m pytest -q                # 14 条断言
```

不重录、只按现有样片重算时长与证据：`python scripts\record_demo.py --probe-only`。

离线核验交付件（不装浏览器、不联网、不重录）：`python scripts\verify_artifacts.py`，输出 `SHA256 MATCH 5/5` 与 `OK: artifacts verified offline`，退出码 0。

纯标准库确定性自检（不联网、不调用 ffmpeg / playwright、零第三方依赖）：`python scripts\selftest_offline.py`，输出 8 行 `PASS` 与 `RESULT: OFFLINE SELFTEST PASSED (checks=8)`，退出码 0；实测输出见 `evidence/selftest-offline.txt`。

## 六、测试断言什么

`tests/test_demo_script.py` 共 14 条：

- `shots.csv` 列序与表头（6 列）
- 行数 6，sequence 为 1..6 且有序
- 每个镜头的 action / visual / subtitle 三列非空、时长 > 0（参数化 6 条）
- `sum(duration_sec)` 与 ffprobe 实测容器时长一致（±1 秒）
- 样片实测时长 < 180 秒，且镜头表合计也 < 180 秒
- 样片规格：h264 / 720x1280 / yuv420p
- 虚构性扫描：无 11 位手机号、无邮箱、无 32 个常见品牌名
- `shots.csv` 的字幕与 `script-data.json` 的 cues 逐字一致
- docx 恰好 6 个镜头小节，且「操作步骤 / 画面内容 / 旁白 / 字幕（逐字」各出现 6 次

实测输出（两套解释器各跑一次）：`14 passed`，见 `evidence/pytest.txt` 与 `evidence/pytest-venv.txt`。

## 七、目录结构

```
mock-miniapp/     静态 mock 小程序外壳：index.html / styles.css / app.js / script-data.json
scripts/          record_demo.py（Playwright 录制 + ffmpeg 合成）、build_docs.py（生成三份脚本）
deliverables/     demo-script.docx / demo-script.md / shots.csv / sample-demo.mp4 / timing.json
tests/            test_demo_script.py
evidence/         ffprobe 原始输出、录制日志、pytest 输出
```

`mock-miniapp/script-data.json` 是唯一事实源：镜头顺序、每个镜头的时长、操作列表、画面描述、字幕时间码。改脚本只改这一个文件，再跑 `record_demo.py` 与 `build_docs.py` 即可让脚本与样片保持同步。

## 八、证据文件

- `evidence/ffprobe-sample-demo.txt`：样片 ffprobe 关键字段 —— codec_name=h264、width=720、height=1280、pix_fmt=yuv420p、r_frame_rate=30/1、nb_frames=4511、duration=150.366016、size=5904397、bit_rate=314134
- `evidence/ffprobe-sample-demo.json`：同一次 ffprobe 的完整 JSON
- `evidence/record-log.txt`：每个镜头的 target / clip / trimmed 与总时长、码率、体积
- `evidence/pytest.txt`、`evidence/pytest-venv.txt`：两套解释器下的 pytest 输出
