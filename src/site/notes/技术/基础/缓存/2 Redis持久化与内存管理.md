---
{"dg-publish":true,"permalink":"/技术/基础/缓存/2 Redis持久化与内存管理/","tags":["Redis"],"dgShowToc":true,"dg-note-properties":{"tags":["Redis"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 404" width="900" height="404" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>Redis持久化与内存管理全文结构</title>
<defs>
<marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker>
<marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#059669"/></marker>
</defs>
<rect x="0.5" y="0.5" width="899" height="403" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="250" y="16" width="400" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="41" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">Redis 持久化与内存管理</text>
<line x1="450" y1="56" x2="450" y2="70" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="70" width="860" height="152" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="34" y="91" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">持久化：宕机后能恢复多少</text>
<rect x="36" y="104" width="360" height="104" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="216" y="128" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">1 AOF</text>
<text x="216" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">写后日志 · appendfsync 三种回写策略</text>
<text x="216" y="173" font-size="11.5" fill="#4b5563" text-anchor="middle">重写：子进程按内存现状生成新文件</text>
<text x="216" y="194" font-size="11.5" fill="#4b5563" text-anchor="middle">7.0 起 Multi-Part AOF · 加载与修复</text>
<rect x="504" y="104" width="360" height="104" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="684" y="128" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 RDB 与混合持久化</text>
<text x="684" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">save 与 bgsave · fork 与写时复制</text>
<text x="684" y="173" font-size="11.5" fill="#4b5563" text-anchor="middle">快照频率 · RDB 文件结构</text>
<text x="684" y="194" font-size="11.5" fill="#4b5563" text-anchor="middle">混合持久化 · 三种方式怎么选</text>
<text x="450" y="139" font-size="11" fill="#1e3a8a" text-anchor="middle">RDB 做基础文件</text>
<line x1="502" y1="147" x2="400" y2="147" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<line x1="398" y1="177" x2="500" y2="177" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="450" y="195" font-size="11" fill="#1e3a8a" text-anchor="middle">重写也靠 fork</text>
<line x1="450" y1="222" x2="450" y2="238" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="238" width="860" height="150" rx="8" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="34" y="259" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">内存管理：内存能装多少（到期的先删，超过 maxmemory 再淘汰）</text>
<rect x="36" y="272" width="256" height="102" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="164" y="296" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">3 过期删除</text>
<text x="164" y="320" font-size="11.5" fill="#4b5563" text-anchor="middle">绝对时间戳 · 过期字典</text>
<text x="164" y="341" font-size="11.5" fill="#4b5563" text-anchor="middle">惰性删除 + 定期删除</text>
<text x="164" y="362" font-size="11.5" fill="#4b5563" text-anchor="middle">字段级过期 · 主从中的过期</text>
<rect x="322" y="272" width="256" height="102" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="450" y="296" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">4 内存淘汰</text>
<text x="450" y="320" font-size="11.5" fill="#4b5563" text-anchor="middle">maxmemory · 10 种淘汰策略</text>
<text x="450" y="341" font-size="11.5" fill="#4b5563" text-anchor="middle">近似 LRU · LFU · 淘汰池</text>
<text x="450" y="362" font-size="11.5" fill="#4b5563" text-anchor="middle">lazy free · 缓存污染</text>
<rect x="608" y="272" width="256" height="102" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="736" y="296" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">5 内存占用与碎片</text>
<text x="736" y="320" font-size="11.5" fill="#4b5563" text-anchor="middle">INFO memory · 碎片整理</text>
<text x="736" y="341" font-size="11.5" fill="#4b5563" text-anchor="middle">客户端输入、输出缓冲区</text>
<text x="736" y="362" font-size="11.5" fill="#4b5563" text-anchor="middle">省内存的写法</text>
<line x1="292" y1="323" x2="320" y2="323" stroke="#059669" stroke-width="1.5" marker-end="url(#e-green)"/>
</svg>


|章节|说明|
|---|---|
|**1 AOF**|AOF 是写后日志，命令先执行、后记日志；丢多少取决于 `appendfsync`，默认的 `everysec` 一般丢 1 秒，最坏约 2 秒。文件太大时由子进程按内存现状重写，7.0 起 AOF 改成一个目录，里面是一个基础文件加若干增量文件。|
|**2 RDB 与混合持久化**|RDB 是某一时刻的内存快照。`BGSAVE` 靠 fork 和写时复制让主线程一边接着写、一边生成快照，主线程只在 fork 那一下停顿。混合持久化用 RDB 做 AOF 的基础文件，5.0 起默认开启。|
|**3 过期删除**|过期时间以毫秒级绝对时间戳存在过期字典里，靠惰性删除加定期删除清理：访问时顺手检查，后台按 CPU 预算分批扫描。从库不自己删过期 key，等主库发来的 DEL。|
|**4 内存淘汰**|内存超过 `maxmemory` 时，Redis 在执行命令前按策略淘汰 key。默认的 `noeviction` 只报错、不淘汰；LRU、LFU、LRM 都是抽样加 16 格淘汰池的近似算法。当缓存用时首选 `allkeys-lru`，有扫描式访问时换成 LFU。|
|**5 内存占用与碎片**|`used_memory` 是 Redis 申请的内存，`used_memory_rss` 是操作系统实际给的，两者之比是碎片率。碎片靠重启或主动整理回收；客户端输入、输出缓冲区要设上限，否则一个读得慢的客户端就可能吃掉大量内存。|

## 1 AOF

**AOF（Append Only File）把每条改了数据的命令追加到日志文件里，重启时重放一遍就能恢复数据。它是写后日志，宕机丢多少取决于什么时候 fsync；文件越写越大，要靠子进程重写来压缩。**

全篇用到一组通用 key：`user:1001`（Hash，用户资料）、`counter:1001`（String，计数器）、`leaderboard`（ZSet，排行榜）、`uv:page:1001`（HyperLogLog，页面访客数）。前两章跟着计数器的一次减 1 走，比如有人领走一个限量名额，剩余份数从 1000 变成 999：

```
127.0.0.1:6379> SET counter:1001 1000
OK
127.0.0.1:6379> DECRBY counter:1001 1
(integer) 999
```

### 1.1 写后日志

**AOF 先执行命令、再把命令写进日志：好处是不用另外检查语法，也不挡住当前这条命令；代价是命令执行完、还没写进日志时宕机，这条命令就丢了，而且写日志在主线程里，磁盘慢时会拖慢下一条命令。**

数据库一般用 **WAL（Write-Ahead Logging，写前日志）**：先把修改记进日志，再改数据，MySQL 的 redo log 就是这样（见[《MySQL日志》](../数据库/2%20MySQL日志)）。Redis 反过来，命令在内存里执行成功了才记日志。

|对比项|写前日志（WAL）|写后日志（AOF）|
|---|---|---|
|**顺序**|先记日志，再改数据|先执行命令改内存，再记日志|
|**记什么**|数据页的物理修改，或行的变化|命令本身，按 RESP 请求的格式|
|**错误命令**|写日志前要先确认操作合法|报错的命令、只读的命令没有改数据，不会进日志，不用再检查一遍|
|**对当前命令**|日志写完才算成功|命令执行完就算成功，记日志不挡它|
|**风险**|日志写得慢会拖慢提交|执行完还没写进日志就宕机，命令丢失；写日志在主线程，磁盘慢时拖慢后面的命令|
|**例子**|InnoDB 改一行，先写 redo|`DECRBY counter:1001 1` 执行成功、计数器变成 999 后，才追加到 AOF|

上面两条命令在 AOF 里是这样的（`*` 后面是参数个数，`$` 后面是下一个参数的字节数，RESP 协议见[《Redis数据结构与线程模型》](1%20Redis数据结构与线程模型)）：

```
*2          ← 第一次写入 0 号库前先记一条 SELECT 0
$6
SELECT
$1
0
*3          ← SET counter:1001 1000：3 个参数
$3
SET
$12
counter:1001
$4
1000
*3          ← DECRBY counter:1001 1
$6
DECRBY
$12
counter:1001
$1
1
```

带相对时间的命令会换成绝对时间再写：`EXPIRE user:1001 3600` 在 AOF 里记成 `PEXPIREAT user:1001 <到期的毫秒时间戳>`，`SET ... EX` 记成 `SET ... PXAT`。这样过了几个小时再重放，key 也不会多活几个小时。

两个风险都和“日志什么时候真正落到磁盘”有关，这由 `appendfsync` 决定。

### 1.2 三种回写策略

**一条写命令执行后先进内存里的 `aof_buf`，每轮事件循环结束前 `write()` 进内核页缓存，再由 `fsync()` 刷到磁盘。`appendfsync` 决定 fsync 的时机：`always` 每轮都同步 fsync，`everysec` 每秒由后台线程做一次，`no` 交给操作系统。**

写一条 AOF 要经过三层，每层能扛住的故障不一样：

```
主线程执行 DECRBY counter:1001 1
        │ 追加
        ▼
   aof_buf（Redis 进程内存）         ← Redis 进程崩溃：丢
        │ write()，每轮事件循环结束前（beforeSleep）
        ▼
   内核页缓存（操作系统内存）        ← Redis 进程崩溃：不丢；机器掉电、内核崩溃：丢
        │ fsync()
        ▼
   磁盘上的 AOF 文件                 ← 掉电也不丢
```

`write()` 之后，就算 Redis 进程被杀，数据还在页缓存里，操作系统迟早会刷盘；只有机器掉电或内核崩溃才会丢掉没 fsync 的部分。三种策略的差别就在 fsync：

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 528" width="900" height="528" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>AOF写入与刷盘</title>
<defs>
<marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker>
<marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker>
</defs>
<rect x="0.5" y="0.5" width="899" height="527" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" font-weight="bold">AOF 写入与刷盘：三种 appendfsync 策略</text>
<text x="30" y="56" font-size="12" fill="#6b7280">以 DECRBY counter:1001 1 为例；同一轮事件循环里的命令共用一次 write，回复在本轮末尾统一发出</text>
<rect x="20" y="76" width="150" height="56" rx="6" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="95" y="99" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">执行命令</text>
<text x="95" y="119" font-size="11.5" fill="#4b5563" text-anchor="middle">改内存：1000 → 999</text>
<rect x="257" y="76" width="150" height="56" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="332" y="99" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">aof_buf</text>
<text x="332" y="119" font-size="11.5" fill="#1e3a8a" text-anchor="middle">Redis 进程内存</text>
<rect x="493" y="76" width="150" height="56" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="568" y="99" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">内核页缓存</text>
<text x="568" y="119" font-size="11.5" fill="#1e3a8a" text-anchor="middle">操作系统内存</text>
<rect x="730" y="76" width="150" height="56" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="805" y="99" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">磁盘上的 AOF 文件</text>
<text x="805" y="119" font-size="11.5" fill="#065f46" text-anchor="middle">appendonlydir/</text>
<line x1="170" y1="104" x2="255" y2="104" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="212" y="97" font-size="11.5" fill="#374151" text-anchor="middle">追加</text>
<line x1="407" y1="104" x2="491" y2="104" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="449" y="97" font-size="11.5" fill="#374151" text-anchor="middle">write()</text>
<line x1="643" y1="104" x2="728" y2="104" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="685" y="97" font-size="11.5" fill="#374151" text-anchor="middle">fsync()</text>
<text x="95" y="154" font-size="11.5" fill="#6b7280" text-anchor="middle">命令执行成功才记日志</text>
<text x="332" y="154" font-size="11.5" fill="#b91c1c" text-anchor="middle">进程崩溃：丢</text>
<text x="568" y="154" font-size="11.5" fill="#065f46" text-anchor="middle">进程崩溃：不丢</text>
<text x="568" y="172" font-size="11.5" fill="#b91c1c" text-anchor="middle">掉电、内核崩溃：丢</text>
<text x="805" y="154" font-size="11.5" fill="#065f46" text-anchor="middle">掉电也不丢</text>
<line x1="20" y1="188" x2="880" y2="188" stroke="#e5e7eb" stroke-width="1.2" stroke-dasharray="4 3"/>
<rect x="20" y="200" width="130" height="84" rx="6" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="85" y="236" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">always</text>
<text x="85" y="256" font-size="11.5" fill="#4b5563" text-anchor="middle">每轮同步 fsync</text>
<rect x="170" y="216" width="120" height="52" rx="6" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="230" y="247" font-size="12" fill="#1f2937" text-anchor="middle">执行一批命令</text>
<line x1="290" y1="242" x2="308" y2="242" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="310" y="216" width="90" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="355" y="247" font-size="12" fill="#1e3a8a" text-anchor="middle">write()</text>
<line x1="400" y1="242" x2="418" y2="242" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="420" y="216" width="150" height="52" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="495" y="237" font-size="12" fill="#92400e" text-anchor="middle" font-weight="bold">fsync()</text>
<text x="495" y="256" font-size="11.5" fill="#92400e" text-anchor="middle">主线程等它做完</text>
<line x1="570" y1="242" x2="588" y2="242" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="590" y="216" width="100" height="52" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="640" y="247" font-size="12" fill="#065f46" text-anchor="middle">发回复</text>
<text x="708" y="236" font-size="11.5" fill="#065f46" font-weight="bold">已回复的写不丢</text>
<text x="708" y="256" font-size="11.5" fill="#4b5563">吞吐受磁盘同步写延迟限制</text>
<rect x="20" y="300" width="130" height="124" rx="6" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="85" y="354" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">everysec</text>
<text x="85" y="374" font-size="11.5" fill="#4b5563" text-anchor="middle">默认 · 后台线程 fsync</text>
<rect x="170" y="314" width="120" height="52" rx="6" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="230" y="345" font-size="12" fill="#1f2937" text-anchor="middle">执行一批命令</text>
<line x1="290" y1="340" x2="308" y2="340" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="310" y="314" width="90" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="355" y="345" font-size="12" fill="#1e3a8a" text-anchor="middle">write()</text>
<line x1="400" y1="340" x2="418" y2="340" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="420" y="314" width="100" height="52" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="470" y="345" font-size="12" fill="#065f46" text-anchor="middle">发回复</text>
<line x1="355" y1="366" x2="355" y2="380" stroke="#2563eb" stroke-width="1.4" stroke-dasharray="3 2" marker-end="url(#e-blue)"/>
<rect x="310" y="382" width="380" height="34" rx="6" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="500" y="404" font-size="12" fill="#1e3a8a" text-anchor="middle">后台线程：距上次 fsync 满 1 秒就做一次 fsync()</text>
<text x="708" y="334" font-size="11.5" fill="#065f46" font-weight="bold">一般丢 1 秒</text>
<text x="708" y="356" font-size="11.5" fill="#4b5563">上次 fsync 没做完时，</text>
<text x="708" y="376" font-size="11.5" fill="#4b5563">write 最多推迟 2 秒，</text>
<text x="708" y="396" font-size="11.5" fill="#4b5563">回复照常发出</text>
<text x="708" y="416" font-size="11.5" fill="#b91c1c" font-weight="bold">最坏丢约 2 秒</text>
<rect x="20" y="440" width="130" height="72" rx="6" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="85" y="471" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">no</text>
<text x="85" y="491" font-size="11.5" fill="#4b5563" text-anchor="middle">交给内核</text>
<rect x="170" y="450" width="120" height="52" rx="6" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="230" y="481" font-size="12" fill="#1f2937" text-anchor="middle">执行一批命令</text>
<line x1="290" y1="476" x2="308" y2="476" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="310" y="450" width="90" height="52" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="355" y="481" font-size="12" fill="#1e3a8a" text-anchor="middle">write()</text>
<line x1="400" y1="476" x2="418" y2="476" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="420" y="450" width="100" height="52" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="470" y="481" font-size="12" fill="#065f46" text-anchor="middle">发回复</text>
<rect x="540" y="450" width="150" height="52" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 3"/>
<text x="615" y="471" font-size="12" fill="#4b5563" text-anchor="middle">之后由内核</text>
<text x="615" y="490" font-size="12" fill="#4b5563" text-anchor="middle">回写脏页</text>
<text x="708" y="471" font-size="11.5" fill="#b91c1c" font-weight="bold">Linux 默认约 30 秒</text>
<text x="708" y="491" font-size="11.5" fill="#4b5563">最快，也最不安全</text>
</svg>


|策略|write() 谁做|fsync() 谁做、什么时候做|宕机最多丢多少|性能|例子|
|---|---|---|---|---|---|
|**always**|主线程，每轮事件循环一次|主线程，write 之后紧接着同步 fsync，fsync 完才给客户端发回复；fsync 失败直接退出进程|已经收到回复的写不丢，丢的只是还没回复的那一批|最慢，吞吐受磁盘同步写的延迟限制|限量名额的剩余份数这类每次变化都不能丢的数据，磁盘又是低延迟的本地 SSD|
|**everysec**（默认）|主线程，每轮事件循环一次|后台线程，距上次 fsync 满 1 秒就提交一个 fsync 任务|一般 1 秒；磁盘慢、上一次 fsync 还没做完时，write 最多推迟 2 秒，最坏约 2 秒|接近 `no`，主线程不等 fsync|大多数要持久化的场景|
|**no**|主线程，每轮事件循环一次|不主动 fsync，由内核回写脏页|看内核配置，Linux 默认大约 30 秒|最快|丢一段时间也无所谓的数据|

**`always` 会丢数据吗？** 不会丢已经回复过的写。`beforeSleep` 里先调 `flushAppendOnlyFile`（write 加 fsync），然后才把回复写给客户端，源码注释写明这个顺序就是为 `always` 安排的。同一轮事件循环里多个客户端的命令共用一次 write 和一次 fsync，相当于组提交。宕机时丢的只是“已经执行、还没 fsync、也还没回复”的命令，客户端没收到成功，会当作失败处理。

**为什么 `everysec` 说是丢 1 秒，实际可能丢 2 秒？** fsync 在后台线程做，但 write 仍在主线程。磁盘忙的时候，上一次 fsync 还没做完，这时主线程再对同一个文件 write 也会被卡住，所以 Redis 选择先不 write，把命令留在 `aof_buf` 里，回复照常发出去。推迟不到 2 秒就一直推；超过 2 秒就不再等，强行 write，`INFO persistence` 里的 `aof_delayed_fsync` 加 1，日志打印“Asynchronous AOF fsync is taking too long (disk is busy?)”。这样，已经回复的写最多可能在 `aof_buf` 和页缓存里待 2 秒左右，这时掉电就会丢。

磁盘慢时还有一个后果：强行 write 会把主线程卡住，所有命令一起变慢。怎么从延迟里认出它，见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)。write 失败（比如磁盘满了）时，`always` 下 Redis 直接退出，因为回复已经在输出缓冲区里、修改又撤不回来；另外两种策略下，数据留在 `aof_buf` 里稍后重试，期间拒绝写命令，返回 `MISCONF` 错误。

和 AOF 刷盘抢磁盘的，往往是正在生成 RDB 或重写 AOF 的子进程。`no-appendfsync-on-rewrite` 控制这段时间要不要 fsync：

|取值|有子进程在写文件时|代价|
|---|---|---|
|**no**（默认）|照常 fsync|子进程写盘重时，fsync 变慢，可能拖慢主线程|
|**yes**|不 fsync，相当于临时改成 `appendfsync no`|按 redis.conf 的说明，Linux 默认设置下最坏丢约 30 秒|

### 1.3 AOF 重写

**AOF 重写不读旧文件，而是由 fork 出来的子进程照着内存里的现状，给每个 key 生成最少的命令写成新文件；一个 key 被改了一千次，重写后只剩一条。**

AOF 只追加，同一个 key 的历史全在里面。计数器减了 200 次，AOF 里就有 1 条 `SET` 加 200 条 `DECRBY`，而恢复只需要最终结果。重写就是丢掉历史、只留现状。下表是关掉混合持久化（`aof-use-rdb-preamble no`）时新文件的内容；默认开着混合持久化，新文件直接写成 RDB 格式，见 2.5。

|key|旧 AOF 里|重写后|
|---|---|---|
|`counter:1001`|`SET counter:1001 1000`，再 200 条 `DECRBY counter:1001 1`|`SET counter:1001 800`|
|`user:1001`|多次 `HSET` 改年龄、城市，加一条带过期时间的命令|`HMSET` 写全部字段，再加一条 `PEXPIREAT`|
|`leaderboard`|每加一次分一条 `ZINCRBY`|若干条 `ZADD`，每条最多 64 个成员|
|已删除的 key|`SET` 之后又 `DEL`|不出现|

集合类型按每条最多 64 个元素（`AOF_REWRITE_ITEMS_PER_CMD`）拆成多条命令，避免加载时单条命令过大。

重写由子进程完成，主线程只在 fork 那一下停顿；fork 和写时复制的原理见 2.2。触发方式有三种：

|触发方式|条件|例子|
|---|---|---|
|**手动**|执行 `BGREWRITEAOF`；如果正在生成 RDB，先记下来，等它结束再做|在业务低峰期手动压缩一次|
|**自动**|AOF 当前大小超过 `auto-aof-rewrite-min-size`（默认 64mb），并且比上次重写后的大小增长了 `auto-aof-rewrite-percentage`（默认 100，即翻了一倍）；percentage 设成 0 就关闭自动重写|上次重写后是 100MB，长到 200MB 时触发|
|**运行时开启 AOF**|`CONFIG SET appendonly yes`，先重写一次生成初始文件|从只开 RDB 切换到开 AOF|

**为什么重写不在主线程做，也不和 RDB 同时做？** 重写要遍历全部 key，在主线程做会让几 GB 的实例停上好几秒；fork 出的子进程天然拿到 fork 那一刻的一致视图，不用加锁。同一时间只允许一个子进程（RDB、AOF 重写、模块的 fork 互斥），因为两个子进程同时往磁盘写大文件会互相抢 IO，各自的写时复制也会让内存再多出一份。

子进程写新文件时，默认每写 4MB 就 fsync 一次（`aof-rewrite-incremental-fsync yes`，4.0 到 6.0 是每 32MB），免得最后一次性刷几个 GB，把磁盘堵住。

### 1.4 7.0 起的 Multi-Part AOF

**7.0 起 AOF 是一个目录里的多份文件：重写开始时，主进程先换一个新的增量文件接着写，子进程只负责生成新的基础文件；完成后改一下清单就算切换，不再需要重写缓冲区。**

目录由 `appenddirname` 指定（默认 `appendonlydir`），里面三类文件：

```
appendonlydir/
├── appendonly.aof.1.base.rdb    ← 基础文件（base）：上次重写时的全量数据，开混合持久化时是 RDB 格式，最多一个
├── appendonly.aof.1.incr.aof    ← 增量文件（incr）：之后的写命令，可能有多个，按序号重放
└── appendonly.aof.manifest      ← 清单（manifest）：列出当前有效的文件
```

清单是纯文本，一行一个文件，`type` 是 `b`（基础）、`i`（增量）或 `h`（历史，等待删除）：

```
file appendonly.aof.1.base.rdb seq 1 type b
file appendonly.aof.1.incr.aof seq 1 type i
```

重写的过程：

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 514" width="900" height="514" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>Multi-Part AOF重写</title>
<defs>
<marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker>
</defs>
<rect x="0.5" y="0.5" width="899" height="513" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" font-weight="bold">7.0 起的 AOF 重写：换一个增量文件接着写，改清单完成切换</text>
<text x="30" y="56" font-size="12" fill="#6b7280">appendonlydir 目录里的文件在重写前、中、后的变化；混合持久化开启（默认），所以基础文件是 RDB 格式</text>
<rect x="20" y="72" width="250" height="334" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="145" y="95" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">① 重写前</text>
<rect x="30" y="108" width="230" height="42" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="40" y="126" font-size="12" fill="#1e3a8a">appendonly.aof.1.base.rdb</text>
<text x="40" y="142" font-size="11" fill="#4b5563">基础文件：上次重写时的全量</text>
<rect x="30" y="158" width="230" height="42" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="40" y="176" font-size="12" fill="#065f46">appendonly.aof.1.incr.aof</text>
<text x="40" y="192" font-size="11" fill="#4b5563">增量文件：主进程正在追加</text>
<rect x="30" y="312" width="230" height="84" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="40" y="332" font-size="12" fill="#1f2937" font-weight="bold">appendonly.aof.manifest</text>
<text x="40" y="352" font-size="11.5" fill="#4b5563">1.base.rdb　seq 1　type b</text>
<text x="40" y="369" font-size="11.5" fill="#4b5563">1.incr.aof　seq 1　type i</text>
<line x1="272" y1="229" x2="323" y2="229" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="297" y="216" font-size="11" fill="#374151" text-anchor="middle">fork 前</text>
<text x="297" y="248" font-size="11" fill="#374151" text-anchor="middle">开新增量</text>
<rect x="325" y="72" width="250" height="334" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="450" y="95" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">② 重写中</text>
<rect x="335" y="108" width="230" height="42" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="345" y="126" font-size="12" fill="#1e3a8a">appendonly.aof.1.base.rdb</text>
<text x="345" y="142" font-size="11" fill="#4b5563">不变</text>
<rect x="335" y="158" width="230" height="42" rx="6" fill="#ffffff" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="345" y="176" font-size="12" fill="#065f46">appendonly.aof.1.incr.aof</text>
<text x="345" y="192" font-size="11" fill="#4b5563">不再写入</text>
<rect x="335" y="208" width="230" height="42" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="345" y="226" font-size="12" fill="#065f46" font-weight="bold">appendonly.aof.2.incr.aof</text>
<text x="345" y="242" font-size="11" fill="#065f46">新开的增量文件，新命令只写这里</text>
<rect x="335" y="258" width="230" height="42" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2" stroke-dasharray="4 3"/>
<text x="345" y="276" font-size="12" fill="#92400e">temp-rewriteaof-bg-&lt;pid&gt;.aof</text>
<text x="345" y="292" font-size="11" fill="#92400e">子进程写 fork 时刻的全量</text>
<rect x="335" y="312" width="230" height="84" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="345" y="332" font-size="12" fill="#1f2937" font-weight="bold">appendonly.aof.manifest</text>
<text x="345" y="352" font-size="11.5" fill="#4b5563">1.base.rdb　seq 1　type b</text>
<text x="345" y="369" font-size="11.5" fill="#4b5563">1.incr.aof　seq 1　type i</text>
<text x="345" y="386" font-size="11.5" fill="#065f46">2.incr.aof　seq 2　type i</text>
<line x1="577" y1="229" x2="628" y2="229" stroke="#4b5563" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="602" y="216" font-size="11" fill="#374151" text-anchor="middle">改名</text>
<text x="602" y="248" font-size="11" fill="#374151" text-anchor="middle">换清单</text>
<rect x="630" y="72" width="250" height="334" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="755" y="95" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">③ 重写完成</text>
<rect x="640" y="108" width="230" height="42" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/>
<text x="650" y="126" font-size="12" fill="#1e3a8a" font-weight="bold">appendonly.aof.2.base.rdb</text>
<text x="650" y="142" font-size="11" fill="#4b5563">由临时文件改名而来</text>
<rect x="640" y="158" width="230" height="42" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="650" y="176" font-size="12" fill="#065f46">appendonly.aof.2.incr.aof</text>
<text x="650" y="192" font-size="11" fill="#4b5563">主进程继续追加</text>
<rect x="640" y="208" width="230" height="42" rx="6" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 3"/>
<text x="650" y="226" font-size="12" fill="#6b7280">1.base.rdb、1.incr.aof</text>
<text x="650" y="242" font-size="11" fill="#6b7280">标成历史（type h），后台删除</text>
<rect x="640" y="312" width="230" height="84" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="650" y="332" font-size="12" fill="#1f2937" font-weight="bold">appendonly.aof.manifest</text>
<text x="650" y="352" font-size="11.5" fill="#4b5563">2.base.rdb　seq 2　type b</text>
<text x="650" y="369" font-size="11.5" fill="#4b5563">2.incr.aof　seq 2　type i</text>
<text x="650" y="386" font-size="11" fill="#6b7280">先写临时清单，再改名覆盖</text>
<rect x="20" y="420" width="860" height="34" rx="6" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="34" y="442" font-size="12" fill="#065f46">重写中途宕机：清单还是旧的，按 1.base → 1.incr → 2.incr 依次重放，一条不少；重写失败则多留下一个增量文件</text>
<rect x="20" y="464" width="860" height="34" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="34" y="486" font-size="12" fill="#92400e">7.0 之前：只有一个 appendonly.aof，重写期间新命令另存进重写缓冲区、经管道发给子进程，最后由主线程追加剩余部分</text>
</svg>


|步骤|谁做|做什么|
|---|---|---|
|1|主进程|把 `aof_buf` 写出去，新开增量文件 `appendonly.aof.2.incr.aof` 并写进清单，之后的新命令只写这个文件|
|2|主进程|fork 子进程|
|3|子进程|把 fork 那一刻的内存写成临时文件 `temp-rewriteaof-bg-<pid>.aof`，fsync 后退出|
|4|主进程|把临时文件改名成 `appendonly.aof.2.base.rdb`；旧的基础文件和 `1.incr` 标成历史；先写临时清单，再改名覆盖旧清单，一步完成切换|
|5|后台|删除历史文件|

重写期间宕机，清单还是旧的：`1.base` 加 `1.incr` 加 `2.incr`，按顺序重放，一条不少。重写失败时新开的增量文件留下来，增量文件就会变成好几个。为了不越积越多，7.0 加了退避：连续失败 3 次后，自动重写按 1、2、4、8……分钟的间隔重试，最长 60 分钟；手动 `BGREWRITEAOF` 不受限制。

7.0 之前 AOF 是单个 `appendonly.aof`。重写期间，主进程把新命令同时写进旧 AOF 的缓冲区和一份 **AOF 重写缓冲区**，再通过管道陆续发给子进程；子进程写完后，主进程把剩下的部分追加到新文件末尾，再改名替换。

**为什么 7.0 要把 AOF 拆成多个文件？** 旧做法下，重写期间的每条新命令在内存里存两份、往磁盘写两次，还要占管道和 CPU；最后追加剩余部分是在主线程里做的，剩得多时会卡住主线程。拆成多个文件后，新命令只写一次，写进新的增量文件；切换只是改名加改清单，主线程不再需要追加数据。

7.0 启动时如果发现旧版本的单个 `appendonly.aof`、还没有目录，会自动建目录，把旧文件搬进去当基础文件。`INFO` 里的 `aof_rewrite_buffer_length` 在 7.0 删除了。

8.0 起 AOF 里会记录复制偏移量，恢复时能更可靠地判断哪份数据更新；8.10 起有 `BACKUP` 命令族，基于 Multi-Part AOF 在节点上做备份和恢复。

### 1.5 加载与文件损坏

**开了 AOF，启动时就只加载 AOF：先按清单加载基础文件，再按序号重放增量文件。文件末尾不完整时默认截掉、照常启动；中间坏了就拒绝启动，要用 `redis-check-aof` 修。**

```mermaid
flowchart TD
    A[启动] --> B{appendonly yes?}
    B -- 是 --> C[读清单 appendonly.aof.manifest]
    C --> D[加载基础文件<br/>RDB 格式按 RDB 解析]
    D --> E[按序号重放增量文件]
    B -- 否 --> F{有 dump.rdb?}
    F -- 是 --> G[加载 RDB]
    F -- 否 --> H[空数据启动]
```

开了 AOF 时，即使 `dump.rdb` 更新，也不会去读它，因为 AOF 通常更完整。重放命令要逐条执行，比直接载入 RDB 慢得多，这也是混合持久化要把基础文件写成 RDB 的原因。

|情况|怎么产生|Redis 怎么处理|怎么修|
|---|---|---|---|
|**尾部被截断**|写到一半掉电、磁盘满|`aof-load-truncated yes`（默认）：截掉最后那条不完整的命令，记一条日志后照常启动；设成 no 就拒绝启动|一般不用管；设成 no 时先用 `redis-check-aof --fix` 修|
|**尾部写坏**（8.4 起）|宕机时末尾写进了格式不对的数据，不只是缺了一截|`aof-load-corrupt-tail-max-size` 大于 0 时，坏的部分不超过这个字节数就自动截掉、照常启动；默认 0，不自动修|超过上限时同下一行|
|**中间损坏**|磁盘坏块、人为改坏|拒绝启动，日志里给出出错的位置|先备份，再 `redis-check-aof --fix`，从第一条坏命令起截掉后面的全部；不想丢后面的数据就手工修|
|**误执行了危险命令**|`FLUSHALL` 也会被记进 AOF|照常重放，数据又被清空一遍|见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)|

7.0 起 `redis-check-aof` 可以直接接收清单文件，`--fix` 只能截断最后一个文件。开了 `aof-timestamp-enabled`（7.0 起，默认 no）时，AOF 里会带时间戳注释，可以用 `redis-check-aof --truncate-to-timestamp` 把文件截到某个时间点。RDB 有对应的 `redis-check-rdb`，但它只检查、不修复。

备份也跟着 7.0 变了：之前直接拷贝那一个文件就行；7.0 起要先 `CONFIG SET auto-aof-rewrite-percentage 0` 关掉自动重写，确认 `aof_rewrite_in_progress` 是 0，再拷贝整个目录（或者先建硬链接，马上恢复自动重写），最后改回原值。Redis 对目录里的文件只追加或整体替换，所以硬链接下来的内容是一致的。

## 2 RDB 与混合持久化

**RDB（Redis Database）把某一时刻的全部数据写成一个紧凑的二进制快照，恢复时直接载入，比重放 AOF 快得多；代价是两次快照之间的修改会丢。混合持久化把两者拼在一起。**

### 2.1 save 与 bgsave

**`SAVE` 在主线程里生成快照，期间不处理任何命令；`BGSAVE` fork 一个子进程去写，主线程只在 fork 那一下停顿，之后照常服务。**

|触发方式|在哪生成|说明|例子|
|---|---|---|---|
|**`SAVE` 命令**|主线程|写完之前所有客户端都在等，线上基本不用|停服迁移前手动存一份|
|**`BGSAVE` 命令**|子进程|已有子进程在跑时报错；`BGSAVE SCHEDULE` 等正在进行的 AOF 重写结束再做|手动备份|
|**`save` 规则**|子进程|serverCron 发现“距上次快照超过 N 秒，且至少有 M 次修改”就触发|`save 3600 1 300 100 60 10000`|
|**全量复制**|子进程|主库给从库做全量同步时生成 RDB，无盘复制时直接写进网络连接，见[《Redis高可用与集群》](3%20Redis高可用与集群)|新从库第一次连上来|
|**`SHUTDOWN`**|主线程|配置了 save 规则时，关机前同步存一次；`SHUTDOWN NOSAVE` 不存|正常停机|
|**`FLUSHALL`**|主线程|配置了 save 规则时，清空后立刻存一份空快照|误清空后，`dump.rdb` 也被空快照覆盖|
|**`DEBUG RELOAD`**|主线程|存一份再重新加载，调试用|—|

子进程把数据写进临时文件 `temp-<pid>.rdb`，fsync 后改名覆盖 `dump.rdb`，所以磁盘上要留出两份 RDB 的空间，而已经生成的 RDB 文件随时可以安全拷贝。

**RDB 会阻塞主线程吗？** `SAVE` 会，从头阻塞到尾。`BGSAVE` 的阻塞集中在 fork：fork 在主线程里执行，要复制页表，内存越大越慢。fork 之后主线程照常服务，但还有两类间接影响：主线程第一次改某个内存页时要等内核复制这一页；子进程大量写盘，会和 AOF 的 fsync 抢磁盘。

最近一次 `BGSAVE` 失败时，默认（`stop-writes-on-bgsave-error yes`）Redis 拒绝所有写命令，返回 `MISCONF` 错误，逼你发现持久化坏了；下一次后台快照成功后自动恢复。有完善的磁盘和持久化监控时，可以设成 no。

### 2.2 fork 与写时复制

**fork 只复制页表、不复制内存，父子进程共享同一批物理页；谁先写某一页，内核才把这一页复制一份。所以子进程看到的永远是 fork 那一刻的数据，主进程照样能写。**

进程访问的是虚拟地址，**页表（page table）** 记录每个虚拟页对应哪个物理页，Linux 上一页通常是 4KB。`BGSAVE` 时：

1. 主线程调 `fork()`。内核给子进程复制一份页表和文件描述符等，两份页表指向同一批物理页，并把这些页都标成只读。这一步在主线程里完成，耗时和内存大小成正比。
2. 子进程遍历内存里的数据，序列化写进临时 RDB 文件。
3. 主线程继续执行命令。执行 `DECRBY counter:1001 1` 时，`counter:1001` 所在的页是只读的，写入触发缺页异常（page fault）；内核分配一个新的物理页，把原页内容复制过去，让主进程的页表指向新页，然后写入。子进程的页表仍指向旧页，它看到的计数器还是 1000。这就是**写时复制（Copy-On-Write，COW）**。
4. 子进程写完、fsync、改名，退出；主进程在 serverCron 里发现子进程结束，做收尾。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 440" width="900" height="440" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>fork与写时复制</title>
<defs>
<marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker>
<marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker>
</defs>
<rect x="0.5" y="0.5" width="899" height="439" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" font-weight="bold">fork 与写时复制：子进程看到的是 fork 那一刻的数据</text>
<text x="30" y="56" font-size="12" fill="#6b7280">一页 4KB；子进程生成快照期间，主进程执行 DECRBY counter:1001 1</text>
<rect x="20" y="72" width="420" height="308" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="34" y="96" font-size="13" fill="#1f2937" font-weight="bold">① fork 之后：共享同一批物理页，全部只读</text>
<text x="88" y="124" font-size="12" fill="#6b7280" text-anchor="middle">主进程页表</text>
<text x="234" y="124" font-size="12" fill="#6b7280" text-anchor="middle">物理内存</text>
<text x="380" y="124" font-size="12" fill="#6b7280" text-anchor="middle">子进程页表</text>
<g font-size="12" text-anchor="middle">
<rect x="40" y="136" width="96" height="30" rx="5" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/><text x="88" y="156" fill="#1e3a8a">虚拟页 0</text>
<rect x="40" y="176" width="96" height="30" rx="5" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/><text x="88" y="196" fill="#1e3a8a">虚拟页 1</text>
<rect x="40" y="216" width="96" height="30" rx="5" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/><text x="88" y="236" fill="#1e3a8a">虚拟页 2</text>
<rect x="40" y="256" width="96" height="30" rx="5" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/><text x="88" y="276" fill="#1e3a8a">虚拟页 3</text>
<rect x="172" y="136" width="124" height="30" rx="5" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/><text x="234" y="156" fill="#92400e">页 A</text>
<rect x="172" y="176" width="124" height="30" rx="5" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/><text x="234" y="196" fill="#92400e">页 B：计数器 1000</text>
<rect x="172" y="216" width="124" height="30" rx="5" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/><text x="234" y="236" fill="#92400e">页 C</text>
<rect x="172" y="256" width="124" height="30" rx="5" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/><text x="234" y="276" fill="#92400e">页 D</text>
<rect x="332" y="136" width="96" height="30" rx="5" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/><text x="380" y="156" fill="#065f46">虚拟页 0</text>
<rect x="332" y="176" width="96" height="30" rx="5" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/><text x="380" y="196" fill="#065f46">虚拟页 1</text>
<rect x="332" y="216" width="96" height="30" rx="5" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/><text x="380" y="236" fill="#065f46">虚拟页 2</text>
<rect x="332" y="256" width="96" height="30" rx="5" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/><text x="380" y="276" fill="#065f46">虚拟页 3</text>
</g>
<g stroke="#6b7280" stroke-width="1.2" fill="none">
<line x1="136" y1="151" x2="170" y2="151" marker-end="url(#e-gray)"/>
<line x1="136" y1="191" x2="170" y2="191" marker-end="url(#e-gray)"/>
<line x1="136" y1="231" x2="170" y2="231" marker-end="url(#e-gray)"/>
<line x1="136" y1="271" x2="170" y2="271" marker-end="url(#e-gray)"/>
<line x1="332" y1="151" x2="298" y2="151" marker-end="url(#e-gray)"/>
<line x1="332" y1="191" x2="298" y2="191" marker-end="url(#e-gray)"/>
<line x1="332" y1="231" x2="298" y2="231" marker-end="url(#e-gray)"/>
<line x1="332" y1="271" x2="298" y2="271" marker-end="url(#e-gray)"/>
</g>
<text x="234" y="306" font-size="11.5" fill="#92400e" text-anchor="middle">两边共享，标成只读</text>
<text x="34" y="346" font-size="11.5" fill="#4b5563">fork 只复制页表、不复制数据，两边指向同一批页；</text>
<text x="34" y="366" font-size="11.5" fill="#4b5563">页表约为内存的 1/512，24GB 实例约 48MB，复制时主线程停顿</text>
<rect x="460" y="72" width="420" height="308" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="474" y="96" font-size="13" fill="#1f2937" font-weight="bold">② 主进程写 counter:1001 所在的页之后</text>
<text x="528" y="124" font-size="12" fill="#6b7280" text-anchor="middle">主进程页表</text>
<text x="674" y="124" font-size="12" fill="#6b7280" text-anchor="middle">物理内存</text>
<text x="820" y="124" font-size="12" fill="#6b7280" text-anchor="middle">子进程页表</text>
<g font-size="12" text-anchor="middle">
<rect x="480" y="136" width="96" height="30" rx="5" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/><text x="528" y="156" fill="#1e3a8a">虚拟页 0</text>
<rect x="480" y="176" width="96" height="30" rx="5" fill="#dbeafe" stroke="#2563eb" stroke-width="1.6"/><text x="528" y="196" fill="#1e3a8a" font-weight="bold">虚拟页 1</text>
<rect x="480" y="216" width="96" height="30" rx="5" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/><text x="528" y="236" fill="#1e3a8a">虚拟页 2</text>
<rect x="480" y="256" width="96" height="30" rx="5" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/><text x="528" y="276" fill="#1e3a8a">虚拟页 3</text>
<rect x="612" y="136" width="124" height="30" rx="5" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/><text x="674" y="156" fill="#92400e">页 A</text>
<rect x="612" y="176" width="124" height="30" rx="5" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/><text x="674" y="196" fill="#4b5563">页 B（旧）：1000</text>
<rect x="612" y="216" width="124" height="30" rx="5" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/><text x="674" y="236" fill="#92400e">页 C</text>
<rect x="612" y="256" width="124" height="30" rx="5" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/><text x="674" y="276" fill="#92400e">页 D</text>
<rect x="612" y="296" width="124" height="30" rx="5" fill="#dbeafe" stroke="#2563eb" stroke-width="1.6"/><text x="674" y="316" fill="#1e3a8a" font-weight="bold">页 B′（新）：999</text>
<rect x="772" y="136" width="96" height="30" rx="5" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/><text x="820" y="156" fill="#065f46">虚拟页 0</text>
<rect x="772" y="176" width="96" height="30" rx="5" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/><text x="820" y="196" fill="#065f46">虚拟页 1</text>
<rect x="772" y="216" width="96" height="30" rx="5" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/><text x="820" y="236" fill="#065f46">虚拟页 2</text>
<rect x="772" y="256" width="96" height="30" rx="5" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/><text x="820" y="276" fill="#065f46">虚拟页 3</text>
</g>
<g stroke="#6b7280" stroke-width="1.2" fill="none">
<line x1="576" y1="151" x2="610" y2="151" marker-end="url(#e-gray)"/>
<line x1="576" y1="231" x2="610" y2="231" marker-end="url(#e-gray)"/>
<line x1="576" y1="271" x2="610" y2="271" marker-end="url(#e-gray)"/>
<line x1="772" y1="151" x2="738" y2="151" marker-end="url(#e-gray)"/>
<line x1="772" y1="191" x2="738" y2="191" marker-end="url(#e-gray)"/>
<line x1="772" y1="231" x2="738" y2="231" marker-end="url(#e-gray)"/>
<line x1="772" y1="271" x2="738" y2="271" marker-end="url(#e-gray)"/>
</g>
<path d="M576 191 H592 V311 H610" fill="none" stroke="#2563eb" stroke-width="1.6" marker-end="url(#e-blue)"/>
<text x="474" y="346" font-size="11.5" fill="#4b5563">写只读页触发缺页异常，内核只复制这一页；</text>
<text x="474" y="366" font-size="11.5" fill="#4b5563">主进程改指新页 B′，子进程仍读旧页 B（计数器还是 1000）</text>
<rect x="20" y="394" width="860" height="34" rx="6" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.2"/>
<text x="450" y="416" font-size="12" fill="#b91c1c" text-anchor="middle">多占的内存 = 被改过的页数 × 页大小（开 THP 时一页 2MB），看 current_cow_size；最坏全部页都被改，内存翻倍</text>
</svg>


**为什么快照期间还能写？** 主进程改的是自己的那份副本，子进程读的是 fork 时的旧页，两边互不影响。只被读、没被改的页始终只有一份。

**为什么用 fork，不用线程？** 线程和主线程共享同一份内存。主线程边改、线程边写，写出来的文件就不是某一个时刻的数据，除非加锁或者先整份复制一遍，前者拖慢主线程，后者内存翻倍。fork 加写时复制让操作系统按页、按需复制，免费得到一个时刻一致的快照。

代价有这几项：

|开销|取决于|数据|怎么看|
|---|---|---|---|
|**fork 阻塞主线程**|页表大小，和内存成正比|按 4KB 一页、每页 8 字节页表项算，24GB 实例的页表有 48MB；redis.io 列出的实测：VMware 上的 Linux 虚拟机约 12.8 毫秒/GB，物理机 9 到 13 毫秒/GB，EC2 旧实例（Xen 虚拟化）239 毫秒/GB|`INFO stats` 的 `latest_fork_usec`|
|**写时复制占的额外内存**|子进程运行期间被改过的页数|最坏所有页都被改了一遍，内存翻倍|`INFO persistence` 的 `current_cow_size`、`current_cow_peak`、`rdb_last_cow_size`、`aof_last_cow_size`|
|**主线程等页复制**|主进程第一次写某一页|每页复制一次，写得越分散，复制的页越多|—|
|**子进程写盘**|数据量|和 AOF 的 fsync 抢磁盘|—|

Redis 自己也尽量少碰内存页：同一时间只允许一个子进程；子进程运行期间，主进程尽量推迟哈希表扩容（rehash 会搬动大量内存，见[《Redis数据结构与线程模型》](1%20Redis数据结构与线程模型)），读 key 时也不更新它的访问时间，免得只读命令也触发页复制。

有两件事会把写时复制放大。一是**透明大页（Transparent Huge Pages，THP）**：开启后一页是 2MB，改一个字节也要复制 2MB，是 4KB 的 512 倍；二是大 key：实例里的大 key 让内存更大、fork 更慢，迁移也更慢。两者怎么排查、怎么处理，见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)。全量复制和延迟排查用到的 fork 都是这里讲的机制，见[《Redis高可用与集群》](3%20Redis高可用与集群)和[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)。

