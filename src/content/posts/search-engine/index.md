---
title: "《搜索镇建设物语》：从单机 PostgreSQL 到分布式搜索引擎的演进"
published: 2026-12-30
description: "从单机 PostgreSQL 及核心扩展（zhparser、pg_search、pg_trgm、pgvector）起步，经由清洗去重、倒排压缩、BM25F、混合检索与多阶段排序，逐步演进至分布式架构、高可用治理与离线/在线评测体系。"
image: ""
tags: [搜索引擎, PostgreSQL, 系统架构, pgvector, BM25]
category: "技术笔记"
draft: false
lang: ""
---
> 故事始于一间亮着台灯的小阁楼，桌面上只摊着几十份文件。每当小镇的藏书翻倍、来访者提出更挑剔的问题，旧的办法就会失效，新的结构也随之生长出来。
> 温柔属于这座渐渐亮起万家灯火的小镇，而撑起它的，是一步步看清问题本质的过程：数据结构如何组织，索引怎样缩小查找范围，排序怎样兼顾准确与公平，系统又如何在高并发与故障中保持从容。
>
> 前四卷以 **PostgreSQL 及其核心扩展** 作为统一的工程实现，用最少的组件把搜索的核心原理落实为可直接参考的 SQL；第五、六卷则顺着单机内存、磁盘与并发的真实限制，自然过渡到分布式扩展、容错隔离与持续评测体系。

---

## 序章 · 起步架构：PostgreSQL 与核心扩展

在文档量处于百万级以内、访问量还不高的阶段，直接引入消息队列、流计算、全文引擎、向量库与分析库五六套独立系统，往往会让团队把大部分精力消耗在数据双写、权限同步与跨多台机器排查问题上。

PostgreSQL 的扩展机制提供了一条更克制的起步路径：在同一个关系型数据库内，同时维护原文、权限、词法倒排索引与向量索引。数据的增删改与权限变更处于同一个事务中，既避免了跨库不一致，也足以完整实践现代搜索引擎的核心流程。

### 核心扩展及其职责

| 扩展名称 | 底层实现 | 在搜索系统中的具体作用 |
| :--- | :--- | :--- |
| **`zhparser`（或 `pg_jieba`）** | SCWS / Jieba 中文分词器 | 接入 PostgreSQL 原生全文检索流程，负责中文切词、词性过滤、加载自定义词典，并记下每个词出现的位置 |
| **`pg_search`（ParadeDB）** | 内嵌 Rust 全文引擎 Tantivy | 在数据库内提供标准的 **BM25 / BM25F** 倒排索引、跳过不可能进前 K 名的数据块（Block-Max WAND）以及快速分类统计，弥补原生 `ts_rank` 缺少“常见词降权”和“重复词加分封顶”的不足 |
| **`pg_trgm`** | 连续 3 字符片段（Trigram）倒排 | 将文本拆成连续的 3 字符片段建索引，用于拼写纠错、编号模糊匹配，以及加速开头带 `%` 的 `LIKE` 查询 |
| **`fuzzystrmatch`** | 字符串距离算法 | 提供 `levenshtein()` 编辑距离（看改几个字能对上），用来给有拼写误差的短词和专有名词排序 |
| **`pgvector`** | 向量存储与近邻检索 | 提供 `vector` 与半精度 `halfvec` 类型，支持 **HNSW** 和 **IVFFlat** 快速近邻索引，也支持在按条件过滤时继续往外找、避免结果凑不够（`iterative_scan`） |
| **`roaringbitmap`** | 节省内存的位图（按需启用） | 在租户或角色标签非常多时，快速计算权限集合的交集和并集 |
| **`pg_stat_statements`** | SQL 执行统计 | 记录每类查询的调用次数、平均与最大耗时以及内存缓存命中率，用来排查慢查询和磁盘读取过多的问题 |

> **分工边界**：改写查询、并行调用多路检索以及调用重排模型（Cross-Encoder），放在不保存数据的普通应用服务和轻量推理服务（如 ONNX Runtime）里完成；等数据量涨到千万级以上、单机内存或写入速度跟不上时，再按实际压力逐步引入 Redis、多机分片集群、数据库变更同步和专用分析数据库。

```sql
-- 在搜索数据库中启用核心扩展
CREATE EXTENSION IF NOT EXISTS zhparser;           -- 中文分词（也可按需替换为 pg_jieba）
CREATE EXTENSION IF NOT EXISTS pg_search;          -- 基于 Tantivy 的 BM25 全文索引
CREATE EXTENSION IF NOT EXISTS pg_trgm;            -- 3-gram 模糊匹配
CREATE EXTENSION IF NOT EXISTS fuzzystrmatch;      -- Levenshtein 编辑距离
CREATE EXTENSION IF NOT EXISTS vector;             -- 向量类型与 HNSW / IVFFlat 索引
CREATE EXTENSION IF NOT EXISTS roaringbitmap;      -- 压缩位图（可选）
CREATE EXTENSION IF NOT EXISTS pg_stat_statements; -- 查询性能统计
```
> **配套 SQL 说明**：文中全部 36 段 SQL 的逐句拆解、PG 原生与扩展插件区分、符号含义与实操注意点，见独立文档 [搜索引擎-SQL详解.md](./搜索引擎-SQL详解.md)。


---

## 卷一 · 清洗、去重与文档建模（第 01–06 话）

*建好一座图书馆之前，得先把潮湿凌乱的书页摊开晾干，理清重复的抄本、裁好检索的粒度，再把未定稿的手卷与正式典籍分开安放。*

### 第 01 话 · 阁楼开张与全表扫库

![第01话 · 阁楼开张与全表扫库](./assets/search-town-01.jpg)

阁楼刚开张时，架子上只有几十份文件。为了找到写着 `ERR_502`（常见的 502 网页报错，加 `ERR_` 前缀是为了和“第 502 行”之类的普通数字区分开）的那一页，只需要把文档从头到尾翻一遍，耗时短到几乎察觉不到。可当成千上万份网页和 PDF 陆续堆进屋里，纸页间混杂着导航栏、弹窗广告与乱码，每次查找都变得无比漫长。

从数据库执行计划上看，开头带 `%` 的 `LIKE '%ERR_502%'` 用不上普通的 B-Tree 索引，数据库只能逐行读出整张表以及单独存放的长文本（PostgreSQL 称为 TOAST），从头扫到尾（顺序扫描，Seq Scan）。它的时间复杂度是 `O(N × L)`（`N` 是文档总数，`L` 是平均长度），文档数量和篇幅一起变大时，磁盘读取和 CPU 比对耗时都会成比例上涨。建索引之前，第一件事是把杂乱的原始文本洗干净——去掉脚本、样式和网页模板标签，统一字符编码和全半角格式，免得这些无关文字干扰后面的词频统计和向量计算。

```sql
-- 原始文档表：尚未清洗，也未建立全文索引
CREATE TABLE raw_documents (
    id         BIGSERIAL PRIMARY KEY,
    source_url TEXT NOT NULL,
    raw_html   TEXT NOT NULL,
    body       TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 查看执行计划：确认 LIKE '%...%' 退化为全表顺序扫描
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, source_url
FROM raw_documents
WHERE body LIKE '%ERR_502%';

-- 基础文本清洗示例：移除脚本与 HTML 标签，并统一全角/半角等字符格式（NFKC）
-- 复杂的网页正文抽取与 PDF 解析通常在入库前的后台程序完成，此处保留规范化处理
UPDATE raw_documents
SET body = normalize(
    regexp_replace(
        regexp_replace(raw_html, '<(script|style)[^>]*>.*?</\1>', ' ', 'gis'),
        '<[^>]+>', ' ', 'g'
    ),
    NFKC
);
```

---

### 第 02 话 · 扫除干净与克隆书

![第02话 · 扫除干净与克隆书](./assets/search-town-02.jpg)

扫净广告与乱码后，书页清爽了许多。可再次检索 `ERR_502` 时，排在前十名的结果竟然全是同一篇文章——不同网站转载了原文，只改了几处标点或标题后缀。

如果只用 `SHA-256` 这类加密哈希去重，只要文档改动一个字节，哈希值就会完全不同，根本认不出这些近似副本。要识别“内容高度相似但字面略有差异”的文档，工程上常用 **SimHash**：先把文档分词并按词的重要程度打权重，算出一个 64 位的 0/1 二进制指纹——两篇内容很像的文档，算出来的 64 位里绝大多数位都相同，通常把**海明距离（不同二进制位的个数）≤ 3** 判为近似重复。

直接拿新文档和全库 1000 万篇文档逐一比对还是太慢，这里可以用一个很巧妙的**抽屉原理**来加速：

- **切成 4 段（4 个抽屉）**：把 64 位指纹均分成 4 段，每段 16 位（记作 `band1`～`band4`），分别建普通 B-Tree 索引。
- **最多 3 位不同（3 个标记）**：把 3 处不同塞进 4 个抽屉里，哪怕放得再分散，最多也只能弄脏 3 个抽屉，**至少还剩 1 个抽屉 16 位完全一模一样**。
- **算一笔提速账**：16 位一共有 `2^16 = 65536` 种可能值。假设库里有 **1000 万**篇文档且分布均匀，按某一段精确相等去查，大约只会捞出 `1000 万 ÷ 65536 ≈ 153` 篇；把 4 段查出来的候选并在一起（`OR`），也就几百篇。最后只对这几百篇逐一算精确海明距离，比对量瞬间从 **1000 万次降到几百次**，还 100% 不会漏掉任何一篇距离 ≤ 3 的重复文档。

```sql
-- 正式文档表：同时保存精确哈希、64 位 SimHash 及其 4 段 16 位索引列
CREATE TABLE documents (
    doc_id       BIGSERIAL PRIMARY KEY,
    title        TEXT NOT NULL,
    clean_body   TEXT NOT NULL,
    exact_sha256 CHAR(64) NOT NULL UNIQUE, -- 拦截完全一致的重复文档
    simhash      BIGINT NOT NULL,          -- 入库程序算出的 64 位指纹（内容越像，二进制位越接近）
    band1        SMALLINT GENERATED ALWAYS AS (((simhash >> 48) & 65535)::SMALLINT) STORED,
    band2        SMALLINT GENERATED ALWAYS AS (((simhash >> 32) & 65535)::SMALLINT) STORED,
    band3        SMALLINT GENERATED ALWAYS AS (((simhash >> 16) & 65535)::SMALLINT) STORED,
    band4        SMALLINT GENERATED ALWAYS AS ((simhash & 65535)::SMALLINT) STORED,
    canonical_id BIGINT REFERENCES documents(doc_id), -- 近似重复时指向保留的主文档
    created_at   TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_docs_band1 ON documents (band1);
CREATE INDEX idx_docs_band2 ON documents (band2);
CREATE INDEX idx_docs_band3 ON documents (band3);
CREATE INDEX idx_docs_band4 ON documents (band4);

-- 写入前查重：先靠 4 段索引筛出少量候选，再用 bit_count 核对不同二进制位个数（海明距离）<= 3
SELECT doc_id,
       bit_count((simhash # :new_simhash::BIGINT)::bit(64)) AS hamming_dist
FROM documents
WHERE (
    band1 = (((:new_simhash::BIGINT >> 48) & 65535)::SMALLINT) OR
    band2 = (((:new_simhash::BIGINT >> 32) & 65535)::SMALLINT) OR
    band3 = (((:new_simhash::BIGINT >> 16) & 65535)::SMALLINT) OR
    band4 = ((:new_simhash::BIGINT & 65535)::SMALLINT)
)
  AND bit_count((simhash # :new_simhash::BIGINT)::bit(64)) <= 3
LIMIT 5;
```

---

### 第 03 话 · 指纹去重与厚书难题

![第03话 · 指纹去重与厚书难题](./assets/search-town-03.jpg)

重复的抄本被归拢收好，搜索结果终于不再千篇一律。可没过多久，有人来查 `端口 8080`，系统直接搬出一本五百页的厚重手册，答案就藏在其中不起眼的两行里，翻找起来依然费力。

把整本长文档作为一条记录建索引，会带来三个实际问题：在词法打分中，其余四百九十八页无关正文会把那两行相关内容的得分拉得很低；在向量检索中，单条向量会把整本书压成一个笼统的大意，细节容易被淹没，而且长文本还会超出模型的输入长度上限；在界面展示上，用户想要的是一段直接能用的说明，而不是整本文件。因此，表结构要把文档和片段拆开：`documents` 保存标题、来源等整体信息，新建 `doc_chunks` 子表，把意思相对完整的片段作为最小查找单位。

