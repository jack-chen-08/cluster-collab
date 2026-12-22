# 工艺 AI 共创 + C2M 柔性定制平台（一期 · 可运行仓库）

面向**区域特色产业**（黄金珠宝 / 古典硬木家具优先）的 AI 赋能一期工程：把 AI 概念稿接入**授权可查的纹样库**、**可制造性判定**与**可结算的 C2M 订单链路**，并用同一套代码通过配置服务多个行业，附出海增长栈与文化 IP 管线。

> 这是一个**可运行的后端 + 浏览器控制台**，不是方案 PPT。每条验收都有具名 pytest 用例与 `evidence/` 里的真实输出。
> 演示数据全部为**合成 / 脱敏**数据；没有真实客户、患者或工厂机密。

---

## 1. 30 秒启动

```bash
python scripts/dev.py
```

上面这一条命令会：检查 Python（≥3.11）→ 缺依赖时自动建 `.venv` 并安装 → 执行 Alembic 迁移 → 写入演示数据 → 启动服务。

启动后：

| 入口 | 地址 |
| --- | --- |
| 交付控制台（**四条主流程可点**） | http://127.0.0.1:8010/console |
| Swagger 接口文档 | http://127.0.0.1:8010/docs |
| 健康检查（数据库 + LLM provider） | http://127.0.0.1:8010/healthz |

实测输出（`evidence/startup.txt`）：

```
[migrate] database=sqlite:///.../var/craft.db
[migrate] head reached
[seed] {'patterns_created': 4, 'patterns_existing': 0, 'studio_sessions': 1}
  Craft C2M platform
  API      http://127.0.0.1:8010
  Swagger  http://127.0.0.1:8010/docs
  Console  http://127.0.0.1:8010/console
  Health   http://127.0.0.1:8010/healthz
  DB       sqlite :: sqlite:///.../var/craft.db
  LLM      mock
INFO:     Uvicorn running on http://127.0.0.1:8010 (Press CTRL+C to quit)
```

其他入口：

```bash
python -m pytest -q                              # 全部自动化测试
python tools/judge_manufacturability.py          # 10 个概念的工艺判定表（离线，10/10）
python tools/demo_walkthrough.py --base-url http://127.0.0.1:8010   # 真实 HTTP 走通四条主流程
python scripts/collect_evidence.py               # 重新生成 evidence/
```

---

## 2. 四条主流程（控制台可点，HTTP 可复跑）

1. **AI 创意工作站**：输入文字简报 + 工艺方向 → 结构化概念（名称 / 造型 / 纹样 / 配色 / 适用工艺 / 系列化），并生成可查看的 SVG 概念预览。未配置模型时走**确定性 mock**，配置真实端点后同一 schema。
2. **纹样授权库**：入库强制带 `auth_source`（原创/已授权/公版/委托）与 `usage_scope`（商业/限量/内部/非商业）；缺字段直接拒绝，`licensed`/`commissioned` 还必须带授权凭证号。支持标签 + 关键词检索与"能否用于商业"的用途校验。
3. **可制造性评估**：工艺规则 + 设备能力建模，输出"能不能做 / 哪里做不了 / 改哪里"；10 个样例（含 3 个明确不可制造）与仓库内人工规则 10/10 一致；AI 初判后必须工艺师复核。
4. **C2M 订单链路**：下单 → 工艺单 → 工厂派单 → 生产 → 品控 → 发货 → 收货 → 分成结算；状态机、事件流、只追加金额台账可追溯，退款与争议路径有用例。

另有：企业 AI 服务层（2 个行业配置切换）、出海增长栈（zh/en 站点 + SEO + 询盘→CRM）、文化 IP 管线（双角色 + 短剧工作流 + 样片）。

---

## 3. 验收对照表

