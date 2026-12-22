# 会员空间平台 · 甲乙方名称与统一社会信用代码抽取及校验

本仓库交付订单 S5-DOC-012（pid 1927）的后端模块：从合同或协议正文中抽取
party_a_name、party_a_uscc、party_b_name、party_b_uscc，并完成统一社会信用代码的
GB 32100-2015 校验位校验、OCR 混淆纠正、主体名称一致性检查与会员归属判定。

## 目录结构

- uscc_party/uscc.py：字符集、权重、校验位计算、生成、篡改与 OCR 纠正、置信度。
- uscc_party/extract.py：锚点定位、主体名称与代码抽取、party_name_mismatch 判定。
- uscc_party/member.py：解析 SELF_USCC_LIST 并输出 member_party。
- uscc_party/fixtures.py：30 条虚构主体名称与代码夹具的确定性生成。
- uscc_party/app.py：FastAPI 接口，暴露 /health 与 /extract。
- scripts/generate_fixtures.py：生成夹具与合同文本，产物写入 fixtures/。
- scripts/make_evidence.py：实测生成 docs/checks/ac-states.log 与 evidence.json。
- tests/：pytest 测试，逐条覆盖验收标准。
- fixtures/：30 条虚构主体夹具与配套合同文本（全部由脚本按算法生成）。
- docs/checks/：真实测试输出与机器可读验收证据。

## 环境要求

- Python 3.11+
- 依赖见 requirements.txt（FastAPI、Pydantic、pytest、httpx、uvicorn；本机已实测可用）

安装依赖：

    python -m pip install -r requirements.txt

## 运行测试

在仓库根目录执行：

    python -m pytest -v

预期输出：28 passed，退出码为 0。完整实测输出见 docs/checks/pytest-output.txt。

## 生成夹具与证据

    python scripts/generate_fixtures.py
    python scripts/make_evidence.py

generate_fixtures.py 以固定随机种子生成 30 条虚构主体名称与合法代码，并写出
fixtures/entities.json、fixtures/contracts.json 以及四份合同文本。
make_evidence.py 重新跑一遍抽取与判定逻辑，把实测结果写入
docs/checks/ac-states.log 与 docs/checks/evidence.json。

## 启动接口

在仓库根目录执行：

    python -m uvicorn uscc_party.app:app

接口：

- GET /health：健康检查，返回 {"status": "ok"}。
- POST /extract：请求体为 {"text": "合同正文", "self_uscc_list": "客户自身代码列表"}，
  返回 parties（甲乙方名称、代码、校验标记、normalization_log）与 member_party。

## 配置

客户自身主体的代码列表通过环境变量注入，逗号、分号或换行均可分隔：

    SELF_USCC_LIST=91350100MA01C7E2X1,91110000MA01C7E2X1

命中乙方代码时 member_party 为 a，命中甲方代码时为 b，均未命中为 null。
密钥与配置只从环境变量读取，不写入任何文件。

## 验收标准映射

| 验收标准 | 覆盖测试 | 证据文件 |
| --- | --- | --- |
| 1. 按算法生成的 20 个合法代码全部校验通过，改动任一位后全部校验失败 | tests/test_checksum.py | docs/checks/pytest-output.txt |
| 2. 含 O 混淆的代码被纠正并带 uscc_corrected 标记 | tests/test_ocr.py | docs/checks/pytest-output.txt |
| 3. 首部与签署页名称不一致的夹具输出 party_name_mismatch | tests/test_mismatch.py | fixtures/contract_mismatch.md |
| 4. SELF_USCC_LIST 命中乙方时 member_party 输出 a | tests/test_member.py | docs/checks/pytest-output.txt |

机器可读逐条证据见 docs/checks/ac-states.log。

## 对接点

本模块不依赖外部服务与其他工单接口，可直接独立运行。若上游文档自动化流程需要把
抽取结果写入会籍数据，只需读取 member_party 字段；代码与名称字段均已结构化输出。
uscc_party/app.py 的 /extract 即为该对接入口，可直接被工作台后端以 HTTP 方式调用。
