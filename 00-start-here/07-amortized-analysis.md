# Amortized Analysis

> **Level:** Intermediate · **Priority:** T2 · **Time:** 180 min · **Read first:** [Big-O From Zero](03-big-o-from-zero.md) · **Next:** [How to Recognize Any Problem](../01-pattern-recognition/01-how-to-recognize-any-problem.md)

Some operations are cheap almost every time and very expensive once in a while. **Amortized analysis** finds the true total cost of a long run of such operations. You need it to defend answers such as "this loop inside a loop is still O(n)". The end of the chapter collects a few other analysis tools that interviewers sometimes ask about.

## Quick revision

- **Amortized cost** is a guaranteed bound on the total of any sequence of operations, shared out per operation. No luck and no random input is involved.
- "O(1) amortized" means any m operations, starting from an empty structure, cost O(m) in total. One single operation may still be slow.
- **Aggregate method:** count the total cost of m operations directly, then divide by m.
- **Accounting method:** charge each operation a fixed fee. Save the extra as coins on items. The coins pay for expensive steps. The saved total must never go below zero.
- **Potential method:** pick a number `Phi` that describes the state. `amortized = actual + Phi_after - Phi_before`. If `Phi` starts at 0 and is never negative, total actual <= total amortized.
- **Stack with multipop:** each item is pushed once and popped at most once. O(1) amortized. `Phi` = stack size.
- **Binary counter:** n increments from zero flip fewer than 2n bits. `Phi` = number of 1 bits. Add decrement and the bound is lost.
- **Dynamic table:** double when full. Halve when only **one quarter** is used. Halving at one half **thrashes**: it resizes again and again.
- **Look for:** something that moves only one way, or an item that can be removed only once.
- **Amortized** averages over operations. **Average case** averages over inputs. **Expected** averages over the algorithm's own random choices.
- **Where it appears:** `vector::push_back`, a queue from two stacks, monotonic stack, sliding window, Union-Find, splay trees.
- `log(n!)` is Theta(n log n). `o` is "strictly slower growth", and little-omega is "strictly faster growth".
- **Linearity of expectation:** `E[X + Y] = E[X] + E[Y]`, even when X and Y depend on each other. Hiring problem: about ln n hires. Coupon collector: about n ln n draws.
- **Las Vegas:** always correct, running time is random. **Monte Carlo:** running time is limited, the answer may be wrong with small probability.
- **Adversary argument:** an opponent answers your questions in the worst consistent way, which proves that every algorithm needs many questions.

## How to recognize it

Ask these four questions about the code or the data structure. If all four answers are yes, use amortized analysis.

1. Does one operation have a cost that swings a lot, usually cheap and sometimes expensive?
2. Do you care about the **total** of many operations, and not about the slowest single one?
3. Can the expensive step happen only after many cheap steps have prepared it?
4. Does the bound hold for **every** input, without any randomness?

Then find the **budget** in four steps:

1. Point at the expensive step, such as an inner `while` or a resize.
2. Ask what it uses up: items on a stack, 1 bits, free slots, or positions to the right of an index.
3. Ask how much of that can ever be created by m operations.
4. That number limits all the expensive steps together. Add the fixed work of each operation.

For a monotonic stack: the `while` uses up stacked items, and n elements create at most n of them. So the total is O(n).

