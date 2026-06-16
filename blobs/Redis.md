# Redis — Technical Interview Revision Document

## 1. Definition

Redis is an **in-memory, network-accessible data structure store** commonly used as:

```text
Cache
Distributed lock coordinator
Rate limiter
Leaderboard / ranking store
Session store
Pub/Sub broker
Lightweight stream/event log
Queue
Geospatial index
Counter store
```

Redis is not just:

```text
key -> value
```

It is closer to:

```text
key -> in-memory data structure
```

Redis keys are strings. Values can be Redis-supported structures:

```text
String
Hash
List
Set
Sorted Set
Bitmap
HyperLogLog
Stream
Geospatial index
```

---

# 2. Core Properties

## 2.1 In-memory

Redis primarily keeps data in RAM.

Benefit:

```text
Very low latency
High throughput
Fast random access
```

Tradeoff:

```text
RAM is expensive
Dataset size is limited by memory
Eviction/persistence must be configured carefully
```

---

## 2.2 Single-threaded command execution model

Redis executes commands mostly sequentially on a single main thread.

Benefit:

```text
No user-visible race conditions inside one command
Atomic command execution
Simpler mental model
Very fast because no locking overhead
```

Tradeoff:

```text
One slow command can block others
Avoid O(N) commands on large keys
CPU-bound workloads can become bottlenecked
```

Bad commands in hot path:

```text
KEYS *
LRANGE huge_list 0 -1
SMEMBERS huge_set
HGETALL huge_hash
ZRANGE huge_zset 0 -1
```

Prefer:

```text
SCAN
SSCAN
HSCAN
ZSCAN
Pagination
Bounded ranges
```

---

## 2.3 Atomic operations

Individual Redis commands are atomic.

Example:

```redis
INCR rate:user:123
```

No two clients can corrupt this counter.

This is why Redis is useful for:

```text
rate limiting
distributed counters
locks
leaderboards
stock reservation counters
```

---

## 2.4 Optional durability

Redis can persist data using:

```text
RDB snapshots
AOF append-only file
RDB + AOF hybrid
```

But Redis is usually not treated like the primary source of truth unless the system is designed for that.

Interview-safe statement:

> Redis can be durable, but many Redis use cases accept some data loss or reconstructability. For strongly durable transactional data, prefer a database.

---

## 2.5 TTL support

Redis can automatically expire keys.

```redis
SET session:abc user123 EX 3600
EXPIRE cache:product:42 300
TTL cache:product:42
```

Useful for:

```text
cache expiry
session expiry
rate limiter windows
lock expiry
temporary tokens
```

---

# 3. General APIs / Commands

## 3.1 Connection model

Applications communicate with Redis over TCP using Redis clients.

Examples:

```text
Java -> Jedis / Lettuce / Redisson
Node.js -> ioredis / redis
Python -> redis-py
Go -> go-redis
```

Application flow:

```text
Service
  -> Redis client
      -> Redis server
          -> command executed
          -> response returned
```

---

## 3.2 String commands

```redis
SET key value
GET key
SET key value EX 60
SET key value NX
DEL key
INCR key
DECR key
MGET key1 key2
MSET key1 value1 key2 value2
```

Use for:

```text
cache values
counters
feature flags
simple tokens
rate limit counters
```

---

## 3.3 Hash commands

```redis
HSET user:123 name "Arpan" age 22
HGET user:123 name
HGETALL user:123
HINCRBY user:123 login_count 1
```

Use for:

```text
object-like data
user profiles
product metadata
session attributes
```

---

## 3.4 List commands

```redis
LPUSH queue:orders order123
RPOP queue:orders
BLPOP queue:orders 10
LRANGE queue:orders 0 10
```

Use for:

```text
simple queues
recent activity feed
ordered append/pop workflows
```

---

## 3.5 Set commands

```redis
SADD online_users user123
SREM online_users user123
SISMEMBER online_users user123
SMEMBERS online_users
SINTER set1 set2
SUNION set1 set2
```

Use for:

```text
unique membership
online users
tags
deduplication
mutual friends
```

---

## 3.6 Sorted Set commands

```redis
ZADD leaderboard 500 user123
ZINCRBY leaderboard 10 user123
ZRANGE leaderboard 0 9 REV WITHSCORES
ZRANK leaderboard user123
ZREVRANK leaderboard user123
```

