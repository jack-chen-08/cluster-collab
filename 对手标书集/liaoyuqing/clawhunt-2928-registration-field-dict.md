# 报名记录字段字典（registration field dictionary）

面向活动报名对象的字段字典与枚举定义，交付物包含：可枚举的字段清单（机器可读）、人读字段表、审核状态与签到方式的四列枚举定义、非会员访客最少必要字段与告知同意条款，以及一套把验收判据写成等式的断言脚本。

本仓库为文档型交付，不含客户名称、真实企业信息或个人信息；示例值均为虚构测试数据。

## 仓库结构

```text
README.md                          本文件：结构、运行与测试方法、预期输出
fields.yaml                        唯一真源：41 个字段、2 组枚举、访客策略、9 条不变量
fields.json                        由 fields.yaml 生成的机器可读副本（供程序与接口桩消费）
docs/registration-fields.md        人读字段表：每字段 10 列属性，附工单列举项对照
docs/status-enums.md               审核状态 4 个、签到方式 2 个的四列定义、迁移矩阵、不变量
docs/visitor-minimal-collection.md 非会员访客最少必要字段、告知同意条款全文、保留期
docs/checks/assertions.log         断言脚本的真实输出（12 条 CHECK + ANCHOR + RESULT）
checks/gen_json.py                 fields.yaml -> fields.json
checks/render_docs.py              fields.yaml -> docs 下三份人读文档
checks/validate.py                 12 条可数断言，失败即非零退出
```

## 环境与依赖

- Python 3.11 及以上（实测 3.11.9），仅依赖 PyYAML 6.x（实测 6.0.4），无网络依赖、无数据库依赖。
- 安装：python -m pip install pyyaml
- 全部命令在仓库根目录执行。

## 运行与测试

```text
python checks/gen_json.py       # 预期输出 WROTE fields.json fields=41
python checks/render_docs.py    # 预期输出三行 RENDERED docs/... lines=...
python checks/validate.py       # 预期 12 行 CHECK 全 PASS，末行 RESULT: PASS (12/12)，退出码 0
```

三条命令均为幂等：反复执行不改变输出文件内容。改字段的正确顺序是改 fields.yaml，再依次执行上面三条命令，最后把 validate.py 的输出覆盖到 docs/checks/assertions.log。

## 断言清单（验收判据写成等式）

| 编号 | 判据 | 期望 |
| --- | --- | --- |
| A1 | 字段总数 | 41 |
| A2 | 每字段 10 项属性缺失单元格数 | 0 |
| A3 | 词表与类型违例数 | 0 |
| A4 | 审核状态枚举数 | 4（not_required、pending、approved、rejected） |
| A5 | 签到方式枚举数 | 2（qr_scan、staff_manual） |
| A6 | 枚举四列缺失数 | 0 |
| A7 | 迁移目标未定义数 | 0 |
| A8 | 非会员最少必要字段数 | 5（含集合逐项相等） |
| A9 | 访客填写 3 + 系统留痕 2 与最小集构成划分 | 成立 |
| A10 | 告知同意必备要素命中率 | 7/7 = 100% |
| A11 | 人读文档行数 | 字段 41 行、审核 4 行、签到 2 行 |
| A12 | fields.yaml 与 fields.json 一致 | 完全一致 |

断言脚本同时打印 ANCHOR 行，形如 ANCHOR docs/registration-fields.md:62 field audit_status，交付正文引用的文件行号全部来自该输出，不靠人工计数。

## 字段与工单列举项的对照

| 工单列举项 | 字段名 |
| --- | --- |
| 活动 | activity_id、activity_session_id |
| 报名人（联系人或非会员访客） | registrant_type、registrant_name、registrant_mobile、member_id |
| 所属企业 | company_id、company_name |
| 报名来源（小程序、官网、员工代报） | source、source_detail、staff_proxy_operator_id |
| 报名时间 | registered_at |
| 审核状态（4 个取值） | audit_status |
| 候补序号 | waitlist_no、waitlist_promoted_at |
| 电子票编号 | ticket_no、ticket_issued_at |
| 签到时间 | checkin_at |
| 签到方式（2 个取值） | checkin_method、checkin_operator_id |
| 取消时间 | cancelled_at、cancel_reason |
| 会后问卷提交标记 | survey_submitted、survey_submitted_at |

## 与后端约定的对接点

本单不依赖其他工单，按统一技术约定预留以下对接点，字段名与列名一致，可直接落 Alembic 迁移：

1. 活动服务：activity_id、activity_session_id 只存主键，活动名称与场次时间由活动服务提供，缺失时前端展示活动主键后 6 字符。
2. 会员与 CRM：member_id、company_id 由会员数据中台匹配，匹配失败置空并进入待建档队列，不阻塞报名。
3. 电子票服务：ticket_no 由票务服务签发，一报名一票，签发失败保留 approved 状态并进入对账队列（不变量 INV-2）。
4. 问卷服务：survey_submitted 由问卷回调置位，回调需幂等，重复回调不重复写时间。
5. 消息通知：registrant_mobile 只用于验证码与报名结果通知，通知正文不含审核备注。

## 数据与保密

- 仓库内所有姓名、企业名、手机号、邮箱、票号均为虚构示例，可直接替换。
- 不含任何真实个人信息、企业信息、客户名称、账号口令或接口凭据。
- 脱敏口径写在字段的 masking 列，日志与导出默认按该列脱敏。