| 验收 | 实现位置 | 怎么验（命令） | 预期输出 |
| --- | --- | --- | --- |
| **验收 0** 成果优先：仓库 + 启动说明 | `README.md`、`app/`、`web/console.html` | `python -m pytest tests/test_acceptance_00_repository.py -q` | `4 passed`；README 含一键命令且控制台可访问 |
| **验收 1** 干净机器可启动，四条主流程可点通 | `scripts/dev.py`、`app/modules/{studio,patterns,manufacturability,c2m}`、`web/console.html` | `python scripts/dev.py` → 打开 `/console`；或 `python -m pytest tests/test_acceptance_01_flows.py -q` | `1 passed`；控制台四个标签页可完成对应流程 |
| **验收 2** 纹样入库强制校验授权来源与使用范围（正反例） | `app/modules/patterns/` | `python -m pytest tests/test_patterns.py tests/test_acceptance_02_patterns.py -q` | 正例 201；缺字段 422 `PATTERN_AUTH_FIELDS_MISSING` 且未落库 |
| **验收 3** 可制造性 10 样例（3 个不可制造）10/10 与人工规则一致 | `app/modules/manufacturability/`、`app/data/manufacturability/`、`tools/judge_manufacturability.py` | `python tools/judge_manufacturability.py` | 末行 `10/10 与人工工艺规则一致`，退出码 0 |
| **验收 4** C2M 全链路 + 退款/争议用例 | `app/modules/c2m/` | `python -m pytest tests/test_c2m.py tests/test_acceptance_04_c2m.py -q` | 全绿；`/orders/{id}/ledger` 的 `balanced=true` |
| **验收 5** 2 个行业共用一套组件，配置切换 + FDE 手册 | `app/modules/enterprise/`、`app/data/enterprise/industries/*.yaml`、`docs/fde/` | `python -m pytest tests/test_enterprise.py tests/test_acceptance_05_enterprise.py -q` | 两个行业同一请求形状均可用；新增 YAML 即新增行业 |
| **验收 6** 多语言站点 + SEO + 询盘→CRM 端到端 | `app/modules/growth/` | `python -m pytest tests/test_growth.py tests/test_acceptance_06_growth.py -q` | 站点落盘 zh/en 页面；询盘→线索→阶段推进→跟进闭环 |
| **验收 7** 双角色手册 + 资产库 + 短剧工作流 + 样片 + 授权/质量规范 | `docs/ip/`、`app/modules/ip/`、`media/ip/sample_film.mp4` | `python tools/make_sample_film.py --approve-all`（演示批处理；正常流程须先经 API 逐场双人审核）；`python -m pytest tests/test_ip.py tests/test_acceptance_07_ip.py -q` | 生成 MP4（ffprobe 有视频流）；未审核场景拒绝出片（409） |
| **验收 8** 四处核心逻辑有单元测试，一条命令全绿 | `tests/test_patterns.py`、`test_manufacturability.py`、`test_c2m.py`、`test_acceptance_08_core_unit_tests.py` | `python -m pytest -q` | 末行 `N passed` |
| **验收 9** 文档与实现一致 | `README.md`、`docs/`、`docs/openapi.json` | `python -m pytest tests/test_acceptance_09_docs_consistency.py -q` | 文档命令均指向真实文件；OpenAPI 快照与运行应用一致 |
| **验收 10** 合规：合成数据、传统文化不主张独占 | `docs/ip/*`、`app/data/`、`tests/test_acceptance_10_compliance.py` | `python -m pytest tests/test_acceptance_10_compliance.py -q` | 无真实个人信息/机构名/密钥；IP 文档写明不主张独占 |

> 注：验收 9 的 `docs/openapi.json` 由 `python scripts/collect_evidence.py` 从运行中的应用重新生成；若手工改了接口忘记更新，这条测试会失败——这是有意设计的"文档漂移报警"。

---

## 4. 模块与接口速览

