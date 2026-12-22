# 会员空间平台 · 前端 CI（工单 S2-INFRA-013）

一个可直接跑通的 GitHub Actions 前端 CI 示例仓库：两个作业、两个最小示例工程（React + TypeScript + TDesign 工作台，微信原生 + TypeScript + TDesign 小程序），五次真实运行证据（1 次成功、3 次按预期失败、1 次路径过滤负向验证）。

## 目录

```
.github/workflows/frontend-ci.yml   # 唯一工作流：web / miniprogram 两个作业
web/                                # 工作台示例工程（React 18 + TypeScript + TDesign + Vite + Vitest）
  src/App.tsx                       # 一个页面：KPI 卡片 + 会员列表 + 搜索
  src/lib/workbench.ts              # 纯逻辑（筛选、KPI 汇总、续费文案），未来替换为接口数据
  scripts/check-bundle-size.mjs     # 主包体积门禁：逐个打印 chunk，超 BUNDLE_MAX_KB 失败
miniprogram/                        # 小程序示例工程（微信原生 + TypeScript + TDesign 小程序组件）
  pages/index/                      # 一个页面：会员列表 + 搜索 + 刷新
  scripts/check-appid.mjs           # appid 占位校验：非占位值直接失败
  project.config.json               # appid 固定为占位值 wx0000000000000000
tests/                              # pytest：工作流契约、门禁脚本、本机等价复跑、CI 运行证据
evidence/                           # tests.txt、ci-runs.json、运行日志、运行截图
tools/collect-ci-evidence.py        # 用 gh CLI 采集运行结论与关键日志，生成 ci-runs.json
```

## 工作流做了什么

| 作业 | 触发路径 | 步骤（按序） | 失败条件 |
|---|---|---|---|
| `web` | `web/**`、工作流文件本身 | 安装依赖 → `pnpm lint`（ESLint）→ `pnpm typecheck`（tsc --noEmit）→ `pnpm run test --run`（Vitest）→ `pnpm build`（Vite）→ 主包体积门禁 → 上传 `web/dist` artifact | ESLint 报错、tsc 报错、用例失败、构建失败、主包超过 `BUNDLE_MAX_KB`、artifact 为空 |
| `miniprogram` | `miniprogram/**`、工作流文件本身 | 安装依赖 → `pnpm typecheck`（tsc --noEmit）→ `pnpm lint`（ESLint）→ appid 占位校验 | TS 报错、ESLint 报错、`project.config.json` 的 appid 不是占位值 |

其他约束：

- `permissions: contents: read`，工作流与两个作业都不额外放开权限。
- 第三方 action 全部固定到 40 位提交 SHA（`actions/checkout`、`pnpm/action-setup`、`actions/setup-node`、`actions/upload-artifact`），升级方法见下文。
- `concurrency.group: frontend-ci-${{ github.ref }}` + `cancel-in-progress: true`：同分支新提交取消旧运行。
- 路径过滤按作业生效：每个作业先跑「路径过滤」步骤，用 `git diff` 判断本作业目录是否有变更，后续步骤用 `if: steps.filter.outputs.changed == 'true'` 门控。没有相关变更时作业绿、步骤跳过，不会因为无关改动误报失败。
- 日志里不打印环境变量：不调用 `printenv`、`env`、`set -x`，不 `cat .env`，也不把 `secrets` 回显到日志；门禁脚本只打印体积数字与 appid 是否占位。

### 锁定版本

| action | 固定 SHA | 版本 |
|---|---|---|
| `actions/checkout` | `11d5960a326750d5838078e36cf38b85af677262` | v4.2.2 |
| `pnpm/action-setup` | `b906affcce14559ad1aafd4ab0e942779e9f58b1` | v4.1.0 |
| `actions/setup-node` | `49933ea5288caeca8642d1e84afbd3f7d6820020` | v4.1.0 |
| `actions/upload-artifact` | `ea165f8d65b6e75b540449e92b4886f43607fa02` | v4.6.2 |

## 本地复跑

```bash
# 工作台：Lint / Typecheck / 单测 / 构建 / 体积门禁
cd web
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm run test --run
pnpm build
pnpm bundle:check              # 等价于 node scripts/check-bundle-size.mjs dist

# 小程序：Typecheck / Lint / appid 占位校验
cd ../miniprogram
pnpm install --frozen-lockfile
pnpm typecheck
pnpm lint
pnpm check:appid

# 工作流契约 + 门禁脚本 + 真实运行证据
cd ..
python -m pytest
```

