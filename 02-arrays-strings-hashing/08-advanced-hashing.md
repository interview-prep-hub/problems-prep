# Advanced Hashing

> **Level:** Expert · **Priority:** T3 · **Time:** 150 min · **Read first:** [Hash tables from zero](03-hash-tables-from-zero.md), [Hashing patterns](04-hashing-patterns.md) · **Next:** [Singly linked list](../03-linked-lists-stacks-queues/01-singly-linked-list.md)

This chapter covers hash tables with stronger promises (safety against bad input, fixed lookup steps), and hashing that compares large objects in O(1).

## Quick revision

- For **any one fixed** hash function and a large set of possible keys, someone can pick many keys that collide.
- A **universal family** is a set of hash functions where, for any two different keys, a randomly picked function makes them collide with probability at most `1/m` (`m` = number of slots).
- A classic universal family: `h(x) = ((a*x + b) mod p) mod m`, with a prime `p` larger than every key, random `a` from 1 to `p-1`, and random `b` from 0 to `p-1`.
- **Perfect hashing** (keys never change): two levels, and a bucket with `k` keys gets its own table of `k*k` slots. Lookup is O(1) in the **worst case**, and space is O(n).
- **Cuckoo hashing:** two tables and two hash functions. A key is in one of exactly two slots. Lookup and delete are O(1) worst case. Insert moves other keys out of the way.
- A cuckoo insert can loop forever. Limit the number of moves, then rebuild with new hash functions.
- **Robin Hood hashing:** linear probing where the key that is farther from home gets the slot. Probe lengths become more even.
- **Zobrist hashing:** one random 64-bit number for each (cell, piece) pair. The board fingerprint is the XOR of the numbers of the pieces on it. One change costs O(1).
- XOR of random values compares **sets** (or counts that are odd or even). It cannot compare **multisets**, because two equal values cancel.
- To compare **multisets**, **add** random values. With prefix sums, two ranges compare in O(1).
- Different fingerprints prove "different". Equal fingerprints mean "equal" with very high probability, not certainty.
- On disk, **extendible hashing** uses a directory, and **linear hashing** splits buckets in a fixed order. **Hopscotch hashing** keeps keys near home.

## How to recognize it

### When to use a fingerprint

A **fingerprint** is a short number computed from a large object. A **multiset** is a collection where order does not matter but counts do. **XOR** (`^` in C++) combines two numbers bit by bit: a result bit is 1 where the inputs differ, so `x ^ x = 0`. Ask these four questions. If all four answers are yes, use random fingerprints.

1. Do you compare whole objects (boards, sets, ranges, trees) many times?
2. Do you only need "equal or not", and never "which is smaller" or "where do they differ"?
3. Can a new fingerprint be built cheaply from an old one, for example after one change or from prefix values?
4. Is a very small chance of a wrong "equal" acceptable (or can you verify each match)?

### When to use a special hash table

| Words in the problem or the interview | What they point to |
|---|---|
| "the input is chosen to break your hash table", "worst-case inputs" | A hash function picked at random when the program starts |
| "lookup must take constant time in the worst case" | Cuckoo hashing, or perfect hashing if the keys are fixed |
| "the set of keys never changes after it is built" | Perfect hashing |
| "the table should stay fast when it is nearly full" | Robin Hood or hopscotch hashing |
| "has this board position appeared before?" with single moves | Zobrist hashing |
| "do two ranges contain the same elements in any order?" | Sum of random values, with prefix sums |
| "does every value in the range appear an even number of times?" | XOR of random values, with prefix XOR |
| "an index on disk that grows without rebuilding" | Extendible or linear hashing |

### Not this pattern if

| It looks like this | Use instead | Why |
|---|---|---|
| "Have I seen this value before?", "count each value" | [Hashing patterns](04-hashing-patterns.md) | A normal `unordered_map` is enough. |
| Compare substrings, where **order matters** | [Rolling hash](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) | Sums and XOR of values ignore order. |
| "Every value appears twice except one" | [Bit manipulation](../05-core-patterns/17-bit-manipulation.md) | XOR of the real values already gives the answer. No randomness is needed. |
| "Subarray with sum equal to k" | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | The real sum matters, so you cannot replace values with random ones. |
| "Next larger key", "keys between L and R" | [Ordered sets](../05-core-patterns/19-ordered-set-patterns.md), [B+ trees](../07-trees/10-b-tree-and-b-plus-tree.md) | Hashing destroys the order of keys. |
| Too little memory to store the keys, some false "yes" answers are fine | [Probabilistic data structures](../12-advanced-data-structures/11-probabilistic-data-structures.md) | A Bloom filter stores bits, not keys. |

## 1. The idea in plain English

Think of a wall of lockers. A rule picks each person's locker from their name. If everyone knows the rule, a group can choose names that all point to one locker. Its queue gets very long. A **random rule** stops this. Giving each person **two** possible lockers is **cuckoo hashing**. Arranging a fixed list so that nobody shares is **perfect hashing**.

A fingerprint is a different use of the same tool. Give every item a large random number, and describe a collection by combining the numbers:

```text
random values:  apple = 41   pear = 7   fig = 100   (toy sizes)

{apple, fig}  -> 41 + 100 = 141
{fig, apple}  -> 100 + 41 = 141     same items, same number
{apple, pear} -> 41 + 7   = 48      different number, so different items
```

With random 64-bit numbers, different collections almost never get the same total.