```sql
-- 检索片段表：将长文档拆分为适合检索的语义片段（Chunk）
CREATE TABLE doc_chunks (
    chunk_id    BIGSERIAL PRIMARY KEY,
    doc_id      BIGINT NOT NULL REFERENCES documents(doc_id) ON DELETE CASCADE,
    chunk_idx   INT NOT NULL,  -- 片段在原文档中的顺序编号
    content     TEXT NOT NULL, -- 片段正文（通常控制在 300 至 800 字）
    token_count INT NOT NULL,
    UNIQUE (doc_id, chunk_idx)
);

CREATE INDEX idx_chunks_doc_id ON doc_chunks (doc_id);

-- 命中具体片段后，再按 doc_id 关联父文档标题与出处
SELECT c.chunk_id, d.title, c.chunk_idx, c.content
FROM doc_chunks c
JOIN documents d ON d.doc_id = c.doc_id
WHERE c.chunk_id = ANY(:hit_chunk_ids);
```

---

### 第 04 话 · 自然分块与半成品风波

![第04话 · 自然分块与半成品风波](./assets/search-town-04.jpg)

如果简单地每隔五百字切一刀，表格和代码块常常会被拦腰截断，原本完整的配置项散落在两张卡片里。合理的切分应当沿着标题层级、段落、表格与代码块等自然边界进行，相邻片段间保留约 10% 到 15% 的重叠文字，免得一句话被硬拆开丢掉上下文；同时为每个片段记下所属章节路径和原文行号，方便之后跳回出处。

切分理顺之后，一次查询却意外把尚未定稿的 `保修政策` 搜了出来，正文里还留着 `TODO：退货天数待确认`。原因很简单：编辑中的草稿和正式文档混在同一个可见范围里。通过在表结构中引入发布状态与版本号，让在线查询只读取已发布视图，并把“格式校验与版本切换”放进同一个数据库事务里，就能把半成品留在门外，也能在误发布时迅速切回旧版本。

```sql
-- 1. 增加章节、行号信息与版本发布状态
ALTER TABLE documents
    ADD COLUMN status     TEXT NOT NULL DEFAULT 'draft'
                          CHECK (status IN ('draft', 'published', 'archived')),
    ADD COLUMN version_no INT NOT NULL DEFAULT 1;

ALTER TABLE doc_chunks
    ADD COLUMN heading_path TEXT[] NOT NULL DEFAULT '{}',      -- 章节路径，例如 {'网络配置', '端口说明'}
    ADD COLUMN chunk_type   TEXT NOT NULL DEFAULT 'paragraph', -- paragraph / table / code
    ADD COLUMN line_start   INT,
    ADD COLUMN line_end     INT,
    ADD COLUMN status       TEXT NOT NULL DEFAULT 'draft',
    ADD COLUMN version_no   INT NOT NULL DEFAULT 1;

-- 2. 在线查询统一读取已发布视图，屏蔽草稿与历史归档
CREATE OR REPLACE VIEW v_published_chunks AS
SELECT c.chunk_id, c.doc_id, d.title, c.heading_path,
       c.chunk_type, c.line_start, c.line_end, c.content, c.version_no
FROM doc_chunks c
JOIN documents d ON d.doc_id = c.doc_id
WHERE c.status = 'published' AND d.status = 'published';

-- 3. 一次性切换的发布事务：检查不通过就整批撤销，不影响正在使用的版本
BEGIN;
DO $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM doc_chunks
        WHERE doc_id = 42 AND version_no = 2
          AND (trim(content) = '' OR content ~* '\mTODO\M')
    ) THEN
        RAISE EXCEPTION '发布中止：存在空白片段或未完成的 TODO 标记';
    END IF;
END $$;

UPDATE doc_chunks SET status = 'archived'  WHERE doc_id = 42 AND status = 'published';
UPDATE doc_chunks SET status = 'published' WHERE doc_id = 42 AND version_no = 2;
UPDATE documents  SET status = 'published', version_no = 2 WHERE doc_id = 42;
COMMIT;
```

---

### 第 05 话 · 双胞胎门卫与缓慢查书

![第05话 · 双胞胎门卫与缓慢查书](./assets/search-town-05.jpg)

草稿区和发布区划清界限之后，书架既干净又规矩。可当来访者随手查一个普通词语，柜台前的沙漏仍然要缓缓漏掉十几秒——数据的质量已经过关，查找方式却还停留在逐条扫描。

要让计算机快速理解一段自然语言并建立目录，第一步是做好**文本分词与清理流程（Text Analysis）**：把连续的句子拆成一个个独立的词（词元），统一英文大小写与词形，去掉“的、了”这类几乎不带信息的停用词。中文词与词之间没有空格，常常存在切分歧义（例如“南京市长江大桥”），需要借助分词器结合词典与统计模型做出合理切分。同时必须遵守一条基本原则：**文档入库建索引时用的分词规则，与用户查询时用的分词规则必须保持一致或兼容**，否则切出的词元对不上，就会出现库里有内容却搜不到的情况。

```sql
-- 1. 基于 zhparser 定义中文全文检索配置
CREATE TEXT SEARCH CONFIGURATION zhcfg (PARSER = zhparser);

-- 将常见词性（名词、动词、形容词、成语、英文、数字等）纳入索引词元
ALTER TEXT SEARCH CONFIGURATION zhcfg
    ADD MAPPING FOR n, v, a, i, e, l, j, x WITH simple;

-- 开启短复合词切分并忽略标点，让长专有名词更容易被搜到（提高召回率）
ALTER ROLE CURRENT_USER SET zhparser.multi_short = on;
ALTER ROLE CURRENT_USER SET zhparser.ignore_punctuations = on;

-- 2. 使用 ts_debug 检查文本分析每一步的切分结果
SELECT alias, description, token, lexemes
FROM ts_debug('zhcfg', '南京市长江大桥的 running 状态监测');
```

---

### 第 06 话 · 分词双子与正排困境

![第06话 · 分词双子与正排困境](./assets/search-town-06.jpg)

经过分词管线处理，每一段正文都变成了一份规整的词元清单，既去掉了无关虚词，又记下了每个词在句中出现的位置。可当有人问起 `ERR_502` 出现在哪些片段里时，大家对着满架子整理好的清单依然束手无策。

问题出在数据的组织方向上。目前 `doc_chunks` 表里存的还是**正排结构（按文档找词）**：知道片段编号 `chunk_id`，马上就能查出里面有哪些词；可反过来拿一个词找片段，数据库还是得把每一行的 `tsvector` 逐个拆开比对，耗时依然是 `O(N)`。想把查找压到毫秒级，就得把对应关系倒过来存——以词为目录入口，记下它出现在哪些片段里。

```sql
-- 1. 在片段表上增加生成列，自动保存分词后的正排 tsvector（包含词元与位置）
ALTER TABLE doc_chunks
    ADD COLUMN tsv tsvector
    GENERATED ALWAYS AS (to_tsvector('zhcfg', content)) STORED;

-- 2. 查看单条片段的正排词元与位置信息
SELECT chunk_id, tsv
FROM doc_chunks
WHERE chunk_id = 1;
-- 输出形如：'err_502':1 '端口':4 '8080':5 '配置':8

-- 3. 尚未建立倒排索引前，全文匹配操作符 @@ 仍然执行全表顺序扫描
EXPLAIN (ANALYZE)
SELECT chunk_id
FROM doc_chunks
WHERE tsv @@ plainto_tsquery('zhcfg', 'ERR_502');
```

---

## 卷二 · 倒排索引与词法相关性（第 07–11 话）

*账本倒过来写的那一天，小镇第一次体会到毫秒响应的轻盈。紧随其后的，是高频词索引膨胀、多词求交耗时、关键词堆砌与字段权重失衡四道经典的词法难题。*

### 第 07 话 · 倒排账房与十米纸带

![第07话 · 倒排账房与十米纸带](./assets/search-town-07.jpg)

在 `tsv` 列上建立 **GIN 倒排索引**后，数据库会按词建一棵目录树，每个词下面挂着一串按顺序排好的片段编号列表（倒排列表，Posting List）。再查 `ERR_502`，或者要求“电源”与“适配器”紧挨出现的短语查询，都能在几毫秒内准确命中。

不过新的烦恼很快浮出水面。当来访者输入 `系统`、`方法` 这类很常见的词时，对应的倒排列表里会挂着几十万甚至几百万条**文档编号**（再加上词在文档里出现的位置号）。所谓“**原始大整数太占空间**”，说的就是直接按固定宽度把这些编号本身原样存下来：

- 计算机存普通整数通常不管数值大小，一律占满固定字节——32 位整数（`int4`）每个占 **4 字节**，64 位整数（`int8`）每个占 **8 字节**。
- 假设有 **1000 万**份片段，某个常见词出现在其中 **500 万**份里，倒排列表就是一长串从小到大排好的数字，比如 `[..., 100001, 100002, 100005, 100006, 100009, ...]`。
- 如果把这 500 万个编号老老实实按 32 位原样平铺存下来，光这**一个词**的列表就要 `500 万 × 4 字节 ≈ 20 MB`（按 64 位算就是约 `40 MB`）。库里高频词成千上万，要是再算上每个词的出现位置，索引体积很快就会膨胀到几十 GB。

磁盘占得多还只是表面，真正的麻烦在于**内存缓存装不下**：系统为了查得快会把热点索引留在内存里，几条几十 MB 的长列表就能挤掉别的数据，查询时不得不反复去读慢得多的磁盘，原本毫秒级的速度就又被拖慢了。

```sql
-- 1. 为已发布片段建立 GIN 倒排索引（使用 WHERE 条件排除草稿与归档，缩小索引体积）
CREATE INDEX idx_chunks_tsv_gin
    ON doc_chunks USING gin (tsv)
    WHERE status = 'published';

-- 2. 短语查询：利用 tsvector 中记录的词位，要求“电源”与“适配器”相邻出现
SELECT chunk_id, doc_id
FROM doc_chunks
WHERE status = 'published'
  AND tsv @@ phraseto_tsquery('zhcfg', '电源 适配器');

-- 3. 统计高频词的覆盖文档数，观察哪些词会形成超长倒排链
SELECT word, ndoc, nentry
FROM ts_stat('SELECT tsv FROM doc_chunks WHERE status = ''published''')
ORDER BY ndoc DESC
LIMIT 10;
```

---

### 第 08 话 · 糖块压缩与拨冒烟

![第08话 · 糖块压缩与拨冒烟](./assets/search-town-08.jpg)

上一话算过，一个常见词挂着 500 万个原始 32 位文档编号，平铺下来就要占约 20 MB。把这串列表压小，靠的是“先把大数变小数，再把前面没用的 `0` 砍掉”。直接拿 4 个递增编号 `[100001, 100002, 100005, 100305]` 拆成二进制，就能看清空间是怎么一步步省出来的：

**压缩前：空间全浪费在重复的前缀和 `0` 上**

普通 32 位整数（`int4`）不管数值多大，一律占满 4 个字节（32 位）：

```text
100001 -> 00000000 00000001 10000110 10100001   (4 字节)
100002 -> 00000000 00000001 10000110 10100010   (4 字节)
100005 -> 00000000 00000001 10000110 10100101   (4 字节)
100305 -> 00000000 00000001 10000111 11010001   (4 字节)
                                         合计：16 字节（128 位）
```

**第一步：Delta 差值编码（把大数变成小数）**

倒排列表里的编号天生从小到大排好，高频词几乎每隔一两篇就会出现一次。只记第一个原值，后面都改记“比前一个大多少”：

- `100001` 保留原值，后面依次做减法：`100002 - 100001 = 1`、`100005 - 100002 = 3`、`100305 - 100005 = 300`。
- 列表变成 `[100001, 1, 3, 300]`。

> **注意**：只做完这一步其实 **1 字节都没省**——如果还拿 4 字节固定存一个 `1`，占用和原来一模一样。真正省空间的是接下来换更短的编码，把小数字前面多余的 `0` 砍掉。

**第二步方案 A：VarByte（变长字节编码）——砍掉多余的字节**

核心思路是小数字只给 1 字节，大数字才多给几个字节。为了把字节连成一串后还能分清哪里是分界点，VarByte 把每个字节的 8 位分成两部分：**最左边第 1 位当“结束开关”（`1` 表示后面还有字节，`0` 表示到此结束），剩下 7 位存真正的数字**。7 位最大能表示 `127`，所以 `0～127` 只要 1 字节：

