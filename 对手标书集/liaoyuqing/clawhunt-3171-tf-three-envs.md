# 会员空间平台 · 三套环境 Terraform 组合

本仓库交付 dev / test / prod 三套环境的云基础设施组合代码、三份变量示例、规格差异表与 prod 规则校验脚本。
模块层用本地 `terraform_data` 桩实现（不依赖任何云厂商 provider），因此 `terraform init -backend=false` 与 `terraform validate` 可在完全离线的机器上跑通；模块变量、资源命名、规格差异与校验逻辑都是真实实现，替换成真实云资源时只需替换 `modules/*/main.tf` 里的资源体，变量与调用方不用改。

## 目录结构

```text
.
├─ envs/
│  ├─ dev/{main.tf,variables.tf,outputs.tf,terraform.tfvars.example}
│  ├─ test/{main.tf,variables.tf,outputs.tf,terraform.tfvars.example}
│  └─ prod/{main.tf,variables.tf,outputs.tf,policy.tf,terraform.tfvars.example}
├─ modules/
│  ├─ network/        VPC、私有子网、路由表
│  ├─ security_group/ 应用安全组、堡垒机安全组
│  ├─ postgres/       数据库实例、备库、参数组
│  ├─ redis/          缓存主实例与备副本
│  ├─ oss/            对象存储桶
│  ├─ kms/            密钥与密钥托管配置项
│  ├─ bastion/        堡垒机
│  ├─ compute/        应用节点（跨可用区轮转）
│  ├─ loadbalancer/   内网负载均衡
│  ├─ logging/        日志中心与保留策略
│  └─ alarm/          告警规则集
├─ docs/
│  ├─ SPEC-MATRIX.md  规格差异表（6 项核心差异 + 网络 + 其余）
│  └─ checks/         每次复跑的真实输出日志
├─ scripts/
│  ├─ tf.mjs / check-matrix.mjs / check-prod-policy.mjs / run-all-checks.mjs
├─ tests/check-block-fixture/   check 块反向对照夹具
└─ .github/workflows/terraform-checks.yml
```

## 依赖

| 依赖 | 版本 | 说明 |
| --- | --- | --- |
| Terraform | 1.9.8（>= 1.5.0） | 只用内置 `terraform_data`，无需下载 provider |
| Node.js | >= 18（实测 26.13.1） | 跑校验脚本，无第三方 npm 依赖 |

不需要云账号、不需要网络、不需要凭据。

## 快速开始

```bash
# 1) 三套环境分别校验（AC1）
cd envs/dev  && terraform init -backend=false && terraform validate
cd ../test  && terraform init -backend=false && terraform validate
cd ../prod  && terraform init -backend=false && terraform validate

# 2) 一键复跑全部验收检查（会写 docs/checks/*.log）
cd ../..
node scripts/run-all-checks.mjs
```

预期输出末行：`ALL_CHECKS: PASS total=10 failed=0`，退出码 0。

> 注意一个常见坑：`init -backend=false` 只够跑 `validate`，一旦要跑 `plan`，Terraform 会报 `Backend initialization required`。脚本已把两种初始化分开：`init()` 用于 validate（`-backend=false`），`initForPlan()` 用于 plan（完整 `init -reconfigure`，配置本地 backend）。不要手动把两者混用。

若机器上没有 `terraform` 在 PATH 上，用 `TF_BIN` 指定二进制绝对路径：

```bash
TF_BIN=/opt/terraform/terraform node scripts/run-all-checks.mjs
```

## 逐条验收（AC → 命令 → 预期 → 证据）