说明：CI 里的 Vitest 步骤写成 `pnpm run test --run`。`pnpm test --run` 会被 pnpm 自己当成 `--run` 选项而直接报 `ERROR Unknown option: 'run'`（pnpm 9/10 均如此，本仓库实测），`pnpm run test --run` 才是把 `--run` 透传给 vitest 的等价写法。

脚本与命令的对应关系：`pnpm typecheck` = `tsc --noEmit`，`pnpm lint` = `eslint .`，`pnpm build` = `vite build`，`pnpm test --run` = `vitest --run`，`pnpm bundle:check` = `node scripts/check-bundle-size.mjs dist`，`pnpm check:appid` = `node scripts/check-appid.mjs`。

## 调整主包体积阈值

阈值来自工作流变量 `BUNDLE_MAX_KB`，默认 800（KB）：

```yaml
env:
  BUNDLE_MAX_KB: ${{ github.event.inputs.bundle_max_kb || '800' }}
```

三种调整方式：

1. 长期调整：改 `.github/workflows/frontend-ci.yml` 里 `web` 作业 `env.BUNDLE_MAX_KB` 的默认值 `'800'`（提交后即生效）。
2. 单次验证：`gh workflow run frontend-ci.yml --ref main -f bundle_max_kb=100`，只影响这一次运行。
3. 门禁脚本也可单独跑：`BUNDLE_MAX_KB=600 node web/scripts/check-bundle-size.mjs web/dist`。

「主包」= `dist/index.html` 首屏引用的全部 JS + CSS 之和（未压缩体积，和 Vite 构建输出一致）；脚本同时降序列出全部产物，便于定位哪个 chunk 变大。超过阈值时输出示例：

```
::error::主包体积 296.0 KB 超过阈值 100 KB
实际体积：296.0 KB（阈值 100 KB，超出 196.0 KB）
```

## appid 只从发布流程注入

仓库内 `miniprogram/project.config.json` 的 `appid` 必须是占位值 `wx0000000000000000`。真实 appid 不落仓库：发布流程（`release-miniprogram`，另行立项）在构建时用 `wx0000000000000000` → 真实值的替换步骤写入临时产物，再上传微信后台。`pnpm check:appid` 只要发现非占位值就退出码 1，并打印检测到的值。

## 故意制造失败（复现验收项 2/3/4）

```bash
# 验收项 2：类型错误 → web 作业在 Typecheck 步骤失败
git checkout -b demo/type-error && echo "export const bad: number = 'three';" > web/src/bad-type.ts
git commit -am "demo: inject type error" && git push -u origin demo/type-error
gh workflow run frontend-ci.yml --ref demo/type-error

# 验收项 3：主包超阈值 → web 作业在体积门禁失败并打印实际体积
gh workflow run frontend-ci.yml --ref main -f bundle_max_kb=100

# 验收项 4：非占位 appid → miniprogram 作业在 appid 校验步骤失败
git checkout -b demo/appid-real && sed -i 's/wx0000000000000000/wx1234567890abcdef/' miniprogram/project.config.json
git commit -am "demo: real appid in repo" && git push -u origin demo/appid-real
gh workflow run frontend-ci.yml --ref demo/appid-real
```

## 真实运行证据

仓库：https://github.com/laisy25/clawhunt-3162（公开）· PR：https://github.com/laisy25/clawhunt-3162/pull/1（已合并）

