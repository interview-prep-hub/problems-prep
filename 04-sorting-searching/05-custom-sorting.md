# Sorting With a Custom Order

> **Level:** Intermediate · **Priority:** T1 · **Time:** 260 min · **Read first:** [C++ and the STL](../00-start-here/04-cpp-stl-for-problem-solving.md) · **Next:** [Binary search basics](06-binary-search-basics.md)

Many problems become short once the items are in the right order. This chapter teaches how to tell C++ which order you want, and how to discover that order when the problem does not tell you.

## Quick revision

- A **comparator** `comp(a, b)` answers one question: **must `a` come before `b`?**
- Return `true` only when `a` must come strictly before `b`. For two equal items, return `false`.
- It must be a **strict weak ordering**: no item before itself, never both ways, no cycles, and ties chain together.
- `<=` in a comparator is the classic bug. It is undefined behavior, and the program can crash.
- `std::sort` makes O(n log n) comparisons and may reorder equal items. `stable_sort` keeps them in input order.
- **Multiple keys:** compare the first key. Only if it ties, compare the next. `tie` and `make_tuple` do this for you.
- **Descending for one key:** swap `a` and `b` for that key only.
- A lambda reads outside data (a count table, a rank table) through a capture such as `[&]`.
- **Sort indices** when you need original positions, or when several arrays describe the same items.
- **Sort then scan:** after sorting, related items are close together, so one pass with a little memory is enough.
- **Sort then greedy:** take items in sorted order and never go back. The order needs a proof.
- **Exchange idea:** compare "a then b" with "b then a" for two neighbors. The inequality you get is the comparator.
- Check that your rule has no cycles. The safest proof is to rewrite it as `key(a) < key(b)`.
- Before you trust a guessed order, test it against all orders on small random inputs.
- **Two chosen integers in every interval:** sort by end (equal ends: larger start first), and add each missing one as far right as possible.

## How to recognize it

If all five answers are yes, choose an order and sort.

