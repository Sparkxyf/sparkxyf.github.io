---
{"dg-publish":true,"permalink":"/技术/基础/缓存/3 Redis高可用与集群/","tags":["Redis"],"dgShowToc":true,"dg-note-properties":{"tags":["Redis"]}}
---


<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 474" width="900" height="474" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>Redis高可用与集群全文结构</title>
<defs><marker id="a-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker><marker id="a-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="473" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<rect x="250" y="16" width="400" height="40" rx="6" fill="#ffffff" stroke="#d1d5db" stroke-width="1.2"/>
<text x="450" y="41" font-size="15" fill="#1f2937" text-anchor="middle" font-weight="bold">Redis 高可用与集群</text>
<line x1="450" y1="56" x2="450" y2="70" stroke="#d1d5db" stroke-width="1.5"/>
<rect x="20" y="70" width="860" height="178" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="34" y="91" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">一个主从组：多副本与自动切换（写入和容量仍是一台主库）</text>
<rect x="36" y="104" width="380" height="130" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="226" y="128" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">1 主从复制</text>
<text x="226" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">全量同步：RDB + 期间缓冲的写命令</text>
<text x="226" y="173" font-size="11.5" fill="#4b5563" text-anchor="middle">积压缓冲区 · replid / offset · PSYNC2</text>
<text x="226" y="194" font-size="11.5" fill="#4b5563" text-anchor="middle">状态机 · 级联 · 复制风暴</text>
<text x="226" y="215" font-size="11.5" fill="#4b5563" text-anchor="middle">读从库：延迟、过期 key、旧数据</text>
<line x1="416" y1="169" x2="482" y2="169" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="449" y="160" font-size="11" fill="#1e3a8a" text-anchor="middle">加自动切换</text>
<rect x="484" y="104" width="380" height="130" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="674" y="128" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">2 哨兵与脑裂</text>
<text x="674" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">主观下线 → 客观下线（quorum）</text>
<text x="674" y="173" font-size="11.5" fill="#4b5563" text-anchor="middle">Leader 选举：过半且 ≥ quorum</text>
<text x="674" y="194" font-size="11.5" fill="#4b5563" text-anchor="middle">选新主：筛选 + 优先级 / offset / runid</text>
<text x="674" y="215" font-size="11.5" fill="#4b5563" text-anchor="middle">脑裂丢写 · min-replicas 只缩小窗口</text>
<line x1="450" y1="248" x2="450" y2="278" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="462" y="268" font-size="11" fill="#1e3a8a" text-anchor="start">数据装不下、写入压满一台主库：切成多个分片，每个分片内部仍是主从复制</text>
<rect x="20" y="280" width="860" height="178" rx="8" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="34" y="301" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">多个主从组：Redis Cluster 按槽分片，节点自己检测故障、选举接替者</text>
<rect x="36" y="314" width="380" height="130" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="226" y="338" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">3 Cluster 的数据分布与路由</text>
<text x="226" y="362" font-size="11.5" fill="#4b5563" text-anchor="middle">CRC16(key) mod 16384 · 为什么 16384</text>
<text x="226" y="383" font-size="11.5" fill="#4b5563" text-anchor="middle">hash tag：{…} 内的部分决定槽</text>
<text x="226" y="404" font-size="11.5" fill="#4b5563" text-anchor="middle">MOVED / ASK / TRYAGAIN · 客户端槽表</text>
<text x="226" y="425" font-size="11.5" fill="#4b5563" text-anchor="middle">数据量倾斜与访问量倾斜 · 对比 Codis</text>
<line x1="416" y1="379" x2="482" y2="379" stroke="#4b5563" stroke-width="1.5" marker-end="url(#a-gray)"/>
<text x="449" y="370" font-size="11" fill="#065f46" text-anchor="middle">槽怎么维护</text>
<rect x="484" y="314" width="380" height="130" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="674" y="338" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">4 Cluster 的通信、伸缩与故障转移</text>
<text x="674" y="362" font-size="11.5" fill="#4b5563" text-anchor="middle">Gossip：PING 带 2KB 槽位图 · 约 1000 节点</text>
<text x="674" y="383" font-size="11.5" fill="#4b5563" text-anchor="middle">扩缩容 = 搬槽：MIGRATE 同步阻塞</text>
<text x="674" y="404" font-size="11.5" fill="#4b5563" text-anchor="middle">8.4 起原子槽迁移 CLUSTER MIGRATION</text>
<text x="674" y="425" font-size="11.5" fill="#4b5563" text-anchor="middle">PFAIL → FAIL · 从节点按 offset 竞选</text>
</svg>


|章节|说明|
|---|---|
|**1 主从复制**|复制是异步的：首次连接做一次全量同步（RDB 加上传输期间的写命令），之后靠长连接持续传命令；断线重连时凭 replid 和 offset 到积压缓冲区里补差额，补不上才重新全量，所以从库总比主库慢一点。|
|**2 哨兵与脑裂**|哨兵在复制之上做自动切换：一个哨兵 PING 超时判主观下线，quorum 个哨兵同意判客观下线，再用多数票选出 Leader 去挑从库、提升、通知；异步复制碰上假故障或网络分区会脑裂丢写，`min-replicas-*` 只能把丢写的窗口压到几秒。|
|**3 Cluster 的数据分布与路由**|key 经 CRC16 映射到 16384 个槽、槽再分给各主节点，客户端缓存槽位表直连节点，表过时由 MOVED 纠正、迁移中由 ASK 临时引路；分槽能把数据量摊匀，却摊不开单个大 key 和热 key。|
|**4 Cluster 的通信、伸缩与故障转移**|节点之间用 Gossip 的 PING/PONG 交换状态，每条消息都带 2KB 槽位图，所以规模上限约 1000 个节点；扩缩容就是搬槽，逐 key 的 `MIGRATE` 会同步阻塞，8.4 起可以原子迁槽；主节点被多数主节点判 FAIL 后，由数据最新的从节点先竞选、拿到多数主节点的票接管槽。|

## 1 主从复制

**主从复制是异步的：从库第一次连上主库时做一次全量同步，之后主库把每条写命令经长连接传给从库；断线重连时从库报上 replid 和 offset，主库能从积压缓冲区里补齐就增量同步，补不齐才重新全量。**

### 1.1 复制解决什么

**复制让一份数据在多台机器上各有一份：主库宕机时有副本可以顶上，读请求可以分给从库；代价是所有写都只能进主库，再异步传给从库。**

只跑一个实例时，它一宕机，恢复期间整个服务不可用；硬盘坏了，AOF 和 RDB 也跟着没了。高可靠有两层意思：数据尽量少丢，靠持久化（见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)）；服务尽量少中断，靠多副本。复制管的是后一层。

|能力|复制能给什么|复制给不了什么|例子|
|---|---|---|---|
|**冗余**|主库的每次修改都会传到所有从库，一台机器坏了数据还在|不是备份：误操作也会被原样复制|主库上误执行 `FLUSHALL`，几毫秒后从库也清空了|
|**读扩展**|读请求可以分给多个从库，慢的 O(N) 读命令可以放到某个从库上跑|写入和内存容量仍然只有一台主库那么大|报表程序的 `ZRANGE` 大范围查询只发给一个专用从库|
|**故障恢复**|主库坏了，从库上有几乎完整的数据，可以提升为新主库|切换要人工做：从库自己不会变成主库|手动在从库上执行 `REPLICAOF NO ONE`，再把其他从库改指过来；自动切换见第 2 章|

**为什么只让主库写？** 如果每个实例都能写，客户端对同一个 key 先后改三次、分别落到三个实例，三个副本就是三个值，读的时候可能读到旧值；要保持一致就得加锁、让实例之间协商，开销巨大。只在主库写，所有修改都有唯一的顺序，从库照着主库的顺序重放即可。

建立复制在从库上发起：执行 `REPLICAOF <主库IP> <端口>`、在配置文件里写 `replicaof`，或者用启动参数 `--replicaof`；命令是异步的，记下主库地址就返回。`REPLICAOF NO ONE` 断开复制、自己变成主库，数据保留。主库设了密码时从库要配 `masterauth`（6.0 起用 ACL 用户时再配 `masteruser`）。从库默认只读（`replica-read-only yes`），原因见 1.7。

5.0 起，命令和配置里的 slave 统一改称 replica，旧名保留为别名；`INFO replication` 里的 `role:slave`、`slave_repl_offset`、`connected_slaves` 这些字段名到 8.0 都没改。

|本文用词|现名|5.0 以前的名字|
|---|---|---|
|**从库**|replica|slave|
|**建立复制**|`REPLICAOF`|`SLAVEOF`|
|**复制相关配置**|`replica-priority`、`replica-read-only`、`min-replicas-to-write` 等|`slave-priority`、`slave-read-only`、`min-slaves-to-write` 等|
|**复制积压缓冲区**|replication backlog，`repl-backlog-size`|资料里也叫 repl_backlog_buffer|

### 1.2 全量同步的三个阶段

**第一次同步分三步：从库发 `PSYNC ? -1`、主库回 `+FULLRESYNC`；主库生成 RDB 发给从库，从库清空旧数据后加载；主库再把这期间积下的写命令发过去，之后转入持续的命令传播。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 700" width="900" height="700" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>全量同步与增量同步</title>
<defs><marker id="a-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker><marker id="a-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="699" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" text-anchor="start" font-weight="bold">全量同步与断线后的增量同步</text>
<text x="30" y="56" font-size="12" fill="#6b7280" text-anchor="start">主库按字节给复制流编号（master_repl_offset，初值 0）；积压缓冲区默认 1MB，所有从库共用，一直在写</text>
<rect x="130" y="74" width="140" height="36" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="200" y="97" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">从库</text>
<rect x="410" y="74" width="140" height="36" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="480" y="97" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">主库</text>
<line x1="200" y1="110" x2="200" y2="672" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 4"/>
<line x1="480" y1="110" x2="480" y2="672" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 4"/>
<rect x="20" y="122" width="84" height="70" rx="6" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="62" y="161.0" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">① 协商</text>
<line x1="200" y1="146" x2="478" y2="146" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="340.0" y="139" font-size="11.5" fill="#1e3a8a" text-anchor="middle">PSYNC ? -1</text>
<line x1="480" y1="180" x2="202" y2="180" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="340.0" y="173" font-size="11.5" fill="#1e3a8a" text-anchor="middle">+FULLRESYNC &lt;replid&gt; &lt;offset&gt;</text>
<rect x="20" y="204" width="84" height="118" rx="6" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="62" y="267.0" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">② 传 RDB</text>
<rect x="360" y="210" width="240" height="42" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="480" y="227" font-size="11.5" fill="#92400e" text-anchor="middle">fork 子进程生成 RDB</text>
<text x="480" y="244" font-size="11.5" fill="#92400e" text-anchor="middle">7.0 起默认无盘：直接写进网络</text>
<line x1="480" y1="270" x2="202" y2="270" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="340.0" y="264" font-size="11.5" fill="#1e3a8a" text-anchor="middle">RDB</text>
<rect x="110" y="282" width="180" height="34" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="200" y="304" font-size="11.5" fill="#92400e" text-anchor="middle">清空旧数据，加载 RDB</text>
<rect x="20" y="334" width="84" height="86" rx="6" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="62" y="373.0" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">③ 补发</text>
<text x="62" y="389.0" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">与传播</text>
<line x1="480" y1="356" x2="202" y2="356" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="340.0" y="349" font-size="11.5" fill="#1e3a8a" text-anchor="middle">这期间积下的写命令</text>
<line x1="480" y1="386" x2="202" y2="386" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="340.0" y="379" font-size="11.5" fill="#1e3a8a" text-anchor="middle">此后每条写命令实时传播</text>
<line x1="200" y1="410" x2="478" y2="410" stroke="#4b5563" stroke-width="1.3" marker-end="url(#a-gray)"/>
<text x="340.0" y="404" font-size="11" fill="#4b5563" text-anchor="middle">每秒 REPLCONF ACK &lt;offset&gt;</text>
<rect x="20" y="432" width="604" height="30" rx="6" fill="#fef2f2" stroke="#fca5a5" stroke-width="1.2"/>
<text x="322" y="452" font-size="12" fill="#b91c1c" text-anchor="middle" font-weight="bold">网络闪断：从库保留 replid 和自己的 offset，重连</text>
<rect x="20" y="474" width="84" height="198" rx="6" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="62" y="569.0" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">④ 增量</text>
<text x="62" y="585.0" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">同步</text>
<line x1="200" y1="496" x2="478" y2="496" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="340.0" y="489" font-size="11.5" fill="#1e3a8a" text-anchor="middle">PSYNC &lt;replid&gt; &lt;offset+1&gt;</text>
<rect x="340" y="508" width="280" height="76" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="480" y="528" font-size="11.5" fill="#065f46" text-anchor="middle">replid 是自己的 replid，</text>
<text x="480" y="545" font-size="11.5" fill="#065f46" text-anchor="middle">或是 replid2 且 offset 没越界；</text>
<text x="480" y="562" font-size="11.5" fill="#065f46" text-anchor="middle">并且要的 offset 还在积压缓冲区里？</text>
<line x1="480" y1="604" x2="202" y2="604" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="340.0" y="598" font-size="11.5" fill="#065f46" text-anchor="middle" font-weight="bold">是：+CONTINUE，只发差额</text>
<line x1="480" y1="648" x2="202" y2="648" stroke="#4b5563" stroke-width="1.5" marker-end="url(#a-gray)"/>
<text x="340.0" y="642" font-size="11.5" fill="#b91c1c" text-anchor="middle" font-weight="bold">否：+FULLRESYNC，回到 ①</text>
<rect x="644" y="122" width="236" height="550" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="762" y="144" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">积压缓冲区（主库）</text>
<text x="660" y="172" font-size="10.5" fill="#6b7280" text-anchor="start">最早</text>
<text x="864" y="172" font-size="10.5" fill="#6b7280" text-anchor="end">最新，写满覆盖最早</text>
<rect x="660" y="180" width="204" height="32" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<line x1="694.0" y1="180" x2="694.0" y2="212" stroke="#bfdbfe" stroke-width="1"/>
<line x1="728.0" y1="180" x2="728.0" y2="212" stroke="#bfdbfe" stroke-width="1"/>
<line x1="762.0" y1="180" x2="762.0" y2="212" stroke="#bfdbfe" stroke-width="1"/>
<line x1="796.0" y1="180" x2="796.0" y2="212" stroke="#bfdbfe" stroke-width="1"/>
<line x1="830.0" y1="180" x2="830.0" y2="212" stroke="#bfdbfe" stroke-width="1"/>
<text x="660" y="230" font-size="10.5" fill="#1e3a8a" text-anchor="start">first_byte_offset</text>
<text x="864" y="246" font-size="10.5" fill="#1e3a8a" text-anchor="end">master_repl_offset</text>
<rect x="660" y="264" width="204" height="100" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="762" y="285" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">要的位置还在范围内</text>
<text x="762" y="306" font-size="11" fill="#4b5563" text-anchor="middle">例：范围 [1000, 2000]</text>
<text x="762" y="324" font-size="11" fill="#4b5563" text-anchor="middle">从库要 1501 起的数据</text>
<text x="762" y="348" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">→ 增量同步</text>
<rect x="660" y="376" width="204" height="100" rx="6" fill="#ffffff" stroke="#dc2626" stroke-width="1.2"/>
<text x="762" y="397" font-size="12" fill="#b91c1c" text-anchor="middle" font-weight="bold">要的数据已被覆盖</text>
<text x="762" y="418" font-size="11" fill="#4b5563" text-anchor="middle">例：范围 [1000, 2000]</text>
<text x="762" y="436" font-size="11" fill="#4b5563" text-anchor="middle">从库要 801 起的数据</text>
<text x="762" y="460" font-size="12" fill="#b91c1c" text-anchor="middle" font-weight="bold">→ 只能全量同步</text>
<rect x="660" y="488" width="204" height="168" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="762" y="509" font-size="12" fill="#1e3a8a" text-anchor="middle" font-weight="bold">7.0 起的实现</text>
<text x="762" y="532" font-size="11" fill="#4b5563" text-anchor="middle">复制流存在 replBufBlock 链表里</text>
<text x="762" y="551" font-size="11" fill="#4b5563" text-anchor="middle">积压缓冲区和各从库的</text>
<text x="762" y="570" font-size="11" fill="#4b5563" text-anchor="middle">输出缓冲区只引用、不复制</text>
<text x="762" y="589" font-size="11" fill="#4b5563" text-anchor="middle">按引用计数从表头释放</text>
<text x="762" y="608" font-size="11" fill="#4b5563" text-anchor="middle">从库没发完的块不释放，</text>
<text x="762" y="627" font-size="11" fill="#4b5563" text-anchor="middle">实际占用可超过配置值</text>
</svg>


