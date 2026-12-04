# Two Pointers: Same Direction

> **Level:** Beginner · **Priority:** T1 · **Time:** 180 min · **Read first:** [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md), [Strings from zero](../02-arrays-strings-hashing/02-strings-from-zero.md) · **Next:** [Fast and slow pointers](03-fast-and-slow-pointers.md)

Two indexes walk through the data in the same direction, and neither one ever turns back. This chapter shows how to use them to clean an array in place, compare two sequences, fill an array from the back and handle blocks of equal items.

## Quick revision

- A **pointer** here is only an index into an array or a string.
- **Read and write pointers:** `read` visits every item. `write` marks the next free place for an item you keep.
- **The promise:** `nums[0 .. write-1]` holds exactly the kept items seen so far, in their old order.
- It is safe because `write <= read`. You never destroy an item that you have not read.
- After filtering, the new length is `write`. The array itself did not shrink.
- **Remove duplicates from a sorted array, keeping k copies (k >= 1):** keep `x` if `write < k` or `x != nums[write - k]`.
- **Subsequence check:** walk through the long string. Move the short pointer only on a match.
- **Merge two sorted arrays:** take the smaller front item, and move only that pointer.
- **Output longer than the input, in the same array:** count the final length first, then **write from the back**.
- **Run-length grouping:** move `end` while it matches the item at `start`, handle the block, set `start = end`.
- A loop inside a loop is still O(n) when its index never moves back.
- **Not a sliding window:** a window keeps a summary of everything between its two ends. Here you do not.
- Check what must happen when one sequence ends before the other.

## How to recognize it

Ask these four questions. If all four answers are yes, use two pointers in the same direction.

1. Is the input one or more **sequences** (arrays or strings) that you can handle from one end to the other?
2. Can you decide what to do with the current item by looking at a **few things only**, such as the last kept item, the item at the other pointer or the current block?
3. Is each decision **final**, so that no pointer ever has to move back? (P12 is the exception: it steps back on purpose, and shows why the cost stays acceptable.)
4. Does walking **in order** fit the task, because you must keep the order, match it or use sorted input? (Or the order is free, as in P1.)

Then choose the shape:

```mermaid
flowchart TD
    A["Two indexes, one direction"] --> B{"How many inputs?"}
    B -->|"two"| C{"Where does the result go?"}
    C -->|"a yes or no, a number or a new array"| D["Two sequences: match or merge"]
    C -->|"into one input with free room at the end"| E["Write from the back"]
    B -->|"one"| F{"What do you do?"}
    F -->|"drop or move items in place"| G["Read and write pointers"]
    F -->|"make the array longer in place"| E
    F -->|"work with blocks of equal neighbors"| H["Run-length grouping"]
```

| Words or shapes in the problem | What they tell you |
|---|---|
| "remove ... **in place**", "O(1) extra memory", "return k" | Read and write pointers |
| "move all x to the end, keep the order of the others" | Read and write pointers, with a swap |
| "**sorted** array, remove duplicates", "at most twice" | Compare with an item you already kept |
| "is s a **subsequence** of t", "by deleting some characters" | Two sequences. Match as early as possible |
| "two **sorted** arrays": merge, common values, differences | Two sequences. Advance the smaller front item |
| "free space at the **end**", "shift the other elements to the right" | Write from the back |
| "**consecutive** equal characters", "groups", "long pressed", "compress" | Run-length grouping |
| "abbreviation", "version numbers", a string mixed with numbers | Two sequences, and one pointer jumps over a whole number |
| "pieces move left or right but **cannot pass** each other" | Match the pieces in order, then compare their indexes |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| A sorted array and "two numbers with this sum" | [Two pointers: opposite ends](01-two-pointers-opposite-ends.md) | A sum is steered by moving one pointer from each side. |
| "longest" or "shortest" **substring** with a rule about counts or sums | [Variable sliding window](05-sliding-window-variable.md) | You must keep a summary of all items between the pointers, and remove from it. |
| "is p a **substring** of t" (no gaps) | [KMP](../10-string-algorithms/02-kmp.md) | With no gaps allowed, a mismatch forces a pointer to go back. |
| A linked list: the middle, or a cycle | [Fast and slow pointers](03-fast-and-slow-pointers.md) | The trick is the difference in speed, not reading and writing. |
| "**longest** common subsequence", "edit distance" | [LCS and edit distance](../09-dynamic-programming/07-lcs-and-edit-distance.md) | At a mismatch you do not know which side to skip, so one greedy walk can be wrong. |
| "remove k digits to make the smallest number" | [Monotonic stack](12-monotonic-stack.md) | A later digit can force you to remove digits you already kept. |
| Values from 1 to n, "find the missing number", O(1) space | [Cyclic sort](10-cyclic-sort.md) | Each value is sent to its own index, which can be to the left or the right. |
| Merge **k** sorted lists, where k is large | [K-way merge](16-k-way-merge.md) | Checking all k fronts each step is too slow. A heap finds the smallest. |
| A few lookups in a very long sorted array | [Binary search](../04-sorting-searching/06-binary-search-basics.md) | Jumping is faster than walking past every item. |

## 1. The idea in plain English

A row in a cinema has empty seats between the people. You want everyone to sit together at the left, in the same order. You walk along the row once. Each person you meet moves to the first free seat on the left. You only need to remember two places: the seat you are looking at, and the first free seat.

Here is a tiny problem: **remove every 0 from `[4, 0, 7, 0, 9]` without a second array.**

| read | `nums[read]` | Keep? | `nums` after | write after |
|---|---|---|---|---|
| 0 | 4 | yes | `[4, 0, 7, 0, 9]` | 1 |
| 1 | 0 | no | `[4, 0, 7, 0, 9]` | 1 |
| 2 | 7 | yes | `[4, 7, 7, 0, 9]` | 2 |
| 3 | 0 | no | `[4, 7, 7, 0, 9]` | 2 |
| 4 | 9 | yes | `[4, 7, 9, 0, 9]` | 3 |

The answer is the first 3 items: `[4, 7, 9]`. The items after them are leftovers, and you ignore them.

At any moment the array has three zones. This picture shows the moment before `read = 4` is handled:

```text
index:    0    1  |  2    3  |  4
nums:     4    7  |  7    0  |  9
                     ^          ^
                   write       read

zone 1: [0, write)     kept items, final
zone 2: [write, read)  already read, free to overwrite
zone 3: [read, end)    not read yet
```

