---
{"dg-publish":true,"permalink":"/技术/基础/数据库/7 MySQL高可用/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 484" width="900" height="484" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="483" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="330" y="14" width="240" height="38" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="38" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">MySQL 高可用</text>
<line x1="450" y1="52" x2="450" y2="66" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="68" width="860" height="70" rx="8" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450" y="96" font-size="14" fill="#1e3a8a" text-anchor="middle" font-weight="bold">1 主备复制原理：备库重放主库的 binlog</text>
<text x="450" y="122" font-size="11.5" fill="#4b5563" text-anchor="middle">dump / IO / SQL 三个线程 · binlog 格式对一致性的影响 · 双 M 与 server_id · 异步、半同步与组复制</text>
<line x1="156" y1="138" x2="156" y2="182" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="450" y1="138" x2="450" y2="182" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="744" y1="138" x2="744" y2="182" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="303" y="165" font-size="12" fill="#2563eb" text-anchor="middle">随之而来的三个问题</text>
<rect x="20" y="184" width="272" height="104" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="156" y="208" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 主备延迟与并行复制</text>
<text x="156" y="232" font-size="11.5" fill="#4b5563" text-anchor="middle">延迟 = 备库执行完 − 主库执行完</text>
<text x="156" y="252" font-size="11.5" fill="#4b5563" text-anchor="middle">大事务 · 备库压力 · 单线程重放</text>
<text x="156" y="272" font-size="11.5" fill="#4b5563" text-anchor="middle">按表 / 行 / 库 → 组提交 → WRITESET</text>
<rect x="314" y="184" width="272" height="104" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450" y="208" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">3 主备切换与 GTID</text>
<text x="450" y="232" font-size="11.5" fill="#4b5563" text-anchor="middle">可靠性优先 vs 可用性优先</text>
<text x="450" y="252" font-size="11.5" fill="#4b5563" text-anchor="middle">一主多从：基于位点 vs 基于 GTID</text>
<text x="450" y="272" font-size="11.5" fill="#4b5563" text-anchor="middle">GTID 集合 · 空事务跳过冲突</text>
<rect x="608" y="184" width="272" height="104" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="744" y="208" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">4 读写分离与过期读</text>
<text x="744" y="232" font-size="11.5" fill="#4b5563" text-anchor="middle">强制走主库 · sleep · 判断无延迟</text>
<text x="744" y="252" font-size="11.5" fill="#4b5563" text-anchor="middle">配合半同步</text>
<text x="744" y="272" font-size="11.5" fill="#4b5563" text-anchor="middle">等主库位点 · 等 GTID</text>
<line x1="450" y1="288" x2="450" y2="302" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="20" y="304" width="860" height="90" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="36" y="323" font-size="12" fill="#6b7280" text-anchor="start" font-weight="bold">故障发生时：先判断主库是否真的出了问题，再自动切换</text>
<rect x="36" y="334" width="400" height="48" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="236" y="353" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">5 健康检测</text>
<text x="236" y="372" font-size="11.5" fill="#6b7280" text-anchor="middle">select 1 → 查表 → 更新表 → performance_schema 统计</text>
<rect x="464" y="334" width="400" height="48" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="664" y="353" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">6 高可用架构</text>
<text x="664" y="372" font-size="11.5" fill="#6b7280" text-anchor="middle">MTBF 与 MTTR · 半同步 / MHA / 组复制 · VIP 与 proxy</text>
<line x1="436" y1="358" x2="462" y2="358" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="450" y1="394" x2="450" y2="412" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="462" y="408" font-size="11.5" fill="#6b7280" text-anchor="start">单库扛不住写入和容量时</text>
<rect x="20" y="414" width="860" height="56" rx="8" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="450" y="437" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">7 分库分表与冷热分离：复制只能扩展读，扩展写要拆分数据</text>
<text x="450" y="458" font-size="11.5" fill="#6b7280" text-anchor="middle">垂直与水平拆分 · 分片键与分片算法 · 全局 ID · 跨分片查询 · 数据迁移 · 冷热分离</text>
</svg>


|章节|说明|
|---|---|
|1 主备复制原理|备库用 dump、IO、SQL 三个线程拉取并重放主库的 binlog；row 格式让备库照抄结果而不是重算，server_id 在双 M 里断开循环|
|2 主备延迟与并行复制|延迟来自备库重放慢于主库生成；偶发延迟找大事务和备库负载，持续延迟靠并行复制，并行粒度从表、行、库演进到组提交和写集合|
|3 主备切换与 GTID|可靠性优先先等备库追平再放开写，可用性取决于主备延迟；一主多从切换用 GTID，让新主库自己算出从库缺哪些事务|
|4 读写分离与过期读|读写分离的代价是过期读；先按请求能否接受旧数据分类，不能接受的用等主库位点或等 GTID|
|5 健康检测|`select 1` 只能说明进程还在；用更新系统表判断能不能写，再配合 performance_schema 的 IO 耗时统计|
|6 高可用架构|同时提高平均失效间隔、降低平均恢复时间；异步复制加切换工具有丢数据的上限，要零丢失得用半同步或组复制|
|7 分库分表与冷热分离|复制只能扩展读，写入和容量扛不住才拆分；难点在分片键、全局 ID、跨分片查询和数据迁移，冷热分离是更轻的办法|

## 1 主备复制原理

**主备复制就是备库把主库的 binlog 拉过来再执行一遍：主库每个备库对应一个 dump 线程，备库的 IO 线程收日志、SQL 线程重放。主备能否一致，取决于 binlog 能不能让备库得到和主库相同的结果。**

### 1.1 一主两从的例子

**全文用一套订单库推演：A 是主库，A' 是和 A 互为主备、出故障时接任的备库，B 是只分担读请求的从库。**

|节点|角色|server_id|关键配置|平时做什么|
|---|---|---|---|---|
|**A**|主库|1|开 binlog|接受全部写请求和一部分读请求|
|**A'**|备库|2|`readonly=on`，`log_slave_updates=on`，和 A 互为主备|只重放 A 的 binlog，A 故障时接任主库|
|**B**|从库|3|`readonly=on`|重放 A 的 binlog，分担读请求；A 故障后要改接到新主库|

“备库”和“从库”在很多资料里混用。本文按切换时的角色区分：HA 系统会选为新主库的叫**备库**，其余的叫**从库**。例子里的表是订单表：

```sql
CREATE TABLE t_order (
  id INT UNSIGNED NOT NULL AUTO_INCREMENT,
  order_no BIGINT UNSIGNED NOT NULL,
  user_id INT UNSIGNED NOT NULL,
  status TINYINT NOT NULL,
  amount DECIMAL(10,2) NOT NULL,
  create_time DATETIME NOT NULL,
  PRIMARY KEY (id),
  UNIQUE KEY uk_order_no (order_no),
  KEY idx_status (status),
  KEY idx_create_time (create_time)
) ENGINE=InnoDB;
```

**为什么备库和从库都要设成只读？** 有三个理由：运营同学在备库上跑查询时，误写的语句会被挡住；切换逻辑有 bug 时，不会出现两边同时写；HA 系统可以用 `readonly` 判断节点当前是不是主库。`readonly` 对有 super 权限的用户无效，复制线程恰好有 super 权限，所以只读不影响主备同步。

复制相关的命令和参数在 8.0、8.4 里换成了 source/replica 的写法。8.4 删除了 master/slave 写法的复制语句，`MASTER_*` 选项也一律改成 `SOURCE_*`。本文的命令沿用资料里的旧写法，对应关系如下：

|本文写法（旧）|新写法|说明|
|---|---|---|
|主库 master，备库/从库 slave|source，replica|官方文档的称呼|
|`CHANGE MASTER TO`|`CHANGE REPLICATION SOURCE TO`|选项 `MASTER_HOST`、`MASTER_LOG_POS`、`MASTER_AUTO_POSITION` 等改成 `SOURCE_*`|
|`START SLAVE` / `STOP SLAVE`|`START REPLICA` / `STOP REPLICA`|启停 IO 线程和 SQL 线程|
|`SHOW SLAVE STATUS`|`SHOW REPLICA STATUS`|字段里的 Master 改成 Source，如 `Seconds_Behind_Source`、`Exec_Source_Log_Pos`|
|`SHOW MASTER STATUS`|`SHOW BINARY LOG STATUS`|查看本实例 binlog 写到哪里|
|`RESET MASTER`|`RESET BINARY LOGS AND GTIDS`|清空 binlog 和 GTID 记录|
|IO 线程、SQL 线程|receiver 线程、applier 线程|线程的作用没变|
|`log_slave_updates`、`slave_parallel_workers` 等|`log_replica_updates`、`replica_parallel_workers` 等|参数名里的 slave 改成 replica，master 改成 source|
|`master_pos_wait()`|`SOURCE_POS_WAIT()`|旧名是弃用的别名|

### 1.2 一条更新怎么到达备库

**备库用 `change master` 告诉主库从哪个位置开始要日志，之后主库有新日志就主动推送；日志先落到备库的 relay log，再由 SQL 线程执行。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 424" width="900" height="424" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="423" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="450" y="32" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">主备复制：A 上的一条更新怎样到达 A' 和 B</text>
<rect x="20" y="50" width="282" height="356" rx="8" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="73" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">主库 A（server_id=1）</text>
<rect x="40" y="90" width="242" height="44" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="161" y="108" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">① 执行客户端的事务</text>
<text x="161" y="125" font-size="11.5" fill="#6b7280" text-anchor="middle">改内存数据页、写 redo</text>
<line x1="161" y1="134" x2="161" y2="152" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="40" y="154" width="242" height="44" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="161" y="172" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">② 提交时写 binlog</text>
<text x="161" y="189" font-size="11.5" fill="#6b7280" text-anchor="middle">每个 event 带 server_id=1</text>
<line x1="161" y1="198" x2="161" y2="216" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="40" y="218" width="242" height="44" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="161" y="236" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">③ dump 线程（给 A'）</text>
<text x="161" y="253" font-size="11.5" fill="#6b7280" text-anchor="middle">按 A' 给的位点读 binlog 发出</text>
<path d="M40,176 H30 V346 H38" fill="none" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="40" y="324" width="242" height="44" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="161" y="342" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">③ dump 线程（给 B）</text>
<text x="161" y="359" font-size="11.5" fill="#6b7280" text-anchor="middle">每个备库各有一个</text>
<rect x="330" y="50" width="550" height="176" rx="8" fill="#f0fdf4" stroke="#059669" stroke-width="1.2"/>
<text x="344" y="73" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">备库 A'（server_id=2，readonly，log_slave_updates=on）</text>
<rect x="346" y="90" width="112" height="50" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="402" y="111" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">④ IO 线程</text>
<text x="402" y="129" font-size="11.5" fill="#6b7280" text-anchor="middle">接收日志</text>
<rect x="480" y="90" width="112" height="50" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="536" y="111" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">relay log</text>
<text x="536" y="129" font-size="11.5" fill="#6b7280" text-anchor="middle">中转日志</text>
<rect x="614" y="90" width="112" height="50" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="670" y="111" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">⑤ SQL 线程</text>
<text x="670" y="129" font-size="11.5" fill="#6b7280" text-anchor="middle">重放事务</text>
<rect x="748" y="90" width="118" height="50" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="807" y="111" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">⑥ 数据 + binlog</text>
<text x="807" y="129" font-size="11.5" fill="#6b7280" text-anchor="middle">沿用 server_id=1</text>
<line x1="458" y1="115" x2="478" y2="115" stroke="#059669" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="592" y1="115" x2="612" y2="115" stroke="#059669" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="726" y1="115" x2="746" y2="115" stroke="#059669" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="346" y="168" font-size="11.5" fill="#4b5563" text-anchor="start">连接时备库用 change master 指定 binlog 文件名和偏移，之后主库持续推送</text>
<text x="346" y="190" font-size="11.5" fill="#4b5563" text-anchor="start">SQL 线程可以拆成一个 coordinator 加多个 worker 并行重放（第 2 章）</text>
<text x="346" y="212" font-size="11.5" fill="#4b5563" text-anchor="start">IO 和 SQL 解耦：SQL 线程落后时，IO 线程照样收日志</text>
<path d="M282,240 H314 V115 H344" fill="none" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<path d="M840,140 V246 H304" fill="none" stroke="#dc2626" stroke-width="1.5" stroke-dasharray="5 4" marker-end="url(#e-red)"/>
<text x="572" y="266" font-size="12" fill="#dc2626" text-anchor="middle">双 M：A' 的 binlog 传回 A，server_id=1 是 A 自己，丢弃，不会循环</text>
<rect x="330" y="280" width="550" height="126" rx="8" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="344" y="302" font-size="13" fill="#374151" text-anchor="start" font-weight="bold">从库 B（server_id=3，readonly，只分担读请求）</text>
<rect x="346" y="320" width="112" height="50" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="402" y="341" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">④ IO 线程</text>
<text x="402" y="359" font-size="11.5" fill="#6b7280" text-anchor="middle">接收日志</text>
<rect x="480" y="320" width="112" height="50" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="536" y="341" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">relay log</text>
<text x="536" y="359" font-size="11.5" fill="#6b7280" text-anchor="middle">中转日志</text>
<rect x="614" y="320" width="112" height="50" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="670" y="341" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">⑤ SQL 线程</text>
<text x="670" y="359" font-size="11.5" fill="#6b7280" text-anchor="middle">重放事务</text>
<rect x="748" y="320" width="118" height="50" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="807" y="341" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">⑥ 数据</text>
<text x="807" y="359" font-size="11.5" fill="#6b7280" text-anchor="middle">供业务只读查询</text>
<line x1="458" y1="345" x2="478" y2="345" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="592" y1="345" x2="612" y2="345" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="726" y1="345" x2="746" y2="345" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="346" y="392" font-size="11.5" fill="#6b7280" text-anchor="start">B 不参与 HA 选主；A 故障后要改接到新主库 A'（第 3 章）</text>
<line x1="282" y1="345" x2="344" y2="345" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
</svg>


|步骤|在哪里|做什么|
|---|---|---|
|① 建立关系|备库|`change master` 指定主库的 IP、端口、用户名、密码，以及从哪个位点开始要日志（binlog 文件名 + 偏移量）|
|② 启动线程|备库|`start slave` 启动 IO 线程和 SQL 线程，IO 线程连上主库|
|③ 发送日志|主库|为这个备库起一个 **dump 线程**，按备库给的位点读本地 binlog 发过去；读的是文件，命中 page cache 就不读盘|
|④ 接收日志|备库|IO 线程把收到的日志写进**中转日志**（relay log）|
|⑤ 重放|备库|SQL 线程读 relay log，解析出事务并执行|

几个细节：

- **位点只在建立连接时由备库指定。** 之后 dump 线程不轮询，主库一写下新的 binlog 事件就通知它发送；备库读日志是一个阻塞的网络调用，主库发出来就收到。有测试在同一台机器上跑主备两个实例，小事务从主库执行完到备库执行完，大多数不到 0.3 毫秒。
- **为什么要先落 relay log，而不是收到就执行？** 收和执行拆成两个线程，互不等待：SQL 线程执行一个大事务时，IO 线程照样把后面的日志收下来。主库突然宕机时，备库手里的日志越多越好。
- **两个线程各有自己的进度。** `show slave status` 里，`Master_Log_File` / `Read_Master_Log_Pos` 是 IO 线程读到主库 binlog 的哪个位置，`Relay_Master_Log_File` / `Exec_Master_Log_Pos` 是 SQL 线程执行到哪个位置。两者的差是“收到了还没执行”的部分；主库 `show master status` 的位置减去 `Read_Master_Log_Pos`，是“还没收到”的部分。监控复制不能只看 `Slave_IO_Running`、`Slave_SQL_Running` 是不是 Yes，还要盯住这两段差距。
- **`log_slave_updates`** 让备库把 SQL 线程执行过的事务也写进自己的 binlog。没有它，A' 的 binlog 里没有 A 传来的事务，双 M 和切换后让 B 改接 A' 都无从谈起，所以备库要打开它。
- **复制不是备份。** 主库上误执行的 `drop table` 也会几毫秒后在备库执行，防误删要靠备份和延迟复制，见[《MySQL运维与故障处理》](8%20MySQL运维与故障处理)。

备库记录复制进度的 master.info、relay-log.info 文件仓库在 8.0 弃用，8.4 移除，改用崩溃安全的表。

### 1.3 binlog 格式对主备一致的影响

**statement 格式记 SQL 原文，备库要把语句重新算一遍，结果依赖执行时的上下文；row 格式记每一行改前改后的值，备库照抄结果，几乎不会算错；mixed 让 MySQL 判断语句是否安全，不安全的才记成 row。**

三种格式的定义、event 的结构和写入时机见[《MySQL日志》](2%20MySQL日志)，这里只看它们怎么影响主备一致。最典型的例子是带 `limit` 的删除。假设 `t_order` 里有这几行，要分批清理 2024-11-10 之前已取消（`status=4`）的订单，一次删一行：

|id|user_id|status|create_time|
|---|---|---|---|
|1|101|1|2024-11-13|
|2|102|1|2024-11-12|
|3|103|1|2024-11-11|
|4|104|4|2024-11-10|
|5|105|4|2024-11-09|

```sql
delete from t_order where status=4 and create_time<='2024-11-10' limit 1;
```

- 主库选了索引 `idx_status`：在 `status=4` 的范围里按 id 顺序找，第一条满足条件的是 id=4，删掉它。
- statement 格式把这条语句原样传给备库。备库的统计信息、负载不一样，可能选 `idx_create_time`：从最早的时间往后扫，第一条满足条件的是 id=5，删掉的是另一行。

所以带 `limit` 的 `delete` 在 statement 格式下是 **unsafe** 的，执行时会产生一条 warning。row 格式记下的是被删行的完整内容（含主键 id=4），备库按主键删，不会删错。常见场景对比如下：

|场景|statement 格式|row 格式|
|---|---|---|
|带 `limit` 的 `delete`、`update`|主备可能走不同的索引，改到不同的行|记主键，备库改同一行|
|`now()`、自增 id|binlog 在语句前写 `SET TIMESTAMP=…`、`SET INSERT_ID=…`，把时间和自增值固定成主库的值，结果一致|直接记录实际的字段值|
|`UUID()` 这类不确定函数|备库重新计算，结果不同|记录实际值|
|`insert … select`|可重复读级别下要给源表扫描到的行加锁，让主库上相关的更新排队，否则备库按 binlog 顺序重放会算出不同结果（见[《MySQL锁详解》](5%20MySQL锁详解)）|记录插入的行，不依赖这把锁|
|临时表|用到临时表的语句都要写 binlog；主库线程退出时补写一条 `DROP TEMPORARY TABLE`；备库用“库名 + 表名 + 主库 server_id + 主库线程 id”区分不同会话的同名临时表|只涉及临时表的语句不写 binlog，`insert into t_normal select * from temp_t` 记成写入 t_normal 的行|
|在备库更新一行已经不存在的数据|影响 0 行，不报错，不一致悄悄留下|找不到行就报错（1032）并停止复制，问题马上暴露|
|主备表结构不同（如列顺序不同）|只要语句能执行就行，可以先改备库表结构再切换|备库按列应用行变更，在备库单独改表结构容易失败|
|日志大小|一条语句几十字节|删 10 万行就记 10 万行；`binlog_row_image=MINIMAL` 只记必要的列，可以小一些|

**mixed 格式**由 MySQL 判断语句是否可能导致主备不一致：上面那条带 `limit 1` 的 `delete` 记成 row，去掉 `limit` 就记成 statement；用了 `now()` 的语句因为有 `SET TIMESTAMP`，仍记成 statement。线上用纯 statement 基本是不合理的设置，至少要用 mixed；row 格式还有一个好处是能用来恢复误删的数据（Flashback，见[《MySQL运维与故障处理》](8%20MySQL运维与故障处理)），所以越来越多的库直接用 row。

Memory 表是一个和格式无关的坑：它的数据只在内存里，备库重启后表是空的，主库再来一条 `update`，备库找不到行，复制停止；为了防止主库重启后主备不一致，MySQL 重启后会往 binlog 里写一条 `delete from` 这张表，双 M 结构下备库重启，这条 `delete` 传到主库，把主库的表也清空了。生产上的内存表应改成 InnoDB。

8.0.34 起 `binlog_format` 被标记为弃用、计划移除；8.4 把并行复制用的 writeset 冲突检测限定在行格式下，这时 `binlog_format` 必须是 ROW，不再支持 MIXED。8.0 把 `innodb_autoinc_lock_mode` 的默认值从 1 改成 2，原因也是 5.7 已把默认复制方式改成了行格式。

### 1.4 双 M 与循环复制

**双 M 结构里 A 和 A' 互为主备，切换时不用改主备关系；binlog 记录事务第一次执行时所在实例的 server_id，节点收到和自己 server_id 相同的日志就丢弃，循环在这里断开。**

生产上常用双 M：A 是主库时，A' 是 A 的备库；切换后 A' 是主库，A 自动成为 A' 的备库，不用重新配置。代价是会有循环复制的风险：A 的更新传到 A'，A' 开了 `log_slave_updates`，执行后写进自己的 binlog，又传回 A。三条规定把它断开：

1. 两个库的 server_id 必须不同，相同就不能设成主备；
2. 备库重放 binlog 时，生成的 binlog 沿用原来的 server_id，而不是自己的；
3. 收到日志时先看 server_id，和自己相同就直接丢弃。

```
A 上执行 update t_order set status=2 where id=1      binlog 记 server_id=1
   │
   ▼
A' 的 SQL 线程重放，写进 A' 的 binlog                  仍然记 server_id=1
   │
   ▼
传回 A：server_id=1 是自己                            丢弃，不再执行
```

**什么情况下还是会循环？**

|场景|为什么会循环|处理|
|---|---|---|
|主库执行完事务后，用 `set global server_id=x` 改了自己的 server_id|日志传回来时，server_id 已经和自己不同，又执行了一遍|不要在运行中改 server_id|
|三个节点：事务在 B 上执行，B 的日志传给 A，A 和 A' 搭成双 M（数据库迁移时常见）|这条日志的 server_id 是 B 的，A、A' 都不认为是自己，在两者之间来回传|在 A 或 A' 上执行 `stop slave; CHANGE MASTER TO IGNORE_SERVER_IDS=(B的server_id); start slave;`，过一段时间再改回 `IGNORE_SERVER_IDS=()`|

row 格式下，循环回来的 `insert` 会因主键冲突、`delete` 会因找不到行而报错停下；真正会无声无息转下去的是可以重复执行的 `update`。

server_id 还要全局唯一、显式配置。两个从库的 server_id 相同时，主库上只能看到其中一个连着，两个从库在错误日志里反复连接、断开，却不提示 id 冲突，复制可能变慢、丢事件或重复执行事件。常见做法是维护一张 server_id 分配表，或取 IP 的最后一段。

### 1.5 复制拓扑

**一个备库只能有一个主库，一个主库可以带多个备库；最实用的是一主多从和主动-被动的双 M，两边同时写的双主和环形复制要避免，从库太多就加一层转发。**

|拓扑|结构|优点|问题|
|---|---|---|---|
|**一主多从**|A 带多个从库，从库之间没有交互|简单；从库停在同一个逻辑点时，读的是主库同一个 binlog 的同一位置，提升一个从库很省事|从库越多，主库发日志的负担越重|
|**主动-被动双主（双 M）**|A、A' 互为主备，同一时刻只有一个可写|配置对称，切换和切回是同一个操作；被动的一边可以离线做维护（如先在被动库上做 DDL，再交换角色）|写性能不比单机好|
|**主动-主动双主**|A、A' 都接受写|两地都需要本地可写副本的特殊场景|两边改同一行时结果不一致，而且不报错，见下面的例子|
|**环形复制**|三个以上主库，每个是前一个的备库、后一个的主库|无|任何一个节点出问题都会断环；把节点移出环时，它发起的事件会一直绕圈，只有发起者自己能按 server_id 过滤掉|
|**级联 / 分发主库**|主库只带少数中间节点，中间节点开 `log_slave_updates` 再带下级从库|减轻主库负担；分发主库只负责转发日志，表可以用 blackhole 引擎，不存数据|中间层出错影响一片；下级从库的位点和主库对不上，不能直接接替主库|

**主动-主动双主为什么危险？** 假设 `t_order` 里 id=1 的 `amount` 是 100。A 上执行“减 10 元优惠”，几乎同时 A' 上执行“打九折”：

|时刻|A|A'|
|---|---|---|
|t1|`update t_order set amount=amount-10 where id=1`，得 90|`update t_order set amount=amount*0.9 where id=1`，得 90|
|t2|重放 A' 的语句 `amount*0.9`，得 81|重放 A 的语句 `amount-10`，得 80|

两边都执行成功，复制没有任何报错，数据却一个是 81、一个是 80。`auto_increment_increment` 和 `auto_increment_offset` 能让两边的自增 id 错开（一边奇数、一边偶数），但只解决了自增冲突这一小部分。根本办法是同一时刻只让一边可写。

每个从库在主库上各占一个 dump 线程，彼此不共享。从库很多时遇到大事务，主库要同时给每个从库读一遍、发一遍，网卡可能被打满。经验值是主库接近满负载时，直接挂的从库不超过 10 个，更多的从库接到分发主库或下一级从库上。

### 1.6 异步、半同步与组复制

**默认的异步复制里，主库提交不等备库，主库掉电时还没传出去的事务就丢了；半同步要等至少一个备库收到日志才回复客户端；组复制要组内多数节点对事务顺序达成一致才提交。**

|模式|主库回复客户端之前等什么|主库掉电时已确认的事务|代价|
|---|---|---|---|
|**异步复制**|不等|写进 binlog 还没传出的会丢|无|
|**半同步（AFTER_SYNC）**|binlog 写盘后、引擎提交前，等至少一个备库确认收到|至少一个备库有日志，不丢|每次提交多一个网络往返|
|**半同步（AFTER_COMMIT）**|引擎提交后，等至少一个备库确认收到|同上，但其他会话在确认前就能看到这条数据|同上|
|**组复制**|事务提交前，组内多数节点对它在全局顺序中的位置达成一致|多数节点都有|节点间通信多，写入受网络影响|

半同步（semi-sync replication）有三个容易误解的地方：

- **备库只确认“收到”，不确认“执行完”。** 备库把事件写进 relay log 并刷盘就回 ack，什么时候执行还要看 SQL 线程。所以半同步保证的是切换时不丢数据，不保证写完马上读从库能读到最新值。
- **它不总是生效。** 等待超过 `rpl_semi_sync_master_timeout`（新写法 `rpl_semi_sync_source_timeout`，默认 10000 毫秒）没有备库回应，主库就退回异步复制，有备库追上后再恢复半同步。网络抖动时退化成异步，这段时间主库掉电仍可能丢数据。
- **两个等待点的区别在“别人能不能先看到”。** AFTER_COMMIT 下主库已经在引擎里提交，其他会话能读到这条数据；这时主库掉电、切到备库，刚才读到过的数据可能不见了。AFTER_SYNC 在引擎提交前等 ack，ack 回来之前谁也看不到，切换后不会出现“读到过又没了”，所以叫无损半同步，官方文档里它是默认值。等待点由 `rpl_semi_sync_master_wait_point`（新写法 `rpl_semi_sync_source_wait_point`）设置。

一主多从时，主库默认只等一个备库的 ack（`rpl_semi_sync_master_wait_for_slave_count`，新写法 `rpl_semi_sync_source_wait_for_replica_count`，默认 1）。切换时要选收到日志最多的那个备库接任。至于开销，有测试显示每次提交约多 200 微秒，小事务比例越高越明显。

**组复制**（Group Replication）不再区分谁复制谁：读写事务提交前，通过组通信把它的写集合原子广播给所有成员，组内多数对它的全局顺序达成一致后，各成员按同一顺序做冲突检测（认证），两个事务改了同一行时先提交的胜出、后来的回滚；只读事务不需要和组协调。它可以单主运行（自动选主），也可以多主运行（每个成员都可写）。用它搭的 InnoDB Cluster 见第 6 章。

### 1.7 破坏主备一致的常见做法

**复制的前提是备库的数据和主库完全相同、只被复制线程修改；在备库写数据、server_id 重复、复制过滤、混用非事务表，都会悄悄打破这个前提。**

|做法|后果|预防|
|---|---|---|
|在备库上直接改数据|不一致会扩散：备库的 t2 和主库不同，复制过来的 `insert into t1 select * from t2` 也会让 t1 不同；结果要么报重复键，要么悄无声息|备库设 `readonly`，业务账号不给 super 权限|
|主库上建了备库没有的库表（如临时用的 scratch 库），或反过来|对这些表的语句在备库执行失败，复制中断|切换后清理备库特有的库表和权限|
|复制过滤 `replicate_do_db` / `replicate_ignore_db`|statement 格式下按**当前默认库**过滤，而不是语句实际修改的库：只复制 shop 库的备库，会漏掉 `use test; update shop.t_order …`|能不用就不用；要挡住个别语句，在会话里 `set sql_log_bin=0`|
|主库上 `set sql_log_bin=0` 后执行更新|这部分修改不进 binlog，备库永远没有|只用于明确要“只在本机执行”的操作，如在备库上做 DDL|
|同一事务里混用 InnoDB 和 MyISAM|回滚时 InnoDB 撤销了，MyISAM 已经改了；备库死锁而主库没有时，两边结果不同|只用 InnoDB|
|server_id 重复或没有显式配置|两个从库互相把对方踢下线，复制变慢、丢事件或重复执行事件|统一分配，显式写进配置文件|

即使没有明显的错误，崩溃、非正常关机、MySQL 自身的 bug 也可能让主备不一致，所以一致性校验要当日常工作做。MySQL 没有内建的比较方法，常用 pt-table-checksum：在主库对表分块计算校验和，并用 `insert … select` 把结果写进一张表；这条语句经复制在备库上再算一遍，比较两边的结果就知道哪些块不一致，不用同时锁住主备的表。修复用 pt-table-sync，它只同步有差异的块，并且在主库上执行、经复制修复备库。

## 2 主备延迟与并行复制

**主备延迟是同一个事务在备库执行完比在主库执行完晚多少。偶发的延迟来自大事务、大表 DDL 和备库自身的负载，通常能追回来；延迟以小时计、越拉越大，说明备库的重放能力跟不上主库，要靠并行复制。**

### 2.1 延迟怎么算

**延迟 = 备库执行完的时刻 T3 − 主库执行完、写下 binlog 的时刻 T1；`seconds_behind_master` 只在备库正在执行事件时才有意义，更可靠的做法是心跳表。**

|时刻|发生了什么|例子|
|---|---|---|
|**T1**|主库 A 执行完一个事务，写进 binlog|10:00:00.000 下单事务在 A 上提交|
|**T2**|备库 A' 的 IO 线程收完这个事务的日志|10:00:00.002，网络正常时 T2−T1 很小|
|**T3**|A' 的 SQL 线程执行完这个事务|10:00:03.000，延迟 3 秒|

T2−T1 反映网络和 IO 线程，T3−T2 反映 SQL 线程。网络正常时，延迟几乎都在 T3−T2：备库消费 relay log 的速度比主库生产 binlog 的速度慢。

`show slave status` 返回的 `seconds_behind_master`（新写法 `Seconds_Behind_Source`，下称 SBM）是这样算的：每个事务的 binlog 里有一个时间字段，记录它在主库上写入的时间；备库取正在执行的事务的这个时间，用当前系统时间减去它，精度是秒。主备机器的时钟不一致也没关系：备库连上主库时执行 `SELECT UNIX_TIMESTAMP()` 取得主库时间，算出时钟差，之后计算时自动扣掉（但连上之后主库再改时间，就不会修正了）。一般 SBM 大于 1 就不太好。

SBM 在这些情况下会误导人：

|情况|SBM 显示|实际|
|---|---|---|
|复制线程没有运行|NULL|不知道延迟多少|
|IO 线程落后（网络慢、还没收到），SQL 线程把收到的都执行完了|0|它只量 SQL 线程比收到的日志落后多少，还没收到的部分不算|
|一个事务在主库跑了 1 小时才提交|备库开始执行它时跳到 3600，执行完立刻变 0|binlog 里记的是语句在主库开始执行的时间，它提交后才写进 binlog 传过来，3600 并不代表备库落后 1 小时|
|级联复制，下级从库追上了中间层，而中间层落后主库|0|和源主库仍有延迟|
|多线程并行复制|不准|多个事务同时在执行，取哪个时间都有偏差|

更可靠的是**心跳表**：在主库上每秒更新一行时间戳，这个更新也经复制到达备库，备库用当前时间减去表里的时间戳，就是端到端的延迟；同时也能看出备库复制到了主库的哪个时刻。pt-heartbeat 是常用的实现。不过任何延迟指标都回答不了“多久能追上”，这取决于备库的写入能力和主库还在持续写入的量。

**延迟曲线是一条 45° 往上走的斜线，说明什么？** 斜率是 1 秒每秒，意味着备库这段时间一个事务也没执行完：T1 停在同一个值，当前时间一直走。典型原因有两种：一是大事务，主库跑了 10 分钟的 `delete` 或大表 DDL，备库也要跑 10 分钟；二是备库上有人开了长事务，比如 `begin; select * from t_order limit 1;` 之后就不动了，这时主库给 `t_order` 加个字段，哪怕表很小，备库执行这条 DDL 时也会被这个事务持有的 MDL 读锁堵住。主库多线程、备库单线程跟不上也会延迟，但不会是一条标准的 45° 直线。

### 2.2 延迟从哪来

**短时延迟多半和某个大事务、某次 DDL 或备库自身的负载有关；持续增长的延迟说明备库的重放能力整体低于主库的写入量。**

|来源|表现|处理|
|---|---|---|
|备库机器比主库差，或多个备库挤在一台机器上（如 20 个主库分布在 4 台机器上，备库却集中放在 1 台）|更新对 IOPS 的压力主备没有区别，资源争抢导致延迟|主备同规格对称部署|
|备库上跑报表、运营分析、大分页、全表扫描|查询耗光 CPU 和 IO，拖慢 SQL 线程|一主多从分担读；把 binlog 输出到 Hadoop、Elasticsearch 这类外部系统做统计|
|大事务：一次性 `delete` 大量历史数据|主库跑 10 分钟，备库就晚 10 分钟|分批删，控制每个事务的行数|
|大表 DDL|同上，而且 DDL 在备库上会阻塞后续事务|放在低峰期，或用 gh-ost 这类在线改表工具|
|备库上的长事务|备库执行 DDL 时拿不到 MDL，整个同步卡住|监控并清理备库上的长事务|
|表没有主键|row 格式下备库每应用一行变更都要扫描整张表找这一行|每张表都要有主键|
|从库太多|主库为每个从库起一个 dump 线程，网卡和 IO 被打满|级联复制，或拆成多套一主多从|
|备库只有一个 SQL 线程|主库多线程并发写，备库单线程重放，持续落后|并行复制|

延迟已经很大、急着追的时候，可以临时把备库改成非“双 1”：`innodb_flush_log_at_trx_commit=2`、`sync_binlog=1000`，拿崩溃时可能丢数据换重放速度（这两个参数的含义见[《MySQL日志》](2%20MySQL日志)）。这是拿安全换速度，备库被提升为主库之前要改回来。

**怎么知道备库还有多少余量？** 人为制造一次延迟：12:00 停掉备库的复制，1:00 再启动，2:00 追上。备库用 1 小时做完了 2 小时的变更，说明它能以平时两倍的速度重放，平时只用了一半的能力。另一个信号是延迟图上的尖刺：负载接近备库容量时，尖刺会变高变宽，上升的斜率不变，追赶阶段拖出一段平缓的长坡。

### 2.3 并行复制的两条规则

**并行复制把 SQL 线程拆成一个 coordinator 和多个 worker；不管按什么粒度分发，都要保证更新同一行的事务进同一个 worker、同一个事务不能拆开。**

```
              relay log
                  │
                  ▼
          ┌───────────────┐
          │  coordinator  │   只读 relay log、分发事务，不执行
          └───────┬───────┘
        ┌─────────┼─────────┐
        ▼         ▼         ▼
   worker_1   worker_2 … worker_n   真正执行事务，个数由 slave_parallel_workers 决定
```

worker 的个数由 `slave_parallel_workers`（新写法 `replica_parallel_workers`）决定，32 核的机器一般设 8～16，要给备库上的只读查询留出 CPU。coordinator 分发时有两条硬规则：

1. **不能造成更新覆盖：更新同一行的两个事务必须分给同一个 worker。** 主库上先后执行 trx1 `update t_order set status=2 where id=1` 和 trx2 `update t_order set status=3 where id=1`，最终是 3。如果轮流分给两个 worker，CPU 调度可能让 worker_2 先执行 trx2，备库最终变成 2，和主库相反。
2. **同一个事务不能拆开。** 下单事务同时插入 `t_order`、扣减账户表的余额，两行分给两个 worker 各自执行，它们不能同时提交；中间这段时间，备库上的查询会看到“只做了一半”的事务。

满足这两条的前提下，能并行的事务越多越好。各种并行策略的区别，只是用什么粒度判断两个事务“可能冲突”。

### 2.4 并行策略的演进

**从备库自己分析 binlog（按表、按行、按库），到模仿主库的组提交，再到主库直接把写集合算好写进 binlog，判断能否并行的工作逐渐挪到了主库。**

|策略|判断冲突的依据|优点|缺点|
|---|---|---|---|
|**按表分发**|每个 worker 维护一个 hash 表，key 是“库名.表名”，value 是队列里改这张表的事务数|多张表负载均匀时效果好|热点表上的事务只能排在一个 worker 里，退化成单线程|
|**按行分发**|key 是“库名 + 表名 + 索引名 + 索引值”，主键和每个唯一索引各算一项|并行度高|要求 row 格式、表有主键、没有外键；大事务的 hash 项多，耗内存和 CPU|
|**按库分发**（5.6）|key 是库名|hash 项少，构造快；statement 格式也能拿到库名|所有表在一个库里就没有效果，各库冷热不均也并行不起来|
|**按组提交**（MariaDB）|同一组提交的事务带相同的 commit_id，同组的分给多个 worker|不用分析 binlog，直接模仿主库的并行|下一组要等上一组全部执行完才开始；组里一个大事务就把整组拖住|
|**LOGICAL_CLOCK**（5.7）|同时处于 prepare 的事务，以及处于 prepare 和处于 commit 的事务，可以并行|比按组提交并行度高|备库的并行度取决于主库的并发度|
|**WRITESET**（5.7.22）|主库对每个事务改到的每一行算 hash，组成写集合写进 binlog；两个事务的写集合没有交集就能并行|不依赖主库的并发度；备库不用解析行数据|表没有主键或有外键时无法判断，退化成单线程|

**按表分发**的规则：新事务和所有 worker 都不冲突，分给最空闲的 worker；只和一个 worker 冲突，就分给它；和多于一个 worker 冲突，coordinator 等待，直到只剩一个冲突的 worker。比如事务 T 同时改了 t1 和 t3，而 worker_1 的队列里有改 t1 的事务、worker_2 的队列里有改 t3 的事务，coordinator 要等 worker_2 做完 t3 的事务，再把 T 分给 worker_1。

**按行分发为什么还要算唯一索引？** 只看主键不够。`t_order` 里 id=1 的 `order_no` 是 1001，id=2 的是 1002。主库上先执行 trx1 `update t_order set order_no=1006 where id=1`，再执行 trx2 `update t_order set order_no=1001 where id=2`。两个事务主键不同，但如果备库上 trx2 先执行，1001 还被 id=1 占着，就会报唯一键冲突。所以 trx2 要生成三项：

```
key=(shop, t_order, PRIMARY, 2)          value=1
key=(shop, t_order, uk_order_no, 1002)   value=1    改之前的值
key=(shop, t_order, uk_order_no, 1001)   value=1    改之后的值
```

trx1 也有 `(shop, t_order, uk_order_no, 1001)` 这一项，两者冲突，进同一个 worker。按行分发的代价在大事务：删 100 万行就要 100 万个 hash 项。可以设一个阈值（比如单个事务超过 10 万行），超过就临时退化成单线程：coordinator 先压住这个事务，等所有 worker 清空，自己执行它，再恢复并行。

**LOGICAL_CLOCK 为什么可以只看 prepare？** 同时“在执行”的事务不一定能并行，它们之间可能有锁等待；但一个事务能走到 redo log 的 prepare 阶段，说明它已经拿到了所有需要的行锁，通过了锁冲突检验。更新同一行的两个事务，后一个会被行锁挡住，不可能同时进入 prepare。实现上，每个事务记下一个区间：进入 prepare 时系统里最大的已提交编号，和自己提交时分到的编号，两个事务的区间有交集就可以在备库并行。

由此还能得到一个调优手段：`binlog_group_commit_sync_delay`（等多少微秒再 fsync）和 `binlog_group_commit_sync_no_delay_count`（攒多少个事务再 fsync）本来是为了减少 binlog 写盘次数，它们让更多事务同时停在 prepare，备库的并行度也随之提高，相当于让主库提交慢一点、备库执行快一点。组提交本身见[《MySQL日志》](2%20MySQL日志)。

**WRITESET** 由参数 `binlog-transaction-dependency-tracking` 控制，有三个取值：

|取值|依据|
|---|---|
|COMMIT_ORDER|按同时进入 prepare 和 commit 判断，就是上面的 LOGICAL_CLOCK|
|WRITESET|对事务改的每一行算 hash（库名 + 表名 + 索引名 + 值，每个唯一索引多一项），写集合没有交集就能并行|
|WRITESET_SESSION|在 WRITESET 基础上，主库同一个线程先后执行的事务，在备库也要保持先后顺序|

它和备库按行分发的思路相同，但写集合在主库上随事务算好、直接写进 binlog：备库不用解析行数据，也不用扫完整个事务才决定怎么分发，省内存。

**主库单线程导入了 3 小时数据，新搭的备库追赶时选哪个？** 选 WRITESET。主库单线程时每个事务的编号都不同，COMMIT_ORDER 找不到可以并行的事务；WRITESET_SESSION 要求同一线程的事务保持顺序，也退化成单线程。只有 WRITESET 只看改了哪些行，导入的数据互不重叠，可以充分并行。

两个兼容性问题：5.7 的并行策略改了 binlog 的内容，binlog 协议不向上兼容，主备切换、版本升级时要考虑；多线程复制下 SBM 不准，备库实际应用到的位置要看 `show slave status` 的 `Relay_Log_File`、`Relay_Log_Pos`。

`binlog_transaction_dependency_tracking` 在 8.0.35 弃用，`replica_parallel_type` 也已弃用；8.4 移除了前者，改为服务器内部实现：使用多线程副本时，源库总是用 writeset 生成依赖信息，效果等同以前设成 WRITESET，`transaction_write_set_extraction` 也一并移除，writeset 冲突检测只在行格式下使用。8.4 的 `START REPLICA … SQL_AFTER_GTIDS` 也可以和多线程应用器一起用了，以前会切回单线程。

## 3 主备切换与 GTID

**切换要在数据可靠和服务可用之间取舍：等备库追平再切，数据不丢，但有一段时间不可写；不等就切，服务不中断，数据可能不一致。一主多从时从库还要改接新主库，GTID 让新主库自己算出从库缺哪些事务。**

### 3.1 可靠性优先

**先把旧主库设成只读，等备库把日志全部执行完再放开写；整个过程有一段时间主备都只读，长短取决于开始切换时的主备延迟。**

A 要下线维护，主动把主库切到 A'：

|步骤|操作|为什么|
|---|---|---|
|1|查 A' 的 SBM，小于某个值（如 5 秒）才继续，否则等一会儿再试|第 3 步要等延迟归零，先保证延迟足够小|
|2|把 A 设成 `readonly=true`|从这一刻起不再有新写入，A' 能追平|
|3|等 A' 的 SBM 变成 0|A' 执行完了 A 的全部日志|
|4|把 A' 设成 `readonly=false`|A' 可以接受写入|
|5|把业务请求切到 A'|切换完成，A 成为 A' 的备库|

第 2 步到第 5 步之间主备都是只读，系统不可写，其中最耗时的是第 3 步，可能要几秒，这就是第 1 步先把延迟压小的原因。如果延迟 30 分钟还直接切，不可写的时间就是 30 分钟。这套流程一般由专门的 HA 系统执行。

两处可以做得更稳：

- **`readonly` 挡不住 super 用户，也挡不住已经开始的事务提交。** 要彻底停写，可以用 `flush tables with read lock`，或者 kill 掉所有业务连接，确保没有未提交的长事务。
- **SBM 精度是秒，等它变 0 不够精确。** 更准的做法是第 2 步之后在 A 上 `show master status` 记下当前位点，再在 A' 上执行 `select master_pos_wait(file, pos)`，阻塞到 A' 执行到这个位点为止。

### 3.2 可用性优先

**把“放开备库写”和“切业务”提到最前面，不等备库追平，几乎没有不可写的时间；代价是旧主库还没同步过来的事务和新写入交叉执行，主备数据可能不一致。**

用一个插入的例子看后果。`t_order` 已有 id 为 1～3 的三行，两边的下一个自增值都是 4，主备延迟 5 秒：

|时刻|A（原主库）|A'（新主库）|
|---|---|---|
|T|插入 user_id=104 的订单，分到 id=4，写进 binlog|还没收到或还没执行这条插入|
|T+1|开始切换：A' 立即可写，业务切到 A'|—|
|T+2|—|插入 user_id=105 的订单，A' 的自增值还是 4，得到 (4, 105)，传给 A|
|T+5|收到 A' 的 (4, 105)，主键 4 已被 (4, 104) 占用，报 duplicate key（1062），复制停止|SQL 线程重放 A 的插入 (4, 104)，同样主键冲突，复制停止|

两边各自留下了一行 id=4，内容不同，复制都停了。这个例子里 binlog 格式没有区别：row 格式记录了 id=4 的完整行；statement 格式在 `insert` 前写了 `SET INSERT_ID=4`，A' 重放时也固定用 4。问题至少会以报错的方式马上暴露。

更危险的是语句被重新计算的情况。延迟期间 A 执行了 `update t_order set amount=amount-10 where id=1`，切换后 A' 上又执行了 `update t_order set amount=amount*0.9 where id=1`，statement 格式下两边按不同顺序执行这两条语句，A 得 81、A' 得 80，复制没有任何报错（推演和 1.5 的双主例子相同）。所以采用可用性优先时，binlog 一定要用 row 格式：row 不会让备库重新计算语句，主键冲突、找不到行这类冲突也会以 1062、1032 报出来，而不是悄悄留下不一致。

### 3.3 怎么选

**大多数业务选可靠性优先，数据可靠比短暂不可写更重要；在保证可靠的前提下，主库异常时能多快恢复，取决于主备延迟有多小。**

可用性优先只适合一种情况：数据不一致可以事后修补，而库不可写会拖垮线上业务。典型例子是记录操作日志的库，主业务每次操作都要写一条日志，日志库不可写就阻塞了整个业务；这时可以先强切，事后用 binlog 补数据。更好的做法是让业务不依赖这类日志的写入：日志模块可以降级，库不可写时先写本地文件或临时库，这样日志库也能用可靠性优先。

**主库掉电时会怎样？** 这是被动切换。设 A 掉电时主备延迟 30 分钟：

- 可靠性优先要等 A' 把 relay log 全部执行完才能放开写，这 30 分钟系统完全不可用。
- 切到 A' 但先保持只读也不行：relay log 还没执行完，客户端会发现刚才写成功的数据“丢了”。
- 还有一部分事务可能已经在 A 上提交、却没传到任何备库。异步复制下这部分会丢，半同步能保证已确认的事务至少有一个备库收到了（见 1.6）。

所以 HA 的可用性最终取决于主备延迟，延迟越小，故障恢复越快。计划外切换时，要选数据最新的备库接任：比较各备库 `show slave status` 里的 `Master_Log_File` 和 `Read_Master_Log_Pos`，取读到最远的那台，并让所有备库先执行完各自已收到的 relay log。

### 3.4 一主多从：基于位点的切换

**从库 B 记的是旧主库 A 的位点，同一段日志在 A' 上的文件名和偏移都不同；只能按故障时刻在 A' 的 binlog 里往前找一个位置，从库会多拿到几个已经执行过的事务，要逐个跳过。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 392" width="900" height="392" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="s-blue" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#2563eb"/></marker><marker id="e-dim" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d1d5db"/></marker><marker id="s-dim" viewBox="0 0 10 10" refX="1" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M10,0.5 L0,5 L10,9.5 z" fill="#d1d5db"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="391" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="450" y="30" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">一主两从的切换：A 故障后，B 要从 A 改接到 A'</text>
<rect x="20" y="46" width="420" height="200" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="36" y="68" font-size="13" fill="#374151" text-anchor="start" font-weight="bold">切换前</text>
<rect x="170" y="80" width="120" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="230" y="107" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">A（主库）</text>
<rect x="50" y="184" width="130" height="44" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="115" y="211" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">A'（备库）</text>
<rect x="280" y="184" width="130" height="44" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="345" y="211" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">B（从库）</text>
<line x1="204" y1="126" x2="141" y2="182" stroke="#2563eb" stroke-width="1.5" marker-start="url(#s-blue)" marker-end="url(#e-blue)"/>
<text x="146" y="150" font-size="12" fill="#2563eb" text-anchor="end">双 M</text>
<line x1="256" y1="126" x2="319" y2="182" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="314" y="150" font-size="12" fill="#2563eb" text-anchor="start">复制</text>
<rect x="460" y="46" width="420" height="200" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="476" y="68" font-size="13" fill="#374151" text-anchor="start" font-weight="bold">A 故障，A' 接任主库</text>
<rect x="610" y="80" width="120" height="44" rx="6" fill="#fef2f2" stroke="#dc2626" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="670" y="107" font-size="13" fill="#dc2626" text-anchor="middle" font-weight="bold">A（故障）</text>
<rect x="490" y="184" width="130" height="44" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="555" y="211" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">A'（新主库）</text>
<rect x="720" y="184" width="130" height="44" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="785" y="211" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">B（从库）</text>
<line x1="644" y1="126" x2="581" y2="182" stroke="#d1d5db" stroke-width="1.5" stroke-dasharray="4 3"/>
<line x1="696" y1="126" x2="759" y2="182" stroke="#d1d5db" stroke-width="1.5" stroke-dasharray="4 3"/>
<line x1="620" y1="206" x2="718" y2="206" stroke="#059669" stroke-width="1.8" marker-end="url(#e-green)"/>
<text x="669" y="198" font-size="12" fill="#059669" text-anchor="middle">改接 A'</text>
<rect x="20" y="262" width="420" height="114" rx="8" fill="#fffbeb" stroke="#d97706" stroke-width="1.2"/>
<text x="36" y="286" font-size="13" fill="#92400e" text-anchor="start" font-weight="bold">基于位点：B 自己找位置</text>
<text x="36" y="312" font-size="12" fill="#4b5563" text-anchor="start">B 记的是 A 的位点（A 的文件名 + 偏移），在 A' 上没意义</text>
<text x="36" y="336" font-size="12" fill="#4b5563" text-anchor="start">按故障时刻在 A' 的 binlog 里找位置，只能往前取</text>
<text x="36" y="360" font-size="12" fill="#4b5563" text-anchor="start">多拿到的事务重放时报 1062 / 1032，要逐个跳过</text>
<rect x="460" y="262" width="420" height="114" rx="8" fill="#ecfdf5" stroke="#059669" stroke-width="1.2"/>
<text x="476" y="286" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">基于 GTID：A' 替 B 算</text>
<text x="476" y="312" font-size="12" fill="#4b5563" text-anchor="start">B 发出自己执行过的集合：uuid_A:1-98</text>
<text x="476" y="336" font-size="12" fill="#4b5563" text-anchor="start">A' 执行过 uuid_A:1-100，差集是 uuid_A:99-100</text>
<text x="476" y="360" font-size="12" fill="#4b5563" text-anchor="start">A' 从 99 号起按顺序补发，之后发自己的新事务</text>
</svg>


双 M 一主一备时，切换只需要把流量切到 A'；一主多从还要把 B 这样的从库改接到 A'。改接用的命令有 6 个参数：

```sql
-- 新写法：CHANGE REPLICATION SOURCE TO SOURCE_HOST=…, SOURCE_LOG_FILE=…, SOURCE_LOG_POS=…
CHANGE MASTER TO
  MASTER_HOST='新主库的IP',
  MASTER_PORT=3306,
  MASTER_USER='repl',
  MASTER_PASSWORD='…',
  MASTER_LOG_FILE='master_bin.000003',
  MASTER_LOG_POS=123;
```

前四个是连接信息，最后两个是**同步位点**：从新主库的哪个文件、哪个偏移开始同步。难点是 B 本地记的是 A 的位点，A 和 A' 各自写各自的 binlog，同一个事务在两边的位置不同，所以要先“找位点”：

1. 等 A' 把 relay log 全部执行完；
2. 在 A' 上 `show master status`，得到 A' 最新的 File 和 Position；
3. 取 A 的故障时刻 T；
4. 用 `mysqlbinlog File --stop-datetime=T --start-datetime=T` 解析 A' 的 binlog，看 T 时刻的 `end_log_pos`，比如 123，作为 B 的 `MASTER_LOG_POS`。

**为什么这个位置不精确？** 为了不丢数据，只能取一个“稍微往前”的位置。设 T 时刻 A 刚执行完一个插入行 R 的事务，把 binlog 发给了 A' 和 B，然后掉电：B 已经有 R 了，而 A' 的 binlog 里 R 落在 123 之后。B 从 123 开始同步，会再插一次 R，报 `Duplicate entry 'id_of_R' for key 'PRIMARY'`，复制停止。

跳过这些重复事务有两种办法：

|办法|做法|注意|
|---|---|---|
|逐个跳过|每次报错停下就执行 `set global sql_slave_skip_counter=1; start slave;`（新写法 `sql_replica_skip_counter`、`START REPLICA`）|切换初期要盯着，可能要跳好几次；它跳过一个 event，但事务不能只执行一半，效果是跳过整个事务|
|按错误码跳过|设 `slave_skip_errors="1032,1062"`（新写法 `replica_skip_errors`）：1062 是插入时唯一键冲突，1032 是删除、更新时找不到行|只在切换期间这样设才是无损的；同步关系稳定后要清空，否则真正的不一致也会被跳过|

如果所有从库都执行完了 relay log，还有一个算偏移的快速办法。A 崩溃时，A' 读到了 A 的 binlog 第 1582 字节（`Read_Master_Log_Pos=1582`），B 只读到 1493，B 比 A' 少 89 字节；A' 开了 `log_slave_updates`，自己的 binlog 当前写到 8167，那么 B 缺的那段在 A' 的 binlog 里就从 8167−89=8078 开始。执行 `CHANGE MASTER TO` 前要用 mysqlbinlog 核对这个位置附近的事件确实对得上，因为有些更新可能只在 A' 上发生过。

### 3.5 GTID：给每个事务一个全局编号

**GTID 是事务提交时分配的全局唯一编号 `server_uuid:gno`；每个实例维护一个“执行过的 GTID 集合”，有了它就能按事务而不是按文件位置比对两个库差了什么。**

GTID 的全称是 Global Transaction Identifier，5.6 引入，格式是：

```
GTID = server_uuid:gno
```

- **server_uuid** 是实例第一次启动时自动生成的全局唯一值。
- **gno** 是整数，从 1 开始，每提交一个事务加 1。官方文档写作 `source_id:transaction_id`，但这里的 transaction_id 和事务 id（trx_id）不是一回事：trx_id 在事务执行过程中分配，回滚了也会递增；gno 在提交时才分配，所以基本是连续的。

开启 GTID 要在启动时加 `gtid_mode=on` 和 `enforce_gtid_consistency=on`。一个事务的 GTID 怎么来，由会话变量 `gtid_next` 决定：

|`gtid_next`|做法|
|---|---|
|`automatic`（默认）|把 `server_uuid:gno` 分配给这个事务，binlog 里先写一句 `SET @@SESSION.GTID_NEXT='server_uuid:gno'`，再把它加进本实例的 GTID 集合|
|指定一个值，如 `set gtid_next='current_gtid'`|如果它已经在本实例的 GTID 集合里，接下来执行的事务被直接忽略；如果不在，就把它分配给接下来的事务，gno 不加 1|

一个指定的 GTID 只能给一个事务用，用完要再 `set gtid_next` 成别的值或 `automatic`。每个实例的 GTID 集合就是“这个实例执行过的所有事务”，可以在 `show master status` 的 `Executed_Gtid_Set` 里看到。

**集合会不会越来越大？** 不会。集合按区间存，`uuid:1-1000000` 只是一段；每个 binlog 文件开头有一个 `Previous_gtids` 事件，记录生成这个文件时的 `Executed_Gtid_Set`，所以实例启动时只要解析最后一个文件就能恢复集合，也能很快定位某个 GTID 在哪个文件里。

GTID 也顺带解决了双 M 的循环复制：传回来的事务，GTID 已经在自己的集合里，会被直接忽略。

`CREATE TABLE … SELECT` 以前在 binlog 里记成建表、插数据两个事务；8.0.21 起，在支持原子 DDL 的引擎上、使用行格式复制时，它记成一个事务，可以用于 GTID 复制。

### 3.6 基于 GTID 的切换

**从库只要把自己执行过的 GTID 集合告诉新主库，新主库算出差集、按顺序补发；找位点的工作没有消失，只是由新主库在内部自动完成。**

```sql
-- 新写法：CHANGE REPLICATION SOURCE TO … SOURCE_AUTO_POSITION=1
CHANGE MASTER TO
  MASTER_HOST='新主库的IP',
  MASTER_PORT=3306,
  MASTER_USER='repl',
  MASTER_PASSWORD='…',
  MASTER_AUTO_POSITION=1;
```

`MASTER_AUTO_POSITION=1` 表示用 GTID 协议，不再需要 `MASTER_LOG_FILE` 和 `MASTER_LOG_POS`。设 A' 的 GTID 集合是 set_a，B 的是 set_b，B 执行 `start slave` 后：

1. B 连上 A'，把 set_b 发给 A'；
2. A' 算出差集 set_a − set_b，也就是 A' 执行过、B 没执行过的事务；
3. A' 检查本地 binlog 是否包含差集里的全部事务：有的已经被清理掉了，就直接报错；
4. 都在的话，A' 从自己的 binlog 里找出第一个不在 set_b 里的事务，从它开始按顺序发给 B。

切换前 B 的集合是 `server_uuid_of_A:1-N`；切换后 A' 产生的新事务带 A' 自己的 uuid，B 的集合变成 `server_uuid_of_A:1-N, server_uuid_of_A':1-M`。

这背后是两种协议的设计差别：基于位点的协议由备库指定位置，主库照着发，不判断日志是否完整；GTID 协议下，主库必须保证发给备库的日志是完整的，缺了就报错，而不是悄悄跳过。

|对比项|基于位点|基于 GTID|
|---|---|---|
|从库记的是什么|旧主库的 binlog 文件名和偏移|执行过的事务集合|
|谁找同步位置|HA 系统或人，按故障时刻在新主库的 binlog 里找|新主库自动算差集|
|找到的位置|只能往前取，不精确|精确到事务|
|多拿到的重复事务|报 1062 / 1032，要跳过|不会多发|
|新主库缺日志时|不知道，按给的位置照发|直接报错|
|跳过一个冲突事务|`sql_slave_skip_counter`、`slave_skip_errors`|注入同 GTID 的空事务|
|前提|开 binlog 和 `log_slave_updates`|再开 `gtid_mode`、`enforce_gtid_consistency`|

### 3.7 GTID 的其他用法

**指定 `gtid_next` 再提交一个空事务，就能让实例“以为自己执行过”某个事务；跳过冲突、在备库做 DDL 而不让它复制回来，用的都是这个办法。**

**跳过一个冲突的事务。** 实例 X 是 Y 的从库，Y 上的事务 `aaaaaaaa-cccc-dddd-eeee-ffffffffffff:10` 在 X 上执行时主键冲突，复制停了。在 X 上执行：

```sql
set gtid_next='aaaaaaaa-cccc-dddd-eeee-ffffffffffff:10';
begin;
commit;
set gtid_next=automatic;
start slave;
```

空事务把这个 GTID 加进了 X 的集合，复制线程再收到它时就直接跳过；最后的 `set gtid_next=automatic` 恢复默认分配。

**在备库做 DDL。** 为了不影响主库，给大表加索引常常先在备库做、再切换。GTID 模式下的做法是：设 X 是当前主库、Y 是备库，在 X 上 `stop slave`；在 Y 上正常执行 DDL（不关 binlog），查出这个 DDL 的 GTID `server_uuid_of_Y:gno`；在 X 上用上面的方法注入这个 GTID 的空事务，再 `start slave`。这样 Y 的 DDL 有 binlog 记录，又不会传到 X 上执行。主备切换后，再对另一边做一遍。

**新从库需要的 binlog 已经被主库清理了怎么办？** GTID 协议下主库发现差集里的事务不在本地 binlog 里，会直接报错，主备建不起来。处理办法看业务能接受什么：

|情况|做法|
|---|---|
|业务允许主从不一致|在主库查 `show global variables like 'gtid_purged'` 得到已删除的集合，在从库 `reset master` 后 `set global gtid_purged='…'` 设成同样的值，再 `start slave`，从主库现存的 binlog 开始同步，缺的部分在从库上就没有了|
|要求一致|重建从库|
|有别的从库保留了全量 binlog|先把新从库接到那个从库上追上，需要时再接回主库|
|binlog 有备份|先在新从库上应用缺失的 binlog，再 `start slave`|

## 4 读写分离与过期读

**读写分离把读请求分给从库来扩展读能力，代价是主从延迟带来的过期读；先按请求能否接受旧数据分类，不能接受的再用等主库位点或等 GTID。**

### 4.1 两种架构

**客户端直连少一层转发、好排查，但主备切换时客户端要感知；带 proxy 对客户端透明，但 proxy 自身也要做高可用。**

|架构|怎么路由|优点|缺点|常见实现|
|---|---|---|---|---|
|**客户端直连**|客户端（或嵌在应用里的组件）知道哪些库可写、哪些只读，自己选|少一层转发，性能稍好；架构简单，问题好排查|切换、迁库时客户端要改连接信息，通常要配一个管理后端的组件，如 ZooKeeper|ShardingSphere-JDBC 这类以 jar 包接入的组件|
|**带 proxy**|客户端只连 proxy，由 proxy 按语句类型和上下文路由|对客户端友好，切换不用改应用|proxy 自身要高可用，整体更复杂，对后端团队要求高|MySQL Router、ProxySQL、MaxScale、MyCat|

带 proxy 的方式越来越普遍。无论哪种，有几类请求必须路由到主库：写请求；`select … for update`、`lock in share mode` 这类加锁读；同一个事务里先写后读的读请求，否则自己刚写的自己读不到。MySQL Router 支持透明的读写分离，但 `FOR UPDATE`、`LOCK IN SHARE MODE`、`GET_LOCK()` 必须走可写实例，有些看似只读的语句在只读实例上会失败，上线前要按官方的支持列表验证。

通用的负载均衡器（如 HAProxy、LVS）用在 MySQL 前面有几个局限：它不知道每台 MySQL 的真实负载；连接池建好连接后，新加入的从库可能一直分不到连接；它的健康检查最多看 3306 端口能不能连上，要判断复制是否正常、延迟多大，得在数据库机器上另装一个检查脚本，供负载均衡器调用。

### 4.2 过期读与六种方案

**过期读是客户端刚更新完、马上去从库查，读到的还是更新前的状态；主从延迟不可能完全消除，六种方案的区别在于等不等、等什么。**

例子：用户下单后页面跳到“我的订单”，这个查询被路由到从库 B，B 此时延迟 1 秒，用户看不到刚下的单。

|方案|做法|优点|缺点|适用场景|
|---|---|---|---|---|
|**强制走主库**|必须读到最新结果的请求走主库，能读旧数据的走从库；也可以按会话标记：用户写过数据后的一段时间内，他的读请求都走主库|简单，用得最多|所有请求都不能过期读时（如金融业务），等于放弃读写分离；大范围走主库会在大促时压垮主库|下单后查订单详情、登录态、支付状态这类“读自己的写”|
|**sleep**|更新后读从库前先 `select sleep(1)`；或者前端直接把用户刚提交的内容显示出来，不查数据库，等用户刷新时已经过了一段时间|实现简单|不精确：0.5 秒就能读到也要等 1 秒；延迟超过 1 秒照样过期读|对实时性要求很低的页面|
|**判断主备无延迟**|查询前在从库上看 SBM 是否为 0，或位点、GTID 集合是否追平，追平了才查|比 sleep 准|主库已提交、还没传到从库的事务看不见，仍然可能过期读；高峰期从库可能一直判断不通过|一般不单独用|
|**配合半同步**|半同步加上位点判断|已经确认的事务一定在某个从库上|一主多从只等一个 ack；高峰期过度等待|一主一从|
|**等主库位点**|写完在主库 `show master status` 拿到位点，在从库用 `master_pos_wait` 等它执行到这个位点，超时就去主库查|只等自己关心的那个事务，精确|多一次 `show master status`；从库都延迟时压力全落到主库，要限流|不能过期读的请求|
|**等 GTID**|写完拿到这个事务的 GTID，在从库用 `wait_for_executed_gtid_set` 等，超时就去主库查|同上，而且 GTID 可以随写请求的返回包带回来，省一次查询|要开 GTID；同样需要限流|不能过期读的请求，首选|

实际中这几种是混着用的：先在客户端对请求分类，能接受过期读的直接读从库；不能接受的走主库，或者用等位点、等 GTID。等位点还有一种变体：写完后把主库位点存进缓存，作为这个对象或会话的“版本号”，读从库前比较从库执行到的位点，够新就读从库，不够就去主库。

### 4.3 判断无延迟为什么不够

**三种判断都只能说明“从库收到的日志都执行完了”；主库已经提交并回复了客户端、却还没传到从库的事务，它们看不见。**

判断主备无延迟有三种做法，都在从库上看 `show slave status`：

|做法|判断条件（新写法的字段名）|精度|
|---|---|---|
|看 SBM|`seconds_behind_master=0`（`Seconds_Behind_Source`）|秒|
|对比位点|`Master_Log_File`、`Read_Master_Log_Pos`（`Source_Log_File`、`Read_Source_Log_Pos`）和 `Relay_Master_Log_File`、`Exec_Master_Log_Pos`（`Relay_Source_Log_File`、`Exec_Source_Log_Pos`）完全相同|事件|
|对比 GTID|`Auto_Position=1` 时，`Retrieved_Gtid_Set`（收到的）和 `Executed_Gtid_Set`（执行完的）相同|事务|

后两种比第一种准。但三种都有同一个漏洞：

```
时间 ──────────────────────────────────────────────────────────►
主库   trx1 提交   trx2 提交   trx3 提交，回复客户端“成功”
         │           │           ╲
从库   收到并执行   收到并执行     （trx3 的 binlog 还在路上）
                                   ▲
                    客户端此刻查从库：收到的都执行完了，判断为“无延迟”
                    但 trx3 查不到
```

半同步正好补上这个漏洞：主库收到 ack 才回复客户端，所以客户端拿到“成功”时，日志一定已经到了从库。半同步加位点判断能避免过期读，但又有两个问题：

- **一主多从时主库只等一个从库的 ack。** 查询落到没回 ack 的那个从库，照样过期读。
- **高峰期会过度等待。** 主库持续有写入时，位点和 GTID 集合一直在变，从库永远比主库落后一两个事务，“完全追平”的条件一直不成立，查询迟迟不能执行。而客户端其实只需要自己刚写的 trx1 执行完：从库执行完 trx1 之后就可以查了，没必要等后面的 trx2、trx3。

### 4.4 等主库位点与等 GTID

**不等从库完全追上，只等它执行到“我刚写的那个事务”；等不到就退回主库查，主库要扛得住退回来的查询。**

**等主库位点**用的是：

```sql
-- 新写法：SOURCE_POS_WAIT(file, pos[, timeout])
select master_pos_wait(file, pos[, timeout]);
```

它在从库上执行，file 和 pos 是主库的文件名和位置，timeout 是最多等多少秒。返回值：

|返回值|含义|
|---|---|
|正整数 M|从开始执行到应用完这个位置，一共执行了多少个事务|
|0|执行前就已经应用过这个位置|
|-1|超时|
|NULL|复制线程出了问题|

用它解决过期读的流程：trx1 更新完，立刻在主库 `show master status` 拿到当前的 File 和 Position；选一个从库，执行 `select master_pos_wait(File, Position, 1)`；返回值 ≥ 0 就在这个从库上查，否则去主库查。

**等 GTID** 的流程相同，命令换成：

```sql
select wait_for_executed_gtid_set(gtid_set, 1);
```

它等到从库执行过的事务包含传入的集合时返回 0，超时返回 1。好处是不用再查一次 `show master status`：5.7.6 起，可以让主库在更新类事务执行完后把这个事务的 GTID 放在返回包里，客户端设 `session_track_gtids=OWN_GTID`，再用 C API `mysql_session_track_get_first` 从返回包里解析出 GTID。这类接口没有 SQL 写法，是给程序用的。

```mermaid
flowchart TD
    W[在主库执行 trx1] --> G[从返回包里取出 trx1 的 GTID]
    G --> P[选一个从库]
    P --> Q["在从库执行 wait_for_executed_gtid_set(gtid1, 1)"]
    Q -->|返回 0| R[在这个从库上执行查询]
    Q -->|超时返回 1| M[到主库执行查询]
```

两种方法都把“退回主库”当作兜底。如果所有从库的延迟都超过 1 秒，查询压力会全部落到主库，所以业务上要做限流：超时后要么直接放弃，要么按限额转主库。

**用等 GTID 方案时，在主库上对大表做 DDL 会怎样？** 设这个 DDL 在主库执行 10 分钟，传到从库也要执行 10 分钟，这是一个典型的大事务。DDL 之后提交的事务，它们的 GTID 要 10 分钟后才会出现在从库上，这 10 分钟里读写分离的请求全部超时、改走主库。这类计划内的操作应该放在业务低峰期：确认主库扛得住全部查询后，先把读请求切到主库，再在主库做 DDL，等从库追上后切回去；也可以用 gh-ost 做。另一种做法是先在备库做（`set sql_log_bin=off`，或用 3.7 的 GTID 空事务），再主备切换、在原主库上做一遍；但它只适用于建删索引、在最后新增一列这类 DDL，删列之类的操作会让同步出错。

## 5 健康检测

**HA 系统要先确认主库出了问题，才能发起切换；`select 1` 只能说明进程还在，查表、更新系统表一步步加强，最后配合 performance_schema 的 IO 耗时统计，缩短发现问题的时间。**

### 5.1 select 1 的局限

**`select 1` 不进 InnoDB，InnoDB 的并发线程已经打满、所有查表的语句都在排队时，它照样返回成功。**

`innodb_thread_concurrency` 控制 InnoDB 同时执行的线程数上限，到了上限，新请求就进入等待。把它设成 3，看看会发生什么：

|会话|语句|结果|
|---|---|---|
|A|`select sleep(100) from t_order;`|占用一个并发名额|
|B|`select sleep(100) from t_order;`|占用一个并发名额|
|C|`select sleep(100) from t_order;`|占用一个并发名额，名额用完|
|D|`select 1;`|立即成功|
|D|`select * from t_order where id=1;`|被堵住|

这时数据库对业务已经不可用了，`select 1` 却说“一切正常”。MHA 默认就用 `select 1` 做检测（另一个可选项是只做连接，更弱）。

`innodb_thread_concurrency` 默认是 0，表示不限制。但线程全部冲进 InnoDB，上下文切换的成本太高，要限制时常取 64～128，具体值以压测为准。这里限制的是**并发查询**，不是并发连接：`show processlist` 里几千个连接只是多占一些内存，正在执行的语句多了才吃 CPU。

**等锁的线程算不算在并发数里？** 不算，线程进入锁等待后，并发计数减一。一是因为等锁的线程不消耗 CPU；更重要的是避免整个系统锁死。设想线程 1 执行 `begin; update t_order set status=2 where id=1;` 后就空闲着，线程 2 到 129 都在执行同一条 `update`，等 id=1 的行锁。如果等锁也计入，这 128 个线程占满了名额，线程 1 想提交也排不上，行锁永远不释放，系统锁死，而 CPU 是 0。不过真正在执行查询的线程（比如上面的 `select sleep(100) from t_order`）仍然计入。

### 5.2 查表判断

**在 mysql 库里建一张 health_check 表，定期查它，能发现并发线程打满；但 binlog 所在的磁盘写满时，读照常、写全被堵住，查表发现不了。**

```sql
select * from mysql.health_check;
```

表里只放一行数据。查询要进 InnoDB，所以并发线程过多导致的不可用能被发现。它的盲区是写：binlog 所在磁盘的空间占满后，所有更新和提交都被堵住，而读完全正常。磁盘满本身不会让人连不上，但事务提交不了，业务不断重试，最终可能把连接数也占满。

### 5.3 更新判断

**定期更新 health_check 表的时间戳，能发现写不进去；双 M 下主备各自更新以自己 server_id 为主键的那一行，避免互相冲突。**

最直接的做法是放一个 timestamp 字段，定期 `update mysql.health_check set t_modified=now()`。主库和备库都要做这个检测，因为备库也可能需要被切换成主库。问题出在双 M：备库的检测语句也会写 binlog 传回主库，两边如果更新同一行，就可能冲突导致主备同步停止。所以表里放多行，用 server_id 做主键：

```sql
insert into mysql.health_check(id, t_modified) values (@@server_id, now())
  on duplicate key update t_modified=now();
```

主备的 server_id 一定不同（1.4），各自只改自己那一行，不会冲突。

更新判断仍有一个“判定慢”的问题。任何检测都要设一个超时时间 N：执行一条 update，N 秒内没返回才认为有问题。设想日志盘的 IO 利用率已经 100%，系统响应很慢、该切换了；但 IO 并没有完全停止，检测用的 update 需要的资源很少，可能在 N 秒内拿到 IO 并成功返回，HA 系统就认为“正常”。根源在于外部检测都是定时轮询，有随机性：可能要等下一次、甚至好几次轮询才发现问题，切换也就跟着慢了。

### 5.4 内部统计

**performance_schema 记录了每次 IO 的耗时，单次写 redo log 或 binlog 超过 200 毫秒就判定异常，比外部轮询更早、更准。**

`performance_schema.file_summary_by_event_name` 按事件统计文件 IO，和健康检测相关的是两行：

|event_name|对应的文件|
|---|---|
|`wait/io/file/innodb/innodb_log_file`|redo log|
|`wait/io/file/sql/binlog`|binlog|

每行的列分四组：所有 IO（`COUNT_STAR` 和 `SUM/MIN/AVG/MAX_TIMER_WAIT`）、读操作（另有 `SUM_NUMBER_OF_BYTES_READ`）、写操作、其他操作（对 redo log 可以看成 fsync 的统计）。时间单位是皮秒。

统计有开销，打开 performance_schema 的全部监控项，性能大约下降 10%，所以只打开需要的项，比如只开 redo log 的：

```sql
update performance_schema.setup_instruments set ENABLED='YES', Timed='YES'
  where name like '%wait/io/file/innodb/innodb_log_file%';
```

检测语句：

```sql
select event_name, MAX_TIMER_WAIT from performance_schema.file_summary_by_event_name
  where event_name in ('wait/io/file/innodb/innodb_log_file', 'wait/io/file/sql/binlog')
    and MAX_TIMER_WAIT > 200*1000000000;
```

查到结果就说明出现过单次超过 200 毫秒的 IO。取到信息后执行 `truncate table performance_schema.file_summary_by_event_name` 清空统计，下次再出现异常还能被发现。它同样要定期去取，但取到的是一段时间里的累计统计，而不是某个时间点的检测结果，不会错过两次轮询之间发生的问题。

### 5.5 怎么组合

**每加一层检测都多一份开销，常见的组合是以更新系统表为主，再配合 performance_schema 的 IO 统计。**

|方法|能发现|发现不了|开销|
|---|---|---|---|
|`select 1`|进程挂了、连不上|InnoDB 并发打满、写不进去|几乎没有|
|查表|InnoDB 并发打满|磁盘满导致写不进去|很小|
|更新表|写不进去|IO 很慢但还没停（判定慢）|很小，要处理双 M 冲突|
|performance_schema 统计|单次 IO 异常慢|—|打开的监控项越多开销越大|

检测进程本身也可能误判，比如它和数据库之间的网络断了。只用一个检测进程就是单点，可以部署多个（奇数个）检测进程，过半认为主库异常才发起切换。

## 6 高可用架构

**高可用就是更少的宕机时间，要从两头入手：减少故障，提高平均失效间隔（MTBF）；故障后快速恢复，降低平均恢复时间（MTTR）。基于异步复制的切换方案有丢数据的上限，要做到零丢失，得用半同步、组复制这类同步方案。**

### 6.1 衡量可用性

**可用性用“几个 9”衡量，每多一个 9，成本都比之前高得多；可用不只是服务在运行，还包括性能够用、数据不丢。**

|可用性|每年允许的宕机时间|
|---|---|
|99%（2 个 9）|约 3.65 天|
|99.9%（3 个 9）|约 8.8 小时|
|99.99%（4 个 9）|约 53 分钟|
|99.999%（5 个 9）|约 5 分钟|

2 个 9、3 个 9 通常不难做到，5 个 9 对多数应用已经很惊人。成本不是线性的：花大钱换来的可用性提升很小就不值得，先问清楚业务是否真的需要这个目标。可用性的定义里还要包括两件事：

- **性能足够好。** 一台大内存的服务器重启后，缓存要几个小时才能预热，这期间哪怕只承接一小部分流量，响应时间也不可接受，对用户来说和宕机差不多。
- **数据不丢失。** 灾难性故障时，最新写进主库 binlog、还没传到备库的事务会丢。多数应用能容忍，因为替代方案（同步复制、把 binlog 放在 DRBD 设备上）昂贵、复杂或有性能开销。

**宕机通常是什么原因？** Percona 分析过 2009 年客户的宕机事件：

|类别|占比|最常见的具体原因|
|---|---|---|
|运行环境（操作系统、磁盘、网络等）|约 35%|磁盘空间耗尽|
|性能问题|约 35%|糟糕的 SQL，其次是糟糕的表结构和索引设计|
|复制|约 20%|主备数据不一致|
|数据丢失、损坏及其他|约 10%|误执行 `DROP TABLE`，而且没有可用的备份|

所有宕机几乎都是多处失效叠加的结果：数据丢了（存储故障或误操作），同时又没有可用的备份。打断链条上任何一环就能避免。高可用的手段自己也会失效，复制本来是为了减少宕机，用错了反而导致宕机。

把应用里重要和不重要的部分分开，只对更小的关键系统追求高可用，能省下不少工作。确定先处理什么，可以算**风险敞口**（risk exposure）= 失效概率 × 失效代价，列一张表，按风险敞口排序。

### 6.2 减少故障：提高 MTBF

**大部分宕机靠规范的变更管理、监控和日常维护就能避免，这部分投入的回报往往比建冗余更高。**

|做法|防住什么|
|---|---|
|变更要评估和测试：升级前检查兼容性，表结构和查询的改动不直接上线|最常见的宕机根源：缺乏变更管理|
|定期测试恢复流程，包括从备份恢复|以为有备份，其实恢复不了|
|监控磁盘空间、RAID 状态，只在真有问题时告警|磁盘写满；告警太多被当成噪音忽略|
|给文件系统预留空间，或放一个大的空文件，快满时删掉它|磁盘写满时没有腾挪余地|
|备库设只读，不让复制自动启动；定期校验主备一致性|在备库误写；不一致长期潜伏|
|最小权限，开发和生产服务器用不同的命名约定|误连到生产库执行语句|
|没有确实需要，就不用复制过滤、触发器等复杂特性|复杂特性带来的复制错误|
|归档并清理不再需要的数据|数据和索引膨胀，拖慢查询和维护|

### 6.3 冗余方案

**共享存储和磁盘复制保证的是数据还在，切换时备机要冷启动、做恢复；基于复制的方案备机一直在线，但异步、半同步复制有一道“玻璃天花板”；同步方案能做到零丢失，代价是写性能和对网络的要求。**

MySQL 的冗余比较难，因为没有数据的备机毫无用处，必须让备机拿到主机的数据。

|方案|原理|切换|会不会丢已提交的数据|主要问题|
|---|---|---|---|---|
|**共享存储**（SAN）|服务器和存储分离，主机挂了，备机挂载同一个文件系统启动 MySQL|要做文件系统检查、InnoDB 崩溃恢复和预热，慢|不丢，除非存储本身坏了|存储仍是单点；MySQL 崩溃把数据文件弄坏时备机也恢复不了；不能多个实例同时访问同一份数据|
|**磁盘复制**（DRBD）|Linux 内核模块，块级同步复制，主设备提交一个块前先在备用设备上记下|提升备用设备要几秒，还要加上文件系统和 MySQL 的恢复|不丢|只能主动-被动；每次小写入多一个网络往返；误操作和数据损坏会被完美复制，不能代替备份|
|**异步 / 半同步复制 + 切换工具**|备库一直在线重放，工具负责检测、提升备库、转移 IP，如 MHA|秒级到分钟级，取决于主备延迟|异步会丢没传出去的事务；半同步超时退化时也会丢|“玻璃天花板”：保证不了零丢失，节点之间也不对等|
|**组复制 / InnoDB Cluster**|事务提交前组内多数对顺序达成一致，自动检测故障、选主|自动|多数节点存活时不丢|至少三个节点；写入要跨节点通信|
|**Galera / Percona XtraDB Cluster**|写集合同步复制，任何节点可写，节点间乐观并发控制|自动|不丢|集群写速度由最慢的节点决定；多点写同一数据时死锁、回滚多；至少三个节点|
|**NDB Cluster**|无共享的分布式存储，按键哈希自动分片，同步复制|自动|不丢|不是 InnoDB，复杂查询支持差，读也要加锁；需要专门的管理技能|

**为什么说异步复制有“玻璃天花板”？** MHA 这类工具是一组脚本，监控主库，发现故障就选一个备库提升为主库，把其他备库指过去，再转移虚拟 IP。它看起来像集群，但底层仍是异步（或半同步）复制：主库上已经提交、还没传出去的事务，任何工具都找不回来；备库之间也不对等，有的落后、有的领先，提升谁、从哪个位点接上都要算。这类方案只适合可用性远比数据零丢失重要的业务，例如靠广告收入的内容网站，丢几条评论无所谓。很多人以为“一组虚拟 IP + 复制 + 管理脚本”就是真正的高可用，低估了严重故障后的恢复难度。复制的故障形式很多，自己写复制管理脚本更容易出错，不如用成熟的工具，并让有经验的人处理异常情况。

**InnoDB Cluster** 是官方用组复制搭的完整方案：用 MySQL Shell 的 AdminAPI 配置至少三个实例组成组复制；MySQL Router 自动把应用的请求路由到合适的实例；主库故障时，组复制把一个 secondary 提升为新主库，Router 检测到后把流量改到新主库，应用不用改配置。

**Galera 为什么至少要三个节点？** 它靠**法定人数**（quorum）防止脑裂：在线节点数达到多数时集群才提供服务，不在多数一侧的节点被踢出，重新加入前要重新同步。两个节点的集群坏一个，剩下的那个达不到多数，整个集群就停了。另一个特点是写入速度由最慢的节点决定：单个节点变慢的概率是 P，三节点集群变慢的概率约为 3P，所以节点硬件最好完全相同。

### 6.4 切换流量的方式

**备库提升为主库后，还要让应用连到新主库：虚拟 IP 对应用透明但限于同一网段，中间件不受网段限制但自己要做冗余，DNS 生效慢、不原子，不适合用来切换。**

|方式|做法|优点|局限|
|---|---|---|---|
|**虚拟 IP**|应用连一个逻辑 IP，主库失效时把这个 IP 转移到新主库上|对应用透明，不用改配置；可以原子地切换|所有机器要在同一网段；ARP 缓存可能让部分设备迟迟找不到 IP 的新位置；失灵的旧主库可能仍持有 IP，要强制关机或断网，即 STONITH（shoot the other node in the head），正式叫 fencing|
|**中间件代理**|proxy、端口转发、NAT 或负载均衡器控制应用到数据库的连接，故障时改转发目标|没有“各组件是否认同哪台是主库”的不确定性；能跨数据中心|代理自身是单点，要做冗余|
|**配置中心 / 服务发现**|应用从 ZooKeeper 这类组件读取当前主库地址，切换时更新|客户端直连架构下常用|应用要能感知变化并重连|
|**在应用中处理**|应用遇到外部察觉不到的错误时自己发起切换|灵活|应用越复杂越难整合，更适合把监控和降级做进应用|
|**改 DNS**|把域名指向新主库|简单|生效慢、不原子，DNS 到处被缓存，过期时间只是建议；不推荐|

### 6.5 切回与预热

**切过去之后还要能切回来，所以偏好配置对称的双 M；被动的备库只重放写、没服务过读，缓存是冷的，切过去可能扛不住生产流量。**

几个术语：计划内的切换叫 switchover；故障后的切换叫故障转移（failover）；修好后切回原来的服务器叫故障恢复（failback）。服务器不能自如地来回切换，故障转移就是死胡同，只是把下一次宕机推迟了。双 M 配置对等，故障转移和故障恢复是同一个操作反过来做；三台以上主库组成的环形结构就做不到。

冗余本身不提高可用性，它只在需要从故障中恢复时才用得上。另外两件事同样重要：

- **备库要预热。** 被动备库只重放写入，内存里缓存的数据页和线上读请求需要的不一样，切过去后大量查询要读盘，可能半个小时都扛不住流量。可以让它平时分担一部分读，或者把线上的读查询复制一份到它上面重放；能在重启时保存和恢复 buffer pool 的功能也能省下预热时间。
- **留余量、补备件。** 平时每台 MySQL 约 100 个连接，就把 `max_connections` 设成 200，一半服务器失效时剩下的仍能承接全部请求。故障转移后，在补回新的备机之前系统处于没有冗余的状态，要估算从头搭一台备机（装系统、复制数据）需要多久。

## 7 分库分表与冷热分离

**复制只能扩展读，每个从库都要重做全部写入；写入或容量扛不住时，只能把数据拆到多个库。分片的难点不在拆本身，而在分片键、全局 ID、跨分片查询和数据迁移；把很少访问的旧数据挪走的冷热分离，是比分片轻得多的办法。**

### 7.1 什么时候拆

**复制扩展不了写：20% 写入的负载涨到 4 倍，服务器要从 1 台涨到 17 台；但分片复杂又昂贵，常规优化都做完、确实碰到瓶颈再拆。**

设负载里 20% 是写、80% 是读，读写的开销相同，每台服务器每秒能处理 1000 次查询，读全部放到从库：

|总查询量|写|读|每个从库要重放的写|每个从库还能处理的读|需要的从库|
|---|---|---|---|---|---|
|1000|200|800|—|—|0（主库一台就够）|
|2000|400|1600|400|600|3|
|4000|800|3200|800|200|16|

查询量涨 4 倍，服务器从 1 台涨到 17 台（16 个从库加主库），而且主库也快到极限了。原因是每个从库都要把全部写入重放一遍，写的比例越高，加从库的收益掉得越快。双主两边都写也帮不上：写入仍要在两边各执行一遍，只是把串行重放的部分分给了两台。扩展写只能把数据切开，让每台服务器只写一部分。

拆之前要先确认：

- 慢 SQL、索引、分页、缓存、读写分离都已经做过；
- 单表行数、单库容量、连接数、写 QPS 确实接近瓶颈。“单表千万行”不是硬线，阈值取决于表结构、索引数量和硬件；
- 核心查询能被一个稳定的分片键覆盖；
- 业务能接受跨分片查询、分布式事务、数据迁移带来的复杂度。

还没到这一步时，可以先优化查询、换更好的硬件来赢得时间。典型的演进路径是：单实例 → 一主多从扩展读 → 按业务拆成用户库、订单库、商品库 → 对增长最快的数据分片。预计到规模时可以跳过中间步骤，从一开始就按分片设计，比事后改造容易得多。

### 7.2 垂直拆分与水平拆分

**垂直拆分按业务或按列拆，解决的是耦合和单表过宽；水平拆分按行拆到多个表或多个库，解决的是单表行数和单库写入。**

|方式|怎么拆|例子|解决什么|
|---|---|---|---|
|**垂直分库**|按业务把表拆到不同的库|用户库、订单库、商品库各自独立部署|单库的连接数、IO 压力；业务之间互相影响|
|**垂直分表**|把一张表的列拆成两张表|用户表里不常用的大字段拆到 user_ext|单行过宽，缓存利用率低|
|**水平分表**|同一张表的行按规则拆到同一个库的多张表|t_order_0 到 t_order_7|单表行数过多，索引变深|
|**水平分库**|同一张表的行按规则拆到多个库|db_0 到 db_3 各有一部分订单|单库的写入和存储上限|

水平分表通常和水平分库一起出现。按业务拆分有个局限：一个业务绑定在一个库上，就只能向上扩展，它长得足够大时还得再分片。大多数分片系统里还会有不分片的“全局”数据，如城市列表、配置表，放在单独的库里，配合缓存分担读压力。

### 7.3 分片键与分片算法

**分片键决定一行数据放在哪个分片，要让最频繁的查询只落在一个分片上；算法上，固定的哈希取模最简单，但扩容要搬大量数据，预设较多的逻辑分片再用映射表对应到物理库表，能把扩容变成改映射。**

选分片键的四个原则：

|原则|含义|反例|
|---|---|---|
|**共性**|覆盖大多数查询|按订单 id 分片，“查某个用户的订单列表”要扫所有分片|
|**离散**|数据和访问分布均匀，没有倾斜|按省份分片，几个人口大省的分片特别大|
|**稳定**|值不会变|按订单状态分片，状态一改就要搬数据|
|**扩展**|将来加分片时搬动的数据少|直接按物理库数取模，库数一变全部重算|

以订单表为例，有三条查询路径：用户查自己的订单列表（按 `user_id` 加时间或状态）、按订单号查详情（支付回调也是这样查）、商家后台查自己的订单。多数系统优先照顾用户的订单列表，按 `user_id` 分片：如果按订单 id 哈希，同一个用户的订单散落在各个分片，分页和排序都要跨分片。路由规则：

```
slot        = hash(user_id) % (db_count * table_count)
db_index    = slot / table_count        -- 除以每个库的表数，不是库数
table_index = slot % table_count
```

设 4 个库、每库 8 张表，共 32 个分片。某用户的 `hash(user_id) % 32 = 19`，`db_index = 19 / 8 = 2`，`table_index = 19 % 8 = 3`，他的订单都在 2 号库的 `t_order_3` 里。`user_id` 如果来自 Snowflake 或号段，低位不一定均匀，要先哈希再取模。

另外两条查询路径要单独解决：按订单号查，要么维护一张“订单号 → 用户分片”的路由表，要么在生成订单号时把用户的分片号写进订单号的固定位置；商家查询频率低的，交给 Elasticsearch、ClickHouse 这类系统并限定时间范围，频率高的，另建一张按 `seller_id` 分片的商家订单索引表。订单明细表要和订单表用同一个路由规则，关联查询的条件里也要带上分片键，否则还是会跨分片。

常见的分片算法：

|算法|做法|优点|缺点|
|---|---|---|---|
|**哈希取模**|`hash(key) % N`|分布均匀，实现简单，可以直接写在应用里|范围查询要扫所有分片；N 一变，大部分数据换位置|
|**范围**|按 id 或时间分段，如 id 1～299999 一张表|范围查询方便|新数据集中写最后一段，容易成热点|
|**一致性哈希**|分片键和节点都映射到一个环上，顺时针归属|加减节点只影响相邻一段|更适合缓存和 KV 存储，关系型分库分表里用得少|
|**映射表**|一张表记录每个分片键在哪个分片，如 `user_to_shard(user_id, shard_id)`|位置可以任意调整，容易做均衡，能把冷热不同的数据放到不同硬件|每次查询多一次查找，映射表本身要缓存、要高可用|
|**逻辑分片 + 映射**|先哈希到固定数量的逻辑分片（如 512 或 1024 个），再用映射表把逻辑分片对应到物理库表|兼顾简单和灵活：扩容时迁移整个逻辑分片、改映射，不改取模规则|逻辑分片数一开始就要定够|
|**显式分配**|插入时由应用选分片，把分片号编码进 id，如 BIGINT 的高位放分片号|拿到 id 就知道数据在哪，不用查映射|分配固定，难以再均衡；已有数据很难改造|

分片和物理节点不必一一对应。分片应该远小于节点的容量，一个节点放多个分片：小分片做备份恢复、改表结构都更快（100GB 的表切成 100 个 1GB 的分片，加索引的总时间更短，每次 `alter table` 也只锁 1GB 数据），迁移时也可以整个分片搬走。一个经验标准是，日常维护操作在一个分片上能在 5～10 分钟内完成。

### 7.4 全局 ID

**分库之后每个库的自增 id 会重复，需要全局唯一的 id；做 InnoDB 主键时要的是趋势递增、尽量短，常用号段和 Snowflake，随机的 UUID 不适合。**

|方案|做法|优点|缺点|
|---|---|---|---|
|**错开自增步长**|`auto_increment_increment` 设成库数、`auto_increment_offset` 各不相同，两个库时一个全是奇数、一个全是偶数|简单，不依赖额外节点|加库、调整角色、灾难恢复时容易配错而产生重复|
|**单独的发号库**|建一张只有自增列的表，`REPLACE INTO sequence_id(stub) VALUES ('stub'); SELECT LAST_INSERT_ID();`|有序，实现简单|每取一个号都访问数据库，并发低，发号库是单点|
|**号段**|一次从数据库领一段号（如 100 个）放在内存里发，用完再领|数据库压力小，性能高，趋势递增|实例重启会浪费没发完的号段（跳号，但不影响唯一性）|
|**Redis 自增**|`INCR` 一个 key|很快|持久化和主从切换都可能让 id 回退，核心业务主键慎用|
|**Snowflake**|64 位 = 1 位符号 + 41 位毫秒时间戳 + 10 位机器标识 + 12 位序列号|本地生成，不依赖中心节点，趋势递增|依赖时钟，时钟回拨会产生重复；机器标识要分配和回收|
|**UUID**|128 位，v4 随机，v7 高 48 位是毫秒时间戳|本地生成，无需协调|太长，做主键让二级索引都变大；v4 无序，随机插入导致大量页分裂；v7 趋势有序，但仍是 128 位|
|**复合值 / 显式分配**|分片号加分片内的自增值拼成 id|id 本身带着分片信息|分配固定，难做再均衡|

号段模式的关键是多个发号实例并发领号时不能领到同一段，用版本号做乐观锁：

```sql
select current_max_id, step, version from sequence_id_generator where biz_type = 'order';
-- 假设读到 current_max_id=0、step=100、version=1
update sequence_id_generator
  set current_max_id = current_max_id + step, version = version + 1
  where version = 1 and biz_type = 'order';
-- 影响 1 行：领到 (0, 100]，即 1～100；影响 0 行：被别的实例抢先，重新读再试
```

主备部署时，领号的更新必须走主库，而且切换后不能回到旧的 `current_max_id`，否则会发出重复的号。号码不连续不是问题：号段、Snowflake 都会跳号，连续的 id 反而会暴露每天的订单量；要排序用创建时间字段。不能容忍重复的场景，最后仍要靠数据库的唯一约束兜底。

### 7.5 分片带来的问题

**拆分之后，单库里理所当然的 join、事务、唯一约束、排序分页都要重新解决。**

|问题|原因|常见处理|
|---|---|---|
|跨分片 join|关联的数据在不同的库|在业务层分别查询再组装；关联的表用同一个分片键；少量稳定字段冗余到主表|
|跨分片事务|一个事务改了多个库|分布式事务，见[《MySQL事务》](4%20MySQL事务)|
|唯一约束|唯一索引只保证分片内唯一|手机号、用户名这类全局唯一字段，另建全局唯一索引表或先预占|
|没有分片键的查询|不知道数据在哪个分片，只能广播到所有分片再合并|补路由表、冗余索引表，或交给搜索引擎|
|跨分片排序、分页|查第 1000 页时，每个分片都要返回前 1000 页的候选数据，再在内存里归并|限制最大页数，改用游标翻页，或用同步好的宽表|
|扩容|`hash(key) % 32` 改成 `% 64`，大部分数据要换位置|用固定数量的逻辑分片加映射表，或用能自动重新均衡的数据库|
|运维|DDL、备份、数据订正、容量评估都要覆盖所有库表|工具化、批量化|

外键也不能跨分片，只能由应用检查引用关系，或者只在分片内使用。

选型上有两条路：一是在 MySQL 前面加一层做路由、改写和结果归并，不改数据库本身，如 ShardingSphere，它有 JDBC（以 jar 包接入，少一跳网络，适合 Java）和 Proxy（独立部署，走 MySQL 协议，适合多语言，多一层运维）两种形态；二是换成原生分布式的数据库，如 TiDB，按 key 的范围切成 Region，超过阈值自动拆分并调度到不同节点，省去手工路由和迁移，但自增主键、时间递增的键仍会形成写热点，还要评估 SQL 兼容性和迁移成本。

### 7.6 数据迁移

**从单库迁到分片库，难点在迁移期间业务还在写；数据量大时用全量回灌加 CDC 增量追平、短暂停写再切换，“追平”要看目标库实际应用到的位点，校验不能只比行数。**

|方案|做法|适用|
|---|---|---|
|**停写全量迁移**|停止写入，全量导出导入，切换|数据量小，能接受较长的停写窗口|
|**全量 + 增量 + 短暂停写**|先全量回灌，再用 CDC（订阅 binlog）追增量，追平后短暂停写切换|数据量大，能接受秒级到分钟级的停写|
|**应用层双写**|改造所有写路径，同时写新旧两边|不能接受停写|

双写不是天然原子的：一边写成功、另一边失败时，必须事先规定哪边是权威数据、失败怎么补。全量加增量的流程：

1. 准备目标库：分片规则、索引、唯一约束、字符集、全局 id 方案；
2. 用一致性快照导出全量，并记下快照对应的 binlog 位点，增量从这个位点开始订阅。不能等全量导完再从当前位点订阅，中间的变更就漏了；
3. 分批回灌全量，同时追增量。要防止旧的全量记录覆盖已经同步过来的新版本；
4. 按主键范围分块校验，再用影子读对比新旧两边的查询结果；
5. 停止旧库写入，等在途事务执行完；
6. 等目标库应用到最终位点，做最后一次校验；
7. 切换路由。

几个容易出错的地方：

- **追平要看目标库实际应用到的位置。** `Seconds_Behind_Source=0` 不等于一致，接收线程落后时它也可能是 0（见 2.1）。
- **校验不能只比行数。** 按主键范围分块比较行数和校验和，再比对业务总额、状态分布、关键查询的结果；只看最近几秒 `update_time` 变化的行，会漏掉物理删除。
- **同步程序要幂等。** 同一条记录的事件要按顺序应用，或者用业务版本号拒绝旧事件。
- **回滚要提前演练。** 新库一旦接受写入，旧库就落后了；没有演练过反向同步，就不能承诺出问题时无损切回。

### 7.7 冷热分离

**按访问频率把很少访问的旧数据迁到更便宜的存储上，热库变小，查询、备份、改表都更快；难点是跨库迁移时的一致性，和冷热数据混在一起时怎么查。**

不分片也能让热库变小。InnoDB 按页缓存数据，一页里放 100 个用户、其中只有 10 个活跃时，缓存这一页就浪费了 90% 的内存；把活跃和不活跃的数据分开存，同样大小的缓冲池能装下多得多的热数据。冷热的划分有两个维度：

|维度|例子|适合|
|---|---|---|
|**时间**|下单 90 天前的订单算冷数据|访问频率随时间衰减的数据，实现最简单|
|**访问频率**|浏览量低于阈值的文章算冷数据|价值和时间无关的数据，要额外记录访问次数|

实际多以时间为主、频率为辅。数据量大时可以分多层：

|层级|范围（以订单为例）|存储|
|---|---|---|
|热|最近 30 天，加上所有未完成的订单|MySQL 热库，SSD|
|温|30～90 天|MySQL 温库，HDD|
|冷|90 天～3 年|独立冷库或对象存储|
|归档|3 年以上|对象存储，只保留汇总|

**迁移方式**有三种：业务写入时就判断冷热直接路由，侵入太大，几乎不用；任务调度定时扫描热库、批量迁移，最常用，适合按时间划分；监听 binlog 准实时迁移，对业务无侵入，适合按访问频率划分。定时扫描要注意，`select * from t_order where create_time < '…' limit 10000` 这样的大范围扫表会把大量冷数据读进缓冲池，挤掉真正的热数据（缓冲池的 LRU 怎么防这种扫描，见[《MySQL体系结构》](1%20MySQL体系结构)），所以要按主键范围分批、控制每批大小、放在低峰期。

**迁移的一致性。** 冷库和热库通常是不同的实例，写冷库的 `insert` 和删热库的 `delete` 不能放进同一个本地事务。常用状态标记加幂等：给热表加一个 `migrate_status` 字段，0 未迁移、1 迁移中、2 已迁移。

```sql
-- ① 标记为迁移中，只有状态为 0 的行能被标记
update t_order set migrate_status = 1 where id = ? and migrate_status = 0;
-- ② 应用读出这一行，写进冷库；insert ignore 保证重复执行不出错
insert ignore into t_order_cold (...) values (...);
-- ③ 标记为已迁移
update t_order set migrate_status = 2 where id = ? and migrate_status = 1;
-- ④ 确认冷库数据无误后，再从热库删除
delete from t_order where id = ? and migrate_status = 2;
```

每一步都能重复执行，中途失败了从头再跑一遍也不会出错；长时间停在状态 1 的记录，由定时任务重置或告警。`migrate_status` 的区分度很低，要配合 `(create_time, migrate_status)` 这样的联合索引限定扫描范围。另外，InnoDB 的 `delete` 只把记录标记为删除，空间不还给操作系统，热库删掉大量数据后，要在低峰期用 `optimize table` 或 `alter table … engine=InnoDB` 重建表才能回收空间。

**冷数据被访问时**，多数场景选择不把数据迁回热库，而是查冷库再放进缓存，偶发的查询缓存几分钟就够了。冷热都要查的请求（如年度报表），要么分别查再在应用层合并，要么限制时间范围；全局排序分页如 `order by create_time limit 10000, 20` 要从冷热库各取 10020 条在内存里归并，偏移越大越危险。冷热分离和分区表不同：分区表的所有分区都在同一个实例上，分不开存储介质。

## 参考资料

1. 林晓斌，[《MySQL 实战 45 讲》](https://time.geekbang.org/column/intro/100020801)：《24 | MySQL是怎么保证主备一致的？》、《25 | MySQL是怎么保证高可用的？》、《26 | 备库为什么会延迟好几个小时？》、《27 | 主库出问题了，从库怎么办？》、《28 | 读写分离有哪些坑？》、《29 | 如何判断一个数据库是不是出问题了？》、《36 | 为什么临时表可以重名？》、《38 | 都说InnoDB好，那还要不要使用Memory引擎？》、《44 | 答疑文章（三）：说一说这些好问题》
2. JavaGuide，[《JavaGuide（Java 面试 & 后端通用知识体系）》](https://javaguide.cn/)：《读写分离和分库分表详解》、《数据冷热分离详解》、《分布式 ID 生成方案详解：UUID、Snowflake、号段模式、Leaf 与 Tinyid 对比》
3. [MySQL 官方文档](https://dev.mysql.com/doc/)：8.0 参考手册《What Is New in MySQL 8.0》；8.4 参考手册《What Is New in MySQL 8.4》、《Semisynchronous Replication》、《Group Replication Background》、《Position-Based Synchronization Functions》、《SHOW REPLICA STATUS Statement》、《Replication and AUTO_INCREMENT》；MySQL Shell 8.4 文档《MySQL InnoDB Cluster》
4. 姜承尧，《MySQL 技术内幕：InnoDB 存储引擎（第 2 版）》
5. Baron Schwartz、Peter Zaitsev、Vadim Tkachenko，《高性能 MySQL（第 3 版）》