```text
1      -> [0] 0000001                                (1 字节，开关=0 直接结束)
3      -> [0] 0000011                                (1 字节)
300    -> [1] 0000010   [0] 0101100                  (2 字节，2×128 + 44 = 300)
100001 -> [1] 0000110   [1] 0001101   [0] 0100001    (3 字节，6×128² + 13×128 + 33 = 100001)
```

这 4 个数从原来的 **16 字节** 压成了 **`3 + 1 + 1 + 2 = 7 字节`**。还原时只要顺着读，去掉开关位拼回数字，遇到开关 `0` 就切开，再一路累加回原编号即可。在 500 万条高频词列表里，除开第一个基准值，绝大多数差值都是 `1～10`，每个数都从 4 字节降成 1 字节，总大小就从约 **20 MB** 降到约 **5 MB**（缩到原来的约 1/4）。

**第二步方案 B：按块位打包（FOR / SIMD-BP128）——连字节边界都打破**

仔细看 VarByte 里的 `1`（`00000001`）和 `3`（`00000011`），因为最小单位还是 1 字节（8 位），单个字节前面依然浪费了不少 `0`。按块位打包更干脆：每 128 个差值打成一包（下面先用 4 个差值 `[1, 3, 2, 7]` 演示），找出这一包里**最大的数**需要几个二进制位，写 1 字节包头记下这个宽度，然后包里所有数都严格按这个位数首尾无缝贴在一起：

```text
包头：00000011    (1 字节，记录本包最大数 7 = 111，每个数只给 3 位)
数据：001 011 010 111  -> 连续拼成 00101101 0111....  (4 个数只占 12 位 = 1.5 字节)
```

把 128 个最大不超过 `7` 的差值打成一包，加上 1 字节包头总共只需 `1 + (128 × 3 ÷ 8) = 49 字节`，对比 32 位原值（`512 字节`）压小了 **10 倍多**，500 万条高频词列表大致能压到 **1.9 MB** 左右。而且因为同一包里每个数宽度完全一致，不用像 VarByte 那样逐字节判断开关位，CPU 可以用 SIMD 指令一次并行解出一整批数，解压反而更快。

| 存储方式（以 128 个最大不超过 7 的差值为例） | 每个数占多少空间 | 128 个数总大小 | 核心省空间手段 |
| :--- | :--- | :--- | :--- |
| **原始 32 位整数** | 固定 32 位（4 字节） | **512 字节** | 未压缩，高位全是 `0` |
| **Delta + VarByte** | 1 字节（8 位） | **128 字节** | 砍掉多余的 `0` 字节 |
| **Delta + 按块位打包** | 3 位（不足半字节） | **49 字节**（含 1 字节包头） | 打破字节边界，把单字节里的 `0` 位也砍掉 |

落到工程实现上，PostgreSQL 原生 GIN 索引存的是行物理位置（`TID`，原始固定 6 字节：4 字节页号 + 2 字节页内偏移），底层默认就用“排序算差值 + 变长字节编码”来压缩；`pg_search` 所内嵌的 Tantivy 则采用 128 个整数一包的位打包配合 SIMD 并行解压。

然而压缩解决了体积和读盘压力之后，遇到多词交集查询（`系统 AND 方法`），或者单个热词命中 500 万条记录时，如果仍按顺序把整条长列表全部解压、逐条比对算分，CPU 计算开销依旧扛不住。

```sql
-- 1. 观察正文表与压缩后的 GIN 倒排索引各自占用的磁盘空间
SELECT pg_size_pretty(pg_relation_size('doc_chunks'))         AS table_size,
       pg_size_pretty(pg_relation_size('idx_chunks_tsv_gin')) AS gin_index_size;

-- 2. 限制 GIN 写入暂存列表的上限，避免大量新写入集中刷盘时引起查询延迟波动
ALTER INDEX idx_chunks_tsv_gin SET (fastupdate = on, gin_pending_list_limit = 4096);

-- 3. 多词交集查询：查看索引扫描耗时和内存缓存读取情况
EXPLAIN (ANALYZE, BUFFERS)
SELECT chunk_id
FROM doc_chunks
WHERE status = 'published'
  AND tsv @@ to_tsquery('zhcfg', '系统 & 方法');
```

---

### 第 09 话 · 蹦过废票与堆词水文

![第09话 · 蹦过废票与堆词水文](./assets/search-town-09.jpg)

不管是多词求交，还是搜一个命中 500 万条的热词（比如 `方法`），搜索引擎都**不会**把长列表从头到尾解压一遍，更不会把 500 万条全拿来算分排序。想在几毫秒内挑出真正有用的前几页，底层靠的是“大步跳过无关块”和“逐层截断”：

1. **多词交集（`AND`）靠跳表（Skip List）以短带长**
   假设 `故障` 只出现在 30 篇文档里 `[..., 5000, 120000, 350000]`，而 `方法` 出现在 500 万篇里 `[1, 2, 3, ..., 5000, ..., 120000, ...]`。引擎在压缩块上方挂了“块尾最大编号”的索引目录，查询时由短链驱动长链：先问长链“请跳到编号 `>= 5000` 的块”，直接把前面几十个压缩块整块掠过、完全不解压；比对完再直接跳到 `120000`，省掉绝大部分无效解码。
2. **热词命中 500 万条，怎么变成首页 10 条？**
   - **按块跳过（Block-Max WAND）**：把 500 万条按每 128 条分成约 3.9 万个小块，建索引时顺手记下每一块的“最高可能得分”。查询时引擎手里只捏着一个固定大小的**小顶堆**（例如只留当前最高的 1000 条，堆顶就是第 1000 名的分数门槛）。堆满后，遇到“整块最高分都打不过当前门槛”的区块，直接整块跳过，连解压和算分都不做。
   - **按质量预排与提前终止（Early Termination）**：像 Lucene、Tantivy 这类引擎还会在建索引时把文档按权威度、热度或更新时间排好序。搜宽泛单热词时，排在列表前部的本来就是最优质的文档，扫完靠前的区块凑齐候选就直接停手，后面 490 多万条根本不看。
   - **漏斗截断、估算总数与热词缓存**：经过倒排剪枝，送进后续粗排、精排、去重和高亮的从来不是 500 万条，而是固定上限的几百到 1000 条，最终发给前端第 1 页的只有 **10～20 条**。页面顶部显示的“约 500 万条”也不是一条条数出来的（单热词直接读词典表头现成记录的文档数 `ndoc`，多条件组合一般数到 `10,000` 就停并给出估算值），同时会限制最大翻页深度，引导用户靠侧边栏分类筛选缩小范围；高频热词的首页结果还会直接进 Redis 缓存，后续请求连索引都不用碰。

> **PostgreSQL 实操提醒**：PostgreSQL 原生 GIN 索引搭配 `ts_rank()` **不支持** Block-Max WAND 和提前终止。如果拿原生 `tsvector` 查一个命中 500 万行的热词再 `ORDER BY ts_rank(...) LIMIT 10`，数据库真的会把 500 万行全回表算一遍分，极易直接超时。这也是百万级以上场景引入 `pg_search`（底层 Tantivy 原生支持 Block-Max WAND）或叠加过滤条件的关键原因。

速度提上去之后，排序的公平性却暴露出缺陷。查询 `系统 方法` 时，排在第一名的是一篇洋洋洒洒的空洞长文，只因正文里反复塞了三十遍这两个词，把一篇简明扼要的短教程挤到了后排。原生 `ts_rank` 没有按“这个词有多罕见”来分配权重（IDF，即出现在越少文档里的词越重要），也没有给重复词频设加分上限，很容易被刻意堆砌关键词的文章挤到前排。

```sql
-- 观察原生 ts_rank 的局限：缺少 IDF 稀有词权重与重复词加分上限，反复堆词容易拿高分
SELECT chunk_id,
       length(content) AS char_len,
       ts_rank(tsv, to_tsquery('zhcfg', '系统 & 方法')) AS naive_rank
FROM doc_chunks
WHERE status = 'published'
  AND tsv @@ to_tsquery('zhcfg', '系统 & 方法')
ORDER BY naive_rank DESC
LIMIT 10;
```

---

### 第 10 话 · 公平秤官与页脚龙套

![第10话 · 公平秤官与页脚龙套](./assets/search-town-10.jpg)

解决词法排序不公的经典标准是 **Okapi BM25**，在 PostgreSQL 中可以通过 **`pg_search`（ParadeDB）** 直接获得完整的 BM25 与 Block-Max WAND 能力。它的打分公式为 `BM25(D, Q) = Σ [ IDF(q_i) × (TF × (k1 + 1)) / (TF + k1 × (1 - b + b × |D| / avgdl)) ]`。

光看公式有点抽象，直接把常见默认值 `k1 = 1.2`、`b = 0.75` 代进去算三笔小账，就能明白它怎么治住堆词水文：

- **稀有词权重（IDF）**：在 100 万篇文档里，`方法` 出现了 50 万篇，它的 IDF 大约只有 **`0.69`**；而 `ERR_502` 只出现在 100 篇里，IDF 高达 **`9.21`**——精准报错词的分量是泛滥热词的 13 倍多。
- **词频饱和（`k1 = 1.2`）**：假设文档长度刚好等于平均长度（`|D| = avgdl`），只看词频这一项 `(TF × 2.2) / (TF + 1.2)`：
  - 出现 **1 次**：`1 × 2.2 / 2.2 = 1.00`
  - 出现 **3 次**：`3 × 2.2 / 4.2 ≈ 1.57`（多提 2 次涨了 `0.57`）
  - 出现 **10 次**：`10 × 2.2 / 11.2 ≈ 1.96`（多塞 7 次只涨了 `0.39`）
  - 出现 **30 次**：`30 × 2.2 / 31.2 ≈ 2.12`（不管硬堆多少遍，永远冲不破 `k1 + 1 = 2.20` 的天花板）
- **长度校正（`b = 0.75`）**：拿一篇字数是平均长度一半的短教程（`|D| = 0.5 × avgdl`，词出现 **2 次**）对比一篇字数达平均 5 倍的灌水长文（`|D| = 5 × avgdl`，词出现 **4 次**）：
  - 短教程长度因子 `= 1 - 0.75 + 0.75 × 0.5 = 0.625`，得分 `= (2 × 2.2) / (2 + 1.2 × 0.625) = 1.60`；
  - 灌水长文长度因子 `= 1 - 0.75 + 0.75 × 5 = 4.00`，得分 `= (4 × 2.2) / (4 + 1.2 × 4.0) = 1.00`。
  - 哪怕长文里多提了一倍次数，精炼短教程依然稳赢。

然而，只区分词频与长度还不够——如果把标题、正文和页脚混在同一个字段里算分，一篇装修指南仅仅在文末顺带提了句“电源故障”，也可能排到前排。

```sql
-- 1. 补充标题、标签与摘要字段，在 doc_chunks 上构建 pg_search BM25 索引
ALTER TABLE doc_chunks
    ADD COLUMN title   TEXT NOT NULL DEFAULT '',
    ADD COLUMN tags    TEXT NOT NULL DEFAULT '',
    ADD COLUMN summary TEXT NOT NULL DEFAULT '';

-- 注：分词器名称随 pg_search 版本略有差异，常见中文配置为 chinese_compatible 或 jieba
CREATE INDEX idx_chunks_bm25 ON doc_chunks
USING bm25 (chunk_id, title, tags, summary, content, status)
WITH (
    key_field = 'chunk_id',
    text_fields = '{
        "title":   {"tokenizer": {"type": "chinese_compatible"}},
        "tags":    {"tokenizer": {"type": "chinese_compatible"}},
        "summary": {"tokenizer": {"type": "chinese_compatible"}},
        "content": {"tokenizer": {"type": "chinese_compatible"}}
    }'
);

-- 2. 单字段 BM25 查询：正文页脚中偶尔出现的词容易干扰主题判断
SELECT chunk_id, title, paradedb.score(chunk_id) AS bm25_score
FROM doc_chunks
WHERE chunk_id @@@ paradedb.boolean(
    must => ARRAY[
        paradedb.term('status', 'published'),
        paradedb.match('content', '电源故障')
    ]
)
ORDER BY bm25_score DESC
LIMIT 10;
```

---

### 第 11 话 · 字段评委与手滑变瞎

![第11话 · 字段评委与手滑变瞎](./assets/search-town-11.jpg)

同样一个词，出现在文档标题里与出现在正文角落里，所代表的主题相关度截然不同。给不同字段设上不同权重（**BM25F / Field Boost**），让标题、标签、摘要和正文的加分依次递减，真正的《电源故障排查手册》就稳稳回到了第一位。

