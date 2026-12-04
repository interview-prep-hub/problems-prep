# K-Way Merge

> **Level:** Intermediate · **Priority:** T1 · **Time:** 180 min · **Read first:** [Heaps and priority queues from zero](../07-trees/11-heap-from-zero.md), [Singly linked list](../03-linked-lists-stacks-queues/01-singly-linked-list.md) · **Next:** [Bit manipulation](17-bit-manipulation.md)

K-way merge takes **k** sorted lists and reads their items in one sorted order. The same idea also finds the smallest sums, fractions and products without building all of them.

## Quick revision

- A **k-way merge** combines k sorted lists. The **head** of a list is its first item that you have not taken yet.
- The smallest item that is left is always one of the heads. So you only compare heads.
- Keep the heads in a **min-heap**, a structure that gives you its smallest item quickly.
- The loop: pop the smallest head, use it, push the **next item of the same list**.
- With N items in total, the cost is O(k + N log k) time. This is usually written O(N log k). The heap uses O(k) space.
- For only the k-th smallest item, stop after k pops.
- In C++, `priority_queue` is a max-heap. Use `greater<>` or your own "comes later" comparator to get a min-heap.
- A heap entry needs the value **and** where it came from, such as `(value, list, position)`.
- The other good method is **merging in pairs**, round after round. It is also O(N log k) and needs no heap.
- A list does not have to exist in memory. A matrix row, or "all pairs that use `a[i]`", is a sorted list. You create an item only when you need it. This is **lazy generation**.
- An item that is not in the heap at the start needs a **parent** that is not larger than it. It enters the heap only after its parent leaves.
- If an item can have two parents, use a visited set, or choose one parent only. Otherwise you push it twice.
- **Ugly numbers:** the answer list builds itself. Merge `2 * ugly`, `3 * ugly` and `5 * ugly` with one pointer each, and skip duplicates.
- **Smallest range** over k lists: hold one item from each list, and always move the smallest one forward.
- If k-th means a huge k, think about [binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) instead.

## How to recognize it

Ask these questions. If the answers are all yes, use a k-way merge.

1. Do you have several sources, and is each one sorted? Or can you **view** the data that way?
2. Do you need items in sorted order **across** the sources: all of them, the first k, or the k-th one?
3. After you take an item, can you find the next item of the same source cheaply?
4. Are there more than two sources? (With two sources, two pointers are enough.)

| Words in the problem | What they tell you |
|---|---|
| "k sorted lists", "k sorted arrays", "merge" | The plain pattern: a heap of k heads |
| "each row is sorted", "k-th smallest" | Each row is one list |
| "two sorted arrays", "k pairs with the smallest sums" | All pairs that use `a[i]` form one sorted list |
| "pick one element from each row", "k-th smallest sum" | Merge the rows two at a time and keep only k sums |
| "k-th smallest fraction" from a sorted array | All fractions with the same denominator form one list |
| "numbers whose only prime factors are ..." | The answer list multiplied by each prime is one list |
| "at least one number from each of the k lists" | Hold one item per list, and move the smallest forward |
| "log files from k servers", "the 10 newest posts from everyone you follow" | Each source is already sorted by time |

### How to find the hidden lists

Often the problem never says "lists". Find them like this.

1. Describe one candidate answer with two parts, such as (row, column) or (first index, second index).
2. Fix one part. Let the other part grow.
3. If the value only moves in one direction, then each fixed choice gives one sorted list.

For pair sums of sorted arrays `a` and `b`, fix `i`. As `j` grows, `a[i] + b[j]` never gets smaller. So there is one sorted list for each `i`.

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Merging exactly **2** sorted lists | [Two pointers: same direction](02-two-pointers-same-direction.md) | Compare two heads directly. A heap adds nothing. |
| **Unsorted** data, k largest or k most frequent | [Top K with heaps](14-top-k-and-heaps.md) | There are no sorted lists to read from. |
| The k-th smallest where k can be a large part of billions of pairs | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | Popping k times is too slow. Counting the items up to a value is fast. |
| The median of two sorted arrays in O(log n) | [Binary search basics](../04-sorting-searching/06-binary-search-basics.md) | A merge walks through the items one by one, so it is linear. |
| The n-th number "divisible by a, b **or** c", with a huge n | [Binary search on the answer](../04-sorting-searching/07-binary-search-on-answer.md) | You can count the multiples up to x with a formula. Generating n of them is too slow. |
| A running median of a stream | [Two heaps](15-two-heaps.md) | You need the middle, not the smallest. |
| Overlapping **time ranges** to combine | [Merge intervals](09-merge-intervals.md) | "Merge" there means joining ranges that overlap. |
| Sorted files that do not fit in memory | [External sorting](../04-sorting-searching/09-external-sorting-and-sorting-networks.md) | The merge idea is the same, but reading from disk is the real problem. |
| A cheapest path in a weighted graph | [Dijkstra](../08-graphs/08-dijkstra.md) | It also pops the smallest and pushes the next candidates, but a node can be improved later. |

## 1. The idea in plain English

Three lines of students wait in a yard. In each line, the students stand from shortest to tallest. The teacher wants one line, also from shortest to tallest.

The teacher does not look at everyone. The next student must be at the **front** of one of the three lines. So the teacher compares three students, takes the shortest, and the line behind steps forward.

Here is the same thing with numbers.

```text
A: 1 4 7
B: 2 5
C: 3 6 8
```

The heap holds one item for each list that still has items. `1A` means value 1 from list A.

| Step | Heap before the pop | Pop | Push | Output so far |
|---|---|---|---|---|
| 1 | 1A 2B 3C | 1A | 4A | 1 |
| 2 | 2B 3C 4A | 2B | 5B | 1 2 |
| 3 | 3C 4A 5B | 3C | 6C | 1 2 3 |
| 4 | 4A 5B 6C | 4A | 7A | 1 2 3 4 |
| 5 | 5B 6C 7A | 5B | nothing, B is empty | 1 2 3 4 5 |
| 6 | 6C 7A | 6C | 8C | 1 2 3 4 5 6 |
| 7 | 7A 8C | 7A | nothing, A is empty | 1 2 3 4 5 6 7 |
| 8 | 8C | 8C | nothing, C is empty | 1 2 3 4 5 6 7 8 |

Tables show the heap sorted, but a real heap only promises that the smallest item is on top.

## 2. Why it works, and why it is O(N log k)

