# 报价单文档自动化：Word 模板渲染 DOCX 并导出 PDF

订单 1974（S5-DOC-033）。本仓库实现 `render_quote(quote_id, fmt)`：把数据库里的报价单按 Word 模板渲染为 DOCX，再交给 LibreOffice headless 转成 PDF；非 `approved`/`sent` 的报价单在导出时带「草稿 · 未审批」斜向水印。

全部数据均为虚构样例，不含任何真实个人信息或企业信息，正文与文件里也不出现客户名称。

## 1. 技术栈与结构

Python 3.11+ / FastAPI / SQLAlchemy 2 / Alembic / PostgreSQL 16（pgvector）/ docxtpl / python-docx / LibreOffice headless / reportlab（兜底渲染）/ PyMuPDF（测试解析）。

```
app/
  config.py              环境变量配置（前缀 CQ_，密钥无默认值）
  db.py                  引擎与会话
  money.py               分↔两位小数字符串、中文大写金额、大小写一致性校验
  models.py              ORM（统一 id/org_id/site_id/created_at/created_by/updated_at/deleted_at）
  template_validation.py 模板变量契约与扫描
  render_model.py        渲染数据模型（只格式化，不重算金额）
  docx_renderer.py       docxtpl 渲染 + 水印
  pdf_engine.py          LibreOffice headless 转 PDF
  pdf_reportlab.py       无 soffice 时的兜底 PDF 渲染
  storage.py             对象存储与预签名下载链接
  quote_service.py       render_quote 主流程 + 审计
  template_service.py    模板上传（校验失败即拒绝并记录）
  api.py                 HTTP 端点
  seed_data.py           三份虚构报价单 + 默认 Word 模板
  cli.py                 seed / render / export 命令行
migrations/              Alembic（初始 schema + pgvector 扩展）
tests/                   pytest（money / template / export / watermark）
```

## 2. 环境变量

复制 `.env.example` 后按需填写，程序只从环境变量读取，代码里没有任何默认口令。

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `CQ_DATABASE_URL` | 是 | PostgreSQL 16 连接串，含口令时做 URL 转义 |
| `CQ_EXPORT_SIGNING_KEY` | 是 | 下载链接 HMAC 签名密钥，至少 16 字符 |
| `CQ_STORAGE_ROOT` | 否 | 对象存储根目录，默认 `var/objects` |
| `CQ_PUBLIC_BASE_URL` | 否 | 预签名下载地址前缀 |
| `CQ_SOFFICE_PATH` | 否 | `soffice` 可执行文件路径；不填则查 PATH |
| `CQ_SOFFICE_PROFILE` | 否 | LibreOffice 用户配置目录，复用可把单次转换从约 26 秒降到约 12 秒 |
| `CQ_CJK_FONT_PATH` | 否 | 兜底渲染器嵌入的中文 TrueType 字体 |
| `CQ_SUPPLIER_NAME` | 否 | 报价单抬头的主体名称（默认虚构样例名） |

## 3. 运行与测试

```bash
python -m pip install -r requirements.txt

# 建表（PostgreSQL 16，建议独立 schema 隔离）
python -m alembic upgrade head

# 写入三份虚构报价单与默认模板
python -m app.cli seed

# 导出样例到 var/samples（每份 docx + pdf）
python -m app.cli export --out var/samples

# 跑测试（需要 CQ_DATABASE_URL 指向本机 PostgreSQL 16）
python -m pytest -q
```

离线复跑只需要本机 PostgreSQL 16 与 `CQ_DATABASE_URL`，不依赖任何外部网络；测试会拒绝 SQLite，因为表结构使用 JSONB。

## 4. 模板变量清单

默认模板由 `app.seed_data.build_default_template()` 生成，运营可以上传替换。上传时按下表校验，缺项即拒绝并列出缺失项与明细行缺失字段。

整单级变量：

`{{ supplier_name }}`、`{{ quote_no }}`、`{{ issue_date }}`、`{{ valid_until }}`、`{{ customer_name }}`、`{{ contact_name }}`、`{{ lines }}`、`{{ subtotal }}`、`{{ discount }}`、`{{ tax }}`、`{{ grand_total }}`、`{{ grand_total_upper }}`、`{{ remarks }}`、`{{ signatory }}`

明细循环（`lines` 为数组，循环变量名固定为 `line`）：

`{{ line.no }}`、`{{ line.service_item }}`、`{{ line.unit }}`、`{{ line.quantity }}`、`{{ line.unit_price }}`、`{{ line.subtotal }}`、`{{ line.discount }}`、`{{ line.tax }}`、`{{ line.total }}`

模板里必须出现 `lines` 循环标记，形如 `{%tr for line in lines %}` 与 `{%tr endfor %}`。docxtpl 的 `tr` 前缀会吞掉标记所在的整行，因此循环要拆成三行：开标记行、数据行、关标记行。默认模板即按此布局，直接在三行上分别放置标记。

## 5. 金额处理

数据库里金额一律以「分」存整数。渲染阶段只做格式化：

- `format_cents(2208000)` → `22,080.00`（两位小数 + 千分位）；
- `cents_to_chinese_upper(2208000)` → `贰万贰仟零捌拾元整`（零 / 整 / 角 / 分）；
- `check_consistency(cents, display, upper)` 双向校验：小写字符串能还原回同一分值，大写字符串与按分转换的结果一致，任一不符即抛错，不写文件。

