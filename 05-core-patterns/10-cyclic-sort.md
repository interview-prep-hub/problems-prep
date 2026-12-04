# Cyclic Sort and Index as Hash

> **Level:** Intermediate · **Priority:** T1 · **Time:** 210 min · **Read first:** [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Hash tables from zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) · **Next:** [In-place linked list reversal](11-in-place-linked-list-reversal.md)

When the values of an array are small numbers such as 1 to n, each value can point to an index. This lets you find missing and repeated numbers in O(n) time with O(1) extra space, and count the fewest swaps that sort an array.

## Quick revision

- **Home:** with values 1 to n, the home of value `v` is index `v - 1`. With values 0 to n - 1, it is index `v`.
- **Cyclic sort:** at each index `i`, keep swapping `nums[i]` into its home until the home already holds that value.
- The loop condition compares **values**: `nums[nums[i] - 1] != nums[i]`. This also stops on repeated values.
- It is O(n): every swap fills at least one home, and a filled home never changes again.
- After the loop, **slot `h` is wrong exactly when value `h + 1` is not in the array**.
- If some values have no home (zero, negative, too large), check the range first and skip them.
- **Negative marking:** to record "I saw `v`", make `nums[v - 1]` negative. Always read values with `abs`.
- Negative marking needs every value to be positive at the start. Zero cannot hold a sign.
- **First missing positive:** with n numbers, the answer is between 1 and n + 1. All other values can be ignored.
- **One missing number:** use a sum or XOR. They do not change the array.
- **One repeated and one missing:** use the sum and the sum of squares, or XOR with a split by one bit.
- Use `long long` for sums: `n * (n + 1)` overflows `int` from n = 46,341.
- A **permutation** splits into separate cycles. Follow `i -> target of the item at i`.
- **Fewest swaps to sort** distinct values (any two positions) is `n - number of cycles`.
- Cyclic sort and negative marking write into the array. Sum and XOR only read it. Ask if changing the input is allowed.

## How to recognize it

### For missing and repeated numbers

Ask these questions. If all answers are yes, use cyclic sort or negative marking.

1. Do the useful values fit into a range about as long as the array, such as 0 to n or 1 to n?
2. Does the question ask which values are **present**, **missing** or **repeated**?
3. May you change the array?
4. Must the extra space be O(1)? (If O(n) space is fine, a hash set or a boolean array is easier to write.)

### For fewest swaps

1. Does every item have exactly **one** target position?
2. May you swap **any two** positions, not only neighbours?
3. Does the question ask for the **minimum number** of swaps?

If all three are yes, count permutation cycles.

Pairs that must sit together (P8) fail question 1, because a pair may end up on any two-seat spot. They use a close relative of the idea: count loops between the pairs.

| Words in the problem | What they tell you |
|---|---|
| "n integers in the range [1, n]" | Every value maps to an index. Cyclic sort or negative marking |
| "n distinct numbers in the range [0, n]" | One number is missing. Cyclic sort, sum or XOR |
| "each integer appears once or twice" | Mark by sign. A second visit to a marked slot is a repeat |
| "the numbers 1 to n, but one was copied over another" | After cyclic sort, exactly one slot is wrong |
| "find all numbers that are missing" | Many unknowns, so sum and XOR are not enough. Mark or place |
| "smallest missing positive" | The answer is at most n + 1. Place only the values 1 to n |
| "O(n) time and constant extra space" next to any line above | The input array must serve as your hash table |
| "minimum number of swaps to sort" | `n - number of cycles` |
| "a permutation of 0 to n - 1", "follow `nums[nums[i]]`" | Walk each cycle once |
| "swap any two values on the same level" | Count the cycles of each level separately |
| "fewest swaps so that each pair sits together" | Link the pairs that are mixed up. The answer is the number of pairs minus the number of loops (P8) |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "do not modify the array", n + 1 values from 1 to n, find a repeated one | [Fast and slow pointers](03-fast-and-slow-pointers.md) | It reads `i -> nums[i]` as a linked list and writes nothing. |
| Values have no link to the length, such as any number up to 10^9, and you ask about presence | [Hash set](../02-arrays-strings-hashing/04-hashing-patterns.md) | A value cannot be used as an index. (First missing positive is the exception, because only 1 to n matter there.) |
| Every value appears twice except one | [XOR](17-bit-manipulation.md) | The values can be anything, so they have no home. Equal pairs cancel. |
| A **sorted** array of distinct integers with a gap | [Binary search](../04-sorting-searching/06-binary-search-basics.md) | Order lets you find the gap in O(log n). |
| "Minimum swaps to **group** all the 1s together" | [Fixed sliding window](04-sliding-window-fixed.md) | The 1s have no single target each. Take a window as long as the count of 1s. Each 0 inside it costs one swap, so find the window with the fewest 0s. |
| Swaps of **neighbours** only | [Counting inversions](../04-sorting-searching/02-merge-sort.md) | One neighbour swap fixes at most one pair that is in the wrong order. Cycles do not measure that. |
| Fewest **writes** to memory, with any values | [Cycle sort](../04-sorting-searching/09-external-sorting-and-sorting-networks.md) | It finds each home by counting smaller values, in O(n^2) time. |
| Sort small integers that carry other data, and extra memory is fine | [Counting sort](../04-sorting-searching/04-non-comparison-sorts.md) | It is stable (equal keys keep their order). Cyclic sort is not. |
| Only **some** pairs of positions may be swapped, any number of times | [Union-find](../08-graphs/07-union-find.md) | The question is which positions can reach each other. |

```mermaid
flowchart TD
    A["Missing or repeated values"] --> B{"Do the values fit the indexes?"}
    B -->|"No"| C["Hash set or sorting"]
    B -->|"Yes"| D{"May you change the array?"}
    D -->|"Yes"| E["Cyclic sort or negative marking"]
    D -->|"No"| F{"What is unknown?"}
    F -->|"One missing, or one repeated plus one missing"| G["Sum or XOR"]
    F -->|"One repeated value, n + 1 items from 1 to n"| H["Fast and slow pointers"]
    F -->|"Many values"| I["Boolean array, O(n) space"]
```

## 1. The idea in plain English

Think of a classroom with chairs numbered 1 to 5. Five students sit in the wrong chairs, and each student holds a number card from 1 to 5.

