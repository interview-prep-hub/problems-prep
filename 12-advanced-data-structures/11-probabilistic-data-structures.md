# Probabilistic Data Structures

> **Level:** Advanced · **Priority:** T3 · **Time:** 150 min · **Read first:** [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) · **Next:** [Spatial data structures](12-spatial-data-structures.md)

These structures give up a little accuracy to save a lot of memory. You also learn consistent hashing, which spreads keys over changing servers. Both appear mostly in design discussions.

## Quick revision

- **Bloom filter:** `m` bits and `k` hash functions. "No" is always right. "Yes" means "maybe": it can be a **false positive**.
- With `n` keys, the false positive rate is about `(1 - e^(-kn/m))^k`. The best `k` is `(m/n) * ln 2`.
- For a 1% rate, use about **9.6 bits per key** and 7 hash functions. The key length does not matter.
- A plain Bloom filter cannot delete. A **counting Bloom filter** uses small counters, so it can.
- **Count-min sketch:** `d` rows of `w` counters. Add to one counter in each row. The estimate is the **minimum**.
- A count-min sketch never undercounts (if true counts are never negative). With `w = ceil(e/epsilon)` and `d = ceil(ln(1/delta))`, it overcounts by more than `epsilon * N` with probability at most `delta`. `N` is the sum of all counts.
- **HyperLogLog** counts distinct items. Each of `m` registers keeps the largest "leading zeros + 1" seen. The typical error is about `1.04 / sqrt(m)`.
- **Consistent hashing:** servers and keys are points on a ring. A key belongs to the first server point clockwise.
- Adding a server to `S` servers moves, on average, about `1/(S+1)` of the keys. With `hash % S`, most keys move.
- **Virtual nodes:** each server gets many points, so the load is more even.
- **Cuckoo filter:** stores short fingerprints, and supports delete. **MinHash** estimates set similarity. **LSH** finds likely similar pairs without comparing all pairs.

## How to recognize it

Ask these questions. If all answers are yes, think of a probabilistic structure.

1. Is the data too large, or too fast, to store exactly in the memory you have?
2. May the answer be a little wrong?
3. Is the **direction** of the error acceptable, such as a false "yes" or a count that is too high?
4. Is the question one of these: seen before? how often? how many different? how similar?

Consistent hashing answers a different question: "which server holds this key, when the list of servers changes?"

| Words in the question | What they point to |
|---|---|
| "check if it was seen before", "billions of URLs", "avoid a useless disk read" | Bloom filter |
| "same, but items are also removed" | Counting Bloom filter or cuckoo filter |
| "how many times", "heavy hitters", "trending", "stream" with limited memory | Count-min sketch (plus a heap for the top k) |
| "count unique visitors", "number of distinct values", "approximate is fine" | HyperLogLog |
| "distribute keys across servers", "add or remove cache nodes", "rebalance" | Consistent hashing |
| "how similar are two sets or documents" | MinHash |
| "find near duplicates among millions" | Locality-sensitive hashing |

| Structure | Question | Kind of error | Delete? | Merge two? |
|---|---|---|---|---|
| Bloom filter | Is x in the set? | False "yes" only | No | Bit OR |
| Counting Bloom filter | Is x in the set? | False "yes" only, with correct use | Yes | Add counters |
| Count-min sketch | How often did x appear? | Too high only | Yes, for counts you added (basic form) | Add cells |
| HyperLogLog | How many distinct items? | Too high or too low | No | Register maximum |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The answer must be exact, such as in a normal coding problem | [Hash set or hash map](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) | These structures can be wrong. |
| Exact answer, data larger than memory, time is not urgent | [External sorting](../04-sorting-searching/09-external-sorting-and-sorting-networks.md) | Sort on disk, then equal items are neighbours. |
| Keys are integers in a small range | A bit array, see [Bit manipulation](../05-core-patterns/17-bit-manipulation.md) | One bit per possible value is exact. |
| "return a random sample of the stream" | [Reservoir sampling](../11-math-geometry-games/06-randomized-algorithms.md) | You need real items, not a summary. |
| Exact top k, and a map of all keys fits | [Top K with heaps](../05-core-patterns/14-top-k-and-heaps.md) | No reason to accept errors. |
| "words that start with this prefix" | [Trie](../07-trees/13-trie.md) | Hashing destroys the order and the prefixes. |
| "all keys between a and b" across servers | Range partitioning, with ordered indexes such as a [B+ tree](../07-trees/10-b-tree-and-b-plus-tree.md) | A hash ring scatters neighbouring keys. |

## 1. The idea in plain English

A guard cannot keep a list of every guest. Instead, the guard has a wall of 10 lamps, all off. A fixed rule turns each name into two lamp numbers, and the guard switches those lamps on. Later someone asks "did Sara come in?".

- Either one is off: Sara **did not** come in. Her arrival would have switched it on.
- Both are on: Sara **may** have come in. Or other guests switched on these lamps.

That is the trade: you lose certainty on "yes", and you save a lot of memory. Every structure here keeps a small **summary** made with hash functions, and not the data itself.

## 2. The hash functions you need

