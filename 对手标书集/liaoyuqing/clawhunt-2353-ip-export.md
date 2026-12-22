# 会员空间平台 · IP 发布稿导出服务

把已经过审的 IP 项目导出成三种发布物：Markdown 稿、Word 稿、SRT 字幕包（zip）。
FastAPI + SQLAlchemy 2.0 + Alembic + PostgreSQL，Word 由 python-docx 生成。

## 接口

    GET /api/ip/projects/{project_id}/export?format=md|docx|srt
    Header: X-Operator: <操作人，写入审计日志，缺省 system>

成功返回 200，响应头带 `Content-Disposition`、`X-Export-Filename`、`X-Export-Audit-Id`：

| format | Content-Type | 文件名 |
| --- | --- | --- |
| md | text/markdown; charset=utf-8 | ip-{项目短ID}-{yyyyMMdd}.md |
| docx | application/vnd.openxmlformats-officedocument.wordprocessingml.document | ip-{项目短ID}-{yyyyMMdd}.docx |
| srt | application/zip | ip-{项目短ID}-{yyyyMMdd}.zip |

失败语义：

| 状态码 | code | 说明 |
| --- | --- | --- |
| 404 | project_not_found | 项目不存在或已软删除 |
| 409 | export_gate_failed | 存在 review_status 非 approved 或 guest_confirmed=false 的产出，body 里 `unmet` 逐条列出未满足项与原因 |
| 422 | masked_marker_found | 内容里残留 `[PHONE_1]` 这类脱敏标记，body 里 `matches` 给出字段路径与标记 |
| 422 | — | format 取值非法（FastAPI 校验错误） |

409 示例：

    {
      "detail": {
        "code": "export_gate_failed",
        "message": "存在未通过审核或嘉宾未确认的产出，导出被拒绝",
        "project_id": "…",
        "unmet": [
          {"output_id": "…", "kind": "key_point", "seq": 3,
           "review_status": "pending", "guest_confirmed": true,
           "reasons": ["review_status=pending"]}
        ]
      }
    }

## 渲染规则

- Markdown：一级标题为项目标题，随后是元信息引用块、`## 简介`、`## 嘉宾介绍`、`## 本期要点`、`## 章节时间轴`（表格：序号 / 时间 / 章节）、`## 入选金句`（引用句 + 说话人与出现时间）。
- Word：`app/templates/ip_export.docx` 样式模板，A4、页边距 2.54cm/2.8cm；标题 `IP Title` 22pt 加粗、板块标题 `IP Heading 1` 14pt、正文 `IP Body` 11pt 行距 1.5、列表 `IP Bullet`、金句 `IP Quote` 斜体、表格 `IP Table Header`/`IP Table Cell` 10pt。章节时间轴是一张 3 列 Word 表格。
- SRT：**每条切片单独一个字幕文件**，打成一个 zip；文件内时间码相对该切片起点从 `00:00:00,000` 开始重定基，逐条单调递增、不重叠；zip 内另有 `manifest.json` 记录每份字幕对应的切片、原始起止时间与条数。

导出文件名里的日期取 `EXPORT_TIMEZONE` 的本地日期（默认 Asia/Shanghai）。

## 目录

    app/
      api/export.py            # 导出路由：门禁、脱敏检查、审计
      models.py                # 项目/产出/章节/切片/字幕行/审计
      seed.py                  # 虚构演示数据
      services/
        export_gate.py         # 409 判定
        markers.py             # 脱敏标记扫描
        markdown_export.py     # Markdown 渲染
        docx_export.py         # Word 渲染与固定样式
        srt_export.py          # 字幕重定基与打包
        audit.py               # 审计落库 + Redis 镜像
        filenames.py           # 文件名与日期
        timecode.py            # 时间码格式化
    alembic/versions/0001_initial.py
    app/templates/ip_export.docx
    samples/                   # 三种格式的虚构样例
    scripts/                   # 模板生成、样例生成、SRT 校验
    tests/                     # 35 个接口/单元测试