**Why only the heads matter.** Each list is sorted. So the head of a list is not larger than any item behind it. Therefore the smallest head is not larger than any item that is left in any list. It is safe to output it now.

**Why the cost is O(N log k).** Call the total number of items **N**.

- Each item is pushed once and popped once.
- The heap never holds more than one item per list, so its size is at most k.
- One push or pop on a heap of size k costs O(log k).
- You also look at each of the k lists once at the start.

The total is O(k + N log k). When no list is empty, k is at most N, so people usually write **O(N log k)**.

**Compare the choices.**

| Method | Time | Extra space (not counting the output) | Comment |
|---|---|---|---|
| Put everything in one array and sort it | O(k + N log N) | O(log N) for arrays, O(N) for linked lists | Ignores that the lists are already sorted |
| Scan all k heads for each output item | O(N * k) | O(k) | The heap replaces this scan |
| Merge list 1 with list 2, then add list 3, and so on | O(N * k) in the worst case | O(N) for arrays, O(1) for linked lists | Early items are copied again and again |
| Merge in pairs, round after round | O(k + N log k) | O(N) for arrays, O(1) for linked lists when done with a loop | No heap needed |
| **Heap of the heads** | O(k + N log k) | O(k) | Also works when you want only the first few items |

Why is "one list at a time" slow? Say there are k lists with n items each. The first merge touches 2n items, the next 3n, and the last k * n. The sum grows like n * k * k, which is N * k.

Merging in pairs avoids this. Each round halves the number of lists, so there are about log k rounds. Each round touches every item at most once.

## 3. The template

Each heap entry is `(value, list, position)`. The value comes first, because the heap orders tuples by the first field, then the second, then the third.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> mergeSorted(const vector<vector<int>>& lists) {
    using Entry = tuple<int, int, int>;  // value, list, position in that list
    priority_queue<Entry, vector<Entry>, greater<Entry>> heads;  // greater: smallest on top

    for (int list = 0; list < (int)lists.size(); list++) {
        if (!lists[list].empty()) heads.push({lists[list][0], list, 0});  // an empty list has no head
    }

    vector<int> merged;
    while (!heads.empty()) {
        auto [value, list, position] = heads.top();
        heads.pop();
        merged.push_back(value);
        int next = position + 1;
        // Only the list that just lost its head needs a new one in the heap.
        if (next < (int)lists[list].size()) heads.push({lists[list][next], list, next});
    }
    return merged;
}

int main() {
    assert((mergeSorted({{1, 4, 7}, {2, 5}, {3, 6, 8}}) == vector<int>{1, 2, 3, 4, 5, 6, 7, 8}));
    assert(mergeSorted({}).empty());                                         // no lists
    assert((mergeSorted({{}, {5}, {}}) == vector<int>{5}));                  // empty lists
    assert((mergeSorted({{-3, 2, 2}, {2}}) == vector<int>{-3, 2, 2, 2}));    // equal values
    cout << "All tests passed\n";
}
```

Two notes:

- **Ties.** Equal values come out in the order of their list numbers, because the second field of the tuple decides.
- **Only the first t items.** Add a counter and stop the loop after t pops. This costs O(k + (k + t) log k).

## 4. Lazy generation: lists that you never build

**Lazy** means that you create an item only when you may need it soon.

Take two sorted arrays, `a = [1, 7, 11]` and `b = [2, 4, 6]`. Look at all the pair sums as a grid.

```text
            b:  2    4    6
a:   1          3    5    7     <- list 0
     7          9   11   13     <- list 1
    11         13   15   17     <- list 2
```

Every row is sorted from left to right. So the grid is 3 sorted lists. You never need to store it, because the cell `(i, j)` is just `a[i] + b[j]`.

Put the first cell of each row into the heap. When you pop `(i, j)`, push its right neighbour `(i, j + 1)`. To get the k smallest sums you create at most k + (number of rows) cells, not the whole grid.

### The parent rule

Say that taking item X is what allows you to push item Y. Then X is the **parent** of Y. A lazy search gives the items in the right order if:

1. If you follow the parents of any item back, you reach an item that is in the heap at the start.
2. A parent is never larger than its child.

**Why this is enough.** Take any item that has not left the heap. Follow its parents back while they have not left either. The last item you reach is in the heap now: it was there at the start, or its parent has left and pushed it. It is not larger than your item. So the top of the heap is not larger than any item that is left.

A practical rule: **push each item only once.** In a grid where both rows and columns are sorted, there are three common ways.

| Start with | After popping `(i, j)`, push | Risk of pushing twice | Visited set? |
|---|---|---|---|
| The first cell of every row | `(i, j + 1)` | None. A cell has one parent, on its left | No |
| Only `(0, 0)` | `(i, j + 1)` and `(i + 1, j)` | A cell can be reached from the left and from above | **Yes** |
| Only `(0, 0)` | `(i, j + 1)` always, and `(i + 1, j)` only if `j == 0` | None. Rows are opened through column 0 | No |

The first way is the easiest to explain. The second helps when there are many dimensions.

### Lists that feed themselves

Sometimes the lists are made from the answer you are building. Say the answer list holds every number that you can make by multiplying only 2s and 3s, in order: 1, 2, 3, 4, 6, 8, and so on. Every item after 1 is an earlier item times 2, or an earlier item times 3. So the answer is a merge of two lists: "answer times 2" and "answer times 3". Both lists grow while the answer grows. [P4](#p4-ugly-number-ii-leetcode-264-medium) uses this.

## 5. Solved problems

P1 is Hard on LeetCode, but it is the base template, so it comes first.

### P1. Merge k Sorted Lists ([LeetCode 23](https://leetcode.com/problems/merge-k-sorted-lists/), Hard)

**Problem:** You get k linked lists, each sorted from small to large. Join them into one sorted linked list. k may be 0, and any list may be empty.

**Example:** `[1->4->5, 1->3->4, 2->6]` gives `1->1->2->3->4->4->5->6`, which holds all 8 nodes in order.

**Pattern:** K-way merge

**How to recognize it:** The words "k" and "sorted lists" are both in the statement. You need every item in one sorted order.

**Brute force:** Copy all N values into an array, sort it and build a list. O(k + N log N) time and O(N) space. It wastes the order inside each list.

**Key idea:** The next node of the result is the smallest of the k heads. Keep the heads in a min-heap. After you take a node, push the node behind it.

**Dry run:** on the example, with lists A = 1,4,5, B = 1,3,4 and C = 2,6. When two values are equal, either may come out first. The table takes A first.

| Step | Heap before the pop | Pop | Push | Result so far |
|---|---|---|---|---|
| 1 | 1A 1B 2C | 1A | 4A | 1 |
| 2 | 1B 2C 4A | 1B | 3B | 1 1 |
| 3 | 2C 3B 4A | 2C | 6C | 1 1 2 |
| 4 | 3B 4A 6C | 3B | 4B | 1 1 2 3 |
| 5 | 4A 4B 6C | 4A | 5A | 1 1 2 3 4 |
| 6 | 4B 5A 6C | 4B | nothing | 1 1 2 3 4 4 |
| 7 | 5A 6C | 5A | nothing | 1 1 2 3 4 4 5 |
| 8 | 6C | 6C | nothing | 1 1 2 3 4 4 5 6 |

`mergeKLists` uses the heap. `mergeInPairs` merges neighbours with a gap of 1, then 2, then 4.

```text
start     L0    L1    L2    L3    L4
gap 1     L0+L1 .     L2+L3 .     L4
gap 2     L0..L3 .    .     .     L4
gap 4     L0..L4 .    .     .     .
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x = 0) : val(x), next(nullptr) {}
};

