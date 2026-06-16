# Elasticsearch — Search, Discovery, Geo Queries, and System Design Usage

## 1. Definition

**Elasticsearch is a distributed search and analytics engine used to quickly find, filter, rank, and aggregate document-like data.**

It is optimized for read-heavy queries such as:

- Searching products, restaurants, jobs, videos, articles, or documents
    
- Combining text search with filters such as price, rating, category, or status
    
- Returning autocomplete suggestions
    
- Searching application logs and operational events
    
- Finding nearby entities using geographic coordinates
    
- Performing semantic/vector search when meaning-based retrieval is required
    

> [!important]  
> Elasticsearch is usually a **secondary, read-optimized search index**, not the authoritative database for business transactions.

---

## 2. Elasticsearch vs a Primary Database

A relational database such as PostgreSQL or MySQL is optimized for:

- Correct transactional updates
    
- Orders and payments
    
- Inventory reservation
    
- Account balances
    
- Unique constraints and relationships
    
- Strongly consistent business state
    

Elasticsearch is optimized for:

- Full-text search
    
- Ranking results by relevance
    
- Filtering and sorting large result sets
    
- Autocomplete and suggestions
    
- Geolocation-based discovery
    
- Log and event analysis
    
- Aggregations and facets
    

### Responsibility Split

|Concern|Preferred Store|
|---|---|
|Product source of truth|PostgreSQL / MySQL|
|Searchable product discovery|Elasticsearch|
|Inventory reservation|Inventory service / transactional DB|
|Checkout price verification|Pricing/Product service|
|Payments|Payment system|
|Search logs and operational events|Elasticsearch|
|Synchronizing search index|Kafka / CDC / Outbox pipeline|

---

## 3. How Normal Elasticsearch Search Works

Normal Elasticsearch search does **not** require machine learning.

Suppose a product is stored as:

```text
Sony Wireless Noise Cancelling Headphones
```

Elasticsearch analyzes the text into searchable terms:

```text
sony, wireless, noise, cancelling, headphones
```

It then builds an **inverted index**:

```text
sony        -> Product P102
wireless    -> Product P102, Product P212
headphones  -> Product P102, Product P305
```

When the user searches:

```text
wireless headphones
```

Elasticsearch:

1. Analyzes the query into terms.
    
2. Finds matching documents using the inverted index.
    
3. Scores matching documents by relevance.
    
4. Applies filters such as price or brand.
    
5. Returns ranked results.
    

### Default Ranking

Elasticsearch commonly uses **BM25** for keyword relevance ranking.

BM25 generally favors documents where:

- More important query terms match
    
- Rare terms match
    
- The field contains relevant terms without excessive repetition
    

Example:

```text
Query: "wireless headphones"

Higher ranked:
Sony Wireless Noise Cancelling Headphones

Lower ranked:
Bluetooth Speaker with Headphone Accessories
```

---

## 4. When Machine Learning Is Used

Machine learning is optional and is mainly involved in **semantic search** or model-based ranking.

### Classic Keyword Search

```text
Product: Sony Noise Cancelling Headphones
Query:   wireless headphones
```

This can be handled using:

```text
Inverted index + BM25 + filters
```

No ML is required.

### Semantic Search

```text
Product: Noise Cancelling Wireless Headphones
Query:   Something to block sound while travelling
```

The words may not directly match. Semantic search can represent both as vectors and recognize that they are conceptually related.

### Comparison

|Search Type|Example|Technique|
|---|---|---|
|Keyword search|`wireless headphones`|Inverted index + BM25|
|Typo tolerance|`headphons` → `headphones`|Edit distance / fuzzy matching|
|Synonym matching|`tv` → `television`|Configured synonym rules|
|Semantic search|`something quiet for flights` → headphones|Embeddings / vector search|
|ML reranking|Reorder top candidates with a model|Optional ranking model|

> [!note]  
> In system design interviews, begin with classic Elasticsearch search unless the problem explicitly needs AI-style natural-language retrieval, recommendations, or RAG.

---

# 5. Primary Capabilities of Elasticsearch

## 5.1 Full-Text Search

### What It Does

Searches natural-language text fields such as:

- Product names and descriptions
    
- Restaurant names and menu items
    
