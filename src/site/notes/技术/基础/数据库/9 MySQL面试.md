---
{"dg-publish":true,"permalink":"/技术/基础/数据库/9 MySQL面试/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 700" width="900" height="700" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>MySQL 面试全文结构</title>
<desc>前三章是原理：体系结构、日志、索引；第四、五章是并发：事务和锁，建立在 undo、redo 和索引之上；第六到八章是使用与运维：查询优化、高可用、运维与故障处理；最后用 SQL 手写题和自检清单检验。</desc>
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="699" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="300" y="16" width="300" height="36" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="39" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">MySQL 面试</text>
<line x1="450" y1="52" x2="450" y2="72" stroke="#d1d5db" stroke-width="1.5"/>

<rect x="20" y="72" width="860" height="126" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="94" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">原理：数据怎么存、怎么改</text>
<text x="866" y="94" font-size="11.5" fill="#6b7280" text-anchor="end">第 1～3 章</text>
<rect x="34" y="106" width="268" height="78" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="168" y="130" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">1 体系结构</text>
<text x="168" y="152" font-size="11.5" fill="#6b7280" text-anchor="middle">Server 层五个组件 + InnoDB</text>
<text x="168" y="171" font-size="11.5" fill="#6b7280" text-anchor="middle">Buffer Pool、change buffer</text>
<rect x="316" y="106" width="268" height="78" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.6"/>
<text x="450" y="130" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">2 日志</text>
<text x="450" y="152" font-size="11.5" fill="#6b7280" text-anchor="middle">redo、binlog、undo 的分工</text>
<text x="450" y="171" font-size="11.5" fill="#6b7280" text-anchor="middle">两阶段提交、双 1、刷脏</text>
<rect x="598" y="106" width="268" height="78" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.6"/>
<text x="732" y="130" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">3 索引</text>
<text x="732" y="152" font-size="11.5" fill="#6b7280" text-anchor="middle">B+ 树、回表、覆盖索引</text>
<text x="732" y="171" font-size="11.5" fill="#6b7280" text-anchor="middle">最左前缀、失效与选错</text>

<line x1="450" y1="198" x2="450" y2="236" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="462" y="222" font-size="11.5" fill="#2563eb" text-anchor="start">undo、redo 撑起事务，行锁加在索引上</text>

<rect x="20" y="238" width="860" height="126" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="260" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">并发：多个事务同时读写</text>
<text x="866" y="260" font-size="11.5" fill="#6b7280" text-anchor="end">第 4～5 章</text>
<rect x="34" y="272" width="409" height="78" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="238" y="296" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">4 事务</text>
<text x="238" y="318" font-size="11.5" fill="#6b7280" text-anchor="middle">ACID、隔离级别、快照读与当前读</text>
<text x="238" y="337" font-size="11.5" fill="#6b7280" text-anchor="middle">MVCC 读视图、长事务、XA</text>
<rect x="457" y="272" width="409" height="78" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="661" y="296" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">5 锁</text>
<text x="661" y="318" font-size="11.5" fill="#6b7280" text-anchor="middle">全局锁、MDL、行锁、next-key lock</text>
<text x="661" y="337" font-size="11.5" fill="#6b7280" text-anchor="middle">加锁规则、死锁、自增锁</text>

<line x1="450" y1="364" x2="450" y2="402" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="462" y="388" font-size="11.5" fill="#2563eb" text-anchor="start">执行计划、复制、备份都建立在这些机制上</text>

<rect x="20" y="404" width="860" height="126" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="426" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">使用与运维：线上怎么跑</text>
<text x="866" y="426" font-size="11.5" fill="#6b7280" text-anchor="end">第 6～8 章</text>
<rect x="34" y="438" width="268" height="78" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="168" y="462" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">6 查询优化</text>
<text x="168" y="484" font-size="11.5" fill="#6b7280" text-anchor="middle">慢查询日志、EXPLAIN</text>
<text x="168" y="503" font-size="11.5" fill="#6b7280" text-anchor="middle">排序、join、count、深度分页</text>
<rect x="316" y="438" width="268" height="78" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="450" y="462" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">7 高可用</text>
<text x="450" y="484" font-size="11.5" fill="#6b7280" text-anchor="middle">复制、延迟、切换、GTID</text>
<text x="450" y="503" font-size="11.5" fill="#6b7280" text-anchor="middle">读写分离、分库分表</text>
<rect x="598" y="438" width="268" height="78" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="732" y="462" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">8 运维与故障处理</text>
<text x="732" y="484" font-size="11.5" fill="#6b7280" text-anchor="middle">备份、时间点恢复、误删</text>
<text x="732" y="503" font-size="11.5" fill="#6b7280" text-anchor="middle">应急、kill、权限、参数</text>

<line x1="450" y1="530" x2="450" y2="568" stroke="#6b7280" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#e-gray)"/>
<text x="462" y="554" font-size="11.5" fill="#6b7280" text-anchor="start">检验</text>

<rect x="20" y="570" width="860" height="112" rx="8" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="34" y="592" font-size="14" fill="#374151" text-anchor="start" font-weight="bold">动手写、对照查</text>
<text x="866" y="592" font-size="11.5" fill="#6b7280" text-anchor="end">第 9～10 章</text>
<rect x="34" y="604" width="550" height="64" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="309" y="628" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">9 SQL 手写题</text>
<text x="309" y="651" font-size="11.5" fill="#6b7280" text-anchor="middle">HAVING、外连接计数、CASE；窗口函数做排名、相邻行、累计（8.0）</text>
<rect x="598" y="604" width="268" height="64" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="732" y="628" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">10 自检清单</text>
<text x="732" y="651" font-size="11.5" fill="#6b7280" text-anchor="middle">读懂日志、推演 EXPLAIN、评价建议</text>
</svg>


|章节|说明|
|---|---|
|1 体系结构|一条语句经过哪些组件，InnoDB 和 MyISAM 的区别，Buffer Pool 怎么用内存|
|2 日志|redo、binlog、undo 的分工，两阶段提交与崩溃恢复，刷盘参数|
|3 索引|B+ 树、回表与覆盖索引、最左前缀，索引为什么失效、为什么选错|
|4 事务|ACID、隔离级别、MVCC 读视图，长事务与分布式事务|
|5 锁|全局锁、MDL、行锁和 next-key lock，加锁规则与死锁|
|6 查询优化|慢查询定位和 EXPLAIN，排序、join、group by、count 和分页|
|7 高可用|复制原理、主备延迟与切换、读写分离、分库分表|
|8 运维与故障处理|备份恢复、误删数据、线上应急、kill、权限和参数|
|9 SQL 手写题|10 道题：分组过滤、外连接计数、条件计数和窗口函数|
|10 自检清单|检验知识是否连成网的五个问题|

## 1 体系结构

**MySQL 分 Server 层和存储引擎层：Server 层负责连接、解析、优化和执行，InnoDB 负责存数据、事务和崩溃恢复。** 细节见[《MySQL体系结构》](1%20MySQL体系结构)。

|问题|答题要点|
|---|---|
|一条 select 语句是怎么执行的？|**连接器**建立连接、校验身份并取出权限；5.7 还会先查**查询缓存**；**分析器**做词法、语法分析，再检查表和列是否存在，查不存在的列就在这一步报 `Unknown column`；**优化器**选索引和 join 顺序；**执行器**检查表权限后，调用引擎接口逐行取数据、判断条件、返回结果|
|8.0 为什么删掉了查询缓存？|表上任何一次更新都会让这张表的全部缓存失效，更新多的表几乎命中不了；查缓存、写缓存、失效都在一把全局锁下进行，并发高时反而成了瓶颈|
|长连接为什么会让内存越涨越多？|执行过程中临时申请的内存挂在连接对象上，断开才释放，长连接越积越多，可能被系统 OOM 杀掉，表现为 MySQL 异常重启。做法是定期断开，或在大查询之后用 `mysql_reset_connection`（5.7 起）重置连接状态，不用重新鉴权|
|InnoDB 和 MyISAM 有什么区别？|InnoDB 支持事务、行锁、MVCC、外键和崩溃恢复，MyISAM 都不支持，只有表锁，崩溃后容易损坏。InnoDB 是**索引组织表**，数据在主键 B+ 树的叶子上，二级索引存主键值；MyISAM 是堆表，索引存行的物理位置。5.5.5 起默认引擎是 InnoDB|
|Buffer Pool 的 LRU 为什么分 young、old 两段？|**Buffer Pool** 按 16KB 的页缓存数据和索引。新读入的页先放进 old 区（约占链表的 3/8），在 old 区待满 `innodb_old_blocks_time`（默认 1 秒）后再被访问，才移到 young 区；全表扫描读进来的冷页只在 old 区流过就被淘汰，业务热页不受影响|
|change buffer 是什么？掉电会丢吗？|更新**非唯一**二级索引、目标页又不在内存时，先把修改记进 **change buffer**，等读到这一页或后台 merge 时再应用，省掉一次随机读；唯一索引要读页判重，用不上。不会丢：它持久化在系统表空间里，相关修改也写了 redo|

8.0 起查询缓存移除；表结构改存事务型数据字典，DDL 变成原子的。8.4 起自适应哈希索引默认关闭，`innodb_change_buffering` 默认为 none。

## 2 日志

**InnoDB 先写日志、后改数据页：redo 保证已提交的事务崩溃后不丢，binlog 负责复制和按时间点恢复，undo 负责回滚和 MVCC；两阶段提交让 redo 和 binlog 对同一个事务的结论一致。** 细节见[《MySQL日志》](2%20MySQL日志)。

|问题|答题要点|
|---|---|
|redo log、binlog、undo log 有什么区别？|**redo log** 在 InnoDB 层，是物理日志（哪个页改成了什么），固定大小、循环写，用于崩溃恢复；**binlog** 在 Server 层，是逻辑日志，追加写，用于复制和按时间点恢复；**undo log** 记怎么把修改撤回去，用于回滚和 MVCC 读旧版本|
|只用 binlog 能做崩溃恢复吗？为什么要两份日志？|不能。**WAL**（Write-Ahead Logging）下提交时数据页可能还没刷盘，binlog 是逻辑日志，不知道哪些页没落盘，也没法按页补回。redo 循环写会覆盖，留不下历史，复制和恢复到任意时间点靠 binlog。两份日志也有历史原因：binlog 本来就在 Server 层，InnoDB 以插件接入时自带了 redo|
|一条 update 是怎么执行的？|以 `update T set c=c+1 where ID=2` 为例：执行器向引擎取 ID=2 这一行（不在内存就先读进 Buffer Pool）→ 改内存中的行，同时写 undo → 写 redo，状态为 prepare → 写 binlog → 提交，redo 改为 commit。数据页之后由后台刷盘|
|为什么要两阶段提交？|先写 redo 后写 binlog，中间崩溃时主库恢复出新值，binlog 里却没有，备库是旧值；反过来，主库丢了修改，备库却有。**两阶段提交**把 redo 拆成 prepare 和 commit，中间写 binlog，两份日志要么都认这个事务、要么都不认|
|崩溃后恢复时，怎么判断一个事务提不提交？|redo 已是 commit 的直接提交；只有 prepare 的，拿它的 XID 去 binlog 找：事务完整（statement 格式有 COMMIT，row 格式有 Xid 事件）就提交，否则回滚。以 binlog 为准，是因为 binlog 写完就可能被备库拉走了|
|`innodb_flush_log_at_trx_commit` 和 `sync_binlog` 怎么设？|flush 参数取 1 每次提交都 fsync，不丢；取 2 只写到操作系统的 page cache，MySQL 崩溃不丢、主机掉电丢约 1 秒；取 0 只留在 redo buffer，MySQL 崩溃也会丢。`sync_binlog` 取 1 每次提交都 fsync，取 N 攒够 N 次提交才 fsync。两个都设 1 就是“双 1”，已提交的事务不会丢|
|什么时候可以不用“双 1”？|业务高峰、备库追延迟、批量导入时，常改成 flush 参数取 2、`sync_binlog=1000`，过后改回。取 2 不取 0：两者都比取 1 快好几倍，但取 0 时 MySQL 进程异常重启就丢数据|
|binlog 有几种格式？为什么不建议用 statement？|statement 记原始 SQL，体积小，但 `delete ... limit 1` 在主备上可能选不同的索引、删不同的行，`uuid()` 备库重算结果也不同；row 记每一行改前改后的值，复制可靠，还能闪回误删的数据，代价是体积大；mixed 由 MySQL 判断哪些语句记成 row。5.7 起默认 row|
|doublewrite 解决什么问题？|一个 16KB 的页可能写到一半就宕机，redo 记的是对页的修改，修不了写坏的页。**doublewrite** 在刷脏页前先把页顺序写一份并 fsync，再写回原位置，原位置写坏了就用副本还原后再应用 redo。redo 按 512 字节的块写，和扇区一样大，写入是原子的，不需要它|
|MySQL 为什么偶尔“抖”一下？|redo 写满时所有更新都要停下来刷脏页、推进 checkpoint；内存不够要淘汰脏页、脏页比例太高时也会集中刷脏，表现为写入每隔一段时间卡几秒。排查 redo 是否配得太小、`innodb_io_capacity` 是否设成了磁盘的 IOPS、脏页比例是否长期偏高|

8.0.30 起 redo 总容量改用 `innodb_redo_log_capacity` 设置，可以在线调整；8.0.20 起 doublewrite 放进单独的文件；8.0 把 `innodb_max_dirty_pages_pct` 默认值从 75 改为 90，8.4 把 `innodb_io_capacity` 默认值改为 10000。

## 3 索引

**InnoDB 的索引是 B+ 树，表本身就是按主键组织的聚簇索引；用不上索引，多半是对索引列做了运算，或者违背了最左前缀。** 细节见[《MySQL索引》](3%20MySQL索引)。

|问题|答题要点|
|---|---|
|为什么用 B+ 树，不用哈希、二叉树或 B 树？|哈希只能等值查找，做不了范围和排序；二叉树太高，100 万个键约 20 层，每层可能一次读盘；B 树内部节点也存数据，扇出小。B+ 树内部节点只存键和指针，扇出大、树矮；数据都在叶子上且有序相连，范围查询顺序读，查询路径也稳定|
|一棵三层的 B+ 树能装多少行？|页大小 16KB、整数主键时，一个非叶子页约能放 1200 个子页指针，三层就能装上千万到上亿行，行越宽装得越少。查一行最多访问 3 个页，上层页基本常驻 Buffer Pool，通常只有叶子页要读盘|
|聚簇索引和二级索引有什么区别？什么是回表、覆盖索引？|**聚簇索引**的叶子存整行；**二级索引**的叶子存索引列和主键值。按二级索引找到主键、再到聚簇索引取整行，叫**回表**；要的列在二级索引里都有就不用回表，叫**覆盖索引**，Extra 显示 Using index。`select *` 用不上覆盖索引|
|表没有主键会怎样？主键怎么选？|没有显式主键时，InnoDB 取第一个非空的唯一索引，一个都没有就生成 6 字节的隐藏行 ID。主键要短、趋势递增：每个二级索引都存主键；递增插入只追加在最右边的页，随机的 UUID（v4）会造成大量页分裂|
|什么是最左前缀？联合索引 `(a, b, c)` 下哪些条件能用上？|联合索引先按 a、再按 b、再按 c 排序，只能从最左列开始定位。`a=1`、`a=1 and b=2`、三列都等值都能用上；只有 `b=2` 或 `c=3` 通常用不上；`a=1 and c=3` 只用 a 定位，c 交给索引下推过滤；`a>1 and b=2` 里范围之后的 b 只能过滤。条件在 where 里的书写顺序不影响|
|什么是索引下推？|**索引下推**（Index Condition Pushdown，5.6 引入）把联合索引里不能用来定位的条件交给引擎，在遍历索引时先判断，不满足的不回表。例：`(name, age)` 上查 `name like '张%' and age=10`，下推后只有 age=10 的记录才回表，Extra 显示 Using index condition|
|表 `geek(a,b,c,d)` 主键是 `(a,b)`，另有索引 `c`、`(c,a)`、`(c,b)`，哪个可以删？|二级索引的叶子带着主键，索引 c 实际按 (c, a, b) 排序，和 `(c,a)` 完全一样，`(c,a)` 可以删；`(c,b)` 按 (c, b, a) 排序，能让 `where c=N order by b` 免排序，要保留|
|普通索引和唯一索引怎么选？|查询时差别微乎其微；更新时唯一索引必须把页读进内存判重，用不上 change buffer。写多读少优先普通索引，业务要靠数据库保证唯一时才用唯一索引。有个案例：把一个普通索引改成唯一索引后，Buffer Pool 命中率从 99% 掉到了 75%|
|邮箱、身份证号这类长字符串怎么建索引？|整列索引最省事、最占空间；前缀索引按区分度选长度，代价是可能多扫行、用不上覆盖索引；前缀区分度不够时，可以倒序存储再建前缀索引，或加一个 crc32 这样的 hash 列建索引，这两种都不支持范围查询|
|哪些情况会让索引失效？|对索引列做函数或运算，如 `id + 1 = 10`、`month(t) = 7`；字符串列和数字比较，两边都转成数字，等于给索引列套了函数；utf8 和 utf8mb4 的列做关联，发生字符集转换；`like '%abc'`；跳过了最左列。优化器也会主动放弃：要回表的行太多（经验值约 20%～30%），或者 `or` 有一侧没有索引|
|优化器为什么会选错索引？怎么办？|优化器按采样估出的扫描行数、回表和排序代价选索引，统计不准或为了省排序都会选错。例：有未提交的长事务时删掉再重插数据，旧版本不能 purge，估算行数翻倍，优化器转去全表扫描。处理：`analyze table`、`force index`、改写语句引导（`order by b` 改成 `order by b, a`）、新建或删掉误导的索引|
|删掉一半数据，表文件为什么不变小？|delete 只给记录打删除标记，位置可以复用，空间不还给操作系统，页分裂也会留空洞。回收用 `alter table t engine=InnoDB` 重建，5.6 起走 Online DDL，拷数据阶段只持有 MDL 读锁，可以照常读写；别对主键写先 drop 再 add，那会把整张表重建两次。重建后也可能变大：表本来没空洞、重建期间有新写入、每页还会预留约 1/16|

8.0.13 起支持跳跃扫描（Skip Scan）；8.0 起支持降序索引、不可见索引和函数索引；8.0.12 起在最后加列这类 DDL 可以用 `ALGORITHM=INSTANT`，只改元数据。

## 4 事务

**undo 管原子性，redo 管持久性，锁和 MVCC 管隔离性，一致性是这三者加上约束共同的结果；InnoDB 默认可重复读，快照读靠 MVCC，当前读靠锁。** 细节见[《MySQL事务》](4%20MySQL事务)。

|问题|答题要点|
|---|---|
|ACID 分别靠什么保证？|原子性靠 undo，出错时把已做的修改撤回；持久性靠 redo，提交后崩溃也能重做，它保证的是高可靠，不是高可用；隔离性靠锁和 MVCC；一致性是目标，靠另外三项加上约束和业务逻辑共同保证|
|并发事务会出现哪些问题？|**脏读**：读到别人没提交的修改；**不可重复读**：同一行两次读到的值不同；**幻读**：同一条件再查，多出了别人新插入的行，只针对当前读；**丢失更新**：应用先读后写，覆盖了别人的结果，用 `set k=k-1`、`for update` 或乐观锁避免|
|四种隔离级别有什么区别？|读未提交直接读最新值，有脏读；读提交（RC）每条语句开始时建读视图；可重复读（RR）在事务里第一次快照读时建读视图，之后一直用它；串行化把读也改成加锁。InnoDB 默认可重复读|
|RC 和 RR 怎么选？|RR 保证事务里前后读到的一致，对账、统计用它。RC 不加间隙锁（外键和唯一键检查除外），锁少、死锁少，语句执行完还会放掉不满足条件的行上的锁，但 binlog 必须用 row 格式；写并发高、能接受不可重复读的业务可以选 RC|
|MVCC 是怎么实现的？|每行有隐藏列 `DB_TRX_ID`（最后修改它的事务 id）和 `DB_ROLL_PTR`（指向 undo 里的上一个版本），各版本靠 undo 串成链。读的时候拿**读视图**（Read View）沿版本链往回找第一个可见的版本；读视图记下创建时的活跃事务数组、低水位和高水位（已分配的最大 id 加 1）|
|一个版本对当前事务可不可见？|是自己改的，可见；trx_id 小于低水位，可见；大于等于高水位，不可见；在两者之间，在活跃数组里就不可见，不在就可见。一句话：只看得到读视图建立前已提交的修改和自己的修改|
|快照读和当前读有什么区别？|普通 select 是快照读，按读视图读历史版本，不加锁；`update`、`delete`、`insert`、`select ... for update`、`select ... lock in share mode` 是当前读，读最新的已提交版本并加锁。所以 RR 下 update 能看到别人刚提交的修改，否则会把它覆盖掉|
|可重复读能完全防住幻读吗？|大部分能：快照读靠 MVCC，看不到之后插入的行；当前读靠 next-key lock 挡住插入。但同一事务里先快照读、再当前读，当前读会读到别人已经提交的新行|
|为什么要避免长事务？怎么治理？|长事务持有很老的读视图，它之后的 undo 都不能清理，回滚段越来越大；它还占着锁，回滚代价也大。应用端确认没有 `set autocommit=0`、去掉不必要的只读事务、设 `max_execution_time`；数据库端监控 `innodb_trx` 里开始太早的事务|
|`begin` 之后事务什么时候真正开始？哪些语句会隐式提交？|执行第一条操作 InnoDB 表的语句时才启动，RR 下第一次快照读才建读视图；要立刻建视图用 `start transaction with consistent snapshot`。DDL、`create user` 和 `grant` 这类改系统库的语句、`lock tables`、事务里再 `begin`，都会在执行前先提交当前事务，所以 DDL 和 `truncate` 回滚不了|
|什么情况下 update 了却“改不掉”？|RR 下事务 A 先做了快照读；B 改了这些行并提交；A 再执行 `update ... where` 是当前读，看到的是新值、不满足条件，affected rows 为 0，A 再 select 看到的仍是旧值。乐观锁就是这个模式：`where version=?` 更新后检查 affected rows，为 0 就重读再试|
|事务 id 什么时候分配？只读事务有 trx_id 吗？|第一次修改数据（包括 `select ... for update`）时才分配，只读事务不分配，活跃事务数组更小。`innodb_trx` 里只读事务显示的大数是事务对象的指针加 2^48 临时算出来的。trx_id 涨到 2^48−1 后从 0 重新开始，可能出现脏读|
|分布式事务 XA 怎么做？有什么问题？|事务管理器先让所有参与者 prepare，都成功再 commit，任何一个失败就全部回滚，MySQL 只当资源管理器；对读现象敏感时，参与者用可串行化。问题是 prepare 之后一直持锁阻塞、协调者单点、commit 阶段部分失败会不一致，所以业务上更常用 TCC、Saga、本地消息表这类最终一致的方案|

8.0 起查看和设置隔离级别用 `transaction_isolation`，旧的 `tx_isolation` 被移除。

## 5 锁

**InnoDB 的行锁加在索引记录上，到事务结束才释放，可重复读下用 next-key lock 挡住插入；锁问题都能从“锁在哪个索引上、锁了哪段范围”推出来。** 细节见[《MySQL锁详解》](5%20MySQL锁详解)。

|问题|答题要点|
|---|---|
|MySQL 有哪些锁？|全局锁 `flush tables with read lock`（FTWRL）；表级锁：`lock tables`、**元数据锁**（MDL）、意向锁、自增锁；行锁：记录锁、间隙锁、next-key lock、插入意向锁。全局锁、表锁和 MDL 由 Server 层实现，其余由 InnoDB 实现|
|意向锁有什么用？|事务给行加锁前，先给表加意向锁（IS 或 IX）；别人加表锁时只看表上的意向锁，不必逐行检查。意向锁之间互相兼容，也不挡行锁，只和表级的 S、X 锁冲突|
|全库逻辑备份为什么用 `--single-transaction`，不用 FTWRL 或 `read_only`？|FTWRL 让整个实例只读：在主库上备份，业务停写；在备库上备份，主备延迟。全是 InnoDB 表时，`mysqldump --single-transaction` 开一个可重复读事务拿一致性视图，备份期间照常更新。`read_only` 更不合适：有的系统用它判断主备；客户端断开后库一直只读；它也挡不住 super 用户|
|给一张小表加个字段，为什么能把整个库堵死？|增删改查自动加 MDL 读锁，改表结构加 MDL 写锁，都到事务结束才释放。长事务持有读锁时，`alter table` 的写锁请求排在队列里，之后对这张表的所有读写都被挡住，客户端不断重试，线程很快打满。对策：先查 `innodb_trx` 处理长事务；热点表给执行 DDL 的会话设一个较小的 `lock_wait_timeout`，拿不到锁就放弃、过会儿再试|
|什么是两阶段锁？对写事务有什么启发？|行锁在需要时才加，到事务提交或回滚时才释放。所以把最可能冲突的语句放在事务最后执行，持锁时间最短。例：买电影票要扣顾客余额、给影院加钱、记日志，影院账户这一行人人都要改，放到最后一步|
|要删掉表里的前 10000 行，怎么删？|在一个连接里循环 20 次 `delete from T limit 500` 最好。一条语句删 10000 行，持锁时间长，大事务还造成主从延迟；开 20 个连接同时删，会人为制造锁冲突|
|`where` 条件没有索引时，加锁会怎样？|行锁加在索引记录上，条件列没索引就只能扫主键索引：RR 下扫到的每一行和每个间隙都加锁，相当于锁全表，到提交才释放；RC 下语句执行完，会放掉不满足条件的行上的锁|
|死锁怎么处理？为什么热点行更新会让 CPU 跑满？|一是等 `innodb_lock_wait_timeout`（默认 50 秒）超时，在线服务等不起；二是默认开启的死锁检测，发现等待成环就回滚“小”事务（按改动行数衡量）。每个新等待者都要检测一遍，1000 个线程更新同一行就是百万量级的检测，CPU 跑满却没多少吞吐。对策：在中间件或服务端控制同一行的并发，或把一行拆成多行|
|什么是间隙锁和 next-key lock？为什么需要它们？|行锁锁不住还不存在的行，挡不住插入就会幻读，既破坏加锁语句的语义，也让数据和 binlog 不一致。**间隙锁**锁住两条记录之间的间隙，只和“往间隙里插入”冲突，间隙锁之间互不冲突；**next-key lock** 是间隙锁加右边记录的行锁，前开后闭。只在 RR 下有，代价是锁的范围变大、多出一类死锁|
|可重复读下加锁的规则是什么？|两个原则：加锁的基本单位是 next-key lock；查找过程中访问到的对象才加锁。两个优化：唯一索引等值命中时退化为行锁；等值查询向右遍历到最后一个不满足条件的值时退化为间隙锁。一个 bug：唯一索引上的范围查询会锁到第一个不满足条件的值。例：id 有 0、5、10……，`update ... where id=7` 只锁 (5,10)。规则适用到 5.7.24 和 8.0.13|
|`insert ... select` 为什么要给源表加锁？|RR 下要让 statement 格式的 binlog 在备库重放结果相同：若别的事务往源表插入新行并先提交，主库的目标表里没有这一行，备库按 binlog 顺序重放却会有。插回同一张表时会锁住整张表，可以先写进临时表再插回|
|自增主键为什么不连续？|自增值申请到就不退：唯一键冲突、事务回滚，用掉的值都不还；批量插入按 1、2、4…… 成倍预申请，用不完就浪费。不退是为了并发，退回就得等事务结束才能分配下一个。5.7 的自增值只在内存里，重启后按 max(id)+1 重算|
|锁等待和死锁怎么排查？|先看 `show processlist` 的线程状态：`Waiting for table metadata lock` 查 `sys.schema_table_lock_waits`；行锁等待查 `sys.innodb_lock_waits`，阻塞者常是“事务里空闲”的连接。死锁看 `show engine innodb status` 的 LATEST DETECTED DEADLOCK，或打开 `innodb_print_all_deadlocks` 记进错误日志|

8.0 起自增值持久化，重启后不回退，`innodb_autoinc_lock_mode` 默认改为 2；加锁读支持 `NOWAIT` 和 `SKIP LOCKED`；锁信息改查 `performance_schema.data_locks`。

## 6 查询优化

**先用慢查询日志定位、用 EXPLAIN 看计划，再朝少扫描、少回表、少排序、少用临时表的方向改写。** 细节见[《MySQL查询优化》](6%20MySQL查询优化)。

|问题|答题要点|
|---|---|
|线上 SQL 变慢，从哪里查起？|打开慢查询日志（默认关闭），记下执行时间超过 `long_query_time`（默认 10 秒，线上常设 1 秒）的语句。`Lock_time` 高说明问题在锁、不在执行计划；`Rows_examined` 远大于 `Rows_sent` 说明扫了很多行又丢掉，多半缺索引或有多余的排序、临时表。同类语句用 mysqldumpslow 汇总，挑出来再做 EXPLAIN|
|EXPLAIN 重点看哪几列？|`type` 是访问方式，从好到差为 system、const、eq_ref、ref、range、index、ALL，一般至少要到 range；`key` 是实际用的索引，`key_len` 看用了联合索引的几列；`rows` 是估算的扫描行数；`Extra` 是额外操作|
|Extra 里常见的值说明什么？|Using index：覆盖索引；Using index condition：用了索引下推；Using where：Server 层还要过滤；Using filesort：要额外排序，不代表一定用了磁盘；Using temporary：用了临时表；Using join buffer (Block Nested Loop)：被驱动表没用上索引，要优化|
|order by 是怎么执行的？|不能按索引顺序读出时在 `sort_buffer` 里排序：单行不超过 `max_length_for_sort_data` 就全字段排序，排完直接返回；否则 rowid 排序，只放排序列和主键，排完再回表。超过 `sort_buffer_size` 用临时文件归并，limit 很小时用优先队列。最好的办法是建联合索引，让数据天然有序|
|已有 `(city, name)` 索引，`where city in ('杭州','苏州') order by name limit 100` 要排序吗？|要：每个城市内部 name 有序，合在一起就不有序了。免排序的办法是拆成两条单城市的语句，各自 `order by name limit 100`，在应用里归并取前 100|
|join 是怎么执行的？驱动表怎么选？|被驱动表关联字段有索引时用 Index Nested-Loop Join，代价约 N + N·2log₂M，驱动表选小表；没有索引时 5.7 用 Block Nested-Loop（BNL），驱动表分段读进 `join_buffer`，每段都把被驱动表扫一遍，比较 N×M 次。“小表”指按各自条件过滤后、参与 join 的数据量小的那张；多表 join 时给被驱动表的关联字段建索引|
|为什么能不用 BNL 就不用？|被驱动表要被反复扫描，IO 和 CPU 压力大；冷的大表被多次扫描、语句又超过 1 秒时，冷页会进 young 区，把业务热数据挤出 Buffer Pool，语句结束后影响还在。办法是给被驱动表的关联字段加索引，或调大 `join_buffer_size` 减少扫描次数|
|left join 的条件写在 on 里和 where 里有什么区别？|写在 on 里，左表每行都保留，右表没匹配上的补 NULL；右表的条件写在 where 里，补 NULL 的行被过滤掉，语义就成了普通 join，优化器也会这样改写。要保留左表全部行，右表的条件必须写在 on 里|
|group by 为什么会用临时表？怎么优化？|没有合适的索引时，建一张以分组列为主键的临时表边扫边累加，5.7 最后还按分组列排一次序。不需要顺序就加 `order by null`；给分组列建索引，按分组顺序读就不用临时表；明知结果大用 `SQL_BIG_RESULT` 直接排序。内存临时表超过 `tmp_table_size`（默认 16MB）就转成磁盘临时表|
|count(*)、count(1)、count(主键)、count(字段) 哪个快？|InnoDB 因为 MVCC 没法存总行数，都要逐行读。效率是 count(字段) < count(主键) < count(1) ≈ count(*)：count(*) 专门优化过，不取值，挑最小的索引树遍历；count(字段) 还要判断 NULL。要频繁取总数就自己计数，和业务写入放进同一个事务，Redis 做不到和数据库一致；计数行是热点，事务里先插业务数据、最后更新计数|
|`limit 1000000, 10` 为什么慢？怎么优化？|要先读出 1000010 行、丢掉前 100 万行，按二级索引排序又不覆盖时前面的行还都要回表。优化：延迟关联，子查询先在覆盖索引上取出 10 个 id，再回表取整行；能改交互就用游标分页 `where id > 上一页最后的 id order by id limit 10`，翻多深都一样快|

8.0.18 起有 hash join 和 `EXPLAIN ANALYZE`，8.0.20 起被驱动表没有可用索引时改用 hash join、不再用 BNL；8.0 起支持 CTE 和窗口函数。

## 7 高可用

**复制靠备库重放主库的 binlog，麻烦都出在延迟上：延迟决定切换要等多久、读写分离会不会读到旧数据；写入和容量扛不住时才分库分表。** 细节见[《MySQL高可用》](7%20MySQL高可用)。

|问题|答题要点|
|---|---|
|主从复制的原理是什么？|备库用 `change master` 指定主库地址和 binlog 位点，`start slave` 启动 IO 线程和 SQL 线程；主库的 dump 线程按位点读 binlog 发给备库；IO 线程把日志写进 relay log，SQL 线程读出来重放。备库通常设成只读|
|双 M 结构为什么不会循环复制？什么时候还会？|binlog 记着事务最初执行的实例的 server_id，备库重放生成的 binlog 沿用它，收到和自己 server_id 相同的日志就丢弃。仍会循环的情况：执行完事务后改了 server_id；或者三节点时，在 B 上执行的事务传到互为主备的 A、A' 之间来回转，用 `IGNORE_SERVER_IDS` 过滤|
|主备延迟从哪来？怎么看？|延迟几乎都慢在备库重放：备库机器差或在跑报表、大事务和大表 DDL、备库上的长事务挡住 DDL、表没有主键、单线程重放跟不上主库的并发。`seconds_behind_master` 只量 SQL 线程的落后，IO 线程落后、多线程复制时都不准，更可靠的是心跳表。延迟曲线是 45° 斜线，说明备库被完全堵住：在执行大事务，或 DDL 拿不到 MDL|
|并行复制是怎么演进的？|两条规则：更新同一行的事务进同一个 worker，一个事务不能拆开。判断粒度从按库（5.6），到按组提交（5.7：同时处于 prepare 的事务没有锁冲突），再到 WRITESET（5.7.22：按事务改的行算 hash，没有交集就能并行）。主库单线程导入了 3 小时数据，新备库追赶时用 WRITESET，组提交在单线程下找不到可以并行的事务|
|主备切换时，可靠性优先和可用性优先有什么区别？|可靠性优先：等延迟足够小，把旧主库设成只读，等备库追平再切，中间有一段双方都只读。可用性优先：不等追平直接切，几乎不中断，但没同步完的事务可能和新写入交叉执行，造成数据不一致。大多数业务选可靠性优先|
|GTID 是什么？切换时有什么用？|**GTID** 是事务提交时分配的全局编号 `server_uuid:gno`。从库设 `master_auto_position=1` 后把自己执行过的集合发给新主库，新主库算出差集、从缺的事务开始发，不用人工找位点。新主库上需要的 binlog 已被删时会报错：允许不一致就设 `gtid_purged` 跳过，要求一致就重建从库，或先接到保留了全量 binlog 的节点上追平|
|读写分离怎么解决过期读？|写完马上要看结果的读、加锁读、事务里先写后读的读都走主库；必须读从库又不能过期的，写完拿到 GTID，到从库用 `wait_for_executed_gtid_set` 最多等 1 秒，等到就读从库，超时就读主库。这种方案下主库做大表 DDL，从库要晚很久才执行完，请求全部超时压到主库，所以 DDL 要放在低峰期，先把读切到主库|
|半同步复制能保证不丢数据吗？|**半同步**让主库等至少一个备库确认收到 binlog 才回复客户端；等待点在引擎提交前（AFTER_SYNC）时，切换后不会出现“读到过的数据又没了”。但备库只确认收到、不确认执行完；等待超过 `rpl_semi_sync_master_timeout`（默认 10 秒）会退回异步，这期间主库掉电仍可能丢数据|
|怎么判断主库出了问题？|`select 1` 不进 InnoDB，并发线程打满时照样成功；定期查一张健康检查表能发现并发打满，但发现不了磁盘写满导致的写不进去；定期更新这张表能发现，双 M 下主备各更新以自己 server_id 为主键的一行。再看 performance_schema 的 IO 耗时，单次写日志超过 200 毫秒就告警；检测进程部署多个，过半认为异常才切换|
|什么时候需要分库分表？垂直拆分和水平拆分有什么区别？|复制只能扩展读；慢 SQL、索引、缓存、读写分离都做过，单表行数、单库容量、写 QPS 确实到了瓶颈再拆，“单表千万行”不是硬线。垂直拆分按业务或按列拆，解决耦合和单表过宽；水平拆分按行拆到多个表或库，解决单表行数和单库写入|
|分片键怎么选？拆完有哪些麻烦？|选覆盖最频繁查询、分布均匀、不会变的字段，订单表常按 user_id 分片，按订单号查就把分片号编进订单号或建路由表。拆完之后跨分片 join 在业务层组装，跨分片事务要分布式事务，唯一索引只保证分片内唯一，没有分片键的查询要广播到所有分片|
|分库后的主键 id 怎么生成？|要全局唯一、趋势递增、尽量短。号段模式一次从数据库领一段号在内存里发，用版本号做乐观锁防止多个实例领到同一段；Snowflake 是 1 位符号 + 41 位毫秒时间戳 + 10 位机器标识 + 12 位序列号，本地生成，怕时钟回拨；UUID 太长，v4 无序，做主键会大量页分裂|

8.4 删除了 master/slave 写法的复制语句，改用 `CHANGE REPLICATION SOURCE TO`、`START REPLICA`、`SHOW REPLICA STATUS`；多线程备库时，源库总是按 writeset 生成依赖信息。

## 8 运维与故障处理

**全量备份加连续的 binlog 才能恢复到任意时间点，而且要定期演练；线上应急先选代价最小的手段，kill、grant 这类操作要知道它们真正做了什么。** 细节见[《MySQL运维与故障处理》](8%20MySQL运维与故障处理)。

|问题|答题要点|
|---|---|
|备份方案怎么定？一天一备和一周一备有什么区别？|从恢复倒推：最多能丢多少数据（**RPO**）、最长多久恢复（**RTO**）。全量备份加连续归档的 binlog 能恢复到任意时间点；一天一备最坏重放一天的 binlog，一周一备最坏重放一周，差别在 RTO，代价是更多存储。复制和 RAID 都不是备份：主库上误删的表，备库马上也删了|
|逻辑备份和物理备份怎么选？|逻辑备份（mysqldump）导出成 SQL，能过滤、能跨版本，但恢复要重新执行 SQL，慢且难以预估；物理备份（XtraBackup）直接复制数据文件，恢复快。小库和迁移用逻辑备份，大库、恢复窗口短的用物理备份，最好两种定期混用|
|用 `--single-transaction` 在备库上备份时，主库传来一个 DDL，会怎样？|看 DDL 什么时候到：在 mysqldump 取这张表的结构之前到，备份拿到新结构；取完结构、还没导数据时到，导数据时报 `Table definition has changed`，备份失败；导数据期间到，DDL 被 mysqldump 持有的 MDL 读锁挡住，主备延迟直到这张表导完；导完之后到，没有影响，备份是旧结构|
|XtraBackup 为什么能在业务照常读写时做出一致的备份？|复制数据文件的同时，持续复制新写入的 redo；文件里的页停在不同时刻，prepare 阶段用崩溃恢复的逻辑应用这段 redo，得到一份停在备份结束时刻的一致备份。复制 InnoDB 文件不加锁，收尾复制非 InnoDB 文件时才加锁|
|误删了数据怎么恢复？|误删行：用 Flashback 把 row 格式 binlog 里的事件反转（删除改插入、更新对调前后镜像）。误删表、库：在临时实例上还原最近的全量备份，重放 binlog 到误操作之前，跳过它再接着重放，确认无误后把表拷回主库，不直接在主库上补。核心业务可以加一个延迟复制备库（如固定晚 1 小时），在延迟窗口内发现就能从它恢复|
|怎么预防误删？|业务账号只给 DML，不给 `drop`、`truncate`；删表先改名观察一段时间，只能通过管理系统删带固定后缀的表；打开 `sql_safe_updates`，拦住没写 where 的 delete、update；变更按备份、执行、验证、回滚四个脚本准备，备份跨机房保存|
|业务高峰数据库被打满，有哪些应急手段？|重启通常没用：请求还会再来，重启后缓冲池清空反而更慢。短连接风暴先 kill 事务外空闲的连接，单纯调大 `max_connections` 会让 CPU 耗在权限验证上；慢查询缺索引就紧急加，选错索引就用查询重写或 `force index`；QPS 突增优先让业务下线出问题的功能，其次去白名单、删账号，最后才把语句重写成 `select 1`|
|kill 一个线程为什么迟迟不退出？大事务回滚时要不要重启？|kill 只是给线程打标记再唤醒它，线程走到检查标记的地方才退出。等待进入 InnoDB（`innodb_thread_concurrency` 名额满）的循环里不检查标记，IO 打满时走不到检查点，大事务回滚、删大临时文件本身也慢，这时 processlist 显示 `Killed`。不要重启：重启后回滚还得做，影响别的语句时先做主备切换再等它完成|
|在内存 100GB 的主库上查一张 200GB 的表，会不会把内存打爆？|不会。服务端边读边发：结果写进 `net_buffer`（默认 16KB），满了就发，socket 缓冲区满了就等，一个查询占的内存最多就是一个 `net_buffer`；InnoDB 这边冷页只在 LRU 的 old 区流过。真正的风险是客户端收得慢、语句迟迟结束不了，拖成长事务|
|grant 之后要跟着 `flush privileges` 吗？|不需要：grant、revoke 同时改权限表和内存里的权限结构，立即生效；只有直接用 DML 改了权限表、两边不一致时才要 flush。对已连上的连接，全局权限不生效，库、表、列权限立即生效；已经 `use` 了某个库的会话除外，库权限存在会话变量里。要确保收回立刻生效，就断开他现有的连接|
|缓冲池设多大？还有哪些参数必须配对？|缓冲池按扣除法算：从总内存里扣掉操作系统、连接和其他进程的需要，再除以约 105%（管理开销），宁小勿大，“物理内存的 60%～80%”只是粗略经验。另外，redo 总大小装得下约一小时的写入，要不丢数据就“双 1”，`innodb_io_capacity` 设成磁盘 IOPS，binlog 一定设过期时间|

8.0 起 binlog 过期时间改用按秒设置的 `binlog_expire_logs_seconds`；默认认证插件改为 `caching_sha2_password`；权限表改为 InnoDB 表，账户管理语句变成事务性的。

## 9 SQL 手写题

**手写 SQL 考几个固定套路：分组后过滤用 HAVING，保住“没有记录”的一方用外连接加 COUNT(列)，条件计数和分档用 CASE，排名、相邻行和累计用窗口函数；窗口函数是 8.0 起才有的。**

9.1、9.2 用订单库：`OrderItems(order_num, prod_id, quantity)`、`Products(prod_id, prod_name)`。9.3～9.10 用试卷作答库：

|表|字段|说明|
|---|---|---|
|`examination_info`|`id`、`exam_id`、`tag`、`difficulty`、`duration`、`release_time`|试卷；`id` 自增主键，`exam_id` 唯一，`tag` 是类别|
|`exam_record`|`id`、`uid`、`exam_id`、`start_time`、`submit_time`、`score`|作答记录；没交卷的 `submit_time`、`score` 都是 NULL|
|`user_info`|`uid`、`level`、`job`、`register_time` 等|用户；`level` 是等级，`job` 是求职方向|

### 9.1 订单数量总和不小于 100 的订单

**对分组结果的筛选写在 HAVING 里；WHERE 在分组之前逐行过滤，不能写聚合函数。**

- **题目**：`OrderItems` 里一个订单有多行，检索出产品数量合计在 100 个及以上的订单号，不能重复。
- **数据要点**：a2 有三行 1100、200、19；a5 只有 10，被过滤。

```sql
SELECT order_num
FROM OrderItems
GROUP BY order_num
HAVING SUM(quantity) >= 100;
```

- **思路**：GROUP BY 之后每个订单号只出现一次，不用再写 DISTINCT。

### 9.2 每个产品的订单数，没有订单的也要列出

**保留左表全部行用 left join，并且数右表的列：COUNT(列) 不计 NULL，COUNT(*) 会把补出来的那一行算成 1。**

- **题目**：返回每个产品的名称和订单数，按名称升序。
- **数据要点**：产品 soda 没有订单，结果应为 0。

```sql
SELECT p.prod_name, COUNT(oi.order_num) AS orders
FROM Products p
LEFT JOIN OrderItems oi ON oi.prod_id = p.prod_id
GROUP BY p.prod_id, p.prod_name
ORDER BY p.prod_name;
```

- **思路**：soda 在 left join 后有一行，右表字段全是 NULL，`COUNT(oi.order_num)` 得 0，换成 `COUNT(*)` 得 1。

### 9.3 删除最早的 3 条无效记录，以及清空表

**单表 DELETE 可以带 ORDER BY 和 LIMIT，删哪几行才是确定的；清空全表并重置自增值用 TRUNCATE。**

- **题目**：删除“未交卷”或“作答不到 5 分钟”的记录中开始时间最早的 3 条；另一问是删除全部记录并重置自增主键。
- **数据要点**：未交卷的 `submit_time` 是 NULL；`TIMESTAMPDIFF(MINUTE, ...)` 返回整分钟数。

```sql
DELETE FROM exam_record
WHERE submit_time IS NULL
   OR TIMESTAMPDIFF(MINUTE, start_time, submit_time) < 5
ORDER BY start_time
LIMIT 3;

TRUNCATE TABLE exam_record;
```

- **思路**：只写 LIMIT 不写 ORDER BY，删哪几行不确定，statement 格式下主备可能删掉不同的行。TRUNCATE 是 DDL，会隐式提交、不能回滚，并重置自增值；DELETE 逐行写 undo、redo 和 binlog，能回滚。

### 9.4 试卷已存在也要插入成功

**REPLACE 遇到主键或唯一键冲突时先删旧行、再插新行；只想更新冲突行的几列，用 `INSERT ... ON DUPLICATE KEY UPDATE`。**

- **题目**：插入试卷 9003（SQL、hard、90 分钟、2021-01-01 00:00:00），不管它是否已存在都要成功。
- **数据要点**：`id` 是自增主键，`exam_id` 上有唯一索引。

```sql
REPLACE INTO examination_info (exam_id, tag, difficulty, duration, release_time)
VALUES (9003, 'SQL', 'hard', 90, '2021-01-01 00:00:00');
```

- **思路**：REPLACE 等于删除加插入，自增 id 会变成新值，没写到的列回到默认值；`ON DUPLICATE KEY UPDATE` 在原行上改，冲突时 affected rows 返回 2。

### 9.5 去掉一个最高分和一个最低分后的平均分

**只去掉一个最高分和一个最低分，用 (SUM − MAX − MIN) ÷ (COUNT − 2)；写成 NOT IN (最高分, 最低分) 会把并列的最值全去掉。**

- **题目**：求 SQL 类、hard 试卷的截断平均分，保留一位小数。
- **数据要点**：得分 80、81、84、90、50，另有两次未交卷；去掉 90 和 50，结果 81.7。

```sql
SELECT ei.tag, ei.difficulty,
       ROUND((SUM(er.score) - MAX(er.score) - MIN(er.score)) / (COUNT(er.score) - 2), 1) AS clip_avg_score
FROM exam_record er
JOIN examination_info ei ON ei.exam_id = er.exam_id
WHERE ei.tag = 'SQL' AND ei.difficulty = 'hard'
GROUP BY ei.tag, ei.difficulty;
```

- **思路**：SUM、MAX、MIN、COUNT(score) 都跳过 NULL，未交卷的自然不算；同理，`COUNT(*) - COUNT(submit_time)` 就是未交卷的次数。

### 9.6 各等级用户的成绩分档占比

**CASE 按顺序判断、命中第一个分支就返回，分档时后面的分支不用写上界；占比的分母用 `SUM(COUNT(*)) OVER (PARTITION BY ...)` 在分组结果上再求和。**

- **题目**：得分 ≥90 为优、≥75 为良、≥60 为中、其余为差，统计各用户等级在已完成作答里各档的占比，按等级降序、占比降序。
- **数据要点**：3 级用户 1002 完成 3 次，得分 99、82、76，结果是良 0.667、优 0.333。

```sql
SELECT u.level,
       CASE WHEN er.score >= 90 THEN '优'
            WHEN er.score >= 75 THEN '良'
            WHEN er.score >= 60 THEN '中'
            ELSE '差' END AS score_grade,
       ROUND(COUNT(*) / SUM(COUNT(*)) OVER (PARTITION BY u.level), 3) AS ratio
FROM exam_record er
JOIN user_info u ON u.uid = er.uid
WHERE er.submit_time IS NOT NULL
GROUP BY u.level, score_grade
ORDER BY u.level DESC, ratio DESC;
```

- **思路**：窗口函数在 GROUP BY 之后计算，`SUM(COUNT(*))` 把同一等级各档的计数加起来，就是这个等级的总次数；没有窗口函数时，要再 join 一个按等级统计总数的子查询。

### 9.7 每类试卷得分前 3 名

**分组排名用 `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`，再在外层按名次过滤；窗口函数的结果不能直接写在 WHERE 里。**

- **题目**：按用户在每类试卷上的最高分排名，相同比最低分，再相同 uid 大的在前，取每类前 3。
- **数据要点**：SQL 类试卷上 1003、1004、1002、1001 的最高分依次是 89、85、81、78，前三是 1003、1004、1002。

```sql
SELECT tag AS tid, uid, ranking
FROM (
  SELECT ei.tag, er.uid,
         ROW_NUMBER() OVER (PARTITION BY ei.tag
                            ORDER BY MAX(er.score) DESC, MIN(er.score) DESC, er.uid DESC) AS ranking
  FROM exam_record er
  JOIN examination_info ei ON ei.exam_id = er.exam_id
  WHERE er.score IS NOT NULL
  GROUP BY ei.tag, er.uid
) t
WHERE ranking <= 3;
```

- **思路**：遇到并列时，ROW_NUMBER 照样连续编号；RANK 并列同号、之后跳号（1、1、3）；DENSE_RANK 并列同号、不跳号（1、1、2）。

### 9.8 相邻两次作答的最大间隔

**比较同一分组里前后两行用 LEAD / LAG：按时间排序后取下一行的值，相减就是间隔。**

- **题目**：2021 年至少两天作答过的用户，求相邻两次作答的最大时间窗（日期差加 1），并按全年作答频率估算这个窗口里平均做几套卷。
- **数据要点**：1006 在 9 月 1 日、6 日、7 日各作答一次，时间窗 6 天，平均 3÷7×6 ≈ 2.57。

```sql
SELECT uid,
       MAX(DATEDIFF(next_time, start_time)) + 1 AS days_window,
       ROUND(COUNT(*) / (DATEDIFF(MAX(start_time), MIN(start_time)) + 1)
             * (MAX(DATEDIFF(next_time, start_time)) + 1), 2) AS avg_exam_cnt
FROM (
  SELECT uid, start_time,
         LEAD(start_time) OVER (PARTITION BY uid ORDER BY start_time) AS next_time
  FROM exam_record
  WHERE start_time >= '2021-01-01' AND start_time < '2022-01-01'
) t
GROUP BY uid
HAVING COUNT(DISTINCT DATE(start_time)) >= 2
ORDER BY days_window DESC, avg_exam_cnt DESC;
```

- **思路**：最后一次作答没有下一行，LEAD 返回 NULL，MAX 会忽略它。年份条件写成范围，不写 `YEAR(start_time) = 2021`，避免对索引列套函数。

### 9.9 截止当月的累计作答数

**聚合函数加上 `OVER (ORDER BY ...)` 时，默认窗口是从分区第一行到当前行，SUM 就成了累计值。**

- **题目**：输出每份试卷每月的作答数，以及截止当月的累计作答数。
- **数据要点**：9001 在 2020 年 1、2、3、5 月分别被作答 2、1、3、1 次，累计依次是 2、3、6、7。

```sql
SELECT exam_id,
       DATE_FORMAT(start_time, '%Y%m') AS start_month,
       COUNT(*) AS month_cnt,
       SUM(COUNT(*)) OVER (PARTITION BY exam_id ORDER BY DATE_FORMAT(start_time, '%Y%m')) AS cum_exam_cnt
FROM exam_record
GROUP BY exam_id, start_month
ORDER BY exam_id, start_month;
```

- **思路**：`COUNT(*)` 先按 GROUP BY 算出每月的数，`SUM(...) OVER` 再在分组结果上按月累加；去掉 OVER 里的 ORDER BY 就成了整个分区的合计。

### 9.10 名单分页取第 3 页

**取第 P 页、每页 N 条写 `LIMIT (P−1)×N, N`；排序值可能并列时，ORDER BY 最后加上唯一列，翻页才不会重复或漏行。**

- **题目**：求职方向为算法、且注册当天就完成过算法类试卷的用户，按他所有作答里的最高分降序，每页 3 条，取第 3 页。
- **数据要点**：1008 在算法卷上最高 98，他还做过 SQL 类试卷，得了 99，最高分按 99 算。

```sql
SELECT u.uid, u.level, u.register_time, MAX(er.score) AS max_score
FROM user_info u
JOIN exam_record er ON er.uid = u.uid
WHERE u.job = '算法'
  AND EXISTS (SELECT 1
              FROM exam_record r
              JOIN examination_info ei ON ei.exam_id = r.exam_id
              WHERE r.uid = u.uid
                AND ei.tag = '算法'
                AND DATE(r.submit_time) = DATE(u.register_time))
GROUP BY u.uid, u.level, u.register_time
ORDER BY max_score DESC, u.uid
LIMIT 6, 3;
```

- **思路**：资格判断和取最高分要分开：EXISTS 只判断“注册当天完成过算法卷”，MAX 在这个人的全部作答上取；把 `tag = '算法'` 写进外层 WHERE，最高分就只在算法卷里取了。

## 10 自检清单

**背熟答案只是第一步；能读懂日志的每一行、从 EXPLAIN 推出执行过程、评价网上的实践建议，才说明知识连成了网。**

|自检项|怎么检验|
|---|---|
|能解释错误日志和慢查询日志里的每一行|慢查询日志里 `Rows_examined` 远大于 `Rows_sent`，知道是扫了很多行又丢掉；`Lock_time` 占了大半，知道问题在锁|
|能快速判断表结构或 SQL 是否合理|看到 `where id + 1 = 10`、字符串列和数字比较，知道用不上索引；看到随机 UUID 做主键，知道插入会频繁页分裂|
|能根据 EXPLAIN 推出完整的执行过程|Extra 是 `Using index condition; Using filesort`，说得出按哪个索引定位、哪些条件下推到引擎、要不要回表、在哪一步排序|
|对网上的实践建议能提出意见或给出解释|“count(1) 比 count(*) 快”不成立；“缓冲池设成内存的 80%”要按扣除法核算；拿不准的动手验证，或找人讨论|
|能把零散的知识点串起来|从“临时表的语句在 row 格式下不写 binlog”追问：备库会不会出错？建表时是 statement、之后改成 row 会怎样？|

## 参考资料

1. 林晓斌，[《MySQL 实战 45 讲》](https://time.geekbang.org/column/intro/100020801)：《01 | 基础架构：一条SQL查询语句是如何执行的？》、《02 | 日志系统：一条SQL更新语句是如何执行的？》、《03 | 事务隔离：为什么你改了我还看不见？》、《04 | 深入浅出索引（上）》、《05 | 深入浅出索引（下）》、《06 | 全局锁和表锁：给表加个字段怎么有这么多阻碍？》、《07 | 行锁功过：怎么减少行锁对性能的影响？》、《08 | 事务到底是隔离的还是不隔离的？》、《09 | 普通索引和唯一索引，应该怎么选择？》、《10 | MySQL为什么有时候会选错索引？》、《12 | 为什么我的MySQL会“抖”一下？》、《13 | 为什么表数据删掉一半，表文件大小不变？》、《14 | count(*)这么慢，我该怎么办？》、《16 | “order by”是怎么工作的？》、《19 | 为什么我只查一行的语句，也执行这么慢？》、《22 | MySQL有哪些“饮鸩止渴”提高性能的方法？》、《23 | MySQL是怎么保证数据不丢的？》、《24 | MySQL是怎么保证主备一致的？》、《25 | MySQL是怎么保证高可用的？》、《26 | 备库为什么会延迟好几个小时？》、《27 | 主库出问题了，从库怎么办？》、《28 | 读写分离有哪些坑？》、《29 | 如何判断一个数据库是不是出问题了？》、《31 | 误删数据后除了跑路，还能怎么办？》、《32 | 为什么还有kill不掉的语句？》、《33 | 我查这么多数据，会不会把数据库内存打爆？》、《34 | 到底可不可以使用join？》、《35 | join语句怎么优化？》、《39 | 自增主键为什么不是连续的？》、《44 | 答疑文章（三）：说一说这些好问题》、《结束语 | 点线网面，一起构建MySQL知识网络》
2. JavaGuide，[《JavaGuide（Java 面试 & 后端通用知识体系）》](https://javaguide.cn/)：《MySQL常见面试题总结》、《高性能系统常见面试题总结》、《SQL常见面试题总结（1）》、《SQL常见面试题总结（2）》、《SQL常见面试题总结（3）》、《SQL常见面试题总结（4）》、《SQL常见面试题总结（5）》
3. [MySQL 官方文档](https://dev.mysql.com/doc/)：8.0 参考手册《What Is New in MySQL 8.0》；8.4 参考手册《What Is New in MySQL 8.4》