| 模块 | 关键接口 | 说明 |
| --- | --- | --- |
| 创意工作站 | `POST /studio/concepts`、`GET /studio/concepts/{id}/preview.svg` | mock 确定性生成；`CRAFT_LLM_PROVIDER=openai_compatible` 可切真实端点，失败自动回退并标注 |
| 纹样授权库 | `POST /patterns`、`GET /patterns`、`POST /patterns/{id}/usage-check` | 授权字段门禁；用途校验（含过期） |
| 可制造性 | `POST /manufacturability/assessments`、`POST /manufacturability/assessments/{id}/review`、`GET /manufacturability/rulebook` | 规则引擎 + 两层复核；规则 YAML 可维护 |
| C2M 订单 | `POST /orders`、`POST /orders/{id}/{action}`、`GET /orders/{id}/ledger` | 状态机 + 事件流 + 分摊台账 + 退款/争议 |
| 企业服务层 | `GET /enterprise/industries`、`POST /enterprise/{industry}/agent/ask`、`POST /enterprise/{industry}/workflows/{id}/run` | 行业=配置；知识库检索带引用；工作流可跑 |
| 出海增长栈 | `POST /growth/sites`、`POST /growth/inquiries`、`POST /growth/inquiries/{id}/advance` | zh/en 静态站 + SEO + 询盘进 CRM |
| IP 管线 | `GET /ip/characters`、`POST /ip/pipelines/runs` | 双角色 + 7 阶段短剧管线（内容审核为硬门禁） |

完整机器可读契约：`docs/openapi.json`；人读版本：`docs/api.md`；交互式：`/docs`。

---

## 5. 非程序员维护面

| 文件 | 作用 |
| --- | --- |
| `app/data/manufacturability/rules.yaml` | 工艺规则、阈值、严重级别、修复建议（珠宝镶嵌/铸造/錾刻，硬木榫卯/雕刻/表面处理） |
| `app/data/manufacturability/equipment.yaml` | 企业设备能力（**合成样例**，不是真实设备清单） |
| `app/data/manufacturability/samples.yaml` | 10 个概念样例 + 人工预期结论 |
| `app/data/c2m/settlement.yaml` | 定金比例与五方分成（basis points，合计 10000） |
| `app/data/enterprise/industries/*.yaml` | 行业知识库、智能体提示、工作流；**加一个文件即多一个行业** |
| `app/data/patterns/catalogue.yaml` | 可入库纹样及其授权信息 |
| `app/data/ip/*.yaml` | 双角色设定与 EP01 分镜/审核状态 |

改完 YAML 重启服务即可生效，无需改 Python。

---

## 6. 可制造性 10 个样例结果

| 样例 | 名称 | 结论 | 阻断规则 | 为什么 |
| --- | --- | --- | --- | --- |
| J-01 | 潮汐信标·蜂鸟胸针 | 可制造 | — | 爪壁 0.9mm ≥ 0.6mm，设备具备铸造 + 镶嵌 |
| J-02 | 浪脊·包镶耳钉 | 可制造 | — | 包镶壁 0.8mm，宝石尺寸在设备上限内 |
| J-03 | 细羽·轻量耳钉 | **不可制造** | `JEW-PRONG-WALL-MIN` | 爪壁 0.35mm < 0.6mm，铸造后锉修易断爪；建议加厚到 ≥0.8mm 或改包镶 |
| J-04 | 潮痕·錾刻浮雕戒 | 可制造 | — | 壁厚 2.0mm、錾深 0.9mm，剩余 1.1mm ≥ 0.8mm |
| J-05 | 海雾·空心吊坠 | 可制造 | — | 铸造壁厚 0.9mm ≥ 0.8mm |
| H-01 | 榫卯圈椅扶手 | 可制造 | — | 含水率 10%、榫深 12mm，满足榫卯与烘干要求 |
| H-02 | 浪纹木雕茶盘 | 可制造 | — | 雕深 8mm ≤ 12mm，壁厚 35mm |
| H-03 | 整板·长餐桌 | **不可制造** | `WOOD-MOISTURE-MAX-PCT` | 含水率 16% > 12%，本地无恒温烘干窑，开裂风险高；建议先烘干至 8–10% 或改拼板 |
| H-04 | 燕尾榫储物柜 | 可制造 | — | 板厚 18mm ≥ 15mm，燕尾榫可用三轴 + 手工修配 |
| H-05 | 双曲·曲面屏风 | **不可制造** | `EQUIP-PROCESS-UNAVAILABLE` | 需要五轴 CNC，企业只有三轴；建议改分段曲面或外协 |