可词法倒排的天然边界很快显露出来。有人一时手滑，在搜索框里把 `电脑故障` 敲成了 `电恼故障`。由于倒排词典依赖词元字面的精确查找，字典里只有“电脑”而没有“电恼”，系统立刻交回一张空白结果。要包容这类人为输入误差，必须在精确词典之外增加字符级容错机制。

```sql
-- 1. 多字段分级加权检索：标题 (4.0) > 标签 (2.5) > 摘要 (1.5) > 正文 (1.0)
SELECT chunk_id, title, paradedb.score(chunk_id) AS weighted_bm25
FROM doc_chunks
WHERE chunk_id @@@ paradedb.boolean(
    must => ARRAY[paradedb.term('status', 'published')],
    should => ARRAY[
        paradedb.boost(4.0, paradedb.match('title',   '电源故障')),
        paradedb.boost(2.5, paradedb.match('tags',    '电源故障')),
        paradedb.boost(1.5, paradedb.match('summary', '电源故障')),
        paradedb.boost(1.0, paradedb.match('content', '电源故障'))
    ]
)
ORDER BY weighted_bm25 DESC
LIMIT 10;

-- 2. 原生 PostgreSQL tsvector 亦可通过 setweight(..., 'A'|'B'|'C'|'D') 区分字段层级，
--    但无论原生还是 BM25，只要输入出现错别字（如 '电恼故障'），精确词法通道都会返回空集。
```

---

## 卷三 · 模糊容错、语义向量与混合检索（第 12–18 话）

*走出“字面必须完全吻合”的局限：小镇学会包容敲错的字、提前猜出未打完的词、听懂换种说法的表达，并把几路各自为战的检索引擎协作成一个整体。*

### 第 12 话 · 错字侦探与急躁顾客

![第12话 · 错字侦探与急躁顾客](./assets/search-town-12.jpg)

为了接住错别字、未切中文的拼音输入以及记不清全称的型号编号，可以启用 **`pg_trgm`** 与 **`fuzzystrmatch`**。它们具体是怎么把 `电恼故障` 救回来的？拆开看就非常直观：

1. **`pg_trgm` 切 3 字符片段（Trigram）做初筛**：`pg_trgm` 会在词首补两个空格、词尾补一个空格，然后按长度 3 滑动切块：
   - 正确标题 `电脑故障` → `{"  电", " 电脑", "电脑故", "脑故障", "故障 "}`（5 个片段）
   - 手滑输入 `电恼故障` → `{"  电", " 电恼", "电恼故", "恼故障", "故障 "}`（5 个片段）
   - 尽管中间敲错了 1 个字，两边仍共享 `"  电"` 和 `"故障 "` 这 **2 个**片段，合起来共有 **8 个**不重复片段，相似度 `= 2 / 8 = 0.25`。这也解释了下面 SQL 里为什么必须把匹配阈值 `word_similarity_threshold` 从默认的 `0.6` 调低到 `0.25`——否则短中文词错一个字就会被拦在门外。
2. **拼音列 + `levenshtein()` 编辑距离做精排**：对通过初筛的少量候选，再算一遍“改几个字能变成目标词”（`levenshtein('电脑故障', '电恼故障') = 1`），把改动最少的排到最前面。这样一来，`电恼故障`、`lanya` 或残缺编号 `AB-1` 都能顺畅找到。

容错做好后，来访者又提出了更即时的新期待：刚刚敲下 `电源适` 三个字，就希望能立刻看到候选词下拉提示，而不必等到打完回车再查正文。

```sql
-- 1. 增加拼音辅助列，并在标题与拼音上建立 pg_trgm 索引
ALTER TABLE doc_chunks
    ADD COLUMN title_pinyin TEXT NOT NULL DEFAULT '';

CREATE INDEX idx_chunks_title_trgm
    ON doc_chunks USING gin (title gin_trgm_ops)
    WHERE status = 'published';

CREATE INDEX idx_chunks_pinyin_trgm
    ON doc_chunks USING gin (title_pinyin gin_trgm_ops)
    WHERE status = 'published';

-- 2. 模糊容错查询：结合 3-gram 相似度召回与 Levenshtein 编辑距离排序
BEGIN;
SET LOCAL pg_trgm.word_similarity_threshold = 0.25;

SELECT chunk_id,
       title,
       word_similarity(:q, title) AS trgm_sim,
       levenshtein(left(title, 32), left(:q, 32)) AS edit_dist
FROM doc_chunks
WHERE status = 'published'
  AND (:q <% title OR :q <% title_pinyin)
ORDER BY trgm_sim DESC, edit_dist ASC
LIMIT 10;
COMMIT;
```

---

### 第 13 话 · 联想小秘书与词汇鸿沟

![第13话 · 联想小秘书与词汇鸿沟](./assets/search-town-13.jpg)

输入过程中的自动补全（Autocomplete）每次按键都会触发，响应时间需要控制在 20 毫秒以内，不能直接去扫描庞大的正文表。稳妥的做法是单独维护一张轻量的提示词表 `search_suggest`，只存筛选过的高频词、常用词条和它们的拼音，并用 `text_pattern_ops` 索引让“开头匹配”直接走快速范围查找（访问量更大时，可以放进内存前缀树或 FST 结构）。

提示词已经足够流畅，可随后遇到的一位来访者一字未错，写下的却是 `电脑充不进电`。词法倒排和错字容错同时交了白卷——因为库里的正式文档标题叫 `电源适配器故障`。两句话表达的是同一件事，字面上却没有一个重合的词。这就是传统词法检索无法逾越的**词汇鸿沟**：只比对字符是否相同，永远听不懂“换一种说法”。

```sql
-- 1. 独立的自动补全提示词表（前缀索引 + 热度排序）
CREATE TABLE search_suggest (
    term        TEXT PRIMARY KEY,
    term_pinyin TEXT NOT NULL,
    hot_score   DOUBLE PRECISION NOT NULL DEFAULT 1.0,
    updated_at  TIMESTAMPTZ DEFAULT NOW()
);

-- text_pattern_ops 让 LIKE '前缀%' 直接走 B-Tree 范围查找，时间复杂度 O(log N)
CREATE INDEX idx_suggest_prefix ON search_suggest (term text_pattern_ops, hot_score DESC);
CREATE INDEX idx_suggest_pinyin ON search_suggest (term_pinyin text_pattern_ops, hot_score DESC);

-- 2. 输入态前缀补全（例如输入 '电源适' 或拼音前缀 'dy'）
SELECT term, hot_score
FROM search_suggest
WHERE term LIKE :prefix || '%'
   OR term_pinyin LIKE :prefix || '%'
ORDER BY hot_score DESC
LIMIT 8;
```

---

### 第 14 话 · 星空馆与全量量星

![第14话 · 星空馆与全量量星](./assets/search-town-14.jpg)

跨过词汇鸿沟的方法，是把语言映射到一个连续的几何空间里。借助双塔向量模型（Bi-Encoder，分别把问题和文档转成一串数字）与 **`pgvector`** 扩展，入库程序提前把每段文本转成 `d` 维浮点向量（如 1024 维），查询时再把用户问题转成同维度的向量，用余弦距离比较意思是否接近。在向量空间里，`电脑充不进电` 与 `电源适配器故障` 彼此紧邻，系统第一次理解了语义。

但很快又碰到了似曾相识的性能瓶颈。如果没有专门的向量索引，数据库只能把查询向量与全库 `N` 条向量逐一做内积运算（逐条精确比对，Flat Search），计算复杂度为 `O(N × d)`。面对千万级 1024 维单精度向量，仅原始数据就接近 40 GB，每次全量扫描都要耗时数百毫秒甚至数秒，远远满足不了在线检索的要求。

```sql
-- 1. 为片段表增加 1024 维向量列
ALTER TABLE doc_chunks
    ADD COLUMN embedding vector(1024);

-- 2. 未建向量索引时的精确全量检索：召回率 100%，但全表扫描无法支撑大规模数据
EXPLAIN (ANALYZE, BUFFERS)
SELECT chunk_id,
       title,
       1 - (embedding <=> :query_vec::vector) AS cosine_sim
FROM doc_chunks
WHERE status = 'published'
ORDER BY embedding <=> :query_vec::vector
LIMIT 10;
```

---

### 第 15 话 · 多层跳梯与型号粘连

![第15话 · 多层跳梯与型号粘连](./assets/search-town-15.jpg)

为了让高维检索快起来，需要放弃“逐一精确比对”，改用 **ANN（近似最近邻）索引**，以极小的召回损失换取数量级的提速。`pgvector` 提供了两种常用方案：**IVFFlat**（先按相似度聚类分桶，查询时只翻最近的几个桶）和工程上更常用的 **HNSW**。

可以把 **HNSW 分层图**想象成查地图找一家咖啡馆：
- **顶层（高速路网）**：点极少、跨度大，跳两三步就能从全国落到目标城市；
- **中层（城市主干道）**：点变密，顺着离目标更近的路口快速缩圈；
- **底层（街头小巷，包含全部向量）**：落到目标片区后挨家挨户细找最近的邻居。

下面 SQL 里有三个最常调的 HNSW 参数：`m = 16` 控制每个点最多连 16 条边（越大越准、越占内存）；`ef_construction = 64` 是建索引时的探索宽度；`hnsw.ef_search = 80` 是查询时维护的候选队列长度，不用重建索引就能随时调大换更高准确度。另外可以顺手算一笔内存账：一条 1024 维单精度向量（FP32，每维 4 字节）占 **`4 KB`**，100 万条纯向量就要约 **4 GB**（加上图连线常超 5～6 GB）；建索引时转成半精度 **`halfvec`（FP16，每维 2 字节）**，纯向量直接减半到约 **2 GB**，更容易整张图常驻内存，查出前 50 名后再回表用原始 FP32 精确重算前 10 名即可。

然而纯向量检索很快暴露了它的短板。当工程师来查 `X100 说明书` 时，排在第一的竟然是 `X200`。在高维语义空间中，两个型号的上下文分布高度一致，向量模型抹平了这一位关键数字的差别。这说明向量检索擅长理解大致意思，却对具体型号、报错码和人名不太敏感，不能独自承担全部查找任务。

```sql
-- 1. 使用半精度 halfvec 构建 HNSW 索引，将内存占用减半
CREATE INDEX idx_chunks_emb_hnsw
    ON doc_chunks
    USING hnsw ((embedding::halfvec(1024)) halfvec_cosine_ops)
    WITH (m = 16, ef_construction = 64)
    WHERE status = 'published';

-- 内存更紧张时也可选用 IVFFlat 聚类索引（需先具备一定存量数据后再创建）
-- CREATE INDEX idx_chunks_emb_ivf
--     ON doc_chunks USING ivfflat (embedding vector_cosine_ops)
--     WITH (lists = 1000) WHERE status = 'published';

-- 2. 先用半精度 HNSW 召回前 50 名，再以原始单精度向量精确重算排序
BEGIN;
SET LOCAL hnsw.ef_search = 80;

WITH approx_hits AS (
    SELECT chunk_id, title, embedding
    FROM doc_chunks
    WHERE status = 'published'
    ORDER BY embedding::halfvec(1024) <=> :query_vec::halfvec(1024)
    LIMIT 50
)
SELECT chunk_id,
       title,
       1 - (embedding <=> :query_vec::vector) AS exact_cosine
FROM approx_hits
ORDER BY exact_cosine DESC
LIMIT 10;
COMMIT;
```

---

### 第 16 话 · 多路小队与量纲大战

![第16话 · 多路小队与量纲大战](./assets/search-town-16.jpg)

既然精确匹配、词法倒排与语义向量各有长短，自然的做法就是让三路并行检索，把各自的候选合并进同一个结果池——这就是**混合检索（Hybrid Search）**。`X100` 靠精确和词法通道稳稳捞出，`电脑充不进电` 靠向量通道顺利找回。

但把三路候选汇总到同一张榜单时，一个新的数学难题出现了：BM25 分数没有固定上限，一次查询可能打出 `12.5`，另一次只有 `3.1`；向量余弦相似度大多挤在 `[0.7, 0.9]` 这样很窄的区间里；而精确匹配则是简单的 `{0, 1}` 标记。它们的打分范围和松紧程度完全不同，直接相加或乘权重没有意义；就算先按最大值和最小值缩放，只要某一路碰巧冒出一条超高分，整页排名就会跟着跑偏。

