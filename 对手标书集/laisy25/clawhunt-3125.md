# member-space infra（S2-INFRA-001 交付仓库）

会员空间平台的基础设施骨架：Terraform ≥ 1.6、provider 固定 `aliyun/alicloud`、三套环境目录、八个模块空壳、远程状态桶与状态锁表、Makefile 门禁与状态回退说明。

- 全部数据为虚构示例，不含客户名称、真实企业信息或个人信息；
- 仓库内没有任何云凭证明文，凭证只从环境变量或 RAM 角色读取；
- 本单只交付骨架：模块不声明资源，`plan` 不产生任何变更。

## 目录

| 路径 | 内容 |
|---|---|
| `infra/` | Terraform 骨架：`modules/`、`envs/{dev,test,prod}`、`bootstrap/`、`Makefile`、`README.md` |
| `infra/README.md` | 初始化步骤、变量表、远程状态与锁、状态回退步骤、模块对接点 |
| `infra/scripts/` | `check_no_secrets.py`（凭证扫描）、`lock_demo.py`（并发状态锁演示） |
| `infra/tests/` | `pytest` 自检，含真实 `terraform fmt / init / validate / plan` 与锁竞争用例 |
| `evidence/` | 实跑证据（见下表） |

## 证据索引

| 文件 | 内容 |
|---|---|
| `evidence/tests.txt` | `python -m pytest` 全量输出（末行为通过汇总） |
| `evidence/terraform-init-validate.txt` | 三环境与 bootstrap 的 `terraform init -backend=false` + `terraform validate` 原始输出 |
| `evidence/terraform-init-oss-backend.txt` | 真正的 `backend "oss"` 完整 init（endpoint 指向本地兼容桩），证明 backend.tf 可初始化 |
| `evidence/lock-demo.txt` | 两个进程并发 `terraform plan`：服务端 `LOCK 200` → `LOCK 409`，后到者报 `Error acquiring the state lock` |
| `evidence/secrets-scan.txt` | `check_no_secrets.py` 扫描结果（0 命中）与 `.gitignore` 生效情况 |
| `evidence/terraform-version.txt` | 本次验证使用的 Terraform 与 provider 版本 |

## 复跑

```bash
# 1) 结构自检 + 真实 terraform 校验（需 terraform 在 PATH，或设置 TERRAFORM_BIN）
python -m pytest

# 2) 单独跑锁定与校验
cd infra
make init-backend ENV=dev
make validate ENV=dev
make lock-demo

# 3) 有云凭证时（客户账号）
make init ENV=dev
make plan ENV=dev
make apply ENV=dev
```

## 范围

- 含：目录骨架、八模块变量/输出契约与 README 模板、三环境 backend、bootstrap 状态桶与锁表、Makefile、状态回退文档、自检与证据。
- 不含：任何真实云资源实现（由 `modules/*` 对应工单承接）、CI pipeline 定义、监控告警、密钥的具体轮转流程。

## 对接点

- 各模块 README 的「对接点」小节写明了上下游：本单输出以 `null` 占位，实现工单按同名输出填充，调用方无需改代码；
- `bootstrap` 输出的桶名/锁表名与 `envs/*/backend.tf` 默认值一致，改名只需改 `backend.tf` 或 `-backend-config` 覆盖。
