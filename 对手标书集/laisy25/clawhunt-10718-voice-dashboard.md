# 舆情监测台 · 参考题包（Visual Coding · 数据看板 · 专家）

这是一道「舆情监测」场景的数据看板题：给一份含原创、媒体、转发、评论与官方回应的合成舆情导出，要求在离线网页里回放 5 个监测时点，复算声量、情感、传播簇、疑似水军、删帖、官方回应与预警，并支持筛选联动、值班研判与安全 CSV 导出。难度来自口径与边界，而不是堆页面。

**交付仓库**：https://github.com/laisy25/clawhunt-10718-voice-dashboard （public；题面、合成数据、参考成品与测试为原创，授权见 `SOURCES.md` 与 `LICENSE`）。

## 包里有什么

| 位置 | 内容 | 给谁 |
|---|---|---|
| `brief.md` | 原始需求：两轮演进（初版 + 复盘会追加）的委托式题面 | 出题时发做题者 |
| `input/` | `voices.json` 合成素材、`generate.py` 固定生成器、`README.md` 数据字典与全部口径 | 出题时发做题者 |
| `reference/` | 参考成品：`index.html`、`style.css`、`data.js`、`engine.js`、`app.js`；离线直接打开 | 验收方 |
| `rubric.md` | 逐条可判定（是/否）的验收表：视觉 V1–V3、功能 F1–F6、定量 Q1–Q6、来源 S1 | 验收方 |
| `tests/test_voice.py` | 独立 Python 复算（oracle）+ pytest/Playwright 端到端检查（参考成品 59 项全过） | 验收方 |
| `evidence/` | `tests.txt` 原始输出、`oracle.txt` 独立复算输出、`identify.txt` 指纹、`cross-check.txt` 去重比对、`wide.png`（1440×960 整页）、`mobile.png`（390×844 整页） | 验收方 |
| `SOURCES.md`、`LICENSE` | 素材来源、制作方式、授权范围（含训练 / 评测 / 改写） | 验收方 |
| `identify.py` | 题面与输入数据指纹；可与同结构题包核对是否重复 | 验收方 |

## 启动参考成品

解压后直接用近期桌面版 Chromium 打开 `reference/index.html`，无构建、无网络请求。若浏览器对 `file://` 的本地存储有限制，可在包根执行：

```sh
python -m http.server 8043 --bind 127.0.0.1
```

浏览器访问 `http://127.0.0.1:8043/reference/`；关闭服务按 Ctrl+C。

## 参考成品怎么用

- 默认停在 **18:00**，默认选中当前热帖第 1 条（DY-05），明细列表滚到选中行。
- 顶部时点切换 09:00 / 10:00 / 12:00 / 15:00 / 18:00；被删除的帖子退出"现存"口径，保留在"删帖审计"；官方回应单独展示，不计入声量。
- 五张指标卡跟随筛选：现存声量（累计 / 已删）、负面声量（占比）、有效负面占比（剔除疑似水军）、独立信源（覆盖平台）、传播指数（较上一时点）。
- 筛选：平台、情感、议题、属地、处置、搜索（正文或作者）；"只看本簇"与热帖榜、传播簇、明细行均联动；清除筛选保留时点与研判标记；无结果时显示空态并禁用导出。
- 传播簇按引用关系归并跨平台转发 / 评论；簇首被删除仍保留归属，点簇首会选中簇内最早可见成员；传播链标出被删除的中间节点。
- 值班研判：待研判 / 跟进中 / 已处置 / 不实信息，本机保存、刷新保留、互不串帖；禁用本地存储时提示"存储受限 · 仅本页有效"；改回待研判即清除。
- 导出：当前筛选下的现存帖子，19 列、UTF-8 BOM、CRLF、全字段引号；正文里的引号 / 换行可往返；`=`、`+`、`-`、`@` 开头的字段加单引号防公式；无结果时按钮禁用。
- 全站键盘可操作：时点、筛选、热帖、传播簇、明细行、研判与清除；390×844 下点行后焦点进入详情，"返回队列"回到选中行。

## 自动检查

