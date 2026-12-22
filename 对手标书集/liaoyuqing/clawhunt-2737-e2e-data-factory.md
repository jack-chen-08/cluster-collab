# 虚构测试数据工厂（e2e/factories）

会员空间平台的端到端测试数据工厂：用固定 seed 造**可复现**的会员企业、联系人、员工账号、楼层与房源、价格规则，
分 `build_*`（纯函数，只返回 dict）与 `create_*`（经 `ApiClient` 落库）两条路径。

全部数据都是虚构的：企业名以「（虚构）」结尾，联系人姓名以「测试」开头，手机号落在自造的 `170-0000` 虚构块内，
统一社会信用代码用 99 虚构行政区划段。项目里不含任何真实企业、真实个人信息。

## 环境与依赖

| 项 | 值 |
| --- | --- |
| Python | 3.11（3.9+ 可用，代码未用 3.9 之后的语法） |
| 运行时依赖 | `Faker>=25`（只用于 zh_CN 的姓氏与地址语料） |
| 测试依赖 | `pytest>=7.4` |
| 数据库 / 网络 | 工厂本身不依赖数据库、不发起网络请求 |

安装与运行（仓库根目录）：

    python -m pip install -r requirements.txt
    python -m pytest
    python scripts/generate_sample.py

预期输出（本次实测）：

    58 passed in 3.92s
    companies-100.json      records=100  bytes=80759   sha256_prefix=c0ebb768e7dd5ba3
    mixed-sample.json       records=1    bytes=15722   sha256_prefix=7167439ef0e62ee1

## 目录结构

    e2e/__init__.py
    e2e/factories/__init__.py      对外导出面
    e2e/factories/base.py          Factory 基类：seed 派生、run_id、count、overrides、build/create 分层
    e2e/factories/api.py           ApiClient 协议、ApiError、StubApiClient
    e2e/factories/labels.py        产业方向、会籍档位、空间类型、租期、付款方式、99 虚构行政区划
    e2e/factories/uscc.py          GB 32100-2015 统一社会信用代码生成与校验
    e2e/factories/phone.py         虚构手机号块 170-0000
    e2e/factories/companies.py     会员企业
    e2e/factories/contacts.py      联系人
    e2e/factories/staff.py         7 类员工账号 + 登录链路
    e2e/factories/spaces.py        楼层与房源（三类空间）
    e2e/factories/pricing.py       价格规则表（会籍 × 空间 × 租期 × 付款方式）
    scripts/generate_sample.py     生成 examples/ 下的样例 JSON 并打印条数、字节数与 sha256 前 16 位
    tests/                         pytest 用例（58 条）
    examples/                      样例输出 JSON
    docs/checks/ac-evidence.log    AC 与用例的对应表（机器可读）

## seed、run_id 与确定性

**seed**：工厂的唯一随机源。每条记录的种子是 `sha256(seed|kind|index)` 的前 64 位，
所以任意一条记录的结果只取决于 `(seed, 对象类别, 序号)`——**与调用顺序无关**。
先造 3 条再取第 41 条，和直接取第 41 条，得到的字节完全一致（`test_index_is_order_independent`）。

**run_id**：默认 `run-` + `sha256('run_id|' + seed)` 的前 8 位，同一 seed 恒等；
也可用 `CompanyFactory(seed=..., run_id='run-manual-0001')` 显式指定。
所有对象（企业/联系人/员工/楼层/房源/价格规则）共用同一个 run_id，落库后可按它一键清理回归数据。

**确定性口径**：工厂不读系统时钟、不用自增全局计数、不产生随机 UUID。
时间类字段（`joined_on`、`effective_from`）是常量或由 index 推出的固定值；
`id` 是 `uuid5(固定命名空间, seed|kind|index)`，跨进程稳定。
因此 `json.dumps(records, sort_keys=True)` 的两次输出逐字节相同，这就是 AC1 的判据。

## 字段说明

### 会员企业（`CompanyFactory`，`POST /crm/companies`）

| 字段 | 说明 |
| --- | --- |
| `id` / `run_id` / `org_id` / `site_id` | 信封字段，全部由 seed 派生 |
| `name` | `示例{天干}{产业词}科技有限公司（虚构）`，恒以「（虚构）」结尾 |
| `short_name` | 去掉尾缀的简称 |
| `uscc` | 18 位统一社会信用代码，GB 32100 与 GB 11714 两层校验都成立 |
| `industry_code` / `industry_label` / `industry_tags` | 产业方向，取自 `labels.INDUSTRY_LABELS` 字典（12 类） |
| `region_code` / `region_name` | 99 虚构行政区划段 |
| `member_tier` / `member_tier_name` | 会籍档位：basic/standard/premium/enterprise |
| `member_no` | 会员编号 |
| `phone` | 虚构号 |
| `employee_count` | 员工规模 |
| `registered_capital_cents` | 注册资本，**整数、单位分** |
| `joined_on` | 入会日期（由 index 推出的固定日期） |
| `status` | active / suspended / exited |
| `is_fictional` | 恒为 true，便于消费端二次过滤 |