A **hash function** turns a key into a random-looking number, always the same for the same key. `std::hash` does not promise well spread values, so the code uses its own mixing function, `mix64` (one step of the SplitMix64 generator). For strings, the code first runs FNV-1a, a short loop over the bytes.

For `k` positions you do not need `k` different functions. Compute `h1` and `h2`, and use `h1 + i * h2` for `i = 0 .. k-1`. This is **double hashing**.

The dry runs use tiny hand-made hashes. None of these hashes protects against an attacker who chooses the keys. That needs a keyed hash with a secret key.

## 3. Bloom filter: how wrong can it be?

Assume the hash positions are uniform and independent. After `n` keys, `k * n` positions were set at random. One particular bit is still 0 with probability `(1 - 1/m)^(kn)`, which is about `e^(-kn/m)`. The **false positive rate** is the chance that a key never added gets a "maybe". That needs all its `k` bits to be 1:

```text
false positive rate  p  is about  (1 - e^(-kn/m))^k
best number of hashes   k = (m / n) * ln 2
bits needed             m = -n * ln p / (ln 2)^2
```

These are approximations, and they are very good for large `m`. At the best `k`, about half of the bits are 1.

| Target rate | Bits per key | Hash functions |
|---|---|---|
| 10% | 4.8 | 3 |
| 1% | 9.6 | 7 |
| 0.1% | 14.4 | 10 |

**Example:** one billion URLs at 1% need about 9.6 billion bits, or 1.2 GB. The URLs themselves, at 50 bytes each, need 50 GB.

## 4. Counting Bloom filter

A plain filter cannot delete. Two keys may share a bit, so clearing the bits of one key can make the filter say "no" for the other. That is a **false negative**, which a Bloom filter must never give.

The fix: use small counters. `add` raises the `k` counters, `remove` lowers them, and a key is "maybe present" if all its counters are above 0. The toy hashes in this trace are `h1 = x % 8` and `h2 = (x + 3) % 8`.

```text
                         slot: 0 1 2 3 4 5 6 7
start                         [0 0 0 0 0 0 0 0]
add(1)     slots 1, 4         [0 1 0 0 1 0 0 0]
add(4)     slots 4, 7         [0 1 0 0 2 0 0 1]
remove(1)  slots 1, 4         [0 0 0 0 1 0 0 1]
query(1)   slot 1 is 0        no
query(4)   slots 4, 7 > 0     maybe (correct)
remove(2)  slot 2 is 0        refused, nothing changes
remove(12) slots 4, 7 > 0     accepted, and key 4 is lost!
```

Key 12 was never added, but it has the same slots as key 4. **Remove only keys that you know were added.**

The classic counter has 4 bits, so the filter needs 4 times the memory. A counter that reaches 15 stays there forever, because its true value is lost. This can add false positives, never false negatives.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class CountingBloomFilter {
public:
    using Hash = function<uint64_t(uint64_t key, int i)>;
    static constexpr uint8_t kMax = 15;  // the limit of a 4-bit counter
    vector<uint8_t> counters;            // one byte each here, to keep the code short

    // needs: slots >= 1 and hashes >= 1. For real data pass doubleHash from P1.
    CountingBloomFilter(size_t slots, int hashes, Hash hashFn)
        : counters(slots, 0), k(hashes), hashOf(hashFn) {}

    void add(uint64_t key) {
        for (int i = 0; i < k; i++) {
            uint8_t& counter = counters[slot(key, i)];
            if (counter < kMax) counter++;
        }
    }
    bool mightContain(uint64_t key) const {
        for (int i = 0; i < k; i++)
            if (counters[slot(key, i)] == 0) return false;
        return true;
    }
    // Call this only for a key that was added and not yet removed.
    bool remove(uint64_t key) {
        if (!mightContain(key)) return false;  // certainly absent
        for (int i = 0; i < k; i++) {
            uint8_t& counter = counters[slot(key, i)];
            // A full counter has lost its true value, so it must never go down.
            if (counter > 0 && counter < kMax) counter--;
        }
        return true;
    }
private:
    int k;
    Hash hashOf;
    size_t slot(uint64_t key, int i) const { return hashOf(key, i) % counters.size(); }
};