class Solution {
public:
    ListNode* mergeKLists(vector<ListNode*>& lists) {
        // "a comes later than b" puts the smallest value on top.
        auto later = [](const ListNode* a, const ListNode* b) { return a->val > b->val; };
        priority_queue<ListNode*, vector<ListNode*>, decltype(later)> heads(later);
        for (ListNode* head : lists) {
            if (head != nullptr) heads.push(head);
        }
        ListNode dummy;  // a fake first node, so the first real node is not a special case
        ListNode* tail = &dummy;
        while (!heads.empty()) {
            ListNode* node = heads.top();
            heads.pop();
            tail->next = node;  // reuse the node instead of creating a new one
            tail = node;
            if (node->next != nullptr) heads.push(node->next);
        }
        return dummy.next;  // the last node popped had no next, so the list ends correctly
    }

    ListNode* mergeInPairs(vector<ListNode*>& lists) {  // overwrites entries of lists
        int k = lists.size();
        if (k == 0) return nullptr;
        for (int gap = 1; gap < k; gap *= 2) {
            for (int i = 0; i + gap < k; i += 2 * gap) lists[i] = mergeTwo(lists[i], lists[i + gap]);
        }
        return lists[0];
    }

private:
    ListNode* mergeTwo(ListNode* a, ListNode* b) {
        ListNode dummy;
        ListNode* tail = &dummy;
        while (a != nullptr && b != nullptr) {
            ListNode*& smaller = (b->val < a->val) ? b : a;
            tail->next = smaller;
            tail = smaller;
            smaller = smaller->next;
        }
        tail->next = (a != nullptr) ? a : b;  // attach the rest in one step
        return dummy.next;
    }
};

int main() {
    deque<ListNode> pool;  // owns the nodes; a deque never moves them when it grows at the end
    auto build = [&pool](const vector<vector<int>>& data) {
        vector<ListNode*> heads;
        for (const vector<int>& values : data) {
            ListNode dummy;
            ListNode* tail = &dummy;
            for (int v : values) {
                pool.emplace_back(v);
                tail->next = &pool.back();
                tail = tail->next;
            }
            heads.push_back(dummy.next);
        }
        return heads;
    };
    auto values = [](ListNode* node) {
        vector<int> result;
        for (; node != nullptr; node = node->next) result.push_back(node->val);
        return result;
    };
    Solution solution;
    auto check = [&](const vector<vector<int>>& data, const vector<int>& expected) {
        vector<ListNode*> first = build(data), second = build(data);
        assert(values(solution.mergeKLists(first)) == expected);
        assert(values(solution.mergeInPairs(second)) == expected);
    };
    check({{1, 4, 5}, {1, 3, 4}, {2, 6}}, {1, 1, 2, 3, 4, 4, 5, 6});
    check({}, {});                                    // no lists at all
    check({{}}, {});                                  // one empty list
    check({{}, {-2, 7}, {}, {-5}, {0}}, {-5, -2, 0, 7});  // gaps and an odd count
    cout << "All tests passed\n";
}
```

**Complexity:** The heap version takes O(k + N log k) time, because each of the N nodes is pushed and popped once in a heap of at most k nodes. It uses O(k) space. Merging in pairs takes the same time: each of the about log k rounds touches each node at most once, and there are fewer than k two-list merges in total. It uses O(1) extra space, because it only changes `next` pointers.

**Edge cases:** `k = 0`; lists that are all empty; one list only; many equal values.

**Follow-up:** "Do it without a heap." Merge in pairs, as above. A recursive version splits the lists into two halves and uses O(log k) stack space.

### P2. Kth Smallest Element in a Sorted Matrix ([LeetCode 378](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/), Medium)

**Problem:** An n x n matrix has every row and every column sorted from small to large. Return the k-th smallest value, counting equal values separately, with `1 <= k <= n * n`. The memory you use must be smaller than O(n^2).

**Example:** For the matrix below and `k = 8`, the answer is `13`. In order, the values are 1, 5, 9, 10, 11, 12, 13, **13**, 15.

```text
 1   5   9
