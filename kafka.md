[kafka](https://kafka.apache.org/)


kafka 作为消息队列有以下特色：

- 具有很大的缓存，可以作为一个临时保存数据的中转站
- 有 partition, 消息不是递交给一个 consumer, 而是一个 consumer group 去消费。

下面具体来说说如何使用 kafka：

- 如何定位一个 kafka： kafka 集群服务由 zookeeper 定位。
- 数据中转： kafka 会把数据分发到不同的 topic 中，你可以选择收听哪些个 topic 的消息。
- 如何选择收听 多个 topic 的消息，有没有什么统配符？
- producer 如何把数据发送到指定的一些 topic？ 收听消息需要指定 topic, 推送消息同样需要指定 topics, producer 指定了 topics , 然后消息就会被推送到指定的 topics 中。
- 作为缓存，如何从指定的位置读取历史数据?
- 当收听消息的 consumer group 中有多个 consumer 中，消息是如何分配给多个 consumer 的，是简单的 round-robin? 还是根据什么指标做为key 分配?

首先，consumer group 读取 kafka 的 topic 时， 哪个 consumer 去读取哪个 parition 是动态分配的。我举个例子， 原来有 4 个 partion, 有两个 consumer, 那么这时候可能
consumer0 负责读取 partition0, partition1; consumer1 负责读取 partition2, partition3。后来又起了两个 consumer, 那么现在可能是 consumer0 负责读取 partition0，
consumer1 负责读取 partition1, consumer2 负责读取 partition2, consumer3 负责读取 partition3。
kafka 会动态的分配 parition 的读取任务给 consumer，以尽量做到任务平均分配，充分利用多台机器的性能。正是这个特点使得kafka 是 Horizontally Scalable.

Kafka 可以保证，同一个分区中的消息会依照先后顺序被消费。

topic 的分区数，决定了，同一时间消费消息的 consumer 最多能有几个（一般 consumer 数会多于 topic 的分区数，所以有几个分区一般就有几个 consumer 在消费数据）。

- consumer groupid 有什么用？
> - 标示 consumer group, 具有相同 groupid 的 consumer 属于同一 consumer group。

kafka API，
kafka 提供了不同 Level 的 API。下面给出实例代码，读写 topic 指定partition, 从指定 offset 取消息。
