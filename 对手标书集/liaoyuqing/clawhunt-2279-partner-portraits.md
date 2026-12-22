# clawhunt-2279-partner-portraits

会员空间平台「三类合作伙伴画像卡 + 合作边界说明」交付仓库（工单 #2279 / S1-BRAND-004，Stage i 蓝图与命名 · 品牌定位与主张）。

产物是一份可直接发给客户的中文文档（Word 与 PDF 双份），内容为投资机构、产业园区与政府服务窗口、专业服务商三类伙伴的画像卡，每张卡固定五个栏目，另附独立成章的合作边界说明。全部机构名称、金额、面积、比率均为虚构设定，文档中不出现任何真实机构名称。

- 仓库：<https://github.com/liaoyuqing/clawhunt-2279-partner-portraits>
- 交付物：`deliverables/partner-portraits-and-boundaries.docx`（11 页）、`deliverables/partner-portraits-and-boundaries.pdf`

## 交付物一览

| 文件 | 说明 |
| --- | --- |
| `deliverables/partner-portraits-and-boundaries.docx` | 正式交付 Word 文档，11 页，A4，封面 + 阅读指引 + 3 张画像卡 + 合作边界说明 + 2 个附录 |
| `deliverables/partner-portraits-and-boundaries.pdf` | 同内容 PDF，用于直接分发与版式固定 |
| `docs/partner-portraits.md` | 与 Word 同源的 Markdown 版本，便于评审时 diff |
| `content/partner-portraits.json` | 唯一文案源；Word 与 Markdown 都从这里生成 |
| `scripts/build_docx.py` | 生成 Word（含页眉页脚、表格样式、分页控制） |
| `scripts/export_markdown.py` | 生成 Markdown |
| `scripts/check_structure.py` | 结构自检：3 张卡 × 5 栏目 + 边界说明齐备 |
| `scripts/check_real_names.py` | AC3 自检：真实机构名黑名单零命中 |
| `scripts/verify_anonymous_access.py` | 匿名可读性实测：codeload 归档 + raw README 均需 200 |
| `scripts/render_preview.py` | 把 PDF 渲染成逐页 PNG，供版式目检 |
| `scripts/compare_remote.py` | 用解包后的远端归档与本地逐项比对内容 |
| `docs/checks/` | 上述自检、测试与匿名可读性实测的真实输出（证据） |

## 文档结构

1. 封面与虚构声明
2. 阅读指引 + 第 1 章 概述（角色定位、三类伙伴速览、使用与更新节奏）
3. 第 2 章 画像卡 A：澜图产业投资（投资机构）
4. 第 3 章 画像卡 B：岫谷智造产业园（产业园区 + 政府服务窗口）
5. 第 4 章 画像卡 C：专业服务商联合体（法律、财税、人力三家虚构机构 + 子类差异表）
6. 第 5 章 合作边界说明（六条通用原则、三方行为矩阵、冲突处理流程、违规分级、相邻工单对接点）
7. 附录 A 虚构声明与名词表；附录 B 验收标准逐条对照

每张画像卡的五个栏目固定为：与平台合作的动机、能提供给会员的价值、希望获得的回报、合作形式、可能的冲突与边界。栏目名由 `scripts/check_structure.py` 与 `tests/test_structure.py` 双重断言，改名即失败。

## 环境与依赖

- Python 3.11+（开发验证使用 3.11.9）
- `python-docx` 1.2.0（读写 docx）
- `pytest` 8.4.2（测试）
- 生成 PDF 需要 LibreOffice（`soffice`）或已装 Office 的转换器；本仓库提交了生成好的 PDF，**复现正文与自检不需要 PDF 转换器**

安装：

```powershell
python -m pip install "python-docx==1.2.0" "pytest==8.4.2"
```

不引入任何联网 SDK，脚本不访问网络，不读取任何密钥。

## 一行复现

```powershell
python scripts/build_docx.py; python scripts/export_markdown.py; python scripts/check_structure.py; python scripts/check_real_names.py; python -m pytest tests -q; python scripts/verify_anonymous_access.py
```

预期：前两条重建 docx 与 md；两条自检打印 `结论: PASS`；pytest 输出 `28 passed`；最后一条打印 `结论: PASS，codeload 与 raw 均匿名 200`（需要能访问外网，离线环境可跳过）。

（`build_docx.py` 会覆盖 `deliverables/*.docx`；PDF 需在 Word 生成后另行转换，见下节。）

## 生成 PDF

```powershell
soffice --headless --convert-to pdf --outdir deliverables deliverables/partner-portraits-and-boundaries.docx
```

若机器上没有 `soffice`，用 Office 打开 docx 另存为 PDF 亦可，正文内容不受影响。

## 测试

```powershell
python -m pytest tests -q
```

| 测试文件 | 覆盖内容 |
| --- | --- |
| `tests/test_structure.py` | 交付物存在且体积合理；3 张画像卡；每卡栏目顺序恰为 5 个且内容 >= 20 字；每卡边界栏含否定式约束；第 5 章六条原则表、8×4 行为矩阵、P/F 取值合法；全文无占位词；两条自检脚本退出码 0 |
| `tests/test_real_names.py` | 黑名单 >= 40 条；docx 正文/表格/页眉页脚零命中；5 个虚构机构名在位；虚构声明在位；无手机号与邮箱样式；README、Markdown 源、PDF 抽文同样零命中 |

黑名单夹具在 `tests/fixtures/real_name_blacklist.txt`（51 条，覆盖头部投资机构、银行券商、四大会计师事务所与头部律所、大型园区运营方、常见互联网品牌）。它是**检查夹具，不是交付内容**，也不进入 docx。

自检输出落在 `docs/checks/`：

