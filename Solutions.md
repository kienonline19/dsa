# Python reference solutions

**752 solutions · Python 3.10 or later · Standard library only**

Use the same ID as in [Exercises.md](Exercises.md). Each answer is a complete `solve(s)` function with a call to `run(solve)`. It reads one test case from standard input. The shared setup handles parsing, output formatting, and recurring operations.

**To run by hand**, copy the [shared setup](#shared-setup) and the chosen exercise block, in that order, into a Python file. Run it once per table row. For an empty file, provide no input.

**To extract a script automatically**, save the following optional utility as `pick.py` beside `Solutions.md`. Run `python pick.py 042 > main.py` and then `python main.py`. Lettered IDs such as `S03` work too. The utility prints source code without running it.

```py
import re
import sys
from pathlib import Path

text = Path(__file__).with_name("Solutions.md").read_text(encoding="utf-8")
key = sys.argv[1].upper().zfill(3)
fence = chr(96) * 3
def block(source):
    return source.split(fence + "python\n", 1)[1].split("\n" + fence, 1)[0]

part = re.search(r"^### " + re.escape(key) + r"\. .+$", text, re.M)
if part is None:
    raise SystemExit("Unknown exercise ID")
setup = block(text.split("\n## Shared setup\n", 1)[1])
print(setup, block(text[part.end():]), sep="\n\n")
```

## Contents

| Unit | Topic | IDs | Tasks |
|---:|:---|:---|---:|
| 01 | [Sums, products and number properties](#unit-01-sums-products-and-number-properties) | 001–076 | 73 |
| 02 | [Basic programs](#unit-02-basic-programs) | 077–080 | 4 |
| 03 | [Conditions, loops and dates](#unit-03-conditions-loops-and-dates) | 082–113 | 32 |
| 04 | [Functions](#unit-04-functions) | 115–120 | 6 |
| 05 | [One-dimensional arrays](#unit-05-one-dimensional-arrays) | 122–310 | 188 |
| 06 | [Rectangular matrices](#unit-06-rectangular-matrices) | 311–428 | 118 |
| 07 | [Square matrices](#unit-07-square-matrices) | 429–474 | 46 |
| 08 | [Data types, algebra and geometry](#unit-08-data-types-algebra-and-geometry) | 475–592 | 118 |
| 09 | [Calendar and structured records](#unit-09-calendar-and-structured-records) | 593–620, D01 | 29 |
| 10 | [Recursion, trees and search](#unit-10-recursion-trees-and-search) | 702–766 | 65 |
| 11 | [References and memory in Python](#unit-11-references-and-memory-in-python) | P01–P12 | 12 |
| 12 | [Singly linked lists](#unit-12-singly-linked-lists) | 778–806, L01 | 30 |
| 13 | [String functions](#unit-13-string-functions) | S01–S13 | 13 |
| 14 | [Text files and data processing](#unit-14-text-files-and-data-processing) | F01–F18 | 18 |

## Shared setup

`ints` reads integers. `nums` uses exact rational numbers for finite decimals. `fmt` converts booleans to 1 or 0, formats numbers, and separates entries with spaces. `lines` separates rows. A zero-based Python index becomes a one-based position in the printed result.

The setup also contains the routines for polynomial division, distinct roots, magic squares and linked nodes. Only the functions called by an exercise do any work.

```python
import calendar
import itertools as it
import math
import re
import sys
from collections import Counter
from datetime import date, timedelta
from fractions import Fraction as F
from functools import lru_cache
from math import factorial, gcd, isqrt, lcm, prod, sqrt

def ints(s):
    return list(map(int, s.split()))

def nums(s):
    return list(map(F, s.split()))

def fmt(x):
    if isinstance(x, bool):
        return str(int(x))
    if isinstance(x, (list, tuple)):
        return " ".join(map(fmt, x)) or "EMPTY"
    if isinstance(x, F):
        if x.denominator == 1:
            return str(x.numerator)
        units = round(abs(x)*10**6)
        whole, frac = divmod(units, 10**6)
        sign = "-" if x < 0 and units else ""
        return f"{sign}{whole}.{frac:06}".rstrip("0").rstrip(".")
    if isinstance(x, float):
        t = f"{x:.6f}".rstrip("0").rstrip(".")
        return "0" if t == "-0" else t
    return str(x)

def lines(items):
    return "\n".join(map(fmt, items)) or "EMPTY"

def run(f):
    print(fmt(f(sys.stdin.read().rstrip("\r\n"))))

def vector(s, cast=int):
    tokens = s.split()
    n = int(tokens[0])
    assert len(tokens) == n + 1
    return list(map(cast, tokens[1:]))

def grid(s, cast=int, square=False):
    head, *body = s.splitlines()
    m, n = [int(head)] * 2 if square else ints(head)
    a = [list(map(cast, row.split())) for row in body]
    assert len(a) == m and all(len(row) == n for row in a)
    return a

def flat(a):
    return [x for row in a for x in row]

def columns(a):
    return [list(col) for col in zip(*a)]

def pairs(a):
    return zip(a, a[1:])

def digits(x):
    return list(map(int, str(abs(x))))

def prime(x):
    if x < 2:
        return False
    return all(x % d for d in range(2, isqrt(x) + 1))

def square_num(x):
    return x >= 0 and isqrt(x) ** 2 == x

def perfect(x):
    if x < 2:
        return False
    total = 1
    for d in range(2, isqrt(x) + 1):
        if x % d == 0:
            total += d
            if d != x // d:
                total += x // d
    return total == x

def power_of(x, base):
    if x < 1:
        return False
    while x % base == 0:
        x //= base
    return x == 1

def mean(a):
    return sum(a) / len(a) if a else "NONE"

def geometric(a):
    if not a:
        return "NONE"
    return math.exp(sum(map(math.log, a)) / len(a))

def peak(x, neighbors):
    return bool(neighbors) and x > max(neighbors)

def extreme(x, neighbors):
    return bool(neighbors) and (x > max(neighbors) or x < min(neighbors))

def adjacent(a, i):
    return a[max(0, i-1):i] + a[i+1:i+2]

def nearby(a, i, j):
    return [a[r][c] for r in range(max(i-1, 0), min(i+2, len(a)))
            for c in range(max(j-1, 0), min(j+2, len(a[0])))
            if (r, c) != (i, j)]

def half_away(x):
    return (1 if x >= 0 else -1) * math.floor(abs(x) + F(1, 2))

def permute_slots(a, keep, order=sorted):
    values = iter(order([x for x in a if keep(x)]))
    return [next(values) if keep(x) else x for x in a]

def border(m, n):
    if m == 1:
        return [(0, j) for j in range(n)]
    if n == 1:
        return [(i, 0) for i in range(m)]
    return ([(0, j) for j in range(n)] +
            [(i, n-1) for i in range(1, m)] +
            [(m-1, j) for j in range(n-2, -1, -1)] +
            [(i, 0) for i in range(m-2, 0, -1)])

def put(a, positions, values):
    for (i, j), value in zip(positions, values):
        a[i][j] = value
    return a

def fraction(x):
    return [x.numerator, x.denominator]

def comparison(x, y):
    return int(x > y) - int(x < y)

def read_date(s):
    d, m, y = ints(s)
    return date(y, m, d)

def dmy(d):
    return [d.day, d.month, d.year]

def triangle_kind(sides):
    a, b, c = sorted(sides)
    if a <= 0 or a + b <= c:
        return "INVALID"
    if a == c:
        return "EQUILATERAL"
    right = math.isclose(a*a + b*b, c*c, rel_tol=1e-12)
    if a == b or b == c:
        return "RIGHT_ISOSCELES" if right else "ISOSCELES"
    return "RIGHT" if right else "SCALENE"

def cross(a, b, c):
    return ((b[0]-a[0])*(c[1]-a[1]) -
            (b[1]-a[1])*(c[0]-a[0]))

def parse_triangle(s):
    x, y, u, v, w, z = nums(s)
    return (x, y), (u, v), (w, z)

class Node:
    def __init__(self, value, nxt=None):
        self.value = value
        self.next = nxt

def chain(values):
    head = None
    for value in reversed(values):
        head = Node(value, head)
    return head

def traverse(head):
    while head is not None:
        yield head.value
        head = head.next


# Polynomial coefficients run from the highest power to the constant.
def trim(p):
    for i, x in enumerate(p):
        if x:
            return p[i:]
    return [F(0)]

def poly_value(p, x):
    y = 0
    for c in p:
        y = y*x + c
    return y

def derivative(p):
    return [c*(len(p)-i-1) for i, c in enumerate(p[:-1])] or [F(0)]

def poly_div(p, q):
    p, q = trim(p), trim(q)
    if q == [0]:
        raise ZeroDivisionError
    quot = []
    while p and len(p) >= len(q):
        factor = F(p[0]) / q[0]
        quot.append(factor)
        for j, c in enumerate(q):
            p[j] -= factor*c
        p = p[1:]
    return trim(quot), trim(p)

def real_roots(p, lo, hi):
    p = trim(list(map(F, p)))
    if len(p) == 1:
        return "ALL" if p[0] == 0 else "NONE"
    # Divide out repeated factors before counting distinct real roots.
    a, b = p, derivative(p)
    while b != [0]:
        a, b = b, poly_div(a, b)[1]
    p = poly_div(p, a)[0]
    seq = [p, derivative(p)]
    while len(seq[-1]) > 1:
        seq.append([-c for c in poly_div(seq[-2], seq[-1])[1]])

    def changes(x):
        vals = [poly_value(f, x) for f in seq]
        return sum(a*b < 0 for a, b in pairs([v for v in vals if v]))

    lo, hi = F(lo), F(hi)
    roots = [lo] if poly_value(p, lo) == 0 else []
    stack = [(lo, hi, changes(lo), changes(hi))]
    while stack:
        a, b, u, v = stack.pop()
        if u == v:
            continue
        if u-v == 1 and b-a < F(1, 10**10):
            roots.append((a+b)/2)
            continue
        mid = (a+b)/2
        w = changes(mid)
        stack.extend([(mid, b, w, v), (a, mid, u, w)])
    return roots or "NONE"


def magic_square(n):
    if n == 2:
        return None
    if n % 2:
        a = [[0]*n for _ in range(n)]
        i, j = 0, n//2
        for x in range(1, n*n+1):
            a[i][j] = x
            u, v = (i-1) % n, (j+1) % n
            if a[u][v]:
                i = (i+1) % n
            else:
                i, j = u, v
        return a
    if n % 4 == 0:
        a = [[i*n+j+1 for j in range(n)] for i in range(n)]
        for i in range(n):
            for j in range(n):
                if i % 4 == j % 4 or i % 4 + j % 4 == 3:
                    a[i][j] = n*n+1-a[i][j]
        return a
    h, k = n//2, n//4
    b = magic_square(h)
    offsets = [[0, 2], [3, 1]]
    a = [[b[i%h][j%h] + offsets[i//h][j//h]*h*h
          for j in range(n)] for i in range(n)]
    for i in range(h):
        left = range(1, k+1) if i == k else range(k)
        for j in it.chain(left, range(n-k+1, n)):
            a[i][j], a[i+h][j] = a[i+h][j], a[i][j]
    return a
```

## Unit 01. Sums, products and number properties

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [001](#001-first-integers) · [021](#021-divisor-sum) · [042](#042-strict-sum-limit) · [064](#064-linear-equation).

### 001. First integers

```python
def solve(s):
    n = int(s)
    return sum(k for k in range(1, n+1))

run(solve)
```

### 002. Squares

```python
def solve(s):
    n = int(s)
    return sum(k**2 for k in range(1, n+1))

run(solve)
```

### 003. Harmonic sum

```python
def solve(s):
    n = int(s)
    return sum(1 / k for k in range(1, n+1))

run(solve)
```

### 004. Even denominators

```python
def solve(s):
    n = int(s)
    return sum(1 / (2*k) for k in range(1, n+1))

run(solve)
```

### 005. Odd denominators

```python
def solve(s):
    n = int(s)
    return sum(1 / (2*k+1) for k in range(0, n+1))

run(solve)
```

### 006. Consecutive factors

```python
def solve(s):
    n = int(s)
    return sum(1 / (k*(k+1)) for k in range(1, n+1))

run(solve)
```

### 007. Consecutive ratios

```python
def solve(s):
    n = int(s)
    return sum(k / (k+1) for k in range(1, n+1))

run(solve)
```

### 008. Odd over even

```python
def solve(s):
    n = int(s)
    return sum((2*k+1) / (2*k+2) for k in range(0, n+1))

run(solve)
```

### 009. Factorial

```python
def solve(s):
    return prod(range(1, int(s)+1))

run(solve)
```

### 010. Integer power

```python
def solve(s):
    x, n = ints(s)
    return x**n

run(solve)
```

### 011. Sum of factorials

```python
def solve(s):
    n = int(s)
    return sum(factorial(k) for k in range(1, n+1))

run(solve)
```

### 012. Powers of x

```python
def solve(s):
    x, n = ints(s)
    return sum(x**k for k in range(1, n+1))

run(solve)
```

### 013. Even powers

```python
def solve(s):
    x, n = ints(s)
    return sum(x**(2*k) for k in range(1, n+1))

run(solve)
```

### 014. Odd powers

```python
def solve(s):
    x, n = ints(s)
    return sum(x**(2*k+1) for k in range(0, n+1))

run(solve)
```

### 015. Reciprocal triangular numbers

```python
def solve(s):
    n = int(s)
    return sum(2 / (k*(k+1)) for k in range(1, n+1))

run(solve)
```

### 016. Weighted powers

```python
def solve(s):
    x, n = ints(s)
    return sum(2*x**k / (k*(k+1)) for k in range(1, n+1))

run(solve)
```

### 017. Factorial denominators

```python
def solve(s):
    x, n = ints(s)
    return sum(x**k / factorial(k) for k in range(1, n+1))

run(solve)
```

### 018. Even factorial denominators

```python
def solve(s):
    x, n = ints(s)
    return sum(x**(2*k) / factorial(2*k) for k in range(0, n+1))

run(solve)
```

### 019. Odd factorial denominators

```python
def solve(s):
    x, n = ints(s)
    return 1 + sum(x**(2*k+1) / factorial(2*k+1) for k in range(0, n+1))

run(solve)
```

### 020. Positive divisors

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return d

run(solve)
```

### 021. Divisor sum

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return sum(d)

run(solve)
```

### 022. Divisor product

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return prod(d)

run(solve)
```

### 023. Divisor count

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return len(d)

run(solve)
```

### 024. Odd divisors

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return [x for x in d if x % 2]

run(solve)
```

### 025. Even divisor sum

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return sum(x for x in d if x % 2 == 0)

run(solve)
```

### 026. Odd divisor product

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return prod(x for x in d if x % 2)

run(solve)
```

### 027. Even divisor count

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return sum(x % 2 == 0 for x in d)

run(solve)
```

### 028. Proper divisor sum

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return sum(d) - n

run(solve)
```

### 029. Largest odd divisor

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return max(x for x in d if x % 2)

run(solve)
```

### 030. Perfect number

```python
def solve(s):
    return perfect(int(s))

run(solve)
```

### 031. Primality

```python
def solve(s):
    return prime(int(s))

run(solve)
```

### 032. Square number

```python
def solve(s):
    return square_num(int(s))

run(solve)
```

### 033. Repeated twos

```python
def solve(s):
    n = int(s)
    z = 0
    for k in range(1, n+1):
        z = (2 + z) ** (1 / (2))
    return z

run(solve)
```

### 034. Increasing outer terms

```python
def solve(s):
    n = int(s)
    z = 0
    for k in range(1, n+1):
        z = (k + z) ** (1 / (2))
    return z

run(solve)
```

### 036. Nested factorials

```python
def solve(s):
    n = int(s)
    z = 0
    for k in range(1, n+1):
        z = (factorial(k) + z) ** (1 / (2))
    return z

run(solve)
```

### 037. Changing root order

```python
def solve(s):
    n = int(s)
    z = 0
    for k in range(2, n+1):
        z = (k + z) ** (1 / (k))
    return z

run(solve)
```

### 038. Root order one higher

```python
def solve(s):
    n = int(s)
    z = 0
    for k in range(1, n+1):
        z = (k + z) ** (1 / (k+1))
    return z

run(solve)
```

### 039. Factorials with changing roots

```python
def solve(s):
    n = int(s)
    z = 0
    for k in range(1, n+1):
        z = (factorial(k) + z) ** (1 / (k+1))
    return z

run(solve)
```

### 040. Nested powers

```python
def solve(s):
    x, n = ints(s)
    z = 0
    for k in range(1, n+1):
        z = (x**k + z) ** (1 / (2))
    return z

run(solve)
```

### 041. Continued fraction

```python
def solve(s):
    n = int(s)
    z = 1
    for k in range(1, n+1):
        z = 1 / (1 + z)
    return z

run(solve)
```

### 042. Strict sum limit

```python
def solve(s):
    n = int(s)
    return (isqrt(8*(n-1)+1)-1)//2

run(solve)
```

### 043. Digit count

```python
def solve(s):
    d = digits(int(s))
    return len(d)

run(solve)
```

### 044. Digit sum

```python
def solve(s):
    d = digits(int(s))
    return sum(d)

run(solve)
```

### 045. Digit product

```python
def solve(s):
    d = digits(int(s))
    return prod(d)

run(solve)
```

### 046. Odd digit count

```python
def solve(s):
    d = digits(int(s))
    return sum(x % 2 for x in d)

run(solve)
```

### 047. Even digit sum

```python
def solve(s):
    d = digits(int(s))
    return sum(x for x in d if x % 2 == 0)

run(solve)
```

### 048. Odd digit product

```python
def solve(s):
    d = digits(int(s))
    return prod(x for x in d if x % 2)

run(solve)
```

### 049. Leading digit

```python
def solve(s):
    d = digits(int(s))
    return d[0]

run(solve)
```

### 050. Reversed number

```python
def solve(s):
    return int(s[::-1])

run(solve)
```

### 051. Largest digit

```python
def solve(s):
    d = digits(int(s))
    return max(d)

run(solve)
```

### 052. Smallest digit

```python
def solve(s):
    d = digits(int(s))
    return min(d)

run(solve)
```

### 053. Largest digit frequency

```python
def solve(s):
    d = digits(int(s))
    return d.count(max(d))

run(solve)
```

### 054. Smallest digit frequency

```python
def solve(s):
    d = digits(int(s))
    return d.count(min(d))

run(solve)
```

### 056. Odd digits only

```python
def solve(s):
    d = digits(int(s))
    return all(x % 2 for x in d)

run(solve)
```

### 057. Even digits only

```python
def solve(s):
    d = digits(int(s))
    return all(x % 2 == 0 for x in d)

run(solve)
```

### 059. Palindrome

```python
def solve(s):
    d = digits(int(s))
    return d == d[::-1]

run(solve)
```

### 060. Increasing digits

```python
def solve(s):
    d = digits(int(s))
    return all(x < y for x, y in pairs(d))

run(solve)
```

### 061. Decreasing digits

```python
def solve(s):
    d = digits(int(s))
    return all(x > y for x, y in pairs(d))

run(solve)
```

### 062. Greatest common divisor

```python
def solve(s):
    return gcd(*ints(s))

run(solve)
```

### 063. Least common multiple

```python
def solve(s):
    return lcm(*ints(s))

run(solve)
```

### 064. Linear equation

```python
def solve(s):
    a, b = ints(s)
    if a == 0:
        return "ALL" if b == 0 else "NONE"
    return F(-b, a)

run(solve)
```

### 065. Quadratic equation

```python
def solve(s):
    a, b, c = ints(s)
    if a == 0:
        return ("ALL" if c == 0 else "NONE") if b == 0 else F(-c, b)
    d = b*b - 4*a*c
    if d < 0:
        return "NONE"
    if d == 0:
        return F(-b, 2*a)
    return sorted([(-b-sqrt(d))/(2*a), (-b+sqrt(d))/(2*a)])

run(solve)
```

### 066. Quartic equation

The shared solver uses a Sturm sequence. Every root lies within the bound $1+10^4$ because the first nonzero coefficient is an integer.

```python
def solve(s):
    return real_roots(ints(s), -10001, 10001)

run(solve)
```

### 067. Alternating powers

```python
def solve(s):
    x, n = ints(s)
    return sum((-1)**(k+1) * x**k for k in range(1, n+1))

run(solve)
```

### 068. Alternating even powers

```python
def solve(s):
    x, n = ints(s)
    return sum((-1)**k * x**(2*k) for k in range(1, n+1))

run(solve)
```

### 069. Alternating odd powers

```python
def solve(s):
    x, n = ints(s)
    return sum((-1)**k * x**(2*k+1) for k in range(0, n+1))

run(solve)
```

### 070. Alternating triangular fractions

```python
def solve(s):
    n = int(s)
    return sum((-1)**(k+1) * 2 / (k*(k+1)) for k in range(1, n+1))

run(solve)
```

### 071. Signed weighted powers

```python
def solve(s):
    x, n = ints(s)
    return sum(2*(-x)**k / (k*(k+1)) for k in range(1, n+1))

run(solve)
```

### 072. Signed factorial series

```python
def solve(s):
    x, n = ints(s)
    return sum((-x)**k / factorial(k) for k in range(1, n+1))

run(solve)
```

### 073. Alternating even factorial series

```python
def solve(s):
    x, n = ints(s)
    return sum((-1)**(k+1)*x**(2*k) / factorial(2*k) for k in range(0, n+1))

run(solve)
```

### 074. Alternating odd factorial series

```python
def solve(s):
    x, n = ints(s)
    return 1 + sum((-1)**(k+1)*x**(2*k+1) / factorial(2*k+1) for k in range(0, n+1))

run(solve)
```

### 075. Power of 2

```python
def solve(s):
    return power_of(int(s), 2)

run(solve)
```

### 076. Power of 3

```python
def solve(s):
    return power_of(int(s), 3)

run(solve)
```

## Unit 02. Basic programs

[Contents](#contents) · [Shared setup](#shared-setup)

### 077. First integers

```python
def solve(s):
    n = int(s)
    return sum(k for k in range(1, n+1))

run(solve)
```

### 078. Positive divisors

```python
def solve(s):
    n = int(s)
    d = [x for x in range(1, n+1) if n % x == 0]
    return d

run(solve)
```

### 079. Digit count

```python
def solve(s):
    d = digits(int(s))
    return len(d)

run(solve)
```

### 080. Weighted powers

```python
def solve(s):
    x, n = ints(s)
    return sum(2*x**k / (k*(k+1)) for k in range(1, n+1))

run(solve)
```

## Unit 03. Conditions, loops and dates

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [082](#082-largest-of-three) · [102](#102-next-day).

### 082. Largest of three

```python
def solve(s):
    return max(nums(s))

run(solve)
```

### 083. Same sign

```python
def solve(s):
    a, b = nums(s)
    return a*b > 0

run(solve)
```

### 084. Linear equation

```python
def solve(s):
    a, b = ints(s)
    if a == 0:
        return "ALL" if b == 0 else "NONE"
    return F(-b, a)

run(solve)
```

### 085. Calendar quarter

```python
def solve(s):
    return (int(s)+2)//3

run(solve)
```

### 086. Cubes

```python
def solve(s):
    n = int(s)
    return sum(k**3 for k in range(1, n+1))

run(solve)
```

### 087. First sum above a threshold

```python
def solve(s):
    return (isqrt(8*int(s)+1)-1)//2 + 1

run(solve)
```

### 088. Uppercase interval

```python
def solve(s):
    a, b = s.split()
    out = []
    for k in range(ord(a), ord(b)+1):
        out.append(chr(k))
    return "".join(out)

run(solve)
```

### 089. Odd sum below n

```python
def solve(s):
    return (int(s)//2)**2

run(solve)
```

### 090. Strict sum limit

```python
def solve(s):
    n = int(s)
    return (isqrt(8*(n-1)+1)-1)//2

run(solve)
```

### 091. Odd integers below a limit

```python
def solve(s):
    return  [x for x in range(1, int(s), 2)]

run(solve)
```

### 092. Greatest common divisor

```python
def solve(s):
    return gcd(*ints(s))

run(solve)
```

### 093. Primality

```python
def solve(s):
    return prime(int(s))

run(solve)
```

### 094. Odd integers below a limit with exclusions

```python
def solve(s):
    return  [x for x in range(1, int(s), 2) if x not in (5, 7, 93)]

run(solve)
```

### 095. Remove negative signs

```python
def solve(s):
    return [abs(x) for x in nums(s)]

run(solve)
```

### 096. Piecewise function

```python
def solve(s):
    x = F(s)
    return 2*x*x + 5*x + 9 if x >= 5 else -2*x*x + 4*x - 9

run(solve)
```

### 097. Triangle by sides

```python
def solve(s):
    return triangle_kind(nums(s))

run(solve)
```

### 098. Two linear equations

```python
def solve(s):
    a, b, c, d, e, f = ints(s)
    det = a*e - b*d
    u, v = c*e - b*f, a*f - c*d
    if det:
        return [F(u, det), F(v, det)]
    if u or v or (a == b == d == e == 0 and (c or f)):
        return "NONE"
    return "MANY"

run(solve)
```

### 099. Three values in order

```python
def solve(s):
    a, b, c = nums(s)
    if a > b:
        a, b = b, a
    if b > c:
        b, c = c, b
    if a > b:
        a, b = b, a
    return [a, b, c]

run(solve)
```

### 100. Quadratic equation

```python
def solve(s):
    a, b, c = ints(s)
    if a == 0:
        return ("ALL" if c == 0 else "NONE") if b == 0 else F(-c, b)
    d = b*b - 4*a*c
    if d < 0:
        return "NONE"
    if d == 0:
        return F(-b, 2*a)
    return sorted([(-b-sqrt(d))/(2*a), (-b+sqrt(d))/(2*a)])

run(solve)
```

### 101. Days in a month

```python
def solve(s):
    m, y = ints(s)
    return calendar.monthrange(y, m)[1]

run(solve)
```

### 102. Next day

```python
def solve(s):
    return dmy(read_date(s) + timedelta(days=1))

run(solve)
```

### 103. Previous day

```python
def solve(s):
    return dmy(read_date(s) + timedelta(days=-1))

run(solve)
```

### 104. Day of year

```python
def solve(s):
    return read_date(s).timetuple().tm_yday

run(solve)
```

### 105. Read a 2-digit number

```python
def solve(s):
    value = int(s)
    n = abs(value)
    small = ("zero one two three four five six seven eight nine ten eleven "
             "twelve thirteen fourteen fifteen sixteen seventeen eighteen nineteen").split()
    tens = "_ _ twenty thirty forty fifty sixty seventy eighty ninety".split()
    words = ["minus"] if value < 0 else []
    if n >= 100:
        words += [small[n//100], "hundred"]
        n %= 100
    if n >= 20:
        words.append(tens[n//10])
        n %= 10
    if n:
        words.append(small[n])
    return words

run(solve)
```

### 106. Read a 3-digit number

```python
def solve(s):
    value = int(s)
    n = abs(value)
    small = ("zero one two three four five six seven eight nine ten eleven "
             "twelve thirteen fourteen fifteen sixteen seventeen eighteen nineteen").split()
    tens = "_ _ twenty thirty forty fifty sixty seventy eighty ninety".split()
    words = ["minus"] if value < 0 else []
    if n >= 100:
        words += [small[n//100], "hundred"]
        n %= 100
    if n >= 20:
        words.append(tens[n//10])
        n %= 10
    if n:
        words.append(small[n])
    return words

run(solve)
```

### 107. Real nth root

```python
def solve(s):
    a, b = s.split()
    x, n = float(a), int(b)
    if x < 0 and n % 2 == 0:
        return "NONE"
    return math.copysign(abs(x)**(1/n), x)

run(solve)
```

### 108. Signed exponent

```python
def solve(s):
    x, y = ints(s)
    return "UNDEFINED" if x == 0 and y <= 0 else F(x)**y

run(solve)
```

### 109. Multiplication table

```python
def solve(s):
    a, b = ints(s)
    return lines([i*j for j in range(1, 11)] for i in range(a, b+1))

run(solve)
```

### 110. Banknote combinations

```python
def solve(s):
    t = int(s)
    return lines([a, b, (t-a-2*b)//5]
                 for a in range(t+1) for b in range((t-a)//2+1)
                 if (t-a-2*b) % 5 == 0)

run(solve)
```

### 111. Four triangle patterns

```python
def solve(s):
    h, shape, fill = s.split()
    h = int(h)
    width = 2*h-1 if shape == "C" else h
    rows = []
    for i in range(h):
        a, b = (h-1-i, h-1+i) if shape == "C" else (0, i)
        row = ["."] * width
        for j in range(a, b+1):
            if fill == "S" or i == h-1 or j in (a, b):
                row[j] = "*"
        rows.append("".join(row))
    return lines(rows)

run(solve)
```

### 112. Rectangle patterns

```python
def solve(s):
    m, n, mode = s.split()
    m, n = int(m), int(n)
    return lines("".join("*" if mode == "S" or i in (0, m-1) or j in (0, n-1)
                         else "." for j in range(n)) for i in range(m))

run(solve)
```

### 113. Sine in radians

After reducing the angle, sum $\sum_{k=0}^{\infty}(-1)^k x^{2k+1}/(2k+1)!$.

```python
def solve(s):
    x = math.remainder(float(s), 2*math.pi)
    term = total = x
    k = 1
    while abs(term) > 1e-13:
        term *= -x*x / (2*k*(2*k+1))
        total += term
        k += 1
    return total

run(solve)
```

## Unit 04. Functions

[Contents](#contents) · [Shared setup](#shared-setup)

### 115. Student average

```python
def solve(s):
    name, marks = s.splitlines()
    return lines([name, mean(nums(marks))])

run(solve)
```

### 116. First integers

```python
def solve(s):
    n = int(s)
    return n*(n+1)//2

run(solve)
```

### 117. Powers of x

```python
def solve(s):
    x, n = ints(s)
    return sum(x**k for k in range(1, n+1))

run(solve)
```

### 118. Function versions

Name the functions by number and select one from a dictionary.

```python
def f82(s):
    return max(nums(s))

def f83(s):
    a, b = nums(s)
    return a*b > 0

def f84(s):
    a, b = ints(s)
    if a == 0:
        return "ALL" if b == 0 else "NONE"
    return F(-b, a)

def f85(s):
    return (int(s)+2)//3

def f86(s):
    n = int(s)
    return sum(k**3 for k in range(1, n+1))

def f87(s):
    return (isqrt(8*int(s)+1)-1)//2 + 1

def f88(s):
    a, b = s.split()
    out = []
    for k in range(ord(a), ord(b)+1):
        out.append(chr(k))
    return "".join(out)

def f89(s):
    return (int(s)//2)**2

def f90(s):
    n = int(s)
    return (isqrt(8*(n-1)+1)-1)//2

def f91(s):
    return  [x for x in range(1, int(s), 2)]

def f92(s):
    return gcd(*ints(s))

def f93(s):
    return prime(int(s))

def f94(s):
    return  [x for x in range(1, int(s), 2) if x not in (5, 7, 93)]

def f95(s):
    return [abs(x) for x in nums(s)]

def f96(s):
    x = F(s)
    return 2*x*x + 5*x + 9 if x >= 5 else -2*x*x + 4*x - 9

def f97(s):
    return triangle_kind(nums(s))

def f98(s):
    a, b, c, d, e, f = ints(s)
    det = a*e - b*d
    u, v = c*e - b*f, a*f - c*d
    if det:
        return [F(u, det), F(v, det)]
    if u or v or (a == b == d == e == 0 and (c or f)):
        return "NONE"
    return "MANY"

def f99(s):
    a, b, c = nums(s)
    if a > b:
        a, b = b, a
    if b > c:
        b, c = c, b
    if a > b:
        a, b = b, a
    return [a, b, c]

def f100(s):
    a, b, c = ints(s)
    if a == 0:
        return ("ALL" if c == 0 else "NONE") if b == 0 else F(-c, b)
    d = b*b - 4*a*c
    if d < 0:
        return "NONE"
    if d == 0:
        return F(-b, 2*a)
    return sorted([(-b-sqrt(d))/(2*a), (-b+sqrt(d))/(2*a)])

def f101(s):
    m, y = ints(s)
    return calendar.monthrange(y, m)[1]

def f102(s):
    return dmy(read_date(s) + timedelta(days=1))

def f103(s):
    return dmy(read_date(s) + timedelta(days=-1))

def f104(s):
    return read_date(s).timetuple().tm_yday

def f105(s):
    value = int(s)
    n = abs(value)
    small = ("zero one two three four five six seven eight nine ten eleven "
             "twelve thirteen fourteen fifteen sixteen seventeen eighteen nineteen").split()
    tens = "_ _ twenty thirty forty fifty sixty seventy eighty ninety".split()
    words = ["minus"] if value < 0 else []
    if n >= 100:
        words += [small[n//100], "hundred"]
        n %= 100
    if n >= 20:
        words.append(tens[n//10])
        n %= 10
    if n:
        words.append(small[n])
    return words

def f106(s):
    value = int(s)
    n = abs(value)
    small = ("zero one two three four five six seven eight nine ten eleven "
             "twelve thirteen fourteen fifteen sixteen seventeen eighteen nineteen").split()
    tens = "_ _ twenty thirty forty fifty sixty seventy eighty ninety".split()
    words = ["minus"] if value < 0 else []
    if n >= 100:
        words += [small[n//100], "hundred"]
        n %= 100
    if n >= 20:
        words.append(tens[n//10])
        n %= 10
    if n:
        words.append(small[n])
    return words

def f107(s):
    a, b = s.split()
    x, n = float(a), int(b)
    if x < 0 and n % 2 == 0:
        return "NONE"
    return math.copysign(abs(x)**(1/n), x)

def f108(s):
    x, y = ints(s)
    return "UNDEFINED" if x == 0 and y <= 0 else F(x)**y

def f109(s):
    a, b = ints(s)
    return lines([i*j for j in range(1, 11)] for i in range(a, b+1))

def f110(s):
    t = int(s)
    return lines([a, b, (t-a-2*b)//5]
                 for a in range(t+1) for b in range((t-a)//2+1)
                 if (t-a-2*b) % 5 == 0)

def f111(s):
    h, shape, fill = s.split()
    h = int(h)
    width = 2*h-1 if shape == "C" else h
    rows = []
    for i in range(h):
        a, b = (h-1-i, h-1+i) if shape == "C" else (0, i)
        row = ["."] * width
        for j in range(a, b+1):
            if fill == "S" or i == h-1 or j in (a, b):
                row[j] = "*"
        rows.append("".join(row))
    return lines(rows)

def f112(s):
    m, n, mode = s.split()
    m, n = int(m), int(n)
    return lines("".join("*" if mode == "S" or i in (0, m-1) or j in (0, n-1)
                         else "." for j in range(n)) for i in range(m))

def f113(s):
    x = math.remainder(float(s), 2*math.pi)
    term = total = x
    k = 1
    while abs(term) > 1e-13:
        term *= -x*x / (2*k*(2*k+1))
        total += term
        k += 1
    return total

functions = {i: globals()[f"f{i}"] for i in range(82, 114)}

def solve(s):
    number, data = s.split("\n", 1)
    return functions[int(number)](data)

run(solve)
```

### 119. Primes below n

```python
def solve(s):
    n = int(s)
    return [x for x in range(2, n) if prime(x)]

run(solve)
```

### 120. Nonnegative perfect squares below n

```python
def solve(s):
    n = int(s)
    return [k*k for k in range(isqrt(n-1)+1)]

run(solve)
```

## Unit 05. One-dimensional arrays

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [122](#122-maximum-value) · [142](#142-minimum-value) · [162](#162-product-of-neighbors) · [182](#182-opposite-sign-neighbors) · [203](#203-tens-digit-five) · [223](#223-prime-count) · [243](#243-prime-value) · [263](#263-order-within-signs) · [283](#283-reverse-the-array) · [303](#303-longest-positive-subarray).

### 122. Maximum value

```python
def solve(s):
    a = vector(s, F)
    return max(a)

run(solve)
```

### 123. First minimum position

```python
def solve(s):
    a = vector(s)
    return a.index(min(a))+1

run(solve)
```

### 124. Even below 2004

```python
def solve(s):
    a = vector(s)
    return any(x % 2 == 0 and x < 2004 for x in a)

run(solve)
```

### 125. Primes below 100

```python
def solve(s):
    a = vector(s)
    return sum(x < 100 and prime(x) for x in a)

run(solve)
```

### 126. Negative sum

```python
def solve(s):
    a = vector(s, F)
    return sum(x for x in a if x < 0)

run(solve)
```

### 127. Decimal ordering

```python
def solve(s):
    a = vector(s, F)
    return sorted(a)

run(solve)
```

### 128. Read decimals

```python
def solve(s):
    a = vector(s, F)
    return a

run(solve)
```

### 129. Read integers

```python
def solve(s):
    a = vector(s)
    return a

run(solve)
```

### 130. Write decimals

```python
def solve(s):
    a = vector(s, F)
    return a

run(solve)
```

### 131. Write integers

```python
def solve(s):
    a = vector(s)
    return a

run(solve)
```

### 132. Even entries

```python
def solve(s):
    a = vector(s)
    return [x for x in a if x % 2 == 0]

run(solve)
```

### 133. Negative positions

```python
def solve(s):
    a = vector(s, F)
    return [i for i, x in enumerate(a, 1) if x < 0]

run(solve)
```

### 134. Maximum value

```python
def solve(s):
    a = vector(s, F)
    return max(a)

run(solve)
```

### 135. First positive entry

```python
def solve(s):
    a = vector(s, F)
    matches = [i for i, x in enumerate(a) if x > 0]
    if not matches:
        return -1
    k = matches[0]
    return a[k]

run(solve)
```

### 136. Last even entry

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if x % 2 == 0]
    if not matches:
        return -1
    k = matches[-1]
    return a[k]

run(solve)
```

### 137. Smallest entry position

```python
def solve(s):
    a = vector(s, F)
    matches = [i for i, x in enumerate(a) if True]
    if not matches:
        return -1
    k = min(matches, key=lambda i: a[i])
    return k+1

run(solve)
```

### 138. First even entry position

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if x % 2 == 0]
    if not matches:
        return -1
    k = matches[0]
    return k+1

run(solve)
```

### 139. Last perfect number position

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if perfect(x)]
    if not matches:
        return -1
    k = matches[-1]
    return k+1

run(solve)
```

### 140. Smallest positive entry

```python
def solve(s):
    a = vector(s, F)
    matches = [i for i, x in enumerate(a) if x > 0]
    if not matches:
        return -1
    k = min(matches, key=lambda i: a[i])
    return a[k]

run(solve)
```

### 141. Smallest positive entry position

```python
def solve(s):
    a = vector(s, F)
    matches = [i for i, x in enumerate(a) if x > 0]
    if not matches:
        return -1
    k = min(matches, key=lambda i: a[i])
    return k+1

run(solve)
```

### 142. Minimum value

```python
def solve(s):
    a = vector(s, F)
    return min(a)

run(solve)
```

### 143. First even entry

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if x % 2 == 0]
    if not matches:
        return -1
    k = matches[0]
    return a[k]

run(solve)
```

### 144. First prime

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if prime(x)]
    if not matches:
        return -1
    k = matches[0]
    return a[k]

run(solve)
```

### 145. First perfect number

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if perfect(x)]
    if not matches:
        return -1
    k = matches[0]
    return a[k]

run(solve)
```

### 146. First negative entry

```python
def solve(s):
    a = vector(s, F)
    matches = [i for i, x in enumerate(a) if x < 0]
    if not matches:
        return -1
    k = matches[0]
    return a[k]

run(solve)
```

### 147. Last positive entry

```python
def solve(s):
    a = vector(s, F)
    matches = [i for i, x in enumerate(a) if x > 0]
    if not matches:
        return -1
    k = matches[-1]
    return a[k]

run(solve)
```

### 148. Last prime

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if prime(x)]
    if not matches:
        return -1
    k = matches[-1]
    return a[k]

run(solve)
```

### 149. Last perfect number

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if perfect(x)]
    if not matches:
        return -1
    k = matches[-1]
    return a[k]

run(solve)
```

### 150. Largest negative entry

```python
def solve(s):
    a = vector(s, F)
    matches = [i for i, x in enumerate(a) if x < 0]
    if not matches:
        return -1
    k = max(matches, key=lambda i: a[i])
    return a[k]

run(solve)
```

### 151. Largest prime

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if prime(x)]
    if not matches:
        return -1
    k = max(matches, key=lambda i: a[i])
    return a[k]

run(solve)
```

### 152. Smallest perfect number

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if perfect(x)]
    if not matches:
        return -1
    k = min(matches, key=lambda i: a[i])
    return a[k]

run(solve)
```

### 153. Smallest even entry

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if x % 2 == 0]
    if not matches:
        return -1
    k = min(matches, key=lambda i: a[i])
    return a[k]

run(solve)
```

### 154. Smallest negative entry position

```python
def solve(s):
    a = vector(s, F)
    matches = [i for i, x in enumerate(a) if x < 0]
    if not matches:
        return -1
    k = min(matches, key=lambda i: a[i])
    return k+1

run(solve)
```

### 155. Entry farthest from x

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data, F)
    x = F(arg)
    return max(a, key=lambda v: abs(v-x))

run(solve)
```

### 156. Entry closest to x

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data, F)
    x = F(arg)
    return min(a, key=lambda v: abs(v-x))

run(solve)
```

### 157. Covering interval

```python
def solve(s):
    a = vector(s, F)
    return [min(a), max(a)]

run(solve)
```

### 158. Symmetric interval

```python
def solve(s):
    a = vector(s, F)
    return max(map(abs, a))

run(solve)
```

### 159. First value above 2003

```python
def solve(s):
    a = vector(s, F)
    matches = [i for i, x in enumerate(a) if x > 2003]
    if not matches:
        return -1
    k = matches[0]
    return a[k]

run(solve)
```

### 160. Last value between minus one and zero

```python
def solve(s):
    a = vector(s, F)
    matches = [i for i, x in enumerate(a) if -1 < x < 0]
    if not matches:
        return -1
    k = matches[-1]
    return a[k]

run(solve)
```

### 161. First value in range

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data, F)
    l, r = nums(arg)
    return next((v for v in a if l <= v <= r), -1)

run(solve)
```

### 162. Product of neighbors

```python
def solve(s):
    a = vector(s, F)
    return next((i+1 for i in range(1, len(a)-1) if a[i] == a[i-1]*a[i+1]), -1)

run(solve)
```

### 163. First nonnegative square

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if square_num(x)]
    if not matches:
        return -1
    k = matches[0]
    return a[k]

run(solve)
```

### 164. First nonnegative palindrome

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if x >= 0 and str(x) == str(x)[::-1]]
    if not matches:
        return -1
    k = matches[0]
    return a[k]

run(solve)
```

### 165. First entry with an odd leading digit

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if digits(x)[0] % 2]
    if not matches:
        return -1
    k = matches[0]
    return a[k]

run(solve)
```

### 166. First power of two

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if power_of(x, 2)]
    if not matches:
        return 0
    k = matches[0]
    return a[k]

run(solve)
```

### 167. Largest entry with only odd digits

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if all(y % 2 for y in digits(x))]
    if not matches:
        return 0
    k = max(matches, key=lambda i: a[i])
    return a[k]

run(solve)
```

### 168. Largest power of five

```python
def solve(s):
    a = vector(s)
    matches = [i for i, x in enumerate(a) if power_of(x, 5)]
    if not matches:
        return 0
    k = max(matches, key=lambda i: a[i])
    return a[k]

run(solve)
```

### 169. Next even integer

```python
def solve(s):
    a = vector(s)
    return 2*(max(a)//2+1)

run(solve)
```

### 170. Next prime

```python
def solve(s):
    a = vector(s)
    p = max(2, max(a)+1)
    while not prime(p):
        p += 1
    return p

run(solve)
```

### 171. Array GCD

```python
def solve(s):
    a = vector(s)
    return gcd(*a)

run(solve)
```

### 172. Array LCM

```python
def solve(s):
    a = vector(s)
    return lcm(*a)

run(solve)
```

### 173. Rarest digit

```python
def solve(s):
    a = vector(s)
    c = Counter(d for x in a for d in digits(x))
    return min(c, key=lambda d: (c[d], d))

run(solve)
```

### 174. Value pairs

```python
def solve(s):
    a = vector(s, F)
    b = sorted(a)
    return lines(it.combinations(b, 2))

run(solve)
```

### 175. Closest pair

```python
def solve(s):
    a = vector(s, F)
    b = sorted(a)
    return min(pairs(b), key=lambda p: p[1]-p[0])

run(solve)
```

### 176. Negative values

```python
def solve(s):
    a = vector(s, F)
    return [x for i, x in enumerate(a) if x < 0]

run(solve)
```

### 177. Values in range

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data, F)
    l, r = nums(arg)
    return [v for v in a if l <= v <= r]

run(solve)
```

### 178. Even values in range

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)
    l, r = ints(arg)
    return [v for v in a if l <= v <= r and v % 2 == 0]

run(solve)
```

### 179. Above the next absolute value

```python
def solve(s):
    a = vector(s, F)
    return [x for i, x in enumerate(a) if i+1 < len(a) and x > abs(a[i+1])]

run(solve)
```

### 180. Between neighbor magnitudes

```python
def solve(s):
    a = vector(s, F)
    return [x for i, x in enumerate(a) if 0 < i < len(a)-1 and abs(a[i-1]) < x < abs(a[i+1])]

run(solve)
```

### 181. Adjacent evens

```python
def solve(s):
    a = vector(s)
    return [x for i, x in enumerate(a) if x % 2 == 0 and any(y % 2 == 0 for y in adjacent(a, i))]

run(solve)
```

### 182. Opposite-sign neighbors

```python
def solve(s):
    a = vector(s, F)
    return [x for i, x in enumerate(a) if any(x*y < 0 for y in adjacent(a, i))]

run(solve)
```

### 183. Maximum positions

```python
def solve(s):
    a = vector(s, F)
    largest = max(a)
    return [i+1 for i, x in enumerate(a) if x == largest]

run(solve)
```

### 184. Prime positions

```python
def solve(s):
    a = vector(s)
    return [i+1 for i, x in enumerate(a) if prime(x)]

run(solve)
```

### 185. Square positions

```python
def solve(s):
    a = vector(s)
    return [i+1 for i, x in enumerate(a) if square_num(x)]

run(solve)
```

### 186. First negative matches

```python
def solve(s):
    a = vector(s, F)
    target = next((x for x in a if x < 0), None)
    return [i+1 for i, x in enumerate(a) if x == target]

run(solve)
```

### 187. Smallest positive matches

```python
def solve(s):
    a = vector(s, F)
    target = min((x for x in a if x > 0), default=None)
    return [i+1 for i, x in enumerate(a) if x == target]

run(solve)
```

### 188. Largest even matches

```python
def solve(s):
    a = vector(s)
    target = max((x for x in a if x % 2 == 0), default=None)
    return [i+1 for i, x in enumerate(a) if x == target]

run(solve)
```

### 189. Odd leading digit values

```python
def solve(s):
    a = vector(s)
    return [x for i, x in enumerate(a) if digits(x)[0] % 2]

run(solve)
```

### 190. Only odd digits

```python
def solve(s):
    a = vector(s)
    return [x for i, x in enumerate(a) if all(d % 2 for d in digits(x))]

run(solve)
```

### 191. Local maxima

```python
def solve(s):
    a = vector(s, F)
    return [x for i, x in enumerate(a) if peak(x, adjacent(a, i))]

run(solve)
```

### 192. Even leading digit values

```python
def solve(s):
    a = vector(s)
    return [x for i, x in enumerate(a) if digits(x)[0] % 2 == 0]

run(solve)
```

### 193. Powers of three

```python
def solve(s):
    a = vector(s)
    return [x for i, x in enumerate(a) if power_of(x, 3)] or 0

run(solve)
```

### 194. All closest pairs

```python
def solve(s):
    a = vector(s)
    b = sorted(a)
    gap = min(y-x for x, y in pairs(b))
    return lines(sorted({(x, y) for x, y in pairs(b) if y-x == gap}))

run(solve)
```

### 196. Negative integer values

```python
def solve(s):
    a = vector(s)
    return [x for i, x in enumerate(a) if x < 0]

run(solve)
```

### 197. Odd leading digit values

```python
def solve(s):
    a = vector(s)
    return [x for i, x in enumerate(a) if digits(x)[0] % 2]

run(solve)
```

### 198. Maximum positions

```python
def solve(s):
    a = vector(s, F)
    largest = max(a)
    return [i+1 for i, x in enumerate(a) if x == largest]

run(solve)
```

### 199. Prime positions

```python
def solve(s):
    a = vector(s)
    return [i+1 for i, x in enumerate(a) if prime(x)]

run(solve)
```

### 200. Array sum

```python
def solve(s):
    a = vector(s)
    return sum(a)

run(solve)
```

### 201. Positive sum

```python
def solve(s):
    a = vector(s, F)
    return sum([x for i, x in enumerate(a) if x > 0])

run(solve)
```

### 202. Odd leading digit sum

```python
def solve(s):
    a = vector(s)
    return sum([x for i, x in enumerate(a) if digits(x)[0] % 2])

run(solve)
```

### 203. Tens digit five

```python
def solve(s):
    a = vector(s)
    return sum([x for i, x in enumerate(a) if abs(x)//10 % 10 == 5])

run(solve)
```

### 204. Above predecessor

```python
def solve(s):
    a = vector(s, F)
    return sum([x for i, x in enumerate(a) if i > 0 and x > a[i-1]])

run(solve)
```

### 205. Sum above the next absolute value

```python
def solve(s):
    a = vector(s, F)
    return sum([x for i, x in enumerate(a) if i+1 < len(a) and x > abs(a[i+1])])

run(solve)
```

### 206. Local maximum sum

```python
def solve(s):
    a = vector(s, F)
    return sum([x for i, x in enumerate(a) if peak(x, adjacent(a, i))])

run(solve)
```

### 207. Local extremum sum

```python
def solve(s):
    a = vector(s, F)
    return sum([x for i, x in enumerate(a) if extreme(x, adjacent(a, i))])

run(solve)
```

### 208. Square sum

```python
def solve(s):
    a = vector(s)
    return sum([x for i, x in enumerate(a) if square_num(x)])

run(solve)
```

### 209. Palindrome sum

```python
def solve(s):
    a = vector(s)
    return sum([x for i, x in enumerate(a) if x >= 0 and str(x) == str(x)[::-1]])

run(solve)
```

### 210. Even leading digit sum

```python
def solve(s):
    a = vector(s)
    return sum([x for i, x in enumerate(a) if digits(x)[0] % 2 == 0])

run(solve)
```

### 211. Prime average

```python
def solve(s):
    a = vector(s)
    return mean([x for i, x in enumerate(a) if prime(x)])

run(solve)
```

### 212. Positive average

```python
def solve(s):
    a = vector(s, F)
    return mean([x for i, x in enumerate(a) if x > 0])

run(solve)
```

### 213. Mean above x

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data, F)
    x = F(arg)
    return mean([v for v in a if v > x])

run(solve)
```

### 214. Positive geometric mean

```python
def solve(s):
    a = vector(s, F)
    return geometric([x for i, x in enumerate(a) if x > 0])

run(solve)
```

### 215. Mean pair distance

In sorted order, each value contributes positively for every smaller index and negatively for every larger one.

```python
def solve(s):
    a = vector(s, F)
    b = sorted(a)
    n = len(b)
    return sum((2*i-n+1)*x for i, x in enumerate(b)) / math.comb(n, 2)

run(solve)
```

### 216. Even count

```python
def solve(s):
    a = vector(s)
    return len([x for i, x in enumerate(a) if x % 2 == 0])

run(solve)
```

### 217. Positive multiples of seven

```python
def solve(s):
    a = vector(s)
    return len([x for i, x in enumerate(a) if x > 0 and x % 7 == 0])

run(solve)
```

### 218. Palindrome count

```python
def solve(s):
    a = vector(s)
    return len([x for i, x in enumerate(a) if x >= 0 and str(x) == str(x)[::-1]])

run(solve)
```

### 219. Target frequency

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)
    x = int(arg)
    return a.count(x)

run(solve)
```

### 220. Final digit five

```python
def solve(s):
    a = vector(s)
    return len([x for i, x in enumerate(a) if abs(x) % 10 == 5])

run(solve)
```

### 221. Compare parity counts

```python
def solve(s):
    a = vector(s)
    odd = sum(x % 2 for x in a)
    return comparison(odd, len(a)-odd)

run(solve)
```

### 222. Local extremum count

```python
def solve(s):
    a = vector(s, F)
    return len([x for i, x in enumerate(a) if extreme(x, adjacent(a, i))])

run(solve)
```

### 223. Prime count

```python
def solve(s):
    a = vector(s)
    return len([x for i, x in enumerate(a) if prime(x)])

run(solve)
```

### 224. Perfect numbers

```python
def solve(s):
    a = vector(s)
    return len([x for i, x in enumerate(a) if perfect(x)])

run(solve)
```

### 225. Maximum count

```python
def solve(s):
    a = vector(s, F)
    largest = max(a)
    return len([x for i, x in enumerate(a) if x == largest])

run(solve)
```

### 226. Adjacent evens

```python
def solve(s):
    a = vector(s)
    return sum(x % 2 == y % 2 == 0 for x, y in pairs(a))

run(solve)
```

### 227. Sign changes

```python
def solve(s):
    a = vector(s)
    return sum(x*y < 0 for x, y in pairs(a))

run(solve)
```

### 228. Growing magnitude

```python
def solve(s):
    a = vector(s)
    return sum(x*y > 0 and abs(y) > abs(x) for x, y in pairs(a))

run(solve)
```

### 229. Distinct count

```python
def solve(s):
    a = vector(s)
    return len(set(a))

run(solve)
```

### 230. Frequency table

```python
def solve(s):
    a = vector(s)
    return lines(Counter(a).items())

run(solve)
```

### 231. Values seen exactly once

```python
def solve(s):
    a = vector(s)
    c = Counter(a)
    return [x for x, v in c.items() if v == 1]

run(solve)
```

### 232. Values seen at least twice

```python
def solve(s):
    a = vector(s)
    c = Counter(a)
    return [x for x, v in c.items() if v > 1]

run(solve)
```

### 233. Frequency table

```python
def solve(s):
    a = vector(s)
    return lines(Counter(a).items())

run(solve)
```

### 234. Exclusive value count

```python
def solve(s):
    p, q, r, t = s.splitlines()
    a, b = ints(q), ints(t)
    return len(set(a) ^ set(b))

run(solve)
```

### 235. Exclusive values

```python
def solve(s):
    p, q, r, t = s.splitlines()
    a, b = ints(q), ints(t)
    return sorted(set(a) ^ set(b))

run(solve)
```

### 236. Overlapping matches

```python
def solve(s):
    p, q, r, t = s.splitlines()
    a, b = ints(q), ints(t)
    k = len(a)
    return sum(b[i:i+k] == a for i in range(len(b)-k+1))

run(solve)
```

### 237. Most frequent entries

```python
def solve(s):
    a = vector(s)
    c = Counter(a)
    high = max(c.values())
    return [x for x, v in c.items() if v == high]

run(solve)
```

### 238. Most frequent entries

```python
def solve(s):
    a = vector(s)
    c = Counter(a)
    high = max(c.values())
    return [x for x, v in c.items() if v == high]

run(solve)
```

### 239. Distinct primes

```python
def solve(s):
    a = vector(s)
    return sum(prime(x) for x in set(a))

run(solve)
```

### 240. Zero

```python
def solve(s):
    a = vector(s)
    return 0 in a

run(solve)
```

### 241. Consecutive zeros

```python
def solve(s):
    a = vector(s)
    return any(x == y == 0 for x, y in pairs(a))

run(solve)
```

### 242. Even value

```python
def solve(s):
    a = vector(s)
    return any(x % 2 == 0 for x in a)

run(solve)
```

### 243. Prime value

```python
def solve(s):
    a = vector(s)
    return any(prime(x) for x in a)

run(solve)
```

### 244. Large perfect numbers

```python
def solve(s):
    a = vector(s)
    return not any(x > 256 and perfect(x) for x in a)

run(solve)
```

### 245. All even

```python
def solve(s):
    a = vector(s)
    return all(x % 2 == 0 for x in a)

run(solve)
```

### 246. Mirror order

```python
def solve(s):
    a = vector(s)
    return a == a[::-1]

run(solve)
```

### 247. Odd adjacent sums

```python
def solve(s):
    a = vector(s)
    return all((x+y) % 2 for x, y in pairs(a))

run(solve)
```

### 248. Increasing sequence

```python
def solve(s):
    a = vector(s)
    return all(x < y for x, y in pairs(a))

run(solve)
```

### 249. Decreasing sequence

```python
def solve(s):
    a = vector(s)
    return all(x > y for x, y in pairs(a))

run(solve)
```

### 250. Arithmetic progression

```python
def solve(s):
    a = vector(s)
    d = a[1]-a[0] if len(a) > 1 else 0
    return [1, d] if all(y-x == d for x, y in pairs(a)) else 0

run(solve)
```

### 251. Constant sequence

```python
def solve(s):
    a = vector(s)
    return len(set(a)) == 1

run(solve)
```

### 252. Wave

```python
def solve(s):
    a = vector(s)
    return all(extreme(a[i], adjacent(a, i)) for i in range(1, len(a)-1))

run(solve)
```

### 253. Inclusion

```python
def solve(s):
    p, q, r, t = s.splitlines()
    a, b = ints(q), ints(t)
    return set(a) <= set(b)

run(solve)
```

### 254. Record highs

```python
def solve(s):
    a = vector(s)
    best = -math.inf
    count = 0
    for x in a:
        if x > best:
            best = x
            count += 1
    return count

run(solve)
```

### 255. All entries in nondecreasing order

```python
def solve(s):
    a = vector(s)
    return sorted(a)

run(solve)
```

### 256. All entries in nonincreasing order

```python
def solve(s):
    a = vector(s)
    return sorted(a, reverse=True)

run(solve)
```

### 257. Odd entries in nondecreasing order

```python
def solve(s):
    a = vector(s)
    return permute_slots(a, lambda x: x % 2)

run(solve)
```

### 258. Primes in nondecreasing order

```python
def solve(s):
    a = vector(s)
    return permute_slots(a, lambda x: prime(x))

run(solve)
```

### 259. Perfect numbers in nonincreasing order

```python
def solve(s):
    a = vector(s)
    return permute_slots(a, lambda x: perfect(x), lambda b: sorted(b, reverse=True))

run(solve)
```

### 260. Same multiset

```python
def solve(s):
    p, q, r, t = s.splitlines()
    a, b = ints(q), ints(t)
    return Counter(a) == Counter(b)

run(solve)
```

### 261. Positive entries in nondecreasing order

```python
def solve(s):
    a = vector(s)
    return permute_slots(a, lambda x: x > 0)

run(solve)
```

### 262. Order within parity

```python
def solve(s):
    a = vector(s)
    a = permute_slots(a, lambda x: x % 2 == 0)
    return permute_slots(a, lambda x: x % 2)

run(solve)
```

### 263. Order within signs

```python
def solve(s):
    a = vector(s)
    a = permute_slots(a, lambda x: x > 0)
    return permute_slots(a, lambda x: x < 0, lambda b: sorted(b, reverse=True))

run(solve)
```

### 264. Merge in ascending order

```python
def solve(s):
    p, q, r, t = s.splitlines()
    a, b = ints(q), ints(t)
    import heapq
    merged = list(heapq.merge(a, b))
    return merged

run(solve)
```

### 265. Descending merge

```python
def solve(s):
    p, q, r, t = s.splitlines()
    a, b = ints(q), ints(t)
    import heapq
    merged = list(heapq.merge(a, b))
    return merged[::-1]

run(solve)
```

### 266. Insert at a position

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)
    k, x = ints(arg)
    a.insert(k-1, x)
    return a

run(solve)
```

### 267. Maintain descending order

```python
def solve(s):
    a = vector(s)
    from bisect import insort
    b = []
    for x in a:
        insort(b, -x)
    return [-x for x in b]

run(solve)
```

### 268. Parity flags

```python
def solve(s):
    a = vector(s)
    return [x % 2 for x in a]

run(solve)
```

### 269. Sorted insertion

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)
    x = int(arg)
    from bisect import insort
    insort(a, x)
    return a

run(solve)
```

### 270. Maintain ascending order

```python
def solve(s):
    a = vector(s)
    from bisect import insort
    b = []
    for x in a:
        insort(b, x)
    return b

run(solve)
```

### 271. Delete by position

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)
    k = int(arg)
    del a[k-1]
    return a

run(solve)
```

### 272. Remove maximum values

```python
def solve(s):
    a = vector(s, F)
    top = max(a)
    return [x for x in a if x != top]

run(solve)
```

### 273. Remove negative values

```python
def solve(s):
    a = vector(s)
    return [x for x in a if x >= 0]

run(solve)
```

### 274. Remove even values

```python
def solve(s):
    a = vector(s)
    return [x for x in a if x % 2]

run(solve)
```

### 275. Remove perfect squares

```python
def solve(s):
    a = vector(s)
    return [x for x in a if not square_num(x)]

run(solve)
```

### 276. Remove x

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)
    x = int(arg)
    return [v for v in a if v != x]

run(solve)
```

### 277. Remove prime values

```python
def solve(s):
    a = vector(s)
    return [x for x in a if not prime(x)]

run(solve)
```

### 278. Keep first occurrences

```python
def solve(s):
    a = vector(s)
    return list(dict.fromkeys(a))

run(solve)
```

### 279. Remove all repeats

```python
def solve(s):
    a = vector(s)
    c = Counter(a)
    return [x for x in a if c[x] == 1]

run(solve)
```

### 280. Ones first

```python
def solve(s):
    a = vector(s)
    return sorted(a, key=lambda x: x != 1)

run(solve)
```

### 281. Evens, zeros and odds

```python
def solve(s):
    a = vector(s)
    return sorted(a, key=lambda x: 2 if x % 2 else int(x == 0))

run(solve)
```

### 282. Multiples of three first

```python
def solve(s):
    a = vector(s)
    return sorted(a, key=lambda x: x % 3 != 0)

run(solve)
```

### 283. Reverse the array

```python
def solve(s):
    a = vector(s)
    return a[::-1]

run(solve)
```

### 284. Reverse even entries

```python
def solve(s):
    a = vector(s)
    a = permute_slots(a, lambda x: x % 2 == 0, reversed)
    return a

run(solve)
```

### 285. Reverse positive entries

```python
def solve(s):
    a = vector(s)
    a = permute_slots(a, lambda x: x > 0, reversed)
    return a

run(solve)
```

### 286. Rotate left

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)

    k = int(arg) % len(a)
    return a[k:] + a[:k]

run(solve)
```

### 287. Rotate right

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)

    k = -int(arg) % len(a)
    return a[k:] + a[:k]

run(solve)
```

### 288. Parity colors

```python
def solve(s):
    a = vector(s)
    return [("Y:" if x % 2 == 0 else "W:") + str(x) for x in a]

run(solve)
```

### 289. Two parity rows

```python
def solve(s):
    a = vector(s)
    return lines([[x for x in a if x % 2 == r] for r in [0, 1]])

run(solve)
```

### 290. Reverse even and odd entries

```python
def solve(s):
    a = vector(s)
    a = permute_slots(a, lambda x: x % 2 == 0, reversed)
    return permute_slots(a, lambda x: x % 2, reversed)

run(solve)
```

### 291. Swap the extremes

```python
def solve(s):
    a = vector(s)
    lo, hi = min(a), max(a)
    return [hi if x == lo else lo if x == hi else x for x in a]

run(solve)
```

### 292. Nearest integers

```python
def solve(s):
    a = vector(s, F)
    return list(map(half_away, a))

run(solve)
```

### 293. All subarrays

```python
def solve(s):
    a = vector(s)
    ans = []
    for i in range(len(a)):
        for j in range(i+1, len(a)+1):
            ans.append([i+1, j])
    return lines(ans)

run(solve)
```

### 294. At least three

```python
def solve(s):
    a = vector(s)
    ans = []
    for i in range(len(a)):
        for j in range(i+1, len(a)+1):
            if not (j-i >= 3):
                continue
            ans.append([i+1, j])
    return lines(ans)

run(solve)
```

### 295. Increasing runs

```python
def solve(s):
    a = vector(s)
    ans = []
    for i in range(len(a)):
        for j in range(i+1, len(a)+1):
            if j-i > 1 and a[j-2] >= a[j-1]:
                break
            ans.append([i+1, j])
    return lines(ans)

run(solve)
```

### 296. Runs containing a maximum

```python
def solve(s):
    a = vector(s)
    high = max(a)
    ans = []
    for i in range(len(a)):
        for j in range(i+1, len(a)+1):
            if j-i > 1 and a[j-2] >= a[j-1]:
                break
            if not (high in a[i:j]):
                continue
            ans.append([i+1, j])
    return lines(ans)

run(solve)
```

### 297. Increasing sums

```python
def solve(s):
    a = vector(s)
    ans = []
    for i in range(len(a)):
        total = 0
        for j in range(i+1, len(a)+1):
            total += a[j-1]
            if j-i > 1 and a[j-2] >= a[j-1]:
                break
            ans.append(total)
    return ans

run(solve)
```

### 298. Increasing runs of length two or more

```python
def solve(s):
    a = vector(s)
    ans = 0
    for i in range(len(a)):
        for j in range(i+1, len(a)+1):
            if j-i > 1 and a[j-2] >= a[j-1]:
                break
            if not (j-i > 1):
                continue
            ans += 1
    return ans

run(solve)
```

### 299. Positive runs

```python
def solve(s):
    a = vector(s)
    ans = []
    for i in range(len(a)):
        for j in range(i+1, len(a)+1):
            if a[j-1] <= 0:
                break
            if not (j-i > 1):
                continue
            ans.append([i+1, j])
    return lines(ans)

run(solve)
```

### 300. Decreasing subarrays

```python
def solve(s):
    a = vector(s)
    ans = 0
    for i in range(len(a)):
        for j in range(i+1, len(a)+1):
            if j-i > 1 and a[j-2] <= a[j-1]:
                break
            ans += 1
    return ans

run(solve)
```

### 301. Contiguous match

```python
def solve(s):
    p, q, r, t = s.splitlines()
    a, b = ints(q), ints(t)
    k = len(a)
    return any(b[i:i+k] == a for i in range(len(b)-k+1))

run(solve)
```

### 302. Overlapping matches

```python
def solve(s):
    p, q, r, t = s.splitlines()
    a, b = ints(q), ints(t)
    k = len(a)
    return sum(b[i:i+k] == a for i in range(len(b)-k+1))

run(solve)
```

### 303. Longest positive subarray

```python
def solve(s):
    a = vector(s)
    best = None
    for i in range(len(a)):
        for j in range(i+1, len(a)+1):
            if a[j-1] <= 0:
                break
            score = j-i
            if best is None or score > best[0]:
                best = (score, i+1, j)
    return best[1:] if best else "NONE"

run(solve)
```

### 304. Target sum

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)
    target = int(arg)
    ans = []
    for i in range(len(a)):
        total = 0
        for j in range(i+1, len(a)+1):
            total += a[j-1]
            if not (total == target):
                continue
            return [i+1, j]
    return "NONE"

run(solve)
```

### 305. Best positive subarray

```python
def solve(s):
    a = vector(s)
    best = None
    for i in range(len(a)):
        total = 0
        for j in range(i+1, len(a)+1):
            total += a[j-1]
            if a[j-1] <= 0:
                break
            score = total
            if best is None or score > best[0]:
                best = (score, i+1, j)
    return best[1:] if best else "NONE"

run(solve)
```

### 306. Maximum subarray

```python
def solve(s):
    a = vector(s)
    best = None
    for i in range(len(a)):
        total = 0
        for j in range(i+1, len(a)+1):
            total += a[j-1]
            score = total
            if best is None or score > best[0]:
                best = (score, i+1, j)
    return best[1:] if best else "NONE"

run(solve)
```

### 307. Odd entries

```python
def solve(s):
    a = vector(s)
    return [x for i, x in enumerate(a) if x % 2]

run(solve)
```

### 308. Negative integer values

```python
def solve(s):
    a = vector(s)
    return [x for i, x in enumerate(a) if x < 0]

run(solve)
```

### 309. Neighbor sums

```python
def solve(s):
    a = vector(s)
    return [sum(adjacent(a, i)) for i in range(len(a))]

run(solve)
```

### 310. Prime values

```python
def solve(s):
    a = vector(s)
    return [x for i, x in enumerate(a) if prime(x)]

run(solve)
```

## Unit 06. Rectangular matrices

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [311](#311-read-integer-matrix) · [331](#331-specified-row-sum) · [351](#351-only-positive-values) · [371](#371-rows-containing-a-maximum) · [391](#391-maximum-rectangle) · [411](#411-extract-even-entries).

### 311. Read integer matrix

```python
def solve(s):
    a = grid(s)
    return lines(a)

run(solve)
```

### 312. Read decimal matrix

```python
def solve(s):
    a = grid(s, F)
    return lines(a)

run(solve)
```

### 313. Write integer matrix

```python
def solve(s):
    a = grid(s)
    return lines(a)

run(solve)
```

### 314. Write decimal matrix

```python
def solve(s):
    a = grid(s, F)
    return lines(a)

run(solve)
```

### 315. Global maximum

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return max(v)

run(solve)
```

### 316. Even below 2015

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return any(x % 2 == 0 and x < 2015 for x in v)

run(solve)
```

### 317. Prime count

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return sum(prime(x) for x in v)

run(solve)
```

### 318. Negative sum

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return sum(x for x in v if x < 0)

run(solve)
```

### 319. Order the matrix

```python
def solve(s):
    a = grid(s, F)
    m, n = len(a), len(a[0])
    v = flat(a)
    b = sorted(v)
    return lines(b[j:j+n] for j in range(0, len(b), n))

run(solve)
```

### 320. Positive sum

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return sum([x for x in v if x > 0])

run(solve)
```

### 321. Odd product

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return prod([x for x in v if x % 2])

run(solve)
```

### 322. Row sum

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, F)
    k = int(arg)-1
    return sum(a[k])

run(solve)
```

### 323. Positive column product

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, F)
    k = int(arg)-1
    return prod([x for x in columns(a)[k] if x > 0])

run(solve)
```

### 324. Positive row sum

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, F)
    k = int(arg)-1
    return sum([x for x in a[k] if x > 0])

run(solve)
```

### 325. Even column product

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    return prod([x for x in columns(a)[k] if x % 2 == 0])

run(solve)
```

### 326. Positive mean

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return mean([x for x in v if x > 0])

run(solve)
```

### 327. Border sum

```python
def solve(s):
    a = grid(s, F)
    m, n = len(a), len(a[0])
    return sum(a[i][j] for i, j in border(m, n))

run(solve)
```

### 328. Positive geometric mean

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return geometric([x for x in v if x > 0])

run(solve)
```

### 329. Absolute values

```python
def solve(s):
    a = grid(s, F)
    return lines([abs(x) for x in row] for row in a)

run(solve)
```

### 330. Round the matrix

```python
def solve(s):
    a = grid(s, F)
    return lines(list(map(half_away, row)) for row in a)

run(solve)
```

### 331. Specified row sum

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, F)
    k = int(arg)-1
    return sum(a[k])

run(solve)
```

### 332. Odd column sum

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    return sum([x for x in columns(a)[k] if x % 2])

run(solve)
```

### 333. Perfect number sum

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return sum([x for x in v if perfect(x)])

run(solve)
```

### 334. Positive count

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return len([x for x in v if x > 0])

run(solve)
```

### 335. Prime count

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return len([x for x in v if prime(x)])

run(solve)
```

### 336. Frequency of x

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, F)

    v = flat(a)
    return v.count(F(arg))

run(solve)
```

### 337. Total digits

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return sum(len(str(x)) for x in v)

run(solve)
```

### 338. Positive row count

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, F)
    k = int(arg)-1
    return len([x for x in a[k] if x > 0])

run(solve)
```

### 339. Perfect number row count

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    return len([x for x in a[k] if perfect(x)])

run(solve)
```

### 340. Negative count in a column

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, F)
    k = int(arg)-1
    return len([x for x in columns(a)[k] if x < 0])

run(solve)
```

### 341. Positive border count

```python
def solve(s):
    a = grid(s, F)
    m, n = len(a), len(a[0])
    return sum(a[i][j] > 0 for i, j in border(m, n))

run(solve)
```

### 342. Count local maxima

```python
def solve(s):
    a = grid(s, F)
    m, n = len(a), len(a[0])
    return len([a[i][j] for i in range(m) for j in range(n)
                if peak(a[i][j], nearby(a, i, j))])

run(solve)
```

### 343. Count local extrema

```python
def solve(s):
    a = grid(s, F)
    m, n = len(a), len(a[0])
    return len([a[i][j] for i in range(m) for j in range(n)
                if extreme(a[i][j], nearby(a, i, j))])

run(solve)
```

### 344. Distinct entries

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return len(set(v))

run(solve)
```

### 345. Sum local extrema

```python
def solve(s):
    a = grid(s, F)
    m, n = len(a), len(a[0])
    return sum([a[i][j] for i in range(m) for j in range(n)
                if extreme(a[i][j], nearby(a, i, j))])

run(solve)
```

### 346. Queen cells

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    rows = list(map(max, a))
    cols = list(map(max, columns(a)))
    left, right = {}, {}
    for i in range(m):
        for j in range(n):
            x = a[i][j]
            left[i-j] = max(x, left.get(i-j, x))
            right[i+j] = max(x, right.get(i+j, x))
    return sum(a[i][j] == rows[i] == cols[j] == left[i-j] == right[i+j]
               for i in range(m) for j in range(n))

run(solve)
```

### 347. Saddle cells

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    rows = list(map(max, a))
    cols = list(map(min, columns(a)))
    return sum(a[i][j] == rows[i] == cols[j] for i in range(m) for j in range(n))

run(solve)
```

### 348. A positive value

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return any(x > 0 for x in v)

run(solve)
```

### 349. A perfect number

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return any(perfect(x) for x in v)

run(solve)
```

### 350. An odd value

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return any(x % 2 for x in v)

run(solve)
```

### 351. Only positive values

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return all(x > 0 for x in v)

run(solve)
```

### 352. Row order

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    return all(x < y for x, y in pairs(a[k]))

run(solve)
```

### 353. Column order

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    return all(x > y for x, y in pairs(columns(a)[k]))

run(solve)
```

### 354. Decreasing both ways

```python
def solve(s):
    a = grid(s)
    return all(x > y for row in a + columns(a) for x, y in pairs(row))

run(solve)
```

### 355. Rows with only negative entries

```python
def solve(s):
    a = grid(s, F)
    return [i for i, row in enumerate(a, 1)
            if all(x < 0 for x in row)]

run(solve)
```

### 356. Rows with only even entries

```python
def solve(s):
    a = grid(s)
    return [i for i, row in enumerate(a, 1)
            if all(x % 2 == 0 for x in row)]

run(solve)
```

### 357. Rows with a prime

```python
def solve(s):
    a = grid(s)
    return [i for i, row in enumerate(a, 1)
            if any(prime(x) for x in row)]

run(solve)
```

### 358. Rows with an even value

```python
def solve(s):
    a = grid(s)
    return [i for i, row in enumerate(a, 1)
            if any(x % 2 == 0 for x in row)]

run(solve)
```

### 359. Rows with a negative value

```python
def solve(s):
    a = grid(s, F)
    return [i for i, row in enumerate(a, 1)
            if any(x < 0 for x in row)]

run(solve)
```

### 360. Columns with a perfect square

```python
def solve(s):
    a = grid(s)
    return [i for i, row in enumerate(columns(a), 1)
            if any(square_num(x) for x in row)]

run(solve)
```

### 361. Rows with negative, zero and positive entries

```python
def solve(s):
    a = grid(s, F)
    return [i for i, row in enumerate(a, 1)
            if min(row) < 0 < max(row) and 0 in row]

run(solve)
```

### 362. Rows with strictly decreasing entries

```python
def solve(s):
    a = grid(s)
    return [i for i, row in enumerate(a, 1)
            if all(x > y for x, y in pairs(row))]

run(solve)
```

### 363. Columns with strictly increasing entries

```python
def solve(s):
    a = grid(s)
    return [i for i, row in enumerate(columns(a), 1)
            if all(x < y for x, y in pairs(row))]

run(solve)
```

### 364. Submatrix test

```python
def solve(s):
    rows = s.splitlines()
    h, w = ints(rows[0])
    a = grid("\n".join(rows[:h+1]))
    b = grid("\n".join(rows[h+1:]))
    hits = sum(all(b[i+r][j:j+w] == a[r] for r in range(h))
               for i in range(len(b)-h+1) for j in range(len(b[0])-w+1))
    return hits > 0

run(solve)
```

### 365. Submatrix frequency

```python
def solve(s):
    rows = s.splitlines()
    h, w = ints(rows[0])
    a = grid("\n".join(rows[:h+1]))
    b = grid("\n".join(rows[h+1:]))
    hits = sum(all(b[i+r][j:j+w] == a[r] for r in range(h))
               for i in range(len(b)-h+1) for j in range(len(b[0])-w+1))
    return hits

run(solve)
```

### 366. First even entry

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return next((x for x in v if x % 2 == 0), "NONE")

run(solve)
```

### 367. Largest entry

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return max(v)

run(solve)
```

### 368. Second distinct maximum

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return sorted(set(v))[-2] if len(set(v)) >= 2 else "NONE"

run(solve)
```

### 369. First positive entry

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return next((x for x in v if x > 0), "NONE")

run(solve)
```

### 370. Largest negative entry

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return max((x for x in v if x < 0), default="NONE")

run(solve)
```

### 371. Rows containing a maximum

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    high = max(v)
    return [i for i, row in enumerate(a, 1) if high in row]

run(solve)
```

### 372. Maximum in row k

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, F)
    k = int(arg)-1
    return max(a[k])

run(solve)
```

### 373. Minimum in column k

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, F)
    k = int(arg)-1
    return min(columns(a)[k])

run(solve)
```

### 374. First prime

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return next((x for x in v if prime(x)), "NONE")

run(solve)
```

### 375. Largest even entry

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return max((x for x in v if x % 2 == 0), default="NONE")

run(solve)
```

### 376. Smallest positive entry

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return min((x for x in v if x > 0), default="NONE")

run(solve)
```

### 377. Largest prime

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return max((x for x in v if prime(x)), default="NONE")

run(solve)
```

### 378. Most frequent digit

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    c = Counter(d for x in v for d in digits(x))
    high = max(c.values())
    return min(x for x in c if c[x] == high)

run(solve)
```

### 379. Frequency of the minimum

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return v.count(min(v))

run(solve)
```

### 380. Frequency of the smallest even entry

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return v.count(min((x for x in v if x % 2 == 0), default=None))

run(solve)
```

### 381. Most frequent value

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    c = Counter(v)
    high = max(c.values())
    return min(x for x in c if c[x] == high)

run(solve)
```

### 382. Largest perfect square

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return max((x for x in v if square_num(x)), default="NONE")

run(solve)
```

### 383. Smallest perfect number

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return min((x for x in v if perfect(x)), default="NONE")

run(solve)
```

### 384. Most frequent digits

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    c = Counter(d for x in v for d in digits(x))
    high = max(c.values())
    return sorted(x for x in c if c[x] == high)

run(solve)
```

### 385. Rows with the largest sum

```python
def solve(s):
    a = grid(s)
    scores = [sum(row) for row in a]
    best = max(scores)
    return [i for i, x in enumerate(scores, 1) if x == best]

run(solve)
```

### 386. Columns with the smallest sum

```python
def solve(s):
    a = grid(s)
    scores = [sum(row) for row in columns(a)]
    best = min(scores)
    return [i for i, x in enumerate(scores, 1) if x == best]

run(solve)
```

### 387. Rows with the most even entries

```python
def solve(s):
    a = grid(s)
    scores = [sum(x % 2 == 0 for x in row) for row in a]
    best = max(scores)
    return [i for i, x in enumerate(scores, 1) if x == best]

run(solve)
```

### 388. Rows with the most primes

```python
def solve(s):
    a = grid(s)
    scores = [sum(prime(x) for x in row) for row in a]
    best = max(scores)
    return [i for i, x in enumerate(scores, 1) if x == best]

run(solve)
```

### 389. Rows with the most perfect numbers

```python
def solve(s):
    a = grid(s)
    scores = [sum(perfect(x) for x in row) for row in a]
    best = max(scores)
    return [i for i, x in enumerate(scores, 1) if x == best]

run(solve)
```

### 390. Columns with the most decimal digits in total

```python
def solve(s):
    a = grid(s)
    scores = [sum(len(digits(x)) for x in row) for row in columns(a)]
    best = max(scores)
    return [i for i, x in enumerate(scores, 1) if x == best]

run(solve)
```

### 391. Maximum rectangle

For each top and bottom row, compress the strip into column sums. A negative prefix can only lower any later sum. Time $O(m^2 n)$.

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    best = None
    for top in range(m):
        sums = [0]*n
        for bottom in range(top, m):
            sums = [x+y for x, y in zip(sums, a[bottom])]
            total = left = 0
            for right, x in enumerate(sums):
                if total < 0:
                    total, left = 0, right
                total += x
                coords = (top+1, left+1, bottom+1, right+1)
                if best is None or total > best[0] or (total == best[0] and coords < best[1]):
                    best = total, coords
    return [best[0], *best[1]]

run(solve)
```

### 392. Exchange rows

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    p, q = [x-1 for x in ints(arg)]
    a[p], a[q] = a[q], a[p]
    return lines(a)

run(solve)
```

### 393. Exchange columns

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    p, q = [x-1 for x in ints(arg)]
    for r in a:
        r[p], r[q] = r[q], r[p]
    return lines(a)

run(solve)
```

### 394. Shift down

```python
def solve(s):
    a = grid(s)
    return lines(a[-1:] + a[:-1])

run(solve)
```

### 395. Shift up

```python
def solve(s):
    a = grid(s)
    return lines(a[1:] + a[:1])

run(solve)
```

### 396. Shift left

```python
def solve(s):
    a = grid(s)
    return lines([r[1:] + r[:1] for r in a])

run(solve)
```

### 397. Shift right

```python
def solve(s):
    a = grid(s)
    return lines([r[-1:] + r[:-1] for r in a])

run(solve)
```

### 398. Rotate the border clockwise

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    pos = border(m, n)
    b = [a[i][j] for i, j in pos]
    return lines(put(a, pos, b[-1:] + b[:-1]))

run(solve)
```

### 399. Rotate the border counterclockwise

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    pos = border(m, n)
    b = [a[i][j] for i, j in pos]
    return lines(put(a, pos, b[1:] + b[:1]))

run(solve)
```

### 400. Remove one row

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    del a[k]
    return lines(a)

run(solve)
```

### 401. Remove one column

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    if len(a[0]) == 1:
        return "EMPTY"
    for r in a:
        del r[k]
    return lines(a)

run(solve)
```

### 402. Rotate 90 degrees clockwise

```python
def solve(s):
    a = grid(s)
    return lines(columns(a[::-1]))

run(solve)
```

### 403. Rotate 180 degrees

```python
def solve(s):
    a = grid(s)
    return lines([row[::-1] for row in a[::-1]])

run(solve)
```

### 404. Rotate 270 degrees clockwise

```python
def solve(s):
    a = grid(s)
    return lines(columns(a)[::-1])

run(solve)
```

### 405. Reflect across the vertical axis

```python
def solve(s):
    a = grid(s)
    return lines([row[::-1] for row in a])

run(solve)
```

### 406. Reflect across the horizontal axis

```python
def solve(s):
    a = grid(s)
    return lines(a[::-1])

run(solve)
```

### 407. Sort a row in ascending order

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    b = a
    b[k].sort(reverse=False)
    return lines(b)

run(solve)
```

### 408. Sort a row in descending order

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    b = a
    b[k].sort(reverse=True)
    return lines(b)

run(solve)
```

### 409. Sort a column in ascending order

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    b = columns(a)
    b[k].sort(reverse=False)
    return lines(columns(b))

run(solve)
```

### 410. Sort a column in descending order

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)
    k = int(arg)-1
    b = columns(a)
    b[k].sort(reverse=True)
    return lines(columns(b))

run(solve)
```

### 411. Extract even entries

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return sorted([x for x in v if x % 2 == 0], reverse=True)

run(solve)
```

### 412. Extract primes

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    return sorted([x for x in v if prime(x)], reverse=False)

run(solve)
```

### 413. Alternating row order

```python
def solve(s):
    a = grid(s)
    return lines(sorted(r, reverse=i % 2 == 1) for i, r in enumerate(a, 1))

run(solve)
```

### 414. Alternating column order

```python
def solve(s):
    a = grid(s)
    b = [sorted(c, reverse=j % 2 == 0) for j, c in enumerate(columns(a), 1)]
    return lines(columns(b))

run(solve)
```

### 415. Two ways to order all entries

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)

    m, n = len(a), len(a[0])
    def eligible(x):
        return True

    if arg == "B":
        cells = [(i, j) for i in range(m) for j in range(n) if eligible(a[i][j])]
        values = sorted([a[i][j] for i, j in cells], reverse=False)
        return lines(put(a, cells, values))

    for p in range(m*n):
        i, j = divmod(p, n)
        if not eligible(a[i][j]):
            continue
        for q in range(p+1, m*n):
            r, c = divmod(q, n)
            if eligible(a[r][c]) and a[r][c] < a[i][j]:
                a[i][j], a[r][c] = a[r][c], a[i][j]
    return lines(a)

run(solve)
```

### 416. Two ways to order positive entries

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)

    m, n = len(a), len(a[0])
    def eligible(x):
        return x > 0

    if arg == "B":
        cells = [(i, j) for i in range(m) for j in range(n) if eligible(a[i][j])]
        values = sorted([a[i][j] for i, j in cells], reverse=False)
        return lines(put(a, cells, values))

    for p in range(m*n):
        i, j = divmod(p, n)
        if not eligible(a[i][j]):
            continue
        for q in range(p+1, m*n):
            r, c = divmod(q, n)
            if eligible(a[r][c]) and a[r][c] < a[i][j]:
                a[i][j], a[r][c] = a[r][c], a[i][j]
    return lines(a)

run(solve)
```

### 417. Two ways to order even entries

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)

    m, n = len(a), len(a[0])
    def eligible(x):
        return x % 2 == 0

    if arg == "B":
        cells = [(i, j) for i in range(m) for j in range(n) if eligible(a[i][j])]
        values = sorted([a[i][j] for i, j in cells], reverse=True)
        return lines(put(a, cells, values))

    for p in range(m*n):
        i, j = divmod(p, n)
        if not eligible(a[i][j]):
            continue
        for q in range(p+1, m*n):
            r, c = divmod(q, n)
            if eligible(a[r][c]) and a[r][c] > a[i][j]:
                a[i][j], a[r][c] = a[r][c], a[i][j]
    return lines(a)

run(solve)
```

### 418. Separate signs

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    v = flat(a)
    b = permute_slots(v, lambda x: x < 0)
    b = permute_slots(b, lambda x: x > 0, lambda t: sorted(t, reverse=True))
    return lines(b[i:i+n] for i in range(0, len(b), n))

run(solve)
```

### 419. Separate parities

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    v = flat(a)
    b = permute_slots(v, lambda x: x % 2 == 0)
    b = permute_slots(b, lambda x: x % 2, lambda t: sorted(t, reverse=True))
    return lines(b[i:i+n] for i in range(0, len(b), n))

run(solve)
```

### 420. Ordered border

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    pos = border(m, n)
    return lines(put(a, pos, sorted(a[i][j] for i, j in pos)))

run(solve)
```

### 421. Ordered positive border

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    pos = border(m, n)
    pos = [(i, j) for i, j in pos if a[i][j] > 0]
    return lines(put(a, pos, sorted(a[i][j] for i, j in pos)))

run(solve)
```

### 422. Order rows by sum

```python
def solve(s):
    a = grid(s)
    return lines(sorted(a, key=sum))

run(solve)
```

### 423. Spiral order

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    v = flat(a)
    pos = []
    for k in range((min(m, n)+1)//2):
        pos.extend((i+k, j+k) for i, j in border(m-2*k, n-2*k))
    return lines(put(a, pos, sorted(v)))

run(solve)
```

### 424. Zigzag order

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    v = flat(a)
    pos = [(i, j) for i in range(m) for j in (range(n) if i % 2 == 0 else reversed(range(n)))]
    return lines(put(a, pos, sorted(v)))

run(solve)
```

### 425. Extract negative entries

```python
def solve(s):
    a = grid(s, F)
    v = flat(a)
    return sorted([x for x in v if x < 0], reverse=True)

run(solve)
```

### 426. Absolute matrix

```python
def solve(s):
    a = grid(s, F)
    return lines([abs(x) for x in r] for r in a)

run(solve)
```

### 427. Row or column maximum

```python
def solve(s):
    a = grid(s)
    rows = list(map(max, a))
    cols = list(map(max, columns(a)))
    return lines([max(x, y) for y in cols] for x in rows)

run(solve)
```

### 428. Positive neighbors

```python
def solve(s):
    a = grid(s)
    m, n = len(a), len(a[0])
    return lines([sum(x > 0 for x in nearby(a, i, j)) for j in range(n)] for i in range(m))

run(solve)
```

## Unit 07. Square matrices

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [429](#429-read-integer-matrix) · [449](#449-best-square-block) · [469](#469-matrix-sum).

### 429. Read integer matrix

```python
def solve(s):
    a = grid(s, square=True)
    return lines(a)

run(solve)
```

### 430. Read decimal matrix

```python
def solve(s):
    a = grid(s, F, square=True)
    return lines(a)

run(solve)
```

### 431. Traverse integer regions

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, square=True)

    m, n = len(a), len(a[0])
    if arg == "ALL":
        return lines(a)
    values = []
    for i in range(n):
        for j in range(n):
            delta = i-j if arg[0] == "M" else i+j-(n-1)
            part = "U" if delta < 0 else "L" if delta > 0 else ""
            if part == arg[1:]:
                values.append(a[i][j])
    return values

run(solve)
```

### 432. Traverse decimal regions

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, F, square=True)

    m, n = len(a), len(a[0])
    if arg == "ALL":
        return lines(a)
    values = []
    for i in range(n):
        for j in range(n):
            delta = i-j if arg[0] == "M" else i+j-(n-1)
            part = "U" if delta < 0 else "L" if delta > 0 else ""
            if part == arg[1:]:
                values.append(a[i][j])
    return values

run(solve)
```

### 433. Global maximum

```python
def solve(s):
    a = grid(s, F, square=True)
    v = flat(a)
    return max(v)

run(solve)
```

### 434. Even below 2015

```python
def solve(s):
    a = grid(s, square=True)
    v = flat(a)
    return any(x % 2 == 0 and x < 2015 for x in v)

run(solve)
```

### 435. Prime count in a square

```python
def solve(s):
    a = grid(s, square=True)
    v = flat(a)
    return sum(prime(x) for x in v)

run(solve)
```

### 436. Negative sum

```python
def solve(s):
    a = grid(s, F, square=True)
    v = flat(a)
    return sum(x for x in v if x < 0)

run(solve)
```

### 437. Order the matrix

```python
def solve(s):
    a = grid(s, F, square=True)
    m, n = len(a), len(a[0])
    v = flat(a)
    b = sorted(v)
    return lines(b[j:j+n] for j in range(0, len(b), n))

run(solve)
```

### 438. Sum above the main diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i < j)]
    return sum(b)

run(solve)
```

### 439. Sum below the main diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i > j)]
    return sum(b)

run(solve)
```

### 440. Sum on the main diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i == j)]
    return sum(b)

run(solve)
```

### 441. Sum on the secondary diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i+j == n-1)]
    return sum(b)

run(solve)
```

### 442. Even border sum

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i in (0, n-1) or j in (0, n-1)) and a[i][j] % 2 == 0]
    return sum(b)

run(solve)
```

### 443. Maximum above the main diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i < j)]
    return max(b, default="NONE")

run(solve)
```

### 444. Minimum below the main diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i > j)]
    return min(b, default="NONE")

run(solve)
```

### 445. Maximum on the main diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i == j)]
    return max(b, default="NONE")

run(solve)
```

### 446. Maximum on the secondary diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i+j == n-1)]
    return max(b, default="NONE")

run(solve)
```

### 447. Largest prime

```python
def solve(s):
    a = grid(s, square=True)
    v = flat(a)
    return max((x for x in v if prime(x)), default="NONE")

run(solve)
```

### 448. Nearest two entries

```python
def solve(s):
    a = grid(s, square=True)
    v = flat(a)
    b = sorted(v)
    return min(pairs(b), key=lambda p: p[1]-p[0], default="NONE")

run(solve)
```

### 449. Best square block

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, square=True)

    m, n = len(a), len(a[0])
    k = int(arg)
    p = [[0]*(n+1) for _ in range(n+1)]
    for i in range(n):
        for j in range(n):
            p[i+1][j+1] = a[i][j]+p[i][j+1]+p[i+1][j]-p[i][j]
    best = None
    for i in range(n-k+1):
        for j in range(n-k+1):
            value = p[i+k][j+k]-p[i+k][j]-p[i][j+k]+p[i][j]
            if best is None or value > best[0]:
                best = [value, i+1, j+1]
    return best

run(solve)
```

### 450. Matching reflections

```python
def solve(s):
    a = grid(s, F, square=True)
    m, n = len(a), len(a[0])
    return sum(a[i][j] == a[j][i] for i in range(n) for j in range(i))

run(solve)
```

### 451. Decreasing row count

```python
def solve(s):
    a = grid(s, square=True)
    return sum(all(x > y for x, y in pairs(row)) for row in a)

run(solve)
```

### 452. Count local maxima

```python
def solve(s):
    a = grid(s, F, square=True)
    m, n = len(a), len(a[0])
    return len([a[i][j] for i in range(m) for j in range(n)
                if peak(a[i][j], nearby(a, i, j))])

run(solve)
```

### 453. Positive count on the main diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i == j) and a[i][j] > 0]
    return len(b)

run(solve)
```

### 454. Negative count on the secondary diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i+j == n-1) and a[i][j] < 0]
    return len(b)

run(solve)
```

### 455. Even count above the diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    b = [a[i][j] for i in range(n) for j in range(n)
         if (i < j) and a[i][j] % 2 == 0]
    return len(b)

run(solve)
```

### 456. Main diagonal strictly increasing

```python
def solve(s):
    a = grid(s, F, square=True)
    m, n = len(a), len(a[0])
    return all(a[i][i] < a[i+1][i+1] for i in range(n-1))

run(solve)
```

### 457. Matrix symmetric across its main diagonal

```python
def solve(s):
    a = grid(s, square=True)
    return a == columns(a)

run(solve)
```

### 458. Matrix symmetric across its secondary diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    return all(a[i][j] == a[n-1-j][n-1-i] for i in range(n) for j in range(n))

run(solve)
```

### 459. Equal line sums

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    sums = [sum(r) for r in a + columns(a)]
    sums += [sum(a[i][i] for i in range(n)), sum(a[i][n-1-i] for i in range(n))]
    return len(set(sums)) == 1

run(solve)
```

### 460. Order the main diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    pos = [(i, i) for i in range(n)]
    b = sorted([a[i][j] for i, j in pos], reverse=False)
    return lines(put(a, pos, b))

run(solve)
```

### 461. Order the secondary diagonal

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    pos = [(i, n-1-i) for i in range(n)]
    b = sorted([a[i][j] for i, j in pos], reverse=True)
    return lines(put(a, pos, b))

run(solve)
```

### 462. Exchange rows

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, square=True)
    p, q = [x-1 for x in ints(arg)]
    a[p], a[q] = a[q], a[p]
    return lines(a)

run(solve)
```

### 463. Exchange columns

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data, square=True)
    p, q = [x-1 for x in ints(arg)]
    for r in a:
        r[p], r[q] = r[q], r[p]
    return lines(a)