## 2. Read and write pointers: filtering in place

**In place** means that you change the input itself and use only O(1) extra memory. **Filtering** means keeping some items and dropping the others.

### Why it works

The loop keeps one promise, called an **invariant** (a statement that is true before and after every step): `nums[0 .. write-1]` holds exactly the items to keep from `nums[0 .. read-1]`, in their old order.

- It is true at the start, because both zones are empty.
- If you keep `nums[read]`, you copy it to `nums[write]` and add 1 to `write`. The kept zone grows by that item.
- If you drop it, `write` does not move.

`write` grows by at most 1 per step and `read` grows by exactly 1. So `write <= read`, and you never overwrite an unread item.

### The template and its variants

Only the **keep test** changes.

| Task | Keep `x = nums[read]` when | Needs |
|---|---|---|
| Remove one value | `x != val` | nothing |
| Remove zeros | `x != 0` | nothing |
| Keep one copy of each value | `write == 0` or `x != nums[write - 1]` | sorted input |
| Keep at most k copies | `write < k` or `x != nums[write - k]` | sorted input, k >= 1 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Keeps the items that pass the test. Returns the new length.
template <class Test>
int filterInPlace(vector<int>& nums, Test keep) {
    int write = 0;
    for (int read = 0; read < (int)nums.size(); read++) {
        if (keep(nums[read])) nums[write++] = nums[read];
    }
    return write;
}

// Sorted input, k >= 1. Keeps at most k copies of each value.
int keepAtMost(vector<int>& nums, int k) {
    int write = 0;
    for (int read = 0; read < (int)nums.size(); read++) {
        // compare with the kept zone, never with nums[read - k], which may be overwritten
        if (write < k || nums[read] != nums[write - k]) nums[write++] = nums[read];
    }
    return write;
}

int main() {
    vector<int> a = {4, 0, 7, 0, 9};
    a.resize(filterInPlace(a, [](int x) { return x != 0; }));  // resize drops the leftovers
    assert(a == vector<int>({4, 7, 9}));

    vector<int> empty;
    assert(keepAtMost(empty, 1) == 0);

    vector<int> b = {2, 2, 2, 2, 5, 5, 8};
    b.resize(keepAtMost(b, 3));
    assert(b == vector<int>({2, 2, 2, 5, 5, 8}));

    cout << "All tests passed\n";
}
```

Both functions use O(n) time and O(1) extra space. The library has `std::remove` and `std::unique`, which compact the same way. In an interview, ask before you use them.

## 3. Two sequences at once

Now each pointer lives in its **own** array or string. Each step compares the two front items, then moves one pointer or both.

| Task | Compare `a[i]` and `b[j]` | Who moves |
|---|---|---|
| Is `a` a subsequence of `b`? | equal or not | `j` always, `i` only on a match |
| Merge two sorted arrays | take the smaller one | the pointer you took from |
| Common values of two sorted arrays | smaller, or equal | the smaller one; both when equal, and output the value |

A **subsequence** is what remains after you delete zero or more items, without changing the order of the rest. `"ace"` is a subsequence of `"abcde"`. A **substring** has no gaps, so `"ace"` is not a substring.

Take common values in `a = [1, 3, 5]` and `b = [3, 4, 5]`:

| i | j | Compare | Action | Output |
|---|---|---|---|---|
| 0 | 0 | 1 < 3 | move `i` | `[]` |
| 1 | 0 | 3 = 3 | output 3, move both | `[3]` |
| 2 | 1 | 5 > 4 | move `j` | `[3]` |
| 2 | 2 | 5 = 5 | output 5, move both | `[3, 5]` |

Why is it safe to drop the 1? Everything left in `b` is at least 3, because `b` is sorted. So the 1 has no partner. This works at every step.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> mergeSorted(const vector<int>& a, const vector<int>& b) {
    vector<int> out;
    int i = 0, j = 0, n = a.size(), m = b.size();
    while (i < n && j < m) {
        if (a[i] <= b[j]) out.push_back(a[i++]);  // <= takes from a first on a tie
        else out.push_back(b[j++]);
    }
    while (i < n) out.push_back(a[i++]);  // only one of these two loops does any work
    while (j < m) out.push_back(b[j++]);
    return out;
}

// A value that appears x times in a and y times in b appears min(x, y) times here.
vector<int> commonValues(const vector<int>& a, const vector<int>& b) {
    vector<int> out;
    int i = 0, j = 0, n = a.size(), m = b.size();
    while (i < n && j < m) {
        if (a[i] < b[j]) i++;
        else if (b[j] < a[i]) j++;
        else { out.push_back(a[i]); i++; j++; }
    }
    return out;  // no tail loop: a leftover item has no partner
}

int main() {
    assert(mergeSorted({1, 3, 5}, {3, 4, 5}) == vector<int>({1, 3, 3, 4, 5, 5}));
    assert(mergeSorted({}, {2, 7}) == vector<int>({2, 7}));
    assert(commonValues({1, 3, 5}, {3, 4, 5}) == vector<int>({3, 5}));
    assert(commonValues({2, 2, 2}, {2, 2}) == vector<int>({2, 2}));
    assert(commonValues({1, 2}, {}).empty());
    cout << "All tests passed\n";
}
```

Merging costs O(n + m) time and O(n + m) space for the output. Finding the common values costs O(n + m) time and O(1) space besides the output. Merging is the heart of [merge sort](../04-sorting-searching/02-merge-sort.md).

## 4. Writing from the back

Sometimes the output is **longer** than the input and must stay in the same array. If you write from the front, you destroy items that you have not read yet. The free room is at the end, so you start there.

[Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) works like this, and it is solved in [Arrays from zero](../02-arrays-strings-hashing/01-arrays-from-zero.md). Here is another classic: **replace every space in a string with `%20`, in the same string.**

1. Count the spaces. Each space adds 2 characters, so you know the final length.
2. Grow the string to that length.
3. Read from the old end and write at the new end.

For `"a b"` the final length is 3 + 2 = 5. (`_` shows a space and `.` shows a new slot with no useful value.)

