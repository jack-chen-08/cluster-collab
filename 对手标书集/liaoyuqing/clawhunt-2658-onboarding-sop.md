# 新会员入会引导 SOP（签约后 30 天）

会员空间平台首批 SOP 草案：把「签约 → 入会 → 首次复盘」这 30 天的引导流程固化成**可校验的结构化 JSON**、一页说明文档和一张时间轴图。步骤编号、执行岗位、相对天数（自然日）、必填输出、超时升级全部机器可读，可直接被 SOP 工作台按签约事件实例化。

![时间轴示意图](docs/timeline.png)

## 交付物

| 文件 | 内容 |
| --- | --- |
| [`sop/onboarding_sop.json`](sop/onboarding_sop.json) | SOP 步骤主干：11 步、6 个岗位、45 个必填输出字段、22 条升级规则 |
| [`docs/onboarding-sop.md`](docs/onboarding-sop.md) | 一页说明文档：口径、角色、主干表、升级规则、判定标准、对接点 |
| [`docs/timeline.svg`](docs/timeline.svg) / [`docs/timeline.png`](docs/timeline.png) | 时间轴示意图：D0–D30 连续刻度，11 个步骤条形与升级对象 |
| [`schema/onboarding_sop.schema.json`](schema/onboarding_sop.schema.json) | JSON Schema（2020-12），字段契约与取值约束 |
| [`scripts/validate_sop.py`](scripts/validate_sop.py) | 结构校验器（仅标准库），19 项检查逐条对应验收标准 |
| [`scripts/render_timeline.py`](scripts/render_timeline.py) / [`scripts/svg_to_png.py`](scripts/svg_to_png.py) | 由图 JSON 生成 SVG，再渲染 PNG |
| [`docs/checks/`](docs/checks) | 自检证据：校验器输出、pytest 日志、AC 对照表 |

## 目录结构

```
clawhunt-2658-onboarding-sop/
├─ sop/onboarding_sop.json          # SOP 主干（唯一事实源）
├─ schema/onboarding_sop.schema.json
├─ docs/
│  ├─ onboarding-sop.md             # 一页说明文档
│  ├─ timeline.svg / timeline.png   # 时间轴（PNG 为 SVG 的 2 倍密度渲染）
│  └─ checks/                       # 自检证据（可复跑，勿手改）
├─ scripts/                         # 校验、绘图、一键自检
└─ tests/                           # 64 个回归用例
```

## 环境与依赖边界

- 运行时（`scripts/validate_sop.py`、`scripts/render_timeline.py`）：只用 **Python 3.9+ 标准库**，不安装任何第三方包；干净环境里 `python scripts/validate_sop.py sop/onboarding_sop.json` 可直接跑。
- 测试与 JSON Schema 校验：需要开发依赖 `pip install -r requirements-dev.txt`（版本已钉：pytest 8.4.2、jsonschema 4.26.0）。这两项只服务于测试和 schema 校验，不装也不影响 SOP 数据被任何 JSON 解析器读取。
- PNG：`docs/timeline.png` 已随仓库提交，**复核时不需要浏览器**；只有从 SVG 重新渲染 PNG 才需要本机 Edge/Chrome（可用环境变量 `CHROME_PATH` 指定浏览器可执行文件），没有浏览器时直接看 `docs/timeline.svg`。
- 仓库为公开仓库，符合平台「交付仓库默认公开、匿名可读」的约定；内容全部为演示数据，无客户真实信息。

```bash
python -m pip install -r requirements-dev.txt   # 仅测试/校验用，运行时不需要
```

## 3 分钟自检（以下均在本仓库实测）

```bash
python scripts/validate_sop.py sop/onboarding_sop.json --artifacts docs
```

```
SOP 校验：sop\onboarding_sop.json
[PASS] ac2.parse                  UTF-8 解码与 json.loads 均通过
[PASS] ac1.step_count             步骤 11 个
[PASS] ac1.escalation             全部 11 个步骤通过
[PASS] ac2.day_only               全文未出现小时/分钟/工作日表述
[PASS] ac2.coverage               覆盖 D0..D30，节点：D0、D1、D2、D3、D5、D7、D10、D14、D21、D25、D30
[PASS] ac3.svg                    0..30 连续刻度 31 个，步骤条 11 个，D0/D30 端点齐全
[PASS] ac3.png                    timeline.png 3200x1800，325.1 KB
步骤数：11；检查项：19；未通过：0
结论：PASS 全部通过
```

```bash
python -m pytest -q
```

```
64 passed in 1.20s
```

```bash
python scripts/run_checks.py      # 一键重跑校验 + 用例，并刷新 docs/checks/ 证据
```

```
[PASS] AC1  步骤数量 >= 8              11
[PASS] AC1  每步写明必填输出               45 个输出字段，全部含 check 判定
[PASS] AC2  相对时限统一用天数              覆盖 D0..D30
[PASS] AC3  时间轴覆盖第 0 至 30 天        SVG 逐日刻度 31 个（0..30）
校验器退出码：0；pytest：64 passed in 1.20s
结论：PASS 全部通过
```

## 重新生成时间轴

```bash
python scripts/render_timeline.py sop/onboarding_sop.json docs/timeline.svg
python scripts/svg_to_png.py docs/timeline.svg docs/timeline.png --scale 2
```

