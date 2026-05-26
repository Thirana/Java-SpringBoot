# Java Collections — List, Set, Queue

---

## What is the Java Collections Framework?

The Java Collections Framework is a set of built in data structures and algorithms that Java provides to storing, managing, and manipulating groups of objects.. Instead of building your own list, set, or queue from scratch, you just pick the right one from the framework and use it.

It covers three concerns:

- **What shape is the data?** — a sequence you can index into, a set with no duplicates, a key-value store, a queue you process in order
- **How fast are the operations?** — each implementation makes specific performance guarantees (O(1) lookup, O(log n) insert, etc.)
- **How do you work with the data?** — a common API across all types: `add()`, `remove()`, `contains()`, iteration, sorting

Every major data structure you'll need in day-to-day Java — `ArrayList`, `HashMap`, `HashSet`, `LinkedList`, `PriorityQueue` — is part of this framework. Understanding it means you can always pick the right tool for the job rather than defaulting to `ArrayList` for everything.

---

## What is a Collection and Why Does It Exist?

Before the Collections framework, Java had arrays. Arrays have hard limitations:

- **Fixed size** — you declare `String[10]` and you're stuck with exactly 10 slots
- **No built-in operations** — no add, remove, search, sort — you write everything manually
- **No type safety before generics** — everything was `Object[]`, requiring casts everywhere

The Collections framework solves all of this — resizable, type-safe, with rich built-in APIs for every common data structure need.

---

## The Hierarchy

```
Iterable<E>
└── Collection<E>
    ├── List<E>              ordered, allows duplicates, index-based access
    │   ├── ArrayList
    │   ├── LinkedList
    │   └── Vector           (legacy — do not use)
    │
    ├── Set<E>               no duplicates
    │   ├── HashSet
    │   ├── LinkedHashSet
    │   └── TreeSet
    │
    └── Queue<E>             designed for holding elements prior to processing
        └── Deque<E>         double-ended queue — add/remove from both ends
            ├── ArrayDeque
            └── LinkedList

Map<K, V>                    key-value pairs — NOT part of Collection hierarchy
```

> `Map` does **not** extend `Collection`. It is a completely separate hierarchy. You cannot pass a `Map` where a `Collection` is expected.

---

## List

### What is a List?

A `List` is an **ordered sequence** that allows duplicate elements and provides index-based access. "Ordered" means the sequence is preserved — if you add `"A"`, `"B"`, `"C"` in that order, iterating always gives you `"A"`, `"B"`, `"C"`.

Key characteristics:

- Maintains insertion order
- Allows duplicate elements
- Elements accessible by index: `list.get(0)`, `list.get(1)`, etc.
- Two implementations matter in practice: `ArrayList` and `LinkedList`

---

### ArrayList

#### Internal Structure

`ArrayList` is backed by a plain Java array (`Object[]`).

```
ArrayList internal state:
  elementData = [ "Alice", "Bob", "Charlie", null, null, null ]
                  index 0    1       2         3     4     5
  size = 3
  (capacity = 6, but only 3 slots used)
```

When the array fills up:

1. A new array is created with **1.5× the current capacity**
2. All existing elements are copied into the new array
3. The old array is discarded

```
Before (capacity = 4, full):
  [ "A", "B", "C", "D" ]  ← size = 4, no room

add("E") triggers resize:
  new array capacity = 4 × 1.5 = 6
  [ "A", "B", "C", "D", "E", null ]  ← copied + new element added
```

This resize is O(n) — but it happens infrequently. Between resizes, `add()` is just placing an element and incrementing a counter — O(1). The **amortized** cost of `add()` is O(1).

#### Big-O

| Operation             | Time               | Reason                                    |
| --------------------- | ------------------ | ----------------------------------------- |
| `get(index)`          | **O(1)**           | Direct array index lookup                 |
| `add(element)`        | **O(1) amortized** | Append to end; occasional O(n) resize     |
| `add(index, element)` | **O(n)**           | Must shift all elements after index right |
| `remove(index)`       | **O(n)**           | Must shift all elements after index left  |
| `remove(Object)`      | **O(n)**           | Linear scan to find it + shift            |
| `contains(element)`   | **O(n)**           | Linear scan                               |
| `size()`              | **O(1)**           | Stored as a field                         |