渲染过程不重新计算任何金额，也不调用任何 AI 生成内容。

## 6. 导出、水印与下载

- 状态为 `approved` 或 `sent` 的报价单导出时无水印；`draft`、`rejected` 带「草稿 · 未审批」斜向水印。水印是 `app/watermark.py` 用 Pillow 预旋转 35° 生成的透明 PNG（实测主方向 −34.5°），由 `app/docx_renderer.py` 插到 DOCX 页眉层的第一个段落，并给图片打 `quote-draft-watermark` 标记，转换到 PDF 后仍位于每页页眉。之所以用位图而不是 VML 文本框：LibreOffice 转换时会忽略 VML 的旋转属性，实测水印会横排并压住表格。
- 导出对象键：`quotes/{org_id}/{quote_no}.docx` 与 `quotes/{org_id}/{quote_no}.pdf`。
- 每次导出写一条 `quote_export_audits`（格式、状态、是否带水印、对象键、SHA-256、字节数、操作人）。
- 下载地址为 HMAC 签名链接，带过期时间，签名校验用常量时间比较。

## 7. PDF 转换与兜底

主路径是 LibreOffice headless：

```
soffice --headless --norestore --nolockcheck --nofirststartwizard \
  -env:UserInstallation=<profile> --convert-to pdf:writer_pdf_Export \
  --outdir <workdir> <quote.docx>
```

中文字体由系统字体提供（样例环境为 MicrosoftYaHei），转换后的 PDF 字体表可见嵌入的子集字体。

**本机实况**：交付环境原本没有安装 LibreOffice，也没有在 PATH 中提供 `soffice`。本次使用官方 MSI 免管理员解包出的便携副本（`msiexec /a` 到独立目录），通过 `CQ_SOFFICE_PATH` 指向该副本的 `soffice.exe`，实测转换成功。若目标机器没有 `soffice`，把 `render_quote(..., engine="reportlab")` 或 CLI 的 `--engine reportlab` 切到兜底渲染器：它读取同一份渲染数据模型，用水印与明细表直接生成 PDF，金额仍来自同一套格式化函数。

## 8. HTTP 端点

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/v1/quotes/{quote_id}/render` | 请求体 `{"fmt":"docx"|"pdf","actor":"...","engine":"libreoffice"|"reportlab"}`，返回对象键、预签名地址、SHA-256 与审计号 |
| POST | `/api/v1/quote-templates` | multipart 上传模板，缺必填变量返回 422 与缺失清单 |
| GET | `/api/v1/quote-exports/download` | 校验签名与过期时间后回传文件 |
| GET | `/api/v1/quotes/{quote_id}/exports` | 该报价单的导出审计列表 |
| GET | `/api/v1/healthz` | 存活检查 |

## 9. 与其他工单的对接点

本单不依赖其他工单，以下位置预留为接口桩，接入真实实现时改这几处即可：

1. **对象存储**：`app/storage.py` 的 `ObjectStore` 端口（`put` / `get` / `exists`）。当前 `LocalObjectStore` 落本地目录；接入对象存储时实现同一端口的云适配器，`sign_download_url` 换成云厂商预签名，签名载荷与过期语义保持不变。
2. **抬头主体名称**：`CQ_SUPPLIER_NAME` 或 `Settings.supplier_name`。接入组织服务时从 `org_id` 查主体名称，替换 `render_quote` 里的取值来源。
3. **操作人身份**：`render_quote(..., actor=...)` 与上传接口的 `actor` 表单字段。接入统一鉴权后改从令牌解析，写入 `created_by` 与审计行的 `actor`。
4. **报价值来源**：当前由 `app.seed_data` 造样例，真实系统从报价单服务读取；`quotes` / `quote_lines` 的字段契约即对接契约，金额一律为分。

## 10. 测试覆盖

| 测试文件 | 覆盖内容 |
| --- | --- |
| `tests/test_money.py` | 中文大写金额四类边界（零值、整数、含角分、跨亿位）、千分位格式化、大小写一致性校验、非法输入 |
| `tests/test_template_validation.py` | 默认模板通过校验；去掉 `lines` 循环标记后被拒绝并列出缺失项；单字段缺失精确报告；非 DOCX 拒绝 |
| `tests/test_export_consistency.py` | 三份虚构报价单的 DOCX 与 PDF 明细逐格、合计与中文大写与数据库值一致；对象键契约；审计行 |
| `tests/test_watermark.py` | 状态到水印的映射（draft / rejected 带，approved / sent 不带）；DOCX 页眉图片标记；PDF 内嵌图像计数；渲染像素的灰色占比差；draft 与 approved 截图落盘 |

最近一次全量实跑：`51 passed`（见 `docs/checks/pytest-all.txt`）。`samples/` 目录存放三份虚构报价单的 DOCX 与 PDF 导出样张（`python -m app.cli export --out samples` 生成）。

## 11. 数据库迁移

两个 revision：`253f5dcc06b2` 建表，`9a1c4e7b2d30` 启用 pgvector 扩展。

pgvector 是实例级扩展，不是 schema 级对象：回滚时刻意保留扩展不删除，否则同实例其他 schema 上的向量列会被牵连（实测会报 `DependentObjectsStillExist`）。移除扩展是运维动作，需单独执行。