### 2.3 快照频率

**两次快照的间隔就是可能丢数据的窗口：拍得越勤丢得越少，但每次都要 fork 并写一整份数据。默认规则是“1 小时内至少 1 次修改、5 分钟内至少 100 次、1 分钟内至少 1 万次”，满足任一条就拍。**

`save` 规则的默认值要分清两套：

|启动方式|生效的规则|说明|
|---|---|---|
|**不带配置文件启动**|`3600 1`、`300 100`、`60 10000`|代码里的内置默认，至少从 5.0 起就是这三组|
|**用 5.0、6.0 自带的 redis.conf 启动**|`900 1`、`300 10`、`60 10000`|这两版配置文件里显式写了这三行，覆盖了内置默认|
|**用 6.2 起自带的 redis.conf 启动**|同内置默认|save 行被注释掉，只作示例；7.0 起示例合成一行 `# save 3600 1 300 100 60 10000`，到 8.12 没变|
|**`save ""`**|不自动快照|只关掉自动触发；手动 `BGSAVE`、全量复制照样会生成 RDB|

上一次后台快照失败后，即使规则满足，也要等 5 秒才会再试，免得一直 fork。

**能不能每秒拍一次？** 不能。每次快照都要 fork 一次、把全部数据写一遍：10GB 的实例每秒写 10GB，磁盘扛不住；前一次没写完，后一次也开始不了。只记录两次快照之间改了哪些数据的“增量快照”，又要额外的内存去跟踪修改。Redis 的答案是不做增量快照，而是用 AOF 补上两次快照之间的修改，也就是混合持久化。