#### Pre-sizing to avoid resizing

```java
// If you know you'll add ~1000 elements, pre-allocate:
List<Order> orders = new ArrayList<>(1000);
// No resize needed — saves repeated array copies
```

#### When to use ArrayList

- Default choice for `List` in nearly all situations
- Fast random access by index (`get(i)`)
- Most operations are reads or add-to-end
- Iteration speed is fast — elements sit contiguously in memory, which is cache-friendly

#### When NOT to use ArrayList

- Extremely frequent insertions/deletions at the beginning or middle of a large list (every `add(0, x)` shifts everything — use a `Deque` instead if you need that pattern)

---

### LinkedList

#### Internal Structure

`LinkedList` is a **doubly linked list** — each element is wrapped in a `Node` object:

```java
private static class Node<E> {
    E item;
    Node<E> next;
    Node<E> prev;
}
```

```
null ← [prev | "Alice" | next] ↔ [prev | "Bob" | next] ↔ [prev | "Charlie" | next] → null
         head                                                    tail
```

There is no array — nodes are scattered across the heap, connected by references.

#### Big-O

| Operation             | Time     | Reason                                         |
| --------------------- | -------- | ---------------------------------------------- |
| `get(index)`          | **O(n)** | Must traverse from head or tail to reach index |
| `add(element)`        | **O(1)** | Append to tail — just update tail's `next`     |
| `addFirst(element)`   | **O(1)** | Update head reference                          |
| `addLast(element)`    | **O(1)** | Update tail reference                          |
| `add(index, element)` | **O(n)** | Traverse to index + O(1) pointer update        |
| `remove(index)`       | **O(n)** | Traverse to index + O(1) pointer update        |
| `removeFirst()`       | **O(1)** | Update head reference                          |
| `removeLast()`        | **O(1)** | Update tail reference                          |
| `contains(element)`   | **O(n)** | Linear traversal                               |

#### The honest performance reality

LinkedList theory says O(1) insert/delete anywhere (once you have the node). The reality:

- Getting to that position is still O(n) traversal
- Each `Node` object has overhead: object header + `prev` reference + `next` reference
- Nodes are scattered in heap memory — poor CPU cache locality

`ArrayList`, despite its O(n) shift on middle insertions, is **often faster than `LinkedList` in practice** for most real workloads because elements sit contiguously in memory and the CPU prefetcher can load many elements at once.

> **Rule of thumb: default to `ArrayList`. Only reach for `LinkedList` if you specifically need efficient `addFirst()`/`removeFirst()` — and even then, `ArrayDeque` is faster.**

---

## Set

### What is a Set?

A `Set` is a collection that **contains no duplicate elements**. "Duplicate" is determined by `equals()` — when you try to add an element, the Set checks: does an element already exist where `existing.equals(newElement)` is true? If yes, the add is ignored.

This means **your objects must have correct `equals()` (and `hashCode()`) implementations** for Set to work correctly. A `Set<Order>` where `Order` doesn't override `equals()` will happily store "duplicates" — because without an override, `equals()` falls back to reference equality (`==`), meaning two different `Order` objects with the same data are considered different.

---

### HashSet

#### Internal Structure

`HashSet<E>` is backed entirely by a `HashMap<E, Object>`. Each element you add is stored as a **key** in that HashMap, with a shared dummy `PRESENT` constant as the value.

```java
// Simplified view of HashSet internals:
private transient HashMap<E, Object> map;
private static final Object PRESENT = new Object();

public boolean add(E e) {
    return map.put(e, PRESENT) == null;
}
public boolean contains(Object o) {
    return map.containsKey(o);
}
```

All the HashSet behavior is just HashMap key behavior. This means:

- No ordering — iteration order is unpredictable
- O(1) average operations — powered by hashing
- Entirely depends on correct `hashCode()` and `equals()` implementations

#### Big-O

| Operation           | Time         |
| ------------------- | ------------ |
| `add(element)`      | O(1) average |
| `contains(element)` | O(1) average |
| `remove(element)`   | O(1) average |