## 快速开始

Python 3.11+，需要一个 PostgreSQL 16 数据库。

    python -m venv .venv
    # Windows: .venv\Scripts\activate   Linux/macOS: source .venv/bin/activate
    pip install -r requirements-dev.txt

    # 只通过环境变量配置，仓库里不保存连接串
    # PowerShell: $env:DATABASE_URL="postgresql+psycopg://USER:PASSWORD@HOST:5432/DBNAME"
    export DATABASE_URL="postgresql+psycopg://USER:PASSWORD@HOST:5432/DBNAME"
    export REDIS_URL="redis://HOST:6379/3"          # 可选，不配置则跳过审计镜像
    export EXPORT_TIMEZONE="Asia/Shanghai"

    python -m alembic upgrade head
    python -m uvicorn app.main:app --factory --reload

打开 http://HOST:8000/docs 可以看到接口文档，`GET /healthz` 返回数据库与 Redis 状态。

## 生成样例与自检

    python scripts/build_docx_template.py     # 重新生成 docx 样式模板
    python scripts/gen_samples.py             # 写入虚构项目并导出三种格式到 samples/
    python scripts/verify_srt.py samples/ip-0f2b7c1e-20261208.zip

`gen_samples.py` 真实输出：

    md: ip-0f2b7c1e-20261208.md | 1645 bytes | audit=748a376d-e4cb-4242-9c29-95e61fc8bedc
    docx: ip-0f2b7c1e-20261208.docx | 38583 bytes | audit=47fd5d59-96fb-4c9e-a024-2ac598b28f44
    srt: ip-0f2b7c1e-20261208.zip | 2116 bytes | audit=5ce2064d-25cb-4ab6-b5c7-576f4c1df20e

`verify_srt.py` 真实输出（省略文件后缀细节）：

    ip-0f2b7c1e-20261208.zip!slice-01.srt: 4 条 | 首条 00:00:00,000 | 末条结束 00:01:52,000
    ip-0f2b7c1e-20261208.zip!slice-02.srt: 4 条 | 首条 00:00:00,000 | 末条结束 00:02:09,600
    ip-0f2b7c1e-20261208.zip!slice-03.srt: 3 条 | 首条 00:00:00,000 | 末条结束 00:01:32,000
    ip-0f2b7c1e-20261208.zip!slice-04.srt: 2 条 | 首条 00:00:00,000 | 末条结束 00:00:52,000
    校验通过: 全部字幕文件从 00:00:00,000 起且时间码单调递增

## 测试

测试跑在真实 PostgreSQL 上：会话级 fixture 会 `DROP SCHEMA public CASCADE` 后重建并执行 `alembic upgrade head`，每个用例前 TRUNCATE 业务表，所以 `TEST_DATABASE_URL` 必须指向一个**可以清空**的库。

    export TEST_DATABASE_URL="postgresql+psycopg://USER:PASSWORD@HOST:5432/DBNAME_TEST"
    export TEST_REDIS_URL="redis://HOST:6379/3"     # 可选
    python -m pytest -q

真实输出：

    35 passed, 2 warnings in 51.48s

测试覆盖：三种格式的成功导出与文件名字规则、docx 的 OPC 结构与样式读回、SRT 重定基与单调性、409 未满足项、422 脱敏标记（金句/字幕/标题三处）、审计写库与 Redis 镜像、404/非法格式、时间码格式化、重叠字幕裁剪。

## 已知限制

- 鉴权由网关负责，本服务只把 `X-Operator` 记入审计，不做身份校验。
- Redis 不可用时审计只落库，镜像写失败只记 warning，不影响导出结果。
- 环境没有 LibreOffice，docx 的“能打开”以 OPC 包结构（`[Content_Types].xml`、`word/document.xml`、`word/styles.xml`）+ python-docx 读回 + 样式断言为准，测试里同时校验 `ZipFile.testzip()` 无损坏。
- 数据库时间字段统一存 UTC，数据库会话默认时区应保持 UTC。
