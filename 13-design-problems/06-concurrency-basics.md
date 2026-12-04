# Concurrency Basics

> **Level:** Intermediate · **Priority:** T2 · **Time:** 300 min · **Read first:** [C++ and the STL](../00-start-here/04-cpp-stl-for-problem-solving.md), [Queue from zero](../03-linked-lists-stacks-queues/07-queue-from-zero.md) · **Next:** [The Must-Do 100](../14-interview-practice/01-must-do-100.md)

**Concurrency** means that several tasks are in progress at the same time and may touch the same data. This chapter teaches how to keep shared data correct and how to make one thread wait for another. With g++, compile with the `-pthread` flag.

## Quick revision

- A **thread** is an independent flow of execution inside one program. Threads share memory.
- You cannot predict the order in which threads run. Code must be correct for **every** order.
- A **data race**: two threads use the same ordinary variable, at least one writes, and nothing such as a lock orders them. In C++ it is undefined behaviour.
- `counter++` is three steps (read, add, write), so two threads can lose an update.
- **Mutex:** one holder at a time. Use `lock_guard`, or `unique_lock` to unlock early or to wait.
- **Condition variable:** sleep until another thread says that something changed. Always wait with a condition: `cv.wait(lock, predicate)`.
- **Semaphore:** a counter of permits. `acquire` waits while it is 0. `release` adds one.
- **Deadlock** needs four things together: mutual exclusion, hold and wait, no preemption, circular wait. The usual fix is one global **lock order**.
- **Bounded blocking queue:** producers wait while it is full, consumers wait while it is empty.
- **Read-write lock** (`shared_mutex`): many readers together, or one writer alone.
- **Compare-and-swap (CAS):** write only if the value is still what you saw. Else retry.
- **Amdahl's law:** if a fraction p of the work can run in parallel on N processors, speedup is at most `1 / ((1 - p) + p / N)`.
- **Thread pool:** a fixed set of workers runs functions from a shared queue. Each result comes back in a future.
- **No starvation:** serve threads in arrival order with ticket numbers, so new readers cannot pass a waiting writer.
- Test concurrent code by joining every thread and asserting facts that hold in every order. Never rely on `sleep`.

## How to recognize it

Ask these questions in order. A yes to question 1 makes it a concurrency problem. The others choose the tool.

1. Do two or more threads call your code at the same time? Look for "multithreaded", "thread-safe", or "the same instance is passed to different threads".
2. Do the threads share data that at least one of them changes? Then you need a lock or an atomic.
3. Must a thread wait until something happens, such as its turn, a new item, free space or a full group? Then you need a condition variable or a semaphore.
4. Must one thread hold two or more locks at once? Then you must prevent deadlock.

### The four-sentence method

Before you write code, finish these sentences.

1. **Shared state:** "The threads need to remember ___."
2. **Waiting rule**, for each method: "I may continue when ___."
3. **Change:** "After I act, I set the state to ___."
4. **Wake-up:** "The threads that may now continue are ___."

For "foo" and "bar" in turns: the state is a flag `fooTurn`. The `foo` thread continues when it is true, sets it to false and wakes the `bar` thread.

### Signal table

| Words in the problem | What they tell you |
|---|---|
| "must run after", "in order" | A one-way wait: a step number and a condition variable |
| "alternately", "take turns" | A turn variable, or one semaphore for each thread |
| "four threads, each prints some of the numbers" | Shared current number. Each thread waits until it is its own |
| "block while full", "block while empty" | Bounded blocking queue with two conditions |
| "at most k threads at the same time" | Semaphore with k permits |
| "pass in groups of", "wait for a complete set" | Count the places taken in the current group. Reset when it is full |
| "needs both forks", "locks two accounts" | Lock ordering, or `scoped_lock` |
| "a fixed number of threads", "submit a task, get the result later" | Thread pool: a queue of functions and a future for each |
| "a waiting writer must not starve", "first come, first served" | Tickets: each arrival takes a number and waits for its turn |
| "make this class thread-safe" | Start with one mutex around all shared data |
| "reads are far more frequent than writes" | `shared_mutex` |
| "a shared counter or flag", nothing else | `atomic` |
| "blocking call", "do not process an item twice" | Worker threads, a shared queue, a visited set and a count of busy workers |
| "without locks", "lock-free" | A compare-and-swap loop |

If you are unsure, a mutex with a condition variable can solve every waiting problem in this chapter.

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "design a circular queue", with no threads | [Circular queue](../03-linked-lists-stacks-queues/08-circular-queue.md) | It tests index arithmetic. Nothing waits. |
| "order the courses so that prerequisites come first" | [Topological sort](../08-graphs/06-topological-sort.md) | You compute an order. No threads run. |
| "CPU tasks with a cooldown", "assign tasks to servers" | [Greedy](../06-recursion-backtracking-greedy/06-greedy-foundations.md) or [a heap](../05-core-patterns/14-top-k-and-heaps.md) | Time is simulated by one thread. |
| "how many meetings overlap" | [Sweep line](../05-core-patterns/07-difference-array-and-sweep-line.md) | The words sound parallel, but the input is a list of intervals. |
| "design a rate limiter" or a cache, with one caller | [System-style design](05-system-style-design.md) or [LRU and LFU cache](01-lru-and-lfu-cache.md) | Choose the data structure first. Thread safety is a follow-up. |

## 1. Threads, and why order is not guaranteed

Think of two cooks who share a kitchen. Each follows their own recipe. You know the order of one cook's steps. You do not know how the steps of the two cooks mix.

A **thread** is like one cook. `std::thread t(f);` starts running `f` in a new thread. `t.join();` waits until it has finished. The operating system's **scheduler** decides which threads run, and when it pauses them. It can pause a thread between any two steps.

If thread A has 3 steps and thread B has 3 steps, the steps can mix in 20 different ways. With more steps, the number grows very fast. You cannot test every order, so you must reason.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int main() {
    string log;
    mutex logMutex;
    auto writeName = [&](char name) {
        lock_guard<mutex> lock(logMutex);  // one writer at a time, see section 3
        log += name;
    };
    thread a(writeName, 'A');
    thread b(writeName, 'B');
    a.join();  // wait until A has finished
    b.join();
    assert(log == "AB" || log == "BA");  // both results are correct runs
    cout << "All tests passed\n";
}
```

Creating `a` before `b` does **not** mean that A writes first.

Join every thread you start. If a `std::thread` object that was not joined (or detached, which means left to run alone) is destroyed, the program calls `std::terminate` and stops.

## 2. Race conditions: the broken counter

A **race condition** is a bug where the result depends on the timing of threads.

Two threads each run `counter++` once. The start value is 0, so you expect 2. But `counter++` is really three steps: read the value, add 1, write it back.

| Step | Thread A | Thread B | counter in memory |
|---|---|---|---|
| 1 | reads 0 | | 0 |
| 2 | | reads 0 | 0 |
| 3 | adds 1, holds 1 | | 0 |
| 4 | writes 1 | | 1 |
| 5 | | adds 1, holds 1 | 1 |
| 6 | | writes 1 | 1 |

The result is 1. One update is **lost**. Of the 20 possible orders, only 2 give the right answer: the ones where one thread finishes all three steps before the other starts.

If `counter` is a plain `int`, this is also a data race, so C++ makes no promise at all about the result. An **atomic** variable, such as `atomic<int>`, is safe to share without a lock. Each `load()` (read), `store()` (write) or `++` on it is **indivisible**: no thread sees it half done. The program below uses it to show the lost update safely. It also **forces** the bad order: both threads must read before either may write.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

int brokenTwoIncrements() {
    atomic<int> counter{0}, haveRead{0};
    auto addOne = [&] {
        int seen = counter.load();  // read
        haveRead++;
        while (haveRead.load() < 2) this_thread::yield();  // until the other thread has read too
        counter.store(seen + 1);    // add and write, using an old value
    };
    thread a(addOne), b(addOne);
    a.join();
    b.join();
    return counter.load();
}

pair<int, int> countSafely(int threadCount, int perThread) {
    int guarded = 0;
    atomic<int> indivisible{0};
    mutex m;
    vector<thread> workers;
    for (int t = 0; t < threadCount; t++) {
        workers.emplace_back([&] {
            for (int i = 0; i < perThread; i++) {
                indivisible++;              // fix 1: one indivisible step
                lock_guard<mutex> lock(m);  // fix 2: read, add and write as one unit
                guarded++;
            }
        });
    }
    for (thread& worker : workers) worker.join();
    return {guarded, indivisible.load()};  // safe to read: every writer was joined
}

int main() {
    assert(brokenTwoIncrements() == 1);  // an update is lost every time
    assert(countSafely(4, 10000) == make_pair(40000, 40000));
    assert(countSafely(0, 5) == make_pair(0, 0));  // no threads
    cout << "All tests passed\n";
}
```

