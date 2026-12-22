# 会员空间平台 · 工作台学院讲师库页与会员讲师选择

工单 **S6-ACAD-047**（pid 2068）交付工程。实现工作台学院 `/academy/instructors` 讲师库页：列表、筛选、新建/编辑抽屉（会员讲师从 CRM 选择联系人、外部专家/客户员工手动填写）、讲师详情侧栏授课历史。页面路由为 `/academy/instructors`，访问根路径会自动规范化到该路由并保留查询参数。

> 全部数据为虚构测试数据；页面不展示任何讲师联系方式；不包含任何客户名称。

## 功能范围

- **列表**：头像、展示名、头衔、类型（会员讲师 / 外部专家 / 客户员工）、所在企业、擅长标签、授课门数、平均评分、是否展示企业能力卡、状态、操作（编辑 / 停用·启用）。
- **筛选**：按类型、状态、关键词（展示名 / 头衔 / 企业 / 标签）筛选，支持重置。
- **新建 / 编辑抽屉**：
  - 类型选择「会员讲师」时显示「从 CRM 选择联系人」搜索选择器，按姓名或企业搜索，选中后自动带出所在企业；
  - 类型为「外部专家 / 客户员工」时手动填写展示名；
  - 头像上传后自动裁剪为 1:1；
  - 简介不超过 800 字；
  - 擅长标签字典多选，最多 5 个；
  - 「展示企业能力卡」开关打开时，必须上传讲师同意确认附件，否则保存按钮不可用。
- **讲师详情侧栏**：展示基本信息与授课历史（课程、课期、评分），不展示任何联系方式。

## 技术栈与统一约定

- React 18 + TypeScript + TDesign React，Vite 构建，Vitest + Testing Library 测试。
- 业务表字段统一含 `id / org_id / site_id / created_at / created_by / updated_at / deleted_at`（`deleted_at` 为软删除标记）。
- 金额一律以「分」存整数（本单讲师数据无金额字段，如后续涉及课酬仍按分存整数）。
- 配置与密钥只从环境变量读取，代码中不硬编码任何密钥。
- 不引入境外数据 SDK；只用虚构测试数据，交付物不出现客户名称。
- 依赖 S2-CRM / S2-IAM / S2-WB 的接口，本单全部用 mock 先行，对接点见下文。

## 目录结构

```
src/
  api/            mock 数据与接口桩（instructorApi.ts、mockData.ts）
  components/     头像、头像裁剪上传、CRM 联系人选择器、讲师表单抽屉、详情侧栏
  domain/         类型、常量、表单校验、头像 1:1 裁剪
  pages/          讲师库页
tests/            Vitest 用例（domain 12 条 + 页面 17 条）
scripts/          screenshots.mjs（playwright-core + 本机 Edge/Chrome 截图）
screenshots/      真实运行应用后截取的验收截图
reports/          测试、类型检查、构建、截图断言结果
```

## 运行与测试

```bash
npm install
npm run typecheck     # tsc --noEmit
npm run test          # vitest run（29 条用例）
npm run build         # 类型检查 + vite build
npm run preview       # 启动预览服务（端口见 vite.config.ts，默认 4678）
```

截图取证（需先 `npm run build` 并另开终端 `npm run preview`）：

```bash
npm run screenshots   # 需通过 PREVIEW_URL 指向已启动的预览服务地址
```

截图脚本通过 URL 查询参数 `?demo=...` 预置真实应用状态，仍是运行中的应用而非静态稿：

| demo 参数 | 预置状态 | 对应验收 |
| --- | --- | --- |
| `member-form` | 新建抽屉，类型=会员讲师，显示 CRM 联系人选择器 | AC1 |
| `external-form` | 新建抽屉，类型=外部专家，手动填写展示名 | AC1 |
| `card-switch` | 新建抽屉，展示企业能力卡开关打开、未上传附件 | AC2 |
| `resigned-disabled` | 新建抽屉，CRM 选择器搜索已离职联系人 | AC3 |
| `intro-too-long` | 简介超过 800 字 | 表单校验辅助 |

## Mock 接口与对接点

本单不连接数据库 / 缓存 / 关系库，`src/api/instructorApi.ts` 内全部为 mock 实现，接口签名按真实对接约定设计：

| 方法 | 说明 | 后续对接 |
| --- | --- | --- |
| `listInstructors(query)` | 按类型 / 状态 / 关键词查询讲师列表 | S2-WB 讲师库服务 |
| `getInstructor(id)` | 查询单个讲师详情与授课历史 | S2-WB |
| `createInstructor(values)` / `updateInstructor(id, values)` | 新建 / 编辑讲师 | S2-WB |
| `setInstructorStatus(id, status)` | 停用 / 启用讲师 | S2-WB |
| `searchCrmContacts(keyword)` | 按姓名或企业搜索 CRM 联系人（含在职状态） | S2-CRM 联系人查询接口 |

替换 mock 时只需实现同名函数并保持返回类型不变；会员讲师与 CRM 联系人的关联字段为 `contactId`，已离职联系人由 CRM 返回 `employmentStatus = "resigned"`，前端据此禁用选择。

身份与权限（页面访问、创建/编辑/停用权限）由 S2-IAM 提供，本单使用 mock 用户 `demo-admin` 作为示例身份。

## 验收截图

- `screenshots/00-instructor-list.png`：讲师库列表全景
- `screenshots/01-ac1-member-instructor-form.png`：会员讲师表单（含 CRM 选择器）
- `screenshots/02-ac1-external-expert-form.png`：外部专家表单（手动填写展示名）
- `screenshots/03-ac2-card-switch-save-disabled.png`：企业能力卡开关打开、未上传附件，保存不可用
- `screenshots/04-ac3-resigned-contact-disabled.png`：已离职联系人在选择器中显示为禁用

截图断言结果见 `reports/screenshots.json`。

## 已知限制

- 接口为 mock，未接入真实 S2-CRM / S2-IAM / S2-WB 后端。
- 头像裁剪采用居中正方形裁切（1:1），未提供可拖拽的裁剪框。
- 未做多语言与移动端适配（工单未要求）。