### 联系人（`ContactFactory`，`POST /crm/contacts`）

| 字段 | 说明 |
| --- | --- |
| `name` | `测试{天干} {两位序号}`，恒以「测试」开头 |
| `company_index` | 关联企业序号（0-99） |
| `title_code` / `title` | 职务：ceo/cfo/admin/hr/ops/bd |
| `is_decision_maker` | 是否决策人；只可能出现在 ceo/cfo 两类职务上 |
| `phone` | 虚构号 |
| `email` | `testNNN@example.test`（`.test` 是 RFC 2606 保留域，永远不会投递） |
| `wechat_bound` / `preferred_contact` / `status` | 触点偏好与状态 |

### 员工账号（`StaffFactory`，`POST /iam/users` + `POST /auth/login`）

7 类角色固定为：招商顾问、运营主管、会所负责人、会员经理、前台、财务、管理员。
`index % 7` 决定角色，所以 `build_many(7)` / `create_all_roles()` 正好覆盖全部 7 类。

| 字段 | 说明 |
| --- | --- |
| `username` / `login_name` | `e2e_{role}_{序号}` |
| `role_code` / `role_name` | 7 类角色之一 |
| `department` / `data_scope` | 默认部门与数据范围（site:/org: 两级） |
| `initial_password` | 可抛弃的联调口令 |
| `login_token` / `login_ok` | **仅 create 路径**：登录回执，见下节 |

### 楼层与房源（`FloorFactory` / `SpaceFactory`）

三类空间的口径写在 `spaces.SPACE_TYPE_RULES`：

| 空间类型 | 工位 | 计出租率 | 计价方式 |
| --- | --- | --- | --- |
| `private_office` 独立办公室 | 有（4/6/8/10/12） | 是 | 按间 `room` |
| `open_desk` 开放工位区 | 有（20/30/40/50） | 是 | 按工位 `seat` |
| `shared_space` 共享空间 | 无（0） | **否** | 含在会籍权益内 `included` |

出租率分母只统计 `counted_in_occupancy=True` 的房源，共享空间怎么造都不会把出租率算歪。

### 价格规则（`PricingFactory`，`POST /space/price-rules`）

一条规则 = 会籍档位 × 空间类型 × 租期 × 付款方式，4×3×4×4 = **192** 条，`build_many(192)` 就是一张完整价格表。

| 字段 | 说明 |
| --- | --- |
| `rule_key` | `{tier}-{space_type}-t{租期}-{付款方式}`，可直接做唯一键 |
| `billable` | 共享空间为 false |
| `base_month_cents` | 基准月价（分） |
| `tier_factor_bp` / `term_discount_bp` / `payment_discount_bp` | 三层系数，单位 basis point（万分之一，10000 = 不打折） |
| `month_cents` | 折后月价（分），整数运算：`base * tier * term * pay // 10000**3` |
| `total_cents` | `month_cents * term_months` |
| `deposit_cents` | 押金 = 两个月 |
| `currency` / `effective_from` / `effective_to` / `version` | 生效口径 |

金额全过程整数运算，不出现浮点；折扣拆成两个可解释的系数，出问题能定位到是哪一层算错。

## 为什么手机号是 170-0000 块

工厂号码的形态是 `170 0000 S III`：

* 前 3 位 `170`：虚拟运营商号段，不是基础运营商的主力号段；
* 第 4-7 位固定 `0000`：该中段在 170 号段内没有实际放号记录，整批号码落在一个可识别的虚构块里；
* 第 8 位 `S`：对象类别（1 企业 / 2 联系人 / 3 员工 / 4 楼层 / 5 房源 / 6 价格规则），一眼可辨这条号码属于哪类测试数据；
* 第 9-11 位 `III`：对象内序号，保证同类内不重复。

好处是同时满足三条：格式合法（11 位数字）、可肉眼识别为工厂数据、不会命中真实用户号码。
`phone.is_fictional_phone()` 是判据，工厂的 `validate()` 用它兜底，
联系人/员工/房源只要号码跑出这个块就直接抛 `ValueError`。

## USCC 算法依据（GB 32100-2015）

1. **字符集** 31 位：`0123456789ABCDEFGHJKLMNPQRTUWXY`，剔除 I、O、S、V、Z（与 1、0、5、U、2 易混）；
2. **结构**：1 位登记管理部门 + 1 位机构类别 + 6 位行政区划 + 9 位组织机构代码 + 1 位校验码；
3. **校验位**：前 17 位按权重 `1,3,9,27,19,26,16,17,20,29,25,13,8,24,10,30,28` 加权求和，
   `c = 31 - (sum % 31)`，`c == 31` 时取 0，再查字符集得到第 18 位；
