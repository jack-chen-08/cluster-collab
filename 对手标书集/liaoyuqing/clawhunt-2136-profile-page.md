# ClawHunt #2136 资料维护页（微信原生小程序 + TypeScript + TDesign）

会员空间「资料维护」两页实现：个人资料即时保存、企业资料提交员工确认。全部接口在 `miniprogram/config/env.ts` 里通过 `USE_MOCK` 走本地 mock，无任何真实后端、真实密钥或真实企业数据。

## 技术栈

- 微信原生小程序（WXML/WXSS/TS），`project.config.json` 开启 `useCompilerPlugins: ["typescript"]`
- TDesign 小程序组件库 1.18.0（用到 `t-button`、`t-popup`、`t-cell`、`t-cell-group`、`t-avatar`、`t-toast`，从仓库内的 `miniprogram_npm` 加载）
- 单元测试：Vitest 2.1.9，直接对 `miniprogram/core/*` 纯 TS 逻辑做断言（不依赖 wx 运行时）

## 目录结构

```
miniprogram/
  app.ts / app.json / app.wxss        小程序入口与公共样式（卡片、导航、字段错误、底部操作条）
  config/env.ts                       USE_MOCK、API_PREFIX 开关
  core/                               纯逻辑，可被 Node 直接单测
    types.ts                          数据模型（ProfileForm/EnterpriseForm/Record/Role/Scenario…）
    profile.ts                        个人资料校验、字段错误落位、脏检查
    enterprise.ts                     企业资料校验、标签增删与上限、前后对比、状态机
    dirty.ts                          返回拦截决策（三路组合）、落盘标记、离开确认文案
    lookups.ts                        标签/规模/街道文案查询
    http-method.ts                    PATCH 在 wx.request 下的等价传输（POST + X-HTTP-Method-Override）
    mock-data.ts / mock-api.ts        虚构数据集与本地接口实现
  services/
    http.ts                           wx.request 封装（统一鉴权头、错误归一化、PATCH 隧道）
    api.ts                            业务接口层：saveProfile / loadEnterprise / submitEnterprise / revokeEnterprise / loadStreets / uploadAvatar
  components/tag-picker/              多选标签组件（上限提示、只读态、底部弹层）
  pages/home/index                    演示入口页（6 个状态一键跳转）
  pkg-member/profile/index            个人资料页
  pkg-member/enterprise-edit/index    企业资料页
  miniprogram_npm/tdesign-miniprogram 已构建好的 TDesign（随仓库提交，免安装即可编译）
tests/                                9 个 spec、62 条用例
docs/evidence/                        各状态截图
docs/checks/                          构建、类型检查、单测日志与 AC 实测记录
scripts/build-npm.mjs                 把 node_modules 里的 TDesign 拷进 miniprogram_npm
```

## 运行

```bash
npm install          # 仅在需要重跑测试或重新构建 TDesign 时需要
npm run build:npm    # 依赖已随仓库提交，此步可跳过；重建会覆盖 miniprogram_npm
npm run typecheck
npm test
npm run verify       # build:npm + typecheck + test
```

微信开发者工具导入 `repo` 目录即可编译运行（`project.config.json` 的基础库固定为 3.17.5）。**不需要**在工具里再执行「构建 npm」。

`project.config.json` 的 `appid` 使用微信官方约定的游客身份值 `touristappid`，仓库不携带任何真实 AppID / AppSecret；首次导入后按需替换成你自己的 AppID（或直接用工具提供的测试号）。

## 状态入口

首页 6 个按钮对应下表；也可以在开发者工具「编译模式」里直接用 query 进入（`project.config.json` 已预置 10 个编译条件）。

| 场景 | 页面 | query |
| --- | --- | --- |
| 个人资料（管理员本人） | `pkg-member/profile/index` | 无 |
| 个人资料·简介含邮箱（保存被拒） | `pkg-member/profile/index` | `case=contact` |
| 个人资料·简介含敏感情形 | `pkg-member/profile/index` | `case=risky` |
| 个人资料·存在未保存修改 | `pkg-member/profile/index` | `case=dirty` |
| 个人资料·简介超长 | `pkg-member/profile/index` | `case=long` |
| 企业资料·可编辑（草稿） | `pkg-member/enterprise-edit/index` | `view=editable` |
| 企业资料·待员工确认 | `pkg-member/enterprise-edit/index` | `view=pending` |
| 企业资料·已驳回 | `pkg-member/enterprise-edit/index` | `view=rejected` |
| 企业资料·部分通过 | `pkg-member/enterprise-edit/index` | `view=partial` |
| 企业资料·普通成员只读 | `pkg-member/enterprise-edit/index` | `view=readonly` |

> 入口参数统一用单个 `view` / `case`，避免部分启动器对 `&` 的切分导致第二个参数丢失；`scenario`+`role` 组合参数仍兼容。

## 业务规则（与需求逐条对应）

个人资料

- 头像：`wx.chooseMedia` 选图 → `getImageInfo` 读原始宽高 → 离屏 canvas 居中裁 1:1 → 导出 320×320 再上传（`utils/media.ts`，纯函数 `squareRect` 有单测）。基础库不支持离屏 canvas 时回退原图并在页面提示。
- 昵称输入框 `type="nickname"`，支持一键填微信昵称；职务自由文本。
- 简介按码点计数，上限 200，超出即时变红并拦截保存。
- 保存 `PATCH /api/mini/me`；`CONTACT_NOT_ALLOWED` / `CONTENT_RISKY` 的错误落到对应字段下方。
- 有未保存修改时返回，弹确认框（三路组合：① 顶部返回按钮显式拦截并 `wx.showModal` 确认；② `onHide`/`onUnload` 把脏标记写入 storage 兜底，下次进入提示「上次离开时有未保存的修改」；③ `wx.enableAlertBeforeUnload` 仅在 `typeof === 'function'` 时作为可选增强，包在 try/catch 里，最低基础库 2.12.0，3.x 已不维护故不作为主链路）。

