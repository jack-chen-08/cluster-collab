# clawhunt-2469-meeting-minutes-prep

会后纪要预处理服务：文本清洗、发言人代号化、分段编号与保密标记。实现「会员空间平台」
Stage v AI 辅助工具 / 运营辅助 中的 `MeetingTextPreprocessor.run(text, meeting_meta)`，
输出 `PreparedMeeting`（含 `segments` 列表与 `speaker_map`）。

- 技术栈：Python 3.11 / FastAPI / SQLAlchemy 2 / Alembic / pytest；测试默认用 SQLite，不依赖外部数据库。
- 只用虚构纪要数据；样例中出现的人名、企业名与数字均为编造。
- 依赖其他工单的接口？没有。本服务不调用任何外部接口，也不发送任何数据出境。

## 1. 安装

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements-dev.txt
```

依赖清单在 `requirements.txt`：fastapi、uvicorn、sqlalchemy、alembic、python-multipart、python-docx、
pytest、httpx。生产部署只安装前六项。

## 2. 配置

所有配置只从环境变量读取（代码见 `app/config.py`）：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `DATABASE_URL` | 工程内 `var/meetings.db` 的 SQLite | 生产指向 PostgreSQL 16 |
| `MEETING_MAX_INPUT_CHARS` | `60000` | 单次输入字数上限，超过返回 413 |
| `MEETING_MAX_UPLOAD_BYTES` | `2097152` | 上传字节上限（2 MB），超过返回 413 |
| `AUTO_CREATE_SCHEMA` | 空 | 为真时启动建表（SQLite 恒建表） |
| `SQL_ECHO` | 空 | 为真时打印 SQL |

密钥与连接串一律不进仓库；仓库里没有任何凭据文件。

## 3. 运行

```powershell
# 建表（也可用 alembic upgrade head）
python -m alembic upgrade head

# 启动服务（默认监听本机 8000 端口，可用 --port 改端口）
python -m uvicorn app.main:app
```

启动后 `GET /health` 返回 `{"status": "ok", "max_input_chars": 60000, "max_upload_bytes": 2097152}`。
接口文档在 `/docs`。

### 接口

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/v1/meetings/prepare` | 粘贴文本入口，body `{text, meeting_meta, persist}` |
| POST | `/api/v1/meetings/upload` | 上传 `.txt` / `.md` / `.docx`（≤2 MB），表单字段 `file`、`meeting_type`、`title` |
| GET | `/api/v1/meetings` | 摘要列表 |
| GET | `/api/v1/meetings/{id}` | 分段 + 代号映射 + 输入快照 |
| GET | `/api/v1/meetings/{id}/model-payload` | 入模载荷：只有 S 代号，且剔除保密段 |
| GET | `/api/v1/meetings/{id}/export` | 导出，`restore=true` 时按代号映射还原姓名 |

413 的响应体：

```json
{
  "detail": "输入文本共 60001 字符，超过上限 60000 字符。请按会议议程拆分文本后分批提交，或联系管理员调整上限。",
  "code": "input_too_large",
  "char_count": 60001,
  "limit": 60000,
  "unit": "字符",
  "hint": "请拆分文本后分批提交"
}
```

## 4. 处理流程

`app/preprocessor.py` 是一条无副作用的直线流水线，可脱离 Web 层单测：

1. **清洗**：统一换行符与不换行空格；全角字母、数字与全角 ASCII 符号转半角（中文标点 `，：；` 与
   `。、` 保留原样，因为它们是中文行文的正常写法）；去掉两个及以上的连续语气词（含逗号连缀）；
   合并 3 个以上空行为一个段落分隔。
2. **识别发言人**：行首两种格式——“姓名：内容”与“姓名 00:01:23”。元信息标签（时间、地点、参会人员、
   议程、行动项等）不算发言人。
3. **代号化**：按首次出现顺序分配 S1、S2……，抬头与正文里的姓名提及一并替换；映射写入
   `speaker_legend`，不进模型入参。
4. **保密标记**：`【不公开】`…`【/不公开】` 之间的段落置 `confidential=true`，标记行本身从输出移除；
   会议类型为闭门会时全部段落置真。
5. **分段**：在发言人切换或段落边界切分，超长块优先在句末切、其次在逗号顿号处切、最后硬切，
   每段 ≤1500 字，编号 P001、P002……，记录 `char_start`、`char_end`（偏移指向清洗后的文本）。

不变式：`cleaned_text[segment.char_start:segment.char_end] == segment.text`，构建时断言。

另一条隐私不变式：代号化之后逐个检查 `speaker_map` 里的姓名是否仍出现在正文任何位置，
命中即抛 `ResidualSpeakerNameError`（HTTP 500、`code=residual_speaker_name`，带姓名、首次位置与
出现次数），绝不静默返回带姓名的结果。这样将来新增抬头格式若漏掉替换，失败是响亮的而不是无声泄名。

边界契约：发言人识别**只认行首抬头**（`姓名：`/`姓名 时间戳`），不做全量中文人名识别。从未作为抬头
出现的人名不会被分配代号、也不会被替换；这是刻意保留的边界，由 `tests/test_residual_guard.py`
里的用例钉住。

## 5. 测试

```powershell
python -m pytest -q
```

预期输出：`83 passed`。用例按验收项分文件：

| 文件 | 覆盖 |
| --- | --- |
| `tests/test_ac1_speaker_codes.py` | AC1 代号化、入模载荷不含姓名 |
| `tests/test_ac2_segmentation.py` | AC2 段长上限、编号连续、字符区间 |
| `tests/test_ac3_confidential.py` | AC3 标记块、闭门全量、反向对照 |
| `tests/test_ac4_limits.py` | AC4 413（接口与单元）、2 MB 上限 |
| `tests/test_cleaning.py` | 清洗各步骤与幂等性 |
| `tests/test_api.py` | 落库、列表、导出、docx 上传、错误码 |
| `tests/test_persistence.py` | 快照内代号映射、不落库开关、闭门会全保密、入模载荷 |
| `tests/test_residual_guard.py` | 残留姓名不变式（含注入坏输证明会拦）、抬头为准的人名识别契约 |

## 6. 验收证据

```powershell
python scripts/run_evidence.py
python scripts/live_http_check.py
```

第一条生成 `reports/ac1.log`、`reports/ac2.log`、`reports/ac3.log`、`reports/ac4.log` 与机器可读的
`reports/summary.json`（记录命令、退出码、每条断言的真实输出）；第二条在回环端口真起一个 uvicorn，
用 httpx 走真实 socket 复核 413 与入模载荷，写 `reports/live-http.log`。任一断言失败脚本退出码为 1。

## 7. 样例

| 文件 | 特征 |
| --- | --- |
| `samples/sample-01-open-meeting.md` | 冒号式抬头 + 一段【不公开】块 |
| `samples/sample-02-closed-door.md` | 时间戳式抬头 + 闭门会 |
| `samples/sample-03-long-turn.txt` | 纯文本、超长单段触发切分 |

## 8. 目录

```
app/          应用代码（preprocessor / service / main / loaders / models / schemas / config / db / errors）
alembic/      迁移脚本（0001 建 meeting_prep_jobs）
samples/      3 份虚构纪要
scripts/      run_evidence.py、live_http_check.py
tests/        pytest 用例
reports/      AC 证据（log + summary.json）
```

## 9. 对接点

本单不依赖其他工单。下游摘要模型通过 `GET /api/v1/meetings/{id}/model-payload` 取数，
该载荷只含 S 代号且已剔除保密段；需要还原姓名的复核与导出走 `export?restore=true`。
