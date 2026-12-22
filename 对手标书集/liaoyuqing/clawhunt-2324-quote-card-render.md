# 金句卡图片服务端渲染（会员空间平台 · 个人 IP 内容助手）

把一条已审核（或未审核）的金句按模板渲染成 PNG，写入对象存储，返回 1 小时有效的签名链接。
排版、字体、二维码全部在本地完成，运行期不发起任何对外网络请求。

## 目录

- 快速开始（安装 / 迁移 / 起服务 / 跑测试）
- 接口说明
- 模板与排版规则
- 草稿水印与复核闸门
- 对象存储与签名链接
- 字体打包（Docker）
- 样例图
- 对接点与依赖说明
- 目录结构

## 快速开始

### 1. 环境要求

- Python 3.11+
- PostgreSQL 16（本单的表结构用它开发与验证）

### 2. 安装

    python -m pip install -r requirements-dev.txt

所有配置只从环境变量读取。把 `.env.example` 复制成 `.env` 并按环境填写
（示例里全是占位值，仓库里不含任何真实地址或密钥）：

    export DATABASE_URL="postgresql+psycopg://<user>:<password>@<host>:<port>/<database>"
    export QUOTE_CARD_SIGNING_SECRET="<random-secret>"
    export SHOW_PAGE_BASE_URL="https://<your-domain>/shows"
    export PUBLIC_BASE_URL="https://<your-domain>"

环境变量缺失时服务会直接拒绝启动并报出缺哪一项，不会带着半成品跑起来。

### 3. 建表（迁移）

    python -m alembic upgrade head

迁移脚本在 `alembic/versions/0001_quote_card_render.py`，建 4 张表：
`ip_outputs`、`ip_output_versions`、`ip_output_review_items`、`ip_quote_card_renders`。
每张业务表都带统一的 7 个公共字段：`id`(UUID) / `org_id` / `site_id` / `created_at` /
`created_by` / `updated_at` / `deleted_at`（软删除）。

### 4. 灌入虚构测试数据

    python scripts/seed_db.py

写入 5 条**虚构**金句（1 行 / 2 行 / 3 行 / 未审核 / 超长各一条）。
不包含任何真实个人或企业信息。

### 5. 起服务

    uvicorn app.main:get_app --factory --port 8000

健康检查：`GET /healthz`。

本机开发默认只监听回环地址。容器部署时由 Dockerfile 里的 `BIND_HOST` 变量控制监听地址，
默认值是 uvicorn 的通配写法 `*`（监听全部网卡，容器内必须如此才能被外部访问），可用环境变量覆盖。

### 6. 跑测试

    python -m pytest tests/ -v

需要 `DATABASE_URL` 才有 `tests/test_api.py` 这组接口用例；
没配库时该组自动跳过，其余用例照常跑。

### 7. 生成样例图（12 张 + 4 张草稿版）

    python scripts/render_samples.py --draft

脚本对每张图硬断言尺寸与模板参数一致，任何一张不符就以非零退出码失败。
产物在 `docs/samples/`。

### 8. 断网自检

    python scripts/check_offline.py

把 `socket.socket` / `socket.create_connection` / `socket.getaddrinfo` 全部封死，
再渲染 4 个模板 × 2 种模式，最后打印对外连接次数（应为 0）。

## 接口说明

### POST /api/ip/outputs/{output_id}/quote-cards/render

请求体：

    {
      "version_id": "<金句版本 ID>",
      "template_id": "vertical_light",
      "speaker_name": "<说话人显示名>",
      "speaker_title": "<说话人身份短语>"
    }

`template_id` 取值：`vertical_light` / `vertical_dark` / `square_light` / `square_dark`。

