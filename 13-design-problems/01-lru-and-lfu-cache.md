# LRU and LFU Cache

> **Level:** Intermediate · **Priority:** T1 · **Time:** 180 min · **Read first:** [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md), [Doubly linked list](../03-linked-lists-stacks-queues/02-doubly-linked-list.md) · **Next:** [Stack and queue design](02-stack-and-queue-design.md)

A cache keeps a limited number of items and must decide which one to throw away. This chapter builds the two classic caches, LRU and LFU, with every operation in O(1) on average. The method you learn here, combining two structures, solves many other design problems.

## Quick revision

- A **cache** is a small, fast store for copies of data. When it is full, an **eviction policy** chooses what to remove.
- **LRU** (least recently used) removes the key that was used longest ago.
- **LFU** (least frequently used) removes the key with the fewest uses. Among equal counts, it removes the least recently used one.
- **Design method:** list the operations, write the cost each one needs, then pick one structure for "find" and another for "order".
- **LRU = hash map + doubly linked list.** The map goes from key to node. The list is ordered by last use: front is newest, back is the victim.
- A successful `get` and every `put` are uses. Move that node to the front.
- Each node stores its **key** too, because eviction must also erase the key from the map.
- Two **sentinel** nodes (fake head and fake tail) remove all the null checks.
- Updating a key that already exists never evicts anything.
- In C++, use `list` plus `unordered_map<int, iterator>`. `splice` moves a node in O(1), and the iterator stays valid.
- **LFU:** one list for each use count, plus `minCount`, the smallest count in the cache.
- After a new key, `minCount = 1`. After a use, it grows by 1 only if the list for `minCount` became empty.
- In LFU, evict **before** you insert the new key.
- **All-one structure** (min and max counts): a linked list of count buckets in increasing order. A count changes by 1, so a key only moves to a neighbor bucket.
- Hash operations are O(1) **on average** and O(n) in the worst case. Say "on average".

## How to recognize it

Ask these questions. If all answers are yes, use "hash map plus linked list".

1. Must you write a class whose methods are called many times, in any order?
2. Must you find an item by its **key**?
3. Must you also keep the items in an **order**, such as by last use or by count?
4. Does the order change in a **small step**? An item jumps to the newest end, or its count changes by exactly 1.
5. Must every method be O(1), so that no scan and no sorting is allowed?

| Words in the problem | What they tell you |
|---|---|
| "capacity", "when full, remove", "evict", "invalidate" | A cache with an eviction policy |
| "least recently used", "not accessed for the longest time" | LRU: one list in order of last use |
| "least frequently used", "use counter" | LFU: one list for each count, plus `minCount` |
| "if there is a tie, remove the least recently used" | Each count list must itself be ordered by last use |
| "`get` and `put` in O(1) average time" | A hash map plus linked lists. A heap or an ordered set costs O(log n) |
| "increment and decrement a count", "return a key with the max or min count" | A linked list of count buckets (all-one structure) |
| "recently opened files", "recent searches, no duplicates" | A list in order of use. A repeated item moves to the front |
| "every item lives for the same time", "renewing restarts it", and time only moves forward | A list in order of expiry. A renewed item moves to the newest end |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Look up by key, with no limit and no order | [Hash table](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) | There is nothing to evict, so there is no order to keep. |
| Remove the item that was **inserted** first, and use does not matter | [Queue](../03-linked-lists-stacks-queues/07-queue-from-zero.md) plus a hash map | The order never changes after insertion, so nothing leaves the middle. |
| Remove the smallest **priority**, and a priority can be any number | [Heap](../05-core-patterns/14-top-k-and-heaps.md) or [ordered set](../05-core-patterns/19-ordered-set-patterns.md) | A new value can belong anywhere in the order. A linked list would need a scan to find the place. |
| A count changes by any amount, and you need the maximum | [Ordered set](../05-core-patterns/19-ordered-set-patterns.md) | The key can jump far, not only to a neighbor. |
| "Pop the most frequent element" from a stack | [Stack and queue design](02-stack-and-queue-design.md) | You only remove from the top of a group, so stacks are enough. |
| "The value of this key at time t", with times that only increase | [Hashing and randomized design](04-hashing-and-randomized-design.md) | New records are only added at the end of the history, so binary search works. |
| "Get a random element in O(1)" | [Hashing and randomized design](04-hashing-and-randomized-design.md) | Random choice needs an array, not a linked list. |

## 1. The idea in plain English

Your desk has room for two books. All other books are on a shelf in another room. Reading a book from the desk is quick. Fetching one from the shelf is slow. When the desk is full and you fetch a new book, one book must go back. Which one?

| Term | Meaning | On the desk |
|---|---|---|
| **Cache** | A small, fast store for copies of data from a slower place | The desk |
| **Capacity** | The most items the cache can hold | Two books |
| **Hit** | The item you ask for is in the cache | The book is on the desk |
| **Miss** | It is not in the cache | You must walk to the shelf |
| **Eviction** | Removing an item to make room | A book goes back |
| **Eviction policy** | The rule that picks the item to remove | Your habit |

Browsers cache images, and databases cache pages from disk. The common policies are:

