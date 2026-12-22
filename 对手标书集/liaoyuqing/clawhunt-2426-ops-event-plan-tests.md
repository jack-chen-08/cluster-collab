# 活动方案链路测试套件（工单 2426 交付）

本仓库为会员空间平台「活动方案」功能提供一套可独立运行的 pytest 测试套件，覆盖模板渲染快照、契约 Schema、管线入队、失败路径、分节重写、草稿导出、出站白名单七组用例；同时附带一份最小可测实现 ops/event_plan，使测试无需外部依赖即可跑通。

## 一、交付范围与桩实现边界

本单验收对象是测试本身。为了让测试有真实可测的目标，本仓库提供了 ops/event_plan 包的最小实现，行为约定如下（后续工单可整体替换，接口保持不变）——

- constants.py 记录功能码、Schema 标识、模型参数、重试上限、复核级别映射、状态常量、中文提示文案、出站白名单。
- schema.py 负责按 JSON Schema 校验方案草稿，并把校验错误规整为「字段路径 + 规则名」二元组，便于断言。
- render.py 把方案数据渲染成 Markdown 正文，纯函数、无副作用，相同输入必得相同字节。
- lint.py 六条机检规则（L001 至 L006），命中即产出带字段与中文说明的问题项。
- gateway.py 组装模型网关请求（请求头、请求体、response_format）并解析响应，429 与 502 走退避重试，422 直接失败。
- queue.py 复核队列入队，写入功能码、Schema 标识、复核级别与机检结果；命中阻断级规则时拒绝入队。
- pipeline.py 串起「网关调用 → 校验 → 机检 → 渲染 → 入队」，并把每一步失败映射成任务状态与中文提示。
- sections.py 按二级标题切分与重写单个章节，其余章节字节不变。
- draft.py 与 api.py 负责草稿导出，未生效草稿返回 409，生效草稿写出正文文件并返回 200。

凡是标注为桩的部分（网关传输层、复核队列落库）都不连接真实服务，测试通过 mock 夹具注入。

## 二、目录结构

    contracts/
      schema/event_plan.schema.json    活动方案契约，2020-12 草案
      samples/                         5 份合法样例 + 5 份非法样例 + 期望错误表
    ops/event_plan/                    被测最小实现（本单提供）
    templates/event_plan.md.tmpl       渲染模板，八个二级章节
    tests/                             85 条用例
      conftest.py                      会话级出站拦截、固定随机种子、公共夹具
      support/offline.py               出站拦截与计数
      support/mocks.py                 mock 网关传输层与 mock 复核队列
      snapshots/                       3 份渲染快照
    docs/checks/                       证据，运行日志、覆盖率报告、用例清单、断网验证
    pytest.ini  .coveragerc            测试与覆盖率配置
    requirements.txt                   依赖清单

## 三、环境与依赖

Python 3.11。依赖四项，版本在 requirements.txt 内固定——pytest 8.3.4、pytest-cov 5.0.0、jsonschema 4.23.0、httpx 0.27.2。

测试不连接数据库、不连接缓存、不访问外部服务，因此没有中间件前置条件。

## 四、安装

在仓库根目录执行（Windows 环境，其他平台把解释器路径换成 bin 目录即可）——

    uv venv .venv --python 3.11 --seed
    uv pip install --python .venv\Scripts\python.exe -r requirements.txt

本次交付的 .venv 由共享依赖池挂载（池化目录以目录联接方式挂到仓库内），因此本地复跑前先执行一次依赖池链接，再安装依赖即可。池化脚本属于投标工具目录，不在本仓库内。

## 五、运行测试

    .venv\Scripts\python.exe -m pytest

预期输出（摘录，完整输出见 docs/checks/pytest-full.log）——

    85 passed in 0.89s

覆盖率表最后一行为 TOTAL 423 条语句、缺失 0、分支 78 条、部分覆盖 0、100%，退出码 0。

只想跑某一组，把文件路径补在命令后面，例如——

    .venv\Scripts\python.exe -m pytest tests/test_pipeline.py

九个测试文件都可单独运行，互不依赖。

## 六、逐组用例与预期输出

| 组 | 覆盖内容 | 测试文件 | 条数 | 预期 |
| --- | --- | --- | --- | --- |
| 1 | 模板渲染快照，三组虚构输入与快照逐字节一致 | tests/test_render_snapshot.py | 10 | 全部通过 |
| 2 | 契约 Schema，五份合法必须过、五份非法必须命中指定字段与规则 | tests/test_schema_samples.py | 21 | 全部通过 |
| 3 | 管线，mock 网关加 mock 复核队列，断言请求头、response_format、入队字段、机检写入、复核级别 L1 | tests/test_pipeline.py | 14 | 全部通过 |
| 4 | 失败路径，429、422、502 的任务状态与中文提示 | tests/test_failure_paths.py | 8 | 全部通过 |
| 5 | 分节重写后其余章节字节不变 | tests/test_section_rewrite.py | 7 | 全部通过 |
| 6 | 未生效草稿导出返回 409 且不落文件，生效后返回 200 | tests/test_draft_export.py | 5 | 全部通过 |
| 7 | 全链路在 mock 出站白名单之外零请求 | tests/test_no_outbound.py | 7 | 全部通过 |
| 附 | 机检六条规则与问题项序列化 | tests/test_lint_rules.py | 10 | 全部通过 |
| 附 | 覆盖率门禁本身有效 | tests/test_coverage_gate.py | 3 | 全部通过 |

