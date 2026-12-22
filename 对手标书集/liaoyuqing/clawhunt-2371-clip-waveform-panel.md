# 切片脚本面板与波形区间调整（S5-IP-035）

会员空间平台 · 个人 IP 内容助手工作台里的切片脚本面板。页面路径：

```
/workbench/ip/projects/:projectId/clips
```

同一个页面按嘉宾授权分两种形态：授权含切片范围时可编辑（默认 prj_1001），
授权范围仅含人物肖像与宣发时整页只读并给出「嘉宾未授权切片使用」提示（prj_1002）。

![切片面板](docs/screenshots/02-duration-25s-invalid.png)

## 功能

- 每条切片卡片：标题、开头钩子（≤18 字）、封面文字（≤12 字）、推荐理由、版本号。
- 卡片内嵌波形，两个手柄可拖动；拖拽过程中实时刷新时长，松手后吸附到最近的句子边界。
- 时长不在 30–60 秒内时时长文案标红、显示「不在 30–60 秒内，保存不可用」，保存按钮禁用。
- 「试听区间」只播放两个手柄之间的音频，到达区间终点自动停止并显示采样与越界计数。
- 字幕行每行 ≤16 字，超出即标红并计入保存阻塞项。
- 页底丢弃切片列表，标注 duration / sensitive 原因，可一键恢复为草稿。
- 未授权时整页只读：手柄 aria-disabled、输入框 disabled、所有按钮禁用、横幅提示。
- 操作：保存人工版本、重新生成单条、提交复核（存在不合规切片时复核按钮禁用）。

## 技术栈

- 前端：React 18 + TypeScript 5 + Vite 5 + TDesign React 1.19，波形为内联 SVG。
- 后端：Python 3.11 + FastAPI 0.115，本单按需求用内存态 mock 数据（`接口先用 mock`）。
- 测试：Vitest（纯函数单测）、pytest（接口契约）、Playwright（真实浏览器取证）。

## 目录结构

```
server/
  app/main.py          FastAPI 路由与请求校验（时长/字数/授权/复核闸门）
  app/mock_store.py    虚构的项目、切片、句子边界、丢弃切片种子数据
  app/audio.py         生成 120 秒 22.05kHz WAV（支持 Range 请求）
  tests/test_api.py    15 条接口测试
web/
  src/lib/snap.ts      句子边界吸附纯函数（含并列取更早边界、最小间隔约束）
  src/lib/duration.ts  时长区间、时长格式化、字数统计（按用户可见字符）
  src/lib/clipRules.ts 保存阻塞项汇总（渲染与校验共用同一份规则）
  src/components/WaveformRange.tsx  波形、手柄、指针与键盘交互
  src/pages/ClipsPage.tsx           页面状态、音频试听采样、保存/重生成/复核
  e2e/                 Playwright 配置与 5 条 AC 用例（截图 / 录屏落盘）
docs/                  取证产物：screenshots、recording、checks
```

## 环境要求

- Node.js ≥ 20（实测 26.13.1）、npm ≥ 10（实测 11.20）
- Python 3.11+

## 运行

### 1. 后端（端口 8107）

```bash
cd server
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m uvicorn app.main:app --host 127.0.0.1 --port 8107
```

健康检查：

```bash
curl -s http://127.0.0.1:8107/api/v1/health
# {"status":"ok","version":"1.0.0"}
```

### 2. 前端开发服务（端口 5177，/api 代理到 8107）

```bash
cd web
npm ci
npm run dev
```

浏览器打开 <http://127.0.0.1:5177/workbench/ip/projects/prj_1001/clips>。
后端地址可用 `CLIP_API_TARGET` 覆盖（默认 `http://127.0.0.1:8107`）。

### 3. 生产构建与预览（端口 4173，e2e 用的就是这套）

```bash
cd web
npm run build
npm run preview -- --host 127.0.0.1 --port 4173
```

## 数据与迁移

本单接口是内存 mock：没有表结构，也没有迁移脚本。种子数据在 `server/app/mock_store.py`
（2 个项目、5 条切片、36 个句子边界、3 条丢弃切片），进程启动即加载，重启进程就等于回到初始数据。
需要重置现场时执行：

```bash
# 停掉 uvicorn 后重新启动即可，数据回到种子状态
python -m uvicorn app.main:app --host 127.0.0.1 --port 8107
```

音频不落库：`app/audio.py` 首次请求时合成 120 秒 WAV 并缓存到 `server/.audio-cache/`（已在 .gitignore 中忽略）。

## 测试

### 类型检查与单测

```bash
cd web
npx tsc --noEmit
npm run test
```