|阶段|主库做什么|从库做什么|留下了什么|
|---|---|---|---|
|**① 握手与协商**|回复 PING；校验密码；记下从库的监听端口和能力；收到 `PSYNC ? -1` 后回 `+FULLRESYNC <replid> <offset>`|连上主库，依次发 PING、AUTH、`REPLCONF listening-port`、`REPLCONF capa eof capa psync2`，再发 `PSYNC ? -1`（第一次不知道主库的 replid，填 `?`；offset 填 -1）|从库记下主库的 replid 和当前 offset|
|**② 传 RDB**|fork 子进程生成 RDB（fork 和写时复制见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)）；这期间照常处理请求，新写命令进复制缓冲区|收 RDB；默认先存成临时文件，收完清空旧数据再加载|从库的数据等于主库在 fork 那一刻的快照|
|**③ 补发与传播**|把复制缓冲区里积下的写命令发给从库，此后每条写命令都经这条长连接实时传过去|重放这些命令；每秒发一次 `REPLCONF ACK <offset>` 报告复制进度|主从数据一致，进入命令传播|

几个细节：

- **为什么传 RDB 不传 AOF？** RDB 是紧凑的二进制快照，写盘、传输都比 AOF 少，从库加载也快。
- **多个从库同时要全量同步**：主库只做一次 bgsave，几个从库共用这份 RDB。
- **复制在主库一侧不阻塞**：生成和发送 RDB 由子进程和事件循环完成，主库照常服务。从库一侧在“清空旧数据、加载新 RDB”这段时间会阻塞，数据大时可达数秒；加载在主线程里做，4.0 起删除旧数据可以交给后台线程。

全量同步代价很高，除了第一次，其他场景都应避免：

|开销|发生在哪|例子|
|---|---|---|
|**fork**|主库，数据越大页表越大，fork 越慢；大 key 还会放大写时复制|《Redis 核心技术与实战》作者的案例：25GB 数据时 `latest_fork_usec` 接近秒级|
|**生成 RDB**|主库子进程的 CPU 和磁盘|磁盘慢时写盘再读出来发送，对主库压力大|
|**传输**|主从之间的带宽|千兆网卡理论上每秒约 100MB，6GB 的 RDB 至少要 60 秒|
|**清空和加载**|从库，加载期间阻塞；开了 AOF 的从库加载完还要立刻重写 AOF|《Redis开发与运维》作者的线上数据：6GB 左右的主节点，从库全量复制总耗时约 2 分钟|

全量同步常见两个失败点：一是 `repl-timeout`（默认 60 秒），从开始全量同步到 RDB 收完超过它，从库就放弃这次接收，上面 6GB 的例子在千兆网络下正好卡在 60 秒，大实例要调大；二是从库输出缓冲区溢出，RDB 生成和传输太久、写入流量又大，主库给这个从库积的命令超过 `client-output-buffer-limit replica` 的上限（默认 `256mb 64mb 60`，规则见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)），主库断开连接，从库重连后又从头全量同步，周而复始。

**无盘复制与无盘加载**：正常的全量同步要先在主库磁盘上生成 RDB 再读出来发送。**无盘复制**（diskless replication，2.8.18 起）让子进程直接把 RDB 写进网络连接，不经过磁盘；7.0 起 `repl-diskless-sync` 默认 `yes`。`repl-diskless-sync-delay`（默认 5 秒）让主库在第一个从库到来后等一会儿，好让后来的从库共用同一次传输；7.0 新增 `repl-diskless-sync-max-replicas`（默认 0，表示不按数量提前开始），凑够这么多从库就不再等。从库一侧的**无盘加载**由 `repl-diskless-load` 控制，6.0 引入，默认 `disabled`（先存盘再加载）；`on-empty-db` 只在本地没数据时边收边加载，`swapdb` 在内存里保留旧数据、边收边解析，失败还能回退，7.0 起 `swapdb` 期间从库继续用旧数据应答读请求。

8.x 的变化：

- **8.0 起**，全量同步时主库可以用单独的连接传 RDB，同时把复制流并行发给从库，由从库在加载 RDB 期间缓存复制流，加载完再应用；积压的压力从主库的输出缓冲区转到了从库。从库能缓存多少由 `replica-full-sync-buffer-limit` 决定，默认 0 表示沿用主库 `client-output-buffer-limit replica` 的硬上限（对应 8.0 `config.c` 里的隐藏配置 `repl-rdb-channel`，默认开）。
- **8.6、8.8 起**，无盘复制时不再压缩 RDB（8.6），也跳过 RDB 校验和（8.8）以省 CPU；8.6 的 `repl-diskless-load` 新增 `flushdb` 选项，加载前总是清空整个数据集；8.8 起复制连接交给 IO 线程处理。
- **8.10 起**，可以压缩复制流（`repl-compression`，zstd 级别 1～22，默认 0 即关闭），要求 `io-threads` 大于 1，且要用 `BUILD_COMPRESSION=yes` 编译。

### 1.3 复制积压缓冲区与增量同步

**主库把传给从库的每个字节都同时写进一块定长的复制积压缓冲区，并用 offset 给复制流编号；从库断线重连时报上自己的 offset，这个位置之后的数据还在缓冲区里就只补差额，已经被覆盖就只能全量。**

2.8 以前，命令传播时网络闪断一下，从库重连后就要重新全量同步。2.8 起有了**增量同步**（partial resynchronization，也叫部分重同步），只补断线期间缺的那段命令。它靠两样东西：

|名字|是什么|在哪看|例子|
|---|---|---|---|
|**master_repl_offset**|主库复制流的字节编号，每写进复制流 n 个字节就加 n，初值是 0（重启时可从 RDB 里恢复）|主库 `INFO replication`|主库已传播 1000 字节，值为 1000|
|**slave_repl_offset**|从库已经处理到的位置|从库 `INFO replication`；主库的 `slave0:...offset=` 是从库每秒用 `REPLCONF ACK` 报上来的|值为 990，说明还差 10 字节|
|**复制积压缓冲区**（replication backlog）|主库上一块定长缓冲区，保存最近传播出去的复制流，所有从库共用一块|`repl_backlog_size`、`repl_backlog_first_byte_offset`、`repl_backlog_histlen`|默认 1MB，存的是 offset 在 [first_byte_offset, first_byte_offset + histlen] 内的数据|

积压缓冲区的工作方式：

- **什么时候建、什么时候释放**：第一个从库连上来时创建；主库连续 `repl-backlog-ttl` 秒（默认 3600，0 表示永不释放）没有任何从库就释放它，同时换一个新的 replid。从库自己也有积压缓冲区，而且从不释放，因为它随时可能被提升为主库，要能接受别的从库的 `PSYNC`。积压缓冲区存在期间，哪怕暂时没有从库，主库的 offset 也照样按字节增长。
- **一直在写**：只要积压缓冲区存在，主库传播的每条写命令都同时写进去，不是只在断线时才写。写满了就覆盖最早的数据。
- **从库重连**：发 `PSYNC <replid> <offset+1>`，即“我要的下一个字节”。主库先比对 replid（规则见 1.4），再看这个 offset 是否落在 `[first_byte_offset, first_byte_offset + histlen]` 内：在，就回 `+CONTINUE`，只把这之后的数据发过去；不在（断线太久，要的数据已被覆盖），就回 `+FULLRESYNC` 重新全量。每个从库各自记自己的 offset，主库对每个从库分别判断。
- **心跳**：主库默认每 10 秒 PING 一次从库（`repl-ping-replica-period`）；从库每秒发 `REPLCONF ACK <offset>`，主库据此算出每个从库的 `lag`（距最近一次 ACK 的秒数，正常在 0～1），超过 `repl-timeout` 就认为连接断了。

**旧实现**：7.0 以前积压缓冲区是一个长度为 `repl-backlog-size` 的环形 `char` 数组，写到末尾回到开头覆盖；主库给每个从库另有一份输出缓冲区，同一段复制流在两处各存一份。

**7.0 起：积压缓冲区和所有从库的输出缓冲区共用一份数据。** 复制流写进一条全局链表 `server.repl_buffer_blocks`，每个节点是一个 `replBufBlock`（字段有 `refcount`、`id`、`repl_offset`、`size`、`used`、`buf[]`），积压缓冲区和各个从库都只持有“从哪个块的哪个位置开始”的引用；新数据追加在表尾，旧块从表头释放：

|设计|做法|效果|
|---|---|---|
|**块的大小**|至少 16KB，至多 `max(repl-backlog-size/16, 16KB)`|大缓冲区用大块，链表不会太长|
|**按引用计数释放**|每个块记有几个使用者从它开始读；只有表头块只剩积压缓冲区在引用、且积压缓冲区超过 `repl-backlog-size` 时才从表头释放，每次最多释放 64 块|从库还没发完的块不会被释放，所以积压缓冲区实际占用可能超过 `repl-backlog-size`|
|**快速定位**|每 64 个块在一棵基数树里记一个索引，`PSYNC` 时先查索引再顺链表找|增量同步只是让从库引用某个块，不再复制数据|
|**内存统计**|`INFO memory` 新增 `mem_total_replication_buffers`，`mem_clients_slaves` 的含义随之改变|N 个从库不再是 N 份复制流|

**积压缓冲区配多大？** 默认 1MB 对写入稍大的业务远远不够。按“断线多久还要能续上”来算：

```
repl-backlog-size ≥ 主库每秒写入复制流的字节数 × 预计最长断线秒数，再留一倍余量
```

例如高峰期每隔 1 秒取一次 `master_repl_offset`，差值约 2MB，想扛住 60 秒的网络中断，至少要 120MB，配 256MB。机房割接、网络分区这类中断常常是分钟级的，算的时候按分钟级估。设得太小，从库一断线就被迫全量同步，又把主库拖进 1.2 那一串开销里。

### 1.4 replid、PSYNC2 与切换后的增量同步

**4.0 的 PSYNC2 用 replid 标识“一段复制历史”：从库被提升为主库时，把旧主库的 replid 记成 replid2，其他从库拿旧 replid 来续传也能被接受，主从切换后不必全量同步。**

**旧做法（PSYNC1，2.8～3.2）**：`PSYNC` 带的是主库的 runid。runid 每次启动随机生成，主库一重启或者发生主从切换，runid 就变了，所有从库只能全量同步。

**PSYNC2（4.0 起）** 把“认人”改成“认历史”：

|字段|含义|什么时候变|
|---|---|---|
|**replid**|当前这段复制历史的 ID，40 位十六进制随机串|实例作为主库从头启动、从库被提升为主库、积压缓冲区被释放时换新的；从库握手后继承主库的 replid|
|**replid2**|上一段历史的 ID|从库被提升时，把旧主库的 replid 存进 replid2|
|**second_repl_offset**|replid2 有效到哪个 offset 为止|提升那一刻的 offset + 1|

主库收到 `PSYNC <id> <offset>` 时，接受续传要满足两条：`id` 等于自己的 replid；或者 `id` 等于 replid2 且 `offset` 不超过 second_repl_offset。再加上 1.3 的条件：offset 还在积压缓冲区里。replid 和 offset 合起来唯一标识一个数据集版本：A、B 两个实例 replid 相同、offset 分别是 1000 和 1023，说明 A 比 B 少 23 字节命令，补上就一样。

**为什么提升后必须换新的 replid？** 网络分区时旧主库可能还在当主库、还在接受写。新主库如果沿用旧 replid，就会出现“同一个 replid、同一个 offset、数据却不同”，这对编号就不再能唯一标识数据集了。

PSYNC2 带来的几种增量同步：

|场景|能不能增量同步|条件|
|---|---|---|
|**主从切换后，其他从库改连新主库**|能|新主库的积压缓冲区里还有它们要的数据|
|**从库重启**|能|用 `SHUTDOWN` 正常关机，复制 ID 和 offset 存进 RDB；从 AOF 重启的从库不行，可以关机前切成 RDB、重启后再开 AOF|
|**主库重启**|7.0 起能|主库正常关机、从 RDB 重启时，把文件里的复制 ID 记成 replid2，从库可以拿旧 ID 续传；7.0 以前一律全量|
|**级联的下层从库**|能|4.0 起所有下层从库收到的都是和顶层主库完全相同的复制流|

### 1.5 复制的状态机

**整个复制过程由从库上的一个状态变量 `repl_state` 驱动：初始化、建连接、握手、发 PSYNC、传 RDB、进入命令传播，每一步只在对应状态下做；主库只是被动应答，不需要状态机。**

```mermaid
stateDiagram-v2
    [*] --> NONE
    NONE --> CONNECT: REPLICAOF 记下主库地址
    CONNECT --> CONNECTING: replicationCron 每秒检查，发起 TCP 连接
    CONNECTING --> HANDSHAKE: 连接建立
    HANDSHAKE --> RECEIVE_PSYNC_REPLY: PING、AUTH、REPLCONF 端口和能力都已确认，发出 PSYNC
    RECEIVE_PSYNC_REPLY --> TRANSFER: +FULLRESYNC
    RECEIVE_PSYNC_REPLY --> CONNECTED: +CONTINUE
    TRANSFER --> CONNECTED: RDB 加载完成
    CONNECTED --> CONNECT: 连接断开，缓存主库信息后重连
```

几个要点：`REPLICAOF` 只记下主库地址；`replicationCron` 每 1000 毫秒执行一次，看到 `CONNECT` 就发起非阻塞连接，连不上就一直重试；握手时上报监听端口，因为从库连主库用的是临时端口，主库和哨兵要靠它知道从库真正的地址；上报的能力 `eof` 表示支持无盘复制的格式，`psync2` 表示支持 1.4 的续传规则；全量时由 `readSyncBulkPayload` 接收 RDB。

