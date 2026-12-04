# Hash Tables From Zero

> **Level:** Beginner · **Priority:** T1 · **Time:** 240 min · **Read first:** [Strings from zero](02-strings-from-zero.md) · **Next:** [Hashing patterns](04-hashing-patterns.md)

A hash table stores items so that you can add an item, find it and delete it in O(1) time on average. Interviewers expect you to use it without thinking, and to explain how it works inside. This chapter builds one from zero, twice.

## Quick revision

- A **hash table** stores **keys** (and often a **value** for each key) in an array. A **hash function** turns a key into an array index.
- Each array position is called a **bucket** or a **slot**. A **collision** means two different keys get the same index.
- **Separate chaining:** each bucket holds a list of the keys that landed there.
- **Open addressing:** each slot holds at most one key. After a collision you try other slots in a fixed order, called the **probe sequence**.
- **Linear probing** tries the next slot. **Quadratic probing** takes growing jumps. **Double hashing** uses a second hash to choose the jump size.
- In open addressing, a deleted slot gets a **tombstone** mark. It must not become empty, or later searches stop too early.
- **Load factor** = stored keys / number of buckets. When it gets too high, make a bigger array and insert every key again (**rehashing**).
- Insert, find and erase are **O(1) on average** and **O(n) in the worst case**, when many keys collide. A string key of length L adds O(L) for hashing and comparing.
- `unordered_map` and `unordered_set` are hash tables. `map` and `set` are balanced search trees: O(log n), but sorted.
- `m[key]` **inserts** the key if it is missing. Use `find` or `count` to only look.
- `std::hash` has no version for `pair` or `vector<int>`. Write your own, or pack the data into one integer or string.
- Against inputs designed to collide, mix the key with a random seed.
- A good key is equal for two items **exactly when** you want to treat them as the same.
- Small key range, such as 26 letters: skip hashing and use a plain array.

## How to recognize it

For a data structure, recognition means asking which operations must be fast. Ask these four questions. If all four answers are yes, use a hash table.

1. Do you need to find, add or delete things by an **exact** value, again and again?
2. Can you ignore the order of the keys? (You never ask for the smallest key or the next larger key.)
3. Can you build a key so that two things that should match give exactly the same key?
4. Is O(1) **on average** good enough, and may you use extra memory for the keys?

| Words in the problem | What they tell you |
|---|---|
| "duplicate", "seen before", "distinct" | A set of the values you have passed |
| "how many times", "frequency", "most common" | A map from value to count |
| "two numbers that add up to", "pair with difference k" | For each item, look up the partner it needs |
| "index of the earlier", "within distance k" | A map from value to index |
| "group those that are the same after ..." | A map from a shared key to a list |
| "design a data structure", "average O(1)" | A hash table, sometimes joined with an array or a linked list |
| "without using any built-in hash table libraries" | Build chaining or open addressing yourself |
| values up to 10^9, but only about 10^5 of them | An array indexed by value is too big, so hash |
| "visited positions", "the state repeats" | A set of states, with the whole state packed into the key |
| "subarray sum equals k" | A map of earlier [prefix sums](../05-core-patterns/06-prefix-sums.md) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "smallest key at least x", "keys between a and b" | [Ordered set patterns](../05-core-patterns/19-ordered-set-patterns.md) or a [binary search tree](../07-trees/06-bst-from-zero.md) | Hashing destroys order. You would have to scan every key. |
| Take the minimum or maximum again and again | [Heap](../07-trees/11-heap-from-zero.md) | A hash table cannot tell you which key is largest. |
| "words that start with ..." | [Trie](../07-trees/13-trie.md) | A hash table matches whole keys only. |
| Keys are small integers, or lowercase letters | A plain [array](01-arrays-from-zero.md) | The key is already an index. No hashing and no collisions. |
| Values from 1 to n, and O(1) extra space | [Cyclic sort and index as hash](../05-core-patterns/10-cyclic-sort.md) | The input array itself can serve as the table. |
| Sorted array, find a pair, O(1) space | [Two pointers from both ends](../05-core-patterns/01-two-pointers-opposite-ends.md) | The order already tells you which way to move. |
| Compare many substrings of one long string | [Rolling hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) | Building each substring as a key costs its length every time. |
| "yes or no" membership in very little memory, small error allowed | [Probabilistic data structures](../12-advanced-data-structures/11-probabilistic-data-structures.md) | A hash table must store every key. |

## 1. The idea in plain English

Think of a post room with 7 mailboxes, numbered 0 to 6. The rule is: a letter for house number `h` goes into box `h % 7`. (`%` is the remainder after division.) To find a letter, you compute the box number and look only in that box.

Add the houses 15, 22 and 10.

```text
15 % 7 = 1
22 % 7 = 1      same box as 15: a collision
10 % 7 = 3

box:       0     1        2     3     4     5     6
content:         15, 22         10
```

- Find 22: go to box 1. Check 15 (no), then 22 (yes).
- Find 8: 8 % 7 = 1. Check 15 and 22. Neither is 8, so 8 is not stored.
- Find 12: 12 % 7 = 5. Box 5 is empty, so you are done at once.

You never looked at box 3 while searching in box 1. That is the whole point: one calculation removes almost all keys from the search.

The words you need:

| Word | Meaning | In the example |
|---|---|---|
| Key | The thing you search by | The house number |
| Value | Data stored next to a key | The letter |
| Hash function | Turns a key into a bucket index | `h % 7` |
| Bucket | One position of the array | A mailbox |
| Collision | Two different keys with the same index | 15 and 22 |
| Hash set / hash map | A table of keys only / of keys with values | Which houses have mail / the mail of each house |

## 2. Direct-address tables

**What it is:** an array where the key itself is the index. There is no hash function and there are no collisions.

**Tiny example:** count the digits in `[3, 1, 3]` with an array of 10 counters.

```text
digit:   0  1  2  3  4  5  6  7  8  9
count:   0  1  0  2  0  0  0  0  0  0
```

**When it applies:** keys are small non-negative integers, or can be shifted to be. Letters use `c - 'a'`. Values from -1000 to 1000 use `value + 1000`.

Every operation is O(1) in the **worst** case. The cost is memory: you pay for every possible key, even the unused ones. For phone numbers with 10 digits you would need 10^10 positions. A hash table fixes this: its size follows the number of keys you **store**, not the number of keys that **could exist**.

## 3. What a hash function does

A hash function does two jobs.

1. **Turn any key into a big integer.** This integer is the **hash code**.
2. **Squeeze it into the range `0` to `m - 1`**, where `m` is the number of buckets. The simplest way is `code % m`.

