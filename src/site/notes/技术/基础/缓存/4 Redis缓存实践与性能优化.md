---
{"dg-publish":true,"permalink":"/技术/基础/缓存/4 Redis缓存实践与性能优化/","tags":["Redis"],"dgShowToc":true,"dg-note-properties":{"tags":["Redis"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 448" width="900" height="448" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>Redis缓存实践与性能优化全文结构</title>
<rect x="0.5" y="0.5" width="899" height="447" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="250" y="16" width="400" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="41" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">Redis 缓存实践与性能优化</text>
<line x1="450" y1="56" x2="450" y2="70" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="70" width="860" height="196" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="34" y="91" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">当缓存用：一致性、异常流量、并发三件事</text>
<rect x="36" y="102" width="266" height="150" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="169" y="126" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">1 缓存模式与一致性</text>
<text x="169" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">三种读写模式，Cache Aside 为主</text>
<text x="169" y="176" font-size="11.5" fill="#4b5563" text-anchor="middle">先更新库再删缓存，过期兜底</text>
<text x="169" y="200" font-size="11.5" fill="#4b5563" text-anchor="middle">重试删除 · 延迟双删 · 订阅 binlog</text>
<text x="169" y="224" font-size="11.5" fill="#4b5563" text-anchor="middle">多级缓存 · 客户端缓存 Tracking</text>
<rect x="316" y="102" width="268" height="150" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450" y="126" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 缓存异常</text>
<text x="450" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">雪崩 · 击穿 · 穿透</text>
<text x="450" y="176" font-size="11.5" fill="#4b5563" text-anchor="middle">随机过期 · 互斥重建 · 逻辑过期</text>
<text x="450" y="200" font-size="11.5" fill="#4b5563" text-anchor="middle">空值缓存 · 布隆过滤器</text>
<text x="450" y="224" font-size="11.5" fill="#4b5563" text-anchor="middle">无底洞 · 预热 · 熔断限流降级</text>
<rect x="598" y="102" width="266" height="150" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="731" y="126" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">3 并发控制</text>
<text x="731" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">原子命令 · Lua · Functions</text>
<text x="731" y="176" font-size="11.5" fill="#4b5563" text-anchor="middle">事务与 WATCH：不插队、不回滚</text>
<text x="731" y="200" font-size="11.5" fill="#4b5563" text-anchor="middle">SET NX PX + 比对后删除</text>
<text x="731" y="224" font-size="11.5" fill="#4b5563" text-anchor="middle">Redlock 争议 · fencing token</text>
<rect x="20" y="282" width="860" height="150" rx="8" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="34" y="303" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">用得稳：变慢怎么查、事前怎么防</text>
<rect x="36" y="314" width="404" height="106" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="238" y="338" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">4 延迟排查</text>
<text x="238" y="362" font-size="11.5" fill="#4b5563" text-anchor="middle">基线延迟 → 命令 → 持久化 → 操作系统 → 网络</text>
<text x="238" y="384" font-size="11.5" fill="#4b5563" text-anchor="middle">slowlog · latency monitor · 大 key · 热 key</text>
<text x="238" y="406" font-size="11.5" fill="#4b5563" text-anchor="middle">AOF 刷盘 · fork · swap · 透明大页 · Pipeline</text>
<rect x="460" y="314" width="404" height="106" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="662" y="338" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">5 使用规范与安全</text>
<text x="662" y="362" font-size="11.5" fill="#4b5563" text-anchor="middle">key 命名 · value 大小 · 过期时间</text>
<text x="662" y="384" font-size="11.5" fill="#4b5563" text-anchor="middle">危险命令用 ACL 管住 · protected-mode</text>
<text x="662" y="406" font-size="11.5" fill="#4b5563" text-anchor="middle">误执行 FLUSHALL 的恢复 · 运维工具</text>
</svg>


|章节|说明|
|---|---|
|**1 缓存模式与一致性**|Redis 当缓存最常用 Cache Aside：读时未命中就回源并回填，写时先更新数据库、再删缓存；这样仍有短暂不一致的窗口，靠过期时间兜底，要求更高时加重试删除或订阅 binlog；本地缓存和 Redis 组成多级缓存时，可以用 6.0 的 Tracking 让服务端推送失效消息。|
|**2 缓存异常**|雪崩是大量 key 同时失效或缓存整体不可用，击穿是一个热点 key 过期的瞬间，穿透是查缓存和数据库都没有的数据；分别靠打散过期时间和高可用、互斥重建或逻辑过期、空值缓存和布隆过滤器应对，熔断、限流和降级兜底。|
|**3 并发控制**|单条命令天然原子，多步读改写用 Lua 或 7.0 的 Functions；事务只保证执行期间不被插入其他命令，出错不回滚；分布式锁用 `SET NX PX` 加唯一值、比对后删除，Redlock 是否安全有争议，按锁的用途选方案。|
|**4 延迟排查**|先测基线延迟，确认是不是 Redis 自己变慢；再按清单从命令层（慢命令、大 key、热 key、集中过期）查到持久化（AOF 刷盘、fork）、操作系统（swap、透明大页、绑核）和网络（RTT、Pipeline、连接池）。|
|**5 使用规范与安全**|key 短而带业务前缀，value 控制大小并设过期时间；危险命令用 ACL 管住而不是改名；实例只监听内网、开着保护模式；误执行 FLUSHALL 时，只要 AOF 还没重写就能救回。|

## 1 缓存模式与一致性

**把 Redis 放在数据库前面当缓存，最常用的是 Cache Aside：读时未命中回源并回填，写时先更新数据库、再删缓存；缓存和数据库之间没有事务，只能把不一致的窗口压短，再用过期时间兜底。**

全篇的例子用一组通用 key：用户资料存在 Hash `user:1001` 里（name、age、city 这类字段），计数器是 String `counter:1001`，排行榜是 ZSet `leaderboard`（成员是用户 ID），页面的独立访客数用 HyperLogLog `uv:page:1001` 统计；别的机制用一句话能说清的小场景说明。

### 1.1 缓存的收益与代价

**缓存用内存换速度，并替数据库挡住大部分读请求；代价是数据可能不一致、多一层代码和运维，所以只缓存读多写少、能容忍短暂旧值的数据。**

|方面|内容|例子|
|---|---|---|
|**收益：加速读写**|内存访问在微秒级，数据库一次查询常要毫秒级，还可能要多表关联|资料页本来要查用户、账号、偏好设置三张表，缓存后一次 `HGETALL user:1001`|
|**收益：降低后端负载**|命中缓存的请求不再到数据库，数据库只承担未命中和写请求|命中率 95% 时，数据库只看到二十分之一的读请求|
|**代价：数据不一致**|缓存和数据库是两个系统，更新总有先后，中间有一段时间两边不同|用户改了所在城市，几秒内别人看到的资料页上仍是旧城市|
|**代价：复杂度**|业务代码要同时处理缓存和数据库的读写、失败和重试；还多一套要做高可用和监控的系统|每个写接口都要记得删缓存；Redis 故障时请求全部压到数据库（见第 2 章）|

**缓存粒度**指一个缓存项包含多少数据：缓存整个对象通用性好，但占内存、传输大；只缓存用到的字段省空间，需求一变就要改缓存结构。资料页只用到 20 个字段时，`user:1001` 里就只放这 20 个，而不是用户表的全部 100 列。

缓存数据怎么跟着数据库变，有三种方式，实际都是组合使用：

|方式|做法|一致性|维护成本|例子|
|---|---|---|---|---|
|**算法剔除**|内存用满时按淘汰策略删掉一部分 key，淘汰策略见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)|最差，什么时候被删不可控|最低，配好 `maxmemory` 和策略即可|很久没人看的用户资料被淘汰，下次访问重新加载|
|**超时剔除**|给 key 设过期时间，到期后下次读再从数据库加载；也可以在值里带过期标记，读时发现过期就刷新，或由定时任务清理|一段时间内不一致，窗口最长等于过期时间|低|`user:1001` 设 30 分钟过期|
|**主动更新**|数据库一变，就删除或更新对应的缓存|最好，窗口很短|高，写路径要改代码，还要处理失败|用户改完资料立刻删 `user:1001`|

主动更新为主、超时剔除兜底是最常见的组合：主动删除万一失败，过期时间到了缓存也会自己纠正。

### 1.2 三种读写模式

**Cache Aside 由应用同时管理缓存和数据库，是 Redis 最常用的模式；Read/Write Through 把读写都交给缓存层代理，Write Behind 只写缓存、再异步批量写回数据库，写性能最好但可能丢数据。**

|模式|读|写|一致性和风险|例子|
|---|---|---|---|---|
|**Cache Aside**（旁路缓存，即“只读缓存”）|应用先读缓存，未命中再读数据库，并把结果写回缓存|应用先更新数据库，再删除缓存|有短暂不一致的窗口（见 1.3）；最通用|用户资料、文章详情|
|**Read/Write Through**（读写缓存的“同步直写”）|应用只和缓存层打交道，未命中时由缓存层去数据库加载|应用写缓存层，缓存层同步写数据库后才返回|一致性好；要有一个能读写数据库的缓存组件，Redis 自己不会读写数据库，所以直接用 Redis 时很少见|带加载器的本地缓存库|
|**Write Behind**（读写缓存的“异步写回”）|同上|只写缓存就返回，由后台异步、批量写回数据库|写性能最高；缓存宕机或数据被淘汰时，还没写回的修改会丢，Redis 淘汰 key 时不会把它写回数据库|浏览量、点赞数这类允许少量误差的计数|

Cache Aside 的读写流程：

```mermaid
flowchart LR
    R[读请求] --> C{缓存命中?}
    C -- 是 --> V[返回缓存值]
    C -- 否 --> D[查数据库] --> W[写回缓存并设过期时间] --> V2[返回]
    U[写请求] --> DB[更新数据库] --> T[事务提交] --> DEL[删除缓存]
```

### 1.3 先更新数据库，再删缓存

**写数据时先更新数据库、再删缓存是 Cache Aside 的常规写法：删而不是改，是为了不让并发写把旧值留在缓存里；这个顺序仍有一个“读请求把旧值回填进缓存”的窗口，概率小但不为零，要靠过期时间兜底。**

**为什么删缓存，而不是直接更新缓存？** 一是两个写请求并发时，更新数据库和更新缓存的顺序可能相反：A 把城市改成广州、B 改成上海，数据库里 B 后到是上海，缓存里 A 后到是广州，缓存一直错到过期；删除删几次结果都一样。二是缓存值常要从多张表拼出来，写多读少时每次写都重算是白费，删掉等下次读再加载（懒加载）更省。

更新数据库和处理缓存有四种先后顺序，并发时各有问题：

|顺序|并发时的问题|出问题的概率|例子（城市从北京改成上海）|
|---|---|---|---|
|**先更新数据库，再更新缓存**|两个写请求交错时，缓存留下先到的那个旧值|有写并发时容易出现|如上，缓存停在广州|
|**先更新缓存，再更新数据库**|同上；数据库更新失败时，缓存里还会留下一个数据库里没有的值|同上|缓存是上海，数据库更新失败仍是北京|
|**先删缓存，再更新数据库**|删完、数据库更新完成之前，读请求未命中，把数据库里的旧值回填进缓存|高：窗口是整个数据库更新的耗时|读请求在改城市的事务提交前读到北京并回填|
|**先更新数据库，再删缓存**|读请求在缓存失效时读到旧值，写请求恰好在它回填之前更新完数据库并删了缓存，它再把旧值写回去|低：要求更新数据库加删缓存比一次缓存写入还快|见下图右半边|

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 472" width="900" height="472" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>先删缓存与先更新数据库两种顺序下的旧值回填</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="471" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="450" y="32" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">两种删除顺序下，旧值怎样被回填进缓存</text>
<text x="450" y="52" font-size="12" fill="#6b7280" text-anchor="middle">例：用户 1001 的城市从北京改成上海；①～⑤ 按时间先后发生</text>
<rect x="20" y="66" width="420" height="390" rx="8" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="230" y="90" font-size="13" fill="#b91c1c" text-anchor="middle" font-weight="bold">先删缓存，再更新数据库</text>
<text x="145" y="114" font-size="11.5" fill="#6b7280" text-anchor="middle">写请求 A：城市 北京 → 上海</text>
<text x="335" y="114" font-size="11.5" fill="#6b7280" text-anchor="middle">读请求 B：查用户资料</text>
<line x1="145" y1="122" x2="145" y2="350" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4 4"/>
<line x1="335" y1="122" x2="335" y2="350" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4 4"/>
<line x1="38" y1="126" x2="38" y2="344" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="38" y="362" font-size="11" fill="#6b7280" text-anchor="middle">时间</text>
<rect x="60" y="126" width="170" height="34" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="145" y="148" font-size="12" fill="#1e3a8a" text-anchor="middle">① 删除缓存</text>
<rect x="250" y="172" width="170" height="34" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="335" y="194" font-size="12" fill="#92400e" text-anchor="middle">② 读缓存，未命中</text>
<rect x="250" y="218" width="170" height="34" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="335" y="240" font-size="12" fill="#92400e" text-anchor="middle">③ 读数据库，得到北京</text>
<rect x="250" y="264" width="170" height="34" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="335" y="286" font-size="12" fill="#b91c1c" text-anchor="middle">④ 把北京写回缓存</text>
<rect x="60" y="310" width="170" height="34" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="145" y="332" font-size="12" fill="#1e3a8a" text-anchor="middle">⑤ 更新数据库为上海</text>
<rect x="36" y="374" width="388" height="44" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="230" y="392" font-size="12.5" fill="#b91c1c" text-anchor="middle" font-weight="bold">结果：缓存里是北京（旧值），数据库里是上海</text>
<text x="230" y="410" font-size="11.5" fill="#b91c1c" text-anchor="middle">旧值一直留到过期或下一次删除</text>
<text x="230" y="440" font-size="11.5" fill="#4b5563" text-anchor="middle">窗口是整个数据库更新的耗时，容易发生</text>
<rect x="460" y="66" width="420" height="390" rx="8" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="670" y="90" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">先更新数据库，再删缓存</text>
<text x="585" y="114" font-size="11.5" fill="#6b7280" text-anchor="middle">写请求 A：城市 北京 → 上海</text>
<text x="775" y="114" font-size="11.5" fill="#6b7280" text-anchor="middle">读请求 B：查用户资料</text>
<line x1="585" y1="122" x2="585" y2="350" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4 4"/>
<line x1="775" y1="122" x2="775" y2="350" stroke="#d1d5db" stroke-width="1.2" stroke-dasharray="4 4"/>
<line x1="478" y1="126" x2="478" y2="344" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<text x="478" y="362" font-size="11" fill="#6b7280" text-anchor="middle">时间</text>
<rect x="690" y="126" width="170" height="34" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="775" y="148" font-size="12" fill="#92400e" text-anchor="middle">① 读缓存未命中（刚过期）</text>
<rect x="690" y="172" width="170" height="34" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="775" y="194" font-size="12" fill="#92400e" text-anchor="middle">② 读数据库，得到北京</text>
<rect x="500" y="218" width="170" height="34" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="585" y="240" font-size="12" fill="#1e3a8a" text-anchor="middle">③ 更新数据库为上海</text>
<rect x="500" y="264" width="170" height="34" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="585" y="286" font-size="12" fill="#1e3a8a" text-anchor="middle">④ 删除缓存</text>
<rect x="690" y="310" width="170" height="34" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="775" y="332" font-size="12" fill="#b91c1c" text-anchor="middle">⑤ 把北京写回缓存</text>
<rect x="476" y="374" width="388" height="44" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="670" y="392" font-size="12.5" fill="#b91c1c" text-anchor="middle" font-weight="bold">结果：缓存里是北京（旧值），数据库里是上海</text>
<text x="670" y="410" font-size="11.5" fill="#b91c1c" text-anchor="middle">旧值一直留到过期或下一次删除</text>
<text x="670" y="440" font-size="11.5" fill="#4b5563" text-anchor="middle">要③④落在②⑤之间，即写库加删缓存比一次写缓存还快，少见</text>
</svg>


先更新数据库再删缓存时，旧值回填要同时满足三个条件：读请求到来时缓存里恰好没有这个 key；读请求读完数据库、写回缓存之前，写请求完成了数据库更新和删缓存；读请求最后才写回。写数据库通常比写缓存慢得多，所以这种交错很少见，但不能因此断言不会发生，比如读请求的线程恰好被调度出去，或者遇到一次 GC 停顿。所以缓存一定要设过期时间，最坏情况下旧值也只会活到过期为止。

还有两个细节决定这个窗口有多大：

- **删缓存要放在事务提交之后**。在事务里删了缓存、事务还没提交时，读请求从数据库读到的仍是旧值，回填进去后要等到下一次写才会被删。
- **读到可能过期的值时不要续期**。读命中时顺手延长过期时间，会让一个已经回填进去的旧值一直活下去。

### 1.4 删除失败与更高的一致性要求

**删缓存这一步可能失败，旧值回填也可能发生；一致性要求更高时加补救：删除失败就重试，用延迟双删缩小窗口，或订阅 binlog 由独立的消费者删缓存；必须强一致的数据不要放缓存。**

|方案|做法|解决什么|代价|例子|
|---|---|---|---|---|
|**重试删除**|删除失败时把 key 放进消息队列，由消费者重试直到成功；或者在更新数据库的同一个事务里写一条“待删缓存”记录，由后台任务读出来删（**Transactional Outbox**），保证不漏删|删除失败|多一个消息队列或一张表；解决不了旧值回填|删 `user:1001` 超时，进重试队列|
|**延迟双删**|先删缓存、再更新数据库，等一段时间后再删一次；等待时间要大于一次“读数据库 + 写缓存”的耗时|删除之后被回填的旧值|等待时长靠估计，只能降低概率，不能保证；第二次删除之前仍可能读到旧值|改完资料等 500 毫秒再删一次|
|**订阅 binlog 删除**|用 Canal 这类工具伪装成 MySQL 从库读 binlog，解析出被修改的行，发到消息队列，消费者删对应的缓存，删除成功后才确认消息|删除失败、业务代码漏删；删缓存的逻辑和业务代码解耦|多一条数据同步链路；从提交到删除有一小段延迟|用户表任何一行变了，都删对应的 `user:<id>`|
|**更新期间让读请求等待**|写的时候加读写锁，更新数据库和缓存期间读请求等待|旧值回填|吞吐下降，等于放弃了一部分缓存的好处|很少用，强一致的数据一般直接读数据库|

重试删除只解决“删没删成功”，解决不了 1.3 的旧值回填：回填发生在删除成功之后。要把回填也压住，靠的是延迟双删或 binlog 链路这种“晚一点再删一次”，再加过期时间兜底。

一定要更新缓存而不是删除时（比如很在乎命中率），要用分布式锁让“更新数据库 + 更新缓存”串行，或者给缓存设很短的过期时间。

### 1.5 多级缓存

**在应用进程里再放一层本地缓存，命中时连网络往返都省了，适合变化少、访问极热的数据；难点是每个应用实例各有一份，要靠失效通知和更短的过期时间保持一致。**

```
读：本地缓存（L1） ──未命中──▶ Redis（L2） ──未命中──▶ 数据库
        ▲                        │                       │
        └──────── 回填 ──────────┴──────── 回填 ─────────┘
写：更新数据库 → 删 Redis → 通知所有应用实例删本地缓存
```

本地缓存（L1）容量受进程内存限制，访问不走网络；Redis（L2）只有一份，按 1.3、1.4 的方法和数据库保持一致；麻烦在于 N 个应用实例就有 N 份 L1 副本，要逐个失效。失效通知有几种做法：

|做法|原理|可靠性|例子|
|---|---|---|---|
|**Pub/Sub 广播**|写请求删完 Redis 后 `PUBLISH` 一条失效消息，各实例订阅后删本地缓存|最多送达一次，断线期间的消息直接丢失（Pub/Sub 见[《Redis数据结构与线程模型》](1%20Redis数据结构与线程模型)）|`PUBLISH invalidate user:1001`|
|**Stream 或消息队列**|失效消息写进能持久化的队列，各实例用独立的消费组消费|实例重启后能补消费|用户资料变更事件发到消息队列|
|**Tracking 推送**|Redis 记住每个实例读过哪些 key，key 变化时主动推送（见 1.6）|连接断开时要清空本地缓存|实例读过 `user:1001`，它被修改时收到失效消息|
|**短过期时间**|本地缓存只存几十秒|不依赖通知，窗口等于过期时间|作为以上几种的兜底|

多级缓存只值得用在两类数据上：变化很少的（配置、字典表），或者访问量大到 Redis 单个分片都扛不住的热点。其余数据只用 Redis 一层，省掉多份副本的一致性麻烦。

### 1.6 客户端缓存 Tracking

**6.0 起 Redis 能替客户端记住它读过哪些 key，key 被修改、过期或淘汰时主动推送失效消息，这就是服务端协助的客户端缓存（Client-side Caching）；默认模式按 key 精确通知但占服务端内存，广播模式按前缀通知、不占内存但消息更多。**

客户端用 `CLIENT TRACKING ON` 开启后，服务端在一张全局的**失效表（Invalidation Table）**里记下这个连接用只读命令读过的 key。之后这个 key 被任何客户端修改，或者过期、被淘汰，服务端就给读过它的客户端发一条失效消息，同时把它从表里删掉，客户端再读一次才重新被跟踪。

```
客户端 1：CLIENT TRACKING ON
客户端 1：HGETALL user:1001        # 服务端记下：客户端 1 可能缓存了 user:1001
客户端 2：HSET user:1001 age 31
服务端 → 客户端 1：invalidate ["user:1001"]
```

|模式|开启方式|服务端记什么|失效消息发给谁|代价|例子|
|---|---|---|---|---|---|
|**默认模式**|`CLIENT TRACKING ON`|失效表：每个被读过的 key 对应一组客户端 ID|读过这个 key 的客户端|服务端内存随被跟踪的 key 数和读它的客户端数增长；会收到其实没缓存的 key 的消息|缓存读过的任意用户资料|
|**广播模式（BCAST）**|`CLIENT TRACKING ON BCAST PREFIX user:`|前缀表：每个前缀对应一组客户端，不记具体 key|注册了匹配前缀的所有客户端|不占失效表的内存，但消息更多；服务端 CPU 随注册的前缀数增长；前缀之间不能互相覆盖|只关心 `user:` 开头的 key|
|**OPTIN**|`CLIENT TRACKING ON OPTIN`|默认不跟踪；读命令前发 `CLIENT CACHING YES`，才跟踪紧接着的那一条|同默认模式|多发一条命令，但服务端记得少|只缓存挑出来的热点 key|
|**OPTOUT**|`CLIENT TRACKING ON OPTOUT`|默认都跟踪；读命令前发 `CLIENT CACHING NO`，紧接着的那一条不跟踪|同默认模式|同默认模式|除了一直在变的计数器，其余都缓存|
|**NOLOOP**|和上面任一模式一起加 `NOLOOP`|同所在模式|不发给修改这个 key 的连接自己|默认模式下自己写过的 key 也不再被跟踪，要重新读|实例自己改了资料并已更新本地|

失效消息怎么送到客户端，取决于协议版本：

- **RESP3**：客户端发 `HELLO 3` 切换协议后，失效消息以推送（push）类型在同一条连接里送达。6.0 的连接默认仍是 RESP2。
- **RESP2**：一条连接不能混着收数据回复和推送消息，要开两条连接。失效连接先用 `CLIENT ID` 拿到自己的 ID，再 `SUBSCRIBE __redis__:invalidate`；数据连接用 `CLIENT TRACKING ON REDIRECT <ID>` 把失效消息转给它。这里只是借用 Pub/Sub 的消息格式，消息只发给指定的那条连接；多条数据连接可以转到同一条失效连接，适合连接池。

几个容易忽略的行为：

- **失效表有上限**：`tracking-table-max-keys` 默认 1000000，设 0 表示不限；表满时服务端挑一些 key 假装被修改，发出失效消息来腾出空间。
- **不分数据库编号**：改了 3 号库的 `foo`，在 2 号库缓存了 `foo` 的客户端也会收到失效消息，这是为了省内存。
- **`FLUSHALL`、`FLUSHDB` 发的是 null**：表示全部失效，客户端要清空本地缓存。
- **没有按 key 取消跟踪的命令**：停止跟踪只能整体 `CLIENT TRACKING OFF`；OPTOUT 模式下要让某条读命令不被跟踪，用 `CLIENT CACHING NO`。

客户端库自己还要处理三件事：

|问题|原因|做法|
|---|---|---|
|**竞态**|双连接时，失效连接可能先收到“`user:1001` 被改了”，数据连接后收到旧值，于是旧值被一直缓存|发读命令前先在本地放一个“加载中”的占位；收到失效消息就删掉占位；回复到达时占位已经不在，就不写入|
|**断线**|失效连接断开期间的消息全部丢失|连接断开就清空本地缓存；定期 `PING` 失效连接，超时没回应就断开并清空|
|**本地内存和存活时间**|服务端不管客户端存了多少|本地缓存设内存上限和淘汰策略；每个条目都设最长存活时间，防止 bug 或网络问题留下旧值|

适合放进客户端缓存的是读得多、变化慢的 key；持续 `INCR` 的计数器这类一直在变的 key 放进去，只会换来源源不断的失效消息。

## 2 缓存异常

**雪崩、击穿、穿透都是请求越过缓存直接压到数据库：雪崩是大量 key 同时失效或缓存整体不可用，击穿是一个热点 key 过期的瞬间，穿透是查缓存和数据库都没有的数据；三者对策不同，熔断、限流和降级是共同的最后一道防线。**

### 2.1 三种异常对比

**三种异常的区别在于缓存为什么没挡住：雪崩是一大片缓存同时没了，击穿是一个热点缓存没了，穿透是缓存里本来就不可能有。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 420" width="900" height="420" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>缓存雪崩、击穿、穿透的请求路径</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#ef4444"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="419" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="450" y="32" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">三种缓存异常：缓存为什么没挡住请求</text>
<text x="450" y="52" font-size="12" fill="#6b7280" text-anchor="middle">灰色箭头是正常到达缓存的请求，红色箭头是越过缓存打到数据库的请求</text>
<rect x="20" y="66" width="280" height="324" rx="8" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="160" y="88" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">缓存雪崩</text>
<text x="160" y="105" font-size="11" fill="#6b7280" text-anchor="middle">Cache Avalanche</text>
<rect x="50" y="118" width="220" height="48" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="160" y="138" font-size="12" fill="#374151" text-anchor="middle" font-weight="bold">请求</text>
<text x="160" y="156" font-size="11.5" fill="#4b5563" text-anchor="middle">大量不同的 key</text>
<rect x="50" y="200" width="220" height="48" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="160" y="220" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">Redis</text>
<text x="160" y="238" font-size="11.5" fill="#1e3a8a" text-anchor="middle">一大片 key 同时过期，或整个宕机</text>
<rect x="50" y="306" width="220" height="48" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="160" y="326" font-size="12" fill="#b91c1c" text-anchor="middle" font-weight="bold">数据库</text>
<text x="160" y="344" font-size="11.5" fill="#b91c1c" text-anchor="middle">大面积回源，同时查很多行</text>
<line x1="100" y1="166" x2="100" y2="198" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="160" y1="166" x2="160" y2="198" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="220" y1="166" x2="220" y2="198" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="80" y1="248" x2="80" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<line x1="120" y1="248" x2="120" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<line x1="160" y1="248" x2="160" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<line x1="200" y1="248" x2="200" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<line x1="240" y1="248" x2="240" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<text x="160" y="372" font-size="11" fill="#6b7280" text-anchor="middle">影响面大：很多 key 一起回源</text>
<rect x="310" y="66" width="280" height="324" rx="8" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="88" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">缓存击穿</text>
<text x="450" y="105" font-size="11" fill="#6b7280" text-anchor="middle">Cache Breakdown</text>
<rect x="340" y="118" width="220" height="48" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="450" y="138" font-size="12" fill="#374151" text-anchor="middle" font-weight="bold">请求</text>
<text x="450" y="156" font-size="11.5" fill="#4b5563" text-anchor="middle">同一个热点 key，并发极高</text>
<rect x="340" y="200" width="220" height="48" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450" y="220" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">Redis</text>
<text x="450" y="238" font-size="11.5" fill="#1e3a8a" text-anchor="middle">这个 key 恰好在此刻过期</text>
<rect x="340" y="306" width="220" height="48" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="450" y="326" font-size="12" fill="#b91c1c" text-anchor="middle" font-weight="bold">数据库</text>
<text x="450" y="344" font-size="11.5" fill="#b91c1c" text-anchor="middle">同一行被并发查询很多次</text>
<line x1="390" y1="166" x2="390" y2="198" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="450" y1="166" x2="450" y2="198" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="510" y1="166" x2="510" y2="198" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="370" y1="248" x2="430" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<line x1="410" y1="248" x2="440" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<line x1="450" y1="248" x2="450" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<line x1="490" y1="248" x2="460" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<line x1="530" y1="248" x2="470" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<text x="450" y="372" font-size="11" fill="#6b7280" text-anchor="middle">影响面小：一个 key，但并发集中</text>
<rect x="600" y="66" width="280" height="324" rx="8" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="740" y="88" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">缓存穿透</text>
<text x="740" y="105" font-size="11" fill="#6b7280" text-anchor="middle">Cache Penetration</text>
<rect x="630" y="118" width="220" height="48" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="740" y="138" font-size="12" fill="#374151" text-anchor="middle" font-weight="bold">请求</text>
<text x="740" y="156" font-size="11.5" fill="#4b5563" text-anchor="middle">不存在的 key，常是随机构造</text>
<rect x="630" y="200" width="220" height="48" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="740" y="220" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">Redis</text>
<text x="740" y="238" font-size="11.5" fill="#1e3a8a" text-anchor="middle">没有，以后也不会有</text>
<rect x="630" y="306" width="220" height="48" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="740" y="326" font-size="12" fill="#b91c1c" text-anchor="middle" font-weight="bold">数据库</text>
<text x="740" y="344" font-size="11.5" fill="#b91c1c" text-anchor="middle">查不到，也就无从回填</text>
<line x1="680" y1="166" x2="680" y2="198" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="740" y1="166" x2="740" y2="198" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="800" y1="166" x2="800" y2="198" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<line x1="680" y1="248" x2="680" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<line x1="740" y1="248" x2="740" y2="304" stroke="#ef4444" stroke-width="1.6" marker-end="url(#e-red)"/>
<line x1="800" y1="306" x2="800" y2="252" stroke="#9ca3af" stroke-width="1.4" stroke-dasharray="4 3" marker-end="url(#e-gray)"/>
<text x="808" y="283" font-size="11" fill="#6b7280" text-anchor="start">无值可回填</text>
<text x="740" y="372" font-size="11" fill="#6b7280" text-anchor="middle">每次都未命中，请求次次回源</text>
</svg>


|异常|触发条件|影响范围|主要对策|例子|
|---|---|---|---|---|
|**缓存雪崩（Cache Avalanche）**|大量 key 在同一时刻过期，或缓存服务宕机|大面积，数据库同时收到大量不同 key 的查询|过期时间加随机值；缓存高可用、多级缓存；熔断、限流、降级|批量预热的 10 万个用户资料设了同一个过期时间，同时到期|
|**缓存击穿（Cache Breakdown）**|一个热点 key 过期，大量并发请求同时回源|单个 key，但并发极高|不设过期、互斥锁重建、逻辑过期|一个词条上了热搜，它的详情页缓存恰好在这时过期|
|**缓存穿透（Cache Penetration）**|查询的数据在缓存和数据库里都不存在|取决于请求量，常见于恶意构造的随机 key|参数校验、空值缓存、布隆过滤器|有人用 `user:-1`、`user:99999999` 刷接口|

发现这些问题靠监控三个数：请求总数、缓存命中数、回源（数据库）查询数。命中率突然下跌是雪崩或击穿的信号；命中率正常、某类请求的回源量却居高不下，多半是穿透。

### 2.2 缓存雪崩

**雪崩有两种起因：大量 key 在同一时刻过期，或缓存服务整体宕机；前者把过期时间打散，后者靠缓存高可用和多级缓存，数据库前面再加熔断、限流和降级。**

|起因|对策|做法|代价|例子|
|---|---|---|---|---|
|**集中过期**|过期时间加随机值|在基础过期时间上加一个随机偏移，让到期时刻分散开|过期时间不再整齐，不影响正确性|30 分钟基础上再加 1～3 分钟随机值|
|**集中过期**|加锁排队回源|同一个 key 只放一个请求回源，其余等待或重试|吞吐下降，大量请求在等|和击穿的互斥锁是同一套代码（见 2.3）|
|**集中过期**|缓存标记|另存一个过期时间更短的标记 key，标记过期时触发后台刷新，期间继续返回旧数据|多存一份 key，旧数据会多活一会儿|`user:1001` 存 60 分钟，标记 `user:1001:sign` 存 30 分钟|
|**缓存宕机**|缓存高可用|主从加哨兵或 Cluster，一个节点挂了自动切换，见[《Redis高可用与集群》](3%20Redis高可用与集群)|机器成倍增加|Cluster 每个分片一主一从|
|**缓存宕机**|多级缓存|Redis 不可用时，本地缓存还能挡一部分热点请求|本地缓存的一致性问题（见 1.5）|热点 key 放本地缓存|
|**缓存宕机**|熔断、限流、降级|见 2.6|有损：一部分请求失败或拿到降级结果|数据库前限流，只放行它扛得住的量|

集中过期最常见的来源是批量写入时用了同一个过期时间；它在 Redis 这一侧造成的卡顿见 4.5。

### 2.3 缓存击穿

**击穿发生在一个热点 key 过期的瞬间，大量并发请求同时回源；四种对策各有取舍：不设过期最简单但要另想办法更新，互斥锁只放一个请求回源但其他请求要等，逻辑过期不阻塞但会短暂返回旧值，进程内合并回源不依赖 Redis，但回源次数等于应用实例数。**

热点 key 提前预热、过期时间设得长一些，能减少击穿的机会；但只要设了过期时间，到期那一刻就可能出事，还要配下面四种之一：

|方案|做法|一致性|请求延迟|实现复杂度|例子|
|---|---|---|---|---|---|
|**不设过期时间**|热点 key 不设过期，数据变更时由写路径或定时任务主动更新|取决于主动更新是否及时|最好，一直命中|低，但要另想办法更新数据，内存只增不减|上热搜期间的词条详情|
|**互斥锁重建**|未命中时先抢一把锁，抢到的请求回源并重建缓存，其他请求等一下再读缓存|好，重建后就是新值|没抢到锁的请求要等，重建慢时会超时|中|普通用户的资料|
|**逻辑过期**|key 本身不设过期时间，值里存一个逻辑过期时刻；读到已过期的值时，抢到锁的请求交给后台线程重建，所有请求先返回旧值|重建完成前返回旧值|最好，不阻塞|高，要维护后台线程和过期字段|首页推荐位|
|**进程内合并回源（single flight）**|在应用进程里按 key 合并：同一个 key 同时未命中时，只有第一个请求回源，其余请求等它的结果|好，等到的就是回源结果|等的请求和回源的请求一起返回|低，不依赖 Redis；回源次数等于应用实例数，实例很多或回源很重时再配互斥锁|回源只是一次主键查询的配置、字典数据|

互斥锁重建的伪代码，锁本身的写法见 3.3：

```
value = HGETALL user:1001
if value 不为空: return value
if SET lock:user:1001 <唯一值> NX EX 10 成功:
    value = HGETALL user:1001                     # 拿到锁后再查一次，别人可能刚重建完
    if value 为空: value = 查数据库; 写回缓存并设过期时间
    比对唯一值后删除 lock:user:1001
    return value
sleep 50 毫秒后从头重试（或直接返回降级结果）
```

拿到锁后再查一次缓存很重要：抢到锁的那一刻，缓存可能刚被上一个持锁者重建完，不查就会多回源一次。锁的过期时间要大于一次回源加重建的耗时，否则锁过期后又会放进一个请求回源。

### 2.4 缓存穿透

**穿透查的是缓存和数据库都没有的数据，缓存永远不会命中；先在入口校验参数，再用空值缓存挡住反复出现的不存在 key，用布隆过滤器挡住大量随机构造的 key。**

|对策|做法|适合|代价|例子|
|---|---|---|---|---|
|**参数校验**|在接口层拦掉格式明显不对的请求|ID 有固定格式、范围|只能拦住明显非法的|用户 ID 小于等于 0 直接返回|
|**空值缓存**|数据库确认不存在时，缓存一个特殊的空值，设较短的过期时间|不存在的 key 会被反复查询|每个不存在的 key 占一份内存，随机 key 多时内存会涨；数据后来被创建时，过期前一直返回“不存在”|`user:99999999` 缓存空值 60 秒|
|**布隆过滤器**|把所有存在的 ID 放进布隆过滤器，查询前先问它，它说不存在就直接返回|key 空间大，攻击者能随机构造 key|有误判；不支持删除；新数据要同步加入|全部用户 ID 放进一个布隆过滤器|

空值缓存有两个细节：写进缓存的要是能识别的特殊值（空字符串或约定的标记），不能是 null，否则分不清“缓存了空值”和“没有缓存”，照样回源；只有数据库**确认不存在**才缓存空值，数据库超时或报错时也缓存，会把存在的用户一直显示成不存在。空值的过期时间一般一分钟到几分钟，最长不超过五分钟，新增数据时顺手删掉对应的空值。

**布隆过滤器（Bloom Filter）**是一个位数组加 k 个哈希函数：加入元素时把 k 个哈希位置都置为 1；查询时 k 个位置全是 1 才说“可能存在”，只要有一个是 0 就“一定不存在”。

```
位数组：  0 1 0 1 0 0 0 1 0 0      （位置 0～9）
加入 user:1001：三个哈希函数算出位置 1、3、7，都置为 1
查询 user:2002：算出位置 1、4、7，位置 4 是 0 → 一定不存在，直接返回
查询 user:3003：算出位置 1、3、7，全是 1 → 可能存在（也可能是别的元素置的 1），继续查缓存
```

所以布隆过滤器不会漏判（存在的一定说存在），但会误判（不存在的可能说存在），误判的那部分请求照常查缓存和数据库，不影响正确性。误判率由位数组大小和哈希函数个数决定：按标准公式估算，每个元素分到约 9.6 个比特、用 7 个哈希函数时，误判率约 1%，1 亿个用户 ID 约需 114MB。普通布隆过滤器不能删除元素，因为一个比特可能被多个元素共用；用户注销后它仍说“可能存在”，只是多一次回源，需要时定期重建，或者改用支持删除的**布谷鸟过滤器（Cuckoo Filter）**。

8.0 起布隆过滤器和布谷鸟过滤器都内置在 Redis 里：`BF.RESERVE bf:user 0.01 100000000` 按 1% 误判率、1 亿容量建一个过滤器，用 `BF.ADD`、`BF.EXISTS` 加入和查询，`CF.DEL` 从布谷鸟过滤器里删除元素；8.0 之前要加载 RedisBloom 模块，或者自己用 Bitmap 实现。

### 2.5 无底洞

**加节点不一定更快：一次批量操作涉及的 key 分散到越多节点，就要拆成越多次网络往返，节点多到一定程度，吞吐不升反降，这就是无底洞问题。**

Facebook 在 2010 年就遇到过：当时已有 3000 个 Memcache 节点，继续加节点，性能反而下降。分布式缓存用哈希把 key 打散到各节点，`MGET` 一批 key 在单机上是一次往返，在集群里要访问多个节点；Redis Cluster 里一条 `MGET` 涉及多个槽会直接报 `CROSSSLOT` 错误，只能由客户端拆开。

|方案|做法|网络往返|缺点|例子（取 100 个用户资料，分布在 10 个节点上）|
|---|---|---|---|---|
|**串行命令**|逐个 key 发 `GET`|n 次|最慢|100 次往返|
|**串行 IO**|客户端先算出每个 key 属于哪个节点，按节点分组，每组发一次批量命令|节点数次，依次进行|节点越多越慢|10 次往返|
|**并行 IO**|按节点分组后，多线程或异步同时发给各节点|节点数次，同时进行，耗时约等于一次|客户端实现复杂|10 次往返并发|
|**hash tag**|让一批 key 落在同一个槽，一条批量命令搞定|1 次|容易造成数据倾斜，见[《Redis高可用与集群》](3%20Redis高可用与集群)|把要一起取的 key 用同一个 `{}` 标签|

### 2.6 预热与降级

**新上线或重启后的缓存是空的，提前把热点数据加载进去，能避免第一波请求全部压到数据库；缓存或数据库扛不住时，先保核心功能，对非核心功能返回默认值或旧数据，这就是有损的降级。**

**缓存预热**：上线、活动开始或缓存重启后，在流量进来之前把热点数据加载进缓存。热点名单来自访问统计或排行榜，用上线脚本、定时任务或订阅变更消息写入。预热时同样要给过期时间加随机值，否则这一批 key 会同时过期，变成雪崩。

缓存层或数据库扛不住时有三种保护手段，都会让一部分请求拿不到完整结果：

|手段|作用在哪|做法|代价|例子|
|---|---|---|---|---|
|**熔断（Circuit Breaker）**|调用方和故障依赖之间|依赖的错误率或超时率超过阈值，就在一段时间内不再调用它，直接返回错误或降级结果，之后放少量请求探测是否恢复|熔断期间这部分功能不可用|Redis 集群故障时，暂停调用依赖它的非核心查询|
|**限流（Rate Limiting）**|系统入口|只放行后端扛得住的请求量，其余排队或直接拒绝|被拒绝的请求失败|入口每秒 1 万个请求，只放 1000 个进来|
|**降级（Degradation）**|业务功能|非核心功能返回默认值、旧数据或直接关闭，把资源留给核心功能|体验变差，数据可能不准|推荐列表、浏览量暂时不显示，登录和支付照常|

降级要事先划清哪些功能能降：推荐、评论数、浏览量可以降，登录、发布内容、支付这类核心链路不能降；可以按超时率、错误率自动触发，也可以人工开关，都要提前配置、演练。这三种手段都只能让系统扛过去，治不了根：穿透要从源头拦，雪崩要靠打散过期时间和缓存高可用。

## 3 并发控制

**多个客户端并发地读、改、写同一份数据时，要么把读改写压成一条原子命令或一段 Lua，要么用事务的 WATCH 做乐观锁，要么跨进程加分布式锁；前两种能解决就不要加锁。**

### 3.1 单命令原子性与 Lua

**Redis 在主线程里逐条执行命令，所以单条命令天然是原子的；多步的读改写要么换成 `INCR`、`DECRBY` 这类原子命令，要么写成 Lua 脚本，脚本执行期间不会插入别的命令，但出错不回滚，也不能执行太久。**

即使 6.0 起网络读写可以交给 IO 线程，命令仍在主线程里逐条执行（线程模型见[《Redis数据结构与线程模型》](1%20Redis数据结构与线程模型)）。问题出在“读、改、写”分成了多条命令：两个客户端同时 `GET counter:1001` 读到 10，各自减 1 后 `SET` 回去，结果是 9 而不是 8。

|做法|原子性|出错时|适合|例子|
|---|---|---|---|---|
|**原子命令**|单条命令，天然原子|命令失败，什么也没改|读改写能用一条命令表达|`DECRBY counter:1001 1`、`HINCRBY user:1001 age 1`|
|**Lua 脚本（EVAL）**|整个脚本执行期间不插入其他命令|已经执行的写命令不会撤销|带条件判断的多步操作|先检查剩余够不够再扣减，计数器不能减到 0 以下（见下）|
|**Functions（7.0 起）**|同 Lua 脚本|同 Lua 脚本|要长期复用、跟着数据持久化和复制的脚本|把“检查后扣减”注册成一个函数|
|**事务（MULTI/EXEC）**|执行期间不插入其他命令，不回滚|见 3.2|不需要用中间结果做判断的一组写|同时改用户资料和排行榜|

Lua 脚本用 `EVAL 脚本 key个数 key... 参数...` 执行。脚本里用 `redis.call` 调命令时，命令出错脚本就中止并返回错误；用 `redis.pcall` 则把错误作为返回值交给脚本处理。脚本用到的 key 都要通过 `KEYS` 传进来，不能在脚本里拼，否则在 Cluster 里路由不到正确的节点。一个按分钟限流的脚本：

```lua
local current = redis.call("INCR", KEYS[1])
if current == 1 then redis.call("EXPIRE", KEYS[1], 60) end
if current > tonumber(ARGV[1]) then return 0 end   -- 超过阈值，拒绝
return 1
```

计数和判断阈值必须放在同一个脚本里；如果在脚本外先 `GET` 再判断，两个请求可能同时通过判断，限流就漏了。

“判断加扣减”是同一个道理：计数器不能减到 0 以下（比如限量名额的剩余份数）时，检查剩余够不够和扣减要在一个脚本里完成。`counter:1001` 是 String，事先写入初始份数，用 `EVAL 脚本 1 counter:1001 1` 每次扣 1：

```lua
local n = tonumber(redis.call("GET", KEYS[1]))
if n == nil then return -1 end                  -- key 不存在，拒绝
if n < tonumber(ARGV[1]) then return 0 end      -- 剩余不够，拒绝
redis.call("DECRBY", KEYS[1], ARGV[1])
return 1                                        -- 扣减成功
```

|“判断加扣减”的写法|优点|缺点|
|---|---|---|
|**Lua 脚本检查并扣减**|检查和扣减是原子的，计数器不会减到 0 以下|要管理脚本；Cluster 里脚本涉及的 key 要在同一个槽|
|**直接 `DECRBY`，返回值小于 0 再 `INCRBY` 加回去**|单条命令完成扣减，最简单|计数器会短暂变成负数，读它的地方要处理，还要写回补逻辑|
|**用分布式锁包住“查、扣”两步**|逻辑直观|所有请求排队抢一把锁，吞吐最差|

每次 `EVAL` 都要传一遍脚本源码，可以先用 `SCRIPT LOAD` 把脚本加载到服务端、拿到 SHA1 摘要，之后用 `EVALSHA 摘要 ...` 调用。脚本缓存是易失的：重启、切换到从节点、`SCRIPT FLUSH` 之后都会丢，`EVALSHA` 返回 `NOSCRIPT` 错误时客户端要重新加载。

脚本执行期间整个实例都在等它，所以脚本必须短：

- **超时**：脚本运行超过 `busy-reply-threshold`（默认 5000 毫秒）时，Redis 并不会杀掉它，只是开始给其他客户端回复 `BUSY` 错误，并接受 `SCRIPT KILL` 和 `SHUTDOWN NOSAVE`。这个配置 7.0 之前叫 `lua-time-limit`，旧名仍可用。
- **杀不掉的脚本**：脚本还没执行过写命令时，`SCRIPT KILL` 能终止它；已经写过数据就会返回 `UNKILLABLE`，因为中途终止会留下一半修改，只能 `SHUTDOWN NOSAVE` 停掉实例，代价是丢掉上次持久化之后的数据。

7.0 起有三个补充：

- **Functions**：用 `FUNCTION LOAD` 把一个 Lua 库注册到服务端，用 `FCALL 函数名 key个数 ...` 调用，只读函数可以用 `FCALL_RO` 在从节点上执行。和脚本缓存不同，函数是数据库的一部分，会写进 RDB、AOF 并复制到从节点，重启和切换后还在。
- **`EVAL_RO`、`EVALSHA_RO`**：声明脚本只读，可以在只读的从节点上执行，脚本里出现写命令会报错。
- **脚本标志（script flags）**：脚本第一行写 `#!lua flags=...`（shebang），就成了带标志的脚本；只写 `#!lua`、不列标志，也按带标志的默认规则执行：内存超过 `maxmemory` 时整个脚本在执行前被拒绝，只读从节点上不能执行，Cluster 里不能访问别的槽的 key。常用的标志有三个：`no-writes` 声明只读，写满时和只读从节点上也能执行；`allow-oom` 让脚本写满时照常执行，适合只会释放内存、或者必须执行完的脚本；`allow-cross-slot-keys` 允许访问多个槽的 key，不推荐用。

不带 `#!` 的旧式脚本，内存超过 `maxmemory` 时照样开始执行，遇到第一条会占用更多内存的写命令就中止（用 `redis.pcall` 调的除外）。如果第一条写命令不占用更多内存（比如 `DEL`），为了保证原子性，后面的写命令都会放行，内存可能因此超过上限。所以“判断加扣减”这类脚本最好带上 `#!lua`：写满时整个被拒绝，不会执行到一半。

### 3.2 事务：MULTI、EXEC、WATCH

**事务把一组命令排队，`EXEC` 时一次执行完，执行期间不会插入其他客户端的命令；它不回滚：入队时就报错的，整个事务被放弃；执行时才出错的命令只是自己失败，其余照常执行。**

`MULTI` 之后的命令只入队、回复 `QUEUED`；`EXEC` 依次执行并返回每条命令的结果；`DISCARD` 清空队列、放弃事务。在 Cluster 里，一个事务涉及的 key 必须属于同一个槽。

事务里的错误分两种，结果完全不同：

|错误类型|什么时候发现|结果|例子|
|---|---|---|---|
|**入队错误**|命令入队时：命令不存在、参数个数不对，或内存超过 `maxmemory`|2.6.5 起 `EXEC` 返回 `EXECABORT`，整个事务一条都不执行|`MULTI` 之后发了少参数的 `HSET user:1001`|
|**执行错误**|`EXEC` 执行到这条命令时：语法没问题，但操作和数据类型不匹配|这条命令返回错误，前后的命令照常执行，已执行的不会撤销|对 String 类型的 `counter:1001` 执行 `LPOP`，返回 `WRONGTYPE`|

**为什么 Redis 不支持回滚？** 官方的解释是支持回滚会明显损害 Redis 的简单性和性能。执行错误基本都是用错类型这类编程错误，应该在开发阶段发现，而不是靠运行时回滚兜底。

**WATCH** 给事务加上乐观锁（检查后设置，check-and-set）：`WATCH` 的 key 在 `EXEC` 之前被修改过，包括被其他客户端写入、过期、被淘汰，`EXEC` 就放弃整个事务、返回空，客户端重试即可。

```
WATCH counter:1001
GET counter:1001               → "10"
MULTI
SET counter:1001 9
EXEC                           → 期间有人改过 counter:1001 就返回 (nil)，否则执行
```

`EXEC` 或 `DISCARD` 之后所有 key 自动取消监视；事务里的命令不会触发本事务的 WATCH，因为它们在 `EXEC` 之前只是入队。6.0.9 之前，被 WATCH 的 key 过期不会让事务失败；6.0.9 和 6.0.15 两次修复之后，过期也算修改。

逐条对照 ACID：

|特性|能不能保证|说明|
|---|---|---|
|**原子性**|部分保证|入队错误时全部不执行；执行错误时其余命令照常执行，没有回滚，做不到“要么全做、要么全不做”|
|**一致性**|能保证|出错的命令不会写入错误数据；RDB 快照不会拍到半个事务，因为快照在两条命令之间生成；AOF 里只写进半个事务时，重启加载会丢弃末尾不完整的事务：`aof-load-truncated` 为默认的 yes 时 4.0 起自动截掉，设为 no 时 Redis 拒绝启动，要先用 `redis-check-aof --fix` 修复|
|**隔离性**|能保证|`EXEC` 执行期间不会插入其他命令；但 `MULTI` 之前读到的值可能被别人改掉，要靠 WATCH|
|**持久性**|取决于持久化配置|AOF 配 `appendfsync always` 时，已经回复给客户端的写不会因宕机丢失；`everysec` 最多丢一两秒的写，只用 RDB 时丢上次快照之后的写，见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)|

### 3.3 分布式锁的基本实现

**单实例上的分布式锁，用 `SET key 唯一值 NX PX 毫秒` 一条命令同时完成加锁和设过期，释放时用 Lua 比对唯一值再删除，8.4 起可以直接用 `DELEX key IFEQ 唯一值`；还要处理业务没做完锁就过期、主从切换丢锁两个问题。**

多个进程要互斥地操作同一份资源时才需要分布式锁，比如同一个定时任务部署在多台机器上，只让一个实例执行，下面用 `lock:job:1001` 当这把锁的 key；数据库的条件更新（`... WHERE n > 0`）、Redis 的原子命令和 Lua 脚本能解决的，就不用加锁。

一把可用的锁要满足三点：**互斥**，同一时刻只有一个客户端持有；**不死锁**，持有者崩溃后锁能自动释放；**谁加的锁谁释放**，不能删掉别人的锁。按这三点看几种常见写法：

|写法|问题|例子|
|---|---|---|
|`SETNX key 1` 再 `EXPIRE key 10`|两条命令之间进程崩溃，锁永远不过期|加锁后进程被 kill，`lock:job:1001` 一直存在，这个任务再也没有实例能执行|
|`SET key 1 NX PX 10000`，用完 `DEL key`|业务执行超过 10 秒，锁已过期被别人拿到，这时 `DEL` 删的是别人的锁|A 的锁过期，B 加锁，A 做完把 B 的锁删了|
|`SET key 唯一值 NX PX 10000`，释放时先 `GET` 比对再 `DEL`|比对和删除是两条命令，中间锁可能过期并被别人拿到|A 比对通过后卡住，锁过期、B 加锁，A 再 `DEL` 删掉 B 的锁|
|`SET key 唯一值 NX PX 10000`，释放时用 Lua 比对并删除|正确|见下|

唯一值要保证所有客户端、所有请求都不重复，比如从 `/dev/urandom` 取 20 字节，或者用 UUID 加线程 ID。释放锁的脚本：

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

锁的过期时间不好定：设短了业务没做完锁就过期，设长了持有者崩溃后要等很久。常见做法是**续约**：加锁成功后起一个后台线程（俗称看门狗，watchdog），定期检查锁是否还归自己，是就延长过期时间；进程崩溃后续约自然停止，锁到期释放。Redisson 不指定租期加锁时就会开启看门狗，默认租期 30 秒，每 10 秒续约一次。续约失败（比如连不上 Redis）时，稳妥的做法是中止手上的操作，因为锁可能已经不归自己了。

单实例锁的另一个问题来自主从复制。复制是异步的：客户端 A 在主节点上加锁成功，这条写还没复制到从节点，主节点就宕机了；从节点被提升为新主节点，上面没有这把锁，客户端 B 又加锁成功，两个客户端同时持有锁（故障切换的过程见[《Redis高可用与集群》](3%20Redis高可用与集群)）。Redlock 就是为解决这个问题提出的。

8.4 起释放锁不用再写 Lua：`DELEX key IFEQ 唯一值` 在值相等时才删除，一条命令完成比对和删除。

### 3.4 Redlock 与它的争议

**Redlock 在 N 个互相独立的主节点上加锁，过半成功且总耗时小于锁的有效期才算拿到锁，用来避开单点故障和主从切换丢锁；它是否安全有争议，焦点在于能不能依赖“时钟误差和进程停顿有上限”这类假设，以及能不能提供 fencing token。**

Redlock 用 N 个（一般是 5 个）互相独立的 Redis 主节点，它们之间没有复制关系。加锁步骤：

1. 记下当前时间 T1（毫秒）。
2. 依次或并行地在 N 个节点上用同一个 key 和唯一值执行 `SET key 唯一值 NX PX 有效期`；每个节点的请求超时要远小于有效期（有效期 10 秒时取 5～50 毫秒），某个节点宕机时不会卡住。
3. 记下时间 T2。在过半数节点（至少 N/2+1 个）上加锁成功，并且 T2 − T1 小于有效期，才算拿到锁。
4. 锁的实际有效时间 = 有效期 − (T2 − T1) − 时钟漂移的余量。
5. 没拿到锁时，向所有节点（包括看似失败的）发释放命令；随机等待一段时间后重试，避免多个客户端同时抢、谁都拿不到过半。

还有一个持久化的问题：某个节点崩溃重启后丢了锁，就可能出现两个客户端各自拿到过半。办法是这些节点开 AOF 并配 `appendfsync always`，或者节点重启后先等一个最大锁有效期再加入（延迟重启）。

2016 年 2 月，Martin Kleppmann 发文质疑 Redlock 的安全性，antirez（Redis 的作者）随即发文回应。双方的论点：

|争议点|Kleppmann 的论点|antirez 的回应|
|---|---|---|
|**锁用来做什么**|锁有两种用途：为了效率（避免重复工作，偶尔两个客户端同时拿到锁只是多做一次），和为了正确性（同时拿到会损坏数据）。效率型锁用单实例 Redis 就够，Redlock 太重；正确性锁 Redlock 又不够安全|回应集中在正确性上，认为 Redlock 可以用来做互斥|
|**客户端停顿**|任何会自动过期的锁都有这个问题：客户端拿到锁后遇到 GC 停顿、缺页或网络延迟，超过有效期后锁被别人拿到，它醒来后仍以为自己持有锁，去写存储。GitHub 就遇到过 90 秒的网络包延迟|自动释放是锁保证可用性所必需的；拿到锁之后的停顿是所有自动释放的锁共有的问题，不是 Redlock 特有的；加锁过程中发生的停顿，靠步骤 1、3 前后两次取时间就能发现|
|**fencing token**|解决办法是锁服务每次发锁时附带一个单调递增的令牌，存储拒绝比已见过的更小的令牌；Redlock 没有生成递增令牌的机制，随机唯一值不是单调的|如果存储能检查令牌并拒绝旧请求，它本身已经能做线性化的检查后设置，分布式锁就没那么必要了；Redlock 的随机唯一值配合存储端的检查后设置，也能起到同样的作用；而且很多被保护的资源根本没法检查令牌|
|**时间假设**|Redlock 的安全性依赖网络延迟、进程停顿、时钟误差都有上限，这是同步系统模型的假设，现实中不成立；某个节点的时钟向前跳（NTP 校时、管理员手动改时间），它上面的锁会提前过期，两个客户端可能都拿到过半；Redis 用的是墙上时钟而不是单调时钟|算法只要求各节点计时的相对误差有上限，不要求时钟同步；时钟跳变可以靠运维避免：不手动改时间，让 NTP 逐步微调而不是跳变；同意改用单调时钟|
|**结论**|效率型锁用单实例 Redis，正确性锁用 ZooKeeper 这类共识系统并配 fencing token；Redlock 两头都不合适|Redlock 可以用来做互斥|

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 536" width="900" height="536" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>Redlock 加锁与 fencing token</title>
<defs><marker id="e-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker><marker id="e-green" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#047857"/></marker><marker id="e-red" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#ef4444"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="535" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="450" y="32" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">Redlock 加锁与 fencing token</text>
<text x="450" y="52" font-size="12" fill="#6b7280" text-anchor="middle">上：在 5 个独立主节点上加锁；下：客户端停顿超过锁的有效期时，存储端靠递增令牌拒绝旧写</text>
<rect x="20" y="66" width="860" height="200" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="34" y="87" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">Redlock：过半节点加锁成功，且总耗时小于有效期</text>
<rect x="40" y="110" width="170" height="64" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="125" y="136" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">客户端</text>
<text x="125" y="157" font-size="11" fill="#4b5563" text-anchor="middle">记下 T1，逐个 SET NX PX</text>
<path d="M210 142 H250 V190 H816" fill="none" stroke="#2563eb" stroke-width="1.5"/>
<rect x="300" y="100" width="104" height="56" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="352" y="122" font-size="12" fill="#047857" text-anchor="middle" font-weight="bold">节点 1</text>
<text x="352" y="143" font-size="11.5" fill="#047857" text-anchor="middle">加锁成功</text>
<line x1="352" y1="190" x2="352" y2="159" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="416" y="100" width="104" height="56" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="468" y="122" font-size="12" fill="#047857" text-anchor="middle" font-weight="bold">节点 2</text>
<text x="468" y="143" font-size="11.5" fill="#047857" text-anchor="middle">加锁成功</text>
<line x1="468" y1="190" x2="468" y2="159" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="532" y="100" width="104" height="56" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="584" y="122" font-size="12" fill="#047857" text-anchor="middle" font-weight="bold">节点 3</text>
<text x="584" y="143" font-size="11.5" fill="#047857" text-anchor="middle">加锁成功</text>
<line x1="584" y1="190" x2="584" y2="159" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="648" y="100" width="104" height="56" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="700" y="122" font-size="12" fill="#b91c1c" text-anchor="middle" font-weight="bold">节点 4</text>
<text x="700" y="143" font-size="11.5" fill="#b91c1c" text-anchor="middle">请求超时</text>
<line x1="700" y1="190" x2="700" y2="159" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<rect x="764" y="100" width="104" height="56" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="816" y="122" font-size="12" fill="#b91c1c" text-anchor="middle" font-weight="bold">节点 5</text>
<text x="816" y="143" font-size="11.5" fill="#b91c1c" text-anchor="middle">已被别人占用</text>
<line x1="816" y1="190" x2="816" y2="159" stroke="#2563eb" stroke-width="1.5" marker-end="url(#e-blue)"/>
<text x="40" y="218" font-size="11.5" fill="#1e3a8a" text-anchor="start">3/5 过半，且 T2 − T1 小于有效期 → 拿到锁；实际有效时间 = 有效期 − (T2 − T1) − 时钟漂移余量</text>
<text x="40" y="242" font-size="11.5" fill="#1e3a8a" text-anchor="start">没拿到锁时向全部 5 个节点发释放命令，随机等待后重试；节点重启要延迟加入，或开 AOF 配 appendfsync always</text>
<rect x="20" y="282" width="860" height="238" rx="8" fill="#f9fafb" stroke="#d1d5db" stroke-width="1.2"/>
<text x="34" y="303" font-size="13" fill="#374151" text-anchor="start" font-weight="bold">客户端停顿与 fencing token</text>
<text x="866" y="303" font-size="11" fill="#6b7280" text-anchor="end">时间 →</text>
<line x1="130" y1="340" x2="866" y2="340" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="40" y="344" font-size="12" fill="#374151" text-anchor="start" font-weight="bold">客户端 1</text>
<line x1="130" y1="398" x2="866" y2="398" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="40" y="402" font-size="12" fill="#374151" text-anchor="start" font-weight="bold">客户端 2</text>
<line x1="130" y1="466" x2="866" y2="466" stroke="#e5e7eb" stroke-width="1.2"/>
<text x="40" y="470" font-size="12" fill="#374151" text-anchor="start" font-weight="bold">存储</text>
<rect x="140" y="324" width="124" height="32" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="202" y="344" font-size="11.5" fill="#047857" text-anchor="middle">拿到锁，令牌 33</text>
<rect x="276" y="326" width="340" height="28" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="500" y="344" font-size="11.5" fill="#92400e" text-anchor="middle">GC 停顿，超过了锁的有效期</text>
<line x1="360" y1="314" x2="360" y2="490" stroke="#ef4444" stroke-width="1.4" stroke-dasharray="5 4"/>
<text x="366" y="375" font-size="11" fill="#b91c1c" text-anchor="start">锁过期</text>
<rect x="380" y="382" width="124" height="32" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="442" y="402" font-size="11.5" fill="#047857" text-anchor="middle">拿到锁，令牌 34</text>
<line x1="470" y1="414" x2="470" y2="447" stroke="#047857" stroke-width="1.5" marker-end="url(#e-green)"/>
<text x="478" y="436" font-size="11" fill="#047857" text-anchor="start">写入，带令牌 34</text>
<rect x="400" y="450" width="150" height="32" rx="6" fill="#ecfdf5" stroke="#10b981" stroke-width="1.2"/>
<text x="475" y="470" font-size="11.5" fill="#047857" text-anchor="middle">接受，记下 34</text>
<line x1="660" y1="340" x2="660" y2="447" stroke="#ef4444" stroke-width="1.5" marker-end="url(#e-red)"/>
<circle cx="660" cy="340" r="4" fill="#ef4444"/>
<text x="668" y="378" font-size="11" fill="#b91c1c" text-anchor="start">醒来后写入，带令牌 33</text>
<rect x="590" y="450" width="200" height="32" rx="6" fill="#fef2f2" stroke="#ef4444" stroke-width="1.2"/>
<text x="690" y="470" font-size="11.5" fill="#b91c1c" text-anchor="middle">拒绝：33 小于已见过的 34</text>
<text x="40" y="508" font-size="11" fill="#4b5563" text-anchor="start">存储只接受比已见过的更大的令牌；没有这道检查，客户端 1 醒来后的旧写会覆盖客户端 2 的结果</text>
</svg>


这场争论没有公认的结论。现行的官方文档《Distributed Locks with Redis》写明：Redis 的过期机制没有使用单调时钟，时钟偏移可能让多个进程同时持有锁；关心正确性的用户应该实现 fencing token，这对任何分布式锁系统都适用。

### 3.5 按锁的用途选方案

**只为避免重复工作的效率型锁，单实例 `SET NX PX` 加比对删除就够；为保证正确性的锁，用 ZooKeeper、etcd 这类共识系统，并让存储端检查 fencing token；不管用哪种锁，关键的写最好都在存储端有最后一道校验。**

|用途|锁失效的后果|方案|例子|
|---|---|---|---|
|**效率**|偶尔两个客户端同时执行，多做一次工作，结果仍然正确|单实例 `SET key 唯一值 NX PX` 加比对后删除；需要时加续约|缓存重建的互斥锁、定时任务防止多台机器重复执行（`lock:job:1001`）|
|**正确性**|两个客户端同时修改，数据被破坏|共识系统发锁，存储端检查 fencing token；或者干脆不用锁，靠数据库的条件更新、唯一约束|账户扣款、工单状态流转|

**fencing token** 的检查放在存储端：锁服务每次发锁附带一个递增的令牌，客户端写存储时带上它，存储只接受比已记录的更大的令牌。用 MySQL 做存储时，可以在表里加一列 `fencing_token`，更新时写成 `UPDATE ... SET ..., fencing_token = ? WHERE id = ? AND fencing_token < ?`，旧令牌的写一行也更新不到。ZooKeeper 的 zxid 或节点版本号、etcd 的修订号（revision）都是单调递增的，可以直接当令牌用。

## 4 延迟排查

**Redis 变慢时，先和基线延迟比，确认是 Redis 自己慢还是网络、客户端慢；再按清单从命令层查到持久化、操作系统和网络；slowlog 只记命令执行的时间，latency monitor 按事件记录各类阻塞，两者配合定位。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 482" width="900" height="482" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>Redis 延迟排查清单</title>
<defs><marker id="e-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#6b7280"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="481" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="450" y="32" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">Redis 变慢时的排查清单</text>
<text x="450" y="52" font-size="12" fill="#6b7280" text-anchor="middle">从上往下逐层排除：中间一栏看什么，右边一栏是常见原因</text>
<text x="95" y="80" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="bold">层次</text>
<text x="373" y="80" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="bold">看什么</text>
<text x="728" y="80" font-size="12" fill="#6b7280" text-anchor="middle" font-weight="bold">常见原因</text>
<rect x="20" y="90" width="150" height="62" rx="6" fill="#f9fafb" stroke="#9ca3af" stroke-width="1.2"/>
<text x="95" y="117" font-size="13" fill="#374151" text-anchor="middle" font-weight="bold">0 基线</text>
<text x="95" y="136" font-size="11" fill="#4b5563" text-anchor="middle">先确认是不是 Redis 慢</text>
<rect x="186" y="90" width="374" height="62" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="373" y="116" font-size="11.5" fill="#374151" text-anchor="middle">服务器上 redis-cli --intrinsic-latency 100</text>
<text x="373" y="136" font-size="11.5" fill="#374151" text-anchor="middle">客户端上 redis-cli --latency、--latency-history</text>
<rect x="576" y="90" width="304" height="62" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="728" y="116" font-size="11.5" fill="#92400e" text-anchor="middle">虚拟机、同机进程抢资源</text>
<text x="728" y="136" font-size="11.5" fill="#92400e" text-anchor="middle">运行延迟明显高于基线再往下查</text>
<line x1="95" y1="152" x2="95" y2="166" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="20" y="168" width="150" height="62" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="95" y="195" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">1 命令</text>
<text x="95" y="214" font-size="11" fill="#4b5563" text-anchor="middle">主线程被单条命令占住</text>
<rect x="186" y="168" width="374" height="62" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="373" y="194" font-size="11.5" fill="#374151" text-anchor="middle">SLOWLOG GET · INFO commandstats</text>
<text x="373" y="214" font-size="11.5" fill="#374151" text-anchor="middle">--bigkeys · --memkeys · HOTKEYS · LATENCY LATEST</text>
<rect x="576" y="168" width="304" height="62" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="728" y="194" font-size="11.5" fill="#92400e" text-anchor="middle">O(N) 命令 · 大 key · 热 key</text>
<text x="728" y="214" font-size="11.5" fill="#92400e" text-anchor="middle">集中过期（expire-cycle 事件）</text>
<line x1="95" y1="230" x2="95" y2="244" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="20" y="246" width="150" height="62" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="95" y="273" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 持久化</text>
<text x="95" y="292" font-size="11" fill="#4b5563" text-anchor="middle">后台任务拖住主线程</text>
<rect x="186" y="246" width="374" height="62" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="373" y="272" font-size="11.5" fill="#374151" text-anchor="middle">aof_delayed_fsync · latest_fork_usec</text>
<text x="373" y="292" font-size="11.5" fill="#374151" text-anchor="middle">fork、aof-* 延迟事件 · 磁盘 IO</text>
<rect x="576" y="246" width="304" height="62" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="728" y="272" font-size="11.5" fill="#92400e" text-anchor="middle">AOF fsync 超过 2 秒，write 被阻塞</text>
<text x="728" y="292" font-size="11.5" fill="#92400e" text-anchor="middle">fork 复制页表，内存越大越慢</text>
<line x1="95" y1="308" x2="95" y2="322" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="20" y="324" width="150" height="62" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="95" y="351" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">3 操作系统</text>
<text x="95" y="370" font-size="11" fill="#4b5563" text-anchor="middle">内存和 CPU 被干扰</text>
<rect x="186" y="324" width="374" height="62" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="373" y="350" font-size="11.5" fill="#374151" text-anchor="middle">/proc/&lt;pid&gt;/smaps 的 Swap 字段</text>
<text x="373" y="370" font-size="11.5" fill="#374151" text-anchor="middle">transparent_hugepage/enabled · top · lscpu</text>
<rect x="576" y="324" width="304" height="62" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="728" y="350" font-size="11.5" fill="#92400e" text-anchor="middle">swap · 透明大页放大写时复制</text>
<text x="728" y="370" font-size="11.5" fill="#92400e" text-anchor="middle">CPU 争抢 · 跨 NUMA 访存</text>
<line x1="95" y1="386" x2="95" y2="400" stroke="#6b7280" stroke-width="1.4" marker-end="url(#e-gray)"/>
<rect x="20" y="402" width="150" height="62" rx="6" fill="#eff6ff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="95" y="429" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">4 网络与客户端</text>
<text x="95" y="448" font-size="11" fill="#4b5563" text-anchor="middle">慢在路上</text>
<rect x="186" y="402" width="374" height="62" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="373" y="428" font-size="11.5" fill="#374151" text-anchor="middle">redis-cli --latency · 网卡流量</text>
<text x="373" y="448" font-size="11.5" fill="#374151" text-anchor="middle">rejected_connections · 连接池等待</text>
<rect x="576" y="402" width="304" height="62" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="728" y="428" font-size="11.5" fill="#92400e" text-anchor="middle">RTT 大、命令逐条发送</text>
<text x="728" y="448" font-size="11.5" fill="#92400e" text-anchor="middle">连接数打满 · 带宽打满</text>
</svg>


### 4.1 先测基线延迟

**基线延迟是这台机器上 Redis 什么都不做也躲不掉的延迟，来自内核调度和虚拟化层；用 `redis-cli --intrinsic-latency 100` 在服务器本机测，运行时延迟明显高于基线（比如超过 2 倍）时，才去 Redis 内部找原因。**

**固有延迟（Intrinsic Latency）**是操作系统内核和虚拟化层带来的延迟，Redis 不可能比它更快。`redis-cli --intrinsic-latency 100` 跑 100 秒，测的是 redis-cli 进程自己在一个空循环里被打断的最长时间，和 Redis 服务端无关，所以必须在 Redis 所在的机器上运行。官方文档给的例子：一台入门级物理服务器最大 115 微秒，一台同时跑着 Apache 的 Linode 虚拟机最大 9671 微秒，差了约 80 倍。虚拟机的基线高，部分虚拟化平台上 fork 也慢得多（见 4.6），对延迟敏感的实例尽量放在物理机上。

在客户端一侧测端到端的延迟，再和基线对比：

|命令|作用|例子|
|---|---|---|
|`redis-cli --latency`|持续发 `PING`，统计最小、最大、平均延迟（毫秒）|从应用服务器测到 Redis 的往返延迟|
|`redis-cli --latency-history`|每隔一段时间（默认 15 秒）输出一行统计，看延迟随时间的变化|观察整点是否有尖刺|

网络本身也有基线：1 Gbit/s 网络的典型往返延迟约 200 微秒，同机走 Unix 域套接字可以低到 30 微秒左右，而 Redis 执行一条简单命令通常不到 1 微秒。所以客户端看到的延迟大部分是网络和排队，不是执行。

### 4.2 slowlog 与 latency monitor

**slowlog 记录执行时间超过阈值的命令（默认 10000 微秒，最多保留 128 条），只算执行阶段，不含排队和网络；latency monitor 按事件类型记录超过阈值的阻塞（`latency-monitor-threshold` 单位是毫秒，默认 0 表示关闭），7.0 起还能看每种命令的延迟分布。**

一条命令从发出到收到回复分发送、排队、执行、返回四段，slowlog 只记执行，所以客户端超时而 slowlog 为空是常事：可能排在慢命令后面，也可能是网络慢。

|配置|含义|默认值|例子|
|---|---|---|---|
|`slowlog-log-slower-than`|执行时间超过多少微秒就记录；0 记录所有命令，负数关闭|10000（10 毫秒）|高并发实例调到 1000（1 毫秒）|
|`slowlog-max-len`|最多保留多少条，先进先出|128|调到 1000 以上，并定期把结果转存到别处|

`SLOWLOG GET [n]` 取最近 n 条（默认 10，-1 取全部），每条包含：自增 ID、发生时的 Unix 时间戳、执行耗时（微秒）、命令和参数、客户端地址和端口、客户端名字。参数最多记 32 个，每个字符串最多记 128 字节，超出部分被截断。`SLOWLOG LEN` 看条数，`SLOWLOG RESET` 清空。`EXEC` 本身不进 slowlog，事务里的命令各自按执行时间记录。

**latency monitor** 记录的不只是命令，还有 fork、AOF 刷盘、过期、淘汰这些内部操作。先用 `CONFIG SET latency-monitor-threshold 100` 打开（这里是 100 毫秒），之后超过阈值的事件都会被记下，每类事件保留最近 160 个样本，同一秒内的多次只留最大的那次。

|事件|什么时候记录|例子|
|---|---|---|
|`command`、`fast-command`|普通命令、O(1) 或 O(log N) 的快命令执行超过阈值|`KEYS *` 执行了 2 秒|
|`fork`|fork 子进程做 RDB 或 AOF 重写|大实例做 `BGSAVE`|
|`aof-fsync-always`、`aof-write-pending-fsync` 等|AOF 的 fsync 或 write 慢|磁盘繁忙时|
|`expire-cycle`、`expire-del`|主动过期循环、过期删除慢|大量 key 同时过期|
|`eviction-cycle`、`eviction-del`|淘汰循环、淘汰删除慢|内存打满后集中淘汰|

`LATENCY LATEST` 列出每类事件最近一次和历史最大的延迟，`LATENCY HISTORY 事件名` 看某类事件的时间序列，`LATENCY GRAPH 事件名` 画 ASCII 图，`LATENCY DOCTOR` 输出一份人能读懂的分析和建议，`LATENCY RESET` 清空。

7.0 起默认开启 `latency-tracking`，按命令统计延迟分布：`LATENCY HISTOGRAM set get` 看指定命令的延迟直方图，`INFO latencystats` 输出每种命令的 p50、p99、p99.9（百分位由 `latency-tracking-info-percentiles` 配置）。

8.8 起 slowlog 记录的参数个数和字符串长度可以配置（`slowlog-entry-max-argc`、`slowlog-entry-max-string-len`，默认仍是 32 和 128）；8.10 起每条 slowlog 多一个字段，记录命令原本的参数总数。

### 4.3 慢命令与大 key

**主线程一次只执行一条命令，O(N) 命令碰上大集合就会卡住所有请求；大 key 是元素多或体积大的 key，用 `--bigkeys`、`--memkeys`、`MEMORY USAGE` 找出来，拆小，删除时用 `UNLINK`。**

|慢命令|复杂度|替代做法|例子|
|---|---|---|---|
|`KEYS pattern`|O(N)，N 是全库 key 数|`SCAN` 游标分批遍历|`SCAN 0 MATCH user:* COUNT 100`|
|`HGETALL`、`SMEMBERS`、`LRANGE 0 -1`、`ZRANGE 0 -1`|O(N)，N 是集合元素数|`HSCAN`、`SSCAN`、`ZSCAN` 分批取，或只取需要的部分|排行榜只取前 100：`ZRANGE leaderboard 0 99 REV`|
|`SORT`、`SUNION`、`SINTER`、`ZUNIONSTORE`|O(N) 到 O(N×M)|放到客户端或从节点上计算|多个榜单的合并改在应用里做|
|`DEL` 大集合、`FLUSHALL`、`FLUSHDB`|O(N)|`UNLINK`；`FLUSHALL ASYNC`|删除 100 万个字段的 Hash|

`INFO commandstats` 能看每种命令的累计调用次数和平均耗时（`usec_per_call`），平均耗时明显偏高的命令值得查。O(1) 的命令也可能慢：集合的紧凑编码阈值调得太大时，在紧凑编码里查找要线性扫描（编码见[《Redis数据结构与线程模型》](1%20Redis数据结构与线程模型)）。

**大 key（Big Key）**没有统一标准，通常把 String 值超过 10KB、集合元素超过 1 万个当作大 key。这是经验值，实例的 OPS 越高，阈值应该定得越低。

|危害|原因|例子|
|---|---|---|
|**阻塞主线程**|读写整个大 key、删除它都是 O(N)|蒋德钧的测试中，删除 100 万个元素的 Hash 最长要 1.98 秒|
|**网络拥塞**|每次读都要传整个值|1MB 的 key 每秒读 1000 次，就是每秒约 1GB 的流量，千兆网卡扛不住|
|**内存不均**|Cluster 里一个 key 只能放在一个分片|一个分片内存用满、其他分片还很空（数据倾斜见[《Redis高可用与集群》](3%20Redis高可用与集群)）|
|**持久化变慢**|fork 要复制更大的页表；大 key 被修改时，写时复制要复制更多内存页|见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)|
|**过期时阻塞**|过期删除默认在主线程同步进行|大 key 到期的那一刻出现延迟尖刺|

