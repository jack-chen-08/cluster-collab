# 活动模块操作录屏脚本（7 段）

会员空间平台运营侧录屏脚本：把「新建活动 → 设名额与候补 → 闭门会报名审核 → 候补递补 → 现场签到与异常 → 复盘 → 会后商机复核提交」七个动作写成可直接照着录制的分镜脚本，附虚构演示数据清单，并把同一份 Markdown 导出为 DOCX 与 PDF。

全部人名、企业名、时间与地点均为虚构，界面路径按需求给定的「活动」菜单与五个页签组织，不对应任何真实客户或线上系统。

## 目录结构

```text
3137/
├─ README.md                    本文件
├─ scripts/
│  ├─ run-checks.ps1            一键跑全部校验并写日志到 docs/checks/
│  └─ activity-demo/
│     ├─ index.md               总览、录制前检查清单、旁白连读稿、字幕卡清单、验收对应
│     ├─ segment-01.md … 07.md  七段分镜表（镜头/画面/操作/旁白全文/字幕要点/时长）
│     ├─ demo-data.md           2 场活动 + 12 名报名者的虚构数据与交叉校验
│     ├─ verify_script.py       AC1–AC4 结构验收
│     └─ export_docs.py         Markdown → DOCX → PDF 同源导出
├─ docs/
│  ├─ exports/activity-demo.docx 导出件（Word）
│  ├─ exports/activity-demo.pdf  导出件（PDF）
│  └─ checks/                  verify / verify-negative / export / counts 四份实测日志
```

## 依赖与运行环境

| 项目 | 版本 / 说明 |
| --- | --- |
| 操作系统 | Windows 10/11（脚本用 PowerShell 调用 LibreOffice） |
| Python | 3.11（3.9 及以上均可） |
| python-docx | 1.2.0，生成 DOCX |
| PyMuPDF | 1.26.x，仅 run-checks 里数 PDF 页数用 |
| LibreOffice | 24.x，`soffice` 用于 DOCX → PDF；默认路径 `C:\Program Files\LibreOffice\program\soffice.exe` |
| PowerShell | Windows PowerShell 5.1 或 PowerShell 7 |

安装（只装 Python 依赖，LibreOffice 需自行安装）：

```powershell
pip install -r requirements.txt
```

脚本不含任何网络请求、数据库连接、缓存中间件或第三方云 SDK：验收与导出都是本地文件处理，无需账号与密钥。

## 运行与校验

在仓库根目录执行：

```console
# 1. 结构验收（AC1–AC4）
cd scripts/activity-demo
python verify_script.py

# 2. 由 Markdown 重新导出 DOCX 与 PDF
python export_docs.py

# 3. 可选：本机一键跑全部检查（含反向用例与实测值），刷新 docs/checks/ 日志；评审只需上面 1、2 两条
cd ../..
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/run-checks.ps1
```

预期输出：

- `verify_script.py`：先打印各段 `段 N 镜头 x 时长合计 y 秒` 与统计项，最后一行 `SCRIPT_CHECK_OK`，退出码 0。
- `export_docs.py`：打印 `docx <路径> 57440`、`soffice try1 rc=0 ...`、`pdf <路径> 1231298`，退出码 0。
- `run-checks.ps1`：四段日志依次输出，最后一行 `全部检查通过 <时间>`，退出码 0；同时刷新 `docs/checks/` 下的 4 份日志。

## 逐条测试与预期输出

| 编号 | 操作 | 预期输出 | 实测 |
| --- | --- | --- | --- |
| T1 | `python verify_script.py` | 末行 `SCRIPT_CHECK_OK`，退出码 0；7 段时长 140/165/158/130/169/180/230 秒 | 通过，见 `docs/checks/verify.log` |
| T2 | 反向用例（run-checks 自动执行：段 1 的 1-1 时长改 300、清空 1-2 画面、删掉 P-12 一行后跑校验） | 非 0 退出，指出时长超区间、画面为空、镜头数不等于五列非空数、报名者 11≠12、分布不是 8+4 | 通过，见 `docs/checks/verify-negative.log` |
| T3 | `python export_docs.py` | 生成 `docs/exports/activity-demo.docx` 与 `activity-demo.pdf`，退出码 0 | 57440 字节 / 1231298 字节，见 `docs/checks/export.log` |
| T4（可选，本机复跑） | `powershell -File scripts/run-checks.ps1` | 四段检查全过，末行 `全部检查通过`，退出码 0 | 通过，见 `docs/checks/` 四份日志 |
| T5 | 打开 `docs/exports/activity-demo.pdf` | 24 页，纵向正文 + 横向宽表，七段镜头表齐全 | 24 页，见 `docs/checks/counts.log` |

## 判据说明

- 镜头表固定 6 列：镜头、画面、操作、旁白全文、字幕要点、时长（秒）。验收口径的「5 列」指后 5 个内容列，`verify_script.py` 逐格检查非空且不含无效标记（如 `-`、`TBD`、`xxx`）。
- 时长只认整数秒（也接受 `2:30` 写法），逐段求和后必须落在 120–240 秒。
- 演示数据每行带 `demo=true`，人名与企业名带「（演示）」后缀；两场活动共 12 名报名者，按 ACT-001 8 人、ACT-002 4 人分布，`verify_script.py` 会交叉校验所属活动。
- 名额、名单、签到数三处同源，只有一套口径：ACT-001 名额 10、已报名 8（P-01 至 P-08）；ACT-002 名额 1、候补 1，段 3 通过 P-09、拒绝 P-10、P-11 保留待审核，段 4 P-09 退出、候补 P-12 递补仍 1/1，段 5 应到 1、已到 1、签到率 100%（P-12 手工补签），详见 `demo-data.md` 第三节。

## 已知限制

- 界面为虚构示意，脚本描述元素与操作路径，不含真实截图；录屏时需在演示环境按脚本搭建同名菜单与页签。
- PDF 由本机 LibreOffice 转换，不同版本字距可能略有差异；页数以 `docs/checks/counts.log` 记录为准。
- 脚本面向 1440×900 窗口录制，其他分辨率下需自行调整画面元素位置描述。