`rdbcompression yes`（默认）用 LZF 压缩字符串，省磁盘、费一点子进程的 CPU。`rdbchecksum yes`（默认）在文件末尾写 CRC64 校验和，按 redis.conf 的说法，生成和加载会慢 10% 左右。

### 2.4 RDB 文件结构

**RDB 文件由文件头、辅助字段、各个库的键值对和结尾的校验和组成；每个键值对前面可以带过期时间和 LRU/LFU 信息，值按它在内存里的编码直接序列化，所以加载很快。**

```
REDIS0012                          ← 魔数 "REDIS" + 4 位版本号
FA redis-ver 8.0.0                 ← AUX 辅助字段（操作码 250），下同
FA redis-bits 64
FA ctime 1765500000
FA used-mem 1048576
FA aof-base 0                      ← 1 表示这是 AOF 的基础文件
FE 00                              ← SELECTDB（254）：下面是 0 号库
FB 04 01                           ← RESIZEDB（251）：4 个 key，其中 1 个带过期时间
FC <8 字节毫秒时间戳>               ← EXPIRETIME_MS（252）：下一个 key 的过期时间
F9 07                              ← FREQ（249）：LFU 计数，只在 LFU 类策略下写
10 user:1001 <listpack>            ← 类型码 16（listpack 编码的 Hash）+ key + 值
00 counter:1001 999                ← 类型码 0（String）
...
FF                                 ← EOF（255）
<8 字节 CRC64>                      ← rdbchecksum no 时写 0
```

