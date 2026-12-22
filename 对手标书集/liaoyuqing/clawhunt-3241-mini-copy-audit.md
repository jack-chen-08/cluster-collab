# 合序会员空间 · 会员端小程序（文案走查被走查对象）

> **这是订单 pid=3241「会员空间平台 · 小程序界面文案走查」的被走查对象与完整交付工程。**
> 依赖的 S3-MINI（会员小程序 v1 工程）在交付时点未就绪，本单以**页面骨架 + 接口桩**代替被走查对象：
> 小程序本身可运行、可编译、可逐页截图，文案全部走词条，真实后台联调待补。**文案结论以词条为准**，与是否真机无关。

## 1. 这个仓库里有什么

| 目录 / 文件 | 内容 |
| --- | --- |
| `src/` | 微信原生 + TypeScript 小程序，15 个页面（10 主包 + 2 分包 5 页），全部虚构测试数据 |
| `docs/backend-vocabulary.md` | 20 个内部术语词表（模拟 S3/S2 后台模块名与看板名），走查的词源 |
| `inventory/pages.csv` | 页面清单：路径 / 页面名 / 分包 / 游客可见 / 是否已走查 |
| `inventory/keys.csv` | 223 条文案：词条键 / 原文 / 所在页 / 疑点标签 / 源文件 / 行号 / 是否按钮 |
| `inventory/issues.csv` | 问题清单的 CSV 版（与 xlsx 同源） |
| `review/小程序文案问题清单.xlsx` | Sheet1 问题清单 83 条 · Sheet2 内部术语排查 · Sheet3 覆盖统计 |
| `review/走查说明.md` / `.pdf` | 走查说明：范围、方法、口径、语气基线三组对照、已知限制 |
| `review/rehearsal-patch.json` | 替换预演的 8 条建议（词条键 + 新文案） |
| `shots/` | 30 张截图，文件名 `{分包}-{页面}-{游客/登录}.png` |
| `reports/ac1-coverage.md` | AC1 覆盖报告（页面枚举 + 覆盖率 + 缺图清单） |
| `reports/ac2-jargon.md` | AC2 内部术语报告（逐词命中 + 处理方式 + 需产品确认） |
| `reports/ac3-issues.md` | AC3 问题清单报告（分类/优先级分布 + 五字段完整率 + 替换预演） |
| `scripts/` | 全部可复现脚本（枚举 / 抽词条 / 扫术语 / 查规则 / 造 xlsx / 造 PDF / 造报告） |
| `logs/` | 脚本真实运行输出、tsc 校验结果、PDF 预览、结构化 JSON |

## 2. 依赖与版本（实测环境）

| 依赖 | 版本 | 用途 |
| --- | --- | --- |
| Node.js | v26.13.1 | 跑 `tsc` 编译小程序 TS |
| npm | 11.20.0 | 装 devDependency |
| TypeScript | 5.6.3 | `npx tsc -p tsconfig.json` |
| Python | 3.11.9 | 全部走查脚本 |
| openpyxl | 3.1.5 | 生成问题清单 xlsx |
| reportlab | 4.3.0 | 生成走查说明 PDF |
| pypdfium2 | 4.x | 渲染 PDF 预览图（可选，仅校验用） |
| 微信开发者工具 | skill 0.3.11 | 逐页开页面 + 截图（可选，`shots/` 已提交） |

字体：PDF 使用 `C:/Windows/Fonts/msyh.ttc`（微软雅黑），缺字体时 `build_pdf.py` 会直接报错退出而不是产出乱码 PDF。

## 3. 安装与运行

```bash
# 1) 装 TS 编译器（只需一次）
npm install

# 2) 类型检查（预期：无输出，退出码 0）
npx tsc -p tsconfig.json --noEmit
echo $LASTEXITCODE   # PowerShell：0

# 3) 编译出 .js（开发者工具要跑的是 .js；产物在 src/ 下同名位置）
npx tsc -p tsconfig.json

# 4) 词条真源 -> 运行时字典（改了 locales/*.json 之后必须重跑）
python scripts/build_locales.py
# 预期：written src/utils/locale-zh.ts / locale files: 16, keys: 140
```

Python 侧（无第三方依赖的脚本可直接跑，造 xlsx / PDF 的需 openpyxl + reportlab）：

```bash
python -c "import openpyxl, reportlab; print('ok')"   # 预期 ok
```

## 4. 复现全部走查产物（逐条命令 + 预期输出）

```bash
# ① 枚举页面 + 校验截图，产出 inventory/pages.csv
python scripts/enum_pages.py
# 预期：页面总数 = 15 / 分包数 = 2 / 覆盖率 = 100.0% / 缺图 = 0 张

# ② 抽词条，产出 inventory/keys.csv
python scripts/extract_keys.py
# 预期：词条总数 = 223（locale 140 + wxml 25 + ts 43 + json 15）/ 硬编码 = 83

# ③ 内部术语扫描（词源：docs/backend-vocabulary.md）
python scripts/scan_jargon.py
# 预期：内部词表条数 = 20 / 命中的内部词条数 = 16 / 词条级命中 = 38 处

# ④ 12 条规则统计
python scripts/check_copy.py
# 预期：带疑点标签 = 85 / 命中标签合计 = 94

# ⑤ 替换预演：8 条建议写回词条副本并重扫
python scripts/check_copy.py --rehearsal
# 预期：命中标签合计 94 -> 85（-9），末行「预演断言通过」

# ⑥ 生成 xlsx 三 Sheet + issues.csv
python scripts/build_issues.py
# 预期：问题条数 = 83 / 硬编码来源 17 / P1 71 / P2 12

# ⑦ 生成三份 AC 报告
python scripts/build_reports.py
# 预期：AC1 15/15/30、AC2 20/16/38、AC3 83/83/17

# ⑧ 走查说明 md -> PDF，并渲染预览确认可打开
python scripts/build_pdf.py && python scripts/render_pdf_preview.py
# 预期：写出 review/走查说明.pdf（约 349 KB）/ 共 5 页，全部渲染成功
```