1. Are you free to reorder the items? (You may also carry each item's old position with it.)
2. Would the problem become easy if the items were in the right order?
3. Can you decide which of two items goes first by looking only at those two (and at fixed data, such as a count table)?
4. Are those decisions consistent, with no cycle such as `a` before `b` before `c` before `a`?
5. Is n so large that trying every order is impossible, while O(n log n) is fine?

| Words in the problem | What they tell you |
|---|---|
| "sort by ..., and if two are equal, by ..." | A comparator with several keys |
| "in the order given by the string `order`" | Build a rank table: item to its position in the order |
| "keep their relative order" | `stable_sort` or `stable_partition` |
| "arrange the numbers to form the largest value" | A comparator that tries both ways of joining two items |
| "return the indices", "original positions" | Sort an array of indices |
| "minimum total cost" when you assign or schedule every item | Find the order with the exchange idea, then be greedy |
| "each item has two costs, exactly n go to each side" | Sort by the difference of the two costs |
| "cannot pass", "catches up", cars or runners on one road | Sort by position, then scan from the front |
| "k people in front are at least as tall" | Sort tallest first, then insert each person at index k |
| "closest two values", "minimum difference between any two" | Sort, then compare only neighbors |
| "any order", each task **needs** some energy to start but **uses** only that much or less | Exchange idea: largest (needed - used) first |
| "fewest integers so that every interval contains at least two" | Sort by end, then greedy from the right end |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The answer is a contiguous piece of the original array | [Sliding window](../05-core-patterns/05-sliding-window-variable.md) or [prefix sums](../05-core-patterns/06-prefix-sums.md) | Sorting destroys which items are next to each other. |
| Only the k largest or smallest items are needed | [Top K with heaps](../05-core-patterns/14-top-k-and-heaps.md) or [quickselect](03-quick-sort-and-quickselect.md) | A full sort does more work than needed. |
| The keys are letters or small integers | [Counting sort](04-non-comparison-sorts.md) | You can count each key instead of comparing items. |
| Some pairs must be in order ("course a before course b") and other pairs are free | [Topological sort](../08-graphs/06-topological-sort.md) | "No rule between them" usually does not chain like a tie, so these pairs alone give no valid comparator. |
| Items are added while you ask questions | [Ordered set patterns](../05-core-patterns/19-ordered-set-patterns.md) or a [heap](../07-trees/11-heap-from-zero.md) | Sorting again after every change is too slow. |
| Taking one item can block a better group later, as with a weight limit | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | No single order makes every early choice safe. |
| "next greater element to the right" | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | The original positions are the question, so you cannot reorder. |
| "how many pairs are out of order" | [Merge sort counting](02-merge-sort.md) | You count during the sort. The final order is not the answer. |

## 1. The idea in plain English

A teacher wants children to stand in a line. She does not tell each child a place number. She only answers one question, again and again: "Should Ana stand before Ben?" If her answers are consistent, the children can arrange themselves.

Sorting in C++ works the same way. `std::sort` decides **which** pairs to ask about. Your comparator only **answers**.

Here is a tiny example. Sort words by length, and sort words of equal length alphabetically.

```text
input:   ["pear", "fig", "kiwi", "apple", "date"]

fig   vs pear : lengths 3 and 4        -> fig first
date  vs kiwi : lengths 4 and 4, tie   -> d is before k, so date first

output:  ["fig", "date", "kiwi", "pear", "apple"]
```

## 2. Comparators and lambdas in C++

`sort(first, last, comp)` sorts the range from `first` up to, but not including, `last`. The comparator can be written in three ways.

| Form | Looks like | Use it when |
|---|---|---|
| Lambda (a function with no name, written where you need it) | `[](int a, int b) { return a > b; }` | Almost always. |
| Plain function | `bool byAge(const Person& a, const Person& b)` | Several places use the same order. |
| Struct with `operator()` | `struct ByLength { bool operator()(...) const; };` | A `set`, `map` or `priority_queue` needs a comparator type. |

A lambda starts with a **capture list** in square brackets. It says which outside variables the lambda may read.

| Capture | Meaning |
|---|---|
| `[]` | No outside variables. |
| `[&]` | Use outside variables by reference (no copy). This is the usual choice. |
| `[&count]` | Only `count`, by reference. |
| `[target]` | Only `target`, as a copy. Fine for one number, wasteful for a big table. |

Take big items, such as strings and vectors, by `const` reference. Passing them by value copies them in every comparison.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool byLastDigit(int a, int b) { return a % 10 < b % 10; }

struct ByLengthThenText {
    bool operator()(const string& a, const string& b) const {
        if (a.size() != b.size()) return a.size() < b.size();
        return a < b;
    }
};

int main() {
    vector<int> v = {31, 4, 25, 12};

    sort(v.begin(), v.end());  // default order: smallest first
    assert((v == vector<int>{4, 12, 25, 31}));

    sort(v.begin(), v.end(), greater<int>());  // largest first
    assert((v == vector<int>{31, 25, 12, 4}));

    sort(v.begin(), v.end(), byLastDigit);  // last digits 1, 2, 4, 5
    assert((v == vector<int>{31, 12, 4, 25}));

    // Closest to target first. The lambda captures target from outside.
    int target = 20;
    sort(v.begin(), v.end(), [target](int a, int b) { return abs(a - target) < abs(b - target); });
    assert((v == vector<int>{25, 12, 31, 4}));  // distances 5, 8, 11, 16

    vector<string> words = {"pear", "fig", "kiwi", "apple", "date"};
    sort(words.begin(), words.end(), ByLengthThenText());
    assert((words == vector<string>{"fig", "date", "kiwi", "pear", "apple"}));

    // A set takes the comparator as a type.
    set<string, ByLengthThenText> ordered(words.begin(), words.end());
    assert(*ordered.begin() == "fig" && *ordered.rbegin() == "apple");
    cout << "All tests passed\n";
}
```

A [priority_queue](../07-trees/11-heap-from-zero.md) reads the comparator the other way round: its top is the item that would be **last** in sorted order. That is why `greater<int>` gives you a min-heap.

## 3. Strict weak ordering, and why a wrong comparator crashes

`std::sort`, `set` and `map` all require the comparator to be a **strict weak ordering**. Say that `a` and `b` are **tied** when both `comp(a, b)` and `comp(b, a)` are false. The rules are:

| Rule | In plain words | A comparator that breaks it |
|---|---|---|
| 1. `comp(a, a)` is false | Nothing comes before itself. | `a <= b` |
| 2. Never both `comp(a, b)` and `comp(b, a)` | Two items cannot each be first. | `a.x < b.x \|\| a.y < b.y` on `(1, 2)` and `(2, 1)` |
| 3. If `a` before `b` and `b` before `c`, then `a` before `c` | No cycles. | The game rock, paper, scissors. |
| 4. If `a` ties `b` and `b` ties `c`, then `a` ties `c` | Ties form clean groups. | `a + 1 < b`: 1 ties 2, 2 ties 3, but 1 is before 3. |

"Strict" is rules 1 and 2. "Weak" means that two different items may tie, as two words of equal length do when you compare only lengths.

**Why can a bad comparator crash?** A fast sort may trust the rules and use them to skip checks. Look at this loop, which is a typical step inside a quick sort:

```text
while (comp(a[i], pivot)) i++;      // no bounds check on i
```

The **pivot** is a value from the array that the sort uses to split it. With `<`, the scan must stop when it reaches an item equal to the pivot, because `comp(pivot, pivot)` is false. With `<=`, that item does not stop it. If the remaining items are all equal to the pivot, `i` walks past the end of the array. The C++ standard calls this **undefined behavior**: anything may happen. You may get a crash, a wrong order, or a program that passes on small tests and fails on large ones.

The program below shows the runaway scan safely and checks all four rules on samples.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Tries every triple of sample items: O(n^3) calls, so use it on small samples only.
template <class T, class Comp>
bool isStrictWeakOrder(const vector<T>& items, Comp comp) {
    auto tied = [&](const T& a, const T& b) { return !comp(a, b) && !comp(b, a); };
    for (const T& a : items) {
        if (comp(a, a)) return false;  // rule 1
        for (const T& b : items) {
            if (comp(a, b) && comp(b, a)) return false;  // rule 2
            for (const T& c : items) {
                if (comp(a, b) && comp(b, c) && !comp(a, c)) return false;  // rule 3
                if (tied(a, b) && tied(b, c) && !tied(a, c)) return false;  // rule 4
            }
        }
    }
    return true;
}

// How many steps a partition scan walks before the comparator says "stop".
template <class Comp>
int scanSteps(const vector<int>& a, int pivot, Comp comp) {
    int i = 0;
    while (i < (int)a.size() && comp(a[i], pivot)) i++;  // the size check is only for this demo
    return i;
}

int main() {
    vector<int> numbers = {1, 2, 2, 3};
    assert(isStrictWeakOrder(numbers, less<int>()));
    assert(!isStrictWeakOrder(numbers, less_equal<int>()));
    assert(!isStrictWeakOrder(numbers, [](int a, int b) { return a + 1 < b; }));

    vector<pair<int, int>> points = {{1, 2}, {2, 1}};
    assert(isStrictWeakOrder(points, less<pair<int, int>>()));
    assert(!isStrictWeakOrder(points, [](const pair<int, int>& a, const pair<int, int>& b) {
        return a.first < b.first || a.second < b.second;
    }));

    // NaN ("not a number") ties with everything, so it breaks rule 4.
    vector<double> reals = {1.0, nan(""), 2.0};
    assert(!isStrictWeakOrder(reals, less<double>()));

    vector<int> equalValues = {5, 5, 5, 5};
    assert(scanSteps(equalValues, 5, less<int>()) == 0);        // stops at once
    assert(scanSteps(equalValues, 5, less_equal<int>()) == 4);  // would read past the end
    cout << "All tests passed\n";
}
```

In a `set` or a `map`, tied items count as **the same key**. If your `set<string>` compares only lengths, then inserting `"fig"` and `"cat"` stores one word. Add more keys until only truly identical items tie.

## 4. Sort by multiple keys

Think of a dictionary. It compares the first letters. Only if they match does it look at the second letters. A comparator with several keys works the same way.

Take these players. Order them by **score, highest first**. If scores tie, **age, youngest first**. If both tie, **name, A to Z**.

```text
before                 after
mia  score 90  age 25  leo  score 95  age 30   highest score
leo  score 95  age 30  bob  score 90  age 22   90, youngest
ana  score 90  age 25  ana  score 90  age 25   90, age 25, "ana" first
bob  score 90  age 22  mia  score 90  age 25
```

You can write it three ways:

1. **A chain of `if` statements.** For each key: if the two values differ, return the answer for this key.
2. **`tie`.** `tie(x, y, z)` builds a tuple of references, and tuples compare key by key. For a descending key, put `b`'s value on the left and `a`'s value on the right. `tie` cannot take a computed value such as `a.size()`; `make_tuple` can, because it copies.
3. **Several `stable_sort` passes**, from the least important key to the most important one. Each pass keeps the earlier order among items that tie.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Player {
    string name;
    int score;
    int age;
};

vector<string> names(const vector<Player>& players) {
    vector<string> result;
    for (const Player& p : players) result.push_back(p.name);
    return result;
}

int main() {
    const vector<Player> input = {{"mia", 90, 25}, {"leo", 95, 30}, {"ana", 90, 25}, {"bob", 90, 22}};
    const vector<string> expected = {"leo", "bob", "ana", "mia"};

    vector<Player> chain = input;
    sort(chain.begin(), chain.end(), [](const Player& a, const Player& b) {
        if (a.score != b.score) return a.score > b.score;  // highest first
        if (a.age != b.age) return a.age < b.age;          // youngest first
        return a.name < b.name;
    });
    assert(names(chain) == expected);

    vector<Player> tied = input;
    sort(tied.begin(), tied.end(), [](const Player& a, const Player& b) {
        // score is swapped between the two sides, so it sorts from high to low
        return tie(b.score, a.age, a.name) < tie(a.score, b.age, b.name);
    });
    assert(names(tied) == expected);

    vector<Player> passes = input;
    auto byName = [](const Player& a, const Player& b) { return a.name < b.name; };
    auto byAge = [](const Player& a, const Player& b) { return a.age < b.age; };
    auto byScore = [](const Player& a, const Player& b) { return a.score > b.score; };
    stable_sort(passes.begin(), passes.end(), byName);   // least important key first
    stable_sort(passes.begin(), passes.end(), byAge);
    stable_sort(passes.begin(), passes.end(), byScore);  // most important key last
    assert(names(passes) == expected);
    cout << "All tests passed\n";
}
```

A `pair` or a `tuple` already compares key by key, all ascending. So `vector<pair<int, string>>` needs no comparator for that order. A common trick for one descending number is to store its negative. It does not work for strings, and `-x` overflows when `x` is `INT_MIN`.

## 5. Sort indices, not values

Sometimes you need to know **where** each item came from. Or two arrays describe the same items, such as `names[i]` and `heights[i]`, and sorting one array alone would break the link. In both cases, leave the data where it is and sort a list of indices.

```text
index        0    1    2
nums        30   10   20

order      [ 1,   2,   0]    order[r] = index of the item at sorted position r
rank       [ 2,   0,   1]    rank[i]  = sorted position of the item at index i
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> sortedOrder(const vector<int>& values) {
    vector<int> order(values.size());
    iota(order.begin(), order.end(), 0);  // fills 0, 1, 2, ...
    sort(order.begin(), order.end(), [&values](int i, int j) {
        if (values[i] != values[j]) return values[i] < values[j];
        return i < j;  // equal values keep their input order
    });
    return order;
}

int main() {
    vector<int> nums = {30, 10, 20};
    vector<int> order = sortedOrder(nums);
    assert((order == vector<int>{1, 2, 0}));
    assert((nums == vector<int>{30, 10, 20}));  // the data did not move

    vector<int> rank(nums.size());
    for (int r = 0; r < (int)order.size(); r++) rank[order[r]] = r;
    assert((rank == vector<int>{2, 0, 1}));

    // Two parallel arrays: list the names from the shortest person to the tallest.
    vector<string> names = {"sam", "kim", "raj"};
    vector<int> heights = {180, 165, 172};
    string line;
    for (int i : sortedOrder(heights)) line += names[i] + " ";
    assert(line == "kim raj sam ");

    assert(sortedOrder({}).empty());
    assert((sortedOrder({5, 5}) == vector<int>{0, 1}));
    cout << "All tests passed\n";
}
```

The comparator receives two **indices**, so it must look up `values[i]`. Writing `return i < j;` alone sorts the positions and ignores the data.

## 6. Sort, then scan

After sorting, items that belong together are close to each other. Then one pass that remembers a little is enough.

Example: find the smallest difference between any two numbers. In `[8, 1, 12, 5]` you could check all pairs. After sorting, you only check neighbors.

```text
sorted:   1     5     8     12
gaps:        4     3     4          answer: 3
```

Neighbors are enough because for `a <= b <= c`, the gap `c - a` is never smaller than `b - a`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Needs at least two numbers.
long long smallestDifference(vector<int> nums) {
    sort(nums.begin(), nums.end());
    long long best = LLONG_MAX;
    for (int i = 1; i < (int)nums.size(); i++) {
        best = min(best, (long long)nums[i] - nums[i - 1]);  // can be larger than INT_MAX
    }
    return best;
}

int main() {
    assert(smallestDifference({8, 1, 12, 5}) == 3);
    assert(smallestDifference({7, 7}) == 0);
    assert(smallestDifference({INT_MAX, INT_MIN}) == 4294967295LL);
    cout << "All tests passed\n";
}
```

What you remember depends on the task:

| Task | Sort by | Remember during the scan |
|---|---|---|
| Closest two values | value | the previous value |
| Count each distinct value | value | the current value and its count |
| Merge overlapping [intervals](../05-core-patterns/09-merge-intervals.md) | start | the interval being built |
| Count car fleets (P5) | position, nearest to the target first | the latest arrival time so far |

## 7. Sort, then greedy

A **greedy** method takes the choice that looks best now and never takes it back. Sorting is what makes "best now" cheap: it is the next item in line.

Example: you have 10 coins and prices `[7, 2, 5, 1, 4]`. Buy as many items as you can.

```text
sorted prices   1   2   4   5   7
money left      9   7   3   stop: 5 > 3          answer: 3 items
```

Why is this safe? Take any best shopping list. If it skips a cheap item but holds a more expensive one, swap them. The list stays affordable and is just as long. So some best list is made of the cheapest items.

| Goal | Usual first guess |
|---|---|
| Buy or fit as many items as possible | cheapest or smallest first |
| Pick as many intervals as possible with no overlap | earliest end first |
| Pair items to maximize the number of matches | sort both lists |
| Meet deadlines | earliest deadline first |

A guess is not a proof. A 0/1 knapsack (each item is taken whole or not at all) has capacity 10 and items `(weight 6, value 7)`, `(5, 5)`, `(5, 5)`. Sorting by value per weight takes the first item and gets 7. The other two give 10. See [greedy foundations](../06-recursion-backtracking-greedy/06-greedy-foundations.md) for how to prove or break a greedy rule.

## 8. The exchange idea: how to find the right order

When the problem does not name an order, you can often calculate it. Look at only **two neighbors**.

```text
order 1:   [ items before ]  a  b  [ items after ]
order 2:   [ items before ]  b  a  [ items after ]
```

In many problems, the items before and after cost the same in both orders. So you only compare the cost of `a b` with the cost of `b a`.

**Example.** You do jobs one at a time. Job `i` takes `t[i]` minutes and costs `w[i]` for every minute that passes until it is finished. Minimize the total cost. Here `1 <= n <= 10^4` and `1 <= t[i], w[i] <= 10^4`.

Take job A with `t = 1, w = 1` and job B with `t = 10, w = 20`.

| Order | Finish times | Total cost |
|---|---|---|
| A, B | A at 1, B at 11 | 1 * 1 + 11 * 20 = 221 |
| B, A | B at 10, A at 11 | 10 * 20 + 11 * 1 = 211 |

B goes first, although it is longer. Now do the same with letters. Say the earlier jobs end at time `S`.

```text
a then b:   wa * (S + ta)  +  wb * (S + ta + tb)
b then a:   wb * (S + tb)  +  wa * (S + tb + ta)

subtract the second line from the first:    wb * ta  -  wa * tb

a first is cheaper  exactly when   ta * wb < tb * wa     (that is, ta / wa < tb / wb)
```

**Why is a local rule enough?** Start from a best order. If two neighbors in it were in the wrong order, swapping them would make the total smaller. That is impossible. So in a best order, the ratios `t / w` never decrease. Jobs with equal ratios can swap at no cost. So every order sorted by `t / w` costs the same as the best order.

This argument needs a rule with no cycles. Here that is free, because the rule says `key(a) < key(b)` with `key = t / w`. The code multiplies instead of dividing, so it uses no floating point numbers.

Test any guessed order: the program compares it with **all** orders on random small inputs.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Job {
    int t;  // minutes it takes
    int w;  // cost per minute until it is finished
};

long long totalCost(const vector<Job>& jobs) {
    long long clock = 0, total = 0;
    for (const Job& job : jobs) {
        clock += job.t;
        total += clock * job.w;
    }
    return total;
}

long long minimumCost(vector<Job> jobs) {
    sort(jobs.begin(), jobs.end(), [](const Job& a, const Job& b) {
        return (long long)a.t * b.w < (long long)b.t * a.w;  // t/w ascending, without division
    });
    return totalCost(jobs);
}

// Tries every order. Only for tiny inputs.
long long bruteForce(const vector<Job>& jobs) {
    vector<int> order(jobs.size());
    iota(order.begin(), order.end(), 0);
    long long best = LLONG_MAX;
    do {
        vector<Job> arranged;
        for (int i : order) arranged.push_back(jobs[i]);
        best = min(best, totalCost(arranged));
    } while (next_permutation(order.begin(), order.end()));
    return best;
}

int main() {
    assert(minimumCost({{1, 1}, {10, 20}}) == 211);  // "shortest first" would give 221
    assert(minimumCost({{1, 2}, {10, 3}}) == 35);    // "heaviest first" would give 52
    assert(minimumCost({{3, 1}, {1, 2}, {2, 2}}) == 14);  // 1*2 + 3*2 + 6*1
    assert(minimumCost({{4, 5}}) == 20);

    mt19937 generator(7);
    for (int round = 0; round < 200; round++) {
        vector<Job> jobs(1 + generator() % 6);
        for (Job& job : jobs) job = {int(1 + generator() % 9), int(1 + generator() % 9)};
        assert(minimumCost(jobs) == bruteForce(jobs));
    }
    cout << "All tests passed\n";
}
```

Follow these steps for a new problem:

1. Take two neighbors `a` and `b`.
2. Write the cost (or the result) for `a b` and for `b a`.
3. Remove the parts that are equal in both.
4. If you can, move everything about `a` to one side and everything about `b` to the other. Then you have a key, and there can be no cycle.
5. Test the rule against all orders on small random inputs.

## 9. Solved problems

### P1. Sort Array by Increasing Frequency ([LeetCode 1636](https://leetcode.com/problems/sort-array-by-increasing-frequency/), Easy)

**Problem:** Sort the numbers so that rarer values come first. Values that appear equally often go from larger to smaller. Values are between -100 and 100.

**Example:** `[2, 3, 1, 3, 2, 5, 3]` gives `[5, 1, 2, 2, 3, 3, 3]`. The values 5 and 1 appear once, 2 appears twice, and 3 appears three times.

**Pattern:** Sorting with custom order

**How to recognize it:** The problem states the order itself, with a main key (frequency) and a tie rule (value, descending). The main key is not stored in the item, so you compute it first.

**Brute force:** Count `a` and `b` inside the comparator, by scanning a copy of the array (the sort moves the original). Each comparison costs O(n), so the total is O(n^2 log n).

**Key idea:** Count every value once. Then let the comparator read the counts.

**Dry run:** the counts are `count[1] = 1`, `count[5] = 1`, `count[2] = 2`, `count[3] = 3`. These are some questions the comparator can be asked:

| a | b | count of a | count of b | Decided by | Goes first |
|---|---|---|---|---|---|
| 3 | 2 | 3 | 2 | the count | 2 |
| 5 | 2 | 1 | 2 | the count | 5 |
| 1 | 5 | 1 | 1 | tie, so the larger value | 5 |
| 3 | 3 | 3 | 3 | tie on both keys | neither: return false |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> frequencySort(vector<int>& nums) {
        array<int, 201> count{};  // index is value + 100, all zeros at the start
        for (int x : nums) count[x + 100]++;
        sort(nums.begin(), nums.end(), [&count](int a, int b) {
            if (count[a + 100] != count[b + 100]) return count[a + 100] < count[b + 100];
            return a > b;  // same frequency: larger value first
        });
        return nums;
    }
};

int main() {
    Solution solution;
    vector<int> example = {2, 3, 1, 3, 2, 5, 3};
    assert((solution.frequencySort(example) == vector<int>{5, 1, 2, 2, 3, 3, 3}));
    vector<int> single = {7};
    assert((solution.frequencySort(single) == vector<int>{7}));
    vector<int> negative = {-1, -2, 0, -1, -2};  // -1 and -2 tie, and -1 is larger
    assert((solution.frequencySort(negative) == vector<int>{0, -1, -1, -2, -2}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time: O(n) to count and O(n log n) comparisons of O(1) each. The count table has a fixed 201 slots, so besides the returned copy, the extra space is the O(log n) stack of the sort in common implementations.

**Edge cases:** negative values need the shift by 100 (or a hash map); all values equal; all values different.

**Follow-up:** "What if values can be any `int`?" Use an `unordered_map` for the counts. Counting is then O(n) on average.

### P2. Custom Sort String ([LeetCode 791](https://leetcode.com/problems/custom-sort-string/), Medium)

**Problem:** The string `order` lists some distinct lowercase letters in a chosen order. Rearrange the lowercase string `s` so that those letters follow that order. Letters that are not in `order` may go anywhere.

**Example:** `order = "cba"`, `s = "abcdb"` can give `"cbbad"`: first `c`, then both `b`, then `a`. The `d` is free, and here it goes last.

**Pattern:** Sorting with custom order

**How to recognize it:** "In the order given by this string" means the alphabet itself is replaced. You need a fast answer to "what is the position of this letter?".

**Brute force:** In every comparison, search `order` for both letters. That is O(m) per comparison, where m is the length of `order`.

**Key idea:** Build a **rank table** once: `rank[letter]` is its position in `order`. Letters that are missing get rank 26, so they come after all listed letters.

**Dry run:** `order = "cba"` gives `rank[c] = 0`, `rank[b] = 1`, `rank[a] = 2`, `rank[d] = 26`.

| Letter of s | a | b | c | d | b |
|---|---|---|---|---|---|
| Rank | 2 | 1 | 0 | 26 | 1 |

Sorting the letters by rank gives `c(0) b(1) b(1) a(2) d(26)`, which is `"cbbad"`.

The second solution counts letters instead of comparing.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string customSortString(string order, string s) {
        array<int, 26> rank;
        rank.fill(26);  // letters that are not listed come last
        for (int i = 0; i < (int)order.size(); i++) rank[order[i] - 'a'] = i;
        sort(s.begin(), s.end(), [&rank](char a, char b) {
            if (rank[a - 'a'] != rank[b - 'a']) return rank[a - 'a'] < rank[b - 'a'];
            return a < b;  // not required, but it makes the output predictable
        });
        return s;
    }
};

class CountingSolution {
public:
    string customSortString(string order, string s) {
        array<int, 26> count{};
        for (char c : s) count[c - 'a']++;
        string result;
        for (char c : order) {
            result.append(count[c - 'a'], c);
            count[c - 'a'] = 0;  // already written
        }
        for (int i = 0; i < 26; i++) result.append(count[i], char('a' + i));  // the rest
        return result;
    }
};

int main() {
    Solution bySorting;
    CountingSolution byCounting;
    assert(bySorting.customSortString("cba", "abcdb") == "cbbad");
    assert(byCounting.customSortString("cba", "abcdb") == "cbbad");
    assert(bySorting.customSortString("xyz", "ba") == "ab");  // no letter is listed
    assert(byCounting.customSortString("xyz", "ba") == "ab");
    assert(bySorting.customSortString("ba", "aabxab") == "bbaaax");
    assert(byCounting.customSortString("ba", "aabxab") == "bbaaax");
    cout << "All tests passed\n";
}
```

**Complexity:** with n the length of `s` and m the length of `order`: sorting is O(m + n log n) time. Counting is O(m + n) time. Both use a table of 26 entries. Sorting also needs an O(log n) stack in common implementations. Counting builds a new string of length n.

**Edge cases:** a letter of `order` that never appears in `s`; letters of `s` that are not listed.

**Follow-up:** "Which is better?" Counting, when the alphabet is small. Sorting still works when the items cannot be rebuilt from a count, for example whole records.

### P3. Reorder Data in Log Files ([LeetCode 937](https://leetcode.com/problems/reorder-data-in-log-files/), Medium)

**Problem:** Each log is an identifier followed by words, separated by single spaces. The words are either all lowercase letters (a letter-log) or all digits (a digit-log). Put letter-logs first, ordered by their words and then by identifier. Digit-logs keep their input order.

**Example:**

```text
input:  "d1 8 1", "g1 act car", "d2 3 6", "b7 act zoo", "a2 act car"
output: "a2 act car", "g1 act car", "b7 act zoo", "d1 8 1", "d2 3 6"
```

`a2` and `g1` have the same words, so the identifier decides.

**Pattern:** Sorting with custom order

**How to recognize it:** The problem gives several rules in a priority order. One of them says "keep the relative order", which asks for a **stable** step.

**Brute force:** Repeatedly pick the smallest remaining letter-log, then append the digit-logs. It is O(n^2 * L) time, where L is the length of the longest log.

**Key idea:** Split the job in two. `stable_partition` moves letter-logs to the front and keeps the order inside both groups. Then sort only the front group. The digit-logs are never touched again.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> reorderLogFiles(vector<string>& logs) {
        auto isLetterLog = [](const string& log) {
            // the first character after the identifier tells the type
            return isalpha((unsigned char)log[log.find(' ') + 1]) != 0;
        };
        auto digitStart = stable_partition(logs.begin(), logs.end(), isLetterLog);

        sort(logs.begin(), digitStart, [](const string& a, const string& b) {
            size_t spaceA = a.find(' '), spaceB = b.find(' ');
            string wordsA = a.substr(spaceA + 1), wordsB = b.substr(spaceB + 1);
            if (wordsA != wordsB) return wordsA < wordsB;
            return a.substr(0, spaceA) < b.substr(0, spaceB);  // then the identifier
        });
        return logs;
    }
};

