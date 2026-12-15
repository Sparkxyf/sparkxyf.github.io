---
{"dg-publish":true,"permalink":"/技术/基础/缓存/1 Redis数据结构与线程模型/","tags":["Redis"],"dgShowToc":true,"dg-note-properties":{"tags":["Redis"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 470" width="900" height="470" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
  <title>Redis数据结构与线程模型：全文结构</title>
  <defs>
    <marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker>
    <marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker>
  </defs>
  <rect x="0.5" y="0.5" width="899" height="469" rx="10" fill="#ffffff" stroke="#e5e7eb"/>

  <!-- 标题 -->
  <rect x="20" y="14" width="860" height="46" rx="8" fill="#ffffff" stroke="#d1d5db"/>
  <text x="450" y="34" text-anchor="middle" font-size="15" font-weight="bold" fill="#1f2937">Redis 数据结构与线程模型：一条命令从网络到内存再回来</text>
  <text x="450" y="52" text-anchor="middle" font-size="12" fill="#6b7280">从左到右是 HGET user:1001 name 经过的路线，各列标出对应章节</text>

  <!-- 路线条 -->
  <rect x="20" y="76" width="88" height="24" rx="12" fill="#f9fafb" stroke="#9ca3af"/>
  <text x="64" y="92" text-anchor="middle" font-size="12" font-weight="bold" fill="#374151">客户端</text>
  <rect x="149" y="76" width="128" height="24" rx="12" fill="#fef3c7" stroke="#d97706"/>
  <text x="213" y="92" text-anchor="middle" font-size="11.5" fill="#92400e">① 收包、解析 RESP</text>
  <rect x="341" y="76" width="128" height="24" rx="12" fill="#fef3c7" stroke="#d97706"/>
  <text x="405" y="92" text-anchor="middle" font-size="11.5" fill="#92400e">② 查全局哈希表</text>
  <rect x="533" y="76" width="128" height="24" rx="12" fill="#fef3c7" stroke="#d97706"/>
  <text x="597" y="92" text-anchor="middle" font-size="11.5" fill="#92400e">③ 按类型执行命令</text>
  <rect x="725" y="76" width="128" height="24" rx="12" fill="#fef3c7" stroke="#d97706"/>
  <text x="789" y="92" text-anchor="middle" font-size="11.5" fill="#92400e">④ 按编码取出值</text>
  <line x1="108" y1="88" x2="147" y2="88" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
  <line x1="277" y1="88" x2="339" y2="88" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
  <line x1="469" y1="88" x2="531" y2="88" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>
  <line x1="661" y1="88" x2="723" y2="88" stroke="#d97706" stroke-width="1.5" marker-end="url(#e-amber)"/>

  <!-- 客户端列 -->
  <rect x="20" y="112" width="88" height="308" rx="8" fill="#f9fafb" stroke="#9ca3af"/>
  <text x="64" y="134" text-anchor="middle" font-size="12" font-weight="bold" fill="#374151">发出</text>
  <text x="64" y="156" text-anchor="middle" font-size="11" fill="#4b5563">HGET</text>
  <text x="64" y="172" text-anchor="middle" font-size="11" fill="#4b5563">user:1001</text>
  <text x="64" y="188" text-anchor="middle" font-size="11" fill="#4b5563">name</text>
  <text x="64" y="232" text-anchor="middle" font-size="11" fill="#6b7280">编成</text>
  <text x="64" y="248" text-anchor="middle" font-size="11" fill="#6b7280">RESP 数组</text>
  <text x="64" y="364" text-anchor="middle" font-size="12" font-weight="bold" fill="#374151">收到</text>
  <text x="64" y="386" text-anchor="middle" font-size="11" fill="#4b5563">"Tom"</text>

  <!-- A：第 4 章 -->
  <rect x="128" y="112" width="170" height="308" rx="8" fill="#eff6ff" stroke="#93c5fd"/>
  <text x="213" y="133" text-anchor="middle" font-size="13" font-weight="bold" fill="#1e3a8a">4 线程模型与 IO</text>
  <text x="213" y="151" text-anchor="middle" font-size="11" fill="#6b7280">命令只在主线程执行</text>
  <g font-size="11" fill="#4b5563" text-anchor="middle">
    <rect x="138" y="162" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="213" y="178" font-size="12.5" font-weight="bold" fill="#1f2937">epoll 事件循环</text>
    <text x="213" y="193">文件事件 + 时间事件</text>
    <rect x="138" y="204" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="213" y="220" font-size="12.5" font-weight="bold" fill="#1f2937">RESP 协议</text>
    <text x="213" y="235">默认 RESP2 · 可选 RESP3</text>
    <rect x="138" y="246" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="213" y="262" font-size="12.5" font-weight="bold" fill="#1f2937">IO 线程</text>
    <text x="213" y="277">6.0 分发 · 8.0 独立循环</text>
    <rect x="138" y="288" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="213" y="304" font-size="12.5" font-weight="bold" fill="#1f2937">后台线程 · 子进程</text>
    <text x="213" y="319">bio 三类 · fork 持久化</text>
    <rect x="138" y="330" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="213" y="346" font-size="12.5" font-weight="bold" fill="#1f2937">单线程为什么快</text>
    <text x="213" y="361">内存 · 多路复用 · 无锁</text>
  </g>

  <!-- B：第 1 章 -->
  <rect x="320" y="112" width="170" height="308" rx="8" fill="#ecfdf5" stroke="#6ee7b7"/>
  <text x="405" y="133" text-anchor="middle" font-size="13" font-weight="bold" fill="#065f46">1 键值数据库的基本架构</text>
  <text x="405" y="151" text-anchor="middle" font-size="11" fill="#6b7280">全局表按 key 找到值</text>
  <g font-size="11" fill="#4b5563" text-anchor="middle">
    <rect x="330" y="162" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="405" y="178" font-size="12.5" font-weight="bold" fill="#1f2937">四个模块</text>
    <text x="405" y="193">访问 · 索引 · 操作 · 存储</text>
    <rect x="330" y="204" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="405" y="220" font-size="12.5" font-weight="bold" fill="#1f2937">全局哈希表</text>
    <text x="405" y="235">SDS key → redisObject</text>
    <rect x="330" y="246" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="405" y="262" font-size="12.5" font-weight="bold" fill="#1f2937">redisObject</text>
    <text x="405" y="277">type · encoding · lru</text>
    <rect x="330" y="288" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="405" y="304" font-size="12.5" font-weight="bold" fill="#1f2937">kvstore · kvobj</text>
    <text x="405" y="319">7.4 按槽分表 · 8.2 合并</text>
    <rect x="330" y="330" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="405" y="346" font-size="12.5" font-weight="bold" fill="#1f2937">启动流程</text>
    <text x="405" y="361">配置、建库、加载、循环</text>
  </g>

  <!-- C：第 3 章 -->
  <rect x="512" y="112" width="170" height="308" rx="8" fill="#eff6ff" stroke="#93c5fd"/>
  <text x="597" y="133" text-anchor="middle" font-size="13" font-weight="bold" fill="#1e3a8a">3 数据类型与典型场景</text>
  <text x="597" y="151" text-anchor="middle" font-size="11" fill="#6b7280">按要做的操作选类型</text>
  <g font-size="11" fill="#4b5563" text-anchor="middle">
    <rect x="522" y="162" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="597" y="178" font-size="12.5" font-weight="bold" fill="#1f2937">五种基本类型</text>
    <text x="597" y="193">缓存 · 计数 · 排行 · 去重</text>
    <rect x="522" y="204" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="597" y="220" font-size="12.5" font-weight="bold" fill="#1f2937">Bitmap · HLL · GEO</text>
    <text x="597" y="235">二值 · 基数 · 位置</text>
    <rect x="522" y="246" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="597" y="262" font-size="12.5" font-weight="bold" fill="#1f2937">四类统计 · 时间序列</text>
    <text x="597" y="277">聚合 · 排序 · 二值 · 基数</text>
    <rect x="522" y="288" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="597" y="304" font-size="12.5" font-weight="bold" fill="#1f2937">消息队列</text>
    <text x="597" y="319">List · Stream · Pub/Sub</text>
    <rect x="522" y="330" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="597" y="346" font-size="12.5" font-weight="bold" fill="#1f2937">延时任务</text>
    <text x="597" y="361">ZSet 轮询，不用过期事件</text>
    <rect x="522" y="372" width="150" height="38" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
    <text x="597" y="388" font-size="12.5" font-weight="bold" fill="#1f2937">8.0 内置类型</text>
    <text x="597" y="403">JSON · 时序 · 概率 · 向量</text>
  </g>

  <!-- D：第 2 章 -->
  <rect x="704" y="112" width="170" height="308" rx="8" fill="#ecfdf5" stroke="#6ee7b7"/>
  <text x="789" y="133" text-anchor="middle" font-size="13" font-weight="bold" fill="#065f46">2 底层数据结构</text>
  <text x="789" y="151" text-anchor="middle" font-size="11" fill="#6b7280">小用紧凑结构，大用指针结构</text>
  <g font-size="11" fill="#4b5563" text-anchor="middle">
    <rect x="714" y="162" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="789" y="178" font-size="12.5" font-weight="bold" fill="#1f2937">SDS</text>
    <text x="789" y="193">int · embstr ≤44B · raw</text>
    <rect x="714" y="204" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="789" y="220" font-size="12.5" font-weight="bold" fill="#1f2937">dict</text>
    <text x="789" y="235">两张表 · 渐进式 rehash</text>
    <rect x="714" y="246" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="789" y="262" font-size="12.5" font-weight="bold" fill="#1f2937">intset · listpack</text>
    <text x="789" y="277">连续内存，阈值内 O(N)</text>
    <rect x="714" y="288" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="789" y="304" font-size="12.5" font-weight="bold" fill="#1f2937">quicklist</text>
    <text x="789" y="319">listpack 节点的双向链表</text>
    <rect x="714" y="330" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="789" y="346" font-size="12.5" font-weight="bold" fill="#1f2937">跳表 → B+ 树</text>
    <text x="789" y="361">8.12 起大 ZSet 用 B+ 树</text>
    <rect x="714" y="372" width="150" height="38" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
    <text x="789" y="388" font-size="12.5" font-weight="bold" fill="#1f2937">Radix Tree</text>
    <text x="789" y="403">Stream：rax + listpack</text>
  </g>

  <!-- 回程 -->
  <polyline points="789,420 789,446 64,446 64,424" fill="none" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
  <rect x="246" y="436" width="408" height="20" fill="#ffffff"/>
  <text x="450" y="450" text-anchor="middle" font-size="11.5" fill="#374151">⑤ 回复 $3\r\nTom\r\n 写进输出缓冲区，由事件循环发回客户端</text>
</svg>


|章节|说明|
|---|---|
|**1 键值数据库的基本架构**|Redis 由网络框架收命令，全局哈希表按 key 找值，值包在 redisObject 里记下类型和编码，持久化模块只负责把内存数据备份到磁盘；数据常驻内存是它快的前提。|
|**2 底层数据结构**|每种类型都备有紧凑和高效两套编码：元素少、值短时用 listpack、intset、embstr 这类连续内存省空间，超过阈值就转成哈希表、quicklist、跳表（8.12 起 B+ 树）这类指针结构，换取稳定的复杂度。|
|**3 数据类型与典型场景**|选类型看要做的操作：对象用 Hash，计数和锁用 String，排行用 ZSet，去重和集合运算用 Set，二值和基数统计用 Bitmap、HyperLogLog，消息用 Stream；8.0 起 JSON、时间序列、概率结构也成了内置类型。|
|**4 线程模型与 IO**|“单线程”只指命令由主线程逐条执行；主线程用 epoll 事件循环服务所有连接，关闭文件、刷盘、释放内存交给后台线程，网络读写和解析可以交给 IO 线程，8.0 起每个 IO 线程有自己的事件循环。|

## 1 键值数据库的基本架构

**Redis 是数据常驻内存的键值数据库：网络框架接收命令，全局哈希表按 key 找到值，值包在 redisObject 里、按类型和大小选底层编码，磁盘上的 RDB、AOF 只是备份。**

全篇跟着下面这组通用 key 走，主线是最后一条命令 `HGET user:1001 name` 从网络进来、在内存里找到值、再写回客户端的全过程。

```
HSET  user:1001 name "Tom" age 28 city "Beijing"   -- 用户资料，Hash
SET   counter:1001 100                             -- 计数器，String
ZADD  leaderboard 3520 1001 2890 1002              -- 排行榜，ZSet：分数是得分，成员是用户 ID
PFADD uv:page:1001 user:42 user:43                 -- 页面访客数，HyperLogLog
HGET  user:1001 name                               -- 主线命令，返回 "Tom"
```

### 1.1 一个键值数据库包含什么

**最简单的键值数据库也要有访问框架、索引、操作和存储四个模块；Redis 用网络服务加 RESP 协议做访问框架，用全局哈希表做索引，数据放在内存里，持久化文件只在重启时用来恢复。**

|模块|做什么|Redis 的做法|例子|
|---|---|---|---|
|**访问框架**|接收请求、解析参数、返回结果|网络服务，客户端通过 TCP（默认端口 6379）或 Unix socket 连接，请求和回复用 **RESP**（REdis Serialization Protocol）编码|客户端把 `HGET user:1001 name` 编成 RESP 发过来|
|**索引模块**|根据 key 找到 value 在哪|每个数据库一张全局哈希表，按 key 查找 O(1)|在全局表里找到 `user:1001` 对应的 Hash 对象|
|**操作模块**|执行读、写、删、扫描和各类型专有的命令|命令表里每个命令对应一个实现函数，校验参数个数和权限后调用|`hgetCommand` 在 Hash 里取出 `name`|
|**存储模块**|分配内存，把数据保存下来|Linux 上默认用 jemalloc 分配内存；RDB 快照和 AOF 日志落盘，重启时加载|宕机重启后从 AOF 恢复 `counter:1001`|

**为什么索引用哈希表？** 索引怎么选取决于数据放在哪。数据在磁盘上时要尽量少读盘、还要支持范围查询，所以 MySQL 用 B+ 树，RocksDB 用跳表加 LSM 树；Redis 的数据全在内存里，没有磁盘 IO 要省，键值访问又以按 key 点查为主，O(1) 的哈希表最合适。范围查询交给值这一层的有序结构（ZSet）去做。

在这四个模块之外，Redis 还多了丰富的值类型（第 2、3 章）、过期与淘汰、持久化（见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)）、主从复制和集群（见[《Redis高可用与集群》](3%20Redis高可用与集群)）。它常被拿来和 Memcached 比较：

|对比项|Redis|Memcached|例子|
|---|---|---|---|
|**值的类型**|String、Hash、List、Set、ZSet 等十几种|只有字符串|排行榜用 `ZINCRBY` 直接累加分数；Memcached 只能整值读出、改完再写回|
|**持久化**|RDB、AOF|无，重启即清空|Redis 重启后从 AOF 恢复，缓存不必全部重新预热|
|**集群**|3.0 起有原生 Cluster|没有原生集群，靠客户端分片|Redis Cluster 按 16384 个槽分片，节点增减时迁移槽|
|**线程模型**|命令执行单线程，6.0 起网络读写可以多线程|多线程|一个 Memcached 实例就能用满多核，Redis 要靠多实例或 Cluster|
|**附加功能**|Pub/Sub、Lua 脚本、事务、Stream|无|用 Lua 把“比较后删除”做成一个原子操作|

Redis 一般不拿来当主库：内存比磁盘贵得多，AOF 按秒刷盘时宕机仍可能丢最近一秒的写。

一条命令在这四个模块里的路线如下，后面三节看全局哈希表、redisObject 和启动过程，网络那一段放到第 4 章。

```
客户端 ──RESP──► 访问框架：epoll 事件循环读到请求（第 4 章）
                   │ 解析出 argv = [HGET, user:1001, name]
                   ▼
                 操作模块：查命令表，调用 hgetCommand
                   │ 在 db0 的全局哈希表里找 "user:1001"（1.2）
                   ▼
                 redisObject{type=hash, encoding=listpack}（1.3）
                   │ 按编码在 listpack 里顺序找 field "name"（第 2 章）
                   ▼
                 回复 "$3\r\nTom\r\n" 写进输出缓冲区 ──► 发回客户端
```

### 1.2 全局哈希表：从 key 找到值

**每个数据库用一张全局哈希表保存全部键值对：表项里的 key 是 SDS 字符串，value 指向一个 redisObject；按 key 查找是 O(1)，代价是表变大时要 rehash（见 2.2）。**

Redis 默认有 16 个数据库（`databases 16`），用 `SELECT` 切换；Cluster 模式只能用 0 号库。每个库是一个 `redisDb`：

|字段|存什么|例子|
|---|---|---|
|**keys**|全部键值对，7.4 以前是一个 `dict`，7.4 起由 `kvstore` 管理|`user:1001` → Hash 对象|
|**expires**|设了过期时间的 key → 过期时间戳（毫秒）|`EXPIRE counter:1001 60` 后这里多一项|
|**blocking_keys**|有客户端阻塞等待的 key → 等它的客户端|消费者执行 `BLPOP queue 0` 时登记在这里|
|**ready_keys**|阻塞等待的 key 刚收到数据，本轮要唤醒客户端|生产者 `LPUSH queue x` 后放进来|
|**watched_keys**|被 `WATCH` 的 key → 监视它的客户端|事务前 `WATCH counter:1001`|
|**id、avg_ttl**|库编号、平均剩余存活时间|`INFO keyspace` 里的 `avg_ttl`|

全局表就是 2.2 讲的 dict：一个桶数组，每个桶挂一条 **dictEntry** 链表。

```
db0.keys（dict）
 桶数组
 [0] ─► NULL
 [1] ─► dictEntry{ key ─► SDS "user:1001"
                   v   ─► redisObject{type=hash,   encoding=listpack} ─► listpack
                   next─► dictEntry{ key ─► SDS "counter:1001"
                                     v   ─► redisObject{type=string, encoding=int, ptr=100} } }
 [2] ─► dictEntry{ key ─► SDS "leaderboard", v ─► redisObject{type=zset, encoding=listpack} }
 [3] ─► ...
```

dictEntry 有三个 8 字节字段：`key`、`v`、`next`，共 24 字节，jemalloc 按 32 字节分配。`v` 是联合体，可以放指针，也可以直接放 64 位整数或 double，expires 表就把过期时间直接存在里面，不再另建对象。key 存的是 SDS 而不是 redisObject：命令参数在解析阶段是 redisObject，写进全局表时只复制它的字符串。两个 key 落进同一个桶时用链表串起来，新表项插在链表头上；链越来越长时查找退化，这时要扩容（见 2.2）。

7.4 起全局表由 `kvstore` 管理：单机模式下仍是一张 dict；Cluster 模式下按槽拆成 16384 张小 dict，用到才创建、空了就释放，统计和遍历某个槽的 key 不必扫全表。

8.2 起 key 和值合进同一个对象 **kvobj**：redisObject 后面直接跟着 key 的 SDS，有过期时间时再多 8 字节存过期时间，短字符串值也嵌在同一块内存里；全局表里不再分别存 key 和值，省掉了单独存 key 的那份内存。

### 1.3 redisObject：值的统一外壳

**所有值都包在 16 字节的 redisObject 里：type 记对外的类型，encoding 记对内的编码，lru 记访问时间或频率，refcount 记引用数，ptr 指向数据；类型和编码分开，同一个类型才能按数据大小换编码。**

|字段|大小|作用|例子|
|---|---|---|---|
|**type**|4 位|对外的类型：string、list、set、zset、hash、stream，以及模块自定义的类型|`TYPE user:1001` 返回 `hash`|
|**encoding**|4 位|底层编码，如 int、embstr、listpack、hashtable、skiplist|`OBJECT ENCODING user:1001` 返回 `listpack`|
|**lru**|24 位|LRU 策略下记最近访问时间；LFU 策略下高 16 位记分钟级时间、低 8 位记访问频率|`OBJECT IDLETIME`、`OBJECT FREQ`|
|**refcount**|4 字节|引用计数，降到 0 时释放；共享对象的计数固定为最大值，永不释放|`OBJECT REFCOUNT`|
|**ptr**|8 字节|指向底层数据；int 编码时直接存整数本身|`counter:1001` 的 100 就存在 ptr 里|

0 到 9999 这一万个整数在启动时就建好了共享对象（`OBJ_SHARED_INTEGERS 10000`），`SET counter:1001 100` 时 value 直接指向共享的 100，不再分配内存。设了 `maxmemory` 且淘汰策略是 LRU 或 LFU 时不用共享整数，因为每个对象要记自己的 lru。lru 字段怎么参与淘汰见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)。

**为什么要把类型和编码分开？** 命令只认类型，编码对客户端透明。以 `HGET` 为例，取值的逻辑大致是：

```
robj *o = lookupKeyRead(db, key);         // 在全局哈希表里找
if (o == NULL)            回复 nil
if (o->type != OBJ_HASH)  回复 WRONGTYPE 错误
if (o->encoding == OBJ_ENCODING_LISTPACK)
    从头遍历 listpack 找 field，找到就取紧跟着的 value
else  /* OBJ_ENCODING_HT */
    在这个 Hash 自己的 dict 里按 field 查
```

类型检查保证对 String 执行 `HGET` 会报错；编码分支让 Redis 能在数据少时用省内存的结构，数据多了再悄悄换掉，客户端不用改任何代码。

8.2 起 refcount 改成位段，腾出 `iskvobj`、`expirable` 两个标志位给 kvobj 用，整个结构仍是 16 字节。

### 1.4 服务启动做了什么

**redis-server 启动时先装默认配置、读配置文件，再建好数据库和监听 socket、启动后台线程，接着从 AOF 或 RDB 加载数据，最后进入事件循环，从这时起才正常处理命令。**

|步骤|函数|做什么|例子|
|---|---|---|---|
|**1 默认配置**|`initServerConfig`|给各项配置填默认值|端口 6379、`hz 10`、`maxclients 10000`|
|**2 读配置**|`loadServerConfig`|读配置文件，命令行参数覆盖文件里的同名项|`redis-server redis.conf --port 6380` 最终监听 6380|
|**3 初始化**|`initServer`|创建共享对象、事件循环（容量是 maxclients 加 128）、各个 redisDb；监听端口，把监听 socket 的可读事件交给 `acceptTcpHandler`；注册 serverCron 时间事件|`databases 16` 时建 16 个库|
|**4 后台线程**|`InitServerLast`|`bioInit` 启动 3 个后台线程；6.0 起 `initThreadedIO` 启动 IO 线程|`io-threads 4` 时多出 3 个 IO 线程|
|**5 加载数据**|`loadDataFromDisk`|开了 AOF 就只加载 AOF，否则加载 RDB|数据量大时要加载几十秒，期间命令会收到 `-LOADING` 错误|
|**6 事件循环**|`aeMain`|循环等待事件，处理命令和定时任务，直到关闭|`SHUTDOWN` 后退出循环|

## 2 底层数据结构

**每种类型都备有紧凑和高效两套编码：元素少、值短时用 listpack、intset、embstr 这类连续内存的结构省空间，超过阈值就转成哈希表、quicklist、跳表（8.12 起 B+ 树）这类指针结构，换取稳定的复杂度。**

指针结构的问题是“账外开销”大：哈希表每个元素要一个 32 字节的 dictEntry，跳表每个节点还要一组前进指针，存的若是 `age=28` 这样的小数据，指针比数据本身还大。紧凑结构把元素一个挨一个放进一块连续内存，没有指针，CPU 缓存也友好，代价是查找、插入要 O(N) 地顺序扫。所以元素少时用紧凑结构，扫几十个元素和查一次哈希表差不多快；元素多了就换成指针结构。各类型的对应关系和阈值在 2.8 汇总。

### 2.1 SDS 与字符串的三种编码

**Redis 的字符串是自己实现的 SDS（Simple Dynamic String）：头部记长度和容量，取长度 O(1)、二进制安全、追加时自动扩容并预留空间；String 值再按内容选 int、embstr（不超过 44 字节）或 raw 三种编码。**

C 语言的字符串是以 `\0` 结尾的字符数组，直接拿来用有几个问题：

|问题|C 字符串|SDS|例子|
|---|---|---|---|
|**取长度**|`strlen` 要遍历到 `\0`，O(N)|读头部的 `len`，O(1)|`STRLEN` 对 1MB 的值也是常数时间|
|**二进制安全**|遇到 `\0` 就认为结束，存不了图片、序列化数据|按 `len` 读，内容里可以有 `\0`；末尾仍补一个 `\0`，方便复用部分 C 函数|缓存一段 protobuf 序列化后的用户对象|
|**追加越界**|调用方自己保证空间，忘了就缓冲区溢出|`sdsMakeRoomFor` 检查容量，不够自动扩|`APPEND` 不会写坏相邻内存|
|**频繁修改**|每次变长都要重新分配|扩容时预留：新长度小于 1MB 时翻倍，否则多给 1MB；缩短时不立即释放|对同一个 key 反复 `APPEND`，大部分次数不用重新分配|

SDS 的指针指向 `buf`，头部在它前面，所以 SDS 能直接当 `char *` 传给 C 函数。3.2 起头部按长度分五种，结构体用 `__attribute__((packed))` 取消对齐填充，`s[-1]` 就能读到 flags，进而知道头部类型：

```
            sdshdr8 头部（3 字节）          buf
        ┌────────┬────────┬────────┬─────────────────────┬────┐
        │ len 1B │alloc 1B│flags 1B│ u s e r : 1 0 0 1   │ \0 │
        └────────┴────────┴────────┴─────────────────────┴────┘
                                    ▲ SDS 指针指向这里，s[-1] 就是 flags
```

|头部类型|len、alloc 的宽度|头部大小|用于多长的字符串|例子|
|---|---|---|---|---|
|**sdshdr5**|没有这两个字段，长度存在 flags 的高 5 位|1 字节|小于 32 字节的非空串；要追加时先换成 sdshdr8|全局表里的短 key|
|**sdshdr8**|各 1 字节|3 字节|小于 256 字节|embstr 里的值|
|**sdshdr16**|各 2 字节|5 字节|小于 64KB|一篇文章的正文|
|**sdshdr32**|各 4 字节|9 字节|小于 4GB|缓存的一张 2MB 图片|
|**sdshdr64**|各 8 字节|17 字节|4GB 及以上|只在调大 `proto-max-bulk-len` 后才可能出现|

`len` 是已用长度，`alloc` 是不含头部和结尾 `\0` 的容量，二者之差就是剩余空间；3.2 以前头部固定是 `len`、`free` 两个 4 字节整数。

String 类型在 SDS 之上再分三种编码：

|编码|什么时候用|内存布局|例子|
|---|---|---|---|
|**int**|值是能用 64 位有符号整数表示的数字|整数直接存在 redisObject 的 ptr 里，没有 SDS|`SET counter:1001 100`|
|**embstr**|字符串不超过 44 字节|redisObject 和 SDS 一次分配、连续存放，只读|`SET session:8f3a "user:1001"`（9 字节）|
|**raw**|超过 44 字节，或对 embstr 做了修改|redisObject 和 SDS 分两次分配，各占一块内存|一段 200 字节的描述；对 embstr 执行 `APPEND` 后|

**为什么是 44 字节？** embstr 想把对象头和字符串塞进 jemalloc 的一个 64 字节档：64 减去 redisObject 的 16 字节、sdshdr8 头的 3 字节、结尾 `\0` 的 1 字节，正好剩 44。3.0 的 SDS 头是 8 字节，同样的算法得到 39，所以老资料写 39 字节。embstr 一次分配、一次释放，数据和对象头在同一个缓存行附近，比 raw 少一次内存分配和一次指针跳转。它是只读的，`APPEND`、`SETRANGE` 这类修改会先把它转成 raw，转了就不再变回。

jemalloc 并不严格按 2 的幂分配，而是按一组固定的档位（8、16、32、48、64、80……字节）向上取整，24 字节的 dictEntry 落在 32 字节档，40 字节的请求落在 48 字节档。小对象的元数据开销和省内存的写法见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)。

