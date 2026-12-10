---
{"dg-publish":true,"permalink":"/技术/基础/数据库/MySQL事务/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---

## 事务隔离
### ACID
事务是数据库中作为一个整体执行的一组操作。**ACID** 是事务四项基本特性的英文首字母缩写。以从账户 A 向账户 B 转账 100 元为例：

|特性|定义|转账示例|
|---|---|---|
|**原子性（Atomicity）**|一个事务中的修改要么全部生效，要么全部撤销。|如果 A 已扣款，但 B 入账失败，整个事务回滚，A 的扣款也会撤销。|
|**一致性（Consistency）**|正确的事务应使数据库从一个满足约束的状态转移到另一个满足约束的状态。|在不计手续费的情况下，转账前后，A 和 B 的余额总和应保持不变。|
|**隔离性（Isolation）**|多个事务并发执行时，隔离级别规定一个事务何时能看到其他事务的修改。|A 已扣款、B 尚未入账且事务尚未提交时，在“读已提交”级别下，其他事务看不到这笔扣款。|
|**持久性（Durability）**|事务一旦成功提交，其修改即使在数据库崩溃重启后也能保留。|转账提交成功后，即使数据库随即重启，两个账户的余额仍能恢复到转账后的状态。|

### 四种事务隔离级别

下表按 **SQL 标准的最低保证**对比。“可能”表示该级别允许出现这种现象，具体数据库可以提供更强的保证。

|隔离级别|脏读（Dirty Read）|不可重复读（Non-repeatable Read）|幻读（Phantom Read）|
|---|---|---|---|
|**读未提交（Read Uncommitted）**|可能|可能|可能|
|**读已提交（Read Committed）**|不可能|可能|可能|
|**可重复读（Repeatable Read）**|不可能|不可能|可能|
|**可串行化（Serializable）**|不可能|不可能|不可能|

### 脏读、不可重复读、幻读有什么区别

以下用 A、B 表示两个并发事务，A 的两次查询均发生在同一个事务内。

| 并发现象      | 关注什么            | 例子                                                 |
| --------- | --------------- | -------------------------------------------------- |
| **脏读**    | 读到的数据是否已提交      | A 读到 B 尚未提交的库存 `8`，随后 B 回滚。                        |
| **不可重复读** | 同一行的值是否变化       | A 两次查询同一商品，库存从 `10` 变成 `8`，因为 B 在中间提交了更新。          |
| **幻读**    | 同一条件命中的记录集合是否变化 | A 两次查询“库存为 0 的商品”，第二次多出一件，因为 B 在中间插入并提交了一条符合条件的记录。 |
### 可重复读是如何实现的

在 MySQL 的 InnoDB 中，每次更新一条记录，都会在 **undo log（回滚日志）** 中保存还原上一版本所需的信息。假设一个值依次从 `1` 改为 `2`、`3`、`4`，就可以从当前值 `4` 逐步还原出 `3`、`2`、`1`。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" width="1060" height="365" viewBox="0 0 1060 365" role="img"><title>MVCC 版本链与读视图</title><desc>当前值为 4，沿 undo 依次还原 3、2、1。视图 A、B、C 分别读取 1、2、4。</desc><defs><marker id="a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10Z" fill="#34566b"/></marker></defs><rect width="1060" height="365" rx="18" fill="#faf9f5"/><g font-family="PingFang SC, Microsoft YaHei, sans-serif" fill="#243d49"><text x="42" y="50" font-size="30" text-anchor="start" font-weight="650">MVCC：同一条记录的三个读视图</text><text x="42" y="86" font-size="19" text-anchor="start" font-weight="400">不同事务依次提交更新，记录值从 1 变为 2、3、4。读取旧版本时沿箭头回溯。</text><rect x="70" y="147" width="140" height="77" rx="9" fill="#eaf0f2" stroke="#70908e"/><text x="140" y="172" font-size="16" text-anchor="middle" font-weight="400">历史版本</text><text x="140" y="210" font-size="34" text-anchor="middle" font-weight="650">1</text><rect x="330" y="147" width="140" height="77" rx="9" fill="#eaf0f2" stroke="#70908e"/><text x="400" y="172" font-size="16" text-anchor="middle" font-weight="400">历史版本</text><text x="400" y="210" font-size="34" text-anchor="middle" font-weight="650">2</text><path d="M327 185h-111" fill="none" stroke="#34566b" stroke-width="2" marker-end="url(#a)"/><text x="270" y="166" font-size="17" text-anchor="middle" font-weight="400">undo</text><rect x="590" y="147" width="140" height="77" rx="9" fill="#eaf0f2" stroke="#70908e"/><text x="660" y="172" font-size="16" text-anchor="middle" font-weight="400">历史版本</text><text x="660" y="210" font-size="34" text-anchor="middle" font-weight="650">3</text><path d="M587 185h-111" fill="none" stroke="#34566b" stroke-width="2" marker-end="url(#a)"/><text x="530" y="166" font-size="17" text-anchor="middle" font-weight="400">undo</text><rect x="850" y="147" width="140" height="77" rx="9" fill="#e5f3ee" stroke="#70908e"/><text x="920" y="172" font-size="16" text-anchor="middle" font-weight="400">当前版本</text><text x="920" y="210" font-size="34" text-anchor="middle" font-weight="650">4</text><path d="M847 185h-111" fill="none" stroke="#34566b" stroke-width="2" marker-end="url(#a)"/><text x="790" y="166" font-size="17" text-anchor="middle" font-weight="400">undo</text><path d="M140 267v-38" stroke="#34566b" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#a)"/><rect x="52" y="270" width="176" height="49" rx="24" fill="#fff1d7" stroke="#c7a96a"/><text x="140" y="301" font-size="20" text-anchor="middle" font-weight="400">视图 A 读取 1</text><path d="M400 267v-38" stroke="#34566b" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#a)"/><rect x="312" y="270" width="176" height="49" rx="24" fill="#fff1d7" stroke="#c7a96a"/><text x="400" y="301" font-size="20" text-anchor="middle" font-weight="400">视图 B 读取 2</text><path d="M920 267v-38" stroke="#34566b" stroke-width="2" stroke-dasharray="4 3" marker-end="url(#a)"/><rect x="832" y="270" width="176" height="49" rx="24" fill="#fff1d7" stroke="#c7a96a"/><text x="920" y="301" font-size="20" text-anchor="middle" font-weight="400">视图 C 读取 4</text></g></svg>
在**可重复读**下，事务通常在第一次普通 `SELECT` 时建立读视图，后续普通查询复用它。比如视图 A、B、C 分别在值为 `1`、`2`、`4` 时建立，即使其他事务后来把值改为 `5` 并提交，它们仍分别读到 `1`、`2`、`4`。这就是 **MVCC（多版本并发控制）**。

**长事务如果一直持有旧视图，它可能用到的 undo 记录就必须保留，从而推迟清理、占用存储空间。**