### A hand example with a string

First try: add the character codes. For `"cat"` that is 99 + 97 + 116 = 312. For `"act"` it is also 312. Every rearrangement of the same letters collides. This is a poor hash function.

Better: make the position matter. Start at 0. For each character, compute `h = h * 31 + code`.

| String | after 1st letter | after 2nd letter | after 3rd letter | `h % 7` |
|---|---|---|---|---|
| `"cat"` | 99 | 99 * 31 + 97 = 3166 | 3166 * 31 + 116 = 98262 | 3 |
| `"act"` | 97 | 97 * 31 + 99 = 3106 | 3106 * 31 + 116 = 96402 | 5 |

Now the two words go to different buckets. For long strings `h` grows past the integer limit. Use an `unsigned` type, because unsigned numbers wrap around safely. Overflow of a signed type is undefined behaviour: C++ makes no promise about what happens.

### What makes a hash function good

| Property | Why |
|---|---|
| The same key always gives the same result (during one run) | Otherwise you cannot find what you stored |
| Equal keys give equal results | The table looks in one bucket only. The reverse is not required: different keys **may** collide |
| It spreads real inputs evenly | Short buckets mean fast operations |
| It is fast | It runs on every operation |

### The classic hash function families

These come from textbooks. Know the names and one example of each.

| Family | Rule | Tiny example | When it applies |
|---|---|---|---|
| **Division** | `key % m` | 1234 % 101 = 22 | The default. Choose a prime `m`, so that patterns in the keys (such as "all even") do not leave buckets unused |
| **Multiplication** | Multiply by a constant A between 0 and 1, keep the fraction part, multiply by `m`, round down | key 123, A = 0.6180339887, m = 100: product 76.018..., fraction 0.018..., bucket 1 | `m` can be anything, often a power of two |
| **Mid-square** | Square the key and take the middle digits | 57 * 57 = 3249, middle digits 24 | Mostly teaching and history. All digits of the key usually affect the middle digits |
| **Folding** | Cut the key into groups of digits and add the groups | 123456789: 123 + 456 + 789 = 1368, keep the last 3 digits: 368 | Very long numeric keys, such as account numbers |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// All keys here are zero or positive.
int divisionHash(int key, int m) { return key % m; }

int multiplicationHash(int key, int m) {
    double product = key * 0.6180339887;
    double fraction = product - floor(product);  // always in [0, 1)
    return (int)(m * fraction);
}

// For a two-digit key whose square has four digits (32 to 99): the two middle digits.
int midSquareHash(int key) { return (key * key / 10) % 100; }

int foldingHash(long long key) {
    long long sum = 0;
    for (; key > 0; key /= 1000) sum += key % 1000;  // one group of three digits
    return (int)(sum % 1000);
}

int stringHash(const string& text, int m) {
    unsigned long long h = 0;
    for (unsigned char c : text) h = h * 31 + c;  // unsigned: wrapping around is allowed
    return (int)(h % m);
}

int main() {
    assert(divisionHash(1234, 101) == 22);
    assert(multiplicationHash(123, 100) == 1);
    assert(midSquareHash(57) == 24);
    assert(foldingHash(123456789) == 368);
    assert(foldingHash(0) == 0);
    assert(stringHash("cat", 7) == 3);
    assert(stringHash("act", 7) == 5);
    assert(stringHash("", 7) == 0);
    cout << "All tests passed\n";
}
```

## 4. Buckets and collisions

Can a clever hash function avoid all collisions? Not in general. If there are more possible keys than buckets, two keys must share a bucket. (This is the **pigeonhole principle**: 8 pigeons in 7 holes means some hole has 2.)

Collisions also come early. With 365 buckets and only 23 random keys, the chance of at least one collision is already more than one half. This is the **birthday paradox**. So every hash table needs a plan for collisions. There are two main plans. Here they are with the keys 15, 22, 10 and `key % 7`.

```text
Separate chaining                 Open addressing (linear probing)