响应体（关键字段）：

    {
      "output_id": "...",
      "version_id": "...",
      "template_id": "vertical_light",
      "mode": "final",              // final=正式版；draft=草稿预览版（带水印）
      "image_key": "quote-cards/.../....png",
      "image_url": "https://<host>/api/ip/quote-cards/objects/<key>?expires_at=...&signature=...",
      "expires_at": "2026-12-07T04:00:00+00:00",
      "width": 1080, "height": 1440,
      "line_count": 2,
      "lines": ["把简单留给客户，", "把复杂留给自己。"],
      "show_page_url": "https://<host>/shows/show-alpha/outputs/...",
      "review_status": "approved"
    }

错误码：

| HTTP | code | 含义 |
| --- | --- | --- |
| 422 | `TEXT_TOO_LONG` | 正文在 3 行内排不下 |
| 422 | `TEMPLATE_NOT_FOUND` | 模板 ID 不存在 |
| 404 | `OUTPUT_NOT_FOUND` / `VERSION_NOT_FOUND` | 输出条目或金句版本不存在 |
| 403 | `SIGNATURE_INVALID` | 签名不匹配 |
| 410 | `LINK_EXPIRED` | 签名链接已过期 |

渲染成功后，结果写进 `ip_output_versions.content`：`image_key`、`template_id`、
`mode`、`width`、`height`、`line_count`。

### GET /api/ip/quote-cards/objects/{key}

按签名链接取图。`signature` 与 `expires_at` 必须匹配，否则 403 / 410。

### 辅助接口

- `GET /healthz` —— 健康检查
- `GET /api/ip/quote-cards/templates` —— 4 个模板的 ID 与尺寸
- `GET /api/ip/outputs/{output_id}/quote-cards/renders` —— 该条目下的渲染记录

## 模板与排版规则

模板参数在 `app/templates/quote_cards.json`，一个模板一份参数，含画布尺寸、配色、
正文区矩形、说话人位置、二维码位置、草稿水印参数。

| 模板 ID | 画布尺寸 |
| --- | --- |
| `vertical_light` | 1080 × 1440 |
| `vertical_dark` | 1080 × 1440 |
| `square_light` | 1080 × 1080 |
| `square_dark` | 1080 × 1080 |

正文自动选 1–3 行，规则见 `app/services/layout.py`：

1. 先用模板的**最小正文号**试排，得到该文本最少需要几行；超过 3 行直接判 `TEXT_TOO_LONG`。
2. 再按 1 / 2 / 3 行的**设计字号**逐一试排，命中「行数 == 设计行数且每行不超宽」就采用它。
3. 都不精确命中时，退回到「最少行数对应的设计字号」再排一次。
4. 仍超过 3 行 → 422 `TEXT_TOO_LONG`（`detail` 里给出 `required_lines` 与 `text_length`）。

中文折行规则（`app/services/textwrap_cjk.py`）：

- 中日韩字符逐字可断行；拉丁字母与数字按整词断行。
- **不在标点前换行**：闭合标点（。，、；：！？等）会先与前一个字粘成一个不可拆的
  排版单元，物理上不可能在它之前换行；开启标点（（「《等）与后一个字同样粘连，
  不会落在行尾。
- 折行优先填满，不做两端对齐拉伸；行首行尾不留空白。

## 草稿水印与复核闸门

复核闸门在 `app/services/review_gate.py`：按 `version_id` 查 `ip_output_review_items`
里最新一条复核记录。

- `status = approved` → 渲染**正式版**（`mode=final`），不带水印。
- 其它状态（`pending` / `rejected` / 没有记录）→ 只能渲染**草稿预览版**（`mode=draft`），
  画面上斜铺灰色「草稿」水印。

水印画在**内容图层之下**：正文笔画不被水印糊住，水印在卡片留白区清晰可见。
判定方式见 `app/services/watermark_probe.py` —— 把同模板同文案的正式版与草稿版逐像素
比较，差异像素的连通块数量 ≥ 4 就说明图上多出了斜铺的多个水印。

## 对象存储与签名链接

`app/services/storage.py` 定义了 `ObjectStorage` 接口与两个实现：

- `LocalFileObjectStorage` —— 默认后端，把 PNG 写到 `OBJECT_STORAGE_ROOT` 指向的目录，
  对象键形如 `quote-cards/{org_id}/{yyyyMMdd}/{version_id}-{template}-{mode}.png`。