You stand at chair 1. If the student there holds card 3, you swap them with the student in chair 3. Now one student is in the right place for good. A new student is in chair 1, so you look again. When chair 1 holds card 1, you move on to chair 2.

You never need a second row of chairs. That is the whole idea of **cyclic sort**.

```text
index:   0   1   2   3   4
nums:   [3,  1,  2,  5,  4]
```

The values are 1 to 5. The **home** of value `v` is index `v - 1`. The value 3 belongs at index 2.

| i | `nums[i]` | Home index | What happens | Array after |
|---|---|---|---|---|
| 0 | 3 | 2 | home holds 2, so swap | `[2, 1, 3, 5, 4]` |
| 0 | 2 | 1 | home holds 1, so swap | `[1, 2, 3, 5, 4]` |
| 0 | 1 | 0 | already home, move on | `[1, 2, 3, 5, 4]` |
| 1 | 2 | 1 | already home | `[1, 2, 3, 5, 4]` |
| 2 | 3 | 2 | already home | `[1, 2, 3, 5, 4]` |
| 3 | 5 | 4 | home holds 4, so swap | `[1, 2, 3, 4, 5]` |
| 3 | 4 | 3 | already home | `[1, 2, 3, 4, 5]` |
| 4 | 5 | 4 | already home | `[1, 2, 3, 4, 5]` |

Three swaps sorted the array. No comparisons between neighbours were needed, because each value says where it belongs.

The second name in the title, **index as hash**, is the wider idea. A hash set answers "have I seen value `v`?". Here slot `v - 1` of the input array can answer the same question. So the array is its own table.

## 2. Cyclic sort

### The template

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Every value must be from 1 to n. Repeats are allowed. Returns the number of swaps.
int cyclicSort(vector<int>& nums) {
    int n = (int)nums.size();
    int swaps = 0;
    for (int i = 0; i < n; i++) {
        // Stop when the home of nums[i] already holds that value (nums[i] itself, or a copy).
        while (nums[nums[i] - 1] != nums[i]) {
            swap(nums[i], nums[nums[i] - 1]);
            swaps++;
        }
    }
    return swaps;
}

int main() {
    vector<int> nums = {3, 1, 2, 5, 4};
    assert(cyclicSort(nums) == 3);
    assert((nums == vector<int>{1, 2, 3, 4, 5}));

    vector<int> repeated = {4, 1, 2, 4, 5};
    cyclicSort(repeated);
    assert((repeated == vector<int>{1, 2, 4, 4, 5}));  // 3 is absent, so slot 2 is wrong

    vector<int> allSame = {2, 2, 2};
    assert(cyclicSort(allSame) == 0);  // the home of 2 already holds 2

    vector<int> empty;
    assert(cyclicSort(empty) == 0);
    cout << "All tests passed\n";
}
```

### Why it is O(n)

There is a `while` inside a `for`, so it looks like O(n^2). Count the swaps instead.

Call a slot **filled** when it holds its own value (`nums[h] == h + 1`). Look at one swap between index `i` and the home `h` of `nums[i]`.

- Slot `h` was not filled. The loop condition says it holds a different value.
- Slot `i` was not filled either. If it were, `nums[i]` would be at home and the condition would be false.
- After the swap, slot `h` is filled.

So a swap never disturbs a filled slot, and each swap fills at least one new slot. There are only n slots, so there are at most n swaps in the **whole** run. The `for` loop adds n failing checks. The total is O(n).

### What is true after the loop

Every value in the array has a copy in its home. Here is why. When the loop leaves index `i`, this holds for `nums[i]`. If slot `i` never changes again, it stays true, because a filled home never changes. A later swap can change slot `i` only if `i` was not filled, and then `i` is the home being filled. So the new value in slot `i` is at home.

This gives the fact that every problem uses:

**Slot `h` is wrong exactly when value `h + 1` is not in the array.** If the value is present, it has a copy in slot `h`. If it is absent, slot `h` cannot hold it.

### Other ranges

Only the home formula and the range check change.

| Values | Home of `v` | Skip `v` when |
|---|---|---|
| 1 to n | `v - 1` | never |
| 0 to n - 1 | `v` | never |
| n values taken from 0 to n | `v` | `v == n`, because there is no index n |
| any integers, and only 1 to n matter | `v - 1` | `v <= 0` or `v > n` |
| `low` to `low + n - 1` | `v - low` | never |

## 3. Index as hash: negative marking

Sometimes you do not need to move anything. You only need one yes or no mark for each value. If all values are positive, the **sign** of a slot is free to use.

The rule: to record "value `v` is present", make `nums[v - 1]` negative.

```text
index:    0    1    2    3
nums:    [2,   4,   2,   1]

see 2 (index 0): mark slot 1     [ 2,  -4,   2,   1]
see 4 (index 1): mark slot 3     [ 2,  -4,   2,  -1]   read it as abs(-4) = 4
see 2 (index 2): slot 1 is already negative, so 2 is repeated
see 1 (index 3): mark slot 0     [-2,  -4,   2,  -1]   read it as abs(-1) = 1

