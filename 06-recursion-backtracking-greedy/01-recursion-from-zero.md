# Recursion From Zero

> **Level:** Beginner · **Priority:** T1 · **Time:** 210 min · **Read first:** [Big-O from zero](../00-start-here/03-big-o-from-zero.md), [Stack from zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md) · **Next:** [Backtracking: subsets](02-backtracking-subsets.md)

A **recursive** function is a function that calls itself, each time on a smaller input. Trees, graphs, backtracking, divide and conquer and dynamic programming all build on this one idea.

## Quick revision

- Every recursive function needs a **base case** (an input it answers without calling itself) and a **recursive case**.
- Every call must make **progress**: its input must be closer to a base case, and must not be able to jump over it.
- Three steps: **say** what the function returns, **stop** at the smallest input, **shrink** and combine.
- **Trust the smaller call.** Check only one level: if the smaller answer is correct, is yours correct?
- Each unfinished call waits in a **frame** on the **call stack**. The last call to start is the first to finish.
- Code **before** the recursive call runs on the way down. Code **after** it runs on the way back.
- **Tail recursion:** the recursive call is the very last action. It is easy to turn into a loop. C++ does not promise to do that for you.
- **Time** = number of calls times the work in each call. **Stack space** grows with the deepest chain of open calls.
- One call on `n - 1` is O(n) calls. One call on `n / 2` is O(log n) calls. Two calls on `n - 1` are O(2^n) calls.
- If the same input is computed again and again, save the answers. This is **memoization**.
- Deep recursion causes a **stack overflow**. If the depth can reach about 100,000 or more, think about a loop, your own stack, or splitting in halves.
- Never compute the same smaller call twice. Save it in a variable.
- `gcd(a, b) = gcd(b, a % b)`, and `gcd(a, 0) = a`.
- Tower of Hanoi with n disks needs exactly `2^n - 1` moves.

## How to recognize it

Ask these four questions.

1. Can you build the answer from the answers to **smaller problems of the same kind**?
2. Is there a **smallest case** that you can answer directly?
3. Does every step move **closer** to that smallest case?
4. Is the **deepest chain of calls** short enough for the call stack?

If the first three answers are yes, you can write a recursion. The fourth tells you whether you should. A loop that walks over a million items is safe. A recursion that goes a million calls deep may crash.

### Which shape of recursion is it?

First find how the problem gets smaller. That decides the solution and its cost.

