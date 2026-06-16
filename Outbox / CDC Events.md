## The core problem

Suppose your **Product Service** updates a product in PostgreSQL and must also notify Elasticsearch:

```text
Product price changed from ₹8,000 to ₹7,500
```

A naive implementation does two writes:

```java
database.updateProduct(product);       // succeeds
kafka.publish("ProductUpdated", event); // fails
```

But could we do
```java 
@Transaction
public void updateProduct(product){
	database.updateProduct(product);      
	kafka.publish("ProductUpdated", event); 
}
```

No we can't -> [[Why  @Transaction doesn't gurantee dual write ]]

Now the database says ₹7,500, but Elasticsearch may still show ₹8,000.

This is called the **dual-write problem**: one logical action requires writing to two separate systems, but they cannot be committed atomically in one normal database transaction. The **Transactional Outbox pattern** is designed to solve this inconsistency problem. ([AWS Documentation](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html?utm_source=chatgpt.com "Transactional outbox pattern - AWS Prescriptive Guidance"))

---

# 1. What is an Outbox event?

An **outbox event** is a business event stored as a row in an `outbox_events` table in the same database transaction as your main data update.

Instead of doing this:

```text
1. Update products table
2. Publish message to Kafka
```

you do this:

```text
One database transaction:
1. Update products table
2. Insert ProductUpdated event into outbox_events table
3. Commit
```

Example:

### `products` table

|id|name|price|
|---|---|--:|
|`p123`|Sony Wireless Headphones|7500|

### `outbox_events` table

|event_id|event_type|aggregate_id|payload|created_at|
|---|---|---|---|---|
|`e456`|`ProductUpdated`|`p123`|`{ "price": 7500 }`|`...`|

Both rows are written in the **same database transaction**.

So either:

```text
Product update succeeds + event is recorded
```

or:

```text
Neither happens
```

There is no state where the product changed but the system forgot that an event must be emitted.

---

# 2. What happens after the event is stored?

A separate component reads the new outbox row and publishes it to Kafka or another event bus:

```text
Product Service
   |
   | single DB transaction
   v
PostgreSQL
 ├── products table updated
 └── outbox_events row inserted
          |
          | picked up asynchronously
          v
        Kafka
          |
          v
Elasticsearch Indexer
          |
          v
Elasticsearch product document updated
```

The consumer may update:

- Elasticsearch search documents
    
- Redis cache
    
- Recommendation systems
    
- Inventory projections
    
- Notification systems
    
- Analytics pipelines
    

Debezium provides an **Outbox Event Router** specifically for capturing rows inserted into an outbox table and turning them into routed Kafka events. ([Debezium](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html?utm_source=chatgpt.com "Outbox Event Router"))

---

# 3. What is CDC?

**CDC** means **Change Data Capture**.

CDC is a mechanism that watches database changes and emits them as a stream of events.

For example, when this row changes:

```sql
UPDATE products
SET price = 7500
WHERE id = 'p123';
```

CDC can observe the committed database change and produce an event such as:

```json
{
  "table": "products",
  "operation": "UPDATE",
  "before": {
    "id": "p123",
    "price": 8000
  },
  "after": {
    "id": "p123",
    "price": 7500
  }
}
```

Tools such as **Debezium** typically capture changes from the database's transaction log, such as PostgreSQL WAL or MySQL binlog, rather than making your application manually publish every change. Debezium describes its connectors as producing streams from committed row-level database changes. ([Debezium](https://debezium.io/blog/2019/10/01/audit-logs-with-change-data-capture-and-stream-processing/?utm_source=chatgpt.com "Building Audit Logs with Change Data Capture and Stream ..."))

---

# 4. Outbox and CDC are not the same thing

They are commonly used together, but they solve different parts of the problem.

|Concept|What it is|
|---|---|
|**Outbox**|A pattern where the application stores a meaningful business event in a database table within the same transaction as the data update.|
|**CDC**|A mechanism that observes committed database changes and streams them elsewhere.|
|**Outbox + CDC**|The application writes business events to the outbox table, and CDC automatically forwards those rows to Kafka.|

