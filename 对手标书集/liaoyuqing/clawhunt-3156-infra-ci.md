# 会员空间平台 · 基础设施 CI

本仓库交付工单 **#3156（S2-INFRA-014）**：会员空间平台的 Terraform 基础设施、TFLint 配置、Checkov 安全基线扫描，以及只在 dev 环境执行的计划摘要与单条 PR 评论。所有资源都是虚构演示数据，仓库不含真实账号、密钥或客户信息。

- 仓库地址：https://github.com/liaoyuqing/clawhunt-3156-infra-ci
- 演示用 PR（AC3/AC4 的真实链路）：https://github.com/liaoyuqing/clawhunt-3156-infra-ci/pull/1
- 机器可读验收状态：`docs/checks/ac-states.log`

## 交付内容

| 路径 | 说明 |
| --- | --- |
| `.github/workflows/infra-ci.yml` | 唯一的流水线文件：fmt、三环境 validate、tflint、checkov、计划摘要与 sticky 评论（plan-dev 自带“有 secrets 走云端 / 无 secrets 走离线”两种模式） |
| `.tflint.hcl` | TFLint 配置，启用 alicloud 规则集与 5 条显式规则 |
| `checkov.yaml` | Checkov 配置：只启用三条 HIGH 策略，发现即失败 |
| `checkov-policies/` | 三条策略：OSS 公共读写、RDS 公网连接、安全组 0.0.0.0/0 入站 |
| `policies/ci-plan-ram-policy.json` | plan 用 RAM 子账号的只读策略：只有 Describe/List/Get 与 sts:GetCallerIdentity，没有任何写动作 |
| `infra/modules/` | network、security_group、oss_bucket、rds 四个模块 |
| `infra/envs/` | dev / test / prod 三套环境 |
| `scripts/plan-summary.mjs` | 把计划转成不含任何属性值的摘要 |
| `scripts/sticky-comment.mjs` | 查找并更新带固定标记的 PR 评论，重复运行只维护一条 |
| `scripts/check-workflow.py` | 工作流静态检查 33 项（单工作流、SHA 固定、顶层只读权限与 plan-dev 作业级写权限、路径、plan 范围、只读策略、离线计划降级、Node 固定 22.14.0、lockfile） |
| `tests/plan-summary.redaction.test.mjs` | 用含密码/CIDR/连接串的 plan fixture 断言摘要只出现地址与动作 |
| `scripts/reproduce-negative.mjs` | 一条命令离线复现 AC1/AC2：临时副本注入负向文件 → 断言 fmt 与 checkov 非零且命中策略 → 干净副本断言两者为 0 |
| `scripts/scan-comment.mjs` | 扫描评论正文，断言不含密码/密钥/连接串（19 项） |
| `package.json` / `package-lock.json` | 运行时只要求 Node 22.x，`engines` 固定 `>=22 <23`；零第三方依赖，lockfile 仍然提交 |
| `scripts/check-png.mjs` | 只校验 PNG 文件头（签名与 IHDR 宽高） |
| `scripts/render-log-png.ps1` | 辅助脚本，本单未使用，交付证据全部是真实页面截图与文本日志 |
| `tests/` | Node 原生测试 |
| `docs/checks/` | 全部检查的真实日志，15–23 号来自 GitHub Actions API/运行结果与本地命令实测 |
| `evidence/` | 5 张真实浏览器（headless Edge）访问公开 GitHub 页面的截图，未加工 |

## 依赖与运行环境

| 工具 | 版本 | 用途 |
| --- | --- | --- |
| Terraform | 1.9.8（>= 1.6） | fmt、init、validate、plan |
| TFLint | 0.66.0 | 静态检查，alicloud 规则集 0.1.0 |
| Checkov | 3.4.14 | 安全基线扫描 |
| Node.js | 22.14.0（CI 固定，`engines: >=22 <23`；本机验证用 26.13.1） | 测试、计划摘要与评论；零第三方 npm 依赖，lockfile 已提交 |
| Python | 3.11 | Checkov 与工作流静态检查 |
| Go | 1.23+ | 仅用于从源码构建 alicloud 规则集插件 |

安装 Python 依赖：`python -m pip install -r requirements-dev.txt`。

### TFLint alicloud 规则集插件

社区规则集 `rezNetDevOps/tflint-ruleset-alicloud` 尚无发布版本，需要从源码构建；安装后 `.tflint.hcl` 只写 `enabled = true`，不需要 `version` 与 `source`：

```bash
git clone https://github.com/rezNetDevOps/tflint-ruleset-alicloud.git
cd tflint-ruleset-alicloud
go build -o ~/.tflint.d/plugins/tflint-ruleset-alicloud .
```

