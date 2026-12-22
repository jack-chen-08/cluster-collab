# 会员空间平台 · 语气指南第一章

【S4-BRAND-002】语气指南第一章：品牌个性关键词与语气光谱。为会员空间平台（虚拟项目）确立统一的品牌语气，覆盖品牌个性、语气光谱、写作原则与改写示范四部分内容。

## 交付内容

| 路径 | 说明 |
| --- | --- |
| `docs/tone-guide-ch1.md` | 语气指南第一章正文（Markdown，单一事实源） |
| `docs/tone-guide-ch1.docx` | 由 Markdown 生成的 Word 版本（5 张表，79 段） |
| `assets/tone-spectrum.svg` | 语气光谱图源文件（矢量，文本可检索） |
| `assets/tone-spectrum.png` | 语气光谱图位图（180 dpi） |
| `assets/spectrum_data.json` | 三条轴 × 六个场景的数值数据 |
| `tools/build_assets.py` | 从 Markdown 生成光谱图与 Word 的脚本 |
| `tools/validate.py` | 验收标准校验器（AC1–AC4 + 产物检查） |
| `tests/test_tone_guide.py` | 25 个 pytest 用例：10 组带标注的虚构名正向、6 组真实企业形式反向、4 个结构反向 |
| `tests/test_sync.py` | 同源断言：重新生成 Word/图片并与交付文件逐字节比对 |
| `tools/selftest.py` | 自检脚本：重建产物并按 sha256 逐字节比对 |
| `validation/forbidden_terms.txt` | 负向对照词表，仅用于证明校验器能识别真实品牌词（指南命中 0） |
| `evidence/` | 构建、校验与测试的真实输出日志 |

## 验收标准对照

| AC | 要求 | 实现位置 | 证据 |
| --- | --- | --- | --- |
| AC1 | 4 个品牌个性关键词各有定义与 3 组「是 / 不是」对照 | `docs/tone-guide-ch1.md` 第一节，4 个 `###` 小节 × 3 行表格（共 12 组） | `evidence/validate.txt`: `AC1 PASS (keywords=4, pairs=12)` |
| AC2 | 语气光谱覆盖 3 条轴与 6 类场景，每场景 1 句示范 | 第二节场景位置表（6 行 × 3 个 0–100 数值 + 示范句）；`assets/tone-spectrum.svg/png` 三联图 | `AC2 PASS (scenes=6, axes=3)`；图表由同一张表生成 |
| AC3 | 写作原则不少于 8 条，改写对照 10 组，全部虚构 | 第三节 10 条原则；第四节 10 组「改写前 / 改写后」 | `AC3 PASS (principles=10)`、`AC3 PASS (rewrite_pairs=10)` |
| AC4 | 不出现真实品牌名、人名、电话或邮箱 | 全部示例为「示例星海科技有限公司（虚构）」「张三（虚构）」等；校验器扫描电话、邮箱，并对含法定后缀（有限公司/集团/控股/股份/分公司/工作室）的机构名要求同时带「示例」前缀或「（虚构…）」标记，再比品牌词表 | `AC4 PASS (phones=0, emails=0, entities=6, brand_hits=0)` |

## 环境与依赖

- Python 3.11+
- `python-docx`（Word 生成）、`matplotlib`（光谱图渲染）、`pytest`（测试）、`ruff`（可选，lint）
- 无数据库、无外部服务、无网络依赖；图表使用系统自带中文字体（黑体类），缺失时回退默认无衬线字体，具体字体家族由运行环境决定

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

## 运行与生成

Markdown 是唯一事实源，修改正文后重新生成 Word 与光谱图：

```bash
python tools/build_assets.py
```

预期输出（实测）：

```text
assets/spectrum_data.json 1993 bytes
assets/tone-spectrum.svg 32246 bytes
assets/tone-spectrum.png 123776 bytes
docs/tone-guide-ch1.docx 42151 bytes
```

## 同源自检

交付的 Word 与图片由 Markdown 在构建时重新生成；自检重新生成到临时目录，并与交付文件逐字节比对，不一致即失败：

```bash
python tools/selftest.py
```

实测输出：

```text
docs/tone-guide-ch1.docx delivered=637bae8b381947f9 rebuilt=637bae8b381947f9 OK
assets/spectrum_data.json delivered=096fac24a4890e76 rebuilt=096fac24a4890e76 OK
assets/tone-spectrum.svg delivered=05a8b39065fb3b3c rebuilt=05a8b39065fb3b3c OK
assets/tone-spectrum.png delivered=a92cd747b198f1d6 rebuilt=a92cd747b198f1d6 OK
SELFTEST PASS
```

## 校验与测试

```bash
python tools/validate.py --json evidence/validation.json
python -m pytest -v
ruff check tools tests
```

实测结果：校验器 5 项全 PASS，pytest `26 passed`，ruff `All checks passed`。

反向对照（证明检查会变红，而不是只会显示通过）：

- 删除一组改写 → `test_reverse_control_missing_rewrite_detected` 报错
- 插入 11 位手机号 → `test_reverse_control_phone_detected` 命中
- 插入品牌词表首项 → `test_reverse_control_brand_detected` 命中
- 插入「某某科技有限公司」「某某集团」「星海科技有限公司」（无标记）等 6 种真实企业形式 → `test_legal_form_names_fail` 全部命中
- 10 组带「示例」前缀或「（虚构…）」标记的名称（含「示例星海科技有限公司（虚构）」「星海（虚构示例）」）→ `test_fictional_names_pass` 全部通过

## 目录结构

```text
.
├─ docs/tone-guide-ch1.md         # 指南正文（含 4 张「是/不是」表与 1 张场景表）
├─ docs/tone-guide-ch1.docx       # Word 版本（生成物）
├─ assets/tone-spectrum.svg       # 光谱图源文件
├─ assets/tone-spectrum.png       # 光谱图 PNG
├─ assets/spectrum_data.json      # 光谱数值
├─ tools/build_assets.py          # 生成 Word 与图
├─ tools/validate.py              # AC 校验器
├─ tools/selftest.py              # 重建并比对交付产物
├─ tests/test_tone_guide.py       # 25 个用例
├─ tests/test_sync.py             # 同源逐字节断言
├─ validation/forbidden_terms.txt # 反向对照词表（仅测试数据）
├─ evidence/                      # 实测日志
└─ pyproject.toml                 # ruff / pytest 配置
```

## 数据与保密

- 全部示例为虚构内容，机构与人名统一用「示例…」前缀或「（虚构）」/「（虚构示例）」标注，不引用任何真实品牌作对标。
- 不包含任何真实个人信息、企业信息、电话或邮箱；不含客户名称。
- `validation/forbidden_terms.txt` 是校验器的负向对照数据，不进入指南正文；指南对该词表命中 0。
- 无密钥、无环境变量依赖；项目不包含任何后端服务或数据库连接。
