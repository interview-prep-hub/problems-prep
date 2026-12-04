# Arrays From Zero

> **Level:** Beginner · **Priority:** T1 · **Time:** 240 min · **Read first:** [Big-O from zero](../00-start-here/03-big-o-from-zero.md), [C++ and the STL](../00-start-here/04-cpp-stl-for-problem-solving.md) · **Next:** [Strings from zero](02-strings-from-zero.md)

An array is the simplest way to keep many values together. This chapter teaches how it sits in memory, how `vector` grows, and the basic techniques that many array problems reuse.

## Quick revision

- An **array** is a row of slots of the same size, side by side in memory. The position of a slot is its **index**, and it starts at 0.
- The address of `nums[i]` is `start + i * (size of one element)`. That is one multiplication and one addition, so indexing is **O(1)**.
- Searching for a **value** is O(n) in an unsorted array, because the value does not tell you its index.
- A **dynamic array** (`vector`) has a **size** and a **capacity**. `push_back` is **amortized O(1)**: a full array grows by a constant factor. With doubling, n pushes copy fewer than 2n elements.
- `insert` and `erase` at index i shift every later element, so they are **O(n)** in the worst case.
- A resize moves the whole block. Old pointers, references and iterators into the vector become invalid.
- **Row-major** layout stores a 2D array row by row. Cell `(r, c)` is at flat index `r * cols + c`.
- **In place** means you use O(1) extra memory, and you usually change the input.
- If the free space is at the **end** of an array, fill it from the back.
- **Running minimum or maximum:** carry the best value seen so far. Then each index knows the best earlier value in O(1).
- If the answer at `i` needs **everything except `i`**, make one pass from the left and one from the right.
- **Rotate right by k:** set `k %= n`, reverse everything, reverse the first k, then reverse the rest.
- **Boyer-Moore voting** finds a value that appears more than n/2 times in O(n) time and O(1) space. If such a value may not exist, count the candidate again.
- **Next permutation:** find the last rise, swap its left item with the smallest bigger item to the right, then reverse the tail.

## How to recognize it

### Is a plain array the right container?

Ask these questions. If all the answers are yes, use an array or a `vector`.

1. Can you name each item by a number from 0 to n - 1, such as a position or a small id?
2. Do you need to jump straight to any position, or walk the items in order?
3. If items are added or removed, does that happen mostly at the **end**?

| Operation | Cost in a `vector` | Why |
|---|---|---|
| Read or write `v[i]` | O(1) | The address is computed from `i` |
| `push_back` | O(1) amortized | A rare resize is shared over many cheap pushes |
| `pop_back` | O(1) | Only the size changes (for plain values such as `int`) |
| `insert` or `erase` at index i | O(n - i) shifts, plus a possible resize on insert | Later elements move |
| Find a value, unsorted | O(n) | You may have to look at every slot |
| Find a value, sorted | O(log n) | [Binary search](../04-sorting-searching/06-binary-search-basics.md) |

### Which array technique?

