# SchemaForm：schema 驱动的 TDesign 表单

基于 React 18 + TypeScript + TDesign React 的 schema 表单实现，附带可交互演示站与 51 条可复跑测试。表单由一份 schema 描述，字段渲染、显隐联动、校验、金额/手机号规范化、422 字段错误映射、重复提交防护与未保存离开提示都由组件统一处理。

## 特性

- **14 种字段类型**：文本、多行文本、数字、单选下拉、多选下拉、单选组、多选组、开关、日期、日期区间、级联、上传、手机号、金额。
- **布局**：`columns` 控制 1/2/3 列网格，`sections` 分区并可带说明，字段 `span` 跨列；未列入分区的字段自动归入「其他」。
- **联动**：`visibleWhen` 控制显隐，`disabledWhen` 控制禁用；隐藏字段不渲染、不校验、不进入提交数据。
- **校验**：`required`、`pattern`、`min`、`max`、自定义 `validate`（支持返回 Promise）；提交时全量校验，失焦时单字段校验；错误展示在字段下方并带 `role="alert"`。
- **金额以「分」存储**：输入 1234.56 元，表单值为整数 123456，避免浮点误差；失焦格式化为两位小数，非法输入就地提示。
- **手机号规范化**：允许输入 `138-0013-8000`、`+86 13800138000` 等写法，失焦后展示为 `138 0013 8000`，表单值为 11 位数字。
- **上传字段**：原生文件选择，按 `accept` 与 `maxSizeMB` 校验并给出错误，可移除已选文件。
- **异步选项**：`loadOptions(keyword)` 支持搜索与初始加载，快速连续搜索会丢弃过期响应。
- **422 错误映射**：服务端返回 422 时，`detail[].loc`、`errors`、`fieldErrors` 三种结构都能定位到字段；非字段错误展示为表单级提示。
- **提交去重**：提交进行中重复点击只触发一次 `onSubmit`，按钮进入 loading。
- **未保存离开提示**：表单值与最近一次成功提交/重置的快照比较，有改动时 `useBlocker` 拦截路由跳转并弹出确认框，同时注册 `beforeunload` 兜底刷新/关闭页面。
- **容器**：`FormModal`、`FormDrawer` 复用同一套 SchemaForm 与操作按钮。

## 环境要求

- Node.js 18 及以上（本地以 Node 22 验证）
- npm 9 及以上

## 安装与运行

```bash
npm install        # 安装依赖
npm run dev        # 启动演示站，默认 http://localhost:5173
npm test           # 运行全部测试（vitest run）
npm run typecheck  # TypeScript 严格模式类型检查
npm run build      # 类型检查 + 生产构建，产物在 dist/
```

若所在网络访问 npm 官方源较慢，可切换镜像后重试安装，例如 `npm config set registry https://registry.npmmirror.com`。

## 演示路由

| 路由 | 内容 |
| --- | --- |
| `/` | 首页，介绍与入口 |
| `/demo/form` | 会员登记演示表单，覆盖分区、联动、异步选项、金额、上传、422 与离开拦截 |
| `/demo/list` | 列表页，用于验证「有未保存修改时跳转」的确认框 |

演示表单的 422 触发条件：手机号填 `13800138000`，或企业名称包含「演示冲突」时点击提交。所有演示数据均为虚构。

## 目录结构

```text
src/
  components/
    SchemaForm/
      SchemaForm.tsx          表单主体：渲染、校验、提交、错误映射、命令式 ref
      FieldControl.tsx        14 种字段控件与金额/手机号/上传/异步下拉
      useRemoteOptions.ts     异步选项加载与过期响应丢弃
      UnsavedChangesGuard.tsx 未保存修改的路由与页面离开拦截
      index.ts
    FormModal.tsx             弹窗容器
    FormDrawer.tsx            抽屉容器
    index.ts
  demo/                       演示页、演示 schema、模拟接口
  schema/
    types.ts                  FieldType / FieldSchema / FormSchema 等类型
    validate.ts               单字段与整表校验、可见字段、提交值收集
  utils/
    money.ts                  元与分的互转、千分位
    phone.ts                  手机号规范化与校验
    dirty.ts                  初始值、稳定序列化、脏检查
    errors.ts                 ApiError 与 422 归一化
tests/                        51 条测试（AC 专项 + 能力测试）
docs/checks/                  逐条 AC 的命令与输出日志
```

## Schema 示例

```ts
import type { FormSchema } from './src/schema/types';

const schema: FormSchema = {
  columns: 2,
  sections: [
    { title: '基本信息', fields: ['memberType', 'companyName', 'phone'] },
  ],
  fields: [
    {
      name: 'memberType',
      label: '会员类型',
      type: 'radio',
      required: true,
      options: [
        { label: '企业', value: 'enterprise' },
        { label: '个人', value: 'personal' },
      ],
    },
    {
      name: 'companyName',
      label: '企业名称',
      type: 'input',
      required: true,
      span: 2,
      visibleWhen: (values) => values.memberType === 'enterprise',
    },
    {
      name: 'phone',
      label: '手机号',
      type: 'phone',
      required: true,
    },
    {
      name: 'annualFee',
      label: '年费',
      type: 'money',
      min: 0,
    },
  ],
};
```

字段类型与控件对应关系：

