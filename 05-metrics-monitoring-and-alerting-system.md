---
title: "Chapter 5: Metrics Monitoring and Alerting System"
book: "System Design Interview - Volume 2"
type: chapter
chapter: 5
pdf_pages: "135–162"
aliases:
  - "Metrics Monitoring and Alerting System"
  - "Ch 5 - Metrics Monitoring"
tags:
  - system-design
  - sdi-vol2
  - observability
  - time-series
related:
  - "[[04-distributed-message-queue]]"
  - "[[06-ad-click-event-aggregation]]"
---

# Chapter 5: Metrics Monitoring and Alerting System

> [!info] Navigation
> ← [[04-distributed-message-queue|Ch 4: Distributed Message Queue]] | [[README|Table of Contents]] | [[06-ad-click-event-aggregation|Ch 6: Ad Click Event Aggregation]] →
> Source PDF: [[System Design Interview Vol2 PDF.pdf#page=135|Pages 135–162]]

In this chapter, we explore the design of a scalable metrics monitoring and alerting system. A well-designed monitoring and alerting system plays a key role in providing clear visibility into the health of the infrastructure to ensure high availability and reliability. Figure 5.1 shows some of the most popular metrics monitoring and alerting services in the marketplace. In this chapter, we design a similar service that can be used internally by a large company.

Nagios' O infit-I k dh DATADOG Relic

Grafana MUNIN

Figure 51: Popular metncs morutonng and alertmg services

## Step 1 - Understand the Problem and Establish Design Scope

A metrics monitonng and alerting system can mean many different thangs to different companies. so it is esscnttal to nad down the exact requirements first With the Interviewer. For example. you do not want to dcstgn a system that focuses on logs such as web server error or access logs tf the has only jnfrastructure tnetncs tn nund.

Let's first fully understand the problem and establish the scope of the design before divmg Into the details.

**Candidate:** Who are we building the system for? Arc we building an for a large corporation like Facebook or Google, or arc we designing a SaaS Datadog Splunk [2] etc?

**Interviewer:** That's a great question. We are building it for internal use only.

**Candidate:** Which metrics do we want to collect?

**Interviewer:** We want to collect operational system metrics. These can be usage data of the operating system, such as CPU load, memory usage, and disk space consumption. They can also be high-level concepts such as requests per second of service or the running server count ofa web pool. Business metrics are not in the sc Ope of this design.

**Candidate:** What is the scale of the infrastructure we are monitoring with this system-"

**Interviewer:** 100 rmllion daily active users, 1,000 server pools, and 100 machines per pool.

**Candidate:** How long should we keep the data?

**Interviewer:** Let's assume we want 1 year retention.

**Candidate:** May we reduce the resolution of the metrics data for long-term Storage? Interviewer. That's a great question. We would like to be able to keep newly received data for 7 days. After 7 days, you may roll them up to a I minute resolution for .3() days After 30 days, you may further roll them up at a I hour resolution.

**Candidate:** What are the supported alert channels?

**Interviewer:** Email, phone, PagerDuty or webhooks (H TIT endpoints).

**Candidate:** Do we need to collect logs, such as error log or access log? Interviewer. No.

**Candidate:** Do we need to support distributed system tracing?

**Interviewer:** No.

### High-level requirements and assumptions

Now you have finished gathenng requirements from the jntervnewer and have a scope of the design. The requirements are:

- The infrastructure betng tmrutored LS large-scale. 0 100 million daily active users o Assume we have 1.000 server pools. 100 mriunes per pool. 100 rrrtncs machine JO nulbon metrics o I year data retention o Data retention polacy: raw form for 7 days. I aunute resolution foe .'Ä) days, hour resolution for J year.
- A variety of metrics can be monitored. for exanvle: o CPU usage

Request count o

### Memory usage

o

### Message count in tnessage queues

### Non-functional requirements

- Scalability. system should bc scalable to accommodate growing metrics and alert volume.
- Low latency. The system needs to have low query latency for dashboards and alerts.
- Reliability. system should be highly reliable to avoid missing critical alerts.
- Flexibility, Technology keeps changing, so the pipeline should bc flexible enough to easily integrate new technologies in the future.

Which requirements are out of scope?

- Log monitoring. The Elasticsearch, Logstash, Kibana (ELK) stack is very popular for collecting and monitoring logs [4].
- Distributed system tracing [5] [6]. Distributed tracing refers to a tracing solution that tracks service requests as they flow through distributed systems. It collects data as requests go from one service to another.

## Step 2 - Propose High-level Design and Get Buy-in

In this section, we discuss some fundamentals of building the system, the data model, and the high-level design.

### Fundamentals

A metrics monitoring and alerting system generally contains five components, as illustrated in Figure 5.2.

- Data collection: collect metric data from different sources.
- Data transmission: transfer data from sources to the metrics monitoring system.
- Data storage: organize and store Incommg data.
- Alerting: analyze incoming data. detect anomalies. and generate alerts. The system must be able to send alerts to different communication channels.
- Visualization: present data in graphs. charts. etc. Engineers are better at identifying patterns, trends. or problems when data is presented visually. so we need visualizauon functionality.

![Figure 5.2: Five components of the system](assets/fig_5_2.png)
*Figure 5.2: Five components of the system*

Data model Metrics data is usually recorded as a time series that contains a set of values with associated timestamps. The series itself can be uniquely identified by its name, and tionally by a set of labels.

Let's take a look at two examples.

### Example 1:

Wthat is the CPU load on production server instance i631 at 20: 9B?

### 0.626

0.29

### 0.313

18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30 23:00 23:30 00:00 00:30

> **[Figure 5.3: Popular metrics monitoring and alerting services]**

Tie data point highlighted in Figure 5.3 can be represented by Table 5.1.

| metric_name | cpu.load |
| --- | --- |
| labels | host:i631 ,env:prod |
| timestamp | 1613707265 |
| value | 0.29 |

*Table 5.1: The data point represented by a table*

In this example, the time series is represented by the metric name, the labels (host: i631, env:prod), and a single point value at a specific time.

Example 2: is the average CPtJ load across all we!) servers in the region for the last 10 Conceptually. we would pull up like this from ,storage where the metric name is CPU. load and the region label is us-west:

cpU.load host-webserverßl, region-us-west 16137Ø/265 50 cPU.load host-webserver01, region-us-west 16137B7265 62 cPU.load host-webserver-02, region-us-west. 1613707265 43 cpU.load host-webserver-02, region-us-west 1613707265 53 cpu.load host=webserver01, region-us-west 1613787265 76 cPU.load host-webserver81, region-us-west 1613707265 83

The average CPU load could be computed by averaging the values at the end of each line. the format of the lines in the above example is called the line protocol, It is a common input format for many monitoring software in the market. Prometheus [7] and OpenTSDB [8] are two examples.

Every time series consists of the following [9]:

Type N ame

| A set of tags/labels | List of <key:value> pairs |
| --- | --- |
| An array of values and their |  |
|  | An array of <value, timestamp> pairs |
| timestamps |  |

*Table 5.2: Time series*

Data access pattern In Figure 5.4. each label on the y-axis represents a time series (uniquely identified by the names and labels) while the x-axis represents time.

![Figure 5.4: Data access pattern](assets/fig_5_4.png)
*Figure 5.4: Data access pattern*

Tie write load is heavy. As you can see, there can be many time-series data points written at any moment. As we mentioned in the "High-level requirements" section on page 132, about 10 million operational metrics are written per day, and many metrics are collected at high frequency, so the traffc is undoubtedly write-heavy At the same time, the read load is spiky. Both visualization and alerting services send queries to the database, and depending on the access patterns of the graphs and alerts, the read volume could be bursty. In other words, the system is under constant heavy write load, while the read load is spiky.

### Data storage system

The data storage system is the heart of the design. It's not recommended to build your own storage system or use a general-purpose storage system (for example. MySQL ( 101) for this job.

A general-purpose database, in theory, could support time-series data. but it would require expert-level tuning to make it work at our scale. Specifically. a relational database IS not optimized for operations you would commonly perform agamst time-series data. For example, computing the moving average in a rolling time window requires complicated SQL that is diffcult to read (there is an example of this in the deep dive section). Besides, to support taggingflabeling data, we need to add an index for each tag. Moreover. a general-purpose relational database does not perform well under constant heavy wrtte load. At our scale, we would need to expend significant effort m turung the database, and even then, it might not perform well.

I low about NoSQL? In theory, a few NoSQL on handle timescries data effectively. For example, ('assand,a 1 | both bc for time series data. Ilowcver, this would require knowledge of' the internal workings of each NoSQL to devise a scalable schenva for eflcctively and querying timeseries data. With industrial-scale time-series databases readily available. using a general purpose NoSQL database is not appealing.

Ihcrc arc many storage systems available that are optimized for tilnc-series data. The optimization lets us use far fewer servers to handle the same volume of data. Many of these databases also have custom query interfaces specially designed for the analysis of time-series data that are much easier to use than SQL Some even provide features to manage data retention and data aggregation. Here are a few examples of time-series databases.

OpenTSDB is a distributed time-series database, but since it is based on Hadoop and HBase, running a Hadoop/HBase cluster adds complexity Twitter uses MetricsDB (12], and Amazon offers Timestream as a time-series database [13]. According to DB-engines [14], the two most popular time-series databases are InfluxDB [15] and Prometheus, which are designed to store large volumes of time-series data and quickly perform realtime analysis on that data. Both of them primarily rely on an in-memory cache and on-disk storage. And they both handle durability and performance quite well. As shown in Figure 5.5, an InfluxDB with 8 cores and 32GB RAM can handle over 250,000 writes per second.

vCPU or Unique Queries' per Writes per IOPS series

### 2-4 cores

< 100.000 2-4 GB 5.000

8-32 soo a 6 cores < 1,000.000 250.000

8 • cores 32. GB 1000. > 1.000000 > 250 ooo Figure 5.5: InfluxDb benchmarking

Since a time-senes database JS a speoahzed database. you are not expected to understand the Internals in an jntcrvtew unless you explicitly mentioned it in your resume. For the purpose of an interview. it's important to understand the metrics data are time-series in nature and we can select time-senes databases such as InfluxDB for storage to store them

Another feature of a strong time-series database IS effictent aggregation and analysis of a large amount of Umc•scnes data by labels. also known as tags in some databases. For example. InfluxDB builds indexes on labels to facilitate the fast lookup of time-series bv labels (IS). It provides clear best •practjcc guidelines on how to use labels. without overloading the database The key to make sure each label ts of low cardinality (having a small set of possible values). 'Jhis feature is critical for visualization, and it a lot of effort to build this with a general-purpose database.

### High-level design

The high-level design diagram is shown in Figure 5.6.

![Figure 5.6: High-level design](assets/fig_5_6.png)
*Figure 5.6: High-level design*

Metrics source. This can be application servers, SQL databases, message queues, etc.

- Metrics collector. It gathers metrics data and writes data into the time-series database.
- Time-series database. This stores metrics data as time series. It usually provides a custom query interface for analyzing and summarizing a large amount of time-series data- It maintains indexes on labels to facilitate the fast lookup of time-series data by labels.
- Query service. The query service makes it easy to query and retrieve data from the time-series database. This should be a very thin wrapper if we choose a good time-series database. It could also be entirely replaced by the time-series database's own query interface. Alerting system. This sends alert notifications to various alerting destinations.
- Visualization system. This shows metrics in the form of various graphs/charts.

## Step 3 - Design Deep Dive

In a system design interview, candidates are expected to dive deep into a few key components or flows. In this section, we investigate the following topics in detail:

- Metrics collection
- Scaling the metrics transmission pipeline

Query service

- Storage layer

Alerting system Visualization system

### Metrics collection

For tnctrics collection like counters or CPU usages occasional data loss is not the end of the world. It's acceptable for clients to fire and forget. Now let's take a look at the metrics collection flow. This part of the system is inside the dashed box (Figure 5.7).

![Figure 5.7: Metrics collection flow](assets/fig_5_7.png)
*Figure 5.7: Metrics collection flow*

Pull vs push models There are two ways metrics data can be collected, pull or push. Jt is a routine debate as to which one is better and there is no clear answer. Let's take a close look.

### Pull model

Figure 5.8 shows data collection with a pull model over H ITP. We have dedicated metric collectors which pull metrics values from the running applications periodically.

![Figure 5.8: Pull model](assets/fig_5_8.png)
*Figure 5.8: Pull model*

In this approach, the metrics collector needs to know the complete list of service end. points to pull data from. One naive approach is to use a file to hold DNS/IP information for every service endpoint on the "metric collector" servers. While the idea is simple, this approach is hard to maintain in a large-scale environment where servers are added or removed frequently, and we want to ensure that metric collectors don't miss out on collecting metrics from any new servers. The good news is that we have a reliable, scalable, and maintainable solution available through Service Discovery, provided by etcd [16], Zookeeper [17], etc., wherein services register their availability and the metrics collector can be notified by the Service Discovery component whenever the list of service endpoints changes.

Service discovery contains configuration rules about when and where to collect metrics as shown in Figure 5.9.

![Figure 5.9: Service discovery](assets/fig_5_9.png)
*Figure 5.9: Service discovery*

Figure 5.10 explains the pull model in detail

![Figure 5.10: Pull model in detail](assets/fig_5_10.png)
*Figure 5.10: Pull model in detail*

1. The metrics collector fetches configuration metadata of service endpoints from Service Discovery. Metadata include pulling interval, IP addresses, timeout and retry parameters, etc.
2. The metrics collector pulls metrics data via a pre-defined HTTP endpoint (for example, /metrics). To expose the endpoint, a client library usually needs to be added to the service. In Figure 5.10, the service is Web Servers.
3. Optionally, the metrics collector registers a change event notification with Service Discovery to receive an update whenever the service endpoints change. Alternatively, the metrics collector can poll for endpoint changes periodically.

At our scale, a single metrics collector will not be able to handle thousands of servers. We must use a pool of metrics collectors to handle the demand. One common problem when there are multiple collectors is that multiple instances might try to pull data from the same resource and produce duplicate data. There must exist some coordination scheme among the instances to avoid this.

One potential approach is to designate each collector to a range in a consistent hash ring, and then map every single server bcmg monitored by its unique name in the hash ring. This ensures one metrics source server is handled by one collector only. Let's take a look at an example.

As shown tn Figure 5.11. there are four collectors and six metrics source servers. Each collector IS responsible for collecting metncs from a distinct set of servers. Collector 2 is responsible for collccttng mctncs from Server i and Server 5.

![Figure 5.11: Consistent hashing](assets/fig_5_11.png)
*Figure 5.11: Consistent hashing*

Push model As shown in Figure 5.12, in a push model various metrics sources, such as web servers, database servers, etc., directly send metrics to the metrics collector

![Figure 5.12: Push model](assets/fig_5_12.png)
*Figure 5.12: Push model*

In a push model, a collection agent is commonly Installed on every server bemg rmru• tored. A collection agent is a piece of long•runmng software that collects mctncs from the services running on the server and pushes those rnctrtcs pcnodjcally to the metncs collector. The collection agent may also aggregate metncs (especially a sample counter) locally, before sending them to metnc collectors

Aggregation is an effective wav Io reduce Io the ynctrics collector Ifthe push traffic is high and the Inetri(ß collector the will) nn error, the could keep a stnall bucket• oc data locally (possibly by storing, them locally on disk). and resend then) later. Ilowcvcr. if the scrvcrs are in an at Ito _ scaling where they are rotated out frequently, then holding data locally (even temporarily) might result in data loss when the metrics collector falls behind.

To prevent the metrics collector from falling behind in a push model, the metrics collector should be in an auto-scaling cluster with a load balancer in front Of it (Figure 5.13). cluster should scale up and down based on the CPU load of' the metric collector servers.

![Figure 5.13: Load balancer](assets/fig_5_13.png)
*Figure 5.13: Load balancer*

Pull or push?

So, which one is the better choice for us? Just like many things in life, there is no clear answer. Both sides have widely adopted real-world use cases.

- Examples of pull architectures include Prometheus.
- Examples ofpush architectures include Amazon CloudWatch (18] and Graphite [19].

Knowing the advantages and disadvantages of each approach is more important than picking a winner during an interview. Table 5.3 compares the pros and cons of push and pull architectures (201 (21) (221 [23].

Pull Push

- The /mctrics endpoint on application servers used for pulling metrics can be used to Easy debugging view metrics at any time. You can even do this on your laptop. Pull wins. If an application If the metrics collecserver doesn 't retor doesn't receive spond to the pull, you metrics, the problem can quickly figure Health check might be caused by out if an application network issues. server is down. Pull wins. Some of the batch jobs might be short-lived and don't last long enough to be pulled. Short-lived jobs Push wins. This can be fixed by introducing push gateways for the pull model [24]. Having servers pulling metrics re- If the metrics collecquires all metric be endpoints to tor is set up with a or com- reachable. This is load balancer and an Firewall network potentially probplicated auto-scaling group, it lematic in multiple is possible to receive setups data center setups. It data from anywhere. might require a more Push wins. elaborate network infrastructure.

|  |  | I'nsh mcthods typi- |
| --- | --- | --- |
|  |  | cally use UJL)P. *This |
|  |  | tneans the push |
|  |  | method provides |
|  |  | lower-latency trans- |
|  | Pull methods typically | ports of metrics. The |
| Performance |  | here |
|  | use TCP. | counterargument |
|  |  | is that the effort of |
|  |  | establishing a TCP |
|  |  | connection is small |
|  |  | compared to sending |
|  |  | the metrics payload. |
|  |  | Any kind of client |
|  | Application servers to | can push metrics to |
|  | collect metrics from | the metrics collector. |
|  | are defined in con- | 'This can be fixed by |
| Data authenticity | fig files in advance. |  |
|  |  | whitelisting servers |
|  | Metrics gathered from |  |
|  |  | from which to accept |
|  | those servers are guar- |  |
|  |  | metrics, or by requir- |
|  | anteed to be authentic. |  |
|  |  | ing authentication. |

*Table 5.3: Pull vs push*

As mentioned above, pull vs push is a routine debate topic and there is no clear answer. A large organization probably needs to support both, especially with the popularity of serverless [25] these days. There might not be a way to install an agent from which to push data in the first place.

![Figure 5.14: Metrics transmission pipeline](assets/fig_5_14.png)
*Figure 5.14: Metrics transmission pipeline*

I ct 's on 'he nwtvic.s collector and databases. W hcther you the tnetrics collector is a cluster of servers. and the cluster receive q push or pull tnodel. enortnous amounts of' data, For cit her push or pull. metrics collector clusl er set for auto-scaling. to ensure that there are on adequate number Of collector instances handle the demand I lowevcr. there is a risk data loss if the time-series database is unavailable. mitigate this problcnn. we introduce a queueing cotnponcnt as shown in Figure 5.15.

![Figure 5.15: Add queues](assets/fig_5_15.png)
*Figure 5.15: Add queues*

In this design, the metrics collector sends metrics data to queuing systems like Kafka. Then consumers or streaming processing services such as Apache Storm, Flink, and Spark, process and push data to the time-series database. This approach has several advan tages:

- Kafka is used as a highly reliable and scalable distributed messaging platform.
- It decouples the data collection and data processing services from each other.
- It can easily prevent data loss when the database is unavailable, by retaining the data in Kafka.

### Scale through Kafka

There are a couple of ways that we can leverage Kafka's built-in partition mechanism to scale our system.

- Configure the number of partitions based on throughput requirements.
- Partition metrics data by metric names. so consumers can aggregate data by metrics names.
- Further partition metrics data with tags/labels. Categorize and prioritize metrics so that important metrics can be processed first.

![Figure 5.16: Kafka partition](assets/fig_5_16.png)
*Figure 5.16: Kafka partition*

Alternative to Kafka

Maintaining a production-scale Kafka system is no small undertaking. You might get pushback from the interviewer about this. There are large-scale monitoring ingestion systems in use without using an intermediate queue. Facebook's Gorilla [26] in-memory time-series database is a prime example; it is designed to remain highly available for writes, even when there is a partial network failure. It could be argued that such a design is as reliable as having an intermediate queue like Kafka.

### Where aggregations can happen

Metrics can be aggregated in different places; in the collection agent (on the client-side), the ingestion pipeline (before writing to storage), and the query side (after writing to storage). Let's take a closer look at each of them.

Collection agent. The collection agent installed on the client-side only supports simple aggregation logic. For example, aggregate a counter every minute before it is sent to the metrics collector.

Ingestion pipeline. To aggregate data before writing to the storage, we usually need stream processing engines such as Flink. The write volume will be significantly reduced since only the calculated result is written to the database. However, handling late-arriving events could be a challenge and another downside is that we lose data precision and some flexibility because we no longer store the raw data.

Qyery side. Raw data can be aggregated over a given time period at query time. There is no data loss with this approach, but the query speed might be slower because the query result is computed at query time and is run against the whole dataset.

Query service The query service comprises a cluster of query servers, which access the time-series databases and handle requests from the visualization or alerting systems. Having a dedicated set of query servers decouples time-series databases from the clients (visualization and alerting systems). And this gives us the flexibility to change the time-series database or the visualization and alerting systems, whenever needed.

### Cache layer

To reduce the load of the time-series database and make query service more performant, cache servers are added to store query results, as shown in Figure 5.17.

![Figure 5.17: Cache layer](assets/fig_5_17.png)
*Figure 5.17: Cache layer*

The case against query service There might not be a pressing need to introduce our own abstraction (a query service) because most industrial-scale visual and alerting systems have powerful plugins to interface with well-known time-series databases on the market. And with a well-chosen time-series database, there is no need to add our own caching, either.

### Time-series database query language

Most popular metrics monitoring systems like Prometheus and InfluxDB don't use SQL and have their own query languages. One major reason for this is that it is hard to build SQL queries to query time-series data. For example, as mentioned here (27], computing an exponential moving average might look like this in SQL:

```sql
select id,
       temp,
       avg(temp) over (partition by group_nr order by time_read)
         as rolling_avg
from (
  select id,
         temp,
         time_read,
         interval_group,
         id - row_number() over (partition by interval_group order by time_read) as group_nr
  from (
    select id,
           time_read,
           "epoch"::timestamp + "900 seconds"::interval * (
             extract(epoch from time_read)::int4 / 900) as interval_group,
           temp
    from readings
  ) t1
) t2
order by time_read;
```

While in Flux, a language that's optimized for time-series analysis (used in InfluxDB), it looks like this. As you can see, it's much easier to understand.

```flux
from(db:"telegraf")
  |> range(start:-1h)
  |> filter(fn: (r) => r._measurement == "foo")
  |> exponentialMovingAverage(size:-10s)
```

### Storage layer

Now let's dive into the storage layer.

### Choose a time-series database carefully

According to a research paper published by Facebook [26], at least 85% of all queries to the operational data store were for data collected in the past 26 hours. If we use a time-series database that harnesses this property, it could have a significant impact on overall system performance. If you are interested in the design of the storage engine, please refer to the design document of the InfluxDB storage engine [28].

### Space optimization

As explained in high-level requirements, the amount of metric data to store is enormous. Here are a few strategies for tackling this.

### Data encoding and compression

Data encoding and compression can significantly reduce the size of data. Those features are usually built into a good time-series database. Here is a simple example.

![Figure 5.18: Data encoding](assets/fig_5_18.png)
*Figure 5.18: Data encoding*

As you can see in the image above, 1610087371 and 1610087381 differ by only 10 seconds, which takes only 4 bits to represent, instead of the full timestamp of 32 bits. So, rather than storing absolute values, the delta of the values can be stored along with one base value like: 1610087371, 10, 10, 9, 11.

### Downsampling

Downsampling is the process of converting high-resolution data to low-resolution to reduce overall disk usage. Since our data retention is I year, we can downsample old data. For example, we can let engineers and data scientists define rules for different metrics. Here is an example:

- Retention: 7 days, no sampling
- Retention: 30 days, downsample to 1 minute resolution
- Retention: 1 year, downsample to I hour resolution

Let's take a look at another concrete example. It aggregates 10-second resolution data to 30-second resolution data.

| metric | timestamp | hostname | metric value |
| --- | --- | --- | --- |
| cpu |  | host-a | 10 |
| cpu |  | host-a | 16 |
| cpu |  | host-a | 20 |
| cpu |  | host-a | 30 |
| cpu |  | host-a | 20 |
| cpu |  | host-a | 30 |

*Table 5.4: 10-second resolution data*

Rollup from 10 second resolution data to 30 second resolution data.

| metric | timestamp | hostname | Metric value (avg) |
| --- | --- | --- | --- |
| cpu |  | host-a | 10 |
| cpu |  | host-a | 25 |

*Table 5.5: 3()-second resolution data*

Cold storage Cold storage is the storage of inactive data that is rarely used. The financial cost for cold storage is much lower.

In a nutshell, we should probably use third-party visualization and alerting systems, instead of building our own.

### Alerting system

For the purpose of the interview, let's look at the alerting system, shown in Figure 5.19 below.

![Figure 5.19: Alerting system](assets/fig_5_19.png)
*Figure 5.19: Alerting system*

The alert flow works as follows:

1. Load config files to cache servers. Rules are defined as config files on the disk. YAML

[29] is a commonly used format to define rules. Here is an example of alert rules: — name: instance_down rules:

# Alert for any instance that is unreachable for minutes. - alert: instance_down

for: 5m labels: severity: page

2. The alert manager fetches alert configs from the cache.
3. Based on config rules, the alert manager calls the query service at a predefined val. If the value violates the threshold. an alert cvcnt IS created. The alert manager is responsible for the föllowing:

- Filter, merge, and dedupe alerts. Here is an example of merging alerts that triggered within one instance within a short amount of time (Instance I ) (f

![Figure 5.20: Merge alerts](assets/fig_5_20.png)
*Figure 5.20: Merge alerts*

- Access control. To avoid human error and keep the system secure, it is essential to restrict access to certain alert management operations to authorized individuals only.
- Retry. The alert manager checks alert states and ensures a notification is sent at least once.

4. The alert store is a key-value database, such as Cassandra, that keeps the state (inactive, pending, firing, resolved) of all alerts. It ensures a notification is sent at least once.
5. Eligible alerts are inserted into Kafka.
6. Alert consumers pull alert events from Kafka.
7. Alert consumers process alert events from Kafka and send notifications over to dif ferent channels such as email, text message, PagerDuty, or HTTP endpoints.

### Alerting system - build vs buy

-mere are many industrial-scale alerting systems available off-the-shelf, and most provide tight integration with the popular time-series databases. Many of these alerting systems integrate well with existing notification channels, such as email and PagerDuty. In the real world, it is a tough call to justify building your own alerting system. In interview settings, especially for a senior position, be ready to justify your decision.

Visualization system Visualization is built on top of the data layer. Metrics can be shown on the metrics dashboard over various time scales and alerts can be shown on the alerts dashboard. Figure 5.21 shows a dashboard that displays some of the metrics like the current server requests. memory (CPU utilization. page load tinw, traffic. and login infonnation 1 1301.

![Figure 5.21: Grafana UI](assets/fig_5_21.png)
*Figure 5.21: Grafana UI*

A high-quality visualization system is hard to build. The argument for using an offthe-shelf system is very strong. For example, Grafana can be a very good system for this purpose. It integrates well with many popular time-series databases which you can buy.

## Step 4 - Wrap Up

In this chapter, we presented the design for a metrics monitoring and alerting system. At a high level, we talked about data collection, time-series database, alerts, and visualization. Tien we went in-depth into some of the most important techniques/components:

- Pull vs pull model for collecting metrics data.
- Utilize Kafka to scale the system.
- Choose the right time-series database.
- Use downsampling to reduce data size.
- Build vs buy options for alerting and visualization systems.

We went through a few iterations to refine the design, and our final design looks like this:

![Figure 5.22: Final design](assets/fig_5_22.png)
*Figure 5.22: Final design*

Congratulations on getting this far! Now give yourself a pat on the back. Good job!

## Chapter Summary

collect a variety of metrics functional req alert visualization step 1 large-scale system non-functional req reliable so we don't miss critical alerts flexibility data collection data transmission five components Of the system data storage alert visualization step 2 write heavy data access patern read bursty data model time-series database data storage system Metric Monitoring high-level design pull vs push metrics collection scale through kafka scale metrics transmission pipeline alternative to kafka where aggregations can happen cache layer query service step 3 time-series database query data encoding and time-series database compression storage layer space optimization downsampling alerting system cold storage visualization step 4

## wrap up

## Reference Material

Datadog. https:/!www.datadoghq.com/.

Splunk. https://www.splunk.com/. [21

PagerDuty. https://www.pagerduty.com/.

Elastic stack. https://www.elastic.co/clastic-stack.

Dapper, a Large-Scale Distributed Systems Tracing Infrastructure. https://research 151 .google/pubs/pub.36356/.

Distributed Systems Tracing with Zipkin. https://blog.twittcr.com/engincering,e n_us/a/2012/distributed- systems- tracing-wi th -zip kin.ht ml.

Prometheus. https://prometheus.io/docs/introduction/overvicw/.

OpenTSDB - A Distributed, Scalable Monitoring System. http://opentsdb.net/.

Data model. :https://prometheus.io/docs/concepts/data_model/.

MySQL. https://www.mysql.com/. [10]

Schema design for time-series data I Cloud Bigtable Documentation. https://cloud, google.com/bigtable/docs/schema- design- time-series. MetricsDB. TimeSeriesDatabaseforstoringmetricsatTwitter:https://blog.twitter.c [12] om/engineering/en_us/topics/infrastructure/2019/me tricsdb.html.

Amazon Timestream. https://aws.amazon.com/timestream/. [13] DB-Engines Ranking of time-series DBMS. https://db-engines.com/en/ranking/ti [14] me+series+dbms.

InfluxDB. https://www.influxdata.com/. [151 etcd. https://etcd.io/. [16] Service Discovery with ZooKeeper. https://cloud.spring.io/spring-cloud-zookeep [17] er/1.2.x/multi/multi_spring- cloud-zookeeper-discovery.html. Amazon CloudWatch. https://aws.amazon.com/cloudwatch/. [18)

Graphite. https://graphiteapp.org/. [19]

Push vs Pull. http://bit.ly/3aJEPxE. [20] Pull doesn't scale - or does it? https://prometheus.io/blog/2016/07/23/pull- does-no [21] t-scale-or-does-it/.

Monitoring Architecture. https://developer.lightbend.com/guides/monitoring-at-s [22] cale/monitoring-architecture/architecture.html.

Push vs Pull in Monitoring Systems. https://giedrius.blog/2019/05/11/push-vs-pul [23] I-in-monitoring- systems/.

- [24] Pushgateway. https://github.com/prometheus/pushgateway.
- [25] Building Applications with Serverless Architectures. https://aws.amazon.com/lam bda/serverless-architectures-learn-more/.
- [26] Gorilla. AFast,Scalable,In-MemoryTimeSeriesDatabase:http://www.vldb.org/pvI db/v018/p1816-teIler.pdf.
- [27] Why We're Building Flux, a New Data Scripting and Query Language. https://ww w.influxdata.com/blog/why-were-building- flux-a-new-data- scripting- and-querylanguage/.
- [28] InfluxDB storage engine. https://docs.influxdata.com/influxdb/v2.0/reference/inte rnals/storage-engine/.
- [29] YAML. https://en.wikipedia.org/wiki/YAML.
- [30] Grafana Demo. https://play.grafana.org/.
