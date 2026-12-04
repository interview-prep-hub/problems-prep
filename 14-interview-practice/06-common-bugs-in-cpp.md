# Common Bugs and How to Find Them

> **Level:** Beginner · **Priority:** T1 · **Time:** 60 min · **Read first:** [C++ and the STL](../00-start-here/04-cpp-stl-for-problem-solving.md) · **Next:** [Template Cheat Sheet](07-template-cheat-sheet.md)

Many failed submissions come from a small set of bugs. This file shows each one as wrong code and right code. It also shows how to read the judge's message and how to hunt a bug that you cannot see. A **judge** is a site or tool that runs your code against tests.

## Quick revision

- Read the **verdict** first (the judge's one-line result). Wrong Answer, Runtime Error, Time Limit and Memory Limit point to different causes.
- Use `long long` for sums, products and counts of pairs. Write `1LL * a * b`, so that the multiplication itself is 64-bit.
- Integer division drops the fraction. With a negative left side, `%` can give a negative result.
- `size()` is **unsigned** (it can never be negative). On an empty vector, `v.size() - 1` is a huge number. Write `(int)v.size() - 1`.
- Test sizes 0, 1 and 2. They catch many off-by-one errors.
- A local `int` has no automatic value. Give every variable a start value.
- `m[key]` **inserts** the key when it is missing. To only look, use `count` or `find`.
- Do not add or erase items inside a range-based `for` over the same container.
- `push_back` may move a whole vector. Keep an index, not a reference. Copy `q.front()` before `q.pop()`.
- A comparator must return `false` for two equal items. Write `<`, never `<=`.
- Recursion about 100,000 levels deep is a risk. A loop with your own stack is safe.
- Time limit on a big input suggests a slow algorithm or a hidden copy. On a tiny input it suggests a loop that never ends.
- Before you build a table, multiply: rows times columns times bytes.
- When you cannot see the bug, compare your code with a slow, simple version on many small random inputs.

## 1. Read the verdict first

### The verdicts

| Verdict | What happened | First thing to check |
|---|---|---|
| Compile Error | The code did not build. | The **first** error message only. See [common errors](../00-start-here/04-cpp-stl-for-problem-solving.md#15-common-errors-and-what-they-mean). |
| Wrong Answer (WA) | The program finished, but the output is wrong. | Edge cases, overflow, values kept from an earlier test. |
| Runtime Error (RE) | The program crashed. | The message. It usually names the kind of mistake. |
| Time Limit Exceeded (TLE) | The program ran too long and was stopped. | The size of the input, then your loops. |
| Memory Limit Exceeded (MLE) | The program used too much memory. | The size of every table and container. |
| Output Limit Exceeded | The program printed too much. | A debug print left in a loop. |

### How to read a Wrong Answer

If the judge shows the failing input, copy it and trace it. Compare your output with the expected output.

| What you notice | Suspect |
|---|---|
| A negative or strange number on large values | [Overflow](#3-overflow) |
| The answer is off by exactly one, or the last item is missing | [Off-by-one](#6-off-by-one) |
| It fails only when there are negative numbers | [`/` or `%` with negatives](#4-integer-division-and-remainder), or a `best` that [starts at 0](#7-uninitialized-and-badly-initialized-values) |
| Right on your machine, wrong on the judge | An [uninitialized value](#7-uninitialized-and-badly-initialized-values), a bad index or overflow |
| Right when the failing test runs alone, wrong in the full run | A global, `static` or member variable that [keeps old data](#7-uninitialized-and-badly-initialized-values) |
| The right items in another order | The problem asks for an order, or you looped over an `unordered_map` |

### How to read a Runtime Error

Search the message for one of these pieces. The exact wording depends on the judge and its compiler, so use the table as a guide.

| Piece of the message | Usual cause |
|---|---|
| `Segmentation fault` or `SIGSEGV` | Invalid memory access: a bad index, a null pointer or [very deep recursion](#12-recursion-too-deep). |
| `Floating point exception` or `SIGFPE` | Usually an integer `/` or `%` by zero, even with no `double` in your code. |
| `Aborted` or `SIGABRT` | An exception nobody caught, a failed `assert` or library check, or the same memory deleted twice. |
| `signed integer overflow` | An `int` or `long long` result did not fit. |
| `shift exponent ... is too large` | `1 << k` with `k` of 32 or more. Write `1LL << k` (for `k` up to 62). |
| `division by zero` | `/` or `%` with a zero divisor. |
| `heap-buffer-overflow` | A bad index in a `vector`, or in memory made with `new`. |
| `stack-buffer-overflow` | A bad index in a local fixed array such as `int a[10]`. |
| `stack-overflow` | [Recursion](#12-recursion-too-deep) with no base case, or recursion that is too deep. |
| `heap-use-after-free` | You used freed memory: a deleted node, or an old iterator or reference into a container that moved. |
| `null pointer` (for example `member access within null pointer`) | `node->next` when `node` is `nullptr`. `reference binding to null pointer` is often `v[0]` on an empty vector. |
| `addition of unsigned offset ... overflowed` | Often a negative index, such as `v[i - 1]` with `i = 0`. |
| `is not a valid value for type 'bool'` | A `bool` that was never initialized. |
| `std::out_of_range` | `.at()`, `substr` or `stoi` got a value outside its range. |
| `std::invalid_argument` | `stoi` got text that does not start with a number, such as an empty string. |
| `std::length_error` or `std::bad_alloc` | A huge size was requested. `vector<int> v(n)` with a negative `n` does this. |
| `attempt to subscript container with out-of-bounds index` | A bad index, found by `-D_GLIBCXX_DEBUG` (see [section 2](#2-how-to-find-a-bug)). |
| `comparison doesn't meet irreflexive requirements` | A [comparator](#11-comparator-bugs) returns `true` for `comp(a, a)`. Also found by `-D_GLIBCXX_DEBUG`. |

A line number that points into a library file, such as `stl_vector.h`, still means your bug. The cause is how you used the container.

On Windows, your own program often dies with only an exit code. In PowerShell, print it with `$LASTEXITCODE`. These are the codes from a g++ (MinGW) build:

| Exit code | Meaning |
|---|---|
| `-1073741819` | Invalid memory access (segmentation fault). |
| `-1073741571` | Stack overflow. |
| `-1073741676` | Integer division by zero. |
| `-1073741795` | Illegal instruction. This is how a sanitizer in "trap" mode stops (see section 2). |
| `3` | The program aborted: an exception nobody caught, or a failed library check. The text above it says which. |

### How to read a Time Limit Exceeded

Look at the input where it stopped, if the judge shows it. [Section 13](#13-why-you-get-time-limit-exceeded) lists the causes.

- **The input is large.** Your algorithm is probably too slow, or a line hides a loop. Check n against the [constraints table](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md#2-the-master-table).
- **The input is tiny.** You probably have a loop or a recursion that never ends. Run that input on your machine and print the loop variables.
- **No input is shown.** Count the steps from the largest limits in the problem. A judge may also limit the total time of all tests.

### How to read a Memory Limit Exceeded

Either one table is too big, or something grows without stopping: a queue that receives the same item again and again, or a loop that never stops calling `push_back`. [Section 14](#14-why-you-get-memory-limit-exceeded) shows how to count.

## 2. How to find a bug

Work in this order.

1. **Make the failing input small.** Remove part of it. If it still fails, keep the smaller one and repeat.
2. **Let the tools check you.** Build with the flags below.
3. **Trace by hand,** line by line, what you wrote and not what you meant. See [test by hand](../00-start-here/05-how-to-solve-any-problem.md#step-9-test-by-hand).
4. **Print the values** at the top of the loop with `cerr`, so that debug text stays apart from the answer on `cout`. Delete the prints before you submit.
5. **Compare with a brute force** (the obvious slow solution) on random inputs.

```text
Any g++:          g++ -std=c++17 -g -Wall -Wextra -D_GLIBCXX_DEBUG main.cpp -o main
Linux or macOS:   g++ -std=c++17 -g -fsanitize=address,undefined main.cpp -o main
MinGW (Windows):  g++ -std=c++17 -g -fsanitize=undefined -fsanitize-undefined-trap-on-error main.cpp -o main
```

A **sanitizer** is a set of extra checks that the compiler adds to your program.

| Flag | What it helps to catch |
|---|---|
| `-Wall -Wextra` | Warnings about suspicious lines, such as some uninitialized variables and signed with unsigned comparisons. It does not catch everything. |
| `-D_GLIBCXX_DEBUG` | With g++'s library: a bad `vector` index, many uses of broken iterators, many broken comparators. It does not check plain arrays. |
| `-fsanitize=address` | Bad memory access, including plain arrays and use after free. MinGW builds usually do not have it. |
| `-fsanitize=undefined` | Signed overflow, a bad shift, division by zero and more. In trap mode the program just stops, with no message. |

### Compare with a brute force

This search has a bug: it uses `while (lo < hi)` although `hi` is the last **valid** index. The program below finds the smallest failing size by itself. The slow version uses `find`, which is hard to get wrong.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Both searches need a sorted array.
bool containsWrong(const vector<int>& a, int x) {
    int lo = 0, hi = (int)a.size() - 1;
    while (lo < hi) {  // bug: stops while one candidate is still unchecked
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == x) return true;
        if (a[mid] < x) lo = mid + 1;
        else hi = mid - 1;
    }
    return false;
}

bool containsRight(const vector<int>& a, int x) {
    int lo = 0, hi = (int)a.size() - 1;
    while (lo <= hi) {  // [lo, hi] still holds a candidate when lo == hi
        int mid = lo + (hi - lo) / 2;
        if (a[mid] == x) return true;
        if (a[mid] < x) lo = mid + 1;
        else hi = mid - 1;
    }
    return false;
}

bool containsSlow(const vector<int>& a, int x) {
    return find(a.begin(), a.end(), x) != a.end();
}

// Tries sizes from small to large. Returns the first size that fails, or -1.
int firstFailingSize(bool (*solution)(const vector<int>&, int)) {
    mt19937 rng(12345);  // fixed seed: a failure happens again on the next run
    for (int n = 0; n <= 8; n++) {
        for (int test = 0; test < 300; test++) {
            vector<int> a(n);
            for (int& value : a) value = rng() % 10;
            sort(a.begin(), a.end());
            int x = rng() % 10;
            if (solution(a, x) != containsSlow(a, x)) return n;  // print a and x here
        }
    }
    return -1;
}

int main() {
    assert(!containsWrong({5}, 5));  // one element: the loop never runs
    assert(containsRight({5}, 5));
    assert(containsRight({1, 3, 5, 7}, 7));  // the last item
    assert(!containsRight({1, 3, 5, 7}, 4));
    assert(!containsRight({}, 4));
    assert(firstFailingSize(containsWrong) == 1);
    assert(firstFailingSize(containsRight) == -1);
    cout << "All tests passed\n";
}
```

The random test points at size 1. A one-element input is easy to trace, so the bug shows at once.

## 3. Overflow

**Overflow** means that a result does not fit in its type. An `int` holds up to about 2.1 * 10^9. A `long long` holds up to about 9.2 * 10^18. For signed types, overflow is **undefined behavior**: the C++ rules promise nothing about what happens next.

```cpp snippet
int total = accumulate(v.begin(), v.end(), 0);  // wrong: adds in int, because of the 0
long long pairs = n * (n - 1) / 2;              // wrong if n is int: multiplies in int first
long long bit = 1 << 40;                        // wrong: the 1 is an int
int mid = (lo + hi) / 2;                        // wrong when lo + hi passes the int limit
if (dist[u] + w < dist[v]) dist[v] = dist[u] + w;  // wrong when dist[u] is INT_MAX
int diff = (a - b) % MOD;                       // wrong: negative when a < b
```

The type on the **left** of `=` does not change how the right side is computed. Make one value on the right 64-bit before the operation.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

const int MOD = 1000000007;

long long sumAll(const vector<int>& v) { return accumulate(v.begin(), v.end(), 0LL); }

long long countPairs(int n) { return (long long)n * (n - 1) / 2; }  // needs n >= 0

int midpoint(int lo, int hi) { return lo + (hi - lo) / 2; }  // needs 0 <= lo <= hi

// INT_MAX means "not reached". Needs best, from and w to be 0 or more.
int relaxed(int best, int from, int w) {
    if (from == INT_MAX) return best;                       // never add to "infinity"
    return (int)min<long long>(best, (long long)from + w);  // compare in 64 bits
}

int subtractMod(int a, int b) { return ((a - b) % MOD + MOD) % MOD; }  // needs 0 <= a, b < MOD

int multiplyMod(int a, int b) { return (int)((long long)a * b % MOD); }  // needs a, b >= 0

int main() {
    assert(sumAll({2000000000, 2000000000}) == 4000000000LL);
    assert(sumAll({}) == 0);
    assert(countPairs(100000) == 4999950000LL);
    assert(countPairs(0) == 0 && countPairs(1) == 0);
    assert((1LL << 40) == 1099511627776LL);
    assert(midpoint(2000000000, 2100000000) == 2050000000);
    assert(relaxed(100, INT_MAX, 5) == 100);
    assert(relaxed(INT_MAX, 7, 5) == 12);
    assert(relaxed(INT_MAX, 2000000000, 2000000000) == INT_MAX);
    assert(subtractMod(3, 5) == MOD - 2);
    assert(multiplyMod(MOD - 1, MOD - 1) == 1);  // (-1) * (-1)
    cout << "All tests passed\n";
}
```

For checks such as "will `a + b` overflow?", see [integer overflow](../11-math-geometry-games/01-number-basics.md#3-integer-overflow).

## 4. Integer division and remainder

When both sides are integers, `/` drops the fraction. It cuts toward zero, so `-7 / 2` is `-3`. The remainder takes the sign of the left side, so `-7 % 3` is `-1`. One more trap: `INT_MIN / -1` does not fit in an `int`, so it is undefined behavior, and so is `INT_MIN % -1`.

```cpp snippet
double average = sum / n;            // wrong: the fraction is already gone
int boxes = ceil(items / perBox);    // wrong: the division happens before ceil
int slot = value % k;                // wrong as an index when value is negative
int share = total / count;           // crashes when count is 0
int root = sqrt(x);                  // risky for huge x: a double is not exact there
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

double average(long long sum, int n) { return (double)sum / n; }  // needs n > 0

int ceilDiv(int a, int b) { return a / b + (a % b != 0); }  // needs a >= 0 and b > 0

int floorDiv(int a, int b) { return a / b - (a % b < 0); }  // needs b > 0

int positiveMod(int x, int m) { return ((x % m) + m) % m; }  // needs 0 < m <= 10^9

// Largest r with r * r <= x. Needs 0 <= x <= 10^18.
long long integerRoot(long long x) {
    long long r = (long long)sqrt((double)x);  // close, but maybe one step off
    while (r * r > x) r--;
    while ((r + 1) * (r + 1) <= x) r++;
    return r;
}

int main() {
    assert(7 / 2 == 3 && -7 / 2 == -3 && -7 % 3 == -1);
    assert(average(7, 2) == 3.5);
    assert(ceilDiv(7, 3) == 3 && ceilDiv(6, 3) == 2 && ceilDiv(0, 5) == 0);
    assert(ceilDiv(INT_MAX, 2) == 1073741824);  // (a + b - 1) / b would overflow here
    assert(floorDiv(7, 2) == 3 && floorDiv(-7, 2) == -4 && floorDiv(-8, 2) == -4);
    assert(positiveMod(-7, 3) == 2 && positiveMod(6, 3) == 0);
    assert(integerRoot(0) == 0 && integerRoot(15) == 3 && integerRoot(16) == 4);
    assert(integerRoot(999999999999999999LL) == 999999999);  // one less than 10^18
    cout << "All tests passed\n";
}
```

To test "average at least t" with integers, compare `sum >= (long long)t * n`. No fraction appears.

## 5. The unsigned size trap

`size()` and `length()` return `size_t`, an unsigned type. Going below zero **wraps around** to a huge number. When you compare an `int` with a `size_t`, the `int` is converted to unsigned first, so `-1` also becomes huge.

```cpp snippet
for (int i = 0; i < v.size() - 1; i++) {}      // wrong: on empty v, the limit is huge
for (size_t i = v.size() - 1; i >= 0; i--) {}  // wrong: i >= 0 is always true
int d = -1;
if (d < v.size()) {}                           // false, because d turns into a huge number
if (s.find("ab")) {}                           // wrong: true when not found, false at index 0
```

`find` returns `string::npos` (the largest `size_t`) when there is no match.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int countRises(const vector<int>& v) {
    int rises = 0;
    for (int i = 0; i + 1 < (int)v.size(); i++) rises += v[i] < v[i + 1];
    return rises;
}

vector<int> backwards(const vector<int>& v) {
    vector<int> result;
    for (int i = (int)v.size() - 1; i >= 0; i--) result.push_back(v[i]);  // a signed index can reach -1
    return result;
}

bool contains(const string& text, const string& part) { return text.find(part) != string::npos; }

int lengthGap(const string& a, const string& b) { return (int)a.size() - (int)b.size(); }

int main() {
    vector<int> empty;
    assert(empty.size() - 1 == numeric_limits<size_t>::max());  // the wrap itself
    assert(countRises(empty) == 0 && countRises({5}) == 0);
    assert(countRises({1, 3, 2, 4}) == 2);  // 1 to 3, and 2 to 4
    assert(backwards({1, 2, 3}) == vector<int>({3, 2, 1}) && backwards(empty).empty());
    assert(string("abc").find("ab") == 0);  // found at index 0, which reads as false
    assert(contains("abc", "ab") && !contains("abc", "x"));
    assert(lengthGap("ab", "abcd") == -2);
    cout << "All tests passed\n";
}
```

## 6. Off-by-one

An **off-by-one** error is a count or an index that is wrong by 1. Fix the meaning of your variables first, then write the loop.

| Quantity | Correct form |
|---|---|
| Valid indexes of n items | `0` to `n - 1`, so loop while `i < n` |
| Items in `[l, r]` (both ends included) | `r - l + 1` |
| Items in `[l, r)` (`r` not included) | `r - l` |
| The substring from `l` to `r` included | `s.substr(l, r - l + 1)`: the second value is a **length** |
| Windows of size k in n items (`1 <= k <= n`) | `n - k + 1` |
| [Prefix sums](../05-core-patterns/06-prefix-sums.md) `p` of n items | size `n + 1`, and sum of `l..r` is `p[r + 1] - p[l]` |
| A DP table with states `0` to `n` | size `n + 1` |
| Binary search on `[lo, hi]` | `while (lo <= hi)`, then `lo = mid + 1` or `hi = mid - 1` |
| Binary search on `[lo, hi)` | `while (lo < hi)`, then `lo = mid + 1` or `hi = mid` |

Do not mix lines from the two binary search rows. See the [midpoint and termination rules](../04-sorting-searching/06-binary-search-basics.md#4-midpoint-termination-and-off-by-one-rules).

A second classic is the **last group**. You store a group when the next one starts, but no group starts after the last one.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Groups = vector<pair<char, int>>;

Groups groupsWrong(const string& s) {
    Groups groups;
    int length = 1;
    for (int i = 1; i < (int)s.size(); i++) {
        if (s[i] == s[i - 1]) {
            length++;
        } else {
            groups.push_back({s[i - 1], length});
            length = 1;
        }
    }
    return groups;  // bug: the last group was never stored
}

Groups groupsRight(const string& s) {
    Groups groups;
    int length = 1;
    for (int i = 1; i <= (int)s.size(); i++) {  // i == size means "close the last group"
        if (i < (int)s.size() && s[i] == s[i - 1]) {
            length++;
        } else {
            groups.push_back({s[i - 1], length});
            length = 1;
        }
    }
    return groups;
}

int main() {
    assert(groupsWrong("aaabcc") == Groups({{'a', 3}, {'b', 1}}));
    assert(groupsRight("aaabcc") == Groups({{'a', 3}, {'b', 1}, {'c', 2}}));
    assert(groupsWrong("z").empty());
    assert(groupsRight("z") == Groups({{'z', 1}}));
    assert(groupsRight("").empty());
    cout << "All tests passed\n";
}
```

## 7. Uninitialized and badly initialized values

A local `int`, `bool` or pointer that you declare without a value has **no value you can rely on**. Reading it is undefined behavior. Global and `static` variables start at zero, and `vector<int> v(n)` fills itself with zeros.

```cpp snippet
int total;                       // wrong in a function. Write int total = 0;
bool used[100];                  // wrong in a function. Write bool used[100] = {};
int* count = new int[n];         // wrong: not zeroed. Use vector<int> count(n);
struct Node { int value; Node* next; };       // wrong: "Node n;" in a function sets neither
memset(dp, 1, sizeof dp);                     // wrong: sets every BYTE to 1
double best = numeric_limits<double>::min();  // wrong: a tiny POSITIVE number
```

A start value can also be wrong. `largest = 0` fails when every value is negative. See [this trace](../00-start-here/05-how-to-solve-any-problem.md#step-9-test-by-hand). Old data is the third form: a judge may run many tests on the same object, so create or clear your containers inside the method.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Node {
    int value = 0;
    Node* next = nullptr;  // every new Node now starts in a known state
};

class DistinctWrong {
    unordered_set<int> seen;  // bug: keeps the values of earlier calls
public:
    int countDistinct(const vector<int>& nums) {
        seen.insert(nums.begin(), nums.end());
        return (int)seen.size();
    }
};

class DistinctRight {
public:
    int countDistinct(const vector<int>& nums) {
        unordered_set<int> seen(nums.begin(), nums.end());  // new for each call
        return (int)seen.size();
    }
};

int main() {
    Node node;
    assert(node.value == 0 && node.next == nullptr);

    int cells[3];
    memset(cells, 1, sizeof cells);
    assert(cells[0] == 16843009);  // bytes 01 01 01 01
    memset(cells, -1, sizeof cells);
    assert(cells[2] == -1);  // 0 and -1 give what you expect

    assert(numeric_limits<double>::min() > 0);
    assert(numeric_limits<double>::lowest() < -1e300);  // use this to start a maximum

    DistinctWrong wrong;
    assert(wrong.countDistinct({1, 2}) == 2);  // the first test passes
    assert(wrong.countDistinct({3}) == 3);     // the true answer is 1

    DistinctRight right;
    assert(right.countDistinct({1, 2}) == 2);
    assert(right.countDistinct({3}) == 1);
    assert(right.countDistinct({}) == 0);
    cout << "All tests passed\n";
}
```

## 8. `map` operator[] side effects

`m[key]` has to return a real value that you can change. So when the key is missing, it first **inserts** the key with a default value (0 for a number, empty for a string or a vector). This is true for `map` and `unordered_map`.

```cpp snippet
if (freq[x] > 0) found++;                   // wrong: adds x when it was missing
if (firstIndex[x] == 0) firstIndex[x] = i;  // wrong: 0 is also a real index
freq[c]--;                                  // incomplete: c stays with count 0, so size() lies
```

It causes four kinds of trouble. The map grows. A stored 0 looks the same as "missing". Inside a loop over an `unordered_map`, the new key can make the table rebuild and break the loop. On a `const` map, `[]` does not compile.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int countOf(const unordered_map<int, int>& freq, int key) {
    auto it = freq.find(key);  // find never inserts
    return it == freq.end() ? 0 : it->second;
}

unordered_map<int, int> firstIndexes(const vector<int>& nums) {
    unordered_map<int, int> first;
    for (int i = 0; i < (int)nums.size(); i++) first.try_emplace(nums[i], i);  // inserts only if missing
    return first;
}

// c must be in the map with a positive count.
void removeOne(unordered_map<char, int>& freq, char c) {
    if (--freq[c] == 0) freq.erase(c);  // now size() is the number of distinct letters
}

int main() {
    unordered_map<int, int> freq = {{1, 5}};
    assert(countOf(freq, 2) == 0 && freq.size() == 1);
    assert(freq[2] == 0 && freq.size() == 2);  // only reading it added the key

    auto first = firstIndexes({7, 7, 8});
    assert(first.at(7) == 0 && first.at(8) == 2);
    assert(firstIndexes({}).empty());

    unordered_map<char, int> window = {{'a', 2}, {'b', 1}};
    removeOne(window, 'b');
    assert(window.size() == 1 && window.count('b') == 0);
    removeOne(window, 'a');
    assert(window.size() == 1 && window.at('a') == 1);
    cout << "All tests passed\n";
}
```

## 9. Changing a container while you loop over it

```cpp snippet
for (int x : v) if (x > 0) v.push_back(-x);                // wrong: v may move under the loop
for (auto& [key, value] : m) if (value == 0) m.erase(key); // wrong: destroys the current item
for (int i = 0; i < (int)v.size(); i++)
    if (v[i] == 2) v.erase(v.begin() + i);                 // wrong: skips the next item
for (int i = 0; i < (int)q.size(); i++) { /* pop, then push children */ }  // wrong level size
for (int x : v) x *= 2;                                    // changes copies only. Use int& x
```

Here is the third line on `v = [1, 2, 2, 3]`:

| i | v before the check | v[i] | Action | v after |
|---|---|---|---|---|
| 0 | [1, 2, 2, 3] | 1 | keep | [1, 2, 2, 3] |
| 1 | [1, 2, 2, 3] | 2 | erase | [1, 2, 3] |
| 2 | [1, 2, 3] | 3 | keep | [1, 2, 3] |

The second 2 moved to index 1, which the loop had already passed.

The queue line breaks [level-order traversal](../07-trees/04-tree-bfs-problems.md), because `q.size()` changes while you push children. Read the size **once**, before the loop.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

vector<int> removeWrong(vector<int> v, int target) {
    for (int i = 0; i < (int)v.size(); i++)
        if (v[i] == target) v.erase(v.begin() + i);  // bug: the next item slides into i
    return v;
}

void removeAll(vector<int>& v, int target) {
    v.erase(remove(v.begin(), v.end(), target), v.end());  // one pass, O(n)
}

void eraseZeros(map<int, int>& m) {
    for (auto it = m.begin(); it != m.end();) {
        if (it->second == 0) it = m.erase(it);  // erase returns the next item
        else ++it;
    }
}

void appendNegatives(vector<int>& v) {
    int original = (int)v.size();  // fixed before the vector grows
    for (int i = 0; i < original; i++)
        if (v[i] > 0) v.push_back(-v[i]);
}

// Level sizes of the tree where node i has children 2i + 1 and 2i + 2, if below n. Needs n >= 1.
vector<int> levelSizes(int n, bool readSizeOnce) {
    vector<int> sizes;
    queue<int> q;
    q.push(0);
    while (!q.empty()) {
        int atStart = (int)q.size();
        int taken = 0;
        for (int i = 0; i < (readSizeOnce ? atStart : (int)q.size()); i++) {
            int node = q.front();
            q.pop();
            taken++;
            for (int child = 2 * node + 1; child <= 2 * node + 2 && child < n; child++) q.push(child);
        }
        sizes.push_back(taken);
    }
    return sizes;
}

int main() {
    assert(removeWrong({1, 2, 2, 3}, 2) == vector<int>({1, 2, 3}));  // one 2 survives
    vector<int> v = {1, 2, 2, 3};
    removeAll(v, 2);
    assert(v == vector<int>({1, 3}));
    vector<int> same = {2, 2, 2};
    removeAll(same, 2);
    assert(same.empty());

    map<int, int> m = {{1, 0}, {2, 5}, {3, 0}};
    eraseZeros(m);
    assert((m == map<int, int>{{2, 5}}));

    vector<int> w = {1, -5, 2};
    appendNegatives(w);
    assert(w == vector<int>({1, -5, 2, -1, -2}));

    assert(levelSizes(7, true) == vector<int>({1, 2, 4}));
    assert(levelSizes(7, false) == vector<int>({4, 2, 1}));  // the levels are mixed
    assert(levelSizes(1, true) == vector<int>({1}));
    cout << "All tests passed\n";
}
```

In a `multiset`, `erase(value)` removes **every** copy. See [the erase-one trap](../05-core-patterns/19-ordered-set-patterns.md#4-the-erase-one-from-multiset-trap).

## 10. Invalid iterators, pointers and references

An **iterator** is an object that points at a position inside a container. Some operations move or destroy items. An old iterator, pointer or reference then becomes **invalid**, and using it is undefined behavior. It may even seem to work on small tests.

| Container | What makes old ones invalid |
|---|---|
| `vector`, `string` | Growing past the capacity (the room already reserved) moves everything. `insert` and `erase` also affect every position from that point on. |
| `deque` | A push at either end breaks all iterators, but not references. Insert or erase in the middle breaks both. |
| `list`, `set`, `map` | Only erasing breaks them, and only for the erased item. |
| `unordered_set`, `unordered_map` | An insert that rebuilds the table breaks all iterators, but not references. Erase breaks only the erased item. |
| `stack`, `queue`, `priority_queue` | After `pop`, a reference to the removed item is dead. With `priority_queue`, treat `top()` as old after any `push` or `pop`. |

```cpp snippet
int& first = v[0];  v.push_back(7);  first = 1;      // wrong: v may have moved
auto& cell = q.front();  q.pop();  use(cell);        // wrong: the item is destroyed
const auto& best = pq.top();  pq.pop();  use(best);  // wrong: it now means something else
TrieNode& node = nodes[cur];  nodes.emplace_back();  node.isWord = true;  // wrong
```

The fix is to **copy the value**, or to **keep an index** and look up the item again.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct TrieNode {
    array<int, 26> child;
    bool isWord = false;
    TrieNode() { child.fill(-1); }
};

// Words use only the letters a to z.
class Trie {
    vector<TrieNode> nodes = vector<TrieNode>(1);  // node 0 is the root
public:
    void insert(const string& word) {
        int cur = 0;  // an index stays correct when the vector moves
        for (char c : word) {
            int letter = c - 'a';
            if (nodes[cur].child[letter] == -1) {
                int fresh = (int)nodes.size();
                nodes.emplace_back();  // may move every node
                nodes[cur].child[letter] = fresh;
            }
            cur = nodes[cur].child[letter];
        }
        nodes[cur].isWord = true;
    }
    bool contains(const string& word) const {
        int cur = 0;
        for (char c : word) {
            cur = nodes[cur].child[c - 'a'];
            if (cur == -1) return false;
        }
        return nodes[cur].isWord;
    }
    int nodeCount() const { return (int)nodes.size(); }
};

// The queue must not be empty.
pair<int, int> takeFront(queue<pair<int, int>>& q) {
    pair<int, int> cell = q.front();  // a copy survives pop()
    q.pop();
    return cell;
}

int main() {
    Trie trie;
    assert(!trie.contains(""));
    trie.insert("cat");
    trie.insert("car");
    assert(trie.nodeCount() == 5);  // root, c, a, t, r
    assert(trie.contains("cat") && trie.contains("car"));
    assert(!trie.contains("ca") && !trie.contains("dog"));
    trie.insert("");
    assert(trie.contains(""));

    queue<pair<int, int>> q;
    q.push({2, 3});
    assert(takeFront(q) == make_pair(2, 3) && q.empty());
    cout << "All tests passed\n";
}
```

## 11. Comparator bugs

A **comparator** is a function `comp(a, b)` that answers: must `a` come before `b`? `sort`, `set` and `map` need `comp(a, a)` to be `false`, and they need the answers to agree with each other. The full rules are in [strict weak ordering](../04-sorting-searching/05-custom-sorting.md#3-strict-weak-ordering-and-why-a-wrong-comparator-crashes). A broken comparator can give a wrong order or a crash.

```cpp snippet
return a <= b;                                    // wrong: two equal items both claim to go first
return a - b;                                     // wrong: every non-zero number counts as true
return a.first < b.first || a.second < b.second;  // wrong: (1,2) and (2,1) both go first
return a.score > b.score;                         // fine in sort, but a set drops equal scores
priority_queue<int> pq;                           // wrong if you wanted the smallest on top
```

In a `priority_queue`, the comparator answers a different question: does `a` come out **after** `b`? So "greater" gives the smallest item first.

Also, never change the order of items that are already inside a `set` or a heap. If a comparator reads a `dist` array and you change `dist`, the container is no longer in order. Store the current value in the item itself.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Player {
    string name;
    int score;
};

// Higher score first. Equal scores: names from A to Z.
bool ranksBefore(const Player& a, const Player& b) {
    return tie(b.score, a.name) < tie(a.score, b.name);  // b.score on the left means "descending"
}

int main() {
    vector<Player> players = {{"bo", 5}, {"al", 9}, {"cy", 5}};
    sort(players.begin(), players.end(), ranksBefore);
    assert(players[0].name == "al" && players[1].name == "bo" && players[2].name == "cy");
    assert(!ranksBefore(players[0], players[0]));

    auto scoreOnly = [](const Player& a, const Player& b) { return a.score > b.score; };
    set<Player, decltype(scoreOnly)> lossy(players.begin(), players.end(), scoreOnly);
    assert(lossy.size() == 2);  // "bo" and "cy" count as the same item
    set<Player, decltype(&ranksBefore)> full(players.begin(), players.end(), &ranksBefore);
    assert(full.size() == 3);

    auto subtract = [](int a, int b) -> bool { return a - b; };
    assert(subtract(1, 2) && subtract(2, 1));  // both "come first", which is impossible

    priority_queue<int, vector<int>, greater<int>> smallest;
    for (int x : {5, 1, 4}) smallest.push(x);
    assert(smallest.top() == 1);

    // Events as (time, id). The earliest time comes out first.
    auto later = [](const pair<int, int>& a, const pair<int, int>& b) { return a.first > b.first; };
    priority_queue<pair<int, int>, vector<pair<int, int>>, decltype(later)> events(later);
    events.push({30, 1});
    events.push({10, 2});
    assert(events.top().second == 2);
    cout << "All tests passed\n";
}
```

## 12. Recursion too deep

Every open call uses a piece of the **call stack**, a memory area with a small fixed size. When it is full, the program crashes with a **stack overflow**. The default is often 8 MB on Linux and 1 or 2 MB on Windows, and each judge sets its own. See [stack limits](../06-recursion-backtracking-greedy/01-recursion-from-zero.md#8-stack-overflow-and-limits).

| Cause | Fix |
|---|---|
| No base case, or the arguments jump past it: `if (n == 0)` with steps of `n - 2` and an odd `n` | Use `if (n <= 0)`, and check that every call gets closer. |
| A DFS with no `visited` mark on a graph with a cycle | Mark a node when you enter it. |
| A very deep input: a long list, a line-shaped graph, a flood fill on a 1000 x 1000 grid | Use a loop with your own `stack`. |
| A large local array such as `int a[1000000]` | Use a `vector`. Its items live outside the call stack. |

```cpp snippet
if (n == 0) return 0;                           // wrong: an odd n jumps past 0
return n + everyOtherSum(n - 2);
for (int child : children[v]) total += sizeRecursive(children, child);  // risky on a long chain
```

As a rough guide, a depth of a few thousand is fine. At about 100,000 it may crash. At 1,000,000, plan on a loop.

The program below shows both repairs. `everyOtherSum` has a base case that no argument can jump past. `subtreeSizes` replaces a recursive DFS that needs a result from the children of each node. It first lists the nodes with parents before children. Then it reads the list backwards, so every child is finished before its parent.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// n + (n - 2) + (n - 4) + ... over the positive terms. Meant for small n (it is recursive).
int everyOtherSum(int n) {
    if (n <= 0) return 0;  // also stops an odd n, which never equals 0
    return n + everyOtherSum(n - 2);
}

// Size of the subtree of v. Right answers, but one open call per level: use only on shallow trees.
int sizeRecursive(const vector<vector<int>>& children, int v) {
    int total = 1;
    for (int child : children[v]) total += sizeRecursive(children, child);
    return total;
}

// children[v] lists the children of v in a tree with root 0. Needs at least one node.
vector<int> subtreeSizes(const vector<vector<int>>& children) {
    vector<int> order = {0};
    for (int i = 0; i < (int)order.size(); i++)  // here the list is meant to grow
        for (int child : children[order[i]]) order.push_back(child);

    vector<int> size(children.size(), 1);
    for (int i = (int)order.size() - 1; i >= 0; i--)  // children come before parents
        for (int child : children[order[i]]) size[order[i]] += size[child];
    return size;
}

int main() {
    assert(everyOtherSum(5) == 9 && everyOtherSum(4) == 6 && everyOtherSum(0) == 0);
    assert(sizeRecursive({{1, 2}, {3}, {}, {}}, 0) == 4);

    assert(subtreeSizes({{}}) == vector<int>({1}));
    assert(subtreeSizes({{1, 2}, {3}, {}, {}}) == vector<int>({4, 2, 1, 1}));

    int n = 1000000;  // one long chain, risky for plain recursion
    vector<vector<int>> chain(n);
    for (int v = 0; v + 1 < n; v++) chain[v].push_back(v + 1);
    vector<int> size = subtreeSizes(chain);
    assert(size[0] == n && size[n - 1] == 1);
    cout << "All tests passed\n";
}
```

## 13. Why you get Time Limit Exceeded

| Cause | Fix |
|---|---|
| The algorithm is too slow for n. | Check the [constraints table](../01-pattern-recognition/02-constraints-tell-you-the-algorithm.md#2-the-master-table) before you code. |
| A hidden copy or loop: pass by value, `s = s + c`, `substr`, `erase` at the front, `max_element` inside a loop | Pass `const vector<int>&`, write `s += c`, move an index, keep a running maximum. See [hidden costs](../00-start-here/03-big-o-from-zero.md#14-hidden-costs). |
| BFS marks a node only when it pops it and does not skip repeats, or a graph search has no mark at all | In BFS, mark when you push. See [when to mark visited](../08-graphs/02-bfs-and-dfs.md#5-when-to-mark-visited). |
| Dijkstra processes old queue entries again | `if (d > dist[node]) continue;` |
| A memo (a table of saved answers) whose "not computed" value is also a real answer | Use a value that no answer can have, such as `-1` for counts. |
| A loop that stops making progress | Make sure every round changes the loop variables. |
| A large table is cleared or built again for each of many small queries | Prepare it once, or reset only what you touched. |
| Slow input and output in a program that reads a lot | Use [fast input and output](../00-start-here/04-cpp-stl-for-problem-solving.md#13-fast-input-and-output), and `'\n'` instead of `endl`. |
| An `unordered_map` with many colliding keys: O(1) on average, O(n) per operation in the worst case | Use a [custom hash](../02-arrays-strings-hashing/03-hash-tables-from-zero.md#10-anti-hash-attacks-and-a-custom-hash) or `map`. |

Two of these are hard to see, so here they are in code.

**The memo that never hits.** You climb from step 0 to a goal with moves of 1 or 2, and broken steps are forbidden. If the goal is broken, every answer is 0. When 0 also means "not computed", nothing is ever reused.

**The binary search that never ends.** You want the largest `r` with `r * r <= n`, and you write `lo = mid`. With `mid` rounded down, `mid` can equal `lo`, and nothing changes. For n = 10:

| Round | lo | hi | mid | mid * mid <= 10? | New lo, hi |
|---|---|---|---|---|---|
| 1 | 0 | 10 | 5 | no | 0, 4 |
| 2 | 0 | 4 | 2 | yes | 2, 4 |
| 3 | 2 | 4 | 3 | yes | 3, 4 |
| 4 | 3 | 4 | 3 | yes | 3, 4 (no change, forever) |

The fix is to round `mid` **up** when the code says `lo = mid`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Ways from step to the last step. Needs step >= 0. unset marks "not computed".
long long climbs(int step, const vector<bool>& broken, vector<long long>& memo, long long unset,
                 int& calls) {
    calls++;
    int goal = (int)broken.size() - 1;
    if (step > goal || broken[step]) return 0;
    if (step == goal) return 1;
    if (memo[step] != unset) return memo[step];
    return memo[step] = climbs(step + 1, broken, memo, unset, calls) +
                        climbs(step + 2, broken, memo, unset, calls);
}

// Returns {ways, number of calls}. broken must not be empty.
pair<long long, int> measure(const vector<bool>& broken, long long unset) {
    vector<long long> memo(broken.size(), unset);
    int calls = 0;
    long long ways = climbs(0, broken, memo, unset, calls);
    return {ways, calls};
}

// Largest r with r * r <= n, for n >= 0. Gives up after 100 rounds and returns -1.
int rootSearch(int n, bool roundUp) {
    int lo = 0, hi = n;
    for (int round = 0; round < 100; round++) {
        if (lo == hi) return lo;
        int mid = (int)(lo + ((long long)hi - lo + (roundUp ? 1 : 0)) / 2);
        if ((long long)mid * mid <= n) lo = mid;
        else hi = mid - 1;
    }
    return -1;
}

int main() {
    vector<bool> brokenGoal(21, false);
    brokenGoal[20] = true;
    assert(measure(brokenGoal, -1) == make_pair(0LL, 41));    // 1 first call + 2 for each of 20 steps
    assert(measure(brokenGoal, 0) == make_pair(0LL, 35421));  // same answer, exponential work
    assert(measure(vector<bool>(4, false), -1).first == 3);   // 1+1+1, 1+2, 2+1
    assert(measure({false, true, false, false}, -1).first == 1);
    assert(measure({false}, -1).first == 1);                  // already at the goal

    assert(rootSearch(10, false) == -1);  // stuck, as in the table
    assert(rootSearch(10, true) == 3);
    assert(rootSearch(0, true) == 0 && rootSearch(16, true) == 4);
    assert(rootSearch(INT_MAX, true) == 46340);
    cout << "All tests passed\n";
}
```

## 14. Why you get Memory Limit Exceeded

Count before you code: **memory = number of items x bytes per item**. A `char` or `bool` takes 1 byte, an `int` 4 and a `long long` 8. A common limit is 256 MB, but read the one in your problem.

| Plan | Memory | Fix |
|---|---|---|
| `int` table, 10^4 x 10^4 | 400 MB | Keep only the rows you still need. |
| `long long` table, 5000 x 5000 | 200 MB, close to the limit | Use `int` if the values fit, or keep two rows. |
| `char` table, 10^4 x 10^4 | 100 MB | If each cell is only yes or no, use `bitset` or `vector<bool>`, which usually take 1 bit per item. |
| All subsets of 25 items, each in its own `vector` | 2^25 is about 33 million vectors: hundreds of MB before any items | Handle each subset when you create it. Do not store it. |
| A BFS that can push the same node many times | The queue keeps growing | Mark the node when you push it. |
| A `vector` passed by value in a recursion d levels deep | d full copies alive at once | Pass by reference. |
| A `map` or `unordered_map` with millions of keys | Many times more than a `vector` of the same length | Use a `vector` when the keys are small integers. |

```cpp snippet
vector<vector<int>> table(n + 1, vector<int>(m + 1));  // wrong for n = m = 10^4: about 400 MB
```

The usual fix for a DP table is a **rolling row**: when row `i` reads only row `i - 1`, keep those two rows. Here it is for the [longest common subsequence](../09-dynamic-programming/07-lcs-and-edit-distance.md) (the longest string of characters that appears in both words in the same order, gaps allowed).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// O(n * m) time, O(m) extra space.
int lcsLength(const string& a, const string& b) {
    vector<int> previous(b.size() + 1, 0), current(b.size() + 1, 0);
    for (int i = 1; i <= (int)a.size(); i++) {
        for (int j = 1; j <= (int)b.size(); j++) {
            if (a[i - 1] == b[j - 1]) current[j] = previous[j - 1] + 1;
            else current[j] = max(previous[j], current[j - 1]);
        }
        swap(previous, current);  // swaps the two buffers in O(1)
    }
    return previous[b.size()];
}

int main() {
    assert(lcsLength("abcde", "ace") == 3);
    assert(lcsLength("abc", "def") == 0);
    assert(lcsLength("", "abc") == 0 && lcsLength("abc", "") == 0);
    assert(lcsLength("aaaa", "aa") == 2);  // each character is used at most once
    cout << "All tests passed\n";
}
```

The price: with only two rows, you cannot walk back through the table to rebuild the string itself.

## 15. A two-minute check before you submit

1. Which values can pass 2 * 10^9? Are those variables, and the operations that fill them, `long long`?
2. Does anything subtract from `size()`?
3. What happens with an empty input, one item and two items? Which of these do the limits allow?
4. Does every variable get a start value? Is every container new for each call?
5. Can any index be `-1` or `n`?
6. Does every divisor stay non-zero? Can a left side of `%` be negative?
7. Does a loop change the size of the container it walks over?
8. Does the comparator return `false` for equal items?
9. How deep can the recursion go?
10. Are large objects passed by reference, and are debug prints removed?

For the inputs to try, see [Edge Cases and Testing Checklist](05-edge-cases-and-testing-checklist.md).

## Practice list

Problems where these bugs often appear:

- [ ] [Sqrt(x)](https://leetcode.com/problems/sqrtx/) (LeetCode 69, Easy): `mid * mid` needs 64 bits.
- [ ] [Reverse Integer](https://leetcode.com/problems/reverse-integer/) (LeetCode 7, Medium): check for overflow before you multiply by 10.
- [ ] [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) (LeetCode 102, Medium): read the queue size once for each level.
- [ ] [Largest Number](https://leetcode.com/problems/largest-number/) (LeetCode 179, Medium): write a strict comparator, and handle an input of only zeros.
- [ ] [Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/) (LeetCode 974, Medium): make every remainder non-negative.
- [ ] [Sliding Window Median](https://leetcode.com/problems/sliding-window-median/) (LeetCode 480, Hard): do not add two large `int` values, and if you use a `multiset`, erase only one copy.

## Interview questions

<details>
<summary><strong>Q1. Why do you write mid = lo + (hi - lo) / 2?</strong></summary>

With `0 <= lo <= hi`, the sum `lo + hi` can pass the largest `int`. Signed overflow is undefined behavior in C++. The difference `hi - lo` is never larger than `hi`, so this form is safe.

</details>

<details>
<summary><strong>Q2. Your code passes on your machine but fails on the judge. What do you check?</strong></summary>

I look for undefined behavior first: an uninitialized variable, an index out of range, signed overflow or an invalid iterator. Then I look for state that stays between tests, such as a global or member container. I rebuild with warnings and library checks on, and I compare with a brute force on small random inputs.

</details>

<details>
<summary><strong>Q3. Why must a sort comparator return false for equal items?</strong></summary>

The sort assumes a strict weak ordering. If `comp(a, a)` is true, two equal items each claim to come before the other. The algorithm relies on that being impossible, so the result is undefined behavior, which can be a read past the end of the array. Therefore I write `<`, not `<=`.

</details>

<details>
<summary><strong>Q4. Your recursive DFS crashes on a large test. What do you do?</strong></summary>

I first check the base case and the visited marks. If both are right, the depth is probably too large for the call stack, for example on a graph shaped like a long line. I rewrite it as a loop with my own `stack`, which keeps its items outside the call stack. If I need results from the children, I record the visit order and process it backwards.

</details>

<details>
<summary><strong>Q5. Your solution has the right complexity but still gets Time Limit Exceeded. Why?</strong></summary>

Usually some line hides a loop, such as a vector passed by value, a `substr`, or an `erase` at the front. Other causes are a memo that never hits, a BFS that marks too late and does not skip repeats, or a loop that never ends on one input. If the slow input is tiny, I look for the endless loop first. If it is large, I count the real work in each line.

</details>