```sql
-- 并行拉取精确、BM25 与向量三路候选：三类分数的数值范围与分布完全不同，不能直接相加
WITH exact_recall AS (
    SELECT chunk_id, 1.0 AS raw_score, 'exact' AS channel
    FROM doc_chunks
    WHERE status = 'published' AND title ILIKE '%' || :sku_token || '%'
    LIMIT 30
),
bm25_recall AS (
    SELECT chunk_id, paradedb.score(chunk_id) AS raw_score, 'bm25' AS channel
    FROM doc_chunks
    WHERE chunk_id @@@ paradedb.boolean(
        must => ARRAY[
            paradedb.term('status', 'published'),
            paradedb.match('content', :query_text)
        ]
    )
    ORDER BY raw_score DESC
    LIMIT 50
),
vec_recall AS (
    SELECT chunk_id, 1 - (embedding <=> :query_vec::vector) AS raw_score, 'vector' AS channel
    FROM doc_chunks
    WHERE status = 'published'
    ORDER BY embedding::halfvec(1024) <=> :query_vec::halfvec(1024)
    LIMIT 50
)
SELECT * FROM exact_recall
UNION ALL SELECT * FROM bm25_recall
UNION ALL SELECT * FROM vec_recall;
```

---

### 第 17 话 · RRF 记分员与长句犯懵

![第17话 · RRF记分员与长句犯懵](./assets/search-town-17.jpg)

化解分数尺度不一致最简洁有效的方法，是干脆丢掉原始分数，只看各路内部的排列名次——即 **RRF（倒数排名融合）**：`RRF(d) = Σ [ w_i / (k + rank_i(d)) ]`，调节系数 `k` 通常取 `60`。

代两篇文档算一笔账，立刻能看出它的好处（假设 BM25 和向量两路权重都是 `1.0`）：
- **文档 A（两路都靠前）**：BM25 排第 2、向量排第 3 → `1/(60+2) + 1/(60+3) = 0.0161 + 0.0159 = 0.0320`。
- **文档 B（单路偏科第一）**：BM25 排第 1、向量没进榜 → `1/(60+1) + 0 = 0.0164`。

结果很直观：不用费劲换算“BM25 的 18.5 分到底相当于向量余弦 0.83 还是 0.91”，两路都认可的文档 A（`0.0320`）稳稳胜过单路第一的文档 B（`0.0164`）；同时因为分母加了 `60`，第 1 名（`0.0164`）和第 2 名（`0.0161`）不会拉出悬殊断层，避免某一路偶然失误把错误结果硬顶上榜首。融合前按 `chunk_id` 合并累加，确保重复片段只参与一次计分。

三路融合理顺之后，一位来访者递来一句日常口语：`跑步 蓝芽耳机 500内 别太重`。三路召回同时犯了难，找回一堆两千元的头戴式有线耳机。原因很明确：这句话里混杂了错别字（`蓝芽`）、核心商品词（`耳机`）、数值范围约束（`500内`）和场景偏好（`跑步`、`轻量化`），直接整句丢给召回层，核心意图和硬性条件全被淹没了。

```sql
-- 三路混合召回 + RRF 倒数排名融合
WITH exact_hits AS (
    SELECT chunk_id, ROW_NUMBER() OVER (ORDER BY chunk_id) AS rk
    FROM doc_chunks
    WHERE status = 'published' AND title ILIKE '%' || :exact_key || '%'
    LIMIT 30
),
bm25_hits AS (
    SELECT chunk_id, ROW_NUMBER() OVER (ORDER BY paradedb.score(chunk_id) DESC) AS rk
    FROM doc_chunks
    WHERE chunk_id @@@ paradedb.boolean(
        must => ARRAY[
            paradedb.term('status', 'published'),
            paradedb.match('content', :query_text)
        ]
    )
    ORDER BY paradedb.score(chunk_id) DESC
    LIMIT 60
),
vec_hits AS (
    SELECT chunk_id, ROW_NUMBER() OVER (ORDER BY embedding::halfvec(1024) <=> :query_vec::halfvec(1024)) AS rk
    FROM doc_chunks
    WHERE status = 'published'
    ORDER BY embedding::halfvec(1024) <=> :query_vec::halfvec(1024)
    LIMIT 60
),
rrf_union AS (
    SELECT chunk_id, 1.5 / (60.0 + rk) AS rrf_part FROM exact_hits
    UNION ALL
    SELECT chunk_id, 1.0 / (60.0 + rk) AS rrf_part FROM bm25_hits
    UNION ALL
    SELECT chunk_id, 1.0 / (60.0 + rk) AS rrf_part FROM vec_hits
)
SELECT c.chunk_id,
       c.doc_id,
       c.title,
       SUM(r.rrf_part) AS rrf_score
FROM rrf_union r
JOIN doc_chunks c ON c.chunk_id = r.chunk_id
GROUP BY c.chunk_id, c.doc_id, c.title
ORDER BY rrf_score DESC
LIMIT 20;
```

---

### 第 18 话 · 前台大姐与绝密泄密

![第18话 · 前台大姐与绝密泄密](./assets/search-town-18.jpg)

在把请求交到检索引擎之前，需要增加一道**查询理解（Query Understanding）**环节，把自然语言拆解为清晰的结构化条件：先做拼写纠正（`蓝芽` 转为 `蓝牙`），再区分必须命中的核心词与可降低权重的修饰词，抽取出价格、时间这类明确的筛选条件，必要时再补上同义词，或根据首轮命中结果自动补充相关词（伪相关反馈 RM3）。

可就在查询理解刚上线不久，一次内部检索触发了严重的安全事故：实习生搜索 `年终奖方案`，结果列表的第一条竟是一份无权查看的机密文档。排查代码发现，权限校验被写成了**后过滤（Post-Filtering）**——先按向量相似度取出前 10 名，再在外部剔除无权限的记录。这种写法埋着两重隐患：如果前 10 条恰好都无权查看，过滤后结果会直接变为空；更危险的是，只要中间缓存、日志或摘要模块在过滤之前读取了候选列表，就会导致未授权信息泄露。

```sql
-- 为后续结构化过滤与分面统计补充属性列
ALTER TABLE doc_chunks
    ADD COLUMN category TEXT NOT NULL DEFAULT 'general',
    ADD COLUMN brand    TEXT NOT NULL DEFAULT '',
    ADD COLUMN price    NUMERIC(10, 2);

-- 1. 经过查询理解拆解后的结构化查询示例
-- 原查询："跑步 蓝芽耳机 500内 别太重" -> 核心词：蓝牙耳机；补充词：跑步 轻量化；价格条件：price <= 500
SELECT chunk_id, title, price, paradedb.score(chunk_id) AS score
FROM doc_chunks
WHERE chunk_id @@@ paradedb.boolean(
    must   => ARRAY[paradedb.term('status', 'published'), paradedb.match('content', '蓝牙耳机')],
    should => ARRAY[paradedb.boost(0.4, paradedb.match('content', '跑步 轻量化'))]
)
  AND price <= 500
ORDER BY score DESC
LIMIT 20;

-- 2. 错误示例（后过滤）：先截取 Top-10 再检查权限，易导致结果被滤空或中间层越权泄露
WITH unsafe_top10 AS (
    SELECT chunk_id, tenant_id, acl_roles
    FROM doc_chunks
    ORDER BY embedding::halfvec(1024) <=> :query_vec::halfvec(1024)
    LIMIT 10
)
SELECT *
FROM unsafe_top10
WHERE tenant_id = :user_tenant AND acl_roles && :user_roles;
```

---

## 卷四 · 权限前置、分面统计与多阶段排序（第 19–25 话）

*把安全边界牢牢立在检索之前后，排序系统开始分层运转：从数千条合规候选中，经历分面筛选、质量校正、粗排初筛、机器学习精排与跨编码器细审，最后整理成干净易读的首页。*

### 第 19 话 · 铁面安检员与挑花眼

![第19话 · 铁面安检员与挑花眼](./assets/search-town-19.jpg)

权限校验必须严格**前置（Pre-Filtering）**，在检索截取之前就把无权访问的文档挡在门外。在 PostgreSQL 中，为租户编号 `tenant_id` 与角色数组 `acl_roles` 建立索引后，权限条件可以直接与检索语句合并执行。

前置过滤在词法倒排上运转良好，但在 HNSW 向量索引上藏着一个细节问题：如果当前用户有权查看的文档只占全库的 0.5%，传统的 HNSW 图搜索遍历完固定的步数（`ef_search`）后，遇到的几乎全是无权节点，最终可能只凑出两三条结果。`pgvector 0.8` 及以上版本引入了**迭代扫描（`hnsw.iterative_scan`）**——当已遍历的节点经过权限过滤后仍不足 `LIMIT K` 条时，引擎会自动扩大图搜索范围，直到凑齐足够的合规候选（若符合条件的记录极少，优化器则会直接通过权限索引筛选后再算精确距离）。安全问题解决后，用户宽泛地搜索 `耳机` 会面对三千多条结果，缺少清晰的分类统计帮助他缩小范围。

```sql
-- 1. 增加多租户与角色权限字段，并建立权限索引
ALTER TABLE doc_chunks
    ADD COLUMN tenant_id BIGINT NOT NULL DEFAULT 1,
    ADD COLUMN acl_roles TEXT[] NOT NULL DEFAULT ARRAY['public'];

CREATE INDEX idx_chunks_acl_gin
    ON doc_chunks USING gin (acl_roles)
    WHERE status = 'published';

CREATE INDEX idx_chunks_tenant_status
    ON doc_chunks (tenant_id, status);

-- 2. 权限前置的向量检索：开启迭代扫描，避免低权限占比时召回数量不足
BEGIN;
SET LOCAL hnsw.ef_search = 80;
SET LOCAL hnsw.iterative_scan = strict_order;

SELECT chunk_id,
       title,
       1 - (embedding <=> :query_vec::vector) AS cos_sim
FROM doc_chunks
WHERE status = 'published'
  AND tenant_id = :user_tenant
  AND acl_roles && :user_roles -- 角色数组存在交集即表示具备访问权限
ORDER BY embedding::halfvec(1024) <=> :query_vec::halfvec(1024)
LIMIT 20;
COMMIT;
```

---

### 第 20 话 · 分面导购与垃圾水军

![第20话 · 分面导购与垃圾水军](./assets/search-town-20.jpg)

为了让用户在搜宽泛词时快速缩小范围，结果旁边通常会附上分类统计（行业里常叫**分面统计，Facets**）：在命中集合上顺带统计出每个类目、价格区间、近一年更新等维度各自包含多少篇文档，供用户点选筛选。

筛选变方便了，可仔细看一眼排在前几位的文档，质量却参差不齐——排第一的是到处拼凑热门词的采集站页面，排第二的是三年前早已失效的旧公告，真正权威的官方文档反而落在后面。原因很直观：目前的排序公式只衡量了“文本像不像”，完全没考虑文档的**来源可不可靠、内容新不新，以及是不是拼凑字数的低质页面**。

```sql
-- 在合规的检索命中集合上，一次统计多个维度的分面数量（类目、价格带、近一年更新）
WITH matched AS (
    SELECT chunk_id, category, price, updated_at
    FROM doc_chunks
    WHERE status = 'published'
      AND tenant_id = :user_tenant
      AND acl_roles && :user_roles
      AND chunk_id @@@ paradedb.match('content', '耳机')
)
SELECT
    category,
    CASE
        WHEN price < 200 THEN '0-200'
        WHEN price <= 500 THEN '200-500'
        ELSE '500+'
    END AS price_bucket,
    COUNT(*) AS total_cnt,
    COUNT(*) FILTER (WHERE updated_at >= NOW() - INTERVAL '365 days') AS recent_1y_cnt
FROM matched
GROUP BY GROUPING SETS ((category), (price_bucket), ());
```

---

### 第 21 话 · 三剑客治水军与学霸累晕

![第21话 · 三剑客治水军与学霸累晕](./assets/search-town-21.jpg)

用后台定时任务提前给每篇文档算好三项参考分存进数据库：看引用关系和官方身份的**权威度**、按时间推移慢慢降分的**时效衰减公式** `exp(-λ × Δt)`，以及识别模板重复与低质内容的**扣分项**。引入这三项校正后，采集站和陈旧帖迅速退居后排，权威文档重回首页。