淘汰策略是 LRU 类时，每个 key 前写的是 IDLE（248，空闲秒数）；是 LFU 类时写 FREQ；其他策略两样都不写。主从复制用到的 `repl-id`、`repl-offset` 也作为辅助字段存在这里，见[《Redis高可用与集群》](3%20Redis高可用与集群)。

文件头里的版本号随 Redis 升级而变，高版本写的 RDB，低版本加载不了：

|Redis 版本|RDB 版本号|新增的内容|
|---|---|---|
|5.0、6.0|9|—|
|7.0|10|listpack 编码的 Hash（16）、ZSet（17）等类型码，函数库（245）|
|7.2|11|listpack 编码的 Set（20）等|
|7.4、8.0|12|带字段过期时间的 Hash（22 到 25），集群模式下的槽信息（244）|

### 2.5 混合持久化

**混合持久化让 AOF 重写时把全量数据写成 RDB 格式，之后的增量仍是 AOF 命令：恢复时先快速载入 RDB 部分，再重放少量命令，兼得 RDB 的加载速度和 AOF 的低丢失。**

开关是 `aof-use-rdb-preamble`，只在开了 AOF 时起作用。4.0 引入时默认 no，5.0 起默认 yes。

```
7.0 之前：单个 appendonly.aof                 7.0 起：appendonlydir/
+--------------------------------+          appendonly.aof.3.base.rdb  ← RDB 格式的全量
| REDIS0009 …… RDB 格式的全量     |          appendonly.aof.3.incr.aof  ← 重写之后的命令
+--------------------------------+          appendonly.aof.manifest
| *3 $6 DECRBY …… 重写之后的命令  |
+--------------------------------+
```

7.0 之前是一个文件，前半段 RDB、后半段命令；7.0 起正好对应基础文件和增量文件，基础文件后缀就是 `.rdb`。代价是基础文件不再是可读的文本，也和 RDB 一样受版本号限制。redis.conf 写明 RDB 格式的基础文件总是更快、更省，关掉它只为兼容旧工具。

### 2.6 三种方式怎么选

**要不要持久化、用哪种，看能容忍丢多少、恢复要多快：能丢几分钟就用 RDB，丢不起就开 AOF `everysec` 加混合持久化，再留 RDB 做备份；纯缓存可以都不开，两类数据最好分开部署。主库关持久化，必须同时禁止它自动重启。**

