# Backtracking: Subsets

> **Level:** Intermediate · **Priority:** T1 · **Time:** 240 min · **Read first:** [Recursion from zero](01-recursion-from-zero.md) · **Next:** [Backtracking: permutations and combinations](03-backtracking-permutations-combinations.md)

Backtracking is a way to try every possible choice with recursion, one decision at a time. This chapter teaches it on the simplest family of problems: choosing some items from a list. The same few lines of code are the base of the next two chapters.

## Quick revision

- A **subset** is a group made by taking some of the items, possibly none or all. Order inside the group does not matter.
- n different items have **2^n** subsets, because each item is either in or out. Without the empty one, there are `2^n - 1`.
- **Backtracking** is: **choose**, **explore** (call yourself), **unchoose** (undo the choice).
- **Include or exclude style:** call `i` decides about item `i`. Two branches. Record the answer when `i == n`.
- **For-loop style:** a call picks which item comes next, from index `start` onwards. Record the answer in **every** call. Recurse with `i + 1`.
- Record a **copy** of the current group, because you will keep changing the original.
- Listing all subsets costs **O(n * 2^n)** time: 2^n subsets, up to n items each.
- Extra space, without the output, is **O(n)**: the current group and the recursion stack.
- **Duplicates:** sort first. In the for-loop, `if (i > start && nums[i] == nums[i - 1]) continue;`
- **Duplicates, include or exclude style:** when you say no to a value, say no to all its copies.
- **Bitmask:** each number from `0` to `2^n - 1` is one subset. Item `i` is in when `(mask >> i) & 1` is 1.
- If you only need a value such as a sum, an XOR or an OR, **pass it as a parameter**. Then there is nothing to undo.
- A limit such as **n <= 20** is a strong hint that trying all subsets is allowed.
- Drop a partial group for breaking a rule only if no later choice can repair it.
- In C++, `2^n` means XOR, not power. Write `1 << n`.

## How to recognize it

Ask these four questions. If all four answers are yes, think of subset backtracking.

1. Can you describe a candidate answer as **one small decision per item**, such as take it or leave it?
2. Does **order not matter** in the chosen group? Is `{1, 2}` the same answer as `{2, 1}`?
3. Is **n small**, about 20 or less?
4. Do you have to **look at the groups themselves**? Either the problem asks you to list them, or its rule ties the chosen items together, so that you cannot judge an item alone.

| Words in the problem | What they tell you |
|---|---|
| "return all subsets", "power set" | Generate every subset. This is the plain template. |
| "may contain duplicates" with "must not contain duplicate subsets" | Sort, then skip equal values at the same level |
| "each letter can be lowercase or uppercase" | Two choices at some positions, one choice at the others |
| "choose some of the strings (or numbers)", and the length limit is tiny | One take or leave decision for each item |
| "subsequence" with `n <= 20`, where only the chosen items matter | A subsequence is a subset of positions, kept in their order |
| "for every subset, compute ... and return the sum" | Enumerate and carry the value down. Also look for a formula. |
| "number of subsets with the maximum (or a given) value" | Enumerate and count at the end of each path |
| "maximum length (or score) you can get by picking" with a conflict rule | Search the subsets, and skip a branch as soon as the rule breaks |
| Items share a supply with several copies, such as letters or stock | Keep the free counts: subtract to take, add back to undo |
| "net change is zero" for the whole chosen group | A later choice can repair it, so check at the leaf |
| `n <= 12`, `n <= 16`, `n <= 20` | 2^n is small enough: about 4,000, 65,000 and 1,000,000 |

### What the size of n allows

| n | Number of subsets | What to think of |
|---|---|---|
| up to 20 | about 1 million | Any style in this chapter |
| about 25 | about 33 million | Only if each subset costs O(1), so carry values down or reuse earlier masks |
| about 40 | about 1 trillion | [Meet in the middle](08-meet-in-the-middle.md): split into two halves |
| 100 or more | far too many | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md), greedy or math. Listing is impossible. |

These are rough guides, not exact rules. The time limit and the work per subset also count.

```mermaid
flowchart TD
    A{"Must the answer be an unbroken piece?"} -->|yes| B["Sliding window or prefix sums"]
    A -->|no| C{"Does the order of the chosen items matter?"}
    C -->|yes| D["Permutations"]
    C -->|no| E{"Is n about 20 or less?"}
    E -->|yes| F["Subsets: backtracking or bitmask"]
    E -->|"about 40"| G["Meet in the middle"]
    E -->|large| H["DP, greedy or a formula"]
```

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "all arrangements", "all orderings" | [Permutations](03-backtracking-permutations-combinations.md) | `[1, 2]` and `[2, 1]` are different answers. |
| "exactly k items", "numbers that add up to target", "may reuse a number" | [Combinations](03-backtracking-permutations-combinations.md) | Same family, with an extra stop rule or a different next index. Learn this chapter first. |
| Placing queens, filling a grid, cutting a string into valid parts | [Constraint search](04-backtracking-constraint-search.md) | Most of the work is rejecting bad choices early. |
| "subarray" or "substring" | [Sliding window](../05-core-patterns/05-sliding-window-variable.md) or [prefix sums](../05-core-patterns/06-prefix-sums.md) | The piece has no gaps. There are only about n^2 / 2 pieces, not 2^n. |
| "can some subset reach sum S?" with large n and small S | [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md) | Many subsets share the same sum, so you only remember which sums are reachable. |
| The same subproblem comes back again and again, and n is at most about 20 | [Bitmask DP](../09-dynamic-programming/12-bitmask-dp.md) | DP (dynamic programming) stores the answer for each mask, so it is computed once. |
| A simple rule says which items are best, such as "take the k largest" | [Greedy](06-greedy-foundations.md) | There is no need to try other groups. |
| A total over all subsets, and n is huge | [Contribution technique](../05-core-patterns/18-contribution-technique.md) | Count in how many subsets each item matters, instead of listing them. |
| "longest increasing subsequence" with n in the thousands | [LIS DP](../09-dynamic-programming/06-longest-increasing-subsequence.md) | Only the last chosen value matters, so DP can merge many subsets. |

## 1. The idea in plain English

You are packing a small bag. On the table are a **book**, a **camera** and a **snack**. You look at each thing once and say yes or no. Every different list of yes and no answers gives a different bag.

With two items, `1` and `2`, there are four bags:

| Take 1? | Take 2? | Subset |
|---|---|---|
| yes | yes | `[1, 2]` |
| yes | no | `[1]` |
| no | yes | `[2]` |
| no | no | `[]` |

Three words are easy to mix up. Take the array `[1, 2, 3]`.

| Word | Meaning | Example | Not an example |
|---|---|---|---|
| Subarray | A part with no gaps | `[2, 3]` | `[1, 3]` |
| Subsequence | Skip any items, keep the order | `[1, 3]` | `[3, 1]` |
| Subset | Pick any items, order does not matter | `{3, 1}`, the same as `{1, 3}` | `{1, 4}` |

When you pick from an array, every subset can be written as exactly one subsequence of positions: list the picked positions from left to right. That is why this chapter's code always moves forward through the array.

## 2. Counting: why there are 2^n subsets

Each item has 2 choices: in or out. The choices are independent, so you multiply them. For 3 items that is `2 * 2 * 2 = 8`.

Another way to see it: adding one new item **doubles** the number of subsets. You keep every old subset, and you also get a copy of each one with the new item added.

```text
no items     []
add 1        []  [1]
add 2        []  [1]  [2]  [1,2]
add 3        []  [1]  [2]  [1,2]  [3]  [1,3]  [2,3]  [1,2,3]
```

Facts that interviewers expect you to know:

