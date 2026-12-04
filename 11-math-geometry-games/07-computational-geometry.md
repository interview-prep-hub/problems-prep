# Computational Geometry

> **Level:** Advanced · **Priority:** T2 · **Time:** 240 min · **Read first:** [Sorting With a Custom Order](../04-sorting-searching/05-custom-sorting.md), [Number Basics](01-number-basics.md) · **Next:** [Game Theory](08-game-theory.md)

Computational geometry solves problems about points, lines and shapes. Most interview questions need only a few small tools. The most important one is a formula called the cross product.

## Quick revision

- A **vector** is an arrow from one point to another: `B - A = (bx - ax, by - ay)`.
- **Dot product** `ux*vx + uy*vy`: positive means an angle below 90 degrees, zero means a right angle, negative means above 90.
- **Cross product** `ux*vy - uy*vx`: positive means `v` is a left turn from `u` (counter-clockwise), negative means a right turn, zero means the same line.
- **Orientation** of A, B, C is the sign of `cross(B - A, C - A)`.
- Stay in **integers**. Compare squared distances, and compare slopes by cross multiplication. With coordinates up to 10^9 in size, a cross product fits in `long long`.
- **Segments** cross when each one has the ends of the other on opposite sides. Handle touching and collinear (on one line) cases separately.
- **Shoelace:** twice the area of a simple polygon is `|sum of cross(p[i], p[i+1])|`.
- **Point in polygon:** shoot a ray to the right. An odd number of crossings means inside.
- **Convex hull:** sort the points, build a lower and an upper chain, and pop while the last turn is wrong. O(n log n).
- **Axis-aligned rectangles** overlap when their x ranges overlap **and** their y ranges overlap.
- **Circle and rectangle:** move the center to the nearest point of the rectangle, then compare the squared distance with `r*r`.
- **Angular sweep:** turn points into angles, sort, append a copy plus 360, and use a sliding window.
- **Manhattan distance** becomes `max(|du|, |dv|)` with `u = x + y` and `v = x - y`.
- **Line sweep:** move a line across the plane and stop only at events.

## How to recognize it

Ask these questions. If the first three answers are yes, you need the tools of this chapter.

1. Does the input hold **coordinates**: points, segments, rectangles, circles or polygons?
2. Does the answer depend on **shape**: turning, crossing, inside or outside, area, boundary, angle or straight lines?
3. Do **both** x and y matter at the same time? (If one axis is enough, it is a sorting or interval problem.)
4. Can you reduce the question to a **sign test** or a **squared distance**? Then you can solve it exactly with integers.

Then find the tool.

| Words in the problem | Tool | The idea |
|---|---|---|
| "turn left or right", "which side of the line" | Orientation | Sign of a cross product |
| "do the two segments intersect", "does the path cross itself" | Segment intersection | Four orientation tests |
| "collinear", "points on the same line" | Slopes as reduced fractions | Fix one point, group the others |
| "area of the polygon", vertices given in order | Shoelace formula | Sum of cross products |
| "integer points inside the polygon" | Pick theorem | Area and boundary points give the inner points |
| "is the point inside the region" | Point in polygon | Count ray crossings |
| "fence", "rubber band", "outer boundary", "smallest convex shape" | Convex hull | Monotone chain |
| "farthest pair of points" with large n | Rotating calipers | Only hull points can be farthest |
| "rectangles overlap", "total area covered by two" | Rectangle intersection | Solve x and y separately |
| "circle", "radius", "within distance r" | Squared distance | `dx*dx + dy*dy <= r*r` |
| "is it a square", "rectangle with tilted sides" | Distances and diagonals | Compare squared lengths and midpoints |
| "field of view", "angle", "rotate to see the most points" | Angular sweep | Sorted angles and a window |
| "largest Manhattan distance", `abs(dx) + abs(dy)` | Manhattan rotation | `u = x + y`, `v = x - y` |
| "king moves", "move in 8 directions", cost is `max(abs(dx), abs(dy))` | Chebyshev distance | A direct formula, no search |
| "area covered by many shapes", "do any two of n segments touch" | Line sweep | Process events from left to right |

**Not this pattern if:**

| You see | Use instead | Why |
|---|---|---|
| "k closest points to the origin" | [Top K With Heaps](../05-core-patterns/14-top-k-and-heaps.md) | Distance is only a sorting key. |
| "connect all points at minimum cost" | [Minimum Spanning Trees](../08-graphs/11-minimum-spanning-tree.md) | The points are graph nodes, and the distance is an edge weight. |
| A grid with walls and "fewest moves" | [BFS Shortest Path Patterns](../08-graphs/04-bfs-shortest-path-patterns.md) | Walls break every distance formula. You must search. |
| "meetings", "how many intervals overlap at one time" | [Difference Arrays and Sweep Line](../05-core-patterns/07-difference-array-and-sweep-line.md) | Only one axis exists. |
| Rectangles with sides along the axes, built from the given points | [Hashing Patterns](../02-arrays-strings-hashing/04-hashing-patterns.md) | Two opposite corners fix the other two. Look them up. |
| "closest pair of points" | [Divide and Conquer](../06-recursion-backtracking-greedy/05-divide-and-conquer.md) | Split by x. Only a thin middle strip needs extra work. |
| "choose a meeting point with the smallest **sum** of Manhattan distances" | [Quickselect](../04-sorting-searching/03-quick-sort-and-quickselect.md) (the median) | The sum splits into x and y, and the median is best on each. |
| A DP of the form "minimum of `m[j] * x + b[j]` over all j" | [DP Optimizations](../09-dynamic-programming/15-dp-optimizations.md) (convex hull trick) | The hull is over lines, inside a DP. |
| "many queries: which points are in this box, or nearest to me" | [Spatial Data Structures](../12-advanced-data-structures/12-spatial-data-structures.md) | You need an index over the points. |

## 1. The idea in plain English

You walk straight from home (A) to a shop (B). Now you see a tree (C). Is the tree on your **left**, on your **right**, or **straight ahead**? Many geometry problems are built on this one question.

```text
        C = (2, 3)   left of the walk

A = (0, 0) ------------> B = (4, 0)      D = (6, 0)  straight ahead

        E = (2, -1)  right of the walk
```

Take the arrow from A to B and the arrow from A to the tree. Multiply them "crosswise": `ux*vy - uy*vx`.

| Tree | u = B - A | v = tree - A | ux*vy - uy*vx | Meaning |
|---|---|---|---|---|
| C (2, 3) | (4, 0) | (2, 3) | 4\*3 - 0\*2 = **12** | positive: left |
| E (2, -1) | (4, 0) | (2, -1) | 4\*(-1) - 0\*2 = **-4** | negative: right |
| D (6, 0) | (4, 0) | (6, 0) | 4\*0 - 0\*6 = **0** | zero: same line |

No angles, no roots, no decimals. Here the y axis points up. On a screen it points down, so left and right look swapped.

## 2. Points, vectors, dot and cross

A **point** is a place, `(x, y)`. A **vector** is a step with a direction and a length. The step from A to B is `B - A`. Its length is `sqrt(x*x + y*y)`.

### Dot product: how much do they point the same way?

`dot(u, v) = ux*vx + uy*vy`. It equals `|u| * |v| * cos(angle between them)`, where `|u|` means the length of u.

| u | v | dot | Angle |
|---|---|---|---|
| (3, 0) | (2, 2) | 6 | below 90 degrees |
| (3, 0) | (0, 5) | 0 | exactly 90 degrees |
| (3, 0) | (-1, 1) | -3 | above 90 degrees |

### Cross product: which way is the turn?

`cross(u, v) = ux*vy - uy*vx`. It equals `|u| * |v| * sin(angle from u to v)`.

- The **sign** gives the turn from u to v: positive is counter-clockwise, negative is clockwise.
- **Zero** means the vectors are parallel (same or opposite direction), or one of them is zero.
- The **size** `|cross|` is the area of the parallelogram built on u and v. The triangle with those two sides has half that area.

**Orientation** of three points A, B, C is the sign of `cross(B - A, C - A)`.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

struct Point {
    long long x, y;
};

Point operator-(Point a, Point b) { return {a.x - b.x, a.y - b.y}; }
long long dot(Point u, Point v) { return u.x * v.x + u.y * v.y; }
long long cross(Point u, Point v) { return u.x * v.y - u.y * v.x; }

// > 0: a -> b -> c turns left, < 0: turns right, 0: all on one line
long long orient(Point a, Point b, Point c) { return cross(b - a, c - a); }