6.2 以前握手的每一步都有一对 SEND/RECEIVE 状态，6.2 起合并成一次 `SEND_HANDSHAKE` 连发，再逐个读回复。

**为什么只有从库需要状态机？** 复制由从库发起，从库要经历连接、握手、判断类型、收数据一连串状态变化；主库只是被动响应（生成 RDB、发数据），还可能同时对接多个进度不同的从库，给每个从库维护一份状态机既复杂又费资源。而且主库本身可能被切换掉，状态机放在主库上还得考虑它的冗余。

### 1.6 复制拓扑与运维

**一主多从时主库要给每个从库发一份数据，从库多就用级联分担；主库关持久化必须禁止它自动重启，否则会把所有从库一起清空；同一时间大量全量同步会形成复制风暴。**

|拓扑|做法|适合|代价|
|---|---|---|---|
|**一主一从**|一个从库做热备|故障转移、只在从库上开 AOF 以减轻主库负担|没有读扩展|
|**一主多从（星形）**|多个从库都直连主库|读多写少，把慢读命令放到某个从库|写入量大时主库要给每个从库各发一份，带宽和 CPU 跟着翻倍|
|**级联（树状）**|挑一个配置高的从库，让一部分从库改为复制它|从库多、全量同步频繁|切换逻辑更复杂；下层从库的延迟更大|

4.0 起，级联的下层从库收到的就是顶层主库的复制流（同一个 replid、同一套 offset），中间节点不再自己生成一份；在可写的中间从库上直接写入的数据只留在本地，不会往下传。

**主库关持久化的风险。** 有一种做法是主库不开持久化、只让从库开 AOF，以省掉主库落盘的开销。它有一个必须满足的前提：**主库宕机后禁止自动重启**。否则会这样丢数据：主库 A 关着持久化，从库 B、C 复制它 → A 崩溃，被进程守护工具自动拉起，因为没有持久化，以空数据集启动 → B、C 照常向 A 同步，把自己的数据也清空了。用了哨兵也一样危险：A 重启得够快，哨兵还没来得及判定故障，这个过程照样发生。所以主库和从库都开持久化；实在不能开的，关掉自动重启，并且在重启主库之前先在从库上执行 `REPLICAOF NO ONE` 断开复制。

**复制风暴**：短时间内大量从库对同一个主库、或者同一台机器上的多个主库发起全量同步，CPU、内存、带宽一起被耗尽，极端时主从连接断开、同步失败、再重来。

|场景|怎么发生|怎么避免|
|---|---|---|
|**单主库**|主库重启后，挂在它下面的从库同时要全量同步；RDB 可以共享，但同时给多个从库发 RDB 会吃满带宽|减少直连主库的从库数，用级联；无盘复制配合 `repl-diskless-sync-delay` 让多个从库共用一次传输|
|**单机器**|一台机器上部署了多个主库，机器故障或断网恢复后，大量从库同时对这台机器全量同步|主库分散到多台机器；主库所在机器出故障时先故障转移，避免它恢复后被密集全量同步|

`repl-disable-tcp-nodelay`（默认 `no`）在延迟和带宽之间取舍：`no` 时命令数据无论大小立刻发出，主从延迟小、带宽占得多，适合同机房；`yes` 时合并小包，发送间隔取决于内核（一般约 40 毫秒），适合跨机房、带宽紧张的场景。

### 1.7 读从库的坑

**读从库要接受四个问题：复制有延迟，从库可能返回已过期的数据（3.2 起已修），断线或全量同步时从库的数据是旧的，主从配置不一致会让数据或内存悄悄分叉。**

|坑|原因|对策|例子|
|---|---|---|---|
|**复制延迟**|复制是异步的，主库执行完就回复客户端，不等从库；网络慢或从库正在执行慢命令时，延迟更大|主从同机房；用外部程序定期算主库 `master_repl_offset` 与各从库 offset 的差，超过阈值（例如 10MB）就让客户端暂时不读这个从库，阈值要留足，免得所有从库都被摘掉；必须读到最新值的请求只读主库|刚写入主库的值，立刻去从库读可能读不到|
|**读到过期数据**|从库不主动删除过期 key，等主库删除（惰性或定期删除，见[《Redis持久化与内存管理》](2%20Redis持久化与内存管理)）后传来 `DEL`；主库没来得及删时 key 还留在从库上。3.2 以前从库读到这种 key 会直接返回|3.2 起从库按自己的时钟判断，读到逻辑上已过期的 key 返回空，但 key 仍要等主库的 `DEL` 才真正删除；7.0 以前还有一个坑：全量同步期间主库执行的 `EXPIRE` 要等同步完才发给从库，从库按收到的时间重新算过期点，过期时间被推后，7.0 起 TTL 一律按绝对毫秒时间戳复制|7.0 以前：9:00 主库执行 `EXPIRE k 60`，全量同步花了 2 分钟，从库 9:02 才执行，过期点变成 9:03|
|**断线或全量同步中**|`replica-serve-stale-data yes`（默认）时，从库在和主库断开、或者全量同步进行中，照常用手里的旧数据应答|不能容忍旧数据就设为 `no`：这两种时候从库对大多数命令回 `-MASTERDOWN` 错误（7.0 起 PING 也回这个错误）；它管不了正常复制时的延迟|主从断网 5 分钟，从库一直在返回 5 分钟前的数据|
|**配置不一致**|内存相关配置不同时，从库的数据或内存占用会和主库分叉|`maxmemory` 和编码阈值主从保持一致。5.0 起 `replica-ignore-maxmemory yes`（默认），从库不再按自己的 `maxmemory` 淘汰，但内存可能超过自己的上限，要监控|5.0 以前从库 `maxmemory` 比主库小，从库自己淘汰了数据，offset 却照常，只能手动全量修复|
|**可写从库**|在从库上写入的数据不会传给主库，主库同步来的修改又可能和它冲突|保持 `replica-read-only yes`；7.0 新增的 `EVAL_RO`、`SORT_RO` 这类只读命令能在只读从库上跑，不必为了跑脚本或排序开可写从库|客户端 A 改主库的 `counter:1001`，客户端 B 改从库的 `counter:1001`，同一个 key 两个值|
|**从库故障**|哨兵只对主库做故障转移，从库挂了只标主观下线|客户端自己维护可用从库列表，订阅从库变化的事件（见 2.5）及时摘除|连着坏从库的客户端一直报错|

`WAIT numreplicas timeout` 可以让客户端等到指定数量的从库确认收到这次写，降低丢写概率，但它不能把一组 Redis 变成强一致的系统：故障转移时已确认的写仍可能丢。

读写分离要改客户端（区分读写、按延迟和故障路由），成本不低：读压力上来时先把主库上的慢查询和持久化阻塞优化到位；既要扩读又要扩写和容量，就上 Cluster（第 3 章）。

## 2 哨兵与脑裂

**哨兵在主从复制之上做自动故障切换：单个哨兵 PING 超时就判主库主观下线，quorum 个哨兵同意才算客观下线，再用多数票选出一个 Leader 去挑从库、提升、通知；异步复制碰上假故障或网络分区会脑裂丢写，`min-replicas-*` 只能把丢写窗口压到几秒。**

### 2.1 哨兵做什么

**哨兵是运行在特殊模式下的 Redis 进程，负责监控、选主、通知，并充当客户端查询主库地址的配置中心；它不转发数据请求，至少部署三个、放在三台独立的机器上。**

|任务|做什么|需要决策吗|
|---|---|---|
|**监控**（Monitoring）|周期性给主库、从库、其他哨兵发命令，判断它们是否正常|要：主库到底挂没挂|
|**选主**（Automatic failover）|主库被判定下线后，挑一个从库提升为主库，让其他从库改为复制它|要：选哪个从库|
|**通知**（Notification）|通过 Pub/Sub 事件告诉客户端和运维程序新主库是谁、切换进行到哪一步|不要|
|**配置中心**（Configuration provider）|客户端启动时连哨兵，用 `SENTINEL GET-MASTER-ADDR-BY-NAME` 问当前主库地址|不要|

启动方式是 `redis-sentinel sentinel.conf` 或 `redis-server sentinel.conf --sentinel`，默认端口 26379，配置文件必须可写（哨兵把发现的从库、其他哨兵、切换结果、纪元都写回去）。配置只需写要监控的主库：

```
sentinel monitor mymaster 192.168.1.10 6379 2      # 主库名、地址、quorum
sentinel down-after-milliseconds mymaster 30000   # 示例值，也是源码默认值
sentinel failover-timeout mymaster 180000         # 默认 3 分钟
sentinel parallel-syncs mymaster 1                # 切换后同时改连新主库的从库数
```

从库和其他哨兵都不用配，靠下面三个周期任务自动发现：

|周期任务|周期|对象|作用|
|---|---|---|---|
|**INFO**|每 10 秒；对从库，在主库客观下线、正在切换或从库报告与主库断开时改为每秒|主库和从库|从主库的回复里拿到从库列表，新从库加入能立刻感知；从从库的回复里拿到优先级、复制 offset、与主库断开的时长|
|**hello**|每 2 秒|往主库、从库的 `__sentinel__:hello` 频道发布；对其他哨兵直接发送|宣告自己，发现监控同一主库的其他哨兵，交换各自看到的主库配置（见 2.5）|
|**PING**|每秒（`down-after-milliseconds` 小于 1 秒时按它）|主库、从库、其他哨兵|心跳，判断下线的主要依据|

**为什么至少三个？** 只部署两个哨兵时，选 Leader 要拿到 2 票，挂一个就永远切不了；如果允许一个哨兵单方面切换，网络分区时两边会各有一个主库，形成永久脑裂。三个哨兵分布在三台独立故障的机器（不同物理机或可用区）上，坏一个还能凑够多数。哨兵数量越多误判越少，但判下线、选 Leader 要的票也越多，切换更慢；常用三个或五个。所有哨兵的 `down-after-milliseconds` 要配成一样，否则它们对主库是否下线迟迟形成不了共识。

### 2.2 主观下线与客观下线

**单个哨兵在 `down-after-milliseconds` 内收不到有效回复，就判主库主观下线；再向其他哨兵询问，赞成的达到 quorum 个，才判客观下线并触发切换；客观下线只针对主库。**

|对比项|主观下线（SDOWN）|客观下线（ODOWN）|
|---|---|---|
|**谁判定**|单个哨兵自己|发起询问的哨兵汇总其他哨兵的意见|
|**条件**|整个 `down-after-milliseconds` 期间没收到有效回复；有效回复只有 `+PONG`、`-LOADING`、`-MASTERDOWN` 三种。另外，哨兵认为是主库、它却在 `INFO` 里自称从库，且超过 `down-after-milliseconds` 加两个 INFO 周期还没转换回来，也算|自己已判主观下线，加上近 5 秒内回复“已下线”的其他哨兵，总数不少于 quorum|
|**适用对象**|主库、从库、其他哨兵|只有主库；从库和哨兵只有主观下线，主观下线的从库不会被选为新主库|
|**后果**|发 `+sdown` 事件；对从库、哨兵到此为止|发 `+odown` 事件，开始故障转移|
|**例子**|`down-after-milliseconds 30000`，主库每 29 秒回一次 PONG 仍算正常；连续 30 秒没回就主观下线|3 个哨兵、quorum 2：哨兵 A 判主观下线，询问后 B 也说已下线，A 判客观下线|

询问用的命令是 `SENTINEL is-master-down-by-addr <主库IP> <端口> <当前纪元> *`，最后一个参数是 `*` 表示只问“你看它下线了吗”；回复是三个值：是否已下线（1 或 0）、Leader 的 runid（这里是 `*`）、Leader 所在的纪元。这条命令每秒最多问一次，某个哨兵的回复 5 秒没更新就作废，所以客观下线依赖近 5 秒内的意见。从主观到客观的升级不用强一致算法，只是在一段时间内收集到足够多的报告；但没到客观下线一定不会触发切换。

**误判从哪来？** 网络拥塞，或者主库自己忙（处理大 key、发生 swap、同机的其他程序抢光了 CPU），一时回不了 PING。调大 `down-after-milliseconds` 能减少误判，但主库真挂了也要等更久才发现，可用性下降。

**TILT 模式**：哨兵依赖系统时间。两次定时任务的间隔是负数或超过 2 秒（时钟被改、进程被挂起、机器太忙）时进入 TILT 模式，只收集信息、不判下线、不切换，正常 30 秒后退出。

**7.0 起**，`sentinel master-reboot-down-after-period <主库名> <毫秒>`（默认 0）处理主库重启后长时间加载的情况：默认情况下主库重启后回 `-LOADING` 算有效回复，哨兵不会切换；设了这个值，主库重启（`INFO` 里 run_id 变了）后在这段时间内还没恢复正常应答，也判主观下线。

### 2.3 哨兵 Leader 选举与 Raft 的异同

**主库被判客观下线后，发起故障转移的哨兵把纪元加 1、向其他哨兵拉票；每个哨兵每个纪元只投一票、先到先得，得票同时达到“全部哨兵过半”和 quorum 才当选 Leader；选不出来就等 2 倍 `failover-timeout` 再试。**

故障转移只需要一个哨兵来做，所以客观下线之后先选 Leader。过程：

1. **发起**：判出客观下线、当前没有在切换、距上次尝试已超过 2 倍 `failover-timeout`，哨兵就把自己的纪元加 1（`failover_epoch = ++current_epoch`），发 `+new-epoch`、`+try-failover` 事件，并把开始时间随机推后 0～1 秒。
2. **拉票**：再发 `SENTINEL is-master-down-by-addr`，最后一个参数换成自己的 runid，这就是请求“投我一票”。同一条命令既用来问下线、又用来拉票，区别只在最后一个参数。
3. **投票**：收到请求的哨兵先把自己的纪元更新到请求里的纪元，如果这个纪元里还没投过票，就投给请求者，否则回复它已经投过的那一位。投给别人之后，自己在 2 倍 `failover-timeout` 内不会再发起切换。发起者自己那一票在计票时补上：别人的票里已有得票最多的候选者就投它，否则投自己。
4. **计票**：得票最多者要同时满足 `票数 ≥ voters/2 + 1` 和 `票数 ≥ quorum`。voters 是这个主库所有已知的哨兵（包括已经失联的）加上自己，不是在线的哨兵数。
5. **超时**：10 秒（且不超过 `failover-timeout`）内没当选，发 `-failover-abort-not-elected` 放弃；下一次尝试要等 2 倍 `failover-timeout`，默认 180000 毫秒，也就是约 6 分钟后。当选则发 `+elected-leader`，进入选新主库。

**quorum 和多数是两道门槛**：quorum 决定能不能判客观下线，多数决定能不能真正切换。

|部署|能判客观下线吗|能切换吗|说明|
|---|---|---|---|
|**5 个哨兵，quorum 2，全部在线**|2 个同意即可|要 3 票|quorum 小于多数：对故障敏感，但仍要多数授权|
|**5 个哨兵，quorum 2，挂了 3 个**|剩 2 个，能|拿不到 3 票，不能|判了也白判|
|**5 个哨兵，quorum 3，挂了 2 个**|剩 3 个，能|3 票正好过半且不少于 quorum，能|quorum 设为哨兵数的一半加 1，哨兵数用奇数|