找大 key 的方法：

|方法|原理|注意|例子|
|---|---|---|---|
|`redis-cli --bigkeys`|用 `SCAN` 遍历全部 key，按元素个数（String 按字节数）报告每种类型最大的 key|会扫全库，放在从节点或低峰期跑；加 `-i 0.1` 每扫 100 次停 0.1 秒|找出元素最多的 Hash|
|`redis-cli --memkeys`|同样遍历，按 `MEMORY USAGE` 估算的内存报告最大的 key（5.0 起）|元素多不等于内存大，两个都要看|找出占内存最多的 key|
|`MEMORY USAGE key [SAMPLES n]`|估算单个 key 占用的字节数，嵌套类型默认抽样 5 个元素来估|`SAMPLES 0` 统计全部元素，大集合上本身就慢|`MEMORY USAGE user:1001`|
|`SCAN` 加长度命令|自己写脚本遍历，对每个 key 用 `STRLEN`、`HLEN`、`LLEN`、`SCARD`、`ZCARD` 取长度；也可以拿 RDB 备份到别的机器上离线解析|能自定义阈值、输出全部超标的 key|输出所有元素超过 1 万的集合|

拆大 key 的思路是把一个 key 拆成多个：大 String 按字段拆成 Hash 或多个 key，读的时候只取需要的部分；大集合按成员的哈希值分到 N 个子 key，比如把 `leaderboard` 拆成 `leaderboard:0` 到 `leaderboard:15`，读的时候各取前 N 名再合并。删除大 key 用 `UNLINK`（4.0 起），它在主线程里只把 key 从字典里摘掉，释放内存交给后台线程。4.0 之前只能分批删：Hash 用 `HSCAN` 每次取一批再 `HDEL`，List 用 `LTRIM` 一点点截短，最后再 `DEL`。