long long dist2(Point a, Point b) { return dot(a - b, a - b); }  // squared distance

int main() {
    assert(orient({0, 0}, {4, 0}, {2, 3}) == 12);
    assert(orient({0, 0}, {4, 0}, {2, -1}) == -4);
    assert(dot({3, 0}, {-1, 1}) == -3);
    assert(dist2({1, 1}, {4, 5}) == 25);
    cout << "All tests passed\n";
}
```

### Use exact integers, not floating point

A `double` rounds: `0.1 + 0.2 == 0.3` is false. In geometry, "is it exactly on the line?" is often the whole question, so a tiny error gives a wrong answer.

| You want to | Risky way | Exact way |
|---|---|---|
| Compare two distances | `sqrt(a) < sqrt(b)` | Compare the squared distances |
| Test three points on one line | Compare two slopes with `/` | `cross(B - A, C - A) == 0` |
| Compare slopes `a/b` and `c/d`, with `b, d > 0` | `a / (double)b < c / (double)d` | `a * d < c * b` |
| Report a polygon area | Add up `double` values | Keep **twice** the area as an integer, and halve at the end |

**How big can the numbers get?** Say every coordinate is between `-C` and `C`. A difference is at most `2C`. A product of two differences is at most `4C^2` in size. A cross product or a squared distance combines two products, so it is at most `8C^2`.

| C | 8C^2 | Type |
|---|---|---|
| 10^4 | 8 * 10^8 | `int` is enough |
| 10^9 | 8 * 10^18 | `long long` is enough (its limit is about 9.2 * 10^18) |
| above about 10^9 | more | `__int128`, a 128-bit GCC type |

Use `double` only for true lengths, angles and crossing points.

## 3. Do two segments touch?

A **segment** is the straight piece between two end points. Segments AB and CD **properly cross** when C and D are on opposite sides of the line through A and B, **and** A and B are on opposite sides of the line through C and D. One of the two tests is not enough:

```text
      C                         C
      |                         |
A-----+-----B                   |     A-----B
      |                         |
      D                         D
both tests pass: they cross     C and D are on opposite sides of line AB,
                                but A and B are on the same side of line CD
```

A side is the sign of an orientation, so compute four of them: `o1 = orient(A, B, C)`, `o2 = orient(A, B, D)`, `o3 = orient(C, D, A)`, `o4 = orient(C, D, B)`.

**Rule:** two segments share a point **exactly when** `o1, o2` have strictly opposite signs and `o3, o4` have strictly opposite signs, **or** some end point lies on the other segment.

- If the rule holds, they share a point. An end point on the other segment is a shared point. With strictly opposite signs, segment CD reaches line AB, and segment AB reaches line CD. The two lines are different, so they meet in only one point. That point is on both segments.
- If they share a point and no end point lies on the other segment, the point is strictly inside both. The segments cannot be on one line, because two overlapping pieces of one line always put an end of one on the other. So the lines cross only there, and each segment has its ends on both sides.

The code is in [P6](#p6-segment-intersection-classic-medium).

**Where do they cross?** Write the point as `A + t * r`, with `r = B - A` and `s = D - C`. It lies on line CD when `cross(A + t*r - C, s) = 0`. Solving gives `t = cross(C - A, s) / cross(r, s)`. A zero denominator means the segments are parallel. For A (0,0), B (4,4), C (0,4), D (4,0): `t = -16 / -32 = 0.5`, so the point is (2, 2).

## 4. Area of a polygon

A **polygon** is a closed shape made of straight sides. It is **simple** when its sides do not cross or touch, except that neighbor sides share a corner.

The **shoelace formula** walks the corners in order. For each side from `p` to the next corner `q`, it adds `cross(p, q)`, which is twice the signed area of the triangle (origin, p, q). Triangles that turn counter-clockwise around the origin add area. Triangles that turn clockwise remove it. Everything outside the polygon is added and removed equally often, so only the inside stays.

- `area = |sum| / 2`.
- The sum is positive when the corners are listed counter-clockwise, and negative when clockwise.

The code and a trace are in [P2](#p2-shoelace-formula-classic-easy).

### Pick theorem

A **lattice point** is a point with integer coordinates. For a simple polygon whose corners are all lattice points:

`area = inside + onBoundary / 2 - 1`

For the rectangle from (0,0) to (4,3): the area is 12, the boundary has 14 lattice points, and 3 \* 2 = 6 are inside. Check: `6 + 14/2 - 1 = 12`.

A side with steps `dx` and `dy` holds `gcd(|dx|, |dy|)` lattice points, counting one of its two ends. (`gcd` is the greatest common divisor, see [Number Basics](01-number-basics.md).) Add this over all sides to get `onBoundary`. Then `inside = (twiceArea - onBoundary + 2) / 2`. Use it when a problem asks to **count integer points** in a polygon with huge coordinates.

## 5. Convex hull

A shape is **convex** when the segment between any two of its points stays inside it. The **convex hull** of a set of points is the smallest convex polygon that holds them all. Hammer nails at the points and stretch a rubber band around them. The band takes the shape of the hull.

```text
y
3 .  .  .  D  .        hull corners, counter-clockwise: A, E, D, B
2 .  B  .  .  .        C is inside
1 .  .  C  .  .
0 A  .  .  .  E
  0  1  2  3  4  x
```

**Andrew's monotone chain** is the method to remember:

1. Sort the points by x, then by y.
2. Walk from left to right and build the **lower chain**. Walking along it counter-clockwise, every turn must be to the left. Before you add a point `p`, look at the last two points of the chain. While they and `p` do not make a left turn, delete the last one. It is on or above the line from its neighbor to `p`, so it cannot be a lower corner.
3. Walk from right to left and build the **upper chain** with the same rule.
4. Join the chains. The two ends appear in both, so do not repeat them.

The chain is a [stack](../03-linked-lists-stacks-queues/05-stack-from-zero.md). The code and a trace are in [P9](#p9-convex-hull-classic-hard).

### Two other hull algorithms

| Method | Idea | Time | When |
|---|---|---|---|
| **Graham scan** | Start at the lowest point (leftmost if tied), sort the others by angle around it, then scan once and pop wrong turns | O(n log n) | Same power. Points on the last ray need care if you keep boundary points |
| **Jarvis march** (gift wrapping) | Start at the leftmost point (lowest if tied). Repeatedly pick the next corner so that no point is to the right of the new side (farthest if tied) | O(n \* h), where h is the number of hull corners | Good when h is very small, bad when all points are corners |

On the picture, Jarvis goes from A to E, D, B and back to A.

### Rotating calipers

**Calipers** are a tool with two parallel jaws that measure width. Imagine two parallel lines that press on a convex polygon from opposite sides, and turn them all the way around. The corners they touch are the candidates for the **farthest two points**.

In code: for each side of the hull, find the corner farthest from that side. As you move to the next side, that corner only moves **forward**. So the work after building the hull is O(h). To compare heights above a side, compare triangle areas.

```cpp compile
struct Point { long long x, y; };

// hull: at least 3 convex hull corners, counter-clockwise, no three on one line
long long diameterSquared(const vector<Point>& hull) {
    auto dist2 = [](Point a, Point b) {
        return (a.x - b.x) * (a.x - b.x) + (a.y - b.y) * (a.y - b.y);
    };
    int n = hull.size(), far = 1;
    long long best = 0;
    for (int i = 0; i < n; i++) {
        Point a = hull[i], b = hull[(i + 1) % n];
        auto height = [&](int k) {  // twice the area of the triangle a, b, hull[k]
            Point c = hull[k % n];
            return (b.x - a.x) * (c.y - a.y) - (b.y - a.y) * (c.x - a.x);
        };
        while (height(far + 1) > height(far)) far = (far + 1) % n;
        best = max({best, dist2(a, hull[far]), dist2(b, hull[far])});
        if (height(far + 1) == height(far)) {  // the opposite side is parallel to a-b
            Point c = hull[(far + 1) % n];
            best = max({best, dist2(a, c), dist2(b, c)});
        }
    }
    return best;
}
```

The same idea finds the **width** of a point set and the smallest rectangle around it.

## 6. Rectangles and circles

An **axis-aligned** rectangle has its sides parallel to the x and y axes. It is just two intervals: one on x and one on y. Two intervals overlap by `min(right ends) - max(left ends)`. A negative value is the size of the gap. [P1](#p1-rectangle-overlap-leetcode-836-easy) and [P3](#p3-rectangle-area-leetcode-223-medium) use only this.

A circle has a center and a radius r. Here a **disk** means the circle together with its inside. Let `d2` be a squared distance.

| Question | Exact test |
|---|---|
| Is point P in the disk? | `d2(center, P) <= r*r` |
| Do two disks share a point? | `d2(centers) <= (r1 + r2)^2` |
| Do the two circle **outlines** share a point? | `(r1 - r2)^2 <= d2(centers) <= (r1 + r2)^2` |
| Does a segment reach the disk? | Find the point of the segment nearest to the center |

For a segment AB there are three cases. If the center is "behind" A, which means `dot(center - A, B - A) <= 0`, the nearest point is A. The same test from B's side gives B. Otherwise it is inside the segment. Then the distance is the height of a triangle: `|cross(B - A, center - A)| / |B - A|`. Square both sides to avoid the division and the root.

```cpp compile
struct Point { long long x, y; };

