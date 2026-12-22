# 训练营申请审核看板（会员空间平台 · 工作台）

审核专员使用的训练营申请审核工作台：左侧 5 列看板按状态流转申请单，点击卡片在右侧抽屉查看答卷、附件、企业摘要与审核记录，并按当前状态执行「开始初审 / 进入面试 / 录取 / 不录取」。

按需求约定，初筛只看**材料完整度**与**赛道匹配**，页面不提供任何打分、评分、星级、排名控件。

## 技术栈

- React 18 + TypeScript（strict）
- TDesign React 1.19 组件库
- Vite 5 构建，Vitest 2 + Testing Library 组件测试，MSW 2 提供接口 mock
- Playwright 1.65（仅用于出证据截图，不是运行时依赖）

## 安装与运行

````bash
npm install
npm run dev        # 开发态：启动 Vite，MSW 浏览器 worker 拦截 /api/academy/* 请求
npm run typecheck  # tsc --noEmit，预期输出为空并以 0 退出
npm test           # vitest run，预期 4 个测试文件、41 个用例全部通过
npm run build      # tsc --noEmit && vite build，产物在 dist/
npm run preview    # 预览构建产物（内置 mock 数据源，无需后端）
````

开发态与构建态的取数方式不同，但用的是同一份虚构数据：

| 场景 | 数据来源 | 说明 |
| --- | --- | --- |
| `npm run dev` | `src/mocks/handlers/applications.ts`（MSW） | 真实发请求，被 worker 拦截后返回 mock，含 15 分钟有效的附件签名链接 |
| `npm test` | `src/mocks/server.ts`（MSW node） | 组件测试里同样走接口层 |
| `npm run preview` | `src/mocks/localSource.ts` | 静态产物没有 mock 服务，直接用同一份 fixtures 渲染 |

真实后端就绪后，把页面组件的 `loadApplications` 换成真实请求函数即可，见 `src/mocks/useApplications.ts` 的适配层；组件不感知数据来源。

## 目录结构

````
src/
  pages/academy/applications/index.tsx   工作台页面（课期选择、视图切换、筛选、看板、表格）
  components/
    ApplicationCard.tsx                  看板卡片（展示名、企业简称、是否会员、赛道、提交时间、材料完整度）
    ApplicationDetailPanel.tsx           详情抽屉（答卷 / 附件 / 摘要 / 审核记录 + 状态相关操作）
    InterviewDialog.tsx                  进入面试弹窗（面试时间 + 线下或线上会议）
    RejectDialog.tsx                     不录取弹窗（内部原因必填 5–300 字）
    StatusTimeline.tsx                   审核记录时间线（渲染前按时间倒序）
    AttachmentPreview.tsx                附件列表与签名下载链接
  lib/
    completeness.ts                      材料完整度计算
    timeline.ts                          审核记录排序（时间降序、同刻按操作序号降序）
    rejectReason.ts                      不录取原因校验
    scoreGuard.ts                        评分/排名控件扫描器（组件测试与反向用例共用）
  mocks/                                 fixtures、MSW handlers、数据源适配层
tests/applications/                      board / reject-reason / timeline-order / no-score-ui
docs/screenshots/                        验收截图
docs/checks/ac-states.log                机读验收状态表
````

## 验收对照

### 1. 看板 5 列均有卡片

![看板 5 列](docs/screenshots/ac1-board-5-columns.png)

截图 `docs/screenshots/ac1-board-5-columns.png`：已提交 5 张、初审中 5 张、面试中 5 张、已录取 4 张、已拒绝 3 张，五列都有卡片；每张卡片同时显示申请人展示名、企业简称、会员标记、赛道、提交时间（含 +08:00）与材料完整度百分比。已撤回的申请不占列，只在状态筛选里可查。

### 2. 不录取时未填原因无法提交

![不录取弹窗](docs/screenshots/ac2-reject-reason-required.png)

截图 `docs/screenshots/ac2-reject-reason-required.png`：原因输入为空时计数为 `0 / 5-300 字`，提示「请填写不录取的内部原因（至少 5 字，最多 300 字）」，右下角「确认不录取」按钮处于禁用态（灰显、点击无效）；弹窗内固定展示「原因不会发给申请人」。纯空格同样视为未填。

### 3. 审核记录时间线倒序

![审核记录时间线](docs/screenshots/ac3-timeline-desc.png)

截图 `docs/screenshots/ac3-timeline-desc.png`：申请单江秉烛的审核记录自上而下为 `2026-02-21 16:30 安排面试` → `2026-02-19 10:00 开始初审` → `2026-02-18 09:00 提交申请`，最新在最上。同一时间戳按操作序号倒序；缺失时间戳的记录排在最后并标注「时间未知」。

### 4. 页面中不存在评分或排名输入控件

![无评分控件](docs/screenshots/ac4-no-score-controls.png)

截图 `docs/screenshots/ac4-no-score-controls.png`：筛选区只有状态、赛道、仅会员、材料完整度下限四项，配合重置按钮，全页没有打分、评分、星级、排名控件；页面内数字输入仅「材料完整度下限」一个，语义是完整度筛选。

组件测试对这一条做的是结构化断言，而不是靠肉眼看截图：

- `tests/applications/no-score-ui.spec.tsx` 用 `src/lib/scoreGuard.ts` 扫描页面上全部可编辑控件的可访问属性，断言评分语义命中数为 0；并断言页面内数字型输入数量为 0。
- 同文件的反向用例把「评分」数字输入、「排名」下拉、「星级评分」文本框、「打分备注」多行文本分别塞进 DOM，断言扫描器逐个命中且关键词正确；另有一条用例在真实页面里注入「综合评分」输入后，断言命中数由 0 变 1、移除后回到 0，证明正向断言会真的变红而不是空转。

逐条机读状态见 `docs/checks/ac-states.log`（字段：`AC编号|状态项|期望值|实测值|证据文件`）。

## 测试

````bash
npm test
````

四个测试文件、41 条用例：

- `board.spec.tsx`：五列存在且顺序固定、每列卡片数、卡片六项字段、列计数与卡片数一致、点击卡片打开详情、已撤回只在筛选里可见
- `reject-reason.spec.tsx`：空值 / 纯空格 / 4 字禁用 / 5 字解禁 / 300 字上限、常量 5 与 300、弹窗默认禁用、逐字输入时的计数与解禁、取消不产生提交、提交后申请单从已提交列移入已拒绝列
- `timeline-order.spec.tsx`：乱序输入降序、同时间戳按操作序号倒序、单条不报错、缺失与非法时间排最后、排序不改原数组、跨时区按真实时刻比较，以及渲染后的时间序列单调不增
- `no-score-ui.spec.tsx`：正向 6 条 + 反向 7 条，见上一节

## 数据说明

`src/mocks/fixtures/applications.ts` 里的 24 份申请、2 个课期、5 道固定问卷题、5 类附件模板全部为虚构数据：人名、企业简称、赛道信息均为杜撰，与任何真实企业或个人无关；附件下载链接使用不可解析的示例域名，不指向真实存储。

## 已知边界

- 依赖的下游接口（会员身份、企业摘要、线索摘要）在本仓库内以 mock 桩提供，未接入真实服务。
- 附件「预览」按钮只演示签名链接的获取与过期状态，不内嵌 PDF 渲染器。
- 表格视图复用同一份数据与筛选条件，列定义见页面内 `TABLE_COLUMNS`。