int main() {
    auto toy = [](uint64_t key, int i) { return i == 0 ? key : key + 3; };
    CountingBloomFilter f(8, 2, toy);
    using V = vector<uint8_t>;
    f.add(1);
    assert((f.counters == V{0, 1, 0, 0, 1, 0, 0, 0}));
    f.add(4);
    assert((f.counters == V{0, 1, 0, 0, 2, 0, 0, 1}));
    assert(f.remove(1));
    assert((f.counters == V{0, 0, 0, 0, 1, 0, 0, 1}));
    assert(!f.mightContain(1) && f.mightContain(4));
    assert(!f.remove(2));
    assert(f.remove(12) && !f.mightContain(4));  // misuse: 12 was never added

    CountingBloomFilter full(8, 2, toy);
    for (int i = 0; i < 20; i++) full.add(1);
    for (int i = 0; i < 20; i++) full.remove(1);
    assert(full.counters[1] == 15 && full.mightContain(1));  // stuck at the limit

    cout << "All tests passed\n";
}
```

Each operation takes O(k) time. The space is O(m) counters.

## 5. Count-min sketch: how large is the error?

Picture a table with `d` rows and `w` counters in each row. Each row has its own hash function. To count a key, add 1 to one counter in every row. Different keys sometimes share a counter. With counts that are never negative, sharing only adds, so the **smallest** of the key's `d` counters is the best estimate.

Let `N` be the sum of all counts added, and assume well-behaved, independent hashes. You choose `epsilon` (the allowed extra count, as a share of `N`) and `delta` (the allowed chance of a larger error).

1. In one row, another key shares your counter with probability `1/w`. So the expected extra amount is at most `N / w`.
2. With `w = ceil(e / epsilon)`, that is at most `epsilon * N / e`.
3. The extra is never negative. By Markov's inequality, such a value is more than `e` times its average with probability at most `1/e`. So one row is off by more than `epsilon * N` with probability at most `1/e`.
4. The minimum is that bad only if **all** rows are: probability at most `(1/e)^d`. With `d = ceil(ln(1/delta))`, this is at most `delta`.

For `epsilon = 0.01` and `delta = 0.01`, you need `w = 272` and `d = 5`, only 1,360 counters, for any number of different keys. But the error grows with `N`. A **heavy hitter** (a very frequent key), such as one with 100,000 of a million events, is estimated well. A key seen twice may be reported as thousands.

## 6. HyperLogLog: why it works

Hash every item to random-looking bits. Half of all hashes start with `1`, a quarter with `01`, and 1 in 2^r with `r - 1` zeros and then a `1`. Call `r` the **rank**. If the largest rank seen is 20, you have probably seen something like 2^20 different items. A repeated item changes nothing.

One maximum is very noisy, because a single lucky hash ruins it. So HyperLogLog keeps `m = 2^p` **registers**:

1. The first `p` bits of the hash choose a register.
2. The rank is computed from the remaining bits.
3. The register keeps the largest rank it has seen.

The estimate combines the registers with a **harmonic mean** (the count of values divided by the sum of their reciprocals), which one very large value cannot pull far:

```text
estimate = alpha * m * m / (sum of 2^(-register) over all registers)
alpha    = 0.673 (m = 16), 0.697 (m = 32), 0.709 (m = 64), 0.7213 / (1 + 1.079 / m) (m >= 128)
```

For small counts this formula is poor. If the estimate is at most `2.5 * m` and `V > 0` registers are still 0, use **linear counting** instead: `m * ln(m / V)`.

The standard error (the typical relative distance from the truth) is about `1.04 / sqrt(m)`. With `p = 14`, that is 16,384 registers and about 0.8%. A 64-bit hash needs 6 bits per register, so this is 12 KB, even for billions of items. Just above the `2.5 * m` switch, the original formula has some extra bias. The variant **HyperLogLog++** corrects it.

## 7. Consistent hashing: the ring

You have cache servers, and each key must live on one of them. The first idea is `server = hash(key) % S`. It breaks when `S` changes. Take hash values 0 to 11 and grow from 3 servers to 4:

```text
hash    0  1  2  3  4  5  6  7  8  9 10 11
% 3     0  1  2  0  1  2  0  1  2  0  1  2
% 4     0  1  2  3  0  1  2  3  0  1  2  3
```

Only 3 of 12 keys stay. In a cache, all moved keys miss at once.

**Consistent hashing** hashes servers and keys into the same range, and bends that range into a circle. A key belongs to the first server point at or after it, going clockwise. After the largest position, you wrap to the smallest.

```text
positions 0..99:   A at 10  ->  B at 40  ->  C at 75  ->  (wrap)  ->  A at 10
```

Each server owns the arc that **ends** at its point. A new server cuts one arc in two and takes keys from one neighbour only. A removed server gives its keys to the next point. No other key moves.

With one point per server, arc lengths differ a lot. **Virtual nodes** fix this: each server gets many points, such as `A#0`, `A#1`, `A#2`. Long and short arcs then average out. When a server leaves, its keys spread over many other servers. A stronger server can get more points.

## 8. Cuckoo filter, MinHash and LSH

### Cuckoo filter

**What it is:** a table of short **fingerprints** (a few bits of each key's hash). Each key has two possible buckets, `i1` (taken from the key's hash) and `i2`, usually of 4 slots each. If both are full, a stored fingerprint is kicked out to its other bucket, as in [cuckoo hashing](../02-arrays-strings-hashing/08-advanced-hashing.md).

**The trick:** `i2 = i1 XOR hash(fingerprint)`, with a power-of-two number of buckets. So you can find the other bucket without the original key.

**Tiny example:** 8 buckets, `i1 = 2`, `hash(fingerprint) = 5`. Then `i2 = 2 XOR 5 = 7`, and `7 XOR 5 = 2` leads back.

**When it applies:** you need membership **and** delete. A lookup reads only two buckets. With `f`-bit fingerprints and 4 slots, the false positive rate is at most about `8 / 2^f`. An insert can fail when the table is nearly full. Delete only keys that were inserted.

### MinHash

**What it is:** a short summary that estimates the **Jaccard similarity** of two sets: shared items divided by all items in either set (the union). Hash every item and keep the smallest value. Do this with many hash functions: the list of minima is the **signature**. For a random hash without ties, each item of the union is equally likely to be smallest. The two minima match exactly when that item is in both sets, so they match with probability equal to the similarity.