接下来遇到的是耗时限制。若想让更精细的神经网络重排模型把关，把召回出来的两千条候选直接全部送进去推理，单条哪怕只花 2 毫秒，整批处理也要耗掉 4 秒，完全超出了在线响应的时限。因此现代搜索引擎普遍采用**多阶段筛选漏斗**：召回层拉出数千条，粗排层在几毫秒内缩减到约 100 条，精排层只细审前 30 至 50 条，最后由重排层整理出展示给用户的 10 至 20 条。

```sql
-- 1. 为文档表补充离线计算的权威度、作弊惩罚与更新时间字段
ALTER TABLE documents
    ADD COLUMN authority_score DOUBLE PRECISION NOT NULL DEFAULT 0.5, -- 范围 [0, 1]
    ADD COLUMN spam_penalty    DOUBLE PRECISION NOT NULL DEFAULT 0.0, -- 范围 [0, 1]
    ADD COLUMN updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW();

-- 2. 在融合后的候选中叠加权威度、时效衰减（半衰期约 180 天）与作弊压制，并截断至 Top-100
WITH rrf_candidates(chunk_id, rrf_score) AS (
    SELECT * FROM unnest(:rrf_chunk_ids::BIGINT[], :rrf_scores::DOUBLE PRECISION[])
)
SELECT c.chunk_id,
       c.title,
       r.rrf_score
         * (0.6 + 0.4 * d.authority_score)
         * EXP(-0.00385 * GREATEST(EXTRACT(EPOCH FROM (NOW() - d.updated_at)) / 86400.0, 0))
         * (1.0 - 0.8 * d.spam_penalty) AS quality_adjusted_score
FROM rrf_candidates r
JOIN doc_chunks c ON c.chunk_id = r.chunk_id
JOIN documents  d ON d.doc_id   = c.doc_id
ORDER BY quality_adjusted_score DESC
LIMIT 100;
```

---

### 第 22 话 · 粗排海选与调权抓狂

![第22话 · 粗排海选与调权抓狂](./assets/search-town-22.jpg)

粗排把候选集迅速收敛到 100 条之后，系统吞吐稳住了，可排序策略的维护却陷入了拉锯。随着纳入考量的特征越来越多——词法分、向量分、标题命中、权威度、文档年龄、历史点击率、查询意图类型——靠人工编写线性加权公式很快力不从心：把价格和销量权重调高以照顾商品查询时，教程类查询的权威性与时效排序就跟着偏了。

简单相加的公式很难表达“分情况看待”的组合规则（比如用户查故障排查时，近一周的更新比历史总点击量重要得多）。要同时兼顾几十维特征，就需要把人工调参交给从真实数据中学习规律的排序模型——**Learning to Rank（LTR）**，数据库则负责高效地一次性拉齐前 100 条候选的结构化特征。

```sql
-- 文档近 30 天在线交互统计表（由定时汇总任务更新）
CREATE TABLE IF NOT EXISTS doc_online_stats (
    doc_id             BIGINT PRIMARY KEY REFERENCES documents(doc_id) ON DELETE CASCADE,
    ctr_30d            DOUBLE PRECISION NOT NULL DEFAULT 0.0,
    sat_click_rate_30d DOUBLE PRECISION NOT NULL DEFAULT 0.0,
    updated_at         TIMESTAMPTZ DEFAULT NOW()
);

-- 一次批量查询拉出 Top-100 候选的全部结构化特征，交由应用层 LTR 模型统一打分
WITH candidates(chunk_id, doc_id, bm25_score, vec_score, rrf_score) AS (
    SELECT *
    FROM unnest(
        :c_chunk_ids::BIGINT[],
        :c_doc_ids::BIGINT[],
        :c_bm25::DOUBLE PRECISION[],
        :c_vec::DOUBLE PRECISION[],
        :c_rrf::DOUBLE PRECISION[]
    )
)
SELECT c.chunk_id,
       c.doc_id,
       c.bm25_score,
       c.vec_score,
       c.rrf_score,
       (ch.title ILIKE '%' || :core_term || '%')::INT       AS title_exact_hit,
       d.authority_score,
       d.spam_penalty,
       EXTRACT(EPOCH FROM (NOW() - d.updated_at)) / 86400.0 AS doc_age_days,
       COALESCE(s.ctr_30d, 0.0)                             AS hist_ctr_30d,
       COALESCE(s.sat_click_rate_30d, 0.0)                  AS hist_sat_rate_30d
FROM candidates c
JOIN doc_chunks ch ON ch.chunk_id = c.chunk_id
JOIN documents  d  ON d.doc_id    = c.doc_id
LEFT JOIN doc_online_stats s ON s.doc_id = c.doc_id;
```

---

### 第 23 话 · LTR 考官与否定陷阱

![第23话 · LTR考官与否定陷阱](./assets/search-town-23.jpg)

改用 **LambdaMART** 这类把整组候选放在一起比高低的树模型（列表级 Listwise 排序）后，模型会直接朝着提升 NDCG 排名的方向学习不同场景下的权重组合，商品和教程两边的排序都自然了很多。

可一次看似简单的查询 `支持快充吗`，却把一篇写着 **`不支持快充`** 的文档排在了首位。拆开特征就能明白缘由：两句话的字面重合极高，双塔向量相似度也接近满分，文档本身还常被点击。无论是双塔向量模型（问题和文档分别独立编码）还是基于统计特征的树模型，都缺少**查询词与文档词之间逐字逐句的细粒度交叉比对**，因此很难敏锐捕捉“支持与不支持”“大于与小于”这类一字之差的语义反转。

```sql
-- 从历史曝光与点击日志构造 LTR 训练样本
-- 关键原则：直接读取展示当下保存的特征快照（features_jsonb），避免把事后才知道的数据混进训练（特征穿越）
SELECT
    e.query_id,
    e.doc_id,
    CASE
        WHEN c.dwell_sec >= 30 THEN 3    -- 长停留满意点击
        WHEN c.dwell_sec >= 10 THEN 2    -- 有效阅读点击
        WHEN c.doc_id IS NOT NULL THEN 1 -- 短暂点击或立即返回
        ELSE 0                           -- 曝光未点击
    END AS relevance_label,
    e.position AS shown_position,        -- 保留展示位次，训练时用来修正“排前面更容易被点”的偏差（IPS）
    e.features_jsonb
FROM search_exposures e
LEFT JOIN search_clicks c
  ON c.trace_id = e.trace_id AND c.doc_id = e.doc_id
WHERE e.created_at >= NOW() - INTERVAL '30 days';
```

---

### 第 24 话 · 双镜纠察与五条撞脸

![第24话 · 双镜纠察与五条撞脸](./assets/search-town-24.jpg)

要识破否定词与条件限定的语义反转，就需要请出**交叉编码器（Cross-Encoder）精排模型**（例如量化部署在 ONNX Runtime 中的 BGE-Reranker 或 MiniLM）。它把查询和单条候选拼接在一起输入 Transformer，让两个句子的每个词在每一层注意力机制中直接交互，那个改变句意的“不”字再也藏不住了。因为前面已有粗排把候选压到 30 至 50 条，精排的整体耗时可以稳定控制在 30 毫秒左右。

单条结果终于判断得足够准确，可往下翻一页，新的体验问题冒了出来：前五条结果竟全部来自同一篇长文档的相邻片段；遇到生僻的长尾词时，偶尔还是会直接返回空页。精排模型只负责评估每一条候选与问题的相关程度，并不关心整页结果的多样性、可读摘要以及无结果时的补救。

```sql
-- 1. 仅对粗排筛出的 Top-50 回表读取截断后的正文，送往 Cross-Encoder 服务精排
--    避免对数千条初筛结果读取大字段造成网络与内存负担
SELECT chunk_id,
       doc_id,
       title,
       left(content, 1200) AS text_for_rerank -- 贴合精排模型约 512 token 的输入上限
FROM doc_chunks
WHERE chunk_id = ANY(:pre_rank_top50_ids);

-- 2. 检查精排前 10 名中是否存在单一文档过度聚集的情况
SELECT doc_id, COUNT(*) AS chunks_in_top10
FROM unnest(:rerank_top10_doc_ids::BIGINT[]) AS t(doc_id)
GROUP BY doc_id
HAVING COUNT(*) > 2;
```

---

### 第 25 话 · 美工姐收尾与新帖隐身

![第25话 · 美工姐收尾与新帖隐身](./assets/search-town-25.jpg)

展示前的最后一道工序交给**重排层（Re-Rank）**：先按文档编号做数量限制（例如同一篇文档在首页最多出现 2 个片段），必要时配合 **MMR 算法**（在“相关性高”和“别跟已选结果太像”之间做平衡）；再用 `ts_headline()` 围绕命中的词动态裁剪出带高亮标记的摘要；当主查询命中条数过少时，则按预设策略放宽次要修饰词或回退到语义召回，避免直接给用户呈现空白页。

页面变得整洁而体面，可作者们很快找上门来：刚发布的新公告怎么搜不到，刚刚删除的错误通知怎么还挂在第一名？掀开后台流程一看，索引更新还是靠每天凌晨把整库重新建一遍，白天的一切新增、修改与删除都要干等到次日才能生效。

```sql
-- 重排收尾：按文档限制首页露出条数（每篇最多 2 个片段）并生成命中词高亮摘要
WITH reranked(chunk_id, final_score) AS (
    SELECT * FROM unnest(:rerank_ids::BIGINT[], :rerank_scores::DOUBLE PRECISION[])
),
capped AS (
    SELECT r.chunk_id,
           c.doc_id,
           c.title,
           c.heading_path,
           c.content,
           r.final_score,
           ROW_NUMBER() OVER (PARTITION BY c.doc_id ORDER BY r.final_score DESC) AS doc_rank
    FROM reranked r
    JOIN doc_chunks c ON c.chunk_id = r.chunk_id
)
SELECT chunk_id,
       doc_id,
       title,
       heading_path,
       final_score,
       ts_headline(
           'zhcfg',
           content,
           plainto_tsquery('zhcfg', :query_text),
           'StartSel=<mark>, StopSel=</mark>, MaxFragments=2, MaxWords=35, MinWords=15'
       ) AS highlighted_snippet
FROM capped
WHERE doc_rank <= 2
ORDER BY final_score DESC
LIMIT 10;
```

---

## 卷五 · 近实时写入、分布式扩展与高可用治理（第 26–31 话）

*小镇长成了不眠的城。随着文档迈向千万级、早高峰涌来密集请求，单机数据库的物理边界逐一显现：近实时增量更新、水平分片、分页内存控制、缓存与容错隔离，以及不让监控悄无声息地失效。*

### 第 26 话 · 实时邮差与木屋撑裂

![第26话 · 实时邮差与木屋撑裂](./assets/search-town-26.jpg)

要让新公告在几秒内可被搜到、删掉的文档立刻隐身，必须把夜间全量重建改成**近实时增量更新（Near Real-Time）**。写入业务库时，在同一个事务里往变更记录表 `index_outbox` 多写一条通知，后台程序通过 `FOR UPDATE SKIP LOCKED` 并行领取，完成分块和算向量后逐条更新进索引。在底层存储上，PostgreSQL 依靠预写日志（WAL）与多版本并发控制（MVCC）保证持久与立即可见，由 Autovacuum 异步回收旧版本；而在 `pg_search` 或 Lucene 这类基于 **LSM-Tree** 思路的引擎里，写入先记日志，每隔约一秒把内存里攒下的新内容写成不再改动的小文件段（Segment），删除只是先贴个删除标记（墓碑），再由后台线程慢慢合并小段、腾出空间。

增量写入顺畅运行了一阵，随着文档规模逼近千万级，单台数据库服务器的物理上限终于到来：HNSW 向量图几乎占满内存，高频更新引发频繁的磁盘回收波动，更要命的是单机一旦发生硬件故障，整套搜索服务就会彻底中断。

```sql
-- 1. 变更记录表（Outbox 模式）：和业务修改在同一个事务里提交，避免通知丢失
CREATE TABLE index_outbox (
    event_id   BIGSERIAL PRIMARY KEY,
    doc_id     BIGINT NOT NULL,
    op_type    TEXT NOT NULL CHECK (op_type IN ('UPSERT', 'DELETE')),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    processed  BOOLEAN NOT NULL DEFAULT FALSE
);

-- 2. 多个后台消费进程并发拉取待处理批次，SKIP LOCKED 保证互不阻塞、不重复消费
WITH batch AS (
    SELECT event_id, doc_id, op_type
    FROM index_outbox
    WHERE processed = FALSE
    ORDER BY event_id
    LIMIT 100
    FOR UPDATE SKIP LOCKED
)
UPDATE index_outbox o
SET processed = TRUE
FROM batch b
WHERE o.event_id = b.event_id
RETURNING b.doc_id, b.op_type;

-- 3. 查看待清理旧行版本（死元组）的比例和自动清理时间，判断更新压力是不是快扛不住了
SELECT relname,
       n_live_tup,
       n_dead_tup,
       round(100.0 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 2) AS dead_ratio_pct,
       last_autovacuum
FROM pg_stat_user_tables
WHERE relname IN ('documents', 'doc_chunks');
```