The first function has no data race, but it still loses an update. Without the forced wait it would have a race condition: the result would be 1 or 2. **Making each step atomic is not enough. The whole read-change-write must be one unit.**

## 3. Mutex, lock_guard, unique_lock

A **mutex** (short for mutual exclusion) is like the single key of a toilet in a cafe. Only the person with the key can go in. Everyone else waits.

The code between lock and unlock is the **critical section**. At most one thread is inside critical sections of the same mutex at any moment.

Do not call `m.lock()` and `m.unlock()` yourself, because an early return or an exception skips the unlock. A lock object locks in its constructor and unlocks in its destructor. Tying a resource to an object's lifetime like this is called **RAII**.

| Type | What it does | Use it when |
|---|---|---|
| `lock_guard<mutex>` | Locks now, unlocks at the end of the block | The normal case |
| `unique_lock<mutex>` | Same, but you can also `unlock()` and `lock()` again | Condition variables, or slow work in the middle |
| `scoped_lock` (C++17) | Locks several mutexes without deadlock | You need two or more locks at once |
| `shared_lock<shared_mutex>` | Takes a read lock that other readers can share | Read-write locks (section 8) |

Two rules. Locking a `std::mutex` that your own thread already holds is undefined behaviour. So is unlocking a mutex that your thread does not hold.

## 4. Condition variables and the wait loop

At a bakery you take a ticket and sit down. When the number on the screen changes, people look up and check. A **condition variable** is that signal.

It always works with two other things: **shared state**, such as a step number, and a **mutex** that protects that state.