- `docs/checks/structure-check.txt`（结构自检，AC1/AC2）
- `docs/checks/real-name-check.txt`（真实机构名扫描，AC3）
- `docs/checks/pytest.txt`（pytest -v 全量输出）
- `docs/checks/anonymous-access.txt`（codeload / raw 匿名 200 实测）
- `docs/checks/render-preview.txt`（逐页渲染日志）
- `docs/checks/render/`（全部 11 页的渲染图，用于版式目检）

## 目录结构

```
.
├── README.md
├── content/
│   └── partner-portraits.json        # 唯一文案源（3 张卡 + 边界 + 附录数据）
├── deliverables/
│   ├── partner-portraits-and-boundaries.docx
│   └── partner-portraits-and-boundaries.pdf
├── docs/
│   ├── partner-portraits.md          # 与 Word 同源的 Markdown
│   └── checks/                       # 自检与测试的真实输出
├── scripts/
│   ├── build_docx.py                 # JSON -> docx
│   ├── export_markdown.py            # JSON -> Markdown
│   ├── check_structure.py            # 结构自检（AC1 / AC2）
│   ├── check_real_names.py           # 真实机构名自检（AC3）
│   ├── verify_anonymous_access.py    # 匿名可读性实测（codeload + raw）
│   ├── render_preview.py             # PDF -> 逐页 PNG
│   └── compare_remote.py             # 本地与远端归档内容比对
└── tests/
    ├── fixtures/real_name_blacklist.txt
    ├── test_structure.py
    └── test_real_names.py
```

## 与相邻工单的 mock 对接点

本单是纯文档交付，不实现系统；但画像与边界要被后续工单消费，所以字段名在这里先固定，实现方用接口桩或 mock 顶上即可对接。

| 对接工单 | 消费什么 | 最小字段（mock 契约） |
| --- | --- | --- |
| 资源对接与商机流转 | 伙伴可承接的服务项、可服务区域、席位数 | `partner_code`、`service_code`、`region`、`seats` |
| 会员数据中台与 CRM | 会员对某类伙伴的可见性授权与撤回 | `org_id`、`partner_code`、`consent_scope`、`revoked_at` |
| 管理驾驶舱 / 招商业务员工作台 | 撮合次数、冲突登记标记、处置时长 | `match_id`、`conflict_flag`、`handled_hours` |

约定：

- `partner_code` 取值 `A` / `B` / `C`，与画像卡编号一一对应；细分服务用 `service_code`（如 `legal_contract_review`），不在本单枚举。
- `consent_scope` 是字符串数组，元素取 `basic` / `contact` / `financial`，未授权字段一律不下发。
- `conflict_flag` 为布尔；`handled_hours` 为整数小时，用于 5.3 流程的 24 小时与 7 日两个节点度量。
- 时间字段统一 UTC ISO 8601；金额若后续纳入，一律以「分」存整数（本单无金额字段）。

mock 示例（`content/mock/partner_match.json` 未随仓提供，字段形状如下）：

```json
{
  "match_id": "0f2b6c1e-8f3a-4c1d-9e7b-2a5d8c4f1b03",
  "partner_code": "C",
  "service_code": "legal_contract_review",
  "region": "本地",
  "seats": 2,
  "conflict_flag": false,
  "handled_hours": 6
}
```

## 验收标准对照

| 验收标准 | 满足位置 | 判据命令 | 预期 |
| --- | --- | --- | --- |
| AC1 三类伙伴各一张画像卡 | 第 2/3/4 章，各含一张 5 栏目表 | `python scripts/check_structure.py` | `五栏目画像表数量 == 3` PASS |
| AC2 每类都写明合作边界 | 每卡第 5 栏目 + 第 5 章六原则/矩阵/流程 | `python scripts/check_structure.py` | 三张卡边界栏均 PASS，矩阵 8×4 |
| AC3 不出现任何真实机构名称 | 全文（含页眉页脚、PDF、Markdown） | `python scripts/check_real_names.py` | `合计命中 == 0` PASS |

## 已知限制

- 文档面向评审与内部分发，未做无障碍（PDF/UA）与多语言版本。
- 页数会随字体可用性轻微浮动；仓库内 PDF 是固定版式，作为版式基准。
- 画像中的规模、金额、节奏均为虚构设定，落地前需替换为客户真实合作条件；替换只改 `content/partner-portraits.json` 后重跑两条生成命令。
- 未包含伙伴准入评分表与合作协议模板，二者属于相邻工单范围。

## 交付记录

- 仓库：<https://github.com/liaoyuqing/clawhunt-2279-partner-portraits>
- 默认分支：`main`
- 交付内容基线提交：`2494df9fc22dbaa47b363b25e49ef84a46e48aa7`（docx、pdf、脚本与 `docs/checks/` 证据均在该提交定稿；此后仅本 README 的文字有修订）
- 文件数：32（不含目录条目，当前 `main`）
- 当前 HEAD 与文件数可用 `git ls-remote` 或 GitHub 页面复核；基线提交与当前 HEAD 的产物字节一致，见下节远端一致性复核
- 匿名可读：codeload 归档与 raw README 均实测 200，见 `docs/checks/anonymous-access.txt`

## 远端一致性复核

```powershell
curl.exe -sS -o repo.tar.gz https://codeload.github.com/liaoyuqing/clawhunt-2279-partner-portraits/tar.gz/refs/heads/main
tar.exe -xzf repo.tar.gz -C .
python scripts/compare_remote.py ./clawhunt-2279-partner-portraits-main
```

预期 `结论: PASS，本地与远端交付内容一致`。docx 二进制含构建时间戳，因此比对的是正文与表格文本（6055 字符），不比对字节。