|对比项|RDB|AOF（everysec）|混合持久化|
|---|---|---|---|
|**记什么**|某一时刻的全量数据，二进制|每条写命令，文本|基础文件是 RDB，增量是命令|
|**宕机丢多少**|上次快照之后的全部修改，按默认规则可能是几分钟|一般 1 秒，最坏约 2 秒|同 AOF|
|**文件大小**|小，可压缩|大，要定期重写|介于两者之间|
|**恢复速度**|快，直接载入|慢，要逐条执行|快，大部分直接载入|
|**运行时开销**|每次快照 fork 一次|每秒一次后台 fsync，重写时 fork|同 AOF|
|**可读、可移植**|二进制，低版本读不了高版本|文本，能手工修改|基础文件同 RDB|
|**适合**|备份、灾备、允许丢几分钟的数据|丢不起的数据|开 AOF 时的默认选择|

- **纯缓存**：数据都能从数据库重建，可以都不开；开 RDB 的好处是重启后不用全部回源。不需要持久化时关掉它，能省掉 fork 带来的周期性卡顿。
- **能容忍几分钟丢失**：只开 RDB。
- **丢不起**（比如只存在 Redis 里的计数器、限量名额的剩余份数）：AOF `everysec` 加混合持久化，同时保留 RDB 规则，定期把 RDB 拷到别的机器做备份。只开 AOF 也能用，但有一份独立的 RDB，备份、快速重启和防 AOF 自身的 bug 都更方便。
- **两类数据混在一个实例里**：持久化只能按丢不起的那类配，fork、AOF 刷盘和重写的开销由全部数据一起承担；淘汰也只能用 volatile 类策略或 `BLESS` 把丢不起的数据护住（见 4.6）。两类数据对持久化和淘汰的要求正好相反，能拆就拆成两个实例：纯缓存那个只开 RDB 或都不开，允许淘汰；丢不起的那个开 AOF、用 `noeviction`，fork 和重写只涉及这部分数据。
- **主从架构**：可以让从库负责持久化，减轻主库 fork 的压力。但主库关了持久化又被自动拉起，会带着空数据启动，从库随即同步，也被清空；用哨兵时同样危险。所以主库不开持久化，就必须禁止它自动重启。
- **`appendfsync always`**：只在磁盘同步写很快、而且一条都丢不起时用。它也只管本机磁盘：主从复制是异步的，主库宕机切到从库时，从库可能还没收到最后几条写，照样会丢，见[《Redis高可用与集群》](3%20Redis高可用与集群)。

## 3 过期删除

**过期时间以毫秒级绝对时间戳存在单独的过期字典里，到点并不立刻删除。Redis 用惰性删除加定期删除配合清理，既不让过期 key 长期占着内存，也不让清理占用太多 CPU。**

### 3.1 过期时间怎么设、怎么存

**每个库除了键空间，还有一份过期字典，记着带过期时间的 key 和它到期的毫秒时间戳。只有删除或整体覆盖 key 的命令会清掉过期时间，修改值的命令不会。**

```
0 号库
├── 键空间            user:1001    → Hash
│                     counter:1001 → "999"
│                     leaderboard  → ZSet
└── 过期字典          user:1001    → 1765503600000   ← 到期时刻，毫秒级 Unix 时间戳
```

|命令|作用|例子|
|---|---|---|
|**`EXPIRE` / `PEXPIRE`**|设剩余存活时间，单位秒或毫秒|`EXPIRE user:1001 3600`|
|**`EXPIREAT` / `PEXPIREAT`**|设到期的绝对时间戳|`EXPIREAT uv:page:1001:20251212 1765555200`|
|**`SET` 带 `EX`、`PX`、`EXAT`、`PXAT`**|写值的同时设过期时间，一条命令原子完成|`SET captcha:42 7731 EX 300`|
|**`SET` 带 `KEEPTTL`**（6.0 起）|覆盖值，但保留原来的过期时间|`SET captcha:42 8820 KEEPTTL`|
|**`PERSIST`**|去掉过期时间|`PERSIST user:1001`|
|**`TTL` / `PTTL`**|查剩余时间；-1 表示没有过期时间，-2 表示 key 不存在|`TTL user:1001` 返回 3599|
|**`EXPIRETIME` / `PEXPIRETIME`**（7.0 起）|查到期的绝对时间戳|`EXPIRETIME user:1001`|

7.0 起 `EXPIRE` 一族支持四个条件选项：

|选项|只在什么情况下设置|例子|
|---|---|---|
|**NX**|key 还没有过期时间|每次写都带上 `EXPIRE user:1001 3600 NX`，只有第一次生效，不会把过期时间一再往后推|
|**XX**|key 已经有过期时间|只给原本就会过期的 key 续期|
|**GT**|新的过期时间比当前的晚；没有过期时间的 key 视为永不过期，所以 GT 不会成立|只延长、不缩短|
|**LT**|新的过期时间比当前的早；没有过期时间的 key 视为永不过期，所以 LT 总会成立|只缩短、不延长|

过期时间什么时候会被清掉：

|命令|过期时间|例子|
|---|---|---|
|**`DEL`、不带 `KEEPTTL` 的 `SET`、`GETSET`、各种 `*STORE`**|清掉，因为整个 key 被删除或覆盖|`SET captcha:42 9031` 之后，原来的 TTL 没了|
|**`INCR`、`LPUSH`、`HSET` 等改值的命令**|保留|`HSET user:1001 age 31` 不影响它的 TTL|
|**`RENAME`**|跟着 key 一起转到新名字上|—|
|**`EXPIRE` 设非正数，或 `EXPIREAT` 设过去的时间**|key 立刻被删，触发的是 `del` 事件，不是 `expired`|—|

过期时间存的是绝对时间，实例停着的时候时间照样在走。也因此它依赖系统时钟：把 RDB 拿到时钟差很多的机器上加载，可能一加载 key 就全过期了；运行中把系统时间往后调，key 也会提前过期。

### 3.2 三种删除策略

**定时删除最及时、但最费 CPU，惰性删除最省 CPU、但过期 key 可能一直占着内存，定期删除取两者之间；Redis 用的是惰性加定期。**

|策略|做法|优点|缺点|Redis 用不用|
|---|---|---|---|---|
|**定时删除**|给每个 key 建一个定时器，到点就删|内存释放最及时|key 多时定时器本身就很占内存；大量 key 同时到期时 CPU 全耗在删除上|不用|
|**惰性删除**（passive expiration）|访问 key 时检查，过期了才删|只在访问时花一点 CPU|没人访问的过期 key 一直占着内存|用|
|**定期删除**（active expiration）|周期性地抽查一批带过期时间的 key|在 CPU 和内存之间折中|频率和每次的时长要调好|用|

**为什么不给每个 key 设定时器？** 几百万个 key 就要几百万个定时器，光维护它们就要不少内存；定时器到点后仍然要在主线程里删，大量 key 同时到期时，主线程会被删除占满。惰性删除保证读不到过期数据，定期删除负责回收没人访问的过期 key，两者合起来就够了。

### 3.3 惰性删除

**每次读写 key 之前，先查它有没有过期；过期了就当场删掉，按 key 不存在处理。从库上只返回“不存在”，不真的删。**

```
expireIfNeeded(db, key):            # 读写命令查找 key 时调用
    if key 没有过期时间，或者还没到期: return 未过期
    if 当前实例是从库: return 已过期   # 只让读命令当作不存在，不删，等主库的 DEL
    删除 key                         # lazyfree-lazy-expire yes 时交给后台线程释放
    向 AOF 和从库传播一条 DEL（或 UNLINK）
    发出 expired 键空间通知，expired_keys + 1
    return 已过期
```

`lazyfree-lazy-expire` 只决定内存在哪个线程里释放，key 都会立刻从键空间里消失，见 4.5。

### 3.4 定期删除

**定期删除在 serverCron 里按 CPU 预算分批扫描过期字典：每个库每轮看 20 个 key，过期的超过 10% 就再来一轮，慢周期最多占 25% 的 CPU 时间；`active-expire-effort` 可以整体调大力度。**

定期删除分慢、快两种周期：

|对比项|慢周期（slow cycle）|快周期（fast cycle）|
|---|---|---|
|**在哪里跑**|serverCron，每秒 `hz` 次（默认 10）|每轮事件循环进入等待之前（beforeSleep）|
|**什么时候跑**|每次 serverCron 都跑|上一轮慢周期跑满了时间上限，或估算的过期比例超过可接受值时才跑；两次快周期之间至少隔它时长的 2 倍|
|**每次最长**|`25% × 1 秒 ÷ hz`，默认 hz 10 时是 25 毫秒|1000 微秒|
|**作用**|主力|过期 key 堆积时在两次 serverCron 之间补一刀|

每个周期内部的做法是一样的：

```
activeExpireCycle(慢 或 快):
    for 本次要处理的库（每次最多 16 个，从上次停下的库接着来）:
        do:
            用游标接着扫描过期字典的桶，最多看 20 个 key、最多扫 400 个桶
            删除其中已经过期的
            每 16 轮检查一次耗时，超过本周期的时间上限就整体退出
        while 这一轮里过期的比例 > 10%
```

“过期比例超过 10% 就继续”的意思是：抽到的 key 里过期的多，说明这个库还堆着不少过期 key，接着删；少就换下一个库，把时间留给命令。

`active-expire-effort`（1 到 10，默认 1）整体调节力度，每加 1：

|参数|默认（effort 1）|每加 1|effort 10|
|---|---|---|---|
|**每轮看的 key 数**|20|多 5 个|65|
|**快周期的最长时间**|1000 微秒|多 250 微秒|3250 微秒|
|**慢周期的 CPU 上限**|25%|多 2%|43%|
|**可接受的过期比例**|10%|少 1%|1%|

`dynamic-hz`（5.0 起默认 yes）会在客户端多时临时调高 `hz`，每次慢周期的时间上限随之变短，但占用 CPU 的比例不变。

5.0 及以前是另一套算法：每次从过期字典里随机取 20 个 key，过期的超过 25%（即 5 个以上）就再取一次；6.0 改成上面按桶扫描的写法，并加了 `active-expire-effort`。

大量 key 在同一时刻过期时，慢周期会连续跑满时间上限，命令延迟出现毛刺；怎么排查、怎么把过期时间打散，见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)。

8.10 修了快周期的一个问题：之前“估算的过期比例超过可接受值”这个条件拿 0 到 1 的小数和百分数 10 比较，实际从不成立，快周期只在慢周期超时后才跑。

### 3.5 Hash 字段与 Set 成员的过期

**7.4 起 Hash 的单个字段可以有自己的过期时间，8.12 起 Set 的单个成员也可以。它们同样是访问时惰性检查，再由定期删除里单独的一份配额回收。**

|版本|对象|命令|例子|
|---|---|---|---|
|**7.4**|Hash 字段|`HEXPIRE`、`HPEXPIRE`、`HEXPIREAT`、`HPEXPIREAT` 设置；`HPERSIST` 去掉；`HTTL`、`HPTTL`、`HEXPIRETIME`、`HPEXPIRETIME` 查询|`HEXPIRE user:1001 3600 FIELDS 1 badge`|
|**8.0**|Hash 字段|`HSETEX` 写字段时顺带设过期，`HGETEX` 读字段时设置或去掉过期，`HGETDEL` 读完就删|`HSETEX user:1001 EX 3600 FIELDS 1 badge gold`|
|**8.12**|Set 成员|`SEXPIRE`、`SPEXPIRE`、`STTL` 等|—|

字段全部过期后，整个 key 也被删除。7.4 起 `INFO keyspace` 里的 `subexpiry` 是带字段过期的 key 数，`INFO stats` 里的 `expired_subkeys` 是累计过期的字段数。这类 Hash 在 RDB 里有专门的类型码（见 2.4）。

### 3.6 主从复制和持久化中的过期 key

**过期只由主库判定：主库删除过期 key 时，向 AOF 和从库各发一条 DEL；从库自己不删，读到逻辑上已过期的 key 返回空。生成 RDB、重写 AOF 时，还没被删掉的过期 key 会连同过期时间一起写进去，加载时再按角色处理。**

主从两边的时钟不可能完全一致，如果各自判断过期，数据就会分叉；所以只让主库判定，主库发来的 DEL 是从库删除过期 key 的唯一依据。

|环节|怎么处理过期 key|
|---|---|
|**主库删除**|惰性或定期删除时，向 AOF 追加、向从库发送一条 `DEL`；开了 `lazyfree-lazy-expire` 时是 `UNLINK`|
|**从库**|不主动删，等主库的 DEL；3.2 起，读命令遇到已过期的 key 返回空，但它仍占着内存、仍计入 key 数；被提升为主库后开始自己删|
|**脚本执行期间**|Lua 脚本运行时主库的时间相当于冻结，一个 key 在整个脚本里要么一直存在、要么一直不存在|
|**过期时间的传播**|相对时间的命令改写成 `PEXPIREAT` 这类绝对时间戳再传播，主从时钟一致时到期时刻相同；AOF 早就这样记，复制流 7.0 起也这样改写，细节见[《Redis高可用与集群》](3%20Redis高可用与集群)|
|**生成 RDB**|4.0 起，过期了但还没删的 key 照样写进去，带着过期时间；3.2 及以前跳过|
|**AOF 重写**|5.0 起同样写进去，后面跟一条 `PEXPIREAT`；4.0 及以前跳过|
|**主库加载 RDB**|跳过已经过期的 key；7.0 起作为 AOF 基础文件加载时不跳过，因为增量里的命令要在原样的数据上重放|
|**从库加载 RDB**|全部载入，等主库发 DEL|