---

# 5. Direct CDC vs Outbox + CDC

There are two possible approaches.

## Approach A: Direct CDC from business tables

Your system watches changes directly on the `products` table:

```text
products table UPDATE
        |
        v
CDC captures row change
        |
        v
Kafka event
        |
        v
Elasticsearch updated
```

Example emitted change:

```json
{
  "table": "products",
  "operation": "UPDATE",
  "after": {
    "id": "p123",
    "name": "Sony Wireless Headphones",
    "price": 7500,
    "updated_at": "..."
  }
}
```

This is useful when consumers mainly need a replica or synchronized view of database rows, such as keeping a search index updated.

However, database row changes are not always clean business events. A consumer may see:

```text
Product row updated
```

but not know whether the intent was:

```text
ProductPriceReduced
ProductRenamed
ProductDiscontinued
InventoryRestocked
```

## Approach B: Outbox + CDC

Your application explicitly records the event meaning:

```text
products table UPDATE
outbox_events INSERT: ProductPriceChanged
        |
        v
CDC watches only outbox_events
        |
        v
Kafka: ProductPriceChanged
```

Example event:

```json
{
  "eventId": "e456",
  "eventType": "ProductPriceChanged",
  "productId": "p123",
  "oldPrice": 8000,
  "newPrice": 7500
}
```

This is better when downstream services need **business meaning**, not merely database synchronization.

---

# 6. In your product-search example

Suppose a seller updates a Sony headphones product.

## Without outbox

```text
1. Product Service updates PostgreSQL
2. Product Service tries to update Elasticsearch directly
3. Elasticsearch request fails
```

Result:

```text
Database:      ₹7,500
Elasticsearch: ₹8,000
Search result: stale price
```

## With Outbox + CDC

```text
1. Product Service begins DB transaction
2. Updates product row to ₹7,500
3. Inserts ProductUpdated event into outbox table
4. Commits transaction

5. CDC sees new outbox row
6. Publishes ProductUpdated event to Kafka
7. Search Indexer consumes event
8. Search Indexer updates Elasticsearch
```

Even when Elasticsearch is temporarily unavailable, the event remains in Kafka or can be retried by the consumer. Your search index becomes **eventually consistent** with the source database rather than silently losing the update.

---

# 7. Does Elasticsearch get full objects or only IDs here?

Either design is possible.

### Option 1: Event contains the full searchable document

```json
{
  "eventType": "ProductUpdated",
  "product": {
    "id": "p123",
    "name": "Sony Wireless Headphones",
    "brand": "Sony",
    "price": 7500,
    "category": "Headphones"
  }
}
```

The indexer directly writes this into Elasticsearch.

```text
Kafka event → Elasticsearch update
```

This avoids an extra database lookup and is common when the event already contains everything needed for search.

### Option 2: Event contains only the product ID

```json
{
  "eventType": "ProductUpdated",
  "productId": "p123"
}
```

Then the indexer does:

```text
Kafka event → fetch latest product from DB/service → update Elasticsearch
```

This keeps events small, but adds another lookup and can create more load.

For a product search index, a common practical design is to publish enough product fields in the event for the indexer to update Elasticsearch directly.

---

# 8. Important reliability detail: duplicate events

Outbox and CDC usually guarantee that events are not silently lost, but an event may sometimes be delivered more than once due to retries.

Therefore, consumers should be **idempotent**.

For Elasticsearch, that often means:

```text
Update document with productId = p123
```

rather than:

```text
Blindly insert a new document every time an event arrives
```

Then processing the same `ProductUpdated` event twice still leaves one correct product document.

---

## Mental model

```text
Outbox = safely record that an event must happen.

CDC = detect committed database changes and stream them out.

Outbox + CDC = safely record business events in your DB, then automatically publish them to Kafka for systems like Elasticsearch to consume.
```

For a system design interview, use **Outbox + CDC** when you need to reliably propagate database changes to Kafka, Elasticsearch, caches, notification systems, or other microservices without risking lost updates.