**Tiny example:** `A = {1,2,3}`, `B = {2,3,4}`, so the similarity is 2/4. Each hash is shown as an order, smallest first.

```text
order         min of A   min of B
3, 1, 4, 2        3          3       same
4, 2, 1, 3        2          4       different
2, 4, 3, 1        2          2       same
1, 3, 2, 4        1          3       different
```

2 of 4 match, so the estimate is 0.5. Here it is exact. In general it is an approximation that improves with more hash functions.

**When it applies:** comparing large sets, such as the words of documents.

### Locality-sensitive hashing (LSH)

**What it is:** hashing in which **similar** items collide more often. For MinHash, cut the signature into `b` bands of `r` values. Two items become **candidates** if at least one band matches completely. For similarity `s`, this happens with probability `1 - (1 - s^r)^b`.

**Tiny example:** with `b = 20` and `r = 5`, a pair with `s = 0.8` is a candidate with probability above 0.999. A pair with `s = 0.3` has less than 0.05.

**When it applies:** finding near duplicates among millions of items. Check the candidates exactly. Some similar pairs can be missed.

## 9. Where they appear in system design

| Need | Tool | What the error costs |
|---|---|---|
| A storage engine skips files that cannot hold a key | Bloom filter per file | One wasted disk read |
| A web crawler skips URLs it has seen | Bloom filter | A few new pages are never visited |
| Trending topics, noisy clients | Count-min sketch plus a heap | A quiet item may look busy |
| Unique visitors per page and per day | HyperLogLog, merged for weeks | A small percentage error |
| Distributed caches and partitioned databases | Consistent hashing with virtual nodes | No wrong answers, but load can be uneven |

## 10. Solved problems

### P1. Bloom filter (Classic, Easy)

**Problem:** Build a set with `add(key)` and `mightContain(key)` in a fixed number of bits. It may say "yes" wrongly, but never "no" wrongly. Also support sizing and union.

**Example:** after `add(31)` and `add(47)`, `mightContain(31)` is true. With the dry run hashes, `mightContain(25)` is false.

**Pattern:** Probabilistic data structure

**How to recognize it:** the only question is "seen before?", storing all keys costs too much, and a rare false "yes" is harmless or can be checked in a slower place.

**Brute force:** a hash set is exact and O(1) on average, but it stores every key, so its memory grows with the total key length.

**Key idea:** a key switches on `k` bits. A key with any of its bits off was never added.

**Dry run:** `m = 10`, `k = 2`, `h1` = last digit of the key, `h2` = tens digit. Bits are shown from position 0 to 9.

| Operation | Positions | Bits after | Answer |
|---|---|---|---|
| start | | `0000000000` | |
| add(31) | 1, 3 | `0101000000` | |
| add(47) | 7, 4 | `0101100100` | |
| query(31) | 1, 3 | `0101100100` | maybe, correct |
| query(25) | 5, 2 | `0101100100` | no, both are 0 |
| query(73) | 3, 7 | `0101100100` | maybe, **false positive** |

Key 73 borrowed bit 3 from 31 and bit 7 from 47.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

uint64_t mix64(uint64_t x) {
    x += 0x9e3779b97f4a7c15ULL;
    x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
    x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
    return x ^ (x >> 31);
}

uint64_t doubleHash(uint64_t key, int i) {
    uint64_t first = mix64(key);
    return first + i * (mix64(first) | 1);  // an odd step is never zero
}

class BloomFilter {
public:
    using Hash = function<uint64_t(uint64_t key, int i)>;
    vector<bool> bits;  // packed: about one bit of memory per entry
    int k;

    // needs: m >= 1 and hashes >= 1
    BloomFilter(size_t m, int hashes, Hash hashFn = doubleHash) : bits(m, false), k(hashes), hashOf(hashFn) {}

    // needs: items >= 1 and 0 < rate < 1
    static BloomFilter forItems(size_t items, double rate) {
        double m = ceil(-(double)items * log(rate) / (log(2.0) * log(2.0)));
        int hashes = max(1, (int)lround(m / items * log(2.0)));
        return BloomFilter((size_t)m, hashes);
    }
    void add(uint64_t key) {
        for (int i = 0; i < k; i++) bits[slot(key, i)] = true;
    }
    bool mightContain(uint64_t key) const {
        for (int i = 0; i < k; i++)
            if (!bits[slot(key, i)]) return false;
        return true;
    }
    // needs: the same size, k and hash function. The result equals a filter fed with both key sets.
    void merge(const BloomFilter& other) {
        assert(bits.size() == other.bits.size() && k == other.k);
        for (size_t i = 0; i < bits.size(); i++)
            if (other.bits[i]) bits[i] = true;
    }
    string picture() const {
        string text;
        for (bool bit : bits) text += bit ? '1' : '0';
        return text;
    }
private:
    Hash hashOf;
    size_t slot(uint64_t key, int i) const { return hashOf(key, i) % bits.size(); }
};