| Question | Answer | Why |
|---|---|---|
| Subsets of n different items | `2^n` | 2 choices for each item |
| Non-empty subsets | `2^n - 1` | Remove the empty one |
| In how many subsets does one item appear? | `2^(n-1)` | Fix it as "in". The other n - 1 items are free. |
| Total number of items over all subsets | `n * 2^(n-1)` | n items, each in `2^(n-1)` subsets |
| Different subsets when values repeat | Product of `(count + 1)` over the different values | For each value you choose how many copies: 0 up to count |

For `[1, 2, 2]`, the value 1 appears once and the value 2 appears twice. So there are `(1 + 1) * (2 + 1) = 6` different subsets.

The numbers grow very fast. 2^10 is 1,024. 2^20 is about a million. 2^30 is about a billion. Each extra item doubles the work.

## 3. Backtracking: choose, explore, unchoose

**Backtracking** is a recursive search that builds an answer one choice at a time. After it has explored everything that follows from a choice, it undoes the choice and tries the next one.

It is like trying on clothes with one mirror. You put on a shirt and look. You take it off before you try the next shirt.

### The decision tree

Draw the choices as a tree. This is the **decision tree**: each point (a **node**) is one call, and each line is one choice. For `[1, 2, 3]`, call `i` decides about the item at index `i`. A node with no choices left is a **leaf**.

```text
                                   i=0  []
                    take 1 /                      \ skip 1
                 i=1  [1]                             i=1  []
          take 2 /        \ skip 2             take 2 /        \ skip 2
        i=2 [1,2]          i=2 [1]           i=2 [2]            i=2 []
      take 3 / \ skip     take / \ skip     take / \ skip     take / \ skip
        [1,2,3] [1,2]     [1,3]   [1]       [2,3]   [2]         [3]   []
```

There are 3 levels of choices and 2^3 = 8 leaves. Every leaf is a different subset.

### The universal template

Almost every backtracking solution has this shape:

```text
explore(state):
    if the state is a complete answer:
        record a copy of it
        return
    for each choice that is allowed now:
        choose      (change the state)
        explore(the new state)
        unchoose    (change the state back, exactly)
```

To fill it in for a new problem, answer four questions:

| Question | For subsets |
|---|---|
| What is the **state**? | The group chosen so far (`path`), and where you are in the array |
| What are the **choices**? | Take or skip the current item |
| When do you **record**? | When every item has been decided |
| Which choices can you **skip**? | None here. Later: duplicates and broken rules. |

### Watch the state change

This program records every subset of `[1, 2]` and prints each change of `path`. Read the output slowly. The indentation shows the depth of the recursion.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

string show(const vector<int>& path) {
    string text = "[";
    for (int i = 0; i < (int)path.size(); i++) {
        if (i > 0) text += ",";
        text += to_string(path[i]);
    }
    return text + "]";
}

void explore(const vector<int>& nums, int i, vector<int>& path, vector<vector<int>>& result) {
    string indent(2 * i, ' ');
    if (i == (int)nums.size()) {  // every item has been decided
        cout << indent << "record   " << show(path) << "\n";
        result.push_back(path);  // push_back stores a copy
        return;
    }
    path.push_back(nums[i]);  // choose
    cout << indent << "choose " << nums[i] << " " << show(path) << "\n";
    explore(nums, i + 1, path, result);  // explore with nums[i]
    path.pop_back();                     // unchoose: path is as it was before
    cout << indent << "undo " << nums[i] << "   " << show(path) << "\n";
    explore(nums, i + 1, path, result);  // explore without nums[i]
}

int main() {
    vector<int> path;
    vector<vector<int>> result;
    explore({1, 2}, 0, path, result);
    assert((result == vector<vector<int>>{{1, 2}, {1}, {2}, {}}));
    assert(path.empty());  // every choice was undone
}
```

```text output
choose 1 [1]
  choose 2 [1,2]
    record   [1,2]
  undo 2   [1]
    record   [1]
undo 1   []
  choose 2 [2]
    record   [2]
  undo 2   []
    record   []
```

### Why unchoose is needed

All calls share **one** `path`. When a call returns, its parent expects `path` to be exactly as the parent left it. If you forget `pop_back()`, the item stays inside, and every later answer contains choices that you never made.

The rule is: **every change made before a recursive call is reversed after it.** If you push, pop. If you add to a sum, subtract. If you mark something as used, unmark it.

### Or pass a copy and undo nothing

If the state is small, pass it as a **value parameter**. Each call then has its own copy. Here `^` is XOR, a bit operation that [P1](#p1-sum-of-all-subset-xor-totals-leetcode-1863-easy) explains.

```cpp snippet
// The XOR so far is a parameter. The caller's value never changes.
explore(nums, i + 1, currentXor ^ nums[i]);  // take nums[i]
explore(nums, i + 1, currentXor);            // skip nums[i]
```

| State | How to keep it | Why |
|---|---|---|
| A sum, an XOR, an OR, a count, a bitmask | Value parameter | Copying one number is O(1), and there is no undo to forget |
| A `vector` or a `string` | One shared object passed by reference, then undo | Copying it in every call costs up to O(n) each time |

## 4. Two styles: include or exclude, and the for-loop

There are two standard ways to write the same search. Learn both. Interviewers accept either, and some problems fit one much better.

**Style 1, include or exclude.** The question in each call is "do I take item `i`?" You saw it in section 3.

**Style 2, the for-loop.** The question in each call is "which item do I add **next**?" You may only add items from index `start` onwards, so you never build the same group in two orders. Here every node of the tree is already a finished subset.

```text
[]
|-- [1]                 chose index 0, may continue from index 1
|    |-- [1,2]
|    |    `-- [1,2,3]
|    `-- [1,3]
|-- [2]                 chose index 1, may continue from index 2
|    `-- [2,3]
`-- [3]                 chose index 2, nothing left
```

| | Include or exclude | For-loop |
|---|---|---|
| One level of the tree means | One item gets a yes or no | One more item is in the group |
| Branches from a node | 2 | One for each index from `start` to the end |
| Record the answer | Only at the leaves | At every node |
| Number of calls for n items | `2^(n+1) - 1` | `2^n` |
| Depth of the recursion | Always n + 1 calls | Group size + 1 calls |
| Good for | A value carried down, or positions with different choices | Skipping duplicates, "pick k items", conflict rules |

Both styles in one program. Compare the order of the subsets in the two main `assert`s.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Style 1: decide about nums[i].
void includeExclude(const vector<int>& nums, int i, vector<int>& path, vector<vector<int>>& result) {
    if (i == (int)nums.size()) {
        result.push_back(path);
        return;
    }
    path.push_back(nums[i]);
    includeExclude(nums, i + 1, path, result);
    path.pop_back();
    includeExclude(nums, i + 1, path, result);
}

// Style 2: path is a finished subset. Try every possible next item.
void forLoop(const vector<int>& nums, int start, vector<int>& path, vector<vector<int>>& result) {
    result.push_back(path);
    for (int i = start; i < (int)nums.size(); i++) {
        path.push_back(nums[i]);
        forLoop(nums, i + 1, path, result);  // i + 1: only items to the right of nums[i]
        path.pop_back();
    }
}

int main() {
    vector<int> nums = {1, 2, 3}, path;

    vector<vector<int>> first;
    includeExclude(nums, 0, path, first);
    assert((first == vector<vector<int>>{{1, 2, 3}, {1, 2}, {1, 3}, {1}, {2, 3}, {2}, {3}, {}}));

    vector<vector<int>> second;
    forLoop(nums, 0, path, second);
    assert((second == vector<vector<int>>{{}, {1}, {1, 2}, {1, 2, 3}, {1, 3}, {2}, {2, 3}, {3}}));

    vector<vector<int>> none;
    forLoop({}, 0, path, none);
    assert((none == vector<vector<int>>{{}}));  // no items: only the empty subset
    cout << "All tests passed\n";
}
```