所以少数派分区里永远不会发生故障转移。

**为什么不会大家都投自己、永远选不出来？** 各哨兵的网络和负载不同，判出客观下线的时刻本来就有先后；而且哨兵每次执行定时任务后都把 `hz` 改成 10～19 之间的随机值，定时任务的间隔不断变化，再加上发起前随机推迟 0～1 秒，几个哨兵同时拉票的概率很小，通常是最先判出客观下线、最先拉票的哨兵当选。

哨兵选举借鉴了 Raft，但只借了投票规则：

|方面|Raft|哨兵|
|---|---|---|
|**什么时候选**|平时一直有 Leader，Follower 收不到心跳就转为 Candidate 竞选|平时各哨兵对等、没有 Leader；某个主库被判客观下线后，才为这一次切换选|
|**轮次**|term|纪元（epoch），每次发起故障转移加 1|
|**投票规则**|每个 term 只投一票、先到先得，还要求候选者的日志不旧于自己|每个纪元只投一票、先到先得，不比较谁的数据新|
|**当选门槛**|过半|过半且不少于 quorum|
|**避免同时竞选**|随机的选举超时|`hz` 随机化，加上发起前随机推迟 0～1 秒|
|**选不出来**|随机超时后进入下一个 term|放弃，等 2 倍 `failover-timeout` 再发起|
|**持久化**|currentTerm、votedFor 落盘|`current-epoch`、`leader-epoch` 写回 sentinel.conf，重启后不会在同一纪元重复投票|
|**当选之后**|持续发心跳、复制日志|只做完这一次切换；不广播“我当选了”，其他哨兵从 hello 消息里更新的配置纪元得知结果|

### 2.4 选新主库：筛选与打分

**Leader 先筛掉不健康和与主库断开太久的从库，再按 `replica-priority` 越小越好、复制 offset 越大越好、runid 越小越好依次比较，选出新主库后执行切换。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 620" width="900" height="620" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>哨兵故障转移</title>
<defs><marker id="a-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker><marker id="a-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="619" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" text-anchor="start" font-weight="bold">哨兵从发现故障到完成切换</text>
<text x="30" y="56" font-size="12" fill="#6b7280" text-anchor="start">例：3 个哨兵、quorum 2，down-after-milliseconds 30000，failover-timeout 180000（默认）</text>
<rect x="20" y="74" width="860" height="196" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="34" y="95" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">判定与选 Leader</text>
<rect x="36" y="108" width="250" height="146" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="161.0" y="130" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">主观下线 SDOWN</text>
<text x="161.0" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">单个哨兵自己判断</text>
<text x="161.0" y="171" font-size="11.5" fill="#4b5563" text-anchor="middle">30 秒内没收到有效回复</text>
<text x="161.0" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">（+PONG / -LOADING / -MASTERDOWN）</text>
<text x="161.0" y="209" font-size="11.5" fill="#4b5563" text-anchor="middle">主库、从库、哨兵都可能被判</text>
<text x="161.0" y="228" font-size="11.5" fill="#4b5563" text-anchor="middle">发 +sdown 事件</text>
<line x1="286" y1="181" x2="318" y2="181" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<rect x="320" y="108" width="250" height="146" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="445.0" y="130" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">客观下线 ODOWN</text>
<text x="445.0" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">只对主库</text>
<text x="445.0" y="171" font-size="11.5" fill="#4b5563" text-anchor="middle">is-master-down-by-addr 询问</text>
<text x="445.0" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">近 5 秒内 ≥ quorum 个哨兵</text>
<text x="445.0" y="209" font-size="11.5" fill="#4b5563" text-anchor="middle">（含自己）认为已下线</text>
<text x="445.0" y="228" font-size="11.5" fill="#4b5563" text-anchor="middle">发 +odown，准备切换</text>
<line x1="570" y1="181" x2="602" y2="181" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<rect x="604" y="108" width="260" height="146" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="734.0" y="130" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">选 Leader</text>
<text x="734.0" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">纪元 +1，同一命令带上自己的 runid 拉票</text>
<text x="734.0" y="171" font-size="11.5" fill="#4b5563" text-anchor="middle">每个纪元每个哨兵只投一票，先到先得</text>
<text x="734.0" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">票数 ≥ 全部哨兵/2+1 且 ≥ quorum</text>
<text x="734.0" y="209" font-size="11.5" fill="#4b5563" text-anchor="middle">10 秒内没当选就放弃，</text>
<text x="734.0" y="228" font-size="11.5" fill="#4b5563" text-anchor="middle">等 2×failover-timeout（约 6 分钟）重试</text>
<path d="M734,270 L734,290 L450,290 L450,306" fill="none" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<rect x="20" y="308" width="860" height="296" rx="8" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="34" y="329" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">Leader 选新主库并切换</text>
<rect x="36" y="342" width="270" height="248" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="171" y="364" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">① 筛掉</text>
<text x="171" y="390" font-size="11.5" fill="#4b5563" text-anchor="middle">已下线或与哨兵断开</text>
<text x="171" y="411" font-size="11.5" fill="#4b5563" text-anchor="middle">超过 5 秒不回 PING</text>
<text x="171" y="432" font-size="11.5" fill="#4b5563" text-anchor="middle">replica-priority 为 0</text>
<text x="171" y="453" font-size="11.5" fill="#4b5563" text-anchor="middle">INFO 太旧（5 秒或 30 秒）</text>
<text x="171" y="474" font-size="11.5" fill="#4b5563" text-anchor="middle">与主库断开超过</text>
<text x="171" y="495" font-size="11.5" fill="#4b5563" text-anchor="middle">down-after × 10 + 主库已 SDOWN 时长</text>
<rect x="48" y="518" width="246" height="60" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="171" y="539" font-size="11.5" fill="#92400e" text-anchor="middle">例：主库已 SDOWN 35 秒</text>
<text x="171" y="559" font-size="11.5" fill="#92400e" text-anchor="middle">断开超过 300+35=335 秒的被筛掉</text>
<line x1="306" y1="466" x2="330" y2="466" stroke="#4b5563" stroke-width="1.5" marker-end="url(#a-gray)"/>
<rect x="332" y="342" width="236" height="248" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="450" y="364" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">② 排序，取第一名</text>
<rect x="348" y="384" width="204" height="54" rx="6" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="450" y="406" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">1. 优先级</text>
<text x="450" y="426" font-size="11.5" fill="#4b5563" text-anchor="middle">replica-priority 越小越好</text>
<rect x="348" y="450" width="204" height="54" rx="6" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="450" y="472" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">2. 复制 offset</text>
<text x="450" y="492" font-size="11.5" fill="#4b5563" text-anchor="middle">越大越好，数据最新</text>
<rect x="348" y="516" width="204" height="54" rx="6" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="450" y="538" font-size="12" fill="#065f46" text-anchor="middle" font-weight="bold">3. runid</text>
<text x="450" y="558" font-size="11.5" fill="#4b5563" text-anchor="middle">字典序小的优先</text>
<line x1="568" y1="466" x2="592" y2="466" stroke="#4b5563" stroke-width="1.5" marker-end="url(#a-gray)"/>
<rect x="594" y="342" width="270" height="248" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="729" y="364" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">③ 执行切换</text>
<text x="612" y="392" font-size="11.5" fill="#065f46" text-anchor="start" font-weight="bold">提升</text>
<text x="650" y="392" font-size="11.5" fill="#4b5563" text-anchor="start">选中的从库执行 REPLICAOF NO ONE</text>
<text x="612" y="420" font-size="11.5" fill="#065f46" text-anchor="start" font-weight="bold">改连</text>
<text x="650" y="420" font-size="11.5" fill="#4b5563" text-anchor="start">其他从库 REPLICAOF 新主库，</text>
<text x="650" y="441" font-size="11.5" fill="#4b5563" text-anchor="start">每次 parallel-syncs 个（默认 1）</text>
<text x="612" y="469" font-size="11.5" fill="#065f46" text-anchor="start" font-weight="bold">通知</text>
<text x="650" y="469" font-size="11.5" fill="#4b5563" text-anchor="start">广播新配置，发 +switch-master</text>
<text x="612" y="497" font-size="11.5" fill="#065f46" text-anchor="start" font-weight="bold">收编</text>
<text x="650" y="497" font-size="11.5" fill="#4b5563" text-anchor="start">旧主库恢复后被改为新主库的从库</text>
<text x="729" y="530" font-size="11" fill="#6b7280" text-anchor="middle">《Redis开发与运维》的演示：</text>
<text x="729" y="548" font-size="11" fill="#6b7280" text-anchor="middle">down-after 30 秒，从 kill -9 主库</text>
<text x="729" y="566" font-size="11" fill="#6b7280" text-anchor="middle">到 +switch-master 约 33 秒</text>
</svg>


**筛选**：下面任何一条成立的从库都不参与比较。

|筛掉的从库|判断|为什么|
|---|---|---|
|**已下线或断开**|处于主观、客观下线，或者和哨兵的连接已断|连不上的不能当主库|
|**最近不响应**|超过 5 秒没有有效回复 PING|快要失联的不可靠|
|**优先级为 0**|`replica-priority 0`|管理员明确不让它当主库|
|**信息太旧**|最近一次 INFO 超过 5 秒（主库已主观下线时）或 30 秒（其他时候）|拿不到可信的 offset|
|**与主库断开太久**|从库报告的断开时长超过 `down-after-milliseconds × 10` 加上主库进入主观下线以来的时长|它的数据可能早就落后很多|

最后一条是看**断开时长**，不是数“断连了几次”。例如 `down-after-milliseconds` 是 30 秒，主库已经主观下线 35 秒，门槛就是 300 + 35 = 335 秒，和主库断开超过 335 秒的从库被排除。

**打分**：剩下的从库排序，第一名当选。

|顺序|比较什么|规则|
|---|---|---|
|**1**|`replica-priority`|越小越优先，默认 100；要偏向某个从库就把它调小，比如同机房的从库设 10、异地的设 100。优先级要在包括主库在内的所有实例上设置，因为主库以后也可能变成从库|
|**2**|复制 offset|越大越优先，说明它从主库收到的数据最多。主库已经挂了，比较的是各从库自己的 offset|
|**3**|runid|字典序更小的优先。这一条没有实际意义，只是让结果确定|

**切换的四步**：

|步骤|做什么|事件|
|---|---|---|
|**① 提升**|对选中的从库执行 `REPLICAOF NO ONE`（和 `CONFIG REWRITE` 一起放在一个事务里下发），等它在 `INFO` 里显示为主库|`+selected-slave`、`+failover-state-send-slaveof-noone`、`+promoted-slave`|
|**② 改连**|让其他从库执行 `REPLICAOF <新主库>`，同时进行的数量受 `parallel-syncs` 限制；改连的从库要和新主库同步，这段时间可能不可用，所以默认 1|`+failover-state-reconf-slaves`、`+slave-reconf-sent`、`+slave-reconf-done`|
|**③ 发布新配置**|切换完成，以新的配置纪元广播新主库地址|`+failover-end`、`+switch-master <主库名> <旧IP> <旧端口> <新IP> <新端口>`|
|**④ 收编旧主库**|旧主库恢复后，被命令改为复制新主库|`+convert-to-slave`|

成功的标准是从库收到 `REPLICAOF NO ONE` 并在 `INFO` 里变成主库，从这一刻起所有哨兵开始报告新配置，其余从库的改连可以慢慢完成。按默认配置，从主库宕机到切换完成，大部分时间花在等 `down-after-milliseconds`：《Redis开发与运维》的演示里 `down-after-milliseconds` 为 30 秒，从 `kill -9` 主库到 `+switch-master` 约 33 秒。

运维中要换掉主库时，在任一哨兵上执行 `SENTINEL FAILOVER <主库名>` 手动切换，它不征求其他哨兵同意，但同样会发布新配置；想让某个从库上位，可以先把其他从库的 `replica-priority` 临时设为 0，切完再改回来。

### 2.5 哨兵之间、哨兵与客户端怎样互相发现

**哨兵之间靠主库、从库上的 `__sentinel__:hello` 频道互相发现并交换主库配置，靠 INFO 发现从库；客户端订阅哨兵自己发布的事件频道，就能知道切换的进度和新主库地址。**

Pub/Sub 本身的机制见[《Redis数据结构与线程模型》](1%20Redis数据结构与线程模型)，哨兵在两处用到它：

|用途|谁发布|谁订阅|频道|内容|
|---|---|---|---|---|
|**哨兵互相发现**|每个哨兵每 2 秒向它监控的主库、从库发布|每个哨兵都订阅它监控的主库、从库的这个频道|`__sentinel__:hello`|8 个字段：哨兵自己的 IP、端口、runid、当前纪元，主库的名字、IP、端口、配置纪元|
|**通知客户端**|哨兵在本进程内发布|客户端连到**哨兵**上订阅，不是订阅主库|事件名就是频道名，如 `+sdown`、`+odown`、`+switch-master`；`PSUBSCRIBE *` 收全部|事件的参数，如 `switch-master` 带旧主库和新主库的地址|

hello 消息还承担**配置传播**：收到的主库配置纪元比本地新、地址又不同，就把本地记录切到新地址。没当上 Leader 的哨兵就是这样得知切换结果的，分区恢复后各哨兵也会收敛到纪元最大的那份配置，并据此把自称主库的旧主库改为从库。

**客户端怎么接入**：启动时连一组哨兵，问到主库地址后直连主库；再订阅 `+switch-master`，收到后改连新主库。哨兵只是配置中心，不是代理，数据请求不经过它。要读写分离时，客户端还得自己订阅从库变化的事件维护从库池：`+switch-master`（某个从库升主，少了一个从库）、`+convert-to-slave`（旧主库降为从库，多了一个）、`+sdown`（某个从库可能不可用）。

**新版本的变化**：

- **6.2 起**支持用主机名代替 IP（`resolve-hostnames`、`announce-hostnames`，默认都关）；哨兵自身可以用 ACL（`sentinel sentinel-user`、`sentinel sentinel-pass`）；新增 `SENTINEL CONFIG GET/SET` 在运行时改全局配置。
- **hello 消息不带认证、而且被信任**：能往 `__sentinel__:hello` 发布消息的用户可以伪造 hello，把哨兵引向攻击者的地址、触发虚假切换，所以不能给业务用户全频道权限；ACL 怎么收紧见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)。
- **8.12.2** 修了一个漏洞：hello 消息里的 run ID 或地址原样写进 sentinel.conf，构造过的值能往配置文件里注入内容，可能导致远程执行代码。

### 2.6 脑裂怎么丢数据

**脑裂是集群里同时有两个能接受写的主库：旧主库因为假故障或分区被换掉，却还在接收写，等它被降为从库、全量同步新主库时清空本地数据，这段时间写进去的数据就丢了；`min-replicas-*` 只拒绝写、不拒绝读，只能缩小这个窗口。**

切换时丢数据有两种来源，排查时先分清：

|来源|怎么发生|怎么判断|
|---|---|---|
|**异步复制没跟上**|主库回复了客户端、还没传给从库就挂了|新主库升主前的 `slave_repl_offset` 小于旧主库的 `master_repl_offset`|
|**脑裂**|主库没真挂，只是一时回不了心跳被换掉，恢复后仍有客户端往它写|两个 offset 一致，但客户端日志里切换期间还有请求发往旧主库|