10  11  13
12  13  15
```

**Pattern:** K-way merge

**How to recognize it:** Each row is a sorted list. "K-th smallest" over many sorted lists means: pop from a heap of heads k times.

**Brute force:** Copy all n^2 values and sort them. O(n^2 log n) time and O(n^2) space, which the statement does not allow.

**Key idea:** Merge the rows, and stop at the k-th item. Only the first `min(n, k)` rows are needed. The columns are sorted, so row number k (counting from 0) starts with a value that has k values above it that are not larger.

**Second method:** guess a value `mid` and count the cells `<= mid`, from the bottom left. If a cell is `<= mid`, so is everything above it: count them and step right. Otherwise step up. Search for the smallest `mid` with a count of at least k.

**Dry run:** `k = 8`, so you pop 7 times. Then the 8th smallest is on top. `13(r1)` means value 13 in row 1, counting rows from 0.

| Pop number | Heap before the pop | Pop | Push (right neighbour) |
|---|---|---|---|
| 1 | 1(r0) 10(r1) 12(r2) | 1 | 5 |
| 2 | 5(r0) 10(r1) 12(r2) | 5 | 9 |
| 3 | 9(r0) 10(r1) 12(r2) | 9 | nothing, row 0 ends |
| 4 | 10(r1) 12(r2) | 10 | 11 |
| 5 | 11(r1) 12(r2) | 11 | 13 |
| 6 | 12(r2) 13(r1) | 12 | 13 |
| 7 | 13(r1) 13(r2) | 13(r1) | nothing, row 1 ends |

The top is now `13(r2)`, so the answer is 13.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int kthSmallest(vector<vector<int>>& matrix, int k) {
        using Entry = tuple<int, int, int>;  // value, row, column
        int n = matrix.size();
        priority_queue<Entry, vector<Entry>, greater<Entry>> heads;
        for (int row = 0; row < min(n, k); row++) heads.push({matrix[row][0], row, 0});
        for (int taken = 1; taken < k; taken++) {  // remove the k - 1 smaller items
            auto [value, row, col] = heads.top();
            heads.pop();
            if (col + 1 < n) heads.push({matrix[row][col + 1], row, col + 1});
        }
        return get<0>(heads.top());
    }

    // Second method: binary search on the value, with O(1) extra space.
    int kthBySearch(const vector<vector<int>>& matrix, int k) {
        int n = matrix.size();
        long long low = matrix[0][0], high = matrix[n - 1][n - 1];
        while (low < high) {
            long long mid = low + (high - low) / 2;
            int row = n - 1, col = 0, count = 0;
            while (row >= 0 && col < n) {
                if (matrix[row][col] <= mid) {
                    count += row + 1;  // this cell and all cells above it are <= mid
                    col++;
                } else {
                    row--;
                }
            }
            if (count >= k) high = mid;
            else low = mid + 1;
        }
        return (int)low;
    }
};

int main() {
    Solution solution;
    auto check = [&solution](vector<vector<int>> matrix, int k, int expected) {
        assert(solution.kthSmallest(matrix, k) == expected);
        assert(solution.kthBySearch(matrix, k) == expected);
    };
    check({{1, 5, 9}, {10, 11, 13}, {12, 13, 15}}, 8, 13);
    check({{-5}}, 1, -5);                         // one cell
    check({{1, 2}, {1, 3}}, 2, 1);                // the two smallest are equal
    check({{1, 5, 9}, {10, 11, 13}, {12, 13, 15}}, 9, 15);  // k = n * n
    check({{-1000000000, 0}, {0, 1000000000}}, 4, 1000000000);  // widest value range
    cout << "All tests passed\n";
}
```

**Complexity:** The heap method takes O(k log min(n, k)) time and O(min(n, k)) space: at most `min(n, k)` entries are pushed at the start, and each of the k - 1 pops adds at most one. The binary search takes O(n log R) time, where R is the largest value minus the smallest, plus 1. Each count walks at most 2n cells. It uses O(1) extra space.

**Edge cases:** `k = 1` is the top left cell; `k = n * n` is the bottom right cell; negative values; many duplicates.

**Follow-up:** "Why does the binary search return a value that is in the matrix?" It finds the smallest number v with at least k cells `<= v`. If v were not in the matrix, then v - 1 would have the same count, so v would not be the smallest.

### P3. Find K Pairs with Smallest Sums ([LeetCode 373](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/), Medium)

**Problem:** `nums1` and `nums2` are sorted from small to large. A pair takes one value from each. Return k pairs with the smallest sums. Each array has 1 to 100,000 values, and `1 <= k <= min(10000, number of pairs)`.

**Example:** `nums1 = [1,7,11]`, `nums2 = [2,4,6]`, `k = 3` gives `[[1,2],[1,4],[1,6]]`. Their sums 3, 5 and 7 are the three smallest.

**Pattern:** K-way merge

**How to recognize it:** Two **sorted** arrays and "k smallest". The lists are hidden: fix the index `i` in `nums1`, and the sums grow as `j` grows.

**Brute force:** Build all m * n pairs and sort them. With two arrays of 100,000, that is 10 billion pairs.

**Key idea:** Treat row `i` as a list: `(i, 0)`, `(i, 1)`, and so on. Start with the first cell of the first `min(m, k)` rows. After you pop `(i, j)`, push `(i, j + 1)`.

**Dry run:** `k = 3`. Each entry is written as sum(i, j).

| Pop number | Heap before the pop | Pop | Pair | Push |
|---|---|---|---|---|
| 1 | 3(0,0) 9(1,0) 13(2,0) | 3(0,0) | [1,2] | 5(0,1) |
| 2 | 5(0,1) 9(1,0) 13(2,0) | 5(0,1) | [1,4] | 7(0,2) |
| 3 | 7(0,2) 9(1,0) 13(2,0) | 7(0,2) | [1,6] | nothing, row 0 ends |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<vector<int>> kSmallestPairs(vector<int>& nums1, vector<int>& nums2, int k) {
        using Entry = tuple<long long, int, int>;  // sum, index in nums1, index in nums2
        priority_queue<Entry, vector<Entry>, greater<Entry>> heap;
        int m = nums1.size(), n = nums2.size();
        for (int i = 0; i < min(m, k); i++) heap.push({(long long)nums1[i] + nums2[0], i, 0});
        vector<vector<int>> pairs;
        while (!heap.empty() && (int)pairs.size() < k) {
            auto [sum, i, j] = heap.top();
            heap.pop();
            pairs.push_back({nums1[i], nums2[j]});
            if (j + 1 < n) heap.push({(long long)nums1[i] + nums2[j + 1], i, j + 1});
        }
        return pairs;
    }
};