- 生产环境把 `ObjectStorage` 换成 S3 / OSS / MinIO 实现即可，渲染与接口代码不用动。

签名链接用 HMAC-SHA256（密钥来自 `QUOTE_CARD_SIGNING_SECRET`），默认有效期 3600 秒
（1 小时，`QUOTE_CARD_URL_TTL_SECONDS` 可调）。取图时先校验签名再校验过期时间。

## 取图路由的路径穿越防护

`GET /api/ip/quote-cards/objects/{key}` 接收客户端提交的对象键，
必须挡住它逃出存储根目录。校验分两层：

1. **签名层**：`SignedUrlSigner.verify` 先验签（不匹配 403 `SIGNATURE_INVALID`，过期 410 `LINK_EXPIRED`）。
2. **存储层**：`LocalFileObjectStorage._path` 把键解析成根目录内的真实路径，
   依次拒绝空键、含 `..` 段的键、绝对路径键、带盘符的键，以及解析后仍不在根目录内的键。
   这类错误来自客户端提交的键，不是服务端故障，因此映射成 **400 `INVALID_OBJECT_KEY`** 而不是 500。

自检命令：

    python scripts/check_object_key_safety.py
    python -m pytest tests/test_object_key_safety.py -v

每个用例都先用**有效签名**给同一个键签名再发请求，
所以「被拒」只可能是存储层/路由层拒绝，而不是签名校验拒绝。

| 用例 | 期望 |
| --- | --- |
| 相对路径穿越 `../` | 400 `INVALID_OBJECT_KEY` |
| 绝对路径键（`/etc/passwd`、带盘符的路径） | 400 `INVALID_OBJECT_KEY` |
| URL 编码穿越 `%2e%2e%2f` | 400 `INVALID_OBJECT_KEY` |
| 正常键 | 200，取回 PNG 字节 |
| （反向对照）签名不合法 | 403 `SIGNATURE_INVALID` |
## 字体打包（Docker）

中文字体随镜像打包，运行期不联网下载。详细说明见 `assets/fonts/README.md`，
授权全文见 `FONT-LICENSE.txt`。Dockerfile 里关键两行：

    COPY assets/fonts/NotoSansSC-Regular.otf /app/assets/fonts/NotoSansSC-Regular.otf
    COPY assets/fonts/NotoSansSC-Bold.otf    /app/assets/fonts/NotoSansSC-Bold.otf

镜像构建后会立刻自检字体能否被 Pillow 打开，失败则构建中断。

## 样例图

`docs/samples/` 下是 12 张虚构金句卡（4 模板 × 3 行数）**加** 4 张草稿水印版，共 16 个文件。
AC1 说的「12 张」指的就是那 12 张正式版；4 张草稿版是 AC2 的水印证据，不计入那 12 张。
生成脚本会把两个数分开打印：

    $ python scripts/render_samples.py --draft
    templates: 4  line_variants: 3
    final_total=12  (AC1 的金句卡数目 = 4 模板 × 3 行数)
    draft_total=4  (草稿水印预览版，不计入 AC1 的 12 张)
    total=16  (= final_total 12 + draft_total 4)
    ALL ASSERTIONS PASSED: 正式版恰为 12 张且每张尺寸与模板参数一致

脚本还会硬断言 `final_total == 12`，少一张或多一张都非零退出。


- `vertical_light-lines1.png` / `lines2.png` / `lines3.png`
- `vertical_dark-lines1.png` / `lines2.png` / `lines3.png`
- `square_light-lines1.png` / `lines2.png` / `lines3.png`
- `square_dark-lines1.png` / `lines2.png` / `lines3.png`
- `<template>-draft-watermark.png` —— 带斜铺「草稿」水印的预览版

重新生成：`python scripts/render_samples.py --draft`（脚本会断言每张图尺寸）。

## 对接点与依赖说明

本单**不依赖**其他工单的线上接口，对接点如下：