int main() {
    auto toy = [](uint64_t key, int i) { return i == 0 ? key % 10 : key / 10 % 10; };
    BloomFilter small(10, 2, toy);
    assert(!small.mightContain(31));  // empty filter
    small.add(31);
    assert(small.picture() == "0101000000");
    small.add(47);
    assert(small.picture() == "0101100100");
    assert(small.mightContain(31) && small.mightContain(47));
    assert(!small.mightContain(25));
    assert(small.mightContain(73));  // false positive

    BloomFilter sized = BloomFilter::forItems(1000, 0.01);
    assert(sized.bits.size() == 9586 && sized.k == 7);
    for (uint64_t key = 0; key < 1000; key++) sized.add(key);
    for (uint64_t key = 0; key < 1000; key++) assert(sized.mightContain(key));
    int wrong = 0;
    for (uint64_t key = 1000000; key < 1100000; key++) wrong += sized.mightContain(key);
    assert(wrong > 500 && wrong < 1500);  // theory: about 1% of 100,000

    BloomFilter a(256, 3), b(256, 3), both(256, 3);
    for (uint64_t key = 0; key < 20; key++) {
        (key % 2 ? a : b).add(key);
        both.add(key);
    }
    a.merge(b);
    assert(a.bits == both.bits);
    cout << "All tests passed\n";
}
```

**Complexity:** `add` and `mightContain` take O(k) time for a fixed-size key. A long string must also be read once, to hash it. The space is O(m) bits, and `merge` is O(m).

**Follow-up:** "The capacity is unknown." When a filter is full, add a larger one with a lower target rate, and query all of them. This is a **scalable Bloom filter**.

### P2. Count-min sketch (Classic, Medium)

**Problem:** Count how often each key appears in a long stream, using a fixed amount of memory.

**Example:** for the stream `1, 5, 1, 2, 1`, `estimate(1)` is never below 3. With the dry run hashes it is exactly 3.

**Pattern:** Probabilistic data structure

**How to recognize it:** "how many times" for a huge number of different keys, limited memory, and a count that is slightly too high is acceptable.

**Brute force:** a hash map holds an exact counter for every distinct key. Its memory grows with the number of distinct keys.

**Key idea:** collisions only add. So take the minimum over several independent rows.

**Dry run:** `d = 2`, `w = 4`, row 0 uses `key % 4`, row 1 uses `(key / 2) % 4` with integer division.

| Operation | Columns (row 0, row 1) | Row 0 | Row 1 |
|---|---|---|---|
| add(1) | 1, 0 | `[0,1,0,0]` | `[1,0,0,0]` |
| add(5) | 1, 2 | `[0,2,0,0]` | `[1,0,1,0]` |
| add(1) | 1, 0 | `[0,3,0,0]` | `[2,0,1,0]` |
| add(2) | 2, 1 | `[0,3,1,0]` | `[2,1,1,0]` |
| add(1) | 1, 0 | `[0,4,1,0]` | `[3,1,1,0]` |

| Query | Cells read | Estimate | True count |
|---|---|---|---|
| 1 | 4, 3 | 3 | 3 |
| 5 | 4, 1 | 1 | 1 |
| 9 (columns 1, 0) | 4, 3 | 3 | 0, both rows collide |
| 3 (columns 3, 1) | 0, 1 | 0 | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

uint64_t mix64(uint64_t x) {
    x += 0x9e3779b97f4a7c15ULL;
    x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
    x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
    return x ^ (x >> 31);
}

uint64_t rowHash(uint64_t key, int row) { return mix64(key ^ mix64(row)); }

class CountMinSketch {
public:
    using Hash = function<uint64_t(uint64_t key, int row)>;
    vector<vector<long long>> table;  // 64 bits: stream counts can pass 2 billion
    long long total = 0;

    // needs: width >= 1 and depth >= 1
    CountMinSketch(int width, int depth, Hash hashFn = rowHash)
        : table(depth, vector<long long>(width, 0)), hashOf(hashFn) {}

    // needs: 0 < epsilon < 1 and 0 < delta < 1
    static CountMinSketch forError(double epsilon, double delta) {
        return CountMinSketch((int)ceil(exp(1.0) / epsilon), (int)ceil(log(1 / delta)));
    }
    // A negative count removes. needs: no key's true count ever goes below 0
    void add(uint64_t key, long long count = 1) {
        for (int row = 0; row < (int)table.size(); row++) table[row][column(key, row)] += count;
        total += count;
    }
    long long estimate(uint64_t key) const {
        long long best = LLONG_MAX;
        for (int row = 0; row < (int)table.size(); row++) best = min(best, table[row][column(key, row)]);
        return best;
    }
    // needs: the same width, depth and hash function
    void merge(const CountMinSketch& other) {
        assert(table.size() == other.table.size() && table[0].size() == other.table[0].size());
        for (size_t row = 0; row < table.size(); row++)
            for (size_t col = 0; col < table[row].size(); col++) table[row][col] += other.table[row][col];
        total += other.total;
    }
private:
    Hash hashOf;
    size_t column(uint64_t key, int row) const { return hashOf(key, row) % table[row].size(); }
};

int main() {
    auto toy = [](uint64_t key, int row) { return row == 0 ? key : key / 2; };
    CountMinSketch small(4, 2, toy);
    assert(small.estimate(1) == 0);  // empty sketch
    for (uint64_t key : {1, 5, 1, 2, 1}) small.add(key);
    assert((small.table[0] == vector<long long>{0, 4, 1, 0}));
    assert((small.table[1] == vector<long long>{3, 1, 1, 0}));
    assert(small.estimate(1) == 3 && small.estimate(5) == 1 && small.estimate(2) == 1);
    assert(small.estimate(9) == 3 && small.estimate(3) == 0);
    small.add(5, -1);
    assert(small.estimate(5) == 0 && small.estimate(1) == 3);

    // Random test: two merged sketches.
    CountMinSketch left = CountMinSketch::forError(0.01, 0.01);
    CountMinSketch right = left;
    assert(left.table.size() == 5 && left.table[0].size() == 272);
    map<uint64_t, long long> exact;
    mt19937 rng(11);
    for (int step = 0; step < 20000; step++) {
        uint64_t key = rng() % 2 ? rng() % 5 : rng() % 1000;  // a few heavy keys
        (step % 2 ? left : right).add(key);
        exact[key]++;
    }
    left.merge(right);
    int tooHigh = 0;
    for (auto [key, count] : exact) {
        assert(left.estimate(key) >= count);                     // guaranteed
        tooHigh += left.estimate(key) > count + left.total / 100;  // allowed for about 1%
    }
    assert(left.total == 20000 && tooHigh <= (int)exact.size() / 100);
    cout << "All tests passed\n";
}
```

