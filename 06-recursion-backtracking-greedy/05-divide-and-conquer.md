# Divide and Conquer

> **Level:** Intermediate · **Priority:** T2 · **Time:** 180 min · **Read first:** [Recursion From Zero](01-recursion-from-zero.md), [Merge Sort](../04-sorting-searching/02-merge-sort.md) · **Next:** [Greedy Foundations](06-greedy-foundations.md)

Divide and conquer solves a big problem by cutting it into smaller problems of the same kind, solving each one, and joining the answers. This chapter teaches you to design the join step, to find the running time, and to tell this technique apart from dynamic programming.

## Quick revision

- **Divide and conquer** has three steps: **split** the input, **solve** each part by recursion, **combine** the answers.
- Every solution also needs a **base case**: an input so small that you answer it directly.
- The main question is: **which answers can neither part see alone?** They use items from both sides of the cut.
- Three kinds of combine: nothing crosses the cut, some answers cross it, or you build new results from the part results.
- **Master theorem:** for `T(n) = a T(n/b) + O(n^d)`, compare `a` with `b^d`.
- `T(n/2) + O(1)` is O(log n). `2 T(n/2) + O(1)` is O(n). `2 T(n/2) + O(n)` is O(n log n).
- **Maximum subarray:** best of left, right, and crossing. Crossing = best ending of the left part + best beginning of the right part.
- **Fast power:** compute the half power once, store it, then multiply it by itself.
- **All ways to add parentheses:** let each operator be the last one to run. Join every left result with every right result.
- **"Every character at least k times":** a character that appears fewer than k times is a wall. Split there.
- **Closest pair:** sort by x, solve both halves, then check a thin strip around the cut in y order.
- **Karatsuba:** multiply long numbers with 3 half-size products, not 4. **Strassen:** 7 block products for matrices, not 8.
- Same input asked again and again? Save the answers: that is [dynamic programming](../09-dynamic-programming/01-dp-from-zero.md).

## How to recognize it

Ask these four questions. If all four answers are yes, try divide and conquer.

1. Can you cut the input into smaller inputs that are **the same kind of problem**?
2. Can you solve each part **without knowing anything** about the other parts?
3. Can you build the full answer from the part answers, plus the answers that cross the cut?
4. Is that less work than brute force, or does the question ask for **all** results anyway?

Speed usually comes from cutting into halves, or from a cut that removes something for good.

