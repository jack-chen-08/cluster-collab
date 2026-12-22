# 转写稿校对工作台（IP 会员空间平台 · 工作台）

对谈节目的转写稿校对编辑器：左侧波形播放器 + 右侧 800 段分段列表，播放与分段双向联动，支持改稿、拆段/合并、换说话人、带版本号的保存与冲突重载，以及原始录音过保留期后的降级展示。

仓库为独立交付件，前后端均可用虚构数据从零跑起来：

- 前端：React 18 + TypeScript + Vite + TDesign React，音频与波形用本地打包的 wavesurfer.js，不依赖任何外链资源。
- 服务端：Python 3.11 + FastAPI + SQLAlchemy 2 + Alembic + PostgreSQL 16（可选 Redis），提供与前端 mock 完全一致的 HTTP 契约。
- 数据：60 分钟虚构对谈、800 段、3 位虚构说话人（林澈 / 周岚 / 郑一鸣），不含任何真实个人信息或企业信息。

## 目录结构

```
index.html                 入口页
src/
  App.tsx                  路由：/workbench/ip/projects/:projectId/transcript
  pages/TranscriptPage.tsx 工作台页面（播放、列表、保存、冲突弹窗、快捷键）
  components/              AudioPlayer / TranscriptList / SegmentRow / FpsHud / ToastView
  hooks/useTranscriptEditor.ts  编辑器状态机（脏数据、版本、409、保存、重载）
  api/                     gateway 接口 + mock 实现 + HTTP 实现
  mocks/                   800 段转写稿与 3200 根波形峰值（生成脚本可复现）
  styles/app.css           工作台样式
scripts/generate-mock.mjs  重新生成虚构转写稿（固定随机种子）
scripts/generate-audio.mjs 用 ffmpeg 合成 60 分钟占位音频（非真人录音）
e2e/                       Playwright（Chromium）取证脚本：帧率、播放联动录屏、音频过期截图
tests/                     Vitest + Testing Library 单元测试
docs/                      取证产物（截图、录屏、JSON 报告）
server/                    FastAPI 服务端（模型、迁移、种子、接口、测试）
```

## 前端运行

需要 Node.js 18+（开发使用 Node 22/24 亦可）。

```bash
npm install
npm run dev
```

打开 `http://127.0.0.1:5199/workbench/ip/projects/p-1001/transcript`。

- `p-1001`：正常项目，音频可播放。
- `p-1002`：原始录音已过保留期，播放器置灰并显示「原始录音已按保留期删除」，分段仍可校对与保存。

生产构建与预览：

```bash
npm run build
npm run preview
```

## 交互约定

| 操作 | 行为 |
| --- | --- |
| 空格 | 播放 / 暂停（输入框聚焦时不拦截） |
| Ctrl/Cmd + Enter | 保存（带 base_version） |
| Alt + ↑ / ↓ | 切换当前分段并滚动到可视区 |
| 点击分段文本 | 进入编辑；点击时间码跳转到该段起点 |
| 滚轮 / 触摸手动滚动 | 暂停跟随 5 秒，顶部出现倒计时提示，可点「立即恢复」 |
| 拆分 | 在光标处按字符比例切分时间与新段 id；无光标时取中点 |
| 合并 | 与下一段合并，end_ms 取下一段终点 |
| 说话人下拉 | 调接口改名，成功后版本 +1 |
| 保存冲突（HTTP 409） | 弹窗「他人已修改」，展示待保存处数与当前服务端版本，可重新加载丢弃本地修改 |

列表使用固定行高 108px 的虚拟滚动（绝对定位 + overscan 6 行），800 段时 DOM 中通常只有 11–18 行。

## 前端测试与取证

单元测试与类型检查（真实输出）：

```text
$ npx vitest run
 ✓ tests/segment-row.test.tsx  (4 tests) 325ms
 ✓ tests/expired.test.tsx  (1 test) 384ms
 ✓ tests/conflict.test.tsx  (1 test) 802ms
 ✓ tests/editor.test.tsx  (4 tests) 1340ms

 Test Files  4 passed (4)
      Tests  10 passed (10)
   Duration  34.41s

$ npx tsc --noEmit
TSC_EXIT=0
```

`tests/conflict.test.tsx` 即 AC3：mock 网关在保存时返回 409，断言页面出现「他人已修改」弹窗，点「重新加载」后显示他人写入的新文本与服务端版本。

构建输出：

```text
dist/index.html                   0.40 kB │ gzip:   0.33 kB
dist/assets/index-YaQEarkV.css  103.18 kB │ gzip:  12.37 kB
dist/assets/index-C-9zc6ji.js   595.20 kB │ gzip: 152.28 kB
✓ built in 34.95s
```

### E2E（Playwright Chromium，真实页面）

```bash
npm run e2e:fps       # 自动 vite preview，滚动 800 段采样 rAF 帧率
npm run e2e:sync      # 播放/高亮/自动滚动/点击跳转/快捷键，录制 webm
npm run e2e:expired   # 打开 p-1002，截图过期置灰与说明文案
```