run(solve)
```

### 464. Row sum order

```python
def solve(s):
    a = grid(s, square=True)
    return lines(sorted(a, key=sum))

run(solve)
```

### 465. Even entries first

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    v = flat(a)
    b = sorted(v, key=lambda x: x % 2)
    return lines(b[j:j+n] for j in range(0, len(b), n))

run(solve)
```

### 466. Order the strict upper triangle

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    pos = [(i, j) for i in range(n) for j in range(i+1, n)]
    b = sorted([a[i][j] for i, j in pos], reverse=False)
    return lines(put(a, pos, b))

run(solve)
```

### 467. Order the strict lower triangle

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    pos = [(i, j) for i in range(n) for j in range(i)]
    b = sorted([a[i][j] for i, j in pos], reverse=True)
    return lines(put(a, pos, b))

run(solve)
```

### 468. Construct a magic square

The shared constructor handles odd orders, multiples of four and the other even orders separately. For the last group it exchanges columns between four smaller squares.

```python
def solve(s):
    a = magic_square(int(s))
    return lines(a) if a else "NONE"

run(solve)
```

### 469. Matrix sum

```python
def solve(s):
    head, *data = s.splitlines()
    n = int(head)
    a, b = list(map(ints, data[:n])), list(map(ints, data[n:]))
    return lines([x + y for x, y in zip(r, t)] for r, t in zip(a, b))

run(solve)
```