int main() {
    Solution solution;
    auto check = [&solution](vector<int> a, vector<int> b, int k, const vector<vector<int>>& expected) {
        assert(solution.kSmallestPairs(a, b, k) == expected);
    };
    check({1, 7, 11}, {2, 4, 6}, 3, {{1, 2}, {1, 4}, {1, 6}});
    check({1, 1, 2}, {1, 2, 3}, 2, {{1, 1}, {1, 1}});     // equal values make equal pairs
    check({1, 2}, {3}, 2, {{1, 3}, {2, 3}});              // each row has one cell
    check({-10, -4, 0}, {3, 5}, 3, {{-10, 3}, {-10, 5}, {-4, 3}});
    check({1000000000}, {1000000000}, 1, {{1000000000, 1000000000}});
    cout << "All tests passed\n";
}
```

**Complexity:** O(k log min(m, k)) time: the heap holds at most `min(m, k)` entries, you fill it with that many pushes, and then you pop k times. O(min(m, k)) extra space, plus O(k) for the answer.

**Follow-up:** "What if `nums1` is much longer than `nums2`?" Make the shorter array the rows, and swap the two values back in the output. The heap then holds at most `min(m, n, k)` entries. "What about the k **largest** sums?" Use a max-heap, start each row at the last value of `nums2`, and walk left. This is also called Maximum Sum Combination.

### P4. Ugly Number II ([LeetCode 264](https://leetcode.com/problems/ugly-number-ii/), Medium)

**Problem:** A **prime factor** of x is a prime that divides x. An **ugly number** is a positive integer with no prime factor other than 2, 3 and 5. The number 1 counts. Return the n-th ugly number, where `1 <= n <= 1690`.

**Example:** `n = 10` gives `12`. The first ten are 1, 2, 3, 4, 5, 6, 8, 9, 10, 12.

**Pattern:** K-way merge

**How to recognize it:** You want the n-th item, in order, of a set that is built by multiplying. Every ugly number above 1 is a smaller ugly number times 2, 3 or 5.

**Brute force:** Test 1, 2, 3, and so on. For each number, divide out 2, 3 and 5 and check that 1 is left. The 1690th ugly number is above 2 billion, so this tests billions of integers.

**Key idea:** Let `ugly` be the sorted answer list. The numbers above 1 are the merge of three sorted lists: `ugly * 2`, `ugly * 3` and `ugly * 5`. Keep one pointer for each list. The next ugly number is the smallest of the three heads. Move **every** pointer whose head equals it, so that a number such as 6 enters only once.

A pointer never passes the end: it moves only after `ugly[pointer] * factor`, a later item, has been added.

**Dry run:** `n = 10`. `i2`, `i3` and `i5` are the pointers before the step. Each candidate is `ugly[pointer] * factor`.

| Step | i2, i3, i5 | Candidates (x2, x3, x5) | New ugly number | Pointers that move |
|---|---|---|---|---|
| 1 | 0, 0, 0 | 2, 3, 5 | 2 | i2 |
| 2 | 1, 0, 0 | 4, 3, 5 | 3 | i3 |
| 3 | 1, 1, 0 | 4, 6, 5 | 4 | i2 |
| 4 | 2, 1, 0 | 6, 6, 5 | 5 | i5 |
| 5 | 2, 1, 1 | 6, 6, 10 | 6 | i2 and i3 |
| 6 | 3, 2, 1 | 8, 9, 10 | 8 | i2 |
| 7 | 4, 2, 1 | 10, 9, 10 | 9 | i3 |
| 8 | 4, 3, 1 | 10, 12, 10 | 10 | i2 and i5 |
| 9 | 5, 3, 2 | 12, 12, 15 | 12 | i2 and i3 |

`withHeap` pushes all three children of each number and uses a set to stop duplicates.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int nthUglyNumber(int n) {
        vector<long long> ugly{1};  // long long: a candidate may be larger than the answer
        int i2 = 0, i3 = 0, i5 = 0;
        while ((int)ugly.size() < n) {
            long long next = min({ugly[i2] * 2, ugly[i3] * 3, ugly[i5] * 5});
            ugly.push_back(next);
            // Three separate ifs: equal heads must all move, or the number repeats.
            if (ugly[i2] * 2 == next) i2++;
            if (ugly[i3] * 3 == next) i3++;
            if (ugly[i5] * 5 == next) i5++;
        }
        return (int)ugly.back();
    }

    int withHeap(int n) {
        priority_queue<long long, vector<long long>, greater<long long>> heap;
        set<long long> seen{1};
        heap.push(1);
        for (int taken = 1; taken < n; taken++) {
            long long smallest = heap.top();
            heap.pop();
            for (int factor : {2, 3, 5}) {
                // insert() reports in .second whether the value is new
                if (seen.insert(smallest * factor).second) heap.push(smallest * factor);
            }
        }
        return (int)heap.top();
    }
};

int main() {
    Solution solution;
    assert(solution.nthUglyNumber(10) == 12);
    assert(solution.nthUglyNumber(1) == 1);     // only the starting value
    assert(solution.nthUglyNumber(7) == 8);     // 7 is skipped
    assert(solution.nthUglyNumber(1690) == 2123366400);  // the largest n, close to the int limit
    assert(solution.withHeap(10) == 12);
    assert(solution.withHeap(1) == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** The pointer method takes O(n) time, because each step does a fixed amount of work, and O(n) space for the list. The heap method takes O(n log n) time and O(n) space, because the heap and the set hold O(n) values.

**Follow-up:** "What if n is 10^9 and a number only has to be divisible by 2, 3 or 5?" That is another problem: count them up to x with a formula and [binary search on x](../04-sorting-searching/07-binary-search-on-answer.md).

### P5. Super Ugly Number ([LeetCode 313](https://leetcode.com/problems/super-ugly-number/), Medium)

**Problem:** You get a sorted array `primes` of at most 100 different primes, each at most 1,000. A **super ugly number** is a positive integer whose prime factors all come from this array. Return the n-th one, where `n <= 100,000`. The answer fits in a 32-bit signed integer.

**Example:** `n = 12`, `primes = [2,7,13,19]` gives `32`. The sequence is 1, 2, 4, 7, 8, 13, 14, 16, 19, 26, 28, 32.

**Pattern:** K-way merge

**How to recognize it:** It is P4 with k factors instead of 3. There is one sorted list `ugly * p` for each prime `p`.

**Brute force:** Testing 1, 2, 3 and so on is too slow, because the answer can be near 2 billion. Scanning k pointers per step, as in P4, costs O(n * k). That also passes here, but a heap avoids the scan.

**Key idea:** The heap holds the head of each list as (value, prime). To make the next number, take the smallest value. Then pop **every** entry with that value, move its pointer, and push its new head.

**Dry run:** the first six steps on the example. `14(7)` means head 14 from the list of prime 7.

| Step | Heap before the step | New number | Entries popped | Heads pushed | List `ugly` after |
|---|---|---|---|---|---|
| 1 | 2(2) 7(7) 13(13) 19(19) | 2 | 2(2) | 4(2) | 1 2 |
| 2 | 4(2) 7(7) 13(13) 19(19) | 4 | 4(2) | 8(2) | 1 2 4 |
| 3 | 7(7) 8(2) 13(13) 19(19) | 7 | 7(7) | 14(7) | 1 2 4 7 |
| 4 | 8(2) 13(13) 14(7) 19(19) | 8 | 8(2) | 14(2) | 1 2 4 7 8 |
| 5 | 13(13) 14(2) 14(7) 19(19) | 13 | 13(13) | 26(13) | 1 2 4 7 8 13 |
| 6 | 14(2) 14(7) 19(19) 26(13) | 14 | 14(2), 14(7) | 16(2), 28(7) | 1 2 4 7 8 13 14 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int nthSuperUglyNumber(int n, vector<int>& primes) {
        using Entry = pair<long long, int>;  // head value, index of the prime
        priority_queue<Entry, vector<Entry>, greater<Entry>> heads;
        int k = primes.size();
        vector<int> pointer(k, 0);
        vector<long long> ugly{1};
        for (int p = 0; p < k; p++) heads.push({primes[p], p});  // primes[p] * 1
        while ((int)ugly.size() < n) {
            long long next = heads.top().first;
            ugly.push_back(next);
            while (heads.top().first == next) {  // all copies of this value
                int p = heads.top().second;
                heads.pop();
                pointer[p]++;
                heads.push({ugly[pointer[p]] * primes[p], p});  // always larger than next
            }
        }
        return (int)ugly.back();
    }
};

int main() {
    Solution solution;
    auto nth = [&solution](int n, vector<int> primes) { return solution.nthSuperUglyNumber(n, primes); };
    assert(nth(12, {2, 7, 13, 19}) == 32);
    assert(nth(1, {2, 3, 5}) == 1);
    assert(nth(5, {2}) == 16);                // one list: powers of 2
    assert(nth(10, {2, 3, 5}) == 12);         // same as Ugly Number II
    assert(nth(5, {3, 5}) == 15);             // 1, 3, 5, 9, 15
    assert(nth(4, {997}) == 991026973);       // the next head does not fit in int
    cout << "All tests passed\n";
}
```