// Coordinates and r up to 10^4 in size, so that every product fits in long long.
bool segmentReachesDisk(Point a, Point b, Point center, long long r) {
    long long abx = b.x - a.x, aby = b.y - a.y;
    long long cx = center.x - a.x, cy = center.y - a.y;
    long long along = cx * abx + cy * aby, length2 = abx * abx + aby * aby;
    if (along <= 0) return cx * cx + cy * cy <= r * r;  // a is nearest
    if (along >= length2) {                             // b is nearest
        long long dx = center.x - b.x, dy = center.y - b.y;
        return dx * dx + dy * dy <= r * r;
    }
    long long k = abx * cy - aby * cx;
    return k * k <= r * r * length2;  // (|k| / length)^2 <= r^2
}
```

## 7. Line sweep

In a **line sweep**, an imaginary vertical line moves across the plane from left to right, like a scanner bar. Nothing changes between special x positions, called **events**. So you stop only at events, and you keep a record of what the line touches now.

### Example: the area covered by many rectangles

A = x 0 to 3, y 0 to 2. B = x 1 to 4, y 1 to 3. The events are the x edges: 0, 1, 3, 4. Between two events, the covered height stays the same.

| Strip of x | Rectangles in it | Covered y | Height | Width | Area added | Total |
|---|---|---|---|---|---|---|
| 0 to 1 | A | 0 to 2 | 2 | 1 | 2 | 2 |
| 1 to 3 | A, B | 0 to 3 | 3 | 2 | 6 | 8 |
| 3 to 4 | B | 1 to 3 | 2 | 1 | 2 | 10 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// Each rectangle is {x1, y1, x2, y2}, coordinates up to 10^9 in size.
long long unionArea(const vector<array<long long, 4>>& rects) {
    vector<long long> xs;
    for (const auto& r : rects) {
        xs.push_back(r[0]);
        xs.push_back(r[2]);
    }
    sort(xs.begin(), xs.end());
    long long area = 0;
    for (int i = 1; i < (int)xs.size(); i++) {
        long long left = xs[i - 1], right = xs[i];
        vector<pair<long long, long long>> ys;  // y ranges of rectangles that span this strip
        for (const auto& r : rects)
            if (r[0] <= left && r[2] >= right) ys.push_back({r[1], r[3]});
        sort(ys.begin(), ys.end());
        long long covered = 0, top = LLONG_MIN;  // top: highest y counted so far
        for (auto [low, high] : ys) {
            if (high <= top) continue;
            covered += high - max(low, top);
            top = high;
        }
        area += covered * (right - left);
    }
    return area;
}

int main() {
    assert(unionArea({{0, 0, 3, 2}, {1, 1, 4, 3}}) == 10);
    assert(unionArea({{0, 0, 4, 4}, {1, 1, 2, 2}}) == 16);  // one inside the other
    assert(unionArea({{0, 0, 1, 1}, {5, 5, 6, 6}}) == 2);   // a strip with nothing in it
    assert(unionArea({}) == 0);
    cout << "All tests passed\n";
}
```

For n rectangles this is O(n^2 log n) time and O(n) space. A [lazy segment tree](../12-advanced-data-structures/02-segment-tree-lazy-propagation.md) over the y values brings the time to O(n log n).

### Do any two of n segments intersect?

Testing all pairs is O(n^2). The sweep (known as the Shamos-Hoey method) is O(n log n).

- Events are the left and right ends of the segments.
- Keep the segments that the line cuts in a balanced tree, such as `std::set`, ordered from bottom to top.
- When a segment **starts**, test it against its two neighbors in that order.
- When a segment **ends**, test the two segments that now become neighbors.

Why are neighbors enough? The bottom-to-top order cannot change without a crossing. Just before the leftmost crossing, the two segments involved are next to each other.

Segments: A from (0,0) to (8,4), B from (1,3) to (3,3), C from (2,5) to (8,0).

| Event | Order, bottom to top | New neighbor pairs tested |
|---|---|---|
| x = 0, A starts | A | none |
| x = 1, B starts | A, B | A with B: no |
| x = 2, C starts | A, B, C | B with C: no |
| x = 3, B ends | A, C | A with C: **yes**, at (5, 2.5) |

Real code must also handle vertical segments, shared ends and several events at one x.

The **closest pair** of points has a sweep too. Let `d` be the smallest distance so far. Keep a `std::set`, ordered by y, of the earlier points less than `d` behind in x. Compare each new point with those whose y is within `d`. Only a constant number fit there, because they are at least `d` apart. Total: O(n log n).

## 8. Sorting by angle

The **polar angle** of a point, seen from a center, is the angle from the positive x axis, turning counter-clockwise. `atan2(dy, dx)` returns it in radians, from -pi to pi. (pi radians are 180 degrees.)

For an exact order from 0 to 360 degrees, without `double`:

1. Split the plane into two halves. Half 0 holds angles from 0 up to, but not including, 180. Half 1 holds the rest.
2. A lower half comes first. Inside one half, `a` comes before `b` when `cross(a, b) > 0`.

The half test is needed. A cross product alone goes in a circle: 0 degrees is before 120, 120 is before 240, and 240 is before 0. `sort` cannot work with a circle.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

// The directions must not be (0, 0).
void sortByAngle(vector<pair<long long, long long>>& v) {
    auto half = [](const pair<long long, long long>& p) {
        return (p.second > 0 || (p.second == 0 && p.first > 0)) ? 0 : 1;
    };
    sort(v.begin(), v.end(), [&](const auto& a, const auto& b) {
        if (half(a) != half(b)) return half(a) < half(b);
        return a.first * b.second - a.second * b.first > 0;
    });
}

int main() {
    vector<pair<long long, long long>> v = {{0, -1}, {-1, 0}, {1, 1}, {1, -1}, {1, 0}, {0, 1}};
    sortByAngle(v);
    vector<pair<long long, long long>> expected = {{1, 0}, {1, 1}, {0, 1}, {-1, 0}, {0, -1}, {1, -1}};
    assert(v == expected);  // 0, 45, 90, 180, 270, 315 degrees
    cout << "All tests passed\n";
}
```

An **angular sweep** is a line sweep where the line **rotates** around one point. Sort the angles, then move a window over them. See [P12](#p12-maximum-number-of-visible-points-leetcode-1610-hard).

## 9. Manhattan and Chebyshev distance

- **Manhattan distance:** `|dx| + |dy|`. A taxi in a city of square blocks drives this far.
- **Chebyshev distance:** `max(|dx|, |dy|)`. A chess king needs this many moves.

Set `u = x + y` and `v = x - y` for every point. Then **Manhattan distance in (x, y) = Chebyshev distance in (u, v)**.

Proof: `|a| + |b|` is the largest of `a + b`, `-a - b`, `a - b` and `-a + b`. So it equals `max(|a + b|, |a - b|)`. With `a = dx` and `b = dy`, these are `|du|` and `|dv|`.

Example: P = (1, 1) and Q = (4, 3). Manhattan is 3 + 2 = 5. In the new coordinates P = (2, 0) and Q = (7, 1), so `max(5, 1) = 5`.

The change turns the picture by 45 degrees, flips it and makes it bigger. The points within Manhattan distance 1 of `o` form a diamond. In the new coordinates it is a square:

```text
   in (x, y)                     in (u, v)

   .  A  .                       C  .  B
   D  o  B          ->           .  o  .
   .  C  .                       D  .  A