| Words or shape in the problem | What they point to |
|---|---|
| "running sum", "sum of the first i elements" | Carry a total from left to right (P1) |
| "a large integer given as an array of digits" | Work digit by digit with a carry (P2) |
| "sorted unique array", "ranges of consecutive numbers" | Walk one run at a time (P3) |
| "nums1 has enough space at the end" | Fill from the back (P4) |
| "buy before you sell", "largest `nums[j] - nums[i]` with i < j" | Running minimum (P5) |
| "appears more than n/2 times" and "O(1) space" | Boyer-Moore voting with one candidate (P6) |
| "rotate", "shift by k steps" | Three reversals (P7) |
| "except itself", "without using division" | A left pass and a right pass (P8) |
| "appears more than n/3 times" | Voting with two candidates (P9) |
| "next greater arrangement", "lexicographically next" | Next permutation steps (P10) |
| "shortest part that you must sort" | Running maximum and running minimum (P11) |
| "in place", "O(1) extra memory" | Swaps, a write index, or storing data in the output |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Many "have I seen this value?" questions | [Hash tables](03-hash-tables-from-zero.md) | A plain array search is O(n) each time. A hash set is O(1) on average. |
| Many removals at the **front** | [Deque](../03-linked-lists-stacks-queues/09-deque.md) | A `vector` shifts everything. A deque removes from both ends in O(1). |
| Insert or delete next to an item you already hold, very often | [Linked list](../03-linked-lists-stacks-queues/01-singly-linked-list.md) | A list changes a few pointers and shifts nothing. |
| Many questions about the sum of a range | [Prefix sums](../05-core-patterns/06-prefix-sums.md) | Build the running totals once, then answer each question in O(1). |
| "maximum sum of a subarray" (a part with no gaps) | [Kadane's algorithm](../05-core-patterns/08-kadane-and-subarray-dp.md) | The answer adds up neighbours. At each index you extend or restart. |
| Numbers from 1 to n, find the missing or repeated one with O(1) space | [Cyclic sort](../05-core-patterns/10-cyclic-sort.md) | Each value has a home index. |
| "next greater element" for **every** index | [Monotonic stack](../05-core-patterns/12-monotonic-stack.md) | You need the nearest bigger item, not the biggest so far. |
| Exact counts of many different values | [Hashing patterns](04-hashing-patterns.md) | Voting does not give true counts. |

## 1. The idea in plain English

Think of a row of lockers in a school. Each locker has a number, and all lockers have the same width. If someone says "open locker 2", you walk straight to it. You do not open lockers 0 and 1 first.

```text
index:    0   1   2   3
nums =  [ 7 | 3 | 9 | 4 ]
```

`nums[2]` is 9. The question "where is the value 4?" is different. Nothing tells you the locker number, so you open them one by one.

## 2. Memory layout: why indexing is O(1)

The memory of a computer is a very long row of bytes. Each byte has a number, called its **address**. An array takes one unbroken block of these bytes.

An `int` takes 4 bytes on common machines. Say the array above starts at address 1000.

```text
address:  1000    1004    1008    1012
          [ 7 ]   [ 3 ]   [ 9 ]   [ 4 ]
index:      0       1       2       3
```

The computer does not search for `nums[i]`. It calculates:

```text
address of nums[i] = start + i * 4
nums[2]            = 1000 + 2 * 4 = 1008
```

It is the same work for index 2 and for index 2,000,000. So indexing is **O(1)**, which means the cost does not grow with the array size.

The formula also explains three facts:

- **Indexes start at 0** because an index is the distance from the start. The first element is 0 slots away.
- **All elements have the same size.** Without that, the formula would not work.
- **C++ does not check the index.** `nums[10]` on this array is **undefined behaviour**: the program may crash, print garbage or seem to work. `v.at(i)` on a `vector` checks, and throws an error.

## 3. Static and dynamic arrays

A **static array** gets its size when you write the program. It can never grow. A **dynamic array** can grow while the program runs.

| | `int a[4]` | `array<int, 4>` | `vector<int>` |
|---|---|---|---|
| Size | Fixed when compiled | Fixed when compiled | Changes at run time |
| Where the elements live, as a local variable | Stack | Stack | Heap |
| Copy with `=` | No | Yes, in O(n) | Yes, in O(n) |

The **stack** is a small memory area for local variables. The **heap** is the large area for memory that you ask for while running. A very large local array can overflow the stack, so use a `vector` for large data.

Two traps: `int a[4];` inside a function, with no `= {}`, holds unknown values. And `int a[n];` with a variable `n` is not standard C++. Write `vector<int> a(n);`.

## 4. Build your own dynamic array

A dynamic array keeps a pointer to a block of memory, the size and the capacity. A push into a full block first **resizes**: get a block with double the capacity, copy all elements, free the old block. `insert` and `erase` shift the later elements.

The order of shifting matters. Here is `insert(1, 15)` on `[10, 20, 30, _]`:

```text
start             [10, 20, 30, _ ]
move 30 right     [10, 20, 30, 30]
move 20 right     [10, 20, 20, 30]
write 15 at 1     [10, 15, 20, 30]
```

If you moved 20 first, it would overwrite 30 before 30 was saved.

The program below prints the state after every operation. `_` is a free slot. "copied" counts the work of a resize, and "shifted" counts the moves made by `insert` or `erase`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class DynamicArray {
    int* data = nullptr;
    int count = 0;  // elements in use (the size)
    int slots = 0;  // elements that fit before a resize (the capacity)

    void growIfFull() {
        if (count < slots) return;
        int newSlots = (slots == 0) ? 1 : slots * 2;  // doubling keeps total copies below 2n
        int* bigger = new int[newSlots];
        for (int i = 0; i < count; i++) bigger[i] = data[i];
        copied += count;
        delete[] data;
        data = bigger;
        slots = newSlots;
    }

    void requireIndex(int index) const {
        if (index < 0 || index >= count) throw out_of_range("bad index");
    }

public:
    long long copied = 0;   // public counters, only to show the cost
    long long shifted = 0;

    DynamicArray() = default;
    ~DynamicArray() { delete[] data; }
    DynamicArray(const DynamicArray&) = delete;  // two owners would free one block twice
    DynamicArray& operator=(const DynamicArray&) = delete;

    void push_back(int value) {
        growIfFull();
        data[count] = value;
        count++;
    }

    void pop_back() {
        if (count == 0) throw out_of_range("pop_back on an empty array");
        count--;  // the old value stays in memory, but it is outside the array now
    }

    void insert(int index, int value) {  // index == size() means "at the end"
        if (index < 0 || index > count) throw out_of_range("bad index");
        growIfFull();
        for (int i = count; i > index; i--) {  // from the back, so nothing is overwritten
            data[i] = data[i - 1];
            shifted++;
        }
        data[index] = value;
        count++;
    }

    void erase(int index) {
        requireIndex(index);
        for (int i = index; i + 1 < count; i++) {  // close the gap from the left
            data[i] = data[i + 1];
            shifted++;
        }
        count--;
    }

    int get(int index) const {
        requireIndex(index);
        return data[index];
    }

    void set(int index, int value) {
        requireIndex(index);
        data[index] = value;
    }

    int size() const { return count; }
    int capacity() const { return slots; }
    bool empty() const { return count == 0; }

    string show() const {
        string text = "[";
        for (int i = 0; i < slots; i++) {
            if (i > 0) text += ", ";
            text += (i < count) ? to_string(data[i]) : string("_");
        }
        return text + "]";
    }
};

template <class Action>
bool fails(Action action) {
    try { action(); } catch (const out_of_range&) { return true; }
    return false;
}

int main() {
    DynamicArray a;  // starts empty, with no memory
    assert(fails([&] { a.pop_back(); }));
    assert(fails([&] { a.get(0); }));

    auto report = [&](const string& operation) {
        cout << left << setw(15) << operation << "copied " << a.copied << "  shifted " << a.shifted
             << "  " << a.show() << "\n";
        a.copied = a.shifted = 0;
    };
    a.push_back(10);   report("push_back(10)");
    a.push_back(20);   report("push_back(20)");
    a.push_back(30);   report("push_back(30)");
    a.insert(1, 15);   report("insert(1, 15)");
    a.insert(0, 5);    report("insert(0, 5)");
    a.erase(2);        report("erase(2)");
    a.pop_back();      report("pop_back()");
    a.erase(0);        report("erase(0)");
    a.set(1, 25);      report("set(1, 25)");
    assert(a.size() == 2 && a.get(0) == 10 && a.get(1) == 25);
    assert(fails([&] { a.insert(3, 1); }));  // 2 is the largest legal index here

    // Random operations, compared with vector as the correct model.
    DynamicArray mine;
    vector<int> model;
    mt19937 random(2024);
    int peak = 0;
    for (int step = 0; step < 4000; step++) {
        int choice = random() % 5, value = random() % 1000, length = model.size();
        if (choice == 0) {
            mine.push_back(value);
            model.push_back(value);
        } else if (choice == 1) {
            int index = random() % (length + 1);
            mine.insert(index, value);
            model.insert(model.begin() + index, value);
        } else if (length > 0) {
            int index = random() % length;
            if (choice == 2) mine.pop_back(), model.pop_back();
            else if (choice == 3) mine.erase(index), model.erase(model.begin() + index);
            else mine.set(index, value), model[index] = value;
        }
        peak = max(peak, (int)model.size());
        assert(mine.size() == (int)model.size() && mine.empty() == model.empty());
        assert(mine.capacity() >= mine.size());
        assert(peak == 0 || mine.capacity() < 2 * peak);
        for (int i = 0; i < mine.size(); i++) assert(mine.get(i) == model[i]);
    }
    cout << "All tests passed\n";
}
```

```text output
push_back(10)  copied 0  shifted 0  [10]
push_back(20)  copied 1  shifted 0  [10, 20]
push_back(30)  copied 2  shifted 0  [10, 20, 30, _]
insert(1, 15)  copied 0  shifted 2  [10, 15, 20, 30]
insert(0, 5)   copied 4  shifted 4  [5, 10, 15, 20, 30, _, _, _]
erase(2)       copied 0  shifted 2  [5, 10, 20, 30, _, _, _, _]
pop_back()     copied 0  shifted 0  [5, 10, 20, _, _, _, _, _]
erase(0)       copied 0  shifted 2  [10, 20, _, _, _, _, _, _]
set(1, 25)     copied 0  shifted 0  [10, 25, _, _, _, _, _, _]
All tests passed
```

**Complexity:** `get`, `set`, `size`, `capacity` and `empty` are O(1). The other costs are in the table under "How to recognize it". The space is O(p), where p is the largest size reached, because this class never gives memory back.

## 5. Amortized O(1), with small numbers

Some pushes copy the whole array. Count the cost of nine pushes into an empty array. One unit is writing or copying one element.

| Push number | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Capacity after | 1 | 2 | 4 | 4 | 8 | 8 | 8 | 8 | 16 |
| Elements copied | 0 | 1 | 2 | 0 | 4 | 0 | 0 | 0 | 8 |
| Cost (copies + 1 write) | 1 | 2 | 3 | 1 | 5 | 1 | 1 | 1 | 9 |
| Total cost so far | 1 | 3 | 6 | 7 | 12 | 13 | 14 | 15 | 24 |

The ninth push costs 9. But all nine pushes together cost 24, which is under 3 * 9 = 27.

This holds for any n. The copies are 1 + 2 + 4 + ..., up to the last power of 2 below n. Such a sum is less than 2n. Add n writes, and the total is less than 3n. So the cost **per push, averaged over the whole sequence**, is a constant. That is what **amortized O(1)** means. It holds for every input.

If you added only 1 slot when full, nine pushes would copy 0 + 1 + 2 + ... + 8 = 36 elements. That is about n * n / 2 for n pushes. **Multiplying** the capacity by a fixed factor above 1 is what saves you.

C++ promises amortized O(1) for `push_back` on a `vector`, but not a factor of 2. Some libraries use 1.5.

If you know the final size, call `v.reserve(n)` on an empty vector. The first n pushes then copy nothing.

See also [Big-O from zero](../00-start-here/03-big-o-from-zero.md) (a coin argument) and [Amortized analysis](../00-start-here/07-amortized-analysis.md) (arrays that shrink).

## 6. 2D arrays and row-major layout

A 2D array is a table with rows and columns. Memory has only one dimension, so the table must be laid out in a line. C++ stores it **row by row**. This is called **row-major** order.

```text
The table (2 rows, 3 columns)       In memory
        c=0  c=1  c=2
  r=0    1    2    3                index:  0  1  2  3  4  5
  r=1    4    5    6                value:  1  2  3  4  5  6
                                           [  row 0 ][  row 1 ]
```

To reach cell `(r, c)`, skip r full rows, then c more cells:

```text
index = r * cols + c        (1, 2) -> 1 * 3 + 2 = 5, which holds 6
r     = index / cols        5 / 3 = 1
c     = index % cols        5 % 3 = 2
```

You multiply by the number of **columns**, because that is the length of one row.

`int g[2][3]` and `vector<int> flat(rows * cols)` are each one block, and you can use the formula on `flat`. In `vector<vector<int>>`, each row is its own block, and the rows may be far apart. It is still the normal choice in interviews, because `g[r][c]` is easy to read.

Visiting all cells is O(rows * cols) in any order. Going **row by row** is usually faster in practice, because you read neighbours in memory. More: [Matrix problems](05-matrix-problems.md).

## 7. Basic algorithms

### Linear search

Check the elements one by one. Return the first index that holds the target, or -1. It is O(n) time and O(1) space, and it works on any array. If the array is sorted, [binary search](../04-sorting-searching/06-binary-search-basics.md) is much faster.

### Largest and second largest in one pass

First decide what "second largest" means. Here it is the largest value that is **strictly smaller** than the maximum. In `[4, 9, 2, 9, 7]` it is 7, not 9.

Keep two values, `best` and `second`:

| x | What happens | best | second |
|---|---|---|---|
| 4 | first value | 4 | none |
| 9 | new best. The old best moves down | 9 | 4 |
| 2 | smaller than both | 9 | 4 |
| 9 | equal to best, so ignore it | 9 | 4 |
| 7 | between second and best | 9 | 7 |

The step that people forget is "the old best moves down". If duplicates count (the second item in sorted order), change `x > second && x < best` to `x > second`.

### Reverse

Put one index at each end. Swap the two elements, then move both indexes inwards.

```text
[1, 2, 3, 4, 5]    swap indexes 0 and 4
[5, 2, 3, 4, 1]    swap indexes 1 and 3
[5, 4, 3, 2, 1]    the indexes meet at 2: stop
```

It is O(n) time and O(1) space. `std::reverse(v.begin(), v.end())` does the same. Rotation is built from this, as [P7](#p7-rotate-array-leetcode-189-medium) shows.

### Running minimum and running maximum

The **running maximum** at index i is the largest value from index 0 to i. You do not search again for each i. You take the previous answer and compare it with one new value.

```text
nums             5   3   8   2   9
running min      5   3   3   2   2
running max      5   5   8   8   9
```

This turns many O(n^2) solutions into O(n): "what is the best item before me?" now costs O(1). You can also run it from the right.

Here is code for these four parts:

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const long long NONE = LLONG_MIN;  // outside the int range, so no real value equals it

int linearSearch(const vector<int>& nums, int target) {
    for (int i = 0; i < (int)nums.size(); i++)
        if (nums[i] == target) return i;  // the first match
    return -1;
}

pair<long long, long long> topTwo(const vector<int>& nums) {
    long long best = NONE, second = NONE;
    for (int x : nums) {
        if (x > best) {
            second = best;  // the old maximum is now the runner-up
            best = x;
        } else if (x > second && x < best) {
            second = x;
        }
    }
    return {best, second};
}

void reverseInPlace(vector<int>& nums) {
    for (int left = 0, right = (int)nums.size() - 1; left < right; left++, right--)
        swap(nums[left], nums[right]);
}

vector<int> runningMax(vector<int> nums) {
    for (int i = 1; i < (int)nums.size(); i++) nums[i] = max(nums[i - 1], nums[i]);
    return nums;
}

int main() {
    assert(linearSearch({4, 9, 9}, 9) == 1 && linearSearch({}, 9) == -1);
    assert(topTwo({4, 9, 2, 9, 7}) == make_pair(9LL, 7LL));
    assert(topTwo({5, 5}) == make_pair(5LL, NONE));  // no second distinct value
    assert(topTwo({-3, INT_MIN}) == make_pair(-3LL, (long long)INT_MIN));
    vector<int> nums = {1, 2, 3, 4, 5};
    reverseInPlace(nums);
    assert(nums == vector<int>({5, 4, 3, 2, 1}));
    assert(runningMax({5, 3, 8, 2, 9}) == vector<int>({5, 5, 8, 8, 9}));
    assert(runningMax({}).empty());
    cout << "All tests passed\n";
}
```

## 8. In place or extra space

**Extra space** is the memory your algorithm uses besides the input. An algorithm works **in place** when its extra space is O(1): a few variables, whatever the size of the input.

Reverse an array in two ways:

| Way | Time | Extra space | Input afterwards |
|---|---|---|---|
| Copy into a new array from the back | O(n) | O(n) | Unchanged |
| Swap from both ends | O(n) | O(1) | Changed |

Rules for interviews: the recursion stack counts as extra space. Many problems do not count the returned output, so say this aloud when you rely on it. In place destroys the original data, so ask first.

Three tricks save the extra array: **swap** elements, keep a **write index** that never passes the unread data ([Two pointers: same direction](../05-core-patterns/02-two-pointers-same-direction.md)), or **fill from the back**.

## 9. Boyer-Moore voting

The **majority element** is a value that appears more than n/2 times. Imagine a room where each person supports one team. Pairs of people who support **different** teams leave together. If one team has more than half of the room, it cannot run out of people. Whoever is left supports that team.

The algorithm keeps one `candidate` and a `count` of its supporters who have not left yet. For each value x:

- If `count` is 0, x becomes the candidate with count 1.
- Else if x equals the candidate, add 1.
- Else subtract 1. This is one pair of different values leaving.

Trace `[1, 1, 2, 3, 2, 2, 2]`. Here 2 appears 4 times out of 7.

| x | Action | candidate | count |
|---|---|---|---|
| 1 | count was 0, take 1 | 1 | 1 |
| 1 | same | 1 | 2 |
| 2 | different, one pair leaves | 1 | 1 |
| 3 | different, one pair leaves | 1 | 0 |
| 2 | count was 0, take 2 | 2 | 1 |
| 2 | same | 2 | 2 |
| 2 | same | 2 | 3 |

**Why it works.** Every value is either removed in a pair or still counted at the end. A pair holds two different values, so it holds at most one copy of the majority value M. There are at most n/2 pairs, and M has more than n/2 copies. So at least one copy of M is still counted at the end. Only the candidate is counted, so the candidate is M.

**The other direction is false.** A candidate at the end does not prove that a majority exists. For `[1, 2, 3]` the candidate is 3, which appears once. So count it again.

## 10. Solved problems

### P1. Running Sum of 1d Array ([LeetCode 1480](https://leetcode.com/problems/running-sum-of-1d-array/), Easy)

**Problem:** Replace each element with the sum of all elements from the start up to and including it.

**Example:** `[1, 2, 3, 4]` gives `[1, 3, 6, 10]`, because 3 = 1 + 2 and 6 = 1 + 2 + 3.

**Pattern:** Prefix sum

**How to recognize it:** "Running sum". The answer at `i` is the answer at `i - 1` plus one new element.

**Brute force:** For each i, add from index 0 again: O(n^2) time.

**Key idea:** The previous slot already holds the sum of everything before. Add it to the current slot, from left to right.

**Dry run:** `[1, 2, 3, 4]` becomes `[1, 3, 3, 4]`, then `[1, 3, 6, 4]`, then `[1, 3, 6, 10]`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> runningSum(vector<int>& nums) {
        // The limits (1000 values, each at most 10^6 in size) keep every sum inside int.
        for (int i = 1; i < (int)nums.size(); i++) nums[i] += nums[i - 1];
        return nums;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.runningSum(nums); };
    assert(run({1, 2, 3, 4}) == vector<int>({1, 3, 6, 10}));
    assert(run({5}) == vector<int>({5}));
    assert(run({-1, 1, -1}) == vector<int>({-1, 0, -1}));  // the sum can go down
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) extra space, because the input is changed in place.