**Complexity:** O(k log k + n * d * log k) time. Here d is the largest number of copies of one value, which equals its number of different primes. For a 32-bit value d is at most 9, because the product of the ten smallest primes is already too large. Space is O(n + k) for the list, the pointers and the heap.

**Edge cases:** one prime; `n = 1`; a head above the `int` limit when the answer still fits.

### P6. K-th Smallest Prime Fraction ([LeetCode 786](https://leetcode.com/problems/k-th-smallest-prime-fraction/), Medium)

**Problem:** `arr` is sorted, starts with 1, and its other values are different primes. It has 2 to 1,000 values, each at most 30,000. Consider every fraction `arr[i] / arr[j]` with `i < j`. Return `[arr[i], arr[j]]` for the k-th smallest fraction. k is between 1 and the number of such fractions.

**Example:** `arr = [1,2,3,5]`, `k = 3` gives `[2,5]`. In order, the fractions are 1/5, 1/3, 2/5, 1/2, 3/5, 2/3.

**Pattern:** K-way merge

**How to recognize it:** A sorted array, all pairs, and "k-th smallest". Fix the denominator. A larger numerator gives a larger fraction, so each denominator owns one sorted list.

**Brute force:** Build all fractions and sort them. There are about n^2 / 2 of them, so it costs O(n^2 log n) time and O(n^2) space.

**Key idea:** The list of denominator `j` is `arr[0]/arr[j]`, `arr[1]/arr[j]`, up to `arr[j-1]/arr[j]`. Merge these lists and stop at item k. To compare `a/b` with `c/d` without decimals, compare `a * d` with `c * b`. This is safe because all values are positive.

**Dry run:** the three lists are `1/2`, then `1/3 2/3`, then `1/5 2/5 3/5`.

| Pop number | Heap before the pop | Pop | Push |
|---|---|---|---|
| 1 | 1/5 1/3 1/2 | 1/5 | 2/5 |
| 2 | 1/3 2/5 1/2 | 1/3 | 2/3 |

After 2 pops the top is 2/5, the third smallest.

The second method is a binary search on the value x between 0 and 1. It counts the fractions that are `<= x`. The numerator pointer `i` only moves forward as the denominator grows, so one count is O(n). When the count is exactly k, the largest counted fraction is the answer.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> kthSmallestPrimeFraction(vector<int>& arr, int k) {
        using Entry = pair<int, int>;  // index of numerator, index of denominator
        auto later = [&arr](const Entry& a, const Entry& b) {
            return arr[a.first] * arr[b.second] > arr[b.first] * arr[a.second];  // at most 9e8
        };
        priority_queue<Entry, vector<Entry>, decltype(later)> heap(later);
        for (int j = 1; j < (int)arr.size(); j++) heap.push({0, j});
        for (int taken = 1; taken < k; taken++) {
            auto [i, j] = heap.top();
            heap.pop();
            if (i + 1 < j) heap.push({i + 1, j});  // the numerator must stay below the denominator
        }
        return {arr[heap.top().first], arr[heap.top().second]};
    }

    vector<int> bySearch(const vector<int>& arr, int k) {
        int n = arr.size();
        double low = 0, high = 1;
        while (true) {
            double mid = (low + high) / 2;
            int count = 0, num = 0, den = 1, i = 0;  // num/den: largest fraction <= mid
            for (int j = 1; j < n; j++) {
                while (arr[i] <= mid * arr[j]) i++;  // stops before j, because mid < 1
                count += i;                          // numerators 0 .. i-1
                if (i > 0 && arr[i - 1] * den > num * arr[j]) {
                    num = arr[i - 1];
                    den = arr[j];
                }
            }
            if (count == k) return {num, den};
            if (count < k) low = mid;
            else high = mid;
        }
    }
};