```

Why it helps: `max` splits into independent parts. The largest Manhattan distance among n points is `max(maxU - minU, maxV - minV)`. That is O(n) instead of O(n^2) pairs.

The other direction also works: `max(|dx|, |dy|) = (|du| + |dv|) / 2`. So a **sum** of Chebyshev distances over many pairs splits into a sum on u plus a sum on v, then halved. For more on removing `abs`, see [Transform the Input](../05-core-patterns/21-transform-the-input.md).

## 10. Advanced ideas to recognize

You rarely code these. Know each one, and name it when it fits.

| Idea | What it is | Tiny example | When it applies |
|---|---|---|---|
| **Smallest enclosing circle** | The smallest disk that holds all points. Its outline is fixed by 2 or 3 of them. Welzl's algorithm adds points in random order and takes O(n) on average | (0,0), (4,0), (2,1): center (2,0), radius 2 | "one antenna with the smallest range for all houses" |
| **Half-plane intersection** | The common part of several "one side of a line" regions. It is convex, and may be empty or unbounded. O(n log n) with a sort by angle and a deque | `x >= 0`, `y >= 0`, `x + y <= 2` leave a triangle | many linear limits on two variables |
| **Voronoi diagram** | The plane split into cells, one for each site (given point). A cell holds the places nearest to its site | Sites (0,0) and (4,0): the line x = 2 divides the cells | "which shop is nearest", "stay far from all enemies" |
| **Delaunay triangulation** | Join two sites whose Voronoi cells share a side (add diagonals if four or more sites lie on one circle). No site is strictly inside the circle through a triangle's corners | Three sites that form a triangle give that triangle | it contains a minimum spanning tree of the points |

Voronoi and Delaunay both have O(n) size for n sites and can be built in O(n log n). Use a library for them.

## 11. Solved problems

### P1. Rectangle Overlap ([LeetCode 836](https://leetcode.com/problems/rectangle-overlap/), Easy)

**Problem:** Two axis-aligned rectangles are given as `[x1, y1, x2, y2]` (bottom-left and top-right corners), each with a positive area. Return true if their common part has a positive area.

**Example:** `[0,0,2,2]` and `[1,1,3,3]` give true: they share a 1 by 1 square. `[0,0,1,1]` and `[1,0,2,1]` give false: they only share a side.

**Pattern:** Geometry

**How to recognize it:** The sides are parallel to the axes. So x and y can be solved separately.

**Brute force:** Test whether a corner of one rectangle is inside the other. This fails on a plus sign: the rectangles overlap, yet neither holds a corner of the other.

**Key idea:** The common part spans, on x, from the larger left edge to the smaller right edge. The same holds on y. It has a positive area exactly when **both** spans have a positive length.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool isRectangleOverlap(vector<int>& rec1, vector<int>& rec2) {
        // only compare: a product of two widths or distances could overflow int
        bool onX = min(rec1[2], rec2[2]) > max(rec1[0], rec2[0]);
        bool onY = min(rec1[3], rec2[3]) > max(rec1[1], rec2[1]);
        return onX && onY;  // ">" and not ">=": touching has area zero
    }
};

int main() {
    Solution s;
    auto check = [&](vector<int> a, vector<int> b) { return s.isRectangleOverlap(a, b); };
    assert(check({0, 0, 2, 2}, {1, 1, 3, 3}));
    assert(!check({0, 0, 1, 1}, {1, 0, 2, 1}));  // shared side
    assert(check({0, 1, 4, 2}, {1, 0, 2, 4}));   // plus sign: no corner is inside
    assert(check({-1000000000, -1000000000, 1000000000, 1000000000}, {0, 0, 1, 1}));
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space, because there are only a few comparisons.

### P2. Shoelace formula (Classic, Easy)

**Problem:** The corners of a simple polygon are given in order, clockwise or counter-clockwise. Return **twice** its area, so that the answer is an exact integer. Coordinates are at most 10^6 in size, and there are at most 10^5 corners.

**Example:** `(1,1), (5,1), (4,4), (2,3)` gives `15`, so the area is 7.5.

**Pattern:** Geometry

**How to recognize it:** You get the corners **in order** and need the area. If the points have no order, this formula does not apply yet.

**Brute force:** Cut the polygon into triangles. For a dented polygon, finding valid cuts takes real work.

**Key idea:** Add `cross(p[i], p[i+1])` for every side, including the side from the last corner back to the first. Take the absolute value at the end, not per side, because negative terms must cancel positive ones.

**Dry run:**

| Side | x1\*y2 - y1\*x2 | Running sum |
|---|---|---|
| (1,1) to (5,1) | 1\*1 - 1\*5 = -4 | -4 |
| (5,1) to (4,4) | 5\*4 - 1\*4 = 16 | 12 |
| (4,4) to (2,3) | 4\*3 - 4\*2 = 4 | 16 |
| (2,3) to (1,1) | 2\*1 - 3\*1 = -1 | 15 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

long long twiceArea(const vector<pair<long long, long long>>& p) {
    long long sum = 0;
    int n = p.size();
    for (int i = 0; i < n; i++) {
        auto [x1, y1] = p[i];
        auto [x2, y2] = p[(i + 1) % n];  // % n closes the polygon
        sum += x1 * y2 - y1 * x2;
    }
    return llabs(sum);
}

int main() {
    assert(twiceArea({{1, 1}, {5, 1}, {4, 4}, {2, 3}}) == 15);
    assert(twiceArea({{2, 3}, {4, 4}, {5, 1}, {1, 1}}) == 15);  // clockwise order
    assert(twiceArea({{0, 0}, {4, 0}, {4, 4}, {2, 1}, {0, 4}}) == 20);  // a dented square
    assert(twiceArea({{0, 0}, {1, 1}, {2, 2}}) == 0);           // all on one line
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time for one pass over the sides. O(1) extra space.

**Follow-up:** "Is the order clockwise?" Keep the sign: a negative sum means clockwise.

### P3. Rectangle Area ([LeetCode 223](https://leetcode.com/problems/rectangle-area/), Medium)

**Problem:** Given two axis-aligned rectangles by their bottom-left and top-right corners, return the total area that they cover.

**Example:** A = (-3,0) to (3,4) and B = (0,-1) to (9,2) give `45`: the areas are 24 and 27, and the shared part is 3 by 2.

**Pattern:** Geometry

**How to recognize it:** "Total area covered" by two shapes means: add both, then subtract what was counted twice.

**Key idea:** `union = areaA + areaB - shared`. The shared width is `min(right) - max(left)`. Replace a negative width or height by 0.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int computeArea(int ax1, int ay1, int ax2, int ay2, int bx1, int by1, int bx2, int by2) {
        int areaA = (ax2 - ax1) * (ay2 - ay1);
        int areaB = (bx2 - bx1) * (by2 - by1);
        // clamp each side on its own: two negative sides would multiply to a positive "area"
        int width = max(0, min(ax2, bx2) - max(ax1, bx1));
        int height = max(0, min(ay2, by2) - max(ay1, by1));
        return areaA + areaB - width * height;  // coordinates up to 10^4 keep this in int
    }
};

int main() {
    Solution s;
    assert(s.computeArea(-3, 0, 3, 4, 0, -1, 9, 2) == 45);
    assert(s.computeArea(-2, -2, 2, 2, -2, -2, 2, 2) == 16);  // the same rectangle twice
    assert(s.computeArea(0, 0, 1, 1, 3, 3, 4, 4) == 2);       // apart on both axes
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space.

**Follow-up:** "Now n rectangles?" Subtracting overlaps pair by pair fails when three overlap. Use the line sweep in section 7.

### P4. Valid Square ([LeetCode 593](https://leetcode.com/problems/valid-square/), Medium)

**Problem:** Given four points with integer coordinates, in any order, decide whether they are the corners of a square with a positive side.

**Example:** `(1,0), (-1,0), (0,1), (0,-1)` gives true: it is a square turned by 45 degrees.

**Pattern:** Geometry

**How to recognize it:** The order is unknown and the shape may be tilted. So use values that do not depend on order or rotation: the distances between all pairs.

**Brute force:** Try all 24 orders of the corners and check sides and angles.

**Key idea:** Four points have 6 pairwise distances. They form a square exactly when, after sorting the squared distances, the first four are equal and positive (the sides), and the last two are twice as large (the diagonals).

A square has these distances. For the other direction, look at the 4 short pairs. If they form a ring, the shape has four equal sides and diagonals of `side * sqrt(2)`, so it is a square. The only other way is a triangle ABC with equal sides plus one pair AD, with `BD = CD = side * sqrt(2)`. Then AB and AC are both at 90 degrees to AD. That forces B = C or `BC = 2 * side`, and both are false.

**Dry run:** for the example, the squared distances in sorted order are `2, 2, 2, 2, 4, 4`. Four equal sides of 2, two diagonals of 4 = 2 \* 2.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool validSquare(vector<int>& p1, vector<int>& p2, vector<int>& p3, vector<int>& p4) {
        vector<vector<int>> p = {p1, p2, p3, p4};
        vector<long long> d;
        for (int i = 0; i < 4; i++)
            for (int j = i + 1; j < 4; j++) {
                long long dx = p[i][0] - p[j][0], dy = p[i][1] - p[j][1];
                d.push_back(dx * dx + dy * dy);  // squared, so it stays exact
            }
        sort(d.begin(), d.end());
        return d[0] > 0 && d[0] == d[3] && d[4] == d[5] && d[4] == 2 * d[0];
    }
};

int main() {
    Solution s;
    auto check = [&](vector<int> a, vector<int> b, vector<int> c, vector<int> e) {
        return s.validSquare(a, b, c, e);
    };
    assert(check({1, 0}, {-1, 0}, {0, 1}, {0, -1}));
    assert(!check({0, 0}, {1, 1}, {1, 0}, {0, 12}));
    assert(check({0, 0}, {2, 1}, {1, 3}, {-1, 2}));   // tilted square
    assert(!check({0, 0}, {2, 1}, {4, 0}, {2, -1}));  // rhombus
    assert(!check({0, 0}, {2, 0}, {2, 1}, {0, 1}));   // rectangle
    assert(!check({5, 5}, {5, 5}, {5, 5}, {5, 5}));   // side zero
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space: always 6 distances.

**Follow-up:** "Is `d[4] == 2 * d[0]` needed?" Not for integer points, because an equal-sided triangle cannot have integer corners. For real coordinates it is.

### P5. Circle and Rectangle Overlapping ([LeetCode 1401](https://leetcode.com/problems/circle-and-rectangle-overlapping/), Medium)

**Problem:** A disk is given by its radius and center, and an axis-aligned rectangle by two corners. Return true if they share at least one point. Touching counts.

**Example:** radius 1, center (1,1), rectangle (1,-3) to (2,-1): false. The nearest rectangle point is (1,-1), at distance 2.

**Pattern:** Geometry

**How to recognize it:** A circle question is a distance question: "is any point of the other shape within r of the center?" So find the **nearest** point.

**Brute force:** Test every integer point of the rectangle. The time grows with its area.

**Key idea:** The squared distance is `dx*dx + dy*dy`, and in a rectangle you choose x and y independently. So take the x in `[x1, x2]` nearest to the center, and the same for y. That is `clamp`: it keeps a value inside a range.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    bool checkOverlap(int radius, int xCenter, int yCenter, int x1, int y1, int x2, int y2) {
        int dx = xCenter - clamp(xCenter, x1, x2);  // 0 when the center is between the sides
        int dy = yCenter - clamp(yCenter, y1, y2);
        return dx * dx + dy * dy <= radius * radius;  // "<=": touching counts
    }
};

int main() {
    Solution s;
    assert(s.checkOverlap(1, 0, 0, 1, -1, 3, 1));     // touches the left side
    assert(!s.checkOverlap(1, 1, 1, 1, -3, 2, -1));
    assert(s.checkOverlap(5, 0, 0, 3, 4, 6, 8));      // a corner exactly on the circle
    assert(!s.checkOverlap(5, 0, 0, 4, 4, 6, 8));     // 16 + 16 > 25
    assert(s.checkOverlap(1, 5, 5, 0, 0, 10, 10));    // circle inside the rectangle
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space.

### P6. Segment intersection (Classic, Medium)

**Problem:** Return true if segments AB and CD share at least one point. Coordinates are integers up to 10^9 in size.

**Example:** (0,0)-(4,4) and (0,4)-(4,0) intersect at (2,2).

**Pattern:** Geometry

**How to recognize it:** "Do they cross", "does the new wall hit an old one", "does the path intersect itself".

**Brute force:** Solve two line equations with `double`. Parallel lines need care, and rounding can miss a touch.

**Key idea:** Use the rule of section 3. A general crossing has opposite signs on both tests. Every other case has a zero orientation: then check that the point is within the x range and the y range of the segment.

**Dry run:** `+`, `-` and `0` are the signs of the four orientations.

| A, B | C, D | o1 o2 o3 o4 | Result |
|---|---|---|---|
| (0,0), (4,4) | (0,4), (4,0) | `+ - - +` | true: both pairs are opposite |
| (0,0), (4,0) | (2,0), (2,3) | `0 + + -` | true: C is on AB |
| (0,0), (1,1) | (0,4), (4,0) | `+ - - -` | false: A and B are on the same side of CD |
| (0,0), (1,1) | (2,2), (3,3) | `0 0 0 0` | false: one line, but no end is inside the other segment |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Point = array<long long, 2>;

int side(const Point& a, const Point& b, const Point& p) {
    long long v = (b[0] - a[0]) * (p[1] - a[1]) - (b[1] - a[1]) * (p[0] - a[0]);
    return (v > 0) - (v < 0);  // keep only the sign, so that products of signs cannot overflow
}

// p must already be on the line through a and b
bool within(const Point& a, const Point& b, const Point& p) {
    return min(a[0], b[0]) <= p[0] && p[0] <= max(a[0], b[0]) &&
           min(a[1], b[1]) <= p[1] && p[1] <= max(a[1], b[1]);
}

bool segmentsIntersect(Point a, Point b, Point c, Point d) {
    int o1 = side(a, b, c), o2 = side(a, b, d), o3 = side(c, d, a), o4 = side(c, d, b);
    if (o1 * o2 < 0 && o3 * o4 < 0) return true;
    return (o1 == 0 && within(a, b, c)) || (o2 == 0 && within(a, b, d)) ||
           (o3 == 0 && within(c, d, a)) || (o4 == 0 && within(c, d, b));
}

int main() {
    assert(segmentsIntersect({0, 0}, {4, 4}, {0, 4}, {4, 0}));
    assert(segmentsIntersect({0, 0}, {4, 0}, {2, 0}, {2, 3}));   // T shape
    assert(!segmentsIntersect({0, 0}, {1, 1}, {0, 4}, {4, 0}));  // the segment is too short
    assert(!segmentsIntersect({0, 0}, {1, 1}, {2, 2}, {3, 3}));  // same line, apart
    assert(segmentsIntersect({0, 0}, {3, 3}, {2, 2}, {5, 5}));   // same line, overlapping
    assert(segmentsIntersect({0, 0}, {2, 0}, {2, 0}, {3, 5}));   // shared end
    assert(segmentsIntersect({1, 1}, {1, 1}, {0, 0}, {2, 2}));   // length zero, on it
    assert(!segmentsIntersect({1, 2}, {1, 2}, {0, 0}, {2, 2}));  // length zero, off it
    cout << "All tests passed\n";
}
```