脚本会用 `playwright-core` 启动本机已安装的 Chromium（未安装时可用 `npx playwright install chromium`），并自行探测 `http://127.0.0.1:5199` 是否已有预览服务，没有则 `vite preview` 起一个。产物落在 `docs/`。

帧率说明：headless Chromium 的 rAF 约 120Hz，所以 `avgFps` 会高于 60；判据是「平均帧率 ≥ 50 且长任务为 0」，报告里同时给出 `p95FrameMs`、`slowFramesOver20ms` 与 `maxMountedRows`。

## 服务端运行

需要 PostgreSQL 16。

```bash
cd server
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt   # Windows；其他平台用 .venv/bin/python
```

配置全部走环境变量（`.env.example` 只放占位符）：

```text
DATABASE_URL=postgresql+psycopg://USER:PASSWORD@127.0.0.1:5432/DBNAME
REDIS_URL=redis://127.0.0.1:6379/3
API_PREFIX=/api/v1
AUDIO_RETENTION_DAYS=30
```

建库、迁移、灌虚构数据：

```bash
.venv/Scripts/python scripts/create_db.py          # 只建库，已存在则跳过
.venv/Scripts/python -m alembic upgrade head
.venv/Scripts/python -m app.seed
```

真实输出：

```text
INFO  [alembic.runtime.migration] Running upgrade  -> 0001_transcript_tables
seeded projects: p-1001, p-1002
```

启动与冒烟：

```bash
.venv/Scripts/python -m uvicorn app.main:app --host 127.0.0.1 --port 8012
.venv/Scripts/python scripts/smoke_api.py   # 自动起服务，跑 GET / 409 / 保存 / 重载 / 过期项目
```

`scripts/smoke_api.py` 实测结果（`server/docs/api-smoke.json`）：

```json
{
  "healthz": { "status": "ok" },
  "get": { "version": 7, "segments": 800, "speakers": 3, "audio_expired": false },
  "stale_put": { "status": 409, "detail": { "code": "transcript_version_conflict", "current_version": 7 } },
  "save": { "status": 200, "version": 8 },
  "reload": { "version": 8, "persisted": true },
  "expired_project": { "retention_expired": true, "deleted_at": "2026-12-02T08:00:00+08:00", "segments": 800 }
}
```

后端测试（连真实 PostgreSQL）：

```text
$ .venv/Scripts/python -m pytest -q
.......                                                                  [100%]
7 passed, 1 warning in 21.88s
```

覆盖：800 段读取与 version、过期 base_version 返回 409 且不落库、正常保存升版并持久化、重复提交旧版本再次 409、说话人切换版本 +1、未知说话人 422、过期项目标记、未知项目 404。

### 接口契约

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/v1/ip/projects/{pid}/transcript` | 返回项目、说话人、全部分段与 `version` |
| PUT | `/api/v1/ip/projects/{pid}/transcript` | body `{ base_version, segments[] }`；成功 200 `{ version, updated_at, segments }`，版本不一致 409 `{ detail: { code, current_version, message } }` |
| PATCH | `/api/v1/ip/projects/{pid}/segments/{sid}/speaker` | body `{ speaker_id }`，成功返回新版本与该段 |
| GET | `/healthz` | 存活探针 |

保存使用 `SELECT ... FOR UPDATE` 锁行后比对 `transcript_version`，冲突时不写任何分段。表 `ip_project` / `ip_speaker` / `ip_transcript_segment` 均带审计列 `id/org_id/site_id/created_at/created_by/updated_at/deleted_at`；说话人与分段以 `(project_id, id)` 为复合主键，分段 `(project_id, idx)` 唯一。

### 前后端联调

```bash
VITE_DATA_MODE=api VITE_API_BASE=http://127.0.0.1:8012 npm run dev
```

默认不设 `VITE_DATA_MODE` 时走内存 mock（带 40ms 延迟与可调用的 409 注入），方便无数据库演示。

## 取证产物（docs/）

| 文件 | 内容 |
| --- | --- |
| `fps-report.json` / `fps-800-segments.png` | 800 段滚动帧率：avgFps 135.2、minWindowFps 119.3、p95 12.2ms、longTasks 0、仅渲染 18 行 |
| `playback-sync.webm` / `playback-sync.json` / `playback-sync.png` | 播放高亮、自动居中滚动、点击跳转、5 秒跟随暂停、快捷键，10 项断言 |
| `audio-expired.png` / `audio-expired.json` | 音频过期置灰、说明文案、播放键禁用、无波形 |

## 已知取舍

- 音频为 ffmpeg 合成的占位噪声（8kHz opus），只用于验证波形与时间轴，不是真人录音。
- 编辑器按段保存，段落 id 在拆段时由客户端生成；服务端以 `(project_id, id)` 落库，重复提交同一 id 视为更新。
- 冲突只做「重载丢弃本地修改」与提示，没有做逐段合并；真实产品可在此之上做三方合并。
- 鉴权、多租户与真实 ASR 不在本仓库范围，`org_id/site_id` 仅作为审计列预留。