This changes the template of section 3 a little: every state is a complete answer, so you record it and do **not** return. No `if` is needed to stop, because the loop runs zero times when `start` equals n.

**Cost of both.** There are 2^n answers, and copying one takes up to n steps. So the time is O(n * 2^n). Besides the output, you need O(n) space for `path` and the recursion stack. No method can list all subsets faster, because the output itself has `n * 2^(n-1)` numbers.

## 5. Duplicates: sort, then skip

Now the values may repeat: `nums = [1, 2, 2]`. The plain template treats the two 2s as different items. It builds `[2]` twice and `[1, 2]` twice.

Label the copies `2a` and `2b`:

```text
[]
|-- [1]
|    |-- [1,2a]
|    |    `-- [1,2a,2b]
|    `-- [1,2b]          same values as [1,2a]: skip this whole branch
|-- [2a]
|    `-- [2a,2b]
`-- [2b]                 same values as [2a]: skip this whole branch
```

Look at two branches that start at the **same node**. If they add equal values, the second one is useless. The first one (`2a`) can still use every item that the second one (`2b`) can use, and more.

**Step 1: sort**, so that equal values are neighbours. **Step 2:** in the loop, skip a value that equals the one just tried at this node.

```cpp snippet
for (int i = start; i < (int)nums.size(); i++) {
    // i > start: an equal value was already tried as the next item of this same path
    if (i > start && nums[i] == nums[i - 1]) continue;
    path.push_back(nums[i]);
    explore(nums, i + 1, path, result);
    path.pop_back();
}
```

The condition is `i > start`, not `i > 0`. At `i == start`, the item is the first choice of this node. It may equal `nums[i - 1]`, but that copy was chosen **higher up** in the tree. Taking the second copy there is how you get `[2, 2]`.

### Why this gives every subset exactly once

Think of a block of equal values after sorting, such as the 2s at indexes 1 and 2.

- The **first** copy you take from a block is always the leftmost one. To take a later one first, you must have `i > start` with an equal value on its left, and that is skipped.
- Each **next** copy you take from the block is the one directly after the previous one. Jumping over a copy is skipped for the same reason.

So you can only take the **first k copies** of a block. The test never blocks that: the first copy differs from its left neighbour, and each next copy sits at `i == start`. So for each k from 0 to the block size there is exactly one way. No subset appears twice, and none is lost.

### The same rule in include or exclude style

Here the rule reads: **if you say no to a value, say no to all its copies.** Otherwise "no to `2a`, yes to `2b`" repeats "yes to `2a`, no to `2b`".

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// nums must be sorted.
void explore(const vector<int>& nums, int i, vector<int>& path, vector<vector<int>>& result) {
    if (i == (int)nums.size()) {
        result.push_back(path);
        return;
    }
    path.push_back(nums[i]);
    explore(nums, i + 1, path, result);
    path.pop_back();

    int next = i + 1;
    while (next < (int)nums.size() && nums[next] == nums[i]) next++;  // no copy may be taken now
    explore(nums, next, path, result);
}

vector<vector<int>> uniqueSubsets(vector<int> nums) {
    sort(nums.begin(), nums.end());
    vector<int> path;
    vector<vector<int>> result;
    explore(nums, 0, path, result);
    return result;
}

int main() {
    assert((uniqueSubsets({2, 1, 2}) == vector<vector<int>>{{1, 2, 2}, {1, 2}, {1}, {2, 2}, {2}, {}}));
    assert(uniqueSubsets({5, 5, 5, 5}).size() == 5);  // take 0, 1, 2, 3 or 4 copies
    assert(uniqueSubsets({1, 2, 3}).size() == 8);     // no duplicates: nothing is skipped
    assert(uniqueSubsets({}).size() == 1);
    cout << "All tests passed\n";
}
```

You could also generate everything and put the sorted subsets into a `set`. That works, but it still does all the repeated work. With 10 equal values it builds 1,024 subsets to keep 11.

## 6. Subsets by bitmask

A **bitmask** is a number whose bits are used as yes or no flags. A **bit** is one binary digit. Bit 0 is the rightmost one. If you need binary from zero, read [Bit manipulation](../05-core-patterns/17-bit-manipulation.md).

With n items, count from `0` to `2^n - 1`. Bit `i` of the number says whether `nums[i]` is in the subset. For `nums = [1, 2, 3]`:

| mask | Binary (bit 2, 1, 0) | Subset |
|---|---|---|
| 0 | `000` | `[]` |
| 1 | `001` | `[1]` |
| 2 | `010` | `[2]` |
| 3 | `011` | `[1, 2]` |
| 4 | `100` | `[3]` |
| 5 | `101` | `[1, 3]` |
| 6 | `110` | `[2, 3]` |
| 7 | `111` | `[1, 2, 3]` |

Every pattern of 3 bits appears exactly once, so every subset appears exactly once.

| You want | Code |
|---|---|
| The number of subsets | `1 << n` |
| Is item `i` in the subset? | `(mask >> i) & 1` |
| The size of the subset | `__builtin_popcount(mask)` (a GCC function that counts the 1 bits) |
| The index of the lowest item in it (`mask > 0`) | `__builtin_ctz(mask)` (counts the 0 bits at the right end) |
| The subset without its lowest item | `mask & (mask - 1)` |

The last two rows give a useful speed-up. To get the sum of every subset, do not add up each one from nothing. Remove the lowest item, look up the sum of that smaller mask (a smaller number, so already done), and add the item back.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// n must be at most 30, because 1 << 31 does not fit in int. Memory runs out earlier.
vector<vector<int>> subsetsByMask(const vector<int>& nums) {
    int n = (int)nums.size();
    vector<vector<int>> result;
    for (int mask = 0; mask < (1 << n); mask++) {
        vector<int> subset;
        for (int i = 0; i < n; i++) {
            if ((mask >> i) & 1) subset.push_back(nums[i]);
        }
        result.push_back(subset);
    }
    return result;
}

// sums[mask] is the sum of that subset. O(1) work for each mask.
vector<long long> allSubsetSums(const vector<int>& nums) {
    int n = (int)nums.size();
    vector<long long> sums(1 << n, 0);
    for (int mask = 1; mask < (1 << n); mask++) {
        int lowest = __builtin_ctz(mask);
        sums[mask] = sums[mask & (mask - 1)] + nums[lowest];
    }
    return sums;
}

int main() {
    assert((subsetsByMask({1, 2, 3}) ==
            vector<vector<int>>{{}, {1}, {2}, {1, 2}, {3}, {1, 3}, {2, 3}, {1, 2, 3}}));
    assert((subsetsByMask({}) == vector<vector<int>>{{}}));
    assert((allSubsetSums({5, 1, 6}) == vector<long long>{0, 5, 1, 6, 6, 11, 7, 12}));
    assert(allSubsetSums({2000000000, 2000000000}).back() == 4000000000LL);  // needs long long
    cout << "All tests passed\n";
}
```

| | Recursion | Bitmask loop |
|---|---|---|
| Time to list all subsets | O(n * 2^n) | O(n * 2^n) |
| Stopping a bad branch early | Easy: do not recurse | Hard: the loop visits every mask |
| Skipping duplicates | One `if` after sorting | Awkward |
| Three or more choices per item | Easy | A bitmask holds only yes or no |
| Using a subset as an array index | Not natural | Natural. This leads to [bitmask DP](../09-dynamic-programming/12-bitmask-dp.md). |