判定结果可用一条命令复跑，且与 `docs/manufacturability/craft_rules.md` 的人工规则表逐行对应：

```bash
python tools/judge_manufacturability.py
```

---

## 7. 目录结构

```
.
├── README.md                  # 本文档
├── app/
│   ├── main.py                # 应用工厂：装配 7 个模块 + /healthz + /console
│   ├── config.py db.py models.py
│   ├── core/                  # 错误信封、金额分摊、ID、YAML 加载、审计
│   ├── modules/               # studio / patterns / manufacturability / c2m / enterprise / growth / ip
│   ├── data/                  # ★ 规则、设备、行业、样例、分镜（非程序员维护）
│   └── static/ip/             # 自制占位角色素材
├── migrations/                # Alembic：upgrade / downgrade 均可跑
├── scripts/
│   ├── dev.py                 # 一键启动（本文第 1 节）
│   ├── seed.py                # 幂等演示数据
│   └── collect_evidence.py    # 重新生成 evidence/
├── tools/
│   ├── judge_manufacturability.py   # 10 样例判定 CLI（离线）
│   ├── demo_walkthrough.py          # 真实 HTTP 走通四条主流程
│   └── make_sample_film.py          # IP 短剧样片生成
├── web/console.html           # 交付控制台（四条主流程可点）
├── docs/                      # 架构 / 接口 / 模块 / FDE / IP / 工艺规则
├── evidence/                  # 真实命令输出 + MANIFEST（sha256）
├── media/ip/sample_film.mp4   # IP 样片（程序化占位影像）
├── tests/                     # pytest（含验收 0–10 具名用例）
├── requirements*.txt  alembic.ini  Dockerfile  docker-compose.yml
```

---

## 8. 技术栈与模型成本口径

- **后端**：Python 3.11+、FastAPI、SQLAlchemy 2.x、Alembic、Pydantic v2；SQLite 默认 / PostgreSQL 可选（`CRAFT_DATABASE_URL`）。
- **前端**：单文件零构建控制台（`web/console.html`），不引入 npm 依赖，方便客户内网直接打开。
- **AI**：默认确定性 mock（零 API 成本、可离线验收）；配置 `CRAFT_LLM_PROVIDER=openai_compatible` + `CRAFT_LLM_BASE_URL/API_KEY/MODEL` 后走真实 chat-completions。按每概念 1 次约 1.5k input / 1.2k output tokens 估算，一期验收流量（数百概念）成本在数美元量级；具体单价按客户选定模型结算，报价未含模型订阅费。
- **视频样片**：Pillow 逐帧合成 + ffmpeg 编码，无生成模型费用；真实 AI 影像/TTS 属二期（见"不含"）。

---

## 9. 测试与证据

```bash
python -m pytest -q
python scripts/collect_evidence.py
```

- `evidence/pytest.txt`：完整输出与退出码；
- `evidence/manufacturability_10.txt`：10/10 判定表；
- `evidence/migrations.txt`：`upgrade → downgrade → upgrade` 真实输出；
- `evidence/demo_walkthrough.txt`：服务真跑起来后的四条主流程记录；
- `evidence/MANIFEST.json`：每个证据文件的 sha256。

---

## 10. 明确不含（做不到就说清）

