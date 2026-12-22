# 会员空间平台 · 前端 CI（工作台 + 微信小程序）

一个**能跑起来的最小前端 CI**：两个作业（`web` / `miniprogram`）分别构建 React + TypeScript + TDesign 工作台与微信原生 + TypeScript 小程序，lint / typecheck / test / build / 体积阈值 / appid 占位值检查全部在 GitHub Actions 上真跑过，正例与三个反例的运行记录见下文「CI 证据」。

> 全部数据为虚构测试数据，不含任何真实企业或个人身份信息，也不含客户名称。

## 仓库结构

```
.github/workflows/frontend-ci.yml   # 流水线本体
scripts/ci/path-filter.mjs          # 作业级路径过滤（git diff，不用 PR API）
web/                                # 工作台示例工程（Vite + React18 + TS + TDesign）
  src/App.tsx, src/pages/Workbench.tsx, src/lib/members.ts
  tests/                            # Vitest：业务规则 + 页面交互 + 流水线契约 + 体积口径
  scripts/check-bundle-size.mjs     # 构建体积统计与阈值门禁（命令行外壳）
  scripts/lib/bundle-size.mjs       # 体积口径的纯逻辑（主图/去重/CSS 分表/边界），有单测
miniprogram/                        # 小程序示例工程（微信原生 + TS + TDesign 小程序组件）
  pages/index/index.{ts,json,wxml,wxss}
  services/members.ts               # 会员列表接口桩（后续工单替换）
  scripts/check-appid.mjs           # appid 占位值检查
docs/ci-evidence/                   # 成功与失败运行截图
```

## 本地复跑

工作台（Node 20 / pnpm 9.15.4，仓库内锁了 `pnpm-lock.yaml`）：

```bash
cd web
pnpm install --frozen-lockfile
pnpm lint          # ESLint
pnpm typecheck     # tsc --noEmit
pnpm test --run    # Vitest（CI 里写作 pnpm run test --run，见下方说明）
pnpm build         # Vite → dist/
node scripts/check-bundle-size.mjs            # 体积门禁，默认 800 KB
BUNDLE_MAX_KB=200 node scripts/check-bundle-size.mjs   # 故意压低阈值 → 退出码 1
```

小程序：

```bash
cd miniprogram
pnpm install --frozen-lockfile
pnpm typecheck     # tsc --noEmit
pnpm lint          # ESLint
node scripts/check-appid.mjs                  # appid 必须是占位值
```

> `pnpm test --run` 是任务要求里写的命令；pnpm 9 的简写形式会把 `--run` 当成 pnpm 自己的选项而报
> `Unknown option: 'run'`，所以流水线里写等价形式 `pnpm run test --run`（参数转交给 vitest）。

用微信开发者工具打开 `miniprogram/`：先「工具 → 构建 npm」把 `tdesign-miniprogram` 编进 `miniprogram_npm/`，再编译预览。

## 流水线说明

**触发条件.** `pull_request` 仅在 `web/**`、`miniprogram/**`、`scripts/ci/**`、`.github/workflows/**` 变更时触发；`push: main` 复跑主干；`workflow_dispatch` 手工复跑。PR 里再用 `scripts/ci/path-filter.mjs` 做一次**作业级**过滤（`web/**` 与 `miniprogram/**` 各算各的），所以「只改 web」不会白跑小程序作业，反之亦然；流水线自身或 `scripts/ci/` 变更时两个作业都跑——这就是 PR 侧写 `.github/workflows/**` 而不是单指本文件的原因：粗过滤与作业级过滤的口径必须一致，否则「改了同目录的另一个 workflow」会被判成该跑、却根本没触发。

**并发控制.** `concurrency.group = frontend-ci-<workflow>-<github.ref>` + `cancel-in-progress: true`：同一分支/PR 有新提交时立刻取消旧运行，既省额度，也避免旧运行的绿色结论盖住新提交。

**缓存.** `actions/setup-node` 的 `cache: pnpm` 按各自 `pnpm-lock.yaml`（`web/pnpm-lock.yaml`、`miniprogram/pnpm-lock.yaml`）缓存 pnpm store；安装一律 `--frozen-lockfile`，锁文件与 `package.json` 不一致时直接失败而不是偷偷升级。

**失败重试.** 只重试**网络型**依赖拉取（`pnpm install` 最多 3 次，10s/20s 退避）：脚本按 `ECONNRESET` / `ETIMEDOUT` / `EAI_AGAIN` / `ENOTFOUND` / `503` / `429` 等错误特征分流，命中才重试；**锁文件不一致、依赖 404 这类确定性失败第一次就 `exit 1`**，不浪费 30 秒也不掩盖真问题。lint / typecheck / test / build / 体积检查 / appid 检查这类确定性步骤**一次都不重试**。作业另有 `timeout-minutes`（web 25、miniprogram 20、path filter 5），挂死不会一直占 runner。