| Words or shape in the problem | What they tell you |
|---|---|
| "all possible results of adding parentheses" | Let each operator be last. Join all left results with all right results (P3) |
| "all structurally different trees" with values 1 to n | Let each value be the root. Join every left tree with every right tree |
| "count pairs i < j" with an order condition, such as `a[i] > 2 * a[j]` | A pair is in the left half, in the right half, or crosses. Count crossing pairs during [merge sort](../04-sorting-searching/02-merge-sort.md) |
| "build a tree" from a sorted array, from traversal orders, or from a square grid | Choose the root (or cut the square into 4), then build each part |
| "x to the power n", "the n-th Fibonacci number", with n up to 10^18 | Halve the exponent (P2) |
| "every character appears at least k times" | Split at characters that cannot be in any answer (P4) |
| "build any arrangement such that no element is the average of..." | Build both halves from smaller answers (P5) |
| "multiply two huge numbers", "closest two points" | Classic divide and conquer (P6, P7) |
| "merge k sorted lists" | Merge them in pairs, round after round |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| The same smaller input appears many times, as in Fibonacci or climbing stairs | [Dynamic programming](../09-dynamic-programming/01-dp-from-zero.md) | The parts overlap. Save each answer and reuse it. |
| One best value over every split point of a range, such as matrix chain or burst balloons | [Interval DP](../09-dynamic-programming/09-interval-dp.md) | The same ranges repeat very often. A table is the natural tool. |
| Maximum subarray sum and nothing more | [Kadane's algorithm](../05-core-patterns/08-kadane-and-subarray-dp.md) | One pass, O(n) time and O(1) space. |
| Find one value in sorted data | [Binary search](../04-sorting-searching/06-binary-search-basics.md) | It keeps only one half and has nothing to combine. |
| List all subsets or all orders of the items | [Backtracking](02-backtracking-subsets.md) | You grow one answer choice by choice, and then undo. |
| "longest substring" where a bigger window never repairs a broken rule | [Variable sliding window](../05-core-patterns/05-sliding-window-variable.md) | One left-to-right pass is enough. |
| The expression has the usual operator order and you need one value | [Stack expressions](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md) | The order of work is fixed. There is nothing to try. |
| Range answers while the array keeps changing | [Segment tree](../12-advanced-data-structures/01-segment-tree.md) | It keeps the answers of the halves and repairs only a few after a change. |

## 1. The idea in plain English

You must count a huge pile of coins. You cut the pile in two and give each half to a friend. Each friend does the same. A person who holds one coin says "one". Then every person adds the two numbers that come back.

Here is a tiny problem: **find the largest value in `[3, 8, 2, 5]`.**

```text
          largest of [3, 8, 2, 5] = max(8, 5) = 8
          /                                 \
 [3, 8] = max(3, 8) = 8            [2, 5] = max(2, 5) = 5
   /            \                    /            \
[3] = 3       [8] = 8             [2] = 2       [5] = 5
```

The answers move **up** the tree.

```cpp compile
// Largest value in nums[low .. high]. The range is never empty.
int largest(const vector<int>& nums, int low, int high) {
    if (low == high) return nums[low];  // base case: one item
    int mid = low + (high - low) / 2;  // split
    int leftBest = largest(nums, low, mid);  // solve the left part
    int rightBest = largest(nums, mid + 1, high);  // solve the right part
    return max(leftBest, rightBest);  // combine
}
```

This is no faster than a loop. Both are O(n). The technique wins when the combine step can **skip work** that brute force repeats.

**Trust** the recursive calls to be right on the smaller ranges. Your only jobs are the base case and the combine step.

## 2. Designing the combine step

Answer three questions before you write code.

1. **Where do you cut?** In the middle, at a special item, or at every possible place.
2. **What is the base case?** Usually zero items or one item.
3. **What does neither part see?** This is the work of the combine step.

| Kind of combine | What you do | Examples |
|---|---|---|
| Nothing crosses the cut | Take the best of the part answers | P4 |
| Some answers cross the cut | Search those answers in a special, cheap way | P1, P7, counting inversions (pairs `i < j` with `a[i] > a[j]`) |
| Build new results | Join the part results into a bigger result | Merge sort, P3, P5, P6 |

When only **one** part needs solving, some books call it **decrease and conquer**. Binary search, fast power (P2) and [quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) work this way.

Sometimes the part answers are not enough to combine. Then **return more information** from each part. Merge sort returns a sorted range. The follow-up of P1 returns four numbers.

## 3. The Master theorem applied

A **recurrence** is a formula for the running time that refers to itself. For divide and conquer it usually looks like this:

```text
T(n) = a T(n / b) + O(n^d)

a = number of recursive calls
b = how many times smaller each part is
d = the power of n in the work outside the calls (split and combine)
```

The **Master theorem** gives the answer from these three numbers. The [Big-O chapter](../00-start-here/03-big-o-from-zero.md) explains it in detail.

| Compare | Which level of the call tree dominates | Result |
|---|---|---|
| `a < b^d` | The top call | O(n^d) |
| `a = b^d` | All levels cost the same | O(n^d log n) |
| `a > b^d` | The bottom calls | O(n^(log_b a)) |

Here `log_b a` is the power that turns `b` into `a`. For example, `log_2 8 = 3`.

Trace one case by hand. Take `T(n) = 3 T(n/2) + n` with `n = 8`. The levels cost `8`, then `3 * 4 = 12`, then `9 * 2 = 18`, then `27 * 1 = 27`. The work grows as you go down, so the bottom dominates.

| Algorithm | Recurrence | `a` against `b^d` | Time |
|---|---|---|---|
| Fast power | `T(n/2) + O(1)` | 1 = 1 | O(log n) |
| Largest value above | `2 T(n/2) + O(1)` | 2 > 1 | O(n) |
| Maximum subarray, closest pair | `2 T(n/2) + O(n)` | 2 = 2 | O(n log n) |
| Karatsuba | `3 T(n/2) + O(n)` | 3 > 2 | O(n^(log_2 3)), about O(n^1.585) |
| Strassen | `7 T(n/2) + O(n^2)` | 7 > 4 | O(n^(log_2 7)), about O(n^2.807) |

The theorem needs parts of equal size, `n / b`. It does **not** cover these:

- `T(n - 1) + O(n)`: you remove one item per call. The total is O(n^2), and the depth is n.
- Uneven cuts, as in P3 and P4. Count the work level by level, or count the number of results.

## 4. Divide and conquer or dynamic programming?

Both build an answer from answers of smaller inputs. The difference is whether those smaller inputs **overlap**, which means that the same one is asked for more than once.

```text
largest([3, 8, 2, 5])                 fib(5)
  |-- largest([3, 8])                   |-- fib(4)
  |-- largest([2, 5])                   |     |-- fib(3)   <- same question
                                        |     |-- fib(2)
  no range appears twice                |-- fib(3)         <- same question
```

| | Divide and conquer | Dynamic programming |
|---|---|---|
| Smaller inputs | Separate | Shared between many calls |
| Saving answers | Gains nothing, or little | The whole point |
| Typical cut | One fixed place, such as the middle | Many places are tried |

The test: **can two different paths in the call tree ask for the same input?** If yes, add a **memo**, which is a table of saved answers. P3 shows a solution that sits between the two.

## 5. The Strassen idea

To multiply two matrices, cut each one into four blocks. The normal rule needs **8** block products, such as `C11 = A11 B11 + A12 B21`. That gives `T(n) = 8 T(n/2) + O(n^2)`, which is O(n^3). The cut alone gains nothing.

Strassen found a way to use only **7** block products, with more additions and subtractions:

```text
M1 = (A11 + A22)(B11 + B22)      C11 = M1 + M4 - M5 + M7
M2 = (A21 + A22) B11             C12 = M3 + M5
M3 = A11 (B12 - B22)             C21 = M2 + M4
M4 = A22 (B21 - B11)             C22 = M1 - M2 + M3 + M6
M5 = (A11 + A12) B22
M6 = (A21 - A11)(B11 + B12)
M7 = (A12 - A22)(B21 + B22)
```

With single numbers as blocks, `A = [[1,2],[3,4]]` and `B = [[5,6],[7,8]]`: M1 to M7 are `65, 35, -2, 8, 24, 22, -30`, and `C = [[19, 22], [43, 50]]`.

Keep each A block on the left, because matrix products cannot swap sides. The one product is saved **at every level**, so the time drops to about O(n^2.807). The price is more code, more memory and larger rounding errors with floating point numbers. Know the idea and the count 7.

## 6. Solved problems

### P1. Maximum subarray by divide and conquer (Classic, Medium)

**Problem:** Find the largest sum of a **subarray**, which is a part of the array with no gaps. It must have at least one item.

**Example:** `[2, -4, 3, -1, 4, -5]` gives `6`, from `[3, -1, 4]`.

**Pattern:** Divide and conquer

**How to recognize it:** The answer is a **subarray**, so it has no gaps. After a cut in the middle, it is fully in the left half, fully in the right half, or it **crosses the cut**. The first two are the same problem on a smaller array.

**Brute force:** Try every start and extend the end while keeping a running sum. O(n^2) time.

**Key idea:** A crossing subarray is an ending of the left half glued to a beginning of the right half. The two choices do not affect each other. So take the best ending and the best beginning, each with one scan.

**Dry run:** each row is one call that combines two parts.

| Range | Left best | Right best | Crossing: best ending + best beginning | Returns |
|---|---|---|---|---|
| `[2, -4]` | 2 | -4 | 2 + (-4) = -2 | 2 |
| `[2, -4, 3]` | 2 | 3 | -2 + 3 = 1 | 3 |
| `[-1, 4]` | -1 | 4 | -1 + 4 = 3 | 4 |
| `[-1, 4, -5]` | 4 | -5 | 4 + (-5) = -1 | 4 |
| all six items | 3 | 4 | 3 + 3 = 6 | **6** |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Best sum of a non-empty subarray inside nums[low .. high].
long long bestSum(const vector<int>& nums, int low, int high) {
    if (low == high) return nums[low];
    int mid = low + (high - low) / 2;
    long long leftBest = bestSum(nums, low, mid);
    long long rightBest = bestSum(nums, mid + 1, high);
    // Crossing: must use nums[mid] and nums[mid + 1].
    long long sum = 0, ending = LLONG_MIN;
    for (int i = mid; i >= low; i--) ending = max(ending, sum += nums[i]);
    sum = 0;
    long long beginning = LLONG_MIN;
    for (int i = mid + 1; i <= high; i++) beginning = max(beginning, sum += nums[i]);
    return max({leftBest, rightBest, ending + beginning});
}

// Follow-up: what a range must report so that two ranges join in O(1).
struct Info { long long total, prefix, suffix, best; };

Info summarize(const vector<int>& nums, int low, int high) {
    if (low == high) return {nums[low], nums[low], nums[low], nums[low]};
    int mid = low + (high - low) / 2;
    Info a = summarize(nums, low, mid), b = summarize(nums, mid + 1, high);
    return {a.total + b.total,
            max(a.prefix, a.total + b.prefix),  // stop in a, or go past it
            max(b.suffix, b.total + a.suffix),  // the mirror image
            max({a.best, b.best, a.suffix + b.prefix})};
}

long long solve(const vector<int>& nums) {
    int last = (int)nums.size() - 1;
    long long answer = bestSum(nums, 0, last);
    assert(summarize(nums, 0, last).best == answer);  // both versions must agree
    return answer;
}

int main() {
    assert(solve({2, -4, 3, -1, 4, -5}) == 6);
    assert(solve({-7}) == -7);  // one item
    assert(solve({-3, -1, -2}) == -1);  // all negative
    assert(solve({2000000000, 2000000000}) == 4000000000LL);  // needs long long
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because `T(n) = 2 T(n/2) + O(n)`. O(log n) space for the recursion stack.

**Edge cases:** all values negative. The two scans must start at `LLONG_MIN`, not 0, because each side must take at least one item.

**Follow-up:** "Can you do O(n) with this method?" Yes: `summarize` returns the total, the best prefix (beginning), the best suffix (ending) and the best subarray. The combine step is then O(1), so `T(n) = 2 T(n/2) + O(1)` = O(n). When the array changes, a [segment tree](../12-advanced-data-structures/01-segment-tree.md) keeps these four numbers per node. For a fixed array, use [Kadane](../05-core-patterns/08-kadane-and-subarray-dp.md) for [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) (LeetCode 53).

### P2. Power of a matrix idea (Classic, Medium)

**Problem:** Compute a square matrix `M` to the power `n`, with all entries taken modulo 1,000,000,007. Use it to find the n-th Fibonacci number modulo that value, where `0 <= n <= 10^18`. Fibonacci starts 0, 1, and each next number is the sum of the two before.

**Example:** for `M = [[1, 1], [1, 0]]`, `M^5 = [[8, 5], [5, 3]]`. The top right entry is Fibonacci number 5, which is `5`.

**Pattern:** Divide and conquer, Matrix exponentiation

**How to recognize it:** `n` up to 10^18 rules out `n` steps. One operation is repeated that many times, and you may group the repeats as you like. Matrix multiplication allows this: `(AB)C = A(BC)`. The same trick works for numbers, as in [Pow(x, n)](https://leetcode.com/problems/powx-n/) (LeetCode 50).

**Brute force:** Multiply `n - 1` times, O(n k^3) for size `k`.

**Key idea:** `M^n` is `M^(n/2)` times itself, with one extra `M` when `n` is odd (`n/2` is rounded down). Compute the half **once**.

Entry `(i, j)` of a product `AB` is row `i` of `A` times column `j` of `B`, pair by pair, added up. For Fibonacci, `M^n = [[F(n+1), F(n)], [F(n), F(n-1)]]` for `n >= 1`.

**Dry run:** for `n = 5`, from the base case up.

| Exponent | Built as | Result |
|---|---|---|
| 0 | identity matrix, which changes nothing | `[[1,0],[0,1]]` |
| 1 | half of exponent 0, squared, times M | `[[1,1],[1,0]]` |
| 2 | half of exponent 1, squared | `[[2,1],[1,1]]` |
| 5 | half of exponent 2, squared, times M | `[[5,3],[3,2]]` times M = `[[8,5],[5,3]]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Matrix = vector<vector<long long>>;
const long long MOD = 1000000007;

Matrix multiply(const Matrix& a, const Matrix& b) {
    int n = a.size();
    Matrix c(n, vector<long long>(n, 0));
    for (int i = 0; i < n; i++)
        for (int k = 0; k < n; k++)
            for (int j = 0; j < n; j++) c[i][j] = (c[i][j] + a[i][k] * b[k][j]) % MOD;
    return c;
}

// Entries of m must be in the range 0 .. MOD - 1, and exponent must not be negative.
Matrix matrixPower(const Matrix& m, long long exponent) {
    int n = m.size();
    if (exponent == 0) {
        Matrix identity(n, vector<long long>(n, 0));
        for (int i = 0; i < n; i++) identity[i][i] = 1;
        return identity;
    }
    Matrix half = matrixPower(m, exponent / 2);  // one call, used twice
    Matrix result = multiply(half, half);
    if (exponent % 2 == 1) result = multiply(result, m);
    return result;
}

long long fibonacci(long long n) {
    return matrixPower({{1, 1}, {1, 0}}, n)[0][1];
}

int main() {
    assert((matrixPower({{1, 1}, {1, 0}}, 5) == Matrix{{8, 5}, {5, 3}}));
    assert(fibonacci(0) == 0 && fibonacci(1) == 1 && fibonacci(10) == 55);
    // Huge n: check the identity F(2k) = F(k) * (2 F(k+1) - F(k)).
    long long k = 500000000000000000LL, a = fibonacci(k), b = fibonacci(k + 1);
    assert(fibonacci(2 * k) == a * ((2 * b - a + MOD) % MOD) % MOD);
    cout << "All tests passed\n";
}
```

**Complexity:** for a `k` by `k` matrix, O(k^3 log n) time: there are O(log n) calls with at most two multiplications each. O(k^2 + log n) space: the stack is O(log n) deep, but a level creates matrices only after its recursive call returns, so only a few exist at once.

**Follow-up:** "What about other recurrences?" See [matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md).

### P3. Different Ways to Add Parentheses ([LeetCode 241](https://leetcode.com/problems/different-ways-to-add-parentheses/), Medium)

**Problem:** You get a string of whole numbers (0 to 99) joined by `+`, `-` and `*`. Return the result of every possible way to put parentheses, in any order. Repeated results stay in the list. The string has at most 20 characters, and the results fit in `int`.

**Example:** `"2*3-4*5"` gives `[-34, -14, -10, -10, 10]`. For example, `(2*3)-(4*5) = -14`.

**Pattern:** Divide and conquer

**How to recognize it:** The question asks for **all** results over **all** groupings. Every full grouping has one operator that runs **last**. That operator cuts the expression into two smaller expressions.

**Brute force:** Build and evaluate every parenthesized string. It repeats the same inner groups.

**Key idea:** For each operator, solve the left side and the right side. Join **every** left result with **every** right result. A string with no operator is just a number.

**Dry run:** on `"2*3-4*5"`.

| Last operator | Left results | Right results | Joined |
|---|---|---|---|
| first `*` | `"2"`: 2 | `"3-4*5"`: -17, -5 | -34, -10 |
| `-` | `"2*3"`: 6 | `"4*5"`: 20 | -14 |
| second `*` | `"2*3-4"`: -2, 2 | `"5"`: 5 | -10, 10 |

`"4*5"` is needed twice: directly, and inside `"3-4*5"`. So the parts overlap, and a memo saves repeated work.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    vector<int> solve(const string& text, unordered_map<string, vector<int>>& memo) {
        auto found = memo.find(text);
        if (found != memo.end()) return found->second;
        vector<int> results;
        for (int i = 0; i < (int)text.size(); i++) {
            char op = text[i];
            if (isdigit(static_cast<unsigned char>(op))) continue;
            vector<int> left = solve(text.substr(0, i), memo);  // op is the last to run
            vector<int> right = solve(text.substr(i + 1), memo);
            for (int a : left)
                for (int b : right)
                    results.push_back(op == '+' ? a + b : op == '-' ? a - b : a * b);
        }
        if (results.empty()) results.push_back(stoi(text));  // no operator: a number
        return memo[text] = results;
    }

public:
    vector<int> diffWaysToCompute(string expression) {
        unordered_map<string, vector<int>> memo;
        return solve(expression, memo);
    }
};

vector<int> sortedResults(const string& expression) {
    vector<int> results = Solution().diffWaysToCompute(expression);
    sort(results.begin(), results.end());
    return results;
}

int main() {
    assert((sortedResults("2-1-1") == vector<int>{0, 2}));
    assert((sortedResults("2*3-4*5") == vector<int>{-34, -14, -10, -10, 10}));
    assert((sortedResults("42") == vector<int>{42}));  // no operator, two digits
    assert((sortedResults("1+1+1") == vector<int>{3, 3})); // equal results both stay
    cout << "All tests passed\n";
}
```

**Complexity:** With `k` operators, there are C(k) groupings, where C(k) is the k-th **Catalan number**: 1, 1, 2, 5, 14, 42 and so on. It grows almost like 4^k. With the memo, building all result lists costs O(C(k)) time and space, plus smaller work to cut the strings and to hash them (on average). No method can be faster than the size of the output.

**Follow-up:** "Count the groupings that give true in a boolean expression." Return counts instead of lists. That is the boolean parenthesization problem in [interval DP](../09-dynamic-programming/09-interval-dp.md).

### P4. Longest Substring with At Least K Repeating Characters ([LeetCode 395](https://leetcode.com/problems/longest-substring-with-at-least-k-repeating-characters/), Medium)

**Problem:** You get a string of lowercase letters and a number `k >= 1`. Find the length of the longest substring in which every letter that appears, appears at least `k` times. Return 0 if there is none.

**Example:** `s = "aabcabb"`, `k = 2` gives `2`, from `"aa"` or `"bb"`.

**Pattern:** Divide and conquer

**How to recognize it:** "Longest substring" suggests a sliding window. But a new letter can break the rule, and more copies of it can repair it. So the rule is not **monotonic**: a growing window can switch from valid to broken and back.

**Brute force:** Extend from every start, keep letter counts, and test all 26 counts at each end. O(26 n^2) time.

**Key idea:** Count the letters of the current piece. A letter with fewer than `k` copies can **never** be in an answer from this piece, because a substring cannot have more copies than the piece. So it is a wall. The answer lies fully between two walls. With no wall, the whole piece is valid.

**Dry run:** on `s = "aabcabb"`, `k = 2`.

| Piece | Counts | Walls | Smaller pieces | Returns |
|---|---|---|---|---|
| `aabcabb` | a:3, b:3, c:1 | c | `aab`, `abb` | max(2, 2) = **2** |
| `aab` | a:2, b:1 | b | `aa`, empty | 2 |
| `aa` | a:2 | none | | 2 |
| `abb` | a:1, b:2 | a | empty, `bb` | 2 |
| `bb` | b:2 | none | | 2 |

The letter `b` was fine in the whole string, but it is a wall inside `aab`. So count again in every piece.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // Longest valid substring inside s[low .. high - 1].
    int solve(const string& s, int low, int high, int k) {
        if (high - low < k) return 0;  // too short for any letter to reach k
        int count[26] = {};
        for (int i = low; i < high; i++) count[s[i] - 'a']++;
        int best = 0, start = low;
        for (int i = low; i < high; i++) {
            if (count[s[i] - 'a'] >= k) continue;
            best = max(best, solve(s, start, i, k));  // s[i] is a wall
            start = i + 1;
        }
        if (start == low) return high - low;  // no wall: the whole piece is valid
        return max(best, solve(s, start, high, k));
    }

public:
    int longestSubstring(string s, int k) {
        return solve(s, 0, (int)s.size(), k);
    }
};

int main() {
    Solution solution;
    assert(solution.longestSubstring("aabcabb", 2) == 2);
    assert(solution.longestSubstring("ababbc", 2) == 5);  // "ababb"
    assert(solution.longestSubstring("ab", 100000) == 0);  // k longer than the string
    assert(solution.longestSubstring("abc", 1) == 3);  // nothing is a wall
    assert(solution.longestSubstring("bbaaacbd", 3) == 3);  // only "aaa" works
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for a fixed alphabet of 26 letters, with a large constant. A split removes the wall letters from all smaller pieces, so the depth is at most 27. The pieces on one level do not overlap. O(26 * 26) space for the stack of count arrays.

**Follow-up:** "Can a [sliding window](../05-core-patterns/05-sliding-window-variable.md) work?" Yes. For each `d` from 1 to 26, keep at most `d` different letters in the window. Record it when all `d` letters reach `k`. That is O(26 n).

### P5. Beautiful Array ([LeetCode 932](https://leetcode.com/problems/beautiful-array/), Medium)

**Problem:** Given `1 <= n <= 1000`, return any order of the numbers 1 to n in which no element equals the average of one element to its left and one to its right. In symbols, there is no `i < k < j` with `2 * a[k] = a[i] + a[j]`.

**Example:** `n = 5` allows `[1, 5, 3, 2, 4]`. The order `[1, 2, 3, 4, 5]` fails, because 2 is the average of 1 and 3.

**Pattern:** Divide and conquer, Constructive

**How to recognize it:** You must **build** any array with a property that forbids certain triples. Splitting the **values** into two groups can make every triple across the groups safe.

**Brute force:** Try all `n!` orders and check each in O(n^2). Too slow even for `n = 20`.

**Key idea:** Put all odd values first and all even values after them. Take `a[i]` from the odd part and `a[j]` from the even part. Their sum is odd, so it can never equal `2 * a[k]`. Only triples inside one part remain.

To fill the odd part, take a beautiful array of size `(n + 1) / 2` and change each `x` to `2x - 1`. For the even part, take size `n / 2` and use `2x`. Such a change keeps the property: `2(2z - 1) = (2x - 1) + (2y - 1)` is true exactly when `2z = x + y`.

**Dry run:** for `n = 5`.

| Size | Odd part: smaller answer, then `2x - 1` | Even part: smaller answer, then `2x` | Result |
|---|---|---|---|
| 1 | | | `[1]` |
| 2 | `[1]` gives `[1]` | `[1]` gives `[2]` | `[1, 2]` |
| 3 | `[1, 2]` gives `[1, 3]` | `[1]` gives `[2]` | `[1, 3, 2]` |
| 5 | `[1, 3, 2]` gives `[1, 5, 3]` | `[1, 2]` gives `[2, 4]` | `[1, 5, 3, 2, 4]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    vector<int> beautifulArray(int n) {
        if (n == 1) return {1};
        vector<int> result;
        for (int x : beautifulArray((n + 1) / 2)) result.push_back(2 * x - 1);  // odd values
        for (int x : beautifulArray(n / 2)) result.push_back(2 * x);  // even values
        return result;
    }
};

// Many answers are valid, so test the property.
bool isBeautiful(const vector<int>& nums, int n) {
    if ((int)nums.size() != n) return false;
    vector<int> position(n + 1, -1);
    for (int i = 0; i < n; i++) {
        if (nums[i] < 1 || nums[i] > n || position[nums[i]] != -1) return false;
        position[nums[i]] = i;
    }
    for (int i = 0; i < n; i++)
        for (int j = i + 1; j < n; j++) {
            int sum = nums[i] + nums[j];
            if (sum % 2 == 0 && position[sum / 2] > i && position[sum / 2] < j) return false;
        }
    return true;
}

int main() {
    Solution solution;
    assert((solution.beautifulArray(5) == vector<int>{1, 5, 3, 2, 4}));
    assert((solution.beautifulArray(1) == vector<int>{1}));
    for (int n = 1; n <= 100; n++) assert(isBeautiful(solution.beautifulArray(n), n));
    assert(isBeautiful(solution.beautifulArray(1000), 1000));
    assert(!isBeautiful({1, 2, 3}, 3));  // the checker must catch a bad order
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time, because `T(n) = 2 T(n/2) + O(n)`. O(n) space: the arrays alive on one path have sizes about n, n/2, n/4 and so on, and the stack is O(log n) deep.

### P6. Karatsuba multiplication (Classic, Hard)

**Problem:** Multiply two non-negative whole numbers given as strings of digits. They are far too long for any built-in number type.

**Example:** `"1234"` times `"5678"` gives `"7006652"`.

**Pattern:** Divide and conquer

**How to recognize it:** "Huge numbers" or "long polynomials", and the interviewer asks for something faster than the school method.

**Brute force:** The school method multiplies every digit with every digit. O(n^2).

**Key idea:** Cut each number into a high half and a low half: `x = a*P + b` and `y = c*P + d`, where `P` is a power of 10. Then `x*y = ac*P^2 + (ad + bc)*P + bd`. That looks like four products, but `ad + bc = (a + b)(c + d) - ac - bd`. So **three** products are enough.

**Dry run:** on `1234 * 5678`, with `P = 100`, so `a = 12`, `b = 34`, `c = 56`, `d = 78`.

| Value | How | Result |
|---|---|---|
| `ac` | 12 * 56 | 672 |
| `bd` | 34 * 78 | 2652 |
| `ad + bc` | 46 * 134 - 672 - 2652 | 2840 |
| `x*y` | 672 * 10000 + 2840 * 100 + 2652 | 7006652 |

The code stores digits lowest first. A cell may grow past 9, because all carries happen at the end. It splits only above 4 digits.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Digits = vector<long long>;  // index 0 is the lowest position

// x and y have the same length n. Returns 2n cells, without carrying.
Digits karatsuba(const Digits& x, const Digits& y) {
    int n = x.size(), half = n / 2;
    Digits result(2 * n, 0);
    if (n <= 4) {  // small inputs: the school method has less overhead
        for (int i = 0; i < n; i++)
            for (int j = 0; j < n; j++) result[i + j] += x[i] * y[j];
        return result;
    }
    Digits xLow(x.begin(), x.begin() + half), xHigh(x.begin() + half, x.end());
    Digits yLow(y.begin(), y.begin() + half), yHigh(y.begin() + half, y.end());
    Digits low = karatsuba(xLow, yLow), high = karatsuba(xHigh, yHigh);
    for (int i = 0; i < half; i++) {  // the high halves are never shorter: reuse them for the sums
        xHigh[i] += xLow[i];
        yHigh[i] += yLow[i];
    }
    Digits middle = karatsuba(xHigh, yHigh);
    for (int i = 0; i < (int)low.size(); i++) middle[i] -= low[i];
    for (int i = 0; i < (int)high.size(); i++) middle[i] -= high[i];
    for (int i = 0; i < (int)low.size(); i++) result[i] += low[i];
    for (int i = 0; i < (int)middle.size(); i++) result[i + half] += middle[i];
    for (int i = 0; i < (int)high.size(); i++) result[i + 2 * half] += high[i];
    return result;
}

// a and b are non-empty strings of digits.
string multiply(const string& a, const string& b) {
    int n = max(a.size(), b.size());
    auto toDigits = [n](const string& s) {
        Digits digits(n, 0);  // the shorter number is padded with zeros
        for (int i = 0; i < (int)s.size(); i++) digits[i] = s[s.size() - 1 - i] - '0';
        return digits;
    };
    string text;
    long long carry = 0;
    for (long long value : karatsuba(toDigits(a), toDigits(b))) {
        carry += value;
        text += char('0' + carry % 10);
        carry /= 10;
    }
    while (text.size() > 1 && text.back() == '0') text.pop_back();  // leading zeros
    reverse(text.begin(), text.end());
    return text;
}

int main() {
    assert(multiply("1234", "5678") == "7006652");
    assert(multiply("0", "12345678") == "0");
    assert(multiply("7", "123456789012") == "864197523084");  // very unequal lengths
    assert(multiply("999999999", "999999999") == "999999998000000001");  // many carries
    assert(multiply(string(30, '9'), string(30, '9'))  // several levels
           == string(29, '9') + "8" + string(29, '0') + "1");
    cout << "All tests passed\n";
}
```

**Complexity:** for `n` digits in the longer number, O(n^(log_2 3)), about O(n^1.585), because `T(n) = 3 T(n/2) + O(n)`. O(n) space, because the arrays on one path shrink by half. The recursion depth is O(log n).

**Follow-up:** "Is there anything faster?" Yes, [FFT](../11-math-geometry-games/10-fft-and-ntt.md) gets close to linear time. For the short inputs of [Multiply Strings](https://leetcode.com/problems/multiply-strings/) (LeetCode 43), the school method is enough.

### P7. Closest pair of points (Classic, Hard)

**Problem:** Given at least two points with whole number coordinates between -10^9 and 10^9, return the smallest **squared** distance between two of them. Squared distances avoid rounding errors.

**Example:** `(1,1), (2,7), (4,4), (6,5), (8,1), (9,8)` gives `5`, from `(4,4)` and `(6,5)`: `2^2 + 1^2 = 5`.

**Pattern:** Divide and conquer, Geometry

**How to recognize it:** The question is about the closest **two among all** points, and `n` is too large for all pairs. "The k points closest to the origin" is different: each point has its own score, so a sort or a heap is enough.

**Brute force:** Compare all pairs. O(n^2).

**Key idea:** Sort by x and cut in the middle. Solve both halves, and let `d` be the smaller **distance** found. A better pair must cross the cut, so both of its points are less than `d` from the cut line. This region is the **strip**. Visit the strip points from low y to high y. Compare each one with earlier strip points, newest first, and stop when the **height** difference alone reaches the best distance.

**Why the inner loop is short:** an earlier point that is still compared lies in a box `2d` wide and `d` high around the cut. The points from the left side fit in the `d` by `d` square left of the cut, and they are at least `d` apart. So there are at most 4: cut the square into 4 small ones. Each holds at most one, because two points inside it are closer than `d`. The right side is the same. So each point makes only a constant number of comparisons.

**Dry run:** the cut is at `x = 6`. All numbers in the table are squared.

| Step | Work | Best |
|---|---|---|
| Left half `(1,1), (2,7), (4,4)` | pairs: 37, 18, 13 | 13 |
| Right half `(6,5), (8,1), (9,8)` | pairs: 20, 18, 50 | 13 |
| `(1,1)` | x gap 25 >= 13: outside the strip | 13 |
| `(8,1)` | x gap 4: first point in the strip | 13 |
| `(4,4)` | with `(8,1)`: 25 | 13 |
| `(6,5)` | with `(4,4)`: 5. With `(8,1)`: height gap 16 >= 5, stop | **5** |
| `(2,7)`, `(9,8)` | x gaps 16 and 9, both >= 5: outside | 5 |

To get the y order without sorting again, each call merges its two halves, as in merge sort.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Point = pair<long long, long long>;  // (x, y)

long long squaredDistance(const Point& a, const Point& b) {
    long long dx = a.first - b.first, dy = a.second - b.second;
    return dx * dx + dy * dy;
}

// points[low .. high - 1] is sorted by x on entry, by y on exit.
long long solve(vector<Point>& points, int low, int high) {
    if (high - low < 2) return LLONG_MAX;  // no pair here
    int mid = low + (high - low) / 2;
    long long cut = points[mid].first;  // read it now: the recursion reorders the points
    long long best = min(solve(points, low, mid), solve(points, mid, high));
    inplace_merge(points.begin() + low, points.begin() + mid, points.begin() + high,
                  [](const Point& a, const Point& b) { return a.second < b.second; });
    vector<Point> strip;
    for (int i = low; i < high; i++) {
        long long dx = points[i].first - cut;
        if (dx * dx >= best) continue;  // too far from the cut to improve
        for (int j = (int)strip.size() - 1; j >= 0; j--) {
            long long dy = points[i].second - strip[j].second;
            if (dy * dy >= best) break;  // older strip points are even lower
            best = min(best, squaredDistance(points[i], strip[j]));
        }
        strip.push_back(points[i]);
    }
    return best;
}

long long closestSquared(vector<Point> points) {
    sort(points.begin(), points.end());
    return solve(points, 0, (int)points.size());
}

int main() {
    assert(closestSquared({{1, 1}, {2, 7}, {4, 4}, {6, 5}, {8, 1}, {9, 8}}) == 5);
    assert(closestSquared({{3, 3}, {3, 3}}) == 0);  // same point twice
    assert(closestSquared({{0, 0}, {0, 10}, {0, 3}, {0, 7}}) == 9);  // all on the cut line
    assert(closestSquared({{-1000000000, -1000000000}, {1000000000, 1000000000}})
           == 8000000000000000000LL);  // largest answer
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time: the first sort, plus `T(n) = 2 T(n/2) + O(n)`. O(n) extra space for the merge and the strip, plus O(log n) stack.

**Edge cases:** equal points, many equal x values, large distances.

**Follow-up:** "Another method?" A left to right sweep with a set of recent points ordered by y is also O(n log n). See [computational geometry](../11-math-geometry-games/07-computational-geometry.md).

## Common pitfalls

1. **Forgetting the crossing answers.** `max(left, right)` misses a subarray or pair that uses both sides.
2. **Letting one side of a crossing answer be empty.** Starting a scan with `best = 0` gives the wrong result for `[-3, -1]`. Start at `LLONG_MIN`.
3. **Solving the same half twice.** `f(n/2) * f(n/2)` as two calls gives `T(n) = 2 T(n/2) + O(1)`, which is O(n). Store the result in a variable.
4. **A part that does not shrink.** With inclusive bounds, `mid = (low + high) / 2` and the parts `[low, mid - 1]` and `[mid, high]` never end for two items. Use `[low, mid]` and `[mid + 1, high]`.
5. **Copying at every level.** Passing a vector by value to each call adds O(n) work per call. Pass a reference and two indexes.
6. **Using the Master theorem on uneven cuts.** If one part can have `n - 1` items and each call does O(n) work, the worst case is O(n^2).
7. **Reading the cut too late in closest pair.** The recursive calls reorder the points by y. Save the x value of the middle point first.

## Practice list

- [ ] [Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) (LeetCode 108, Easy): the middle value is the root.
- [ ] [Majority Element](https://leetcode.com/problems/majority-element/) (LeetCode 169, Easy): the majority of the whole is the majority of at least one half.
- [ ] [Longest Nice Substring](https://leetcode.com/problems/longest-nice-substring/) (LeetCode 1763, Easy): a letter without its other case is a wall.
- [ ] [Construct Quad Tree](https://leetcode.com/problems/construct-quad-tree/) (LeetCode 427, Medium): cut the square into four.
- [ ] [Unique Binary Search Trees II](https://leetcode.com/problems/unique-binary-search-trees-ii/) (LeetCode 95, Medium): the same shape as P3, with each value as root.
- [ ] [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) (LeetCode 23, Hard): merge the lists in pairs.
- [ ] [Reverse Pairs](https://leetcode.com/problems/reverse-pairs/) (LeetCode 493, Hard): count crossing pairs while both halves are sorted.

## Interview questions

<details>
<summary><strong>Q1. What is the difference between divide and conquer and dynamic programming?</strong></summary>

In divide and conquer the smaller inputs are separate. In dynamic programming they overlap, so I save each answer in a memo.

</details>

<details>
<summary><strong>Q2. Why is 2 T(n/2) + O(n) equal to O(n log n)? What if the combine step costs O(n^2)?</strong></summary>

Each level of the call tree does O(n) work in total, and there are about log n levels. With an O(n^2) combine step, the levels cost n^2, n^2 / 2, n^2 / 4 and so on. The total is O(n^2).

</details>

<details>
<summary><strong>Q3. In closest pair, why is the strip check not O(n^2)?</strong></summary>

I compare a point only with earlier strip points in a small box around the cut. Points from the same side are far enough apart that only a constant number fit. So the strip costs O(n).

</details>

<details>
<summary><strong>Q4. Karatsuba does more additions. Why is it faster?</strong></summary>

Additions stay inside the O(n) term, but each multiplication is a recursive call. Three calls instead of four change the exponent from 2 to about 1.585. For small inputs the school method is better.

</details>