| 场景 | 运行 | 结论 | 关键步骤 |
|---|---|---|---|
| PR 上两个作业均通过（验收 1） | [run 47528678425](https://github.com/laisy25/clawhunt-3162/actions/runs/47528678425) | success | web 38s 全绿；miniprogram 15s 全绿 |
| 注入类型错误（验收 2） | [run 47528911235](https://github.com/laisy25/clawhunt-3162/actions/runs/47528911235) | failure | web 停在 `Typecheck（tsc --noEmit）`：`src/bad-type.ts(2,14): error TS2322` |
| 主包超阈值（验收 3） | [run 47528950688](https://github.com/laisy25/clawhunt-3162/actions/runs/47528950688) | failure | web 停在 `主包体积门禁（BUNDLE_MAX_KB）`：`实际体积：296.0 KB（阈值 100 KB，超出 196.0 KB）` |
| 非占位 appid（验收 4） | [run 47528940236](https://github.com/laisy25/clawhunt-3162/actions/runs/47528940236) | failure | miniprogram 停在 `appid 占位校验`：`检测到非占位 appid：wx1234567890abcdef` |
| 只改 web/ 的 PR（路径过滤负向验证） | [run 47530698359](https://github.com/laisy25/clawhunt-3162/actions/runs/47530698359) | success | web 跑满全绿；miniprogram 的 pnpm/setup-node/typecheck/lint/appid 步骤全部 skipped，作业仍 success |

配套截图在 `evidence/screenshots/`（10 张：每次运行的总览页 + 失败/成功作业的步骤页），逐次运行的日志摘录在 `evidence/ci-runs.json` 与 `evidence/logs/`。

![PR 运行两个作业全绿](evidence/screenshots/01-pr-success-run.png)

![web 作业步骤：Lint / Typecheck / Test / Build / 体积门禁全绿](evidence/screenshots/02-pr-success-web-job.png)

![类型错误时停在 Typecheck，报 TS2322](evidence/screenshots/04-type-error-web-job.png)

![主包超阈值时门禁失败并打印实际体积](evidence/screenshots/06-bundle-oversize-web-job.png)

![非占位 appid 时 miniprogram 停在 appid 校验](evidence/screenshots/08-appid-non-placeholder-miniprogram-job.png)

![只改 web/ 的 PR：miniprogram 作业步骤全部 skipped，作业仍成功](evidence/screenshots/09-web-only-path-filter-miniprogram-job.png)

> 透明记录：PR 第一次运行 [47528485903](https://github.com/laisy25/clawhunt-3162/actions/runs/47528485903) 是失败的。原因是路径过滤步骤继承了作业的 `working-directory: web`，`git diff -- web` 被解析成 `web/web`，两个作业都被判成「无变更」；而 setup-node 在安装步骤被跳过后仍尝试保存缓存，又把作业判成失败。修法见提交 `4734f7e`：过滤步骤显式 `working-directory: .`，并把 pnpm / setup-node 也一起纳入 `if` 门控。此后 PR 运行 47528678425 两个作业全绿。

本地证据：`evidence/tests.txt`（8 条真实命令 + `python -m pytest` 末行 `45 passed`）。

## 循环验证：任意输入、答案可复算

`tests/test_gates.py` 末尾两组参数化用例不写死期望值：

- 体积门禁：用例在 `tmp_path` 里按字节造 `dist`（1 字节、420 KiB、恰好 800 KiB、801 KiB），期望值由输入独立算出——`首屏合计 = Σ字节 ÷ 1024`（保留 1 位小数）、`退出码 1 ⇔ Σ字节 > BUNDLE_MAX_KB × 1024`。801 KiB 这一条同时断言 stderr 出现 `实际体积：801.0 KB`。
- appid 门禁：占位值 `wx0000000000000000` 通过（退出码 0），`wx1234567890abcdef`、`wxffffffffffffffff`、少一位的 `wx000000000000000` 全部退出码 1 且回显检测到的值。

换任意体积或任意 appid 重跑，预期输出都能自己算出来，不必相信脚本自报的数字：

```bash
python -m pytest -k loops_over_any -q      # 8 passed
```

## 升级固定 SHA

```bash
gh api repos/actions/checkout/git/ref/tags/v4 --jq '.object.sha'
gh api repos/actions/setup-node/git/ref/tags/v4 --jq '.object.sha'
gh api repos/pnpm/action-setup/git/ref/tags/v4 --jq '.object.sha'
gh api repos/actions/upload-artifact/git/ref/tags/v4 --jq '.object.sha'
```

把输出替换到 `uses:` 后面，并在同一行注释版本号。tag 若指向 annotated tag，需要再用 `gh api repos/<owner>/<repo>/git/tags/<sha> --jq '.object.sha'` 解引用到 commit。

## 对接点与边界

- 工作台数据：`web/src/lib/workbench.ts` 里的 `MEMBERS` 是虚构测试数据；接会员数据中台时替换为 API 客户端即可，页面与门禁无需改动。
- 小程序接口基址：`miniprogram/app.ts` 的 `globalData.apiBaseUrl` 留空，由发布流程注入；仓库不写死环境地址。
- 本单不含：真实腾讯云/微信开发者工具登录态、小程序上传发布、CDN 部署、监控告警。CI 只在 GitHub Actions 上构建与校验。
- 仅使用虚构会员企业，不出现客户名称与真实个人信息。
