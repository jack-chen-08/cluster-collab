# 2187 会员空间小程序 · 地图街道企业弹层与列表 / 地图切换

> 微信原生小程序 + TypeScript + TDesign 小程序组件。工单 2187（S3-MINI-044）。
> 仓库：https://github.com/liaoyuqing/clawhunt-2187-map-street-sheet （公开，匿名可读）。
> 交付提交：main 分支最新提交，具体 commit sha 与平台交付正文 `2187-v1.md` 中记录的一致；本仓库不含任何真实企业或个人信息。

## 一、这次交付了什么

| 能力 | 落点 |
| --- | --- |
| 街道企业弹层：半屏、上滑全屏、下滑收起、游标分页、空态、错误重试 | `miniprogram/components/street-enterprise-sheet/` |
| 列表 / 地图分段切换：保留筛选与滚动位置、首次懒加载、hidden 保活、视图记忆 | `miniprogram/pages/resource/index.*` |
| 地图视图：示意街区、街道点击上报、已加载计数 | `miniprogram/components/street-map/` |
| 企业卡片 compact 尺寸 | `miniprogram/components/enterprise-card/` |
| 空态组件 | `miniprogram/components/no-result/` |
| 纯逻辑与组件逻辑单测 | `tests/`（70 例） |
| 一键状态台账、证据校验、截图脚本 | `scripts/` |

五个验收状态截图（`docs/checks/`）：

| 状态 | 截图 |
| --- | --- |
| 列表视图 | ![列表视图](docs/checks/resource-list.png) |
| 地图视图 | ![地图视图](docs/checks/resource-map.png) |
| 弹层半屏 | ![半屏](docs/checks/street-sheet-half.png) |
| 弹层全屏 | ![全屏](docs/checks/street-sheet-full.png) |
| 弹层空态 | ![空态](docs/checks/street-sheet-empty.png) |

## 二、依赖与安装

- Node.js 18 以上（实测 v26.13.1），npm 11.x。
- 运行依赖：`tdesign-miniprogram@1.18.0`（构建 npm 后落在 `miniprogram/miniprogram_npm/`）。
- 开发依赖：`typescript@5.9.3`、`vitest@3.2.7`、`esbuild@0.25.x`、`miniprogram-api-typings@4.1.0`、`@types/node@22.x`。

```bash
npm install
```

## 三、单测、类型检查与证据

```bash
npm run typecheck   # tsc --noEmit，期望退出码 0
npm test            # vitest，期望 5 个测试文件、70 例全过
npm run verify      # 重新记录 typecheck/test 日志、生成状态台账、校验截图与 README
```

`npm run verify` 依次执行：

1. `npm run record`：把 `typecheck` 与 `vitest` 的真实输出写入 `docs/checks/typecheck.log`、`docs/checks/test.log`、`docs/checks/env.log`；
2. `npm run checks`：用 esbuild 编译 `scripts/checks-entry.ts`，跑 6 段状态断言，写 `docs/checks/resource-states.log` 与 `docs/checks/api-calls.log`；
3. `npm run evidence`：校验上述日志与 5 张截图，输出 `docs/checks/evidence.log`（`evidence.failed = 0`）。

测试覆盖与验收标准对应关系：

| 验收标准 | 用例文件 | 断言要点 |
| --- | --- | --- |
| AC2 切换前后筛选不变 | `tests/view-switch.spec.ts` | 切换前 `store.getFilter()` 与切换后逐字段相等，`filterCount` 不变，`listScrollTop` 保留 |
| AC3 第二次切地图不重建 | `tests/view-switch.spec.ts` | 第一次 `mountedNow=true` 且 patch 含 `mapEverShown`；第二次 `mountedNow=false`、patch 不含该键；`mapMountCount=1` |
| AC4 恢复上次视图 | `tests/view-switch.spec.ts` | 视图写入 `resource:last-view:v1`；新建页面控制器后 `view=map`、`mapEverShown=true` |
| AC1 截图 | `scripts/capture.mjs` → `docs/checks/*.png` | 五个状态均来自页面真实渲染 |

## 四、在微信开发者工具里运行

1. 打开微信开发者工具，导入本仓库根目录（`project.config.json` 已配置 `miniprogramRoot=miniprogram/`、TypeScript 编译插件、npm 手动构建）。
2. AppID 使用自己的测试号即可；`project.config.json` 中的 appid 只用于本机取证，导入后可替换。
3. 菜单「工具 → 构建 npm」生成 `miniprogram/miniprogram_npm/`（仓库不提交该目录）。
4. 编译后进入 `pages/resource/index`。

页面内置联调入口，全部通过查询参数 `dev=` 进入，入口只调用页面公开方法，与手工点击走同一条渲染路径：