- Job titles and descriptions
    
- Video titles and tags
    
- Articles and documents
    
- Support tickets and messages
    

### Example

```text
Query: "sony wireless headphones"

Matches:
- Sony WH-1000XM5 Wireless Noise Cancelling Headphones
- Sony WH-CH720N Bluetooth Headphones
```

### Use Cases

|System|Searchable Content|
|---|---|
|Ecommerce|Products|
|Food delivery|Restaurants and dishes|
|Job portal|Jobs and candidates|
|Media platform|Movies and videos|
|Document system|Files and articles|
|Support platform|Tickets and conversations|

---

## 5.2 Relevance Ranking

### What It Does

Orders matching results according to how relevant they are to the query.

Basic ranking is based on text relevance. Applications can additionally boost documents using business signals.

### Example Ranking Signals

```text
final score =
    text relevance
  + popularity boost
  + rating boost
  + freshness boost
  + availability boost
  + sponsored boost
```

### Important Point

Elasticsearch does not automatically know:

- Which product is popular
    
- Which query is frequently searched
    
- Which product sells more
    
- Which product should be promoted
    

Your system must calculate and store those signals, then use them during ranking.

---

## 5.3 Exact and Range Filtering

### What It Does

Combines text search with structured conditions.

### Example

```text
Search: "sony wireless headphones"

Filters:
- brand = Sony
- price between ₹5,000 and ₹25,000
- rating >= 4
- inStock = true
```

### Use Cases

|System|Common Filters|
|---|---|
|Ecommerce|Brand, price, size, rating, stock|
|Food delivery|Cuisine, rating, vegetarian, open now|
|Jobs|Location, salary, company, remote|
|Hotels|Price, facilities, rating|
|Support tickets|Status, priority, assigned agent|

---

## 5.4 Sorting

### What It Does

Orders results by a stored field or derived distance.

Examples:

```text
price ascending
rating descending
publishedAt descending
distance ascending
popularity descending
```

### Caution

Sorting only by a business field can ignore text relevance.

For example, when searching for `sony headphones`, the most popular electronics item should not rank first unless it is also relevant to the query.

---

## 5.5 Autocomplete and Query Suggestions

There are two different autocomplete use cases.

### A. Entity Autocomplete

Returns actual searchable entities.

```text
User types: "iph"

Products:
- iPhone 16
- iPhone Charger
- iPhone Case
```

Ranking may use:

```text
text prefix match + product popularity
```

### B. Query Suggestion Autocomplete

Returns commonly searched query strings.

```text
User types: "iph"

Suggested searches:
- iphone 16
- iphone charger
- iphone case
```

This usually requires a separate suggestion index:

```json
{
  "query": "iphone 16",
  "weight": 50000
}
```

The weight may represent:

- Search frequency
    
- Trending score
    
- Recent popularity
    
- Business priority
    

### Key Distinction

|Feature|Returns|Ranking Basis|
|---|---|---|
|Entity autocomplete|Actual products/restaurants/users|Text match plus optional popularity|
|Query suggestions|Previously popular search phrases|Stored frequency or trend weight|

---

## 5.6 Typo Tolerance and Fuzzy Matching

### What It Does

Handles slightly incorrect user input.

```text
headphons  -> headphones
nik shooes -> nike shoes
```

### Use Cases

- Product search
    
- Restaurant search
    
- City and location search
    
- User search
    
- Document search
    

### Important Point

This is generally algorithmic fuzzy matching, not machine learning.

---

## 5.7 Faceted Search and Aggregations

### What It Does

Computes grouped counts and summary information over search results.

### Example: Product Search Facets

```text
Search: headphones

Brand:
- Sony (132)
- JBL (98)
- Bose (41)

Price:
- Under ₹2,000 (55)
- ₹2,000 – ₹5,000 (101)
- Above ₹5,000 (115)
```

### Use Cases

|System|Aggregations|
|---|---|
|Ecommerce|Brand counts, category counts, price buckets|
|Jobs|Jobs per city or experience level|
|Hotels|Properties by rating or amenities|
|Logs|Errors per service or endpoint|
|Analytics|Events grouped by type or time|

---

## 5.8 Geolocation Search

### What It Does