---

### 第 27 话 · 分片副本与深翻爆内存

![第27话 · 分片副本与深翻爆内存](./assets/search-town-27.jpg)

单机内存和可靠性不够用时，就要靠多加机器来分担压力（横向扩展）：在 PostgreSQL 体系里，可以用 **Citus 水平分片加只读副本**；等搜索变成独立的核心服务、数据迈向亿级时，再通过 **Debezium（监听数据库变动）+ Kafka** 把变更同步给专用的分布式引擎（例如 **OpenSearch / Elasticsearch** 负责词法分片，**Qdrant / Milvus** 负责向量分片）。数据按哈希分散到多个分片，每个分片配置副本，单节点故障时副本自动接管，容量与吞吐随之倍增。

分布式集群刚通电，两处此前单机时代不存在的问题立刻浮现出来。其一是**各分片单独算权重导致的偏差（局部 IDF 偏差）**：每个分片只知道自己那一份文档的词频，数据偏少或分配不均时，同一个词在不同分片算出的 BM25 分数基准会不一样。其二是**深分页把内存挤爆**：假设有 `S` 个分片，用户跳到第 `OFFSET 10000 LIMIT 10` 页，负责汇总结果的节点不知道全局第 10001 到 10010 名落在哪台机器上，只能要求每个分片都把前 10010 条传回来，在内存中对 `10010 × S` 条记录做全局归并后再丢弃前 10000 条，并发稍高便会耗尽内存。

```sql
-- 1. Citus 按租户键水平分片示意（从单机平滑过渡到分布式集群）
-- SELECT create_distributed_table('doc_chunks', 'tenant_id');

-- 2. 深分页隐患示例：OFFSET 10000 会迫使每个分片返回前 10010 条记录参与归并
EXPLAIN (ANALYZE, BUFFERS)
SELECT chunk_id, title, paradedb.score(chunk_id) AS score
FROM doc_chunks
WHERE status = 'published'
  AND chunk_id @@@ paradedb.match('content', '蓝牙耳机')
ORDER BY score DESC, chunk_id DESC
OFFSET 10000 LIMIT 10;
```

---

### 第 28 话 · 摇铃归并与早高峰拖尾

![第28话 · 摇铃归并与早高峰拖尾](./assets/search-town-28.jpg)

对于各分片词频不一致的问题，数据偏少或分布不均时，可以先多跑一轮把全库词频汇总起来再统一打分（DFS Query Then Fetch）；针对深分页，则在接口层彻底取消大跨度跳页，改用**游标分页（Keyset Pagination / `search_after`）**——带着上一页最后一条记录的 `(score, chunk_id)` 作为位置锚点，每个分片只需扫描锚点之后的 `K` 条，无论翻到第几百页，内存与网络传输量始终保持恒定。

到了早高峰，系统又遇上了高并发下的**长尾延迟**：大量用户反复搜索少数几个热门词，白白消耗重复算力；同时一次分布式查询需要等待所有分片全部返回，只要其中一个节点恰好在做垃圾回收或磁盘合并，整次请求的 P99 延迟就会被拖慢。这时可以加上 **Redis 多级缓存**（缓存热门结果、常见查询向量和权限筛选集合），在入口控制请求速率（令牌桶限流），并对只读副本启用**对冲请求（Hedged Requests）**——要是其中一个副本慢过平时 95% 的耗时还没回话，立刻向另一个健康副本补发同样的查询，谁先回来用谁的。

```sql
-- 游标分页（Keyset Pagination）：携带上一页末条记录的 (last_score, last_chunk_id) 续翻
-- 无论翻到多少页，每个分片只需返回游标之后的 10 条，彻底避免大 OFFSET 归并
WITH scored AS (
    SELECT chunk_id,
           title,
           paradedb.score(chunk_id) AS score
    FROM doc_chunks
    WHERE status = 'published'
      AND tenant_id = :user_tenant
      AND chunk_id @@@ paradedb.match('content', :query_text)
)
SELECT chunk_id, title, score
FROM scored
WHERE (score, chunk_id) < (:last_score, :last_chunk_id) -- 分数相同时按主键排先后，防止翻页漏项
ORDER BY score DESC, chunk_id DESC
LIMIT 10;
```

---

### 第 29 话 · 冷柜缓存与冒烟白屏

![第29话 · 冷柜缓存与冒烟白屏](./assets/search-town-29.jpg)

缓存与限流让系统稳稳度过了早高峰，可一次突发的机房故障敲响了新的警钟：承载向量编码与 Cross-Encoder 精排的 GPU 服务同时失去响应，结果整个搜索接口彻底卡死，向前端返回一片 500 错误。

排查链路后发现，问题不在 GPU 故障本身，而在于**缺少故障隔离与分层超时控制**。负责串联各步骤的服务把所有外部调用塞进了同一个线程池，也没给精排和向量单独设超时；GPU 那边一卡住，线程很快全被占满，连原本几十毫秒就能查完的 BM25 词法检索也被拖垮。稳妥的做法是把连接池和超时时间分开管（**舱壁隔离**）：查询理解、数据库检索、向量调用和精排推理各用各的池子，各自设好时间上限。

```sql
-- 在搜索请求事务内设置数据库级硬超时，防止单条异常慢查询长期占满连接池
BEGIN;
SET LOCAL statement_timeout = '80ms'; -- 超时立即中断查询并释放数据库资源
SET LOCAL lock_timeout      = '20ms'; -- 禁止在线读请求被表级维护锁长期阻塞

SELECT chunk_id, title
FROM doc_chunks
WHERE status = 'published'
  AND tenant_id = :user_tenant
  AND chunk_id @@@ paradedb.match('content', :query_text)
LIMIT 20;
COMMIT;

-- 应用服务里各步骤的超时时间分配参考（总上限 150ms）：
-- 查询理解与缓存读取 15ms | 词法与向量并行召回 60ms | Cross-Encoder 精排 45ms | 重排回表 20ms
```

---

### 第 30 话 · 黄牌保底与安静灾难

![第30话 · 黄牌保底与安静灾难](./assets/search-town-30.jpg)

做好独立熔断与超时隔离后，再遇到 GPU 推理超时，搜索服务会在几十毫秒内自动切换为**纯 BM25 保底通道**继续提供服务。同时，返回结果和内部日志都要如实标上 `degraded = true` 和降级原因。明确标出来很重要，这样缓存就不会把简化版结果当成正常热门结果存很久，后续训练模型时也不会把这段时间的异常点击混进去。

高可用机制刚刚站稳，一次偶然的巡检却让人惊出一身冷汗：监控面板已经连续七天风平浪静、零告警，顺着上报管道一查，才发现日志收集进程早在七天前就悄无声息地断掉了。常规阈值告警在“根本没有数据上报”时并不会触发。所以做监控排查时，除了用 **`pg_stat_statements`** 和 **OpenTelemetry 链路编号（`TraceID`）** 看每一步花了多久，还得加上**“收不到数据时就报警”的心跳检查**（比如 Prometheus 的 `absent()`），免得监控自己断了还没人发现。

```sql
-- 1. 通过 pg_stat_statements 排查耗时偏高或共享缓存命中率下降的检索 SQL
SELECT left(query, 90) AS sql_preview,
       calls,
       round(mean_exec_time::numeric, 2) AS avg_ms,
       round(max_exec_time::numeric, 2)  AS max_ms,
       round(100.0 * shared_blks_hit / NULLIF(shared_blks_hit + shared_blks_read, 0), 2) AS cache_hit_pct
FROM pg_stat_statements
WHERE query ILIKE '%doc_chunks%'
ORDER BY mean_exec_time DESC
LIMIT 10;

-- 2. 日志上报心跳巡检：若最近 5 分钟内新增记录为 0，由外部告警系统立即发出异常通知
SELECT COUNT(*) AS logs_last_5m,
       MAX(created_at) AS last_seen_at
FROM search_query_logs
WHERE created_at >= NOW() - INTERVAL '5 minutes';
```

---

### 第 31 话 · 提灯更夫与权重挨骂

![第31话 · 提灯更夫与权重挨骂](./assets/search-town-31.jpg)

挂上全局 `TraceID` 和失声告警后，系统的每一次呼吸都清晰可见。某天，工程师微调了一组同义词权重，自己挑了几个常见词试搜了一遍觉得效果不错，便直接发布了。第二天，客服陆续收到许多反馈：一批平时表现稳定的老查询结果全乱了顺序。

这次教训说明了一件很实在的事：**运行状态监控只能证明服务没挂、响应不算慢，却看不出搜出来的东西是更准了还是更歪了**。光靠自己随手搜几个词来决定能不能上线，既主观又容易漏掉隐藏问题。想让每次改动都有据可依，得先把每次搜索的输入、耗时和返回列表规规矩矩记下来，再用自动化的上线前效果测试去把关。

```sql
-- 结构化搜索请求日志表：按月分区，便于按时间快速归档清理
-- 日均日志超过千万行时，可以把日志写入改到 ClickHouse 这类擅长统计大日志的分析数据库
CREATE TABLE search_query_logs (
    trace_id        UUID NOT NULL,
    user_id         BIGINT,
    tenant_id       BIGINT NOT NULL,
    raw_query       TEXT NOT NULL,
    rewritten_query TEXT,
    degraded        BOOLEAN NOT NULL DEFAULT FALSE,
    degrade_reason  TEXT,
    total_ms        INT NOT NULL,
    recall_ms       INT,
    rerank_ms       INT,
    result_count    INT NOT NULL,
    top_doc_ids     BIGINT[],
    exp_bucket      TEXT, -- 所属在线对照实验分组
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (trace_id, created_at)
) PARTITION BY RANGE (created_at);

CREATE TABLE search_query_logs_2026_12 PARTITION OF search_query_logs
    FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');
```

---

## 卷六 · 离线评测、在线实验与持续演进（第 32–36 话）

*最后一块拼图归位：用统一的标尺代替直觉，用真实流量的对照实验检验改进，把每天线上暴露的不足转化为明天的养分，在五项相互制衡的工程目标间保持清醒的平衡。*

### 第 32 话 · 抢座体检与满分翻车

![第32话 · 抢座体检与满分翻车](./assets/search-town-32.jpg)

上线前的效果测试先定下四项指标和一条硬性要求。假设某道测试题在标注集里共有 **4 篇**相关文档（分值分别是 `3分`、`2分`、`1分`、`1分`），而系统实际返回的前 3 名得分依次是 **`[0, 3, 1]`**（第 1 名不相关，第 2 名最相关，第 3 名弱相关），四项指标手算如下：

- **`Recall@3`（找全了吗）**：前 3 名命中了 2 篇相关文档，除以全库共 4 篇相关文档 = **`2 / 4 = 0.50`**。
- **`Precision@3`（找准了吗）**：前 3 名里有 2 篇相关，除以返回总数 3 篇 = **`2 / 3 ≈ 0.67`**。
- **`MRR`（第一个正确答案排第几）**：第一个相关文档落在了第 2 位，取倒数 = **`1 / 2 = 0.50`**（如果排第 1 位就是满分 `1.0`）。
- **`NDCG@3`（既看相关度高低，又看排得够不够靠前）**：
  1. 先算实际得分 **`DCG@3 = Σ [ (2^rel_i - 1) / log2(i + 1) ]`**——分子把 0/1/2/3 分拉大成 `0 / 1 / 3 / 7`，分母让越靠后打折越狠：第 1 位 `0 / log2(2) = 0`，第 2 位 `7 / log2(3) ≈ 4.42`，第 3 位 `1 / log2(4) = 0.50`，合计 **`4.92`**。
  2. 再算理想满分顺序 `[3, 2, 1]` 的 **`IDCG@3`**：`7 / log2(2) + 3 / log2(3) + 1 / log2(4) = 7.00 + 1.89 + 0.50 = 9.39`。
  3. 两者相除得 **`NDCG@3 = 4.92 / 9.39 ≈ 0.52`**（满分 `1.0`）。只因把最相关的 `3` 分文档错排到了第 2 位、又漏掉了 `2` 分文档，得分立刻被扣掉了近一半。