| Ask | Shape | Number of calls | Example here |
|---|---|---|---|
| Can I remove one item, one digit or one level, and solve the rest? | One call, a little smaller | About n | [P1](#p1-factorial-classic-easy), [P2](#p2-sum-of-digits-classic-easy), [P3](#p3-reverse-a-string-recursively-classic-easy) |
| Can I throw away half, or jump to a much smaller input? | One call, much smaller | About log n | [P5](#p5-greatest-common-divisor-classic-easy), [P8](#p8-powx-n-leetcode-50-medium) |
| Is a huge object built level by level, and I need only one position in it? | One call, to the parent or the matching half | The number of levels | [P9](#p9-k-th-symbol-in-grammar-leetcode-779-medium) |
| Does one answer need two or more smaller answers? | Several calls | Often exponential. Check for repeats | [P6](#p6-fibonacci-number-leetcode-509-easy), [P10](#p10-tower-of-hanoi-classic-medium) |
| Must I produce every possible result? | One call for each choice | choices ^ length | [P7](#p7-print-all-binary-strings-of-length-n-classic-medium) |

### Signal table

| Words or shape in the problem | What they tell you |
|---|---|
| "F(n) = F(n - 1) + F(n - 2)", "defined by the previous term" | The recursion is given to you. Check for repeated calls |
| "row i is built from row i - 1" | Find which part of the earlier row produced your position |
| "find the k-th symbol", and the full object is too big to build | Follow only the one branch that holds position k |
| "x to the power n", where n can be about 2 billion | Halve the exponent |
| "greatest common divisor", "largest square that tiles a rectangle" | `gcd(a, b) = gcd(b, a % b)` |
| "print all", "generate every", and n is small, about 20 or less | One call for each choice |
| "move everything", with a rule that forces an order and a spare place | Move the smaller group out of the way first, as in Tower of Hanoi |
| "nested", such as brackets inside brackets or lists inside lists | One call for each level of nesting, or an explicit stack |
| A linked list or a tree | The rest of a list is a list. A subtree is a tree |

### Not this pattern if

| You see | Use instead | Why |
|---|---|---|
| The same smaller problem appears many times, and you want a count or a best value | [Dynamic programming](../09-dynamic-programming/01-dp-from-zero.md) | Plain recursion repeats work and becomes exponential. DP saves each answer. |
| All subsets, with choices that you make and then undo | [Backtracking: subsets](02-backtracking-subsets.md) | It is recursion with a fixed habit: choose, explore, undo. |
| All orders or all groups of k items | [Backtracking: permutations and combinations](03-backtracking-permutations-combinations.md) | The choices depend on what you already used. |
| Cut the input into parts, solve each, then merge the results | [Divide and conquer](05-divide-and-conquer.md) | The main skill there is the combine step. |
| "Most recent unmatched item", one pass from left to right | [Stack from zero](../03-linked-lists-stacks-queues/05-stack-from-zero.md) | Your own stack does the job and cannot overflow the call stack. |
| A simple walk over an array that may have a million items | A plain loop | Recursion adds nothing and risks a stack overflow. |
| One local choice is always safe | [Greedy foundations](06-greedy-foundations.md) | There is no need to explore smaller problems for every choice. |
| Find a value in a sorted array | [Binary search](../04-sorting-searching/06-binary-search-basics.md) | The idea is recursive, but the usual code is a loop. |
| Questions about the shape of a binary tree | [Tree DFS problems](../07-trees/03-tree-dfs-problems.md) | It is recursion, with its own set of patterns. |

## 1. The idea in plain English

You stand in a long queue and want to know your position. You cannot see the front. So you ask the person in front of you: "What is your position?" They do not know either, so they ask the person in front of them. The question travels forward until it reaches the first person. That person knows the answer without asking: "I am number 1." Then the answers travel back. Each person adds 1 to the number they hear.

This story has the three parts of every recursion.

| In the queue | In code | Name |
|---|---|---|
| The first person just knows | Return without calling yourself | **Base case** |
| Each question goes one person closer to the front | The input gets smaller | **Progress** |
| Add 1 to the answer you hear | Build your answer from the smaller one | **Combine** |

Here is a tiny problem: **add the numbers from 1 to n.** For n = 3 the answer is `3 + 2 + 1 = 6`.

Look at it again: `3 + 2 + 1` is "3, plus the sum from 1 to 2". The problem contains a smaller copy of itself.

```text
sumTo(3) = 3 + sumTo(2)
sumTo(2) = 2 + sumTo(1)
sumTo(1) = 1 + sumTo(0)
sumTo(0) = 0                 <- base case: there is nothing to add
```

As code it is two lines.

```cpp snippet
long long sumTo(int n) {
    if (n == 0) return 0;     // base case
    return n + sumTo(n - 1);  // recursive case: a smaller input, then combine
}
```

## 2. The call stack, drawn by hand

When `sumTo(3)` calls `sumTo(2)`, it is not finished. It still has to add 3. The computer stores its value of `n` and the place to continue in a small block of memory called a **stack frame**. The frames are piled on the **call stack**. A new call puts a frame on top. A return removes the top frame.

Every call has **its own** `n`. There is one function, but several unfinished copies of its variables.

Going down, the pile grows:

```text
sumTo(3) starts   sumTo(2) starts   sumTo(1) starts   sumTo(0) starts

                                                      | n = 0 |  <- running
                                    | n = 1 |         | n = 1 |
                  | n = 2 |         | n = 2 |         | n = 2 |
| n = 3 |         | n = 3 |         | n = 3 |         | n = 3 |
```

Coming back, each frame finishes its addition and leaves:

```text
sumTo(0) returns 0    sumTo(1) returns 1    sumTo(2) returns 3    sumTo(3) returns 6
                      (1 + 0)               (2 + 1)               (3 + 3)

| n = 1 |
| n = 2 |             | n = 2 |
| n = 3 |             | n = 3 |             | n = 3 |             (empty)
```

A real program shows the same thing. Indentation shows the depth.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long sumTo(int n, int depth) {
    string indent(2 * depth, ' ');
    cout << indent << "sumTo(" << n << ") starts\n";
    long long result = 0;  // this is already the answer for the base case n == 0
    if (n > 0) result = n + sumTo(n - 1, depth + 1);
    cout << indent << "sumTo(" << n << ") returns " << result << "\n";
    return result;
}

int main() {
    assert(sumTo(3, 0) == 6);
    cout << "All tests passed\n";
}
```

```text output
sumTo(3) starts
  sumTo(2) starts
    sumTo(1) starts
      sumTo(0) starts
      sumTo(0) returns 0
    sumTo(1) returns 1
  sumTo(2) returns 3
sumTo(3) returns 6
All tests passed
```

The call that started last returns first. This is the stack rule, **last in, first out**.

## 3. Base case and progress

A **base case** is an input that the function answers without calling itself. All other inputs belong to the **recursive case**.

A base case alone is not enough. Every recursive call must **make progress** toward it. A reliable test: find a whole number that is never negative, such as the length that is left, and check that it gets **strictly smaller** in every call. Such a number cannot fall forever, so the calls must stop.

Here are four ways to get this wrong.

| Code idea | What goes wrong | Fix |
|---|---|---|
| No `if` before the recursive call | Nothing ever stops it | Add a base case |
| `if (n == 0) return;` then `f(n - 2)` | For odd n the calls go 3, 1, -1, -3: they jump over 0 | `if (n <= 0) return;` |
| `if (n == 1) return;` then `f(n / 2)`, called with 0 | `0 / 2` is 0, so the input never changes | `if (n <= 1) return;` |
| Search the range `[lo, hi]`, then call it on `[mid, hi]` | With `lo = 3, hi = 4`, `mid` is 3, so the range is the same again | After checking `mid`, call it on `[mid + 1, hi]` |

**How many base cases?** Enough to cover every input that the recursive case cannot handle. Fibonacci reads two earlier values, so it needs two: for n = 1, the recursive case would ask for `fib(-1)`.

## 4. How to trust the recursion

You do not need to follow every call in your head.

Check two things only:

1. **The base case** returns the correct answer.
2. **One step:** *if* every smaller call returns the correct answer, this call also returns the correct answer.

Why is this enough? The base case is correct by check 1. Then the input one step above it is correct by check 2. Then the next one is correct, and so on up to your input. Progress is what connects every input to a base case. In maths this argument is called **induction**.

Assuming that the smaller call is correct is often called the **leap of faith**. Example: find the largest value in a non-empty array, from index `i` to the end.

```cpp snippet
int largestFrom(const vector<int>& nums, int i) {
    if (i == (int)nums.size() - 1) return nums[i];  // one item: it is the largest
    int largestOfRest = largestFrom(nums, i + 1);   // trust this
    return max(nums[i], largestOfRest);
}
```

Check 1: with one item left, that item is the largest. Correct. Check 2: say `largestOfRest` really is the largest value after index `i`. Then the largest from `i` is either `nums[i]` or that value. Correct. No deep tracing is needed.

## 5. Writing a recursive solution in three steps

**Step 1: say what the function returns, in one full sentence.** Name every parameter. For example: "`countFrom(nums, i, target)` returns how many times `target` appears at index `i` or later."

**Step 2: write the base case.** Which input is so small that the sentence is easy to answer? Here, when `i` is past the last index, nothing is left, so the answer is 0.

**Step 3: shrink and combine.** Call the function on a smaller input. Assume that your sentence is true for it. Then do your own small piece of work. Here the smaller call counts the matches after `i`. Your piece of work is to add 1 if `nums[i]` matches.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Returns how many times target appears at index i or later.
int countFrom(const vector<int>& nums, int i, int target) {
    if (i == (int)nums.size()) return 0;  // nothing is left
    int inRest = countFrom(nums, i + 1, target);
    return inRest + (nums[i] == target ? 1 : 0);
}

// Returns the largest value at index i or later. Needs: i is a valid index.
int largestFrom(const vector<int>& nums, int i) {
    if (i == (int)nums.size() - 1) return nums[i];  // one item: it is the largest
    int largestOfRest = largestFrom(nums, i + 1);   // trust this
    return max(nums[i], largestOfRest);
}

int main() {
    assert(countFrom({4, 7, 4, 1}, 0, 4) == 2);
    assert(countFrom({}, 0, 4) == 0);        // empty array: the base case at once
    assert(countFrom({4, 7, 4, 1}, 3, 4) == 0);
    assert(largestFrom({3, 9, 2}, 0) == 9);
    assert(largestFrom({-5}, 0) == -5);      // one item
    assert(largestFrom({-5, -2, -8}, 0) == -2);  // all negative
    cout << "All tests passed\n";
}
```

Most recursions shrink the input in one of these ways. If step 3 is hard, try each.

| Input | Smaller copy | Used in |
|---|---|---|
| A number n | `n - 1` | Factorial |
| The digits of a number | `n / 10`, which drops the last digit | Sum of digits |
| An array or string | From index `i + 1` to the end | `countFrom` above |
| Both ends of a string | From `left + 1` to `right - 1` | Reverse, palindrome |
| An exponent | `n / 2` | Pow(x, n) |
| Two numbers | The smaller one and a remainder | Greatest common divisor |
| A string to build | One position fewer to fill | Binary strings |

## 6. Head recursion and tail recursion

Where you put your own work, before or after the recursive call, changes what happens.

- In **tail recursion**, the recursive call is the **last** action. After it returns, there is nothing left to do.
- In **head recursion**, the recursive call comes **first**. The real work happens on the way back.

Many functions are a mix, with work on both sides of the call.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Every recursion below needs n >= 0.

// Tail recursion: work first, call last. The work happens on the way down.
void countDown(int n, string& out) {
    if (n == 0) return;
    out += to_string(n);
    countDown(n - 1, out);
}

// Head recursion: call first, work after. The work happens on the way back.
void countUp(int n, string& out) {
    if (n == 0) return;
    countUp(n - 1, out);
    out += to_string(n);
}

// Not a tail call: the addition waits for the inner call to return.
long long sumTo(int n) {
    if (n == 0) return 0;     // base case
    return n + sumTo(n - 1);  // recursive case: a smaller input, then combine
}

// Tail form of sumTo: the partial answer travels down as a parameter.
long long sumTail(int n, long long total) {
    if (n == 0) return total;
    return sumTail(n - 1, total + n);
}

// The same steps as sumTail, written as a loop: the parameters become variables.
long long sumLoop(int n) {
    long long total = 0;
    while (n > 0) {
        total += n;
        n--;
    }
    return total;
}

int main() {
    string down, up;
    countDown(3, down);
    countUp(3, up);
    assert(down == "321");
    assert(up == "123");

    assert(sumTo(3) == 6);
    assert(sumTail(3, 0) == 6);
    assert(sumTail(0, 0) == 0);  // base case at once
    assert(sumLoop(3) == 6);
    assert(sumLoop(0) == 0);
    cout << "All tests passed\n";
}
```

The only difference between `countDown` and `countUp` is the order of two lines.

`sumTo` is not tail recursive, although the call is on its last line: the addition still waits. In `sumTail`, the addition happens **before** the call:

```text
sumTail(3, 0) -> sumTail(2, 3) -> sumTail(1, 5) -> sumTail(0, 6) -> returns 6
```

The extra parameter that carries the partial answer is called an **accumulator**. A compiler may turn tail recursion into a loop when optimization is on, but the C++ standard does not require it. So do not depend on it for deep inputs. Write the loop yourself.

## 7. Recursion trees

When a call makes more than one recursive call, the calls form a **tree**. Each box is a call, and its children are the calls it makes. Here is `fib(4)`, where `fib(n) = fib(n - 1) + fib(n - 2)`, with `fib(0) = 0` and `fib(1) = 1`. The numbers show the order in which the calls start, if the left call always runs first. C++ itself does not fix that order.

```text
                     1: fib(4)
                   /           \
           2: fib(3)            7: fib(2)
           /       \            /       \
     3: fib(2)   6: fib(1)  8: fib(1)  9: fib(0)
     /       \
 4: fib(1)  5: fib(0)
```

The computer does not run a whole row at once. It goes all the way down one branch, returns, then takes the next branch. When call 4 is running, the stack holds only the path from the top: `fib(4)`, `fib(3)`, `fib(2)`, `fib(1)`.

So the tree gives you both costs:

- **Time:** count **all** the boxes, and multiply by the work inside one box. Here there are 9 boxes.
- **Space:** count the boxes on the **longest path** from the top down. Here that is 4.

| Calls made by each call | Input becomes | Total calls | Deepest chain |
|---|---|---|---|
| 1 | `n - 1` | O(n) | O(n) |
| 1 | `n / 2` | O(log n) | O(log n) |
| 2 | `n / 2` | O(n) | O(log n) |
| 2 | `n - 1` | O(2^n) | O(n) |

The table assumes O(1) work in each box. [Big-O from zero](../00-start-here/03-big-o-from-zero.md) shows how to add up the work level by level when each box also runs a loop.

## 8. Stack overflow and limits

The call stack has a fixed, fairly small size. It is often about 8 MB on Linux and 1 or 2 MB on Windows by default, and each online judge sets its own. If too many frames pile up, the program crashes. This is a **stack overflow**. A judge usually reports it as a runtime error. It is not a C++ exception that you can catch.

Three things cause it:

1. A missing or unreachable base case. The depth has no end.
2. A correct recursion on a large input, such as a depth of 1,000,000.
3. Large frames. A local `int buffer[10000]` takes about 40 KB in **every** open call.

The safe depth depends on the frame size and the machine, so treat this only as a rough guide.

| Deepest chain | What to do |
|---|---|
| A few thousand, with small frames | Recursion is fine |
| About 100,000 | It may work or crash. Tell the interviewer about the risk |
| 1,000,000 or more | Plan on a loop, your own stack, or a shallower shape |

A **shallower shape** often means splitting in halves. To add a million numbers, "first item plus the rest" needs a million frames. "Left half plus right half" still makes O(n) calls, but at most 21 frames are open at once.

## 9. Recursion vs iteration

**Iteration** means repeating with a loop. Any recursion can be rewritten with loops and, if needed, your own `stack`.

| | Recursion | Iteration |
|---|---|---|
| Best for | Trees, nested data, trying all choices, divide and conquer | Walking over a line of items, simple counting |
| Extra memory | One frame for each level of depth | Often O(1), or your own stack |
| Main risk | Stack overflow | Messy bookkeeping when the problem branches |

How to convert:

- **Tail recursion** becomes a `while` loop, as in `sumLoop`.
- **A simple chain**, where each answer needs the one before, becomes a loop that starts at the base case and goes up.
- **Branching recursion** usually needs your own stack that holds the unfinished work. Its memory is on the **heap** (the large general memory of the program), so it can grow much bigger than the call stack.

This program shows the shallow shape and your own stack.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Sum of nums[lo..hi-1]. Needs lo < hi. deepest records the longest chain of calls.
long long sumHalves(const vector<int>& nums, int lo, int hi, int depth, int& deepest) {
    deepest = max(deepest, depth);
    if (hi - lo == 1) return nums[lo];
    int mid = lo + (hi - lo) / 2;
    return sumHalves(nums, lo, mid, depth + 1, deepest) +
           sumHalves(nums, mid, hi, depth + 1, deepest);
}

// Fibonacci without recursion: the stack holds the calls that still have to be done.
long long fibWithStack(int n) {
    stack<int> pending;
    pending.push(n);
    long long total = 0;
    while (!pending.empty()) {
        int k = pending.top();
        pending.pop();
        if (k < 2) {
            total += k;  // base case: add its value to the answer
        } else {
            pending.push(k - 1);
            pending.push(k - 2);
        }
    }
    return total;
}

int main() {
    vector<int> ones(1000000, 1);
    int deepest = 0;
    assert(sumHalves(ones, 0, (int)ones.size(), 1, deepest) == 1000000);
    assert(deepest == 21);  // 2^20 is the first power of two that reaches a million

    deepest = 0;
    assert(sumHalves({7}, 0, 1, 1, deepest) == 7);
    assert(deepest == 1);

    assert(fibWithStack(0) == 0);
    assert(fibWithStack(1) == 1);
    assert(fibWithStack(10) == 55);
    cout << "All tests passed\n";
}
```

`fibWithStack` cannot overflow the call stack, but it is still exponential. Changing recursion into a stack does not remove repeated work. Saving answers does. It is also easy here only because the results are simply added. In general, each stack entry must also remember where to continue.

## 10. Mutual recursion and the Ackermann function

**Mutual recursion** means that functions call each other: `a` calls `b`, and `b` calls `a`. The toy example: a number n >= 0 is even if it is 0, or if `n - 1` is odd. It is odd if it is not 0 and `n - 1` is even.

```text
isEven(3) -> isOdd(2) -> isEven(1) -> isOdd(0) = false
```

A real use is reading nested text. An expression holds terms, and a term may hold a whole expression in brackets. So their functions call each other in a circle, as in the calculator in [Stacks for expressions](../03-linked-lists-stacks-queues/06-stack-expressions-and-parentheses.md).

The **Ackermann function** is a famous recursion where one argument is itself a recursive call. For m, n >= 0:

```text
A(0, n) = n + 1
A(m, 0) = A(m - 1, 1)                when m > 0
A(m, n) = A(m - 1, A(m, n - 1))      when m > 0 and n > 0

A(1, 1) = A(0, A(1, 0)) = A(0, A(0, 1)) = A(0, 2) = 3
```

It always stops: each recursive call makes `m` smaller, or keeps `m` and makes `n` smaller. But it grows incredibly fast. `A(1, n) = n + 2`, `A(2, n) = 2n + 3`, `A(3, n) = 2^(n + 3) - 3`, and `A(4, 2) = 2^65536 - 3`, a number with 19,729 digits. The lesson: "it stops" does not mean "it finishes in your lifetime". The **inverse Ackermann function** reverses it and grows very slowly. It appears in the running time of [Union-Find](../08-graphs/07-union-find.md).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool isOdd(int n);  // declared early, because isEven uses it

bool isEven(int n) {  // needs n >= 0
    if (n == 0) return true;
    return isOdd(n - 1);
}

bool isOdd(int n) {  // needs n >= 0
    if (n == 0) return false;
    return isEven(n - 1);
}

// Only for tiny inputs: m <= 3 with a small n.
int ackermann(int m, int n) {
    if (m == 0) return n + 1;
    if (n == 0) return ackermann(m - 1, 1);
    return ackermann(m - 1, ackermann(m, n - 1));
}

int main() {
    assert(isEven(0));
    assert(!isEven(3));
    assert(isOdd(3));
    assert(ackermann(1, 1) == 3);
    assert(ackermann(2, 3) == 9);   // 2 * 3 + 3
    assert(ackermann(3, 3) == 61);  // 2^6 - 3
    cout << "All tests passed\n";
}
```

## 11. Solved problems

### P1. Factorial (Classic, Easy)

**Problem:** Return `n!`, the product `1 * 2 * ... * n`. By definition `0! = 1`. Here `0 <= n <= 20`, because `21!` does not fit in `long long`.

**Example:** `n = 4` gives `24`, because `4 * 3 * 2 * 1 = 24`.

**Pattern:** Recursion

**How to recognize it:** The definition contains itself: `n! = n * (n - 1)!`. When a definition looks like this, the code is a copy of the definition.

**Key idea:** The function returns `n!`. For `n <= 1` the answer is 1. Otherwise trust `factorial(n - 1)` and multiply by `n`.

**Dry run:** on `n = 4`.

| Step | Running call | What happens | Open calls after the step |
|---|---|---|---|
| 1 | `factorial(4)` | needs `factorial(3)` | 4 |
| 2 | `factorial(3)` | needs `factorial(2)` | 4, 3 |
| 3 | `factorial(2)` | needs `factorial(1)` | 4, 3, 2 |
| 4 | `factorial(1)` | base case, returns 1 | 4, 3, 2 |
| 5 | `factorial(2)` | `2 * 1`, returns 2 | 4, 3 |
| 6 | `factorial(3)` | `3 * 2`, returns 6 | 4 |
| 7 | `factorial(4)` | `4 * 6`, returns 24 | none |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Needs 0 <= n <= 20.
long long factorial(int n) {
    if (n <= 1) return 1;  // covers both 0! and 1!
    return n * factorial(n - 1);
}

int main() {
    assert(factorial(4) == 24);
    assert(factorial(0) == 1);
    assert(factorial(1) == 1);
    assert(factorial(13) == 6227020800LL);            // already too big for int
    assert(factorial(20) == 2432902008176640000LL);  // the largest that fits
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because there are n calls with one multiplication each (one call when n is 0). O(n) space for the call stack.

**Edge cases:** `n = 0` must give 1. With `if (n == 1)` as the only base case, 0 would run forever. A negative n has no factorial.

**Follow-up:** "What if n is 100,000?" The exact value is enormous. Usually you are asked for it modulo `1,000,000,007`, which means the remainder after dividing by it. Then use a loop and take the remainder after each multiplication, which also avoids a deep recursion.

### P2. Sum of Digits (Classic, Easy)

**Problem:** Return the sum of the decimal digits of a number `n >= 0`.

**Example:** `n = 4729` gives `22`, because `4 + 7 + 2 + 9 = 22`.

**Pattern:** Recursion

**How to recognize it:** A number without its last digit is a smaller number of the same kind. `n % 10` is the last digit and `n / 10` is all the others.

**Key idea:** `sumDigits(4729) = 9 + sumDigits(472)`. A number below 10 is its own digit sum.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Needs n >= 0. For a negative n, % would give negative digits.
int sumDigits(long long n) {
    if (n < 10) return (int)n;
    return (int)(n % 10) + sumDigits(n / 10);
}

int main() {
    assert(sumDigits(4729) == 22);
    assert(sumDigits(0) == 0);
    assert(sumDigits(7) == 7);
    assert(sumDigits(1000000) == 1);                    // zeros in the middle and end
    assert(sumDigits(999999999999999999LL) == 162);     // eighteen nines
    cout << "All tests passed\n";
}
```

**Complexity:** O(d) time and O(d) stack space, where d is the number of digits. d is about log10(n).

**Edge cases:** `n = 0`, and numbers with zeros inside.

**Follow-up:** "Repeat until one digit is left." Call the function again on its own result while the result is 10 or more. For `4729`: 22, then 4. This is [Add Digits](https://leetcode.com/problems/add-digits/) (LeetCode 258, Easy).

### P3. Reverse a String Recursively (Classic, Easy)

**Problem:** Reverse a string in place, using recursion and no loop.

**Example:** `"hello"` becomes `"olleh"`.

**Pattern:** Recursion, Two pointers: opposite ends

**How to recognize it:** After you swap the two end characters, they are finished. What is left in the middle is the same problem, only shorter.

**Brute force:** For a non-empty `s`, return `reversed(s.substr(1)) + s[0]`. It is correct, but each level builds new strings as long as the rest, so it costs O(n^2) time.

**Key idea:** Keep two indexes, `left` and `right`. Swap, then recurse on `left + 1` and `right - 1`. Stop when the range has fewer than two characters.

**Dry run:** on `s = "hello"`.

| Call `(left, right)` | Action | s after |
|---|---|---|
| (0, 4) | swap `h` and `o` | `oellh` |
| (1, 3) | swap `e` and `l` | `olleh` |
| (2, 2) | `left >= right`, stop | `olleh` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Reverses s[left..right].
void reverseRange(string& s, int left, int right) {
    if (left >= right) return;  // zero or one character is already reversed
    swap(s[left], s[right]);
    reverseRange(s, left + 1, right - 1);
}

string reversed(string s) {
    reverseRange(s, 0, (int)s.size() - 1);  // the cast keeps -1 for an empty string
    return s;
}

int main() {
    assert(reversed("hello") == "olleh");
    assert(reversed("") == "");
    assert(reversed("a") == "a");
    assert(reversed("abcd") == "dcba");  // even length: the indexes cross
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, for about n / 2 calls with one swap each. O(n) stack space.

**Edge cases:** the empty string, where `right` starts at -1. For an even length, `left` passes `right` without ever being equal, so the test must be `>=` and not `==`.

**Follow-up:** "Do it with O(1) extra space", as in [Reverse String](https://leetcode.com/problems/reverse-string/) (LeetCode 344, Easy). The function is tail recursive, so replace it with `while (left < right)`.

### P4. Check a Palindrome Recursively (Classic, Easy)

**Problem:** A **palindrome** reads the same forwards and backwards. Return true if a string is a palindrome.

**Example:** `"abba"` is true. `"abca"` is false: the ends match, but `b` and `c` do not.

**Pattern:** Recursion, Two pointers: opposite ends

**How to recognize it:** A string is a palindrome exactly when its two ends match **and** the part between them is a palindrome. The definition contains itself.

**Key idea:** There are two base cases. Nothing or one character left means true. Two different ends mean false, and you can stop at once.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

bool isPalindromeRange(const string& s, int left, int right) {
    if (left >= right) return true;         // every pair has matched
    if (s[left] != s[right]) return false;  // one bad pair decides it
    return isPalindromeRange(s, left + 1, right - 1);
}

bool isPalindrome(const string& s) {
    return isPalindromeRange(s, 0, (int)s.size() - 1);
}

int main() {
    assert(isPalindrome("abba"));
    assert(!isPalindrome("abca"));
    assert(isPalindrome(""));
    assert(isPalindrome("x"));
    assert(isPalindrome("racecar"));  // odd length: the middle letter needs no partner
    assert(!isPalindrome("abcda"));   // only the outer pair matches
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because there are at most about n / 2 calls. O(n) stack space.

**Edge cases:** empty and one-character strings are palindromes.

**Follow-up:** "Ignore case, spaces and punctuation", as in [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) (LeetCode 125, Easy). If `s[left]` is not a letter or digit, recurse on `left + 1`. Do the same for `right`. Compare with `tolower`. Long inputs make a loop safer there.

### P5. Greatest Common Divisor (Classic, Easy)

**Problem:** Return the largest whole number that divides both `a` and `b` with no remainder. Here `a, b >= 0`, and they are not both 0.

**Example:** `gcd(48, 18) = 6`, because 6 divides both and no larger number does.

**Pattern:** Recursion, Number theory

**How to recognize it:** "Greatest common divisor", or a hidden form of it: the largest equal groups, or the largest square tile that fits a rectangle exactly.

**Brute force:** Try every number from `min(a, b)` down to 1. That is O(min(a, b)) divisions, too slow for numbers like 10^12.

**Key idea:** `gcd(a, b) = gcd(b, a % b)`. This is **Euclid's algorithm**. To see why, write `a = q * b + r`, where `r = a % b`.

- If d divides `a` and `b`, it also divides `r = a - q * b`.
- If d divides `b` and `r`, it also divides `a = q * b + r`.

So both pairs have exactly the same common divisors, and therefore the same greatest one. The second number gets smaller in every call, because `r < b`. When it reaches 0, the answer is `a`.

**Dry run:** on `a = 48`, `b = 18`.

| Call | `a % b` | Next call |
|---|---|---|
| `gcd(48, 18)` | 12 | `gcd(18, 12)` |
| `gcd(18, 12)` | 6 | `gcd(12, 6)` |
| `gcd(12, 6)` | 0 | `gcd(6, 0)` |
| `gcd(6, 0)` | not computed | base case, returns 6 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long gcdOf(long long a, long long b) {
    if (b == 0) return a;  // every number divides 0
    return gcdOf(b, a % b);
}

int main() {
    assert(gcdOf(48, 18) == 6);
    assert(gcdOf(18, 48) == 6);  // wrong order: the first call swaps them
    assert(gcdOf(7, 0) == 7);
    assert(gcdOf(0, 5) == 5);
    assert(gcdOf(17, 5) == 1);   // no common divisor except 1
    assert(gcdOf(1000000000000LL, 600000000000LL) == 200000000000LL);
    cout << "All tests passed\n";
}
```

**Complexity:** O(log(min(a, b))) time and stack space when both are positive. After the possible first swap, the larger number at least halves every two calls: a remainder `a % b` with `a >= b` is always smaller than `a / 2`.

**Edge cases:** one number is 0; `a < b`; equal numbers.

**Follow-up:** "And the least common multiple?" It is `a / gcd(a, b) * b`. Divide first, so that the middle value stays small. C++17 also has `std::gcd` and `std::lcm` in `<numeric>`. More uses are in [Number basics](../11-math-geometry-games/01-number-basics.md).

### P6. Fibonacci Number ([LeetCode 509](https://leetcode.com/problems/fibonacci-number/), Easy)

**Problem:** `F(0) = 0`, `F(1) = 1`, and every later number is the sum of the two before it. Return `F(n)` for `0 <= n <= 30`.

**Example:** `n = 4` gives `3`, from the sequence `0, 1, 1, 2, 3`.

**Pattern:** Recursion, 1D DP

**How to recognize it:** The formula is recursive, and it uses **two** smaller answers. Two calls mean a branching tree, so always ask: do the branches repeat the same inputs?

**Brute force:** Write the formula as it is: `if (n < 2) return n; return fib(n - 1) + fib(n - 2);`. The tree in section 7 computes `fib(2)` twice. The repeats grow fast: `fib(30)` makes 2,692,537 calls. The time is O(2^n) as a safe upper limit. It passes here only because n is tiny.

**Key idea:** There are only n + 1 **different** inputs. Save each answer the first time. This is **memoization**.

**Dry run:** with a memo, `n = 4`. Each call asks for `fib(n - 1)` first.

| Step | Call | Result | memo for n = 2, 3, 4 |
|---|---|---|---|
| 1 | `fib(4)` starts | needs `fib(3)` | -, -, - |
| 2 | `fib(3)` starts | needs `fib(2)` | -, -, - |
| 3 | `fib(2)` starts | needs `fib(1)` and `fib(0)` | -, -, - |
| 4 | `fib(1)`, `fib(0)` | base cases: 1 and 0 | -, -, - |
| 5 | `fib(2)` ends | 1, saved | 1, -, - |
| 6 | `fib(3)` calls `fib(1)`, then ends | 1 + 1 = 2, saved | 1, 2, - |
| 7 | `fib(4)` calls `fib(2)` | read from the memo: 1 | 1, 2, - |
| 8 | `fib(4)` ends | 2 + 1 = 3, saved | 1, 2, 3 |

The plain version makes 9 calls for n = 4. The memo version makes 7.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    int solve(int n, vector<int>& memo) {
        if (n < 2) return n;                // two base cases: F(0) = 0, F(1) = 1
        if (memo[n] != -1) return memo[n];  // already solved
        int previous = solve(n - 1, memo);  // own line: runs first
        memo[n] = previous + solve(n - 2, memo);
        return memo[n];
    }

public:
    int fib(int n) {
        vector<int> memo(n + 1, -1);  // -1 means not computed yet
        return solve(n, memo);
    }
};

// The same answers from the bottom up: keep only the last two values.
int fibLoop(int n) {
    int current = 0, next = 1;
    for (int i = 0; i < n; i++) {
        int sum = current + next;
        current = next;
        next = sum;
    }
    return current;
}

int main() {
    Solution solution;
    assert(solution.fib(4) == 3);
    assert(solution.fib(0) == 0);
    assert(solution.fib(1) == 1);
    assert(solution.fib(30) == 832040);
    for (int n = 0; n <= 30; n++) assert(fibLoop(n) == solution.fib(n));
    cout << "All tests passed\n";
}
```

**Complexity:** With the memo, O(n) time, because each value from 2 to n is computed once. O(n) space for the memo and the stack. `fibLoop` is O(n) time and O(1) space.

**Edge cases:** `n = 0` and `n = 1` return before the memo is read.

**Follow-up:** "Make it faster for huge n." The answer is then asked modulo a number. With a 2 by 2 matrix and halving, it takes O(log n) steps: [Matrix exponentiation](../11-math-geometry-games/05-matrix-exponentiation.md). The step from memo to loop is explained in [Dynamic programming from zero](../09-dynamic-programming/01-dp-from-zero.md).

### P7. Print All Binary Strings of Length n (Classic, Medium)

**Problem:** Return every string of length `n` made of `0` and `1`, in increasing order. Here n is small, at most about 20.

**Example:** `n = 2` gives `["00", "01", "10", "11"]`.

**Pattern:** Recursion, Backtracking: subsets

**How to recognize it:** "Generate all", a tiny n, and each position has a few choices. Nested loops do not work, because their number would depend on n. Recursion gives one level for each position.

**Key idea:** "`build` adds every string that starts with `current`." If `current` has length n, save it. Otherwise try `0` as the next character, then `1`. After each try, **remove** the character, so that `current` is as it was before.

```text
                  ""
            /            \
         "0"              "1"
        /    \           /    \
     "00"    "01"     "10"    "11"      <- saved at the bottom
```

**Dry run:** on `n = 2`, first half of the tree.

| Action | `current` after | Saved so far |
|---|---|---|
| add `0` | `0` | none |
| add `0` | `00` | `00` |
| remove | `0` | `00` |
| add `1` | `01` | `00`, `01` |
| remove | `0` | `00`, `01` |
| remove | empty | `00`, `01` |

The same steps under `1` then save `10` and `11`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void build(int n, string& current, vector<string>& out) {
    if ((int)current.size() == n) {
        out.push_back(current);  // a copy of the finished string
        return;
    }
    for (char bit : {'0', '1'}) {
        current.push_back(bit);  // choose
        build(n, current, out);  // explore
        current.pop_back();      // undo, so the next choice starts clean
    }
}

vector<string> binaryStrings(int n) {
    string current;
    vector<string> out;
    build(n, current, out);
    return out;
}

int main() {
    assert((binaryStrings(2) == vector<string>{"00", "01", "10", "11"}));
    assert((binaryStrings(0) == vector<string>{""}));  // one string: the empty one

    vector<string> big = binaryStrings(10);
    assert(big.size() == 1024);
    assert(is_sorted(big.begin(), big.end()));
    assert(set<string>(big.begin(), big.end()).size() == 1024);  // no repeats
    cout << "All tests passed\n";
}
```

**Complexity:** O(n * 2^n) time, because the tree has about 2 * 2^n boxes, and each of the 2^n strings costs n to copy. O(n) extra space for the stack and `current`, plus O(n * 2^n) for the output.

**Edge cases:** `n = 0` has exactly one answer, the empty string, not zero answers.

**Follow-up:** "No two 1s next to each other." Try `1` only if `current` is empty or ends in `0`. This "choose, explore, undo" habit is the core of [Backtracking: subsets](02-backtracking-subsets.md).

### P8. Pow(x, n) ([LeetCode 50](https://leetcode.com/problems/powx-n/), Medium)

**Problem:** Compute `x` to the power `n`. The exponent can be any `int`, also negative. If x is 0, then n is positive.

**Example:** `x = 2.0, n = 10` gives `1024.0`. `x = 2.0, n = -2` gives `0.25`, which is `1 / 4`.

**Pattern:** Recursion, Divide and conquer

**How to recognize it:** You must apply the same multiplication a huge number of times. `|n|` can be about 2 billion, so even O(n) is too slow. That calls for halving.

**Brute force:** Multiply by x, `|n|` times. O(|n|) time. As a recursion on `n - 1` it would also overflow the stack.

**Key idea:** `x^10 = x^5 * x^5`. Compute the half **once** and square it. If n is odd, multiply by one more x. For a negative n, use `1 / x` and `-n`. Store `-n` in a `long long`, because `-(-2147483648)` does not fit in an `int`.

**Dry run:** on `x = 2, n = 10`. The calls go down from exponent 10 to 0, then return from the bottom.

| Exponent | `half` received | Odd? | Returns |
|---|---|---|---|
| 0 | none, base case | no | 1 |
| 1 | 1 | yes | 1 * 1 * 2 = 2 |
| 2 | 2 | no | 2 * 2 = 4 |
| 5 | 4 | yes | 4 * 4 * 2 = 32 |
| 10 | 32 | no | 32 * 32 = 1024 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    double power(double x, long long n) {  // n >= 0
        if (n == 0) return 1.0;
        double half = power(x, n / 2);  // one call, used twice
        return (n % 2 == 0) ? half * half : half * half * x;
    }

public:
    double myPow(double x, int n) {
        long long exponent = n;  // wider type, so that negating it is safe
        if (exponent < 0) {
            x = 1 / x;
            exponent = -exponent;
        }
        return power(x, exponent);
    }
};

bool close(double a, double b) { return fabs(a - b) < 1e-9; }

int main() {
    Solution solution;
    assert(close(solution.myPow(2.0, 10), 1024.0));
    assert(close(solution.myPow(2.1, 3), 9.261));
    assert(close(solution.myPow(2.0, -2), 0.25));
    assert(close(solution.myPow(-2.0, 3), -8.0));  // odd power keeps the sign
    assert(close(solution.myPow(5.0, 0), 1.0));
    assert(close(solution.myPow(-1.0, INT_MIN), 1.0));  // the hardest exponent, and it is even
    assert(close(solution.myPow(2.0, INT_MIN), 0.0));   // too small for a double: 0
    cout << "All tests passed\n";
}
```

**Complexity:** O(log |n|) time, because the exponent is halved in each call. O(log |n|) stack space, at most 33 frames.

**Edge cases:** `n = 0`; `n = INT_MIN`; a negative `x`.

**Follow-up:** "Do it with O(1) space." Loop over the bits of the exponent: square x at each step, and multiply it into the answer when the current bit is 1. The same method with a remainder is in [Modular arithmetic](../11-math-geometry-games/03-modular-arithmetic.md).

### P9. K-th Symbol in Grammar ([LeetCode 779](https://leetcode.com/problems/k-th-symbol-in-grammar/), Medium)

**Problem:** Row 1 is `0`. Each next row replaces every `0` with `01` and every `1` with `10`. Return symbol number `k` (counting from 1) of row `n`. Here `n <= 30` and `1 <= k <= 2^(n - 1)`.

**Example:** `n = 4, k = 6` gives `0`.

```text
row 1:  0
row 2:  0 1
row 3:  0 1 1 0
row 4:  0 1 1 0 1 0 0 1
                  ^ position 6
```

**Pattern:** Recursion

**How to recognize it:** Each row is built from the row before by a fixed rule. The rows double in size, but you need only **one** symbol. So follow only the part that produces it.

**Brute force:** Build row n. It has 2^(n - 1) symbols, which is over 500 million for n = 30. That costs too much time and memory.

**Key idea:** Each symbol has a **parent** in the row above, at position `(k + 1) / 2`. A parent gives two children. The first child (odd k) equals the parent. The second child (even k) is the opposite. This holds for both rules, `0 -> 01` and `1 -> 10`.

**Dry run:** on `n = 4, k = 6`. First go up to row 1, then come back down.

| Row | k | Parent position | k is | Symbol (filled on the way back) |
|---|---|---|---|---|
| 4 | 6 | 3 | even | opposite of 1 = **0** |
| 3 | 3 | 2 | odd | same as 1 = 1 |
| 2 | 2 | 1 | even | opposite of 0 = 1 |
| 1 | 1 | none | base case | 0 |

Read the last column from the bottom up.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int kthGrammar(int n, int k) {
        if (n == 1) return 0;  // row 1 is just "0"
        int parent = kthGrammar(n - 1, (k + 1) / 2);
        return (k % 2 == 1) ? parent : 1 - parent;  // the second child is flipped
    }
};

int main() {
    Solution solution;
    assert(solution.kthGrammar(4, 6) == 0);
    assert(solution.kthGrammar(1, 1) == 0);
    assert(solution.kthGrammar(30, 1 << 29) == 1);  // last symbol of row 30: 29 flips

    string row = "0";  // compare with really building the small rows
    for (int n = 1; n <= 12; n++) {
        for (int k = 1; k <= (int)row.size(); k++) assert(solution.kthGrammar(n, k) == row[k - 1] - '0');
        string next;
        for (char c : row) next += (c == '0') ? "01" : "10";
        row = next;
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time and O(n) stack space, with one call for each row.

**Edge cases:** `n = 1`; `k = 1`, which is always 0; the last position of a row.

**Follow-up:** "Without recursion?" Write `k - 1` in binary. Each 1 bit is one step where you were a second child, so one flip. The answer is 1 when the number of 1 bits is odd: `__builtin_parity(k - 1)` in GCC. For k = 6, `k - 1 = 101`, two 1 bits, answer 0. See [Bit manipulation](../05-core-patterns/17-bit-manipulation.md).

### P10. Tower of Hanoi (Classic, Medium)

**Problem:** There are three pegs A, B and C. Peg A holds n disks, with the largest at the bottom. Move all of them to C. Move one top disk at a time, and never put a larger disk on a smaller one. Return the list of moves.

**Example:** `n = 2` needs 3 moves: A to B, A to C, B to C. The small disk waits on B while the large one moves.

**Pattern:** Recursion

**How to recognize it:** The largest disk can move only when all the smaller ones are out of the way, together on the spare peg. Moving that smaller group is the same puzzle with n - 1 disks.

**Key idea:** "`solve(n, from, to, spare)` moves the top n disks from `from` to `to`." It has three steps.

1. Move n - 1 disks from `from` to `spare`.
2. Move the largest of the n disks from `from` to `to`.
3. Move the n - 1 disks from `spare` to `to`.

The pegs **change roles** in the smaller calls. Do not trace them in your head. Trust the sentence.

**Dry run:** on `n = 3`. Disk 1 is the smallest. Each peg is listed from bottom to top.

| Move | Disk | From, to | A | B | C |
|---|---|---|---|---|---|
| start | | | 3 2 1 | | |
| 1 | 1 | A to C | 3 2 | | 1 |
| 2 | 2 | A to B | 3 | 2 | 1 |
| 3 | 1 | C to B | 3 | 2 1 | |
| 4 | 3 | A to C | | 2 1 | 3 |
| 5 | 1 | B to A | 1 | 2 | 3 |
| 6 | 2 | B to C | 1 | | 3 2 |
| 7 | 1 | A to C | | | 3 2 1 |

Moves 1 to 3 are step 1, move 4 is step 2, and moves 5 to 7 are step 3.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

void solve(int n, char from, char to, char spare, vector<pair<char, char>>& moves) {
    if (n == 0) return;  // no disks, nothing to do
    solve(n - 1, from, spare, to, moves);
    moves.push_back({from, to});  // the largest of these n disks
    solve(n - 1, spare, to, from, moves);
}

vector<pair<char, char>> hanoi(int n) {
    vector<pair<char, char>> moves;
    solve(n, 'A', 'C', 'B', moves);
    return moves;
}

// Plays the moves on real stacks and checks every rule.
bool solvesPuzzle(int n, const vector<pair<char, char>>& moves) {
    vector<int> pegs[3];
    for (int disk = n; disk >= 1; disk--) pegs[0].push_back(disk);
    for (auto [from, to] : moves) {
        vector<int>& source = pegs[from - 'A'];
        vector<int>& target = pegs[to - 'A'];
        if (source.empty()) return false;
        if (!target.empty() && target.back() < source.back()) return false;
        target.push_back(source.back());
        source.pop_back();
    }
    return (int)pegs[2].size() == n;
}

int main() {
    assert((hanoi(2) == vector<pair<char, char>>{{'A', 'B'}, {'A', 'C'}, {'B', 'C'}}));
    for (int n = 0; n <= 10; n++) {
        vector<pair<char, char>> moves = hanoi(n);
        assert((int)moves.size() == (1 << n) - 1);
        assert(solvesPuzzle(n, moves));
    }
    cout << "All tests passed\n";
}
```

**Complexity:** O(2^n) time, because the number of moves is `M(n) = 2 * M(n - 1) + 1` with `M(0) = 0`, which is `2^n - 1`. O(n) stack space, plus O(2^n) for the list of moves.

**Edge cases:** `n = 0` means no moves.

**Follow-up:** "Can it be done in fewer moves?" No. Assume that n - 1 disks need at least `M(n - 1)` moves. Before the first move of the largest disk, the other n - 1 disks must all be on one other peg, which takes at least `M(n - 1)` moves. After its last move to C, they are again together on another peg and must reach C, at least `M(n - 1)` more. With the largest disk's own move, that is at least `2 * M(n - 1) + 1`.

## Common pitfalls

1. **A base case that can be skipped.** `if (n == 0) return 0;` with a call `f(n - 2)` never stops for odd n. Calling it with a negative number is the same trap. Use `if (n <= 0)`.

2. **Forgetting to return the recursive result.** In `if (x > 9) sumDigits(x / 10);` the answer is thrown away. If a function that returns a value reaches its end without `return`, the behavior is undefined (anything can happen). Write `return` on every path, and compile with `-Wall`.

3. **No real progress.** `return f(n--);` passes the **old** value of n, so the next call gets the same input. Write `f(n - 1)`.

4. **Computing the same call twice.** `return power(x, n / 2) * power(x, n / 2);` makes two calls on half the size. The total goes from O(log n) to O(n). Save the result in `half`.

5. **Copying containers on every call.** A parameter `vector<int> nums` or `s.substr(1)` copies the data at each level, which can add up to O(n^2) time and space. Pass `const vector<int>&` and an index.

6. **A global or `static` variable for the result.** It keeps its value between two test cases, so the second answer is wrong. Return the value, or pass a local variable by reference.

7. **Overflow inside the recursion.** `n * factorial(n - 1)` with `int` breaks at `13!`. Negating `INT_MIN` breaks too. Use `long long`.

## Practice list

- [ ] [Power of Two](https://leetcode.com/problems/power-of-two/) (LeetCode 231, Easy): if n is even and positive, ask about `n / 2`.
- [ ] [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) (LeetCode 206, Easy): reverse the rest first, then fix one link.
- [ ] [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) (LeetCode 21, Easy): take the smaller head, then merge what is left.
- [ ] [Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/) (LeetCode 24, Medium): swap the first two and recurse on the third.
- [ ] [Find the Winner of the Circular Game](https://leetcode.com/problems/find-the-winner-of-the-circular-game/) (LeetCode 1823, Medium): solve for n - 1 players, then shift the position by k.
- [ ] [Find Kth Bit in Nth Binary String](https://leetcode.com/problems/find-kth-bit-in-nth-binary-string/) (LeetCode 1545, Medium): like P9, k is in the left part, the middle, or the mirrored and flipped right part.
- [ ] [Count Good Numbers](https://leetcode.com/problems/count-good-numbers/) (LeetCode 1922, Medium): count the choices, then use halving powers with a remainder.
- [ ] [Elimination Game](https://leetcode.com/problems/elimination-game/) (LeetCode 390, Medium): after one pass a half-size copy is left, read from the other end.
- [ ] [Find the K-th Character in String Game II](https://leetcode.com/problems/find-the-k-th-character-in-string-game-ii/) (LeetCode 3307, Hard): find which half holds k at each level and count the shifts.

## Interview questions

<details>
<summary><strong>Q1. How do you convince yourself that a recursive function is correct?</strong></summary>

I check the base cases first. Then I assume that every call on a smaller input returns the right answer, and I check that the current call builds the right answer from it. Last, I check that every call moves toward a base case and cannot jump over it. This is a proof by induction.

</details>

<details>
<summary><strong>Q2. How much memory does a recursion use?</strong></summary>

One stack frame for each call that is open at the same moment. So the stack space grows with the depth of the recursion tree, not with the total number of calls. Plain recursive Fibonacci takes exponential time but only O(n) space.

</details>

<details>
<summary><strong>Q3. What is tail recursion? Can you rely on C++ to optimize it?</strong></summary>

A call is a tail call when nothing is left to do after it returns. Such a function can be rewritten as a loop that reuses the same variables. Compilers often do this when optimization is on, but the C++ standard does not promise it. If the depth can be large, I write the loop myself.

</details>

<details>
<summary><strong>Q4. Why is plain recursive Fibonacci slow, and how do you fix it?</strong></summary>

It solves the same inputs again and again, so the number of calls grows exponentially. There are only n + 1 different inputs, so I save each answer in a memo, which gives O(n) time. If I fill the values from the bottom up and keep only the last two, the space drops to O(1).

</details>

<details>
<summary><strong>Q5. When would you replace recursion with a loop or your own stack?</strong></summary>

When the depth can be very large, such as a graph shaped like a line with hundreds of thousands of nodes. A simple chain becomes a plain loop. A branching recursion needs an explicit stack, which can grow much further than the call stack. The time complexity usually stays the same.

</details>
