# Elasticsearch In System Design Interviews

## Core Mental Model

Elasticsearch is useful when you need:

```text
fast search + filtering + ranking over large denormalized data
```

It is usually not the source of truth.

```text
Primary DB → Elasticsearch → Search API → User
```

Use Elasticsearch to **find candidates fast**.

Use DB/services to **verify correctness**.

---

# Use Cases

## Full-Text Search

Use when users search natural text.

Examples:

```text
search restaurants by name
search products by title
search documents by content
search users by bio
search jobs by description
```

Why Elasticsearch:

```text
tokenization
inverted index
relevance scoring
stemming
synonyms
fuzzy matching
```

Good interview phrase:

```text
Use Elasticsearch when exact database lookup is not enough and relevance-based text search is needed.
```

---

## Autocomplete

Use when suggestions appear while typing.

Examples:

```text
"bur" → Burger King, burger, Burma Burma
"iph" → iPhone, iPhone case
```

Handled using:

```text
edge n-grams
completion suggester
prefix matching
popular query index
```

---

## Typo-Tolerant Search

Use when wrong spelling should still return results.

Examples:

```text
"buger" → burger
"iphne" → iphone
"zomto" → zomato
```

Handled using:

```text
fuzzy query
edit distance
phonetic matching
synonym expansion
```

---

## Search Ranking

Use when result order matters.

Examples:

```text
best restaurants first
most relevant products first
nearest high-rated doctors first
best matching candidates first
```

Ranking signals:

```text
text relevance
distance
rating
popularity
freshness
availability
sponsored boost
personalization score
```

---

## Faceted Search

Use when search results show filters with counts.

Examples:

```text
Brand: Nike (120), Adidas (80)
Price: ₹0-1000 (45)
Rating: 4+ (200)
Cuisine: Chinese (50)
```

Handled using:

```text
aggregations
terms buckets
range buckets
histograms
```

Common in:

```text
Amazon
Flipkart
Myntra
Zomato
job portals
travel apps
```

---

## Filtered Search

Use when users combine text + filters.

Examples:

```text
"pizza" + rating > 4 + open now + within 3 km
"laptop" + brand Dell + RAM 16GB + price < 70000
```

Handled using:

```text
full-text query + structured filters
```

---

## Geo Search

Use when searching nearby entities.

Examples:

```text
restaurants near me
hotels within 5 km
gyms nearby
nearby service providers
nearby stores
```

Handled using:

```text
geo_point
geo_distance
geo_bounding_box
sort by distance
```

Good for relatively stable location entities.

---

## Catalog Search

Use for large searchable catalogs.

Examples:

```text
e-commerce products
restaurant listings
food menu items
movie catalog
book catalog
real estate listings
vehicle listings
```

Why:

```text
large number of searchable attributes
text + filters + ranking
fast user-facing search
```

---

## Document Search

Use for searching documents.

Examples:

```text
Notion search
Google Drive-like search
company wiki
legal docs
PDF search
support articles
knowledge base
```

Index:

```text
title
body
tags
author
createdAt
permissions metadata
```

Important:

```text
permission checks must be handled carefully before returning results.
```

---

## Log Search

One of Elasticsearch’s strongest use cases.

Examples:

```text
search payment-service errors
find logs by requestId
debug 500 errors
trace user activity
```

Index:

```text
timestamp
service
level
message
requestId
traceId
userId
errorCode
```

Often used with:

```text
Kibana
OpenSearch Dashboards
ELK stack
```

---

## Monitoring And Analytics

Use for operational analytics.

Examples:

```text
error rate by service
API latency over time
top failing endpoints
logs per minute
status code distribution
```

Handled using:

```text
time-series indexes
aggregations
histograms
date buckets
```

---

## Audit Search

Use when admins need to search historical events.

Examples:

```text
who changed this order
who updated restaurant details
who logged into admin panel
who refunded payment
```

Index:

```text
actor
action
entityId
timestamp
metadata
```

---

## Admin Panel Search

Use for internal flexible search.

Examples:

```text
search user by email/name/phone
search order by ID/status/customer
search restaurant by name/location
search support ticket by text
```

Useful because admin queries are often flexible and unpredictable.

---

## Recommendations Candidate Retrieval

Use only for first-stage candidate retrieval.

Examples:

```text
find candidate restaurants matching cuisine/location
find candidate jobs matching skills
find candidate products matching user intent
```

Then ranking may happen elsewhere using ML/service logic.

Pattern:

```text
Elasticsearch retrieves candidates
ranking service reorders results
DB verifies final state
```

---

# Non-Use Cases

## Primary Source Of Truth

Do not use Elasticsearch as the main database for critical entities.

Bad use:

```text
orders stored only in Elasticsearch
payments stored only in Elasticsearch
wallet balance stored only in Elasticsearch
inventory stored only in Elasticsearch
```