**Complexity:** O(1) time and space.

**Follow-up:** "Only proper crossings?" Keep just the first condition.

### P7. Point in polygon (Classic, Medium)

**Problem:** Given the corners of a simple polygon in order and a point P, return 1 if P is inside, 0 if it is on the boundary, and -1 if it is outside. Coordinates are integers up to 10^9 in size.

**Example:** For the dented square `(0,0), (4,0), (4,4), (2,1), (0,4)`, the point (1,2) is inside and (2,2) is outside, in the dent.

**Pattern:** Geometry

**How to recognize it:** "Is the location inside the region / zone / fence", with the region given as corners in order.

**Brute force:** Cut the polygon into triangles and test each one. Cutting a dented polygon is long work.

**Key idea:** **Ray casting.** Walk from P to the right, forever. Each time you cross a side, you switch between inside and outside. You end outside, so an odd count means you started inside.

Two details make it exact:

- A ray through a corner must not be counted wrongly. A side counts only if one end is **above** P and the other is **not above**. A side that is level with the ray never counts.
- To test that the crossing is to the right of P, use orientation: for a side going up, P must be on its left. For a side going down, on its right.

**Dry run:** P = (1,2).

| Side | One end above y = 2 only? | Direction | orient(a, b, P) | Counts? | Total |
|---|---|---|---|---|---|
| (0,0) to (4,0) | no | | | no | 0 |
| (4,0) to (4,4) | yes | up | 12 | yes | 1 |
| (4,4) to (2,1) | yes | down | -5 | yes | 2 |
| (2,1) to (0,4) | yes | up | 1 | yes | 3 |
| (0,4) to (0,0) | yes | down | 4 | no, it is to the left | 3 |