This fragment from [P1](#p1-print-in-order-leetcode-1114-easy) is the shape of almost every waiting method:

```cpp snippet
unique_lock<mutex> lock(m);
cv.wait(lock, [this] { return step == 2; });  // sleep until true
printSecond();
step = 3;           // change the state, still locked
cv.notify_all();    // sleepers check again
```

Here `[this] { return step == 2; }` is the **predicate**: a function that returns true when you may continue. `cv.wait(lock, ready)` means exactly `while (!ready()) cv.wait(lock);`. The inner `wait` releases the mutex and goes to sleep as one step. When the thread wakes, it takes the mutex again before it returns.

**Why a loop and not an `if`?**

1. A **spurious wakeup** is a wakeup that nobody asked for. C++ allows it.
2. Another thread may run first and use up the item you were woken for.
3. `notify_all` wakes threads whose condition is still false.

**Why a state variable?** A notification is not stored. If nobody is sleeping, it is lost. The waiter is safe because it checks the state before it sleeps.

**`notify_one` or `notify_all`?** `notify_one` wakes one sleeper, if any, and you do not choose which. Use it only when any sleeper can use the change, and waking one is enough. If the sleepers wait for **different** conditions on one condition variable, use `notify_all`. Otherwise the wrong thread may wake, go back to sleep, and leave everyone waiting.

## 5. Semaphores

A car park with 2 spaces has a sign with the number of free spaces. A car enters only if the number is above 0, and the number goes down. A car that leaves raises it.

A **semaphore** is that number. `acquire` waits while it is 0, then takes 1. `release` adds 1 and wakes a waiter.

```text
Semaphore s(2)    permits = 2
A: s.acquire()    permits = 1
B: s.acquire()    permits = 0
C: s.acquire()    permits = 0, C sleeps
A: s.release()    permits = 1, C wakes and takes it: permits = 0
B: s.release()    permits = 1
C: s.release()    permits = 2
```

So at most 2 threads are between `acquire` and `release`. A mutex has an **owner**: only the thread that locked it may unlock it. A semaphore has no owner. One thread may `release` what another thread will `acquire`. So a semaphore that starts at 0 works as a signal: "wait here until someone says go".

C++20 has `std::counting_semaphore`. C++17 does not, so build one: an integer, a mutex and a condition variable. `acquire` waits until the integer is above 0 and lowers it. `release` raises it and calls `notify_one`. The complete class is in [P4](#p4-print-zero-even-odd-leetcode-1116-medium).

## 6. Producer and consumer

A cook puts plates on a counter that holds only two. A waiter takes them. If the counter is full, the cook waits. If it is empty, the waiter waits.

A **producer** is a thread that creates work. A **consumer** is a thread that handles it. The **bounded blocking queue** between them has a maximum size. The limit matters: without it, a fast producer can fill all the memory.

There are two waiting rules, so use two condition variables: `notFull` for producers and `notEmpty` for consumers. [P6](#p6-design-bounded-blocking-queue-leetcode-1188-medium-premium) builds the queue and traces it.

**How do consumers stop?** A consumer that waits on an empty queue sleeps forever, so `join` never returns. Two fixes:

- **Poison pill:** after the real work, put one special "stop" item in the queue for each consumer.
- **Close flag:** add a `closed` variable. `close()` sets it and calls `notify_all`. Consumers wait for "not empty **or** closed", and stop when the queue is empty and closed. Producers that wait for space must wake on `closed` too.

## 7. Deadlock

Two people each hold one chopstick and wait for the other one. Neither gives up.

A **deadlock** is a set of threads where each one waits for something that only another thread in the set can give. The classic case is two transfers in opposite directions:

```text
Thread 1: transfer(A, B)     Thread 2: transfer(B, A)
  lock A    ok                 lock B    ok
  lock B    waits for 2        lock A    waits for 1
```

A deadlock can happen only when all **four conditions** are true together. Break any one and it cannot happen.

| Condition | Meaning | How to break it |
|---|---|---|
| Mutual exclusion | A resource has one user at a time | Share it: read locks, or copies of the data |
| Hold and wait | A thread keeps one resource while it waits for another | Take all of them at once, or none |
| No preemption | Nobody can take a resource away by force | Use `try_lock`: if it fails, release what you hold and retry |
| Circular wait | A waits for B, B waits for ... A | Everyone locks in the same global order |

**Lock ordering** is the answer to say first. For example, always lock the account with the smaller id first. In C++17, `scoped_lock` can also lock several mutexes safely, in any argument order.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Account {
    mutex m;
    long long balance = 0;
};

void transfer(Account& from, Account& to, long long amount) {
    if (&from == &to) return;  // locking one mutex twice is undefined behaviour
    scoped_lock lock(from.m, to.m);  // takes both, and avoids deadlock
    from.balance -= amount;
    to.balance += amount;
}

int main() {
    Account a, b;
    a.balance = b.balance = 100000;
    thread first([&] { for (int i = 0; i < 10000; i++) transfer(a, b, 1); });
    thread second([&] { for (int i = 0; i < 10000; i++) transfer(b, a, 2); });  // opposite order
    first.join();
    second.join();
    assert(a.balance == 110000 && b.balance == 90000);
    transfer(a, a, 5);  // same account: nothing happens
    assert(a.balance == 110000);
    cout << "All tests passed\n";
}
```

In a **livelock**, threads keep reacting to each other but make no progress. In **starvation**, one thread waits forever while others keep going.

**The dining philosophers** is the famous deadlock puzzle: five threads in a circle, and each needs the two forks next to it. If all take their left fork at once, all wait forever. [P7](#p7-the-dining-philosophers-leetcode-1226-medium) solves it.

## 8. Read-write locks

Many people can read a notice board at once. Someone who changes it needs the board alone.

`std::shared_mutex` (C++17) has two modes. Readers take a `shared_lock`, and many can hold it together. A writer takes a `unique_lock`, and holds it alone.

Use it when reads are far more frequent than writes **and** each read takes a while. For very short reads, a plain mutex is often as good. C++ promises no fairness, so a writer may wait long. [P11](#p11-read-write-lock-that-does-not-starve-writers-classic-hard) builds a fair lock.

```cpp compile
class Settings {
    mutable shared_mutex m;  // mutable: a const method must still lock it
    unordered_map<string, int> values;

public:
    void set(const string& key, int value) {
        unique_lock<shared_mutex> lock(m);  // writer: alone
        values[key] = value;
    }
    int get(const string& key) const {
        shared_lock<shared_mutex> lock(m);  // reader: together with other readers
        auto it = values.find(key);         // values[key] could insert, which is a write
        return it == values.end() ? -1 : it->second;
    }
};
```

## 9. Thread-safe containers

The standard containers are not safe when one thread changes them while others use them. Start with **one mutex around everything**.

### A thread-safe stack

Do not offer `empty()`, `top()` and `pop()` as the way to take an item. Each call may be safe alone, but another thread can run **between** them. This is called **check-then-act**. Offer one `tryPop` that checks and removes under one lock.

After `push(1)` and `push(2)`, three calls of `tryPop` give 2, then 1, then nothing.

### A hash map with lock striping

With one mutex, threads that touch different keys still wait for each other. **Lock striping** uses several mutexes, and each one guards only a part of the keys. Here key k belongs to stripe `k % 8`, and each stripe has its own small map. So keys 1 and 9 share stripe 1, and key 2 is in stripe 2.

`size()` locks all the stripes in index order, so it sees one consistent moment. It cannot deadlock, because every other method holds only one stripe lock.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class SafeStack {
    mutable mutex m;
    vector<int> items;

public:
    void push(int value) {
        lock_guard<mutex> lock(m);
        items.push_back(value);
    }
    optional<int> tryPop() {
        lock_guard<mutex> lock(m);
        if (items.empty()) return nullopt;  // check and remove under one lock
        int value = items.back();
        items.pop_back();
        return value;
    }
};

class StripedMap {
    static constexpr int kStripes = 8;
    struct Stripe {
        mutable mutex m;
        unordered_map<int, int> data;
    };
    array<Stripe, kStripes> stripes;

    static int indexOf(int key) { return (int)((unsigned)key % kStripes); }  // never negative

public:
    void put(int key, int value) {
        Stripe& s = stripes[indexOf(key)];
        lock_guard<mutex> lock(s.m);
        s.data[key] = value;
    }
    void add(int key, int delta) {  // read and write under one lock
        Stripe& s = stripes[indexOf(key)];
        lock_guard<mutex> lock(s.m);
        s.data[key] += delta;
    }
    optional<int> get(int key) const {
        const Stripe& s = stripes[indexOf(key)];
        lock_guard<mutex> lock(s.m);
        auto it = s.data.find(key);
        if (it == s.data.end()) return nullopt;
        return it->second;
    }
    bool erase(int key) {
        Stripe& s = stripes[indexOf(key)];
        lock_guard<mutex> lock(s.m);
        return s.data.erase(key) > 0;
    }
    int size() const {
        vector<unique_lock<mutex>> locks;
        for (const Stripe& s : stripes) locks.emplace_back(s.m);  // always in index order
        int total = 0;
        for (const Stripe& s : stripes) total += (int)s.data.size();
        return total;
    }
};

int main() {
    SafeStack stack;
    stack.push(1);
    stack.push(2);
    assert(stack.tryPop() == 2 && stack.tryPop() == 1 && !stack.tryPop());

    StripedMap table;
    table.put(1, 10);
    table.put(9, 90);
    table.put(2, 20);
    table.add(2, 5);
    assert(table.get(2) == 25 && table.get(9) == 90);
    assert(table.erase(1) && !table.erase(1) && !table.get(1));
    assert(table.size() == 2);
    table.put(-3, 4);  // a negative key must still find a valid stripe
    assert(table.get(-3) == 4);

    StripedMap counts;
    vector<thread> workers;
    for (int t = 0; t < 4; t++) {
        workers.emplace_back([&] {
            for (int i = 0; i < 1000; i++) counts.add(i % 100, 1);
        });
    }
    for (thread& worker : workers) worker.join();
    assert(counts.size() == 100);
    for (int key = 0; key < 100; key++) assert(counts.get(key) == 40);  // 4 threads x 10 times
    cout << "All tests passed\n";
}
```

## 10. Compare-and-swap and a lock-free stack

**Compare-and-swap** (CAS) is one indivisible processor operation: "if the variable still holds the value I expect, write my new value". In C++ it is `x.compare_exchange_weak(expected, desired)`:

- if `x == expected`, it stores `desired` and returns true,
- if not, it copies the current value of `x` into `expected` and returns false.

The weak form may also return false when the values are equal, so call it in a loop. To keep a shared maximum: read it, and while your value is bigger, try to swap it in.

A structure is **lock-free** if, while threads keep running, some thread always finishes its operation after a limited number of steps. A paused thread cannot block everyone.

In a lock-free stack, `head` is atomic. Two threads push onto a stack whose head is X:

| Step | Event | head |
|---|---|---|
| 1 | T1 makes node P with `P.next = X` | X |
| 2 | T2 pushes node Q | Q |
| 3 | T1 tries CAS(expect X, write P). It fails, and sets `P.next = Q` | Q |
| 4 | T1 tries CAS(expect Q, write P). It succeeds | P, then Q, then X |

Popping **one** node is harder because of the **ABA problem**. The head is A, then B. T1 reads head = A and next = B, then pauses. Others pop A, pop B and push A again. T1's CAS sees A and succeeds, so the removed B becomes the head. T1 may also read a node that was already freed.

Taking the **whole list** with one atomic `exchange` avoids both. The list becomes private, and `push` never reads inside old nodes. (But `new` and `delete` may still lock inside.)

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class LockFreeStack {
    struct Node {
        int value;
        Node* next;
    };
    atomic<Node*> head{nullptr};

public:
    void push(int value) {
        Node* node = new Node{value, head.load()};
        // A failed CAS writes the new head into node->next, then we try again.
        while (!head.compare_exchange_weak(node->next, node)) {}
    }
    vector<int> popAll() {  // newest first
        vector<int> values;
        Node* node = head.exchange(nullptr);  // the list now belongs to this thread alone
        while (node) {
            values.push_back(node->value);
            Node* next = node->next;
            delete node;
            node = next;
        }
        return values;
    }
    ~LockFreeStack() { popAll(); }
};

void raiseTo(atomic<int>& best, int value) {  // shared maximum
    int seen = best.load();
    while (value > seen && !best.compare_exchange_weak(seen, value)) {}
}

int main() {
    LockFreeStack stack;
    assert(stack.popAll().empty());
    stack.push(1);
    stack.push(2);
    assert((stack.popAll() == vector<int>{2, 1}));

    atomic<int> best{0};
    long long sum = 0;
    int taken = 0;  // sum and taken belong to the consumer until it is joined
    vector<thread> workers;
    workers.emplace_back([&] {
        while (taken < 4000)
            for (int value : stack.popAll()) { sum += value; taken++; }
    });
    for (int t = 0; t < 4; t++) {
        workers.emplace_back([&, t] {
            for (int i = t * 1000; i < (t + 1) * 1000; i++) { stack.push(i); raiseTo(best, i); }
        });
    }
    for (thread& worker : workers) worker.join();
    assert(taken == 4000 && sum == 7998000);  // 0 + 1 + ... + 3999
    assert(best == 3999);
    cout << "All tests passed\n";
}
```

## 11. Fork-join and parallel speed

**Fork-join** is divide and conquer with threads: **fork** (start subtasks that may run in parallel), then **join** (wait for them and combine).

Add 8 numbers as a tree. First 4 additions run at the same time, then 2, then 1.

- **Work** is the total number of steps: the time on one processor. Here it is 7.
- **Span** is the longest chain of steps that must run one after another: the time with unlimited processors. Here it is 3.

On P processors the time is at least `max(work / P, span)`. A scheduler that never leaves a processor idle while a task is ready needs at most `work / P + span`.

**Speedup** is the time on one processor divided by the time on many. Because the time is never below the span, speedup never passes `work / span`, called the **parallelism**.

**Amdahl's law:** if a fraction p of the work can run in parallel on N processors, `speedup <= 1 / ((1 - p) + p / N)`. With p = 0.9, 10 processors give at most about 5.3, and no number of processors gives more than 10.

**Parallel merge sort** sorts the two halves in parallel. With an ordinary merge, the work is O(n log n) and the span is `n + n/2 + n/4 + ...`, which is O(n). So the parallelism is only O(log n). Merging in parallel too can bring the span down to O(log^3 n). The sequential algorithm is in [Merge sort](../04-sorting-searching/02-merge-sort.md).

Limit the depth. A new thread for every tiny piece costs far more than the sorting. In the code, `async(launch::async, f)` runs `f` in another thread and returns a **future**. Its `get()` waits until `f` has finished.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Sorts a[left, right). Only the top `depth` levels start new threads.
void mergeSort(vector<int>& a, int left, int right, int depth) {
    if (right - left <= 1) return;
    int mid = left + (right - left) / 2;
    if (depth > 0) {
        auto firstHalf = async(launch::async, [&] { mergeSort(a, left, mid, depth - 1); });  // fork
        mergeSort(a, mid, right, depth - 1);  // the current thread takes the other half
        firstHalf.get();                      // join
    } else {
        mergeSort(a, left, mid, 0);
        mergeSort(a, mid, right, 0);
    }
    vector<int> merged;
    merge(a.begin() + left, a.begin() + mid, a.begin() + mid, a.begin() + right,
          back_inserter(merged));
    copy(merged.begin(), merged.end(), a.begin() + left);
}

int main() {
    vector<int> a = {5, 2, 8, 1, 9, 3};
    mergeSort(a, 0, (int)a.size(), 2);
    assert((a == vector<int>{1, 2, 3, 5, 8, 9}));

    vector<int> none, mixed = {3, -1, 3, -7, 3};
    mergeSort(none, 0, 0, 3);
    mergeSort(mixed, 0, 5, 3);
    assert(none.empty() && (mixed == vector<int>{-7, -1, 3, 3, 3}));
    cout << "All tests passed\n";
}
```

The two threads write to different parts of `a`, and the parent reads both parts only after `get()`. So no lock is needed.

## 12. Solved problems

On LeetCode problems, LeetCode usually creates the threads and you add the waiting. In P9 you create them. P10 and P11 are classic problems, so they state their own rules. Each `main()` below creates and joins its threads, then checks.

### P1. Print in Order ([LeetCode 1114](https://leetcode.com/problems/print-in-order/), Easy)

**Problem:** Three threads call `first`, `second` and `third` on one object, in an unknown order. Make the output appear in the order first, second, third.

**Example:** if the threads start as third, second, first, the output is still `"firstsecondthird"`.

**Pattern:** Concurrency

**How to recognize it:** "Must run after" between different threads is a one-way wait.

**Brute force:** Loop on an atomic until your turn. It wastes processor time.

**Key idea:** Keep `step`, the number of the method that may print next. Each method waits for its number, prints, raises the number and wakes everyone.

**Dry run:** threads arrive as third, second, first.

| Event | step before | Result |
|---|---|---|
| third arrives | 1 | needs 3, sleeps |
| second arrives | 1 | needs 2, sleeps |
| first arrives | 1 | prints, step = 2, wakes both |
| third wakes | 2 | still false, sleeps again |
| second wakes | 2 | prints, step = 3, wakes third |
| third wakes | 3 | prints |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Foo {
    mutex m;
    condition_variable cv;
    int step = 1;  // which method may print next

public:
    Foo() {}

    void first(function<void()> printFirst) {
        unique_lock<mutex> lock(m);
        printFirst();
        step = 2;
        cv.notify_all();
    }
    void second(function<void()> printSecond) {
        unique_lock<mutex> lock(m);
        cv.wait(lock, [this] { return step == 2; });  // sleep until this is true
        printSecond();
        step = 3;
        cv.notify_all();
    }
    void third(function<void()> printThird) {
        unique_lock<mutex> lock(m);
        cv.wait(lock, [this] { return step == 3; });
        printThird();
    }
};

string run(const vector<int>& startOrder) {
    Foo foo;
    string out;
    vector<thread> threads;
    for (int id : startOrder) {
        threads.emplace_back([&, id] {
            if (id == 1) foo.first([&] { out += "first"; });
            if (id == 2) foo.second([&] { out += "second"; });
            if (id == 3) foo.third([&] { out += "third"; });
        });
    }
    for (thread& t : threads) t.join();
    return out;
}

int main() {
    vector<int> order = {1, 2, 3};
    do {  // all 6 start orders, including 1 3 2 and 3 2 1
        for (int repeat = 0; repeat < 20; repeat++) assert(run(order) == "firstsecondthird");
    } while (next_permutation(order.begin(), order.end()));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) work and O(1) space, because there are only three calls and one counter.

**Follow-up:** "Without a condition variable?" Use two `std::promise<void>` objects. `first` fulfils one, and `second` waits on its future.

### P2. Traffic Light Controlled Intersection ([LeetCode 1279](https://leetcode.com/problems/traffic-light-controlled-intersection/), Easy, Premium)

**Problem:** Each car is a thread on road 1 (A) or road 2 (B). Road A starts green. A car may cross only when its road is green. Call `turnGreen` only if its road is red.

**Example:** cars on roads A, A, B, B arrive one after another. A, A cross, the light turns once, then B, B cross.

**Pattern:** Concurrency

**How to recognize it:** Shared state (which road is green), and a check followed by actions that must not be interrupted. No car depends on another car arriving.

**Key idea:** One mutex around "check the light, switch if needed, cross". The lock holder switches the light itself, so no condition variable is needed. The price: even cars on the same road cross one at a time.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class TrafficLight {
    mutex m;
    int greenRoad = 1;  // road A

public:
    TrafficLight() {}

    void carArrived(int carId, int roadId, int direction,
                    function<void()> turnGreen, function<void()> crossCar) {
        (void)carId, (void)direction;  // both directions of a road share its light
        lock_guard<mutex> lock(m);  // held while crossing, so the light cannot change
        if (roadId != greenRoad) {
            turnGreen();
            greenRoad = roadId;
        }
        crossCar();
    }
};

int main() {
    TrafficLight light;
    string log;
    int shown = 1, crossed = 0;  // the test's own copy of the light
    auto arrive = [&](int road) {
        light.carArrived(0, road, 1,
            [&, road] { assert(road != shown); shown = road; log += 'G'; },  // never re-green
            [&, road] { assert(road == shown); crossed++; log += road == 1 ? 'A' : 'B'; });
    };
    for (int road : {1, 1, 2, 2}) arrive(road);  // one caller: the order is fixed
    assert(log == "AAGBB");

    vector<thread> cars;
    for (int i = 0; i < 20; i++) cars.emplace_back(arrive, 1 + i % 2);
    for (thread& car : cars) car.join();
    assert(crossed == 24);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) per car and O(1) space, not counting time spent waiting for the lock.

### P3. Print FooBar Alternately ([LeetCode 1115](https://leetcode.com/problems/print-foobar-alternately/), Medium)

**Problem:** One thread calls `foo`, which prints "foo" n times. Another calls `bar`, which prints "bar" n times. The output must be "foobar" repeated n times.

**Example:** `n = 2` gives `"foobarfoobar"`.

**Pattern:** Concurrency

**How to recognize it:** "Alternately" between two threads means each waits for its turn, then hands the turn over.

**Key idea:** One flag, `fooTurn`. Each thread waits for its value, prints and flips it. Only the other thread can be sleeping then, so `notify_one` is enough.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FooBar {
    int n;
    mutex m;
    condition_variable cv;
    bool fooTurn = true;

    void repeatOnTurn(bool myTurn, const function<void()>& print) {
        for (int i = 0; i < n; i++) {
            unique_lock<mutex> lock(m);
            cv.wait(lock, [&] { return fooTurn == myTurn; });
            print();
            fooTurn = !myTurn;
            cv.notify_one();
        }
    }

public:
    FooBar(int n) : n(n) {}
    void foo(function<void()> printFoo) { repeatOnTurn(true, printFoo); }
    void bar(function<void()> printBar) { repeatOnTurn(false, printBar); }
};

string run(int n) {
    FooBar fooBar(n);
    string out;
    thread b([&] { fooBar.bar([&] { out += "bar"; }); });
    thread a([&] { fooBar.foo([&] { out += "foo"; }); });
    a.join();
    b.join();
    return out;
}

int main() {
    assert(run(1) == "foobar");
    assert(run(2) == "foobarfoobar");
    string longest = run(1000);  // the largest n
    assert(longest.size() == 6000);
    for (int i = 0; i < 6000; i += 6) assert(longest.compare(i, 6, "foobar") == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for 2n prints. O(1) extra space.

### P4. Print Zero Even Odd ([LeetCode 1116](https://leetcode.com/problems/print-zero-even-odd/), Medium)

**Problem:** Three threads print the series 0 1 0 2 0 3 ... up to n. One prints only zeros, one only even numbers, one only odd numbers.

**Example:** `n = 2` gives `"0102"`.

**Pattern:** Concurrency

**How to recognize it:** Several threads take turns, and the current thread knows exactly who is next.

**Key idea:** Give each thread its own semaphore and pass a baton. Only `zero` starts with a permit. After a zero, it releases the odd or the even thread. That thread prints and releases `zero`.

**Dry run:** `n = 2`, permits written as (zero, odd, even). They start as (1, 0, 0). `zero` prints 0 and releases odd: (0, 1, 0). `odd` prints 1: (1, 0, 0). `zero` prints 0 and releases even: (0, 0, 1). `even` prints 2: (1, 0, 0). The output is `0102`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Semaphore {
    mutex m;
    condition_variable cv;
    int permits;
public:
    explicit Semaphore(int initial) : permits(initial) {}
    void acquire() {
        unique_lock<mutex> lock(m);
        cv.wait(lock, [this] { return permits > 0; });
        permits--;
    }
    void release() {
        lock_guard<mutex> lock(m);
        permits++;
        cv.notify_one();
    }
};

class ZeroEvenOdd {
    int n;
    Semaphore zeroGo{1}, oddGo{0}, evenGo{0};

    void numbers(int start, Semaphore& myTurn, const function<void(int)>& printNumber) {
        for (int i = start; i <= n; i += 2) {
            myTurn.acquire();
            printNumber(i);
            zeroGo.release();
        }
    }

public:
    ZeroEvenOdd(int n) : n(n) {}

    void zero(function<void(int)> printNumber) {
        for (int i = 1; i <= n; i++) {
            zeroGo.acquire();
            printNumber(0);
            (i % 2 == 1 ? oddGo : evenGo).release();  // who prints i
        }
    }
    void even(function<void(int)> printNumber) { numbers(2, evenGo, printNumber); }
    void odd(function<void(int)> printNumber) { numbers(1, oddGo, printNumber); }
};

string run(int n) {
    ZeroEvenOdd printer(n);
    string out;
    auto print = [&](int x) { out += to_string(x); };
    thread e([&] { printer.even(print); });
    thread o([&] { printer.odd(print); });
    thread z([&] { printer.zero(print); });
    e.join();
    o.join();
    z.join();
    return out;
}

int main() {
    assert(run(2) == "0102");
    assert(run(5) == "0102030405");
    assert(run(1) == "01");  // the even thread has nothing to do and must still return
    assert(run(11) == "010203040506070809" "010" "011");
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, with 2n prints. O(1) extra space.

### P5. Fizz Buzz Multithreaded ([LeetCode 1195](https://leetcode.com/problems/fizz-buzz-multithreaded/), Medium)

**Problem:** Four threads print 1 to n. One prints "fizz" (multiples of 3 only), one "buzz" (of 5 only), one "fizzbuzz" (of both), and one the other numbers.

**Example:** `n = 5` gives `1, 2, fizz, 4, buzz`.

**Pattern:** Concurrency

**How to recognize it:** Several threads share one counter. Each may act only when the counter has a certain property.

**Key idea:** All four run the same loop with a different test `mine`. Wait until the current number is yours **or** the work is over. The second half is what lets the threads exit. Use `notify_all`, because the sleepers wait for different things.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FizzBuzz {
    int n;
    int current = 1;
    mutex m;
    condition_variable cv;

    void play(const function<bool(int)>& mine, const function<void(int)>& print) {
        unique_lock<mutex> lock(m);
        while (true) {
            cv.wait(lock, [&] { return current > n || mine(current); });
            if (current > n) return;
            print(current);
            current++;
            cv.notify_all();
        }
    }

public:
    FizzBuzz(int n) : n(n) {}

    void fizz(function<void()> printFizz) {
        play([](int i) { return i % 3 == 0 && i % 5 != 0; }, [&](int) { printFizz(); });
    }
    void buzz(function<void()> printBuzz) {
        play([](int i) { return i % 5 == 0 && i % 3 != 0; }, [&](int) { printBuzz(); });
    }
    void fizzbuzz(function<void()> printFizzBuzz) {
        play([](int i) { return i % 15 == 0; }, [&](int) { printFizzBuzz(); });
    }
    void number(function<void(int)> printNumber) {
        play([](int i) { return i % 3 != 0 && i % 5 != 0; }, printNumber);
    }
};

string run(int n) {
    FizzBuzz game(n);
    string out;
    thread a([&] { game.fizz([&] { out += "fizz "; }); });
    thread b([&] { game.buzz([&] { out += "buzz "; }); });
    thread c([&] { game.fizzbuzz([&] { out += "fizzbuzz "; }); });
    thread d([&] { game.number([&](int x) { out += to_string(x) + " "; }); });
    for (thread* t : {&a, &b, &c, &d}) t->join();
    return out;
}

int main() {
    assert(run(5) == "1 2 fizz 4 buzz ");
    assert(run(15) == "1 2 fizz 4 buzz fizz 7 8 fizz buzz 11 fizz 13 14 fizzbuzz ");
    assert(run(1) == "1 ");  // three threads never print, but all must return
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, because each number wakes at most three other threads. O(1) extra space.

### P6. Design Bounded Blocking Queue ([LeetCode 1188](https://leetcode.com/problems/design-bounded-blocking-queue/), Medium, Premium)

**Problem:** Build a thread-safe first-in, first-out queue with a fixed capacity. `enqueue` waits while it is full. `dequeue` waits while it is empty. `size` returns the number of items.

**Example:** with capacity 2, a `dequeue` on the empty queue waits until some thread enqueues.

**Pattern:** Concurrency

**How to recognize it:** "Blocked until the queue is no longer full / empty" names two waiting rules. This is producer and consumer.

**Key idea:** One mutex, two condition variables. `enqueue` waits on `notFull` and then signals `notEmpty`. `dequeue` does the opposite. One new item can serve only one consumer, and one free place only one producer, so `notify_one` is enough.

**Dry run:** capacity 2, one producer P and one consumer C. The front of the queue is on the left.

| Call | What happens | Queue after |
|---|---|---|
| P: `enqueue(1)` | space | `[1]` |
| C: `dequeue()` | returns 1 | `[]` |
| C: `dequeue()` | empty, C sleeps | `[]` |
| P: `enqueue(0)` | space, wakes C, which returns 0 | `[]` |
| P: `enqueue(2)` | space | `[2]` |
| P: `enqueue(3)` | space | `[2, 3]` |
| P: `enqueue(4)` | full, P sleeps | `[2, 3]` |
| C: `dequeue()` | returns 2, wakes P, which adds 4 | `[3, 4]` |
| `size()` | 2 | `[3, 4]` |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class BoundedBlockingQueue {
    int capacity;
    queue<int> items;
    mutex m;
    condition_variable notFull, notEmpty;

public:
    BoundedBlockingQueue(int capacity) : capacity(capacity) {}  // capacity >= 1

    void enqueue(int element) {
        unique_lock<mutex> lock(m);
        notFull.wait(lock, [this] { return (int)items.size() < capacity; });
        items.push(element);
        notEmpty.notify_one();
    }
    int dequeue() {
        unique_lock<mutex> lock(m);
        notEmpty.wait(lock, [this] { return !items.empty(); });
        int element = items.front();
        items.pop();
        notFull.notify_one();
        return element;
    }
    int size() {
        lock_guard<mutex> lock(m);  // reading needs the lock too
        return (int)items.size();
    }
};

int main() {
    BoundedBlockingQueue small(2);
    vector<int> got;
    thread producer([&] { for (int x : {1, 0, 2, 3, 4}) small.enqueue(x); });
    thread consumer([&] { for (int i = 0; i < 3; i++) got.push_back(small.dequeue()); });
    producer.join();
    consumer.join();
    assert((got == vector<int>{1, 0, 2}) && small.size() == 2);
    assert(small.dequeue() == 3 && small.dequeue() == 4 && small.size() == 0);

    BoundedBlockingQueue tight(1);  // the smallest capacity: constant waiting on both sides
    atomic<long long> sum{0};
    vector<thread> workers;
    for (int t = 0; t < 4; t++) {
        workers.emplace_back([&] { for (int i = 1; i <= 500; i++) tight.enqueue(i); });
        workers.emplace_back([&] { for (int i = 0; i < 500; i++) sum += tight.dequeue(); });
    }
    for (thread& worker : workers) worker.join();
    assert(sum == 4LL * 500 * 501 / 2 && tight.size() == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) work per call, not counting waiting. O(capacity) space for the items.

**Follow-up:** "Use semaphores." `freeSlots` starts at the capacity and `filled` at 0. `enqueue` acquires `freeSlots` and releases `filled`, and `dequeue` does the reverse. The queue **still needs a mutex**, because several threads can hold permits at once.

### P7. The Dining Philosophers ([LeetCode 1226](https://leetcode.com/problems/the-dining-philosophers/), Medium)

**Problem:** Five philosophers, numbered 0 to 4, sit around five forks. Each is a thread that calls `wantsToEat`. It must pick up both neighbouring forks, eat and put them down, with no deadlock and no philosopher starving.

**Example:** philosophers 0 and 2 share no fork, so they may eat together. 0 and 1 may not.

**Pattern:** Concurrency

**How to recognize it:** Each thread needs **two** resources, each shared with a neighbour, in a circle. A circle is the risk of circular wait.

**Brute force:** One mutex for the whole table. Safe, but only one eats at a time.

**Key idea:** Philosopher i uses forks i and (i + 1) % 5. Everyone locks the **lower number first**. A thread only waits for a number higher than the ones it holds, so a circle of waiting is impossible.

**Dry run:** one possible run when all five arrive together. Philosophers 0 to 3 take forks 0 to 3. Philosopher 4 wants fork **0** first, so it waits while holding nothing. Fork 4 stays free, so philosopher 3 takes it and eats. If philosopher 4 had taken fork 4 first, all five would hold one fork and wait forever.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class DiningPhilosophers {
    array<mutex, 5> forks;

public:
    DiningPhilosophers() {}

    void wantsToEat(int philosopher, function<void()> pickLeftFork,
                    function<void()> pickRightFork, function<void()> eat,
                    function<void()> putLeftFork, function<void()> putRightFork) {
        int one = philosopher, two = (philosopher + 1) % 5;
        lock_guard<mutex> lower(forks[min(one, two)]);   // global order: lower number first
        lock_guard<mutex> higher(forks[max(one, two)]);
        pickLeftFork();
        pickRightFork();
        eat();
        putLeftFork();
        putRightFork();
    }
};

int main() {
    DiningPhilosophers table;
    array<atomic<bool>, 5> taken{};
    atomic<int> meals{0};
    auto dine = [&](int p, int times) {
        auto pick = [&](int f) { assert(!taken[f].exchange(true)); };  // nobody else holds it
        auto put = [&](int f) { taken[f] = false; };
        for (int i = 0; i < times; i++) {
            table.wantsToEat(p, [&] { pick(p); }, [&] { pick((p + 1) % 5); }, [&] { meals++; },
                             [&] { put(p); }, [&] { put((p + 1) % 5); });
        }
    };
    vector<thread> guests;
    for (int p = 0; p < 5; p++) guests.emplace_back(dine, p, 60);
    for (thread& guest : guests) guest.join();
    assert(meals == 300);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) work and O(1) space per meal.

**Follow-up:** "Can someone still starve?" `std::mutex` does not promise fairness. For a strict guarantee, serve requests in ticket order. Another deadlock fix lets at most 4 philosophers reach for forks.

### P8. Building H2O ([LeetCode 1117](https://leetcode.com/problems/building-h2o/), Medium)

**Problem:** 2n threads each print "H" and n threads each print "O". Every block of three in the output must hold two H and one O.

**Example:** `"OOHHHH"` may give `"HHOHHO"`. Both blocks form water.

**Pattern:** Concurrency

**How to recognize it:** "In groups of", with a fixed number of each kind. A thread must wait when its kind is already full in the current group.

**Key idea:** The current molecule has two H places and one O place. A thread waits for a free place of its kind, prints and takes it. Whoever fills the last place empties all places and wakes everyone. So nobody from the next molecule can print early.

**Dry run:** one possible run when threads arrive as O, O, H, H, H, H. The first O prints and the second sleeps (output `O`). Two H print and fill the molecule, which resets (`OHH`). The second O wakes and prints (`OHHO`). The last two H print and reset again (`OHHOHH`).

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class H2O {
    mutex m;
    condition_variable cv;
    int hydrogenUsed = 0;  // places taken in the current molecule
    bool oxygenUsed = false;

    void startNextIfFull() {
        if (hydrogenUsed == 2 && oxygenUsed) {
            hydrogenUsed = 0;
            oxygenUsed = false;
            cv.notify_all();  // H and O sleepers wait for different things
        }
    }

public:
    H2O() {}

    void hydrogen(function<void()> releaseHydrogen) {
        unique_lock<mutex> lock(m);
        cv.wait(lock, [this] { return hydrogenUsed < 2; });
        releaseHydrogen();
        hydrogenUsed++;
        startNextIfFull();
    }
    void oxygen(function<void()> releaseOxygen) {
        unique_lock<mutex> lock(m);
        cv.wait(lock, [this] { return !oxygenUsed; });
        releaseOxygen();
        oxygenUsed = true;
        startNextIfFull();
    }
};

bool makesWater(const string& water) {
    H2O builder;
    string out;
    vector<thread> atoms;
    for (char kind : water) {
        atoms.emplace_back([&, kind] {
            if (kind == 'H') builder.hydrogen([&] { out += 'H'; });
            else builder.oxygen([&] { out += 'O'; });
        });
    }
    for (thread& atom : atoms) atom.join();
    if (out.size() != water.size()) return false;
    for (size_t i = 0; i < out.size(); i += 3)
        if (count(out.begin() + i, out.begin() + i + 3, 'O') != 1) return false;
    return true;
}

int main() {
    assert(makesWater("HOH"));  // one molecule
    assert(makesWater("OOHHHH"));
    assert(makesWater(string(20, 'O') + string(40, 'H')));  // all oxygen first
    assert(makesWater(string(40, 'H') + string(20, 'O')));
    cout << "All tests passed\n";
}
```

**Complexity:** `notify_all` can wake every sleeper once per molecule, so there are O(n^2) wakeups in the worst case. O(1) extra space besides the sleeping threads.

**Follow-up:** "An H can print before any O arrives, unlike in the story. Make all three wait for each other." Count the **waiting** threads. When 2 H and 1 O wait, and the last set has finished, hand out 2 H permits and 1 O permit.

### P9. Web Crawler Multithreaded ([LeetCode 1242](https://leetcode.com/problems/web-crawler-multithreaded/), Medium, Premium)

**Problem:** Starting at `startUrl`, follow links and collect every URL you reach, but only through URLs with the same hostname (the part between `http://` and the next `/`). `htmlParser.getUrls(url)` returns a page's links and is slow, like a network call. URLs start with `http://`. Use several threads and fetch no page twice.

**Example:** `http://a.com` links to `http://a.com/x` and `http://b.com`. The result is the two `a.com` URLs.

**Pattern:** Concurrency, Graph BFS

**How to recognize it:** A graph search where visiting a node is a slow blocking call. Independent calls should wait in parallel.

**Brute force:** A [BFS](../08-graphs/02-bfs-and-dfs.md) with one thread is correct, but the waiting times add up. LeetCode's time limit is too tight for it.

**Key idea:** Share a queue, a `seen` set and a counter `busy` of workers that are fetching. An empty queue does **not** mean the work is over, because a busy worker may add links. Stop only when the queue is empty **and** `busy` is 0. Release the lock during `getUrls`.

**Dry run:** page T links to Y and N on the same host, and Y links to U. Two workers.

| Event | Queue | busy |
|---|---|---|
| start | T | 0 |
| W1 takes T. W2 sleeps: queue empty, but W1 is busy | | 1 |
| W1 adds Y and N, wakes W2 | Y, N | 0 |
| W1 takes Y, W2 takes N | | 2 |
| W2 finishes N (no links) and sleeps | | 1 |
| W1 finishes Y and adds U. One worker takes U | | 1 |
| U is done: queue empty and busy 0, both exit | | 0 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct HtmlParser {  // LeetCode provides this: remove it when you submit
    map<string, vector<string>> links;
    vector<string> getUrls(string url) {
        return links.count(url) ? links.at(url) : vector<string>{};
    }
};

class Solution {
    static string hostOf(const string& url) {
        size_t start = 7;  // the length of "http://"
        return url.substr(start, url.find('/', start) - start);
    }

public:
    vector<string> crawl(string startUrl, HtmlParser htmlParser) {
        const string host = hostOf(startUrl);
        unordered_set<string> seen{startUrl};
        queue<string> pending;
        pending.push(startUrl);
        int busy = 0;  // workers that are fetching a page now
        mutex m;
        condition_variable cv;

        auto worker = [&] {
            unique_lock<mutex> lock(m);
            while (true) {
                cv.wait(lock, [&] { return !pending.empty() || busy == 0; });
                if (pending.empty()) return;  // nothing left, and nobody can add more
                string url = pending.front();
                pending.pop();
                busy++;
                lock.unlock();  // never hold the lock during the slow call
                vector<string> links = htmlParser.getUrls(url);
                lock.lock();
                for (const string& link : links)
                    if (hostOf(link) == host && seen.insert(link).second) pending.push(link);
                busy--;
                cv.notify_all();
            }
        };

        vector<thread> workers;
        for (int i = 0; i < 8; i++) workers.emplace_back(worker);
        for (thread& t : workers) t.join();
        return vector<string>(seen.begin(), seen.end());
    }
};

set<string> run(const string& start, const map<string, vector<string>>& pages) {
    vector<string> found = Solution().crawl(start, HtmlParser{pages});
    return set<string>(found.begin(), found.end());
}

int main() {
    string a = "http://a.com", x = "http://a.com/x", b = "http://b.com";
    string trap = "http://a.com.evil.org";  // starts like a.com, but is another host
    map<string, vector<string>> pages = {{a, {x, b, trap}}, {x, {a, x}}, {b, {a}}};
    assert((run(a, pages) == set<string>{a, x}));  // cycles are fine
    assert((run(b, pages) == set<string>{b}));     // no link on the same host

    map<string, vector<string>> chain;  // the queue is empty most of the time: do not stop early
    for (int i = 0; i < 100; i++) chain[a + "/" + to_string(i)] = {a + "/" + to_string(i + 1)};
    assert(run(a + "/0", chain).size() == 101);
    cout << "All tests passed\n";
}
```

**Complexity:** with V pages, E links and URL length at most L, each page is fetched once and each link checked once: O((V + E) * L) time on average, not counting the fetches. O((V + E) * L) space in the worst case, for the URLs and the link lists being read.

**Follow-up:** "How many threads?" They mostly wait for the network, so more threads than processor cores helps. Too many waste memory and may overload the site.

### P10. Thread pool with futures (Classic, Hard)

**Problem:** Build a `ThreadPool` with a fixed number of **worker** threads. `submit(f)` takes a function with no arguments. It does not wait for `f` to run. It returns a **future**: a handle whose `get()` waits for the result. `shutdown()`, also called by the destructor, lets every accepted task finish and then joins the workers.

**Rules and limits:**

- 1 to 64 workers and at most 100000 tasks. Each accepted task runs exactly once, and workers take tasks in submit order.
- If a task throws, `get()` on its future throws that exception. The worker stays alive.
- `submit` after `shutdown` throws `runtime_error`. A second `shutdown` does nothing.
- Only the owner of the pool calls `shutdown`: never a task, and never two threads at once.
- A task must not wait for another task of the same pool.

**Example:** a pool of 2 gets tasks A, B and C, which return the squares of 1, 2 and 3. The three `get()` calls give 1, 4 and 9, whichever worker ran each task.

**Pattern:** Concurrency

**How to recognize it:** "A fixed number of threads", "many tasks" and "get the result later". The callers produce work and the workers consume it. So this is [producer and consumer](#6-producer-and-consumer) with a queue of **functions**, plus the close flag so that workers can stop.

**Brute force:** Start a new thread for each task with `async(launch::async, f)`. The results are right. But n tasks create and destroy n threads, and n slow tasks keep n threads alive at once, which the system may refuse.

**Key idea:**

1. Each worker loops. It waits until the queue has a task **or** the pool is stopping. If the queue is empty, it returns. Else it takes the front task, unlocks and runs it. A worker leaves only when the queue is empty, so no accepted task is lost.
2. Tasks return different types, but one queue needs one type: `function<void()>`, which holds any function with no arguments and no result. A `packaged_task<R()>` wraps `f`, where `R` is its return type. Running it stores the return value, or the exception, in its future. It cannot be copied, so the queued function holds a `shared_ptr` to it (a pointer whose copies share one object).

**Dry run:** 2 workers. A and B are slow, so C has to wait.

| Step | Event | Queue after | Worker 1 | Worker 2 |
|---|---|---|---|---|
| 1 | the pool starts | `[]` | sleeps | sleeps |
| 2 | `submit(A)`, worker 1 takes it | `[]` | runs A | sleeps |
| 3 | `submit(B)`, worker 2 takes it | `[]` | runs A | runs B |
| 4 | `submit(C)`, no worker is free | `[C]` | runs A | runs B |
| 5 | `shutdown()` sets `stopping` and waits in `join` | `[C]` | runs A | runs B |
| 6 | B ends. The queue is not empty, so C is taken | `[]` | runs A | runs C |
| 7 | A ends. Queue empty and stopping | `[]` | returns | runs C |
| 8 | C ends. `shutdown` can finish | `[]` | returned | returns |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class ThreadPool {
    vector<thread> workers;
    queue<function<void()>> tasks;
    mutex m;
    condition_variable cv;
    bool stopping = false;  // the close flag

    void work() {
        while (true) {
            function<void()> task;
            {
                unique_lock<mutex> lock(m);
                cv.wait(lock, [this] { return stopping || !tasks.empty(); });
                if (tasks.empty()) return;  // so we are stopping, and nothing is left
                task = move(tasks.front());
                tasks.pop();
            }       // unlock first: other workers must not wait while this task runs
            task();  // never throws: packaged_task stores the exception in the future
        }
    }

public:
    explicit ThreadPool(int threadCount) {  // threadCount >= 1
        for (int i = 0; i < threadCount; i++) workers.emplace_back([this] { work(); });
    }

    template <class F>
    auto submit(F f) -> future<decltype(f())> {  // decltype(f()): the type f returns
        using R = decltype(f());
        // shared_ptr, because std::function needs a callable that can be copied
        auto task = make_shared<packaged_task<R()>>(move(f));
        future<R> result = task->get_future();
        {
            lock_guard<mutex> lock(m);
            if (stopping) throw runtime_error("pool is shut down");
            tasks.push([task] { (*task)(); });
        }
        cv.notify_one();  // one new task needs one worker
        return result;
    }

    void shutdown() {
        {
            lock_guard<mutex> lock(m);
            stopping = true;
        }
        cv.notify_all();  // every sleeping worker must see the flag
        for (thread& worker : workers)
            if (worker.joinable()) worker.join();  // a second call finds nothing to join
    }

    ~ThreadPool() { shutdown(); }
};

int main() {
    ThreadPool pool(2);
    auto a = pool.submit([] { return 1 * 1; });
    auto b = pool.submit([] { return 2 * 2; });
    auto c = pool.submit([] { return 3 * 3; });
    assert(a.get() == 1 && b.get() == 4 && c.get() == 9);

    { ThreadPool idle(3); }  // no tasks: the destructor must still wake and join everyone

    ThreadPool single(1);
    auto bad = single.submit([]() -> int { throw runtime_error("boom"); });
    auto good = single.submit([] { return string("still alive"); });
    bool rethrown = false;
    try { bad.get(); } catch (const runtime_error&) { rethrown = true; }
    assert(rethrown && good.get() == "still alive");

    atomic<int> done{0};
    for (int i = 0; i < 10000; i++) pool.submit([&done] { done++; });  // futures not needed
    pool.shutdown();  // must run whatever is still queued
    assert(done == 10000);
    pool.shutdown();  // harmless
    bool refused = false;
    try { pool.submit([] {}); } catch (const runtime_error&) { refused = true; }
    assert(refused);
    cout << "All tests passed\n";
}
```

**Complexity:** each task is pushed and popped once, so n tasks cost O(n) queue work on average over all calls, not counting the tasks, waiting or the copying of what a task captures. Space is O(w + n) for w workers and up to n queued tasks or unread results.

**Edge cases:** destroying a pool with no tasks, a task that returns `void`, a task that throws. If nobody calls `get()`, a stored exception is silently dropped.

**Follow-up:** "A task submits a subtask and calls `get()` on it. What can go wrong?" If every worker does this, all of them wait, and no worker is left to run the subtasks. That is a deadlock. Do not block inside a task, use a separate pool for subtasks, or let a waiting worker run queued tasks meanwhile. "The queue grows without limit?" Bound it as in [P6](#p6-design-bounded-blocking-queue-leetcode-1188-medium-premium), so that `submit` waits while it is full.

### P11. Read-write lock that does not starve writers (Classic, Hard)

**Problem:** Build a read-write lock without `shared_mutex`. Readers call `lock_shared` and `unlock_shared`, and many may be inside together. A writer calls `lock` and `unlock`, and is alone inside. A waiting writer must get in even if new readers keep arriving, and no reader may starve either.

**Rules and limits:**

- Threads enter in **arrival order**. A thread arrives when the lock gives it a place in line. Readers that are next to each other in line may be inside together.
- `try_lock_shared` never waits for a holder or for the line. It enters and returns true only if no writer is inside and nobody is in line. Else it returns false.
- At most 100 threads use the lock. Each holder unlocks once, from the same thread. A holder does not ask for the lock again.

**Example:** readers R1 and R2, a writer W and a reader R3 arrive in this order, before anyone leaves. R1 and R2 read together. W waits for both. R3 waits behind W, although only readers are inside when it arrives.

**Pattern:** Concurrency

**How to recognize it:** "Many readers or one writer" is a [read-write lock](#8-read-write-locks). "Must not starve, even if new readers keep arriving" says that "enter if nothing conflicts" is not enough: the lock must remember who came first. It builds on the [wait loop](#4-condition-variables-and-the-wait-loop) and on the ticket order named in the follow-up of [P7](#p7-the-dining-philosophers-leetcode-1226-medium).

**Brute force:** One plain mutex for everyone is safe, but readers cannot share, and C++ promises no order among the waiters. The first idea for sharing, "a reader enters whenever no writer is inside", allows starvation: if a new reader always arrives before the last one leaves, the reader count never reaches 0 and the writer waits forever.

**Key idea:** Use **tickets**, like the numbers in a queue at a bank.

1. Each arrival takes the number `nextTicket`. Only the **front** thread, whose number equals `nowServing`, may enter.
2. At the front, a reader waits until no writer is inside. A writer waits until **nobody** is inside.
3. On entering, a thread raises `nowServing`. A waiting writer does not, so it holds back everyone behind it until the readers inside have left.
4. Only the front can pass, so wake only the front. Ticket t sleeps on condition variable number `t % 128`. The tickets in line are consecutive and at most 100, so no two sleepers share one.

Why nobody starves, if every holder unlocks: only the threads with smaller tickets can go before you, and that set never grows. While the front thread waits, nobody new enters, so the holders in its way all leave. Each change that can let it in also wakes it. Then it enters. (This assumes that no thread waits forever for the short inner mutex `m`.)

The method names are the standard ones, so `lock_guard` and `shared_lock` work with this class.

**Dry run:** the example. "Line" lists the threads that wait.

| Step | Event | nextTicket | nowServing | readers | writing | Line |
|---|---|---|---|---|---|---|
| 1 | R1 takes ticket 0 and enters | 1 | 1 | 1 | no | |
| 2 | R2 takes ticket 1 and enters | 2 | 2 | 2 | no | |
| 3 | W takes ticket 2: its turn, but readers are inside | 3 | 2 | 2 | no | W |
| 4 | R3 takes ticket 3: not its turn | 4 | 2 | 2 | no | W, R3 |
| 5 | R1 leaves | 4 | 2 | 1 | no | W, R3 |
| 6 | R2 leaves, count 0, wake W. W enters | 4 | 3 | 0 | yes | R3 |
| 7 | W leaves, wake R3. R3 enters | 4 | 4 | 1 | no | |
| 8 | R3 leaves | 4 | 4 | 0 | no | |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class FairSharedMutex {
    mutex m;
    array<condition_variable, 128> turn;  // ticket t sleeps on turn[t % 128]
    long long nextTicket = 0;  // the number for the next thread that arrives
    long long nowServing = 0;  // only this number may enter now
    int readers = 0;           // readers inside
    bool writing = false;      // a writer is inside

    void wakeFront() { turn[nowServing % 128].notify_all(); }

public:
    void lock_shared() {
        unique_lock<mutex> guard(m);
        long long mine = nextTicket++;
        turn[mine % 128].wait(guard, [&] { return mine == nowServing && !writing; });
        readers++;
        nowServing++;
        wakeFront();  // the new front may be a reader, which can join now
    }
    bool try_lock_shared() {  // enter only if no waiting is needed
        lock_guard<mutex> guard(m);
        if (writing || nowServing != nextTicket) return false;  // never pass a waiting thread
        nextTicket++;
        nowServing++;
        readers++;
        return true;
    }
    void unlock_shared() {
        lock_guard<mutex> guard(m);
        if (--readers == 0) wakeFront();  // the front may be a writer
    }
    void lock() {
        unique_lock<mutex> guard(m);
        long long mine = nextTicket++;
        turn[mine % 128].wait(guard, [&] { return mine == nowServing && !writing && readers == 0; });
        writing = true;
        nowServing++;  // the next in line still waits, because writing is true
    }
    void unlock() {
        lock_guard<mutex> guard(m);
        writing = false;
        wakeFront();
    }
    long long waiting() {  // threads in line, used by the test
        lock_guard<mutex> guard(m);
        return nextTicket - nowServing;
    }
};

int main() {
    FairSharedMutex rw;
    rw.lock_shared();  // R1 is this thread
    thread([&] { shared_lock<FairSharedMutex> r2(rw); }).join();  // readers share, or this hangs

    int value = 0, seenByLateReader = -1;
    thread writer([&] { lock_guard<FairSharedMutex> w(rw); value = 42; });
    while (rw.waiting() < 1) this_thread::yield();  // until the writer is in line
    thread([&] { assert(!rw.try_lock_shared()); }).join();  // a new reader cannot pass it
    thread late([&] { shared_lock<FairSharedMutex> r3(rw); seenByLateReader = value; });
    while (rw.waiting() < 2) this_thread::yield();
    rw.unlock_shared();  // R1 leaves
    writer.join();
    late.join();
    assert(seenByLateReader == 42);  // the writer went first

    assert(rw.try_lock_shared());  // edge: a free lock
    rw.unlock_shared();

    int first = 0, second = 0;  // writers keep these two equal
    vector<thread> workers;
    for (int t = 0; t < 3; t++) {
        workers.emplace_back([&] {
            for (int i = 0; i < 300; i++) { lock_guard<FairSharedMutex> w(rw); first++; second++; }
        });
        workers.emplace_back([&] {
            for (int i = 0; i < 300; i++) { shared_lock<FairSharedMutex> r(rw); assert(first == second); }
        });
    }
    for (thread& worker : workers) worker.join();
    assert(first == 900 && second == 900 && rw.waiting() == 0);
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) work per call, apart from waiting. Each `wakeFront` wakes at most one sleeper (not counting spurious wakeups). The lock uses O(1) space: 128 condition variables, a fixed number.

**Edge cases:** a thread that holds a read lock and asks for another can deadlock: if a writer arrived in between, the second request waits behind the writer, and the writer waits for the first. Asking for the write lock while holding a read lock always deadlocks.

**Follow-up:** "Give writers priority instead." Count the waiting writers, and let a reader enter only when no writer is inside **or waiting**. Writers get in sooner, but a steady stream of writers now starves the readers. "Why not one condition variable and `notify_all`?" It is correct and shorter. But each change then wakes every sleeper although only the front can pass, so letting k waiting threads in can cost O(k^2) wake-ups.

## Common pitfalls

1. **`if` before `wait`.** `if (!ready) cv.wait(lock);` continues after a spurious wakeup, or after another thread took the item. Use `cv.wait(lock, predicate)`.
2. **`notify_one` with mixed waiters.** In Fizz Buzz it may wake a thread whose number has not come. It sleeps again, and all may wait forever. Use `notify_all`.
3. **A mutex used as a signal.** Locking it in the constructor and unlocking it from another thread is undefined behaviour. Use a condition variable or a semaphore.
4. **Check-then-act in two steps.** `if (!q.empty()) q.pop();` breaks if each call locks separately. Offer one method that holds one lock across both.
5. **A wait with no way out.** If the predicate forgets "the work is over", some thread sleeps forever and `join` never returns.
6. **A guard with no name.** `lock_guard<mutex>{m};` creates a temporary that unlocks at once. Write `lock_guard<mutex> lock(m);`.
7. **Slow calls under a lock.** A network call inside the critical section puts all threads in a line. Unlock for the call.
8. **`sleep` or `volatile` as synchronization.** Neither makes shared data safe in C++.

## Practice list

- [ ] [Design HashMap](https://leetcode.com/problems/design-hashmap/) (LeetCode 706, Easy): add one lock for each group of buckets.
- [ ] [Logger Rate Limiter](https://leetcode.com/problems/logger-rate-limiter/) (LeetCode 359, Easy, Premium): the time check and the update need one lock.
- [ ] [Min Stack](https://leetcode.com/problems/min-stack/) (LeetCode 155, Medium): one lock must cover the values and the minimums together.
- [ ] [Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) (LeetCode 622, Medium): turn it into a bounded blocking queue.
- [ ] [LRU Cache](https://leetcode.com/problems/lru-cache/) (LeetCode 146, Medium): explain why `get` cannot use only a read lock (it changes the order).
- [ ] [Sort an Array](https://leetcode.com/problems/sort-an-array/) (LeetCode 912, Medium): write parallel merge sort with a depth limit.

## Interview questions

<details>
<summary><strong>Q1. What is the difference between a mutex and a semaphore with one permit?</strong></summary>

A mutex has an owner, so only the thread that locked it may unlock it. A semaphore has no owner, so any thread may release it. I use a mutex to protect data, and a semaphore to count resources or to send a signal.

</details>

<details>
<summary><strong>Q2. Why does a condition variable need a mutex?</strong></summary>

The waiter must check the state and go to sleep without a gap. In a gap, another thread could change the state and notify, and the notification would be lost. `wait` releases the mutex and sleeps as one step.

</details>

<details>
<summary><strong>Q3. How do you prevent deadlock?</strong></summary>

It needs all four conditions at once, so breaking one is enough. I usually break circular wait with a global lock order, or I take both locks with `scoped_lock`. I also avoid calling unknown code while I hold a lock.

</details>

<details>
<summary><strong>Q4. You run a program on 8 cores. Why is it not 8 times faster?</strong></summary>

Amdahl's law: the sequential part limits the speedup. Threads also wait for locks and memory, and switching costs time. In **false sharing**, cores slow each other down by writing different variables that sit in the same cache line, the small block of memory a cache moves at once.

</details>