**旧主库为什么会“假故障”？** 一是同机的其他程序临时占满资源，比如数据采集程序吃光了 CPU，主库回不了 PING，这个程序一停主库又恢复；二是主库自己卡住，比如处理大 key、发生 swap。还有一种是网络分区：旧主库和一部分客户端在一边，哨兵和从库在另一边。

**为什么会丢？** 切换完成后，哨兵让旧主库执行 `REPLICAOF <新主库>`。旧主库的复制历史和新主库已经分叉，只能全量同步，而全量同步的最后一步是清空本地数据、加载新主库的 RDB。整个 Redis + 哨兵是一个最终一致的系统，合并规则就是“最后一次故障转移获胜”，旧主库那边的数据被直接丢弃。

**`min-replicas-to-write` 和 `min-replicas-max-lag`**（2.8 起，5.0 前叫 `min-slaves-*`）：主库至少要有 N 个从库、且它们最近一次 ACK 距今不超过 T 秒，才接受写，否则写命令返回 `-NOREPLICAS` 错误。默认 `min-replicas-to-write 0`（关闭）、`min-replicas-max-lag 10`，两个都非 0 才生效。

|要点|说明|
|---|---|
|**只拒绝写**|读请求照常处理|
|**只缩小窗口**|它不保证 N 个从库真的收到了每一次写，只把丢写的暴露时间限制在大约 T 秒之内：有界的丢失好过无界的丢失|
|**最典型的生效场景**|网络分区把旧主库和从库隔开：旧主库收不到 ACK，T 秒后拒绝写，客户端最多往它写 T 秒|
|**拦不住的情况**|旧主库只是卡了一会儿、和从库的连接还在：它一恢复，积压的 ACK 很快就到，lag 回落到 T 以内，又开始接受写|
|**代价**|从库都挂了或都在维护时，主库也停止写；只有一个从库还设 N=1 时，换从库前要先加新的再下旧的，或者临时把它设为 0|

拦不住的那种情况，用一组时间线看（`down-after-milliseconds` 10 秒、`min-replicas-max-lag` 15 秒、`min-replicas-to-write 1`，切换要 5 秒，主库卡住 12 秒）：

|时刻|发生了什么|旧主库|新主库|
|---|---|---|---|
|**0 秒**|主库开始卡住（例如被同机程序抢光 CPU）|不响应|—|
|**10 秒**|超过 `down-after-milliseconds`，哨兵判客观下线，选 Leader、开始切换|不响应|—|
|**12 秒**|主库恢复。卡住 12 秒没超过 15 秒的 lag 限制，积压的 ACK 一到，条件满足|**接受写**|切换进行中|
|**15 秒**|切换完成，新主库开始接受写；旧主库在被降级前，两个主库同时可写|**接受写**|接受写|
|**稍后**|旧主库被改为新主库的从库，全量同步、清空本地数据|12 秒之后写进来的数据**丢失**|继续服务|

这组配置下仍会脑裂、仍会丢数据。把 `min-replicas-max-lag` 设得比 `down-after-milliseconds` 小一些，能多拦住一部分情况，但只要旧主库在切换完成前恢复，就总有几秒的窗口。

参数怎么设：从库有 K 个时，`min-replicas-to-write` 设为 K/2+1（K 为 1 就设 1），`min-replicas-max-lag` 设为十几秒（例如 10～20 秒）。这样一半以上从库都连续十几秒没有 ACK，才禁止主库写，既能挡住分区造成的长时间脑裂，又不会因为个别从库网络抖动就停写。同时消除假故障的诱因：主库所在机器不要混部抢 CPU 的程序，避免大 key 和 swap。

要彻底不丢已确认的写，需要同步复制加共识算法，Redis 不走这条路；从 CAP 看，它放弃强一致，选可用性和分区容忍，`min-replicas-*` 生效时则是主动放弃写可用性，免得数据分叉得更厉害。

## 3 Cluster 的数据分布与路由

**Cluster 把每个 key 用 CRC16 映射到 16384 个哈希槽之一，槽再分给各主节点；客户端在本地缓存槽位表、直接访问对应节点，表过时由节点回 MOVED 纠正，槽迁移途中由 ASK 临时引路；按槽分布能把数据量摊匀，却摊不开单个大 key 和热 key。**

### 3.1 为什么要分片

**主从复制和哨兵解决了冗余和自动切换，但每个从库都存着全量数据，写入和内存容量始终是一台主库的大小；数据再涨，就要把数据切开放到多组主从上，这就是 Cluster。**

|方案|解决了什么|没解决什么|例子|
|---|---|---|---|
|**主从复制**|数据冗余、读扩展|主库挂了要人工切换；写入和内存容量是单机的|一主两从，主库宕机后手动执行 `REPLICAOF NO ONE`|
|**哨兵**|在复制之上自动发现故障、切换、通知客户端|写入和容量仍是单机的：64GB 的主库配 5 个从库，总容量还是 64GB|三个哨兵监控一主两从，30 秒判主观下线后自动切换|
|**Cluster**|数据按槽分到多组主从，容量和写入随主节点数扩展；内置故障检测和切换，不需要哨兵|跨槽的多 key 操作；只能用 0 号库；单个大 key、热 key 仍压在一个节点上|三主三从，每个主节点负责约 5461 个槽|

**加内存不行吗？** 纵向扩展（scale up）最简单，但有两个上限：一是数据越大，RDB 和 AOF 重写时 fork 越慢，阻塞主线程越久，《Redis 核心技术与实战》作者的案例里，一台 32GB 机器存 25GB 数据，`INFO` 里 `latest_fork_usec` 接近秒级；二是硬件和成本，从 32GB 加到 64GB 容易，加到 1TB 就难了。横向扩展（scale out）把 25GB 分给 5 个实例，每个只存 5GB，fork 就不再是问题，实例数也没有硬件上限，代价是要解决两件事：数据怎么分到各实例上，客户端怎么知道要找的数据在哪个实例。

数据怎么分，常见的有几种：

|分区方式|做法|扩缩容时|例子|
|---|---|---|---|
|**节点取余**|`hash(key) % N`|N 一变几乎所有 key 都要换位置；只能靠预分区、翻倍扩容减少迁移|数据库分库分表预先分 1024 张表|
|**一致性哈希**|节点和 key 都映射到一个环上，key 归顺时针第一个节点|只影响相邻节点；但节点少时分布不均，要成倍增减节点才能保持均衡|常用于缓存的客户端分片|
|**范围分区**|按 key 的取值范围切|便于范围查询；但某个范围的数据可能特别多或特别热，容易倾斜|按用户 ID 段分片|
|**虚拟槽**|key 先映射到固定数量的槽，槽再分给节点|迁移以槽为单位，只改槽的归属，不重算 key|Redis Cluster 16384 个槽；Codis 1024 个槽|

### 3.2 16384 个槽与 CRC16

**槽号等于 `CRC16(key) mod 16384`，每个主节点负责一部分槽，每个节点都保存一张完整的“槽 → 节点”表；选 16384 是因为心跳里要带一张槽位图，16384 位正好 2KB，而集群不会超过约 1000 个主节点。**

```
HASH_SLOT = CRC16(key) mod 16384      # CRC16 用 XMODEM 变体，只用低 14 位，源码写作 & 16383
```

建集群时用 `redis-cli --cluster create <6 个节点地址> --cluster-replicas 1`，它把槽平均分给主节点：3 个主节点时分别负责 0～5460、5461～10922、10923～16383。也可以先用 `CLUSTER MEET` 把节点连起来，再用 `CLUSTER ADDSLOTS`（7.0 起还有 `CLUSTER ADDSLOTSRANGE`）手动指定，比如机器内存不一样时按内存分；手动分配必须把 16384 个槽全部分完，否则默认配置下集群不可用（见 4.3）。

```
            CRC16(key) mod 16384
  key  ─────────────────────────▶  槽 0 ～ 16383
                                     │  每个节点都有一份完整的槽表
         ┌───────────────────────────┼───────────────────────────┐
         ▼                           ▼                           ▼
   主节点 A：0～5460         主节点 B：5461～10922      主节点 C：10923～16383
     从节点 A1                  从节点 B1                  从节点 C1
```

`CLUSTER KEYSLOT <key>` 返回 key 的槽号。每个节点用一个 16384 位的位图记自己负责哪些槽，再用一个长度 16384 的数组 `slots[]` 记每个槽归哪个节点。

**为什么不用一张表直接记 key 在哪个实例？** key 的数量远多于槽，表本身就很占空间；实例增减、数据重新分布时要改大量表项，单线程改表很慢，多线程改又要加锁。用哈希把 key 打散到槽、只维护“槽 → 节点”这张小表，修改和存储开销都小得多。

**为什么是 16384 个槽？** Redis 作者 antirez 在 GitHub issue #2576 里给了两条理由：

- **心跳要带完整的槽配置**：节点每次 PING/PONG 都以位图的形式带上自己负责的全部槽，这样新配置可以幂等地覆盖旧配置。16384 个槽的位图是 2KB，65536 个槽就要 8KB，每条心跳多 6KB。
- **主节点不会超过约 1000 个**：受其他设计取舍限制，集群很难扩展到 1000 个以上主节点。16384 个槽在 1000 个主节点时每个还能分到 16 个左右，足够均衡；小集群里每个节点负责的槽占比很大，位图里置 1 的位很多，压缩不了，所以也不能靠压缩来用更多的槽。

**用了 Cluster 要接受的限制**：

|限制|说明|例子|
|---|---|---|
|**多 key 命令只能在同一个槽**|`MGET`、`MSET`、`SUNION`、事务、Lua 脚本涉及的 key 必须在同一个槽，否则报 `-CROSSSLOT`；用 hash tag 解决（3.3）|`MGET a b` 两个 key 不同槽就报错|
|**只有 0 号库**|不能 `SELECT`|单机按库号区分业务的做法要改成 key 前缀|
|**key 是最小粒度**|一个 Hash、List 再大也只能放在一个节点上|百万元素的 Hash 无法拆到多个节点，只能业务上拆 key|
|**复制只有一层**|从节点只能复制主节点，不能级联|单机时的树状复制拓扑用不了|

### 3.3 hash tag

**key 里有一对非空的 `{}` 时，只用花括号里的内容算槽，于是内容相同的 key 一定落在同一个槽、同一个节点上，多 key 命令、事务、Lua 就能用了；代价是用多了会让数据集中到少数槽。**

规则：找 key 里第一个 `{`，再找它之后的第一个 `}`；两者都存在、中间至少有一个字符时，只对中间这段算 CRC16，否则对整个 key 算。

|key|参与哈希的部分|说明|
|---|---|---|
|`{user1000}.following`|`user1000`|和 `{user1000}.followers` 落在同一个槽|
|`foo{}{bar}`|整个 key|第一个 `{` 后面紧跟 `}`，中间为空|
|`foo{{bar}}zap`|`{bar`|从第一个 `{` 到其后第一个 `}`|
|`foo{bar}{zap}`|`bar`|只看第一对|
|`{}` 开头的 key|整个 key|适合二进制 key，保证整体参与哈希|

```
> MGET user:10086:friends user:10086:videos
(error) CROSSSLOT Keys in request don't hash to the same slot
> MGET user:{10086}:friends user:{10086}:videos
1) ...
2) ...
```

hash tag 的用途：让 `MGET`/`MSET`、`SUNION` 这类多 key 命令不报 `CROSSSLOT`；让事务和多 key 的 Lua 脚本能在 Cluster 里跑；同一个槽一定在同一个节点，还能把一批命令用一个 Pipeline 发给一个节点。

hash tag 的风险是倾斜：大量 key 用同一个 tag，或者 tag 的取值很少（比如用日期、用类目这种只有几十个值的字段），数据和访问就会压在少数几个槽上（3.5）。只给确实要放在一起操作的 key 加 tag，tag 选离散度高的字段（如用户 ID）。

**8.0 起**，`KEYS`、`SCAN`、`SORT` 等接受 glob 模式的命令，如果模式里有能识别的 hash tag（tag 之前和花括号里都没有通配符或转义），就只扫这一个槽：`SCAN 0 MATCH {abc}*` 只扫 `abc` 对应的槽，`*{abc}`、`{a*c}` 仍要扫全部槽。

### 3.4 MOVED、ASK 与客户端的槽位表

**节点不代理请求：key 的槽不归自己就回 `-MOVED <槽> <地址>`，客户端改发过去并更新槽表；槽正在迁出、key 已经不在本地时回 `-ASK`，客户端先发 `ASKING` 再把这一条命令发给迁入节点，不更新槽表。**

客户端可以把命令发给任何节点。节点收到带 key 的命令（以及 `EXEC`）时，先算出槽，再看槽归谁、在不在迁移，可能的结果有这些：