bucket 0: -                       slot:  0   1   2   3   4   5   6
bucket 1: 15 -> 22                key:   .   15  22  10  .   .   .
bucket 2: -
bucket 3: 10                      22 wanted slot 1. It was taken,
...                               so 22 moved on to slot 2.
```

| | Separate chaining | Open addressing |
|---|---|---|
| Where a colliding key goes | Into the list of its bucket | Into another slot of the same array |
| Can hold more keys than buckets | Yes | No |
| Deleting | Remove from the list | Needs tombstones |
| Memory | Extra pointers and separate nodes | One flat array, but part of it must stay empty |
| Speed in practice | Following pointers jumps around memory | Neighbor slots are close together in memory, which processors like |
| When nearly full | Gets slower gently | Gets slower very sharply |

## 5. Separate chaining, built from zero

Our map stores `int` keys and `int` values. The array holds one pointer per bucket, and each pointer starts a [singly linked list](../03-linked-lists-stacks-queues/01-singly-linked-list.md).

| Operation | Steps |
|---|---|
| `put(key, value)` | Find the bucket. If the key is in the list, change its value. Otherwise add a node at the front. Grow if needed |
| `get(key)` | Find the bucket and walk its list |
| `remove(key)` | Walk the list, remembering the previous node. Link around the node and delete it |
| rehash | Make a bigger array and move every node to its new bucket |

Our rule for growing: after an insert, if the table holds more than 3 keys for every 4 buckets, double the number of buckets.

### The state after each operation

The table starts with 4 buckets, so the bucket is `key % 4`. Only non-empty buckets are shown, as `bucket: keys`.

```text
put(5, 50)          1: 5
put(9, 90)          1: 9 5               collision, new node goes to the front
put(2, 20)          1: 9 5     2: 2
put(9, 91)          1: 9 5     2: 2      9 exists: only its value changes
get(5)     -> 50    walks 9, then 5
remove(9)  -> true  1: 5       2: 2
remove(7)  -> false 1: 5       2: 2      bucket 3 is empty
put(13, 130)        1: 13 5    2: 2      3 keys, 4 buckets: still allowed
put(6, 60)          1: 13 5    2: 6 2    4 keys, 4 buckets: too full, so rehash
after rehash        2: 2       5: 5 13   6: 6        now 8 buckets, key % 8
```

Look at the rehash. You cannot copy bucket 1 into the new bucket 1. The index depends on the number of buckets, so every key must be hashed again.

### The code

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ChainingMap {
    struct Node {
        int key;
        int value;
        Node* next;
    };
    vector<Node*> heads;  // heads[i] is the first node of bucket i
    int count = 0;

    static int indexOf(int key, int buckets) {
        // The cast makes negative keys safe: -1 % 4 is -1 in C++, not a valid index.
        return (int)((unsigned)key % (unsigned)buckets);
    }
    Node* findNode(int key) const {
        for (Node* node = heads[indexOf(key, capacity())]; node; node = node->next)
            if (node->key == key) return node;
        return nullptr;
    }
    void rehash(int newCapacity) {
        vector<Node*> bigger(newCapacity, nullptr);
        for (Node* node : heads) {
            while (node) {
                Node* next = node->next;  // save it before we overwrite node->next
                int i = indexOf(node->key, newCapacity);
                node->next = bigger[i];
                bigger[i] = node;
                node = next;
            }
        }
        heads.swap(bigger);
    }

public:
    explicit ChainingMap(int buckets = 4) : heads(max(buckets, 1), nullptr) {}
    ChainingMap(const ChainingMap&) = delete;  // a plain copy would delete nodes twice
    ChainingMap& operator=(const ChainingMap&) = delete;
    ~ChainingMap() {
        for (Node* node : heads) {
            while (node) {
                Node* next = node->next;
                delete node;
                node = next;
            }
        }
    }

    void put(int key, int value) {
        if (Node* found = findNode(key)) {
            found->value = value;
            return;
        }
        int i = indexOf(key, capacity());
        heads[i] = new Node{key, value, heads[i]};
        ++count;
        if (count * 4LL > capacity() * 3LL) rehash(capacity() * 2);
    }
    optional<int> get(int key) const {  // empty when the key is missing
        if (Node* found = findNode(key)) return found->value;
        return nullopt;
    }
    bool contains(int key) const { return findNode(key) != nullptr; }
    bool remove(int key) {
        int i = indexOf(key, capacity());
        Node* previous = nullptr;
        for (Node* node = heads[i]; node; previous = node, node = node->next) {
            if (node->key != key) continue;
            if (previous) previous->next = node->next;
            else heads[i] = node->next;  // we are removing the first node
            delete node;
            --count;
            return true;
        }
        return false;
    }
    int size() const { return count; }
    bool empty() const { return count == 0; }
    int capacity() const { return (int)heads.size(); }
    string bucket(int i) const {  // keys of bucket i, for tests and printing
        string text;
        for (Node* node = heads[i]; node; node = node->next)
            text += (text.empty() ? "" : " ") + to_string(node->key);
        return text;
    }
};

int main() {
    ChainingMap table;
    assert(table.empty() && !table.get(5) && !table.remove(5));
    table.put(5, 50);
    table.put(9, 90);
    assert(table.bucket(1) == "9 5");
    table.put(2, 20);
    table.put(9, 91);
    assert(table.size() == 3 && table.get(9) == 91 && table.get(5) == 50);
    assert(table.remove(9) && !table.remove(7));
    assert(table.bucket(1) == "5" && !table.contains(9));
    table.put(13, 130);
    assert(table.capacity() == 4 && table.bucket(1) == "13 5");
    table.put(6, 60);  // fourth key: rehash
    assert(table.capacity() == 8 && table.size() == 4);
    assert(table.bucket(2) == "2" && table.bucket(5) == "5 13" && table.bucket(6) == "6");

    // Random test against std::map, with negative keys too.
    ChainingMap mine(1);
    map<int, int> model;
    mt19937 rng(1);
    for (int step = 0; step < 5000; step++) {
        int key = (int)(rng() % 101) - 50;
        int action = rng() % 3;
        if (action == 0) {
            mine.put(key, step);
            model[key] = step;
        } else if (action == 1) {
            assert(mine.remove(key) == (model.erase(key) == 1));
        } else {
            auto it = model.find(key);
            assert(mine.get(key) == (it == model.end() ? nullopt : optional<int>(it->second)));
        }
        assert(mine.size() == (int)model.size());
        assert(mine.size() * 4 <= mine.capacity() * 3);  // the load limit holds
    }
    cout << "All tests passed\n";
}
```

**Cost:** each operation walks one list. With a good hash function and a limited load factor, the list is short, so the cost is O(1) on average. A `put` that rehashes is slow, so for `put` this is also an amortized cost (section 7). In the worst case all keys are in one list, which is O(n). Space is O(n + m) for n keys and m buckets.

## 6. Open addressing

Here there are no lists. Every key lives in the array itself. Think of a car park where your ticket names a space. If that space is taken, you follow a fixed rule to find another one.

### 6.1 Linear probing

The rule: if the slot is taken, try the next one. Wrap around at the end. The `i`-th try (starting at `i = 0`) is `(home + i) % m`, where `home = key % m`.

With `m = 8`, insert 3, 11, 19 and 4. The first three all have home 3.

```text
slot:           0  1  2  3  4   5   6  7
put(3)          .  .  .  3  .   .   .  .
put(11)         .  .  .  3  11  .   .  .      3 is taken
put(19)         .  .  .  3  11  19  .  .      3 and 4 are taken
put(4)          .  .  .  3  11  19  4  .      slot 4 holds 11, whose home is 3
```

A search follows the **same path**. It stops when it finds the key, or when it reaches an empty slot. An empty slot proves the key is absent: an insert would have used that slot.

Long runs of full slots are called **clusters**. A key that lands anywhere in a cluster must walk to its end, and then makes it longer. This is **primary clustering**.

### 6.2 Deletion needs tombstones

Remove 11 and simply mark slot 4 empty:

```text
slot:  0  1  2  3  4  5   6  7
       .  .  .  3  .  19  4  .
```

Now search for 19. Its home is slot 3 (it holds 3). Next is slot 4, which is empty, so the search stops and says "not found". **That is wrong.** 19 is in slot 5.

The fix is a third state. A **tombstone** (shown as `x`) means "a key was here".

| Slot state | A search | An insert |
|---|---|---|
| Empty | Stops: the key is absent | May use it |
| Used | Compares the key, and moves on if different | Updates it if the key matches, else moves on |
| Tombstone | Moves on | Remembers the first one, and keeps searching for the key |

An insert must keep searching after a tombstone, because the key may sit further along. If it is nowhere on the path, the new key reuses the first tombstone.

Tombstones still make searches longer. So we count them as occupied. When too many slots are not empty, we **rebuild**: insert the live keys into a clean array.

### 6.3 Quadratic probing and double hashing

Both try to break up clusters. They change only the order of the slots you try.

| Method | The `i`-th try | Idea |
|---|---|---|
| Linear | `(home + i) % m` | Walk one step at a time |
| Quadratic | `(home + i*(i+1)/2) % m` | Offsets 0, 1, 3, 6, 10, ...: the jumps keep growing |
| Double hashing | `(home + i * step) % m` | `step` comes from a **second hash** of the key |