| AC | 命令 | 预期 | 证据文件 |
| --- | --- | --- | --- |
| 1 三环境 validate 通过 | `node scripts/run-all-checks.mjs` | 三个环境 `EXIT_VALIDATE=0`、`Success! The configuration is valid.` | `docs/checks/ac1-terraform-validate-{dev,test,prod}.log` |
| 2 规格差异表 6 项 | 同上 | `MATRIX: PASS failures=0`，6 项逐格比对 plan 实测值 | `docs/checks/ac2-ac4-matrix.log`、`docs/SPEC-MATRIX.md` |
| 3 prod 改 false 校验失败 | `node scripts/check-prod-policy.mjs --negative deletion_protection` | `terraform_plan_exit: 1`、`RESULT: BLOCKED` | `docs/checks/ac3-negative-deletion-protection.log` |
| 3 第二道闸门（check 块） | `node scripts/check-prod-policy.mjs --negative check_block` | `check.prod_postgres_deletion_protection: fail` | `docs/checks/ac3-negative-check-block.log` |
| 4 网段不重叠 + 命名规范 | `node scripts/check-matrix.mjs` | 56 个资源名全 PASS、3 组 VPC 两两不重叠 | `docs/checks/ac2-ac4-matrix.log` |
| 4 反向对照 | `node scripts/check-matrix.mjs --negative overlap` / `--negative naming` | 故意违规时断言变红 | `docs/checks/ac4-negative-{overlap,naming}.log` |

## prod 红线是怎么被挡住的

两层校验，缺一不可：

1. **变量层**（`envs/prod/variables.tf`）：`postgres_deletion_protection`、`vpc_public_access`、`security_group_public_ingress`、`app_public_ip`、`bastion_public_ip`、`oss_public_access` 六个变量都带 `validation`，把值改成违规值后 `terraform plan` 直接以退出码 1 失败。
2. **资源层**（`envs/prod/policy.tf` 的 9 个 `check` 块）：断言的是模块**输出**而不是输入变量，所以即使有人绕过变量层、在模块调用里直接写死 `deletion_protection = false`，plan 仍会在 `checks[]` 里给出 `fail`。`tests/check-block-fixture/` 就是这条路径的可执行夹具。

CI 里 `scripts/check-prod-policy.mjs` 把两层结果聚合：先静态扫描 `envs/prod` 与 `modules` 是否出现 `deletion_protection = false`、`*public_access = true`、`*public_ingress = true`、`*public_ip = true`、任意来源网段，再跑 plan 汇总 `checks[]`，任一不通过退出码非 0。

## 状态隔离与回滚

每个 `envs/{env}` 是独立工作目录，各自持有独立的 `terraform.tfstate`（`backend "local"`）。接真实远端状态时用 `-backend-config` 传各自的桶/前缀，不共享状态文件。

**本仓库不含任何状态文件或构建残留。** `.gitignore` 排除了 `.terraform/`、`*.tfstate`、`*.tfstate.backup`、`*.tfstate.lock.info`、`*.tfplan`、`tfplan.bin`、`policy-check.tfplan`、`matrix-check.tfplan`，以及真实变量文件 `terraform.tfvars` / `*.auto.tfvars`。这些文件只在本地 `init` / `plan` 时生成，不入库；用远端后端时由远端接管，同样不入库。

因此任何人 clone 下来拿到的都是纯新目录：第一次 `terraform init` 会重新拉模块、重建本地 backend，不会继承上一台机器的 init 结果或 state。这也是上面那个 `Backend initialization required` 坑能被复现的前提——如果状态文件进了库，这种不一致就会被掩盖掉。

回滚：某套环境出错时只回退该环境目录的上一个提交，再 `terraform apply`；另外两套环境的状态与代码都没有被触碰，不需要联动回滚。三套环境还各自使用独立 RAM 子账号（`msp-ram-dev` / `msp-ram-test` / `msp-ram-prod`），权限层也隔离。

## 换成真实云资源要改什么

| 位置 | 现状 | 替换方式 |
| --- | --- | --- |
| `modules/*/main.tf` | `terraform_data` 桩，`input` 里是完整的参数快照 | 换成对应 provider 的资源块，把 `input` 里的字段映射到资源参数 |
| `modules/*/outputs.tf` | 输出资源名（如 `msp-prod-vpc`） | 换成资源 ID / 连接地址 |
| `envs/prod/policy.tf` | 断言模块输出 | 保持不动，替换实现后断言依旧成立 |
| 口令与连接串 | 全部来自环境变量，`modules/kms` 的 secret 资源只记录“来源=env” | 接云厂商密钥托管时改成运行时注入，仍不写进 tfvars |

## 关于本仓库的证据日志

`docs/checks/` 下的日志由 `scripts/run-all-checks.mjs` 现场生成，首行固定字段 `AC=` / `CMD=` / `EXIT=` / `STATUS=`，可直接与正文逐条对照。日志里的行号、checks 数量、资源名都来自当次真实运行。