|情况|节点的回复|客户端怎么办|
|---|---|---|
|**集群处于 fail 状态**|`-CLUSTERDOWN The cluster is down`|稍后重试；6.0 起开了 `cluster-allow-reads-when-down` 的节点仍可读（见 4.3）|
|**槽没有分配给任何节点**|`-CLUSTERDOWN Hash slot not served`|报错|
|**多个 key 不在同一个槽**|`-CROSSSLOT`|改用 hash tag 或拆成单 key 命令|
|**槽归别的节点**|`-MOVED 3999 127.0.0.1:6381`|改发到该地址，并更新本地槽表|
|**槽正在迁出，key 全都不在本地**|`-ASK 3999 127.0.0.1:6381`|向该地址先发 `ASKING`、再发这条命令；槽表不变|
|**槽在迁移中，多 key 命令部分 key 不在本地**|`-TRYAGAIN`|稍后重试；7.0 起迁出方也这样处理，以前回 ASK|
|**槽归自己，或 key 还在本地**|执行|—|

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 640" width="900" height="640" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>槽迁移与重定向</title>
<defs><marker id="a-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker><marker id="a-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="639" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" text-anchor="start" font-weight="bold">槽 300 从节点 A 迁到节点 B：迁移中靠 ASK，迁移后靠 MOVED</text>
<text x="30" y="56" font-size="12" fill="#6b7280" text-anchor="start">k1 还没迁、k2 已经迁到 B；客户端本地槽表起初记着“槽 300 → A”</text>
<rect x="25" y="74" width="210" height="50" rx="6" fill="#ffffff" stroke="#9ca3af" stroke-width="1.2"/>
<text x="130" y="95" font-size="13" fill="#1f2937" text-anchor="middle" font-weight="bold">客户端</text>
<text x="130" y="115" font-size="11" fill="#4b5563" text-anchor="middle">本地槽表：300 → A</text>
<rect x="345" y="74" width="210" height="50" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="450" y="95" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">节点 A（源）</text>
<text x="450" y="115" font-size="11" fill="#4b5563" text-anchor="middle">槽 300：MIGRATING → B</text>
<rect x="665" y="74" width="210" height="50" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="770" y="95" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">节点 B（目标）</text>
<text x="770" y="115" font-size="11" fill="#4b5563" text-anchor="middle">槽 300：IMPORTING ← A</text>
<rect x="20" y="136" width="860" height="280" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<rect x="20" y="428" width="860" height="184" rx="8" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<line x1="130" y1="124" x2="130" y2="412" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 4"/>
<line x1="130" y1="458" x2="130" y2="608" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 4"/>
<line x1="450" y1="124" x2="450" y2="412" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 4"/>
<line x1="450" y1="458" x2="450" y2="608" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 4"/>
<line x1="770" y1="124" x2="770" y2="412" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 4"/>
<line x1="770" y1="458" x2="770" y2="608" stroke="#9ca3af" stroke-width="1.2" stroke-dasharray="4 4"/>
<text x="34" y="156" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">迁移进行中</text>
<line x1="450" y1="180" x2="768" y2="180" stroke="#4b5563" stroke-width="1.5" marker-end="url(#a-gray)"/>
<text x="610.0" y="173" font-size="11.5" fill="#4b5563" text-anchor="middle">GETKEYSINSLOT 取一批 key → MIGRATE … KEYS</text>
<text x="610.0" y="196" font-size="11" fill="#b91c1c" text-anchor="middle">同步阻塞源节点；B 确认后 A 删除本地 key</text>
<line x1="130" y1="226" x2="448" y2="226" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="290.0" y="219" font-size="11.5" fill="#1e3a8a" text-anchor="middle">① GET k1</text>
<line x1="450" y1="250" x2="132" y2="250" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="290.0" y="244" font-size="11.5" fill="#1e3a8a" text-anchor="middle">k1 还在 A：直接返回值</text>
<line x1="130" y1="284" x2="448" y2="284" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="290.0" y="277" font-size="11.5" fill="#1e3a8a" text-anchor="middle">② GET k2</text>
<line x1="450" y1="308" x2="132" y2="308" stroke="#d97706" stroke-width="1.5" marker-end="url(#a-gray)"/>
<text x="290.0" y="302" font-size="11.5" fill="#92400e" text-anchor="middle" font-weight="bold">k2 不在本地：-ASK 300 B</text>
<line x1="130" y1="344" x2="768" y2="344" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="610.0" y="337" font-size="11.5" fill="#1e3a8a" text-anchor="middle">③ ASKING，紧接着 GET k2</text>
<line x1="770" y1="370" x2="132" y2="370" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="610.0" y="364" font-size="11.5" fill="#1e3a8a" text-anchor="middle">B 执行这一条（ASKING 只管下一条）</text>
<rect x="25" y="380" width="210" height="28" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="130" y="399" font-size="11.5" fill="#92400e" text-anchor="middle">槽表不变，下次仍先问 A</text>
<text x="34" y="448" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">迁移完成：CLUSTER SETSLOT 300 NODE B（先 B、再 A、再其他主节点）</text>
<line x1="130" y1="478" x2="448" y2="478" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="290.0" y="471" font-size="11.5" fill="#1e3a8a" text-anchor="middle">④ GET k1</text>
<line x1="450" y1="502" x2="132" y2="502" stroke="#d97706" stroke-width="1.5" marker-end="url(#a-gray)"/>
<text x="290.0" y="496" font-size="11.5" fill="#92400e" text-anchor="middle" font-weight="bold">-MOVED 300 B</text>
<rect x="25" y="512" width="210" height="46" rx="6" fill="#fef3c7" stroke="#d97706" stroke-width="1.2"/>
<text x="130" y="531" font-size="11.5" fill="#92400e" text-anchor="middle">重新拉取整张槽表</text>
<text x="130" y="549" font-size="11.5" fill="#92400e" text-anchor="middle">（CLUSTER SHARDS）</text>
<line x1="130" y1="584" x2="768" y2="584" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<text x="610.0" y="577" font-size="11.5" fill="#1e3a8a" text-anchor="middle">⑤ 之后槽 300 的请求直接发给 B</text>
</svg>


**MOVED 和 ASK 的区别**：

|对比项|MOVED|ASK|
|---|---|---|
|**含义**|这个槽已经永久归另一个节点|这个槽正在迁移，你要的 key 可能已经在迁入节点上|
|**客户端动作**|改发到新节点|先发 `ASKING`，再把这一条命令发到迁入节点|
|**更新槽表吗**|更新，以后这个槽都去新节点|不更新，下一条请求仍先发原节点|
|**为什么这样设计**|归属已确定，越早更新越省一次重定向|迁移随时在进行，下一个 key 可能还在原节点，必须让原节点先看|

`ASKING` 是一次性的：只对紧跟着的那一条命令有效。迁入节点只在收到 `ASKING` 后才处理还没正式归它的槽，否则用 MOVED 把客户端指回原节点。有 bug 的客户端提前更新了槽表也无妨，它不会发 `ASKING`，迁入节点会把它指回去。

**客户端的槽位表**：只会靠 MOVED 跳转的客户端每条命令都可能多一次往返，正经的集群客户端（smart client）会在本地缓存“槽 → 节点”映射：

1. 启动时连任意一个节点，取完整的槽布局。7.0 起用 `CLUSTER SHARDS`，`CLUSTER SLOTS` 已标为废弃。
2. 每条命令先在本地算槽、查表，直接发给对应节点，稳定时没有任何重定向。
3. 收到 MOVED 时重取整张表，而不是只改一个槽：一次故障转移会让一个节点的所有槽一起换主人。
4. 连接出错时换节点重试、刷新拓扑；要限制刷新频率，否则节点宕机期间每个请求都去拉拓扑，会把正常节点也拖慢。

7.0 起 MOVED、ASK 返回的地址可以是主机名（`cluster-announce-hostname` 配合 `cluster-preferred-endpoint-type hostname`），也可以是空地址（如 `-MOVED 3999 :6380`），表示客户端沿用当前的地址、换成给出的端口。`redis-cli -c` 会自动跟随重定向，适合手工测试。

事务也按槽检查：`MULTI` 之后排队的命令里只要有一条需要重定向，或者 key 不在同一个槽、槽正在迁移，`EXEC` 时整个事务被放弃。Cluster 不支持跨节点事务。

从节点默认不处理读请求，会把客户端 MOVED 回主节点；客户端在连接上执行 `READONLY` 后，从节点才处理属于它主节点的槽的读命令。`READONLY` 是连接级别的，每个新连接都要发；在 Cluster 里 `replica-read-only` 不起这个作用。

### 3.5 数据倾斜：数据量倾斜与访问量倾斜

**倾斜分两种：数据量倾斜是某个节点存得特别多，原因是大 key、槽分配不均、hash tag 用得太集中、编码配置不一致，靠拆 key 和迁槽解决；访问量倾斜是某个节点上有热点 key，迁槽没用，只读的热点靠多副本分散，读写都热的只能加资源。**

保存了大量数据或热点数据的节点处理压力大、变慢，甚至内存耗尽而崩溃，整个集群的能力被这一个节点拖住。

|类型|原因|怎么发现|对策|例子|
|---|---|---|---|---|
|**数据量倾斜**|**大 key**：一个集合有几十万、上百万个元素，整个 key 只能在一个节点上|`redis-cli --bigkeys` 等（大 key 的发现见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)）|业务上拆成多个小 key，让它们散到不同的槽|存 100 万用户信息的 Hash 按用户 ID 范围拆成 10 个，每个 10 万|
|**数据量倾斜**|**槽分配不均**：手动分槽时给某个节点分了太多槽|`redis-cli --cluster info` 看每个节点的 key 数和槽数|按规范均分；已经不均的用 `redis-cli --cluster rebalance` 或 `reshard` 迁槽|给配置高的实例多分了槽，结果大量数据正好落在它的槽上|
|**数据量倾斜**|**hash tag 太集中**：大量 key 用同一个或少数几个 tag|`CLUSTER COUNTKEYSINSLOT` 找 key 特别多的槽，再用 `CLUSTER GETKEYSINSLOT` 看是哪些 key|tag 换成离散度高的字段；事务和范围查询改到客户端做，也不要用 tag 把大量数据绑在一起|所有会话 key 都带 `{session}`，全落在一个槽|
|**数据量倾斜**|**编码配置不一致**：各节点的 `hash-max-listpack-*`、`set-max-intset-entries` 等不同，同样的数据内存差几倍|对比各节点配置和 `used_memory`|所有节点用同一份配置|—|
|**访问量倾斜**|**热点 key**：数据量差不多，但某个节点上有被频繁访问的 key|热 key 怎么找见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)|见下面的四种办法|突然走红的热搜词条的详情页|

热点只有一两个 key，它所在的槽只能由一个主节点负责，重新分槽解决不了。办法有四种：

|办法|做法|适用|代价|
|---|---|---|---|
|**多副本**|把热点数据复制成 N 份，key 带上不同的后缀（`:copy:1`～`:copy:N`），让各副本落到不同节点；读时随机或按客户端标识取一份，写时更新全部副本|只读或几乎只读的热点|写放大 N 倍，副本之间短暂不一致；副本 key **不能**带 hash tag，否则又落回同一个槽|
|**客户端本地缓存**|在应用进程里缓存热点数据，命中就不访问 Redis|一致性要求不高的读热点|要处理失效，可配合 6.0 起的客户端缓存（Tracking，见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)）|
|**读从节点**|对热点所在分片的从节点发 `READONLY` 后分担读|能接受复制延迟的读|只多出几个副本的能力，从节点越多复制越重|
|**单独给热点一台节点**|把热点 key 所在的槽迁到一台空闲或配置更高的节点|读写都热、无法复制的热点|热点只有一个槽时也只能用一台机器的能力|

读写都热的数据不适合多副本（要保证副本一致，开销很大），只能给节点加资源，或者在业务上把一个 key 拆成几个（比如把一个计数拆成几段分别累加）。另外，建集群时尽量用配置相同的实例，避免因为资源不均而给不同实例分不同数量的槽。

**8.2 起**有 `CLUSTER SLOT-STATS`，按槽统计 key 数、CPU 时间和网络 IO，可以直接看出哪些槽偏重；8.6 起用 `cluster-slot-stats-enabled` 控制要采集哪些统计。

### 3.6 和 Codis 的对比

**Codis 是 Redis Cluster 成熟之前流行的代理式集群方案，靠 proxy 兼容普通客户端、支持异步迁移，但它基于 Redis 3.2，已多年没有维护，新项目用 Redis Cluster。**

|对比项|Codis|Redis Cluster|
|---|---|---|
|**架构**|codis proxy 转发请求，codis server（改过的 Redis）存数据，ZooKeeper（或 etcd、本地文件）存元数据，dashboard 管理|节点之间对等，没有中心组件，节点自己存数据、维护集群状态|
|**槽**|1024 个，CRC32 取模|16384 个，CRC16 取模|
|**路由表**|dashboard 分配，存进 ZooKeeper，下发给 proxy 缓存|节点之间用 Gossip 传播，客户端各自缓存|
|**客户端**|proxy 说 RESP 协议，单机客户端直接能用|要用支持 MOVED、ASK 的集群客户端|
|**数据迁移**|异步迁移：发出数据就继续处理请求，大 key 拆成逐个元素的命令迁移，并给迁移中的 key 设临时过期时间保证原子性|逐 key `MIGRATE`，同步阻塞；8.4 起有原子槽迁移（4.2）|
|**高可用**|每个 server group 是一主多从，靠哨兵切换；proxy 无状态，坏了重启|内置故障检测和从节点选举|
|**新命令**|基于 Redis 3.2.x，不支持之后的新命令和数据类型，部分老命令（如 `BLPOP`、`MULTI`/`EXEC`）也不支持|跟随 Redis 版本|
|**维护状态**|最后一个发布是 3.2.2（2018-01-29），代码仓库最后一次提交在 2018-11-04|持续演进|

## 4 Cluster 的通信、伸缩与故障转移

**节点之间用 Gossip 协议在集群总线上交换 PING/PONG，每条消息都带 2KB 的槽位图和约十分之一节点的状态，所以规模上限约 1000 个节点；扩缩容就是搬槽，逐 key 的 `MIGRATE` 同步阻塞，8.4 起可以原子迁槽；主节点被多数主节点判定 FAIL 后，它的从节点按数据新旧排队竞选，拿到多数主节点的票就接管槽。**

### 4.1 集群总线与 Gossip

**每个节点每秒随机 PING 几个节点，并保证对超过 `cluster-node-timeout` 一半没联系的节点立刻补发；每条消息带固定的 2256 字节消息头（其中槽位图 2048 字节）和若干个 104 字节的 gossip 项，集群越大，单条消息越大、需要补发的节点越多，这是规模上限约 1000 个节点的原因。**

集群状态可以集中存在 ZooKeeper、etcd 这类系统里（Codis 的做法），也可以每个节点各存一份、用 **Gossip**（流言）协议互相传播；Redis Cluster 选后者，没有额外组件和单点，代价是传播有延迟、通信开销随规模增长。

节点之间的通信走单独的**集群总线**（cluster bus），用二进制协议，端口默认是数据端口加 10000（6379 对应 16379），7.0 起可以用 `cluster-port` 指定。节点之间两两长期保持连接（全网状），防火墙要对其他节点放开总线端口，对客户端和其他节点放开数据端口（key 迁移走数据端口）。

|消息|作用|例子|
|---|---|---|
|**MEET**|让接收者加入当前集群|`CLUSTER MEET 127.0.0.1 6385` 把新节点拉进来|
|**PING / PONG**|检测在线、交换状态，最频繁；PONG 也可以主动向全集群广播，宣告自己的新状态|故障转移后新主节点广播 PONG|
|**FAIL**|宣布某节点已被判定 FAIL，接收者立刻照此标记|见 4.3|
|**FAILOVER_AUTH_REQUEST / ACK**|从节点请求投票、主节点投票|见 4.4|
|**UPDATE**|发现对方的槽配置过时，发新配置强制它更新|旧主节点重新加入时收到|
|**其他**|MFSTART（手动故障转移）、PUBLISH 和 7.0 起的 PUBLISHSHARD（Pub/Sub）、MODULE（模块）|—|

**一条 PING 有多大？** 消息头 `clusterMsg` 带发送者的节点 ID、纪元、复制 offset、标志、端口，以及一张 16384 位的槽位图；消息体是若干个 `clusterMsgDataGossip`，每项是一个已知节点的 ID、IP、端口、最近一次 PING 和 PONG 的时间、标志。

|部分|大小|带几份|
|---|---|---|
|**消息头**|2256 字节，其中槽位图 2048 字节|1 份|
|**gossip 项**|104 字节|随机挑 `max(3, N/10)` 个节点，且不超过 N−2；再追加所有处于 PFAIL 状态的节点，加快故障判定|
|**7.0 起的扩展**|按需|主机名、分片 ID 等|

不计 PFAIL 节点和扩展，10 个节点时一条 PING 约 2256 + 3×104 ≈ 2.5KB，100 个节点约 3.2KB，1000 个节点约 2256 + 100×104 ≈ 12.6KB。

**多久发一次？** `clusterCron` 每 100 毫秒执行一次：

- **每秒一次随机 PING**：每执行 10 次，随机挑 5 个节点，跳过已有未回复 PING 的，从中挑最久没回过 PONG 的那个发 PING。这部分每个节点每秒固定 1 条，与集群规模无关。
- **超时补发**：每次都检查所有节点，对没有未回复 PING、且最近一次 PONG 已超过 `cluster-node-timeout` 一半的节点立刻发 PING。随机挑选可能长期漏掉某些节点，这条规则保证每个节点至少每半个超时周期被问一次。
- **断开重连**：PING 发出超过 `cluster-node-timeout` 一半还没回复、期间也没收到任何数据，就断开连接等下一轮重连，免得只是连接坏了就被误判；超过 `cluster-node-timeout` 没回复，标记 PFAIL（4.3）。