## 2. Universal hashing: why a random function defeats attacks

**The problem with a fixed function.** Say a table has `m = 10` slots and `h(x) = x % 10`. The keys `10, 20, 30, 40` all land in slot 0. This is true for **every** fixed function: if there are more than `m * (n - 1)` possible keys, some slot receives at least `n` of them. An attacker who knows the function can send exactly those keys. Then a table with **chaining** (each slot holds a list of its keys) needs O(n) per operation, and O(n^2) for `n` inserts.

**The fix.** Keep a whole set of functions, and pick one at random when the program starts. The attacker may know the set, but not your pick.

**Definition.** A set of hash functions is **universal** if, for every two different keys `x` and `y`, a randomly picked function gives `h(x) = h(y)` with probability at most `1/m`.

**What this gives you.** Store `n` keys in a table with chaining, and look up a key `x`. Each other stored key shares the slot of `x` with probability at most `1/m`. So the **expected** number of such keys is at most `n/m`. With `m >= n`, that is at most 1. The word "expected" means an average over your random pick. It holds for **every** input, as long as the input was chosen without knowing your pick.

**A universal family.** For whole-number keys (0 or more), choose a prime `p` larger than every key. Pick `a` from `1..p-1` and `b` from `0..p-1`:

```text
h(x) = ((a*x + b) mod p) mod m
```

**Check it by hand** with `p = 5`, `m = 2`, and the keys `x = 1`, `y = 3`. Let `r = (a*1 + b) mod 5` and `s = (a*3 + b) mod 5`. There are `4 * 5 = 20` choices of `(a, b)`. They produce each ordered pair `(r, s)` with `r != s` exactly once. The two keys collide when `r` and `s` are both even (`0, 2, 4`: 6 pairs) or both odd (`1, 3`: 2 pairs). That is `8/20 = 0.4`, which is at most `1/2`.

**Why it works in general.**

1. Since `p` is prime and `x != y`, the pair `(a, b)` and the pair `(r, s)` with `r != s` match one to one. You can always solve back for `a` and `b`. So `(r, s)` is a random pair of two different values.
2. The keys collide when `r` and `s` leave the same remainder modulo `m`. For a fixed `r`, at most `ceil(p/m) - 1 <= (p-1)/m` other values `s` do that.
3. There are `p - 1` possible values of `s`. So the probability is at most `1/m`.

For a seeded hash to plug into `unordered_map`, see [Hash tables from zero](03-hash-tables-from-zero.md).

> The `n/m` promise above is for chaining. Linear probing and cuckoo hashing need stronger functions than plain universal ones to get their guarantees.

## 3. Perfect hashing: two levels

If the set of keys **never changes**, you can build a table with no collisions at all. This design is called **FKS hashing**, after its three authors.

1. **Level 1:** hash the `n` keys into `n` buckets.
2. **Level 2:** a bucket that received `k` keys gets its own table with `k*k` slots and its own random function. Pick functions until the bucket has no collision.

```text
keys {3, 7, 11, 19, 24}, level 1: x mod 5 (a hand-picked function, to keep it readable)

bucket 0: empty
bucket 1: {11}      table of 1 slot    [11]
bucket 2: {7}       table of 1 slot    [7]
bucket 3: {3}       table of 1 slot    [3]
bucket 4: {19, 24}  table of 4 slots   x mod 4 -> [24, -, -, 19]

lookup 24: bucket 24 mod 5 = 4, slot 24 mod 4 = 0, found. Always two steps.
```

**Why `k*k` slots?** There are `k*(k-1)/2` pairs of keys, and each pair collides with probability at most `1/(k*k)`. So the expected number of colliding pairs is below 1/2. Therefore a random function has no collision with probability above 1/2, and you expect fewer than 2 tries.

**Why is the total space still O(n)?** The sum of all `k*k` is `n` plus twice the number of colliding pairs at level 1. With `n` buckets, the expected number of such pairs is at most `(n-1)/2`. So the expected sum is below `2n`. The chance that it passes `4n` is below 1/2, so you retry level 1 until it fits.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const long long PRIME = 2147483647;  // 2^31 - 1

// h(x) = ((a*x + b) mod PRIME) mod slots, for keys 0 <= x < PRIME.
struct UniversalHash {
    long long a = 1, b = 0, slots = 1;
    static UniversalHash pick(long long slots, mt19937_64& rng) {
        UniversalHash h;
        h.a = 1 + (long long)(rng() % (PRIME - 1));
        h.b = (long long)(rng() % PRIME);
        h.slots = slots;
        return h;
    }
    int operator()(long long x) const {
        return (int)((a * x + b) % PRIME % slots);  // a*x < 2^62, so no overflow
    }
};

