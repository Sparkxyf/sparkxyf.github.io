---
{"dg-publish":true,"permalink":"/技术/基础/数据库/MySQL索引/","tags":["MySQL"],"dgShowToc":true,"dg-note-properties":{"tags":["MySQL"]}}
---

## 索引模型
### 常见的索引模型

| 索引模型     | 核心原理                | 等值查询              | 范围查询与排序               | 写入特点                     | 适用场景                   |
| -------- | ------------------- | ----------------- | --------------------- | ------------------------ | ---------------------- |
| **哈希索引** | 通过哈希函数将键映射到桶        | 平均 O(1)           | 不保留键顺序，无法按键顺序扫描       | 插入平均 O(1)，哈希冲突或扩容会增加开销   | 按用户 ID、订单号精确查找         |
| **有序数组** | 按键顺序连续存储索引项         | 二分查找，O(log n)     | 二分定位起点后顺序读取，结果按键有序    | 中间插入或删除最坏 O(n)，递增键可在末尾追加 | 读多写少，或按键递增追加的数据        |
| **B+ 树** | 内部节点负责导航，叶子节点按键有序相连 | 从根节点逐层定位，O(log n) | 定位起点后沿叶子节点顺序读取，结果按键有序 | 插入通常只调整目标页，页满时可能触发分裂     | 读写频繁，同时需要精确查找和范围查询的业务表 |
### B+树详解
**B+ 树是一种多路平衡查找树。** 每个内部节点可以指向多个子节点，所有叶子节点都在同一层。内部节点用键值划分范围，负责指路；叶子节点保存索引记录，并按键的顺序相连。这个结构同时支持两种操作：**从根向下找一条记录，沿叶子横向读一段记录。**
#### B+ 树长什么样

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

**为什么树可以很矮？** InnoDB 以页为单位组织索引，默认页大小为 16 KiB。内部页主要存放分隔键和子页指针，一个页可以指向许多子页。假设每个内部页能指向 100 个子页，那么三层树的根页就可以通过 100 个内部页定位到约 10,000 个叶子页。这里的 100 是示意值，实际容量取决于键的宽度和页的使用情况。访问三层意味着沿路径访问三个索引页，实际磁盘读取次数还取决于缓存命中情况。
## 索引维护：插入和删除时怎么保持有序

### 页分裂（插入）

**页分裂**是指插入记录时，目标页整理后仍放不下新记录，InnoDB 就将记录按键顺序分布到两个页中，并在父页增加指向新页的入口。


```mermaid
flowchart TD
    A["插入记录，定位目标叶子页"] --> B{"页内空间能容纳新记录吗？"}
    B -->|能| C["按键顺序插入"]
    B -->|整理后仍不能| D["页分裂：一页变两页<br/>分配新页，更新叶子页链接"]
    D --> E["在父页增加指向新页的入口"]
    E -->|父页也放不下| F["分裂向上传递<br/>若根页分裂，树高增加一层"]
```


### 页合并（删除）