补发规则意味着每个节点大约每 `cluster-node-timeout/2` 要对其余每个节点 PING 一次。官方规范的例子：100 个节点、超时 60 秒，每个节点每 30 秒要 PING 99 个节点，约每秒 3.3 条，全集群每秒约 330 条。按同样的规则粗算默认 15 秒、1000 个节点：每个节点每秒约 999 / 7.5 ≈ 133 条 PING，每条约 12.6KB，单向就是每秒 1.6MB 左右，再加上同样多的 PONG。集群越大，消息既更大又更多，这部分带宽会挤占正常请求。所以官方的设计目标是线性扩展到约 1000 个节点（槽数决定的理论上限是 16384 个主节点）。

|规模控制的手段|做法|代价|
|---|---|---|
|**调大 `cluster-node-timeout`**|默认 15000 毫秒。《Redis开发与运维》作者的例子：200 个节点部署在 20 台机器上，默认 15 秒时 Gossip 带宽约 25Mb，调到 20 秒降到 15Mb 以下|故障发现和切换变慢；设得太小，网络稍有抖动就误判，而且故障报告的有效期是它的 2 倍，太小会导致报告还没凑够就过期（4.3）|
|**拆集群**|按业务拆成多套集群；《Redis开发与运维》作者维护的推荐系统用了 5 个集群，每个控制在 100 个节点以内|多套集群要分别运维|
|**均匀部署**|节点分散到更多机器上，每台机器的节点数均匀|机器更多|

**Cluster 里的 Pub/Sub**：普通的 `PUBLISH` 会经集群总线广播给所有节点，每条消息在全集群传一遍，频繁使用时很费带宽。**7.0 起**有分片 Pub/Sub：`SPUBLISH`、`SSUBSCRIBE` 的频道按和 key 相同的算法分配到槽，消息只在这个槽所在的分片（主节点和它的从节点）里传播，客户端连该分片的任一节点订阅；`cluster-allow-pubsubshard-when-down`（默认 `yes`）让集群 fail 时只要本分片可用就仍能收发。

### 4.2 扩缩容：槽和数据怎么搬

**扩容和缩容都是把槽从一个节点搬到另一个：先在两边打上迁入、迁出标记，再逐批把 key 用 `MIGRATE` 搬过去，最后通知所有主节点槽已易主；`MIGRATE` 是同步的，迁移期间源节点会一批批地阻塞，8.4 起的原子槽迁移把阻塞集中到最后一次短暂停写。**

**扩容**：启动一个开了 `cluster-enabled` 的空节点，用 `redis-cli --cluster add-node <新节点> <任一现有节点>` 加进集群。它实际只发一条 `CLUSTER MEET`，但会先检查新节点是空的、不认识别的节点；手动对属于别的集群的节点执行 `CLUSTER MEET` 会把两个集群合并，所以总用 `redis-cli --cluster` 操作。新主节点没有槽、不参与故障转移投票，接着用 `reshard` 给它迁槽，或者用 `CLUSTER REPLICATE <主节点ID>` 让它当从节点（集群模式下不能用 `REPLICAOF`）。5.0 起这些功能从 Ruby 写的 `redis-trib.rb` 移进了 `redis-cli --cluster`。

**一个槽的迁移流程**（把槽 300 从节点 A 迁到节点 B）：

|步骤|在哪执行|命令|作用|
|---|---|---|---|
|**①**|目标 B|`CLUSTER SETSLOT 300 IMPORTING <A的ID>`|B 准备迁入：只在客户端先发 `ASKING` 时处理这个槽的请求|
|**②**|源 A|`CLUSTER SETSLOT 300 MIGRATING <B的ID>`|A 准备迁出：key 还在本地就照常处理，不在就回 ASK|
|**③**|源 A|`CLUSTER GETKEYSINSLOT 300 100`|取一批属于这个槽的 key|
|**④**|源 A|`MIGRATE <B的IP> <端口> "" 0 5000 KEYS k1 k2 ...`|把这批 key 序列化后以 `RESTORE-ASKING` 发给 B，B 确认后 A 删除本地 key；`KEYS` 批量参数 3.0.6 起才有|
|**⑤**|—|重复 ③④|直到槽里没有 key|
|**⑥**|先 B、再 A、再其他所有主节点|`CLUSTER SETSLOT 300 NODE <B的ID>`|清掉迁移标记，槽正式归 B；B 不经投票直接把自己的 configEpoch 加大，让新归属在 Gossip 里胜出|

迁移期间集群照常读写：已迁走的 key 由 A 回 ASK 引到 B，还没迁的由 A 自己处理，外界看来每个 key 在任一时刻要么在 A、要么在 B。`redis-cli --cluster reshard` 内部对每个槽走的就是这套流程，`--cluster-pipeline`（默认 10）控制每批几个 key，`--cluster-timeout` 控制每次 `MIGRATE` 的超时。

**迁移会阻塞吗？** 会。`MIGRATE` 用同步写（按 64KB 一块）把数据发给目标，再同步读每个 key 的回复，这期间源节点不能处理别的请求；目标节点执行 `RESTORE-ASKING` 反序列化也在主线程里。一批 key 越多、单个 key 越大，阻塞越久。大 key 会明显拖慢迁移，甚至让 `MIGRATE` 超时失败（大 key 的危害和拆法见[《Redis缓存实践与性能优化》](4%20Redis缓存实践与性能优化)）。所以迁移要放在低峰期，控制每批的数量。

**缩容**：

1. 要下线的节点如果负责槽，先把槽迁给其他节点（`reshard` 一次只能指定一个目标，分几次迁）。
2. 用 `redis-cli --cluster del-node <任一节点> <要下线的节点ID>`：它对其他每个节点发 `CLUSTER FORGET`，把下线节点放进禁用列表 60 秒，不再和它交换 Gossip。手动 `FORGET` 必须在 60 秒内让所有节点都执行，否则过期后又会被 Gossip 介绍回来。
3. 主从都要下线时，先下从节点、再下主节点，免得从节点被改挂到别的主节点、引发不必要的全量同步。

6.2 起有 `cluster-allow-replica-migration`（默认 `yes`），它同时管两种自动迁移：交出最后一个槽的空主节点自动变成新主人的从节点，以及 4.4 讲的从节点迁移；设为 `no` 两种都关。

**8.4 起：原子槽迁移。** `CLUSTER MIGRATION IMPORT <起始槽> <结束槽> ...` 在目标节点上发起，按槽范围整体迁移，不再逐 key 执行 `MIGRATE`：

|阶段|做什么|
|---|---|
|**快照**|源节点 fork 子进程，给这些槽做快照，经单独的通道发给目标节点|
|**增量**|迁移期间源节点上这些槽的新写入，像复制流一样持续转发给目标；槽的归属到交接时才切换，此前请求照常由源节点处理|
|**交接**|目标节点和源节点的差距小于 `cluster-slot-migration-handoff-max-lag-bytes`（默认 1MB）时，源节点暂停**整个节点**的写命令，等转发流排空；目标节点接管槽、加大 configEpoch 并广播，源节点收到新配置后恢复写。暂停超过 `cluster-slot-migration-write-pause-timeout`（默认 10000 毫秒）任务失败|
|**清理**|源节点在后台删掉已迁走的 key|

`CLUSTER MIGRATION CANCEL`、`CLUSTER MIGRATION STATUS` 用来取消和查看任务，传统的 `SETSLOT` 加 `MIGRATE` 方式仍然保留。**8.10 起**，`redis-cli --cluster reshard` 和 `rebalance` 改用服务端的原子槽迁移；**8.12 起** `CLUSTER MIGRATION STATUS` 分别报告快照和增量两个阶段的进度，并修复了目标节点拒绝命令（例如因 `min-replicas-to-write` 返回 `-NOREPLICAS`）时会丢 key 的问题。

和逐 key 迁移相比，原子槽迁移期间槽一直归源节点，客户端不会收到 ASK、TRYAGAIN；阻塞集中在 fork 和交接时的短暂停写；任务失败或取消时槽仍完整地留在源节点，不会像逐 key 迁移那样停在半迁移状态、要靠 `redis-cli --cluster fix` 收拾。

### 4.3 故障发现：PFAIL 到 FAIL

**一个节点 PING 另一个节点超过 `cluster-node-timeout` 没回复，就把它标为 PFAIL；PFAIL 随 gossip 传开，某个节点在 2 倍超时内收集到多数持槽主节点的报告，就把它标为 FAIL 并广播，触发故障转移。**

|对比项|PFAIL（疑似下线）|FAIL（已下线）|
|---|---|---|
|**谁判定**|单个节点，主从节点都可以标记任何节点|收集到足够报告的节点，标记后广播 FAIL 消息，收到的节点立刻照此标记|
|**条件**|对它的 PING 发出超过 `cluster-node-timeout` 没回复|`needed_quorum = 持槽主节点数 / 2 + 1`：近 2 倍 `cluster-node-timeout` 内报告它 PFAIL 或 FAIL 的**主节点**数（自己是主节点再算上自己）达到这个数|
|**传播**|写进 gossip 项的标志里，每条 PING 都追加全部 PFAIL 节点|FAIL 消息只带故障节点 ID|
|**后果**|只是一条报告|故障节点的从节点开始竞选（4.4）|

几个设计取舍：只认持槽主节点的报告，从节点的不计；要过半，所以被隔开的少数派凑不够报告，不能在自己那边完成故障转移；报告超过 2 倍 `cluster-node-timeout` 就作废，反过来 `cluster-node-timeout` 设得太小，报告还没凑够就过期了。这种“同意”是弱的：各节点的看法在不同时刻收集，FAIL 消息也不保证送达所有节点，真正保证安全的是 4.4 的投票。

FAIL 标记在节点恢复可达后，只在三种情况下清除：它是从节点；它是不负责任何槽的主节点；它是主节点，但过了很久（N 倍 `cluster-node-timeout`）都没有从节点被提升。

**集群什么时候整体不可用？**

|配置|默认|作用|
|---|---|---|
|**少数派自动停写**|—|节点连不上多数主节点超过 `cluster-node-timeout`，就把自己的集群状态标为 fail 并停止服务；分区恢复后还会再等一会儿，确认配置后才恢复。所以少数派一侧最多在 `cluster-node-timeout` 内还在接受写，这就是它的丢写窗口上限|
|**`cluster-require-full-coverage`**|`yes`|有任何一个槽没有可用的节点负责，整个集群拒绝服务，返回 `-CLUSTERDOWN`；设为 `no` 时只影响那些槽，其他槽照常服务。一个主节点从故障到切换完成要十几秒（4.4），在此期间默认整个集群不可用；改成 `no` 能让其他槽照常服务，代价是客户端要处理部分请求失败|
|**`cluster-allow-reads-when-down`**（6.0 起）|`no`|集群 fail 时节点停止一切服务；设为 `yes` 时仍允许读，写回 `-CLUSTERDOWN ... only accepts read commands`|

Cluster 的写丢失和哨兵一样有两种：主节点回复了客户端、还没传给从节点就挂了，从节点被提升后这条写就没了；分区时少数派一侧的主节点在被换掉之前还接受了一段时间的写，最长约 `cluster-node-timeout`。

部署时，故障主节点本身也算在票数的分母里：3 主 3 从里有 2 个主节点在同一台机器上，这台机器宕机后只剩 1 个主节点能投票，凑不够 3/2+1 = 2 票，故障发现和转移都会失败。所以主节点至少分布在 3 台物理机上，主从也不要放在同一台机器或机架上。

### 4.4 从节点选举与 configEpoch