Slot 2 is still positive, so value 3 is missing.
```

Each slot now stores two facts at once:

- Its **size** (`abs(nums[i])`) is the original value at index `i`.
- Its **sign** says whether the value `i + 1` appears anywhere.

Because the size is kept, you can restore the array at the end with `abs`.

| | Cyclic sort | Negative marking |
|---|---|---|
| What changes | Positions of values | Signs of values |
| Can you restore the input? | No, the old order is lost | Yes, take `abs` of every slot |
| Values allowed at the start | Any, with a range check | Positive only |
| Easy to get wrong | The swap condition | Forgetting `abs` |

## 4. Math and XOR alternatives

When only one or two values are unknown, you can find them without touching the array.

**One missing number** from 0 to n. The full sum is `n * (n + 1) / 2`. Subtract the sum of the array. What is left is the missing number. For `[3, 0, 1]`: 6 - 4 = 2.

**XOR** does the same job. XOR (`^` in C++) compares two numbers bit by bit. It gives 1 where the bits differ. You need three facts: `x ^ x = 0`, `x ^ 0 = x`, and the order does not matter. So if you XOR all of 0 to n together with all array values, every number that appears twice cancels. Only the missing one is left.

```text
(0 ^ 1 ^ 2 ^ 3) ^ (3 ^ 0 ^ 1)  =  2
```

See [Bit manipulation](17-bit-manipulation.md) for more on XOR.

**One repeated and one missing** gives two unknowns, so you need two facts. P3 shows both ways in code.

| Method | Time | Extra space | Changes input | Works with many unknowns |
|---|---|---|---|---|
| Hash set or boolean array | O(n) (on average for a hash set) | O(n) | no | yes |
| Sort, then scan | O(n log n) | depends on the sort | yes | yes |
| Cyclic sort | O(n) | O(1) | yes | yes |
| Negative marking | O(n) | O(1) | yes, but you can restore it | yes |
| Sum or XOR | O(n) | O(1) | no | no, only one or two |

## 5. Permutation cycles

A **permutation** of 0 to n - 1 is an array that holds each of those values exactly once. Think of each value as the **target index** of the item that sits there now.

Take the array from section 1. The item with value `v` must go to index `v - 1`.

```text
index:    0   1   2   3   4
nums:     3   1   2   5   4
target:   2   0   1   4   3

0 -> 2 -> 1 -> 0      a cycle of length 3
3 -> 4 -> 3           a cycle of length 2
```

A **cycle** is a closed loop of these arrows. A permutation always splits into separate cycles, because every index has exactly one arrow out and exactly one arrow in. Start anywhere and follow the arrows. You must repeat an index at some point. The first repeat is your start, because any other index on the path already has its one arrow in. An item that is already in place is a cycle of length 1.

### The minimum number of swaps

**The minimum number of swaps to sort is `n - c`, where `c` is the number of cycles.** Here it is 5 - 2 = 3.

The proof has two parts. First, see what one swap does. Take positions `a` and `b`, where `a` points to `x` and `b` points to `y`. Swapping the two items swaps the two arrows: now `a` points to `y` and `b` points to `x`.

```text
a and b in the SAME cycle: it splits into two
  before:  a -> x -> ... -> b -> y -> ... -> a
  after:   a -> y -> ... -> a       and       b -> x -> ... -> b

a and b in DIFFERENT cycles: they merge into one
  before:  a -> x -> ... -> a       and       b -> y -> ... -> b
  after:   a -> y -> ... -> b -> x -> ... -> a