### 470. Matrix difference

```python
def solve(s):
    head, *data = s.splitlines()
    n = int(head)
    a, b = list(map(ints, data[:n])), list(map(ints, data[n:]))
    return lines([x - y for x, y in zip(r, t)] for r, t in zip(a, b))

run(solve)
```

### 471. Matrix product

```python
def solve(s):
    head, *data = s.splitlines()
    n = int(head)
    a, b = list(map(ints, data[:n])), list(map(ints, data[n:]))
    cols = columns(b)
    return lines([sum(x*y for x, y in zip(r, c)) for c in cols] for r in a)

run(solve)
```

### 472. Inverse matrix

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    a = [list(map(F, row)) for row in a]
    for i, row in enumerate(a):
        row.extend(int(i == j) for j in range(n))
    for j in range(n):
        p = next((r for r in range(j, n) if a[r][j]), None)
        if p is None:
            return "NONE"
        if p != j:
            a[p], a[j] = a[j], a[p]
        pivot = a[j][j]
        a[j] = [x/pivot for x in a[j]]
        for r in range(n):
            if r != j:
                factor = a[r][j]
                a[r] = [x-factor*y for x, y in zip(a[r], a[j])]
    return lines(row[n:] for row in a)

run(solve)
```

### 473. Determinant

```python
def solve(s):
    a = grid(s, square=True)
    m, n = len(a), len(a[0])
    a = [list(map(F, row)) for row in a]
    det = 1
    for j in range(n):
        p = next((r for r in range(j, n) if a[r][j]), None)
        if p is None:
            return 0
        if p != j:
            a[p], a[j] = a[j], a[p]
            det = -det
        pivot = a[j][j]
        det *= pivot
        a[j] = [x/pivot for x in a[j]]
        for r in range(n):
            if r != j:
                factor = a[r][j]
                a[r] = [x-factor*y for x, y in zip(a[r], a[j])]
    return det

