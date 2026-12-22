# 会员空间平台 · UAT 测试数据准备脚本

订单 #3262【S4-UAT-029】交付物。在测试环境一次性生成 UAT 所需的全部虚构业务数据，
输出逐表统计与各岗位测试账号清单，并用可执行断言自证三条验收标准。

- 技术栈：Python 3.11+ / SQLAlchemy 2 / SQLite 内存库（主路径）/ PostgreSQL 16（可选加验）
- 全部数据为合成虚构数据，不含任何真实个人信息或真实企业信息
- 全离线可跑通，不依赖外部服务；S2-CRM 依赖默认走进程内接口桩

## 一、生成口径

| 数据对象 | 表名 | 要求数量 | 说明 |
| --- | --- | --- | --- |
| 会所 | uat_club | 2 | 场地、面积、会议室数、租金（分） |
| 员工账号 | uat_staff_account | 12 | 覆盖全部 8 个岗位，每个岗位至少 1 个 |
| 会员企业 | uat_member_company | 80 | 5 种生命周期状态 + 4 档健康分 |
| 联系人 | uat_contact | 200 | 归属会员企业，标注决策角色 |
| 线索 | uat_lead | 60 | 含来源、意向、状态、评分 |
| 招商商机 | uat_opportunity | 30 | 覆盖 6 个阶段，金额以分存整数 |
| 活动 | uat_event | 10 | 含类型、状态、容量、报名数 |
| 供需条目 | uat_supply_demand | 50 | 供给与需求各 25 条 |
| 租约 | uat_lease | 40 | 含账期、押金、状态 |
| 合计 | - | 484 | - |

岗位目录（8 个岗位 / 12 个账号）：

| 岗位编码 | 岗位名称 | 账号数 | 职责 |
| --- | --- | --- | --- |
| platform_admin | 平台管理员 | 2 | 平台配置、账号与审计 |
| bd_lead | 招商主管 | 2 | 招商目标拆解与商机评审 |
| bd_specialist | 招商业务员 | 2 | 线索跟进与商机推进 |
| member_service | 会员服务专员 | 2 | 会员企业服务对接与健康分跟进 |
| operation | 运营专员 | 1 | 活动执行与供需条目维护 |
| event_planner | 活动策划 | 1 | 活动方案与报名流程 |
| finance | 财务会计 | 1 | 租约账期与费用核对 |
| front_desk | 前台接待 | 1 | 到访登记与场地协调 |

生命周期状态：prospect（潜在会员）、signed（已签约）、growing（成长中）、
at_risk（风险关注）、churned（已流失），数量分布 16 / 24 / 20 / 12 / 8。
健康分 0 - 100，按 80 / 65 / 50 分成「优 / 良 / 中 / 弱」四档。

## 二、运行前提

- Python 3.11 及以上
- SQLAlchemy 2（本机实测 2.0.36）
- pytest（本机实测 8.3.4），仅跑测试套件时需要
- PostgreSQL 16 驱动 psycopg 3，仅做可选加验时需要

安装：

```
pip install -r requirements.txt
```

主路径只用 SQLite 内存库，随 Python 标准库自带，无需额外安装数据库。

运行前必须提供员工口令环境变量 UAT_SEED_PASSWORD（必填，无内置默认值，缺失即报错退出）。
仓库根目录提供 `.env.example` 作为变量清单示例（仅变量名与默认项注释，不含任何真口令），两种设置方式任选：

```
cp .env.example .env         # 复制示例后编辑 .env 填入 UAT_SEED_PASSWORD，并在 shell 中载入
# 或直接在当前 shell 设置：
export UAT_SEED_PASSWORD=<你的测试口令>    # Windows: set UAT_SEED_PASSWORD=<你的测试口令>
```

## 三、生成与验证命令

```
export UAT_SEED_PASSWORD=<你的测试口令>
python -m app seed --seed 20260101 --out-dir artifacts --sync-crm   # 生成数据 + 账号清单 + 摘要
python -m app verify --seed 20260101                                # 两次生成一致性校验
python -m app scan --seed 20260101                                  # 个人信息扫描
python -m pytest tests -q                                           # 完整测试套件
python scripts/run_checks.py                                        # 一键跑完以上四项并汇总结论
python scripts/scan_repo_text.py                                    # 仓库文本卫生扫描
python scripts/pg16_verify.py --seed 20260101 --drop                # 可选：PostgreSQL 16 加验
```

预期输出：

- `seed` 最后打印 `SEED_OK`，并给出逐表统计表、各岗位账号清单与逐表摘要哈希；
- `verify` 最后打印 `VERIFY_OK`，两次生成的逐表行数与摘要哈希逐项一致；
- `scan` 打印 `SCAN_OK`，个人信息扫描 0 命中；
- `pytest` 打印 `24 passed`；
- `run_checks.py` 最后打印 `CHECKS_OK: seed / verify / scan / pytest 全部通过`；
- `scan_repo_text.py` 打印 `TEXT_SCAN_OK`，禁用标记词与私有地址、密钥特征均 0 命中。

退出码约定：0 通过，1 断言或扫描失败，2 参数或环境未就绪。

## 四、输出产物

| 产物 | 路径 | 内容 |
| --- | --- | --- |
| 各岗位测试账号清单 | artifacts/accounts.md | 12 个账号按岗位分组，含登录名、显示名、所属会所、邮箱、合成手机号 |
| 数据摘要 | artifacts/summary.json | 逐表行数、逐表摘要哈希、整库摘要哈希、岗位覆盖列表 |
| 验收报告 | artifacts/report.md | 统计表 + 摘要哈希 + 账号清单 |
| 逐条 AC 证据 | docs/checks/ac-states.log | 每行「AC 编号 \| 检查项 \| 期望值 \| 实测值 \| 证据文件」 |
| 实跑日志 | docs/checks/seed-run.log、verify-run.log、scan.log、pytest.log、text-scan.log | 各命令的原始输出与退出码 |