class PerfectHashSet {
    UniversalHash top;
    vector<UniversalHash> inner;
    vector<vector<long long>> tables;  // -1 marks an empty slot
public:
    // The keys must be different from each other, and in the range 0 .. PRIME-1.
    PerfectHashSet(const vector<long long>& keys, uint64_t seed) {
        mt19937_64 rng(seed);
        long long n = max<long long>(1, keys.size());
        vector<vector<long long>> buckets;
        long long squares = 0;
        do {  // level 1: retry until all inner tables together fit in 4n slots
            top = UniversalHash::pick(n, rng);
            buckets.assign(n, {});
            for (long long key : keys) buckets[top(key)].push_back(key);
            squares = 0;
            for (const auto& bucket : buckets) {
                long long k = bucket.size();
                squares += k * k;
            }
        } while (squares > 4 * n);
        inner.resize(n);
        tables.resize(n);
        for (int i = 0; i < n; i++) {
            long long k = buckets[i].size();
            bool collided = k > 0;
            while (collided) {  // level 2: retry until no two keys share a slot
                inner[i] = UniversalHash::pick(k * k, rng);
                tables[i].assign(k * k, -1);
                collided = false;
                for (long long key : buckets[i]) {
                    long long& slot = tables[i][inner[i](key)];
                    if (slot != -1) { collided = true; break; }
                    slot = key;
                }
            }
        }
    }
    bool contains(long long key) const {
        if (key < 0 || key >= PRIME) return false;
        int i = top(key);
        return !tables[i].empty() && tables[i][inner[i](key)] == key;
    }
};

// Of all (a, b) for a small prime p, how many make x and y collide?
int collidingFunctions(int p, int m, int x, int y) {
    int count = 0;
    for (int a = 1; a < p; a++)
        for (int b = 0; b < p; b++)
            if ((a * x + b) % p % m == (a * y + b) % p % m) count++;
    return count;
}

int main() {
    assert(collidingFunctions(5, 2, 1, 3) == 8);  // the hand check: 8 of 20
    for (int x = 0; x < 13; x++)
        for (int y = x + 1; y < 13; y++)
            assert(collidingFunctions(13, 4, x, y) * 4 <= 12 * 13);  // at most 1/m of all

    PerfectHashSet small({3, 7, 11, 19, 24}, 1);
    assert(small.contains(24) && small.contains(3));
    assert(!small.contains(8) && !small.contains(-1));

    PerfectHashSet empty({}, 2);
    assert(!empty.contains(0));

    // Multiples of 1000 are terrible keys for x % 1000.
    set<long long> model;
    for (int i = 0; i < 2000; i++) model.insert(1000LL * i);
    PerfectHashSet big(vector<long long>(model.begin(), model.end()), 3);
    mt19937 rng(4);
    for (int i = 0; i < 20000; i++) {
        long long key = (long long)(rng() % 4000) * 500;
        assert(big.contains(key) == (model.count(key) > 0));
    }
    cout << "All tests passed\n";
}
```

**Cost:** O(1) worst-case lookup, O(n) expected build time, O(n) space. **When it applies:** fixed sets, such as the keywords of a language.

## 4. Cuckoo hashing and the insert cycle problem

- There are two tables, `T1` and `T2`, with their own hash functions `h1` and `h2`.
- A key `x` may live only in `T1[h1(x)]` or in `T2[h2(x)]`. So lookup and delete check two slots.
- **Insert** puts `x` into `T1[h1(x)]`. If a key `y` was there, `y` moves to its slot in `T2`. If a key `z` was there, `z` moves to its slot in `T1`, and so on until a key lands in an empty slot.

**The insert cycle problem.** Take `h1(k) = k mod 5` and `h2(k) = (k / 5) mod 5` (integer division). The keys `50`, `75` and `100` all get `h1 = 0` and `h2 = 0`. That is three keys for two slots, so the moves never end.

You can see when this happens with a picture called the **cuckoo graph**. Each slot is a point, and each key is a line that joins its two slots.

```text
   20          50, 75, 100            lines (keys): 4,  points (slots): 3