run(solve)
```

### 474. Construct a magic square

The shared constructor handles odd orders, multiples of four and the other even orders separately. For the last group it exchanges columns between four smaller squares.

```python
def solve(s):
    a = magic_square(int(s))
    return lines(a) if a else "NONE"

run(solve)
```

## Unit 08. Data types, algebra and geometry

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [475](#475-fraction-record) · [495](#495-polynomial-product) · [515](#515-compare-fractions) · [535](#535-complex-sum) · [555](#555-space-point-record) · [575](#575-sphere-record).

### 475. Fraction record

```python
from collections import namedtuple
Fraction = namedtuple("Fraction", "p q")

def solve(s):
    obj = Fraction(*ints(s))
    return obj

run(solve)
```

### 476. Mixed number record

```python
from collections import namedtuple
MixedNumber = namedtuple("MixedNumber", "whole numerator denominator")

def solve(s):
    obj = MixedNumber(*ints(s))
    return obj

run(solve)
```

### 477. Point in the plane

```python
from collections import namedtuple
PointInThePlane = namedtuple("PointInThePlane", "x y")

def solve(s):
    obj = PointInThePlane(*nums(s))
    return obj

run(solve)
```

### 478. Point in space

```python
from collections import namedtuple
PointInSpace = namedtuple("PointInSpace", "x y z")

