---
{"dg-publish":true,"permalink":"/技术/基础/数据库/6 MySQL查询优化/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 552" width="900" height="552" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>MySQL查询优化 全文结构</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="551" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="270" y="16" width="360" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="41" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">MySQL 查询优化：先定位，再对症</text>
<line x1="450" y1="56" x2="450" y2="72" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="72" width="860" height="138" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="34" y="93" font-size="13" fill="#374151" text-anchor="start" font-weight="bold">1 定位慢查询：找出问题语句，看它打算怎么执行</text>
<rect x="32" y="104" width="380" height="72" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="222" y="126" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">慢查询日志</text>
<text x="222" y="147" font-size="11.5" fill="#6b7280" text-anchor="middle">Query_time · Lock_time</text>
<text x="222" y="165" font-size="11.5" fill="#6b7280" text-anchor="middle">Rows_examined · Rows_sent</text>
<line x1="412" y1="140" x2="486" y2="140" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="449" y="132" font-size="11" fill="#6b7280" text-anchor="middle">找到语句</text>
<rect x="488" y="104" width="380" height="72" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="678" y="126" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">EXPLAIN</text>
<text x="678" y="147" font-size="11.5" fill="#6b7280" text-anchor="middle">type · key · rows · Extra</text>
<text x="678" y="165" font-size="11.5" fill="#6b7280" text-anchor="middle">SHOW WARNINGS · optimizer trace · EXPLAIN ANALYZE</text>
<text x="450" y="198" font-size="11.5" fill="#9ca3af" text-anchor="middle">Lock_time 高 → 等锁，见《MySQL锁详解》　·　索引没用上或选错 → 见《MySQL索引》</text>
<line x1="450" y1="210" x2="450" y2="226" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="226" width="860" height="52" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450" y="247" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">2 查询执行与优化器</text>
<text x="450" y="268" font-size="11.5" fill="#6b7280" text-anchor="middle">执行器逐行向引擎取数 · 扫描行数的口径 · 成本估算与选错的原因 · 自动改写与局限 · hint</text>
<line x1="450" y1="278" x2="450" y2="302" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="462" y="294" font-size="11.5" fill="#1e3a8a" text-anchor="start">按 Extra 等信号对症</text>
<rect x="20" y="304" width="860" height="232" rx="8" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="325" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">对症：四类常见操作的执行过程与优化</text>
<rect x="32" y="336" width="200" height="188" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="132" y="359" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">3 order by</text>
<rect x="48" y="370" width="168" height="24" rx="12" fill="#fef3c7" stroke="#d97706" stroke-width="1"/>
<text x="132" y="386.5" font-size="11.5" fill="#92400e" text-anchor="middle">Using filesort</text>
<text x="132" y="416" font-size="11.5" fill="#4b5563" text-anchor="middle">sort_buffer 里排序</text>
<text x="132" y="436" font-size="11.5" fill="#4b5563" text-anchor="middle">全字段排序 / rowid 排序</text>
<text x="132" y="456" font-size="11.5" fill="#4b5563" text-anchor="middle">外部排序 · 优先队列</text>
<text x="132" y="476" font-size="11.5" fill="#4b5563" text-anchor="middle">联合索引免排序</text>
<text x="132" y="496" font-size="11.5" fill="#4b5563" text-anchor="middle">order by rand() 与随机取数</text>
<rect x="244" y="336" width="200" height="188" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="344" y="359" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">4 join</text>
<rect x="260" y="370" width="168" height="24" rx="12" fill="#fef3c7" stroke="#d97706" stroke-width="1"/>
<text x="344" y="386.5" font-size="11.5" fill="#92400e" text-anchor="middle">Using join buffer</text>
<text x="344" y="416" font-size="11.5" fill="#4b5563" text-anchor="middle">Index Nested-Loop</text>
<text x="344" y="436" font-size="11.5" fill="#4b5563" text-anchor="middle">BNL → 8.0 的 hash join</text>
<text x="344" y="456" font-size="11.5" fill="#4b5563" text-anchor="middle">MRR 与 BKA</text>
<text x="344" y="476" font-size="11.5" fill="#4b5563" text-anchor="middle">过滤后的小表驱动</text>
<text x="344" y="496" font-size="11.5" fill="#4b5563" text-anchor="middle">left join 的语义陷阱</text>
<rect x="456" y="336" width="200" height="188" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="556" y="359" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">5 临时表与 group by</text>
<rect x="472" y="370" width="168" height="24" rx="12" fill="#fef3c7" stroke="#d97706" stroke-width="1"/>
<text x="556" y="386.5" font-size="11.5" fill="#92400e" text-anchor="middle">Using temporary</text>
<text x="556" y="416" font-size="11.5" fill="#4b5563" text-anchor="middle">用户临时表</text>
<text x="556" y="436" font-size="11.5" fill="#4b5563" text-anchor="middle">内部临时表与 union</text>
<text x="556" y="456" font-size="11.5" fill="#4b5563" text-anchor="middle">group by：索引 / 直接排序</text>
<text x="556" y="476" font-size="11.5" fill="#4b5563" text-anchor="middle">distinct · 松散索引扫描</text>
<text x="556" y="496" font-size="11.5" fill="#4b5563" text-anchor="middle">Memory 引擎与临时表</text>
<rect x="668" y="336" width="200" height="188" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="768" y="359" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">6 count 与分页</text>
<rect x="684" y="370" width="168" height="24" rx="12" fill="#fef3c7" stroke="#d97706" stroke-width="1"/>
<text x="768" y="386.5" font-size="11.5" fill="#92400e" text-anchor="middle">rows 大 · LIMIT 偏移大</text>
<text x="768" y="416" font-size="11.5" fill="#4b5563" text-anchor="middle">count(*) 为什么逐行数</text>
<text x="768" y="436" font-size="11.5" fill="#4b5563" text-anchor="middle">四种 count 写法</text>
<text x="768" y="456" font-size="11.5" fill="#4b5563" text-anchor="middle">计数表与事务</text>
<text x="768" y="476" font-size="11.5" fill="#4b5563" text-anchor="middle">延迟关联 · 游标分页</text>
<text x="768" y="496" font-size="11.5" fill="#4b5563" text-anchor="middle">分页的总数</text>
</svg>


|章节|说明|
|---|---|
|1 定位慢查询|先用慢查询日志找出又慢又频繁的语句，再用 EXPLAIN 看访问方式、扫描行数和额外操作；Extra 里的信号决定往哪一章对症|
|2 查询执行与优化器|执行器按计划逐行向引擎取数据，优化器按估算的成本选索引和关联顺序；成本会估错，有些写法优化器也改写不了，这时才改语句或加 hint|
|3 order by|不能按索引顺序取数据时在 sort_buffer 里排序，单行短用全字段排序、单行长用 rowid 排序，放不下就借临时文件归并；最好的办法是用联合索引让数据天然有序|
|4 join|被驱动表的关联字段有索引时走 Index Nested-Loop，可以放心用；没有索引时 5.7 走 Block Nested-Loop、8.0 改走 hash join；驱动表选过滤后数据量小的那张|
|5 临时表与 group by|用户临时表存放中间结果，内部临时表替 union 去重、替 group by 累计；group by 的优化方向是让输入有序或直接排序|
|6 count 与分页|count(*) 已经是最快的写法，要更快就自己计数，并和业务写入放进同一个事务；深度分页要把“跳过”放到覆盖索引上，或者改成游标分页|

## 1 定位慢查询

**定位慢查询分两步：慢查询日志找出耗时长、扫描多或执行频繁的语句，EXPLAIN 再看优化器打算怎么执行它；Extra 列里的 Using filesort、Using join buffer、Using temporary 分别指向排序、join、临时表三类问题。**

全篇用两张表举例。市民表 `t` 有 10 万行，其中城市是“杭州”的 4000 行；订单表 `t_order` 有 100 万行，`user_id` 对应 `t.id`，平均每个市民 10 个订单。后面各章会按需要给它们加索引，或者假设去掉某个索引，用到时再写明。

```sql
CREATE TABLE t (
  id   int NOT NULL,
  city varchar(16) NOT NULL,
  name varchar(16) NOT NULL,
  age  int NOT NULL,
  addr varchar(128) DEFAULT NULL,
  PRIMARY KEY (id),
  KEY city (city)
) ENGINE=InnoDB;

CREATE TABLE t_order (
  id          int NOT NULL AUTO_INCREMENT,
  user_id     int NOT NULL,
  amount      int NOT NULL,
  create_time datetime NOT NULL,
  PRIMARY KEY (id),
  KEY user_id (user_id)
) ENGINE=InnoDB;
```

### 1.1 慢查询日志

**慢查询日志（slow query log）记录执行时间超过 `long_query_time` 的语句，连同等锁时间、扫描行数、返回行数一起写下来，是找问题语句的第一站。**

它默认关闭，常用参数如下：

|参数|作用|例子|
|---|---|---|
|`slow_query_log`|开关，默认关闭|`SET GLOBAL slow_query_log = 'ON'`|
|`slow_query_log_file`|日志文件路径|生产环境写进配置文件，走变更流程；不要为了看日志去改数据目录的权限|
|`long_query_time`|阈值，单位秒，默认 10；执行时间**大于**它才记，正好等于的不记；可以精确到微秒|线上常设 1 秒；做实验时 `SET long_query_time = 0`，把每条语句都记下来，对照它们的扫描行数|
|`log_queries_not_using_indexes`|没用索引的语句，不管多快都记|搭配 `log_throttle_queries_not_using_indexes` 限制每分钟记几条（默认 0 表示不限），否则日志会不断膨胀；生产环境只短期打开|
|`min_examined_row_limit`|扫描行数超过它才记|设成 100，滤掉只扫几行的语句|
|`log_output`|写文件（FILE，默认）还是写表（TABLE）|写表时记进 `mysql.slow_log`，可以直接用 SQL 查|

`long_query_time` 是会话级变量，连接建立时从全局值复制一份，所以 `SET GLOBAL long_query_time = 1` 只对之后新建的连接生效，已经连着的会话还按旧值记。

日志里每条记录有四个关键字段，偏高时各自指向不同的问题：

|字段|含义|偏高说明什么|例子|
|---|---|---|---|
|`Query_time`|语句总耗时|要乘上执行频次看总量|单次 50ms、每秒执行几千次的语句，往往比单次 2 秒、一天几次的更危险|
|`Lock_time`|等锁的时间|行锁冲突、表锁或 MDL，问题不在执行计划，见[《MySQL锁详解》](5%20MySQL锁详解)|按主键更新一行，`Lock_time` 却占了几秒|
|`Rows_examined`|Server 层从引擎取了多少行（口径见 2.1）|缺索引、索引区分度差、多余的排序或临时表|`select * from t where age > 30` 扫了 10 万行|
|`Rows_sent`|返回给客户端多少行|查询范围太大，或分页太深|一次返回几万行给应用，应用只用前 20 行|

同类语句很多时，用 `mysqldumpslow` 汇总：它把语句里的数字抽象成 `N`、字符串抽象成 `'S'`，只差参数的语句归成一类，统计每类的次数、耗时、锁时间和行数，可以按平均耗时等指标排序、只看前几条。

慢查询日志之外，Performance Schema 的 `events_statements_history_long` 表也能看最近执行的语句，有 `TIMER_WAIT`、`LOCK_TIME`、`ROWS_EXAMINED`、`ROWS_SENT` 等列；前提是对应的 consumer 已经打开，而且它只保留全局最近的一部分语句。`SHOW PROFILE` 已被标为弃用，不再推荐。

### 1.2 EXPLAIN 的各列

**EXPLAIN 不执行语句，只显示优化器选定的执行计划（execution plan）：每一行对应一张“表”的访问，从上往下读就是 join 的顺序；重点看 type、key、rows 和 Extra 四列。**

EXPLAIN 可以用在 SELECT、DELETE、INSERT、REPLACE、UPDATE 前面。这里的“表”含义很宽，FROM 里的子查询、union 的结果都各占一行。

|列|含义|例子|
|---|---|---|
|`id`|这一行属于第几个 SELECT。id 相同时从上往下执行，id 不同时大的先执行；union 结果那一行是 NULL|`(select name from t where city='杭州') union (select name from t where city='苏州')` 输出 id 为 1、2、NULL 三行|
|`select_type`|SELECT 的类型：SIMPLE（没有子查询和 union）、PRIMARY（最外层）、SUBQUERY、DERIVED（FROM 里的子查询，结果放进派生表）、UNION、UNION RESULT；带 DEPENDENT 前缀表示相关子查询，依赖外层的值|子查询里引用了外层的 `t.id`，显示 DEPENDENT SUBQUERY|
|`table`|访问的表或别名，也可能是 `<derivedN>`、`<unionM,N>`、`<subqueryN>`|上面 union 的第三行是 `<union1,2>`|
|`partitions`|命中的分区，没分区是 NULL|—|
|`type`|访问类型，见 1.3|`where id = 25` 是 const|
|`possible_keys`|按条件列出的可能用到的索引|`where city = '杭州'` 列出 city|
|`key`|实际选用的索引，可以不在 `possible_keys` 里|`select city from t` 没有 WHERE，possible_keys 是 NULL，key 却是 city：扫 city 索引比扫主键索引读的页少|
|`key_len`|用到的索引字节数，按列定义的最大长度算，用来判断联合索引用了几列|表用 utf8mb4、给 t 建 `(city, name)` 后，`where city='杭州'` 是 66（16 字符 × 4 字节 + 2 字节长度），再加上 `and name='张三'` 变成 132，说明两列都用上了|
|`ref`|和索引比较的是常量还是前一张表的列|`where city='杭州'` 是 const；join 时 t_order 那一行是 `库名.t.id`|
|`rows`|这一步估计要读的行数，来自采样统计，不考虑 LIMIT 能少读多少|多表时把各行的 rows 相乘，能粗估整个查询要检查多少行|
|`filtered`|按条件过滤后预计剩下的百分比；`rows × filtered / 100` 就是传给下一张表的行数|t 上 `where age > 30` 走全表扫描，rows 约 10 万，filtered 是估计满足 `age > 30` 的比例|
|`Extra`|额外信息，见 1.4|—|

### 1.3 type：访问方式

**type 是这张表的访问方式，常见的从好到差依次是 system、const、eq_ref、ref、range、index、ALL；一般至少要到 range，但它只说明单表怎么访问，还要结合 rows 和 Extra 一起判断。**

完整的顺序从好到差是：system > const > eq_ref > ref > fulltext > ref_or_null > index_merge > unique_subquery > index_subquery > range > index > ALL。

|type|含义|例子|
|---|---|---|
|`system`|表里只有一行，是 const 的特例|只有一行的配置表|
|`const`|用主键或唯一索引的全部列做等值查询，最多一行，优化阶段就当成常量|`select * from t where id = 25`|
|`eq_ref`|join 时被驱动表用主键或唯一非空索引的全部列匹配，每行最多对上一行|`select * from t_order o join t on t.id = o.user_id`：t 那一行是 eq_ref|
|`ref`|用普通索引（或唯一索引的前缀）做等值查询，可能匹配多行|`select * from t where city = '杭州'`；join 时 t_order 按 user_id 查|
|`ref_or_null`|ref 之外再查一次 NULL|在可为 NULL 的索引列上写 `col = 'x' or col is null`|
|`index_merge`|同时用几个索引再合并结果，Extra 里显示 Using union、Using intersect 等|`where id = 25 or city = '杭州'` 可能显示 Using union(PRIMARY,city)|
|`range`|索引上的范围扫描，`between`、`>`、`<`、`in` 都算|`where id between 1 and 100`；`where city in ('杭州','苏州')`|
|`index`|按索引顺序扫完整个索引；同时有 Using index 时是只读索引的覆盖扫描|`select city from t`；`select count(*) from t`|
|`ALL`|全表扫描|`select * from t where age > 30`|

还有一种情况 type 是 NULL：优化阶段就算出了结果，执行时不访问表，比如 `select min(id) from t`，Extra 显示 Select tables optimized away。

type 只反映单表的访问效率。ref 如果要大量回表，可能比 index 的覆盖扫描还慢；index 不带 Using index 时，是按索引顺序一条条回表读整行，基本是随机 IO，代价可能超过 ALL 的顺序扫描；index 带 Using index 虽然只读索引，在亿级大表上也是全量 IO。

### 1.4 Extra：额外操作的信号

**Extra 说明访问这张表时还做了什么：Using index 是好信号；Using filesort、Using temporary、Using join buffer 意味着额外的排序、临时表或无索引关联，是第 3、4、5 章要处理的对象。**

|Extra|含义|例子|怎么处理|
|---|---|---|---|
|Using index|**覆盖索引**（covering index）：要的列都在索引里，只读索引不回表|`select id, city from t where city='杭州'`：city 索引的叶子里带着主键 id|好信号|
|Using where|引擎返回行之后，Server 层再按 WHERE 过滤|`select * from t where age > 30`，type 是 ALL|过滤掉的行很多，说明条件列缺合适的索引|
|Using index condition|**索引下推**（Index Condition Pushdown，ICP）：引擎在索引里先判断能判断的条件，再回表；显示它表示“可以下推”|给 t 建 `(city, name)` 后，`where city='杭州' and name like '%三'`|见[《MySQL索引》](3%20MySQL索引)|
|Using filesort|不能按索引顺序取，要额外排序；名字是历史遗留，内存够时在内存里排，不一定有磁盘 IO|`select city, name, age from t where city='杭州' order by name`|第 3 章|
|Using temporary|用了内部临时表|`select age, count(*) from t group by age`；union|第 5 章|
|Using join buffer (Block Nested Loop)|被驱动表的关联字段没有可用索引，5.7 用 BNL|`t_order.user_id` 没有索引时和 t 关联|第 4 章|
|Using join buffer (hash join)|8.0 用 hash join|同上，在 8.0 上执行|第 4 章|
|Using join buffer (Batched Key Access)|用了 BKA|打开 BKA 后执行 `t join t_order`|第 4 章|
|Using MRR|回表前先把主键排好序|`select * from t where city in ('杭州','苏州')`，关掉按成本判断之后|见[《MySQL索引》](3%20MySQL索引)|
|Using index for group-by|**松散索引扫描**（loose index scan）：每组只读少数几条索引记录|给 t 建 `(city, age)` 后，`select city, max(age) from t group by city`|第 5 章|
|Select tables optimized away|优化阶段已算出结果|`select min(id) from t`|好信号|

几个值常一起出现：`Using index; Using temporary; Using filesort` 表示用了覆盖索引，但读出来的顺序不满足要求，又在临时表上排了一次序。EXPLAIN 不区分内存和磁盘：内存排序和借临时文件的排序都叫 filesort，内存临时表和磁盘临时表都显示 Using temporary，要知道有没有落盘，得看 1.5 的 optimizer trace 和状态变量。

### 1.5 EXPLAIN 之外的工具

**EXPLAIN 给的是估算：想看优化器改写后的语句用 SHOW WARNINGS，想看它为什么这样选、排序有没有落盘用 optimizer trace，想看实际执行情况用 8.0 的 EXPLAIN ANALYZE。**

|工具|看什么|例子|
|---|---|---|
|`EXPLAIN` 之后紧接 `SHOW WARNINGS`|优化器改写后的语句|left join 被改写成 join，见 4.6|
|optimizer trace|优化器每一步的选择和理由，比如排序用了几个临时文件、哪种排序模式|`SET optimizer_trace='enabled=on'` 后执行语句，查 `information_schema.OPTIMIZER_TRACE`，见 3.3|
|`EXPLAIN FORMAT=JSON`|带成本数据（如 `query_cost`）的计划|多表 join、子查询时比较几种写法|
|`SHOW STATUS LIKE 'Last_query_cost'`|上一条查询的估算成本|比较两种 join 顺序的成本，见 2.2|
|状态变量|实际读了多少行、建了多少磁盘临时表|执行前后各查一次 `Innodb_rows_read` 求差；看 `Created_tmp_disk_tables` 和 `Created_tmp_tables` 的增量|
|`EXPLAIN ANALYZE`|真正执行语句，按树形输出每一步的实际耗时、行数和循环次数|在测试环境对照 rows 估算和实际行数|
|`ANALYZE TABLE`|重新采样统计信息|rows 和实际差得很远时，见[《MySQL索引》](3%20MySQL索引)|

EXPLAIN 自身有局限：不显示触发器、存储过程、自定义函数的影响；rows 按“最多可能读多少行”给出，LIMIT 实际能少读多少要执行时才知道。

8.0.18 起有 EXPLAIN ANALYZE，按 TREE 格式输出 SELECT 的执行信息；8.0.21 起它也接受 FORMAT=TREE 说明符；8.0.32 新增 `explain_format` 变量，决定 EXPLAIN 的默认输出格式；8.4 新增 `explain_json_format_version`，并支持 `EXPLAIN FORMAT=JSON INTO @变量` 和 `EXPLAIN FOR SCHEMA`。

## 2 查询执行与优化器

**一条查询经过解析、优化、执行三步：优化器按估算的成本决定用哪个索引、按什么顺序关联，执行器再按计划逐行调用存储引擎的接口；成本会估错，有些写法优化器也改写不了，这时才需要改语句或加 hint。**

### 2.1 执行器怎么取数据

**执行器按计划反复调用引擎的“取满足条件的第一行”“取下一行”接口，WHERE 里剩下的条件、LIMIT 计数、排序和分组都在 Server 层做；慢查询日志里的扫描行数就是在这一层计的。**

以 `select * from t where city = '杭州' and age > 30 limit 10` 为例：

|阶段|做什么|在这条语句上|
|---|---|---|
|解析|词法、语法分析，检查表和列是否存在|列名写错时报 Unknown column，就是在这一步|
|优化|选索引、定 join 顺序，生成执行计划|在 city 索引和全表扫描之间选了 city 索引|
|执行|按计划调用引擎接口|① 调 InnoDB“取 city='杭州' 的第一行”：引擎在 city 索引上定位，回表取整行返回 ② 执行器判断 `age > 30`，满足就作为结果发给客户端 ③ 调“取下一行”，重复 ② ④ 凑够 10 行就停，不再向引擎要数据|

**扫描行数**（`Rows_examined`）的口径是：执行器每向引擎要一行，就加 1。由此有三个推论：

|推论|例子|
|---|---|
|引擎内部多读的行不算|覆盖索引扫描时，引擎在索引里读到又判断不满足的记录、ICP 在索引里过滤掉的记录，Server 层都看不到|
|同一行取两次就算两次|rowid 排序排完要回表再取一次，4000 行参与排序、返回 1000 行，扫描行数是 5000（见 3.2）|
|临时表上的读取也算|`order by rand()` 扫临时表的行也计入，10 万行的表扫描行数是 200003（见 3.5）|

排序用的 sort_buffer、join 用的 join_buffer、内部临时表都在 Server 层，各个引擎共用；ICP 只是把一部分过滤下推到了引擎。结果是边生成边发给客户端的，客户端没法中途叫服务器停下，所以只要前 N 行就写 LIMIT，不要全取回来再丢。

### 2.2 基于成本的优化器

**优化器选估算成本最低的计划，成本主要看扫描行数（含回表）、要不要临时表、要不要排序，数据来自存储引擎的统计信息；统计不准、不知道哪些页在内存里、不考虑并发，都会让它选错。**

成本最初以“随机读一个数据页”为单位，后来加入了“执行一次 WHERE 比较”这类 CPU 因子；成本模型不考虑缓存，假设每次读都是一次磁盘 IO。执行完一条语句后 `SHOW STATUS LIKE 'Last_query_cost'` 能看到它的估算成本，比如对同一条 join 用 straight_join 换一个顺序，再比较两次的成本，就能看出优化器为什么选前者。统计信息存在引擎层，优化器向引擎索取：表和索引的页数、**索引基数**（cardinality）、行和索引的长度、数据分布。

优化器会选错的原因：

|原因|说明|例子|
|---|---|---|
|统计信息不准|InnoDB 因为 MVCC 没有精确的总行数，索引基数靠采样估算|有长事务时删光再重插，二级索引上的估算行数会翻倍（见[《MySQL索引》](3%20MySQL索引)）|
|估算成本不等于实际成本|不知道哪些页已在内存里、读取是不是顺序的|整张表都在 Buffer Pool 里，仍按读磁盘算|
|成本最低不等于最快|它比较的是估算成本|为了省掉排序，选了扫描行数多得多的索引（例子见[《MySQL索引》](3%20MySQL索引)）|
|不考虑并发|不看同时在跑的其他查询|—|
|有些选择按规则不按成本|规则优先|有 `MATCH()` 且有全文索引时，一定用全文索引|
|不计算存储过程、自定义函数的成本|—|—|
|不能穷举所有计划|n 张表有 n! 种关联顺序，表数超过 `optimizer_search_depth` 时改用贪婪搜索，可能错过最优解|10 张表有 3628800 种顺序|

有的优化只看语句本身，做一次就一直有效（静态优化，比如化简 WHERE）；有的依赖具体参数值和数据，每次执行都要重新评估（动态优化），Extra 出现 `Range checked for each record` 时，关联中的每一行都会重新选一次索引。选错索引时的处理办法（`analyze table`、`force index`、改写语句、增删索引）见[《MySQL索引》](3%20MySQL索引)。

8.0 起优化器可以用直方图估算没有索引的列的数据分布：8.0.19 起可以对 InnoDB 数据高效采样来生成，8.0.31 起可以用 `ANALYZE TABLE ... UPDATE HISTOGRAM ... USING DATA` 直接给定，8.4 起建直方图时加 `AUTO UPDATE`，之后每次 ANALYZE TABLE 和自动重算统计信息时都会更新。

### 2.3 优化器会做的改写

**优化器会自动重排关联顺序、把外连接转成内连接、传播等值条件、把能提前算出的部分变成常量；这些不用手写，自以为比优化器聪明，往往反而挡了它的路。**

|优化|做什么|例子|
|---|---|---|
|重排关联顺序|估算各种关联顺序的成本，选最低的|`t join t_order` 不管谁写在前面，都会比较谁做驱动表，见 4.5|
|外连接转内连接|WHERE 条件让 left join 和 join 等价时改写|`t left join t_order o ... where o.amount > 1000`，见 4.6|
|等价变换|化简条件|`(5 = 5 and age > 5)` 化成 `age > 5`|
|常量化|主键或唯一键的等值查询在优化阶段先查出来|`t join t_order o on t.id = o.user_id where t.id = 25`：t 是 const，t_order 的 ref 是 const|
|MIN / MAX|直接取 B+ 树最左或最右的记录|`select min(id) from t`：Select tables optimized away|
|等值传播|一张表上的条件自动作用到关联的另一张表|写了 `t.id > 500`，`o.user_id > 500` 自动生效，不用写两遍|
|提前终止|满足 LIMIT 就停；发现条件不可能成立就不执行|`where id = -1`，主键上查不到这一行：Impossible WHERE noticed after reading const tables|
|IN 列表排序|IN 里的常量先排序，再二分查找，O(log n)；等价的 OR 是 O(n)|`where age in (20, 30, 40)` 比三个 OR 好，列表越长差得越多|
|索引合并|同时用几个单列索引，再合并结果|`where id = 25 or city = '杭州'`|

### 2.4 优化器的局限与改写

**优化器改写不了的写法要靠人改：相关子查询、按没有索引的条件取最值、在同一张表上边查边改；改写之后用 EXPLAIN 和实测确认，不要凭经验断定哪种写法快。**

|局限|现象|改写|
|---|---|---|
|IN 子查询被改成相关子查询|找下过大额订单的市民：`select * from t where id in (select user_id from t_order where amount > 1000)`，EXPLAIN 显示 DEPENDENT SUBQUERY，外层每读一行就执行一次子查询，外层表大时极慢|改成 join（一人多单会出多行，要去重），或改成 EXISTS，或先查出 user_id 列表再放进 IN|
|join 产生重复行|“下过单的市民”用 join，每个订单出一行，要 distinct 或 group by，通常还得建临时表|改成 `where exists (select 1 from t_order o where o.user_id = t.id)`：语义更直接，不产生重复|
|按没有索引的条件取最值|`select min(id) from t where age = 30`：age 没有索引，只能全表扫描，优化器想不到“按主键顺序扫，第一个满足的就是最小值”|`select id from t use index(primary) where age = 30 limit 1`；代价是语句不再直接表达“取最小”|
|在同一张表上边查边改|`update t_order set amount = 0 where user_id in (select user_id from t_order group by user_id having count(*) > 100)` 报 ERROR 1093|把子查询写成派生表再 join：`update t_order join (select user_id from t_order group by user_id having count(*) > 100) big using(user_id) set amount = 0`；派生表在打开要更新的表之前就已物化成临时表|
|不能并行|一条查询只用一个 CPU|大查询拆小，或交给离线系统|

相关子查询不一定慢。找没下过单的市民，`not exists` 和 `left join ... where o.id is null` 的执行计划几乎一样，后者 Extra 显示 Not exists：每个市民只要找到一个订单就停止扫描，判定“有单”。几种写法谁快，以实测为准。

8.0 支持 CTE（WITH 子句，非递归和递归两种）和窗口函数（如 `RANK()`、`LAG()`），分组排名、TopN 这类查询不必再靠用户变量或自连接。

### 2.5 hint 与优化器开关

**确认优化器选错，而改写语句、更新统计信息都不管用时，才用 hint 固定执行计划；hint 让语句绑定在具体的索引和版本上，升级后要重新检查。**

|hint / 开关|作用|例子|
|---|---|---|
|`STRAIGHT_JOIN`|按语句里的顺序关联，左边是驱动表；写在两个表名之间时只固定这两张|`select * from t straight_join t_order o on t.id = o.user_id`，第 4 章用它固定 t 做驱动表|
|`USE INDEX`|告诉优化器“可以从这些索引里选”，它仍可能选全表扫描|`select * from t use index(city) where city = '杭州'`|
|`FORCE INDEX`|同时告诉它全表扫描代价极高，指定的索引在候选列表里时直接选它，不再评估其他索引|`select * from t force index(city) where city = '杭州'`|
|`IGNORE INDEX`|不考虑某些索引|让优化器别再用被误选的索引|
|`FOR ORDER BY` / `FOR GROUP BY`|把上面三种限定在排序或分组上|`use index for order by (city_name)`|
|`SQL_BIG_RESULT` / `SQL_SMALL_RESULT`|告诉优化器 group by、distinct 的结果大还是小|见 5.3|
|`SQL_BUFFER_RESULT`|先把结果放进服务器端的临时表，尽早释放锁|客户端取结果很慢时|
|`optimizer_switch`|一组开关，控制 MRR、BKA、ICP、索引合并等优化|`set optimizer_switch='mrr=on,mrr_cost_based=off,batched_key_access=on'`，见 4.3|
|`optimizer_search_depth`|穷举关联顺序的深度，调低能让优化器少花时间|表很多、大量线程长时间停在 statistics 状态时|

`force index` 有几个代价：写法不优美；索引改了名，语句也得跟着改；迁到别的数据库可能不兼容；最主要的是不及时，通常线上出了问题才加，还要测试、发布。数据库的问题尽量在数据库内部解决，先试 `analyze table`、改写语句、增删索引。`FOR UPDATE`、`LOCK IN SHARE MODE` 不是优化提示，而是加锁读，见[《MySQL锁详解》](5%20MySQL锁详解)；`SQL_CALC_FOUND_ROWS` 见 6.5。

## 3 order by

**order by 不能按索引顺序读出数据时，MySQL 在 sort_buffer 里排序：单行不长就把要返回的字段全放进去排（全字段排序），单行太长就只放排序字段和主键、排完再回表（rowid 排序）；数据放不下就借磁盘临时文件归并，只要前几行就用优先队列。最好的办法是建联合索引，让数据按索引顺序读出来就已经有序。**

### 3.1 sort_buffer 与 Using filesort

**排序时每个线程用一块 sort_buffer，大小由 `sort_buffer_size` 决定：要排的数据放得下就在内存里快速排序，放不下就用磁盘临时文件做外部排序；EXPLAIN 的 Using filesort 只说明要排序，不说明在哪里排。**

查杭州市民里按姓名排序的前 1000 个：

```sql
select city, name, age from t where city = '杭州' order by name limit 1000;
```

t 上只有 city 索引。用它能很快找出 4000 个杭州市民，但这些记录在 city 索引里是按主键 id 排的，回表拿到的 name 没有顺序，所以 EXPLAIN 的 Extra 里有 Using filesort：

```
city 索引的叶子（同一城市内按主键 id 排列）
… | 杭州,id=3 | 杭州,id=8 | 杭州,id=15 | … | 杭州,id=99871 | 苏州,… 
        ↓ 回表拿到的 name 依次是：王五、安然、陈晨……，没有顺序
```

sort_buffer 在 Server 层，是 MySQL 给每个线程分配的排序内存，排完就释放。要排的数据量小于 `sort_buffer_size` 时在内存里快速排序；大于它时借磁盘临时文件，过程见 3.3。

### 3.2 全字段排序与 rowid 排序

**单行长度不超过 `max_length_for_sort_data` 时用全字段排序：要返回的字段全放进 sort_buffer，排完直接返回，原表只读一遍；超过时改用 rowid 排序：只放排序字段和主键，一次能排更多行，代价是排完要按主键再回表一次。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 500" width="900" height="500" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>全字段排序与 rowid 排序</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="499" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="450" y="32" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">select city, name, age from t where city = '杭州' order by name limit 1000</text>
<text x="450" y="54" font-size="11.5" fill="#6b7280" text-anchor="middle">t 上只有 city 索引，杭州市民 4000 行；三个字段的定义长度之和是 36</text>
<rect x="20" y="68" width="420" height="414" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="230" y="92" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">全字段排序</text>
<text x="230" y="111" font-size="11.5" fill="#6b7280" text-anchor="middle">max_length_for_sort_data ≥ 36 时</text>
<rect x="460" y="68" width="420" height="414" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="670" y="92" font-size="13.5" fill="#1f2937" text-anchor="middle" font-weight="bold">rowid 排序</text>
<text x="670" y="111" font-size="11.5" fill="#6b7280" text-anchor="middle">单行超过 max_length_for_sort_data 时（如设成 16）</text>
<rect x="40" y="124" width="380" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="230" y="149" font-size="12" fill="#374151" text-anchor="middle">① city 索引上定位“杭州”，逐条取主键 id</text>
<line x1="230" y1="164" x2="230" y2="182" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="40" y="184" width="380" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="230" y="209" font-size="12" fill="#374151" text-anchor="middle">② 回主键索引取整行，循环到 city 不是杭州（4000 行）</text>
<line x1="230" y1="224" x2="230" y2="242" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="40" y="244" width="380" height="50" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="230" y="265" font-size="12" fill="#92400e" text-anchor="middle" font-weight="bold">sort_buffer</text>
<text x="230" y="284" font-size="12" fill="#92400e" text-anchor="middle">每行放 name、city、age</text>
<line x1="230" y1="294" x2="230" y2="312" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="40" y="314" width="380" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="230" y="339" font-size="12" fill="#374151" text-anchor="middle">③ 按 name 排序（放不下就借临时文件归并）</text>
<line x1="230" y1="354" x2="230" y2="372" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="40" y="374" width="380" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="230" y="399" font-size="12" fill="#374151" text-anchor="middle">④ 取前 1000 行直接返回</text>
<text x="230" y="442" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="bold">扫描 4000 行 · 临时文件 12 个</text>
<text x="230" y="464" font-size="11.5" fill="#6b7280" text-anchor="middle">sort_mode：&lt;sort_key, packed_additional_fields&gt;</text>
<rect x="480" y="124" width="380" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="670" y="149" font-size="12" fill="#374151" text-anchor="middle">① city 索引上定位“杭州”，逐条取主键 id</text>
<line x1="670" y1="164" x2="670" y2="182" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="480" y="184" width="380" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="670" y="209" font-size="12" fill="#374151" text-anchor="middle">② 回主键索引取整行，循环到 city 不是杭州（4000 行）</text>
<line x1="670" y1="224" x2="670" y2="242" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="480" y="244" width="380" height="50" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="670" y="265" font-size="12" fill="#92400e" text-anchor="middle" font-weight="bold">sort_buffer</text>
<text x="670" y="284" font-size="12" fill="#92400e" text-anchor="middle">每行只放 name、id，同样的内存能放更多行</text>
<line x1="670" y1="294" x2="670" y2="312" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="480" y="314" width="380" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="670" y="339" font-size="12" fill="#374151" text-anchor="middle">③ 按 name 排序（放不下就借临时文件归并）</text>
<line x1="670" y1="354" x2="670" y2="372" stroke="#dc2626" stroke-width="1.5" marker-end="url(#e-red)"/>
<rect x="480" y="374" width="380" height="40" rx="6" fill="#fee2e2" stroke="#dc2626" stroke-width="1.2"/>
<text x="670" y="399" font-size="12" fill="#991b1b" text-anchor="middle">④ 取前 1000 个 id，再回主键索引取 city、name、age 返回</text>
<text x="670" y="442" font-size="12" fill="#1f2937" text-anchor="middle" font-weight="bold">扫描 5000 行（多 1000 次回表）· 临时文件 10 个</text>
<text x="670" y="464" font-size="11.5" fill="#6b7280" text-anchor="middle">sort_mode：&lt;sort_key, rowid&gt;</text>
</svg>


上一节的语句要返回 city、name、age，三个字段的定义长度加起来是 16 + 16 + 4 = 36。`max_length_for_sort_data` 大于 36 时走全字段排序；把它设成 16，单行就“太长”了，改走 rowid 排序。两种算法逐步对比：

|步骤|全字段排序|rowid 排序|
|---|---|---|
|放进 sort_buffer 的字段|name、city、age|name、id|
|1 定位|在 city 索引上找到第一个“杭州”的主键 id|同左|
|2 取数|回主键索引取整行，把 name、city、age 放进 sort_buffer|回主键索引取整行，只把 name 和 id 放进 sort_buffer|
|3 循环|取 city 索引的下一条，重复 1–2，直到 city 不是杭州，共 4000 行|同左|
|4 排序|按 name 排序|按 name 排序|
|5 返回|取前 1000 行直接返回|取前 1000 个 id，再回主键索引取出 city、name、age 返回|
|扫描行数|4000|5000：多了 1000 次回表|
|optimizer trace 的 sort_mode|`<sort_key, packed_additional_fields>`|`<sort_key, rowid>`|
|本例用的临时文件数|12|10：单行变小，同样的内存能放更多行|

rowid 排序最后回表取到的行直接发给客户端，结果集只是个逻辑概念，服务端不会额外存一份。`packed_additional_fields` 表示字符串按实际长度紧凑存放，`varchar(16)` 里只存了两个字，就只占两个字的空间。

**InnoDB 表为什么优先全字段排序？** rowid 排序多出来的回表会造成磁盘读，而全字段排序把要返回的数据全带在 sort_buffer 里，排完就能返回。设计思想是：内存够就多用内存，尽量少访问磁盘。只有担心单行太大、sort_buffer 里放不下几行、排序效率太低时，才换 rowid 排序。对内存临时表排序时情况反过来，见 3.5。

全字段排序也叫单次传输排序（single-pass sort），rowid 排序也叫两次传输排序（two-pass sort），说的是原表要读一遍还是两遍。

### 3.3 外部排序与优先队列

**要排的数据超过 sort_buffer 时，先分成几份各自排好写进临时文件，再归并成一个有序结果；只要前几行（LIMIT 很小）时，改用优先队列维护一个小堆，不必把全部数据排好。**

**外部排序**（external sort）一般用**归并排序**（merge sort）。上面全字段排序的例子用了 12 个临时文件：MySQL 把 4000 行分成 12 份，每份在内存里排好后写进一个临时文件，再把 12 个有序文件合并成一个有序的结果。`sort_buffer_size` 越小，分的份数越多；临时文件数是 0，说明整个排序在内存里完成。

**优先队列排序**（priority queue）用在只要前 N 行、而 N 行能放进 sort_buffer 的时候。把 `limit 1000` 改成 `limit 3`：

|步骤|做什么|
|---|---|
|1|先取 3 行，按 name 建一个最大堆，堆顶是这 3 行里 name 最大的|
|2|每读一行新的，和堆顶比较：比堆顶小就替换堆顶并调整堆，否则丢弃|
|3|4000 行读完，堆里就是 name 最小的 3 行，排好返回|

归并排序会把 4000 行全部排好，而这里只需要 3 行，优先队列省掉了这部分计算，也不用临时文件。`limit 1000` 时要维护 1000 行的堆，超过了本例的 sort_buffer，只能用归并排序。

用 optimizer trace 能确认排序到底怎么做的：

```sql
SET optimizer_trace = 'enabled=on';   -- 只对本线程有效
select VARIABLE_VALUE into @a from performance_schema.session_status
  where variable_name = 'Innodb_rows_read';
select city, name, age from t where city = '杭州' order by name limit 1000;
SELECT * FROM information_schema.OPTIMIZER_TRACE\G
select VARIABLE_VALUE into @b from performance_schema.session_status
  where variable_name = 'Innodb_rows_read';
select @b - @a;   -- 引擎实际读的行数，本例约 4000
```

|trace 字段|含义|本例|
|---|---|---|
|`number_of_tmp_files`|用了几个临时文件，0 表示在内存里排完|全字段排序 12，rowid 排序 10|
|`examined_rows`|参与排序的行数|4000|
|`sort_mode`|排序模式|`<sort_key, packed_additional_fields>` 或 `<sort_key, rowid>`|
|`filesort_priority_queue_optimization` 里的 `chosen`|是否用了优先队列|`limit 3` 时为 true，`limit 1000` 时为 false|

两种排序算法对排序值相同的行给出的先后顺序可能不同，而 LIMIT 的大小又会影响选哪种算法，这会让分页出现重复数据，见 6.4。

### 3.4 用联合索引免排序

**索引的顺序正好满足 order by 时，MySQL 按索引顺序读出来就是有序的，不用排序，读够 LIMIT 就停；再把要返回的列都放进索引，连回表也省了。**

给 t 加一个 `(city, name)` 联合索引：

```sql
alter table t add index city_name(city, name);
```

```
(city, name) 索引的叶子：同一城市内按 name 排列，最后带上主键 id
… | 杭州,安然,id=812 | 杭州,白露,id=37 | 杭州,陈晨,id=2051 | … | 苏州,… 
      ↑ 定位到第一个“杭州”，往后读 1000 条就停
```

执行过程变成：在 `(city, name)` 上找到第一个 city='杭州' 的记录 → 回表取 city、name、age，直接作为结果返回 → 取索引的下一条，重复 → 满 1000 行或 city 不再是杭州时结束。EXPLAIN 里不再有 Using filesort，而且只扫描 1000 行，不用把 4000 个杭州市民全读一遍。

再进一步建 `(city, name, age)`，三个字段都在索引上，连回表都不需要，Extra 变成 Using index。但不必为每条查询都建覆盖索引，索引越多写入越慢，要权衡。

能不能免排序，看 order by 和索引顺序是否一致。以 `(city, name, age)` 为例：

|语句|能否免排序|原因|
|---|---|---|
|`where city='杭州' order by name`|能|前导列等值，后面按索引顺序读|
|`where city='杭州' order by name, age`|能|和索引列顺序完全一致|
|`where city='杭州' and name='张三' order by age`|能|前两列都是等值|
|`where city='杭州' order by name desc`|能|反向扫描索引|
|`where city > '杭州' order by city, name`|能|order by 从第一列开始|
|`where city='杭州' order by age`|不能|跳过了 name|
|`where city > '杭州' order by name`|不能|第一列是范围，name 只在每个城市内部有序|
|`where city in ('杭州','苏州') order by name`|不能|对排序来说，多个等值也是范围|
|`where city='杭州' order by name, addr`|不能|addr 不在索引里|
|`where city='杭州' order by name asc, age desc`|5.7 不能|两列的排序方向不同|
|join 里按被驱动表的列排序|不能|order by 只能用第一张表（驱动表）的列，否则 Extra 是 Using temporary; Using filesort|

索引排序最有用的场景是同时带 ORDER BY 和 LIMIT 的查询。不覆盖查询时，按索引顺序读每一条都要回表，数据量大时可能比全表扫描再排序还慢，所以索引最好设计成既能查找又能排序。

**`city in ('杭州','苏州') order by name limit 100` 怎么免排序？** 两个城市合在一起 name 就不有序了，数据库里免不了排序。可以拆成两条单城市的语句，每条都能按 `(city, name)` 顺序读、不用排序：

```sql
select * from t where city = '杭州' order by name limit 100;
select * from t where city = '苏州' order by name limit 100;
```

应用拿到两个有序数组后归并，取前 100 个。翻到 `limit 10000, 100` 时，两条都改成 `limit 10100`，逐行读出来归并，取第 10001～10100 个；这样返回给应用的数据量变大，单行很大时可以只查 id 和 name 来归并，确定这 100 个 id 后再回库取整行。更根本的办法是从产品上去掉这种深分页。

8.0 起索引定义里的 DESC 不再被忽略，键值按降序存储，多列索引可以一部分列升序、一部分列降序，建成 `(city, name, age desc)` 就能满足 `order by name asc, age desc` 这类混合方向的排序。

### 3.5 order by rand() 与随机取数

**order by rand() 要建内存临时表、给每一行生成随机数再排序，扫描行数是表行数的两倍多；随机取数应先在应用里算出随机位置，再用 LIMIT 或主键去取。**

首页随机展示 3 个市民：

```sql
select name from t order by rand() limit 3;
```

EXPLAIN 的 Extra 是 Using temporary; Using filesort：要用临时表，并在临时表上排序。逐步推演 10 万行的 t：

|步骤|做什么|累计扫描行数|
|---|---|---|
|1|建一张 Memory 引擎、没有索引的内存临时表，两列：R（double）存随机数，W（varchar(16)）存 name|0|
|2|按主键顺序取出 t 的每一行，调用 `rand()` 生成 0～1 的随机数，把 (R, name) 写进临时表|10 万|
|3|初始化 sort_buffer，放 R 和一个位置信息|10 万|
|4|全表扫描临时表，把每行的 R 和位置信息放进 sort_buffer|20 万|
|5|在 sort_buffer 里按 R 排序；只要 3 行，用优先队列只留 R 最小的 3 个，不涉及表操作|20 万|
|6|按这 3 个位置信息回临时表取出 name 返回|200003|

慢查询日志里这条语句的 `Rows_examined` 就是 200003。先按原理算出扫描行数，再用慢查询日志验证，是确认执行过程的好办法。

**这里为什么选 rowid 排序？** 3.2 说 InnoDB 表优先全字段排序，是为了避免回表读磁盘；内存临时表的“回表”只是按位置直接访问内存，没有这层顾虑，于是优先让参与排序的行越小越好。rowid 是每个引擎用来唯一标识一行的信息：有主键的 InnoDB 表就是主键；没有主键时 InnoDB 自动生成 6 字节的 rowid；Memory 引擎可以看成一个数组，rowid 就是数组下标。临时表超过 `tmp_table_size`（默认 16M）时会转成磁盘临时表（5.7 默认用 InnoDB 引擎），过程相同，相当于对一张没有显式索引的 InnoDB 表排序。

随机取数的几种写法：

|写法|做法|扫描行数|问题|
|---|---|---|---|
|按 id 范围随机|取 `max(id)` 为 M、`min(id)` 为 N，算 `X = floor((M-N+1)*rand() + N)`，再 `select * from t where id >= X limit 1`|约 3 行（取最大最小值不用扫索引）|id 有空洞时概率不均：id 为 1、2、4、5 时，取到 4 的概率是其他行的两倍|
|按行数随机偏移|`select count(*)` 得到行数 C，算 `Y = floor(C * rand())`，再 `select * from t limit Y, 1`|C + Y + 1|严格随机；比上一种贵，但远小于 `order by rand()`：按主键顺序直接读，不建临时表、不生成随机数、不排序|
|取 3 个|算出三个 Y，执行三次 `limit Y, 1`|C + (Y1+1) + (Y2+1) + (Y3+1)|可以更省：取三个 Y 里的最小值 N、最大值 M，执行一次 `select id from t limit N, M-N+1`，在应用里挑出三行的 id，再按 id 查，总共约 C + M + 1 行|

LIMIT 后面不能直接跟变量，用 `prepare` 加 `execute`，或者在应用里拼好 SQL。数据不常变时，也可以把表整理成 id 连续，或者加一个保证连续的列，就能直接用第一种写法。总之不要在线上用 `order by rand()`，随机逻辑放在应用里。

## 4 join

**join 按嵌套循环执行：驱动表每取一行（或一批），就到被驱动表里找匹配的行。被驱动表的关联字段有索引时走 Index Nested-Loop Join，扫描行数少，可以放心用；没有索引时 5.7 走 Block Nested-Loop Join，比较次数是两表行数之积，8.0 改用 hash join。无论哪种，都让过滤后数据量小的表做驱动表。**

本章的基础语句：查杭州市民的全部订单。

```sql
select * from t straight_join t_order o on t.id = o.user_id where t.city = '杭州';
```

straight_join 让左边的 t 固定做**驱动表**（driving table），右边的 t_order 做**被驱动表**（driven table），方便观察各种算法；去掉它、让优化器自己选的情况见 4.5。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 486" width="900" height="486" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>join 的三种算法</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="485" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="450" y="32" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">select * from t straight_join t_order o on t.id = o.user_id where t.city = '杭州'</text>
<text x="450" y="54" font-size="11.5" fill="#6b7280" text-anchor="middle">驱动表 t 过滤后 4000 行；被驱动表 t_order 100 万行，平均每个市民 10 个订单</text>
<rect x="20" y="68" width="280" height="342" rx="8" fill="#ecfdf5" stroke="#059669" stroke-width="1.2"/>
<text x="160" y="92" font-size="13.5" fill="#065f46" text-anchor="middle" font-weight="bold">Index Nested-Loop</text>
<text x="160" y="111" font-size="11.5" fill="#047857" text-anchor="middle">user_id 有索引</text>
<rect x="310" y="68" width="280" height="342" rx="8" fill="#fef2f2" stroke="#dc2626" stroke-width="1.2"/>
<text x="450" y="92" font-size="13.5" fill="#991b1b" text-anchor="middle" font-weight="bold">Block Nested-Loop（5.7）</text>
<text x="450" y="111" font-size="11.5" fill="#b91c1c" text-anchor="middle">user_id 没有索引</text>
<rect x="600" y="68" width="280" height="342" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="740" y="92" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">hash join（8.0.18 起）</text>
<text x="740" y="111" font-size="11.5" fill="#1d4ed8" text-anchor="middle">user_id 没有索引</text>
<rect x="36" y="124" width="248" height="44" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="160" y="151" font-size="12" fill="#374151" text-anchor="middle">t：city 索引取出 4000 个杭州市民</text>
<line x1="120" y1="168" x2="120" y2="204" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="130" y="191" font-size="11.5" fill="#047857" text-anchor="start">每取一行，带上 t.id</text>
<rect x="36" y="206" width="248" height="50" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="160" y="227" font-size="12" fill="#374151" text-anchor="middle">t_order 的 user_id 索引上定位</text>
<text x="160" y="246" font-size="12" fill="#374151" text-anchor="middle">逐个回表取订单（约 10 个）</text>
<line x1="120" y1="256" x2="120" y2="282" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="36" y="284" width="248" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="160" y="309" font-size="12" fill="#374151" text-anchor="middle">拼成结果返回，再取下一个市民</text>
<text x="160" y="350" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">扫描约 4000 + 4 万行</text>
<text x="160" y="372" font-size="11.5" fill="#047857" text-anchor="middle">4000 次索引查找</text>
<text x="160" y="391" font-size="11.5" fill="#047857" text-anchor="middle">不用 join_buffer</text>
<rect x="326" y="124" width="248" height="44" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="151" font-size="12" fill="#374151" text-anchor="middle">t：city 索引取出 4000 个杭州市民</text>
<line x1="400" y1="168" x2="400" y2="194" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="410" y="186" font-size="11.5" fill="#6b7280" text-anchor="start">一次读入</text>
<rect x="326" y="196" width="248" height="44" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="450" y="223" font-size="12" fill="#92400e" text-anchor="middle">join_buffer（无序数组）：4000 行</text>
<line x1="400" y1="282" x2="400" y2="244" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<text x="410" y="267" font-size="11.5" fill="#b45309" text-anchor="start">每行和 4000 行逐一比较</text>
<rect x="326" y="284" width="248" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="309" font-size="12" fill="#374151" text-anchor="middle">全表扫描 t_order 100 万行</text>
<text x="450" y="350" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="bold">比较 4000 × 100 万 = 40 亿次</text>
<text x="450" y="372" font-size="11.5" fill="#b91c1c" text-anchor="middle">扫描 4000 + 100 万行</text>
<text x="450" y="391" font-size="11.5" fill="#b91c1c" text-anchor="middle">放不下就分段，t_order 要多扫几遍</text>
<rect x="616" y="124" width="248" height="44" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="740" y="151" font-size="12" fill="#374151" text-anchor="middle">t：city 索引取出 4000 个杭州市民</text>
<line x1="690" y1="168" x2="690" y2="194" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="700" y="186" font-size="11.5" fill="#6b7280" text-anchor="start">构建（build）</text>
<rect x="616" y="196" width="248" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="740" y="223" font-size="12" fill="#1e3a8a" text-anchor="middle">哈希表（按 t.id）：4000 行</text>
<line x1="690" y1="282" x2="690" y2="244" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="700" y="267" font-size="11.5" fill="#1d4ed8" text-anchor="start">探测（probe）：每行查一次</text>
<rect x="616" y="284" width="248" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="740" y="309" font-size="12" fill="#374151" text-anchor="middle">全表扫描 t_order 100 万行</text>
<text x="740" y="350" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">哈希查找 100 万次</text>
<text x="740" y="372" font-size="11.5" fill="#1d4ed8" text-anchor="middle">扫描 4000 + 100 万行</text>
<text x="740" y="391" font-size="11.5" fill="#1d4ed8" text-anchor="middle">哈希表放在 join_buffer 里</text>
<rect x="20" y="422" width="860" height="50" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450" y="443" font-size="12" fill="#374151" text-anchor="middle">有索引 → Index Nested-Loop，可再打开 BKA 按主键顺序回表；没有索引 → 5.7 走 BNL，8.0.20 起改走 hash join</text>
<text x="450" y="462" font-size="11.5" fill="#6b7280" text-anchor="middle">无论哪种，都让过滤后数据量小的表做驱动表</text>
</svg>


### 4.1 Index Nested-Loop Join

**被驱动表的关联字段有索引时，驱动表每取一行，就拿关联值到被驱动表的索引上查一次，扫描行数约等于驱动表行数加上匹配的行数。**

**Index Nested-Loop Join**（NLJ）在 `t_order.user_id` 有索引时的过程：

|步骤|做什么|累计扫描行数|
|---|---|---|
|1|从 t 的 city 索引取一个杭州市民，回表得到整行 R|1|
|2|用 R.id 到 t_order 的 user_id 索引上定位，逐个回表取出他的订单|11（平均 10 个订单）|
|3|每个订单和 R 拼成一行结果返回|11|
|4|取下一个杭州市民，重复 1–3，直到 4000 人取完|4000 + 40000 = 44000|

EXPLAIN 里 t_order 那一行是 type=ref、key=user_id、ref=`库名.t.id`，Extra 里没有 join buffer。

**为什么要小表驱动？** 设驱动表 N 行、被驱动表 M 行。被驱动表每查一次，要先搜 user_id 索引、再回主键索引，近似为 2×log₂M；总代价约 N + N×2×log₂M。N 扩大 1000 倍，代价跟着扩大约 1000 倍；M 扩大 1000 倍，log₂M 只多出 log₂1000 ≈ 10，代价增加有限。所以 N 越小越好，让小表做驱动表。

**能不能拆成单表查询？** 先 `select * from t where city = '杭州'`，再循环 4000 次 `select * from t_order where user_id = ?`，扫描行数一样，却要执行 4001 条语句、多 4000 次网络往返，还得在应用里自己拼结果。能用上被驱动表索引的 join，比拆开更好。

### 4.2 Block Nested-Loop Join

**被驱动表没有可用索引时，5.7 先把驱动表要用的数据读进 join_buffer，再扫被驱动表，每一行都和 join_buffer 里的数据逐一比较；扫描行数取决于 join_buffer 能不能一次放下驱动表，比较次数是两表行数之积。**

假设 `t_order.user_id` 上没有索引。如果照搬上一节的做法，每个杭州市民都要全表扫一遍 t_order，共 4000 × 100 万 = 40 亿行，这叫 Simple Nested-Loop Join，MySQL 不用它。MySQL 用的是 **Block Nested-Loop Join**（BNL）：

|步骤|做什么|扫描行数|比较次数|
|---|---|---|---|
|1|把 4000 个杭州市民读进线程内存 join_buffer，只放查询要用的字段，`select *` 就放整行|4000|—|
|2|扫描 t_order，每一行都和 join_buffer 里的 4000 行比较 `t.id = o.user_id`，满足的拼成结果返回|4000 + 100 万|4000 × 100 万 = 40 亿|

join_buffer 是无序数组，所以被驱动表的每一行都要和里面的每一行比一次。这 40 亿次是内存操作，比 Simple Nested-Loop Join 的 40 亿行扫描快得多，但仍然很重。

**join_buffer 放不下怎么办？** 大小由 `join_buffer_size` 决定，默认 256KB。假设它只放得下 1000 个市民，就分段：放满 1000 行 → 扫一遍 t_order 比较 → 清空 → 放下一批 1000 行 → 再扫一遍……共 4 段，t_order 被扫 4 遍，扫描行数变成 4000 + 4 × 100 万 = 404 万，比较次数仍是 40 亿。“Block”指的就是这样分块 join。

一般地，驱动表 N 行分成 K 段（K = λ·N，λ 在 0 到 1 之间），被驱动表 M 行：扫描行数 N + λ·N·M，比较次数 N·M。比较次数和谁做驱动表无关，扫描行数则是 N 越小越好，所以仍应让小表驱动；λ 由 `join_buffer_size` 决定，调大它能减少分段，这就是“join 慢就调大 join_buffer_size”的道理。

**BNL 和 Simple Nested-Loop Join 的比较次数一样，为什么快？** 一是被驱动表只扫一遍（放不下时扫几遍），数据不在内存里时，Simple 的做法每次都要等磁盘；二是反复访问同一批页，会把它们一次次提到 Buffer Pool 的 LRU 头部，挤掉业务的热数据；三是即使数据都在内存，遍历数组也比沿 B+ 树取“下一条记录”便宜。

BNL 的代价不只是慢：

|影响|原因|持续多久|
|---|---|---|
|磁盘 IO|被驱动表可能被扫好几遍|语句结束就消失|
|CPU|N×M 次比较，本例 40 亿次|语句结束就消失|
|Buffer Pool 命中率|冷的被驱动表被多次扫描、语句又超过 1 秒时，冷页会被移进 young 区，把热数据挤掉；被驱动表很大时，业务正常访问的页来不及进入 young 区就被淘汰（LRU 的分区机制见[《MySQL体系结构》](1%20MySQL体系结构)）|语句结束后还要靠后续查询慢慢恢复|
|长事务|语句执行时间长|执行期间一直存在|

所以执行前先用 EXPLAIN 看 Extra：出现 Using join buffer (Block Nested Loop) 就要优化，最常见的做法是给被驱动表的关联字段加索引，回到 NLJ（还可以配合 4.3 的 BKA）；为一条低频语句建索引不划算时，可以用临时表（见 5.1）或 hash join（见 4.4）。驱动表有过滤条件时，先过滤再放进 join_buffer。

### 4.3 MRR 与 BKA

**NLJ 每次只拿一个关联值去被驱动表查，回表是一次次的随机读；BKA 先把驱动表的一批关联值攒进 join_buffer，再借 MRR 把要回表的主键排好序，按顺序去读，把随机读变成接近顺序的读。**

**Multi-Range Read**（MRR）是单表上的优化：在二级索引上拿到一批记录后，先把它们的主键放进 `read_rnd_buffer`（大小由 `read_rnd_buffer_size` 控制，默认 256KB）、排好序，再按主键顺序回表。原理、适用条件和开关见[《MySQL索引》](3%20MySQL索引)。

NLJ 用不上 MRR，因为它每次只给被驱动表传一个值。**Batched Key Access**（BKA）就是为此做的改进，Index Nested-Loop 的语句在 `user_id` 有索引时变成：

|步骤|做什么|
|---|---|
|1|从 t 取一批杭州市民，把查询要用的字段放进 join_buffer（NLJ 原本不用 join_buffer，正好拿来用）|
|2|把这批 t.id 一起交给 t_order，在 user_id 索引上找出对应订单的主键|
|3|MRR：同一批市民的订单是在不同时间下的，主键很分散，先排序，再按主键顺序回表取整行|
|4|和 join_buffer 里的市民拼成结果；join_buffer 放不下就分批重复 1–3|

BKA 依赖 MRR，默认没打开，要这样启用：

```sql
set optimizer_switch='mrr=on,mrr_cost_based=off,batched_key_access=on';
```

前两项是让 MRR 稳定生效，第三项打开 BKA。用上时 Extra 显示 Using join buffer (Batched Key Access)。多表 join 用 BKA 时，每多一个 join 就多一块 join_buffer。主键本身是随机值（如 UUID）时，排序后的回表也谈不上顺序读，MRR 和 BKA 的意义不大。

### 4.4 hash join

**8.0.18 引入 hash join：先用一张表建哈希表，再扫另一张表、每行查一次哈希表，比较次数从两表行数之积降到扫描那张表的行数；8.0.20 起服务器不再使用 BNL，原来走 BNL 的 join 都改用 hash join。**

仍然假设 `t_order.user_id` 没有索引：

|阶段|做什么|代价|
|---|---|---|
|构建（build）|读出 4000 个杭州市民，按 t.id 建哈希表，放在 join_buffer 里|4000 行|
|探测（probe）|扫一遍 t_order，每行用 user_id 查哈希表，命中就输出|100 万行、100 万次哈希查找|

BNL 要比较 40 亿次，hash join 只查 100 万次哈希表。hash join 在 8.0.18 引入时用于等值连接，也可用于没有连接条件的笛卡尔积；能用的内存受 `join_buffer_size` 限制；用 `EXPLAIN FORMAT=TREE` 或 `EXPLAIN ANALYZE` 能看到它，传统格式的 Extra 显示 Using join buffer (hash join)。8.0.20 起不再使用 BNL，同时用迭代器执行器替换了旧执行器；8.0.23 重新实现了 hash join 的哈希表，通常更快、更省内存。

hash join 替代的是 BNL，不是 NLJ：被驱动表的关联字段有可用索引时，照样走 Index Nested-Loop。“被驱动表关联字段加索引、小表驱动”的原则在 8.0 不变。

5.7 没有 hash join，可以在应用里模拟：两边各自按条件把数据取回来，一边放进哈希结构（比如以 id 为键的 Map），另一边逐行去查。前提是两边过滤后的数据都不大。

### 4.5 驱动表怎么选

**“小表驱动大表”里的小表，指按各自条件过滤后、参与 join 的字段总数据量小的那张表；优化器多数时候选得对，选错时用 straight_join 固定顺序，并且只在被驱动表的关联字段上建索引。**

去掉 straight_join，`user_id` 有索引，优化器在两种顺序之间比较：

|驱动表|执行过程|扫描行数|
|---|---|---|
|t|city 索引取出 4000 个杭州市民，每人到 user_id 索引上查订单|约 4000 + 4 万|
|t_order|全表扫描 100 万个订单，每个订单到 t 的主键上查市民（eq_ref），再判断是不是杭州|约 100 万 + 100 万|

t 过滤后只剩 4000 行，是“小表”。如果再加一个条件 `o.create_time` 落在某一个小时内、只有 2000 个订单，并且 create_time 上有索引，t_order 按索引取出 2000 个订单、再到 t 的主键上查 2000 次就够了，这时 t_order 才是小表。小不小，看的是过滤之后。

数据量还要算上字段：两边过滤后行数相同时，放进 join_buffer 的字段少的一方更小。比如 `select t.name, o.* ...` 走 BNL 时，t 只需要放 id 和 name，t_order 要放整行，t 就是小表。

`user_id` 没有索引、又不写 straight_join 时，优化器多半让 t_order 驱动、到 t 的主键上查，避开 BNL；4.2 要用 straight_join 固定顺序，才能看到 BNL。8.0 上有了 hash join，它还会把“t 建哈希表、t_order 扫一遍”这种顺序算进去比较。

**索引建在哪？** 只有被驱动表的关联字段需要索引，本例是 `t_order.user_id`；驱动表关联字段上的索引对这次 join 没有帮助。三张表时道理一样：先选过滤后数据量最小的表做第一个驱动表，并在它的过滤字段上建索引；后面每张表在关联字段上建索引，可以和它自己的过滤字段组成联合索引。执行时是驱动表每取一行（或一批），就依次到第二、第三张表去找，每 join 一次就筛选一次，不是先算出前两张表的完整结果再和第三张 join。

**join 还是拆到应用里？**

|做法|适合|代价|
|---|---|---|
|在数据库里 join|被驱动表关联字段有索引（NLJ、BKA），返回的数据量可控|跨库、跨分片时做不了|
|拆成单表查询，在应用里拼|单表结果能缓存；将来要分库分表；能用 `IN` 按主键批量取，比如 `where id in (123, 456, 567)`|多次网络往返；写成循环里逐条查，就是 N+1 问题|

用 EXPLAIN 检查多表 join，凡是没走 Index Nested-Loop 或 BKA 的，都要看一下能不能优化。

### 4.6 left join 的语义陷阱

**left join 的左表不一定是驱动表：把被驱动表字段的等值或不等值判断写进 WHERE，补 NULL 的行会被全部过滤，语义就等同普通 join，优化器随即改写成 join、自由选择驱动表；要保留 left join 的语义，右表的条件必须写在 ON 里。**

查杭州市民和他们的大额订单，两种写法：

```sql
-- Q1：条件写在 ON 里
select t.name, o.id, o.amount
from t left join t_order o on t.id = o.user_id and o.amount > 1000
where t.city = '杭州';

-- Q2：条件写在 WHERE 里
select t.name, o.id, o.amount
from t left join t_order o on t.id = o.user_id
where t.city = '杭州' and o.amount > 1000;
```

|写法|返回什么|怎么执行|
|---|---|---|
|Q1|4000 个杭州市民都在；有几笔大额订单就出几行，一笔都没有的出一行，o 的字段是 NULL|t 驱动，到 user_id 索引上找订单再判断金额；user_id 没有索引时走 BNL：扫完被驱动表后，把 join_buffer 里一次都没匹配上的市民补上 NULL 输出|
|Q2|只剩有大额订单的市民|NULL 和任何值做等值或不等值比较，结果都是 NULL（`select NULL = NULL` 也是 NULL），`o.amount > 1000` 把补 NULL 的行全滤掉了，语义等同 join；优化器把它改写成 join，驱动表也不一定是 t|

对 Q2 执行 EXPLAIN 后紧接 `SHOW WARNINGS`，能看到改写后的语句里已经是 join。由此得出三条写法规则：

- 需要 left join 的语义，右表的条件全部写在 ON 里。
- 本来就要在 WHERE 里判断右表字段的，直接写成 join，意思更清楚。
- 普通 join 的条件写在 ON 还是 WHERE 没有区别，两种写法会被改写成同一条语句，执行计划一样。

`where o.id is null` 是个例外：它判断的恰恰是补出来的 NULL，不会被改写成 join，是“找没下过单的市民”的标准写法（见 2.4）。

## 5 临时表与 group by

**临时表有两种：用户用 create temporary table 建的，只对本会话可见，用来放 join 优化、跨库汇总的中间结果；MySQL 执行 union、group by 时自己建的内部临时表，用来去重和累计。group by 的优化方向是让输入有序（加索引）或干脆直接排序，绕开临时表。**

### 5.1 用户临时表

**用户临时表只对创建它的会话可见、会话结束自动删除，不同会话可以建同名的临时表，所以适合存放中间结果。**

临时表（temporary table）不是内存表，两者常被混淆：

|对比|临时表|内存表|
|---|---|---|
|怎么建|`create temporary table`，引擎可以是 InnoDB、MyISAM，也可以是 Memory|`engine=memory` 的普通表|
|谁能看到|只有创建它的会话|所有会话|
|数据放在哪|看引擎，InnoDB 临时表写磁盘|只在内存里|
|什么时候没了|会话结束时自动删除|重启后数据清空，表结构还在|

临时表可以和普通表同名，同名时本会话的 `show create` 和增删改查都访问临时表；`show tables` 不显示临时表。

**为什么能重名？**

|层面|普通表|临时表|
|---|---|---|
|内存里的表定义键 table_def_key|库名 + 表名，所以同一个库里不能有两张同名表|库名 + 表名 + server_id + thread_id|
|磁盘文件（5.7）|数据目录下的“表名.frm”和“表名.ibd”|表结构在临时目录（`select @@tmpdir` 查看）下，文件名前缀是 `#sql{进程id}_{线程id}_序列号`；数据放在专门的临时表空间|

每个线程还维护一个自己的临时表链表：操作表时先查链表，有同名临时表就操作它，没有才去找普通表；会话结束时，对链表里每张临时表执行 `DROP TEMPORARY TABLE`。

**用途一：join 优化。** 被驱动表很大、关联字段没有索引、过滤后只有很少的行参与 join，而这条语句又是低频的，为它建索引不划算。一个例子：1000 行的 `small` 表和 100 万行的 `big` 表按没有索引的字段 b 关联，big 按条件过滤后只剩 2000 行。走 BNL 要做 1000 × 100 万 = 10 亿次比较，实测要 1 分多钟；改成三步：

```sql
create temporary table temp_t(id int primary key, a int, b int, index(b)) engine=innodb;
insert into temp_t select * from big where b >= 1 and b <= 2000;
select * from small join temp_t on (small.b = temp_t.b);
```

insert 时扫一遍 big 的 100 万行；join 时 small 的 1000 行各到 temp_t 的索引上查一次，三条语句加起来不到 1 秒。思路就是让 join 用上被驱动表的索引。临时表用 Memory 引擎还会更快，见 5.4；8.0 上 hash join 能直接处理这种情况。

**用途二：分库分表后的跨库查询。** 比如大表按字段 f 拆成 1024 张分表、分布在 32 个实例上，带 f 的查询能路由到单张分表；`where k >= M order by t_modified desc limit 100` 这种不带分表键的查询，可以让每个分库各取 `limit 100`，插入汇总库的一张临时表，再在临时表上 `order by t_modified desc limit 100`。实践中汇总用的临时表常直接建在某一个分库上。

用临时表要注意：

- 连接池里的长连接不会断开，临时表也就不会自动删除，连接被别的请求复用时可能看到上一个请求留下的临时表，用完要主动 drop。
- binlog 是 row 格式时，临时表相关的语句不写 binlog；statement、mixed 格式下要写，线程退出时还要补写一条 `DROP TEMPORARY TABLE` 传给备库。少了这些麻烦也是选 row 格式的一个理由，binlog 格式见[《MySQL日志》](2%20MySQL日志)。
- 有读写分离时，事务里建了临时表，后续请求都要路由到主库，备库上没有这个会话的临时表。

8.0 引入事务型数据字典，`.frm` 文件被淘汰，表结构不再单独存成文件。

### 5.2 内部临时表与 union

**语句不能边读边出结果、又需要二维表的特性（靠唯一键去重、用另一列存累计值）时，MySQL 会自己建内部临时表，典型是 union 和 group by。**

Server 层有三种存中间数据的结构，各有分工：

|结构|形态|用在哪|
|---|---|---|
|join_buffer|无序数组|BNL、BKA、hash join 暂存驱动表的数据，见第 4 章|
|sort_buffer|有序数组|order by 排序，见第 3 章|
|内部临时表|二维表，可以有主键或唯一键|union 去重、group by 累计、distinct|

**union 怎么执行？** 查杭州和苏州市民的名字，去掉重名：

```sql
(select name from t where city = '杭州') union (select name from t where city = '苏州');
```

|步骤|做什么|
|---|---|
|1|建一张内存临时表，name 上有唯一约束|
|2|执行第一个子查询，把杭州市民的名字逐个插进临时表，重名的插入失败，等于去重|
|3|执行第二个子查询，插入苏州市民的名字，和已有名字重复的同样插入失败|
|4|从临时表逐行取出返回，然后删除临时表|

EXPLAIN 最后一行 `<union1,2>` 的 Extra 是 Using temporary。临时表在这里既暂存数据，又靠唯一约束实现去重。**union all** 没有去重语义，依次执行两个子查询、结果直接发给客户端，不需要临时表。

union 的两条写法建议：

- 能确定没有重复、或允许重复时，用 union all。
- 外层的条件和 LIMIT 不会下推到各个子查询里。`(...杭州...) union all (...苏州...) order by age limit 20` 会把两个城市的全部市民都放进临时表再取 20 行；在两个子查询里各加 `order by age limit 20`，临时表只剩 40 行。从临时表里取出的顺序不确定，外层的 `order by age limit 20` 仍要保留。

除了 union 和 group by，下面这些语句也会用内部临时表：

|场景|为什么要临时表|例子|
|---|---|---|
|distinct|靠唯一键去重|`select distinct age from t`，见 5.3|
|order by rand()|存每行的随机数|见 3.5|
|join 后按被驱动表的列排序|要先存下 join 的结果，全部关联完再排序|`... where t.city = '杭州' order by o.amount limit 10`，Extra 是 Using temporary; Using filesort，LIMIT 要等排完序才生效|
|FROM 里的子查询（派生表）|子查询的结果先物化成没有索引的临时表|`select ... from (select user_id, count(*) c from t_order group by user_id) a`|

### 5.3 group by 的执行与优化

**没有合适的索引时，group by 边扫描边往临时表里累计，5.7 最后还按分组列排一次序；优化顺序是：不需要顺序就加 order by null，用索引让输入有序，分组特别多时用 SQL_BIG_RESULT 直接排序。**

按年龄统计人数：

```sql
select age, count(*) as c from t group by age;
```

age 没有索引，EXPLAIN 的 Extra 是 Using temporary; Using filesort。执行过程：

|步骤|做什么|
|---|---|
|1|建一张内存临时表，两列：age（主键）和 c|
|2|扫描 t 的主键索引，每读一行看它的 age：临时表里没有这个 age 就插入 (age, 1)，有就把 c 加 1|
|3|扫完后按 age 排序（对内存临时表的排序，过程同 3.5），返回结果|

```
扫描到的 age 依次是：35  28  35  41  28  35 …
内存临时表（age 是主键）
age | c
 35 | 3
 28 | 2
 41 | 1
```

**为什么要临时表？** age 的值是无序出现的，得找个地方存每一组的累计值。如果输入是有序的，从头到尾扫一遍，遇到新值就输出上一组的 (值, 计数)，根本不需要临时表，也不需要排序。所以优化的核心是让输入有序：

|办法|改法|效果|适用|
|---|---|---|---|
|不要顺序就加 order by null|`select age, count(*) from t group by age order by null`|省掉第 3 步的排序，Extra 只剩 Using temporary；结果按插入临时表的顺序返回|5.7 上不关心结果顺序时|
|给分组列加索引|`alter table t add index(age)`|按 age 有序扫描索引，同一 age 连续出现，Extra 只有 Using index，不要临时表也不要排序|最常用|
|按表达式分组就建生成列|按年龄段统计：`alter table t add column age_seg int generated always as (age div 10), add index(age_seg)`，再 `select age_seg, count(*) from t group by age_seg`|同上|分组依据是表达式，比如 `age div 10`|
|分组特别多就直接排序|按姓名统计重名：`select SQL_BIG_RESULT name, count(*) from t group by name`|没有 Using temporary，只有 Using filesort：把 name 放进 sort_buffer 排序（放不下借临时文件），再数相邻相同值的个数|分组数接近行数、明知临时表放不下时|
|调大 `tmp_table_size`|默认 16M|内存临时表放得下，就不用转磁盘|数据量不大、只是略超时|

`SQL_BIG_RESULT` 为什么更好？内存临时表放不下时会转成磁盘临时表（5.7 默认是 InnoDB），磁盘临时表是一棵 B+ 树，存储效率不如数组；明知数据量大，先建内存临时表、写不下再转磁盘，是白费功夫。age 只有几十种取值，结果很小，留在内存临时表里正合适，不该加这个 hint。

**临时表落盘的代价和监控。** 内存临时表的上限由 `tmp_table_size` 控制，Memory 引擎同时受 `max_heap_table_size` 限制，两者一般设成相同的值；超过就转磁盘临时表，表很大时会占大量磁盘空间，转换过程在 `show processlist` 里显示为 Copying to tmp table on disk。`Created_tmp_disk_tables` 和 `Created_tmp_tables` 的增量之比，反映磁盘临时表有多频繁。

**distinct 和 group by。** `select distinct age from t` 和 `select age from t group by age order by null` 语义相同，执行流程也相同：建一张 age 上有唯一索引的临时表，逐行插入，唯一键冲突就跳过，最后把临时表作为结果返回。不带聚合函数的 group by 不是标准写法，只去重就写 distinct。

另外三点：

- **松散索引扫描**：给 t 建 `(city, age)` 后，`select city, max(age) from t group by city` 对每个城市只需跳到该城市的最后一条索引记录，Extra 显示 Using index for group-by。这只在分组取最值这类特殊场景能用。
- **非分组列**：`select city, name, count(*) from t group by city` 里的 name 既不在 group by 里、也不是聚合函数，取的是组内哪一行不确定，换个索引或执行计划结果就可能变。在 `sql_mode` 里打开 `ONLY_FULL_GROUP_BY`，让这类语句直接报错。
- **关联后分组按标识列分**：统计每个杭州市民的订单数，写 `group by t.id` 而不是 `group by t.name`：按主键分组更快，也不会把重名的人算到一起。

### 5.4 Memory 引擎与临时表

**5.7 的内存内部临时表用的就是 Memory 引擎：数据按写入顺序放在数组里，所以同一条加了 order by null 的 group by，在内存临时表和磁盘临时表（InnoDB，按主键有序）里返回的顺序不同；普通业务表不该用 Memory 引擎，临时表却正好适合它。**

Memory 引擎是**堆组织表**（Heap Organized Table）：数据按写入顺序存在数组里，主键默认是 hash 索引，索引里存的是数据的位置。InnoDB 是**索引组织表**（Index Organized Table）：数据就放在主键 B+ 树上，总是有序。两种组织方式和引擎的全面对比见[《MySQL体系结构》](1%20MySQL体系结构)。

这个差别直接体现在 group by 的结果上。5.3 的例子加上 `order by null` 后：

|临时表|结果顺序|原因|
|---|---|---|
|内存临时表（Memory）|35、28、41……，按每个 age 第一次出现的顺序|堆组织，按插入顺序存，读的时候顺序扫描数组|
|磁盘临时表（InnoDB）|28、35、41……，按 age 从小到大|索引组织，按主键 age 有序存放|

Memory 引擎的几个特点，对普通表和临时表的影响截然不同：

|特点|放在普通业务表上|放在临时表上|
|---|---|---|
|只支持表锁|一个更新就堵住这张表的所有读写|临时表只有一个会话在用，没有并发问题|
|重启后数据清空|备库重启后表空了，主库再来一条更新，备库找不到行，主备同步停止；为防主库重启后主备不一致，MySQL 重启后会往 binlog 写一条 `DELETE FROM 表名`，双 M 结构下会把对方的表也清空|临时表本来就要在会话结束时删掉|
|主键是 hash 索引|范围查询要全表扫描，需要另建 B-Tree 索引|等值关联时查找比 B-Tree 快|
|不支持 BLOB、TEXT，`varchar(N)` 按 `char(N)` 定长存|—|带 BLOB、TEXT 列又需要临时表的查询，哪怕只有几行，也直接用磁盘临时表；定长存储让临时表比实际数据占更多内存|

普通业务表用 InnoDB 并不慢：更新多时它有行锁，并发更好；能放进内存表的数据量本来就不大，这种读多的小表在 InnoDB 里也会全部缓存在 Buffer Pool 中。

临时表则正适合 Memory 引擎。5.1 里 join 优化用的临时表改成 `engine=memory`：不写磁盘，导入更快；b 上的索引是 hash 索引，等值查找比 B-Tree 快；只有 2000 行，内存占用有限。临时表要做范围查找时，用 `index using btree (b)` 建 B-Tree 索引。查询里避开 BLOB、TEXT 列，或用 `SUBSTRING(列, 长度)` 截成短字符串，内部临时表才能留在内存里。

8.0 起内存内部临时表还可以用 TempTable 引擎，它的内存上限 `temptable_max_ram` 在 8.0 默认 1 GiB，8.4 改为物理内存的 3%（限定在 1～4 GiB）；8.4 还把 `temptable_max_mmap` 的默认值改为 0（关闭，8.0 是 1 GiB），把 `temptable_use_mmap` 改为 OFF（8.0.26 起已弃用）。

## 6 count 与分页

**InnoDB 因为 MVCC 没法存一个“总行数”，count(*) 只能一行行读出来判断后累加，写法上 count(*) 已经最快；要频繁取总数就自己计数，并把计数和业务写入放进同一个事务。分页的代价在于跳过的行也要读，深度分页要把“跳过”放到主键或覆盖索引上，能改交互就用游标分页。**

### 6.1 InnoDB 的 count(*) 为什么要逐行数

**MyISAM 把表的总行数存在磁盘上，不带条件的 count(*) 直接返回；InnoDB 不存，因为在 MVCC 下同一时刻不同事务“应该看到”的行数本来就不一样，只能逐行读出来判断可见性再累加。**

t 现在有 10 万行，三个会话在可重复读隔离级别下这样执行：

|时刻|会话 A|会话 B|会话 C|
|---|---|---|---|
|T1|`begin; select count(*) from t;` 返回 100000|||
|T2|||`insert into t` 一行（自动提交）|
|T3||`begin; insert into t` 一行||
|T4|`select count(*) from t;` 返回 100000|`select count(*) from t;` 返回 100002|`select count(*) from t;` 返回 100001|

A 的读视图建在 C 插入之前，看不到 C 的行；B 的读视图建在 C 提交之后，还能看到自己未提交的插入；C 看得到自己已提交的行，看不到 B 未提交的。同一时刻三个答案都对，所以 InnoDB 没法存一个通用的总数，只能对每一行判断“对当前事务可见吗”（读视图的规则见[《MySQL事务》](4%20MySQL事务)）。MyISAM 也只是不带条件时快，带 WHERE 一样要扫。

InnoDB 做的优化是挑最小的树来数：二级索引的叶子只存索引列和主键，比存整行的主键索引小得多，count(*) 遍历哪棵树结果都一样，所以 `select count(*) from t` 会扫 city 索引，EXPLAIN 显示 key=city、Extra 是 Using index。

`show table status` 里的 `TABLE_ROWS` 来自索引统计的采样估算，误差可能达到 40%～50%，不能代替 count(*)。

### 6.2 count 的几种写法

**count(*)、count(1)、count(主键) 都返回结果集的行数，count(字段) 返回该字段不为 NULL 的行数；效率上 count(字段) < count(主键) < count(1) ≈ count(*)，统计行数就写 count(*)。**

count() 是聚合函数，对返回的结果集逐行判断，参数不是 NULL 就加 1。分析各写法的性能，记住三条：Server 层要什么，InnoDB 就给什么；InnoDB 只给必要的值；优化器只把 count(*) 优化成“取行数”，其他看起来显然的优化都没做。

|写法|返回什么|执行过程|例子|
|---|---|---|---|
|`count(*)`|行数|专门优化过：不取值，按行累加；挑最小的索引遍历|`select count(*) from t` 扫 city 索引|
|`count(1)`|行数|遍历时不取值，Server 层对每一行放一个 1，判断不为 NULL 后累加；省掉了解析数据行和拷贝字段|结果同上|
|`count(id)`|行数|遍历时取出每一行的 id 返回给 Server 层，判断不为 NULL 后累加；也可能选最小的索引遍历|结果同上，但要拷贝 id|
|`count(name)`|name 不为 NULL 的行数|name 是 NOT NULL：逐行读出 name，判断后累加；name 没有索引，只能遍历主键索引|t 上等于总行数，但比 count(*) 慢|
|`count(addr)`|addr 不为 NULL 的行数|addr 允许 NULL：逐行取出 addr，判断是不是 NULL|只统计填了地址的市民|

常见的错误是想统计行数却写成 `count(列)`：语义变了，性能也更差。要按条件分别计数时，可以一次扫描算出多个数：

```sql
select sum(city = '杭州') as hz, count(city = '苏州' or null) as sz from t;
```

`city = '杭州'` 成立时是 1、不成立是 0，sum 就是杭州的人数；`city = '苏州' or null` 不成立时是 NULL，count 不计。

### 6.3 自己计数：缓存还是计数表

**总数放在 Redis 这类缓存里，会丢更新，也和数据表拿不到一致的视图；放在 InnoDB 的计数表里，并和业务写入放进同一个事务，才能既不丢又一致。**

场景：订单页面要显示订单总数，同时列出最近 100 个订单。

**用 Redis 计数**有两个问题。一是丢更新：插入订单后 Redis 加 1，Redis 异常重启后从持久化文件读回的值可能丢掉这次加 1（可以在重启后跑一次 count(*) 校正）。二是即使 Redis 正常，逻辑上也不精确，因为两个存储之间没有事务：

|时刻|会话 A：下单|会话 B：读页面|
|---|---|---|
|T1|插入一条订单||
|T2||读 Redis 的总数（还是旧值）；查最近 100 个订单（已经有新订单）|
|T3|Redis 总数加 1||

B 看到了新订单，总数却没加。反过来先加 Redis 再插订单，B 就会看到总数加了、列表里却没有新订单。

**用 InnoDB 计数表**：

|时刻|会话 A：下单|会话 B：读页面|
|---|---|---|
|T1|`begin; insert into t_order ...`||
|T2|`update t_count set cnt = cnt + 1 where name = 't_order'`||
|T3||`begin;` 读 t_count 的总数，查最近 100 个订单：A 没提交，两者都看不到|
|T4|`commit`||

计数表崩溃恢复后不丢数据；插入订单和计数加 1 在同一个事务里，没提交时别的会话两者都看不到，读到的总数和列表总是一致的。这是用事务的原子性和隔离性，解决了 MVCC 带来的计数问题。

两点细节：

- **语句顺序**：先插订单、最后更新计数表。所有下单事务都要更新计数表的同一行，它是行锁竞争最激烈的地方，放在事务最后，持锁时间最短（两阶段锁见[《MySQL锁详解》](5%20MySQL锁详解)）。
- **热点行拆成多行**：并发再高时，给计数表加一个 slot 列，预先为同一个计数插入 100 行，每次随机更新其中一行，读的时候求和：

```sql
create table t_count (
  name varchar(32) not null,
  slot tinyint unsigned not null,
  cnt  int unsigned not null,
  primary key (name, slot)
);
-- slot 先在应用里算好：FLOOR(RAND() * 100)
update t_count set cnt = cnt + 1 where name = 't_order' and slot = ?;
select sum(cnt) from t_count where name = 't_order';
```

槽号要先算好再代入。直接写成 `where slot = RAND() * 100`，RAND()*100 是小数，又会对每一行重新求值，几乎永远对不上整数槽号。按天计数时可以不预先插行，用 `insert ... values(CURRENT_DATE, 槽号, 1) on duplicate key update cnt = cnt + 1`，表结构改成 `(day, slot)` 做主键。

### 6.4 深度分页

**`limit M, N` 要先读出 M+N 行再丢掉前 M 行，按二级索引排序又不覆盖时，前 M 行还都要回表；优化思路是把“跳过”放到主键或覆盖索引上完成（子查询、延迟关联），能改交互就用游标分页，彻底不跳。**

如果各页被访问的频率差不多，平均每次分页要读半张表。分两种情况看。

**按主键分页**：`select * from t_order order by id limit 500000, 10`，翻到第 5 万页，要沿主键索引读 500010 行，丢掉前 50 万行。

|写法|语句|代价|
|---|---|---|
|原样|`select * from t_order order by id limit 500000, 10`|读 500010 行完整记录，交给 Server 层后丢掉前 50 万行|
|子查询定位起点|`select * from t_order where id >= (select id from t_order order by id limit 500000, 1) order by id limit 10`|子查询只取 id，仍要沿主键索引数过 50 万条；外层从起点往后取 10 行|
|**游标分页**（keyset pagination，也叫书签法）|记住上一页最后一条的 id：`select * from t_order where id > 上一页最后的id order by id limit 10`|在 B+ 树上定位到这个 id，往后读 10 行；翻到多深都一样快，也不依赖 id 连续|

**按二级索引排序分页**：沿用 3.4 加的 `(city, name)` 索引，`select * from t where city = '杭州' order by name limit 3000, 10`。按索引顺序读 3010 条，每条都回表取整行，前 3000 次回表全部白做。

|写法|语句|代价|
|---|---|---|
|原样|同上|读 3010 条索引记录，回表 3010 次|
|**延迟关联**（deferred join）|`select t.* from t join (select id from t where city = '杭州' order by name limit 3000, 10) a on t.id = a.id`|子查询只要 id，`(city, name)` 的叶子里带着 id，是覆盖索引，3010 条都不回表；外层只按主键取 10 行|
|游标分页|`select * from t where city = '杭州' and (name > 上页最后的name or (name = 上页最后的name and id > 上页最后的id)) order by name, id limit 10`|二级索引的叶子在 name 之后带着主键 id，同一城市内本来就按 (name, id) 有序，定位后往后读 10 条|

延迟关联外层的顺序没有保证，要严格有序时外层再 `order by t.name, t.id`，只排 10 行。用 inner join 写比 `where id in (子查询)` 好，不用担心子查询的处理方式。

按 name 这种可能重复的列排序时，要在 order by 最后加上主键：排序值相同的行，在优先队列和归并排序下的先后顺序可能不同（见 3.3），而 LIMIT 大小又会影响选哪种算法，相邻两页就可能出现重复或漏掉的行。写成 `order by name, id` 后顺序就唯一了，这也是游标分页必须带 id 的原因。

按产品形态选方案：

|场景|方案|理由|
|---|---|---|
|信息流、评论、消息列表，只需上一页、下一页|游标分页|性能稳定，不随页数变慢|
|后台列表，必须能跳页|延迟关联，同时限制最大页数|传统分页里代价最低|
|字段固定的榜单|覆盖索引|整个查询都不回表|
|复杂搜索、多条件排序|交给搜索引擎或 OLAP 系统|数据库不擅长|

上线后在慢查询日志里盯 LIMIT 偏移量很大的语句，对很深的页码单独限流，防止爬虫拖垮数据库；只允许翻前 100 页这类限制，比任何 SQL 改写都有效。

### 6.5 分页要不要显示总数

**总数是分页里最贵的部分：`SQL_CALC_FOUND_ROWS` 让查询不能在满足 LIMIT 后提前停下，必须扫完所有满足条件的行；能不精确就用“下一页”按钮或估算值，要精确就单独用覆盖索引 count(*)，或者读计数表。**

|做法|怎么做|代价|
|---|---|---|
|`SQL_CALC_FOUND_ROWS` + `FOUND_ROWS()`|查询时顺便算出去掉 LIMIT 后的总行数|要扫完所有满足条件的行，代价可能很高，不建议用|
|只显示“下一页”|每页 20 条就取 21 条，第 21 条存在才显示“下一页”|几乎没有额外代价|
|先取一批缓存起来|一次取 1000 条缓存，不足 1000 就显示全部页码，超过就显示“结果多于 1000 条”|一次查询|
|用估算值|EXPLAIN 的 rows 或 `show table status` 的行数|不真正执行，很便宜；只是近似值|
|单独 count(*)|`select count(*) from t where city = '杭州'` 只扫 city 索引|能用覆盖索引时比 SQL_CALC_FOUND_ROWS 快得多|
|读计数表|见 6.3|最快，要在写入时维护|

“快速、精确、实现简单”三者只能取其二：要精确又要快，MySQL 层面只剩覆盖索引；再不够，就上汇总表、计数表或外部缓存。

## 参考资料

1. 林晓斌，[《MySQL 实战 45 讲》](https://time.geekbang.org/column/intro/100020801)：《01 | 基础架构：一条SQL查询语句是如何执行的？》、《05 | 深入浅出索引（下）》、《10 | MySQL为什么有时候会选错索引？》、《14 | count(*)这么慢，我该怎么办？》、《16 | “order by”是怎么工作的？》、《17 | 如何正确地显示随机消息？》、《34 | 到底可不可以使用join？》、《35 | join语句怎么优化？》、《36 | 为什么临时表可以重名？》、《37 | 什么时候会使用内部临时表？》、《38 | 都说InnoDB好，那还要不要使用Memory引擎？》、《44 | 答疑文章（三）：说一说这些好问题》
2. JavaGuide，[《JavaGuide（Java 面试 & 后端通用知识体系）》](https://javaguide.cn/)：《MySQL执行计划分析》、《MySQL高性能优化规范建议总结》、《深度分页介绍及优化建议》、《常见SQL优化手段总结》
3. [MySQL 官方文档](https://dev.mysql.com/doc/)：8.0 参考手册《What Is New in MySQL 8.0》；8.4 参考手册《What Is New in MySQL 8.4》
4. 姜承尧，《MySQL 技术内幕：InnoDB 存储引擎（第 2 版）》
5. Baron Schwartz、Peter Zaitsev、Vadim Tkachenko，《高性能 MySQL（第 3 版）》
