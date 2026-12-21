---
title: "Chapter 2: Nearby Friends"
book: "System Design Interview - Volume 2"
type: chapter
chapter: 2
pdf_pages: "43–66"
aliases:
  - "Nearby Friends"
  - "Ch 2 - Nearby Friends"
tags:
  - system-design
  - sdi-vol2
  - geospatial
  - realtime
  - websocket
related:
  - "[[01-proximity-service]]"
  - "[[03-google-maps]]"
  - "[[10-real-time-gaming-leaderboard]]"
---

# Chapter 2: Nearby Friends

> [!info] Navigation
> ← [[01-proximity-service|Ch 1: Proximity Service]] | [[README|Table of Contents]] | [[03-google-maps|Ch 3: Google Maps]] →
> Source PDF: [[System Design Interview Vol2 PDF.pdf#page=43|Pages 43–66]]

In this chapter, we design a scalable backend system for a new mobile app feature called "Nearby Friends". For an opt-in user who grants permission to access their location, the mobile client presents a list of friends who are geographically nearby. If you are looking for a real-world example, please refer to this article [I] about a similar feature in the Facebook app.

![Figure 2.1: Facebook's nearby friends](assets/fig_2_1.png)
*Figure 2.1: Facebook's nearby friends*

If you read Chapter 1 Proximity Service, you may wonder why we need a separate chapter for designing "nearby friends" since it looks similar to proximity services. If you think carefully though, you will find major differences. In proximity services, the addresses for businesses are static as their locations do not change, while in nearby friends", data is more dynamic because user locations change frequently.

## Step 1 - Understand the Problem and Establish Design Scope

Any backend system at the Facebook scale is complicated. Before starting with the sign, we need to ask clarification questions to narrow down the scope.

**Candidate:** How geographically close is considered to be "nearby"?

**Interviewer:** 5 miles. This number should be configurable.

**Candidate:** Can I assume the distance is calculated as the straight-line distance between two users? In real life, there could be, for example, a river in between the users, resulting in a longer travel distance.

**Interviewer:** Yes, that's a reasonable assumption.

**Candidate:** How many users does the app have? Can I assume 1 billion users and of them use the nearby friends feature?

**Interviewer:** Yes, that's a reasonable assumption.

**Candidate:** Do we need to store location history?

**Interviewer:** Yes, location history can be valuable for different purposes such as machine learning.

**Candidate:** Could we assume if a friend is inactive for more than 10 minutes, that friend will disappear from the nearby friend list? Or should we display the last known location?

**Interviewer:** We can assume inactive friends will no longer be shown.

**Candidate:** Do we need to worry about privacy and data laws such as GDPR or CCPA?

**Interviewer:** Good question. For simplicity, don't worry about it for now.

### Functional requirements

- Users should be able to see nearby friends on their mobile apps. Each entry in the nearby friend list has a distance and a timestamp indicating when the distance was last updated.
- Nearby friend lists should be updated every few seconds.

### Non-functional requirements

- Low latency. It's important to receive location updates from friends without too much delay.
- Reliability. The system needs to be reliable overall, but occasional data point loss is acceptable.
- Eventual consistency. The location data store doesn't need strong consistency. A few seconds delay in receiving location data in different replicas is acceptable.

### Back-of-the-envelope estimation

Let's do a back-of-the-envelope estimation to determine the potential scale and challenges our solution will need to address. Some constraints and assumptions are listed below:

- Nearby friends are defined as friends whose locations are within a 5-mile radius.
- The location refresh interval is 30 seconds. The reason for this is that human walking speed is slow (average 3 ~ 4 miles per hour). The distance traveled in 30 seconds does not make a significant difference on the "nearby friends" feature.
- On average, 100 million users use the "nearby friends" feature every day.
- Assume the number of concurrent users is 10% of DAU (Daily Active Users), so the number of concurrent users is IO million.
- On average, a user has 400 friends. Assume all of them use the "nearby friends" feature.
- The app displays 20 nearby friends per page and may load more nearby friends upon request.

#### Calculate QPS

- 100 million DAU
- Concurrent users: $10\% \times 100\text{ million} = 10\text{ million}$
- Users report their locations every 30 seconds.
- $\text{Location update QPS} = \dfrac{10\text{ million}}{30} = \sim 334{,}000$

## Step 2 - Propose High-level Design and Get Buy-in

### In this section, we will discuss the following:

### High-level design

- API design
- Data model

In other chapters, we usually discuss API design and data model before the high-level design. However, for this problem, the communication protocol between client and server might not be a straightforward HTTP protocol, as we need to push location data to all friends. Without understanding the high-level design, it's difficult to know what the APIs look like. Therefore, we discuss the high-level design first.

### High-level design

At a high level, this problem calls for a design with efficient message passing. Conceptually, a user would like to receive location updates from every active friend nearby. It could in theory be done purely peer-to-peer, that is, a user could maintain a persistent connection to every other active friend in the vicinity (Figure 2.2).

![Figure 2.2: Peer-to-peer](assets/fig_2_2.png)
*Figure 2.2: Peer-to-peer*

This solution is not practical for a mobile device with sometimes flaky connections and a tight power consumption budget, but the idea sheds some light on the general design direction.

A more practical design would have a shared backend and look like this:

![Figure 2.3: Shared backend](assets/fig_2_3.png)
*Figure 2.3: Shared backend*

What are the responsibilities of the backend in Figure 2.3?

- Receive location updates from all active users.
- For each location update, find all the active friends who should receive it and forward it to those users' devices.
- Ifthe distance between two users is over a certain threshold, do not forward it to the recipient's device.

This sounds pretty simple. What is the issue? Well, to do this at scale is not easy. We have 10 million active users. With each user updating the location information every 30 seconds, there are 334K updates per second. If on average each user has 400 friends, and we further assume that roughly 10% of those friends are online and nearby, every second the backend forwards 334K x 400 x 10% = 14 million location updates per second. That is a lot of updates to forward.

Proposed design We will first come up with a high-level design for the backend at a lower scale. Later in the deep dive section. we will optimize the design for scale. Figure 2.4 shows the basic design that should satisfy the functional requirements. Let's go over each component in the design.

![Figure 2.4: High-level design](assets/fig_2_4.png)
*Figure 2.4: High-level design*

Load balancer

The load balancer sits in front of the RESTful API servers and the stateful, bi-directional WebSocket servers. It distributes traffic across those servers to spread out load evenly.

### RESTful API servers

This is a cluster of stateless HTTP servers that handles the typical request/response traffic. The API request flow is highlighted in Figure 2.5. This API layer handles auxiliary tasks like adding/removing friends, updating user profiles, etc. These are very common and we will not go into more detail.

![Figure 2.5: RESTful API request flow](assets/fig_2_5.png)
*Figure 2.5: RESTful API request flow*

WebSocket servers This is a cluster of stateful servers that handles the near real-time update of friends' locations. Each client maintains one persistent WebSocket connection to one of these servers. When there is a location update from a friend who is within the search radius, the update is sent on this connection to the client.

Another major responsibility of the WebSocket servers is to handle client initialization for the "nearby friends" feature. It seeds the mobile client with the locations of all nearby online friends. We will discuss how this is done in more detail later.

Note "WebSocket connection" and "WebSocket connection handler" are interchangeable in this chapter.

### Redis location cache

Redis is used to store the most recent location data for each active user. There is a Time to Live (TTL) set on each entry in the cache. When the TTL expires, the user is no longer active and the location data is expunged from the cache. Every update refreshes the TTL Other KV stores that support TTL could also be used.

User database user database stores user data and u.scr friendship data. Either a relational database or a NoSQL database can be used for this.

### Location history database

This database stores users' historical location data. It is not directly related to the "nearby friends" feature.

### Redis Pub/Sub server

Redis Pub(Sub [2] is a very lightweight message bus. Channels in Redis Pub/Sub are very cheap to create. A modern Redis server with GBs of memory could hold millions of channels (also called topics). Figure 2.6 shows how Redis Pub/Sub works.

![Figure 2.6: Redis Pub/Sub](assets/fig_2_6.png)
*Figure 2.6: Redis Pub/Sub*

In this design, location updates received via the WebSocket server are published to the user's own channel in the Redis Pub/Sub server. A dedicated WebSocket connection handler for each active friend subscribes to the channel. When there is a location update, the WebSocket handler function gets invoked, and for each active friend, the function recomputes the distance. If the new distance is within the search radius, the new location and timestamp are sent via the WebSocket connection to the friend's client. Other message buses with lightweight channels could also be used.

Now that we understand what each component does, let's examine what happens when a user's location changes from the system's perspective.

### Periodic location update

the mobile client sends periodic location updates over the persistent WebSocket connection. The flow is shown in Figure 2.7.

![Figure 2.7: Periodic location update](assets/fig_2_7.png)
*Figure 2.7: Periodic location update*

The mobile client sends a location update to the load balancer. I.

The load balancer forwards the location update to the persistent connection on the 2. WebSocket server for that client.

The WebSocket server saves the location data to the location history database. 3.

The WebSocket server updates the new location in the location cache. The update 4. refreshes the TTL The WebSocket server also saves the new location in a variable in the user's WebSocket connection handler for subsequent distance calculations.

The WebSocket server publishes the new location to the user's channel in the Redis 5. Pub/Sub server. Steps 3 to 5 can be executed in parallel.

When Redis Pub/Sub receives a location update on a channel, it broadcasts the update 6. to all the subscribers (WebSocket connection handlers). In this case, the subscribers are all the online friends of the user sending the update. For each subscriber (i.e., for each of the user's friends), its WebSocket connection handler would receive the user location update.

7. On receiving the message, the WebSocket server, on which the connection handler lives, computes the distance between the user sending the new location (the location data an the message) and the subscriber (the location data is stored in a variable with the WebSocket connection handler for the subscriber),
8. This step is not drawn on the diagram. Jf the distance does not exceed the search radius. the new location and the last updated timestamp are sent to the subscriber's cltcnt. Otherwise. the update is dropped.

-Since understanding this flow is extremely important, let's examine it again with a concrete example, as shown in Figure 2.8. Before we start, let's make a few assumptions.

- User I's friends: User 2, User 3, and User 4.
- User 5's friends: User 4 and User 6.

User 5 user 1

I tJs" 1's location

User 5's WS user 1's WS Servers:

![Figure 2.8: Send location update to friends](assets/fig_2_8.png)
*Figure 2.8: Send location update to friends*

I. When User I 's location changes, their location update is sent to the WebSocket server which holds User J 's connection.

2. Tie location is published to User I's channel in Redis Pub/Sub server.
3. Redis Pub/Sub server broadcasts the location update to all subscribers. In this case, subscribers are WebSocket connection handlers (tJser 1 's Criends),
4. If the distance between the user sending the location (User l) and the SUbScriber (User 2) doesn't exceed the search radius, the new location is sent to the client (User 2).

This computation is repeated for every subscriber to the channel.

Since there are friends on average, and we assume that 10% of those friends are online and nearby, there are about 40 location updates to forward for each user's location update.

### API design

Now that we have created a high-level design, let's list APIs needed.

WebSocket: Users send and receive location updates through the WebSocket protocol At the minimum, we need the following APIs.

1. Periodic location update

Request: Client sends latitude, longitude, and timestamp. Response: Nothing.

2. Client receives location updates

Data sent: Friend location data and timestamp.

3. WebSocket initialization

Request: Client sends latitude, longitude, and timestamp. Response: Client receives friends' location datm

4. Subscribe to a new friend

Request: WebSocket server sends friend ID. Response: Friend's latest latitude, longitude, and timestamp.

5. Unsubscribe a friend

Request: WebSocket server sends friend ID. Response. Nothing.

HTTP requests: the API servers handle tasks like adding/removing friends, updating user profiles, etc. These are very common and we will not go into detail here.

### Data model

Another important element to discuss is the data model. We already talked about the User DB in the high-level design, so let's focus on the location cache and location history database.

### Location cache

The location cache stores the latest locations of all active users who have had the nearby friends feature turned on. We use Redis for this cache. The key/value of the cache is shown in Table 2.1.

| key | value |
| --- | --- |
| user_id | {latitude, longitude, timestamp} |

*Table 2.1: Location cache*

Why don't we use a database to store location data?

The "nearby friends" feature only cares about the current location of a user. Therefore, we only need to store one location per user. Redis is an excellent choice because it provides super-fast read and write operations, It supports TTL, which we use to auto-purge users from the cache who are no longer active. The current locations do not need to be durably stored. If the Redis instance goes down, we could replace it with an empty new instance and let the cache be filled as new location updates stream in. The active users could miss location updates from friends for an update cycle or two while the new cache warms. It is an acceptable tradeoff. In the deep dive section, we will discuss ways to lessen the impact on users when the cache gets replaced.

Location history database The location history database stores users' historical location data and the schema looks like this:

user id latitude longitude timestamp

We need a database that handles the heavy-write workload well and can be horizontally scaled. Cassandra is a good candidate. We could also use a relational database. However, with a relational database, the historical data would not fit in a single instance so we need to shard that data. The most basic approach is to shard by user ID. This sharding scheme ensures that load is evenly distributed among all the shards, and operationally, it is easy to maintain.

## Step 3 - Design Deep Dive

Tie high-level design we created in the previous section works in most cases, but it will likely break at our scale. In this section, we work together to uncover the bottlenecks as we increase the scale, and along the way work on solutions to eliminate those bottlenecks.

How well does each component scale? API servers

The methods to scale the RESTful API tiers are well understood. These are stateless servers, and there are many ways to auto-scale the clusters based on CPU usage, load, or 1/0. We will not go into detail here.

### WebSocket servers

For the WebSocket cluster, it is not difficult to auto-scale based on usage. However, the WebSocket servers are stateful, so care must be taken when removing existing nodes. Before a node can be removed, all existing connections should be allowed to drain. To achieve that. we can mark a node as "draining" at the load balancer so that no new Socket connections will be routed to the draining server. Once all the existing connec. tions are closed (or after a reasonably long wait). the server is then removed.

Releasing a new version of the application software on a WebSocket server requires same level of care. Jt is worth noting that effective auto-scaling of stateful servers is the job of a good load balancer. Most cloud load balancers handle this job very well.

Client initialization

'the mobile client on startup establishes a persistent WebSocket connection with one of the WebSocket server instances. Each connection is long-running. Most modern Ian. guages are capable of maintaining many long-running connections with a reasonably, small memory footprint.

When a WebSocket connection is initialized, the client sends the initial location of the user, and the server performs the following tasks in the WebSocket connection hane dler.

I. It updates the user's location in the location cache.

2. It saves the location in a variable of the connection handler for subsequent calculations.
3. It loads all the user's friends from the user database.
4. It makes a batched request to the location cache to fetch the locations for all the friends. Note that because we set a TTL on each entry in the location cache to match our inactivity timeout period, if a friend is inactive then their location will not be in the location cache.
5. For each location returned by the cache, the server computes the distance between the user and the friend at that location. If the distance is within the search radius, the friend's profile, location, and last updated timestamp are returned over the Web Socket connection to the client.
6. For each friend, the server subscribes to the friend's channel in the Redis Pub/Sub server. We will explain our use of Redis Pub/Sub shortly. Since creating a new chan• nel is cheap, the user subscribes to all active and inactive friends. The inactive friends will take up a small amount of memory on the Redis Pub/Sub server, but they will not consume any CPU or 1/0 (since they do not publish updates) until they come online.
7. It sends the user's current location to the user's channel in the Redis Pub/Sub servet

### User database

The user database holds two distinct sets of data: user profiles (user II), usernarne, profile URL, etc.) and friendships. These datasets at our design scale will likely not fit ina single relational database instance. Tie good news is that the data is horizontally scalable bv sharding based on user ID. Relational database sharding is a very common tech nique.

As a side note. at the scale we are designing for, the user and friendship datasets will likely bc managed by a dedicated team and be available via an internal API. In this scenario, the WebSocket servers will use the internal API instead of querying the database directly to fetch user and friendship-related data. Whether accessing via API or direct database queries, it does not make much difference in terms of functionality or performance.

Location cache

We choose Redis to cache the most recent locations of all the active users. As mentioned earlier, we also set a TTL on each key. The TTL is renewed upon every location update. This puts a cap on the maximum amount of memory used. With 10 million active users at peak, and with each location taking no more than 100 bytes, a single modern Redis server with many GBs of memory should be able to easily hold the location information for all users.

However, with 10 million active users roughly updating every 30 seconds, the Redis server will have to handle 334K updates per second. That is likely a little too high, even for a modern high-end server. Luckily, this cache data is easy to shard. The location data for each user is independent, and we can evenly spread the load among several Redis servers by sharding the location data based on user ID.

To improve availability, we could replicate the location data on each shard to a standby node. Ifthe primary node goes down, the standby could be quickly promoted to minimize down time.

### Redis Pub/Sub server

The Pub/Sub server is used as a routing layer to direct messages (location updates) from one user to all the online friends. As mentioned earlier, we choose Redis Pub/Sub because it is very lightweight to create new channels. A new channel is created when someone subscribes to it. Ifa message is published to a channel that has no subscribers, the message is dropped, placing very little load on the server. When a channel is created, Redis uses a small amount of memory to maintain a hash table and a linked list [3] to track the subscribers. If there is no update on a channel when a user is offline, no CPU cycles are used after a channel is created. We take advantage of this in our design in the following ways:

1. We assign a unique channel to every user who uses the "nearby friends" feature. A user would, upon app initialization, subscribe to each friend's channel, whether the friend is online or not. This simplifies the design since the backend does not need to handle subscribing to a friend's channel when the friend becomes active, or handling unsubscribing when the friend becomes inactive.
2. The tradeoff is that the design would use more memory. As we will see later, memory use is unlikely to be the bottleneck. Trading higher memory use for a simpler architecture is worth it in this case.

How many Redis Pub/Sub servers do we need? Let's do some math on memory and CPU usage.

### Memory usage

Assuming a channel is allocated for each user who uses the nearby friends feature, we need 100 million channels ($1\text{ billion} \times 10\%$). Assuming that on average a user has 100 active friends using this feature (this includes friends who are nearby, or not), and it takes about 20 bytes of pointers in the internal hash table and linked list to track each subscriber, it will need about 200GB ($100\text{ million} \times 20\text{ bytes} \times 100\text{ friends} / 10^9 = 200\text{GB}$) to hold all the channels. For a modern server with 100GB of memory, we will need about 2 Redis Pub/Sub servers to hold all the channels.

### CPU usage

As previously calculated, the Pub/Sub server pushes about 14 million updates per second to subscribers. Even though it is not easy to estimate with any accuracy how many messages a modern Redis server could push a second without actual benchmarking, it is safe to assume that a single Redis server will not be able to handle that load. Let's pick a conservative number and assume that a modern server with a gigabit network could handle about 100,000 subscriber pushes per second. Given how small our location update messages are, this number is likely to be conservative. Using this conservative estimate, we will need to distribute the load among 14 million / 100,000 = 140 Redis servers. Again, this number is likely too conservative, and the actual number of servers could be much lower.

### From the math, we conclude that:

- The bottleneck of Redis Pub/Sub server is the CPU usage, not the memory usage.
- To support our scale, we need a distributed Redis Pub/Sub cluster.

### Distributed Redis Pub/Sub server cluster

How do we distribute the channels to hundreds of Redis servers? The good news is that the channels are independent of each other. This makes it relatively easy to spread the channels among multiple Pub/Sub servers by sharding, based on the publisher's user ID. Practically speaking though, with hundreds of Pub/Sub servers, we should go into a bit more detail on how this is done so that operationally it is somewhat manageable, as servers inevitably go down from time to time.

Here, we introduce a service discovery component to our design. There are many service discovery packages available, with etcd [4] and ZooKeeper [5] among the most popular ones. Our need for the service discovery component is very basic. We need these two features:

1. The ability to keep a list of servers in the service discovery component, and a simple UI or API to update it. Fundamentally, service discovery is a small key-value store for holding configuration data. Using Figure 2.9 as an example, the key and value for the hash rtng could look like this: Kev: /config/pub_sub_ring "p_2", "p_3", "p-4"J Value:
2. The ability for clients (in this case, the WebSocket servers) to subscribe to any updates to the "Value- (Redis Pub/Sub servers).

Under the "Key" mentioned in point 1, we store a hash ring of all the active Redis Pub/Sub servers in the service discovery component (See the consistent hashing chapter in Volume 1 of the System Design Interview book or [6] on details of a hash ring). The hash ring is used by the publishers and subscribers of the Redis Pub/Sub servers to determine the Pub/Sub server to talk to for each channel. For example, channel 2 lives in Redis Pub/Sub server 1 in Figure 2.9.

![Figure 2.9: Consistent hashing](assets/fig_2_9.png)
*Figure 2.9: Consistent hashing*

Figure 2.10 shows what happens when a WebSocket server publishes a location update to a useÖs channel.

![Figure 2.10: Figure out the correct Redis Pub/Sub server](assets/fig_2_10.png)
*Figure 2.10: Figure out the correct Redis Pub/Sub server*

1. Tie WebSocket server consults the hash ring to determine the Redis Pub/Sub servet to write to. The source of truth is stored in service discovery, but for efficiency, a i copy of the hash ring could be cached on each WebSocket server. The WebSocket server subscribes to any updates on the hash ring to keep its local in-memory copy up to date.
2. WebSocket server publishes the location update to the user's channel on that Redis Pub/Sub server.

Subscribing to a channel for location updates uses the same mechanism.

### Scaling considerations for Redis Pub/Sub servers

How should we scale the Redis Pub/Sub server cluster? Should we scale it up and down daily, based on traffic patterns? This is a very common practice for stateless servers because it is low risk and saves costs. To answer these questions, let's examine some of the properties of the Redis Pub/Sub server cluster.

l. the messages sent on a Pub,'Sub channel are not persisted in memory or on disk -Ihcy are sent to all subscribers of the channel and removed immediately after. If there are no subscrlbcrs, the messages are just dropped. In this sense, the data going through the Pub/Sub channel is stateless.

2. I lowever. there are indeed states stored in the Pub/Sub servers for the channels. Specifically, the subscriber list for each channel is a key piece of the states tracked by the Pub/Sub servers. Ifa channel is moved, which could happen when the channel's Pub/Sub server is replaced, or if a new server is added or an old server removed on the hash ring, then every subscriber to the moved channel must know about it, so they could unsubscribe from the channel on the old server and resubscribe to the replacement channel on the new server. In this sense, a Pub/Sub server is stateful, and coordination with all subscribers to the server must be orchestrated to minimize service interruptions.

For these reasons, we should treat the Redis Pub/Sub cluster more like a stateful cluster, similar to how we would handle a storage cluster. With stateful clusters, scaling up or down has some operational overhead and risks, so it should be done with careful planning. cluster is normally over-provisioned to make sure it can handle daily peak traffic with some comfortable headroom to avoid unnecessary resizing of the cluster.

When we inevitably have to scale, be mindful of these potential issues:

- When we resize a cluster, many channels will be moved to different servers on the hash ring. When the service discovery component notifies all the WebSocket servers of the hash ring update, there will be a ton of resubscription requests.
- During these mass resubscription events, some location updates might be missed by the clients. Although occasional misses are acceptable for our design, we should minimize the occurrences.
- Because of the potential interruptions, resizing should be done when usage is at its lowest in the day.

How is resizing actually done? It is quite simple. Follow these steps:

- Determine the new ring size, and if scaling up, provision enough new servers. Update the keys of the hash ring with the new content.
- Monitor your dashboard. There should be some spike in CPU usage in the WebSocket cluster.

Using the hash ring from Figure 2.9 above, if we were to add 2 new nodes, say, p_5, and p-6, the hash ring would be updated like this: Old: [ p 1 - "p-2", "p-3", 'Ip-4"] New: [ "p_l", "p-2", p 3

### Operational considerations for Redis Pub/Sub servers

The operational risk of replacing an existing Redis Pub/Sub server is much, much lower. It does not cause a large number of channels to be moved. Only the channels on the server being replaced will need to be handled. This is good because servers inevitably go down and need to be replaced regularly.

When a Pub/Sub server goes down, the monitoring software should alert the on-call operator. Precisely how the monitoring software monitors the health of a Pub/Sub server is beyond the scope of this chapter, so it is not covered. The on-call operator updates the hash ring key in service discovery to replace the dead node with a fresh standby node. The WebSocket servers are notified about the update and each one then notifies its connection handlers to re-subscribe to the channels on the new Pub/Sub server. Each WebSocket handler keeps a list of all channels it has subscribed to, and upon receiving the notification from the server, it checks each channel against the hash ring to determine if a channel needs to be re-subscribed on a new server.

Using the hash ring from Figure 2.9 above, if `p_1` went down, and we replace it with `p1_new`, the hash ring would be updated like so:

```text
Old: ["p_1", "p_2", "p_3", "p_4"]
New: ["p_1_new", "p_2", "p_3", "p_4"]
```

![Figure 2.11: Replace Pub/Sub server](assets/fig_2_11.png)
*Figure 2.11: Replace Pub/Sub server*

### Adding/removing friends

What should the client do when the user adds or removes a friend? When a new friend is added, the client's WebSocket connection handler on the server needs to be notified, so it can subscribe to the new friend's Pub/Sub channel.

Since the "nearby friends" feature is within the ecosystem of a larger app, we can assume that the "nearby friends" feature could register a callback on the mobile client whenever a new friend is added. The callback, upon invocation, sends a message to the WebSocket server to subscribe to the new friend's Pub/Sub channel. The WebSocket server also returns a message containing the new friend's latest location and timestamp, if they are active.

Likewise, the client could register a callback in the application whenever a friend is removed. callback would send a message to the WebSocket server to unsubscribe from the friend's Pub/Sub channel.

This subscribe/unsubscribe callback could also be used whenever a friend has opted in or out of the location update.

### Users with many friends

It is worth discussing whether a user with many friends could cause performance hotspots in our design. We assume here that there is a hard cap on the number of friends. (Facebook has a cap of 5,000 friends, for example). Friendships are bidirectional. We are not talking about a follower model in which a celebrity could have millions of followers.

In a scenario with thousands of friends, the Pub/Sub subscribers will be scattered among the many WebSocket servers in the cluster. update load would be spread among them and it's unlikely to cause any hotspots.

The user would place a bit more load on the Pub/Sub server where their channel lives. Since there are over 100 Pub/Sub servers, these "whale" users would be spread out among the Pub/Sub servers and the incremental load should not overwhelm any single one.

### Nearby random person

You might call this section an extra credit, as it's not in the initial functional requirements. What if the interviewer wants to update the design to show random people who opted-in to location-sharing?

One way to do this while leveraging our design is to add a pool of Pub/Sub channels by geohash. (See Chapter 1 Proximity Service for details on geohash). As shown in Figure 2.12, an area is divided into four geohash grids and a channel is created for each grid.

![Figure 2.12: Redis Pub/Sub channels](assets/fig_2_12.png)
*Figure 2.12: Redis Pub/Sub channels*

Anyone within the grid subscribes to the same channel. Let's take grid 9q8znd for exam. ple as shown in Figure 2.13.

![Figure 2.13: Publish location update to random nearby person](assets/fig_2_13.png)
*Figure 2.13: Publish location update to random nearby person*

1. Here, when user 2 updates their location, the WebSocket connection handler come putes the user's geohash II) and sends the location to the channel for that geohash.
2. Anyone nearby who subscribes to the channel (exclude the sender) will receive a location update message.

TO handle people who are close to the border of a geohash grid, every client could subscribe to the geohash the user is in and the eight surrounding geohash grids. An example with all 9 geohash grids highlighted is shown in Figure 2.14.

![Figure 2.14: Nine geohash grids](assets/fig_2_14.png)
*Figure 2.14: Nine geohash grids*

Alternative to Redis Pub/Sub Is there any good alternative to using Redis Pub/Sub as the routing layer? The answer is a resounding yes. Erlang [7] is a great solution for this particular problem. We would argue that Erlang is a better solution than the Redis Pub/Sub proposed above. However, Erlang is quite a niche, and hiring good Erlang programmers is hard. But if your team has Erlang expertise, this is a great option.

So, why Erlang? Erlang is a general programming language and runtime environment built for highly distributed and concurrent applications. When we say Erlang here, we specifically talk about the Erlang ecosystem itself. This includes the language component (Erlang or Elixir [8]) and the runtime environment and libraries (the Erlang virtual machine called BEAM [9] and the Erlang runtime libraries called OTP [10]).

The power of Erlang lies in its lightweight processes. An Erlang process is an entity running on the BEAM VM. It is several orders of magnitude cheaper to create than a Linux process. A minimal Erlang process takes about 300 bytes, and we can have millions of these processes on a single modern server. If there is no work to do in an Erlang process, it just sits there without using any CPU cycles at all. In other words, it is extremely cheap to model each of the 10 million active users in our design as an individual Erlang process.

Erlang is also very easy to distribute among many Erlang servers. the operational overhead is very low, and there are great tools to support debugging live production issues, safely. The deployment tools are also very strong.

How would we use Erlang in our design? We would implement the WebSocket service in Erlang, and also replace the entire cluster of Redis Pub/Sub with a distributed Erlang application. In this application, each user is modeled as an Erlang process. The user process would receive updates from the WebSocket server when a user's location is updated by the client. Tie user process also subscribes to updates from the Erlang processes of the user's friends. Subscription is native in Erlang/OTP and it's easy to build. This form R mesh of connections that would efficiently route location updates from one user to many friends.

## Step 4 - Wrap Up

In this chapter, we presented a design that supports a nearby friends feature. Conceptus ally, we want to design a system that can efficiently pass location updates from one user to their friends.

Some of the core components include:

- WebSocket: real-time communication between clients and the server.
- Redis: fast read and write of location data.
- Redis Pub/Sub: routing layer to direct location updates from one user to all the online friends.

We first came up with a high-level design at a lower scale and then discussed challenges that arise as the scale increases. We explored how to scale the following:

### RESTful API servers

- WebSocket servers
- Data layer
- Redis Pub/Sub servers
- Alternative to Redis Pub/Sub

Finally, we discussed potential bottlenecks when a user has many friends and we proposed a design for the "nearby random person" feature.

Congratulations on getting this far! Now give yourselfapat on the back. Good job!

## Chapter Summary

view nearby friends functional req update nearby friend list non-functional req low latency step 1

5-milc radius location refresh interval: 30s estimation locate update qps: 334k restful api servers websocket servers redis location cache high-level design diagram location history database periodic location update Step 2 redis pub/sub server api design location cache Nearby Friends data model location history database api servers websocket servers user database scale each component location cache redis pub/sub server adding/removing friends step 3 alternative to redis pub/sub users with many friends nearby random person step 4

## wrap up

## Reference Material

111 Facebook Launches "Nearby Friends" https://techcrunch.com/2014/04/17/facebo ok-ncarby-friends/.

- [2] Redis Pub!Sub. https://redis.io/topics/pubsub,
- [3] Redis Pub!Sub under the hood. he-hood/.
- [4] etcd. https://etcd.io/.
- [5] Zookeeper. https://zookeeper.apache.org/.
- [6] Consistent hashingones. https://www.toptal.com/big-data/consistent-hashing.
- [7] Erlang. https://www.erlang.org/.
- [8] Elixir. https://elixir-lang.org/.
- [9] A brief introduction to BEAM. https://www.erlang.org/blog/a-brief-beam-primer/. (IO) OTP. https://www.erlang.org/doc/design_principles/des_princ.html.