```text
start            a _ b . .     read = 2, write = 4
copy 'b'         a _ b . b     read = 1, write = 3
replace space    a % 2 0 b     read = 0, write = 0
copy 'a'         a % 2 0 b     done
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void encodeSpaces(string& s) {
    int oldLength = s.size();
    int spaces = count(s.begin(), s.end(), ' ');
    s.resize(oldLength + 2 * spaces);
    int write = (int)s.size() - 1;
    for (int read = oldLength - 1; read >= 0; read--) {
        if (s[read] == ' ') {
            s[write--] = '0';  // backwards, so the last character goes first
            s[write--] = '2';
            s[write--] = '%';
        } else {
            s[write--] = s[read];
        }
    }
}

int main() {
    string a = "a b";
    encodeSpaces(a);
    assert(a == "a%20b");
    string b = "  ";
    encodeSpaces(b);
    assert(b == "%20%20");
    string c = "";
    encodeSpaces(c);
    assert(c == "");
    cout << "All tests passed\n";
}
```

**Why it is safe:** `write - read` equals 2 times the number of spaces in `s[0 .. read]`. So `write` is never left of `read`. At a space that difference is at least 2, so all three writes stay at `read` or to its right. The cost is O(L) time, where L is the final length, and O(1) extra space besides the growth of the string.

## 5. Run-length grouping

A **run** (or block) is a longest possible stretch of equal neighbors. `"aaabcc"` has three runs: `aaa`, `b` and `cc`.

The shape is always the same. `start` is the first item of a run. `end` moves until the item changes. Then the next run starts at `end`.

| start | end stops at | Run | Length |
|---|---|---|---|
| 0 | 3 | `aaa` | 3 |
| 3 | 4 | `b` | 1 |
| 4 | 6 | `cc` | 2 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<pair<char, int>> runs(const string& s) {
    vector<pair<char, int>> result;
    int n = s.size();
    for (int start = 0, end = 0; start < n; start = end) {
        while (end < n && s[end] == s[start]) end++;  // check the bound first
        result.push_back({s[start], end - start});    // the run is s[start .. end-1]
    }
    return result;
}