T2[4] ------ T1[0] ====== T2[0]      4 lines, 3 points: no valid placement
```

All keys can be placed **exactly when** every connected group has no more lines than points.

- If a group has more lines than points, it has more keys than slots, so it is impossible.
- Otherwise a group is a tree or has exactly one loop. In a tree, pick a root and put each key on its end farther from the root. With a loop, send the loop keys around in one direction, and push every other key away from the loop.

So one loop is fine, but two loops in one group are not. You do not build this graph in code. You **limit the number of moves**. At the limit, you pick new hash functions and rebuild the table.

Two tables with one key per slot work well only while **less than half** of all slots are filled. Three hash functions, or slots that hold four keys, raise that limit above 90%. Some designs add a **stash**: a tiny list for keys that found no slot.

The full implementation is [P3](#p3-cuckoo-hashing-classic-hard).

## 5. Robin Hood hashing

This is [linear probing](03-hash-tables-from-zero.md) (if a slot is taken, try the next one) with one extra rule. The **distance** of a key is how many steps it sits from its home slot. While inserting, if the key in your hand has a **larger** distance than the key in the slot, swap them and carry the other one forward. "Take from the rich, give to the poor": a key close to home is rich.

Table of 8 slots, home = `key mod 8`. After inserting `16, 24, 1, 2` the table is `16(0) 24(1) 1(1) 2(1)`, written as `key(distance)`. Now insert `32`, with home 0:

| Slot | In your hand | Resident | Action |
|---|---|---|---|
| 0 | 32(0) | 16(0) | not farther, walk on |
| 1 | 32(1) | 24(1) | not farther, walk on |
| 2 | 32(2) | 1(1) | farther: swap, now hold 1(1) |
| 3 | 1(2) | 2(1) | farther: swap, now hold 2(1) |
| 4 | 2(2) | empty | place it |

Plain linear probing would put `32` in slot 4 with distance 4. Here the largest distance is 2. The **total** distance is 7 in both, because the same slots are filled. Robin Hood only shares it more fairly.

Two gifts follow:

- **Early stop.** A search can stop at a key whose distance is smaller than your current distance. Neighbouring keys stay in the order of their home slots, so your key cannot be farther on.
- **Delete without tombstones** (markers for deleted slots). Pull each following key one slot back, until you meet an empty slot or a key with distance 0. Here, erasing `24` leaves `16(0) 32(1) 1(1) 2(1)`.

All three operations are O(1) on average with a good hash and a table that is not too full, and O(n) in the worst case.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RobinHoodSet {
    vector<int> keys, dist;  // dist is the distance from home, -1 marks an empty slot
    int count = 0;
    // key mod capacity keeps the trace readable. Use a seeded hash in real code.
    int home(int key) const { return (int)((unsigned)key % keys.size()); }
    int after(int i) const { return (i + 1) % (int)keys.size(); }
    int find(int key) const {
        // An empty slot, or a key closer to its home than we are, ends the search.
        for (int i = home(key), d = 0; dist[i] >= d; i = after(i), d++)
            if (keys[i] == key) return i;
        return -1;
    }
public:
    explicit RobinHoodSet(int capacity) : keys(capacity, 0), dist(capacity, -1) {}  // capacity >= 2
    bool contains(int key) const { return find(key) != -1; }
    // False if the key is present, or if only one empty slot is left.
    bool insert(int key) {
        if (contains(key) || count + 1 >= (int)keys.size()) return false;
        int i = home(key), d = 0;
        for (; dist[i] != -1; i = after(i), d++) {
            if (dist[i] < d) {  // the resident is closer to home: take its slot
                swap(key, keys[i]);
                swap(d, dist[i]);
            }
        }
        keys[i] = key;
        dist[i] = d;
        count++;
        return true;
    }
    bool erase(int key) {
        int i = find(key);
        if (i == -1) return false;
        for (int j = after(i); dist[j] > 0; i = j, j = after(j)) {  // pull followers back
            keys[i] = keys[j];
            dist[i] = dist[j] - 1;
        }
        dist[i] = -1;
        count--;
        return true;
    }
    string show() const {
        string out;
        for (int i = 0; i < (int)keys.size(); i++)
            out += dist[i] < 0 ? "- " : to_string(keys[i]) + "(" + to_string(dist[i]) + ") ";
        return out;
    }
};

int main() {
    RobinHoodSet table(8);
    for (int key : {16, 24, 1, 2}) table.insert(key);
    assert(table.show() == "16(0) 24(1) 1(1) 2(1) - - - - ");
    table.insert(32);
    assert(table.show() == "16(0) 24(1) 32(2) 1(2) 2(2) - - - ");
    assert(!table.contains(40) && !table.insert(32));  // missing key, duplicate key
    assert(table.erase(24));
    assert(table.show() == "16(0) 32(1) 1(1) 2(1) - - - - ");
    assert(!table.erase(24));

    // Random test against std::set on a small, crowded table.
    RobinHoodSet crowded(16);
    set<int> model;
    mt19937 rng(5);
    for (int step = 0; step < 20000; step++) {
        int key = rng() % 40;
        if (rng() % 2) {
            bool expected = !model.count(key) && model.size() < 15;
            assert(crowded.insert(key) == expected);
            if (expected) model.insert(key);
        } else {
            assert(crowded.erase(key) == (model.erase(key) > 0));
        }
        assert(crowded.contains(key) == (model.count(key) > 0));
    }
    cout << "All tests passed\n";
}
```

## 6. Fingerprints: Zobrist and XOR hashing

Give each possible item an independent random 64-bit number, then combine the numbers.