```

So every swap changes the number of cycles by exactly +1 or -1. A sorted array has n cycles, each of length 1.

1. **You cannot do it with fewer.** You start with `c` cycles and must reach `n`. One swap adds at most 1. So you need at least `n - c` swaps.
2. **You can do it with that many.** While some cycle has length 2 or more, swap two positions inside it. That adds 1 every time. After `n - c` swaps the array is sorted.

Cyclic sort on a permutation does exactly this. Each of its swaps sends one item home, which cuts that item out of its cycle. So cyclic sort uses the minimum number of swaps. P5 turns this into code for any distinct values.

## 6. Solved problems

### P1. Missing Number ([LeetCode 268](https://leetcode.com/problems/missing-number/), Easy)

**Problem:** An array holds `n` different numbers from the range 0 to n. One number of the range is not there. Find it.

**Example:** `nums = [3, 0, 4, 1]` gives `2`. Here n is 4, and from 0 to 4 only 2 is absent.

**Pattern:** Cyclic sort

**How to recognize it:** "n different numbers in the range 0 to n". The values are almost the same as the indexes, and the question asks what is missing.

**Brute force:** For each number from 0 to n, scan the whole array. O(n^2) time. A hash set takes O(n) time on average, but also O(n) space.

**Key idea:** The home of value `v` is index `v`. The value `n` has no home, so leave it where it is. After placing, the first index with the wrong value is the answer. If no index is wrong, the answer is `n`.

**Dry run:** on `[3, 0, 4, 1]`, with n = 4.

| i | `nums[i]` | What happens | Array after |
|---|---|---|---|
| 0 | 3 | index 3 holds 1, so swap | `[1, 0, 4, 3]` |
| 0 | 1 | index 1 holds 0, so swap | `[0, 1, 4, 3]` |
| 0 | 0 | already home | `[0, 1, 4, 3]` |
| 1 | 1 | already home | `[0, 1, 4, 3]` |
| 2 | 4 | 4 equals n, no home, skip | `[0, 1, 4, 3]` |
| 3 | 3 | already home | `[0, 1, 4, 3]` |

Index 2 does not hold 2, so the answer is 2.

The program also shows the sum and XOR solutions, which leave the array unchanged.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int missingNumber(vector<int>& nums) {
        int n = (int)nums.size();
        for (int i = 0; i < n; i++) {
            // The range check comes first: the value n has no slot.
            while (nums[i] < n && nums[nums[i]] != nums[i]) {
                swap(nums[i], nums[nums[i]]);
            }
        }
        for (int i = 0; i < n; i++) {
            if (nums[i] != i) return i;
        }
        return n;  // 0 to n-1 are all at home
    }
};

int missingBySum(const vector<int>& nums) {
    long long n = (long long)nums.size();
    long long expected = n * (n + 1) / 2;
    for (int value : nums) expected -= value;
    return (int)expected;
}

int missingByXor(const vector<int>& nums) {
    int result = (int)nums.size();  // n is the one value with no matching index
    for (int i = 0; i < (int)nums.size(); i++) result ^= i ^ nums[i];
    return result;
}

int main() {
    Solution solution;
    vector<pair<vector<int>, int>> tests = {
        {{3, 0, 4, 1}, 2},
        {{0}, 1},        // the missing value is n
        {{1}, 0},
        {{1, 2, 0}, 3},  // every slot is right after placing
        {{4, 0, 3, 1}, 2},
    };
    for (const auto& [input, expected] : tests) {
        assert(missingBySum(input) == expected);
        assert(missingByXor(input) == expected);
        vector<int> copy = input;  // cyclic sort changes its argument
        assert(solution.missingNumber(copy) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for all three, because cyclic sort makes at most n swaps and the others make one pass. O(1) extra space.

**Edge cases:** the missing value is 0; the missing value is n; one element.

**Follow-up:** "What if you may not change the array?" Use XOR or the sum. XOR cannot overflow. The sum needs `long long` for large n.

### P2. Find All Numbers Disappeared in an Array ([LeetCode 448](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/), Easy)

**Problem:** An array of `n` integers holds values from 1 to n. Some values may repeat. Return every value from 1 to n that does not appear.

**Example:** `nums = [3, 1, 3, 4, 1]` gives `[2, 5]`. The values 3 and 1 appear twice, so two others are absent.

**Pattern:** Cyclic sort, In-place array manipulation

**How to recognize it:** "n integers in the range 1 to n" and "which are missing". There can be many missing values, so a sum or XOR cannot find them. The follow-up asks for no extra space, apart from the output.

**Brute force:** Search the array for each value: O(n^2) time. A boolean array is O(n) time and O(n) space.

**Key idea:** Use negative marking. For each value `v`, make `nums[v - 1]` negative. At the end, a positive slot `h` means that value `h + 1` never appeared.

**Dry run:** on `[3, 1, 3, 4, 1]`.

| i | `v = abs(nums[i])` | Slot `v - 1` | Action | Array after |
|---|---|---|---|---|
| 0 | 3 | 2 | mark | `[3, 1, -3, 4, 1]` |
| 1 | 1 | 0 | mark | `[-3, 1, -3, 4, 1]` |
| 2 | 3 | 2 | already marked | `[-3, 1, -3, 4, 1]` |
| 3 | 4 | 3 | mark | `[-3, 1, -3, -4, 1]` |
| 4 | 1 | 0 | already marked | `[-3, 1, -3, -4, 1]` |

Slots 1 and 4 are still positive. So 2 and 5 are missing.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findDisappearedNumbers(vector<int>& nums) {
        int n = (int)nums.size();
        for (int i = 0; i < n; i++) {
            int slot = abs(nums[i]) - 1;   // abs: this element may be marked already
            nums[slot] = -abs(nums[slot]); // marking twice must not flip the sign back
        }
        vector<int> missing;
        for (int i = 0; i < n; i++) {
            if (nums[i] > 0) missing.push_back(i + 1);
        }
        for (int& value : nums) value = abs(value);  // give the caller the input back
        return missing;
    }
};

int main() {
    Solution solution;
    vector<int> a = {3, 1, 3, 4, 1};
    assert((solution.findDisappearedNumbers(a) == vector<int>{2, 5}));
    assert((a == vector<int>{3, 1, 3, 4, 1}));  // restored
    vector<int> one = {1};
    assert(solution.findDisappearedNumbers(one).empty());
    vector<int> same = {4, 4, 4, 4};  // one slot is marked four times
    assert((solution.findDisappearedNumbers(same) == vector<int>{1, 2, 3}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with three passes. O(1) extra space, not counting the output.

**Edge cases:** nothing missing; every element the same.

**Follow-up:** "Solve it without signs." Run the cyclic sort template from section 2, then report `h + 1` for every wrong slot `h`.

### P3. Set Mismatch ([LeetCode 645](https://leetcode.com/problems/set-mismatch/), Easy)

**Problem:** An array should hold each number from 1 to n once. By mistake, one number was copied over another. Return `[repeated, missing]`.

**Example:** `nums = [4, 1, 2, 4, 5]` gives `[4, 3]`. The value 4 appears twice and 3 is gone.

**Pattern:** Cyclic sort

**How to recognize it:** "Numbers 1 to n", with exactly one repeated and one missing. Both are questions about presence in a range that matches the indexes.

**Brute force:** For each value from 1 to n, count it with a scan. O(n^2) time.

**Key idea:** After cyclic sort, only the missing value has no copy. So exactly one slot is wrong. Its index plus 1 is the missing value, and the number sitting in it is the extra copy.

**Dry run:** on `[4, 1, 2, 4, 5]`.

| i | `nums[i]` | What happens | Array after |
|---|---|---|---|
| 0 | 4 | index 3 already holds 4, stop | `[4, 1, 2, 4, 5]` |
| 1 | 1 | index 0 holds 4, swap. Then index 3 holds 4, stop | `[1, 4, 2, 4, 5]` |
| 2 | 2 | index 1 holds 4, swap. Then index 3 holds 4, stop | `[1, 2, 4, 4, 5]` |
| 3, 4 | 4, 5 | already home | `[1, 2, 4, 4, 5]` |

Index 2 holds 4. The answer is `[4, 3]`.

**The two math ways.** Call the repeated value `d` and the missing value `m`.

- **Sums:** (array sum) - (sum of 1 to n) = `d - m`. Call it `A`. (Sum of squares in the array) - (sum of squares of 1 to n) = `d^2 - m^2`. Call it `B`. Since `d^2 - m^2 = (d - m)(d + m)`, you get `d + m = B / A`. Here A = 16 - 15 = 1 and B = 62 - 55 = 7, so d = 4 and m = 3.
- **XOR:** XOR all array values and all of 1 to n. The result is `d ^ m`, which is not zero. Pick one bit that is 1 in it. `d` and `m` differ in that bit. XOR again, but only the numbers that have the bit set. This gives one of the two. A last scan tells you which one.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findErrorNums(vector<int>& nums) {
        int n = (int)nums.size();
        for (int i = 0; i < n; i++) {
            while (nums[nums[i] - 1] != nums[i]) swap(nums[i], nums[nums[i] - 1]);
        }
        for (int i = 0; i < n; i++) {
            if (nums[i] != i + 1) return {nums[i], i + 1};
        }
        return {};  // not reached when the input follows the rules
    }
};

vector<int> bySums(const vector<int>& nums) {
    long long n = (long long)nums.size();  // long long is enough up to n = 1,000,000
    long long a = -n * (n + 1) / 2;
    long long b = -n * (n + 1) * (2 * n + 1) / 6;
    for (long long value : nums) {
        a += value;
        b += value * value;
    }
    long long total = b / a;  // d + m. a is never 0, because d != m
    long long repeated = (a + total) / 2;
    return {(int)repeated, (int)(total - repeated)};
}

vector<int> byXor(const vector<int>& nums) {
    int n = (int)nums.size();
    int both = 0;
    for (int i = 0; i < n; i++) both ^= nums[i] ^ (i + 1);
    int bit = both & -both;  // the lowest bit where d and m differ
    int one = 0;
    for (int i = 0; i < n; i++) {
        if (nums[i] & bit) one ^= nums[i];
        if ((i + 1) & bit) one ^= i + 1;
    }
    int other = both ^ one;
    if (find(nums.begin(), nums.end(), one) != nums.end()) return {one, other};
    return {other, one};
}

int main() {
    Solution solution;
    vector<pair<vector<int>, vector<int>>> tests = {
        {{4, 1, 2, 4, 5}, {4, 3}},
        {{1, 1}, {1, 2}},
        {{2, 2}, {2, 1}},        // the repeated value is the larger one
        {{3, 2, 3, 4, 6, 5}, {3, 1}},
    };
    for (const auto& [input, expected] : tests) {
        assert(bySums(input) == expected);
        assert(byXor(input) == expected);
        vector<int> copy = input;
        assert(solution.findErrorNums(copy) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for each way. O(1) extra space. In `bySums`, the product for the sum of squares overflows even `long long` when n is about 1.7 million. XOR has no such limit.

**Edge cases:** n = 2; the missing value is 1 or n.

**Follow-up:** "Which do you prefer?" Cyclic sort or sign marking if writes are allowed, because there is little to get wrong. XOR if the array is read only, because it cannot overflow.

### P4. Find All Duplicates in an Array ([LeetCode 442](https://leetcode.com/problems/find-all-duplicates-in-an-array/), Medium)

**Problem:** An array of `n` integers holds values from 1 to n, and each value appears once or twice. Return all values that appear twice, in O(n) time and with constant extra space apart from the output.

**Example:** `nums = [5, 2, 3, 2, 5, 1]` gives `[2, 5]` (any order is accepted).

**Pattern:** Cyclic sort, In-place array manipulation

**How to recognize it:** "Range 1 to n", "once or twice" and "constant extra space". A set is not allowed, so the signs of the array must remember what you saw.

**Brute force:** Compare every pair: O(n^2) time.

**Key idea:** Mark while you read. Before you mark slot `v - 1`, look at it. If it is already negative, this is the second `v`. Report it. The limit "at most twice" means no value is reported two times.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> findDuplicates(vector<int>& nums) {
        vector<int> twice;
        for (int i = 0; i < (int)nums.size(); i++) {
            int value = abs(nums[i]);
            if (nums[value - 1] < 0) twice.push_back(value);  // marked by an earlier copy
            else nums[value - 1] = -nums[value - 1];
        }
        return twice;
    }
};

int main() {
    Solution solution;
    auto sorted = [&](vector<int> nums) {
        vector<int> result = solution.findDuplicates(nums);
        sort(result.begin(), result.end());
        return result;
    };
    assert((sorted({5, 2, 3, 2, 5, 1}) == vector<int>{2, 5}));
    assert(sorted({1}).empty());
    assert((sorted({1, 1}) == vector<int>{1}));  // the second copy sits in a marked slot
    assert((sorted({2, 2, 1, 1}) == vector<int>{1, 2}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with one pass. O(1) extra space, not counting the output.

**Edge cases:** no repeats; every value repeated.

**Follow-up:** "Do it with cyclic sort." After placing, the values in the wrong slots are the answer. A value that appears twice has one copy at home and the other in a wrong slot. A value that appears once is only at home. "What if a value can appear three times?" This marking code would report it twice, so you would need a second mark or a count.

### P5. Minimum Swaps to Sort an Array (Classic, Medium)

**Problem:** An array holds different integers. In one swap you may exchange any two positions. Find the fewest swaps that sort it in increasing order.

**Example:** `nums = [70, 30, 20, 10, 60, 50]` gives `3`.

**Pattern:** Permutation cycles, Sorting

**How to recognize it:** "Minimum number of swaps", any two positions, and every value has one clear target because the values are different.

**Brute force:** Try all arrangements with BFS (breadth-first search): first everything one swap away, then two swaps away, and so on, until the array is sorted. There are up to n! arrangements, with n(n - 1)/2 swaps to try from each, so it works only for tiny arrays. (Fixing one position at a time and scanning for the right value is O(n^2). It also gives the minimum, but it is slower than needed.)

**Key idea:** Sort the **indexes** by value. Then `from[k]` is the position where the item for position `k` sits now. This is a permutation. Its cycles visit the same positions as the target arrows, only backwards. A cycle of length L needs L - 1 swaps.

**Dry run:** the sorted order is 10, 20, 30, 50, 60, 70, so `from = [3, 2, 1, 5, 4, 0]`.

| Start | Walk | Length | Swaps added | Total |
|---|---|---|---|---|
| 0 | 0, 3, 5, back to 0 | 3 | 2 | 2 |
| 1 | 1, 2, back to 1 | 2 | 1 | 3 |
| 2, 3 | already visited | | | 3 |
| 4 | 4, back to 4 | 1 | 0 | 3 |
| 5 | already visited | | | 3 |

There are 3 cycles and 6 items: 6 - 3 = 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int minSwapsToSort(const vector<int>& nums) {
    int n = (int)nums.size();
    vector<int> from(n);
    iota(from.begin(), from.end(), 0);  // 0, 1, 2, ...
    sort(from.begin(), from.end(), [&](int a, int b) { return nums[a] < nums[b]; });

    vector<bool> visited(n, false);
    int swaps = 0;
    for (int start = 0; start < n; start++) {
        if (visited[start]) continue;
        int length = 0;
        for (int j = start; !visited[j]; j = from[j]) {
            visited[j] = true;
            length++;
        }
        swaps += length - 1;
    }
    return swaps;
}

int main() {
    assert(minSwapsToSort({70, 30, 20, 10, 60, 50}) == 3);
    assert(minSwapsToSort({}) == 0);
    assert(minSwapsToSort({1, 2, 3}) == 0);
    assert(minSwapsToSort({4, 3, 2, 1}) == 2);   // two cycles of length 2
    assert(minSwapsToSort({2, 3, 4, 1}) == 3);   // one cycle of length 4
    assert(minSwapsToSort({-5, 100, 7}) == 1);   // any distinct values work
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. The walk is O(n), because each position is visited once. O(n) space for `from` and `visited`.

**Edge cases:** an empty array; already sorted; one big cycle.

**Follow-up:** "What if values repeat?" Then the formula does not apply directly, because a value has several possible homes. In `[2, 1, 1, 2]`, one choice of homes needs 1 swap and another choice gives one cycle of length 4, which costs 3. "Only neighbour swaps?" Count inversions (pairs in the wrong order).

### P6. Minimum Number of Operations to Sort a Binary Tree by Level ([LeetCode 2471](https://leetcode.com/problems/minimum-number-of-operations-to-sort-a-binary-tree-by-level/), Medium)

**Problem:** A binary tree has different values. A level is all the nodes at the same distance from the root. One operation swaps the values of two nodes on the same level. Find the fewest operations that make every level strictly increasing from left to right.

**Example:** this tree gives `3`.

```text
          5
        /   \
       9     8
      / \   / \
     4   1 3   2
