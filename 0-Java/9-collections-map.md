# Java Collections — Map

---

## What is a Map?

A `Map` stores **key-value pairs**. Given a key, it returns the associated value. Each key is unique — you cannot have two entries with the same key. Values can be duplicated.

```java
Map<String, Order> orders = new HashMap<>();
orders.put("ORD-001", order1);   // key = "ORD-001", value = order1
orders.get("ORD-001");           // → order1
orders.containsKey("ORD-001");   // → true
orders.size();                   // → 1
```

**Map does NOT extend `Collection`** — it is a completely separate hierarchy. You cannot pass a `Map` where a `Collection` is expected.

```
Map<K, V>
├── HashMap              O(1) average, no ordering, allows one null key
├── LinkedHashMap        O(1) average, insertion order preserved
├── TreeMap              O(log n), keys sorted
├── ConcurrentHashMap    thread-safe, high concurrency
└── Hashtable            legacy — never use (use ConcurrentHashMap instead)
```

---

## `equals()` and `hashCode()` — The Contract Behind Every Map and Set

Before understanding `HashMap` internals, you must understand this contract — `HashMap` is entirely built on it. Breaking it silently corrupts any `HashMap` or `HashSet` that uses your class as a key.

### The two rules

**Rule 1:** If `a.equals(b)` is `true`, then `a.hashCode()` must equal `b.hashCode()`

**Rule 2:** If `a.hashCode() != b.hashCode()`, then `a.equals(b)` must be `false`

The reverse is NOT required: two objects can have the same `hashCode()` without being equal (this is a **collision** — unavoidable, but should be rare).

### What breaks when you violate the contract

```java
// Order class with broken contract — equals overridden, hashCode NOT overridden:
public class OrderKey {
    private String id;

    public OrderKey(String id) { this.id = id; }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof OrderKey)) return false;
        return this.id.equals(((OrderKey) o).id); // content comparison
    }
    // hashCode NOT overridden → uses Object.hashCode() which is based on memory address
    // Two objects with same id will have DIFFERENT hashCodes
}

Map<OrderKey, String> map = new HashMap<>();
OrderKey k1 = new OrderKey("ORD-1");
map.put(k1, "first order");

OrderKey k2 = new OrderKey("ORD-1"); // logically equal to k1
map.get(k2);                         // returns null — key not found!

// Why: HashMap computed hashCode(k2) → different bucket than k1 was stored in
// It looked in the wrong bucket and found nothing
```

This is one of the most common silent bugs in Java. The map doesn't throw an error — it just never finds the key you're looking for.

### How to implement correctly

Always override **both** `equals()` and `hashCode()` together, using the same fields:

```java
public class OrderKey {
    private final String id;
    private final String region;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (!(o instanceof OrderKey)) return false;
        OrderKey other = (OrderKey) o;
        return Objects.equals(this.id, other.id)
            && Objects.equals(this.region, other.region);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, region); // SAME fields as equals()
    }
}
```

**Using Lombok:**
```java
@EqualsAndHashCode // generates both correctly from all fields
public class OrderKey {
    private final String id;
    private final String region;
}
```

**Using Java Records (Java 16+):**
```java
record OrderKey(String id, String region) {}
// Records auto-generate correct equals() and hashCode() from all components
```

### Golden rules