**权限最小化.** `permissions: { contents: read }`，全程不引用 `secrets`、不发包、不评论 PR、不写 issue；checkout 带 `persist-credentials: false`，避免后续步骤拿到可写 token。第三方 action 一律固定到 40 位提交 SHA（`actions/checkout@11bd719…` v4.2.2、`pnpm/action-setup@a7487c7…` v4.1.0、`actions/setup-node@49933ea…` v4.4.0、`actions/upload-artifact@ea165f8…` v4.6.2）。

**日志卫生.** 没有 `printenv` / `env` / `set -x`，没有 `toJSON(secrets)`；任何脚本都不 dump `process.env`。env 只在真正需要的那一步声明：`changes` 作业 4 个 commit SHA（公开值）、`web` 作业 1 个 `BUNDLE_MAX_KB`、小程序作业 0 个。`web/tests/workflow-contract.test.ts` 把这些规则做成了测试（权限、SHA 固定、并发、步骤顺序、env 白名单、无 secrets），改坏 YAML 时 `pnpm test` 先红。

**产物.** `web/dist` 以 artifact `web-dist` 上传，`retention-days: 7`，`if: always()` 保证体积门禁失败时也能把构建产物和 `bundle-report.txt` 取下来复盘；`include-hidden-files: true` 是为了带上 `dist/.vite/manifest.json`。

## 体积阈值调整（BUNDLE_MAX_KB）

- **定义.** 主包 = Vite manifest 里 `isEntry` 的入口加上它的**静态 import 图**，也就是首屏必然下载并解析的 JS；懒加载 chunk 不计入（否则「拆包」会被误当成「变瘦」）。单位 KB = 1024 B，比较的是**原始字节**（非 gzip）。同一输出文件被 manifest 里多个 key 登记时（`index.html` 与 `src/main.tsx` 很常见），按文件路径**去重后再求和**，不会重复累加。
- **边界规则.** 主包原始字节**严格大于** `BUNDLE_MAX_KB × 1024` 才失败；**刚好等于上限算通过**（工单原文是「主包超过 `BUNDLE_MAX_KB` 时失败」）。这条边界与默认值一起由 `web/tests/bundle-size.test.ts` 锁定。
- **默认值.** 800。`web/scripts/lib/bundle-size.mjs` 的 `DEFAULT_MAX_KB` 与环境变量缺省都取 800；流水线里 `BUNDLE_MAX_KB` 只出现在体积检查那一步的 `env` 上。
- **怎么调.** 改 `.github/workflows/frontend-ci.yml` 里该步骤的 `BUNDLE_MAX_KB` 值，或本地 `BUNDLE_MAX_KB=1200 node scripts/check-bundle-size.mjs` 先试算；要长期放宽/收紧就改这一个数字，别去改脚本。
- **超限行为.** 作业失败，并在日志、`GITHUB_STEP_SUMMARY`、`dist/bundle-report.txt` 三处打印实际体积、gzip 体积、每个 chunk 的体积与超出量。
- **当前实测.** 主包 238.0 KB（243,689 B，gzip 79,276 B ≈ 77.4 KB），占阈值 29.7%。CSS **83.7 KB（85,718 B）**在报告的「样式与静态资源（不计入主包）」表里单列，但**不计入**主包（它是渲染阻塞资源，和 JS 的解析执行成本不是一回事；若团队要把 CSS 算进去，把 `web/scripts/lib/bundle-size.mjs` 里 `styleFiles` 并进主包即可）。注意 Vite 控制台打印的是十进制 kB（`85.72 kB` 就是 85,718 B），本脚本统一按 1024 换算，两处数字不要混着看。

## appid 约定（发布流程注入）

仓库里 `miniprogram/project.config.json` 的 `appid` 必须是占位值：`wx0000000000000000` 或 `touristappid`（白名单见 `miniprogram/scripts/check-appid.mjs`）。`miniprogram` 作业的最后一步会校验；一旦出现形如真实 appid 的值（`wx` + 16 位十六进制）就失败。真实 appid 只允许在发布流程里注入（例如发布任务用 `secrets.WX_APPID` 覆写 `project.config.json` 的副本），不进仓库。

同时拒绝 `project.private.config.json` 携带 `appid`：微信开发者工具会用私有配置覆盖 `project.config.json`，那等于绕过检查。该文件已在 `.gitignore` 里。

## 与其它工单的对接点