Windows 下构建产物放到 `%USERPROFILE%\.tflint.d\plugins\tflint-ruleset-alicloud.exe`。成功时 `tflint --version` 输出 `ruleset.alicloud (0.1.0)`。

## 运行与测试

### 1. 格式检查

```bash
terraform fmt -check -recursive infra
```

预期退出码 0（`docs/checks/02-fmt-green.log`）。负向对照见 `demo/negative` 分支：多一个故意写坏的 `infra/envs/dev/demo-open-ingress.tf`，真实 Actions 上 fmt 作业退出码 3 并列出该文件（`docs/checks/16-actions-negative-fmt.log`、真实页面截图 `evidence/actions-checkov-failure.png`）。

### 2. 三环境初始化与校验

```bash
terraform -chdir=infra/envs/dev init -backend=false
terraform -chdir=infra/envs/dev validate
```

test 与 prod 用相同命令，三个环境都应输出 `Success! The configuration is valid.` 且退出码 0（`docs/checks/03-validate-dev.log`、`04-validate-test.log`、`05-validate-prod.log`、`23-command-audit.log`）。

### 3. TFLint

```bash
for dir in $(find infra -name '*.tf' -printf '%h\n' | sort -u); do
  tflint --chdir="$dir" --config="$PWD/.tflint.hcl" --format compact
done
```

预期无输出、退出码 0（`docs/checks/08-tflint.log`、`23-command-audit.log`）。负向对照把 `instance_type = "ecs.g7-large"` 放进 dev 环境，规则 `alicloud_instance_invalid_instance_type_format` 报错、退出码 1（`08-tflint-negative.log`）。

### 4. Checkov

```bash
checkov --config-file checkov.yaml
```

预期 `Failed checks: 0`、退出码 0（`07-checkov-green.log`、`23-command-audit.log`）。负向对照在 `demo/negative` 分支加入一条 `cidr_ip = "0.0.0.0/0"` 的 ingress 规则，真实 Actions 上 `CKV_ALI_SG_OPEN_INGRESS` 对 `alicloud_security_group_rule.open_demo` FAILED、退出码 1（`docs/checks/17-actions-negative-checkov.log`、真实页面截图 `evidence/actions-checkov-failure.png` 与 `evidence/actions-checkov-job.png`）。

### 5. 单元测试

```bash
node --test
```

预期 12 个用例全部通过、退出码 0（`docs/checks/25-sticky-e2e.log`）。8 个单元用例覆盖计划计数、标记唯一、评论不含属性值、密钥样式文本清理、缺少 token 时拒绝请求，并用含密码/CIDR/安全组 IP 列表/连接串的 plan fixture 断言摘要里这些值一个都不出现；1 个端到端用例起一个本地 `node:http` mock GitHub API（不联网），驱动真实 CLI 两次：第一次创建 1 条评论，第二次改内容后仍然只有 1 条、id 与 `created_at` 不变、`updated_at` 前进、标记恰好一次，最后把生成的评论正文交给 `scan-comment.mjs` 断言 0 命中。

### 6. 一条命令离线复现 AC1 与 AC2

```bash
node scripts/reproduce-negative.mjs
```

脚本把仓库复制到系统临时目录，写入一个格式错误且入站规则开放到任意源的负向文件，断言 `terraform fmt -check -recursive` 非零、`checkov` 非零且输出含 `CKV_ALI_SG_OPEN_INGRESS` 与失败资源，再在干净副本上断言两者都为 0；全部成立才退出 0，并逐条打印 EXIT 与命中行（`docs/checks/24-reproduce-negative.log`）。前置条件：Node 22.14.0（`engines` 已锁）、Terraform 1.9.8（PATH 或 `TERRAFORM_BIN`）、Checkov 3.4.x（PATH 或 `CHECKOV_BIN`）。缺工具时脚本打印明确的「[MISSING]」提示并以 EXIT=2 结束（`docs/checks/26-prerequisites.log`）。

### 7. 计划摘要与评论干跑

```bash
terraform -chdir=infra/envs/dev plan -out=tfplan
terraform -chdir=infra/envs/dev show -json tfplan > plan.json
node scripts/plan-summary.mjs --plan plan.json --environment dev --out plan-summary.json
node scripts/sticky-comment.mjs --summary plan-summary.json --dry-run
```

`plan-summary.mjs` 只读取 `resource_changes[].address` 与 `change.actions`，不读取任何属性值；`--dry-run` 只打印评论正文（`10-sticky-dryrun.log`、`23-command-audit.log`）。

### 8. 真实 PR 上的评论生命周期（同一作业，无旁路工作流）

`infra-ci.yml` 的 `plan-dev` 作业只在 PR 上运行，并在作业内部判断凭据：

