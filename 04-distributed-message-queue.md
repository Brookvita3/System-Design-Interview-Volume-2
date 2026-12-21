---
title: "Chapter 4: Distributed Message Queue"
book: "System Design Interview - Volume 2"
type: chapter
chapter: 4
pdf_pages: "97–134"
aliases:
  - "Distributed Message Queue"
  - "Ch 4 - Distributed Message Queue"
tags:
  - system-design
  - sdi-vol2
  - messaging
  - distributed-systems
related:
  - "[[05-metrics-monitoring-and-alerting-system]]"
  - "[[06-ad-click-event-aggregation]]"
  - "[[11-payment-system]]"
  - "[[13-stock-exchange]]"
---

# Chapter 4: Distributed Message Queue

> [!info] Navigation
> ← [[03-google-maps|Ch 3: Google Maps]] | [[README|Table of Contents]] | [[05-metrics-monitoring-and-alerting-system|Ch 5: Metrics Monitoring and Alerting System]] →
> Source PDF: [[System Design Interview Vol2 PDF.pdf#page=97|Pages 97–134]]

In this chapter, we explore a popular question in system design interviews: design a distributed message queue. In modern architecture, systems are broken up into small and independent building blocks with well-defined interfaces between them. Message queues provide communication and coordination for those building blocks. What benefits do message queues bring?

- Decoupling. Message queues eliminate the tight coupling between components so they can be updated independently. Improved scalability. We can scale producers and consumers independently based on traffic load. For example, during peak hours, more consumers can be added to handle the increased traffic.
- Increased availability. If one part of the system goes offline, the other components can continue to interact with the queue.
- Better performance. Message queues make asynchronous communication easy. Producers can add messages to a queue without waiting for the response and consumers consume messages whenever they are available. They don't need to wait for each other.

Figure 4.1 shows some of the most popular distributed message queues on the market.

![Figure 4.1: Popular distributed message queues](assets/fig_4_1.png)
*Figure 4.1: Popular distributed message queues*

Message queues vs event streaming platforms Strictly speaking, Apache Kafka and Pulsar are not message queues as lhcy arc streaming platforms. However, there is a convergence of features that starts to blur the distinction between message queues (RocketMQ, ActiveMQ, RabbitMQ, ZeroMQ. and event streaming platforms (Kafka, Pulsar). For example, RabbitMQ, which is a typical message queue. added an optional streams feature to allow repeated message consu tion and long message retention, and its implementation uses an append-only log, much like an event streaming platform would. Apache Pulsar is primarily a Kafka competitor, but it is also flexible and performant enough to be used as a typical distributed message queue.

In this chapter, we will design a distributed message queue with additional features, such as long data retention, repeated consumption of messages, etc., that are typ_ ically only available on event streaming platforms. These additional features make the design more complicated. Throughout the chapter, we will highlight places where the de. sign could be simplified if the focus of your interview centers around the more traditional distributed message queues.

## Step 1 - Understand the Problem and Establish Design Scope

In a nutshell, the basic functionality of a message queue is straightforward: producers send messages to a queue, and consumers consume messages from it. Beyond this basic functionality, there are other considerations including performance, message delivery semantics, data detention, etc. The following set of questions will help clarify requirements and narrow down the scope.

**Candidate:** What's the format and average size of messages? Is it text only? Is multimedia allowed?

**Interviewer:** Text messages only. Messages are generally measured in the range of kilobytes (KBs).

**Candidate:** Can messages be repeatedly consumed?

**Interviewer:** Yes, messages can be repeatedly consumed by different consumers. Note that this is an added feature. A traditional distributed message queue does not retain a message once it has been successfully delivered to a consumer. Therefore, a message cannot be repeatedly consumed in a traditional message queue.

**Candidate:** Are messages consumed in the same order they were produced?

**Interviewer:** Yes, messages should be consumed in the same order they were produced. Note that this is an added feature. A traditional distributed message queue does not usually guarantee delivery orders.

**Candidate:** Does data need to be persisted and what is the data retention?

**Interviewer:** Yes, let's assume data retention is two weeks. This is an added feature. A traditional distributed message queue does not retain messages.

**Candidate:** How many producers and consumers are we going to support?

**Interviewer:** 'The more the better.

**Candidate:** What's the data delivery semantic we nccd to support? For example, atmost-once, at-least-once, and exactly once.

**Interviewer:** We definitely want to support at-least-once. Ideally, we should support all of them and make them configurable.

**Candidate:** What's the target throughput and end-to-end latency?

**Interviewer:** It should support high throughput for use cases like log aggregation. It should also support low latency delivery for more traditional message queue use cases.

With the above conversation, let's assume we have the following functional requirements:

- Producers send messages to a message queue.
- Consumers consume messages from a message queue.
- Messages can be consumed repeatedly or only once.
- Historical data can be truncated.
- Message size is in the kilobyte range.
- Ability to deliver messages to consumers in the order they were added to the queue.
- Data delivery semantics (at-least once, at-most once, or exactly once) can be configured by users.

### Non-functional requirements

High throughput or low latency, configurable based on use cases.

- Scalable. The system should be distributed in nature. It should be able to support a sudden surge in message volume.
- Persistent and durable. Data should be persisted on disk and replicated across multiple nodes.

### Adjustments for traditional message queues

Traditional message queues like RabbitMQ do not have as strong a retention requirement as event streaming platforms. Traditional queues retain messages in memory just long enough for them to be consumed. They provide on-disk overflow capacity [1] which is several orders of magnitude smaller than the capacity required for event streaming platforms. Traditional message queues do not typically maintain message ordering. The messages can be consumed in a different order than they were produced. These differences greatly simplify the design which we will discuss where appropriate.

## Step 2 - Propose High-level Design and Get Buy-in

First, let's discuss the basic functionalities ofa message queue. Figure 4.2 shows the key components of a message queue and the simplified interactions between these components.

![Figure 4.2: Key components in a message queue](assets/fig_4_2.png)
*Figure 4.2: Key components in a message queue*

- Producer sends messages to a message queue.
- Consumer subscribes to a queue and consumes the subscribed messages.
- Message queue is a service in the middle that decouples the producers from the con_ sumers, allowing each of them to operate and scale independently.
- Both producer and consumer are clients in the client/server model, while the message queue is the server. *The clients and servers communicate over the network.

### Messaging models

The most popular messaging models are point-to-point and publish-subscribe.

### Point-to-point

This model is commonly found in traditional message queues. In a point-to-point model, a message is sent to a queue and consumed by one and only one consumer. There can be multiple consumers waiting to consume messages in the queue, but each message can only be consumed by a single consumer. In Figure 4.3, message A is only consumed by consumer 1.

![Figure 4.3: Point-to-point model](assets/fig_4_3.png)
*Figure 4.3: Point-to-point model*

Once the consumer acknowledges that a message is consumed, it is removed from the queue. There is no data retention in the point-to-point model. In contrast, our design includes a persistence layer that keeps the messages for two weeks, which allows messages to be repeatedly consumed.

While our design could simulate a point-to-point model, its capabilities map more naturally to the publish-subscribe model.

### Publish-subscribe

First, let's introduce a new concept, the topic. Topics are the categories used to organize messages. Each topic has a name that is unique across the entire message queue service.

IMessages are sent to and read from a specific topic.

In the publish-subscribe Inodel, a message is sent to a topic and received by the consumers subscribing to this topic. As shown in Figure 4.4, message A is consumed by both consunwr 1 and consunwr 2.

![Figure 4.4: Publish-subscribe model](assets/fig_4_4.png)
*Figure 4.4: Publish-subscribe model*

Our distributed message queue supports both models. The publish-subscribe model is implemented by topics, and the point-to-point model can be simulated by the concept of the consumer group, which will be introduced in the consumer group section.

Topics, partitions, and brokers As mentioned earlier, messages are persisted by topics. What if the data volume in a topic is too large for a single server to handle?

One approach to solve this problem is called partition (sharding). As Figure 4.5 shows, we divide a topic into partitions and deliver messages evenly across partitions. Think of a partition as a small subset of the messages for a topic. Partitions are evenly distributed across the servers in the message queue cluster These servers that hold partitions are called brokers. The distribution of partitions among brokers is the key element to support high scalability. We can scale the topic capacity by expanding the number of partitions.

![Figure 4.5: Partitions](assets/fig_4_5.png)
*Figure 4.5: Partitions*

Each topic partition operates in the form ofa queue with the FIFO (first in, first out) mechanism. This means we can keep the order of messages inside a partition. Tie position of a message in the partition is called an offset.

When a message is sent by a producer, it is actually sent to one of the partitions for the topic. Each message has an optional message key (for example, a user's IL)), and all messages for the same message key are sent to the same partition. If the message key is absent, the message is randomly sent to one of the partitions.

When a consuntcr subscribes to a topic, it pulls data frotn one or tnorc 01 these When there are tnultiplc consumers subscribing to a topic, each consnrner is. responsible for a subset of' the partitions Cor the topic. "the consonwrs Cortn a consumer group for a topic.

Ibe Inessagc queue cluster with brokers and partitions is rcprcscntcd in Figure

![Figure 4.6: Message queue cluster](assets/fig_4_6.png)
*Figure 4.6: Message queue cluster*

Consumer group As mentioned earlier, we need to support both point-to-point and subscribe-publish mod_ els. A consumer group is a set of consumers, working together to consume messages from topics.

Consumers can be organized into groups. Each consumer group can subscribe to multiple topics and maintain its own consuming offsets. For example, we can group by use cases, one group for billing and the other for accounting.

The instances in the same group can consume traffic in parallel, as in Figure 4.7.

- Consumer group 1 subscribes to topic A.
- Consumer group 2 subscribes to both topics A and B.
- Topic A is subscribed by both consumer groups-I and group-2, which means the same message is consumed by multiple consumers. This pattern supports the subscribe/publish model.

![Figure 4.7: Consumer groups](assets/fig_4_7.png)
*Figure 4.7: Consumer groups*

However, there is one problem. Reading data in parallel improves the throughput, but the consumption order of messages in the same partition cannot be guaranteed. For example, if Consumer-I and Consumer-2 both read from Partition-I, we will not bc able to guarantee the message consumption order in Partition-I.

The good news is we can fix this by adding a constraint, that a single partition can only be consumed by one consumer in the same group. If' the number of consumers of a group is larger than the number of partitions ofa topic, some consumers will not get data from this topic. For example, in Figure 4.7, Consumer-3 in Consumer group-2 cannot consume messages from topic B because it is consumed by Consumer-4 in the same consumer group, already.

With this constraint, if we put all consumers in the same consumer group, then messages in the same partition are consumed by only one consumer, which is equivalent to the point-to-point model. Since a partition is the smallest storage unit, we can allocate enough partitions in advance to avoid the need to dynamically increase the number of partitions. To handle high scale, we just need to add consumers.

### High-level architecture

Figure 4.8 shows the updated high-level design.

![Figure 4.8: High-level design](assets/fig_4_8.png)
*Figure 4.8: High-level design*

Clients

- Producer: pushes messages to specific topics.
- Consumer group: subscribes to topics and consumes messages.

### Core service and storage

- Broker: holds multiple partitions. A partition holds a subset of messages for a topic.

. Storage:

o Data storage: messages are persisted in data storage in partitions.

0 State storage: consumer states arc managed by state storage o Metadata storage: configuration and properties oc topics arc persisted in meta. data storage.

- Coordination service:

o Service discovery: which brokers are alive. o Leader election: one of the brokers is selected as the active controller. There is only one active controller in the cluster. The active controller is responsible for assigning partitions. o Apache ZooKeeper [2] or etcd [3] are commonly used to elect a controller.

## Step 3 - Design Deep Dive

To achieve high throughput while satisfying the high data retention requirement, we made three important design choices, which we explain in detail now.

- We chose an on-disk data structure that takes advantage of the great sequential ac_ cess performance of rotational disks and the aggressive disk caching strategy ofmod_ ern operating systems.
- We designed the message data structure to allow a message to be passed from the producer to the queue and finally to the consumer, with no modifications. This minimizes the need for copying which is very expensive in a high volume and high traffic system.
- We designed the system to favor batching. Small 1/0 is an enemy of high throughput. So, wherever possible, our design encourages batching. The producers send messages in batches. The message queue persists messages in even larger batches. The consumers fetch messages in batches when possible. too.

### Data storage

Now let's explore the options to persist messages in more detail. In order to find the best choice, let's consider the traffic pattern of a message queue.

- Write-heavy, read-heavy.
- No update or delete operations. As a side note, a traditional message queue does not persist messages unless the queue falls behind, in which case there will be "delete' operations when the queue catches up. What we are talking about here is the persistence ofa data streaming platform.
- Predominantly sequential read/write access.

### Option 1: Database

The first option is to use a database.

- Relational database: create a topic table and write messages to the table as rows.
- NoSQL database: create a collection as a topic wrilc messages as docutncnts.

Databases can handle the storage requirenwnt. they are not ideal bccausc i' is hard to design a database that supports both write-heavy and readhavy access patterns at a large scale. The database solution does not fit our specific data usage patterns very well.

This means a database is not the best choice and could become a bottlcncck of the systeln.

### Option 2: Write-ahead log (WAL)

The second option is write-ahead log (WAL). WAL is just a plain file where new entries are appended to an append-only log. WAL is used in many systems, such as the redo log in MySQL [4] and the WAL in ZooKeeper.

We recommend persisting messages as WAL log files on disk. WAL has a pure sequential read/write access pattern. The disk performance of sequential access is very good Also, rotational disks have large capacity and they are pretty affordable.

As shown in Figure 4.9, a new message is appended to the tail of a partition, with a monotonically increasing offset. The easiest option is to use the line number of the log file as the offset. However, a file cannot grow infinitely, so it is a good idea to divide it into segments.

With segments, new messages are appended only to the active segment file. When the active segment reaches a certain size, a new active segment is created to receive new messages, and the currently active segment becomes inactive, like the rest of the nonactive segments. Non-active segments only serve read requests. Old non-active segment files can be truncated if they exceed the retention or capacity limit.

![Figure 4.9: Append new messages](assets/fig_4_9.png)
*Figure 4.9: Append new messages*

Segment files of the same partition are organized in a folder named Partition-{:parti tion-id}. The structure is shown in Figure 4.10.

![Figure 4.10: Data segment file distribution in topic partitions](assets/fig_4_10.png)
*Figure 4.10: Data segment file distribution in topic partitions*

A note on disk performance To meet the high data retention requirement, our design relies heavily on disk drives to hold a large amount of data. There is a common misconception that rotational disks are slow, but this is really only the case for random access. For our workload, as long as we design our on-disk data structure to take advantage of the sequential access pattern, the modern disk drives in a RAID configuration (i.e., with disks striped together for higher performance) could comfortably achieve several hundred MB/sec of read and write speed. This is more than enough for our needs, and the cost structure is favorable.

Also, a modern operating system caches disk data in main memory very aggressively, so much so that it would happily use all available free memory to cache disk data. WAL takes advantage of the heavy OS disk caching, too, as we described above.

### Message data structure

The data structure ofa message is key to high throughput. It defines the contract between the producers, message queue, and consumers. Our design achieves high performance by eliminating unnecessary data copying while the messages are in transit from the producers to the queue and finally to the consumers. If any parts of the system disagree on this contract, messages will need to be mutated which involves expensive copying. It could seriously hurt the performance of the system.

| Below is a sample schema of the message data | structure: |
| --- | --- |
| Field Name | Data Type |
| key | byte(J |
| value | byte[] |
| topic | string |
| parti tion | integer |
| offset | long |
| timestamp | long |
| size | integer |
| crc | integer |

*Table 4.1: Data schema of a message*

Message key The key of the message is used to determine the partition of the message. If the key is not defined, the partition is randornly chosen. Otherwise, the partition is chosen by hash(key) % numPartitions. If we need more (lcxibility. the producer can define its own mapping algorithm to choose partitions. Please note that the key is not equivalent to the partition number. *The key can bc a string or a number. It usually carries some business information. partition number is a concept in the message queue, which should not be explicitly cxposed to clients.

With a proper mapping algorithm, if the number of partitions changes, messages can still be evenly sent to all the partitions.

### Message value

The message value is the payload of a message. It can be plain text or a compressed binary block.

Reminder

The key and value of a message are different from the key-value pair in a key-value (K V) store. In the KV store, keys are unique, and we can find the value by key. In a message, keys do not need to be unique. Sometimes they are not even mandatory, and we don't need to find a value by key.

### Other fields of a message

- Topic: the name of the topic that the message belongs to.
- Partition: the ID of the partition that the message belongs to.
- Offset: the position of the message in the partition. We can find a message via the combination of three fields: topic, partition, offset.
- Timestamp: the timestamp of when this message is stored.
- Size: the size of this message.
- CRC: Cyclic redundancy check (CRC) is used to ensure the integrity of raw data.

To support additional features, some optional fields can be added on demand. For example, messages can be filtered by tags, if tags are part of the optional fields.

### Batching

Batching is pervasive in this design. We batch messages in the producer, the consumer, and the message queue itself Batching is critical to the performance of the system. In this section, we focus primarily on batching in the message queue. We discuss batching for producer and consumer in more detail, shortly Batching is critical to improving performance because:

cvpenqvc and larger of h/' q stem Both Icad to greater qcqncntl*l (I'Sk a bctltwcn throughput and IAtcncy. Tf the svqtern IS "here latency might bc more important. the qvqtem could he Disk performance will suffer a little blt In this a smaller batch size titned for throughput. 'here might need to be a higher number of partitions per make up for the Qower sequential disk write throughput. So far. we've covered the mam disk storage subsystem and its associated on-disk structure Now. let's switch gears and discuss the producer and consumer flows. we Will come back and finish the deep dive into the rest of the message queue.

### Producer flow

If a producer wants to send messages to a partition, which broker should it connect *The first option is to introduce a routing layer. All messages sent to the routing layer routed to the "correct" broker. If the brokers are replicated, the "correct" broker is the Icadcr rcplica. We will cover replication later.

Producer

Routing

Topic-A Topic-A Partition-I Partition-I

Broker-2 Broker-I

Figure 4.11; Routing layer

As shown in Figure 4.11, the producer tries to send messages to Partition-I of Topic- A.

1. The producer sends messages to the routing layer.
2. The routing layer reads the replica distribution planl from the metadata storage and caches it locally. When a message arrives, it routes the message to the leader replica of Partition-I, which is stored in Broker-I.

I Tie distribution of replicas for each partition is called a replica distribution plan

3. the leader replica receives the message and follower replicas pull data from the leader.
4. When "enough" replicas have synchronized the message, the leader commits the data

(persisted on disk), which means the data can be consunwd. Then it responds to the producer.

You might be wondering why we need both leader and follower replicas. The reason is fault tolerance. We dive deep into this process in the "In-sync replicas" section on page 113.

This approach works, but it has a few drawbacks:

- A new routing layer means additional network latency caused by overhead and additional network hops.
- Request batching is one of the big drivers of efficiency This design doesn't take that into consideration.

Figure 4.12 shows the improved design.

![Figure 4.12: Producer with buffer and routing](assets/fig_4_12.png)
*Figure 4.12: Producer with buffer and routing*

The routing layer is wrapped into the producer and a buffer component is added to the producer. Both can be installed in the producer as part of the producer client library This change brings several benefits:

- Fewer network hops mean lower latency.
- Producers can have their own logac to deterrnme which partition the message should be sent to.
- Batching buffers messages in memory and sends out larger batches in a single request. This increases throughput.

The choice of the batch size is a classic tradeoff between throughput and latency (Figure

4A3). With a large batch size, the throughput increases but latency is I lighcr, due to a longer wait time to accumulate the batch. With a small batch size. requests are sent sooner so the latency is lower, but throughput suffers, Producers can tune the batch based on use cases.

![Figure 4.13: The choice of the batch size](assets/fig_4_13.png)
*Figure 4.13: The choice of the batch size*

Consumer flow nie consumer specifies its offset in a partition and receives back a chunk of events beginning from that position. An example is shown in Figure 4.14.

![Figure 4.14: Consumer flow](assets/fig_4_14.png)
*Figure 4.14: Consumer flow*

Push vs pull An important question to answer is whether brokers should push data to consumers, or if consumers should pull data from the brokers.

### Push model

### Pros:

- Low latency. *the broker can push messages to the consumer irnmedialely upon rccciving them.

### Cons:

- If the rate of consumption falls below the rate of production, consumers could be overwhelmed.
- It is difficult to deal with consumers with diverse processing power because the brokers control the rate at which data is transferred.

### Pull model

### Pros:

- Consumers control the consumption rate. We can have one set of consumers process messages in real-time and another set of consumers process messages in batch mode. If the rate of consumption falls below the rate of production, we can scale out the consumers, or simply catch up when it can. The pull model is more suitable for batch processing. In the push model, the broker has no knowledge of whether consumers will be able to process messages immediately. If the broker sends one message at a time to the consumer and the consumer is backed up, new messages will end up waiting in the buffer. A pull model pulls all available messages after the consumer's current position in the log (or up to the configurable max size). It is suitable for aggressive batching of data.

### Cons:

- When there is no message in the broker, a consumer might still keep pulling data, wasting resources. To overcome this issue, many message queues support long polling mode. which allows pulls to wait a specified amount of time for new messages [6].

Based on these considerations, most message queues choose the pull model. Figure 4.15 shows the workflow of the consumer pull model.

![Figure 4.18: New consumer joins](assets/fig_4_18.png)
*Figure 4.18: New consumer joins*

1. Initially, only Consumer A is in the group. It consumes all the partitions and keeps the heartbeat with the coordinator.
2. Consumer B sends a request to join the group.
3. The coordinator knows it's time to rebalance, so it notifies all the consumers in the group in a passive way. When Consumer A's heartbeat is received by the coordinator, it asks Consumer A to rejoin the group.
4. Once all the consumers have rejoined the group, the coordinator chooses one ofthem as the leader and informs all the consumers about the election result.
5. Tie leader consumer generates the partition dispatch plan and sends it to the coor. dinator. Follower consumers ask the coordinator about the partition dispatch plan.
6. Consumers start consuming messages from newly assigned partitions.

Figure 4.19 shows the flow when an existing Consumer A leaves the group.

![Figure 4.19: Existing consumer leaves](assets/fig_4_19.png)
*Figure 4.19: Existing consumer leaves*

1. Consumer A and B are in the same consumer group.
2. Consumer A needs to be shut down, so it requests to leave the group.
3. The coordinator knows it's time to rebalance. When Consumer B's heartbeat is received by the coordinator, it asks Consumer B to rejoin the group.
4. The remaining steps are the same as the ones shown in Figure 4.18.

Figure 4.20 shows the flow when an existing Consumer A crashes.

![Figure 4.20: Existing consumer crashes](assets/fig_4_20.png)
*Figure 4.20: Existing consumer crashes*

I. Consumer A and B keep heartbeats with the coordinator.

2. Consumer A crashes, so there is no heartbeat sent from Consumer A to the coordinator. Since the coordinator doesn't get any heartbeat signal within a specified amount of time from Consumer A, it marks the consumer as dead.
3. The coordinator triggers the rebalance process.
4. The following steps are the same as the ones in the previous scenario.

Now that we finished the detour on producer and consumer flows, let's come back and finish the deep dive on the rest of the message queue broker.

### State storage

In the message queue broker, the state storage stores:

- Tie mapping between partitions and consumers.
- The last consumed offsets of consumer groups for each partition. As shown in Figure 4.21, the last consumed offset for consumer group-I is 6 and the offset for consumer group-2 is 13.

![Figure 4.21: Last consumed offset of consumer groups](assets/fig_4_21.png)
*Figure 4.21: Last consumed offset of consumer groups*

For example, as shown in Figure 4.21, a consumer in group-I consumes messages from the partition in sequence and commits the consumed offset 6. This means all the messages before and at offset 6 are already consumed. If the consumer crashes, another new consumer in the same group will resume consumption by reading the last consumed offset from the state storage.

### The data access patterns for consumer states are:

- Frequent read and write operations but the volume is not high.
- Data is updated frequently and is rarely deleted.
- Random read and write operations.
- Data consistency is important.

Lots of storage solutions can be used for storing the consumer state data. Considering the data consistency and fast read/write requirements, a KV store like ZooKeeper is a great choice. Kafka has moved the offset storage from ZooKeeper to Kafka brokers. Interested readers can read the reference material [8] to learn more.

### Metadata storage

The metadata storage stores the configuration and properties of topics, including a number of partitions, retention period, and distribution of replicas.

Metadata does not change frequently and the data volume is small, but it has a high consistency requirement. ZooKeeper is a good choice for storing metadata.

### ZooKeeper

By reading previous sections, you probably have already sensed that Zookeeper is very helpful for designing a distributed message queue. If you are not familiar with it, Zookeeper is an essential service for distributed systems offering a hierarchical key-value store. It is commonly used to provide a distributed configuration service, synchronization service, and naming registry Zookeeper is used to simplify our design as shown in Figure 4.22.

![Figure 4.22: ZooKeeper](assets/fig_4_22.png)
*Figure 4.22: ZooKeeper*

Let's briefly go over the change.

- Metadata and state storage are moved to ZooKeeper.
- The broker now only needs to maintain the data storage for messages,
- ZooKeeper helps with the leader election of the broker cluster.

### Replication

In distributed systems, hardware issues are common and cannot be ignored. Data gets lost when a disk is damaged or fails permanently, Replication is the classic solution to achieve high availability.

As in Figure 4.23, each partition has 3 replicas, distributed across different broker nodes.

For each partition, the highlighted replicas are the leaders and the others are followen Producers only send messages to the leader replica. The follower replicas keep pulling new messages from the leader Once messages are synchronized to enough replicas, the leader returns an acknowledgment to the producer. We will go into detail about how to define "enough" in the In-sync Replicas section on page 113.

![Figure 4.23: Rephcataon](assets/fig_4_23.png)
*Figure 4.23: Rephcataon*

*The distribution of replicas for each partition iS called a replica distribution plan For

example, the replica distribution plan in Figure can be described as:

- Partition-I of TopicuA: 3 replicas, leader in Broker l, followers in Broker" and
- Partition-2 of Topic-A: 3 replicas, leader in Broker O. followers in Broker A and 4;
- Partition-I of Topic-B: 3 replicas, leader in Broker-q, followers in Broker 4 and l.

Who makes the replica distribution plan? It works as follows; with the help of the coordination service, one of the broker nodes is elected as the leader. It generates the replica distribution plan and persists the plan in metadata storage. All the brokers now can work according to the plan.

If you are interested in knowing more about replications, check out "Chapter 5. Replication" of the book "Design Data-Intensive Applications" [9].

### In-sync replicas

We mentioned that messages are persisted in multiple partitions to avoid single node failure, and each partition has multiple replicas. Messages are only written to the leader, and followers synchronize data from the leader. One problem we need to solve is keeping them in sync.

In-sync replicas (ISR) refer to replicas that are "in-sync" with the leader. The definition of "in-sync" depends on the topic configuration. For example, if the value of replica.lag.max.messages is 4, it means that as long as the follower is behind the leader by no more than 3 messages, it will not be removed from ISR [10]. The leader is an ISR by default.

Let's use an example as shown in Figure 4.24 to shows how ISR works.

- 'The committed offset in the leader replica is 13. Two new messages are written to the leader, but not committed yet. Committed offset means that all messages before and at this offset are already synchronized to all the replicas in ISR.
- Replica-2 and replica-3 have fully caught up with the leader, so they are in ISR and can fetch new messages.
- Replica-4 did not fully catch up with the leader within the configured lag time, so it is not in ISR. When it catches up again, it can be added to ISR.

![Figure 4.24: How ISR works](assets/fig_4_24.png)
*Figure 4.24: How ISR works*

Why do we need ISR? The reason is that ISR reflects the trade-off between performance and durability. If producers don't want to lose any messages, the safest way to do that is to ensure all replicas are already in sync before sending an acknowledgment. But a slow replica will cause the whole partition to become slow or unavailable.

Now that we've discussed ISR, let's take a look at acknowledgment settings. Producers can choose to receive acknowledgments until the k number of ISRs has received the message, where k is configurable.

ACK=all

Figure 4.25 illustrates the case with ACK=all. With ACK=all, the producer gets an ACK when all ISRs have received the message. This means it takes a longer time to send a message because we need to wait for the slowest ISR. but it gives the strongest message durability.

![Figure 4.25: ACK=all](assets/fig_4_25.png)
*Figure 4.25: ACK=all*

ACK=I

With ACK=I, the producer receives an ACK once the leader persists the message. *The latency is improved by not waiting for data synchronization. If the leader fails immediately after a message is acknowledged but before it is replicated by follower nodes, then the message is lost. This setting is suitable for low latency systems where occasional data loss is acceptable.

![Figure 4.26: ACK=I](assets/fig_4_26.png)
*Figure 4.26: ACK=I*

ACK-O 'IIIC producer kccps sending nwssagcs to the Icadcr without waiting for any cdgnwnt, and it never rctrres. This method provides the lowest latency the potential message loss. This setting might be good for use cases like collecting mctri(; or logging data since data volume is high and occasional data loss is acceptable.

![Figure 4.27: ACK=O](assets/fig_4_27.png)
*Figure 4.27: ACK=O*

Configurable ACK allows us to trade durability for performance.

Now let's look at the consumer side. The easiest setup is to let consumers connect to a leader replica to consume messages. You might be wondering if the leader replica would be overwhelmed by this design and why messages are not read from ISRs. The reasons are:

- Design and operational simplicity.
- Since messages in one partition are dispatched to only one consumer within a consumer group, this limits the number of connections to the leader replica. The number of connections to the leader replicas is usually not large as long asa topic is not super hot.
- Ifa topic is hot. we can scale by expanding the number of partitions and consumers.

In some scenarios, reading from the leader replica rtught not be the best option For example, if a consumer IS located tn a different data center from the leader replica, the read performance suffers, In this case, it is worthwhile to enable consumers to read from the closest ISRs. Interested readers can check out the reference matenal about this [11]. ISR is very important. How does It determme if a rephca is ISR or not? Usually, the leader for every partition tracks the ISR list by lag every (iom itself] you are interested in detailed algoritlnns, you can find the impletnenlallons in reference materials [12) [13].

### Scalability

By now we have made great progress designing the distributed message queue system. In the next step, let's evaluate the scalability of different system components:

- Producers
- Consumers
- Brokers
- Partitions

### Producer

The producer is conceptually much simpler than the consumer because it doesn't need group coordination. The scalability of producers can easily be achieved by adding or removing producer instances.

### Consumer

Consumer groups are isolated from each other, so it is easy to add or remove a consumer group. Inside a consumer group, the rebalancing mechanism helps to handle the cases where a consumer gets added or removed, or when it crashes. With consumer groups and the rebalance mechanism, the scalability and fault tolerance of consumers can be achieved.

### Broker

Before discussing scalability on the broker side. let's first consider the failure recovery of brokers.

![Figure 4.28: Broker node crashes](assets/fig_4_28.png)
*Figure 4.28: Broker node crashes*

Let's use an example in Figure 4.28 to explain how failure recovery works.

I. Assume there are 4 brokers and the partition (replica) distribution plan is shown below:

- Partition-I of topic A: replicas in Broker-I (leader), 2, and 3.
- Partition-2 of topic A: replicas in Broker-2 (leader), 3, and 4.
- Partition-I of topic B: replicas in Broker-3 (leader), 4, and I.

2. Broker-3 crashes, which means all the partitions on the node are lost. F1he partition distribution plan is changed to:

- Partition-I of topic A: replicas in Broker-I (leader) and 2.
- Partition-2 of topic A: replicas in Broker-2 (leader) and 4.
- Partition-I of topic B: replicas in Broker-4 and 1.

3. Ibe broker controller detects Broker-3 is down and generates a new partition distribut ion plan for the remaining broker nodes:

- Partition-I of topic A: replicas in Broker-I (leader), 2, and 4 (new).
- Partition-2 of topic A: replicas in Brokere (leader), 4, and 1 (new).
- Partition-I of topic B: replicas in Broker-4 (leader), I, and 2 (new).

4. The new replicas work as followers and catch up with the leader.

To make the broker fault-tolerant, here are additional considerations:

- 'The minimum number oflSRs specifies how many replicas the producer must receive before a message is considered to be successfully committed. The higher the number, the safer. But on the other hand, we need to balance latency and safety
- If all replicas ofa partition are in the same broker node, then we cannot tolerate the failure of this node. It is also a waste of resources to replicate data in the same node. Therefore, replicas should not be in the same node.
- If all the replicas of a partition crash, the data for that partition is lost forever. When choosing the number of replicas and replica locations, there's a trade-off between data safety, resource cost, and latency. It is safer to distribute replicas across data centers, but this will incur much more latency and cost, to synchronize data between replicas. As a workaround, data mirroring can help to copy data across data centers, but this is out of scope. The reference material [14] covers this topic.

Now let's get back to discussing the scalability of brokers. The simplest solution would be to redistribute the replicas when broker nodes are added or removed.

However, there is a better approach. Tie broker controller can temporarily allow more replicas in the system than the number of replicas in the config file. When the newly added broker catches up, we can remove the ones that are no longer needed. Let's use an example as shown in Figure 4.29 to understand the approach.

![Figure 4.29: Add new broker node](assets/fig_4_29.png)
*Figure 4.29: Add new broker node*

1. The initial setup: 3 brokers, 2 partitions, and 3 replicas for each partition.
2. New Broker-4 is added. Assume the broker controller changes the replica distribution of Partition-2 to the broker (2, 3, 4). The new replica in Broker-4 starts to copy data from leader Broker-2. Now the number of replicas for Partition-2 is temporarily more than 3.
3. After the replica in Broker-4 catches up, the redundant partition in Broker-I is gracefully removed.

By following this process, data loss while adding brokers can be avoided. A similar process can be applied to remove brokers safely.

### Partition

For various operational reasons, such as scaling the topic, throughput tuning, balancing availability/ throughput, etc., we may change the number of partitions. When the number of partitions changes, the producer will be notified after it communicates with any broker, and the consumer will trigger consumer rebalancing. Therefore, it is safe for both the producer and consumer. Now let's consider the data storage layer when the number of partitions changes. As in Figure 4.30, we have added a partition to the topic.

![Figure 4.30: Partition increase](assets/fig_4_30.png)
*Figure 4.30: Partition increase*

- Persisted messages are still in the old partitions, so there's no data migration.
- After the new partition (partition-3) is added, new messages will be persisted in all

3 partitions.

So it is straightforward to scale the topic by increasing partitions.

### Decrease the number of partitions

Decreasing partitions is more complicated, as illustrated in Figure 4.31.

![Figure 4.31: Partition decrease](assets/fig_4_31.png)
*Figure 4.31: Partition decrease*

- Partition-3 is decommissioned so new messages are only received by the remaining partitions (partition-I and partition-2).
- The decommissioned partition (partition-3) cannot be removed immediately because data might be currently consumed by consumers for a certain amount of time. Only after the configured retention period passes, data can be truncated and storage space is freed up. Reducing partitions is not a shortcut to reclaiming data space.
- During this transitional period (while partition-3 is decommissioned), producers only send messages to the remaining 2 partitions, but consumers can still consume from all 3 partitions. After the retention period of the decommissioned partition expires, consutncv groups nccd rebalancing.

### Data delivery semantics

Now that we understand the different components of a distributed message qneue, let,q discuss different delivery semantics: at-most once, at-least once, and exactly once.

### At-most once

As the name suggests, at-most once means a message will be delivered not more than once. Messages may be lost but are not redelivered. This is how at-most once delivery works at the high level.

The producer sends a message asynchronously to a topic without waiting for an acknowledgment (ACK=O). If message delivery fails, there is no retry.

- Consumer fetches the message and commits the offset before the data is processed If the consumer crashes just after offset commit, the message will not be consumed.

![Figure 4.32: At-most once](assets/fig_4_32.png)
*Figure 4.32: At-most once*

It is suitable for use cases like monitoring metrics, where a small amount of data loss is acceptable.

### At-least once

With this data delivery semantic, it's acceptable to deliver a message more than once, but no message should be lost. Here is how it works at a high level.

- Producer sends a message synchronously or asynchronously with a response callback, setting ACK=I or ACK=all, to make sure messages are delivered to the broker If the message delivery fails or timeouts. the producer will keep retrying.
- Consumer fetches the message and commits the offset only after the data is successfully processed. Ifthe consumer falls to process the message. it Will re-consume the message so there won't be data loss. On the other hand, if a consumer processes the message but fails to commit the offset to the broker. the message Will be re-consumed when the consumer restarts. resulting in duplicates.
- A message might be delivered more than once to the brokers and consumers.

![Figure 4.33: At-Ica.st once](assets/fig_4_33.png)
*Figure 4.33: At-Ica.st once*

Use cases: With at-least once, messages won't be lost but the same message might bc delivered multiple times. While not ideal from a user perspective, at-least once delivery semantics are usually good enough for use cases where data duplication is not a big issue or deduplication is possible on the consumer side. For example, with a unique key in each message, a message can be rejected when writing duplicate data to the database.

### Exactly once

Exactly once is the most difficult delivery semantic to implement. It is friendly to Users, but it has a high cost for the system's performance and complexity.

![Figure 4.34: Exactly once](assets/fig_4_34.png)
*Figure 4.34: Exactly once*

Use cases: Financial-related use cases (payment, trading, accounting, etc.). Exactly once is especially important when duplication is not acceptable and the downstream service or third party doesn't support idempotency

### Advanced features

In this section, we talk briefly about some advanced features, such as message filtering, delayed messages, and scheduled messages.

### Message filtering

A topic is a logical abstraction that contams messages of the same type. However, some consumer groups may only want to consume messages of certain subtypes. For example. the ordering system sends all the acuvities about the order to a topic. but the payment system only cares about messages related to checkout and refund.

One option is to build a dedicated topc for the payment system and another topic for the ordering system This method IS sunple. but Jt nught ratse some concerns.

- What if other systems ask for different subtypes of messages? Do we need to build dedicated topics for every sangle consumer request?
- It is a waste of resources to save the same messages on different topics.

The producer needs to change every tune a new consumer requirement comes, as the producer and consumer are now tightly coupled.

Therefore. we need to resolve this requirement using a different approach. Luckily, message filtering comes to the rcscuc. A narvc solution for message filtering is that the consumer fctchcs the full set Of and filters out unnecessary messages during processing time. flexible but introduces unnecessary traffic that will affect system performance.

A better solution is to filter messages on the broker side so that consumers will only get messages they care about. Implementing this requires some careful consideration. Ifdata filtering requires data decryption or deserialization, it will degrade the performance of the brokers. Additionally. if messages contain sensitive data, they should not be readable in the message queue. Therefore, the filtering logic in the broker should not extract the message payload. It is better to put data used for filtering into the metadata of a message, which can be efficiently read by the broker. For example, we can attach a tag to each message. With a message tag, a broker can filter messages in that dimension. If more tags are attached, the messages can be filtered in multiple dimensions. Therefore, a list of tags can support most of the filtering requirements. To support more complex logic such as mathematical formulae, the broker will need a grammar parser or a script executor, which might be too heavyweight for the message queue. With tags attached to each message, a consumer can subscribe to messages based on the specified tag, as shown in Figure 4.35. Interested readers can refer to the reference material [15).

![Figure 4.35: Message filtenng by tags](assets/fig_4_35.png)
*Figure 4.35: Message filtenng by tags*

Delayed messages & scheduled messages Sometimes you want to delay the delivery of messages to a consumer for a specified period of time. For example. an order should be closed If not paid within 30 rrunutes after the order is created. A delayed verification message (check If the payment ts completed) IS sent immediately but is delivered to the consumer 30 rtunutes later. When the consumer receives the message. it checks the payment status. If the payment iS not completed. the order will be closed. Otherwtse. the message mll be ignored Different from sending instant messages. we can send delayed messages to temporary storage on the broker Side instead of to the toptcs immediately. and then deliver them to the topics when time's up. The high-level destgn for this ts shown tn Figure 4.36.

![Figure 4.36: Delayed messages](assets/fig_4_36.png)
*Figure 4.36: Delayed messages*

Core components of the system include the temporary storage and the timing function.

- The temporary storage can be one or more special message topics.
- The timing function is out of scope, but here are 2 popular solutions: o Dedicated delay queues with predefined delay levels [16]. For example, RocketMQ doesn't support delayed messages with arbitrary time precision, but delayed messages with specific levels are supported. Message delay levels are Is, 5s, IOS, 30s, 1m, 2m, 3m, 4m, 6m, 8m, 9m, 10m, 20m, 30m, lh, and 2h.

o Hierarchical time wheel [17).

A scheduled message means a message should be delivered to the consumer at the scheduled time. The overall design is very similar to delayed messages.

## Step 4 - Wrap Up

In this chapter, we have presented the design of a distributed message queue with some advanced features commonly found in data streaming platforms. If there is extra time at the end of the interview, here are some additional talking points:

- Protocol: it defines rules, svntax. and APIs on how to exchange information and transfer data between different nodes. In a distributed message queue, the protocol should be able to:

o Cover all the actmues such as production. consumption. heartbeat. etc. o Effectively transport data With large volumes. o Verify the integrity and correctness of the datm Some popular protocols tnclude Advanced Message Queuing Protocol (AMQP) (181 and Kafka protocol 19).

If sotnc Inessagcs cannot bc ct Ret constnnptlon. to rctrv the operation. In order not to block mcssagcs. how we the operation after a certain time period? One idea is to send failed dedicated retry topic. so they can be consutned later

- Historical data archive. Assume there is a time-based or capacity-based 10K retention mechanism. If a consumer needs to replay some historical mcssagcs that are already truncated, how can we do it? One possible solution is to use storage systems With large capacities, such as HDFS [20] or object storage, to store historical data.

Congratulations on getting this far! Now give yourself a pat on the back. Good job!

## Chapter Summary

prod"/ x•rq send mr•qqageq to consumers consutne tnesqagcq from the msg. queue fitnctional req messages can be repeatedly cons•trned tnessnge ordering step 1 configurable throughput and latency non-functional req scalable persistent and durable point-to-point message models publish-subscribe topics, partitions, brokers step 2 producer consumer consumer group data storage broker high-level design state storage metadata storage Message Queue data storage coordination service message data structure batching producer flow push model consumer flow pull model step 3 consumer rebalancing state storage, metadata storage replication in •sync replicas scalability at •most once delivery semantics at-least once step 4

## wrap up

exactly once https en /, eom

C •nd performance https: delivcrvlmagcq , 'pg.

h•.tps kafV•a apache org documentation

2 m-urrntAt)on https: kaf\a.apache.orz 20 documentation

Regurres Zookeeper. https: ' jtowardsdatascience.com/kafka erg, requires- zookeeper-ehti'tÄS62104. Martin Kieppmann Replication. In Destgning Data-intensive Applications ORe111v Media. 2017.

ISR in Apache Kan-a- https: pache-katia-reallv-meanhtml [1]I Global map in a geographic Coordinate Reference System. https://cwiki-apacher, confluence display KAFKA —closest—replica.

- [12] Hands-free Kalka Replication- https:/]www.confluent.io/blog/hands-free-kaflr.a eplicahon-a-lesson-in-operational-simplicity/.
- [13] Raffa high watermark https::xongxinblog.wordpress.com/2016/07/29kafra-hig h - wzterma.rk
- [14] Kati-a mirroring. https:ycwikiapache.org/confluence/pages/viewpage.action+pag eld=27S46330.
- [15] Message filtering in RocketMQdtree. https:/,partners-intl.aliyun.com/help,'doc-de tail 29543-htlll
- [16] Scheduled messages and delayed messages in Apache RocketMQ. https://partners -intl-alivun-comhelp 'doc-detail'43349.htm
- [17] Hashed and hierarchical timing wheels. http://www.cs.columbiaedu/-nahumw69 9S papers sosp87-timing-wheels.pdf.
- [18] Advanced Message Queuing Protocol. https:!/en.wikipedia.org/wiküAdvanced_M essage_Queuing_ProtocoL
- [19] Kafka protocol guide. https:/(kafka-apache.org/protocol-

### 128 Chapter 4. Distrbuted Message Queue

- [20] LII)FS. https://hadoop.apache.org/docs/rl.2.1/hdfk design httnl.
