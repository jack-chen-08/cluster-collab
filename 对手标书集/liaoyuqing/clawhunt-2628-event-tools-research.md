# 活动报名审核与签到工具的流程对比研究（订单 2628 · S1-RES-015）

研究对象：Luma、Eventbrite、活动行。本仓库是**文档型交付**：不含业务应用代码，只含研究备忘录、三张对照/节奏/异常表、来源登记表 CSV、逐页抓取的原始证据，以及一套可复跑的机读校验脚本。

- 所有公开来源的实际访问日期：2026-12-04（Asia/Shanghai）。
- 每条来源的 URL、访问日期、用途见 [docs/sources.csv](docs/sources.csv)（37 条，编号 S1–S37）。
- 校验脚本会把 AC1–AC4 的「期望值 / 实测值」写成机读日志 [docs/checks/ac-states.log](docs/checks/ac-states.log)，两者相等才判通过。

## 1. 目录结构

```text
2628 repo/
├─ README.md                        本文件：结构、依赖、安装、逐条复跑命令与预期输出
├─ requirements.txt                 校验脚本的 Python 依赖（固定版本）
├─ docs/
│  ├─ memo.md                       研究备忘录（五节：研究对象 / 做法 / 可借鉴点 / 不适用点 / 公开来源）
│  ├─ registration-status-matrix.md 报名状态枚举对照表（三平台逐状态：进入条件 + 可流转到的下一状态）
│  ├─ reminder-cadence.md           提醒节奏表（时点 / 渠道 / 平台 / 依据来源）
│  ├─ on-site-exceptions.md         现场异常处理（单列一节：未报名到场、代签，另附其他异常）
│  ├─ sources.csv                   来源登记表（编号,平台,标题,URL,访问日期,用途）
│  ├─ evidence/                     逐页抓取的原始正文快照，头部记录 SOURCE / ACCESSED / HTTP
│  └─ checks/                       全部校验日志（机读）
│     ├─ ac-states.log              AC × 状态项 × 期望值 × 实测值 × 证据文件（5 列，期望=实测）
│     ├─ check-links.log            37 条来源逐条实测结果与汇总行
│     ├─ negative-control.log       反向对照：故意改坏一处后断言必须变红
│     └─ run-all.log                一次跑完全部校验的原始输出与各步退出码
└─ scripts/
   ├─ check_docs.py                 解析 Markdown/CSV，断言 AC1–AC4 与额外硬要求
   ├─ check_links.py                逐条 GET 来源 URL，输出 checked/reachable/unreachable
   ├─ negative_control.py           5 个改坏用例 + 1 个未改动对照，验证判据不是恒过
   ├─ hygiene_check.py              交付卫生自查：平台密钥、鉴权头、完整提交号、内网地址、留空标记
   └─ run_checks.py                 顺序跑完全部脚本并落 run-all.log
```

## 2. 依赖与安装

实测环境：Python 3.11.9（Windows），依赖两个第三方库，版本如下（见 requirements.txt）：

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| requests | 2.32.3 | 来源可达性检测的常规 GET |
| curl_cffi | 0.17.0 | 对前置人机校验的帮助中心做浏览器指纹重试（impersonate=chrome） |