int main() {
    Solution solution;
    auto check = [&solution](vector<int> arr, int k, const vector<int>& expected) {
        assert(solution.kthSmallestPrimeFraction(arr, k) == expected);
        assert(solution.bySearch(arr, k) == expected);
    };
    check({1, 2, 3, 5}, 3, {2, 5});
    check({1, 7}, 1, {1, 7});                  // only one fraction
    check({1, 2, 3, 5}, 6, {2, 3});            // the largest one
    check({1, 29983, 29989}, 3, {29983, 29989});  // two large primes, a fraction close to 1
    cout << "All tests passed\n";
}
```

**Complexity:** The heap method takes O((n + k) log n) time, for n - 1 pushes at the start and k - 1 pops, and O(n) space. k can be about n^2 / 2. The binary search takes O(n log(1/g)) time and O(1) space, where g is the smallest gap between two different fractions. With values up to 30,000, g is at least 1 / 900,000,000, so about 30 rounds are enough.

**Edge cases:** an array of two values; k equal to the total number of fractions.

**Follow-up:** "Why can no two fractions be equal?" Each one is already in lowest terms, because the values are 1 or different primes. So different pairs give different values, and some x has exactly k fractions at or below it.

### P7. Smallest Range Covering Elements from K Lists ([LeetCode 632](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/), Hard)

**Problem:** You get k sorted lists, and none is empty. Find the smallest range `[a, b]` that holds at least one number from every list. A range is smaller if `b - a` is smaller, or if the widths are equal and `a` is smaller.

**Example:** `[[4,10,15,24,26], [0,9,12,20], [5,18,22,30]]` gives `[20,24]`. It holds 24, 20 and 22.

**Pattern:** K-way merge

**How to recognize it:** "k sorted lists" and "at least one from each". The range is decided by the smallest and the largest of the chosen numbers.

**Brute force:** Try every pair of values as `a` and `b`, and check every list. With N values in total, that is O(N^3) if you scan all values for each check.

**Key idea:** Hold exactly one number from each list. The range is from the smallest held number to the largest. Only raising the smallest can make this range narrower. So pop the smallest and take the next number of **the same list**. Keep the largest held number in a variable. When the list of the smallest has no next number, stop.

**Why no better range is missed:** Let `[a, b]` be the answer. In each list, call its first number that is `>= a` the **target**. Every target is `<= b`. While the smallest held number is below `a`, that number is before its list's target. So no list moves past its target, and that list still has a next number. Therefore you reach a moment where all held numbers are `>= a`. Then each one equals its target, so all of them are inside `[a, b]`. The range you hold then is no worse than the answer.

**Dry run:** on the example.

| Step | Held (list 0, 1, 2) | Range | Width | Best so far | Move |
|---|---|---|---|---|---|
| 1 | 4, 0, 5 | [0,5] | 5 | [0,5] | list 1 to 9 |
| 2 | 4, 9, 5 | [4,9] | 5 | [0,5] | list 0 to 10 |
| 3 | 10, 9, 5 | [5,10] | 5 | [0,5] | list 2 to 18 |
| 4 | 10, 9, 18 | [9,18] | 9 | [0,5] | list 1 to 12 |
| 5 | 10, 12, 18 | [10,18] | 8 | [0,5] | list 0 to 15 |
| 6 | 15, 12, 18 | [12,18] | 6 | [0,5] | list 1 to 20 |
| 7 | 15, 20, 18 | [15,20] | 5 | [0,5] | list 0 to 24 |
| 8 | 24, 20, 18 | [18,24] | 6 | [0,5] | list 2 to 22 |
| 9 | 24, 20, 22 | [20,24] | 4 | [20,24] | list 1 has no next, stop |

A new range with an equal width never replaces the best. The smallest held number never goes down, so the new range cannot have a smaller `a`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> smallestRange(vector<vector<int>>& nums) {
        using Entry = tuple<int, int, int>;  // value, list, position
        priority_queue<Entry, vector<Entry>, greater<Entry>> held;
        int largest = INT_MIN;
        for (int list = 0; list < (int)nums.size(); list++) {
            held.push({nums[list][0], list, 0});
            largest = max(largest, nums[list][0]);
        }
        vector<int> best{get<0>(held.top()), largest};
        while (true) {
            auto [smallest, list, position] = held.top();
            if (largest - smallest < best[1] - best[0]) best = {smallest, largest};
            if (position + 1 == (int)nums[list].size()) return best;  // cannot replace it
            held.pop();
            int next = nums[list][position + 1];
            held.push({next, list, position + 1});
            largest = max(largest, next);  // the heap cannot tell you the largest
        }
    }
};

int main() {
    Solution solution;
    auto range = [&solution](vector<vector<int>> nums) { return solution.smallestRange(nums); };
    assert((range({{4, 10, 15, 24, 26}, {0, 9, 12, 20}, {5, 18, 22, 30}}) == vector<int>{20, 24}));
    assert((range({{1, 2, 3}, {1, 2, 3}, {1, 2, 3}}) == vector<int>{1, 1}));  // width 0
    assert((range({{7, 9}}) == vector<int>{7, 7}));                           // one list
    assert((range({{-5}, {5}}) == vector<int>{-5, 5}));                       // no choice
    cout << "All tests passed\n";
}
```

**Complexity:** O(N log k) time, where N is the total count of numbers: each number enters the heap at most once. O(k) space.

**Edge cases:** one list (the answer is its first number twice); the same number in all lists; negative numbers.

**Follow-up:** "Solve it with a sliding window." Put all (value, list) pairs in one sorted array. Then find the narrowest window that contains every list number, as in [Sliding window: variable size](05-sliding-window-variable.md). Sorting costs O(N log N).

### P8. Find the Kth Smallest Sum of a Matrix With Sorted Rows ([LeetCode 1439](https://leetcode.com/problems/find-the-kth-smallest-sum-of-a-matrix-with-sorted-rows/), Hard)

**Problem:** `mat` has m rows and n columns of values from 1 to 5,000, with each row sorted. Pick exactly one value from every row and add them. Return the k-th smallest of all such sums. m and n are at most 40, and k is at most `min(200, n^m)`.

**Example:** `mat = [[1,3,11],[2,4,6]]`, `k = 5` gives `7`. The sums in order are 3, 5, 5, 7, 7, 9, 13, 15, 17.

**Pattern:** K-way merge

**How to recognize it:** "K-th smallest sum" with sorted rows is P3 with more than two arrays. The small limit on k says: you may keep k sums.

**Brute force:** Form all n^m sums. With 40 rows of 40 values that is 40^40 sums.

**Key idea:** Handle one row at a time. Keep `sums`, the k smallest sums of the rows seen so far, in order. Combining `sums` with the next row is exactly P3: two sorted arrays, take the k smallest pair sums.

**Why it is safe to drop the rest:** Say a partial sum s is not among the k smallest partial sums. Then k other partial sums are `<= s`. Add the same values from the later rows to all of them. You get k full sums that are not larger. So s is never needed to reach rank k.

**Dry run:** `k = 5`.

| Row | sums before | New sums, the smallest 5 at most |
|---|---|---|
| [1,3,11] | [0] | [1, 3, 11] |
| [2,4,6] | [1, 3, 11] | [3, 5, 5, 7, 7] |