## 4 内存淘汰

**过期删除只管带过期时间、而且已经到期的 key；内存仍然不够时要靠淘汰：用量超过 `maxmemory` 时，Redis 在执行命令前按 `maxmemory-policy` 挑 key 删掉，挑法都是抽样近似。**

### 4.1 maxmemory 与触发时机

**`maxmemory` 默认是 0，在 64 位系统上就是不限制。设了上限以后，每条命令执行前都会检查一次，超了就先淘汰；淘汰不动时，拒绝会增加内存的命令。**

- **不设上限的后果**：64 位系统默认不限，数据一直涨，直到物理内存不够，开始用 swap 或者被 OOM killer 杀掉；32 位实例没配时自动设成 3GB 加 `noeviction`。swap 怎么拖慢 Redis 见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)。
- **什么时候检查**：设了 `maxmemory` 后，每条命令执行前都调一次淘汰函数（6.2 起叫 `performEvictions`，之前叫 `freeMemoryIfNeeded`），超了就按策略删，删到回到上限以下。一条命令自己可能一下子写入很多数据，比如把一个大交集存成新 key，所以内存会暂时超出上限。
- **哪些内存不算**：和 `maxmemory` 比较时，从库的输出缓冲区和 AOF 缓冲区不计入。淘汰一个 key 会产生一条 DEL 写进这些缓冲区，如果计入，删出来的空间马上又被缓冲区占掉，就会越删越多。`INFO memory` 的 `mem_not_counted_for_evict` 是这部分的当前用量，设 `maxmemory` 时要给它留出空间。
- **删不动时**：策略是 `noeviction`，或者 volatile 类策略找不到带过期时间的 key，会增加内存的命令（`SET`、`LPUSH` 等）返回 `-OOM command not allowed when used memory > 'maxmemory'`；读命令和 `DEL` 照常执行。
- **从库**：`replica-ignore-maxmemory yes`（5.0 起，默认）让从库不自己淘汰，只执行主库发来的 DEL。所以从库的 `maxmemory` 不要比主库小。

### 4.2 十种淘汰策略

**策略由两个维度组合：从哪些 key 里挑（全部 key，或带过期时间的 key），按什么挑（LRU、LFU、LRM、随机、剩余 TTL），再加一个不淘汰的 `noeviction`，8.6 起一共 10 种。**

|策略|范围|按什么挑|例子|
|---|---|---|---|
|**noeviction**（默认）|—|不淘汰，会增加内存的命令报 OOM 错误，读和删除照常|当数据库用，数据一条都不能丢|
|**allkeys-lru**|全部 key|最久没被访问（Least Recently Used）|通用缓存，访问集中在少数热点|
|**allkeys-lfu**（4.0 起）|全部 key|访问频率最低（Least Frequently Used）|有爬虫、批量导出这类一次性扫描|
|**allkeys-lrm**（8.6 起）|全部 key|最久没被修改（Least Recently Modified），读不算|读多写少，想先淘汰很久没更新过的数据|
|**allkeys-random**|全部 key|随机|每个 key 被访问的概率差不多，比如循环读一遍|
|**volatile-lru**|带过期时间的 key|最久没被访问|一个实例里既有缓存，又有不能丢的数据|
|**volatile-lfu**（4.0 起）|带过期时间的 key|访问频率最低|同上，且有扫描式访问|
|**volatile-lrm**（8.6 起）|带过期时间的 key|最久没被修改|同上，读多写少|
|**volatile-random**|带过期时间的 key|随机|同上，访问概率差不多|
|**volatile-ttl**|带过期时间的 key|剩余存活时间最短|业务能给“更该丢”的 key 设更短的 TTL|

没有任何 key 带过期时间时，volatile 类策略和 `noeviction` 一样，只会报错。

8.12 起有 `BLESS` 命令：`BLESS SET key NO-EVICT` 让单个 key 在任何策略下都不会成为淘汰候选，`BLESS CLEAR` 取消。受保护的 key 太多时，光靠淘汰可能回不到上限以下，这时 Redis 允许写入继续成功，直到 `used_memory` 将要超过 1.25 倍 `maxmemory` 才开始报 OOM。`INFO stats` 的 `blessed_keys` 是受保护的 key 数。

### 4.3 近似 LRU

**严格的 LRU 要给所有 key 串一条链表、每次访问都挪动节点，Redis 不这样做。它在每个对象里记一个 24 位的访问时钟，淘汰时随机抽几个 key 放进 16 格的淘汰池，删掉池里最久没被访问的那个。**

**为什么不用严格的 LRU？** 链表要给每个 key 多存两个指针，几千万个 key 就是几百 MB；每次访问都要在主线程里把节点挪到表头，读命令也变成了写链表。Redis 只在对象头里记一个时间，淘汰时再比较，访问时的开销几乎为零。

|字段或参数|值|含义|
|---|---|---|
|**对象头的 `lru` 字段**|24 位|LRU 类策略下存最后一次访问的时刻，取全局 LRU 时钟的低 24 位|
|**全局 LRU 时钟**|单位 1 秒|serverCron 定期刷新，访问 key 时直接读这个值，不用每次都取系统时间；24 位按秒计约 194 天绕回一圈，计算空闲时间时处理了绕回|
|**`maxmemory-samples`**|默认 5|每次抽样的 key 数|
|**淘汰池**|16 格|按空闲时间从小到大排好的候选 key，跨多次淘汰保留|

挑一个 key 的过程：

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 444" width="900" height="444" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>近似LRU与淘汰池</title>
<defs>
<marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker>
<marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#dc2626"/></marker>
</defs>
<rect x="0.5" y="0.5" width="899" height="443" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" font-weight="bold">近似 LRU：抽样 + 16 格淘汰池</text>
<text x="30" y="56" font-size="12" fill="#6b7280">以 allkeys-lru、maxmemory-samples 5 为例；空闲时间 = 当前 LRU 时钟 − key 的 lru 字段，单位秒</text>
<rect x="20" y="72" width="860" height="74" rx="8" fill="#f9fafb" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="34" y="92" font-size="12" fill="#374151" font-weight="bold">键空间（allkeys 类）或过期字典（volatile 类）</text>
<g font-size="11" text-anchor="middle">
<rect x="44" y="104" width="76" height="30" rx="5" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/><text x="82" y="123" fill="#6b7280">k:3</text>
<rect x="128" y="104" width="76" height="30" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/><text x="166" y="122.5" font-size="10" fill="#1e3a8a">leaderboard</text>
<rect x="212" y="104" width="76" height="30" rx="5" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/><text x="250" y="123" fill="#6b7280">k:8</text>
<rect x="296" y="104" width="76" height="30" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/><text x="334" y="123" fill="#1e3a8a">k:77</text>
<rect x="380" y="104" width="76" height="30" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/><text x="418" y="123" fill="#1e3a8a">k:15</text>
<rect x="464" y="104" width="76" height="30" rx="5" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/><text x="502" y="123" fill="#6b7280">k:21</text>
<rect x="548" y="104" width="76" height="30" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/><text x="586" y="123" fill="#1e3a8a">user:1001</text>
<rect x="632" y="104" width="76" height="30" rx="5" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.2"/><text x="670" y="123" fill="#1e3a8a">k:42</text>
<rect x="716" y="104" width="76" height="30" rx="5" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/><text x="754" y="123" fill="#6b7280">k:56</text>
<rect x="800" y="104" width="76" height="30" rx="5" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/><text x="838" y="123" fill="#6b7280">k:90</text>
</g>
<line x1="450" y1="148" x2="450" y2="184" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="462" y="171" font-size="12" fill="#1e3a8a">① 随机抽 5 个（蓝色），算出各自的空闲时间</text>
<g font-size="12" text-anchor="middle">
<rect x="35" y="188" width="150" height="44" rx="6" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2"/><text x="110" y="206" fill="#4b5563">leaderboard</text><text x="110" y="224" font-size="11" fill="#6b7280">空闲 1 秒 · 未入池</text>
<rect x="205" y="188" width="150" height="44" rx="6" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2"/><text x="280" y="206" fill="#4b5563">user:1001</text><text x="280" y="224" font-size="11" fill="#6b7280">空闲 3 秒 · 未入池</text>
<rect x="375" y="188" width="150" height="44" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/><text x="450" y="206" fill="#065f46">k:77</text><text x="450" y="224" font-size="11" fill="#065f46">空闲 120 秒</text>
<rect x="545" y="188" width="150" height="44" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/><text x="620" y="206" fill="#065f46">k:42</text><text x="620" y="224" font-size="11" fill="#065f46">空闲 900 秒</text>
<rect x="715" y="188" width="150" height="44" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/><text x="790" y="206" fill="#065f46">k:15</text><text x="790" y="224" font-size="11" fill="#065f46">空闲 4000 秒</text>
</g>
<line x1="450" y1="234" x2="450" y2="270" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="462" y="257" font-size="12" fill="#1e3a8a">② 池没满就直接插入；满了只有比最左边更闲的才插入，挤掉最左边</text>
<text x="21" y="290" font-size="12" fill="#374151" font-weight="bold">淘汰池：16 格，按空闲时间从小到大排，跨多次淘汰保留（绿色和红色是本轮插入的）</text>
<g font-size="12" text-anchor="middle">
<rect x="21" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="45" y="327" fill="#1e3a8a">20</text>
<rect x="75" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="99" y="327" fill="#1e3a8a">45</text>
<rect x="129" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="153" y="327" fill="#1e3a8a">60</text>
<rect x="183" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="207" y="327" fill="#1e3a8a">90</text>
<rect x="237" y="300" width="48" height="44" rx="5" fill="#ecfdf5" stroke="#10b981" stroke-width="1.6"/><text x="261" y="327" fill="#065f46" font-weight="bold">120</text>
<rect x="291" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="315" y="327" fill="#1e3a8a">150</text>
<rect x="345" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="369" y="327" fill="#1e3a8a">300</text>
<rect x="399" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="423" y="327" fill="#1e3a8a">480</text>
<rect x="453" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="477" y="327" fill="#1e3a8a">700</text>
<rect x="507" y="300" width="48" height="44" rx="5" fill="#ecfdf5" stroke="#10b981" stroke-width="1.6"/><text x="531" y="327" fill="#065f46" font-weight="bold">900</text>
<rect x="561" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="585" y="327" fill="#1e3a8a">1100</text>
<rect x="615" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="639" y="327" fill="#1e3a8a">1500</text>
<rect x="669" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="693" y="327" fill="#1e3a8a">2000</text>
<rect x="723" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="747" y="327" fill="#1e3a8a">2600</text>
<rect x="777" y="300" width="48" height="44" rx="5" fill="#ffffff" stroke="#93c5fd" stroke-width="1.2"/><text x="801" y="327" fill="#1e3a8a">3600</text>
<rect x="831" y="300" width="48" height="44" rx="5" fill="#fef2f2" stroke="#dc2626" stroke-width="1.6"/><text x="855" y="327" fill="#b91c1c" font-weight="bold">4000</text>
</g>
<text x="21" y="364" font-size="11" fill="#6b7280">被挤出池子：上一轮留下的 5、8、12 秒；1 秒、3 秒比池里最左边的还新，没能入池</text>
<line x1="855" y1="346" x2="855" y2="382" stroke="#dc2626" stroke-width="1.5" marker-end="url(#e-red)"/>
<rect x="640" y="386" width="240" height="40" rx="6" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.2"/>
<text x="760" y="411" font-size="12" fill="#b91c1c" text-anchor="middle">③ 删除 k:15（最右端且仍存在）</text>
<text x="21" y="400" font-size="11.5" fill="#4b5563">内存还不够就回到 ①；上一轮没删的好候选留在池里继续比较。</text>
<text x="21" y="420" font-size="11.5" fill="#4b5563">LFU 的分数是 255 − 衰减后的计数，volatile-ttl 越早到期分数越高；两种 random 不用池子。</text>
</svg>


1. 按策略定范围：allkeys 类从键空间抽，volatile 类从过期字典抽。
2. 随机取 `maxmemory-samples` 个 key，算出每个的空闲时间（当前时钟减去它的 `lru`）。
3. 池子没满，或者比池里空闲时间最短的那个更“闲”，就按顺序插进池子；池子满了就挤掉最不闲的那个。
4. 从池子最右端（最闲）开始，取第一个仍然存在的 key 删掉。
5. 内存还不够，就回到第 2 步再抽一批。

淘汰池是 3.0 加的。没有池子时，每次只在当次抽到的 5 个里挑；有了池子，之前抽到的好候选会留下来跟新样本比，结果更接近严格 LRU。redis.io 的实验：先依次访问一批 key，再写入一半数量的新 key，看哪些旧 key 被淘汰；3.0 用 5 个样本比 2.8 好，用 10 个样本时已经非常接近理论上的 LRU；访问接近幂律分布时，近似 LRU 和严格 LRU 几乎没有差别。命中率要紧、CPU 有富余时，可以 `CONFIG SET maxmemory-samples 10`，再看缺失率有没有改善。

