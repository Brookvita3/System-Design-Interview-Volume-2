---
title: "Chapter 6: Ad Click Event Aggregation"
book: "System Design Interview - Volume 2"
type: chapter
chapter: 6
pdf_pages: "163–198"
aliases:
  - "Ad Click Event Aggregation"
  - "Ch 6 - Ad Click Event Aggregation"
tags:
  - system-design
  - sdi-vol2
  - streaming
  - analytics
related:
  - "[[04-distributed-message-queue]]"
  - "[[05-metrics-monitoring-and-alerting-system]]"
---

# Chapter 6: Ad Click Event Aggregation

> [!info] Navigation
> ← [[05-metrics-monitoring-and-alerting-system|Ch 5: Metrics Monitoring and Alerting System]] | [[README|Table of Contents]] | [[07-hotel-reservation-system|Ch 7: Hotel Reservation System]] →
> Source PDF: [[System Design Interview Vol2 PDF.pdf#page=163|Pages 163–198]]

With the rise of Facebook, YouTube, TikTok, and the online media economy, digital advertising is taking an ever-bigger share of the total advertising spending. As a result, tracking ad click events is very important. In this chapter, we explore how to design an ad click event aggregation system at Facebook or Google scale.

Before we dive into technical design, let's learn about the core concepts of online advertising to better understand this topic. One core benefit of online advertising is its measurability, as quantified by real-time data.

Digital advertising has a core process called Real-Time Bidding (RTB), in which digital advertising inventory is bought and sold. Figure 6.1 shows how the online advertising process works.

![Figure 6.1: RTB process](assets/fig_6_1.png)
*Figure 6.1: RTB process*

The speed of the RTB process is important as it usually occurs in less than a second. Data accuracy is also very important. Ad click event aggregation plays a critical role in measuring the effectiveness of online advertising, which essentially impacts how much money advertisers pay. Based on the click aggregation results, campaign managers can control the budget or adjust bidding strategies, such as changing targeted audience groups, keywords, etc. The key metrics used in online advertising, including clickthrough rate (CTR) [IJ and conversion rate (CVR) [2], depend on aggregated ad click data.

## Step 1 - Understand the Problem and Establish Design Scope

The following set of questions helps to clarify requirements and narrow down the scope.

**Candidate:** What is the format of the input data?

**Interviewer:** It's a log file located in different servers and the lalcsl IF k appended to the end of the log file. The event has the following cl ick_timestamp. user-id, ip, and country.

**Candidate:** WhaCs the data volume?

**Interviewer:** I billion ad clicks per day and 2 million ads in total. "IIIC number of ad click events grows 30% year-over-year.

**Candidate:** What are some of the most important queries to support

**Interviewer:** The system needs to support the following 3 queries:

- Return the number of click events for a particular ad in the last AI nunutes.
- Return the top 100 most clicked ads in the past 1 minute. Both parameters should configurable. Aggregation occurs every minute.
- Support data filtering by ip, user_id, or country for the above two queries.

**Candidate:** Do we need to worry about edge cases? I can think of the following:

- There might be events that arrive later than expected.
- There might be duplicated events.
- Different parts of the system might be down at any time, so we need to consider system recovery.

Interviewer. That's a good list. Yes, take these into consideration.

**Candidate:** What is the latency requirement?

**Interviewer:** A few minutes of end-to-end latency. Note that latency requirements for RTB and ad click aggregation are very different. While latency for R TB is usually less than one second due to the responsiveness requirement, a few minutes of latency IS acceptable for ad click event aggregation because it is primarily used for ad billing and reporting.

With the information gathered above, we have both functional and non-functional requirements.

### Functional requirements

- Aggregate the number of clicks of ad_id in the last M minutes.
- Return the top 100 most clicked ad_id every minute.
- Support aggregation filtering by different attributes.
- Dataset volume is at Facebook or Google scale (see the back-of-envelope estimation section below for detailed system scale requirements).

### Non-functional requirements

- Correctness of the aggregation result is important as the data used for RTB and ads billing.
- Properly handle delayed or duplicate events.
- Robustness. The system should be resilient to partial failures.
- Latency requirement. End-to-end latency should be a few minutes, at most,

### Back-of-the-envelope estimation

Let's do an estimation to understand the scale of the system and the potential challenges we will need to address.

- 1 billion DAU (Daily Active Users).
- Assume on average each user clicks 1 ad per day. That's 1 billion ad click events per day.
- $\text{Ad click QPS} = \dfrac{10^9\text{ events}}{10^5\text{ seconds in a day}} = 10{,}000$
- Assume peak ad click QPS is 5 times the average number. Peak QPS = 50,000 QPS.
- Assume a single ad click event occupies 0.1KB storage. Daily storage requirement is: $0.1\text{KB} \times 1\text{ billion} = 100\text{GB}$. The monthly storage requirement is about 3TB.

## Step 2 - Propose High-level Design and Get Buy-in

In this section, we discuss query API design, data model, and high-level design.

### Query API design

The purpose of the API design is to have an agreement between the client and the server. In a consumer app, a client is usually the end-user who uses the product. In our case, however, a client is the dashboard user (data scientist, product manager, advertiser, etc.) who runs queries against the aggregation service.

Let's review the functional requirements so we can better design the APIs:

- Aggregate the number of clicks of ad-id in the last M minutes.
- Return the top N most clicked ad-ids in the last M minute.
- Support aggregation filtering by different attributes.

We only need two APIs to support those three use cases because filtering (the last requirement) can be supported by adding query parameters to the requests.

API 1: Aggregate the number of clicks of ad_id in the last M minutes.

| API | Detail |
| --- | --- |
|  | Return aggregated event count for |
| GET /v1/ads/{:ad_id}/aggregated-count |  |
|  | a given ad-id |

*Table 6.1: API for aggregating the number of clicks*

Request parameters are:

Field Description from Start minute (default now minus I minute) to End minute (default is now) An identifier for different filtering strategics. IA long filter example, filter = 001 filters out non-US clicks Request parameters for /vl lads/ {: ad_id} /aggrega Table 6.2:

### Response:

| Field | Description |  |
| --- | --- | --- |
| ad_id | The identifier of the ad | st ring |
|  | The aggregated count between the start and end |  |
| count |  | long |
|  | minutes |  |

*Table 6.3: Response for /vl /ads/{:ad-id}/aggregated_count*

| API 2: Return top N most clicked ad_ids | in the last LI minutes |
| --- | --- |
| API | Detail |
|  | Return top N most clicked ads in the |
| GET /v1/ads/popular_ads |  |
|  | last M minutes |

*Table 6.4: API for /vl /ads/popular_ads*

Request parameters are:

| Field | Description | Type |
| --- | --- | --- |
| count | Top N most clicked ads | integer |
| window | "The aggregation window size (M) in minutes | integer |
| filter | An identifier for different filtering strategies | long |

*Table 6.5: Request parameters for /vl /ads/popular_ads*

Response:

| Field | Description | Type |
| --- | --- | --- |
| ad-ids | A list of the most clicked ads | array |

*Table 6.6: Response for /v1/ads/popular_ads*

Data model

There are two types of data in the system: raw data and aggregated data. Raw data

Below shows what the raw data looks like in log files:

```text
[AdClickEvent] ad001, 2021-01-01 00:00:01, user 1, 207.148.22.22, USA
```

Table 6.7 lists what the data fields look like in a structured way. Data is scattered on different application servers.

| ad id | click _ timestamp | user id | ip | country |
| --- | --- | --- | --- | --- |
| ad001 | 2021-01-01 | userl | 207.148.22.22 | USA |
| adOß1 | 2021-01-01 00:00:02 | userl | 207.148.22.22 | USA |
| adB82 | 2021-01-01 00:00:02 | user2 | 209.153.56.11 | USA |

*Table 6.7: Raw data*

Aggregated data Assume that ad click events are aggregated every minute. Table 6.8 shows the aggregated result.

| ad id | click minute | count |
| --- | --- | --- |
| adBB1 | 202101010000 | 5 |
| adB01 | 202101010001 | 7 |

*Table 6.8: Aggregated data*

To support ad filtering, we add an additional field called filter_id to the table. Records with the same ad_id and click-minute are grouped by filter-id as shown in Table 6.9, and filters are defined in Table 6.10.

| ad id | click_minute | filter_id | count |
| --- | --- | --- | --- |
| adB81 | 202101010000 | 0012 | 2 |
| ad881 | 202101010000 | 0023 | 3 |
| ad801 | 202101010001 | 0012 | 1 |
| adOB1 | 202101010001 | 8023 |  |

*Table 6.9: Aggregated data with filters*

| filter_id | region | ip | user_id |
| --- | --- | --- | --- |
| 0812 | US | 0012 |  |
| 0813 |  | 0023 | 123.1.2.3 |

*Table 6.10: Filter table*

To support the query to return the top N most clicked ads in the last M minutes, the following structure is used.

Rav data onw -A.zve•gated data

- SZE,E':

aggregated

- a-s to something is to data- after the is
- be gored •eL The data size the rav Z: rav directlv verv ineffciezt- To reÆ cn data usuaLv don-t need to query razis OZ rav data could be znved to cold storage to
- data data it is turd for query performance.

the rigM dazbase to choosing rizH d±abase, we need to evaluate the following:

- dc•es data Bok l&e? Is data relational? Is it a document or a blob?
- is red-heaty, 'Tile-heavy, or both?
- rzede&?
- rely cn r:æ.ny onlirr processing (OLAP) functions [3] like COT-STI

Let's examine the raw data first. Even though we don't need to query the raw data during normal operations, it is useful for data scientists or machine learning engineers to study user response prediction, behavioral targeting, relevance feedback, etc. [4].

As shown in the back of the envelope estimation, the average write QPS is 10,()()0, and the peak QPS can be 50,()()0, so the system is write-heavy. On the read side, raw data is used as backup and a source for recalculation, so in theory, the read volume is low.

Relational databases can do the job, but scaling the write can be challenging. NoSQL databases like Cassandra and InfluxDB are more suitable because they are optimized for write and time-range queries.

Another option is to store the data in Amazon S3 using one of the columnar data formats like ORC [5], Parquet [6], or AVRO [7]. We could put a cap on the size of each file (say, IOGB) and the stream processor responsible for writing the raw data could handle the file rotation when the size cap is reached. Since this setup may be unfamiliar for many, in this design we use Cassandra as an example.

For aggregated data, it is time-series in nature and the workflow is both read and write heavy. This is because, for each ad, we need to query the database every minute to display the latest aggregation count for customers. This feature is useful for auto-refreshing the dashboard or triggering alerts in a timely manner. Since there are two million ads in total, the workflow is read-heavy. Data is aggregated and written every minute by the aggregation service, so it's write-heavy as well. We could use the same type of database to store both raw data and aggregated data.

Now we have discussed query API design and data model, let's put together the high-level design.

### High-level design

In real-time big data [8] processing, data usually flows into and out of the processing system as unbounded data streams. The aggregation service works in the same way; the input is the raw data (unbounded data streams), and the output is the aggregated results (see Figure 6.2).

![Figure 6.2: Aggregation workflow](assets/fig_6_2.png)
*Figure 6.2: Aggregation workflow*

Asynchronous processing The design we currently have is synchronous. This is not good because the capacity of producers and consumers is not always equal. Consider the following case; if there is a sudden increase in traffic and the number of events produced is far beyond what consumers can handle, consumers might get out-of-memory errors or experience an unexpected shutdown. If one component in the synchronous link is down. the whole system stops working.

A common solution is to adopt a message queue (Kafka) to decouple producers and con. sumers. This makes the whole process asynchronous and producers/consurncr.s can be scaled independently.

Putting everything we have discussed together, we come up wit h the high-lcvcl design as shown in Figure 6.3. Log watcher, aggregation service, and database are decoupled by two message queues. The database writer polls data from the message queue, transforms the data into the database format. and writes it to the database.

![Figure 6.3: High-level design](assets/fig_6_3.png)
*Figure 6.3: High-level design*

What is stored in the first message queue? It contains ad click event data as shown in Table 6.13.

![Table 6.13: Data in the first message queue](assets/tab_6_13.png)
*Table 6.13: Data in the first message queue*

What is stored in the second message queue? the second message queue contains two types of data:

1. Ad click counts aggregated at per-minute granularity.

![Table 6.14: Data in the second message queue](assets/tab_6_14.png)
*Table 6.14: Data in the second message queue*

2. Top .N most clicked ads aggregated at granularity.

![Table 6.15: Data in the second message queue](assets/tab_6_15.png)
*Table 6.15: Data in the second message queue*

You might be wondering Why we don't write the aggregated results to the database directlv. The short answer is that we need the second message queue like Kafka to achieve end-to-end exactly once semantics (atomic commit) [9].

![Figure 6.4: End-to-end exactly once](assets/fig_6_4.png)
*Figure 6.4: End-to-end exactly once*

Next, let's dig into the details of the aggregation service.

### Aggregation service

The MapReduce framework is a good option to aggregate ad click events. The directed acyclic graph (DAG) is a good model for it [10]. The key to the DAG model is to break down the system into small computing units, like the Map/Aggregate/Reduce nodes, as shown in Figure 6.5.

![Figure 6.5: Aggregation service](assets/fig_6_5.png)
*Figure 6.5: Aggregation service*

Each node is responsible for one single task and it sends the processing result to its downstream nodes,

### Map node

A Map node reads data from a data source, and then filters and transforms the data. For example, a Map node sends ads with ad_id %2 = () to node 1, and the other ads go to node 2, as shown in Figure 6.6.

![Figure 6.6: Map operation](assets/fig_6_6.png)
*Figure 6.6: Map operation*

You might be wondering why we need the Map node. An alternative option is to set up Kafka partitions or tags and let the aggregate nodes subscribe to Kafka directly. This works, but the input data may need to be cleaned or normalized, and these operations can be done by the Map node. Another reason is that we may not have control over how data is produced and therefore events with the same ad-id might land in different Kafka partitions.

### Aggregate node

An Aggregate node counts ad click events by ad—id in memory every minute. In the MapReduce paradigm, the Aggregate node is part of the Reduce. So the map-aggregatereduce process really means map-reduce-reduce.

### Reduce node

A Reduce node reduces aggregated results from all "Aggregate" nodes to the final result. For example, as shown in Figure 6.7, there are three aggregation nodes and each contains the top 3 most clicked ads within the node. The Reduce node reduces the total number of most clicked ads to 3.

![Figure 6.7: Reduce node](assets/fig_6_7.png)
*Figure 6.7: Reduce node*

The DAG model represents the well-known MapReduce paradigm. It is designed to take big data and use parallel distributed computing to turn big data into little- or regular-sized data.

In the DAG model, intermediate data can be stored in memory and different nodes com. municate with each other through either TCP (nodes running in different processes) shared memory (nodes running in different threads).

### Main use cases

Now that we understand how MapReduce works at the high level, let's take a look at how it can be utilized to support the main use cases:

- Aggregate the number of clicks of ad-id in the last M mms.
- Return top N most clicked ad-ids in the last AT minutes.
- Data filtering.

### Use case I: aggregate the number of clicks

As shown in Figure 6.8, input events are partitioned by ad_id (ad-id %3) in Map nodes and are then aggregated by Aggregation nodes.

![Figure 6.8: Aggregate the number of clicks](assets/fig_6_8.png)
*Figure 6.8: Aggregate the number of clicks*

Use case 2: return top N most clicked ads Figure 6.9 shows a simplified design of getting the top 3 most clicked ads, which can be extended to top N. Input events are mapped using ad_id and each Aggregate node maintains a heap data structure to get the top 3 ads within the node efficiently. In the last step, the Reduce node reduces 9 ads (top 3 from each aggregate node) to the top 3 most clicked ads every minute.

![Figure 6.9: Return top N most clicked ads](assets/fig_6_9.png)
*Figure 6.9: Return top N most clicked ads*

Use case 3: data filtering

To support data filtering like "show me the aggregated click count for ad001 within the USA only", we can pre-define filtering criteria and aggregate based on them. For example, the aggregation results look like this for ad0B1 and ad0B2:

| ad id | click_minute | country | count |
| --- | --- | --- | --- |
| adB81 | 202101010001 | USA | IOO |
| ad8Bl | 202101010001 | GPB |  |
| adOB1 | 202101010001 | others |  |
|  | 202101010001 | USA | IO |
| ad002 | 202101010001 | GPB | 25 |
| ad082 | 202101010001 | others | 12 |

*Table 6.16: Aggregation results (filter by count ry)*

This technique is called the star schema [11], which is widely used in data warehouse; The filtering fields are called dimensions. This approach has the föllowi ng benefits:

- It is simple to understand and build.
- The current aggregation service can be reused to create more dimensions in the star schema. No additional component is needed.
- Accessing data based on filtering criteria is fast because the result is pre-calculatd

A limitation with this approach is that it creates many more buckets and records, espe cially when we have a lot of filtering criteria.

## Step 3 - Design Deep Dive

### In this section, we will dive deep into the following:

- Streaming vs batching
- Time and aggregation window
- Delivery guarantees
- Scale the system
- Data monitoring and correctness
- Final design diagram
- Fault tolerance

### Streaming vs batching

The high-level architecture we proposed in Figure 6.3 is a type of stream processing system. Table 6.17 shows the comparison of three types of systems [12]:

Services Streaming system Batch system (Online (near real-time (offline system) system) system) Respond to No rcsponse to the No response to the the client Responsiveness client ncedcd client needed quickly Bounded input with Input has no finite size. A large User requests boundary (infinitc Input amount of data streams) Materialized views, Materialized views, Responses to aggregated metrics, aggregated metrics, Output clients etc. etc. Availability, Performance 'Throughput, latency Throughput

|  | Online |  |  |
| --- | --- | --- | --- |
| Example |  | MapReduce | Plink [13] |
|  | shopping |  |  |

*Table 6.17: Comparison of three types of systems*

In our design, both stream processing and batch processing are used. We utilized stream processing to process data as it arrives and generates aggregated results in a near realtime fashion. We utilized batch processing for historical data backup.

For a system that contains two processing paths (batch and streaming) simultaneously, this architecture is called lambda [14). A disadvantage of lambda architecture is that you have two processing paths, meaning there are two codebases to maintain. Kappa architecture [15], which combines the batch and streaming in one processing path, solves the problem. The key idea is to handle both real-time data processing and continuous data reprocessing using a single stream processing engine. Figure 6.10 shows a comparison of lambda and kappa architecture.

![Figure 6.10: Lambda and Kappa architectures](assets/fig_6_10.png)
*Figure 6.10: Lambda and Kappa architectures*

Our high-level design uses Kappa architecture, where the reprocessing of historical data also goes through the real-time aggregation service. See the "Data recalculation" section below for details.

### Data recalculation

Sometimes we have to recalculate the aggregated data, also called historical data replay. For example, if we discover a major bug in the aggregation service, we would need to recalculate the aggregated data from raw data starting at the point where the bug was introduced. Figure 6.11 shows the data recalculation flow:

1. The recalculation service retrieves data from raw data storage. This is a batched job.
2. Retrieved data is sent to a dedicated aggregation service so that the real-time processing is not impacted by historical data replay.
3. Aggregated results are sent to the second message queue, then updated in the aggregation database.

![Figure 6.11: Recalculation service](assets/fig_6_11.png)
*Figure 6.11: Recalculation service*

The recalculation process reuses the data aggregation service but uses a different data source (the raw data).

### Time

We need a timestamp to perform aggregation. The timestamp can be generated in two different places:

- Event time: when an ad click happens.
- Processing time: refers to the system time of the aggregation server that processes the click event.

Due to network delays and asynchronous environments (data go through a message queue), the gap between event time and processing time can be large. As shown in Figure 6.12, event 1 arrives at the aggregation service very late (5 hours later).

![Figure 6.12: Late events](assets/fig_6_12.png)
*Figure 6.12: Late events*

If event time is used for aggregation, we have to deal with delayed events. If processing time is used for aggregation, the aggregation result may not be accurate. There is no perfect solution, so we need to consider the trade-offs.

|  | Pros | Cons |
| --- | --- | --- |
|  |  | It dcpcnds on the timestamp |
|  | Aggregation results are more | generated on the client-side. |
| Event | accurate because the client | Clients might have the wrong |
| time | knows exactly when an ad is | time, or the timestamp might |
|  | clicked | bc generated by malicious |
|  |  | users |
|  |  | Ilu timestamp is not accurate |
| Processing | Server timestamp is more |  |
|  |  | if an event reaches the system |
| time | reliable |  |
|  |  | at a much later time |

*Table 6.18: Event time vs processing time*

Since data accuracy is very important, we recommend using event time for aggregation How do we properly process delayed events in this case? A technique called "watermark' is commonly utilized to handle slightly delayed events.

In Figure 6.13, ad click events are aggregated in the one-minute tumbling window (see the "Aggregation window" section on page 177 for more details). If event time is used to decide whether the event is in the window, window 1 misses event 2, and window 3 misses event 5 because they arrive slightly later than the end of their aggregation windowse

![Figure 6.13: Miss events in an aggregation window](assets/fig_6_13.png)
*Figure 6.13: Miss events in an aggregation window*

One way to mitigate this problem is to use "watermark" (the extended rectangles in Figure 6.14), which is regarded as an extension of an aggregation window. This improves the accuracy of the aggregation result. By extending an extra 15 second (adjustable) aggregation window, window I is able to include event 2, and window 3 is able to include event 5.

The value set for the watermark depends on the business requirement. A long watermark could catch events that arrive very late, but it adds more latency to the system. A short watermark means data is less accurate, but it adds less latency to the system.

![Figure 6.14: Watermark](assets/fig_6_14.png)
*Figure 6.14: Watermark*

Notice that the watermark technique does not handle events that have long delays. We can argue that it is not worth the return on investment (ROI) to have a complicated design for low probability events. We can always correct the tiny bit of inaccuracy with end-of-day reconciliation (see "Reconciliation" section on page 189). One trade-off to consider is that using watermark improves data accuracy but increases overall latency, due to extended wait time.

### Aggregation window

According to the "Designing data-intensive applications" book by Martin Kleppmann (161, there are four types of window functions: tumbling window (also called fixed window), hopping window, sliding window, and session window. We will discuss the tumbling window and sliding window as they are most relevant to our system.

In the tumbling window (highlighted in Figure 6.15), time is partitioned into same-length, non-overlapping chunks. The tumbling window is a good fit for aggregating ad click events every minute (use case 1).

![Figure 6.15: Tumbling window](assets/fig_6_15.png)
*Figure 6.15: Tumbling window*

In the sliding window (highlighted in Figure 6.16), events are grouped within a window that slides across the data stream, according to a specified interval. A sliding window can be an overlapping one. This is a good strategy to satisfy our second use case; to get the top N most clicked ads during the last M minutes.

![Figure 6.16: Sliding window](assets/fig_6_16.png)
*Figure 6.16: Sliding window*

Delivery guarantees Since the aggregation result is utilized for billing, data accuracy and completeness are very important. The system needs to be able to answer questions such as:

- How to avoid processing duplicate events?
- How to ensure all events are processed?

Message queues such as Kafka usually provide three delivery semantics: at-most once, at-least once, and exactly once.

Which delivery method should we choose?

In most circumstances, at-least once processing is good enough if a small percentage of duplicates are acceptable.

However, this is not the case for our system. Differences of a few percent in data points could result in discrepancies of millions of dollars. Therefore, we recommend exactlyonce delivery for the system. If you are interested in learning more about a real-life ad aggregation system, take a look at how Yelp implements it [17].

### Data deduplication

One of the most common data quality issues is duplicated data. Duplicated data can come from a wide range of sources and in this section, we discuss two common sources.

Client-side. For example, a client might resend the same event multiple times. Duplicated events sent with malicious intent are best handled by ad fraud/risk control components. If this is of interest, please refer to the reference material [18].

- Server outage. Ifan aggregation service node goes down in the middle of aggregation and the upstream service hasn't yet received an acknowledgment, the same events might be sent and aggregated again. Let's take a closer look.

Figure 6.17 shows how the aggregation service node (Aggregator) outage introduces duplicate data. The Aggregator manages the status of data consumption by storing the offset in upstream Kafka.

![Figure 6.17: Duplicate data](assets/fig_6_17.png)
*Figure 6.17: Duplicate data*

If step 6 fails, perhaps due to Aggregator outage, events from 100 to I IO are already sent to the downstream, but the new offset 110 is not persisted in upstream Kafka. In this case, a new Aggregator would consume again from offset 100, even if those events are already processed, causing duplicate data.

The most straightforward solution (Figure 6.18) is to use external file storage, such as HDFS or S3, to record the offset. However, this solution has issues as well.

![Figure 6.18: Record the offset](assets/fig_6_18.png)
*Figure 6.18: Record the offset*

In step 3, the aggregator will process events from offset 100 to 110, only if the last offset stored in external storage is 100. If the offset stored in the storage is 110, the aggregator ignores events before offset 110. But this design has a major problem: the offset is saved to HDFS or S3 (step 3.2) before the aggregation result is sent downstream. If step 4 fails due to Aggregator outage, events from 100 to 110 will never be processed by a newly brought up aggregator node, since the offset stored in external storage is 110.

To avoid data loss, we need to save the offset once we get an acknowledgment back from downstream. Tie updated design is shown in Figure 6.19.

![Figure 6.19: Save offset after receiving ack](assets/fig_6_19.png)
*Figure 6.19: Save offset after receiving ack*

In this design, if the Aggregator is down before step 5.1 is executed, events from 100 to 110 will be sent downstream again. To achieve exactly once processing, we need to put operations between step 4 to step 6 in one distributed transaction. A distributed transaction is a transaction that works across several nodes. If any of the operations fails, the whole transaction is rolled back.

![Figure 6.20: Distributed transaction](assets/fig_6_20.png)
*Figure 6.20: Distributed transaction*

As you can see, it's not easy to dedupe data in large-scale systems, I low to achievc exactly-once processing is an advanced topic. If you are interested in the details, please refer to reference material

### Scale the system

From the back-of-the-envelope estimation, we know the business grows 30% per year, which doubles traffic every 3 years. How do we handle this growth? Let's take a look.

Our system consists of three independent components: message queue, aggregation service, and database. Since these components are decoupled, we can scale each one independently.

### Scale the message queue

We have already discussed how to scale the message queue extensively in the "Distributed Message Queue" chapter, so we'll only briefly touch on a few points.

Producers. We don't limit the number of producer instances, so the scalability of producers can be easily achieved.

Consumers. Inside a consumer group, the rebalancing mechanism helps to scale the consumers by adding or removing nodes As shown in Figure 6.21, by adding two more consumers, each consumer only processes events from one partition.

![Figure 6.21: Add consumers](assets/fig_6_21.png)
*Figure 6.21: Add consumers*

When there are hundreds of Kafka consumers in the system, consumer rebalance can be quite slow and could take a few minutes or even more. Therefore, if more consumers need to be added, try to do it during off-peak hours to minimize the impact.

### Brokers

- Hashing key

Using ad_id as hashing key for Kafka partition to store events from the same ad_id in the same Kafka partition. In this case, an aggregation service can subscribe to all events of the same ad-id from one single partition.

- The number of partitions

Ifthe number of partitions changes, events of the same ad_id might be mapped to a different partition. %erefore, it's recommended to pre-allocate enough partitions in advance, to avoid dynamically increasing the number of partitions in production.

- Topic physical sharding

One single topic is usually not enough. We can split the data by geography (topic_north_america, topic_europe, topic-asia, etc.) or by business type (topic-web-ads, topic_mobile_ads, etc). 0 Pros: Slicing data to different topics can help increase the system throughput. With fewer consumers for a single topic, the time to rebalance consumer groups is reduced.

0 Cons: It introduces extra complexity and increases maintenance costs.

### Scale the aggregation service

In the high-level design, we talked about the aggregation service being a map/reduce operation. Figure 6.22 shows how things are wired together.

![Figure 6.22: Aggregation service](assets/fig_6_22.png)
*Figure 6.22: Aggregation service*

If you are interested in the details, please refer to reference material [19]. Aggregation service is horizontally scalable by adding or removing nodes. Here is an interesting question; how do we increase the throughput of the aggregation service? There are two options.

Option 1: Allocate events with different ad_ids to different threads, as shown in Figure 6.23.

![Figure 6.23: Multi-threading](assets/fig_6_23.png)
*Figure 6.23: Multi-threading*

Option 2: Deploy aggregation service nodes on resource providers like Apache Hadoop YARN [20]. You can think of this approach as utilizing multi-processing.

Option 1 is easier to implement and doesn't depend on resource providers. In reality, however, option 2 is more widely used because we can scale the system by adding more computing resources.

Scale the database Cassandra natively supports horizontal scaling, in a way similar to consistent hashing.

![Figure 6.24: Virtual nodes (21]](assets/fig_6_24.png)
*Figure 6.24: Virtual nodes (21]*

Data is evenly distributed to every node with a proper replication factor. Each node saves its own part of the ring based on hashed value and also saves copies from other virtual nodes.

If we add a new node to the cluster, it automatically rebalances the virtual nodes among all nodes. No manual resharding is required. See Cassandra's official documentation for more details [21].

### Hotspot issue

A shard or service that receives much more data than the others is called a hotspot. This occurs because major companies have advertising budgets in the millions of dollars and their ads are clicked more often. Since events are partitioned by ad_id, some aggregation service nodes might receive many more ad click events than others, potentially causing server overload.

This problem can be mitigated by allocating more aggregation nodes to process popular ads. Let's take a look at an example as shown in Figure 6.25. Assume each aggregation node can handle only 100 events.

1. Since there are 300 events in the aggregation node (beyond the capacity of a node can handle), it applies for extra resources through the resource manager
2. the resource manager allocates more resources (for example, add two more aggregation nodes) so the original aggregation node isn't overloaded.
3. original aggregation node split events into 3 groups and each aggregation node handles 100 events.
4. the result is written back to the original aggregate node.

![Figure 6.25: Allocate more aggregation nodes](assets/fig_6_25.png)
*Figure 6.25: Allocate more aggregation nodes*

There are more sophisticated ways to handle this problem, such as Global-Local Aggregation or Split Distinct Aggregation. For more information, please refer to [22].

### Fault tolerance

Let's discuss the fault tolerance of the aggregation service. Since aggregation happens in memory, when an aggregation node goes down. the aggregated result is lost as well. We can rebuild the count by replaying events from upstream Kafka brokers.

Replaying data from the beginning of Kafka is slow. A good practice is to save the "system status" like upstream offset to a snapshot and recover from the last saved status. In our design, the "system status" is more than just the upstream offset because we need to store data like top N most clicked ads in the past M minutes. Figure 6.26 shows a simple example of what the data looks like in a snapshot.

![Figure 6.26: Data in a snapshot](assets/fig_6_26.png)
*Figure 6.26: Data in a snapshot*

With a snapshot, the failover process Of the aggregation service is quite simple. [f one aggregation service node fails, we bring up a new node and recover data from the lat. est snapshot (Figure 6.27). If there are new events that arrive after the last snapshot was taken, the new aggregation node will pull those data from the Kafka broker for re. play.

![Figure 6.27: Aggregation node failover](assets/fig_6_27.png)
*Figure 6.27: Aggregation node failover*

Data monitoring and correctness As mentioned earlier, aggregation results can be used for RTB and billing purposes. It's critical to monitor the system's health and to ensure correctness.

Continuous monitoring Here are some metrics we might want to monitor:

- Latency. Since latency can be introduced at each stage, it's invaluable to track timestamps as events flow through different parts of the system. The differences between those timestamps can be exposed as latency metrics.
- Message queue size. If there is a sudden increase in queue size, we may need to add more aggregation nodes. Notice that Kafka is a message queue implemented as a distributed commit log, so we need to monitor the records-lag metrics instead.
- System resources on aggregation nodes: CPU. disk, JVM. etc.

### Reconciliation

Reconciliation means comparing different sets of data in order to ensure data integrity. tJnlike reconciliation in the banking industry, where you can compare your records with the bank's records, the result of ad click aggregation has no third-party result to reconcile with.

What we can do is to sort the ad click events by event time in every partition at the end of the day, by using a batch job and reconciling with the real-time aggregation result. If we have higher accuracy requirements, we can use a smaller aggregation window; for example, one hour. Please note, no matter which aggregation window is used, the result from the batch job might not match exactly with the real-time aggregation result, since some events might arrive late (see "Time" section on page 175). Figure 6.28 shows the final design diagram with reconciliation support.

![Figure 6.28: Final design](assets/fig_6_28.png)
*Figure 6.28: Final design*

Alternative design In a generalist system design interview, you are not expected to know the internals of different pieces of specialized software used in a big data pipeline. Explaimng your thought process and discussing trade-offs is very important, which is why we propose a generic solution. Another option is to store ad click data in Hive, with an ElasticSearch layer built for faster queries. Aggregation is usually done in OLAP databases such as ClickHouse [23] or Druid [24]. Figure 6.29 shows the architecture.

![Figure 6.29: Alternative design](assets/fig_6_29.png)
*Figure 6.29: Alternative design*

For more detail on this, please refer to reference material [25].

## Step 4 - Wrap Up

In this chapter, we went through the process of designing an ad click event aggregation system at the scale of Facebook or Google. We covered:

Data model and API design.

Use MapReduce paradigm to aggregate ad click events. Scale the message queue, aggregation service, and database.

- Mitigate hotspot issue. Monitor the system continuously.
- Use reconciliation to ensure correctness.

Fault tolerance.

*The ad click event aggregation system is a typical big data processing system. It will be easier to understand and design if you have prior knowledge or experience with industrystandard solutions such as Apache Kalka, Apache Flink, or Apache Spark. Congratulations on getting this far! Now give yourself apat on the back. Good job!

## Chapter Summary

aggregate count functional req return top 100 aggregation filtering correctness handle delayed events non-functional req step I robustness minutes latency

1 billion ads click

50K peak QPS estimation daily storage req: IOOGB query api design raw data aggregated data data model comparison step 2 choose database async processing Ads Aggregation high-level design MapReduce support 3 use cases streaming vs batching aggregation window delivery guarantees step 3 scale the system fault tolerance data monitormg and correctness alternative solution step 4

## wrap up

## Reference Material

(II Clickthrough rate (CTR): Definition. https://support.googlc.com/google-ads/answ

- [2] Conversion rate: Definition. https://support.googlc.com/googlc-ads/answer/26844 89?hl=en.
- [3] OLAP functions. https://docs.oracle.com/database/121/OLAXS/olap_functions_h tm#OLAXS169.
- [4] Display Advertising with Real-Time Bidding (RTB) and Behavioural Targeting. ht tps://arxiv.org/pdf/1610.03013.pdC

(51 LanguageManual ORC. https://cwiki.apache.org/confluence/display/hive/languag emanual+orc.

Parquet. https://databricks.com/glossary/what-is-parquet. [6]

What is avro. https://www.ibm.com/topics/avro. [71

Big Datm https://www.datakwery.com/techniques/big-data/,

An Overview of End-to-End Exactly-Once Processing in Apache Flink. https://flin k.apache.org/features/2018/03/01(end-to-end- exactly-once- apache- flink.html.

DAG model. https://en.wikipedia.org/wiki/Directed_acyclic_graph. [101

Understand star schema and the importance for Power Bl. https://docs.microsoft.c om/en-us/power-bi/guidance/star- schema.

Martin Kleppmann. Designing Data-Intensive Applications. O'Reilly Media, 2017. [12)

- [13] Apache Plink. https://flink.apache.org/.
- [14] Lambda architecture. https://databricks.com/glossary/lambda-architecture.
- [15] Kappa architecture. https://hazelcast.com/glossary/kappa-architecture/.

Martin Kleppmann. Stream Processing. In Designing Data-Intensive Applications. [161 O'Reilly Media, 2017.

End-to-end Exactly-once Aggregation Over Ad Streams. https://www.youtube.co [17] m/watch?v=hzxytnPcAUM.

Ad traffic quality. https://www.google.com/ads/adtrafficquality/. [18]

Understanding MapReduce in Hadoop. https://www.section.io/engineering-educa [19] tion/understanding-map-reduce-in-hadoop/.

Flink on Apache Yarn. https://ci.apache.org/projects/flink/flink-docs-release- 1.13 [201 /docs/deployment/resource-providers/yarn/.

- [21] How data is distributed across a cluster (using virtual nodes). https://docsxlatasla

.html.

- [22] Flink performance tuning. https://nightlies.apache.org/flink/flinlaocs- mastcr/d ocs/dcv/table/tuning/.
- [23] ClickHouse. https://clickhouse.com/.
- [24] Druid. https://druid.apache.org/.

(25) Real-Time Exactly-Once Ad Event Processing with Apache Flink, Kafka, and Pinot. https://eng.uber.com/real-time-exactly-once-ad-event-processing/.