### 2.2 dict 与渐进式 rehash

**dict 是链式哈希表，带两张桶数组做渐进式 rehash：扩容时不一次搬完，而是每次增删改查顺带搬一个桶，serverCron 空闲时再每次搬 1 毫秒，把搬迁成本摊到很多次操作里，主线程不会被一次大搬迁卡住。**

全局表、expires 表、hashtable 编码的 Hash 和 Set、8.10 及以前大 ZSet 里的成员索引，用的都是 dict。7.0 起它的结构是：

|字段|作用|例子|
|---|---|---|
|**type**|哈希函数、key 比较、key 和值的释放函数等回调|全局表用 SipHash 算 SDS 的哈希值|
|**ht_table[2]**|两张桶数组；平时只用 `[0]`，rehash 时 `[1]` 是新表|`[0]` 有 4 个桶，扩容时 `[1]` 分配 8 个|
|**ht_used[2]**|两张表各有多少个元素|`ht_used[0] = 4`|
|**ht_size_exp[2]**|表大小的指数，大小总是 2 的幂|`ht_size_exp[0] = 2` 表示 4 个桶|
|**rehashidx**|-1 表示没在 rehash，否则是下一个要搬的桶|`rehashidx = 2` 表示桶 0、1 已搬完|
|**pauserehash**|大于 0 时暂停 rehash|有安全迭代器在遍历时|

7.0 以前，这几项分别放在两个 `dictht` 结构里（`ht[0]`、`ht[1]`，各有 `table`、`size`、`sizemask`、`used`），7.0 把它们拆进 dict 本身，省掉一层结构。key 落在哪个桶由 `hash & (size - 1)` 决定，所以表大小必须是 2 的幂。

**什么时候扩容、缩容：**

|情况|扩容条件|缩容条件|例子|
|---|---|---|---|
|**没有子进程**|元素数 ≥ 桶数（负载因子 ≥ 1）|元素数 ≤ 桶数的 1/8（7.4 起）|4 个桶装满 4 个 key 后，插第 5 个时扩到 8 个桶|
|**有 RDB 或 AOF 重写子进程**|负载因子 ≥ 4 才扩（7.4 以前是大于 5）|元素数 ≤ 桶数的 1/32（7.4 起）|`BGSAVE` 期间批量写入，表会先变得很挤|
|**在子进程里**|禁止|禁止|子进程只读内存，不改表|