## 7. Solved problems

### P1. Sum of All Subset XOR Totals ([LeetCode 1863](https://leetcode.com/problems/sum-of-all-subset-xor-totals/), Easy)

**Problem:** The XOR total of a group is the XOR of all its numbers, and 0 for an empty group. Return the sum of the XOR totals of all subsets of `nums`. The array has at most 12 numbers, each from 1 to 20.

**Example:** `nums = [1,3]` gives `6`. The totals of `[]`, `[1]`, `[3]` and `[1,3]` are 0, 1, 3 and 2. (**XOR** compares bits and gives 1 where they differ: `01 XOR 11 = 10`, which is 2.)

**Pattern:** Backtracking: subsets

**How to recognize it:** "All subsets" and a tiny length limit. You do not need the subsets themselves, only one number from each.

**Brute force:** Build every subset as a list, then XOR its items. O(n * 2^n) time and wasted copies.

**Key idea:** Use include or exclude, and carry the XOR so far as a parameter. At a leaf, that parameter is the total of one subset. Each call returns the sum over all leaves below it.

**Dry run:** on `[1,3]`, in the order in which the calls finish.

| i | Subset so far | currentXor | Returns |
|---|---|---|---|
| 2 | `[1,3]` | 2 | 2 (leaf) |
| 2 | `[1]` | 1 | 1 (leaf) |
| 1 | `[1]` | 1 | 2 + 1 = 3 |
| 2 | `[3]` | 3 | 3 (leaf) |
| 2 | `[]` | 0 | 0 (leaf) |
| 1 | `[]` | 0 | 3 + 0 = 3 |
| 0 | `[]` | 0 | 3 + 3 = 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int subsetXORSum(vector<int>& nums) {
        return explore(nums, 0, 0);
    }

private:
    int explore(const vector<int>& nums, int i, int currentXor) {
        if (i == (int)nums.size()) return currentXor;
        // currentXor is a copy in each call, so there is nothing to undo.
        return explore(nums, i + 1, currentXor ^ nums[i]) + explore(nums, i + 1, currentXor);
    }
};

// The follow-up formula: (OR of all numbers) * 2^(n - 1). nums must not be empty.
int byFormula(const vector<int>& nums) {
    int allOr = 0;
    for (int x : nums) allOr |= x;
    return allOr << ((int)nums.size() - 1);
}

int main() {
    Solution solution;
    vector<int> a = {1, 3}, b = {5, 1, 6}, c = {7}, d = {2, 2}, e = {3, 4, 5, 6, 7, 8};
    assert(solution.subsetXORSum(a) == 6);
    assert(solution.subsetXORSum(b) == 28);
    assert(solution.subsetXORSum(c) == 7);    // subsets [] and [7]
    assert(solution.subsetXORSum(d) == 4);    // equal values still count as different items
    assert(solution.subsetXORSum(e) == 480);
    for (vector<int> nums : {a, b, c, d, e}) assert(byFormula(nums) == solution.subsetXORSum(nums));
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^n) time, because there are `2^(n+1) - 1` calls and each does O(1) work. O(n) space for the recursion stack.

**Edge cases:** one element; equal values, which are still counted as separate subsets.

**Follow-up:** "Can you do it in O(n)?" Look at one bit. If no number has it, no total has it. If some number `x` has it, pair each subset without `x` with the same subset plus `x`. Adding `x` flips the bit, so exactly one of each pair has it on. So the bit is on in `2^(n-1)` subsets. The answer is `(OR of all numbers) * 2^(n-1)`.

### P2. Subsets ([LeetCode 78](https://leetcode.com/problems/subsets/), Medium)

**Problem:** Given at most 10 **different** integers, return all of their subsets, in any order.

**Example:** `nums = [1,2,3]` gives 8 subsets: `[]`, `[1]`, `[2]`, `[3]`, `[1,2]`, `[1,3]`, `[2,3]`, `[1,2,3]`.

**Pattern:** Backtracking: subsets

**How to recognize it:** "Return all subsets" (also called the power set). The values are different, so no duplicate handling is needed. The limit of 10 confirms that exponential time is expected.

**Key idea:** Use the for-loop style. Every call holds a finished subset, so record it at once. Then extend it with each later item.

**Dry run:** on `[1,2,3]`. Rows are calls, in the order in which they start.

| Call | start | Records | Items it can add next |
|---|---|---|---|
| 1 | 0 | `[]` | 1, 2, 3 |
| 2 | 1 | `[1]` | 2, 3 |
| 3 | 2 | `[1,2]` | 3 |
| 4 | 3 | `[1,2,3]` | none |
| 5 | 3 | `[1,3]` | none |
| 6 | 2 | `[2]` | 3 |
| 7 | 3 | `[2,3]` | none |
| 8 | 3 | `[3]` | none |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> subsets(vector<int>& nums) {
        vector<vector<int>> result;
        vector<int> path;
        explore(nums, 0, path, result);
        return result;
    }

private:
    void explore(const vector<int>& nums, int start, vector<int>& path, vector<vector<int>>& result) {
        result.push_back(path);  // every node of this tree is a subset
        for (int i = start; i < (int)nums.size(); i++) {
            path.push_back(nums[i]);
            explore(nums, i + 1, path, result);
            path.pop_back();
        }
    }
};

// The same answer without recursion: each new item doubles the list.
vector<vector<int>> byDoubling(const vector<int>& nums) {
    vector<vector<int>> result = {{}};
    for (int x : nums) {
        int oldSize = (int)result.size();  // fix it now, because the list grows in the loop
        for (int i = 0; i < oldSize; i++) {
            vector<int> bigger = result[i];
            bigger.push_back(x);
            result.push_back(bigger);
        }
    }
    return result;
}