Take `m = 8` and insert 3, 11 and 35, which all have home 3. For double hashing our second hash is `step = (key / 8) | 1`. (`| 1` makes the number odd.) So 11 has step 1, and 35 has step 5.

| Method | Slots tried for 35 | Table after the three inserts, slots 0 to 7 |
|---|---|---|
| Linear | 3, 4, 5 | `. . . 3 11 35 . .` |
| Quadratic | 3, 4, 6 | `. . . 3 11 . 35 .` |
| Double hashing | 3, 0 | `35 . . 3 11 . . .` |

The probe sequence must be able to reach a free slot.

- With `m` a power of two, the offsets `i*(i+1)/2` visit every slot. So does any **odd** step in double hashing.
- Textbooks often use a **prime** `m` instead. There, `(home + i*i) % m` is sure to find a free slot while the table is less than half full. For double hashing they use `step = 1 + key % (m - 1)`, which is never zero.

Quadratic probing still has **secondary clustering**: keys with the same home follow the same path. Double hashing usually gives them different paths, because their `step` values can differ.

### 6.4 The full implementation

One class handles all three methods, because only `slotAt` differs. The capacity is always a power of two. At most half of the slots may be non-empty, so every search meets an empty slot and stops.

When an insert would break that limit, the table rebuilds. It doubles if the live keys (not tombstones), counting the new one, would fill more than a quarter of it. Otherwise it keeps the same size, and the rebuild only removes the tombstones.

```text
Linear probing, capacity 8          x = tombstone

put 3, 11, 19, 4    . . . 3 11 19 4 .
remove(11)          . . . 3 x 19 4 .
contains(19)  true  slot 3, then the tombstone, then found in slot 5
put(19, new value)  . . . 3 x 19 4 .      passes the tombstone and updates slot 5
put(27)             . . . 3 27 19 4 .     reaches empty slot 7, so 27 is new: reuse the tombstone
put(20)             4 slots are non-empty and 20 needs a fifth: rebuild with 16 slots
                    . . . 3 19 4 20 . . . . 27 . . . .
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

enum class Probe { Linear, Quadratic, Double };

class OpenAddressingMap {
    enum class State { Empty, Used, Deleted };
    struct Slot {
        int key = 0;
        int value = 0;
        State state = State::Empty;
    };
    vector<Slot> slots;
    Probe probe;
    int live = 0;      // keys in the table
    int occupied = 0;  // slots that are not Empty: live keys plus tombstones

    // The i-th slot to try for this key.
    int slotAt(int key, int i) const {
        unsigned k = key, m = slots.size();
        unsigned long long offset = i;
        if (probe == Probe::Quadratic) offset = (unsigned long long)i * (i + 1) / 2;
        if (probe == Probe::Double) offset = (unsigned long long)i * ((k / m) | 1u);
        return (int)((k % m + offset) % m);
    }
    int findSlot(int key) const {  // the slot that holds key, or -1
        for (int i = 0; i < capacity(); i++) {
            int s = slotAt(key, i);
            if (slots[s].state == State::Empty) return -1;
            if (slots[s].state == State::Used && slots[s].key == key) return s;
        }
        return -1;
    }
    void rebuild(int newCapacity) {
        vector<Slot> old(newCapacity);
        old.swap(slots);  // slots is now clean, old holds the previous content
        live = occupied = 0;
        for (const Slot& slot : old)
            if (slot.state == State::Used) put(slot.key, slot.value);
    }

public:
    // capacity must be a power of two
    explicit OpenAddressingMap(Probe method = Probe::Linear, int capacity = 8)
        : slots(capacity), probe(method) {}

    void put(int key, int value) {
        int target = -1;  // where a new key will go
        for (int i = 0; i < capacity(); i++) {
            int s = slotAt(key, i);
            if (slots[s].state == State::Used) {
                if (slots[s].key == key) {
                    slots[s].value = value;
                    return;
                }
            } else {
                if (target == -1) target = s;  // first tombstone or empty slot
                if (slots[s].state == State::Empty) break;  // the key is not in the table
            }
        }
        if (slots[target].state == State::Empty) {
            if ((occupied + 1) * 2 > capacity()) {
                rebuild((live + 1) * 4 > capacity() ? capacity() * 2 : capacity());
                put(key, value);
                return;
            }
            ++occupied;  // reusing a tombstone would not change this
        }
        slots[target] = Slot{key, value, State::Used};
        ++live;
    }
    optional<int> get(int key) const {
        int s = findSlot(key);
        if (s == -1) return nullopt;
        return slots[s].value;
    }
    bool contains(int key) const { return findSlot(key) != -1; }
    bool remove(int key) {
        int s = findSlot(key);
        if (s == -1) return false;
        slots[s].state = State::Deleted;
        --live;
        return true;
    }
    int size() const { return live; }
    bool empty() const { return live == 0; }
    int capacity() const { return (int)slots.size(); }
    bool halfFreeAtLeast() const { return occupied * 2 <= capacity(); }
    string picture() const {  // "." empty, "x" tombstone, otherwise the key
        string text;
        for (const Slot& slot : slots) {
            if (!text.empty()) text += ' ';
            if (slot.state == State::Empty) text += '.';
            else if (slot.state == State::Deleted) text += 'x';
            else text += to_string(slot.key);
        }
        return text;
    }
};

int main() {
    OpenAddressingMap table;
    assert(table.empty() && !table.get(3) && !table.remove(3));
    for (int key : {3, 11, 19, 4}) table.put(key, key * 10);
    assert(table.picture() == ". . . 3 11 19 4 .");
    assert(table.remove(11) && !table.remove(11));
    assert(table.picture() == ". . . 3 x 19 4 .");
    assert(table.contains(19));
    table.put(19, 7);  // must not create a second 19 in the tombstone
    assert(table.size() == 3 && table.get(19) == 7);
    assert(table.picture() == ". . . 3 x 19 4 .");
    table.put(27, 270);
    assert(table.picture() == ". . . 3 27 19 4 .");
    table.put(20, 200);
    assert(table.capacity() == 16 && table.size() == 5);
    assert(table.picture() == ". . . 3 19 4 20 . . . . 27 . . . .");

    OpenAddressingMap linear(Probe::Linear), quadratic(Probe::Quadratic), twice(Probe::Double);
    for (int key : {3, 11, 35}) {
        linear.put(key, 0);
        quadratic.put(key, 0);
        twice.put(key, 0);
    }
    assert(linear.picture() == ". . . 3 11 35 . .");
    assert(quadratic.picture() == ". . . 3 11 . 35 .");
    assert(twice.picture() == "35 . . 3 11 . . .");

    // Random test of all three methods against std::map.
    for (Probe method : {Probe::Linear, Probe::Quadratic, Probe::Double}) {
        OpenAddressingMap mine(method, 2);
        map<int, int> model;
        mt19937 rng(7);
        for (int step = 0; step < 4000; step++) {
            int key = (int)(rng() % 81) - 40;
            int action = rng() % 3;
            if (action == 0) {
                mine.put(key, step);
                model[key] = step;
            } else if (action == 1) {
                assert(mine.remove(key) == (model.erase(key) == 1));
            } else {
                assert(mine.contains(key) == (model.count(key) == 1));
            }
            assert(mine.size() == (int)model.size() && mine.halfFreeAtLeast());
        }
        for (const auto& [key, value] : model) assert(mine.get(key) == value);
    }
    cout << "All tests passed\n";
}
```

