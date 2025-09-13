# 📘 Java HashMap – Complete Notes

## 1. Introduction

* `HashMap` is a class in Java that implements the **Map interface**.
* It stores data as **key-value pairs**.
* Provides constant-time performance (O(1) average) for `get()` and `put()` operations.

---

## 2. Key Characteristics

* **Nulls**: Allows **one null key** and **multiple null values**.
* **Thread safety**: Not synchronized (not thread-safe). Best for single-threaded use.

  * For multithreading use `ConcurrentHashMap` or `Collections.synchronizedMap(new HashMap<>())`.
* **Order**: Does **not guarantee ordering** of keys/values. Use `LinkedHashMap` (insertion-order) or `TreeMap` (sorted order) if ordering is required.

---

## 3. Internal Structure

* **Default capacity**: 16 (number of buckets).
* **Load factor**: 0.75 (threshold for resizing).
* **Resizing rule**:

  ```
  if (size > capacity × loadFactor) → capacity doubles
  ```
* **Hashing**:

  * Each key’s `hashCode()` is computed.
  * **Bucket index** = `hashCode & (capacity - 1)`

    * Capacity is always a power of 2 → bitwise `&` is faster than `%`.

---

## 4. Collision Handling

* HashMap uses **chaining** (linked list or tree) to handle collisions.

### Insertion Process:

1. Compute bucket index.
2. If bucket is empty → store a new node.
3. If bucket already has nodes (collision):

   * If key already exists → update the value.
   * If key does not exist → insert a new node at the **end of the linked list**.
4. After insertion:

   * If linked list size ≥ 8 → convert to **Red-Black Tree** (treeify).
   * Exception: If table capacity < 64, HashMap resizes instead of treeifying.

### Deletion Process:

* If after deletion tree size ≤ 6 → convert tree back to linked list (untreeify).

---

## 5. hashCode() and equals() Contract

* If two keys are equal (`equals()` → true), they **must** have the same `hashCode()`.
* If two keys have the same `hashCode()`, they may or may not be equal.

  * In this case, HashMap checks `equals()` to distinguish them.

---

## 6. Performance

* **Average complexity**:

  * `get()` → O(1)
  * `put()` → O(1)
* **Worst case (pre-Java 8)**: O(n), if all keys land in the same bucket (linked list).
* **Worst case (Java 8+)**: O(log n), because long chains are converted to Red-Black Trees.

---

## 7. Java 7 vs Java 8 Implementation

* **Java 7**: Collision handled using only linked list.
* **Java 8+**: Introduced Red-Black Tree for buckets with many collisions (≥ 8).

---

## 8. Fail-Fast Iterators

* Iterators of HashMap are **fail-fast**.
* If the map is modified structurally (adding/removing entries) while iterating, a `ConcurrentModificationException` is thrown.

---

## 9. Resize Cost

* Resizing involves rehashing all entries into a new table.
* Expensive operation → best practice to set an **appropriate initial capacity** when number of entries is known in advance.

---

## 10. Treeification Rules

* **Threshold for treeify**: 8 (linked list nodes in a bucket).
* **Threshold for untreeify**: 6 (when tree nodes shrink).
* **Minimum capacity for treeify**: 64.

  * If capacity < 64 and a chain grows ≥ 8, instead of treeify, the HashMap resizes.

---

## 11. Summary Diagram

```
Bucket[index] → Node(hash, key, value, next)
   |
   └── Linked List (if collisions, size < 8)
         └── Red-Black Tree (if collisions ≥ 8 and capacity ≥ 64)