企业资料

- 企业全称、统一社会信用代码、会员等级只读（来自 `GET /api/mini/me/enterprise` 的 identity）。
- Logo 1:1；简称；简介 ≤500；行业标签 ≤5、可提供资源 ≤8、需求标签 ≤8；人员规模、所在街道选择器（街道来自 `GET /api/mini/map/streets`）。
- 标签选到上限再点第 6 个：不加入，组件下方出现「行业标签最多选择 5 个，已达上限」提示并 toast。
- 提交 `POST /api/mini/enterprise/submissions` → 记录转 `pending`，页面只读并在顶部提示条显示提交时间，底部提供「撤回提交」（`POST /api/mini/enterprise/submissions/current/revoke`）。
- 待员工确认期展示「本次修改前后对比」：8 个字段按固定顺序比较快照与当前值，仅渲染有变化的行。
- 驳回 / 部分通过展示原因、未通过字段、审核人与时间，底部「重新编辑」。
- 普通成员：只读 + 顶部提示「仅企业管理员可编辑」，无提交/撤回入口。
- 有未保存修改时返回，走同一套三路组合拦截（按钮确认 + storage 兜底 + 可选原生增强）。

## 接口与 mock

`miniprogram/config/env.ts` 里 `USE_MOCK = true` 时，`services/api.ts` 直接调用 `core/mock-api.ts`（200–360ms 随机延迟，模拟网络）。把 `USE_MOCK` 置 false 并填 `API_PREFIX` 即切到真实接口，页面代码无需改动。

- `GET /api/mini/me`、`PATCH /api/mini/me`（个人资料保存）
- `GET /api/mini/me/enterprise`、`POST /api/mini/enterprise/submissions`、`POST /api/mini/enterprise/submissions/current/revoke`
- `GET /api/mini/map/streets`、`POST /api/mini/uploads`

`wx.request` 的方法白名单不含 `PATCH`，`core/http-method.ts` 统一改为 `POST` + `X-HTTP-Method-Override: PATCH`，并保留原有 body 语义（`tests/http-method.spec.ts` 覆盖）。

## 测试

```bash
npm test            # npx vitest run
```

| spec | 覆盖点 | 用例数 |
| --- | --- | --- |
| `tests/profile-form.spec.ts` | 昵称/职务/简介校验、码点计数、脏检查 | 5 |
| `tests/profile-error-placement.spec.ts` | CONTACT_NOT_ALLOWED / CONTENT_RISKY 字段落位与优先级 | 6 |
| `tests/enterprise-tags.spec.ts` | 行业上限 5、资源 8、需求 8、取消选择、超限提示文案 | 6 |
| `tests/enterprise-diff.spec.ts` | 8 字段前后对比顺序、空值归一、仅变更行 | 5 |
| `tests/enterprise-state.spec.ts` | 草稿/待审/驳回/部分通过/只读五种视图与按钮可见性 | 10 |
| `tests/unsaved-guard.spec.ts` | 返回拦截决策、三路组合计划（脏=True 拦截 / 脏=False 放行）、落盘标记、确认文案、脏值判定 | 13 |
| `tests/avatar-crop.spec.ts` | 居中正方形裁剪矩形（横图/竖图/方图/极小图） | 6 |
| `tests/mock-api.spec.ts` | mock 保存/提交/撤回/街道接口的返回与错误码 | 9 |
| `tests/http-method.spec.ts` | PATCH 隧道方法头与 URL | 2 |

合计 9 个文件、62 条用例。

## 证据

截图与日志都在仓库内，可直接打开：

- `docs/evidence/ac1-01-profile-edit.png` 个人资料编辑态
- `docs/evidence/ac1-02-enterprise-editable.png`、`ac1-02b-enterprise-tags.png` 企业资料可编辑
- `docs/evidence/ac1-03-enterprise-pending.png`、`ac1-03b-enterprise-pending-diff.png` 待员工确认与前后对比
- `docs/evidence/ac1-04-enterprise-rejected.png` 已驳回；`ac1-04b-enterprise-partial.png` 部分通过
- `docs/evidence/ac1-05-enterprise-readonly.png` 普通成员只读
- `docs/evidence/ac2-contact-not-allowed.png` 字段级错误落位
- `docs/evidence/ac3-unsaved-confirm.png` 离开确认弹窗
- `docs/evidence/ac4-industry-tag-limit.png` 行业标签第 6 个的上限提示
- `docs/checks/ac-states.log` 每条 AC 的期望值/实测值/证据文件
- `docs/checks/build-npm.log`、`typecheck.log`、`test.log` 命令输出与退出码

## 已知限制

- 头像离屏裁剪依赖基础库 2.7.0+ 的 `wx.createOffscreenCanvas`；更低的真机基础库会回退上传原图，并在头像行下方提示，1:1 由后端兜底裁剪。
- 项目只覆盖需求指定的两个页面与首页演示入口，会员登录、权限来源、审核后台不在范围内；角色（admin/staff）与审核结论由入口参数与 mock 数据驱动。
- 所有接口为 mock 实现，提交/撤回只在内存中生效，重启小程序后回到初始数据。