**Cost:** with a good hash function and the half-full limit, each operation is O(1) on average. For `put` the rebuild cost is also **amortized**: a rare slow call, spread over many fast ones (section 7). In the worst case one operation checks O(n + t) slots for n keys and t tombstones, and one rebuild costs O(m) plus the reinserts. Space is O(m) for m slots.

## 7. Load factor and rehashing

The **load factor** is `alpha = n / m`: stored keys divided by buckets. It measures how full the table is.

- **Chaining:** the average list length is `alpha`. It can be above 1.
- **Open addressing:** `alpha` must stay below 1. Searches get much slower as it comes close to 1.

These are the standard estimates of the average number of slots checked with linear probing. They assume a hash function that behaves like a random one.

| Load factor | Search that finds the key: about `(1 + 1/(1 - alpha)) / 2` | Search that fails: about `(1 + 1/(1 - alpha)^2) / 2` |
|---|---|---|
| 0.5 | 1.5 | 2.5 |
| 0.75 | 2.5 | 8.5 |
| 0.9 | 5.5 | 50.5 |

So each table has a limit. When `alpha` passes it, the table **rehashes**: it makes a bigger array and inserts every key again. With chaining, one rehash costs O(n + m). With open addressing it costs that much on average.

**Why double the size?** Say a chaining table starts with 4 buckets and uses our 3/4 rule. It rehashes when it reaches 4, 7 and 13 keys. Those rehashes move 4 + 7 + 13 = 24 keys during 13 inserts. The rehashes get rarer as fast as they get more expensive, so the total stays proportional to n. The resizing is **amortized** O(1) per insert: a few calls are slow, but the average over many calls is constant. See [amortized analysis](../00-start-here/07-amortized-analysis.md). If you added only 4 buckets each time, the total moving work would be O(n^2).

## 8. Why O(1) on average and O(n) in the worst case

One operation does two things:

1. Compute the hash. For an `int` this is O(1). For a string of length L it is O(L).
2. Check the keys in one bucket (or along one probe path). Each string comparison can also cost O(L).

**Average:** if the hash function spreads keys evenly and rehashing keeps `alpha` below a fixed limit, a bucket holds a constant number of keys on average. So step 2 is O(1).

**Worst:** if all n keys land in the same bucket, step 2 walks all of them.

```text
good spread:   0: k   1: k   2: k k   3: -     4: k      each search checks 1 or 2 keys
all collide:   0: -   1: -   2: -     3: k k k k k       each search checks up to n keys
```

Then inserting n different keys compares 0 + 1 + ... + (n - 1) = n(n - 1)/2 pairs, which is O(n^2). Rehashing does not help if the keys still collide at every size, or if they have exactly the same hash code.

In an interview, say: "O(1) **on average**, O(n) in the worst case."

## 9. `unordered_map` and `map`

C++ gives you both. `unordered_map` is a hash table that behaves like separate chaining. `map` is a balanced [binary search tree](../07-trees/06-bst-from-zero.md).

| | `unordered_map` / `unordered_set` | `map` / `set` |
|---|---|---|
| Find, insert, erase | O(1) average, O(n) worst | O(log n) worst |
| Order when you loop | No useful order | Sorted by key |
| First key `>= x` | Not supported | `lower_bound(x)` |
| A key type needs | A hash and `==` | `<` |
| `pair` or `vector<int>` as key | You must supply a hash | Works at once |

Choose `unordered_map` when you only match exact keys. Choose `map` when you need order, a guaranteed bound, or a quick solution with a `pair` key.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    unordered_map<string, int> stock;
    stock["apple"] = 3;
    stock["pear"] += 2;  // a missing key starts at 0
    assert(stock.size() == 2 && stock.count("kiwi") == 0);

    int kiwis = stock["kiwi"];  // reading with [] INSERTS "kiwi" with value 0
    assert(kiwis == 0 && stock.size() == 3);

    auto it = stock.find("apple");  // find never inserts
    assert(it != stock.end() && it->second == 3);
    assert(stock.erase("apple") == 1 && stock.erase("apple") == 0);

    unordered_set<int> seen;
    assert(seen.insert(4).second);   // true: it was new
    assert(!seen.insert(4).second);  // false: already there

    map<int, string> ordered = {{30, "c"}, {10, "a"}, {20, "b"}};
    assert(ordered.begin()->first == 10);
    assert(ordered.lower_bound(15)->first == 20);

    unordered_map<int, int> big;
    big.reserve(1000);  // room for 1000 keys, so no rehash while filling
    size_t buckets = big.bucket_count();
    for (int i = 0; i < 1000; i++) big[i] = i;
    assert(big.bucket_count() == buckets);
    assert(big.load_factor() <= big.max_load_factor());  // the default maximum is 1.0
    cout << "All tests passed\n";
}
```

A rehash makes all **iterators** (the objects that a loop uses to walk over a container) of an `unordered_map` invalid. So do not insert while you loop over it. Pointers and references to its elements stay valid. For the full list of operations, see [C++ and the STL](../00-start-here/04-cpp-stl-for-problem-solving.md).

## 10. Anti-hash attacks and a custom hash

In GCC's standard library, the hash of an integer is the integer itself. The bucket is that number `% bucket_count()`. Anyone who knows this can work out the bucket count your table will reach, and send keys that are all multiples of it. At that size every key lands in bucket 0, and your O(n) solution can become O(n^2). This happens on contest sites where other users write tests, and to servers that hash user input.

**The fix:** scramble the key together with a **seed**, an extra starting number that changes on every run. The attacker cannot predict the bucket. The function below is called `splitmix64`. You do not need to derive it. It is a short, well-known way to mix the bits of a 64-bit number.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct SafeHash {
    static uint64_t mix(uint64_t x) {  // splitmix64
        x += 0x9e3779b97f4a7c15ULL;
        x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
        x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
        return x ^ (x >> 31);
    }
    size_t operator()(long long key) const {
        // chosen once per run, so a test file cannot be prepared in advance
        static const uint64_t seed = chrono::steady_clock::now().time_since_epoch().count();
        return mix((uint64_t)key + seed);
    }
};

template <class Table>
size_t longestBucket(const Table& table) {
    size_t longest = 0;
    for (size_t b = 0; b < table.bucket_count(); b++) longest = max(longest, table.bucket_size(b));
    return longest;
}

int main() {
    unordered_map<long long, int> plain;
    unordered_map<long long, int, SafeHash> safe;
    plain.reserve(1000);
    safe.reserve(1000);
    long long step = plain.bucket_count();
    for (long long i = 0; i < 1000; i++) {
        plain[i * step] = 1;  // hostile keys: all multiples of the bucket count
        safe[i * step] = 1;
    }
    assert(longestBucket(plain) == 1000);  // true for GCC's library
    assert(longestBucket(safe) < 50);      // spread out
    assert(safe.count(7 * step) == 1 && safe.count(1) == 0);
    cout << "All tests passed\n";
}
```