- 会员列表：`web/src/lib/members.ts` 的 `MOCK_MEMBERS`、`miniprogram/services/members.ts` 的 `fetchMembers()` 是接口桩。接会员数据中台时只替换这两处（保持返回结构 `id/name/industry/siteName/tier/receivableCents`），页面与测试不动。
- 登录与权限：本单不涉及，工作台示例不请求任何后端。

## CI 证据

| 场景 | 运行 | 结论 |
| --- | --- | --- |
| PR[#1](https://github.com/laisy25/clawhunt-3162-frontend-ci/pull/1) 正例（两个作业都跑） | [runs/49124332618](https://github.com/laisy25/clawhunt-3162-frontend-ci/actions/runs/49124332618) | success（path filter 13s / web 33s / miniprogram 16s；notice「主包 238.1 KB 未超过上限 800 KB」） |
| PR[#2](https://github.com/laisy25/clawhunt-3162-frontend-ci/pull/2) 类型错误 | [runs/49124338344](https://github.com/laisy25/clawhunt-3162-frontend-ci/actions/runs/49124338344) | failure 于 `Typecheck (tsc --noEmit)`：`Type 'number' is not assignable to type 'string'`（exit code 2） |
| PR[#3](https://github.com/laisy25/clawhunt-3162-frontend-ci/pull/3) 主包超限 | [runs/49124344742](https://github.com/laisy25/clawhunt-3162-frontend-ci/actions/runs/49124344742) | failure 于 `Bundle size check`：`主包 1475.0 KB (1510414 B) 超过上限 800 KB，超出 675.0 KB` |
| PR[#4](https://github.com/laisy25/clawhunt-3162-frontend-ci/pull/4) appid 非占位 | [runs/49124351551](https://github.com/laisy25/clawhunt-3162-frontend-ci/actions/runs/49124351551) | failure 于 `appid must be placeholder`（web 作业按路径过滤跳过，0s） |
| main 推送 | [runs/49124271468](https://github.com/laisy25/clawhunt-3162-frontend-ci/actions/runs/49124271468) | success（两个作业都跑） |

截图（`docs/ci-evidence/`，均为公开仓库的运行页，未登录可直接打开）：

- `01-pr1-all-green.png` —— 两个作业同时绿 + 体积 notice + artifact
- `02-pr2-typecheck-fail.png` —— 红在 `Typecheck (tsc --noEmit)`，注解给出 TS 报错
- `03-pr3-bundle-size-fail.png` —— 红在 `Bundle size check`，注解给出实际体积
- `04-pr4-appid-fail.png` —— 红在 `appid must be placeholder`，web 作业 skipped
- `05-main-push-all-green.png` —— main 推送复跑成功

原始日志（`gh run view <id> --log`）见交付目录的 `evidence/ci-run-*.log`。

> 表里的体积数字是各自那次运行的实测值，会随源码变动：PR#1 那次的 head 是更早的提交，日志为
> 238.1 KB（243,797 B）；最终提交为 238.0 KB（243,689 B）。差的只是源码差异，不是统计口径。

## 路径过滤的判定边界

- `pull_request`：用 `git diff <base>...<head>`（三点）只算 PR 自己引入的改动；`base`/`head` 缺失或全零时视为「无法判定 → 两个作业都跑」。
- `push`：用 `git diff <before>..<after>`；新分支（`before` 全零）同样回退为「都跑」。
- **基线提交已不在历史里时**（force-push、`before` 被 GC、PR 的 base 没被 fetch 下来）`git diff` 会报错。脚本捕获后打一条 warning 并回退为「两个作业都跑」，绝不会让路径过滤本身把流水线搞红——过滤只该决定「跳过谁」，不该决定「失败」。
- `workflow_dispatch`：不判定，两个作业都跑。

## 已知限制

- 示例工程的体积（238 KB）远低于阈值，因此「超限失败」必须靠 `demo/fail-bundle-size` 分支（引入 1.2 MB 不可压缩模块）或压低 `BUNDLE_MAX_KB` 来演示；这只是演示手法，不代表真实业务包体积。
- `tdesign-miniprogram` 的组件解析依赖微信开发者工具的「构建 npm」，CI 只做类型检查、ESLint 与配置校验，不跑微信模拟器（无头环境跑不了）。
- GitHub 会在每个步骤日志头部渲染该步骤可见的 env（含 pnpm/action-setup 注入的 `PNPM_HOME`），这是平台行为；我们保证的是自己**不主动 dump env**，且声明的 env 只有公开的 commit SHA 与非敏感阈值。
- Actions 自身运行时已被 GitHub 迁到 Node 24，因此运行日志里会有 `Node.js 20 is deprecated` 的提示；工程工具链仍是 Node 20（`actions/setup-node` 的 `node-version: '20'`）。
