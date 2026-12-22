# 工作台供需发布表单（员工代录与 AI 预填）

会员空间平台 · 工作台 `/match/sd/new` 页面的前端实现。React 18 + TypeScript + TDesign，Vite 构建，Vitest + Testing Library 做单元测试，Playwright 采集 AC1 三种状态截图。

## 一、本页要解决的业务约束

1. 员工在客户群/电话里拿到一段口语描述，粘进「原文粘贴区」，点「AI 预填」，抽取结果写进表单；
2. 每个 AI 写入的字段旁显示置信度徽标（高 / 中 / 低），悬停可看原文依据片段并高亮；
3. 置信度低于 0.6 的字段整行标黄，必须逐项点「已核对」；
4. 字典类字段（发布企业、类型、行业、类别、预算档位、可见范围、期望对接时间）只能从下拉选择，页面上不存在自由文本输入；
5. 必填项未齐或低置信度未确认完，`提交审核` 保持禁用；
6. 本页**没有**「发布」按钮：只能保存草稿或提交审核，提交后进入审核与 AI 复核队列。

## 二、运行与测试

```bash
npm install

# 开发态
npm run dev            # Vite 开发服务器（端口 5191）

# 类型检查 + 生产构建（tsc --noEmit 与 vite build 串联）
npm run build

# 单元测试（AC2 / AC3 全部在 Node 侧跑通，不需要浏览器）
npm test               # 等价于 vitest run
npm run test:watch

# 本地预览构建产物（用于截图，监听本机 4191 端口）
npx vite preview --port 4191 --strictPort

# 采集 AC1 三种状态截图 + 机读证据（另开一个终端，先起上一步的预览）
# 第一个参数是上一步打印出来的预览地址，第二个参数是输出目录
python scripts/shots.py <预览地址> docs/shots
```

截图脚本只依赖 Playwright 的 Chromium：`pip install playwright && playwright install chromium`。

演示三种状态时用查询参数切换：`?scene=before` / `?scene=after` / `?scene=low`；不带参数等价于 `before`（在预览页地址后追加即可）。
这个参数只是给截图与评审复现用，测试用例都直接挂组件，不依赖 URL。

## 三、环境变量

本单是纯前端 + 接口桩，运行时不需要任何真实凭据。若接入真实后端，按下面的变量名读取配置，**只从环境变量取值，禁止写进代码或仓库**：

```
VITE_API_BASE_URL        后端 API 根地址
VITE_EXTRACT_ENDPOINT    AI 抽取接口地址
VITE_API_TOKEN           访问令牌（示例：<password>）
```

## 四、对接点（依赖 S2-WB 工作台前端框架，可先用桩）

全部接口桩集中在 `src/lib/mockApi.ts`，替换成真实实现时只改这一个文件的导出函数，组件不动：

| 桩函数 | 语义 | 真实接口契约 |
| --- | --- | --- |
| `fetchCompanies()` | 拉取 CRM 会员企业名录 | 返回 `{ id, name, industry, city }[]` |
| `runExtract(scene)` | AI 抽取原文 | 返回 `{ fields: { key, value, confidence, evidence: { snippet, start, end } }[], model, request_id }` |
| `saveDraft(payload)` | 保存草稿 | `POST /match/sd/draft`，payload 为 `toPayload()` 产出的 snake_case 结构 |
| `submitForReview(payload)` | 提交审核 | `POST /match/sd/submit`，同上 |

`src/lib/formModel.ts#toPayload` 负责把表单值转成接口 payload：`publisher_company_id / sd_type / industry / category / budget_tier / visibility / expected_window / summary / detail`。

## 五、目录结构

```
src/
  App.tsx                       演示外壳（侧边栏 + 场景种子）
  main.tsx                      入口，引入 TDesign 样式
  styles.css                    布局、徽标配色、标黄行样式
  types.ts                      FormValue / ExtractResult / 字典键类型
  lib/
    dictionaries.ts             行业、类别、预算档位、可见范围、期望时间等字典
    mockApi.ts                  接口桩 + 置信度分档函数 + 虚构企业名录
    formModel.ts                必填校验、字典白名单校验、抽取结果合并、payload 转换
  components/
    SupplyDemandForm.tsx        表单主体
    EvidenceHint.tsx            置信度徽标 + 原文依据浮层
scripts/shots.py                Playwright 截图与机读证据脚本
tests/
  ai-prefill.spec.tsx           AC1 用例
  dict-fields.spec.tsx          AC2 / AC3 用例
  helpers/fixtures.ts           测试夹具
docs/
  shots/ac1-before.png          预填前截图
  shots/ac1-after.png           预填后截图
  shots/ac1-low.png             低置信度提示截图
  checks/ac-frames.log          AC1 机读证据（AC编号｜状态项｜期望值｜实测值｜证据文件）
```

## 六、测试与证据复跑

```bash
npm run typecheck        # tsc --noEmit，应为 0 错误
npm test                 # 20 条用例全绿
```

关键用例与验收标准的对应：

- AC1：`tests/ai-prefill.spec.tsx` 9 条（预填前空态 / 预填后徽标与依据 / 低置信度标黄 / 阈值分界 / 字典外取值丢弃 / 未确认不给提交 / 依据可回溯 / 点击预填真调桩 / 无发布入口）
- AC2：`tests/dict-fields.spec.tsx` 5 条（七个字典字段均为下拉、无 textarea / 输入只读 / 自由文本不改变取值 / 已选值来自白名单 / 全页自由文本框恰好 2 个）
- AC3：`tests/dict-fields.spec.tsx` 5 条（空表单禁用 / 缺必填禁用 / 描述为空禁用且 200 字边界 / 低置信度逐项确认后放开 / 禁用时点击不弹确认框）

`docs/checks/ac-frames.log` 是截图类 AC 的机读证据，由 `scripts/shots.py` 每次运行重写；文件内每行格式为 `AC编号｜状态项｜期望值｜实测值｜证据文件`。

## 七、虚构数据声明

`src/lib/mockApi.ts` 里的 6 家会员企业、原文样例、抽取结果全部为虚构测试数据，不对应任何真实个人或企业；本仓库不含客户名称、不含任何真实凭据。