**Follow-up:** "Sum from index l to r?" With l > 0, subtract result `l - 1` from result `r`. See [Prefix sums](../05-core-patterns/06-prefix-sums.md).

### P2. Plus One ([LeetCode 66](https://leetcode.com/problems/plus-one/), Easy)

**Problem:** An array holds the digits of a non-negative integer, most significant digit first, with no extra leading zeros. Add one and return the digits.

**Example:** `[1, 2, 9]` gives `[1, 3, 0]`, because 129 + 1 = 130.

**Pattern:** Array simulation

**How to recognize it:** A number is given as digits, and it can have up to 100 of them. No built-in integer type holds that, so you add by hand.

**Key idea:** Start at the last digit. A digit below 9 goes up by one, and you are done. A 9 becomes 0 and the carry moves left. If every digit was 9, add a 1 at the front.

**Dry run:** on `[1, 2, 9]`, the 9 becomes 0, then the 2 becomes 3. Stop.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> plusOne(vector<int>& digits) {
        for (int i = (int)digits.size() - 1; i >= 0; i--) {
            if (digits[i] < 9) {
                digits[i]++;
                return digits;  // no carry, so nothing further left changes
            }
            digits[i] = 0;
        }
        digits.insert(digits.begin(), 1);  // all digits were 9
        return digits;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> digits) { return solution.plusOne(digits); };
    assert(run({1, 2, 9}) == vector<int>({1, 3, 0}));
    assert(run({9, 9, 9}) == vector<int>({1, 0, 0, 0}));  // the length grows
    assert(run({1, 9, 9}) == vector<int>({2, 0, 0}));  // the carry stops early
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time in the worst case (all nines). O(1) extra space, except that growing an all-nines array may move it to a new O(n) block. The returned copy is output.