- 配了 GitHub Environment `dev` 的 `ALICLOUD_ACCESS_KEY` / `ALICLOUD_SECRET_KEY`：跑真实云端计划（只读 RAM 凭据，不写云端）。
- 没配 secrets：运行时生成一次性凭据值（`plan-only-...`）、加 `-refresh=false`、空 state、无 data source，做离线计划；step summary 里明确写“本次为离线计划”以及“离线模式仅验证 plan→摘要→单条评论链路；state 为空，因此计划为全量创建，不代表线上资源差异”。本仓库没有云端账号，因此线上只展示离线模式，同一作业支持真跑。

两种模式共用同一份 `scripts/plan-summary.mjs` 与 `scripts/sticky-comment.mjs`，评论由 `plan-dev` 自己创建或更新：

1. run `48852790555`（2026-12-11T18:56:50Z）：评论被删除后，本次运行新建评论 id `7631351752`，摘要 12 个新增资源（`docs/checks/20-actions-pr-plan-comment.log`）。
2. run `48853579321`（2026-12-11T19:01:05Z）：同一 PR 再推一次，评论 id 不变、`created_at` 不变、`updated_at` 前进，`comments_total=1`（`docs/checks/21-pr-comment-api.log`）。
3. run `48849561057`（18:39:01Z）也更新了同一条评论，说明“已存在则更新”的路径同样在真实链路上成立。
4. `scripts/scan-comment.mjs` 扫描真实评论正文：标记唯一、无 40 位哈希、无密码/密钥/连接串字样（`docs/checks/14-comment-content-scan.log`）。

## CI 流水线设计

`infra-ci.yml` 在 `push` 与 `pull_request` 上触发，路径过滤为 `infra/**` 以及工作流、TFLint、Checkov、策略、脚本和测试文件。

| 作业 | 内容 |
| --- | --- |
| terraform-fmt | `terraform fmt -check -recursive infra` |
| terraform-validate | 矩阵 dev / test / prod，各自 `init -backend=false` + `validate` |
| tflint | 从源码构建 alicloud 规则集插件后逐目录运行 TFLint |
| checkov | 使用 `checkov.yaml`，HIGH 项失败 |
| comment-scripts | `node --test`（Node 22，已固定 setup-node 版本） |
| plan-dev | 只在 PR 上运行、只针对 dev；凭据优先取 Environment `dev` 的 secrets，缺失时降级为离线计划；生成计划摘要并 upsert 唯一评论 |

权限最小化：顶层只有 `contents: read`；仅 `plan-dev` 作业用作业级 `permissions` 加 `pull-requests: write`，其余作业没有任何写权限，`check-workflow.py` 会断言这一点。所有第三方 action 都用完整 commit SHA 固定，版本见工作流行内注释。流水线不执行 `terraform apply`，prod 不参与 plan。

### plan 用 RAM 子账号的最小权限

`policies/ci-plan-ram-policy.json` 只授予 `vpc/ecs/oss/rds/slb/ram` 的 `Describe*`、`List*`、`Get*` 与 `sts:GetCallerIdentity`，没有任何 `Create/Update/Delete`：plan 读取远端状态和属性只需要读权限，写权限不在 plan 的授权范围内。`scripts/check-workflow.py` 会断言该策略存在且不含写动作（`docs/checks/12-workflow-static.log`，33 项断言）。

### sticky 评论逻辑

评论正文第一行是固定标记 `<!-- infra-ci:terraform-plan-summary -->`。`sticky-comment.mjs` 先列出该 PR 的全部评论，找到带标记的第一条：没有则创建，有则 `PATCH` 原评论；历史运行留下多条时删除多余条目，最终只保留一条。单元测试用注入的假 GitHub API 验证“首次创建 → 二次更新同一条 → 重复收敛为一条”，真实 PR 上的表现见 `docs/checks/20-actions-pr-plan-comment.log`、`21-pr-comment-api.log`。

## 验收自测