把输出落盘（PowerShell）：

```powershell
python scripts/enum_pages.py 2>&1 | Out-File -Encoding utf8 logs/enum_pages.log
```

> 注意：PowerShell 5.1 的 `Tee-Object` 不支持 `-Encoding`，写日志用 `Out-File -Encoding utf8`；`$env:PYTHONIOENCODING` 设为 `utf-8` 避免中文乱码。

## 5. 截图复现（微信开发者工具）

前提：微信开发者工具已登录，`wechatide` CLI 在 PATH，项目已用 AppID `wxe31bc806057b0c24` 导入。

```bash
# 0) 每次使用客户端前登记，用完归还（skill 的台账要求）
node "<skill>/scripts/wx-client-check.mjs" begin runtime --task "3241 截图"

# 1) 导入项目 + 打开窗口
wechatide -c dsh project_import --project <repo 绝对路径>
wechatide -c ide open_project_window --project <repo 绝对路径>

# 2) 打开某个页面的游客态
wechatide -c compiler simulator_open_page --project <repo> --page pages/index/index --query "guest=1"

# 3) 等 3 秒再截图（不等会截到白屏）
wechatide -c runtime simulator_screenshot --project <repo> --path <repo>/shots/main-index-游客.png --optimize false

# 4) 归还
node "<skill>/scripts/wx-client-check.mjs" end runtime --result ok --note "30 张截图完成"
```

把 `--page` 换成 `inventory/pages.csv` 的页面路径、`--query` 在 `guest=1` / `guest=0` 之间切换，30 张图即可复现。
文件名规则：`{分包}-{页面目录名}-{游客 或 登录}.png`，主包的分包字段写 `main`。

## 6. 被走查小程序的结构

```
src/
├── app.json / app.ts / app.wxss / sitemap.json / pages.json
├── typings/wx.d.ts            自写最小 wx 声明，保证离线可 tsc
├── utils/i18n.ts              t(key, params) + {n} 插值
├── utils/locale-zh.ts         由 build_locales.py 从 locales/*.json 生成
├── locales/zh-CN/*.json       16 个文件 140 条词条（唯一真源）
├── api/{request,mock-data,index}.ts  接口桩，支持 ?scenario=empty|error
├── pages/                     10 个主包页面
│   ├── index directory match apply apply-detail
│   └── events messages profile settings about
└── subpkg/
    ├── service/pages/{consult,demand}
    └── me/pages/{company,subscribe,agreement}
```

两种入口状态：`?guest=1` 游客视角（登录卡 / 打码 / 按钮变「登录后查看」），`?guest=0` 会员视角；`?scenario=empty|error` 触发空态与错误态。

## 7. S3-MINI 对接点

| 对接项 | 本单桩位置 | 接真包时要做的 |
| --- | --- | --- |
| 页面清单 | `src/app.json` | 用真包 `app.json` 重跑 `enum_pages.py`，页面数变化时同步改 `GUEST_VISIBLE` |
| 词条体系 | `src/locales/zh-CN/*.json` + `utils/i18n.ts` | 若真包用别的 i18n 库，改 `extract_keys.py` 的第一类来源解析 |
| 接口 | `src/api/index.ts` | 换成真接口，`?scenario=` 参数保留用于回归空态/错误态 |
| 截图 | `shots/`（模拟器） | 用同一份 `pages.csv` 在真机补截图，文件名不变 |
| 内部词表 | `docs/backend-vocabulary.md` | 与产品复核词表，`scan_jargon.py` 自动吃新词 |

## 8. 已知限制

1. **被走查对象是桩**：S3-MINI 未就绪，页面骨架与文案由本单构造；真包可能有页面增减与文案差异，结论以词条键对齐。
2. **截图来自开发者工具模拟器**：429×926 逻辑分辨率，不是真机；不覆盖真机字体回退、暗黑模式、超长文案换行。
3. **动态文案覆盖有限**：接口返回的动态字段只覆盖了桩数据里的那几条，真实数据拼接文案需联调阶段补扫。
4. **不做视觉走查**：只走文案与信息架构，不评配色、间距、图标语义。
5. **内部词表是模拟后台用词**：`docs/backend-vocabulary.md` 按 S3/S2 后台模块名与看板名登记，上线后需与产品复核。
6. **全部数据虚构**：企业、人名、活动、消息均为构造，不含任何真实企业名称、个人信息或客户名称。

## 9. 结论速览

| 指标 | 数值 |
| --- | --- |
| 页面 / 分包 / 覆盖率 | 15 / 2 / 100.0% |
| 截图 | 30 张（每页游客 + 登录各 1） |
| 抽取文案条目 | 223（词条 140 + 硬编码 83） |
| 内部词表 / 命中 / 命中处 | 20 / 16 / 38 |
| 问题条数 / 五字段完整率 | 83 / 100.0% |
| 替换预演（8 条） | 命中标签 94 → 85（-9） |

详见 `reports/ac1-coverage.md`、`reports/ac2-jargon.md`、`reports/ac3-issues.md`、`review/走查说明.pdf`。