新表的大小是能装下“元素数加 1”的最小 2 的幂，从负载因子 1 扩容时就是翻倍；初始大小是 4。有子进程时推迟扩容，是为了少改内存页、减少写时复制（fork 和写时复制见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)）；但已经开始的 rehash 会继续，表挤到强制倍数时也照样扩。7.4 以前缩容由 serverCron 检查，使用率低于 10% 才缩；7.4 把缩容挪进 dict 自己，阈值改成上表的 1/8。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 488" width="900" height="488" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
  <title>渐进式 rehash：从 4 个桶扩到 8 个桶</title>
  <defs>
    <marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker>
    <marker id="e-amber" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#d97706"/></marker>
  </defs>
  <rect x="0.5" y="0.5" width="899" height="487" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
  <rect x="20" y="14" width="860" height="46" rx="8" fill="#ffffff" stroke="#d1d5db"/>
  <text x="450" y="34" text-anchor="middle" font-size="15" font-weight="bold" fill="#1f2937">渐进式 rehash：把一次大搬迁拆进每一次操作</text>
  <text x="450" y="52" text-anchor="middle" font-size="12" fill="#6b7280">以 4 个桶扩到 8 个桶为例；k1～k5 是 key，桶下面挂的是 dictEntry 链表</text>
  <rect x="20" y="76" width="280" height="300" rx="8" fill="#f9fafb" stroke="#d1d5db"/>
  <text x="160" y="97" text-anchor="middle" font-size="13" font-weight="bold" fill="#1f2937">① 开始扩容</text>
  <text x="160" y="115" text-anchor="middle" font-size="11" fill="#6b7280">插入 k5 时 used=4，达到 size=4</text>
  <text x="40" y="139" font-size="11.5" font-weight="bold" fill="#1e3a8a">ht_table[0]  size=4</text>
  <rect x="40" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="55" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">0</text>
  <rect x="70" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="85" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">1</text>
  <rect x="100" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="115" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">2</text>
  <rect x="130" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="145" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">3</text>
  <line x1="55" y1="172" x2="55" y2="183" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="42" y="184" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="55" y="198" text-anchor="middle" font-size="11" fill="#1f2937">k1</text>
  <line x1="85" y1="172" x2="85" y2="183" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="72" y="184" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="85" y="198" text-anchor="middle" font-size="11" fill="#1f2937">k2</text>
  <line x1="115" y1="172" x2="115" y2="183" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="102" y="184" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="115" y="198" text-anchor="middle" font-size="11" fill="#1f2937">k3</text>
  <line x1="115" y1="204" x2="115" y2="213" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="102" y="214" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="115" y="228" text-anchor="middle" font-size="11" fill="#1f2937">k4</text>
  <text x="40" y="259" font-size="11.5" font-weight="bold" fill="#065f46">ht_table[1]  size=8（新分配）</text>
  <rect x="40" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="55" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">0</text>
  <rect x="70" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="85" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">1</text>
  <rect x="100" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="115" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">2</text>
  <rect x="130" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="145" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">3</text>
  <rect x="160" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="175" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">4</text>
  <rect x="190" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="205" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">5</text>
  <rect x="220" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="235" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">6</text>
  <rect x="250" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="265" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">7</text>
  <line x1="205" y1="292" x2="205" y2="303" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="192" y="304" width="26" height="20" rx="4" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
  <text x="205" y="318" text-anchor="middle" font-size="11" fill="#1f2937">k5</text>
  <text x="160" y="348" text-anchor="middle" font-size="11" fill="#4b5563">分配 8 个桶的新表，新 key k5 只写进 [1]</text>
  <text x="160" y="364" text-anchor="middle" font-size="11" fill="#4b5563">旧表 [0] 从此只减不增</text>
  <rect x="310" y="76" width="280" height="300" rx="8" fill="#f9fafb" stroke="#d1d5db"/>
  <text x="450" y="97" text-anchor="middle" font-size="13" font-weight="bold" fill="#1f2937">② 搬迁中</text>
  <text x="450" y="115" text-anchor="middle" font-size="11" fill="#6b7280">rehashidx = 2（橙框是下一个要搬的桶）</text>
  <text x="330" y="139" font-size="11.5" font-weight="bold" fill="#1e3a8a">ht_table[0]  size=4</text>
  <rect x="330" y="146" width="30" height="26" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1"/>
  <text x="345" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">0</text>
  <rect x="360" y="146" width="30" height="26" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1"/>
  <text x="375" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">1</text>
  <rect x="390" y="146" width="30" height="26" fill="#ffffff" stroke="#d97706" stroke-width="2"/>
  <text x="405" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">2</text>
  <rect x="420" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="435" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">3</text>
  <line x1="405" y1="172" x2="405" y2="183" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="392" y="184" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="405" y="198" text-anchor="middle" font-size="11" fill="#1f2937">k3</text>
  <line x1="405" y1="204" x2="405" y2="213" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="392" y="214" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="405" y="228" text-anchor="middle" font-size="11" fill="#1f2937">k4</text>
  <text x="330" y="259" font-size="11.5" font-weight="bold" fill="#065f46">ht_table[1]  size=8</text>
  <rect x="330" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="345" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">0</text>
  <rect x="360" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="375" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">1</text>
  <rect x="390" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="405" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">2</text>
  <rect x="420" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="435" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">3</text>
  <rect x="450" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="465" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">4</text>
  <rect x="480" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="495" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">5</text>
  <rect x="510" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="525" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">6</text>
  <rect x="540" y="266" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="555" y="283" text-anchor="middle" font-size="10" fill="#9ca3af">7</text>
  <line x1="375" y1="292" x2="375" y2="303" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="362" y="304" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="375" y="318" text-anchor="middle" font-size="11" fill="#1f2937">k2</text>
  <line x1="465" y1="292" x2="465" y2="303" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="452" y="304" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="465" y="318" text-anchor="middle" font-size="11" fill="#1f2937">k1</text>
  <line x1="495" y1="292" x2="495" y2="303" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="482" y="304" width="26" height="20" rx="4" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
  <text x="495" y="318" text-anchor="middle" font-size="11" fill="#1f2937">k5</text>
  <text x="450" y="348" text-anchor="middle" font-size="11" fill="#4b5563">桶 0、1 已整条搬走，k3、k4 还在旧表</text>
  <text x="450" y="364" text-anchor="middle" font-size="11" fill="#4b5563">查找、删除先查 [0]，再查 [1]</text>
  <rect x="600" y="76" width="280" height="300" rx="8" fill="#f9fafb" stroke="#d1d5db"/>
  <text x="740" y="97" text-anchor="middle" font-size="13" font-weight="bold" fill="#1f2937">③ 搬迁完成</text>
  <text x="740" y="115" text-anchor="middle" font-size="11" fill="#6b7280">rehashidx = -1</text>
  <text x="620" y="139" font-size="11.5" font-weight="bold" fill="#1e3a8a">ht_table[0]  size=8（原来的 [1]）</text>
  <rect x="620" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="635" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">0</text>
  <rect x="650" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="665" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">1</text>
  <rect x="680" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="695" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">2</text>
  <rect x="710" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="725" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">3</text>
  <rect x="740" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="755" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">4</text>
  <rect x="770" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="785" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">5</text>
  <rect x="800" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="815" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">6</text>
  <rect x="830" y="146" width="30" height="26" fill="#ffffff" stroke="#9ca3af" stroke-width="1"/>
  <text x="845" y="163" text-anchor="middle" font-size="10" fill="#9ca3af">7</text>
  <line x1="665" y1="172" x2="665" y2="183" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="652" y="184" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="665" y="198" text-anchor="middle" font-size="11" fill="#1f2937">k2</text>
  <line x1="695" y1="172" x2="695" y2="183" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="682" y="184" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="695" y="198" text-anchor="middle" font-size="11" fill="#1f2937">k3</text>
  <line x1="755" y1="172" x2="755" y2="183" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="742" y="184" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="755" y="198" text-anchor="middle" font-size="11" fill="#1f2937">k1</text>
  <line x1="785" y1="172" x2="785" y2="183" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="772" y="184" width="26" height="20" rx="4" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
  <text x="785" y="198" text-anchor="middle" font-size="11" fill="#1f2937">k5</text>
  <line x1="815" y1="172" x2="815" y2="183" stroke="#4b5563" stroke-width="1.2" marker-end="url(#e-gray)"/>
  <rect x="802" y="184" width="26" height="20" rx="4" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="815" y="198" text-anchor="middle" font-size="11" fill="#1f2937">k4</text>
  <text x="620" y="259" font-size="11.5" font-weight="bold" fill="#065f46">ht_table[1]  已清空</text>
  <rect x="620" y="266" width="240" height="26" fill="#ffffff" stroke="#d1d5db" stroke-dasharray="4 3"/>
  <text x="740" y="283" text-anchor="middle" font-size="11" fill="#9ca3af">不占内存，等下次扩容或缩容</text>
  <text x="740" y="348" text-anchor="middle" font-size="11" fill="#4b5563">[0] 搬空后释放，[1] 改名为 [0]</text>
  <text x="740" y="364" text-anchor="middle" font-size="11" fill="#4b5563">下次扩容时再分配新的 [1]</text>
  <line x1="300" y1="226" x2="309" y2="226" stroke="#d97706" stroke-width="1.6" marker-end="url(#e-amber)"/>
  <line x1="590" y1="226" x2="599" y2="226" stroke="#d97706" stroke-width="1.6" marker-end="url(#e-amber)"/>
  <rect x="20" y="390" width="860" height="84" rx="8" fill="#eff6ff" stroke="#93c5fd"/>
  <rect x="34" y="400" width="264" height="64" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="166" y="419" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#1f2937">顺带搬</text>
  <text x="166" y="437" text-anchor="middle" font-size="11" fill="#4b5563">每次增删改查搬 1 个桶的整条链</text>
  <text x="166" y="453" text-anchor="middle" font-size="11" fill="#4b5563">一次最多跳过 10 个空桶</text>
  <rect x="318" y="400" width="264" height="64" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="450" y="419" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#1f2937">定时搬</text>
  <text x="450" y="437" text-anchor="middle" font-size="11" fill="#4b5563">serverCron 每次最多花 1 毫秒</text>
  <text x="450" y="453" text-anchor="middle" font-size="11" fill="#4b5563">每批 100 个桶（activerehashing yes）</text>
  <rect x="602" y="400" width="264" height="64" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="734" y="419" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#1f2937">什么时候扩容</text>
  <text x="734" y="437" text-anchor="middle" font-size="11" fill="#4b5563">没有子进程：负载因子 ≥ 1</text>
  <text x="734" y="453" text-anchor="middle" font-size="11" fill="#4b5563">有 RDB、AOF 子进程：≥ 4（7.4 前 > 5）</text>
</svg>


渐进式 rehash 的过程：

1. 给 `ht_table[1]` 分配新桶数组，`rehashidx` 置 0。
2. 之后每次对这个 dict 增、删、改、查，都顺带调用 `_dictRehashStep`，把 `rehashidx` 指向的那个桶整条链搬到新表，`rehashidx` 加 1；遇到空桶就跳过，一次最多跳 10 个，免得一次操作走太远。
3. `activerehashing yes`（默认）时，serverCron 每次给 rehash 最多 1 毫秒，每批搬 100 个桶，照顾那些没人访问、靠第 2 步永远搬不完的表。
4. 旧表搬空后释放，`[1]` 变成 `[0]`，`rehashidx` 置回 -1。

rehash 期间，新插入的 key 只写进新表，查找、删除先查旧表、再查新表，所以旧表只减不增，搬迁一定能结束。

**为什么不一次搬完？** 搬迁的耗时和元素数成正比，全局表动辄几千万个 key，一次搬完会让主线程停顿很久，期间所有命令都在排队。渐进式 rehash 把这笔开销拆成很多份，每份只多花一点时间。代价是 rehash 期间两张桶数组同时存在，内存会短暂多出一份桶数组。`SCAN` 命令的游标按高位进位递增，扩容、缩容和 rehash 期间也不会漏掉 key，只是可能返回重复的 key。

8.0 起定时 rehash 由 kvstore 统一调度，时间预算改用微秒计，仍是每次 1 毫秒（`INCREMENTAL_REHASHING_THRESHOLD_US 1000`）。

### 2.3 intset

**整数集合（intset）是一块按升序排列的整数数组，按最大的元素选 16、32 或 64 位宽，用二分查找；放进更大的数时整体升级位宽，不会降级。**

```
┌─────────────┬─────────────┬──────────────────────────────┐
│ encoding 4B │ length 4B   │ contents: 1 │ 5 │ 9 │ 300    │   INT16，每个元素 2 字节
└─────────────┴─────────────┴──────────────────────────────┘
SADD s 70000 ──► 超出 int16，升级成 INT32：先按新宽度扩容，从后往前把旧元素挪到新位置，
                 再把 70000 放到末尾（比所有旧元素都大，只可能在两端）
```

|编码|每个元素|取值范围|例子|
|---|---|---|---|
|**INT16**|2 字节|-32768 到 32767|`SADD tags:1001 1 5 9`|
|**INT32**|4 字节|约正负 21 亿|再加入 70000 后|
|**INT64**|8 字节|64 位有符号整数|再加入 10000000000 后|

只要有一个大数，所有元素都按大宽度存，所以升级后即使删掉那个大数也不降级。查找 O(log N)，插入要挪动后面的元素，是 O(N)。元素超过 `set-max-intset-entries`（默认 512）时转成 hashtable；加入非整数元素时，7.2 起元素不多（不超过 128 个、每个不超过 64 字节）就转成 listpack，否则转 hashtable，7.2 以前一律转 hashtable。

### 2.4 listpack

**listpack 把元素一个挨一个存进一块连续内存，每个元素只记自己的编码和长度，省掉了指针和 dictEntry；7.0 起 Hash、ZSet 的小对象和 quicklist 节点都改用它，取代了会连锁更新的 ziplist。**

```
┌──────────────┬──────────────┬─────────┬─────────┬─────┬─────────┬──────┐
│ 总字节数 4B  │ 元素个数 2B  │ entry 1 │ entry 2 │ ... │ entry N │ 0xFF │
└──────────────┴──────────────┴─────────┴─────────┴─────┴─────────┴──────┘
entry = ┌──────────────────┬──────────┬──────────────┐
        │ encoding（含长度）│   data   │ backlen 1~5B │
        └──────────────────┴──────────┴──────────────┘
```

`encoding` 的第一个字节既说明类型，又尽量把长度或小整数直接编进去：

|编码|首字节|能存什么|例子|
|---|---|---|---|
|**7 位无符号整数**|`0xxxxxxx`|0 到 127，值就在这一个字节里|`age` 的值 28|
|**6 位长度字符串**|`10xxxxxx`|不超过 63 字节的字符串|`"Beijing"`（7 字节）|
|**13 位整数**|`110xxxxx`|-4096 到 4095，占 2 字节|积分 1500|
|**12 位长度字符串**|`1110xxxx`|不超过 4095 字节的字符串|一段 200 字节的文本|
|**16、24、32、64 位整数**|`0xF1` 到 `0xF4`|更大的整数|用户 ID 10000000001|
|**32 位长度字符串**|`0xF0`|更长的字符串|—|
|**结束符**|`0xFF`|整个 listpack 的结尾|—|