真实输出：

```
TSC_EXIT=0
 ✓ src/lib/duration.test.ts (8 tests) 12ms
 ✓ src/lib/clipRules.test.ts (8 tests) 14ms
 ✓ src/lib/snap.test.ts (17 tests) 20ms
 Test Files  3 passed (3)
      Tests  33 passed (33)
```

### 后端接口测试

```bash
cd server
python -m pytest
```

真实输出：

```
...............                                                          [100%]
15 passed, 1 warning in 0.70s
```

### 端到端（Playwright，真实浏览器 + 真实音频）

```bash
cd web
npx playwright install chromium   # 首次运行才需要
npm run e2e
```

`e2e/playwright.config.ts` 会在 8107/4173 没有服务时自动拉起后端与 preview；已有服务则直接复用。
运行前需先 `npm run build`，因为 preview 服务的是构建产物。

真实输出：

```
Running 5 tests using 1 worker
  ok 1 e2e\tests\01-snap.spec.ts:14:1 › AC1 松开手柄后吸附到最近的句子边界 (2.9s)
  ok 2 e2e\tests\02-duration.spec.ts:14:1 › AC2 25 秒与 65 秒时长标红且保存按钮不可用 (4.9s)
  ok 3 e2e\tests\03-unauthorized.spec.ts:13:1 › AC3 授权范围不含切片时整页只读且不可编辑 (2.2s)
  ok 4 e2e\tests\05-actions.spec.ts:4:1 › 05 保存人工版本、重新生成单条与提交复核闸门 (2.7s)
  ok 5 e2e\tests\04-preview.spec.ts:7:1 › AC4 试听区间只播放起止手柄之间的音频 (12.5s)
  5 passed (33.9s)
```

用例会把取证产物写进 `docs/`：

| 产物 | 内容 |
| --- | --- |
| `docs/screenshots/01-snap-to-boundary.png` | 拖拽松手后吸附到 01:11 / 01:36 的卡片 |
| `docs/screenshots/02-duration-25s-invalid.png` | 25 秒：时长标红、保存禁用 |
| `docs/screenshots/02-duration-65s-invalid.png` | 65 秒：时长标红、保存禁用 |
| `docs/screenshots/03-unauthorized-locked-page.png` | 未授权整页只读 |
| `docs/recording/04-preview-range.webm` | 试听区间录屏 |
| `docs/checks/*.log` | 每条 AC 的采样、区间、版本号等数据 |

## 验收对照

| AC | 判据 | 取证 |
| --- | --- | --- |
| ① 松手吸附句子边界 | `web/src/lib/snap.test.ts` 17 条单测 + e2e 真实拖拽 | `01-snap.spec.ts`、`docs/checks/ac1-snap.log` |
| ② 25s/65s 标红且保存不可用 | 计算样式 `rgb(213, 73, 65)`、`data-save-disabled=true` | `02-duration.spec.ts`、两张截图 |
| ③ 未授权整页不可编辑 | 横幅 + 全部 input/button/handle 禁用 + 拖拽无效 | `03-unauthorized.spec.ts`、整页截图 |
| ④ 试听只播区间内 | 采样最小/最大落在起止之间、越界计数 0、到终点自动停 | `04-preview.spec.ts`、录屏 |

## 接口一览

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| GET | `/api/v1/health` | 健康检查 |
| GET | `/api/v1/ip/projects/{id}/workspace` | 项目、切片、丢弃切片、波形峰值 |
| GET | `/api/v1/ip/projects/{id}/clips/{clipId}/sentence-boundaries` | 句子边界（吸附目标） |
| POST | `/api/v1/ip/projects/{id}/clips/{clipId}/draft` | 保存人工版本 |
| POST | `/api/v1/ip/projects/{id}/clips/{clipId}/regenerate` | 重新生成单条 |
| POST | `/api/v1/ip/projects/{id}/clips/{clipId}/restore` | 丢弃切片恢复为草稿 |
| POST | `/api/v1/ip/projects/{id}/review` | 提交复核 |
| GET | `/api/v1/ip/projects/{id}/audio` | 源素材音频（支持 Range） |

保存接口的校验与前端同源：时长越界 422 `duration_out_of_range`、钩子 >18 字 422 `hook_too_long`、
封面 >12 字 422 `cover_too_long`、字幕行 >16 字 422 `subtitle_too_long`、未授权 403 `clip_not_authorized`、
存在不合规切片时提交复核 409 `clip_duration_blocking`。

## 数据说明

仓库内所有人物、节目、切片、字幕、品牌均为虚构示例数据，不含任何真实个人信息或企业信息。