| Policy | Removes | Weak point |
|---|---|---|
| FIFO (first in, first out) | The item inserted longest ago | A very popular item is removed just because it is old |
| **LRU** | The item **used** longest ago | One long pass over many new items pushes out the popular ones |
| **LFU** | The item with the fewest uses | An item that was popular last week can stay forever |
| Random | Any item | It ignores all history |

The policies can disagree. Take capacity 2. Some keys are used, and then a new key `C` arrives.

| Uses before `C` | FIFO removes | LRU removes | LFU removes |
|---|---|---|---|
| `A, B, A` | A (inserted first) | B (A was used later) | B (1 use, A has 2) |
| `A, A, A, B` | A (inserted first) | A (B was used later) | B (1 use, A has 3) |

No policy is always best. LRU bets that recently used items will be used again. LFU bets that often used items will be used again.

## 2. How to find the design

Do not guess a data structure. Work it out in five steps.

1. **List the operations** the class must offer.
2. **Write the cost** each one must have.
3. **List the questions** each operation asks about the data.
4. **Pick a structure** for each question. If no single structure answers them all, combine two.
5. **Check every update.** If a fact lives in two structures, both must change.

For an LRU cache, the operations are `get(key)` and `put(key, value)`, both O(1) on average. They ask four questions:

- Where is the value of this key?
- How do I mark this key as the newest?
- Which key is the oldest?
- How do I remove the oldest key and add a new one?

Now test ideas against the questions. Here n is the number of stored keys. `std::map` is a map that keeps its keys sorted, so each insert or removal costs O(log n).

| Idea | Find a key | Mark as newest | Remove the oldest | Verdict |
|---|---|---|---|---|
| Array kept in order of use | O(n) | O(n) | O(n), if the oldest is at the front | Too slow |
| Hash map: key to (value, time of last use) | O(1) average | O(1) average | O(n), scan all times | Eviction too slow |
| Hash map plus `std::map` from time to key | O(1) average | O(log n) | O(log n) | Works, but not O(1) |
| Hash map plus a singly linked list | O(1) average | O(n), find the node before | O(1) at the head | Moving too slow |
| **Hash map plus a doubly linked list** | O(1) average | O(1) | O(1) average | **Yes** |

The winning design splits the work:

- The **hash map** answers "where is it?". It stores a pointer to the key's node, not a position number. Positions would change every time something moves.
- The **linked list** answers "who is oldest?". It keeps the order, and it can move a node without shifting the others.
- It is **doubly** linked because to remove a node, you must change the node before it. The `prev` pointer takes you there in one step.

Remember this shape: **one structure to find, one structure to order, and the first one points into the second.**

## 3. LRU step by step, in pictures

The cache has capacity 3. Each box shows a key and its value.

```text
map:   1 -> node 1       2 -> node 2       3 -> node 3

list:  head <-> [3:30] <-> [2:20] <-> [1:10] <-> tail
                newest                oldest
```

`head` and `tail` are **sentinels**: fake nodes that hold no data. Every real node always has a neighbor on both sides. So you never write a special case for an empty list or for the first node.

The list needs only two small actions.

**Unlink** takes a node out. Its two neighbors now point at each other.

```cpp snippet
node->prev->next = node->next;
node->next->prev = node->prev;
```

**Push front** puts a node right after `head`.

```cpp snippet
node->prev = &head;
node->next = head.next;    // read the old first node before you overwrite it
head.next->prev = node;
head.next = node;
```

Now follow three calls. Moving a node to the front is "unlink, then push front".

```text
start          head <-> [3:30] <-> [2:20] <-> [1:10] <-> tail

get(2) -> 20
  unlink 2     head <-> [3:30] <-> [1:10] <-> tail
  push front   head <-> [2:20] <-> [3:30] <-> [1:10] <-> tail

put(3, 33)     key 3 exists: change the value, then move it to the front
               head <-> [3:33] <-> [2:20] <-> [1:10] <-> tail

put(4, 40)     key 4 is new and the cache is full
  evict        tail.prev is node 1: unlink it, erase key 1 from the map
               head <-> [3:33] <-> [2:20] <-> tail
  push front   head <-> [4:40] <-> [3:33] <-> [2:20] <-> tail
```

