##  MySQL + 数据库理论・7 张实战卡（社招高频版）

表格

| 承诺 | 实现机制 | 日志 / 数据结构 |
| --- | --- | --- |
| **A 原子性** | **Undo Log（回滚）** | **逻辑日志（记录反向操作）** |
| **C 一致性** | **没有独立机制，依靠 A+I+D 成立 + 完整性约束** | **主键、唯一索引、外键、CHECK** |
| **I 隔离性** | **MVCC（快照读）+ 锁（当前读 / 写）** | **ReadView + Undo 版本链 + 行锁 / 间隙锁** |
| **D 持久性** | **Redo Log（WAL）+ binlog（两阶段提交）** | **物理日志（页的修改）** |

### 主线：一条 SQL 从发出，到落盘，到扛住千万数据

```
① 怎么快速找到数据    → 索引：B+ 树 / 聚簇 / 最左前缀      （卡 1）★
② 找到后怎么不读脏的  → 事务 + MVCC + 隔离级别            （卡 2）★
③ 并发写怎么不打架    → 锁：行锁 / 间隙锁 / 死锁           （卡 3）
④ 写完怎么保证不丢    → 日志：redo / undo / binlog       （卡 4）★
⑤ 单实例扛不住怎么办  → 主从复制 + 读写分离                （卡 5）
⑥ 单表扛不住怎么办    → 分库分表 + 分布式 ID              （卡 6）
⑦ SQL 慢怎么查怎么改  → explain + 索引失效 + 深分页       （卡 7）
```

**开场话术（背下来，30 秒）：**

- MySQL 的题只有一条主线：**一条 SQL 从发出到落盘，中间经过了什么**。
- 七张卡走完全链路：**索引找 → 事务读 → 锁并发 → 日志兜底 → 复制扩展 → 分片再扩展 → 慢查询优化**。
- **卡 1、卡 2、卡 4 是必问核心**，其余是架构师加分项。
- **CAP / 分布式事务这里只带一句，原理留给分布式那块。**

**7 张卡一句话定位：**

表格

| 卡 | 主题 | 一句话 | 高频度 |
| --- | --- | --- | --- |
| 1 | 索引与 B+ 树 | 矮、有序、叶子连成链表 | ★★★★★ |
| 2 | 事务与 MVCC | ReadView 判断版本可见性 | ★★★★★ |
| 3 | 锁 | 行锁加在索引上，没索引退化成表锁 | ★★★★★ |
| 4 | 三大日志 | redo 保持久、undo 保原子、binlog 做复制 | ★★★★★ |
| 5 | 主从复制 | binlog → relay log → 重放 | ★★★★ |
| 6 | 分库分表 | 分片键选错，全盘皆输 | ★★★★ |
| 7 | SQL 优化 | type 越靠左越好，索引失效 8 种 | ★★★★★ |

---

## 卡 1　索引与 B+ 树　★★★★★

**关键词**：B+ 树 / 聚簇索引 / 回表 / 最左前缀 / 覆盖索引

**串线**：主线第 ① 环「怎么快速找到数据」

**Q1 定义（20%）**

- 索引就是**排好序的目录**，把 “全表扫描” 变成 “按目录定位”。
- InnoDB 用 **B+ 树**做索引结构。
- **聚簇索引的叶子存整行数据**，**二级索引的叶子只存主键**。

**Q2 场景（50%）**

面试官问：为什么是 B+ 树，不是 B 树、红黑树或 Hash？

- **比 B 树矮**：非叶子只存 key 不存 data，**一个节点塞更多 key，树更矮，IO 更少**。
- **比红黑树矮**：红黑树是二叉的，**几千万数据要 20+ 层**。
- **比 Hash 强**：**Hash 不支持范围查询和排序**，B+ 树叶子有序。
- **叶子节点用双向链表串起来**，范围查询直接顺着链走。

**Q3 源码（30%）**