int main() {
    Solution solution;
    vector<string> logs = {"d1 8 1", "g1 act car", "d2 3 6", "b7 act zoo", "a2 act car"};
    vector<string> expected = {"a2 act car", "g1 act car", "b7 act zoo", "d1 8 1", "d2 3 6"};
    assert(solution.reorderLogFiles(logs) == expected);

    vector<string> digitsOnly = {"z 9", "a 1"};  // must not be sorted
    assert((solution.reorderLogFiles(digitsOnly) == vector<string>{"z 9", "a 1"}));

    // The words "a" are a prefix of "a b", so they come first, whatever the identifiers are.
    vector<string> prefix = {"y a b", "z a"};
    assert((solution.reorderLogFiles(prefix) == vector<string>{"z a", "y a b"}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n * L) time, because each comparison copies and reads up to L characters. Extra space is O(n * L) for the returned copy, and `stable_partition` may use a temporary buffer.

**Edge cases:** only digit-logs; only letter-logs; identifiers that contain digits (the type depends on the words, not the identifier).

**Follow-up:** "Why not compare the string `words + " " + identifier`?" It is wrong for prefixes. In the last test, `"a z"` would be compared with `"a b y"`, and `b` is before `z`, so the longer words would wrongly come first.

### P4. Two City Scheduling ([LeetCode 1029](https://leetcode.com/problems/two-city-scheduling/), Medium)

**Problem:** There are `2n` people. `costs[i] = [a, b]` is the price of flying person `i` to city A or to city B. Send exactly `n` people to each city at the lowest total price.

**Example:** `[[10,50], [40,45], [20,60], [60,15]]` gives `90`. Send persons 0 and 2 to A (10 + 20) and persons 1 and 3 to B (45 + 15).

**Pattern:** Greedy

**How to recognize it:** Every person must be placed, each has two costs, and exactly half go to each side. People compete for the places in city A, so you need one number that says who deserves them most.

**Brute force:** Try every way to choose which n people go to A. With 100 people that is C(100, 50), about 10^29 ways.

**Key idea:** First imagine that everyone goes to B. Moving one person to A then changes the total by `a - b`. You must move exactly n people, so move the n people with the **smallest** `a - b`.

The exchange idea gives the same answer. Say `x` is in A and `y` is in B. Swapping them changes the total by `(y.a - y.b) - (x.a - x.b)`. A swap helps whenever that is negative.

**Dry run:** the differences are -40, -5, -40 and 45. Here n = 2.

| Sorted position | Person `[a, b]` | a - b | City | Price | Total |
|---|---|---|---|---|---|
| 1 | `[10, 50]` | -40 | A | 10 | 10 |
| 2 | `[20, 60]` | -40 | A | 20 | 30 |
| 3 | `[40, 45]` | -5 | B | 45 | 75 |
| 4 | `[60, 15]` | 45 | B | 15 | 90 |

Person `[40, 45]` is cheaper in A, but goes to B. Doing so loses only 5, while the others would lose 40.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int twoCitySchedCost(vector<vector<int>>& costs) {
        sort(costs.begin(), costs.end(), [](const vector<int>& x, const vector<int>& y) {
            return x[0] - x[1] < y[0] - y[1];  // costs are at most 1000, so no overflow
        });
        int n = costs.size() / 2, total = 0;
        for (int i = 0; i < n; i++) total += costs[i][0] + costs[n + i][1];
        return total;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{10, 50}, {40, 45}, {20, 60}, {60, 15}};
    assert(solution.twoCitySchedCost(example) == 90);
    vector<vector<int>> two = {{1, 100}, {2, 3}};
    assert(solution.twoCitySchedCost(two) == 4);  // 1 + 3
    vector<vector<int>> allPreferA = {{1, 2}, {1, 3}, {1, 4}, {1, 5}};
    assert(solution.twoCitySchedCost(allPreferA) == 7);  // A: 1 + 1, B: 2 + 3
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. O(log n) extra space for the sort stack in common implementations.

**Edge cases:** equal differences (any of them may go first); everyone cheaper in the same city.

**Follow-up:** "What if there are three cities with fixed capacities?" One difference per person is no longer enough. It becomes an assignment problem. Use DP over how many places each city has filled, or [min-cost flow](../08-graphs/15-network-flow.md).

### P5. Car Fleet ([LeetCode 853](https://leetcode.com/problems/car-fleet/), Medium)

**Problem:** Cars drive on one road toward `target`. Car `i` starts at `position[i]`, which is less than `target`, with `speed[i] > 0`. Starting positions are different. A car cannot pass: when it catches up, both drive on together at the slower speed. Such a group is a **fleet**, and so is a car alone. Count the fleets that arrive. Catching up exactly at the target also counts.

**Example:** `target = 20`, `position = [10, 0, 16, 4, 12]`, `speed = [1, 1, 2, 4, 4]` gives `3`.

**Pattern:** Sorting

**How to recognize it:** "Cannot pass" means a car is affected only by cars **ahead** of it. The input is in random order. Sort by position and every car's blockers have already been seen.

**Brute force:** Compare each car's time on a free road with that of every car ahead. It leads a fleet only if its time is strictly the largest. O(n^2) time, too slow for n = 100,000.

**Key idea:** A car's **time alone** is `(target - position) / speed`. Scan from the car nearest to the target. If a car's time alone is less than or equal to the arrival time of the fleet ahead, it must catch that fleet by the target, so it joins. If its time is greater, it arrives later even with a free road. So it starts a new fleet, and that fleet arrives at this car's time.

**Dry run:** the cars sorted by position, nearest to the target first:

| Position | Speed | Time alone | Arrival of the fleet ahead | New fleet? | Fleets |
|---|---|---|---|---|---|
| 16 | 2 | 2 | none | yes | 1 |
| 12 | 4 | 2 | 2 | no, 2 is not greater | 1 |
| 10 | 1 | 10 | 2 | yes | 2 |
| 4 | 4 | 4 | 10 | no | 2 |
| 0 | 1 | 20 | 10 | yes | 3 |

To avoid floating point numbers, the code keeps the distance and speed of the car that leads the current fleet. `d1 / s1 > d2 / s2` is the same test as `d1 * s2 > d2 * s1`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int carFleet(int target, vector<int>& position, vector<int>& speed) {
        vector<int> order(position.size());
        iota(order.begin(), order.end(), 0);  // indices, so that position and speed stay paired
        sort(order.begin(), order.end(), [&position](int i, int j) { return position[i] > position[j]; });

        int fleets = 0;
        long long leadDistance = 0, leadSpeed = 1;  // time 0, so the first car always starts a fleet
        for (int i : order) {
            long long distance = target - position[i];
            if (distance * leadSpeed > leadDistance * speed[i]) {  // arrives strictly later
                fleets++;
                leadDistance = distance;
                leadSpeed = speed[i];
            }
        }
        return fleets;
    }
};

int main() {
    Solution solution;
    vector<int> position = {10, 0, 16, 4, 12}, speed = {1, 1, 2, 4, 4};
    assert(solution.carFleet(20, position, speed) == 3);
    vector<int> onePosition = {3}, oneSpeed = {3};
    assert(solution.carFleet(10, onePosition, oneSpeed) == 1);
    // Both need exactly 5 hours, so they meet at the target.
    vector<int> meetPosition = {0, 5}, meetSpeed = {2, 1};
    assert(solution.carFleet(10, meetPosition, meetSpeed) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort, then O(n) for the scan. O(n) space for the index array.

**Edge cases:** one car; arrival exactly together (use `>`, not `>=`); a fast car behind a slow fleet.

**Follow-up:** "At what time does each car hit the car ahead?" That is [Car Fleet II](https://leetcode.com/problems/car-fleet-ii/), usually solved with a [monotonic stack](../05-core-patterns/12-monotonic-stack.md).

### P6. Largest Number ([LeetCode 179](https://leetcode.com/problems/largest-number/), Medium)

**Problem:** Arrange one or more non-negative integers so that writing them one after another gives the largest possible number. Return it as a string.

**Example:** `[3, 30, 34, 5, 9]` gives `"9534330"`.

**Pattern:** Sorting with custom order

**How to recognize it:** The answer is an **arrangement** of all items, and no normal order works. Sorting as numbers puts 30 before 5. Sorting as strings, largest first, puts `"30"` before `"3"` and gives `"303"` instead of `"330"`.

**Brute force:** Try all n! orders, build each string, and keep the largest. O(n! * n * d) time for numbers of up to d digits, which is impossible for n = 100.

**Key idea:** Use the exchange idea. For two neighbors, just try both: `a` goes first if `a + b > b + a` (joined as strings). Both results have the same length, so string comparison equals number comparison.

**Why there are no cycles:** let `A` be the value of `a` and `p` its number of digits. Let `B` and `q` be the same for `b`. Then:

```text
a+b > b+a
    A * 10^q + B  >  B * 10^p + A
    A * (10^q - 1)  >  B * (10^p - 1)
    A / (10^p - 1)  >  B / (10^q - 1)
```

Each side now depends on one item only. So this is a normal sort by a key, from high to low.

**Dry run:** some of the comparisons:

| a | b | a+b | b+a | Goes first |
|---|---|---|---|---|
| 3 | 30 | 330 | 303 | 3 |
| 3 | 34 | 334 | 343 | 34 |
| 5 | 34 | 534 | 345 | 5 |
| 9 | 5 | 95 | 59 | 9 |

The sorted order is `9, 5, 34, 3, 30`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string largestNumber(vector<int>& nums) {
        vector<string> parts;
        for (int x : nums) parts.push_back(to_string(x));
        sort(parts.begin(), parts.end(), [](const string& a, const string& b) {
            return a + b > b + a;  // false for ties, as the rules require
        });
        if (parts[0] == "0") return "0";  // the largest part is 0, so all parts are 0
        string result;
        for (const string& part : parts) result += part;
        return result;
    }
};

int main() {
    Solution solution;
    vector<int> example = {3, 30, 34, 5, 9};
    assert(solution.largestNumber(example) == "9534330");
    vector<int> zeros = {0, 0, 0};
    assert(solution.largestNumber(zeros) == "0");  // not "000"
    vector<int> same = {1212, 12};  // both joins give "121212": a true tie
    assert(solution.largestNumber(same) == "121212");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n * d) time, where d is the largest number of digits (at most 10), because one comparison builds and reads strings of up to 2d characters. O(n * d) space.

**Edge cases:** all zeros; a single number; numbers where one is a prefix of another, such as 3 and 30.

**Follow-up:** "And the smallest number?" Flip the comparison to `a + b < b + a`. The result may start with zeros, so ask whether that is allowed.

### P7. Queue Reconstruction by Height ([LeetCode 406](https://leetcode.com/problems/queue-reconstruction-by-height/), Medium)

**Problem:** `people[i] = [h, k]` means: a person of height `h` has exactly `k` people in front with height `h` or more. The list is shuffled. Rebuild the queue. The input always has a valid queue.

**Example:** `[[4,2], [6,1], [4,0], [5,1], [6,0]]` gives `[[4,0], [6,0], [4,2], [5,1], [6,1]]`. In front of `[4,2]` are heights 4 and 6, which makes two.

**Pattern:** Greedy

**How to recognize it:** Each item has two values, and one counts other items by the first. Short people do not change the `k` of tall people. That one-way effect tells you to place tall people first.

**Brute force:** Try every order and check all counts. O(n! * n^2) time.

**Key idea:** Sort by **height, tallest first**, and for equal heights by **k, smallest first**. Insert each person at index `k`. Everyone already placed is at least as tall, so index `k` puts exactly `k` such people in front. People inserted later are shorter, or equally tall with a larger `k`. The shorter ones do not count. The equally tall ones go behind, because their index is larger.

**Dry run:** the sorted order is `[6,0] [6,1] [5,1] [4,0] [4,2]`.

| Insert | At index | Queue after |
|---|---|---|
| `[6,0]` | 0 | `[6,0]` |
| `[6,1]` | 1 | `[6,0] [6,1]` |
| `[5,1]` | 1 | `[6,0] [5,1] [6,1]` |
| `[4,0]` | 0 | `[4,0] [6,0] [5,1] [6,1]` |
| `[4,2]` | 2 | `[4,0] [6,0] [4,2] [5,1] [6,1]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> reconstructQueue(vector<vector<int>>& people) {
        sort(people.begin(), people.end(), [](const vector<int>& a, const vector<int>& b) {
            if (a[0] != b[0]) return a[0] > b[0];  // tallest first
            return a[1] < b[1];                    // then smallest k, so that index k exists
        });
        vector<vector<int>> line;
        for (const vector<int>& person : people) line.insert(line.begin() + person[1], person);
        return line;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{4, 2}, {6, 1}, {4, 0}, {5, 1}, {6, 0}};
    vector<vector<int>> expected = {{4, 0}, {6, 0}, {4, 2}, {5, 1}, {6, 1}};
    assert(solution.reconstructQueue(example) == expected);
    vector<vector<int>> single = {{3, 0}};
    assert((solution.reconstructQueue(single) == vector<vector<int>>{{3, 0}}));
    vector<vector<int>> equalHeights = {{5, 2}, {5, 0}, {5, 1}};
    assert((solution.reconstructQueue(equalHeights) == vector<vector<int>>{{5, 0}, {5, 1}, {5, 2}}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2) time, because each of the n insertions may shift up to n people. The sort is O(n log n). O(n) space for the new list. That is fast enough for n <= 2000.

**Edge cases:** equal heights; one person.

**Follow-up:** "Can you do better than O(n^2)?" Yes. Start with n empty places and take people shortest first (equal heights: larger `k` first). Put each one in the free place that has exactly `k` free places before it. A [Fenwick tree](../12-advanced-data-structures/03-fenwick-tree.md) can find that place in O(log n), for O(n log n) in total.

### P8. Minimum Initial Energy to Finish Tasks ([LeetCode 1665](https://leetcode.com/problems/minimum-initial-energy-to-finish-tasks/), Hard)

**Problem:** `tasks[i] = [actual, minimum]`: you need at least `minimum` energy to start the task, and finishing it uses up `actual`. Do all tasks in any order. Return the smallest starting energy that makes this possible. There are up to 100,000 tasks, with `1 <= actual <= minimum <= 10^4`.

**Example:** `[[1,3], [5,6], [2,8]]` gives `9`. Start with 9 and do `[2,8]`, which leaves 7. Then do `[1,3]`, which leaves 6. That is just enough to start `[5,6]`. Starting with 8 fails: the tasks use 8 in total, so the last one would start with only what it uses, and here every task needs more than that.

**Pattern:** Greedy

**How to recognize it:** "Any order" and "minimum initial energy" mean that you choose the order. Each task has two numbers that act differently: one is **used up**, and one is only **required** at the start. With n = 100,000 you cannot try orders. So find the order with the exchange idea of section 8.

**Brute force:** Try all n! orders. For each one, walk through it and find the starting energy it needs. O(n! * n) time, which is impossible for large n.

**Key idea:** Let `gap = minimum - actual`. Do the tasks with the **largest gap first**.

Compare two neighbors `a = [a1, m1]` and `b = [a2, m2]`, where `a` has the larger or an equal gap. The energy needed at the moment the pair starts is:

```text
a then b:   max(m1, a1 + m2)
b then a:   max(m2, a2 + m1)

gap of a >= gap of b:     m1 - a1 >= m2 - a2
which can be written as:  a1 + m2 <= a2 + m1
also true:                m1      <  a2 + m1
```

Both parts of the first line are at most `a2 + m1`, which is a part of the second line. So `a` first never needs more. The tasks around the pair are not affected, because both orders use up `a1 + a2`. So you may swap neighbors in a best order until the gaps never increase, and it stays best. The rule compares one number per task, so it has no cycles.

**Dry run:** the gaps are 2, 1 and 6. To start a task, the starting energy minus the energy already used must be at least `minimum`. So the starting energy must be at least `used + minimum`.

| Task (sorted) | Gap | Used before it | used + minimum | Largest so far | Used after it |
|---|---|---|---|---|---|
| `[2,8]` | 6 | 0 | 8 | 8 | 2 |
| `[1,3]` | 2 | 2 | 5 | 8 | 3 |
| `[5,6]` | 1 | 3 | 9 | 9 | 8 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minimumEffort(vector<vector<int>>& tasks) {
        sort(tasks.begin(), tasks.end(), [](const vector<int>& a, const vector<int>& b) {
            return a[1] - a[0] > b[1] - b[0];  // largest gap first
        });
        int used = 0, start = 0;  // both are at most 10^9, so int is enough
        for (const vector<int>& task : tasks) {
            start = max(start, used + task[1]);  // so that start - used >= minimum
            used += task[0];
        }
        return start;
    }
};

int main() {
    Solution solution;
    // Doing the largest minimum first would need 10.
    vector<vector<int>> example = {{1, 3}, {5, 6}, {2, 8}};
    assert(solution.minimumEffort(example) == 9);
    vector<vector<int>> single = {{5, 9}};
    assert(solution.minimumEffort(single) == 9);
    vector<vector<int>> noGap = {{3, 3}, {4, 4}};  // the answer is all the energy used
    assert(solution.minimumEffort(noGap) == 7);
    vector<vector<int>> largest(100000, {10000, 10000});
    assert(solution.minimumEffort(largest) == 1000000000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort, then O(n) for the scan. O(log n) extra space for the sort stack in common implementations.

**Edge cases:** one task (the answer is its `minimum`); all gaps zero (the answer is the sum of `actual`); equal gaps (any order among them).

**Follow-up:** "Why not do the largest `minimum` first?" In the example the order is `[2,8], [5,6], [1,3]`. The last task needs 3 after 7 has been used, so you must start with 10. A large `minimum` is not urgent when almost all of it is used up. The gap is what you must hold but do not spend.

### P9. Set Intersection Size At Least Two ([LeetCode 757](https://leetcode.com/problems/set-intersection-size-at-least-two/), Hard)

**Problem:** Each `[start, end]` stands for all integers from `start` to `end`, both included. Choose a set of integers such that every interval contains at least two of them. Return the smallest possible size of the set. There are 1 to 3000 intervals, with `0 <= start < end <= 10^8`.

**Example:** `[[1,3], [1,4], [2,5], [3,5]]` gives `3`. The set `{2, 3, 5}` works. No set of two works: `[1,3]` would need both of them to be at most 3, and `[3,5]` would need both to be at least 3, but they are different.

**Pattern:** Interval scheduling

**How to recognize it:** "Fewest points so that every interval contains some of them" is a classic **sort by end, then greedy** problem (section 7). [Minimum Number of Arrows](../05-core-patterns/09-merge-intervals.md) is the version with one point per interval. Here each needs two. Coordinates reach 10^8, so work with the intervals and not with every integer.

**Brute force:** Try every set of integers between the smallest start and the largest end, smallest sets first. With V such integers there are 2^V sets, and one check costs up to O(n * V). V can be about 10^8.

**Key idea:** Sort by **end, smallest first**. For equal ends, sort by **start, largest first**. Visit the intervals in this order. When one has fewer than two chosen points inside, add the missing ones as far **right** as possible: `end`, or `end - 1` and `end`.

- **Why far right?** Every later interval ends at `end` or further right. So if it contains a point of the current interval, it also contains every point between that one and `end`.
- **Why is the count minimal?** Suppose that some best (smallest valid) set holds all points chosen before this step. At the first step this is true, because nothing is chosen yet. That set has at least as many other points inside this interval as you add now. Take that many of them, its rightmost ones, and move them to your new positions. No point moves left or past `end`, so no later interval loses one (first reason). Earlier intervals keep two of your old points. So the changed set is still best, and it holds your new points too. After the last step, a best set holds all your points. Your points alone are already valid, so that best set has nothing else.
- **Why only remember two points?** No chosen point is right of the current `end`. So a chosen point is inside exactly when it is at least `start`. The two largest points tell you whether you have zero, one, or at least two.
- **Why the tie rule?** An earlier interval with the same `end` lies inside the current one, so its two points are inside the current one too. In the other order, a wide one may add only `end`. Then a narrow one may add `end` again, and one point counts twice.

**Dry run:** the sorted order is `[1,3] [1,4] [3,5] [2,5]`. The value -1 means "no point yet".

| Interval | Two largest before | Inside | Add | Two largest after | Size |
|---|---|---|---|---|---|
| `[1,3]` | -1, -1 | none | 2 and 3 | 2, 3 | 2 |
| `[1,4]` | 2, 3 | both | nothing | 2, 3 | 2 |
| `[3,5]` | 2, 3 | only 3 | 5 | 3, 5 | 3 |
| `[2,5]` | 3, 5 | both | nothing | 3, 5 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int intersectionSizeTwo(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end(), [](const vector<int>& a, const vector<int>& b) {
            if (a[1] != b[1]) return a[1] < b[1];  // earliest end first
            return a[0] > b[0];                    // same end: narrowest first
        });
        int second = -1, last = -1;  // the two largest chosen points; -1 is outside every interval
        int size = 0;
        for (const vector<int>& interval : intervals) {
            int start = interval[0], end = interval[1];
            if (start <= second) continue;  // two points are already inside
            if (start <= last) {            // only one is inside, and it is left of end
                second = last;
                size += 1;
            } else {
                second = end - 1;
                size += 2;
            }
            last = end;
        }
        return size;
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{1, 3}, {1, 4}, {2, 5}, {3, 5}};
    assert(solution.intersectionSizeTwo(example) == 3);
    vector<vector<int>> single = {{0, 100000000}};
    assert(solution.intersectionSizeTwo(single) == 2);
    // Equal ends: [4,5] must go before [2,5]. The other order counts 5 twice and gives 4, too few.
    vector<vector<int>> equalEnds = {{0, 2}, {2, 5}, {4, 5}, {5, 7}};
    assert(solution.intersectionSizeTwo(equalEnds) == 5);  // two of 0, 1, 2, then 4, 5, and 6 or 7
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort, then O(n) for the scan. O(log n) extra space for the sort stack in common implementations.

**Edge cases:** equal ends; identical intervals; intervals that share only one endpoint, such as `[1,3]` and `[3,5]`.

**Follow-up:** "What if every interval needs k points?" Assume that each one holds at least k integers. Keep the same order and a list of all chosen points. For each interval, count the chosen points inside. Add the missing ones from `end` leftward, and skip integers that are already chosen.

## Common pitfalls

1. **Using `<=` or `>=`.** `return a <= b;` says an item comes before itself. This is undefined behavior. **Fix:** use `<` or `>`.
2. **Joining keys with `||`.** `return a.x < b.x || a.y < b.y;` can say both "a first" and "b first". **Fix:** compare `y` only when the `x` values are equal.
3. **Returning a difference.** `return a - b;` is `true` for every non-zero value, so it means "different", not "before". The subtraction can also overflow. **Fix:** `return a < b;`.
4. **Expecting equal items to stay in order.** `sort` gives no such promise, and a small test may hide it. **Fix:** use `stable_sort`, or add the original index as the last key.
5. **Copying in every comparison.** `[](string a, string b)` copies both strings, and `[=]` copies captured tables each time the comparator is copied. **Fix:** `const string&` and `[&]`.
6. **Using a member function as the comparator.** A non-static member function needs an object, so `sort(..., compare)` does not compile inside a class. **Fix:** use a lambda, and capture `this` if it needs members.
7. **Trusting a greedy order without a test.** An order that works on the examples may still be wrong. **Fix:** use the exchange idea, then compare with brute force.

## Practice list

- [ ] [Sort the People](https://leetcode.com/problems/sort-the-people/) (LeetCode 2418, Easy): sort indices by height.
- [ ] [Sort Integers by The Number of 1 Bits](https://leetcode.com/problems/sort-integers-by-the-number-of-1-bits/) (LeetCode 1356, Easy): two keys, the bit count and then the value.
- [ ] [Maximum Units on a Truck](https://leetcode.com/problems/maximum-units-on-a-truck/) (LeetCode 1710, Easy): take the richest boxes first.
- [ ] [Sort Characters By Frequency](https://leetcode.com/problems/sort-characters-by-frequency/) (LeetCode 451, Medium): count first, and keep equal letters together.
- [ ] [Boats to Save People](https://leetcode.com/problems/boats-to-save-people/) (LeetCode 881, Medium): sort, then pair the heaviest with the lightest if they fit.
- [ ] [Sort the Jumbled Numbers](https://leetcode.com/problems/sort-the-jumbled-numbers/) (LeetCode 2191, Medium): compute each key once, and keep ties in order.
- [ ] [The Number of Weak Characters in the Game](https://leetcode.com/problems/the-number-of-weak-characters-in-the-game/) (LeetCode 1996, Medium): choose the tie order so that one scan is enough.
- [ ] [Russian Doll Envelopes](https://leetcode.com/problems/russian-doll-envelopes/) (LeetCode 354, Hard): sort with a reversed tie rule, then find an increasing subsequence.
- [ ] [Maximum Performance of a Team](https://leetcode.com/problems/maximum-performance-of-a-team/) (LeetCode 1383, Hard): sort by efficiency, and keep the best speeds in a heap.

## Interview questions

<details>
<summary><strong>Q1. What must a comparator for std::sort guarantee?</strong></summary>

It must be a strict weak ordering. An item never comes before itself, two items never come before each other, and the order has no cycles. Ties must also chain: if a ties b and b ties c, then a ties c. If this is broken, the behavior is undefined.

</details>

<details>
<summary><strong>Q2. Why can using <= crash the program?</strong></summary>

The sort relies on the rule that an item is not before itself. For example, a partition scan can count on an item equal to the pivot to stop it. With `<=` that item does not stop the scan, so with many equal values it can leave the array. Follow-up: a passing test proves nothing, because the effect depends on the data.

</details>

<details>
<summary><strong>Q3. What is the difference between sort and stable_sort?</strong></summary>

`stable_sort` keeps items that tie in their input order, and `sort` does not promise that. Both are O(n log n) comparisons, but `stable_sort` normally uses O(n) extra memory, and without it the bound is O(n log^2 n). I use the stable one when the input order carries meaning.

</details>

<details>
<summary><strong>Q4. How do you find the right order for a greedy solution?</strong></summary>

I take two neighbors and compare the result of "a then b" with "b then a", because everything else stays the same. The inequality gives the rule. Then I check that it has no cycles, usually by turning it into a key for each item. Follow-up: when the other items do not stay the same, this argument fails, and I look at DP.

</details>