4. **第二层**：9 位组织机构代码本身按 GB 11714 校验（权重 `3,7,9,10,5,8,4,2`，余数 10 记 X、11 记 0）。
   工厂生成时先把这一层做对，所以 `is_valid_uscc(code, strict=True)` 两层都过。

`strict=True` 还额外要求行政区划必须是本项目的 99 虚构段——这样即使有人把真实区划代码传给 `make_uscc`，
也会在 strict 校验里被挡下（`test_strict_mode_rejects_real_region_codes`）。

## 扩展一个新对象

以「优惠券」为例，四步：

1. 在 `e2e/factories/labels.py` 加枚举（如果有固定取值）；
2. 新建 `e2e/factories/coupons.py`：

       from .base import Factory

       class CouponFactory(Factory):
           kind = 'coupon'            # 参与随机源派生与 uuid5 命名空间
           endpoint = '/crm/coupons'  # create 路径要打的端点
           label = '优惠券'

           def compose(self, index, rnd, fk):
               return {'code': 'CP' + str(index).rjust(4, '0'), 'amount_cents': 1000 * (index % 9 + 1)}

           def validate(self, record):
               if record['amount_cents'] <= 0:
                   raise ValueError('金额必须 > 0')

3. 在 `e2e/factories/__init__.py` 导出 `CouponFactory`；
4. 在 `tests/` 加用例，至少要覆盖：同 seed 两次 `build_many` 逐字节相同、`build` 不触发 `ApiClient`、`create` 打到 `endpoint`。

`kind` 是随机源的一部分，改 `kind` 等于换了一整套数据；上线后再改会让历史回归基线失效，所以定下来就别动。

## 对接点（依赖接口桩的三处）

工厂只依赖一个鸭子类型对象：`post(path, payload) -> dict`（见 `api.ApiClient` 协议）。
三个业务域各有一个端点前缀，真实联调时按下面这张表替换 `ApiClient` 实现即可，工厂代码不用改：

| 依赖 | 端点 | 工厂 | 真实实现要点 |
| --- | --- | --- | --- |
| S2-CRM（CRM 核心对象） | `/crm/companies`、`/crm/contacts` | `CompanyFactory`、`ContactFactory` | 需按 `id`（uuid5）幂等 upsert，重复跑不产生重复企业 |
| S2-IAM（身份、角色与数据范围） | `/iam/users`、`/auth/login` | `StaffFactory` | 建号后立即登录拿 token；`role_code` 要能映射到真实角色 |
| S2-SPACE（空间与租约） | `/space/floors`、`/space/spaces`、`/space/price-rules` | `FloorFactory`、`SpaceFactory`、`PricingFactory` | 价格规则按 `rule_key` 建唯一约束；`counted_in_occupancy` 必须参与出租率计算 |

`StubApiClient` 是这套协议的参考实现：在内存里记录每次 `(path, payload, response)`，
并在 `/auth/login` 上返回 `token`/`expires_in`。它是单元测试与 AC4 的取证手段，不是生产代码。

## 测试与 AC 的对应

| AC | 用例 |
| --- | --- |
| AC1 同 seed 两次 100 家企业 diff 为空 | `tests/test_determinism.py::test_ac1_two_runs_of_100_companies_are_byte_identical` |
| AC2 USCC 100% 过校验位 | `tests/test_uscc.py::test_ac2_all_generated_uscc_pass_check_digit` |
| AC3 命名后缀/前缀 | `tests/test_naming.py::test_ac3_every_company_name_ends_with_fictional_marker`、`::test_ac3_every_contact_name_starts_with_test_prefix` |
| AC4 7 类员工各 1 个账号并登录 | `tests/test_staff_login.py::test_ac4_seven_roles_login_once_each` |

完整对应表（含实测命令与输出摘要）见 `docs/checks/ac-evidence.log`。

## 已知限制

* **没有客户测试环境**：AC4 的「成功登录测试环境」用 `StubApiClient` 验证登录链路（建号 → 登录 → 拿 token），
  真实环境的对接点就是上表的 `ApiClient` 实现；换成真实实现后同一组用例可直接复用。
* 联系人 `company_index` 只是序号关联，没有跨对象外键解析；需要强关联时在 `create` 层用返回值建映射。
* 姓名语料只用 Faker 的姓氏库，名字部分是自造的「示 + 序号」，不做性别/年龄推断。
* 时间字段是固定值或由 index 推出，不支持按当前时间滚动的用例；需要时用 `overrides` 显式传入。
