# 客服 AI 辅助与转人工机制公开案例研究

面向会员空间平台的客服 AI 研究包：对 Intercom Fin、Zendesk AI agents、网易七鱼三款公开产品做机制比对，产出可直接引用的转人工对照表、AI 禁止事项清单、可借鉴点核对表与来源登记，并用一套可执行校验保证事实源与文档一致。

仓库只有 Python 标准库依赖，不联网、不调用任何厂商接口，审查者可以在任意装有 Python 3.11 及以上版本的机器上复跑。

## 交付物

| 文件 | 内容 | 生成方式 |
| --- | --- | --- |
| `docs/memo.md` | 研究备忘录，五段结构，正文汉字数在 3000 到 5000 之间 | 手写 |
| `docs/handoff-matrix.md` | 7 类触发条件 × 3 款产品的对照表，21 格均带来源编号 | `build` 生成 |
| `docs/prohibited-list.md` | 10 条 AI 禁止事项，含报价、金额计算、合同条款三条硬边界 | `build` 生成 |
| `docs/borrowings.md` | 8 条可借鉴点，逐条标注三项原则是否符合 | `build` 生成 |
| `docs/sources.csv` | 16 条公开来源，含链接与访问日期 | `build` 生成 |
| `docs/checks/` | 每条验收项的命令与真实输出 | 手动执行并保存 |

## 快速开始

要求 Python 3.11 或更高版本，无第三方依赖。

```bash
python --version
python -m handoff_research build      # 从 data/ 生成 docs/ 下的四份文件
python -m handoff_research check      # 全部验收自检，失败时退出码为 1
python -m handoff_research check --ac AC1   # 只跑某一条验收项
python -m unittest discover -s tests -t . -v
```

`build` 是幂等的：同样的数据一定渲染出同样的字节。`check` 除了校验数据，还会比对已提交的生成文件是否与数据同步，防止有人改数据不重新生成。

一次通过时的输出形如：

```text
[AC1] PASS 覆盖 3 款产品 :: Intercom Fin、Zendesk AI agents、网易七鱼
[AC1] PASS 触发条件不少于 5 类 :: 7 类：...
...
结果：PASS，检查项 34，失败 0
```

## 验收项与证据

| 验收项 | 要求 | 命令 | 关键文件 |
| --- | --- | --- | --- |
| AC1 | 3 款产品、至少 5 类触发条件、每格注明来源编号 | `python -m handoff_research check --ac AC1` | `docs/handoff-matrix.md`、`data/matrix.json` |
| AC2 | 至少 8 条禁止事项，含报价、金额计算、合同条款 | `python -m handoff_research check --ac AC2` | `docs/prohibited-list.md`、`data/prohibited.json` |
| AC3 | 可借鉴点逐条标注三项原则是否符合 | `python -m handoff_research check --ac AC3` | `docs/borrowings.md`、`data/borrowings.json` |
| AC4 | 对话示例虚构、公开来源不少于 8 条且均有访问日期 | `python -m handoff_research check --ac AC4` | `docs/sources.csv`、`data/dialogs.json` |
| 备忘录 | 3000 到 5000 字，五段结构，引用全部来源 | `python -m handoff_research check --ac MEMO` | `docs/memo.md` |
| 卫生检查 | 无 40 位 commit sha、本机绝对路径、裸 IP、待办标记 | `python -m handoff_research check --ac HYGIENE` | 全仓库文本文件 |

对应的真实输出保存在 `docs/checks/ac1-matrix.log`、`ac2-prohibited.log`、`ac3-borrowings.log`、`ac4-sources.log`、`memo.log`、`hygiene.log`、`tests.log` 与 `full-check.log`。

## 目录结构

```text
handoff_research/     校验与渲染代码
  model.py            数据结构、路径约定、汉字计数
  render.py           把 data/ 渲染为 Markdown 与 CSV
  validate.py         每条 AC 的断言与卫生检查
  cli.py              build / check / report 三个命令
data/                 事实源，唯一可信输入
  config.json         阈值与原则
  sources.json        16 条来源
  products.json       3 款产品
  matrix.json         7 类 × 3 款 = 21 格
  prohibited.json     10 条禁止事项
  borrowings.json     8 条可借鉴点
  dialogs.json        3 段虚构对话
docs/                 备忘录、生成物、验收日志
tests/                正向与负向测试
```

## 校验设计

校验分三层，任何一层失败都会让 `check` 以非零码退出：

1. 数据层：数量、枚举、来源外键、日期格式、标签覆盖。
2. 文档层：备忘录字数、五段标题、来源引用是否完整、生成物是否与数据同步。
3. 卫生层：扫描仓库文本，拦截 40 位 commit sha、Windows 绝对路径、裸 IPv4、回环地址与待办标记。

负向测试逐条篡改事实源，证明校验不是永远返回真：减一款产品、减一类触发条件、清空某格来源、把禁止事项减到 7 条、删掉合同条款、删掉一项原则、清空访问日期、把示例改成非虚构、截短备忘录、注入 40 位哈希、改数据不重新生成。以上 11 种篡改各自对应 `tests/test_negative.py` 里的一个用例。

## 数据与口径

- 16 条来源全部来自厂商官方帮助中心或开发文档，访问日期统一为 2026-12-14，抓取时全部返回 200。
- 对照表的状态分四档：支持、可配置、部分、未公开；未公开只表示公开文档没写，落地前需向厂商确认。
- 备忘录的“字”按中日韩统一表意文字计数，不含英文、链接与标点，口径写在 `handoff_research/model.py` 的 `cjk_count` 里。
- 三款产品的指标口径不同，跨产品数字不可直接比较，原因见备忘录 2.4 节。

## 复现边界与已知限制

- 本仓库是公开资料研究，不连接任何厂商环境，也不含真实客户数据；文中的对话、会员与坐席均为虚构。
- 公开文档会随版本变化，所有结论绑定 2026-12-14 的快照；引用时请同时标注访问日期。
- 七鱼的敏感话题清单、情绪识别与重复次数阈值没有公开，相关单元格标为“未公开”。
- 厂商案例以成功为主，缺少公开失败案例，本仓库不把厂商宣传数字当作效果承诺。

## 引用

引用本仓库结论时，请同时给出 `docs/sources.csv` 中的来源编号与访问日期。
