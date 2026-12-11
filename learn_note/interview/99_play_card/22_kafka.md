# 高频问题
[8分钟讲透Kafka](https://www.bilibili.com/video/BV14nKM6pE6N/?spm_id_from=333.337.search-card.all.click&vd_source=75a4ed7b3436f8f221b91c17423ede4d)
[消息队列](https://github.com/doocs/advanced-java)

1. 为什么使用消息队列?引入消息队列有什么优点和缺点?
解耦、异步、削峰     可用性降低   复杂度提升  一致性问题

2. kafka为什么那么快?
顺序写  零拷贝

3. 怎么保障消息不丢失?
(https://www.bilibili.com/video/BV1Co4y1u7iT/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=3)

4. 怎么避免重复消费?
(https://www.bilibili.com/video/BV1Co4y1u7iT/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=2)

5. 怎么保障顺序消费?
(https://www.bilibili.com/video/BV1Co4y1u7iT/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=4)

6. 什么是ISR?
(https://www.bilibili.com/video/BV1Co4y1u7iT/?spm_id_from=333.788.videopod.episodes&vd_source=75a4ed7b3436f8f221b91c17423ede4d&p=5)

7. 消息积压怎么办?
定原因:消息多还是处理慢 批量处理、加消费者（≤ 分区数）、扩分区、临时新建Topic扩容转移。

## D 层：Kafka・7 张实战卡（社招高频版）

### 主线：一条消息从发出，到被正确读走

```
① 消息怎么发出去        → 生产者流程 + acks              （卡 1）
② 落地怎么存            → 分区 + Segment + 稀疏索引      （卡 2）
③ 怎么保证不丢          → ISR / HW / min.insync.replicas （卡 3）★
④ 多个消费者怎么分工    → 消费组 + 重平衡                （卡 4）★
⑤ 怎么保证不重复        → 幂等 + 事务 + 业务去重         （卡 5）★
⑥ 顺序怎么保证          → 分区内有序 + key 哈希          （卡 6）
⑦ 出事怎么救            → 积压 / 丢失 / 重复排查         （卡 7）
```

**开场话术（背下来，30 秒）：**

- Kafka 的题只有一条主线：**一条消息从生产者发出，到被消费者正确读走，中间怎么不丢、不重、不乱**。
- 七张卡走完：**发送 → 存储 → 不丢 → 消费 → 不重 → 顺序 → 救火**。
- **卡 3、卡 4 是必问核心**，**卡 5 是区分 “用过” 和 “吃透” 的分水岭**。
- **Kafka 4.0 已经完全移除 ZooKeeper**（KRaft 自管理），还在说 “依赖 ZK” 的答案已经过时。

**7 张卡一句话定位：**

表格

| 卡 | 主题 | 一句话 | 高频度 |
| --- | --- | --- | --- |
| 1 | 生产者 | 攒 batch → acks → 重试 | ★★★★★ |
| 2 | 存储 | 分区 → Segment → 稀疏索引 | ★★★★ |
| 3 | 不丢 | ISR 全同步才算成功 | ★★★★★ |
| 4 | 消费组 | 一个分区只能被一个人消费 | ★★★★★ |
| 5 | 不重 | 幂等靠 PID+Seq，业务靠去重表 | ★★★★★ |
| 6 | 顺序 | 只有分区内有序 | ★★★★ |
| 7 | 救火 | 三处丢失 + lag 排查 | ★★★★ |

---

## 卡 1　生产者发送流程与 acks　★★★★★

**关键词**：`RecordAccumulator` / `Sender` /acks/batch / 重试

**串线**：主线第 ① 环「消息怎么发出去」

**Q1 定义（20%）**

- 发送链路：**拦截器 → 序列化 → 分区器 → `RecordAccumulator`（攒批）→ `Sender` 线程 → Broker**。
- **主线程只负责 “往累加器里塞”，真正的网络发送是 `Sender` 独立线程。**
- 攒批靠 **`batch.size`（默认 16KB）** 和 **`linger.ms`（默认 0）** 两个参数。

**Q2 场景（50%）**

面试官问：acks 三档怎么选？

- **`acks=0`**：发出去就不管，**最快，最可能丢**。
- **`acks=1`**：Leader 写完就返回，**Leader 挂了这个数据可能丢**（Follower 还没同步）。
- **`acks=all`（-1）**：**ISR 全部同步才返回**，最安全也最慢。
- **实践：重要数据用 `acks=all` + `min.insync.replicas=2` + `enable.idempotence=true`。**

**Q3 源码（30%）**

追问：重试会不会导致乱序？

- **`max.in.flight.requests.per.connection > 1` 且未开幂等 → 重试会乱序。**
- 因为第一个请求失败重试时，第二个请求可能已经成功了。
- **开启幂等（`enable.idempotence=true`）后可以 > 1 仍保序**—— 靠 Sequence Number 在 Broker 端去重排序。
- 3.x 起 **`enable.idempotence` 默认就是 true**，这条坑基本已经被默认配置填上了。

**项目钩子**

- “订单事件用 `acks=all` + 幂等，牺牲一点延迟换不丢不乱。”

---

## 卡 2　存储结构与稀疏索引　★★★★

**关键词**：Partition / Segment / `.log` / `.index` / 稀疏索引

**串线**：主线第 ② 环「落地怎么存」

**Q1 定义（20%）**

- **Topic → 多个 Partition**，每个 Partition 是一个目录。
- **Partition → 多个 Segment**（`segment.bytes` 默认 1GB 一个）。
- **每个 Segment 三个文件**：`.log`（数据）、`.index`（偏移索引）、`.timeindex`（时间索引）。

**Q2 场景（50%）**

面试官问：怎么在上亿条消息里快速定位 offset？

- 靠**稀疏索引**：**每写 4KB 数据记一条索引**（`index.interval.bytes` 默认 4096）。
- **不是每条消息都建索引**—— 全量索引太大，稀疏 + 顺序扫更快。
- 查找流程：**先在 `.index` 里二分找到大致位置 → 再从 `.log` 里顺序扫到目标。**

**Q3 源码（30%）**

追问：Kafka 为什么能做到高吞吐？

- **顺序写盘**：追加写 `.log`，**把随机写变成顺序写**。
- **页缓存（Page Cache）**：**读写都走 OS 页缓存，不自己维护堆内缓存**。
- **零拷贝（`sendfile`）**：消费时**直接从页缓存发到网卡，不经过用户态**。
- 再加 **批量发送 + 压缩**，这就是 Kafka 吞吐高的四件套。

**项目钩子**

- “磁盘暴涨排查，定位到某个 Topic 没配 retention，堆了 800G。”

---

## 卡 3　ISR / HW 与不丢消息　★★★★★

**关键词**：ISR / LEO / HW / `min.insync.replicas` / Leader Epoch

**串线**：主线第 ③ 环「怎么保证不丢」

**Q1 定义（20%）**

- **ISR（In-Sync Replicas）**：**和 Leader 保持同步的副本集合**（含 Leader 自己）。
- **LEO**：每个副本自己的下一条写入位置。
- **HW（High Watermark）**：**所有 ISR 都同步到的位置**，**消费者只能读到 HW 之前的数据**。

**Q2 场景（50%）**

面试官问：`acks=all` 就真的不丢吗？

- **不一定！** 如果 **ISR 收缩到只剩 Leader 一个**，`acks=all` 就退化成 `acks=1`。
- 所以必须配 **`min.insync.replicas=2`**——**ISR 数量不足时直接拒绝写入**。
- 报错是 **`NotEnoughReplicasException`**——**这是 “宁可写不进也不丢数据” 的取舍**。
- 正确组合：**`acks=all` + `min.insync.replicas=2` + `replication.factor=3`**。

**Q3 源码（30%）**

追问：为什么需要 HW？Leader Epoch 又解决什么？

- **HW 的作用是 “消费者可见性”**：**防止消费者读到还没被所有 ISR 同步的数据**。
- 否则 Leader 挂了，那些没同步的数据会丢，但消费者已经读过了 → 状态不一致。
- **ISR 收缩条件**：**`replica.lag.time.max.ms`（默认 30s）内没追上 Leader 就被踢出 ISR**。
- **Leader Epoch（0.11+）** 解决 “HW 截断导致数据丢失”——**每次换主 epoch +1，Follower 靠 epoch 判断自己的数据是否过期。**

**项目钩子**

- “把 `min.insync.replicas` 从 1 改到 2 后，虽然偶有写入失败，但再没丢过数据。”

---

## 卡 4　消费组与重平衡　★★★★★

**关键词**：Consumer Group / Rebalance / `session.timeout` / `max.poll.interval`

**串线**：主线第 ④ 环「多个消费者怎么分工」

**Q1 定义（20%）**

- **一个 Partition 只能被同一个消费组里的一个消费者消费**—— 这是并行的上限。
- **消费组内消费者数 > 分区数时，多出来的消费者会空闲。**
- **Rebalance（重平衡）**：重新分配 “分区 → 消费者” 的映射关系。

**Q2 场景（50%）**

面试官问：为什么会频繁重平衡？

- **触发条件三个**：**组成员变化、订阅 Topic 变化、分区数变化**。
- **最常见的根因**：**消费者处理太慢，超过 `max.poll.interval.ms`（默认 5 分钟）被踢出组。**
- 第二种：**心跳超时**——`session.timeout.ms`（3.0 起默认 45 秒）。
- **重平衡是 Stop The World**：整个组暂停消费，频繁重平衡等于消费停摆。

**Q3 源码（30%）**

追问：怎么减少重平衡？

- **调大 `max.poll.interval.ms`**（业务处理慢就要调）。
- **用静态成员 `group.instance.id`**——**重启不触发重平衡**。
- **用 Cooperative Sticky 分配策略**——**增量重平衡，不用全停**。
- 分配策略四种：**Range（范围）、RoundRobin（轮询）、Sticky（粘性，尽量少搬）、Cooperative-Sticky（协作式增量）。**

**项目钩子**

- “消费逻辑加了批量 + 异步，`max.poll.interval.ms` 从 3 分钟提到 10 分钟，重平衡归零。”

---

## 卡 5　幂等 / 事务 / 不重复　★★★★★

**关键词**：PID / Sequence Number / 事务 / 业务幂等

**串线**：主线第 ⑤ 环「怎么保证不重复」

**Q1 定义（20%）**

- **生产者幂等**：**PID + 每个分区的 Sequence Number**，Broker 端按三元组去重。
- **生产者事务**：`transactional.id` 保证**跨分区、跨会话原子写**。
- **消费者侧 Kafka 管不了**——**重复消费必须靠业务幂等解决。**

**Q2 场景（50%）**

面试官问：Exactly-Once 怎么做？

- **生产者侧**：`enable.idempotence=true` + 事务 → **Kafka 内部不重复。**
- **消费者侧**：**Kafka 只保证 “至少一次”**，重复要靠业务。
- **标准做法**：**把 “消费 + 生产 + 提交 offset” 放进一个 Kafka 事务**（流处理场景）。
- **业务场景更常用**：**唯一索引 / 去重表 / Redis SETNX**。

**Q3 源码（30%）**

追问：幂等有什么局限？

- **只在 “单分区 + 单 Producer 会话” 内有效**——**Producer 重启 PID 变了，幂等就失效了**。
- **事务才能跨会话**：靠 `transactional.id` 让 Broker 能找回上一次的状态。
- 事务状态存在 **`__transaction_state`** 这个内部 Topic 里。
- **事务有超时**（`transaction.timeout.ms` 默认 60s），**长事务会被中止**。

**项目钩子**

- “消费端加唯一索引兜底，即使重复消费也不会重复扣款。”

---

## 卡 6　顺序性保证　★★★★

**关键词**：分区内有序 /key 哈希 / 单分区 / 幂等

**串线**：主线第 ⑥ 环「顺序怎么保证」

**Q1 定义（20%）**

- **Kafka 只保证 “分区内有序”，不保证 “全局有序”。**
- 因为**同一分区只有一个消费者**，所以消费天然有序。
- 跨分区之间没有任何顺序保证。

**Q2 场景（50%）**

面试官问：同一订单的状态变更怎么保序？

- **方法一（推荐）**：**用订单 ID 做 key**，哈希到固定分区 → **同订单必然同分区 → 天然有序**。
- **方法二**：**单分区**—— 牺牲吞吐换全局顺序。
- **方法三**：**只用一个消费者**—— 但吞吐受限。
- **关键是选对 key**—— 但注意**热点 key 会导致分区倾斜**。

**Q3 源码（30%）**

追问：生产者侧会破坏顺序吗？

- **会**——**`max.in.flight.requests.per.connection > 1` 且未开幂等，重试就会乱序。**
- **开启幂等后可以 > 1 仍保序**，因为 Broker 按 Sequence Number 排序。
- 还有一点：**分区器改了（自定义分区器）也会影响**—— 要保证同一 key 落同一分区。
- 所以完整保序条件是：**同 key + 同分区 + 单消费者 + 开幂等。**

**项目钩子**

- “支付回调按订单号做 key，彻底解决了状态乱序导致的重复发货。”

---

## 卡 7　积压 / 丢失 / 重复排查　★★★★

**关键词**：lag / 三处丢失 / 扩容 / 异步

**串线**：主线第 ⑦ 环「出事怎么救」

**Q1 定义（20%）**

- **积压**：生产速度 > 消费速度，`lag` 持续增长。
- **丢失**：可能发生在**生产者、Broker、消费者**三个环节。
- **重复**：主要由**消费者提交 offset 的时机**导致。

**Q2 场景（50%）**

面试官问：消息可能在哪三处丢？

- **① 生产者丢**：`acks=0/1` + 没开重试 + Leader 挂了。
- **② Broker 丢**：`min.insync.replicas` 太小 / 刷盘没配（依赖页缓存）/ 磁盘坏了。
- **③ 消费者丢**：**先自动提交 offset，再处理业务，处理失败就丢了。**
- 对应修法：**acks=all + 幂等 /min.insync.replicas=2 + 多副本 / 手动提交 offset。**

**Q3 源码（30%）**

追问：积压怎么快速处理？

- **先看 lag**：`kafka-consumer-groups.sh --describe --group xxx`。
- **定位是 “消费慢” 还是 “生产暴增”**—— 看消费 TPS 与生产 TPS 对比。
- **常见原因**：业务处理重、分区太少、消费者太少、频繁重平衡。
- **应急手段**：**加消费者（≤ 分区数）、扩分区、批量处理、临时新建 Topic扩容转移。**

**项目钩子**

- “大促前把分区从 12 扩到 48，消费能力从 5 万 TPS 提到 20 万。”