#### When to use

- Fast membership checks: "have I processed this order ID before?"
- Deduplication: remove duplicates from a collection
- When ordering doesn't matter

```java
// Deduplication example:
List<String> withDuplicates = List.of("a", "b", "a", "c", "b");
Set<String> unique = new HashSet<>(withDuplicates); // {"a", "b", "c"}

// Fast membership check:
Set<String> processedIds = new HashSet<>();
for (Order order : orders) {
    if (!processedIds.add(order.getId())) {
        // add() returns false if element already existed
        log.warn("Duplicate order: {}", order.getId());
    }
}
```

---

### LinkedHashSet

- Extends `HashSet` — all the same internal HashMap backing and O(1) performance
- Additionally maintains a **doubly-linked list** through all entries in insertion order
- Iteration always produces elements in the order they were added

```java
Set<String> set = new LinkedHashSet<>();
set.add("banana");
set.add("apple");
set.add("cherry");

set.forEach(System.out::println); // banana, apple, cherry — insertion order preserved
```

**When to use:** Same as `HashSet`, but when you need consistent, predictable iteration order.

---

### TreeSet

#### Internal Structure

`TreeSet<E>` is backed by a `TreeMap<E, Object>` — a red-black tree (a self-balancing binary search tree). Elements are kept in **sorted order** at all times.

Sorting uses either:

- **Natural ordering** — elements implement `Comparable<E>` (e.g. `String`, `Integer`, `LocalDate`)
- **Custom Comparator** — provided at construction time

`null` is **not allowed** — you can't compare `null` to determine its sorted position.

#### Big-O

| Operation                       | Time         | Reason                          |
| ------------------------------- | ------------ | ------------------------------- |
| `add(element)`                  | **O(log n)** | Tree traversal to find position |
| `contains(element)`             | **O(log n)** | Tree traversal                  |
| `remove(element)`               | **O(log n)** | Tree traversal + rebalance      |
| `first()` / `last()`            | **O(log n)** | Leftmost / rightmost node       |
| `headSet(to)` / `tailSet(from)` | **O(log n)** | Tree lookup for boundary        |

#### Range queries — where TreeSet shines

```java
TreeSet<Integer> scores = new TreeSet<>(Set.of(10, 30, 50, 70, 90));

scores.first();                    // 10 — smallest
scores.last();                     // 90 — largest
scores.floor(45);                  // 30 — largest element ≤ 45
scores.ceiling(45);                // 50 — smallest element ≥ 45
scores.headSet(50);                // [10, 30] — elements strictly < 50
scores.tailSet(50);                // [50, 70, 90] — elements ≥ 50
scores.subSet(30, 70);             // [30, 50] — elements from 30 (inclusive) to 70 (exclusive)
```

```java
// Custom ordering example — orders sorted by amount:
TreeSet<Order> byAmount = new TreeSet<>(Comparator.comparingDouble(Order::getAmount));
```

**When to use:**

- Elements must stay sorted at all times
- You need range queries (all elements between X and Y)
- You need nearest-neighbor lookups (`floor`, `ceiling`)

---

## Queue and Deque

### What is a Queue?

A `Queue` is a collection designed for **FIFO (First In, First Out)** processing. Elements are added at the tail and removed from the head. First element added is the first element processed.

```
tail → [ C ][ B ][ A ] → head
         add           poll/peek
```

### What is a Deque?

A `Deque` (Double-Ended Queue) supports adding and removing from **both ends**. It can be used as:

- A **Queue** (FIFO): add to tail, remove from head
- A **Stack** (LIFO): add to head, remove from head

### Queue API — prefer these over the throwing versions

| Method      | On empty collection | Use for                          |
| ----------- | ------------------- | -------------------------------- |
| `offer(e)`  | returns `false`     | Adding to tail                   |
| `poll()`    | returns `null`      | Removing from head               |
| `peek()`    | returns `null`      | Looking at head without removing |
| `add(e)`    | throws exception    | Avoid — use `offer()`            |
| `remove()`  | throws exception    | Avoid — use `poll()`             |
| `element()` | throws exception    | Avoid — use `peek()`             |

