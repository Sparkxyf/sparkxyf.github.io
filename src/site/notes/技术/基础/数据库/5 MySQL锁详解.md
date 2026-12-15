---
{"dg-publish":true,"permalink":"/技术/基础/数据库/5 MySQL锁详解/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 512" width="900" height="512" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>MySQL锁详解 全文结构</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-dim" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#9ca3af"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="511" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="300" y="16" width="300" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="41" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">MySQL 的锁</text>
<line x1="450" y1="56" x2="450" y2="72" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="72" width="860" height="52" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450" y="93" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">1 锁的分类</text>
<text x="450" y="114" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">粒度：全局 / 表 / 行 · 模式：S / X / IS / IX · 事务级的 lock 与内存里的 latch</text>
<line x1="450" y1="124" x2="450" y2="140" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="140" width="860" height="96" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="34" y="161" font-size="13" fill="#374151" text-anchor="start" font-weight="bold">Server 层</text>
<rect x="32" y="172" width="836" height="52" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450" y="193" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">2 全局锁与表级锁</text>
<text x="450" y="214" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">FTWRL 与一致性备份 · lock tables · MDL 读写锁 · 给小表加字段为什么堵死整张表 · Online DDL 的 MDL</text>
<line x1="450" y1="236" x2="450" y2="252" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="252" width="860" height="178" rx="8" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="273" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">InnoDB 引擎层：行锁</text>
<text x="866" y="273" font-size="11.5" fill="#1e3a8a" text-anchor="end" font-weight="bold">全篇核心是第 5 章</text>
<rect x="32" y="286" width="152" height="128" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="108" y="311" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">3 行锁与两阶段锁</text>
<text x="108" y="337" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">锁加在索引上</text>
<text x="108" y="359" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">到事务结束才释放</text>
<text x="108" y="381" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">死锁检测 · 热点行</text>
<line x1="184" y1="350" x2="200" y2="350" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="202" y="286" width="152" height="128" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="278" y="311" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">4 间隙锁与 next-key</text>
<text x="278" y="337" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">幻读有什么问题</text>
<text x="278" y="359" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">间隙锁只挡插入</text>
<text x="278" y="381" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">前开后闭区间</text>
<line x1="354" y1="350" x2="370" y2="350" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="372" y="286" width="152" height="128" rx="6" fill="#bfdbfe" stroke="#3b82f6" stroke-width="1.8"/>
<text x="448" y="311" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">5 加锁规则与案例</text>
<text x="448" y="337" font-size="11.5" fill="#374151" text-anchor="middle" font-weight="normal">两个原则 · 两个优化</text>
<text x="448" y="359" font-size="11.5" fill="#374151" text-anchor="middle" font-weight="normal">一个 bug</text>
<text x="448" y="381" font-size="11.5" fill="#374151" text-anchor="middle" font-weight="normal">八个案例 · 动态加锁</text>
<rect x="542" y="286" width="152" height="128" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="618" y="311" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">6 insert 与自增锁</text>
<text x="618" y="337" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">插入意向锁</text>
<text x="618" y="359" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">唯一键冲突加的锁</text>
<text x="618" y="381" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">自增锁 · 自增值空洞</text>
<rect x="712" y="286" width="152" height="128" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="788" y="311" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">7 锁定读与乐观锁</text>
<text x="788" y="337" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">for update / for share</text>
<text x="788" y="359" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">丢失更新</text>
<text x="788" y="381" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">版本号与条件更新</text>
<line x1="450" y1="430" x2="450" y2="446" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="446" width="860" height="52" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450" y="467" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">8 锁等待与死锁排查</text>
<text x="450" y="488" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">先看线程状态分清哪一层的锁 · sys 库与 performance_schema 查询 · 读懂死锁日志</text>
</svg>


|章节|说明|
|---|---|
|1 锁的分类|按粒度分全局锁、表级锁、行锁，按模式分 S、X 和表级的意向锁 IS、IX；本篇讲的都是事务级的 lock，和保护内存结构的 latch 是两回事|
|2 全局锁与表级锁|全局锁基本只用于备份，表锁只在老的 MyISAM 代码里出现，日常最容易出事的是 MDL：一条拿不到写锁的 DDL 会把这张表后面的所有读写都堵住|
|3 行锁、两阶段锁与死锁|行锁加在索引记录上，到事务结束才释放，所以最容易冲突的更新要放到事务最后；死锁默认由 InnoDB 主动检测并回滚一个事务，热点行上检测本身会吃光 CPU|
|4 幻读、间隙锁与 next-key lock|行锁锁不住还不存在的行，可重复读下 InnoDB 用间隙锁加行锁组成的 next-key lock 挡住插入，代价是锁的范围变大、多出一类死锁|
|5 加锁规则与案例|“两个原则、两个优化、一个 bug”能推出可重复读下一条语句锁了什么，八个案例都在表 t 上推一遍；规则只保证适用到 5.7.24 和 8.0.13|
|6 insert 与自增的锁|普通 insert 很轻，锁多起来是在 insert…select、唯一键冲突和并发插入同一个唯一值时；自增值只保证递增，不保证连续|
|7 锁定读与乐观锁|“先读再写”要么用 `for update` 在读的时候就加锁，要么用版本号或条件更新做乐观锁，按影响行数判断成败|
|8 锁等待与死锁排查|先看线程状态分清是 Server 层还是引擎层的锁，再用 sys 库和 performance_schema 找到持锁的线程；死锁看 `show engine innodb status`|

## 1 锁的分类

**MySQL 的锁按粒度分全局锁、表级锁、行锁三级，按模式分共享锁 S 和排他锁 X；表级另有意向锁 IS、IX，让表锁和行锁不必互相逐行检查。**

全篇用同一张表 t 推演，隔离级别默认是可重复读（RR）：

```sql
CREATE TABLE t (
  id int PRIMARY KEY,
  c  int,
  d  int,
  KEY c (c)
) ENGINE=InnoDB;

INSERT INTO t VALUES (0,0,0),(5,5,5),(10,10,10),(15,15,15),(20,20,20),(25,25,25);
```

id 是主键，c 上有普通索引，d 上没有索引。下文说“索引 c 上的 (5,10)”，指索引 c 里 5 和 10 两项之间的那段间隙。

### 1.1 按粒度：全局锁、表级锁、行锁

**粒度越大，实现越简单、加锁越快，但冲突越多、并发越差；全局锁、表锁、MDL 由 Server 层实现，意向锁、自增锁和行锁由 InnoDB 实现。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 484" width="900" height="484" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>MySQL 锁的分类</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-dim" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#9ca3af"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="483" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="330" y="16" width="240" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="41" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">MySQL 的锁（按粒度）</text>
<path d="M450,56 L450,70 L120.0,70 L120.0,84" fill="none" stroke="#d1d5db" stroke-width="1.5"/>
<path d="M450,56 L450,70 L386.0,70 L386.0,84" fill="none" stroke="#d1d5db" stroke-width="1.5"/>
<path d="M450,56 L450,70 L716.0,70 L716.0,84" fill="none" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="84" width="200" height="290" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="120" y="106" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">全局锁</text>
<text x="120" y="126" font-size="11.5" fill="#9ca3af" text-anchor="middle" font-weight="normal">Server 层</text>
<rect x="32" y="140" width="176" height="104" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="120" y="164" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">FTWRL</text>
<text x="120" y="188" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">整个实例变成只读</text>
<text x="120" y="208" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">增删改、DDL、更新类</text>
<text x="120" y="226" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">事务的提交都被挡住</text>
<text x="120" y="290" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">用途：全库逻辑备份</text>
<text x="120" y="310" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">全 InnoDB 库改用</text>
<text x="120" y="330" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">--single-transaction</text>
<rect x="236" y="84" width="300" height="290" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="386" y="106" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">表级锁</text>
<text x="386" y="126" font-size="11.5" fill="#9ca3af" text-anchor="middle" font-weight="normal">一部分在 Server 层，一部分在 InnoDB</text>
<rect x="248" y="140" width="276" height="48" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="260" y="160" font-size="12.5" fill="#374151" text-anchor="start" font-weight="bold">表锁 lock tables</text>
<text x="512" y="160" font-size="11" fill="#9ca3af" text-anchor="end" font-weight="normal">Server 层</text>
<text x="260" y="179" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">read / write；也限制本线程能访问的表</text>
<rect x="248" y="196" width="276" height="48" rx="6" fill="#ffffff" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="260" y="216" font-size="12.5" fill="#374151" text-anchor="start" font-weight="bold">MDL 元数据锁（读 / 写）</text>
<text x="512" y="216" font-size="11" fill="#9ca3af" text-anchor="end" font-weight="normal">Server 层</text>
<text x="260" y="235" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">访问表时自动加，事务提交才释放</text>
<rect x="248" y="252" width="276" height="48" rx="6" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="260" y="272" font-size="12.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">意向锁 IS / IX</text>
<text x="512" y="272" font-size="11" fill="#2563eb" text-anchor="end" font-weight="normal">InnoDB</text>
<text x="260" y="291" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">加行锁前先在表上加，免得逐行检查</text>
<rect x="248" y="308" width="276" height="48" rx="6" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="260" y="328" font-size="12.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">AUTO-INC 自增锁</text>
<text x="512" y="328" font-size="11" fill="#2563eb" text-anchor="end" font-weight="normal">InnoDB</text>
<text x="260" y="347" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">分配自增值时加，不等事务结束</text>
<rect x="552" y="84" width="328" height="290" rx="8" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="716" y="106" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">行锁（只在 InnoDB）</text>
<text x="716" y="126" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">锁的是索引记录，按两阶段锁协议到事务结束才释放</text>
<rect x="564" y="140" width="304" height="48" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="576" y="160" font-size="12.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">记录锁 Record Lock</text>
<text x="576" y="179" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">锁一条索引记录</text>
<rect x="564" y="196" width="304" height="48" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="576" y="216" font-size="12.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">间隙锁 Gap Lock</text>
<text x="576" y="235" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">锁两条记录之间的间隙，只挡插入</text>
<rect x="564" y="252" width="304" height="48" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="576" y="272" font-size="12.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">next-key lock</text>
<text x="576" y="291" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">间隙锁 + 记录锁，前开后闭区间</text>
<rect x="564" y="308" width="304" height="48" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="576" y="328" font-size="12.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">插入意向锁</text>
<text x="576" y="347" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">insert 前对要插入的间隙申请</text>
<text x="856" y="216" font-size="11" fill="#d97706" text-anchor="end" font-weight="bold">RR</text>
<text x="856" y="272" font-size="11" fill="#d97706" text-anchor="end" font-weight="bold">RR</text>
<line x1="40" y1="402" x2="860" y2="402" stroke="#9ca3af" stroke-width="1.5" marker-end="url(#e-dim)"/>
<text x="450" y="394" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">粒度越小 → 并发越高，加锁开销越大</text>
<rect x="20" y="416" width="860" height="52" rx="6" fill="#fffbeb" stroke="#fcd34d" stroke-width="1.2"/>
<text x="450" y="437" font-size="12" fill="#92400e" text-anchor="middle" font-weight="bold">按模式：共享锁 S（读锁）之间兼容，排他锁 X（写锁）和谁都冲突；行锁、表锁都分 S / X</text>
<text x="450" y="458" font-size="11.5" fill="#92400e" text-anchor="middle" font-weight="normal">意向锁只在表级，只和整表的 S / X 冲突；标 RR 的两种锁只在可重复读隔离级别下使用</text>
</svg>


|粒度|锁|谁实现|怎么加上|在表 t 上的例子|
|---|---|---|---|---|
|**全局锁**|`flush tables with read lock`（FTWRL）|Server 层|显式执行|执行后，对 t 的 insert、update、alter 都被挡住|
|**表级锁**|表锁 `lock tables … read/write`|Server 层|显式执行|`lock tables t read` 之后，别的线程不能写 t|
|**表级锁**|元数据锁 MDL（metadata lock）|Server 层|访问表时自动加|`select * from t` 拿 MDL 读锁，`alter table t …` 要 MDL 写锁|
|**表级锁**|意向锁 IS、IX（intention lock）|InnoDB|加行锁前自动加|`update t set d=d+1 where id=5` 先在 t 上加 IX，再锁 id=5|
|**表级锁**|自增锁（AUTO-INC lock）|InnoDB|分配自增值时自动加|往自增主键的表插入一行，分到 id 就放|
|**行锁**|记录锁、间隙锁、next-key lock、插入意向锁|InnoDB|语句执行时沿索引自动加|`update t set d=d+1 where id=5` 锁住主键上 id=5 这一项|

表锁开销小、加锁快、不会死锁，但同一张表同一时刻只能有一个更新；行锁并发高，代价是加锁开销大、会出现死锁。MyISAM 只有表锁，这是它被 InnoDB 替代的重要原因之一。

### 1.2 按模式：S、X 与意向锁

**S 锁之间兼容，X 锁和谁都冲突；意向锁只表示“这张表里有行被加了 S 或 X 锁”，它只和整表的 S、X 冲突，意向锁之间、意向锁和行锁之间都不冲突。**

- **共享锁 S（shared lock，读锁）**：持有者可以读这一行，别人还能再加 S 锁。`select … lock in share mode` 加的是 S 锁。
- **排他锁 X（exclusive lock，写锁）**：持有者可以改、删这一行，别人加什么锁都要等。`update`、`delete`、`select … for update` 加的是 X 锁。

表级锁的兼容矩阵（行是已持有的锁，列是新申请的锁）：

| |X|IX|S|IS|
|---|---|---|---|---|
|**X**|冲突|冲突|冲突|冲突|
|**IX**|冲突|兼容|冲突|兼容|
|**S**|冲突|冲突|兼容|兼容|
|**IS**|冲突|兼容|兼容|兼容|

**为什么要意向锁？** 事务 A 执行 `update t set d=d+1 where id=5`，只锁了 id=5 一行。事务 B 想给整张 t 加表级 S 锁，就得先确认 t 里没有哪一行被加了 X 锁。没有意向锁，B 只能把每一行查一遍，表一大就不可行；有了意向锁，A 加行锁之前先在 t 上挂一个 IX，B 一看 IX 和自己要的 S 冲突，直接等待。

反过来，两个事务改 t 的不同行，各自在 t 上加 IX，IX 和 IX 兼容，互不影响，真正的冲突留给行锁去判断。所以意向锁除了整表的加锁请求（比如 `lock tables … write`）什么都不挡。

### 1.3 lock 与 latch

**本篇讲的锁都是 lock：锁的是表和行，持有到事务结束，有死锁检测；latch 是保护内存数据结构的轻量锁，只在访问临界区时持有一瞬间，不做死锁检测。**

|对比|lock|latch|
|---|---|---|
|**作用对象**|事务|线程|
|**保护什么**|表、行这些数据库内容|缓冲池链表、锁系统的哈希表这类内存数据结构|
|**持有多久**|整个事务，一般到 commit 或 rollback|只在访问临界资源时|
|**种类**|表锁、行锁、意向锁|互斥量（mutex）、读写锁（rwlock）|
|**死锁**|用等待图、超时来检测和处理|不检测，靠固定的加锁顺序避免|
|**怎么看**|`show engine innodb status`、`performance_schema.data_locks`|`show engine innodb mutex`|

**InnoDB 也不做锁升级。** 有的数据库把锁当成稀缺资源，一条 SQL 在同一个对象上持有的行锁超过阈值，就升级成表锁，并发随之下降。InnoDB 按“每个事务访问的每个页”管理锁，用位图标出页里哪些记录被锁，锁一条记录和锁一页里的多条记录开销基本一样，所以不需要升级。估算一下：3 亿条记录的表做一次全表更新，如果每条记录一个 10 字节的锁对象，光锁就要约 3GB 内存；按页用位图、每页锁信息 30 字节，只要约 90MB。

锁系统本身也要靠 latch 保护：8.0.21 起，锁系统的全局互斥量 `lock_sys->mutex` 拆成了按表、按页分片的 latch。

## 2 全局锁与表级锁

**全局锁和表级锁都在 Server 层实现：全局锁基本只用于备份，表锁只在老的 MyISAM 代码里出现；日常最容易出事的是 MDL，它自动加、到事务提交才放，一条拿不到写锁的 DDL 能把整张表的读写都堵住。**

### 2.1 全局锁：FTWRL 与一致性备份

**FTWRL 让整个实例只读，代价是备份期间主库停写、备库停止应用 binlog；库里全是 InnoDB 表时，用 `mysqldump --single-transaction` 在一致性视图里备份，不必加全局锁。**

执行 `flush tables with read lock` 之后，其他线程的增删改、DDL（建表、改表结构）、更新类事务的提交都会被挡住。

**为什么备份要一个一致的时间点？** 备份不是一瞬间完成的。例如先备份用户余额表，这时用户买了一门课，再备份已购课程表，备份里就是“余额没扣、课程多了一门”。两张表不在同一个逻辑时间点，这份备份恢复出来就是错的。

|做法|怎么拿到一致的时间点|代价|适用|
|---|---|---|---|
|**FTWRL**|整个实例只读|在主库备份，期间业务不能更新；在备库备份，期间不能应用主库的 binlog，造成主备延迟|库里有 MyISAM 这类不支持事务的表|
|**`mysqldump --single-transaction`**|导数据前启动一个可重复读事务，拿到一致性视图|靠 MVCC，备份期间业务照常更新|所有表都用支持事务的引擎|
|**`set global read_only=1`**|整个实例只读|有的系统用 read_only 判断主库还是备库，改它影响面更大；客户端异常断开后库会一直只读，而 FTWRL 的连接断开会自动释放全局锁；对有 super 权限的用户不生效|不用来做备份|

库被全局锁锁住期间，给任何表加字段也都会被挡住。

### 2.2 表锁：lock tables

**`lock tables` 除了限制别的线程，也限制本线程只能访问锁住的表；InnoDB 有行锁，一般用不到它。**

线程 A 执行 `lock tables t1 read, t2 write` 之后：

|谁|能做什么|不能做什么|
|---|---|---|
|**其他线程**|读 t1|写 t1，读写 t2|
|**线程 A 自己**|读 t1，读写 t2|写 t1，访问 t1、t2 以外的任何表|

`unlock tables` 主动释放，客户端断开时自动释放。代码里还出现 `lock tables`，多半是两种情况：表还是 MyISAM，应该安排换引擎；引擎已经换成 InnoDB 但代码没改，把 `lock tables` / `unlock tables` 换成 `begin` / `commit` 即可。

### 2.3 MDL：自动加的表级锁

**MDL 在访问表时自动加：增删改查拿 MDL 读锁，改表结构拿 MDL 写锁；读锁之间兼容，读写、写写互斥；事务里拿到的 MDL 要到事务结束才释放。**

MDL 防的是 DML 和 DDL 并发冲突：一个查询正在遍历 t，另一个线程把 t 的一列删了，查询拿到的结果就和表结构对不上。

|已持有＼申请|MDL 读锁|MDL 写锁|
|---|---|---|
|**MDL 读锁**|兼容：多个线程同时增删改查 t|互斥：`alter table t …` 要等|
|**MDL 写锁**|互斥：改表结构期间增删改查要等|互斥：两个线程同时给 t 加字段要排队|

**释放时机是坑的来源。** MDL 在语句开始时申请，语句结束后不释放，要等整个事务结束。autocommit 下单独执行的 select，语句结束就放；`begin` 之后执行的 select，会一直占着 t 的 MDL 读锁，直到 commit 或 rollback。语句执行失败，已经拿到的 MDL 也不会提前释放。

读、写只是简化的说法，实际的 MDL 分得更细，`performance_schema.metadata_locks` 里能看到 `SHARED_READ`、`SHARED_WRITE`、`SHARED_UPGRADABLE`、`EXCLUSIVE` 等类型。

### 2.4 给小表加个字段，为什么能把整个库堵死

**长事务占着 MDL 读锁，alter 要等写锁；等待中的写锁请求优先于读锁请求，于是排在它后面的所有增删改查都跟着等，表查询频繁时线程很快被打满；所以加字段前先处理长事务，并给 DDL 设一个短的等待时间。**

|时刻|session A|session B|session C|session D|
|---|---|---|---|---|
|T1|`begin;` `select * from t limit 1;`（拿到 MDL 读锁，事务不提交）||||
|T2||`select * from t limit 1;`（读锁兼容，正常返回）|||
|T3|||`alter table t add f int;`（要 MDL 写锁，被 A 挡住）||
|T4||||`select * from t limit 1;`（被 C 挡住）|

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 410" width="900" height="410" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>MDL 阻塞链</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-dim" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#9ca3af"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="409" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="20" y="34" font-size="15" fill="#1f2937" text-anchor="start" font-weight="bold">表 t 的 MDL：一条拿不到写锁的 alter，把后面所有读写都挡住</text>
<text x="20" y="56" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">读锁之间兼容，读写、写写互斥；等锁时写锁请求优先于读锁请求，所以后来的读锁只能排在写锁后面</text>
<rect x="20" y="76" width="860" height="92" rx="8" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="34" y="98" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">已拿到</text>
<rect x="110" y="88" width="300" height="66" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="124" y="110" font-size="12" fill="#065f46" text-anchor="start" font-weight="bold">A：begin; select * from t limit 1;</text>
<text x="124" y="132" font-size="11.5" fill="#374151" text-anchor="start" font-weight="normal">MDL 读锁；事务没提交，读锁一直不放</text>
<rect x="430" y="88" width="280" height="66" rx="6" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="444" y="110" font-size="12" fill="#6b7280" text-anchor="start" font-weight="bold">B：select * from t limit 1;</text>
<text x="444" y="132" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">MDL 读锁，和 A 兼容；语句结束就释放</text>
<rect x="20" y="190" width="860" height="110" rx="8" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.2"/>
<text x="34" y="212" font-size="13" fill="#991b1b" text-anchor="start" font-weight="bold">排队等待</text>
<text x="34" y="230" font-size="11.5" fill="#991b1b" text-anchor="start" font-weight="normal">（写锁优先）</text>
<rect x="130" y="204" width="220" height="80" rx="6" fill="#ffffff" stroke="#dc2626" stroke-width="1.6"/>
<text x="144" y="226" font-size="12" fill="#991b1b" text-anchor="start" font-weight="bold">C：alter table t add f int;</text>
<text x="144" y="248" font-size="11.5" fill="#374151" text-anchor="start" font-weight="normal">要 MDL 写锁，和 A 的读锁互斥</text>
<text x="144" y="268" font-size="11.5" fill="#374151" text-anchor="start" font-weight="normal">→ 等 A 提交</text>
<rect x="380" y="204" width="200" height="80" rx="6" fill="#ffffff" stroke="#d97706" stroke-width="1.2"/>
<text x="394" y="226" font-size="12" fill="#92400e" text-anchor="start" font-weight="bold">D：select * from t …</text>
<text x="394" y="248" font-size="11.5" fill="#374151" text-anchor="start" font-weight="normal">只要读锁，和 A 兼容</text>
<text x="394" y="268" font-size="11.5" fill="#374151" text-anchor="start" font-weight="normal">但排在 C 的写锁后面</text>
<rect x="610" y="204" width="256" height="80" rx="6" fill="#ffffff" stroke="#d97706" stroke-width="1.2" stroke-dasharray="4 2"/>
<text x="624" y="226" font-size="12" fill="#92400e" text-anchor="start" font-weight="bold">E、F…：之后所有增删改查</text>
<text x="624" y="248" font-size="11.5" fill="#374151" text-anchor="start" font-weight="normal">全部排队，表 t 不可读写</text>
<text x="624" y="268" font-size="11.5" fill="#374151" text-anchor="start" font-weight="normal">客户端超时重试 → 连接越堆越多</text>
<line x1="380" y1="244" x2="352" y2="244" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<line x1="610" y1="244" x2="582" y2="244" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<path d="M240,204 L240,180 L240,156" fill="none" stroke="#dc2626" stroke-width="1.5" stroke-dasharray="5 3" marker-end="url(#e-red)"/>
<text x="248" y="182" font-size="11.5" fill="#dc2626" text-anchor="start" font-weight="normal">等</text>
<rect x="20" y="318" width="860" height="76" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="34" y="340" font-size="13" fill="#374151" text-anchor="start" font-weight="bold">怎么解开</text>
<text x="34" y="362" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">A 提交或被 kill → C 拿到写锁，做完要独占的那一小步 → D、E、F 依次拿到读锁；加字段前先查 innodb_trx 有没有长事务，</text>
<text x="34" y="382" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">热点表则给 DDL 设一个短的 MDL 等待时间，拿不到就放弃、稍后重试，别让它一直挡在队首</text>
</svg>


D 只要读锁，和 A 是兼容的，为什么也被挡？等 MDL 的请求有先后：写锁请求的优先级比读锁请求高，C 的写锁请求在等，后来的读锁就得排在它后面，这样写锁才不会被源源不断的读锁“饿死”。结果是 C 之后对 t 的所有增删改查都在等，表完全不能读写。如果 t 上查询频繁，客户端又有超时重试（断开后建新连接再试），连接越堆越多，很快把库的线程打满。这就是“只给一张小表加了个字段，整个库挂了”。

这个实验是在 5.6 上做的，5.7 调整过 MDL 的加锁策略，同样几条语句不一定能原样复现。但长事务挡住 DDL、DDL 再挡住后面所有读写的结构没变，MySQL 8.0 手册在 Online DDL 一节用的就是同一个例子：事务里的 select 持有 MDL，alter 等排他 MDL，之后的 select 被这个还在等待的请求挡住。

**Online DDL 也绕不开 MDL。** Online DDL 在开始和结束时都要拿 MDL 写锁，只有中间最耗时的拷数据阶段降成读锁、允许增删改（重建表的完整流程见[《MySQL索引》](3%20MySQL索引)）。8.0 手册的说法更细：开始时先拿可升级的共享 MDL，准备语句时按需短暂升级为排他 MDL，提交新的表定义时再升级为排他 MDL。不管哪种说法，开头和结尾那一下写锁只要撞上长事务，就会卡在上图 C 的位置。

**怎么安全地给小表加字段**

|情况|做法|
|---|---|
|**表上可能有长事务**|先查 `information_schema.innodb_trx`，要改的表上有长事务在跑，就先暂停 DDL，或者 kill 掉这个长事务|
|**热点表，请求很频繁**|kill 长事务也没用，新请求马上又来。让 DDL 拿不到 MDL 写锁就先放弃：在执行 DDL 的会话里把 `lock_wait_timeout`（等 MDL 的超时秒数，默认 31536000 秒即一年）设小，超时后过一会儿再重试；MariaDB 还提供 `ALTER TABLE t NOWAIT ADD COLUMN …`、`ALTER TABLE t WAIT N ADD COLUMN …` 这样的语法|
|**用 pt-online-schema-change 这类工具**|它们最后也要改表结构、拿 MDL，同样会遇到上面的问题|

8.0.12 起，加列（当时只能加在最后）、增删列默认值等操作支持 `ALGORITHM=INSTANT`，只改数据字典里的元数据、不拷数据；8.0.29 起加列可以放在任意位置。

### 2.5 逻辑备份遇上 DDL

**`mysqldump --single-transaction` 导完一张表，就用回滚到保存点的办法释放这张表的 MDL 读锁；主库的 DDL 传到备库时落在哪一步，决定了备份是报错、拖出主备延迟，还是平安无事。**

在备库上用 `--single-transaction` 备份时，mysqldump 对每张表执行的关键语句：

|语句|作用|
|---|---|
|Q1：把会话隔离级别再设一次可重复读|确保一致性读|
|Q2：`START TRANSACTION WITH CONSISTENT SNAPSHOT`|语句执行完就拿到一致性视图|
|Q3：`SAVEPOINT sp`|设一个保存点|
|Q4：`show create table t1`|取表结构|
|Q5：`SELECT * FROM t1`|导数据，执行期间持有 t1 的 MDL 读锁|
|Q6：`ROLLBACK TO SAVEPOINT sp`|释放 t1 的 MDL 读锁|

|主库对 t1 做的 DDL（比如加一列）传到备库的时刻|备库上的现象|
|---|---|
|**Q4 之前**|没有影响，备份拿到的是 DDL 之后的表结构|
|**Q4 之后、Q5 之前**|表结构变了，Q5 报 `Table definition has changed, please retry transaction`，mysqldump 终止|
|**Q5 执行期间**|mysqldump 占着 t1 的 MDL 读锁，备库应用这条 DDL 被挡住，出现主备延迟，直到 Q6 执行完|
|**Q6 之后**|MDL 已经释放，没有影响，备份拿到的是 DDL 之前的表结构|

## 3 行锁、两阶段锁与死锁

**InnoDB 的行锁加在索引记录上，按两阶段锁协议在需要时加上、事务结束才释放；锁等待成环就是死锁，InnoDB 默认主动检测并回滚一个代价小的事务，但在热点行上，检测本身会吃光 CPU。**

### 3.1 两阶段锁：锁到事务结束才释放

**行锁在需要时才加，不需要了也不会马上释放，要等事务提交或回滚；所以一个事务要锁多行时，把最可能冲突、最影响并发的那一行放到最后去锁。**

|时刻|session A|session B|
|---|---|---|
|T1|`begin;` `update t set d=d+1 where id=5;` `update t set d=d+1 where id=10;`||
|T2||`begin;` `update t set d=d+1 where id=5;`（阻塞）|
|T3|`commit;`|拿到 id=5 的锁，继续执行|

A 改完 id=5 之后再也没碰过它，锁却一直留到 T3，B 也就等到 T3。这就是两阶段锁协议（two-phase locking）：事务执行过程中只加锁不放锁，提交或回滚时一次性全部释放。

**怎么利用？** 例：电影票交易包含三步：① 从顾客 A 的余额里扣钱；② 给影院 B 的账户加钱；③ 记一条交易日志。多个顾客同时买同一家影院的票，冲突集中在 ②，因为大家改的是影院账户这同一行。把顺序排成 ③、①、②，影院账户这一行的锁只在事务最后一小段时间里持有，锁等待最少。

**大操作也要注意持锁时间。** 例：删掉表里前 10000 行，有三种做法：

|做法|问题|
|---|---|
|`delete from T limit 10000` 一次删完|单条语句执行时间长，锁持有时间也长；大事务还会造成主备延迟|
|一个连接里循环 20 次 `delete from T limit 500`|相对最好：每次锁的行少、持锁时间短|
|20 个连接同时执行 `delete from T limit 500`|人为制造锁冲突|

### 3.2 行锁锁的是索引记录

**InnoDB 的行锁加在索引项上：语句走哪个索引、扫过哪些索引项，就锁哪些；更新语句用不上索引时，会把整张表的记录都锁住。**

|语句|走的索引|锁住的东西|
|---|---|---|
|`update t set d=d+1 where id=5`|主键|主键上 id=5 这一项|
|`select * from t where c=5 for update`|索引 c，再回表|索引 c 上 c=5 这一项（RR 下还有间隙），以及主键上 id=5 这一项|
|`select * from t where d=5 for update`|d 没有索引，全表扫描主键|扫过的每一项都加锁，RR 下连间隙一起锁，相当于锁全表，到事务结束才放|

- **扫到的都锁，不管 WHERE 里别的条件。** 加锁读、update、delete 会给执行过程中扫描到的每一条索引记录加锁，即使 WHERE 里还有别的条件把这一行排除掉。所以只能在 Server 层过滤的条件帮不了少锁行，给更新语句的条件列建好索引，既快又锁得少。
- **走二级索引的排他锁会连带主键。** 用二级索引查找、要加的是排他锁时，InnoDB 还会找到对应的聚簇索引记录，给它也加锁。共享锁走覆盖索引时只锁二级索引，这个差别在第 5 章案例二里会用到。
- **读提交下会提前放掉不满足条件的行**，可重复读下要留到事务结束，对比见 5.7。

### 3.3 锁等待超时与死锁检测

**死锁有两种处理办法：等 `innodb_lock_wait_timeout`（默认 50 秒）超时，或者由 `innodb_deadlock_detect`（默认开启）主动检测、立即回滚其中一个事务；在线服务用主动检测，超时只作兜底。**

死锁是几个事务互相等待对方持有的锁。在 t 上的最简单的一种（AB-BA）：

|时刻|session A|session B|
|---|---|---|
|T1|`begin;` `update t set d=d+1 where id=5;`|`begin;` `update t set d=d+1 where id=10;`|
|T2|`update t set d=d+1 where id=10;`（等 B）||
|T3||`update t set d=d+1 where id=5;`（等 A，成环）|

|处理方式|怎么做|问题|
|---|---|---|
|**等超时**|等锁超过 `innodb_lock_wait_timeout` 就报 1205 错误|默认 50 秒，在线服务等不起；设成 1 秒这种小值，普通的锁等待也会被误伤|
|**主动检测**|每当有事务进入锁等待，就沿等待图（wait-for graph）查有没有成环；有环就回滚其中一个事务，另一个马上拿到锁，被回滚的一方报 1213 错误|检测有成本，热点行上会很贵，见 3.4|

- **回滚谁**：InnoDB 尽量挑“小”事务回滚，大小按插入、更新、删除的行数衡量。`information_schema.innodb_trx` 的 `trx_weight` 列反映的就是这个权重。
- **超时之后事务还开着**：1205 只回滚超时的那一条语句，事务前面的操作还在，事务也没结束。`innodb_rollback_on_timeout` 设为 ON 才回滚整个事务，它默认 OFF，而且不能在运行时修改。应用捕获 1205 之后，必须明确执行 commit 或 rollback。
- **死锁不一样**：报 1213 时 InnoDB 已经回滚了整个事务，应用重试整个事务即可，不用再自己 rollback。
- **只有真要等锁时才检测**：要加锁的行上已经有别人的锁，才做一次检测；一致性读不加锁，不参与。检测也只从新进入等待的事务出发，沿它所在的等待链扫描。
- **死锁概率增长得很快**：设系统里有 n 个事务、每个事务操作 r 行、数据集合有 R 行，一个事务碰上死锁的概率约为 n·r⁴/4R²。事务越多、每个事务锁的行越多、数据越集中，越容易死锁，其中 r 是四次方，所以缩短事务最有效。

8.0.20 起，等锁的事务按 CATS 算法排定授锁顺序，不再先来先得，调度权重可以在 `information_schema.innodb_trx` 的 `TRX_SCHEDULE_WEIGHT` 列查到。

### 3.4 热点行：死锁检测的代价

**所有事务都更新同一行时，每个新来的等待者都要做一次 O(n) 的检测，1000 个并发线程就是百万量级的检测量，表现为 CPU 接近 100%、每秒却执行不了几个事务；根本办法是控制同时更新同一行的并发数。**

例：影院做活动，一年的电影票低价预售，所有交易都要给影院账户这一行加钱。活动一开始，数据库 CPU 接近 100%，每秒不到 100 个事务。

|思路|做法|代价|
|---|---|---|
|**关掉死锁检测**|`innodb_deadlock_detect=off`，靠锁等待超时兜底|只在确定业务不会死锁时才能用。死锁回滚后由业务重试是无损的，关掉检测后变成大量超时，是有损的|
|**控制并发度**|同一行最多同时有 10 个线程在更新，检测成本就很低|在客户端控制不现实：600 个客户端每个限 5 个并发，汇总到数据库峰值仍可达 3000。要放在中间件里，或者改 MySQL 源码，让更新同一行的请求在进入引擎之前排队|
|**一行拆成逻辑上的多行**|影院账户拆成 10 条记录，总额是 10 条之和，每次随机挑一条加钱，冲突概率降到原来的 1/10|要结合业务细化设计，比如有退票扣钱时，要处理某条记录减到 0 的情况|

调整语句顺序不能完全避免死锁；减少死锁影响的主要方向，是控制访问同一资源的并发事务数。

## 4 幻读、间隙锁与 next-key lock

**行锁锁不住还不存在的行，挡不住插入就会出现幻读，进而破坏加锁语义、让数据和 binlog 不一致；InnoDB 在可重复读下引入间隙锁，和行锁合成 next-key lock，代价是锁的范围变大、多出一类死锁。**

### 4.1 幻读有什么问题

**幻读（定义见[《MySQL事务》](4%20MySQL事务)）的麻烦不在“多看到一行”，而在两件事：加锁的语义被打破，数据和 binlog 对不上。**

先假设 `select * from t where d=5 for update` 只锁 d=5 的那一行 id=5（这是为了说明问题做的假设，实际并不这样加锁）：

|时刻|session A|session B|session C|
|---|---|---|---|
|T1|`begin;` `select * from t where d=5 for update;`（Q1：返回 id=5）|||
|T2||`update t set d=5 where id=0;` `update t set c=5 where id=0;`||
|T3|`select * from t where d=5 for update;`（Q2：返回 id=0、5）|||
|T4|||`insert into t values(1,1,5);` `update t set c=5 where id=1;`|
|T5|`select * from t where d=5 for update;`（Q3：返回 id=0、1、5）|||
|T6|`commit;`|||

Q2 多出的 id=0 是已有行被改了，不算幻读；Q3 多出的 id=1 是新插入的，才是幻读。

**问题一：语义被破坏。** A 在 T1 声明“我要锁住所有 d=5 的行，别人不能读写”。可是 B 在 T2 改了一行 d=5 的记录（id=0），C 在 T4 也改了一行 d=5 的记录（新插入的 id=1），都违背了 A 的加锁声明。

**问题二：数据和日志不一致。** 再让 A 在 T1 多执行一句 `update t set d=100 where d=5`。binlog 按提交顺序记录：B 的两句（T2 提交）、C 的两句（T4 提交）、最后是 A 的 update（T6 提交）。用这份 binlog 在备库重放，或者克隆一个库：

|对比|id=0|id=1|id=5|
|---|---|---|---|
|**主库上的最终数据**|(0,5,5)|(1,5,5)|(5,5,100)|
|**按 binlog 重放的结果**|(0,5,100)|(1,5,100)|(5,5,100)|

A 执行 update 时只有 id=5 满足 d=5；重放时 B、C 的修改已经在前面执行过，三行都满足，于是都被改成 100。锁要保证的一致性，既包括库里数据的状态，也包括数据和日志在逻辑上的一致。

### 4.2 只加行锁为什么不够

**把扫描到的行全部加上写锁，能挡住 B 对 id=0 的修改，却挡不住 C 插入 id=1：加锁时这一行还不存在，无从锁起。**

假设 A 把扫描到的 6 行都加上写锁：B 的第一句 update 被堵到 A 提交之后才执行，binlog 顺序变成 C、A、B，id=0 这一行主备一致了。但 C 的 insert 照样成功，binlog 里 C 在 A 前面，重放后得到 (1,5,100)，主库上却是 (1,5,5)，仍然不一致。

insert 改动的是记录之间的“间隙”。要挡住它，就得把间隙也锁上。

### 4.3 间隙锁与 next-key lock

**间隙锁（gap lock）锁住两条索引记录之间的空隙，唯一作用是挡住往这个间隙插入；它和右边那条记录的行锁合起来是 next-key lock，区间前开后闭。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 572" width="900" height="572" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>索引 c 上的间隙锁与 next-key lock</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-dim" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#9ca3af"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="571" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="20" y="34" font-size="15" fill="#1f2937" text-anchor="start" font-weight="bold">索引 c 上的记录、间隙与 next-key lock</text>
<text x="20" y="56" font-size="12" fill="#6b7280" text-anchor="start" font-weight="normal">表 t：id 主键，c 普通索引，d 无索引；6 行 (0,0,0)、(5,5,5) … (25,25,25)；可重复读</text>
<text x="20" y="104" font-size="12.5" fill="#374151" text-anchor="start" font-weight="bold">记录与间隙</text>
<text x="190" y="107" font-size="13" fill="#6b7280" text-anchor="start" font-weight="normal">-∞</text>
<rect x="218" y="88" width="15" height="28" rx="3" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="3 2"/>
<text x="225.5" y="134" font-size="11" fill="#6b7280" text-anchor="middle" font-weight="normal">(-∞,0)</text>
<rect x="277" y="88" width="46" height="28" rx="3" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="3 2"/>
<text x="300.0" y="134" font-size="11" fill="#6b7280" text-anchor="middle" font-weight="normal">(0,5)</text>
<rect x="367" y="88" width="46" height="28" rx="3" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="3 2"/>
<text x="390.0" y="134" font-size="11" fill="#6b7280" text-anchor="middle" font-weight="normal">(5,10)</text>
<rect x="457" y="88" width="46" height="28" rx="3" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="3 2"/>
<text x="480.0" y="134" font-size="11" fill="#6b7280" text-anchor="middle" font-weight="normal">(10,15)</text>
<rect x="547" y="88" width="46" height="28" rx="3" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="3 2"/>
<text x="570.0" y="134" font-size="11" fill="#6b7280" text-anchor="middle" font-weight="normal">(15,20)</text>
<rect x="637" y="88" width="46" height="28" rx="3" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="3 2"/>
<text x="660.0" y="134" font-size="11" fill="#6b7280" text-anchor="middle" font-weight="normal">(20,25)</text>
<rect x="727" y="88" width="34" height="28" rx="3" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="3 2"/>
<text x="744.0" y="134" font-size="11" fill="#6b7280" text-anchor="middle" font-weight="normal">(25,sup)</text>
<rect x="235" y="86" width="40" height="32" rx="4" fill="#ffffff" stroke="#374151" stroke-width="1.2"/>
<text x="255" y="107" font-size="13" fill="#111827" text-anchor="middle" font-weight="bold">0</text>
<rect x="325" y="86" width="40" height="32" rx="4" fill="#ffffff" stroke="#374151" stroke-width="1.2"/>
<text x="345" y="107" font-size="13" fill="#111827" text-anchor="middle" font-weight="bold">5</text>
<rect x="415" y="86" width="40" height="32" rx="4" fill="#ffffff" stroke="#374151" stroke-width="1.2"/>
<text x="435" y="107" font-size="13" fill="#111827" text-anchor="middle" font-weight="bold">10</text>
<rect x="505" y="86" width="40" height="32" rx="4" fill="#ffffff" stroke="#374151" stroke-width="1.2"/>
<text x="525" y="107" font-size="13" fill="#111827" text-anchor="middle" font-weight="bold">15</text>
<rect x="595" y="86" width="40" height="32" rx="4" fill="#ffffff" stroke="#374151" stroke-width="1.2"/>
<text x="615" y="107" font-size="13" fill="#111827" text-anchor="middle" font-weight="bold">20</text>
<rect x="685" y="86" width="40" height="32" rx="4" fill="#ffffff" stroke="#374151" stroke-width="1.2"/>
<text x="705" y="107" font-size="13" fill="#111827" text-anchor="middle" font-weight="bold">25</text>
<rect x="763" y="86" width="84" height="32" rx="4" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 2"/>
<text x="805" y="107" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="normal">supremum</text>
<text x="20" y="168" font-size="12.5" fill="#374151" text-anchor="start" font-weight="bold">next-key lock</text>
<text x="20" y="186" font-size="11.5" fill="#6b7280" text-anchor="start" font-weight="normal">（前开后闭）</text>
<rect x="197" y="160" width="77" height="26" rx="3" fill="#dbeafe" stroke="#93c5fd" stroke-width="1.2"/>
<text x="235.5" y="178" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">(-∞,0]</text>
<rect x="276" y="160" width="88" height="26" rx="3" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="320.0" y="178" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">(0,5]</text>
<rect x="366" y="160" width="88" height="26" rx="3" fill="#dbeafe" stroke="#93c5fd" stroke-width="1.2"/>
<text x="410.0" y="178" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">(5,10]</text>
<rect x="456" y="160" width="88" height="26" rx="3" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="500.0" y="178" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">(10,15]</text>
<rect x="546" y="160" width="88" height="26" rx="3" fill="#dbeafe" stroke="#93c5fd" stroke-width="1.2"/>
<text x="590.0" y="178" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">(15,20]</text>
<rect x="636" y="160" width="88" height="26" rx="3" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="680.0" y="178" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">(20,25]</text>
<rect x="726" y="160" width="120" height="26" rx="3" fill="#dbeafe" stroke="#93c5fd" stroke-width="1.2"/>
<text x="786.0" y="178" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="normal">(25,+sup]</text>
<text x="450" y="208" font-size="11.5" fill="#6b7280" text-anchor="middle" font-weight="normal">全表 for update 就是这 7 个 next-key lock；supremum 是每个索引末尾一个不存在的最大值</text>
<line x1="20" y1="224" x2="880" y2="224" stroke="#f3f4f6" stroke-width="1"/>
<text x="20" y="244" font-size="12.5" fill="#374151" text-anchor="start" font-weight="bold">案例二：索引 c 上等值查询（覆盖索引）</text>
<text x="20" y="262" font-size="11" fill="#6b7280" text-anchor="start" font-weight="normal">select id from t where c=5 lock in share mode</text>
<line x1="255" y1="268" x2="255" y2="302" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<line x1="345" y1="268" x2="345" y2="302" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<line x1="435" y1="268" x2="435" y2="302" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<line x1="525" y1="268" x2="525" y2="302" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<text x="868" y="286" font-size="11.5" fill="#dc2626" text-anchor="end" font-weight="normal">✘ insert (7,7,7)：c=7 落在 (5,10)</text>
<text x="868" y="304" font-size="11.5" fill="#059669" text-anchor="end" font-weight="normal">✔ update … where id=5：主键没加锁</text>
<rect x="276" y="272" width="88" height="26" rx="3" fill="#bfdbfe" stroke="#2563eb" stroke-width="1.5"/>
<text x="320.0" y="290" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">(0,5]</text>
<rect x="366" y="272" width="48" height="26" rx="3" fill="#fef3c7" stroke="#d97706" stroke-width="1.5" stroke-dasharray="4 2"/>
<text x="390.0" y="290" font-size="11.5" fill="#92400e" text-anchor="middle" font-weight="bold">(5,10)</text>
<text x="390" y="316" font-size="11" fill="#92400e" text-anchor="middle" font-weight="normal">向右访问到 10，等值不满足 → 退化为间隙锁</text>
<line x1="20" y1="328" x2="880" y2="328" stroke="#f3f4f6" stroke-width="1"/>
<text x="20" y="348" font-size="12.5" fill="#374151" text-anchor="start" font-weight="bold">案例四：索引 c 上范围查询</text>
<text x="20" y="366" font-size="11" fill="#6b7280" text-anchor="start" font-weight="normal">select * from t where c&gt;=10 and c&lt;11 for update</text>
<line x1="255" y1="372" x2="255" y2="406" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<line x1="345" y1="372" x2="345" y2="406" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<line x1="435" y1="372" x2="435" y2="406" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<line x1="525" y1="372" x2="525" y2="406" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<text x="868" y="390" font-size="11.5" fill="#dc2626" text-anchor="end" font-weight="normal">✘ insert (8,8,8)：c=8 落在 (5,10]</text>
<text x="868" y="408" font-size="11.5" fill="#dc2626" text-anchor="end" font-weight="normal">✘ update … where c=15：记录 15 被锁</text>
<rect x="366" y="376" width="88" height="26" rx="3" fill="#bfdbfe" stroke="#2563eb" stroke-width="1.5"/>
<text x="410.0" y="394" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">(5,10]</text>
<rect x="456" y="376" width="88" height="26" rx="3" fill="#bfdbfe" stroke="#2563eb" stroke-width="1.5"/>
<text x="500.0" y="394" font-size="11.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">(10,15]</text>
<text x="455" y="420" font-size="11" fill="#1e3a8a" text-anchor="middle" font-weight="normal">范围查询扫到 15 才停，不退化；主键上另锁 id=10</text>
<line x1="20" y1="432" x2="880" y2="432" stroke="#f3f4f6" stroke-width="1"/>
<text x="20" y="452" font-size="12.5" fill="#374151" text-anchor="start" font-weight="bold">案例一：主键 id 上等值查询，值不存在</text>
<text x="20" y="470" font-size="11" fill="#6b7280" text-anchor="start" font-weight="normal">update t set d=d+1 where id=7</text>
<line x1="255" y1="476" x2="255" y2="510" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<line x1="345" y1="476" x2="345" y2="510" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<line x1="435" y1="476" x2="435" y2="510" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<line x1="525" y1="476" x2="525" y2="510" stroke="#e5e7eb" stroke-width="1" stroke-dasharray="3 3"/>
<text x="868" y="494" font-size="11.5" fill="#dc2626" text-anchor="end" font-weight="normal">✘ insert id=8：落在 (5,10)</text>
<text x="868" y="512" font-size="11.5" fill="#059669" text-anchor="end" font-weight="normal">✔ update … where id=10：记录 10 没锁</text>
<rect x="366" y="480" width="48" height="26" rx="3" fill="#fef3c7" stroke="#d97706" stroke-width="1.5" stroke-dasharray="4 2"/>
<text x="390.0" y="498" font-size="11.5" fill="#92400e" text-anchor="middle" font-weight="bold">(5,10)</text>
<text x="390" y="524" font-size="11" fill="#92400e" text-anchor="middle" font-weight="normal">找到 10 不满足 → 只剩间隙锁（这一行画的是主键索引）</text>
<rect x="20" y="546" width="14" height="12" rx="2" fill="#bfdbfe" stroke="#2563eb" stroke-width="1.2"/>
<text x="40" y="557" font-size="11" fill="#374151" text-anchor="start" font-weight="normal">next-key lock：间隙 + 右端记录</text>
<rect x="240" y="546" width="14" height="12" rx="2" fill="#fef3c7" stroke="#d97706" stroke-width="1.2" stroke-dasharray="4 2"/>
<text x="260" y="557" font-size="11" fill="#374151" text-anchor="start" font-weight="normal">间隙锁：只挡往间隙里插入，间隙锁之间互不冲突</text>
</svg>


t 的 6 行把一个索引分成 7 个间隙。`select * from t where d=5 for update` 在主键上全表扫描，6 行加行锁、7 个间隙加间隙锁，任何插入都进不来，4.1 的两个问题都没了。

**冲突关系和行锁不同：**

|锁|和谁冲突|和谁不冲突|例子|
|---|---|---|---|
|**行锁（记录锁，record lock）**|别的事务在同一条记录上的行锁：读写、写写冲突|读读（S 和 S）|A 锁着 id=5，B 的 `update t set d=d+1 where id=5` 要等|
|**间隙锁**|只和“往这个间隙插入”冲突|任何间隙锁，包括别人在同一间隙上的 S 间隙锁和 X 间隙锁|t 里没有 c=7：A 执行 `select * from t where c=7 lock in share mode`，B 执行 `select * from t where c=7 for update`，两人都在索引 c 的 (5,10) 上加了间隙锁，互不阻塞|
|**插入意向锁（insert intention lock）**|间隙锁，以及 next-key lock 的间隙部分|别的插入意向锁：往同一间隙的不同位置插入，互不等待|A 持有索引 c 的 (5,10) 时，`insert into t values(7,7,7)` 要等；没人持有时，两个事务分别插入 c=6、c=8 互不影响|

**next-key lock** 是间隙锁加上它右边那条记录的行锁。`select * from t for update` 锁全表，加的就是 7 个 next-key lock：(-∞,0]、(0,5]、(5,10]、(10,15]、(15,20]、(20,25]、(25,+supremum]。supremum 是 InnoDB 给每个索引末尾加的一个不存在的最大值，让最后一段也是前开后闭。下文统一把间隙锁写成开区间，next-key lock 写成前开后闭区间。

- **空表也有间隙**：只有一个 (-∞, supremum]，在空表上执行 `select * from t where id>1 for update`，任何插入都会被挡住。
- **主键上同样有间隙锁**，不只二级索引有。
- **间隙由它右边的记录定义**：间隙锁挂在右边那条记录上，右边的记录被删掉，间隙就随之变大，见 5.6。
- 可重复读下，快照读靠 MVCC 看不到新插入的行，当前读靠 next-key lock 挡住插入；同一个事务里先快照读、再当前读，仍可能看到新行，例子见[《MySQL事务》](4%20MySQL事务)。

### 4.4 间隙锁带来的死锁

**间隙锁之间互不冲突，两个事务可以同时锁住同一个间隙，再各自往里插入时就互相等待；“先锁住这一行、不存在就插入”这类写法在并发下最容易撞上。**

业务逻辑：锁住 id=N 这一行，不存在就插入，存在就更新。并发执行 N=9：

|时刻|session A|session B|
|---|---|---|
|T1|`begin;` `select * from t where id=9 for update;`（id=9 不存在，加间隙锁 (5,10)）||
|T2||`begin;` `select * from t where id=9 for update;`（同样加 (5,10)，不冲突）|
|T3||`insert into t values(9,9,9);`（被 A 的间隙锁挡住）|
|T4|`insert into t values(9,9,9);`（被 B 的间隙锁挡住，成环）||

InnoDB 检测到死锁，A 的 insert 报死锁错误、事务被回滚，B 随后插入成功。用 `lock in share mode` 先查、查不到再插入来做应用层的唯一性检查，也是同一个结构：并发时只有一个事务能插入成功，其余的报死锁错误。

间隙锁让同样的语句锁住更大的范围，这正是它影响并发度的地方。

### 4.5 读提交加 row 格式 binlog

**间隙锁只在可重复读下生效；改用读提交（RC）就没有间隙锁，锁的范围更小，但 binlog 要设成 row 格式，否则数据和日志会不一致。**

RC 下，查询和索引扫描都不加间隙锁，只有外键约束检查和唯一性检查还会用到它。这时如果 binlog 是 statement 格式：

|时刻|session A（RC）|session B（RC）|
|---|---|---|
|T1|`begin;` `delete from t where c<=15;`（没有间隙锁，只锁 c=0、5、10、15 这几行）||
|T2||`insert into t values(12,12,12);` 自动提交（插入位置上没有锁，直接成功）|
|T3|`commit;`||

主库上 (12,12,12) 还在。statement 格式的 binlog 按提交顺序记成“先插入 12，再删除 c<=15”，备库重放后 12 也被删掉了。堵住任何一个缺口都行：用 RR，有间隙锁，B 插不进来；或者 binlog 用 row 格式，记录实际删了哪几行，而不是一条 SQL。也正因为这样，InnoDB 在 RC 下不允许按 statement 格式写 binlog，写语句会直接报错。

- **怎么选**：业务不需要可重复读的保证时，RC 加 row 格式 binlog 是合理的组合，锁范围更小、持锁时间更短，不少公司默认就这样配。读多写少时两种级别的锁等待差别不大，写冲突多时 RR 的间隙锁会带来明显更多的锁等待。但选 RC 要能说清理由，比如为什么 mysqldump 备份线程要用可重复读，两种隔离级别并存有什么影响。
- **不要用 `innodb_locks_unsafe_for_binlog=1` 去掉间隙锁**：这个参数已经废弃，真要去掉间隙锁就用 RC 加 row 格式 binlog。

## 5 加锁规则与案例

**可重复读下一条语句锁了什么，可以用“两个原则、两个优化、一个 bug”推出来；推的时候要说清锁在哪个索引上，并按实际执行时的扫描顺序一项项走。**

### 5.1 两个原则、两个优化、一个 bug

**加锁的基本单位是 next-key lock，只锁查找过程中访问到的对象；等值查询在两种情况下退化，唯一索引上的范围查询会多锁一段。**

|规则|内容|在表 t 上的例子|
|---|---|---|
|**原则 1**|加锁的基本单位是 next-key lock（前开后闭区间）|在索引 c 上锁 c=10 这一项，默认加的是 (5,10]|
|**原则 2**|查找过程中访问到的对象才加锁|只查 id、走覆盖索引的查询不访问主键，主键上就不加锁|
|**优化 1**|索引上的等值查询，给唯一索引加锁时，next-key lock 退化为行锁|`where id=10` 命中，只锁 id=10 这一行|
|**优化 2**|索引上的等值查询，向右遍历到最后一个值不满足等值条件时，这个 next-key lock 退化为间隙锁|`where c=5` 向右访问到 c=10，(5,10] 退化为 (5,10)|
|**一个 bug**|唯一索引上的范围查询，会一直访问到第一个不满足条件的值为止，并给它加 next-key lock|`where id>10 and id<=15` 读到 15 本可以停，却继续锁了 (15,20]|

**适用范围**：这套规则是《MySQL 实战 45 讲》作者读代码后总结的，作者声明它只保证适用于 5.x 系列到 5.7.24、8.0 系列到 8.0.13，并且是在可重复读隔离级别下。读提交下的差别见 5.7。所有锁都按两阶段锁协议，到事务提交或回滚才释放。“一个 bug”在新版本上不一定复现，以所用版本实测为准，8.0 可以用 `performance_schema.data_locks` 直接看，见 8.2、8.3。

用规则推演时还要注意四点：

- **锁总是加在某个索引上**，分析时要说清是哪个索引。`for update` 认为接下来要更新，走二级索引时会顺带给主键上满足条件的行加行锁；`lock in share mode` 走覆盖索引时只锁二级索引。`delete` 的加锁逻辑和 `select … for update` 一样。
- **定位第一个值按等值，往后找按范围。** `id>=10` 先按 `id=10` 做等值判断，可能用上优化 1；之后向右扫描时按范围判断。`order by … desc` 要先定位最大的那个值，同样按等值处理。
- **命中行才加行锁**，没命中就是 next-key lock，等值查询再套用优化 2。
- **最终以执行计划为准**：优化器给 `select … for update` 选了全表扫描，主键上的 next-key lock 就会全部加上。

下面 8 个案例，session A 都先执行 `begin`，再执行表里的语句且不提交；“另一个会话”的语句都在 A 提交之前执行。

|案例|session A 的语句|锁|被挡住|能执行|
|---|---|---|---|---|
|**一**|`update t set d=d+1 where id=7`|主键 (5,10)|`insert into t values(8,8,8)`|`update t set d=d+1 where id=10`|
|**二**|`select id from t where c=5 lock in share mode`|索引 c (0,5]、(5,10)；主键不锁|`insert into t values(7,7,7)`|`update t set d=d+1 where id=5`|
|**三**|`select * from t where id>=10 and id<11 for update`|主键 id=10 行锁、(10,15]|插入 id=13；`update … where id=15`|插入 id=8|
|**四**|`select * from t where c>=10 and c<11 for update`|索引 c (5,10]、(10,15]；主键 id=10|`insert into t values(8,8,8)`；`update … where c=15`|—|
|**五**|`select * from t where id>10 and id<=15 for update`|主键 (10,15]、(15,20]|`update … where id=20`；插入 id=16|—|
|**六**|（多一行 (30,10,30)）`delete from t where c=10`|索引 c 上 (c=5,id=5) 到 (c=15,id=15) 之间，两端不锁|`insert into t values(12,12,12)`|`update t set d=d+1 where c=15`|
|**七**|（多一行 (30,10,30)）`delete from t where c=10 limit 2`|索引 c 上 (c=5,id=5) 到 (c=10,id=30]|—|`insert into t values(12,12,12)`|
|**八**|`select id from t where c=10 lock in share mode`|索引 c (5,10]、(10,15)|session B 的 `update … where c=10` 等 A，A 再插入 (8,8,8) 等 B，死锁|—|

### 5.2 等值查询：案例一、案例二

**等值查询的值不存在时，只剩一个间隙锁；在普通索引上，即使命中，也要向右多访问一项，并锁住它前面的间隙。**

**案例一：主键上等值查询，值不存在。** session A：`update t set d=d+1 where id=7;`

|推演|锁|
|---|---|
|id=7 不存在，落在 5 和 10 之间，按原则 1 加 (5,10]|主键 (5,10]|
|等值查询，向右找到的 id=10 不满足 id=7，按优化 2 退化为间隙锁|主键 (5,10)|

|另一个会话|结果|原因|
|---|---|---|
|`insert into t values(8,8,8)`|阻塞|id=8 落在 (5,10)|
|`update t set d=d+1 where id=10`|成功|id=10 这一行没锁|

行存在时，唯一索引上的等值查询只加行锁；行不存在，就是一个间隙锁。

**案例二：普通索引上等值查询，走覆盖索引。** session A：`select id from t where c=5 lock in share mode;`

|推演|锁|
|---|---|
|c=5 命中，按原则 1 加 (0,5]|索引 c (0,5]|
|c 不是唯一索引，要继续向右，访问到 c=10 才知道没有更多 c=5；按原则 1 加 (5,10]，再按优化 2 退化|索引 c (5,10)|
|只查 id，走覆盖索引，不访问主键，按原则 2 主键上不加锁|—|

|另一个会话|结果|原因|
|---|---|---|
|`update t set d=d+1 where id=5`|成功|主键上没锁|
|`insert into t values(7,7,7)`|阻塞|c=7 落在索引 c 的 (5,10)|

想用 `lock in share mode` 防止这一行被更新，要绕开覆盖索引，比如查一个索引里没有的列：`select d from t where c=5 lock in share mode`；或者改用 `for update`，它会顺带锁住主键上的 id=5。

### 5.3 范围查询：案例三、四、五

**范围查询找到第一个值之后不再按等值处理，要一直扫到第一个不满足条件的值才停，并给它加 next-key lock；同一个值写成范围条件，会比写成等值条件多锁一段。**

**案例三：主键上的范围查询。** `where id=10 for update` 和 `where id>=10 and id<11 for update` 逻辑上等价，加的锁却不同。session A：`select * from t where id>=10 and id<11 for update;`

|推演|锁|
|---|---|
|先按 id=10 等值定位，命中；本应加 (5,10]，主键唯一，按优化 1 退化为行锁|主键 id=10 行锁|
|再按范围向右扫，扫到 id=15 才能确认可以停，加 next-key lock|主键 (10,15]|

|另一个会话|结果|原因|
|---|---|---|
|`insert into t values(8,8,8)`|成功|(5,10) 没锁|
|`insert into t values(13,13,13)`|阻塞|id=13 落在 (10,15]|
|`update t set d=d+1 where id=15`|阻塞|id=15 在 (10,15] 里|

**案例四：普通索引上的范围查询。** session A：`select * from t where c>=10 and c<11 for update;`

|推演|锁|
|---|---|
|按 c=10 定位，命中，加 (5,10]；c 不唯一，用不上优化 1，不退化|索引 c (5,10]|
|向右扫到 c=15 才知道可以停；这是范围查询，用不上优化 2|索引 c (10,15]|
|`select *` 要回表，`for update` 给主键上满足条件的行加行锁|主键 id=10 行锁|

|另一个会话|结果|原因|
|---|---|---|
|`insert into t values(8,8,8)`|阻塞|c=8 落在索引 c 的 (5,10]|
|`update t set d=d+1 where c=15`|阻塞|索引 c 上的记录 c=15 在 (10,15] 里|

扫到 c=15 才停是合理的：InnoDB 要读到它，才知道后面没有满足条件的值了。

**案例五：唯一索引上范围查询的 bug。** session A：`select * from t where id>10 and id<=15 for update;`

|推演|锁|
|---|---|
|找第一个 id>10 的值，访问到 id=15，加 (10,15]|主键 (10,15]|
|id 唯一、条件是 id<=15，读到 15 就可以停；但实现上会继续扫到第一个不满足条件的 id=20，范围扫描不退化|主键 (15,20]|

|另一个会话|结果|原因|
|---|---|---|
|`update t set d=d+1 where id=20`|阻塞|id=20 在 (15,20] 里|
|`insert into t values(16,16,16)`|阻塞|id=16 落在 (15,20]|

id 唯一，读到 15 就已经能确定后面没有满足条件的行，锁住 id=20 并没有必要，所以规则把它叫作“一个 bug”。新版本上不一定复现，以实测为准。

### 5.4 相同的值与 limit：案例六、七

**二级索引的索引项里带着主键值，c 相同的两行之间也有间隙；删除时加 limit，遍历凑够条数就停，锁的范围随之缩小。**

先插入一行和 id=10 的 c 值相同的记录：`insert into t values(30,10,30);`。索引 c 上的项按 (c, id) 排序：

```
(c=0,id=0)  (c=5,id=5)  (c=10,id=10)  (c=10,id=30)  (c=15,id=15)  (c=20,id=20)  (c=25,id=25)
```

**案例六：普通索引上有相同的值。** session A：`delete from t where c=10;`

|推演|锁|
|---|---|
|访问 (c=10,id=10)，按原则 1 加 next-key lock|((c=5,id=5),(c=10,id=10)]|
|c 不唯一，继续访问 (c=10,id=30)|((c=10,id=10),(c=10,id=30)]|
|访问到 (c=15,id=15) 才结束；等值查询、这个值不满足，按优化 2 退化|((c=10,id=30),(c=15,id=15)) 间隙锁|
|delete 和 `for update` 一样，给主键上要删的行加行锁|主键 id=10、id=30 行锁|

合起来，索引 c 上从 (c=5,id=5) 到 (c=15,id=15) 之间全部锁住，两个端点都不锁。

|另一个会话|结果|原因|
|---|---|---|
|`insert into t values(12,12,12)`|阻塞|(c=12,id=12) 落在 (c=10,id=30) 和 (c=15,id=15) 之间|
|`update t set d=d+1 where c=15`|成功|记录 (c=15,id=15) 没锁，它前面的间隙锁只挡插入|
|`insert into t values(50,5,50)`|阻塞|(c=5,id=50) 排在 (c=5,id=5) 之后，落进被锁的间隙|
|`insert into t values(1,5,50)`|成功|(c=5,id=1) 排在 (c=5,id=5) 之前，不在锁的范围里|

后两行说明：二级索引上的间隙由 (c, id) 一起界定，c 等于边界值的行能不能插入，要看主键排在边界的哪一侧。

**案例七：limit 缩小加锁范围。** session A：`delete from t where c=10 limit 2;`

数据和案例六相同，c=10 的恰好两行，删除效果也一样。区别在于遍历到 (c=10,id=30) 时已经凑够 2 条，循环直接结束，不再访问 (c=15,id=15)。锁的范围变成从 (c=5,id=5) 到 (c=10,id=30]，后面的间隙不锁，所以 `insert into t values(12,12,12)` 能成功。

删除数据时尽量加 limit：既控制了删除的条数，也缩小了加锁范围。

### 5.5 next-key lock 分两步加：案例八

**next-key lock 在分析时是一个整体，执行时却分成“先加间隙锁、再加行锁”两步；前一步成功、后一步被堵，就可能和别人形成死锁。**

回到最初的 6 行（删掉 id=30）：

|时刻|session A|session B|
|---|---|---|
|T1|`begin;` `select id from t where c=10 lock in share mode;`（索引 c 上加 (5,10] 和 (10,15)）||
|T2||`update t set d=d+1 where c=10;`（要加 (5,10]：间隙锁 (5,10) 加上了，c=10 的行锁被 A 的读锁挡住，进入等待）|
|T3|`insert into t values(8,8,8);`（要往 (5,10) 插入，被 B 已经拿到的间隙锁挡住）||
|T4||InnoDB 检测到死锁，回滚 B|

B 后面本该加的 (10,15) 也没加上，因为它在前一步就被堵住了。分析加锁范围时可以按 next-key lock 推，但要记住执行时是间隙锁和行锁两段。

### 5.6 用动态的眼光看加锁

**锁是在执行过程中沿着索引一个个加上去的，不是一次性加好；间隙由它右边的记录定义，别的事务删掉或改了记录，已经加上的间隙锁覆盖的范围也会跟着变。**

|现象|语句|发生了什么|
|---|---|---|
|**不等号里也有等值查询**|`select * from t where id>9 and id<12 order by id desc for update`|倒序要先找“第一个 id<12 的值”，引擎内部按 id=12 做等值的树搜索，没找到，落在间隙 (10,15)，按优化 2 只加间隙锁 (10,15)；再向左扫，这已经不是等值查询，扫到 id=5 才停，加 (5,10]、(0,5]。最终主键上锁 (0,5]、(5,10]、(10,15)，id=15 不锁|
|**in 里的值一个个加锁**|`select id from t where c in(5,20,10) lock in share mode`|三个值各做一次树搜索，按 c=5、10、20 的顺序依次加锁：(0,5] 和 (5,10)，(5,10] 和 (10,15)，(15,20] 和 (20,25)|
|**加锁顺序相反会死锁**|同时执行 `select id from t where c in(5,20,10) order by c desc for update`|它按 c=20、10、5 的顺序加记录锁。间隙锁之间不冲突，但两条语句在同样三条记录上的加锁顺序相反，并发时可能死锁。对同一组资源，尽量按相同的顺序访问|
|**删除让间隙变大**|A 持有案例五的锁 (10,15]、(15,20]；B 执行 `delete from t where id=10` 成功，再执行 `insert into t values(10,10,10)` 被堵|A 没锁 id=10 这条记录，所以能删；删掉之后，(5,10) 和 (10,15) 合并成 (5,15)，挂在 id=15 上的间隙锁随之覆盖 (5,15)。A 什么都没做，锁住的范围却变大了|
|**改索引值等于先删后插**|A：`select c from t where c>5 lock in share mode`（索引 c 上从 (5,10] 一直锁到 (25,supremum]）；B：`update t set c=1 where c=5` 成功，再执行 `update t set c=5 where c=1` 被堵|B 的第一句拆成插入 (c=1,id=5) 和删除 (c=5,id=5)，都不在 A 的锁范围里；删掉 c=5 之后，A 的间隙 (5,10) 变成了 (1,10)。第二句要往 (1,10) 里插入 (c=5,id=5)，于是被挡住|

所以分析加锁，先用 explain 确定语句走哪个索引、按什么方向扫描，再沿着扫描顺序一项项套规则，而不是只看 where 条件。

### 5.7 读提交下的加锁

**读提交下没有间隙锁，加锁只剩行锁；不满足条件的行在语句执行完就放锁，锁的范围更小、持有时间更短。**

|对比|可重复读|读提交|
|---|---|---|
|**间隙锁、next-key lock**|有，规则见 5.1|没有（外键检查、唯一性检查除外）|
|**扫描到、但不满足条件的行**|锁一直留到事务结束|语句执行完就释放；满足条件的行仍到事务结束才放|
|**update 碰到被别人锁住的行**|进入锁等待|先读这一行的最新版本判断是否满足条件，不满足就跳过，满足才进入锁等待（semi-consistent read，只对 update 有效，对 delete 无效）|
|**`select * from t where d=5 for update`（d 无索引）**|全表扫描，6 行加行锁、7 个间隙加间隙锁，相当于锁全表，到 commit 才放|扫描时逐行加锁，语句结束后只留 id=5 一行的锁到 commit|

## 6 insert 与自增的锁

**普通 insert 只给插入的行加记录锁、拿到自增值就放自增锁，很轻；锁多起来是在三种情况：insert…select 要锁源表，唯一键冲突要在冲突记录上加 next-key lock，并发插入同一个唯一值可能死锁。**

这一章要用到唯一键和自增列，换一张表 t_u。自增列插入 0 会被当成“自动生成”，所以数据比 t 少了 (0,0,0)：

```sql
CREATE TABLE t_u (
  id int AUTO_INCREMENT PRIMARY KEY,
  c  int,
  d  int,
  UNIQUE KEY c (c)
) ENGINE=InnoDB;

INSERT INTO t_u VALUES (5,5,5),(10,10,10),(15,15,15),(20,20,20),(25,25,25);  -- 之后 AUTO_INCREMENT=26
CREATE TABLE t2 LIKE t_u;
```

### 6.1 一条普通 insert 加哪些锁

**insert 先对要插入的位置申请插入意向锁，插入后只在新行上持有一把不带间隙的记录锁；insert 被挡住，几乎都是因为别人在这个间隙上持有间隙锁或 next-key lock。**

|阶段|加的锁|和谁冲突|
|---|---|---|
|**插入前**|插入意向锁，一种特殊的间隙锁|别人在这个间隙上的间隙锁、next-key lock。往同一间隙不同位置插入的事务互不等待：t 的索引 c 上，一个事务插入 c=6、另一个插入 c=8，都在 (5,10) 里，不会互相挡|
|**插入后**|新行上的排他记录锁，不含间隙|别人对这一行的锁；不挡别人往它前面的间隙插入|
|**有唯一键时**|插入前检查唯一性；冲突时在冲突的索引记录上加共享 next-key lock|别人往这段区间插入，见 6.3|
|**有外键时**|检查约束时，给父表被检查的记录加共享记录锁，检查失败也照样加|父表这一行上的排他锁：父表正在删这一行，子表的插入要等|

### 6.2 insert…select：源表上的读锁

**可重复读下，insert…select 给源表扫描到的记录和间隙加共享 next-key lock，为的是 statement 格式 binlog 重放时结果一致；读提交下源表走一致性读，不加锁。**

例：`insert into t2(c,d) select c,d from t_u;`

**为什么要锁源表？** session B 执行这条语句的同时，session A 往 t_u 插入一行 (-1,-1,-1)：

- **有锁**：B 在 t_u 的主键上持有 (-∞,5] 等 next-key lock，A 的插入要等 B 执行完。
- **不锁**：可能 B 先开始执行，A 先提交。binlog 里就成了“先插入 -1，再 insert…select”，备库重放时把 id=-1 这一行也拷进了 t2，而主库的 t2 里没有，主备不一致。

**只锁访问到的范围，不一定锁全表。** `insert into t2(c,d) (select c+1, d from t_u force index(c) order by c desc limit 1);` 按索引 c 倒序只扫一行，锁的是索引 c 上 (20,25] 和 (25,supremum] 两个 next-key lock，加上主键上 id=25 这一行。

**插回同一张表会锁住整张表。** 把上面的语句改成插回 t_u 自己，MySQL 要先把 select 的结果放进临时表再写回，否则一边遍历一边写，可能读到刚插入的行，违背语义。而 limit 1 并没有在子查询里先执行，结果是对 t_u 全表扫描，给索引 c 上所有间隙加共享 next-key lock，执行期间别的事务都不能往 t_u 插入。改写成先放进用户临时表：

```sql
create temporary table temp_t(c int, d int) engine=memory;
insert into temp_t (select c+1, d from t_u force index(c) order by c desc limit 1);
insert into t_u(c, d) select c, d from temp_t;
drop table temp_t;
```

两张大表之间用 insert…select 拷数据时，源表上的读锁会挡住别人的写入：数据量大就分批、每批加 limit，或者用 pt-archiver 控制速度、放在低峰期；也可以用 `select … into outfile` 加 `load data` 代替，导出时不加锁。

### 6.3 唯一键冲突也加锁

**insert 碰到唯一键冲突，不只是报错返回，还会在冲突的那条索引记录上加共享 next-key lock，并持有到事务结束；几个会话并发插入同一个唯一值，就可能因此死锁。**

|时刻|session A|session B|
|---|---|---|
|T1|`begin;` `insert into t_u values(null,10,10);`（c=10 已存在，报 Duplicate entry，同时在索引 c 上加 (5,10] 的共享 next-key lock）||
|T2||`insert into t_u values(null,8,8);`（c=8 落在 (5,10)，进入锁等待）|

这把锁的作用可以理解为防止冲突的那一行被别的事务删掉。因唯一键冲突报错之后，要尽快提交或回滚事务，缩短持锁时间。上面说的是唯一索引冲突；主键冲突时加的是 next-key lock 还是只锁记录，手册的说法和实测不一致，以所用版本实测为准。

**并发插入同一个唯一值的死锁：**

|时刻|session A|session B|session C|
|---|---|---|---|
|T1|`begin;` `insert into t_u values(null,30,30);`（c=30 上加排他记录锁）|||
|T2||`begin;` `insert into t_u values(null,30,30);`（唯一键冲突，申请 c=30 上的共享 next-key lock，等 A）|和 B 相同，也在等 A|
|T3|`rollback;`|B、C 都拿到了共享锁，要继续插入，各自的插入意向锁被对方的共享锁挡住|InnoDB 检测到死锁，回滚其中一个|

A 还没提交，但它插入的行已经作为最新版本写进了索引，所以 B、C 能检测到冲突。缓解办法：去掉不必要的唯一校验，减少重复值的插入，降低并发插入的线程数。

**insert … on duplicate key update**：插入一行，碰到唯一键冲突就执行后面的 update。`insert into t_u values(11,10,10) on duplicate key update d=100` 在冲突的索引 c 上加的是 (5,10] 的排他 next-key lock，然后把 id=10 那一行的 d 改成 100。多个唯一键同时冲突时，按索引顺序判断（主键先），只改和第一个冲突索引对应的那一行。这时 affected rows 返回 2，实际只更新了一行：insert 和 update 在实现上都认为自己成功了，各计了 1。

### 6.4 自增锁与 innodb_autoinc_lock_mode

**自增锁不是事务锁，申请到自增值就放，最多持有到语句结束；`innodb_autoinc_lock_mode` 决定批量插入要不要把它持有到语句结束，取 2 时并发最好，但 binlog 必须是 row 格式。**

插入语句按“事先知不知道要插多少行”分三类：

|类型|指什么|例子|
|---|---|---|
|**simple inserts**|插入前就能确定行数，不含 insert … on duplicate key update|`insert into t_u values(null,30,30),(null,35,35)`|
|**bulk inserts**|插入前不知道行数|`insert … select`、`replace … select`、`load data`|
|**mixed-mode inserts**|一部分指定自增值、一部分不指定；insert … on duplicate key update 也算|`insert into t_u values(40,40,40),(null,45,45)`|

|取值|名称|simple inserts|bulk inserts|对 binlog 的要求|
|---|---|---|---|---|
|**0**|传统（traditional）|AUTO-INC 表锁，语句结束才释放|同左|statement 格式也能保证主备一致|
|**1**|连续（consecutive），5.7 的默认值|轻量的互斥量，申请完立即释放；但表上已有别人持有的 AUTO-INC 表锁时要等它|AUTO-INC 表锁到语句结束才释放，保证一条语句拿到的 id 连续|statement 格式也能保证主备一致|
|**2**|交错（interleaved），8.0 的默认值|互斥量，申请完立即释放|同左，不用表锁；几条批量插入拿到的 id 可能交错|必须用 row 格式，statement 格式下主备可能不一致|

**为什么默认值曾经不是 2？** t_u 有 5 行，session B 执行 `insert into t2(c,d) select c,d from t_u`，同时 session A 往 t2 插入一行。如果自增锁申请完就释放，B 可能拿到 1、2、4、5、6，A 拿到 3。statement 格式的 binlog 里两条语句只能一先一后，备库重放 B 的语句时生成的 id 是连续的，就和主库不一致了。解决办法有两种：让批量插入在主库上固定拿到连续的 id，也就是模式 1 的语句级表锁；或者在 binlog 里如实记下插入的每一行，备库不再依赖自增生成，也就是模式 2 加 row 格式。

有 insert…select 这类批量插入时，设 `innodb_autoinc_lock_mode=2`、`binlog_format=row`，既提升并发，又不会主备不一致。普通的多 values insert 能事先算出要多少个 id，一次申请完就释放，模式 1 下也不用等语句结束。

8.0 起默认值改为 2（交错模式），原因是 5.7 已经把默认的复制方式从语句格式改成了行格式；仍用语句格式复制、依赖连续自增值的应用，可以设回 1。

### 6.5 自增值为什么不连续

**InnoDB 只保证自增值递增，不保证连续：自增值在真正插入之前就分配好，插入失败或回滚都不退回；批量插入还会按倍数预分配，用不完的就浪费了。**

**自增值存在哪。** `show create table t_u` 显示的 `AUTO_INCREMENT=26`，表示下一次自动生成 26。5.7 及以前，InnoDB 只把它放在内存里，不持久化，重启后第一次打开表时取 max(id)+1：删掉 id=25 这一行后 AUTO_INCREMENT 仍是 26，但立刻重启，就变成了 21。

**怎么取值。** 插入时 id 写 0、null 或不写，就用当前的 AUTO_INCREMENT；写了具体值 X，就用 X。设当前自增值为 Y：X<Y 时自增值不变；X≥Y 时，从 `auto_increment_offset` 开始、以 `auto_increment_increment` 为步长累加，取第一个大于 X 的值作为新的自增值。两个参数默认都是 1，新的自增值就是 X+1。双 M 结构双写时，可以设 `auto_increment_increment=2`，让一个库只生成奇数、另一个只生成偶数，避免主键冲突。

|原因|在 t_u 上的例子|留下的空洞|
|---|---|---|
|**唯一键冲突**|`insert into t_u values(null,10,10)`：InnoDB 先取自增值 26，把表的自增值改成 27，真正插入时 c=10 冲突报错，自增值不改回去|26|
|**事务回滚**|`begin; insert into t_u values(null,30,30); rollback;`，再插入一行，拿到的是下一个值|回滚的那一行用过的 id|
|**批量插入按倍数预分配**|`insert into t2(c,d) select c,d from t_u`（5 行）：同一条语句第一次申请分配 1 个，第二次 2 个，第三次 4 个，拿到 1、2–3、4–7，只用掉 1–5；之后 `insert into t2 values(null,50,50)` 拿到的是 8|6、7|

**为什么不退回？** 并发事务 A 拿到 26、B 拿到 27，B 提交了，A 因唯一键冲突失败。如果允许 A 把自增值退回 26，后面的事务会先后拿到 26、27，拿到 27 时就主键冲突了。要避免，只有两个办法：每次申请 id 前先去主键索引上查一遍这个 id 有没有被用掉，或者把自增锁一直持有到事务提交。前者成本高，后者把并发打没了，所以 InnoDB 选择不退回。业务设计不能假设自增主键是连续的。

8.0 起自增值持久化：每次变化都把当前最大自增值写进 redo log，检查点时存进引擎私有的系统表，重启后不回退；rollback 之后马上重启，也不会复用分配给回滚事务的值。

## 7 锁定读与乐观锁

**“先读、在应用里算、再写回”的逻辑，读的时候不加锁就会丢失更新；冲突多时用 `for update` 在读的时候就加排他锁，冲突少时用版本号或条件更新做乐观锁，按影响行数判断成败。**

### 7.1 for update 与 lock in share mode

**`lock in share mode` 加 S 锁，挡写不挡读；`for update` 加 X 锁，挡住别人的任何加锁请求，但挡不住普通的快照读；两者都要放在事务里，事务结束才释放。**

快照读和当前读的区别见[《MySQL事务》](4%20MySQL事务)，这里只看两种锁定读的差别：

|写法|加的锁|别人还能做什么|在 t 上的例子|
|---|---|---|---|
|`select … lock in share mode`|S 锁|再加 S 锁可以，加 X 锁要等；普通 select 照常读|A 执行 `select * from t where id=5 lock in share mode`，B 的 `update t set d=d+1 where id=5` 要等|
|`select … for update`|X 锁|加任何锁都要等；普通 select 照常读|A 执行 `select * from t where id=5 for update`，B 的 `lock in share mode` 也要等，B 的普通 `select` 不等|

- **必须放在事务里**：`begin`、`start transaction` 或 `set autocommit=0` 之后执行，事务一提交锁就释放；autocommit 下单独执行，语句一结束锁就没了，等于没加。
- **走二级索引时锁的范围不同**：`for update` 走二级索引时还要锁主键上的行；`lock in share mode` 走覆盖索引时只锁二级索引，挡不住按主键的更新（案例二）。
- **别滥用**：锁定读延长了持锁时间，最容易造成锁争用；能写成一条 update 的，就不要先 `select … for update` 再 update。

8.0 起新增 `select … for share`，和 `lock in share mode` 等价，后者保留兼容；`for update`、`for share` 支持 `NOWAIT`（行被锁就立即返回）、`SKIP LOCKED`（从结果里去掉被锁的行）和 `OF tbl_name`（只对指定的表加锁）。

### 7.2 防丢失更新的四种写法

**丢失更新（定义见[《MySQL事务》](4%20MySQL事务)）出在应用层的“先读后写”；能写进一条 SQL 的就让数据库基于最新值计算，写不进去的，冲突多用悲观锁，冲突少用乐观锁。**

以给 t 里 id=5 的 d 加 1 为例。A、B 都先 `select d from t where id=5` 读到 5，在应用里算出 6，再先后执行 `update t set d=6 where id=5`，两次加 1 只加了一次。

|做法|写法|适合|
|---|---|---|
|**直接在 SQL 里算**|`update t set d=d+1 where id=5`|逻辑能写进一条 SQL。update 是当前读，基于最新值计算，B 会等 A 提交后在 6 的基础上加 1|
|**悲观锁**|`begin; select d from t where id=5 for update;` 在应用里检查、计算，再 `update …; commit;`|冲突多，读和写之间还要做检查，比如余额够不够。B 的 `for update` 等 A 提交后才读到 6|
|**乐观锁**|给 t 加一列 version，读出 d 和 version；写回时 `update t set d=6, version=version+1 where id=5 and version=?`，看影响行数|冲突少，不想在读的时候加锁。影响行数为 0 说明被人改过，要结束当前事务、重新开事务读取再试（可重复读下在同一个事务里重读，读到的还是旧快照）|
|**条件更新**|`update t set d=d-1 where id=5 and d>0`，影响行数为 1 才算成功|“不能扣成负数”这类约束，比如扣库存：不用先查库存，一条语句完成判断和扣减|

### 7.3 用数据库做互斥

**能用条件更新、唯一约束解决的并发问题，就不必再引入分布式锁；确实要跨进程互斥时，MySQL 也能做，但失效语义和性能不如 Redis、ZooKeeper 这类专门的协调服务。**

|做法|怎么拿锁|注意|
|---|---|---|
|**唯一约束**|同一活动每人限购一件，用 `(user_id, activity_id)` 唯一约束；重复提交用幂等键|约束要按业务规则分别设计，不能只靠一把库存锁|
|**唯一索引锁表**|往锁表插入一行，插入成功就拿到锁，删掉这一行就释放|要自己处理过期锁、各机器时钟一致和清理任务|
|**`select … for update`**|在事务里锁住某一行|锁跟着事务走，事务结束才放；事务里不要做远程调用，否则持锁时间被拖长|
|**`GET_LOCK('name', 超时秒数)`**|命名锁，本质是一个命名的互斥量|绑定在 MySQL 连接上，连接池、跨连接的调用链不一定适用|
|**用表做任务队列**|8.0 可以用 `select … for update skip locked`，多个消费者各自跳过已被锁的行；或者先 `update … set owner=connection_id() where owner=0 limit 10` 认领，再按 owner 查出来|“先查出来、再加锁”会让消费者在同一段索引上串行排队，表也要保持小，处理完的记录及时归档|

锁只控制谁能进临界区，不保证数据库提交一定成功，也不保证发消息和写订单原子一致；业务一致性仍然要靠本地事务、幂等和补偿。

## 8 锁等待与死锁排查

**排查从 `show processlist` 的线程状态开始：等 MDL 和 flush 是 Server 层的锁，用 `sys.schema_table_lock_waits` 找持有者；等行锁是 InnoDB 的锁，用 `sys.innodb_lock_waits` 或 8.0 的 `performance_schema.data_locks` 找阻塞者；死锁看 `show engine innodb status` 的最近一次记录。**

### 8.1 查一行也慢：先看线程状态

**同样是 `select * from t where id=5` 很久不返回，线程状态不同，原因和处理办法就完全不同；另外还有两种“慢”和锁无关。**

|现象|原因|怎么找到源头|怎么处理|
|---|---|---|---|
|**State 是 `Waiting for table metadata lock`**|有线程在 t 上持有或申请 MDL 写锁，挡住了 select 要拿的 MDL 读锁|查 `sys.schema_table_lock_waits` 的 `blocking_pid`。持锁的线程常常在事务里空闲，processlist 里显示为 Sleep，直接看认不出来|kill 掉 `blocking_pid`|
|**State 是 `Waiting for table flush`**|有线程要对 t 执行 `flush tables t` 或 `flush tables with read lock`，而它自己被一个长时间打开着 t 的查询挡住|在 processlist 里找对 t 执行了很久的那条查询|kill 那条长查询|
|**processlist 里没有专门的锁状态，`innodb_trx` 里这个事务的 `trx_state` 是 `LOCK WAIT`**|当前读（如 `select … lock in share mode`）要加的行锁被别的事务持有|查 `sys.innodb_lock_waits` 的 `blocking_pid`|`KILL blocking_pid`：断开连接时才会回滚它的事务、释放行锁。`KILL QUERY` 只停止它正在执行的语句，持锁的 update 早已执行完，没用|
|**没有锁等待，但扫描行数大**|条件列没有索引，只能顺着主键扫很多行|慢查询日志里的 `Rows_examined`|建索引，见[《MySQL索引》](3%20MySQL索引)|
|**只扫一行也慢，加上 `lock in share mode` 反而快**|一致性读要沿 undo 链回溯很多个版本：别的事务在这之后把这一行改了很多次|对比普通读和当前读的耗时|处理长事务，见[《MySQL事务》](4%20MySQL事务)|

### 8.2 能直接用的查询

**sys 库已经把锁信息关联好了，日常先查 sys 视图；要看一个事务到底持有哪些行锁、锁在哪个索引的哪个值上，8.0 用 `performance_schema.data_locks`。**

```sql
-- 1. 线程在等什么
show processlist;

-- 2. 等 MDL：谁挡住了谁（需要开启 performance_schema）
select object_schema, object_name, waiting_pid, waiting_query,
       blocking_pid, blocking_lock_type, sql_kill_blocking_connection
from sys.schema_table_lock_waits;

-- 2'. 看 t 上所有的 MDL；查不到数据时，先打开 MDL 的 instrument
update performance_schema.setup_instruments set enabled = 'YES', timed = 'YES'
where name = 'wait/lock/metadata/sql/mdl';
select object_schema, object_name, lock_type, lock_duration, lock_status, owner_thread_id
from performance_schema.metadata_locks
where object_type = 'TABLE' and object_name = 't';

-- 3. 运行超过 60 秒的事务
select trx_id, trx_state, trx_started, trx_mysql_thread_id, trx_query,
       trx_rows_locked, trx_rows_modified, trx_weight
from information_schema.innodb_trx
where trx_started < now() - interval 60 second;

-- 4. 等行锁：谁挡住了谁，顺带给出 kill 语句（5.7、8.0 都可用）
select waiting_pid, waiting_query, blocking_pid, blocking_query, sql_kill_blocking_connection
from sys.innodb_lock_waits;

-- 5. 8.0：看 t 上所有已持有和正在等的锁
select engine_transaction_id, index_name, lock_type, lock_mode, lock_status, lock_data
from performance_schema.data_locks
where object_schema = 'test' and object_name = 't';

-- 6. 8.0：自己关联等待关系
select r.trx_mysql_thread_id waiting_thread, r.trx_query waiting_query,
       b.trx_mysql_thread_id blocking_thread, b.trx_query blocking_query
from performance_schema.data_lock_waits w
join information_schema.innodb_trx r on r.trx_id = w.requesting_engine_transaction_id
join information_schema.innodb_trx b on b.trx_id = w.blocking_engine_transaction_id;

-- 6'. 5.7：同样的关联用 information_schema.innodb_lock_waits
select r.trx_mysql_thread_id waiting_thread, r.trx_query waiting_query,
       b.trx_mysql_thread_id blocking_thread, b.trx_query blocking_query
from information_schema.innodb_lock_waits w
join information_schema.innodb_trx r on r.trx_id = w.requesting_trx_id
join information_schema.innodb_trx b on b.trx_id = w.blocking_trx_id;

-- 7. 引擎状态：锁等待在 TRANSACTIONS 一节，最近一次死锁在 LATEST DETECTED DEADLOCK 一节
show engine innodb status\G
set global innodb_status_output_locks = on;   -- TRANSACTIONS 里列出每个事务持有的锁
set global innodb_print_all_deadlocks = on;   -- 每次死锁都写进错误日志
```

- `blocking_query` 为 NULL 很常见：阻塞者的语句早就执行完了，事务却没提交，正在空闲。“事务里空闲”是锁故障最常见的起因，可以用 pt-kill 这类工具定时清理空闲太久的事务。
- `data_locks` 会列出事务持有的所有锁，不管有没有人在等；5.7 的 `innodb_locks` 只列出和锁等待有关的锁。

8.0 移除了 `information_schema` 的 `INNODB_LOCKS`、`INNODB_LOCK_WAITS`，改用 `performance_schema.data_locks`、`data_lock_waits`。

### 8.3 看懂锁的写法

**同一把锁在 `data_locks` 和 `show engine innodb status` 里写法不同，记住 next-key lock、记录锁、间隙锁这三种对应关系，就能把输出和第 5 章的推演对上。**

|锁|`data_locks.LOCK_MODE`（8.0）|`show engine innodb status` 里的写法|
|---|---|---|
|**表级意向锁**|`IX`、`IS`（`LOCK_TYPE` 为 `TABLE`）|`lock mode IX`|
|**next-key lock**|`X`、`S`|`lock_mode X`|
|**记录锁**|`X,REC_NOT_GAP`|`lock_mode X locks rec but not gap`|
|**间隙锁**|`X,GAP`|`lock_mode X locks gap before rec`|
|**插入意向锁**|带 `INSERT_INTENTION` 字样|`lock_mode X locks gap before rec insert intention waiting`|

- **`LOCK_DATA` 是锁挂在的那条记录**：间隙锁挂在间隙右边的记录上，所以 (5,10) 显示的是 10；二级索引的记录写成“c 值, 主键值”；挂在索引末尾时显示 `supremum pseudo-record`。
- **`LOCK_STATUS`**：`GRANTED` 是已持有，`WAITING` 是正在等。
- **按规则推出来应该看到什么**：案例一的 `update t set d=d+1 where id=7`，按 5.1 的规则推，`data_locks` 里应该是两行：t 上 `IX` 的表锁；`PRIMARY` 索引上 `X,GAP`、`LOCK_DATA` 为 10 的间隙锁。实测和推演对不上时，以实测为准，说明所用版本的实现和规则总结时不同。

### 8.4 读死锁日志

**`LATEST DETECTED DEADLOCK` 一节只保留最近一次死锁，依次列出两个事务在执行什么、在等什么锁、持有什么锁，最后一行写回滚了哪个；要保留每一次，就打开 `innodb_print_all_deadlocks` 写进错误日志。**

以 5.6 里加锁顺序相反的那对语句为例：(1) 是 `select id from t where c in(5,20,10) lock in share mode`，(2) 是 `select id from t where c in(5,20,10) order by c desc for update`。

|日志里的部分|看什么|这个例子里|
|---|---|---|
|`(1) TRANSACTION`、`(2) TRANSACTION`|两个事务的线程和正在执行的语句|(1) 是 `lock in share mode` 那条，(2) 是 `order by c desc for update` 那条|
|`WAITING FOR THIS LOCK TO BE GRANTED`|正在等的锁|(1) 在等 c=10 上的读锁（`lock mode S waiting`）；(2) 在等 c=5 上的写锁|
|`HOLDS THE LOCK(S)`|已经持有的锁|(2) 持有 c=20、c=10 上的写锁|
|``index c of table `test`.`t` ``|锁在哪个索引上|都在索引 c 上|
|`n_fields 2`、`0: len 4; hex 0000000a`|这条索引记录有几列，每列的值|索引 c 的项有两列，c 和主键 id；`hex 0000000a` 就是 10|
|`WE ROLL BACK TRANSACTION (1)`|回滚了哪个事务|回滚了占用资源少、回滚代价小的 (1)|

锁等待（不是死锁）时，在 `TRANSACTIONS` 一节能看到 `TRX HAS BEEN WAITING n SEC FOR THIS LOCK TO BE GRANTED`。被插入挡住的典型输出是 `index PRIMARY`、`lock_mode X locks gap before rec insert intention waiting`，记录信息里 `n_fields 5` 是主键 id、6 字节的事务 id、7 字节的回滚段指针，以及 c、d 两列，这里的主键值就是间隙右边那条记录。

### 8.5 少死锁的几条做法

**死锁无法完全避免，应用要能捕获 1213 并重试整个事务；在此之上，缩短事务、按固定顺序访问、缩小扫描范围，都能明显降低死锁的概率。**

|做法|针对哪种死锁|
|---|---|
|对同一组资源按相同顺序加锁，比如都按主键升序更新|AB-BA；in 列表正序、倒序混用|
|事务尽量短，不在事务里做远程调用，最容易冲突的更新放到最后|所有类型：死锁概率随每个事务锁的行数的四次方增长|
|条件列建好索引，删除加 limit，避免全表扫描锁住所有行和间隙|间隙锁、next-key lock 引起的死锁|
|“先 `for update` 查、不存在再插入”改成直接 insert，让唯一键去判断是否已经存在|两个事务锁住同一个间隙，再各自往里插入|
|唯一键冲突报错后尽快提交或回滚|并发插入同一个唯一值|
|业务不需要可重复读时，用读提交加 row 格式 binlog|所有和间隙锁有关的死锁|
|热点行控制并发度，或者拆成多行|死锁检测耗尽 CPU|

## 参考资料

1. 林晓斌，[《MySQL 实战 45 讲》](https://time.geekbang.org/column/intro/100020801)：《06 | 全局锁和表锁：给表加个字段怎么有这么多阻碍？》、《07 | 行锁功过：怎么减少行锁对性能的影响？》、《08 | 事务到底是隔离的还是不隔离的？》、《13 | 为什么表数据删掉一半，表文件大小不变？》、《19 | 为什么我只查一行的语句，也执行这么慢？》、《20 | 幻读是什么，幻读有什么问题？》、《21 | 为什么我只改一行的语句，锁这么多？》、《22 | MySQL有哪些“饮鸩止渴”提高性能的方法？》、《30 | 答疑文章（二）：用动态的观点看加锁》、《39 | 自增主键为什么不是连续的？》、《40 | insert语句的锁为什么这么多？》
2. JavaGuide，[《JavaGuide（Java 面试 & 后端通用知识体系）》](https://javaguide.cn/)：《MySQL常见面试题总结》、《MySQL事务隔离级别详解》、《MySQL自增主键一定是连续的吗？》、《分布式锁入门：为什么需要分布式锁、锁粒度、超时续约与应用场景》
3. [MySQL 官方文档](https://dev.mysql.com/doc/)：8.0 参考手册《What Is New in MySQL 8.0》、《InnoDB Locking》、《Locks Set by Different SQL Statements in InnoDB》、《Deadlock Detection》、《Online DDL Performance and Concurrency》、《Metadata Locking》、《Server System Variables》、《The data_locks Table》、《The data_lock_waits Table》、《The metadata_locks Table》、《The innodb_lock_waits and x$innodb_lock_waits Views》、《The schema_table_lock_waits and x$schema_table_lock_waits Views》
4. 姜承尧，《MySQL 技术内幕：InnoDB 存储引擎（第 2 版）》
5. Baron Schwartz、Peter Zaitsev、Vadim Tkachenko，《高性能 MySQL（第 3 版）》