**为什么 `UNLINK` 删一个很大的 String 也是同步释放？** 后台释放只在要释放的内存块足够多时才划算：Redis 估算释放一个对象要做多少次释放操作，超过 64 次才交给后台线程。一个 String 不管多大都是一块连续内存，释放一次就完，同步做反而更快；元素多的集合才会交给后台。把 `DEL`、过期删除也改成异步的 lazy free 配置见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)。

7.4 起 redis-cli 多了 `--keystats`，一次遍历同时报告元素个数和内存占用，并列出最大的前 N 个 key。

### 4.4 热 key

**热 key 是访问量远高于其他 key 的少数 key，会把单个实例或单个分片的 CPU、网卡打满；可以在客户端、代理层统计，也可以在服务端用 `--hotkeys`（要求 LFU 淘汰策略）或 8.6 起的 `HOTKEYS` 命令找出来。**

比如一个实例每秒 5000 个请求，其中 2000 个落在同一个 key 上。热 key 不一定让实例宕机，更常见的是排队变长、超时增多，客户端无节制地重试又把压力传给数据库。

|在哪里找|方法|优缺点|例子|
|---|---|---|---|
|**客户端或代理层**|在客户端库或 Twemproxy、Codis 这类代理上统计每个 key 的访问次数|最准；客户端要改代码，代理只适用于有代理的架构|SDK 每分钟上报访问最多的 10 个 key|
|**服务端 `--hotkeys`**|`redis-cli --hotkeys` 用 `SCAN` 遍历，取每个 key 的 LFU 访问频率计数|只在 `maxmemory-policy` 是 LFU 类策略时可用；返回的是对数增长的计数器，不是 QPS；不要为了它去改线上的淘汰策略|实例本来就用 `allkeys-lfu` 时直接用|
|**服务端 `MONITOR`**|打印服务端收到的每条命令，再离线统计|一个 `MONITOR` 客户端就可能让吞吐下降一半以上，只能短时间用|故障时开 10 秒抓样本|
|**抓包**|在 Redis 或客户端所在的机器上抓 TCP 包，解析出命令统计|不影响 Redis；要额外的分析工具|按 key 统计流量|