[P1](#p1-lru-cache-leetcode-146-medium) turns this into a complete class.

## 4. The same cache with std::list

C++ already has a doubly linked list: `std::list`. An **iterator** is an object that points at one element of a container. You store a list iterator in the map, where the hand-written version stores a node pointer.

The key tool is `splice`, which moves a node by changing pointers only. The call `items.splice(items.begin(), items, it)` means: take the node at `it` out of `items`, and put it at the front of `items`.

```text
items = (3,30) (2,20) (1,10)        it points at (1,10)

items.splice(items.begin(), items, it);

items = (1,10) (3,30) (2,20)        it still points at (1,10)
```

Nothing is copied, created or destroyed, so it is O(1). The same call can move a node from one list into another, as in `to.splice(to.begin(), from, it)`. LFU needs that. This is why `std::list` works here:

| Container for the order | Can the map keep an iterator or position for a long time? |
|---|---|
| `list` | Yes. Inserting, splicing and erasing **other** elements never breaks it |
| `vector` | No. Inserting or erasing can shift or reallocate the elements |
| `deque` | No. Inserting at either end makes all iterators invalid |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class LRUCache {
public:
    LRUCache(int capacity) : capacity(capacity) {}  // capacity must be at least 1

    int get(int key) {
        auto found = where.find(key);
        if (found == where.end()) return -1;
        items.splice(items.begin(), items, found->second);  // now the newest
        return found->second->second;
    }

    void put(int key, int value) {
        auto found = where.find(key);
        if (found != where.end()) {
            found->second->second = value;
            items.splice(items.begin(), items, found->second);
            return;
        }
        if ((int)items.size() == capacity) {
            where.erase(items.back().first);  // read the key while the node still exists
            items.pop_back();
        }
        items.emplace_front(key, value);
        where[key] = items.begin();
    }

private:
    int capacity;
    list<pair<int, int>> items;  // (key, value), newest at the front
    unordered_map<int, list<pair<int, int>>::iterator> where;
};

int main() {
    LRUCache cache(3);
    cache.put(1, 10);
    cache.put(2, 20);
    cache.put(3, 30);
    assert(cache.get(2) == 20);
    cache.put(3, 33);
    cache.put(4, 40);  // evicts key 1, as in the picture above
    assert(cache.get(1) == -1);
    assert(cache.get(2) == 20 && cache.get(3) == 33 && cache.get(4) == 40);

    LRUCache one(1);
    assert(one.get(7) == -1);  // empty cache
    one.put(7, 70);
    one.put(8, 80);
    assert(one.get(7) == -1 && one.get(8) == 80);
    cout << "All tests passed\n";
}
```

In an interview, this version is short and has no memory to manage. Ask whether `std::list` is allowed. The interviewer may want you to write the nodes yourself, as in P1, so learn both.

## 5. LFU: one list for each use count

An LFU cache gives every key a **use count**, also called its frequency. A new key has count 1. Every later `get` or `put` on it adds 1. Eviction removes a key with the smallest count. If several keys share that count, the least recently used one goes.

How do you find that victim?

- **Scan every key:** O(n) for each eviction.
- **Ordered set of (count, time of last use, key):** `std::set` keeps these sorted, so the first element is the victim. Each update costs O(log n). It is a fair first answer to say out loud.
- **One list for each count:** O(1) on average. This works because a count only ever grows by **1**.

```text
count 1:  7, 4        newest first
count 2:  9
count 5:  3

minCount = 1          next victim: the back of list 1, which is key 4
```

Using a key removes it from its list and puts it at the **front** of the next list. So every list stays in order of last use, with no extra work.

```text
use key 7:      count 1: 4        count 2: 7, 9       count 5: 3     minCount = 1
use key 4:      count 2: 4, 7, 9                      count 5: 3     minCount = 2
next victim:    key 9, the back of list 2
```

The only hard part is `minCount`. It needs just these rules.

| Event | New `minCount` | Why |
|---|---|---|
| A new key is inserted | 1 | The new key has count 1, and no count can be smaller |
| A key with count `minCount` is used, and its list becomes empty | `minCount + 1` | That key now has `minCount + 1`, and no key is left below it |
| Any other use | No change | The list for `minCount` still has a key, and no count went down |

You never have to **search** for the next minimum after an eviction. An eviction happens only inside a `put` of a new key, and that `put` then sets `minCount` to 1.

## 6. All-one: a list of count buckets

Now counts can go **up and down**, and you need a key with the largest count and a key with the smallest. [P3](#p3-all-oone-data-structure-leetcode-432-hard) calls the operations `inc`, `dec`, `getMaxKey` and `getMinKey`.

A `minCount` variable is no longer enough:

```text
count 1: a          count 100: b

dec(a) removes a. The new minimum is 100.
Trying 2, 3, 4, ... up to 100 is not O(1).
```

So link the counts that **exist** to each other. A **bucket** holds one count and all the keys that have it. The buckets form a doubly linked list, in increasing order of count. A hash map takes each key to its bucket.

```text
head <-> [1: a, d] <-> [3: b] <-> [4: c, e] <-> tail
          minimum                  maximum

inc(b):  b needs count 4. The right neighbor is 4, so move b there.
         Bucket 3 is empty, so delete it.
head <-> [1: a, d] <-> [4: b, c, e] <-> tail

dec(b):  b needs count 3. The left neighbor is 1, not 3.
         So create bucket 3 between them.
head <-> [1: a, d] <-> [3: b] <-> [4: c, e] <-> tail
```

The new count differs by exactly 1. So the right bucket is either the neighbor, or it does not exist and belongs exactly there. No search is needed.

| | LFU cache | All-one structure |
|---|---|---|
| Counts move | Only up | Up and down |
| Needs | The smallest count | The smallest and the largest count |
| Finding buckets | Hash map from count to list, plus `minCount` | Linked list of buckets in count order |
| Order inside a bucket | By last use | None, so a hash set is enough |

## 7. Solved problems

Each program below also runs random calls against a slow but simple version. The test-only methods are not needed on LeetCode.

### P1. LRU Cache ([LeetCode 146](https://leetcode.com/problems/lru-cache/), Medium)

**Problem:** Build a cache with a fixed capacity of at least 1. `get(key)` returns the value, or -1 if the key is missing. `put(key, value)` adds or updates a key, and if there are then too many keys, the least recently used one is removed. Both must run in O(1) on average.

**Example:** With capacity 2: `put(1,1)`, `put(2,2)`, `get(1)` gives 1, then `put(3,3)` removes key 2, because key 1 was used more recently.

**Pattern:** Design: hash map plus linked list

**How to recognize it:** The words "capacity", "least recently used" and "O(1)" appear together. You must find by key, and keep an order that changes on every use.

**Brute force:** Keep an array of pairs in order of use. Each call searches for the key and then shifts elements, so it costs O(capacity).

**Key idea:** The map finds the node in O(1) on average. The doubly linked list moves it to the front, or removes the back, in O(1).

**Dry run:** the example, continued. The list is written newest first, as `key:value`.

| Call | Returns | List after the call | What happened |
|---|---|---|---|
| `put(1,1)` | | `1:1` | New key |
| `put(2,2)` | | `2:2, 1:1` | New key |
| `get(1)` | 1 | `1:1, 2:2` | Key 1 moves to the front |
| `put(3,3)` | | `3:3, 1:1` | Full, so key 2 is evicted |
| `get(2)` | -1 | `3:3, 1:1` | A miss changes nothing |
| `put(4,4)` | | `4:4, 3:3` | Full, so key 1 is evicted |
| `get(1)` | -1 | `4:4, 3:3` | Miss |
| `get(3)` | 3 | `3:3, 4:4` | Key 3 moves to the front |
| `get(4)` | 4 | `4:4, 3:3` | Key 4 moves to the front |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class LRUCache {
    struct Node {
        int key = 0, value = 0;
        Node* prev = nullptr;
        Node* next = nullptr;
    };

    int capacity;
    Node head, tail;  // sentinels: head.next is the newest, tail.prev is the oldest
    unordered_map<int, Node*> nodeOf;

    void unlink(Node* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }

    void pushFront(Node* node) {
        node->prev = &head;
        node->next = head.next;  // read the old first node before overwriting it
        head.next->prev = node;
        head.next = node;
    }

    void moveToFront(Node* node) {
        unlink(node);
        pushFront(node);
    }

public:
    LRUCache(int capacity) : capacity(capacity) {
        head.next = &tail;
        tail.prev = &head;
    }
    ~LRUCache() {
        for (auto& entry : nodeOf) delete entry.second;  // the sentinels are not in the map
    }
    // a plain copy would share the nodes, and both copies would delete them
    LRUCache(const LRUCache&) = delete;
    LRUCache& operator=(const LRUCache&) = delete;

    int get(int key) {
        auto found = nodeOf.find(key);
        if (found == nodeOf.end()) return -1;
        moveToFront(found->second);  // a read is a use
        return found->second->value;
    }

    void put(int key, int value) {
        auto found = nodeOf.find(key);
        if (found != nodeOf.end()) {
            found->second->value = value;
            moveToFront(found->second);
            return;  // the number of keys did not grow, so nothing is evicted
        }
        if ((int)nodeOf.size() == capacity) {
            Node* oldest = tail.prev;
            unlink(oldest);
            nodeOf.erase(oldest->key);  // this is why a node stores its key
            delete oldest;
        }
        Node* node = new Node{key, value};
        pushFront(node);
        nodeOf[key] = node;
    }

    // For the tests only: the pairs from newest to oldest.
    vector<pair<int, int>> newestFirst() const {
        vector<pair<int, int>> result;
        for (const Node* n = head.next; n != &tail; n = n->next) result.push_back({n->key, n->value});
        return result;
    }

    // For the tests only: do the links and the map agree?
    bool valid() const {
        int seen = 0;
        for (const Node* n = head.next; n != &tail; n = n->next, seen++) {
            auto found = nodeOf.find(n->key);
            if (found == nodeOf.end() || found->second != n) return false;
            if (n->prev->next != n || n->next->prev != n) return false;
        }
        return seen == (int)nodeOf.size() && seen <= capacity;
    }
};

int main() {
    LRUCache cache(2);  // the example
    cache.put(1, 1);
    cache.put(2, 2);
    assert(cache.get(1) == 1);
    cache.put(3, 3);
    assert(cache.get(2) == -1);
    cache.put(4, 4);
    assert(cache.get(1) == -1 && cache.get(3) == 3 && cache.get(4) == 4);

    LRUCache one(1);  // edge case: room for one key
    assert(one.get(5) == -1);
    one.put(5, 50);
    one.put(5, 51);  // an update evicts nothing
    assert(one.get(5) == 51);
    one.put(6, 60);
    assert(one.get(5) == -1 && one.get(6) == 60);

    LRUCache tricky(2);  // an update must also make the key the newest
    tricky.put(1, 1);
    tricky.put(2, 2);
    tricky.put(1, 10);
    tricky.put(3, 3);  // evicts 2, not 1
    assert(tricky.get(2) == -1 && tricky.get(1) == 10);

    mt19937 rng(1);  // random test: the model is a vector with the newest pair first
    for (int round = 0; round < 300; round++) {
        int capacity = 1 + rng() % 4;
        LRUCache real(capacity);
        vector<pair<int, int>> model;
        for (int step = 0; step < 60; step++) {
            int key = rng() % 7, value = rng() % 100;
            auto at = find_if(model.begin(), model.end(),
                              [&](const pair<int, int>& p) { return p.first == key; });
            if (rng() % 2 == 0) {
                int expected = -1;
                if (at != model.end()) {
                    expected = at->second;
                    rotate(model.begin(), at, at + 1);  // move to the front
                }
                assert(real.get(key) == expected);
            } else {
                if (at != model.end()) model.erase(at);
                else if ((int)model.size() == capacity) model.pop_back();
                model.insert(model.begin(), {key, value});
                real.put(key, value);
            }
            assert(real.valid() && real.newestFirst() == model);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time on average for `get` and `put`, because each does a few hash operations and changes a few pointers. In the worst case a hash operation is O(n). O(capacity) space for the nodes and the map.

**Edge cases:** capacity 1; `put` on an existing key while the cache is full; `get` of a missing key. The answer -1 is safe here only because the problem's values are never negative.

**Follow-up:** "Make it thread safe." Protect `get` and `put` with one mutex (a lock that one thread at a time can hold). A lock that lets many readers in together is wrong for `get`, because `get` also changes the list. To reduce waiting, split the keys into several smaller caches, each with its own lock. Then the LRU order holds inside each part only. See [concurrency basics](06-concurrency-basics.md).

### P2. LFU Cache ([LeetCode 460](https://leetcode.com/problems/lfu-cache/), Hard)

**Problem:** Build a cache (capacity at least 1) whose `get` and `put` run in O(1) on average, and `get` returns -1 for a missing key. Each key has a use count that starts at 1 and grows by 1 with every later `get` or `put` on it. Before a new key enters a full cache, remove the key with the smallest count (on a tie, the least recently used of those).

**Example:** With capacity 2: `put(1,1)`, `put(2,2)`, `get(1)` gives 1, then `put(3,3)` removes key 2. Key 2 has count 1 and key 1 has count 2.

**Pattern:** Design: hash map plus linked list

**How to recognize it:** "Capacity" and "remove a key when full" make it a cache. "Least **frequently** used" means you order by count. "Tie: least **recently** used" means you also order by time inside each count. "O(1)" rules out a heap or an ordered set.

**Brute force:** Store a count and a time of last use for every key. To evict, scan all keys, which is O(capacity).

**Key idea:** Keep one list for each count, newest first. A use moves a key to the front of the next list. The victim is the back of list `minCount`.

**Dry run:** the example, continued. Each list is written newest first.

| Call | Returns | Count 1 | Count 2 | Count 3 | `minCount` |
|---|---|---|---|---|---|
| `put(1,1)` | | 1 | | | 1 |
| `put(2,2)` | | 2, 1 | | | 1 |
| `get(1)` | 1 | 2 | 1 | | 1 |
| `put(3,3)`, evicts 2 | | 3 | 1 | | 1 |
| `get(2)` | -1 | 3 | 1 | | 1 |
| `get(3)` | 3 | | 3, 1 | | 2 |
| `put(4,4)`, evicts 1 | | 4 | 3 | | 1 |
| `get(1)` | -1 | 4 | 3 | | 1 |
| `get(3)` | 3 | 4 | | 3 | 1 |
| `get(4)` | 4 | | 4 | 3 | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class LFUCache {
    struct Entry {
        int value;
        int count;
        list<int>::iterator position;  // this key's node in keysWithCount[count]
    };

    int capacity;
    int minCount = 0;
    unordered_map<int, Entry> entries;            // key -> its data
    unordered_map<int, list<int>> keysWithCount;  // count -> keys, newest first

    void touch(Entry& entry) {
        list<int>& from = keysWithCount[entry.count];
        list<int>& to = keysWithCount[entry.count + 1];  // if the map grows here, 'from' stays valid
        to.splice(to.begin(), from, entry.position);     // the iterator stays valid
        if (from.empty()) {
            keysWithCount.erase(entry.count);  // or empty lists would pile up
            if (minCount == entry.count) minCount++;
        }
        entry.count++;
    }

public:
    LFUCache(int capacity) : capacity(capacity) {}

    int get(int key) {
        auto found = entries.find(key);
        if (found == entries.end()) return -1;
        touch(found->second);
        return found->second.value;
    }

    void put(int key, int value) {
        if (capacity == 0) return;  // nothing can be stored
        auto found = entries.find(key);
        if (found != entries.end()) {
            found->second.value = value;
            touch(found->second);
            return;
        }
        if ((int)entries.size() == capacity) {  // evict BEFORE adding the new key
            list<int>& candidates = keysWithCount[minCount];
            entries.erase(candidates.back());
            candidates.pop_back();
            if (candidates.empty()) keysWithCount.erase(minCount);
        }
        keysWithCount[1].push_front(key);
        entries[key] = {value, 1, keysWithCount[1].begin()};
        minCount = 1;
    }

    // For the tests only.
    int useCount(int key) const {
        auto found = entries.find(key);
        return found == entries.end() ? 0 : found->second.count;
    }

    // For the tests only: do the lists, the map and minCount agree?
    bool valid() const {
        size_t total = 0;
        int smallest = INT_MAX;
        for (const auto& [count, keys] : keysWithCount) {
            if (keys.empty()) return false;
            smallest = min(smallest, count);
            for (auto it = keys.begin(); it != keys.end(); ++it) {
                auto found = entries.find(*it);
                if (found == entries.end() || found->second.count != count) return false;
                if (list<int>::const_iterator(found->second.position) != it) return false;
            }
            total += keys.size();
        }
        if (total != entries.size() || (int)total > capacity) return false;
        return entries.empty() || smallest == minCount;
    }
};

int main() {
    LFUCache cache(2);  // the example
    cache.put(1, 1);
    cache.put(2, 2);
    assert(cache.get(1) == 1);
    cache.put(3, 3);
    assert(cache.get(2) == -1 && cache.get(3) == 3);
    cache.put(4, 4);
    assert(cache.get(1) == -1 && cache.get(3) == 3 && cache.get(4) == 4);

    LFUCache one(1);  // edge case: even a popular key must leave
    one.put(5, 50);
    assert(one.get(5) == 50 && one.get(5) == 50);
    one.put(6, 60);
    assert(one.get(5) == -1 && one.get(6) == 60);

    LFUCache tie(2);  // tricky: both counts are 2, so the older use loses
    tie.put(1, 1);
    tie.put(2, 2);
    assert(tie.get(1) == 1 && tie.get(2) == 2);
    tie.put(3, 3);
    assert(tie.get(1) == -1 && tie.get(2) == 2 && tie.get(3) == 3);

    struct Item { int value, count, lastUse; };
    mt19937 rng(2);  // random test: the model scans every key to find the victim
    for (int round = 0; round < 300; round++) {
        int capacity = 1 + rng() % 4;
        LFUCache real(capacity);
        map<int, Item> model;
        for (int now = 0; now < 80; now++) {
            int key = rng() % 7, value = rng() % 100;
            auto at = model.find(key);
            if (rng() % 2 == 0) {
                int expected = -1;
                if (at != model.end()) {
                    expected = at->second.value;
                    at->second = {expected, at->second.count + 1, now};
                }
                assert(real.get(key) == expected);
            } else {
                if (at != model.end()) {
                    at->second = {value, at->second.count + 1, now};
                } else {
                    if ((int)model.size() == capacity) {
                        model.erase(min_element(model.begin(), model.end(), [](const auto& a, const auto& b) {
                            return make_pair(a.second.count, a.second.lastUse) <
                                   make_pair(b.second.count, b.second.lastUse);
                        }));
                    }
                    model[key] = {value, 1, now};
                }
                real.put(key, value);
            }
            assert(real.valid());
            for (int k = 0; k < 7; k++) {
                assert(real.useCount(k) == (model.count(k) ? model[k].count : 0));
            }
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time on average per call: a few hash operations and one `splice` or push. O(capacity) space, because empty lists are erased.

**Edge cases:** capacity 1; a `put` on an existing key, which raises its count and evicts nothing; a tie between keys with a count above 1. On LeetCode the capacity is at least 1. The guard for 0 costs one line, in case your interviewer allows 0.

**Follow-up:** "Add `remove(key)`. Is one `minCount` still enough?" Yes. Remove the key from its list and from the map, and erase the list if it is now empty. If the key was alone in list `minCount`, the variable is now wrong, but that does no harm. All other keys have higher counts, and counts only rise, so `touch` never acts on the old value. The removal also frees a slot. So before the next eviction a new key must be inserted, and that sets `minCount` to 1. One variable **stops** being enough if you must evict twice with no insert between, for example in a new method that makes the capacity smaller. After the first eviction empties list `minCount`, you do not know the next count. Then keep the count lists in a linked list in increasing order, as P3 does.

### P3. All O`one Data Structure ([LeetCode 432](https://leetcode.com/problems/all-oone-data-structure/), Hard)

**Problem:** Keep a count for each string. `inc(key)` adds 1, and a new key starts at 1. `dec(key)` subtracts 1 and removes the key at 0. The key given to `dec` always exists. `getMaxKey()` and `getMinKey()` return any key with the largest or smallest count, or `""` if there are no keys. Every call must run in O(1) on average.

**Example:** `inc("a")`, `inc("b")`, `inc("b")`. Now `getMaxKey()` gives `"b"`, which has count 2, and `getMinKey()` gives `"a"`.

**Pattern:** Design: hash map plus linked list

**How to recognize it:** Counts change by exactly 1, in both directions, and you need **both** extremes in O(1).

**Brute force:** A hash map from key to count makes `inc` and `dec` fast, but each max or min query scans all keys. An ordered set of (count, key) costs O(log n) per update.

**Key idea:** A linked list of buckets, sorted by count, holding only counts that exist. The minimum is the front bucket and the maximum is the back bucket. A key only moves to a neighbor.

**Dry run:** the example, continued. Each bucket is written as `count:{keys}`. The order of keys inside the braces has no meaning.

| Call | Buckets after the call | What happened |
|---|---|---|
| `inc(a)` | `1:{a}` | New bucket for count 1 |
| `inc(b)` | `1:{a,b}` | Bucket 1 already exists |
| `inc(b)` | `1:{a}  2:{b}` | Bucket 2 is created after 1 |
| `inc(c)` | `1:{a,c}  2:{b}` | New key |
| `inc(c)` | `1:{a}  2:{b,c}` | Moves to the neighbor |
| `inc(c)` | `1:{a}  2:{b}  3:{c}` | Bucket 3 is created |
| `dec(c)` | `1:{a}  2:{b,c}` | Bucket 3 is empty, so deleted |
| `dec(b)` | `1:{a,b}  2:{c}` | Moves to the left neighbor |
| `dec(a)` | `1:{b}  2:{c}` | Count 0, so `a` is removed |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class AllOne {
    struct Bucket {
        int count;
        unordered_set<string> keys;
    };

    list<Bucket> buckets;  // increasing count, and never an empty bucket
    unordered_map<string, list<Bucket>::iterator> bucketOf;

    void removeFrom(list<Bucket>::iterator bucket, const string& key) {
        bucket->keys.erase(key);
        if (bucket->keys.empty()) buckets.erase(bucket);
    }

public:
    AllOne() {}

    void inc(string key) {
        auto found = bucketOf.find(key);
        if (found == bucketOf.end()) {  // a new key belongs in count 1, at the front
            if (buckets.empty() || buckets.front().count != 1) buckets.push_front(Bucket{1, {}});
            buckets.front().keys.insert(key);
            bucketOf[key] = buckets.begin();
            return;
        }
        auto from = found->second;
        auto to = next(from);
        if (to == buckets.end() || to->count != from->count + 1) {
            to = buckets.insert(to, Bucket{from->count + 1, {}});  // goes just after 'from'
        }
        to->keys.insert(key);
        found->second = to;
        removeFrom(from, key);  // last, because we needed 'from' to find the place
    }

    void dec(string key) {
        auto found = bucketOf.find(key);  // the problem promises that the key exists
        auto from = found->second;
        if (from->count == 1) {
            bucketOf.erase(found);  // the count becomes 0
        } else {
            if (from == buckets.begin() || prev(from)->count != from->count - 1) {
                buckets.insert(from, Bucket{from->count - 1, {}});  // goes just before 'from'
            }
            found->second = prev(from);
            found->second->keys.insert(key);
        }
        removeFrom(from, key);
    }

    string getMaxKey() {
        return buckets.empty() ? "" : *buckets.back().keys.begin();
    }

    string getMinKey() {
        return buckets.empty() ? "" : *buckets.front().keys.begin();
    }

    // For the tests only: do the buckets and the map hold exactly the counts in 'model'?
    bool matches(const map<string, int>& model) const {
        int previous = 0;
        size_t total = 0;
        for (const Bucket& bucket : buckets) {
            if (bucket.count <= previous || bucket.keys.empty()) return false;
            previous = bucket.count;
            for (const string& key : bucket.keys) {
                auto expected = model.find(key);
                if (expected == model.end() || expected->second != bucket.count) return false;
                auto found = bucketOf.find(key);
                if (found == bucketOf.end() || &*found->second != &bucket) return false;
            }
            total += bucket.keys.size();
        }
        return total == model.size() && bucketOf.size() == model.size();
    }
};

int main() {
    AllOne counts;
    assert(counts.getMaxKey() == "" && counts.getMinKey() == "");  // edge case: empty
    counts.inc("a");  // the example
    counts.inc("b");
    counts.inc("b");
    assert(counts.getMaxKey() == "b" && counts.getMinKey() == "a");
    for (int i = 0; i < 3; i++) counts.inc("c");  // the rest of the dry run
    counts.dec("c");
    counts.dec("b");
    counts.dec("a");
    assert(counts.matches({{"b", 1}, {"c", 2}}));

    AllOne gap;  // tricky: after the minimum disappears, the next count is far away
    gap.inc("a");
    for (int i = 0; i < 5; i++) gap.inc("b");
    gap.dec("a");
    assert(gap.getMinKey() == "b" && gap.matches({{"b", 5}}));

    mt19937 rng(3);  // random test against a plain map of counts
    for (int round = 0; round < 200; round++) {
        AllOne real;
        map<string, int> model;
        for (int step = 0; step < 100; step++) {
            string key(1, char('a' + rng() % 5));
            if (rng() % 2 == 0 && model.count(key)) {
                real.dec(key);
                if (--model[key] == 0) model.erase(key);
            } else {
                real.inc(key);
                model[key]++;
            }
            assert(real.matches(model));
            if (model.empty()) {
                assert(real.getMaxKey() == "" && real.getMinKey() == "");
                continue;
            }
            int low = INT_MAX, high = 0;
            for (const auto& entry : model) {
                low = min(low, entry.second);
                high = max(high, entry.second);
            }
            assert(model.at(real.getMaxKey()) == high && model.at(real.getMinKey()) == low);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time on average for every call. Each one does a few hash operations and at most one bucket insert and one bucket erase. Hashing a key costs its length, which is at most 10 here. O(n) space for n stored keys.

**Edge cases:** the empty structure; `dec` on a key with count 1; a gap between counts; a single key, which is both the maximum and the minimum.

**Follow-up:** "What if `inc` can add any amount d?" The new bucket may be far away, so you must walk along the list, which is O(number of buckets). Use an ordered set of (count, key) for O(log n) instead.

## Common pitfalls

1. **`get` does not refresh the key.** In LRU a successful read is a use. The same holds for a `put` on an existing key. In both cases, move the node to the front.
2. **Evicting on an update.** Wrong: "if the size equals the capacity, evict" as the first line of `put`. Updating an existing key adds nothing. Look the key up first.
3. **Reading a node after removing it.** `items.pop_back(); where.erase(items.back().first);` erases the key of the **wrong** node. If `items` becomes empty, it is undefined behavior (anything can happen, such as a crash or a wrong value). Erase from the map first, then pop.
4. **Wrong pointer order.** If you write `head.next = node` first, you lose the old first node. Set the new node's pointers, then `head.next->prev`, then `head.next`.
5. **Storing positions in a `vector` or `deque`.** An index or an iterator saved in the map goes wrong when elements shift. Use node pointers or `list` iterators.
6. **LFU: evicting after the insert.** The new key has count 1. If every other count is higher, you remove the key you just added. Evict first.
7. **LFU: forgetting `minCount = 1`** after inserting a new key. The next eviction then looks in the wrong list.
8. **Leaving an empty bucket in the all-one structure.** `getMaxKey` may then read from an empty set, which is undefined behavior. Erase a bucket as soon as it is empty.

## Practice list

- [ ] [Design HashMap](https://leetcode.com/problems/design-hashmap/) (LeetCode 706, Easy): build the "find" half yourself, with a list in each bucket.
- [ ] [Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) (LeetCode 933, Easy): old entries leave from the front of a queue.
- [ ] [Design Linked List](https://leetcode.com/problems/design-linked-list/) (LeetCode 707, Medium): practice sentinels and pointer order.
- [ ] [Design Browser History](https://leetcode.com/problems/design-browser-history/) (LeetCode 1472, Medium): move back and forward, and cut off the forward part.
- [ ] [Design Authentication Manager](https://leetcode.com/problems/design-authentication-manager/) (LeetCode 1797, Medium): all tokens live equally long and time only increases, so a list stays in expiry order.
- [ ] [Design Front Middle Back Queue](https://leetcode.com/problems/design-front-middle-back-queue/) (LeetCode 1670, Medium): keep two deques whose sizes differ by at most 1.
- [ ] [Frequency Tracker](https://leetcode.com/problems/frequency-tracker/) (LeetCode 2671, Medium): also count how many keys have each count.
- [ ] [Stock Price Fluctuation](https://leetcode.com/problems/stock-price-fluctuation/) (LeetCode 2034, Medium): values jump anywhere, so compare an ordered set with this chapter's lists.
- [ ] [Design Most Recently Used Queue](https://leetcode.com/problems/design-most-recently-used-queue/) (LeetCode 1756, Medium, Premium): move the k-th element to the end. The hard part is finding it.

## Interview questions

<details>
<summary><strong>Q1. Why a doubly linked list? Would a singly linked list work?</strong></summary>

The map takes me straight to a node, and then I must remove it from the middle. To do that I change the node before it. A doubly linked list gives me that node in O(1). With a singly linked list I would have to walk to it, unless the map stored the node **before** each key's node. Then every change must also repair the neighbor's map entry.

</details>

<details>
<summary><strong>Q2. Why not store a timestamp for each key and use a heap or an ordered map?</strong></summary>

That works, but every use changes a timestamp, so an ordered map costs O(log n) per call. A normal heap cannot update an entry in the middle, so old entries pile up and must be skipped later. A list is enough because a used key always goes to the same place, the front.

</details>

<details>
<summary><strong>Q3. In LFU, why is it enough to keep one variable for the smallest count?</strong></summary>

A count only grows by 1. If the list for the smallest count becomes empty because I used its last key, that key is now one level up, so the minimum rises by exactly 1. An eviction happens only when I insert a new key into a full cache, and right after that insert the minimum is 1. Deleting any key can leave the variable wrong for a while, but it also frees a slot, so a new insert resets it before the next eviction. If I had to evict several keys in a row, such as when the capacity shrinks, I would link the count lists to each other.

</details>

<details>
<summary><strong>Q4. Is your cache really O(1)?</strong></summary>

It is O(1) on average. The list operations are constant, but the hash map can degrade to O(n) in the worst case when many keys collide. If I needed a guarantee, I could use `std::map` for the lookup and accept O(log n).

</details>

<details>
<summary><strong>Q5. When would you choose LFU over LRU?</strong></summary>

LFU fits when some keys stay popular for a long time. A long scan over new keys, each used once, can push out at most one key that has two or more uses, because after that the new keys evict each other. LRU fits when popularity changes quickly, and it is simpler. Plain LFU can keep a key that was popular long ago, so a common fix is **aging**: reduce all counts from time to time.

</details>

<details>
<summary><strong>Q6. How would you add an expiry time to each entry?</strong></summary>

Store the expiry time in the node. In `get`, if the time has passed, remove the entry and report a miss. That alone leaves dead entries taking up space until someone asks for them. To remove them earlier, I would keep a second ordering by expiry, such as a min-heap. If all entries live equally long, a second linked list in expiry order is enough.

</details>