`user:1001` 存成 listpack 后就是 `name`、`"Tom"`、`age`、`28`、`city`、`"Beijing"` 六个 entry 依次排开，field 和 value 相邻。字符串形式的 `"28"` 会被识别成整数，编码和数据只占 1 个字节。

`backlen` 记的是本 entry 中 encoding 加 data 的长度，每字节用 7 位，从右往左读，所以从尾部也能一个个往前跳，`LRANGE key -10 -1`、`ZREVRANGE` 这类反向遍历不必从头扫。查找、插入、删除都是 O(N)：查找要顺序比对，插入删除要 `memmove` 挪动后面的数据，还可能 `realloc` 整块内存。

**既然查找是 O(N)，为什么小对象还用它？** 阈值把 N 限制在几百以内，几百个元素在一两块连续内存里，顺序扫的耗时和查一次哈希表相差不大；而省下的内存是实打实的：每个元素不再需要 32 字节的 dictEntry 和单独分配的 SDS。

listpack 的前身 **ziplist** 在每个 entry 里记“前一个 entry 的长度”（prevlen，前一个小于 254 字节时占 1 字节，否则占 5 字节）。一个 entry 从 253 字节变成 254 字节以上时，后一个 entry 的 prevlen 要从 1 字节扩成 5 字节，它自己也可能因此越过 254，再连累下一个，这就是**连锁更新**（cascade update），最坏 O(N²)。listpack 只记自己的长度，修改一个元素不会影响别的元素，从根上消除了连锁更新。listpack 在 5.0 随 Stream 引入，7.0 全面取代 ziplist。

### 2.5 quicklist

**List 的大编码 quicklist 是“由 listpack 节点串成的双向链表”：每个节点默认限 8KB，两端插入删除 O(1)，又不像纯链表那样每个元素都带两个指针；7.2 起小列表直接用一个 listpack，长到超过一个节点的上限才转成 quicklist。**

```
quicklist{ head, tail, count=元素总数, len=节点数, fill=-2, compress=0 }
   │
   ▼
 node ◄──► node ◄──► node ◄──► node
 [lp]      [lp]      [lp]      [lp]       每个节点一个 listpack，≤ 8KB
```

3.2 以前，List 小时用 ziplist、大时用双向链表 linkedlist，链表的每个元素要一个带前后指针的节点再加一个 redisObject，指针开销大、内存碎片多。3.2 起统一成 quicklist（节点里是 ziplist），7.0 节点换成 listpack，7.2 起小列表连 quicklist 的外壳都省了。

|配置|默认值|含义|例子|
|---|---|---|---|
|**list-max-listpack-size**|-2|负数限制每个节点的字节数：-1 到 -5 依次是 4、8、16、32、64KB；正数限制每个节点的元素个数|默认每个节点不超过 8KB|
|**list-compress-depth**|0|两端各有几个节点不压缩，中间节点用 LZF 压缩；0 表示不压缩|设成 1 时只有头尾节点不压缩，适合只在两端操作的长队列|

7.0 起，单个元素大到 1GB 以上时单独放进一个 PLAIN 节点，不再塞进 listpack。7.2 的 listpack 和 quicklist 互转有个缓冲：变大时超过上限就转成 quicklist；变小时要只剩一个节点，而且字节数和元素数都降到上限的一半以下才转回 listpack，避免在临界点反复转换。

### 2.6 跳表与 8.12 的 B+ 树

**大有序集合在 8.10 及以前用“哈希表 + 跳表”：哈希表按成员 O(1) 查分数，跳表按分数排序，支持 O(log N) 的插入、范围查询和求排名；8.12 起换成 B+ 树加紧凑的成员索引，跳表只在集合运算时临时用一下。**

**跳表**（skiplist）是在有序链表上加了多层“快车道”：最底层串起全部节点，每往上一层，节点大约只剩四分之一，查找时从最高层开始，能跳就跳，跳过头了就下降一层。

```
level 3: header ─────────────────────────────────► 1001(3520) ─────────────► NULL
level 2: header ──────────────► 1003(1200) ──────► 1001(3520) ─────────────► NULL
level 1: header ─► 1004(800) ─► 1003(1200) ─► 1002(2890) ─► 1001(3520) ─► 1005(4100) ─► NULL
          ◄─────── backward 指针只在最底层，用于反向遍历 ───────
查 1002：从 level 3 出发，下一跳 1001 的 3520 > 2890，下降；level 2 到 1003，再看 1001 仍太大，
        下降；level 1 从 1003 前进一步就是 1002
```

|结构|字段|作用|例子|
|---|---|---|---|
|**zskiplist**|`header`、`tail`、`length`、`level`|头尾节点、节点数、当前最高层数|`ZCARD leaderboard` 直接读 `length`|
|**zskiplistNode**|`ele`（SDS）、`score`（double）|成员和分数；先按分数排，分数相同按成员的字典序排|用户 1001、得分 3520|
|**zskiplistNode**|`backward`|指向前一个节点，只在最底层|`ZREVRANGE` 从尾往前走|
|**zskiplistNode**|`level[]`：`forward`、`span`|每层的前进指针，以及这一跳跨过几个节点|沿途把 `span` 加起来就是排名，`ZRANK` 是 O(log N)|

新节点的层数随机决定：从 1 层开始，每次以 0.25 的概率再加一层，最多 32 层（`ZSKIPLIST_P 0.25`、`ZSKIPLIST_MAXLEVEL 32`；5.0 是 64 层）。平均每个节点只有 1/(1-0.25) ≈ 1.33 层，也就是约 1.33 个前进指针，比平衡树每个节点两个子指针还少。

哈希表里的成员和跳表节点共用同一个 SDS，不存两份。`ZADD` 更新分数时，如果新分数不改变节点在跳表中的位置，就原地改；否则先删再插。

**为什么用跳表而不用平衡树？**

|结构|点查|范围查询|实现与内存|为什么没选（8.10 及以前）|
|---|---|---|---|---|
|**跳表**|O(log N)|找到起点后沿最底层链表顺序走|实现简单；层数概率可调，平均 1.33 个指针|—|
|**红黑树、AVL 树**|O(log N)|要中序遍历，走到下一个节点可能要回溯好几层|插入删除要旋转，代码复杂；每个节点两个子指针|范围操作和求排名都不如跳表直接|
|**B+ 树**|O(log N)|叶子链表顺序读|每页存多个元素，内存紧凑；节点要分裂、合并，实现比跳表复杂|实现复杂；8.12 才换成专为有序集合设计的 B+ 树|
|**哈希表**|O(1)|不支持|—|只用它做成员到分数的索引|

**8.12 起大有序集合改用 B+ 树**（`OBJECT ENCODING` 返回 `btree`）。分数树按 (分数, 成员) 排序，自己持有成员数据，叶子双向链接，范围查询一次查找后顺序读连续的内存页；内部页记录每棵子树的元素数，所以按排名查找也在同一棵树上完成。按成员查分数的索引是开放寻址的哈希表，每个桶 8 项，每项只存成员哈希值的 1 个字节和所在叶子的编号，不再存指针。元素数超过 `zset-max-listpack-entries` 时直接从 listpack 转成 B+ 树；跳表只作为 `ZUNION`、`ZINTER`、`ZDIFF` 计算过程中的临时结构，跳表编码的有序集合不会再存进 keyspace。这之前的 8.6 已经把 hashtable 编码的 Hash 和跳表编码的 ZSet 重做过一次，把字段名和值、成员和分数合进一个结构，内存显著下降。

### 2.7 Stream 的 Radix Tree

**Stream 用基数树（Radix Tree，源码里叫 rax）加 listpack 存消息：消息 ID 作为树的 key，每个树节点挂一个 listpack，里面装一批 ID 相邻的消息，ID 和字段名都对这批的第一条消息做差值压缩。**

```
stream
 ├─ rax：key = 每个 listpack 第一条消息的 ID（16 字节大端：毫秒时间 8B + 序号 8B）
 │    ├─ 1765500000000-0 ─► listpack[ 主条目：消息数、删除数、字段名 | 消息 1 | 消息 2 | ... ]
 │    └─ 1765500004213-0 ─► listpack[ ... ]          每个 listpack ≤ 4096 字节、≤ 100 条
 ├─ length、last_id、first_id、entries_added、max_deleted_entry_id
 └─ cgroups（rax）─► 消费组 g1{ last_delivered_id,
                                PEL（rax：消息 ID → 投递时间、投递次数、消费者）,
                                consumers（rax：消费者名 → 它自己的 PEL） }
```

消息 ID 是“毫秒时间-序号”，按时间递增，相邻消息的 ID 前缀几乎相同。ID 用大端编码，字节序和数值大小一致，树里按字典序走就是按时间走。每个 listpack 的第一个条目记下字段名，后面字段名相同的消息只打一个 `SAMEFIELDS` 标志、只存值，ID 也只存相对首条消息的差值，同一类事件的消息因此存得很省。

|配置|默认值|含义|例子|
|---|---|---|---|
|**stream-node-max-bytes**|4096|单个 listpack 最多多少字节，0 表示不限|消息体大时一个节点装不了几条|
|**stream-node-max-entries**|100|单个 listpack 最多多少条消息|写满 100 条就新开一个树节点|

rax 的节点头只有 4 字节：`iskey`、`isnull`、`iscompr` 三个标志位和 29 位的 `size`。非压缩节点存若干个字符、每个字符对应一个子节点；一串只有一个孩子的字符会合并成一个压缩节点，所以公共前缀只存一次。7.0 给 stream 加了 `first_id`、`max_deleted_entry_id`、`entries_added` 三个字段，用来正确计算消费组的延迟（lag）。

**为什么 Stream 不用跳表或 B+ 树？** 消息 ID 长度固定、前缀高度重复，基数树把公共前缀合并，比跳表每个节点一组指针省内存；查找只和 key 的长度（16 字节）有关，和消息数无关。代价是实现复杂，范围读取要靠树的迭代器逐个走节点，不像 B+ 树叶子之间有链表。

### 2.8 类型、编码与转换阈值

**7.2 起每种类型都先用紧凑编码，元素个数或单个元素长度超过阈值就转成大编码；除 List 外运行中只升不降，只有重启加载 RDB 时才按当前阈值重新挑编码。**

|类型|小编码|转换条件（默认值）|大编码|例子|
|---|---|---|---|---|
|**String**|int、embstr|不再是整数，或长度超过 44 字节；embstr 被修改|raw|`SET counter:1001 100` 是 int|
|**List**|listpack|总字节超过 8KB 或个数超过正数上限（`list-max-listpack-size -2`）；缩到上限的一半以下且只剩一个节点时转回|quicklist|一个待处理队列堆积到上千条后变 quicklist|
|**Hash**|listpack|字段数超过 512（`hash-max-listpack-entries`），或某个字段名、值超过 64 字节（`hash-max-listpack-value`）|hashtable|`user:1001` 加一段 100 字节的个人简介后变 hashtable|
|**Set（全是整数）**|intset|元素超过 512（`set-max-intset-entries`）|hashtable|用户 ID 组成的集合有 600 个元素时|
|**Set（有非整数）**|listpack|元素超过 128（`set-max-listpack-entries`），或某个元素超过 64 字节（`set-max-listpack-value`）|hashtable|标签集合 `{"redis","java"}` 是 listpack|
|**ZSet**|listpack|元素超过 128（`zset-max-listpack-entries`），或某个成员超过 64 字节（`zset-max-listpack-value`）|skiplist（8.12 起 btree）|`leaderboard` 第 129 个用户上榜时转换|
|**Stream**|stream|只有一种编码，单个 listpack 节点受 4096 字节、100 条限制|stream|—|

这些判断都是“不超过”就保持紧凑编码，元素数等于 128 时仍是 listpack；此外整个 listpack 超过 1GB 的安全上限也会转换。Bitmap 和 HyperLogLog 不是独立的类型，`TYPE` 返回 string，HyperLogLog 再在值内部区分稀疏、稠密两种表示（见 3.2）。7.4 给 Hash 加了 `listpackex` 编码，用于带字段过期时间的小 Hash。

运行中转成大编码后不会自动转回，即使元素删得只剩一个；但 RDB 加载时会按当前的阈值重新选编码，小集合重启后可能变回紧凑编码。各配置 7.0 起的正式名是 `*-listpack-*`，旧名 `hash-max-ziplist-entries` 这类仍作为别名可用（到 8.12 都还在）；3.2 以前的 `list-max-ziplist-entries`、`list-max-ziplist-value` 已经废弃，写进配置文件会被静默忽略。调大阈值是用 CPU 换内存：把 `hash-max-listpack-entries` 调到 1000，每次 `HGET` 最多要顺序比对 1000 个字段。用 `OBJECT ENCODING key` 看当前编码，`MEMORY USAGE key` 看占用的字节数。

8.x 又多了几种编码：8.8 的 Array 类型用 `sliced-array`，8.10 的紧凑 Hash（同一“模式”的 Hash 只存一次字段名）用 `template-listpack`、`template-array`，8.12 的压缩位图用 `bitmap-roaring`（`bitmap-default-roaring no`，默认不开），以及 8.12 大有序集合的 `btree`。

## 3 数据类型与典型场景

**选类型先看要做什么操作：存对象用 Hash，计数和锁用 String，排序用 ZSet，去重和集合运算用 Set，海量二值和基数统计用 Bitmap、HyperLogLog，位置用 GEO，消息用 Stream；8.0 起 JSON、时间序列、概率结构也成了内置类型。**

### 3.1 五种基本类型

**String、List、Hash、Set、ZSet 各有一组 O(1) 或 O(log N) 的常用命令和几种典型用法；返回整个集合的命令是 O(N)，大集合上要换成 SCAN 一类的渐进式命令。**

|类型|存什么|常用命令|典型场景|例子|
|---|---|---|---|---|
|**String**|字符串、整数、浮点数、二进制数据，默认最大 512MB|`SET`、`GET`、`INCR`、`DECRBY`、`MSET`、`SETEX`|缓存、计数器、分布式锁、Session、限流|`INCR view:1001` 记浏览量；`SET lock:1001 <token> NX PX 30000` 加锁|
|**List**|有序、可重复的列表，两端操作快|`LPUSH`、`RPOP`、`LRANGE`、`LTRIM`、`BLPOP`、`LMOVE`|队列、栈、最新 N 条、简单消息队列|`LPUSH news:latest x` 再 `LTRIM news:latest 0 99`，只留最新 100 条|
|**Hash**|field 到 value 的映射|`HSET`、`HGET`、`HMGET`、`HINCRBY`、`HGETALL`|对象、一组相关的计数|`HINCRBY article:1001 likes 1`：文章 1001 的点赞数加一|
|**Set**|无序、不重复的集合|`SADD`、`SISMEMBER`、`SINTER`、`SUNION`、`SDIFF`、`SPOP`、`SRANDMEMBER`|去重、标签、共同关注、抽奖|`SPOP` 抽中即移出，不会重复中奖；`SRANDMEMBER` 不移出，可重复中奖|
|**ZSet**|每个成员带一个 double 分数，按分数排序|`ZADD`、`ZINCRBY`、`ZRANGE`、`ZRANK`、`ZREM`|排行榜、按时间排序的列表、优先级队列|`ZINCRBY leaderboard 10 1001`；`ZRANGE leaderboard 0 9 REV WITHSCORES` 取前 10|