找到热 key 后，常见的办法是在应用里加本地缓存（见 1.5、1.6）、让从节点分担读，或者把一个热 key 复制成多份分散到不同分片；热点造成的数据倾斜和分槽的处理见[《Redis高可用与集群》](3%20Redis高可用与集群)。

8.6 起有了服务端的 `HOTKEYS` 命令：`HOTKEYS START METRICS 2 CPU NET COUNT 10` 开始统计，按每个 key 占用的 CPU 时间比例和网络字节比例排名，`HOTKEYS GET` 取结果，`HOTKEYS STOP` 停止，`HOTKEYS RESET` 释放统计用的内存；同一时间只能有一个统计任务，内部用概率数据结构记录。

### 4.5 集中过期

**大量 key 在同一时刻过期时，主动过期循环会连续删除，主线程被占住，表现为整点或固定时刻的延迟尖刺；给过期时间加随机值，把删除摊开。**

Redis 周期性地做主动过期：随机抽一批设了过期时间的 key 删掉已过期的，过期比例超过 10% 就接着抽（5.0 及以前是 25%）。每轮最多占 25% 的 CPU 时间（`hz` 为 10 时每轮 25 毫秒），某一刻过期的 key 特别多时，这段时间主线程一直在删 key，请求只能等着。算法细节见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)。