另外，针对专门测试越权的题，**越权次数必须严格等于 0**。

然而不久后又出了插曲：有人在离线评测中把指标调到了近乎满分，一发布到线上，真实用户满意度却明显下降。复盘发现，团队长期只对着同一份公开测试集反复修改规则，模型和权重记住了旧题的巧合特征，产生了严重的过拟合。解决办法是将标注集严格拆分为 **`dev`（日常开发调试集）** 与 **冻结封存的 `holdout`（仅在最终发版前验收，严禁针对其定向调参）**，并且按热门词、生僻词、带否定词的句子和越权测试题分别抽样，免得题型偏科。

```sql
-- 1. 离线评测标注集（区分 dev 与冻结 holdout）及每次策略跑批的结果表
CREATE TABLE eval_qrels (
    qid          INT NOT NULL,
    query_text   TEXT NOT NULL,
    split        TEXT NOT NULL CHECK (split IN ('dev', 'holdout')),
    query_type   TEXT NOT NULL, -- head / tail / negation / acl_adversarial
    doc_id       BIGINT NOT NULL,
    rel_grade    INT NOT NULL CHECK (rel_grade BETWEEN 0 AND 3), -- 0 不相关至 3 高度相关
    is_forbidden BOOLEAN NOT NULL DEFAULT FALSE,                 -- 权限对抗标记：绝不允许召回
    PRIMARY KEY (qid, doc_id)
);

CREATE TABLE eval_run_results (
    run_id     TEXT NOT NULL,
    qid        INT NOT NULL,
    doc_id     BIGINT NOT NULL,
    rank_pos   INT NOT NULL,
    latency_ms INT NOT NULL,
    PRIMARY KEY (run_id, qid, rank_pos)
);

-- 2. 在冻结 holdout 集上计算 Recall@10、MRR@10、NDCG@10 与越权次数
WITH joined AS (
    SELECT r.qid,
           r.rank_pos,
           COALESCE(q.rel_grade, 0) AS rel,
           COALESCE(q.is_forbidden, FALSE) AS is_forbidden
    FROM eval_run_results r
    LEFT JOIN eval_qrels q ON q.qid = r.qid AND q.doc_id = r.doc_id
    WHERE r.run_id = :target_run_id
      AND r.rank_pos <= 10
      AND EXISTS (SELECT 1 FROM eval_qrels eq WHERE eq.qid = r.qid AND eq.split = 'holdout')
),
dcg_per_q AS (
    SELECT qid,
           SUM((POWER(2.0, rel) - 1.0) / (LN(rank_pos + 1.0) / LN(2.0))) AS dcg10,
           MAX(CASE WHEN rel >= 2 THEN 1.0 / rank_pos ELSE 0.0 END) AS rr,
           COUNT(*) FILTER (WHERE rel >= 2) AS hit_rel_cnt,
           COUNT(*) FILTER (WHERE is_forbidden) AS acl_violations
    FROM joined
    GROUP BY qid
),
idcg_per_q AS (
    SELECT qid,
           SUM((POWER(2.0, rel_grade) - 1.0) / (LN(ideal_rk + 1.0) / LN(2.0))) AS idcg10,
           COUNT(*) FILTER (WHERE rel_grade >= 2) AS total_rel_cnt
    FROM (
        SELECT qid, rel_grade,
               ROW_NUMBER() OVER (PARTITION BY qid ORDER BY rel_grade DESC) AS ideal_rk
        FROM eval_qrels
        WHERE split = 'holdout' AND rel_grade > 0
    ) t
    WHERE ideal_rk <= 10
    GROUP BY qid
)
SELECT
    ROUND(AVG(d.hit_rel_cnt::numeric / NULLIF(i.total_rel_cnt, 0)), 4) AS recall_at_10,
    ROUND(AVG(d.rr)::numeric, 4)                                       AS mrr_at_10,
    ROUND(AVG(d.dcg10 / NULLIF(i.idcg10, 0))::numeric, 4)              AS ndcg_at_10,
    SUM(d.acl_violations)                                              AS acl_violation_cnt
FROM dcg_per_q d
JOIN idcg_per_q i ON i.qid = d.qid;
```

---

### 第 33 话 · 锁卷消融与方案打平

![第33话 · 锁卷消融与方案打平](./assets/search-town-33.jpg)

有了冻结的 `holdout` 评测集，团队可以沿着 `纯 BM25 → 纯向量 → 混合 RRF → 叠加 Cross-Encoder` 一项项对比测试（**消融实验，Ablation Study**）：每增加一个模块，既看它带来了多少 `NDCG@10` 提升，也算清它增加了多少 P95、P99 延迟与机器开销，把复杂却收益微薄的改动挡在架构之外。

不过离线评测也有边界。当新旧两套排序方案在提前打好分的测试集上几乎持平（比如 `0.852` 对 `0.851`）时，光靠人工评分很难分出高下——打分人的眼光未必和真实用户完全一样，也模拟不出用户习惯点第一条、或者连着换词再搜这些真实行为。离线指标达标只是上线的准入门槛，最终的取舍需要交给线上真实流量的对照实验。

```sql
-- 消融实验耗时对比：结合上文的 NDCG@10 结果，共同评估每一层组件的收益与延迟代价
SELECT
    run_id,
    COUNT(DISTINCT qid) AS eval_queries,
    PERCENTILE_CONT(0.50) WITHIN GROUP (ORDER BY latency_ms) AS p50_ms,
    PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY latency_ms) AS p95_ms,
    PERCENTILE_CONT(0.99) WITHIN GROUP (ORDER BY latency_ms) AS p99_ms
FROM eval_run_results
WHERE run_id IN ('01_bm25_only', '02_vec_only', '03_hybrid_rrf', '04_rrf_cross_encoder')
GROUP BY run_id
ORDER BY run_id;
```

---

### 第 34 话 · 分桶赛跑与新词老化

![第34话 · 分桶赛跑与新词老化](./assets/search-town-34.jpg)

在线 **A/B 对照实验**按用户 ID 固定分配分组（哈希分流），保证同一人在实验期间一直看到同一套方案。判断好坏时不光看点击率（CTR），更看重去掉秒退后的**有效停留点击率（Sat-Click）**、**零结果率**和**换词重搜率**，并等样本量足够、确认差距不是碰巧出现（统计显著性检验，如 `p < 0.05`）后再拍板。如果访问量不大，也可以用 **Interleaving（穿插测试）**，把两套方案的结果交替排进同一页给同一个人看，这样更容易测出细微差距。

平稳运行半年后，系统又悄然出现疲态：随着新产品型号和新的行业简称不断出现，去年的分词词典、向量模型与评测集停在原地，新查询的命中质量开始下滑。新词和新说法越来越多，旧系统慢慢跟不上——这通常叫**概念漂移（Concept Drift）**，不持续更新的搜索系统都会随着时间变旧。

```sql
-- 1. 确定性用户分桶表达式：同一用户在同一次实验中稳定归属同一分组
-- SELECT CASE WHEN abs(hashtext(user_id::text || ':exp_rerank_202612')) % 100 < 50
--             THEN 'control_A' ELSE 'treatment_B' END AS exp_bucket;

-- 2. 在线 A/B 实验核心指标汇总（排除触发降级的请求，防止异常数据扭曲实验结果）
WITH valid_reqs AS (
    SELECT trace_id, user_id, exp_bucket, result_count
    FROM search_query_logs
    WHERE created_at >= NOW() - INTERVAL '14 days'
      AND degraded = FALSE
      AND exp_bucket IN ('control_A', 'treatment_B')
),
req_clicks AS (
    SELECT trace_id,
           COUNT(*) AS click_cnt,
           MAX(dwell_sec) AS max_dwell
    FROM search_clicks
    WHERE created_at >= NOW() - INTERVAL '14 days'
    GROUP BY trace_id
)
SELECT
    v.exp_bucket,
    COUNT(*)                                                                AS total_searches,
    ROUND(100.0 * COUNT(*) FILTER (WHERE v.result_count = 0) / COUNT(*), 2) AS zero_result_pct,
    ROUND(100.0 * COUNT(*) FILTER (WHERE c.click_cnt > 0) / COUNT(*), 2)    AS ctr_pct,
    ROUND(100.0 * COUNT(*) FILTER (WHERE c.max_dwell >= 15) / COUNT(*), 2)  AS sat_click_pct
FROM valid_reqs v
LEFT JOIN req_clicks c ON c.trace_id = v.trace_id
GROUP BY v.exp_bucket;
```

---

### 第 35 话 · 永动飞轮与五角天平

![第35话 · 永动飞轮与五角天平](./assets/search-town-35.jpg)

防止系统变旧的办法，是把每天真实使用里暴露的问题收集起来，用来持续改进。定时任务可以从日志里挑出三类很有用的记录：**经常搜出零结果的词**（用来补分词词典、同义词和缺失内容）、**短时间内连着换词再搜的记录**，以及**跳过前三条、点了后排且停留挺久的记录**（那些看起来像、实际不够贴切的前排结果，是很合适的“难负样本”）。在把这些样本加进测试集或用来微调模型之前，要先去掉用户隐私信息，并经人工或模型抽查一遍，免得把乱点的数据混进去拖累排序。

走到这一步，架构设计最朴素的规律也愈发清晰：**相关性效果、响应延迟、硬件成本、数据新鲜度与权限安全**五项指标彼此牵制。追求更精准的多路检索与重排会抬高延迟和算力成本；追求几乎实时的更新速度，会让索引更频繁地合并，内存占用也更容易波动。除了权限安全必须始终坚守之外，其余四项从来没有“全部推到最高”的解，只有契合当前业务阶段的清醒权衡。

```sql
-- 1. 每日提取高频零结果查询，用于更新分词词典、同义词与补充缺失文档
SELECT raw_query,
       COUNT(*) AS miss_cnt,
       COUNT(DISTINCT user_id) AS affected_users
FROM search_query_logs
WHERE created_at >= NOW() - INTERVAL '7 days'
  AND result_count = 0
  AND degraded = FALSE
GROUP BY raw_query
HAVING COUNT(*) >= 10
ORDER BY miss_cnt DESC
LIMIT 50;

-- 2. 提取“跳过前 3 名、点击第 5 名及以后且停留超过 25 秒”的难负样本候选
--    经隐私脱敏与抽检复核后，用于微调双塔编码器与 Cross-Encoder 精排模型
SELECT l.raw_query,
       l.top_doc_ids[1:3] AS skipped_high_rank_docs,
       c.doc_id           AS clicked_low_rank_doc,
       c.position         AS clicked_pos,
       c.dwell_sec
FROM search_query_logs l
JOIN search_clicks c ON c.trace_id = l.trace_id
WHERE l.created_at >= NOW() - INTERVAL '7 days'
  AND c.position >= 5
  AND c.dwell_sec >= 25
LIMIT 200;
```

---

### 第 36 话 · 五角天平与完结回访（完结篇）

![第36话 · 五角天平与完结回访](./assets/search-town-36.jpg)

傍晚的风吹过钟楼阳台，远处的灯火渐次亮起。回望整座小镇长大的轨迹，始终贯穿着一条克制的工程原则：**不必为一百万篇文档提前背负一亿篇文档的分布式运维负担，也不该因为图省事而跳过清洗、去重、权限前置与客观评测。**

在百万级以内，一套配置得当的 **PostgreSQL 扩展组合** 已经足以把清洗、SimHash 去重、分块、BM25F、容错补全、HNSW 向量、RRF 融合、前置权限、分面统计和离线评测完整运行起来；当数据与流量真正迈过阈值时，再逐一引入缓存队列、专用推理节点、分布式分片集群与列式日志分析。而在云层之外，**多模态统一检索**、能够自主拆解问题并多轮查证的 **Agentic Search**，以及能标出段落出处、方便核对的**生成式问答搜索**，正成为下一段旅程的起点。

镜头回到最初那间安静的阁楼，小团子又递来第 01 话里那张写着 `ERR_502` 的旧纸条。这一回，它不再引发漫无边际的顺序扫描，而是从容穿过清洗、索引、权限、重排、熔断与追踪的层层秩序，在毫秒级时间里找出了准确的答案。每遇到一处真实瓶颈，就看清它的底层成因，写下恰如其分的数据结构与 SQL——这座小镇的故事，还会继续写下去。

如需对照查看全部 SQL 语句的逐句讲解与原生/扩展归属，可前往配套文档 [搜索引擎-SQL详解.md](./搜索引擎-SQL详解.md)。

### 
