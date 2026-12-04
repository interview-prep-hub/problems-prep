# Randomized Algorithms

> **Level:** Intermediate · **Priority:** T2 · **Time:** 210 min · **Read first:** [Prefix sums](../05-core-patterns/06-prefix-sums.md), [Binary search basics](../04-sorting-searching/06-binary-search-basics.md), [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) · **Next:** [Computational geometry](07-computational-geometry.md)

A randomized algorithm makes some of its choices with random numbers. This chapter teaches how to shuffle, how to pick items fairly or by weight, and how to prove that your pick has the right probabilities.

## Quick revision

- **Uniform** means every possible result has the same probability. **Biased** means not uniform.
- In C++, use `mt19937` with `uniform_int_distribution<int>(lo, hi)`. Both ends are included.
- **Fisher-Yates shuffle:** for each position `i`, swap it with a random position `j` in `[i, n - 1]`. O(n) time, and all n! orders are equally likely.
- **Naive shuffle** (`j` from the whole array every time) is biased for n >= 3: n^n equally likely runs cannot split evenly into n! orders.
- **Reservoir sampling, one item:** keep the i-th item (counting from 1) with probability `1/i`. At the end, each of the n items is kept with probability `1/n`.
- **Reservoir sampling, k items:** keep the first k. For item i > k, draw `j` in `[0, i - 1]`. If `j < k`, replace slot `j`.
- Use a reservoir when the **length is unknown**, the data is a stream, or you may not store it.
- **Weighted pick:** build prefix sums, draw `r` in `[1, total]`, and binary search for the first prefix `>= r`.
- **Rejection sampling:** draw from a bigger uniform set. If the result is outside the wanted set, draw again.
- Two calls of `rand7()` give 49 equal outcomes: `(a - 1) * 7 + b`. Adding `a + b` is **not** uniform.
- If one try succeeds with probability p, you need `1/p` tries **on average**.
- **Virtual array:** to sample without repeats from a huge range, store only the positions that changed in a hash map.
- **Blacklist:** draw in `[0, number of allowed values - 1]`, and remap the forbidden values in that range to allowed values above it.
- **Random insertion:** if a few items fix the answer, add items in random order and rebuild only when a new one breaks it.
- **Las Vegas:** always correct, the running time is random. **Monte Carlo:** the running time is bounded, the answer may be wrong with a small probability.

## How to recognize it

Ask these questions. One clear yes to question 1, 2 or 3 points to this chapter.

1. Must the **output** be random, with stated probabilities?
2. Must you choose from data that you **cannot count or store** first?
3. You are **given** one random generator and must build another one from it?
4. Does a fixed rule, such as "pivot = first element", have bad inputs that someone could send on purpose?
5. Is a random guess correct often (say, half the time or more) and cheap to check?

Questions 4 and 5 are about randomness as a tool: the answer is fixed, and random choices only help you find it.

| Words in the problem | What they tell you |
|---|---|
| "shuffle", "random permutation", "every order equally likely" | Fisher-Yates |
| "return a random node", "length is unknown", "stream", "constant extra space" | Reservoir sampling |
| "random index of the target", with many copies | Reservoir sampling over the matches, or a list of indexes per value |
| "probability proportional to its weight" | Prefix sums and binary search |
| "given `rand7()`, implement `rand10()`" | Rejection sampling |
| "random point inside a circle" | Rejection sampling from the square around it |
| "pick without repeating", "flip a random zero", huge grid | Virtual Fisher-Yates with a hash map |
| "random number in `[0, n)` that is not in the blacklist", huge n | Remap forbidden values with a hash map |
| "minimize the calls to the random function" | Waste fewer draws: remap forbidden values, or reuse rejected ones |
| "k-th largest", "sort", with an average-case target | A random pivot |
| "smallest circle that covers all points" | Random insertion order |
| "majority element" of many queried ranges | Guess a random position, then verify it |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "pseudo-random" values from a given formula, such as `next = (a * x + b) % m` | [Simulation](../02-arrays-strings-hashing/06-simulation-and-enumeration.md) | Nothing is random. The same start always gives the same sequence. |
| "what is the probability that..." or "expected number of..." | [Counting and probability DP](../09-dynamic-programming/14-counting-and-probability-dp.md) | You must **compute** a number. You do not sample. |
| "list all permutations" or "the k-th permutation" | [Backtracking](../06-recursion-backtracking-greedy/03-backtracking-permutations-combinations.md) or [combinatorics](04-combinatorics.md) | You need every order, or one exact order. |
| "insert, delete, get random" | [Hashing and randomized design](../13-design-problems/04-hashing-and-randomized-design.md) | The random pick is one line. The hard part is the data structure. |
| "approximately how many distinct items" with tiny memory | [Probabilistic data structures](../12-advanced-data-structures/11-probabilistic-data-structures.md) | You summarize the data. A sample is not enough to count distinct values well. |
| "majority element" of one array, in one pass and O(1) space | Boyer-Moore voting, in [arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md) | An exact method without random choices exists. |

## 1. The idea in plain English

You want to give one prize to a person in a queue. People arrive one at a time, and you do not know how many will come. You can still be fair.

- The first person holds the prize.
- The second person takes it with probability 1/2.
- The third person takes it with probability 1/3.
- In general, person number i takes it with probability 1/i.

Stop after three people. Who holds the prize?

| Person | Gets it on arrival | Keeps it afterwards | Final probability |
|---|---|---|---|
| 1 | 1 | not taken by 2 (1/2), not taken by 3 (2/3) | 1 * 1/2 * 2/3 = 1/3 |
| 2 | 1/2 | not taken by 3 (2/3) | 1/2 * 2/3 = 1/3 |
| 3 | 1/3 | nobody comes after | 1/3 |

All three have probability 1/3. This is **reservoir sampling**: a short rule with random choices, and a short proof.

## 2. Why randomness helps

There are three reasons.

