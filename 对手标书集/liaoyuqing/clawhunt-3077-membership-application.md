# Membership Application Intake

官网会员申请单的入库服务：一张 `membership_application` 表、一个申请号分配器、一套
可信的字段校验与去重逻辑，以及 SQLAlchemy 模型 / Alembic 迁移 / pytest 用例。

## 1. 技术栈

- Python 3.11+
- FastAPI 0.115 + Pydantic 2.10
- SQLAlchemy 2.0（Declarative + `TypeDecorator`）
- Alembic 1.14
- PostgreSQL 16（使用 `gen_random_uuid()`、`<@` 数组包含运算符、部分唯一索引能力）

## 2. 环境变量

| 变量 | 必填 | 说明 |
| --- | --- | --- |
| `MEMBERSHIP_DATABASE_URL` | 是 | SQLAlchemy URL，例如 `postgresql+psycopg://user:pass@host:5432/db` |
| `MEMBERSHIP_FIELD_KEYS` | 是 | 逗号分隔的 Fernet 密钥环（每项为 `Fernet.generate_key()` 的 44 字符 base64）；第一项加密，全部可解密，用于手机号/微信加密。旧名 `MEMBERSHIP_FIELD_KEY` 仍兼容 |
| `MEMBERSHIP_HASH_KEYS` | 是 | 逗号分隔的 HMAC 密钥环，第一项用于 `mobile_hash`；旧名 `MEMBERSHIP_HASH_KEY` 仍兼容 |
| `MEMBERSHIP_DB_SCHEMA` | 否 | 默认为 `public`，测试与演示使用独立 schema |
| `MEMBERSHIP_DB_ECHO` | 否 | 设为 `1` 打印 SQL |

密钥只从环境变量读取，代码中没有任何默认密钥；缺少变量时启动即抛 `ConfigurationError`。
仓库带一份 `.env.example`（不含真实值），复制为 `.env` 后填写即可；pytest 不需要密钥变量，缺失时自动生成一次性测试密钥。

## 3. 目录

```
app/
  config.py              环境变量与 Settings
  crypto.py              Fernet 字段加密、HMAC 手机号摘要、手机号规范化
  domain/
    enums.py             四个业务枚举
    credit_code.py       GB 32100 统一社会信用代码校验
    company_name.py      企业名规范化
    dedupe.py            dedupe_key 计算
  models/
    base.py              统一业务字段 mixin
    types.py             EncryptedText TypeDecorator
    sequence.py          按日申请号计数器
    application.py       membership_application 模型
  services/
    application_no.py    原子分配 MA+日期+序号
    applications.py      提交用例：校验、判定重复、落库
  schemas.py             请求/响应模型
  db.py                  engine 与 session
  main.py                FastAPI 应用
alembic/                 迁移脚本
docs/field-dictionary.md 字段字典
scripts/                 信用代码样例、端到端演示、密钥轮换重加密
tests/                   pytest 用例
```

## 4. 初始化数据库

```bash
python -m venv .venv
. .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export MEMBERSHIP_DATABASE_URL='postgresql+psycopg://user:pass@<host>:5432/membership'
export MEMBERSHIP_FIELD_KEYS="$(python -c 'from cryptography.fernet import Fernet;print(Fernet.generate_key().decode())')"
export MEMBERSHIP_HASH_KEYS="$(python -c 'import secrets;print(secrets.token_hex(32))')"
alembic upgrade head
```

迁移会创建 `membership_application_seq`、`membership_application` 与全部索引/约束；
`alembic downgrade base` 会按依赖顺序删除它们。

## 5. 启动与调用

```bash
uvicorn app.main:app --host <bind-host> --port 8000
```

租户信息通过请求头传入（网关统一注入）：

```bash
curl -s -X POST http://<host>:8000/api/v1/membership/applications \
  -H 'Content-Type: application/json' \
  -H 'X-Org-Id: 11111111-1111-4111-8111-111111111111' \
  -H 'X-Site-Id: 22222222-2222-4222-8222-222222222222' \
  -d '{
    "company_name": "星桥（杭州）科技有限公司",
    "unified_credit_code": "91330106MA2B3C4D5D",
    "industry_code": "IND-SOFTWARE",
    "company_size": "51-200",
    "contact_name": "林茂",
    "mobile": "13800138000",
    "interest_types": ["office_space", "events"],
    "referral_source": "search",
    "description": "希望了解会员空间的工位与服务。",
    "consent_version": "2026-11"
  }'
```

响应只返回申请号、企业名、规模、状态与去重键；手机号不会回显，详情接口只返回
`138****8000` 形式的掩码。

## 6. 测试

测试需要一个可写的 PostgreSQL 16 库，会在其中创建并最终删除 `clawhunt_3077_test` 与
`clawhunt_3077_mig` 两个 schema：

```bash
export MEMBERSHIP_DATABASE_URL='postgresql+psycopg://user:pass@<host>:5432/membership'
pytest
```

（`pytest.ini` 已带 `-q`；再加一次 `-q` 会连汇总行一起省略。）

覆盖：信用代码 3 正 3 反、企业名四种写法与全角/半角括号归一、去重键稳定性、原始列密文、
手机号 HMAC 与版本前缀、密钥环轮换、申请号格式/递增/8 并发/9999 边界、模型与迁移一致性、
API 契约、迁移升降级、字段字典完整性；本机 PG16 实测 `63 passed`。

## 7. 安全说明

- `mobile` 与 `wechat_id` 在 ORM 写入时加密，读取时解密；原始列只有 Fernet token
  （以 `gAAAAA` 开头），看不到明文。
- 密文与列绑定：加密前把 `mobile:` / `wechat_id:` 前缀写入明文，解密时校验。把一列
  的 token 复制到另一列会被拒绝（`ValueError`），防止跨列挪用。
- 读回侧不信任库里的值：不是 `gAAAAA` 开头、解密失败或前缀不符，一律抛 `ValueError`；
  写入侧类型错误直接上抛，不会把明文当密文落库。
- `mobile` / `wechat_id` 可用密钥环轮换：把新密钥放在 `MEMBERSHIP_FIELD_KEYS` 最前，
  重启后新写入即用新密钥，历史密文仍能从环内旧密钥解密；随后运行
  `python scripts/rotate_keys.py` 把这些行重加密，再移除旧密钥。`mobile_hash` 的
  `v1:` 前缀标明算法版本，轮换 `MEMBERSHIP_HASH_KEYS` 后必须重跑同一脚本重建
  `mobile_hash` 与 `dedupe_key`，否则新旧行无法互相去重。
- `mobile_hash` 为独立密钥的 HMAC-SHA256，未持有密钥时无法离线预计算；同一号码稳定，
  可用于去重。若摘要密钥泄露，手机号空间（约 1.3e9）可被穷举，处置是立即轮换并整列
  重建——这是为稳定去重接受的代价。
- 服务日志与响应不输出明文手机号、微信号与数据库连接串。

## 8. 完整性核对

`docs/checks/MANIFEST.sha256` 记录除清单与脚本自身外每个文件的 sha256：

```bash
python scripts/manifest.py          # 校验，输出 manifest_ok files=49
python scripts/manifest.py --write  # 内容变更后重新生成
```
