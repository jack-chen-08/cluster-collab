# SOP 模板编辑器：步骤属性面板与输出表单设计器

会员空间平台 · SOP 引擎与工作台（S3-SOP-025，工单 2566）。本仓库交付模板编辑器里的两块界面：**步骤属性面板**与**输出表单设计器**，附带 mock 接口桩、Playwright 截图取证与 Vitest 单元测试。

工程为纯前端：React 18 + TypeScript 5 + Vite 6 + **TDesign React 1.19**，不依赖后端；页面上的岗位字典、知识文档、S3-SOP-022 渲染器全部由 `src/mock/` 与 `src/mock/formRenderer.tsx` 提供桩实现，对接点写在第四节。演示数据全部虚构，不含任何真实个人或企业信息。

## 1. 运行与测试

```bash
npm ci               # 从锁文件复原（registry 走公共源），exit 0
npm run dev          # 开发服务器，端口 4399
npm run typecheck    # npx tsc --noEmit
npm test             # npx vitest run
npm run build        # tsc --noEmit && vite build，产物在 dist/
```

一条命令复跑全部检查，并把真实输出写进 `docs/checks/verification.txt`（Windows PowerShell 5.1 及以上均可）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/verify.ps1
```

截图取证需要本机 Python 与 Playwright：

```bash
npm run build
npm run preview      # 另开一个终端保持预览服务器运行
python scripts/capture_screenshots.py   # 输出到 docs/screenshots/，同时刷新 docs/checks/ac1-screenshots.md
```

演示页面支持两个查询参数，便于复现单字段截图：`?demo=all` 一次放满十种字段，`?demo=field&type=radio` 只放一种。

## 2. 目录结构

```
src/
  components/
    StepPropertiesPanel.tsx   步骤属性面板外壳：名称、岗位、可跳过、升级方式
    TimeRuleEditor.tsx        时限规则编辑器（基准 × 偏移 × 单位 + 实时预览）
    ConditionEditor.tsx       条件编辑器（字段路径 / 运算符 / 取值三列，可多行）
    ChecklistEditor.tsx       检查项编辑（增删、上移下移、必填开关）
    AssetsPanel.tsx           关联资产（话术插入变量、知识文档搜索选择器）
    OutputFormDesigner.tsx    输出表单设计器（十种字段、字段设置、实时预览）
    FieldEditor.tsx           单字段设置：标签、标识、必填、范围、选项来源
    BusinessDatePicker.tsx    业务对象日期字段选择器
  designer/
    fieldTypes.ts             十种字段类型的唯一事实源（JSON 类型、范围、选项来源）
    condition.ts              六种运算符枚举、条件行校验、条件表达式序列化
  engine/
    calendar.ts               工作日历：工作日 / 工作小时 / 自然日推进
    timeRule.ts               时限规则引擎：基准分派、偏移计算、预览文字
  schema/outputSchema.ts      output_schema 生成、确定性序列化与结构校验
  mock/
    positions.ts              岗位字典接口桩
    knowledgeDocs.ts          知识文档搜索接口桩
    formRenderer.tsx          S3-SOP-022 渲染器桩（FormRenderer / FieldPreview）
  model/step.ts               步骤属性模型、校验与提交前归一化
  ui/
    index.ts                  控件层出口
    a11y.ts                   包装节点的无障碍约定（role=group / aria-label）
    FieldRow.tsx              表单行排版（标签、提示、测试钩子）
    Icon.tsx                  TDesign 图标登记表
    controls/                 十个控件薄封装：Text / TextArea / Number / Date / Rate /
                              Select / Switch / Radio / Check / Upload