int main() {
    assert(runs("aaabcc") == (vector<pair<char, int>>{{'a', 3}, {'b', 1}, {'c', 2}}));
    assert(runs("").empty());
    assert(runs("zzzz") == (vector<pair<char, int>>{{'z', 4}}));  // the last run is not lost
    cout << "All tests passed\n";
}
```

It is O(n) time, because `end` only moves forward and passes each character once. The list of runs takes O(r) space for r runs. If you handle each run at once and keep no list, the space is O(1).

For other grouping rules, change the test in the `while`. For "numbers that rise by exactly 1", compare with the **previous** item (`a[end] == a[end - 1] + 1`). Then you must also set `end = start + 1` before that loop. If `end` equals `start`, the first test reads `a[-1]` in the first run. In a later run it fails at once, so `start` never moves. To combine runs with a write pointer, see [String Compression](https://leetcode.com/problems/string-compression/), solved in [Strings from zero](../02-arrays-strings-hashing/02-strings-from-zero.md).

## 6. Same direction versus the other two-pointer patterns

| Pattern | The pointers | What lies between them | Typical question |
|---|---|---|---|
| Read and write | same array, `write <= read` | leftovers that you may overwrite | "remove these items in place" |
| Two sequences | one pointer in each input | nothing, they are in different inputs | "is s a subsequence of t" |
| [Variable sliding window](05-sliding-window-variable.md) | same array, `left <= right` | **the candidate answer**, with a sum or counts that you keep up to date | "longest substring with ..." |
| [Fast and slow](03-fast-and-slow-pointers.md) | same list, different speeds | not important | "does the list have a cycle" |
| [Opposite ends](01-two-pointers-opposite-ends.md) | start at both ends, move inward | the items still possible | "pair with this sum in a sorted array" |

"Longest subarray (a part with no gaps) with at most two 2s" is not filtering: it must count the 2s inside. If you must **undo** an item's effect when `left` passes it, you have a window.

## 7. Solved problems

### P1. Remove Element ([LeetCode 27](https://leetcode.com/problems/remove-element/), Easy)

**Problem:** Remove every copy of `val` from `nums`, in place. Return k, the number of items left. They must fill the first k places, in any order.

**Example:** `nums = [3, 2, 4, 3, 5]`, `val = 3` gives `k = 3`, with `[2, 4, 5]` in front.

**Pattern:** Two pointers: same direction, In-place array manipulation

**How to recognize it:** "Remove", "in place" and "return k". The decision for an item depends only on that item.

**Brute force:** Erase each match. O(n^2) time, because one erase can shift almost n items.

**Key idea:** Do not delete anything. Copy each item that survives to the next free place at the front.

**Dry run:**

| read | `nums[read]` | Keep? | `nums` after | write after |
|---|---|---|---|---|
| 0 | 3 | no | `[3, 2, 4, 3, 5]` | 0 |
| 1 | 2 | yes | `[2, 2, 4, 3, 5]` | 1 |
| 2 | 4 | yes | `[2, 4, 4, 3, 5]` | 2 |
| 3 | 3 | no | `[2, 4, 4, 3, 5]` | 2 |
| 4 | 5 | yes | `[2, 4, 5, 3, 5]` | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int removeElement(vector<int>& nums, int val) {
        int write = 0;
        for (int read = 0; read < (int)nums.size(); read++) {
            if (nums[read] != val) nums[write++] = nums[read];
        }
        return write;
    }
};

int main() {
    Solution solution;
    auto kept = [&](vector<int> a, int val) {
        a.resize(solution.removeElement(a, val));
        return a;
    };
    assert(kept({3, 2, 4, 3, 5}, 3) == vector<int>({2, 4, 5}));
    assert(kept({}, 1).empty());
    assert(kept({7, 7, 7}, 7).empty());             // everything is removed
    assert(kept({1, 2}, 9) == vector<int>({1, 2}));  // nothing is removed
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because `read` visits each item once. O(1) extra space.

**Follow-up:** "`val` is rare and order does not matter. Can you write less?" Overwrite a match with the last item and make the array one shorter. Do not move on yet, because the item you brought in may also equal `val`. This writes once per removed item. Return the final length.

### P2. Move Zeroes ([LeetCode 283](https://leetcode.com/problems/move-zeroes/), Easy)

**Problem:** Move all zeros to the end of the array, in place. The other numbers keep their order.

**Example:** `[0, 1, 0, 3, 12]` becomes `[1, 3, 12, 0, 0]`.

**Pattern:** Two pointers: same direction, In-place array manipulation

**How to recognize it:** "Move to the end" while "keeping the relative order", with no copy of the array.

**Brute force:** Shift the rest left at every zero: O(n^2).

**Key idea:** **Swap** each non-zero item into position `write`. The zone between `write` and `read` then holds only zeros, so the swap sends a zero backwards and breaks no order.

**Dry run:**

| read | `nums[read]` | Action | `nums` after | write after |
|---|---|---|---|---|
| 0 | 0 | skip | `[0, 1, 0, 3, 12]` | 0 |
| 1 | 1 | swap positions 1 and 0 | `[1, 0, 0, 3, 12]` | 1 |
| 2 | 0 | skip | `[1, 0, 0, 3, 12]` | 1 |
| 3 | 3 | swap positions 3 and 1 | `[1, 3, 0, 0, 12]` | 2 |
| 4 | 12 | swap positions 4 and 2 | `[1, 3, 12, 0, 0]` | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void moveZeroes(vector<int>& nums) {
        int write = 0;
        for (int read = 0; read < (int)nums.size(); read++) {
            if (nums[read] != 0) swap(nums[write++], nums[read]);  // may swap an item with itself
        }
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a) {
        solution.moveZeroes(a);
        return a;
    };
    assert(run({0, 1, 0, 3, 12}) == vector<int>({1, 3, 12, 0, 0}));
    assert(run({0}) == vector<int>({0}));
    assert(run({4, 5}) == vector<int>({4, 5}));              // no zeros: only self swaps
    assert(run({0, 0, -1}) == vector<int>({-1, 0, 0}));      // negative numbers are not zeros
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one swap at most per item. O(1) extra space.

**Follow-up:** "Can you do fewer operations?" Swap only when `read != write`. Another way is to copy the non-zero items forward and then fill the tail with zeros, which writes each position at most once.

### P3. Remove Duplicates from Sorted Array ([LeetCode 26](https://leetcode.com/problems/remove-duplicates-from-sorted-array/), Easy)

**Problem:** The array is sorted from small to large (equal values allowed). Keep one copy of each value at the front, in place, and return how many there are.

**Example:** `[1, 1, 2, 2, 3]` gives `3`, with `[1, 2, 3]` in front.

**Pattern:** Two pointers: same direction, In-place array manipulation

**How to recognize it:** "Sorted" puts equal values next to each other. "In place" asks for a write pointer.

**Brute force:** Use a `set`: O(n log n) time and O(n) space.

**Key idea:** A value is new exactly when it differs from the **last kept** value. If it is equal, it is already kept. If it differs, it is larger than every kept value, so it cannot be among them.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        int write = 0;
        for (int read = 0; read < (int)nums.size(); read++) {
            // write == 0 comes first, so nums[-1] is never read
            if (write == 0 || nums[read] != nums[write - 1]) nums[write++] = nums[read];
        }
        return write;
    }
};

int main() {
    Solution solution;
    auto kept = [&](vector<int> a) {
        a.resize(solution.removeDuplicates(a));
        return a;
    };
    assert(kept({1, 1, 2, 2, 3}) == vector<int>({1, 2, 3}));
    assert(kept({5}) == vector<int>({5}));
    assert(kept({2, 2, 2, 2}) == vector<int>({2}));
    assert(kept({-3, -1, 0, 0, 0, 4}) == vector<int>({-3, -1, 0, 4}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) extra space.

**Follow-up:** "Allow two copies." That is [P8](#p8-remove-duplicates-from-sorted-array-ii-leetcode-80-medium).

### P4. Is Subsequence ([LeetCode 392](https://leetcode.com/problems/is-subsequence/), Easy)

**Problem:** Is `s` a subsequence of `t`? That means you can get `s` by deleting some characters of `t` (maybe none).

**Example:** `s = "abc"`, `t = "ahbgdc"` gives `true`. `s = "axc"` gives `false`, because `t` has no `x`.

**Pattern:** Two pointers: same direction

**How to recognize it:** "Subsequence" with one fixed string to find, and a yes or no answer.

**Brute force:** Try every way of deleting characters from `t`. That is 2^n ways for n characters, each O(n) to compare.

**Key idea:** Match each character of `s` at the **earliest** possible place in `t`. This is a **greedy** rule: take the first chance and never change it.

Why is the earliest place safe? If greedy finishes `s`, it has shown you a match. Now suppose any match exists. Greedy puts the first character no later than that match does. So the place where that match puts the second character is still open to greedy, and so on. Greedy never gets stuck. Therefore it finishes `s` exactly when a match exists.

**Dry run:** `s = "abc"`, `t = "ahbgdc"`. `i` counts the matched characters of `s`.

| j | `t[j]` | Waiting for `s[i]` | Match? | i after |
|---|---|---|---|---|
| 0 | a | a | yes | 1 |
| 1 | h | b | no | 1 |
| 2 | b | b | yes | 2 |
| 3 | g | c | no | 2 |
| 4 | d | c | no | 2 |
| 5 | c | c | yes | 3 |

`i` equals the length of `s`, so the answer is `true`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isSubsequence(string s, string t) {
        int i = 0, n = s.size();
        for (int j = 0; j < (int)t.size() && i < n; j++) {
            if (s[i] == t[j]) i++;  // each character of t is used at most once
        }
        return i == n;
    }
};

int main() {
    Solution solution;
    assert(solution.isSubsequence("abc", "ahbgdc"));
    assert(!solution.isSubsequence("axc", "ahbgdc"));
    assert(solution.isSubsequence("", "abc"));      // delete everything
    assert(!solution.isSubsequence("a", ""));
    assert(!solution.isSubsequence("aa", "ab"));    // one 'a' cannot be used twice
    assert(!solution.isSubsequence("ca", "abc"));   // right letters, wrong order
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, where n is the length of `t`. O(1) extra space besides the arguments.

**Follow-up:** "Billions of strings `s` arrive for the same `t`." Preprocess `t` once: for each letter, store the sorted list of its positions. For each character of `s`, binary search for the first position after the previous match. Each query then costs O(|s| log |t|), where `|s|` means the length of `s`.

### P5. Long Pressed Name ([LeetCode 925](https://leetcode.com/problems/long-pressed-name/), Easy)

**Problem:** Someone types `name`. A key may stick and print its character extra times. Can `typed` be the result?

**Example:** `name = "alex"`, `typed = "aaleex"` gives `true`. `name = "saeed"`, `typed = "ssaaedd"` gives `false`, because one `e` is missing.

**Pattern:** Run-length grouping, Two pointers: same direction

**How to recognize it:** A key that repeats only makes **runs longer**. So compare the two strings run by run.

**Key idea:** `typed` is possible exactly when both strings have the same run letters in the same order, and each run in `typed` is at least as long. A stuck key only adds copies of its own character, so these rules are necessary. They are also enough: for each run, the extra characters come from sticking the last key of that run.

**Dry run:** `name = "saeed"`, `typed = "ssaaedd"`.

| Run letter | Length in `name` | Length in `typed` | OK? |
|---|---|---|---|
| s | 1 | 2 | yes |
| a | 1 | 2 | yes |
| e | 2 | 1 | no, return `false` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isLongPressedName(string name, string typed) {
        int i = 0, j = 0, n = name.size(), m = typed.size();
        while (i < n && j < m) {
            char letter = name[i];
            if (typed[j] != letter) return false;
            int nameRun = 0, typedRun = 0;
            while (i < n && name[i] == letter) { i++; nameRun++; }
            while (j < m && typed[j] == letter) { j++; typedRun++; }
            if (typedRun < nameRun) return false;
        }
        return i == n && j == m;  // leftover runs on either side are not allowed
    }
};

int main() {
    Solution solution;
    assert(solution.isLongPressedName("alex", "aaleex"));
    assert(!solution.isLongPressedName("saeed", "ssaaedd"));
    assert(solution.isLongPressedName("a", "a"));
    assert(!solution.isLongPressedName("alex", "alexxr"));  // extra letter at the end
    assert(!solution.isLongPressedName("abc", "ab"));       // typed ends too early
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time, because both indexes only move forward. O(1) extra space besides the arguments.

### P6. Valid Word Abbreviation ([LeetCode 408](https://leetcode.com/problems/valid-word-abbreviation/), Easy, Premium)

**Problem:** An abbreviation replaces some non-empty, non-adjacent pieces of a word with their lengths. A length has no leading zero. Does `abbr` fit `word`?

**Example:** `word = "substitution"`, `abbr = "s10n"` gives `true`: `s`, skip 10, `n`. `"s010n"` gives `false`, because of the leading zero.

**Pattern:** Two pointers: same direction, String parsing

**How to recognize it:** Two strings are read left to right, but they do not move at the same speed. A number in one means a **jump** in the other.

**Key idea:** For a letter, both pointers must see the same character. For a digit, read the **whole** number, then jump the word pointer by that amount. At the end the word pointer must be exactly at the end. Adjacent pieces need no check, because two numbers side by side read as one.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool validWordAbbreviation(string word, string abbr) {
        int i = 0, j = 0, n = word.size(), m = abbr.size();
        while (j < m) {
            if (isdigit((unsigned char)abbr[j])) {
                if (abbr[j] == '0') return false;  // a number may not start with 0
                int skip = 0;
                while (j < m && isdigit((unsigned char)abbr[j])) {
                    skip = skip * 10 + (abbr[j++] - '0');
                    if (skip > n) return false;    // too long already, and this avoids overflow
                }
                i += skip;
            } else {
                if (i >= n || word[i] != abbr[j]) return false;  // i may have jumped past the end
                i++;
                j++;
            }
        }
        return i == n;
    }
};

int main() {
    Solution solution;
    assert(solution.validWordAbbreviation("substitution", "s10n"));
    assert(!solution.validWordAbbreviation("substitution", "s010n"));
    assert(!solution.validWordAbbreviation("apple", "a2e"));
    assert(solution.validWordAbbreviation("hi", "2"));
    assert(!solution.validWordAbbreviation("hi", "1"));           // one letter is not covered
    assert(!solution.validWordAbbreviation("hi", "9999999999"));  // huge number
    cout << "All tests passed\n";
}
```