1. **真实模型微调 / 训练**：只做推理封装与确定性 mock，不含 LoRA/微调、数据集清洗服务。
2. **真实工厂设备与 MES 对接**：设备能力与派单为合成样例与接口契约，不接真实 MES/ERP/打样机。
3. **真实支付与分账通道**：订单金额与分账进入账本模型，不对接微信/支付宝/银行分账，不做真实资金清算。
4. **真实多模态检索**：纹样检索为标签 + 关键词，不含图像向量检索/以图搜图。
5. **真实 TTS / AI 视频生成**：IP 样片为程序化占位影像 + 静音占位音轨，不含真人配音、口型同步与生成式视频。
6. **真实版权登记与法律意见**：授权合同为模板（非法律意见），不做版权登记、侵权鉴定。
7. **政策申报、财政资金测算、线下空间施工、医疗诊疗、需要本地资质主体的许可类业务**。
8. **生产级鉴权/多租户**：当前按角色字段做业务校验，未接 SSO/RBAC/租户隔离（二期）。
9. **Docker 路径未实测**：本机无 Docker daemon，`Dockerfile`/`docker-compose.yml` 仅提供等价路径；实测的一键启动是 `python scripts/dev.py`。

## 11. 当前限制（会被验收方挑的点，先写明）

- 工艺规则来自公开工艺常识 + 合成企业约束，**未经真实工艺师逐条签字**；规则表结构与复核接口已就绪，签字属于驻企阶段工作。
- 10 个样例的"人工预期"写在同仓库 YAML 中，严格说是**自证**；我们用"人工规则文档 + 引擎独立计算 + 逐条比对"降低自证色彩，但真实项目需第三方工艺师盲评。
- 询盘→CRM 为单租户轻量实现，字段按外贸常用字段定义，未接企业微信/飞书/Shopify。
- 多语言只有 zh/en；SEO 元数据齐备但站点模板为演示级，未做真实 CDN/ISR/多币种结算。
- 未做压测与并发调优；SQLite 仅用于演示，PostgreSQL 为生产路径（迁移已兼容，未在真实 PG 实例上跑 CI）。
- 仓库内提交的 `media/ip/sample_film.mp4` 是为演示用 `--approve-all` 渲染的：EP01 的 s06 故意保留 `pending` 以证明"未审核不得出片"的门禁，`media/ip/review_log.json` 如实记录 `demo_override` 与 `dual_review.satisfied=false`；按正常流程通过 API 逐场双人审核后渲染，`satisfied` 会为 `true`（有对应用例）。

---

## 12. 部署（PostgreSQL / 容器）

```bash
# PostgreSQL
export CRAFT_DATABASE_URL="postgresql+psycopg://craft:craft@127.0.0.1:5432/craft"
python -m alembic upgrade head
uvicorn app.main:app --host 0.0.0.0 --port 8010

# 容器（等价路径，未在本机实测）
docker compose up --build
```

生产前需补：反向代理与 TLS、真实鉴权、对象存储（媒体）、日志与指标、备份策略。这些不在本期范围。

---

## 13. 报价与里程碑对齐（供投标使用）

| 里程碑 | 本仓库已具备 | 待驻企补齐 |
| --- | --- | --- |
| M1 架构与数据契约 + 可制造性规则建模 | 迁移、接口契约、规则 YAML、10 样例、两层复核 | 真实工艺师签字、设备清单替换 |
| M2 C2M 链路 + 纹样授权库 | 状态机、台账、退款/争议、授权门禁 | 真实工厂/支付对接 |
| M3 企业服务层 2 行业 + 出海栈 | 配置驱动组件、站点/SEO/CRM | 客户 CRM 对接、真实域名与内容 |
| M4 IP 管线 + 样片 + 验证记录 | 双角色手册、资产规范、7 阶段管线、样片 | 真实拍摄/配音/授权签署 |

本仓库即为 M1–M4 的**可运行骨架与验证基线**，不是最终生产系统。详见 `docs/architecture.md` 的"扩展路径"。
