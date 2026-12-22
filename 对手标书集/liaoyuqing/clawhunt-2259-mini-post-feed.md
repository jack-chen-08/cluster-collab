# 会员空间平台 · 航海日志（动态）发布与删除接口

小程序会员端「航海日志」的三个接口：图片直传凭证、发布动态、删除动态，
外加图片异步检测回调。技术栈为 Python 3.11 / FastAPI / SQLAlchemy 2 /
Alembic / PostgreSQL 16 / Redis。

## 接口一览

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | /api/mini/posts/upload-token | 申请对象存储直传凭证（10 分钟、jpeg/png、单张 ≤5MB） |
| POST | /api/mini/posts | 发布动态（正文 1–1000 字、图片 0–9、标签 ≤3、可关联签到活动） |
| DELETE | /api/mini/posts/{id} | 作者软删除，204；非作者 404 |
| POST | /api/mini/posts/sec-check/callback | 图片异步检测回调（HMAC 签名） |
| GET | /api/mini/posts | 信息流（只返回 published 且未删除） |
| GET | /api/mini/posts/quota | 当前账号当日已用额度 |

错误统一为 `{"detail": {"code": "...", "message": "...", ...}}`。

| HTTP | code | 触发条件 |
| --- | --- | --- |
| 403 | NEED_AUTH | 未带身份断言、断言过期、签名不符或会员未认证 |
| 422 | CONTACT_NOT_ALLOWED | 正文命中手机号 / 座机 / 邮箱 / 微信号 / QQ 号 |
| 422 | IMAGE_KEY_INVALID | image_keys 非本人上传、不存在或超出 30 分钟窗口 |
| 422 | EVENT_NOT_CHECKED_IN | related_event_id 不是本人签到过的活动 |
| 422 | INVALID_TAG | 标签不在预设集合 |
| 422 | UNSUPPORTED_MEDIA_TYPE | 上传类型不是 image/jpeg、image/png |
| 429 | DAILY_LIMIT_EXCEEDED | 当日第 11 条 |
| 404 | POST_NOT_FOUND | 删除不存在、已删除或他人的动态 |

## 快速开始

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # 填入本机数据库与缓存地址
alembic upgrade head
uvicorn app.main:app --port 8000
```

配置全部来自环境变量，缺失时启动即报错并列出变量名，不做静默兜底：

| 变量 | 说明 |
| --- | --- |
| DATABASE_URL | PostgreSQL 16 连接串 |
| REDIS_URL | 配额计数所用 Redis |
| IAM_STUB_SECRET | 身份断言 HMAC 密钥（对接 S2-IAM 后由真实校验替代） |
| OSS_ACCESS_KEY_ID / OSS_ACCESS_KEY_SECRET | 客户自有云账号的对象存储密钥 |
| OSS_BUCKET / OSS_ENDPOINT | 目标 bucket 与其服务域名 |
| SEC_CALLBACK_SECRET | 图片检测回调的签名密钥 |
| POST_REQUIRE_MANUAL_REVIEW | true 时全部进入 pending_review |
| POST_DAILY_LIMIT | 默认 10 |
| POST_ALLOWED_TAGS | 逗号分隔的预设标签 |
| UPLOAD_TOKEN_TTL_SECONDS / MAX_IMAGE_BYTES / IMAGE_KEY_WINDOW_SECONDS | 默认 600 / 5242880 / 1800 |

## 测试

```bash
python -m pytest -q
```

本地默认 SQLite 内存库 + fakeredis，语义与线上一致；真实 PostgreSQL 16 与
真实 Redis 上的端到端冒烟见 `scripts/pg16_smoke.py`（连接串同样只从环境
变量读）：

```bash
PG16_ADMIN_URL=... REDIS_URL=... python scripts/pg16_smoke.py
```

## 外部依赖与 mock 对接点

| 依赖 | 本单实现 | 正式对接点 |
| --- | --- | --- |
| S2-IAM 身份 | `app/iam.py` 用 HMAC 校验 `X-IAM-*` 断言头 | 换成 IAM 的 introspection 调用，路由与业务层不动 |
| 对象存储直传 | `app/storage.py` 本地签发 PUT 预签名地址 | 换 bucket 的 SDK 签名方法，返回结构保持不变 |
| 微信文本内容安全 | `app/sec_check.TextSecurity` 接口桩，按配置风险词判定 | 换成 msgSecCheck 同步调用，文本不出境由网关注入 |
| 微信图片异步检测 | `post.sec-check-callback` 回调 + 任务表 | 回调体与验签已按 trace 语义实现，换真实回调即可 |
| 领域事件 | `app/events.py` 内存总线 | 换成 MQ 投递，事件体 `post.published` / `post.rejected` 已固定 |
| 签到活动 | 只读 `mini_activity_checkin` | 由 S2 活动工单写入，本模块只查本人记录 |

## 目录结构

```
app/           接口、服务、模型、配置与外部依赖适配
alembic/       迁移脚本（0001_mini_post）
tests/         pytest 用例与联系方式样例集
scripts/       真实 PG16 + Redis 冒烟脚本
evidence/      本机实跑日志
docs/          接口与校验说明、逐条 AC 实测状态
```

所有示例数据均为虚构，域名统一使用 example.com / example.net。