**Complexity:** O(m) time, where m is the length of `abbr`, because a jump costs O(1). O(1) extra space besides the arguments.

### P7. Duplicate Zeros ([LeetCode 1089](https://leetcode.com/problems/duplicate-zeros/), Easy)

**Problem:** In a fixed-length array, write every zero twice and shift the later items right. Items pushed past the end are lost. Change the array in place.

**Example:** `[1, 0, 2, 0, 3]` becomes `[1, 0, 0, 2, 0]`.

**Pattern:** Two pointers: same direction, In-place array manipulation

**How to recognize it:** "In place" and "shift to the right". The output grows inside the same array.

**Brute force:** At each zero, shift the whole tail right by one. O(n^2) time.

**Key idea:** Imagine a longer array of length n + z, where z is the number of zeros. Fill it **from the back**, and skip every write that falls at index n or beyond. `write - read` equals the number of zeros in `arr[0 .. read]`, so a write never destroys an unread item.

**Dry run:** n = 5 and z = 2, so `write` starts at 6.

| read | `arr[read]` | write at | `arr` after |
|---|---|---|---|
| 4 | 3 | 6 (outside) | `[1, 0, 2, 0, 3]` |
| 3 | 0 | 5 (outside), 4 | `[1, 0, 2, 0, 0]` |
| 2 | 2 | 3 | `[1, 0, 2, 2, 0]` |
| 1 | 0 | 2, 1 | `[1, 0, 0, 2, 0]` |
| 0 | 1 | 0 | `[1, 0, 0, 2, 0]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    void duplicateZeros(vector<int>& arr) {
        int n = arr.size();
        int zeros = count(arr.begin(), arr.end(), 0);
        int write = n + zeros - 1;
        for (int read = n - 1; read >= 0; read--, write--) {
            if (write < n) arr[write] = arr[read];
            if (arr[read] == 0) {
                write--;                       // the second copy of the zero
                if (write < n) arr[write] = 0;
            }
        }
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a) {
        solution.duplicateZeros(a);
        return a;
    };
    assert(run({1, 0, 2, 0, 3}) == vector<int>({1, 0, 0, 2, 0}));
    assert(run({1, 0, 2, 3, 0, 4, 5, 0}) == vector<int>({1, 0, 0, 2, 3, 0, 0, 4}));
    assert(run({1, 2, 3}) == vector<int>({1, 2, 3}));  // no zeros
    assert(run({0}) == vector<int>({0}));
    assert(run({7, 0}) == vector<int>({7, 0}));        // only one copy of the last zero fits
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time: one pass to count and one to write. O(1) extra space.

### P8. Remove Duplicates from Sorted Array II ([LeetCode 80](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/), Medium)

**Problem:** In a sorted array, keep each value **at most twice**, in place. Return the new length.

**Example:** `[1, 1, 1, 2, 2, 3]` gives `5`, with `[1, 1, 2, 2, 3]` in front.

**Pattern:** Two pointers: same direction, In-place array manipulation

**How to recognize it:** The same words as P3, with "at most twice".

**Brute force:** Count the values in a map and rebuild the array. O(n log n) time with `map` and O(n) space.

**Key idea:** Compare `x` with `nums[write - 2]`, the item two places back in the **kept** zone. The kept zone is sorted and holds nothing larger than `x`. If `nums[write - 2] == x`, then `nums[write - 1]` is also `x`, so two copies are already there. If it differs, at most one copy of `x` is kept, so there is room.

**Dry run:**

| read | x | `nums[write - 2]` | Keep? | `nums` after | write after |
|---|---|---|---|---|---|
| 0 | 1 | none | yes | `[1, 1, 1, 2, 2, 3]` | 1 |
| 1 | 1 | none | yes | `[1, 1, 1, 2, 2, 3]` | 2 |
| 2 | 1 | 1 | no | `[1, 1, 1, 2, 2, 3]` | 2 |
| 3 | 2 | 1 | yes | `[1, 1, 2, 2, 2, 3]` | 3 |
| 4 | 2 | 1 | yes | `[1, 1, 2, 2, 2, 3]` | 4 |
| 5 | 3 | 2 | yes | `[1, 1, 2, 2, 3, 3]` | 5 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        int write = 0;
        for (int read = 0; read < (int)nums.size(); read++) {
            if (write < 2 || nums[read] != nums[write - 2]) nums[write++] = nums[read];
        }
        return write;
    }
};

int main() {
    Solution solution;
    auto kept = [&](vector<int> a) {
        a.resize(solution.removeDuplicates(a));
        return a;
    };
    assert(kept({1, 1, 1, 2, 2, 3}) == vector<int>({1, 1, 2, 2, 3}));
    assert(kept({0, 0, 1, 1, 1, 1, 2, 3, 3}) == vector<int>({0, 0, 1, 1, 2, 3, 3}));
    assert(kept({6, 6, 6, 6}) == vector<int>({6, 6}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, one pass. O(1) extra space.

**Follow-up:** "At most k copies?" Replace both 2s with k. See `keepAtMost` in section 2.

### P9. Move Pieces to Obtain a String ([LeetCode 2337](https://leetcode.com/problems/move-pieces-to-obtain-a-string/), Medium)

**Problem:** A string holds pieces `L` and `R` and blanks `_`. An `L` may step left into a blank, and an `R` may step right into a blank. Can `start` become `target`? Both have the same length.

**Example:** `start = "_L__R__R_"`, `target = "L______RR"` gives `true`. `"R_L_"` to `"__LR"` gives `false`, because the two pieces would have to pass each other.

**Pattern:** Two pointers: same direction

**How to recognize it:** Pieces move but **never jump over each other**. So their order is fixed, and the k-th piece of `start` must become the k-th piece of `target`.

**Brute force:** Search over all reachable strings with [BFS](../08-graphs/04-bfs-shortest-path-patterns.md). The number of strings grows exponentially with n.

**Key idea:** Skip the blanks in both strings and pair the pieces in order. Each pair needs the same letter. An `L` at index `i` with target index `j` needs `i >= j`. An `R` needs `i <= j`.

These rules are necessary, because pieces keep their order and each type moves one way only. They are also enough. If some `L` must still move, take the first such `L`. A piece directly on its left would have to end even further left, so it would be an earlier `L` that must move. There is none. So the left cell is blank and your `L` can step. If only `R`s must move, use the same argument with the last one. A step keeps both rules true, so repeat until every piece arrives.

**Dry run:** on the first example.

| Pair | Letter in `start`, index | Letter in `target`, index | Rule |
|---|---|---|---|
| 1 | L, 1 | L, 0 | 1 >= 0, ok |
| 2 | R, 4 | R, 7 | 4 <= 7, ok |
| 3 | R, 7 | R, 8 | 7 <= 8, ok |

Both strings run out of pieces together, so the answer is `true`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool canChange(string start, string target) {
        int i = 0, j = 0, n = start.size();
        while (true) {
            while (i < n && start[i] == '_') i++;
            while (j < n && target[j] == '_') j++;
            if (i == n || j == n) return i == n && j == n;  // same number of pieces
            if (start[i] != target[j]) return false;
            if (start[i] == 'L' && i < j) return false;     // L cannot move right
            if (start[i] == 'R' && i > j) return false;     // R cannot move left
            i++;
            j++;
        }
    }
};

int main() {
    Solution solution;
    assert(solution.canChange("_L__R__R_", "L______RR"));
    assert(!solution.canChange("R_L_", "__LR"));
    assert(!solution.canChange("_R", "R_"));   // wrong direction
    assert(solution.canChange("_", "_"));      // no pieces
    assert(!solution.canChange("L_", "__"));   // a piece cannot disappear
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because `i` and `j` only move forward. O(1) extra space besides the arguments.

### P10. Number of Matching Subsequences ([LeetCode 792](https://leetcode.com/problems/number-of-matching-subsequences/), Medium)

**Problem:** Given a string `s` and a list of non-empty words, count the words that are subsequences of `s`.

**Example:** `s = "abcde"`, `words = ["a", "bb", "acd", "ace"]` gives `3`. Only `"bb"` fails.

**Pattern:** Two pointers: same direction, Group by key

**How to recognize it:** It is P4 asked thousands of times against the same long string.

**Brute force:** Run P4 for every word. O(w * (n + L)) time for w words, n = length of `s` and L = longest word. That is slow for thousands of words and a long `s`.

**Key idea:** Walk through `s` only **once** and move all the word pointers together. Each unfinished word waits in a list for the letter it needs next. When that letter arrives, only the words in that list move.

**Dry run:** `word(x)` means that the word is waiting for the letter `x`.

| Letter of `s` | Waiting before | Result | Count |
|---|---|---|---|
| a | a(a), acd(a), ace(a), bb(b) | `a` is done; acd(c), ace(c) | 1 |
| b | bb(b), acd(c), ace(c) | bb(b) again, it needs a second `b` | 1 |
| c | bb(b), acd(c), ace(c) | acd(d), ace(e) | 1 |
| d | bb(b), acd(d), ace(e) | `acd` is done | 2 |
| e | bb(b), ace(e) | `ace` is done | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int numMatchingSubseq(string s, vector<string>& words) {
        vector<vector<pair<int, int>>> waiting(26);  // {word number, index of the needed letter}
        for (int w = 0; w < (int)words.size(); w++) waiting[words[w][0] - 'a'].push_back({w, 0});
        int matched = 0;
        for (char c : s) {
            vector<pair<int, int>> woken;
            woken.swap(waiting[c - 'a']);  // empty the list first: a word may need c again
            for (auto [w, pos] : woken) {
                pos++;
                if (pos == (int)words[w].size()) matched++;
                else waiting[words[w][pos] - 'a'].push_back({w, pos});
            }
        }
        return matched;
    }
};

int main() {
    Solution solution;
    auto run = [&](string s, vector<string> words) { return solution.numMatchingSubseq(s, words); };
    assert(run("abcde", {"a", "bb", "acd", "ace"}) == 3);
    assert(run("a", {"b"}) == 0);
    assert(run("ab", {"ab", "ab", "ba"}) == 2);  // equal words are counted separately
    assert(run("a", {"aa"}) == 0);               // one letter of s is used once
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + T) time, where T is the total length of all words, because each word moves forward at most once per letter it has. O(w) extra space for the waiting lists, besides the copy of `s`.

**Follow-up:** "Words arrive one by one." Use the position lists and binary search from the follow-up of P4.

### P11. Get the Maximum Score ([LeetCode 1537](https://leetcode.com/problems/get-the-maximum-score/), Hard)

**Problem:** You have two strictly increasing arrays of positive numbers. A path walks left to right through one of them. At a value that both contain, it may switch to the other. Find the largest sum of the values on a path, counting a shared value once. Return it modulo 1,000,000,007.

**Example:** `[2, 4, 5, 8, 10]` and `[4, 6, 8, 9]` give `30`, from the path 2, 4, 6, 8, 10.

**Pattern:** Two pointers: same direction, Greedy

**How to recognize it:** Two **sorted** arrays, and the only places to change are the **common values**. A merge walk meets those values in order.

**Brute force:** Try both choices at every common value. With c common values that is about 2^c paths, each O(n + m) to add up.

**Key idea:** The common values cut both arrays into segments. Keep `sum1` and `sum2`: the best score of a path that is now on array 1 or on array 2. Merge the arrays. At a common value, both paths can meet, so both sums become `max(sum1, sum2) + value`. Nothing later depends on how you got there, so the smaller sum can be forgotten.

**Dry run:** on the example.

| Compare | Action | sum1 | sum2 |
|---|---|---|---|
| 2 vs 4 | take 2 from array 1 | 2 | 0 |
| 4 vs 4 | shared: max(2, 0) + 4 | 6 | 6 |
| 5 vs 6 | take 5 from array 1 | 11 | 6 |
| 8 vs 6 | take 6 from array 2 | 11 | 12 |
| 8 vs 8 | shared: max(11, 12) + 8 | 20 | 20 |
| 10 vs 9 | take 9 from array 2 | 20 | 29 |
| 10 left | take 10 from array 1 | 30 | 29 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxSum(vector<int>& nums1, vector<int>& nums2) {
        int i = 0, j = 0, n = nums1.size(), m = nums2.size();
        long long sum1 = 0, sum2 = 0;  // the true sums can pass the range of int
        while (i < n || j < m) {
            if (j == m || (i < n && nums1[i] < nums2[j])) {
                sum1 += nums1[i++];
            } else if (i == n || nums2[j] < nums1[i]) {
                sum2 += nums2[j++];
            } else {  // shared value: both paths may continue from the better one
                sum1 = sum2 = max(sum1, sum2) + nums1[i];
                i++;
                j++;
            }
        }
        return max(sum1, sum2) % 1000000007;  // modulo only after the last max
    }
};

int main() {
    Solution solution;
    auto run = [&](vector<int> a, vector<int> b) { return solution.maxSum(a, b); };
    assert(run({2, 4, 5, 8, 10}, {4, 6, 8, 9}) == 30);
    assert(run({1, 3, 5, 7, 9}, {3, 5, 100}) == 109);
    assert(run({1, 2, 3, 4, 5}, {6, 7, 8, 9, 10}) == 40);  // nothing shared: pick one array
    assert(run({5}, {5}) == 5);
    // 9,999,001 to 10,000,000 add up to 9,999,500,500. Remove 9 * 1,000,000,007.
    vector<int> big(1000);
    iota(big.begin(), big.end(), 9999001);
    assert(run(big, {1}) == 999500437);  // the sum does not fit in int
    cout << "All tests passed\n";
}
```

