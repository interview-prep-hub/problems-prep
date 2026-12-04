# Order Statistics and Policy-Based Trees

> **Level:** Advanced · **Priority:** T3 · **Time:** 150 min · **Read first:** [Binary search trees from zero](../07-trees/06-bst-from-zero.md), [Ordered set patterns](../05-core-patterns/19-ordered-set-patterns.md) · **Next:** [Skip list](08-skip-list.md)

An order statistics tree is a sorted collection that also knows positions. It answers "how many values are smaller than x?" and "what is the k-th smallest?" while values come and go. You will build one, and use the ready-made one in GCC.

## Quick revision

- **Rank** of x: how many stored values are smaller than x. **Select** k: the value at position k in sorted order. This chapter counts k from 0.
- `std::set` has neither. `distance(s.begin(), it)` is O(n).
- The fix: each tree node stores the **size** of its subtree. Rank and select then follow one path from the root.
- The tree must stay balanced. Then rank, select, insert and erase are O(log n).
- After a rotation, recompute the size of the **lower** node first, then the upper one.
- GCC's ready-made version: `tree<T, null_type, less<T>, rb_tree_tag, tree_order_statistics_node_update>`.
- `order_of_key(x)` counts values **strictly smaller** than x. x does not have to be stored.
- `find_by_order(k)` returns an iterator to position k (from 0). It returns `end()` if `k >= size()`.
- **Duplicates:** store `(value, unique id)` pairs. Do not use `less_equal` as the comparator.
- If values are small, or all known in advance, a [Fenwick tree](03-fenwick-tree.md) does the same in standard C++.
- If k never moves freely (always the median, always the 10th), two heaps or multisets are enough.
- Store subtree sums too, and you get "sum of the smallest k".
- The GNU tree is **not standard C++**. Ask before you use it in an interview.
- A **rope** cuts and joins long sequences. A **wavelet tree** finds the k-th smallest inside a range of a fixed array.
- Text editors use a **gap buffer**, a **piece table** or a rope.

## How to recognize it

Ask these four questions.

1. Does the collection **change** between questions, with inserts or deletes?
2. Do you need a **position** in sorted order: a rank ("how many are smaller") or a select ("the k-th")?
3. Can x or k be **different each time**?
4. Is a simpler tool blocked? For example, the values are large and you do not know them in advance.

If the first three answers are yes, you need order statistics. The fourth decides between this tree and a Fenwick tree.

| Words in the problem | What you need |
|---|---|
| "how many are smaller than x", "rank of x" | `order_of_key(x)` |
| "k-th smallest" or "k-th largest", with changes | `find_by_order` |
| "count the smaller elements before (or after) each element" | A rank query during one scan |
| "pairs i < j with a[i] > a[j]", "inversions" | The same: count while you scan |
| "median of every window", "median of a changing set" | Select the middle position |
| "leaderboard": a player's rank, the player at place r | A tree of `(score, playerId)` pairs |
| "how many values lie in [low, high]" | Two rank queries, subtracted |
| "remove the k-th remaining person" | Select, then erase |
| "sum of the smallest k values" in a changing set | Subtree sums, or a Fenwick tree of sums |
| "move a block of text", "cut and paste" in a long sequence | A rope, or an implicit treap |
| "k-th smallest inside positions l to r", array never changes | A wavelet tree or a persistent segment tree |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Only the nearest value above or below, or the min and max | [`std::set` or `std::map`](../05-core-patterns/19-ordered-set-patterns.md) | No position is needed. |
| k is fixed and values only arrive | [A heap of size k](../05-core-patterns/14-top-k-and-heaps.md) | You only watch one border. |
| Always the median | [Two heaps or two multisets](../05-core-patterns/15-two-heaps.md) | One fixed border is enough. |
| One k-th smallest, array never changes | [Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) | O(n) on average, with no structure at all. |
| Many k-th questions, array never changes | Sort once, then index | `sorted[k]` is O(1). |
| Only a total count of pairs, whole input given | [Merge sort counting](../04-sorting-searching/02-merge-sort.md) | Standard C++ and no tree. |
| Values are small, or all known in advance | [Fenwick tree](03-fenwick-tree.md) | Short and standard C++. For values known in advance, replace each one by its place in their sorted list (this is called **compressing**). |
| k-th smallest inside a range of positions | [Persistent segment tree](06-persistent-data-structures.md), or the wavelet tree below | One ordered tree holds one set. It cannot be limited to positions l to r. |

## 1. The idea in plain English

Think of a library with books in sorted order. Every cabinet has a label: "40 books inside". To find the 100th book, you read the first label, skip that cabinet, and look for book 60 in the rest. The labels must be updated when a book is added or removed.

A tiny example:

```text
values (sorted):  5  10  15  20  30  35  40
position:         0   1   2   3   4   5   6

rank(30)  = 4     four values are smaller than 30
rank(33)  = 5     33 is not stored, and the question still makes sense
select(2) = 15    the value at position 2
```

These two questions are called **order statistics**. Rank goes from a value to a position. Select goes from a position to a value. Interviewers often say "k-th smallest" and count from 1. That is `select(k - 1)` here.

A sorted array answers both quickly, but an insert shifts elements, which costs O(n). `std::set` inserts in O(log n), but finds a position only by walking. You want both.