A time-based seed is enough for contests. A real server should use a hash designed to resist attackers, such as SipHash with a secret random key. [Advanced hashing](08-advanced-hashing.md) explains universal hashing, the theory behind random hash functions.

## 11. Hashing a pair or a vector

`unordered_set<pair<int, int>>` does not compile, because the standard library has no hash for `pair`. The same is true for `vector<int>`. You have three choices.

| Choice | How | Watch out |
|---|---|---|
| Pack into one integer | Two 32-bit ints fit in one 64-bit int | Only works for small, fixed-size data |
| Turn into a string | `to_string(a) + "," + to_string(b)` | Keep the separator. Without it, (1, 23) and (12, 3) both give `"123"` |
| Write a hash struct | Mix the parts one after another | The order of the parts must affect the result |

A tempting hash is `hash(a) ^ hash(b)`. (`^` is XOR.) It is poor. (1, 2) and (2, 1) get the same result, and every pair (a, a) gives 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

uint64_t mix(uint64_t x) {  // splitmix64, as in section 10
    x += 0x9e3779b97f4a7c15ULL;
    x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
    x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
    return x ^ (x >> 31);
}

// Different pairs of ints always give different results, negative values included.
uint64_t pack(int a, int b) { return ((uint64_t)(uint32_t)a << 32) | (uint32_t)b; }

struct PairHash {
    size_t operator()(const pair<int, int>& p) const { return mix(pack(p.first, p.second)); }
};

struct VectorHash {
    size_t operator()(const vector<int>& v) const {
        uint64_t h = v.size();
        for (int x : v) h = mix(h ^ (uint32_t)x);  // each step depends on all earlier parts
        return h;
    }
};

int main() {
    unordered_set<pair<int, int>, PairHash> points;
    points.insert({1, 2});
    points.insert({-1, 2});
    assert(points.count({1, 2}) == 1 && points.count({2, 1}) == 0);

    unordered_map<vector<int>, int, VectorHash> seen;
    seen[{1, 2, 3}]++;
    seen[{1, 2, 3}]++;
    seen[{3, 2, 1}]++;
    seen[{}]++;  // the empty vector is a valid key
    assert(seen.size() == 3 && (seen[{1, 2, 3}] == 2));

    assert(pack(1, 2) != pack(2, 1));
    assert(pack(0, -1) == 4294967295ULL);
    assert(pack(-1, 0) != pack(0, -1));
    cout << "All tests passed\n";
}
```

The equality test still decides who is who. Two different vectors with the same hash only cost some speed. They are never treated as equal. Hashing a vector of length k costs O(k).

## 12. Choosing keys for a hash map

Most of the skill is here. The table is easy. The question is: **what do I use as the key, and what do I store as the value?**

The rule: two items must produce the same key **exactly when** you want to treat them as the same. Check both directions. A key that is too coarse merges things that differ. A key that is too fine separates things that match.

| You want to match | Key | Value |
|---|---|---|
| Equal numbers | The number | Count, or an index |
| A partner for `x` in a target sum | Store each number, look up `target - x` | Index or count |
| Anagrams (words with the same letters in another order) | The sorted word, or its 26 letter counts | List of words |
| A grid cell | `(long long)row * cols + col` | Visited mark, distance |
| Cells on one diagonal | `row - col` (the other direction: `row + col`) | Count or list |
| Points on one line through a fixed point | `(dx, dy)` divided by their gcd (greatest common divisor), with a fixed sign | Count |
| Strings with the same shape (`egg`, `add`) | Position of each letter's first use: `0,1,1` | Count |
| A game or search state | **Everything** that affects the future, packed together | Best result |

- Prefer exact integers to `double` keys. Two ways of computing the same slope may differ in the last digit.
- Do not build a key that is longer than needed. Making and hashing it costs time on every operation.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// (dx, dy) must not be (0, 0). Opposite arrows lie on the same line, so they share a key.
pair<int, int> lineDirection(int dx, int dy) {
    int g = gcd(dx, dy);  // never negative
    dx /= g;
    dy /= g;
    if (dx < 0 || (dx == 0 && dy < 0)) {
        dx = -dx;
        dy = -dy;
    }
    return {dx, dy};
}

string letterCounts(const string& word) {  // lowercase letters only
    int count[26] = {};
    for (char c : word) count[c - 'a']++;
    string key;
    for (int n : count) key += to_string(n) + ".";  // "." keeps 1,11 apart from 11,1
    return key;
}

int main() {
    assert(lineDirection(2, 4) == make_pair(1, 2));
    assert(lineDirection(-3, -6) == make_pair(1, 2));
    assert(lineDirection(0, -5) == make_pair(0, 1));
    assert(lineDirection(2, -4) != lineDirection(2, 4));
    assert(letterCounts("listen") == letterCounts("silent"));
    assert(letterCounts("aab") != letterCounts("abb"));
    cout << "All tests passed\n";
}
```

[Hashing patterns](04-hashing-patterns.md) practises these choices on real problems.

## 13. Cuckoo hashing in short

**What it is:** two tables and two hash functions. Each key lives in one of exactly two places: `T1[h1(key)]` or `T2[h2(key)]`. A new key takes its place in T1. If someone is there, that key is pushed out and moves to its place in the other table. This repeats until a key finds an empty slot. (A cuckoo chick pushes other eggs out of the nest.)