**Complexity:** O(n + m) time, because each step moves at least one index. O(1) extra space.

**Edge cases:** no common value; one array ends long before the other. A modulo inside the loop is wrong: a large sum can become a small remainder and lose the `max`.

### P12. Minimum Window Subsequence ([LeetCode 727](https://leetcode.com/problems/minimum-window-subsequence/), Hard, Premium)

**Problem:** Find the shortest substring of `s1` that contains `s2` (not empty) as a subsequence. If several are shortest, return the leftmost. If there is none, return `""`.

**Example:** `s1 = "abcdebdde"`, `s2 = "bde"` gives `"bcde"`.

**Pattern:** Two pointers: same direction

**How to recognize it:** "Shortest substring" suggests a window, but the rule is "**subsequence**", where order matters. A frequency table cannot tell you what remains matched after the left end moves, so the usual window cannot undo a step.

**Brute force:** From every start, walk forward until `s2` is matched. O(n^2) time for n = length of `s1`.

**Key idea:** Walk **forward** until all of `s2` is matched: this gives the earliest end. Then walk **backward** from that end, matching `s2` from its last letter: this gives the latest start, so the window is as tight as possible. Record it, and begin the next forward walk one place after that start. A window that starts between the beginning of this forward walk and that start ends here or later, so none is shorter than the recorded one.

