# 前台接待岗速查卡（Pad 三大操作 · 常见异常处理口径）

订单 #3127 ·【S4-TRAIN-002】会员空间平台 · 分岗培训材料。

一张 A4 双面速查卡，供前台接待岗贴在前台或放进 Pad 保护套：

- **正面**：Pad 首页 4 个入口（访客登记、预约核验、活动签到、今日访客）中选 3 个高频操作，每个操作不超过 5 步。
- **背面**：8 个常见异常场景，每条写「先说什么 / 再做什么 / 转给谁」三项；3 条前台红线与虚构内容说明之后，**整张卡片的最底部（背面页尾）单列 4 类升级岗位**，正面不重复列这份名单。

正文最小字号 10pt（验收要求不小于 9pt），黑白打印可读。

## 目录结构

    repo/
    ├─ source/
    │   └─ front-desk-quickcard.docx        # 可编辑 Word 源文件（生成脚本产物）
    ├─ artifact/
    │   └─ front-desk-quickcard-A4.pdf     # A4 双面 PDF 打印稿
    ├─ scripts/
    │   ├─ generate.py                      # 生成 docx 源文件（可复现）
    │   ├─ verify.py                        # 自检脚本：四条验收标准逐条断言
    │   ├─ scan.py                          # 内容扫描：未完成标记与密钥/地址特征
    │   ├─ check_frontcard.py               # 交付核对器：按模式逐条跑四条验收标准
    │   ├─ layout_log.py                    # 从 PDF 写 docs/checks/layout.log（每行文本的坐标）
    │   └─ render_pages.py                  # 两页 PDF 渲染成 docs/checks/page1.png / page2.png
    ├─ docs/
    │   └─ checks/
    │       ├─ ac-states.log                # 逐条 AC 的期望值 / 实测值 / 证据文件
    │       ├─ verify-run.log               # verify.py 实跑输出
    │       ├─ scan.log                     # scan.py 实跑输出
    │       ├─ check-frontcard-run.log      # check_frontcard.py 五种模式实跑输出
    │       ├─ layout.log                   # PDF 页面尺寸与内容边界实测
    │       ├─ repo-anon.log                # 不带认证头的匿名 GET 实测（仓库公开可读）
    │       └─ page1.png / page2.png        # 两页渲染图（人工目视核对用）
    └─ README.md

## 运行环境

- Python 3.11+
- python-docx（生成与读取 docx）
- pdfplumber（读取 PDF 页数与字符字号，用于交叉校验）

    pip install python-docx pdfplumber

导出 PDF 使用 LibreOffice 无头模式转换（本机 soffice 位于 C:\Program Files\LibreOffice\program\soffice.exe）：

    soffice --headless --norestore --convert-to pdf --outdir artifact source/front-desk-quickcard.docx

转换产物名为 front-desk-quickcard.pdf，重命名为 front-desk-quickcard-A4.pdf 即打印稿。

## 生成命令

    python scripts/generate.py

产出 source/front-desk-quickcard.docx。脚本内 FRONT / BACK 两个字典分别控制正面与背面的标题、小节、正文字号与行距。

## 验证命令

    python scripts/verify.py      # 全部断言通过打印 VERIFY_OK 并 exit 0
    python scripts/scan.py        # 无未完成标记与密钥特征打印 SCAN_OK 并 exit 0
    python scripts/check_frontcard.py            # 四条验收标准全跑，打印 CHECK_OK 并 exit 0
    python scripts/check_frontcard.py --font     # 只跑第 1 条：页数与正文字号
    python scripts/check_frontcard.py --ops      # 只跑第 2 条：三个操作的步数
    python scripts/check_frontcard.py --exceptions  # 只跑第 3 条：八个场景的三项
    python scripts/check_frontcard.py --privacy  # 只跑第 4 条：电话与人名

verify.py 的断言项：