**Tiny example:** size 5, `h1(k) = k % 5`, `h2(k) = (k / 5) % 5`.

```text
insert 12:  T1[2] = 12
insert 7:   T1[2] = 7, pushes out 12, so T2[h2(12) = 2] = 12
insert 22:  T1[2] = 22, pushes out 7, so T2[h2(7) = 1] = 7
find 12:    look at T1[2] (22) and T2[2] (12): found
```

**When it applies:** reads must be fast even in the worst case. A search or delete checks two slots, so it is O(1) **worst case**. Insert is O(1) on average over random hash functions, if the tables stay less than half full. Pushing can go in a circle: 12, 37 and 62 all have the same two places, and three keys cannot fit in two slots. So you limit the number of pushes. At the limit, you pick new hash functions and rebuild. [Advanced hashing](08-advanced-hashing.md) implements it in full.

## 14. Solved problems

### P1. Design HashSet ([LeetCode 705](https://leetcode.com/problems/design-hashset/), Easy)

**Problem:** Build a set of integers with `add`, `remove` and `contains`, without a built-in hash table. Keys are from 0 to 10^6, and there are at most 10^4 calls.

**Example:** `add(5)`, `add(10012)`, `add(5)`, `contains(10012)` is `true`, `remove(5)`, `contains(5)` is `false`. The second `add(5)` changes nothing, because a set keeps one copy.

**Pattern:** Data structure implementation

**How to recognize it:** "Design" and "without built-in hash table libraries" mean the interviewer wants to see buckets and a collision plan.

**Brute force:** Keep one unsorted vector and scan it. Each call is O(n).

**Key idea:** Split the keys into many small vectors, and scan only one of them. This is separate chaining. With 10007 buckets (a prime) and at most 10^4 stored keys, there is less than one key per bucket on average. So no resizing is needed.

**Dry run:** 5 % 10007 = 5 and 10012 % 10007 = 5, so the two keys collide.

| Call | Bucket 5 afterwards | Result |
|---|---|---|
| `add(5)` | `[5]` | |
| `add(10012)` | `[5, 10012]` | |
| `add(5)` | `[5, 10012]` | already there |
| `contains(10012)` | `[5, 10012]` | `true` |
| `remove(5)` | `[10012]` | the last key moves into the hole |
| `contains(5)` | `[10012]` | `false` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MyHashSet {
    static constexpr int kBuckets = 10007;  // a prime just above the 10^4 call limit
    vector<vector<int>> buckets;

    vector<int>& chainOf(int key) { return buckets[key % kBuckets]; }  // key is never negative

public:
    MyHashSet() : buckets(kBuckets) {}

    void add(int key) {
        if (!contains(key)) chainOf(key).push_back(key);
    }

    void remove(int key) {
        vector<int>& chain = chainOf(key);
        auto it = find(chain.begin(), chain.end(), key);
        if (it == chain.end()) return;
        *it = chain.back();  // order inside a bucket does not matter, so avoid shifting
        chain.pop_back();
    }

    bool contains(int key) {
        vector<int>& chain = chainOf(key);
        return find(chain.begin(), chain.end(), key) != chain.end();
    }
};

