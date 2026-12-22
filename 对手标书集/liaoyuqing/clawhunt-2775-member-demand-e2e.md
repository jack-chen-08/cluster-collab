# 会员空间平台 · 闭环三：员工代发需求到审核上架的端到端用例

订单 **S4-E2E-016** 的可运行实现与测试工程。后端用 FastAPI 提供联调所需的 mock 接口，前端是最小工作台页面 + 小程序需求广场所需的数据视图，测试用 **Playwright + pytest** 覆盖「会员经理代会员发布需求 → 提交审核 → 运营主管审核通过 / 驳回 → 小程序需求广场可见性」整条链路。

工程内所有企业、人名、账号、手机号、微信号均为虚构测试数据，不含任何真实企业或个人信息，也不含客户名称。

## 一、技术栈

| 层 | 选型 | 说明 |
| --- | --- | --- |
| 接口 | Python 3.11 · FastAPI · Pydantic v2 | 需求增删改查、提交、审核、通知、小程序广场查询 |
| 页面 | Jinja2 模板 + 原生 JavaScript | 代发表单、需求详情、审核列表、需求广场四个页面 |
| 测试 | pytest 8 · Playwright（Chromium） | 页面真实点击 + 接口断言 + 截图取证 |
| 存储 | 进程内带锁仓库 | 端到端联调用例的可控替身，重启即清空 |

## 二、目录结构

```
app/
  main.py            FastAPI 应用工厂、接口与页面路由
  service.py         需求仓库、状态机、审核记录与通知
  policy.py          状态流转、可见范围、敏感信息三类规则（反向对照的注入点）
  templates/         四个工作台页面
tests/
  conftest.py        拉起本地服务、准备 HTTP 客户端、用例间复位数据
  evidence.py        观察记录与截图落盘
  test_ac1_ac2_positive.py   AC1 状态链 + AC2 广场可见性
  test_ac3_sensitive.py      AC3 敏感信息拦截
  test_ac4_reject_resubmit.py AC4 驳回、通知、修改后再提交
  test_state_guards.py       状态机护栏（非法流转必须被拒）
scripts/
  run_all.py         一键复跑：全部用例 + 机读证据
  gen_evidence.py    观察记录 → 固定 5 列证据并自检
  negative_control.py 四项反向对照实验，注入缺陷 → 变红 → 还原 → 复绿
docs/checks/         截图、测试日志、机读证据、反向对照日志
```

## 三、环境与安装

需要 Python 3.11 及以上、可正常解析本机主机名的系统环境。

```bash
python -m pip install -r requirements.txt
python -m playwright install chromium
```

`requirements.txt` 锁定 fastapi 0.115.6 / uvicorn 0.34.0 / pytest 8.4.2 / pytest-playwright 0.10.0 / playwright 1.64.1。Chromium 已随 Playwright 缓存时，第二条命令会直接返回。

## 四、运行测试

在仓库根目录执行：

```bash
python -m pytest -v
```

用例会自行拉起一个 uvicorn 实例：绑定的主机地址由系统主机名解析得到，端口从空闲端口里取，因此工程里没有任何写死的地址与端口。跑完自动关闭。预期输出（本机实测）：

```
tests/test_ac1_ac2_positive.py::test_positive_flow_state_chain_and_mini_plaza[chromium] PASSED
tests/test_ac3_sensitive.py::test_sensitive_contact_blocked_in_form_and_api[chromium] PASSED
tests/test_ac4_reject_resubmit.py::test_reject_then_edit_then_resubmit[chromium] PASSED
tests/test_state_guards.py::test_illegal_transitions_are_rejected PASSED
4 passed
```

一键复跑全部流程（用例 + 证据汇总），退出码 0 表示全绿：

```bash
python scripts/run_all.py
```

只重算机读证据：

```bash
python scripts/gen_evidence.py
```

反向对照实验（会临时改坏 `app/policy.py`，跑完自动还原）：

```bash
python scripts/negative_control.py
```

## 五、逐条验收标准与证据

| AC | 验收口径 | 入口 | 实测结论 | 证据 |
| --- | --- | --- | --- | --- |
| AC1 | 状态流转与审核记录断言通过 | `/match/demands/new` → 提交 → `/match/demands/review` 审核通过 | `draft → pending_review → published` 依次成立，审核记录含审核人与意见 | `tests/test_ac1_ac2_positive.py`、`tests/test_state_guards.py`、`docs/checks/screenshots/ac1-*.png`、`docs/checks/ac-states.log` |
| AC2 | 上架需求能在小程序需求广场接口查到，仅员工可见的查不到 | `GET /api/mini/demands`、`/mini/demands` | 全体会员可见命中的上架需求返回；可见范围=仅员工的需求即使已上架也不返回、页面不展示 | `tests/test_ac1_ac2_positive.py`、`docs/checks/screenshots/ac2-*.png` |
| AC3 | 含联系方式的描述提交被拦截 | 代发表单、`POST /api/workbench/match/demands` | 手机号命中时页面红色提示「请删除后再提交」且不落库；微信号命中时接口返回 422 + `SENSITIVE_CONTENT`；无联系方式的正常描述放行 | `tests/test_ac3_sensitive.py`、`docs/checks/screenshots/ac3-08-sensitive-blocked.png` |
| AC4 | 驳回后修改再提交，状态回到 pending_review | 审核列表驳回 → 详情页修改 → 再次提交 | 驳回后 `rejected`，发布人收到含驳回原因的通知；修改后仍为 `rejected`；再次提交回到 `pending_review` 并进入审核列表 | `tests/test_ac4_reject_resubmit.py`、`docs/checks/screenshots/ac4-*.png` |