怎么确认：`LATENCY LATEST` 里出现 `expire-cycle` 事件；`INFO stats` 的 `expired_keys` 在某个时刻突然大涨；代码里搜一下有没有用 `EXPIREAT` 设同一个时间点，或者批量写入时用了同一个过期时间。过期的 key 如果是大 key，删除本身也会阻塞，可以打开过期删除的 lazy free（见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)）。

集中过期在 Redis 这一侧造成卡顿，在数据库那一侧造成雪崩（见 2.2），解决办法是同一个：在过期时间上加随机值。

### 4.6 持久化带来的阻塞

**AOF 每秒刷盘时，如果后台线程的 fsync 两秒还没做完，主线程的 write 就会被拖住；RDB 和 AOF 重写都要 fork，fork 复制页表的耗时随内存增大而增加；两者都表现为周期性的延迟。**

|来源|什么时候发生|怎么确认|怎么缓解|例子|
|---|---|---|---|---|
|**AOF `everysec` 刷盘**|fsync 交给后台线程，write 仍在主线程；上一次 fsync 没做完时，主线程最多推迟 2 秒，之后不再等、直接 write，这次 write 可能被阻塞|日志出现“Asynchronous AOF fsync is taking too long (disk is busy?)”；`INFO persistence` 的 `aof_delayed_fsync` 增加|用 SSD，AOF 单独放一块盘，别让其他进程和 Redis 抢磁盘|AOF 重写或别的程序大量写盘时|
|**AOF `always` 刷盘**|每轮事件循环在回复客户端之前，主线程同步 fsync|latency monitor 的 `aof-fsync-always` 事件|只在确实不能丢数据时用|每条写命令都要等一次磁盘|
|**fork**|`BGSAVE`、AOF 重写、全量复制时创建子进程，要复制父进程的页表，期间主线程阻塞|`INFO stats` 的 `latest_fork_usec`；latency monitor 的 `fork` 事件|控制单实例内存，低峰期做持久化，避开 fork 慢的虚拟化平台|大实例在虚拟机上做 `BGSAVE`|
|**AOF 重写期间的刷盘**|重写子进程大量写盘，和主进程的 fsync 抢磁盘|同 `everysec`|`no-appendfsync-on-rewrite yes` 让重写期间不做 fsync，代价是这段时间相当于 `appendfsync no`，按 Linux 默认设置最坏丢约 30 秒数据|大实例的 AOF 重写|

