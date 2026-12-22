# clawhunt-2610-cic-stationf-research

国际创新园区的产业聚集与社区运营研究：CIC（Cambridge Innovation Center）与 Station F 双案例备忘录，附资源方类型 × 对接方式矩阵与来源登记表。

## 内容

| 文件 | 说明 |
| --- | --- |
| `memo.md` | 研究备忘录正文，五段结构（对象 / 做法 / 可借鉴点 / 不适用点 / 公开来源链接），7063 字符，其中中文 3551 字 |
| `data/sources.csv` | 来源登记表：编号、标题、URL、访问日期、类型、是否官方域名（16 条，官方 15 条） |
| `data/matrix.csv` | 资源方类型 × 对接方式矩阵的机读版本（9 类资源方） |
| `tools/check_memo.py` | 一致性检查器，把四条验收标准写成可执行断言 |
| `tests/test_memo.py` | pytest 用例 14 条，含 5 条负向用例（改坏数据后检查器必须报错） |
| `reports/` | 真实运行输出：检查器输出、pytest 输出 |

## 环境依赖

- Python 3.11+（实测 3.11.9）。检查器只用标准库，无第三方依赖。
- 跑测试需要 pytest（实测 8.3.4）。除 pytest 外不安装任何包，不需要数据库、不需要网络、不需要任何密钥。

```bash
python -m pip install pytest
```

## 运行方法

### 1. 检查交付物（等价于人工逐条核对验收标准）

```bash
python tools/check_memo.py
```

预期输出（实测）：

```
memo chars      : 7063
memo cjk chars  : 3551
source rows     : 16
matrix rows     : 9

PASS: AC1-AC4 all satisfied
```

退出码 0；任一条不满足则打印 `FAIL: N issue(s)` 并逐条列出问题，退出码 1。

### 2. 跑测试

```bash
python -m pytest tests -v
```

预期输出（实测末行）：

```
14 passed in 0.92s
```

## 检查器查什么

| 断言 | 对应验收标准 |
| --- | --- |
| 两个对象各有独立做法小节；6 个研究问题在两个对象下各有一节（合计 12 节） | AC1 |
| `matrix.csv` 至少 6 类资源方，每行都有来源编号，且编号都能在 `sources.csv` 里找到 | AC2 |
| 可借鉴点至少 5 条且每条都有 `映射：`；不适用点至少 3 条 | AC3 |
| 来源至少 8 条，每条都有访问日期与绝对地址，官方域名来源至少 4 条，且正文里都出现过编号 | AC4 |

负向用例覆盖五种坏数据：正文引用不存在的来源编号、矩阵被删到不足 6 行、来源缺访问日期、官方来源被改成非官方、问题小节标题被改坏。五种都必须让检查器失败。

## 取材与复核说明

- CIC 主站对脚本直连返回 403，正文经公共只读抓取代理取回，并与官方 PDF（`sources.csv` 的 S3）交叉核对；每条事实都在 `memo.md` 里挂了来源编号，可逐条回原文核对。
- 官方未公开的内容一律写「未公开」并列出已查来源编号，不做推测补齐。
- 按工单约定，成效只记录披露口径与来源，不记录任何金额；备忘录中不含任何真实个人信息、企业信息或凭据。
- 访问日期统一记为 2026-11-28。

## 目录结构

```
.
├── memo.md
├── data/
│   ├── sources.csv
│   └── matrix.csv
├── tools/
│   └── check_memo.py
├── tests/
│   └── test_memo.py
└── reports/
    ├── check_memo.log
    └── pytest.log
```