Why not:

```text
not designed for strong transactional correctness
eventual consistency
updates are expensive
no strong relational constraints
not ideal for business invariants
```

Use:

```text
PostgreSQL / MySQL / MongoDB / DynamoDB
```

---

## Financial Transactions

Bad fit:

```text
wallet balance
payment state
ledger
refunds
settlements
banking records
```

Reason:

```text
needs ACID guarantees, idempotency, strong consistency, audit correctness
```

Use:

```text
relational DB
ledger system
transactional store
```

Elasticsearch can be used only for searching transaction logs, not owning them.

---

## Order State Machine

Bad fit:

```text
CREATED → PAID → ACCEPTED → PREPARING → DELIVERED
```

Do not let Elasticsearch own order state.

Use DB/service for state transitions.

Elasticsearch can store a searchable copy:

```text
orderId
customerName
status
createdAt
restaurantName
```

---

## Real-Time Driver Location Source

It might seem useful because Elasticsearch has geo queries, but it is usually not ideal for highly volatile live location.

Bad fit:

```text
Uber driver location updated every few seconds
live delivery partner tracking
high-frequency moving objects
```

Better tools:

```text
Redis GEO
in-memory geo index
custom location service
Kafka streams
specialized geospatial systems
```

Elasticsearch may be used for less frequently changing places, not live moving entities.

---

## Inventory Correctness

Bad fit:

```text
only 3 items left
seat availability
ticket availability
hotel room availability
stock count
```

Why:

```text
stale index can cause overselling
needs atomic updates/locking
```

Use DB/cache with transactional control.

Elasticsearch can help users discover products, but final availability must be checked from source of truth.

---

## Authentication And Authorization Store

Bad fit:

```text
passwords
sessions
JWT blacklist
permission source of truth
role assignments
```

Use:

```text
auth service
relational DB
Redis for sessions/tokens
IAM system
```

Elasticsearch can index permission metadata for filtering, but should not own auth.

---

## Queue / Message Broker

Bad fit:

```text
task queue
event streaming
retries
job processing
pub-sub
```

Use:

```text
Kafka
RabbitMQ
SQS
Redis Streams
Celery queue
```

Elasticsearch stores searchable data; it is not a reliable work queue.

---

## Cache Replacement

Bad fit:

```text
using Elasticsearch instead of Redis for hot key-value lookup
```

Use Redis/memcached for:

```text
session cache
rate limiter counters
hot config
temporary tokens
fast key-value access
```

Elasticsearch is heavier and optimized for search, not simple low-latency key-value caching.

---

## Relational Joins

Bad fit:

```text
complex joins across normalized tables
foreign key constraints
many-to-many transactional relations
```

Elasticsearch prefers denormalized documents.

Instead of joining at query time:

```text
build a searchable document in advance
```

Example:

```json
{
  "restaurantId": "r1",
  "name": "ABC Cafe",
  "cuisines": ["Italian"],
  "menuItems": ["Pizza", "Pasta"],
  "rating": 4.3
}
```

---

## Heavy Frequent Updates

Bad fit when documents change extremely frequently.

Examples:

```text
stock every second
live game state
live cursor position
real-time counters
high-frequency bidding values
```

Reason:

```text
Elasticsearch updates are internally delete + reindex
```

Use:

```text
Redis
specialized real-time store
event stream
primary DB
```

---

## Strongly Consistent Reads

Bad fit when user must always see the latest value immediately.

Examples:

```text
bank balance
payment success
seat booked or not
exam submission state
order payment state
```

Elasticsearch is near-real-time, not strictly real-time.

Use source-of-truth DB.

---

## Small Exact Lookup System

If the only query is:

```text
get user by id
get order by id
get product by id
```

Elasticsearch is unnecessary.

Use DB primary key lookup or cache.

Elasticsearch becomes useful when query becomes:

```text
search by text
rank by relevance
filter by many dimensions
aggregate counts
```

---

# Rule Of Thumb

Use Elasticsearch when the requirement contains words like:

```text
search
autocomplete
filter
rank
relevance
fuzzy
typo tolerance
nearby
facets
aggregations
logs
analytics
document search
```

Avoid Elasticsearch when the requirement contains words like:

```text
transaction
payment
balance
inventory correctness
locking
queue
source of truth
strong consistency
authorization
high-frequency updates
```

---

# Interview Template

Say this:

```text
I would use Elasticsearch as a secondary denormalized search index, not as the primary database. The primary DB remains the source of truth. Elasticsearch will store searchable documents optimized for full-text search, filtering, ranking, geo queries, and aggregations. Updates from the DB can be propagated asynchronously through a worker, queue, outbox pattern, or CDC pipeline. Since the index can be stale, correctness-sensitive flows like price, stock, payment, order status, and booking availability must be verified against the primary DB before final action.
```

This is the safest system-design answer.