fork 的耗时和实例内存成正比，怎么估算、各平台每 GB 要多少毫秒，以及 fork 之后的写时复制，都见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)。排查时看 `latest_fork_usec` 是否随实例变大而上涨，涨到影响业务时就拆分实例，或者换掉 fork 慢的虚拟化平台。

### 4.7 操作系统：swap、透明大页、CPU 与 NUMA

**内存被换到磁盘后，访问它要等磁盘 IO，延迟从微秒变成毫秒；透明大页让 fork 之后的写时复制按 2MB 复制，应该关掉；绑核能减少上下文切换和跨 NUMA 访存，但要给 fork 出的子进程和后台线程留出 CPU。**

**swap**：物理内存不够时，操作系统把一部分内存页换到磁盘，访问到这些页的命令就要等磁盘。蒋德钧遇到过一个案例：一个实例平时完成 5000 万次 `GET` 要 300 秒，有一次用了近 4 小时，原因就是发生了 swap。确认方法：用 `INFO server` 里的 `process_id` 找到进程号，看 `/proc/<pid>/smaps` 里各段的 `Swap:` 字段，不是 0 kB 就有内存被换出。解决办法是加内存、设好 `maxmemory`、别让其他进程挤占内存，并把 `vm.swappiness` 调到很小。

**透明大页（Transparent Huge Pages, THP）**：开启后内核用 2MB 的大页代替 4KB 的普通页。fork 本身反而会变快，因为页表项少了；问题出在 fork 之后：父进程只改了一个字节，写时复制也要复制整整 2MB，复制量放大 512 倍，写请求的延迟和内存占用都会上去。关闭方法是 `echo never > /sys/kernel/mm/transparent_hugepage/enabled`，再写进开机脚本（如 `/etc/rc.local`）或内核启动参数，否则重启后又会打开。6.2 起 Redis 有 `disable-thp` 配置（默认 yes）：系统设置为 always 时，Redis 会只对自己的进程关闭 THP。