---

### ArrayDeque

#### Internal Structure

`ArrayDeque` is backed by a **resizable circular array**. Head and tail are tracked as indices into this array, wrapping around when they reach the end.

```
internal array (capacity = 8):
index:  0    1    2    3    4    5    6    7
       [ ]  [C]  [B]  [A]  [ ]  [ ]  [ ]  [ ]
             ↑              ↑
            head           tail
```

When the array fills, it doubles in capacity and copies elements — same amortized O(1) as `ArrayList`.

#### Big-O

| Operation                       | Time           |
| ------------------------------- | -------------- |
| `offerFirst()` / `addFirst()`   | O(1) amortized |
| `offerLast()` / `addLast()`     | O(1) amortized |
| `pollFirst()` / `removeFirst()` | O(1)           |
| `pollLast()` / `removeLast()`   | O(1)           |
| `peekFirst()` / `peekLast()`    | O(1)           |
| `contains(element)`             | O(n)           |

#### Why prefer ArrayDeque over alternatives

**Over `LinkedList` as a queue/stack:**

- No per-node object allocation — better memory efficiency
- Contiguous memory — better CPU cache performance
- Benchmarks consistently show `ArrayDeque` is faster

**Over `Stack` class:**

- `Stack` extends `Vector` which is fully synchronized — unnecessary overhead for single-threaded use
- `ArrayDeque` has the same Stack semantics without the lock

```java
// As a stack (LIFO):
Deque<String> stack = new ArrayDeque<>();
stack.push("first");    // addFirst()
stack.push("second");   // addFirst()
stack.pop();            // removeFirst() → "second"
stack.peek();           // peekFirst()  → "first"

// As a queue (FIFO):
Queue<String> queue = new ArrayDeque<>();
queue.offer("first");   // addLast()
queue.offer("second");  // addLast()
queue.poll();           // removeFirst() → "first"
queue.peek();           // peekFirst()   → "second"
```

**When to use:** Any time you need a stack or queue — this is your default choice.

---

### PriorityQueue

#### Internal Structure

`PriorityQueue` is backed by a **binary min-heap** — a complete binary tree stored as an array where every parent node is smaller than its children. The root is always the minimum element.

```
Heap structure (conceptual tree):        Internal array representation:
           1                             index:  0   1   2   3   4   5   6
         /   \                                  [1] [3] [2] [7] [4] [5] [6]
        3     2
       / \   / \
      7   4 5   6
```

This guarantees `peek()` is O(1) — the minimum is always at index 0. Inserting or removing maintains the heap property by "bubbling" elements up or down.

#### Big-O

| Operation     | Time         | Reason                                              |
| ------------- | ------------ | --------------------------------------------------- |
| `offer(e)`    | **O(log n)** | Insert at end, bubble up to restore heap property   |
| `poll()`      | **O(log n)** | Remove root, move last element to root, bubble down |
| `peek()`      | **O(1)**     | Root element — always index 0                       |
| `contains(e)` | **O(n)**     | No structure for arbitrary search                   |

#### Important: PriorityQueue does NOT sort everything

`PriorityQueue` only **guarantees the head (minimum) element**. The rest of the internal array is not fully sorted — it only satisfies the heap property (parent ≤ children).

```java
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(5);
pq.offer(1);
pq.offer(3);
pq.offer(2);
pq.offer(4);

// poll() always returns the minimum:
pq.poll(); // 1
pq.poll(); // 2
pq.poll(); // 3
pq.poll(); // 4
pq.poll(); // 5
```

```java
// Max-heap — largest element first:
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Comparator.reverseOrder());

// Custom priority — process cheapest orders first:
PriorityQueue<Order> byAmount = new PriorityQueue<>(
    Comparator.comparingDouble(Order::getAmount)
);
byAmount.offer(orderFor300);
byAmount.offer(orderFor50);
byAmount.offer(orderFor150);
byAmount.poll(); // returns orderFor50 — cheapest first
```

**When to use:**

