# 会员空间平台 · 品牌个性与语气关键词（S1-BRAND-011）

本仓库交付《会员空间平台 · 品牌个性与语气关键词》规范 v1：四个品牌个性关键词（可靠、敏锐、温度、克制）、五类场景语气表与通用写作规则，并附带可复现的校验、渲染与回归测试。规范以 YAML 为单一事实源，DOCX / Markdown / JSON 由同一份数据渲染，验收条款由校验器自动判定。

## 目录结构

```
brand/personality.yaml        规范内容（唯一事实源，所有内容与验收规则的依据）
src/brand_doc/model.py        规范模型：加载、校验、验收条款判定、统计、例句提取
src/brand_doc/render_docx.py  DOCX 渲染（封面、目录、正文、横向场景表、页眉页脚、表格样式）
src/brand_doc/render_md.py    Markdown 渲染
src/brand_doc/docx_text.py    DOCX 文本与结构提取（供成品复核）
src/brand_doc/check.py        校验 CLI
src/brand_doc/copy.py         章节引导文案
scripts/build.py              构建入口：校验 + 渲染 DOCX / Markdown / JSON，可选转 PDF
scripts/verify_docx.py        成品复核：回读 DOCX / PDF，逐条核对验收项落点
scripts/check.py              校验 CLI 的免 PYTHONPATH 包装
scripts/render_report.py      PDF 分页与版面越界检查
tests/                       验收条款与负向对照测试
docs/brand-personality.md     渲染产物：Markdown 版规范
docs/checks/ac-states.log     验收条款逐条取证记录
deliverables/                 渲染产物：DOCX / JSON / PDF
evidence/                     校验、构建、复核、测试的真实运行日志
```

## 依赖与运行环境

- Python 3.11+（实测 3.11）
- 运行依赖：python-docx、PyYAML、pytest、pypdf、PyMuPDF（见 requirements.txt）
- 可选：LibreOffice，用于把 DOCX 转成 PDF 供版面复核

安装：

```bash
pip install -r requirements.txt
```

配置与密钥：本项目不引入任何配置项与密钥，运行时不读取环境变量、不落盘任何凭据；后续若接入外部平台，配置与密钥只允许从环境变量读取，禁止写入代码或仓库。

## 构建与校验命令

```bash
# 构建 DOCX / Markdown / JSON，并转 PDF（--pdf 需要本机有 LibreOffice）
python scripts/build.py --pdf

# 校验验收条款（AC1 关键词 / AC2 场景 / AC3 虚构）
python scripts/check.py --ac AC1
python scripts/check.py --ac AC2
python scripts/check.py --ac AC3
python scripts/check.py --json evidence/check-all.json

# 成品复核：回读 DOCX，自动发现同名 PDF 并核对版面
python scripts/verify_docx.py deliverables/brand-personality-v1.docx

# 版面检查：分页字符量与越界文本块
python scripts/render_report.py deliverables/brand-personality-v1.pdf

# 回归测试（含负向对照：破坏规范必须让验收判定变红）
python -m pytest
```

## 验收条款与实现落点

| 条款 | 要求 | 实现位置 |
| --- | --- | --- |
| AC1 | 4 个关键词各有「是 / 不是」与正反例句 | brand/personality.yaml 的 keywords；src/brand_doc/model.py 的 check() |
| AC2 | 场景语气表覆盖 5 种场景 | brand/personality.yaml 的 tone.scenarios；render_docx.py 的横向场景表 |
| AC3 | 例句全部为虚构场景 | brand/personality.yaml 的例句与 meta.fictional_notice；model.py 的 REAL_BRANDS / PII_PATTERNS 扫描 |

## 对接点与桩说明

本单为内容规范交付，不依赖其他工单，运行时不访问外部服务。为符合平台统一技术约定，预留以下对接点，当前均由本地桩实现，未产生任何对外调用：

- 内容来源：`src/brand_doc/model.py` 的 `load_spec()` 从 `brand/personality.yaml` 读取规范。若后续由平台会员空间下发规范，替换该函数读取外部接口即可，其余逻辑不变（当前以本地文件作为接口桩）。
- 审核与发布：`scripts/build.py` 产出 DOCX / Markdown / JSON。若需接入平台内容审核或发布流程，把产物提交环节替换为平台接口调用即可，构建与校验链路不变。
- 组织与站点上下文：统一技术约定要求业务数据携带 `org_id` / `site_id`。当前规范内容不落库，暂未使用；后续若把规范入库，按约定补齐 `id`(UUID)、`org_id`、`site_id`、`created_at`、`created_by`、`updated_at`、`deleted_at` 软删除字段。

## 数据说明

全部内容为虚构：品牌主体（星野智造、澜川仓配、栖梧科技、柏舟仪器、青禾材料）与全部例句场景均为自造示例，不对应任何真实企业、真实人物或真实个人信息。校验器对真实品牌名与手机号、身份证、邮箱、URL、IP、长数字等个人信息模式做全量扫描，命中数为 0。