## 2. A search tree that stores subtree sizes

A binary search tree (BST) keeps smaller values on the left and larger values on the right. Now add one number to every node: the **size** of its subtree, which counts the node and everything below it.

```text
             20 [7]
          /          \
    10 [3]            35 [3]
    /    \            /    \
 5 [1]   15 [1]    30 [1]   40 [1]

   value [size]
```

To **augment** a tree means to store extra data in each node that summarizes its subtree. Here the rule is `size = 1 + size(left) + size(right)`.

### Select: walk down with k

At each node, let `L` be the size of the left child. Exactly `L` values in this subtree come before the node. So:

- `k < L`: the answer is on the left.
- `k == L`: the answer is this node.
- `k > L`: skip the left side and the node. Set `k = k - L - 1` and go right.

`select(4)` on the tree above:

| Node | L | k on arrival | Decision |
|---|---|---|---|
| 20 | 3 | 4 | 4 > 3: go right with k = 4 - 3 - 1 = 0 |
| 35 | 1 | 0 | 0 < 1: go left |
| 30 | 0 | 0 | 0 == 0: answer 30 |

### Rank: walk down and collect what you skip

Start with `smaller = 0` and search for x. Every time you go **right** from a node, that node and its whole left side are smaller than x. Add `L + 1`. If you find x itself, add its `L` and stop.

`rank(33)` on the same tree:

| Node | Compare | Add | smaller | Go |
|---|---|---|---|---|
| 20 | 33 > 20 | 3 + 1 | 4 | right |
| 35 | 33 < 35 | nothing | 4 | left |
| 30 | 33 > 30 | 0 + 1 | 5 | right, which is empty |

The answer is 5: the values 5, 10, 15, 20 and 30 are smaller than 33.

### Keeping the sizes true

Insert and delete change sizes only on the path they walk, so you fix them on the way back up. A **rotation** is the move that balanced trees use to lift a child above its parent without breaking the sorted order:

```text
       y                    x
      / \                  / \
     x   C      ---->     A   y
    / \                      / \
   A   B                    B   C

   rotate right: recompute size(y) first, then size(x)
```

`y` is now below `x`, so the size of `x` depends on that of `y`.