| 对接点 | 当前实现 | 替换方式 |
| --- | --- | --- |
| 复核队列状态 | 读本地 `ip_output_review_items` 表 | 把 `ReviewGate` 换成调用 `REVIEW_QUEUE_API_BASE_URL` 指向的服务 |
| 金句正文与节目 | 读本地 `ip_output_versions` / `ip_outputs` 表 | 接入内容中台的真实查询 |
| 对象存储 | `LocalFileObjectStorage`（本地目录） | 实现 `ObjectStorage` 接口对接 S3 / OSS / MinIO |
| 节目页地址前缀 | `SHOW_PAGE_BASE_URL` 环境变量 | 部署时配置真实前缀 |
| 签名链接公网前缀 | `PUBLIC_BASE_URL` 环境变量 | 部署时配置真实前缀 |

`REVIEW_QUEUE_API_BASE_URL` 只是预留的读取入口，当前实现不发起该请求，
因此断网环境下渲染完全可用。

依赖方面只用了 Pillow、qrcode、FastAPI、SQLAlchemy、Alembic、psycopg，
**没有引入任何把数据发往境外的第三方 SDK**。二维码在本地生成，不调用在线二维码服务。

## 目录结构

    app/
      api/quote_cards.py     渲染接口
      api/objects.py         按签名链接取图
      services/renderer.py   渲染器（图层、装饰、二维码、水印）
      services/layout.py      1–3 行排版决策
      services/textwrap_cjk.py 中文折行与避头尾
      services/templates.py   模板参数装载
      services/fonts.py       字体加载（本地文件）
      services/qrcode_local.py 本地二维码
      services/storage.py     对象存储与签名链接
      services/review_gate.py 复核闸门
      services/watermark_probe.py 水印机器可读探测
      templates/quote_cards.json 4 个模板的参数
      models.py               ORM（统一 7 字段）
      config.py               环境变量配置
      main.py                 应用装配
    alembic/                  迁移
    scripts/                  种子数据 / 样例渲染 / 断网自检
    tests/                    单元测试与接口测试
    assets/fonts/             打包进镜像的中文字体
    docs/samples/             12 张样例图 + 4 张草稿版

## 测试证据

`evidence/` 目录是本单跑出来的原始日志，每份都带命令、开始时间与 `EXIT_CODE`：

| 文件 | 命令 | EXIT |
| --- | --- | --- |
| `00-python-version.txt` | `python --version` | 0 |
| `01-pip-install.txt` | `python -m pip install -r requirements-dev.txt` | 0 |
| `02-alembic-current.txt` | `python -m alembic current` | 0 |
| `03-alembic-upgrade.txt` | `python -m alembic upgrade head` | 0 |
| `04-seed-db.txt` | `python scripts/seed_db.py` | 0 |
| `05-render-samples.txt` | `python scripts/render_samples.py --draft` | 0 |
| `06-check-offline.txt` | `python scripts/check_offline.py` | 0 |
| `07-pytest-full.txt` | `python -m pytest tests/ -q`（72 passed） | 0 |
| `08-collect-evidence.txt` | `python scripts/collect_evidence.py` | 0 |
| `09-hygiene-scan.txt` | `python scripts/hygiene_scan.py .` | 0 |
| `10-font-packaging-check.txt` | 字体打包自检（与 Dockerfile 里同一条命令） | 0 |
| `11-live-http-check.txt` | `python scripts/live_http_check.py`（真起 uvicorn 走 HTTP） | 0 |
| `12-check-schema.txt` | `python scripts/check_schema.py`（4 张业务表 7 字段核对） | 0 |

日志里出现的本机绝对路径与本机地址已替换成 `<abs-path>` / `<ip>` / `<local-host>`，
内容与原始输出一致（见 `scripts/` 下的生成命令可复现）。
## 数据与保密

仓库与样例中的说话人、节目名、金句内容全部为虚构，不含任何真实个人信息或企业信息。
仓库里不含任何真实地址、口令或密钥；所有配置项都从环境变量读取。