LFU 和 `volatile-ttl` 也用同一个淘汰池，只是“空闲时间”换成别的分数：LFU 用 255 减去衰减后的访问计数，`volatile-ttl` 用越早到期分数越高的值。两种 random 策略不用池子，直接随机取一个。

8.0 起键空间按 kvstore 组织（集群模式下每个槽一个字典），抽样前先挑一个字典。8.6 起的 LRM 用同一个 `lru` 字段，但只有写命令才更新它，读不更新。

### 4.4 LFU

**LFU 把同一个 24 位字段拆成两半：高 16 位记上次衰减的时间（分钟），低 8 位是对数计数器。访问越多，计数越难往上涨；长时间不访问，按分钟线性往下减，所以能分清“一直热”和“刚才热了一下”。**

```
24 位的 lru 字段（LFU 类策略下）
+----------------------------------+------------------+
|  ldt：上次衰减的时刻（16 位）      |  counter（8 位）  |
|  单位分钟，约 45 天绕回一圈         |  0 到 255，新 key 为 5 |
+----------------------------------+------------------+
```

8 位只能数到 255，所以计数器不是访问一次加一，而是按概率加，计数越大越难加：

```
LFULogIncr(counter):                     # 每次访问 key 时调用
    if counter == 255: return 255
    base = max(counter - 5, 0)           # 5 是新 key 的初始值 LFU_INIT_VAL
    p = 1 / (base × lfu-log-factor + 1)  # lfu-log-factor 默认 10
    if 随机数 < p: counter += 1
    return counter
```

不衰减的话，过去很热、现在没人访问的 key 计数一直很高，永远淘汰不掉。每次访问或被抽中比较时，先按经过的时间减计数：

```
LFUDecrAndReturn(key):
    periods = (当前分钟数 - ldt) / lfu-decay-time   # lfu-decay-time 默认 1；为 0 时不衰减
    return max(counter - periods, 0)
```

访问时的顺序是先衰减、再按概率加一，最后把 ldt 更新成当前分钟。所以默认配置下，一个 key 每闲置 1 分钟，计数减 1。

`lfu-log-factor` 决定多少次访问能把计数器顶满。下表是 redis.conf 注释里的实测（对同一个 key 跑 `redis-benchmark -n 1000000 incr foo`，再用 `OBJECT FREQ foo` 读计数）：

|lfu-log-factor|100 次|1000 次|10 万次|100 万次|1000 万次|
|---|---|---|---|---|---|
|**0**|104|255|255|255|255|
|**1**|18|49|255|255|255|
|**10**（默认）|10|18|142|255|255|
|**100**|8|11|49|143|255|

因子越小，访问少的 key 之间分得越清；因子越大，访问多的 key 之间分得越清。默认值下大约一百万次访问顶满。

新 key 的计数从 5 开始，而不是 0，给它一点时间积累访问，免得刚写进来就被淘汰。淘汰时的分数只看衰减后的计数，计数相同的 key 之间不再比较 ldt。

`OBJECT FREQ key` 能读到计数器的值（只在 LFU 类策略下可用），`OBJECT IDLETIME key` 是 LRU 类策略下的空闲秒数；找热 key 时会用到，见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)。7.2 之前的 redis.conf 注释把衰减写成“计数减半”、把 `lfu-decay-time 0` 写成“每次都衰减”，代码一直是上面的线性递减、0 表示不衰减，7.2 起注释已改正。

### 4.5 淘汰的执行过程与 lazy free

**一次淘汰循环会删到用量回到上限以下为止，但每轮有时间上限（`maxmemory-eviction-tenacity`），删不完的交给定时任务接着删。开了 `lazyfree-lazy-eviction` 后，大对象交给后台线程释放，内存不会马上降下来。**

```
performEvictions():                        # 每条命令执行前调用
    要释放的量 = 已用内存（不计从库输出缓冲区、AOF 缓冲区）- maxmemory
    if 要释放的量 <= 0: return 成功
    if 策略是 noeviction: return 失败       # 会增加内存的命令被拒绝
    while 已释放 < 要释放的量:
        按策略挑一个 key（淘汰池或随机）；一个都挑不出来就退出
        删除它，向 AOF 和从库传播 DEL，evicted_keys + 1
        每删 16 个：开了 lazy free 就重新看一次实际用量；超时就登记定时任务，退出
    return 删够了 ? 成功 : (定时任务还在删 ? 进行中 : 失败)
```

返回“进行中”时，命令照常执行，剩下的由定时任务在后续的事件循环里接着删。每轮的时间上限由 `maxmemory-eviction-tenacity`（6.2 起，默认 10）决定：

|tenacity|每轮最长|
|---|---|
|**0 到 10**|50 微秒 × tenacity，默认 10 就是 500 微秒|
|**11 到 99**|从 500 微秒起，每加 1 乘以 1.15，到 99 约 2 分钟|
|**100**|不限时，删够为止|

淘汰掉的数据直接丢弃，Redis 不会帮你写回数据库；当缓存用时，数据库里必须有一份。频繁淘汰还有额外成本：每删一个 key 就要给 AOF 和每个从库发一条 DEL，写入被放大。理想状态是平时用量在上限以下，淘汰只在高峰时偶尔发生；`evicted_keys` 一直在涨，说明内存给小了，或者策略不合适。

删除一个大对象（几百万元素的 Hash）可能要几百毫秒，期间主线程什么也干不了。lazy free 把释放内存这一步交给后台线程（有哪几类后台线程见[《Redis数据结构与线程模型》](1%20Redis数据结构与线程模型)）。配置项都按“谁触发的删除”来分，到 8.12 默认全是 no：

|配置|版本|管哪种删除|例子|
|---|---|---|---|
|**`lazyfree-lazy-eviction`**|4.0|淘汰|内存满时淘汰掉一个大 Hash|
|**`lazyfree-lazy-expire`**|4.0|过期删除|带过期时间的大 ZSet 到期|
|**`lazyfree-lazy-server-del`**|4.0|命令附带的删除：`RENAME` 覆盖已存在的目标 key、`SET` 覆盖旧值、`SUNIONSTORE` 等写入已存在的 key|`RENAME leaderboard:new leaderboard` 覆盖旧榜单|
|**`replica-lazy-flush`**|4.0，5.0 之前叫 `slave-lazy-flush`|从库全量同步前清空自己的数据|—|
|**`lazyfree-lazy-user-del`**|6.0|用户执行的 `DEL`，开了就和 `UNLINK` 一样|改不动业务代码里的 `DEL` 时|
|**`lazyfree-lazy-user-flush`**|6.2|不带 `ASYNC` 或 `SYNC` 的 `FLUSHALL`、`FLUSHDB`、`SCRIPT FLUSH`，7.0 起还有 `FUNCTION FLUSH`|—|

**`UNLINK` 一定是异步的吗？** 不一定。key 都是立刻从键空间里摘掉的，命令返回后就查不到了；但释放内存要不要交给后台线程，要看估算的释放工作量：超过 `LAZYFREE_THRESHOLD`（64），而且对象只被引用一次，才交给后台线程，否则就在主线程里直接释放。工作量按要释放的分配块数估：String 不管多大都算 1，因为它是一整块内存，释放一次就完了；List 按 quicklist 节点数算，Hash、Set、ZSet 用哈希表或跳表时按元素数算，用紧凑编码时算 1。所以 lazy free 对大集合有用，对小 key 和大 String 没区别。

lazy free 对淘汰的影响：后台线程还没释放完时，`used_memory` 降得慢，`INFO memory` 的 `lazyfree_pending_objects` 是还在排队的对象数。淘汰循环里算出来“释放了多少”只包含主线程这一侧的部分，所以开了 lazy free 时，循环每删 16 个 key 就重新看一次实际用量，够了就停。

### 4.6 缓存污染与策略怎么选

**缓存污染是只被访问一两次的数据占着内存，把真正的热点挤出去。LRU 挡不住一次性的批量扫描，LFU 能挡住大部分；所以有扫描式访问时选 LFU，平时 `allkeys-lru` 是稳妥的默认值。**

|策略|能不能挡住缓存污染|原因|
|---|---|---|
|**两种 random**|不能|不看访问情况|
|**volatile-ttl**|只有 TTL 恰好反映了数据价值时能|只看剩余时间|
|**LRU**|挡不住一次性扫描|刚被扫过的 key 看起来最“新”，反而把热点挤出去|
|**LFU**|大部分能|只被访问一次的 key 计数停在 5 附近，很快被淘汰；但短时间内被访问很多次、之后再没人访问的 key，要等计数衰减下来才会被淘汰|
|**LRM**（8.6 起）|只读的扫描能|读不更新时间戳；但写入式的批量操作照样会让 key 显得“新”|

LFU 下如果短时间被刷很多次的 key 迟迟不走，可以调大 `lfu-log-factor`，让计数更难涨上去，衰减回来也就更快。

怎么选：

|场景|策略|理由|
|---|---|---|
|**当数据库用，数据不能丢**|noeviction|宁可写失败，也不悄悄删数据；配好内存告警|
|**通用缓存，访问集中在少数热点**|allkeys-lru|没有特别理由时的默认选择；不依赖过期时间，不用为 TTL 多花内存|
|**有批量扫描、爬虫、一次性导出**|allkeys-lfu|一次性访问的 key 计数低，先被淘汰|
|**每个 key 被访问的概率差不多**|allkeys-random|LRU 也判断不出谁该留，随机最省事|
|**读多写少，看重数据新鲜度**（8.6 起）|allkeys-lrm|先淘汰很久没更新的数据，不管它被读得多勤|
|**一个实例里混放缓存和不能丢的数据**|volatile-lru 或 volatile-lfu；8.12 起也可以用 allkeys 类策略加 `BLESS`|只淘汰带过期时间的缓存；更好的做法是拆成两个实例，见 2.6|
|**业务能给 key 排出淘汰顺序**|volatile-ttl|给更该丢的 key 设更短的 TTL|

给 key 设过期时间本身也要内存（过期字典里多一项），所以不需要 TTL 也能工作的 allkeys 类策略更省内存。

选完要用数据检验：命中率 = `keyspace_hits / (keyspace_hits + keyspace_misses)`。命中率比预期低时，先看 `evicted_keys`：很高说明总在淘汰不该淘汰的 key，或者内存太小；如果它不高，再看 `expired_keys`：很高说明 TTL 设得太短，或者给不该过期的 key 设了过期时间。

## 5 内存占用与碎片

**`INFO memory` 里最要紧的是三个数：`used_memory` 是 Redis 通过分配器申请的内存，`used_memory_rss` 是操作系统实际分给进程的物理内存，两者之比是碎片率。除了数据本身，客户端缓冲区、复制缓冲区、AOF 缓冲区也吃内存。**

### 5.1 INFO memory 怎么看

**先看 `used_memory` 离 `maxmemory` 还有多远，再看 `used_memory_rss` 和它差多少：差得多是碎片，反过来 rss 更小说明有内存被换到了 swap。**

一个实例的内存大致这样构成：

```
used_memory_rss（操作系统看到的进程物理内存）
├── used_memory（分配器分出去的）
│   ├── used_memory_dataset    键值数据
│   └── used_memory_overhead   其他开销
│       ├── used_memory_startup     启动时就占用的部分
│       ├── 键空间字典、过期字典等元数据
│       ├── 客户端缓冲区             mem_clients_normal、mem_clients_slaves
│       ├── 复制积压缓冲区           mem_replication_backlog
│       └── AOF 缓冲区               mem_aof_buffer
└── 碎片、分配器暂未归还的页、代码和栈等进程开销
```

|字段|含义|怎么用|
|---|---|---|
|**`used_memory`**|Redis 通过分配器申请的总字节数|和 `maxmemory` 比较的基数（要先扣掉不计入的部分）|
|**`used_memory_rss`**|操作系统看到的进程常驻物理内存|远大于 `used_memory` 是碎片；远小于它说明部分内存被换到 swap，延迟会明显变高|
|**`used_memory_peak`**|历史峰值|分配器不一定把内存还给系统，规划内存按峰值算|
|**`used_memory_dataset`**|数据本身，等于 `used_memory` 减 `used_memory_overhead`|看数据涨了多少|
|**`mem_fragmentation_ratio`**|`used_memory_rss / used_memory`|一般认为 1 到 1.5 正常，超过 1.5 要处理，小于 1 多半在用 swap；它还包含代码、栈等进程开销，不全是碎片|
|**`mem_fragmentation_bytes`**|`used_memory_rss - used_memory`|总共只差几 MB 时，比例再高也不是问题|
|**`allocator_frag_ratio`**|分配器里活跃页和已分配内存之比|redis.io 说这才是真正的外部碎片指标，主动碎片整理降的就是它|
|**`mem_not_counted_for_evict`**|不计入淘汰判断的内存，主要是从库和 AOF 的缓冲区|设 `maxmemory` 时给它留空间|
|**`mem_clients_normal`、`mem_clients_slaves`**|普通客户端、从库连接的缓冲区|7.0 起从库和复制积压缓冲区共享内存，`mem_clients_slaves` 可能显示 0|
|**`mem_replication_backlog`**|复制积压缓冲区|见[《Redis高可用与集群》](3%20Redis高可用与集群)|
|**`lazyfree_pending_objects`**|等后台线程释放的对象数|开了 lazy free 时看内存为什么没马上降|