Finds and ranks entities based on geographic location.

Elasticsearch commonly stores:

|Geo Type|Meaning|Example|
|---|---|---|
|`geo_point`|A latitude/longitude point|Restaurant, store, hotel|
|`geo_shape`|A boundary or region|Delivery zone, city boundary|

### Common Geo Operations

|Capability|Question It Answers|
|---|---|
|Radius filter|Find entities within 5 km|
|Distance sort|Show nearest stores first|
|Distance boost|Prefer nearby relevant results|
|Bounding-box search|Show entities visible on the current map|
|Point-in-region lookup|Is the user inside this delivery zone?|
|Geo aggregation|Where is demand concentrated?|

Detailed geolocation examples are covered later in this note.

---

## 5.9 Log Search and Operational Analytics

### What It Does

Stores and searches application-generated events.

Example log document:

```json
{
  "timestamp": "2026-05-31T09:15:00",
  "service": "payment-service",
  "level": "ERROR",
  "requestId": "req-812",
  "message": "Payment gateway timeout"
}
```

Queries:

```text
Find ERROR logs from payment-service in the last 15 minutes.
Find all logs for requestId = req-812.
Count failed requests by endpoint.
```

### Use Cases

- Microservice debugging
    
- Distributed request tracing
    
- Error dashboards
    
- Security event investigation
    
- API monitoring
    
- Operational alerts
    

### Example Architecture

```text
Application Services
        |
        v
Log Collector / Kafka
        |
        v
Elasticsearch
        |
        v
Dashboard / Alerting System
```

---

## 5.10 Semantic and Vector Search

### What It Does

Retrieves results based on conceptual similarity instead of only exact word overlap.

### Example

```text
Stored content: "annual leave policy"
Query:          "vacation rules"
```

Or:

```text
Product: "noise cancelling headphones"
Query:   "headphones for blocking sound on flights"
```

### Use Cases

- AI knowledge assistants
    
- RAG retrieval systems
    
- Natural-language product discovery
    
- Documentation assistants
    
- Similar support-ticket retrieval
    

### Interview Guidance

Use this only when required. Ordinary search systems can often be designed with:

```text
keyword search + filters + ranking + autocomplete
```

---

# 6. General Architecture Pattern

In most systems, Elasticsearch is populated from the source-of-truth database asynchronously.

```text
                 Write Request
                      |
                      v
              Product Service
                      |
                      v
             Primary Database
              PostgreSQL/MySQL
                      |
                 Outbox / CDC
                      |
                      v
                    Kafka
                      |
                      v
                Indexer Service
                      |
                      v
                Elasticsearch
                      |
                      v
              Search Service
                      |
                      v
                    User
```

## Why Use an Event Pipeline?

A weak approach is:

```text
Write to DB
Then directly write to Elasticsearch
```

Failure case:

```text
Database update succeeds
Elasticsearch update fails
Search index becomes inconsistent
```

A stronger approach is:

```text
Database write
    -> reliable event through Outbox / CDC
    -> Kafka
    -> retryable index update
```

This provides a reliable synchronization path.

---

# 7. Example Use Case: Ecommerce Product Search

## Requirement

A user searches:

```text
"sony wireless headphones"
Price range: ₹5,000 – ₹25,000
```

The system should return relevant products matching both the query and filters.

---

## 7.1 Search Document Stored in Elasticsearch

A searchable product document may contain:

```json
{
  "productId": "P102",
  "name": "Sony WH-1000XM5 Wireless Headphones",
  "description": "Wireless noise cancelling over-ear headphones",
  "brand": "Sony",
  "category": "Headphones",
  "thumbnailUrl": "...",
  "displayPrice": 24990,
  "averageRating": 4.7,
  "reviewCount": 1842,
  "inStock": true,
  "searchPopularity": 91
}
```

### Why These Fields Are Stored

|Field|Purpose|
|---|---|
|`productId`|Reference to authoritative product record|
|`name`, `description`, `brand`|Text search|
|`category`|Filtering and facets|
|`displayPrice`|Price filtering and result display|
|`thumbnailUrl`|Render product card quickly|
|`averageRating`|Filtering, ranking, display|
|`inStock`|Approximate search visibility|
|`searchPopularity`|Optional ranking boost|