账号清单样例见 artifacts/accounts.md，清单不打印口令明文，只提示口令取自环境变量 UAT_SEED_PASSWORD。

## 五、确定性说明

同一个随机种子两次运行，逐表行数与逐表摘要哈希完全一致，测试与命令都是可执行断言。
做法有四条：

1. 随机源按用途派生：random.Random(sha256("种子:用途"))，各表互不干扰；
2. 主键由 uuid5(种子, 业务键) 派生，不用自增；
3. 时间字段取自固定基准时刻加确定性偏移，不取当前时间；
4. 密码散列的盐由 sha256("种子:salt:登录名") 派生，PBKDF2 结果稳定。

摘要哈希口径：每行各列按列名排序拼成签名，整表按主键排序逐行拼接，取 SHA-256；
整库摘要再把各表摘要按固定表序哈希一次。凭据类列（password_hash）不参与摘要，
因此摘要只反映业务数据本身、与运行口令无关，任何人在任一口令下都能复现同一摘要。
改动种子后摘要会变化，测试里有反向用例覆盖。

## 六、无真实个人信息

生成的数据全部来自 app/naming.py 里的固定语料池，不读取任何外部数据集。合成规则：

- 手机号：一律使用显式 "TEST-" 前缀 + 8 位流水（如 TEST-00000001），这是合成测试号，
  不对应任何真实用户，也不属于任何运营商真实号段；
- 邮箱：保留域名 uat.example.invalid，无法路由到任何真实邮箱；
- 姓名：统一带 UAT- 前缀；
- 企业名、活动名、供需标题：统一带「虚构」标记；
- 统一社会信用代码：统一 UAT 前缀。

`python -m app scan` 会扫描全部文本列，按上面 5 条规则加一条身份证号形态规则判定，
命中即退出码非 0。测试 tests/test_no_pii.py 同时用独立断言复核同一批事实。所有手机号均为合成测试号，不对应任何真实用户。

## 七、S2-CRM 对接点

本单依赖 S2-CRM（CRM 核心对象）。主路径默认使用进程内接口桩，保证全离线可跑通；
把 CRM_MODE 置为 live 并提供 CRM_API_BASE_URL 与 CRM_API_TOKEN 即可切到真实服务，
两种模式调用契约完全一致，实现在 app/integrations/crm_client.py。

| 方法 | 路径 | 用途 | 对应生成对象 |
| --- | --- | --- | --- |
| POST | /api/v1/crm/members | 会员企业主数据写入 | 80 家会员企业 |
| POST | /api/v1/crm/contacts | 联系人写入 | 200 个联系人 |
| POST | /api/v1/crm/leads | 线索写入 | 60 条线索 |
| POST | /api/v1/crm/opportunities | 招商商机写入 | 30 个商机 |
| GET | /api/v1/crm/members/{external_id} | 按外部主键回读校验 | 会员企业 |

external_id 用各对象的业务编码（UAT-MC-001、UAT-LD-001 等），保证多次生成之间引用稳定。
令牌只从环境变量读取，不写入代码、文档或日志。

## 八、环境变量

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| UAT_SEED | 20260101 | 随机种子 |
| UAT_DATABASE_URL | sqlite+pysqlite:///:memory: | 数据库连接串；切 PostgreSQL 时改为 postgresql+psycopg://<user>:<password>@<host>:<port>/<dbname> |
| UAT_ORG_ID | org-uat-memberspace | 机构标识，写入每张业务表的 org_id |
| UAT_SEED_PASSWORD | 无默认值，必填 | 员工账号初始口令；只从环境变量读取，未设置时各命令直接报错退出，代码内不保存任何口令字面量 |
| CRM_MODE | stub | stub 走进程内接口桩，live 走真实 S2-CRM |
| CRM_API_BASE_URL | 空 | live 模式必填，S2-CRM 服务地址 |
| CRM_API_TOKEN | 空 | live 模式必填，从环境变量读取 |
| CRM_TIMEOUT | 5 | live 模式单次请求超时秒数 |
| PG16_URL | 空 | 可选加验用；脚本 pg16_verify.py 读取它连接 PostgreSQL 16 |

## 九、目录结构

```
app/
  config.py               环境变量装配
  db.py                   引擎与会话工厂（SQLite 内存库 / PostgreSQL）
  models.py               9 张业务表模型（统一 id/org_id/site_id/审计字段/软删除）
  roles.py                岗位目录
  naming.py               虚构语料池与确定性命名
  generator.py            数据集生成器
  digest.py               逐表摘要哈希与行数统计
  accounts.py             各岗位测试账号清单渲染
  scan.py                 个人信息扫描规则
  sync.py                 推送 S2-CRM
  cli.py                  命令行入口
  integrations/crm_client.py  S2-CRM 接口桩与真实客户端
scripts/
  run_checks.py           一键跑全部检查
  scan_repo_text.py       仓库文本卫生扫描
  pg16_verify.py          PostgreSQL 16 可选加验
tests/                    pytest 测试套件
docs/checks/              逐条 AC 证据与实跑日志
artifacts/                账号清单、摘要、验收报告
```

## 十、业务表统一约定

与平台其他工单保持一致：id 为 UUID 字符串主键；每张业务表含 org_id、site_id、created_at、
created_by、updated_at、deleted_at（软删除）；金额一律以「分」存整数，字段名以 _cents 结尾；
配置与密钥只从环境变量读取；不引入任何向境外发送数据的第三方 SDK（运行期只用 Python 标准库与 SQLAlchemy）。
