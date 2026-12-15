---
{"dg-publish":true,"permalink":"/技术/基础/数据库/4 MySQL事务/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 600" width="900" height="600" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>MySQL 事务全文结构</title>
<desc>ACID 中的隔离性引出隔离级别，读提交和可重复读靠 MVCC 实现；事务的启动与长事务、事务 ID 两章服务于 MVCC；分布式事务把 ACID 扩展到多个库。</desc>
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="599" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="300" y="16" width="300" height="36" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="39" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">MySQL 事务</text>
<line x1="450" y1="52" x2="450" y2="72" stroke="#d1d5db" stroke-width="1.5"/>

<rect x="20" y="72" width="860" height="108" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="94" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">1 ACID：事务的四项特性</text>
<text x="866" y="94" font-size="11.5" fill="#6b7280" text-anchor="end">原子性、隔离性、持久性是手段，一致性是结果</text>
<rect x="34" y="106" width="196" height="60" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="132" y="130" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">原子性</text>
<text x="132" y="152" font-size="11.5" fill="#6b7280" text-anchor="middle">undo log：出错时逐条撤销</text>
<rect x="244" y="106" width="196" height="60" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="342" y="130" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">一致性</text>
<text x="342" y="152" font-size="11.5" fill="#6b7280" text-anchor="middle">其余三项共同的结果</text>
<rect x="454" y="106" width="196" height="60" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.6"/>
<text x="552" y="130" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">隔离性</text>
<text x="552" y="152" font-size="11.5" fill="#6b7280" text-anchor="middle">锁 + MVCC</text>
<rect x="664" y="106" width="196" height="60" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="762" y="130" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">持久性</text>
<text x="762" y="152" font-size="11.5" fill="#6b7280" text-anchor="middle">redo log：崩溃后按日志重做</text>

<line x1="552" y1="166" x2="552" y2="200" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="562" y="190" font-size="11.5" fill="#2563eb" text-anchor="start">隔离到什么程度</text>

<rect x="20" y="202" width="860" height="100" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="224" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">2 隔离级别与并发现象</text>
<text x="866" y="224" font-size="11.5" fill="#6b7280" text-anchor="end">InnoDB 默认可重复读</text>
<rect x="34" y="236" width="196" height="32" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="132" y="257" font-size="12" fill="#1f2937" text-anchor="middle">读未提交：直接读最新值</text>
<rect x="244" y="236" width="196" height="32" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.6"/>
<text x="342" y="257" font-size="12" fill="#1f2937" text-anchor="middle">读提交：每条语句建视图</text>
<rect x="454" y="236" width="196" height="32" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.6"/>
<text x="552" y="257" font-size="12" fill="#1f2937" text-anchor="middle">可重复读：第一次快照读建视图</text>
<rect x="664" y="236" width="196" height="32" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="762" y="257" font-size="12" fill="#1f2937" text-anchor="middle">可串行化：读也加锁</text>
<text x="450" y="290" font-size="12" fill="#6b7280" text-anchor="middle">并发现象：脏读 · 不可重复读 · 幻读（只针对当前读、只指新插入的行）· 丢失更新</text>

<line x1="447" y1="302" x2="447" y2="330" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="457" y="321" font-size="11.5" fill="#2563eb" text-anchor="start">读提交、可重复读靠 MVCC 实现</text>

<rect x="20" y="332" width="860" height="124" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="354" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">3 MVCC：版本链 + 读视图</text>
<text x="866" y="354" font-size="11.5" fill="#6b7280" text-anchor="end">两个级别的区别只在读视图什么时候建</text>
<rect x="34" y="368" width="180" height="74" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="124" y="391" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">版本链</text>
<text x="124" y="412" font-size="11.5" fill="#6b7280" text-anchor="middle">DB_TRX_ID · DB_ROLL_PTR</text>
<text x="124" y="430" font-size="11.5" fill="#6b7280" text-anchor="middle">旧版本靠 undo 回溯</text>
<line x1="214" y1="405" x2="242" y2="405" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="244" y="368" width="180" height="74" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="334" y="391" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">读视图</text>
<text x="334" y="412" font-size="11.5" fill="#6b7280" text-anchor="middle">活跃事务数组</text>
<text x="334" y="430" font-size="11.5" fill="#6b7280" text-anchor="middle">低水位 · 高水位</text>
<line x1="424" y1="405" x2="452" y2="405" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="454" y="368" width="196" height="74" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="552" y="391" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">可见性判断</text>
<text x="552" y="412" font-size="11.5" fill="#6b7280" text-anchor="middle">自己改的、建视图前提交的可见</text>
<text x="552" y="430" font-size="11.5" fill="#6b7280" text-anchor="middle">否则沿版本链往回找</text>
<line x1="665" y1="372" x2="665" y2="438" stroke="#93c5fd" stroke-width="1.2" stroke-dasharray="4 3"/>
<rect x="680" y="368" width="186" height="74" rx="6" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="773" y="391" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">快照读与当前读</text>
<text x="773" y="412" font-size="11.5" fill="#6b7280" text-anchor="middle">普通 select：读可见版本</text>
<text x="773" y="430" font-size="11.5" fill="#6b7280" text-anchor="middle">update、for update：读最新</text>

<line x1="160" y1="486" x2="160" y2="458" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="170" y="477" font-size="11" fill="#2563eb" text-anchor="start">长事务一直持有旧视图</text>
<line x1="450" y1="486" x2="450" y2="458" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="460" y="477" font-size="11" fill="#2563eb" text-anchor="start">版本上的 row trx_id 由它分配</text>

<rect x="20" y="486" width="280" height="98" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="508" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">4 事务的启动与长事务</text>
<text x="34" y="530" font-size="11.5" fill="#6b7280" text-anchor="start">begin 后第一条语句才真正启动事务</text>
<text x="34" y="550" font-size="11.5" fill="#6b7280" text-anchor="start">autocommit 与隐式提交决定何时结束</text>
<text x="34" y="570" font-size="11.5" fill="#6b7280" text-anchor="start">长事务拖住 undo 和锁，要监控、拆小</text>
<rect x="310" y="486" width="280" height="98" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="324" y="508" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">5 事务 ID</text>
<text x="324" y="530" font-size="11.5" fill="#6b7280" text-anchor="start">全局 max_trx_id 递增分配</text>
<text x="324" y="550" font-size="11.5" fill="#6b7280" text-anchor="start">只读事务不分配 trx_id</text>
<text x="324" y="570" font-size="11.5" fill="#6b7280" text-anchor="start">用到 2^48 后回绕，造成脏读</text>
<rect x="600" y="486" width="280" height="98" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="614" y="508" font-size="14" fill="#1e3a8a" text-anchor="start" font-weight="bold">6 分布式事务</text>
<text x="614" y="530" font-size="11.5" fill="#6b7280" text-anchor="start">XA 两阶段提交，MySQL 当资源管理器</text>
<text x="614" y="550" font-size="11.5" fill="#6b7280" text-anchor="start">外部 XA 阻塞、代价大</text>
<text x="614" y="570" font-size="11.5" fill="#6b7280" text-anchor="start">TCC、Saga 等方案换成最终一致</text>
</svg>


|章节|说明|
|---|---|
|1 ACID|原子性靠 undo log，持久性靠 redo log，隔离性靠锁和 MVCC，一致性是这三项共同的结果|
|2 隔离级别与并发现象|隔离级别越高，允许的并发现象越少；InnoDB 默认可重复读，幻读只针对当前读、只指新插入的行|
|3 MVCC|版本链加读视图实现读提交和可重复读：普通查询找对自己可见的旧版本，更新和加锁读读最新版本|
|4 事务的启动与长事务|`begin` 之后第一条语句才真正启动事务，autocommit 和隐式提交决定它在哪里结束；长事务拖住 undo 和锁，要监控并拆小|
|5 事务 ID|trx_id 由全局计数器递增分配，只读事务不分配；计数器用到头会回绕，造成脏读|
|6 分布式事务|跨库事务用 XA 两阶段提交，MySQL 只当资源管理器；业务上更常用 TCC、Saga 这类最终一致的方案|

## 1 ACID

**ACID 是事务的四项基本特性：InnoDB 用 undo log 保证原子性，用 redo log 保证持久性，用锁和 MVCC 保证隔离性，一致性是这三项共同保证的结果。**

### 1.1 四个特性

**原子性、隔离性、持久性是数据库提供的手段，一致性是要达到的目的。**

事务是数据库中作为一个整体执行的一组操作。**ACID** 是事务四项基本特性的英文首字母缩写。以从账户 A 向账户 B 转账 100 元为例：

|特性|定义|转账示例|靠什么保证|
|---|---|---|---|
|**原子性（Atomicity）**|一个事务中的修改要么全部生效，要么全部撤销。|如果 A 已扣款，但 B 入账失败，整个事务回滚，A 的扣款也会撤销。|**undo log**：每次修改都记下还原所需的信息，回滚时逐条撤销|
|**一致性（Consistency）**|正确的事务应使数据库从一个满足约束的状态转移到另一个满足约束的状态。|在不计手续费的情况下，转账前后，A 和 B 的余额总和应保持不变。|**另外三项的结果**，再加上主键、唯一键等约束和正确的业务逻辑|
|**隔离性（Isolation）**|多个事务并发执行时，隔离级别规定一个事务何时能看到其他事务的修改。|A 已扣款、B 尚未入账且事务尚未提交时，在“读已提交”级别下，其他事务看不到这笔扣款。|**锁和 MVCC**：写和写靠行锁排队，读和写靠多版本互不阻塞|
|**持久性（Durability）**|事务一旦成功提交，其修改即使在数据库崩溃重启后也能保留。|转账提交成功后，即使数据库随即重启，两个账户的余额仍能恢复到转账后的状态。|**redo log**：提交时先把 redo log 写盘，数据页之后再刷，崩溃重启后按日志重做|

- **一致性为什么不是单独的机制？** 数据库能保证的是修改不丢、不半途而废、并发时不互相干扰；转账代码如果写成“只扣不加”，数据库照样提交，余额总和就不对了。所以一致性最终还要靠应用逻辑。
- **持久性保证的是高可靠，不是高可用。** 磁盘损坏、机房故障这类外部故障造成的数据丢失不在它的范围内，要靠备份和复制。
- **持久性也有档位。** `innodb_flush_log_at_trx_commit` 不设为 1 时，提交成功的事务在宕机后也可能丢失。redo log、undo log 怎么写、何时刷盘、怎么和 binlog 协同，见[《MySQL日志》](2%20MySQL日志)。

### 1.2 事务由存储引擎实现

**MySQL 的事务在存储引擎层实现：InnoDB 支持事务，MyISAM、Memory 不支持；同一个事务里混用两类表，回滚时非事务表的修改撤不回来。**

|引擎|事务|`rollback` 时|例子|
|---|---|---|---|
|**InnoDB**|支持|撤销事务里的全部修改|转账的两条 `update` 一起撤销|
|**MyISAM、Memory**|不支持，每条语句执行完修改就生效，相当于一直自动提交|撤不回，只给一条警告|账户表建成 MyISAM，扣款语句一执行就落了，回滚不了|
|**两类表混用**|InnoDB 表受事务控制，非事务表不受|InnoDB 表撤销、MyISAM 表保留，数据进入难以修复的不一致状态|余额记在 InnoDB 表、流水记在 MyISAM 表，回滚后余额恢复了，流水还在|

不支持事务是 MyISAM 被 InnoDB 取代的重要原因之一。下文都以 InnoDB 为准。

## 2 隔离级别与并发现象

**隔离级别规定一个事务能看到其他事务的哪些修改：级别越高，允许出现的并发现象越少；InnoDB 默认可重复读，快照读靠 MVCC、当前读靠间隙锁，挡住了大部分幻读。**

### 2.1 四种事务隔离级别

**SQL 标准按允许出现哪些并发现象定义了四个隔离级别，具体数据库可以提供比标准更强的保证。**

下表按 **SQL 标准的最低保证**对比。“可能”表示该级别允许出现这种现象，具体数据库可以提供更强的保证。

|隔离级别|脏读（Dirty Read）|不可重复读（Non-repeatable Read）|幻读（Phantom Read）|
|---|---|---|---|
|**读未提交（Read Uncommitted）**|可能|可能|可能|
|**读已提交（Read Committed）**|不可能|可能|可能|
|**可重复读（Repeatable Read）**|不可能|不可能|可能|
|**可串行化（Serializable）**|不可能|不可能|不可能|

查看和设置隔离级别：

```sql
-- 查看当前会话的隔离级别
SELECT @@tx_isolation;
-- 只改当前会话，下一个事务开始生效；改全局用 GLOBAL
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

也可以在配置文件的 `[mysqld]` 里写 `transaction-isolation = READ-COMMITTED`，作为实例的默认级别。

8.0 起 `tx_isolation` 变量移除，改用 `transaction_isolation`（`SELECT @@transaction_isolation;`）。

### 2.2 并发现象

**并发事务读写同一批数据会出现四种现象：脏读、不可重复读、幻读是读到了别人的修改，丢失更新是自己的修改被别人覆盖。**

以下用 A、B 表示两个并发事务，前三种现象里 A 的两次查询都发生在同一个事务内。

|并发现象|关注什么|例子|
|---|---|---|
|**脏读**|读到的数据是否已提交|A 读到 B 尚未提交的库存 `8`，随后 B 回滚。|
|**不可重复读**|同一行的值是否变化|A 两次查询同一商品，库存从 `10` 变成 `8`，因为 B 在中间提交了更新。|
|**幻读**|同一条件命中的记录集合是否变化|A 两次查询“库存为 0 的商品”，第二次多出一件，因为 B 在中间插入并提交了一条符合条件的记录。|
|**丢失更新（Lost Update）**|自己的修改是否被别人覆盖|A、B 都读到库存 `10`，各卖出 1 件后都按读到的值写回 `9`，后提交的覆盖了先提交的，库存本应是 `8`。|

**幻读专指新插入的行，而且只针对当前读。** 可重复读下普通查询是快照读，看不到别人后来插入的行，所以幻读只会出现在当前读里，也就是 `select ... for update`、`update`、`delete` 这类读最新版本的语句（见 3.6）。B 把一件已有商品的库存改成 0，让 A 第二次用当前读多看到一件，也不算幻读，因为这件商品不是新插入的。

**InnoDB 的可重复读能不能防住幻读？** 要分两种读看：快照读靠 MVCC，看不到读视图建立之后插入的行；当前读靠 next-key lock 锁住扫描到的范围，别人插不进来。但同一个事务里先快照读、再当前读，仍可能看到新行，例子见 3.6。幻读会带来什么问题、间隙锁怎么加，见[《MySQL锁详解》](5%20MySQL锁详解)。

**丢失更新在数据库层面不会发生，出问题的是应用层的“先读后写”。** B 要改 A 正在改的行，得等 A 的行锁释放，两个写不会同时落下去，任何隔离级别都是这样。但程序先把库存读进内存、算好再写回，两次之间别人写过，就会把别人的结果覆盖掉，上表的例子就是这种情况。避免办法是让数据库基于最新值计算，写成 `update ... set k = k - 1`（`update` 是当前读，见 3.6）；或者读的时候就加锁（`select ... for update`），或者用版本号做乐观锁，后两种见[《MySQL锁详解》](5%20MySQL锁详解)。

### 2.3 用一个例子看四个级别

**同一段时序在四个级别下读到的值不同：读未提交直接读最新值，读提交和可重复读靠读视图，可串行化靠加锁让写等读。**

商品库存初始是 `10`，事务 A、B 按下面的顺序执行，A 在不同时刻读到 V1、V2、V3：

|时刻|事务 A|事务 B|
|---|---|---|
|1|启动事务，查询库存得到 `10`||
|2||启动事务|
|3||查询库存得到 `10`|
|4||把库存改成 `8`|
|5|查询得到 V1||
|6||提交|
|7|查询得到 V2||
|8|提交||
|9|查询得到 V3||

|隔离级别|V1|V2|V3|InnoDB 怎么做到的|
|---|---|---|---|---|
|**读未提交**|`8`|`8`|`8`|不建读视图，直接返回记录的最新值，B 没提交的 `8` 也能读到|
|**读提交**|`10`|`8`|`8`|每条语句开始执行时建一个读视图，B 提交之后的查询才看到 `8`|
|**可重复读**|`10`|`10`|`8`|事务里第一次查询时建读视图，A 提交前一直用它；V3 已经是 A 提交后的新查询|
|**可串行化**|`10`|`10`|`8`|读加读锁、写加写锁：B 在时刻 4 改库存时被 A 的读锁挡住，A 提交后 B 才改成 `8` 并提交，A 的 V3 读到 `8`|

**可串行化下，InnoDB 把事务里的普通 `select` 隐式改成 `select ... lock in share mode`，让读也加读锁。** 这只发生在事务里（显式开启事务，或 `autocommit=0`）；`autocommit=1` 时单独执行的 `select` 自成一个只读事务，仍按一致性读处理，不加锁。读锁之间互相兼容，所以读和读仍可以并发，冲突的是读和写。

8.0 起 `lock in share mode` 也可以写成 `for share`。

### 2.4 RC 还是 RR

**InnoDB 默认可重复读；读提交每条语句都能看到最新提交的数据，又不加间隙锁、锁范围更小，但要配合 row 格式的 binlog。**

|对比项|读提交（RC）|可重复读（RR）|
|---|---|---|
|**读视图**|每条语句新建一个|事务里第一次快照读时建，整个事务共用|
|**间隙锁**|不加（外键检查和唯一键检查除外）|加，防止当前读出现幻读|
|**binlog 格式**|要用 row 格式，否则并发插入时主备可能不一致|间隙锁挡住了范围内的并发插入，这类主备不一致不会出现|
|**锁冲突**|锁范围小，写冲突多时锁等待少|读多写少时和 RC 差不多；写冲突多时，间隙锁带来更多锁等待和死锁|
|**适合**|不需要事务内静态视图的业务；从 Oracle 迁来的应用（Oracle 默认 RC）|对账：校对“上月余额 + 本月账单 = 当前余额”时，不希望新交易影响结果|

业务不需要可重复读的保证时，RC 的锁范围更小，是合理的选择，不少公司用的就是 RC 加 row 格式的 binlog；但选 RC 要能说清理由，不要只因为别人都这么用。RR 下间隙锁具体锁哪些范围，见[《MySQL锁详解》](5%20MySQL锁详解)。

## 3 MVCC

**MVCC（Multi-Version Concurrency Control，多版本并发控制）让同一行同时存在多个版本：普通查询沿版本链找到对自己可见的版本，不加锁、也不等写锁；InnoDB 只在读提交和可重复读下用它。**

### 3.1 同一行的多个版本

**每次更新都在 undo log 里留下还原上一版本的信息，从当前值往回推就能得到任意旧版本，不同时刻建立的读视图因此各读各的。**

在 MySQL 的 InnoDB 中，每次更新一条记录，都会在 **undo log（回滚日志）** 中保存还原上一版本所需的信息。假设一个值依次从 `1` 改为 `2`、`3`、`4`，就可以从当前值 `4` 逐步还原出 `3`、`2`、`1`。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" width="1060" height="365" viewBox="0 0 1060 365" role="img"><title>MVCC 版本链与读视图</title><desc>当前值为 4，沿 undo 依次还原 3、2、1。视图 A、B、C 分别读取 1、2、4。</desc><defs><marker id="a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10Z" fill="#34566b"/></marker></defs><rect width="1060" height="365" rx="18" fill="#ffffff"/><g font-family="PingFang SC, Microsoft YaHei, sans-serif" fill="#243d49"><text x="42" y="50" font-size="30" text-anchor="start" font-weight="650">MVCC：同一条记录的三个读视图</text><text x="42" y="86" font-size="19" text-anchor="start" font-weight="400">不同事务依次提交更新，记录值从 1 变为 2、3、4。读取旧版本时沿箭头回溯。</text><rect x="70" y="147" width="140" height="77" rx="9" fill="#eaf0f2" stroke="#70908e"/><text x="140" y="172" font-size="16" text-anchor="middle" font-weight="400">历史版本</text><text x="140" y="210" font-size="34" text-anchor="middle" font-weight="650">1</text><rect x="330" y="147" width="140" height="77" rx="9" fill="#eaf0f2" stroke="#70908e"/><text x="400" y="172" font-size="16" text-anchor="middle" font-weight="400">历史版本</text><text x="400" y="210" font-size="34" text-anchor="middle" font-weight="650">2</text><path d="M327 185h-111" fill="none" stroke="#34566b" stroke-width="2" marker-end="url(#a)"/><text x="270" y="166" font-size="17" text-anchor="middle" font-weight="400">undo</text><rect x="590" y="147" width="140" height="77" rx="9" fill="#eaf0f2" stroke="#70908e"/><text x="660" y="172" font-size="16" text-anchor="middle" font-weight="400">历史版本</text><text x="660" y="210" font-size="34" text-anchor="middle" font-weight="650">3</text><path d="M587 185h-111" fill="none" stroke="#34566b" stroke-width="2" marker-end="url(#a)"/><text x="530" y="166" font-size="17" text-anchor="middle" font-weight="400">undo</text><rect x="850" y="147" width="140" height="77" rx="9" fill="#e5f3ee" stroke="#70908e"/><text x="920" y="172" font-size="16" text-anchor="middle" font-weight="400">当前版本</text><text x="920" y="210" font-size="34" text-anchor="middle" font-weight="650">4</text><path d="M847 185h-111" fill="none" stroke="#34566b" stroke-width="2" marker-end="url(#a)"/><text x="790" y="166" font-size="17" text-anchor="middle" font-weight="400">undo</text><path d="M140 267v-38" stroke="#34566b" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#a)"/><rect x="52" y="270" width="176" height="49" rx="24" fill="#fff1d7" stroke="#c7a96a"/><text x="140" y="301" font-size="20" text-anchor="middle" font-weight="400">视图 A 读取 1</text><path d="M400 267v-38" stroke="#34566b" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#a)"/><rect x="312" y="270" width="176" height="49" rx="24" fill="#fff1d7" stroke="#c7a96a"/><text x="400" y="301" font-size="20" text-anchor="middle" font-weight="400">视图 B 读取 2</text><path d="M920 267v-38" stroke="#34566b" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#a)"/><rect x="832" y="270" width="176" height="49" rx="24" fill="#fff1d7" stroke="#c7a96a"/><text x="920" y="301" font-size="20" text-anchor="middle" font-weight="400">视图 C 读取 4</text></g></svg>

在**可重复读**下，事务通常在第一次普通 `SELECT` 时建立读视图，后续普通查询复用它。比如视图 A、B、C 分别在值为 `1`、`2`、`4` 时建立，即使其他事务后来把值改为 `5` 并提交，它们仍分别读到 `1`、`2`、`4`。这就是 **MVCC（多版本并发控制）**。

**为什么要多版本？** 只有一个版本时，读一行正在被修改的数据，要么等写锁释放，要么读到没提交的值。有了多版本，读的是已经定型的旧版本，没人会再改它，读就不用加锁；上面把 `4` 改成 `5` 的事务，也不会和视图 A、B、C 对应的事务冲突。

**只有读提交和可重复读用 MVCC。** 读未提交总是读最新的行，可串行化在事务里读也要加锁，两者都用不上旧版本。

多版本也有代价：同一时刻不同事务“应该看到几行”本身就不同，所以 InnoDB 没法像 MyISAM 那样存一个总行数，不带条件的 `count(*)` 只能把行一条条读出来，逐行判断可见性再累加。

### 3.2 版本链：隐藏列加 undo

**InnoDB 在聚簇索引的每行记录里加了隐藏列：`DB_TRX_ID` 记下最后改它的事务，`DB_ROLL_PTR` 指向 undo log 里的上一个版本，一行的所有版本由此串成版本链。**

|隐藏列|大小|存什么|例子|
|---|---|---|---|
|**DB_TRX_ID**|6 字节|最后一次插入或更新这一行的事务 ID，也就是这个版本的 **row trx_id**；删除在内部当成一次更新，只在记录头里打上删除标记|事务 102 把库存从 1 改成 2，这一行的 DB_TRX_ID 变成 102|
|**DB_ROLL_PTR**|7 字节|回滚指针，指向 undo log 里的一条记录，用它能还原出这一行更新前的内容|从库存为 2 的当前版本顺着回滚指针，执行“把 k 改回 1、trx_id 改回 90”，得到上一个版本|
|**DB_ROW_ID**|6 字节|表没有主键、也没有非空唯一索引时，InnoDB 用它自动生成聚簇索引；和 MVCC 无关|没建主键的日志表|

- **旧版本不是存好的副本。** 物理上只有最新的那一行；要哪个旧版本，就从当前版本出发，依次执行 undo 算出来。一行改过 3 次，要读最早的版本，就要从当前版本连续执行 3 条 undo。
- **所以版本链越长，快照读越慢。** 很旧的读视图可能要回溯很多个版本才找到可见的那个，例子见 4.3。
- undo log 分哪几类、什么时候被 purge 清理，见[《MySQL日志》](2%20MySQL日志)；理解 MVCC 只需要知道版本链靠 undo 回溯。

### 3.3 读视图：活跃事务数组与高低水位

**读视图（read view）是事务在某一刻对“哪些事务已经提交”拍下的快照：一个活跃事务数组加上低水位、高水位两个边界，不拷贝任何数据。**

MySQL 里有两个“视图”：一个是 `create view` 定义的虚拟表；另一个是这里 InnoDB 实现 MVCC 用的**一致性读视图（consistent read view）**，它没有物理结构，只用来规定事务能看到哪些版本。建读视图的那一刻，InnoDB 记下四样东西：

|组成|含义|源码里的名字|例子：A 建视图时事务 99 未提交，A 自己是 100|
|---|---|---|---|
|**活跃事务数组**|此刻已启动、还没提交的读写事务的 ID|`m_ids`|`[99, 100]`|
|**低水位**|数组里最小的 ID，比它小的事务都已提交|`m_up_limit_id`|`99`|
|**高水位**|系统已分配过的最大事务 ID 加 1，即下一个要分配的 ID|`m_low_limit_id`|`101`|
|**创建者**|建这个视图的事务自己的 ID|`m_creator_trx_id`|`100`|

- **源码里的名字和含义是反着的**：`m_up_limit_id` 是低水位，`m_low_limit_id` 是高水位，读源码时别搞混。
- **数组里算不算自己，不影响结果。** 源码的 `m_ids` 不含创建者，本文的例子按数组含自己来写；两种写法的判断结果一样，因为判断时先单独看“是不是自己改的”（见 3.4）。
- 取数组和高水位在事务系统的锁保护下一次完成，可以看成一个原子操作。

**读视图什么时候建，决定了事务能看到哪些提交：**

|场景|读视图何时创建|之后|
|---|---|---|
|**可重复读**，用 `begin` / `start transaction` 启动|事务里第一条快照读执行时|整个事务共用这一个|
|**可重复读**，用 `start transaction with consistent snapshot` 启动|执行这条语句时立即创建|整个事务共用这一个|
|**读提交**|每条语句开始执行时|每条语句一个新视图，`with consistent snapshot` 不起作用|

读未提交不用读视图，直接读最新值；可串行化在事务里把读改成加锁读（见 2.3）。

### 3.4 可见性判断

**快照读拿到一个版本时，用它的 row trx_id 和读视图比较：自己改的、建视图前已提交的可见，其余都不可见，不可见就沿版本链往回找。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 540" width="900" height="540" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>MVCC 可见性判断</title>
<desc>读视图按低水位和高水位把 row trx_id 分成三段；判断一个版本时依次检查是否自己改的、是否小于低水位、是否大于等于高水位、是否在活跃事务数组里，不可见就沿回滚指针找上一个版本。</desc>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="539" rx="10" fill="#ffffff" stroke="#e5e7eb"/>

<text x="24" y="34" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">读视图把 row trx_id 的取值分成三段</text>
<text x="24" y="56" font-size="12" fill="#6b7280" text-anchor="start">例：建视图时活跃事务数组是 [99, 100, 102]，事务自己是 100，系统已分配过的最大 ID 是 103</text>

<rect x="40" y="72" width="210" height="36" rx="4" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="145" y="95" font-size="12" fill="#065f46" text-anchor="middle">小于低水位：已提交，可见</text>
<rect x="250" y="72" width="390" height="36" rx="4" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="445" y="95" font-size="12" fill="#92400e" text-anchor="middle">在两个水位之间：看它在不在活跃事务数组里</text>
<rect x="640" y="72" width="230" height="36" rx="4" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="755" y="95" font-size="12" fill="#991b1b" text-anchor="middle">大于等于高水位：不可见</text>

<line x1="40" y1="124" x2="878" y2="124" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="250" y1="116" x2="250" y2="132" stroke="#374151" stroke-width="1.5"/>
<line x1="640" y1="116" x2="640" y2="132" stroke="#374151" stroke-width="1.5"/>
<text x="250" y="148" font-size="11.5" fill="#374151" text-anchor="middle">低水位 99（数组最小值）</text>
<text x="640" y="148" font-size="11.5" fill="#374151" text-anchor="middle">高水位 104（最大已分配 ID + 1）</text>
<text x="878" y="148" font-size="11.5" fill="#6b7280" text-anchor="end">trx_id</text>

<rect x="117" y="160" width="56" height="38" rx="5" fill="#d1fae5" stroke="#10b981"/>
<text x="145" y="176" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">90</text>
<text x="145" y="191" font-size="10.5" fill="#065f46" text-anchor="middle">已提交</text>
<rect x="262" y="160" width="56" height="38" rx="5" fill="#fee2e2" stroke="#ef4444"/>
<text x="290" y="176" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="bold">99</text>
<text x="290" y="191" font-size="10.5" fill="#991b1b" text-anchor="middle">活跃</text>
<rect x="332" y="160" width="56" height="38" rx="5" fill="#d1fae5" stroke="#10b981"/>
<text x="360" y="176" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">100</text>
<text x="360" y="191" font-size="10.5" fill="#065f46" text-anchor="middle">自己</text>
<rect x="402" y="160" width="56" height="38" rx="5" fill="#d1fae5" stroke="#10b981"/>
<text x="430" y="176" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">101</text>
<text x="430" y="191" font-size="10.5" fill="#065f46" text-anchor="middle">已提交</text>
<rect x="472" y="160" width="56" height="38" rx="5" fill="#fee2e2" stroke="#ef4444"/>
<text x="500" y="176" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="bold">102</text>
<text x="500" y="191" font-size="10.5" fill="#991b1b" text-anchor="middle">活跃</text>
<rect x="542" y="160" width="56" height="38" rx="5" fill="#d1fae5" stroke="#10b981"/>
<text x="570" y="176" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">103</text>
<text x="570" y="191" font-size="10.5" fill="#065f46" text-anchor="middle">已提交</text>
<rect x="727" y="160" width="56" height="38" rx="5" fill="#fee2e2" stroke="#ef4444"/>
<text x="755" y="176" font-size="12" fill="#991b1b" text-anchor="middle" font-weight="bold">105</text>
<text x="755" y="191" font-size="10.5" fill="#991b1b" text-anchor="middle">将来启动</text>
<text x="876" y="214" font-size="11" fill="#6b7280" text-anchor="end">绿底可见 · 红底不可见</text>

<line x1="24" y1="228" x2="876" y2="228" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="24" y="254" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">判断一个版本是否可见</text>

<rect x="24" y="272" width="124" height="56" rx="6" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="86" y="296" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="bold">取到一个版本</text>
<text x="86" y="315" font-size="11.5" fill="#6b7280" text-anchor="middle">读它的 row trx_id</text>
<line x1="148" y1="300" x2="174" y2="300" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>

<rect x="176" y="272" width="120" height="56" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="236" y="296" font-size="12.5" fill="#1e3a8a" text-anchor="middle">等于自己的</text>
<text x="236" y="315" font-size="12.5" fill="#1e3a8a" text-anchor="middle">事务 ID？</text>
<line x1="296" y1="300" x2="322" y2="300" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="309" y="292" font-size="11" fill="#6b7280" text-anchor="middle">否</text>

<rect x="324" y="272" width="120" height="56" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="384" y="305" font-size="12.5" fill="#1e3a8a" text-anchor="middle">小于低水位？</text>
<line x1="444" y1="300" x2="470" y2="300" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="457" y="292" font-size="11" fill="#6b7280" text-anchor="middle">否</text>

<rect x="472" y="272" width="120" height="56" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="532" y="296" font-size="12.5" fill="#1e3a8a" text-anchor="middle">大于等于</text>
<text x="532" y="315" font-size="12.5" fill="#1e3a8a" text-anchor="middle">高水位？</text>
<line x1="592" y1="300" x2="618" y2="300" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="605" y="292" font-size="11" fill="#6b7280" text-anchor="middle">否</text>

<rect x="620" y="272" width="120" height="56" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="680" y="296" font-size="12.5" fill="#1e3a8a" text-anchor="middle">在活跃事务</text>
<text x="680" y="315" font-size="12.5" fill="#1e3a8a" text-anchor="middle">数组里？</text>
<line x1="740" y1="300" x2="766" y2="300" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="753" y="292" font-size="11" fill="#6b7280" text-anchor="middle">否</text>

<rect x="768" y="272" width="108" height="56" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="822" y="296" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">可见</text>
<text x="822" y="315" font-size="11" fill="#065f46" text-anchor="middle">建视图时已提交</text>

<line x1="236" y1="328" x2="236" y2="366" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="243" y="351" font-size="11" fill="#2563eb" text-anchor="start">是</text>
<line x1="384" y1="328" x2="384" y2="366" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="391" y="351" font-size="11" fill="#2563eb" text-anchor="start">是</text>
<line x1="532" y1="328" x2="532" y2="366" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="539" y="351" font-size="11" fill="#2563eb" text-anchor="start">是</text>
<line x1="680" y1="328" x2="680" y2="366" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="687" y="351" font-size="11" fill="#2563eb" text-anchor="start">是</text>

<rect x="176" y="368" width="120" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="236" y="387" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">可见</text>
<text x="236" y="404" font-size="11" fill="#065f46" text-anchor="middle">自己的修改</text>
<rect x="324" y="368" width="120" height="44" rx="6" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="384" y="387" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">可见</text>
<text x="384" y="404" font-size="11" fill="#065f46" text-anchor="middle">建视图前已提交</text>
<rect x="472" y="368" width="120" height="44" rx="6" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="532" y="387" font-size="12.5" fill="#991b1b" text-anchor="middle" font-weight="bold">不可见</text>
<text x="532" y="404" font-size="11" fill="#991b1b" text-anchor="middle">建视图后才启动</text>
<rect x="620" y="368" width="120" height="44" rx="6" fill="#fee2e2" stroke="#ef4444" stroke-width="1.2"/>
<text x="680" y="387" font-size="12.5" fill="#991b1b" text-anchor="middle" font-weight="bold">不可见</text>
<text x="680" y="404" font-size="11" fill="#991b1b" text-anchor="middle">建视图时还没提交</text>

<line x1="532" y1="412" x2="532" y2="442" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<line x1="680" y1="412" x2="680" y2="442" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="24" y="444" width="716" height="40" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="400" y="469" font-size="12.5" fill="#92400e" text-anchor="middle">不可见：沿 DB_ROLL_PTR 用 undo 算出上一个版本，回到第一步重新判断</text>
<line x1="86" y1="444" x2="86" y2="330" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>

<text x="24" y="516" font-size="12" fill="#6b7280" text-anchor="start">可见就返回这个版本的数据；整条链都不可见，说明这一行是视图建立后才插入的，对这个视图来说不存在。</text>
</svg>


|步骤|条件（trx_id 指这个版本的 row trx_id）|结论|为什么|
|---|---|---|---|
|1|trx_id 等于创建者自己的 ID|可见|自己的修改总能看到|
|2|trx_id 小于低水位|可见|生成它的事务在建视图前就提交了|
|3|trx_id 大于等于高水位|不可见|生成它的事务在建视图之后才启动|
|4|在两个水位之间，且在活跃事务数组里|不可见|建视图时生成它的事务还没提交|
|5|在两个水位之间，不在活跃事务数组里|可见|ID 虽然比某个活跃事务大，但在建视图前已经提交，如图中的 101、103|
|6|第 3、4 步判为不可见时|沿 `DB_ROLL_PTR` 用 undo 算出上一个版本，回到第 1 步|直到找到可见的版本；整条链都不可见，说明这一行是建视图后才插入的，当作不存在|

一句话记法：除了自己的修改，只有建视图之前已经提交的版本可见；没提交的、建视图之后才提交的，都不可见。

### 3.5 推演：三个事务改同一行

**事务 A、B、C 先后修改同一行库存，最后 A 读到 1、B 读到 3，用版本链和可见性规则可以一步步推出来。**

沿用库存的例子：表 `t` 的 `k` 列是商品库存，初始两行；autocommit 是默认的 1，隔离级别是可重复读。

```sql
CREATE TABLE t (
  id INT PRIMARY KEY,
  k  INT
) ENGINE = InnoDB;
INSERT INTO t (id, k) VALUES (1, 1), (2, 2);
```

|时刻|事务 A|事务 B|事务 C|
|---|---|---|---|
|1|`start transaction with consistent snapshot;`|||
|2||`start transaction with consistent snapshot;`||
|3|||`update t set k = k + 1 where id = 1;`（自动提交）|
|4||`update t set k = k + 1 where id = 1;`||
|5||`select k from t where id = 1;` 得到 `3`||
|6|`select k from t where id = 1;` 得到 `1`|||
|7|`commit;`|||
|8||`commit;`||

推演前先定几个数：A、B、C 的事务 ID 分别是 100、101、102；A 开始前只有事务 99 还没提交；`(1,1)` 这个版本的 row trx_id 是 90。这里按“事务启动就分到 ID”来推演，实际上事务要到第一次修改数据才分配 ID（见第 5 章），推出的结果一样。

**第一步：A、B 的读视图。**

|事务|活跃事务数组|低水位|高水位|
|---|---|---|---|
|A（时刻 1 建）|`[99, 100]`|99|101|
|B（时刻 2 建）|`[99, 100, 101]`|99|102|

**第二步：版本链怎么长出来。**

```
时刻 3 之后（C 已提交）：
  (1,2) trx_id=102  ──undo──▶  (1,1) trx_id=90

时刻 4 之后（B 未提交，但 (1,3) 已经是当前版本）：
  (1,3) trx_id=101  ──undo──▶  (1,2) trx_id=102  ──undo──▶  (1,1) trx_id=90
```

**第三步：A 在时刻 6 读 id = 1。**

|读到的版本|row trx_id|和 A 的视图比较|结论|
|---|---|---|---|
|`(1,3)`|101|大于等于高水位 101|不可见，沿 undo 往回|
|`(1,2)`|102|大于等于高水位 101|不可见，再往回|
|`(1,1)`|90|小于低水位 99|可见，返回 `k = 1`|

之后无论别人怎么改，新版本的 trx_id 要么在 A 的数组里，要么大于等于高水位，对 A 都不可见，A 看到的数据始终是静态的。InnoDB 不拷贝任何数据就能瞬间建好这个快照，靠的就是多版本加读视图。

**第四步：B 在时刻 5 读 id = 1。** 当前版本 `(1,3)` 的 trx_id 是 101，就是 B 自己，按第 1 条规则可见，B 读到 `k = 3`。

**为什么 B 读到 3，而不是 2？** 按 B 的视图，C 的事务 ID 102 大于等于 B 的高水位 102，`(1,2)` 对 B 不可见。如果 B 的 `update` 也按视图去读，就会在 `(1,1)` 上加 1 得到 2，C 刚提交的修改就丢了。所以 `update` 不走快照读，而是读当前最新的 `(1,2)`，在它上面加 1 得到 `(1,3)`，这就是下一节的当前读。

### 3.6 快照读与当前读

**普通 `select` 是快照读，按读视图找可见版本、不加锁；`update`、`delete`、`insert` 和加锁的 `select` 是当前读，读最新版本并加锁。可重复读就是“快照读 + 更新时的当前读”。**

|读法|哪些语句|读哪个版本|加不加锁|例子（3.5 的时序）|
|---|---|---|---|---|
|**快照读**（一致性非锁定读，consistent nonlocking read）|读提交、可重复读下的普通 `select`|读视图可见的版本|不加锁，别人正在改的行也不用等|A 在时刻 6 读到 `1`|
|**当前读**（锁定读，locking read）|`select ... lock in share mode`（加读锁）、`select ... for update`（加写锁）、`update`、`delete`、`insert`|最新版本|加锁，锁到事务结束才释放|B 的 `update` 基于 `(1,2)` 算出 `(1,3)`；A 若改用 `select ... for update` 查，会被 B 的写锁挡住，等 B 提交后读到 `3`|

- **当前读遇到行锁就要等。** 把事务 C 改成更新后先不提交：`(1,2)` 已经生成，但 C 还持有 id = 1 的写锁；B 的 `update` 要当前读并加写锁，只能等 C 提交。快照读、当前读和行锁就这样串了起来，两阶段锁协议和锁等待见[《MySQL锁详解》](5%20MySQL锁详解)。
- 8.0 起 `lock in share mode` 也可以写成 `for share`，并新增 `NOWAIT`、`SKIP LOCKED` 选项。

**同一个事务里混用两种读，会看到看似矛盾的结果：**

|现象|时序|原因|
|---|---|---|
|**快照读之后的当前读出现幻读**|A 用普通 `select` 查“库存为 0 的商品”得到 1 件；B 插入一件库存为 0 的商品并提交；A 再用 `select ... for update` 查同一条件，得到 2 件|快照读看不到 B 的插入；当前读读最新数据，next-key lock 只能挡住加锁之后的插入，挡不住加锁之前已经提交的|
|**更新“改不掉”**|A 先查询建好视图，看到 `(1,1)`、`(2,2)`；B 把两行的 k 都加 4 并提交；A 执行 `update t set k = 0 where id = k`，影响 0 行；A 再查询，看到的仍是 `(1,1)`、`(2,2)`|`update` 是当前读，最新版本里已经没有 id 等于 k 的行；之后的查询是快照读，还在看旧版本|

第二种情况在业务里很常见：用 version 字段做乐观锁（`update ... where id = ? and version = ?`）时，要看影响行数是不是预期值来判断更新是否成功，失败就结束事务、重新查询再更新，细节见[《MySQL锁详解》](5%20MySQL锁详解)。

### 3.7 RC 与 RR：读视图的创建时机

**读提交和可重复读用的是同一套版本链和可见性规则，区别只在读视图什么时候建：可重复读只认视图建立前（通常是事务里第一次快照读）已提交的数据，读提交只认这条语句开始前已提交的数据。**

把 3.5 的例子换到读提交下，A 在时刻 6 的查询会重新建一个读视图：

|隔离级别|A 在时刻 6 用的读视图|A 读到|原因|
|---|---|---|---|
|**可重复读**|时刻 1 建的：数组 `[99, 100]`，高水位 101|`1`|B、C 都在视图建好之后才启动|
|**读提交**|时刻 6 新建的：数组 `[99, 100, 101]`，高水位 103|`2`|`(1,3)` 的 101 在数组里，没提交，不可见；`(1,2)` 的 102 不在数组里，已提交，可见|

B 在两种级别下都读到 `3`，因为那是它自己改的。读提交下 `start transaction with consistent snapshot` 没有意义，等同于普通的 `start transaction`。当前读在两个级别下都一样：读最新的已提交版本，遇到别人没提交的修改就等锁。

## 4 事务的启动与长事务

**`begin` 并不是事务的起点，之后第一条操作 InnoDB 表的语句才真正启动事务；autocommit 和隐式提交决定事务在哪里结束；事务拖得越久，占着的 undo 和锁越多，所以要监控长事务、把大事务拆小。**

### 4.1 启动方式

**显式事务用 `begin` 或 `start transaction` 开启，用 `commit` 或 `rollback` 结束；不显式开启时，autocommit 决定每条语句是否单独成为一个事务。**

|写法|事务从哪里开始|到哪里结束|例子|
|---|---|---|---|
|`begin` / `start transaction`|之后第一条操作 InnoDB 表的语句|`commit` / `rollback`，或被隐式提交|转账：`begin;` 扣款、入账两条 `update`，`commit;`|
|`start transaction with consistent snapshot`|执行这条语句时，同时建好读视图，效果等于 `start transaction` 后马上查一次任意 InnoDB 表|同上|3.5 里的事务 A、B|
|`autocommit=1`（默认），不写 `begin`|每条语句自成一个事务|语句执行完自动提交|3.5 里的事务 C|
|`set autocommit=0`|执行第一条语句时，哪怕只是 `select`|显式 `commit` / `rollback`，或断开连接|有的框架连上就执行 `set autocommit=0`，配合长连接，一条 `select` 就开出一个迟迟不提交的长事务|

- `begin` 是 `start transaction` 的别名。`start transaction` 是标准写法，还能带 `with consistent snapshot`、`read only` 这些修饰，`begin` 不能；存储过程、触发器里的 `begin` 会被当成 `begin ... end` 语句块，在那里只能用 `start transaction` 开事务。
- **总是 `set autocommit=1`，需要事务时显式开启。** 嫌每个事务多一次 `begin` 的交互，可以用 `commit work and chain`：提交当前事务的同时开启下一个，隔离级别和访问模式不变，程序也能清楚地知道每条语句是不是在事务里。`completion_type` 变量能改变 `commit work` 的默认行为：取 1 时等于 `commit and chain`，取 2 时等于 `commit and release`（提交后断开连接）。
- **先弄清所用驱动的默认行为。** MySQL C API 默认自动提交，Python 的 MySQLdb 会自动执行 `set autocommit=0`。用 `start transaction` 显式开启的事务，`commit` 或 `rollback` 之后 autocommit 会恢复成原来的值。

### 4.2 提交、回滚与隐式提交

**一条语句出错只撤销它自己，事务不会结束；回滚到保存点也不结束事务；DDL 这类语句则会在执行前先把当前事务提交掉。**

|情形|结果|例子|
|---|---|---|
|**事务里一条语句出错**|只回滚这一条（语句级原子性），之前成功的语句保留，事务仍在进行，要自己决定提交还是回滚|`begin;` 插入 id = 1 成功，再插入 id = 1 报主键冲突，表里仍有 id = 1 这行|
|**autocommit 下单条语句出错**|整条语句回滚，已经改了的部分也撤销|一条 `update` 改到一半出错，已改的行全部恢复|
|**`rollback to savepoint`**|撤销保存点之后的修改，事务仍在进行，最后还要 `commit` 或 `rollback`|两条 `update` 后建保存点 `sp1`，接着的 `delete` 出错，`rollback to savepoint sp1` 只撤销 `delete`|
|**执行会隐式提交的语句**|执行前先提交当前事务，多数执行后还会再提交一次，让这条语句自成一个事务|`begin;` 删一批订单，接着 `alter table` 加列，再 `rollback`，删掉的订单回不来|

保存点用 `savepoint sp1` 建立、`release savepoint sp1` 删除，一个事务里可以有多个；它只在事务运行期间有效，崩溃恢复后不复存在。

会隐式提交的语句主要是这几类：

|类别|语句|
|---|---|
|**DDL**|建、改、删表、索引、视图等（`create`、`alter`、`drop`），`rename table`、`truncate table`；`create temporary table`、`drop temporary table` 除外|
|**修改 mysql 系统库的语句**|`create user`、`drop user`、`grant`、`revoke`、`set password` 等|
|**事务控制和锁表语句**|`begin`、`start transaction`、`lock tables`、`unlock tables`，以及原来不是 1 时的 `set autocommit = 1`|
|**管理语句**|`analyze table`、`check table`、`optimize table`、`repair table`、`flush` 等|

- **事务不能嵌套。** 在事务里再执行一次 `begin`，前一个事务会先被提交。
- **`truncate table` 回滚不了。** 它是 DDL，`begin; truncate table t; rollback;` 之后表仍是空的。
- 8.0 起 DDL 本身是原子的，要么完整生效、要么整体回滚，但执行前照样会隐式提交当前事务。

### 4.3 长事务的危害

**长事务如果一直持有旧视图，它可能用到的 undo 记录就必须保留，从而推迟清理、占用存储空间；它加的锁也要到提交才释放，快照读和出错回滚都越来越慢。**

|危害|为什么|例子|
|---|---|---|
|**undo 清理不了，占用空间**|只要系统里还有比某条回滚记录更早的读视图，这条记录就不能删；只做普通查询的长事务也一样会拖住|undo 默认放在系统表空间 ibdata1 时，长事务撑大的文件提交后也缩不回去；有个库数据只有 20 GB，回滚段却有 200 GB，最后只能重建整个库|
|**长期占锁**|当前读和更新加的行锁到事务结束才释放，别的事务改这些行只能排队，严重时拖垮整个库|一个扣了库存却迟迟不提交的事务，挡住这件商品后面所有的下单|
|**快照读越来越慢**|读视图越旧，要沿版本链回溯的 undo 越多|A 用 `with consistent snapshot` 启动后，B 对 id = 1 更新 100 万次；A 普通查询 id = 1 要执行 100 万次 undo，耗时 800 ms，而加 `lock in share mode` 的当前读只要 0.2 ms|
|**出错的代价大**|中途失败要回滚已做的全部修改，回滚可能比执行还久，重来的代价更难接受|给 1 亿个账户计息的一条 `update` 要跑几个小时，跑到一半出错就前功尽弃|

undo 怎么被 purge 清理、长事务为什么让 undo 越积越多，见[《MySQL日志》](2%20MySQL日志)。

### 4.4 监控与治理

**用 `information_schema.innodb_trx` 找出运行太久的事务；应用端去掉不必要的事务，数据库端设报警和超时，确实很大的事务拆成小批量。**

```sql
-- 找出持续时间超过 60 秒的事务
SELECT trx_id, trx_state, trx_started, trx_mysql_thread_id, trx_query
FROM information_schema.innodb_trx
WHERE TIME_TO_SEC(TIMEDIFF(NOW(), trx_started)) > 60;
```

|列|含义|
|---|---|
|`trx_id`|事务 ID；只读事务显示的是临时算出的大数（见 5.2）|
|`trx_state`|`RUNNING`、`LOCK WAIT` 等|
|`trx_started`|事务开始的时间|
|`trx_mysql_thread_id`|对应 `show processlist` 里的线程 ID；要结束这个事务就 `kill` 这个线程，`kill query` 只停当前语句，事务还在|
|`trx_query`|事务正在执行的语句|

|做法|在哪做|例子|
|---|---|---|
|**确认没有意外的 `autocommit=0`**|应用|测试环境打开 `general_log` 跑一遍业务，发现框架执行了 `set autocommit=0` 就改成 1|
|**去掉不必要的只读事务**|应用|几条 `select` 被 `begin` / `commit` 包起来的，去掉事务|
|**限制查询的最长执行时间**|应用|按业务预估设置 `max_execution_time`，防止一条语句跑太久|
|**监控 `innodb_trx`，超过阈值报警或 kill**|数据库|用上面的 SQL 定时检查，也可以用 Percona 的 `pt-kill`|
|**undo 放到独立的表空间**|数据库|把 `innodb_undo_tablespaces` 设成 2 或更大，大事务撑大回滚段后更容易清理|
|**大事务拆成小批量**|应用|计息的 `update` 每 10 万个账号一批、每批一个事务，进度记在一张进度表里；出错只回滚当前批，再从断点继续，还能看出完成了多少|
|**但不要逐行提交**|应用|插入 1 万行，每行一个事务要 1 分多钟，整个循环放进一个事务只要 0.63 秒，因为每次提交都要把 redo log 写一次盘|

8.0 起初始化实例时默认建两个 undo 表空间，undo 不再放在系统表空间，`innodb_undo_log_truncate` 默认开启；8.0.14 起还能用 `CREATE UNDO TABLESPACE` 在运行时增加 undo 表空间。

## 5 事务 ID

**trx_id 由 InnoDB 的全局计数器递增分配，而且只在事务第一次修改数据时才分配；只读事务不分配 trx_id，既缩小了活跃事务数组，也减少了申请 ID 的锁竞争。**

### 5.1 分配规则

**InnoDB 维护一个全局的 `max_trx_id`，读写事务申请 ID 时取它的当前值再加 1，所以 trx_id 按申请顺序递增，但不是逐个连续的。**

|问题|答案|例子|
|---|---|---|
|**什么时候分配**|事务第一次执行修改语句时；加了 `for update` 的查询也算，这个事务就不再是只读事务|`begin; select ...;` 时还没有 trx_id，接着执行 `insert` 才分到，例如 1289|
|**为什么不连续**|`update`、`delete` 除了事务本身，还要把旧数据标记删除、放进 purge 队列，这一步也会让 `max_trx_id` 加 1；InnoDB 的后台操作（如索引统计）也会启动内部事务|一个 `update` 事务至少让 `max_trx_id` 加 2|
|**在哪里看**|`information_schema.innodb_trx` 的 `trx_id` 列|`select trx_id, trx_mysql_thread_id from information_schema.innodb_trx;`|
|**和 Xid 有什么区别**|Xid 由 Server 层维护，用来在 redo log 和 binlog 之间对应同一个事务（见[《MySQL日志》](2%20MySQL日志)）；trx_id 是 InnoDB 自己的，用于可见性判断|Xid 的来源是内存变量，重启后从头计数；`max_trx_id` 会持久化，重启不清零|

### 5.2 只读事务不分配 trx_id

**还没修改过数据的事务就是只读事务，InnoDB 不给它分配 trx_id；`innodb_trx` 里只读事务显示的大数是查询时临时算出来的。**

这个大数的算法是：把事务对象在内存里的指针地址转成整数，再加上 2^48。同一个只读事务执行期间指针不变，所以多次查到的值一样；并发的只读事务指针不同，值也不同。加 2^48 是为了让它和读写事务的 ID 明显区分开。

|好处|为什么|
|---|---|
|**活跃事务数组更小**|只读事务不改数据，不影响别人的可见性判断，建读视图时只需拷贝读写事务的 ID|
|**减少锁竞争**|普通 `select` 也对应一个只读事务，不申请 ID，就不用和别的事务抢分配 ID 的锁|
|**trx_id 涨得更慢**|只有真正改数据的事务才消耗 ID，下一节的回绕来得更晚|

事务确定只读时，可以用 `start transaction read only` 显式声明，让 InnoDB 在自己判断不出来时也做只读优化。

### 5.3 max_trx_id 用到头

**`max_trx_id` 会持久化、重启不清零，涨到 2^48 − 1 之后从 0 重新开始；回绕之后，已有的读视图会把新事务没提交的修改当成早已提交，出现脏读。**

- **上限从哪来**：`DB_TRX_ID` 只有 6 字节，所以 trx_id 的上限是 2^48 − 1。
- **怎么出现脏读**：回绕前建好的读视图，低水位接近 2^48 − 1；回绕后新事务分到的 ID 从 0 开始，它没提交的版本 row trx_id 很小，按“小于低水位就可见”的规则，就被当成已提交的数据读到了。
- **要多久**：按每秒 50 万个事务持续运行，大约 17.8 年用完。这是 InnoDB 的一个 bug，实例只要跑得足够久，就一定会遇到。

## 6 分布式事务

**一次操作要改多个数据库时，本地事务管不住；XA 用两阶段提交让各库要么都提交、要么都回滚，MySQL 在其中只当资源管理器；XA 阻塞、代价大，业务上更常用 TCC、Saga 这类追求最终一致的方案。**

### 6.1 XA 与两阶段提交

**XA 是 X/Open 定义的分布式事务规范，把参与者分成应用、资源管理器、事务管理器三个角色，由事务管理器分两个阶段协调：先让所有分支准备好，都答应了再一起提交。**

例子：账户 A 在上海的库、账户 B 在北京的库，A 向 B 转账 100 元。两个库各执行一条 `update`，任何一边单独提交或回滚，都会出现扣了钱没到账，或者没扣钱却到账。

|角色|职责|在 MySQL 里是谁|转账例子|
|---|---|---|---|
|**应用程序（AP，Application Program）**|定义事务边界，指定全局事务里要做哪些操作|业务程序|转账服务|
|**资源管理器（RM，Resource Manager）**|管理一份事务资源，能提交或回滚自己那个分支|MySQL 服务器|上海库、北京库|
|**事务管理器（TM，Transaction Manager）**|分配全局事务 ID，和所有 RM 通信，协调它们提交或回滚|连接 MySQL 的客户端，如 Java 里的 JTA 实现|转账服务里的 XA 事务管理器|

|阶段|TM 做什么|RM 做什么|转账例子|
|---|---|---|---|
|**第一阶段：准备（prepare）**|让所有分支准备提交|执行分支里的操作，把修改记到持久存储上但不提交，回答能不能提交|上海库扣 100、北京库加 100，都回答“能”|
|**第二阶段：提交或回滚**|所有分支都能提交就通知提交，任何一个不能就通知全部回滚|按指令提交或回滚，释放资源|两库都提交；北京库准备失败的话，两库都回滚|

只有一个分支时，TM 可以让它准备和提交一步完成，即一阶段提交。

|两阶段提交的问题|原因|转账例子|
|---|---|---|
|**同步阻塞**|从准备到收到第二阶段的指令，分支一直持有锁和资源|账户 A、B 上的其他事务都要等|
|**协调者单点**|TM 在第一阶段之后挂掉，RM 停在准备状态，不知道该提交还是回滚|两个库都卡在准备状态，锁一直不释放|
|**数据不一致**|第二阶段只有部分 RM 收到提交指令|上海库扣了款，北京库还没入账|

MySQL 内部也用同样的两阶段提交，让 InnoDB 的 redo log 和 binlog 保持一致，这叫内部 XA，见[《MySQL日志》](2%20MySQL日志)。

### 6.2 MySQL 的外部 XA

**MySQL 用一组 `XA` 语句支持外部 XA，每个分支依次经过 ACTIVE、IDLE、PREPARED 三个状态；协调靠客户端，应用对读现象敏感时，隔离级别用可串行化。**

|语句|状态变化|说明|
|---|---|---|
|`XA START 'xid'`|开始 → ACTIVE|开启一个分支，之后执行分支里的 SQL|
|`XA END 'xid'`|ACTIVE → IDLE|分支的 SQL 执行完|
|`XA PREPARE 'xid'`|IDLE → PREPARED|第一阶段；`XA RECOVER` 能列出所有处于 PREPARED 的分支|
|`XA COMMIT 'xid'` / `XA ROLLBACK 'xid'`|PREPARED → 结束|第二阶段|
|`XA COMMIT 'xid' ONE PHASE`|IDLE → 结束|只有一个分支时，准备和提交一步完成|

上海库上的分支：

```sql
XA START 'transfer-1';
UPDATE account SET balance = balance - 100 WHERE name = 'A';
XA END 'transfer-1';
XA PREPARE 'transfer-1';
XA RECOVER;               -- 能看到 transfer-1 处于 PREPARED
XA COMMIT 'transfer-1';   -- 北京库的分支也 PREPARE 成功后才执行
```

- **多个库要由程序当 TM**：分别取两个库的 XA 连接，各自 start、执行 `update`、end，再依次 prepare，两边都返回成功才分别 commit。Java 里用 JTA 就能做到。
- **隔离级别**：可重复读对分布式事务可能不够，应用对读现象敏感时用可串行化。
- **外部 XA 比内部 XA 代价大**：网络延迟和任何一个参与者的故障，都会让所有参与者一起等。网络不稳定（比如跨广域网）、或者事务可能长时间不提交时，尽量不用外部 XA；可以先在本地写入，再通过队列用更小、更快的事务分发出去，或者用 MySQL 复制同步数据。

### 6.3 业务层的方案

**跨服务的事务多用 TCC、Saga、本地消息表这类方案：放弃强一致、追求最终一致，代价是业务要自己写补偿逻辑，并保证重试时幂等。**

|方案|做法|一致性|适合|例子|
|---|---|---|---|---|
|**XA**|数据库负责准备、提交和回滚|强一致|短事务、并发不高|跨库转账|
|**TCC**|Try 检查并预留资源，Confirm 真正执行，Cancel 释放预留|最终一致|链路短、有明确的资源可预留|转账先冻结 100 元，确认后再扣|
|**Saga**|拆成一串本地事务依次提交，某一步失败就按相反顺序执行补偿|最终一致，隔离性弱|链路长、步骤多|订单履约、旅行预订|
|**本地消息表**|消息和业务数据在同一个本地事务里写库，再由后台线程投递到消息队列|最终一致|后续动作可以异步完成|下单后通知库存服务扣减|
|**事务消息**|先发对消费者不可见的“半消息”，本地事务成功后再投递，提交指令丢了由消息队列回查|最终一致|用 RocketMQ 这类支持事务消息的队列|下单后通知库存服务扣减|

## 参考资料

1. 林晓斌，[《MySQL 实战 45 讲》](https://time.geekbang.org/column/intro/100020801)：《03 | 事务隔离：为什么你改了我还看不见？》、《08 | 事务到底是隔离的还是不隔离的？》、《14 | count(*)这么慢，我该怎么办？》、《19 | 为什么我只查一行的语句，也执行这么慢？》、《20 | 幻读是什么，幻读有什么问题？》、《45 | 自增id用完怎么办？》
2. JavaGuide，[《JavaGuide（Java 面试 & 后端通用知识体系）》](https://javaguide.cn/)：《MySQL常见面试题总结》、《MySQL三大日志(binlog、redo log和undo log)详解》、《MySQL事务隔离级别详解》、《InnoDB存储引擎对MVCC的实现》、《分布式事务解决方案详解：XA、AT、TCC、Saga、本地消息表与事务消息》
3. [MySQL 官方文档](https://dev.mysql.com/doc/)：8.0 参考手册《What Is New in MySQL 8.0》、《InnoDB Multi-Versioning》、《Transaction Isolation Levels》、《START TRANSACTION, COMMIT, and ROLLBACK Statements》、《Statements That Cause an Implicit Commit》、《XA Transactions》、《XA Transaction States》
4. 姜承尧，《MySQL 技术内幕：InnoDB 存储引擎（第 2 版）》
5. Baron Schwartz、Peter Zaitsev、Vadim Tkachenko，《高性能 MySQL（第 3 版）》
