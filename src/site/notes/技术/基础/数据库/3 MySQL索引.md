---
{"dg-publish":true,"permalink":"/技术/基础/数据库/3 MySQL索引/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 490" width="900" height="490" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="489" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="160" y="16" width="300" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="310" y="41" font-size="14" fill="#1f2937" text-anchor="middle" font-weight="bold">MySQL 索引</text>
<line x1="310" y1="56" x2="310" y2="70" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="20" y="72" width="580" height="56" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="310" y="95" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">1 索引模型</text>
<text x="310" y="116" font-size="11.5" fill="#4b5563" text-anchor="middle">哈希表 · 有序数组 · 搜索树；数据在磁盘上，所以选矮胖的 B+ 树</text>
<line x1="310" y1="128" x2="310" y2="146" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="20" y="148" width="580" height="56" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="310" y="171" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 InnoDB 的 B+ 树索引</text>
<text x="310" y="192" font-size="11.5" fill="#4b5563" text-anchor="middle">页与树高 · 聚簇索引与二级索引 · 回表与覆盖索引</text>
<line x1="111.5" y1="204" x2="111.5" y2="230" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="309.5" y1="204" x2="309.5" y2="230" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="508" y1="204" x2="508" y2="230" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="20" y="232" width="183" height="128" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="111.5" y="256" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">3 索引维护</text>
<text x="111.5" y="276" font-size="11.5" fill="#2563eb" text-anchor="middle">写入时怎么保持有序</text>
<text x="111.5" y="301" font-size="11.5" fill="#4b5563" text-anchor="middle">页分裂 · 页合并</text>
<text x="111.5" y="320" font-size="11.5" fill="#4b5563" text-anchor="middle">删除留下的空洞</text>
<text x="111.5" y="339" font-size="11.5" fill="#4b5563" text-anchor="middle">重建表 · Online DDL</text>
<rect x="218" y="232" width="183" height="128" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="309.5" y="256" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">4 索引的使用</text>
<text x="309.5" y="276" font-size="11.5" fill="#2563eb" text-anchor="middle">查询时怎么少扫、少回表</text>
<text x="309.5" y="301" font-size="11.5" fill="#4b5563" text-anchor="middle">最左前缀 · 索引下推</text>
<text x="309.5" y="320" font-size="11.5" fill="#4b5563" text-anchor="middle">MRR · 用索引免排序</text>
<text x="309.5" y="339" font-size="11.5" fill="#4b5563" text-anchor="middle">跳跃扫描（Skip Scan）</text>
<rect x="416" y="232" width="184" height="128" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="508" y="256" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">5 索引设计</text>
<text x="508" y="276" font-size="11.5" fill="#2563eb" text-anchor="middle">建表时怎么选</text>
<text x="508" y="301" font-size="11.5" fill="#4b5563" text-anchor="middle">主键 · 普通还是唯一</text>
<text x="508" y="320" font-size="11.5" fill="#4b5563" text-anchor="middle">字符串 · 联合索引列序</text>
<text x="508" y="339" font-size="11.5" fill="#4b5563" text-anchor="middle">冗余与不可见索引</text>
<line x1="309.5" y1="360" x2="309.5" y2="390" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<line x1="508" y1="360" x2="508" y2="390" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<text x="409" y="380" font-size="11.5" fill="#b45309" text-anchor="middle">用不上 · 选错了</text>
<rect x="20" y="392" width="580" height="78" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="310" y="416" font-size="13" fill="#92400e" text-anchor="middle" font-weight="bold">6 索引失效与选错索引</text>
<text x="310" y="438" font-size="11.5" fill="#4b5563" text-anchor="middle">写法问题：函数与运算 · 隐式类型转换 · 隐式字符集转换 · 前置 %</text>
<text x="310" y="458" font-size="11.5" fill="#4b5563" text-anchor="middle">优化器问题：回表代价 · 采样估算行数 → analyze table · force index</text>
<line x1="600" y1="100" x2="628" y2="100" stroke="#059669" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#e-green)"/>
<rect x="630" y="72" width="250" height="132" rx="6" fill="#d1fae5" stroke="#059669" stroke-width="1.2"/>
<text x="755" y="96" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">7 哈希索引与全文索引</text>
<text x="755" y="116" font-size="11.5" fill="#059669" text-anchor="middle">B+ 树之外的两类索引</text>
<text x="755" y="142" font-size="11.5" fill="#4b5563" text-anchor="middle">哈希索引：只做等值查找</text>
<text x="755" y="162" font-size="11.5" fill="#4b5563" text-anchor="middle">自适应哈希：InnoDB 自动建</text>
<text x="755" y="182" font-size="11.5" fill="#4b5563" text-anchor="middle">全文索引：倒排索引 · ngram</text>
<rect x="630" y="232" width="250" height="238" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="644" y="256" font-size="13" fill="#8a919e" text-anchor="start" font-weight="bold">相邻笔记里讲的</text>
<text x="644" y="284" font-size="12" fill="#8a919e" text-anchor="start" font-weight="bold">《MySQL体系结构》</text>
<text x="644" y="302" font-size="11.5" fill="#a3a9b4" text-anchor="start">change buffer 机制 · 页与行格式</text>
<text x="644" y="330" font-size="12" fill="#8a919e" text-anchor="start" font-weight="bold">《MySQL查询优化》</text>
<text x="644" y="348" font-size="11.5" fill="#a3a9b4" text-anchor="start">EXPLAIN · order by · join（BKA）</text>
<text x="644" y="376" font-size="12" fill="#8a919e" text-anchor="start" font-weight="bold">《MySQL锁详解》</text>
<text x="644" y="394" font-size="11.5" fill="#a3a9b4" text-anchor="start">MDL · 自增锁 · 间隙锁</text>
<text x="644" y="422" font-size="12" fill="#8a919e" text-anchor="start" font-weight="bold">《MySQL事务》《MySQL日志》</text>
<text x="644" y="440" font-size="11.5" fill="#a3a9b4" text-anchor="start">MVCC · undo 与 purge</text>
</svg>


|章节|说明|
|---|---|
|1 索引模型|哈希表只适合等值查找，有序数组只适合静态数据；索引放在磁盘上，查找代价取决于树高，所以 InnoDB 用矮胖的 B+ 树|
|2 InnoDB 的 B+ 树索引|InnoDB 的表就是一棵按主键排序的 B+ 树；二级索引的叶子只存主键，要取索引里没有的列就得回表，索引包含全部所需列时不用回表|
|3 索引维护|插入可能让页分裂，删除可能让页合并；删除和随机插入留下的空洞不会还给文件系统，回收空间要重建表，5.6 起重建走 Online DDL|
|4 索引的使用|联合索引按最左前缀定位；索引下推在索引里先过滤，MRR 让回表按主键顺序读，联合索引还能省掉排序，8.0.13 起缺最左列时也可能跳跃扫描|
|5 索引设计|主键用短的、趋势递增的整数；业务能保证唯一时优先普通索引；长字符串用前缀、倒序或 hash 列；联合索引先看复用再排列顺序；冗余和不用的索引要删|
|6 索引失效与选错索引|对索引列做函数、类型转换、字符集转换会让树搜索失效；优化器按采样估出的行数和回表代价选索引，估错时用 analyze table、force index 或改写语句纠正|
|7 哈希索引与全文索引|哈希索引只做等值查找，InnoDB 里只有它自动维护的自适应哈希索引；全文索引用倒排索引查“包含某个词”，中文要用 ngram 分词|

## 1 索引模型

**索引是帮助快速查找记录的数据结构，常见的有哈希表、有序数组和搜索树；数据库的索引存在磁盘上，所以 InnoDB 选了又矮又胖的 B+ 树。**

### 1.1 常见的索引模型

**三种模型各有所长：哈希表等值查找最快，有序数组查询好但写入慢，B+ 树兼顾精确查找、范围查询和写入。**

| 索引模型     | 核心原理                | 等值查询              | 范围查询与排序               | 写入特点                     | 适用场景                   |
| -------- | ------------------- | ----------------- | --------------------- | ------------------------ | ---------------------- |
| **哈希索引** | 通过哈希函数将键映射到桶，冲突的键挂成链表        | 平均 O(1)           | 不保留键顺序，无法按键顺序扫描，区间查询只能全部扫一遍       | 插入平均 O(1)，哈希冲突或扩容会增加开销   | 按用户 ID、订单号精确查找；Memcached 这类只做等值查找的 KV 存储         |
| **有序数组** | 按键顺序连续存储索引项         | 二分查找，O(log n)     | 二分定位起点后顺序读取，结果按键有序    | 中间插入或删除最坏 O(n)，递增键可在末尾追加 | 读多写少，或按键递增追加的数据，例如某城市某一年的人口信息        |
| **B+ 树** | 内部节点负责导航，叶子节点按键有序相连 | 从根节点逐层定位，O(log n) | 定位起点后沿叶子节点顺序读取，结果按键有序 | 插入通常只调整目标页，页满时可能触发分裂     | 读写频繁，同时需要精确查找和范围查询的业务表 |

### 1.2 为什么不用二叉树

**二叉树在内存里很好用，放到磁盘上就太高了：每多一层就可能多一次随机读盘，所以数据库用一个节点能指向成百上千个子节点的 N 叉树。**

一次查找要访问的节点数等于树高。以 100 万个键为例，平衡二叉树高约 20；机械硬盘随机读一个数据块约 10 ms，从根走到叶子最坏要读 20 次盘，查一行就要约 200 ms。把一个节点做成一个页，让它指向很多子页，树高就降到 3～4 层。

|结构|特点|做磁盘索引时的表现|
|---|---|---|
|**二叉查找树**|左子树 < 根 < 右子树，中序遍历有序|按顺序插入会退化成一条链表，查找从 O(log n) 变成 O(n)|
|**平衡二叉树（AVL 树）**|任一节点两棵子树的高度差不超过 1|一个节点只存一个键，树高约 log₂n；插入删除要靠左旋、右旋维持平衡，适合内存里的结构|
|**红黑树**|只求大致平衡，插入删除的旋转比 AVL 树少|仍是二叉，树高，磁盘 IO 多；常用于内存结构，如 Java 的 TreeMap|
|**B 树**|多路平衡，每个节点都存键和数据|内部节点也存数据，一页放的键少、扇出小；范围查询要在树上来回做中序遍历|
|**B+ 树**|内部节点只存键和子页指针，数据都在叶子，叶子按顺序双向相连|扇出大、树矮；每次查找都走到叶子，耗时稳定；范围查询找到起点后沿叶子链表顺序读|

B+ 树的 B 指平衡（Balanced），不是二叉（Binary）。它由 B 树演化而来，现在的关系数据库几乎都用 B+ 树做索引。

## 2 InnoDB 的 B+ 树索引

**InnoDB 的每个索引都是一棵 B+ 树：主键索引的叶子存整行，二级索引的叶子存主键值；树一般只有 3～4 层，按索引查一行只需读很少几个页。**

后面各章都在这张用户表上推演，需要时再给它加索引：

```sql
CREATE TABLE users (
  id      BIGINT UNSIGNED  NOT NULL AUTO_INCREMENT,
  name    VARCHAR(32)      NOT NULL,
  age     TINYINT UNSIGNED NOT NULL,
  address VARCHAR(128)     NOT NULL,
  PRIMARY KEY (id),
  INDEX idx_name (name)
) ENGINE=InnoDB;
```

### 2.1 B+ 树长什么样

**B+ 树的内部页只存分隔键和子页指针，负责指路；叶子页保存索引记录，并按键的顺序相连。** 所有叶子都在同一层，这个结构同时支持两种操作：**从根向下找一条记录，沿叶子横向读一段记录。**

假设 `users` 表以 `id` 为主键。下图是一棵简化的主键索引树，每个方框代表一个索引页。为了看清结构，叶子页里只画出 `id`，实际还保存对应的行记录。

```
                         根页
                    [  20  |  40  ]
                    /      |       \
               id < 20  20 ≤ id < 40  id ≥ 40
                 /         |           \
                ▼          ▼            ▼
叶子页 A [5, 10, 15] ⇄ B [20, 25, 35] ⇄ C [40, 45, 50]
```

根页中的 `20` 和 `40` 是**分隔键**。例如，在根页看到 `40`，就知道应该进入 C 页；真正与 `id = 40` 对应的用户记录也存放在 C 页。树变大后，根页与叶子页之间还可以有多层内部页，每一层都进一步缩小查找范围。

#### 一次查询怎么走

|查询|在图中的执行过程|
|---|---|
|**等值查询** `WHERE id = 25`|从根页判断 `25` 落在 `[20, 40)` → 进入 B 页 → 在页内找到 `25` 对应的行。|
|**范围查询** `WHERE id BETWEEN 15 AND 35`|从根页定位到 A 页的 `15` → 沿叶子页链接进入 B 页 → 依次读取 `20、25、35`。整个范围只需从根定位一次。|
|**有序取数** `WHERE id >= 20 ORDER BY id LIMIT 4`|定位到 B 页的 `20` → 顺序读取 `20、25、35` → 进入 C 页读取 `40` → 满 4 条即停止。|

B+ 树只能把查找带到记录所在的页。页读进内存后，再在页内用页目录（Page Directory）二分查找，定位到具体的记录；页的内部结构见[《MySQL体系结构》](1%20MySQL体系结构)。

**为什么树可以很矮？** InnoDB 以页为单位组织索引，默认页大小为 16 KiB。内部页只存分隔键和子页指针，一个页可以指向许多子页。以整数键为例，一个内部页大约能指向 1200 个子页，树高为 4 时就能存约 1200³ ≈ 17 亿个值。这是每层都按 1200 粗算的下限；按叶子页实际能放的行数算，三层通常就能装上千万到上亿行，估算见[《MySQL体系结构》](1%20MySQL体系结构)。根页总在内存里，第二层也大概率在内存里，所以在 10 亿行的表上按整数索引查一个值，最多读 3 次磁盘。实际扇出取决于键的宽度和页的使用情况：键越长，一页放的键越少，树就越高。访问 4 层意味着沿路径访问 4 个索引页，实际磁盘读取次数还取决于缓存命中情况。

### 2.2 聚簇索引、二级索引与回表

**InnoDB 的主键索引就是表本身，叫聚簇索引；其他索引是二级索引，叶子只存索引列和主键值。查询要的列二级索引里都有，就直接返回（覆盖索引）；有缺的，就拿主键回主键索引再查一次（回表）。**

**聚簇索引**（Clustered Index）不是一种单独的索引类型，而是一种数据存储方式：表数据按主键顺序存放在 B+ 树里，数据就是索引，这种表也叫索引组织表。**二级索引**（Secondary Index，也叫非聚簇索引）独立于表数据建立。

|对比项|聚簇索引（主键索引）|二级索引（非聚簇索引）|
|---|---|---|
|**叶子页保存什么**|按主键排序的整行记录|按索引列排序的索引列值和对应的主键值|
|**数量**|每张表只有一个|每张表可以有多个|
|**如何创建**|定义 `PRIMARY KEY (id)`，InnoDB 就用 `id` 组织表；没有显式主键时，取第一个定义的非空唯一索引，一个都没有就自动生成 6 字节的隐藏行 ID|按查询需要创建，例如 `CREATE INDEX idx_name ON users(name)`|
|**如何使用**|按主键查找或扫描主键范围，定位到叶子即可读取整行|按索引列查找。索引包含查询所需的全部列就直接返回，否则用主键回表取其余列|

假设 `users` 表的主键是 `id`，`name` 上有二级索引 `idx_name`：

|查询示例|使用对应索引时的读取过程|
|---|---|
|`SELECT * FROM users WHERE id = 4`|查主键索引 → 叶子页里就是整行，直接读取|
|`SELECT id FROM users WHERE name = '张三'`|查 `idx_name` → 叶子里已有 `id` → 直接返回，属于**覆盖索引**|
|`SELECT id, name FROM users WHERE name LIKE '张%'`|在 `idx_name` 上定位到第一个姓张的记录，向后读到不姓张为止，全程不回表|
|`SELECT address FROM users WHERE name = '张三'`|查 `idx_name` → 取得匹配记录的 `id` → 再查主键索引读取 `address`，这一步叫**回表**|

```mermaid
graph TD
    A["查询 users 表中 name = '张三' 的用户"] --> B["查二级索引 idx_name"]
    B --> C["找到匹配的索引项，包含 name 和主键 id"]
    C -->|"查询只需要 id 和 name"| D["覆盖索引：直接返回 id 和 name"]
    C -->|"查询还需要 address"| E["回表：用 id 查主键索引"]
    E --> F["从整行记录中取出 address 并返回"]
```

- **回表有多贵**：每条匹配的记录都要再搜一次主键树。两棵树高都是 3 时，取一行就要访问 6 个页；匹配的行一多，这些主键查找就是一连串离散的随机读。所以能按主键查就按主键查，高频查询尽量让索引覆盖它。
- **覆盖要付代价**：如果“按姓名查年龄”是高频请求，把 `idx_name` 扩成 `(name, age)` 就能覆盖它，省掉回表；但索引变大，每次写入也要多维护这些列。要不要为一条查询扩展索引，看它有多频繁。
- **怎么确认**：EXPLAIN 的 Extra 出现 `Using index` 表示用上了覆盖索引。它和 type 列的 `index` 不是一回事，后者只表示扫描了整个索引。
- **为什么二级索引存主键而不存行地址**：MyISAM 的索引叶子存的是行的物理地址，主键索引和普通索引结构一样。InnoDB 存主键值，行移动或数据页分裂时不用改二级索引，代价是每个二级索引都带着一份主键，主键越长，二级索引越大。

## 3 索引维护

**B+ 树要在插入和删除时保持有序：页满了要分裂，页太空要合并；删除和随机插入留下的空洞不会还给文件系统，回收空间要重建表。**

### 3.1 页分裂（插入）

**页分裂是指插入记录时，目标页整理后仍放不下新记录，InnoDB 就将记录按键顺序分布到两个页中，并在父页增加指向新页的入口。**

```mermaid
flowchart TD
    A["插入记录，定位目标叶子页"] --> B{"页内空间能容纳新记录吗？"}
    B -->|能| C["按键顺序插入"]
    B -->|整理后仍不能| D["页分裂：一页变两页<br/>分配新页，更新叶子页链接"]
    D --> E["在父页增加指向新页的入口"]
    E -->|父页也放不下| F["分裂向上传递<br/>若根页分裂，树高增加一层"]
```

分裂点不一定在页的正中间。InnoDB 在页头记下最近一次插入的位置和方向：随机插入时取页的中间记录拆分；同一方向已经连续插入多条时（自增主键就是这样），分裂点直接取新插入的这一条，新页里只放它，旧页保持装满。如果一律从中间拆，自增插入时左边那页再也不会有新记录，一半空间白白浪费，右边那页还会接着分裂。

在 2.1 那棵树上，两种插入的差别是这样的：

|插入方式|例子|分裂怎么发生|结果|
|---|---|---|---|
|**按主键递增插入**|插入 `id = 51`，追加到 C 页尾部|新记录总落在最右边的叶子页；页满了就开一个新页接着写|页几乎被顺序填满（InnoDB 每页预留约 1/16 给以后的更新），不在已有页中间挪数据|
|**随机插入**|插入 `id = 22`，要放进 B 页的 20 和 25 之间|新记录插进已有页的中间；目标页满了就拆成两页，挪走一部分记录|两页都留下空闲空间；一次插入可能改动 3 个页，目标页不在内存时还要先随机读进来|

### 3.2 页合并（删除）

**页合并是指删除记录并由后台清理后，若页使用率低于阈值（默认 50%），InnoDB 会尝试把相邻两页的记录合到一页，成功后释放多余页。**

```mermaid
flowchart TD
    A["删除记录：先标记，后由后台清理"] --> B{"清理后，页使用率低于阈值吗？"}
    B -->|否| C["保留当前页"]
    B -->|是| D{"相邻两页的记录能合放一页吗？"}
    D -->|不能| C
    D -->|能| E["页合并：两页变一页<br/>更新叶子页链接，释放多余页"]
    E --> F["从父页移除已释放页的入口"]
```

- **阈值能调**：这个阈值叫 `MERGE_THRESHOLD`，取值 1～50，删除行或 `UPDATE` 让行变短时都会检查。可以在建表或建索引时用注释设置，例如 `KEY idx_name (name) COMMENT 'MERGE_THRESHOLD=40'`，索引上的设置优先于表上的设置。
- **调低的理由**：两页都接近半满时，合并后很快又可能分裂，频繁的“合并—分裂”会拖慢性能，这时可以调低阈值，让页更空时才合并。调得太低，页里留下大量空闲空间，数据文件会变大。
- **怎么观察**：查 `INFORMATION_SCHEMA.INNODB_METRICS` 里的 `index_page_merge_attempts`（尝试合并次数）和 `index_page_merge_successful`（成功次数）。

### 3.3 工程应用重点

**页分裂和页合并落到工程上，要看三处：主键是不是递增的，二级索引有多少个，大批量删除后空间能不能及时复用。**

| 场景          | 重点关注什么                                                                                                                                                                                               |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **主键设计**    | 写入密集的表，优先考虑短、递增的主键。递增主键让新记录集中写入聚簇索引尾部，减少在已有数据页中间插入引起的分裂。随机主键则会让写入分散到更多页。                                                                                                                             |
| **二级索引设计**  | 即使主键递增，二级索引仍按各自的键排序。例如按 `id` 追加新用户时，`name` 索引仍可能在中间插入。每增加一个索引，插入和删除就多维护一棵树。                                                                                                                          |
| **批量删除**    | `DELETE` 完成后，后台 `purge` 仍可能有记录待清理。长事务若持续持有旧快照，会推迟相关记录的清理；排查大量删除后空间迟迟未复用时，应同时看长事务和清理进度。                                                                                                               |

### 3.4 删除留下的空洞

**`DELETE` 只把记录或整页标记为可复用，表文件不会变小；删除、随机插入引起的页分裂、更新索引列都会在页里留下这种可复用却没用上的空间，叫空洞。**

|删掉了什么|空间怎么复用|例子|
|---|---|---|
|**一条记录**|只打删除标记，这个位置只能留给主键落在同一页范围内的新记录|删掉 B 页的 `id = 25` 后，插入 `id = 30` 可以复用这个位置，插入 `id = 51` 不行，它属于 C 页|
|**一整页的记录**|整页从 B+ 树上摘下，可以复用到任何位置|B 页的 20、25、35 全删了，B 页可以拿去存任何新数据|
|**相邻两页都很空**|两页合并成一页，另一页标记为可复用|A、B 两页都只剩几条记录时合到一起，空出一页|
|**整张表**|所有页都标记为可复用|`DELETE FROM users` 之后，`users.ibd` 的大小不变|

空洞有三个来源：

1. **删除**：上表的各种情况。
2. **随机插入引起的页分裂**：一页拆成两页后，两页都留下空闲空间。按主键递增插入则索引很紧凑。
3. **更新索引列**：在索引上相当于删掉旧值、再插入新值，旧值的位置就空了。

所以经过大量增删改的表都可能有空洞。表数据放在独立的 `.ibd` 文件里时（`innodb_file_per_table=ON`，5.6.6 起默认），`DROP TABLE` 会直接删掉文件；放在系统共享表空间里时，表删了空间也不回收，所以这个参数应该保持 `ON`。表空间的组织见[《MySQL体系结构》](1%20MySQL体系结构)。

### 3.5 重建表与 Online DDL

**`alter table users engine=InnoDB` 会按主键顺序新建一棵紧凑的 B+ 树来替换原表，去掉空洞；5.6 起它走 Online DDL，最耗时的拷数据阶段只持有 MDL 读锁，期间可以照常增删改。**

重建的思路是：新建一张结构相同的表，按主键递增的顺序把原表数据逐行导进去，新表的主键索引更紧凑，再用它替换原表。5.5 及以前由 Server 层建临时表来做，拷数据期间的新写入会丢，所以整个 DDL 期间表不能更新；5.6 起改成下图的流程。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 410" width="900" height="410" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="409" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="24" y="36" font-size="16" fill="#1f2937" font-weight="bold">重建表的 Online DDL：alter table users engine=InnoDB</text>
<text x="24" y="60" font-size="12" fill="#6b7280">最耗时的拷数据阶段只持有 MDL 读锁，增删改照常执行，改动先记进 row log，最后重放</text>
<text x="24" y="105" font-size="12" fill="#374151" font-weight="bold">MDL</text>
<text x="24" y="169" font-size="12" fill="#374151" font-weight="bold">DDL 线程</text>
<text x="24" y="293" font-size="12" fill="#374151" font-weight="bold">业务增删改</text>
<rect x="116" y="86" width="90" height="30" rx="4" fill="#fee2e2" stroke="#dc2626" stroke-width="1.2"/>
<text x="161" y="106" font-size="12" fill="#991b1b" text-anchor="middle">写锁</text>
<rect x="214" y="86" width="534" height="30" rx="4" fill="#d1fae5" stroke="#059669" stroke-width="1.2"/>
<text x="481" y="106" font-size="12" fill="#065f46" text-anchor="middle">读锁：不阻塞增删改，只挡住别的 DDL</text>
<rect x="756" y="86" width="120" height="30" rx="4" fill="#fee2e2" stroke="#dc2626" stroke-width="1.2"/>
<text x="816" y="106" font-size="12" fill="#991b1b" text-anchor="middle">写锁</text>
<rect x="116" y="132" width="90" height="66" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="161" y="157" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">① 拿写锁</text>
<text x="161" y="179" font-size="11" fill="#4b5563" text-anchor="middle">建临时文件</text>
<rect x="214" y="132" width="90" height="66" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="259" y="157" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">② 降级</text>
<text x="259" y="179" font-size="11" fill="#4b5563" text-anchor="middle">改持读锁</text>
<rect x="312" y="132" width="288" height="66" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="456" y="157" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">③ 拷数据（最耗时）</text>
<text x="456" y="176" font-size="11" fill="#4b5563" text-anchor="middle">扫描原表主键的全部数据页</text>
<text x="456" y="192" font-size="11" fill="#4b5563" text-anchor="middle">按主键顺序生成新 B+ 树，写进 tmp_file</text>
<rect x="608" y="132" width="140" height="66" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="678" y="157" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">④ 重放 row log</text>
<text x="678" y="179" font-size="11" fill="#4b5563" text-anchor="middle">应用到 tmp_file</text>
<rect x="756" y="132" width="120" height="66" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="816" y="155" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">⑤ 升级写锁</text>
<text x="816" y="174" font-size="11" fill="#4b5563" text-anchor="middle">用 tmp_file</text>
<text x="816" y="190" font-size="11" fill="#4b5563" text-anchor="middle">替换原数据文件</text>
<line x1="206" y1="165" x2="212" y2="165" stroke="#2563eb" stroke-width="1.5"/>
<line x1="304" y1="165" x2="310" y2="165" stroke="#2563eb" stroke-width="1.5"/>
<line x1="600" y1="165" x2="606" y2="165" stroke="#2563eb" stroke-width="1.5"/>
<line x1="748" y1="165" x2="754" y2="165" stroke="#2563eb" stroke-width="1.5"/>
<rect x="390" y="212" width="132" height="28" rx="4" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="456" y="231" font-size="12" fill="#92400e" text-anchor="middle" font-weight="bold">row log</text>
<polyline points="522,226 678,226 678,201" fill="none" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<text x="600" y="218" font-size="11" fill="#b45309" text-anchor="middle">④ 取出重放</text>
<line x1="456" y1="272" x2="456" y2="243" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
<text x="466" y="261" font-size="11" fill="#b45309" text-anchor="start">拷数据期间的改动记一份</text>
<rect x="116" y="274" width="90" height="30" rx="4" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="161" y="294" font-size="11.5" fill="#6b7280" text-anchor="middle">短暂等待</text>
<rect x="214" y="274" width="534" height="30" rx="4" fill="#ecfdf5" stroke="#059669" stroke-width="1.2"/>
<text x="300" y="294" font-size="11.5" fill="#065f46" text-anchor="middle">照常增删改</text>
<text x="660" y="294" font-size="11.5" fill="#065f46" text-anchor="middle">照常增删改</text>
<rect x="756" y="274" width="120" height="30" rx="4" fill="#f3f4f6" stroke="#d1d5db" stroke-width="1.2"/>
<text x="816" y="294" font-size="11.5" fill="#6b7280" text-anchor="middle">短暂等待</text>
<line x1="24" y1="322" x2="876" y2="322" stroke="#e5e7eb" stroke-width="1"/>
<text x="24" y="346" font-size="12" fill="#374151">· 5.5 及以前用 COPY：Server 层建临时表、转存数据、交换表名，整个过程表不能更新。</text>
<text x="24" y="370" font-size="12" fill="#374151">· inplace 指数据在 InnoDB 内部重建，不经过 Server 层临时表；tmp_file 照样占磁盘，1TB 的表在 1.2TB 的盘上做不了。</text>
<text x="24" y="394" font-size="12" fill="#374151">· Online 一定是 inplace，inplace 不一定 Online：加全文索引、空间索引是 inplace，但会阻塞增删改。</text>
</svg>


**为什么拷数据时持读锁就够了？** 增删改拿的也是 MDL 读锁，读锁之间不冲突，业务照常执行；读锁又能挡住别的线程同时对这张表做 DDL。开头和结尾的写锁持有时间都很短，对业务来说可以视为 Online。MDL 的规则见[《MySQL锁详解》](5%20MySQL锁详解)。

**加二级索引也走 Online DDL。** 语句里可以用 `ALGORITHM` 和 `LOCK` 指定做法，例如 `ALTER TABLE users ADD INDEX idx_age (age), ALGORITHM=INPLACE, LOCK=NONE`：

|子句|取值|含义|
|---|---|---|
|**ALGORITHM**|`COPY`、`INPLACE`、`DEFAULT`|`COPY` 是旧的 Server 层临时表方式；`INPLACE` 不建 Server 层临时表；`alter table ... engine=InnoDB` 默认就是 `INPLACE`|
|**LOCK**|`NONE`、`SHARED`、`EXCLUSIVE`、`DEFAULT`|`NONE` 读写都不阻塞；`SHARED` 只能读不能写；`EXCLUSIVE` 读写都阻塞；`DEFAULT` 依次尝试 `NONE`、`SHARED`、`EXCLUSIVE`|

- 建索引期间的增删改先记在一块日志缓存里，大小由 `innodb_online_alter_log_max_size` 控制，写满了会报错 1799，可以调大这个参数，或者改用 `LOCK=SHARED` 不让写入。
- 索引建完之前，优化器不会用它。删二级索引只是标记删除，很快；建索引要扫描数据、生成整棵索引树，慢得多。
- DDL 执行完，影响行数显示为 0，说明没有在 Server 层建临时表。

和重建表相关的三条命令：

|命令|做什么|
|---|---|
|`alter table users engine=InnoDB`|重建表（recreate），回收空洞|
|`analyze table users`|不重建表，只重新统计索引信息，加 MDL 读锁|
|`optimize table users`|重建表，再重新统计，相当于前两条合起来|

- **控制成本**：重建要扫描全表、写临时文件，很耗 IO 和 CPU，线上要放在低峰期。大表更稳妥的做法是用 gh-ost（基于 row 格式的 binlog 同步）或 pt-online-schema-change（基于触发器同步），在影子表上改完再切换。
- **重建后不一定更小**：重建时每页也会预留约 1/16 给后续更新，所以表本来没有空洞、或者重建期间有新写入时，重建后的文件可能比原来还大一点。

8.0.12 起支持 `ALGORITHM=INSTANT`：加列（当时只能加在最后）、增删虚拟列、增删列默认值、重命名表等操作只改数据字典里的元数据，不动表数据，支持时默认就用它；8.0.29 起删列也能 INSTANT，加列可以放在任意位置。

## 4 索引的使用

**用好索引就是让查询少扫记录、少回表：联合索引按最左前缀定位，索引下推在索引里先过滤，MRR 让回表按主键顺序读，联合索引的有序性还能省掉排序。**

这一章给 `users` 加一个联合索引 `idx_name_age (name, age)`。

### 4.1 最左前缀原则

**联合索引先按第一列排序、第一列相同再按第二列排序，所以只能从最左边的列开始定位；最左前缀可以是联合索引的最左 N 列，也可以是字符串的最左 M 个字符。**

以 `(name, age)` 为例，同名的记录集中在一起，同名组内再按年龄排序，比如 `(张三, 10, id=4)`、`(张三, 10, id=5)`、`(张三, 20, id=6)` 依次相邻。因此，可以从 `name` 开始定位，也可以用 `name` 和 `age` 一起定位；只给 `age` 时，同龄记录分散在各个姓名组里。

|查询条件|如何使用联合索引 `(name, age)`|
|---|---|
|`WHERE name = '张三'`|用第一列 `name` 定位到所有“张三”的记录|
|`WHERE name = '张三' AND age = 10`|用两列直接定位到“张三、10 岁”的记录|
|`WHERE name = '张三' AND age > 10`|先定位“张三”，再在这组记录中按年龄做范围扫描|
|`WHERE name LIKE '张%'`|字符串的最左前缀也能用：定位到第一个姓张的记录，向后读到不姓张为止|
|`WHERE name LIKE '张%' AND age = 10`|`name` 是范围条件，姓张的各个姓名组里年龄各自排序，`age` 不能再缩小扫描范围，只能逐条判断|
|`WHERE age = 10`|跳过了第一列。不同姓名下都可能有 10 岁的记录，通常无法直接定位到一个连续范围|

**“最左”指索引定义中的列顺序。** 即使写成 `WHERE age = 10 AND name = '张三'`，优化器也会调整条件顺序，仍然可以用上两列。

**范围条件之后的列只能过滤，不能定位。** 遇到 `>`、`<`、`BETWEEN`、`LIKE '张%'` 这类范围条件后，后面的列最多帮着收窄扫描区间的边界，不能在整个区间里精确定位，剩下的判断交给索引下推或 Server 层。多个等值条件不受这个限制：`name IN ('张三', '李四') AND age = 10` 可以对两个姓名分别用两列精确定位。所以设计联合索引时，要做范围查询的列放在后面（见 5.4）。

### 4.2 索引下推

**索引条件下推（Index Condition Pushdown，ICP）是 5.6 引入的查询优化：扫描 InnoDB 二级索引时，存储引擎先用索引里已有的列判断部分 `WHERE` 条件，只对通过判断的记录回表。**

**优点**：提前过滤不符合条件的索引项，减少回表次数。被过滤掉的记录越多，省去的主键查找就越多，也可能减少磁盘 I/O。

以 `SELECT address FROM users WHERE name LIKE '张%' AND age = 10` 为例。按最左前缀，`name` 只能用“张”定位到第一个姓张的记录，`age = 10` 用不来定位。没有 ICP 时，引擎从这条记录开始逐条回表，到主键索引取出整行，再由 Server 层判断 `age`，下图 4 条索引记录就要回表 4 次。有了 ICP，InnoDB 在 `(name, age)` 里直接判断 `age = 10`，不符合的跳过，只回表 2 次。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" width="1040" height="405" viewBox="0 0 1040 405"><title>索引条件下推与回表</title><defs><marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10Z" fill="#217455"/></marker></defs><rect width="1040" height="405" rx="12" fill="#faf9f5"/><g font-family="PingFang SC, Microsoft YaHei, sans-serif"><text x="32" y="41" font-size="26" fill="#243934" text-anchor="start" font-weight="650">索引条件下推</text><text x="32" y="75" font-size="18" fill="#243934" text-anchor="start" font-weight="400">查询姓张、年龄为 10 岁的用户地址</text><text x="32" y="114" font-size="20" fill="#243934" text-anchor="start" font-weight="600">联合索引 (name, age)</text><text x="685" y="114" font-size="20" fill="#243934" text-anchor="start" font-weight="600">主键索引</text><rect x="32" y="126" width="114" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="89.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">name</text><rect x="146" y="126" width="83" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="187.5" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">age</text><rect x="229" y="126" width="78" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="268.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">id</text><rect x="32" y="166" width="114" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="89.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张六</text><rect x="146" y="166" width="83" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="187.5" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">30</text><rect x="229" y="166" width="78" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="268.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">3</text><rect x="32" y="206" width="114" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="89.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="146" y="206" width="83" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="187.5" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">10</text><rect x="229" y="206" width="78" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="268.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">4</text><rect x="32" y="246" width="114" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="89.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="146" y="246" width="83" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="187.5" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">10</text><rect x="229" y="246" width="78" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="268.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">5</text><rect x="32" y="286" width="114" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="89.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="146" y="286" width="83" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="187.5" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">20</text><rect x="229" y="286" width="78" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="268.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">6</text><rect x="685" y="126" width="58" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="714.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">id</text><rect x="743" y="126" width="82" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="784.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">name</text><rect x="825" y="126" width="60" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="855.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">age</text><rect x="885" y="126" width="114" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="942.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">address</text><rect x="685" y="166" width="58" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="714.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">3</text><rect x="743" y="166" width="82" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="784.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张六</text><rect x="825" y="166" width="60" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="855.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">30</text><rect x="885" y="166" width="114" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="942.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">北京</text><rect x="685" y="206" width="58" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="714.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">4</text><rect x="743" y="206" width="82" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="784.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="825" y="206" width="60" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="855.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">10</text><rect x="885" y="206" width="114" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="942.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">上海</text><rect x="685" y="246" width="58" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="714.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">5</text><rect x="743" y="246" width="82" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="784.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="825" y="246" width="60" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="855.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">10</text><rect x="885" y="246" width="114" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="942.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">杭州</text><rect x="685" y="286" width="58" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="714.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">6</text><rect x="743" y="286" width="82" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="784.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="825" y="286" width="60" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="855.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">20</text><rect x="885" y="286" width="114" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="942.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">南京</text><path d="M307 186h34" stroke="#ad5148" stroke-dasharray="5 4"/><path d="M343 181l10 10m0 -10l-10 10" stroke="#ad5148" stroke-width="2"/><text x="366" y="192" font-size="16" fill="#93453c" text-anchor="start" font-weight="400">年龄不符，跳过</text><path d="M307 306h34" stroke="#ad5148" stroke-dasharray="5 4"/><path d="M343 301l10 10m0 -10l-10 10" stroke="#ad5148" stroke-width="2"/><text x="366" y="312" font-size="16" fill="#93453c" text-anchor="start" font-weight="400">年龄不符，跳过</text><path d="M308 226H679" stroke="#217455" stroke-width="2" marker-end="url(#arrow)"/><rect x="375" y="211" width="229" height="29" fill="#faf9f5"/><text x="490" y="231" font-size="16" fill="#196142" text-anchor="middle" font-weight="400">年龄符合，按 id = 4 回表</text><path d="M308 266H679" stroke="#217455" stroke-width="2" marker-end="url(#arrow)"/><rect x="375" y="251" width="229" height="29" fill="#faf9f5"/><text x="490" y="271" font-size="16" fill="#196142" text-anchor="middle" font-weight="400">年龄符合，按 id = 5 回表</text><text x="32" y="367" font-size="18" fill="#243934" text-anchor="start" font-weight="400">下推条件 age = 10 在联合索引中判断。扫描 4 条索引记录，仅回表 2 次读取地址。</text></g></svg>

- **为什么 5.6 之前没有**：不是索引结构变了，而是以前存储引擎的接口只能接收用来定位的搜索关键字，没法把过滤条件传下去。
- **怎么确认**：EXPLAIN 的 Extra 显示 `Using index condition`，表示这条语句可以下推。
- **适用范围**：访问方式是 range、ref、eq_ref、ref_or_null；只有索引包含的列上的条件能下推，`address` 不在索引里，`address LIKE '%西湖%'` 就下推不了；在 InnoDB 上只用于二级索引，因为读聚簇索引时整行已经在内存里，下推省不了 IO。

### 4.3 MRR

**多范围读（Multi-Range Read，MRR）在回表前先把一批主键排好序，再按主键顺序去主键索引取行，把回表的随机读变成接近顺序的读。**

二级索引上的范围查询，拿到的记录按二级索引列有序，主键却是乱的。给 `users` 再建一个 `idx_age (age)`，查 `age BETWEEN 20 AND 30` 时，逐条回表就会在主键索引的页之间来回跳。大多数数据按主键递增插入，按主键顺序读更接近顺序读盘，MRR 就是利用这一点。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 420" width="900" height="420" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="419" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="24" y="36" font-size="16" fill="#1f2937" font-weight="bold">MRR：回表前先把主键排好序</text>
<text x="24" y="60" font-size="12" fill="#6b7280">SELECT * FROM users WHERE age BETWEEN 20 AND 30，走 idx_age(age) 后回表</text>
<text x="134" y="94" font-size="12.5" fill="#1e3a8a" text-anchor="middle" font-weight="bold">① idx_age 上满足条件的记录</text>
<rect x="44" y="106" width="90" height="28" fill="#dbeafe" stroke="#93c5fd"/>
<text x="89" y="125" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">age</text>
<rect x="134" y="106" width="90" height="28" fill="#dbeafe" stroke="#93c5fd"/>
<text x="179" y="125" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">id</text>
<rect x="44" y="134" width="90" height="28" fill="#ffffff" stroke="#bfdbfe"/><text x="89" y="153" font-size="12" fill="#374151" text-anchor="middle">20</text>
<rect x="134" y="134" width="90" height="28" fill="#ffffff" stroke="#bfdbfe"/><text x="179" y="153" font-size="12" fill="#374151" text-anchor="middle">7</text>
<rect x="44" y="162" width="90" height="28" fill="#ffffff" stroke="#bfdbfe"/><text x="89" y="181" font-size="12" fill="#374151" text-anchor="middle">22</text>
<rect x="134" y="162" width="90" height="28" fill="#ffffff" stroke="#bfdbfe"/><text x="179" y="181" font-size="12" fill="#374151" text-anchor="middle">2</text>
<rect x="44" y="190" width="90" height="28" fill="#ffffff" stroke="#bfdbfe"/><text x="89" y="209" font-size="12" fill="#374151" text-anchor="middle">25</text>
<rect x="134" y="190" width="90" height="28" fill="#ffffff" stroke="#bfdbfe"/><text x="179" y="209" font-size="12" fill="#374151" text-anchor="middle">9</text>
<rect x="44" y="218" width="90" height="28" fill="#ffffff" stroke="#bfdbfe"/><text x="89" y="237" font-size="12" fill="#374151" text-anchor="middle">28</text>
<rect x="134" y="218" width="90" height="28" fill="#ffffff" stroke="#bfdbfe"/><text x="179" y="237" font-size="12" fill="#374151" text-anchor="middle">4</text>
<rect x="44" y="246" width="90" height="28" fill="#ffffff" stroke="#bfdbfe"/><text x="89" y="265" font-size="12" fill="#374151" text-anchor="middle">30</text>
<rect x="134" y="246" width="90" height="28" fill="#ffffff" stroke="#bfdbfe"/><text x="179" y="265" font-size="12" fill="#374151" text-anchor="middle">1</text>
<text x="134" y="294" font-size="11.5" fill="#6b7280" text-anchor="middle">按 age 有序，id 是乱的</text>
<line x1="232" y1="190" x2="318" y2="190" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="275" y="180" font-size="11.5" fill="#2563eb" text-anchor="middle">id 放进 buffer</text>
<text x="415" y="94" font-size="12.5" fill="#92400e" text-anchor="middle" font-weight="bold">② read_rnd_buffer 按 id 排序</text>
<rect x="370" y="106" width="90" height="28" fill="#fef3c7" stroke="#fcd34d"/>
<text x="415" y="125" font-size="12" fill="#92400e" text-anchor="middle" font-weight="bold">id</text>
<rect x="370" y="134" width="90" height="28" fill="#ffffff" stroke="#fde68a"/><text x="415" y="153" font-size="12" fill="#374151" text-anchor="middle">1</text>
<rect x="370" y="162" width="90" height="28" fill="#ffffff" stroke="#fde68a"/><text x="415" y="181" font-size="12" fill="#374151" text-anchor="middle">2</text>
<rect x="370" y="190" width="90" height="28" fill="#ffffff" stroke="#fde68a"/><text x="415" y="209" font-size="12" fill="#374151" text-anchor="middle">4</text>
<rect x="370" y="218" width="90" height="28" fill="#ffffff" stroke="#fde68a"/><text x="415" y="237" font-size="12" fill="#374151" text-anchor="middle">7</text>
<rect x="370" y="246" width="90" height="28" fill="#ffffff" stroke="#fde68a"/><text x="415" y="265" font-size="12" fill="#374151" text-anchor="middle">9</text>
<text x="415" y="294" font-size="11.5" fill="#6b7280" text-anchor="middle">buffer 满了就先排序回表</text>
<text x="745" y="94" font-size="12.5" fill="#065f46" text-anchor="middle" font-weight="bold">③ 按 id 顺序访问主键索引的叶子页</text>
<rect x="650" y="112" width="190" height="44" rx="6" fill="#d1fae5" stroke="#059669" stroke-width="1.2"/>
<text x="745" y="139" font-size="12.5" fill="#065f46" text-anchor="middle">P1：id 1～3</text>
<rect x="650" y="174" width="190" height="44" rx="6" fill="#d1fae5" stroke="#059669" stroke-width="1.2"/>
<text x="745" y="201" font-size="12.5" fill="#065f46" text-anchor="middle">P2：id 4～6</text>
<rect x="650" y="236" width="190" height="44" rx="6" fill="#d1fae5" stroke="#059669" stroke-width="1.2"/>
<text x="745" y="263" font-size="12.5" fill="#065f46" text-anchor="middle">P3：id 7～9</text>
<line x1="462" y1="148" x2="646" y2="134" stroke="#059669" stroke-width="1.3" marker-end="url(#e-green)"/>
<line x1="462" y1="176" x2="646" y2="138" stroke="#059669" stroke-width="1.3" marker-end="url(#e-green)"/>
<line x1="462" y1="204" x2="646" y2="196" stroke="#059669" stroke-width="1.3" marker-end="url(#e-green)"/>
<line x1="462" y1="232" x2="646" y2="254" stroke="#059669" stroke-width="1.3" marker-end="url(#e-green)"/>
<line x1="462" y1="260" x2="646" y2="260" stroke="#059669" stroke-width="1.3" marker-end="url(#e-green)"/>
<line x1="24" y1="318" x2="876" y2="318" stroke="#e5e7eb" stroke-width="1"/>
<text x="24" y="344" font-size="12" fill="#374151"><tspan font-weight="bold">不开 MRR：</tspan>按 age 的顺序回表，id 依次是 7、2、9、4、1，页的访问顺序是 P3、P1、P3、P2、P1，来回跳；</text>
<text x="24" y="366" font-size="12" fill="#374151">缓冲池放不下整张表时，同一页可能被换出后又读进来。</text>
<text x="24" y="394" font-size="12" fill="#374151"><tspan font-weight="bold">开 MRR：</tspan>先把 id 排成 1、2、4、7、9，再依次访问 P1、P2、P3，每页只读一次；结果按 id 递增返回，Extra 显示 Using MRR。</text>
</svg>


流程是三步：在 `idx_age` 上找出满足条件的记录，把主键放进 `read_rnd_buffer`（大小由 `read_rnd_buffer_size` 控制）；对 buffer 里的主键排序；按排好的顺序回主键索引取行。buffer 满了就先排序、回表，清空后再继续。

|情况|MRR 有没有用|
|---|---|
|范围查询能拿到很多主键|有用，这是 MRR 的前提|
|只命中一两行|没什么可排序的，收益很小|
|语句带 `ORDER BY age`|不用 MRR：按主键回表后结果按 `id` 返回，`age` 的顺序就丢了|
|主键按随机顺序插入，例如 UUID|意义不大：叶子页在磁盘上本来就不连续，按主键排序也换不来顺序读|

- **优化器倾向不用它**：按成本判断时优化器往往不选 MRR，想稳定使用要 `SET optimizer_switch='mrr_cost_based=off'`。用上时 EXPLAIN 的 Extra 显示 `Using MRR`。
- **效果**：《MySQL 技术内幕：InnoDB 存储引擎》在 `salaries` 表的 `salary` 索引上做范围查询，缓冲池没预热时，不开 MRR 要 43.2 秒，开了 4.2 秒；同一本书里，5.5 上跑 46.7 秒的一条查询，5.6 开 ICP 降到 37.9 秒，ICP 和 MRR 一起开降到 7.8 秒。
- **join 里也用**：join 的 BKA（Batched Key Access）就是把驱动表的一批值交给被驱动表做 MRR，见[《MySQL查询优化》](6%20MySQL查询优化)。

### 4.4 用索引避免排序

**联合索引的第二列在第一列取等值时已经有序，按这一列排序时可以直接沿索引顺序读出，不再另外排序。**

在 `(name, age)` 上执行 `SELECT id, name, age FROM users WHERE name = '张三' ORDER BY age LIMIT 10`：所有“张三”的记录在索引里已经按 `age` 排好，定位到第一条后顺序读 10 条就结束，EXPLAIN 的 Extra 里没有 `Using filesort`；`id`、`name`、`age` 又都在索引里，连回表都省了，Extra 显示 `Using index`。前提是 `name` 取等值，写成 `name IN ('张三', '李四')` 时两组合起来 `age` 不再有序，仍要排序。排序本身怎么执行、什么情况下能用索引排序的完整规则，见[《MySQL查询优化》](6%20MySQL查询优化)。

8.0 起索引定义里的 `DESC` 真正生效，键值按降序存储，`(name ASC, age DESC)` 这类混合方向的索引也能满足对应的排序。

### 4.5 跳跃扫描（Skip Scan）

**8.0.13 起，查询缺了联合索引的最左列时，优化器可以按最左列的每个不同值各做一次范围扫描，这叫跳跃扫描；最左列的不同值越少，跳的次数越少，越划算。**

假设表上只有 `(name, age)`，执行 `SELECT name, age FROM users WHERE age BETWEEN 20 AND 25`：

1. 取 `name` 的第一个不同值，比如“李四”，扫描 `name = '李四' AND age BETWEEN 20 AND 25`；
2. 跳到 `name` 的下一个不同值“张三”，扫描 `name = '张三' AND age BETWEEN 20 AND 25`；
3. 依次跳完所有不同的 `name`。

|条件|说明|
|---|---|
|只查一张表|多表关联用不了|
|不带 `GROUP BY`、`DISTINCT`|—|
|只引用索引里的列|上例只查 `name`、`age`，`SELECT *` 就不行|
|被跳过的列前面只能有常量等值条件|`(a, name, age)` 上可以写 `a = 1 AND age > 20`，跳过的是 `name`|
|跳过之后紧接着的列要有范围条件|上例的 `age BETWEEN 20 AND 25`|

- **怎么确认**：EXPLAIN 的 Extra 显示 `Using index for skip scan`；由 `optimizer_switch` 的 `skip_scan` 开关控制，默认打开。
- **什么时候划算**：跳跃次数等于最左列的不同值个数。`name` 几乎不重复，跳跃次数接近行数，还不如扫一遍整个索引，优化器多半不会选；性别、状态这类不同值很少的前导列才划算。
- **以前的办法**：8.0 之前手工给前导列补一个 `IN` 列表，例如 `(sex, country, age)` 上不限性别时加 `sex IN ('m', 'f')`，效果相同。跳跃扫描由优化器按成本决定，不能代替顺序合适的联合索引。

## 5 索引设计

**索引设计要同时算查询收益和维护成本：主键短而递增，能用普通索引就不用唯一索引，长字符串想办法缩短，联合索引先看复用再排列顺序，多余的索引及时删掉。**

### 5.1 主键怎么选

**主键用短的、趋势递增的整数，例如自增 ID 或雪花 ID；随机 UUID 和很长的业务字段都不适合做 InnoDB 的主键。**

原因有两条：一是插入位置，递增的主键总是追加在聚簇索引尾部，不会在已有页中间插入引起分裂；二是长度，每个二级索引的叶子都存一份主键，主键越短，所有二级索引都越小。用身份证号字符串做主键，每个二级索引的叶子里，每条记录带的主键约占 20 字节；`int` 主键只要 4 字节，`bigint` 8 字节。

|主键|插入位置|长度|适合|
|---|---|---|---|
|**自增 ID**（`BIGINT UNSIGNED AUTO_INCREMENT`）|总在最右边追加|8 字节|单库的大多数表；写入量大的表用 `bigint unsigned`，免得超出 `int` 的上限|
|**雪花 ID**（Snowflake）|趋势递增，整体在尾部追加|8 字节|分库分表后要全局唯一时；只要整体递增，写入性能和自增 ID 一样，不要求连续|
|**随机 UUID（v4）**|完全随机，插进已有页的中间|字符串 36 字节，二进制也要 16 字节|不适合做主键|
|**时间有序的 UUID（如 v7）**|高位是时间戳，趋势递增|16 字节|非用 UUID 不可时的折中，比雪花 ID 多占一倍空间|
|**业务字段**（身份证号、邮箱）|取决于业务，通常无序|长|只有一个索引、而且必须唯一的 KV 场景：直接做主键，省得每次查两棵树|

《高性能 MySQL》的基准测试对比了自增整数主键和 `varchar(36)` 的 UUID 主键，两张表都有多个二级索引：各插入 100 万行（索引放得进内存）时，用时 137 秒对 180 秒，索引 342 MB 对 544 MB；再插入 300 万行、让索引超出内存后，用时 1233 秒对 4525 秒，索引 1036 MB 对 1707 MB。UUID 慢在三处：目标页可能不在内存，要先随机读进来；乱序写入频繁分裂；页变得稀疏，最后要重建表整理。

- 每张 InnoDB 表都显式定义主键，不要依赖隐藏的行 ID。
- 不用会频繁更新的列做主键：主键一改，整行要挪到新位置。
- 递增主键也有代价：高并发下所有插入集中在最右边的页，会成为热点，自增值的分配也可能争用（自增锁见[《MySQL锁详解》](5%20MySQL锁详解)）。

### 5.2 普通索引还是唯一索引

**两种索引的查询性能几乎没有差别，区别在更新：唯一索引每次写入都要把页读进来判重，用不上 change buffer。业务能保证不重复时优先用普通索引；业务依赖数据库来保证唯一时，必须用唯一索引。**

假设 `users` 加一列 `email` 用来登录，业务代码已经保证不会写入重复的邮箱，`email` 上建唯一索引或普通索引逻辑上都对。从性能看：

|场景|唯一索引|普通索引|
|---|---|---|
|**查询** `WHERE email = ?`|找到第一条就停|找到后还要再读下一条，直到不满足为止。下一条几乎总在同一页，多出的只是一次指针移动和判断|
|**插入，目标页在内存**|找到位置，判断没有冲突后插入|直接插入；差别只是一次判断|
|**插入，目标页不在内存**|必须把页从磁盘读进来判重，这是一次随机读|把这次修改记进 change buffer 就返回，等以后读到这一页时再合并|

从磁盘随机读页是数据库里成本最高的操作之一，所以差别集中在最后一行。有个真实案例：一个插入量很大的业务库，前一天有人把一个普通索引改成了唯一索引，之后 buffer pool 的命中率从 99% 突然掉到 75%，更新全部堵住。

- **写多读少的表**（账单、日志）用普通索引收益最大；机械硬盘上更明显。
- **写完马上就读的表**，change buffer 刚记下就要合并，随机读一次没省，还多了维护 change buffer 的代价，这种场景应关掉 change buffer。
- **业务依赖唯一约束时**，正确性优先，必须建唯一索引。例如“互相关注才算好友”的关系表，靠唯一索引让双方的操作落到同一行上产生冲突。反过来，归档库里的数据已经保证不冲突，可以把唯一索引改成普通索引，提高归档写入的效率。

change buffer 本身怎么存、什么时候合并、和 redo log 有什么区别，见[《MySQL体系结构》](1%20MySQL体系结构)。8.4.0 起 `innodb_change_buffering` 默认是 `none`，默认不再缓冲二级索引的修改，普通索引这项写入优势要显式打开 change buffer 才有。

### 5.3 字符串怎么建索引

**长字符串整列建索引最占空间；前缀索引能省空间，但可能多扫行、用不上覆盖索引；前缀区分度不够时，改用倒序存储或加一个 hash 列，代价是不再支持范围查询。**

|做法|写法|空间|查询代价|能否范围查询|
|---|---|---|---|---|
|**完整索引**|`INDEX(email)`|最大|找到就回表一次，扫描行数最少|能|
|**前缀索引**|`INDEX(email(6))`|小|所有前缀相同的记录都要逐条回表比对；用不上覆盖索引|能|
|**倒序存储 + 前缀索引**|存 `reverse(id_card)`，查 `WHERE id_card = reverse('输入值')`|不加列，但前缀通常要更长|本质仍是前缀索引，会多扫一些行；每次读写多调用一次 `reverse`|不能|
|**hash 列**|加列 `address_crc INT UNSIGNED` 存 `crc32(address)` 并建索引，查 `WHERE address_crc = crc32('…') AND address = '…'`|多一列，索引只有 4 字节|冲突极少，平均扫描行数接近 1，最稳定|不能|

- **前缀取多长**：看区分度。先 `SELECT count(DISTINCT email)` 得到不同值个数 L，再用 `count(DISTINCT left(email, 4))`、`left(email, 5)`……算出各长度的不同值个数，在不低于 L × 95% 的长度里选最短的。还要看最坏的值：平均区分度够了，个别前缀（比如城市名里大量以 San 开头）仍可能命中很多行。
- **前缀索引为什么用不上覆盖**：即使前缀长度已经覆盖了完整值，InnoDB 也不能确定前缀是否截断了原值，仍要回表取完整的 `email` 再判断。前缀长度对非二进制字符串按字符计。
- **前缀区分度低的典型**：身份证号前 6 位是地址码，同一个县的人都一样，在一个市的户籍系统里，前缀索引可能要 12 位以上才够区分；倒过来存，后几位没有这种规律，区分度就上来了。
- **hash 列必须带上原值比较**：`crc32` 会冲突，32 位哈希大约在 9.3 万条记录时冲突概率就到 1%，所以条件里要同时比对原列。不要用 `md5()`、`sha1()`，它们返回很长的字符串，又慢又占空间。
- **先估算数据量**：一个学校每年 2 万新生、50 年才 100 万条，省下的空间很小，直接建完整索引、省掉转换逻辑也是合理的选择。

8.0 起支持函数索引，可以直接对 `reverse(id_card)`、`crc32(address)` 这样的表达式建索引，不必再加冗余列。

### 5.4 联合索引的列顺序

**列顺序先看能不能少建一个索引，再让等值条件的列在前、范围条件的列在后、排序列紧跟等值列；只为 `WHERE` 查找排序时，选择性高的列放前面。**

|原则|怎么做|例子|
|---|---|---|
|**用联合索引代替多个单列索引**|给 `WHERE` 里每一列各建一个索引，通常只能用上其中一个；MySQL 虽然能做索引合并（Index Merge），同时用几个单列索引求交集或并集，但出现它多半说明缺一个联合索引|`name = ? AND age = ?` 建 `(name, age)`，而不是 `(name)` 和 `(age)` 各一个|
|**先看复用**|有了 `(a, b)` 一般不再需要 `(a)`；调整顺序能少维护一个索引，就用这个顺序|有了 `(name, age)`，按 `name` 查和按 `name`、`age` 查都用它，`idx_name` 可以删掉|
|**等值在前，范围在后**|范围条件后面的列不能再定位，所以要做范围查询的列放最后|`name = ? AND age BETWEEN 20 AND 30` 用 `(name, age)`，不用 `(age, name)`|
|**排序列紧跟等值列**|同一个索引既做查找又做排序|`WHERE name = ? ORDER BY age` 用 `(name, age)`|
|**选择性**|只优化 `WHERE` 查找时，选择性（不同值个数 ÷ 总行数）高的列放前面|`staff_id = 2 AND customer_id = 584`：`customer_id` 的选择性 0.0373，`staff_id` 0.0001，建 `(customer_id, staff_id)`|
|**再看空间**|两个索引都必须要时，让大的列只出现一次|既有 `name + age` 的查询、又有只按 `age` 的查询：建 `(name, age)` 和 `(age)`，而不是 `(age, name)` 和 `(name)`，因为 `name` 比 `age` 大|

选择性是平均情况，还要看具体的值。数据里常有个别值命中的行数远超平均，例如未登录用户都记成 `guest`、给全站发通知的管理员账号是所有人的好友。《高性能 MySQL》记了一个论坛的案例：`(groupId, userId)` 索引看上去选择性不错，可数据从别的系统迁移过来时，所有消息都挂到了管理员组下，`groupId` 的条件命中了 414 万行里的 409 万行，这个索引基本没用；最后靠改应用代码，把这类特殊用户和组区分出来、禁止对它们执行这条查询才解决。

### 5.5 冗余、未使用的索引与不可见索引

**每个索引都是一棵要维护的 B+ 树，会拖慢写入、占用空间，还让优化器多算几种方案；重复索引和冗余索引直接删，长期不用的索引先设为不可见，观察一段时间再删。**

|类型|含义|例子|怎么处理|
|---|---|---|---|
|**重复索引**|相同的列、相同的顺序、相同的类型建了多个|`id` 已是主键，又建了 `UNIQUE(id)` 和 `INDEX(id)`|立即删掉|
|**冗余索引**|已有 `(A, B)` 又建 `(A)`；InnoDB 上 `(A, id)` 也算冗余，因为二级索引本来就带主键|有了 `(name, age)` 之后的 `idx_name`|一般删掉，新需求优先扩展已有索引|
|**未使用的索引**|服务运行足够久、负载有代表性，一直没被查询用到|5.7 起可查 sys 库的 `schema_unused_indexes` 视图|确认它不是用来保证唯一的约束后删掉|

- **删冗余索引前看执行计划**：InnoDB 上 `(name)` 实际是 `(name, id)`，能直接满足 `WHERE name = ? ORDER BY id`；扩展成 `(name, age)` 后实际是 `(name, age, id)`，这条查询就要额外排序了。
- **冗余也可能值得保留**：扩展后的索引太大，会拖慢原来只用前几列的查询。《高性能 MySQL》的测试里，两个索引都保留时两类查询都快，代价是写入变慢：插入 100 万行，InnoDB 从 80 秒变成 136 秒。
- **数量要克制**：单表索引一般不超过 5 个。《MySQL 技术内幕：InnoDB 存储引擎》里有个案例，一台服务器的磁盘利用率一直是 100%，原因是开发加了太多索引，删掉不必要的之后降到 20%。索引应该在设计阶段按数据的访问方式加，事后再从大量 SQL 里找，费时还容易漏。

8.0 起支持不可见索引：`ALTER TABLE users ALTER INDEX idx_name INVISIBLE` 之后优化器完全不用它，但写入时照常维护。先设为不可见观察，没问题再真删；出了问题改回 `VISIBLE` 就行，不用重建。主键不能设为不可见。

## 6 索引失效与选错索引

**索引“用不上”有两类原因：写法破坏了索引值的有序性，优化器没法做树搜索；或者优化器算过成本后主动放弃，而它用来算成本的行数来自采样估计，估错了就会选错索引。**

### 6.1 对索引列做函数或转换

**B+ 树能快速定位，靠的是同一层里键值有序；对索引列套函数、做运算，或者发生隐式的类型、字符集转换后，结果在树上不再有序，优化器就放弃树搜索。**

|写法|实际执行的是|改法|
|---|---|---|
|**对索引列用函数**：`WHERE left(name, 1) = '张'`|`left(name, 1)` 的值在 `idx_name` 上没有顺序可言|写成 `WHERE name LIKE '张%'`|
|**对索引列做运算**：`WHERE age + 1 = 11`|优化器不会替你解方程，即使运算不改变顺序|手动移项：`WHERE age = 10`|
|**隐式类型转换**：`name` 是字符串，写成 `WHERE name = 10086`|`name` 和 `10086` 都转成数字再比较，相当于给 `name` 套了转换函数|参数写成字符串：`WHERE name = '10086'`|
|**隐式字符集转换**：utf8 的列和 utf8mb4 的值做关联|`CONVERT(列 USING utf8mb4) = 值`|统一字符集，或者把转换写到参数一侧|
|**前置通配符**：`WHERE name LIKE '%三'`|找不到扫描的起点|改成后缀匹配；必须全模糊时只查索引里的列，或者交给全文索引、搜索引擎|

**放弃树搜索不等于不用索引。** `SELECT id FROM users WHERE left(name, 1) = '张'` 要的 `id`、`name` 都在 `idx_name` 里，而 `idx_name` 比主键索引小，优化器会把整个 `idx_name` 从头扫一遍。EXPLAIN 里 key 仍显示 `idx_name`，但 rows 是全表的行数，type 是 `index`。

**隐式类型转换为什么只伤一个方向？** 字符串和数字比较时，MySQL 把两边都转成数字：`SELECT '10' > 9` 返回 1。`name = 10086` 时被转换的是索引列 `name`，而 `'10086a'`、`'010086'`、`' 10086'` 这些不同的字符串都会转成 10086，不以数字开头的字符串还都转成 0，索引上的顺序就没法用来定位。反过来 `age = '10'`，转换发生在常量一侧，`'10'` 唯一地转成 10，照样走索引。JavaGuide 转载的一组测试（MySQL 5.7，1000 万行）里，`varchar` 列和数字比较要全表扫描 4.5 秒以上，参数加上引号后走索引只要几毫秒。

**隐式字符集转换常出在关联查询里。** 假设登录日志表 `login_log(id, name, login_time)` 的字符集是 utf8，`name` 上有索引；`users` 是 utf8mb4。执行：

```sql
SELECT l.* FROM users u JOIN login_log l ON l.name = u.name WHERE u.id = 2;
```

先在 `users` 上按主键找到 `id = 2` 这一行（驱动表），再拿它的 `name` 到 `login_log` 里找（被驱动表）。utf8mb4 是 utf8 的超集，比较时 MySQL 朝不丢数据的方向转换，把 utf8 转成 utf8mb4，于是被驱动表的索引列被套上了 `CONVERT(l.name USING utf8mb4)`，`login_log` 只能全表扫描。反过来从 `login_log` 出发去查 `users`，转换落在参数一侧，`users` 的 `idx_name` 照样能用；这和 `ON` 里等号两边谁写在前面无关。根本的改法是把 `login_log.name` 改成 utf8mb4；暂时不能做 DDL 时，改写成 `l.name = CONVERT(u.name USING utf8)`，主动把驱动表的值转过去。

业务代码升级时，把可能出现的新 SQL 都 EXPLAIN 一遍，就能提前发现这类问题。8.0 起支持函数索引，可以直接对 `left(name, 1)` 这类表达式建索引；8.0 起默认字符集从 latin1 改为 utf8mb4，utf8mb3 被弃用，新建的表默认都是 utf8mb4。

### 6.2 优化器主动放弃索引

**有些“失效”是优化器算过成本后的正确选择：要回表的行太多、`OR` 有一侧没索引、`IN` 列表太长时，它宁可全表扫描。**

|情况|优化器怎么算|怎么办|
|---|---|---|
|**要回表的行太多**：`SELECT * FROM users WHERE age > 18`，大部分用户都成年|走 `idx_age` 时每条记录都要回表，这些是离散的随机读；命中比例超过经验值（约 20%～30%）时，顺序扫一遍主键索引更省|多半是正常的。只查需要的列，能覆盖就不用回表|
|**`OR` 有一侧没索引**：`WHERE name = '张三' OR address = '杭州'`|`address` 没索引，只能全表扫描；两边都有索引时可以索引合并（type 显示 `index_merge`），但两边命中都很多时合并比全表扫描还贵，照样放弃|补索引，或改写成 `UNION ALL`（不能有重复时用 `UNION`）|
|**`IN` 列表很长**：`WHERE id IN (…500 个值…)`|值的个数不超过 `eq_range_index_dive_limit`（默认 200）时逐个深入索引树估算行数；超过就改用索引统计信息估算，统计陈旧时可能误判|分批查询；必要时调大这个参数，或先 `analyze table`|
|**表很小**：几百行的配置表|全表扫描只读几个页，比走索引再回表还快|不必建索引|

所以 type 显示 `ALL` 不一定是问题，先看 rows、实际耗时和执行频率，再决定要不要优化。

### 6.3 优化器怎么估算扫描行数

**优化器按扫描行数、要不要回表、要不要排序和用临时表来估算成本，其中行数来自对索引的采样统计，采样不准时它就会选错索引。**

索引上不同值的个数叫**基数**（Cardinality），基数越大区分度越好，用 `SHOW INDEX FROM users` 查看。整张表逐行统计代价太大，InnoDB 采用采样：随机取 N 个页，统计每页上不同值的个数，取平均后乘以这个索引的页数。表在不断更新，变更的行数超过 1/M 时就重新统计一次。

|统计方式|设置|采样页数 N|重新统计的条件|
|---|---|---|---|
|**持久化到磁盘**|`innodb_stats_persistent = ON`|20（`innodb_stats_persistent_sample_pages`）|变更超过 1/10 的行|
|**只放内存**|`innodb_stats_persistent = OFF`|8（`innodb_stats_transient_sample_pages`）|变更超过 1/16 的行|

因为每次随机取页，表没变时两次 `SHOW INDEX` 的结果也可能不同，这是采样的正常结果。

**第一个例子：长事务让行数估算翻倍。** 一张表 `t(id, a, b)`，`a`、`b` 上各有索引，插入 10 万行 (1,1,1)…(100000,100000,100000)。`SELECT * FROM t WHERE a BETWEEN 10000 AND 20000` 正常走索引 `a`，估算约 1 万行。接着让会话 A 开一个一致性快照事务不提交，会话 B 删掉全表再重新插入 10 万行，同一条查询就改走全表扫描了：

|执行方式|EXPLAIN 的 rows|实际扫描|耗时|
|---|---|---|---|
|优化器自选（全表扫描）|104620|10 万行|40 ms|
|`force index(a)`|37116|10001 行|21 ms|

会话 A 没提交，删掉的旧行还不能真正清理，索引 `a` 上每个值都有两个版本，采样估出的行数就被放大了；主键的行数直接按表的总行数估计，没有翻倍。走索引 `a` 每行还要回表，两边一比，优化器认为扫主键更快。把回表代价算进去这个策略本身没错，错在行数估算。线上“不停删历史数据、写新数据”的表就是这个场景，对策是避免长事务。

**第二个例子：为了省掉排序选了扫描更多行的索引。** `SELECT * FROM t WHERE (a BETWEEN 1 AND 1000) AND (b BETWEEN 50000 AND 100000) ORDER BY b LIMIT 1`，用索引 `a` 只需扫 1000 行再回表过滤，优化器却选了 `b`（估算 50198 行），因为 `b` 本身有序，可以省掉排序。实际执行 2.23 秒，`force index(a)` 只要 0.05 秒。

### 6.4 选错索引怎么办

**统计不准先 `analyze table` 重新统计；还不行再用 `force index` 指定、改写语句引导优化器，或者删掉被误用的索引、新建更合适的索引。**

|方法|做法|代价与局限|例子|
|---|---|---|---|
|**重新统计**|`analyze table t`，不重建表，只重算索引统计|只能纠正统计不准；行数估对了仍然选错时没用|6.3 第一个例子执行后，EXPLAIN 恢复走索引 `a`|
|**强制索引**|`SELECT * FROM t FORCE INDEX(a) WHERE …`|写法不优美，索引改名要改语句，换数据库可能不兼容；通常线上出了问题才加，还要测试、发布，不够及时|`USE INDEX` 只是建议，优化器仍可能不用；`FORCE INDEX` 才是强制|
|**改写语句引导**|让几个候选索引在排序等因素上打平，扫描行数重新成为主要依据|只在特定的数据和语义下成立，不通用|`ORDER BY b LIMIT 1` 改成 `ORDER BY b, a LIMIT 1`，两个索引都要排序，优化器改选 `a`；只有 `LIMIT 1` 时两种写法结果相同|
|**删或建索引**|新建更合适的索引，或删掉被误用、本来就没必要的索引|要和业务确认|真实案例中，被误选的索引常常本来就多余，删掉后优化器就选对了|

数据库的问题最好在数据库内部解决，`force index` 适合作为临时止血。8.0 起还能用 `ANALYZE TABLE … UPDATE HISTOGRAM` 给列建直方图，让优化器在索引统计之外多一份数据分布信息；8.4 起建直方图时加上 `AUTO UPDATE`，之后每次 `ANALYZE TABLE` 和自动重算统计信息时都会顺带更新。

## 7 哈希索引与全文索引

**B+ 树之外，MySQL 还有两类索引：哈希索引只做等值查找，InnoDB 里只有它自己维护的自适应哈希索引；全文索引用倒排索引回答“包含某个词”，补上 B+ 树做不了的 `LIKE '%词%'`。**

### 7.1 哈希索引与自适应哈希索引

**哈希索引只支持对全部索引列的等值查找；InnoDB 不让用户建哈希索引，但会给热点页自动建自适应哈希索引，等值查找多时有用，范围查询为主时可以关掉。**

哈希索引对每行的索引列算出一个哈希码，索引里存哈希码和指向行的指针。Memory 引擎显式支持哈希索引，这也是它的默认索引类型。查 `WHERE name = '张三'` 时先算出哈希值，找到行指针，再比对行里的值确认确实是“张三”。

|限制|原因|例子|
|---|---|---|
|**不能范围查询**|哈希值不保持键的顺序|`WHERE age > 18` 用不上|
|**不能排序**|同上|`ORDER BY name` 用不上|
|**不能只用部分列**|哈希值由全部索引列一起算出|`(name, age)` 上的哈希索引，对只查 `name` 的语句没用|
|**冲突多时变慢**|哈希值相同的记录挂成链表，要逐条比较，删除时也要遍历链表|—|
|**不能覆盖查询**|只存哈希值和行指针，不存列值|—|

在 B+ 树上模拟哈希索引，就是 5.3 里的 hash 列做法。

**自适应哈希索引**（Adaptive Hash Index，AHI）是 InnoDB 的自动优化：发现某个索引页总被同一种等值条件反复访问，就基于缓冲池里已有的 B+ 树页为它建哈希索引，把逐层查找变成一次哈希查找。它只加速等值查找，由引擎自己建、自己用，查询以范围查找为主时可以用 `innodb_adaptive_hash_index` 关掉；触发条件和怎么观察效果见[《MySQL体系结构》](1%20MySQL体系结构)。8.4.0 起这个参数默认关闭，要用得显式打开。

### 7.2 全文索引

**全文索引把文本切成词，记下“词 → 出现在哪些文档的什么位置”的倒排索引，用 `MATCH … AGAINST` 查询；中文没有空格分词，要建 ngram 全文索引。**

B+ 树支持前缀匹配 `LIKE '西湖%'`，但用户更常要的是“内容里包含某个词”，`LIKE '%西湖%'` 在 B+ 树上只能全表扫描。全文索引就是为这个准备的，InnoDB 从 5.6 开始支持。

**结构**：倒排索引（Inverted Index）有两种，一种只记“词 → 所在文档 ID”，另一种还记下词在文档里的位置。InnoDB 用后一种，所以能做邻近搜索，查两个词相距多远。

|部件|作用|
|---|---|
|**辅助表**（Auxiliary Table）|存“词 → (文档 ID, 位置)”，共 6 张，按词分区，持久化在磁盘上|
|**FTS Index Cache**|内存里的红黑树。事务提交时新分出的词先放这里，攒够了再批量写进辅助表，查询时先把对应的词合并进去再查|
|**FTS_DOC_ID**|把文档和词对应起来的列，类型是 `BIGINT UNSIGNED NOT NULL`，InnoDB 自动在上面建唯一索引；不定义时自动添加|
|**删除记录**|删除文档时辅助表里的记录不删，只把文档 ID 记进一张 DELETED 表，索引会越来越大，要用 `OPTIMIZE TABLE` 清理|

建索引和查询都落到 `users` 上，例如找地址里提到“西湖区”的用户：

```sql
ALTER TABLE users ADD FULLTEXT INDEX ft_address (address) WITH PARSER ngram;
SELECT id, name FROM users WHERE MATCH(address) AGAINST('西湖区');
```

|查询模式|写法|怎么匹配|
|---|---|---|
|**自然语言**（默认）|`AGAINST('西湖区')`|查包含这些词的文档，结果按相关性降序；相关性看词是否出现、出现几次、文档里有多少词、多少文档包含它|
|**布尔**|`AGAINST('+西湖 -滨江' IN BOOLEAN MODE)`|`+` 必须出现，`-` 必须不出现，`*` 前缀匹配，双引号表示短语，`@距离` 要求几个词相距不超过多少|
|**查询扩展**|`AGAINST('数据库' WITH QUERY EXPANSION)`|先查一轮，再用第一轮结果里的词再查一轮；适合关键词太短的场景，但容易带回不相关的结果|

- **中文分词用 ngram**：默认解析器靠空格切词，中文没有分隔符，所以要建索引时写 `WITH PARSER ngram`，按 n 个字一组切。n 由 `ngram_token_size` 设置，默认 2，取值 1～10，只能在启动时改。“西湖区”切成“西湖”“湖区”：自然语言模式查的是这两个词的并集，布尔模式则当成短语，要求文档里两个词连在一起出现。
- **哪些词不进索引**：停用词，以及长度在 `innodb_ft_min_token_size` 和 `innodb_ft_max_token_size`（InnoDB 默认 3 和 84）之外的词。ngram 解析器的停用词规则不同：只要切出来的词里包含停用词，整个词都不进索引；默认的停用词表是英文的，中文要自己建。
- **对优化器的影响**：语句里有 `MATCH … AGAINST` 且有全文索引时，优化器直接用全文索引，其他 `WHERE` 条件只能在全文检索返回后再过滤；全文索引不存列值，不能覆盖查询。
- **什么时候不用它**：改一段文本要更新其中每个词的索引项，写入代价大。数据量大、对搜索质量要求高的业务，搜索一般交给 Elasticsearch 这类搜索引擎，MySQL 只做存储。批量导入数据时，先导入再建全文索引更快。

## 参考资料

1. 林晓斌，[《MySQL 实战 45 讲》](https://time.geekbang.org/column/intro/100020801)：《04 | 深入浅出索引（上）》、《05 | 深入浅出索引（下）》、《09 | 普通索引和唯一索引，应该怎么选择？》、《10 | MySQL为什么有时候会选错索引？》、《11 | 怎么给字符串字段加索引？》、《13 | 为什么表数据删掉一半，表文件大小不变？》、《15 | 答疑文章（一）：日志和索引相关问题》、《16 | “order by”是怎么工作的？》、《18 | 为什么这些SQL语句逻辑相同，性能却差异巨大？》、《35 | join语句怎么优化？》
2. JavaGuide，[《JavaGuide（Java 面试 & 后端通用知识体系）》](https://javaguide.cn/)：《MySQL索引详解》、《MySQL索引失效场景总结》、《MySQL隐式转换造成索引失效》、《MySQL高性能优化规范建议总结》、《常见SQL优化手段总结》、《分布式 ID 生成方案详解：UUID、Snowflake、号段模式、Leaf 与 Tinyid 对比》
3. [MySQL 官方文档](https://dev.mysql.com/doc/)：8.0 参考手册《What Is New in MySQL 8.0》、《Range Optimization》、《CREATE INDEX Statement》、《ngram Full-Text Parser》；8.4 参考手册《What Is New in MySQL 8.4》、《Configuring the Merge Threshold for Index Pages》
4. 姜承尧，《MySQL 技术内幕：InnoDB 存储引擎（第 2 版）》
5. Baron Schwartz、Peter Zaitsev、Vadim Tkachenko，《高性能 MySQL（第 3 版）》