```
已生成 docs\timeline.svg（19067 字节，11 个步骤）
渲染：timeline.svg -> timeline.png（1600x900 @2x）
完成：3200x1800，325.1 KB
```

图由 JSON 绘制，改 SOP 后重跑这两条命令即可，不要手工编辑 SVG；`tests/test_render.py` 会校验提交的 SVG 与渲染结果逐字节一致。

## 验收标准对照

| AC | 怎么满足 | 证据 |
| --- | --- | --- |
| 1. 步骤不少于 8 个，每步写明岗位、相对时限、必填输出和升级规则 | 共 **11 步**（S01–S11）；每步含 `role`/`support_roles`、`day_offset`+`due_within_days`、`required_outputs[]`（每项带 `check` 判定）、`escalation[]`（超时天数、升级对象、通知渠道、处置动作） | `sop/onboarding_sop.json`；`python scripts/validate_sop.py ...` 的 `ac1.step_count`/`ac1.step_fields`/`ac1.outputs`/`ac1.escalation` 四项 PASS；`tests/test_sop.py` 中按步骤参数化的 4 组用例 |
| 2. JSON 可解析，相对时限统一用天数 | UTF-8 无 BOM，`json.loads` 通过；顶层 `time_unit = "day"`；`day_offset` 为整数（D0–D30），`due_within_days` 为 0–7 的整数；全文扫描无「小时/分钟/工作日」表述 | `ac2.parse`/`ac2.time_unit`/`ac2.day_integer`/`ac2.day_only` 均 PASS；`test_ac2_no_hour_or_minute_units_anywhere` 与 4 个反向对照用例 |
| 3. 时间轴示意图覆盖第 0 天到第 30 天 | SVG 含 `data-day="0"`–`data-day="30"` 共 **31 个连续逐日刻度**、11 个步骤条、D0/D30 端点标注；PNG 为 2 倍密度渲染 | `docs/timeline.svg`、`docs/timeline.png`（3200x1800）；`ac3.svg`/`ac3.png` PASS；`tests/test_render.py` 6 个用例 |

## JSON 结构速览

```json
{
  "time_unit": "day",
  "anchor_event": { "event": "contract.signed" },
  "horizon_days": 30,
  "roles": [ { "name": "会员经理", "duty": "..." } ],
  "steps": [
    {
      "id": "S04", "name": "能力卡共建",
      "day_offset": 3, "due_within_days": 2,
      "role": "会员经理", "support_roles": ["前台"],
      "trigger": { "type": "event", "event": "profile.completed", "description": "..." },
      "required_outputs": [
        { "key": "capability_card_completeness", "label": "能力卡完成度", "type": "integer",
          "required": true, "minimum": 80, "maximum": 100, "check": "..." }
      ],
      "escalation": [
        { "after_overdue_days": 2, "escalate_to": "运营主管", "channel": "...", "action": "..." }
      ]
    }
  ]
}
```

- `day_offset`：相对签约日的天数，签约当天为 0；`due_within_days`：自该节点起允许完成的天数，0 表示当天完成。
- `required_outputs[].key` 即建议的 CRM/工作台字段名，`check` 说明「怎么算完成」，`type/minimum/maximum/enum` 可直出表单校验。
- `escalation[]` 按 `after_overdue_days` 严格递增，形成「运营主管 → 空间负责人 → 区域运营负责人」三级升级。

## 设计取舍

- **为什么是 11 步而不是 6 步**：约定节点是 D0 交接、D1 开通、D3 能力卡、D7 首推、D14 回访、D30 复盘；但能力卡要有人审核、推荐要有人回收反馈、复盘要有人备数据，否则节点落不了地。因此插入 D2 建档、D5 审核、D10 反馈、D21 校准、D25 备料五个衔接步骤，六个约定节点的时间要求不变。
- **为什么统一自然日**：跨岗位协作里「工作日」会因为排班、节假日产生歧义；自然日可直接由签约时间戳加天数算出提醒时间。代价是不排除法定节假日，见「已知边界」。
- **为什么每个输出都写 `check`**：SOP 最容易退化成「填个表就算完成」。把能力卡 ≥80 分、推荐 ≥3 个对象、回访四要素、复盘五项指标写成可判定的规则，才能被工作台自动卡住。
- **为什么图由脚本生成**：时间轴与 JSON 同源，改步骤后图不会和文档脱节；`test_render.py` 会拦住手工改图。

## 已知边界

- **未接真实系统**：CRM、SOP 工作台、会员端均为接口桩，`integration_points` 只声明字段契约，不含真实接口调用代码。
- **自然日不等于工作日**：按自然日计时，遇法定节假日仍会触发超时提醒；若客户要求按工作日，需要改 `time_convention` 并在工作台侧实现节假日日历，SOP 结构不用动。
- **升级通知未落地**：升级渠道写的是「SOP 工作台提醒 + 群/电话」，实际推送依赖工作台能力，本仓库不含通知服务。
- **PNG 重渲染依赖本机浏览器**：仓库已提交 PNG；换机器重渲染需要 Edge/Chrome，`scripts/svg_to_png.py` 会明确报错而不是静默产出空图。
- **规模**：单站点、企业会员、首个 30 天；不含续费年框、活动访客、跨站点联合会员。

## 数据与保密

全部内容为虚构示例，不含真实企业、个人信息与客户名称；示例中不出现任何账号、令牌或内网地址。能力卡的「可披露范围」字段即为对外披露前的最小化授权而设。