参考成品本身不需要 Python。可选验收环境：Python 3.14、pytest 9.2.0、Playwright 1.62.0（含 Chromium）。首次安装需要联网或离线缓存；运行测试本身用 `offline=True` 的浏览器上下文。以包根为工作目录：

```sh
python -m pip install pytest==9.2.0 playwright==1.62.0
python -m playwright install chromium
python -m pytest -q
```

`tests/test_voice.py` 内的复算函数只依赖标准库，从 `input/voices.json` 独立推导全部数值（不引用参考成品）；浏览器用例覆盖五个时点的 KPI / 走势 / 情感 / 分布 / 热帖 / 传播簇 / 预警 / 官方回应 / 删帖审计，以及筛选、空态、传播链、处置持久化、存储受限、CSV、时区（UTC 与 America/New_York）、320–1440 视口与键盘流程。参考输出见 `evidence/tests.txt`。

**离线验收说明**：成品本身零依赖，只要 Chromium 即可打开；只有跑自动检查才需要 Python 包与 Chromium。首次安装需要联网，或使用离线缓存：先在有网机器 `python -m pip download pytest==9.2.0 playwright==1.62.0 -d wheels/`，再在干净机器 `python -m pip install --no-index --find-links wheels pytest==9.2.0 playwright==1.62.0`；Chromium 可预先放在 `PLAYWRIGHT_BROWSERS_PATH` 指向的缓存目录（`python -m playwright install chromium` 也会写入该目录）。本机已装好后，全部浏览器用例在 `offline=True` 的上下文中运行，测试过程不访问网络。

**复算输出**：`python tests/dump_oracle.py > evidence/oracle.txt` 可由独立复算重建 5 个时点与筛选样例的数字，与 `rubric.md` 的 Q1–Q6 逐项对应；`tests/test_voice.py` 在浏览器中再对同一组数字逐项断言。

重建素材：`python input/generate.py` 会重写 `input/voices.json` 并同步 `reference/data.js`（固定随机性，无随机源）。重建截图：`python tests/capture_evidence.py`（需 Playwright + Chromium，离线上下文；手机截图前会把明细列表滚回顶部，避免长截图对内部滚动区的拼接假象）。

## 指纹核对

运行 `python identify.py` 输出原始题面、JSON 输入以及二者联合的 SHA-256（当前输出存于 `evidence/identify.txt`）。传入另一个同结构题包的解压根目录可核对原文和数据是否有完全相同的文件，发现匹配时退出码为 1；文字改写、换行变化和语义近似要另行比对。`identify.py` 只解析"`brief.md` + 一份输入 JSON"的题包结构；`clawhunt-8253`/`8254` 为 `task/workspace` 结构，不能直接传入。对这类跨结构题包，另提供文件级比对：

```sh
# 同结构题包：原文 / 数据 / 联合指纹
python identify.py ../另一个同结构题包
# 跨结构题包：逐文件 SHA-256，找出内容完全相同的文件
python tests/cross_check.py --out evidence/cross-check.txt ../clawhunt-8253 ../clawhunt-8254
```

当前结果：与 `clawhunt-8253`（239 文件）、`clawhunt-8254`（221 文件）逐字节相同的文件均为 0 个（`evidence/cross-check.txt`）；场景、数据、代码与文档均为独立内容。

`evidence/` 下两张 PNG 是默认 18:00 的桌面与手机整页参考，`tests.txt` 为测试原始输出。

### 复核和反馈

交付方在任何返工后重新运行整套测试、重建截图并更新包清单。复核时核对 `identify.py` 打印的 `brief`、`data`、`key` 三列，任一列相同均需复核。验收方已有同结构目录时，可在当前包根执行 `python identify.py ../另一个题包`；没有完全相同的源文件时输出"原始文件没有相同指纹"并返回 0。只能与验收方有权查看的原件比较，语义相似由验收方结合题面、关键机制与成品人工判断。请在本单返回重合位置和判定依据，避免暴露其他客户的内容。

## 来源与授权

见 `SOURCES.md` 与 `LICENSE`：全部内容为虚构合成与原创实现，AI 辅助制作；拟以 MIT 授权，正式交付后覆盖 AI 模型训练、评测与改写加工。预览与投标阶段不生效。