**CPU 与 NUMA**：主线程在不同 CPU 核之间被调来调去，每次都要重新加载 L1、L2 缓存，尾延迟会升高。蒋德钧在一台 24 核服务器上用 `taskset` 绑核后，GET 的 99% 尾延迟从 504 微秒降到 260 微秒。**NUMA**（Non-Uniform Memory Access）架构下每个 CPU Socket 有自己的本地内存，跨 Socket 访存要走总线，他的团队测得延迟比本地高 18%。

|绑核要点|原因|例子|
|---|---|---|
|**绑一个物理核的两个逻辑核，而不是单个逻辑核**|fork 出的子进程、后台线程会和主线程抢这个核，RDB、AOF 重写时延迟反而更高|`lscpu` 显示 `NUMA node0 CPU(s): 0-5,12-17` 时，0 和 12 是同一个物理核：`taskset -c 0,12 redis-server`|
|**用 Redis 自己的绑核配置分开绑**|主线程、后台线程、AOF 重写子进程、RDB 子进程各绑各的核|6.0 起 `server_cpulist`、`bio_cpulist`、`aof_rewrite_cpulist`、`bgsave_cpulist`|
|**和网卡中断处理绑在同一个 Socket**|网卡收到的数据在中断处理所在 Socket 的内存里，Redis 在别的 Socket 就要跨 Socket 访存|网卡中断和 Redis 都绑在 Socket 0|

操作系统层面还有几项要事先调好的参数：

|参数|建议值|原因|例子|
|---|---|---|---|
|`vm.overcommit_memory`|1|fork 时内核不预先检查可用内存是否够复制一份；设 0 时可能因为可用内存不足拒绝 fork，`BGSAVE` 失败|`sysctl vm.overcommit_memory=1`|
|`vm.swappiness`|很小的值，如 1|尽量不用 swap；3.5 起的内核设 0 表示宁可触发 OOM 也不 swap，风险更大|`sysctl vm.swappiness=1`|
|透明大页|never|见上|`echo never > /sys/kernel/mm/transparent_hugepage/enabled`|
|`net.core.somaxconn`|不小于 `tcp-backlog`（默认 511）|全连接队列的实际长度取两者中较小的|`sysctl net.core.somaxconn=1024`|
|最大文件描述符|不小于 `maxclients` + 32|每个客户端连接占一个文件描述符，Redis 自己还要留一些|`ulimit -n 65535`|

8.0 起四个绑核配置改为连字符写法 `server-cpulist`、`bio-cpulist`、`aof-rewrite-cpulist`、`bgsave-cpulist`，旧的下划线名字作为别名仍然可用。

### 4.8 网络与客户端：RTT、Pipeline、连接池

**一条简单命令的耗时大头往往是网络往返（RTT），不是执行；Pipeline 把多条命令一次发出、一次收回，能把吞吐提高几倍，但它不是原子的；连接池省掉每次建连的开销，连接总数还受 `maxclients` 限制。**

**RTT**（Round-Trip Time）是请求发出到收到回复的网络往返时间。客户端在北京、Redis 在上海，直线距离约 1300 公里，按光纤里光速是真空的三分之二算，一次 RTT 至少 13 毫秒，逐条发命令一秒最多约 80 条。

**Pipeline**：客户端把多条命令一次写到连接上，服务端依次执行、把回复攒起来一起返回，n 条命令只付一次 RTT。蒋德钧在自己的测试机上用 redis-benchmark 测 SET：不用 Pipeline 时每秒 68899 次，每次批量发 10 条（`-P 10`）后达到每秒 375799 次。

|方式|原子性|能否混合不同命令|Cluster 里的限制|例子|
|---|---|---|---|---|
|**原生批量命令**|单条命令，原子|不能，只能同一种操作|所有 key 必须在同一个槽|`MGET`、`MSET`、`HMGET user:1001 name age`|
|**Pipeline**|不保证，中间可能插入其他客户端的命令|能|客户端要按节点拆开分别发|批量读 100 个用户资料|
|**事务**|执行期间不插入其他命令，不回滚|能|所有 key 必须在同一个槽|同时改资料和排行榜|
|**Lua 脚本**|整个脚本不被打断|能，还能用中间结果做判断|所有 key 必须在同一个槽|检查剩余份数再扣减|

一个 Pipeline 不要太大：服务端要把整批回复攒在这个客户端的输出缓冲区里，客户端也要等整批回来，一般几百条一批，大批量拆成多批发（输出缓冲区见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)）。事务和 Pipeline 可以一起用：把 `MULTI`、若干命令、`EXEC` 放在一个 Pipeline 里发出，既省往返，又保证执行时不被插入。

**连接池**：每次请求都新建 TCP 连接，要多付握手的往返和服务端建连的开销，所以客户端都用连接池复用连接。池太小，请求要排队等连接，表现为客户端耗时高而 Redis 并不慢；池太大，应用实例一多，总连接数会超过服务端上限。服务端最多接受 `maxclients` 个连接（默认 10000），超出的新连接被拒绝，`INFO stats` 的 `rejected_connections` 会增加；实际能用的上限还受进程最大文件描述符数的限制。

### 4.9 用 redis-benchmark 压测

**redis-benchmark 默认用 50 个并发连接、发 10 万个请求、value 3 字节，适合在同一环境下比较改配置前后的相对差异；6.0 起支持多线程和集群模式，6.2 起按百分位输出延迟。**

|参数|含义|默认值|例子|
|---|---|---|---|
|`-c`|并发连接数|50|`-c 100`|
|`-n`|总请求数|100000|`-n 1000000`|
|`-d`|SET、GET 的 value 字节数|3|`-d 1024` 模拟 1KB 的 value|
|`-P`|每次 Pipeline 发多少条|1，即不用 Pipeline|`-P 10`|
|`-t`|只测指定的命令|全部内置测试|`-t set,get`|
|`-r`|key 里带随机数，范围 0 到 r−1|不随机，所有请求打同一个 key|`-r 100000`|
|`--threads`|多线程发压（6.0 起，同时加了压测 Cluster 的 `--cluster`）|单线程|`--threads 4`|

压测结果只代表那台机器、那组参数，value 大小、并发数、走不走网络、开不开持久化都会显著改变结果，所以要用接近线上的参数、在同配置的机器上测，不要在线上实例的高峰期跑。6.2 起输出改成按百分位的延迟分布，并给出平均值、p50、p95、p99 和最大值的汇总，比只看平均值更容易发现尾延迟。

## 5 使用规范与安全

**规范和安全配置要在上线前定好：key 短而带业务前缀，value 控制大小并设过期时间；危险命令用 ACL 按用户限制，而不是改名；实例只监听内网、开着保护模式；万一误执行 FLUSHALL，趁 AOF 还没重写赶紧救。**

### 5.1 key 和 value 的规范

**key 用“业务名:对象名:ID”的形式，可读又能按前缀管理；value 控制在经验阈值以内（String 小于 10KB、集合少于 1 万个元素），选合适的类型和序列化方式，缓存数据都设过期时间。**

|规范|做法|原因|例子|
|---|---|---|---|
|**key 命名**|`业务名:对象名:ID`，用冒号分隔|一眼看出属于谁；可以按前缀扫描、统计、设 ACL 和 Tracking 前缀|`user:1001`、`uv:page:1001`|
|**key 长度**|在可读的前提下尽量短，长单词用约定的缩写|每个 key 都常驻内存，key 越长、数量越多，浪费越大|`user:info:1001` 不写成 `user:information:1001`|
|**value 大小**|String 小于 10KB，集合元素少于 1 万个（经验值）|避免大 key 的阻塞、网络和内存不均问题（见 4.3）|用户资料只放页面要用的字段|
|**数据类型**|对象用 Hash 存字段，计数用 `INCR`，去重计数用 HyperLogLog|选对类型省内存，也省掉客户端的序列化和读改写|UV 用 `PFADD uv:page:1001 用户ID`，每个 key 最多约 12KB|
|**序列化和压缩**|用 Protostuff、Kryo 这类紧凑的二进制序列化代替 Java 原生序列化或冗长的 JSON；大文本先用 Snappy、Gzip 压缩|value 更小，省内存和带宽，代价是 CPU|文章正文压缩后再存|
|**过期时间**|缓存数据都设过期时间，并加随机值|过期兜底一致性，避免冷数据常驻和集中过期|`user:1001` 30 分钟加随机值|
|**按业务分实例**|不同业务用不同实例，不靠一个实例里的多个数据库编号隔离|一个业务的大 key、慢命令不拖累别的业务；Cluster 只支持 0 号库|能从数据库重建的纯缓存和丢了不能接受的计数器分开部署：前者可以开淘汰，后者不淘汰、开 AOF|
|**慎用的命令**|线上不用 `KEYS`、`FLUSHALL`、`FLUSHDB`；大集合上不用 `HGETALL`、`SMEMBERS`；`MONITOR` 只短时间用|O(N) 命令阻塞主线程（见 4.3）|用 `SCAN` 代替 `KEYS`|
|**控制实例大小**|单实例内存不宜太大，宁可多分几片|fork、全量复制、重启加载的耗时都随内存增长|一个实例放到几十 GB 不如拆成多个分片|