**页合并**是指删除记录并由后台清理后，若页使用率低于阈值（默认 50%），InnoDB 会尝试把相邻两页的记录合到一页，成功后释放多余页。[MySQL 官方文档](https://dev.mysql.com/doc/refman/8.4/en/index-page-merge-threshold.html)


```mermaid
flowchart TD
    A["删除记录：先标记，后由后台清理"] --> B{"清理后，页使用率低于阈值吗？"}
    B -->|否| C["保留当前页"]
    B -->|是| D{"相邻两页的记录能合放一页吗？"}
    D -->|不能| C
    D -->|能| E["页合并：两页变一页<br/>更新叶子页链接，释放多余页"]
    E --> F["从父页移除已释放页的入口"]
```

### 工程应用重点

| 场景          | 重点关注什么                                                                                                                                                                                               |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **主键设计**    | 写入密集的表，优先考虑短、递增的主键。递增主键让新记录集中写入聚簇索引尾部，减少在已有数据页中间插入引起的分裂。随机主键则会让写入分散到更多页。                                                                                                                             |
| **二级索引设计**  | 即使主键递增，二级索引仍按各自的键排序。例如按 `id` 追加新用户时，`name` 索引仍可能在中间插入。每增加一个索引，插入和删除就多维护一棵树。                                                                                                                          |
| **批量删除**    | `DELETE` 完成后，后台 `purge` 仍可能有记录待清理。长事务若持续持有旧快照，会推迟相关记录的清理；排查大量删除后空间迟迟未复用时，应同时看长事务和清理进度。                                                                                                               |

#### 聚簇索引、回表有什么关系

在 InnoDB 中，主键索引和普通二级索引都可以用上面的 B+ 树来理解。**区别在于按什么键排序，以及走到叶子页以后能拿到什么。** 

|索引|叶子页保存什么|查询示例|
|---|---|---|
|主键索引 `PRIMARY KEY (id)`|按 `id` 排序的行记录|按 `id` 查 `address`，走到叶子页即可读取。|
|二级索引 `INDEX (name)`|索引列 `name` 和对应的主键 `id`|按 `name` 查 `id`，二级索引已经**覆盖**查询；按 `name` 查 `address`，需要拿 `id` 再查主键树，这就是**回表**。|
|联合索引 `INDEX (name, age)`|按 `name`、`age`、主键 `id` 的顺序排列的索引记录|同名记录集中在一起，同名组内再按年龄排序。这就解释了**最左匹配**：给出 `name` 可以直接定位一段记录，只给 `age` 时，同龄记录可能分散在多个姓名组中。|


## 索引相关概念

### 覆盖索引
**定义**：当一个索引包含某条查询所需的全部列时，就称该索引**覆盖**了这条查询。以 InnoDB 为例，如果二级索引已经覆盖查询，就可以直接从索引中取得结果，通常无需再按主键回表读取整行。
**优点**：省去回表查找，减少树的搜索次数，显著提升查询性能。
```mermaid
graph TD
    A["查询 users 表中 age = 25 的用户"] --> B["查二级索引 idx_age"]
    B --> C["找到匹配的索引项，包含 age 和主键 id"]
    C -->|"查询只需要 id 和 age"| D["覆盖索引：直接返回 id 和 age"]
    C -->|"查询还需要 name"| E["回表：用 id 查主键索引"]
    E --> F["从整行记录中取出 name 并返回"]
```

|概念|示例 SQL|执行过程（假设使用 `idx_age`）|
|---|---|---|
|**覆盖索引**|`SELECT id, age FROM users WHERE age = 25`|筛选用的 `age` 和返回的 `id`、`age` 都在二级索引里，直接读取即可。|
|**回表**|`SELECT name FROM users WHERE age = 25`|先从二级索引找到匹配的 `id`，再拿 `id` 去主键索引读取 `name`。|
### 聚簇索引与非聚簇索引
以 **MySQL InnoDB** 为例，两者最直观的区别是**叶子节点存什么**。

|对比项|聚簇索引（通常是主键索引）|非聚簇索引（二级索引）|
|---|---|---|
|**定义**|按聚簇键组织表数据，叶子节点保存完整行记录|独立于表数据建立的索引，叶子节点保存索引列和对应的主键值|
|**数量**|每张表只有一个|每张表可以有多个|
|**如何创建**|定义 `PRIMARY KEY (id)`，InnoDB 就用 `id` 作为聚簇键|按查询需要创建，例如 `CREATE INDEX idx_name ON users(name)`|
|**如何使用**|按主键查找或扫描主键范围，定位到叶子节点即可读取整行|按二级索引列查找。如果索引包含查询所需的全部列，可以直接返回；否则用主键回表取其余列|

假设 `users` 表的主键是 `id`，`name` 上有二级索引 `idx_name`：

|查询示例|使用对应索引时的读取过程|
|---|---|
|`SELECT * FROM users WHERE id = 4`|查主键索引 → 直接读取整行|
|`SELECT id FROM users WHERE name = '张三'`|查 `idx_name` → 叶子节点已有 `id` → 直接返回，属于**覆盖索引**|
|`SELECT address FROM users WHERE name = '张三'`|查 `idx_name` → 取得匹配记录的 `id` → 查主键索引读取 `address`，这一步叫**回表**|
### 最左前缀原则
**最左匹配原则**：联合索引按建索引时的列顺序排列。以 `(name, age)` 为例，索引先按 `name` 排序，姓名相同时再按 `age` 排序。因此，可以从 `name` 开始定位，也可以用 `name` 和 `age` 一起定位。

|查询条件|如何使用联合索引 `(name, age)`|
|---|---|
|`WHERE name = '张三'`|用第一列 `name` 定位到所有“张三”的记录|
|`WHERE name = '张三' AND age = 10`|用两列直接定位到“张三、10 岁”的记录|
|`WHERE name = '张三' AND age > 10`|先定位“张三”，再在这组记录中按年龄做范围扫描|
|`WHERE age = 10`|跳过了第一列。不同姓名下都可能有 10 岁的记录，通常无法直接定位到一个连续范围|

**“最左”指索引定义中的列顺序。** 即使写成 `WHERE age = 10 AND name = '张三'`，仍然可以用上两列。
### 索引下推
**定义**：索引条件下推（Index Condition Pushdown，ICP）是 MySQL 的一种查询优化。扫描 InnoDB 二级索引时，存储引擎可以先用索引中已有的列判断部分 `WHERE` 条件，只对通过判断的记录回表。

**优点**：提前过滤不符合条件的索引项，减少回表次数。被过滤掉的记录越多，省去的主键查找就越多，也可能减少磁盘 I/O。

<svg style="max-width:100%;height:auto" xmlns="http://www.w3.org/2000/svg" width="1040" height="405" viewBox="0 0 1040 405"><title>索引条件下推与回表</title><defs><marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10Z" fill="#217455"/></marker></defs><rect width="1040" height="405" rx="12" fill="#faf9f5"/><g font-family="PingFang SC, Microsoft YaHei, sans-serif"><text x="32" y="41" font-size="26" fill="#243934" text-anchor="start" font-weight="650">索引条件下推</text><text x="32" y="75" font-size="18" fill="#243934" text-anchor="start" font-weight="400">查询姓张、年龄为 10 岁的用户地址</text><text x="32" y="114" font-size="20" fill="#243934" text-anchor="start" font-weight="600">联合索引 (name, age)</text><text x="685" y="114" font-size="20" fill="#243934" text-anchor="start" font-weight="600">主键索引</text><rect x="32" y="126" width="114" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="89.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">name</text><rect x="146" y="126" width="83" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="187.5" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">age</text><rect x="229" y="126" width="78" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="268.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">id</text><rect x="32" y="166" width="114" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="89.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张六</text><rect x="146" y="166" width="83" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="187.5" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">30</text><rect x="229" y="166" width="78" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="268.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">3</text><rect x="32" y="206" width="114" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="89.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="146" y="206" width="83" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="187.5" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">10</text><rect x="229" y="206" width="78" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="268.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">4</text><rect x="32" y="246" width="114" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="89.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="146" y="246" width="83" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="187.5" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">10</text><rect x="229" y="246" width="78" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="268.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">5</text><rect x="32" y="286" width="114" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="89.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="146" y="286" width="83" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="187.5" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">20</text><rect x="229" y="286" width="78" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="268.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">6</text><rect x="685" y="126" width="58" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="714.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">id</text><rect x="743" y="126" width="82" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="784.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">name</text><rect x="825" y="126" width="60" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="855.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">age</text><rect x="885" y="126" width="114" height="40" fill="#e4ebe5" stroke="#c6d1ca"/><text x="942.0" y="152" font-size="17" fill="#243934" text-anchor="middle" font-weight="600">address</text><rect x="685" y="166" width="58" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="714.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">3</text><rect x="743" y="166" width="82" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="784.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张六</text><rect x="825" y="166" width="60" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="855.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">30</text><rect x="885" y="166" width="114" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="942.0" y="192" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">北京</text><rect x="685" y="206" width="58" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="714.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">4</text><rect x="743" y="206" width="82" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="784.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="825" y="206" width="60" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="855.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">10</text><rect x="885" y="206" width="114" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="942.0" y="232" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">上海</text><rect x="685" y="246" width="58" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="714.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">5</text><rect x="743" y="246" width="82" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="784.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="825" y="246" width="60" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="855.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">10</text><rect x="885" y="246" width="114" height="40" fill="#e9f4eb" stroke="#c6d1ca"/><text x="942.0" y="272" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">杭州</text><rect x="685" y="286" width="58" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="714.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">6</text><rect x="743" y="286" width="82" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="784.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">张三</text><rect x="825" y="286" width="60" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="855.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">20</text><rect x="885" y="286" width="114" height="40" fill="#ffffff" stroke="#c6d1ca"/><text x="942.0" y="312" font-size="17" fill="#243934" text-anchor="middle" font-weight="400">南京</text><path d="M307 186h34" stroke="#ad5148" stroke-dasharray="5 4"/><path d="M343 181l10 10m0 -10l-10 10" stroke="#ad5148" stroke-width="2"/><text x="366" y="192" font-size="16" fill="#93453c" text-anchor="start" font-weight="400">年龄不符，跳过</text><path d="M307 306h34" stroke="#ad5148" stroke-dasharray="5 4"/><path d="M343 301l10 10m0 -10l-10 10" stroke="#ad5148" stroke-width="2"/><text x="366" y="312" font-size="16" fill="#93453c" text-anchor="start" font-weight="400">年龄不符，跳过</text><path d="M308 226H679" stroke="#217455" stroke-width="2" marker-end="url(#arrow)"/><rect x="375" y="211" width="229" height="29" fill="#faf9f5"/><text x="490" y="231" font-size="16" fill="#196142" text-anchor="middle" font-weight="400">年龄符合，按 id = 4 回表</text><path d="M308 266H679" stroke="#217455" stroke-width="2" marker-end="url(#arrow)"/><rect x="375" y="251" width="229" height="29" fill="#faf9f5"/><text x="490" y="271" font-size="16" fill="#196142" text-anchor="middle" font-weight="400">年龄符合，按 id = 5 回表</text><text x="32" y="367" font-size="18" fill="#243934" text-anchor="start" font-weight="400">下推条件 age = 10 在联合索引中判断。扫描 4 条索引记录，仅回表 2 次读取地址。</text></g></svg>
## 索引优化