---

## 7.2 Search Request Flow

```text
User enters:
"sony wireless headphones"
price: ₹5,000 – ₹25,000

        |
        v

Search Service

        |
        v

Elasticsearch:
- match searchable text
- filter price range
- optionally filter stock
- rank matching products
- return selected product-card fields

        |
        v

Search Results Page
```

Result:

```json
[
  {
    "productId": "P102",
    "name": "Sony WH-1000XM5 Wireless Headphones",
    "displayPrice": 24990,
    "averageRating": 4.7,
    "thumbnailUrl": "..."
  },
  {
    "productId": "P232",
    "name": "Sony WH-CH720N Wireless Headphones",
    "displayPrice": 8990,
    "averageRating": 4.4,
    "thumbnailUrl": "..."
  }
]
```

---

## 7.3 Should Elasticsearch Return Full Product Cards or Only IDs?

Both designs are possible.

### Option A: Return Product Cards Directly from Elasticsearch

```text
Search Service -> Elasticsearch -> Product cards -> Frontend
```

Elasticsearch returns enough fields to render the result page:

```text
productId
name
thumbnail
displayPrice
rating
badge information
```

#### Advantages

- Low latency
    
- No extra product-database fetch per result
    
- Lower load on primary database
    
- Easy to render 20–50 search results
    
- Preserves ranking naturally
    

#### Limitation

Search fields can be briefly stale because the index is updated asynchronously.

---

### Option B: Return IDs, Then Fetch Product Data

```text
Search Service -> Elasticsearch -> Ranked product IDs
                               |
                               v
                       Product Service / Cache
                               |
                               v
                         Product details
```

#### Advantages

- Fresher displayed information
    
- Better when fields change rapidly
    
- Useful for personalized pricing or restricted data
    

#### Limitations

- Additional latency
    
- Higher read load
    
- More merging logic
    
- Must preserve Elasticsearch ranking order
    

> [!caution]  
> Do not fetch each product individually from the database. Fetch product details in one batch or through a cache. Otherwise, the design creates an N+1 query problem.

---

## 7.4 Recommended Hybrid Design

For most ecommerce systems:

|Operation|Source|Reason|
|---|---|---|
|Search result cards|Elasticsearch|Fast discovery and ranking|
|Search filters/facets|Elasticsearch|Efficient aggregation over matches|
|Product detail page|Product Service / Cache / DB|Fresher detailed information|
|Add to cart|Product/Cart service|Business rules apply|
|Checkout price|Pricing/Product service|Must be authoritative|
|Inventory reservation|Inventory service|Must prevent overselling|
|Payment|Payment service|Requires correctness|

### Example Flow

```text
Search Results Page:
User -> Search Service -> Elasticsearch -> Product cards

Product Click:
User -> Product Service -> Fresh product details

Checkout:
Checkout Service -> Pricing Service -> Final price validation
                 -> Inventory Service -> Stock reservation
                 -> Payment Service   -> Payment processing
```

---

## 7.5 Why Store Price in Elasticsearch?

The user wants:

```text
Find Sony wireless headphones priced between ₹5,000 and ₹25,000
```

If Elasticsearch does not contain price, the system would need to:

1. Search matching headphone IDs.
    
2. Fetch current price for many products.
    
3. Remove products outside the allowed range.
    
4. Fetch more candidates if too many were removed.
    
5. Recalculate pagination and facets externally.
    

This is inefficient.

Therefore, Elasticsearch generally stores a **searchable/display price** so it can filter results efficiently.

### Consistency Rule

```text
Search display price -> may come from Elasticsearch
Final payable price  -> must be validated by authoritative pricing service
```

---

# 8. Geolocation Features

Geolocation is valuable when search depends on both:

```text
What the user wants
+
Where the user is
```

Examples:

```text
Find biryani restaurants within 4 km.
Find Sony headphones available for pickup within 8 km.
Find hotels near a landmark.
Find houses visible in the current map viewport.
```

---

## 8.1 Radius-Based Search

### Requirement

```text
Find stores within 8 km selling Sony wireless headphones under ₹25,000.
```

### Indexed Store-Product Listing