- Task scheduling — always process the highest-priority task next
- Finding top-N elements from a large stream without sorting everything
- Graph algorithms (Dijkstra's shortest path)

---

## Sorting Collections

### Comparable — Natural Ordering

`Comparable<T>` is implemented **by the class itself** to define its natural sort order. It answers: "how do I compare to another instance of myself?"

```java
public class Order implements Comparable<Order> {
    private double amount;
    private LocalDateTime createdAt;

    @Override
    public int compareTo(Order other) {
        // Return: negative if this < other, 0 if equal, positive if this > other
        return Double.compare(this.amount, other.amount);
    }
}

List<Order> orders = new ArrayList<>(orderList);
Collections.sort(orders); // uses compareTo()
orders.sort(null);        // same — null means "use natural ordering"
```

`String`, `Integer`, `Long`, `LocalDate`, `LocalDateTime` all implement `Comparable` — they sort alphabetically / numerically / chronologically by default.

### Comparator — External Ordering

`Comparator<T>` defines an ordering **outside the class**. Use it when:

- You don't own the class
- You need multiple different orderings for the same class
- You want a one-off sort without modifying the class

```java
// Sort by amount descending, then by date ascending as tiebreaker:
orders.sort(
    Comparator.comparingDouble(Order::getAmount)
              .reversed()
              .thenComparing(Order::getCreatedAt)
);

// Sort strings by length, then alphabetically:
List<String> names = new ArrayList<>(List.of("Charlie", "Al", "Bob"));
names.sort(Comparator.comparingInt(String::length).thenComparing(Comparator.naturalOrder()));
// [Al, Bob, Charlie]
```

**`compareTo` / `compare` return value contract:**

| Return value    | Meaning                                |
| --------------- | -------------------------------------- |
| Negative number | First element is smaller / comes first |
| Zero            | Elements are equal in ordering         |
| Positive number | First element is larger / comes second |

**Consistency with `equals()`:** For `TreeSet` and `TreeMap`, if `a.compareTo(b) == 0` should mean `a.equals(b)` is true. Violating this causes confusing behavior — `TreeSet` will treat them as equal (one will be rejected as duplicate) even though `equals()` says they're different.

---

## Iteration and Fail-Fast Iterators

### Three ways to iterate a List

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));

// 1. for-each — clean, preferred for pure iteration
for (String s : list) {
    System.out.println(s);
}

// 2. explicit Iterator — required when removing during iteration
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    if (s.equals("b")) {
        it.remove(); // safe — only way to remove during iteration
    }
}

// 3. index-based — when you need the index
for (int i = 0; i < list.size(); i++) {
    System.out.println(i + ": " + list.get(i));
}
```

### Fail-Fast Iterators — ConcurrentModificationException

`ArrayList`, `HashSet`, `LinkedList`, and other non-concurrent collections use **fail-fast** iterators. They track a `modCount` field — a counter incremented on every structural modification (add, remove, clear).

When `iterator.next()` is called, it checks: has `modCount` changed since this iterator was created? If yes → throws `ConcurrentModificationException`.

```java
List<String> list = new ArrayList<>(List.of("a", "b", "c"));

// WRONG — throws ConcurrentModificationException:
for (String s : list) {
    if (s.equals("b")) {
        list.remove(s); // modifies list → modCount incremented → iterator detects change
    }
}
```

**Safe ways to modify while iterating:**

```java
// Option 1 — iterator.remove() (doesn't increment modCount in a way the iterator notices):
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    if (it.next().equals("b")) it.remove();
}

// Option 2 — removeIf() (Java 8+, cleanest):
list.removeIf(s -> s.equals("b"));

// Option 3 — collect into new list:
List<String> filtered = list.stream()
    .filter(s -> !s.equals("b"))
    .collect(Collectors.toList());
```

> `ConcurrentModificationException` is a best-effort detection mechanism for programming bugs — it is not guaranteed to fire in all cases and should not be relied upon for thread safety.

---

## Unmodifiable vs Immutable Collections

### `Collections.unmodifiableList()` — a wrapper, not truly immutable

```java
List<String> original = new ArrayList<>(List.of("a", "b", "c"));
List<String> view = Collections.unmodifiableList(original);