### P3. Summary Ranges ([LeetCode 228](https://leetcode.com/problems/summary-ranges/), Easy)

**Problem:** Given a sorted array of distinct integers, describe it as the shortest list of ranges. Write `"a->b"` for a run from a to b, and `"a"` for a single number.

**Example:** `[0, 1, 2, 4, 5, 7]` gives `["0->2", "4->5", "7"]`, because 3 and 6 are missing.

**Pattern:** Run-length grouping

**How to recognize it:** The input is sorted, and you must group **neighbours** that follow one rule. Each group is one unbroken run.

**Key idea:** Mark where a run starts. Move `end` right while the next value is exactly one bigger. Write the run, then start again after `end`.

**Dry run:** the run from index 0 stops at 2, because 4 is not 2 + 1: add `0->2`. The next run covers indexes 3 to 4: add `4->5`. Index 5 is alone: add `7`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<string> summaryRanges(vector<int>& nums) {
        vector<string> ranges;
        int n = nums.size();
        for (int start = 0; start < n;) {
            int end = start;
            // nums[end] + 1 cannot overflow: a larger value exists at end + 1.
            while (end + 1 < n && nums[end + 1] == nums[end] + 1) end++;
            string text = to_string(nums[start]);
            if (end > start) text += "->" + to_string(nums[end]);
            ranges.push_back(text);
            start = end + 1;
        }
        return ranges;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.summaryRanges(nums); };
    assert(run({0, 1, 2, 4, 5, 7}) == vector<string>({"0->2", "4->5", "7"}));
    assert(run({}).empty());
    assert(run({-3, -2, -1}) == vector<string>({"-3->-1"}));
    assert(run({INT_MIN, INT_MAX}) == vector<string>({"-2147483648", "2147483647"}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because every index belongs to exactly one run. O(1) extra space besides the output.

**Edge cases:** an empty array. Also, `nums[end + 1] - nums[end]` can overflow.

### P4. Merge Sorted Array ([LeetCode 88](https://leetcode.com/problems/merge-sorted-array/), Easy)

**Problem:** `nums1` holds m sorted values followed by n empty slots. `nums2` holds n sorted values. Merge everything into `nums1`, in sorted order.

**Example:** `nums1 = [1, 2, 3, 0, 0, 0]`, m = 3, `nums2 = [2, 5, 6]` gives `[1, 2, 2, 3, 5, 6]`.

**Pattern:** In-place array manipulation, Two pointers: same direction

**How to recognize it:** Two sorted inputs, and the free room is at the **end** of the output array.

**Brute force:** Copy `nums2` into the free slots and sort: O((m + n) log(m + n)) time.

**Key idea:** Write from the back, largest value first. Let `i` and `j` be the last unused values of the two inputs. The write index is always `i + j + 1`. While `j >= 0`, that is greater than `i`, so you never overwrite a value of `nums1` that you still need.

**Dry run:**

| i (value) | j (value) | write | Takes | `nums1` after |
|---|---|---|---|---|
| 2 (3) | 2 (6) | 5 | 6 | `[1, 2, 3, 0, 0, 6]` |
| 2 (3) | 1 (5) | 4 | 5 | `[1, 2, 3, 0, 5, 6]` |
| 2 (3) | 0 (2) | 3 | 3 from `nums1` | `[1, 2, 3, 3, 5, 6]` |
| 1 (2) | 0 (2) | 2 | 2 from `nums2` | `[1, 2, 2, 3, 5, 6]` |

Now `nums2` is used up. The rest of `nums1` is already in place.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
        int i = m - 1, j = n - 1;
        for (int write = m + n - 1; j >= 0; write--) {  // done when nums2 is used up
            if (i >= 0 && nums1[i] > nums2[j]) nums1[write] = nums1[i--];
            else nums1[write] = nums2[j--];
        }
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a, int m, vector<int> b) {
        solution.merge(a, m, b, b.size());
        return a;
    };
    assert(run({1, 2, 3, 0, 0, 0}, 3, {2, 5, 6}) == vector<int>({1, 2, 2, 3, 5, 6}));
    assert(run({0}, 0, {1}) == vector<int>({1}));  // nums1 has no real values
    assert(run({4, 5, 6, 0, 0, 0}, 3, {1, 2, 3}) == vector<int>({1, 2, 3, 4, 5, 6}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(m + n) time, because each step places one value. O(1) extra space.

**Follow-up:** "Why not merge from the front?" The first write could destroy an unread value of `nums1`.

### P5. Best Time to Buy and Sell Stock ([LeetCode 121](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/), Easy)

**Problem:** `prices[i]` is the price of a stock on day i. Buy once and sell on a later day. Return the largest profit, or 0 if no trade makes money.

**Example:** `[7, 1, 5, 3, 6, 4]` gives `5`: buy at 1, sell at 6.

**Pattern:** Prefix and suffix scan

**How to recognize it:** You want the largest `prices[sell] - prices[buy]` with `buy` **before** `sell`. For each `sell`, only one earlier value matters: the smallest.

**Brute force:** Try every pair of days. O(n^2) time, which is about 5 billion pairs for n = 100,000.

**Key idea:** Walk the days once. Keep the running minimum. Treat today as the selling day and compare the profit with the best so far.

**Dry run:**

| Price | Cheapest so far | Profit if sold today | Best |
|---|---|---|---|
| 7 | 7 | 0 | 0 |
| 1 | 1 | 0 | 0 |
| 5 | 1 | 4 | 4 |
| 3 | 1 | 2 | 4 |
| 6 | 1 | 5 | 5 |
| 4 | 1 | 3 | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int cheapest = INT_MAX, best = 0;
        for (int price : prices) {
            cheapest = min(cheapest, price);  // the best buying day up to today
            best = max(best, price - cheapest);
        }
        return best;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> prices) { return solution.maxProfit(prices); };
    assert(run({7, 1, 5, 3, 6, 4}) == 5);
    assert(run({7, 6, 4, 3, 1}) == 0);  // prices only fall
    assert(run({2, 9, 1, 4}) == 7);     // the global minimum comes too late for the best trade
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space.

**Follow-up:** "Many trades, one share at a time?" Add every daily rise. See [State machine DP](../09-dynamic-programming/10-state-machine-dp.md).

### P6. Majority Element ([LeetCode 169](https://leetcode.com/problems/majority-element/), Easy)

**Problem:** Return the value that appears more than n/2 times. It is guaranteed to exist.

**Example:** `[1, 1, 2, 3, 2, 2, 2]` gives `2`, which appears 4 times out of 7.

**Pattern:** Boyer-Moore voting

**How to recognize it:** "More than half" together with a wish for O(1) space.

**Brute force:** Count each value with a full scan: O(n^2) time. A hash map takes O(n) time on average and O(n) space.

**Key idea:** Pairs of different values cancel. The majority value cannot be cancelled completely.

**Dry run:** the table in [section 9](#9-boyer-moore-voting) uses this input.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int majorityElement(vector<int>& nums) {
        int candidate = 0, count = 0;
        for (int x : nums) {
            if (count == 0) candidate = x;  // everything before has cancelled out
            count += (x == candidate) ? 1 : -1;
        }
        return candidate;  // safe only because a majority is promised
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.majorityElement(nums); };
    assert(run({1, 1, 2, 3, 2, 2, 2}) == 2);
    assert(run({5}) == 5);
    assert(run({3, 2, 3}) == 3);
    assert(run({1, 1, 1, 2, 2, 2, 2}) == 2);  // the majority takes the lead at the very end
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) space, two variables.

**Follow-up:** "What if there may be no majority?" Count it in a second pass, and return it only if the count is above n/2.

### P7. Rotate Array ([LeetCode 189](https://leetcode.com/problems/rotate-array/), Medium)

**Problem:** Move every element k steps (k >= 0) to the right, in the same array. Elements that fall off the end come back at the front.

**Example:** `[1, 2, 3, 4, 5, 6, 7]` with k = 3 gives `[5, 6, 7, 1, 2, 3, 4]`.

**Pattern:** In-place array manipulation

**How to recognize it:** "Rotate", with the follow-up wish for O(1) extra space.

**Brute force:** Rotate by one step, k times: O(n * k) time. Or copy each element to index `(i + k) % n` of a new array: O(n) time but O(n) space.

**Key idea:** The last k elements (after `k %= n`) must move to the front. Reversing the whole array brings them there, but both blocks are now backwards. Reverse each block to repair it.

**Dry run:**

| Step | Array |
|---|---|
| start | `[1, 2, 3, 4, 5, 6, 7]` |
| reverse all | `[7, 6, 5, 4, 3, 2, 1]` |
| reverse the first 3 | `[5, 6, 7, 4, 3, 2, 1]` |
| reverse the other 4 | `[5, 6, 7, 1, 2, 3, 4]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void rotate(vector<int>& nums, int k) {
        k %= (int)nums.size();  // n steps change nothing; LeetCode promises n >= 1
        reverse(nums.begin(), nums.end());
        reverse(nums.begin(), nums.begin() + k);
        reverse(nums.begin() + k, nums.end());
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums, int k) {
        solution.rotate(nums, k);
        return nums;
    };
    assert(run({1, 2, 3, 4, 5, 6, 7}, 3) == vector<int>({5, 6, 7, 1, 2, 3, 4}));
    assert(run({1}, 100) == vector<int>({1}));
    assert(run({1, 2}, 3) == vector<int>({2, 1}));  // k larger than n
    assert(run({1, 2}, 0) == vector<int>({1, 2}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each element is swapped at most twice. O(1) space.

**Follow-up:** "Rotate to the left by k?" That equals rotating right by `n - k % n`.

### P8. Product of Array Except Self ([LeetCode 238](https://leetcode.com/problems/product-of-array-except-self/), Medium)

**Problem:** Return an array where `answer[i]` is the product of all elements except `nums[i]`, in O(n) time and without division. The array has at least two elements. The product of every prefix (a part at the start) and suffix (a part at the end) fits in a 32-bit integer.

**Example:** `[1, 2, 3, 4]` gives `[24, 12, 8, 6]`. For index 1 it is 1 * 3 * 4 = 12.

**Pattern:** Prefix and suffix scan

**How to recognize it:** The answer at `i` needs everything **except** `i`. That is "everything on the left" combined with "everything on the right".

**Brute force:** For each i, multiply all other elements: O(n^2) time.

**Key idea:** First pass: store in `answer[i]` the product of everything to the left. Second pass, from the right: keep the product of everything to the right in one variable and multiply it in.

**Dry run:** the left pass gives `[1, 1, 2, 6]`. Then the right pass:

| i | `answer[i]` before | Product after index i | `answer[i]` after |
|---|---|---|---|
| 3 | 6 | 1 | 6 |
| 2 | 2 | 4 | 8 |
| 1 | 1 | 12 | 12 |
| 0 | 1 | 24 | 24 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> productExceptSelf(vector<int>& nums) {
        int n = nums.size();
        vector<int> answer(n);
        int left = 1;  // int is enough only because of the promise about prefix products
        for (int i = 0; i < n; i++) {
            answer[i] = left;
            left *= nums[i];
        }
        int right = 1;
        for (int i = n - 1; i >= 0; i--) {
            answer[i] *= right;
            right *= nums[i];
        }
        return answer;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.productExceptSelf(nums); };
    assert(run({1, 2, 3, 4}) == vector<int>({24, 12, 8, 6}));
    assert(run({5, 2}) == vector<int>({2, 5}));  // shortest input
    assert(run({-1, 1, 0, -3, 3}) == vector<int>({0, 0, 9, 0, 0}));  // one zero
    assert(run({0, 4, 0}) == vector<int>({0, 0, 0}));  // two zeros
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, two passes. O(1) extra space, because the output array does not count here.

**Follow-up:** More problems of this shape are in [Left and right scans](../05-core-patterns/22-left-and-right-scans.md).

### P9. Majority Element II ([LeetCode 229](https://leetcode.com/problems/majority-element-ii/), Medium)

**Problem:** Return every value that appears more than n/3 times (n/3 rounded down).

**Example:** `[1, 1, 1, 3, 3, 2, 2, 2]` gives `[1, 2]`. Here n = 8, so a value needs at least 3 copies.

**Pattern:** Boyer-Moore voting

**How to recognize it:** "More than n/3" with O(1) space. At most **two** values can pass this bar, because three of them would need more than n elements.

**Brute force:** Count with a hash map: O(n) time on average, O(n) space.

**Key idea:** Keep two candidates with two counts. Sometimes a value matches neither candidate while both counts are positive. Then it cancels **three different values**: itself and one vote of each candidate. This can happen at most n/3 times. Uncancelled values stay counted. A value with more than n/3 copies cannot lose them all, so it ends in a slot with a positive count. A survivor is not always a winner, so verify by counting.

**Dry run:** a slot is written `value:count`.

| x | Slot 1 | Slot 2 | Action |
|---|---|---|---|
| 1 | 1:1 | empty | fill an empty slot |
| 1 | 1:2 | empty | match |
| 1 | 1:3 | empty | match |
| 3 | 1:3 | 3:1 | fill an empty slot |
| 3 | 1:3 | 3:2 | match |
| 2 | 1:2 | 3:1 | cancel three |
| 2 | 1:1 | empty | cancel three |
| 2 | 1:1 | 2:1 | fill an empty slot |

Counting again: 1 and 2 have 3 copies each. Both pass.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> majorityElement(vector<int>& nums) {
        int first = 0, second = 0, count1 = 0, count2 = 0;
        for (int x : nums) {
            // Check both matches before filling, or one value could take both slots.
            if (count1 > 0 && x == first) count1++;
            else if (count2 > 0 && x == second) count2++;
            else if (count1 == 0) first = x, count1 = 1;
            else if (count2 == 0) second = x, count2 = 1;
            else count1--, count2--;
        }
        vector<int> result;
        int limit = nums.size() / 3;
        // An empty slot may still hold an old value, so check only slots with votes.
        if (count1 > 0 && count(nums.begin(), nums.end(), first) > limit) result.push_back(first);
        if (count2 > 0 && count(nums.begin(), nums.end(), second) > limit) result.push_back(second);
        return result;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) {
        vector<int> result = solution.majorityElement(nums);
        sort(result.begin(), result.end());  // any order is accepted
        return result;
    };
    assert(run({1, 1, 1, 3, 3, 2, 2, 2}) == vector<int>({1, 2}));
    assert(run({1, 2, 3}).empty());  // surviving a vote is not proof
    assert(run({0, 0, 0}) == vector<int>({0}));  // 0 is also the start value of the slots
    assert(run({1, 5, 7, 5}) == vector<int>({5}));  // an old 5 remains in the empty slot
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one voting pass and at most two counting passes. O(1) extra space, because the result has at most two values.

**Follow-up:** "More than n/k times?" Keep k - 1 slots. With a simple list of slots, the time becomes O(n * k).

### P10. Next Permutation ([LeetCode 31](https://leetcode.com/problems/next-permutation/), Medium)

**Problem:** Rearrange the numbers into the next larger order, in place. If they are already in the largest order, make them the smallest (ascending).

**Example:** `[1, 3, 5, 4, 2]` gives `[1, 4, 2, 3, 5]`.

**Pattern:** In-place array manipulation

**How to recognize it:** "Next permutation": a permutation is an arrangement of the same items. Orders are compared like words in a dictionary: the first position that differs decides. This is called **lexicographic** order.

**Brute force:** Generate all arrangements, sort them and find the next one. There are up to n! of them, so even writing them takes O(n * n!) time and space.

**Key idea:** Keep the longest possible beginning unchanged, so change things as far to the **right** as you can.

1. From the right, find the first index `pivot` with `nums[pivot] < nums[pivot + 1]`. The tail after it never rises, so that tail is already in its largest order.
2. From the right, find the first value larger than `nums[pivot]`. It is the smallest larger value in the tail. Swap the two.
3. The tail still never rises. Reverse it to make it as small as possible.

With no pivot, reverse the whole array.

**Dry run:**

| Step | Array | Note |
|---|---|---|
| start | `[1, 3, 5, 4, 2]` | |
| find pivot | `[1, 3, 5, 4, 2]` | index 1, because 3 < 5 and `5, 4, 2` only falls |
| swap | `[1, 4, 5, 3, 2]` | 4 is the first value from the right above 3 |
| reverse tail | `[1, 4, 2, 3, 5]` | indexes 2 to 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void nextPermutation(vector<int>& nums) {
        int n = nums.size();
        int pivot = n - 2;
        while (pivot >= 0 && nums[pivot] >= nums[pivot + 1]) pivot--;  // >= handles repeats
        if (pivot >= 0) {
            int j = n - 1;
            while (nums[j] <= nums[pivot]) j--;  // stops, because nums[pivot + 1] is larger
            swap(nums[pivot], nums[j]);
        }
        reverse(nums.begin() + pivot + 1, nums.end());  // pivot == -1 reverses everything
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) {
        solution.nextPermutation(nums);
        return nums;
    };
    assert(run({1, 3, 5, 4, 2}) == vector<int>({1, 4, 2, 3, 5}));
    assert(run({3, 2, 1}) == vector<int>({1, 2, 3}));  // wraps around
    assert(run({1, 5, 1}) == vector<int>({5, 1, 1}));  // repeated values
    assert(run({2, 2}) == vector<int>({2, 2}));        // only one order exists
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: two scans and one reverse. O(1) space.

**Follow-up:** "Is there a library call?" Yes, `std::next_permutation`. Name it, then write the steps.

### P11. Shortest Unsorted Continuous Subarray ([LeetCode 581](https://leetcode.com/problems/shortest-unsorted-continuous-subarray/), Medium)

**Problem:** Find the shortest subarray such that sorting only that part makes the whole array sorted in non-decreasing order (no value is smaller than the one before it). Return its length.

**Example:** `[2, 6, 4, 8, 10, 9, 15]` gives `5`: sort `[6, 4, 8, 10, 9]`.

**Pattern:** Prefix and suffix scan

**How to recognize it:** "Shortest part to sort" asks for only two borders: where the disorder starts and ends. An element shows disorder if something **before** it is bigger, or something **after** it is smaller.

**Brute force:** Sort a copy and find the first and last index that differ: O(n log n) time, O(n) space.

**Key idea:** Call index i "low" if `nums[i]` is smaller than the running maximum from the left. The part after the sorted subarray can hold no low index. So the subarray must reach at least the **last** low index. In the same way, it must start no later than the **first** index whose value is larger than the running minimum from the right.

Those two borders are also enough. Every element after the right border is at least as large as everything before it. Every element before the left border is at most as large as everything after it.

**Dry run:**

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| Value | 2 | 6 | 4 | 8 | 10 | 9 | 15 |
| Maximum from the left | 2 | 6 | 6 | 8 | 10 | 10 | 15 |
| Value < that maximum? | no | no | yes | no | no | yes | no |
| Minimum from the right | 2 | 4 | 4 | 8 | 9 | 9 | 15 |
| Value > that minimum? | no | yes | no | no | yes | no | no |

The right border is the last "yes" from the left scan, 5. The left border is the first "yes" from the right scan, 1. The length is 5 - 1 + 1 = 5.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int findUnsortedSubarray(vector<int>& nums) {
        int n = nums.size();
        int start = 0, end = -1;  // gives length 0 if the array is already sorted
        int highest = INT_MIN, lowest = INT_MAX;
        for (int i = 0; i < n; i++) {
            highest = max(highest, nums[i]);
            if (nums[i] < highest) end = i;  // something bigger stands before it
            int j = n - 1 - i;               // the mirror scan, from the right
            lowest = min(lowest, nums[j]);
            if (nums[j] > lowest) start = j;
        }
        return end - start + 1;
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> nums) { return solution.findUnsortedSubarray(nums); };
    assert(run({2, 6, 4, 8, 10, 9, 15}) == 5);
    assert(run({1, 2, 3, 4}) == 0);
    assert(run({1}) == 0);
    assert(run({1, 2, 2, 2}) == 0);     // equal values are in order
    assert(run({1, 3, 2, 2, 2}) == 4);  // the 3 must move past every 2
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one loop that scans from both sides. O(1) space.

## Common pitfalls

1. **Reading past the end.** `for (int i = 0; i <= (int)v.size(); i++)` visits index n, which does not exist. Use `<`. With `v[i + 1]` in the body, loop only while `i + 1 < n`.
2. **`v.size() - 1` on an empty vector.** `size()` is unsigned, so the result is a huge number, not -1. Write `(int)v.size() - 1`.
3. **Keeping a reference across a `push_back`.** After `int& first = v[0]; v.push_back(5);` the reference may point to freed memory. Keep the index instead.
4. **Mixing up `reserve` and `resize`.** `reserve(n)` changes only the capacity, so `v[0]` on an empty vector is still invalid. `resize(n)` creates elements.
5. **Erasing inside a forward loop.** After `v.erase(v.begin() + i)`, the next element slides into index i, and `i++` skips it. The loop can also cost O(n^2). Use a write index.
6. **Forgetting `k %= n`.** `nums.begin() + k` with k > n is outside the array. With an empty array, return first: `k % 0` is invalid.

## Practice list

- [ ] [Third Maximum Number](https://leetcode.com/problems/third-maximum-number/) (LeetCode 414, Easy): extend the top-two scan to three distinct values.
- [ ] [Duplicate Zeros](https://leetcode.com/problems/duplicate-zeros/) (LeetCode 1089, Easy): count first, then fill from the back.
- [ ] [Sum of Beauty in the Array](https://leetcode.com/problems/sum-of-beauty-in-the-array/) (LeetCode 2012, Medium): maximum from the left and minimum from the right.
- [ ] [Non-decreasing Array](https://leetcode.com/problems/non-decreasing-array/) (LeetCode 665, Medium): at the first drop, decide which of the two values to change.
- [ ] [Previous Permutation With One Swap](https://leetcode.com/problems/previous-permutation-with-one-swap/) (LeetCode 1053, Medium): mirror the idea of next permutation, and watch repeated values.
- [ ] [Next Greater Element III](https://leetcode.com/problems/next-greater-element-iii/) (LeetCode 556, Medium): next permutation on the digits, then check the 32-bit limit.
- [ ] [First Missing Positive](https://leetcode.com/problems/first-missing-positive/) (LeetCode 41, Hard): put each value at its own index, as in cyclic sort.

## Interview questions

<details>
<summary><strong>Q1. Why is array indexing O(1)?</strong></summary>

Elements of the same size sit side by side. So the address of element i is the start address plus i times the element size, the same work for any i.

</details>

<details>
<summary><strong>Q2. A push_back sometimes copies the whole vector. Why do we call it O(1)?</strong></summary>

The capacity grows by a constant factor. With doubling, all the copies for n pushes add up to less than 2n. So n pushes cost O(n) together, and each is amortized O(1). A single push can still be O(n).

</details>

<details>
<summary><strong>Q3. Why double the capacity instead of adding 100 slots?</strong></summary>

Adding a fixed amount means a resize every 100 pushes, and each resize copies everything. The total then grows like n^2. Multiplying by a factor above 1 keeps the total copies O(n). A smaller factor wastes less memory but copies more.

</details>

<details>
<summary><strong>Q4. Why does Boyer-Moore voting work, and when does it give a wrong answer?</strong></summary>

It cancels pairs of different values. A majority has more copies than there can be pairs, so it survives. Without a majority, the candidate proves nothing, so count it again.

</details>