按操作看复杂度，可以记四句：

|操作类别|复杂度|例子|
|---|---|---|
|**单元素增删改查**|Hash、Set 是 O(1)，ZSet 是 O(log N)|`HGET`、`SADD`、`ZSCORE` 是 O(1)，`ZADD` 是 O(log N)|
|**范围操作**|O(N)，或 O(log N + M)，M 是返回的个数|`HGETALL`、`SMEMBERS`、`LRANGE`、`ZRANGE`|
|**计数**|O(1)，结构里直接存着长度|`LLEN`、`SCARD`、`ZCARD`、`HLEN`|
|**List 按位置访问**|两端 O(1)，中间 O(N)|`LPUSH`、`RPOP` 很快；`LINDEX key 5000` 要沿链表走|

`HGETALL`、`SMEMBERS` 对上万个元素的集合会长时间占住主线程，要换成 `HSCAN`、`SSCAN`、`ZSCAN` 分批取。

几个命令的版本变化：6.2 起 `ZRANGE` 统一了按分数、按字典序、反向和分页（`BYSCORE`、`BYLEX`、`REV`、`LIMIT`），`ZRANGEBYSCORE`、`ZREVRANGE` 等旧命令标为弃用；6.2 起 `BRPOPLPUSH` 弃用，改用 `BLMOVE`；7.0 加了 `LMPOP`、`BLMPOP`、`SINTERCARD`、`ZINTERCARD`。

**对象用 String 存还是 Hash 存？**

|方式|写法|适合|代价|
|---|---|---|---|
|**String 存整个对象**|`SET user:1001 '<序列化后的 JSON>'`|总是整体读写，或有嵌套结构|改一个字段也要整体读出、改完写回；并发修改要自己处理覆盖|
|**Hash 按字段存**|`HSET user:1001 city "Shanghai"`|常单独读写某几个字段|不支持嵌套；过期时间只能设在整个 key 上（7.4 起可以给单个字段设过期）|

8.0 起还可以用内置的 JSON 类型，按路径读写嵌套字段（见 3.7）。

### 3.2 Bitmap、HyperLogLog 与 GEO

**三种扩展类型都建在已有类型之上：Bitmap 是按位操作的 String，HyperLogLog 是不超过 12KB 的概率计数器，GEO 是分数为 GeoHash 的 ZSet；它们用极小的内存换来二值统计、基数统计和附近位置查询。**

|类型|底层|内存|精度|常用命令|例子|
|---|---|---|---|---|---|
|**Bitmap**|String，每一位是 0 或 1|按最大偏移量算，最大 512MB|精确|`SETBIT`、`GETBIT`、`BITCOUNT`、`BITOP`、`BITPOS`|`SETBIT sign:42:202612 11 1`：用户 42 在 12 月 12 日签到|
|**HyperLogLog**|String，稀疏或稠密表示|最多约 12KB|标准误差 0.81%|`PFADD`、`PFCOUNT`、`PFMERGE`|`uv:page:1001` 记页面访客数|
|**GEO**|ZSet，分数是 52 位 GeoHash|和 ZSet 相同|52 位编码，误差很小|`GEOADD`、`GEOSEARCH`、`GEODIST`、`GEOPOS`|附近 3 公里的门店|

**Bitmap** 的偏移量最大是 2^32 - 1。一亿个用户一天的签到状态只要一亿位，约 12MB。每月每个用户一个 key、每天一位，`BITCOUNT` 数出签到天数，`BITPOS key 1` 找出首次签到日；每天一个 key、每个用户一位，`BITOP AND` 把连续几天的 key 与起来，再 `BITCOUNT` 就是连续签到的人数。用户 ID 稀疏时，偏移量很大的 key 也要分配到那一位为止的全部内存，第一次 `SETBIT` 一个很大的偏移量会一次分配几百 MB，期间阻塞主线程。7.0 起 `BITCOUNT`、`BITPOS` 的范围可以按位指定（`BIT` 参数）；8.2 给 `BITOP` 加了 `DIFF`、`DIFF1`、`ANDOR`、`ONE` 四种运算；8.12 内置了压缩位图（Roaring Bitmap），稀疏位图可以省很多内存。

**HyperLogLog** 只回答“有多少个不同的元素”，不能列出元素，也不能判断某个元素在不在。它把 2^14 = 16384 个 6 位寄存器存成 12KB 的稠密表示；元素少时用稀疏表示，只有几十到几百字节，超过 `hll-sparse-max-bytes`（默认 3000 字节）才转成稠密。最多能数到 2^64 个元素，标准误差 1.04/√16384 ≈ 0.81%。《Redis开发与运维》的测试里，往 HyperLogLog 加 100 万个 ID，内存只多了 15KB 左右，`PFCOUNT` 返回 1009838；换成 Set 存同样的 ID 要 84.59MB。

**12KB 怎么能数上亿个元素？** 每个元素先算 64 位哈希，用低 14 位选一个寄存器，在剩下的位里数“第一个 1 出现在第几位”，寄存器只保留见过的最大值。连续出现很多个 0 是小概率事件，见过的最大位数越大，说明元素越多；16384 个寄存器各自估计，再取调和平均，把误差压到 0.81%。`PFMERGE` 把多个 HyperLogLog 的寄存器逐个取最大值，就能合并出一周的 UV。

**GEO** 把经度和纬度各编成 26 位、交错成 52 位的 GeoHash，作为 ZSet 的分数存进去；52 位整数能被 double 精确表示，排序后地理上相近的点分数也相近。可索引的纬度范围是正负 85.05112878 度，不是 90 度。`GEOSEARCH` 先按半径算出合适精度的格子，取中心格子和周围 8 个格子里的成员，再逐个算距离过滤。删除成员没有专门的命令，直接用 `ZREM`。6.2 起 `GEORADIUS`、`GEORADIUSBYMEMBER` 弃用，改用 `GEOSEARCH`、`GEOSEARCHSTORE`，配合 `FROMLONLAT` 或 `FROMMEMBER` 指定中心、`BYRADIUS` 或 `BYBOX` 指定范围。

### 3.3 四类统计

**集合的统计需求分四类：聚合统计用 Set 的交、并、差，排序统计用 ZSet，二值状态统计用 Bitmap，基数统计用 HyperLogLog（要精确就用 Set）；数据量上亿时，先算清内存，再看计算会不会阻塞主线程。**

|统计类型|典型需求|用什么|命令|注意|例子|
|---|---|---|---|---|---|
|**聚合统计**|每日新增用户、留存用户、共同关注|Set|`SUNIONSTORE`、`SDIFFSTORE`、`SINTERSTORE`；只要个数用 `SINTERCARD`|大集合的交并差是 O(N)，会阻塞；放到从库算，或把集合读到客户端算|`SDIFFSTORE user:new:1212 user:1212 user:all` 算出当天新增|
|**排序统计**|最新评论分页、排行榜|ZSet|`ZRANGE ... BYSCORE`、`ZRANGE ... REV`|不要用 List 分页|评论按发表时间作分数|
|**二值状态统计**|签到、是否活跃、是否已读|Bitmap|`SETBIT`、`BITCOUNT`、`BITOP`|ID 稀疏时浪费内存|一亿用户一天约 12MB|
|**基数统计**|UV、去重计数|HyperLogLog|`PFADD`、`PFCOUNT`、`PFMERGE`|0.81% 误差，不能列出元素|每个页面每天一个 HyperLogLog|

在从库上做集合运算要用不带 `STORE` 的版本，因为从库默认只读（`replica-read-only yes`）；Cluster 里参与运算的 key 要在同一个槽，否则报 `CROSSSLOT` 错误（槽和 hash tag 见[《Redis高可用与集群》](3%20Redis高可用与集群)）。

**为什么评论分页不用 List？** List 按位置分页：第一页取 `LRANGE comments 0 9`，用户翻到第二页前来了 3 条新评论，第二页 `LRANGE comments 10 19` 会把第一页末尾的 3 条再显示一遍。ZSet 用发表时间作分数，下一页从“上一页最后一条的时间”往后取，新评论插在前面也不影响。

各类型做基数统计的对比：

|类型|能统计什么|内存|精确|例子|
|---|---|---|---|---|
|**Set**|个数、交并差|大，每个元素一份 SDS 加 dictEntry|精确|共同关注的人|
|**Hash**|个数，每个元素还能带值|大|精确|记每个访客访问了几次|
|**Bitmap**|个数、按位与或|按最大 ID 算，ID 连续时很省|精确|用户 ID 是连续整数时的日活|
|**HyperLogLog**|个数、合并|最多 12KB|0.81% 误差|页面 UV|

### 3.4 时间序列

**时间序列数据写多读少、按时间范围查、常要聚合；用 Hash 加 ZSet 两份存储能同时满足点查和范围查，但聚合要拉回客户端算；8.0 起内置的时间序列类型支持服务端聚合、降采样和保留期。**

设备每隔几秒上报一个读数，典型的读法是查某个时刻的值、查一段时间的值、按分钟算平均或最大值。

|方案|写法|点查|范围查|聚合|
|---|---|---|---|---|
|**Hash + ZSet**|`HSET ts:temp:d1 1765500000000 25.3`；`ZADD tsz:temp:d1 1765500000000 1765500000000:25.3`|`HGET` O(1)|`ZRANGE ... BYSCORE` O(log N + M)|要把数据读回客户端算，数据量大时网络开销大|
|**时间序列类型**|`TS.ADD ts:temp:d1 * 25.3`|`TS.GET` 取最新值|`TS.RANGE ts:temp:d1 - +`|`TS.RANGE ... AGGREGATION avg 60000` 在服务端按分钟求平均|

Hash 和 ZSet 要用两个不同的 key，同一个 key 只能有一种类型，否则报 `WRONGTYPE`。ZSet 的成员不能重复，两个时刻的读数相同时，只存值会互相覆盖，所以成员里要带上时间戳。两份要一起写成功，通常用 `MULTI`、`EXEC` 包起来（事务见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)）。

时间序列类型原来是 RedisTimeSeries 模块，8.0 起并入发行版：`TS.CREATE` 时可以设保留期（`RETENTION`）和标签（`LABELS`），`TS.MRANGE ... FILTER` 按标签同时查多条序列，`TS.CREATERULE` 把原始数据自动降采样到另一条序列。时间戳单位是毫秒，`*` 表示用服务器当前时间。

### 3.5 消息队列：List、Stream 与 Pub/Sub

**消息队列要保证有序、不重复、不丢；List 能做简单队列但没有消费组和确认，Stream 有消费组、待确认列表，能持久化，Pub/Sub 只做实时广播、不存消息；消息不能丢、积压量大时还是用 Kafka、RabbitMQ 这类专业消息队列。**

|需求|List 的做法|Stream 的做法|例子|
|---|---|---|---|
|**有序**|`LPUSH` 写、`RPOP` 读，先进先出|`XADD` 自动生成递增的 ID “毫秒时间-序号”|`XADD stream:events * type profile_update id 1001` 返回 `1765500000000-0`|
|**阻塞读**|`BRPOP`，没有消息时阻塞等待|`XREAD BLOCK 2000 STREAMS key $`|消费者不必空轮询|
|**不重复**|生产者给消息带全局唯一 ID，消费者记下处理过的 ID|ID 唯一；8.6 起 `XADD` 的 `IDMP`、`IDMPAUTO` 在生产端去重；消费端仍要幂等|重复投递时按消息 ID 判断已处理就跳过|
|**消费者崩溃不丢**|`BLMOVE`（6.2 以前用 `BRPOPLPUSH`）取消息时同时放进备份列表，处理完再从备份里删|读出的消息进**待确认列表**（PEL，Pending Entries List），`XACK` 后才移出；重启后先读自己的 PEL|消费者处理到一半宕机，重启后用 `XREADGROUP ... STREAMS key 0` 拿回未确认的消息|
|**多个消费者分摊**|多个消费者抢同一个 List，每条只被一个人拿到|消费组：组内每条消息只投给一个消费者，不同的组各自消费全部消息|搜索服务、推荐服务各建一个组|
|**积压**|全在内存里|全在内存里，`XADD ... MAXLEN ~ 100000` 或 `XTRIM` 控制长度|—|

Stream 消费组的基本用法：

```
XGROUP CREATE stream:events g-search $ MKSTREAM          -- 建组，从最新消息开始消费
XREADGROUP GROUP g-search c1 COUNT 10 BLOCK 2000 STREAMS stream:events >   -- ">" 表示只要没投递过的
XACK stream:events g-search 1765500000000-0             -- 处理完确认，移出 PEL
XPENDING stream:events g-search                          -- 看还有哪些消息没确认
XAUTOCLAIM stream:events g-search c2 60000 0             -- 把空闲超过 60 秒的消息转给 c2
```

`XACK` 只是把消息移出消费组的 PEL，消息本身还在 Stream 里，要靠 `MAXLEN`、`XTRIM` 或 `XDEL` 删除。`XCLAIM` 是 5.0 随 Stream 一起有的，`XAUTOCLAIM` 是 6.2 加的。8.x 继续补：8.2 加了 `XACKDEL`（确认并删除）和 `XDELEX`，8.4 的 `XREADGROUP` 可以用 `CLAIM` 选项顺带领走超时未确认的消息，8.8 加了 `XNACK`，让消费者主动退回处理不了的消息。

**Pub/Sub**（发布订阅）是另一套机制：`SUBSCRIBE channel` 订阅，`PUBLISH channel msg` 发布，`PSUBSCRIBE news.*` 按模式订阅，`PUBSUB CHANNELS`、`PUBSUB NUMSUB` 查看频道和订阅数。消息发出时在线的订阅者才收得到，不落盘、不重发；订阅者消费太慢，输出缓冲区超过 `client-output-buffer-limit pubsub 32mb 8mb 60`（超过 32MB，或持续 60 秒超过 8MB）就会被断开，堆积的消息全部丢掉。RESP2 下，进入订阅状态的连接只能再执行订阅、退订类命令和 `PING`、`RESET`、`QUIT`；RESP3 下同一个连接可以照常执行其他命令。7.0 加了分片 Pub/Sub（`SSUBSCRIBE`、`SPUBLISH`），Cluster 里消息只在频道所在的分片内传播，不再广播到全部节点。哨兵之间、哨兵和客户端之间就靠 Pub/Sub 互相发现和通知（见[《Redis高可用与集群》](3%20Redis高可用与集群)），3.6 的键空间通知也建在它上面。

|对比项|List|Stream|Pub/Sub|Kafka 这类消息队列|
|---|---|---|---|---|
|**消息存储**|存在 List 里，直到被取走|存在 Stream 里，确认后仍保留，按长度裁剪|不存，发完即丢|写磁盘，按时间或大小保留|
|**消费组**|无|有|无，每个订阅者都收到全部消息|有|
|**确认与重投**|靠备份列表自己实现|PEL、`XACK`、`XAUTOCLAIM`|无|按消费位点提交|
|**持久化与高可用**|跟随 RDB、AOF 和主从复制，异步刷盘、异步复制都可能丢最近的消息|同 List|无|多副本，可配置写入多少副本才算成功|
|**积压能力**|受内存限制|受内存限制|无积压，慢消费者被断开|受磁盘限制，可积压很久|
|**例子**|简单的任务队列|量不大、能接受极少量丢失的业务事件|实时通知、配置变更广播|支付、账务这类不能丢的核心消息|