int main() {
    MyHashSet numbers;
    numbers.add(5);
    numbers.add(10012);
    numbers.add(5);
    assert(numbers.contains(10012));
    numbers.remove(5);  // one remove is enough: there is only one copy
    assert(!numbers.contains(5) && numbers.contains(10012));

    numbers.remove(777);  // removing a missing key does nothing
    assert(!numbers.contains(0));
    numbers.add(0);
    numbers.add(1000000);
    assert(numbers.contains(0) && numbers.contains(1000000));
    numbers.remove(0);
    assert(!numbers.contains(0) && numbers.contains(1000000));
    cout << "All tests passed\n";
}
```

**Complexity:** Each call is O(1) on average for evenly spread keys, and O(k) in the worst case, where k keys share one bucket. Space is O(B + n) for B buckets and n stored keys.

**Edge cases:** key 0; adding a key twice; removing a missing key.

**Follow-up:** "The keys are at most 10^6. Is there something simpler?" Yes, a direct-address table: `vector<bool>` with 10^6 + 1 entries. Every call is O(1) in the worst case, but memory follows the key range. Say both, then ask which one the interviewer wants. "What if the number of keys is unknown?" Count them and rehash, as in section 5.

### P2. Design HashMap ([LeetCode 706](https://leetcode.com/problems/design-hashmap/), Easy)

**Problem:** Build a map with `put(key, value)`, `get(key)` (return -1 if missing) and `remove(key)`, without a built-in hash table. Keys and values are from 0 to 10^6, and there are at most 10^4 calls.

**Example:** `put(1, 10)`, `put(20012, 20)`, `put(1, 11)`, `remove(1)`, `get(20012)` is `20`, `put(40023, 30)`, `get(1)` is `-1`.

**Pattern:** Data structure implementation

**How to recognize it:** "Design a HashMap" without built-in hash table libraries. `put`, `get` and `remove` all name one exact key, so no order is needed. It is P1 with a value next to each key.

**Brute force:** A vector of (key, value) pairs with a linear scan, O(n) per call.

**Key idea:** P1 used chaining, so here we use open addressing. At most 10^4 calls can fill at most 10^4 slots, tombstones included. With 20011 slots (a prime), an empty slot always exists, so searches stop and no rebuild is needed. Keys are never negative, so -1 can mean empty and -2 can mean deleted.

**Dry run:** 1, 20012 and 40023 all have home slot 1, because 20012 = 20011 + 1 and 40023 = 2 * 20011 + 1.

| Call | Slots checked | Slots 1, 2, 3 afterwards | Result |
|---|---|---|---|
| `put(1, 10)` | 1 | `1, empty, empty` | |
| `put(20012, 20)` | 1, 2 | `1, 20012, empty` | |
| `put(1, 11)` | 1 | `1, 20012, empty` | value of 1 becomes 11 |
| `remove(1)` | 1 | `deleted, 20012, empty` | |
| `get(20012)` | 1, 2 | `deleted, 20012, empty` | 20 |
| `put(40023, 30)` | 1, 2, 3 | `40023, 20012, empty` | reuses slot 1 |
| `get(1)` | 1, 2, 3 | `40023, 20012, empty` | -1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MyHashMap {
    static constexpr int kSlots = 20011;  // prime, about twice the 10^4 call limit
    static constexpr int kEmpty = -1;     // real keys are never negative
    static constexpr int kDeleted = -2;
    vector<int> keys, values;

    int findSlot(int key) const {  // the slot that holds key, or -1
        for (int s = key % kSlots; keys[s] != kEmpty; s = (s + 1) % kSlots)
            if (keys[s] == key) return s;
        return -1;
    }

public:
    MyHashMap() : keys(kSlots, kEmpty), values(kSlots, 0) {}

    void put(int key, int value) {
        int s = key % kSlots, firstDeleted = -1;
        for (; keys[s] != kEmpty && keys[s] != key; s = (s + 1) % kSlots)
            if (keys[s] == kDeleted && firstDeleted == -1) firstDeleted = s;
        // The key is new, so an earlier tombstone is a better home than this empty slot.
        if (keys[s] == kEmpty && firstDeleted != -1) s = firstDeleted;
        keys[s] = key;
        values[s] = value;
    }

    int get(int key) {
        int s = findSlot(key);
        return s == -1 ? -1 : values[s];
    }

    void remove(int key) {
        int s = findSlot(key);
        if (s != -1) keys[s] = kDeleted;  // not kEmpty: later keys on this path must stay reachable
    }
};

int main() {
    MyHashMap table;
    table.put(1, 10);
    table.put(20012, 20);
    table.put(1, 11);
    assert(table.get(1) == 11);
    table.remove(1);
    assert(table.get(20012) == 20);  // the search passes the tombstone
    table.put(40023, 30);
    assert(table.get(40023) == 30 && table.get(1) == -1);
    table.put(20012, 0);  // update, and 0 is a valid value
    assert(table.get(20012) == 0);
    table.remove(999);
    assert(table.get(999) == -1);
    table.put(1, 5);  // add a removed key again
    assert(table.get(1) == 5 && table.get(40023) == 30);

    // Random test with many colliding keys, staying within 10^4 calls.
    MyHashMap mine;
    map<int, int> model;
    mt19937 rng(3);
    for (int step = 0; step < 10000; step++) {
        int key = (int)(rng() % 30) * 20011 + (int)(rng() % 3);
        int action = rng() % 3;
        if (action == 0) {
            mine.put(key, step);
            model[key] = step;
        } else if (action == 1) {
            mine.remove(key);
            model.erase(key);
        } else {
            assert(mine.get(key) == (model.count(key) ? model[key] : -1));
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** Each call is O(1) on average for evenly spread keys, because at least half of the slots stay empty. It is O(c) in the worst case after c calls. Space is O(S) for S slots.

**Edge cases:** updating a key; a stored value of 0; removing and adding the same key again.

**Follow-up:** "Remove the limit on calls." Keep counts of live keys and tombstones, and rebuild when too many slots are non-empty, as in section 6.4.

## Common pitfalls

1. **Emptying a deleted slot in open addressing.** Searches stop there and miss keys further along. Mark a tombstone.
2. **Inserting at the first tombstone at once.** The same key may sit further along the path, and you would store it twice. Finish the search first.
3. **A negative index.** `-7 % 5` is `-2` in C++. Convert to unsigned, or use `((key % m) + m) % m`.
4. **Using `m[key]` to ask "is it there?".** It inserts the key, so `size()` grows. Use `find` or `count`.
5. **Forgetting tombstones in the load factor.** The empty slots can run out, and a probe loop with no step limit never ends.
6. **Weak composite keys.** `a * 1000 + b` collides when `b` can reach 1000 or be negative. Strings without separators merge different data.
7. **Relying on the loop order of `unordered_map`.** It is not sorted, it is not insertion order, and a rehash may change it.
8. **Saying "hash lookup is O(1)".** Say "on average". The worst case is O(n), and a string key of length L adds O(L).

## Practice list

- [ ] [Jewels and Stones](https://leetcode.com/problems/jewels-and-stones/) (LeetCode 771, Easy): put the jewel letters in a set.
- [ ] [Maximum Number of Balloons](https://leetcode.com/problems/maximum-number-of-balloons/) (LeetCode 1189, Easy): count the letters of "balloon", halve the counts of `l` and `o`, then take the smallest.
- [ ] [Unique Number of Occurrences](https://leetcode.com/problems/unique-number-of-occurrences/) (LeetCode 1207, Easy): count the values, then put the counts in a set.
- [ ] [Path Crossing](https://leetcode.com/problems/path-crossing/) (LeetCode 1496, Easy): a set of visited points, packed into one key.
- [ ] [Number of Equivalent Domino Pairs](https://leetcode.com/problems/number-of-equivalent-domino-pairs/) (LeetCode 1128, Easy): make the key with the smaller side first.
- [ ] [Equal Row and Column Pairs](https://leetcode.com/problems/equal-row-and-column-pairs/) (LeetCode 2352, Medium): a whole row is the key.
- [ ] [Number of Boomerangs](https://leetcode.com/problems/number-of-boomerangs/) (LeetCode 447, Medium): for each point, count the others by squared distance.
- [ ] [Minimum Area Rectangle](https://leetcode.com/problems/minimum-area-rectangle/) (LeetCode 939, Medium): a set of points, then try each pair as a diagonal.

## Interview questions

<details>
<summary><strong>Q1. How does a hash table find a key in O(1)?</strong></summary>

A hash function turns the key into an array index, so I only check the keys in that one bucket. The table rehashes to keep the load factor below a limit. With a hash that spreads keys well, a bucket then holds a constant number of keys on average. If everything collides, an operation becomes O(n).

</details>

<details>
<summary><strong>Q2. Compare chaining and open addressing.</strong></summary>

Chaining keeps a list per bucket, so deletion is easy and the load factor may pass 1. Open addressing keeps everything in one array, which saves pointers and is friendly to the processor cache. It must keep free slots, it needs tombstones, and it slows down sharply when nearly full.

</details>

<details>
<summary><strong>Q3. Why can you not just empty a slot when you delete in open addressing?</strong></summary>

A search stops at the first empty slot. Another key may have passed this slot when it was inserted, so emptying it would cut that key's path. A tombstone tells searches to continue, and inserts may reuse it. A rebuild cleans the tombstones away.

</details>

<details>
<summary><strong>Q4. Insert sometimes rehashes the whole table. Why is it still O(1)?</strong></summary>

The size doubles each time, so rehashes get rarer as they get more expensive. The total rehashing work for n inserts is O(n), which is O(1) amortized per insert. One single insert can still take O(n). If I know the size in advance, I call `reserve`.

</details>

<details>
<summary><strong>Q5. When would you use map instead of unordered_map?</strong></summary>

When I need keys in sorted order, or the nearest key above or below a value. Also when I need a guaranteed O(log n) bound, for example against hostile input. Follow-up: how else can you defend `unordered_map`? With a custom hash that mixes in a random seed.

</details>