**Reason 1: the task asks for it.** A card game must shuffle. A server may be picked by weight.

**Reason 2: no bad input exists any more.** [Quick sort](../04-sorting-searching/03-quick-sort-and-quickselect.md) that always takes the first element as the pivot needs O(n^2) time on a sorted array. With a random pivot and good handling of equal values, the **expected** time is O(n log n) for every input. Expected means the average over the algorithm's own random choices. A slow run is still possible, but it is very unlikely, and no fixed input can force it. The same idea protects [treaps](../07-trees/09-splay-tree-and-treap.md) (random priorities) and [rolling hashes](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) (random base).

**Reason 3: guessing is cheap.** A **majority element** fills more than half of the positions, like 3 in `[3, 7, 3, 3, 9]`. If you know that one exists, pick a random position and count how often its value appears. Each try succeeds with probability above 1/2. So you need fewer than 2 tries on average, at O(n) each.

This loop accepts only a count above n/2. It is never wrong, only sometimes slower: a **Las Vegas** algorithm. (Without a majority it never stops.) Give up after 20 failed tries and answer "none", and it is a **Monte Carlo** algorithm: bounded time, but it misses a real majority with probability below (1/2)^20, about one in a million.

## 3. Random numbers in C++

```cpp compile
int example(vector<int>& values) {
    mt19937 rng(random_device{}());                  // create once, then reuse
    shuffle(values.begin(), values.end(), rng);      // the library shuffle
    return uniform_int_distribution<int>(1, 6)(rng);  // 1 to 6, both included
}
```

- `mt19937` is a **pseudo-random** generator: a formula that produces numbers which look random. The starting number is the **seed**. The same seed gives the same sequence.
- The solutions below use a fixed seed, so every test run is the same. In a real program, seed from `random_device`.
- `mt19937` is not safe for passwords or security keys.

**Avoid `rand() % n`.** First, `rand()` may stop at `RAND_MAX = 32767` (it does on common Windows compilers), so it can never reach a large n. Second, `%` is biased when the number of raw values is not a multiple of n. Say a source gives 0 to 7, and you take `% 3`:

```text
raw value   0 1 2 3 4 5 6 7
raw % 3     0 1 2 0 1 2 0 1      -> 0 appears 3 times, 1 appears 3 times, 2 only 2 times
```

## 4. Shuffling: Fisher-Yates

Think of drawing names from a hat: one name for first place, then one of the **remaining** names for second place, and so on.

Inside one array, positions `0` to `i - 1` are the names already placed. Positions `i` to `n - 1` are the hat.

```text
for i = 0 .. n - 1:
    j = random position in [i, n - 1]      (j = i is allowed)
    swap a[i] and a[j]
```

**Why every order is equally likely.** There are n choices of `j` for the first position, then n - 1, and so on. That makes n! possible runs, all equally likely. Two different runs give different orders: at the first step `i` where they differ, they put different elements at position `i`, and no later step touches it. So n! runs give n! different orders. Each order appears exactly once.

### The naive shuffle is biased

The tempting version draws `j` from the **whole** array at every step. This program tries every possible run of both versions on `[1, 2, 3]` and counts the results.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Follows every possible sequence of random choices and counts the final orders.
void tryAll(vector<int> a, int i, bool fisherYates, map<string, int>& counts) {
    if (i == (int)a.size()) {
        string order;
        for (int x : a) order += to_string(x);
        counts[order]++;
        return;
    }
    int lowest = fisherYates ? i : 0;  // the only difference between the two shuffles
    for (int j = lowest; j < (int)a.size(); j++) {
        vector<int> next = a;
        swap(next[i], next[j]);
        tryAll(next, i + 1, fisherYates, counts);
    }
}

int main() {
    for (bool fisherYates : {false, true}) {
        map<string, int> counts;
        tryAll({1, 2, 3}, 0, fisherYates, counts);
        cout << (fisherYates ? "fisher-yates:" : "naive:");
        for (const auto& entry : counts) cout << ' ' << entry.first << '=' << entry.second;
        cout << '\n';
    }
}
```

```text output
naive: 123=4 132=5 213=5 231=5 312=4 321=4
fisher-yates: 123=1 132=1 213=1 231=1 312=1 321=1
```

The naive version has 3 * 3 * 3 = 27 runs, and 27 cannot be split evenly into 6 orders. The same is true for every n >= 3. There are n^n runs, and a fair result needs n! to divide n^n. But n - 1 divides n!, and it shares no factor with n, so it cannot divide n^n.

## 5. Reservoir sampling

A **stream** is data that arrives one item at a time. You want k random items from it, but you do not know its length and cannot store it. Keep a **reservoir** of k slots:

1. Put the first k items into the slots.
2. For item number i (counting from 1, with i > k), draw `j` in `[0, i - 1]`.
3. If `j < k`, put the new item into slot `j`. This happens with probability `k / i`.

**Proof on small numbers,** with k = 2 and the stream A, B, C, D. When C arrives, it enters with probability 2/3, so each old item is removed with probability 2/3 * 1/2 = 1/3. When D arrives, it enters with probability 2/4, so each item inside is removed with probability 1/4.

| Item | Enters | Survives C | Survives D | Final probability |
|---|---|---|---|---|
| A or B | 1 | 2/3 | 3/4 | 1 * 2/3 * 3/4 = 1/2 |
| C | 2/3 | | 3/4 | 2/3 * 3/4 = 1/2 |
| D | 2/4 | | | 1/2 |

**In general,** item i > k enters with probability `k / i`. Later, item t removes it with probability `(k / t) * (1 / k) = 1 / t`. So it survives item t with probability `(t - 1) / t`. The product cancels:

```text
k/i  *  i/(i+1)  *  (i+1)/(i+2)  *  ...  *  (n-1)/n  =  k/n
```

For one of the first k items, the product starts at `k/(k+1)` and also ends at `k/n`.

**Every group of k items is also equally likely.** It is true after k items. Suppose it holds before item i. A group without i must survive: old chance times `(i - k) / i`. A group with i comes from `i - k` old groups (one per item that i may replace), each times `1/i`. So all groups stay equal.

The test below makes the random draws an input, so it can try **all** of them. With k = 2 and 4 items there are 3 * 4 = 12 runs. Each of the 6 pairs must come out twice.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// draw(count) must return a uniform random integer in [0, count - 1].
template <class Draw>
vector<int> reservoirSample(const vector<int>& stream, int k, Draw draw) {
    vector<int> slots;
    int seen = 0;
    for (int item : stream) {
        seen++;
        if (seen <= k) {
            slots.push_back(item);
            continue;
        }
        int j = draw(seen);
        if (j < k) slots[j] = item;  // true with probability k / seen
    }
    return slots;
}

int main() {
    map<set<int>, int> pairs;
    for (int third = 0; third < 3; third++) {
        for (int fourth = 0; fourth < 4; fourth++) {
            auto scripted = [&](int count) { return count == 3 ? third : fourth; };
            vector<int> kept = reservoirSample({10, 20, 30, 40}, 2, scripted);
            pairs[{kept.begin(), kept.end()}]++;
        }
    }
    assert(pairs.size() == 6);
    for (const auto& entry : pairs) assert(entry.second == 2);

    mt19937 rng(1);
    auto real = [&](int count) { return uniform_int_distribution<int>(0, count - 1)(rng); };
    assert(reservoirSample({7, 8}, 5, real) == vector<int>({7, 8}));  // fewer than k items
    assert(reservoirSample({}, 1, real).empty());
    cout << "All tests passed\n";
}
```