```json
{
  "listingId": "L102",
  "productId": "P102",
  "name": "Sony WH-1000XM5 Wireless Headphones",
  "brand": "Sony",
  "price": 24990,
  "inStock": true,
  "storeId": "STORE_44",
  "storeName": "Electronics Hub",
  "storeLocation": {
    "lat": 30.3312,
    "lon": 78.0417
  },
  "pickupAvailable": true
}
```

### Query Logic

```text
Text match:
  "sony wireless headphones"

Filters:
  price between ₹5,000 and ₹25,000
  inStock = true
  pickupAvailable = true
  storeLocation within 8 km of user
```

### Result

```json
[
  {
    "productId": "P232",
    "name": "Sony WH-CH720N Wireless Headphones",
    "price": 8990,
    "storeName": "Audio World",
    "distanceKm": 1.7,
    "pickupAvailable": true
  },
  {
    "productId": "P102",
    "name": "Sony WH-1000XM5 Wireless Headphones",
    "price": 24990,
    "storeName": "Electronics Hub",
    "distanceKm": 4.2,
    "pickupAvailable": true
  }
]
```

### Final Reservation Flow

```text
Search:
Elasticsearch returns nearby pickup options.

Reservation:
Inventory Service verifies that the store still has stock.

Checkout:
Pricing and Payment services complete the transaction.
```

---

## 8.2 Distance Sorting and Distance Boosting

### Distance Sorting

Returns nearest entities first:

```text
1. Store A — 1.4 km
2. Store B — 3.9 km
3. Store C — 11.2 km
```

Useful for:

- Store finder
    
- Nearby hotels
    
- Local services
    
- Nearby pickup locations
    

### Distance Boosting

Distance should often influence ranking without fully controlling it.

For example, in restaurant search:

```text
Query: "biryani"
```

A restaurant 500 metres away that barely matches the query should not always rank above a famous biryani restaurant 1.5 km away.

A practical ranking strategy may be:

```text
ranking score =
    text relevance
  + proximity boost
  + rating boost
  + popularity boost
  + availability signal
```

---

## 8.3 Bounding-Box Search

### Requirement

A user pans or zooms a map and the application needs to show only visible entities.

```text
Show coffee shops inside the current visible map area.
```

The frontend provides the current rectangular map boundary, and Elasticsearch returns points inside that boundary.

### Use Cases

|System|Bounding-Box Usage|
|---|---|
|Airbnb-style application|Show visible properties|
|Real estate map|Show listings as map moves|
|Store finder|Show stores in viewed area|
|Restaurant map|Show nearby restaurants in viewport|
|Monitoring dashboard|Show tracked assets in a region|

---

## 8.4 Delivery Zones and Geographic Shapes

Sometimes serviceability is not a simple radius.

Example:

```text
A restaurant delivers to one neighbourhood,
but not to another equally nearby neighbourhood.
```

This can happen because of:

- Road layout
    
- Administrative boundaries
    
- Delivery restrictions
    
- Operational zones
    
- River crossings or restricted areas
    

A delivery zone can be stored as a polygon:

```json
{
  "restaurantId": "R201",
  "name": "Biryani Palace",
  "deliveryZone": {
    "type": "polygon",
    "coordinates": [
      [
        [78.030, 30.320],
        [78.060, 30.320],
        [78.060, 30.350],
        [78.030, 30.350],
        [78.030, 30.320]
      ]
    ]
  }
}
```

Then the system can ask:

```text
Which restaurant delivery zones contain the user's location?
```

### Use Cases

|System|Geographic Shape Usage|
|---|---|
|Food delivery|Delivery zones|
|Ride sharing|Surge zones or airport pickup regions|
|Ecommerce|Same-day delivery areas|
|Logistics|Warehouse coverage boundaries|
|Real estate|Neighbourhood boundaries|
|Government maps|District or municipal boundaries|

---

## 8.5 Geo Aggregations and Heatmaps

Elasticsearch can also aggregate events geographically.

### Questions It Can Answer

```text
Which neighbourhoods generate the most orders?
Where are ride requests concentrated?
Where are delivery delays most common?
Which region has the highest search activity?
```

### Use Cases

