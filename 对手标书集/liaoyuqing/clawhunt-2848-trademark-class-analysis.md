# 会员空间平台 · 商标注册类别分析（第 9、35、41、42 类）

> 项目代号 S1-BRAND-015 ｜ 阶段 Stage i 蓝图与命名 · 模块 品牌：定位与主张
> 交付物：商标类别分析表（Markdown 源 + PDF 成品）与分批注册优先级建议

本仓库是一份"商标类别分析"文档类交付：为一家商务会员空间平台（由场地运营方升级为产业资源连接平台）整理第 9、35、41、42 类的注册建议。每类给出不少于 5 个具体商品/服务项目，逐项标注**尼斯群组号**、**对应业务场景**与**优先级**，并给出第一批/第二批/观察三档分批注册建议。

## 1. 仓库结构

```
.
├── analysis.md                  # 商标类别分析表（Markdown 源，正文主体）
├── analysis.pdf                 # 由 analysis.md 导出的成品（4 页）
├── README.md                    # 本文件：运行与测试方法
├── tools/
│   ├── build_pdf.py             # 用 reportlab 把 analysis.md 渲染成 analysis.pdf
│   ├── check_mark.py            # 把 3 条 AC + 群组结构检查机检化，末行 RESULT: PASS/FAIL
│   └── negative_check.py        # 反向对照：故意改坏 -> 必须变红 -> 还原 -> 全绿
└── docs/checks/                 # 真实运行日志（构建/机检/反向对照）
```

## 2. 环境与依赖

- Python 3.11+（实测 3.11.9）
- 生成 PDF 需要 `reportlab`（实测 4.3.0）与一个中文字体；脚本默认读取 Windows 自带 `C:\Windows\Fonts\msyh.ttc`（微软雅黑），缺失时依次回退 simsun/simhei。
- 机检与反向对照只依赖 Python 标准库，无第三方依赖。

```bash
python -m pip install "reportlab>=4.0"
```

## 3. 安装与运行

```bash
# 1) 生成 PDF（读取 analysis.md，输出 analysis.pdf）
python tools/build_pdf.py
# 预期输出（示例快照，实测见 docs/checks/build-pdf.log）:
#   PDF: .../analysis.pdf
#   PAGES: 4
#   BYTES: 226726
#   BUILD: OK

# 2) 机检三条验收标准 + 群组结构
python tools/check_mark.py analysis.md
# 预期末行: RESULT: PASS

# 3) 反向对照（证明检查不是空跑）
python tools/negative_check.py
# 预期末行: RESULT: PASS
```

## 4. 验收标准与机器化检查

| AC | 内容 | check_mark.py 断言 | 结果行 |
| --- | --- | --- | --- |
| AC1 | 4 个类别都列出群组与项目，每类不少于 5 项 | 逐类统计表格行数，全部 >= 5 | `all_ge_5=true` |
| AC2 | 每个项目写明业务场景 | 统计"业务场景"列非空的行数 == 总行数 | `with_scenario=22` |
| AC3 | 给出分批注册优先级建议 | 解析"优先级建议"节，要求 3 批且每批含类别号与项目编号，并含"观察"批 | `batches=3` |
| 结构 | 群组号必须与所属类别一致且在合法范围 | 09xx / 35xx / 41xx / 42xx 四位范围校验 | `structure_ok=true` |

`check_mark.py` 末行固定输出 `RESULT: PASS` 或 `RESULT: FAIL`，可直接用于流水线判定。

## 5. 数据与合规

- 全文只使用虚构的业务场景描述，不含任何真实企业名、个人信息或客户名称。
- 不含密钥、令牌或任何平台凭据；仓库为公开可匿名读取。

## 6. 说明与边界

- 本分析只做类别与群组建议，**不含**商标名称近似检索、显著性判断与在先权利排查；正式申报前须另行检索。
- 群组号依据现行《类似商品和服务区分表》（基于尼斯分类），该表按年修订，申报前请核对最新条目编号。
- 平台即服务（PaaS）的标准群组为 4220（项目号 420249）；4216 为"外观设计服务"，与本平台无关（见正文说明，避免常见误填）。