**Dry run:** indexes of `s1 = "abcdebdde"` run from 0 to 8.

| Round | Forward from | Earliest end | Latest start | Window | Best |
|---|---|---|---|---|---|
| 1 | 0 | 4 | 1 | `bcde` | `bcde` |
| 2 | 2 | 8 | 5 | `bdde` | `bcde` (a tie keeps the left one) |
| 3 | 6 | not found | | | `bcde` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    string minWindow(string s1, string s2) {
        int n = s1.size(), m = s2.size();
        int bestStart = 0, bestLength = n + 1;  // n + 1 means nothing found
        for (int end = 0, j = 0; end < n; end++) {
            if (s1[end] == s2[j]) j++;
            if (j < m) continue;
            int start = end + 1;
            for (int need = m - 1; need >= 0; need--) {  // it must succeed: forward just did
                start--;
                while (s1[start] != s2[need]) start--;
            }
            if (end - start + 1 < bestLength) {  // strict: the leftmost wins a tie
                bestStart = start;
                bestLength = end - start + 1;
            }
            end = start;  // the loop adds 1
            j = 0;
        }
        return bestLength > n ? "" : s1.substr(bestStart, bestLength);
    }
};

int main() {
    Solution solution;
    assert(solution.minWindow("abcdebdde", "bde") == "bcde");
    assert(solution.minWindow("jmeqksfrsdcmsiwvaovztaqenprpvnbstl", "u") == "");
    assert(solution.minWindow("aaab", "ab") == "ab");  // backward walk drops two a's
    assert(solution.minWindow("aaaa", "aa") == "aa");  // overlapping windows
    assert(solution.minWindow("ab", "abc") == "");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * m) time in the worst case, where m is the length of `s2`: for example, when every character is `a`, each of about n rounds walks about m steps forward and back. O(1) extra space besides the strings.