|System|Analytics|
|---|---|
|Food delivery|Demand heatmap|
|Ride sharing|Pickup-demand hotspots|
|Ecommerce|High-demand delivery regions|
|Logistics|Delays by geographic area|
|Monitoring|Errors grouped by region|

---

# 9. Detailed Example: Restaurant Search

## Requirement

User searches:

```text
"chicken biryani"
within delivery range
open now
rating >= 4
```

## Search Document

```json
{
  "restaurantId": "R201",
  "name": "Biryani Palace",
  "menuKeywords": ["chicken biryani", "hyderabadi biryani"],
  "cuisines": ["Biryani", "North Indian"],
  "rating": 4.4,
  "isOpen": true,
  "restaurantLocation": {
    "lat": 30.3301,
    "lon": 78.0445
  },
  "averageCost": 280
}
```

## Search Flow

```text
User searches "chicken biryani"
          |
          v
Search Service
          |
          v
Elasticsearch:
- match dish/menu text
- filter nearby restaurants
- filter rating >= 4
- filter openNow = true
- rank by relevance, proximity, rating and popularity
          |
          v
Restaurant Cards Shown to User
```

## What Elasticsearch Handles

|Concern|Can Elasticsearch Help?|
|---|---|
|Restaurant matches `biryani`|Yes|
|Restaurant is geographically nearby|Yes|
|Restaurant rating is above threshold|Yes|
|Approximate open status in discovery|Yes|
|Relevance plus proximity ranking|Yes|

## What Must Be Verified Elsewhere

|Concern|Authoritative Component|
|---|---|
|Restaurant is currently accepting orders|Restaurant/Order service|
|Exact delivery ETA|Logistics/ETA service|
|Rider availability|Dispatch service|
|Final delivery serviceability|Delivery service|
|Payment and order creation|Transactional services|

> [!important]  
> Elasticsearch helps users discover nearby options. It does not replace the services responsible for order commitment, dispatch, or payment.

---

# 10. Exception: Why Driver Dispatch Is Different

At first, driver dispatch appears similar to restaurant search:

```text
Find nearby available drivers.
```

Elasticsearch can technically store driver coordinates and search for nearby drivers. However, the core dispatch path has much stronger requirements than ordinary location-based discovery.

---

## 10.1 Discovery vs Allocation

### Discovery Query

```text
Find nearby restaurants matching "biryani".
```

The output is a list of possible options.

Nothing is reserved simply because the user sees the result.

### Allocation Query

```text
Find one nearby driver and assign that driver to this ride.
```

The output must immediately create a state transition:

```text
Driver D501:
AVAILABLE -> RESERVED_FOR_RIDE_982
```

Exactly one ride request must be able to reserve the driver.

---

## 10.2 Why Restaurants, Stores and Hotels Work Well

|Entity|Location Changes Frequently?|Search Result Immediately Consumes It?|Slight Staleness Tolerable?|
|---|--:|--:|--:|
|Restaurant|No|No|Usually yes|
|Store|No|No|Usually yes|
|Hotel property|No|No|Yes for discovery|
|Apartment listing|No|No|Usually yes|
|Delivery zone|No|No|Yes|
|Available driver|Yes|**Yes**|Much less tolerable|

### Restaurant Example

```text
User sees 20 nearby restaurants.
One becomes unavailable before order placement.
Order service rejects or hides that option.
Other results remain useful.
```

### Store Pickup Example

```text
User sees nearby stores selling headphones.
Inventory changes before reservation.
Inventory service verifies stock before confirming pickup.
```

### Hotel Example

```text
User browses nearby hotels.
Actual room availability is checked during booking.
```

In each case, Elasticsearch performs discovery, while the final reservation happens elsewhere.

---

## 10.3 Why Driver Assignment Is Harder

### A. Locations Change Continuously

```text
10:00:00 -> Driver is 500 metres away
10:00:05 -> Driver is 900 metres away
10:00:10 -> Driver takes another route
```

Restaurant and store coordinates are stable. Driver coordinates change frequently and become stale quickly.

---

### B. Availability Changes Immediately

Suppose two riders request rides at nearly the same time.

```text
Driver D501: AVAILABLE
```

Both may retrieve D501 as a nearby candidate:

```text
Ride A -> Driver D501 looks available
Ride B -> Driver D501 looks available
```

