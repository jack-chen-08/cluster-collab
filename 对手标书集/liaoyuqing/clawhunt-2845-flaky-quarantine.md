# flaky-guard — 不稳定用例治理（有限重试 / 隔离名单 / 稳定性统计）

一套可直接落地的 pytest 不稳定用例治理方案，满足四条验收标准：

- **有限重试**：只有带 `flaky_network` 标记的用例自动重试 **1 次**，其余用例重试次数恒为 **0**（即使 CI 的 addopts 里带了 `--reruns`）。重试在报告中单列（pytest-rerunfailures 的 rerun 汇总）。
- **隔离名单**：`quarantine.yaml` 记录 `case_id / owner / reason / registered_on / expires_on`，窗口不超过 **14 天**；被隔离用例**照常运行但不阻断合并**（报告为 xfail，non-strict）。
- **到期阻断**：隔离到期（`today >= expires_on`，当天算到期）时 **CI 直接失败**，错误信息包含 `case_id` 与 `owner`。
- **稳定性统计**：每周统计每条用例最近 **20** 次运行的通过率，低于 **95%** 自动列入「建议隔离」并输出 Markdown；被隔离用例占比超过 **5%** 时夜间汇总标红。

## 运行环境

- Python 3.11+
- 依赖：`pytest>=8`、`pytest-rerunfailures>=14`、`PyYAML>=6`（见 `requirements.txt`）
- 纯离线自检只依赖标准库（不需要安装任何第三方包）

安装：

```
python -m pip install -r requirements.txt
```

## 目录结构

```
flaky_guard/            核心库
  policy.py             重试策略唯一判定（stdlib）
  plugin.py             pytest 插件：重试策略 / 隔离非阻断 / 到期门禁
  quarantine.py         quarantine.yaml 校验 + 到期判定
  stability.py          最近 N 次通过率 + 建议隔离 + Markdown
  yamlmini.py           无依赖 YAML 子集读取（PyYAML 缺失时兜底）
tools/
  quarantine_check.py   校验隔离名单（窗口>14 天退出码非 0）
  flaky_report.py       生成稳定性统计 Markdown
  nightly_summary.py    夜间汇总 + 隔离占比 >5% 标红
scripts/
  offline_selfcheck.py  零依赖离线自检（逐条覆盖 AC）
  gen_ac_states.py      生成 docs/checks/ac-states.log
tests/                  33 个测试，逐条覆盖 AC1..AC4 + 夜间占比
quarantine.yaml         隔离名单模板（默认空，保证干净检出即绿）
docs/quarantine.example.yaml  带数据的示例
.github/workflows/flaky-nightly.yml  夜间汇总流水线
```

## 快速使用

插件通过 `pytest.ini` 的 `-p flaky_guard.plugin` 自动加载。给不稳定用例打标：

```python
import pytest

@pytest.mark.flaky_network
def test_network_call():
    ...
```

校验隔离名单（AC4 的判定命令）：

```
python tools/quarantine_check.py --file quarantine.yaml
```

生成稳定性报告（AC3）：

```
python tools/flaky_report.py --runs reports/runs.jsonl --out reports/stability.md
```

夜间汇总（隔离占比 >5% 标红）：

```
python tools/nightly_summary.py --runs reports/runs.jsonl --quarantine quarantine.yaml --out reports/nightly.md
```

## 配置（仅环境变量）

| 变量 | 含义 | 默认 |
| --- | --- | --- |
| `FLAKY_GUARD_QUARANTINE` | 隔离名单路径 | `./quarantine.yaml` |
| `FLAKY_GUARD_REPORT_DIR` | 重试报告输出目录 | `./reports` |
| `FLAKY_GUARD_ENFORCE` | `0` 时到期门禁降级为告警 | `1` |
| `FLAKY_GUARD_TODAY` | 覆写“今天”（便于确定性 CI/测试） | 系统日期 |

## 运行与测试

```
python -m pytest -q
python scripts/offline_selfcheck.py
```

## 对接点（接口桩 / mock 说明）

本单无外部依赖。运行历史 `reports/runs.jsonl` 为本方案约定的输入契约（每行一个
JSON：`{"case_id","env","outcome"}`），可由现有 CI 的 JUnit XML 转换脚本填充；
本仓库提供 `reports/runs.jsonl.sample` 作为样例数据。对接真实 CI 时，把「每次运行
结果」写入该 JSONL 即可，统计与门禁逻辑无需改动。