**Complexity:** `add` and `estimate` take O(d) time. The space is O(w * d) counters, and `merge` is O(w * d).

**Follow-up:** "Report the top k keys." After each `add`, estimate that key. Keep the k best candidates in a map plus an ordered set, or in a [heap](../05-core-patterns/14-top-k-and-heaps.md) with old entries skipped. **Conservative update** overcounts less: raise only the cells below `estimate + count`, up to that value. Then you cannot remove.

### P3. Consistent hashing (Classic, Medium)

**Problem:** Keep a changing set of servers. Support adding and removing a server, finding the server of a key, and finding `r` different servers for copies.

**Example:** with `A` at 10, `B` at 40 and `C` at 75, a key at 50 goes to `C`.

**Pattern:** Hashing, Ordered set

**How to recognize it:** keys are spread over machines, machines join and leave, and moving data is expensive.

**Brute force:** scan all `P` server points on the ring for each key, O(P).

**Key idea:** keep the points sorted. The owner is the first point at or after the key's position (`lower_bound`), or the first point of all if there is none.

**Dry run:** one point per server, positions from 0 to 99. Keys `k1` to `k4` are at 5, 25, 50 and 90.

| Operation | Points | k1 | k2 | k3 | k4 |
|---|---|---|---|---|---|
| add A, B, C | 10 A, 40 B, 75 C | A | B | C | A (wraps) |
| add D | 10 A, 40 B, 60 D, 75 C | A | B | **D** | A |
| remove B | 10 A, 60 D, 75 C | A | **D** | D | A |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

uint64_t mix64(uint64_t x) {
    x += 0x9e3779b97f4a7c15ULL;
    x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
    x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
    return x ^ (x >> 31);
}

uint64_t stringHash(const string& text) {
    uint64_t h = 14695981039346656037ULL;  // FNV-1a
    for (unsigned char c : text) h = (h ^ c) * 1099511628211ULL;
    return mix64(h);  // spreads similar names such as "A#0" and "A#1"
}

class HashRing {
public:
    using Hash = function<uint64_t(const string&)>;
    // Pairs, so that two servers can share a position.
    set<pair<uint64_t, string>> points;

    // needs: copies >= 1, the number of virtual nodes per server
    explicit HashRing(int copies, Hash hashFn = stringHash) : virtualNodes(copies), hashOf(hashFn) {}

    void addNode(const string& node) {
        for (int i = 0; i < virtualNodes; i++) points.insert({hashOf(node + "#" + to_string(i)), node});
    }
    void removeNode(const string& node) {
        for (int i = 0; i < virtualNodes; i++) points.erase({hashOf(node + "#" + to_string(i)), node});
    }
    // Returns "" when the ring is empty.
    string getNode(const string& key) const {
        vector<string> owner = getReplicas(key, 1);
        return owner.empty() ? "" : owner[0];
    }
    // The first `count` different servers clockwise, or all servers if there are fewer.
    vector<string> getReplicas(const string& key, int count) const {
        vector<string> found;
        auto it = points.lower_bound({hashOf(key), ""});
        for (size_t step = 0; step < points.size() && (int)found.size() < count; step++, ++it) {
            if (it == points.end()) it = points.begin();  // wrap around the circle
            if (find(found.begin(), found.end(), it->second) == found.end()) found.push_back(it->second);
        }
        return found;
    }
private:
    int virtualNodes;
    Hash hashOf;
};