追问：回表是什么？最左前缀为什么必须？

- **回表**：二级索引查到主键，**再拿主键去聚簇索引查整行**—— 两次 B+ 树查找。
- **覆盖索引**：查询的列全在索引里，**不用回表**，`Extra` 显示 `Using index`。
- **最左前缀**：联合索引 `(a,b,c)` **按 a → b → c 排序**，跳过 a 就没法用 b。
- 一个精度点：**`(a,b,c)` 能用于 `a`、`a,b`、`a,b,c`，也能用于 `a,c`（c 只能过滤不能用索引排序）**。

**项目钩子**

- “慢查询通过加联合索引 + 覆盖索引，从 800ms 降到 20ms。”

[mysql为什么使用B+树?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=105)
[什么是聚集索引和非聚集索引?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=99)
[mysql索引的优缺点?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=107)
[索引在什么情况下失效?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=114)
[什么情况下不建索引?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=118)
---

## 卡 2　事务与 MVCC　★★★★★

**关键词**：ACID / 隔离级别 / ReadView /undo 版本链

**串线**：主线第 ② 环「找到后怎么不读脏的」

**Q1 定义（20%）**

- **ACID**：原子性（undo）、一致性（约束 + 逻辑）、隔离性（锁 + MVCC）、持久性（redo）。
- **四级隔离**：读未提交 / 读已提交（RC） / 可重复读（RR） / 串行化。
- **InnoDB 默认 RR**，但**很多公司实际用 RC**（减少间隙锁）。

**Q2 场景（50%）**

面试官问：幻读是什么？RR 怎么解决？

- **脏读**：读到别人未提交的数据。
- **不可重复读**：同一事务两次读同一行结果不同（别人改了）。
- **幻读**：同一事务两次读，**多出 / 少了行**（别人插入 / 删除了）。
- **RR 靠两招解决幻读**：**MVCC 处理快照读 + 间隙锁处理当前读**。

**Q3 源码（30%）**

追问：MVCC 到底靠什么判断可见性？

- **undo log 形成版本链**，每行有隐藏字段 `trx_id` 和 `roll_pointer`。
- **ReadView 四个字段**：`m_ids`（活跃事务列表）、`min_trx_id`、`max_trx_id`、`creator_trx_id`。
- 判断规则：**`trx_id < min_trx_id` 可见；`>= max_trx_id` 不可见；落在中间就看在不在 `m_ids`**。
- **RC 每次 SELECT 新建 ReadView，RR 只在第一次 SELECT 建、之后复用**—— 这是两者差异的根源。

**项目钩子**