Use for:

```text
leaderboards
top K
ranking
time-ordered indexes
priority queues
```

---

## 3.7 Pub/Sub commands

```redis
PUBLISH order_events "order_created"
SUBSCRIBE order_events
```

Use for:

```text
live notifications
chat fanout
cache invalidation signals
real-time events
```

Limitation:

```text
Plain Pub/Sub is not durable.
If subscriber is offline, message is lost.
```

---

## 3.8 Stream commands

```redis
XADD order_stream * orderId 123 status created
XREAD COUNT 10 STREAMS order_stream 0
XGROUP CREATE order_stream workers $
XREADGROUP GROUP workers worker-1 COUNT 10 STREAMS order_stream >
XACK order_stream workers message_id
```

Use for:

```text
durable-ish event processing
consumer groups
background workers
lightweight event queues
```

---

## 3.9 Geo commands

Redis geospatial indexes are built on top of sorted sets internally.

```redis
GEOADD drivers 77.5946 12.9716 driver:1
GEOADD drivers 77.6000 12.9800 driver:2
GEOSEARCH drivers FROMLONLAT 77.5946 12.9716 BYRADIUS 5 km
GEODIST drivers driver:1 driver:2 km
GEOPOS drivers driver:1
```

Use for:

```text
nearby drivers
nearby restaurants
nearby stores
location search
delivery matching
```

---

# 4. Running Example: Food Delivery System

Assume a Swiggy-like system.

Entities:

```text
User
Restaurant
MenuItem
Cart
Order
DeliveryPartner
Payment
```

Redis can support multiple features:

```text
cache restaurant/menu data
rate limit APIs
lock order/payment processing
track top restaurants
notify delivery updates
stream order events
geo-search nearby drivers
store sessions
deduplicate requests
```

---

# 5. Use Case 1 — Cache

## Problem

Restaurant menus are read frequently.

```text
User opens restaurant page
Service queries DB
DB returns restaurant + menu
```

If restaurant is popular, DB gets hit repeatedly for the same data.

## Redis usage

Cache restaurant menu.

```redis
GET cache:restaurant:42:menu
```

Cache miss:

```text
Redis miss
  -> query DB
  -> store result in Redis
  -> return response
```

```redis
SET cache:restaurant:42:menu "<serialized-menu-json>" EX 300
```

## Flow

```text
Request: GET /restaurants/42/menu

1. Service checks Redis.
2. If present, return cached menu.
3. If absent, query DB.
4. Store DB result in Redis with TTL.
5. Return menu.
```

## Good keys

```text
cache:restaurant:{restaurantId}:profile
cache:restaurant:{restaurantId}:menu
cache:menu_item:{itemId}
```

## Tradeoffs

Benefits:

```text
Reduces DB load
Improves latency
Handles hot data well
Simple to implement
```

Problems:

```text
Stale data
Cache invalidation complexity
Memory cost
Cache stampede
Hot key problem
```

## Cache invalidation strategies

### TTL-based

```redis
SET cache:restaurant:42:menu data EX 300
```

Simple but data may be stale for up to 5 minutes.

### Write-through invalidation

When restaurant updates menu:

```redis
DEL cache:restaurant:42:menu
```

Next read rebuilds cache.

### Write-through update

When DB updates menu, update Redis too.

Tradeoff:

```text
More consistent
But more write complexity
```

---

# 6. Use Case 2 — Rate Limiting

## Problem

User/bot sends too many requests.

Example:

```text
User can call search API max 100 times/minute.
```

## Redis usage

Use atomic counter + expiry.

```redis
INCR rate:user:123:search:2026-05-27T13:00
EXPIRE rate:user:123:search:2026-05-27T13:00 60
```

If counter exceeds 100:

```text
Reject request with 429 Too Many Requests
```

## Flow

```text
Request: GET /search?q=pizza

1. Build key for user + endpoint + window.
2. Increment counter in Redis.
3. If counter <= limit, allow.
4. Else reject.
```

## Fixed-window example

```text
Limit = 100/minute
Key = rate:user:123:search:minute:28928291
```

## Tradeoffs

Benefits:

```text
Atomic counters
Very fast
Works across multiple app servers
Protects services from abuse
```

Problems:

```text
Fixed window allows boundary bursts
Redis dependency becomes critical
Need different limits per endpoint/user tier
```

## Algorithms

```text
Fixed window
Sliding window
Token bucket
Leaky bucket
```

Interview-safe answer:

> Fixed window is simplest. Token bucket is better when you want controlled average rate but still allow short bursts.

---

# 7. Use Case 3 — Distributed Locking

## Problem

Two workers may process same order.

Example:

```text
Order payment callback arrives twice.
Worker A processes order.
Worker B also processes same order.
```

Need only one worker to process.

## Redis usage

Use `SET NX EX`.

```redis
SET lock:order:123 worker-abc NX EX 30
```

Meaning:

```text
Create lock only if absent.
Expire after 30 seconds.
```

If command succeeds:

```text
Worker owns lock.
```

If command fails:

```text
Another worker owns lock.
```

## Unlock safely

Store unique token as value:

```redis
SET lock:order:123 "worker-abc-random-token" NX EX 30
```

Unlock only if value matches.

Pseudo-logic:

```text
if GET lock == my_token:
    DEL lock
```

In production, use Lua script so check + delete is atomic.

## Tradeoffs

Benefits:

```text
Simple distributed mutual exclusion
Useful for duplicate job prevention
Fast
```

Problems:

```text
Lock expiry can be tricky
Worker may pause longer than TTL
Unsafe unlock can delete another worker's lock
Redis failover can break guarantees
```

Interview warning:

> Redis locks are fine for many practical systems, but for correctness-critical distributed coordination, use stronger systems like ZooKeeper, etcd, or database transactions.

---

# 8. Use Case 4 — Leaderboard / Top K

## Problem

Show top restaurants this week.

Score can be:

```text
orders count
rating-weighted score
revenue
clicks
```

## Redis usage

Use sorted set.

```redis
ZINCRBY leaderboard:restaurants:weekly 1 restaurant:42
ZINCRBY leaderboard:restaurants:weekly 1 restaurant:99
```

Get top 10:

```redis
ZRANGE leaderboard:restaurants:weekly 0 9 REV WITHSCORES
```

Get rank of restaurant:

```redis
ZREVRANK leaderboard:restaurants:weekly restaurant:42
```

## Flow

```text
Order placed for restaurant 42
  -> increment restaurant score in Redis

User opens "Top Restaurants"
  -> read top 10 from sorted set
```

## Tradeoffs

Benefits:

```text
Excellent for real-time ranking
Fast top K queries
Atomic score updates
Simple API
```

Problems:

```text
Memory usage grows with members
Need periodic reset/rollover
Redis may not be source of truth
Need anti-fraud filtering before incrementing score
```

Good key design:

```text
leaderboard:restaurants:daily:2026-05-27
leaderboard:restaurants:weekly:2026-W22
leaderboard:restaurants:city:delhi:weekly
```

---

# 9. Use Case 5 — Pub/Sub

## Problem

User should receive live order status updates.

Example:

```text
Order accepted
Food preparing
Rider assigned
Out for delivery
Delivered
```

## Redis usage

Publish update:

```redis
PUBLISH order_updates:123 "RIDER_ASSIGNED"
```

WebSocket server subscribes:

```redis
SUBSCRIBE order_updates:123
```

Then forwards message to connected user.

## Flow

```text
Order service changes status
  -> publishes Redis Pub/Sub event
WebSocket server receives event
  -> sends update to user's browser/app
```

## Tradeoffs

Benefits:

```text
Very low latency
Simple fanout
Good for online subscribers
```

Problems:

```text
Not durable
Offline subscribers miss messages
No replay
Weak fit for critical event processing
```

Use Pub/Sub for:

```text
live notifications
cache invalidation
real-time UI updates
```

Do not use plain Pub/Sub for:

```text
payment processing
order state source of truth
durable event pipeline
```

---

# 10. Use Case 6 — Streams / Event Processing

## Problem

Order events need to be processed by background workers.

Example:

```text
Order created
Payment completed
Restaurant accepted
Assign delivery partner
Send notification
Update analytics
```

## Redis usage

Use Redis Streams.

```redis
XADD order_events * orderId 123 event ORDER_CREATED
```

Consumer group:

```redis
XGROUP CREATE order_events delivery-workers $
```

Worker reads:

```redis
XREADGROUP GROUP delivery-workers worker-1 COUNT 10 STREAMS order_events >
```

Acknowledge:

```redis
XACK order_events delivery-workers message_id
```

## Flow

```text
Order service writes event to stream
Worker consumes event
Worker processes event
Worker ACKs event
```

## Tradeoffs

Benefits:

```text
More durable than Pub/Sub
Supports consumer groups
Supports replay/pending messages
Useful for lightweight queues
```

Problems:

```text
Not a full Kafka replacement
Memory/storage management needed
Consumer lag must be monitored
Operational complexity increases
```

Use Redis Streams when:

```text
You need lightweight event processing
Throughput is moderate
Redis is already in stack
Replay requirements are limited
```

Prefer Kafka when:

```text
Large-scale event streaming
Long retention
High throughput
Multi-service event log
Strong ecosystem needed
```

---

# 11. Use Case 7 — Queues

## Problem

Some work should not happen inside request-response path.

Example:

```text
Send order confirmation SMS
Send email receipt
Generate invoice
Update analytics
```

## Redis List queue

Producer:

```redis
LPUSH queue:email_jobs "{orderId:123,userId:456}"
```

Consumer:

```redis
BRPOP queue:email_jobs 0
```

## Tradeoffs

Benefits:

```text
Simple
Fast
Good for small background jobs
```

Problems:

```text
Poor visibility compared to real queues
Retry/dead-letter handling must be built
Message loss possible depending on design
```

Better alternative inside Redis:

```text
Redis Streams
```

because they support:

```text
consumer groups
acknowledgement
pending entries
replay
```

---

# 12. Use Case 8 — Session Store

## Problem

Multiple backend servers need access to user sessions.

Example:

```text
User logs in on app server A.
Next request goes to app server B.
Server B needs session data.
```

## Redis usage

```redis
SET session:token123 "{userId:123, role:USER}" EX 86400
GET session:token123
```

## Tradeoffs

Benefits:

```text
Centralized session store
Fast reads
TTL-based automatic expiry
Works across multiple app servers
```

Problems:

```text
Redis outage can log users out
Session data must be kept small
Security-sensitive data must be protected
```

---

# 13. Use Case 9 — Idempotency / Duplicate Request Protection

## Problem

Payment callback or order placement request is retried.

Without protection:

```text
Same order may be processed twice.
```

## Redis usage

```redis
SET idempotency:payment:txn_abc processed NX EX 86400
```

If key already exists:

```text
Do not process again.
Return previous result or ignore duplicate.
```

## Tradeoffs

Benefits:

```text
Prevents duplicate processing
Fast
Easy with SET NX
```

Problems:

```text
TTL duration must be chosen carefully
Need store previous response for perfect idempotency
Redis loss can allow duplicate processing
```

For payments, Redis idempotency can help, but final correctness should usually be enforced in DB too.

---

# 14. Use Case 10 — Geospatial Index

## Problem

Find nearby delivery partners for an order.

Example:

```text
Restaurant location:
lat = 12.9716
lon = 77.5946

Find drivers within 3 km.
```

## Redis usage

Add driver locations:

```redis
GEOADD geo:drivers:bangalore 77.5946 12.9716 driver:1
GEOADD geo:drivers:bangalore 77.6000 12.9800 driver:2
GEOADD geo:drivers:bangalore 77.6100 12.9900 driver:3
```

Search nearby drivers:

```redis
GEOSEARCH geo:drivers:bangalore FROMLONLAT 77.5946 12.9716 BYRADIUS 3 km WITHDIST ASC COUNT 10
```

Get distance:

```redis
GEODIST geo:drivers:bangalore driver:1 driver:2 km
```

Get position:

```redis
GEOPOS geo:drivers:bangalore driver:1
```

Remove offline driver:

```redis
ZREM geo:drivers:bangalore driver:1
```

## Flow

```text
Driver location update
  -> update Redis geo index

Order created
  -> search nearby drivers around restaurant
  -> filter by availability
  -> assign best driver
```

## Important detail

Redis Geo is useful for radius search, but it does not solve full dispatch optimization.

Actual driver assignment may also consider:

```text
driver availability
current order load
vehicle type
ETA
traffic
driver acceptance rate
restaurant prep time
fairness
surge logic
```

Redis gives candidates quickly. Business logic chooses final driver.