def solve(s):
    obj = PointInSpace(*nums(s))
    return obj

run(solve)
```

### 479. Monomial record

```python
from collections import namedtuple
Monomial = namedtuple("Monomial", "coefficient degree")

def solve(s):
    obj = Monomial(*ints(s))
    return obj

run(solve)
```

### 480. Polynomial record

```python
def solve(s):
    degree, *coeffs = ints(s)
    return [degree, *coeffs]

run(solve)
```

### 481. Date record

```python
from collections import namedtuple
Date = namedtuple("Date", "day month year")

def solve(s):
    obj = Date(*ints(s))
    return obj

run(solve)
```

### 482. Line record

```python
from collections import namedtuple
Line = namedtuple("Line", "a b c")

def solve(s):
    obj = Line(*nums(s))
    return obj

run(solve)
```

### 483. Circle record

```python
from collections import namedtuple
Circle = namedtuple("Circle", "x y radius")

def solve(s):
    obj = Circle(*nums(s))
    return obj

run(solve)
```

### 484. Circle measurements

```python
def solve(s):
    x, y, r = nums(s)
    return [math.pi*r*r, 2*math.pi*r]

run(solve)
```

### 485. Triangle measurements

```python
def solve(s):
    a, b, c = parse_triangle(s)
    return [abs(cross(a, b, c))/2,
            math.dist(a, b) + math.dist(b, c) + math.dist(c, a),
            *[sum(v)/3 for v in zip(a, b, c)]]

run(solve)
```

### 486. Monomial product

```python
def solve(s):
    a, n, b, m = ints(s)
    x, y = (a, n), (b, m)
    a, n = x
    b, m = y
    c, k = a*b, n+m
    return [c, k if c else 0]

