## How Elasticsearch Stays In Sync With DB

Common patterns:

## 1. Synchronous Dual Write

Application writes to DB and then Elasticsearch:

```
API request   ↓write DB   ↓write Elasticsearch   ↓return success
```

Simple, but risky.

Problem:

```
DB write succeedsElasticsearch write fails
```

Now they are inconsistent.

## 2. Async Worker After DB Write

More common.

```
API request   ↓write DB   ↓publish event/message   ↓worker consumes event   ↓updates Elasticsearch
```

Example event:

```
{  "type": "RESTAURANT_UPDATED",  "restaurantId": "r1"}
```

Worker fetches latest DB data and updates Elasticsearch document.

This is common with:

```
KafkaRabbitMQSQSRedis Streamsbackground workers
```

## 3. Transactional Outbox Pattern

More reliable version.

Instead of directly publishing event after DB write:

```
DB transaction:  update restaurant table  insert event into outbox table
```

Then a worker reads the outbox table and pushes updates to Elasticsearch.

Flow:

```
API request   ↓DB transaction   ├── update main table   └── insert outbox event        ↓outbox worker        ↓Elasticsearch update
```

This prevents the classic failure:

```
DB updated but event was never published
```

## 4. Change Data Capture

Another common production pattern.

A CDC system reads database change logs:

```
MySQL binlogPostgres WALMongoDB change stream
```

Then streams changes into Elasticsearch.

Flow:

```
DB commit   ↓DB change log   ↓CDC tool   ↓Kafka / connector   ↓Elasticsearch
```

Tools like Debezium are commonly used for this.

## 5. Periodic Reindexing

Sometimes systems rebuild the index periodically:

```
read all restaurants from DBrebuild Elasticsearch indexswap alias to new index
```

Used when:

```
mapping changedindex got corruptedranking logic changedlarge backfill needed
```

## Practical Mental Model

Elasticsearch sync is usually **async**, so staleness is expected:

```
DB updated at T1Elasticsearch updated at T1 + delay
```

Delay could be:

```
millisecondssecondsminutes during failure/backlog
```