Only one request may successfully reserve the driver:

```text
Driver D501:
AVAILABLE -> RESERVED_FOR_RIDE_A
```

The other request must fail immediately and retry with a different driver.

This requires **atomic reservation**, not only search.

---

### C. Straight-Line Distance Is Not Enough

```text
Driver A: 800 metres away but across a congested route
Driver B: 1.2 km away but can arrive earlier
```

Driver assignment may depend on:

- Road travel time
    
- Traffic conditions
    
- Driver direction
    
- Vehicle category
    
- Availability
    
- Driver acceptance probability
    
- Zone policies
    
- Fairness and utilization constraints
    

Elasticsearch can find geographically nearby candidates, but it is not the complete dispatch optimizer or routing engine.

---

### D. Stale Results Break the Main Workflow

|Use Case|Consequence of Stale Result|
|---|---|
|Restaurant search|One displayed option is unavailable|
|Store pickup|Stock must be rechecked|
|Hotel search|Room availability must be refreshed|
|Driver assignment|Rider is matched to an unavailable or already assigned driver|

A stale discovery result is inconvenient.

A stale dispatch result directly disrupts the service’s core operation.

---

## 10.4 Possible Use of Elasticsearch in Ride Sharing

Elasticsearch can still be used for approximate nearby-candidate discovery:

```text
Elasticsearch:
  Return nearby candidate driver IDs

Dispatch Service:
  Read freshest driver state
  Compute ETA
  Atomically reserve one available driver
  Retry if candidate is no longer available
```

### Architecture

```text
Driver Location Updates
        |
        v
Real-Time Location / Availability Store
        |
        +----------------------+
        |                      |
        v                      v
Dispatch Service        Elasticsearch Snapshot
Authoritative State     Approximate Geo Search
        |                      |
        |<-- Candidate IDs ----|
        |
Atomic Driver Reservation
```

### Recommended Interview Position

> Elasticsearch may help produce approximate nearby driver candidates or support analytics, but it should not be the authoritative availability and assignment store. Real-time dispatch requires very fresh location state and atomic reservation of a moving resource.

---

## 10.5 Where Elasticsearch Is Still Useful in Ride Sharing

|Capability|Ride-Sharing Use Case|
|---|---|
|Geo aggregation|Demand heatmaps|
|Operational dashboards|Cancellation and latency monitoring|
|Zone lookup|Airport zones, operating regions, surge zones|
|Historical trip search|Investigate trips within a region|
|Log search|Diagnose dispatch failures|
|Analytics|Trips, pickups, failures by locality|
|Approximate tracking views|Visualize active vehicles for operators|

---

# 11. Consistency and Denormalization Trade-Offs

## 11.1 Eventual Consistency

Because Elasticsearch is commonly updated asynchronously, it may briefly contain stale information.

Example:

```text
Primary Pricing Service:
Sony Headphones = ₹22,999

Elasticsearch still shows:
Sony Headphones = ₹24,990
```

This is acceptable for discovery if the final transaction verifies the authoritative value.

### Rule

```text
Discovery can tolerate slight staleness.
Checkout, reservation and payment cannot.
```

---

## 11.2 Denormalization

Elasticsearch documents often duplicate fields from different database tables or services so search results can be returned quickly.

Instead of performing joins at query time:

```text
Product -> Brand -> Category -> Rating -> Store
```

store a search-oriented document:

```json
{
  "productId": "P102",
  "name": "Sony Wireless Headphones",
  "brandName": "Sony",
  "categoryName": "Electronics",
  "averageRating": 4.7,
  "displayPrice": 24990
}
```

### Trade-Off

|Benefit|Cost|
|---|---|
|Fast search reads|Duplicate data|
|Easy filtering and rendering|More complex update pipeline|
|Fast ranking and facets|Eventual consistency|
|Fewer joins and DB reads|Reindexing when structure changes|

---

# 12. Where Elasticsearch Fits in Common System Design Problems