run(solve)
```

### 487. Monomial derivative

```python
def solve(s):
    a, n = ints(s)
    k = 1
    if k > n or a == 0:
        return [0, 0]
    return [a * prod(range(n-k+1, n+1)), n-k]

run(solve)
```

### 488. Monomial quotient

```python
def solve(s):
    a, n, b, m = ints(s)
    x, y = (a, n), (b, m)
    a, n = x
    b, m = y
    if b == 0:
        return "UNDEFINED"
    c, k = F(a, b), n-m
    return [c, k if c else 0]

run(solve)
```

### 489. Monomial derivative

```python
def solve(s):
    a, n, k = ints(s)
    if k > n or a == 0:
        return [0, 0]
    return [a * prod(range(n-k+1, n+1)), n-k]

run(solve)
```

### 490. Evaluate a monomial

```python
def solve(s):
    a, n, x = ints(s)
    return a*x**n

run(solve)
```

### 491. Monomial product operator

```python
class Monomial:
    def __init__(self, value):
        self.value = value

    def __mul__(self, other):
        x, y = self.value, other.value
        a, n = x
        b, m = y
        c, k = a*b, n+m
        return [c, k if c else 0]

def solve(s):
    a, n, b, m = ints(s)
    x, y = (a, n), (b, m)
    return Monomial(x) * Monomial(y)

run(solve)
```

### 492. Monomial quotient operator

```python
class Monomial:
    def __init__(self, value):
        self.value = value

    def __truediv__(self, other):
        x, y = self.value, other.value
        a, n = x
        b, m = y
        if b == 0:
            return "UNDEFINED"
        c, k = F(a, b), n-m
        return [c, k if c else 0]

def solve(s):
    a, n, b, m = ints(s)
    x, y = (a, n), (b, m)
    return Monomial(x) / Monomial(y)

run(solve)
```

### 493. Polynomial difference

```python
def solve(s):
    x, y = [nums(row)[1:] for row in s.splitlines()]
    n = max(len(x), len(y))
    a = [0]*(n-len(x)) + x
    b = [0]*(n-len(y)) + y
    p = trim([u - v for u, v in zip(a, b)])
    return [len(p)-1, *p]

run(solve)
```

### 494. Polynomial sum

```python
def solve(s):
    x, y = [nums(row)[1:] for row in s.splitlines()]
    n = max(len(x), len(y))
    a = [0]*(n-len(x)) + x
    b = [0]*(n-len(y)) + y
    p = trim([u + v for u, v in zip(a, b)])
    return [len(p)-1, *p]

run(solve)
```

### 495. Polynomial product

```python
def solve(s):
    x, y = [nums(row)[1:] for row in s.splitlines()]
    p = [0]*(len(x)+len(y)-1)
    for i, a in enumerate(x):
        for j, b in enumerate(y):
            p[i+j] += a*b
    p = trim(p)
    return [len(p)-1, *p]

run(solve)
```

### 496. Polynomial quotient

```python
def solve(s):
    x, y = [nums(row)[1:] for row in s.splitlines()]
    if y == [0]:
        return "UNDEFINED"
    p = poly_div(x, y)[0]
    return [len(p)-1, *p]

run(solve)
```

### 497. Polynomial remainder

```python
def solve(s):
    x, y = [nums(row)[1:] for row in s.splitlines()]
    if y == [0]:
        return "UNDEFINED"
    p = poly_div(x, y)[1]
    return [len(p)-1, *p]

run(solve)
```

### 498. Polynomial derivative

```python
def solve(s):
    p = ints(s)[1:]
    k = 1
    for _ in range(k):
        p = derivative(p)
    return [len(p)-1, *p]

run(solve)
```

### 499. Polynomial derivative

```python
def solve(s):
    row, order = s.splitlines()
    p, k = ints(row)[1:], int(order)
    for _ in range(k):
        p = derivative(p)
    return [len(p)-1, *p]

run(solve)
```

### 500. Polynomial evaluation

```python
def solve(s):
    p, x = s.splitlines()
    return poly_value(ints(p)[1:], int(x))

run(solve)
```

### 501. Polynomial sum operator

```python
class Polynomial:
    def __init__(self, value):
        self.value = value

    def __add__(self, other):
        x, y = self.value, other.value
        n = max(len(x), len(y))
        a = [0]*(n-len(x)) + x
        b = [0]*(n-len(y)) + y
        p = trim([u + v for u, v in zip(a, b)])
        return [len(p)-1, *p]

def solve(s):
    x, y = [nums(row)[1:] for row in s.splitlines()]
    return Polynomial(x) + Polynomial(y)

run(solve)
```

### 502. Polynomial difference operator

```python
class Polynomial:
    def __init__(self, value):
        self.value = value

    def __sub__(self, other):
        x, y = self.value, other.value
        n = max(len(x), len(y))
        a = [0]*(n-len(x)) + x
        b = [0]*(n-len(y)) + y
        p = trim([u - v for u, v in zip(a, b)])
        return [len(p)-1, *p]

def solve(s):
    x, y = [nums(row)[1:] for row in s.splitlines()]
    return Polynomial(x) - Polynomial(y)

run(solve)
```

### 503. Polynomial product operator

```python
class Polynomial:
    def __init__(self, value):
        self.value = value

    def __mul__(self, other):
        x, y = self.value, other.value
        p = [0]*(len(x)+len(y)-1)
        for i, a in enumerate(x):
            for j, b in enumerate(y):
                p[i+j] += a*b
        p = trim(p)
        return [len(p)-1, *p]

def solve(s):
    x, y = [nums(row)[1:] for row in s.splitlines()]
    return Polynomial(x) * Polynomial(y)

run(solve)
```

### 504. Polynomial quotient operator

```python
class Polynomial:
    def __init__(self, value):
        self.value = value

    def __truediv__(self, other):
        x, y = self.value, other.value
        if y == [0]:
            return "UNDEFINED"
        p = poly_div(x, y)[0]
        return [len(p)-1, *p]

def solve(s):
    x, y = [nums(row)[1:] for row in s.splitlines()]
    return Polynomial(x) / Polynomial(y)

run(solve)
```

### 505. Roots on a closed interval

A sign change alone can miss a repeated root. The shared solver removes common factors of the polynomial and its derivative, then counts roots in each interval exactly.

```python
def solve(s):
    row, ends = s.splitlines()
    return real_roots(ints(row)[1:], *ints(ends))

run(solve)
```

### 506. Reduce a fraction

```python
def solve(s):
    return fraction(F(*ints(s)))

run(solve)
```

### 507. Fraction sum

```python
def solve(s):
    p, q, u, v = ints(s)
    x, y = F(p, q), F(u, v)
    return fraction(x + y)

run(solve)
```

### 508. Fraction difference

```python
def solve(s):
    p, q, u, v = ints(s)
    x, y = F(p, q), F(u, v)
    return fraction(x - y)

run(solve)
```

### 509. Fraction product

```python
def solve(s):
    p, q, u, v = ints(s)
    x, y = F(p, q), F(u, v)
    return fraction(x * y)

run(solve)
```

### 510. Fraction quotient

```python
def solve(s):
    p, q, u, v = ints(s)
    x, y = F(p, q), F(u, v)
    if not y:
        return "UNDEFINED"
    return fraction(x / y)

run(solve)
```

### 511. Lowest terms

```python
def solve(s):
    return gcd(*ints(s)) == 1

run(solve)
```

### 512. Common denominator

```python
def solve(s):
    p, q, u, v = ints(s)
    x, y = F(p, q), F(u, v)
    d = lcm(x.denominator, y.denominator)
    return [x*d, y*d, d]

run(solve)
```

### 513. Positive fraction

```python
def solve(s):
    return F(*ints(s)) > 0

run(solve)
```

### 514. Negative fraction

```python
def solve(s):
    return F(*ints(s)) < 0

run(solve)
```

### 515. Compare fractions

```python
def solve(s):
    p, q, u, v = ints(s)
    return comparison(F(p, q), F(u, v))

run(solve)
```

### 516. Fraction sum operator

```python
class Fraction:
    def __init__(self, value):
        self.value = value

    def __add__(self, other):
        x, y = self.value, other.value
        return fraction(x + y)

def solve(s):
    p, q, u, v = ints(s)
    x, y = F(p, q), F(u, v)
    return Fraction(x) + Fraction(y)

run(solve)
```

### 517. Fraction difference operator

```python
class Fraction:
    def __init__(self, value):
        self.value = value

    def __sub__(self, other):
        x, y = self.value, other.value
        return fraction(x - y)

def solve(s):
    p, q, u, v = ints(s)
    x, y = F(p, q), F(u, v)
    return Fraction(x) - Fraction(y)

run(solve)
```

### 518. Fraction product operator

```python
class Fraction:
    def __init__(self, value):
        self.value = value

    def __mul__(self, other):
        x, y = self.value, other.value
        return fraction(x * y)

def solve(s):
    p, q, u, v = ints(s)
    x, y = F(p, q), F(u, v)
    return Fraction(x) * Fraction(y)

run(solve)
```

### 519. Fraction quotient operator

```python
class Fraction:
    def __init__(self, value):
        self.value = value

    def __truediv__(self, other):
        x, y = self.value, other.value
        if not y:
            return "UNDEFINED"
        return fraction(x / y)

def solve(s):
    p, q, u, v = ints(s)
    x, y = F(p, q), F(u, v)
    return Fraction(x) / Fraction(y)

run(solve)
```

### 520. Increment a fraction

Python uses augmented assignment for this operation.

```python
def solve(s):
    x = F(*ints(s))
    x += 1
    return fraction(x)

run(solve)
```

### 521. Decrement a fraction

Python uses augmented assignment for this operation.

```python
def solve(s):
    x = F(*ints(s))
    x -= 1
    return fraction(x)

run(solve)
```

### 522. Mixed number record

```python
from collections import namedtuple
MixedNumber = namedtuple("MixedNumber", "whole p q")

def solve(s):
    obj = MixedNumber(*ints(s))
    return obj

run(solve)
```

### 523. Mixed number record

```python
from collections import namedtuple
MixedNumber = namedtuple("MixedNumber", "whole p q")

def solve(s):
    obj = MixedNumber(*ints(s))
    return obj

run(solve)
```

### 524. Mixed number record

```python
from collections import namedtuple
MixedNumber = namedtuple("MixedNumber", "whole p q")

def solve(s):
    obj = MixedNumber(*ints(s))
    return obj

run(solve)
```

### 525. Normalize a mixed number

```python
def solve(s):
    w, p, q = ints(s)
    z = w + F(p, q)
    w, r = divmod(z.numerator, z.denominator)
    return [w, r, z.denominator]

run(solve)
```

### 526. Mixed number sum

```python
def solve(s):
    (u, a, b), (v, c, d) = map(ints, s.splitlines())
    x, y = u+F(a, b), v+F(c, d)
    z = x + y
    w, r = divmod(z.numerator, z.denominator)
    return [w, r, z.denominator]

run(solve)
```

### 527. Mixed number difference

```python
def solve(s):
    (u, a, b), (v, c, d) = map(ints, s.splitlines())
    x, y = u+F(a, b), v+F(c, d)
    z = x - y
    w, r = divmod(z.numerator, z.denominator)
    return [w, r, z.denominator]

run(solve)
```

### 528. Mixed number product

```python
def solve(s):
    (u, a, b), (v, c, d) = map(ints, s.splitlines())
    x, y = u+F(a, b), v+F(c, d)
    z = x * y
    w, r = divmod(z.numerator, z.denominator)
    return [w, r, z.denominator]

run(solve)
```

### 529. Mixed number quotient

```python
def solve(s):
    (u, a, b), (v, c, d) = map(ints, s.splitlines())
    x, y = u+F(a, b), v+F(c, d)
    if not y:
        return "UNDEFINED"
    z = x / y
    w, r = divmod(z.numerator, z.denominator)
    return [w, r, z.denominator]

run(solve)
```

### 530. Canonical mixed form

```python
def solve(s):
    w, p, q = ints(s)
    return 0 <= p < q and gcd(p, q) == 1

