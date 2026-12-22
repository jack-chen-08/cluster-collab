# 地域与目标市场字典（工单 pid=2972 · 【S1-DD-023】）

会员空间平台「地域与目标市场字典」交付仓库。数据全部为**虚构/公开通用数据**，不含客户名称、真实企业或个人资料、真实门牌。

## 目录结构
- region_market_dict.json：地域与目标市场字典（主数据，JSON）
- region_market_dict.xlsx：同内容的表格产物
- docs/address_granularity.md：地址颗粒度说明
- scripts/build_dict.py：由内置条目生成 JSON
- scripts/generate_xlsx.py：由 JSON 生成 xlsx
- scripts/validate_dict.py：AC1–AC3 校验脚本
- tests/test_validate.py：AC1–AC3 单元测试
- evidence/：实跑日志与证据

## 字段说明
每个条目包含五个字段：

| 字段 | 含义 |
| ---- | ---- |
| code | 编码，唯一标识；国内省/市两级、海外区域、汇总项各有规则 |
| name | 中文名称 |
| parent_code | 上级编码；根节点为 null |
| name_en | 英文名 |
| sort_order | 排序值，整数，从小到大 |

## 编码规则
- 根节点：ROOT
- 国内省级：CN-NN（NN 为省级序号）
- 国内重点城市：CN-NN-MM（省级序号 + 城市序号）
- 海外区域：OS-NN（序号 01–06）
- 汇总项：SUM-CN（全国）、SUM-GL（全球）

## 字典规模
- 国内城市（市级条目）：40 个
- 海外区域：6 个（东南亚、中东、欧洲、北美、日韩、其他）
- 汇总项：2 个（全国、全球）

## 运行环境
- Python 3.11+
- 依赖：openpyxl 3.1.5（仅生成 xlsx 时需要）

## 运行方法
在仓库根目录执行：

```bash
python scripts/build_dict.py
python scripts/generate_xlsx.py
python scripts/validate_dict.py
python -m unittest discover -s tests -v
```

## 预期输出
- build_dict.py 打印 written: .../region_market_dict.json 与 items: 82
- generate_xlsx.py 打印 written: .../region_market_dict.xlsx 与 rows: 82
- validate_dict.py 每条 AC 打印 [PASS]，结尾 RESULT: ALL PASS，退出码 0
- 单元测试全部通过，退出码 0

## 证据
实跑日志见 evidence/：校验输出、单元测试输出、xlsx 行数核对、退出码记录。