Stream 的消息仍然只在内存里，AOF 按秒刷盘时宕机可能丢最近一秒的消息，主从切换时异步复制也可能丢一段（见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)[《Redis高可用与集群》](3%20Redis高可用与集群)）。业务量不大、已经有 Redis、能接受极少量丢失时用 Stream 很合适；消息绝对不能丢、要长时间积压或要回溯消费时，用专业的消息队列。

### 3.6 延时任务

**延时任务用 ZSet 最稳：到期时间作分数，消费者轮询取出到期的成员、用 ZREM 抢占；过期事件通知不可靠，不要拿来做延时任务；任务不能丢的场景，要补上处理中状态或改用消息队列的延时消息。**

ZSet 的做法：

```
ZADD delay:queue 1765500900000 task:88             -- 分数是到期时间（毫秒）
ZRANGE delay:queue -inf <当前时间> BYSCORE LIMIT 0 10  -- 每隔一会儿取出已到期的任务
ZREM delay:queue task:88                            -- 返回 1 才算抢到，多个消费者不会重复执行
```

取出和删除是两条命令，多个消费者同时取到同一个任务时，只有 `ZREM` 返回 1 的那个去执行；也可以用 Lua 脚本把“取出并删除”合成一步。轮询间隔决定了延迟精度和空转开销，间隔 1 秒时任务最多晚 1 秒执行。Redisson 的延时队列（`RDelayedQueue`）也是这个思路：任务先放进 ZSet，到期后由后台转移到一个普通的阻塞队列，业务从阻塞队列里取。

**为什么不用过期事件做延时任务？** 键空间通知可以在 key 过期时发一条 `__keyevent@0__:expired` 消息，看上去正好拿来做延时任务，但有三个问题：

|问题|原因|后果|
|---|---|---|
|**默认关闭**|`notify-keyspace-events ""`，要配置 `Ex` 才会发过期事件|忘了开就什么都收不到|
|**触发时间不准**|过期事件在 key 真正被删除时才发，而过期 key 靠访问时的惰性删除和定期抽查删除（见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)）|key 多时可能晚很久才触发|
|**消息会丢**|事件通过 Pub/Sub 发出，订阅者不在线就收不到；每个订阅者都会收到同一个事件|服务重启期间到期的任务全部丢失；部署多个实例时同一个任务被执行多次|

ZSet 方案本身的可靠性风险在“取出后、执行完之前”：`ZREM` 成功后消费者宕机，任务就丢了。要求高时，取出时把任务移到一个“处理中”的 ZSet（分数是超时时间），执行完再删，另起一个检查任务把超时未完成的放回去；或者直接用 Stream 消费组的 PEL 管理处理中的任务。Redis 本身的数据也可能在宕机、主从切换时丢一小段，预约超时自动取消这类不能错的任务，最好再有数据库里的状态兜底，或者用消息队列的延时消息。

### 3.7 8.0 起内置的新类型

**8.0 把原来要单独加载的模块并进了发行版：JSON、时间序列、五种概率结构和向量集合可以直接用；8.8 又加了 Array 类型，8.12 内置了压缩位图。**

4.0 起 Redis 支持用模块（module）扩展命令和数据类型，模块自定义的类型在 redisObject 里的 type 是 `module`。8.0 以前 RedisJSON、RedisTimeSeries、RedisBloom 等要单独编译、加载，或者用打包好的 Redis Stack；8.0 起它们都在发行版里，Redis Stack 随之弃用。

|类型|解决什么|代表命令|例子|
|---|---|---|---|
|**JSON**|存嵌套的 JSON 文档，按路径读写某个字段|`JSON.SET`、`JSON.GET`、`JSON.NUMINCRBY`|`JSON.SET user:json:1001 $.age 29` 只改年龄|
|**时间序列**|带标签的时序数据，服务端聚合、降采样、保留期|`TS.ADD`、`TS.RANGE`、`TS.MRANGE`、`TS.CREATERULE`|每分钟的平均温度|
|**Bloom 过滤器**|判断元素“一定不存在”或“可能存在”|`BF.RESERVE`、`BF.ADD`、`BF.EXISTS`|挡住查询不存在用户的请求|
|**Cuckoo 过滤器**|同 Bloom，但支持删除|`CF.ADD`、`CF.DEL`、`CF.EXISTS`|元素会被移除的黑名单|
|**Count-min sketch**|估算某个元素出现了多少次|`CMS.INCRBY`、`CMS.QUERY`|估算每个搜索词的次数|
|**Top-k**|找出出现最多的 k 个元素|`TOPK.ADD`、`TOPK.LIST`|实时热搜前 10|
|**t-digest**|估算分位数|`TDIGEST.ADD`、`TDIGEST.QUANTILE`|接口耗时的 P99|
|**向量集合**（8.0 是 beta）|向量相似度检索|`VADD`、`VSIM`|找出和某篇文章相似的文章|
|**查询引擎**（不是数据类型）|给 Hash、JSON 建二级索引，做全文、数值、向量检索|`FT.CREATE`、`FT.SEARCH`|按发布时间区间和关键词搜文章|

8.0 给这些命令加了新的 ACL 类别（`@json`、`@timeseries`、`@search` 等），同时把它们归进 `@read`、`@write`；原来配成 `+@all -@write` 的用户，升级后会失去 `JSON.SET` 这类写命令，升级前要检查 ACL 规则。

## 4 线程模型与 IO

**“单线程”指命令由主线程一条条执行；主线程用 epoll 事件循环同时盯住上万个连接，关闭文件、刷盘、释放大对象交给后台线程，持久化交给子进程，6.0 起网络读写也能交给 IO 线程，8.0 起每个 IO 线程有自己的事件循环。**

### 4.1 单线程指什么

**单线程只是说“读请求、解析、执行、写回复”这条主路径由一个线程完成；Redis 进程里还有后台线程和 IO 线程，还会 fork 子进程，但它们都不执行命令，“一条慢命令会拖住所有客户端”至今成立。**

|执行者|做什么|从哪个版本有|例子|
|---|---|---|---|
|**主线程**|事件循环、命令执行、serverCron 定时任务|一直|执行 `HGET user:1001 name`|
|**bio_close_file 线程**|在后台关闭文件|3.0 已有|AOF 重写完成后关闭旧文件，删除大文件时 close 很慢|
|**bio_aof 线程**|AOF 的 fsync|3.0 已有|`appendfsync everysec` 时每秒 fsync 一次|
|**bio_lazy_free 线程**|在后台释放大对象|4.0|`UNLINK`、`FLUSHALL ASYNC`|
|**IO 线程**|网络读写，8.0 起还有协议解析|6.0|`io-threads 4`|
|**jemalloc 后台线程**|把空闲内存归还操作系统|6.0（`jemalloc-bg-thread yes`）|—|
|**子进程**|生成 RDB、AOF 重写、全量复制时生成 RDB|一直|`BGSAVE`、`BGREWRITEAOF`|

三个后台线程是典型的生产者-消费者：每个线程有一个任务链表、一把互斥锁和一个条件变量。主线程把任务挂到链表上并唤醒线程，线程取出任务执行，没有任务时在条件变量上睡眠。

```
主线程：bioCreateLazyFreeJob(free_fn, obj)
          加锁 → 任务挂到 lazy_free 链表尾 → 唤醒 → 解锁
bio_lazy_free 线程：
          加锁 → 链表空就等条件变量 → 取出任务 → 解锁 → free_fn(obj) → 回到开头
```

6.0 以前创建任务的接口是统一的 `bioCreateBackgroundJob`，6.2 拆成 `bioCreateCloseJob`、`bioCreateFsyncJob`、`bioCreateLazyFreeJob` 三个。`everysec` 时交给后台线程的只有 fsync，把 AOF 缓冲区 `write` 进内核仍在主线程做。7.2 新增“关闭 AOF 文件”任务（`BIO_CLOSE_AOF`），和 fsync 共用 bio_aof 线程，线程数仍是 3 个。8.0 起后台任务完成后还可以请求主线程执行回调（`BIO_COMP_RQ_*`）。lazy free 的配置项和适用场景见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)。

### 4.2 为什么单线程反而快

**Redis 的瓶颈通常在内存和网络，而不在 CPU：数据在内存里、结构紧凑、IO 多路复用让一个线程就能处理大量连接，单线程又省掉了锁和线程切换；代价是任何一条慢命令都会让所有客户端排队。**

|原因|说明|例子|
|---|---|---|
|**数据在内存里**|一次内存访问是百纳秒级，一次磁盘随机读是毫秒级|`GET` 不需要任何磁盘 IO|
|**数据结构高效**|全局哈希表 O(1) 查找；小对象用紧凑编码，CPU 缓存命中率高|`HGET user:1001 name` 在几个 listpack entry 里就找到|
|**IO 多路复用**|一个线程用 epoll 同时等待上万个连接，哪个就绪处理哪个，不会卡在某个连接上|一万个连接里只有几百个有请求，epoll 只返回这几百个|
|**没有锁和线程切换**|只有一个线程改数据，不需要加锁，也没有上下文切换和锁竞争|`INCR` 天然是原子的|
|**协议简单**|RESP 按长度前缀解析，不用转义、不用复杂的语法分析|解析 `*3\r\n$4\r\nHGET...` 只是按长度切分|

**为什么不让多个线程一起执行命令？** 多个线程同时改数据就要加锁：对同一个 List，一个线程 `LPUSH`、另一个 `LPOP`，长度和指针都要保护。锁粒度粗，线程实际上在排队，等于单线程还多了锁的开销；锁粒度细，每种数据结构都要精心设计，代码复杂、容易出错。CPU 又很少是 Redis 的瓶颈，与其让一个实例用多核，不如在一台机器上跑多个实例，或用 Cluster 横向扩展。

单线程的代价是：`KEYS *`、对大集合执行 `HGETALL`、`DEL` 一个几百万元素的大 key、复杂度高的 Lua 脚本，执行期间其他所有命令都在等。慢命令怎么查、大 key 怎么处理见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)。

### 4.3 select、poll、epoll 与 Reactor

**网络服务的阻塞点在 accept 和 recv：没有新连接时 accept 会卡住，客户端不发数据时 recv 会卡住。IO 多路复用让一个线程同时等待很多 socket，谁就绪处理谁；Redis 在 Linux 上用 epoll，按 Reactor 模式把就绪事件分派给对应的处理函数。**

一个最朴素的服务端是：`socket` → `bind` → `listen` → `accept` → `recv` → 解析 → 执行 → `send`，然后回到 `accept`。一个线程同一时刻只能卡在一个调用上，在等 A 的数据时，B 的新连接和 C 的请求都处理不了。把 socket 设成非阻塞，再用多路复用接口一次等待一批 socket，就能一个线程服务很多连接。

|对比项|select|poll|epoll|
|---|---|---|---|
|**监听数量**|受 `FD_SETSIZE` 限制，默认 1024，而且按 fd 的数值算|没有上限|没有上限|
|**每次调用**|把整个 fd 集合拷进内核|把整个 pollfd 数组拷进内核|`epoll_ctl` 注册一次，内核用红黑树保存|
|**找就绪的 fd**|返回后用户态遍历全部 fd|返回后遍历全部 fd|内核维护就绪链表，`epoll_wait` 只返回就绪的|
|**复杂度**|O(监听数)|O(监听数)|O(就绪数)|
|**例子**|1 万个连接、100 个活跃，每次也要扫 1 万个|同 select|只处理那 100 个|

Redis 的 `ae` 库在编译时按平台挑最好的实现：Solaris 的 evport、Linux 的 epoll、macOS 和 BSD 的 kqueue，都没有时才用 select。Redis 用的是 epoll 的水平触发：socket 里还有没读完的数据，下一轮 `epoll_wait` 还会报告它。

**Reactor 模式**把“等事件”和“处理事件”分开：一个 Reactor 负责监听，事件来了就分派给对应的处理器。它处理三类事件、有三个角色：

|角色|职责|Redis 里的对应|例子|
|---|---|---|---|
|**Reactor**|监听事件、分派给处理器|`aeMain` 循环调用 `aeProcessEvents`，里面调 `epoll_wait`|一轮里同时发现新连接和两个可读的客户端|
|**Acceptor**|处理连接事件，建立连接并注册读事件|`acceptTcpHandler`|新客户端连上 6379|
|**Handler**|处理读、写事件|读：`readQueryFromClient`；写：`sendReplyToClient`|读到 `HGET user:1001 name`，写回 `Tom`|

6.0 以前的 Redis 是单 Reactor 单线程：监听、读写、执行全在主线程。6.0 的 IO 线程只分担读写，仍由主线程这一个 Reactor 统一分派；8.0 起每个 IO 线程跑自己的事件循环，网络部分接近多 Reactor，命令执行仍回到主线程。

### 4.4 事件循环：文件事件与时间事件

**ae 事件循环只处理两类事件：文件事件是 socket 可读、可写，时间事件是定时任务；每轮先算出最近的定时任务还有多久到期，拿它当 epoll_wait 的超时时间，醒来后先处理就绪的 socket，再执行到期的定时任务。**

事件循环 `aeEventLoop` 的主要字段：

|字段|存什么|例子|
|---|---|---|
|**events[]**|以 fd 为下标的文件事件表，每项记录关心的事件（mask）、读处理函数、写处理函数和私有数据|`events[7]` 是某个客户端连接，读处理函数是 `readQueryFromClient`|
|**fired[]**|本轮 `epoll_wait` 返回的就绪事件|这一轮有 3 个 fd 就绪|
|**timeEventHead**|时间事件链表|serverCron|
|**beforesleep、aftersleep**|每轮进入 `epoll_wait` 前、后调用的函数|`beforeSleep` 里集中写回复、刷 AOF 缓冲区|
|**setsize**|最多能监听多少个 fd|`maxclients` 加 128，默认 10128|

文件事件的 mask 有三种：`AE_READABLE`（可读）、`AE_WRITABLE`（可写）和 `AE_BARRIER`。同一个 fd 一轮里既可读又可写时，默认先读后写；设了 `AE_BARRIER` 就先写后读。`appendfsync always` 时，Redis 要保证回复在 AOF 刷盘之后才发出：刷盘在 `beforeSleep` 里做，所以本轮新读进来的命令，回复要留到下一轮 `beforeSleep` 刷完盘之后再发。

一轮循环做的事：

```
while (!stop) {
    beforeSleep();                    // 写回复、刷 AOF 缓冲区、处理 IO 线程交回的客户端……
    timeout = 最近的时间事件 - 现在;   // 没有时间事件就一直等
    n = epoll_wait(..., timeout);     // aeApiPoll
    afterSleep();
    for (就绪的每个 fd)  调用读处理函数，再调用写处理函数（AE_BARRIER 时反过来）;
    processTimeEvents();              // 执行到期的时间事件，如 serverCron
}
```