The 5th value of the last list is 7.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int kthSmallest(vector<vector<int>>& mat, int k) {
        vector<int> sums{0};  // zero rows seen: one empty sum
        for (const vector<int>& row : mat) sums = smallestSums(sums, row, k);
        return sums[k - 1];
    }

private:
    // The k smallest a[i] + b[j] in order (fewer if there are fewer pairs). Both are sorted.
    vector<int> smallestSums(const vector<int>& a, const vector<int>& b, int k) {
        using Entry = tuple<int, int, int>;  // sum, i, j; every sum here is at most 200,000
        priority_queue<Entry, vector<Entry>, greater<Entry>> heap;
        for (int i = 0; i < min((int)a.size(), k); i++) heap.push({a[i] + b[0], i, 0});
        vector<int> result;
        while (!heap.empty() && (int)result.size() < k) {
            auto [sum, i, j] = heap.top();
            heap.pop();
            result.push_back(sum);
            if (j + 1 < (int)b.size()) heap.push({a[i] + b[j + 1], i, j + 1});
        }
        return result;
    }
};

int main() {
    Solution solution;
    auto kth = [&solution](vector<vector<int>> mat, int k) { return solution.kthSmallest(mat, k); };
    assert(kth({{1, 3, 11}, {2, 4, 6}}, 5) == 7);
    assert(kth({{1, 3, 11}, {2, 4, 6}}, 9) == 17);               // the largest sum
    assert(kth({{1, 10, 10}, {1, 4, 5}, {2, 3, 6}}, 7) == 9);    // three rows
    assert(kth({{5, 8}}, 2) == 8);                               // one row
    assert(kth({{4}, {7}, {2}}, 1) == 13);                       // one column
    cout << "All tests passed\n";
}
```

**Complexity:** O(m * k log k) time: each of the m rows runs one merge with at most k pushes at the start and at most k pops, on a heap of at most k entries. O(k) space.

**Follow-up:** "Search all rows at once instead." Start with the index vector (0, 0, ..., 0). Pop the smallest sum and push every vector that raises one index by 1. A vector has many parents, so you need a visited set. This costs more, because each pop creates up to m new vectors of length m.

## Common pitfalls

1. **Getting a max-heap by mistake.** `priority_queue<int>` puts the largest on top. Use `priority_queue<int, vector<int>, greater<int>>`. In your own comparator, return `true` when `a` should come **after** `b`.
2. **Comparing pointers instead of values.** `priority_queue<ListNode*, vector<ListNode*>, greater<ListNode*>>` compiles, but it orders the nodes by memory address. Write a comparator that compares `a->val` and `b->val`.
3. **Pushing everything.** If all N items go into the heap at once, you pay O(N log N) time and O(N) space. Push only the heads, and push the next item after a pop.
4. **Reading the head of an empty list.** `lists[i][0]` and `node->val` fail on an empty list. Check before you push, both at the start and after a pop.
5. **Pushing a grid cell twice.** If you push both the right and the lower neighbour, two different cells push the same one. Add a visited set, or push downward only from column 0.
6. **Moving only one pointer in ugly numbers.** With `if ... else if`, the value 6 enters twice: once from 2 and once from 3. Use three separate `if` statements.
7. **Adding or multiplying in `int`.** `(long long)(a + b)` is too late, because the addition has already happened in `int`. Write `(long long)a + b`.
8. **Off by one for the k-th item.** To read the k-th smallest from the top, pop exactly `k - 1` times first.

## Practice list

- [ ] [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) (LeetCode 21, Easy): two heads, so no heap.
- [ ] [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) (LeetCode 88, Easy): merge from the back, so nothing is overwritten.
- [ ] [Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/) (LeetCode 977, Easy): the negative and the other values form two hidden sorted lists.
- [ ] [Design Twitter](https://leetcode.com/problems/design-twitter/) (LeetCode 355, Medium): each user's tweets are one list, newest first. Stop after 10.
- [ ] [Range Sum of Sorted Subarray Sums](https://leetcode.com/problems/range-sum-of-sorted-subarray-sums/) (LeetCode 1508, Medium): the values are positive, so the sums with one fixed start only grow.
- [ ] [Minimize Deviation in Array](https://leetcode.com/problems/minimize-deviation-in-array/) (LeetCode 1675, Hard): each number owns a sorted list of the values it can become. Then compare with P7.
- [ ] [Find K-th Smallest Pair Distance](https://leetcode.com/problems/find-k-th-smallest-pair-distance/) (LeetCode 719, Hard): the hidden lists exist, but k is too large for a heap. Binary search the distance.
- [ ] [Kth Smallest Number in Multiplication Table](https://leetcode.com/problems/kth-smallest-number-in-multiplication-table/) (LeetCode 668, Hard): the same lesson. Count the values up to x in each row.
- [ ] [Find the K-Sum of an Array](https://leetcode.com/problems/find-the-k-sum-of-an-array/) (LeetCode 2386, Hard): generate subset sums lazily, and design the parent rule yourself.

## Interview questions

<details>
<summary><strong>Q1. Why is merging k lists O(N log k) and not O(N log N)?</strong></summary>

The heap never holds more than one item from each list, so its size is at most k. Each of the N items is pushed and popped once, and each of those costs O(log k). A full sort ignores the order inside each list, so it costs O(N log N).

</details>

<details>
<summary><strong>Q2. Heap or merging in pairs: which would you choose?</strong></summary>

Both take O(N log k) time. Merging in pairs needs no heap, and for linked lists a loop version uses O(1) extra space. The heap is better when you want only the first few items, or when the sources are streams that give one item at a time.

</details>

<details>
<summary><strong>Q3. For the k-th smallest value in a sorted matrix, when do you use binary search instead of a heap?</strong></summary>

The heap costs O(k log min(n, k)), so it is good when k is small. When k is close to n squared, binary search on the value is better: it costs O(n log R), where R is the size of the value range, and uses O(1) space. The heap also works when only the rows are sorted, if you start all n rows. The count in the binary search needs sorted columns too.

</details>

<details>
<summary><strong>Q4. You generate candidates lazily. How do you know that you do not miss a smaller one?</strong></summary>

I give every candidate a parent that is not larger than it, and I push a candidate when its parent is popped. Any candidate that is left is in the heap, or has an ancestor there that is not larger than it. So the top of the heap is a smallest remaining candidate. I also make sure that nothing is pushed twice.

</details>