view.add("d");      // throws UnsupportedOperationException — modification blocked through view
original.add("d");  // works fine — underlying list is still mutable
// view now shows ["a", "b", "c", "d"] — the "unmodifiable" view reflected the change
```

The view blocks modifications through its own reference, but the underlying list can still be changed. This is a read-only view, not true immutability.

### `List.of()`, `Set.of()`, `Map.of()` — truly immutable (Java 9+)

```java
List<String> statuses = List.of("ACTIVE", "PENDING", "CANCELLED");
statuses.add("REFUNDED"); // throws UnsupportedOperationException — no underlying mutable list

Set<String> validCodes = Set.of("USD", "EUR", "GBP");
// Set.of() does not guarantee iteration order
// null elements not permitted in any of these factory methods
```

### `List.copyOf()` — immutable snapshot (Java 10+)

```java
List<Order> snapshot = List.copyOf(mutableOrders);
// Independent copy — changes to mutableOrders don't affect snapshot
// snapshot itself is immutable
```

**Spring Boot context:**

```java
// Return immutable list from service — callers can't accidentally modify it:
public List<String> getSupportedCurrencies() {
    return List.copyOf(this.currencies);
}

// Static lookup set:
private static final Set<String> VALID_STATUSES = Set.of("ACTIVE", "PENDING", "CANCELLED");
```

---

## Choosing the Right Collection — Decision Guide

```
Need a List (ordered sequence, index access)?
├── Default → ArrayList
└── Frequent add/remove at both ends → ArrayDeque (use as Deque, not List)

Need a Set (no duplicates)?
├── No ordering needed → HashSet
├── Need insertion order preserved → LinkedHashSet
└── Need sorted order or range queries → TreeSet

Need a Queue or Stack?
├── Default queue (FIFO) → ArrayDeque
├── Stack (LIFO) → ArrayDeque  (never use Stack class)
├── Priority-based processing → PriorityQueue
└── (never use LinkedList as a queue — ArrayDeque is faster)
```

---

## Big-O Quick Reference

| Collection      | get       | add (end) | add (middle) | remove (end) | contains |
| --------------- | --------- | --------- | ------------ | ------------ | -------- |
| `ArrayList`     | O(1)      | O(1)\*    | O(n)         | O(n)         | O(n)     |
| `LinkedList`    | O(n)      | O(1)      | O(n)         | O(1)         | O(n)     |
| `HashSet`       | —         | O(1)\*    | —            | O(1)\*       | O(1)\*   |
| `LinkedHashSet` | —         | O(1)\*    | —            | O(1)\*       | O(1)\*   |
| `TreeSet`       | —         | O(log n)  | —            | O(log n)     | O(log n) |
| `ArrayDeque`    | —         | O(1)\*    | —            | O(1)\*       | O(n)     |
| `PriorityQueue` | O(1) peek | O(log n)  | —            | O(log n)     | O(n)     |

\*amortized

---

## Spring Boot Context

```java
// ArrayList — most service methods returning entity lists:
public List<CustomerDTO> findAll() {
    return customerRepository.findAll()
        .stream()
        .map(this::toDTO)
        .collect(Collectors.toList()); // ArrayList under the hood
}

// HashSet — deduplication, fast membership checks:
Set<Long> processedIds = new HashSet<>();
orders.forEach(order -> {
    if (processedIds.add(order.getId())) {
        process(order);
    }
});

// LinkedHashSet — when you need deduplication + ordered iteration:
Set<String> orderedUniqueStatuses = new LinkedHashSet<>(statusHistory);

// TreeSet — sorted unique values, range queries:
TreeSet<LocalDate> deliveryDates = new TreeSet<>(orderDates);
Set<LocalDate> thisWeek = deliveryDates.subSet(monday, sunday);

// ArrayDeque — processing queue in a service:
Deque<Event> eventQueue = new ArrayDeque<>();
eventQueue.offer(newEvent);
while (!eventQueue.isEmpty()) {
    process(eventQueue.poll());
}

// PriorityQueue — processing orders by urgency:
PriorityQueue<Order> urgencyQueue = new PriorityQueue<>(
    Comparator.comparing(Order::getDeadline)
);
```