规划物理内存时不能只看 `maxmemory`：碎片、子进程运行期间写时复制多出来的页（见 2.2）、不计入淘汰判断的缓冲区（见 4.1），都要在它之外另留余量。

单个 key 用了多少内存，用 `MEMORY USAGE key`；`MEMORY DOCTOR` 会根据这些指标给出诊断建议。

### 5.2 内存碎片

**碎片有两个来源：分配器按固定规格分配，申请 17 字节也给 32 字节；key 被修改、删除后留下的空洞，很难正好被新数据填上。删了数据内存却不降，多半是碎片，或者分配器还没把内存还给系统。**

|成因|怎么产生|例子|
|---|---|---|
|**分配器的规格**|jemalloc 按 8、16、32、48、64、80……字节这样的规格分配，申请的大小向上取整，多出来的部分浪费了|申请 17 字节，实际占 32 字节|
|**数据大小不一、反复修改**|值变长后原来的空间放不下，要另外分配，原来的位置留下空洞|`APPEND`、`SETRANGE` 让字符串变长；`user:1001` 的个人简介字段换成更长的文本|
|**大量删除**|删掉的 key 散落在各个内存页里，页没有整页空出来，就还不回操作系统|一次删掉一批已注销用户的资料，`used_memory` 降了，rss 几乎不动|

**为什么删了数据，内存占用还是很高？** 删除只是把内存还给了分配器，不是还给操作系统。一个 4KB 的页里只要还有一个 key 活着，这一页就得留着；分配器会在后续写入时复用这些空闲块。redis.io 举的例子：写入 5GB 数据、再删掉 2GB，rss 可能仍是约 5GB，而 `used_memory` 约 3GB；之后再写入 2GB 以内的新数据，rss 基本不会再涨。所以内存要按峰值规划；`used_memory` 降下来以后算出的碎片率偏高，不一定说明有问题。

处理碎片有几种办法：

|办法|做法|代价|
|---|---|---|
|**重启**|从 RDB 或 AOF 重新加载，数据被紧凑地重新分配|服务中断；生产上先在从库重启，再主从切换|
|**主动碎片整理**（4.0 起）|`activedefrag yes`，主线程在空闲时间片里搬动数据，填补空洞|占主线程 CPU；要用 Redis 自带的 jemalloc 编译|
|**`MEMORY PURGE`**|让 jemalloc 把已经整页空闲的内存还给操作系统|只能回收整页空闲的部分，不解决碎片|

主动碎片整理的原理：扫描 key，对每块内存问 jemalloc“挪到别处是不是更紧凑”，是就新分配一块、拷过去、释放旧的，旧位置所在的页慢慢就空出来了。相关配置：

|配置|默认值|含义|
|---|---|---|
|**`activedefrag`**|no|总开关|
|**`active-defrag-ignore-bytes`**|100mb|碎片少于这么多字节不整理|
|**`active-defrag-threshold-lower`**|10|碎片率超过 10% 开始整理|
|**`active-defrag-threshold-upper`**|100|碎片率达到 100% 时用最大力度|
|**`active-defrag-cycle-min`**|1（4.0 是 25，5.0 是 5）|整理时最少占用的 CPU 百分比|
|**`active-defrag-cycle-max`**|25（4.0、5.0 是 75）|整理时最多占用的 CPU 百分比|
|**`active-defrag-max-scan-fields`**|1000|元素多于这个数的集合放到后面单独处理，免得一次扫太久|

这里的碎片率按分配器的口径算，对应 `allocator_frag_ratio`。两个 cycle 参数不是开始和停止的条件，而是力度的范围：碎片率在 lower 和 upper 之间时，CPU 占用在 min 和 max 之间按比例取。6.0 起默认值调低到 1 和 25，是为了让整理更温和，少跟命令抢 CPU。6.0 起 `jemalloc-bg-thread yes`（默认）让 jemalloc 用后台线程把空闲页还给系统。

### 5.3 客户端输入缓冲区

**每个连接都有一个输入缓冲区，暂存读进来、还没执行的命令；单个连接最大 1GB（`client-query-buffer-limit`），超过就断开这个连接。所有输入缓冲区都算在 `used_memory` 里，可能触发淘汰。**

主线程从连接读到字节后先放进输入缓冲区，解析出完整的命令再执行。下面几种情况会让它变大：客户端用 Pipeline 一次发来大量命令；单个参数很大（一个 bulk 最大 512MB，由 `proto-max-bulk-len` 限制）；主线程被慢命令卡住，读进来的命令来不及处理。

|项目|说明|
|---|---|
|**上限**|`client-query-buffer-limit`，默认 1gb；4.0 起可以配置，只在有特别大的参数或特别大的事务时才需要调大|
|**超限**|关闭这个连接，日志里记一笔|
|**怎么看**|`CLIENT LIST` 里每个连接的 `qbuf`（已用）、`qbuf-free`（剩余）；`INFO clients` 的 `client_recent_max_input_buffer`|
|**风险**|单个连接有上限，但几百个连接各攒几十 MB，加起来就会把 `used_memory` 推过 `maxmemory`，开始淘汰数据|

### 5.4 客户端输出缓冲区

**命令的回复先放进连接的输出缓冲区，再发给客户端；客户端读得慢，缓冲区就越积越多。三类客户端各有上限：普通客户端默认不限，订阅客户端 32MB 硬限、8MB 软限 60 秒，从库 256MB 硬限、64MB 软限 60 秒，超限就断开。**

每个连接有一块固定的 16KB 缓冲区，放不下的回复挂在一个链表上。`CLIENT LIST` 里的 `omem` 是输出缓冲区的总字节数，`oll` 是链表长度。

|类别|包括谁|默认（硬限 软限 秒数）|为什么这样设|例子|
|---|---|---|---|---|
|**normal**|普通客户端，包括 `MONITOR`|0 0 0，不限|一问一答，客户端发了请求才收回复，一般不会积压|对一个几十万字段的大 Hash 执行 `HGETALL`，回复一下子堆进缓冲区|
|**replica**|从库连接|256mb 64mb 60|主库持续推送复制流，从库跟不上就积压；7.0 起和复制积压缓冲区共享内存，小于 `repl-backlog-size` 的非零值按 `repl-backlog-size` 算|全量同步期间主库仍在大量写入|
|**pubsub**|订阅了频道或模式的客户端|32mb 8mb 60|消息是推送的，订阅者消费得慢就积压|发布者猛发，订阅者处理不过来|

格式是 `client-output-buffer-limit <类别> <硬限> <软限> <秒数>`：

- **硬限（hard limit）**：缓冲区一达到就立刻断开。
- **软限（soft limit）**：达到软限、并且连续这么多秒一直在软限以上，才断开；中间降下去就重新计时。
- 任何一项设成 0 表示不限。
- **replica 类的特殊规则**：硬限和软限都不要小于 `repl-backlog-size`，否则从库刚做完增量同步、就可能因为缓冲区超限被断开；7.0 起小于它的非零值一律按 `repl-backlog-size` 算。因为从库连接和复制积压缓冲区共用同一份内存，这样设不会多占内存。

`MONITOR` 属于 normal 类，会把实例上执行的每条命令都推给它，QPS 高时它的输出缓冲区涨得飞快，而 normal 类默认不限；生产上不要长时间开着 `MONITOR`。从库的输出缓冲区溢出会导致全量同步失败、反复重来，见[《Redis高可用与集群》](3%20Redis高可用与集群)。

普通客户端和订阅客户端的缓冲区算在 `used_memory` 里，会触发淘汰；从库的输出缓冲区不计入淘汰判断（见 4.1）。7.0 起可以给所有普通和订阅客户端的内存总量设上限：`maxmemory-clients`（默认 0，不启用；可以写绝对值，也可以写 `maxmemory` 的百分比），超了就从占内存最多的连接开始断开，这叫**客户端驱逐（client eviction）**。`CLIENT NO-EVICT on` 让某个连接不被驱逐，`INFO stats` 的 `evicted_clients` 是累计断开的数量。

### 5.5 省内存的写法

**同样的数据换一种存法，内存可能差好几倍：小对象放进 Hash、集合控制在紧凑编码的阈值以内、key 和值尽量短。编码和阈值的细节见[《Redis数据结构与线程模型》](1%20Redis数据结构与线程模型)，这里只列结论。**

|写法|为什么省|例子|
|---|---|---|
|**大量小对象分桶存进 Hash**|每个顶层 key 都要一个字典项和对象头；放进小 Hash 后，Hash 用紧凑编码，这些开销就省了。redis.io 的实测（64 位 Redis 2.2，`object:0` 到 `object:100000`）：直接 `SET` 用 11MB，拆进 Hash 用 1.7MB|`object:1234` 拆成 key `object:12`、字段 `34`，每个 Hash 约 100 个字段|
|**集合别超过紧凑编码的阈值**|超过元素个数或单个元素大小的阈值，就转成普通编码，内存成倍增长|一个大 Hash 按 ID 取模拆成多个|
|**一个对象的多个字段用一个 Hash**|比每个字段一个 key 少很多份 key 的开销|`user:1001` 存 name、age、city，而不是 `user:1001:name`、`user:1001:age` 各一个 key|
|**key 和值尽量短**|每个字节都实打实占内存，还占网络带宽；值可以先序列化、压缩再存|`user:1001` 而不是 `myapp:user:profile:detail:1001`|
|**一组布尔标记用 Bitmap**|每个标记只占 1 位。redis.io 的数字：1 亿个用户的订阅状态约 12MB|`SETBIT sign:20261212 <用户 ID> 1`|
|**基数统计用 HyperLogLog**|固定上限约 12KB，就能估出一个集合有多少不同的元素，有约 0.81% 的标准误差|`PFADD uv:page:1001 user42`|
|**少用 `APPEND`、`SETRANGE`**|让字符串反复变长，会预留额外空间，也容易产生碎片|—|

0 到 9999 的整数值有共享对象，可以省掉对象本身；但设了 `maxmemory` 且策略是 LRU 或 LFU 类时不共享，因为每个 key 要有自己的访问时间。

## 参考资料

1. [Redis 官方文档](https://redis.io/docs/latest/)：《Redis persistence》、《Key eviction》、《EXPIRE》、《EXPIRETIME》、《HEXPIRE》、《HSETEX》、《Memory optimization》、《HyperLogLog》、《INFO》、《Redis replication》、《Diagnosing latency issues》
2. Redis，[redis/redis](https://github.com/redis/redis)：3.2 `src/rdb.c`、`src/aof.c`；4.0 `redis.conf`、`src/rdb.c`、`src/aof.c`；5.0 `redis.conf`、`src/aof.c`、`src/expire.c`、`src/rdb.c`；6.0 `redis.conf`；6.2 `src/lazyfree.c`；7.0 `00-RELEASENOTES`、`redis.conf`、`src/aof.c`、`src/server.c`、`src/server.h`、`src/rdb.c`、`src/db.c`、`src/evict.c`、`src/expire.c`、`src/redis-check-aof.c`；7.2 `src/rdb.h`、`src/db.c`；7.4 `00-RELEASENOTES`、`src/rdb.h`；8.0 `src/rdb.h`、`src/server.h`；8.4、8.6、8.10、8.12 `00-RELEASENOTES`；8.12 `redis.conf`、`src/expire.c`、`src/evict.c`
3. JavaGuide，[《Redis 专题》](https://javaguide.cn/database/redis/)：《Redis常见面试题总结(上)》、《Redis持久化机制详解》、《Redis内存碎片详解》
4. 蒋德钧，[《Redis 核心技术与实战》](https://time.geekbang.org/column/intro/100056701)：《04 | AOF日志：宕机了，Redis如何避免数据丢失？》、《05 | 内存快照：宕机后，Redis如何实现快速恢复？》、《10 | 第1～9讲课后思考题答案及常见问题答疑》、《11 | “万金油”的String，为什么不好用了？》、《16 | 异步机制：如何避免单线程模型的阻塞？》、《20 | 删除数据后，为什么内存占用率还是很高？》、《21 | 缓冲区：一个可能引发“惨案”的地方》、《24 | 替换策略：缓存满了怎么办？》、《27 | 缓存被污染了，该怎么办？》、《34 | 第23~33讲课后思考题答案及常见问题答疑》
5. 蒋德钧，[《Redis 源码剖析与实战》](https://time.geekbang.org/column/intro/100084301)：《15 | 为什么LRU算法原理和代码实现不一样？》、《16 | LFU算法和其他算法相比有优势吗？》、《17 | Lazy Free会影响缓存替换吗？》、《18 | 如何生成和解读RDB文件？》、《19 | AOF重写（上）：触发时机与重写的影响》、《20 | AOF重写（下）：重写时的新写操作记录在哪里？》、《加餐4 | RDB和AOF文件损坏了咋办？》、《答疑3 | 第13~18讲课后思考题答案及常见问题答疑》、《答疑4 | 第19~24讲课后思考题答案及常见问题答疑》
6. 小林coding，[《图解 Redis》](https://xiaolincoding.com/redis/)：《AOF 持久化是怎么实现的？》、《RDB 快照是怎么实现的？》、《Redis 大 Key 对持久化有什么影响？》、《Redis 过期删除策略和内存淘汰策略有什么区别？》
7. 付磊、张益军，《Redis开发与运维》
