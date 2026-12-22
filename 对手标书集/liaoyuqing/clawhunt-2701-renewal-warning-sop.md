# 续约预警 SOP（S1-SOP-013）· 仓库说明

会员空间平台「续约预警」SOP 交付仓库：会籍/租约到期前 **90 / 60 / 30 / 15 天**四个节点的动作定义、价值回顾报告模板，以及会员健康分低于阈值时的提前介入规则。交付物为**文档类**：Markdown 文档 + 可复现生成脚本 + 机器检查脚本 + 真实运行日志。

## 仓库结构

```
.
├─ sop/
│  └─ renewal-warning.json      # 节点步骤 JSON（机器可读，含 health_gate）
├─ templates/
│  └─ value-review.md           # 价值回顾报告模板（四项数据由系统汇总）
├─ docs/
│  ├─ renewal-warning.md        # 人类可读版 SOP 文档
│  ├─ renewal-warning.pdf       # SOP 文档 PDF 导出
│  └─ checks/                   # 真实运行日志（check_sop / negative_check 等）
├─ tools/
│  ├─ build_sop.py              # 生成 sop/renewal-warning.json（幂等+原子写）
│  ├─ check_sop.py              # 把 AC1/AC2/AC3/AC4 变成断言，末行 RESULT: PASS/FAIL
│  ├─ negative_check.py         # 反向对照：改坏->变红->还原->全绿；自证不改仓库文件
│  ├─ check_idempotent.py       # 证明 build 幂等、写盘非破坏（sha256 不变）
│  ├─ gen_pdf.py                # 导出 PDF
│  └─ run_checks.py             # 跑全部检查并落 docs/checks/*.log
├─ .env.example                 # 环境变量样例（无密钥）
├─ .gitignore
└─ README.md
```

## 环境与依赖

- Python 3.11+（本次实测 Python 3.11.9）
- 依赖：`reportlab`（PDF 导出）；`check_sop.py` / `negative_check.py` 仅用标准库 + json，无第三方依赖。

安装：

```
python -m pip install reportlab
```

## 运行与测试

在仓库根目录执行：

```
python tools/build_sop.py       # 生成 sop/renewal-warning.json
python tools/check_sop.py       # 机检 AC1/AC2/AC3/AC4，末行应为 RESULT: PASS
python tools/negative_check.py  # 反向对照 + 仓库文件未被改动自证，末行应为 RESULT: PASS
python tools/check_idempotent.py # 幂等非破坏检查，末行应为 RESULT: PASS
python tools/gen_pdf.py         # 导出 docs/renewal-warning.pdf
python tools/run_checks.py      # 一键跑全部并写 docs/checks/*.log
```

预期输出（本次实测）：

- `build_sop.py` → `nodes [90, 60, 30, 15]`
- `check_sop.py` → `nodes=4 roles_ok=true outputs_ok=true` / `metrics=4 sourced=4` / `health_gate=true threshold=60` / `output_samples_sourced=4/4` / `RESULT: PASS`
- `negative_check.py` → 5 项反向用例全部符合预期（4 红 1 绿）/ `repo_files_untouched=true` / `RESULT: PASS`
- `check_idempotent.py` → `idempotent=true` / `RESULT: PASS`

## 验收标准对应

| AC | 对应产物 | 机检断言行 |
| --- | --- | --- |
| AC1 节点覆盖 90/60/30/15，每节点写明岗位与输出 | `sop/renewal-warning.json` 的 `nodes[]` | `nodes=4 roles_ok=true outputs_ok=true` |
| AC2 价值回顾模板写明哪些数据由系统汇总 | `templates/value-review.md` | `metrics=4 sourced=4` |
| AC3 健康分低于阈值提前介入规则 | `sop/renewal-warning.json` 的 `health_gate` + `docs/renewal-warning.md` 第 4 节 | `health_gate=true threshold=60` |
| 附加：每个节点 output_sample 含来源 | `sop/renewal-warning.json` 的 `nodes[].output_sample` | `output_samples_sourced=4/4` |

## 配置口径

- `RENEWAL_HEALTH_THRESHOLD`：健康分阈值，整数，默认 60（需求示例 <60）。
- `RENEWAL_SOP_TIMEZONE`：节点触发时区，默认 Asia/Shanghai。
- 其余非默认配置项一律必填，缺失即抛 `ConfigError`（fail-closed）。配置与密钥只从环境变量读取；仓库不含 `.env` 实体文件（仅 `.env.example`）。

## 数据与保密

全部为虚构示例数据，不含任何真实企业名、个人信息或客户名称。金额以「分」存整数。