|System Design Problem|Appropriate Elasticsearch Usage|
|---|---|
|Ecommerce platform|Product search, autocomplete, filters, facets, nearby pickup|
|Food delivery|Restaurant/dish search, geo filtering, delivery-zone discovery|
|Hotel booking|Hotel discovery by text, filters and location|
|Real estate app|Property search and map viewport queries|
|Job portal|Job/candidate search with filters|
|Video platform|Video title/tag/description search|
|Document system|Full-text and semantic document search|
|Customer support|Ticket/message retrieval|
|Logging platform|Core log search and operational analytics|
|AI assistant|Vector retrieval for RAG|
|Ride sharing|Geo analytics and approximate candidate discovery, not authoritative dispatch|

---

# 13. Where Elasticsearch Should Not Be the Primary Solution

|Requirement|Better Primary Tool or Service|
|---|---|
|Payments and balance correctness|Transactional relational database|
|Order state transitions|Transactional database / Order service|
|Inventory locking and reservation|Inventory service / transactional store|
|Final product price|Pricing/Product service|
|Session or cache storage|Redis|
|Rate limiting|Redis|
|Message delivery queue|Kafka / queue system|
|File or image storage|Object storage|
|Real-time exclusive driver assignment|Dispatch system with fresh state and atomic reservation|

---

# 14. Interview Decision Rule

Use Elasticsearch when the system needs:

```text
Full-text search
+ relevance ranking
+ structured filters
+ autocomplete
+ typo tolerance
+ facets and aggregations
+ searchable logs
+ nearby searchable entities
+ map-based discovery
+ semantic/vector retrieval
```

Then explicitly state its boundary:

```text
Primary database/services = authoritative business state
Elasticsearch              = denormalized search and analytics index
Kafka / CDC / Outbox       = synchronization mechanism
Critical actions           = verified by authoritative services
```

---

# 15. Interview-Ready Statements

## General Search Use Case

> I would keep transactional data in the primary database and maintain a denormalized Elasticsearch index for full-text search, filtering, ranking, autocomplete and facets. Changes would be propagated asynchronously through an event pipeline, so discovery may be eventually consistent while critical business actions are verified against authoritative services.

## Ecommerce Product Search

> I would index the product fields needed for search and result-card rendering, such as product ID, name, brand, thumbnail, display price and rating. The search page can be served directly from Elasticsearch for low latency. During product detail viewing and especially checkout, I would validate the current price and inventory through the product and inventory services.

## Restaurant Geo Search

> I would index restaurant menu keywords, rating, open-status indicator and location in Elasticsearch. The Search Service can then combine full-text queries such as “biryani” with distance filters, rating filters and proximity-aware ranking. Final serviceability, ETA and order acceptance remain responsibilities of authoritative delivery and restaurant services.

## Driver Dispatch Exception

> Elasticsearch is effective for location-aware discovery, where the system returns nearby searchable candidates. Driver dispatch is different because drivers move continuously and matching must immediately perform exclusive allocation. Elasticsearch may assist with approximate candidate retrieval or analytics, but authoritative driver state and atomic assignment should remain inside a real-time dispatch system.

---

# 16. Compact Revision Summary

|Concept|Key Point|
|---|---|
|Elasticsearch|Distributed search and analytics engine|
|Main strength|Fast search, filtering, ranking and aggregation over documents|
|Source of truth?|Usually no; it is a secondary index|
|Normal search uses ML?|No; usually inverted index + BM25|
|ML use cases|Semantic/vector search and optional reranking|
|Product result data|Often returned directly from Elasticsearch for speed|
|Final price/inventory|Must be validated through authoritative services|
|Autocomplete|Either entity matching or popular-query suggestions|
|Popularity ranking|Must be computed/stored by the application|
|Geo search|Nearby entities, zones, map viewport queries and heatmaps|
|Geo search sweet spot|Stable searchable entities such as restaurants, stores and hotels|
|Ride dispatch exception|Requires fresh moving-state tracking and atomic reservation|
|Synchronization|DB writes propagated using CDC / Outbox / Kafka|
|Main trade-off|Fast reads and discovery in exchange for duplication and eventual consistency|

> [!summary]  
> Elasticsearch is best viewed as a denormalized, distributed retrieval engine for search and analytics. It is excellent when users or operators need to find, rank, filter, autocomplete, geographically locate, or aggregate large collections of documents. It should support discovery and observability, while transactional correctness, reservations, payments, inventory and real-time exclusive allocation remain in authoritative systems.