| type | 控件 | 表单值 |
| --- | --- | --- |
| `input` | Input | string |
| `textarea` | Textarea | string |
| `number` | InputNumber | number |
| `select` | Select（可 `loadOptions`） | string |
| `multiSelect` | Select multiple | string[] |
| `radio` | Radio.Group | string |
| `checkbox` | Checkbox.Group | string[] |
| `switch` | Switch | boolean |
| `date` | DatePicker | `YYYY-MM-DD` |
| `dateRange` | DateRangePicker | [string, string] |
| `cascader` | Cascader | string[] |
| `upload` | 原生文件选择 | `{ name, size, type }[]` |
| `phone` | Input + 规范化 | 11 位数字字符串 |
| `money` | Input + 元/分转换 | 整数分（number） |

## 提交契约

`SchemaForm` 的 `onSubmit(values)` 返回 Promise：

- resolve 表示提交成功，表单把当前值设为新的「已保存」快照，脏状态归零；
- reject 抛出 `ApiError` 时，组件按 422 结构把错误挂到对应字段；其他错误显示为表单级提示。

命令式用法：

```ts
const formRef = useRef<SchemaFormHandle>(null);

await formRef.current?.validate();       // 只校验，返回是否通过
formRef.current?.getSubmitValues();      // 取当前应提交的数据（已剔除隐藏字段）
formRef.current?.setFieldError('phone', '号码已被占用');
formRef.current?.reset();                // 回到初始值并清除脏状态
formRef.current?.isDirty();              // 是否存在未保存修改
```

服务端 422 支持的三种结构：

```json
{ "detail": [{ "loc": ["body", "phone"], "msg": "手机号格式不正确" }] }
{ "errors": { "phone": "手机号格式不正确" } }
{ "fieldErrors": [{ "field": "phone", "message": "手机号格式不正确" }] }
```

## AC 对照

| AC | 要求 | 测试文件 | 关键断言 |
| --- | --- | --- | --- |
| AC1 | money 输入 1234.56，表单值为 123456 | `tests/ac01-money.test.tsx` | onValuesChange 与提交数据均为整数 123456；0.1/19.99 无浮点误差 |
| AC2 | visibleWhen=false 的字段不进入提交数据 | `tests/ac02-visible-when.test.tsx` | 隐藏字段不渲染、不校验，提交数据不含该键；重新可见后恢复 |
| AC3 | 422 字段错误显示在对应字段下 | `tests/ac03-422-mapping.test.tsx` | detail[].loc、errors、fieldErrors 三种结构均定位到 `error-<name>` |
| AC4 | 连续点击提交 3 次只触发 1 次 onSubmit | `tests/ac04-submit-dedupe.test.tsx` | 提交中按钮 loading 且 onSubmit 调用次数为 1；慢响应期间重复点击无效 |
| AC5 | 有未保存修改时跳转弹出确认框 | `tests/ac05-leave-guard.test.tsx` | useBlocker 拦截、确认后放行、选择留下停在原页；演示页集成用例 |

其余测试覆盖校验规则、14 种字段渲染与交互、布局分区、容器与异步选项。

## 证据与复现

`docs/checks/` 保存了逐条 AC 的命令与真实输出：

| 文件 | 命令 |
| --- | --- |
| `docs/checks/ac01-money.log` | `npx vitest run tests/ac01-money.test.tsx` |
| `docs/checks/ac02-visible-when.log` | `npx vitest run tests/ac02-visible-when.test.tsx` |
| `docs/checks/ac03-422-mapping.log` | `npx vitest run tests/ac03-422-mapping.test.tsx` |
| `docs/checks/ac04-submit-dedupe.log` | `npx vitest run tests/ac04-submit-dedupe.test.tsx` |
| `docs/checks/ac05-leave-guard.log` | `npx vitest run tests/ac05-leave-guard.test.tsx` |
| `docs/checks/full-test.log` | `npm test` |
| `docs/checks/typecheck.log` | `npx tsc -p tsconfig.json --noEmit` |
| `docs/checks/build.log` | `npm run build` |

完整复现步骤：`git clone <本仓库>` → `npm install` → `npm test` → `npm run build`。日志中的路径已脱敏为 `<repo>`，时间戳为执行时刻。

## 实现说明与边界

- **金额**：`parseYuanToCents` 用字符串拼接整数部分与补齐两位的小数部分，全程整数运算；parse 失败返回 `null`，由控件保留旧值并提示。
- **隐藏字段**：`visibleFields` 与 `collectSubmitValues` 共用同一套判定，避免校验与提交对「可见」的理解不一致。
- **去重**：`submitting` 状态与 `inFlight` ref 双重判断，避免 React 批处理下 state 尚未刷新时的重复进入。
- **脏检查**：`stableStringify` 对键排序后序列化，对象键顺序变化不会误判为修改。
- **离开拦截**：`useBlocker` 只在有未保存修改时启用；确认框关闭后不会遗留路由阻塞。
- **上传**只维护文件元数据（名称、大小、类型），不包含网络传输；实际项目可在 `onSubmit` 中补充。
- **级联/下拉选项**由 schema 或 `loadOptions` 提供，组件不内置业务字典。
- 演示接口 `src/demo/mockApi.ts` 用定时器模拟网络延迟与 422，便于离线演示。