int main() {
    map<string, uint64_t> position{{"A#0", 10}, {"B#0", 40}, {"C#0", 75}, {"D#0", 60},
                                   {"k1", 5}, {"k2", 25}, {"k3", 50}, {"k4", 90}};
    HashRing ring(1, [&](const string& s) { return position.at(s); });
    auto owners = [&] { return ring.getNode("k1") + ring.getNode("k2") + ring.getNode("k3") + ring.getNode("k4"); };
    assert(ring.getNode("k1") == "");  // empty ring
    for (string node : {"A", "B", "C"}) ring.addNode(node);
    assert(owners() == "ABCA");
    ring.addNode("D");
    assert(owners() == "ABDA");
    ring.removeNode("B");
    assert(owners() == "ADDA");
    assert((ring.getReplicas("k3", 2) == vector<string>{"D", "C"}));
    assert(ring.getReplicas("k4", 9).size() == 3);  // only 3 servers exist

    // The real hash.
    HashRing big(200);
    for (string node : {"n0", "n1", "n2", "n3"}) big.addNode(node);
    vector<string> before;
    map<string, int> load;
    for (int i = 0; i < 20000; i++) {
        before.push_back(big.getNode("key" + to_string(i)));
        load[before.back()]++;
    }
    for (auto& [node, keys] : load) assert(keys > 3000 && keys < 7000);  // fair share: 5000
    big.addNode("n4");
    int moved = 0;
    for (int i = 0; i < 20000; i++) {
        string now = big.getNode("key" + to_string(i));
        if (now != before[i]) {
            assert(now == "n4");
            moved++;
        }
    }
    assert(moved > 2000 && moved < 6000);  // fair share: 4000

    cout << "All tests passed\n";
}
```

**Complexity:** for `V` virtual nodes per server, add and remove take O(V log P) and `getNode` takes O(log P), not counting string hashing. `getReplicas` is O(log P + s * r) when it walks `s` points, at worst O(P * r). The space is O(P).

**Edge cases:** an empty ring; a key after the last point; a key exactly on a point.

**Follow-up:** "One key is very popular." The ring balances keys, not requests. Copy it to several servers.

### P4. HyperLogLog (Classic, Hard)

**Problem:** Estimate the number of distinct keys in a stream with a small, fixed memory. Also merge two estimators.

**Example:** after the stream `a, b, c, a, d` the true answer is 4. The trace below estimates about 3.32.

**Pattern:** Probabilistic data structure

**How to recognize it:** "how many **different**", billions of events, many separate counters (per page, per day), and about 1% error is acceptable.

**Brute force:** a hash set of all keys. It is exact, and its memory grows with the number of distinct keys.

**Key idea:** large ranks are rare, so the largest rank hints at the count. Many registers and a harmonic mean make the hint stable.

**Dry run:** `p = 4`, so 16 registers. The first 4 hash bits choose the register. Only non-zero registers are listed.

| Item | First 4 bits | Rest starts with | Rank | Registers after |
|---|---|---|---|---|
| a | `0001` | `001` | 3 | r1=3 |
| b | `0000` | `1` | 1 | r0=1, r1=3 |
| c | `0001` | `01` | 2 | no change, 2 < 3 |
| a | `0001` | `001` | 3 | no change, a repeat |
| d | `0011` | `0001` | 4 | r0=1, r1=3, r3=4 |

13 registers are 0, and each adds `2^0 = 1`. The sum is `13 + 0.5 + 0.125 + 0.0625 = 13.6875`. The raw estimate is `0.673 * 256 / 13.6875`, about 12.6. That is at most `2.5 * 16 = 40`, so use linear counting: `16 * ln(16 / 13)`, about **3.32**.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

uint64_t mix64(uint64_t x) {
    x += 0x9e3779b97f4a7c15ULL;
    x = (x ^ (x >> 30)) * 0xbf58476d1ce4e5b9ULL;
    x = (x ^ (x >> 27)) * 0x94d049bb133111ebULL;
    return x ^ (x >> 31);
}

class HyperLogLog {
public:
    int p;
    vector<uint8_t> registers;

    // needs: 4 <= precision <= 16
    explicit HyperLogLog(int precision) : p(precision), registers(size_t(1) << precision, 0) {}

    void add(uint64_t key) { addHash(mix64(key)); }

    void addHash(uint64_t h) {
        size_t index = h >> (64 - p);  // the first p bits
        uint64_t rest = h << p;        // the bits not used by the index
        // __builtin_clzll (GCC, Clang) counts leading zeros. Undefined for 0.
        int rank = rest == 0 ? 64 - p + 1 : __builtin_clzll(rest) + 1;
        registers[index] = max(registers[index], (uint8_t)rank);
    }
    double estimate() const {
        double m = registers.size(), sum = 0;
        int zeros = 0;
        for (uint8_t value : registers) {
            sum += ldexp(1.0, -value);
            zeros += value == 0;
        }
        double alpha = m == 16 ? 0.673 : m == 32 ? 0.697 : m == 64 ? 0.709 : 0.7213 / (1 + 1.079 / m);
        double raw = alpha * m * m / sum;
        if (raw <= 2.5 * m && zeros > 0) return m * log(m / zeros);  // linear counting
        return raw;
    }
    // needs: the same precision and hash function. The result is the sketch of the union.
    void merge(const HyperLogLog& other) {
        assert(p == other.p);
        for (size_t i = 0; i < registers.size(); i++) registers[i] = max(registers[i], other.registers[i]);
    }
};

int main() {
    HyperLogLog small(4);
    assert(small.estimate() == 0);  // all 16 registers are 0: 16 * ln(1)
    // A hash with the given register, then rank - 1 zeros, then a one.
    auto make = [](uint64_t index, int rank) { return index << 60 | 1ULL << (60 - rank); };
    small.addHash(make(1, 3));
    small.addHash(make(0, 1));
    small.addHash(make(1, 2));
    small.addHash(make(1, 3));
    small.addHash(make(3, 4));
    assert(small.registers[0] == 1 && small.registers[1] == 3 && small.registers[3] == 4);
    assert(fabs(small.estimate() - 3.322) < 0.001);
    small.addHash(0);  // the rest is all zeros: the largest possible rank
    assert(small.registers[0] == 61);

    // Random test against an exact set. p = 12: standard error about 1.6%.
    HyperLogLog all(12), left(12), right(12);
    set<uint64_t> exact;
    mt19937_64 rng(3);
    for (int step = 1; step <= 100000; step++) {
        uint64_t key = rng();
        exact.insert(key);
        all.add(key);
        (step % 2 ? left : right).add(key);
        if (step == 100 || step == 1000 || step == 10000 || step == 100000)
            assert(fabs(all.estimate() - exact.size()) < 0.07 * exact.size());
    }
    left.merge(right);
    assert(left.registers == all.registers);
    vector<uint8_t> saved = all.registers;
    for (uint64_t key : exact) all.add(key);
    assert(all.registers == saved);
    cout << "All tests passed\n";
}
```

