---
{"dg-publish":true,"permalink":"/技术/基础/数据库/2 MySQL日志/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 476" width="900" height="476" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>MySQL日志全文结构</title>
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="475" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="250" y="16" width="400" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="41" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">MySQL 日志</text>
<line x1="450" y1="56" x2="450" y2="70" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="70" width="860" height="52" rx="6" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="91" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">1 WAL 与三种日志的分工</text>
<text x="450" y="112" font-size="11.5" fill="#6b7280" text-anchor="middle">先写日志、后写数据页 · redo 管崩溃不丢 · binlog 管复制和恢复 · undo 管回滚和多版本</text>
<rect x="20" y="138" width="860" height="192" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="34" y="159" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">提交时：两份日志怎么落盘、怎么保持一致</text>
<rect x="36" y="170" width="250" height="70" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="161" y="191" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 redo log</text>
<text x="161" y="211" font-size="11.5" fill="#4b5563" text-anchor="middle">物理日志 · 循环写 · LSN</text>
<text x="161" y="229" font-size="11.5" fill="#4b5563" text-anchor="middle">innodb_flush_log_at_trx_commit</text>
<rect x="36" y="252" width="250" height="70" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="161" y="273" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">3 binlog</text>
<text x="161" y="293" font-size="11.5" fill="#4b5563" text-anchor="middle">逻辑日志 · 追加写 · 三种格式</text>
<text x="161" y="311" font-size="11.5" fill="#4b5563" text-anchor="middle">binlog cache · sync_binlog</text>
<rect x="330" y="170" width="260" height="152" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="460" y="214" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">4 两阶段提交与崩溃恢复</text>
<text x="460" y="240" font-size="11.5" fill="#4b5563" text-anchor="middle">prepare → 写 binlog → commit</text>
<text x="460" y="262" font-size="11.5" fill="#4b5563" text-anchor="middle">按 XID 查 binlog 定提交还是回滚</text>
<text x="460" y="284" font-size="11.5" fill="#4b5563" text-anchor="middle">doublewrite 修复写坏的页</text>
<rect x="634" y="170" width="230" height="152" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="749" y="214" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">5 组提交与“双 1”</text>
<text x="749" y="240" font-size="11.5" fill="#4b5563" text-anchor="middle">一次 fsync 带走一组事务</text>
<text x="749" y="262" font-size="11.5" fill="#4b5563" text-anchor="middle">“双 1”下的两次刷盘</text>
<text x="749" y="284" font-size="11.5" fill="#4b5563" text-anchor="middle">什么时候可以放宽</text>
<path d="M286 205 H308 V246" fill="none" stroke="#2563eb" stroke-width="1.5"/>
<path d="M286 287 H308 V246" fill="none" stroke="#2563eb" stroke-width="1.5"/>
<line x1="308" y1="246" x2="328" y2="246" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="590" y1="246" x2="632" y2="246" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="20" y="346" width="860" height="116" rx="8" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="34" y="367" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">提交之后：后台收尾</text>
<rect x="36" y="378" width="404" height="72" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="238" y="404" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">6 undo log 与 purge</text>
<text x="238" y="428" font-size="11.5" fill="#4b5563" text-anchor="middle">回滚 · 版本链是 MVCC 的基础 · 回滚段 · purge · 长事务</text>
<rect x="460" y="378" width="404" height="72" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="662" y="404" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">7 刷脏页与“抖一下”</text>
<text x="662" y="428" font-size="11.5" fill="#4b5563" text-anchor="middle">四种触发时机 · io_capacity 与脏页比例 · 刷邻接页 · 抖动案例</text>
</svg>


|章节|说明|
|---|---|
|**1 WAL 与三种日志的分工**|InnoDB 先写日志、后写数据页：redo 保证崩溃后不丢，binlog 用于复制和恢复，undo 用于回滚和多版本，三者在层次、内容、写法上各不相同。|
|**2 redo log**|redo 是按页记录修改的物理日志，以 512 字节的块顺序、循环写入；提交时落不落盘由 `innodb_flush_log_at_trx_commit` 决定，只有取 1 才不丢已提交事务。|
|**3 binlog**|binlog 是 Server 层的逻辑日志，追加写、不覆盖；格式选 row 最稳妥，提交时从线程私有的 binlog cache 一次写进文件，何时 fsync 由 `sync_binlog` 决定。|
|**4 两阶段提交与崩溃恢复**|redo 拆成 prepare 和 commit 两步，中间写 binlog；崩溃后只有 prepare 的事务拿 XID 去 binlog 里找，binlog 完整就提交、否则回滚；页写坏一半靠 doublewrite 修复。|
|**5 组提交与“双 1”**|“双 1”下每个事务提交要等两次 fsync，组提交让一次 fsync 带走一组事务；IO 扛不住时可以有代价地放宽，但不要设成 0。|
|**6 undo log 与 purge**|undo 是按行记录反向操作的逻辑日志，放在回滚段里；insert undo 提交即可丢弃，update undo 要等没有读视图需要它才由 purge 清理，长事务会让它越积越多。|
|**7 刷脏页与“抖一下”**|WAL 把写数据页推迟成刷脏页；平时后台按磁盘能力慢慢刷，redo 写满或一次要淘汰太多脏页时，更新和查询就会卡一下。|

## 1 WAL 与三种日志的分工

**InnoDB 用 WAL 先写日志、后写数据页：redo 保证崩溃后已提交的修改不丢，binlog 用于复制和按时间点恢复，undo 用于回滚和多版本，redo 和 binlog 再靠两阶段提交保持一致。**

全篇跟着同一条语句走：表 `T` 有主键 `ID` 和一个普通列 `c`，里面已有一行 `(2, 0)`，给它的 `c` 加 1。

```sql
create table T(ID int primary key, c int);
insert into T values (2, 0);
update T set c=c+1 where ID=2;   -- 执行后这一行变成 (2, 1)
```

### 1.1 为什么要先写日志

**直接改磁盘上的数据页是随机写，写日志是顺序写；WAL 先把“改了什么”顺序记进日志、在内存里改好页就返回，数据页留给后台以后批量刷，更新才能又快又不丢。**

**WAL（Write-Ahead Logging，预写日志）** 像小酒馆掌柜记账：来了赊账的客人，先在门口的粉板上记一笔，等不忙了再誊到账本上，而不是每来一个人都翻出厚账本找到那一页去改。粉板就是 redo log，账本就是磁盘上的数据文件。

|做法|这条 update 要写什么|代价|
|---|---|---|
|**直接写数据页**|找到 `ID=2` 所在的 16KB 数据页，改完整页写回磁盘|只改了几个字节也要写 16KB；各个页散落在表空间各处，每次都是随机写|
|**先写日志（WAL）**|改 Buffer Pool 里的页，再追加一条几十字节的 redo|redo 小，而且顺序写；脏页由后台攒着批量刷，高峰期的 IO 也被削平|

WAL 下一次修改其实要写两次磁盘：先写日志，以后再写数据页。只要日志落了盘，这次修改就算持久了；数据页还没刷时崩溃，重启后可以用日志把修改补回来。这种“异常重启后已提交的修改不丢”的能力叫 **crash-safe**。

**为什么不每次都刷数据页？** 热点集中在少数页时，同一页会被反复整页写回，开销太大；刷到一半宕机还可能把页写坏。反过来，也不能只写日志、永远不刷页：内存装不下全部数据，日志也不能无限增长，而且日志越长，崩溃后要重放的就越多。所以 WAL 总是和“刷脏页”配在一起，见第 7 章。

### 1.2 三种日志对比

**redo 和 undo 是 InnoDB 自己的日志，binlog 是 Server 层所有引擎共用的日志；redo 记页的物理修改，binlog 和 undo 记行的逻辑变化。**

|对比项|redo log|binlog|undo log|
|---|---|---|---|
|**所在层**|InnoDB 引擎层|Server 层，所有引擎的修改都写|InnoDB 引擎层|
|**日志类型**|物理日志：哪个页的哪个位置改成了什么|逻辑日志：语句原文，或行改动前后的值|逻辑日志：怎样把一行改回去|
|**这条 update 记成什么**|“`ID=2` 所在页的某个偏移处，`c` 写成 1”，外加写 undo 页的那部分修改|statement 格式记语句原文；row 格式记“`ID=2` 这行 `c` 从 0 变成 1”|“把 `ID=2` 这行的 `c` 改回 0”|
|**怎么写**|固定大小，循环写，旧内容会被覆盖|追加写，一个文件写满换下一个，不覆盖|写在回滚段的 undo 页里，没人用了由 purge 回收|
|**什么时候写**|事务执行过程中不断写|提交时把整个事务一次写入|修改记录时生成|
|**主要用途**|崩溃恢复|主从复制、按时间点恢复、给下游系统同步数据|回滚、MVCC 读旧版本|
|**保证 ACID 的哪一项**|持久性|—|原子性|

一致性不靠哪一份日志单独保证，它是原子性、隔离性、持久性共同的结果；隔离性靠锁和 MVCC，见[《MySQL事务》](4%20MySQL事务)。

同一个东西在不同资料里叫法不同：

|本文用词|英文|其他叫法|
|---|---|---|
|**redo log**|redo log|重做日志、事务日志|
|**binlog**|binary log|二进制日志、归档日志|
|**undo log**|undo log|回滚日志|
|**两阶段提交**|two-phase commit|内部 XA|
|**组提交**|group commit|批量提交|
|**doublewrite**|doublewrite|两次写、双写缓冲|
|**检查点**|checkpoint|—|

### 1.3 为什么要两份日志

**binlog 恢复不了数据页，redo 循环写留不下历史，所以 redo 管崩溃恢复、binlog 管归档和复制，谁也替代不了谁；往回撤则要靠 undo。**

两份日志是历史造成的：MySQL 最早的引擎 MyISAM 没有崩溃恢复能力，Server 层的 binlog 只能用来归档；InnoDB 由另一家公司以插件形式接入 MySQL，自带 redo log 来实现 crash-safe。

|问题|回答|例子|
|---|---|---|
|**只用 binlog 做崩溃恢复行不行？**|不行。WAL 下事务写完内存和日志就算提交，数据页可能还没刷盘；binlog 记的是逻辑操作，系统不知道哪些已提交事务的页还没落盘，也不会再拿 binlog 去重放它们。让 binlog 去记页的修改，就等于又造了一个 redo|事务 1（就是这条 update）已提交，binlog1 写好了，但 `c=1` 的页还在内存里；事务 2 写完 binlog2、还没提交时崩溃。重启后事务 2 回滚，可以用 binlog2 补上；事务 1 改的页却丢了，binlog1 不会被重放|
|**把整个事务重放一遍行不行？**|也不行。一个事务可能改了多个页，崩溃时有的已落盘、有的没有；整体再执行一遍，会把已经落盘的页再改一次|`c=c+1` 所在的页如果已经落盘，再执行一次就变成 `c=2`|
|**只用 redo 行不行？**|只看崩溃恢复可以，关掉 binlog 也是 crash-safe 的。但 redo 循环写，旧日志会被覆盖，留不下历史|要恢复到半个月前的某一秒，redo 早就被覆盖了；主从复制、数据分析系统消费变更，也都靠 binlog|
|**有了 redo 和 binlog，还要 undo 做什么？**|redo 只会往前重做，不会撤销。事务执行一半要回滚、崩溃时没提交的事务要撤掉，都靠 undo；MVCC 读旧版本也靠它|事务里把 `c` 改成 1 后执行 `rollback`，靠 undo 里记的旧值 0 改回去|

### 1.4 一条 update 的完整过程

**这条 update 先在内存里改好页、记下 undo 和 redo，提交时按“redo prepare → 写 binlog → redo commit”的顺序落盘，数据页留给后台以后再刷。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 776" width="900" height="776" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>一条 update 的执行过程</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="775" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" font-weight="bold">一条 update 的执行过程：update T set c=c+1 where ID=2</text>
<rect x="20" y="50" width="400" height="636" rx="8" fill="#f8fafc" stroke="#e5e7eb"/>
<rect x="440" y="50" width="440" height="636" rx="8" fill="#f0f9ff" stroke="#e0f2fe"/>
<text x="220" y="76" font-size="13.5" fill="#374151" text-anchor="middle" font-weight="bold">执行器（Server 层）</text>
<text x="660" y="76" font-size="13.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">InnoDB（存储引擎层）</text>
<rect x="40" y="100" width="360" height="44" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="56" y="127" font-size="13" fill="#1f2937">① 调引擎接口：取 ID=2 这一行</text>
<rect x="460" y="164" width="400" height="54" rx="6" fill="#ffffff" stroke="#60a5fa" stroke-width="1.2"/>
<text x="476" y="186" font-size="13" fill="#1f2937">② 按主键索引树找到 ID=2 这一行</text>
<text x="476" y="206" font-size="13" fill="#1f2937">页不在 Buffer Pool 就先从磁盘读入，返回 (2, 0)</text>
<rect x="40" y="238" width="360" height="44" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="56" y="265" font-size="13" fill="#1f2937">③ c 从 0 加到 1，调引擎接口写入 (2, 1)</text>
<rect x="460" y="302" width="400" height="78" rx="6" fill="#ffffff" stroke="#60a5fa" stroke-width="1.2"/>
<text x="476" y="324" font-size="13" fill="#1f2937">④ 生成 undo，记下 c 的旧值 0</text>
<text x="476" y="346" font-size="13" fill="#1f2937">改内存里的页：c = 1，这一页成了脏页</text>
<text x="476" y="368" font-size="13" fill="#1f2937">把修改写进 redo log buffer</text>
<rect x="790" y="312" width="56" height="20" rx="10" fill="#d1fae5" stroke="#10b981"/>
<text x="818" y="326" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="bold">undo</text>
<rect x="790" y="340" width="56" height="20" rx="10" fill="#dbeafe" stroke="#3b82f6"/>
<text x="818" y="354" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">redo</text>
<line x1="20" y1="400" x2="880" y2="400" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="6 4"/>
<rect x="246" y="389" width="408" height="22" rx="4" fill="#ffffff"/>
<text x="450" y="405" font-size="12" fill="#4b5563" text-anchor="middle">提交阶段：自动提交的语句紧接着做，显式事务等执行 commit 时才做</text>
<rect x="460" y="420" width="400" height="54" rx="6" fill="#ffffff" stroke="#60a5fa" stroke-width="1.2"/>
<text x="476" y="442" font-size="13" fill="#1f2937">⑤ redo 写成 prepare 状态并落盘</text>
<text x="476" y="462" font-size="13" fill="#1f2937">告诉执行器可以提交</text>
<rect x="772" y="437" width="74" height="20" rx="10" fill="#dbeafe" stroke="#3b82f6"/>
<text x="809" y="451" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">prepare</text>
<rect x="40" y="494" width="360" height="44" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="56" y="521" font-size="13" fill="#1f2937">⑥ 生成这条语句的 binlog 并写盘</text>
<rect x="326" y="506" width="62" height="20" rx="10" fill="#fef3c7" stroke="#d97706"/>
<text x="357" y="520" font-size="11.5" fill="#92400e" text-anchor="middle" font-weight="bold">binlog</text>
<rect x="460" y="558" width="400" height="54" rx="6" fill="#ffffff" stroke="#60a5fa" stroke-width="1.2"/>
<text x="476" y="580" font-size="13" fill="#1f2937">⑦ 执行器调提交接口</text>
<text x="476" y="600" font-size="13" fill="#1f2937">redo 改成 commit 状态，事务提交完成</text>
<rect x="772" y="575" width="74" height="20" rx="10" fill="#dbeafe" stroke="#3b82f6"/>
<text x="809" y="589" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">commit</text>
<rect x="40" y="632" width="360" height="40" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="56" y="657" font-size="13" fill="#1f2937">⑧ 返回客户端：更新成功</text>
<path d="M400 122 H520 V162" fill="none" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<path d="M460 191 H340 V236" fill="none" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<path d="M400 260 H520 V300" fill="none" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<path d="M660 380 V418" fill="none" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<path d="M460 447 H340 V492" fill="none" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<path d="M400 516 H520 V556" fill="none" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<path d="M460 585 H340 V630" fill="none" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="30" y="708" font-size="12.5" fill="#6b7280" font-weight="bold">之后由后台完成，不在这条语句的执行路径上</text>
<rect x="40" y="720" width="400" height="40" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="240" y="745" font-size="12.5" fill="#4b5563" text-anchor="middle">c = 1 的脏页找机会刷回磁盘（第 7 章）</text>
<rect x="460" y="720" width="400" height="40" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="5 4"/>
<text x="660" y="745" font-size="12.5" fill="#4b5563" text-anchor="middle">没有读视图再需要旧版本时，purge 清理 undo（第 6 章）</text>
</svg>


|步骤|谁做|做什么|留下了什么|
|---|---|---|---|
|**①**|执行器|调引擎接口，要 `ID=2` 这一行|—|
|**②**|InnoDB|按主键索引树找到这一行。页已经在 Buffer Pool 里就直接返回，不在就先从磁盘读进内存|—|
|**③**|执行器|把 `c` 从 0 加到 1，调引擎接口写入新行 `(2, 1)`|—|
|**④**|InnoDB|生成 undo 记下旧值 0；改内存里的页，这一页成了脏页；把修改写进 redo log buffer|undo、redo（还在内存里）|
|**⑤**|InnoDB|redo 写成 prepare 状态并落盘，告诉执行器可以提交|redo（prepare）|
|**⑥**|执行器|生成这条语句的 binlog 并写盘|binlog|
|**⑦**|执行器 → InnoDB|调引擎的提交接口，InnoDB 把 redo 改成 commit 状态，事务提交完成|redo（commit）|
|**之后**|后台线程|找机会把 `c=1` 的脏页刷回磁盘；旧版本没人再需要时，purge 清理 undo|见第 7 章、第 6 章|

⑤～⑦ 就是**两阶段提交**：redo 的写入拆成 prepare 和 commit 两步，中间夹着写 binlog，第 4 章专门讲。表里的“落盘”指“双 1”配置下的行为，见第 5 章。

这条 update 没有显式开事务，InnoDB 自动开启、自动提交，④ 之后紧接着就是 ⑤～⑦；如果放在 `begin … commit` 里，④ 随每条语句发生，⑤～⑦ 要等执行 `commit` 语句时才做。要分清两个“commit”：SQL 里的 `commit` 语句触发整个提交过程，两阶段提交里的 commit 只是这个过程的最后一步。

## 2 redo log

**redo 是 InnoDB 按页记录修改的物理日志，以 512 字节的块顺序、循环写入，用 LSN 标出写到哪、刷到哪；写满了就得停下来刷脏页，提交时落不落盘由 `innodb_flush_log_at_trx_commit` 决定。**

### 2.1 redo 记什么

**一条 redo 只记“哪个表空间的哪个页做了什么修改”，不记整页内容，所以写得少、重放快，同一段 redo 也不会把一个页改两次。**

每条 redo 记录的结构相同：

|字段|内容|例子|
|---|---|---|
|`redo_log_type`|日志类型，1 字节；到 InnoDB 1.2 共有 51 种|页上插入一条记录是 `MLOG_REC_INSERT`，删除一条是 `MLOG_REC_DELETE`|
|`space`|表空间 ID，压缩存储|表 `T` 所在的表空间|
|`page_no`|页号，压缩存储|`ID=2` 所在的那个叶子页|
|`redo_log_body`|这次修改的具体内容，随类型变化，恢复时调用对应的函数解析|在页内某个偏移处，把 `c` 写成 1|

一条语句往往对应多条 redo。这条 update 除了改 `ID=2` 所在的聚簇索引页，还在 undo 页里写了一条 undo，undo 页的修改同样要记 redo；如果 `c` 上有普通索引，二级索引页的修改也各记一条；插入时碰上页分裂，分裂涉及的每个页都要记。

redo 和 binlog 最关键的两个差别，都来自“物理日志”这一点：

- **重放快**：redo 直接告诉 InnoDB 改哪个页的哪个位置，不用解析 SQL、走索引找行，崩溃恢复比用 binlog 这种逻辑日志快得多。
- **不会重复应用**：页头记着最后修改它的 LSN，已经应用过的 redo 会被跳过（见 2.2），所以 redo 应用一次和应用多次结果一样。binlog 没有这种保护，即使是 row 格式，同一段 binlog 重放两次，insert 会再插一遍，`c=c+1` 会再加一次。

redo 不记整页，前提是页本身完好；页写坏一半的问题靠 doublewrite 解决，见 4.4。

### 2.2 log block 与 LSN

**redo 以 512 字节的 log block 为单位写盘，和磁盘扇区一样大，一块要么写全、要么没写；LSN 是 redo 的字节编号，同时标记日志写到哪、页改到哪、检查点推到哪。**

redo log buffer 和 redo 文件都由 512 字节的 **log block** 组成，一个页产生的 redo 超过一块，就拆到多块里。

|部分|大小|内容|
|---|---|---|
|**块头**|12 字节|块号 `LOG_BLOCK_HDR_NO`（4 字节）、块内已用字节数 `LOG_BLOCK_HDR_DATA_LEN`（2 字节）、块内第一条新日志的偏移 `LOG_BLOCK_FIRST_REC_GROUP`（2 字节）、写入时的检查点序号 `LOG_BLOCK_CHECKPOINT_NO`（4 字节）|
|**日志内容**|496 字节|redo 记录本身|
|**块尾**|4 字节|整块的校验和|

块和扇区一样大，写入本身是原子的，所以 redo 自己不需要 doublewrite。

**LSN（Log Sequence Number，日志序列号）** 是一个 8 字节、单调递增的数，单位是字节，每写入 n 字节 redo，LSN 就加 n。它有三重含义：

|含义|记在哪|例子|
|---|---|---|
|**redo 写到了哪**|全局的当前 LSN|写这条 update 之前 LSN 是 1000，它产生 100 字节 redo，LSN 变成 1100|
|**页改到了哪**|每个数据页头部的 `FIL_PAGE_LSN`|`ID=2` 所在页这次修改后，页头 LSN 是 1100；这一页刷盘后，磁盘上的页头也是 1100|
|**检查点推到了哪**|redo 文件头里的 checkpoint|checkpoint 是 1000，表示 1000 之前的 redo 对应的脏页都已刷盘，崩溃恢复从 1000 开始|

`show engine innodb status` 的 LOG 一段能看到这三个值：`Log sequence number` 是当前 LSN，`Log flushed up to` 是已经刷到 redo 文件的 LSN，`Last checkpoint at` 是检查点的 LSN。生产环境里三者一般依次递减。

**恢复时怎么用 LSN？** 假设这条 update 提交后、页还没刷盘时宕机：磁盘上 `ID=2` 所在页的页头 LSN 还是以前的值，比如 900，而 redo 里有到 1100 的日志，于是把 1000～1100 这段应用到这一页。如果这一页恰好在宕机前已经被刷过，页头 LSN 是 1100，这段 redo 直接跳过。

### 2.3 循环写：write pos 与 checkpoint

**redo 文件组大小固定、首尾相连循环写，write pos 往前写、checkpoint 往前擦，两者之间是还不能覆盖的日志；write pos 追上 checkpoint 就说明写满了，所有更新都得停下来等刷脏页。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 440" width="900" height="440" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>redo log 循环写</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#1d4ed8"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#b45309"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="439" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" font-weight="bold">redo log 循环写：write pos 往前写，checkpoint 往前擦</text>
<text x="30" y="56" font-size="12.5" fill="#6b7280">顺时针写入，ib_logfile3 写满后回到 ib_logfile0 开头</text>
<circle cx="250" cy="250" r="140" fill="none" stroke="#e5e7eb" stroke-width="36"/>
<path d="M371.24 180 A140 140 0 1 1 118.44 297.88" fill="none" stroke="#93c5fd" stroke-width="36"/>
<line x1="250" y1="132" x2="250" y2="88" stroke="#ffffff" stroke-width="3"/>
<line x1="368" y1="250" x2="412" y2="250" stroke="#ffffff" stroke-width="3"/>
<line x1="250" y1="368" x2="250" y2="412" stroke="#ffffff" stroke-width="3"/>
<line x1="132" y1="250" x2="88" y2="250" stroke="#ffffff" stroke-width="3"/>
<text x="306.6" y="197.4" font-size="12" fill="#374151" text-anchor="middle">ib_logfile0</text>
<text x="306.6" y="310.6" font-size="12" fill="#374151" text-anchor="middle">ib_logfile1</text>
<text x="193.4" y="310.6" font-size="12" fill="#374151" text-anchor="middle">ib_logfile2</text>
<text x="193.4" y="197.4" font-size="12" fill="#374151" text-anchor="middle">ib_logfile3</text>
<text x="250" y="246" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">4 个文件 × 1GB</text>
<text x="250" y="266" font-size="12" fill="#6b7280" text-anchor="middle">首尾相连</text>
<path d="M162 97.6 A176 176 0 0 1 234.7 74.7" fill="none" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="156" y="90" font-size="12" fill="#6b7280" text-anchor="end">写入方向</text>
<text x="420" y="104" font-size="13" fill="#1d4ed8" font-weight="bold">checkpoint</text>
<text x="420" y="122" font-size="12" fill="#4b5563">对应脏页刷盘后才前进</text>
<line x1="425" y1="130" x2="393" y2="166" stroke="#1d4ed8" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="30" y="380" font-size="13" fill="#b45309" font-weight="bold">write pos</text>
<text x="30" y="398" font-size="12" fill="#4b5563">下一条 redo 写在这里</text>
<line x1="70" y1="366" x2="97" y2="310" stroke="#b45309" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="560" y="88" width="320" height="64" rx="6" fill="#eff6ff" stroke="#93c5fd"/>
<rect x="576" y="102" width="14" height="14" rx="2" fill="#93c5fd"/>
<text x="598" y="114" font-size="13" fill="#1e3a8a" font-weight="bold">checkpoint → write pos</text>
<text x="576" y="138" font-size="12" fill="#374151">已写入、对应脏页还没刷盘的 redo，不能覆盖</text>
<rect x="560" y="166" width="320" height="64" rx="6" fill="#f9fafb" stroke="#d1d5db"/>
<rect x="576" y="180" width="14" height="14" rx="2" fill="#e5e7eb" stroke="#d1d5db"/>
<text x="598" y="192" font-size="13" fill="#374151" font-weight="bold">write pos → checkpoint</text>
<text x="576" y="216" font-size="12" fill="#374151">可以写新 redo 的空间</text>
<rect x="560" y="244" width="320" height="64" rx="6" fill="#fef2f2" stroke="#fca5a5"/>
<text x="576" y="270" font-size="13" fill="#b91c1c" font-weight="bold">write pos 追上 checkpoint：redo 写满</text>
<text x="576" y="294" font-size="12" fill="#374151">更新全部停下，先刷脏页把 checkpoint 往前推</text>
<rect x="560" y="322" width="320" height="64" rx="6" fill="#ecfdf5" stroke="#6ee7b7"/>
<text x="576" y="348" font-size="13" fill="#065f46" font-weight="bold">崩溃恢复</text>
<text x="576" y="372" font-size="12" fill="#374151">只需从 checkpoint 重放到 write pos</text>
</svg>


redo 文件组由几个大小相同的文件组成，比如 4 个 1GB 的文件 `ib_logfile0`～`ib_logfile3`，共 4GB。从 0 号文件开头写，写到 3 号文件末尾再回到 0 号开头。

|位置|含义|怎么移动|
|---|---|---|
|**write pos**|当前写到的位置，下一条 redo 写在这里|边写边往后推|
|**checkpoint**|当前要擦除的位置，它之前的 redo 对应的脏页都已刷盘|对应的脏页刷盘后才能往后推|
|**checkpoint → write pos**|已写入、对应脏页还没刷盘的 redo|崩溃恢复要用，不能覆盖|
|**write pos → checkpoint**|可以写新 redo 的空间|随两个位置的移动而变大变小|

write pos 追上 checkpoint 时，没有空间写新的 redo，更新只能停下来，先把一部分脏页刷盘、把 checkpoint 往后推。这是刷脏页最伤性能的一种情况，见 7.2。

每个 redo 文件开头的 2KB 不存日志：第一个文件在这里依次存文件头、checkpoint1、一块空闲、checkpoint2，各 512 字节，其余文件只是留出这块空间。两个 checkpoint 交替写，一处损坏时还能用另一处。因为要更新这 2KB，redo 的写入并不完全是顺序的。

**redo 配多大？** 太小，很快就写满，频繁被迫推进 checkpoint，写操作隔一会儿就卡一下，错误日志里会反复出现 checkpoint age 超过 log group capacity 的提示；太大，崩溃后要重放的日志多，恢复时间长。恢复时间还和脏页分布有关：脏页均匀散在 1TB 数据里，比集中在几百 MB 热点数据上恢复慢得多。

- **按写入量估算**：在业务高峰用 `Innodb_os_log_written` 每隔 10～100 秒记一次增量，让 redo 总大小能装下大约一小时的写入。例如峰值每秒写 100KB，256MB 的 redo 能装 2560 秒。
- **大盘直接配足**：磁盘有几个 TB 的机器，直接配 4 个 1GB。
- **旧版本怎么配**：redo 总大小等于 `innodb_log_file_size` × `innodb_log_files_in_group`，改大小要重启。

8.0.30 起改用 `innodb_redo_log_capacity` 设置 redo 总容量，可以在运行时调大调小，redo 改为数据目录下 `#innodb_redo` 目录里的 32 个文件；`innodb_log_file_size`、`innodb_log_files_in_group` 弃用，设了 capacity 就忽略它们，没设时按两者乘积计算，都没设时默认 100MB；8.4 的 `--innodb-dedicated-server` 改为按 CPU 而不是按内存计算 `innodb_redo_log_capacity`。

### 2.4 redo log buffer 什么时候写盘

**redo 先写进全局共用的 redo log buffer，提交时、后台每秒、buffer 用到一半、刷脏页之前都会把它写下去，所以还没提交的事务的 redo 也常常已经在磁盘上。**

一条 redo 可能处在三种状态：在 redo log buffer 里（MySQL 进程的内存）；已经 write 到文件系统的 page cache（操作系统的内存），还没 fsync；已经 fsync 到磁盘。前两种都很快，只有 fsync 要等磁盘。

|时机|做什么|例子|
|---|---|---|
|**事务提交**|按 `innodb_flush_log_at_trx_commit` 的取值 write 或 fsync，见 2.5|这条 update 提交|
|**后台每秒一次**|InnoDB 后台线程把 buffer 里的 redo write 并 fsync 到磁盘，不管事务提交没有|一个跑了 10 秒还没提交的大事务，它的 redo 每秒都在落盘，所以它提交时也很快|
|**buffer 用到一半**|redo log buffer 占用快到 `innodb_log_buffer_size` 的一半时，后台线程主动写盘；事务还没提交，只 write 不 fsync|一个大事务一次写进大量 redo|
|**别的事务提交**|参数为 1 时，提交的事务会把整个 buffer 持久化，顺带刷下其他事务的 redo|事务 A 提交时，正在执行的事务 B 已经写进 buffer 的 redo 也落了盘|
|**刷脏页之前**|一个脏页刷盘前，修改它的 redo 必须先落盘，这是 WAL 的前提|checkpoint 推进时|
|**正常关闭**|全部写盘|关库|

未提交事务的 redo 落了盘也没关系：这些 redo 没有 prepare 标记，崩溃恢复时会被当成没完成的事务回滚，见 4.3。

`innodb_log_buffer_size` 只要能装下每秒产生的 redo 就够；大事务、大 BLOB 多时再调大，内存充足的机器给到几十 MB 到上百 MB，可以减少 buffer 空间分配的争用。8.0 起 `innodb_log_buffer_size` 可以动态调整，8.4.0 把它的默认值从 16 MiB 改为 64 MiB。

### 2.5 innodb_flush_log_at_trx_commit

**这个参数决定提交时 redo 写到哪一层：取 1 每次提交都 fsync，已提交事务不丢；取 2 只写到 page cache，MySQL 进程崩溃不丢、主机掉电丢约 1 秒；取 0 连 page cache 都不写，进程崩溃也会丢。默认值是 1。**

|取值|提交时做什么|什么时候真正落盘|MySQL 进程崩溃|主机掉电或操作系统崩溃|插入 50 万行、每行提交一次的耗时|
|---|---|---|---|---|---|
|**0**|什么都不写，redo 留在 redo log buffer|后台线程每秒 write 并 fsync|丢最近约 1 秒的事务|丢最近约 1 秒的事务|13.90 秒|
|**1**（默认）|write 并 fsync|提交时|不丢|不丢|1 分 53.11 秒|
|**2**|只 write 到 page cache|后台线程每秒 fsync 一次|不丢，日志还在 page cache 里|丢最近约 1 秒的事务|23.37 秒|

耗时一列是《MySQL 技术内幕：InnoDB 存储引擎》的实测：用存储过程插 50 万行、每插一行就提交一次，相当于做 50 万次 fsync。“约 1 秒”是常见情况，后台刷新被推迟时可能丢得更多。

- **要保证持久性只能取 1**。取 1 时每秒能提交的事务数受磁盘 fsync 能力限制，机械盘每秒只能做一两百次；扛高负载的生产库要配带电池保护写缓存的 RAID 卡，让 fsync 又快又安全。
- **要放宽就取 2，不要取 0**。写 page cache 本来就很快，取 2 和取 0 都比取 1 快好几倍（上表里约 5 倍和 8 倍）；取 0 时 redo 只在 MySQL 进程的内存里，进程异常重启就会丢，取 2 却不会。
- **批量写入慢，先合并事务**。上面 50 万行的例子，正确的提速办法是把它们放进一个事务只提交一次，出错时还能整体回滚，而不是改这个参数。
- **小心“假刷新”**：磁盘控制器或操作系统假装完成了 fsync，其实只是放进了另一层缓存，掉电时可能把数据写坏，比把参数设成非 1 还糟。

开启 binlog 并设成“双 1”时，redo 在写 binlog 之前 fsync 一次，commit 阶段只 write，见 5.1。

## 3 binlog

**binlog 是 Server 层的逻辑日志，追加写、不覆盖，是复制和按时间点恢复的基础；格式选 row 最稳妥，写入时先进线程私有的 binlog cache，提交时一次写进文件，何时 fsync 由 `sync_binlog` 决定。**

### 3.1 binlog 记什么、用来做什么

**binlog 记录所有修改数据的操作，不记 SELECT 和 SHOW；只要保留得够久，配合全量备份就能把库恢复到任意一秒。**

|用途|怎么用 binlog|例子|
|---|---|---|
|**按时间点恢复**|用全量备份恢复出一个库，再从备份时间点起重放 binlog，停在要恢复的时刻|下午两点发现中午十二点误删了表：用最近一次全备恢复出临时库，重放 binlog 到误删前一刻，再把表取回线上库|
|**主从复制**|备库拉取主库的 binlog 重放，主备保持一致|一主多从、双 M 结构，细节见[《MySQL高可用》](7%20MySQL高可用)|
|**同步给下游**|其他系统消费 binlog，把变更同步到自己那里|数据分析系统跟着 MySQL 的数据更新|
|**审计**|查看什么时候执行过哪些修改|排查有没有注入攻击|

binlog 用 `log-bin` 开启，文件名是一个前缀加递增的序号，同目录的 `.index` 文件按顺序登记所有 binlog 文件，MySQL 只认这里登记过的文件。开 binlog 的代价不大，官方测试性能约下降 1%，换来复制和按时间点恢复。

- **单个文件多大**：一个文件写到 `max_binlog_size`（默认 1GB）就切换到下一个。一个事务的 binlog 不会拆到两个文件里，所以文件可能比这个值大。
- **保留多久**：按时间点恢复的窗口有多长，binlog 就至少要留多久，“能恢复到半个月内任意一秒”就意味着至少保留半个月。binlog 还要和数据分开存放、及时备份，别和数据一起丢了。
- **怎么清理**：交给 MySQL 自动过期，或者用 `PURGE BINARY LOGS`，不要直接 `rm` 文件，否则 `.index` 和磁盘上的文件对不上，自动清理和相关语句都可能悄悄失效。
- **怎么看**：`show binlog events in '文件名'` 列出事件；`mysqlbinlog` 解析文件，row 格式要加 `-v` 或 `-vv` 才能看到每行的值。

旧版本用 `expire_logs_days` 按天设置自动清理；它在 8.0 弃用、8.4 移除，改用 `binlog_expire_logs_seconds`，8.0.29 新增的 `binlog_expire_logs_auto_purge` 开启时才会自动清理（对 `PURGE BINARY LOGS` 没有影响）。

### 3.2 三种格式

**statement 记语句原文，日志小但可能在备库执行出不同结果；row 记每一行改动前后的值，日志大但结果确定，还能用来找回数据；mixed 由 MySQL 逐条判断用哪种。生产上用 row。**

|格式|记什么|这条 update 记成什么|优点|缺点|
|---|---|---|---|---|
|**statement**|SQL 原文，前面带 `use 库名`、`SET TIMESTAMP` 这类执行上下文，事务结尾是带 xid 的 COMMIT|`update T set c=c+1 where ID=2` 原文|日志小：一条语句几十字节，不管改了多少行|结果依赖执行环境，有的语句在备库或恢复时会执行出不同结果|
|**row**|`Table_map` 事件说明改的是哪张表，`Write_rows`、`Update_rows`、`Delete_rows` 事件记每一行的值，结尾是 `Xid` 事件|`Update_rows`：改前 `ID=2, c=0`，改后 `ID=2, c=1`|改的是哪一行、改成什么都确定，备库不会改错；记了整行，可以反向生成语句找回误改误删的数据|日志大：改 10 万行就记 10 万行；看不出原来执行的是什么 SQL|
|**mixed**|MySQL 判断语句会不会导致主备不一致，会就记 row，否则记 statement|结果确定，记成 statement|兼顾日志大小和安全|记成 statement 的那部分，同样没法用来找回数据|

用 `mysqlbinlog -v` 解码 row 格式的这条 update（假设表在 `test` 库），看到的是列的序号而不是列名，`@1` 是 `ID`，`@2` 是 `c`：

```
### UPDATE `test`.`T`
### WHERE
###   @1=2
###   @2=0
### SET
###   @1=2
###   @2=1
```

**statement 什么时候会出错？** 典型例子是带 `limit` 的删除。表 `t` 上有索引 `a` 和 `t_modified`，执行：

```sql
delete from t where a>=4 and t_modified<='2018-11-10' limit 1;
```

主库选了索引 `a`，删掉的是 `a=4` 那一行；备库如果选了索引 `t_modified`，删掉的可能是 `a=5` 那一行。所以这条语句在 statement 格式下会报 unsafe 警告，mixed 格式会把它记成 row，去掉 `limit` 后才记成 statement。`uuid()`、用户自定义函数这类结果不确定的语句，mixed 也会改记成 row。`now()` 倒不要紧，statement 会先记一句 `SET TIMESTAMP=…` 把时间固定住；也正因为语句依赖这些上下文，重放 binlog 要把 `mysqlbinlog` 的解析结果整个交给 MySQL 执行，不能只抠出 SQL 语句来跑。

**row 有多大？** 《MySQL 技术内幕：InnoDB 存储引擎》做过对比：两张各 10 万行的表，执行 `UPDATE … SET username=UPPER(username)` 改了 89279 行，statement 格式下 binlog 只增加 200 字节，row 格式下增加了约 13MB，而表本身还不到 17MB。`binlog_row_image` 默认 `FULL`，记整行的前后镜像；设成 `MINIMAL` 只记必要的列，日志小很多，但找回数据要用完整镜像。

**为什么用 row？** 一是复制可靠，几乎所有语句都能正确复制；二是能找回数据：delete 的 row 日志存了整行，改成 insert 就能插回去，update 记了前后镜像，对调后执行就能改回来，误删行的恢复就是按这个原理做的，见[《MySQL运维与故障处理》](8%20MySQL运维与故障处理)。statement 格式配上读提交隔离级别还会让主备不一致，这是 InnoDB 默认用可重复读的历史原因之一，见[《MySQL锁详解》](5%20MySQL锁详解)。

5.7 起 `binlog_format` 默认就是 ROW。8.0.34 起 `binlog_format` 被标为弃用、计划移除，设置或读取它会报警告；8.4 的 writeset 冲突检测只在行格式下使用，这时 `binlog_format` 必须是 ROW，不再支持 MIXED。

### 3.3 写入机制：binlog cache、write 与 fsync

**事务执行时 binlog 先写进线程私有的 binlog cache，提交时整个事务一次写进 binlog 文件：先 write 到 page cache，再按 `sync_binlog` 决定何时 fsync。**

|对比项|binlog cache|redo log buffer|
|---|---|---|
|**归属**|每个线程一块|全局共用一块|
|**大小**|`binlog_cache_size`，默认 32KB；事务超出这个大小，多出的部分暂存到磁盘临时文件|`innodb_log_buffer_size`|
|**什么时候写进文件**|提交时把整个事务一次写入，再清空 cache|执行过程中随时可能被写下去，见 2.4|
|**为什么这样设计**|一个事务的 binlog 必须连续写、不能被别的事务插进来，否则备库会把它当成几个事务分开执行，破坏原子性|redo 没有这个要求，还能借别的事务提交顺带刷盘|

`binlog_cache_size` 按会话分配，不能设得太大；也不能太小，否则大事务频繁用临时文件。看 `show global status` 里的 `Binlog_cache_use`（用了 cache 的次数）和 `Binlog_cache_disk_use`（用了临时文件的次数），后者远小于前者就说明够用。

binlog 写文件和 redo 一样分 write 和 fsync 两步（见 2.4），一般认为只有 fsync 消耗磁盘 IOPS。`sync_binlog=0` 时在 binlog 文件里看得到记录，也不代表已经落盘，读到的可能只是 page cache 里的内容。

### 3.4 sync_binlog

**`sync_binlog` 决定 binlog 多久 fsync 一次：取 1 每次提交都 fsync，不丢；取 N 攒够 N 次提交才 fsync，掉电丢最近这 N 次提交的事务；取 0 交给操作系统，丢多少说不准。**

|取值|每次提交做什么|主机掉电丢多少|适用场景|
|---|---|---|---|
|**0**|只 write，什么时候 fsync 由操作系统决定|page cache 里还没刷下去的 binlog 全丢|不建议|
|**1**|write 并 fsync|不丢|和 `innodb_flush_log_at_trx_commit=1` 搭配，就是“双 1”|
|**N**（N>1）|每次都 write，累积 N 次提交才 fsync；有组提交时一次提交是一组事务，并发低时一组就是一个事务（见 5.3）|最近 N 次提交的事务的 binlog|IO 成为瓶颈时临时放宽，常设 100～1000|

`sync_binlog=1` 比 `innodb_flush_log_at_trx_commit=1` 更伤性能：binlog 每次写入都会让文件变大，要连同文件元数据一起更新。所以 binlog 也应该放在带电池保护写缓存的 RAID 卷上。

binlog 丢了不只是少一份日志：主库上事务可能已经提交，binlog 里却没有，用 binlog 恢复出来的库和备库都会少这个事务。两份日志怎么保持一致，是下一章的内容。

## 4 两阶段提交与崩溃恢复

**redo 的写入拆成 prepare 和 commit 两步，中间写 binlog；崩溃后，redo 里已有 commit 的事务直接提交，只有 prepare 的拿 XID 去 binlog 里找，binlog 完整就提交、不完整就回滚，这样主库的数据和 binlog 始终对得上。**

### 4.1 为什么要两阶段提交

**redo 和 binlog 是两份独立的日志，无论先写哪一份，中间崩溃都会让“用 redo 恢复的主库”和“用 binlog 恢复的库”不一致；两阶段提交让 binlog 成为提交与否的最终依据。**

用反证法看，`c` 原来是 0：

|写入顺序|在哪里崩溃|主库重启后|用 binlog 恢复的库、备库|结果|
|---|---|---|---|---|
|**先写 redo 并直接提交，再写 binlog**|redo 写完，binlog 还没写|redo 把修改恢复回来，`c=1`|binlog 里没有这条，`c=0`|不一致|
|**先写 binlog，再写 redo**|binlog 写完，redo 还没写|事务无效，`c=0`|binlog 里有这条，`c=1`|不一致|
|**两阶段提交**|任何时刻|按 binlog 是否完整决定提交还是回滚|与主库相同|一致|

用全量备份加 binlog 恢复临时库、或者搭新备库扩容时，这种不一致会直接变成数据错误。

**为什么不能先提交 redo，binlog 写失败了再回滚？** redo 一旦标记 commit，事务就不能再回滚：别的事务可能已经在它的结果上做了更新，回滚会把别人的更新一起覆盖掉。所以只能先 prepare，等两边都准备好了再一起提交。

把写 binlog 看成另一个参与者，提交就成了一个小型的分布式事务，所以两阶段提交也叫**内部 XA**：参与者是 InnoDB 和 binlog，协调者是 MySQL 自己。跨多个数据库的外部 XA 见[《MySQL事务》](4%20MySQL事务)。

### 4.2 崩溃发生在各个时刻，恢复时怎么判断

**恢复时先看 redo 里有没有 commit 标记，没有再看有没有完整的 prepare，有 prepare 就拿 XID 去 binlog 里找：找到完整的事务就提交，找不到或不完整就回滚。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 576" width="900" height="576" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>两阶段提交与崩溃恢复</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="575" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" font-weight="bold">两阶段提交：崩溃发生在不同时刻，恢复时怎么判断</text>
<text x="30" y="56" font-size="12" fill="#6b7280">以 update T set c=c+1 where ID=2 为例，c 原来是 0；“落盘”指“双 1”配置下的行为</text>
<rect x="20" y="80" width="156" height="56" rx="6" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="98" y="103" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">执行阶段</text>
<text x="98" y="123" font-size="11.5" fill="#4b5563" text-anchor="middle">undo、改页、redo buffer</text>
<rect x="206" y="80" width="140" height="56" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="276" y="103" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">redo prepare</text>
<text x="276" y="123" font-size="11.5" fill="#1e3a8a" text-anchor="middle">写入并落盘</text>
<rect x="376" y="80" width="160" height="56" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="456" y="103" font-size="13" fill="#92400e" text-anchor="middle" font-weight="bold">写 binlog</text>
<text x="456" y="123" font-size="11.5" fill="#92400e" text-anchor="middle">write + fsync</text>
<rect x="566" y="80" width="140" height="56" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="636" y="103" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">redo commit</text>
<text x="636" y="123" font-size="11.5" fill="#1e3a8a" text-anchor="middle">写 commit 标记</text>
<rect x="736" y="80" width="144" height="56" rx="6" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="808" y="103" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">返回客户端</text>
<text x="808" y="123" font-size="11.5" fill="#4b5563" text-anchor="middle">更新成功</text>
<line x1="176" y1="108" x2="204" y2="108" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="346" y1="108" x2="374" y2="108" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="536" y1="108" x2="564" y2="108" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="706" y1="108" x2="734" y2="108" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<g stroke="#dc2626" stroke-width="1.2" stroke-dasharray="3 3" fill="none">
<line x1="98" y1="153" x2="98" y2="138"/>
<line x1="361" y1="153" x2="361" y2="116"/>
<line x1="456" y1="153" x2="456" y2="138"/>
<line x1="551" y1="153" x2="551" y2="116"/>
<line x1="721" y1="153" x2="721" y2="116"/>
<line x1="98" y1="179" x2="102" y2="196"/>
<line x1="361" y1="179" x2="281" y2="196"/>
<line x1="456" y1="179" x2="460" y2="196"/>
<line x1="551" y1="179" x2="639" y2="196"/>
<line x1="721" y1="179" x2="818" y2="196"/>
</g>
<g font-size="13" font-weight="bold" fill="#ffffff" text-anchor="middle">
<circle cx="98" cy="166" r="13" fill="#dc2626"/><text x="98" y="171">A</text>
<circle cx="361" cy="166" r="13" fill="#dc2626"/><text x="361" y="171">B</text>
<circle cx="456" cy="166" r="13" fill="#dc2626"/><text x="456" y="171">C</text>
<circle cx="551" cy="166" r="13" fill="#dc2626"/><text x="551" y="171">D</text>
<circle cx="721" cy="166" r="13" fill="#dc2626"/><text x="721" y="171">E</text>
</g>
<rect x="20" y="196" width="164" height="80" rx="6" fill="#fef2f2" stroke="#fca5a5"/>
<text x="102" y="218" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="bold">A 执行中崩溃</text>
<text x="102" y="240" font-size="11.5" fill="#4b5563" text-anchor="middle">没有 prepare</text>
<text x="102" y="262" font-size="12.5" fill="#b91c1c" text-anchor="middle" font-weight="bold">回滚 · c = 0</text>
<rect x="199" y="196" width="164" height="80" rx="6" fill="#fef2f2" stroke="#fca5a5"/>
<text x="281" y="218" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="bold">B prepare 后崩溃</text>
<text x="281" y="240" font-size="11.5" fill="#4b5563" text-anchor="middle">binlog 里没有它</text>
<text x="281" y="262" font-size="12.5" fill="#b91c1c" text-anchor="middle" font-weight="bold">回滚 · c = 0</text>
<rect x="378" y="196" width="164" height="80" rx="6" fill="#fef2f2" stroke="#fca5a5"/>
<text x="460" y="218" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="bold">C binlog 没写完整</text>
<text x="460" y="240" font-size="11.5" fill="#4b5563" text-anchor="middle">缺结尾的 Xid / COMMIT</text>
<text x="460" y="262" font-size="12.5" fill="#b91c1c" text-anchor="middle" font-weight="bold">回滚 · c = 0</text>
<rect x="557" y="196" width="164" height="80" rx="6" fill="#ecfdf5" stroke="#6ee7b7"/>
<text x="639" y="218" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="bold">D binlog 写完后崩溃</text>
<text x="639" y="240" font-size="11.5" fill="#4b5563" text-anchor="middle">binlog 完整、XID 对得上</text>
<text x="639" y="262" font-size="12.5" fill="#047857" text-anchor="middle" font-weight="bold">提交 · c = 1</text>
<rect x="736" y="196" width="144" height="80" rx="6" fill="#ecfdf5" stroke="#6ee7b7"/>
<text x="808" y="218" font-size="12.5" fill="#1f2937" text-anchor="middle" font-weight="bold">E commit 后崩溃</text>
<text x="808" y="240" font-size="11.5" fill="#4b5563" text-anchor="middle">redo 有 commit 标记</text>
<text x="808" y="262" font-size="12.5" fill="#047857" text-anchor="middle" font-weight="bold">提交 · c = 1</text>
<line x1="20" y1="300" x2="880" y2="300" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="30" y="352" font-size="13.5" fill="#1f2937" font-weight="bold">重启后的判断规则</text>
<rect x="20" y="398" width="140" height="50" rx="6" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="90" y="419" font-size="12.5" fill="#1f2937" text-anchor="middle">重启后扫描 redo</text>
<text x="90" y="437" font-size="12.5" fill="#1f2937" text-anchor="middle">逐个事务判断</text>
<polygon points="178,423 262,381 346,423 262,465" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="262" y="419" font-size="12.5" fill="#1e3a8a" text-anchor="middle">redo 里有</text>
<text x="262" y="436" font-size="12.5" fill="#1e3a8a" text-anchor="middle">commit 标记？</text>
<polygon points="378,423 462,381 546,423 462,465" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="462" y="419" font-size="12.5" fill="#1e3a8a" text-anchor="middle">有完整的</text>
<text x="462" y="436" font-size="12.5" fill="#1e3a8a" text-anchor="middle">prepare？</text>
<polygon points="582,423 666,381 750,423 666,465" fill="#ffffff" stroke="#d97706" stroke-width="1.2"/>
<text x="666" y="419" font-size="12.5" fill="#92400e" text-anchor="middle">按 XID 在 binlog</text>
<text x="666" y="436" font-size="12.5" fill="#92400e" text-anchor="middle">找到完整事务？</text>
<line x1="160" y1="423" x2="176" y2="423" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="346" y1="423" x2="376" y2="423" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="361" y="414" font-size="12" fill="#4b5563" text-anchor="middle">否</text>
<line x1="546" y1="423" x2="580" y2="423" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="563" y="414" font-size="12" fill="#4b5563" text-anchor="middle">是</text>
<line x1="750" y1="423" x2="778" y2="423" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="764" y="414" font-size="12" fill="#4b5563" text-anchor="middle">否</text>
<line x1="262" y1="465" x2="262" y2="494" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="270" y="485" font-size="12" fill="#4b5563">是</text>
<line x1="462" y1="465" x2="462" y2="494" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="470" y="485" font-size="12" fill="#4b5563">否</text>
<line x1="666" y1="465" x2="666" y2="494" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="674" y="485" font-size="12" fill="#4b5563">是</text>
<rect x="202" y="496" width="120" height="54" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="262" y="518" font-size="13" fill="#047857" text-anchor="middle" font-weight="bold">提交</text>
<text x="262" y="538" font-size="11.5" fill="#4b5563" text-anchor="middle">时刻 E</text>
<rect x="392" y="496" width="140" height="54" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="462" y="518" font-size="13" fill="#b91c1c" text-anchor="middle" font-weight="bold">用 undo 回滚</text>
<text x="462" y="538" font-size="11.5" fill="#4b5563" text-anchor="middle">时刻 A</text>
<rect x="606" y="496" width="120" height="54" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="666" y="518" font-size="13" fill="#047857" text-anchor="middle" font-weight="bold">提交</text>
<text x="666" y="538" font-size="11.5" fill="#4b5563" text-anchor="middle">时刻 D</text>
<rect x="780" y="396" width="100" height="54" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="830" y="418" font-size="13" fill="#b91c1c" text-anchor="middle" font-weight="bold">回滚</text>
<text x="830" y="438" font-size="11.5" fill="#4b5563" text-anchor="middle">时刻 B、C</text>
</svg>


|时刻|崩溃发生在|恢复时看到|判定|主库 `c`|binlog 里有这个事务吗|客户端|
|---|---|---|---|---|---|---|
|**A**|执行阶段：改了内存、写了 redo buffer，还没 prepare|redo 里可能有这个事务的零散记录（被后台或别的事务顺带刷下去），但没有 prepare；binlog 还在 binlog cache 里|回滚，用 undo 撤销|0|没有，也没发给备库|报错或连接断开，事务没成功|
|**B**|redo prepare 已落盘，binlog 还没写|有完整的 prepare，拿 XID 去 binlog 里找不到|回滚|0|没有|同上|
|**C**|binlog 写了一半；或者刚 write 到 page cache 就主机掉电|有 prepare，binlog 里这个事务不完整，缺了结尾|回滚|0|没有完整的，备库不会执行|同上|
|**D**|binlog 已完整落盘，redo 还没写 commit|有 prepare，按 XID 在 binlog 里找到完整的事务|提交|1|有|没等到成功的回复，重连后查到已经提交|
|**E**|redo 已写 commit，还没回复客户端|有 commit 标记|直接提交|1|有|同上|

判断时用到的几条规则：

- **binlog 怎么算完整**：statement 格式的事务以 `COMMIT` 结尾，row 格式以 `Xid` 事件结尾，有结尾才算写完；`binlog_checksum` 还能发现磁盘原因造成的日志中间损坏。
- **XID 怎么对上**：redo 和 binlog 有一个共同字段 **XID**。恢复时顺序扫描 redo，有 prepare 也有 commit 的直接提交；只有 prepare 的，拿它的 XID 去 binlog 里找对应的事务。XID 由 Server 层生成：全局计数器 `global_query_id` 每执行一条语句加 1，事务第一条语句拿到的编号就是这个事务的 XID。这个计数器只在内存里，重启会清零，所以不同时期的两个事务可能有相同的 XID；但每次重启都会新开一个 binlog 文件，同一个 binlog 文件里的 XID 不会重复，按 XID 匹配不会认错事务。
- **为什么“prepare + 完整 binlog”就要提交**：binlog 一旦写完，就可能已经被备库拉走，或被拿去恢复别的库，主库也提交才能和它们一致。时刻 D 的事务客户端没收到成功，却已经提交了，这不是 bug。
- **只是 MySQL 进程崩溃、主机没掉电时**：已经 write 到 page cache 的 redo 和 binlog 都还在，恢复时一样读得到。时刻 C 里“刚 write 到 page cache”的 binlog 这时算完整，事务会提交，主库和 binlog 仍然一致。

**crash-safe 对客户端的承诺**：收到成功，事务一定持久化了；收到失败（主键冲突、回滚等），事务一定没生效；收到“执行异常”（比如连接断开），应用要重连后查一下当前状态，再决定怎么继续。数据库只保证内部一致：数据和日志之间、主库和备库之间。

### 4.3 崩溃恢复的完整过程

**崩溃恢复按“修复写坏的页 → 从 checkpoint 重放 redo → 按两阶段提交的规则处理未完成的事务”三步走，重放出来的页留在内存里，和平时一样由刷脏页写回磁盘。**

|步骤|做什么|这条 update 的例子|
|---|---|---|
|**① 修复写坏的页**|读到校验和不对、只写了一部分的页，从 doublewrite 区拷回完好的副本，见 4.4|刷 `ID=2` 所在页时宕机，页只写了一部分，先用副本把它恢复成上一次完整刷盘的样子|
|**② 重放 redo**|从 checkpoint 开始顺序读 redo，页头 LSN 比这段 redo 小的就应用，大于等于的跳过；undo 页的修改也记在 redo 里，一起恢复|按 2.2 的例子重放 1000～1100 这段，内存里 `ID=2` 所在的页变回 `c=1`|
|**③ 处理未完成的事务**|有 commit 的提交；只有 prepare 的查 binlog，完整就提交，否则回滚；连 prepare 都没有的，用 undo 回滚|这条 update 已经 commit，保留 `c=1`|

**数据最后是怎么写回磁盘的？** redo 里没有页的完整内容，不能直接拿去更新磁盘上的页。正常运行时，落盘就是把内存里的脏页写回去，和 redo 无关；崩溃恢复时，把可能丢了更新的页读进内存，用 redo 改内存，这一页就成了脏页，之后照样由刷脏页写回。

回滚未提交的大事务可能很慢。《MySQL 技术内幕：InnoDB 存储引擎》做过实验：对近 1000 万行的表执行一条不提交的 UPDATE（改了 958 万多行，耗时近 8 分钟），然后用 `kill -9` 模拟宕机，重启后后台回滚这个事务又用了约 9 分钟。关闭和启动时做多少事由两个参数控制：

|设置|做什么|什么时候用|
|---|---|---|
|`innodb_fast_shutdown=0`|关闭时做完 full purge 和插入缓冲合并，再刷完所有脏页，可能要几个小时|升级 InnoDB 前|
|`innodb_fast_shutdown=1`（默认）|只刷脏页，不做 full purge 和插入缓冲合并|平时|
|`innodb_fast_shutdown=2`|只把日志写进日志文件，不刷脏页；不丢事务，但下次启动要做崩溃恢复|要尽快关库时|
|`innodb_force_recovery=0`（默认）|完整做恢复|平时|
|`innodb_force_recovery=1～6`|值越大跳过的步骤越多，大的值包含小的值的效果：1 忽略检查到的损坏页，3 不回滚事务，6 连 redo 前滚都不做；大于 0 时不允许增删改|恢复失败、只求把数据导出来；或确认不需要回滚时，用 3 跳过超长的回滚|

### 4.4 doublewrite：防止页写一半

**一个 16KB 的页可能只写了一部分就宕机，redo 修不了写坏的页；doublewrite 在写数据页之前，先把页顺序写一份副本，原页坏了就用副本还原，再应用 redo。**

**部分写失效（partial page write）**：InnoDB 的页是 16KB，刷页时可能只写了前 4KB 就宕机。redo 记的是“在页内偏移 800 处写入 aaaa”这类物理操作，前提是页本身完好；页已经写坏，再对它重做没有意义。所以要先有一份页的完整副本。

|步骤|做什么|为什么快|
|---|---|---|
|**① 拷贝**|刷脏页时，先把页 memcpy 到内存里 2MB 的 doublewrite buffer|内存操作|
|**② 写副本**|把 doublewrite buffer 分两次、每次 1MB 写进共享表空间里的 doublewrite 区（连续 128 个页，即 2 个区），马上 fsync|这块区域是连续的，顺序写|
|**③ 写原位置**|再把各个页写到它们在表空间文件里的位置|这一步是离散写，和没有 doublewrite 时一样|

恢复时靠页尾的校验和判断页是否完整：原位置的页写坏了，就从 doublewrite 区拷回副本；doublewrite 区里的副本没写完，说明第 ③ 步还没开始，原位置的页是完好的，直接用原页。修好页之后再应用 redo。redo 自己不需要 doublewrite，原因见 2.2。

- **开销**：通常只有几个百分点。`show global status like 'innodb_dblwr%'` 里，`Innodb_dblwr_pages_written` 和 `Innodb_dblwr_writes` 之比最多是 64:1（每次写满 1MB）；业务高峰时这个比例仍远小于 64:1，说明写入压力并不大。
- **能不能关**：主库任何时候都应开启；有多个备库、备库追求更高写性能时可以考虑关掉；ZFS 这类自己能防止部分写的文件系统上不需要。

8.0.20 起 doublewrite 存储区从系统表空间移到单独的 doublewrite 文件，新增 `innodb_doublewrite_dir`、`innodb_doublewrite_files`、`innodb_doublewrite_pages`、`innodb_doublewrite_batch_size` 等参数；8.0.30 起 `innodb_doublewrite` 可设为 `DETECT_ONLY`（页内容不写 doublewrite，只检测不完整写）或 `DETECT_AND_RECOVER`（等同 ON）；8.4 把 `innodb_doublewrite_files` 默认值改为 2、`innodb_doublewrite_pages` 改为 128。

## 5 组提交与“双 1”

**“双 1”下每个事务提交要等 redo 和 binlog 两次 fsync，组提交让先到的事务当 leader、一次 fsync 带走一组事务的日志；IO 扛不住时可以有代价地放宽“双 1”，但不要设成 0。**

### 5.1 “双 1”下一次提交刷几次盘

**“双 1”指 `innodb_flush_log_at_trx_commit=1` 和 `sync_binlog=1`，一个事务完整提交前要等两次 fsync：prepare 阶段的 redo 一次、binlog 一次；commit 阶段的 redo 只 write、不 fsync。**

|阶段|写什么|“双 1”下|为什么|
|---|---|---|---|
|**redo prepare**|prepare 标记和这个事务的 redo|write + fsync，fsync 在写 binlog 之前由组提交统一做，见 5.3|崩溃恢复靠“落盘的 prepare + 完整的 binlog”判断提交，prepare 必须先持久化|
|**binlog**|整个事务的 binlog|write + fsync|`sync_binlog=1`|
|**redo commit**|commit 标记|只 write|即使丢了，恢复时凭 prepare 和完整的 binlog 一样会提交；后台每秒的刷盘也会把它带下去|

“双 1”保证的边界是：客户端收到成功的事务，主机掉电也不丢，而且主库数据和 binlog 一致。

如果每个事务都老老实实做两次 fsync，每秒提交数就被磁盘 IOPS 卡死了。实际上“双 1”的库 TPS 到 2 万时，并不需要每秒 4 万次磁盘写，靠的就是组提交。早期版本开启 binlog 后，一次提交至少要三次 fsync（binlog 一次、redo 两次），组提交还会失效，原因见 5.3。

### 5.2 redo 的组提交

**几个事务同时提交时，最先到的当 leader，它去 fsync 时把已经写进 buffer 的 redo 一起刷下去，其余事务直接返回；组里的事务越多，越省 IOPS。**

假设这条 update（trx1）和另外两条并发的 update（trx2 改 `ID=3`、trx3 改 `ID=4`）同时提交，它们在 prepare 阶段都把 redo 写进了 redo log buffer：

|时刻|发生了什么|LSN|
|---|---|---|
|**1**|trx1 写完 redo，第一个到达，成为这一组的 leader|50|
|**2**|trx2 写完 redo，加入这一组|120|
|**3**|trx3 写完 redo，加入这一组|160|
|**4**|trx1 开始 fsync，此时组里已有三个事务，它带着 LSN=160 去写盘|160|
|**5**|fsync 返回，LSN ≤ 160 的 redo 全部落盘，trx2、trx3 不用再刷，直接返回|160|

一次 fsync 提交了三个事务。并发越高，一组里的事务越多，省下的 IOPS 越多；单线程压测时一个事务只能对应一次持久化，看不到这个效果。

组提交之所以成立，是因为提交本来就分两步：把日志写进 redo log buffer 很快，fsync 很慢；一个事务在做慢的那一步时，其他事务可以做快的那一步，下一次 fsync 就能把它们一起带走。

### 5.3 binlog 的组提交

**事务 prepare 时不再各自 fsync redo，而是进入 binlog 的提交队列；提交分 Flush、Sync、Commit 三个阶段，每个阶段由队首的 leader 替整组干活，redo 和 binlog 都是一次 fsync 带走一组，binlog 的顺序也和引擎的提交顺序一致。**

“双 1”下，5.7 一次提交的实际顺序：

|顺序|所在阶段|动作|快慢|
|---|---|---|---|
|**1**|prepare|InnoDB 把 prepare 记录写进 redo log buffer，这一步不 fsync|快|
|**2**|Flush|事务按到达顺序排队，队首的 leader 取走整组，一次 fsync 把这组的 redo 刷到磁盘|慢，一次带走一组|
|**3**|Flush|leader 把组里各事务的 binlog 从 binlog cache write 到 binlog 文件|快|
|**4**|Sync|binlog fsync，整组只要一次|慢，一次带走一组|
|**5**|Commit|leader 按队列顺序调用 InnoDB 提交，redo 的 commit 标记只 write|快|

第 2 步要等事务排成一组才做，比每个事务 prepare 时各自 fsync 晚一点，正是这点延迟让它等来更多组员。redo 一定在写 binlog 之前落盘，这是 4.2 恢复判断的前提。一组在 Sync 或 Commit 阶段时，新到的事务已经在 Flush 阶段排成下一组，组提交持续生效。

**为什么 binlog 顺序必须和引擎提交顺序一致？** 热备份按 InnoDB 的提交点决定从 binlog 的哪里接着复制。假设 T1、T2、T3 依次 prepare，在 binlog 里的位置是 T1@100、T2@200、T3@300，但 InnoDB 里 T2、T3 先提交了；这时做在线备份，T1 还没提交。用这份备份搭备库时，InnoDB 认为 T3 已经提交，复制就从 binlog 300 之后开始，T1 的数据就丢了。MySQL 5.6 之前为了保证顺序，在提交过程上加了一把 `prepare_commit_mutex` 锁，一个事务在 fsync redo 时，别的事务连 redo buffer 都不能写，组提交随之失效；5.6 的二进制日志组提交（Binary Log Group Commit）去掉了这把锁，改用上面的队列保证顺序。

**故意多等一会儿**：两个参数让 binlog 在 fsync 前多等一等，攒更多事务。

|参数|含义|
|---|---|
|`binlog_group_commit_sync_delay`|延迟多少微秒再 fsync|
|`binlog_group_commit_sync_no_delay_count`|攒够多少个事务就不再等，立即 fsync|

两者是“或”的关系，满足一个就 fsync；`binlog_group_commit_sync_delay` 为 0 时，`binlog_group_commit_sync_no_delay_count` 也不起作用。等待发生在 Sync 阶段，而且只在这一组要 fsync 时才等：`sync_binlog=1` 每组都等；`sync_binlog=N` 只有攒够 N 组、轮到 fsync 的那一组才等；`sync_binlog=0` 是特例，每组都等，等完也不 fsync。它和 `sync_binlog=N` 的区别在于：`sync_binlog=N` 每个事务 write 完就回复客户端，掉电会丢；这两个参数是等 fsync 完才回复，回复了就一定持久化了，代价只是响应时间变长。

### 5.4 什么时候可以放宽“双 1”

**业务高峰、备库追延迟、批量导入这类场景可以临时放宽，常见设置是 `innodb_flush_log_at_trx_commit=2`、`sync_binlog=1000`；代价是主机掉电时会丢最近的事务，怎么丢取决于哪份日志没落盘。**

适合临时放宽的场景：业务高峰期主库 IO 扛不住；备库延迟，要尽快追上主库；用备份恢复出副本后，大量应用 binlog；批量导入数据。

|手段|代价|
|---|---|
|设置 `binlog_group_commit_sync_delay` 和 `binlog_group_commit_sync_no_delay_count`，故意等待以减少 binlog 写盘次数|响应时间可能变长，不丢数据|
|`sync_binlog` 设成大于 1（常见 100～1000）|主机掉电会丢 binlog|
|`innodb_flush_log_at_trx_commit` 设成 2|主机掉电会丢数据|

`innodb_flush_log_at_trx_commit` 不要设成 0，原因见 2.5。备库快追上主库时，第一种手段的等待反而会拖慢它追赶的速度。

放宽之后主机掉电，结果取决于掉电那一刻两份日志各自落盘了没有：

|掉电时 redo|掉电时 binlog|哪种配置下会出现|恢复后|后果|
|---|---|---|---|---|
|**没落盘**|没落盘|两个参数都不是 1|事务不存在|丢事务|
|**没落盘**|已落盘|`innodb_flush_log_at_trx_commit=2`、`sync_binlog=1`|事务不存在|主库丢了事务，但 binlog 里有，可以解析出来补回|
|**prepare 已落盘**|没落盘|`innodb_flush_log_at_trx_commit=1`、`sync_binlog=N`|找不到完整的 binlog，回滚|客户端已经收到成功，事务照样丢|
|**commit 已落盘**|没落盘|`sync_binlog=N`，commit 标记被后台刷盘带了下去|事务提交，数据还在|binlog 缺这个事务；还没发给备库的话，主备不一致|

8.0.21 起可以用 `ALTER INSTANCE DISABLE INNODB REDO_LOG` 临时关闭 redo，只用于给新实例导入数据。

## 6 undo log 与 purge

**undo 是按行记录反向操作的逻辑日志，放在回滚段里，同时用来回滚和构造旧版本；insert undo 提交后就能丢，update undo 要等没有读视图再需要它，才由 purge 清理，长事务会让它越积越多。**

### 6.1 undo 记什么、有什么用

**undo 记的是“怎样把这一行改回去”：insert 对应删掉，delete 对应恢复，update 对应改回旧值；同一份 undo 既用来回滚，也串起了 MVCC 读旧版本用的版本链。**

|操作|undo 记什么|回滚时做什么|例子|
|---|---|---|---|
|**insert**|新行的主键|按主键删掉这一行|`insert into T values (5, 0)`，回滚时删掉 `ID=5`|
|**delete**|被删的行；InnoDB 里 delete 只是给记录打删除标记|去掉删除标记，行恢复原样|`delete from T where ID=2`，回滚后 `(2, 0)` 还在|
|**update**|被改列的旧值|把旧值写回去|这条 update，回滚时把 `c` 从 1 改回 0|

回滚是逻辑的：只把数据改回原样，不把页恢复成事务开始前的样子。并发的事务可能正在改同一页上的其他记录，整页回退会把别人的修改也冲掉。所以插入 10 万行再回滚，表空间不会缩回去。

undo 本身也要持久化：undo 存在 undo 页里，写 undo 页同样要写 redo。崩溃后先由 redo 把 undo 页恢复出来，再用 undo 回滚没提交的事务。

**版本链**：InnoDB 每行有两个隐藏列，`DB_TRX_ID` 记最后修改这一行的事务 ID，`DB_ROLL_PTR` 指向这一行上一个版本的 undo。假设这条 update 的事务 ID 是 101，之后事务 102 又把 `c` 改成 2：

```
当前行   ID=2  c=2  DB_TRX_ID=102
            |
            | DB_ROLL_PTR
            v
undo     c=1  DB_TRX_ID=101      (102 改之前的版本)
            |
            | DB_ROLL_PTR
            v
undo     c=0  DB_TRX_ID=90       (101 改之前的版本)
```

旧版本并不真的存成一行一行的数据，要用时从当前版本出发，沿 `DB_ROLL_PTR` 逐个应用 undo 算出来。这条链是 MVCC 的基础：一个事务读到哪个版本、怎么判断可见，见[《MySQL事务》](4%20MySQL事务)。

### 6.2 insert undo 与 update undo

**insert 产生的 undo 只对本事务有用，提交就能删；update 和 delete 产生的 undo 可能还有别的事务要用来读旧版本，提交后放进 history list 等 purge。**

|类型|由什么产生|记什么|提交后怎么处理|例子|
|---|---|---|---|---|
|**insert undo**（`TRX_UNDO_INSERT_REC`）|INSERT|表 ID 和新行的主键|直接删除，不需要 purge：新插入的行在提交前只有本事务看得见，没人需要它之前的版本|`insert into T values (5, 0)`|
|**update undo**（`TRX_UNDO_UPD_EXIST_REC`）|UPDATE 普通列|主键、被改列的编号和旧值（update vector），以及改之前的 `DB_TRX_ID`、`DB_ROLL_PTR`|放进 history list，等 purge|这条 update：记下 `ID=2` 和 `c` 的旧值 0|
|**update undo**（`TRX_UNDO_DEL_MARK_REC`）|DELETE|主键和改之前的事务信息；DELETE 本身只把记录的删除标记置 1|放进 history list，purge 时才真正删除记录|`delete from T where ID=2`|

update undo 还有一种 `TRX_UNDO_UPD_DEL_REC`，表示把一条已打删除标记的记录恢复成未删除。

**更新主键**会拆成两步：先把原记录标记删除，再插入一条新记录，分别产生一条 `TRX_UNDO_DEL_MARK_REC` 和一条 `TRX_UNDO_INSERT_REC`。例如 `update T set ID=3 where ID=2`，`ID=2` 这行被标记删除，`ID=3` 作为新行插入。

### 6.3 回滚段与 undo 页

**undo 存在回滚段里：每个回滚段有 1024 个 undo log segment，事务的 undo 在其中申请 undo 页；用得少的 undo 页可以被下一个事务接着用，所以一页里常常混着多个事务的 undo。**

|层级|是什么|数量|
|---|---|---|
|**回滚段**（rollback segment）|管理 undo 的单位，段头页里有 history list，记着已提交、还没 purge 的事务的 undo|InnoDB 1.1 起最多 128 个，此前只有 1 个；共享表空间的第 5 页记录所有回滚段头的位置|
|**undo log segment**|事务写 undo 时分到的段，在其中申请 undo 页|每个回滚段 1024 个，所以同时在线的读写事务最多 128 × 1024 个|
|**undo 页**|存放 undo 记录|提交时如果这一页已用空间不到 3/4，就留给下一个事务接着写|

**为什么要重用 undo 页？** 如果每个事务独占一个 undo 页，每秒 1000 个删改事务，每分钟就要 6 万个页、约 1GB，而 purge 每秒只能回收约 20 个页，磁盘撑不住。代价是一个 undo 页里混着多个事务的 undo，purge 时要做离散读，比较慢。

`show engine innodb status` 里的 `History list length` 就是 history list 里还没 purge 的 undo log 数量，purge 会让它变小；因为页可以重用，purge 之后它也不一定为 0。

undo 默认放在共享表空间 ibdata1 里；可以用 `innodb_undo_tablespaces` 把它放进独立的 undo 表空间文件，`innodb_undo_directory` 指定目录，大事务撑大回滚段时清理起来更方便。

8.0 初始化实例时默认建两个 undo 表空间，undo 不再放在系统表空间，`innodb_undo_log_truncate` 默认开启，`innodb_rollback_segments` 改为每个 undo 表空间的回滚段数；8.0.14 起可用 `CREATE UNDO TABLESPACE`、`DROP UNDO TABLESPACE` 在运行时增删 undo 表空间，用 `ALTER UNDO TABLESPACE ... SET ACTIVE / INACTIVE` 切换状态。

### 6.4 purge：什么时候真正删除

**delete 和 update 留下的旧记录、旧版本不能在提交时立刻清掉，因为别的事务可能还在读；purge 等到系统里没有任何读视图还需要它们时，才真正删除记录、回收 undo 页。**

以 `delete from T where ID=2` 为例：提交时，聚簇索引上 `ID=2` 这条记录只是删除标记被置 1，还留在 B+ 树里；如果 `c` 上有二级索引，二级索引里对应的记录同样只打删除标记（页不在内存时，这次标记先记进 Change Buffer，见[《MySQL体系结构》](1%20MySQL体系结构)），但不为它单独记 undo，回滚时靠聚簇索引的 undo 就能把它恢复。别的事务可能正通过 MVCC 读这一行的旧版本，所以要等 purge 判断这一行已经没有任何事务引用，才真正把它删掉。

**什么时候算“没人需要”**：系统里已经没有比这份 undo 更早的读视图。读视图里记着一个界限 `m_low_limit_no`，比它小的 undo 都可以被 purge，所以能清到哪里，取决于系统里最老的那个读视图。

**清理顺序**：history list 按事务提交的顺序把 undo log 串起来，先提交的在尾端。purge 先从 history list 找到要清理的第一个事务，清完后在它所在的 undo 页里顺便清理其他能清的事务，遇到还被引用的就停下，再回到 history list 取下一个。先查列表、再在页内顺带清理，是为了少做随机读；整页都清空的 undo 页可以重用。

|参数|作用|
|---|---|
|`innodb_purge_batch_size`|每次 purge 清理多少个 undo 页，InnoDB 1.2 起默认 300；设大了每次回收得多，太大则 CPU 和 IO 集中在 purge 上，一般不用调|
|`innodb_max_purge_lag`|history list 长度超过它，就给 DML 加延迟，让 purge 追上；默认 0，不限制。延迟按行算：delay = (history list 长度 − `innodb_max_purge_lag`) × 10 − 5 毫秒，一条更新 5 行的语句延迟 5 × delay|
|`innodb_max_purge_lag_delay`|上面这个延迟的上限（毫秒），避免 SQL 线程无限等待|

`innodb_max_purge_lag` 按能容忍多少没清理的旧版本来定，例如每个事务平均改 1KB、能容忍 100MB，就设 100000。限速的做法有争议，更好的办法是让 purge 自己跑得快：新版本把 purge 拆成独立的后台线程，还能开多个，后台线程见[《MySQL体系结构》](1%20MySQL体系结构)。

除了 `History list length`，还可以看 `show engine innodb status` 的 TRANSACTIONS 一段：`Trx id counter` 和 `Purge done for trx's n:o <` 后面的两个事务号相减，比如差 3028，说明大约有 3028 个事务的旧版本还没清理。

### 6.5 长事务为什么让 undo 膨胀

**长事务一直持有很老的读视图，从它开始之后产生的 update undo 都不能 purge，history list 越来越长，回滚段和表都跟着变大，即使这个事务什么都不做。**

可重复读下，事务的读视图从第一次快照读一直用到提交。这期间别的事务对任何行的修改都会留下 undo，而这个老视图理论上可能读任何一行的旧版本，所以这些 undo 一条都不能清。

|后果|表现|
|---|---|
|**回滚段膨胀**|undo 页越积越多。5.5 及以前 undo 和数据字典一起放在 ibdata1 里，长事务提交、回滚段清理之后文件也不会变小；有过数据只有 20GB、回滚段却有 200GB 的库，最后只能重建整个库|
|**表和索引变大**|没清理的旧版本和带删除标记的记录留在表和索引里，所有查询都要多扫|
|**读旧版本变慢**|一致性读要沿版本链逐个应用 undo 回推，链越长越慢，只查一行也可能很慢，案例见[《MySQL锁详解》](5%20MySQL锁详解)|
|**占着锁**|长事务还可能长期持有行锁，挡住别的更新|

监控上表现为 `History list length` 持续变大。怎么找出长事务、怎么在应用和数据库两端治理，见[《MySQL事务》](4%20MySQL事务)。

## 7 刷脏页与“抖一下”

**WAL 把写数据页推迟成了刷脏页：平时后台按磁盘能力、脏页比例和 redo 余量算出速度慢慢刷，只有 redo 写满、或一次要淘汰太多脏页时，更新和查询才会突然卡一下。**

### 7.1 脏页从哪来

**内存里的页和磁盘上的不一致就是脏页，写回磁盘后变成干净页；内存要腾地方时，干净页可以直接复用，脏页必须先刷盘。**

这条 update 提交后，`ID=2` 所在的页在 Buffer Pool 里是 `c=1`，磁盘上还是 `c=0`，这一页就是**脏页**；把它写回磁盘叫 **flush**，写完后内存和磁盘一致，叫**干净页**。脏页同时挂在 LRU 列表和 flush 列表上：LRU 列表管这个页还在不在内存里，flush 列表管它要不要刷盘。Buffer Pool 和 LRU 的机制见[《MySQL体系结构》](1%20MySQL体系结构)。

Buffer Pool 里的页有三种状态：还没用过的、用了而且干净的、用了而且脏的。InnoDB 会尽量把内存用满，长期运行的库几乎没有空闲页；要读一个新页时，就从 LRU 尾部淘汰最久不用的页，干净页直接拿来用，脏页要先刷盘。

**为什么淘汰脏页不能直接丢掉、等下次读进来再应用 redo？** 先刷盘可以让每个页只有两种状态：在内存里，内存就是最新的；不在内存里，磁盘就是最新的，读进来直接用。这样最简单，效率也最高。

### 7.2 触发刷脏的四种情况

**redo 写满、内存不够、系统空闲、正常关闭都会刷脏页；前两种发生在业务进行中，redo 写满时所有更新都要停下来等，是最要避免的。**

运行中 InnoDB 只做 **Fuzzy Checkpoint**，每次只刷一部分脏页；关闭时做 **Sharp Checkpoint**，把脏页全部刷完。几种情况的区别在于刷多少、从哪里取脏页、什么时候触发：

|触发情况|发生了什么|InnoDB 怎么刷|对性能的影响|例子|
|---|---|---|---|---|
|**redo 写满**|要推进 checkpoint，这段 redo 对应的所有脏页都得先刷盘|当前 LSN 和 checkpoint 的差距超过 redo 总大小的 75% 时异步刷，超过 90% 时同步刷，都刷到 75% 以下|最该避免：write pos 追上 checkpoint 时整个系统不再接受更新，监控上写入跌到 0|2 个 1GB 的 redo：差距到 1.5GB 开始异步刷，到 1.8GB 同步刷|
|**内存不够**|要读新页却没有空闲页，淘汰 LRU 尾部的页，碰上脏页先刷|后台保证 LRU 尾部有一批可用的页（`innodb_lru_scan_depth`，默认 1024）；脏页比例超过 `innodb_max_dirty_pages_pct` 也会强制刷一部分|常态；但一个查询要淘汰的脏页太多时，响应时间会明显变长|一条查询要读很多不在内存里的页，碰巧要淘汰的都是脏页|
|**系统空闲**|后台线程见缝插针地刷，忙的时候也会抽空刷|Master Thread 每秒或每 10 秒从 flush 列表刷一部分|一般没有影响；但“空闲”判断错了也会出事，见 7.5|业务低谷时把之前积下的脏页刷掉|
|**正常关闭**|把脏页全部刷盘，下次启动直接读磁盘，启动快|Sharp Checkpoint，关闭时做多少由 `innodb_fast_shutdown` 控制|不关心性能|`innodb_fast_shutdown=1` 关库时刷完所有脏页|

5.6 起前两种刷新都交给独立的 Page Cleaner 线程做，不再由碰上问题的用户线程自己刷；但刷得不够快、write pos 真追上 checkpoint 时，更新还是只能等。

### 7.3 刷多快：innodb_io_capacity 与脏页比例

**InnoDB 按 `innodb_io_capacity` 告诉它的磁盘能力定出“全力刷”的速度，再根据脏页比例和 redo 余量决定用几成力；这个参数要设成磁盘的 IOPS，设小了脏页会越积越多。**

**`innodb_io_capacity`** 表示磁盘每秒能做多少次 IO，InnoDB 用它算出全力刷脏页的速度。它应该设成磁盘的 IOPS，可以用 fio 做 16KB 随机读写的压测得到。

实际刷多快，看两个因素里更紧迫的那个：

|因素|怎么算|含义|
|---|---|---|
|**F1：脏页比例 M**|M 达到 `innodb_max_dirty_pages_pct` 时取 100，否则取 100 × M ÷ 上限|脏页越多，刷得越用力|
|**F2：redo 余量 N**|N 是当前 LSN 和 checkpoint LSN 的差，N 越大值越大|没刷盘的 redo 越多，离写满越近，刷得越用力|
|**刷脏速度**|`innodb_io_capacity` × max(F1, F2)%|两个因素里取大的|

开启 `innodb_adaptive_flushing`（自适应刷新）后，即使脏页比例还没到上限，也会根据 redo 产生的速度算出一个刷新量，而不是等超过阈值才一口气刷。

要避免抖动，就要盯住脏页比例，平时别让它经常接近上限：

```sql
select VARIABLE_VALUE into @a from performance_schema.global_status
  where VARIABLE_NAME = 'Innodb_buffer_pool_pages_dirty';
select VARIABLE_VALUE into @b from performance_schema.global_status
  where VARIABLE_NAME = 'Innodb_buffer_pool_pages_total';
select @a/@b;
```

**设小了会怎样？** 一台 SSD 主机把 `innodb_io_capacity` 设成了 300，InnoDB 以为磁盘很慢，刷脏页比产生脏页还慢，脏页越积越多，表现为写入慢、TPS 低，可主机的 IO 压力并不大。

`innodb_max_dirty_pages_pct` 设多少是一个权衡：太大，平时刷得少，内存大或压力大时一到阈值反而刷不过来，崩溃恢复也更久；太小，磁盘压力变大。

8.0 把 `innodb_max_dirty_pages_pct` 的默认值从 75 提到 90，并把 `innodb_max_dirty_pages_pct_lwm` 默认设为 10（脏页超过 10% 就开始预刷）；8.4.0 把 `innodb_io_capacity` 默认值从 200 改为 10000，`innodb_io_capacity_max` 为它的 2 倍，Linux 上 `innodb_flush_method` 在支持时默认 `O_DIRECT`，`innodb_page_cleaners` 默认等于 `innodb_buffer_pool_instances`。

### 7.4 刷新邻接页

**刷一个脏页时顺带把同一个区里相邻的脏页一起刷掉，在机械盘上能把随机写合并成少量 IO，在 SSD 上反而拖慢必要的刷脏，SSD 上应该关掉。**

`innodb_flush_neighbors` 为 1 时，刷一个脏页会检查它所在区（extent）里的其他页，是脏页就一起刷，邻居的邻居也会被连带；为 0 时只刷自己。

|磁盘|随机 IOPS|建议|原因|
|---|---|---|---|
|**机械盘**|几百|设 1|把多次随机写合并成一次，省下大量寻道|
|**SSD**|很高，往往不是瓶颈|设 0|让必要的刷脏更快结束；也避免把不太脏、马上又会变脏的页提前写掉|

### 7.5 “抖一下”的几个案例

**SQL 偶尔变慢、写入隔一会儿卡几秒，多半是刷脏页在作怪：先看 redo 配得够不够大、`innodb_io_capacity` 设得对不对、脏页比例高不高。**

|现象|原因|处理|
|---|---|---|
|**写操作每隔一小段时间就卡几秒；压测时开始很快、过一会儿变慢**|redo 配得太小。例如一台 128GB 内存、`innodb_io_capacity=20000` 的实例只配了一个 100MB 的 redo 文件，很快写满，频繁被迫推进 checkpoint；磁盘能力强所以很快恢复，表现为周期性地卡。这时 change buffer 的优化也失去了意义|按写入量把 redo 配大，例如 4 个 1GB|
|**写入慢、TPS 低，主机 IO 压力却不大**|SSD 上 `innodb_io_capacity` 设得太小，刷脏比产生脏页还慢|把 `innodb_io_capacity` 设成磁盘 IOPS|
|**一条平时很快的查询偶尔变慢**|要淘汰的页是脏页，还连带刷了邻居|SSD 上设 `innodb_flush_neighbors=0`；盯住脏页比例|
|**MySQL 异常重启后，一条全表扫描从约 2 分钟变成约 30 分钟**|崩溃恢复留下了大量脏页，库里只有这一个请求，MySQL 判断系统空闲，全力刷脏页，占满了磁盘 IO|用脚本每 0.5 秒发一条简单查询，让 MySQL 认为系统在忙、放慢刷脏，加载马上变快|

## 参考资料

1. 林晓斌，[《MySQL 实战 45 讲》](https://time.geekbang.org/column/intro/100020801)：《02 | 日志系统：一条SQL更新语句是如何执行的？》、《03 | 事务隔离：为什么你改了我还看不见？》、《08 | 事务到底是隔离的还是不隔离的？》、《12 | 为什么我的MySQL会“抖”一下？》、《15 | 答疑文章（一）：日志和索引相关问题》、《23 | MySQL是怎么保证数据不丢的？》、《24 | MySQL是怎么保证主备一致的？》、《45 | 自增id用完怎么办？》、《直播回顾 | 林晓斌：我的 MySQL 心路历程》
2. JavaGuide，[《数据库知识体系》](https://javaguide.cn/database/)：《MySQL三大日志(binlog、redo log和undo log)详解》、《SQL语句在MySQL中的执行过程》、《InnoDB存储引擎对MVCC的实现》
3. [MySQL 官方文档](https://dev.mysql.com/doc/)：8.0 参考手册《What Is New in MySQL 8.0》；8.4 参考手册《What Is New in MySQL 8.4》
4. [MySQL 源码（5.7 分支）](https://github.com/mysql/mysql-server/tree/5.7)：《storage/innobase/include/log0log.h》、《sql/binlog.cc》
5. 姜承尧，《MySQL 技术内幕：InnoDB 存储引擎（第 2 版）》
6. Baron Schwartz、Peter Zaitsev、Vadim Tkachenko，《高性能 MySQL（第 3 版）》