int main() {
    Solution solution;
    vector<int> nums = {1, 2, 3};
    assert((solution.subsets(nums) ==
            vector<vector<int>>{{}, {1}, {1, 2}, {1, 2, 3}, {1, 3}, {2}, {2, 3}, {3}}));
    assert((byDoubling(nums) ==
            vector<vector<int>>{{}, {1}, {2}, {1, 2}, {3}, {1, 3}, {2, 3}, {1, 2, 3}}));
    vector<int> one = {0};
    assert((solution.subsets(one) == vector<vector<int>>{{}, {0}}));  // 0 is a normal value
    vector<int> ten = {-5, -4, -3, -2, -1, 0, 1, 2, 3, 4};
    vector<vector<int>> all = solution.subsets(ten);
    assert(all.size() == 1024);
    assert((set<vector<int>>(all.begin(), all.end()).size() == 1024));  // all different
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time, because there are 2^n calls and copying a subset costs up to n. O(n) extra space for `path` and the stack. The output takes O(n * 2^n).

**Edge cases:** the empty subset must be in the answer; negative numbers and 0 need no special care.

**Follow-up:** "Without recursion?" Use `byDoubling` above, or the bitmask loop of section 6.

### P3. Letter Case Permutation ([LeetCode 784](https://leetcode.com/problems/letter-case-permutation/), Medium)

**Problem:** A string of at most 12 letters and digits is given. Each letter may be written in lowercase or uppercase. Return all strings you can make.

**Example:** `s = "a1b2"` gives `"a1b2"`, `"a1B2"`, `"A1b2"`, `"A1B2"`. There are 2 letters, so 2^2 = 4 strings.

**Pattern:** Backtracking: subsets

**How to recognize it:** Each letter has two independent options. It is a subset problem in disguise: you choose **which letters are uppercase**. Despite the title, nothing is reordered, so it is not about permutations.

**Key idea:** Walk over the positions. A letter gives two branches. A digit gives one. When you pass the end, record the string.

```text
position 0 'a'            a                      A
position 1 '1'            a1                     A1
position 2 'b'       a1b      a1B           A1b      A1B
position 3 '2'       a1b2     a1B2          A1b2     A1B2
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> letterCasePermutation(string s) {
        vector<string> result;
        explore(s, 0, result);
        return result;
    }

private:
    void explore(string& s, int i, vector<string>& result) {
        if (i == (int)s.size()) {
            result.push_back(s);
            return;
        }
        unsigned char c = s[i];
        if (isdigit(c)) {  // only one choice, so no branching
            explore(s, i + 1, result);
            return;
        }
        // No undo needed: both branches set s[i] themselves, whatever was there before.
        s[i] = (char)tolower(c);
        explore(s, i + 1, result);
        s[i] = (char)toupper(c);
        explore(s, i + 1, result);
    }
};

int main() {
    Solution solution;
    assert((solution.letterCasePermutation("a1b2") == vector<string>{"a1b2", "a1B2", "A1b2", "A1B2"}));
    assert((solution.letterCasePermutation("3z4") == vector<string>{"3z4", "3Z4"}));
    assert((solution.letterCasePermutation("123") == vector<string>{"123"}));      // no letters
    assert((solution.letterCasePermutation("Ab") == vector<string>{"ab", "aB", "Ab", "AB"}));  // starts uppercase
    assert(solution.letterCasePermutation("abcdefghijkl").size() == 4096);
    cout << "All tests passed\n";
}
```

**Complexity:** Let L be the number of letters and n the length. O(n * 2^L) time, because there are 2^L results, and each costs at most n steps to reach and n to copy. O(n) extra space for the recursion stack.

**Edge cases:** no letters, so the answer is the input alone; uppercase letters in the input.

**Follow-up:** "Use bits instead." Loop a mask from 0 to `2^L - 1`, where bit `j` says whether letter number `j` is uppercase. Also, in ASCII the two cases of a letter differ only in the bit worth 32, so `s[i] ^= 32` flips the case of a letter.

### P4. Subsets II ([LeetCode 90](https://leetcode.com/problems/subsets-ii/), Medium)

**Problem:** Given at most 10 integers that may repeat, return all different subsets, in any order.

**Example:** `nums = [1,2,2]` gives `[]`, `[1]`, `[1,2]`, `[1,2,2]`, `[2]`, `[2,2]`. There are 6, not 8.

**Pattern:** Backtracking: subsets

**How to recognize it:** "May contain duplicates" together with "must not contain duplicate subsets". The task is still to list subsets, but equal values must be treated as the same thing.

**Brute force:** Generate all `2^n` subsets of the sorted array and put them in a `set`. O(n^2 * 2^n) time, because one insert compares the new subset with O(n) others, and each comparison costs up to O(n). It also stores and rejects many repeats.

**Key idea:** Sort. In the for-loop, never start two branches of the same node with the same value. [Section 5](#5-duplicates-sort-then-skip) shows why this keeps every subset exactly once.

**Dry run:** on the sorted array `[1,2,2]`. Each row is one turn of a for-loop.

| Node: start, path | i | Test | Action | New record |
|---|---|---|---|---|
| 0, `[]` | 0 | `i == start` | take 1 | `[1]` |
| 1, `[1]` | 1 | `i == start` | take 2 | `[1,2]` |
| 2, `[1,2]` | 2 | `i == start` | take 2 | `[1,2,2]` |
| 1, `[1]` | 2 | `i > start` and 2 equals 2 | skip | |
| 0, `[]` | 1 | `i > start` but 2 differs from 1 | take 2 | `[2]` |
| 2, `[2]` | 2 | `i == start` | take 2 | `[2,2]` |
| 0, `[]` | 2 | `i > start` and 2 equals 2 | skip | |

The first record, `[]`, is made before any loop turn.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> subsetsWithDup(vector<int>& nums) {
        sort(nums.begin(), nums.end());  // equal values must be neighbours
        vector<vector<int>> result;
        vector<int> path;
        explore(nums, 0, path, result);
        return result;
    }

private:
    void explore(const vector<int>& nums, int start, vector<int>& path, vector<vector<int>>& result) {
        result.push_back(path);
        for (int i = start; i < (int)nums.size(); i++) {
            if (i > start && nums[i] == nums[i - 1]) continue;  // same branch as the one before
            path.push_back(nums[i]);
            explore(nums, i + 1, path, result);
            path.pop_back();
        }
    }
};

// Slow but obviously correct model: every mask, with a set to remove repeats.
set<vector<int>> model(vector<int> nums) {
    sort(nums.begin(), nums.end());
    int n = (int)nums.size();
    set<vector<int>> unique;
    for (int mask = 0; mask < (1 << n); mask++) {
        vector<int> subset;
        for (int i = 0; i < n; i++) {
            if ((mask >> i) & 1) subset.push_back(nums[i]);
        }
        unique.insert(subset);
    }
    return unique;
}

int main() {
    Solution solution;
    vector<int> nums = {1, 2, 2};
    assert((solution.subsetsWithDup(nums) ==
            vector<vector<int>>{{}, {1}, {1, 2}, {1, 2, 2}, {2}, {2, 2}}));
    vector<int> one = {0};
    assert((solution.subsetsWithDup(one) == vector<vector<int>>{{}, {0}}));
    vector<int> mixed = {4, 4, 4, 1, 4};  // unsorted: (1 + 1) * (4 + 1) = 10 subsets
    assert(solution.subsetsWithDup(mixed).size() == 10);

    mt19937 random(7);
    for (int round = 0; round < 300; round++) {
        vector<int> test(random() % 8);
        for (int& x : test) x = (int)(random() % 5) - 2;
        set<vector<int>> expected = model(test);
        vector<vector<int>> got = solution.subsetsWithDup(test);
        assert(got.size() == expected.size());  // no repeats
        assert(set<vector<int>>(got.begin(), got.end()) == expected);  // nothing lost
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time in the worst case, when all values differ. Sorting adds only O(n log n). O(n) extra space for `path` and the stack, besides the output.

**Edge cases:** all values equal (n + 1 subsets); unsorted input; negative values.

**Follow-up:** "How many subsets will there be, without listing them?" Count each value, then multiply `(count + 1)` over the different values.

### P5. Count Number of Maximum Bitwise-OR Subsets ([LeetCode 2044](https://leetcode.com/problems/count-number-of-maximum-bitwise-or-subsets/), Medium)

**Problem:** Take the largest bitwise OR that any subset of `nums` can have. Count the non-empty subsets that reach it. Subsets that use different indexes are different. The array has at most 16 positive numbers, each at most 100,000.

**Example:** `nums = [3,1]` gives `2`. The largest OR is 3, reached by `[3]` and `[3,1]`. (**OR** gives a bit 1 if either number has it.)

**Pattern:** Backtracking: subsets

**How to recognize it:** "Number of subsets" with a property, and n at most 16. OR cannot be undone, which is one more reason to pass it down as a parameter.

**Brute force:** Compute the OR of every mask from nothing. O(n * 2^n) time. For n = 16 that is fast enough, but you can show a better idea.

**Key idea:** Adding a number never turns a bit off. So the largest OR is the OR of **all** numbers. For the same reason, once a path reaches it, every way of deciding the remaining k items also reaches it. Add `2^k` and stop.

**Dry run:** on `[3,1]`, where the target is 3.

| Call: i, currentOr | What happens | Returns |
|---|---|---|
| 0, 0 | not the target yet: try both branches | 2 + 0 = 2 |
| 1, 3 (took 3) | target reached with 1 item left: `2^1` | 2 |
| 1, 0 (skipped 3) | try both branches | 0 + 0 = 0 |
| 2, 1 (took 1) | no items left, OR is 1 | 0 |
| 2, 0 (skipped 1) | no items left, OR is 0 | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int countMaxOrSubsets(vector<int>& nums) {
        int target = 0;
        for (int x : nums) target |= x;
        return countFrom(nums, 0, 0, target);
    }

private:
    int countFrom(const vector<int>& nums, int i, int currentOr, int target) {
        // The remaining items are free: each may be in or out.
        if (currentOr == target) return 1 << ((int)nums.size() - i);
        if (i == (int)nums.size()) return 0;
        return countFrom(nums, i + 1, currentOr | nums[i], target) +
               countFrom(nums, i + 1, currentOr, target);
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 1}, b = {2, 2, 2}, c = {3, 2, 1, 5}, d = {100000}, e = {1, 2, 4};
    assert(solution.countMaxOrSubsets(a) == 2);
    assert(solution.countMaxOrSubsets(b) == 7);  // every non-empty subset
    assert(solution.countMaxOrSubsets(c) == 6);
    assert(solution.countMaxOrSubsets(d) == 1);  // one item
    assert(solution.countMaxOrSubsets(e) == 1);  // each bit has one owner: all are needed
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^n) time in the worst case, because there are at most `2^(n+1) - 1` calls with O(1) work each. The early stop often saves much of that. O(n) space for the stack.

**Edge cases:** one element; the empty subset must not be counted. Its OR is 0 and the target is positive, so it never is.

**Follow-up:** "n is 1,000, the values are below 2^17, and the count is taken modulo a prime." Keep `ways[v]`, the number of subsets with OR equal to `v`, starting with `ways[0] = 1` for the empty subset. For each new `x`, copy the table, add each old `ways[v]` into position `v | x` of the copy (modulo the prime), and keep the copy. The answer is `ways` at the OR of all numbers. This is O(n * 2^17), which is a [counting DP](../09-dynamic-programming/14-counting-and-probability-dp.md).

### P6. Maximum Length of a Concatenated String with Unique Characters ([LeetCode 1239](https://leetcode.com/problems/maximum-length-of-a-concatenated-string-with-unique-characters/), Medium)

**Problem:** From at most 16 lowercase words (each at most 26 letters), choose some and join them, so that no letter appears twice. Return the largest possible length.

**Example:** `arr = ["un","iq","ue"]` gives `4`, from `"uniq"` or `"ique"`. `"un"` and `"ue"` cannot go together, because both have `u`.

**Pattern:** Backtracking: subsets, Bit manipulation

**How to recognize it:** "Choose some of the words" with at most 16 words. The order of joining does not change the length, so you are choosing a subset. The rule links the chosen words, so you cannot judge a word alone.

**Brute force:** For every subset, join the words and check for a repeated letter. O(2^n * T) time, where T is the total number of letters.

**Key idea:** Turn each word into a 26-bit mask of its letters. Two groups share a letter exactly when `a & b` is not 0, and their union is `a | b`. Both cost O(1). Throw away any word that repeats a letter inside itself. Use the for-loop style and never enter a branch that conflicts: adding more words cannot repair a repeated letter.

**Dry run:** on `["un","iq","ue"]`.

| Node: start, letters used | best | Words tried |
|---|---|---|
| 0, none | 0 | `un` fits, go down |
| 1, `un` | 2 | `iq` fits, go down |
| 2, `uniq` | 4 | `ue` shares `u`: blocked |
| back at 1, `un` | 4 | `ue` shares `u`: blocked |
| back at 0 | 4 | `iq` fits, go down |
| 2, `iq` | 4 | `ue` fits, go down |
| 3, `ique` | 4 | nothing left |
| back at 0 | 4 | `ue` fits, go down |
| 3, `ue` | 4 | nothing left |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxLength(vector<string>& arr) {
        vector<int> masks;
        for (const string& word : arr) {
            int mask = 0;
            bool usable = true;
            for (char c : word) {
                int bit = 1 << (c - 'a');
                if (mask & bit) usable = false;  // the word repeats a letter by itself
                mask |= bit;
            }
            if (usable) masks.push_back(mask);
        }
        int best = 0;
        explore(masks, 0, 0, best);
        return best;
    }

private:
    void explore(const vector<int>& masks, int start, int used, int& best) {
        best = max(best, __builtin_popcount(used));  // all letters differ, so this is the length
        for (int i = start; i < (int)masks.size(); i++) {
            if (used & masks[i]) continue;  // shares a letter
            explore(masks, i + 1, used | masks[i], best);
        }
    }
};

int main() {
    Solution solution;
    vector<string> a = {"un", "iq", "ue"};
    assert(solution.maxLength(a) == 4);
    vector<string> b = {"cha", "r", "act", "ers"};
    assert(solution.maxLength(b) == 6);
    vector<string> c = {"abcdefghijklmnopqrstuvwxyz"};
    assert(solution.maxLength(c) == 26);
    vector<string> d = {"aa", "bb"};  // no usable word
    assert(solution.maxLength(d) == 0);
    vector<string> e = {"abc", "ade", "bfg"};  // taking "abc" first blocks both others
    assert(solution.maxLength(e) == 6);
    cout << "All tests passed\n";
}
```

**Complexity:** O(T + 2^n) time. Building the masks reads every letter once. In the search, each loop turn, blocked or not, stands for a different non-empty subset (the chosen words plus word `i`), so there are fewer than `2^n` turns. O(n) space for the masks and the stack.

**Edge cases:** every word unusable, so the answer is 0; the same word twice, where only one copy can be taken.

**Follow-up:** "Can you stop early?" Keep the OR of all masks from position `i` to the end. If the used letters plus those letters cannot beat `best`, return. This is [branch and bound](04-backtracking-constraint-search.md): drop a branch whose best possible result is not good enough.

### P7. Maximum Score Words Formed by Letters ([LeetCode 1255](https://leetcode.com/problems/maximum-score-words-formed-by-letters/), Hard)

**Problem:** You get 1 to 14 words, a supply of 1 to 100 single letters (with repeats), and a score from 0 to 10 for each letter `a` to `z`. Each word has 1 to 15 lowercase letters. Choose words that you can spell together, using each word and each supplied letter at most once, and return the largest total score of their letters.

**Example:** `words = ["abc","ab","cc"]`, the supply is `a, b, c, c`, and `a`, `b`, `c` score 2, 3 and 4. The result is `13`, from `"ab"` (5) and `"cc"` (8). The best single word, `"abc"` (9), leaves only one `c`, so no other word fits beside it.

**Pattern:** Backtracking: subsets

**How to recognize it:** Each word is used at most once, so it gets one take or leave decision, and 14 words give only `2^14 = 16,384` groups. All words draw from one **supply** of letters, so you cannot judge a word alone. This builds on P6, where a group that breaks the rule is never extended. But a letter may be supplied several times, so one mask of used letters is not enough. You need a **count** for each letter, which you change and later restore.

**Brute force:** For every mask of the n words, count the letters of the chosen words from nothing, compare the 26 counts with the supply, and add up the scores. With T letters in all words together, and m letters in the supply, this is O(m + 2^n * (T + 26)) time. It is fast enough for these limits, but it counts the same words again and again, and it also builds on groups that already need too many letters.

**Key idea:** Keep `freeCount`, the unused copies of each letter, and use the for-loop style. To try a word, subtract its letters one by one. If no count drops below 0, the word fits, so recurse. Then add the letters back, **whether the word fit or not**, because you subtracted them in both cases. If it does not fit, do not recurse: more words only need more letters, so no larger group can repair it. The function returns the best score that the words from `start` onwards can still add. It is 0 if you add none.

**Dry run:** on the example. "Free" shows the free copies of `a, b, c` in the node, before the word is tried.

| Node: start | Free | Word tried | What happens | best of this node |
|---|---|---|---|---|
| 0 | 1,1,2 | `abc` | fits, go down | 0 so far |
| 1 | 0,0,1 | `ab` | no `a` or `b` left: blocked | 0 |
| 1 | 0,0,1 | `cc` | needs two `c`: blocked | 0, returned |
| 0 | 1,1,2 | `abc` | back from the child | 9 + 0 = 9 |
| 0 | 1,1,2 | `ab` | fits, go down | 9 so far |
| 2 | 0,0,2 | `cc` | fits, and its child returns 0 | 8 + 0 = 8, returned |
| 0 | 1,1,2 | `ab` | back from the child | max(9, 5 + 8) = 13 |
| 0 | 1,1,2 | `cc` | fits, and its child returns 0 | max(13, 8 + 0) = 13 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxScoreWords(vector<string>& words, vector<char>& letters, vector<int>& score) {
        vector<int> freeCount(26, 0);
        for (char c : letters) freeCount[c - 'a']++;
        return explore(words, score, 0, freeCount);
    }

private:
    // The best score that words[start..] can add, using only the free letters.
    int explore(const vector<string>& words, const vector<int>& score, int start, vector<int>& freeCount) {
        int best = 0;
        for (int i = start; i < (int)words.size(); i++) {
            bool fits = true;
            int gain = 0;
            for (char c : words[i]) {  // choose: pay for every letter
                if (--freeCount[c - 'a'] < 0) fits = false;
                gain += score[c - 'a'];
            }
            if (fits) best = max(best, gain + explore(words, score, i + 1, freeCount));
            for (char c : words[i]) freeCount[c - 'a']++;  // unchoose, also after a blocked word
        }
        return best;
    }
};

int main() {
    Solution solution;
    vector<int> score(26, 0);
    score[0] = 2, score[1] = 3, score[2] = 4;  // a, b, c
    vector<char> letters = {'a', 'b', 'c', 'c'};
    vector<string> words = {"abc", "ab", "cc"};
    assert(solution.maxScoreWords(words, letters, score) == 13);

    vector<string> none = {"aa", "d"};  // only one 'a', and no 'd'
    assert(solution.maxScoreWords(none, letters, score) == 0);
    vector<string> restore = {"aa", "a"};  // the blocked "aa" must give its letters back
    assert(solution.maxScoreWords(restore, letters, score) == 2);
    vector<string> twice = {"cc", "cc"};  // there are letters for one copy only
    assert(solution.maxScoreWords(twice, letters, score) == 8);

    vector<string> many(14, string(15, 'a'));  // largest size: 100 letters pay for 6 words
    vector<char> supply(100, 'a');
    vector<int> high(26, 10);
    assert(solution.maxScoreWords(many, supply, high) == 900);
    cout << "All tests passed\n";
}
```

**Complexity:** Let L be the length of the longest word. O(m + 2^n * L) time: reading the supply costs m. Each loop turn, blocked or not, stands for a different non-empty group (the chosen words plus word `i`), so there are fewer than `2^n` turns of O(L) each. O(n) space for the recursion stack, plus 26 counts.

**Edge cases:** a word that needs more copies of a letter than the whole supply has; no word fits, so the answer is 0; equal words, each of which needs its own letters.

**Follow-up:** "Why not a knapsack DP?" As a [0/1 knapsack](../09-dynamic-programming/04-zero-one-knapsack.md), this needs a capacity of 26 counts at once, not one number. A table over all possible remaining counts can be far larger than the 16,384 groups of words.

### P8. Maximum Number of Achievable Transfer Requests ([LeetCode 1601](https://leetcode.com/problems/maximum-number-of-achievable-transfer-requests/), Hard)

**Problem:** There are 1 to 20 buildings, numbered from 0, and 1 to 16 requests. A request `[from, to]` moves one employee from building `from` to building `to`, which may be the same building. Accept a group of requests in which every building gains exactly as many people as it loses. Return the largest possible size of such a group.

**Example:** `n = 3`, `requests = [[0,1],[1,0],[1,2],[2,0]]` gives `3`: accept the circle 0 to 1, 1 to 2, 2 to 0. All 4 together fail, because building 1 would lose 2 people and gain 1.

**Pattern:** Backtracking: subsets

**How to recognize it:** Each request is accepted or rejected, and there are at most 16 of them: `2^16 = 65,536` groups. So the requests are the items. The buildings only set the size of the balance array. The rule, "net change 0 in every building", is about the finished group. Use the include or exclude style of [section 4](#4-two-styles-include-or-exclude-and-the-for-loop), with one shared state that you undo. Unlike P6 and P7, you must **not** drop a partial group that breaks the rule, because a later request can repair it.

**Brute force:** For every mask of the r requests, fill a balance array from nothing and check that all n entries are 0. O(2^r * (r + n)) time. It is fast enough here, but it rebuilds every balance and cannot cut off a whole branch.

**Key idea:** Keep `net[b]`, the number of people who move into building `b` minus the number who leave it. Accepting a request changes two entries, and undoing it changes them back. Check for all zeros at a leaf, where every request is decided. One cut is safe: if the accepted requests plus **all** undecided ones cannot beat `best`, return. Trying "accept" first finds large groups early. Keeping the first circle you find is wrong: once you keep the swap A B for good, nothing more can be added.

**Dry run:** on the example, with the requests named A = `[0,1]`, B = `[1,0]`, C = `[1,2]`, D = `[2,0]`. Each row is a call that goes no deeper.

| Accepted | Decided so far | net of 0,1,2 | Result | best |
|---|---|---|---|---|
| A B C D | A to D | 1,-1,0 | leaf, not balanced | 0 |
| A B C | A to D | 0,-1,1 | leaf, not balanced | 0 |
| A B D | A to D | 1,0,-1 | leaf, not balanced | 0 |
| A B | A to D | 0,0,0 | leaf, balanced | 2 |
| A C D | A to D | 0,0,0 | leaf, balanced: D repaired A C | 3 |
| A C | A to D | -1,0,1 | cut: 2 + 0 <= 3 | 3 |
| A | A to C | -1,1,0 | cut: 1 + 1 <= 3 | 3 |
| none | A | 0,0,0 | cut: 0 + 3 <= 3 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maximumRequests(int n, vector<vector<int>>& requests) {
        vector<int> net(n, 0);  // people moved in minus people moved out
        int best = 0;           // the empty group is always balanced
        explore(requests, 0, 0, net, best);
        return best;
    }

private:
    void explore(const vector<vector<int>>& requests, int i, int taken, vector<int>& net, int& best) {
        int undecided = (int)requests.size() - i;
        if (taken + undecided <= best) return;  // cannot beat best, even by accepting all the rest
        if (undecided == 0) {
            for (int change : net) {
                if (change != 0) return;
            }
            best = taken;  // larger than before, or the test above would have returned
            return;
        }
        int from = requests[i][0], to = requests[i][1];
        net[from]--;  // choose: accept request i
        net[to]++;
        explore(requests, i + 1, taken + 1, net, best);
        net[from]++;  // unchoose
        net[to]--;
        explore(requests, i + 1, taken, net, best);  // reject request i
    }
};

int main() {
    Solution solution;
    vector<vector<int>> example = {{0, 1}, {1, 0}, {1, 2}, {2, 0}};
    assert(solution.maximumRequests(3, example) == 3);
    vector<vector<int>> oneWay = {{0, 1}};  // nobody comes back
    assert(solution.maximumRequests(2, oneWay) == 0);
    vector<vector<int>> stay = {{0, 0}};  // changes no balance
    assert(solution.maximumRequests(1, stay) == 1);
    vector<vector<int>> swaps = {{0, 1}, {1, 0}, {2, 3}, {3, 2}, {0, 2}};  // two separate circles
    assert(solution.maximumRequests(4, swaps) == 4);

    vector<vector<int>> largest(16, {0, 19});  // largest size: no non-empty group works
    assert(solution.maximumRequests(20, largest) == 0);
    for (int i = 0; i < 8; i++) largest[i] = {19, 0};  // 8 each way: accept all
    assert(solution.maximumRequests(20, largest) == 16);
    cout << "All tests passed\n";
}
```

**Complexity:** For r requests, O(n * 2^r) time in the worst case: fewer than `2^(r+1)` calls, and at most `2^r` leaves that each check n balances. O(n + r) space for `net` and the recursion stack.

**Edge cases:** a request from a building to itself can always be accepted; no circle at all gives 0; two equal requests are two different employees.

**Follow-up:** "What if there were 1,000 requests?" Search is hopeless, but the problem is a flow problem. Accept everything, then choose the fewest requests to reject. Treat each request as a one-way pipe from `from` to `to`, with capacity 1 and cost 1. Send flow from the buildings that lose too many people to the buildings that gain too many, as much as each is out of balance. [Min-cost max-flow](../08-graphs/15-network-flow.md) finds the cheapest way in polynomial time, and the pipes it uses are the rejected requests.

## Common pitfalls

1. **Forgetting to undo.** A `push_back` with no `pop_back` leaves the item in `path` for all later branches. Write the two lines together, then put the recursive call between them.

2. **Recursing with `start + 1` instead of `i + 1`.** The next call must continue after the item you just took. With `start + 1` on `[1,2,3]`, taking `2` at `start = 0` passes 1, and index 1 holds that same `2`. You get `[2,2]`.

3. **Recording in the wrong place.** In include or exclude style, record only when `i == n`, or you get repeats. In for-loop style, record in every call. If you record only when `start == n`, you get just the subsets that contain the last item.

4. **Writing `i > 0` in the duplicate test.** It also blocks the second copy deeper in the tree, so `[2,2]` and `[1,2,2]` disappear from the answer for `[1,2,2]`. Use `i > start`.

5. **Forgetting to sort.** The duplicate test only looks at the left neighbour. In `[2,1,2]` the two 2s are not neighbours, so nothing is skipped.

6. **Wrong parameter passing.** If `result` is passed by value, the answers go into a copy and are lost. If `path` is passed by value, the code is correct but copies a vector in every call. Pass both by reference.

7. **Writing `2^n` for a power.** In C++, `^` is XOR, so `2^3` is 1. Write `1 << n`. For n of 31 or more, `int` is too small: use `1LL << n` (up to n = 62).

8. **Missing brackets around bit tests.** `mask & (1 << i) == 0` means `mask & ((1 << i) == 0)`, which is always 0. Write `(mask & (1 << i)) == 0`.

## Practice list

- [ ] [Binary Watch](https://leetcode.com/problems/binary-watch/) (LeetCode 401, Easy): choose which of the 10 lights are on, then reject impossible times.
- [ ] [Find Unique Binary String](https://leetcode.com/problems/find-unique-binary-string/) (LeetCode 1980, Medium): generate strings and stop at the first one that is not given.
- [ ] [Generate Binary Strings Without Adjacent Zeros](https://leetcode.com/problems/generate-binary-strings-without-adjacent-zeros/) (LeetCode 3211, Medium): after a `0`, only a `1` may follow.
- [ ] [Non-decreasing Subsequences](https://leetcode.com/problems/non-decreasing-subsequences/) (LeetCode 491, Medium): you may not sort, so keep a set of values already tried at each node.
- [ ] [The Number of Beautiful Subsets](https://leetcode.com/problems/the-number-of-beautiful-subsets/) (LeetCode 2597, Medium): before you take `x`, check that `x - k` and `x + k` are not taken.
- [ ] [Maximum Rows Covered by Columns](https://leetcode.com/problems/maximum-rows-covered-by-columns/) (LeetCode 2397, Medium): try every column mask with the right number of 1 bits.
- [ ] [Split a String Into the Max Number of Unique Substrings](https://leetcode.com/problems/split-a-string-into-the-max-number-of-unique-substrings/) (LeetCode 1593, Medium): choose the next piece, and keep the used pieces in a set.
- [ ] [Closest Dessert Cost](https://leetcode.com/problems/closest-dessert-cost/) (LeetCode 1774, Medium): three branches for each topping: 0, 1 or 2 of it.
- [ ] [Maximum Points in an Archery Competition](https://leetcode.com/problems/maximum-points-in-an-archery-competition/) (LeetCode 2212, Medium): for each section, either pay one arrow more than Alice or give it up. Spare arrows can go anywhere.
- [ ] [Generalized Abbreviation](https://leetcode.com/problems/generalized-abbreviation/) (LeetCode 320, Medium, Premium): keep or hide each letter, and merge hidden neighbours into a number.
- [ ] [Maximum Good People Based on Statements](https://leetcode.com/problems/maximum-good-people-based-on-statements/) (LeetCode 2151, Hard): guess the set of good people as a mask, then check their statements.

## Interview questions

<details>
<summary><strong>Q1. What is backtracking, and how does it differ from plain brute force?</strong></summary>

Backtracking builds a candidate one choice at a time with recursion, and undoes each choice before it tries the next. It is still a form of brute force. Its advantages are that candidates share the work of their common beginning, and that you can drop a whole branch as soon as it breaks a rule. Pruning like this often saves a lot of time, but usually does not improve the worst case.

</details>

<details>
<summary><strong>Q2. What does it cost to generate all subsets? Can you do better?</strong></summary>

It is O(n * 2^n) time, because there are 2^n subsets and copying one costs up to n. The extra space is O(n) for the current path and the stack. You cannot do better if you must output every subset, because the output holds n * 2^(n-1) numbers. If you only need a count or a sum, there may be a much faster formula or a DP.

</details>

<details>
<summary><strong>Q3. Include or exclude, or the for-loop: how do you choose?</strong></summary>

Both visit every subset once. I use include or exclude when each position has its own small set of options, or when I carry a value down and read it at the leaves. I use the for-loop when every partial group is already an answer, when I must skip duplicates, or when a conflict rule blocks some next items.

</details>

<details>
<summary><strong>Q4. In Subsets II, why is the test <code>i &gt; start</code> and not <code>i &gt; 0</code>?</strong></summary>

I only want to prevent two sibling branches with the same value. Siblings are the turns of one loop, which begins at `start`. The item at `start` is the first sibling, so it is always allowed, even if it equals its left neighbour. That neighbour is then already in the path, and this is how I build a subset with two copies.

</details>

<details>
<summary><strong>Q5. When would you use a bitmask loop instead of recursion?</strong></summary>

A bitmask loop is short and needs no stack, and the mask is a natural array index if I want to reuse results of smaller subsets. Recursion is better when I want to prune, skip duplicates or have more than two options per item. Both need a small n.

</details>

<details>
<summary><strong>Q6. What if n is 40 and you need a subset with a given sum?</strong></summary>

2^40 is about a trillion, so plain enumeration is too slow. If the numbers and the target are small, I use [subset sum DP](../09-dynamic-programming/04-zero-one-knapsack.md). If they are huge, I use [meet in the middle](08-meet-in-the-middle.md): list the sums of each half, about a million each, and sort one list. For each sum `s` in the other list, I binary search the sorted one for the target minus `s`.

</details>