The **set** of kept items is fair, but the order is not: A can only sit in slot 0. Shuffle the slots if order matters.

## 6. Weighted pick with prefix sums

Now the items are not equally likely. Index i has a positive integer weight `w[i]`, and must be picked with probability `w[i] / total`. Think of a raffle: index i holds `w[i]` tickets.

```text
index        0       1       2
weight       2       5       3
prefix sum   2       7      10
tickets     1..2    3..7    8..10
```

Draw a ticket `r` in `[1, total]`. The owner is the first index whose prefix sum is `>= r`. Index i owns the tickets from `prefix[i-1] + 1` to `prefix[i]`, which are exactly `w[i]` tickets. [Prefix sums](../05-core-patterns/06-prefix-sums.md) never fall, so you can [binary search](../04-sorting-searching/06-binary-search-basics.md) them. See [P4](#p4-random-pick-with-weight-leetcode-528-medium) for the code.

If weights change between picks, rebuilding the prefix sums costs O(n). A [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) does both the update and the pick in O(log n).

## 7. Rejection sampling

You want a uniform result from a set, but your tool produces a **bigger** set. Draw. If the result is not wanted, throw it away and draw again.

Example: you need 1 to 5 from a fair die. Roll it, and roll again on a 6.

**Why it stays uniform.** In one round, the values 1 to 5 each have probability 1/6, and "again" has 1/6. A later round treats the five values equally too. So no value ever gets ahead, and each ends with probability 1/5.

**Cost.** If a round succeeds with probability p, you need `1/p` rounds on average: here 6/5. There is no fixed worst case, but k failures in a row have probability `(1 - p)^k`, which shrinks very fast.

For a random point in a circle, draw a point in the square around it, and reject points outside the circle. The circle covers pi/4 of the square (about 0.785), so you need about 1.27 rounds on average.

## 8. Sampling from a virtual array

Pick different numbers from `[0, n - 1]`, one at a time, with n = 1,000,000,000. This is Fisher-Yates again, on an array too big to build.

At the start, slot i holds the value i. Only a few slots ever change. So store **only the changed slots** in a [hash map](../02-arrays-strings-hashing/03-hash-tables-from-zero.md). A missing key means "slot i still holds i". This is a **virtual array**.

To pick, draw a free slot `r`, return its value, and move the value of the **last** free slot into `r`. The free slots stay packed at the front. With n = 5:

```text
start          free slots [0 1 2 3 4]    map {}
draw r = 1     return 1, the value 4 moves into slot 1
               free slots [0 4 2 3]      map {1:4}
draw r = 3     return 3, it is the last slot, nothing to move
               free slots [0 4 2]        map {1:4}
draw r = 0     return 0, the value 2 moves into slot 0
               free slots [2 4]          map {0:2, 1:4}
```

Each pick uses one random draw and O(1) average time. The map holds at most one entry per pick. [P6](#p6-random-flip-matrix-leetcode-519-medium) uses this exactly. [P7](#p7-random-pick-with-blacklist-leetcode-710-hard) uses a fixed version of it: forbidden slots are remapped once, in advance.

## 9. Solved problems

### P1. Shuffle an Array ([LeetCode 384](https://leetcode.com/problems/shuffle-an-array/), Medium)

**Problem:** Given an array of different numbers, support `shuffle()`, which returns a random order with all orders equally likely, and `reset()`, which returns the original order.

**Example:** for `[1, 2, 3]`, `shuffle()` returns each of the 6 orders with probability 1/6.

**Pattern:** Randomized algorithm

**How to recognize it:** "All permutations equally likely" is the exact promise of Fisher-Yates.

**Brute force:** Put the values in a list and remove a random one n times. It is fair, but each removal shifts elements: O(n^2).

**Key idea:** Shuffle a copy of the original with [Fisher-Yates](#4-shuffling-fisher-yates). The original stays safe for `reset()`.

**Dry run:** on `[1, 2, 3]`, with one possible set of draws.

| i | j is drawn from | j | Array after the swap |
|---|---|---|---|
| 0 | [0, 2] | 2 | `[3, 2, 1]` |
| 1 | [1, 2] | 1 | `[3, 2, 1]` (swapped with itself) |

This run has probability 1/3 * 1/2 = 1/6, and 3! = 6.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<int> original;
    mt19937 rng{12345};

public:
    Solution(vector<int>& nums) : original(nums) {}

    vector<int> reset() { return original; }

    vector<int> shuffle() {
        vector<int> a = original;
        int n = a.size();
        for (int i = 0; i + 1 < n; i++) {  // the last position has only one choice
            int j = uniform_int_distribution<int>(i, n - 1)(rng);
            swap(a[i], a[j]);
        }
        return a;
    }
};

int main() {
    vector<int> nums = {1, 2, 3};
    Solution solution(nums);
    map<vector<int>, int> counts;
    for (int run = 0; run < 60000; run++) counts[solution.shuffle()]++;
    assert(counts.size() == 6);  // all 3! orders appear
    for (const auto& entry : counts) assert(abs(entry.second - 10000) < 500);  // fair share
    assert(solution.reset() == nums);

    vector<int> one = {7};
    Solution single(one);
    assert(single.shuffle() == one);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time per call, one swap per position. O(n) space for the copies.

### P2. Linked List Random Node ([LeetCode 382](https://leetcode.com/problems/linked-list-random-node/), Medium)

**Problem:** Given the head of a non-empty linked list, return the value of a random node. Every node must be equally likely.

**Example:** for `10 -> 20 -> 30 -> 40`, each value comes back with probability 1/4.

**Pattern:** Randomized algorithm, Linked list manipulation

**How to recognize it:** A [linked list](../03-linked-lists-stacks-queues/01-singly-linked-list.md) has no random access. The follow-up says the length is unknown and extra space is not wanted. That is reservoir sampling with k = 1.

**Brute force:** Copy all values into an array once, then pick a random index. Each pick is O(1), but it costs O(n) memory.

**Key idea:** Walk the list. Replace your choice with the i-th node with probability 1/i, as [section 1](#1-the-idea-in-plain-english) showed.

**Dry run:** one possible walk.

| i | Node value | Draw from | Drawn | Chosen (replace on 0) |
|---|---|---|---|---|
| 1 | 10 | [0, 0] | 0 | 10 |
| 2 | 20 | [0, 1] | 1 | 10 |
| 3 | 30 | [0, 2] | 0 | 30 |
| 4 | 40 | [0, 3] | 2 | 30 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x, ListNode* following = nullptr) : val(x), next(following) {}
};

class Solution {
    ListNode* head;
    mt19937 rng{12345};

public:
    Solution(ListNode* head) : head(head) {}

    int getRandom() {
        int chosen = 0, seen = 0;
        for (ListNode* node = head; node != nullptr; node = node->next) {
            seen++;
            // True with probability 1/seen, so the first node is always taken.
            if (uniform_int_distribution<int>(0, seen - 1)(rng) == 0) chosen = node->val;
        }
        return chosen;
    }
};

int main() {
    ListNode d(40), c(30, &d), b(20, &c), a(10, &b);
    Solution solution(&a);
    map<int, int> counts;
    for (int run = 0; run < 40000; run++) counts[solution.getRandom()]++;
    assert(counts.size() == 4);
    for (const auto& entry : counts) assert(abs(entry.second - 10000) < 500);

    ListNode only(-3);
    assert(Solution(&only).getRandom() == -3);

    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time per call, one pass. O(1) extra space.

### P3. Random Pick Index ([LeetCode 398](https://leetcode.com/problems/random-pick-index/), Medium)

**Problem:** Given an array with repeated values, `pick(target)` returns a random index that holds `target`. All such indexes must be equally likely. The target is in the array.

**Example:** in `[1, 2, 3, 3, 3]`, `pick(3)` returns 2, 3 or 4, each with probability 1/3.

**Pattern:** Randomized algorithm

**How to recognize it:** "Random among the matches", and you do not know how many matches there are until the scan ends.

**Brute force:** Collect the matching indexes in a list on each call, then pick one. O(n) time, but up to O(n) extra memory per call.

**Key idea:** The matches form a stream. Run a reservoir of size 1 over them, and count only the matches.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<int> values;
    mt19937 rng{12345};

public:
    Solution(vector<int>& nums) : values(nums) {}

    int pick(int target) {
        int matches = 0, chosen = -1;
        for (int i = 0; i < (int)values.size(); i++) {
            if (values[i] != target) continue;
            matches++;  // count matches, not positions
            if (uniform_int_distribution<int>(1, matches)(rng) == 1) chosen = i;
        }
        return chosen;
    }
};

int main() {
    vector<int> nums = {1, 2, 3, 3, 3};
    Solution solution(nums);
    map<int, int> counts;
    for (int run = 0; run < 30000; run++) counts[solution.pick(3)]++;
    assert(counts.size() == 3);
    for (int index : {2, 3, 4}) assert(abs(counts[index] - 10000) < 500);
    assert(solution.pick(1) == 0);  // only one match

    vector<int> extreme = {INT_MAX, INT_MIN};
    assert(Solution(extreme).pick(INT_MIN) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time per call, one scan. O(1) extra space beyond the stored array, which takes O(n).

**Follow-up:** "Make `pick` faster." Build a hash map from each value to its list of indexes, in O(n) average time and O(n) space. Each pick is then O(1) on average.

### P4. Random Pick with Weight ([LeetCode 528](https://leetcode.com/problems/random-pick-with-weight/), Medium)

**Problem:** Given positive weights `w`, `pickIndex()` returns index i with probability `w[i] / sum(w)`.

**Example:** `w = [2, 5, 3]` returns 0, 1 and 2 with probabilities 0.2, 0.5 and 0.3.

**Pattern:** Randomized algorithm, Prefix sum, Binary search on index

**How to recognize it:** "Probability proportional to weight", with many calls on the same weights.

**Brute force:** Put index i into a list `w[i]` times and pick from the list: up to 10^9 entries here. Or subtract weights from the ticket one by one: O(n) per pick.

**Key idea:** Give each index a block of `w[i]` tickets, as in [section 6](#6-weighted-pick-with-prefix-sums). `lower_bound` finds the first prefix sum `>= ticket`.

**Dry run:** the prefix sums are `[2, 7, 10]`. Ticket 2 gives index 0. Tickets 3 and 7 give index 1. Ticket 8 gives index 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<long long> prefix;
    mt19937 rng{12345};

public:
    Solution(vector<int>& w) {
        long long running = 0;
        for (int weight : w) {
            running += weight;
            prefix.push_back(running);
        }
    }

    int ownerOf(long long ticket) const {  // ticket is in [1, total]
        return (int)(lower_bound(prefix.begin(), prefix.end(), ticket) - prefix.begin());
    }

    int pickIndex() {
        return ownerOf(uniform_int_distribution<long long>(1, prefix.back())(rng));
    }
};

int main() {
    vector<int> w = {2, 5, 3};
    Solution solution(w);
    vector<int> owned(3, 0);
    for (int ticket = 1; ticket <= 10; ticket++) owned[solution.ownerOf(ticket)]++;
    assert(owned == w);  // every index owns exactly its weight

    vector<int> counts(3, 0);
    for (int run = 0; run < 100000; run++) counts[solution.pickIndex()]++;
    assert(abs(counts[0] - 20000) < 900);
    assert(abs(counts[1] - 50000) < 900);
    assert(abs(counts[2] - 30000) < 900);

    vector<int> single = {7};
    assert(Solution(single).pickIndex() == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time to build, O(log n) per pick for the binary search. O(n) space.

### P5. Implement Rand10() Using Rand7() ([LeetCode 470](https://leetcode.com/problems/implement-rand10-using-rand7/), Medium)

**Problem:** You get `rand7()`, a uniform integer from 1 to 7. Write `rand10()`, a uniform integer from 1 to 10, with no other source of randomness.

**Example:** over many calls, each value from 1 to 10 appears about one tenth of the time.

**Pattern:** Randomized algorithm

**How to recognize it:** You get one uniform range and must build another, and no power of 7 splits into 10 equal parts. That needs rejection sampling.

**Brute force:** `rand7() + rand7()` reduced to 1..10 is the tempting answer, and it is wrong. The sum 2 happens in 1 way, but the sum 8 happens in 7 ways.

**Key idea:** Treat two calls as the two digits of a base-7 number: `(a - 1) * 7 + b` gives 1 to 49, each from exactly one pair. Keep 1 to 40, which is 4 full groups of 10. Reject 41 to 49.

**Dry run:**

| a | b | `(a - 1) * 7 + b` | Result |
|---|---|---|---|
| 1 | 1 | 1 | 1 |
| 3 | 4 | 18 | 8 |
| 6 | 5 | 40 | 10 |
| 7 | 2 | 44 | rejected, draw again |

`rand10Fewer` answers the follow-up below.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Stand-in for the judge's rand7(). Tests may script its next answers.
deque<int> scripted;
long long calls = 0;
int rand7() {
    static mt19937 rng(7);
    calls++;
    if (scripted.empty()) return uniform_int_distribution<int>(1, 7)(rng);
    int answer = scripted.front();
    scripted.pop_front();
    return answer;
}

class Solution {
public:
    int rand10() {
        while (true) {
            int high = rand7() - 1;  // 0..6
            int low = rand7();       // 1..7
            int cell = high * 7 + low;
            if (cell <= 40) return (cell - 1) % 10 + 1;
        }
    }

    int rand10Fewer() {
        int range = 1, value = 0;  // value is uniform in [0, range - 1]
        while (true) {
            while (range < 10) {
                value = value * 7 + rand7() - 1;
                range *= 7;
            }
            int usable = range - range % 10;
            if (value < usable) return value % 10 + 1;
            value -= usable;  // a rejected value is still uniform among the rejected ones
            range -= usable;
        }
    }
};

int main() {
    Solution solution;
    map<int, int> exact;
    for (int a = 1; a <= 7; a++) {
        for (int b = 1; b <= 7; b++) {
            if ((a - 1) * 7 + b > 40) continue;
            scripted = {a, b};
            exact[solution.rand10()]++;
        }
    }
    for (int v = 1; v <= 10; v++) assert(exact[v] == 4);
    scripted = {7, 2, 3, 4};  // first pair rejected, second gives 18
    assert(solution.rand10() == 8);

    for (bool fewer : {false, true}) {
        calls = 0;
        map<int, int> counts;
        for (int run = 0; run < 70000; run++) counts[fewer ? solution.rand10Fewer() : solution.rand10()]++;
        assert(counts.size() == 10);
        for (const auto& entry : counts) assert(abs(entry.second - 7000) < 450);
        double average = calls / 70000.0;
        assert(abs(average - (fewer ? 2.193 : 2.45)) < 0.03);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** A round succeeds with probability 40/49, so you need 49/40 rounds on average. That is 2 * 49/40 = 2.45 calls on average: O(1) expected time. There is no fixed worst case. O(1) space.

**Follow-up:** "Use fewer calls." Do not waste a rejected value. The 9 rejected cells are uniform, so one more call gives 9 * 7 = 63 outcomes, and you keep 60. The 3 left over give 21, and you keep 20. Only the last 1 forces a fresh start. The average drops to about 2.19 calls.

### P6. Random Flip Matrix ([LeetCode 519](https://leetcode.com/problems/random-flip-matrix/), Medium)

**Problem:** An `m x n` grid starts with all zeros. `flip()` picks a random zero cell, with all zero cells equally likely, sets it to 1 and returns it. `reset()` clears the grid. Some zero exists at every `flip()`.

**Example:** on a 1 x 5 grid, five flips return the cells `[0,0]` to `[0,4]`, each once, in a random order.

**Pattern:** Randomized algorithm, Hash map lookup

**How to recognize it:** "Random without repeats". The grid can have 10^8 cells, but there are at most 1000 calls. Store only what changed.

**Brute force:** A list of all zero cells costs O(m * n) memory. Retrying random cells until you hit a zero wastes draws on a nearly full grid.

**Key idea:** Number the cells `0 .. m*n - 1` and sample from the [virtual array](#8-sampling-from-a-virtual-array). Cell number `c` is row `c / n`, column `c % n`.

**Dry run:** [section 8](#8-sampling-from-a-virtual-array) traces draws 1, 3, 0 on this grid: columns 1, 3, 0. Two more draws of 0 give columns 2 and 4.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int rows, cols, freeSlots;
    unordered_map<int, int> moved;  // only the slots whose value is not the slot number
    mt19937 rng{12345};

    int valueAt(int slot) const {
        auto it = moved.find(slot);
        return it == moved.end() ? slot : it->second;
    }

public:
    Solution(int m, int n) : rows(m), cols(n), freeSlots(m * n) {}

    vector<int> flipSlot(int r) {  // r is in [0, freeSlots - 1]
        int cell = valueAt(r);
        freeSlots--;
        moved[r] = valueAt(freeSlots);  // the last free value fills the hole
        moved.erase(freeSlots);         // that slot is gone (this also covers r == freeSlots)
        return {cell / cols, cell % cols};
    }

    vector<int> flip() { return flipSlot(uniform_int_distribution<int>(0, freeSlots - 1)(rng)); }

    void reset() {
        moved.clear();
        freeSlots = rows * cols;
    }
};

int main() {
    Solution traced(1, 5);
    vector<int> draws = {1, 3, 0, 0, 0}, columns = {1, 3, 0, 2, 4};
    for (int k = 0; k < 5; k++) assert(traced.flipSlot(draws[k]) == vector<int>({0, columns[k]}));

    Solution solution(3, 4);
    for (int round = 0; round < 200; round++) {
        set<vector<int>> seen;
        for (int k = 0; k < 12; k++) {
            vector<int> cell = solution.flip();
            assert(cell[0] >= 0 && cell[0] < 3 && cell[1] >= 0 && cell[1] < 4);
            assert(seen.insert(cell).second);  // never the same cell twice
        }
        solution.reset();
    }

    Solution tiny(1, 1);
    assert(tiny.flip() == vector<int>({0, 0}));
    cout << "All tests passed\n";
}
```

**Complexity:** `flip()` is O(1) on average and uses one draw. With f flips since the last reset, `reset()` takes O(f) time and the map takes O(f) space. Here f is at most 1000.

### P7. Random Pick with Blacklist ([LeetCode 710](https://leetcode.com/problems/random-pick-with-blacklist/), Hard)

**Problem:** Given `n` and a list of different forbidden numbers, `pick()` returns a uniform random integer in `[0, n - 1]` that is not forbidden. At least one number is allowed.

**Example:** `n = 7`, `blacklist = [2, 3, 5]`: `pick()` returns 0, 1, 4 or 6, each with probability 1/4.

**Pattern:** Randomized algorithm, Hash map lookup

**How to recognize it:** n is up to 10^9, the blacklist only up to 10^5, and the problem wants few random calls. Your memory must depend on the blacklist, not on n.

**Brute force:** Listing the allowed numbers costs O(n) memory. Rejection sampling needs `n / (n - B)` draws on average, where B is the blacklist size. With n = 100,001 and B = 100,000, that is 100,001 draws per pick.

**Key idea:** There are `m = n - B` allowed numbers, so draw from `[0, m - 1]`. Some draws are forbidden. Pair each of them with its own allowed number in `[m, n - 1]`. The two groups have the **same size**: if L forbidden numbers are below m, then B - L are in `[m, n - 1]`. That range holds B numbers, so exactly L of them are allowed.

**Dry run:** `n = 7`, `blacklist = [2, 3, 5]`, so m = 4.

| Forbidden b | b < 4? | Next allowed spare, from 4 | Map after |
|---|---|---|---|
| 2 | yes | 4 | {2:4} |
| 3 | yes | 5 is forbidden, so 6 | {2:4, 3:6} |
| 5 | no, never drawn | | unchanged |

So the draws 0, 1, 2, 3 give 0, 1, 4, 6.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int allowed;
    unordered_map<int, int> remap;
    mt19937 rng{12345};

public:
    Solution(int n, vector<int>& blacklist) : allowed(n - (int)blacklist.size()) {
        unordered_set<int> banned(blacklist.begin(), blacklist.end());
        int spare = allowed;
        for (int b : blacklist) {
            if (b >= allowed) continue;  // it can never be drawn
            while (banned.count(spare)) spare++;
            remap[b] = spare++;  // each spare is used once
        }
    }

    int valueFor(int r) const {  // r is in [0, allowed - 1]
        auto it = remap.find(r);
        return it == remap.end() ? r : it->second;
    }

    int pick() { return valueFor(uniform_int_distribution<int>(0, allowed - 1)(rng)); }
};

int main() {
    vector<int> blacklist = {2, 3, 5};
    Solution solution(7, blacklist);
    map<int, int> counts;
    for (int run = 0; run < 40000; run++) counts[solution.pick()]++;
    assert(counts.size() == 4);
    for (int v : {0, 1, 4, 6}) assert(abs(counts[v] - 10000) < 500);

    vector<int> first = {0};
    Solution huge(1000000000, first);
    assert(huge.valueFor(0) == 999999999);

    // The draws 0 .. m-1 must give exactly the allowed numbers.
    mt19937 maker(99);
    for (int test = 0; test < 2000; test++) {
        int n = 1 + maker() % 15;
        vector<int> all(n);
        iota(all.begin(), all.end(), 0);
        shuffle(all.begin(), all.end(), maker);
        int size = maker() % n;  // leaves at least one allowed number
        vector<int> banned(all.begin(), all.begin() + size);
        set<int> expected(all.begin() + size, all.end());
        Solution candidate(n, banned);
        set<int> got;
        for (int r = 0; r < n - size; r++) got.insert(candidate.valueFor(r));
        assert(got == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(B) time on average to build: `spare` only moves forward across B positions, and each check is a hash lookup. `pick()` is O(1) on average with one draw. O(B) space.

**Follow-up:** "Do it without a hash map." Sort the blacklist into `b`, with i from 0, and draw `r` as before. Before `b[i]` there are `b[i] - i` allowed numbers. Binary search for the count `c` of entries with `b[i] - i <= r`. The answer is `r + c`. A pick then costs O(log B).

### P8. Smallest enclosing circle by random insertion (Classic, Hard)

**Problem:** Given `n` points with integer coordinates (1 <= n <= 100,000, each coordinate from -10,000 to 10,000, repeats allowed), find the circle with the smallest radius that holds every point, inside or on its edge. Return `[x, y, r]`: center and radius. An error of 10^-6 is accepted.

**Example:** for `(0,0), (4,0), (2,1), (2,4)` the answer is `[2, 1.5, 2.5]`. Three points are 2.5 from the center, `(2,1)` only 0.5.

**Pattern:** Randomized algorithm, Geometry

**How to recognize it:** "Smallest circle that covers **all** points", with the center anywhere. At most **3** points fix the answer, but n = 100,000 is too large to try all triples. So add them in [shuffled](#4-shuffling-fisher-yates) order: a new point rarely changes the answer.

**Brute force:** The best circle has radius 0, or two points as a diameter, or three points on its edge. Build every such circle and check all points against it: O(n^3) circles times O(n) is O(n^4), too slow.

**Key idea:** Shuffle. Add points one at a time, and keep the smallest circle of the points so far. This is a loop form of **Welzl's algorithm**.

- If the new point is inside, nothing changes.
- If it is outside, it must be **on the edge** of the new circle. So rebuild from the earlier points with this point fixed there.
- During the rebuild, an outside point is fixed on the edge in the same way. A third fixed point decides the circle.
- Test "inside" with integers. A `double` tolerance of 10^-7 can skip a point barely outside, and misplace the center by over 10^-6.

**Why on the edge:** let U be the old smallest circle. Suppose the new one, W, has the new point p strictly inside. Write each **disk** (a circle with its inside) as `f(x) <= 0`, where `f(x) = |x - center|^2 - radius^2`. This gives fU and fW, with radii rU and rW. The mix `(1 - t) * fU + t * fW`, with 0 < t < 1, is also a disk. It holds all old points, and for t near 1 it still holds p. Its squared radius is `(1 - t) * rU^2 + t * rW^2 - t * (1 - t) * d^2`, where d is the distance between the centers. Here `rU <= rW`, and the two circles differ, so this is below `rW^2`. Then W was not the smallest. Points already fixed on both edges stay on the mixed edge, so the proof covers the rebuilds too.

**Why the three fixed points are not on one line:** a disk with `p[i]` and `p[j]` on its edge meets their line exactly between them. So all such disks hold the same points of that line. The current circle misses `p[k]`, but the circle we are looking for holds it. So `p[k]` is off the line.

**Dry run:** call the example points A, B, C, D, and suppose the shuffle keeps this order. "Edge" lists the points that define the circle.

| Loop | Point | Inside? | Edge after | Center, radius |
|---|---|---|---|---|
| start | A | | A | (0, 0), 0 |
| i = 1 | B | no | B | (4, 0), 0 |
| j = 0 | A | no | B, A | (2, 0), 2 |
| i = 2 | C | yes | B, A | (2, 0), 2 |
| i = 3 | D | no | D | (2, 4), 0 |
| j = 0 | A | no | D, A | (1, 2), 2.236 |
| j = 1 | B | no | D, B | (3, 2), 2.236 |
| k = 0 | A | no | D, B, A | (2, 1.5), 2.5 |
| j = 2 | C | yes | D, B, A | (2, 1.5), 2.5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    struct Circle {
        long long ax, ay, ux, uy, d;  // a is on the edge, center = a + (ux, uy) / d, d > 0
    };
    mt19937 rng{12345};

    // |p - center| <= |a - center|: square, cancel, multiply by d. Values stay below 3 * 10^18.
    static bool holds(const Circle& c, const vector<int>& p) {
        long long x = p[0] - c.ax, y = p[1] - c.ay;
        return c.d * (x * x + y * y) <= 2 * (x * c.ux + y * c.uy);
    }

    static Circle across(const vector<int>& a, const vector<int>& b) {  // from a to b is a diameter
        return {a[0], a[1], b[0] - a[0], b[1] - a[1], 2};
    }

    static Circle through(const vector<int>& a, const vector<int>& b, const vector<int>& c) {
        long long bx = b[0] - a[0], by = b[1] - a[1], cx = c[0] - a[0], cy = c[1] - a[1];
        long long bb = bx * bx + by * by, cc = cx * cx + cy * cy;
        long long d = 2 * (bx * cy - by * cx);  // not 0: the points are not on one line
        long long ux = cy * bb - by * cc, uy = bx * cc - cx * bb;
        if (d < 0) d = -d, ux = -ux, uy = -uy;  // holds() needs d > 0
        return {a[0], a[1], ux, uy, d};
    }

public:
    // Fast on average only if the order of p is random.
    vector<double> inOrder(const vector<vector<int>>& p) {
        Circle best = across(p[0], p[0]);  // radius 0
        for (int i = 1; i < (int)p.size(); i++) {
            if (holds(best, p[i])) continue;
            best = across(p[i], p[i]);  // p[i] is on the edge
            for (int j = 0; j < i; j++) {
                if (holds(best, p[j])) continue;
                best = across(p[i], p[j]);  // p[i] and p[j] are on the edge
                for (int k = 0; k < j; k++) {
                    if (!holds(best, p[k])) best = through(p[i], p[j], p[k]);
                }
            }
        }
        double x = (double)best.ux / best.d, y = (double)best.uy / best.d;
        return {best.ax + x, best.ay + y, hypot(x, y)};
    }

    vector<double> smallestCircle(vector<vector<int>> points) {
        shuffle(points.begin(), points.end(), rng);
        return inOrder(points);
    }
};

bool close(const vector<double>& got, double x, double y, double r) {
    return abs(got[0] - x) < 1e-6 && abs(got[1] - y) < 1e-6 && abs(got[2] - r) < 1e-6;
}

int main() {
    Solution solution;
    vector<vector<int>> example = {{0, 0}, {4, 0}, {2, 1}, {2, 4}};
    assert(close(solution.inOrder(example), 2, 1.5, 2.5));  // the dry run
    assert(close(solution.smallestCircle({{5, -3}}), 5, -3, 0));  // one point
    assert(close(solution.smallestCircle({{7, 7}, {7, 7}}), 7, 7, 0));
    assert(close(solution.smallestCircle({{0, 0}, {1, 0}, {2, 0}, {6, 0}}), 3, 0, 3));  // one line
    assert(close(solution.smallestCircle({{0, 0}, {10, 0}, {5, 1}}), 5, 0, 5));  // wide angle
    // The last point is less than 1e-7 outside the circle of the first three.
    assert(close(solution.inOrder({{-1887, -8000}, {1912, 8000}, {-7805, -2578}, {1759, 8035}}),
                 2.001601145, 2.492713578, 8222.421582478));

    // 100,000 points: a diameter, then many points well inside.
    vector<vector<int>> large = {{-10000, 0}, {10000, 0}};
    for (int i = 0; i < 99998; i++) large.push_back({i / 10 - 5000, i % 10});
    assert(close(solution.smallestCircle(large), 0, 0, 10000));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) **expected** time over the shuffle. At most 3 of the first i + 1 points fix their circle, and `p[i]` can be outside the earlier circle only if it is one of those. Each of the i + 1 points is equally likely to be last, so the `j` loop runs with chance at most 3/(i+1). In the same way, its `k` loop, of cost O(j), runs with chance at most 2/(j+1). So the whole `j` loop costs O(i) on average, and step i costs O(1) + 3/(i+1) * O(i) = O(1) on average. The worst case is O(n^3). O(n) space for the copy.

**Edge cases:** all points equal, all on one line, a wide-angle triangle.

**Follow-up:** "What if you skip the shuffle?" The answer stays correct, but can be slow. On a line of different points sorted left to right, every new point is outside: O(n^2) in total. [Erect the Fence II](https://leetcode.com/problems/erect-the-fence-ii/) (LeetCode 1924, Hard, Premium) is this task.

## Common pitfalls

1. **Naive shuffle.** `j` drawn from `[0, n - 1]` at every step is biased. Draw from `[i, n - 1]`. Drawing from `[i + 1, n - 1]` is also wrong: no element can ever stay in its place.
2. **Seeding inside the function.** `mt19937 rng(time(0));` inside `pick()` gives every call in the same second the same result. Make the generator a member and seed it once.
3. **Random comparator.** Passing a comparator that returns a coin flip to `sort` breaks its rules, which is undefined behaviour. Use `shuffle`.
4. **Wrong reservoir range.** For item i (from 1), the draw has i outcomes, `[0, i - 1]`. With `[0, i]` the first item is taken with probability 1/2 only, so the result may be no item at all.
5. **Off by one ticket.** Drawing in `[0, total]` and using `lower_bound` gives index 0 one extra ticket. Use `[1, total]` with `lower_bound`, or `[0, total - 1]` with `upper_bound`.
6. **Modulo without rejection.** `(cell - 1) % 10 + 1` on all of 1 to 49 gives each of 1 to 9 five cells, but 10 only four. Reject 41 to 49 first.
7. **Moving the slot number instead of its value.** In a virtual array, `moved[r] = lastSlot` is wrong when the last slot was changed earlier. It brings back a value that was already returned. Store `valueAt(lastSlot)`.

## Practice list

- [ ] [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) (LeetCode 380, Medium): an array plus an index map, delete by swapping with the last.
- [ ] [Generate Random Point in a Circle](https://leetcode.com/problems/generate-random-point-in-a-circle/) (LeetCode 478, Medium): reject points of the square that fall outside the circle.
- [ ] [Random Point in Non-overlapping Rectangles](https://leetcode.com/problems/random-point-in-non-overlapping-rectangles/) (LeetCode 497, Medium): weigh each rectangle by its number of integer points.
- [ ] [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) (LeetCode 215, Medium): quickselect with a random pivot.
- [ ] [Online Majority Element In Subarray](https://leetcode.com/problems/online-majority-element-in-subarray/) (LeetCode 1157, Hard): guess a random position in the range, then count its value with binary search.

## Interview questions

<details>
<summary><strong>Q1. How do you know Fisher-Yates is uniform?</strong></summary>

There are n! equally likely runs. Two different runs put different elements at the first position where their choices differ. So the n! runs give n! different orders: each order exactly once. This assumes a uniform random source.

</details>

<details>
<summary><strong>Q2. Can rand10 from rand7 have a fixed worst case number of calls?</strong></summary>

No. With at most t calls there are 7^t equally likely outcomes. A uniform result needs 7^t / 10 of them for each value, and 10 never divides a power of 7. So no fixed limit works, but long runs are very unlikely.

</details>

<details>
<summary><strong>Q3. How do you test a function that returns random results?</strong></summary>

First check that every result is valid, for example no repeated cell. Then call it many times with a fixed seed and check that each count is near its expected value, with a tolerance well above the normal random error. Better still, make the random draws an input, try all of them, and count exactly.

</details>

<details>
<summary><strong>Q4. What is the difference between Las Vegas and Monte Carlo algorithms?</strong></summary>

A Las Vegas algorithm is always correct, and only its running time is random, like quick sort with a random pivot. A Monte Carlo algorithm has a bounded running time but may answer wrongly with a small probability. With a cheap check, you can repeat a Monte Carlo algorithm until it passes: that is Las Vegas.

</details>

