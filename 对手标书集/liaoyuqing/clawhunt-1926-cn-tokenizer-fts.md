# 会员空间平台 · 中文分词与全文索引（S3-KB-012）

一个可直接运行的 Python 后端交付：在会员空间平台的知识库切片上，用**应用层中文分词**把文本写成 PostgreSQL `tsvector`，再用 **GIN 全文索引 + `tsquery`** 做关键词检索。

## 核心设计

全文检索走一条明确的链路：

```
原文 --jieba 分词(应用层)--> 空格拼接词元 --> to_tsvector('simple', 词元串) --> tsvector
查询 --jieba 分词--> 词元 --> tsquery(词间 OR / 短语段 AND) --> ts_rank_cd 排序
```

- **索引端**用 `jieba` 分词，去停用词、小写化后用空格拼接，交给 `to_tsvector('simple', ...)` 建向量。PG 的 `simple` 配置**不做中文分词**，分词完全由应用层控制，因此自定义词典/停用词能精确决定索引内容。
- **查询端**把查询串切成词元：普通多词之间是 **OR**（任一词命中即可），书名号 `《》`、引号 `“”「」『』` 包裹的片段是**短语段**，段内词之间是 **AND**（须全部命中）。查询用 `to_tsquery` 生成 `tsquery`。
- 检索用 `ts_rank_cd(tsv, query)` 打分，GIN 索引 `ix_kb_chunk_tsv_gin` 加速 `tsv @@ query` 谓词。

## 模块结构

| 路径 | 职责 |
| --- | --- |
| `app/config.py` | 环境变量配置 `Settings`（DSN、词典、停用词、批量大小、额外词典），`tokenizer_kwargs()` |
| `app/tokenizer.py` | 应用层分词：私有 `jieba.Tokenizer`，索引端与查询端两套切分、停用词、自定义词典、短语词元 |
| `app/tsquery.py` | 查询解析：`split_segments` 识别短语段，`parse_query` 产出 OR/AND 结构与 `tsquery` |
| `app/models.py` | SQLAlchemy 表模型 `kb_chunk`（含 `tsv`、软删除列、GIN/B-tree 索引） |
| `app/search.py` | `SearchFilters` 与 `search_keyword(query, filters, k, *, connection, engine, tokenizer)`，`ts_rank_cd` 降序 |
| `app/reindex.py` | 词典/停用词变更后按页批量重建 `tsv` 的 `reindex_all()` 与 CLI |
| `config/dict.txt` | 自定义词典：会所空间名与行业词，每行一个词（频率/词性） |
| `config/stopwords.txt` | 停用词表 |
| `migrations/` | Alembic 迁移（`0001_kb_chunk` 建表建索引） |
| `scripts/bench.py` | AC3 基准：生成虚构切片、跑查询、输出 p50/p95/p99 |
| `scripts/record_checks.py` | 生成 `docs/checks/` 下的 AC1/AC2/AC3/AC4 证据日志 |
| `tests/` | 61 个 pytest 用例（真实 PostgreSQL，无 SQLite 回退） |

## 配置

复制 `.env.example` 并按环境填写：

```
KB_DSN=postgresql+psycopg://postgres@127.0.0.1:55461/kb_demo
KB_DICT_PATH=config/dict.txt
KB_STOPWORDS_PATH=config/stopwords.txt
KB_EXTRA_DICT_PATHS=config/dict.local.txt
KB_REINDEX_BATCH=500
```

DSN 驱动固定为 `postgresql+psycopg`（psycopg 3）。测试用 `KB_TEST_DSN`（缺省回退 `KB_DSN`）。

## 建库与迁移

```
createdb kb_demo
alembic upgrade head
```

## 检索示例

```python
from app.config import Settings
from app.tokenizer import Tokenizer
from app.search import search_keyword

tokenizer = Tokenizer(**Settings.from_env().tokenizer_kwargs())
hits = search_keyword('会议室 预订', None, 10, engine=engine, tokenizer=tokenizer)
# -> [{'chunk_id': ..., 'score': ...}, ...]  按 ts_rank_cd 降序
```

## 索引重建

词典或停用词变更后，所有已存 `tsv` 需要重算：

```
python -m app.reindex --dict config/dict.txt --extra-dict config/dict.local.txt --batch-size 500
python -m app.reindex --dry-run          # 只统计，不写库
```

重建按主键分页游标推进，每页一条 `unnest(uuid[], text[])` 的集合式 `UPDATE`，不逐行提交。

## AC3 基准实测

`scripts/bench.py` 生成 10000 条虚构知识库切片、跑 200 次查询，复用同一已连接并预热的连接（模拟服务端连接池），结果写入 `docs/checks/ac3-bench.log`：

```
n=10000 queries=200
p50=17.54ms   p95=45.14ms   p99=104.69ms
min=4.91ms    max=247.7ms    mean=21.68ms
avg_hits=8.7  limit_ms=100
RESULT=PASS
```

p95 **45.14 ms** 远低于 100 ms 门槛。真实检索路径走 GIN `Bitmap Heap Scan`（`ix_kb_chunk_tsv_gin`），只扫描命中行而非全表；基准语料覆盖多个空间名、行业词与实体，保证查询选择性、贴近真实知识库的词法分布。

## 验收证据

`docs/checks/` 下四份日志由 `python -m scripts.record_checks` 对真实 PostgreSQL 16.4 真跑生成，均 `RESULT=PASS`：

| 日志 | 验收点 | 关键实测 |
| --- | --- | --- |
| `ac1-custom-dict.log` | 自定义词典词不被切碎、进入 tsvector | 路演厅/跨境电商/会员空间/招商手册 加载词典后整体成词；`dict_terms_loaded=81`；停用词生效 |
| `ac2-boost.log` | 双词切片排在单词切片之前 | 含两词切片 rank_cd=0.20 严格排第 0，单词切片=0.10 排其后 |
| `ac3-bench.log` | 1 万切片下 P95 < 100 ms | p95=45.14 ms |
| `ac4-reindex.log` | 词典更新后重建，新词可检索 | 重建前命中 0 → 重建后命中 1，扫描/更新 2 行，无空 tsv |

## 测试

```
KB_TEST_DSN=postgresql+psycopg://postgres@127.0.0.1:55461/kb_test python -m pytest -q
```

61 个用例全绿，覆盖分词（AC1）、查询解析、检索（AC2、过滤、软删除、k 截断、GIN 走索引）、重建（AC4）与基准工具。测试连接使用 `AUTOCOMMIT`，避免长事务锁阻塞重建。

## 依赖

见 `requirements.txt`：SQLAlchemy 2.0、Alembic、psycopg 3、jieba。运行环境 Python 3.11。