**主节点被判 FAIL 后，它的从节点先查自己的数据够不够新，再按复制进度排队等待：等 500 毫秒加随机 0～500 毫秒，再按排名每名多等 1 秒；到点后把纪元加 1 向所有主节点拉票，持槽主节点每个纪元只投一票，过半当选，用新的 configEpoch 接管槽。**

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 600" width="900" height="600" font-family="-apple-system, 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', 'Noto Sans CJK SC', sans-serif">
<title>Cluster故障转移</title>
<defs><marker id="a-gray" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#4b5563"/></marker><marker id="a-blue" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0.5 L10,5 L0,9.5 z" fill="#2563eb"/></marker></defs>
<rect x="0.5" y="0.5" width="899" height="599" rx="10" fill="#ffffff" stroke="#e5e7eb"/>
<text x="30" y="34" font-size="15" fill="#1f2937" text-anchor="start" font-weight="bold">Cluster 故障转移：主节点 A 宕机，从节点 A1、A2 竞选</text>
<text x="30" y="56" font-size="12" fill="#6b7280" text-anchor="start">三主（A、B、C）各带从节点，cluster-node-timeout 15000（默认）；持槽主节点 3 个，过半为 2</text>
<rect x="20" y="74" width="860" height="168" rx="8" fill="#eff6ff" stroke="#93c5fd" stroke-width="1.2"/>
<text x="34" y="95" font-size="13" fill="#1e3a8a" text-anchor="start" font-weight="bold">故障发现：弱同意，靠 gossip 收集报告</text>
<rect x="36" y="108" width="250" height="120" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="161.0" y="130" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">PFAIL（疑似下线）</text>
<text x="161.0" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">B 对 A 的 PING 超过 15 秒没回复</text>
<text x="161.0" y="171" font-size="11.5" fill="#4b5563" text-anchor="middle">B 自己把 A 标为 PFAIL</text>
<text x="161.0" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">之后每条 gossip 都带上 A</text>
<line x1="286" y1="168" x2="318" y2="168" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<rect x="320" y="108" width="250" height="120" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="445.0" y="130" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">收集报告</text>
<text x="445.0" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">C 也报告 A 为 PFAIL</text>
<text x="445.0" y="171" font-size="11.5" fill="#4b5563" text-anchor="middle">近 2×15 秒内报告的主节点</text>
<text x="445.0" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">（含自己）≥ 3/2+1 = 2</text>
<line x1="570" y1="168" x2="602" y2="168" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<rect x="604" y="108" width="260" height="120" rx="6" fill="#ffffff" stroke="#3b82f6" stroke-width="1.2"/>
<text x="734.0" y="130" font-size="13" fill="#1e3a8a" text-anchor="middle" font-weight="bold">FAIL（已下线）</text>
<text x="734.0" y="152" font-size="11.5" fill="#4b5563" text-anchor="middle">B 把 A 标为 FAIL</text>
<text x="734.0" y="171" font-size="11.5" fill="#4b5563" text-anchor="middle">向全集群广播 FAIL 消息</text>
<text x="734.0" y="190" font-size="11.5" fill="#4b5563" text-anchor="middle">收到的节点立刻照此标记</text>
<path d="M734,228 L734,250 L450,250 L450,262" fill="none" stroke="#2563eb" stroke-width="1.5" marker-end="url(#a-blue)"/>
<rect x="20" y="264" width="860" height="320" rx="8" fill="#ecfdf5" stroke="#6ee7b7" stroke-width="1.2"/>
<text x="34" y="285" font-size="13" fill="#065f46" text-anchor="start" font-weight="bold">从节点竞选：数据最新的先出手，持槽主节点投票</text>
<text x="48" y="316" font-size="11.5" fill="#065f46" text-anchor="start" font-weight="bold">延迟 = 500 毫秒 + 随机 0～500 毫秒 + rank × 1000 毫秒（rank 按复制 offset 排，最大的为 0）</text>
<line x1="150" y1="400" x2="850" y2="400" stroke="#4b5563" stroke-width="1.2" marker-end="url(#a-gray)"/>
<line x1="150.0" y1="396" x2="150.0" y2="404" stroke="#4b5563" stroke-width="1.2"/>
<text x="150.0" y="418" font-size="10.5" fill="#6b7280" text-anchor="middle">0</text>
<line x1="265.0" y1="396" x2="265.0" y2="404" stroke="#4b5563" stroke-width="1.2"/>
<text x="265.0" y="418" font-size="10.5" fill="#6b7280" text-anchor="middle">500</text>
<line x1="380.0" y1="396" x2="380.0" y2="404" stroke="#4b5563" stroke-width="1.2"/>
<text x="380.0" y="418" font-size="10.5" fill="#6b7280" text-anchor="middle">1000</text>
<line x1="495.0" y1="396" x2="495.0" y2="404" stroke="#4b5563" stroke-width="1.2"/>
<text x="495.0" y="418" font-size="10.5" fill="#6b7280" text-anchor="middle">1500</text>
<line x1="610.0" y1="396" x2="610.0" y2="404" stroke="#4b5563" stroke-width="1.2"/>
<text x="610.0" y="418" font-size="10.5" fill="#6b7280" text-anchor="middle">2000</text>
<line x1="725.0" y1="396" x2="725.0" y2="404" stroke="#4b5563" stroke-width="1.2"/>
<text x="725.0" y="418" font-size="10.5" fill="#6b7280" text-anchor="middle">2500</text>
<line x1="840.0" y1="396" x2="840.0" y2="404" stroke="#4b5563" stroke-width="1.2"/>
<text x="840.0" y="418" font-size="10.5" fill="#6b7280" text-anchor="middle">3000</text>
<text x="136" y="404" font-size="10.5" fill="#6b7280" text-anchor="end">毫秒</text>
<text x="48" y="348" font-size="12" fill="#065f46" text-anchor="start" font-weight="bold">A1</text>
<text x="72" y="348" font-size="11" fill="#4b5563" text-anchor="start">offset 1000</text>
<rect x="265.0" y="336" width="115.0" height="18" rx="4" fill="#d1fae5" stroke="#10b981" stroke-width="1.2"/>
<text x="388.0" y="349" font-size="10.5" fill="#065f46" text-anchor="start">rank 0：500～1000 毫秒之间发起</text>
<line x1="329.4" y1="354" x2="329.4" y2="396" stroke="#2563eb" stroke-width="1.4" marker-end="url(#a-blue)"/>
<text x="335.4" y="386" font-size="10.5" fill="#1e3a8a" text-anchor="start">本例 780 毫秒发起</text>
<text x="48" y="376" font-size="12" fill="#065f46" text-anchor="start" font-weight="bold">A2</text>
<text x="72" y="376" font-size="11" fill="#4b5563" text-anchor="start">offset 990</text>
<rect x="495.0" y="364" width="115.0" height="18" rx="4" fill="#f3f4f6" stroke="#9ca3af" stroke-width="1.2"/>
<text x="618.0" y="377" font-size="10.5" fill="#4b5563" text-anchor="start">rank 1：1500～2000 毫秒之间，晚 1 秒</text>
<rect x="36" y="432" width="200" height="136" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="136.0" y="454" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">① 拉票</text>
<text x="136.0" y="476" font-size="11.5" fill="#4b5563" text-anchor="middle">currentEpoch + 1</text>
<text x="136.0" y="495" font-size="11.5" fill="#4b5563" text-anchor="middle">向所有主节点广播</text>
<text x="136.0" y="514" font-size="11.5" fill="#4b5563" text-anchor="middle">FAILOVER_AUTH_REQUEST</text>
<line x1="236" y1="500" x2="254" y2="500" stroke="#4b5563" stroke-width="1.5" marker-end="url(#a-gray)"/>
<rect x="256" y="432" width="220" height="136" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="366.0" y="454" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">② 主节点投票</text>
<text x="366.0" y="476" font-size="11.5" fill="#4b5563" text-anchor="middle">B、C 每个纪元只投一票</text>
<text x="366.0" y="495" font-size="11.5" fill="#4b5563" text-anchor="middle">A 确实是 FAIL 才投</text>
<text x="366.0" y="514" font-size="11.5" fill="#4b5563" text-anchor="middle">2×15 秒内不再给</text>
<text x="366.0" y="533" font-size="11.5" fill="#4b5563" text-anchor="middle">A 的其他从节点投票</text>
<text x="366.0" y="552" font-size="11.5" fill="#4b5563" text-anchor="middle">不满足就不回复</text>
<line x1="476" y1="500" x2="494" y2="500" stroke="#4b5563" stroke-width="1.5" marker-end="url(#a-gray)"/>
<rect x="496" y="432" width="180" height="136" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="586.0" y="454" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">③ 计票</text>
<text x="586.0" y="476" font-size="11.5" fill="#4b5563" text-anchor="middle">只认本纪元的票</text>
<text x="586.0" y="495" font-size="11.5" fill="#4b5563" text-anchor="middle">≥ 2 票当选</text>
<text x="586.0" y="514" font-size="11.5" fill="#4b5563" text-anchor="middle">30 秒内不够票：</text>
<text x="586.0" y="533" font-size="11.5" fill="#4b5563" text-anchor="middle">本轮作废，</text>
<text x="586.0" y="552" font-size="11.5" fill="#4b5563" text-anchor="middle">60 秒后重新排队</text>
<line x1="676" y1="500" x2="694" y2="500" stroke="#4b5563" stroke-width="1.5" marker-end="url(#a-gray)"/>
<rect x="696" y="432" width="168" height="136" rx="6" fill="#ffffff" stroke="#10b981" stroke-width="1.2"/>
<text x="780.0" y="454" font-size="13" fill="#065f46" text-anchor="middle" font-weight="bold">④ 接管</text>
<text x="780.0" y="476" font-size="11.5" fill="#4b5563" text-anchor="middle">A1 成为主节点</text>
<text x="780.0" y="495" font-size="11.5" fill="#4b5563" text-anchor="middle">拿到更大的 configEpoch</text>
<text x="780.0" y="514" font-size="11.5" fill="#4b5563" text-anchor="middle">接管 A 的槽</text>
<text x="780.0" y="533" font-size="11.5" fill="#4b5563" text-anchor="middle">广播 PONG</text>
<text x="780.0" y="552" font-size="11.5" fill="#4b5563" text-anchor="middle">A2 改为复制 A1</text>
</svg>


**资格检查**：主节点处于 FAIL、它负责的槽数不为零，而且从节点与主节点断开的时长（先扣掉 `cluster-node-timeout`）不超过 `repl-ping-replica-period × 1000 + cluster-node-timeout × cluster-replica-validity-factor` 毫秒。`cluster-replica-validity-factor` 默认 10，按默认配置算，断开超过 15 + 10 + 150 = 175 秒的从节点不竞选；设为 0 表示无论断开多久都可以竞选，非 0 时有可能所有从节点都没资格，集群只能等原主节点回来。5.0 起 `cluster-replica-no-failover yes` 可以禁止某个从节点自动竞选。

**选举延迟**：`DELAY = 500 毫秒 + 随机 0～500 毫秒 + rank × 1000 毫秒`。固定的 500 毫秒等 FAIL 状态传开，否则主节点还不知道 FAIL，会拒绝投票；随机部分让几个从节点错开；rank 按复制 offset 排，offset 最大的为 0，所以数据最新的从节点最先竞选，通常第一轮就当选。

**拉票与投票**：

1. 从节点把 `currentEpoch` 加 1，向所有主节点广播 `FAILOVER_AUTH_REQUEST`。
2. 持槽主节点收到后，满足下面几条才回 `FAILOVER_AUTH_ACK`：这个纪元还没投过票（记在 `lastVoteEpoch`，投票后落盘）；请求者的主节点确实被标为 FAIL；2 倍 `cluster-node-timeout` 内没给同一主节点的其他从节点投过票；请求者声称要接管的槽，它的配置纪元不比投票者表里记的旧。不满足就直接忽略，不回否决。主节点不挑最好的从节点，谁先来、条件满足就投谁。
3. 从节点收到多数持槽主节点（`持槽主节点数 / 2 + 1`）的票即当选；只认纪元和这次请求相同的票，丢掉上一轮迟到的票。
4. 在 2 倍 `cluster-node-timeout`（至少 2 秒）内凑不够票，本轮作废，等 4 倍 `cluster-node-timeout`（至少 4 秒）后重新排队竞选。

**当选之后**：从节点变成主节点，取得一个比现有所有主节点都大的 configEpoch，把旧主节点的槽记到自己名下，并向全集群广播 PONG；其他节点看到同一批槽有了 configEpoch 更大的主人就更新槽表，当时不可达的节点之后靠 PING/PONG 或 UPDATE 消息更新。这条规则叫 **last failover wins**。旧主节点恢复后发现槽已被接管，就变成新主节点的从节点。

|纪元|是什么|怎么变|
|---|---|---|
|**currentEpoch**|集群的逻辑时钟，类似 Raft 的 term|从节点竞选时加 1；收到更大的就更新，最终所有节点一致|
|**configEpoch**|每个主节点的配置版本，从节点带的是它主节点的|故障转移时由当选者获得新的唯一值；迁槽时目标节点不经投票加大；两个主节点 configEpoch 相同时，节点 ID 较小的一方把自己的加 1，最终各不相同|

**故障转移要多久？** 《Redis开发与运维》的估算：主观下线识别要 `cluster-node-timeout`，PFAIL 传播最多 `cluster-node-timeout / 2`，从节点选举最多约 1000 毫秒（数据最新的从节点最多延迟 1 秒，通常第一轮就当选），合计不超过 `cluster-node-timeout × 1.5 + 1000` 毫秒，默认 15 秒时约 23.5 秒。

**手动故障转移**：在要接替的从节点上执行。

|命令|做法|会丢数据吗|什么时候用|
|---|---|---|---|
|`CLUSTER FAILOVER`|主节点暂停客户端，把复制 offset 发给从节点；从节点追到这个 offset 后立刻发起选举（不用延迟），当选后旧主节点上暂停的客户端被重定向到新主节点|不丢|升级、迁移主节点|
|`CLUSTER FAILOVER FORCE`|不再和主节点确认 offset，直接发起选举|主节点已宕机，复制延迟的那部分会丢|主节点宕机、自动转移又没成功|
|`CLUSTER FAILOVER TAKEOVER`|不选举，不经多数同意直接加大自己的 configEpoch 接管槽|网络分区时两边可能各自接管，最后哪边胜出不确定|超过一半主节点故障、拿不到多数票时，慎用|

**从节点迁移**：主从固定配对时，故障会累积：A 挂了 A1 顶上，几小时后 A1 也挂了，就没有从节点可用了。Cluster 会把从节点最多的主节点下、节点 ID 最小的那个好从节点，自动迁给没有可用从节点的主节点。`cluster-migration-barrier`（默认 1）是主节点至少要留几个从节点，多出来的才能迁走；6.2 起也可以用 `cluster-allow-replica-migration no` 关掉迁移。所以只要给少数几个主节点多配一个从节点，整个集群都能受益。

Cluster 的故障转移和哨兵对照：

|对比项|哨兵|Cluster|
|---|---|---|
|**谁判故障**|quorum 个哨兵同意，客观下线|多数持槽主节点在 2 倍超时内报告，FAIL|
|**谁来选**|选出一个哨兵 Leader，由它按规则挑从库|从节点自己竞选，持槽主节点投票|
|**怎么照顾数据新旧**|打分时比较复制 offset|按 offset 排名错开竞选时间|
|**关键超时**|`down-after-milliseconds`（示例 30 秒）、`failover-timeout`（180 秒）；要另外部署至少 3 个哨兵|`cluster-node-timeout`（15 秒）；不需要额外进程|

## 参考资料

1. [Redis 官方文档](https://redis.io/docs/latest/)：《Redis replication》、《High availability with Redis Sentinel》、《Redis cluster specification》、《Scale with Redis Cluster》
2. Redis，[redis/redis](https://github.com/redis/redis)：3.2、4.0、7.0、8.2、8.4、8.6、8.8、8.10、8.12 `00-RELEASENOTES`；5.0、6.0、6.2、7.0、8.0 `redis.conf`；6.2、7.0、8.0 `sentinel.conf`；6.0、6.2 `src/server.h`；7.0 `src/server.c`；8.0 `src/replication.c`、`src/sentinel.c`、`src/cluster_legacy.c`、`src/config.c`、`src/server.h`、`src/redis-cli.c`；8.4 `src/cluster_asm.c`、`src/cluster_legacy.c`、`src/config.c`；issue #2576《Why redis-cluster use 16384 slots?》
3. JavaGuide，[《Redis 专题》](https://javaguide.cn/database/redis/)：《Redis常见面试题总结(下)》
4. 蒋德钧，[《Redis 核心技术与实战》](https://time.geekbang.org/column/intro/100056701)：《06 | 数据同步：主从库如何实现数据一致？》、《07 | 哨兵机制：主库挂了，如何不间断服务？》、《08 | 哨兵集群：哨兵挂了，主从库还能切换吗？》、《09 | 切片集群：数据增多了，是该加内存还是加实例？》、《10 | 第1～9讲课后思考题答案及常见问题答疑》、《32 | Redis主从同步与故障切换，有哪些坑？》、《33 | 脑裂：一次奇怪的数据丢失》、《34 | 第23~33讲课后思考题答案及常见问题答疑》、《35 | Codis VS Redis Cluster：我该选择哪一个集群方案？》、《37 | 数据分布优化：如何应对数据倾斜？》、《38 | 通信开销：限制Redis Cluster规模的关键因素》
5. 蒋德钧，[《Redis 源码剖析与实战》](https://time.geekbang.org/column/intro/100084301)：《21 | 主从复制：基于状态机的设计与实现》、《23 | 从哨兵Leader选举学习Raft协议实现（上）》、《24 | 从哨兵Leader选举学习Raft协议实现（下）》、《25 | Pub/Sub在主从故障切换时是如何发挥作用的？》、《26 | 从Ping-Pong消息学习Gossip协议的实现》、《27 | 从MOVED、ASK看集群节点如何处理命令？》、《28 | Redis Cluster数据迁移会阻塞吗？》、《29 | 如何正确实现循环缓冲区？》、《答疑4 | 第19~24讲课后思考题答案及常见问题答疑》、《答疑5 | 第25~32讲课后思考题答案及常见问题答疑》
6. 小林coding，[《图解 Redis》](https://xiaolincoding.com/redis/)：《主从复制是怎么实现的？》、《为什么要有哨兵？》、《为什么要有 Redis Cluster 集群？》
7. 付磊、张益军，《Redis开发与运维》