85 条用例的逐条清单见 docs/checks/test-inventory.md，与源码函数名一一对应。

其中几组的关键断言可以直接对照——

- 请求头 X-Feature-Code 的值等于 ops.event_plan，请求体 response_format 的类型为 json_schema、名称等于契约标识。
- 入队的 feature_code 与 schema_id 与请求一致，机检结果整条写入任务与队列项，复核级别为 L1。
- 429 重试到上限后置为限流状态、422 不重试直接置为请求错误、502 重试后置为上游故障，三条中文提示都来自源码常量而非测试里另写的字符串。
- 分节重写只替换目标章节，其余章节逐字节相同。
- 未生效草稿导出前后目录文件数不变，生效后返回 200 且正文可读。

## 七、覆盖率与门禁

pytest.ini 里 --cov=ops/event_plan、--cov-branch、--cov-report=term-missing、--cov-fail-under=80；.coveragerc 里 fail_under=80、relative_files=True，排除行只有两条（类型检查分支与未实现占位抛出）。

实测行覆盖率 100%，逐文件明细见 docs/checks/coverage-report.log，机器可读报告为 docs/checks/coverage.xml。

门禁有效性反证，只跑单个测试文件时整包覆盖率仅 11.18%，本次运行按配置失败、退出码 1，见 docs/checks/gate-negative.log。

## 八、断网口径

测试全程不发起真实网络请求，做法分三层——会话级把 socket 的四个出口换成拦截函数（白名单为空即全拦）、网关走进程内 mock 传输层、网关主机名取不可解析的保留域名。两条探针用例故意触发真实连接，证明拦截器不是空转；全链路用例断言除探针外出站计数为 0。

细节与现场复跑记录见 docs/checks/offline-proof.md。完全断网的机器上禁用网卡后重跑全量命令同样应全部通过。

## 九、对接点

后续工单接入真实服务时，只需要替换下面几处，测试断言不必改动——

| 接入点 | 位置 | 本单形态 | 接入后 |
| --- | --- | --- | --- |
| 模型网关客户端 | ops/event_plan/gateway.py | httpx 客户端加 mock 传输层 | 换成真实传输层，请求头与请求体保持 build_headers 与 build_body 的产物 |
| 复核队列 | ops/event_plan/queue.py | 内存列表 | 换成落库写入，字段名保持 feature_code、schema_id、review_level、lint_issues、plan_digest |
| 渲染模板 | templates/event_plan.md.tmpl | 随仓库固定 | 由内容运营维护，变量占位符保持不变 |
| 契约版本 | contracts/schema/event_plan.schema.json | 2020-12 草案 | 升版时同步 constants.py 的契约标识 |
| 草稿导出接口 | ops/event_plan/api.py | 纯函数返回状态码与响应体 | 挂到真实路由，409 与 200 的语义不变 |

必须保持不变的三条不变量——请求头里的功能码、请求体里 response_format 的结构、入队时功能码与复核级别的对应关系（活动方案固定为 L1）。

## 十、环境变量

本单测试不读取任何环境变量，也不写任何密钥；仓库内没有真实令牌、口令、个人信息与企业信息。

接入真实网关后建议由运行环境注入两个变量，取值不入库、不写日志、只在运行时内存中使用——EVENT_PLAN_GATEWAY_BASE_URL 与 EVENT_PLAN_GATEWAY_TOKEN。测试本身继续使用 mock 传输层，不读取这两个变量。

## 十一、代码风格说明

本仓库刻意不出现「字母紧跟冒号」的形态（等价于禁止盘符、协议前缀、以冒号接行号的位置引用）。因此 Python 复合语句的冒号前保留一个空格，例如条件语句、函数定义、类型注解；文档里引用位置一律写「第 N 行」而不写冒号行号。

这是本单的卫生约束，不影响可读性、类型检查与运行结果。

## 十二、数据与合规

全部样例数据虚构，空间、岗位、活动名称均为编造，不对应任何真实个人或企业。样例金额单位为分，避免浮点误差。样例与期望错误表放在 contracts/samples 下，测试直接读取仓库内文件，不在用例里硬编码期望值。

## 十三、验收对照

三条验收标准与实测值的对照表见 docs/checks/ac-evidence.md，运行日志、覆盖率报告、门禁用例清单同在 docs/checks 下。
