---
{"dg-publish":true,"permalink":"/技术/基础/数据库/1 MySQL体系结构/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 600" width="900" height="600" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="599" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="270" y="16" width="360" height="38" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="40" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">客户端：select * from T where ID=10</text>
<line x1="450" y1="54" x2="450" y2="78" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="20" y="80" width="860" height="148" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="34" y="102" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">Server 层：怎么查</text>
<text x="866" y="102" font-size="11.5" fill="#1e3a8a" text-anchor="end" font-weight="bold">1 逻辑架构与查询执行 · 2 连接管理与查询缓存</text>
<rect x="34" y="116" width="152" height="96" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="110" y="142" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">连接器</text>
<text x="110" y="168" font-size="11.5" fill="#4b5563" text-anchor="middle">认证 · 拷贝权限</text>
<text x="110" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">长连接 · wait_timeout</text>
<rect x="206" y="116" width="152" height="96" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2" stroke-dasharray="5 3"/>
<text x="282" y="142" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">查询缓存</text>
<text x="282" y="168" font-size="11.5" fill="#4b5563" text-anchor="middle">语句文本 → 结果集</text>
<text x="282" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">8.0 已删除</text>
<rect x="378" y="116" width="152" height="96" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="454" y="142" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">分析器</text>
<text x="454" y="168" font-size="11.5" fill="#4b5563" text-anchor="middle">词法 · 语法分析</text>
<text x="454" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">表和列是否存在</text>
<rect x="550" y="116" width="152" height="96" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="626" y="142" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">优化器</text>
<text x="626" y="168" font-size="11.5" fill="#4b5563" text-anchor="middle">选索引</text>
<text x="626" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">定 join 顺序</text>
<rect x="722" y="116" width="152" height="96" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="798" y="142" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">执行器</text>
<text x="798" y="168" font-size="11.5" fill="#4b5563" text-anchor="middle">检查表权限</text>
<text x="798" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">调用引擎接口</text>
<line x1="186" y1="164" x2="204" y2="164" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="358" y1="164" x2="376" y2="164" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="530" y1="164" x2="548" y2="164" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="702" y1="164" x2="720" y2="164" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="798" y1="212" x2="798" y2="246" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="20" y="248" width="860" height="44" rx="6" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="34" y="275" font-size="12.5" fill="#374151" text-anchor="start">存储引擎 API（handler）：插件式，按表选择 InnoDB · MyISAM · Memory · Archive …</text>
<text x="866" y="275" font-size="12.5" fill="#374151" text-anchor="end" font-weight="bold">3 存储引擎对比</text>
<line x1="450" y1="292" x2="450" y2="314" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="20" y="316" width="860" height="214" rx="8" fill="#ecfdf5" stroke="#059669" stroke-width="1.2"/>
<text x="34" y="338" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">InnoDB：数据怎么存、怎么取</text>
<rect x="34" y="352" width="256" height="124" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="162" y="376" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">4 内存结构</text>
<text x="162" y="402" font-size="11.5" fill="#374151" text-anchor="middle">Buffer Pool：young / old 两段 LRU</text>
<text x="162" y="424" font-size="11.5" fill="#374151" text-anchor="middle">Change Buffer：缓存二级索引的写</text>
<text x="162" y="446" font-size="11.5" fill="#374151" text-anchor="middle">自适应哈希索引 · Log Buffer</text>
<rect x="322" y="352" width="256" height="124" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="450" y="376" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">5 后台线程</text>
<text x="450" y="402" font-size="11.5" fill="#374151" text-anchor="middle">Master Thread：周期调度</text>
<text x="450" y="424" font-size="11.5" fill="#374151" text-anchor="middle">IO Thread：异步读写的回调</text>
<text x="450" y="446" font-size="11.5" fill="#374151" text-anchor="middle">Purge · Page Cleaner</text>
<rect x="610" y="352" width="256" height="124" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="738" y="376" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">6 磁盘结构</text>
<text x="738" y="402" font-size="11.5" fill="#374151" text-anchor="middle">表空间 → 段 → 区 → 页 → 行</text>
<text x="738" y="424" font-size="11.5" fill="#374151" text-anchor="middle">16KB 页 · 行格式 · 行溢出</text>
<text x="738" y="446" font-size="11.5" fill="#374151" text-anchor="middle">数据页：页目录 + 记录链表</text>
<line x1="290" y1="402" x2="320" y2="402" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="306" y="394" font-size="10.5" fill="#065f46" text-anchor="middle">脏页</text>
<line x1="578" y1="402" x2="608" y2="402" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="594" y="394" font-size="10.5" fill="#065f46" text-anchor="middle">写回</text>
<path d="M738,476 L738,500 L162,500 L162,480" fill="none" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="450" y="520" font-size="11.5" fill="#065f46" text-anchor="middle">缓存未命中：从表空间读入 16KB 的页</text>
<rect x="20" y="546" width="860" height="38" rx="6" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450" y="570" font-size="12" fill="#6b7280" text-anchor="middle">redo log · binlog · undo log · doublewrite · 刷脏页的时机：见《MySQL日志》</text>
</svg>


|章节|说明|
|---|---|
|**1 逻辑架构与查询执行**|MySQL 分 Server 层和插件式存储引擎层，一条查询依次经过连接器、查询缓存、分析器、优化器、执行器，再由执行器通过引擎接口一行行取数据。|
|**2 连接管理与查询缓存**|连接建立时权限就拷好了，空闲 8 小时会被断开，长连接要定期重置；查询缓存一遇更新就整表失效，8.0 已删除。|
|**3 存储引擎对比**|InnoDB 有事务、行锁、MVCC 和崩溃恢复，数据按主键组织；MyISAM、Memory 是堆表、只有表锁，业务表一律用 InnoDB。|
|**4 InnoDB 内存结构**|Buffer Pool 缓存数据页，用分 young、old 两段的 LRU 挡住一次性扫描；Change Buffer 把二级索引的写先记下来，省掉随机读盘。|
|**5 InnoDB 后台线程**|Master Thread 按秒和 10 秒做周期任务，IO、Purge、Page Cleaner 线程分别负责异步读写、回收旧版本和刷脏页。|
|**6 InnoDB 磁盘结构**|数据按表空间、段、区、页、行五层组织；16KB 的页让三层 B+ 树装下上千万行，一行大到一页放不下两行时溢出到单独的页。|

## 1 逻辑架构与查询执行

**MySQL 分 Server 层和存储引擎层：Server 层负责“怎么查”（连接、解析、优化、执行），存储引擎负责“数据怎么存、怎么取”，两层之间只通过一组引擎接口打交道。**

全文用同一张表和同一条查询：

```sql
create table T(
  ID int primary key,
  k int not null,
  name varchar(16),     -- 允许 NULL
  index(k)
) engine=InnoDB;

select * from T where ID=10;
```

第 1、2 章跟着这条查询走过 Server 层；第 4–6 章进入 InnoDB，看 `ID=10` 这一行在内存和磁盘上分别放在哪里、由谁搬运。

### 1.1 Server 层与存储引擎层

**Server 层集中了所有跨引擎的功能；存储引擎是插件式的、按表选择的，它不解析 SQL，引擎之间也不互相通信，只响应 Server 层的调用。**

|层|包含什么|特点|例子|
|---|---|---|---|
|**Server 层**|连接器、查询缓存、分析器、优化器、执行器；全部内置函数；存储过程、触发器、视图；binlog|和引擎无关，所有引擎共用一套|`now()`、`md5()` 不管表是 InnoDB 还是 MyISAM，都由 Server 层计算|
|**存储引擎层**|InnoDB、MyISAM、Memory 等|插件式，**按表选择**：同一个库里的表可以用不同引擎；从 5.5.5 起默认 InnoDB|`create table ... engine=memory` 指定引擎|

Server 层通过**存储引擎 API**（handler API）调用引擎。这组接口由几十个底层函数组成，例如“开始一个事务”“按主键取一行”，各引擎的差异被挡在接口下面。所以优化器不关心表用的是哪个引擎，但会向引擎要统计信息（表和索引的页数、索引基数、行长度）来估算成本。唯一的例外是外键：Server 层没有实现外键，InnoDB 自己解析外键定义。

**数据库和实例是两个东西。** 数据库是磁盘上的一组文件（`.ibd`、`.frm` 等）；实例是操作这些文件的程序，在操作系统里就是一个 mysqld 进程，里面是一组后台线程加一块共享内存。MySQL 是单进程多线程，通常一个实例对应一个数据库，应用只能通过实例访问数据，不能直接改文件。第 4、5 章讲的是实例里的内存和线程，第 6 章讲的是数据库文件。

这套架构也留下了历史包袱：表定义存在 Server 层的 `.frm` 文件里，InnoDB 在系统表空间里还有自己的一套数据字典，两边不在一个事务里，DDL 中途宕机可能留下残缺的表定义。8.0 起改用事务型数据字典，`.frm` 被淘汰，数据字典更新、存储引擎操作和 binlog 写入合成一个原子事务（原子 DDL）。

### 1.2 一条查询经过的五个组件

**`select * from T where ID=10` 依次经过连接器、查询缓存、分析器、优化器、执行器；每个组件都可能在自己这一步拦下语句，看报错就能判断卡在了哪一步。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 500" width="900" height="500" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="499" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="20" y="32" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">select * from T where ID=10 的执行路径</text>
<rect x="16" y="82" width="76" height="84" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="54" y="129" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">客户端</text>
<rect x="108" y="50" width="776" height="150" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="120" y="70" font-size="12.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">Server 层</text>
<rect x="124" y="82" width="136" height="84" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="192" y="106" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">连接器</text>
<text x="192" y="130" font-size="11.5" fill="#4b5563" text-anchor="middle">校验账号密码</text>
<text x="192" y="150" font-size="11.5" fill="#4b5563" text-anchor="middle">拷贝用户权限</text>
<rect x="274" y="82" width="136" height="84" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2" stroke-dasharray="5 3"/>
<text x="342" y="106" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">查询缓存</text>
<text x="342" y="130" font-size="11.5" fill="#4b5563" text-anchor="middle">按语句文本查找</text>
<text x="342" y="150" font-size="11.5" fill="#4b5563" text-anchor="middle">8.0 已删除</text>
<rect x="424" y="82" width="136" height="84" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="492" y="106" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">分析器</text>
<text x="492" y="130" font-size="11.5" fill="#4b5563" text-anchor="middle">认出表 T、列 ID</text>
<text x="492" y="150" font-size="11.5" fill="#4b5563" text-anchor="middle">检查语法和列</text>
<rect x="574" y="82" width="136" height="84" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="642" y="106" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">优化器</text>
<text x="642" y="130" font-size="11.5" fill="#4b5563" text-anchor="middle">ID 是主键</text>
<text x="642" y="150" font-size="11.5" fill="#4b5563" text-anchor="middle">选主键索引</text>
<rect x="724" y="82" width="136" height="84" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="792" y="106" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">执行器</text>
<text x="792" y="130" font-size="11.5" fill="#4b5563" text-anchor="middle">检查表权限</text>
<text x="792" y="150" font-size="11.5" fill="#4b5563" text-anchor="middle">调用引擎接口</text>
<line x1="92" y1="124" x2="122" y2="124" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="260" y1="124" x2="272" y2="124" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="410" y1="124" x2="422" y2="124" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="560" y1="124" x2="572" y2="124" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="710" y1="124" x2="722" y2="124" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="192" y="186" font-size="10.5" fill="#dc2626" text-anchor="middle">Access denied</text>
<text x="492" y="186" font-size="10.5" fill="#dc2626" text-anchor="middle">1064 · Unknown column</text>
<text x="776" y="186" font-size="10.5" fill="#dc2626" text-anchor="middle">ERROR 1142</text>
<rect x="108" y="228" width="776" height="252" rx="8" fill="#ecfdf5" stroke="#059669" stroke-width="1.2"/>
<text x="872" y="248" font-size="12.5" fill="#065f46" text-anchor="end" font-weight="bold">InnoDB</text>
<path d="M846,166 L846,214 L209,214 L209,262" fill="none" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<rect x="124" y="264" width="170" height="58" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="209" y="288" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">引擎接口</text>
<text x="209" y="310" font-size="11.5" fill="#374151" text-anchor="middle">取 ID=10 的第一行</text>
<rect x="318" y="264" width="214" height="58" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="425" y="288" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">沿主键 B+ 树逐层找页</text>
<text x="425" y="310" font-size="11.5" fill="#374151" text-anchor="middle">按（表空间号，页号）查哈希表</text>
<line x1="294" y1="293" x2="316" y2="293" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<line x1="532" y1="293" x2="552" y2="293" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<polygon points="554,293 620,261 686,293 620,325" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="620" y="297" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="bold">在 Buffer Pool？</text>
<line x1="686" y1="293" x2="710" y2="293" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="698" y="285" font-size="11" fill="#065f46" text-anchor="middle">是</text>
<rect x="712" y="264" width="160" height="58" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="792" y="288" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">命中</text>
<text x="792" y="310" font-size="11.5" fill="#374151" text-anchor="middle">直接读内存里的页</text>
<line x1="620" y1="325" x2="620" y2="350" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<text x="630" y="342" font-size="11" fill="#b45309" text-anchor="start">否</text>
<rect x="520" y="352" width="200" height="58" rx="6" fill="#fffbeb" stroke="#d97706" stroke-width="1.2"/>
<text x="620" y="376" font-size="12.5" fill="#92400e" text-anchor="middle" font-weight="bold">未命中：从 T.ibd 读 16KB 页</text>
<text x="620" y="398" font-size="11.5" fill="#374151" text-anchor="middle">放到 LRU 的 old 区头部</text>
<line x1="520" y1="381" x2="486" y2="381" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<rect x="124" y="352" width="360" height="58" rx="6" fill="#ffffff" stroke="#059669" stroke-width="1.2"/>
<text x="304" y="376" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">页内：页目录二分 + next_record 遍历</text>
<text x="304" y="398" font-size="11.5" fill="#374151" text-anchor="middle">找到 ID=10，返回给执行器</text>
<path d="M792,322 L792,436 L304,436 L304,412" fill="none" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="496" y="464" font-size="11.5" fill="#4b5563" text-anchor="middle">执行器把这一行放进结果集，再调用“取下一行”；引擎发现没有满足条件的行，查询结束</text>
</svg>


|组件|做什么|对 `where ID=10` 做了什么|在这一步报的错|
|---|---|---|---|
|**连接器**（Connector）|TCP 握手，校验用户名和密码，到权限表查出这个用户的权限|权限在连接建立时就拷好了，这条语句用的是那份拷贝|`Access denied for user`|
|**查询缓存**（Query Cache）|以语句文本为 key 查结果，命中就校验表权限后直接返回|T 上只要有过更新，这里就查不到|—（8.0 已删除）|
|**分析器**（Parser）|词法分析认出关键字、表名、列名；语法分析检查语句是否合法；再检查表和列是否存在|认出 `select`、表 `T`、列 `ID`|语法错报 `ERROR 1064 ... use near`，出错位置看 `use near` 后面；把 `ID` 写成不存在的 `k1` 报 `Unknown column 'k1' in 'where clause'`|
|**优化器**（Optimizer）|有多个索引时选用哪个，多表关联时决定连接顺序；执行方式到这里就定了|`ID` 是主键，决定走主键索引|—|
|**执行器**（Executor）|先检查对表有没有查询权限，再按表的引擎调用引擎接口|调用 InnoDB“取满足 ID=10 的第一行”，再调用“取下一行”，直到不满足|`ERROR 1142 ... SELECT command denied`|

优化器的选择不改变结果，只改变效率。例如 `select * from t1 join t2 using(ID) where t1.c=10 and t2.d=20`，先在 t1 里找 `c=10` 再去 t2 关联，和先在 t2 里找 `d=20` 再去 t1 关联，结果相同、代价不同，由优化器按成本挑一个。优化器怎么估算成本、什么时候会选错，见[《MySQL查询优化》](6%20MySQL查询优化)和[《MySQL索引》](3%20MySQL索引)。

**为什么执行器还要再查一次权限？** 有些表要到执行时才知道会用到，比如触发器里操作的表，所以表权限不能全部在优化器之前查完；优化器之前另有一次预检查（precheck）。对没有表权限的用户，即使列名写错也先报没有权限，避免泄露表结构。

### 1.3 执行器怎么从引擎取数据

**执行器把“找数据”拆成对引擎的“取第一行”“取下一行”调用，引擎内部怎么找由引擎自己决定；慢查询日志里的 `rows_examined` 数的是执行器调用引擎取行的次数。**

|情况|执行器的循环|例子|
|---|---|---|
|**条件列有索引**|调用“取满足条件的第一行”，再循环调用“取满足条件的下一行”|`where ID=10`：InnoDB 沿主键 B+ 树直接定位，第一次就拿到 ID=10；第二次调用发现没有下一行，结束|
|**条件列没有索引**|调用“取表的第一行”，判断是否满足条件，满足就放进结果集；再循环“取下一行”，直到表的最后一行|`where name='abc'`：InnoDB 按主键顺序逐行返回，执行器逐行判断 `name`，全表扫完才结束|

`rows_examined` 在执行器每次调用引擎取行时累加。有时执行器调用一次，引擎内部要扫描多行，所以它和引擎实际扫描的行数不完全相同。

InnoDB 收到“取 ID=10”的调用后，先在内存的 Buffer Pool 里找 ID=10 所在的页，找不到才去读 `T.ibd`，见第 4、6 章。更新语句也走这条链路，只是执行器拿到行以后还要改它，并写 redo log 和 binlog，两份日志靠两阶段提交保持一致，见[《MySQL日志》](2%20MySQL日志)。

## 2 连接管理与查询缓存

**连接器把认证和取权限在建连时一次做完，所以建连贵、改权限要新连接才生效；查询缓存想把整条查询省掉，却因为一遇更新就整表失效、还要抢一把全局锁而得不偿失，8.0 已经删除。**

### 2.1 建立连接

**客户端和 mysqld 之间是进程间通信：本机可以走套接字，跨机器走 TCP；每个连接在服务器里对应一个线程，建连时用户的全局权限就拷进了这个线程。**

|连接方式|适用|例子|
|---|---|---|
|**TCP/IP**|所有平台，最常用，客户端和实例通常不在一台机器|`mysql -h192.168.0.101 -u david -p`|
|**UNIX 域套接字**|Linux / UNIX 本机，不是网络协议|`mysql -udavid -S /tmp/mysql.sock`，路径用 `show variables like 'socket'` 查|
|**命名管道、共享内存**|Windows 本机|配置文件里分别打开 `--enable-named-pipe`、`--shared-memory`|

|建连步骤|做什么|影响|
|---|---|---|
|**1 认证**|校验用户名、来源主机和密码；用户名加主机才算一个用户，`ua@ip1` 和 `ua@ip2` 是两个用户|失败报 `Access denied for user`|
|**2 取权限**|从权限表查出用户权限，拷进这个连接的线程对象|之后这个连接的全局权限都按这份拷贝判断，管理员改了全局权限只对新连接生效；库、表级权限的生效时机见[《MySQL运维与故障处理》](8%20MySQL运维与故障处理)|
|**3 分配线程**|每个连接对应一个线程，这个连接的查询只在这个线程里执行；线程缓存里有空闲线程就直接复用|`thread_cache_size` 控制缓存多少个线程，`Threads_created` 持续增长说明缓存不够|

- **连接慢不是因为库里表多。** 建连只做握手、校验和取权限，和表的数量无关。命令行客户端连上后默认会执行 `show databases`、`show tables`，在本地构建表名自动补全的哈希表，表多时慢的是这一步；连接时加 `-A` 关掉自动补全，就能马上连上。
- **协议是半双工的。** 客户端用一个数据包发出整条语句，语句太长会超过 `max_allowed_packet` 被拒；服务器返回结果时，客户端必须把整个结果集收完，不能读到一半叫停，所以只要前几行就该在 SQL 里写 `limit`。大查询的结果在 Server 层是边读边发的，不会整表攒在内存里，见[《MySQL运维与故障处理》](8%20MySQL运维与故障处理)。
- **连接特别多时**，可以用线程池插件，让少量线程服务大量连接，避免线程数跟着连接数一起涨。

8.0 起默认认证插件从 `mysql_native_password` 改为 `caching_sha2_password`（SHA-256 散列，用缓存降低连接延迟）；8.4 起 `mysql_native_password` 默认不启用，要用得以 `--mysql-native-password=ON` 启动。

### 2.2 空闲连接与长连接

**连接空闲超过 `wait_timeout`（默认 8 小时）会被服务器断开；长连接省了建连成本，但执行过程中申请的内存会一直挂在连接上，要定期断开，或用 `mysql_reset_connection` 重置。**

建连要握手、认证、查权限，成本高，所以应尽量用长连接。长连接带来的问题和处理办法：

|现象|原因|处理|
|---|---|---|
|`show processlist` 里很多连接的 Command 是 `Sleep`|连接建好后没有新请求|正常现象；空闲超过 `wait_timeout` 就会被服务器断开（交互式连接看 `interactive_timeout`），语句执行的时间不算空闲|
|每天早上应用都连不上库，重启应用才好|下班到第二天上班超过 10 小时，连接空闲超过 8 小时被服务器断开，程序没有重连，继续用断掉的连接，报 `Lost connection to MySQL server during query`|应用的连接池做断线重连或保活；或者把超时时间调长|
|MySQL 内存涨得很快，被系统 OOM 杀掉，表现为“异常重启”|执行过程中临时使用的内存挂在连接对象上，连接断开才释放；长连接一直不断，内存越积越多|定期断开长连接，或执行过占内存的大查询后断开重连；5.7 提供了客户端接口 `mysql_reset_connection`（不是 SQL 语句），把连接恢复到刚建立时的状态，不用重连和重新鉴权|

反过来，短连接太多会引发连接风暴，处理办法见[《MySQL运维与故障处理》](8%20MySQL运维与故障处理)。

### 2.3 查询缓存

**查询缓存把“语句文本 → 结果集”存在内存里，命中就跳过解析、优化和执行；但表上任何一次更新都会让这张表的全部缓存失效，所有操作还要抢一把全局锁，更新多的库得不偿失，8.0 起整体删除。**

|环节|怎么做|后果|
|---|---|---|
|**查找**|在解析之前，对语句文本连同当前库、客户端协议版本、字符集算哈希；不做任何规范化|大小写、空格、注释差一个字节就不命中|
|**写入**|没命中的可缓存查询执行完，把结果写进缓存；结果有多大事先不知道，只能按 `query_cache_min_res_unit` 一块块申请内存|大小不一的块释放后留下碎片，要 `flush query cache` 整理|
|**失效**|表的数据或结构一变，和这张表相关的缓存全部清掉|`update T set k=k+1 where ID=10` 一执行，T 上所有缓存的查询都作废，包括和 ID=10 毫无关系的那些|
|**加锁**|查缓存、写缓存、失效都在一把全局锁下排他进行|多核高并发时大量线程卡在 `Waiting for query cache lock`；缓存越大，失效时持锁越久，整个实例可能僵住一会儿|

不会进缓存的查询：含 `now()`、`rand()`、`current_user()` 这类结果不确定的函数，含用户变量、自定义函数、临时表、`mysql` 库系统表的查询，以及结果超过 `query_cache_limit` 的查询。InnoDB 事务修改了一张表，在它提交之前，这张表上的查询都不能读写缓存，长事务会让命中率更低。

它只在一种场景下有收益：很少更新的静态表（比如系统配置表），查询贵而结果小。这时设 `query_cache_type=DEMAND`，默认不缓存，只对写了 `select SQL_CACHE ...` 的语句缓存。判断值不值得开，看命中与写入之比 `Qcache_hits : Qcache_inserts`，达到 3:1 才算有效，最好有 10:1；想彻底关掉要把 `query_cache_size` 设为 0。更好的做法是把缓存放到应用侧（本地缓存、Redis），连请求都不发给数据库。

8.0 起查询缓存整体移除：`query_cache_*` 系统变量、`Qcache_*` 状态变量、`FLUSH QUERY CACHE`、`RESET QUERY CACHE` 和 `SQL_CACHE` 修饰符一并删除，`SQL_NO_CACHE` 保留但不起作用。

## 3 存储引擎对比

**常用引擎里只有 InnoDB 支持事务，它靠行锁、MVCC 和 redo log 做到高并发和崩溃恢复，数据按主键组织成索引组织表；MyISAM 和 Memory 都是堆表、只有表锁，业务表一律用 InnoDB，Memory 只适合做内存临时表。**

### 3.1 InnoDB、MyISAM、Memory 的区别

**三者的差别归结为三个问题：有没有事务和崩溃恢复，锁住的是一行还是整张表，数据按主键有序存放还是按写入顺序堆放。**

|对比项|InnoDB|MyISAM|Memory|
|---|---|---|---|
|**事务**|支持，实现四种隔离级别，默认可重复读|不支持|不支持|
|**锁粒度**|行锁（也支持表锁）|表锁：读加共享锁、写加排他锁，读的同时允许在表尾并发插入|表锁|
|**MVCC**|支持，普通读不加锁|不支持|不支持|
|**崩溃恢复**|用 redo log 自动恢复到崩溃前的状态|崩溃后容易损坏，只能用 `REPAIR TABLE` 或 `myisamchk` 修复，慢且可能丢数据|重启后数据清空，只留表结构|
|**外键**|支持|不支持|不支持|
|**数据组织**|索引组织表：数据就存在主键 B+ 树的叶子上|堆表：数据文件 `.MYD` 和索引文件 `.MYI` 分开|堆组织表：数据按写入顺序存在内存数组里|
|**二级索引存什么**|主键值，查整行要回表|数据的物理位置|数据在数组里的位置|
|**默认索引类型**|B+ 树|B+ 树|哈希索引，也可以建 B-Tree 索引|
|**缓存**|Buffer Pool 同时缓存数据页和索引页|键缓存（key cache）只缓存索引，数据靠操作系统的文件缓存|数据全在内存|
|**变长字段**|支持|支持|不支持 BLOB、TEXT；`varchar(N)` 按 `char(N)` 定长存，浪费内存|
|**热备份**|可以在线热备|要拿一致性视图就得停写|—|

同样的数据，InnoDB 最占空间。《MySQL 技术内幕》用官方示例库里 2,844,047 行的 salaries 表做过实验：MyISAM 40.7MB，转成 InnoDB 113.6MB，转成 Archive 只有 20.2MB。早期资料说“要全文索引就得用 MyISAM”，现在 InnoDB 也支持全文索引，这条已经不成立。

### 3.2 索引组织表与堆表

**InnoDB 的表本身就是主键索引，数据总按主键有序；Memory 的数据按写入顺序堆在数组里，索引只记位置。同样的数据，两种引擎 `select *` 返回的顺序都不一样。**

把 T 简化成 `(ID, k)` 两列，InnoDB 和 Memory 各建一张，都先插入 ID=1～9，最后插入 ID=0：

|操作|InnoDB 表|Memory 表|
|---|---|---|
|`select *`|0 在第一行：按主键 B+ 树叶子的顺序读|0 在最后一行：按数组顺序扫描|
|`delete ... where ID=5` 后插入 ID=10|10 只能放在主键顺序的末尾|10 填进 ID=5 留下的空位，`select *` 时出现在 4 后面|
|一行的位置变了|只改主键索引，二级索引存的是主键值，不用动|所有索引都要改|
|`where ID<5`|在主键 B+ 树上做范围扫描|主键是哈希索引，不支持范围查询，只能全表扫描；另建一个 `using btree` 的索引才能走范围|
|按二级索引查整行|二级索引 → 主键值 → 回表，查两棵树|所有索引地位相同，一次定位到数据位置|

Memory 表快，主要因为数据全在内存，哈希索引只是次要原因。读 QPS 高的小表用 InnoDB 也会全部缓存在 Buffer Pool 里，读性能并不差。

### 3.3 怎么选引擎

**拿不准就用 InnoDB。MyISAM 的“更快”只在只读、能接受崩溃修复的表上成立；Memory 的表锁和重启丢数据，让它只适合做内存临时表。**

|场景|选择|原因|
|---|---|---|
|订单、账户这类业务表|InnoDB|要事务、行锁、崩溃恢复和在线热备|
|读多写少的表，想“更快”|仍用 InnoDB|数据能全部放进 Buffer Pool、或者按主键查时，InnoDB 比 MyISAM 快得多；MyISAM 只要有写入，查询就要排队等表锁，`show processlist` 里长时间是 `Locked`|
|读 QPS 很高的小表，想全放内存|InnoDB|热数据本来就在 Buffer Pool 里；Memory 只有表锁，一个慢更新就会堵住整张表的读写|
|主备架构里已有的内存表|改成 InnoDB|备库重启后内存表被清空，主库再来一条 update，备库找不到要改的行，复制停止；MySQL 重启时还会往 binlog 写一条 `DELETE FROM 表名`，双 M 结构下会把对端的同名表也清空|
|join 的中间结果这类临时数据|`create temporary table ... engine=memory`|临时表只对当前连接可见，没有并发问题；重启本来就要删；数据量可控；可以建哈希索引。注意 Memory 表不等于临时表，临时表可以用任何引擎|
|只插入和查询的日志、归档数据|Archive|只支持 INSERT 和 SELECT，用 zlib 压缩，压缩比一般约 1:10|

其他内置引擎各有专门用途：CSV 把 CSV 文件直接当表用，不支持索引，用来交换数据；Blackhole 把写进来的数据直接丢掉，但照样写 binlog，用于特殊的复制架构；Federated 的表不存数据，只指向远程 MySQL 上的表；NDB 是 share nothing 的集群引擎，数据放在内存里，组成 MySQL Cluster。

一个实例里尽量不要混用多种引擎，一致性备份和参数配置都会变难。要把已有的表改成 InnoDB，有三种做法：`alter table t engine=InnoDB` 最简单，但要按行复制整张表，期间原表加读锁；用 mysqldump 导出后改掉建表语句里的引擎再导入；先建好 InnoDB 新表，再用 `insert ... select` 按主键区间分批导入，每批单独提交，兼顾效率和安全。改引擎会丢掉原引擎特有的特性，比如 InnoDB 表转成 MyISAM 再转回来，外键就没了。

## 4 InnoDB 内存结构

**InnoDB 的读写都先在内存里的页上做，再由后台线程异步写回磁盘：Buffer Pool 缓存数据页，用分段的 LRU 挡住一次性扫描，用 Change Buffer 省掉二级索引的随机读，用自适应哈希索引加速热点等值查询；redo 另有一块 Log Buffer。**

### 4.1 内存里有什么

**InnoDB 的内存主要是 Buffer Pool 和 Log Buffer；Buffer Pool 不只缓存数据页，Change Buffer、自适应哈希索引、锁信息、数据字典信息也都放在里面。**

|结构|存什么|大小怎么定|例子|
|---|---|---|---|
|**数据页、索引页**|从表空间读进来的 16KB 页，主键索引和二级索引都按页缓存|`innodb_buffer_pool_size`|ID=10 所在的主键叶子页|
|**undo 页**|事务回滚和多版本读要用的旧版本（见[《MySQL日志》](2%20MySQL日志)）|同上|`update T` 之前的旧值|
|**Change Buffer**|还没合并到二级索引页上的修改|`innodb_change_buffer_max_size`，默认最多占 Buffer Pool 的 25%|往索引 `k` 插入、但目标页不在内存时记下的修改|
|**自适应哈希索引**|InnoDB 给热点页自动建的哈希索引|自动管理|反复执行 `where ID=10` 后为它所在页建的哈希项|
|**锁信息、数据字典信息**|行锁结构，表和索引的元数据|自动管理|—|
|**Log Buffer**|还没写进 redo 文件的 redo 记录，不在 Buffer Pool 里|`innodb_log_buffer_size`|`update T` 产生的 redo|

### 4.2 Buffer Pool 怎么管理页

**Buffer Pool 按页管理内存：用哈希表判断页在不在内存，用 Free、LRU、Flush 三个链表分别管空闲页、可淘汰的页和等着刷盘的脏页；命中率是判断它够不够用的指标，稳定的线上系统要在 99% 以上。**

`select * from T where ID=10` 在 InnoDB 里的过程：

|步骤|InnoDB 做什么|
|---|---|
|**1 找页**|沿主键 B+ 树一层层往下，每一层要用的页，先按（表空间号，页号）算哈希，到 Buffer Pool 的哈希表里查|
|**2a 命中**|直接读内存里的页。事务提交后磁盘上的页可能还是旧的，但内存页一定是最新的，读它就对，不需要先应用 redo log|
|**2b 未命中**|从 Free 链表拿一个空闲页；没有空闲页就淘汰 LRU 尾部的页，干净页直接复用，脏页要先刷回磁盘。然后把磁盘上 16KB 的页读进来，插到 LRU 的 old 区头部（见 4.3）|
|**3 页内查找**|在页里用页目录二分，找到 ID=10（见 6.6）|
|**4 如果是更新**|改的是内存里的页，这个页就成了**脏页**（dirty page），挂到 Flush 链表上，等后台线程刷回磁盘；为了宕机不丢，修改前先写 redo（WAL，见[《MySQL日志》](2%20MySQL日志)）|

|链表|管什么|例子|
|---|---|---|
|**Free**|还没用过的空闲页|刚启动时所有页都在这里；长期运行的库几乎没有空闲页|
|**LRU**|存了数据的页，按最近访问排序，空间不够时从尾部淘汰|ID=10 所在的页读进来后挂在这里|
|**Flush**|脏页，按最早修改的时间排序，等着刷盘|`update T set k=k+1 where ID=10` 之后，这个页同时在 LRU 和 Flush 上：LRU 决定它什么时候被淘汰，Flush 决定它什么时候写回磁盘，两者互不影响|

**为什么淘汰脏页要先写盘，而不是直接丢掉、下次读盘时再应用 redo？** 这样每个页只有两种状态：在内存里，内存是最新的；不在内存里，磁盘文件是最新的，读进来就能用。读路径不用管 redo，效率最高。

怎么配、怎么看：

- **大小**：`innodb_buffer_pool_size` 常见的经验值是物理内存的 60%～80%，更稳妥的是从总内存里扣掉操作系统、连接等开销再定，算法见[《MySQL运维与故障处理》](8%20MySQL运维与故障处理)。单机数据量到 TB 级很常见，Buffer Pool 装不下全部数据是常态，所以淘汰策略很关键；能装下活跃数据时性能最好，再加内存也不会更快。
- **命中率**：`show engine innodb status` 里的 `Buffer pool hit rate`，它显示的是过去一段时间的平均值；也可以用状态变量算：命中率 = `Innodb_buffer_pool_read_requests` /（`Innodb_buffer_pool_read_requests` + `Innodb_buffer_pool_read_ahead` + `Innodb_buffer_pool_reads`），其中 `Innodb_buffer_pool_reads` 是从磁盘读页的次数。命中率突然下降，先查有没有大扫描冲掉了热数据。
- **多实例**：`innodb_buffer_pool_instances` 把 Buffer Pool 切成多个实例，每个页按哈希值分到其中一个，减少对同一把锁的争用，`information_schema.INNODB_BUFFER_POOL_STATS` 可以分实例查看。8.0 默认 8 个（Buffer Pool 小于 1GiB 时为 1 个）；8.4 改为：不超过 1GiB 时为 1，否则取“Buffer Pool 大小 / chunk 大小的一半”和“逻辑 CPU 数的 1/4”中较小的值，范围 1～64。
- **大 Buffer Pool 的代价**：重启后要很久才能把热数据重新读进来（预热）；脏页多时关库也慢。

### 4.3 改进的 LRU：为什么全表扫描不会冲掉热数据

**InnoDB 把 LRU 链表按约 5:3 分成 young 区和 old 区，新读入的页只插到 old 区头部，在链表里待满 1 秒后再被访问才进 young 区；一次性扫描的页在 1 秒内就读完了，只在 old 区流过，很快被淘汰，young 区的热数据不受影响。**

先看基本 LRU 的问题：访问过的页移到链表头部，新页也插到头部，空间不够时淘汰尾部最久没用的页。假设 T 涨到了 200G，主机内存 100G、Buffer Pool 80G，有人做一次逻辑备份 `select * from T`。按基本 LRU，扫描读进来的页一个个插到头部，扫完以后 Buffer Pool 里全是 T 的历史数据，业务的热页全被挤了出去：命中率骤降，后续查询都要读盘，响应变慢。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 460" width="900" height="460" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="459" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="20" y="30" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">InnoDB 改进的 LRU：新页先进 old 区，待满 1 秒后再被访问才进 young 区</text>
<rect x="440" y="44" width="240" height="28" rx="6" fill="#fffbeb" stroke="#d97706" stroke-width="1.2"/>
<text x="560" y="63" font-size="12" fill="#92400e" text-anchor="middle" font-weight="bold">① 新读入的页：插到 old 区头部</text>
<line x1="564" y1="72" x2="564" y2="110" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<path d="M332,112 C332,86 88,86 88,110" fill="none" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="210" y="80" font-size="11.5" fill="#1e3a8a" text-anchor="middle">③ young 区的页被访问 → 移到头部</text>
<text x="24" y="156" font-size="12" fill="#374151" text-anchor="start">头部</text>
<text x="864" y="156" font-size="12" fill="#374151" text-anchor="start">尾部</text>
<rect x="70" y="112" width="494" height="72" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<rect x="564" y="112" width="296" height="72" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="317" y="131" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">young 区（约 5/8）：热数据</text>
<text x="712" y="131" font-size="12" fill="#92400e" text-anchor="middle" font-weight="bold">old 区（约 3/8）</text>
<rect x="84" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#3b82f6"/>
<rect x="130" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#3b82f6"/>
<rect x="176" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#3b82f6"/>
<rect x="222" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#3b82f6"/>
<rect x="268" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#3b82f6"/>
<rect x="314" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#3b82f6"/>
<rect x="360" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#3b82f6"/>
<rect x="406" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#3b82f6"/>
<rect x="452" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#3b82f6"/>
<rect x="498" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#3b82f6"/>
<rect x="578" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#d97706"/>
<rect x="624" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#d97706"/>
<rect x="670" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#d97706"/>
<rect x="716" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#d97706"/>
<rect x="762" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#d97706"/>
<rect x="808" y="142" width="34" height="28" rx="3" fill="#ffffff" stroke="#d97706"/>
<text x="564" y="200" font-size="10.5" fill="#6b7280" text-anchor="middle">LRU_old（midpoint）</text>
<path d="M733,186 L733,226 L88,226 L88,188" fill="none" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<text x="411" y="248" font-size="11.5" fill="#92400e" text-anchor="middle">② old 区的页再次被访问：在链表里已待满 innodb_old_blocks_time（1000 ms）→ 移到 young 头部；不足 1 秒 → 不动</text>
<line x1="851" y1="186" x2="851" y2="214" stroke="#dc2626" stroke-width="1.5" marker-end="url(#e-red)"/>
<text x="851" y="230" font-size="11" fill="#dc2626" text-anchor="middle">④ 淘汰</text>
<text x="450" y="280" font-size="11.5" fill="#4b5563" text-anchor="middle">innodb_old_blocks_pct = 37：old 区约占 3/8　·　innodb_old_blocks_time = 1000：在 old 区至少待 1 秒</text>
<rect x="20" y="298" width="860" height="146" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="34" y="320" font-size="13" fill="#374151" text-anchor="start" font-weight="bold">全表扫描 200G 的 T（Buffer Pool 80G）：扫描读入的页只在 old 区流过</text>
<rect x="34" y="336" width="196" height="64" rx="6" fill="#ffffff" stroke="#d97706" stroke-width="1.2"/>
<text x="132" y="362" font-size="12.5" fill="#92400e" text-anchor="middle" font-weight="bold">扫描读入的页</text>
<text x="132" y="384" font-size="11.5" fill="#374151" text-anchor="middle">插到 old 区头部</text>
<rect x="248" y="336" width="196" height="64" rx="6" fill="#ffffff" stroke="#d97706" stroke-width="1.2"/>
<text x="346" y="362" font-size="12.5" fill="#92400e" text-anchor="middle" font-weight="bold">页里几百行 1 秒内读完</text>
<text x="346" y="384" font-size="11.5" fill="#374151" text-anchor="middle">没待满 1 秒，不进 young</text>
<rect x="462" y="336" width="196" height="64" rx="6" fill="#ffffff" stroke="#d97706" stroke-width="1.2"/>
<text x="560" y="362" font-size="12.5" fill="#92400e" text-anchor="middle" font-weight="bold">之后不再被访问</text>
<text x="560" y="384" font-size="11.5" fill="#374151" text-anchor="middle">被新读入的页推向尾部</text>
<rect x="676" y="336" width="196" height="64" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="774" y="362" font-size="12.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">从尾部淘汰</text>
<text x="774" y="384" font-size="11.5" fill="#374151" text-anchor="middle">young 区的热页一直在</text>
<line x1="230" y1="368" x2="246" y2="368" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="444" y1="368" x2="460" y2="368" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<line x1="658" y1="368" x2="674" y2="368" stroke="#6b7280" stroke-width="1.5" marker-end="url(#e-gray)"/>
<text x="450" y="428" font-size="11.5" fill="#b45309" text-anchor="middle">防不住的情况：冷表小于 Buffer Pool 的 3/8、被反复扫描且两次相隔超过 1 秒，冷页会进 young 区</text>
</svg>


|事件|基本 LRU|InnoDB 改进的 LRU|
|---|---|---|
|**新页读入**|插到链表头部|插到 `LRU_old` 指向的位置，也就是 old 区头部，这个位置叫 **midpoint**，这种做法叫 midpoint insertion|
|**young 区的页被访问**|移到头部|移到头部|
|**old 区的页被访问**|—|在链表里已经待了超过 `innodb_old_blocks_time`（默认 1000 毫秒），就移到 young 区头部；不到 1 秒，位置不动|
|**空间不够**|淘汰尾部|淘汰尾部，也就是 old 区的尾|

|参数|含义|默认值|
|---|---|---|
|`innodb_old_blocks_pct`|old 区占 LRU 链表的比例|37，约 3/8|
|`innodb_old_blocks_time`|页进入 old 区后至少待多久，再被访问才能移进 young 区|1000 毫秒|

用改进的 LRU 再扫一遍 200G 的 T：

|阶段|发生什么|
|---|---|
|**1 读入**|扫描读进来的页插到 old 区头部，old 区原有的页被往尾部推|
|**2 页内连续访问**|一个页里有几百行，扫描时这些行被连续读完，第一次和最后一次访问相隔远不到 1 秒，页留在 old 区|
|**3 被推向尾部**|扫描继续往后读新页，这个页再也不会被访问，很快被推到链表尾部|
|**4 淘汰**|页从尾部被淘汰；整个扫描只在 old 区里流过，young 区的业务热页一直都在，命中率基本不掉|

预读进来的页也先放在 old 区，没被用到就从尾部淘汰，`Innodb_buffer_pool_read_ahead_evicted` 统计的就是这类“预读了却没用上”的页。`show engine innodb status` 里的 `pages made young` 是页从 old 区移进 young 区的次数，`pages not made young` 是因为没待满 `innodb_old_blocks_time` 而留在 old 区的次数，`INNODB_BUFFER_POOL_STATS` 里有对应的 `PAGES_MADE_YOUNG`、`PAGES_NOT_MADE_YOUNG`。

改进的 LRU 也有防不住的情况：

|情况|为什么防不住|怎么办|
|---|---|---|
|**冷表小于 Buffer Pool 的 3/8，被反复扫描，两次相隔超过 1 秒**|整张冷表都装得进 old 区，第二次扫描时这些页还在，而且已经待满 1 秒，于是被移进 young 区，挤掉热数据|避免对冷表反复全表扫描，比如 join 时给被驱动表的关联字段加索引，不走 Block Nested-Loop（见[《MySQL查询优化》](6%20MySQL查询优化)）|
|**冷表很大，被 join 反复扫描**|old 区一直被冷页刷新，业务正常访问的页进了 old 区，不到 1 秒就被挤出去，没机会进 young 区，young 区得不到更新|同上；扫描结束后 IO 压力马上消失，但命中率要靠后续查询慢慢恢复|
|**活跃的热数据超过 Buffer Pool 的 63%**|young 区装不下全部热数据|把 `innodb_old_blocks_pct` 调小（例如 20），让 young 区变大|
|**任何全表扫描**|LRU 只保护内存，扫描本身仍要大量读盘|高峰期不要在主库上做全表扫描；要读大量数据就按主键分批，每批记下最大 ID，下一批用 `where ID > N`|

Server 层这一侧，大查询的结果是边读边发的，一个查询发送结果时只占一个 `net_buffer`，所以对 100G 内存的机器扫 200G 的表不会把内存打爆，见[《MySQL运维与故障处理》](8%20MySQL运维与故障处理)。

### 4.4 Change Buffer

**要改的二级索引页不在内存时，InnoDB 先把这次修改记在 Change Buffer 里就返回，等以后这个页被读进内存时再合并（merge）；它省的是随机读盘，所以只能用于非唯一的二级索引，最适合写多读少的表。**

**为什么需要它？** 主键自增时，聚簇索引的插入都追加在最后一页，这个页一直在内存里；但二级索引 `k` 的插入位置是离散的，每插一行都可能落在一个不在内存的页上。不在内存就得先从磁盘随机读进来才能改，而随机读盘是数据库里成本最高的操作之一。Change Buffer 让这次读推迟，攒到这个页真正被读进来时一起应用。它最早只缓冲插入，叫 Insert Buffer，后来扩展到删除和更新，才改名 Change Buffer。

往 T 里插两行：

```sql
insert into T values(1001, 10, 'b'), (1002, 900, 'c');
```

假设 `k=10` 所在的二级索引页（记作 Page 1）在 Buffer Pool 里，`k=900` 所在的页（Page 2）不在。主键 1001、1002 追加在聚簇索引的最后一页，这个页在内存里。

|步骤|`k` 是普通索引|如果 `k` 是唯一索引|
|---|---|---|
|**1 写聚簇索引**|最后一页在内存，直接插入|同左|
|**2 写 Page 1（k=10）**|页在内存，直接插入|页在内存，确认没有重复的 10 之后插入|
|**3 写 Page 2（k=900）**|页不在内存：在 Change Buffer 里记下“往 Page 2 插入 (900, 1002)”，不读盘|必须先把 Page 2 从磁盘读进来，确认没有 `k=900` 才能插入，多了一次随机读|
|**4 写 redo**|把上面这些内存修改（包括 Change Buffer 的修改）记进 redo log，事务提交|同左|

普通索引这条语句只写了两处内存，再加一次 redo 的顺序写；唯一索引多了一次随机读盘。唯一索引的每次写都要先判断是否违反唯一约束，页反正要读进内存，直接改内存更快，用 Change Buffer 就没有意义了。主键也是唯一索引，所以聚簇索引永远用不上 Change Buffer；`update ... where k=10` 这种按索引列定位的更新和删除，页在定位时已经读进来了，同样不需要它。

之后有人查这两行：

```sql
select * from T where k in (10, 900);
```

|页|怎么读|
|---|---|
|**Page 1**|在内存里，直接返回。磁盘上虽然还是旧数据，但内存页是最新的，结果正确|
|**Page 2**|从磁盘读入旧版本的页，找出 Change Buffer 里属于这个页的记录（可能有多条），依次应用，得到最新的页再返回|

读 Page 2 时做的就是 **merge**：① 从磁盘读入旧页；② 应用 Change Buffer 里这个页的所有记录；③ 写 redo，内容包括数据页的变更和 Change Buffer 的变更。到这一步 merge 就结束了，数据页和 Change Buffer 在磁盘上都还没改，是两个脏页，之后由后台线程各自刷回。

|merge 的时机|说明|
|---|---|
|**页被读进 Buffer Pool**|最常见，比如上面的查询；系统表空间里有 Insert Buffer Bitmap 页，标记了每个二级索引页有没有待合并的记录|
|**后台线程定期合并**|Master Thread 每秒、每 10 秒合并一批，数量按 `innodb_io_capacity` 的百分比算（见第 5 章）|
|**页的剩余空间快不够了**|插入时发现合并后页的剩余空间会小于 1/32 页，就强制把页读进来合并，保证合并一定成功|
|**关闭实例**|`innodb_fast_shutdown=0` 时会把 Change Buffer 全部合并完再关；默认值 1 不做合并|

**会不会丢？** Change Buffer 在内存里有一份，也会写进系统表空间 `ibdata1`，内部是一棵全局的 B+ 树。掉电也不会丢：事务提交时，Change Buffer 的修改已经记进了 redo log，崩溃恢复能找回来。代价是大量插入后宕机，很多记录还没合并，恢复可能要很久。

**和 redo log 有什么区别？**

|对比|redo log|Change Buffer|
|---|---|---|
|**省什么**|随机写盘：修改先顺序写进 redo，数据页晚点再刷|随机读盘：目标页不在内存时，不必为了改它先读进来|
|**作用于**|所有修改|非唯一二级索引的修改|

**什么业务适合？** 一个页在合并前攒下的修改越多，省下的随机读越多。

|业务|效果|原因|
|---|---|---|
|账单、日志这类写多读少、写完很少马上查的表|好|多次修改合并成一次读页|
|写完马上就查的表|反而差|每次写完立刻触发 merge，随机读一次没省，还多了维护 Change Buffer 的开销；这种表可以关掉 Change Buffer|
|放在机械盘上的历史库|最好|随机读最贵；尽量用普通索引，并把 Change Buffer 开大|

一个真实的案例：某个业务库插入量很大，有人把一个普通索引改成了唯一索引，第二天 Buffer Pool 命中率从 99% 掉到 75%，更新全部堵住。所以业务能保证不重复时，二级索引优先用普通索引；业务要求数据库来保证唯一时，正确性优先，仍要建唯一索引，具体取舍见[《MySQL索引》](3%20MySQL索引)。

|参数|作用|取值|
|---|---|---|
|`innodb_change_buffer_max_size`|Change Buffer 最多占 Buffer Pool 的百分比，可动态修改|默认 25，最大 50|
|`innodb_change_buffering`|缓冲哪些操作|`inserts`、`deletes`（标记删除）、`purges`（真正删除）、`changes`（inserts + deletes）、`all`、`none`，默认 `all`|

监控看 `show engine innodb status` 的 INSERT BUFFER AND ADAPTIVE HASH INDEX 一段：`merges` 是合并的次数，也就是实际读页的次数；`merged recs` 是合并的记录条数。两者之比是 1:3 时，说明对二级索引页的随机读减少了约 2/3。

8.4 起 `innodb_change_buffering` 默认改为 `none`，默认不再缓冲二级索引的修改，要用得显式打开。

### 4.5 自适应哈希索引

**InnoDB 发现某个索引页总被同一种等值条件反复访问，就在内存里为它自动建哈希索引，把 B+ 树逐层查找变成一次哈希查找；它只能加速等值查询，由引擎自己建、自己用，DBA 只能开关。**

B+ 树查一行要从根走到叶子，一般 3～4 次页访问；哈希查找一次就到。InnoDB 监控各索引页上的查询，满足下面三个条件就为这个页建**自适应哈希索引**（Adaptive Hash Index，AHI），基于 Buffer Pool 里已有的 B+ 树页建，不需要对整张表建：

|条件|说明|例子|
|---|---|---|
|**访问模式相同**|对这个页的连续访问用的是同一种查询条件|联合索引 `(a, b)` 上交替执行 `where a=?` 和 `where a=? and b=?`，就不会建|
|**这种模式访问了 100 次**|—|`where ID=10` 这类主键等值查询反复执行|
|**这个页被这种模式访问了 N 次**|N = 页中记录数 / 16|—|

范围查询用不上它。`show engine innodb status` 的同一段里有 `hash searches/s` 和 `non-hash searches/s`，前者是走哈希的查找，后者是范围查找等走不了哈希的查找，两者之比能粗略看出 AHI 帮了多少忙。帮不上忙时可以用 `innodb_adaptive_hash_index` 关掉。

8.4 起 `innodb_adaptive_hash_index` 默认改为 OFF，要用得显式打开。

### 4.6 Log Buffer

**redo 记录先写进 Log Buffer，再按时机顺序写进 redo 文件；它不在 Buffer Pool 里，大小由 `innodb_log_buffer_size` 决定，只要能装下每秒产生的 redo 就够用。**

`update T set k=k+1 where ID=10` 改完内存页后产生的 redo，先放在 Log Buffer 里，由 Master Thread 每秒刷一次（见 5.2），事务提交时刷到哪一步由 `innodb_flush_log_at_trx_commit` 决定，见[《MySQL日志》](2%20MySQL日志)。

8.0 起 `innodb_log_buffer_size` 可以动态调整，默认 16MiB；8.4 把默认值改为 64MiB。

## 5 InnoDB 后台线程

**后台线程把用户线程不该等的工作异步做掉：Master Thread 负责周期性调度，IO Thread 处理异步读写的回调，Purge Thread 回收不再需要的旧版本，Page Cleaner Thread 刷脏页。**

### 5.1 四类后台线程

**最初所有后台工作都在 Master Thread 一个线程里做，写入压力大时它忙不过来，还会阻塞用户线程；后来 purge 和刷脏页先后拆给了独立的线程，Master Thread 只保留调度和少量周期任务。**

|线程|职责|相关参数|怎么观察|
|---|---|---|---|
|**Master Thread**|核心调度线程：周期性地刷 Log Buffer、合并 Change Buffer，并按脏页比例触发刷脏（见 5.2）|`innodb_io_capacity`，决定每批合并、刷新多少页|`show engine innodb status` 的 BACKGROUND THREAD 段，`srv_master_thread loops` 后面的 1_second、sleeps、10_second 次数|
|**IO Thread**|InnoDB 大量使用异步 IO（AIO），IO Thread 负责这些读写请求的回调；分读线程、写线程，另有一个 insert buffer 线程和一个 log 线程|`innodb_read_io_threads`、`innodb_write_io_threads`，各 4 个|FILE I/O 段：thread 0 是 insert buffer thread，1 是 log thread，之后是读线程和写线程，读线程的编号总比写线程小|
|**Purge Thread**|事务提交后，被标记删除的记录和不再需要的 undo 页要回收；purge 确认已经没有读视图需要这些旧版本，才真正删除（见[《MySQL日志》](2%20MySQL日志)）|`innodb_purge_threads`|—|
|**Page Cleaner Thread**|按 Flush 链表把脏页刷回磁盘，并保证 LRU 尾部有足够的空闲页可用，不让用户线程自己去刷|`innodb_page_cleaners`；`innodb_lru_scan_depth`（LRU 尾部要保留多少可用页，默认 1024）|`show engine innodb status` 的 `Modified db pages` 是当前脏页数|

**异步 IO 为什么快？** 同步 IO 每发一个请求都要等它结束；AIO 可以连续发出多个请求，全部发完再等结果，还能把相邻的请求合并。例如要读 (8,6)、(8,7)、(8,8) 三个连续的 16KB 页，同步 IO 要读 3 次，AIO 发现它们连续，合成一次从 (8,6) 开始读 48KB。预读和刷脏页都通过 AIO 完成。Linux 上的原生 AIO 由 `innodb_use_native_aio` 控制，需要 libaio 库。

一条 `delete from T where ID=10` 提交以后，后台线程各做了什么：

|谁|做什么|
|---|---|
|**用户线程**|找到 ID=10，在聚簇索引记录上打删除标记；`k=10` 的二级索引记录也打删除标记，它的页不在内存时，这次标记删除先记进 Change Buffer；写 redo，提交|
|**Master Thread**|每秒把这次的 redo 从 Log Buffer 刷到 redo 文件（如果提交时还没刷）；后台合并 Change Buffer 时，把那条标记删除应用到 `k` 索引页上|
|**Purge Thread**|确认已经没有事务需要读 ID=10 的旧版本后，把两条记录真正删掉，回收对应的 undo 页|
|**Page Cleaner Thread**|改过的页都成了脏页，按 Flush 链表把它们写回 `T.ibd`|
|**IO Thread**|处理上面这些读页、写页请求的回调|

8.4 起这几个参数的默认值都改了：`innodb_read_io_threads` 为逻辑 CPU 数的一半、至少 4；`innodb_purge_threads` 在逻辑 CPU 不超过 16 时为 1，否则为 4；`innodb_page_cleaners` 等于 `innodb_buffer_pool_instances`。8.0 里这三个参数的默认值都是 4。

### 5.2 Master Thread 的周期任务

**Master Thread 是一个靠 sleep 驱动的循环，大约每秒做一组任务、每 10 秒做一组任务；每批处理多少页按 `innodb_io_capacity` 换算，所以这个参数要设成磁盘真实的 IO 能力。**

|周期|任务|条件|
|---|---|---|
|**每秒**|把 Log Buffer 刷到 redo 文件|总是做，即使事务还没提交；所以再大的事务，提交时要刷的 redo 也不多，提交很快|
|**每秒**|合并一批 Change Buffer，数量为 `innodb_io_capacity` 的 5%|最近一秒的 IO 不多时|
|**每秒**|刷一批脏页，数量为 `innodb_io_capacity`|脏页比例超过 `innodb_max_dirty_pages_pct` 时；没超过但开了自适应刷新（`innodb_adaptive_flushing`），就按产生 redo 的速度算出该刷多少|
|**每 10 秒**|刷一批脏页、合并一批 Change Buffer、刷 Log Buffer|总是做|
|**每 10 秒**|full purge：回收不再需要的 undo 页|总是做；有了 Purge Thread 之后交给它|
|**空闲时**|进入后台循环：做 purge、合并 Change Buffer，再把脏页刷到阈值以下，然后挂起等待|没有用户活动时|

刷脏页的工作有了 Page Cleaner Thread 之后交给它，Master Thread 只按上面的规则触发。主循环靠 sleep 实现，“每秒”只是大概的频率：负载大时它不一定睡满 1 秒，`srv_master_thread loops` 和 `sleeps` 两个计数的差值就能反映负载。

`innodb_io_capacity` 表示磁盘每秒能做多少次 IO，默认 200，只相当于一块机械盘的能力，用 SSD 时要调到和磁盘 IOPS 相当；脏页比例阈值 `innodb_max_dirty_pages_pct` 在 5.x 默认 75。刷脏的触发条件和速度算法见[《MySQL日志》](2%20MySQL日志)。

关闭实例时，后台工作做到哪一步由 `innodb_fast_shutdown` 决定：

|取值|关闭时做什么|代价|
|---|---|---|
|**0**|做完 full purge 和 Change Buffer 合并，并把所有脏页刷回磁盘|可能要几个小时；升级 InnoDB 前必须用这个值关库|
|**1（默认）**|不做 full purge 和合并，但脏页仍全部刷回磁盘|—|
|**2**|都不做，只把日志写进日志文件|不丢事务，但下次启动要做崩溃恢复|

8.0 起 `innodb_max_dirty_pages_pct` 默认改为 90，`innodb_max_dirty_pages_pct_lwm` 默认 10（脏页超过 10% 就开始预刷）；8.4 起 `innodb_io_capacity` 默认改为 10000。

## 6 InnoDB 磁盘结构

**InnoDB 在磁盘上按表空间 → 段 → 区 → 页 → 行组织数据：表空间是文件，段对应一棵 B+ 树的叶子层或非叶子层，区是 1MB 的连续空间，页是 16KB 的读写单位，行按行格式紧凑地排在页里。**

### 6.1 文件清单

**MySQL 的文件分两类：Server 层的参数文件、表结构文件和各种日志，以及 InnoDB 自己的表空间和 redo 文件；改参数要分清动态和静态，`set global` 改的值不会写回参数文件。**

|文件|归谁|存什么|例子|
|---|---|---|---|
|**参数文件** `my.cnf`|Server 层|启动参数：数据目录、各内存区大小等|按 `/etc/my.cnf`、`/etc/mysql/my.cnf`、`/usr/local/mysql/etc/my.cnf`、`~/.my.cnf` 的顺序读，同一参数以最后读到的为准|
|**表结构定义** `.frm`|Server 层|每张表、每个视图的结构，不管用什么引擎|`T.frm`|
|**错误日志**|Server 层|启动、运行、关闭过程的信息，不只有错误|`主机名.err`，排障先看它|
|**慢查询日志、查询日志**|Server 层|执行时间超过 `long_query_time` 的语句；收到的所有请求|见[《MySQL查询优化》](6%20MySQL查询优化)|
|**binlog**|Server 层|所有更改数据的操作|见[《MySQL日志》](2%20MySQL日志)|
|**socket、pid 文件**|Server 层|本机连接用的套接字；实例的进程号|`/tmp/mysql.sock`、`主机名.pid`|
|**系统表空间** `ibdata1`|InnoDB|InnoDB 的数据字典、Change Buffer、doublewrite、undo，以及没开独立表空间的表|`innodb_data_file_path` 配置，可以由多个文件组成，例如 `ibdata1:2000M;ibdata2:2000M:autoextend`|
|**独立表空间** `.ibd`|InnoDB|一张表的数据、索引和 Insert Buffer Bitmap 页|`T.ibd`，`ID=10` 就在这里|
|**redo 文件** `ib_logfile0`、`ib_logfile1`|InnoDB|redo log，一组文件循环写|见[《MySQL日志》](2%20MySQL日志)|

**独立表空间**由 `innodb_file_per_table` 控制，默认开启，建议任何时候都开：关着时表数据放在 `ibdata1` 里，`drop table` 也不会回收空间；开着时每张表一个 `.ibd`，`drop table` 直接删文件。开了独立表空间，`ibdata1` 也还会变大，因为 undo 等信息仍然放在里面：一个改了 284 万行却没提交的 `update`，能把 `ibdata1` 从 58MB 撑到 114MB，回滚以后也不会缩回去。`delete` 同样不会让 `.ibd` 变小，只是把空间标成可复用，回收空间要重建表，见[《MySQL索引》](3%20MySQL索引)。

**参数**是键值对，用 `show variables like 'innodb_buffer_pool_size'` 查看，读取顺序用 `mysql --help | grep my.cnf` 查看。没有参数文件时，MySQL 按编译时的默认值启动。

|参数类型|能不能在线改|例子|
|---|---|---|
|**静态参数**|不能，只读|`set global datadir=...` 报 ERROR 1238|
|**动态参数，`set global`**|能，对之后新建的会话生效，已有会话不变|把全局 `read_buffer_size` 改成 1MB，当前会话里仍是原值|
|**动态参数，`set session`**|能，只影响当前会话|`autocommit` 只能按会话改|

不管哪种修改都只在这次实例运行期间有效，实例不会改写参数文件；想重启后还生效，必须自己改 `my.cnf`。

8.0 起文件布局变化很大：`.frm` 被淘汰，表结构存进事务型数据字典，mysql 系统表和数据字典表合并到数据目录下的单个 `mysql.ibd`，每个 InnoDB 表空间文件还带一份 JSON 格式的序列化元数据（SDI），可以用 `ibd2sdi` 提取；初始化实例时默认建两个 undo 表空间，undo 不再放系统表空间；8.0.20 起 doublewrite 移到单独的 doublewrite 文件；8.0.30 起 redo 改为数据目录下 `#innodb_redo` 目录里的 32 个文件，总容量由 `innodb_redo_log_capacity` 设置，可以在线调整。

### 6.2 表空间、段、区、页

**一张表的 `.ibd` 里，每个索引占两个段（叶子段和非叶子段），段按区（1MB，64 个页）申请空间；但每个段先用 32 个零散的碎片页，用完才整区申请，所以小表很省空间。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 560" width="900" height="560" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="559" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="20" y="32" font-size="14" fill="#1f2937" text-anchor="start" font-weight="bold">T.ibd 的逻辑结构与其中一个 16KB 数据页</text>
<rect x="20" y="50" width="420" height="490" rx="8" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="34" y="72" font-size="13" fill="#374151" text-anchor="start" font-weight="bold">表空间：T.ibd</text>
<text x="34" y="92" font-size="11" fill="#6b7280" text-anchor="start">独立表空间；数据字典、Change Buffer 等在系统表空间 ibdata1</text>
<rect x="36" y="104" width="388" height="420" rx="8" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="50" y="126" font-size="12.5" fill="#1e3a8a" text-anchor="start" font-weight="bold">段：主键索引的叶子段</text>
<text x="50" y="145" font-size="11" fill="#4b5563" text-anchor="start">另有非叶子段；索引 k 再占两个段；每段先用 32 个碎片页</text>
<rect x="52" y="158" width="356" height="350" rx="8" fill="#ecfdf5" stroke="#059669" stroke-width="1.2"/>
<text x="66" y="180" font-size="12.5" fill="#065f46" text-anchor="start" font-weight="bold">区：1MB = 64 个连续的 16KB 页</text>
<rect x="72" y="192" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="112" y="192" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="152" y="192" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="192" y="192" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="232" y="192" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="272" y="192" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="312" y="192" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="352" y="192" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="72" y="228" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="112" y="228" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="152" y="228" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="192" y="228" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="232" y="228" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="272" y="228" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="312" y="228" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="352" y="228" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="72" y="264" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="112" y="264" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="152" y="264" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="192" y="264" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="232" y="264" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="272" y="264" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="312" y="264" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="352" y="264" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="72" y="300" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="112" y="300" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="152" y="300" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="192" y="300" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="232" y="300" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="272" y="300" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="312" y="300" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="352" y="300" width="34" height="30" rx="3" fill="#fde68a" stroke="#d97706" stroke-width="1.5"/>
<rect x="72" y="336" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="112" y="336" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="152" y="336" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="192" y="336" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="232" y="336" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="272" y="336" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="312" y="336" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="352" y="336" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="72" y="372" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="112" y="372" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="152" y="372" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="192" y="372" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="232" y="372" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="272" y="372" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="312" y="372" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="352" y="372" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="72" y="408" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="112" y="408" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="152" y="408" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="192" y="408" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="232" y="408" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="272" y="408" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="312" y="408" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="352" y="408" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="72" y="444" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="112" y="444" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="152" y="444" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="192" y="444" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="232" y="444" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="272" y="444" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="312" y="444" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<rect x="352" y="444" width="34" height="30" rx="3" fill="#ffffff" stroke="#6ee7b7"/>
<text x="66" y="497" font-size="11.5" fill="#374151" text-anchor="start">页：读写磁盘的最小单位；ID=10 在高亮的叶子页里</text>
<line x1="386" y1="300" x2="500" y2="84" stroke="#d97706" stroke-width="1" stroke-dasharray="4 3"/>
<line x1="386" y1="330" x2="500" y2="492" stroke="#d97706" stroke-width="1" stroke-dasharray="4 3"/>
<text x="645" y="72" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">数据页（16KB）</text>
<rect x="500" y="84" width="290" height="30" fill="#e5e7eb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="512" y="103.5" font-size="12" fill="#374151" text-anchor="start">File Header：页号、前后页、LSN、类型</text>
<text x="800" y="103.0" font-size="11" fill="#6b7280" text-anchor="start">38 字节</text>
<rect x="500" y="114" width="290" height="30" fill="#e5e7eb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="512" y="133.5" font-size="12" fill="#374151" text-anchor="start">Page Header：槽数、记录数、层级</text>
<text x="800" y="133.0" font-size="11" fill="#6b7280" text-anchor="start">56 字节</text>
<rect x="500" y="144" width="290" height="28" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2"/>
<text x="512" y="162.5" font-size="12" fill="#374151" text-anchor="start">Infimum + Supremum（虚拟记录）</text>
<text x="800" y="162.0" font-size="11" fill="#6b7280" text-anchor="start">26 字节</text>
<rect x="500" y="172" width="290" height="150" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="512" y="192" font-size="12" fill="#374151" text-anchor="start">User Records：行记录</text>
<text x="800" y="251" font-size="11" fill="#6b7280" text-anchor="start">可变</text>
<rect x="512" y="206" width="46" height="24" rx="4" fill="#ffffff" stroke="#2563eb" stroke-width="1.5"/>
<text x="535" y="222" font-size="10.5" fill="#1f2937" text-anchor="middle">ID=8</text>
<line x1="558" y1="218" x2="568" y2="218" stroke="#6b7280" stroke-width="1.2" marker-end="url(#e-gray)"/>
<rect x="568" y="206" width="46" height="24" rx="4" fill="#ffffff" stroke="#9ca3af"/>
<text x="591" y="222" font-size="10.5" fill="#1f2937" text-anchor="middle">ID=9</text>
<line x1="614" y1="218" x2="624" y2="218" stroke="#6b7280" stroke-width="1.2" marker-end="url(#e-gray)"/>
<rect x="624" y="206" width="46" height="24" rx="4" fill="#fde68a" stroke="#d97706" stroke-width="1.5"/>
<text x="647" y="222" font-size="10.5" fill="#1f2937" text-anchor="middle">ID=10</text>
<line x1="670" y1="218" x2="680" y2="218" stroke="#6b7280" stroke-width="1.2" marker-end="url(#e-gray)"/>
<rect x="680" y="206" width="46" height="24" rx="4" fill="#ffffff" stroke="#9ca3af"/>
<text x="703" y="222" font-size="10.5" fill="#1f2937" text-anchor="middle">ID=11</text>
<line x1="726" y1="218" x2="736" y2="218" stroke="#6b7280" stroke-width="1.2" marker-end="url(#e-gray)"/>
<rect x="736" y="206" width="46" height="24" rx="4" fill="#ffffff" stroke="#2563eb" stroke-width="1.5"/>
<text x="759" y="222" font-size="10.5" fill="#1f2937" text-anchor="middle">ID=12</text>
<text x="535" y="244" font-size="9.5" fill="#1e3a8a" text-anchor="middle">n_owned=4</text>
<text x="759" y="244" font-size="9.5" fill="#1e3a8a" text-anchor="middle">n_owned=4</text>
<text x="512" y="272" font-size="11" fill="#4b5563" text-anchor="start">next_record 把记录按主键串成单链表</text>
<text x="512" y="292" font-size="11" fill="#4b5563" text-anchor="start">每组最后一条记录的 n_owned 是组内条数</text>
<text x="512" y="312" font-size="11" fill="#4b5563" text-anchor="start">删除只打标记，空间进可重用链表</text>
<rect x="500" y="322" width="290" height="56" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="5 3"/>
<text x="800" y="354.0" font-size="11" fill="#6b7280" text-anchor="start">可变</text>
<text x="512" y="346" font-size="12" fill="#374151" text-anchor="start">Free Space：空闲空间</text>
<text x="512" y="366" font-size="10.5" fill="#6b7280" text-anchor="start">记录从上往下堆，页目录从页尾往前长</text>
<rect x="500" y="378" width="290" height="86" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="512" y="396" font-size="11.5" fill="#1e3a8a" text-anchor="start">Page Directory：每组一个槽，槽按主键有序</text>
<text x="800" y="425" font-size="11" fill="#6b7280" text-anchor="start">每槽 2 字节</text>
<rect x="512" y="406" width="44" height="22" rx="3" fill="#ffffff" stroke="#93c5fd" stroke-width="1"/>
<text x="534" y="421" font-size="10.5" fill="#1e3a8a" text-anchor="middle">…</text>
<rect x="562" y="406" width="52" height="22" rx="3" fill="#ffffff" stroke="#93c5fd" stroke-width="1"/>
<text x="588" y="421" font-size="10.5" fill="#1e3a8a" text-anchor="middle">槽→12</text>
<rect x="620" y="406" width="52" height="22" rx="3" fill="#ffffff" stroke="#2563eb" stroke-width="1.5"/>
<text x="646" y="421" font-size="10.5" fill="#1e3a8a" text-anchor="middle">槽→8</text>
<rect x="678" y="406" width="52" height="22" rx="3" fill="#ffffff" stroke="#93c5fd" stroke-width="1"/>
<text x="704" y="421" font-size="10.5" fill="#1e3a8a" text-anchor="middle">槽→4</text>
<rect x="736" y="406" width="52" height="22" rx="3" fill="#ffffff" stroke="#93c5fd" stroke-width="1"/>
<text x="762" y="421" font-size="10.5" fill="#1e3a8a" text-anchor="middle">槽→Inf</text>
<path d="M646,428 L646,438 L490,438 L490,218 L510,218" fill="none" stroke="#2563eb" stroke-width="1.3" marker-end="url(#e-blue)"/>
<text x="512" y="456" font-size="11" fill="#1e3a8a" text-anchor="start">二分：8 &lt; 10 ≤ 12 → 从 ID=8 沿链表走到 10</text>
<rect x="500" y="464" width="290" height="28" fill="#e5e7eb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="512" y="482.5" font-size="12" fill="#374151" text-anchor="start">File Trailer：checksum + LSN 低 4 字节</text>
<text x="800" y="482.0" font-size="11" fill="#6b7280" text-anchor="start">8 字节</text>
<text x="645" y="520" font-size="11.5" fill="#374151" text-anchor="middle">B+ 树把查询带到页，页内靠页目录二分 + 链表遍历找到行</text>
</svg>


|层|是什么|大小|T 表里的例子|
|---|---|---|---|
|**表空间**（tablespace）|一个或一组文件|随数据增长|`T.ibd`；没开独立表空间时，T 的数据在 `ibdata1` 里|
|**段**（segment）|一棵 B+ 树的叶子节点组成一个段（数据段），非叶子节点组成另一个段（索引段）；另有存 undo 的回滚段|由引擎自动管理，DBA 不能也不需要干预|主键索引占一个叶子段、一个非叶子段，索引 `k` 再占两个|
|**区**（extent）|一段连续的页|1MB，页为 16KB 时是 64 个页；为了保证连续，一次向磁盘申请 4～5 个区|T 的数据多了以后，叶子段按区整块分配|
|**页**（page，也叫块）|InnoDB 管理磁盘的最小单位|默认 16KB|`ID=10` 所在的主键叶子页|
|**行**（row）|一条记录|由行格式决定，见 6.4|`ID=10` 这一行|

常见的页类型有：数据页（B-tree Node，聚簇索引和二级索引的节点都是它）、undo 页、系统页、事务数据页、Insert Buffer Bitmap 页、Insert Buffer 空闲列表页、存放溢出数据的 BLOB 页。

**碎片页让小表很省空间。** 一个用宽行做的实验（每页只放得下 2 行），能看清 `.ibd` 怎么长大：

|阶段|`.ibd` 大小|页的情况|
|---|---|---|
|**刚建表**|96KB，6 个页|page 0 是 File Space Header，1 是 Insert Buffer Bitmap，2 是 File Segment inode，3 是 B+ 树的根页（此时也是唯一的叶子页），另有 2 个新分配的空页|
|**插入第 3 行**|—|根页放不下，B+ 树分裂：page 3 的层级从 0 变成 1，成为非叶子的根页，页号不变；新的叶子是 page 4、5|
|**叶子段用完 32 个碎片页**|576KB|1 个非叶子页加 32 个叶子页|
|**再插一行**|2MB|碎片页用完，开始按区（64 个连续页）整块申请|

根页分裂时页号不变，所以一棵 B+ 树的根页位置建好就固定了，查询总能从同一个页开始往下找。

### 6.3 页为什么是 16KB

**页是 InnoDB 读写磁盘的最小单位，读一行也要把整页读进来；页的大小决定了 B+ 树每层能分出多少叉。16KB 的页让整数主键的非叶子页能放约 1200 个子页指针，三层 B+ 树就能装下上千万到上亿行。**

页大小是一个取舍：

|页更小|页更大|
|---|---|
|一个非叶子页放的子页指针少，树更高，查一行要访问更多层|一个非叶子页能指向更多子页，树更矮|
|读一行时顺带读进来的无关数据少|读一行要搬运更多字节，同一页里的冷数据也跟着占 Buffer Pool|

页大小用 `innodb_page_size` 设置，可以是 4K、8K、16K，只能在初始化实例时指定，之后所有表都用这个大小，不能再改，要改只能导出数据、导入新实例。一页最多能放 16KB / 2 − 200 = 7992 行，这是硬上限。

**为什么三层 B+ 树能装这么多行？** 按页装满估算（页的可用空间约 16KB 减去页头页尾）：

|表|非叶子页的扇出|一个叶子页放几行|两层|三层|四层|
|---|---|---|---|---|---|
|**T**（int 主键，每行约 31 字节，算法见 6.4）|约 1200（每个指针记录 = 4 字节主键 + 4 字节页号 + 5 字节记录头）|约 500|约 60 万|约 7 亿|—|
|**宽表**（bigint 主键，每行约 1KB）|约 940（8 + 4 + 5 = 17 字节一个指针）|约 15|约 1.4 万|约 1300 万|约 125 亿|

这是装满时的上限；页分裂后页常常只有一半满，实际能装的行数要打折扣。树高 3 意味着查一行最多访问 3 个页，根页和上层页访问最频繁，基本常驻 Buffer Pool，真正要读盘的通常只有叶子页。B+ 树本身的结构和页分裂见[《MySQL索引》](3%20MySQL索引)。

**页比磁盘扇区大，所以会“写一半”。** 一个 16KB 的页要写很多个 512 字节的扇区，写到一半掉电，磁盘上就是一个前 4KB 新、后 12KB 旧的坏页。页尾的 File Trailer 用来发现这种坏页（见 6.6），修复它靠 doublewrite，见[《MySQL日志》](2%20MySQL日志)。

### 6.4 行格式

**InnoDB 的一行由“额外信息 + 隐藏列 + 列数据”组成：Compact 用变长字段长度列表和 NULL 标志位省掉空值和变长列的浪费，Dynamic 在此基础上把放不下的长列整列移出页外。**

|行格式|所属文件格式|特点|大字段溢出时数据页里留什么|
|---|---|---|---|
|**Redundant**|Antelope|最老的格式，为兼容保留；每一列都记偏移，`CHAR` 列是 NULL 也占满空间|前 768 字节加一个指针|
|**Compact**|Antelope|为一页放更多行而设计，NULL 不占数据空间|前 768 字节加一个 20 字节的指针|
|**Dynamic**|Barracuda|Compact 的改进：只有整行放不下时，才挑最长的列整列移到页外|只留 20 字节指针|
|**Compressed**|Barracuda|在 Dynamic 的基础上用 zlib 压缩行数据，对 BLOB、TEXT、长 VARCHAR 很有效|只留 20 字节指针|

建表时用 `ROW_FORMAT=...` 指定，`show table status like 'T'` 的 `Row_format` 列能看到当前用的是哪种。Compact 和 Dynamic 的行内结构相同，区别只在溢出方式（见 6.5）。以 T 里 `ID=10, k=10, name='abc'` 这一行为例，Compact / Dynamic 格式下它在聚簇索引叶子页里这样存：

|部分|大小|内容|`ID=10` 这一行|
|---|---|---|---|
|**变长字段长度列表**|每个非 NULL 的变长列 1～2 字节，按列的逆序存|变长列的实际长度|`name` 长 3，占 1 字节|
|**NULL 标志位**|每个可为 NULL 的列 1 位，凑整到字节；所有列都是 NOT NULL 时没有这部分|哪些列是 NULL|只有 `name` 可为 NULL，占 1 字节|
|**记录头信息**|固定 5 字节|删除标记、页内下一条记录的位置等，见下表|5 字节|
|**主键列**|列本身的长度|—|`ID`：4 字节|
|**`DB_TRX_ID`**|6 字节|最后一次修改这一行的事务 ID|6 字节|
|**`DB_ROLL_PTR`**|7 字节|回滚指针，指向 undo 里这一行的上一个版本|7 字节|
|**其余列**|列本身的长度，NULL 不占空间|—|`k`：4 字节；`name`：3 字节|
|**合计**|—|—|31 字节|

表没有主键时，InnoDB 先找建表语句里第一个定义的非空唯一索引当主键；一个也没有，就自动加一个 6 字节的隐藏列 `DB_ROW_ID` 当主键。`DB_TRX_ID` 和 `DB_ROLL_PTR` 把同一行的各个版本串成版本链，MVCC 怎么用它们判断可见性见[《MySQL事务》](4%20MySQL事务)。

记录头里最常用的字段：

|字段|位数|作用|例子|
|---|---|---|---|
|`deleted_flag`|1|这一行是否已被删除；`delete` 只打这个标记，空间由 purge 回收|`delete from T where ID=10` 提交后这一位是 1，purge 之前记录还在页里|
|`n_owned`|4|这条记录“管”着几条记录，用于页目录（见 6.6）|每组最后一条记录的 `n_owned` 是组内记录数，其余为 0|
|`heap_no`|13|记录在页内堆里的序号，0 和 1 留给 Infimum、Supremum|页里第一条用户记录是 2|
|`record_type`|3|0 普通记录，1 B+ 树非叶子层的指针记录，2 Infimum，3 Supremum|`ID=10` 在叶子页里是 0|
|`next_record`|16|页内下一条记录的相对位置，页里的记录靠它按主键顺序串成单链表|`ID=10` 指向主键顺序的下一条|

另外两条和行格式有关的规则：

- **多字节字符集下 `CHAR` 也是变长的。** `CHAR(N)` 的 N 是字符数，utf8mb4 下一个字符占 1～4 字节，所以 InnoDB 把它当变长列存，长度也记进变长字段长度列表；只有 latin1 这种单字节字符集下，`CHAR` 才真正定长。8.0 起默认字符集从 latin1 改为 utf8mb4。
- **一行最多 65535 字节。** 除 BLOB、TEXT 外，一行里所有列加起来不能超过 65535 字节，超了报 `ERROR 1118 Row size too large`。`VARCHAR(N)` 的 N 是字符数，限制却按字节算：latin1 下单列 `VARCHAR` 最大能建到 65532（扣掉长度前缀等开销），utf8mb4 下每个字符最多 4 字节，N 最多约 16383；三个 `VARCHAR(22000)` 的 latin1 列合计 66000 字节，同样建不了。

### 6.5 行溢出

**B+ 树的一页至少要放两行，否则就退化成了链表；所以一行大到一页放不下两行时，InnoDB 把长列的数据挪到单独的溢出页（BLOB 页），数据页里只留前缀或一个指针。**

下面是 Compact 格式、latin1 单列表的实验：

|表|插入|结果|
|---|---|---|
|`a varchar(65532)`|1 行，65532 个字符|1 个数据页加 4 个溢出页；数据页里只留这一列的前 768 字节，后面跟一个 20 字节的指针（表空间号、页号、页内偏移、溢出部分长度 64764）|
|`a varchar(9000)`|2 行|一页放不下两行，两行都溢出，出现 2 个溢出页|
|`a varchar(8098)`|2 行|两行都还在数据页里：单列 latin1 时，8098 正好是溢出的临界长度|
|`a blob`|4 行，每行 8000 字节|全在数据页里（1 个根页加 3 个叶子页）：TEXT、BLOB 也不一定溢出，一页放得下两行就不溢出|

Dynamic 和 Compressed 溢出时整列移出，数据页里只留 20 字节指针，同一页能放下更多行。T 的 `name` 最长 16 个字符，一行才几十字节，永远不会溢出；溢出只发生在大 VARCHAR、TEXT、BLOB 上。溢出的列要额外读溢出页，`select *` 带上大字段会多出很多 IO，只查需要的列能省掉这部分读。

### 6.6 数据页结构

**一个 16KB 的数据页分 7 部分：头尾是固定大小的 File Header、Page Header 和 File Trailer，中间是按主键串成链表的行记录和一组稀疏的页目录；B+ 树只能把查询带到页，页内靠页目录二分加链表遍历找到具体的行。**

|部分|大小|作用|重点字段|
|---|---|---|---|
|**File Header**|38 字节|所有类型的页都有的通用信息|`FIL_PAGE_OFFSET`（页号）、`FIL_PAGE_PREV` 和 `FIL_PAGE_NEXT`（前一页、后一页，叶子页靠它们连成双向链表）、`FIL_PAGE_LSN`（最后一次修改时的日志序列号）、`FIL_PAGE_TYPE`（0x45BF 表示数据页）、checksum|
|**Page Header**|56 字节|数据页自己的状态|`PAGE_N_DIR_SLOTS`（槽数）、`PAGE_N_RECS`（用户记录数）、`PAGE_LEVEL`（在树里的层，叶子是 0）、`PAGE_INDEX_ID`（属于哪个索引）、`PAGE_GARBAGE`（已删除记录占的字节数）、`PAGE_LAST_INSERT` 和 `PAGE_DIRECTION`（最后插入的位置和方向）|
|**Infimum + Supremum**|26 字节（Compact）|两条虚拟记录，分别比页里任何主键都小、都大；页创建时建立，永远不删|页内记录链表的头和尾|
|**User Records**|可变|真正的行记录，按插入顺序堆放，靠 `next_record` 按主键顺序串成单链表；删除的记录空间进可重用链表|`ID=10` 这一行|
|**Free Space**|可变|还没用的空间；记录从上往下堆，页目录从页尾往前长|—|
|**Page Directory**|可变，每槽 2 字节|稀疏目录：记录每 4～8 条分一组，每组一个槽，槽指向组里最后一条记录，按主键有序，从页尾往前存|二分查找的对象|
|**File Trailer**|8 字节|前 4 字节是 checksum，后 4 字节等于 `FIL_PAGE_LSN` 的低 4 字节|读页时和 File Header 比对，判断这个页有没有写完整|

**在页里找 `ID=10`。** 假设这个叶子页按顺序插入了 ID=1～100，页目录有 26 个槽：Infimum 自己一组，之后每 4 条一组，槽分别指向 ID=4、8、12……96，最后一组归 Supremum 管（它的 `n_owned` 是 5）。

|步骤|做什么|
|---|---|
|**1 槽上二分**|槽按主键有序，对 26 个槽二分，发现 ID=8 的槽 < 10 ≤ ID=12 的槽|
|**2 沿链表走**|从 ID=8 这条记录出发，沿 `next_record` 走到 9，再走到 10，找到|

页目录是稀疏的，一条记录一个槽太费空间，每组 4～8 条、二分后最多再走几步就够了；插入、删除让一组超过 8 条或太少时，槽会分裂或重新平衡。这一步在内存里完成，代价很小，所以分析查询代价时通常只数 B+ 树访问了几个页。范围查询和全表扫描则是在页内沿 `next_record` 走，走到页尾再通过 File Header 里的 `FIL_PAGE_NEXT` 进入下一页。

**File Trailer 怎么发现坏页？** 页写回磁盘时，头部的 LSN 和尾部的 LSN 低 4 字节相同、checksum 对得上；写到一半掉电，头尾就对不上。InnoDB 每次从磁盘读页都做这项检查。

## 参考资料

1. 林晓斌，[《MySQL 实战 45 讲》](https://time.geekbang.org/column/intro/100020801)：《01 | 基础架构：一条SQL查询语句是如何执行的？》、《04 | 深入浅出索引（上）》、《09 | 普通索引和唯一索引，应该怎么选择？》、《12 | 为什么我的MySQL会“抖”一下？》、《13 | 为什么表数据删掉一半，表文件大小不变？》、《32 | 为什么还有kill不掉的语句？》、《33 | 我查这么多数据，会不会把数据库内存打爆？》、《35 | join语句怎么优化？》、《38 | 都说InnoDB好，那还要不要使用Memory引擎？》、《42 | grant之后要跟着flush privileges吗？》、《直播回顾 | 林晓斌：我的 MySQL 心路历程》
2. JavaGuide，[《数据库知识体系》](https://javaguide.cn/database/)：《MySQL常见面试题总结》、《SQL语句在MySQL中的执行过程》、《MySQL查询缓存详解》
3. [MySQL 官方文档](https://dev.mysql.com/doc/)：8.0 参考手册《What Is New in MySQL 8.0》；8.4 参考手册《What Is New in MySQL 8.4》
4. 姜承尧，《MySQL 技术内幕：InnoDB 存储引擎（第 2 版）》
5. Baron Schwartz、Peter Zaitsev、Vadim Tkachenko，《高性能 MySQL（第 3 版）》