### 5.2 危险命令：从改名到 ACL

**`KEYS`、`FLUSHALL`、`FLUSHDB`、`CONFIG`、`DEBUG` 这类命令误用一次就能让实例卡死或清空，旧办法是用 `rename-command` 改名或禁用，它从 6.0 起被标为废弃；现在用 6.0 引入的 ACL，按用户限制能执行的命令和能访问的 key。**

`rename-command CONFIG ""` 把命令改成空串就是禁用，改成一串随机字符就只有知道新名字的人能用。它的问题不少：只能写在 redis.conf 里、改完要重启；AOF 和从节点里如果出现被改名的命令，加载和复制会出错；依赖原命令名的运维工具和客户端功能会失效；而且对所有连接一视同仁，没法只禁止应用账号、留给管理员用。

**ACL**（Access Control List）按用户授权：每个用户有自己的密码、能执行的命令（或命令类别）、能访问的 key 模式和 Pub/Sub 频道。

```
ACL SETUSER app on >app_password ~user:* ~counter:* ~leaderboard ~uv:* +@all -@dangerous
ACL SETUSER ops on >ops_password ~* &* +@all
```

第一条给应用建一个账号：只能访问这四组 key，能用除危险类以外的所有命令；第二条给运维建一个全权限账号。

|要点|说明|例子|
|---|---|---|
|**默认用户**|没配 ACL 时所有连接都是 `default` 用户，规则相当于 `on nopass ~* &* +@all`；配了 `requirepass` 就是给 `default` 设了密码|上线前给 `default` 设强密码，或者直接禁用它|
|**命令类别**|用 `+@read`、`+@write`、`-@dangerous` 这类类别授权；`ACL CAT` 列出所有类别|应用账号去掉 `@dangerous`|
|**key 模式管不住不带 key 的命令**|`~user:*` 只限制带 key 的命令，`FLUSHALL`、`FLUSHDB` 没有 key 参数，要单独禁掉|`-flushall -flushdb`，或者 `-@dangerous`|
|**规则是叠加的**|对同一个用户多次 `ACL SETUSER` 时规则累加，`reset` 才清空|先 `reset` 再写完整规则|
|**排查**|`ACL LOG` 看被拒绝的操作；`ACL WHOAMI` 看当前用户；`ACL GENPASS` 生成随机密码|应用报 `NOPERM` 时查 `ACL LOG`|

6.2 起 ACL 能管 Pub/Sub 频道（`&模式`），`acl-pubsub-default` 决定新用户默认能否访问所有频道：6.2 默认 `allchannels`，7.0 起默认 `resetchannels`，即默认不能访问。哨兵连主从节点用的账号也按这个思路收紧：不给 `&*` 全频道权限，只给它用来互相发现的 `&__sentinel__:hello` 频道，外加 `+subscribe +publish +ping +info +role +multi +exec +slaveof +config|rewrite +client|setname +client|kill +script|kill` 这些它要用的命令（哨兵的工作过程见[《Redis高可用与集群》](3%20Redis高可用与集群)）。7.0 起是 ACL 的第二版：可以分别授予 key 的读、写权限（`%R~模式`、`%W~模式`），一个用户还能有多组规则（选择器，写在括号里），任何一组允许就放行；另外新增了 `ACL DRYRUN`，测试某个用户能不能执行某条命令。

### 5.3 网络暴露与保护模式

**Redis 默认只监听本机地址，3.2 起默认开着保护模式，没有密码时只接受本机连接；生产环境要部署在内网、设密码或 ACL、用防火墙限制来源，7.0 起默认还禁止在运行时修改 `dir`、`dbfilename` 这类敏感配置和加载模块。**

**为什么暴露在公网上的 Redis 这么危险？** 2015 年有过一波大规模攻击：攻击者连上没设密码的 Redis，先用 `CONFIG SET dir /root/.ssh`、`CONFIG SET dbfilename authorized_keys` 把持久化文件指到 SSH 公钥文件，再写入一个内容是自己公钥的 key 并执行 `SAVE`，就能以 root 身份 SSH 登录这台机器。能成功要同时满足：Redis 以 root 运行、监听了公网地址、没有密码、`CONFIG` 命令可用。

|措施|防什么|默认值|例子|
|---|---|---|---|
|**`bind`**|只在指定的本机网卡地址上监听；它限制的是 Redis 监听哪块网卡，不是允许哪些客户端 IP 连接|6.2 起 `bind 127.0.0.1 -::1`，`-` 表示这个地址不可用时不报错|`bind 10.0.0.5`，只监听内网网卡|
|**`protected-mode`**|开启且 `default` 用户没有密码时，只接受 127.0.0.1、::1 和 Unix 套接字的连接|3.2 起 `yes`|不要为了图省事关掉|
|**密码和 ACL**|未授权访问|无密码|`requirepass`、ACL 用户；从节点连主节点用 `masterauth`|
|**防火墙**|限制能连到 Redis 端口的来源|无|只允许应用服务器所在网段|
|**`enable-protected-configs`、`enable-debug-command`、`enable-module-command`**|运行时修改 `dir`、`dbfilename` 这类敏感配置，执行 `DEBUG`，加载模块|7.0 起都是 `no`；可以设为 `local`，只允许本机连接使用|上面那种攻击在 7.0 的默认配置下第一步就会失败|
|**非 root 运行、TLS**|被攻破后拿到的权限；网络上被窃听（TLS 6.0 起支持）|取决于部署；TLS 默认关闭|用专门的 redis 用户启动；跨机房访问开 TLS|

保护模式的生效条件在 7.0 有过变化：7.0 之前，只要配置了 `bind`，保护模式就不再起作用；7.0 起改 `bind` 不再隐式关闭保护模式，只看 `default` 用户有没有密码。

### 5.4 误执行 FLUSHALL 怎么救

**FLUSHALL 只是在 AOF 末尾追加一条命令，只要 AOF 还没被重写，阻止重写、删掉末尾这条命令再重启就能恢复；RDB 帮不上忙，配置了自动快照时 FLUSHALL 会立刻用空数据覆盖 RDB 文件，从节点也会跟着清空。**

恢复步骤：

1. **立刻阻止 AOF 重写**。重写会按当前的空数据生成新文件，旧命令就没了：`CONFIG SET auto-aof-rewrite-percentage 1000`，再把 `auto-aof-rewrite-min-size` 调到远大于当前文件，也不要手动执行 `BGREWRITEAOF`。
2. **停掉实例，备份 AOF**。用 `SHUTDOWN NOSAVE` 或直接停进程，把 AOF 文件完整复制一份再动手。
3. **找到最后写入的那个文件**。7.0 起 AOF 是 `appendonlydir` 目录里的多个文件，清单文件（manifest）里列出的最新 incr 文件就是最后写入的；7.0 之前是单个 `appendonly.aof`。
4. **删掉末尾的 FLUSHALL**。它在文件里是几行 RESP 格式的文本；FLUSHALL 之后新写入的命令可以保留，重放时会叠加在恢复出来的数据上。
5. **检查并重启**。用 `redis-check-aof` 检查文件格式，再启动实例加载。

从节点会执行同一条 FLUSHALL，所以要在主节点上恢复，再让从节点重新全量同步。RDB 只有提前复制到别处的备份才有用：FLUSHALL 会中止正在进行的快照，配置了 `save` 时还会立即保存一份空的 RDB 覆盖原文件。预防比补救便宜：应用账号用 ACL 禁掉 FLUSHALL，定期把 RDB 备份复制到别的机器。

### 5.5 常用运维工具

**日常观察靠 `INFO` 的各个分区，长期监控把这些指标接进 Prometheus 这类监控系统，数据迁移、数据比对、图形化管理各有专门的工具；第三方工具的维护状况变化快，选用前先确认它还在维护。**

|用途|工具或命令|看什么|例子|
|---|---|---|---|
|**吞吐和命中率**|`INFO stats`|`instantaneous_ops_per_sec`；`keyspace_hits`、`keyspace_misses`；`expired_keys`、`evicted_keys`|命中率 = hits ÷ (hits + misses)|
|**命令耗时**|`INFO commandstats`、`INFO latencystats`（7.0 起）|每种命令的调用次数、平均耗时；p50、p99、p99.9|`HGETALL` 的平均耗时突然升高|
|**内存、持久化、复制、连接**|`INFO memory`、`INFO persistence`、`INFO replication`、`INFO clients`|内存和碎片率（碎片见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)）；`aof_delayed_fsync`；从节点落后多少；连接数|内存接近 `maxmemory` 时开始淘汰|
|**长期监控**|Prometheus 加上 Redis 的 exporter，用 Grafana 出图|上面这些指标的历史曲线和告警|命中率低于设定值时告警|
|**数据迁移**|Redis-shake|在实例、集群之间迁移和同步数据|自建实例迁到新集群|
|**数据比对**|Redis-full-check|比对两个实例的数据是否一致|迁移完成后核对|
|**图形化管理**|Redis Insight（官方工具）|浏览 key、做内存分析、执行命令|开发环境查数据|

## 参考资料

1. [Redis 官方文档](https://redis.io/docs/latest/)：《Client-side caching reference》、《CLIENT TRACKING》、《CLIENT CACHING》、《Transactions》、《EXEC》、《Scripting with Lua》、《Redis Lua API reference》、《Redis functions》、《SCRIPT KILL》、《EVAL_RO》、《Distributed Locks with Redis》、《DELEX》、《Diagnosing latency issues》、《Redis latency monitoring》、《SLOWLOG GET》、《LATENCY HISTOGRAM》、《MEMORY USAGE》、《MONITOR》、《HOTKEYS》、《ZRANGE》、《FLUSHALL》、《BF.RESERVE》、《ACL》、《Redis Insight》
2. Redis，[redis/redis](https://github.com/redis/redis)：4.0、7.0 `src/aof.c`、7.0 `src/db.c`、7.0 `src/server.c`、7.0 `src/expire.c`、7.0 `src/evict.c`、7.0 `src/commands/exec.json`、6.2、7.0 `src/networking.c`、8.0、8.8 `src/config.c`、4.0、5.0、7.4、8.0 `src/redis-cli.c`、5.0、6.0、6.2 `src/redis-benchmark.c`、3.0、3.2、6.0、6.2、7.0、8.0 `redis.conf`、6.0、7.0 `00-RELEASENOTES`
3. JavaGuide，[《JavaGuide（Java 面试 & 后端通用知识体系）》](https://javaguide.cn/)：《Redis 专题：缓存、数据结构、持久化、集群、阻塞与工程实践》、《缓存基础常见面试题总结》、《3种常用的缓存读写策略详解》、《Redis常见面试题总结(下)》、《Redis常见阻塞原因总结》、《分布式锁入门：为什么需要分布式锁、锁粒度、超时续约与应用场景》、《分布式锁实现方案详解：Redis、Redlock、ZooKeeper 与 Redisson 看门狗》
4. 蒋德钧，[《Redis 核心技术与实战》](https://time.geekbang.org/column/intro/100056701)：《16 | 异步机制：如何避免单线程模型的阻塞？》、《17 | 为什么CPU结构也会影响Redis的性能？》、《18 | 波动的响应延迟：如何应对变慢的Redis？（上）》、《19 | 波动的响应延迟：如何应对变慢的Redis？（下）》、《22 | 第11～21讲课后思考题答案及常见问题答疑》、《23 | 旁路缓存：Redis是如何工作的？》、《25 | 缓存异常（上）：如何解决缓存和数据库的数据不一致问题？》、《26 | 缓存异常（下）：如何解决缓存雪崩、击穿、穿透难题？》、《29 | 无锁的原子操作：Redis如何应对并发访问？》、《30 | 如何使用Redis实现分布式锁？》、《31 | 事务机制：Redis能实现ACID属性吗？》、《36 | Redis支撑秒杀场景的关键技术和实践都有哪些？》、《39 | Redis 6.0的新特性：多线程、客户端缓存与安全》、《加餐（五） | Redis有哪些好用的运维工具？》、《加餐（六） | Redis的使用规范小建议》
5. 蒋德钧，[《Redis 源码剖析与实战》](https://time.geekbang.org/column/intro/100084301)：《14 | 从代码实现看分布式锁的原子性保证》、《30 | 如何在系统中实现延迟监控？》、《加餐1 | Redis性能测试工具的使用》、《答疑5 | 第25~32讲课后思考题答案及常见问题答疑》
6. 小林coding，[《图解 Redis》](https://xiaolincoding.com/redis/)：《Redis 大 Key 对持久化有什么影响？》、《什么是缓存雪崩、击穿、穿透？》、《数据库和缓存如何保证一致性？》、《多节点争抢资源， Redis 分布式锁是怎么实现的？》
7. Martin Kleppmann，[《How to do distributed locking》](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
8. Salvatore Sanfilippo（antirez），[《Is Redlock safe?》](https://antirez.com/news/101)
9. 付磊、张益军，《Redis开发与运维》