Sizes do not balance the tree. A plain BST that receives sorted input becomes a chain, and one walk can cost O(n). Combine the sizes with a balancing method: [AVL](../07-trees/07-avl-tree.md), [red-black](../07-trees/08-red-black-tree.md) or a [treap](../07-trees/09-splay-tree-and-treap.md). [P3](#p3-order-statistic-tree-with-subtree-sizes-classic-hard) builds the whole structure with a treap.

**What else can you store?** Any summary that a node can compute from its own data and the summaries of its two children: a sum, a minimum, a maximum. With subtree sums you can answer "sum of the k smallest". A median is not such a summary, because the medians of two parts do not tell you the median of the whole.

## 3. The ready-made tree: GNU pb_ds

GCC's C++ library ships with extra containers called **policy-based data structures**, or `pb_ds`. "Policy-based" means that you choose how the container behaves through its template arguments. One of them is a balanced tree that can store subtree sizes for you.

The declaration is long, so the program below calls it `OrderedSet`. It needs two headers and `using namespace __gnu_pbds;`. These are the five arguments you pass:

| Argument | Meaning |
|---|---|
| `T` | The key type |
| `null_type` | The mapped value. `null_type` means "no value", so this is a set |
| `std::less<T>` | The comparator: smaller keys first |
| `rb_tree_tag` | Use a red-black tree, so the height stays O(log n) |
| `tree_order_statistics_node_update` | Store subtree sizes. This adds the two methods below |

It works much like `std::set`, but it has no `count` method, and `erase(x)` returns `true` or `false`. It adds:

- `order_of_key(x)`: the **number** of keys strictly smaller than x.
- `find_by_order(k)`: an **iterator** to the key at position k, counting from 0.

Each of these, and insert and erase, takes O(log n).

```text
operation            tree afterwards   result
insert 20, 8, 15, 3  {3, 8, 15, 20}
insert 15            {3, 8, 15, 20}    .second is false
order_of_key(15)                       2
order_of_key(16)                       3
find_by_order(3)                       iterator to 20
find_by_order(4)                       end()
lower_bound(9)                         iterator to 15
erase(8)             {3, 15, 20}       true
order_of_key(15)                       1
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
using namespace std;
using namespace __gnu_pbds;

template <class T>
using OrderedSet = tree<T, null_type, less<T>, rb_tree_tag,
                        tree_order_statistics_node_update>;

int main() {
    OrderedSet<int> values;
    assert(values.size() == 0 && values.find_by_order(0) == values.end());  // empty tree

    for (int x : {20, 8, 15, 3}) values.insert(x);
    assert(!values.insert(15).second);  // it is a set: the copy is ignored
    assert(values.size() == 4);
    assert(values.order_of_key(15) == 2);
    assert(values.order_of_key(16) == 3);  // 16 does not have to be stored
    assert(*values.find_by_order(0) == 3);
    assert(*values.find_by_order(3) == 20);
    assert(values.find_by_order(4) == values.end());  // never dereference this
    assert(*values.lower_bound(9) == 15);

    assert(values.erase(8));
    assert(!values.erase(99));
    assert(values.order_of_key(15) == 1);
    cout << "All tests passed\n";
}
```

Put a value type in place of `null_type` and you get a map with positions. Two handy formulas, for a set of n integers:

- The k-th **largest**, counting from 1, is `*find_by_order(n - k)`, for 1 <= k <= n.
- The number of keys **greater** than x is `n - order_of_key(x + 1)`, when `x + 1` does not overflow.

## 4. Handling duplicates

The tree above is a set. Real data repeats. You have three choices.

1. Store pairs `(value, unique id)`, so every copy is a different key. This is the usual way with `pb_ds`.
2. Keep a `copies` counter in each node. This suits your own tree, as in P3.
3. Use `less_equal<T>` as the comparator. Avoid this common shortcut.

A comparator must answer false for `compare(x, x)`. `less_equal` answers true, which breaks that rule. GCC's tree then accepts copies, but `find(x)` does not find them and `erase(x)` removes nothing.

With pairs, you ask about a value x by building a **probe** pair around it. Ids start at 0 and stay below `INT_MAX`. So `{x, INT_MIN}` stands before every copy of x, and `{x, INT_MAX}` stands after every copy.

```cpp
#include <bits/stdc++.h>
#include <cassert>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
using namespace std;
using namespace __gnu_pbds;

class OrderedMultiset {
    tree<pair<int, int>, null_type, less<pair<int, int>>, rb_tree_tag,
         tree_order_statistics_node_update> items;
    int nextId = 0;  // makes equal values different keys

public:
    void insert(int x) { items.insert({x, nextId++}); }
    bool eraseOne(int x) {
        auto it = items.lower_bound({x, INT_MIN});  // first copy of x, if any
        if (it == items.end() || it->first != x) return false;
        items.erase(it);
        return true;
    }
    int countSmaller(int x) const { return (int)items.order_of_key({x, INT_MIN}); }
    int countOf(int x) const { return (int)items.order_of_key({x, INT_MAX}) - countSmaller(x); }
    int kth(int k) const { return items.find_by_order(k)->first; }  // needs 0 <= k < size()
    int size() const { return (int)items.size(); }
};

int main() {
    OrderedMultiset bag;
    assert(bag.size() == 0 && !bag.eraseOne(5));
    for (int x : {7, 5, 9, 5}) bag.insert(x);  // sorted: 5 5 7 9
    assert(bag.countSmaller(7) == 2 && bag.countOf(5) == 2);
    assert(bag.kth(1) == 5 && bag.kth(2) == 7);
    assert(bag.eraseOne(5));  // only one copy leaves: 5 7 9
    assert(bag.size() == 3 && bag.countOf(5) == 1 && bag.kth(1) == 7);
    assert(!bag.eraseOne(8));  // lower_bound finds 9, and the check rejects it
    cout << "All tests passed\n";
}
```

## 5. Rope: a sequence you can cut and paste

A `std::string` is one block of memory, so inserting in the middle shifts everything after that point. A **rope** keeps the text as a tree of pieces. Cutting and joining mostly rearrange nodes instead of copying characters, so insert, erase, substring and join take about O(log n).

GCC ships one in `<ext/rope>`. `crope` is a rope of `char`, and `rope<int>` holds integers.

```cpp
#include <bits/stdc++.h>
#include <cassert>
#include <ext/rope>
using namespace std;
using __gnu_cxx::crope;
using __gnu_cxx::rope;

int main() {
    crope text("abcdef");
    // move "bc" to the end. substr(start, length): "a" + "def" + "bc"
    text = text.substr(0, 1) + text.substr(3, 3) + text.substr(1, 2);
    assert(text == crope("adefbc"));
    text.insert(1, "XY");
    assert(text == crope("aXYdefbc"));
    text.erase(1, 2);  // (start, length)
    assert(text == crope("adefbc") && text[1] == 'd' && text.size() == 6);

    rope<int> line;  // the same tool for integers
    for (int x = 1; x <= 5; x++) line.push_back(x);  // 1 2 3 4 5
    line = line.substr(2, 3) + line.substr(0, 2);    // 3 4 5 1 2
    assert(line[0] == 3 && line[3] == 1 && line.size() == 5);
    cout << "All tests passed\n";
}
```

A rope finds items by position, not by value. To reverse ranges quickly, use an [implicit treap](../07-trees/09-splay-tree-and-treap.md).

## 6. Wavelet tree: rank and select on a fixed array

A **wavelet tree** answers questions about an array that never changes. It splits the **value** range in half again and again. Each node stores one bit per element: 0 means "my value is in the lower half, so I go left". Elements keep their original order in the child.

```text
array [3, 1, 4, 2, 1, 3], values 1..4

                  3 1 4 2 1 3
            bits  1 0 1 0 0 1
           /                    \
   values 1..2                values 3..4
      1 2 1                      3 4 3
bits  0 1 0                bits  0 1 0
    /       \                  /       \
  1 1        2               3 3        4
```

Here "rank" and "select" are about copies of a value in a sequence:

- `rank(v, end)`: how many times v appears among the first `end` elements.
- `select(v, j)`: the position (from 0) of the j-th copy of v (j from 1).

Its main use is **the k-th smallest value inside positions [left, right)**. Here k counts from 1. Count the zeros of the node inside the range. If k is at most that count, go left. Otherwise subtract the count from k and go right.

Each node keeps a table: `z(i)` is the number of zeros in its first i bits. The count is `z(right) - z(left)`. The new range is `[z(left), z(right))` in the left child, and `[left - z(left), right - z(right))` in the right child.

Find the 3rd smallest in positions [1, 5), which hold `1 4 2 1`:

| Values | Range in this node | Zeros inside | k | Go |
|---|---|---|---|---|
| 1..4 | [1, 5) | 3 | 3 | left |
| 1..2 | [0, 3), holds `1 2 1` | 2 | 3 | right, k = 1 |
| 2 | one value left | | | answer 2 |

**rank(1, 5)** follows the value 1 down. At the root, 3 of the first 5 bits are 0, so look at the first 3 elements of the left child. There, 2 of the first 3 bits are 0. In the leaf for value 1 that leaves 2 elements, so the answer is 2.

**select(1, 2)** goes the other way, from the leaf up. The 2nd element of the leaf is the 2nd 0 bit of its parent, at position 2. So at the root you need the 3rd 0 bit, which is at position 4.

With V possible values, `kth` and `rank` take O(log V). `select` takes O(log V * log n) if it finds each bit by binary search in the count table. All tables together hold O(n log V) numbers.

## 7. Text editors: gap buffer, piece table, rope

An editor must insert and delete in the middle of a long text. One big string shifts too much.

**Gap buffer.** One array with a hole at the cursor. Typing fills the hole. Moving the cursor carries characters across it.

```text
"helo", cursor after "hel"     h e l _ _ _ o
type 'l'                       h e l l _ _ o
move the cursor one left       h e l _ _ l o
```

It fits repeated edits in one place. Emacs uses a gap buffer.

**Piece table.** The original text is never changed. New text is appended to a second buffer. The document is a list of pieces, each saying "which buffer, from where, how long".

```text
original = "helo"      added = "l"
document = (original, 0, 3) (added, 0, 1) (original, 3, 1)     reads "hello"
```

No old text moves, and undo restores an earlier list. For fast search, keep the pieces in a balanced tree with subtree lengths. VS Code calls its version a piece tree.

**Rope.** A balanced tree of text chunks, where each node knows the length below it. Finding character i is a **select** walk over lengths. It fits very large texts and big cut and paste operations.

| Structure | Type at the cursor | Edit far away | Read character i |
|---|---|---|---|
| Gap buffer | O(1) amortized (averaged over many keys) | O(distance) to move the gap | O(1) |
| Piece table with a plain list of p pieces | O(p) to find the place | O(p) | O(p) |
| Balanced rope | O(log n) | O(log n) | O(log n) |

## 8. Where these tools are allowed

An **online judge** that uses GCC normally has `pb_ds` and `rope`. Microsoft's compiler does not ship them. In an **online assessment**, compile a small test first.

In an **interview**, remember that they are not standard C++. A safe sentence is: "GCC has a policy-based tree for this. May I use it? Otherwise I can use a Fenwick tree on the values, or describe a balanced tree with subtree sizes." Most interview questions of this family also have a standard C++ answer.

## 9. Solved problems

### P1. Count inversions with pb_ds (Classic, Easy)

**Problem:** An inversion is a pair of indexes `i < j` with `nums[i] > nums[j]`. Count the inversions in an array of up to 100,000 integers.

**Example:** `[2, 4, 1, 3, 5]` gives `3`: the pairs (2, 1), (4, 1) and (4, 3).

**Pattern:** Order statistics tree

**How to recognize it:** For each element you ask "how many **earlier** values are greater than me?". The set of earlier values grows by one at every step, and the question is about rank.

**Brute force:** Check every pair. O(n^2) time, too slow for 100,000 elements.

**Key idea:** Scan from left to right and keep the earlier values in the tree as `(value, index)`. Every earlier index is below i. So the pairs below `(nums[i], i)` are exactly the earlier values that are at most `nums[i]`. The rest of the i earlier values are greater.

**Dry run:** on `[2, 4, 1, 3, 5]`.

| i | x | Earlier values | At most x | Add i minus that | Total |
|---|---|---|---|---|---|
| 0 | 2 | none | 0 | 0 | 0 |
| 1 | 4 | 2 | 1 | 0 | 0 |
| 2 | 1 | 2 4 | 0 | 2 | 2 |
| 3 | 3 | 1 2 4 | 2 | 1 | 3 |
| 4 | 5 | 1 2 3 4 | 4 | 0 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
using namespace std;
using namespace __gnu_pbds;

long long countInversions(const vector<int>& nums) {
    tree<pair<int, int>, null_type, less<pair<int, int>>, rb_tree_tag,
         tree_order_statistics_node_update> seen;  // (value, index) of earlier elements
    long long inversions = 0;
    for (int i = 0; i < (int)nums.size(); i++) {
        // equal values have smaller indexes, so they count as "not greater"
        int atMost = (int)seen.order_of_key({nums[i], i});
        inversions += i - atMost;
        seen.insert({nums[i], i});
    }
    return inversions;
}

int main() {
    assert(countInversions({2, 4, 1, 3, 5}) == 3);
    assert(countInversions({}) == 0);
    assert(countInversions({2, 2, 2}) == 0);     // equal values are not inversions
    assert(countInversions({3, 1, 3, 1}) == 3);  // index pairs (0,1), (0,3), (2,3)
    vector<int> reversed(100000);
    for (int i = 0; i < 100000; i++) reversed[i] = 100000 - i;
    assert(countInversions(reversed) == 4999950000LL);  // every pair: needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, with one rank query and one insert per element. O(n) space for the tree.

**Edge cases:** equal values; a reversed array, whose answer does not fit in `int`.

**Follow-up:** "Do it in standard C++." Count during [merge sort](../04-sorting-searching/02-merge-sort.md), or use a [Fenwick tree](03-fenwick-tree.md) on compressed values.

### P2. Sliding window median with pb_ds (Classic, Medium)

**Problem:** Given an integer array and a window size k with `1 <= k <= n`, return the median of every window of k elements. For even k, the median is the average of the two middle values.

**Example:** `nums = [1, 3, -1, -3, 5, 3]`, `k = 3` gives `[1, -1, -1, 3]`.

**Pattern:** Order statistics tree, Fixed sliding window

**How to recognize it:** A [fixed window](../05-core-patterns/04-sliding-window-fixed.md) adds one value and removes one value per step. The median is a **select** query on that changing set.

**Brute force:** Copy and sort every window. O((n - k + 1) * k log k) time.

**Key idea:** Keep the window in the tree as `(value, index)`. The index lets you erase exactly the element that leaves. The middle positions are `(k - 1) / 2` and `k / 2`. They are equal when k is odd, so one formula covers both cases.

**Dry run:** with k = 3, so both middle positions are 1.

| i | Enters | Leaves | Window, sorted | Median |
|---|---|---|---|---|
| 0 | 1 | | 1 | |
| 1 | 3 | | 1 3 | |
| 2 | -1 | | -1 1 3 | 1 |
| 3 | -3 | 1 | -3 -1 3 | -1 |
| 4 | 5 | 3 | -3 -1 5 | -1 |
| 5 | 3 | -1 | -3 3 5 | 3 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/tree_policy.hpp>
using namespace std;
using namespace __gnu_pbds;

vector<double> slidingWindowMedian(const vector<int>& nums, int k) {
    tree<pair<int, int>, null_type, less<pair<int, int>>, rb_tree_tag,
         tree_order_statistics_node_update> window;
    vector<double> medians;
    for (int i = 0; i < (int)nums.size(); i++) {
        window.insert({nums[i], i});
        if (i >= k) window.erase({nums[i - k], i - k});
        if (i >= k - 1) {
            // convert to double before adding: two large ints would overflow
            double low = window.find_by_order((k - 1) / 2)->first;
            double high = window.find_by_order(k / 2)->first;
            medians.push_back((low + high) / 2);
        }
    }
    return medians;
}

int main() {
    assert((slidingWindowMedian({1, 3, -1, -3, 5, 3}, 3) == vector<double>{1, -1, -1, 3}));
    assert((slidingWindowMedian({1, 3, -1, -3}, 4) == vector<double>{0}));  // (-1 + 1) / 2
    assert((slidingWindowMedian({7}, 1) == vector<double>{7}));
    assert((slidingWindowMedian({5, 5, 2, 5}, 2) == vector<double>{5, 3.5, 3.5}));  // copies
    assert((slidingWindowMedian({INT_MAX, INT_MAX}, 2) == vector<double>{(double)INT_MAX}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log k) time, because the tree holds at most k + 1 elements. O(k) space besides the output.

**Edge cases:** k = 1; even k; repeated values; values near the `int` limits.

**Follow-up:** "Without `pb_ds`?" Use two multisets, a low half and a high half. [Two heaps](../05-core-patterns/15-two-heaps.md) solves LeetCode 480 with multisets.

### P3. Order statistic tree with subtree sizes (Classic, Hard)

**Problem:** Build a multiset of integers with insert, erase of one copy, count, rank (how many are strictly smaller) and select (the value at position k, from 0). Each should take O(log n) on average.

**Example:** after inserting 50, 30, 70 and 30, `rankOf(50)` is `2` and `kth(2)` is `50`.

**Pattern:** Order statistics tree, Data structure implementation

**How to recognize it:** You must **implement** rank and select with changes, without `pb_ds`.

**Brute force:** A sorted `vector`. Rank and select are fast, but each insert or erase is O(n).

**Key idea:** Each node holds a value, its number of `copies`, and the `size` of its subtree counted with copies. Balance comes from a **treap**: each node also gets a random priority, and rotations keep every parent's priority at least as large as its children's. The shape is then like a BST filled in random order, so the expected height is O(log n).

**State after each operation** (the tree is shown as its sorted contents):

```text
operation    sorted contents   size   result
(new tree)   []                0
insert(50)   [50]              1
insert(30)   [30 50]           2
insert(70)   [30 50 70]        3
insert(30)   [30 30 50 70]     4
rankOf(50)                            2
rankOf(60)                            3
kth(2)                                50
count(30)                             2
erase(30)    [30 50 70]        3      true
erase(99)    [30 50 70]        3      false
erase(30)    [50 70]           2      true
kth(0)                                50
erase(50)    [70]              1      true
erase(70)    []                0      true
```

Insert adds a leaf and rotates it up while its priority beats its parent's. To erase the last copy in a node with two children, rotate the node **down** below its stronger child, until it has at most one child. Then remove it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class OrderStatisticTree {
    struct Node {
        int key;
        unsigned priority;  // a parent's priority is never below a child's
        int copies = 1;
        int size = 1;       // all copies in this subtree
        Node* left = nullptr;
        Node* right = nullptr;
        Node(int k, unsigned p) : key(k), priority(p) {}
    };
    Node* root = nullptr;
    mt19937 random{12345};

    static int sizeOf(const Node* node) { return node ? node->size : 0; }
    static void pull(Node* node) {
        node->size = node->copies + sizeOf(node->left) + sizeOf(node->right);
    }
    static Node* rotateRight(Node* y) {
        Node* x = y->left;
        y->left = x->right;
        x->right = y;
        pull(y);  // y is now the lower node, so it goes first
        pull(x);
        return x;
    }
    static Node* rotateLeft(Node* x) {
        Node* y = x->right;
        x->right = y->left;
        y->left = x;
        pull(x);
        pull(y);
        return y;
    }
    Node* insertAt(Node* node, int key) {
        if (!node) return new Node(key, random());
        if (key == node->key) {
            node->copies++;
        } else if (key < node->key) {
            node->left = insertAt(node->left, key);
            if (node->left->priority > node->priority) node = rotateRight(node);
        } else {
            node->right = insertAt(node->right, key);
            if (node->right->priority > node->priority) node = rotateLeft(node);
        }
        pull(node);
        return node;
    }
    static Node* eraseAt(Node* node, int key) {  // key must be in this subtree
        if (key < node->key) {
            node->left = eraseAt(node->left, key);
        } else if (key > node->key) {
            node->right = eraseAt(node->right, key);
        } else if (node->copies > 1) {
            node->copies--;
        } else if (!node->left || !node->right) {
            Node* child = node->left ? node->left : node->right;
            delete node;
            return child;
        } else if (node->left->priority > node->right->priority) {
            node = rotateRight(node);  // the stronger child moves up
            node->right = eraseAt(node->right, key);
        } else {
            node = rotateLeft(node);
            node->left = eraseAt(node->left, key);
        }
        pull(node);
        return node;
    }
    static void destroy(Node* node) {
        if (!node) return;
        destroy(node->left);
        destroy(node->right);
        delete node;
    }
    static bool validAt(const Node* node, long long low, long long high) {
        if (!node) return true;
        if (node->key <= low || node->key >= high || node->copies < 1) return false;
        if (node->size != node->copies + sizeOf(node->left) + sizeOf(node->right)) return false;
        for (const Node* child : {node->left, node->right})
            if (child && child->priority > node->priority) return false;
        return validAt(node->left, low, node->key) && validAt(node->right, node->key, high);
    }

public:
    OrderStatisticTree() = default;
    OrderStatisticTree(const OrderStatisticTree&) = delete;  // a copy would free nodes twice
    OrderStatisticTree& operator=(const OrderStatisticTree&) = delete;
    ~OrderStatisticTree() { destroy(root); }

    int size() const { return sizeOf(root); }
    void insert(int key) { root = insertAt(root, key); }
    bool erase(int key) {
        if (count(key) == 0) return false;
        root = eraseAt(root, key);
        return true;
    }
    int count(int key) const {
        const Node* node = root;
        while (node && node->key != key) node = key < node->key ? node->left : node->right;
        return node ? node->copies : 0;
    }
    int rankOf(int key) const {  // stored values strictly smaller than key
        int smaller = 0;
        const Node* node = root;
        while (node) {
            if (key < node->key) {
                node = node->left;
                continue;
            }
            smaller += sizeOf(node->left);
            if (key == node->key) break;
            smaller += node->copies;
            node = node->right;
        }
        return smaller;
    }
    int kth(int k) const {  // value at position k of the sorted order, from 0
        if (k < 0 || k >= size()) throw out_of_range("kth");
        const Node* node = root;
        while (true) {
            int before = sizeOf(node->left);
            if (k < before) {
                node = node->left;
            } else if (k < before + node->copies) {
                return node->key;
            } else {
                k -= before + node->copies;
                node = node->right;
            }
        }
    }
    bool isValid() const { return validAt(root, LLONG_MIN, LLONG_MAX); }
};

int main() {
    OrderStatisticTree t;
    assert(t.size() == 0 && t.rankOf(10) == 0 && t.count(10) == 0 && !t.erase(10));
    for (int x : {50, 30, 70, 30}) t.insert(x);
    assert(t.size() == 4 && t.rankOf(50) == 2 && t.rankOf(60) == 3);
    assert(t.kth(2) == 50 && t.count(30) == 2);
    assert(t.erase(30) && !t.erase(99) && t.size() == 3);
    assert(t.erase(30) && t.size() == 2 && t.kth(0) == 50);
    assert(t.erase(50) && t.erase(70) && t.size() == 0 && t.isValid());
    bool threw = false;
    try { t.kth(0); } catch (const out_of_range&) { threw = true; }
    assert(threw);

    // Random operations, compared with a sorted vector.
    mt19937 gen(7);
    vector<int> model;
    for (int step = 0; step < 4000; step++) {
        int x = (int)(gen() % 40) - 20;
        auto range = equal_range(model.begin(), model.end(), x);
        if (gen() % 5 < 3) {
            model.insert(range.first, x);
            t.insert(x);
        } else {
            bool present = range.first != range.second;
            if (present) model.erase(range.first);
            assert(t.erase(x) == present);
        }
        int y = (int)(gen() % 44) - 22;
        auto found = equal_range(model.begin(), model.end(), y);
        assert(t.rankOf(y) == found.first - model.begin());
        assert(t.count(y) == found.second - found.first);
        assert(t.size() == (int)model.size() && t.isValid());
        if (!model.empty()) {
            int k = (int)(gen() % model.size());
            assert(t.kth(k) == model[k]);
        }
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(log n) time on average for insert, erase, count, rankOf and kth, because each follows one path and the expected height is O(log n). The worst case is O(n), if the random priorities are very unlucky. O(d) space for d different values, and O(height) stack space in the recursive insert and erase.

**Edge cases:** an empty tree; a missing value; one copy of many; k out of range.

**Follow-up:** "Support the sum of the k smallest." Add a `long long sum` field, recompute it in `pull`, and collect left sums while walking like `kth`.

### P4. Finding MK Average ([LeetCode 1825](https://leetcode.com/problems/finding-mk-average/), Hard)

**Problem:** Numbers from 1 to 100,000 arrive one at a time. Take the last m of them, throw away the k smallest and the k largest, and return the average of the rest, rounded down. Return -1 while fewer than m numbers have arrived. Here `m >= 3` and `1 < 2k < m`.

**Example:** with `m = 3`, `k = 1`: after adding 3 and 1 the answer is `-1`. After adding 10, the window `3 1 10` gives `3`. After adding 5, 5, 5 it gives `5`.

**Pattern:** Order statistics tree, Fenwick tree, Design: data structure

**How to recognize it:** A stream, a window of the last m values, and a question about **sorted positions**: everything between position k and position m - k. You need the **sum** between two positions.

**Brute force:** Sort the last m values on every query: O(m log m) each, too slow for 100,000 calls with a large m.

**Key idea:** middle sum = (sum of the m - k smallest) - (sum of the k smallest). `find_by_order` gives one value, not a sum, so store sums in the structure. The values are at most 100,000, so use two [Fenwick trees](03-fenwick-tree.md) indexed by value: one counts window values, one adds them up. Entry i of a Fenwick tree covers a block of `i & -i` values ending at value i. To collect the `howMany` smallest, try block lengths from large to small. Take a whole block only if it holds **fewer** values than you still need. So you always need at least one more, and at the end all the missing ones equal the next value.

**Dry run:** `m = 4`, `k = 1`, window `7 3 2 3`, shown with values 1 to 8 only. Sorted it is `2 3 3 7`. First, the sum of the 3 smallest:

| Length | Block of values | Count there | Still needed | Take? | Taken up to | Sum |
|---|---|---|---|---|---|---|
| 8 | 1..8 | 4 | 3 | no | 0 | 0 |
| 4 | 1..4 | 3 | 3 | no, not fewer | 0 | 0 |
| 2 | 1..2 | 1 | 3 | yes, need 2 | 2 | 2 |
| 1 | 3..3 | 2 | 2 | no, not fewer | 2 | 2 |

Add the 2 still needed, each of value 3: sum = 2 + 6 = 8. The same walk for the 1 smallest gives 2. The answer is (8 - 2) / (4 - 2) = 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MKAverage {
    static constexpr int MAX_VALUE = 100000;
    int m, k;
    deque<int> window;          // the last m values, oldest first
    vector<int> countTree;      // Fenwick tree: how many window values
    vector<long long> sumTree;  // Fenwick tree: their sum

    void update(int value, int delta) {  // delta is +1 or -1
        for (int i = value; i <= MAX_VALUE; i += i & -i) {
            countTree[i] += delta;
            sumTree[i] += delta * value;
        }
    }
    long long sumOfSmallest(int howMany) const {
        int position = 0;  // all values up to position are taken
        long long total = 0;
        for (int step = 1 << 16; step > 0; step /= 2) {  // 2^16 <= MAX_VALUE < 2^17
            int next = position + step;
            // "<" stops one short: the rest all equal position + 1
            if (next <= MAX_VALUE && countTree[next] < howMany) {
                position = next;
                howMany -= countTree[next];
                total += sumTree[next];
            }
        }
        return total + (long long)howMany * (position + 1);
    }

public:
    MKAverage(int m, int k) : m(m), k(k), countTree(MAX_VALUE + 1), sumTree(MAX_VALUE + 1) {}

    void addElement(int num) {
        window.push_back(num);
        update(num, 1);
        if ((int)window.size() > m) {
            update(window.front(), -1);
            window.pop_front();
        }
    }
    int calculateMKAverage() {
        if ((int)window.size() < m) return -1;
        return (int)((sumOfSmallest(m - k) - sumOfSmallest(k)) / (m - 2 * k));
    }
};

int main() {
    MKAverage a(3, 1);
    a.addElement(3);
    a.addElement(1);
    assert(a.calculateMKAverage() == -1);
    a.addElement(10);
    assert(a.calculateMKAverage() == 3);
    for (int i = 0; i < 3; i++) a.addElement(5);
    assert(a.calculateMKAverage() == 5);

    MKAverage b(4, 1);
    for (int x : {7, 3, 2, 3}) b.addElement(x);
    assert(b.calculateMKAverage() == 3);       // (3 + 3) / 2
    b.addElement(100000);                      // window 3 2 3 100000
    assert(b.calculateMKAverage() == 3);
    b.addElement(1);                           // window 2 3 100000 1
    assert(b.calculateMKAverage() == 2);       // (2 + 3) / 2, rounded down

    // random values near both ends, compared with sorting
    mt19937 gen(11);
    MKAverage c(9, 2);
    vector<int> all;
    for (int step = 0; step < 3000; step++) {
        int x = step % 2 ? 1 + (int)(gen() % 6) : 99995 + (int)(gen() % 6);
        c.addElement(x);
        all.push_back(x);
        if (all.size() < 9) continue;
        vector<int> last(all.end() - 9, all.end());
        sort(last.begin(), last.end());
        long long sum = accumulate(last.begin() + 2, last.end() - 2, 0LL);
        assert(c.calculateMKAverage() == sum / 5);
    }
    cout << "All tests passed\n";
}
```

**Complexity:** With V = 100,000, `addElement` and `calculateMKAverage` each take O(log V) time. O(m + V) space for the window and the two trees.

**Edge cases:** fewer than m values; many copies of one value on a border; a middle sum up to about 10^10, which needs `long long`.

**Follow-up:** "What if values can be up to 10^9?" Use a balanced tree that stores subtree sums, as in the follow-up of P3. Another standard answer keeps three multisets (low k, middle, high k) and the sum of the middle. After each change you move border elements between them, in O(log m).

## Common pitfalls

1. **`less_equal` for duplicates.** `find` and erase by value stop working. Store `(value, id)` pairs.
2. **Dereferencing `find_by_order(k)` when `k >= size()`.** It is `end()`. Check k first.
3. **Mixing counts from 0 and from 1.** "3rd smallest" is `find_by_order(2)`.
4. **Wrong probe pair.** `{x, INT_MIN}` stands before all copies of x, and `{x, INT_MAX}` after them. Swapping them turns "smaller than x" into "at most x".
5. **Sizes not recomputed after a rotation,** or recomputed upper node first. Ranks then drift silently. Test with an invariant check.
6. **`int` for counts of pairs or sums of values.** Both pass 2 billion on normal limits. Use `long long`.

## Practice list

- [ ] [Find the Winner of the Circular Game](https://leetcode.com/problems/find-the-winner-of-the-circular-game/) (LeetCode 1823, Medium): select the next player by position, then erase.
- [ ] [Queue Reconstruction by Height](https://leetcode.com/problems/queue-reconstruction-by-height/) (LeetCode 406, Medium): shortest first (ties: larger k first), into the empty slot with exactly k empty slots before it.
- [ ] [Create Sorted Array through Instructions](https://leetcode.com/problems/create-sorted-array-through-instructions/) (LeetCode 1649, Hard): count strictly smaller and strictly greater before each insert.
- [ ] [Distribute Elements Into Two Arrays II](https://leetcode.com/problems/distribute-elements-into-two-arrays-ii/) (LeetCode 3072, Hard): one order statistics tree of `(value, index)` pairs per array.
- [ ] [Count Good Triplets in an Array](https://leetcode.com/problems/count-good-triplets-in-an-array/) (LeetCode 2179, Hard): map to one permutation, then count for each middle element.
- [ ] [Make Array Empty](https://leetcode.com/problems/make-array-empty/) (LeetCode 2659, Hard): process values in order and count the removed indexes between two of them.

## Interview questions

<details>
<summary><strong>Q1. Why can `std::set` not give the k-th smallest quickly?</strong></summary>

It offers no operation that jumps to a position, and you cannot read or add subtree sizes inside it. The only way to reach position k is to step an iterator k times, which is O(n). A tree that stores subtree sizes can skip a whole side in one step.

</details>

<details>
<summary><strong>Q2. How do you add rank and select to a balanced tree?</strong></summary>

Every node stores the size of its subtree. Select compares k with the left size. Rank adds up everything I leave on the left while searching. Insert, delete and rotations recompute sizes, lower nodes first, so everything stays O(height).

</details>

<details>
<summary><strong>Q3. When do you prefer a Fenwick tree to an order statistics tree?</strong></summary>

When the values are small, or when I can read them all first and compress them. The Fenwick tree is standard C++ and very short. If new values arrive online from a huge range, I use a tree built from nodes. A follow-up is select on a Fenwick tree: try block lengths from large to small, as in P4.

</details>

<details>
<summary><strong>Q4. How would you store the text of an editor?</strong></summary>

A gap buffer is simple and fast when edits stay near the cursor. A piece table never moves the original text and makes undo easy. A balanced rope edits anywhere in O(log n), but its code is more complex.

</details>