The total 3 is odd: inside.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Point = array<long long, 2>;

int locate(const vector<Point>& polygon, Point p) {
    bool inside = false;
    int n = polygon.size();
    for (int i = 0; i < n; i++) {
        Point a = polygon[i], b = polygon[(i + 1) % n];
        long long o = (b[0] - a[0]) * (p[1] - a[1]) - (b[1] - a[1]) * (p[0] - a[0]);
        if (o == 0 && min(a[0], b[0]) <= p[0] && p[0] <= max(a[0], b[0]) &&
            min(a[1], b[1]) <= p[1] && p[1] <= max(a[1], b[1]))
            return 0;
        if ((a[1] > p[1]) != (b[1] > p[1])) {  // half-open rule: a corner is not counted twice
            bool upward = b[1] > a[1];
            if ((o > 0) == upward) inside = !inside;  // the crossing is right of p
        }
    }
    return inside ? 1 : -1;
}

int main() {
    vector<Point> dent = {{0, 0}, {4, 0}, {4, 4}, {2, 1}, {0, 4}};
    assert(locate(dent, {1, 2}) == 1);
    assert(locate(dent, {2, 2}) == -1);   // in the dent
    assert(locate(dent, {1, 1}) == 1);    // the ray goes through the corner (2,1)
    assert(locate(dent, {2, 1}) == 0);    // a corner
    assert(locate(dent, {4, 2}) == 0);    // on a side
    assert(locate(dent, {-1, 0}) == -1);  // the ray runs along the bottom side
    assert(locate(dent, {-1, 4}) == -1);  // the ray only touches two top corners
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time per query, one test per side. O(1) extra space.

**Follow-up:** "Many queries on a **convex** polygon?" Cut it into a fan of triangles from the first corner. Binary search with orientation tests for the triangle whose angle holds P, then test its outer side. That is O(log n) per query.

### P8. Minimum Area Rectangle II ([LeetCode 963](https://leetcode.com/problems/minimum-area-rectangle-ii/), Medium)

**Problem:** Given up to 50 distinct integer points, return the smallest area of a rectangle with its four corners among them. Its sides may be tilted. Return 0 if there is none.

**Example:** `[[1,2],[2,1],[1,0],[0,1]]` gives `2`: the four points form a tilted square with side `sqrt(2)`.

**Pattern:** Geometry, Group by key

**How to recognize it:** "Sides not necessarily parallel to the axes" removes the easy trick of looking up two opposite corners. You need a property of rectangles that survives rotation.

**Brute force:** Try all groups of 4 points in all orders. That is O(n^4) groups.

**Key idea:** Two segments are the diagonals of one rectangle **exactly when** they have the same middle and the same length. (Same middle gives a parallelogram. Equal diagonals make it a rectangle.) So group all pairs of points by the key (doubled middle, squared length). Any two pairs in one group form a rectangle. With corners A, B, D, where AC is one diagonal and BD the other, the area is `|cross(B - A, D - A)|`, an integer.

**Dry run:**

| Pair | (sum of x, sum of y), squared length | Group before | Action |
|---|---|---|---|
| (1,2), (1,0) | (2,2), 4 | empty | store |
| (2,1), (0,1) | (2,2), 4 | holds (1,2)-(1,0) | rectangle with area 2 |
| each of the other 4 pairs | a different key each | empty | store |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    double minAreaFreeRect(vector<vector<int>>& points) {
        map<tuple<int, int, long long>, vector<pair<int, int>>> diagonals;
        long long best = LLONG_MAX;
        int n = points.size();
        for (int i = 0; i < n; i++)
            for (int j = i + 1; j < n; j++) {
                long long dx = points[i][0] - points[j][0], dy = points[i][1] - points[j][1];
                auto& group = diagonals[{points[i][0] + points[j][0],
                                         points[i][1] + points[j][1], dx * dx + dy * dy}];
                for (auto [k, m] : group) {  // corners in order: i, k, j, m
                    long long ux = points[k][0] - points[i][0], uy = points[k][1] - points[i][1];
                    long long vx = points[m][0] - points[i][0], vy = points[m][1] - points[i][1];
                    best = min(best, llabs(ux * vy - uy * vx));
                }
                group.push_back({i, j});
            }
        return best == LLONG_MAX ? 0 : best;
    }
};

int main() {
    Solution s;
    auto run = [&](vector<vector<int>> p) { return s.minAreaFreeRect(p); };
    assert(run({{1, 2}, {2, 1}, {1, 0}, {0, 1}}) == 2);
    assert(run({{0, 1}, {2, 1}, {1, 1}, {1, 0}, {2, 0}}) == 1);
    assert(run({{0, 3}, {1, 2}, {3, 1}, {1, 3}, {2, 1}}) == 0);  // no rectangle
    assert(run({{5, 5}}) == 0);
    assert(run({{0, 20000}, {20000, 0}, {40000, 20000}, {20000, 40000}}) == 800000000);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^3) time at most: O(n^2) pairs, and a group has at most n/2 pairs, because a point has one partner for a given middle. The map lookups add only O(n^2 log n). O(n^2) space.

**Follow-up:** "Sides parallel to the axes only?" That is LeetCode 939: pick two opposite corners and look up the other two in a hash set, O(n^2) on average.

### P9. Convex hull (Classic, Hard)

**Problem:** Given n integer points (coordinates up to 10^9 in size), return the corners of their convex hull in counter-clockwise order. Leave out points in the middle of a side.

**Example:** `(0,0), (1,2), (2,1), (3,3), (4,0)` gives `(0,0), (4,0), (3,3), (1,2)`. The point (2,1) is inside.

**Pattern:** Geometry

**How to recognize it:** "Outer boundary", "smallest fence", "rubber band", or a question about extreme points, such as the farthest pair.

**Brute force:** For each pair of points, check whether all others are on one side. That pair then lies on the boundary. O(n^3) time.

**Key idea:** Monotone chain (section 5). Pop while the last two chain points and the new point do **not** turn left.

**Dry run:** the value is `orient(second last, last, new point)`.

| Chain | New point | Popped, with the value | Chain after |
|---|---|---|---|
| lower | (0,0), then (1,2) | | (0,0) (1,2) |
| lower | (2,1) | (1,2): -3 | (0,0) (2,1) |
| lower | (3,3) | none: 3 | (0,0) (2,1) (3,3) |
| lower | (4,0) | (3,3): -5, then (2,1): -4 | (0,0) (4,0) |
| upper | (3,3) | | (0,0) (4,0) (3,3) |
| upper | (2,1) | none: 5 | (0,0) (4,0) (3,3) (2,1) |
| upper | (1,2) | (2,1): -3, then 7 stays | (0,0) (4,0) (3,3) (1,2) |
| upper | (0,0) | none: 3 | (0,0) (4,0) (3,3) (1,2) (0,0) |

The last point repeats the first, so remove it.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

using Point = array<long long, 2>;

long long orient(const Point& a, const Point& b, const Point& c) {
    return (b[0] - a[0]) * (c[1] - a[1]) - (b[1] - a[1]) * (c[0] - a[0]);
}

vector<Point> convexHull(vector<Point> p) {
    sort(p.begin(), p.end());
    p.erase(unique(p.begin(), p.end()), p.end());
    int n = p.size();
    if (n <= 2) return p;
    vector<Point> hull;
    auto add = [&](const Point& q, size_t keep) {  // never pop below "keep" points
        while (hull.size() > keep && orient(hull[hull.size() - 2], hull.back(), q) <= 0)
            hull.pop_back();
        hull.push_back(q);
    };
    for (int i = 0; i < n; i++) add(p[i], 1);
    size_t lower = hull.size();  // the finished lower chain must stay
    for (int i = n - 2; i >= 0; i--) add(p[i], lower);
    hull.pop_back();  // the start point was added again
    return hull;
}