## Tradeoffs

Benefits:

```text
Fast nearby search
Simple commands
Good for location-based candidate lookup
```

Problems:

```text
Approximate earth-distance model
No complex routing/traffic awareness
Memory grows with tracked entities
Frequent location updates can be heavy
Need cleanup for stale drivers
```

Good key design:

```text
geo:drivers:bangalore
geo:restaurants:delhi
geo:stores:mumbai
```

For large systems, shard by city/region:

```text
geo:drivers:bangalore:zone:koramangala
geo:drivers:bangalore:zone:indiranagar
```

---

# 15. Redis as Primary DB — Should You?

Usually:

```text
No, not by default.
```

Redis can persist, but for most interview/system-design answers:

```text
Use Redis as cache/auxiliary fast store.
Use DB as source of truth.
```

Redis is acceptable as primary store when:

```text
Data is ephemeral
Data is reconstructable
Use case tolerates loss
Redis persistence/replication is configured
Operational team understands Redis failure modes
```

Examples where Redis can be primary-ish:

```text
leaderboard
temporary sessions
rate limit counters
online presence
short-lived queues
```

Examples where DB should remain source of truth:

```text
orders
payments
inventory
bank balance
user identity
audit logs
```

---

# 16. Common Redis Failure/Scaling Concepts

## 16.1 Cache stampede

Many requests miss cache simultaneously and hit DB.

Solution:

```text
TTL jitter
request coalescing
mutex lock during rebuild
serve stale while revalidating
pre-warming
```

---

## 16.2 Hot key

One key gets massive traffic.

Example:

```text
cache:restaurant:top:global
```

Solution:

```text
local in-process cache
key replication
sharding reads
CDN if applicable
split data
```

---

## 16.3 Eviction

If Redis memory is full, eviction policy matters.

Common policies:

```text
noeviction
allkeys-lru
volatile-lru
allkeys-lfu
volatile-ttl
```

Interview-safe statement:

> Cache Redis can use eviction. Lock/session/order-critical Redis should avoid unexpected eviction.

---

## 16.4 Replication

Redis can have replicas.

Use:

```text
primary handles writes
replicas handle reads
```

Tradeoff:

```text
replication lag
eventual consistency
failover complexity
```

---

## 16.5 Cluster mode

Redis Cluster partitions keyspace across nodes.

Benefit:

```text
horizontal scaling
larger dataset
higher throughput
```

Tradeoff:

```text
multi-key operations become harder
key design matters
client must support cluster
```

Use hash tags for colocating keys:

```text
user:{123}:profile
user:{123}:cart
user:{123}:session
```

---

# 17. Interview Decision Guide

## Use Redis when

```text
Need sub-millisecond / low-ms access
Data is hot
Data is temporary
Atomic counters help
TTL is useful
Ranking/top K is required
Nearby lookup is required
Cross-server shared state is needed
```

## Avoid Redis when

```text
Data must be strongly durable
Queries are complex and relational
Data does not fit in memory
Consistency is more important than latency
You need long-term event retention
Operational complexity is not worth it
```

---

# 18. One-line Use Case Revision

```text
Cache:
Fast reads, stale-data tradeoff.

Rate limiter:
Atomic counters/token buckets, rejects or delays excess traffic.

Distributed lock:
SET NX EX, useful but correctness-sensitive.

Leaderboard:
Sorted Set, fast rank/top K.

Pub/Sub:
Fast real-time fanout, not durable.

Streams:
Durable-ish event queue, consumer groups, lighter than Kafka.

Queue:
Background jobs, but retries/DLQ need design.

Session store:
Shared login/session state with TTL.

Idempotency:
Prevent duplicate processing with SET NX.

GeoIndex:
Nearby lookup using GEOADD/GEOSEARCH, not full routing/dispatch.
```

---

# 19. Compact Mental Model

Redis is best understood as:

```text
A fast shared in-memory data-structure server.
```

In interviews, do not say only:

```text
Redis is a cache.
```

Say:

```text
Redis is an in-memory data structure store used as a cache, coordination layer, counter store, leaderboard engine, lightweight queue/stream system, session store, and geospatial index. Its strength is low-latency atomic operations over specialized data structures; its tradeoffs are memory cost, possible staleness, persistence/failover complexity, and dangerous blocking commands on large keys.
```