| What you see | What it means | What you can say |
|---|---|---|
| A `while` loop inside a `for` loop, and its index never goes back | The index has a budget of n moves | O(n) total |
| "each element is pushed once and popped at most once" | Pops cannot be more than pushes | O(1) amortized per element |
| An array or hash table that doubles when full | Resizes are rare and their sizes add up to O(n) | O(1) amortized for the resizing |
| A queue built from two stacks, with a refill only when one side is empty | Each item moves across once | O(1) amortized per operation |
| "design a class" where one method sometimes cleans up many old items | An item can be cleaned up only once | O(1) amortized |
| Deleted items stay in a heap until they reach the top | Each item leaves the heap at most once | Each push pays for its own later removal |
| `next()` on a tree iterator that sometimes walks a long path | Over a full walk, each node enters and leaves the stack once | O(1) amortized per `next()` |
| A follow-up asking for "amortized O(1)" | Some single calls are allowed to be slow | Postpone work, then do it in a batch |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| Every single request must be fast, as in a game frame or a trading system | A structure with a worst-case bound, or `reserve` the memory early | Amortized cost allows one slow call. |
| A hash map lookup is fast "because keys spread out" | Say "O(1) on average". See [Hash Tables From Zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) | This depends on the hash values, not on a total over operations. |
| A random pivot or a random choice makes it fast | Expected cost. See [Randomized Algorithms](../11-math-geometry-games/06-randomized-algorithms.md) | The bound averages over coin flips. |
| The inner index starts again from the beginning in every outer round | Count it as a normal [nested loop](03-big-o-from-zero.md) | Nothing is used up, so there is no shared budget. |
| It is fast for "typical" or random input only | Average-case analysis | A bad input can make every operation slow. |
| An undo, a decrement or an old version can bring back the expensive state | Count again. You often need a worst-case structure | The same expensive step can happen many times, with no new cheap steps to pay for it. |
| Recursion that splits a problem into parts | [Recursion trees and the Master theorem](03-big-o-from-zero.md), or [Akra-Bazzi](#akra-bazzi) below | There is one call tree, not a sequence of operations on a structure. |

Which of the three methods should you use? They prove the same kind of bound. Pick the one that is easiest to explain.

```mermaid
flowchart TD
    A["Expensive operations are rare"] --> B{"Can you count the total work directly?"}
    B -->|"Yes: each item is removed once"| C["Aggregate method"]
    B -->|"Not easily"| D{"Can you point at an item that pays later?"}
    D -->|Yes| E["Accounting method: put coins on items"]
    D -->|"No: cost depends on the whole shape"| F["Potential method: choose a function Phi"]
```

## 1. Why the cost of one operation can mislead

Think of washing dishes. You put each plate in the sink, which takes no time. On Sunday you wash them all, which takes an hour. Someone who watches only Sunday would say "dishes take an hour". But each plate is washed once, so the cost **per plate** is small.

Here is the same thing in code. Take a stack with one extra operation, `multiPop(k)`, which removes up to k items from the top.

```text
push, push, push, push, push, multiPop(5)
cost:  1     1     1     1     1        5      total 10
```

A careless analysis goes like this. "I do n operations. One `multiPop` can cost n. So the total is O(n^2)." The statement "at most n^2" is true, but it is far too high. You cannot pop an item that you never pushed. So all the pops together are at most the number of pushes. The total for n operations is at most 2n.

The mistake was to multiply the number of operations by the worst cost of one operation. The operations cannot all be expensive.

**Definitions.**

- The **actual cost** is the real number of basic steps of one operation.
- The **worst-case cost** is the largest actual cost a single operation can have.
- An **amortized cost** is a number you assign to each operation so that, for **every** sequence of operations from the starting state, the actual total is never more than the assigned total.

So "push, pop and multiPop are O(1) amortized" means: any m of these operations, starting with an empty stack, take O(m) time in total.

| Term | What is averaged | Can one input make every operation slow? |
|---|---|---|
| Worst case | Nothing: it is the slowest single operation | It already assumes the worst |
| Average case | Many possible inputs | Yes |
| Expected | The random choices inside the algorithm | No, but bad luck can |
| Amortized | The operations of one sequence | No: the total is guaranteed |

[Big-O From Zero](03-big-o-from-zero.md) introduces this idea with the doubling array. This chapter goes further.

## 2. The two running examples

All three methods are shown on the same two structures. First meet them.

### 2.1 A stack with multipop

The stack has these operations:

- `push(x)` puts x on top.
- `pop()` removes and returns the top item.
- `top()` reads the top item.
- `multiPop(k)` removes `min(k, size)` items and returns how many it removed. Here k is 0 or more.

**Cost model:** one unit for each item pushed or popped. A call that removes nothing, such as `top()` or `multiPop` on an empty stack, still takes a fixed amount of time. That adds at most one unit per call, so it never changes an O(1) answer. The tables leave it out.

The program prints the state after every operation. The random test in `main()` also checks the two facts that sections 3 and 5 prove.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class MultiPopStack {
    vector<int> items;

public:
    void push(int value) { items.push_back(value); }

    int top() const {
        if (items.empty()) throw out_of_range("top on an empty stack");
        return items.back();
    }

    int pop() {
        int value = top();
        items.pop_back();
        return value;
    }

    int multiPop(int k) {
        int removed = 0;
        while (removed < k && !items.empty()) {  // stop early when nothing is left
            items.pop_back();
            removed++;
        }
        return removed;
    }

    int size() const { return (int)items.size(); }
    bool empty() const { return items.empty(); }

    string show() const {
        string text = "[";
        for (int i = 0; i < size(); i++) text += (i > 0 ? ", " : "") + to_string(items[i]);
        return text + "]";
    }
};

int main() {
    MultiPopStack s;
    long long total = 0;
    auto report = [&](const string& name, int cost) {
        total += cost;
        cout << name << string(14 - name.size(), ' ') << "cost " << cost << "  total " << total
             << "  " << s.show() << "\n";
    };
    for (int value = 1; value <= 3; value++) {
        s.push(value);
        report("push(" + to_string(value) + ")", 1);
    }
    report("multiPop(2)", s.multiPop(2));
    for (int value = 4; value <= 6; value++) {
        s.push(value);
        report("push(" + to_string(value) + ")", 1);
    }
    report("multiPop(10)", s.multiPop(10));  // asks for more than there is
    report("multiPop(3)", s.multiPop(3));    // empty stack
    assert(total == 12);                     // 6 pushes, so at most 12
    assert(s.empty());

    bool threw = false;
    try {
        s.pop();
    } catch (const out_of_range&) {
        threw = true;
    }
    assert(threw);

    // Random operations, compared with std::stack.
    mt19937 rng(1);
    MultiPopStack mine;
    stack<int> model;
    long long actualTotal = 0, pushes = 0;
    for (int step = 0; step < 20000; step++) {
        int before = mine.size(), actual = 0, choice = rng() % 10;
        if (choice < 7) {
            int value = rng() % 100;
            mine.push(value);
            model.push(value);
            actual = 1;
            pushes++;
        } else if (choice < 9) {
            if (!model.empty()) {
                assert(mine.pop() == model.top());
                model.pop();
                actual = 1;
            }
        } else {
            int k = rng() % 30;
            actual = mine.multiPop(k);
            assert(actual == min(k, (int)model.size()));
            for (int i = 0; i < actual; i++) model.pop();
        }
        actualTotal += actual;
        assert(mine.size() == (int)model.size());
        if (!model.empty()) assert(mine.top() == model.top());
        assert(actual + mine.size() - before <= 2);  // potential method, Phi = size
        assert(actualTotal <= 2 * pushes);           // aggregate method
    }
    cout << "All tests passed\n";
}
```

```text output
push(1)       cost 1  total 1  [1]
push(2)       cost 1  total 2  [1, 2]
push(3)       cost 1  total 3  [1, 2, 3]
multiPop(2)   cost 2  total 5  [1]
push(4)       cost 1  total 6  [1, 4]
push(5)       cost 1  total 7  [1, 4, 5]
push(6)       cost 1  total 8  [1, 4, 5, 6]
multiPop(10)  cost 4  total 12  []
multiPop(3)   cost 0  total 12  []
All tests passed
```

**Complexity:** `push` is O(1) amortized, because it uses a `vector`. `pop` and `top` are O(1). `multiPop(k)` is O(min(k, size)) in the worst case and O(1) amortized. The space is O(n), where n is the largest size reached.

### 2.2 A binary counter

A **bit** is a 0 or a 1. The counter is a row of w bits (w is the width) that stores a number in binary. To add 1, start at the right. Turn every 1 into 0 until you meet a 0. Turn that 0 into 1.

```text
  0 1 1 1     the number 7
+       1
  1 0 0 0     the number 8: three 1s became 0, one 0 became 1, so 4 flips
```

If every bit is 1, they all become 0 and the counter starts again from zero.

**Cost model:** one unit for each bit flipped. One increment can flip all w bits. So a careless bound for n increments is n * w.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class BinaryCounter {
    vector<int> bits;  // bits[0] is the rightmost bit

    // Flips the run of bits equal to runBit at the right end, then one more bit.
    int step(int runBit) {
        int flips = 0, i = 0;
        while (i < (int)bits.size() && bits[i] == runBit) {
            bits[i] = 1 - runBit;
            flips++;
            i++;
        }
        if (i < (int)bits.size()) {  // false only when the counter wraps around
            bits[i] = runBit;
            flips++;
        }
        return flips;
    }

public:
    explicit BinaryCounter(int width) : bits(width, 0) {}  // width from 1 to 64

    int increment() { return step(1); }  // returns the number of flips
    int decrement() { return step(0); }

    int ones() const { return (int)count(bits.begin(), bits.end(), 1); }

    unsigned long long value() const {
        unsigned long long result = 0;
        for (int i = (int)bits.size() - 1; i >= 0; i--) result = result * 2 + bits[i];
        return result;
    }

    string show() const {
        string text;
        for (int i = (int)bits.size() - 1; i >= 0; i--) text += char('0' + bits[i]);
        return text;
    }
};

int main() {
    BinaryCounter counter(4);
    int total = 0;
    for (int n = 1; n <= 8; n++) {
        int flips = counter.increment();
        total += flips;
        cout << "increment " << n << "  " << counter.show() << "  flips " << flips << "  total "
             << total << "  ones " << counter.ones() << "\n";
    }
    assert(total == 15);  // less than 2 * 8
    assert(counter.decrement() == 4 && counter.show() == "0111");

    // Going back and forth over this border costs 4 flips every single time.
    for (int round = 0; round < 5; round++) {
        assert(counter.increment() == 4);
        assert(counter.decrement() == 4);
    }

    BinaryCounter small(3);
    int smallTotal = 0;
    for (int n = 0; n < 8; n++) smallTotal += small.increment();
    assert(smallTotal == 14 && small.value() == 0);           // 8 + 4 + 2, and it wrapped
    assert(small.decrement() == 3 && small.show() == "111");  // wraps the other way

    BinaryCounter big(16);
    long long flipsSoFar = 0;
    for (int n = 1; n <= 60000; n++) {
        int before = big.ones();
        int flips = big.increment();
        flipsSoFar += flips;
        assert(flips + big.ones() - before == 2);          // potential method
        assert(flipsSoFar == 2 * n - __builtin_popcount(n));  // aggregate method, exact
    }

    // Random increments and decrements, compared with a 10-bit number.
    mt19937 rng(2);
    BinaryCounter mine(10);
    unsigned model = 0;
    for (int i = 0; i < 20000; i++) {
        unsigned old = model;
        int flips;
        if (rng() % 2) {
            flips = mine.increment();
            model = (model + 1) % 1024;
        } else {
            flips = mine.decrement();
            model = (model + 1023) % 1024;  // the same as subtracting 1
        }
        assert(mine.value() == model);
        assert(flips == __builtin_popcount(old ^ model));  // exactly the bits that differ
    }
    cout << "All tests passed\n";
}
```

```text output
increment 1  0001  flips 1  total 1  ones 1
increment 2  0010  flips 2  total 3  ones 1
increment 3  0011  flips 1  total 4  ones 2
increment 4  0100  flips 3  total 7  ones 1
increment 5  0101  flips 1  total 8  ones 2
increment 6  0110  flips 2  total 10  ones 2
increment 7  0111  flips 1  total 11  ones 3
increment 8  1000  flips 4  total 15  ones 1
All tests passed
```

**Complexity:** one `increment` is O(w) in the worst case and O(1) amortized, if you only increment and start from zero. With mixed increments and decrements, the amortized cost can be O(w). `value`, `ones` and `show` are O(w). The space is O(w).

## 3. Method 1: aggregate

**Aggregate** means "all together". Find an upper limit T for the total cost of any n operations. The amortized cost is then T / n.

**Stack with multipop.** Every pop, from `pop` or `multiPop`, removes an item that some `push` added. Each item can be removed only once. So:

```text
total cost = pushes + pops <= pushes + pushes <= 2n
```

The amortized cost is 2n / n = 2, which is O(1).

**Binary counter.** Do not ask how much one increment costs. Ask how often each bit flips. The rightmost bit flips every time. The next one flips every 2nd time. The one after it flips every 4th time.

| Bit (0 is rightmost) | Flips on | Flips in 8 increments |
|---|---|---|
| 0 | every increment | 8 |
| 1 | every 2nd | 4 |
| 2 | every 4th | 2 |
| 3 | every 8th | 1 |
| **Total** | | **15** |

For n increments, bit i flips `floor(n / 2^i)` times. (`floor` means "round down".) The total is less than `n * (1 + 1/2 + 1/4 + ...)`, and the sum in the brackets never reaches 2. So n increments from zero cost less than 2n, for any width.

**What if the counter does not start at zero?** If it starts with b bits equal to 1, then n increments cost at most 2n + b. This is O(n) when n is at least as large as w.

## 4. Method 2: accounting

Think of a prepaid card. You pay the same small fee for each operation. Cheap operations leave money over. Expensive operations spend the saved money.

The rules:

1. Give each type of operation a **fee**. The fee is its amortized cost.
2. If the fee is more than the actual cost, save the extra as **coins**. Say which item holds each coin.
3. If the actual cost is more than the fee, spend coins.
4. Prove that you never need a coin that is not there. Then the total actual cost is at most the total fees.

**Stack with multipop.** `push` pays 2 coins. One pays for the push. The other is left on the item, like a coin on a plate. `pop` and `multiPop` pay nothing, because each item they remove carries the coin for its own removal. Every item in the stack holds one coin, so the savings equal the stack size and never go below zero.

**Binary counter.** Each increment pays 2 coins. An increment turns **at most one** bit from 0 into 1. One coin pays for that flip. The other coin stays on the new 1. Later, turning that 1 back into 0 is paid by its own coin. So the long chain of resets is free.

| Increment | Bits after | Actual flips | Fee | Coins saved after |
|---|---|---|---|---|
| 1 | 0001 | 1 | 2 | 1 |
| 2 | 0010 | 2 | 2 | 1 |
| 3 | 0011 | 1 | 2 | 2 |
| 4 | 0100 | 3 | 2 | 1 |
| 5 | 0101 | 1 | 2 | 2 |
| 6 | 0110 | 2 | 2 | 2 |
| 7 | 0111 | 1 | 2 | 3 |
| 8 | 1000 | 4 | 2 | 1 |

The saved coins always equal the number of 1 bits. At increment 8, the actual cost is 4: the fee gives 2, and 2 come from the savings (3 becomes 1).

## 5. Method 3: potential

The accounting method puts coins on items. The potential method keeps one number for the whole structure, like the energy stored in a stretched spring. That number is called the **potential**, written `Phi` (say "fie").

You choose a function `Phi(state)`. Then you define:

```text
amortized cost = actual cost + Phi(after) - Phi(before)
```

Add this up over a whole sequence. All the middle values of `Phi` appear once with a plus and once with a minus, so they cancel:

```text
sum of amortized = sum of actual + Phi(end) - Phi(start)
```

So if `Phi(end) >= Phi(start)`, the actual total is at most the amortized total. The easy way to guarantee this: choose `Phi` so that it is 0 at the start and never negative.

**Stack with multipop:** `Phi = number of items`.

| Operation | Actual | Phi before, after | Amortized |
|---|---|---|---|
| push(1) | 1 | 0, 1 | 2 |
| push(2) | 1 | 1, 2 | 2 |
| push(3) | 1 | 2, 3 | 2 |
| multiPop(2) | 2 | 3, 1 | 0 |
| push(4) | 1 | 1, 2 | 2 |
| push(5) | 1 | 2, 3 | 2 |
| push(6) | 1 | 3, 4 | 2 |
| multiPop(10) | 4 | 4, 0 | 0 |
| multiPop(3) | 0 | 0, 0 | 0 |
| **Total** | **12** | | **12** |

In general, a push costs 1 + 1 = 2. A multipop that removes r items costs r - r = 0.

**Binary counter:** `Phi = number of 1 bits`. Say an increment turns t ones into zeros and then one zero into a one. The actual cost is t + 1. `Phi` changes by 1 - t. The amortized cost is (t + 1) + (1 - t) = **2**. If the counter wraps, no new 1 appears: the cost is t - t = 0.

**How to choose Phi.** Find the expensive operation and ask what has piled up before it. Make `Phi` measure that pile. Then `Phi` is high just before the expensive step and falls during it. The fall pays the bill. Items waiting to be popped, 1 bits waiting to be cleared, and used slots waiting to be copied are all such piles.

| Method | You prove | Best when | Weak point |
|---|---|---|---|
| Aggregate | The total of n operations | The total is easy to count | Gives one number for all types of operation |
| Accounting | Saved coins never go below zero | You can say which item will pay | You must find a good fee |
| Potential | `Phi` never falls below its start | The cost depends on the whole shape | Finding `Phi` can be hard |

## 6. A table that grows and shrinks

A **dynamic table** is an array that changes its own size, like `vector`. **Size** is the number of items. **Capacity** is the number of slots. The **load** is size divided by capacity.

Growing is the known part: when the table is full, double the capacity and copy the items. [Big-O From Zero](03-big-o-from-zero.md) shows why n pushes copy fewer than 2n items. The new question is what to do after many pops. If the table never shrinks, a few items can sit in a huge block of memory.

### Why halving at one half thrashes

The first idea is: "double when full, halve when only half full". Start with a full table of 4 items, then repeat `push`, `pop`.

```text
start      [1, 2, 3, 4]
push(5)    [1, 2, 3, 4, 5, _, _, _]    full, so grow to 8: 4 copies
pop()      [1, 2, 3, 4]                half full, so shrink to 4: 4 copies
push(5)    [1, 2, 3, 4, 5, _, _, _]    4 copies
pop()      [1, 2, 3, 4]                4 copies
```

Every operation copies the whole table. With n items, m such operations copy about n * m items. This is called **thrashing**: the structure spends its time resizing, again and again.

Changing the rule to "shrink when **less than** half full" does not help. Start right after the first `push(5)`, with 5 items in 8 slots. Now repeat `pop, pop, push, push`. The second `pop` shrinks the table and the second `push` grows it again. That is two resizes in every four operations. One item of slack is not enough.

### The fix: shrink at one quarter

- **Grow:** before a push into a full table, double the capacity.
- **Shrink:** after a pop, if size is at most capacity / 4, halve the capacity. (A table with capacity 1 is never shrunk.)

Why does it work? Look at the table just after any resize. It is about **half full**. So it is far from both limits. If the new capacity is C:

- To grow again, you need about C/2 more pushes.
- To shrink again, you need about C/4 more pops.

The next resize copies at most C items. So many cheap operations must happen first, and they can pay for it. A thermostat works the same way: it turns the heater on at one temperature and off at a higher one, so it does not click on and off all the time.

In accounting terms: let `push` pay 3 coins (1 to write, 2 saved) and `pop` pay 2 coins (1 to remove, 1 saved). Take a table with capacity 8 that has just resized to hold 4 items. Filling it needs 4 more pushes, which save 8 coins: enough to copy 8 items. Emptying it to 2 items needs 2 pops, which save 2 coins: enough to copy 2 items.

### The proof with potential

A resize is cheap to pay for if `Phi` is large when the table is full or nearly empty, and 0 when it is half full.

```text
if size >= capacity / 2:   Phi = 2 * size - capacity
if size <  capacity / 2:   Phi = capacity / 2 - size
```

(Here `capacity / 2` is exact, so it can be 0.5.)

- Half full: `Phi = 0`.
- Full, capacity c: `Phi = c`. That pays for copying c items.
- One quarter full: `Phi = c / 4`. That pays for copying c / 4 items.
- `Phi` is never negative, and an empty table with no memory has `Phi = 0`.

The actual cost is 1 (write or remove one item) plus the number of items copied. The table shows the largest case of each kind:

| Operation | Actual | Change of Phi | Amortized |
|---|---|---|---|
| Push, no resize, at least half full | 1 | +2 | 3 |
| Push into a full table of capacity c (c at least 1) | c + 1 | from c to 2, so 2 - c | 3 |
| Pop, no resize, from half full or less | 1 | +1 | 2 |
| Pop that shrinks a table of capacity c (c at least 4) | 1 + c/4 | from c/4 - 1 to 0 | 2 |

The other cases are cheaper. For example, a pop from a table that stays at least half full has amortized cost 1 - 2 = -1. A negative value is fine, because only the sum matters. So every push has amortized cost at most 3, and every pop at most 2. Therefore **any m operations on an empty table cost at most 3m**.

The space is also under control: while the table holds at least one item, the capacity is less than 4 times the size.

### Full implementation

The constructor argument chooses the shrink rule: the table shrinks when the size is at most `capacity / divisor`. The default 4 is the correct rule. 2 is there only to show thrashing. Do not pass a value below 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class DynamicTable {
    int* data = nullptr;
    int count = 0;         // size
    int slots = 0;         // capacity
    int shrinkDivisor;     // shrink when count <= slots / shrinkDivisor
    long long copied = 0;  // items copied by all resizes

    void resize(int newSlots) {
        int* fresh = new int[newSlots];
        for (int i = 0; i < count; i++) fresh[i] = data[i];
        copied += count;
        delete[] data;
        data = fresh;
        slots = newSlots;
    }

    void check(int index) const {
        if (index < 0 || index >= count) throw out_of_range("bad index");
    }

public:
    explicit DynamicTable(int divisor = 4) : shrinkDivisor(divisor) {}
    ~DynamicTable() { delete[] data; }
    DynamicTable(const DynamicTable&) = delete;  // two owners would free one block twice
    DynamicTable& operator=(const DynamicTable&) = delete;

    void pushBack(int value) {
        if (count == slots) resize(slots == 0 ? 1 : slots * 2);
        data[count++] = value;
    }

    int popBack() {
        if (count == 0) throw out_of_range("popBack on an empty table");
        int value = data[--count];
        // The gap between "full" and "one quarter" is what stops thrashing.
        if (slots > 1 && count <= slots / shrinkDivisor) resize(slots / 2);
        return value;
    }

    int get(int index) const { check(index); return data[index]; }
    void set(int index, int value) { check(index); data[index] = value; }
    int back() const { return get(count - 1); }  // throws when empty
    int size() const { return count; }
    int capacity() const { return slots; }
    bool empty() const { return count == 0; }
    long long totalCopied() const { return copied; }

    double potential() const {
        return 2 * count >= slots ? 2.0 * count - slots : slots / 2.0 - count;
    }

    string show() const {
        string text = "[";
        for (int i = 0; i < slots; i++) {
            if (i > 0) text += ", ";
            text += i < count ? to_string(data[i]) : string("_");
        }
        return text + "]";
    }
};

// Starts with 4 items, then does push, pop 100 times. Returns the items copied by those 200 calls.
long long copiesAtTheBorder(int divisor) {
    DynamicTable table(divisor);
    for (int i = 1; i <= 4; i++) table.pushBack(i);
    long long before = table.totalCopied();
    for (int round = 0; round < 100; round++) {
        table.pushBack(5);
        table.popBack();
    }
    return table.totalCopied() - before;
}

int main() {
    DynamicTable table;
    auto report = [&](const string& name, long long before) {
        printf("%-8s copied %lld  Phi %-3g  %s\n", name.c_str(), table.totalCopied() - before,
               table.potential(), table.show().c_str());
    };
    auto push = [&](int value) {
        long long before = table.totalCopied();
        table.pushBack(value);
        report("push(" + to_string(value) + ")", before);
    };
    auto pop = [&]() {
        long long before = table.totalCopied();
        table.popBack();
        report("pop()", before);
    };
    for (int value = 1; value <= 5; value++) push(value);
    pop();
    push(5);
    for (int i = 0; i < 5; i++) pop();
    assert(table.empty() && table.capacity() == 1);

    bool threw = false;
    try {
        table.popBack();
    } catch (const out_of_range&) {
        threw = true;
    }
    assert(threw);

    assert(copiesAtTheBorder(2) == 800);  // 4 copies in each of the 200 calls
    assert(copiesAtTheBorder(4) == 4);    // only the first push grows

    // Random test against vector, with long phases of growing and of shrinking.
    mt19937 rng(3);
    DynamicTable mine;
    vector<int> model;
    long long cost = 0, pushes = 0, pops = 0;
    for (int step = 0; step < 40000; step++) {
        bool growingPhase = (step / 2000) % 2 == 0;
        bool doPush = model.empty() || (int)(rng() % 10) < (growingPhase ? 8 : 2);
        double phiBefore = mine.potential();
        long long copiedBefore = mine.totalCopied();
        if (doPush) {
            int value = rng() % 1000;
            mine.pushBack(value);
            model.push_back(value);
            pushes++;
        } else {
            assert(mine.popBack() == model.back());
            model.pop_back();
            pops++;
        }
        long long actual = 1 + mine.totalCopied() - copiedBefore;
        cost += actual;
        assert(actual + mine.potential() - phiBefore <= (doPush ? 3 : 2));
        assert(mine.potential() >= 0);
        assert(cost <= 3 * pushes + 2 * pops);
        assert(mine.size() == (int)model.size() && mine.size() <= mine.capacity());
        assert(mine.capacity() <= 1 || mine.size() > mine.capacity() / 4);
        if (!model.empty()) {
            int index = rng() % model.size();
            assert(mine.get(index) == model[index]);
            int value = rng() % 1000;
            mine.set(index, value);
            model[index] = value;
            assert(mine.back() == model.back());
        }
    }
    cout << "All tests passed\n";
}
```

```text output
push(1)  copied 0  Phi 1    [1]
push(2)  copied 1  Phi 2    [1, 2]
push(3)  copied 2  Phi 2    [1, 2, 3, _]
push(4)  copied 0  Phi 4    [1, 2, 3, 4]
push(5)  copied 4  Phi 2    [1, 2, 3, 4, 5, _, _, _]
pop()    copied 0  Phi 0    [1, 2, 3, 4, _, _, _, _]
push(5)  copied 0  Phi 2    [1, 2, 3, 4, 5, _, _, _]
pop()    copied 0  Phi 0    [1, 2, 3, 4, _, _, _, _]
pop()    copied 0  Phi 1    [1, 2, 3, _, _, _, _, _]
pop()    copied 2  Phi 0    [1, 2, _, _]
pop()    copied 1  Phi 0    [1, _]
pop()    copied 0  Phi 0.5  [_]
All tests passed
```

**Complexity:** `get`, `set`, `back`, `size`, `capacity` and `empty` are O(1). `pushBack` and `popBack` are O(1) amortized and O(n) in the worst case. The space is O(n).

**What about `std::vector`?** `push_back` is O(1) amortized, and the C++ standard guarantees it. `pop_back` never shrinks the capacity, so it cannot thrash. If you want the memory back, `shrink_to_fit()` asks for it, but the library is allowed to ignore the request.

## 7. Where amortized bounds appear

| Structure or technique | Bound | What pays for the expensive step | Chapter |
|---|---|---|---|
| `vector::push_back` | O(1) amortized | The pushes since the last resize | [Arrays From Zero](../02-arrays-strings-hashing/01-arrays-from-zero.md) |
| Hash table that rehashes | O(1) amortized for resizing, on top of O(1) on average per lookup | The inserts since the last rehash | [Hash Tables From Zero](../02-arrays-strings-hashing/03-hash-tables-from-zero.md) |
| Queue from two stacks | O(1) amortized per operation | Each item moves across once | [Queue From Zero](../03-linked-lists-stacks-queues/07-queue-from-zero.md) |
| Monotonic stack and monotonic queue | O(n) for the whole array | Each item is removed at most once | [Monotonic Stack](../05-core-patterns/12-monotonic-stack.md), [Monotonic Queue](../05-core-patterns/13-monotonic-queue.md) |
| Variable sliding window | O(n) pointer moves | `left` only moves forward | [Sliding Window: Variable Size](../05-core-patterns/05-sliding-window-variable.md) |
| KMP failure table | O(n) | The match length rises by at most 1 per character, so all its falls together are at most n | [KMP](../10-string-algorithms/02-kmp.md) |
| In-order walk with an explicit stack | O(1) amortized per `next()` | Each node is pushed and popped once | [Iterators](../13-design-problems/03-iterators.md) |
| Lazy deletion from a heap | O(log n) amortized per operation | Each pushed item is popped at most once | [Two Heaps](../05-core-patterns/15-two-heaps.md), [Dijkstra](../08-graphs/08-dijkstra.md) |
| Union-Find | Almost O(1) amortized | `find` shortens the paths it walks | [Union-Find](../08-graphs/07-union-find.md) |
| Splay tree | O(log n) amortized | Each access reshapes the long path | [Splay Trees and Treaps](../07-trees/09-splay-tree-and-treap.md) |
| Fibonacci heap `decreaseKey` | O(1) amortized | Marked nodes, in the potential function | [Advanced Heaps](../07-trees/12-advanced-heaps.md) |

### Queue from two stacks

New items go into the stack `in`. Items leave from the stack `out`. When `out` is empty and you need the front, pour all of `in` into `out`. Pouring reverses the order, so the oldest item ends up on top.

**Cost model:** one unit for each push or pop on either stack.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class TwoStackQueue {
    vector<int> in, out;  // the top of each stack is at the back

    void refill() {
        if (!out.empty()) return;  // pouring now would break the order
        while (!in.empty()) {
            out.push_back(in.back());
            in.pop_back();
            cost += 2;
        }
    }

public:
    long long cost = 0;  // stack pushes and pops so far

    void push(int value) {
        in.push_back(value);
        cost++;
    }

    int peek() {
        if (empty()) throw out_of_range("empty queue");
        refill();
        return out.back();
    }

    int pop() {
        int value = peek();
        out.pop_back();
        cost++;
        return value;
    }

    bool empty() const { return in.empty() && out.empty(); }
    int size() const { return (int)(in.size() + out.size()); }

    string show() const {  // both stacks are printed from bottom to top
        auto text = [](const vector<int>& v) {
            string result = "[";
            for (int i = 0; i < (int)v.size(); i++) result += (i ? ", " : "") + to_string(v[i]);
            return result + "]";
        };
        return "in " + text(in) + "  out " + text(out);
    }
};

int main() {
    TwoStackQueue q;
    q.push(1);
    cout << "push(1)  " << q.show() << "  cost " << q.cost << "\n";
    q.push(2);
    cout << "push(2)  " << q.show() << "  cost " << q.cost << "\n";
    assert(q.pop() == 1);  // pours both items first
    cout << "pop()    " << q.show() << "  cost " << q.cost << "\n";
    q.push(3);
    cout << "push(3)  " << q.show() << "  cost " << q.cost << "\n";
    assert(q.pop() == 2);  // 2 is older than 3, and no pour is needed
    cout << "pop()    " << q.show() << "  cost " << q.cost << "\n";
    assert(q.peek() == 3 && q.size() == 1);
    assert(q.pop() == 3);
    cout << "pop()    " << q.show() << "  cost " << q.cost << "\n";
    assert(q.empty() && q.cost == 12);  // 3 items, 4 units each

    mt19937 rng(4);
    TwoStackQueue mine;
    queue<int> model;
    long long pushes = 0;
    for (int step = 0; step < 20000; step++) {
        if (model.empty() || rng() % 2) {
            int value = rng() % 100;
            mine.push(value);
            model.push(value);
            pushes++;
        } else {
            assert(mine.peek() == model.front());
            assert(mine.pop() == model.front());
            model.pop();
        }
        assert(mine.size() == (int)model.size());
        assert(mine.cost <= 4 * pushes);
    }
    cout << "All tests passed\n";
}
```

```text output
push(1)  in [1]  out []  cost 1
push(2)  in [1, 2]  out []  cost 2
pop()    in []  out [2]  cost 7
push(3)  in [3]  out [2]  cost 8
pop()    in [3]  out []  cost 9
pop()    in []  out []  cost 12
All tests passed
```

**The proof in two ways.** Aggregate: each item is pushed to `in`, popped from `in`, pushed to `out` and popped from `out`, at most once each. So n items cost at most 4n. Potential: let `Phi = 2 * (size of in)`. A push costs 1 + 2 = 3. A pop that pours s items costs (2s + 1) - 2s = 1.

**Complexity:** `push`, `empty` and `size` do O(1) work (`push` is amortized, because of the `vector`). `pop` and `peek` are O(1) amortized and O(n) in the worst case. The space is O(n).

### Monotonic stack

Task: for each item, find the next item to its right that is larger. Keep a stack of items that still wait for an answer. When a new value arrives, it answers every smaller value on top of the stack.

| i | Value | Popped (this value is their answer) | Stack of values after |
|---|---|---|---|
| 0 | 2 | none | `[2]` |
| 1 | 1 | none | `[2, 1]` |
| 2 | 5 | 1, then 2 | `[5]` |
| 3 | 3 | none | `[5, 3]` |
| 4 | 4 | 3 | `[5, 4]` |

The `while` loop ran twice in one step. Over the whole array, there are n pushes, so there are at most n pops.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// For each position: the next larger value to the right, or -1. The values are not negative.
vector<int> nextGreater(const vector<int>& nums, int& pops) {
    vector<int> answer(nums.size(), -1);
    vector<int> waiting;  // indexes with no answer yet
    pops = 0;
    for (int i = 0; i < (int)nums.size(); i++) {
        while (!waiting.empty() && nums[waiting.back()] < nums[i]) {
            answer[waiting.back()] = nums[i];
            waiting.pop_back();  // this index is finished for ever
            pops++;
        }
        waiting.push_back(i);
    }
    return answer;
}

int main() {
    int pops = 0;
    assert(nextGreater({2, 1, 5, 3, 4}, pops) == vector<int>({5, 5, -1, 4, -1}));
    assert(pops == 3);
    assert(nextGreater({}, pops).empty() && pops == 0);
    assert(nextGreater({5, 4, 3, 2, 9}, pops) == vector<int>({9, 9, 9, 9, -1}));
    assert(pops == 4);  // all the work happens in the last step
    assert(nextGreater({7, 7, 7}, pops) == vector<int>({-1, -1, -1}) && pops == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each index is pushed once and popped at most once. O(n) space for the stack and the answer.

### Union-Find

Union-Find keeps items in groups. Each item points to a parent. The item at the top of a group is its **root**, and a root is its own parent. `find(x)` walks up to the root. **Path compression** then points every item on that walk straight at the root.

```text
parent = [0, 0, 1, 2, 3]       the chain 4 -> 3 -> 2 -> 1 -> 0
find(4)  walks 4 links         parent becomes [0, 0, 0, 0, 0]
find(4)  walks 1 link
```

The first call was expensive, and it made later calls cheap. The second trick is used when two groups are joined. **Union by size** hangs the group with fewer items under the other one. **Union by rank** does the same with a rough measure of tree height.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Follows parents up to the root, then points the whole path at the root. Counts the links walked.
int findRoot(vector<int>& parent, int x, int& links) {
    if (parent[x] == x) return x;
    links++;
    return parent[x] = findRoot(parent, parent[x], links);
}

int main() {
    vector<int> parent = {0, 0, 1, 2, 3};  // a chain built by hand
    int links = 0;
    assert(findRoot(parent, 4, links) == 0 && links == 4);
    assert(parent == vector<int>({0, 0, 0, 0, 0}));
    links = 0;
    assert(findRoot(parent, 4, links) == 0 && links == 1);
    links = 0;
    assert(findRoot(parent, 0, links) == 0 && links == 0);  // a root needs no walk
    cout << "All tests passed\n";
}
```

| Tricks used | Cost of `find` |
|---|---|
| None | O(n) in the worst case |
| Union by size or rank only | O(log n) in the worst case |
| Path compression only | O(log n) amortized |
| Both | O(alpha(n)) amortized |

Here n is the number of items. The code above is recursive, so one call also uses stack space equal to the length of the path: O(n) in the worst case, and O(log n) with union by size.

`alpha` is the **inverse Ackermann function**. It grows so slowly that it is at most 4 for any n that fits in a real computer. It is still not a constant in the math sense, so say "almost constant, amortized".

### Splay trees

A **splay tree** is a binary search tree with no balance rules. After each access, it moves the used node to the root with a fixed series of rotations. (A rotation moves a node above its parent and keeps the search order.) Here the keys form a chain, and you access key 1:

```text
before: a chain, 6 links deep       after splaying 1: 4 links deep

              7                          1
             /                            \
            6                              6
           /                              / \
          5                              4   7
         /                              / \
        4                              2   5
       /                                \
      3                                  3
     /
    2
   /
  1
```

That one access was slow: O(n) in a long chain. But it also made the tree shallower. The potential method shows that m operations on a tree with at most n nodes cost O((m + n) log n) in total. The potential is the sum, over all nodes, of the log of the size of the node's subtree. A long chain has a high potential, and splaying lowers it. [Splay Trees and Treaps](../07-trees/09-splay-tree-and-treap.md) is the chapter for the structure itself.

## 8. Other analysis tools, briefly

### little-o and little-omega

`O` means "grows at most as fast". It allows a tie. **Little-o** does not allow a tie: it means **strictly slower** growth. For positive functions:

- `f(n)` is `o(g(n))` if `f(n) / g(n)` goes to 0 as n grows.
- `f(n)` is `omega(g(n))` (little-omega) if `f(n) / g(n)` grows without limit. This means **strictly faster** growth.

The exact rule for little-o: for **every** positive number c, however small, `f(n) < c * g(n)` from some point on. For big O, **one** c is enough.

| f(n) compared with g(n) | f / g | O(g)? | o(g)? | omega(g)? |
|---|---|---|---|---|
| n compared with n^2 | 1 / n, goes to 0 | yes | yes | no |
| 3n^2 compared with n^2 | stays 3 | yes | no | no |
| n log n compared with n | log n, keeps growing | no | no | yes |

A rough memory aid: `o` is like `<`, `O` like `<=`, `Theta` like `=`, `Omega` like `>=`, and little-omega like `>`. So "a sort that is o(n^2)" means a sort that is strictly better than quadratic.

### The substitution method

A **recurrence** gives the cost of size n using the cost of smaller sizes. The **substitution method** has two steps: **guess** the answer, then **prove** it by induction. (Induction means: if the guess holds for all smaller sizes, show that it holds for n.)

Take `T(n) = 2 T(floor(n/2)) + n` with `T(1) = 1`. Guess `T(n) <= c * n * log2(n)` for n from 2 up. Assume it for the smaller size:

```text
T(n) <= 2 * c * (n/2) * log2(n/2) + n     because floor(n/2) is at most n/2
      = c * n * (log2(n) - 1) + n
      = c * n * log2(n) - c*n + n
     <= c * n * log2(n)                 when c >= 1
```

The base cases are n = 2 and n = 3, because larger n lead back to them. `T(2) = 4` and `T(3) = 5`, and `c = 2` covers both.

Two traps:

- **You must prove exactly the guess.** Guess `T(n) <= c*n` for the same recurrence. You get `2 * c * n/2 + n = c*n + n`. That is larger than `c*n`, so the proof fails. Writing "which is still O(n)" is wrong.
- **A true guess can be too weak to prove.** For `T(n) = 2 T(n/2) + 1`, with n a power of 2, the guess `c*n` gives `c*n + 1`. Guess `c*n - 1` instead: `2 * (c*n/2 - 1) + 1 = c*n - 1`. The stronger guess works.

### Akra-Bazzi

The [Master theorem](03-big-o-from-zero.md) needs equal parts. The **Akra-Bazzi** formula allows parts of different sizes. You only need to recognize it and apply it.

```text
T(x) = a1 T(b1 x) + a2 T(b2 x) + ... + ak T(bk x) + g(x)
       each ai > 0, each 0 < bi < 1, and g(x) >= 0
       T(x) is a positive constant when x is small (the base case)

Step 1: find the number p with   a1 * b1^p + a2 * b2^p + ... + ak * bk^p = 1
Step 2: T(x) = Theta( x^p * (1 + integral from 1 to x of g(u) / u^(p+1) du) )
```

The formula also needs g to grow smoothly. Every function of the form `x^d * (log x)^e`, with d and e not negative, is fine. Rounding the sizes up or down does not change the answer.

| Recurrence | p | The integral | Answer |
|---|---|---|---|
| T(n/3) + T(2n/3) + n | 1, because 1/3 + 2/3 = 1 | of 1/u: `ln x` | Theta(n log n) |
| T(n/5) + T(7n/10) + n | about 0.84, below 1 because 1/5 + 7/10 < 1 | of u^(-p): about `x^(1-p) / (1-p)` | Theta(n) |

The second line is the cost of **median of medians**, a way to find the k-th smallest item in O(n) time in the worst case.

The program below computes two recurrences with exact numbers: the one from the substitution method, and the median of medians one. It checks that both stay inside their bounds.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    const int limit = 200000;
    vector<long long> halves(limit + 1, 0), uneven(limit + 1, 0);
    halves[1] = 1;
    for (int n = 1; n <= limit; n++) {
        if (n >= 2) halves[n] = 2 * halves[n / 2] + n;
        uneven[n] = uneven[n / 5] + uneven[7LL * n / 10] + n;  // uneven[0] is 0
    }
    assert(halves[2] == 4 && halves[3] == 5);
    for (int n = 2; n <= limit; n++) assert(halves[n] <= 2.0 * n * log2(n));  // substitution
    // Linear: at least n, and at most 10n (substitute: 10n/5 + 70n/10 + n = 10n).
    for (int n = 1; n <= limit; n++) assert(uneven[n] >= n && uneven[n] <= 10LL * n);
    cout << "All tests passed\n";
}
```

### log(n!) = Theta(n log n)

`n!` is `1 * 2 * ... * n`. The log of a product is the sum of the logs. So `log(n!) = log 1 + log 2 + ... + log n`.

- **Upper limit:** there are n terms and none is above `log n`. So the sum is at most `n log n`.
- **Lower limit:** keep only the larger half of the terms. There are at least n/2 of them, and each is at least `log(n/2)`. So the sum is at least `(n/2) log(n/2)`. For n from 4 up, this is at least `(n/4) log n`.

With n = 8 and base 2: `8! = 40320`, and its log is about 15.3. It lies between `4 * 2 = 8` and `8 * 3 = 24`.

**Where you need it:** a sort that only compares items must tell n! possible orders apart. Each comparison has two outcomes. So it needs at least `log2(n!)` comparisons in the worst case, which is Theta(n log n). For 8 items, that is at least 16 comparisons.

### Indicator variables and linearity of expectation

A **random variable** is a number that depends on chance. Its **expected value** `E[X]` is its average, with each value weighted by its probability. An **indicator** variable is 1 if some event happens and 0 if not. So `E[indicator] = probability of the event`.

**Linearity of expectation:** `E[X + Y] = E[X] + E[Y]`. This is true **even when X and Y depend on each other**. So you can split a hard count into many indicators and add their probabilities.

**The hiring problem.** n candidates arrive in random order. All have different skill. You hire each one who is better than everyone before. How many hires do you expect? Take n = 3, where 3 is the best:

| Arrival order | Hired | Hires |
|---|---|---|
| 1 2 3 | 1, 2, 3 | 3 |
| 1 3 2 | 1, 3 | 2 |
| 2 1 3 | 2, 3 | 2 |
| 2 3 1 | 2, 3 | 2 |
| 3 1 2 | 3 | 1 |
| 3 2 1 | 3 | 1 |

The six orders are equally likely, so the average is 11/6. Now without the table. Let `I_i` be 1 if candidate number i (in arrival order) is hired. That happens when they are the best of the first i. Each of those i is equally likely to be the best, so the chance is `1/i`. By linearity:

```text
E[hires] = 1 + 1/2 + 1/3 + ... + 1/n  =  H_n,  about ln n + 0.58
n = 3:     1 + 1/2 + 1/3 = 11/6
```

`H_n` is called the n-th **harmonic number**, and `ln` is the natural log. For 1,000 candidates you expect only about 7.5 hires. This needs a random order. If you cannot trust the input order, shuffle it yourself.

**The coupon collector.** There are n kinds of coupon. Each draw gives one kind, all equally likely, independent of earlier draws. How many draws do you need to see every kind? When you hold i kinds, a draw is new with probability `(n - i) / n`. An event with probability p takes `1/p` tries on average. So the next new kind takes `n / (n - i)` draws. Add the stages with linearity:

```text
E[draws] = n/n + n/(n-1) + ... + n/1  =  n * H_n,  about n ln n
a die (n = 6): 6 * 2.45 = 14.7 rolls to see all six faces
```

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// The total number of hires over all arrival orders of n candidates (n up to 8).
long long hiresOverAllOrders(int n) {
    vector<int> order(n);
    iota(order.begin(), order.end(), 1);
    long long total = 0;
    do {
        int best = 0;
        for (int skill : order) {
            if (skill > best) {
                best = skill;
                total++;
            }
        }
    } while (next_permutation(order.begin(), order.end()));
    return total;
}

int main() {
    assert(hiresOverAllOrders(1) == 1);
    assert(hiresOverAllOrders(3) == 11);
    long long factorial = 1;
    for (int n = 1; n <= 8; n++) {
        factorial *= n;
        long long expected = 0;
        for (int i = 1; i <= n; i++) expected += factorial / i;  // n! * H_n
        assert(hiresOverAllOrders(n) == expected);
    }

    // Coupon collector with a die, simulated with a fixed seed.
    mt19937 rng(5);
    uniform_int_distribution<int> face(0, 5);
    const int trials = 100000;
    long long rolls = 0;
    for (int t = 0; t < trials; t++) {
        int seen = 0;  // bit i is set when face i has appeared
        while (seen != 63) {
            seen |= 1 << face(rng);
            rolls++;
        }
    }
    assert(fabs((double)rolls / trials - 14.7) < 0.2);
    cout << "All tests passed\n";
}
```

### Las Vegas and Monte Carlo

Both names describe algorithms that make random choices. Take an array where half the cells hold `a`. You want the index of any `a`.

```text
Las Vegas:    repeat: pick a random index. If it holds 'a', return it.
Monte Carlo:  do the same at most 20 times. If all 20 miss, say "not found".
```

| | Las Vegas | Monte Carlo |
|---|---|---|
| Answer | Always correct | May be wrong, with small probability |
| Running time | Random. Here: 2 picks on average | Has a fixed limit. Here: 20 picks |
| Failure chance here | None | (1/2)^20, about one in a million |
| Typical examples | Randomized quicksort and quickselect | Miller-Rabin primality test with random bases; [Rabin-Karp](../10-string-algorithms/04-rabin-karp-and-rolling-hash.md) with a random base that trusts equal hashes |

How to move between them:

- **Monte Carlo to Las Vegas:** if you can check an answer, run again until the check passes.
- **Las Vegas to Monte Carlo:** stop after a time limit. If the expected time is T, the chance of needing more than 100T is at most 1/100.
- **To shrink the error:** repeat independent runs. If one run misses with probability at most p, and a success is always recognizable, then k runs all miss with probability at most p^k.

### Lower bounds with an adversary

A **lower bound** says that **every** algorithm needs at least some amount of work. An **adversary argument** proves it with a game. You are the algorithm. Your opponent does not fix the input in advance. They answer each question so as to keep you unsure, but never contradict an earlier answer.

Game: find a secret number from 1 to 8 with yes or no questions. The adversary always keeps the larger group of possible numbers.

| Question | Left if yes | Left if no | Adversary says | Still possible |
|---|---|---|---|---|
| Is it at most 4? | 1 to 4 | 5 to 8 | yes (a tie) | 1 to 4 |
| Is it at most 2? | 1, 2 | 3, 4 | yes (a tie) | 1, 2 |
| Is it at most 1? | 1 | 2 | yes (a tie) | 1 |

A question splits the candidates into two groups, so the larger one has at least half. After q questions, at least `n / 2^q` candidates remain. You cannot finish before that is down to 1. So every strategy needs at least `ceil(log2 n)` questions in the worst case (`ceil` means "round up"). [Binary search](../04-sorting-searching/06-binary-search-basics.md) is therefore the best possible.

Two more classic bounds:

- **Does an array of n bits contain a 1?** The adversary answers 0 to every read. If you stop with one cell unread, both "yes" and "no" still fit. So you need n reads.
- **Maximum of n different items:** you need n - 1 comparisons. One comparison creates at most one new loser. If two items have never lost, either one can still be the largest. So you cannot stop until n - 1 items have lost.

The program below plays the number game. The class never picks a secret. It only remembers which numbers are still possible. Halving needs 3 questions for 8 numbers, and asking about 1, 2, 3 and so on needs 7.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Answers "is the secret at most x?" without ever choosing a secret early.
class Adversary {
public:
    int low = 1, high, questions = 0;  // every number from low to high is still possible
    explicit Adversary(int n) : high(n) {}

    bool isAtMost(int x) {
        questions++;
        int total = high - low + 1;
        int ifYes = max(0, min(high, x) - low + 1);
        if (2 * ifYes >= total) {  // keep the larger side
            high = min(high, x);
            return true;
        }
        low = max(low, x + 1);
        return false;
    }
};

int halving(int n) {
    Adversary game(n);
    while (game.low < game.high) game.isAtMost(game.low + (game.high - game.low) / 2);
    return game.questions;
}

int oneByOne(int n) {
    Adversary game(n);
    for (int x = 1; game.low < game.high; x++) game.isAtMost(x);
    return game.questions;
}

int main() {
    assert(halving(1) == 0);  // nothing to ask
    assert(halving(8) == 3);
    assert(halving(9) == 4);  // one more number costs one more question
    assert(halving(1000) == 10);
    assert(oneByOne(8) == 7);
    assert(oneByOne(1000) == 999);
    cout << "All tests passed\n";
}
```

## Common pitfalls

1. **Multiplying the worst case by the number of operations.** "One `multiPop` is O(n), so n operations are O(n^2)." The bound is true but far too high. Count how often the expensive work can really happen.
2. **Resetting the thing that only moves forward.** If `left = 0` runs inside the outer loop, or the stack is rebuilt for every query, the budget starts again each time. The O(n) total is gone.
3. **Growing by a fixed amount.** Adding 10 slots on each resize gives O(n^2) copies for n pushes. Multiply the capacity. The same trap hides in `v.reserve(v.size() + 1)` before every push: the library may then allocate a new block every time.
4. **Shrinking at one half.** A few pushes and pops around the border resize again and again. Shrink at one quarter, to half the capacity.
5. **Trusting the bound when the expensive state can come back.** A counter with decrement, a Union-Find with undo, or an old saved version of a two-stack queue can repeat one expensive step many times. For [Union-Find](../08-graphs/07-union-find.md) with undo, use union by size and no path compression.
6. **Promising a fast single call.** Say "O(1) amortized, O(n) in the worst case for one call". Both halves matter.
7. **Mixing up amortized, average and expected.** A hash map insert is O(1) **on average**, and its resizing is **amortized**. They are two different promises.
8. **A potential that ends below its start.** Then `sum of amortized >= sum of actual` is not true. Check that `Phi` starts at 0 and can never be negative.

## Practice list

For each one, solve it and then say out loud which kind of bound you have and why.

- [ ] [Guess Number Higher or Lower](https://leetcode.com/problems/guess-number-higher-or-lower/) (LeetCode 374, Easy): binary search, then argue with an adversary why you need about log n guesses.
- [ ] [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) (LeetCode 232, Easy): refill only when the output stack is empty.
- [ ] [Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) (LeetCode 933, Easy): each request leaves the queue at most once.
- [ ] [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) (LeetCode 496, Easy): count the pushes to bound the pops.
- [ ] [Counting Bits](https://leetcode.com/problems/counting-bits/) (LeetCode 338, Easy): build each answer from a smaller number that you already solved.
- [ ] [Design a Stack With Increment Operation](https://leetcode.com/problems/design-a-stack-with-increment-operation/) (LeetCode 1381, Medium): do not add right away. Remember a pending amount and pass it down on `pop`.
- [ ] [Online Stock Span](https://leetcode.com/problems/online-stock-span/) (LeetCode 901, Medium): merge the days that the new price covers. Each is removed once.
- [ ] [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) (LeetCode 739, Medium): a stack of days that still wait.
- [ ] [Binary Search Tree Iterator](https://leetcode.com/problems/binary-search-tree-iterator/) (LeetCode 173, Medium): keep the left path on a stack.
- [ ] [Flatten Nested List Iterator](https://leetcode.com/problems/flatten-nested-list-iterator/) (LeetCode 341, Medium): open a list only when you reach it.
- [ ] [Number of Provinces](https://leetcode.com/problems/number-of-provinces/) (LeetCode 547, Medium): Union-Find with both tricks.
- [ ] [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) (LeetCode 380, Medium): say which costs are "on average" and which are "amortized".
- [ ] [Implement Rand10() Using Rand7()](https://leetcode.com/problems/implement-rand10-using-rand7/) (LeetCode 470, Medium): throw away bad draws and try again. This is Las Vegas.
- [ ] [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) (LeetCode 215, Medium): a random pivot gives expected O(n) with a three-way split.
- [ ] [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) (LeetCode 84, Hard): a nested loop that is O(n) in total.

## Interview questions

<details>
<summary><strong>Q1. What does "amortized O(1)" mean, and how is it different from "O(1) on average"?</strong></summary>

It means any sequence of m operations, from the empty structure, costs O(m) in total, even though a single one may be slow. It holds for every input and uses no probability. "On average" is about luck: an average over inputs or over random choices such as hash values. So a vector push is amortized O(1), while a hash lookup is O(1) on average.

</details>

<details>
<summary><strong>Q2. This code has a while loop inside a for loop. Why is it O(n)?</strong></summary>

I look for something that only moves one way. In a monotonic stack, each index is pushed once, so it can be popped at most once. All runs of the inner loop together are at most n. The outer loop adds n, so the total is O(n), although one single round can take O(n).

</details>

<details>
<summary><strong>Q3. Prove that push_back with doubling is amortized O(1).</strong></summary>

Over n pushes, the resizes copy 1 + 2 + 4 and so on, which is less than 2n items. Adding the n writes gives less than 3n steps. With a potential, I take `Phi = 2 * size - capacity` after the first push, and 0 before it. A normal push costs 1 and raises `Phi` by 2. A push into a full array of capacity c costs c + 1 and changes `Phi` from c to 2. Both give an amortized cost of 3.

</details>

<details>
<summary><strong>Q4. Your array also shrinks. When do you shrink it, and why?</strong></summary>

I halve the capacity when only a quarter is used. If I halved at one half, a push and a pop repeated at the border would resize every time, so each would cost O(n). With one quarter, the array is about half full after any resize. Then a number of operations proportional to the capacity must happen before the next resize, and they pay for it.

</details>

<details>
<summary><strong>Q5. When is an amortized bound not good enough?</strong></summary>

When each single request has a deadline, as in a real-time system, because one call can take O(n). Also when an old state can be reused or undone, because the same expensive step may then be repeated. I would pick a structure with a worst-case bound, such as a balanced tree. For a vector, I can call `reserve` early. **Follow-up:** "How do you resize a hash table without a pause?" Keep the old and the new table, and move a few entries on every operation.

</details>

<details>
<summary><strong>Q6. How many random draws do you need to see all n kinds of an item?</strong></summary>

About `n ln n` on average. When I already have i kinds, the chance of a new one is (n - i) / n, so I wait n / (n - i) draws. Linearity of expectation lets me add these waits, which gives n times the harmonic number H_n. This assumes that the draws are independent and that all kinds are equally likely.

</details>