**时间事件**用一个链表保存，每个事件记录 id、到期时间和处理函数。处理函数返回下次隔多少毫秒再执行，返回 `AE_NOMORE` 表示删除这个事件。Redis 自己只有一个常驻的时间事件 serverCron：`initServer` 里注册为 1 毫秒后执行，之后每次返回 1000/hz，也就是每秒执行 hz 次。6.2 起时间事件改用单调时钟计时，系统时间被调整也不会让定时任务乱掉。

|配置|默认值|含义|例子|
|---|---|---|---|
|**hz**|10|serverCron 每秒执行几次，范围 1 到 500|默认每 100 毫秒一次；要求低延迟的场景最多调到 100|
|**dynamic-hz**|yes|连接多时临时调高实际的 hz，以 `hz` 为基准成倍提高|上千个连接时 serverCron 更频繁，每次少处理一些客户端|

serverCron 里的任务各有自己的频率，用 `run_with_period(毫秒)` 控制：

|任务|做什么|例子|
|---|---|---|
|**clientsCron**|检查空闲超时的客户端，收缩过大的输入缓冲区|关掉超过 `timeout` 秒没动静的连接|
|**databasesCron**|主动过期删除、渐进式 rehash、哈希表缩容|2.2 的定时 rehash 就在这里|
|**更新缓存的时间**|刷新全局缓存的当前时间和 LRU 时钟|对象的 lru 字段直接读缓存的时钟，不必每次调系统时间|
|**检查子进程**|看 RDB、AOF 重写子进程是否结束，收尾|`BGSAVE` 完成后更新 `lastsave`|
|**触发持久化**|按 `save` 规则触发 `BGSAVE`，按增长比例触发 AOF 重写|`save 3600 1 300 100 60 10000`|
|**复制和集群的定时任务**|每秒的复制心跳，Cluster 的节点间 ping|从库每秒向主库报告复制偏移量|
|**统计**|采样每秒执行的命令数等指标|`INFO stats` 里的 `instantaneous_ops_per_sec`|

### 4.5 一条命令的收发与 RESP

**一条命令要经过“accept 建连 → 读事件把请求读进输入缓冲区 → 按 RESP 解析成参数 → 查命令表执行 → 回复写进输出缓冲区 → 在 beforeSleep 里写回 socket”；RESP 是按类型前缀和长度编码的简单协议，6.0 起的 RESP3 要客户端发 HELLO 3 才启用。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 572" width="900" height="572" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
  <title>一条命令的收发流程</title>
  <defs>
    <marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker>
    <marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker>
  </defs>
  <rect x="0.5" y="0.5" width="899" height="571" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
  <rect x="20" y="14" width="860" height="46" rx="8" fill="#ffffff" stroke="#d1d5db"/>
  <text x="450" y="34" text-anchor="middle" font-size="15" font-weight="bold" fill="#1f2937">一条命令的收发：HGET user:1001 name</text>
  <text x="450" y="52" text-anchor="middle" font-size="12" fill="#6b7280">主线程在事件循环里完成 6 步；虚线框里的步骤，开启 IO 线程后可以交出去</text>
  <rect x="20" y="72" width="110" height="26" rx="13" fill="#f9fafb" stroke="#9ca3af"/>
  <text x="75.0" y="89" text-anchor="middle" font-size="12" font-weight="bold" fill="#374151">客户端</text>
  <rect x="150" y="72" width="110" height="26" rx="13" fill="#f9fafb" stroke="#9ca3af"/>
  <text x="205.0" y="89" text-anchor="middle" font-size="12" font-weight="bold" fill="#374151">内核 socket</text>
  <rect x="280" y="72" width="400" height="26" rx="13" fill="#f9fafb" stroke="#9ca3af"/>
  <text x="480.0" y="89" text-anchor="middle" font-size="12" font-weight="bold" fill="#374151">主线程（事件循环）</text>
  <rect x="700" y="72" width="180" height="26" rx="13" fill="#f9fafb" stroke="#9ca3af"/>
  <text x="790.0" y="89" text-anchor="middle" font-size="12" font-weight="bold" fill="#374151">内存</text>
  <line x1="75" y1="98" x2="75" y2="506" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4 4"/>
  <line x1="205" y1="98" x2="205" y2="506" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4 4"/>
  <line x1="790" y1="98" x2="790" y2="506" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4 4"/>
  <rect x="284" y="171" width="392" height="130" rx="8" fill="none" stroke="#d97706" stroke-width="1.3" stroke-dasharray="6 4"/>
  <rect x="284" y="435" width="392" height="64" rx="8" fill="none" stroke="#d97706" stroke-width="1.3" stroke-dasharray="6 4"/>
  <rect x="290" y="110" width="380" height="54" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="302" y="131" font-size="12.5" font-weight="bold" fill="#1f2937">① 建连　acceptTcpHandler → createClient</text>
  <text x="302" y="150" font-size="11" fill="#4b5563">一次最多 accept 1000 个连接，为每个连接建 client、注册读事件</text>
  <rect x="290" y="176" width="380" height="54" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="302" y="197" font-size="12.5" font-weight="bold" fill="#1f2937">② 读请求　readQueryFromClient</text>
  <text x="302" y="216" font-size="11" fill="#4b5563">一次最多读 16KB，追加到 client 的输入缓冲区 querybuf</text>
  <rect x="290" y="242" width="380" height="54" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="302" y="263" font-size="12.5" font-weight="bold" fill="#1f2937">③ 解析　processInputBuffer</text>
  <text x="302" y="282" font-size="11" fill="#4b5563">按 RESP 拆出 argv = [HGET, user:1001, name]</text>
  <rect x="290" y="308" width="380" height="54" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="302" y="329" font-size="12.5" font-weight="bold" fill="#1f2937">④ 执行　processCommand → call(hgetCommand)</text>
  <text x="302" y="348" font-size="11" fill="#4b5563">查命令表，校验参数个数、ACL、内存上限后执行</text>
  <rect x="290" y="374" width="380" height="54" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="302" y="395" font-size="12.5" font-weight="bold" fill="#1f2937">⑤ 写回复　addReply</text>
  <text x="302" y="414" font-size="11" fill="#4b5563">$3\r\nTom\r\n 写进输出缓冲区，client 进入待写队列</text>
  <rect x="290" y="440" width="380" height="54" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="302" y="461" font-size="12.5" font-weight="bold" fill="#1f2937">⑥ 发送　beforeSleep → writeToClient</text>
  <text x="302" y="480" font-size="11" fill="#4b5563">下一次 epoll_wait 之前直接 write；写不完才注册写事件</text>
  <line x1="75" y1="140" x2="203" y2="140" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
  <text x="139.0" y="134" text-anchor="middle" font-size="10.5" fill="#4b5563">connect</text>
  <line x1="205" y1="140" x2="288" y2="140" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
  <text x="246.5" y="134" text-anchor="middle" font-size="10.5" fill="#4b5563">监听 fd 可读</text>
  <line x1="75" y1="206" x2="203" y2="206" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
  <text x="139.0" y="200" text-anchor="middle" font-size="10.5" fill="#4b5563">发出 RESP 请求</text>
  <line x1="205" y1="206" x2="288" y2="206" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
  <text x="246.5" y="200" text-anchor="middle" font-size="10.5" fill="#4b5563">连接 fd 可读</text>
  <rect x="710" y="308" width="160" height="54" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
  <text x="790" y="329" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#1f2937">全局哈希表</text>
  <text x="790" y="348" text-anchor="middle" font-size="11" fill="#4b5563">listpack 里找到 name</text>
  <line x1="670" y1="328" x2="708" y2="328" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
  <text x="689.0" y="322" text-anchor="middle" font-size="10.5" fill="#4b5563">查</text>
  <line x1="710" y1="348" x2="672" y2="348" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
  <text x="691.0" y="342" text-anchor="middle" font-size="10.5" fill="#4b5563">Tom</text>
  <line x1="288" y1="470" x2="207" y2="470" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
  <text x="247.5" y="464" text-anchor="middle" font-size="10.5" fill="#4b5563">write</text>
  <line x1="205" y1="470" x2="77" y2="470" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
  <text x="141.0" y="464" text-anchor="middle" font-size="10.5" fill="#4b5563">收到 “Tom”</text>
  <rect x="704" y="190" width="172" height="86" rx="6" fill="#fef3c7" stroke="#d97706"/>
  <text x="790" y="210" text-anchor="middle" font-size="12" font-weight="bold" fill="#92400e">IO 线程可接手</text>
  <text x="790" y="230" text-anchor="middle" font-size="11" fill="#92400e">6.0：do-reads 为 yes 时</text>
  <text x="790" y="246" text-anchor="middle" font-size="11" fill="#92400e">才把读和解析交出去</text>
  <text x="790" y="262" text-anchor="middle" font-size="11" fill="#92400e">8.0：开启后总是交出去</text>
  <line x1="676" y1="233" x2="702" y2="233" stroke="#d97706" stroke-width="1.2" stroke-dasharray="3 3"/>
  <rect x="704" y="444" width="172" height="46" rx="6" fill="#fef3c7" stroke="#d97706"/>
  <text x="790" y="463" text-anchor="middle" font-size="11" fill="#92400e">开启 IO 线程后</text>
  <text x="790" y="480" text-anchor="middle" font-size="11" fill="#92400e">写也交给 IO 线程（6.0 起）</text>
  <line x1="676" y1="467" x2="702" y2="467" stroke="#d97706" stroke-width="1.2" stroke-dasharray="3 3"/>
  <rect x="20" y="516" width="860" height="42" rx="8" fill="#f9fafb" stroke="#9ca3af"/>
  <text x="450" y="533" text-anchor="middle" font-size="11.5" fill="#374151">④ 始终由主线程执行，所以命令之间不需要加锁；一条慢命令会让后面所有客户端排队</text>
  <text x="450" y="550" text-anchor="middle" font-size="11.5" fill="#374151">appendfsync always 时，⑥ 要等同一个 beforeSleep 里 AOF 写盘、fsync 完成之后才发出回复</text>
</svg>


|步骤|函数|做什么|例子|
|---|---|---|---|
|**1 建连**|`acceptTcpHandler` → `createClient`|监听 socket 可读时一次最多 accept 1000 个连接；为每个连接创建 client 结构，注册读事件|客户端连上 6379，得到一个 client|
|**2 读请求**|`readQueryFromClient`|每次最多读 16KB 到 client 的输入缓冲区 `querybuf`；32KB 以上的大参数单独分配，避免反复拷贝|读到 `*3\r\n$4\r\nHGET\r\n...`|
|**3 解析**|`processInputBuffer`|以 `*` 开头按 RESP 多条批量格式解析，否则按空格分隔的 inline 格式解析，得到 `argc`、`argv`|`argv = [HGET, user:1001, name]`|
|**4 执行**|`processCommand` → `call`|查命令表；检查参数个数、ACL 权限、内存上限、集群槽位等；调用命令函数|`hgetCommand` 在 listpack 里找到 `Tom`|
|**5 写回复**|`addReply`|先写进 client 自带的回复缓冲区 `buf`，放不下再挂到 `reply` 链表；把 client 放进待写队列 `clients_pending_write`|`$3\r\nTom\r\n` 进入输出缓冲区|
|**6 发送**|`beforeSleep` → `handleClientsWithPendingWrites` → `writeToClient`|进入下一次 `epoll_wait` 前，直接把待写队列里的回复 write 到 socket；一次写不完才注册写事件，由 `sendReplyToClient` 接着写|客户端收到 `"Tom"`|

**为什么回复不是执行完立刻发？** 第 6 步把一轮里所有客户端的回复攒到 `beforeSleep` 集中写，大多数回复一次 write 就能写完，省掉“注册写事件、等下一轮 epoll 通知、再写”的往返；`appendfsync always` 时也正好在这里先刷 AOF、再发回复。输出缓冲区的上限和超限后断开连接的规则见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)。

**RESP**（REdis Serialization Protocol）用第一个字节标明类型，以 `\r\n` 结尾。RESP2 有五种类型：

|类型|前缀|格式|例子|
|---|---|---|---|
|**简单字符串**|`+`|`+内容\r\n`，内容里不能有换行|`SET` 成功回复 `+OK\r\n`|
|**错误**|`-`|`-错误类型 说明\r\n`|`-WRONGTYPE Operation against a key holding the wrong kind of value\r\n`|
|**整数**|`:`|`:数字\r\n`|`INCR` 回复 `:101\r\n`|
|**批量字符串**|`$`|`$长度\r\n内容\r\n`，按长度读，二进制安全，默认最大 512MB；空值是 `$-1\r\n`|`HGET user:1001 name` 回复 `$3\r\nTom\r\n`|
|**数组**|`*`|`*元素个数\r\n` 后跟各元素；空数组是 `*-1\r\n`|客户端发出的每条命令都是批量字符串组成的数组|

主线命令编码后是：

```
*3\r\n            -- 数组，3 个元素
$4\r\nHGET\r\n    -- 批量字符串，长度 4
$9\r\nuser:1001\r\n
$4\r\nname\r\n
```

批量字符串先给长度再给内容，服务端不用逐字节找分隔符，也不用处理转义，解析几乎就是按长度切分。协议是可读文本，用 `telnet` 或 `nc` 连上 6379 直接敲 `PING` 也能用，这种按空格分隔的写法就是 inline 格式（一行最长 64KB）。Cluster 的重定向 `-MOVED`、`-ASK` 也是错误回复（见[《Redis高可用与集群》](3%20Redis高可用与集群)）。

**RESP3** 在 6.0 引入，补上 RESP2 表达不了的语义：空值 `_`、布尔 `#`、双精度浮点 `,`、大整数 `(`、批量错误 `!`、带格式的文本 `=`、映射 `%`、集合 `~`、属性 `|`，以及服务端主动推送 `>`。例如 `HGETALL` 在 RESP3 下直接返回映射，客户端不必自己把数组两两配对。6.0 起每个连接默认仍是 RESP2，客户端发 `HELLO 3` 才切到 RESP3，老客户端不受影响。推送类型让服务端可以在普通回复之外主动发消息，6.0 的客户端缓存（client-side caching）就靠它推送失效通知，见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)。AOF 文件一直用 RESP2 的数组格式记录命令，不随连接的协议版本变化。

### 4.6 IO 多线程：6.0 到 8.x

**IO 线程只分担网络读写和协议解析，命令仍由主线程执行；6.0 是主线程每轮把待读写的客户端分给 IO 线程、自旋等它们做完，8.0 改成每个 IO 线程有自己的事件循环，客户端长期绑定在一个 IO 线程上。**