| 断言 | 期望 |
| --- | --- |
| 源文件页数（按分页符切分） | == 2 |
| docx 全部非空 run 的最小字号 | >= 9pt |
| 小于 9pt 的 run 个数 | == 0 |
| PDF 页数 | == 2 |
| PDF 最小字符字号 | >= 9pt |
| 正面操作个数（以「操作 N 名称（x 步）」开头） | == 3 |
| 单个操作最大步数 | <= 5 |
| 超过 5 步的操作数 | == 0 |
| 标题声明步数与实际步数不一致的操作数 | == 0 |
| Pad 首页 4 个入口在正面各出现次数 | >= 1 |
| 背面异常场景数 | == 8 |
| 场景编号序列 | == EX-01..EX-08 |
| 缺「先说什么」的场景数 | == 0 |
| 缺「再做什么」的场景数 | == 0 |
| 缺「转给谁」的场景数 | == 0 |
| 升级对象不是四类岗位之一的场景数 | == 0 |
| 升级岗位列表 | 会员经理 / 招商顾问 / 运营主管 / 物业与安保 |
| 背面最后一个非空段落是否为升级岗位行（卡片最底部） | True |
| 正面出现升级岗位清单的行数（正面不得重复列） | == 0 |
| 卡片内电话号码命中数 | == 0 |
| 卡片内人名命中数 | == 0 |

check_frontcard.py 输出这些字面量，便于逐项核对：`pages`、`min_body_pt`、`min_body_pt_measured`、`font_below_9pt`、`pdf_pages`、`pdf_min_pt`、`ops`、`max_steps`、`over_5_steps`、`exceptions`、`missing_say`、`missing_act`、`missing_escalate`、`escalation_roles`、`escalation_block_is_last_on_back`、`front_page_escalation_lines`、`phone_hits`、`person_name_hits`。其中 `min_body_pt` 为验收下限本身，紧随其后的 `min_body_pt_measured` 才是从源文件量出来的值，两者分开打印，避免把要求当成实测结果。

scan.py 只扫文本类文件（.md/.py/.txt/.json/.yml/.yaml/.cfg/.ini），不扫 docs/checks 下的运行日志：日志是本扫描器自己的输出，一旦某次运行记下命中行，后续运行就会自我命中、失去幂等性。日志正文改由 verify.py 与 check_frontcard.py 的内容断言覆盖。

版面取证可重跑：`python scripts/layout_log.py` 写 `docs/checks/layout.log`（每行文本的 `[x0,top -> x1,bottom]` 与逐页 `content_bottom`），`python scripts/render_pages.py` 重渲染两页 PNG。layout.log 里背面最后一行是升级岗位行（top=776），其下没有其他内容。

## 校验方法

- **页数**：docx 侧按分页符切段计页；PDF 侧用 pdfplumber 打开后取页数，两边互证。
- **字号**：先遍历 docx 每个 run 的 font.size 取最小值；再用 pdfplumber 读 PDF 每个字符的 size 取最小值，两者都 >= 9pt 才通过。
- **步数**：正面「操作 N 名称（x 步）」标题声明步数，标题下的 ①②③④⑤ 行作为实际步数，两者必须一致。
- **三项完整性**：背面每个 EX-NN 场景标题下依次解析「先说什么：」「再做什么：」「转给谁：」三行，缺一即判不合格。
- **电话与人名**：正则覆盖手机号、长数字串、分组号码、座机格式、400/800 号；人名覆盖姓氏加称谓组合、称谓敬语、已填的姓名与联系人标签、拉丁全名与常见示例人名。

## 内容约束

- 全部为虚构示例，仅用于平台内部培训；不出现客户名称、真实企业名、真实会员姓名、真实电话与真实域名。
- 卡片上只写岗位，不写人名与电话；升级对象固定为会员经理、招商顾问、运营主管、物业与安保四类。
- Pad 界面名称（访客登记、预约核验、活动签到、今日访客）为演示环境名称；核验码一律按 6 位数字写。