机器可读证据 `docs/checks/ac-states.log` 固定 5 列：`AC编号|状态项|期望值|实测值|证据文件`，由 `scripts/gen_evidence.py` 从用例运行期落盘的观察记录生成，并对每一行校验期望值等于实测值，任一不等或 AC 缺失都会以非 0 退出。

## 六、截图清单

| 文件 | 画面内容 |
| --- | --- |
| `docs/checks/screenshots/ac1-01-new-demand-form.png` | 代发需求表单：会员、类型=找供应商、标题、描述、有效期 30 天、可见范围=全体会员 |
| `docs/checks/screenshots/ac1-02-draft-detail.png` | 需求详情页状态徽标 `draft` |
| `docs/checks/screenshots/ac1-03-pending-review.png` | 点击「提交审核」后状态徽标 `pending_review` |
| `docs/checks/screenshots/ac1-04-review-list.png` | 运营主管审核列表中的待审核条目与审核意见输入框 |
| `docs/checks/screenshots/ac1-05-published-detail.png` | 审核通过后状态 `published`，下方审核记录显示审核人与意见 |
| `docs/checks/screenshots/ac2-06-mini-plaza.png` | 需求广场 1 条上架需求 |
| `docs/checks/screenshots/ac2-07-mini-plaza-visibility-filter.png` | 仅员工可见的需求上架后，广场仍只有 1 条 |
| `docs/checks/screenshots/ac3-08-sensitive-blocked.png` | 描述含手机号时表单红色拦截提示，页面停留在代发表单 |
| `docs/checks/screenshots/ac4-09-rejected-detail.png` | 驳回后 `rejected`，展示驳回原因与发布人通知 |
| `docs/checks/screenshots/ac4-10-edited-detail.png` | 修改描述保存后状态仍为 `rejected` |
| `docs/checks/screenshots/ac4-11-resubmitted-detail.png` | 再次提交后状态回到 `pending_review` |

## 七、接口契约（本单用到的部分）

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/workbench/match/demands` | 代会员发布需求，落库为 `draft`；描述命中敏感信息返回 422 |
| PATCH | `/api/workbench/match/demands/{id}` | 修改草稿或已驳回需求，状态不变 |
| POST | `/api/workbench/match/demands/{id}/submit` | 提交审核，`draft`/`rejected` → `pending_review` |
| POST | `/api/workbench/match/demands/{id}/review` | 审核，`approve` → `published`，`reject` → `rejected` 并生成通知 |
| GET | `/api/workbench/match/demands` | 工作台列表，可按状态、可见范围过滤 |
| GET | `/api/workbench/notifications` | 站内通知，可按接收人、需求过滤 |
| GET | `/api/mini/demands` | 小程序需求广场，只返回已上架且全体会员可见的需求 |

非法流转一律 409 + `{"detail": {"code": "INVALID_STATE", ...}}`：草稿不能直接被审核、待审核不能重复提交、已上架不能再审核或修改。

## 八、对接点与 mock 边界

- **S2-CRM**：会员企业与会员经理账号在本工程中是固定演示数据（`mem-1001`、`mem-1002`、`mgr-2001`），真实环境应由 CRM 提供会员查询与代发权限校验。
- **S3-MATCH**：需求本体、状态机、审核与广场查询按本单口径实现；真实环境把 `DemandService` 的内存仓库替换为 PostgreSQL 16 上的仓储层即可，接口签名保持不变。
- **运营账号与通知**：审核人固定为 `ops-3001`，通知落在进程内列表；真实环境应接统一消息中心。

## 九、反向对照

`docs/negative-controls.md` 记录四项实验的设计，`docs/checks/negative-control-*.log` 是实际执行日志：每次只改坏一条规则，对应用例必须失败（退出码非 0），还原后必须通过（退出码 0）。四项均已在本地实跑通过。

## 十、已知缺口

- 存储是进程内仓库，进程退出即清空，不覆盖并发写入与持久化；本单验收只要求端到端链路可断言。
- 敏感信息校验用手机号与微信号两类正则，只覆盖中国大陆号段与常见微信号前缀，不做全量隐私识别。
- 页面是联调用的最小工作台，没有做响应式布局、无障碍与浏览器兼容性回归，只在 Chromium 上验证。
- 审核人与发布人身份是固定演示账号，没有接入登录态与权限模型。