单线程模型下，主线程有很大一部分时间花在 `read`、`write` 系统调用和协议解析上，命令执行本身往往只占一小部分。网卡带宽和 CPU 核数都在增长，把这部分 IO 交给其他线程，单个实例就能处理更多请求，不必靠 Pipeline 或拆分实例。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 516" width="900" height="516" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
  <title>IO 线程模型：6.0 与 8.0 对比</title>
  <defs>
    <marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker>
    <marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker>
  </defs>
  <rect x="0.5" y="0.5" width="899" height="515" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
  <rect x="20" y="14" width="860" height="46" rx="8" fill="#ffffff" stroke="#d1d5db"/>
  <text x="450" y="34" text-anchor="middle" font-size="15" font-weight="bold" fill="#1f2937">IO 线程：6.0 每轮分发再等待，8.0 起每个线程自带事件循环</text>
  <text x="450" y="52" text-anchor="middle" font-size="12" fill="#6b7280">以 io-threads 4 为例（含主线程）；c1～c9 是客户端连接</text>
  <rect x="20" y="76" width="420" height="340" rx="8" fill="#eff6ff" stroke="#93c5fd"/>
  <text x="230" y="97" text-anchor="middle" font-size="13" font-weight="bold" fill="#1e3a8a">6.0 到 7.4：主线程分发，自旋等待</text>
  <rect x="40" y="108" width="380" height="50" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="230" y="128" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#1f2937">主线程：唯一的 epoll 事件循环，执行全部命令</text>
  <text x="230" y="146" text-anchor="middle" font-size="11" fill="#4b5563">beforeSleep 里把本轮待读、待写的 client 按轮询分出去</text>
  <text x="230" y="264" text-anchor="middle" font-size="11" fill="#6b7280">上面是本轮待处理的 client，每轮重新分配</text>
  <line x1="83" y1="158" x2="83" y2="196" stroke="#2563eb" stroke-width="1.4" marker-end="url(#e-blue)"/>
  <rect x="40" y="198" width="86" height="48" rx="6" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
  <text x="83" y="217" text-anchor="middle" font-size="12" font-weight="bold" fill="#1f2937">主线程</text>
  <text x="83" y="235" text-anchor="middle" font-size="11" fill="#4b5563">c4 c8</text>
  <line x1="181" y1="158" x2="181" y2="196" stroke="#2563eb" stroke-width="1.4" marker-end="url(#e-blue)"/>
  <rect x="138" y="198" width="86" height="48" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="181" y="217" text-anchor="middle" font-size="12" font-weight="bold" fill="#1f2937">IO 线程 1</text>
  <text x="181" y="235" text-anchor="middle" font-size="11" fill="#4b5563">c1 c5 c9</text>
  <line x1="279" y1="158" x2="279" y2="196" stroke="#2563eb" stroke-width="1.4" marker-end="url(#e-blue)"/>
  <rect x="236" y="198" width="86" height="48" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="279" y="217" text-anchor="middle" font-size="12" font-weight="bold" fill="#1f2937">IO 线程 2</text>
  <text x="279" y="235" text-anchor="middle" font-size="11" fill="#4b5563">c2 c6</text>
  <line x1="377" y1="158" x2="377" y2="196" stroke="#2563eb" stroke-width="1.4" marker-end="url(#e-blue)"/>
  <rect x="334" y="198" width="86" height="48" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
  <text x="377" y="217" text-anchor="middle" font-size="12" font-weight="bold" fill="#1f2937">IO 线程 3</text>
  <text x="377" y="235" text-anchor="middle" font-size="11" fill="#4b5563">c3 c7</text>
  <text x="44" y="290" font-size="11.5" fill="#374151">① 读事件到达时先不读，client 进待读队列</text>
  <text x="44" y="311" font-size="11.5" fill="#374151">② 按轮询分给各线程，主线程自己也分一份</text>
  <text x="44" y="332" font-size="11.5" fill="#374151">③ 各线程并行 read、解析（do-reads 为 yes 时）</text>
  <text x="44" y="353" font-size="11.5" fill="#374151">④ 主线程自旋等全部做完，再逐个执行命令</text>
  <text x="44" y="374" font-size="11.5" fill="#374151">⑤ 写回复同样分发出去，主线程自旋等完成</text>
  <text x="44" y="404" font-size="11" fill="#6b7280">待写的 client 少于线程数的 2 倍时，这一轮不用 IO 线程</text>
  <rect x="460" y="76" width="420" height="340" rx="8" fill="#ecfdf5" stroke="#6ee7b7"/>
  <text x="670" y="97" text-anchor="middle" font-size="13" font-weight="bold" fill="#065f46">8.0 起：每个 IO 线程一个事件循环</text>
  <rect x="480" y="108" width="380" height="50" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
  <text x="670" y="128" text-anchor="middle" font-size="12.5" font-weight="bold" fill="#1f2937">主线程：accept 新连接，执行全部命令</text>
  <text x="670" y="146" text-anchor="middle" font-size="11" fill="#4b5563">新连接分给 client 最少的 IO 线程，之后长期绑定</text>
  <text x="670" y="278" text-anchor="middle" font-size="11" fill="#6b7280">每个 IO 线程只监听绑定给自己的 client</text>
  <line x1="525" y1="158" x2="525" y2="196" stroke="#2563eb" stroke-width="1.4" marker-end="url(#e-blue)"/>
  <line x1="553" y1="198" x2="553" y2="160" stroke="#059669" stroke-width="1.4" marker-end="url(#e-green)"/>
  <rect x="480" y="198" width="118" height="62" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
  <text x="539" y="217" text-anchor="middle" font-size="12" font-weight="bold" fill="#1f2937">IO 线程 1</text>
  <text x="539" y="234" text-anchor="middle" font-size="11" fill="#4b5563">自己的事件循环</text>
  <text x="539" y="250" text-anchor="middle" font-size="11" fill="#4b5563">c1 c4 c7</text>
  <line x1="656" y1="158" x2="656" y2="196" stroke="#2563eb" stroke-width="1.4" marker-end="url(#e-blue)"/>
  <line x1="684" y1="198" x2="684" y2="160" stroke="#059669" stroke-width="1.4" marker-end="url(#e-green)"/>
  <rect x="611" y="198" width="118" height="62" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
  <text x="670" y="217" text-anchor="middle" font-size="12" font-weight="bold" fill="#1f2937">IO 线程 2</text>
  <text x="670" y="234" text-anchor="middle" font-size="11" fill="#4b5563">自己的事件循环</text>
  <text x="670" y="250" text-anchor="middle" font-size="11" fill="#4b5563">c2 c5 c8</text>
  <line x1="787" y1="158" x2="787" y2="196" stroke="#2563eb" stroke-width="1.4" marker-end="url(#e-blue)"/>
  <line x1="815" y1="198" x2="815" y2="160" stroke="#059669" stroke-width="1.4" marker-end="url(#e-green)"/>
  <rect x="742" y="198" width="118" height="62" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
  <text x="801" y="217" text-anchor="middle" font-size="12" font-weight="bold" fill="#1f2937">IO 线程 3</text>
  <text x="801" y="234" text-anchor="middle" font-size="11" fill="#4b5563">自己的事件循环</text>
  <text x="801" y="250" text-anchor="middle" font-size="11" fill="#4b5563">c3 c6 c9</text>
  <text x="484" y="302" font-size="11.5" fill="#374151">① accept 后把 client 分给负载最少的 IO 线程</text>
  <text x="484" y="322" font-size="11.5" fill="#374151">② IO 线程读请求、解析出完整的命令</text>
  <text x="484" y="342" font-size="11.5" fill="#374151">③ 交回主线程，用事件通知唤醒它（绿色箭头）</text>
  <text x="484" y="362" font-size="11.5" fill="#374151">④ 主线程执行命令，再把 client 交还（蓝色箭头）</text>
  <text x="484" y="382" font-size="11.5" fill="#374151">⑤ IO 线程把回复写回 socket</text>
  <text x="484" y="404" font-size="11" fill="#6b7280">复制、Pub/Sub、MONITOR、阻塞中、Tracking 的 client 留在主线程</text>
  <rect x="20" y="430" width="860" height="72" rx="8" fill="#f9fafb" stroke="#9ca3af"/>
  <text x="450" y="452" text-anchor="middle" font-size="12" font-weight="bold" fill="#374151">两种实现都只分担网络读写和协议解析，命令执行始终在主线程；io-threads 默认 1，表示关闭</text>
  <text x="450" y="472" text-anchor="middle" font-size="11" fill="#4b5563">8.2：IO 线程负责释放 argv、与主线程并行、内存预取　8.4：lookahead 前瞻解析 Pipeline 里的命令</text>
  <text x="450" y="490" text-anchor="middle" font-size="11" fill="#4b5563">8.8：主从复制连接也交给 IO 线程　8.12：io-threads-client-types 指定哪些连接交给 IO 线程</text>
</svg>


|配置|6.0 到 7.4|8.0 起|
|---|---|---|
|**io-threads**|默认 1，即关闭；数量包含主线程，取值 1 到 128，只能在启动时设定；7.2 及以前的 redis.conf 注明开了 TLS 时不能用|默认值和取值同左；redis.conf 里不再有 TLS 的限制说明|
|**io-threads-do-reads**|默认 no，只多线程写；设成 yes 才多线程读和解析|被忽略，读、解析、写都在 IO 线程|
|**线程数怎么定**|至少 4 核才开，留一个空闲核：4 核设 2 到 3 个，8 核设 6 个，超过 8 个帮助不大|4 核设 3 个，8 核设 7 个；`INFO` 新增 Threads 小节，可以看各线程的负载|

**6.0 的做法**是主线程把一轮里的读写任务分出去，再等它们做完：

1. 读事件触发时，`readQueryFromClient` 发现开了 IO 线程，就先不读，把 client 放进待读队列。
2. `beforeSleep` 里，主线程把待读的 client 按轮询分到各个线程的列表里（主线程自己也分一份），通知 IO 线程开始读和解析。
3. 主线程处理完自己那份，自旋等待所有 IO 线程的计数归零。
4. 主线程依次执行这些 client 已经解析好的命令。
5. 写回复也一样：把待写的 client 分给 IO 线程写，主线程自旋等完成，没写完的再注册写事件。

待写的客户端少于线程数的 2 倍时，这一轮不启用 IO 线程，由主线程自己写；IO 线程空转 100 万次还没活干，就停在一把由主线程持有的互斥锁上，不再占 CPU。

**设了 `io-threads-do-reads yes` 就开启多线程了吗？** 没有。决定是否开启 IO 线程的是 `io-threads`，它大于 1 才有 IO 线程；`io-threads-do-reads` 只决定已开启的 IO 线程要不要连读和解析也一起做。只设后者、`io-threads` 仍是 1 时，Redis 还是完全单线程处理网络。

**8.0 的新实现**（8.0-M03 引入）不再让主线程每轮分发、等待：

1. 主线程 accept 新连接后，把它分给当前客户端最少的 IO 线程，从此由这个线程的事件循环监听它。
2. IO 线程读请求、解析出完整的命令，把 client 交回主线程，并通过事件通知唤醒主线程。
3. 主线程执行命令，把 client 交还 IO 线程。
4. IO 线程把回复写回 socket。

主从复制连接、Pub/Sub、`MONITOR`、正在阻塞等待的客户端、开了客户端缓存跟踪的客户端，在 8.0 里仍由主线程直接处理，因为主线程可能随时要给它们写数据。

8.0 之后每个版本都在优化 IO 线程：8.2 把 argv 等对象的释放交给 IO 线程，让 IO 线程和主线程并行工作、减少相互通知，并加了内存预取；8.4 加了前瞻预取，提前解析 Pipeline 里的多条命令（新配置 `lookahead`，默认 16），8.4 发布说明给的测试是 4 核、10% `SET` 加 90% `GET` 的缓存场景吞吐提升 30% 以上；8.8 把主从复制连接也交给 IO 线程；8.12 新增 `io-threads-client-types`（默认 `all`），可以指定哪些类型的连接交给 IO 线程。

## 参考资料

1. [Redis 官方文档](https://redis.io/docs/latest/)：《Redis data types》、《Redis Streams》、《Redis Pub/sub》、《Redis keyspace notifications》、《Redis serialization protocol specification》、《HELLO》、《SETBIT》、《GEORADIUS》、《ZRANGEBYSCORE》、《BRPOPLPUSH》、《Redis Open Source 8.0 release notes》
2. Redis，[redis/redis](https://github.com/redis/redis)：5.0 `src/dict.c`、`src/server.h`；6.0 `redis.conf`、`src/networking.c`；7.0 `src/dict.c`、`src/rdb.c`、`src/quicklist.c`；7.2 `src/t_list.c`、`src/t_set.c`；7.4 `src/dict.c`；8.0 `src/server.h`、`src/server.c`、`src/object.c`、`src/sds.c`、`src/listpack.c`、`src/bio.h`、`src/ae_epoll.c`、`src/iothread.c`、`src/hyperloglog.c`、`src/geohash.h`、`redis.conf`；8.2 `src/server.h`、`src/server.c`；8.12 `src/t_zset.c`、`src/zset_btree.c`；8.0、8.2、8.4、8.6、8.8、8.10、8.12 `00-RELEASENOTES`
3. JavaGuide，[《Redis 专题》](https://javaguide.cn/database/redis/)：《Redis常见面试题总结(上)》、《Redis 5 种基本数据类型详解》、《Redis 3 种特殊数据类型详解》、《Redis为什么用跳表实现有序集合》、《如何基于Redis实现延时任务？》、《如何基于Redis实现消息队列？》
4. 蒋德钧，[《Redis 核心技术与实战》](https://time.geekbang.org/column/intro/100056701)：《01 | 基本架构：一个键值数据库包含什么？》、《02 | 数据结构：快速的Redis有哪些慢操作？》、《03 | 高性能IO模型：为什么单线程Redis能那么快？》、《10 | 第1～9讲课后思考题答案及常见问题答疑》、《11 | “万金油”的String，为什么不好用了？》、《12 | 有一亿个keys要统计，应该用哪种集合？》、《13 | GEO是什么？还可以定义新的数据类型吗？》、《14 | 如何在Redis中保存时间序列数据？》、《15 | 消息队列的考验：Redis有哪些解决方案？》、《22 | 第11～21讲课后思考题答案及常见问题答疑》、《39 | Redis 6.0的新特性：多线程、客户端缓存与安全》、《加餐（四） | Redis客户端如何与服务器端交换命令和数据？》
5. 蒋德钧，[《Redis 源码剖析与实战》](https://time.geekbang.org/column/intro/100084301)：《01 | 带你快速攻略Redis源码的整体架构》、《02 | 键值对中字符串的实现，用char*还是结构体？》、《03 | 如何实现一个性能优异的Hash表？》、《04 | 内存友好的数据结构该如何细化设计？》、《05 | 有序集合为何能同时支持点查询和范围查询？》、《06 | 从ziplist到quicklist，再到listpack的启发》、《07 | 为什么Stream使用了Radix Tree？》、《08 | Redis server启动后会做哪些操作？》、《09 | Redis事件驱动框架（上）：何时使用select、poll、epoll？》、《10 | Redis事件驱动框架（中）：Redis实现了Reactor模型吗？》、《11 | Redis事件驱动框架（下）：Redis有哪些事件？》、《12 | Redis真的是单线程吗？》、《13 | Redis 6.0多IO线程的效率提高了吗？》、《答疑1 | 第1~6讲课后思考题答案及常见问题答疑》、《答疑2 | 第7~12讲课后思考题答案及常见问题答疑》、《答疑3 | 第13~18讲课后思考题答案及常见问题答疑》
6. 小林coding，[《图解 Redis》](https://xiaolincoding.com/redis/)：《什么是 Redis？》、《Redis 常见面试题》、《Redis 数据结构》、《Redis 常见数据类型和应用场景》
7. 付磊、张益军，《Redis开发与运维》
