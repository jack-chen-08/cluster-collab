# clawhunt-2489-sop-run-prototype

会员空间平台 · SOP 执行页（WB-SOP-RUN，路径 `/sop/runs/{id}`）可点击原型。样例 SOP 为「新会员入驻 SOP」，共 6 步：签约确认、门禁与工位开通、欢迎礼包发放、入驻欢迎会、小程序认证引导、首月回访。

全部企业与人员信息均为虚构（如「星澜科技有限公司」「王敏」「李强」），不含任何客户名称或真实个人信息。

## 交付内容

- `index.html` —— 单文件静态可点击原型（无构建、无依赖、无后端）。用一个查询参数 `?v=` 切换不同画板/状态，便于逐条验收截图。
- `docs/screenshots/` —— 18 张截图，覆盖全部验收点（每张都对应 `docs/checks/ac-states.log` 中的一行）。
- `docs/checks/ac-states.log` —— 机器可读证据，字段固定为 `AC编号|状态项|期望值|实测值|证据文件`（平台只读文本、不解析图片，此文件是 AC 的文本依据）。
- `docs/INTERACTION.md` —— 交互说明（可点击路径、五态定义、校验规则、异常状态）。
- `tools/capture.py` —— Playwright 截图 + 逐条断言脚本，重生所有截图与 `ac-states.log`。
- `tools/verify.py` —— 读取 `ac-states.log`，逐条校验 AC1–AC4 是否都有证据，输出 `ALL PASS` 与退出码 0。
- `docs/logs/` —— 截图脚本与校验脚本的原始输出。

## 依赖

- Python 3.11+（实测 CPython 3.11.9 / Windows 11 x64）
- `playwright`（实测 1.64.1）与 Chromium 内核

无需 Node、无需 `npm install`、无需数据库/Redis/外网/密钥。`index.html` 直接双击即可打开。

```
python -m pip install playwright
python -m playwright install chromium
```

## 逐条运行 / 测试命令与预期输出

```
# 1) 重新生成全部截图 + 逐条实测证据（约 10 秒）
python tools/capture.py
# 预期：末行 "WROTE docs/checks/ac-states.log"，退出码 0；docs/screenshots 生成 18 张 png

# 2) 校验 AC1–AC4 是否都有机器可读证据
python tools/verify.py
# 预期：
#   AC1 五态各>=1次 : PASS
#   AC2 置灰+悬浮提示 : PASS
#   AC3 跳过/退回原因 : PASS
#   AC4 三种异常帧 : PASS
#   TOTAL rows=19
#   RESULT: ALL PASS       (退出码 0)
```

## 直接查看原型（无需截图）

用浏览器打开 `index.html`，通过 `?v=` 切换画板：

| `?v=` | 画板 / 状态 | 对应验收 |
| --- | --- | --- |
| `main`（默认） | 6 步执行页，五态同屏（已完成/进行中/未开始/被退回/已跳过） | AC1 |
| `invalid` | 必填未填：「完成本步」置灰 + 悬浮提示列出 3 项缺项 | AC2 |
| `skipreason` | 跳过本步弹层：原因为空时「确认跳过」置灰 | AC3 |
| `returnreason` | 退回上一步弹层：原因为空时「确认退回」置灰 | AC3 |
| `uploadfail` | 附件上传失败（12.6MB 超 10MB 上限） | AC4 |
| `conflict` | 执行单已被他人完成的冲突提示 | AC4 |
| `error` | 加载执行单失败（错误码 SOP-RUN-5001） | AC4 |
| `loading` | 加载中骨架 | 状态补充 |
| `toast` | 保存草稿成功 Toast | 状态补充 |
| `complete` | 6 步全完成，整体状态「已完成」并显示总用时 | 规则补充 |

点击左侧任意步骤可切换右侧详情面板（`main` 下点击第 3/5 步等会渲染该步详情）；点击底部「跳过本步 / 退回上一步 / 保存草稿 / 转交」会分别进入对应弹层或状态帧。

## 接口对接点

本单范围为原型，无后端。「完成本步 / 保存草稿 / 跳过 / 退回」等操作在 `index.html` 内由前端状态模拟。正式接入时：`POST /sop/runs/{id}/steps/{stepId}/complete`、`.../skip`、`.../return`、`.../draft`、`POST /sop/runs/{id}/attachments`（单文件 ≤10MB、白名单 image/* 与 application/pdf）。契约见 `docs/INTERACTION.md` 第 5 节。

## 验收对照

见 `docs/checks/ac-states.log`（机器可读）与 `docs/INTERACTION.md` 的 AC 对照表。
