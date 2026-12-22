# SOP 知识库研究：三款工具对比与标准结构参考稿

本仓库是「知识库与 SOP 工具结构与权限模型研究」的交付物：把 Notion、飞书知识库、Confluence Cloud 的公开官方说明，落成一份可复现的 SOP 结构参考稿、一张 3 工具 × 5 维度的权限对比表、一节 AI 问答机制分析，以及一份带访问日期的来源登记。所有事实都来自官方页面（见 docs/sources.csv），所有示例数据均为虚构。

## 交付物

| 文件 | 内容 | 对应验收 |
|---|---|---|
| docs/memo.md | 研究备忘录：研究对象、做法、可借鉴点、不适用点、公开来源 | 备忘录 3000–5000 字 |
| docs/sop-standard-structure.md | SOP 标准结构参考稿：8 章，每章用途 + 虚构示例 | AC1 |
| docs/sop-example.md | 按 8 章写成的完整虚构示例 SOP | AC1 |
| docs/permission-model.md | 3 工具 × 5 维度权限对比（15 格 + 逐维度拆解） | AC2 |
| docs/permission-matrix.csv | 同一矩阵的机器可读版：15 行数据 + 表头，含判定、档位、机制、限制与来源 | AC2 |
| docs/ai-qa-mechanism.md | 各工具是否引用来源、是否遵守页面权限 | AC3 |
| docs/sources.md、docs/sources.csv | 24 条公开来源与访问日期 | AC4 |
| docs/borrowable-points.md | 7 条可借鉴点与 4 条不适用点 | AC4 |
| docs/checks/*.log | 自检日志：命令、逐项实测值与结论 | 复现证据 |

## 环境要求

- Python 3.11 或更高版本，仅用标准库，无需安装第三方依赖。
- git 仅用于取得仓库副本与版本管理。

## 常用命令

~~~bash
python -m sopkit render          # 从 data/ 渲染 docs/ 下的文档与 CSV
python -m sopkit render --check  # 只比对，不写文件；不一致时退出码为 1
python -m sopkit check           # 运行全部自检，并把日志写入 docs/checks/
python -m sopkit check --ac AC2  # 只跑某一组检查
python -m sopkit sources-probe   # 逐条探活来源，写 docs/checks/source-reachability.log
python -m sopkit stats           # 打印数据规模与备忘录字数
python -m unittest discover -s tests -t . -v
~~~

命令均在仓库根目录执行。Windows PowerShell 下建议先设置 PYTHONIOENCODING=utf-8，避免中文输出乱码。

## 复现步骤

~~~bash
git clone https://github.com/liaoyuqing/clawhunt-3290-kb-sop-research.git kbsop
cd kbsop
python -m sopkit render --check
python -m sopkit check
python -m unittest discover -s tests -t . -v
~~~

预期结果：

- render --check 输出「文档与数据一致：8 个文件」，退出码 0。
- check 输出「总计 86 项检查，通过 86 项，失败 0 项」，退出码 0。
- unittest 运行 36 个用例，全部通过，末行显示 OK。

## 目录结构

~~~text
data/                 研究数据，唯一事实源
  sources.json        24 条公开来源
  permission_matrix.json  3 工具 × 5 维度权限矩阵
  sop_sections.json   SOP 8 章结构、示例与系统字段映射
  ai_qa.json          AI 问答机制
  transfer.json       可借鉴点与不适用点
docs/                 生成文档、备忘录、检查日志
sopkit/               渲染器、校验器与命令行入口
tests/                单元测试
~~~

## 设计说明

1. 数据是唯一事实源。docs 下除 memo.md 外全部由 render 生成；测试逐字比对生成结果与已提交文件，文档不会悄悄过期。
2. 每条事实带来源编号。权限矩阵的每一格、问答机制的每条结论都标注 N、F、C 开头的编号，可在 sources.csv 中按 id 检索原页面。
3. 自检可复跑。check 的每一项都打印实测值与要求值，并把结果写入 docs/checks；同一套规则同时被单元测试断言，日志与测试不会各说各话。
4. 来源探活独立成命令。网络不可用不影响离线自检，探活结果单独记录在 docs/checks/source-reachability.log。
5. 没有第三方依赖。渲染、校验、探活全部使用标准库，clone 后即可运行。

## 虚构与隐私

- 文中机构、人员、日期、系统名称均为虚构，示例中的数字只用于说明写法，不代表行业基准。
- 仓库不包含客户名称、真实个人信息、本机绝对路径、内网地址或裸 IP。
- 来源登记只记录公开页面地址与访问日期，不包含任何账号、令牌或抓取内容全文。

## 研究边界

只覆盖三款产品官方公开文档所描述的能力，不包含价格细节、客户端交互与未公开接口。飞书帮助中心是单页应用，正文由浏览器渲染，其事实取自官方页面的可见文本与结构化摘要，已在来源表中标注机构与访问日期，便于复核。