- Always override **both** or **neither** — never just one
- Use the **same fields** in both methods
- If a field used in `equals()` changes after the object is used as a Map key, the key becomes unfindable (the hashCode changes, it's now in the wrong bucket)
- **Prefer immutable key objects** — `String`, `Integer`, `Long`, `UUID`, records

---

## HashMap

### Stage 1 — The Basic Concept

`HashMap` stores key-value pairs with O(1) average get/put/remove. It achieves this through **hashing** — converting a key into a number that directly indicates where to store or find the value.

```
put("Alice", 95):
  1. hashCode("Alice") → some large number, e.g. 2018809911
  2. Map to bucket index: 2018809911 & (16-1) → index 7
  3. Store ("Alice", 95) in bucket 7

get("Alice"):
  1. hashCode("Alice") → 2018809911  (same hash, always)
  2. Map to bucket index → 7
  3. Find ("Alice", 95) in bucket 7  → return 95
```

The internal structure is an **array of buckets** — each bucket holds one or more key-value pairs:

```
HashMap (default capacity = 16 buckets):

index:  0    1    2    3    4    5    6    7    8  ...  15
       [ ]  [ ]  [ ]  [■]  [ ]  [ ]  [ ]  [■]  [■]  ...  [ ]
                      ↑              ↑    ↑
                   "Charlie"      "Alice" "Bob"
```

### Stage 2 — Collisions and Bucket Chaining

Two different keys can hash to the same bucket — this is a **collision**. HashMap handles this by storing multiple entries in the same bucket as a **linked list**.

```
bucket[4] has two entries (collision):
  ["Bob" → "bob@email.com"] → ["Dave" → "dave@email.com"] → null
```

To retrieve `"Bob"`:
1. Hash `"Bob"` → bucket 4
2. Walk the list: `"Bob".equals("Bob")` → found → return `"bob@email.com"`

To retrieve `"Dave"`:
1. Hash `"Dave"` → bucket 4
2. Walk the list: `"Bob".equals("Dave")` → no → `"Dave".equals("Dave")` → found

As long as bucket lists stay short (1-2 entries), this is still effectively O(1). Problems arise when many keys collide into the same bucket — the list grows and lookups degrade toward O(n). This is what the next two mechanisms prevent.

### Stage 3 — Load Factor and Rehashing

`HashMap` prevents long bucket chains by automatically **rehashing** when the map gets too full.

- **Load factor** — how full the array is allowed to get before rehashing. Default: **0.75** (75%)
- **Threshold** = capacity × load factor. When `size` exceeds this, rehash is triggered

```
Default initial state:
  capacity = 16
  load factor = 0.75
  threshold = 16 × 0.75 = 12

When 13th entry is added:
  → New array created with capacity = 32
  → All existing entries rehashed and placed into new array
  → New threshold = 32 × 0.75 = 24
```

Rehashing is O(n) — it must move every existing entry. But it happens infrequently (map doubles each time), so the **amortized** cost of `put()` stays O(1).

**Avoid unnecessary rehashing by pre-sizing:**
```java
// If you know you'll store ~1000 entries:
// capacity needed = expectedSize / loadFactor = 1000 / 0.75 ≈ 1334 → round up to next power of 2 = 2048
Map<String, Order> orders = new HashMap<>(2048);

// Or simpler — just provide extra headroom:
Map<String, Order> orders = new HashMap<>(expectedSize * 2);
```

### Stage 4 — Java 8 Treeification

Even with rehashing, a poor hash function or deliberate hash-flooding attack can produce very long bucket lists. Java 8 added a safety mechanism:

- When a single bucket's linked list reaches **8 entries** → converts to a **red-black tree**
- Tree lookup is O(log n) instead of O(n) — caps worst-case behavior
- When the tree shrinks to **6 entries** → converts back to a linked list

```
Before treeification (bucket list length = 8):
  [A] → [B] → [C] → [D] → [E] → [F] → [G] → [H]
  Worst case: O(8) = O(n) linear scan

After treeification (red-black tree):
         [D]
        /   \
      [B]   [F]
     / \   / \
   [A] [C][E] [G]
                \
                [H]
  Worst case: O(log 8) = O(3) — dramatically better
```

### Big-O Summary

| Operation | Average | Worst case (post Java 8) |
|---|---|---|
| `get(key)` | **O(1)** | O(log n) — tree bucket |
| `put(key, value)` | **O(1) amortized** | O(log n) — tree bucket |
| `remove(key)` | **O(1)** | O(log n) — tree bucket |
| `containsKey(key)` | **O(1)** | O(log n) — tree bucket |
| `containsValue(value)` | **O(n)** | O(n) — must scan all buckets |
| `size()` | **O(1)** | O(1) — stored as field |

### Key behaviors

- Allows **one `null` key** (hashed to bucket 0)
- Allows **multiple `null` values**
- **Not thread-safe** — concurrent puts can corrupt internal state
- **No ordering** — iteration order is unpredictable and can change on rehash

---

## LinkedHashMap

`LinkedHashMap` extends `HashMap` — all the HashMap internals (buckets, hashing, load factor, treeification) are still present. On top of that, it maintains a **doubly-linked list** running through all entries.

```
HashMap buckets (for O(1) access):
  bucket[3] → ("Charlie", ...)
  bucket[7] → ("Alice", ...)
  bucket[8] → ("Bob", ...)

Linked list (for ordered iteration):
  [head] → ("Alice", 95) → ("Charlie", 80) → ("Bob", 72) → [tail]
             inserted 1st      inserted 2nd       inserted 3rd
```

### Insertion order (default)

```java
Map<String, Integer> scores = new LinkedHashMap<>();
scores.put("Charlie", 80);
scores.put("Alice", 95);
scores.put("Bob", 72);

scores.forEach((k, v) -> System.out.println(k + ": " + v));
// Charlie: 80
// Alice: 95
// Bob: 72   ← always in insertion order
```

### Access order — LRU Cache pattern

`LinkedHashMap` supports an **access-order** mode where the linked list is maintained by last-access time — the most recently accessed entry moves to the tail, making the head the least recently used.

```java
// accessOrder = true → the linked list tracks access order, not insertion order
Map<String, Order> lruCache = new LinkedHashMap<>(16, 0.75f, true) {
    private static final int MAX_SIZE = 100;

    @Override
    protected boolean removeEldestEntry(Map.Entry<String, Order> eldest) {
        return size() > MAX_SIZE; // evict least-recently-used when over capacity
    }
};

lruCache.put("ORD-1", order1);
lruCache.put("ORD-2", order2);
lruCache.get("ORD-1"); // ORD-1 accessed → moves to tail (most recently used)
// ORD-2 is now head (least recently used) — will be evicted first if cache fills up
```

**When to use:**
- When you need `HashMap` performance but predictable iteration order
- Simple single-threaded LRU cache
- Ordered configuration maps where order matters

---

## TreeMap

### Internal Structure

`TreeMap` is backed by a **red-black tree** — a self-balancing binary search tree. Every `put()` and `remove()` rebalances the tree to maintain O(log n) height.

Keys are always kept in **sorted order** — either by natural ordering (`Comparable`) or a provided `Comparator`. `null` keys are not allowed (you can't compare `null`).

### Big-O

| Operation | Time | Reason |
|---|---|---|
| `get(key)` | **O(log n)** | Binary search down the tree |
| `put(key, value)` | **O(log n)** | Tree traversal + possible rebalance |
| `remove(key)` | **O(log n)** | Tree traversal + possible rebalance |
| `firstKey()` / `lastKey()` | **O(log n)** | Leftmost / rightmost node |
| `floorKey(k)` / `ceilingKey(k)` | **O(log n)** | Binary search |
| `subMap(from, to)` | **O(log n)** + iteration | Tree navigation |

### Range queries — where TreeMap shines

```java
TreeMap<LocalDate, List<Order>> ordersByDate = new TreeMap<>();
// ... populate with orders ...

// All orders in a date range:
LocalDate from = LocalDate.of(2025, 1, 1);
LocalDate to   = LocalDate.of(2025, 3, 31);
SortedMap<LocalDate, List<Order>> q1Orders = ordersByDate.subMap(from, true, to, true);

// Nearest date queries:
ordersByDate.floorKey(someDate);    // latest date that is ≤ someDate
ordersByDate.ceilingKey(someDate);  // earliest date that is ≥ someDate

// First and last:
ordersByDate.firstKey(); // earliest date
ordersByDate.lastKey();  // latest date
```

**When to use:**
- Keys must be iterated in sorted order
- Range queries: "give me all entries with keys between X and Y"
- Nearest-neighbor lookups: `floor`, `ceiling`, `higher`, `lower`
- When consistent O(log n) is preferred over O(1) average with O(n) worst case

---

## Thread Safety

### Why HashMap is not thread-safe

Two threads calling `put()` simultaneously can corrupt the HashMap:
- Both threads can trigger rehashing at the same time → array corruption
- In Java 7: concurrent rehashing could create a circular linked list in a bucket → infinite loop on `get()`
- In Java 8+: concurrent puts can cause lost updates or corrupt tree structure

**Never share a plain `HashMap` between threads without synchronization.**

### Option 1 — `Collections.synchronizedMap()`

```java
Map<String, Order> map = Collections.synchronizedMap(new HashMap<>());
```

- Wraps every single method with `synchronized(mutex)` — one global lock
- Only one thread can do anything at a time — no concurrency at all
- Iteration is **not thread-safe** even with this wrapper — you must manually synchronize the loop:

```java
synchronized (map) {
    for (Map.Entry<String, Order> entry : map.entrySet()) {
        // safe — you hold the lock
    }
}
```

Use when: low concurrency, simple synchronization is enough.

### Option 2 — `ConcurrentHashMap` (preferred for concurrent use)

```java
Map<String, Order> map = new ConcurrentHashMap<>();
```

#### Java 7 internals — segment locking

The map is divided into **16 segments**, each with its own lock. Writers lock only their segment — up to 16 threads can write simultaneously without blocking each other.

#### Java 8+ internals — CAS and per-bucket locking

Much more granular than segments:

- **Reads** — always lock-free; the internal array is `volatile`, so reads see the latest state without any lock
- **Writes to an empty bucket** — use **CAS (Compare-And-Swap)**, an atomic CPU instruction — no lock needed
- **Writes to a non-empty bucket** — `synchronized` on just the head node of that bucket — only blocks other writers to the same bucket
- **Atomic operations** (`computeIfAbsent`, `merge`, `compute`) — guaranteed to execute atomically

```
Two threads writing simultaneously:
  Thread A puts ("Alice", 95) → hashes to bucket 3 (empty) → CAS → done, no lock
  Thread B puts ("Bob", 72)   → hashes to bucket 7 (empty) → CAS → done, no lock
  No blocking between A and B — different buckets
```

#### Key differences from HashMap

- `null` keys and `null` values are **not allowed** — null cannot be used as a sentinel for "not found" in concurrent code
- `size()` returns an **approximate** count under concurrent modification
- Iteration is **weakly consistent** — reflects state at some point during iteration, may or may not show concurrent updates

#### Atomic operations — use these instead of check-then-act

```java
ConcurrentHashMap<String, Order> cache = new ConcurrentHashMap<>();

// WRONG — not atomic, race condition between containsKey() and put():
if (!cache.containsKey(orderId)) {
    cache.put(orderId, loadOrder(orderId));
}

// CORRECT — computeIfAbsent is fully atomic:
Order order = cache.computeIfAbsent(orderId, id -> orderRepository.findById(id).orElseThrow());

// Atomic counter increment:
ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
counts.merge("ACTIVE", 1, Integer::sum);   // adds 1 if absent, or sums if present

// Atomic conditional update:
counts.compute("ACTIVE", (key, val) -> val == null ? 1 : val + 1); // same as merge above

// Only replace if the current value matches what you expect:
cache.replace(orderId, expectedOldOrder, newOrder); // atomic compare-and-replace
```

### Option 3 — `CopyOnWriteArrayList` (for Lists in concurrent scenarios)

```java
List<EventListener> listeners = new CopyOnWriteArrayList<>();
```

- Every write creates a **brand new copy** of the underlying array
- Reads never block — they always read from the current snapshot (the reference they captured)
- Write cost: O(n) — full array copy
- Ideal for: event listener lists, configuration lists — read many times, written rarely

```java
// Common Spring pattern — event listener registry:
@Service
public class EventBus {
    private final List<OrderEventListener> listeners = new CopyOnWriteArrayList<>();

    public void register(OrderEventListener listener) {
        listeners.add(listener); // O(n) copy — rare operation, acceptable
    }

    public void publish(OrderEvent event) {
        for (OrderEventListener l : listeners) { // O(1) read — no lock, no CME possible
            l.onEvent(event);
        }
    }
}
```

### Thread-safe collection decision guide

| Scenario | Use |
|---|---|
| Single-threaded | `HashMap`, `ArrayList` |
| Concurrent reads + occasional writes, simple | `Collections.synchronizedMap()` |
| High concurrency reads + writes | `ConcurrentHashMap` |
| Read-heavy list, rare writes | `CopyOnWriteArrayList` |
| Sorted concurrent map | `ConcurrentSkipListMap` |

---

## Common Map Operations

```java
Map<String, Integer> map = new HashMap<>();

// Basic operations:
map.put("a", 1);
map.get("a");                           // 1
map.getOrDefault("missing", 0);         // 0 — safe alternative to get() + null check
map.containsKey("a");                   // true
map.containsValue(1);                   // true (O(n))
map.remove("a");
map.size();

// Conditional put operations:
map.putIfAbsent("b", 2);                // only puts if key not already present
map.computeIfAbsent("c", k -> k.length()); // compute value only if key absent
map.computeIfPresent("b", (k, v) -> v * 2); // update only if key present

// Merging values:
map.merge("count", 1, Integer::sum);    // put 1 if absent, else sum with existing

// Iterating entries:
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}
map.forEach((k, v) -> System.out.println(k + " = " + v)); // Java 8+

// Keys and values:
Set<String> keys = map.keySet();
Collection<Integer> values = map.values();
```

---

## Common Pitfalls

### Using mutable objects as keys

```java
List<String> key = new ArrayList<>(List.of("a", "b"));
Map<List<String>, String> map = new HashMap<>();
map.put(key, "value");

key.add("c");           // mutates key after insertion — hashCode changes
map.get(key);           // null — map looks in the wrong bucket now
```

Use immutable key objects — `String`, `Integer`, `Long`, `UUID`, records, or any class with all-final fields and correct `equals()`/`hashCode()`.

### Auto-boxing overhead and null traps

```java
Map<String, Integer> counts = new HashMap<>();
int count = counts.get("missing"); // NullPointerException — unboxing null to int
int safe  = counts.getOrDefault("missing", 0); // correct

// Also: containsKey then get — two lookups:
if (map.containsKey(key)) {
    process(map.get(key)); // two hash lookups
}
// Better — one lookup:
Integer value = map.get(key);
if (value != null) {
    process(value);
}
```

### HashMap used in concurrent code

```java
// This looks safe but is not — HashMap is not thread-safe:
@Service
public class OrderCache {
    private final Map<String, Order> cache = new HashMap<>(); // NOT safe for concurrent access

    public Order get(String id) { return cache.get(id); }
    public void put(String id, Order o) { cache.put(id, o); } // concurrent puts corrupt state
}

// Fix:
private final Map<String, Order> cache = new ConcurrentHashMap<>();
```

---

## Choosing the Right Map — Decision Guide

```
Need a Map?
├── Default → HashMap
├── Need insertion order preserved → LinkedHashMap
├── Need sorted keys or range queries → TreeMap
├── Multi-threaded access → ConcurrentHashMap
├── Simple LRU cache (single thread) → LinkedHashMap with accessOrder=true
├── Sorted concurrent map → ConcurrentSkipListMap
└── Never use Hashtable — it's legacy; use ConcurrentHashMap instead
```

---

## Spring Boot Context

```java
// HashMap for strategy pattern — dispatch by type:
@Service
public class OrderProcessor {
    private final Map<String, OrderHandler> handlers = new HashMap<>();

    public OrderProcessor(List<OrderHandler> handlerList) {
        handlerList.forEach(h -> handlers.put(h.getType(), h));
    }

    public void process(Order order) {
        handlers.getOrDefault(order.getType(), defaultHandler).handle(order);
    }
}

// ConcurrentHashMap for in-memory cache in a singleton bean:
@Service
public class ExchangeRateService {
    private final Map<String, BigDecimal> rateCache = new ConcurrentHashMap<>();

    public BigDecimal getRate(String currency) {
        return rateCache.computeIfAbsent(currency, this::fetchFromApi);
    }

    @Scheduled(fixedRate = 60_000)
    public void evictCache() {
        rateCache.clear(); // ConcurrentHashMap.clear() is thread-safe
    }
}

// LinkedHashMap for ordered configuration:
@Bean
public Map<String, SecurityFilter> securityFilters() {
    Map<String, SecurityFilter> filters = new LinkedHashMap<>(); // order matters for filter chain
    filters.put("jwt", new JwtFilter());
    filters.put("rateLimit", new RateLimitFilter());
    filters.put("audit", new AuditFilter());
    return filters;
}

// TreeMap for sorted reporting:
public Map<LocalDate, Long> getOrderCountByDate(List<Order> orders) {
    return orders.stream().collect(
        Collectors.groupingBy(
            Order::getOrderDate,
            TreeMap::new,       // use TreeMap as the map supplier — keys sorted by date
            Collectors.counting()
        )
    );
}

// JPA @ElementCollection with Map:
@Entity
public class Product {
    @ElementCollection
    @MapKeyColumn(name = "attribute_name")
    @Column(name = "attribute_value")
    private Map<String, String> attributes = new HashMap<>();
}
```