tests/                       8 个测试文件，143 条用例（含 1 条导出 AC2 实测矩阵）
docs/screenshots/            15 张 AC1 取证截图
docs/checks/                 AC1 截图清单、AC2 实测矩阵、verification.txt 与工具链版本
scripts/capture_screenshots.py  Playwright 取证脚本
```

## 3. 关键实现说明

### 3.1 时限规则：文字与计算同源

预览文字不是拼字符串猜出来的，而是和到期时刻走同一次计算：`buildPreview(rule, context)` 先调 `computeDeadline` 得到 `Date`，再用同一份 `rule` 生成文字，界面只消费这一个结果。这样「文字说前 10 个工作日、实际算成 10 个自然日」这类错位在结构上不可能发生。

基准分派只有三种，取得锚点的方式不同，其余逻辑完全共用：

| 基准 | 锚点 | 预览文字前缀 |
| --- | --- | --- |
| `trigger` | 流程实例触发时刻 | 流程触发 |
| `previous_step` | 上一步被标记完成的时刻 | 上一步完成 |
| `business_date` | 业务对象上的日期字段，例如 `business.event_start_at` | 字段显示名，例如 活动开始 |

只有 `business_date` 使用自定义标签；另外两种是流程上下文里的固定时刻，切换基准时编辑器会清掉残留标签，避免出现「流程触发前 10 个工作日」被写成「活动开始前 10 个工作日」这种污染。

### 3.2 工作日历：跳过周末是默认行为

`src/engine/calendar.ts` 是工作日与工作小时的唯一入口，约定如下：

* 工作日与工作小时**默认跳过周六、周日**；自然日按日历日推进，不跳周末。
* 节假日可配置（`holidays`，`skipHolidays` 默认 true）；调休上班日（`extraWorkdays`）优先级高于周末判定。
* 工作小时只在 09:00–18:00 的窗口内消耗，共 9 小时；跨窗口时跳到相邻工作日的窗口边界，下班后的时刻先被夹进下一个工作日窗口。
* 全程使用本地时间与日历日逐日推进，不做时区换算，避免跨时区或夏令时导致的跨日偏差；推进时保留原时刻的时分。
* 偏移量为 0 时原样返回（复制一份新对象），不做工作日对齐。

### 3.3 输出表单：十种字段与选项来源

十种字段类型集中在 `src/designer/fieldTypes.ts`，设计器的添加面板、右侧预览控件、`output_schema` 生成三处都从这张表读枚举，新增类型只改一个地方：

| 类型 | JSON 类型 | 支持范围 | 选项来源 |
| --- | --- | --- | --- |
| `text` 单行文本 | string | 是 | 否 |
| `textarea` 多行文本 | string | 是 | 否 |
| `number` 数字 | number | 是 | 否 |
| `date` 日期 | string | 是 | 否 |
| `rating` 评分 | number | 是 | 否 |
| `dropdown` 下拉 | string | 否 | 是 |
| `radio` 单选 | string | 否 | 是 |
| `checkbox` 多选 | array | 否 | 是 |
| `attachment` 附件 | array | 否 | 否 |
| `member` 人员选择 | array | 否 | 否 |

选项来源二选一：字典编码写进 `x-option-source: dictionary` + `x-dictionary-code`，不展开枚举；固定选项写进 `enum` + `x-enum-labels`。附件与成员是对象数组，子结构 `file_id`/`file_name` 与 `user_id`/`display_name` 固定。

### 3.4 output_schema 的确定性

`buildOutputSchema` 的属性顺序就是设计器里的字段顺序，`required` 按字段顺序排列，序列化固定 2 空格缩进，所以同一份字段配置两次生成逐字节一致——这是快照测试能成立的前提。结构校验 `validateOutputSchema` 只检查 S3-SOP-010 约定的必需形状（根节点 `type=object`、`x-schema-version`、`properties`、`required` 引用有效、`x-field-type` 与 JSON 类型匹配），不替代完整 JSON Schema 校验。

### 3.5 条件编辑器：六种运算符是闭集

`CONDITION_OPERATORS` 是唯一枚举：`eq`、`ne`、`in`、`gte`、`lte`、`exists`。下拉选项由它生成，`isConditionOperator` 用它判定，`validateConditionRow` 对非枚举值直接返回「运算符不在允许的六种之内」，界面上的 `onChange` 也先过滤再写入。`exists` 不取值；`in` 支持中英文逗号分隔的多值；`gte`/`lte` 只接受数值或 `YYYY-MM-DD` 形式的日期。

### 3.6 控件一律使用 TDesign，薄封装只负责契约

界面控件全部是 TDesign React 组件，没有自写控件：`Input`、`Textarea`、`InputNumber`、`DatePicker`、`Rate`、`Select`、`Radio.Group`、`Checkbox.Group`、`Switch`、`Upload`、`Button`、`Icon`。十个控件分别对应 `src/ui/controls/` 下的十个文件，八个面板组件只调用这一层，不直接操作 DOM，也不写控件样式（`src/styles.css` 只剩下布局与容器规则，颜色一律取 TDesign 的设计变量）。

| 面板 | 用到的 TDesign 组件 |
| --- | --- |
| `StepPropertiesPanel` | `Input`（步骤名称）、`Select`（执行岗位，可搜索可清空）、`Switch`（可跳过）、`Radio.Group`（升级方式） |
| `TimeRuleEditor` | `Radio.Group`（基准、单位）、`InputNumber` + `Button`（偏移量步进）、`Select`（业务日期字段） |
| `ConditionEditor` | `Input`（字段路径、取值）、`Select`（运算符）、`Button`（增删、上移下移） |
| `ChecklistEditor` | `Input`、`Switch`、`Button` |
| `AssetsPanel` | `Input`、`Textarea`、`Button` |
| `FieldEditor` | `Input`、`Radio.Group`（选项来源）、`InputNumber`（条数上限）、`Switch`（必填）、`Button` |
| `OutputFormDesigner` | `Button`（十个字段按钮、字段列表、移动与删除）、`Icon` |
| `BusinessDatePicker` | `Select` |
| `formRenderer`（S3-SOP-022 桩） | 上表全部控件各一处，覆盖十种字段的预览 |

**薄封装的范围与理由。** 十个封装都只做三件事：把回调名改成本项目的 `onChange(value)` 形态、把标签放在外层、把测试钩子放在包装节点上。没有一处重写控件外观或交互，替换 TDesign 版本只需要改这一层。

例外只有一处，且是渲染层的取舍而不是换控件：**`Switch` 的可访问状态没法只靠 DOM 属性表达**。TDesign 1.19 的 `Switch` 根节点是 `button[role="switch"]`，不接收 `aria-label`，切换后只加类名 `t-is-checked`、不写 `aria-checked`，jsdom 里也没有可读的 "on"/"off" 文本。因此 `src/ui/controls/SwitchField.tsx` 在 `Switch` 外面包一层 `span`，把 `data-switch-label` / `data-switch-value="on|off"` 挂在包装节点上供测试与自动化读取，`Switch` 本身照常渲染与交互。测试断言的是这层包装节点的状态属性，点击的仍是 `Switch` 内部的 `.t-switch`，没有为换控件删掉任何断言。替换位置：`src/ui/controls/SwitchField.tsx`（TDesign 若在后续版本补上 `aria-checked`，删掉 `data-switch-value` 即可，调用方无需改动）。

其余控件不需要这种例外：`Input` / `Textarea` 的 `aria-label` 与 `data-testid` 会落到内部输入元素，`InputNumber` / `Select` / `DatePicker` 通过 `inputProps` 透传，可访问名由外层 `label` 元素承载，测试用 `getByLabelText` 命中该 `label`、用 `getByTestId` 命中包装节点，`DatePicker` 的面板在 jsdom 下不展开，所以 AC 不依赖「在测试里点出日期」。

## 4. 接口桩与对接点

本单依赖的工单尚未交付，下列接口全部以桩实现，真实对接时替换对应文件即可，调用方无需改动：

| 桩文件 | 真实来源 | 对接点 |
| --- | --- | --- |
| `src/mock/positions.ts` | S2-WB 工作台组织与岗位字典 | `GET /api/v1/dicts/positions?q=` 返回 `{ code, name, dept_name }` |
| `src/mock/knowledgeDocs.ts` | S3-SOP-011 知识库 | `GET /api/v1/knowledge/search?q=&limit=` 返回 `{ id, title, doc_code }` |
| `src/mock/formRenderer.tsx` | S3-SOP-022 输出表单渲染器 | 组件 `FormRenderer` 的 props 为 `{ schema, options, onChange }`，交付后改为导入真实包 |
| `src/components/BusinessDatePicker.tsx` 的 `BUSINESS_DATE_FIELDS` | S2-WB 业务对象元数据 | 业务对象的日期字段列表，按对象类型动态拉取 |
| `src/components/AssetsPanel.tsx` 的 `SCRIPT_VARIABLES` | 业务对象字段与步骤上下文字典 | 话术变量目录 |

提交给后端的结构由 `toStepPayload(step)` 归一化：字段名用 snake_case，`time_rule` 里带 `base`/`offset`/`unit`/`field_path`/`anchor_label`，检查项按界面顺序输出并过滤空行。条件单独由 `toConditionExpression(rows)` 输出 `{ operator: "and", rows: [...] }`。

## 5. 验收对照

| AC | 落法 | 证据 |
| --- | --- | --- |
| 1. 十种字段都能添加并在预览中渲染（截图） | 添加面板由 `FIELD_TYPES` 生成十个按钮，右侧预览用 `FormRenderer` 遍历 schema 渲染 | `docs/screenshots/04-field-*.png` 至 `13-field-*.png` 逐字段一张，`14-designer-all-ten.png` 十种同时存在，清单见 `docs/checks/ac1-screenshots.md` |
| 2. 时限预览文字在三种基准下都正确（单元测试） | `buildPreview` 同源产出文字与到期时刻；工作日 / 工作小时默认跳周末 | `tests/timeRule.test.ts`（34 例）、`tests/calendar.test.ts`（19 例）、`tests/stepPanel.test.tsx` 逐字断言三种基准的预览文字，实测矩阵 `docs/checks/ac2-time-rule-matrix.md` 共 63 行 |
| 3. 生成的 output_schema 与期望 JSON 快照一致（测试） | 十种字段各一个实例生成 schema，与仓库内 `tests/fixtures/expected_schema.json` 逐字节比对 | `tests/outputSchema.test.ts`（16 例）、`tests/schemaCompat.test.ts` |
| 4. 条件编辑器只能选择六种运算符（单元测试） | 枚举闭集 + 下拉由此生成 + 校验拒绝第七种 | `tests/condition.test.ts`（25 例），含 `gt`/`lt`/`contains`/`not_in`/`like`/`EQ`/空串七种反向用例；`tests/stepPanel.test.tsx` 展开真实下拉读出恰好六项，并断言塞入第七种不会写入 |

测试共 **8 个文件 143 条用例**，全部通过：`calendar` 19 / `timeRule` 34 / `condition` 25 / `outputSchema` 16 / `designer` 17 / `stepPanel` 16 / `schemaCompat` 15 / `matrix` 1。

## 6. 已知边界

* 引的是 TDesign 全量组件与样式，构建产物因此偏大（js 665.70 kB / gzip 193.92 kB，css 252.33 kB / gzip 27.45 kB）；真实接入时可改为按需加载，本单为保证控件行为一致没有做 tree-shaking 优化。
* 只做前端与 mock，不落库、不鉴权；`output_schema` 只是生成与结构校验，不做完整 JSON Schema 校验。
* `formRenderer.tsx` 是 S3-SOP-022 的桩，控件样式与交互尽量贴近真实渲染器，但不保证 1:1；真实渲染器交付后以替换文件为准。
* 节假日集合与调休表按 `CalendarOptions` 传入，本仓库不带任何真实节假日数据，测试统一使用虚构日期。
* 知识文档与岗位字典的桩数据是固定的虚构条目，检索按关键字包含匹配，不模拟分页与排序。

## 7. 数据与合规

演示数据（会员、活动、岗位、知识文档、话术变量）全部虚构，不含真实人名、企业名、手机号或地址。工程不引入任何向境外发送数据的第三方 SDK；构建与运行只用本地依赖。截图取证脚本仅访问本机预览服务器。