run(solve)
```

### 531. Mixed numbers with a shared denominator

```python
def solve(s):
    (u, a, b), (v, c, d) = map(ints, s.splitlines())
    x, y = u+F(a, b), v+F(c, d)
    den = lcm(x.denominator, y.denominator)
    return lines([z//1, (z%1)*den, den] for z in (x, y))

run(solve)
```

### 532. Complex number record

```python
from collections import namedtuple
ComplexNumber = namedtuple("ComplexNumber", "real imag")

def solve(s):
    obj = ComplexNumber(*nums(s))
    return obj

run(solve)
```

### 533. Complex number record

```python
from collections import namedtuple
ComplexNumber = namedtuple("ComplexNumber", "real imag")

def solve(s):
    obj = ComplexNumber(*nums(s))
    return obj

run(solve)
```

### 534. Complex number record

```python
from collections import namedtuple
ComplexNumber = namedtuple("ComplexNumber", "real imag")

def solve(s):
    obj = ComplexNumber(*nums(s))
    return obj

run(solve)
```

### 535. Complex sum

```python
def solve(s):
    a, b, c, d = nums(s)
    return [a+c, b+d]

run(solve)
```

### 536. Complex difference

```python
def solve(s):
    a, b, c, d = nums(s)
    return [a-c, b-d]

run(solve)
```

### 537. Complex product

```python
def solve(s):
    a, b, c, d = nums(s)
    return [a*c-b*d, a*d+b*c]

run(solve)
```

### 538. Complex quotient

```python
def solve(s):
    a, b, c, d = nums(s)
    den = c*c+d*d
    if den == 0:
        return "UNDEFINED"
    return [(a*c+b*d)/den, (b*c-a*d)/den]

run(solve)
```

### 539. Complex power

```python
def solve(s):
    a, b, n = ints(s)
    u, v = 1, 0
    for _ in range(n):
        u, v = u*a-v*b, u*b+v*a
    return [u, v]

run(solve)
```

### 540. Plane point record

```python
from collections import namedtuple
PlanePoint = namedtuple("PlanePoint", "x y")

def solve(s):
    obj = PlanePoint(*nums(s))
    return obj

run(solve)
```

### 541. Plane point record

```python
from collections import namedtuple
PlanePoint = namedtuple("PlanePoint", "x y")

def solve(s):
    obj = PlanePoint(*nums(s))
    return obj

run(solve)
```

### 542. Plane point record

```python
from collections import namedtuple
PlanePoint = namedtuple("PlanePoint", "x y")

def solve(s):
    obj = PlanePoint(*nums(s))
    return f"({fmt(obj.x)}, {fmt(obj.y)})"

run(solve)
```

### 543. Euclidean distance

```python
def solve(s):
    v = nums(s)
    return math.dist(v[:2], v[2:])

run(solve)
```

### 544. Absolute separation along the x-axis

```python
def solve(s):
    v = nums(s)
    return abs(v[0]-v[2])

run(solve)
```

### 545. Absolute separation along the y-axis

```python
def solve(s):
    v = nums(s)
    return abs(v[1]-v[3])

run(solve)
```

### 546. Reflection in the origin

```python
def solve(s):
    x, y = nums(s)
    return [-x, -y]

run(solve)
```

### 547. Reflection in the x-axis

```python
def solve(s):
    x, y = nums(s)
    return [x, -y]

run(solve)
```

### 548. Reflection in the y-axis

```python
def solve(s):
    x, y = nums(s)
    return [-x, y]

run(solve)
```

### 549. Reflection in the line y=x

```python
def solve(s):
    x, y = nums(s)
    return [y, x]

run(solve)
```

### 550. Reflection in the line y=-x

```python
def solve(s):
    x, y = nums(s)
    return [-y, -x]

run(solve)
```

### 551. Quadrant 1

```python
def solve(s):
    x, y = nums(s)
    return x > 0 and y > 0

run(solve)
```

### 552. Quadrant 2

```python
def solve(s):
    x, y = nums(s)
    return x < 0 and y > 0

run(solve)
```

### 553. Quadrant 3

```python
def solve(s):
    x, y = nums(s)
    return x < 0 and y < 0

run(solve)
```

### 554. Quadrant 4

```python
def solve(s):
    x, y = nums(s)
    return x > 0 and y < 0

run(solve)
```

### 555. Space point record

```python
from collections import namedtuple
SpacePoint = namedtuple("SpacePoint", "x y z")

def solve(s):
    obj = SpacePoint(*nums(s))
    return obj

run(solve)
```

### 556. Space point record

```python
from collections import namedtuple
SpacePoint = namedtuple("SpacePoint", "x y z")

def solve(s):
    obj = SpacePoint(*nums(s))
    return obj

run(solve)
```

### 557. Space point record

```python
from collections import namedtuple
SpacePoint = namedtuple("SpacePoint", "x y z")

def solve(s):
    obj = SpacePoint(*nums(s))
    return f"({fmt(obj.x)}, {fmt(obj.y)}, {fmt(obj.z)})"

run(solve)
```

### 558. Euclidean distance

```python
def solve(s):
    v = nums(s)
    return math.dist(v[:3], v[3:])

run(solve)
```

### 559. Absolute separation along the x-axis

```python
def solve(s):
    v = nums(s)
    return abs(v[0]-v[3])

run(solve)
```

### 560. Absolute separation along the y-axis

```python
def solve(s):
    v = nums(s)
    return abs(v[1]-v[4])

run(solve)
```

### 561. Absolute separation along the z-axis

```python
def solve(s):
    v = nums(s)
    return abs(v[2]-v[5])

run(solve)
```

### 562. Reflection in the origin

```python
def solve(s):
    x, y, z = nums(s)
    return [-x, -y, -z]

run(solve)
```

### 563. Reflection in the xy-plane

```python
def solve(s):
    x, y, z = nums(s)
    return [x, y, -z]

run(solve)
```

### 564. Reflection in the xz-plane

```python
def solve(s):
    x, y, z = nums(s)
    return [x, -y, z]

run(solve)
```

### 565. Reflection in the yz-plane

```python
def solve(s):
    x, y, z = nums(s)
    return [-x, y, z]

run(solve)
```

### 566. Circle record

```python
from collections import namedtuple
Circle = namedtuple("Circle", "x y r")

def solve(s):
    obj = Circle(*nums(s))
    return obj

run(solve)
```

### 567. Circle record

```python
from collections import namedtuple
Circle = namedtuple("Circle", "x y r")

def solve(s):
    obj = Circle(*nums(s))
    return obj

run(solve)
```

### 568. Circle record

```python
from collections import namedtuple
Circle = namedtuple("Circle", "x y r")

def solve(s):
    obj = Circle(*nums(s))
    return f"(({fmt(obj.x)}, {fmt(obj.y)}), {fmt(obj.r)})"

run(solve)
```

### 569. Circumference

```python
def solve(s):
    r = nums(s)[-1]
    return 2*math.pi*r

run(solve)
```

### 570. Disk area

```python
def solve(s):
    r = nums(s)[-1]
    return math.pi*r*r

run(solve)
```

### 571. Two circle boundaries

```python
def solve(s):
    first, second = s.splitlines()
    *a, r = nums(first)
    *b, t = nums(second)
    d2 = sum((x-y)**2 for x, y in zip(a, b))
    if d2 == 0 and r == t:
        return "SAME"
    if d2 > (r+t)**2:
        return "APART"
    if d2 < (r-t)**2:
        return "INSIDE"
    if d2 in ((r-t)**2, (r+t)**2):
        return "TOUCH"
    return "CROSS"

run(solve)
```

### 572. Interior point

```python
def solve(s):
    obj, point = s.splitlines()
    *center, r = nums(obj)
    return sum((x-y)**2 for x, y in zip(center, nums(point))) < r*r

run(solve)
```

### 573. Area covered by two disks

For a partial intersection, subtract the two circular segments shared by the disks.

```python
def solve(s):
    first, second = s.splitlines()
    *a, r = nums(first)
    *b, t = nums(second)
    d2 = sum((x-y)**2 for x, y in zip(a, b))
    total = math.pi*(r*r+t*t)
    if d2 >= (r+t)**2:
        return total
    if d2 <= (r-t)**2:
        return math.pi*max(r, t)**2
    d = sqrt(d2)

    def segment(a, b):
        c = (d2+a*a-b*b)/(2*d*a)
        u = math.acos(max(-1, min(1, c)))
        return float(a*a)*(u-math.sin(u)*math.cos(u))

    return total-segment(r, t)-segment(t, r)

run(solve)
```

### 574. Sphere record

```python
from collections import namedtuple
Sphere = namedtuple("Sphere", "x y z r")

def solve(s):
    obj = Sphere(*nums(s))
    return obj

run(solve)
```

### 575. Sphere record

```python
from collections import namedtuple
Sphere = namedtuple("Sphere", "x y z r")

def solve(s):
    obj = Sphere(*nums(s))
    return obj

run(solve)
```

### 576. Sphere record

```python
from collections import namedtuple
Sphere = namedtuple("Sphere", "x y z r")

def solve(s):
    obj = Sphere(*nums(s))
    return f"(({fmt(obj.x)}, {fmt(obj.y)}, {fmt(obj.z)}), {fmt(obj.r)})"

run(solve)
```

### 577. Surface area

```python
def solve(s):
    r = nums(s)[-1]
    return 4*math.pi*r*r

run(solve)
```

### 578. Volume

```python
def solve(s):
    r = nums(s)[-1]
    return 4*math.pi*r**3/3

run(solve)
```

### 579. Two sphere surfaces

```python
def solve(s):
    first, second = s.splitlines()
    *a, r = nums(first)
    *b, t = nums(second)
    d2 = sum((x-y)**2 for x, y in zip(a, b))
    if d2 == 0 and r == t:
        return "SAME"
    if d2 > (r+t)**2:
        return "APART"
    if d2 < (r-t)**2:
        return "INSIDE"
    if d2 in ((r-t)**2, (r+t)**2):
        return "TOUCH"
    return "CROSS"

run(solve)
```

### 580. Interior point

```python
def solve(s):
    obj, point = s.splitlines()
    *center, r = nums(obj)
    return sum((x-y)**2 for x, y in zip(center, nums(point))) < r*r

run(solve)
```

### 581. Triangle record

```python
from collections import namedtuple
Triangle = namedtuple("Triangle", "x1 y1 x2 y2 x3 y3")

def solve(s):
    obj = Triangle(*nums(s))
    return obj

run(solve)
```

### 582. Triangle record

```python
from collections import namedtuple
Triangle = namedtuple("Triangle", "x1 y1 x2 y2 x3 y3")

def solve(s):
    obj = Triangle(*nums(s))
    return obj

run(solve)
```

### 583. Triangle record

```python
from collections import namedtuple
Triangle = namedtuple("Triangle", "x1 y1 x2 y2 x3 y3")

def solve(s):
    obj = Triangle(*nums(s))
    return f"(({fmt(obj.x1)}, {fmt(obj.y1)}), ({fmt(obj.x2)}, {fmt(obj.y2)}), ({fmt(obj.x3)}, {fmt(obj.y3)}))"

run(solve)
```

### 584. Valid triangle

```python
def solve(s):
    return cross(*parse_triangle(s)) != 0

run(solve)
```

### 585. Triangle perimeter

```python
def solve(s):
    a, b, c = parse_triangle(s)
    return math.dist(a, b) + math.dist(b, c) + math.dist(c, a)

run(solve)
```

### 586. Triangle area

```python
def solve(s):
    a, b, c = parse_triangle(s)
    return abs(cross(a, b, c))/2

run(solve)
```

### 587. Triangle centroid

```python
def solve(s):
    a, b, c = parse_triangle(s)
    return [sum(v)/3 for v in zip(a, b, c)]

run(solve)
```

### 588. Triangle vertex with the greatest x-coordinate

```python
def solve(s):
    a, b, c = parse_triangle(s)
    return max((a, b, c), key=lambda p: p[0])

run(solve)
```

### 589. Triangle vertex with the least y-coordinate

```python
def solve(s):
    a, b, c = parse_triangle(s)
    return min((a, b, c), key=lambda p: p[1])

run(solve)
```

### 590. Distance to vertices

```python
def solve(s):
    t, point = s.splitlines()
    a, b, c = parse_triangle(t)
    p = nums(point)
    return sum(math.dist(p, x) for x in (a, b, c))

run(solve)
```

### 591. Point in a triangle

```python
def solve(s):
    t, point = s.splitlines()
    a, b, c = parse_triangle(t)
    p = nums(point)
    z = [cross(a,b,p), cross(b,c,p), cross(c,a,p)]
    return min(z) >= 0 or max(z) <= 0

run(solve)
```

### 592. Triangle by coordinates

```python
def solve(s):
    a, b, c = parse_triangle(s)
    return triangle_kind([math.dist(a,b), math.dist(b,c), math.dist(c,a)])

run(solve)
```

## Unit 09. Calendar and structured records

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [593](#593-date-record) · [612](#612-player-details).

### 593. Date record

```python
from collections import namedtuple
Date = namedtuple("Date", "day month year")

def solve(s):
    obj = Date(*ints(s))
    return obj

run(solve)
```

### 594. Date record

```python
from collections import namedtuple
Date = namedtuple("Date", "day month year")

def solve(s):
    obj = Date(*ints(s))
    return obj

run(solve)
```

### 595. Format a date

```python
def solve(s):
    d = read_date(s)
    return f"{d.day:02}/{d.month:02}/{d.year:04}"

run(solve)
```

### 596. Leap year

```python
def solve(s):
    return calendar.isleap(int(s))

run(solve)
```

### 597. Day of year

```python
def solve(s):
    return read_date(s).timetuple().tm_yday

run(solve)
```

### 598. Absolute day number

```python
def solve(s):
    return read_date(s).toordinal()

run(solve)
```

### 599. Date within a year

```python
def solve(s):
    y, k = ints(s)
    return dmy(date(y, 1, 1) + timedelta(days=k-1))

run(solve)
```

### 600. Date from absolute day number

```python
def solve(s):
    return dmy(date.fromordinal(int(s)))

run(solve)
```

### 601. Next day

```python
def solve(s):
    return dmy(read_date(s) + timedelta(days=1))

run(solve)
```

### 602. Previous day

```python
def solve(s):
    return dmy(read_date(s) + timedelta(days=-1))

run(solve)
```

### 603. Offset after a date

```python
def solve(s):
    d, k = s.splitlines()
    return dmy(read_date(d) + timedelta(days=int(k)))

run(solve)
```

### 604. Offset before a date

```python
def solve(s):
    d, k = s.splitlines()
    return dmy(read_date(d) - timedelta(days=int(k)))

run(solve)
```

### 605. Elapsed days

```python
def solve(s):
    x, y = map(read_date, s.splitlines())
    return abs((x-y).days)

run(solve)
```

### 606. Compare dates

```python
def solve(s):
    x, y = map(read_date, s.splitlines())
    return comparison(x, y)

run(solve)
```

### D01. Day of the week

This is the Gregorian form of Zeller’s congruence. January and February belong to the preceding year in this formula.

```python
def solve(s):
    d, m, y = ints(s)
    if m < 3:
        m += 12
        y -= 1
    h = (d + 13*(m+1)//5 + y + y//4 - y//100 + y//400) % 7
    return "SAT SUN MON TUE WED THU FRI".split()[h]

run(solve)
```

### 607. Province details

```python
from collections import namedtuple
Province = namedtuple("Province", "code name area")

def solve(s):
    parts = s.split(";")
    obj = Province(int(parts[0]), parts[1], F(parts[2]))
    return ";".join([fmt(obj.code), obj.name, fmt(obj.area)])

run(solve)
```

### 608. Milk carton details

```python
from collections import namedtuple
Milkcarton = namedtuple("Milkcarton", "brand weight expiry")

def solve(s):
    parts = s.split(";")
    obj = Milkcarton(parts[0], F(parts[1]), read_date(parts[2]))
    return ";".join([obj.brand, fmt(obj.weight), fmt(dmy(obj.expiry))])

run(solve)
```

### 609. Movie ticket details

```python
from collections import namedtuple
Movieticket = namedtuple("Movieticket", "film price time day")

def solve(s):
    parts = s.split(";")
    obj = Movieticket(parts[0], int(parts[1]), tuple(map(int, parts[2].split(":"))), read_date(parts[3]))
    return ";".join([obj.film, fmt(obj.price), f"{obj.time[0]:02}:{obj.time[1]:02}", fmt(dmy(obj.day))])

run(solve)
```

### 610. Stock item details

```python
from collections import namedtuple
Stockitem = namedtuple("Stockitem", "name price stock")

def solve(s):
    parts = s.split(";")
    obj = Stockitem(parts[0], int(parts[1]), int(parts[2]))
    return ";".join([obj.name, fmt(obj.price), fmt(obj.stock)])

run(solve)
```

### 611. Flight details

```python
from collections import namedtuple
Flight = namedtuple("Flight", "code day time origin destination")

def solve(s):
    parts = s.split(";")
    obj = Flight(parts[0], read_date(parts[1]), tuple(map(int, parts[2].split(":"))), parts[3], parts[4])
    return ";".join([obj.code, fmt(dmy(obj.day)), f"{obj.time[0]:02}:{obj.time[1]:02}", obj.origin, obj.destination])

run(solve)
```

### 612. Player details

```python
from collections import namedtuple
Player = namedtuple("Player", "code name birth")

def solve(s):
    parts = s.split(";")
    obj = Player(parts[0], parts[1], read_date(parts[2]))
    return ";".join([obj.code, obj.name, fmt(dmy(obj.birth))])

run(solve)
```

### 613. Team roster

```python
from collections import namedtuple
Player = namedtuple("Player", "code name birth")

def parse(s):
    parts = s.split(";")
    obj = Player(parts[0], parts[1], read_date(parts[2]))
    return ";".join([obj.code, obj.name, fmt(dmy(obj.birth))])

def solve(s):
    head, *rows = s.splitlines()
    count = int(head.split(";")[-1])
    assert len(rows) == count
    roster = [parse(row) for row in rows]
    return lines([head, *roster])

run(solve)
```

### 614. Employee details

```python
from collections import namedtuple
Employee = namedtuple("Employee", "code name salary")

def solve(s):
    parts = s.split(";")
    obj = Employee(parts[0], parts[1], F(parts[2]))
    return ";".join([obj.code, obj.name, fmt(obj.salary)])

run(solve)
```

### 615. Applicant details

```python
from collections import namedtuple
Applicant = namedtuple("Applicant", "code name math physics chemistry total")

def solve(s):
    parts = s.split(";")
    obj = Applicant(parts[0], parts[1], F(parts[2]), F(parts[3]), F(parts[4]), sum(map(F, parts[-3:])))
    return ";".join([obj.code, obj.name, fmt(obj.math), fmt(obj.physics), fmt(obj.chemistry), fmt(obj.total)])

run(solve)
```

### 616. Thesis details

```python
from collections import namedtuple
Thesis = namedtuple("Thesis", "code title student supervisor year")

def solve(s):
    parts = s.split(";")
    obj = Thesis(parts[0], parts[1], parts[2], parts[3], int(parts[4]))
    return ";".join([obj.code, obj.title, obj.student, obj.supervisor, fmt(obj.year)])

run(solve)
```

### 617. Student details

```python
from collections import namedtuple
Student = namedtuple("Student", "name math literature average")

def solve(s):
    parts = s.split(";")
    obj = Student(parts[0], int(parts[1]), int(parts[2]), F(int(parts[1])+int(parts[2]), 2))
    return ";".join([obj.name, fmt(obj.math), fmt(obj.literature), fmt(obj.average)])

run(solve)
```

### 618. Class roster

```python
from collections import namedtuple
Student = namedtuple("Student", "name math literature average")

def parse(s):
    parts = s.split(";")
    obj = Student(parts[0], int(parts[1]), int(parts[2]), F(int(parts[1])+int(parts[2]), 2))
    return ";".join([obj.name, fmt(obj.math), fmt(obj.literature), fmt(obj.average)])

def solve(s):
    head, *rows = s.splitlines()
    count = int(head.split(";")[-1])
    assert len(rows) == count
    roster = [parse(row) for row in rows]
    return lines([head, *roster])

run(solve)
```

### 619. Savings account details

```python
from collections import namedtuple
Savingsaccount = namedtuple("Savingsaccount", "code kind customer identity opened deposit")

def solve(s):
    parts = s.split(";")
    obj = Savingsaccount(parts[0], parts[1], parts[2], int(parts[3]), read_date(parts[4]), F(parts[5]))
    return ";".join([obj.code, obj.kind, obj.customer, fmt(obj.identity), fmt(dmy(obj.opened)), fmt(obj.deposit)])

run(solve)
```

### 620. Agency details

```python
from collections import namedtuple
Agency = namedtuple("Agency", "code name phone joined address email")

def solve(s):
    parts = s.split(";")
    obj = Agency(parts[0], parts[1], int(parts[2]), read_date(parts[3]), parts[4], parts[5])
    return ";".join([obj.code, obj.name, fmt(obj.phone), fmt(dmy(obj.joined)), obj.address, obj.email])

run(solve)
```

## Unit 10. Recursion, trees and search

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [702](#702-first-integers) · [722](#722-sum-all-entries) · [742](#742-even-powers) · [762](#762-recursive-odd-digits-only).

### 702. First integers

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (k)

    return total(n)

run(solve)
```

### 703. Recursive factorial

```python
def solve(s):
    def fact(n):
        return 1 if n == 0 else n*fact(n-1)
    return fact(int(s))

run(solve)
```

### 704. Sum even entries

```python
def solve(s):
    a = vector(s)
    def visit(i):
        if i == len(a):
            return 0
        x = a[i]
        rest = visit(i+1)
        return x+rest if x % 2 == 0 else rest
    return visit(0)

run(solve)
```

### 705. Count positive entries

```python
def solve(s):
    a = vector(s, F)
    def visit(i):
        if i == len(a):
            return 0
        x = a[i]
        rest = visit(i+1)
        return (x > 0) + rest
    return visit(0)

run(solve)
```

### 706. Recursive cube root

```python
def solve(s):
    def cube_root(x):
        if x < 0:
            return -cube_root(-x)
        if x == 0:
            return 0
        if x > 8:
            return 2*cube_root(x/8)
        return math.exp(math.log(x)/3)
    return cube_root(float(s))

run(solve)
```

### 707. Fibonacci number

```python
def solve(s):
    @lru_cache(None)
    def fib(k):
        return k if k < 2 else fib(k-1) + fib(k-2)
    return fib(int(s))

run(solve)
```

### 708. Doubly linked integers

```python
def solve(s):
    head = tail = None
    for x in vector(s):
        node = Node(x)
        node.prev = tail
        if tail:
            tail.next = node
        else:
            head = node
        tail = node
    back = []
    while tail:
        back.append(tail.value)
        tail = tail.prev
    return lines([list(traverse(head)), back])

run(solve)
```

### 709. Integer binary tree

```python
def solve(s):
    tokens = iter(s.split())

    def read():
        token = next(tokens)
        if token == ".":
            return None
        return (int(token), read(), read())

    def walk(node):
        if node:
            x, left, right = node
            yield from walk(left)
            yield x
            yield from walk(right)

    return list(walk(read()))

run(solve)
```

### 710. Factorial denominators

```python
def solve(s):
    x, n = ints(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (x**k / factorial(k))

    return total(n)

run(solve)
```

### 711. Leaves in a fraction tree

```python
def solve(s):
    def insert(t, x):
        if t is None:
            return [x, None, None]
        if x != t[0]:
            side = 1 if x < t[0] else 2
            t[side] = insert(t[side], x)
        return t

    def leaves(t):
        if t is None:
            return 0
        if t[1] is None and t[2] is None:
            return 1
        return leaves(t[1])+leaves(t[2])

    tree = None
    for row in s.splitlines()[1:]:
        tree = insert(tree, F(*ints(row)))
    return leaves(tree)

run(solve)
```

### 712. Coupled sequences

```python
def solve(s):
    @lru_cache(None)
    def x(k):
        return 1 if k == 0 else x(k-1) + y(k-1)

    @lru_cache(None)
    def y(k):
        return 0 if k == 0 else 3*x(k-1) + 2*y(k-1)

    n = int(s)
    return [x(n), y(n)]

run(solve)
```

### 713. Squared weights

```python
def solve(s):
    @lru_cache(None)
    def x(k):
        if k == 0:
            return 1
        return sum((k-i)**2*x(i) for i in range(k))
    return x(int(s))

run(solve)
```

### 714. Tower of Hanoi

```python
def solve(s):
    def move(k, a, b, spare):
        if k:
            yield from move(k-1, a, spare, b)
            yield a, b
            yield from move(k-1, spare, b, a)
    return lines(move(int(s), 1, 3, 2))

run(solve)
```

### 715. All permutations

```python
def solve(s):
    def visit(prefix, left):
        if not left:
            yield prefix
        for j, x in enumerate(left):
            yield from visit(prefix+[x], left[:j]+left[j+1:])
    return lines(visit([], list(range(1, int(s)+1))))

run(solve)
```

### 716. Eight queens

```python
def solve(s):
    def search(cols):
        row = len(cols)
        if row == 8:
            return cols
        for col in range(1, 9):
            if all(col != x and abs(col-x) != row-i for i, x in enumerate(cols)):
                ans = search(cols+[col])
                if ans:
                    return ans
        return None
    return search([int(s)]) or "NONE"

run(solve)
```

### 717. Knight’s tour

Visit the most constrained available square first. If it leads to a dead end, undo the move and try the next choice.

```python
def solve(s):
    board = [[0]*8 for _ in range(8)]
    moves = [(i, j) for i in (-2, -1, 1, 2) for j in (-2, -1, 1, 2)
             if abs(i)+abs(j) == 3]

    def choices(r, c):
        return [(r+i, c+j) for i, j in moves
                if 0 <= r+i < 8 and 0 <= c+j < 8 and not board[r+i][c+j]]

    def tour(r, c, k):
        board[r][c] = k
        if k == 64:
            return True
        for x, y in sorted(choices(r, c), key=lambda p: len(choices(*p))):
            if tour(x, y, k+1):
                return True
        board[r][c] = 0
        return False

    r, c = ints(s)
    tour(r-1, c-1, 1)
    return lines(board)

run(solve)
```

### 718. Print the array in input order

```python
def solve(s):
    a = vector(s)
    def visit(i):
        if i == len(a):
            return []
        x = a[i]
        rest = visit(i+1)
        return [x]+rest
    return visit(0)

run(solve)
```

### 719. Print the array in reverse

```python
def solve(s):
    a = vector(s)
    def visit(i):
        if i == len(a):
            return []
        x = a[i]
        rest = visit(i+1)
        return rest+[x]
    return visit(0)

run(solve)
```

### 720. Count positive entries

```python
def solve(s):
    a = vector(s, F)
    def visit(i):
        if i == len(a):
            return 0
        x = a[i]
        rest = visit(i+1)
        return (x > 0) + rest
    return visit(0)

run(solve)
```

### 721. Recursive distinct count

```python
def solve(s):
    a = vector(s)
    def values(i):
        if i == len(a):
            return set()
        return {a[i]} | values(i+1)
    return len(values(0))

run(solve)
```

### 722. Sum all entries

```python
def solve(s):
    a = vector(s, F)
    def visit(i):
        if i == len(a):
            return 0
        x = a[i]
        rest = visit(i+1)
        return x + rest
    return visit(0)

run(solve)
```

### 723. Sum positive entries

```python
def solve(s):
    a = vector(s, F)
    def visit(i):
        if i == len(a):
            return 0
        x = a[i]
        rest = visit(i+1)
        return x+rest if x > 0 else rest
    return visit(0)

run(solve)
```

### 724. Multiply entries greater than their predecessor

```python
def solve(s):
    a = vector(s, F)
    def visit(i):
        if i == len(a):
            return 1
        x = a[i]
        rest = visit(i+1)
        return x*rest if i > 0 and x > a[i-1] else rest
    return visit(0)

run(solve)
```

### 725. Test whether all entries are negative

```python
def solve(s):
    a = vector(s, F)
    def visit(i):
        if i == len(a):
            return True
        x = a[i]
        rest = visit(i+1)
        return x < 0 and rest
    return visit(0)

run(solve)
```

### 726. Find the largest value

```python
def solve(s):
    a = vector(s, F)
    def visit(i):
        if i == len(a):
            return -math.inf
        x = a[i]
        rest = visit(i+1)
        return max(x, rest)
    return visit(0)

run(solve)
```

### 727. Recursive maximum position

```python
def solve(s):
    a = vector(s, F)
    def best(i):
        if i == len(a)-1:
            return i
        j = best(i+1)
        return i if a[i] >= a[j] else j
    return best(0)+1

run(solve)
```

### 728. Recursive decimal sort

```python
def solve(s):
    a = vector(s, F)
    def order(b):
        if len(b) < 2:
            return b
        best = min(b)
        b.remove(best)
        return [best]+order(b)
    return order(a)

run(solve)
```

### 729. Recursive even sort

```python
def solve(s):
    a = vector(s)
    def order(b):
        if len(b) < 2:
            return b
        best = min(b)
        b.remove(best)
        return [best]+order(b)
    return permute_slots(a, lambda x: x % 2 == 0, order)

run(solve)
```

### 730. First integers

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (k)

    return total(n)

run(solve)
```

### 731. Squares

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (k**2)

    return total(n)

run(solve)
```

### 732. Harmonic sum

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (1 / k)

    return total(n)

run(solve)
```

### 733. Even denominators

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (1 / (2*k))

    return total(n)

run(solve)
```

### 734. Odd denominators

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 0:
            return 0
        return total(k-1) + (1 / (2*k+1))

    return total(n)

run(solve)
```

### 735. Consecutive factors

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (1 / (k*(k+1)))

    return total(n)

run(solve)
```

### 736. Consecutive ratios

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (k / (k+1))

    return total(n)

run(solve)
```

### 737. Odd over even

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 0:
            return 0
        return total(k-1) + ((2*k+1) / (2*k+2))

    return total(n)

run(solve)
```

### 738. Recursive factorial

```python
def solve(s):
    def fact(n):
        return 1 if n == 0 else n*fact(n-1)
    return fact(int(s))

run(solve)
```

### 739. Recursive power

```python
def solve(s):
    x, n = ints(s)
    def power(k):
        if k == 0:
            return 1
        half = power(k//2)
        return half*half*(x if k % 2 else 1)
    return power(n)

run(solve)
```

### 740. Sum of factorials

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (factorial(k))

    return total(n)

run(solve)
```

### 741. Powers of x

```python
def solve(s):
    x, n = ints(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (x**k)

    return total(n)

run(solve)
```

### 742. Even powers

```python
def solve(s):
    x, n = ints(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (x**(2*k))

    return total(n)

run(solve)
```

### 743. Odd powers

```python
def solve(s):
    x, n = ints(s)

    def total(k):
        if k < 0:
            return 0
        return total(k-1) + (x**(2*k+1))

    return total(n)

run(solve)
```

### 744. Reciprocal triangular numbers

```python
def solve(s):
    n = int(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (2 / (k*(k+1)))

    return total(n)

run(solve)
```

### 745. Factorial denominators

```python
def solve(s):
    x, n = ints(s)

    def total(k):
        if k < 1:
            return 0
        return total(k-1) + (x**k / factorial(k))

    return total(n)

run(solve)
```

### 746. Even factorial denominators

```python
def solve(s):
    x, n = ints(s)

    def total(k):
        if k < 0:
            return 0
        return total(k-1) + (x**(2*k) / factorial(2*k))

    return total(n)

run(solve)
```

### 747. Recursive odd divisor

```python
def solve(s):
    def odd(n):
        return n if n % 2 else odd(n//2)
    return odd(int(s))

run(solve)
```

### 748. Repeated twos

```python
def solve(s):
    n = int(s)

    def value(k):
        if k < 1:
            return 0
        z = value(k-1)
        return (2 + z) ** (1 / (2))

    return value(n)

run(solve)
```

### 749. Increasing outer terms

```python
def solve(s):
    n = int(s)

    def value(k):
        if k < 1:
            return 0
        z = value(k-1)
        return (k + z) ** (1 / (2))

    return value(n)

run(solve)
```

### 750. Decreasing outer terms

```python
def solve(s):
    n = int(s)

    def value(k):
        if k < 1:
            return 0
        z = value(k-1)
        return (n-k+1 + z) ** (1 / (2))

    return value(n)

run(solve)
```

### 751. Continued fraction

```python
def solve(s):
    n = int(s)

    def value(k):
        if k < 1:
            return 1
        z = value(k-1)
        return 1 / (1 + z)

    return value(n)

run(solve)
```

### 752. Recursive digit count

```python
def solve(s):
    def f(n):
        if n == 0:
            return 0
        d = n % 10
        return 1 + f(n//10)
    return f(int(s))

run(solve)
```

### 753. Recursive digit sum

```python
def solve(s):
    def f(n):
        if n == 0:
            return 0
        d = n % 10
        return d + f(n//10)
    return f(int(s))

run(solve)
```

### 754. Recursive digit product

```python
def solve(s):
    def f(n):
        if n == 0:
            return 1
        d = n % 10
        return d * f(n//10)
    return f(int(s))

run(solve)
```

### 755. Recursive odd digit count

```python
def solve(s):
    def f(n):
        if n == 0:
            return 0
        d = n % 10
        return d % 2 + f(n//10)
    return f(int(s))

run(solve)
```

### 756. Recursive even digit sum

```python
def solve(s):
    def f(n):
        if n == 0:
            return 0
        d = n % 10
        return (d if d % 2 == 0 else 0) + f(n//10)
    return f(int(s))

run(solve)
```

### 757. Recursive odd digit product

```python
def solve(s):
    def f(n):
        if n == 0:
            return 1
        d = n % 10
        return (d if d % 2 else 1) * f(n//10)
    return f(int(s))

run(solve)
```

### 758. Recursive leading digit

```python
def solve(s):
    def f(n):
        return n if n < 10 else f(n//10)
    return f(int(s))

run(solve)
```

### 759. Recursive reversed number

```python
def solve(s):
    def f(n, acc):
        return acc if not n else f(n//10, 10*acc+n%10)
    return f(int(s), 0)

run(solve)
```

### 760. Recursive largest digit

```python
def solve(s):
    def f(n):
        if n == 0:
            return 0
        d = n % 10
        return max(d, f(n//10))
    return f(int(s))

run(solve)
```

### 761. Recursive largest digit

```python
def solve(s):
    def f(t):
        return int(t) if len(t) == 1 else max(int(t[0]), f(t[1:]))
    return f(s)

run(solve)
```

### 762. Recursive odd digits only

```python
def solve(s):
    def f(n):
        if n == 0:
            return True
        d = n % 10
        return bool(d % 2) and f(n//10)
    return f(int(s))

run(solve)
```

### 763. Recursive odd digits only

```python
def solve(s):
    def f(t):
        return not t or (int(t[0]) % 2 == 1 and f(t[1:]))
    return f(s)

run(solve)
```

### 764. Recursive odd digits only

```python
def solve(s):
    def f(t):
        if len(t) == 1:
            return int(t) % 2 == 1
        k = len(t)//2
        return f(t[:k]) and f(t[k:])
    return f(s)

run(solve)
```

### 765. Sum an integer array

```python
def solve(s):
    a = vector(s)
    def visit(i):
        if i == len(a):
            return 0
        x = a[i]
        rest = visit(i+1)
        return x+rest
    return visit(0)

run(solve)
```

### 766. Recursive matrix sum

```python
def solve(s):
    a = grid(s)
    v = flat(a)
    def total(l, r):
        if r-l == 1:
            return v[l]
        mid = (l+r)//2
        return total(l, mid)+total(mid, r)
    return total(0, len(v))

run(solve)
```

## Unit 11. References and memory in Python

[Contents](#contents) · [Shared setup](#shared-setup)

### P01. Initialize a reference

```python
def solve(s):
    x, y = ints(s)
    a = [x]
    b = a
    b[0] = y
    return a[0]

run(solve)
```

### P02. Mutation through a parameter

```python
def solve(s):
    def swap(cells):
        cells[0], cells[1] = cells[1], cells[0]
    a = ints(s)
    swap(a)
    return a

run(solve)
```

### P03. Dereference a position

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)
    d = int(arg)
    return a[d]

run(solve)
```

### P04. Storage for pointers

Using an explicit width makes the answer independent of the host interpreter.

```python
def solve(s):
    bits, n = ints(s)
    return n*(bits//8)

run(solve)
```

### P05. Access an array by reference

```python
def solve(s):
    a = vector(s)
    def read_values(ref):
        return [ref[i] for i in range(len(ref))]
    return read_values(a)

run(solve)
```

### P06. Edit one array slot

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = vector(data)

    op, pos, *value = arg.split()
    i = int(pos)-1
    if op == "INS":
        a.insert(i, int(value[0]))
    elif op == "DEL":
        del a[i]
    else:
        a[i] += int(value[0]) * (1 if op == "ADD" else -1)
    return a

run(solve)
```

### P07. Distinct permutations

```python
def solve(s):
    a = vector(s)
    return lines(sorted(set(it.permutations(a))))

run(solve)
```

### P08. Shared array update

```python
def solve(s):
    a = vector(s)
    b = a
    i, j = b.index(min(b)), b.index(max(b))
    b[i], b[j] = b[j], b[i]
    return a

run(solve)
```

### P09. Rebind a reference

```python
def solve(s):
    def replace(box, y):
        box[0] = [y]
    x, y = ints(s)
    old = [x]
    box = [old]
    replace(box, y)
    return [old[0], box[0][0]]

run(solve)
```

### P10. Generic value

```python
def solve(s):
    tag, data = s.splitlines()
    return {"I": int, "R": F, "T": str}[tag](data)

run(solve)
```

### P11. Matrix references

```python
def solve(s):
    a = grid(s)
    def read_row(row):
        return list(row)
    return lines(read_row(row) for row in a)

run(solve)
```

### P12. Insert or remove a matrix line

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    a = grid(data)

    op, axis, pos, *values = arg.split()
    b = columns(a) if axis == "C" else a
    k = int(pos)-1
    if op == "INS":
        b.insert(k, list(map(int, values)))
    else:
        del b[k]
    return lines(columns(b) if axis == "C" else b)

run(solve)
```

## Unit 12. Singly linked lists

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [778](#778-linked-integers) · [797](#797-applicant-list).

### 778. Linked integers

```python
def solve(s):
    head = chain(vector(s))
    return list(traverse(head))

run(solve)
```

### 779. List of fractions

```python
def solve(s):
    rows = s.splitlines()[1:]
    head = chain([fraction(F(*ints(t))) for t in rows])
    return lines(traverse(head))

run(solve)
```

### 780. List of complex numbers

```python
def solve(s):
    rows = s.splitlines()[1:]
    head = chain([nums(t) for t in rows])
    return lines(traverse(head))

run(solve)
```

### 781. Initialize a list

```python
def solve(s):
    head = None
    initial = 0
    for x in vector(s):
        head = Node(x, head)
    return lines([initial, list(traverse(head))])

run(solve)
```

### 782. Generic node

```python
def solve(s):
    node = Node(s)
    return lines([node.value, "NULL" if node.next is None else "LINK"])

run(solve)
```

### 783. Fraction node

```python
def solve(s):
    node = Node(fraction(F(*ints(s))))
    return lines([node.value, "NULL" if node.next is None else "LINK"])

run(solve)
```

### L01. Insert at the front

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    head = chain(vector(data))
    x = int(arg)
    head = Node(x, head)
    return list(traverse(head))

run(solve)
```

### 784. Traverse the list

```python
def solve(s):
    head = chain(vector(s))
    return list(traverse(head))

run(solve)
```

### 785. List of fractions

```python
def solve(s):
    rows = s.splitlines()[1:]
    head = chain([fraction(F(*ints(t))) for t in rows])
    return lines(traverse(head))

run(solve)
```

### 786. Read a linked list

```python
def solve(s):
    head = chain(vector(s))
    return list(traverse(head))

run(solve)
```

### 787. List and total

```python
def solve(s):
    head = chain(vector(s))
    return lines([list(traverse(head)), sum(traverse(head))])

run(solve)
```

### 788. Empty list

```python
def solve(s):
    return chain(vector(s)) is None

run(solve)
```

### 789. Insert at the end

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    head = chain(vector(data))
    x = int(arg)
    dummy = Node(None, head)
    p = dummy
    while p.next:
        p = p.next
    p.next = Node(x)
    head = dummy.next
    return list(traverse(head))

run(solve)
```

### 790. Insert after a node

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    head = chain(vector(data))
    k, x = ints(arg)
    dummy = Node(None, head)
    p = dummy
    for _ in range(k):
        p = p.next
    p.next = Node(x, p.next)
    head = dummy.next
    return list(traverse(head))

run(solve)
```

### 791. Insert before a node

```python
def solve(s):
    data, arg = s.rsplit("\n", 1)
    head = chain(vector(data))
    k, x = ints(arg)
    dummy = Node(None, head)
    p = dummy
    for _ in range(k-1):
        p = p.next
    p.next = Node(x, p.next)
    head = dummy.next
    return list(traverse(head))

run(solve)
```

### 792. Remove the head

```python
def solve(s):
    head = chain(vector(s))
    if head is None:
        return lines(["NONE", "EMPTY"])
    return lines([head.value, list(traverse(head.next))])

run(solve)
```

### 793. Linked integers

```python
def solve(s):
    head = chain(vector(s))
    return list(traverse(head))

run(solve)
```

### 794. Linked decimals

```python
def solve(s):
    head = chain(vector(s, F))
    return list(traverse(head))

run(solve)
```

### 795. List of plane points

```python
def solve(s):
    rows = s.splitlines()[1:]
    head = chain([nums(t) for t in rows])
    return lines(traverse(head))

run(solve)
```

### 796. Student list

```python
def solve(s):
    head = chain([tuple(row.split(";")) for row in s.splitlines()[1:]])
    return lines(";".join(rec) for rec in traverse(head))

run(solve)
```

### 797. Applicant list

```python
def solve(s):
    head = chain([tuple(row.split(";")) for row in s.splitlines()[1:]])
    return lines(";".join(rec) for rec in traverse(head))

run(solve)
```

### 798. Room list

```python
def solve(s):
    head = chain([tuple(row.split(";")) for row in s.splitlines()[1:]])
    return lines(";".join(rec) for rec in traverse(head))

run(solve)
```

### 799. Complex node

```python
def solve(s):
    node = Node(nums(s))
    return lines([node.value, "NULL" if node.next is None else "LINK"])

run(solve)
```

### 800. Integer node

```python
def solve(s):
    node = Node(int(s))
    return lines([node.value, "NULL" if node.next is None else "LINK"])

run(solve)
```

### 801. Decimal node

```python
def solve(s):
    node = Node(F(s))
    return lines([node.value, "NULL" if node.next is None else "LINK"])

run(solve)
```

### 802. Point node

```python
def solve(s):
    node = Node(nums(s))
    return lines([node.value, "NULL" if node.next is None else "LINK"])

run(solve)
```

### 803. Student node

```python
def solve(s):
    node = Node(tuple(s.split(";")))
    return lines([";".join(node.value), "NULL"])

run(solve)
```

### 804. Applicant node

```python
def solve(s):
    node = Node(tuple(s.split(";")))
    return lines([";".join(node.value), "NULL"])

run(solve)
```

### 805. Room node

```python
def solve(s):
    node = Node(tuple(s.split(";")))
    return lines([";".join(node.value), "NULL"])

run(solve)
```

### 806. Circle node

```python
def solve(s):
    node = Node(nums(s))
    return lines([node.value, "NULL" if node.next is None else "LINK"])

run(solve)
```

## Unit 13. String functions

[Contents](#contents) · [Shared setup](#shared-setup)

### S01. STRLEN

```python
def solve(s):
    n = 0
    for _ in s:
        n += 1
    return n

run(solve)
```

### S02. STRCPY

```python
def solve(s):
    return "".join(ch for ch in s)

run(solve)
```

### S03. STRCMP

```python
def solve(s):
    a, b = s.splitlines()
    return comparison(a, b)

run(solve)
```

### S04. STRICMP

```python
def solve(s):
    a, b = s.splitlines()
    return comparison(a.lower(), b.lower())

run(solve)
```

### S05. STRCAT

```python
def solve(s):
    a, b = s.splitlines()
    return a+b

run(solve)
```

### S06. STRLWR

```python
def solve(s):
    return "".join(chr(ord(c)+32) if "A" <= c <= "Z" else c for c in s)

run(solve)
```

### S07. STRUPR

```python
def solve(s):
    return "".join(chr(ord(c)-32) if "a" <= c <= "z" else c for c in s)

run(solve)
```

### S08. SUBSTR

```python
def solve(s):
    t, args = s.splitlines()
    p, k = ints(args)
    return t[p-1:p-1+k] or "EMPTY"

run(solve)
```

### S09. STRSTR

```python
def solve(s):
    t, p = s.splitlines()
    for i in range(len(t)-len(p)+1):
        if t[i:i+len(p)] == p:
            return i+1
    return -1

run(solve)
```

### S10. STRREV

```python
def solve(s):
    return s[::-1]

run(solve)
```

### S11. ATOI

```python
def solve(s):
    x = 0
    for c in s.lstrip("+-"):
        x = 10*x + ord(c)-ord("0")
    return -x if s.startswith("-") else x

run(solve)
```

### S12. ATOF

```python
def solve(s):
    whole, _, frac = s.lstrip("+-").partition(".")
    x = F(int(whole+frac), 10**len(frac))
    return -x if s.startswith("-") else x

run(solve)
```

### S13. ITOA

```python
def solve(s):
    n = int(s)
    if n == 0:
        return "0"
    v, chars = abs(n), []
    while v:
        v, digit = divmod(v, 10)
        chars.append(chr(48+digit))
    return ("-" if n < 0 else "") + "".join(reversed(chars))

run(solve)
```

## Unit 14. Text files and data processing

[Contents](#contents) · [Shared setup](#shared-setup)

### F01. Display a file

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    return file.read() or "EMPTY"

run(solve)
```

### F02. Copy a file

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    dest = StringIO()
    for row in file:
        dest.write(row)
    return dest.getvalue() or "EMPTY"

run(solve)
```

### F03. Uppercase a file

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    text = file.read().upper()
    file.seek(0)
    file.write(text)
    return file.getvalue() or "EMPTY"

run(solve)
```

### F04. Display uppercase

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    return "".join(row.upper() for row in file) or "EMPTY"

run(solve)
```

### F05. File status

```python
def solve(s):
    from io import StringIO
    status, _, text = s.partition("\n")
    if status == "MISSING":
        return "MISSING"
    return "DATA" if StringIO(text).read(1) else "EMPTY"

run(solve)
```

### F06. Read an array

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    return vector(file.read())

run(solve)
```

### F07. Letter count

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    return sum(c.isalpha() for c in file.read())

run(solve)
```

### F08. Line count

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    return sum(1 for _ in file)

run(solve)
```

### F09. Word count

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    return len(re.findall(r"[A-Za-z]+", file.read()))

run(solve)
```

### F10. Word frequency

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    counts = Counter(re.findall(r"[a-z]+", file.read().lower()))
    return lines(sorted(counts.items()))

run(solve)
```

### F11. Extract primes

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    return [x for x in vector(file.read()) if prime(x)]

run(solve)
```

### F12. Closest pair in a file

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    a = sorted(vector(file.read()))
    return min(pairs(a), key=lambda p: p[1]-p[0], default="NONE")

run(solve)
```

### F13. Search file lines

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    pattern = file.readline().rstrip("\n")
    for number, line in enumerate(file, 1):
        start = line.find(pattern)
        if start >= 0:
            return [number, start+1]
    return "NONE"

run(solve)
```

### F14. Smallest positive

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    a = vector(file.read(), F)
    return min((x for x in a if x > 0), default="NONE")

run(solve)
```

### F15. Maximum in a file

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    a = vector(file.read(), F)
    return max(a)

run(solve)
```

### F16. Decimal total

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    a = vector(file.read(), F)
    return sum(a)

run(solve)
```

### F17. Write the first primes

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    n = int(file.read())
    answer, x = [], 2
    while len(answer) < n:
        if prime(x):
            answer.append(x)
        x += 1
    dest = StringIO()
    dest.write(fmt(answer))
    return dest.getvalue()

run(solve)
```

### F18. Student file

```python
def solve(s):
    from io import StringIO
    file = StringIO(s)
    n = int(file.readline())
    rows = []
    for _ in range(n):
        name, a, b = file.readline().strip().split(";")
        average = F(int(a)+int(b), 2)
        rows.append(";".join([name, a, b, fmt(average)]))
    return lines(rows)

run(solve)
```

## Scope and source

The supplied screenshots match the [Lập Trình Không Khó index of Nguyễn Tấn Trần Minh Khang’s programming exercises](https://nguyenvanhieu.vn/1000-bai-tap-lap-trinh/2/). These English specifications and Python implementations were written for this edition. The index title refers to a larger collection. This edition follows the entries on the pictured index page.

- It retains IDs 001–806 where listed. The source skips 035, 055, 058, 081, 114, 121, 195, 621–701 and 767–777. A line containing several IDs is split into separate tasks.
- The unlabeled items use D01, P01–P12, L01, S01–S13 and F01–F18. The six square-matrix traversals are modes of 431 and 432. The variants of 111 and 112 share their respective IDs.
- Some original prompts specify only a topic or fixed input. The exercise file defines concrete interfaces and bounds. Exercises 760–764 intentionally repeat digit tests. Exercises 765 and 766 model the two array headings as recursive sums.
- Mutable containers represent C references in Unit 11. Pointer size uses the supplied architecture width. Python increment and decrement use augmented assignment. Unit 14 uses text streams so no local file paths are required.
