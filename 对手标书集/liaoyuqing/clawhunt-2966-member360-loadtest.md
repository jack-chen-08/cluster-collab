# ClawHunt #2966 · 会员 360 详情页压测脚本

会员空间平台「会员 360 详情页」的并发压测脚本与一次真实运行结果。场景：100 个虚拟用户各自随机打开不同企业，每次打开详情页同时触发 6 个接口，持续 10 分钟。

## 目录结构

```
scripts/member360.js       k6 脚本（constant-vus，http.batch 并发 6 接口，内置阈值）
scripts/page_load.py      纯标准库等价执行器（无 k6 环境时使用，语义与 k6 一致）
scripts/mock_crm.py        接口桩：FastAPI + uvicorn，6 个虚构接口 + /healthz
docs/results/              运行结果（JSON + 文本摘要）
docs/checks/ac-states.log  逐条验收对照（AC编号 | 状态项 | 期望值 | 实测值 | 证据文件）
```

## 运行前提

- Python 3.11+；`page_load.py` 与 `mock_crm.py` 仅用标准库 + FastAPI/uvicorn（`pip install fastapi uvicorn`）。
- k6 可选：装了 k6 可直接跑 `scripts/member360.js`；未装则用 `page_load.py`，两者场景与阈值语义一致。
- 全流程只使用虚构企业与企业联系人数据，不依赖任何真实 CRM。

## 运行与验证命令

1) 起接口桩（两个进程共用端口以扩大 accept 容量）：

```bat
python scripts/mock_crm.py --port 8787 --workers 2
```

2) 短档冒烟（10 VU / 20 秒）：

```bat
python scripts/page_load.py --base http://127.0.0.1:8787 --vus 10 --duration-s 20 --json-out docs/results/smoke-10vu-20s.json
```

3) 完整档（100 VU / 600 秒，验收口径）：

```bat
python scripts/page_load.py --base http://127.0.0.1:8787 --vus 100 --duration-s 600 --json-out docs/results/page-load-100vu-600s.json
```

4) k6 等价跑法（装了 k6 时）：

```bat
k6 run -e TARGET_BASE=http://127.0.0.1:8787 -e K6_VUS=100 -e K6_DURATION=10m scripts/member360.js
```

## 指标口径

- 单接口 P95：6 个接口各自的请求耗时 95 分位，阈值 < 1000 ms。
- 整页 P95：一次「打开详情页」从发起 6 个并发请求到全部返回的墙钟耗时 95 分位，阈值 < 1500 ms。
- 错误率：非 2xx 或连接失败的请求占比。

## 对接点

- `TARGET_BASE` / `--base` 指向真实 S2-CRM 网关即可切换被测对象；脚本不含任何环境专属地址、账号或密钥。
- 六个接口路径按 S2-CRM 会员 360 视图约定：`/api/enterprises/{id}`、`/contacts`、`/interactions`、`/membership`、`/deals`、`/health-score`。
- 桩服务只用于自证脚本与阈值语义；真实性能结论需在客户环境对真实 CRM 重跑。