```

| Level | Values | Cycles (as groups of values) | Swaps |
|---|---|---|---|
| 0 | `[5]` | {5} | 0 |
| 1 | `[9, 8]` | {9, 8} | 1 |
| 2 | `[4, 1, 3, 2]` | {4, 1, 2}, {3} | 2 |

**Pattern:** Tree BFS, Permutation cycles

**How to recognize it:** "Minimum swaps" to sort, with a limit: only inside one level. The tree is only the container. Each level is a separate array.

**Brute force:** On each level, find the next smallest value with a scan and swap it into place. A level of width w costs O(w^2), so a wide tree costs O(n^2).

**Key idea:** No operation moves a value to another level. So solve each level alone with P5 and add the results. [BFS](../07-trees/04-tree-bfs-problems.md) (visiting the tree level by level with a queue) gives the levels one at a time.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TreeNode {
    int val;
    TreeNode* left = nullptr;
    TreeNode* right = nullptr;
    TreeNode(int value) : val(value) {}
};

class Solution {
public:
    int minimumOperations(TreeNode* root) {
        queue<TreeNode*> waiting;
        if (root) waiting.push(root);
        int total = 0;
        while (!waiting.empty()) {
            vector<int> level;
            for (int count = (int)waiting.size(); count > 0; count--) {
                TreeNode* node = waiting.front();
                waiting.pop();
                level.push_back(node->val);
                if (node->left) waiting.push(node->left);
                if (node->right) waiting.push(node->right);
            }
            total += minSwaps(level);
        }
        return total;
    }

private:
    int minSwaps(const vector<int>& values) {
        int n = (int)values.size();
        vector<int> from(n);
        iota(from.begin(), from.end(), 0);
        sort(from.begin(), from.end(), [&](int a, int b) { return values[a] < values[b]; });
        int swaps = 0;
        for (int i = 0; i < n; i++) {
            // from[j] = -1 marks a visited position, so no extra array is needed.
            int length = 0;
            for (int j = i; from[j] != -1; length++) {
                int next = from[j];
                from[j] = -1;
                j = next;
            }
            if (length > 0) swaps += length - 1;
        }
        return swaps;
    }
};

// Builds a tree from level order. -1 means "no node". The deque owns the nodes.
TreeNode* build(const vector<int>& values, deque<TreeNode>& pool) {
    if (values.empty()) return nullptr;
    pool.emplace_back(values[0]);
    queue<TreeNode*> parents;
    parents.push(&pool.back());
    for (size_t i = 1; i < values.size();) {
        TreeNode* parent = parents.front();
        parents.pop();
        for (TreeNode** child : {&parent->left, &parent->right}) {
            if (i < values.size() && values[i] != -1) {
                pool.emplace_back(values[i]);
                *child = &pool.back();
                parents.push(*child);
            }
            i++;
        }
    }
    return &pool.front();
}

int main() {
    Solution solution;
    auto solve = [&](const vector<int>& values) {
        deque<TreeNode> pool;
        return solution.minimumOperations(build(values, pool));
    };
    assert(solve({5, 9, 8, 4, 1, 3, 2}) == 3);
    assert(solve({7}) == 0);
    assert(solve({1, 4, 3, 7, 6, 8, 5, -1, -1, -1, -1, 9, -1, 10}) == 3);  // uneven levels
    assert(solve({1, 2, 3, 4, 5, 6}) == 0);  // already sorted
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because the levels together hold n values and each level is sorted. O(n) space for the queue and the level arrays.

**Edge cases:** one node; a tree that is one long chain (every level has one value, so the answer is 0).

### P7. First Missing Positive ([LeetCode 41](https://leetcode.com/problems/first-missing-positive/), Hard)

**Problem:** An unsorted array holds any integers. Return the smallest positive integer that is not in it, in O(n) time with O(1) extra space.

**Example:** `nums = [4, 1, -2, 9, 2, 1]` gives `3`. The values 1 and 2 are present, but 3 is not.

**Pattern:** Cyclic sort

**How to recognize it:** "Smallest missing positive" with "O(1) extra space". The values look unlimited, which hides the pattern. The answer is limited, and that is the real clue.

**Brute force:** Try 1, 2, 3 and so on, and scan the array for each: O(n^2) time. Sorting costs O(n log n). A hash set takes O(n) time on average, but O(n) space.

**Key idea:** With n elements, **the answer is between 1 and n + 1**. The array can hold at most n of the values 1 to n. If it holds all of them, the answer is n + 1. If not, one of them is the answer. So only values from 1 to n need a home. Skip everything else. After placing, the first wrong slot gives the answer.

**Dry run:** on `[4, 1, -2, 9, 2, 1]`, with n = 6.

| i | `nums[i]` | What happens | Array after |
|---|---|---|---|
| 0 | 4 | swap into index 3. Now 9 is here, too large, stop | `[9, 1, -2, 4, 2, 1]` |
| 1 | 1 | swap into index 0. Now 9 is here, stop | `[1, 9, -2, 4, 2, 1]` |
| 2 | -2 | not positive, skip | `[1, 9, -2, 4, 2, 1]` |
| 3 | 4 | already home | `[1, 9, -2, 4, 2, 1]` |
| 4 | 2 | swap into index 1. Now 9 is here, stop | `[1, 2, -2, 4, 9, 1]` |
| 5 | 1 | index 0 already holds 1, stop | `[1, 2, -2, 4, 9, 1]` |

Index 2 is the first slot that does not hold its value. The answer is 3.

The second function uses negative marking. It first turns every useless value into `n + 1`, so that all values are positive and signs can carry marks.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int firstMissingPositive(vector<int>& nums) {
        int n = (int)nums.size();
        for (int i = 0; i < n; i++) {
            // Range checks first. nums[i] - 1 is used only when nums[i] is from 1 to n.
            while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
                swap(nums[i], nums[nums[i] - 1]);
            }
        }
        for (int i = 0; i < n; i++) {
            if (nums[i] != i + 1) return i + 1;
        }
        return n + 1;
    }
};

int byMarking(vector<int> nums) {
    int n = (int)nums.size();
    for (int& value : nums) {
        if (value < 1 || value > n) value = n + 1;  // harmless filler, and positive
    }
    for (int i = 0; i < n; i++) {
        int value = abs(nums[i]);
        if (value <= n) nums[value - 1] = -abs(nums[value - 1]);
    }
    for (int i = 0; i < n; i++) {
        if (nums[i] > 0) return i + 1;
    }
    return n + 1;
}

int main() {
    Solution solution;
    vector<pair<vector<int>, int>> tests = {
        {{4, 1, -2, 9, 2, 1}, 3},
        {{1, 2, 0}, 3},
        {{3, 4, -1, 1}, 2},
        {{7, 8, 9}, 1},          // nothing has a home
        {{1}, 2},                // all of 1 to n present
        {{1, 1}, 2},             // a copy must not loop forever
        {{INT_MIN, INT_MAX, 1}, 2},
    };
    for (const auto& [input, expected] : tests) {
        assert(byMarking(input) == expected);
        vector<int> copy = input;
        assert(solution.firstMissingPositive(copy) == expected);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because there are at most n swaps. O(1) extra space for both functions when they work on the input itself. (`byMarking` takes a copy here only to keep the tests simple.)

**Edge cases:** all values negative; all of 1 to n present; repeated values; `INT_MIN`, where computing `nums[i] - 1` without the range check would overflow.

**Follow-up:** "You changed the input. Is that allowed?" Ask before you code. If the array is read only, a boolean array of size n gives O(n) time and O(n) space.

### P8. Couples Holding Hands ([LeetCode 765](https://leetcode.com/problems/couples-holding-hands/), Hard)

**Problem:** `2n` people sit in a row of `2n` seats. Persons 0 and 1 are a couple, 2 and 3 are a couple, and so on. `row[i]` is the person in seat `i`. One swap exchanges any two people. Find the fewest swaps so that every couple sits side by side.

**Example:** `row = [0, 3, 2, 5, 4, 1, 6, 7]` gives `2`.

**Pattern:** Permutation cycles, Greedy

**How to recognize it:** "Minimum swaps", any two people, and every person has exactly one partner. You must fix an arrangement by swaps, so think about loops of items that are mixed up with each other.

**Brute force:** BFS over seating orders. There are (2n)! of them.

**Key idea:** Seat 0 has only one neighbour, so seats 0 and 1 must hold a couple. Then seats 2 and 3 must, and so on. Call each such pair of seats a **sofa**. Go sofa by sofa. If the person on the right is not the partner of the person on the left, swap the partner in. The partner of person `p` is `p ^ 1`, which turns 0 into 1, 1 into 0, 2 into 3, and so on.

**Dry run:** on `[0, 3, 2, 5, 4, 1, 6, 7]`.

| Sofa (seats) | Left person | Wants | Has | Action | Row after |
|---|---|---|---|---|---|
| 0, 1 | 0 | 1 | 3 | swap seats 1 and 5 | `[0,1,2,5,4,3,6,7]` |
| 2, 3 | 2 | 3 | 5 | swap seats 3 and 5 | `[0,1,2,3,4,5,6,7]` |
| 4, 5 | 4 | 5 | 5 | nothing | `[0,1,2,3,4,5,6,7]` |
| 6, 7 | 6 | 7 | 7 | nothing | `[0,1,2,3,4,5,6,7]` |

**Why the greedy choice is optimal.** (A greedy method takes a move that looks good now and never undoes it.) Draw one node for each couple. Each sofa draws one edge between the couples of its two people.

```text
sofas:  (0,3)  (2,5)  (4,1)  (6,7)
edges:  C0-C1  C1-C2  C2-C0  C3-C3