int main() {
    vector<Point> expected = {{0, 0}, {4, 0}, {3, 3}, {1, 2}};
    assert(convexHull({{0, 0}, {1, 2}, {2, 1}, {3, 3}, {4, 0}}) == expected);
    assert((convexHull({{2, 2}, {0, 0}, {1, 1}, {1, 1}}) == vector<Point>{{0, 0}, {2, 2}}));
    assert(convexHull({{5, 5}, {5, 5}}).size() == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. The chains cost O(n), because each point is pushed and popped at most once per chain. O(n) space.

**Edge cases:** duplicates, one or two points, all points on one line (only the two ends remain).

### P10. Erect the Fence ([LeetCode 587](https://leetcode.com/problems/erect-the-fence/), Hard)

**Problem:** Up to 3000 trees stand at distinct integer points, with coordinates 0 to 100. Return every tree that lies on the shortest fence around all of them, in any order.

**Example:** `[[1,1],[2,2],[2,0],[2,4],[3,3],[4,2]]` gives every tree except `[2,2]`.

**Pattern:** Geometry

**How to recognize it:** "Fence with minimum rope around all points" is a convex hull. The twist: trees in the **middle of a side** count too.

**Brute force:** The pair test of P9, O(n^3). Too slow here.

**Key idea:** Monotone chain, but pop only on a **right** turn (`< 0`), so that points on a straight side stay. If all trees are on one line, both chains hold all of them. For (1,2), (2,2), (4,2) the joined chain is those three, then (2,2) and (1,2) again. So remove duplicates at the end.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    static int turn(const vector<int>& a, const vector<int>& b, const vector<int>& c) {
        return (b[0] - a[0]) * (c[1] - a[1]) - (b[1] - a[1]) * (c[0] - a[0]);  // fits in int
    }

public:
    vector<vector<int>> outerTrees(vector<vector<int>>& trees) {
        sort(trees.begin(), trees.end());
        int n = trees.size();
        vector<vector<int>> hull;
        auto add = [&](const vector<int>& p, size_t keep) {
            while (hull.size() > keep && turn(hull[hull.size() - 2], hull.back(), p) < 0)
                hull.pop_back();
            hull.push_back(p);
        };
        for (int i = 0; i < n; i++) add(trees[i], 1);
        size_t lower = hull.size();
        for (int i = n - 2; i >= 0; i--) add(trees[i], lower);
        sort(hull.begin(), hull.end());
        hull.erase(unique(hull.begin(), hull.end()), hull.end());
        return hull;
    }
};

int main() {
    Solution s;
    auto run = [&](vector<vector<int>> t) { return s.outerTrees(t); };  // result is sorted
    assert((run({{1, 1}, {2, 2}, {2, 0}, {2, 4}, {3, 3}, {4, 2}}) ==
            vector<vector<int>>{{1, 1}, {2, 0}, {2, 4}, {3, 3}, {4, 2}}));
    assert((run({{4, 2}, {2, 2}, {1, 2}}) == vector<vector<int>>{{1, 2}, {2, 2}, {4, 2}}));
    assert(run({{0, 0}, {2, 0}, {4, 0}, {4, 4}, {0, 4}, {0, 2}, {2, 2}}).size() == 6);
    assert(run({{7, 7}}).size() == 1);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sorts, and O(n) space.

### P11. Max Points on a Line ([LeetCode 149](https://leetcode.com/problems/max-points-on-a-line/), Hard)

**Problem:** Given up to 300 distinct integer points, return the largest number of them on one straight line.

**Example:** `[[1,1],[3,2],[5,3],[4,1],[2,3],[1,4]]` gives `4`: the points (3,2), (4,1), (2,3) and (1,4) satisfy `x + y = 5`.

**Pattern:** Geometry, Group by key

**How to recognize it:** "Same line" means: seen from one point of the line, all others have the same **slope**. Counting equal slopes is a map.

**Brute force:** For each pair, count the points with a zero cross product. O(n^3) time.

**Key idea:** Fix a point i. For every later point j, take the direction `(dx, dy)`. Divide both by their gcd. Flip the signs so that `dx > 0`, or `dx == 0` and `dy > 0`. Now one line through i has exactly one key. The best line is found when i is its first point in the array.

**Dry run:** i = (3,2).

| j | (dx, dy) | Key | Count |
|---|---|---|---|
| (5,3) | (2,1) | (2,1) | 1 |
| (4,1) | (1,-1) | (1,-1) | 1 |
| (2,3) | (-1,1) | (1,-1) | 2 |
| (1,4) | (-2,2) | (1,-1) | **3**, plus point i = 4 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int maxPoints(vector<vector<int>>& points) {
        int n = points.size(), best = 1;
        for (int i = 0; i < n; i++) {
            map<pair<int, int>, int> count;  // reduced direction -> later points on that line
            for (int j = i + 1; j < n; j++) {
                int dx = points[j][0] - points[i][0], dy = points[j][1] - points[i][1];
                int g = std::gcd(dx, dy);  // not 0, because the points are distinct
                dx /= g;
                dy /= g;
                if (dx < 0 || (dx == 0 && dy < 0)) {  // one name for both directions
                    dx = -dx;
                    dy = -dy;
                }
                best = max(best, ++count[{dx, dy}] + 1);  // + 1 for point i
            }
        }
        return best;
    }
};

int main() {
    Solution s;
    auto run = [&](vector<vector<int>> p) { return s.maxPoints(p); };
    assert(run({{1, 1}, {2, 2}, {3, 3}}) == 3);
    assert(run({{1, 1}, {3, 2}, {5, 3}, {4, 1}, {2, 3}, {1, 4}}) == 4);
    assert(run({{0, 0}}) == 1);
    assert(run({{0, 0}, {0, 1}, {0, -5}, {1, 0}}) == 3);      // vertical line
    assert(run({{0, 0}, {10000, 9999}, {9999, 9998}}) == 2);  // almost the same slope
    cout << "All tests passed\n";
}
```

**Complexity:** O(n^2 (log C + log n)) time, where C is the coordinate range: a gcd and a map step for each pair. O(n) space.

**Follow-up:** "Why not a `double` slope?" You need a special case for vertical lines. With coordinates near 10^9, two different slopes can also round to the same `double`.

### P12. Maximum Number of Visible Points ([LeetCode 1610](https://leetcode.com/problems/maximum-number-of-visible-points/), Hard)

**Problem:** You stand at `location` and can turn freely. Your view is `angle` degrees wide (0 to 359), and both of its borders are included. With up to 10^5 points, how many can you see at once, at most? Coordinates are integers from 0 to 100. Points at your position are always visible.

**Example:** `points = [[2,1],[2,2],[3,3]]`, `angle = 90`, `location = [1,1]` gives `3`. The directions are 0, 45 and 45 degrees.

**Pattern:** Angular sweep, Variable sliding window

**How to recognize it:** "Field of view", "rotate to see the most". Only the **direction** of each point matters, not its distance. So each point is one number on a circle, and the view is a window.

**Brute force:** Start the view at each point's angle and count all points inside. O(n^2) time.

**Key idea:** Sort the angles. A window may wrap from 180 back to -180 degrees, so append a copy of every angle plus 360. Then slide: while `angles[right] - angles[left] > angle`, move `left`. Count the points at your position separately, because they have no direction.

A small tolerance of `1e-9` is needed: a difference that should be exactly `angle` can come out slightly larger in `double`. With these coordinates, a truly larger difference exceeds `angle` by more than that.

**Dry run:** `location = [5,5]`, `angle = 90`, points (4,6), (4,5), (4,4), (6,5). Their angles are 135, 180, -135 and 0. Sorted with copies: `-135, 0, 135, 180, 225, 360, 495, 540`.

| right | Angle | left after shrinking | Window | Count | Best |
|---|---|---|---|---|---|
| 0 | -135 | 0 | -135 | 1 | 1 |
| 1 | 0 | 1 | 0 | 1 | 1 |
| 2 | 135 | 2 | 135 | 1 | 1 |
| 3 | 180 | 2 | 135, 180 | 2 | 2 |
| 4 | 225 | 2 | 135, 180, 225 | **3** | 3 |
| 5 | 360 | 5 | 360 | 1 | 3 |
| 6 | 495 | 6 | 495 | 1 | 3 |
| 7 | 540 | 6 | 495, 540 | 2 | 3 |

Row 4 is the wrap: 225 is the copy of -135.

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
public:
    int visiblePoints(vector<vector<int>>& points, int angle, vector<int>& location) {
        const double toDegrees = 180.0 / acos(-1.0);
        vector<double> angles;
        int here = 0;
        for (const auto& p : points) {
            int dx = p[0] - location[0], dy = p[1] - location[1];
            if (dx == 0 && dy == 0) here++;
            else angles.push_back(atan2(dy, dx) * toDegrees);
        }
        sort(angles.begin(), angles.end());
        int n = angles.size();
        for (int i = 0; i < n; i++) angles.push_back(angles[i] + 360);  // for the wrap
        int best = 0, left = 0;
        for (int right = 0; right < 2 * n; right++) {
            while (angles[right] - angles[left] > angle + 1e-9) left++;
            best = max(best, right - left + 1);
        }
        return best + here;
    }
};

int main() {
    Solution s;
    auto run = [&](vector<vector<int>> p, int angle, vector<int> at) {
        return s.visiblePoints(p, angle, at);
    };
    assert(run({{2, 1}, {2, 2}, {3, 3}}, 90, {1, 1}) == 3);
    assert(run({{2, 1}, {2, 2}, {3, 4}, {1, 1}}, 90, {1, 1}) == 4);
    assert(run({{4, 3}, {0, 1}}, 90, {3, 0}) == 2);  // needs 1e-9
    assert(run({{4, 6}, {4, 5}, {4, 4}, {6, 5}}, 90, {5, 5}) == 3);  // wraps past 180
    assert(run({{2, 2}, {3, 3}, {2, 1}}, 0, {1, 1}) == 2);           // width zero
    assert(run({{1, 1}, {1, 1}}, 0, {1, 1}) == 2);                   // all at your position
    cout << "All tests passed\n";
}
```

**Complexity:** O(n log n) time for the sort. The window is O(n), because both indexes only move forward. O(n) space.

### P13. Minimize Manhattan Distances ([LeetCode 3102](https://leetcode.com/problems/minimize-manhattan-distances/), Hard)

**Problem:** Given 3 to 10^5 points with coordinates from 1 to 10^8, remove exactly one so that the largest Manhattan distance between any two of the rest is as small as possible. Return that distance.

**Example:** `[[3,10],[5,15],[10,2],[4,4]]` gives `12`, by removing (10,2).

**Pattern:** Manhattan rotation

**How to recognize it:** "Largest Manhattan distance", and n is too large to check all pairs.

**Brute force:** Remove each point and compare all remaining pairs. O(n^3) time.

**Key idea:** With `u = x + y` and `v = x - y`, the largest distance is `max(maxU - minU, maxV - minV)`, found in one pass together with **the two points that give it**. To make it smaller, you must remove one of those two. Removing any other point leaves the pair in place. So try only two removals.

**Dry run:**

| Removed | u values left | v values left | Spreads | Largest |
|---|---|---|---|---|
| none | 13, 20, 12, 8 | -7, -10, 8, 0 | 12 and 18 | 18, from (10,2) and (5,15) |
| (10,2) | 13, 20, 8 | -7, -10, 0 | 12 and 10 | **12** |
| (5,15) | 13, 12, 8 | -7, 8, 0 | 5 and 15 | 15 |

```cpp
#include <bits/stdc++.h>
#include <cassert>
using namespace std;

class Solution {
    // {largest distance without point "skip", and the two points that give it}
    array<int, 3> farthest(const vector<vector<int>>& p, int skip) {
        auto u = [&](int i) { return p[i][0] + p[i][1]; };
        auto v = [&](int i) { return p[i][0] - p[i][1]; };
        int first = skip == 0 ? 1 : 0;
        int lowU = first, highU = first, lowV = first, highV = first;
        for (int i = 0; i < (int)p.size(); i++) {
            if (i == skip) continue;
            if (u(i) < u(lowU)) lowU = i;
            if (u(i) > u(highU)) highU = i;
            if (v(i) < v(lowV)) lowV = i;
            if (v(i) > v(highV)) highV = i;
        }
        int spreadU = u(highU) - u(lowU), spreadV = v(highV) - v(lowV);
        if (spreadU >= spreadV) return {spreadU, lowU, highU};
        return {spreadV, lowV, highV};
    }

public:
    int minimumDistance(vector<vector<int>>& points) {
        array<int, 3> all = farthest(points, -1);
        return min(farthest(points, all[1])[0], farthest(points, all[2])[0]);
    }
};

int main() {
    Solution s;
    auto run = [&](vector<vector<int>> p) { return s.minimumDistance(p); };
    assert(run({{3, 10}, {5, 15}, {10, 2}, {4, 4}}) == 12);
    assert(run({{1, 1}, {1, 1}, {1, 1}}) == 0);
    assert(run({{1, 1}, {100, 100}, {1, 1}}) == 0);  // one point far away
    assert(run({{1, 1}, {2, 2}, {3, 3}}) == 2);
    cout << "All tests passed\n";
}
```

**Complexity:** O(n) time, three passes over the points. O(1) extra space.

**Follow-up:** "Remove k points?" Each removal must hit the current farthest pair, so branch on its two ends: O(2^k \* n), fine for small k.

## Common pitfalls

1. **Floating point equality.** `slope1 == slope2` or `dist == r` on `double` values. Fix: cross products, squared distances, reduced fractions.
2. **Overflow.** `long long d = dx * dx;` with `int dx` multiplies in `int` first: make `dx` a `long long`. Before you multiply two cross products to compare signs, reduce each to -1, 0 or 1.
3. **Forgetting touching and collinear cases.** The opposite-signs test alone misses a shared end point, a T shape and overlapping segments. Also ask whether touching counts at all.
4. **Multiplying two negative overlaps.** `(-2) * (-3) = 6` looks like an area. Clamp width and height to 0 separately.
5. **The wrong pop condition in the hull.** `<= 0` removes points on a side. `< 0` keeps them, and then a fully collinear input appears twice.
6. **Shoelace slips.** Leaving out the closing side, taking `abs` of each term, or dividing an odd `twiceArea` by 2 in integers.
7. **Sorting angles with the cross product alone.** It is not a valid order over a full circle. Split into two halves first.
8. **Angle windows without a wrap or a tolerance.** Append a copy of every point angle plus 360, compare with `+ 1e-9`, and handle the point at the center separately.

## Practice list

- [ ] [Valid Boomerang](https://leetcode.com/problems/valid-boomerang/) (LeetCode 1037, Easy): the cross product must not be zero.
- [ ] [Minimum Time Visiting All Points](https://leetcode.com/problems/minimum-time-visiting-all-points/) (LeetCode 1266, Easy): add the Chebyshev distance of each leg.
- [ ] [Largest Triangle Area](https://leetcode.com/problems/largest-triangle-area/) (LeetCode 812, Easy): try all triples.
- [ ] [Minimum Area Rectangle](https://leetcode.com/problems/minimum-area-rectangle/) (LeetCode 939, Medium): pick a diagonal and look up the other two corners.
- [ ] [Minimum Lines to Represent a Line Chart](https://leetcode.com/problems/minimum-lines-to-represent-a-line-chart/) (LeetCode 2280, Medium): compare neighbor slopes by cross multiplication.
- [ ] [Find the Number of Ways to Place People II](https://leetcode.com/problems/find-the-number-of-ways-to-place-people-ii/) (LeetCode 3027, Hard): sort by x (higher y first on ties), then keep a y limit.
- [ ] [Perfect Rectangle](https://leetcode.com/problems/perfect-rectangle/) (LeetCode 391, Hard): areas must fill the bounding box, and only its four corners appear an odd number of times.
- [ ] [Maximum Number of Darts Inside of a Circular Dartboard](https://leetcode.com/problems/maximum-number-of-darts-inside-of-a-circular-dartboard/) (LeetCode 1453, Hard): try the circles that pass through two darts.
- [ ] [Rectangle Area II](https://leetcode.com/problems/rectangle-area-ii/) (LeetCode 850, Hard): line sweep, then speed it up with a segment tree.

## Interview questions

<details>
<summary><strong>Q1. Why do you use the cross product instead of slopes or angles?</strong></summary>

It answers "left, right or straight" with two multiplications and one subtraction. With integer input the result is exact. Slopes need a special case for vertical lines, and `atan2` rounds.

</details>

<details>
<summary><strong>Q2. How large can the coordinates be before your code overflows?</strong></summary>

If coordinates are at most C in size, a difference is at most 2C, and a cross product is at most 8C^2. For C = 10^9 that is 8 * 10^18, which fits in `long long`. Beyond that I would use `__int128` or ask about the limits.

</details>

<details>
<summary><strong>Q3. Monotone chain has a loop inside a loop. Why is it O(n) after sorting?</strong></summary>

Each chain pushes and pops each point at most once. So all runs of the inner loop together are O(n), and the sort dominates. Comparison methods that return corners in order cannot do better: the hull of the points `(x, x*x)` sorts the x values.

</details>

<details>
<summary><strong>Q4. Why does the change u = x + y, v = x - y help with Manhattan distance?</strong></summary>

It turns `|dx| + |dy|` into `max(|du|, |dv|)`. The largest value can be found on u and v separately, as largest minus smallest. So O(n^2) pairs become one pass.

</details>