| Combine with | Equal results mean (with high probability) |
|---|---|
| XOR, one number per (position, item) | Same board (Zobrist hashing, [P1](#p1-zobrist-hashing-of-a-board-classic-medium)) |
| XOR, one number per value | The same values appear an odd number of times |
| Addition, one number per value | Same multiset ([P2](#p2-xor-hashing-to-compare-multisets-in-ranges-classic-hard)) |

The numbers **must be random**: with the real values, `1 + 4` equals `2 + 3`.

## 7. Hash tables for disk and cache

Rehashing everything on disk is too slow. Both disk designs store keys in **buckets** of one disk page each.

**Extendible hashing** keeps a **directory**: an array of pointers to buckets, indexed by the lowest `d` bits of the hash. Here a bucket holds 2 keys, and each key is its own hash.

```text
before, d = 1:   0 -> [4, 6]      1 -> [7]
insert 8 (binary 1000): bucket 0 is full, so the directory doubles
after,  d = 2:   00 -> [4, 8]     10 -> [6]     01 and 11 -> [7]  (one shared bucket)
```

Only the full bucket is split (again, if all its keys land on one side). The directory doubles only when that bucket already uses all `d` bits. A lookup reads one directory entry and one bucket. **Use it when** you want a fixed number of page reads. (Too many keys with the same full hash cannot be split apart, so they need extra pages.)

**Linear hashing** has no directory. Buckets are split one at a time, in order, chosen by a **split pointer**. With `N` old buckets, a key goes to bucket `hash mod N`. If that number is before the pointer, use `hash mod 2N` instead. A full bucket may use an **overflow page** until its turn comes.

```text
2 buckets, pointer at 0:   b0 [4, 6]    b1 [5, 7]
insert 9: it goes to an overflow page of b1, and this triggers a split of b0 (the pointer)
after, pointer at 1:       b0 [4]       b1 [5, 7] + overflow [9]     b2 [6]
lookup 6: 6 mod 2 = 0 is before the pointer, so that bucket is already split: use 6 mod 4 = 2
```

When the pointer has passed all old buckets, the table has doubled. The pointer goes back to 0, and `N` doubles. **Use it when** you want smooth growth without a directory.

**Hopscotch hashing** (in memory) keeps every key within `H` slots of its home, counting the home slot. So a lookup checks at most `H` nearby slots. To insert, find the first empty slot at or after home. While it is `H` or more steps away, move into it an earlier key that is still allowed to live there. This brings the hole closer.

```text
H = 3, key:home       slot:  0     1     2     3     4
insert E with home 0:       A:0   B:1   C:1   D:2    -     the hole at 4 is too far
D may move to 4:            A:0   B:1   C:1    -    D:2    hole at 3, still too far
B may move to 3:            A:0    -    C:1   B:1   D:2    hole at 1, close enough
place E:                    A:0   E:0   C:1   B:1   D:2
```

If no key can move, the table grows. **Use it when** you want short, cache-friendly lookups in a full table.

## 8. Solved problems

### P1. Zobrist hashing of a board (Classic, Medium)

**Problem:** A board starts empty. Each cell holds 0 (empty) or a piece type from 1 to `K`. A turn changes one or more cells. After each turn, say whether this exact board has appeared before, counting the start.

**Example:** On a board of 1 row and 3 cells: put X, put O, move X to the right end, move X back. Only the last turn answers "yes", because it repeats `XO.`.

**Pattern:** Hashing

**How to recognize it:** "Has this position appeared before?" asks for equality between whole boards, and each turn changes only a few cells. Chess programs use this to detect repeated positions.

**Brute force:** Keep each whole board as a string in a hash set: O(R*C) time and memory per turn, for `R` rows and `C` columns.

**Key idea:** Draw one random number for each (cell, piece) pair. The fingerprint is the XOR of the numbers of all pieces on the board. XOR undoes itself (`x ^ v ^ v = x`), so you remove a piece with the same operation that adds it. An empty cell counts as 0.

**Dry run:** with toy 4-bit numbers. Cell 0: X=9, O=4. Cell 1: X=3, O=14. Cell 2: X=6, O=11.

| Turn | Board | Calculation | Fingerprint | Seen before? |
|---|---|---|---|---|
| start | `...` | nothing on the board | 0 | stored |
| put X on cell 0 | `X..` | 0 ^ 9 | 9 | no |
| put O on cell 1 | `XO.` | 9 ^ 14 | 7 | no |
| X moves from 0 to 2 | `.OX` | 7 ^ 9 ^ 6 | 8 | no |
| X moves from 2 to 0 | `XO.` | 8 ^ 6 ^ 9 | 7 | **yes** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ZobristBoard {
    int cols;
    vector<vector<uint64_t>> number;  // number[cell][piece], and piece 0 (empty) stays 0
    vector<int> cells;
    uint64_t current = 0;             // the empty board has fingerprint 0
    unordered_set<uint64_t> seen{0};  // the starting board counts as seen
public:
    ZobristBoard(int rows, int cols, int kinds, uint64_t seed)
        : cols(cols), number(rows * cols, vector<uint64_t>(kinds + 1, 0)), cells(rows * cols, 0) {
        mt19937_64 rng(seed);
        for (auto& choices : number)
            for (int piece = 1; piece <= kinds; piece++) choices[piece] = rng();
    }
    void put(int row, int col, int piece) {
        int cell = row * cols + col;
        current ^= number[cell][cells[cell]];  // take the old piece out
        current ^= number[cell][piece];        // bring the new one in
        cells[cell] = piece;
    }
    // Call once at the end of a turn. True if this board was recorded before.
    bool record() { return !seen.insert(current).second; }
    uint64_t fingerprint() const { return current; }
};

int main() {
    const int X = 1, O = 2;
    ZobristBoard board(1, 3, 2, 7);
    board.put(0, 0, X);
    assert(!board.record());
    board.put(0, 1, O);
    assert(!board.record());
    board.put(0, 0, 0); board.put(0, 2, X);  // X moves right
    assert(!board.record());
    board.put(0, 2, 0); board.put(0, 0, X);  // X moves back
    assert(board.record());

    ZobristBoard tiny(1, 1, 1, 8);  // edge: one cell
    tiny.put(0, 0, 1);
    assert(!tiny.record());
    tiny.put(0, 0, 0);
    assert(tiny.record());  // equal to the start

    ZobristBoard swapped(1, 2, 2, 9);  // tricky: the same pieces in other places
    swapped.put(0, 0, X); swapped.put(0, 1, O);
    uint64_t before = swapped.fingerprint();
    swapped.put(0, 0, O); swapped.put(0, 1, X);
    assert(swapped.fingerprint() != before);
    cout << "All tests passed\n";
}
```

**Complexity:** `put` is O(1) time. `record` is O(1) on average (a hash set). Setup is O(R*C*K) time. Memory is O(R*C*K) for the random numbers plus O(t) for `t` turns.

**How safe is it?** Two different boards collide with probability `1/2^64`, because the XOR of the random numbers in which they differ is itself random. With a million boards there are about `5 * 10^11` pairs, so the chance of any collision is below one in ten million.

**Follow-up:** "I need a certain answer." Store the full boards under each fingerprint and compare on a match. "Whose turn it is matters." XOR one more random number when the turn passes.

### P2. XOR hashing to compare multisets in ranges (Classic, Hard)

**Problem:** Given arrays `a` and `b`, answer many queries: do `a[l1..r1]` and `b[l2..r2]` hold the same **multiset**, meaning the same values with the same counts, in any order? Ranges are 0-based, inclusive and not empty.

**Example:** `a = [3, 5, 3, 8]`, `b = [8, 3, 5, 3, 5]`. `a[1..3]` and `b[0..2]` give yes (`{3, 5, 8}`). `a[0..2]` and `b[2..4]` give no (two 3s against two 5s).

**Pattern:** Prefix sum

**How to recognize it:** "Same elements in any order", "many range queries", and you only need equal or not.

**Brute force:** Sort a copy of both ranges: O(n log n) per query.

**Key idea:** Give each different value a random 64-bit number and **add** the numbers of a range. A range sum is a difference of two prefix sums, and unsigned overflow just wraps around modulo `2^64`. XOR is not enough here: `{3, 3, 5}` and `{8, 8, 5}` both XOR to the number of 5, because equal values cancel. XOR only sees **which values appear an odd number of times**.

**Why a wrong "yes" is rare.** Take two different multisets and a value `v` whose counts differ by `d`. Fix the numbers of all other values. The sums are equal only if `d * number(v)` hits one exact value modulo `2^64`. Write `d` as `2^t` times an odd number: at most `2^t <= |d|` choices of `number(v)` do that. So the chance is at most `n / 2^64`, where `n` is the range length.

**Dry run:** with toy numbers 3 -> 10, 5 -> 27, 8 -> 41. Prefix sums of `a` are `[0, 10, 37, 47, 88]`, and of `b` are `[0, 41, 51, 78, 88, 115]`.

| Query | Values | Sum in `a` | Sum in `b` | Answer |
|---|---|---|---|---|
| a[1..3], b[0..2] | {5,3,8} and {8,3,5} | 88 - 10 = 78 | 78 - 0 = 78 | yes |
| a[0..2], b[1..3] | {3,5,3} and {3,5,3} | 47 - 0 = 47 | 88 - 41 = 47 | yes |
| a[0..2], b[2..4] | {3,5,3} and {5,3,5} | 47 - 0 = 47 | 115 - 51 = 64 | no |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class RangeFingerprints {
    vector<uint64_t> sumA, sumB, xorA, xorB;  // prefix values
public:
    RangeFingerprints(const vector<int>& a, const vector<int>& b, uint64_t seed) {
        mt19937_64 rng(seed);
        unordered_map<int, uint64_t> number;  // shared by a and b
        auto build = [&](const vector<int>& values, vector<uint64_t>& sums,
                         vector<uint64_t>& xors) {
            sums.assign(values.size() + 1, 0);
            xors.assign(values.size() + 1, 0);
            for (int i = 0; i < (int)values.size(); i++) {
                auto [entry, isNew] = number.try_emplace(values[i], 0);
                if (isNew) entry->second = rng();  // one random number per different value
                sums[i + 1] = sums[i] + entry->second;  // wraps modulo 2^64 on purpose
                xors[i + 1] = xors[i] ^ entry->second;
            }
        };
        build(a, sumA, xorA);
        build(b, sumB, xorB);
    }
    bool sameMultiset(int l1, int r1, int l2, int r2) const {
        return r1 - l1 == r2 - l2 && sumA[r1 + 1] - sumA[l1] == sumB[r2 + 1] - sumB[l2];
    }
    // XOR version: do both ranges have the same values with an odd count?
    bool sameOddValues(int l1, int r1, int l2, int r2) const {
        return (xorA[r1 + 1] ^ xorA[l1]) == (xorB[r2 + 1] ^ xorB[l2]);
    }
};

int main() {
    RangeFingerprints text({3, 5, 3, 8}, {8, 3, 5, 3, 5}, 1);
    assert(text.sameMultiset(1, 3, 0, 2));
    assert(text.sameMultiset(0, 2, 1, 3));
    assert(!text.sameMultiset(0, 2, 2, 4));
    assert(text.sameMultiset(3, 3, 0, 0));   // edge: one element each
    assert(!text.sameMultiset(0, 0, 0, 1));  // different lengths

    RangeFingerprints tricky({3, 3, 5}, {8, 8, 5}, 2);
    assert(tricky.sameOddValues(0, 2, 0, 2));  // XOR cannot tell them apart
    assert(!tricky.sameMultiset(0, 2, 0, 2));  // addition can

    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time on average to build, for array lengths `n` and `m` (hash map for the numbers). Each query is O(1). Space is O(n + m).

**Edge cases:** check the lengths first. Both arrays must use the **same** number for the same value.

**Follow-up:** "Does every value in a range appear an even number of times?" Check that the range XOR is 0. For "a multiple of 3 times", give each value a list of 40 random digits from 0 to 2, and add the lists digit by digit modulo 3. All zeros means yes, wrong with chance at most `1/3^40`.

### P3. Cuckoo hashing (Classic, Hard)

**Problem:** Build a set of integers with `insert`, `contains` and `erase`, where `contains` and `erase` look at no more than two slots.

**Example:** with 5 slots per table and the hash functions of the dry run, insert `20, 50, 75, 105`. Then `contains(75)` is true, found in `T2`.

**Pattern:** Data structure implementation

**How to recognize it:** "At most two slots" means constant time in the **worst case**, so chaining and linear probing are out. `insert` and `erase` change the set, so the fixed-set perfect hashing of section 3 is out.

**Brute force:** A list needs O(n) per lookup.

**Key idea:** Give each key two possible slots. All the hard work moves into `insert`, which kicks keys to their other slot. After too many moves, rebuild with new functions.

**Dry run:** `h1(k) = k mod 5`, `h2(k) = (k / 5) mod 5`. Slots are listed from 0 to 4.

| Operation | Moves | T1 | T2 |
|---|---|---|---|
| insert 20 | 20 to T1[0] | `20 - - - -` | `- - - - -` |
| insert 50 | 50 takes T1[0]; 20 to T2[4] | `50 - - - -` | `- - - - 20` |
| insert 75 | 75 takes T1[0]; 50 to T2[0] | `75 - - - -` | `50 - - - 20` |
| insert 105 | 105 takes T1[0]; 75 takes T2[0]; 50 takes T1[0]; 105 to T2[1] | `50 - - - -` | `75 105 - - 20` |
| contains 75 | T1[0] holds 50, T2[0] holds 75: yes | `50 - - - -` | `75 105 - - 20` |
| erase 105 | empty T2[1] | `50 - - - -` | `75 - - - 20` |
| insert 100 | 50, 75 and 100 push each other until the limit | rebuilt | rebuilt |

Look at `insert 105`: you hold key 105 twice (at the start, and after 50 pushes it out), and the insert still succeeds. So "I am holding the same key again" does **not** prove failure.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

uint64_t mix(uint64_t x) {  // spreads the bits well (the splitmix64 steps)
    x += 0x9e3779b97f4a7c15ULL;
    x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
    x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
    return x ^ (x >> 31);
}

struct SeededHasher {
    uint64_t seed = 1;  // real programs start from a random seed
    size_t operator()(int side, int key, size_t slots) const {
        return mix(mix(seed + side) ^ (uint32_t)key) % slots;
    }
    void renew() { seed = mix(seed); }
};

// Hand-picked functions for the dry run. The first rebuild switches to seeded ones.
struct DemoHasher {
    bool byHand = true;
    SeededHasher seeded;
    size_t operator()(int side, int key, size_t slots) const {
        if (!byHand) return seeded(side, key, slots);
        size_t k = key;  // demo keys are not negative
        return side == 0 ? k % slots : k / slots % slots;
    }
    void renew() {
        if (byHand) byHand = false;
        else seeded.renew();
    }
};

template <class Hasher = SeededHasher>
class CuckooHashSet {
    static const int MAX_MOVES = 64;  // in theory it should grow like log n
    Hasher hasher;
    vector<optional<int>> table[2];
    int count = 0;

    size_t slotOf(int side, int key) const { return hasher(side, key, table[0].size()); }
    int sideOf(int key) const {  // 0 or 1, or -1 if the key is absent
        for (int side = 0; side < 2; side++)
            if (table[side][slotOf(side, key)] == key) return side;
        return -1;
    }
    // Returns nothing on success, or the key that is left without a slot.
    optional<int> place(int key) {
        int side = 0;
        for (int move = 0; move < MAX_MOVES; move++, side = 1 - side) {
            optional<int>& slot = table[side][slotOf(side, key)];
            if (!slot) { slot = key; return nullopt; }
            swap(key, *slot);  // take the slot: the old owner now needs a place
        }
        return key;
    }
    vector<int> allKeys() const {
        vector<int> keys;
        for (const auto& side : table)
            for (const auto& slot : side)
                if (slot) keys.push_back(*slot);
        return keys;
    }
    void rebuild(size_t slots, const vector<int>& keys) {
        for (int attempt = 1; ; attempt++) {
            if (attempt % 4 == 0) slots *= 2;  // new functions keep failing: grow
            hasher.renew();
            for (auto& side : table) side.assign(slots, nullopt);
            bool placedAll = true;
            for (int key : keys)
                if (place(key)) { placedAll = false; break; }
            if (placedAll) return;
        }
    }
public:
    explicit CuckooHashSet(size_t slots = 8) {  // slots per table, at least 1
        for (auto& side : table) side.resize(slots);
    }
    bool contains(int key) const { return sideOf(key) != -1; }
    bool erase(int key) {
        int side = sideOf(key);
        if (side == -1) return false;
        table[side][slotOf(side, key)].reset();
        count--;
        return true;
    }
    bool insert(int key) {
        if (contains(key)) return false;
        size_t slots = table[0].size();
        if (5 * (count + 1) > 4 * (int)slots) rebuild(2 * slots, allKeys());  // at most 40% full
        count++;
        if (optional<int> homeless = place(key)) {
            vector<int> keys = allKeys();
            keys.push_back(*homeless);  // do not lose it
            rebuild(table[0].size(), keys);
        }
        return true;
    }
    int size() const { return count; }
    string show(int side) const {
        string out;
        for (const auto& slot : table[side]) out += (slot ? to_string(*slot) : "-") + " ";
        return out;
    }
    bool valid() const {  // every key sits at its own hash position
        for (int side = 0; side < 2; side++)
            for (size_t i = 0; i < table[side].size(); i++)
                if (table[side][i] && slotOf(side, *table[side][i]) != i) return false;
        return (int)allKeys().size() == count && 5 * count <= 4 * (int)table[0].size();
    }
};

int main() {
    CuckooHashSet<DemoHasher> demo(5);
    auto state = [&] { return demo.show(0) + "| " + demo.show(1); };
    demo.insert(20); assert(state() == "20 - - - - | - - - - - ");
    demo.insert(50); assert(state() == "50 - - - - | - - - - 20 ");
    demo.insert(75); assert(state() == "75 - - - - | 50 - - - 20 ");
    demo.insert(105); assert(state() == "50 - - - - | 75 105 - - 20 ");
    assert(demo.contains(75) && !demo.contains(100));
    assert(demo.erase(105) && !demo.erase(105));
    assert(state() == "50 - - - - | 75 - - - 20 ");
    assert(demo.insert(100));  // the cycle: forces a rebuild
    for (int key : {20, 50, 75, 100}) assert(demo.contains(key));
    assert(demo.size() == 4 && demo.valid() && !demo.insert(100));

    CuckooHashSet<> empty(1);  // edge: the smallest table
    assert(!empty.contains(0) && !empty.erase(0));

    // Random test against std::set.
    CuckooHashSet<> table(1);
    set<int> model;
    mt19937 rng(6);
    for (int step = 0; step < 20000; step++) {
        int key = (int)(rng() % 400) - 100;
        if (rng() % 3) assert(table.insert(key) == model.insert(key).second);
        else assert(table.erase(key) == (model.erase(key) > 0));
        int probe = (int)(rng() % 400) - 100;
        assert(table.contains(probe) == (model.count(probe) > 0));
        assert(table.size() == (int)model.size());
        if (step % 500 == 0) assert(table.valid());
    }
    cout << "All tests passed\n";
}
```

**Complexity:** `contains` and `erase` are O(1) in the worst case: two hashes and two slots. `insert` is O(1) expected, amortized (averaged over many inserts, rebuilds included). The proof assumes random-like hash functions and a move limit that grows like log n. The fixed 64 is a practical shortcut. One rebuild costs O(n) expected. Space is O(n) for the largest `n` the set has held.

**Follow-up:** "Why not `a*x + b` functions?" Cuckoo hashing needs more randomness than universality gives, or some ordinary key sets cause too many rebuilds.

## Common pitfalls

1. **XOR of the real values as a set fingerprint.** `{1, 2}` and `{3}` both give 3. Replace each value with a random 64-bit number.
2. **XOR for multisets.** `{7, 7}` and `{9, 9}` both give 0. Add random numbers instead.
3. **Weak or fixed randomness.** `rand()` may stop at 32767, and an attacker can read a fixed seed. Use `mt19937_64` with a seed chosen at run time. Fixed seeds here keep tests repeatable.
4. **No limit on cuckoo moves.** The loop never ends on a bad key set. Count the moves.
5. **Losing the homeless key.** At the limit, the key in your hand is not the one you started with. Add it to the keys you rebuild from.
6. **Forgetting to XOR out.** Remove the old or captured piece before you add the new one.
7. **Saying "equal fingerprints prove equal".** They do not. Say "with very high probability", or verify.

## Practice list

- [ ] [Make Two Arrays Equal by Reversing Subarrays](https://leetcode.com/problems/make-two-arrays-equal-by-reversing-subarrays/) (LeetCode 1460, Easy): compare two multisets.
- [ ] [Design HashSet](https://leetcode.com/problems/design-hashset/) (LeetCode 705, Easy): build it again as a cuckoo table.
- [ ] [Design HashMap](https://leetcode.com/problems/design-hashmap/) (LeetCode 706, Easy): build it with Robin Hood probing.
- [ ] [Prison Cells After N Days](https://leetcode.com/problems/prison-cells-after-n-days/) (LeetCode 957, Medium): notice when a whole state repeats.
- [ ] [Find Duplicate Subtrees](https://leetcode.com/problems/find-duplicate-subtrees/) (LeetCode 652, Medium): give each different subtree (shape and values) one short id.
- [ ] [Count the Number of Beautiful Subarrays](https://leetcode.com/problems/count-the-number-of-beautiful-subarrays/) (LeetCode 2588, Medium): count equal prefix XOR values.
- [ ] [Number of Wonderful Substrings](https://leetcode.com/problems/number-of-wonderful-substrings/) (LeetCode 1915, Medium): a parity mask with at most one odd letter.

## Interview questions

<details>
<summary><strong>Q1. Why does picking the hash function at random defeat an attack?</strong></summary>

Whoever knows my function can send keys that collide. If I pick it at run time from a universal family, any two different keys collide with probability at most `1/m`. For keys chosen without knowing my pick, the expected chain length stays constant when `m >= n`. It does not help if the attacker learns my pick.

</details>

<details>
<summary><strong>Q2. How can a hash table promise O(1) lookup in the worst case?</strong></summary>

Limit the places where a key can be. Cuckoo hashing allows two slots, and pays for it in insert, which is O(1) only as an expected, amortized cost. If the keys never change, two-level perfect hashing gives two steps per lookup with O(n) space.

</details>

<details>
<summary><strong>Q3. When does a cuckoo insert fail, and what do you do?</strong></summary>

It cannot succeed when a group of keys can reach fewer slots than it has keys. A long but finite chain can also hit my move limit. Either way I pick new hash functions and reinsert everything, including the key in my hand. I also grow the table before it is half full.

</details>

<details>
<summary><strong>Q4. A database index on disk must grow. How do you avoid rehashing everything?</strong></summary>

Split one bucket at a time. Extendible hashing splits the full bucket and sometimes doubles a small directory. Linear hashing has no directory: it splits buckets in a fixed order and uses overflow pages meanwhile.

</details>