**Complexity:** `add` is O(1) for a 64-bit key. `estimate` and `merge` are O(m). The space is O(m) small registers (this code uses one byte each).

**Follow-up:** "Distinct users in the last 7 days?" Merge seven daily sketches. You cannot subtract an old day, so merge again.

## Common pitfalls

1. **Treating "maybe" as "yes".** `if (filter.mightContain(token)) grantAccess();` lets strangers in. Trust only "no". On "maybe", check the real data.
2. **Clearing bits to delete from a Bloom filter.** It can remove other keys. Use a counting or cuckoo filter, or rebuild.
3. **Weak or unstable hashes.** Poor spread breaks the error formulas. Merged structures need the same function and seeds, and `std::hash` does not promise equal values across program runs.
4. **Ignoring growth.** An overfull Bloom filter says "yes" far too often, and the count-min error grows with `N`. Plan the size.
5. **Trusting small counts or small overlaps.** A count-min error of `epsilon * N` can hide a rare key completely. With HyperLogLog, `|A| + |B| - |A or B|` gives a very poor value for a small overlap, because the errors come from the large numbers. When small values matter, count them exactly.
6. **Dereferencing `end()` on the ring.** `lower_bound` returns `end()` for a key past the last point. Wrap to `begin()`, and handle the empty ring first.

## Practice list

- [ ] [Find Smallest Letter Greater Than Target](https://leetcode.com/problems/find-smallest-letter-greater-than-target/) (LeetCode 744, Easy): "next one, else wrap", like the ring, but strictly greater (`upper_bound`).
- [ ] [Design HashSet](https://leetcode.com/problems/design-hashset/) (LeetCode 705, Easy): the exact form of "seen before?".
- [ ] [Random Pick with Weight](https://leetcode.com/problems/random-pick-with-weight/) (LeetCode 528, Medium): find the owner of a point with binary search.
- [ ] [Repeated DNA Sequences](https://leetcode.com/problems/repeated-dna-sequences/) (LeetCode 187, Medium): remember fixed-length pieces in a set.
- [ ] [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) (LeetCode 347, Medium): exact heavy hitters.
- [ ] [Majority Element II](https://leetcode.com/problems/majority-element-ii/) (LeetCode 229, Medium): find frequent items with two counters, then verify.

## Interview questions

<details>
<summary><strong>Q1. Why can a Bloom filter give false positives but no false negatives?</strong></summary>

Bits are set and never cleared, so every added key always finds its bits set. A key that was never added can find all its bits set by other keys. So only "no" is certain.

</details>

<details>
<summary><strong>Q2. Size a Bloom filter for 100 million keys at 1% false positives.</strong></summary>

I need about 9.6 bits per key, so about 960 million bits, which is about 120 MB. The number of hash functions is 9.6 times ln 2, so I use 7. If the key count may grow, I leave room or plan a second filter.

</details>

<details>
<summary><strong>Q3. Why does a count-min sketch take the minimum and not the average?</strong></summary>

Each cell of a key holds its true count plus the counts that collided with it. So no cell is below the truth, and the smallest has the least extra. An average would keep the noise of the bad rows.

</details>

<details>
<summary><strong>Q4. Why use consistent hashing, and why virtual nodes?</strong></summary>

With `hash % S`, changing `S` moves most keys. On a ring, a new server takes keys only from the arcs it splits, about 1/(S+1) of them on average. Virtual nodes give each server many small arcs, so loads are more even and a failed server's keys spread over many others. A likely follow-up is replication: copy each key to the next distinct servers clockwise.

</details>

<details>
<summary><strong>Q5. How do you count unique visitors per day and per month with little memory?</strong></summary>

I keep one HyperLogLog per day. With 16,384 registers the error is about 0.8%, but more near 40,000 visitors. For a month I take the register maximum of the daily sketches, which equals the sketch of all visitors together.

</details>