| 参数 | 效果 |
| --- | --- |
| `dev=view:list` / `dev=view:map` | 直接进入列表 / 地图视图 |
| `dev=filter:demo` | 预置一组筛选条件（软件服务 + 高成长 + 最新） |
| `dev=scroll:840` | 恢复列表滚动位置到 840rpx |
| `dev=sheet:ST-101` | 打开创意大街企业弹层（半屏） |
| `dev=sheet:ST-103` | 打开会展北路企业弹层（0 家，空态） |
| `dev=view:map,sheet:ST-101,stage:full` | 打开弹层并直接展开为全屏 |

组合用英文逗号分隔，例如 `dev=view:map,filter:demo,sheet:ST-101,stage:full`。多个参数顺序无关。

`project.config.json` 的编译模式里已预置上述 6 个入口，可直接从工具栏下拉选择。

## 五、截图复现

前提：开发者工具已启动并登录、项目已导入且窗口打开、npm 已构建。然后：

```bash
node scripts/capture.mjs                # 五个状态全部重拍
node scripts/capture.mjs stage-half     # 只拍半屏
```

可用环境变量：`WECHATIDE_CLI`（CLI 路径）、`WECHATIDE_CLIENT`（隔离位，默认 `dsh-5`）、`USERPROFILE`（登录用户目录）。脚本逐个 `simulator_open_page` → 等待 4 秒渲染 → `simulator_screenshot --optimize false` 写 PNG，最后打印 `shots=5 ok=5 fail=0`。

## 六、mock 接口与契约

`miniprogram/services/mock/api.ts` 实现两个接口，`USE_MOCK=true` 时由 `getMapApi()` 返回：

- `GET /api/mini/map/streets`：返回 `{ items: [{ code, name, enterpriseCount, xPct, yPct, widthPct, heightPct }] }`，供地图渲染街区。
- `GET /api/mini/map/streets/{street_code}/enterprises?cursor=&limit=`：返回 `{ items, nextCursor, hasMore, total }`。
  - `limit` 夹紧到 1..20，默认 6；
  - `cursor` 形如 `ST-101@6`，非法游标返回 `INVALID_CURSOR`；未知街道返回 `STREET_NOT_FOUND`；
  - 每次调用记录到 `calls`（path + query），供状态台账断言分页与筛选参数；
  - `forceNextError()` 可让下一次请求返回网络错误，用于重试路径验证。

筛选参数 `enterprise_id` 由弹层点选企业后写入 `stores/resource-filter.ts`，列表侧按该字段过滤；点「清空」只清除企业筛选，不影响行业、标签与排序。

## 七、目录结构

```text
miniprogram/
  app.ts / app.json / app.wxss
  config.ts                     # USE_MOCK、MOCK_LATENCY_MS、API_BASE_URL
  components/
    enterprise-card/            # 企业卡片，compact / medium
    no-result/                  # 空态
    street-map/                 # 街区示意图，street-tap / mounted
    street-enterprise-sheet/    # 半屏弹层、分页、手势
  domain/                       # 纯逻辑：filters、view-mode、sheet、dev-params、types
  pages/resource/               # 会员资源页：分段控件、列表、地图、筛选面板
  services/                     # api.ts + mock/api.ts + mock/data.ts
  stores/                       # resource-filter、storage
tests/                          # vitest 用例
scripts/                        # checks-entry、gen-checks、record、capture、check-evidence
docs/checks/                    # 证据：日志与截图
```

## 八、与相邻工单的对接点

- 资源列表数据与筛选沿用同阶段资源列表工单的 `resourceList()` 形状（`id / type / title / summary / company / industry / distanceMeters / tags`）。若同批仓库合并，只需替换 `services/mock/data.ts` 的数据来源，页面与领域层不改。
- 地图侧新增的 `streetList()` 与 `streetEnterprises()` 是独立函数，后端就绪后把 `services/api.ts` 里两个 `USE_MOCK` 分支换成真实请求即可，签名不变。
- 弹层对外只暴露 `open(street)`、`setStage("half" | "full")`、`close()` 三个方法，父页面通过 `enterprise-select` / `close` 事件对接；企业详情页接入时在 `pages/resource/index.ts` 的 `onSheetEnterpriseSelect` 里追加跳转即可。

## 九、已知限制

1. 地图用自绘街区示意图而非原生 `map` 组件：原生地图需要已备案 AppID 与腾讯位置服务配额，离线与匿名审核环境无法稳定渲染。示意图保留「街道 → 家数 → 点击上报」的交互契约，真实底图接入时只替换 `components/street-map` 内部渲染，`street-tap` 事件与页面逻辑不变。
2. 滚动位置以 `bindscroll` 实时记录、`scroll-top` 回填；小程序 `scroll-view` 在极短列表下不会触发滚动事件，此时记录值为 0，符合预期。
3. mock 数据均为虚构企业，延迟固定 120ms，用于覆盖 loading 态；真实接口接入后删除 `MOCK_LATENCY_MS` 即可。
4. 截图来自微信开发者工具模拟器（293×633 原始分辨率），未做放大，以免失真。