| AC | 操作 | 预期 | 实测（真实 Actions / 真实 PR） | 证据 |
| --- | --- | --- | --- | --- |
| 1 格式错误使 fmt 失败 | 本地 `node scripts/reproduce-negative.mjs`；或 `demo/negative` 分支多一个写坏的 `.tf` 后推送到真实仓库 | 非零退出并列出文件 | run `48851350984`：作业 `terraform fmt` failure，退出码 3，输出 `infra/envs/dev/demo-open-ingress.tf`；main run `48849180001` 同作业 success | `16-actions-negative-fmt.log`、`15-actions-main-run.log`、`evidence/actions-checkov-failure.png` |
| 2 0.0.0.0/0 入站使 checkov 失败 | 同一条 `node scripts/reproduce-negative.mjs`；或 `demo/negative` 分支加入 `cidr_ip = "0.0.0.0/0"` 的 ingress | 非零退出且安全组策略命中 | run `48851350984`：作业 `checkov (high severity)` failure，`CKV_ALI_SG_OPEN_INGRESS` 对 `alicloud_security_group_rule.open_demo` FAILED（Failed checks: 1），运行页注释原文可见 | `17-actions-negative-checkov.log`、`evidence/actions-checkov-failure.png`、`evidence/actions-checkov-job.png` |
| 3 同一 PR 只维护一条计划评论 | 打开 PR #1，再向同一分支推送 | 只一条评论，后续推送更新而非新增 | 评论 `7631351752`：18:56:50 创建、19:01:05 原地更新，`comments_total=1`、`duplicate=0`；另一次 run `48849561057` 也更新同一条 | `20-actions-pr-plan-comment.log`、`21-pr-comment-api.log`、`evidence/actions-pr-comment.png`、`evidence/actions-pr-plan-run.png` |
| 4 评论不含密码/密钥/连接串 | 扫描真实评论正文 | 不出现这些值 | 19 项扫描全 PASS：无 password/secret/access_key/连接串前缀、标记唯一、无 40 位哈希 | `14-comment-content-scan.log`、`evidence/pr-comment-body.md` |

负向对照的隔离性：`demo/negative` 分支上只有 fmt 与 checkov 两个作业变红，validate×3、tflint、comment-scripts 仍为绿（`docs/checks/18-actions-negative-jobs.log`），说明红灯来自这两道门禁本身。

## 证据索引

| 文件 | 内容 |
| --- | --- |
| `docs/checks/00-pipeline-summary.txt` | 全部命令与退出码一览 |
| `docs/checks/01..08` | 本地 fmt / validate / checkov / tflint 的正负向日志 |
| `docs/checks/09-unit-tests.log` | 早期 10 个 Node 用例的快照（当前 11 个，见 25） |
| `docs/checks/10-sticky-dryrun.log` | 真实计划摘要 + 两次干跑（正文一致） |
| `docs/checks/11-png-headers.log` | PNG 文件头校验（签名/宽高/字节数，5 张） |
| `docs/checks/12-workflow-static.log` | 工作流静态检查 33 项 |
| `docs/checks/24-reproduce-negative.log` | 离线复现 AC1+AC2 的完整输出（5/5 断言，EXIT=0） |
| `docs/checks/25-sticky-e2e.log` | 端到端 + 敏感属性删除测试输出（12/12，EXIT=0） |
| `docs/checks/26-prerequisites.log` | 工具版本，以及缺少 terraform / checkov 时的明确报错与非零退出（EXIT=2） |
| `docs/checks/14-comment-content-scan.log` | 真实评论正文的 19 项内容扫描 |
| `docs/checks/15-actions-main-run.log` | main 真实 Actions 全绿（run 48849180001） |
| `docs/checks/16-actions-negative-fmt.log` | 真实 Actions 上 fmt 失败（run 48851350984） |
| `docs/checks/17-actions-negative-checkov.log` | 真实 Actions 上 checkov 命中 0.0.0.0/0 入站，含作业日志原文 |
| `docs/checks/18-actions-negative-jobs.log` | 负向对照的完整 job 结果（只有两道门禁红） |
| `docs/checks/19-actions-pr-infra-ci.log` | PR 上主流水线 8 个作业全绿（plan-dev 离线模式） |
| `docs/checks/20-actions-pr-plan-comment.log`、`21-pr-comment-api.log` | 评论创建与原地更新的真实结果 |
| `docs/checks/22-anonymous-access.log` | 无令牌匿名读取实测 |
| `docs/checks/23-command-audit.log` | 干净副本里逐条命令实测（命令 + EXIT） |
| `evidence/actions-*.png` | 真实浏览器（headless Microsoft Edge，1920 宽视口）访问公开 GitHub Actions / PR 页面后的截图，未加工 |

## 已知限制

1. **没有 dev secrets 时 plan 是离线计划**：`plan-dev` 需要 GitHub Environment `dev` 的云凭据；本演示仓库未配置 secrets，所以 PR 上跑的是离线计划（运行时临时凭据 + `-refresh=false`）。该模式仅验证 plan → 摘要 → 单条评论这条链路；state 为空，因此计划为全量创建，不代表线上资源差异。摘要与评论逻辑与真实云端计划完全一致，但“真实云端计划”这条分支只在 CI 逻辑里存在，本仓库没有可证明它的运行记录。
2. **本机直连 github.com 不稳定**：部分时刻页面与 git 协议超时，所以证据由 API 日志与页面截图分别抓取；截图时间与 run 时间略有差异，文件名与 run id 一一对应。
3. **prod 只做 validate**：按需求 prod 不参与 plan，也不执行 apply。
