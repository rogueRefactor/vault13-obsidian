## Definition

A **Bloom filter** is a probabilistic data structure used to test set membership:

```text
“Is x present in the set?”
```

It answers:

```text
No      → definitely not present
Maybe   → probably present
```

It is optimized for:

```text
fast lookup + low memory + acceptable false positives
```

---

## Core Properties

|Property|Meaning|
|---|---|
|False positive|Possible|
|False negative|Not possible|
|Stores actual values|No|
|Supports lookup|Yes|
|Supports insert|Yes|
|Supports delete|Not in standard Bloom filter|
|Lookup time|`O(k)`|
|Insert time|`O(k)`|
|Space|`O(m)` bits|

Where:

```text
m = bit array size
k = number of hash functions
n = inserted items
```

---

## Internal Structure

A Bloom filter has:

```text
1. Bit array of size m
2. k independent hash functions
```

Initial state:

```text
[0 0 0 0 0 0 0 0 0 0]
```

For an item `x`, hash functions produce positions:

```text
h1(x), h2(x), h3(x), ..., hk(x)
```

---

## Insert Operation

To insert `x`:

```text
for each hash hi:
    index = hi(x) % m
    bit[index] = 1
```

Example:

```text
x = "cat"
hashes = [2, 5, 8]
```

Bit array:

```text
[0 0 1 0 0 1 0 0 1 0]
```

---

## Lookup Operation

To check `x`:

```text
for each hash hi:
    index = hi(x) % m
    if bit[index] == 0:
        return "definitely not present"

return "maybe present"
```

Why?

```text
If any required bit is 0, x could not have been inserted.
If all required bits are 1, x may have been inserted.
```

---

## False Positives

False positives happen because different items can set overlapping bits.

Example:

```text
cat -> [2, 5, 8]
dog -> [1, 5, 7]
fox -> [2, 7, 8]
```

Now lookup for `"bat"`:

```text
bat -> [1, 2, 8]
```

All bits may already be `1`, even though `"bat"` was never inserted.

So result becomes:

```text
maybe present
```

---

## No False Negatives

If `x` was inserted, all its hash positions were set to `1`.

So lookup for `x` will always find all required bits as `1`.

Therefore:

```text
Inserted item can never return "definitely not present"
```

Unless the Bloom filter is corrupted, reset, or incorrectly shared.

---

## Deletion Problem

Standard Bloom filters cannot safely delete.

Reason:

```text
cat -> sets bit 5
dog -> also sets bit 5
```

If deleting `cat` clears bit `5`, `dog` may become unreachable.

This creates false negatives, which violates Bloom filter guarantees.

---

## Counting Bloom Filter

A **Counting Bloom Filter** replaces bits with counters.

Instead of:

```text
[0 1 1 0]
```

It stores:

```text
[0 2 1 0]
```

Insert:

```text
counter[index]++
```

Delete:

```text
counter[index]--
```

Lookup:

```text
all counters > 0 => maybe present
any counter == 0 => definitely not present
```

Tradeoff:

```text
supports deletion but uses more memory
```

---

## Formula: False Positive Probability

Approximate false positive probability:

```text
p = (1 - e^(-kn/m))^k
```

Where:

```text
p = false positive probability
m = number of bits
n = number of inserted items
k = number of hash functions
```

---

## Optimal Number of Hash Functions

For fixed `m` and `n`:

```text
k = (m / n) ln 2
```

Intuition:

```text
too few hashes  -> weak fingerprint
too many hashes -> fills array too fast
```

---

## Load Factor Intuition

As more items are inserted:

```text
more bits become 1
```

Eventually, the filter saturates:

```text
[1 1 1 1 1 1 1 1 1 1]
```

At that point every lookup returns:

```text
maybe present
```

So the Bloom filter becomes useless.

---

## Bloom Filter vs HashSet

|Feature|Bloom Filter|HashSet|
|---|---|---|
|Stores actual keys|No|Yes|
|Exact answer|No|Yes|
|False positives|Yes|No|
|False negatives|No|No|
|Memory usage|Very low|Higher|
|Can enumerate items|No|Yes|
|Can delete safely|No|Yes|
|Lookup|`O(k)`|Average `O(1)`|

Use Bloom filter when:

```text
memory matters more than exact membership
```

Use HashSet when:

```text
you need exact answers or actual stored values
```

---

## Common Use Cases

### Databases

Avoid unnecessary disk reads.

```text
Check Bloom filter before checking SSTable / disk segment.
```

If key is definitely absent:

```text
skip disk lookup
```

Used in LSM-tree based systems like Cassandra, HBase, RocksDB-style storage engines.

---

### Caches

Prevent cache penetration.

Example:

```text
request for invalid userId
```

Flow:

```text
Bloom filter says definitely absent
=> reject early
=> avoid DB hit
```

---

### Username Availability

Bloom filter can optimize checks.

```text
User enters username
        |
        v
Bloom filter
   |              |
definitely no     maybe yes
   |              |
available-ish     check DB
                  |
             final decision
```

Important:

```text
final account creation must still use DB unique constraint
```

Because Bloom filters cannot prove availability with 100% certainty.

---

### Distributed Systems

Used to reduce network calls.

Example:

```text
Node A asks Node B:
“Do you maybe have this key?”
```

If Bloom filter says no:

```text
skip network/data request
```

---

### Web Crawlers

Used to avoid revisiting URLs.

```text
URL seen before? maybe/no
```

False positives mean:

```text
some unseen URLs may be skipped
```

That may be acceptable depending on crawler design.

---

## System Design Pattern

Bloom filters are usually placed before expensive systems:

```text
Request
  |
  v
Bloom Filter
  |
  +-- definitely absent -> stop early
  |
  +-- maybe present -> check real source
                         |
                         v
                    Cache / DB / Disk / Network
```

Bloom filter is not the source of truth.

It is a cheap guardrail.

---

## Important Limitations

```text
1. Cannot return exact “present”
2. Can return false positives
3. Cannot store values
4. Cannot list inserted items
5. Cannot safely delete without modification
6. Must be sized correctly
7. Becomes useless when saturated
8. Needs rebuild/resizing strategy
```

---

## Practical Design Questions

Before using a Bloom filter, decide:

```text
n = expected number of items
p = acceptable false positive rate
m = required bit array size
k = number of hash functions
```

Approximate sizing:

```text
m = -(n ln p) / (ln 2)^2
k = (m / n) ln 2
```

Lower `p` means:

```text
more memory + more hash work
```

---

## Mental Model

A Bloom filter is:

```text
a compressed probabilistic fingerprint of a set
```

It is best at saying:

```text
“definitely not present”
```

It is not reliable for saying:

```text
“definitely present”
```