loops:  C0 - C1 - C2 - back to C0        C3 alone
```

Each couple has two people, so each node has exactly two edge ends. Therefore the picture is a set of separate loops. In the goal, every sofa is a loop from a couple to itself, so there are n loops.

- A swap changes only two sofas, so it replaces two edges. Removing two edges opens one or two loops into two chains. Two new edges close those chains into at most two loops. So the number of loops grows by **at most 1**. With `c` loops now, you need at least `n - c` swaps.
- Each greedy swap gives one couple its own loop, so it adds exactly 1. The greedy uses exactly `n - c` swaps.

Here n = 4 and c = 2, so the answer is 2. [Union-find](../08-graphs/07-union-find.md), a structure that keeps items in groups and merges groups, counts the loops without moving anyone: join the two couples on each sofa. Every join that merges two groups lowers the group count by 1, so the answer equals the number of such joins.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int minSwapsCouples(vector<int>& row) {
        int seats = (int)row.size();
        vector<int> seatOf(seats);
        for (int i = 0; i < seats; i++) seatOf[row[i]] = i;
        int swaps = 0;
        for (int left = 0; left < seats; left += 2) {
            int partner = row[left] ^ 1;
            if (row[left + 1] == partner) continue;
            int from = seatOf[partner];
            seatOf[row[left + 1]] = from;  // update the table before the people move
            seatOf[partner] = left + 1;
            swap(row[left + 1], row[from]);
            swaps++;
        }
        return swaps;
    }
};

int byUnionFind(const vector<int>& row) {
    vector<int> parent(row.size() / 2);
    iota(parent.begin(), parent.end(), 0);
    auto findRoot = [&](int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];  // path halving keeps the trees short
            x = parent[x];
        }
        return x;
    };
    int merges = 0;
    for (int i = 0; i < (int)row.size(); i += 2) {
        int a = findRoot(row[i] / 2), b = findRoot(row[i + 1] / 2);
        if (a != b) {
            parent[a] = b;
            merges++;
        }
    }
    return merges;
}

int main() {
    Solution solution;
    auto solve = [&](vector<int> row) { return solution.minSwapsCouples(row); };
    assert(solve({0, 3, 2, 5, 4, 1, 6, 7}) == 2);
    assert(solve({0, 2, 1, 3}) == 1);
    assert(solve({3, 2, 0, 1}) == 0);                // order inside a sofa does not matter
    assert(solve({0, 2, 3, 4, 5, 6, 7, 1}) == 3);    // one loop through all 4 couples

    mt19937 random(7);
    vector<int> row(12);
    iota(row.begin(), row.end(), 0);
    for (int round = 0; round < 500; round++) {
        shuffle(row.begin(), row.end(), random);
        assert(solve(row) == byUnionFind(row));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for the greedy, because each sofa does constant work. O(n) space for `seatOf`. `byUnionFind` also uses O(n) space. With path halving alone, its time is O(n log n) in the worst case.

**Edge cases:** already correct; a couple on one sofa in the order (3, 2); all couples in one loop, which gives `n - 1`.

**Follow-up:** "What if the couples are any pairs, not 2k and 2k + 1?" Store each person's partner in a table and use it in place of `p ^ 1`.

## Common pitfalls

1. **`if` instead of `while`.** `if (nums[nums[i] - 1] != nums[i]) swap(...)` then moves on. The value that arrived at `i` may also need to move. Fix: use `while`.
2. **Comparing positions in the loop condition.** `while (nums[i] != i + 1)` never ends on `[1, 1]`: it swaps two equal values forever. Fix: `while (nums[nums[i] - 1] != nums[i])`.
3. **Swapping by hand in the wrong order.** `int t = nums[i]; nums[i] = nums[t - 1]; nums[nums[i] - 1] = t;` is wrong, because the third statement reads the new `nums[i]`. Fix: write `nums[t - 1] = t;`, or call `swap`. `swap(nums[i], nums[nums[i] - 1])` is safe, because both elements are chosen before the exchange starts.
4. **Range check in the wrong place.** `nums[nums[i] - 1] != nums[i] && nums[i] >= 1` reads outside the array before it checks. Fix: put the range checks first.
5. **Forgetting `abs` after marking.** A marked slot is negative, so `nums[nums[i] - 1]` becomes an invalid index. Fix: `int v = abs(nums[i]);`.
6. **Flipping a sign twice.** `nums[s] = -nums[s]` makes a slot positive again on the second visit. Fix: `nums[s] = -abs(nums[s])`, or check the sign first.
7. **Marking with zero in the array.** `-0` is `0`, so the mark is invisible. For values 0 to n - 1, add 1 to every value first, or use another method.
8. **`int` in the sum formula.** `n * (n + 1) / 2` overflows in the multiplication from n = 46,341. Fix: make `n` a `long long`.

## Practice list

- [ ] [Build Array from Permutation](https://leetcode.com/problems/build-array-from-permutation/) (LeetCode 1920, Easy): for O(1) space, store the old and the new value in one slot as `old + n * new`.
- [ ] [Find Missing and Repeated Values](https://leetcode.com/problems/find-missing-and-repeated-values/) (LeetCode 2965, Easy): read the grid as one list of values 1 to n^2, then use P3.
- [ ] [Kth Missing Positive Number](https://leetcode.com/problems/kth-missing-positive-number/) (LeetCode 1539, Easy): the array is sorted, so `arr[i] - (i + 1)` numbers are missing before `arr[i]`.
- [ ] [Array Nesting](https://leetcode.com/problems/array-nesting/) (LeetCode 565, Medium): find the longest cycle and never walk a cycle twice.
- [ ] [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) (LeetCode 287, Medium): the array must stay unchanged, so use fast and slow pointers.
- [ ] [Minimum Number of Operations to Reinitialize a Permutation](https://leetcode.com/problems/minimum-number-of-operations-to-reinitialize-a-permutation/) (LeetCode 1806, Medium): all cycles return together after the least common multiple of their lengths.
- [ ] [Minimum Swaps to Sort by Digit Sum](https://leetcode.com/problems/minimum-swaps-to-sort-by-digit-sum/) (LeetCode 3551, Medium): P5 with a different sorting order.
- [ ] [Smallest String With Swaps](https://leetcode.com/problems/smallest-string-with-swaps/) (LeetCode 1202, Medium): only listed pairs may swap, so group positions with union-find and sort each group.

## Interview questions

<details>
<summary><strong>Q1. There is a while loop inside a for loop. Why is cyclic sort O(n)?</strong></summary>

Every swap puts a value into its home, and that home did not hold the right value before. The filled slot is never disturbed again. There are only n slots, so there are at most n swaps in the whole run. The loop checks add at most n failures plus one success per swap, so the total is O(n).

</details>

<details>
<summary><strong>Q2. Why does the loop compare nums[i] with the value at its home, not with i + 1?</strong></summary>

With repeated values, the home may already hold a copy. Then `nums[i]` can never be at home itself. Comparing with `i + 1` would swap two equal values forever. Comparing the two values stops in both good cases.

</details>

<details>
<summary><strong>Q3. When would you pick XOR or a sum over cyclic sort?</strong></summary>

When only one or two values are unknown, especially if I may not change the array. They use O(1) space and only read. They fail when many values are missing, because a few totals cannot describe an unknown number of values.

</details>

<details>
<summary><strong>Q4. Is it fair to call these solutions O(1) space when you change the input?</strong></summary>

The extra space is O(1), because I allocate only a few variables. But I reuse the memory of the input, and that has a cost: the caller's data changes. I would ask whether that is allowed. Sign marks can be removed afterwards, but the order lost by cyclic sort cannot be recovered. Changing shared input is also unsafe if another thread reads it.

</details>

<details>
<summary><strong>Q5. Why is the minimum number of swaps equal to n minus the number of cycles?</strong></summary>

A swap inside one cycle splits it into two, and a swap across two cycles merges them. So one swap raises the cycle count by at most 1. A sorted array has n cycles of length 1, so from c cycles I need at least n - c swaps. I can always swap inside a long cycle, so n - c swaps are also enough.

</details>