Why never worse than that? The walks cost O(n) plus the total length of the recorded windows. Take the windows covering one position, each matched greedily from its start. There, each has matched between 1 and m letters of `s2`. Two with the same number would continue alike and share an end. But ends differ: a window starting after the recorded start cannot finish by the recorded end. So at most m windows cover one position.

**Follow-up:** "Use dynamic programming." For each prefix of `s2`, keep the latest start in `s1` from which that prefix is matched so far. It is also O(n * m) time, with O(m) space.

## Common pitfalls

1. **Comparing with an overwritten item.** In P8, the test `nums[read] != nums[read - 2]` looks right. On `[1, 1, 1, 2, 2, 3]` it returns 4 instead of 5, because position 2 has been overwritten. Compare with the kept zone: `nums[write - 2]`.
2. **Using `nums.size()` after filtering.** The array did not shrink. Only the first `write` items count. Call `nums.resize(write)` if the size must change.
3. **Erasing inside the loop.** `if (v[i] == 0) v.erase(v.begin() + i);` followed by `i++` skips the item that moved into place `i`. On `[0, 0]` one zero survives. It is also O(n^2). Use a write pointer.
4. **Writing from the front when the output grows.** Extra characters land on unread ones. Write from the back.
5. **Forgetting the leftovers.** When one sequence ends, ask what the rest of the other means. A merge must copy it. Long Pressed Name must reject it.
6. **Losing the last run.** If you handle a run only when the next character differs, the final run is never handled. Use the inner `while` form from section 5.

## Practice list

- [ ] [Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/) (LeetCode 485, Easy): measure each run of ones.
- [ ] [Minimum Common Value](https://leetcode.com/problems/minimum-common-value/) (LeetCode 2540, Easy): advance the smaller front item.
- [ ] [Delete Characters to Make Fancy String](https://leetcode.com/problems/delete-characters-to-make-fancy-string/) (LeetCode 1957, Easy): drop a character if the last two kept both equal it.
- [ ] [Count Binary Substrings](https://leetcode.com/problems/count-binary-substrings/) (LeetCode 696, Easy): each pair of neighbor runs adds the smaller length.
- [ ] [Backspace String Compare](https://leetcode.com/problems/backspace-string-compare/) (LeetCode 844, Easy): walk both from the back and count pending backspaces.
- [ ] [Append Characters to String to Make Subsequence](https://leetcode.com/problems/append-characters-to-string-to-make-subsequence/) (LeetCode 2486, Medium): see how far the greedy match gets.
- [ ] [Expressive Words](https://leetcode.com/problems/expressive-words/) (LeetCode 809, Medium): compare runs; a stretched run needs length 3 or more.
- [ ] [Swap Adjacent in LR String](https://leetcode.com/problems/swap-adjacent-in-lr-string/) (LeetCode 777, Medium): the idea of P9.
- [ ] [One Edit Distance](https://leetcode.com/problems/one-edit-distance/) (LeetCode 161, Medium, Premium): at the first mismatch, only one kind of edit can fit the lengths.
- [ ] [Subsequence With the Minimum Score](https://leetcode.com/problems/subsequence-with-the-minimum-score/) (LeetCode 2565, Hard): match a prefix greedily from the front and a suffix from the back.

## Interview questions

<details>
<summary><strong>Q1. Why can a read and write loop never destroy data it still needs?</strong></summary>

`read` grows by one at every step and `write` grows by at most one, so `write` never passes `read`. A write therefore lands on the current item or on one that was already read. If a test needs an earlier item, take it from the kept zone, which is final.

</details>

<details>
<summary><strong>Q2. Run-length grouping has a loop inside a loop. Why is it O(n)?</strong></summary>

The inner loop moves `end`, and `end` never moves back. So it advances n times in total.

</details>

<details>
<summary><strong>Q3. Greedy works for a subsequence check. Why not for the longest common subsequence?</strong></summary>

In a subsequence check, every character of `s` must be matched, so matching it early can only help. In the longest common subsequence you may skip characters of both strings. With `"cab"` and `"abc"`, matching the `c` first gives length 1, but `"ab"` has length 2. That is why you need dynamic programming (DP), which compares several choices.

</details>

<details>
<summary><strong>Q4. Remove duplicates from an unsorted array and keep the order. What changes?</strong></summary>

Equal values are no longer neighbors, so the last kept item is not enough. Keep the write pointer and add a hash set of the values seen so far. That is O(n) time on average and O(n) extra space. If the order did not matter, you could sort first and use O(n log n) time.

</details>