- “把隔离级别从 RR 调到 RC，间隙锁少了，死锁率明显下降。”
[mvcc机制讲解](https://www.bilibili.com/video/BV16VVRzuEvL/?spm_id_from=333.337.search-card.all.click&vd_source=75a4ed7b3436f8f221b91c17423ede4d)
[mysql事务实现原理?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=108)
[mysql如何解决幻读?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=111)
[mvcc过程中会加锁吗?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=115)
---

## 卡 3　锁机制　★★★★★

**关键词**：行锁 / 间隙锁 / 临键锁 / 意向锁 / 死锁

**串线**：主线第 ③ 环「并发写怎么不打架」

**Q1 定义（20%）**

- 按粒度分：**表锁 / 行锁**；按模式分：**共享锁（S）/ 排他锁（X）**。
- InnoDB 的**行锁是加在索引上的**，不是加在行数据上。
- **临键锁（Next-Key Lock）= 记录锁 + 间隙锁**，左开右闭。

**Q2 场景（50%）**

面试官问：什么情况会锁表？

- **SQL 没走索引 → 行锁退化成表锁**—— 这是最经典的坑。
- **RC 下没有间隙锁，RR 下有**—— 所以 RR 更容易死锁。
- **间隙锁只在 RR 生效**，作用就是**防幻读**。
- **插入意向锁**：插入时和间隙锁冲突，会等待。

**Q3 源码（30%）**

追问：死锁怎么排查？

- `show engine innodb status` 看 `LATEST DETECTED DEADLOCK` 段。
- **`innodb_deadlock_detect` 默认开启**，主动检测并回滚代价小的事务。
- **`innodb_lock_wait_timeout` 默认 50 秒**，等不到就报超时。
- 避免死锁：**固定加锁顺序、缩短事务、把大事务拆小**。

**项目钩子**

- “死锁日志显示两个事务反序更新同一批行，统一加锁顺序后彻底消失。”
[mysql的7种锁](https://www.bilibili.com/video/BV1asx6zUEge/?spm_id_from=333.1387.favlist.content.click&vd_source=75a4ed7b3436f8f221b91c17423ede4d)
[对行锁、间隙锁、临键锁的理解?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=109)

---

## 卡 4　三大日志　★★★★★

**关键词**：redo log /undo log /binlog/ 两阶段提交

**串线**：主线第 ④ 环「写完怎么保证不丢」

**Q1 定义（20%）**

- **redo log**：InnoDB 层，**物理日志**，保证**持久性**，**循环写**（大小固定）。
- **undo log**：InnoDB 层，**逻辑日志**，保证**原子性**，也是 **MVCC 版本链的来源**。
- **binlog**：Server 层，**逻辑日志**，做**主从复制和数据恢复**，**追加写**。

**Q2 场景（50%）**

面试官问：为什么需要两阶段提交？

- 因为 **redo 和 binlog 是两个独立系统**，各自写盘。
- 如果先写 redo 再写 binlog 且中途崩溃，**主库有数据、从库没有** → 主从不一致。
- **两阶段提交**：**redo prepare → 写 binlog → redo commit**。
- 崩溃恢复规则：**redo 是 prepare 状态时，看 binlog 是否完整 —— 完整就提交，不完整就回滚**。

**Q3 源码（30%）**

追问：WAL 是什么？

- **WAL（Write-Ahead Logging）**：**先写日志再改数据页**。
- 好处：**把随机写变成顺序写**，这是 InnoDB 性能的根基。
- redo log 用 **`innodb_log_file_size` 控制大小**，写满会触发检查点。
- 精度点：**redo log 记录的是 “页的物理变化”**，不是 SQL。

**项目钩子**

- “用 binlog 做增量备份 + 主从同步，出事能恢复到任意时间点。”
[undolog，redolog，binlog区别?](https://www.bilibili.com/video/BV19sCnYbEMS/?spm_id_from=333.1387.favlist.content.click&vd_source=75a4ed7b3436f8f221b91c17423ede4d)
[binlog和redolog区别?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=101)
---

## 卡 5　主从复制与读写分离　★★★★

**关键词**：binlog /relay log / 异步 / 半同步 / 主从延迟

**串线**：主线第 ⑤ 环「单实例扛不住怎么办」

**Q1 定义（20%）**

- 主库写 binlog，从库拉过来存 **relay log**，再重放。
- 三个线程：**主库 dump 线程、从库 IO 线程、从库 SQL 线程**。
- **默认是异步复制**，主库提交就返回，不等从库。

**Q2 场景（50%）**

面试官问：主从延迟怎么产生？怎么解决 “写完读不到”？

- 延迟原因：**从库单线程重放（5.7 后支持并行）、大事务、从库性能差、网络**。
- 解决 “写完读不到”：**关键读强制走主库、半同步复制、等 GTID 追上**。
- 半同步：**主库等至少一个从库 ACK 再返回**，牺牲一点延迟换一致性。
- 组复制（MGR）：**多数派确认**，更强但更重。

**Q3 源码（30%）**

追问：半同步的坑是什么？

- **超时会退化成异步**（`rpl_semi_sync_master_timeout` 默认 10s）。
- **所以 “半同步” 不是绝对强一致，只是 “大部分时候”。**
- 从库**只读**靠 `read_only=1` / `super_read_only=1`。
- 读写分离的中间件（ShardingSphere / MyCat）本质是**路由判断**。

**项目钩子**

- “支付回调后的查询强制走主库，避免主从延迟导致状态读不到。”

[主从复制解决什么问题](https://www.bilibili.com/video/BV1xryUzyEia/?spm_id_from=333.337.search-card.all.click&vd_source=75a4ed7b3436f8f221b91c17423ede4d)
[主从同步延迟怎么解决](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=103)
---

## 卡 6　分库分表　★★★★

**关键词**：垂直 / 水平 / 分片键 / 分布式 ID / 跨库 join

**串线**：主线第 ⑥ 环「单表扛不住怎么办」

**Q1 定义（20%）**

- **垂直拆**：按业务拆库、按字段拆表（冷热分离）。
- **水平拆**：按数据行拆，**同一张表的数据分散到多个库 / 表**。
- **水平拆才需要解决分片键和跨库问题**，垂直拆不用。

**Q2 场景（50%）**

面试官问：分片键怎么选？

- 三个标准：**高基数、分布均匀、查询高频**。
- 订单表常用 **user_id 或 order_id**，保证同一用户的订单落同一片。
- **用时间做分片键会形成写热点**—— 所有写入打到最后一片。
- **分片键选错，几乎所有查询都要跨片**—— 这是最致命的。

**Q3 源码（30%）**

追问：跨库问题怎么解决？

- **跨库 join**：冗余字段、内存 join、ES 宽表。
- **跨库事务**：Seata（AT/TCC）、本地消息表、最大努力通知。
- **跨库分页**：各分片查前 N 再归并，**深分页极其痛苦**。
- **全局唯一 ID**：**雪花算法（时间 + 机器 + 序列）、号段模式（DB 批量取）、Redis INCR**。

**项目钩子**

- “订单按 user_id 分 64 片，运营后台按订单号查要建 ES 索引。”

---

## 卡 7　SQL 优化与 explain　★★★★★

**关键词**：explain / 索引失效 / 深分页 / 慢查询

**串线**：主线第 ⑦ 环「SQL 慢怎么查怎么改」

**Q1 定义（20%）**

- `explain` 的关键字段：**`type`（访问类型）、`key`（用了哪个索引）、`rows`（预估扫描行数）、`Extra`**。
- **`type` 从好到差**：`system > const > eq_ref > ref > range > index > ALL`。
- **`ALL` 就是全表扫描，必须优化。**

**Q2 场景（50%）**

面试官问：索引失效的场景有哪些？

- **① 不满足最左前缀**。
- **② 索引列上用函数**：`where date(create_time) = ...`。
- **③ 索引列上做运算**：`where id + 1 = 10`。
- **④ 隐式类型转换**：`varchar` 字段用数字查 ——**这个最隐蔽**。

**剩下四条补齐：**

- **⑤ `like` 以 `%` 开头**。
- **⑥ `or` 两边有非索引列**。
- **⑦ 联合索引里范围查询后的列失效**。
- **⑧ `!=` / `not in`**（数据量大时可能失效）。

**Q3 源码（30%）**

追问：深分页怎么优化？

- `limit 100000, 10` 慢的原因是**要扫前 100010 行再丢弃**。
- **优化一：子查询 + 覆盖索引**—— 先在索引里定位主键，再回表。
- **优化二：游标法**——`where id > last_id order by id limit 10`，**最快**。
- **优化三：业务限制最大页数**—— 很多产品其实不需要无限翻页。

**项目钩子**

- “列表页改游标分页，深页从 3 秒降到 30 毫秒。”
[怎么优化SQL?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=102)
[mysql性能调优?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=119)
[mysql数据库CPU飙升?](https://www.bilibili.com/video/BV1w44y1w7Zh/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=104)