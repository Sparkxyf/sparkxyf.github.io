---
{"dg-publish":true,"permalink":"/技术/基础/数据库/8 MySQL运维与故障处理/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 480" width="900" height="480" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="479" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="250" y="14" width="400" height="38" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="38" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">MySQL 运维与故障处理：出事了怎么办</text>
<rect x="20" y="66" width="860" height="124" rx="8" fill="#eff6ff" stroke="#bfdbfe" stroke-width="1.2"/>
<text x="82" y="122" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">数据丢了</text>
<text x="82" y="143" font-size="11.5" fill="#1e3a8a" text-anchor="middle">靠备份和 binlog 恢复</text>
<rect x="155" y="78" width="225" height="100" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="267.5" y="102" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">1 备份与恢复</text>
<text x="267.5" y="124" font-size="11.5" fill="#4b5563" text-anchor="middle">逻辑 / 物理 · 冷备 / 热备</text>
<text x="267.5" y="143" font-size="11.5" fill="#4b5563" text-anchor="middle">mysqldump · XtraBackup</text>
<text x="267.5" y="162" font-size="11.5" fill="#4b5563" text-anchor="middle">全量 + binlog 时间点恢复</text>
<rect x="399" y="78" width="225" height="100" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="511.5" y="102" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 误删数据</text>
<text x="511.5" y="124" font-size="11.5" fill="#4b5563" text-anchor="middle">误删行：Flashback</text>
<text x="511.5" y="143" font-size="11.5" fill="#4b5563" text-anchor="middle">误删表 / 库：临时库重放 binlog</text>
<text x="511.5" y="162" font-size="11.5" fill="#4b5563" text-anchor="middle">延迟复制备库 · 预防</text>
<rect x="643" y="78" width="225" height="100" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="755.5" y="102" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">3 复制表与数据同步</text>
<text x="755.5" y="124" font-size="11.5" fill="#4b5563" text-anchor="middle">mysqldump · outfile + load data</text>
<text x="755.5" y="143" font-size="11.5" fill="#4b5563" text-anchor="middle">可传输表空间：把表拷回主库</text>
<text x="755.5" y="162" font-size="11.5" fill="#4b5563" text-anchor="middle">binlog CDC 同步到 ES</text>
<line x1="380" y1="128" x2="397" y2="128" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="624" y1="128" x2="641" y2="128" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="20" y="204" width="860" height="124" rx="8" fill="#fffbeb" stroke="#fde68a" stroke-width="1.2"/>
<text x="82" y="260" font-size="13" fill="#92400e" text-anchor="middle" font-weight="bold">服务卡住了</text>
<text x="82" y="281" font-size="11.5" fill="#92400e" text-anchor="middle">先发现，再止血</text>
<rect x="155" y="216" width="225" height="100" rx="6" fill="#ffffff" stroke="#d97706" stroke-width="1.2" stroke-dasharray="5 3"/>
<text x="267.5" y="240" font-size="13" fill="#92400e" text-anchor="middle" font-weight="bold">发现（4.1）</text>
<text x="267.5" y="262" font-size="11.5" fill="#4b5563" text-anchor="middle">show processlist</text>
<text x="267.5" y="281" font-size="11.5" fill="#4b5563" text-anchor="middle">innodb_trx · 慢查询日志</text>
<text x="267.5" y="300" font-size="11.5" fill="#4b5563" text-anchor="middle">Sending to client · Killed</text>
<rect x="399" y="216" width="225" height="100" rx="6" fill="#ffffff" stroke="#d97706" stroke-width="1.2"/>
<text x="511.5" y="240" font-size="13" fill="#92400e" text-anchor="middle" font-weight="bold">4 线上应急</text>
<text x="511.5" y="262" font-size="11.5" fill="#4b5563" text-anchor="middle">短连接风暴：踢空闲连接</text>
<text x="511.5" y="281" font-size="11.5" fill="#4b5563" text-anchor="middle">慢查询：加索引 · 查询重写</text>
<text x="511.5" y="300" font-size="11.5" fill="#4b5563" text-anchor="middle">QPS 突增：删账号 · 改写语句</text>
<rect x="643" y="216" width="225" height="100" rx="6" fill="#ffffff" stroke="#d97706" stroke-width="1.2"/>
<text x="755.5" y="240" font-size="13" fill="#92400e" text-anchor="middle" font-weight="bold">5 kill 与大查询</text>
<text x="755.5" y="262" font-size="11.5" fill="#4b5563" text-anchor="middle">kill query / kill connection</text>
<text x="755.5" y="281" font-size="11.5" fill="#4b5563" text-anchor="middle">kill 不掉：走不到埋点、回滚慢</text>
<text x="755.5" y="300" font-size="11.5" fill="#4b5563" text-anchor="middle">边读边发 · net_buffer</text>
<line x1="380" y1="266" x2="397" y2="266" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<line x1="624" y1="266" x2="641" y2="266" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="20" y="342" width="860" height="124" rx="8" fill="#ecfdf5" stroke="#a7f3d0" stroke-width="1.2"/>
<text x="82" y="398" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">平时</text>
<text x="82" y="419" font-size="11.5" fill="#065f46" text-anchor="middle">权限和配置挡风险</text>
<rect x="155" y="354" width="350" height="100" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="330" y="378" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">6 权限管理</text>
<text x="330" y="400" font-size="11.5" fill="#4b5563" text-anchor="middle">权限表 ↔ 内存结构 · grant 立即生效</text>
<text x="330" y="419" font-size="11.5" fill="#4b5563" text-anchor="middle">只有直接改权限表才要 flush privileges</text>
<text x="330" y="438" font-size="11.5" fill="#4b5563" text-anchor="middle">账号分离：防误删，能单独停掉新功能</text>
<rect x="518" y="354" width="350" height="100" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="693" y="378" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">7 服务器配置与硬件</text>
<text x="693" y="400" font-size="11.5" fill="#4b5563" text-anchor="middle">缓冲池 · redo 容量 · 刷盘与 IO · 连接数</text>
<text x="693" y="419" font-size="11.5" fill="#4b5563" text-anchor="middle">8.0 / 8.4 的默认值变化</text>
<text x="693" y="438" font-size="11.5" fill="#4b5563" text-anchor="middle">内存 · SSD · RAID 10 + 电池保护的写缓存</text>
</svg>


|章节|说明|
|---|---|
|1 备份与恢复|全量备份加上连续的 binlog 才能把数据恢复到任意时间点；小库用 mysqldump，大库用 XtraBackup，没演练过的备份不算备份|
|2 误删数据|误删行用 Flashback 反转 binlog，误删表和库用全量加 binlog 在临时库恢复，延迟复制备库能把要追的日志缩到 N 秒以内|
|3 复制表与数据同步|mysqldump 和 `into outfile` 能过滤、能跨引擎，可传输表空间最快但只能整表拷；持续同步到 Elasticsearch 用 binlog 做增量|
|4 线上应急|短连接风暴、慢查询、QPS 突增的止血手段大多有损，先用代价小的，重启通常没用|
|5 kill 与大查询|kill 只是给线程打标记，线程走到检查点才退出；大查询边读边发不会打爆内存，真正的风险是拖成长事务|
|6 权限管理|grant、revoke 同时改权限表和内存，立即生效；只有直接用 DML 改权限表才需要 `flush privileges`|
|7 服务器配置与硬件|只需把缓冲池、redo、IO、连接数这几项配对；内存决定能缓存多少热数据，存储决定写入的上限|

## 1 备份与恢复

**备份是所有恢复手段的底座：全量备份加上连续的 binlog，才能把数据恢复到任意时间点；崩溃恢复和主备复制都代替不了它。**

全篇用同一个订单库做例子：一主一备（主库 A、备库 B），库 `shop` 里有订单表 `orders(id, user_id, amount, status, created_at)`（`id` 主键，`user_id` 普通索引）和订单明细表 `order_item(id, order_id, sku, qty)`；binlog 用 row 格式、`binlog_row_image=FULL`。每天 02:00 做一次全量备份，binlog 实时归档到另一台备份服务器。

### 1.1 先定恢复目标：RPO 与 RTO

**备份方案要从恢复倒推：先定最多能丢多少数据（RPO）、最长多久恢复（RTO），再决定备份方式、频率和 binlog 保留多久。**

先分清三件经常被混为一谈的事：

|机制|解决什么|防不住什么|例子|
|---|---|---|---|
|**崩溃恢复**（Crash Recovery）|进程崩溃、机器断电后，用 redo 和 undo 把引擎恢复到一致状态|已经提交的误操作，它只会把误操作“恢复”得更完整|主库断电重启，已提交的订单一条不少|
|**主备复制**|服务可用性：主库挂了切到备库|误操作经 binlog 同步到备库，复制越快，错误传得越快|`drop table order_item` 在 A 上执行成功，几毫秒后 B 上也没了|
|**备份恢复**|从历史副本还原，再重放 binlog|备份之后、还没归档的那一段 binlog|用 02:00 的全量加 binlog，把 `order_item` 恢复到误删前一刻|

判断一个方案是不是备份，就问一句：在主库上误执行 `drop database shop` 后，它能不能把数据找回来？复制和 RAID 都过不了这一关。

|目标|含义|决定什么|例子|
|---|---|---|---|
|**RPO**（Recovery Point Objective）|最多能接受丢失多长时间的数据|全量多久做一次，binlog 要不要实时归档|能接受丢 1 天，每天一次全量就够；订单、支付只能丢几分钟，binlog 必须实时归档到另一台机器|
|**RTO**（Recovery Time Objective）|最多能接受多长时间恢复服务|用逻辑备份还是物理备份，要不要延迟备库|几百 GB 的库要在 30 分钟内恢复，逻辑备份导不回来，只能用物理备份并定期演练|

- **实际 RPO 看最后一份可用的 binlog**：binlog 保留 30 天不等于 RPO 只有几秒。能恢复到哪一刻，取决于最后一份完整、可读、已经复制到独立故障域的 binlog：归档进程停过一小时，这一小时就补不回来。要监控“最新归档的 binlog 距今多久”。提交时不刷盘的配置（“双 1”之外）可能丢的最近事务，也要算进 RPO，刷盘参数见[《MySQL日志》](2%20MySQL日志)。
- **定目标前要回答的问题**：能丢多少数据而不造成严重后果；要恢复到什么粒度，是整个实例、一个库、一张表，还是某条语句之前；多久必须恢复，期间哪些功能可以降级；有没有法律法规要求。答案连同备份策略、恢复步骤写成文档。
- **不能只有一个人会恢复**：备份是日常任务，恢复往往发生在危急时刻，负责的人那时可能不在。

### 1.2 备份的分类

**按备份内容分逻辑备份和物理备份，按对服务的影响分冷备、温备和热备，按范围分全量、增量和差异；大库靠物理备份，小库和迁移用逻辑备份，最好两种定期混用。**

|对比项|**逻辑备份**（Logical Backup）|**物理备份**（Physical Backup）|
|---|---|---|
|**备份什么**|导出成 SQL 语句或分隔符文本|复制数据文件和日志文件|
|**工具**|`mysqldump`、`select ... into outfile`、MySQL Shell 的 `util.dumpInstance()`（多线程导出）|XtraBackup、MySQL Enterprise Backup、停库复制、文件系统快照|
|**备份开销**|服务器要读数据、经协议发出，耗 CPU|只是复制文件|
|**恢复速度**|慢：要重新执行 SQL、写数据、重建索引，时间难以预估|快：文件放回去即可，大表放不进内存时至少快一个数量级|
|**体积**|整数写成文本，4 字节可能变成 12 个字符；但不含空闲页和索引，往往反而更小|表空间里还有空闲页、undo、插入缓冲，通常更大|
|**灵活性**|能 grep、能改，能按 `where` 只导部分行，能跨版本、跨引擎|不能过滤；跨平台、跨版本要注意文件名大小写、浮点格式|
|**适合**|小库、单表导出、跨环境迁移、需要查看或手改备份|大库、恢复窗口短、主要是 InnoDB 表|
|**例子**|把 `orders` 里 2025 年以前的订单导出到归档库|每晚对整个 `shop` 实例做一次 XtraBackup|

逻辑备份还有一个物理备份没有的好处：磁盘有坏块时，直接复制文件会得到一份坏备份，但只要内存里的数据完好，仍可能导出可靠的逻辑备份。所以需要长期保留或满足合规要求的备份，隔一段时间做一次逻辑备份。常见的混合做法是：用物理备份启动一个实例、检查所有表，再从这个实例导出逻辑备份，生产库不用承担导出的负担。

|类型|备份时数据库在做什么|一致性靠什么|例子|
|---|---|---|---|
|**冷备**（Cold Backup）|停库|停了就没有写入|关掉 mysqld，复制整个数据目录和 `my.cnf`|
|**温备**（Warm Backup）|运行，但加锁挡住写入|全局读锁或表锁|`mysqldump --lock-all-tables`，备份期间 `orders` 只能读|
|**热备**（Hot Backup）|运行，基本不阻塞读写|InnoDB 的 MVCC，或复制期间的 redo|`mysqldump --single-transaction`、XtraBackup|

“热备”这个词各家理解不一，有的工具名字叫热备，实际会长时间加锁。选工具时直接问：备份期间哪些操作会被挡住，挡多久。

冷备最简单：停库后复制共享表空间、各表的 `.ibd`、redo 文件和表结构文件，再带上 `my.cnf`。常见的失误是漏了共享表空间或 redo，备份根本起不来；或者磁盘满了备份失败，脚本却没有校验。它的优点是恢复快（不执行 SQL、不建索引），缺点是要停机，而且文件比逻辑备份大。

|范围|备份什么|例子（周日 02:00 全量）|恢复时需要|
|---|---|---|---|
|**全量备份**|整个实例|周日的完整备份|这一份|
|**差异备份**|上一次全量之后的全部变化|周二备份周日以来的变化|全量 + 最近一次差异|
|**增量备份**|上一次任意备份之后的变化|周二只备份周一以来的变化|全量 + 之后每一次增量，按顺序|
|**binlog 备份**|连续的二进制日志|实时归档 `binlog.000120`、`binlog.000121`……|全量 + 从全量位点起的所有 binlog|

增量备份省空间，但把恢复变成了一条链：链上任何一份坏了，后面的全都用不上。能做全量就做全量，至少每周一次，没人想用一个月的增量去恢复。

8.0 起没有 `.frm` 文件，表结构存进数据字典（数据目录下的 `mysql.ibd`），每个 `.ibd` 自带一份 SDI 元数据；undo 默认放在两个独立的 undo 表空间，8.0.30 起 redo 放在 `#innodb_redo` 目录，冷备按整个数据目录复制最省事。

### 1.3 mysqldump：用一致性视图导出同一时间点

**`mysqldump --single-transaction` 在导出前开启一个可重复读事务，所有表都从同一个一致性视图里读，所以 InnoDB 表不用锁表也能导出同一时刻的数据。**

**为什么备份要在同一时间点？** 假设 mysqldump 先导出 `orders`，这时有用户下了一单，订单和明细在一个事务里一起提交，接着再导出 `order_item`。备份里就有这单的明细，却没有这单本身，两张表不在同一个逻辑时间点上，恢复出来的库是坏的。

|做法|怎么保证一致|代价|适用|
|---|---|---|---|
|**全局读锁**（FTWRL）|`flush tables with read lock` 让整个实例只读，导完再解锁|在主库上做，备份期间业务写不进去；在备库上做，备库停止应用 binlog，主备延迟|库里有 MyISAM 这类不支持事务的表|
|**`--single-transaction`**|导出前执行 `START TRANSACTION WITH CONSISTENT SNAPSHOT`，整个导出读同一个一致性视图|一个很长的事务；期间不能有 DDL|全部是 InnoDB 表|

一致性视图就是 MVCC 的读视图：视图建立之后别的事务再提交的修改，对它都不可见，见[《MySQL事务》](4%20MySQL事务)。FTWRL 是全局锁，加上之后增删改、DDL 和更新类事务的提交都会被挡住，见[《MySQL锁详解》](5%20MySQL锁详解)。另外要注意，加 `--source-data=2` 记录 binlog 位点时，mysqldump 开头仍会短暂执行一次 FTWRL，让快照和位点对齐，所以准确的说法是“不长期阻塞写入”，而不是“完全无锁”。

mysqldump 对每张表发出的关键语句如下：

|步骤|语句|作用|
|---|---|---|
|Q1|`SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ`|确保是可重复读|
|Q2|`START TRANSACTION WITH CONSISTENT SNAPSHOT`|语句执行完就拿到一致性视图|
|Q3|`SAVEPOINT sp`|设一个保存点|
|Q4|`SHOW CREATE TABLE orders`|取表结构|
|Q5|`SELECT * FROM orders`|导数据|
|Q6|`ROLLBACK TO SAVEPOINT sp`|释放 `orders` 的 MDL 读锁，接着导下一张表|

一致性视图隔离不了 DDL。DDL 在 Q4 之后、Q5 之前到达，Q5 会报 `Table definition has changed, please retry transaction`，备份直接失败；在 Q5 执行期间到达，DDL 被 mysqldump 持有的 MDL 读锁挡住，在备库上就表现为主备延迟。所以备份窗口里不要安排 DDL。

生产上常用的写法：

```bash
mysqldump --all-databases --single-transaction --routines --events --triggers \
  --source-data=2 | gzip > /backup/full_20261211_0200.sql.gz
```

|选项|作用|不加会怎样|
|---|---|---|
|`--single-transaction`|用一致性视图导出 InnoDB 表|按库锁表，备份期间只能读|
|`--source-data=2`（旧名 `--master-data`）|把 binlog 文件名和位置以注释写进 dump 开头|不知道从哪个位点重放 binlog，做不了时间点恢复|
|`--routines`、`--events`|导出存储过程、函数和事件|这些对象不会随 `--all-databases` 自动导出|
|`--triggers`|导出触发器|默认就导出|
|`--databases shop`|只备一个库时，把 `CREATE DATABASE` 和 `USE` 写进 dump|dump 里没有建库语句，恢复时要自己指定库名|
|`--set-gtid-purged=OFF`|不写 `SET @@GLOBAL.gtid_purged`|导进测试库或已有 GTID 历史的实例时可能出错；新建复制节点时反而要保留|
|`--hex-blob`|二进制列导成十六进制|文本里出现不可见字符|

几个常见的坑：备份账号权限不够，视图、存储过程、事件没导全；没记录 binlog 位点，后面做不了时间点恢复；`--source-data` 记的是整个实例的位点，只恢复一个库时要考虑跨库事务，不能把整个实例的 binlog 原样回放。

还原逻辑备份时：

- **关掉本会话的 binlog**：`set sql_log_bin = 0` 后再 `source`，除非需要把还原操作复制到备库；导入巨大的文件本来就贵，再写一遍 binlog 是额外开销。
- **分块提交**：不要在一个事务里往 InnoDB 加载 100GB，巨大的回滚段会出问题。
- **压缩文件不用先解压**：`gunzip -c full.sql.gz | mysql` 一步完成。
- **隔离**：在临时实例上还原，做法见 1.5。

mysqldump 的根本限制是恢复慢：单线程，恢复时要重新执行每条 SQL、重建索引。数据量变大后，几个小时做完的备份，可能要几天甚至几周才能导回去，这时就该换物理备份。

8.0.21 起，给新实例导数据时可以用 `ALTER INSTANCE DISABLE INNODB REDO_LOG` 临时关闭 redo 加快导入，导完再打开。

### 1.4 XtraBackup：复制数据文件的同时复制 redo

**XtraBackup 在复制表空间文件的同时，持续复制这段时间新写入的 redo；复制下来的数据页各自停在不同时刻，prepare 阶段用崩溃恢复的逻辑把 redo 应用上去，得到一份停在备份结束时刻的一致备份。**

**为什么不能直接 `cp` 数据文件？** 复制期间数据文件还在被改：先复制的 `ibdata1` 是 02:00 的样子，后复制的 `orders.ibd` 是 02:40 的样子，一个页甚至可能在复制到一半时被刷新。单靠这些文件拼不出任何一个时刻的完整状态，缺的就是这段时间的 redo。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 460" width="900" height="460" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="459" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="24" y="34" font-size="15" fill="#1f2937" font-weight="bold">XtraBackup：复制数据文件的同时复制 redo</text>
<text x="24" y="56" font-size="11.5" fill="#6b7280">LSN 数值为示意</text>
<text x="24" y="88" font-size="12.5" fill="#374151" font-weight="bold">备份阶段</text>
<text x="170" y="94" font-size="11" fill="#1e3a8a" font-weight="bold">t0：记下起点 LSN 1000</text>
<text x="820" y="94" font-size="11" fill="#1e3a8a" text-anchor="end" font-weight="bold">t1：记下终点 LSN 1800 和 binlog 位点</text>
<line x1="170" y1="98" x2="170" y2="182" stroke="#2563eb" stroke-width="1.5" stroke-dasharray="4 3"/>
<line x1="820" y1="98" x2="820" y2="182" stroke="#2563eb" stroke-width="1.5" stroke-dasharray="4 3"/>
<text x="24" y="119" font-size="12" fill="#374151">redo 日志</text>
<rect x="170" y="104" width="650" height="26" rx="4" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="495" y="121.5" font-size="11.5" fill="#92400e" text-anchor="middle">后台线程追踪 redo 尾部，持续复制新写入的 redo：LSN 1000 → 1800</text>
<text x="24" y="165" font-size="12" fill="#374151">数据文件</text>
<rect x="170" y="148" width="120" height="28" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="230" y="166.5" font-size="11.5" fill="#1e3a8a" text-anchor="middle">ibdata1</text>
<rect x="290" y="148" width="270" height="28" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="425" y="166.5" font-size="11.5" fill="#1e3a8a" text-anchor="middle">orders.ibd</text>
<rect x="560" y="148" width="150" height="28" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="635" y="166.5" font-size="11.5" fill="#1e3a8a" text-anchor="middle">order_item.ibd</text>
<rect x="710" y="148" width="110" height="28" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2"/>
<text x="765" y="166.5" font-size="11" fill="#374151" text-anchor="middle">非 InnoDB（加锁）</text>
<text x="495" y="200" font-size="11.5" fill="#4b5563" text-anchor="middle">不加锁逐个复制，业务照常读写；每个文件停在复制它的那一刻，彼此对不齐</text>
<line x1="20" y1="218" x2="880" y2="218" stroke="#e5e7eb" stroke-width="1"/>
<text x="24" y="246" font-size="12.5" fill="#374151" font-weight="bold">prepare 阶段</text>
<rect x="24" y="258" width="240" height="60" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="144" y="283" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">各自停在不同时刻的数据页</text>
<text x="144" y="303" font-size="11" fill="#4b5563" text-anchor="middle">+ 复制下来的 redo（1000–1800）</text>
<rect x="300" y="258" width="280" height="60" rx="6" fill="#ffffff" stroke="#d97706" stroke-width="1.2"/>
<text x="440" y="283" font-size="12" fill="#92400e" text-anchor="middle" font-weight="bold">用崩溃恢复的代码应用 redo</text>
<text x="440" y="303" font-size="11" fill="#4b5563" text-anchor="middle">前滚已提交的事务 · 回滚未提交的</text>
<rect x="616" y="258" width="260" height="60" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="746" y="283" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">一致的备份</text>
<text x="746" y="303" font-size="11" fill="#4b5563" text-anchor="middle">所有页对齐到 t1（LSN 1800）</text>
<line x1="264" y1="288" x2="298" y2="288" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="580" y1="288" x2="614" y2="288" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="20" y1="336" x2="880" y2="336" stroke="#e5e7eb" stroke-width="1"/>
<text x="24" y="364" font-size="12.5" fill="#374151" font-weight="bold">增量备份：比较每个页的 LSN，大于上次备份的终点 1800 才复制</text>
<rect x="24" y="378" width="92" height="46" rx="4" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2"/>
<text x="70" y="398" font-size="11" fill="#374151" text-anchor="middle">页 LSN 900</text>
<text x="70" y="415" font-size="11" fill="#6b7280" text-anchor="middle">跳过</text>
<rect x="126" y="378" width="92" height="46" rx="4" fill="#d1fae5" stroke="#059669" stroke-width="1.2"/>
<text x="172" y="398" font-size="11" fill="#065f46" text-anchor="middle">页 LSN 2300</text>
<text x="172" y="415" font-size="11" fill="#065f46" text-anchor="middle">复制</text>
<rect x="228" y="378" width="92" height="46" rx="4" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2"/>
<text x="274" y="398" font-size="11" fill="#374151" text-anchor="middle">页 LSN 1500</text>
<text x="274" y="415" font-size="11" fill="#6b7280" text-anchor="middle">跳过</text>
<rect x="330" y="378" width="92" height="46" rx="4" fill="#d1fae5" stroke="#059669" stroke-width="1.2"/>
<text x="376" y="398" font-size="11" fill="#065f46" text-anchor="middle">页 LSN 2650</text>
<text x="376" y="415" font-size="11" fill="#065f46" text-anchor="middle">复制</text>
<line x1="424" y1="401" x2="458" y2="401" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="460" y="372" width="416" height="58" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="668" y="396" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">只复制改过的页，存成 .delta 文件</text>
<text x="668" y="416" font-size="11" fill="#4b5563" text-anchor="middle">prepare 时全量和中间增量加 --apply-log-only，最后一份不加</text>
</svg>


|阶段|做什么|例子（LSN 为示意）|
|---|---|---|
|**开始**|记下当前 redo 的 LSN，启动一个后台线程追踪 redo 的尾部，把新写入的 redo 持续复制下来|起点 LSN 1000|
|**复制数据文件**|逐个复制 `ibdata1` 和各 `.ibd`，不加锁，业务照常读写|复制 `orders.ibd` 时，后台线程已经复制了 LSN 1000–1600 的 redo|
|**收尾**|复制非 InnoDB 的文件（期间要加锁），记下 binlog 位点（写进备份目录的 `xtrabackup_binlog_info`），停止复制 redo|终点 LSN 1800，位点 `binlog.000120:154`|
|**prepare**|用 InnoDB 崩溃恢复的代码应用 LSN 1000–1800 的 redo：前滚已提交的事务，回滚未提交的|所有页对齐到终点时刻|
|**恢复**|停库，移走原数据目录、建一个空目录，`--copy-back`，把属主改成 mysql 用户后启动|再从 `binlog.000120:154` 起重放 binlog，做时间点恢复|

```bash
xtrabackup --backup  --target-dir=/backup/base
xtrabackup --prepare --target-dir=/backup/base   # 不能中断；不 prepare 的备份不能启动
xtrabackup --copy-back --target-dir=/backup/base
chown -R mysql:mysql /var/lib/mysql
```

**为什么能做真正的增量？** 每个数据页都记着最后一次修改时的 LSN。做增量时逐页比较：页的 LSN 大于上次备份结束时的 LSN（例子里是 1800），说明之后被改过，就复制下来，存成 `.delta` 文件；否则跳过。相比之下，靠 binlog 做“增量”要把这段时间的语句全部重做一遍，同一个页可能被几十条语句改过；按页增量只复制它最后的样子，恢复快得多。

```bash
xtrabackup --backup --target-dir=/backup/inc1 --incremental-basedir=/backup/base
xtrabackup --prepare --apply-log-only --target-dir=/backup/base
xtrabackup --prepare --target-dir=/backup/base --incremental-dir=/backup/inc1
```

- **`--apply-log-only`**：prepare 的最后一步是回滚未提交的事务，回滚过的备份就接不上后面的增量了。所以全量和中间的增量 prepare 时都要加它，只有最后一份增量不加。
- **增量省的是什么**：仍要扫描所有数据页才知道哪些页变了，省不了多少读 IO，省的是备份时间、压缩用的 CPU 和磁盘空间。prepare 的顺序容易出错，先确保“全量 + binlog”能恢复，再考虑加增量。
- **版本要对应**：XtraBackup 和 MySQL 的大版本要匹配，例如 XtraBackup 8.4 只支持 MySQL 8.4，不支持 8.0。
- **只对 InnoDB 是热备**：混用其他引擎的实例，复制那些表时要加锁，影响要单独评估。

除了 XtraBackup，物理备份还有两种做法：

|做法|原理|注意|
|---|---|---|
|**MySQL Enterprise Backup**|官方的商业工具（前身是 ibbackup），原理和 XtraBackup 相同|收费|
|**文件系统快照**（LVM、ZFS）|写时复制：创建快照只记元数据，几乎瞬间完成；原卷某个块第一次被改之前，先把旧块复制到快照的预留区|InnoDB 的表空间和 redo 必须在同一个卷上；用快照启动时 InnoDB 像断电重启一样做崩溃恢复；快照打开期间写入越多越慢，《高性能 MySQL》的测试里最多慢 5 倍；快照只是冻结了某一刻，要再把文件复制走才算备份（原因见 1.6）|

### 1.5 时间点恢复：全量加 binlog

**基于时间点的恢复（Point-in-Time Recovery，PITR）先还原最近一次全量备份，再从备份记下的 binlog 位点开始重放，停在误操作之前；跳过误操作那个事件，还能接着重放它之后的变更。**

例子：10:21 有人在主库 A 上执行了 `drop table order_item`，10:40 才发现。手里有 02:00 的全量（dump 开头记着位点 `binlog.000120`、`154`）和归档到 10:40 的 binlog。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 430" width="900" height="430" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><pattern id="hatch" width="6" height="6" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="6" height="6" fill="#fee2e2"/><line x1="0" y1="0" x2="0" y2="6" stroke="#dc2626" stroke-width="2"/></pattern></defs>
<rect x="0.5" y="0.5" width="899" height="429" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="24" y="34" font-size="15" fill="#1f2937" font-weight="bold">时间点恢复：全量备份 + binlog，跳过误操作</text>
<text x="24" y="56" font-size="11.5" fill="#6b7280">例：02:00 全量，10:21 误执行 drop table order_item，10:40 发现；binlog 里的位置数字为示意</text>
<text x="24" y="114" font-size="12.5" fill="#374151" font-weight="bold">主库 A 的</text>
<text x="24" y="132" font-size="12.5" fill="#374151" font-weight="bold">binlog</text>
<rect x="170" y="104" width="230" height="30" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2"/>
<text x="285" y="123.5" font-size="11.5" fill="#374151" text-anchor="middle">binlog.000120</text>
<rect x="400" y="104" width="260" height="30" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2"/>
<text x="470" y="123.5" font-size="11.5" fill="#374151" text-anchor="middle">binlog.000121</text>
<rect x="660" y="104" width="210" height="30" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2"/>
<text x="765" y="123.5" font-size="11.5" fill="#374151" text-anchor="middle">binlog.000122</text>
<rect x="560" y="104" width="18" height="30" fill="url(#hatch)" stroke="#dc2626" stroke-width="1.2"/>
<line x1="170" y1="94" x2="170" y2="142" stroke="#2563eb" stroke-width="2"/>
<text x="170" y="156" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">02:00 全量备份</text>
<text x="170" y="173" font-size="11" fill="#1e3a8a" text-anchor="middle">记下 binlog.000120 : 154</text>
<text x="569" y="156" font-size="11.5" fill="#b91c1c" text-anchor="middle" font-weight="bold">10:21 drop table order_item</text>
<text x="569" y="173" font-size="11" fill="#b91c1c" text-anchor="middle">事件从 352 开始，下一个从 429 开始</text>
<text x="870" y="156" font-size="11.5" fill="#374151" text-anchor="end" font-weight="bold">10:40 发现</text>
<line x1="20" y1="192" x2="880" y2="192" stroke="#e5e7eb" stroke-width="1"/>
<text x="24" y="226" font-size="12.5" fill="#374151" font-weight="bold">临时实例</text>
<text x="24" y="244" font-size="12.5" fill="#374151" font-weight="bold">上重放</text>
<rect x="100" y="216" width="62" height="28" rx="4" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="131" y="234.5" font-size="11" fill="#1e3a8a" text-anchor="middle">① 全量</text>
<rect x="170" y="216" width="390" height="28" rx="4" fill="#d1fae5" stroke="#059669" stroke-width="1.2"/>
<text x="365" y="234.5" font-size="11" fill="#065f46" text-anchor="middle">② --start-position=154 --stop-position=352</text>
<rect x="560" y="216" width="18" height="28" fill="url(#hatch)" stroke="#dc2626" stroke-width="1.2"/>
<rect x="578" y="216" width="292" height="28" rx="4" fill="#d1fae5" stroke="#059669" stroke-width="1.2"/>
<text x="724" y="234.5" font-size="11" fill="#065f46" text-anchor="middle">④ --start-position=429，重放到最新</text>
<text x="365" y="262" font-size="11" fill="#4b5563" text-anchor="middle">binlog.000120 全部 + binlog.000121 前半段</text>
<text x="569" y="280" font-size="11" fill="#b91c1c" text-anchor="middle">③ 跳过 352–429</text>
<text x="724" y="262" font-size="11" fill="#4b5563" text-anchor="middle">binlog.000121 后半段 + binlog.000122</text>
<rect x="24" y="300" width="156" height="60" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="102" y="325" font-size="12.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">① 还原全量</text>
<text x="102" y="345" font-size="11" fill="#4b5563" text-anchor="middle">隔离的临时实例</text>
<rect x="195" y="300" width="156" height="60" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="273" y="325" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">② 重放到 352</text>
<text x="273" y="345" font-size="11" fill="#4b5563" text-anchor="middle">停在误操作之前</text>
<rect x="366" y="300" width="156" height="60" rx="6" fill="#ffffff" stroke="#dc2626" stroke-width="1.2"/>
<text x="444" y="325" font-size="12.5" fill="#b91c1c" text-anchor="middle" font-weight="bold">③ 跳过误操作</text>
<text x="444" y="345" font-size="11" fill="#4b5563" text-anchor="middle">GTID 下可注入空事务</text>
<rect x="537" y="300" width="156" height="60" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="615" y="325" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">④ 从 429 重放</text>
<text x="615" y="345" font-size="11" fill="#4b5563" text-anchor="middle">补上之后的正常变更</text>
<rect x="708" y="300" width="156" height="60" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="786" y="325" font-size="12.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">⑤ 校验并拷回</text>
<text x="786" y="345" font-size="11" fill="#4b5563" text-anchor="middle">可传输表空间 / mysqldump</text>
<line x1="180" y1="330" x2="193" y2="330" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="351" y1="330" x2="364" y2="330" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="522" y1="330" x2="535" y2="330" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="693" y1="330" x2="706" y2="330" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="24" y="390" font-size="11" fill="#6b7280">列多个文件时，--start-position 只作用于第一个文件，--stop-position 只作用于最后一个；</text>
<text x="24" y="408" font-size="11" fill="#6b7280">用位置而不是时间定界，位置要落在事件边界上，重放时加 --binary-mode。</text>
</svg>


|步骤|做什么|例子|
|---|---|---|
|1 准备临时实例|另找一台机器，装同一大版本的 MySQL，用 `--skip-networking` 和单独的 socket 启动|不在主库上直接操作，以免越弄越糟|
|2 还原全量|导入 02:00 的 dump|临时实例回到 02:00 的状态|
|3 找到误操作|把 binlog 解码后搜这条语句，记下它所在事件的起点和下一个事件的起点|`drop table` 从 352 开始，下一个事件从 429 开始|
|4 重放到误操作之前|从全量位点 154 重放到 352|`binlog.000120` 全部、`binlog.000121` 的前半段|
|5 跳过误操作，继续重放|从 429 重放到最新|`binlog.000121` 的后半段和 `binlog.000122`|
|6 校验并拷回|核对 `order_item` 的行数、最大 `id`，再把表拷回主库|小表用 mysqldump，大表用可传输表空间，见第 3 章|

```bash
# 3 找到误操作：把 row 事件解码成带注释的伪 SQL，只用来看
mysqlbinlog --base64-output=DECODE-ROWS -vv binlog.000121 | grep -n -B 5 -i 'drop table'
# 4 从全量位点重放到误操作之前
mysqlbinlog --start-position=154 --stop-position=352 binlog.000120 binlog.000121 \
  | mysql --binary-mode -S /tmp/mysql_recover.sock
# 5 跳过 352–429 这个事件，从 429 重放到最新
mysqlbinlog --start-position=429 binlog.000121 binlog.000122 \
  | mysql --binary-mode -S /tmp/mysql_recover.sock
```

|容易错的地方|说明|
|---|---|
|**位置作用于哪个文件**|列多个文件时，`--start-position` 只作用于第一个文件，`--stop-position` 只作用于最后一个；位置是文件内的字节偏移，必须落在事件边界上|
|**用时间还是用位置**|`--stop-datetime` 按执行命令那台机器的时区解释，遇到第一个时间戳不早于它的事件就停，不精确。先按时间导出一段检查，找到误操作所在的事务边界，再用位置重放|
|**`--binary-mode`**|不加的话，输出里有 `\0` 时 mysql 客户端可能解析失败|
|**解码只用来看**|`--base64-output=DECODE-ROWS -vv` 输出的伪 SQL 是注释，正式重放用默认模式|
|**文件一起重放**|要重放的文件在一条命令里列全，不要一个文件一条命令地分开跑|

时间点恢复要提前满足几个前提：

|前提|为什么|
|---|---|
|binlog 一直开着，保留时间至少覆盖最近两次全量备份|最近一次全量坏了，还能从上一次开始恢复|
|全量备份里有起始位点或 GTID|`--source-data=2` 写在 dump 里，XtraBackup 写在 `xtrabackup_binlog_info` 里|
|binlog 归档到独立的机器|主库磁盘坏了 binlog 也跟着没。`mysqlbinlog --read-from-remote-server --raw --stop-never` 能像备库一样持续拉取，但断开后不会自动重连，要配进程守护和告警|
|清理 binlog 用 `purge binary logs`，不要直接 `rm`|直接删文件会让 binlog 的索引文件和磁盘对不上，`show binary logs` 和自动清理都会悄悄失效|

重放的速度大致等于复制的速度。《高性能 MySQL》的估算：备库 SQL 线程平时用到 50%，重放一周的 binlog 就要三四天。所以 binlog 只是兜底，恢复时间要靠更频繁的全量、物理备份和延迟备库（见 2.4）来压缩。

8.0 起按天设置的 `expire_logs_days` 弃用、8.4 移除，改用按秒设置的 `binlog_expire_logs_seconds`；8.0.29 新增 `binlog_expire_logs_auto_purge`，开着才会自动清理。8.4 删除了 `PURGE MASTER LOGS`、`SHOW MASTER LOGS` 等旧写法，统一用 `PURGE BINARY LOGS`、`SHOW BINARY LOGS`。

### 1.6 验证与演练

**备份能不能用，只有恢复一次才知道：定期把备份恢复到新机器，记录实际耗时和能恢复到的时间点，RPO 和 RTO 才有依据。**

一个真实的反例：有人发现给 mysqldump 加上 `-d` 后备份快得惊人，奇怪为什么没人推荐这个选项。`-d` 是 `--no-data`，根本不导数据。他从没试过还原，所以一直没发现。

|演练检查项|做法|
|---|---|
|**环境**|隔离的机器，同一大版本的 MySQL；确认解密密钥、账号、证书都可用|
|**耗时**|分别记录还原全量和重放 binlog 的时间，这就是实际的 RTO|
|**数据**|核对关键表的行数、`max(created_at)`；对账、流水、库存这类表优先|
|**对象**|存储过程、函数、事件、触发器，账号、角色和权限|
|**配置**|字符集、排序规则、`time_zone`、`sql_mode`；打开 `read_only`，确保恢复出来的实例不会被业务误连|
|**业务**|用应用跑一组只读的冒烟接口|
|**物理备份**|启动实例让 InnoDB 做一遍崩溃恢复，再检查所有表|

|常见误区|为什么不对|
|---|---|
|只备份数据，不备份 binlog|只能恢复到全量那一刻|
|备份和数据库放在同一台机器、同一个机房|机器坏了一起丢；批量下线机器把整个集群弄没时也一起丢。备份要跨机房，最好跨城市|
|备份脚本不告警|要检查退出码、文件大小、生成时间和校验和，否则磁盘写满导致备份失败也没人知道|
|备份文件谁都能改、能删|重要业务至少留一份跨账号、跨故障域、不可变的副本|
|文件系统快照就是备份|快照和原卷共用没改过的块，那个块坏了，每个快照看到的都是坏块|

|规模|全量|增量|binlog|
|---|---|---|---|
|InnoDB 小库|每天一次 mysqldump，保留 7～30 天|不做|保留同样长时间，持续归档|
|数据量变大后|每天或每周一次 XtraBackup|按写入量决定是否加|单独持续归档，监控最新归档时间和文件是否连续|

无论规模大小，备份落盘后都要算校验和、复制到独立存储；每月至少演练一次，大促、迁移、升级前再加一次，并把恢复步骤写成手册。

### 1.7 InnoDB 损坏：有备份就别从坏文件里抢数据

**InnoDB 启动时会自动做崩溃恢复，断电后正常启动、耐心等待即可；真正的数据损坏多半来自硬件谎报写盘成功，这时优先从备份恢复，`innodb_force_recovery` 只用来把还能读的数据导出来。**

崩溃恢复的过程见[《MySQL日志》](2%20MySQL日志)。恢复期间错误日志会打印扫描到的 LSN 和进度，心急杀掉进程再重启只会让恢复更久。损坏通常不是 InnoDB 自己造成的：InnoDB 依赖 `fsync()` 保证数据真正落到介质上，而在没有电池保护的 RAID 卡上开启写回缓存、或者打开硬盘自带的写缓存时，控制器会在数据只进了缓存时就“谎报”写盘完成，断电后页就坏了（硬件配置见 7.6）。

|损坏的部位|后果|处理|
|---|---|---|
|**二级索引**|一般不丢数据|重建索引：`optimize table`，或导出、删表重建、再导回|
|**聚簇索引**|影响数据行本身|用 `innodb_force_recovery` 启动后导出这张表；导出时崩溃就跳过坏页，导出其余记录|
|**系统结构**（redo、undo 区域、数据字典）|整个实例都可能受影响|整库导出再还原|

|`innodb_force_recovery`|跳过什么|
|---|---|
|1|忽略检查到的损坏页|
|2|不让 Master Thread 运行，避免它做 full purge 时崩溃|
|3|不回滚未提交的事务|
|4|不合并插入缓冲|
|5|不读 undo log，把未提交的事务当作已提交|
|6|不做前滚，不应用 redo|

大的值包含所有小的值的效果。大于 0 时只能 `select`、`create`、`drop`，不能增删改。从 1 开始往上试，能把数据导出来就停；数值越大越可能进一步破坏数据，也最好不让业务连进来。

## 2 误删数据

**误删按范围分行、表、库、实例四类：误删行用 Flashback 把 binlog 反过来重放，误删表和库用全量加 binlog 在临时库恢复，误删实例靠跨机房的备份；比恢复更有效的是事前的权限和流程。**

### 2.1 先分清删了什么

**四类误删的恢复办法完全不同；不管哪一类，都先在临时库上恢复、确认，再写回主库。**

高可用防不住误删：主库上一条 `drop table` 会通过 binlog 传给所有备库和级联备库，整个集群一起执行。Percona 分析 2009 年客户的宕机事件，数据丢失类的通常是误执行了 `DROP TABLE`，而且总伴随着没有可用的备份。

|类型|典型操作|恢复办法|预防|
|---|---|---|---|
|**误删行**|`delete`、`update` 的条件写错|Flashback 反转 row 格式的 binlog|`sql_safe_updates`，上线前 SQL 审计|
|**误删表**|`drop table`、`truncate table`|全量 + binlog 在临时库恢复；延迟复制备库|业务账号不给 DROP 权限；删表前先改名观察|
|**误删库**|`drop database`|同误删表|同误删表|
|**误删实例**|`rm` 删掉数据目录；批量下线机器|有高可用的集群切到别的节点；整个集群都没了就从跨机房的备份恢复|备份跨机房、最好跨城市保存|

**为什么不直接在主库上恢复？** 发现误删时往往已经过了一段时间，业务可能在错误的数据上继续改了，这些修改之间有关联；未经确认往主库补几行，可能造成二次破坏。所以先恢复出一个临时库（用备份，或者拿一个备库），确认之后再写回：误删表就把表导回去（第 3 章），误删行只能从临时库查出来，按业务逻辑补。

### 2.2 误删行：Flashback

**Flashback 把 row 格式 binlog 里的事件反过来：插入改成删除，删除改成插入，更新对调前后两个镜像，再按事务倒序重放。**

例子：10:05 运营要删 2025 年以前的未支付订单，执行时漏了时间条件，`delete from orders where status = 0` 把今天刚下的未支付订单也删了。row 格式的 binlog 里，这条语句记成一个 `Delete_rows` 事件，带着每一行被删前的完整内容，这正是能找回来的原因。

|原事件|Flashback 改成|对 `orders` 的效果|
|---|---|---|
|`Delete_rows`|`Write_rows`|被删的行按原样插回去|
|`Write_rows`|`Delete_rows`|撤销误插入的行|
|`Update_rows`|对调更新前、更新后的镜像|撤销误更新，比如忘了写 `where` 的 `update orders set amount = 0`|

误操作涉及多个事务时，要倒序撤销：

```
binlog 里的原始顺序            Flashback 后的重放顺序
事务 A: Delete_rows orders     ①  反转 C：Update_rows 对调前后镜像
事务 B: Write_rows  orders     ②  反转 B：Delete_rows
事务 C: Update_rows orders     ③  反转 A：Write_rows
```

- **前提**：`binlog_format=row` 且 `binlog_row_image=FULL`，否则 binlog 里没有被删、被改的行的完整内容。MySQL 自带的 mysqlbinlog 不做这种改写，要用第三方工具。
- **救不了的情况**：`truncate table`、`drop table`、`drop database` 即使在 row 格式下也只记一条语句，没有行数据，只能走 2.3。
- **在哪里执行**：按 2.1，先在临时库上执行反向事件、确认无误，再按业务补回主库。

预防误删行：

- **`sql_safe_updates=on`**：`delete`、`update` 没写 `where`，或者 `where` 里没有索引字段，语句直接报错。确实要删一张小表的全部数据，可以写 `where id >= 0`；但 `delete` 全表很慢（每行都要写 undo、redo 和 binlog），性能上优先用 `truncate` 或 `drop`。
- **SQL 审计**：代码上线前所有 SQL 都要经过审计。
- **执行脚本的规矩**：从浏览器复制的 SQL 可能被截断（`update` 丢了 `where`），也可能出现乱码；脚本放进 git，把地址和文件的 md5 交给执行的人，执行前核对 md5；变更按“备份脚本、执行脚本、验证脚本、回滚脚本”四件套准备。

### 2.3 误删表和库：全量加 binlog，再想办法加速

**误删表和库要用全量备份在临时库上恢复，再重放 binlog 跳过误操作；mysqlbinlog 只能单线程、不能只挑一张表，嫌慢就把临时库接成备库，用复制过滤和并行复制追日志。**

基本步骤就是 1.5 的时间点恢复。针对误删表和库，还有几个加速和跳过的办法：

- **只重放一个库**：`mysqlbinlog --database=shop` 只输出 `shop` 库的事件。
- **非 GTID 模式跳过误操作**：按 1.5 用 `--stop-position` 和 `--start-position` 分两段重放。
- **GTID 模式跳过误操作**：在临时库上先提交一个同 GTID 的空事务，把误操作的 GTID 加进已执行集合，之后顺序重放时会自动跳过它：

```sql
set gtid_next = 'server_uuid:1234';   -- 误操作那个事务的 GTID
begin; commit;
set gtid_next = automatic;
```

|对比项|mysqlbinlog 解析后重放|把临时库接成线上备库 B 的备库|
|---|---|---|
|**只恢复一张表**|做不到，最多按库过滤|`start slave` 之前执行 `change replication filter replicate_do_table = (shop.order_item)`，只同步这张表|
|**并行**|单线程|能用并行复制|
|**跳过误操作**|分两段重放，或 GTID 空事务|GTID 空事务，或 `start slave until` 停在它前面|
|**binlog 从哪来**|从归档下载|从备库 B 拉；B 上已经清掉的要从归档补回去|

B 上的 binlog 已被清掉时的补法：假设需要从 `master.000005` 开始，而 B 上 `show binary logs` 显示最小的是 `master.000007`。从 binlog 归档下载 000005、000006 放进 B 的日志目录，在 `master.index` 文件开头加上 `./master.000005`、`./master.000006` 两行，重启 B 让它认出这两个文件，再建立主备关系。

用复制过滤只恢复一张表有个前提：没有多表 `update`、`delete` 动过这张表。statement 格式下这类语句的结果依赖别的表当时的状态，只同步一张表会算出不同的结果；row 格式没有这个问题。

8.4 删除了 `CHANGE MASTER TO`、`START SLAVE` 等旧语句，改用 `CHANGE REPLICATION SOURCE TO`、`START REPLICA`，`MASTER_*` 选项改成 `SOURCE_*`。

### 2.4 延迟复制备库

**延迟复制备库始终比主库晚 N 秒执行；误操作在 N 秒内被发现，就能赶在它执行之前停下来，把恢复从“追几天的日志”变成“最多追 N 秒的日志”。**

全量加 binlog 的恢复时间不可控：一周一次全量，第 6 天误删，就要重放 6 天的日志，可能按天计。核心业务可以专门搭一个**延迟复制**（Delayed Replication，5.6 引入）备库：

```sql
change master to master_delay = 3600;   -- 备库 C 始终比主库晚 1 小时
```

|步骤|做什么|例子|
|---|---|---|
|1 停复制|在延迟备库上 `stop slave`|10:40 发现误删，C 才执行到 09:40 左右，`drop table order_item` 还没执行|
|2 追到误操作之前|`start slave until` 指定误操作之前的位置，执行到那里自动停|C 执行到 10:20:59|
|3 跳过误操作|`set global sql_slave_skip_counter = 1`；GTID 模式下注入同 GTID 的空事务|`drop table` 被跳过|
|4 追完剩下的日志|`start slave`|最多追 1 小时的日志|
|5 恢复数据|把 `order_item` 拷回主库，或者把 C 提升为主库|几乎不中断服务|

延迟备库只在 N 秒内发现问题时才有用，过了 N 秒它也执行了误操作；它是备库的一种用法，不能代替备份。即使没有延迟备库，普通备库至少把主库的 binlog 复制到了另一台机器上，主库磁盘坏了时，备库的 relay log 可能是最接近主库 binlog 的东西。

8.4 起这条语句写成 `CHANGE REPLICATION SOURCE TO SOURCE_DELAY = 3600`，启停用 `START REPLICA`、`STOP REPLICA`。

### 2.5 预防：权限、流程和跨机房

**预防误删靠三道闸：账号只给够用的权限，删表先改名观察，备份跨机房保存。**

|手段|做法|防什么|例子|
|---|---|---|---|
|**账号分离**|业务账号只给 DML，不给 `truncate`、`drop`；DDL 走管理系统；DBA 日常用只读账号，必要时才切到有写权限的账号（第 6 章）|误删表、误删库|`shop_rw` 执行 `drop table order_item` 直接报权限不足|
|**删表先改名**|删之前先改名，加固定后缀，观察一段时间；删表只能通过管理系统，而且只能删带这个后缀的表|删错表|`order_item_old` 改名为 `order_item_old_to_be_deleted`，一周没人报错再删|
|**`sql_safe_updates` 和 SQL 审计**|见 2.2|误删行|漏了条件的 `delete` 被拦下|
|**跨机房备份**|备份存到异地机房，最好跨城市|整个集群被误下线、机房事故|同一机房两台机器互备远远不够|
|**恢复工具化**|恢复做成自动化工具并经常演练|临时手工操作造成二次伤害|每月一次从备份恢复一张表|

## 3 复制表与数据同步

**复制一张表有三种办法：mysqldump 导出 INSERT、`select ... into outfile` 加 `load data`、可传输表空间直接拷文件；前两种是逻辑方式，能过滤、能跨引擎，最后一种最快但只能整表拷。要持续同步到 Elasticsearch，就用 binlog 做增量。**

例子：把 `shop.orders` 里 2025 年以前的订单复制到归档库的同结构表 `shop_archive.orders`。如果扫描的行数和加锁范围都能接受，直接 `insert into ... select` 最简单；但它会给源表扫描到的行加锁（见[《MySQL锁详解》](5%20MySQL锁详解)），不想动源表的锁，就先导出到文件再写回。

### 3.1 mysqldump 导出 INSERT

**mysqldump 能用 `--where` 过滤出要的行，导成一组 INSERT 语句，再在目标库执行。**

```bash
mysqldump -h$host -P$port -u$user --add-locks=0 --no-create-info --single-transaction \
  --set-gtid-purged=OFF shop orders --where="created_at < '2025-01-01'" \
  --result-file=/client_tmp/orders.sql
mysql -h$host -P$port -u$user shop_archive -e "source /client_tmp/orders.sql"
```

|选项|作用|
|---|---|
|`--single-transaction`|用一致性视图导出，不加表锁|
|`--add-locks=0`|输出里不带 `LOCK TABLES orders WRITE`|
|`--no-create-info`|不导表结构|
|`--set-gtid-purged=OFF`|不输出 GTID 信息|
|`--result-file`|文件生成在客户端机器上|
|`--skip-extended-insert`|每行一条 INSERT，便于挑着还原某些行；默认一条 INSERT 带多行，导入更快|

一条 INSERT 的长度不超过 `net_buffer_length`，可以在 mysqldump 的命令行上指定。`source` 是客户端命令，不是 SQL：客户端打开文件，按分号切出一条条语句发给服务端，所以慢查询日志和 binlog 里记的都是实际执行的 INSERT。`--where` 只能写简单条件，不能写 join。

### 3.2 `select ... into outfile` 加 `load data`

**`into outfile` 把任意查询结果写成服务端上的文本文件，`load data` 再把它读进目标表；它最灵活，也比 SQL 导出更紧凑、还原更快。**

```sql
select * from shop.orders where created_at < '2025-01-01' into outfile '/server_tmp/orders.csv';
load data infile '/server_tmp/orders.csv' into table shop_archive.orders;
```

- **文件在服务端**：客户端在别的机器上时，本地不会有这个文件。写文件的是 MySQL 进程，运行它的系统用户要对目录有写权限；不会覆盖同名文件，已存在就报错；不导表结构，`mysqldump --tab` 能同时生成建表语句和数据文件。
- **`secure_file_priv` 限制位置**：设为空不限制（不安全）；设为某个路径，只能读写这个目录及子目录；设为 `NULL`，禁止 `into outfile` 和 `load data`。
- **格式**：默认字段用制表符、行用换行分隔，一行数据对应一行文本，字段里的换行、制表符前面加转义符 `\`；可用 `fields terminated by ','` 等改分隔符，导出和导入要写同样的选项。
- **`load data` 的流程**：打开文件，按 `\t` 分字段、`\n` 分记录 → 启动事务 → 每行字段数和表对不上就报错回滚，对得上就构造成行写入 → 整个文件读完后提交。所以大文件就是一个大事务，要切成小文件分批加载。
- **`local`**：不加 `local` 读服务端的文件，必须在 `secure_file_priv` 允许的目录下；加了 `local` 读客户端机器上的文件，客户端先把文件传给服务端，再走上面的流程。

**statement 格式下，备库没有这个文件怎么办？** 主库执行完后把文件内容直接写进 binlog，再写一句 `load data local infile '/tmp/SQL_LOAD_MB-1-0' INTO TABLE shop_archive.orders`；备库的应用线程先把 binlog 里的内容写成本地临时文件，再执行这条语句。这里一定带 `local`：一是备库可能设了 `secure_file_priv=NULL`，不加会导入失败、主备同步中断；二是用 `mysqlbinlog binlog文件 | mysql -h目标库` 回放时，目标库不在本机，只有 `local` 能读到客户端的文件。

《高性能 MySQL》的测试：一张 1500 万行、近 700MB 的 InnoDB 表，SQL 导出的文件 727MB、导出耗时 102、还原 600；分隔符文本 669MB、导出 86、还原 301（书里没标时间单位），还原快了约一倍。需要并发导入多个文件时，可以用 `load data` 的命令行包装 `mysqlimport --use-threads`；并发是同时导多张表，并发导同一张表一般不比串行快。

### 3.3 可传输表空间：直接拷 .ibd

**可传输表空间（Transportable Tablespace）把源表的 `.ibd` 和导出时生成的 `.cfg` 拷到目标库，再让目标表“导入”这个文件，不经过 SQL，是复制大表最快的办法。**

直接把 `.ibd` 拷进目标库的目录是不行的：InnoDB 表还要在数据字典里注册，文件里每个页也记着表空间 id。2.3 里在临时库恢复出 `order_item` 后，把它拷回主库 A 的步骤：

|步骤|在哪执行|语句或操作|说明|
|---|---|---|---|
|1|主库 A|用临时库 `show create table` 的结果建一张同结构的空表 `order_item`|目标表结构必须一致|
|2|主库 A|`alter table shop.order_item discard tablespace`|删掉空表的 `.ibd`|
|3|临时库|`flush table shop.order_item for export`|生成 `order_item.cfg`；此后这张表整表只读|
|4|两台机器之间|把 `order_item.ibd`、`order_item.cfg` 拷到 A 的 `shop` 目录，属主改成 mysql|MySQL 进程要能读写这两个文件，否则导入时报 `Tablespace is missing`|
|5|临时库|`unlock tables`|释放读锁，删掉 `.cfg`|
|6|主库 A|`alter table shop.order_item import tablespace`|把文件里每个页的表空间 id 改成和数据字典一致|

第 6 步要改写每一个数据页，TB 级的文件也要花一些时间，但仍比逻辑导入快得多。导入完成后 A 上的 `order_item.cfg` 不会自动删除。

### 3.4 三种方法怎么选

**大表、整表、两边都是 InnoDB，用可传输表空间；要过滤行，用 mysqldump；要任意 SQL 或跨引擎，用 `into outfile`。**

|方法|速度|能否过滤|限制|适合|例子|
|---|---|---|---|---|---|
|**mysqldump**|慢：逐条执行 INSERT|能，`--where` 只支持简单条件|不能写 join|小表、按条件导出一部分|导出 2025 年以前的订单|
|**`into outfile` + `load data`**|较快：文件紧凑，还原约快一倍|能，任意 SQL|一次只能导一张表；表结构要另外备份；文件在服务端|复杂条件导出、跨引擎|导出 join 了用户表的订单宽表|
|**可传输表空间**|最快：物理拷贝|不能，只能整表|要能登录数据库主机拷文件；源表和目标表都必须是 InnoDB；导出期间源表只读|大表、误删表后从临时库拷回|把恢复出来的 `order_item` 拷回主库|

### 3.5 同步到 Elasticsearch

**同步到 Elasticsearch 时以 MySQL 为权威数据源，把 ES 当作随时可以重建的搜索视图；增量首选基于 binlog 的 CDC，写入端靠主键作 ID、同主键有序、外部版本号和显式删除保证幂等。**

业务不能绕过 MySQL 直接改 ES 里的字段，否则下次同步或重建时会被覆盖。**变更数据捕获（Change Data Capture，CDC）** 工具像备库一样读 binlog，把每一行的变化解析成事件。

|方案|怎么拿到增量|全量|主要问题|适合|
|---|---|---|---|---|
|**应用双写**|业务代码写完 MySQL 再写 ES|不支持|两边不能原子提交，写 ES 失败或超时就不一致；并发更新可能乱序，旧值覆盖新值|不推荐|
|**本地消息表 + MQ**|在同一个事务里更新业务表并插一条事件，再由投递程序发到 MQ|另做|仍要处理重复消费、顺序和对账|已有可靠的领域事件和 MQ|
|**定时增量同步**|按 `(updated_at, id)` 游标分批扫描|周期性全量重建|延迟高；长事务晚提交的行会被跳过；物理删除扫不到|数据少、更新少、能接受分钟级延迟|
|**Canal + MQ**|模拟备库拉 binlog，解析成行事件发到 MQ|另做|要自己维护位点、消费端和全量衔接|熟悉 Java 和 MQ 的团队|
|**Debezium + Kafka**|运行在 Kafka Connect 上，先做一致性快照，再从对应位点读 binlog|支持|组件多，依赖 Kafka Connect|已有 Kafka Connect 平台|
|**Flink CDC**|按块并行读快照，每块读前后各记一个 binlog 位点并合并期间的变更，读完自动转为读 binlog|自动衔接|部署和状态管理成本高|数据量大、需要多表转换|

|写入端的规则|做法|不这样会怎样|
|---|---|---|
|**主键作文档 ID**|ES 的 `_id` 用 MySQL 主键|让 ES 自动生成 ID，重试会写出重复文档，删除时也找不到目标|
|**同一主键的事件有序**|按主键选 MQ 分区|同一订单的 v2、v3 到达顺序颠倒，旧的 v2 覆盖 v3|
|**带外部版本号**|事件里带单调递增的业务版本号，写入时用 `version_type=external`，只有更高的版本能覆盖|重平衡、重试造成乱序时无法判断谁新；GTID、binlog 位点、各机器的本地时间都不能当版本号|
|**删除显式转换**|DELETE 事件转成 ES 的 delete；记录从“符合条件”变成“不符合”时也生成删除|ES 里留着已经删除或失效的文档|
|**全量和增量衔接**|全量导入前先记下 binlog 位点，增量从这个位点回放，靠幂等吸收重叠的部分|全量期间的变更丢失|

用 CDC 的前提：binlog 开启且是 row 格式，Debezium 还要求 `binlog_row_image=FULL`；binlog 保留时间覆盖最长的故障恢复窗口，否则任务重启时读不到需要的日志，只能重做快照；每个 CDC 客户端分配唯一的 `server_id`。

## 4 线上应急

**业务高峰期的止血手段大多有损：先判断是哪种问题，用代价最小的办法让数据库喘过气，再回头修根因；重启通常没用，请求还会再来，重启后缓冲池清空反而更慢。**

### 4.1 先判断是哪种问题

**止血之前先用 `show processlist` 和 `information_schema.innodb_trx` 看清楚线程在做什么，不同的问题止血办法完全不同。**

|现象|先看什么|多半是|
|---|---|---|
|应用报 `Too many connections`|`show processlist` 里 Sleep 的线程多不多；`innodb_trx` 里哪些线程还在事务中|短连接风暴，或者慢查询让每个连接占得更久（4.2）|
|大量线程卡在同一类语句上|`show processlist` 的 Info 列；慢查询日志|索引没建好、SQL 没写好、选错了索引（4.3）|
|请求量突然翻倍|新上线的功能、请求量最大的语句|业务突发高峰，或新功能的 bug（4.4）|
|很多线程处于 `Sending to client`|客户端是不是在逐行慢慢处理大结果集|大查询（5.3）|
|`Command` 显示 `Killed`，线程迟迟不退出|线程在等什么，系统 IO 是否打满|kill 不掉的语句（5.2）|
|写入报磁盘已满|binlog、undo、临时文件谁在涨|大事务写满磁盘（4.5）|

### 4.2 短连接风暴

**短连接每次都要重新建连，数据库一变慢连接数就暴涨；止血是先踢掉占着连接却不干活的线程，单纯调大 `max_connections` 反而让已连上的线程更抢不到 CPU。**

**为什么会形成风暴？** 短连接每次只执行几条 SQL 就断开，建连本身很贵：TCP 三次握手、登录时校验用户名密码、取这个连接的读写权限。正常时没问题；一旦数据库变慢，每个连接占用的时间变长，新请求又不断建新连接，连接数很快超过 `max_connections`，后面的连接都报 `Too many connections`，对业务来说就是数据库不可用。

|方法|做法|代价|
|---|---|---|
|**踢掉空闲连接**|`max_connections` 按“连着”计数，不管在不在干活；先 `kill connection` 事务外空闲太久的线程，不够再断事务内空闲的|有损：事务内的连接被断，事务回滚；被断的客户端下次请求才收到 `ERROR 2013 (HY000): Lost connection to MySQL server during query`|
|**调大 `max_connections`**|临时放更多连接进来|有风险：这个参数本来是保护 MySQL 的，放进来的连接把 CPU 耗在权限验证上，已连上的线程反而拿不到 CPU 执行业务 SQL|
|**跳过权限验证**|重启 MySQL，加 `--skip-grant-tables`|高危：连接和语句执行的权限检查全部跳过，任何人都能做任何事，外网能访问的库绝不能用|

同是 Sleep，断开的代价不一样，要先查 `innodb_trx`：

```sql
select trx_mysql_thread_id, trx_started from information_schema.innodb_trx;
```

|线程|`show processlist`|在 `innodb_trx` 里吗|先断谁|
|---|---|---|---|
|4|Sleep 30 秒|在，`trx_mysql_thread_id = 4`|后断：断开会回滚它没提交的事务|
|5|Sleep 30 秒|不在|先断：`kill connection 5`，影响小|

踢连接的效果和让服务端按 `wait_timeout`（空闲多少秒后断开）提前断开一样。副作用在客户端：被断开的应用下次请求才发现连接没了；有的应用收到 `Lost connection` 不重连，拿着失效的连接一直重试，看起来像“数据库一直没恢复”。所以踢连接要同时通知业务方，业务代码里也要有正确的重连和重试。

根治靠预防：用连接池代替短连接；直接对应用户请求的大流量业务，在应用和数据库之间加一层，管住请求和数据库资源；有的客户端连接器连上后会先执行 `show columns` 之类的语句，短连接下开销被放大，可以在测试环境打开 general log 看看连接器到底发了什么。

### 4.3 慢查询

**慢查询有三种原因：索引没设计好、SQL 没写好、MySQL 选错了索引；应急时分别靠紧急加索引、查询重写和 `force index` 止血，而前两种本可以在上线前发现。**

|原因|止血办法|代价|例子|
|---|---|---|---|
|**索引没设计好**|库已经被打挂时直接 `alter table` 加索引（Online DDL）；一主一备时，先在备库 B 上 `set sql_log_bin = off` 再加索引，主备切换后，在新备库上同样操作|`sql_log_bin = off` 让 binlog 里没有这条 DDL，以后用 binlog 做恢复时这个索引不会出现|`orders` 按 `status, created_at` 查询却没有对应的索引|
|**SQL 没写好**|用 query_rewrite 插件把语句改写掉|改写规则对所有同模板的语句生效，规则写错就是全局事故|`where id + 1 = ?` 用不上索引，改写成 `where id = ? - 1`|
|**选错索引**|给语句加 `force index`，或者用查询重写给原语句加上|治标；为什么选错见[《MySQL索引》](3%20MySQL索引)|优化器在 `user_id` 和 `created_at` 两个索引之间选错|

查询重写插件的用法：

```sql
insert into query_rewrite.rewrite_rules(pattern, replacement, pattern_database)
values ("select * from orders where id + 1 = ?", "select * from orders where id = ? - 1", "shop");
call query_rewrite.flush_rewrite_rules();
```

上线前就能把前两种挡住：测试环境打开慢查询日志并设 `long_query_time = 0`，让每条语句都被记录；插入模拟线上规模的数据跑一遍回归；逐类检查慢查询日志里的 `Rows_examined` 是否符合预期。新项目或改了表结构，就全量回归，用 pt-query-digest 这类工具检查所有语句。慢查询日志和 EXPLAIN 的用法见[《MySQL查询优化》](6%20MySQL查询优化)。

### 4.4 QPS 突增

**QPS 突增最理想的处理是让业务下掉出问题的功能；只能从数据库端处理时，按“去白名单、删账号、改写语句”的顺序选，越往后误伤越大。**

QPS 突增常见的原因是业务突发高峰，或者新功能有 bug，比如新上线的“订单导出”在循环里反复查询 `orders`。

|做法|前提|代价|
|---|---|---|
|**业务下线这个功能**|—|最理想|
|**从白名单里去掉新业务的机器**|新业务的机器是单独加进白名单的|只影响新业务|
|**删掉新功能用的数据库账号，再断开它的现有连接**|新功能用单独的账号（第 6 章）|只影响新功能，QPS 马上降到 0|
|**用查询重写把压力最大的语句改成 `select 1`**|新功能和主体功能混用同一个账号、同一批机器|误伤：同一个语句模板被别的功能用到时一起失效；业务逻辑往往依赖多条语句，单独让一条返回 `select 1`，后面的逻辑可能一起失败。和跳过权限验证一样，是优先级最低的止血手段|

前三种依赖规范的运维体系：虚拟化、白名单机制、业务账号分离。平时把这些做好，出事时才有代价小的选项。

### 4.5 磁盘写满和其他

**磁盘写满是最常见的运行环境问题，平时要监控磁盘、预留空间；写满时先腾出空间让卡住的事务跑完。**

Percona 分析 2009 年客户的宕机事件：运行环境类约占 35%，其中最常见的是磁盘空间耗尽。

- **大事务写满磁盘**：确认最老的几个 binlog 已经归档后，用 `purge binary logs to 'binlog.000xxx'` 清掉它们腾出空间，让事务执行完；不要直接 `rm`（原因见 1.5）。
- **预留空间**：在 LVM 卷组里留一些空闲空间，或者干脆放一个大的空文件，快满时删掉它就能争取到处理时间。

## 5 kill 与大查询

**kill 只是给目标线程打一个标记再唤醒它，线程要执行到检查标记的地方才开始退出，退出本身也要时间；大查询不会撑爆内存，因为服务端边读边发，最多只占一个 `net_buffer`，真正的风险是它拖成长事务。**

### 5.1 kill query 与 kill connection

**`kill query` 只停当前语句，不回滚事务、不放锁；`kill connection` 断开连接，事务随之回滚、锁随之释放。**

|命令|做什么|事务和锁|例子|
|---|---|---|---|
|`kill query 线程id`|终止这个线程正在执行的语句|事务不回滚，已经加的锁也不释放|一条 `select ... from orders` 跑了 20 分钟，`kill query 87`|
|`kill [connection] 线程id`|断开这个连接；有语句在执行，先按 kill query 的流程停掉它（`connection` 可以省略）|连接断开，事务回滚，锁随之释放|一个事务内 Sleep 了 1 小时、拿着 `orders` 行锁的连接，`kill 92`|

**收到 kill 的线程为什么不立刻退出？** 设想 session B 执行 `update orders set status = 1 where id = 10`，被别人的行锁堵住了，此时它已经持有 `orders` 的 MDL 读锁。如果直接把线程终止，这把 MDL 就没有机会释放了。所以 kill 的含义是“告诉线程可以开始执行停止逻辑了”，类似 Linux 的 `kill -N pid` 给进程发一个信号。

|执行 `kill query B` 时|说明|
|---|---|
|1 把 B 的状态设成 `THD::KILL_QUERY`|只是给一个变量赋值|
|2 给 B 的执行线程发信号|让正在等待的 B 醒过来|
|3 B 执行到“埋点”时检查状态|语句执行过程中有多处判断线程状态的地方，发现 `KILL_QUERY` 才进入终止逻辑|
|4 B 执行终止逻辑|停语句、释放 MDL 等，这一步也要时间|

这三层含义决定了 kill 什么时候会失灵：等待必须是能被唤醒的等待，否则醒不过来；醒来后要能走到埋点；终止逻辑本身可能很慢。上面的例子里，B 等行锁用的是 `pthread_cond_timedwait`，能被唤醒，所以 `kill query` 几乎立即生效。kill 命令本身不进入 InnoDB，不受 `innodb_thread_concurrency` 的限制。

在 mysql 客户端里按 Ctrl+C 也不是直接终止服务端线程：客户端只能操作自己的线程，而 MySQL 是停等协议，语句没返回时往同一个连接发命令没有用，所以客户端会另开一个连接，发送 `kill query`。

### 5.2 kill 不掉的几种情况

**kill 失灵分两类：线程在等待时走不到检查状态的地方，或者终止逻辑本身很慢；这两种情况 `show processlist` 都显示 `Killed`，只能改善环境让它尽快结束，然后等。**

|情况|例子|为什么|怎么办|
|---|---|---|---|
|**等待时走不到埋点**|`set global innodb_thread_concurrency = 2`，session A、B 各跑一条长查询占满名额，session C 的查询在等进入 InnoDB。`kill query C` 没反应；`kill connection C` 后 C 的客户端断开了，但 `show processlist` 里 C 的 Command 一直是 `Killed`|等进入 InnoDB 的逻辑是每 10 毫秒判断一次，进不去就 `nanosleep`，这个循环里不检查线程状态。kill connection 只是把状态设成 `KILL_CONNECTION` 并关掉网络连接，`show processlist` 看到这个状态就显示 `Killed`；线程要等进了 InnoDB、继续执行时才会发现自己被 kill|临时调大 `innodb_thread_concurrency`，或者 kill 掉 A、B 让出名额|
|**IO 压力太大**|磁盘被打满，读写函数迟迟不返回|同上，执行不到埋点|减轻系统压力|
|**终止逻辑本身很慢**|超大事务被 kill 后要回滚；大查询被 kill 后要删除很大的临时文件；DDL 在最后阶段被 kill，要删中间临时文件|回滚要撤销执行期间生成的所有数据版本；删文件要等 IO|减轻 IO 压力，然后等它做完|

**被 kill 的大事务一直在回滚，要不要重启 MySQL？** 不要。重启后回滚还得做，从恢复速度看，让它自己做完最快。《MySQL 技术内幕：InnoDB 存储引擎》的实验：对近 1000 万行的表执行 `update`，改了 958 万多行、用了近 8 分钟，不提交就用 `kill -9` 杀掉 mysqld 模拟宕机；重启后 InnoDB 在后台回滚，错误日志显示要回滚 886 万多行，又用了约 9 分钟。用 `innodb_force_recovery = 3` 启动可以跳过回滚，但要自己确认这些数据确实不需要回滚（1.7）。如果回滚中的事务占着别的锁，或者占满了 IO 拖慢了其他语句，就先做主备切换，让新主库提供服务，旧主库上的其他连接断开后自然停止，再等它回滚完。

客户端还有两个常见的误解：

|误解|实际情况|做法|
|---|---|---|
|库里表多，所以连接慢|建连只做 TCP 握手、用户校验和取权限，和表多少无关。慢在客户端默认开启的库名表名自动补全：连上后执行 `show databases`，切库后执行 `show tables`，再在本地建哈希表，最后这步最耗时|连接时加 `-A` 关闭自动补全|
|`--quick` 能让服务端更快|`--quick` 让客户端不缓存结果、读一行处理一行（`mysql_use_result`），本地处理慢时反而会堵住服务端发送。它快在客户端：跳过自动补全、不申请大块本地内存、不写命令历史文件|结果集不大的业务用默认的本地缓存方式（5.3）|

### 5.3 大查询：边读边发

**服务端不保存完整的结果集，而是读一行、放进 `net_buffer`、攒满就发；socket 发送缓冲区满了就停下来等，所以一个查询占用的服务端内存最多就是一个 `net_buffer`。**

例子：主库内存 100GB，`orders` 表 200GB，有人执行 `mysql -h主库 -e "select * from shop.orders" > orders.txt` 导出全表，会不会把内存打爆？逻辑备份做的就是整库扫描，显然不会。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 330" width="900" height="330" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="329" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="24" y="34" font-size="15" fill="#1f2937" font-weight="bold">大查询边读边发：一个查询最多占一个 net_buffer</text>
<text x="24" y="56" font-size="11.5" fill="#6b7280">例：select * from shop.orders，表 200GB，主库内存 100GB</text>
<rect x="24" y="90" width="160" height="60" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="104" y="115" font-size="12.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">读一行</text>
<text x="104" y="135" font-size="11" fill="#4b5563" text-anchor="middle">按主键顺序扫描</text>
<rect x="214" y="90" width="180" height="60" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="304" y="115" font-size="12.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">写进 net_buffer</text>
<text x="304" y="135" font-size="11" fill="#4b5563" text-anchor="middle">net_buffer_length，默认 16KB</text>
<rect x="424" y="90" width="160" height="60" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="504" y="115" font-size="12.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">写满就发送</text>
<text x="504" y="135" font-size="11" fill="#4b5563" text-anchor="middle">调用网络接口</text>
<rect x="614" y="90" width="150" height="60" rx="6" fill="#ffffff" stroke="#6b7280" stroke-width="1.2"/>
<text x="689" y="115" font-size="12" fill="#374151" text-anchor="middle" font-weight="bold">socket send buffer</text>
<text x="689" y="135" font-size="11" fill="#4b5563" text-anchor="middle">本地网络栈</text>
<rect x="784" y="90" width="92" height="60" rx="6" fill="#ffffff" stroke="#6b7280" stroke-width="1.2"/>
<text x="830" y="115" font-size="12.5" fill="#374151" text-anchor="middle" font-weight="bold">客户端</text>
<text x="830" y="135" font-size="11" fill="#4b5563" text-anchor="middle">接收结果</text>
<line x1="184" y1="120" x2="212" y2="120" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="394" y1="120" x2="422" y2="120" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="584" y1="120" x2="612" y2="120" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="764" y1="120" x2="782" y2="120" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<path d="M504,150 L504,186 L104,186 L104,152" fill="none" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="304" y="206" font-size="11.5" fill="#065f46" text-anchor="middle">发送成功：清空 net_buffer，读下一行</text>
<path d="M689,150 L689,226" fill="none" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="560" y="228" width="316" height="58" rx="6" fill="#fffbeb" stroke="#d97706" stroke-width="1.2"/>
<text x="718" y="252" font-size="12" fill="#92400e" text-anchor="middle" font-weight="bold">send buffer 满了（EAGAIN）</text>
<text x="718" y="272" font-size="11" fill="#4b5563" text-anchor="middle">停下等待可写，State 显示 Sending to client</text>
<rect x="24" y="228" width="500" height="58" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="274" y="252" font-size="11.5" fill="#374151" text-anchor="middle">服务端不保存完整结果集，内存占用最多一个 net_buffer</text>
<text x="274" y="272" font-size="11.5" fill="#374151" text-anchor="middle">客户端收得慢，语句就结束不了，拖成长事务</text>
</svg>


|步骤|做什么|
|---|---|
|1|取一行，写进 `net_buffer`，大小由 `net_buffer_length` 定义，默认 16KB；每个连接一个|
|2|`net_buffer` 写满，调网络接口把它发出去|
|3|发送成功，清空 `net_buffer`，接着取下一行|
|4|发送函数返回 `EAGAIN` 或 `WSAEWOULDBLOCK`，说明本地网络栈（socket send buffer）写满了，进入等待，直到网络栈重新可写再继续|

需要排序、分组的语句（如带 `order by` 的）要先在排序缓冲这类中间结构里把结果算完才能发，“边读边发”指的是算出来的结果。

|`show processlist` 的 State|含义|
|---|---|
|`Sending to client`|服务端网络栈写满了，在等客户端接收|
|`Sending data`|语句一进入执行阶段就设成这个状态，之后可能处在执行器的任何阶段，比如在等锁；它不代表正在发数据|

客户端接收结果有两种方式：默认的 `mysql_store_result` 把结果全部收进本地内存；`mysql_use_result`（`--quick`，JDBC 的流式读取 `fetchSize` 也对应它）读一行处理一行。返回结果不多的线上业务用前者；结果很大、客户端内存放不下时才用后者，但这时客户端处理慢就会堵住服务端。看到很多线程处于 `Sending to client`，先让业务优化查询、评估返回这么多数据是否合理；要快速减少这类线程，可以调大 `net_buffer_length`，没发完的数据都缓存在 `net_buffer` 里，对执行器来说就算“写出去了”。`net_buffer_length` 的上限是 1MB，能设到 1GB 的是 `max_allowed_packet`。

**大查询真正的风险是长事务。** 客户端收得慢，语句就迟迟结束不了：前面如果有更新，行锁一直占着，别的更新被堵住；即使只是读，也会让 undo 无法清理、回滚段膨胀（长事务的危害见[《MySQL事务》](4%20MySQL事务)）。一个真实的例子：mysqldump 把备份写到客户端磁盘，磁盘写满了，服务端一直停在 `Sending to client`，而业务更新频繁，undo 表空间不断膨胀，最后服务端磁盘也不够用，数据库被堵住。所以同一个事务里更新完要尽快提交，不要夹带返回大量数据的查询。

真要读大量数据，就分批取，每批记下最大的主键：

```sql
select * from orders where id > 0 order by id limit 10000;       -- 记下这批最大的 id，比如 10233
select * from orders where id > 10233 order by id limit 10000;   -- 下一批
```

大查询对 InnoDB 内存的影响也有限：Buffer Pool 用分 young、old 两段的 LRU，全表扫描读进来的冷页只在 old 段停留、很快被淘汰，不会把热数据冲掉，机制见[《MySQL体系结构》](1%20MySQL体系结构)。但扫描仍然要读盘，高峰期不要在主库上做全表扫描。

## 6 权限管理

**MySQL 的权限同时存在磁盘上的权限表和内存里的权限结构中；grant 和 revoke 两边一起改、立即生效，只有直接用 DML 改了权限表、让两边不一致时才需要 `flush privileges`。**

### 6.1 权限存在哪里

**用户由“用户名 + 地址”确定，权限分全局、库、表、列四级，每一级在磁盘上有一张权限表，在内存里有一份对应的结构。**

`'shop_rw'@'10.0.1.%'` 和 `'shop_rw'@'10.0.2.%'` 是两个不同的用户。`create user 'shop_rw'@'10.0.1.%' identified by '...'` 做两件事：在 `mysql.user` 里插一行，权限字段全是 `N`；在内存数组 `acl_users` 里插入一个 `acl_user` 对象，它的 `access` 字段为 0。

|级别|磁盘上的表|内存结构|grant 例子|
|---|---|---|---|
|**全局**|`mysql.user`|数组 `acl_users`|`grant all privileges on *.* to 'dba_admin'@'localhost' with grant option`：表里的权限字段全改成 `Y`，内存里 `access` 改成二进制全 1|
|**库**|`mysql.db`|数组 `acl_dbs`|`grant select, insert, update, delete on shop.* to 'shop_rw'@'10.0.1.%'`：在 `mysql.db` 插一行，在 `acl_dbs` 加一个对象|
|**表**|`mysql.tables_priv`|哈希结构 `column_priv_hash`|`grant select on shop.orders to 'report'@'10.0.2.%'`|
|**列**|`mysql.columns_priv`|同上，和表权限放在一起|`grant select(id, amount) on shop.orders to 'report'@'10.0.2.%'`|

`revoke` 反过来：把权限字段改回 `N`，内存里对应的位清零。拥有全部权限的用户不该允许所有地址访问，`grant all privileges on *.* to 'ua'@'%'` 是反例。

### 6.2 grant 和 revoke 何时生效

**grant 和 revoke 同时改权限表和内存结构，对新连接立即生效；对已经连上的连接，全局权限的变化不生效，库、表、列权限的变化立即生效。**

**为什么全局权限对已有连接不生效？** 连接登录成功时，MySQL 从 `acl_users` 查出这个用户的全局权限，拷贝进这个连接的线程对象，之后所有全局权限的判断都看线程对象里的权限位。库权限不一样：每次判断库的读写权限都要按用户、地址、库名遍历 `acl_dbs`，而 `acl_dbs` 是所有线程共用的全局数组，revoke 改了它，已有连接下一次判断就看到了。表和列权限的哈希结构也是全局共享的。

|时刻|管理员会话|session B（`ua` 已连上）|session C（`ua` 已连上，且已 `use db1`）|
|---|---|---|---|
|T1|给 `ua` 授予 `super` 和 `db1` 的全部权限|连接|连接，执行 `use db1`|
|T2|`revoke super on *.* from 'ua'@'%'`|—|—|
|T3|—|`set global sync_binlog = 1` 仍然成功：`super` 是全局权限，存在 B 的线程对象里|—|
|T4|`revoke all privileges on db1.* from 'ua'@'%'`|—|—|
|T5|—|查询 `db1.t` 立刻报权限不足|查询 `db1.t` 仍然成功|

session C 是个特例：会话 `use db1` 时拿到的库权限保存在会话变量里，切出这个库之前一直有效。这种会话在 revoke 之后 `show databases` 看不到 `db1`、重新 `use db1` 会被拒绝，但在当前库里 `show tables` 和增删改查仍然正常。所以收回一个人的权限后，要想确保立刻生效，就把他现有的连接也断掉。

### 6.3 什么时候需要 flush privileges

**`flush privileges` 以权限表为准，把内存里的权限结构重建一遍；规范地用 grant、revoke、create user、drop user 时两边本来就一致，不需要它。**

它做的事：清空 `acl_users`，从 `mysql.user` 重新读取、重新构造数组；库、表、列权限也一样重建。两边已经一致时执行它没有意义。需要它的场景只有一种：有人直接用 DML 改了权限表。

|时刻|操作|结果|
|---|---|---|
|T1|`delete from mysql.user where user = 'ua'`|表里没了，内存 `acl_users` 里还在|
|T2|`ua` 登录|成功|
|T3|`flush privileges`|内存按表重建，`ua` 被移除|
|T4|`ua` 登录|失败|

T1 之后如果不 flush，还会出现一些诡异的现象：

|不 flush 时做的事|结果|原因|
|---|---|---|
|`grant ... to 'ua'@'%'`|失败|`mysql.user` 里找不到这一行|
|`create user 'ua'@'%'`|失败，报 ERROR 1396|内存里认为这个用户还在|
|`drop user 'ua'@'%'`|成功，之后可以正常重建|drop user 同时操作磁盘和内存|

不要用 `grant super on *.* to 'ua'@'%' identified by 'pa'` 这种写法：用户不存在就创建，已存在就把密码改成 `pa`，很容易不小心改掉别人的密码。先 `create user`，再 `grant`。

8.0 起权限表改为 InnoDB 表，账户管理语句变成事务性的：一条 `create user`、`drop user` 涉及多个用户时，要么全部成功，要么全部回滚且不写 binlog。8.4.0 新增 `FLUSH_PRIVILEGES` 权限，只用于执行 `flush privileges`，原来的 `RELOAD` 权限仍然可用。

### 6.4 账号怎么规划

**账号按“谁、从哪来、做什么”分开建，只给够用的权限：业务账号不给 DROP、TRUNCATE 和 SUPER，新功能用单独的账号，DBA 日常也用只读账号。**

|账号|地址|权限|好处|
|---|---|---|---|
|`shop_rw`|业务应用服务器网段 `10.0.1.%`|`shop.*` 的 select、insert、update、delete|删不了表；没有 SUPER，切 `read_only` 时也挡得住它|
|`shop_export`|新功能自己的机器|只给它要用的表|QPS 突增时可以单独删掉这个账号止血（4.4）|
|`report`|报表机器|指定表、指定列的 select|看不到不该看的列|
|`dba_ro`|DBA 跳板机|全局只读|日常排查不会误改|
|`dba_admin`|只允许本机或管理系统|全部权限；DDL 和删表只通过管理系统执行|高危操作有记录、有审批|

- **自查**：业务开发可以用 `show grants` 检查自己账号的权限。
- **库名里的通配符**：授权时库名中的 `_` 匹配单个字符、`%` 匹配任意字符串（如 `` `shop%`.* ``），容易授出意料之外的库，不建议这样写。
- **关闭 DNS 反查后**：开启 `skip_name_resolve`（7.4）后按主机名授权的账号会失效，授权要改用 IP、网段或 localhost。
- **跳过权限验证**：`--skip-grant-tables` 会让以上全部失效，只能在隔离环境里用（4.2）。

8.0 起默认认证插件改为 `caching_sha2_password`；`mysql_native_password` 在 8.0.34 弃用，8.4.0 起默认不启用，要用得在启动参数或配置文件里显式打开；`default_authentication_plugin` 在 8.4.0 移除，改用 `authentication_policy`。

## 7 服务器配置与硬件

**配置只需把少数关键项配对：缓冲池、redo 容量、刷盘方式与 IO 能力、连接数，其余保持默认；硬件上内存决定缓冲池能装下多少热数据，存储和 RAID 卡决定写入和刷脏的上限。**

### 7.1 配置怎么生效

**参数有动态和静态之分，动态参数用 `SET` 改完立即生效但重启即丢，全局值的修改只影响之后新建的连接；长期生效的设置要写进配置文件。**

|方面|说明|例子|
|---|---|---|
|**配置文件**|按 `[段名]` 分段，服务器读 `[mysqld]`，客户端读 `[client]`，放错段不生效；不确定读的是哪个文件，用 `mysqld --verbose --help` 查看默认读取顺序|`innodb_buffer_pool_size` 要写在 `[mysqld]` 下|
|**动态与静态**|动态参数运行中可改；静态参数整个实例生命周期内只读，修改报 ERROR 1238|`set global datadir = ...` 提示是只读变量|
|**全局与会话**|会话值在连接建立时从全局值初始化，所以改全局值不影响已存在的会话，包括当前会话|`set global sort_buffer_size` 后，要新连接才用上新值|
|**不持久**|`SET` 改的值重启就丢，实例不会改写配置文件|动态调了缓冲池，也要同步改 `my.cnf`|
|**单位**|`1M` 这类后缀只能写在配置文件和命令行里，`SET` 里要写 `1048576` 或 `1024*1024`|`set global max_allowed_packet = 64*1024*1024`|
|**恢复默认**|`set global x = default` 恢复的是编译默认值，不是配置文件里的值|不要对全局变量这样用|

|不要做的事|为什么|
|---|---|
|按命中率之类的比率调参数|比率取决于负载，和缓存大小是否合适没有可靠的关系；有的负载多大的缓存都缓存不了|
|照搬网上的调优脚本和“内存上限公式”|MySQL 并不严格控制内存分配，算不出精确上限；不断 `set @crash_me_N := repeat('a', @@max_allowed_packet)` 创建用户变量就能耗尽内存|
|新机器内存翻倍，就把旧配置全部乘以 2|值不是越大越好，太大会引起内存交换|
|把连接级缓冲设得很大|`sort_buffer_size` 这类缓冲每个连接各分配一份，全局值设大了，再小的排序也可能全额分配；需要时在会话里临时调大，用完改回来|

配置文件写上注释、纳入版本控制；一次只改一两个参数，用生产监控确认效果；先做明显的查询和索引优化，否则改完 SQL 还得重新评估配置。

### 7.2 内存：缓冲池占大头

**缓冲池的大小要从总内存里扣掉操作系统、连接和日志缓存的需要再算出来，宁可配小也不要配大；命中率只用来观察内存够不够，不是调参的目标。**

常见的经验值是物理内存的 60%～80%，但更稳妥的是扣除法。《高性能 MySQL》的例子：一台 192GB 内存、只跑 InnoDB 的服务器，没有查询缓存、连接不多，日志文件共 4GB。

|步骤|扣掉什么|192GB 的例子|
|---|---|---|
|1|从总内存开始|192GB|
|2|操作系统和同机其他程序：总内存的 5% 和 2GB 取大者|减约 9.6GB|
|3|MySQL 自身的需要，如每个查询的缓冲|连接不多，并在第 2 步|
|4|让操作系统缓存 InnoDB 日志文件|减 4GB，剩约 177GB|
|5|其他缓存，如 MyISAM 键缓存|只用 InnoDB，不扣|
|6|除以 105%（InnoDB 管理缓冲池的额外开销）|约 168GB|
|7|向下取一个整数|先配 168GB，运行中发现内存还有富余，下次重启再调大|

即使这么保守，也占了总内存的约 87.5%，可见按固定比例并不准。配小 20% 通常只影响几个百分点的性能，配大 20% 却可能引起内存交换、磁盘抖动，甚至内存耗尽死机。缓冲池大也有代价：关闭前要刷完脏页，重启后要预热很久。

|参数或指标|作用|怎么用|
|---|---|---|
|`innodb_buffer_pool_size`|缓冲池大小，缓存数据页、索引页、插入缓冲、自适应哈希索引、锁等|按上面的扣除法定|
|`innodb_buffer_pool_instances`|把缓冲池切成多段，减轻全局 mutex 竞争|高负载、多核机器上提升扩展性的重要手段|
|缓冲池命中率|`Innodb_buffer_pool_read_requests ÷ (Innodb_buffer_pool_read_requests + Innodb_buffer_pool_read_ahead + Innodb_buffer_pool_reads)`|稳定的线上系统一般在 99% 以上；明显下降时先找是什么挤掉了热数据（比如全表扫描），再考虑加内存|
|`thread_cache_size`|缓存多少空闲线程给新连接复用|覆盖 `Threads_connected` 的正常波动，如在 150～175 之间波动就设 75；`Threads_created` 持续增长说明不够|
|`table_open_cache`、`table_definition_cache`|打开的表、表定义的缓存|`Opened_tables` 持续增长而 `Open_tables` 没到上限时调大；一般不超过 1 万|

命中率的例子：167 051 313 ÷ (167 051 313 + 0 + 129 236) ≈ 99.92%。

### 7.3 日志与 IO

**IO 配置是性能和数据安全的权衡：redo 要大到能攒下约一小时的写入，提交刷盘用“双 1”保证不丢数据，再用带电池保护写缓存的 RAID 卡和 `O_DIRECT` 把代价降下来，`innodb_io_capacity` 告诉 InnoDB 磁盘真实的能力。**

|参数|管什么|怎么定|例子|
|---|---|---|---|
|**redo 总大小**（`innodb_log_file_size` × `innodb_log_files_in_group`）|redo 能攒多少还没写进数据文件的修改|太小则检查点频繁，写入被迫等刷脏；太大则崩溃恢复要做的工作多。经验是能装下服务器约一小时的写入量|`Innodb_os_log_written` 峰值每秒 100KB，256MB 能存 2560 秒的记录|
|`innodb_log_buffer_size`|redo 先写进的内存缓冲|缓冲满、事务提交、每隔一秒三者先到者触发写日志文件；大事务、大 BLOB 多时调大|日志条目很紧凑，几 MB 通常够用|
|`innodb_flush_log_at_trx_commit`、`sync_binlog`|事务提交时 redo、binlog 刷不刷盘|要不丢数据就都设 1，即“双 1”；各取值会丢多少见[《MySQL日志》](2%20MySQL日志)|设 1 时每秒能提交的事务数受磁盘限制，机械盘只有一两百次，要靠 RAID 卡的写缓存|
|`innodb_flush_method`|数据文件怎么写盘|类 UNIX 上、RAID 卡有电池保护的写缓存时用 `O_DIRECT`，绕过操作系统缓存，避免缓冲池和操作系统各缓存一份|没有带电池的写缓存时用 `O_DIRECT`，性能会严重下降|
|`innodb_io_capacity`|InnoDB 认为磁盘每秒能做多少次 IO，决定后台刷脏的节奏|设成磁盘实际的 IOPS|InnoDB 过去在代码里写死成每秒 100 次 IO 的单块机械盘；PCI-E SSD 上有时要设到上万|
|`innodb_read_io_threads`、`innodb_write_io_threads`|后台读、写 IO 线程数|默认对多数服务器够用；磁盘多、并发高、线程跟不上时调大|可简单设为提供 IO 能力的磁盘数|

5.7 里改 redo 大小要重启。8.0.30 起用 `innodb_redo_log_capacity` 设 redo 总容量，可以在运行时调大调小，redo 改为 `#innodb_redo` 目录下的 32 个文件；设了它就忽略 `innodb_log_file_size` 和 `innodb_log_files_in_group`，都没设时默认 100MB。8.0 起 `innodb_log_buffer_size` 可以动态调整。

### 7.4 并发、连接与稳定性

**`max_connections` 是紧急刹车，要容纳正常峰值再留出管理员登录的余量；再加一组防低级错误的设置：binlog 自动过期、关闭 DNS 反查、合理的包大小和连接错误上限。**

|参数|作用|建议|
|---|---|---|
|`max_connections`|最大连接数|容纳正常峰值，再留余量保证管理员还能登录：正常 300 个连接就设 500 以上。被 `Too many connections` 拒绝是一种快速而廉价的失败；`Max_used_connections` 达到上限说明客户端至少被拒绝过一次|
|`innodb_thread_concurrency`|同时进入 InnoDB 的线程数，0 表示不限制|默认不限制；要限制时常取 64～128，具体值以压测为准。设得太小，等名额的线程连 kill 都不响应（5.2）|
|binlog 过期（5.7 是 `expire_logs_days`，8.0 起 `binlog_expire_logs_seconds`）|自动清理旧 binlog|一定要设，不设磁盘迟早写满；保留时间覆盖最近两次全量备份（1.5），即使每天备份也留 7～14 天|
|`skip_name_resolve`|关闭 DNS 反查|开启：DNS 一出问题，连接就会堆积到超时；开启后按主机名授权的账号失效，改用 IP|
|`max_allowed_packet`|一个包的最大值|太小时复制会出问题（备库收不到大事件），可设 16MB 以上；它也限制用户变量的大小，超过会被截断或置为 NULL|
|`max_connect_errors`|连接失败多少次后把主机拉黑，直到刷新主机缓存|默认偏小，网络抖动或配置错误就可能把应用服务器拉黑；能抵御暴力破解时可以设得很大|
|`read_only`|备库只读|备库一律打开；有 SUPER 的账号不受它限制，所以业务账号不给 SUPER（6.4）|
|`sql_mode`|SQL 的严格程度|不要随意改；改之前在测试环境验证，比如开启 `ONLY_FULL_GROUP_BY` 会让很多旧写法报错|

### 7.5 8.0 和 8.4 的默认值变化

**8.0 和 8.4 改了一批 InnoDB 参数的默认值，升级时要核对配置文件里沿用的旧值是否还合适。**

|参数|5.7 默认|8.0 默认|8.4 默认|
|---|---|---|---|
|`innodb_io_capacity`|200|200|10000；`innodb_io_capacity_max` 为它的 2 倍|
|`innodb_max_dirty_pages_pct`|75|90|90|
|`innodb_max_dirty_pages_pct_lwm`|0（不预刷）|10（脏页超过 10% 开始预刷）|10|
|`innodb_flush_method`（Linux）|fsync|fsync|支持时为 `O_DIRECT`|
|`innodb_use_fdatasync`|—|OFF|ON|
|`innodb_page_cleaners`|—|4|等于 `innodb_buffer_pool_instances`|
|`innodb_buffer_pool_instances`|—|8，缓冲池小于 1 GiB 时为 1|缓冲池不超过 1 GiB 时为 1，否则取“缓冲池大小 ÷ chunk 大小的一半”和“逻辑 CPU 数的 1/4”中较小者，范围 1–64|
|`innodb_log_buffer_size`|—|16 MiB|64 MiB|
|`innodb_read_io_threads`|—|4|逻辑 CPU 数的一半，至少 4|
|`innodb_purge_threads`|—|4|逻辑 CPU 不超过 16 时为 1，否则 4|
|`innodb_adaptive_hash_index`|ON|ON|OFF|
|`innodb_change_buffering`|all|all|none|

表里“—”是资料没有给出的值。8.4 开启 `--innodb-dedicated-server` 时，改为按 CPU 数而不是按内存计算 `innodb_redo_log_capacity`，也不再修改 `innodb_flush_method`。

### 7.6 硬件的取舍

**InnoDB 多用于 OLTP，属于 IO 密集型：内存决定缓冲池能装下多少热数据，是最直接的性能因素；存储优先 SSD，RAID 选 RAID 10，并开启有电池保护的写回缓存。**

|部件|取舍|例子|
|---|---|---|
|**CPU**|OLTP 并发大、事务短、查询简单，排序、连接这类耗 CPU 的操作少，对 CPU 要求不高；一条 SQL 只用一个核，多核帮助的是并发|采购时更该关注 IO 配置；多核机器可以调大 IO 线程数|
|**内存**|缓冲池能装下活跃数据时性能最好；开发前就要预估活跃数据的大小|Percona 的测试：数据和索引共 18GB，缓冲池从 2GB 加到 22GB，TPS 线性增长；超过数据大小后所有操作都在内存里完成，再加内存也不会更快|
|**硬盘**|机械盘顺序访问远快于随机访问；SSD 随机访问延迟低而稳定，但读写不对称，写之前要先擦除，擦除块有寿命|用 SSD 时调大 `innodb_io_capacity`，关闭刷新邻接页|
|**RAID**|数据库首选 **RAID 10**（先镜像再条带），兼顾速度和安全；RAID 5 写入要算校验，慢|坏一块盘时条带成为瓶颈：两台负载相同的库，正常那台磁盘 IO 负载约 20%，坏盘那台高达 90%|
|**RAID 卡缓存**|**写回**（Write Back）先写进控制器缓存再落盘，redo、binlog 写入和刷脏都受益；要配**电池备份单元**（Battery Backup Unit，BBU），否则断电丢数据。电池充电期间卡会自动切回直写（Write Through）|存储过程逐行插入 20 万条（20 万个事务）：Write Back 43 秒，Write Through 31 分钟，差 40 多倍|
|**操作系统与文件系统**|用 64 位的 Linux 和 64 位的 MySQL；各文件系统实际性能差别不大，更值得关心功能和挂载参数|Windows 上表名不区分大小写、Linux 区分，开发用 Windows 时要注意；ZFS 自带快照，不用再装 LVM|

调整前后用基准测试做对比：sysbench 测磁盘 IO（fileio）和 OLTP，看每秒事务数；tpcc-mysql 按 TPC-C 模型测复杂 OLTP，看 tpmC。基准测试只说明改动前后的差别，不代表生产环境的实际性能。

## 参考资料

1. 林晓斌，[《MySQL 实战 45 讲》](https://time.geekbang.org/column/intro/100020801)：《06 | 全局锁和表锁：给表加个字段怎么有这么多阻碍？》、《22 | MySQL有哪些“饮鸩止渴”提高性能的方法？》、《31 | 误删数据后除了跑路，还能怎么办？》、《32 | 为什么还有kill不掉的语句？》、《33 | 我查这么多数据，会不会把数据库内存打爆？》、《41 | 怎么最快地复制一张表？》、《42 | grant之后要跟着flush privileges吗？》
2. JavaGuide，[《数据库知识体系》](https://javaguide.cn/database/)：《MySQL备份与恢复详解：mysqldump、XtraBackup、binlog和PITR》、《MySQL数据同步到Elasticsearch详解：常见方案与一致性处理》
3. [MySQL 官方文档](https://dev.mysql.com/doc/)：8.0 参考手册《What Is New in MySQL 8.0》；8.4 参考手册《What Is New in MySQL 8.4》
4. 姜承尧，《MySQL 技术内幕：InnoDB 存储引擎（第 2 版）》
5. Baron Schwartz、Peter Zaitsev、Vadim Tkachenko，《高性能 MySQL（第 3 版）》