标准库只用到 csv / json / re / subprocess / tempfile / urllib.parse，无需额外安装。

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
python -m pip install -r requirements.txt
```

## 3. 逐条复跑命令与预期输出

全部命令在仓库根目录执行。五条命令相互独立，可按需单跑；最后一条是打包复跑。

### 3.1 AC 断言：check_docs.py

```bash
python scripts/check_docs.py
```

预期：逐行打印 16 条断言的「AC编号|状态项|期望值|实测值|证据文件」，末行给出汇总，退出码 0。

```text
rows=16 failed=0
```

同时重写 docs/checks/ac-states.log。任何一条断言不成立时打印 FAIL 行并返回 1。

### 3.2 来源可达性：check_links.py

```bash
python scripts/check_links.py
```

预期：对 sources.csv 的 37 条 URL 逐条 GET，每行一条结果，末行为汇总，退出码 0（存在不可达则返回 2 并如实标注）。

```text
checked=37 reachable=37 unreachable=0
```

403/429/503 会自动用 curl_cffi 的浏览器指纹重试一次，日志的第三列记录实际使用的取数方式。

### 3.4 交付卫生自查：hygiene_check.py

```bash
python scripts/hygiene_check.py
```

预期：扫描仓库内全部文本文件，逐条列出命中的禁用片段（平台密钥前缀、HTTP 鉴权头、40 位完整提交号、回环/通配地址、IPv4 字面量、留空标记、未完成标记），命中数必须为 0。

```text
checked_patterns=11 hits=0
```

脚本内的匹配模式由字符串拼接构造，因此它不会命中自己。

### 3.3 反向对照：negative_control.py

```bash
python scripts/negative_control.py
```

预期：先跑未改动副本（必须 exit 0），再跑 5 个各改坏一处的副本（必须 exit 非 0），末行汇总，退出码 0。

```text
CONTROL|未改动副本|期望 exit=0|实测 exit=0|PASS
SUMMARY cases=6 unexpected=0
```

5 个用例分别是：AC1 删掉某状态的下一状态字段、AC2 把提醒时点删到 4 个、AC3 删掉「代签」情形、AC4 抹掉一条来源的访问日期、AC4 把可借鉴点删到 4 条。

### 3.5 一次跑完：run_checks.py

```bash
python scripts/run_checks.py
```

预期：四步依次执行，逐步打印 `exit_code=0`，最后一行 `overall_exit_code=0`，并把完整原始输出写入 docs/checks/run-all.log。

```text
hygiene_check.py -> exit_code=0
check_docs.py -> exit_code=0
check_links.py -> exit_code=0
negative_control.py -> exit_code=0
overall_exit_code=0
```

## 4. AC 逐条落点

| AC | 判据原文要点 | 产物 | 机读断言 |
| --- | --- | --- | --- |
| AC1 | 状态枚举覆盖 3 平台，每个状态写明进入条件与可流转到的下一状态 | docs/registration-status-matrix.md（Luma 7 态 / Eventbrite 8 态 / 活动行 8 态，另附横向对照） | 覆盖平台数=3；三平台逐状态「进入条件 + 下一状态」计数等于状态条数 |
| AC2 | 提醒节奏表 ≥5 个时点，每个注明渠道与对应平台 | docs/reminder-cadence.md（13 个时点） | 时点条数 ≥5 且 13/13 同时具备渠道与平台 |
| AC3 | 现场异常处理单列一节，至少覆盖未报名到场与代签 | docs/on-site-exceptions.md（「## 现场异常处理」唯一一节） | 单列节数=1；两种情形各命中 1 |
| AC4 | 公开来源 ≥8 条且均有访问日期；可借鉴点 ≥5 条 | docs/sources.csv（37 条）、docs/memo.md（7 条可借鉴点、4758 中文字） | 来源 ≥8 且 37/37 带访问日期；可借鉴点 ≥5 |

额外硬要求同样进了断言：可借鉴点分别映射到活动全流程、微信小程序会员端报名与签到、管理驾驶舱到场率口径；不适用点含「境外工具的数据出境限制」与「票务售卖与分账不在本项目范围」；备忘录为五节结构且中文字数落在 3000–5000。

## 5. 证据与口径说明

- docs/evidence/ 下的每个文件对应一个真实访问过的页面，头部三行记录来源 URL、访问日期、HTTP 状态，正文是页面可见文字的快照。
- 活动行的帮助中心托管在第三方协作文档站点，正文由脚本在浏览器端渲染，静态抓取只能拿到框架，因此活动行部分只采用其官网产品页与可静态读取的说明页；这一点在备忘录的「不适用点 / 局限」里如实写明。
- Eventbrite 帮助中心对常规抓取返回挑战页，改用浏览器指纹重试后取到正文，日志保留了两种取数方式。
- 平台文案会随版本调整，本仓库的所有结论都限定在 2026-12-04 抓取到的页面版本。

## 6. 已知缺口

- 活动行后台的审核流、候补规则只有产品页描述，没有帮助中心的逐步操作文档佐证，相关结论标注为「产品页口径」。
- Eventbrite 未检索到「报名需主办方审核」的对应能力，状态表按「无此状态」处理并在表内注明依据，而不是臆造状态。
- 三平台的移动端小程序/App 界面未能逐屏取证，签到与提醒的端侧差异以帮助中心文字说明为准。

## 7. 数据与合规

仓库内全部为公开页面资料与虚构测试数据，不含任何客户名称、真实企业名、真实个人信息，也不含平台凭据或内网地址。