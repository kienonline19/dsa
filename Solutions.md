# Python reference solutions

**752 exercises · 1,504 methods · Python 3.10 or later**

Match the exercise ID to [Exercises.md](Exercises.md). Each method reads one input and prints one result. The notes after the code explain the first three rows of each exercise table. Both methods were checked against the same 10,266 examples.

- **Method 1** shows the direct approach. It can take much longer on large inputs.
- **Method 2** reduces repeated work, storage or recursion depth where possible. When the running times have the same order, the steps explain what changes. A fixed-size task can have two constant-time approaches.
- **Work** describes the main calculation, excluding input, output and the cost of arithmetic on very large numbers. Counts of visits assume a fixed cost per test. For example, checking each of n entries for primality costs up to O(n√V) elementary operations when the entries have magnitude at most V.

The reference methods implement counting, summation, ordering, searching and number tests with functions, loops and conditions. The shared code handles input, output and numeric conversion. It uses `Fraction` for exact rational values, lists for ordered data and dictionaries for lookups. Exercises on recursion, linked structures and operator overloading also use the Python features they ask for.

## Run a method

**By hand** — Copy the [shared setup](#shared-setup) into a Python file, followed by one method block. Run that file with one input from the exercise table. For example, method 2 of exercise 001 reads `5` and prints `15`.

**With the optional extractor** — Save the utility below as `pick.py` beside `Solutions.md`. Run `python pick.py 042 1 > main.py` to extract method 1 or `python pick.py 042 2 > main.py` for method 2. Run `python main.py` with one test input. Lettered IDs such as `S09` also work. The extractor uses Python's source parsing tools to copy the required definitions. It is separate from the exercise algorithms.

```py
import ast
import re
import sys
from pathlib import Path

text = Path(__file__).with_name("Solutions.md").read_text(encoding="utf-8")
key = sys.argv[1].upper().zfill(3)
choice = sys.argv[2] if len(sys.argv) > 2 else "2"
if choice not in ("1", "2"):
    raise SystemExit("Use method 1 or 2")

def blocks(text):
    marker = chr(96)*3
    return re.findall(marker + r"python\n(.*?)\n" + marker, text, re.S)

head = re.search(r"^### " + re.escape(key) + r"\. .+$", text, re.M)
if head is None:
    raise SystemExit("Unknown exercise ID")
part = text[head.end():].split("\n### ", 1)[0]
snippet = blocks(part)[int(choice)-1]
setup = blocks(text.split("\n## Shared setup\n", 1)[1])[0]

# Include the shared functions needed by the selected method.
definitions = ast.parse(setup).body
def names(node):
    return {x.id for x in ast.walk(node) if isinstance(x, ast.Name)}

needed = names(ast.parse(snippet))
while True:
    before = len(needed)
    for node in definitions:
        if getattr(node, "name", None) in needed:
            needed.update(names(node))
    if len(needed) == before:
        break

lines = setup.splitlines()
for node in definitions:
    if not hasattr(node, "name") or node.name in needed:
        print("\n".join(lines[node.lineno-1:node.end_lineno]))
        print()
print(snippet)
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

## Reading the code

- `span(a, b)` visits a through b, including both ends. `back(a, b)` does the same in descending order. `size` counts by iteration. `collect` copies a sequence into a list.
- `read` converts numeric fields and `number` reads one value. `array` returns the entries and their count. `matrix` returns the rows, row count and column count. `show` formats one result, `rows` separates output lines and `run` reads standard input.
- `fast=False` and `fast=True` select the two branches of a shared function. All shared implementations are in the [setup](#shared-setup). A function that uses `yield` supplies one value at a time.
- In work estimates, n and m denote input dimensions. N is the number of matrix cells, P the number of selected positions, d a digit count or degree, L the text length, u a distinct item count, y a year and V a numeric limit or the largest candidate examined. The notation “expected” applies to dictionary operations.
- A list index in Python starts at zero. Positions printed as answers start at one unless the question specifies an offset.

## Unit 01. Sums, products and number properties

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [001](#001-first-integers) · [021](#021-divisor-sum) · [042](#042-strict-sum-limit) · [064](#064-linear-equation).

### 001. First integers

```math
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
```

**Method 1 · Direct**  
Work estimate O(n).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    n = number(s)
    answer = 0
    for k in span(1, n):
        answer += k
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The first and last numbers sum to n + 1.
2. Pair the other ends in the same way, with the middle entry counting as half a pair when n is odd.
3. Multiply n by n + 1 and divide by two.

```python
def improved(s):
    n = number(s)
    return n*(n+1)//2

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 2 = 3.
- **Row 3** The upper bound gives 5000050000 and requires an exact integer.

### 002. Squares

```math
\sum_{k=1}^{n}k^2=\frac{n(n+1)(2n+1)}6
```

**Method 1 · Direct**  
Work estimate O(n).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    n = number(s)
    answer = 0
    for k in span(1, n):
        answer += k*k
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Use the square-sum identity.
2. The numerator n(n + 1)(2n + 1) is always divisible by six.

```python
def improved(s):
    n = number(s)
    return n*(n+1)*(2*n+1)//6

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 4 = 5.
- **Row 3** The upper bound gives 333338333350000 and requires an exact integer.

### 003. Harmonic sum

**Method 1 · Direct**  
Work estimate O(n).

1. List all fractions in increasing index order.
2. Read the list again to accumulate the result.

```python
def direct(s):
    n = number(s)
    values = []
    for k in span(1, n):
        values.append(1/k)
    return total(values)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start with the last fraction.
2. Add it immediately and decrease the index, removing the list and the second pass.

```python
def improved(s):
    n = number(s)
    answer = 0
    for k in back(n, 1):
        answer += 1/k
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 1/2 = 1.5.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 004. Even denominators

**Method 1 · Direct**  
Work estimate O(n).

1. List all fractions in increasing index order.
2. Read the list again to accumulate the result.

```python
def direct(s):
    n = number(s)
    values = []
    for k in span(1, n):
        values.append(1/(2*k))
    return total(values)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start with the last fraction.
2. Add it immediately and decrease the index, removing the list and the second pass.

```python
def improved(s):
    n = number(s)
    answer = 0
    for k in back(n, 1):
        answer += 1/(2*k)
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1/2.
- **Row 2** 1/2 + 1/4 = 0.75.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 005. Odd denominators

**Method 1 · Direct**  
Work estimate O(n).

1. List all fractions in increasing index order.
2. Read the list again to accumulate the result.

```python
def direct(s):
    n = number(s)
    values = []
    for k in span(0, n):
        values.append(1/(2*k+1))
    return total(values)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start with the last fraction.
2. Add it immediately and decrease the index, removing the list and the second pass.

```python
def improved(s):
    n = number(s)
    answer = 0
    for k in back(n, 0):
        answer += 1/(2*k+1)
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 0 contributes, giving 1.
- **Row 2** 1 + 1/3 ≈ 1.333333.
- **Row 3** The last index is 10, so the sum contains 11 terms.

### 006. Consecutive factors

```math
\frac1{k(k+1)}=\frac1k-\frac1{k+1}
```

**Method 1 · Direct**  
Work estimate O(n).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    n = number(s)
    answer = 0
    for k in span(1, n):
        answer += 1/(k*(k+1))
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Write each term as 1/k − 1/(k + 1).
2. Adjacent fractions cancel, leaving 1 − 1/(n + 1).

```python
def improved(s):
    n = number(s)
    return n/(n+1)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1/2.
- **Row 2** 1/2 + 1/6 ≈ 0.666667.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 007. Consecutive ratios

**Method 1 · Direct**  
Work estimate O(n).

1. List all fractions in increasing index order.
2. Read the list again to accumulate the result.

```python
def direct(s):
    n = number(s)
    values = []
    for k in span(1, n):
        values.append(k/(k+1))
    return total(values)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start with the last fraction.
2. Add it immediately and decrease the index, removing the list and the second pass.

```python
def improved(s):
    n = number(s)
    answer = 0
    for k in back(n, 1):
        answer += k/(k+1)
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1/2.
- **Row 2** 1/2 + 2/3 ≈ 1.166667.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 008. Odd over even

**Method 1 · Direct**  
Work estimate O(n).

1. List all fractions in increasing index order.
2. Read the list again to accumulate the result.

```python
def direct(s):
    n = number(s)
    values = []
    for k in span(0, n):
        values.append((2*k+1)/(2*k+2))
    return total(values)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start with the last fraction.
2. Add it immediately and decrease the index, removing the list and the second pass.

```python
def improved(s):
    n = number(s)
    answer = 0
    for k in back(n, 0):
        answer += (2*k+1)/(2*k+2)
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 0 contributes, giving 1/2.
- **Row 2** 1/2 + 3/4 = 1.25.
- **Row 3** The last index is 10, so the sum contains 11 terms.

### 009. Factorial

**Method 1 · Direct**  
Work estimate O(n).

1. Start with one.
2. Multiply by each factor up to n, including no factors for zero.

```python
def direct(s):
    n = number(s)
    v = 1
    for k in span(1, n):
        v *= k
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves.
2. Combine products of similar sizes, which can help for large integers.
3. The loop uses less stack space.

```python
def improved(s):
    n = number(s)
    def product(a, b):
        if a > b:
            return 1
        if a == b:
            return a
        mid = (a+b)//2
        return product(a, mid)*product(mid+1, b)
    return product(1, n)

run(improved)
```

**First three examples explained**

- **Row 1** The empty product is one.
- **Row 2** The only factor is 1.
- **Row 3** The product from 1 through 21 has 20 decimal digits.

### 010. Integer power

**Method 1 · Direct**  
Work estimate O(n).

1. Begin with one.
2. Multiply by x exactly n times.

```python
def direct(s):
    x, n = read(s)
    return multiply(x, n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. If the exponent is odd, take one copy of the current base.
2. Square the base and halve the exponent until no bits remain.

```python
def improved(s):
    x, n = read(s)
    return squared_power(x, n)

run(improved)
```

**First three examples explained**

- **Row 1** Any allowed nonzero base to power zero gives 1.
- **Row 2** Zero times itself a positive number of times gives 0.
- **Row 3** An odd power of −3 is negative, and 3⁵ = 243.

### 011. Sum of factorials

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    n = number(s)
    answer = 0
    for k in span(1, n):
        answer += fact(k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Keep the previous factorial.
2. Multiply by k once to get the next term, then add it.

```python
def improved(s):
    n = number(s)
    answer, f = 0, 1
    for k in span(1, n):
        f *= k
        answer += f
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 2 = 3.
- **Row 3** The last index is 20, so the sum contains 20 terms.

### 012. Powers of x

```math
\sum_{j=0}^{m-1} ar^j=\begin{cases}am & r=1,\\a\frac{r^m-1}{r-1}& r\ne1.\end{cases}
```

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(1, n):
        answer += multiply(x, k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. Use first term a = x, ratio r = x and term count m = n.
2. When r = 1, all m terms equal a.
3. Otherwise compute the power by squaring and apply the geometric sum above.

```python
def improved(s):
    x, n = read(s)
    first, ratio = x, x
    count = n
    if ratio == 1:
        return count*first
    return first*(squared_power(ratio, count)-1)//(ratio-1)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** -2 + 4 − 8 + 16 = 10.

### 013. Even powers

```math
\sum_{j=0}^{m-1} ar^j=\begin{cases}am & r=1,\\a\frac{r^m-1}{r-1}& r\ne1.\end{cases}
```

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(1, n):
        answer += multiply(x, 2*k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. Use first term a = x², ratio r = x² and term count m = n.
2. When r = 1, all m terms equal a.
3. Otherwise compute the power by squaring and apply the geometric sum above.

```python
def improved(s):
    x, n = read(s)
    first, ratio = x*x, x*x
    count = n
    if ratio == 1:
        return count*first
    return first*(squared_power(ratio, count)-1)//(ratio-1)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 4.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** 4 + 16 + 64 + 256 = 340.

### 014. Odd powers

```math
\sum_{j=0}^{m-1} ar^j=\begin{cases}am & r=1,\\a\frac{r^m-1}{r-1}& r\ne1.\end{cases}
```

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 0.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(0, n):
        answer += multiply(x, 2*k+1)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. Use first term a = x, ratio r = x² and term count m = n + 1.
2. When r = 1, all m terms equal a.
3. Otherwise compute the power by squaring and apply the geometric sum above.

```python
def improved(s):
    x, n = read(s)
    first, ratio = x, x*x
    count = n + 1
    if ratio == 1:
        return count*first
    return first*(squared_power(ratio, count)-1)//(ratio-1)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 0 contributes, giving 2.
- **Row 2** 0 + 0 + 0 + 0 = 0.
- **Row 3** -2 − 8 − 32 − 128 − 512 = -682.

### 015. Reciprocal triangular numbers

```math
\sum_{k=1}^n\frac{2}{k(k+1)}=\frac{2n}{n+1}
```

**Method 1 · Direct**  
Work estimate O(n).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    n = number(s)
    answer = 0
    for k in span(1, n):
        answer += 1/triangle(k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Replace the triangular denominator by k(k + 1)/2.
2. Cancel consecutive reciprocal differences.

```python
def improved(s):
    n = number(s)
    return 2*n/(n+1)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 1/3 ≈ 1.333333.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 016. Weighted powers

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(1, n):
        answer += multiply(x, k)/triangle(k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the signed numerator forward by a single multiplication.
2. Divide by the current triangular number and add.

```python
def improved(s):
    x, n = read(s)
    power, answer = 1, 0
    for k in span(1, n):
        power *= x
        answer += power/triangle(k)
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** -2 + 4/3 − 4/3 + 8/5 = -0.4.

### 017. Factorial denominators

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(1, n):
        answer += multiply(x, k)/fact(k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the constant or first term exactly once.
2. Advance the term by multiplying by the new numerator factors and dividing by only the new factorial factors.

```python
def improved(s):
    x, n = read(s)
    term = 1
    answer = 0
    for k in span(1, n):
        term *= (x)/(k)
        answer += term
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** -2 + 2 − 4/3 + 2/3 ≈ -0.666667.

### 018. Even factorial denominators

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 0.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(0, n):
        answer += multiply(x, 2*k)/fact(2*k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the constant or first term exactly once.
2. Advance the term by multiplying by the new numerator factors and dividing by only the new factorial factors.

```python
def improved(s):
    x, n = read(s)
    term = 1
    answer = 0 + term
    for k in span(1, n):
        term *= (x*x)/((2*k-1)*(2*k))
        answer += term
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 0 contributes, giving 1.
- **Row 2** 1 + 0 + 0 + 0 = 1.
- **Row 3** 1 + 2 + 2/3 + 4/45 + 2/315 ≈ 3.761905.

### 019. Odd factorial denominators

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 0.
2. Evaluate each term separately and add it to the running total initialized to one.

```python
def direct(s):
    x, n = read(s)
    answer = 1
    for k in span(0, n):
        answer += multiply(x, 2*k+1)/fact(2*k+1)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the constant or first term exactly once.
2. Advance the term by multiplying by the new numerator factors and dividing by only the new factorial factors.

```python
def improved(s):
    x, n = read(s)
    term = x
    answer = 1 + term
    for k in span(1, n):
        term *= (x*x)/((2*k)*(2*k+1))
        answer += term
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** 1 + 2 = 3.
- **Row 2** 1 + 0 + 0 + 0 + 0 = 1.
- **Row 3** 1 − 2 − 4/3 − 4/15 − 8/315 − 4/2835 ≈ -2.626808.

### 020. Positive divisors

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors and update the requested result.

```python
def direct(s):
    n = number(s)
    values = []
    for d in span(1, n):
        if n % d == 0:
            values.append(d)
    return values

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. For each divisor k at most √n, take its partner n/k.
2. Test the partners separately and count a square root once.
3. Reverse the large half to restore increasing order.

```python
def improved(s):
    n = number(s)
    values = []
    large = []
    k = 1
    while k*k <= n:
        if n % k == 0:
            d = k
            values.append(d)
            if k*k != n:
                d = n//k
                large.append(d)
        k += 1
    return values + rev(large)

run(improved)
```

**First three examples explained**

- **Row 1** Only 1 qualifies.
- **Row 2** The qualifying divisors are 1, 13.
- **Row 3** The 9 qualifying divisors include 1 and 36, with each listed once.

### 021. Divisor sum

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors and update the requested result.

```python
def direct(s):
    n = number(s)
    ans = 0
    for d in span(1, n):
        if n % d == 0:
            ans += d
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. For each divisor k at most √n, take its partner n/k.
2. Test the partners separately and count a square root once.

```python
def improved(s):
    n = number(s)
    ans = 0
    k = 1
    while k*k <= n:
        if n % k == 0:
            d = k
            ans += d
            if k*k != n:
                d = n//k
                ans += d
        k += 1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** Only 1 qualifies.
- **Row 2** 1 + 13 = 14.
- **Row 3** 1 + 2 + 3 + 4 + 6 + 9 + 12 + 18 + 36 = 91.

### 022. Divisor product

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors and update the requested result.

```python
def direct(s):
    n = number(s)
    ans = 1
    for d in span(1, n):
        if n % d == 0:
            ans *= d
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. For each divisor k at most √n, take its partner n/k.
2. Test the partners separately and count a square root once.

```python
def improved(s):
    n = number(s)
    ans = 1
    k = 1
    while k*k <= n:
        if n % k == 0:
            d = k
            ans *= d
            if k*k != n:
                d = n//k
                ans *= d
        k += 1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** Only 1 qualifies.
- **Row 2** 1 × 13 = 13.
- **Row 3** 1 × 2 × 3 × 4 × 6 × 9 × 12 × 18 × 36 = 10077696.

### 023. Divisor count

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors and update the requested result.

```python
def direct(s):
    n = number(s)
    ans = 0
    for d in span(1, n):
        if n % d == 0:
            ans += 1
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. For each divisor k at most √n, take its partner n/k.
2. Test the partners separately and count a square root once.

```python
def improved(s):
    n = number(s)
    ans = 0
    k = 1
    while k*k <= n:
        if n % k == 0:
            d = k
            ans += 1
            if k*k != n:
                d = n//k
                ans += 1
        k += 1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** Only 1 qualifies.
- **Row 2** The qualifying divisors are 1, 13.
- **Row 3** The qualifying divisors are 1, 2, 3, 4, 6, 9, 12, 18, 36.

### 024. Odd divisors

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors with an odd value and update the requested result.

```python
def direct(s):
    n = number(s)
    values = []
    for d in span(1, n):
        if n % d == 0 and d % 2 == 1:
            values.append(d)
    return values

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. For each divisor k at most √n, take its partner n/k.
2. Test the partners separately and count a square root once.
3. Reverse the large half to restore increasing order.

```python
def improved(s):
    n = number(s)
    values = []
    large = []
    k = 1
    while k*k <= n:
        if n % k == 0:
            d = k
            if d % 2 == 1:
                values.append(d)
            if k*k != n:
                d = n//k
                if d % 2 == 1:
                    large.append(d)
        k += 1
    return values + rev(large)

run(improved)
```

**First three examples explained**

- **Row 1** Only 1 qualifies.
- **Row 2** Only 1 qualifies.
- **Row 3** The 6 qualifying divisors include 1 and 45, with each listed once.

### 025. Even divisor sum

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors with an even value and update the requested result.

```python
def direct(s):
    n = number(s)
    ans = 0
    for d in span(1, n):
        if n % d == 0 and d % 2 == 0:
            ans += d
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. For each divisor k at most √n, take its partner n/k.
2. Test the partners separately and count a square root once.

```python
def improved(s):
    n = number(s)
    ans = 0
    k = 1
    while k*k <= n:
        if n % k == 0:
            d = k
            if d % 2 == 0:
                ans += d
            if k*k != n:
                d = n//k
                if d % 2 == 0:
                    ans += d
        k += 1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** No divisor qualifies, so the result is zero.
- **Row 2** No divisor qualifies, so the result is zero.
- **Row 3** 2 + 4 + 6 + 12 = 24.

### 026. Odd divisor product

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors with an odd value and update the requested result.

```python
def direct(s):
    n = number(s)
    ans = 1
    for d in span(1, n):
        if n % d == 0 and d % 2 == 1:
            ans *= d
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. For each divisor k at most √n, take its partner n/k.
2. Test the partners separately and count a square root once.

```python
def improved(s):
    n = number(s)
    ans = 1
    k = 1
    while k*k <= n:
        if n % k == 0:
            d = k
            if d % 2 == 1:
                ans *= d
            if k*k != n:
                d = n//k
                if d % 2 == 1:
                    ans *= d
        k += 1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** Only 1 qualifies.
- **Row 2** Only 1 qualifies.
- **Row 3** 1 × 3 × 5 × 9 × 15 × 45 = 91125.

### 027. Even divisor count

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors with an even value and update the requested result.

```python
def direct(s):
    n = number(s)
    ans = 0
    for d in span(1, n):
        if n % d == 0 and d % 2 == 0:
            ans += 1
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. For each divisor k at most √n, take its partner n/k.
2. Test the partners separately and count a square root once.

```python
def improved(s):
    n = number(s)
    ans = 0
    k = 1
    while k*k <= n:
        if n % k == 0:
            d = k
            if d % 2 == 0:
                ans += 1
            if k*k != n:
                d = n//k
                if d % 2 == 0:
                    ans += 1
        k += 1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** No divisor qualifies, so the result is zero.
- **Row 2** No divisor qualifies, so the result is zero.
- **Row 3** The qualifying divisors are 2, 4, 6, 12.

### 028. Proper divisor sum

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors below n and update the requested result.

```python
def direct(s):
    n = number(s)
    ans = 0
    for d in span(1, n):
        if n % d == 0 and d < n:
            ans += d
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. For each divisor k at most √n, take its partner n/k.
2. Test the partners separately and count a square root once.

```python
def improved(s):
    n = number(s)
    ans = 0
    k = 1
    while k*k <= n:
        if n % k == 0:
            d = k
            if d < n:
                ans += d
            if k*k != n:
                d = n//k
                if d < n:
                    ans += d
        k += 1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** No divisor qualifies, so the result is zero.
- **Row 2** Only 1 qualifies.
- **Row 3** 1 + 2 + 4 + 7 + 14 = 28.

### 029. Largest odd divisor

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors with an odd value and update the requested result.

```python
def direct(s):
    n = number(s)
    ans = 0
    for d in span(1, n):
        if n % d == 0 and d % 2 == 1:
            ans = high(ans, d)
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. Divide out every factor of two.
2. The remaining odd factor divides n and contains all its odd factors.

```python
def improved(s):
    n = number(s)
    while n % 2 == 0:
        n //= 2
    return n

run(improved)
```

**First three examples explained**

- **Row 1** Only 1 qualifies.
- **Row 2** Only 1 qualifies.
- **Row 3** The qualifying divisors are 1, 5, 25.

### 030. Perfect number

**Method 1 · Direct**  
Work estimate O(√n).

1. Collect complementary divisors up to the square root.
2. Exclude n itself and compare the sum with n.

```python
def direct(s):
    n = number(s)
    return perfect(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. Extract each prime power completely.
2. Multiply its geometric divisor sums, then remove n from the total.
3. Both scans are bounded by √n.

```python
def improved(s):
    n = number(s)
    return n > 1 and factor_sum(n) == n

run(improved)
```

**First three examples explained**

- **Row 1** The proper divisors sum to 0, different from 1.
- **Row 2** The proper divisors sum to 16, different from 12.
- **Row 3** The proper divisors sum to 28, equal to 28.

### 031. Primality

**Method 1 · Direct**  
Work estimate O(√n).

1. Reject numbers below two.
2. Check every possible small factor up to the square root.

```python
def direct(s):
    n = number(s)
    if n < 2:
        return False
    d = 2
    while d*d <= n:
        if n % d == 0:
            return False
        d += 1
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. Check two separately.
2. Skip all larger even factors and stop as soon as an odd divisor works.

```python
def improved(s):
    n = number(s)
    return prime(n)

run(improved)
```

**First three examples explained**

- **Row 1** One has only a single positive divisor.
- **Row 2** The only divisors of 2 are 1 and 2.
- **Row 3** 49 = 7 × 7 is composite.

### 032. Square number

**Method 1 · Direct**  
Work estimate O(√n).

1. Increase the candidate root from zero.
2. Check equality as soon as its square reaches n.

```python
def direct(s):
    n = number(s)
    k = 0
    while k*k < n:
        k += 1
    return k*k == n

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. Halve the integer search interval using squared midpoints.
2. Square the largest valid candidate to test exact equality.

```python
def improved(s):
    n = number(s)
    return is_square(n)

run(improved)
```

**First three examples explained**

- **Row 1** 1 = 1².
- **Row 2** 15 lies strictly between 3² and 4².
- **Row 3** 16 = 4².

### 033. Repeated twos

**Method 1 · Direct**  
Work estimate O(n).

1. Begin at the innermost level.
2. Find each positive root by halving its interval and pass it outward.

```python
def direct(s):
    n = number(s)
    v = 0
    for k in span(1, n):
        v = root(2 + v, 2)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the current term into the next layer.
2. Use Newton updates on a scaled value, stopping once successive estimates agree.

```python
def improved(s):
    n = number(s)
    v, term = 0, 1
    for k in span(1, n):
        term = 2
        v = newton(term + v, 2)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The single radical is √2 ≈ 1.414214.
- **Row 2** The outer square root gives √(2 + √2) ≈ 1.847759.
- **Row 3** The 6 nested roots give 1.999398 after rounding the outermost value.

### 034. Increasing outer terms

**Method 1 · Direct**  
Work estimate O(n).

1. Begin at the innermost level.
2. Find each positive root by halving its interval and pass it outward.

```python
def direct(s):
    n = number(s)
    v = 0
    for k in span(1, n):
        v = root(k + v, 2)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the current term into the next layer.
2. Use Newton updates on a scaled value, stopping once successive estimates agree.

```python
def improved(s):
    n = number(s)
    v, term = 0, 1
    for k in span(1, n):
        term = k
        v = newton(term + v, 2)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The only radical is √1 = 1.
- **Row 2** The value is √(2 + √1) = √3.
- **Row 3** The 6 nested roots give 2.955652 after rounding the outermost value.

### 036. Nested factorials

**Method 1 · Direct**  
Work estimate O(n²).

1. Begin at the innermost level.
2. Find each positive root by halving its interval and pass it outward.

```python
def direct(s):
    n = number(s)
    v = 0
    for k in span(1, n):
        v = root(fact(k) + v, 2)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the current term into the next layer.
2. Use Newton updates on a scaled value, stopping once successive estimates agree.

```python
def improved(s):
    n = number(s)
    v, term = 0, 1
    for k in span(1, n):
        term *= k
        v = newton(term + v, 2)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The inner value is √(1!) = 1.
- **Row 2** The outer value is √(2! + 1) = √3.
- **Row 3** The 6 nested roots give 27.040491 after rounding the outermost value.

### 037. Changing root order

**Method 1 · Direct**  
Work estimate O(n).

1. Begin at the innermost level.
2. Find each positive root by halving its interval and pass it outward.

```python
def direct(s):
    n = number(s)
    v = 0
    for k in span(2, n):
        v = root(k + v, k)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the current term into the next layer.
2. Use Newton updates on a scaled value, stopping once successive estimates agree.

```python
def improved(s):
    n = number(s)
    v, term = 0, 1
    for k in span(2, n):
        term = k
        v = newton(term + v, k)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The initial order is 2, so only √2 appears.
- **Row 2** The outer layer is the cube root of 3 + √2.
- **Row 3** The 5 nested roots give 1.397709 after rounding the outermost value.

### 038. Root order one higher

**Method 1 · Direct**  
Work estimate O(n).

1. Begin at the innermost level.
2. Find each positive root by halving its interval and pass it outward.

```python
def direct(s):
    n = number(s)
    v = 0
    for k in span(1, n):
        v = root(k + v, k+1)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the current term into the next layer.
2. Use Newton updates on a scaled value, stopping once successive estimates agree.

```python
def improved(s):
    n = number(s)
    v, term = 0, 1
    for k in span(1, n):
        term = k
        v = newton(term + v, k+1)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The single square root gives 1.
- **Row 2** The cube root of 2 + √1 is approximately 1.44225.
- **Row 3** The 6 nested roots give 1.330034 after rounding the outermost value.

### 039. Factorials with changing roots

**Method 1 · Direct**  
Work estimate O(n²).

1. Begin at the innermost level.
2. Find each positive root by halving its interval and pass it outward.

```python
def direct(s):
    n = number(s)
    v = 0
    for k in span(1, n):
        v = root(fact(k) + v, k+1)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the current term into the next layer.
2. Use Newton updates on a scaled value, stopping once successive estimates agree.

```python
def improved(s):
    n = number(s)
    v, term = 0, 1
    for k in span(1, n):
        term *= k
        v = newton(term + v, k+1)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The square root of 1! gives 1.
- **Row 2** The cube root of 2! + 1 is approximately 1.44225.
- **Row 3** The 6 nested roots give 2.560837 after rounding the outermost value.

### 040. Nested powers

**Method 1 · Direct**  
Work estimate O(n²).

1. Begin at the innermost level.
2. Find each positive root by halving its interval and pass it outward.

```python
def direct(s):
    x, n = read(s)
    v = 0
    for k in span(1, n):
        v = root(multiply(x, k) + v, 2)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the current term into the next layer.
2. Use Newton updates on a scaled value, stopping once successive estimates agree.

```python
def improved(s):
    x, n = read(s)
    v, term = 0, 1
    for k in span(1, n):
        term *= x
        v = newton(term + v, 2)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Every positive power of zero vanishes.
- **Row 2** One layer gives √3.
- **Row 3** The 4 nested roots give 4.383325 after rounding the outermost value.

### 041. Continued fraction

**Method 1 · Direct**  
Work estimate O(n).

1. Begin with the innermost one.
2. Apply one reciprocal per bar.

```python
def direct(s):
    n = number(s)
    v = 1
    for k in span(1,n):
        v = 1/(1+v)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Keep the numerator and denominator separately.
2. Update them by addition and divide only once at the end.

```python
def improved(s):
    n = number(s)
    a, b = 1, 1
    for k in span(1,n):
        a, b = b, a+b
    return a/b

run(improved)
```

**First three examples explained**

- **Row 1** One bar gives 1/(1 + 1) = 1/2.
- **Row 2** A second bar gives 1/(1 + 1/2) = 2/3.
- **Row 3** Six levels give the exact fraction 13/21, displayed as 0.619048.

### 042. Strict sum limit

**Method 1 · Direct**  
Work estimate O(√n).

1. Accumulate consecutive numbers until the bound is crossed.
2. Step back one index for strict inequality.

```python
def direct(s):
    n = number(s)
    k, acc = 0, 0
    while not (acc >= n):
        k += 1
        acc += k
    return k-1

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. The partial sums grow strictly.
2. Search by halving the index interval and distinguish equality from a strict crossing.

```python
def improved(s):
    n = number(s)
    lo, hi = 0, n+1
    while lo < hi:
        k = (lo+hi)//2
        if triangle(k) >= n:
            hi = k
        else:
            lo = k+1
    return lo-1

run(improved)
```

**First three examples explained**

- **Row 1** The smallest positive sum is 1, which fails the strict bound.
- **Row 2** 1 + 2 = 3 qualifies, while 1 + 2 + 3 = 6 is excluded.
- **Row 3** 6 is below 7, but adding 4 gives 10.

### 043. Digit count

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and count every digit.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = 0
    for d in a:
        v += 1
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the units digit with a remainder.
2. Immediately count every digit, then drop the processed digit.
3. No digit list is needed.

```python
def improved(s):
    n = number(s)
    v = 0
    while n:
        d = n % 10
        v += 1
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The number 7 has 1 decimal place.
- **Row 2** The number 1000 has 4 decimal places, counting all zeros.
- **Row 3** The number 90909 has 5 decimal places, counting all zeros.

### 044. Digit sum

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and add each digit.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = 0
    for d in a:
        v += d
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the units digit with a remainder.
2. Immediately add each digit, then drop the processed digit.
3. No digit list is needed.

```python
def improved(s):
    n = number(s)
    v = 0
    while n:
        d = n % 10
        v += d
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Only the digit 7 contributes.
- **Row 2** 1 + 0 + 0 + 0 = 1.
- **Row 3** 9 + 9 + 9 + 9 + 9 = 45.

### 045. Digit product

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and multiply the digits, including zeros.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = 1
    for d in a:
        v *= d
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the units digit with a remainder.
2. Immediately multiply the digits, including zeros, then drop the processed digit.
3. No digit list is needed.

```python
def improved(s):
    n = number(s)
    v = 1
    while n:
        d = n % 10
        v *= d
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Only the digit 7 contributes.
- **Row 2** 1 × 0 × 2 × 3 = 0.
- **Row 3** 9 × 9 × 9 = 729.

### 046. Odd digit count

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and add one for each odd digit.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = 0
    for d in a:
        v += d % 2
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the units digit with a remainder.
2. Immediately add one for each odd digit, then drop the processed digit.
3. No digit list is needed.

```python
def improved(s):
    n = number(s)
    v = 0
    while n:
        d = n % 10
        v += d % 2
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The sole digit 8 is even.
- **Row 2** 3 of 3 digits are odd.
- **Row 3** 3 of 5 digits are odd.

### 047. Even digit sum

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and include only even digits in the sum.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = 0
    for d in a:
        if d % 2 == 0:
            v += d
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the units digit with a remainder.
2. Immediately include only even digits in the sum, then drop the processed digit.
3. No digit list is needed.

```python
def improved(s):
    n = number(s)
    v = 0
    while n:
        d = n % 10
        if d % 2 == 0:
            v += d
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The empty sum is zero.
- **Row 2** 4 + 0 + 2 = 6.
- **Row 3** 2 + 4 + 8 = 14.

### 048. Odd digit product

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and multiply only odd digits.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = 1
    for d in a:
        if d % 2:
            v *= d
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the units digit with a remainder.
2. Immediately multiply only odd digits, then drop the processed digit.
3. No digit list is needed.

```python
def improved(s):
    n = number(s)
    v = 1
    while n:
        d = n % 10
        if d % 2:
            v *= d
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The empty product is one.
- **Row 2** 5 × 7 = 35.
- **Row 3** 1 × 3 × 9 = 27.

### 049. Leading digit

**Method 1 · Direct**  
Work estimate O(d).

1. Store the decimal digits.
2. Read position one.

```python
def direct(s):
    n = number(s)
    return digits(n)[0]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Remove trailing digits by integer division.
2. Stop when just one digit remains.

```python
def improved(s):
    n = number(s)
    return first_digit(n)

run(improved)
```

**First three examples explained**

- **Row 1** The leftmost digit of 8 is 8.
- **Row 2** The leftmost digit of 1000 is 1.
- **Row 3** The leftmost digit of 902 is 9.

### 050. Reversed number

**Method 1 · Direct**  
Work estimate O(d).

1. Reverse the digit list.
2. Attach each digit to the partial value.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = 0
    for d in rev(a):
        v = 10*v+d
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Take a remainder and append it to the number being built.
2. Integer arithmetic drops leading zeros automatically.

```python
def improved(s):
    n = number(s)
    return mirror_number(n)

run(improved)
```

**First three examples explained**

- **Row 1** Reversing gives 7.
- **Row 2** Reversing gives 0021, written as 21 without leading zeros.
- **Row 3** Reversing gives 10501.

### 051. Largest digit

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and keep the largest digit.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = 0
    for d in a:
        v = high(v, d)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the units digit with a remainder.
2. Immediately keep the largest digit, then drop the processed digit.
3. No digit list is needed.

```python
def improved(s):
    n = number(s)
    v = 0
    while n:
        d = n % 10
        v = high(v, d)
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The largest digit is 7. It appears once.
- **Row 2** The largest digit is 9. It appears once.
- **Row 3** The largest digit is 9. It appears 2 times.

### 052. Smallest digit

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and keep the smallest digit.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = 9
    for d in a:
        v = low(v, d)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the units digit with a remainder.
2. Immediately keep the smallest digit, then drop the processed digit.
3. No digit list is needed.

```python
def improved(s):
    n = number(s)
    v = 9
    while n:
        d = n % 10
        v = low(v, d)
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The smallest digit is 7. It appears once.
- **Row 2** The smallest digit is 0. It appears once.
- **Row 3** The smallest digit is 3. It appears 2 times.

### 053. Largest digit frequency

**Method 1 · Direct**  
Work estimate O(d).

1. Find the extreme digit first.
2. Scan the list again and count matches.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    best = extreme(a, True)
    ans = 0
    for d in a:
        if d == best:
            ans += 1
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Reset the count to one when a better digit appears.
2. Increment on a tie, without storing the list.

```python
def improved(s):
    n = number(s)
    best, count = n % 10, 0
    while n:
        d = n % 10
        if d > best:
            best, count = d, 1
        elif d == best:
            count += 1
        n //= 10
    return count

run(improved)
```

**First three examples explained**

- **Row 1** The largest digit is 7. It appears once.
- **Row 2** The largest digit is 7. It appears 4 times.
- **Row 3** The largest digit is 9. It appears 2 times.

### 054. Smallest digit frequency

**Method 1 · Direct**  
Work estimate O(d).

1. Find the extreme digit first.
2. Scan the list again and count matches.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    best = extreme(a, False)
    ans = 0
    for d in a:
        if d == best:
            ans += 1
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Reset the count to one when a better digit appears.
2. Increment on a tie, without storing the list.

```python
def improved(s):
    n = number(s)
    best, count = n % 10, 0
    while n:
        d = n % 10
        if d < best:
            best, count = d, 1
        elif d == best:
            count += 1
        n //= 10
    return count

run(improved)
```

**First three examples explained**

- **Row 1** The smallest digit is 7. It appears once.
- **Row 2** The smallest digit is 7. It appears 4 times.
- **Row 3** The smallest digit is 0. It appears 2 times.

### 056. Odd digits only

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and stop on any even digit.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = True
    for d in a:
        if d % 2 == 0:
            return False
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Inspect the last digit using the remainder modulo ten.
2. Return false at the first even digit.
3. Otherwise remove the digit and continue until none remain.

```python
def improved(s):
    n = number(s)
    v = True
    while n:
        d = n % 10
        if d % 2 == 0:
            return False
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The sole digit 7 is odd.
- **Row 2** 2 of 3 digits are odd.
- **Row 3** 4 of 4 digits are odd.

### 057. Even digits only

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and stop on any odd digit.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = True
    for d in a:
        if d % 2:
            return False
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Inspect the last digit using the remainder modulo ten.
2. Return false at the first odd digit.
3. Otherwise remove the digit and continue until none remain.

```python
def improved(s):
    n = number(s)
    v = True
    while n:
        d = n % 10
        if d % 2:
            return False
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The sole digit 2 is even.
- **Row 2** 0 of 4 digits are odd.
- **Row 3** 1 of 4 digits are odd.

### 059. Palindrome

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits in both directions.
2. Compare the two lists.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    return a == rev(a)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Reject a trailing zero for positive input.
2. Reverse only half the digits, allowing one unmatched central digit.

```python
def improved(s):
    n = number(s)
    if n % 10 == 0:
        return False
    right = 0
    while n > right:
        right = right*10 + n%10
        n //= 10
    return n == right or n == right//10

run(improved)
```

**First three examples explained**

- **Row 1** 7 reads 7 in reverse, so the two readings match.
- **Row 2** 1001 reads 1001 in reverse, so the two readings match.
- **Row 3** 120 reads 021 in reverse, so the two readings differ.

### 060. Increasing digits

**Method 1 · Direct**  
Work estimate O(d).

1. Inspect adjacent digits from the leading end.
2. Reject equality or a change in the wrong direction.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    for j in span(1, size(a)-1):
        if a[j-1] >= a[j]:
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Compare the last two digits numerically.
2. Discard the last digit only after its comparison succeeds.

```python
def improved(s):
    n = number(s)
    while n > 9:
        if n//10 % 10 >= n % 10:
            return False
        n //= 10
    return True

run(improved)
```

**First three examples explained**

- **Row 1** One digit has no consecutive pair that can violate the rule.
- **Row 2** The strict chain is 1 < 2 < 3 < 9.
- **Row 3** Equal adjacent digits break the strict order.

### 061. Decreasing digits

**Method 1 · Direct**  
Work estimate O(d).

1. Inspect adjacent digits from the leading end.
2. Reject equality or a change in the wrong direction.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    for j in span(1, size(a)-1):
        if a[j-1] <= a[j]:
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Compare the last two digits numerically.
2. Discard the last digit only after its comparison succeeds.

```python
def improved(s):
    n = number(s)
    while n > 9:
        if n//10 % 10 <= n % 10:
            return False
        n //= 10
    return True

run(improved)
```

**First three examples explained**

- **Row 1** One digit has no consecutive pair that can violate the rule.
- **Row 2** The strict chain is 9 > 3 > 1 > 0.
- **Row 3** Equal adjacent digits break the strict order.

### 062. Greatest common divisor

**Method 1 · Direct**  
Work estimate O(√m).

1. Check divisors of the smaller input in pairs.
2. Retain the largest factor shared by both inputs.

```python
def direct(s):
    a, b = read(s)
    g = trial_divisor(a, b)
    return g

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log m).

1. Replace the pair (a, b) by (b, a mod b) as long as b is nonzero.
2. The last nonzero value of a is the greatest common divisor.

```python
def improved(s):
    a, b = read(s)
    g = divisor(a, b)
    return g

run(improved)
```

**First three examples explained**

- **Row 1** The only divisor of 1 is 1.
- **Row 2** Both numbers have 14 as their greatest divisor.
- **Row 3** The common factors are 1, 2, 3 and 6.

### 063. Least common multiple

**Method 1 · Direct**  
Work estimate O(√m).

1. Check divisors of the smaller input in pairs.
2. Retain the largest factor shared by both inputs.
3. Divide out that factor before multiplying.

```python
def direct(s):
    a, b = read(s)
    g = trial_divisor(a, b)
    return a//g*b

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log m).

1. Replace the larger input by the remainder.
2. When the remainder vanishes, the last divisor is the GCD.
3. Use it to remove the shared factor from the product.

```python
def improved(s):
    a, b = read(s)
    g = divisor(a, b)
    return a//g*b

run(improved)
```

**First three examples explained**

- **Row 1** Every multiple of 19 is divisible by 1.
- **Row 2** 14 is already a multiple of each number.
- **Row 3** 36 = 12 × 3 = 18 × 2.

### 064. Linear equation

**Method 1 · Direct**  
Work estimate O(1).

1. Solve for x when the coefficient is nonzero.
2. If it vanishes, check whether the remaining constant also vanishes.

```python
def direct(s):
    a, b = read(s)
    if a != 0:
        return -b/a
    if b == 0:
        return "ALL"
    return "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Handle constant equations first.
2. Return a zero root immediately when possible, saving a division in that case.

```python
def improved(s):
    a, b = read(s)
    if a == 0:
        if b == 0:
            return "ALL"
        return "NONE"
    if b == 0:
        return 0
    return -b/a

run(improved)
```

**First three examples explained**

- **Row 1** 2x − 3 = 0 gives x = 3/2.
- **Row 2** The equation becomes 5 = 0, which is impossible.
- **Row 3** The equation 0 = 0 holds for every real x.

### 065. Quadratic equation

```math
\Delta=b^2-4ac,\qquad x_{1,2}=\frac{-b\pm\sqrt{\Delta}}{2a}\quad(a\ne0,\ \Delta\ge0)
```

**Method 1 · Direct**  
Work estimate O(1).

1. Reduce a zero leading coefficient to a line.
2. Check the discriminant and use the two quadratic roots in increasing order.

```python
def direct(s):
    a, b, c = read(s)
    if a == 0:
        return linear(b, c)
    d = b*b-4*a*c
    if d < 0:
        return "NONE"
    if d == 0:
        return -b/(2*a)
    x = (-b-root(d))/(2*a)
    y = (-b+root(d))/(2*a)
    return ordered_pair(x, y)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Evaluate the square root once.
2. Use the sign of b to avoid subtracting nearly equal values, then use the product of the roots.

```python
def improved(s):
    a, b, c = read(s)
    if a == 0:
        return linear(b, c)
    d = b*b-4*a*c
    if d < 0:
        return "NONE"
    if d == 0:
        return -b/(2*a)
    r = newton(d)
    if b >= 0:
        q = -(b+r)/2
    else:
        q = -(b-r)/2
    return ordered_pair(q/a, c/q)

run(improved)
```

**First three examples explained**

- **Row 1** The square (x − 2)² vanishes at 2 only.
- **Row 2** x² + 1 is strictly positive for every real x.
- **Row 3** Both −2 and 2 have square 4.

### 066. Quartic equation

**Method 1 · Direct**  
Work estimate bounded degree.

1. Every root lies between −10001 and 10001 by the coefficient bound.
2. Remove shared factors of the polynomial and its derivative to separate repeated roots.
3. Build a chain beginning with the reduced polynomial and its derivative, then append each negative remainder.
4. Ignore zeros when counting sign changes at each endpoint.
5. The drop in the count gives the number of distinct roots in the interval excluding the left endpoint.
6. Check that endpoint separately and split intervals until every root is isolated.

```python
def direct(s):
    p = read(s)
    return roots(p,-10001,10001,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate bounded degree.

1. Use the same root count but save both endpoint counts with each interval.
2. Evaluate just the new midpoint and reuse that value on both sides.
3. Skip intervals whose endpoint counts agree.
4. Visit left intervals first for increasing output.

```python
def improved(s):
    p = read(s)
    return roots(p,-10001,10001,True)

run(improved)
```

**First three examples explained**

- **Row 1** The factors are x² − 1 and x² − 4.
- **Row 2** The polynomial is (x − 1)⁴, so the one root is printed once.
- **Row 3** The leading zeros leave x² + 1.

### 067. Alternating powers

```math
\sum_{j=0}^{m-1} ar^j=\begin{cases}am & r=1,\\a\frac{r^m-1}{r-1}& r\ne1.\end{cases}
```

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(1, n):
        answer += multiply(-1,k+1)*multiply(x,k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. Use first term a = x, ratio r = −x and term count m = n.
2. When r = 1, all m terms equal a.
3. Otherwise compute the power by squaring and apply the geometric sum above.

```python
def improved(s):
    x, n = read(s)
    first, ratio = x, -x
    count = n
    if ratio == 1:
        return count*first
    return first*(squared_power(ratio, count)-1)//(ratio-1)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** -2 − 4 − 8 − 16 = -30.

### 068. Alternating even powers

```math
\sum_{j=0}^{m-1} ar^j=\begin{cases}am & r=1,\\a\frac{r^m-1}{r-1}& r\ne1.\end{cases}
```

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(1, n):
        answer += multiply(-1,k)*multiply(x,2*k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. Use first term a = −x², ratio r = −x² and term count m = n.
2. When r = 1, all m terms equal a.
3. Otherwise compute the power by squaring and apply the geometric sum above.

```python
def improved(s):
    x, n = read(s)
    first, ratio = -x*x, -x*x
    count = n
    if ratio == 1:
        return count*first
    return first*(squared_power(ratio, count)-1)//(ratio-1)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving -4.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** -4 + 16 − 64 + 256 = 204.

### 069. Alternating odd powers

```math
\sum_{j=0}^{m-1} ar^j=\begin{cases}am & r=1,\\a\frac{r^m-1}{r-1}& r\ne1.\end{cases}
```

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 0.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(0, n):
        answer += multiply(-1,k)*multiply(x,2*k+1)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. Use first term a = x, ratio r = −x² and term count m = n + 1.
2. When r = 1, all m terms equal a.
3. Otherwise compute the power by squaring and apply the geometric sum above.

```python
def improved(s):
    x, n = read(s)
    first, ratio = x, -x*x
    count = n + 1
    if ratio == 1:
        return count*first
    return first*(squared_power(ratio, count)-1)//(ratio-1)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 0 contributes, giving 2.
- **Row 2** 0 + 0 + 0 + 0 = 0.
- **Row 3** -2 + 8 − 32 + 128 − 512 = -410.

### 070. Alternating triangular fractions

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    n = number(s)
    answer = 0
    for k in span(1, n):
        answer += squared_power(-1,k+1)/triangle(k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the signed numerator forward by a single multiplication.
2. Divide by the current triangular number and add.

```python
def improved(s):
    n = number(s)
    power, answer = -1, 0
    for k in span(1, n):
        power *= -1
        answer += power/triangle(k)
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 − 1/3 ≈ 0.666667.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 071. Signed weighted powers

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(1, n):
        answer += multiply(-x,k)/triangle(k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the signed numerator forward by a single multiplication.
2. Divide by the current triangular number and add.

```python
def improved(s):
    x, n = read(s)
    power, answer = 1, 0
    for k in span(1, n):
        power *= -x
        answer += power/triangle(k)
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving -2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** 2 + 4/3 + 4/3 + 8/5 ≈ 6.266667.

### 072. Signed factorial series

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(1, n):
        answer += multiply(-x,k)/fact(k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the constant or first term exactly once.
2. Advance the term by multiplying by the new numerator factors and dividing by only the new factorial factors.

```python
def improved(s):
    x, n = read(s)
    term = 1
    answer = 0
    for k in span(1, n):
        term *= (-x)/(k)
        answer += term
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving -2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** 2 + 2 + 4/3 + 2/3 = 6.

### 073. Alternating even factorial series

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 0.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(0, n):
        answer += multiply(-1,k+1)*multiply(x,2*k)/fact(2*k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the constant or first term exactly once.
2. Advance the term by multiplying by the new numerator factors and dividing by only the new factorial factors.

```python
def improved(s):
    x, n = read(s)
    term = -1
    answer = 0 + term
    for k in span(1, n):
        term *= (-x*x)/((2*k-1)*(2*k))
        answer += term
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 0 contributes, giving -1.
- **Row 2** -1 + 0 + 0 + 0 = -1.
- **Row 3** -1 + 2 − 2/3 + 4/45 − 2/315 ≈ 0.415873.

### 074. Alternating odd factorial series

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 0.
2. Evaluate each term separately and add it to the running total initialized to one.

```python
def direct(s):
    x, n = read(s)
    answer = 1
    for k in span(0, n):
        answer += multiply(-1,k+1)*multiply(x,2*k+1)/fact(2*k+1)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the constant or first term exactly once.
2. Advance the term by multiplying by the new numerator factors and dividing by only the new factorial factors.

```python
def improved(s):
    x, n = read(s)
    term = -x
    answer = 1 + term
    for k in span(1, n):
        term *= (-x*x)/((2*k)*(2*k+1))
        answer += term
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** 1 − 2 = -1.
- **Row 2** 1 + 0 + 0 + 0 + 0 = 1.
- **Row 3** 1 + 2 − 4/3 + 4/15 − 8/315 + 4/2835 ≈ 1.909347.

### 075. Power of 2

**Method 1 · Direct**  
Work estimate O(log n).

1. Start with the zeroth power, one.
2. Multiply repeatedly until reaching or passing n, then compare.

```python
def direct(s):
    n = number(s)
    v = 1
    while v < n:
        v *= 2
    return v == n

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Positive powers of two have exactly one set bit.
2. Removing the lowest set bit leaves zero.

```python
def improved(s):
    n = number(s)
    return n > 0 and (n & (n-1)) == 0

run(improved)
```

**First three examples explained**

- **Row 1** Every nonnegative power of two is positive.
- **Row 2** 2⁰ = 1.
- **Row 3** 2³⁰ = 1073741824.

### 076. Power of 3

**Method 1 · Direct**  
Work estimate O(log n).

1. Start with the zeroth power, one.
2. Multiply repeatedly until reaching or passing n, then compare.

```python
def direct(s):
    n = number(s)
    v = 1
    while v < n:
        v *= 3
    return v == n

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The largest in-range power is 3¹⁹ = 1162261467.
2. Its positive divisors are exactly the allowed powers of three.

```python
def improved(s):
    n = number(s)
    return n > 0 and 1162261467 % n == 0

run(improved)
```

**First three examples explained**

- **Row 1** Every nonnegative power of three is positive.
- **Row 2** 3⁰ = 1.
- **Row 3** 3¹⁹ = 1162261467.

## Unit 02. Basic programs

[Contents](#contents) · [Shared setup](#shared-setup)

### 077. First integers

```math
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
```

**Method 1 · Direct**  
Work estimate O(n).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    n = number(s)
    answer = 0
    for k in span(1, n):
        answer += k
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The first and last numbers sum to n + 1.
2. Pair the other ends in the same way, with the middle entry counting as half a pair when n is odd.
3. Multiply n by n + 1 and divide by two.

```python
def improved(s):
    n = number(s)
    return n*(n+1)//2

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 2 = 3.
- **Row 3** The upper bound gives 5000050000 and requires an exact integer.

### 078. Positive divisors

**Method 1 · Direct**  
Work estimate O(n).

1. Try every positive d through n.
2. Keep exactly the divisors and update the requested result.

```python
def direct(s):
    n = number(s)
    values = []
    for d in span(1, n):
        if n % d == 0:
            values.append(d)
    return values

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. For each divisor k at most √n, take its partner n/k.
2. Test the partners separately and count a square root once.
3. Reverse the large half to restore increasing order.

```python
def improved(s):
    n = number(s)
    values = []
    large = []
    k = 1
    while k*k <= n:
        if n % k == 0:
            d = k
            values.append(d)
            if k*k != n:
                d = n//k
                large.append(d)
        k += 1
    return values + rev(large)

run(improved)
```

**First three examples explained**

- **Row 1** Only 1 qualifies.
- **Row 2** The qualifying divisors are 1, 13.
- **Row 3** The 9 qualifying divisors include 1 and 36, with each listed once.

### 079. Digit count

**Method 1 · Direct**  
Work estimate O(d).

1. Write the digits to a list.
2. Walk from the front and count every digit.

```python
def direct(s):
    n = number(s)
    a = digits(n)
    v = 0
    for d in a:
        v += 1
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the units digit with a remainder.
2. Immediately count every digit, then drop the processed digit.
3. No digit list is needed.

```python
def improved(s):
    n = number(s)
    v = 0
    while n:
        d = n % 10
        v += 1
        n //= 10
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The number 7 has 1 decimal place.
- **Row 2** The number 1000 has 4 decimal places, counting all zeros.
- **Row 3** The number 90909 has 5 decimal places, counting all zeros.

### 080. Weighted powers

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(1, n):
        answer += multiply(x, k)/triangle(k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Carry the signed numerator forward by a single multiplication.
2. Divide by the current triangular number and add.

```python
def improved(s):
    x, n = read(s)
    power, answer = 1, 0
    for k in span(1, n):
        power *= x
        answer += power/triangle(k)
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** -2 + 4/3 − 4/3 + 8/5 = -0.4.

## Unit 03. Conditions, loops and dates

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [082](#082-largest-of-three) · [102](#102-next-day).

### 082. Largest of three

**Method 1 · Direct**  
Work estimate O(1).

1. Order all three numbers by insertion.
2. Read the last value.

```python
def direct(s):
    a, b, c = read(s)
    return insertion([a,b,c])[2]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Compare a and b first.
2. Compare their larger value with c, using only two comparisons.

```python
def improved(s):
    a, b, c = read(s)
    return high(high(a,b),c)

run(improved)
```

**First three examples explained**

- **Row 1** −2.5 is closer to zero than the other negative inputs.
- **Row 2** Both copies of 3 have the same maximum value.
- **Row 3** The last entry 8 exceeds both 0 and −2.

### 083. Same sign

**Method 1 · Direct**  
Work estimate O(1).

1. Check the positive pair and then the negative pair.
2. Zero cannot satisfy either condition.

```python
def direct(s):
    a, b = read(s)
    if a > 0 and b > 0:
        return True
    if a < 0 and b < 0:
        return True
    return False

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Multiply the two numbers.
2. A positive product identifies equal nonzero signs in one comparison.

```python
def improved(s):
    a, b = read(s)
    return a*b > 0

run(improved)
```

**First three examples explained**

- **Row 1** Neither zero is positive or negative.
- **Row 2** The signs of −1 and 3 differ.
- **Row 3** Both inputs are below zero.

### 084. Linear equation

**Method 1 · Direct**  
Work estimate O(1).

1. Solve for x when the coefficient is nonzero.
2. If it vanishes, check whether the remaining constant also vanishes.

```python
def direct(s):
    a, b = read(s)
    if a != 0:
        return -b/a
    if b == 0:
        return "ALL"
    return "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Handle constant equations first.
2. Return a zero root immediately when possible, saving a division in that case.

```python
def improved(s):
    a, b = read(s)
    if a == 0:
        if b == 0:
            return "ALL"
        return "NONE"
    if b == 0:
        return 0
    return -b/a

run(improved)
```

**First three examples explained**

- **Row 1** 2x − 3 = 0 gives x = 3/2.
- **Row 2** The equation becomes 5 = 0, which is impossible.
- **Row 3** The equation 0 = 0 holds for every real x.

### 085. Calendar quarter

**Method 1 · Direct**  
Work estimate O(1).

1. Remove full three-month groups.
2. Count how many groups are needed to include the month.

```python
def direct(s):
    m = number(s)
    q = 1
    while m > 3:
        q += 1
        m -= 3
    return q

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Move the month boundary to a multiple of three.
2. Integer division puts months 1–3 in the first quarter.

```python
def improved(s):
    m = number(s)
    return (m+2)//3

run(improved)
```

**First three examples explained**

- **Row 1** March ends the first quarter.
- **Row 2** April starts the second quarter.
- **Row 3** December ends the fourth quarter.

### 086. Cubes

```math
\sum_{k=1}^{n}k^3=\left(\frac{n(n+1)}2\right)^2
```

**Method 1 · Direct**  
Work estimate O(n).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    n = number(s)
    answer = 0
    for k in span(1, n):
        answer += k*k*k
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The cube sum is the square of the triangular number.
2. Multiply the two identical factors.

```python
def improved(s):
    n = number(s)
    return triangle(n)*triangle(n)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 8 = 9.
- **Row 3** The upper bound gives 25000500002500000000 and requires an exact integer.

### 087. First sum above a threshold

**Method 1 · Direct**  
Work estimate O(√n).

1. Accumulate consecutive numbers until the bound is crossed.
2. Keep the first index above the limit.

```python
def direct(s):
    n = number(s)
    k, acc = 0, 0
    while not (acc > n):
        k += 1
        acc += k
    return k

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. The partial sums grow strictly.
2. Search by halving the index interval and distinguish equality from a strict crossing.

```python
def improved(s):
    n = number(s)
    lo, hi = 0, n+1
    while lo < hi:
        k = (lo+hi)//2
        if triangle(k) > n:
            hi = k
        else:
            lo = k+1
    return lo

run(improved)
```

**First three examples explained**

- **Row 1** The first term 1 exceeds 0.
- **Row 2** The third partial sum equals 6, so the fourth term is required.
- **Row 3** The sums through 140 and 141 are 9870 and 10011.

### 088. Uppercase interval

**Method 1 · Direct**  
Work estimate O(1).

1. Visit every English capital.
2. Copy letters lying inside the interval.

```python
def direct(s):
    a, b = s.split()
    alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    out = ""
    for c in alphabet:
        if a <= c <= b:
            out += c
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Start copying at the first endpoint.
2. Stop immediately on the final letter, even if the endpoints agree.

```python
def improved(s):
    a, b = s.split()
    alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    out = ""
    started = False
    for c in alphabet:
        if c == a:
            started = True
        if started:
            out += c
        if c == b:
            break
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Only `Z` is in the output.
- **Row 2** There are 4 items, beginning with `D` and ending with `G`.
- **Row 3** There are 26 items, beginning with `A` and ending with `Z`.

### 089. Odd sum below n

**Method 1 · Direct**  
Work estimate O(n).

1. Visit positive odd numbers in steps of two.
2. Stop before n.

```python
def direct(s):
    n = number(s)
    answer = 0
    k = 1
    while k < n:
        answer += k
        k += 2
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Exactly ⌊n/2⌋ positive odd numbers are below n.
2. Their sum is the square of that count.

```python
def improved(s):
    n = number(s)
    k = n//2
    return k*k

run(improved)
```

**First three examples explained**

- **Row 1** There is no positive odd integer below 1.
- **Row 2** 1 + 3 + 5 = 9.
- **Row 3** The endpoint 7 is excluded, leaving the same three terms.

### 090. Strict sum limit

**Method 1 · Direct**  
Work estimate O(√n).

1. Accumulate consecutive numbers until the bound is crossed.
2. Step back one index for strict inequality.

```python
def direct(s):
    n = number(s)
    k, acc = 0, 0
    while not (acc >= n):
        k += 1
        acc += k
    return k-1

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. The partial sums grow strictly.
2. Search by halving the index interval and distinguish equality from a strict crossing.

```python
def improved(s):
    n = number(s)
    lo, hi = 0, n+1
    while lo < hi:
        k = (lo+hi)//2
        if triangle(k) >= n:
            hi = k
        else:
            lo = k+1
    return lo-1

run(improved)
```

**First three examples explained**

- **Row 1** The smallest positive sum is 1, which fails the strict bound.
- **Row 2** 1 + 2 = 3 qualifies, while 1 + 2 + 3 = 6 is excluded.
- **Row 3** 6 is below 7, but adding 4 gives 10.

### 091. Odd integers below a limit

**Method 1 · Direct**  
Work estimate O(n).

1. Scan all smaller positive values.
2. Append each permitted odd value.

```python
def direct(s):
    n = number(s)
    a = []
    for k in span(1,n-1):
        if k % 2 == 1:
            a.append(k)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at one and advance by two.
2. No parity test is necessary.

```python
def improved(s):
    n = number(s)
    a = []
    k = 1
    while k < n:
        a.append(k)
        k += 2
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The requested interval has no matching items.
- **Row 2** There are 4 items, beginning with `1` and ending with `7`.
- **Row 3** There are 50 items, beginning with `1` and ending with `99`.

### 092. Greatest common divisor

**Method 1 · Direct**  
Work estimate O(√m).

1. Check divisors of the smaller input in pairs.
2. Retain the largest factor shared by both inputs.

```python
def direct(s):
    a, b = read(s)
    g = trial_divisor(a, b)
    return g

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log m).

1. Replace the pair (a, b) by (b, a mod b) as long as b is nonzero.
2. The last nonzero value of a is the greatest common divisor.

```python
def improved(s):
    a, b = read(s)
    g = divisor(a, b)
    return g

run(improved)
```

**First three examples explained**

- **Row 1** The only divisor of 1 is 1.
- **Row 2** Both numbers have 14 as their greatest divisor.
- **Row 3** The common factors are 1, 2, 3 and 6.

### 093. Primality

**Method 1 · Direct**  
Work estimate O(√n).

1. Reject numbers below two.
2. Check every possible small factor up to the square root.

```python
def direct(s):
    n = number(s)
    if n < 2:
        return False
    d = 2
    while d*d <= n:
        if n % d == 0:
            return False
        d += 1
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. Check two separately.
2. Skip all larger even factors and stop as soon as an odd divisor works.

```python
def improved(s):
    n = number(s)
    return prime(n)

run(improved)
```

**First three examples explained**

- **Row 1** −3 is below 2.
- **Row 2** 2 has exactly two distinct positive divisors.
- **Row 3** 121 = 11², so 11 divides it.

### 094. Odd integers below a limit with exclusions

**Method 1 · Direct**  
Work estimate O(n).

1. Scan all smaller positive values.
2. Append each permitted odd value.

```python
def direct(s):
    n = number(s)
    a = []
    for k in span(1,n-1):
        if k % 2 == 1 and k != 5 and k != 7 and k != 93:
            a.append(k)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at one and advance by two.
2. No parity test is necessary.
3. Skip the three excluded values.

```python
def improved(s):
    n = number(s)
    a = []
    k = 1
    while k < n:
        if k != 5 and k != 7 and k != 93:
            a.append(k)
        k += 2
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The requested interval has no matching items.
- **Row 2** There are 2 items, beginning with `1` and ending with `3`.
- **Row 3** There are 47 items, beginning with `1` and ending with `99`.

### 095. Remove negative signs

**Method 1 · Direct**  
Work estimate O(1).

1. Create a new list.
2. Append each magnitude in order.

```python
def direct(s):
    v = read(s)
    out = []
    for x in v:
        out.append(mag(x))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Inspect the original three cells.
2. Change only negatives, eliminating the output buffer.

```python
def improved(s):
    v = read(s)
    for k in span(0, 2):
        if v[k] < 0:
            v[k] = -v[k]
    return v

run(improved)
```

**First three examples explained**

- **Row 1** All three fields are already nonnegative and stay unchanged.
- **Row 2** The negative fields become positive. The three magnitudes in order are `2 3 4.5`.
- **Row 3** All three fields are already nonnegative and stay unchanged.

### 096. Piecewise function

**Method 1 · Direct**  
Work estimate O(1).

1. Choose the branch at five.
2. Evaluate the three terms separately.

```python
def direct(s):
    x = number(s)
    if x >= 5:
        return 2*x*x+5*x+9
    return -2*x*x+4*x-9

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Choose the same branch, including equality.
2. Factor out x to remove a multiplication.

```python
def improved(s):
    x = number(s)
    if x >= 5:
        return (2*x+5)*x+9
    return (4-2*x)*x-9

run(improved)
```

**First three examples explained**

- **Row 1** 4.99 lies below the cutoff, so the negative quadratic applies.
- **Row 2** At x = 5 the upper branch gives 50 + 25 + 9 = 84.
- **Row 3** At x = 6 the upper branch gives 72 + 30 + 9 = 111.

### 097. Triangle by sides

**Method 1 · Direct**  
Work estimate O(1).

1. Sort the lengths.
2. Check the triangle inequality, equalities and the squared-side relation.

```python
def direct(s):
    a,b,c = read(s)
    sides = insertion([a,b,c])
    return classify(sides[0],sides[1],sides[2])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Move only the longest side to c.
2. Classify with the same tests and leave the other sides unordered.

```python
def improved(s):
    a,b,c = read(s)
    if a > c:
        a, c = c, a
    if b > c:
        b, c = c, b
    return classify(a,b,c)

run(improved)
```

**First three examples explained**

- **Row 1** 1 + 2 equals the longest side, leaving zero area.
- **Row 2** 3² + 4² = 5².
- **Row 3** All three side lengths equal 2.

### 098. Two linear equations

```math
D=ae-bd,\qquad x=\frac{ce-bf}{D},\quad y=\frac{af-cd}{D}\quad(D\ne0)
```

**Method 1 · Direct**  
Work estimate O(1).

1. Choose a nonzero pivot and eliminate x.
2. Solve for y and back-substitute, checking whether the reduced equation is inconsistent.

```python
def direct(s):
    a,b,c,d,e,f = read(s)
    if a == 0:
        a,b,c,d,e,f = d,e,f,a,b,c
    if a == 0:
        return system(0,b,c,0,e,f)
    left, right = a*e-d*b, a*f-d*c
    if left == 0:
        if right == 0:
            return "MANY"
        return "NONE"
    y = Q(right, left)
    return [(c-b*y)/a, y]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Form the determinant and two numerators.
2. Use the singular-system checks before dividing either coordinate.

```python
def improved(s):
    a,b,c,d,e,f = read(s)
    return system(a,b,c,d,e,f)

run(improved)
```

**First three examples explained**

- **Row 1** x = 2 and y = 1 give both the required sum and difference.
- **Row 2** The first equation requires 0 = 1.
- **Row 3** The second equation doubles every term in the first.

### 099. Three values in order

**Method 1 · Direct**  
Work estimate O(1).

1. Make two adjacent comparison passes.
2. Each swap sends the larger value right.

```python
def direct(s):
    a,b,c = read(s)
    for j in span(1,2):
        if a > b:
            a,b = b,a
        if b > c:
            b,c = c,b
    return [a,b,c]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Order the first pair, then check the last pair.
2. Recheck the first pair only if the second swap changed it.

```python
def improved(s):
    a,b,c = read(s)
    if a > b:
        a,b = b,a
    if b > c:
        b,c = c,b
        if a > b:
            a,b = b,a
    return [a,b,c]

run(improved)
```

**First three examples explained**

- **Row 1** The smallest value is 1 and the largest is 1. Equal values retain their multiplicities.
- **Row 2** The smallest value is 1 and the largest is 3. Equal values retain their multiplicities.
- **Row 3** The smallest value is -3.2 and the largest is 1. Equal values retain their multiplicities.

### 100. Quadratic equation

```math
\Delta=b^2-4ac,\qquad x_{1,2}=\frac{-b\pm\sqrt{\Delta}}{2a}\quad(a\ne0,\ \Delta\ge0)
```

**Method 1 · Direct**  
Work estimate O(1).

1. Reduce a zero leading coefficient to a line.
2. Check the discriminant and use the two quadratic roots in increasing order.

```python
def direct(s):
    a, b, c = read(s)
    if a == 0:
        return linear(b, c)
    d = b*b-4*a*c
    if d < 0:
        return "NONE"
    if d == 0:
        return -b/(2*a)
    x = (-b-root(d))/(2*a)
    y = (-b+root(d))/(2*a)
    return ordered_pair(x, y)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Evaluate the square root once.
2. Use the sign of b to avoid subtracting nearly equal values, then use the product of the roots.

```python
def improved(s):
    a, b, c = read(s)
    if a == 0:
        return linear(b, c)
    d = b*b-4*a*c
    if d < 0:
        return "NONE"
    if d == 0:
        return -b/(2*a)
    r = newton(d)
    if b >= 0:
        q = -(b+r)/2
    else:
        q = -(b-r)/2
    return ordered_pair(q/a, c/q)

run(improved)
```

**First three examples explained**

- **Row 1** The leading zero leaves 2x + 4 = 0.
- **Row 2** Every coefficient vanishes.
- **Row 3** The factors are 2x + 1 and x + 1.

### 101. Days in a month

**Method 1 · Direct**  
Work estimate O(1).

1. Advance through the target month using the month-length table.
2. Stop at its last day.

```python
def direct(s):
    m,y = read(s)
    d = 1
    while d < 31 and d < month_days(m,y):
        d += 1
    return d

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Treat February separately.
2. The parity pattern of long and short months flips after July.

```python
def improved(s):
    m,y = read(s)
    if m == 2:
        return 28 + leap(y)
    if m <= 7:
        return 30 + m%2
    return 31 - m%2

run(improved)
```

**First three examples explained**

- **Row 1** 1900 is divisible by 100 but not by 400.
- **Row 2** 2000 is divisible by 400, so February has 29 days.
- **Row 3** April has 30 days.

### 102. Next day

**Method 1 · Direct**  
Work estimate O(log y).

1. Convert the date to an absolute day.
2. Shift by one and locate its year and month again.

```python
def direct(s):
    v = read(s)
    return from_day(serial(v)+(1),True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Change the day directly.
2. Move across a month or year boundary only when the new day is outside its month.

```python
def improved(s):
    v = read(s)
    return move_day(v[0],v[1],v[2],1)

run(improved)
```

**First three examples explained**

- **Row 1** February 29 follows February 28 in 2024.
- **Row 2** 1900 has no leap day, so March begins immediately.
- **Row 3** The last day of a year is followed by January 1.

### 103. Previous day

**Method 1 · Direct**  
Work estimate O(log y).

1. Convert the date to an absolute day.
2. Shift by one and locate its year and month again.

```python
def direct(s):
    v = read(s)
    return from_day(serial(v)+(-1),True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Change the day directly.
2. Move across a month or year boundary only when the new day is outside its month.

```python
def improved(s):
    v = read(s)
    return move_day(v[0],v[1],v[2],-1)

run(improved)
```

**First three examples explained**

- **Row 1** February 2024 ends on the 29th.
- **Row 2** February 2023 ends on the 28th.
- **Row 3** The previous date is December 31 of the previous year.

### 104. Day of year

**Method 1 · Direct**  
Work estimate O(m).

1. Add the lengths of all preceding months.
2. Include the day inside the current month.

```python
def direct(s):
    d,m,y = read(s)
    for k in span(1,m-1):
        d += month_days(k,y)
    return d

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Look up the cumulative offset for the month.
2. Correct dates after February in leap years.

```python
def improved(s):
    d,m,y = read(s)
    return day_in_year(d,m,y)

run(improved)
```

**First three examples explained**

- **Row 1** January 1 counts as day 1.
- **Row 2** 31 + 29 = 60.
- **Row 3** The leap year has 366 days.

### 105. Read a 2-digit number

**Method 1 · Direct**  
Work estimate O(1).

1. Remove hundreds and tens by repeated subtraction.
2. Spell each nonzero group, handling numbers below twenty as units.

```python
def direct(s):
    n = number(s)
    return spell(n,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Separate each group with one division and remainder.
2. Use the same vocabulary and preserve a negative sign as a word.

```python
def improved(s):
    n = number(s)
    return spell(n,True)

run(improved)
```

**First three examples explained**

- **Row 1** The magnitude is 11. The spelling has 1 word.
- **Row 2** The magnitude is 20. The spelling has 1 word.
- **Row 3** The magnitude is 99. The first word gives the negative sign.

### 106. Read a 3-digit number

**Method 1 · Direct**  
Work estimate O(1).

1. Remove hundreds and tens by repeated subtraction.
2. Spell each nonzero group, handling numbers below twenty as units.

```python
def direct(s):
    n = number(s)
    return spell(n,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Separate each group with one division and remainder.
2. Use the same vocabulary and preserve a negative sign as a word.

```python
def improved(s):
    n = number(s)
    return spell(n,True)

run(improved)
```

**First three examples explained**

- **Row 1** The magnitude is 100. The spelling has 2 words.
- **Row 2** The magnitude is 105. The spelling has 3 words.
- **Row 3** The magnitude is 819. The first word gives the negative sign.

### 107. Real nth root

**Method 1 · Direct**  
Work estimate O(55 log n).

1. Check the sign and scale the magnitude.
2. Bisect an interval containing the nonnegative root, then restore the sign.

```python
def direct(s):
    a,b = s.split()
    x,n = number(a),number(b)
    if x < 0 and n%2 == 0:
        return "NONE"
    return sign(x)*root(mag(x),n)

run(direct)
```

**Method 2 · Improved**  
Work estimate iterations × log n.

1. Scale into a small interval.
2. Reuse the current estimate in Newton’s update until the change is negligible.

```python
def improved(s):
    a,b = s.split()
    x,n = number(a),number(b)
    if x < 0 and n%2 == 0:
        return "NONE"
    return sign(x)*newton(mag(x),n)

run(improved)
```

**First three examples explained**

- **Row 1** (−2)³ = −8.
- **Row 2** A real square cannot equal −4.
- **Row 3** The seventh power of 0 is 0.

### 108. Signed exponent

**Method 1 · Direct**  
Work estimate O(|n|).

1. Check the zero cases.
2. Multiply the base once per unit of the absolute exponent and invert a negative power.

```python
def direct(s):
    x,n = read(s)
    if x == 0 and n <= 0:
        return "UNDEFINED"
    p = multiply(x,mag(n))
    if n < 0:
        return Q(1,p)
    return p

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log |n|).

1. Accumulate the factors for odd bits.
2. Halve the exponent after each square, then take a reciprocal if needed.

```python
def improved(s):
    x,n = read(s)
    if x == 0 and n <= 0:
        return "UNDEFINED"
    p = squared_power(x,mag(n))
    if n < 0:
        return Q(1,p)
    return p

run(improved)
```

**First three examples explained**

- **Row 1** 2⁻³ = 1/8 = 0.125.
- **Row 2** The specification declares 0⁰ undefined here.
- **Row 3** (−3)³ = −27.

### 109. Multiplication table

**Method 1 · Direct**  
Work estimate 55 per row.

1. Construct each cell by adding the row value k times.
2. Restart with zero at every column.

```python
def direct(s):
    a,b = read(s)
    out = []
    for x in span(a,b):
        row = []
        for k in span(1,10):
            row.append(multiply_by_addition(x,k))
        out.append(row)
    return rows(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate 10 per row.

1. Keep the preceding multiple.
2. Add x once for each new cell, cutting 55 additions per row to ten.

```python
def improved(s):
    a,b = read(s)
    out = []
    for x in span(a,b):
        row, v = [], 0
        for k in span(1,10):
            v += x
            row.append(v)
        out.append(row)
    return rows(out)

run(improved)
```

**First three examples explained**

- **Row 1** The output has 1 row with 10 products per row.
- **Row 2** The output has 2 rows with 10 products per row.
- **Row 3** The output has 1 row with 10 products per row.

### 110. Banknote combinations

**Method 1 · Direct**  
Work estimate O(t³).

1. Try every feasible count for each denomination.
2. Output only triples that give the requested total.

```python
def direct(s):
    t = number(s)
    out = []
    for a in span(0,t):
        for b in span(0,t//2):
            for c in span(0,t//5):
                if a+2*b+5*c == t:
                    out.append([a,b,c])
    return rows(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(t + output).

1. Fix the first count.
2. Since twice three leaves remainder one modulo five, start b at the first valid remainder and step by five.

```python
def improved(s):
    t = number(s)
    out = []
    for a in span(0,t):
        rest = t-a
        b = (3*rest)%5
        while 2*b <= rest:
            out.append([a,b,(rest-2*b)//5])
            b += 5
    return rows(out)

run(improved)
```

**First three examples explained**

- **Row 1** Exactly one triple uses no notes.
- **Row 2** The two possibilities are two one-unit notes or one two-unit note.
- **Row 3** A single five-unit note and three combinations of smaller notes give four answers.

### 111. Four triangle patterns

**Method 1 · Direct**  
Work estimate O(hw).

1. Find the left and right endpoints for each row.
2. Test each cell against them and the requested fill.

```python
def direct(s):
    v = s.split()
    h = number(v[0])
    type_code, fill = v[1],v[2]
    w = h
    if type_code == "C":
        w = 2*h-1
    return shape(h,w,type_code,fill,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(hw).

1. Compute each row’s width.
2. Assemble its margin, border and interior as runs, avoiding a branch for each cell.

```python
def improved(s):
    v = s.split()
    h = number(v[0])
    type_code, fill = v[1],v[2]
    w = h
    if type_code == "C":
        w = 2*h-1
    return shape(h,w,type_code,fill,True)

run(improved)
```

**First three examples explained**

- **Row 1** The output has 1 row with 1 character per row.
- **Row 2** The output has 4 rows with 7 character positions per row.
- **Row 3** The output has 3 rows with 3 character positions per row.

### 112. Rectangle patterns

**Method 1 · Direct**  
Work estimate O(hw).

1. Find the left and right endpoints for each row.
2. Test each cell against them and the requested fill.

```python
def direct(s):
    r,c,fill = s.split()
    h,w = number(r),number(c)
    type_code = "R"
    return shape(h,w,type_code,fill,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(hw).

1. Compute each row’s width.
2. Assemble its margin, border and interior as runs, avoiding a branch for each cell.

```python
def improved(s):
    r,c,fill = s.split()
    h,w = number(r),number(c)
    type_code = "R"
    return shape(h,w,type_code,fill,True)

run(improved)
```

**First three examples explained**

- **Row 1** The output has 1 row with 4 character positions per row.
- **Row 2** The output has 3 rows with 4 character positions per row.
- **Row 3** The output has 2 rows with 3 character positions per row.

### 113. Sine in radians

```math
\sin x=\sum_{k=0}^{\infty}\frac{(-1)^kx^{2k+1}}{(2k+1)!}
```

**Method 1 · Direct**  
Work estimate O(k²).

1. Reduce x to a single turn.
2. Add sixteen alternating odd powers, computing the power and factorial independently.

```python
def direct(s):
    x = number(s)
    x = (x+PI)%(2*PI)-PI
    ans = 0
    for j in span(0,15):
        k = 2*j+1
        ans += multiply(-1,j)*multiply(x,k)/fact(k)
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(k).

1. Obtain the next term from the last by multiplying by −x² and dividing by the next two integers.
2. Stop when the change is tiny.

```python
def improved(s):
    x = number(s)
    return sine(x)

run(improved)
```

**First three examples explained**

- **Row 1** The sine of zero is zero.
- **Row 2** −1.57 is close to −π/2 and the sine rounds to −1.
- **Row 3** The input is in radians. Its sine rounds to 0.82688.

## Unit 04. Functions

[Contents](#contents) · [Shared setup](#shared-setup)

### 115. Student average

**Method 1 · Direct**  
Work estimate O(1).

1. Add each mark and count the values.
2. Divide the sum by the count.

```python
def direct(s):
    name, marks = s.splitlines()
    v = read(marks)
    return rows([name, total(v)/size(v)])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. There are exactly two marks.
2. Add them directly and divide by two without a separate count.

```python
def improved(s):
    name, marks = s.splitlines()
    a,b = read(marks)
    return rows([name,(a+b)/2])

run(improved)
```

**First three examples explained**

- **Row 1** Both marks are zero, so their mean is zero.
- **Row 2** Both marks equal the maximum.
- **Row 3** (5.5 + 8)/2 = 6.75.

### 116. First integers

```math
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}
```

**Method 1 · Direct**  
Work estimate O(n).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    n = number(s)
    answer = 0
    for k in span(1, n):
        answer += k
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The first and last numbers sum to n + 1.
2. Pair the other ends in the same way, with the middle entry counting as half a pair when n is odd.
3. Multiply n by n + 1 and divide by two.

```python
def improved(s):
    n = number(s)
    return n*(n+1)//2

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 2 = 3.
- **Row 3** The upper bound gives 5000050000 and requires an exact integer.

### 117. Powers of x

```math
\sum_{j=0}^{m-1} ar^j=\begin{cases}am & r=1,\\a\frac{r^m-1}{r-1}& r\ne1.\end{cases}
```

**Method 1 · Direct**  
Work estimate O(n²).

1. Start at index 1.
2. Evaluate each term separately and add it to the running total.

```python
def direct(s):
    x, n = read(s)
    answer = 0
    for k in span(1, n):
        answer += multiply(x, k)
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. Use first term a = x, ratio r = x and term count m = n.
2. When r = 1, all m terms equal a.
3. Otherwise compute the power by squaring and apply the geometric sum above.

```python
def improved(s):
    x, n = read(s)
    first, ratio = x, x
    count = n
    if ratio == 1:
        return count*first
    return first*(squared_power(ratio, count)-1)//(ratio-1)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** -2 + 4 − 8 + 16 = 10.

### 118. Function versions

**Method 1 · Direct**  
Work estimate 32 checks + call.

1. Read the problem number, then check the possible IDs in order.
2. Send the remaining input to its direct function.

```python
def direct(s):
    k,data = s.split("\n",1)
    k = number(k)
    if k == 82:
        return ex82_direct(data)
    if k == 83:
        return ex83_direct(data)
    if k == 84:
        return ex84_direct(data)
    if k == 85:
        return ex85_direct(data)
    if k == 86:
        return ex86_direct(data)
    if k == 87:
        return ex87_direct(data)
    if k == 88:
        return ex88_direct(data)
    if k == 89:
        return ex89_direct(data)
    if k == 90:
        return ex90_direct(data)
    if k == 91:
        return ex91_direct(data)
    if k == 92:
        return ex92_direct(data)
    if k == 93:
        return ex93_direct(data)
    if k == 94:
        return ex94_direct(data)
    if k == 95:
        return ex95_direct(data)
    if k == 96:
        return ex96_direct(data)
    if k == 97:
        return ex97_direct(data)
    if k == 98:
        return ex98_direct(data)
    if k == 99:
        return ex99_direct(data)
    if k == 100:
        return ex100_direct(data)
    if k == 101:
        return ex101_direct(data)
    if k == 102:
        return ex102_direct(data)
    if k == 103:
        return ex103_direct(data)
    if k == 104:
        return ex104_direct(data)
    if k == 105:
        return ex105_direct(data)
    if k == 106:
        return ex106_direct(data)
    if k == 107:
        return ex107_direct(data)
    if k == 108:
        return ex108_direct(data)
    if k == 109:
        return ex109_direct(data)
    if k == 110:
        return ex110_direct(data)
    if k == 111:
        return ex111_direct(data)
    if k == 112:
        return ex112_direct(data)
    if k == 113:
        return ex113_direct(data)

run(direct)
```

**Method 2 · Improved**  
Work estimate one lookup + call.

1. Store the improved functions in order.
2. Subtract 82 from the ID to select its slot with a single lookup, after constructing the table.

```python
def improved(s):
    k,data = s.split("\n",1)
    k = number(k)
    choices = [
        ex82_improved, ex83_improved, ex84_improved, ex85_improved,
        ex86_improved, ex87_improved, ex88_improved, ex89_improved,
        ex90_improved, ex91_improved, ex92_improved, ex93_improved,
        ex94_improved, ex95_improved, ex96_improved, ex97_improved,
        ex98_improved, ex99_improved, ex100_improved, ex101_improved,
        ex102_improved, ex103_improved, ex104_improved, ex105_improved,
        ex106_improved, ex107_improved, ex108_improved, ex109_improved,
        ex110_improved, ex111_improved, ex112_improved, ex113_improved,
    ]
    return choices[k-82](data)

run(improved)
```

**First three examples explained**

- **Row 1** Exercise 85 receives `12` and returns `4`.
- **Row 2** Exercise 93 receives `1` and returns `0`.
- **Row 3** Exercise 102 receives `31 12 2023` and returns `1 1 2024`.

### 119. Primes below n

**Method 1 · Direct**  
Work estimate O(n√n).

1. Check each candidate independently.
2. Append only the values that have no small divisor.

```python
def direct(s):
    n = number(s)
    a = []
    for k in span(2,n-1):
        if prime(k):
            a.append(k)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log log n).

1. Mark multiples of each prime starting at its square.
2. Read the surviving positions strictly below n.

```python
def improved(s):
    n = number(s)
    flags = sieve(n)
    a = []
    for k in span(2,n-1):
        if flags[k]:
            a.append(k)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** No positive prime is below 1.
- **Row 2** 2 and 3 are the only primes below 4.
- **Row 3** 17 itself is excluded.

### 120. Nonnegative perfect squares below n

**Method 1 · Direct**  
Work estimate O(n log n).

1. Test each number below n for an exact square root.
2. Include zero.

```python
def direct(s):
    n = number(s)
    a = []
    for k in span(0,n-1):
        if is_square(k):
            a.append(k)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(√n).

1. Generate successive squares directly.
2. Stop on equality because the upper bound is open.

```python
def improved(s):
    n = number(s)
    a, k = [], 0
    while k*k < n:
        a.append(k*k)
        k += 1
    return a

run(improved)
```

**First three examples explained**

- **Row 1** 0² is strictly below 1.
- **Row 2** The bound excludes 2² = 4.
- **Row 3** The largest qualifying square is 4² = 16.

## Unit 05. One-dimensional arrays

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [122](#122-maximum-value) · [142](#142-minimum-value) · [162](#162-product-of-neighbors) · [182](#182-opposite-sign-neighbors) · [203](#203-tens-digit-five) · [223](#223-prime-count) · [243](#243-prime-value) · [263](#263-order-within-signs) · [283](#283-reverse-the-array) · [303](#303-longest-positive-subarray).

### 122. Maximum value

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each entry.
2. From the saved candidates choose the largest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        candidates.append([x, x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score > best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the largest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        score = x
        if best is None or score > best:
            best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only position 1 qualifies. It holds 0.
- **Row 2** Positions 1, 2, 3 qualify with values -1.5, -3, -1.5, respectively.
- **Row 3** Positions 1, 2, 3, 4, 5 qualify with values 2.5, 0, -2, 2.5, 1, respectively.

### 123. First minimum position

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each entry.
2. From the saved candidates choose the smallest score and return its position.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        candidates.append([x, j+1])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score < best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the smallest qualifying score in one pass.
2. Replace the saved position only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        score = x
        if best is None or score < best:
            best, answer = score, j+1
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only position 1 qualifies. It holds 5.
- **Row 2** Positions 1, 2, 3 qualify with values -1, 0, -1, respectively.
- **Row 3** Positions 1, 2, 3 qualify with values 3, 1, 0, respectively.

### 124. Even below 2004

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the even below 2004 task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x%2 == 0 and x < 2004)
    for ok in kept:
        if ok:
            return True
    return False

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Perform the same test during the scan.
2. Return true on the first match.
3. If the loop ends, no entry qualified.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0 and x < 2004:
            return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** 2004 is even but equals the excluded limit.
- **Row 2** 2002 is even and smaller than 2004.
- **Row 3** Both −2 and zero meet both conditions.

### 125. Primes below 100

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the primes below 100 task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x < 100 and prime(x):
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Perform the same test during the scan.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if x < 100 and prime(x):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 1 qualifies. It holds 97.
- **Row 3** Positions 1, 2 qualify with values 2, 2, respectively.

### 126. Negative sum

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the negative sum task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** The selected values are -1.5, -3, -1.5, giving a total of -6.
- **Row 3** The selected value is -2, giving a total of -2.

### 127. Decimal ordering

**Method 1 · Direct**  
Work estimate O(n²).

1. Take the eligible entries in input order.
2. Insert each into a sorted prefix by shifting larger entries.

```python
def direct(s):
    a,n = array(s)
    order_slots(a,every,False,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the selected values into halves.
2. Recursively order and merge each half, then write the ordered values back to their allowed positions.

```python
def improved(s):
    a,n = array(s)
    order_slots(a,every,False,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** The values change at positions 1, 2. The first change is -1.5 to -3.
- **Row 3** The values change at positions 1, 3, 5. The first change is 2.5 to -2.

### 128. Read decimals

**Method 1 · Direct**  
Work estimate O(n).

1. Allocate a second array.
2. Copy each input into the next free position.

```python
def direct(s):
    a,n = array(s)
    out = []
    for x in a:
        out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The parsed array already has the required order.
2. Return it directly, avoiding another array and copy.

```python
def improved(s):
    a,n = array(s)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The output traversal visits 1 entry.
- **Row 2** The output traversal visits 3 entries. It begins at -1.5 and ends at -1.5.
- **Row 3** The output traversal visits 5 entries. It begins at 2.5 and ends at 1.

### 129. Read integers

**Method 1 · Direct**  
Work estimate O(n).

1. Allocate a second array.
2. Copy each input into the next free position.

```python
def direct(s):
    a,n = array(s)
    out = []
    for x in a:
        out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The parsed array already has the required order.
2. Return it directly, avoiding another array and copy.

```python
def improved(s):
    a,n = array(s)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The output traversal visits 1 entry.
- **Row 2** The output traversal visits 3 entries. It begins at -3 and ends at -3.
- **Row 3** The output traversal visits 5 entries. It begins at 5 and ends at 1.

### 130. Write decimals

**Method 1 · Direct**  
Work estimate O(n).

1. Allocate a second array.
2. Copy each input into the next free position.

```python
def direct(s):
    a,n = array(s)
    out = []
    for x in a:
        out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The parsed array already has the required order.
2. Return it directly, avoiding another array and copy.

```python
def improved(s):
    a,n = array(s)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The output traversal visits 1 entry.
- **Row 2** The output traversal visits 3 entries. It begins at -1.5 and ends at -1.5.
- **Row 3** The output traversal visits 5 entries. It begins at 2.5 and ends at 1.

### 131. Write integers

**Method 1 · Direct**  
Work estimate O(n).

1. Allocate a second array.
2. Copy each input into the next free position.

```python
def direct(s):
    a,n = array(s)
    out = []
    for x in a:
        out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The parsed array already has the required order.
2. Return it directly, avoiding another array and copy.

```python
def improved(s):
    a,n = array(s)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The output traversal visits 1 entry.
- **Row 2** The output traversal visits 3 entries. It begins at -3 and ends at -3.
- **Row 3** The output traversal visits 5 entries. It begins at 5 and ends at 1.

### 132. Even entries

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the even entries task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x%2 == 0)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Positions 1, 2, 3 qualify with values -2, 0, 4, respectively.
- **Row 3** Positions 2, 4, 5 qualify with values 8, 6, 4, respectively.

### 133. Negative positions

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the negative positions task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x < 0)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required position immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Positions 1, 2, 3 qualify with values -1.5, -3, -1.5, respectively.
- **Row 3** Only position 3 qualifies. It holds -2.

### 134. Maximum value

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each entry.
2. From the saved candidates choose the largest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        candidates.append([x, x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score > best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the largest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        score = x
        if best is None or score > best:
            best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is 0 and first occurs at position 1.
- **Row 2** The selected value is -1.5 and first occurs at position 1.
- **Row 3** The selected value is 2.5 and first occurs at position 1.

### 135. First positive entry

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each positive entry.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first positive entry encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 1.5.
- **Row 3** Positions 3, 4 qualify with values 4, 1, respectively.

### 136. Last even entry

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each even entry.
2. From the saved candidates choose the last candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[-1][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the right end.
2. Return immediately at the first even entry encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in back(n-1,0):
        x = a[j]
        if x%2 == 0:
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Positions 1, 2, 3 qualify with values -2, 0, 4, respectively.
- **Row 3** Positions 2, 4, 5 qualify with values 8, 6, 4, respectively.

### 137. Smallest entry position

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each entry.
2. From the saved candidates choose the smallest score and return its position.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        candidates.append([x, j+1])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score < best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the smallest qualifying score in one pass.
2. Replace the saved position only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        score = x
        if best is None or score < best:
            best, answer = score, j+1
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is 0 and first occurs at position 1.
- **Row 2** The selected value is -3 and first occurs at position 2.
- **Row 3** The selected value is -2 and first occurs at position 3.

### 138. First even entry position

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each even entry.
2. From the saved candidates choose the first candidate and return its position.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            candidates.append([x, j+1])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first even entry encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            return j+1
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Positions 1, 2, 3 qualify with values -2, 0, 4, respectively.
- **Row 3** Positions 2, 4, 5 qualify with values 8, 6, 4, respectively.

### 139. Last perfect number position

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each perfect number.
2. From the saved candidates choose the last candidate and return its position.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if perfect(x):
            candidates.append([x, j+1])
    if not candidates:
        return -1
    return candidates[-1][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the right end.
2. Return immediately at the first perfect number encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in back(n-1,0):
        x = a[j]
        if perfect(x):
            return j+1
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 6.
- **Row 3** Positions 1, 2, 4 qualify with values 28, 6, 28, respectively.

### 140. Smallest positive entry

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each positive entry.
2. From the saved candidates choose the smallest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            candidates.append([x, x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score < best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the smallest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            score = x
            if best is None or score < best:
                best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 1.5.
- **Row 3** Positions 2, 3, 4 qualify with values 4, 1, 1, respectively.

### 141. Smallest positive entry position

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each positive entry.
2. From the saved candidates choose the smallest score and return its position.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            candidates.append([x, j+1])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score < best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the smallest qualifying score in one pass.
2. Replace the saved position only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            score = x
            if best is None or score < best:
                best, answer = score, j+1
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 1.5.
- **Row 3** Positions 2, 3, 4 qualify with values 4, 1, 1, respectively.

### 142. Minimum value

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each entry.
2. From the saved candidates choose the smallest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        candidates.append([x, x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score < best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the smallest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        score = x
        if best is None or score < best:
            best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** Only position 1 qualifies. It holds 0.
- **Row 2** Positions 1, 2, 3 qualify with values -1.5, -3, -1.5, respectively.
- **Row 3** Positions 1, 2, 3, 4, 5 qualify with values 2.5, 0, -2, 2.5, 1, respectively.

### 143. First even entry

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each even entry.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first even entry encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Positions 1, 2, 3 qualify with values -2, 0, 4, respectively.
- **Row 3** Positions 2, 4, 5 qualify with values 8, 6, 4, respectively.

### 144. First prime

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each prime.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first prime encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 2.
- **Row 3** Positions 2, 3, 4, 5 qualify with values 3, 2, 3, 11, respectively.

### 145. First perfect number

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each perfect number.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if perfect(x):
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first perfect number encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if perfect(x):
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 6.
- **Row 3** Positions 1, 2, 4 qualify with values 28, 6, 28, respectively.

### 146. First negative entry

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each negative entry.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first negative entry encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Positions 1, 2, 3 qualify with values -1.5, -3, -1.5, respectively.
- **Row 3** Only position 3 qualifies. It holds -2.

### 147. Last positive entry

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each positive entry.
2. From the saved candidates choose the last candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[-1][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the right end.
2. Return immediately at the first positive entry encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in back(n-1,0):
        x = a[j]
        if x > 0:
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 1.5.
- **Row 3** Positions 2, 4 qualify with values 4, 1, respectively.

### 148. Last prime

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each prime.
2. From the saved candidates choose the last candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[-1][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the right end.
2. Return immediately at the first prime encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in back(n-1,0):
        x = a[j]
        if prime(x):
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 2.
- **Row 3** Positions 2, 3, 4, 5 qualify with values 3, 2, 3, 11, respectively.

### 149. Last perfect number

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each perfect number.
2. From the saved candidates choose the last candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if perfect(x):
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[-1][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the right end.
2. Return immediately at the first perfect number encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in back(n-1,0):
        x = a[j]
        if perfect(x):
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 6.
- **Row 3** Positions 1, 2, 4 qualify with values 28, 6, 28, respectively.

### 150. Largest negative entry

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each negative entry.
2. From the saved candidates choose the largest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            candidates.append([x, x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score > best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the largest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            score = x
            if best is None or score > best:
                best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Positions 1, 2, 3 qualify with values -1.5, -3, -1.5, respectively.
- **Row 3** Only position 3 qualifies. It holds -2.

### 151. Largest prime

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each prime.
2. From the saved candidates choose the largest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            candidates.append([x, x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score > best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the largest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            score = x
            if best is None or score > best:
                best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 2.
- **Row 3** Positions 2, 3, 4, 5 qualify with values 3, 2, 3, 11, respectively.

### 152. Smallest perfect number

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each perfect number.
2. From the saved candidates choose the smallest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if perfect(x):
            candidates.append([x, x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score < best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the smallest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        if perfect(x):
            score = x
            if best is None or score < best:
                best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 6.
- **Row 3** Positions 1, 2, 4 qualify with values 28, 6, 28, respectively.

### 153. Smallest even entry

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each even number.
2. From the saved candidates choose the smallest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            candidates.append([x, x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score < best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the smallest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            score = x
            if best is None or score < best:
                best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Positions 1, 2, 3 qualify with values -2, 0, 4, respectively.
- **Row 3** Positions 2, 4, 5 qualify with values 8, 6, 4, respectively.

### 154. Smallest negative entry position

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each negative number.
2. From the saved candidates choose the smallest score and return its position.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            candidates.append([x, j+1])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score < best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the smallest qualifying score in one pass.
2. Replace the saved position only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            score = x
            if best is None or score < best:
                best, answer = score, j+1
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Positions 1, 2, 3 qualify with values -1.5, -3, -1.5, respectively.
- **Row 3** Only position 3 qualifies. It holds -2.

### 155. Entry farthest from x

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each distance from the target.
2. From the saved candidates choose the largest score and return its value.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        candidates.append([mag(x-target), x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score > best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the largest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        score = mag(x-target)
        if best is None or score > best:
            best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** The only distance is 0.
- **Row 2** The distances in input order are 3, 3.
- **Row 3** The distances in input order are 3, 2.5, 7.

### 156. Entry closest to x

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each distance from the target.
2. From the saved candidates choose the smallest score and return its value.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        candidates.append([mag(x-target), x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score < best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the smallest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        score = mag(x-target)
        if best is None or score < best:
            best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** The only distance is 0.
- **Row 2** The distances in input order are 3, 3.
- **Row 3** The distances in input order are 5, 0.5, 5.

### 157. Covering interval

**Method 1 · Direct**  
Work estimate O(n log n).

1. Order the entries.
2. Use the two endpoints as the interval.

```python
def direct(s):
    a,n = array(s)
    b = merge_sort(a)
    return [b[0], b[-1]]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize both endpoints with the first entry.
2. Extend only the endpoint crossed by a new value.

```python
def improved(s):
    a,n = array(s)
    lo = hi = a[0]
    for x in a:
        lo = low(lo,x)
        hi = high(hi,x)
    return [lo,hi]

run(improved)
```

**First three examples explained**

- **Row 1** The extremal values are 0 and 0. The required result is `0 0`.
- **Row 2** The extremal values are -3 and -1.5. The required result is `-3 -1.5`.
- **Row 3** The extremal values are -2 and 2.5. The required result is `-2 2.5`.

### 158. Symmetric interval

**Method 1 · Direct**  
Work estimate O(n log n).

1. Sort the array.
2. Compare the distances of the two extremes from zero.

```python
def direct(s):
    a,n = array(s)
    b = merge_sort(a)
    return high(mag(b[0]),mag(b[-1]))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Maintain a radius, initially zero.
2. Enlarge it only when the next magnitude is greater.

```python
def improved(s):
    a,n = array(s)
    r = 0
    for x in a:
        r = high(r,mag(x))
    return r

run(improved)
```

**First three examples explained**

- **Row 1** The extremal values are 0 and 0. The required result is `0`.
- **Row 2** The extremal values are -3 and -1.5. The required result is `3`.
- **Row 3** The extremal values are -2 and 2.5. The required result is `2.5`.

### 159. First value above 2003

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each value above 2003.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x > 2003:
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first value above 2003 encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if x > 2003:
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** Equality with 2003 is excluded.
- **Row 2** 2003.01 exceeds the bound by 0.01.
- **Row 3** 2005 occurs earlier than 2004.

### 160. Last value between minus one and zero

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each value in the open interval.
2. From the saved candidates choose the last candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if -1 < x < 0:
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[-1][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the right end.
2. Return immediately at the first value in the open interval encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in back(n-1,0):
        x = a[j]
        if -1 < x < 0:
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** Neither endpoint belongs to the open interval.
- **Row 2** −0.5 lies between −1 and zero.
- **Row 3** −0.8 is the last qualifying entry.

### 161. First value in range

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each value inside the interval.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    l,r = read(arg)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if l <= x <= r:
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first value inside the interval encountered, or use the specified missing value.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    l,r = read(arg)
    for j in span(0,n-1):
        x = a[j]
        if l <= x <= r:
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Positions 2, 3 qualify with values 2, 2, respectively.
- **Row 3** Positions 1, 2, 3 qualify with values -2, 3, 4, respectively.

### 162. Product of neighbors

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each center equal to its neighbors’ product.
2. From the saved candidates choose the first candidate and return its position.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if 0 < j < n-1 and x == a[j-1]*a[j+1]:
            candidates.append([x, j+1])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first center equal to its neighbors’ product encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if 0 < j < n-1 and x == a[j-1]*a[j+1]:
            return j+1
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 2 qualifies. It holds 6.
- **Row 3** No entry satisfies the condition. The specified result is `-1`.

### 163. First nonnegative square

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each square.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if is_square(x):
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first square encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if is_square(x):
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 0.
- **Row 3** Positions 1, 3, 4 qualify with values 9, 16, 9, respectively.

### 164. First nonnegative palindrome

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each nonnegative palindrome.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if x >= 0 and x == mirror_number(x):
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first nonnegative palindrome encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if x >= 0 and x == mirror_number(x):
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 1 qualifies. It holds 0.
- **Row 3** Positions 2, 3 qualify with values 121, 9, respectively.

### 165. First entry with an odd leading digit

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each value with odd leading digit.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if first_digit(x)%2 == 1:
            candidates.append([x, x])
    if not candidates:
        return -1
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first value with odd leading digit encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if first_digit(x)%2 == 1:
            return x
    return -1

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `-1`.
- **Row 2** Only position 2 qualifies. It holds 11.
- **Row 3** Positions 1, 2, 3, 4 qualify with values 123, 135, 555, -5, respectively.

### 166. First power of two

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each power of two.
2. From the saved candidates choose the first candidate and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if is_power(x,2):
            candidates.append([x, x])
    if not candidates:
        return 0
    return candidates[0][1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the left end.
2. Return immediately at the first power of two encountered, or use the specified missing value.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if is_power(x,2):
            return x
    return 0

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 1 qualifies. It holds 1.
- **Row 3** Positions 2, 3 qualify with values 8, 2, respectively.

### 167. Largest entry with only odd digits

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each value with all digits odd.
2. From the saved candidates choose the largest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if odd_digits(x):
            candidates.append([x, x])
    if not candidates:
        return 0
    best, answer = candidates[0]
    for score, item in candidates:
        if score > best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the largest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, 0
    for j in span(0,n-1):
        x = a[j]
        if odd_digits(x):
            score = x
            if best is None or score > best:
                best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 2 qualifies. It holds 11.
- **Row 3** Positions 2, 3, 4 qualify with values 135, 555, -5, respectively.

### 168. Largest power of five

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each power of five.
2. From the saved candidates choose the largest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        if is_power(x,5):
            candidates.append([x, x])
    if not candidates:
        return 0
    best, answer = candidates[0]
    for score, item in candidates:
        if score > best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the largest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, 0
    for j in span(0,n-1):
        x = a[j]
        if is_power(x,5):
            score = x
            if best is None or score > best:
                best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 1 qualifies. It holds 1.
- **Row 3** Positions 1, 2, 3 qualify with values 5, 125, 25, respectively.

### 169. Next even integer

**Method 1 · Direct**  
Work estimate O(n log n).

1. Sort to find the upper endpoint.
2. Test consecutive larger integers until one qualifies.

```python
def direct(s):
    a,n = array(s)
    v = merge_sort(a)[-1]+1
    while not (v%2 == 0):
        v += 1
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Find the maximum in one scan.
2. Round down to the preceding multiple of two, then step up by two.

```python
def improved(s):
    a,n = array(s)
    m = extreme(a,True)
    return 2*(m//2+1)

run(improved)
```

**First three examples explained**

- **Row 1** The maximum is -3, so the next eligible value strictly above it is -2.
- **Row 2** The maximum is 0, so the next eligible value strictly above it is 2.
- **Row 3** The maximum is 6, so the next eligible value strictly above it is 8.

### 170. Next prime

**Method 1 · Direct**  
Work estimate O(n log n) plus search.

1. Sort to find the upper endpoint.
2. Test consecutive larger integers until one qualifies.

```python
def direct(s):
    a,n = array(s)
    v = merge_sort(a)[-1]+1
    while not (prime(v)):
        v += 1
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) plus search.

1. Find the maximum in one scan.
2. Return two for smaller maxima.
3. Above two, test only odd candidates.

```python
def improved(s):
    a,n = array(s)
    m = extreme(a,True)
    if m < 2:
        return 2
    v = m+1
    if v%2 == 0:
        v += 1
    while not prime(v):
        v += 2
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The maximum is 0, so the next eligible value strictly above it is 2.
- **Row 2** The maximum is 2, so the next eligible value strictly above it is 3.
- **Row 3** The maximum is 9, so the next eligible value strictly above it is 11.

### 171. Array GCD

**Method 1 · Direct**  
Work estimate O(n√V).

1. Start at the neutral value.
2. Combine each entry by examining factor pairs of the smaller number.

```python
def direct(s):
    a,n = array(s)
    v = 0
    for x in a:
        v = trial_divisor(v,x)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log V).

1. Use repeated remainders for each pair.
2. The GCD stays nonnegative, even for negative inputs.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for x in a:
        v = divisor(v,x)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The common divisor of 0 is 0.
- **Row 2** The common divisor of -6, 9 is 3.
- **Row 3** The common divisor of 4, 0, 8 is 4.

### 172. Array LCM

**Method 1 · Direct**  
Work estimate O(n√V).

1. Start at the neutral value.
2. Combine each entry by examining factor pairs of the smaller number.

```python
def direct(s):
    a,n = array(s)
    v = 1
    for x in a:
        if x == 0:
            return 0
        v = v//trial_divisor(v,x)*mag(x)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log V).

1. Use repeated remainders for each pair.
2. Return zero for any zero entry.
3. Divide out the shared factor before multiplying.

```python
def improved(s):
    a,n = array(s)
    v = 1
    for x in a:
        if x == 0:
            return 0
        v = v//divisor(v,x)*mag(x)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The least common multiple of 0 is 0.
- **Row 2** The least common multiple of -5, 7 is 35.
- **Row 3** The least common multiple of 4, 6, 8 is 24.

### 173. Rarest digit

**Method 1 · Direct**  
Work estimate O(10nd).

1. Collect all digits, ignoring signs.
2. Count each candidate digit in a separate pass and skip absent digits.

```python
def direct(s):
    a,n = array(s)
    ds = []
    for x in a:
        ds += digits(x)
    answer, fewest = 0, size(ds)+1
    for d in span(0,9):
        count = 0
        for y in ds:
            if d == y:
                count += 1
        if 0 < count < fewest:
            fewest, answer = count,d
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(nd).

1. Increment ten counters while reading the digits.
2. Inspect them in increasing order to settle ties.

```python
def improved(s):
    a,n = array(s)
    freq = [0]*10
    for x in a:
        for d in digits(x):
            freq[d] += 1
    best = None
    for d in span(0,9):
        if freq[d] and (best is None or freq[d] < freq[best]):
            best = d
    return best

run(improved)
```

**First three examples explained**

- **Row 1** Digit 0 has the minimum positive frequency, 1.
- **Row 2** Digit 1 has the minimum positive frequency, 2.
- **Row 3** Digit 2 has the minimum positive frequency, 1.

### 174. Value pairs

**Method 1 · Direct**  
Work estimate O(n² log n).

1. Form every pair and normalize its two values.
2. Sort all pairs before printing.

```python
def direct(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        for k in span(j+1,n-1):
            out.append(ordered_pair(a[j],a[k]))
    return rows(merge_sort(out))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Order the entries once.
2. Visit the smaller endpoint first and increase the second endpoint, so no pair sort is needed.

```python
def improved(s):
    a,n = array(s)
    a = merge_sort(a)
    out = []
    for j in span(0,n-1):
        for k in span(j+1,n-1):
            out.append([a[j],a[k]])
    return rows(out)

run(improved)
```

**First three examples explained**

- **Row 1** 3 distinct entries produce 3 pairs. The first pair in order is `1 2`.
- **Row 2** 3 distinct entries produce 3 pairs. The first pair in order is `-1.5 0`.
- **Row 3** 4 distinct entries produce 6 pairs. The first pair in order is `1 3`.

### 175. Closest pair

**Method 1 · Direct**  
Work estimate O(n²).

1. Compare every pair of positions.
2. On a smaller gap, clear the old answers.
3. Keep equal-gap pairs only once.

```python
def direct(s):
    a,n = array(s)
    if n < 2:
        return "NONE"
    gap = None
    picked = {}
    for j in span(0,n-2):
        for k in span(j+1,n-1):
            u,v = ordered_pair(a[j],a[k])
            if gap is None or v-u < gap:
                gap = v-u
                picked = {}
            if v-u == gap:
                picked[(u,v)] = True
    pairs = []
    for key in picked:
        pairs.append(key)
    pairs = merge_sort(pairs)
    return pairs[0]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Sort the entries.
2. Only adjacent values can achieve the minimum gap, so compare neighbors in order and keep all tied pairs.

```python
def improved(s):
    a,n = array(s)
    if n < 2:
        return "NONE"
    gap = None
    picked = {}
    a = merge_sort(a)
    for j in span(0,n-2):
        k = j+1
        u,v = ordered_pair(a[j],a[k])
        if gap is None or v-u < gap:
            gap = v-u
            picked = {}
        if v-u == gap:
            picked[(u,v)] = True
    pairs = []
    for key in picked:
        pairs.append(key)
    return pairs[0]

run(improved)
```

**First three examples explained**

- **Row 1** Both gaps are 1, and the pair beginning with 1 comes first.
- **Row 2** The two negative entries are only 0.5 apart.
- **Row 3** The values 9 and 10 differ by one.

### 176. Negative values

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the negative values task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x < 0)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Positions 1, 2, 3 qualify with values -1.5, -3, -1.5, respectively.
- **Row 3** Only position 3 qualifies. It holds -2.

### 177. Values in range

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the values in range task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    l,r = read(arg)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(l <= x <= r)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    l,r = read(arg)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if l <= x <= r:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Positions 2, 3 qualify with values 2, 2, respectively.
- **Row 3** Positions 1, 2, 3 qualify with values -2, 3, 4, respectively.

### 178. Even values in range

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the even values in range task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    l,r = read(arg)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(l <= x <= r and x%2 == 0)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    l,r = read(arg)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if l <= x <= r and x%2 == 0:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Positions 2, 3 qualify with values 2, 2, respectively.
- **Row 3** Positions 1, 3 qualify with values -2, 4, respectively.

### 179. Above the next absolute value

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the above the next absolute value task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(j+1 < n and x > mag(a[j+1]))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Perform the same test during the scan.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if j+1 < n and x > mag(a[j+1]):
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The sole entry has no successor.
- **Row 2** 3 equals the magnitude of −3, so the strict comparison fails.
- **Row 3** 4 exceeds 2 and 6 exceeds 1.

### 180. Between neighbor magnitudes

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the between neighbor magnitudes task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(0 < j < n-1 and mag(a[j-1]) < x < mag(a[j+1]))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Perform the same test during the scan.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if 0 < j < n-1 and mag(a[j-1]) < x < mag(a[j+1]):
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Two entries have no interior position.
- **Row 2** The middle entry satisfies 1 < 2 < 3.
- **Row 3** The first tie fails, but 2 < 3 < 4 holds.

### 181. Adjacent evens

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the adjacent evens task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x%2 == 0 and ((j > 0 and a[j-1]%2 == 0) or (j+1 < n and a[j+1]%2 == 0)))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0 and ((j > 0 and a[j-1]%2 == 0) or (j+1 < n and a[j+1]%2 == 0)):
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 3** Positions 1, 2, 3 qualify with values 2, 0, 4, respectively.

### 182. Opposite-sign neighbors

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the opposite-sign neighbors task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append((j > 0 and a[j-1]*x < 0) or (j+1 < n and a[j+1]*x < 0))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if (j > 0 and a[j-1]*x < 0) or (j+1 < n and a[j+1]*x < 0):
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 3** Positions 1, 2, 3, 4 qualify with values -1, 2, -3, 4, respectively.

### 183. Maximum positions

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the maximum positions task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    target = extreme(a,True)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x == target)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required position immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    target = extreme(a,True)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x == target:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Only position 1 qualifies. It holds 0.
- **Row 2** Positions 1, 3 qualify with values -1.5, -1.5, respectively.
- **Row 3** Positions 1, 4 qualify with values 2.5, 2.5, respectively.

### 184. Prime positions

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the prime positions task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(prime(x))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required position immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 1 qualifies. It holds 2.
- **Row 3** Positions 2, 3, 4, 5 qualify with values 3, 2, 3, 11, respectively.

### 185. Square positions

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the square positions task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(is_square(x))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required position immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if is_square(x):
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 1 qualifies. It holds 0.
- **Row 3** Positions 1, 3, 4 qualify with values 9, 16, 9, respectively.

### 186. First negative matches

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the first negative matches task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    target = None
    for x in a:
        if x < 0:
            target = x
            break
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x == target)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required position immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    target = None
    for x in a:
        if x < 0:
            target = x
            break
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x == target:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 1 qualifies. It holds -1.
- **Row 3** Positions 1, 3 qualify with values -2, -2, respectively.

### 187. Smallest positive matches

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the smallest positive matches task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    target = None
    for x in a:
        if x > 0 and (target is None or x < target):
            target = x
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x == target)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required position immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    target = None
    for x in a:
        if x > 0 and (target is None or x < target):
            target = x
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x == target:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 1 qualifies. It holds 3.
- **Row 3** Positions 1, 3 qualify with values 1, 1, respectively.

### 188. Largest even matches

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the largest even matches task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    target = None
    for x in a:
        if x%2 == 0 and (target is None or x > target):
            target = x
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x == target)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required position immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    target = None
    for x in a:
        if x%2 == 0 and (target is None or x > target):
            target = x
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x == target:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 1 qualifies. It holds 0.
- **Row 3** Positions 2, 4 qualify with values 2, 2, respectively.

### 189. Odd leading digit values

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the odd leading digit values task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(first_digit(x)%2 == 1)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if first_digit(x)%2 == 1:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 2 qualifies. It holds 11.
- **Row 3** Positions 1, 2, 3, 4 qualify with values 123, 135, 555, -5, respectively.

### 190. Only odd digits

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the only odd digits task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(odd_digits(x))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if odd_digits(x):
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 2 qualifies. It holds 11.
- **Row 3** Positions 2, 3, 4 qualify with values 135, 555, -5, respectively.

### 191. Local maxima

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the local maxima task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(peak(x,adj(a,n,j),False))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if peak(x,adj(a,n,j),False):
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 3** Positions 1, 3 qualify with values 0, 3, respectively.

### 192. Even leading digit values

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the even leading digit values task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(first_digit(x)%2 == 0)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if first_digit(x)%2 == 0:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Only position 1 qualifies. It holds 0.
- **Row 2** Positions 1, 3 qualify with values -21, 49, respectively.
- **Row 3** No entry satisfies the condition. The specified result is `EMPTY`.

### 193. Powers of three

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the powers of three task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(is_power(x,3))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    if not out:
        return 0
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if is_power(x,3):
            out.append(x)
    if not out:
        return 0
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 1 qualifies. It holds 1.
- **Row 3** Positions 1, 2, 4 qualify with values 3, 9, 27, respectively.

### 194. All closest pairs

**Method 1 · Direct**  
Work estimate O(n²).

1. Compare every pair of positions.
2. On a smaller gap, clear the old answers.
3. Keep equal-gap pairs only once.

```python
def direct(s):
    a,n = array(s)
    if n < 2:
        return "NONE"
    gap = None
    picked = {}
    for j in span(0,n-2):
        for k in span(j+1,n-1):
            u,v = ordered_pair(a[j],a[k])
            if gap is None or v-u < gap:
                gap = v-u
                picked = {}
            if v-u == gap:
                picked[(u,v)] = True
    pairs = []
    for key in picked:
        pairs.append(key)
    pairs = merge_sort(pairs)
    return rows(pairs)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Sort the entries.
2. Only adjacent values can achieve the minimum gap, so compare neighbors in order and keep all tied pairs.

```python
def improved(s):
    a,n = array(s)
    if n < 2:
        return "NONE"
    gap = None
    picked = {}
    a = merge_sort(a)
    for j in span(0,n-2):
        k = j+1
        u,v = ordered_pair(a[j],a[k])
        if gap is None or v-u < gap:
            gap = v-u
            picked = {}
        if v-u == gap:
            picked[(u,v)] = True
    pairs = []
    for key in picked:
        pairs.append(key)
    return rows(pairs)

run(improved)
```

**First three examples explained**

- **Row 1** The two 1s give the smallest possible gap, zero.
- **Row 2** All three neighboring value pairs have gap one.
- **Row 3** Both 7 and 8 have separate copies.

### 196. Negative integer values

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the negative integer values task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x < 0)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Positions 1, 2, 3 qualify with values -3, -1, -3, respectively.
- **Row 3** Only position 3 qualifies. It holds -2.

### 197. Odd leading digit values

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the odd leading digit values task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(first_digit(x)%2 == 1)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if first_digit(x)%2 == 1:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 2 qualifies. It holds 11.
- **Row 3** Positions 1, 2, 3, 4 qualify with values 123, 135, 555, -5, respectively.

### 198. Maximum positions

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the maximum positions task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    target = extreme(a,True)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x == target)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required position immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    target = extreme(a,True)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x == target:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Only position 1 qualifies. It holds 0.
- **Row 2** Positions 1, 3 qualify with values -1.5, -1.5, respectively.
- **Row 3** Positions 1, 4 qualify with values 2.5, 2.5, respectively.

### 199. Prime positions

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the prime positions task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(prime(x))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required position immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 1 qualifies. It holds 2.
- **Row 3** Positions 2, 3, 4, 5 qualify with values 3, 2, 3, 11, respectively.

### 200. Array sum

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the array sum task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is 0, giving a total of 0.
- **Row 2** The selected values are -3, -1, -3, giving a total of -7.
- **Row 3** The selected values are 5, 0, -2, 5, 1, giving a total of 9.

### 201. Positive sum

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the positive sum task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** The selected value is 1.5, giving a total of 1.5.
- **Row 3** The selected values are 1, 4, 16, giving a total of 21.

### 202. Odd leading digit sum

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the odd leading digit sum task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if first_digit(x)%2 == 1:
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if first_digit(x)%2 == 1:
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** The selected value is 11, giving a total of 11.
- **Row 3** The selected values are 123, 135, 555, -5, giving a total of 808.

### 203. Tens digit five

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the tens digit five task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if mag(x)//10%10 == 5:
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if mag(x)//10%10 == 5:
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** The selected values are 50, -59, giving a total of -9.
- **Row 3** The selected values are 150, 55, giving a total of 205.

### 204. Above predecessor

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the above predecessor task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if j > 0 and x > a[j-1]:
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if j > 0 and x > a[j-1]:
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** The selected values are 3, 5, giving a total of 8.

### 205. Sum above the next absolute value

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the sum above the next absolute value task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if j+1 < n and x > mag(a[j+1]):
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if j+1 < n and x > mag(a[j+1]):
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** The selected values are 4, 6, giving a total of 10.

### 206. Local maximum sum

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the local maximum sum task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if peak(x,adj(a,n,j),False):
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if peak(x,adj(a,n,j),False):
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** The selected values are 0, 3, giving a total of 3.

### 207. Local extremum sum

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the local extremum sum task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if peak(x,adj(a,n,j),True):
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if peak(x,adj(a,n,j),True):
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** The selected values are 0, -1, 3, 0, giving a total of 2.

### 208. Square sum

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the square sum task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if is_square(x):
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if is_square(x):
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** The selected value is 0, giving a total of 0.
- **Row 3** The selected values are 9, 16, 9, giving a total of 34.

### 209. Palindrome sum

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the palindrome sum task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x >= 0 and x == mirror_number(x):
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if x >= 0 and x == mirror_number(x):
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is 0, giving a total of 0.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** The selected values are 101, 44, 6, giving a total of 151.

### 210. Even leading digit sum

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the even leading digit sum task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if first_digit(x)%2 == 0:
            kept.append(x)
    return total(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Add each qualifying entry as soon as it passes.
3. The running sum starts at zero.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if first_digit(x)%2 == 0:
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is 0, giving a total of 0.
- **Row 2** The selected values are -21, 49, giving a total of 28.
- **Row 3** No entry satisfies the condition. The specified result is `0`.

### 211. Prime average

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the prime average task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            kept.append(x)
    return total(kept)/size(kept) if kept else "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Maintain a sum and count together.
3. Divide only when at least one value qualifies.

```python
def improved(s):
    a,n = array(s)
    v, count = 0, 0
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            v += x
            count += 1
    if count == 0:
        return "NONE"
    return v/count

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `NONE`.
- **Row 2** The 1 qualifying value has total 2, giving mean 2.
- **Row 3** The 4 qualifying values have total 19, giving mean 4.75.

### 212. Positive average

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the positive average task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            kept.append(x)
    return total(kept)/size(kept) if kept else "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Maintain a sum and count together.
3. Divide only when at least one value qualifies.

```python
def improved(s):
    a,n = array(s)
    v, count = 0, 0
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            v += x
            count += 1
    if count == 0:
        return "NONE"
    return v/count

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `NONE`.
- **Row 2** The 1 qualifying value has total 1.5, giving mean 1.5.
- **Row 3** The 3 qualifying values have total 21, giving mean 7.

### 213. Mean above x

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the mean above x task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x > target:
            kept.append(x)
    return total(kept)/size(kept) if kept else "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Maintain a sum and count together.
3. Divide only when at least one value qualifies.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    v, count = 0, 0
    for j in span(0,n-1):
        x = a[j]
        if x > target:
            v += x
            count += 1
    if count == 0:
        return "NONE"
    return v/count

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `NONE`.
- **Row 2** The 1 qualifying value has total 2, giving mean 2.
- **Row 3** The 2 qualifying values have total 5, giving mean 2.5.

### 214. Positive geometric mean

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the positive geometric mean task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x > 0:
            kept.append(x)
    return geo(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Send positives directly to a scaled product.
3. Track the power of two separately to prevent overflow.

```python
def improved(s):
    a,n = array(s)
    def positives():
        for x in a:
            if x > 0:
                yield x
    return geo(positives())

run(improved)
```

**First three examples explained**

- **Row 1** Neither zero nor −3 is positive.
- **Row 2** The mean of one value is that value.
- **Row 3** The product is 1 × 4 × 16 = 64, whose cube root is 4.

### 215. Mean pair distance

```math
\sum_{i<j}|b_i-b_j|=\sum_{i=1}^n(2i-n-1)b_i,\qquad b_1\le\cdots\le b_n
```

**Method 1 · Direct**  
Work estimate O(n²).

1. Enumerate each unordered pair.
2. Add its absolute difference and divide by the number of pairs.

```python
def direct(s):
    a,n = array(s)
    v = 0
    for i in span(0,n-1):
        for j in span(i+1,n-1):
            v += mag(a[i]-a[j])
    return 2*v/(n*(n-1))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Sort the array.
2. Entry i is added for the i earlier entries and subtracted for n−1−i later entries.
3. Divide the weighted sum by the pair count.

```python
def improved(s):
    a,n = array(s)
    a = merge_sort(a)
    v = 0
    for i in span(0,n-1):
        v += (2*i-n+1)*a[i]
    return 2*v/(n*(n-1))

run(improved)
```

**First three examples explained**

- **Row 1** The two equal entries have difference zero.
- **Row 2** There is one pair with gap 7.
- **Row 3** The gaps are 1, 4 and 3, with mean 8/3.

### 216. Even count

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the even count task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Positions 1, 2, 3 qualify with values -2, 0, 4, respectively.
- **Row 3** Positions 2, 4, 5 qualify with values 8, 6, 4, respectively.

### 217. Positive multiples of seven

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the positive multiples of seven task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x > 0 and x%7 == 0:
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if x > 0 and x%7 == 0:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 2 qualifies. It holds 7.
- **Row 3** Positions 1, 2 qualify with values 14, 14, respectively.

### 218. Palindrome count

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the palindrome count task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x >= 0 and x == mirror_number(x):
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if x >= 0 and x == mirror_number(x):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Only position 1 qualifies. It holds 0.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** Positions 1, 2, 3 qualify with values 101, 44, 6, respectively.

### 219. Target frequency

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the target frequency task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x == target:
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if x == target:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 1 qualifies. It holds 2.
- **Row 3** Positions 1, 3 qualify with values 0, 0, respectively.

### 220. Final digit five

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the final digit five task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if mag(x)%10 == 5:
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if mag(x)%10 == 5:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 1 qualifies. It holds -5.
- **Row 3** Positions 1, 2 qualify with values 15, 25, respectively.

### 221. Compare parity counts

**Method 1 · Direct**  
Work estimate O(n).

1. Maintain separate counts.
2. Subtract the even count from the odd count and report the sign.

```python
def direct(s):
    a,n = array(s)
    even, odd = 0, 0
    for x in a:
        if is_even(x):
            even += 1
        else:
            odd += 1
    return sign(odd-even)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. An odd entry contributes one and an even entry contributes minus one.
2. Keep just the signed balance.

```python
def improved(s):
    a,n = array(s)
    balance = 0
    for x in a:
        balance += 2*(x%2)-1
    return sign(balance)

run(improved)
```

**First three examples explained**

- **Row 1** Zero is even, so evens lead by one.
- **Row 2** One entry is even and the other odd.
- **Row 3** Two odd entries outnumber the single even entry.

### 222. Local extremum count

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the local extremum count task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if peak(x,adj(a,n,j),True):
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if peak(x,adj(a,n,j),True):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** Positions 1, 2, 3, 5 qualify with values 0, -1, 3, 0, respectively.

### 223. Prime count

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the prime count task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 1 qualifies. It holds 2.
- **Row 3** Positions 2, 3, 4, 5 qualify with values 3, 2, 3, 11, respectively.

### 224. Perfect numbers

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the perfect numbers task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if perfect(x):
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if perfect(x):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 1 qualifies. It holds 6.
- **Row 3** Positions 1, 2, 4 qualify with values 28, 6, 28, respectively.

### 225. Maximum count

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the maximum count task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    target = extreme(a,True)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if x == target:
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    target = extreme(a,True)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if x == target:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Only position 1 qualifies. It holds 0.
- **Row 2** Positions 1, 3 qualify with values -1.5, -1.5, respectively.
- **Row 3** Positions 1, 4 qualify with values 2.5, 2.5, respectively.

### 226. Adjacent evens

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the adjacent evens task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if j > 0 and x%2 == 0 and a[j-1]%2 == 0:
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if j > 0 and x%2 == 0 and a[j-1]%2 == 0:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** One position supplies no adjacent pair.
- **Row 2** No adjacent pair qualifies.
- **Row 3** The qualifying pairs occupy (1, 2), (2, 3).

### 227. Sign changes

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the sign changes task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if j > 0 and x*a[j-1] < 0:
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if j > 0 and x*a[j-1] < 0:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** One position supplies no adjacent pair.
- **Row 2** No adjacent pair qualifies.
- **Row 3** The qualifying pairs occupy (1, 2), (2, 3).

### 228. Growing magnitude

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the growing magnitude task.
2. Save the matching values and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        if j > 0 and x*a[j-1] > 0 and mag(x) > mag(a[j-1]):
            kept.append(x)
    return size(kept)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Increase a single counter on each match.
3. A position contributes at most once.

```python
def improved(s):
    a,n = array(s)
    v = 0
    for j in span(0,n-1):
        x = a[j]
        if j > 0 and x*a[j-1] > 0 and mag(x) > mag(a[j-1]):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** One position supplies no adjacent pair.
- **Row 2** No adjacent pair qualifies.
- **Row 3** The qualifying pairs occupy (1, 2), (3, 4).

### 229. Distinct count

**Method 1 · Direct**  
Work estimate O(n²).

1. Rescan the array for every new value.
2. Then count the keys.

```python
def direct(s):
    a,n = array(s)
    f = slow_counts(a)
    return size(f)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Increment the entry for each value in one pass.
2. Preserve first-appearance order and count the keys.

```python
def improved(s):
    a,n = array(s)
    f = frequencies(a)
    return size(f)

run(improved)
```

**First three examples explained**

- **Row 1** In input order, the value counts are 0 × 1.
- **Row 2** In input order, the value counts are 3 × 3.
- **Row 3** In input order, the value counts are 5 × 2, 1 × 2, 2 × 1.

### 230. Frequency table

**Method 1 · Direct**  
Work estimate O(n²).

1. Rescan the array for every new value.
2. Then write each key with its count.

```python
def direct(s):
    a,n = array(s)
    f = slow_counts(a)
    out = []
    for x in f:
        out.append([x,f[x]])
    return rows(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Increment the entry for each value in one pass.
2. Preserve first-appearance order and write each key with its count.

```python
def improved(s):
    a,n = array(s)
    f = frequencies(a)
    out = []
    for x in f:
        out.append([x,f[x]])
    return rows(out)

run(improved)
```

**First three examples explained**

- **Row 1** In input order, the value counts are 0 × 1.
- **Row 2** In input order, the value counts are 3 × 3.
- **Row 3** In input order, the value counts are 5 × 2, 1 × 2, 2 × 1.

### 231. Values seen exactly once

**Method 1 · Direct**  
Work estimate O(n²).

1. Rescan the array for every new value.
2. Then take only entries with count one.

```python
def direct(s):
    a,n = array(s)
    f = slow_counts(a)
    out = []
    for x in f:
        if f[x] == 1:
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Increment the entry for each value in one pass.
2. Preserve first-appearance order and take only entries with count one.

```python
def improved(s):
    a,n = array(s)
    f = frequencies(a)
    out = []
    for x in f:
        if f[x] == 1:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** In input order, the value counts are 0 × 1.
- **Row 2** In input order, the value counts are 3 × 3.
- **Row 3** In input order, the value counts are 5 × 2, 1 × 2, 2 × 1.

### 232. Values seen at least twice

**Method 1 · Direct**  
Work estimate O(n²).

1. Rescan the array for every new value.
2. Then take entries with count above one.

```python
def direct(s):
    a,n = array(s)
    f = slow_counts(a)
    out = []
    for x in f:
        if f[x] > 1:
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Increment the entry for each value in one pass.
2. Preserve first-appearance order and take entries with count above one.

```python
def improved(s):
    a,n = array(s)
    f = frequencies(a)
    out = []
    for x in f:
        if f[x] > 1:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** In input order, the value counts are 0 × 1.
- **Row 2** In input order, the value counts are 3 × 3.
- **Row 3** In input order, the value counts are 5 × 2, 1 × 2, 2 × 1.

### 233. Frequency table

**Method 1 · Direct**  
Work estimate O(n²).

1. Rescan the array for every new value.
2. Then write each key with its count.

```python
def direct(s):
    a,n = array(s)
    f = slow_counts(a)
    out = []
    for x in f:
        out.append([x,f[x]])
    return rows(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Increment the entry for each value in one pass.
2. Preserve first-appearance order and write each key with its count.

```python
def improved(s):
    a,n = array(s)
    f = frequencies(a)
    out = []
    for x in f:
        out.append([x,f[x]])
    return rows(out)

run(improved)
```

**First three examples explained**

- **Row 1** In input order, the value counts are 0 × 1.
- **Row 2** In input order, the value counts are 3 × 3.
- **Row 3** In input order, the value counts are 5 × 2, 1 × 2, 2 × 1.

### 234. Exclusive value count

**Method 1 · Direct**  
Work estimate O((m+n)²).

1. Scan each candidate against both arrays.
2. Keep it once when its membership differs.

```python
def direct(s):
    a,b = two_arrays(s)
    out = []
    for x in a+b:
        if x not in out and ((x in a) != (x in b)):
            out.append(x)
    return size(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m+n) expected.

1. Create a frequency table per array.
2. Check the keys against the other table, then count the unmatched keys.

```python
def improved(s):
    a,b = two_arrays(s)
    f, g = frequencies(a), frequencies(b)
    out = []
    for x in f:
        if x not in g:
            out.append(x)
    for x in g:
        if x not in f:
            out.append(x)
    return size(out)

run(improved)
```

**First three examples explained**

- **Row 1** No value belongs to just one array.
- **Row 2** The values unique to one side are 1, 3. Repetitions do not add a new value.
- **Row 3** The values unique to one side are -1, 0, 4, 5. Repetitions do not add a new value.

### 235. Exclusive values

**Method 1 · Direct**  
Work estimate O((m+n)²).

1. Scan each candidate against both arrays.
2. Keep it once when its membership differs.

```python
def direct(s):
    a,b = two_arrays(s)
    out = []
    for x in a+b:
        if x not in out and ((x in a) != (x in b)):
            out.append(x)
    return merge_sort(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m+n+k log k).

1. Create a frequency table per array.
2. Check the keys against the other table, then sort just the unmatched keys.

```python
def improved(s):
    a,b = two_arrays(s)
    f, g = frequencies(a), frequencies(b)
    out = []
    for x in f:
        if x not in g:
            out.append(x)
    for x in g:
        if x not in f:
            out.append(x)
    return merge_sort(out)

run(improved)
```

**First three examples explained**

- **Row 1** No value belongs to just one array.
- **Row 2** The values unique to one side are 1, 3. Repetitions do not add a new value.
- **Row 3** The values unique to one side are -1, 0, 4, 5. Repetitions do not add a new value.

### 236. Overlapping matches

**Method 1 · Direct**  
Work estimate O(mn).

1. Try every legal start in B.
2. Compare the entire pattern and advance only one position after a hit.

```python
def direct(s):
    a,b = two_arrays(s)
    return matches(a,b,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m+n).

1. Precompute the longest matching proper prefix for each pattern prefix.
2. On mismatch or success, reuse this length so overlapping matches survive.

```python
def improved(s):
    a,b = two_arrays(s)
    return matches(a,b,True)

run(improved)
```

**First three examples explained**

- **Row 1** The two-entry pattern cannot fit into one position.
- **Row 2** A complete match starts at position 1.
- **Row 3** The two matches begin at positions 1 and 2.

### 237. Most frequent entries

**Method 1 · Direct**  
Work estimate O(n²).

1. Rescan the array for every new value.
2. Then find the highest frequency and keep every tied key.

```python
def direct(s):
    a,n = array(s)
    f = slow_counts(a)
    best = 0
    for x in f:
        best = high(best,f[x])
    out = []
    for x in f:
        if f[x] == best:
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Increment the entry for each value in one pass.
2. Preserve first-appearance order and find the highest frequency and keep every tied key.

```python
def improved(s):
    a,n = array(s)
    f = frequencies(a)
    best = 0
    for x in f:
        best = high(best,f[x])
    out = []
    for x in f:
        if f[x] == best:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** In input order, the value counts are 0 × 1.
- **Row 2** In input order, the value counts are 3 × 3.
- **Row 3** In input order, the value counts are 5 × 2, 1 × 2, 2 × 1.

### 238. Most frequent entries

**Method 1 · Direct**  
Work estimate O(n²).

1. Rescan the array for every new value.
2. Then find the highest frequency and keep every tied key.

```python
def direct(s):
    a,n = array(s)
    f = slow_counts(a)
    best = 0
    for x in f:
        best = high(best,f[x])
    out = []
    for x in f:
        if f[x] == best:
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Increment the entry for each value in one pass.
2. Preserve first-appearance order and find the highest frequency and keep every tied key.

```python
def improved(s):
    a,n = array(s)
    f = frequencies(a)
    best = 0
    for x in f:
        best = high(best,f[x])
    out = []
    for x in f:
        if f[x] == best:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** In input order, the value counts are 0 × 1.
- **Row 2** In input order, the value counts are 3 × 3.
- **Row 3** In input order, the value counts are 5 × 2, 1 × 2, 2 × 1.

### 239. Distinct primes

**Method 1 · Direct**  
Work estimate O(n²).

1. Rescan the array for every new value.
2. Then test each distinct key once for primality.

```python
def direct(s):
    a,n = array(s)
    f = slow_counts(a)
    count = 0
    for x in f:
        if prime(x):
            count += 1
    return count

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Increment the entry for each value in one pass.
2. Preserve first-appearance order and test each distinct key once for primality.

```python
def improved(s):
    a,n = array(s)
    f = frequencies(a)
    count = 0
    for x in f:
        if prime(x):
            count += 1
    return count

run(improved)
```

**First three examples explained**

- **Row 1** No prime occurs in the array.
- **Row 2** In input order, the value counts are 2 × 1.
- **Row 3** In input order, the value counts are 3 × 2, 2 × 1, 11 × 1.

### 240. Zero

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the zero task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x == 0)
    for ok in kept:
        if ok:
            return True
    return False

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Return true on the first match.
3. If the loop ends, no entry qualified.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if x == 0:
            return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** Only position 1 qualifies. It holds 0.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** Only position 2 qualifies. It holds 0.

### 241. Consecutive zeros

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the consecutive zeros task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(j > 0 and x == a[j-1] == 0)
    for ok in kept:
        if ok:
            return True
    return False

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Return true on the first match.
3. If the loop ends, no entry qualified.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if j > 0 and x == a[j-1] == 0:
            return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** One position supplies no adjacent pair.
- **Row 2** No adjacent pair qualifies.
- **Row 3** The qualifying pairs occupy (2, 3).

### 242. Even value

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the even value task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x%2 == 0)
    for ok in kept:
        if ok:
            return True
    return False

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Return true on the first match.
3. If the loop ends, no entry qualified.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 0:
            return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Positions 1, 2, 3 qualify with values -2, 0, 4, respectively.
- **Row 3** Positions 2, 4, 5 qualify with values 8, 6, 4, respectively.

### 243. Prime value

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the prime value task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(prime(x))
    for ok in kept:
        if ok:
            return True
    return False

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Return true on the first match.
3. If the loop ends, no entry qualified.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** Only position 1 qualifies. It holds 2.
- **Row 3** Positions 2, 3, 4, 5 qualify with values 3, 2, 3, 11, respectively.

### 244. Large perfect numbers

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the large perfect numbers task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x <= 256 or not perfect(x))
    for ok in kept:
        if not ok:
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Stop at the first violation.
3. A complete scan with no violation succeeds.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if not (x <= 256 or not perfect(x)):
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** 28 is perfect but below the specified limit.
- **Row 2** Neither 256 nor 257 is perfect.
- **Row 3** 496 is a perfect number above 256.

### 245. All even

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the all even task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x%2 == 0)
    for ok in kept:
        if not ok:
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Stop at the first violation.
3. A complete scan with no violation succeeds.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if not (x%2 == 0):
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** The first violation occurs at position 1.
- **Row 2** No position violates the stated condition.
- **Row 3** The first violation occurs at position 1.

### 246. Mirror order

**Method 1 · Direct**  
Work estimate O(n).

1. Make a reversed copy.
2. Compare it with the original order.

```python
def direct(s):
    a,n = array(s)
    return a == rev(a)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check the two endpoints and move inward.
2. Stop on a mismatch and skip the middle value.

```python
def improved(s):
    a,n = array(s)
    for i in span(0,n//2-1):
        if a[i] != a[n-1-i]:
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** The reverse is `5`, which matches the input.
- **Row 2** The reverse is `1 2 2 1`, which matches the input.
- **Row 3** The reverse is `3 2 1`, which differs from the input.

### 247. Odd adjacent sums

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the odd adjacent sums task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(j == 0 or (x+a[j-1])%2 == 1)
    for ok in kept:
        if not ok:
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Stop at the first violation.
3. A complete scan with no violation succeeds.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if not (j == 0 or (x+a[j-1])%2 == 1):
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** One position supplies no adjacent pair.
- **Row 2** No position violates the stated condition.
- **Row 3** The first violation occurs at position 2.

### 248. Increasing sequence

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the increasing sequence task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(j == 0 or x > a[j-1])
    for ok in kept:
        if not ok:
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Stop at the first violation.
3. A complete scan with no violation succeeds.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if not (j == 0 or x > a[j-1]):
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** One position supplies no adjacent pair.
- **Row 2** No position violates the stated condition.
- **Row 3** The first violation occurs at position 2.

### 249. Decreasing sequence

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the decreasing sequence task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(j == 0 or x < a[j-1])
    for ok in kept:
        if not ok:
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Stop at the first violation.
3. A complete scan with no violation succeeds.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if not (j == 0 or x < a[j-1]):
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** One position supplies no adjacent pair.
- **Row 2** No position violates the stated condition.
- **Row 3** The first violation occurs at position 2.

### 250. Arithmetic progression

**Method 1 · Direct**  
Work estimate O(n).

1. Compute all gaps.
2. The smallest and largest gaps must coincide.

```python
def direct(s):
    a,n = array(s)
    if n == 1:
        return [1,0]
    steps = []
    for i in span(1,n-1):
        steps.append(a[i]-a[i-1])
    if extreme(steps,True) == extreme(steps,False):
        return [1,steps[0]]
    return 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Keep the first gap only.
2. Compare later gaps as they arrive and stop at the first disagreement.

```python
def improved(s):
    a,n = array(s)
    if n == 1:
        return [1,0]
    d = a[1]-a[0]
    for i in span(2,n-1):
        if a[i]-a[i-1] != d:
            return 0
    return [1,d]

run(improved)
```

**First three examples explained**

- **Row 1** There is no adjacent difference to violate the rule.
- **Row 2** The successive differences are -2, -2.
- **Row 3** The successive differences are 1, 2.

### 251. Constant sequence

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the constant sequence task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x == a[0])
    for ok in kept:
        if not ok:
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Stop at the first violation.
3. A complete scan with no violation succeeds.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if not (x == a[0]):
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** The array has 1 distinct value.
- **Row 2** The array has 1 distinct value.
- **Row 3** The array has 3 distinct values.

### 252. Wave

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the wave task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(j == 0 or j == n-1 or peak(x,adj(a,n,j),True))
    for ok in kept:
        if not ok:
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Stop at the first violation.
3. A complete scan with no violation succeeds.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        x = a[j]
        if not (j == 0 or j == n-1 or peak(x,adj(a,n,j),True)):
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** A two-entry array has no interior entry.
- **Row 2** The interior values 3 and 1 are a strict peak and a strict valley.
- **Row 3** The repeated 2 prevents a strict maximum.

### 253. Inclusion

**Method 1 · Direct**  
Work estimate O(mn).

1. Search B separately for each value of A.
2. Return false at the first missing value.

```python
def direct(s):
    a,b = two_arrays(s)
    for x in a:
        if x not in b:
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m+n) expected.

1. Index B by value.
2. Each element of A needs just one membership lookup.

```python
def improved(s):
    a,b = two_arrays(s)
    f = frequencies(b)
    for x in a:
        if x not in f:
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** Every different value in A is present in B.
- **Row 2** Missing from B are the values 3.
- **Row 3** Every different value in A is present in B.

### 254. Record highs

**Method 1 · Direct**  
Work estimate O(n²).

1. For each position after the first, find the greatest earlier value.
2. Count strict improvements.

```python
def direct(s):
    a,n = array(s)
    count = 1
    for i in span(1,n-1):
        if a[i] > extreme(a[:i],True):
            count += 1
    return count

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Keep the greatest value seen so far.
2. Increment the count and update the record together on a strict rise.

```python
def improved(s):
    a,n = array(s)
    best,count = a[0],1
    for x in a:
        if x > best:
            count += 1
            best = x
    return count

run(improved)
```

**First three examples explained**

- **Row 1** The record highs occur at positions 1.
- **Row 2** The record highs occur at positions 1.
- **Row 3** The record highs occur at positions 1, 2, 4.

### 255. All entries in nondecreasing order

**Method 1 · Direct**  
Work estimate O(n²).

1. Take the eligible entries in input order.
2. Insert each into a sorted prefix by shifting larger entries.

```python
def direct(s):
    a,n = array(s)
    order_slots(a,every,False,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the selected values into halves.
2. Recursively order and merge each half, then write the ordered values back to their allowed positions.

```python
def improved(s):
    a,n = array(s)
    order_slots(a,every,False,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** The values change at positions 1, 2, 3, 4. The first change is 3 to 2.
- **Row 3** The values change at positions 1, 2, 3, 4, 5, 6. The first change is 5 to -4.

### 256. All entries in nonincreasing order

**Method 1 · Direct**  
Work estimate O(n²).

1. Take the eligible entries in input order.
2. Insert each into a sorted prefix by shifting larger entries.
3. Reverse the final group for descending order.

```python
def direct(s):
    a,n = array(s)
    order_slots(a,every,True,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the selected values into halves.
2. Recursively order and merge each half, then write the ordered values back to their allowed positions.

```python
def improved(s):
    a,n = array(s)
    order_slots(a,every,True,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** All positions retain their original values.
- **Row 3** The values change at positions 2, 3, 6. The first change is -4 to 3.

### 257. Odd entries in nondecreasing order

**Method 1 · Direct**  
Work estimate O(n²).

1. Take the eligible entries in input order.
2. Insert each into a sorted prefix by shifting larger entries.

```python
def direct(s):
    a,n = array(s)
    order_slots(a,is_odd,False,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the selected values into halves.
2. Recursively order and merge each half, then write the ordered values back to their allowed positions.

```python
def improved(s):
    a,n = array(s)
    order_slots(a,is_odd,False,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** All positions retain their original values.
- **Row 3** The values change at positions 1, 6. The first change is 5 to 1.

### 258. Primes in nondecreasing order

**Method 1 · Direct**  
Work estimate O(n²).

1. Take the eligible entries in input order.
2. Insert each into a sorted prefix by shifting larger entries.

```python
def direct(s):
    a,n = array(s)
    order_slots(a,prime,False,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the selected values into halves.
2. Recursively order and merge each half, then write the ordered values back to their allowed positions.

```python
def improved(s):
    a,n = array(s)
    order_slots(a,prime,False,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** All positions retain their original values.
- **Row 3** The values change at positions 1, 4. The first change is 7 to 2.

### 259. Perfect numbers in nonincreasing order

**Method 1 · Direct**  
Work estimate O(n²).

1. Take the eligible entries in input order.
2. Insert each into a sorted prefix by shifting larger entries.
3. Reverse the final group for descending order.

```python
def direct(s):
    a,n = array(s)
    order_slots(a,perfect,True,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the selected values into halves.
2. Recursively order and merge each half, then write the ordered values back to their allowed positions.

```python
def improved(s):
    a,n = array(s)
    order_slots(a,perfect,True,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** All positions retain their original values.
- **Row 3** The values change at positions 1, 4. The first change is 6 to 496.

### 260. Same multiset

**Method 1 · Direct**  
Work estimate O((m+n) log(m+n)).

1. Sort both copies, keeping duplicates.
2. Compare them position by position.

```python
def direct(s):
    a,b = two_arrays(s)
    return merge_sort(a) == merge_sort(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m+n) expected.

1. Count each distinct value on both sides.
2. Equal frequency maps imply equal multiplicities.

```python
def improved(s):
    a,b = two_arrays(s)
    return frequencies(a) == frequencies(b)

run(improved)
```

**First three examples explained**

- **Row 1** The arrays have identical value counts.
- **Row 2** The multiplicities differ for at least one value.
- **Row 3** The arrays have identical value counts.

### 261. Positive entries in nondecreasing order

**Method 1 · Direct**  
Work estimate O(n²).

1. Take the eligible entries in input order.
2. Insert each into a sorted prefix by shifting larger entries.

```python
def direct(s):
    a,n = array(s)
    order_slots(a,positive,False,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the selected values into halves.
2. Recursively order and merge each half, then write the ordered values back to their allowed positions.

```python
def improved(s):
    a,n = array(s)
    order_slots(a,positive,False,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** The values change at positions 1, 2, 3, 4. The first change is 3 to 2.
- **Row 3** The values change at positions 1, 6. The first change is 5 to 1.

### 262. Order within parity

**Method 1 · Direct**  
Work estimate O(n²).

1. Take the eligible entries in input order.
2. Insert each into a sorted prefix by shifting larger entries.

```python
def direct(s):
    a,n = array(s)
    order_slots(a,is_even,False,False)
    order_slots(a,is_odd,False,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the selected values into halves.
2. Recursively order and merge each half, then write the ordered values back to their allowed positions.

```python
def improved(s):
    a,n = array(s)
    order_slots(a,is_even,False,True)
    order_slots(a,is_odd,False,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** All positions retain their original values.
- **Row 3** The values change at positions 1, 4, 5, 6. The first change is 5 to 1.

### 263. Order within signs

**Method 1 · Direct**  
Work estimate O(n²).

1. Take the eligible entries in input order.
2. Insert each into a sorted prefix by shifting larger entries.

```python
def direct(s):
    a,n = array(s)
    order_slots(a,positive,False,False)
    order_slots(a,negative,True,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the selected values into halves.
2. Recursively order and merge each half, then write the ordered values back to their allowed positions.

```python
def improved(s):
    a,n = array(s)
    order_slots(a,positive,False,True)
    order_slots(a,negative,True,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** The values change at positions 1, 2, 3, 4. The first change is 3 to 2.
- **Row 3** The values change at positions 1, 2, 5, 6. The first change is 5 to 1.

### 264. Merge in ascending order

**Method 1 · Direct**  
Work estimate O((m+n) log(m+n)).

1. Combine the arrays.
2. Sort the entire collection, preserving duplicates.

```python
def direct(s):
    a,b = two_arrays(s)
    return merge_sort(a+b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m+n).

1. Compare only the first unused entries of each ordered array.
2. Move the smaller entry into the result and append any remaining tail.

```python
def improved(s):
    a,b = two_arrays(s)
    return merge(a,b)

run(improved)
```

**First three examples explained**

- **Row 1** The two lengths give 2 entries including duplicates, from 1 to 1 in output order.
- **Row 2** The two lengths give 4 entries including duplicates, from 1 to 4 in output order.
- **Row 3** The two lengths give 5 entries including duplicates, from -2 to 3 in output order.

### 265. Descending merge

**Method 1 · Direct**  
Work estimate O((m+n) log(m+n)).

1. Combine the arrays.
2. Sort the entire collection, preserving duplicates.

```python
def direct(s):
    a,b = two_arrays(s)
    return rev(merge_sort(a+b))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m+n).

1. Compare only the first unused entries of each ordered array.
2. Move the smaller entry into the result and append any remaining tail.
3. Reverse once for descending order.

```python
def improved(s):
    a,b = two_arrays(s)
    return rev(merge(a,b))

run(improved)
```

**First three examples explained**

- **Row 1** The two lengths give 2 entries including duplicates, from 1 to 1 in output order.
- **Row 2** The two lengths give 4 entries including duplicates, from 4 to 1 in output order.
- **Row 3** The two lengths give 5 entries including duplicates, from 3 to -2 in output order.

### 266. Insert at a position

**Method 1 · Direct**  
Work estimate O(n).

1. Identify the insertion position.
2. Copy into a second list, inserting the new entry at that position.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    k,x = read(arg)
    k -= 1
    out = []
    for j in span(0,n):
        if j == k:
            out.append(x)
        if j < n:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Convert the position to a zero-based slot.
2. Extend the array and shift only the suffix right, starting at the end.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    k,x = read(arg)
    k -= 1
    a.append(x)
    for j in back(n,k+1):
        a[j] = a[j-1]
    a[k] = x
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The command leaves 2 entries from an initial length of 1.
- **Row 2** The command leaves 3 entries from an initial length of 2.
- **Row 3** The command leaves 3 entries from an initial length of 2.

### 267. Maintain descending order

**Method 1 · Direct**  
Work estimate O(n²).

1. Read the values in order.
2. Move preceding entries right while the new value should precede them.
3. Insert it into the gap.

```python
def direct(s):
    v,n = array(s)
    a = []
    t = 0
    for x in v:
        a.append(x)
        j = t
        while j and x > a[j-1]:
            a[j] = a[j-1]
            j -= 1
        a[j] = x
        t += 1
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Binary-search the ordered prefix for the insertion point.
2. Shift the suffix and fill the gap.
3. Comparisons fall to O(n log n), while element moves can still be quadratic.

```python
def improved(s):
    v,n = array(s)
    a = []
    t = 0
    for x in v:
        lo,hi = 0,t
        while lo < hi:
            mid = (lo+hi)//2
            if x > a[mid]:
                hi = mid
            else:
                lo = mid+1
        a.append(x)
        for j in back(t,lo+1):
            a[j] = a[j-1]
        a[lo] = x
        t += 1
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** All positions retain their original values.
- **Row 3** The values change at positions 2, 3, 6. The first change is -4 to 3.

### 268. Parity flags

**Method 1 · Direct**  
Work estimate O(n).

1. Test the parity of each entry.
2. Append its flag to a separate list.

```python
def direct(s):
    a,n = array(s)
    out = []
    for x in a:
        if x%2 == 0:
            out.append(0)
        else:
            out.append(1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Use the remainder by two directly.
2. Write the flag into the original slot.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        a[j] = a[j]%2
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The even count is 0 and the odd count is 1.
- **Row 2** The even count is 3 and the odd count is 0. Zero counts as even.
- **Row 3** The even count is 3 and the odd count is 2.

### 269. Sorted insertion

**Method 1 · Direct**  
Work estimate O(n).

1. Identify the insertion position.
2. Copy into a second list, inserting the new entry at that position.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    x = target
    k = 0
    while k < n and a[k] <= x:
        k += 1
    out = []
    for j in span(0,n):
        if j == k:
            out.append(x)
        if j < n:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Find the insertion point by binary search.
2. Extend the array and shift only the suffix right, starting at the end.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    x = target
    k,right = 0,n
    while k < right:
        mid = (k+right)//2
        if a[mid] <= x:
            k = mid+1
        else:
            right = mid
    a.append(x)
    for j in back(n,k+1):
        a[j] = a[j-1]
    a[k] = x
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The command leaves 2 entries from an initial length of 1.
- **Row 2** The command leaves 3 entries from an initial length of 2.
- **Row 3** The command leaves 4 entries from an initial length of 3.

### 270. Maintain ascending order

**Method 1 · Direct**  
Work estimate O(n²).

1. Read the values in order.
2. Move preceding entries right while the new value should precede them.
3. Insert it into the gap.

```python
def direct(s):
    v,n = array(s)
    a = []
    t = 0
    for x in v:
        a.append(x)
        j = t
        while j and x < a[j-1]:
            a[j] = a[j-1]
            j -= 1
        a[j] = x
        t += 1
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Binary-search the ordered prefix for the insertion point.
2. Shift the suffix and fill the gap.
3. Comparisons fall to O(n log n), while element moves can still be quadratic.

```python
def improved(s):
    v,n = array(s)
    a = []
    t = 0
    for x in v:
        lo,hi = 0,t
        while lo < hi:
            mid = (lo+hi)//2
            if x < a[mid]:
                hi = mid
            else:
                lo = mid+1
        a.append(x)
        for j in back(t,lo+1):
            a[j] = a[j-1]
        a[lo] = x
        t += 1
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** The values change at positions 1, 2, 3, 4. The first change is 3 to 2.
- **Row 3** The values change at positions 1, 2, 3, 4, 5, 6. The first change is 5 to -4.

### 271. Delete by position

**Method 1 · Direct**  
Work estimate O(n).

1. Identify entries to keep by testing the position against k.
2. Copy survivors into a fresh list.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    k = number(arg)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if j != k-1:
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Scan from left to right.
2. Move each survivor to the next write slot, then discard the unused suffix.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    k = number(arg)
    write = 0
    for j in span(0,n-1):
        x = a[j]
        if j != k-1:
            a[write] = x
            write += 1
    del a[write:]
    return a

run(improved)
```

**First three examples explained**

- **Row 1** Of 1 original entries, 1 are removed and 0 remain.
- **Row 2** Of 3 original entries, 1 are removed and 2 remain.
- **Row 3** Of 3 original entries, 1 are removed and 2 remain.

### 272. Remove maximum values

**Method 1 · Direct**  
Work estimate O(n).

1. Identify entries to keep by testing x != the maximum.
2. Copy survivors into a fresh list.

```python
def direct(s):
    a,n = array(s)
    top = extreme(a,True)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x != top:
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Scan from left to right.
2. Move each survivor to the next write slot, then discard the unused suffix.

```python
def improved(s):
    a,n = array(s)
    top = extreme(a,True)
    write = 0
    for j in span(0,n-1):
        x = a[j]
        if x != top:
            a[write] = x
            write += 1
    del a[write:]
    return a

run(improved)
```

**First three examples explained**

- **Row 1** Of 1 original entries, 1 are removed and 0 remain.
- **Row 2** Of 3 original entries, 2 are removed and 1 remain.
- **Row 3** Of 5 original entries, 2 are removed and 3 remain.

### 273. Remove negative values

**Method 1 · Direct**  
Work estimate O(n).

1. Identify entries to keep by testing x ≥ 0.
2. Copy survivors into a fresh list.

```python
def direct(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x >= 0:
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Scan from left to right.
2. Move each survivor to the next write slot, then discard the unused suffix.

```python
def improved(s):
    a,n = array(s)
    write = 0
    for j in span(0,n-1):
        x = a[j]
        if x >= 0:
            a[write] = x
            write += 1
    del a[write:]
    return a

run(improved)
```

**First three examples explained**

- **Row 1** Of 1 original entries, 0 are removed and 1 remain.
- **Row 2** Of 3 original entries, 3 are removed and 0 remain.
- **Row 3** Of 5 original entries, 1 are removed and 4 remain.

### 274. Remove even values

**Method 1 · Direct**  
Work estimate O(n).

1. Identify entries to keep by testing x%2 != 0.
2. Copy survivors into a fresh list.

```python
def direct(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x%2 != 0:
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Scan from left to right.
2. Move each survivor to the next write slot, then discard the unused suffix.

```python
def improved(s):
    a,n = array(s)
    write = 0
    for j in span(0,n-1):
        x = a[j]
        if x%2 != 0:
            a[write] = x
            write += 1
    del a[write:]
    return a

run(improved)
```

**First three examples explained**

- **Row 1** Of 1 original entries, 0 are removed and 1 remain.
- **Row 2** Of 3 original entries, 3 are removed and 0 remain.
- **Row 3** Of 5 original entries, 3 are removed and 2 remain.

### 275. Remove perfect squares

**Method 1 · Direct**  
Work estimate O(n).

1. Identify entries to keep by excluding perfect squares.
2. Copy survivors into a fresh list.

```python
def direct(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if not is_square(x):
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Scan from left to right.
2. Move each survivor to the next write slot, then discard the unused suffix.

```python
def improved(s):
    a,n = array(s)
    write = 0
    for j in span(0,n-1):
        x = a[j]
        if not is_square(x):
            a[write] = x
            write += 1
    del a[write:]
    return a

run(improved)
```

**First three examples explained**

- **Row 1** Of 2 original entries, 0 are removed and 2 remain.
- **Row 2** Of 1 original entries, 1 are removed and 0 remain.
- **Row 3** Of 4 original entries, 3 are removed and 1 remain.

### 276. Remove x

**Method 1 · Direct**  
Work estimate O(n).

1. Identify entries to keep by testing x != target.
2. Copy survivors into a fresh list.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x != target:
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Scan from left to right.
2. Move each survivor to the next write slot, then discard the unused suffix.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    write = 0
    for j in span(0,n-1):
        x = a[j]
        if x != target:
            a[write] = x
            write += 1
    del a[write:]
    return a

run(improved)
```

**First three examples explained**

- **Row 1** Of 1 original entries, 1 are removed and 0 remain.
- **Row 2** Of 2 original entries, 0 are removed and 2 remain.
- **Row 3** Of 3 original entries, 2 are removed and 1 remain.

### 277. Remove prime values

**Method 1 · Direct**  
Work estimate O(n).

1. Identify entries to keep by testing not prime(x).
2. Copy survivors into a fresh list.

```python
def direct(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if not prime(x):
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Scan from left to right.
2. Move each survivor to the next write slot, then discard the unused suffix.

```python
def improved(s):
    a,n = array(s)
    write = 0
    for j in span(0,n-1):
        x = a[j]
        if not prime(x):
            a[write] = x
            write += 1
    del a[write:]
    return a

run(improved)
```

**First three examples explained**

- **Row 1** Of 3 original entries, 0 are removed and 3 remain.
- **Row 2** Of 1 original entries, 1 are removed and 0 remain.
- **Row 3** Of 6 original entries, 4 are removed and 2 remain.

### 278. Keep first occurrences

**Method 1 · Direct**  
Work estimate O(n²).

1. Rescan the array for every new value.
2. Then read one key per distinct value.

```python
def direct(s):
    a,n = array(s)
    f = slow_counts(a)
    out = []
    for x in f:
        out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Increment the entry for each value in one pass.
2. Preserve first-appearance order and read one key per distinct value.

```python
def improved(s):
    a,n = array(s)
    f = frequencies(a)
    out = []
    for x in f:
        out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The only value survives.
- **Row 2** Three copies of 3 leave the first one.
- **Row 3** 5, 1 and 2 first occur in that order.

### 279. Remove all repeats

**Method 1 · Direct**  
Work estimate O(n²).

1. Rescan the array for every new value.
2. Then take only entries with count one.

```python
def direct(s):
    a,n = array(s)
    f = slow_counts(a)
    out = []
    for x in f:
        if f[x] == 1:
            out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Increment the entry for each value in one pass.
2. Preserve first-appearance order and take only entries with count one.

```python
def improved(s):
    a,n = array(s)
    f = frequencies(a)
    out = []
    for x in f:
        if f[x] == 1:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** In input order, the value counts are 0 × 1.
- **Row 2** In input order, the value counts are 3 × 3.
- **Row 3** In input order, the value counts are 5 × 2, 1 × 2, 2 × 1.

### 280. Ones first

**Method 1 · Direct**  
Work estimate O(n).

1. Separate the values into ordered groups.
2. Concatenate those groups without disturbing their internal order.

```python
def direct(s):
    a,n = array(s)
    first, middle, rest = [], [], []
    for x in a:
        if x == 1:
            first.append(x)
        else:
            rest.append(x)
    return first+middle+rest

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Write the first group from the left and the last group from the right in reverse traversal order.
2. This uses one output buffer.

```python
def improved(s):
    a,n = array(s)
    out = [0]*n
    p = 0
    for x in a:
        if x == 1:
            out[p] = x
            p += 1
    q = n-1
    for j in back(n-1,0):
        x = a[j]
        if not (x == 1):
            out[q] = x
            q -= 1
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The first group contains 0 of the 1 original entries.
- **Row 2** The first group contains 3 of the 3 original entries.
- **Row 3** The first group contains 1 of the 7 original entries.

### 281. Evens, zeros and odds

**Method 1 · Direct**  
Work estimate O(n).

1. Separate the values into ordered groups.
2. Concatenate those groups without disturbing their internal order.

```python
def direct(s):
    a,n = array(s)
    first, middle, rest = [], [], []
    for x in a:
        if x != 0 and x%2 == 0:
            first.append(x)
        elif x == 0:
            middle.append(x)
        else:
            rest.append(x)
    return first+middle+rest

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Write the first group from the left and the last group from the right in reverse traversal order.
2. This uses one output buffer.
3. Unfilled slots remain zero.

```python
def improved(s):
    a,n = array(s)
    out = [0]*n
    p = 0
    for x in a:
        if x != 0 and x%2 == 0:
            out[p] = x
            p += 1
    q = n-1
    for j in back(n-1,0):
        x = a[j]
        if x%2 == 1:
            out[q] = x
            q -= 1
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The even count is 1 and the odd count is 0. Zero counts as even.
- **Row 2** The even count is 0 and the odd count is 3.
- **Row 3** The even count is 4 and the odd count is 3. Zero counts as even.

### 282. Multiples of three first

**Method 1 · Direct**  
Work estimate O(n).

1. Separate the values into ordered groups.
2. Concatenate those groups without disturbing their internal order.

```python
def direct(s):
    a,n = array(s)
    first, middle, rest = [], [], []
    for x in a:
        if x%3 == 0:
            first.append(x)
        else:
            rest.append(x)
    return first+middle+rest

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Write the first group from the left and the last group from the right in reverse traversal order.
2. This uses one output buffer.

```python
def improved(s):
    a,n = array(s)
    out = [0]*n
    p = 0
    for x in a:
        if x%3 == 0:
            out[p] = x
            p += 1
    q = n-1
    for j in back(n-1,0):
        x = a[j]
        if not (x%3 == 0):
            out[q] = x
            q -= 1
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The first group contains 1 of the 1 original entries.
- **Row 2** The first group contains 0 of the 3 original entries.
- **Row 3** The first group contains 4 of the 7 original entries.

### 283. Reverse the array

**Method 1 · Direct**  
Work estimate O(n).

1. Collect values from the selected positions.
2. Fill those positions from the end of the saved list.

```python
def direct(s):
    a,n = array(s)
    reverse_slots(a,every,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Use two indices moving inward.
2. Skip ineligible slots on either side and swap each matched pair in place.

```python
def improved(s):
    a,n = array(s)
    reverse_slots(a,every,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** The values change at positions 1, 2, 3, 4. The first change is 3 to 2.
- **Row 3** The values change at positions 1, 2, 3, 4, 5, 6. The first change is 5 to 1.

### 284. Reverse even entries

**Method 1 · Direct**  
Work estimate O(n).

1. Collect values from the selected positions.
2. Fill those positions from the end of the saved list.

```python
def direct(s):
    a,n = array(s)
    reverse_slots(a,is_even,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Use two indices moving inward.
2. Skip ineligible slots on either side and swap each matched pair in place.

```python
def improved(s):
    a,n = array(s)
    reverse_slots(a,is_even,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** All positions retain their original values.
- **Row 3** The values change at positions 2, 5. The first change is -4 to -2.

### 285. Reverse positive entries

**Method 1 · Direct**  
Work estimate O(n).

1. Collect values from the selected positions.
2. Fill those positions from the end of the saved list.

```python
def direct(s):
    a,n = array(s)
    reverse_slots(a,positive,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Use two indices moving inward.
2. Skip ineligible slots on either side and swap each matched pair in place.

```python
def improved(s):
    a,n = array(s)
    reverse_slots(a,positive,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** The values change at positions 1, 2, 3, 4. The first change is 3 to 2.
- **Row 3** The values change at positions 1, 6. The first change is 5 to 1.

### 286. Rotate left

**Method 1 · Direct**  
Work estimate O(n(k mod n + 1)).

1. Drop full turns using the remainder.
2. Rotate by one position repeatedly for the remaining steps.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    k = number(arg)
    k %= n
    for _ in span(1,k):
        a = a[1:]+a[:1]
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Convert the shift to a single cut point in leftward order.
2. Join the suffix and prefix just once.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    k = number(arg)
    k = k%n
    return a[k:]+a[:k]

run(improved)
```

**First three examples explained**

- **Row 1** A shift by 0 on 2 positions leaves 0 steps.
- **Row 2** A shift by 2 on 2 positions leaves 0 steps.
- **Row 3** A shift by 4 on 3 positions leaves 1 step.

### 287. Rotate right

**Method 1 · Direct**  
Work estimate O(n(k mod n + 1)).

1. Drop full turns using the remainder.
2. Rotate by one position repeatedly for the remaining steps.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    k = number(arg)
    k %= n
    for _ in span(1,k):
        a = a[-1:]+a[:-1]
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Convert the shift to a single cut point in leftward order.
2. Join the suffix and prefix just once.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    k = number(arg)
    k = -k%n
    return a[k:]+a[:k]

run(improved)
```

**First three examples explained**

- **Row 1** A shift by 0 on 2 positions leaves 0 steps.
- **Row 2** A shift by 2 on 2 positions leaves 0 steps.
- **Row 3** A shift by 4 on 3 positions leaves 1 step.

### 288. Parity colors

**Method 1 · Direct**  
Work estimate O(n).

1. First label every parity.
2. Attach the corresponding values in a second pass.

```python
def direct(s):
    a,n = array(s)
    marks = []
    for x in a:
        if x%2:
            marks.append("W:")
        else:
            marks.append("Y:")
    for j in span(0,n-1):
        marks[j] += show(a[j])
    return marks

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Index the two labels by parity.
2. Write each labeled value back to its own position.

```python
def improved(s):
    a,n = array(s)
    tags = ["Y:","W:"]
    for j in span(0,n-1):
        a[j] = tags[a[j]%2]+show(a[j])
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The even count is 0 and the odd count is 1.
- **Row 2** The even count is 3 and the odd count is 0. Zero counts as even.
- **Row 3** The even count is 3 and the odd count is 2.

### 289. Two parity rows

**Method 1 · Direct**  
Work estimate O(n).

1. Collect even entries, then scan again for odd entries.
2. Print both rows.

```python
def direct(s):
    a,n = array(s)
    out = []
    for k in [0,1]:
        row = []
        for x in a:
            if x%2 == k:
                row.append(x)
        out.append(row)
    return rows(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Create two empty rows.
2. Route each value to its row in a single scan.

```python
def improved(s):
    a,n = array(s)
    out = [[],[]]
    for x in a:
        out[x%2].append(x)
    return rows(out)

run(improved)
```

**First three examples explained**

- **Row 1** The even count is 0 and the odd count is 1.
- **Row 2** The even count is 3 and the odd count is 0. Zero counts as even.
- **Row 3** The even count is 3 and the odd count is 2.

### 290. Reverse even and odd entries

**Method 1 · Direct**  
Work estimate O(n).

1. Collect values from the selected positions.
2. Fill those positions from the end of the saved list.

```python
def direct(s):
    a,n = array(s)
    reverse_slots(a,is_even,False)
    reverse_slots(a,is_odd,False)
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Use two indices moving inward.
2. Skip ineligible slots on either side and swap each matched pair in place.

```python
def improved(s):
    a,n = array(s)
    reverse_slots(a,is_even,True)
    reverse_slots(a,is_odd,True)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** All positions retain their original values.
- **Row 3** The values change at positions 1, 2, 5, 6. The first change is 5 to 1.

### 291. Swap the extremes

**Method 1 · Direct**  
Work estimate O(n log n).

1. Get the endpoints of a sorted copy.
2. Replace original values only once, using mutually exclusive branches.

```python
def direct(s):
    a,n = array(s)
    b = merge_sort(a)
    lo,hi = b[0],b[-1]
    for j in span(0,n-1):
        if a[j] == lo:
            a[j] = hi
        elif a[j] == hi:
            a[j] = lo
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Find the two extremes without sorting.
2. Revisit each entry and exchange them, leaving equal extremes unchanged.

```python
def improved(s):
    a,n = array(s)
    lo,hi = extreme(a,False),extreme(a,True)
    for j in span(0,n-1):
        if a[j] == lo:
            a[j] = hi
        elif a[j] == hi:
            a[j] = lo
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** All positions retain their original values.
- **Row 3** The values change at positions 1, 2, 3, 4. The first change is 5 to 1.

### 292. Nearest integers

**Method 1 · Direct**  
Work estimate O(n).

1. Separate magnitude and sign.
2. Increase the integer part on a fraction of at least one half, then restore the sign.

```python
def direct(s):
    a,n = array(s)
    out = []
    for x in a:
        v = mag(x)//1
        if mag(x)-v >= 0.5:
            v += 1
        out.append(sign(x)*v)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Double the magnitude and add one before dividing by two with truncation.
2. Store the signed result in place.

```python
def improved(s):
    a,n = array(s)
    for j in span(0,n-1):
        a[j] = rounded(a[j])
    return a

run(improved)
```

**First three examples explained**

- **Row 1** An integer stays unchanged.
- **Row 2** The two half ties give −2 and 2.
- **Row 3** 1.49 is closer to 1 and −1.51 is closer to −2.

### 293. All subarrays

**Method 1 · Direct**  
Work estimate O(n³).

1. Enumerate every start and end.
2. Copy the block and apply the all subarrays requirement independently.

```python
def direct(s):
    a,n = array(s)
    ans = []
    for i in span(0,n-1):
        for j in span(i,n-1):
            block = a[i:j+1]
            ans.append([i+1,j+1])
    return rows(ans)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Emit endpoints directly without copying the block.
2. Keep the starting position fixed while increasing the end.

```python
def improved(s):
    a,n = array(s)
    ans = []
    for i in span(0,n-1):
        for j in span(i,n-1):
            ans.append([i+1,j+1])
    return rows(ans)

run(improved)
```

**First three examples explained**

- **Row 1** Exactly one interval qualifies.
- **Row 2** There are 3 qualifying intervals, including any valid singletons.
- **Row 3** There are 6 qualifying intervals, including any valid singletons.

### 294. At least three

**Method 1 · Direct**  
Work estimate O(n³).

1. Enumerate every start and end.
2. Copy the block and apply the at least three requirement independently.

```python
def direct(s):
    a,n = array(s)
    ans = []
    for i in span(0,n-1):
        for j in span(i,n-1):
            block = a[i:j+1]
            if j-i+1 >= 3:
                ans.append([i+1,j+1])
    return rows(ans)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Start the final index two positions beyond the first.
2. Emit just the endpoints without allocating slices.

```python
def improved(s):
    a,n = array(s)
    ans = []
    for i in span(0,n-1):
        for j in span(i+2,n-1):
            ans.append([i+1,j+1])
    return rows(ans)

run(improved)
```

**First three examples explained**

- **Row 1** No nonempty interval meets the stated length and order requirements.
- **Row 2** Exactly one interval qualifies.
- **Row 3** There are 3 qualifying intervals, including any valid singletons.

### 295. Increasing runs

**Method 1 · Direct**  
Work estimate O(n³).

1. Enumerate every start and end.
2. Copy the block and apply the increasing runs requirement independently.

```python
def direct(s):
    a,n = array(s)
    ans = []
    for i in span(0,n-1):
        for j in span(i,n-1):
            block = a[i:j+1]
            if ordered(block,True):
                ans.append([i+1,j+1])
    return rows(ans)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Extend each block while it increases.
2. Stop a start position permanently on the first nonincrease.

```python
def improved(s):
    a,n = array(s)
    ans = []
    for i in span(0,n-1):
        for j in span(i,n-1):
            if j > i and a[j] <= a[j-1]:
                break
            ans.append([i+1,j+1])
    return rows(ans)

run(improved)
```

**First three examples explained**

- **Row 1** Exactly one interval qualifies.
- **Row 2** There are 2 qualifying intervals, including any valid singletons.
- **Row 3** There are 4 qualifying intervals, including any valid singletons.

### 296. Runs containing a maximum

**Method 1 · Direct**  
Work estimate O(n³).

1. Enumerate every start and end.
2. Copy the block and apply the runs containing a maximum requirement independently.

```python
def direct(s):
    a,n = array(s)
    top = extreme(a,True)
    ans = []
    for i in span(0,n-1):
        for j in span(i,n-1):
            block = a[i:j+1]
            if ordered(block,True) and top in block:
                ans.append([i+1,j+1])
    return rows(ans)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. A strictly increasing block containing the largest value must end at it.
2. Extend to the first break and emit only those endings.

```python
def improved(s):
    a,n = array(s)
    top = extreme(a,True)
    ans = []
    for i in span(0,n-1):
        for j in span(i,n-1):
            if j > i and a[j] <= a[j-1]:
                break
            if a[j] != top:
                continue
            ans.append([i+1,j+1])
    return rows(ans)

run(improved)
```

**First three examples explained**

- **Row 1** The singleton contains its own maximum.
- **Row 2** Each singleton qualifies, while the equal pair is not increasing.
- **Row 3** Only intervals [1, 2] and [2, 2] contain 3 and increase strictly.

### 297. Increasing sums

**Method 1 · Direct**  
Work estimate O(n³).

1. Enumerate every start and end.
2. Copy the block and apply the increasing sums requirement independently.

```python
def direct(s):
    a,n = array(s)
    ans = []
    for i in span(0,n-1):
        for j in span(i,n-1):
            block = a[i:j+1]
            if ordered(block,True):
                ans.append(total(block))
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Extend each increasing block by one cell at a time.
2. Add the new entry to the previous sum instead of resumming.

```python
def improved(s):
    a,n = array(s)
    ans = []
    for i in span(0,n-1):
        value = 0
        for j in span(i,n-1):
            if j > i and a[j] <= a[j-1]:
                break
            value += a[j]
            ans.append(value)
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** Exactly one interval qualifies.
- **Row 2** There are 2 qualifying intervals, including any valid singletons.
- **Row 3** There are 6 qualifying intervals, including any valid singletons.

### 298. Increasing runs of length two or more

**Method 1 · Direct**  
Work estimate O(n³).

1. Enumerate every start and end.
2. Copy the block and apply the increasing runs of length two or more requirement independently.

```python
def direct(s):
    a,n = array(s)
    ans = 0
    for i in span(0,n-1):
        for j in span(i,n-1):
            block = a[i:j+1]
            if i < j and ordered(block,True):
                ans += 1
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Maintain the current rising run length.
2. A run of length r contributes r−1 valid blocks ending here.

```python
def improved(s):
    a,n = array(s)
    ans, run = 0, 0
    for j in span(0,n-1):
        if j > 0 and a[j] > a[j-1]:
            run += 1
        else:
            run = 1
        ans += run-1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** No nonempty interval meets the stated length and order requirements.
- **Row 2** No nonempty interval meets the stated length and order requirements.
- **Row 3** There are 3 qualifying intervals, including any valid singletons.

### 299. Positive runs

**Method 1 · Direct**  
Work estimate O(n³).

1. Enumerate every start and end.
2. Copy the block and apply the positive runs requirement independently.

```python
def direct(s):
    a,n = array(s)
    ans = []
    for i in span(0,n-1):
        for j in span(i,n-1):
            block = a[i:j+1]
            if i < j and extreme(block,False) > 0:
                ans.append([i+1,j+1])
    return rows(ans)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Stop at the first nonpositive entry.
2. Skip singletons and emit each longer positive extension.

```python
def improved(s):
    a,n = array(s)
    ans = []
    for i in span(0,n-1):
        for j in span(i,n-1):
            if a[j] <= 0:
                break
            if i == j:
                continue
            ans.append([i+1,j+1])
    return rows(ans)

run(improved)
```

**First three examples explained**

- **Row 1** A single entry is shorter than two.
- **Row 2** Zero separates the two positive values.
- **Row 3** Two pairs and the complete triple qualify.

### 300. Decreasing subarrays

**Method 1 · Direct**  
Work estimate O(n³).

1. Enumerate every start and end.
2. Copy the block and apply the decreasing subarrays requirement independently.

```python
def direct(s):
    a,n = array(s)
    ans = 0
    for i in span(0,n-1):
        for j in span(i,n-1):
            block = a[i:j+1]
            if ordered(block,False):
                ans += 1
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the length of the current descending run.
2. Add this length at each step, since singletons count.

```python
def improved(s):
    a,n = array(s)
    ans, run = 0, 0
    for j in span(0,n-1):
        if j > 0 and a[j] < a[j-1]:
            run += 1
        else:
            run = 1
        ans += run
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** Exactly one interval qualifies.
- **Row 2** There are 2 qualifying intervals, including any valid singletons.
- **Row 3** There are 6 qualifying intervals, including any valid singletons.

### 301. Contiguous match

**Method 1 · Direct**  
Work estimate O(mn).

1. Try every legal start in B.
2. Compare the entire pattern and advance only one position after a hit.

```python
def direct(s):
    a,b = two_arrays(s)
    return matches(a,b,False) > 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m+n).

1. Precompute the longest matching proper prefix for each pattern prefix.
2. On mismatch or success, reuse this length so overlapping matches survive.

```python
def improved(s):
    a,b = two_arrays(s)
    return matches(a,b,True) > 0

run(improved)
```

**First three examples explained**

- **Row 1** The two-entry pattern cannot fit into one position.
- **Row 2** A complete match starts at position 1.
- **Row 3** The two matches begin at positions 1 and 2.

### 302. Overlapping matches

**Method 1 · Direct**  
Work estimate O(mn).

1. Try every legal start in B.
2. Compare the entire pattern and advance only one position after a hit.

```python
def direct(s):
    a,b = two_arrays(s)
    return matches(a,b,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m+n).

1. Precompute the longest matching proper prefix for each pattern prefix.
2. On mismatch or success, reuse this length so overlapping matches survive.

```python
def improved(s):
    a,b = two_arrays(s)
    return matches(a,b,True)

run(improved)
```

**First three examples explained**

- **Row 1** The two-entry pattern cannot fit into one position.
- **Row 2** A complete match starts at position 1.
- **Row 3** The two matches begin at positions 1 and 2.

### 303. Longest positive subarray

**Method 1 · Direct**  
Work estimate O(n²).

1. Fix a starting position.
2. Extend the interval one value at a time, updating its length and respecting the endpoint tie rule.

```python
def direct(s):
    a,n = array(s)
    best = None
    ans = "NONE"
    for i in span(0,n-1):
        v = 0
        for j in span(i,n-1):
            if a[j] <= 0:
                break
            v += 1
            if best is None or v > best:
                best, ans = v, [i+1,j+1]
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Reset after each nonpositive entry.
2. Retain the first run that improves the best length.

```python
def improved(s):
    a,n = array(s)
    best, ans = None, "NONE"
    start, v = 0, 0
    for j in span(0,n-1):
        if a[j] <= 0:
            start, v = j+1, 0
            continue
        v += 1
        if best is None or v > best:
            best, ans = v, [start+1,j+1]
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** No position holds a positive value.
- **Row 2** The runs each have length one, so the earlier one wins.
- **Row 3** All three entries form one positive run.

### 304. Target sum

**Method 1 · Direct**  
Work estimate O(n²).

1. Fix a starting position.
2. Extend the interval one value at a time, updating its sum and respecting the endpoint tie rule.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    best = None
    ans = "NONE"
    for i in span(0,n-1):
        v = 0
        for j in span(i,n-1):
            v += a[j]
            if v == target:
                return [i+1,j+1]
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Store the first position of each prefix sum.
2. For each end, look for prefix minus target before recording the new prefix.
3. Compare pairs to settle ties.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    target = number(arg)
    first = {0:0}
    v = 0
    ans = None
    for j in span(1,n):
        v += a[j-1]
        if v-target in first:
            pair = [first[v-target]+1,j]
            if ans is None or pair < ans:
                ans = pair
        if v not in first:
            first[v] = j
    if ans is None:
        return "NONE"
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** The sole entry sums to 1, so no interval gives zero.
- **Row 2** The first singleton already has sum zero.
- **Row 3** 2 + (−1) = 1.

### 305. Best positive subarray

**Method 1 · Direct**  
Work estimate O(n²).

1. Fix a starting position.
2. Extend the interval one value at a time, updating its sum and respecting the endpoint tie rule.

```python
def direct(s):
    a,n = array(s)
    best = None
    ans = "NONE"
    for i in span(0,n-1):
        v = 0
        for j in span(i,n-1):
            if a[j] <= 0:
                break
            v += a[j]
            if best is None or v > best:
                best, ans = v, [i+1,j+1]
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Reset after each nonpositive entry.
2. Retain the first run that improves the best sum.

```python
def improved(s):
    a,n = array(s)
    best, ans = None, "NONE"
    start, v = 0, 0
    for j in span(0,n-1):
        if a[j] <= 0:
            start, v = j+1, 0
            continue
        v += a[j]
        if best is None or v > best:
            best, ans = v, [start+1,j+1]
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** No nonempty block contains only positive values.
- **Row 2** Two equal isolated values tie and the first position wins.
- **Row 3** The last value 5 beats the earlier sum 1 + 2.

### 306. Maximum subarray

**Method 1 · Direct**  
Work estimate O(n²).

1. Fix a starting position.
2. Extend the interval one value at a time, updating its sum and respecting the endpoint tie rule.

```python
def direct(s):
    a,n = array(s)
    best = None
    ans = "NONE"
    for i in span(0,n-1):
        v = 0
        for j in span(i,n-1):
            v += a[j]
            if best is None or v > best:
                best, ans = v, [i+1,j+1]
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Drop a negative prefix since it only hurts later sums.
2. Keep a zero prefix for earlier ties and allow a negative first answer.

```python
def improved(s):
    a,n = array(s)
    best, ans = None, "NONE"
    start, v = 0, 0
    for j in span(0,n-1):
        if v < 0:
            start, v = j, 0
        v += a[j]
        if best is None or v > best:
            best, ans = v, [start+1,j+1]
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** The single value −1 beats −3 and −4.
- **Row 2** All sums tie at zero, so [1, 1] comes first.
- **Row 3** 2 − 1 + 3 = 4, and extending by −5 lowers it.

### 307. Odd entries

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the odd entries task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x%2 == 1)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x%2 == 1:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Only position 1 qualifies. It holds 3.
- **Row 2** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 3** Positions 1, 3 qualify with values 9, 7, respectively.

### 308. Negative integer values

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the negative integer values task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(x < 0)
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if x < 0:
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Positions 1, 2, 3 qualify with values -3, -1, -3, respectively.
- **Row 3** Only position 3 qualifies. It holds -2.

### 309. Neighbor sums

**Method 1 · Direct**  
Work estimate O(n).

1. Collect each position’s existing neighbors.
2. Add their values, with zero for an isolated entry.

```python
def direct(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        out.append(total(adj(a,n,j)))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Process one neighboring pair at a time.
2. Add each endpoint to the other endpoint’s answer without building neighbor lists.

```python
def improved(s):
    a,n = array(s)
    out = [0]*n
    for j in span(1,n-1):
        out[j-1] += a[j]
        out[j] += a[j-1]
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The only position has no neighbors.
- **Row 2** Each output is the value at the other position.
- **Row 3** Endpoints have one neighbor and the two interior positions have two each.

### 310. Prime values

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the prime values task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(prime(x))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 1 qualifies. It holds 2.
- **Row 3** Positions 2, 3, 4, 5 qualify with values 3, 2, 3, 11, respectively.

## Unit 06. Rectangular matrices

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [311](#311-read-integer-matrix) · [331](#331-specified-row-sum) · [351](#351-only-positive-values) · [371](#371-rows-containing-a-maximum) · [391](#391-maximum-rectangle) · [411](#411-extract-even-entries).

### 311. Read integer matrix

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate a second grid.
2. Copy each entry to the same coordinates and print the copy.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[i][j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the original row order.
2. Format the rows directly and avoid the second grid.

```python
def improved(s):
    a, m, n = matrix(s)
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The dimensions describe 1 cell. The first output row is `0`.
- **Row 2** The dimensions describe 3 cells. The first output row is `3 1 -2`.
- **Row 3** The dimensions describe 6 cells. The first output row is `2 -3 2`.

### 312. Read decimal matrix

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate a second grid.
2. Copy each entry to the same coordinates and print the copy.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[i][j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the original row order.
2. Format the rows directly and avoid the second grid.

```python
def improved(s):
    a, m, n = matrix(s)
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The dimensions describe 1 cell. The first output row is `0`.
- **Row 2** The dimensions describe 3 cells. The first output row is `-1.5 -2 -1.5`.
- **Row 3** The dimensions describe 6 cells. The first output row is `2.5 0 -1`.

### 313. Write integer matrix

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate a second grid.
2. Copy each entry to the same coordinates and print the copy.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[i][j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the original row order.
2. Format the rows directly and avoid the second grid.

```python
def improved(s):
    a, m, n = matrix(s)
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The dimensions describe 1 cell. The first output row is `0`.
- **Row 2** The dimensions describe 3 cells. The first output row is `3 1 -2`.
- **Row 3** The dimensions describe 6 cells. The first output row is `2 -3 2`.

### 314. Write decimal matrix

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate a second grid.
2. Copy each entry to the same coordinates and print the copy.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[i][j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the original row order.
2. Format the rows directly and avoid the second grid.

```python
def improved(s):
    a, m, n = matrix(s)
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The dimensions describe 1 cell. The first output row is `0`.
- **Row 2** The dimensions describe 3 cells. The first output row is `-1.5 -2 -1.5`.
- **Row 3** The dimensions describe 6 cells. The first output row is `2.5 0 -1`.

### 315. Global maximum

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s)
    best = None
    for x in cells(a):
        best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** The selected entry is `0`. The result is `0`.
- **Row 2** The selected entries in row order are `-1.5 -2 -1.5`. The result is `-1.5`.
- **Row 3** The selected entries in row order are `2.5 0 -1 1 -3.5 2.5`. The result is `2.5`.

### 316. Even below 2015

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Test whether the list has any entries.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if is_even(x) and x < 2015:
            v.append(x)
    return size(v) > 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit cells in order.
2. Stop at the first decisive value and use the fallback only if the scan finishes.

```python
def improved(s):
    a, m, n = matrix(s)
    for x in cells(a):
        if is_even(x) and x < 2015:
            return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entry is `2014`. The result is `1`.
- **Row 3** The selected entries in row order are `0 -2`. The result is `1`.

### 317. Prime count

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if prime(x):
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    a, m, n = matrix(s)
    v = 0
    for x in cells(a):
        if prime(x):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entries in row order are `2 2`. The result is `2`.
- **Row 3** The selected entries in row order are `3 7 11`. The result is `3`.

### 318. Negative sum

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if x < 0:
            v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    a, m, n = matrix(s)
    v = 0
    for x in cells(a):
        if x < 0:
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entries in row order are `-1.5 -2 -1.5`. The result is `-5`.
- **Row 3** The selected entries in row order are `-1 -3.5`. The result is `-4.5`.

### 319. Order the matrix

**Method 1 · Direct**  
Work estimate O(P²).

1. Collect the values along the requested path and preserve their coordinates.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    path = collect(path_all(m,n))
    v = insertion(collect(take(a,path)))
    return put(a,path,v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(P log P).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    path = collect(path_all(m,n))
    v = merge_sort(collect(take(a,path)))
    return put(a,path,v)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 1), where -1.5 becomes -2.
- **Row 3** The first difference is at (1, 1), where 2.5 becomes -3.5.

### 320. Positive sum

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if x > 0:
            v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    a, m, n = matrix(s)
    v = 0
    for x in cells(a):
        if x > 0:
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** No cell meets the condition. The result is `0`.
- **Row 3** The selected entries in row order are `2.5 1 2.5`. The result is `6`.

### 321. Odd product

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Multiply the stored entries, starting at one.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if is_odd(x):
            v.append(x)
    return product(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to one.
2. Multiply only when the condition holds.

```python
def improved(s):
    a, m, n = matrix(s)
    v = 1
    for x in cells(a):
        if is_odd(x):
            v *= x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The only odd factor is 1.
- **Row 2** Both entries are even, so the empty product is one.
- **Row 3** 3 × 5 = 15.

### 322. Row sum

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in a[k]:
        v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = 0
    for x in a[k]:
        v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Row 1 contains `0`. Its result is `0`.
- **Row 2** Row 1 contains `-1.5 -2 -1.5`. Its result is `-5`.
- **Row 3** Row 2 contains `1 -3.5 2.5`. Its result is `0`.

### 323. Positive column product

**Method 1 · Direct**  
Work estimate O(m).

1. Collect the qualifying values in order.
2. Multiply the stored entries, starting at one.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in column(a,k):
        if x > 0:
            v.append(x)
    return product(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Initialize the result to one.
2. Multiply only when the condition holds.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = 1
    for x in column(a,k):
        if x > 0:
            v *= x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Column 1 contains `0` from top to bottom. Its result is `1`.
- **Row 2** Column 2 contains `1.5` from top to bottom. Its result is `1.5`.
- **Row 3** Column 2 contains `2 -1 3` from top to bottom. Its result is `6`.

### 324. Positive row sum

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in a[k]:
        if x > 0:
            v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = 0
    for x in a[k]:
        if x > 0:
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Row 1 contains `0`. Its result is `0`.
- **Row 2** Row 1 contains `-1.5 -2 -1.5`. Its result is `0`.
- **Row 3** Row 2 contains `1 -3.5 2.5`. Its result is `3.5`.

### 325. Even column product

**Method 1 · Direct**  
Work estimate O(m).

1. Collect the qualifying values in order.
2. Multiply the stored entries, starting at one.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in column(a,k):
        if is_even(x):
            v.append(x)
    return product(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Initialize the result to one.
2. Multiply only when the condition holds.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = 1
    for x in column(a,k):
        if is_even(x):
            v *= x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Column 1 contains `1` from top to bottom. Its result is `1`.
- **Row 2** Column 2 contains `0` from top to bottom. Its result is `0`.
- **Row 3** Column 2 contains `-4 2` from top to bottom. Its result is `-8`.

### 326. Positive mean

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Divide their total by the number stored, if nonzero.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if x > 0:
            v.append(x)
    return total(v)/size(v) if v else "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track both sum and count.
2. Divide only when at least one entry qualifies.

```python
def improved(s):
    a, m, n = matrix(s)
    v, count = 0, 0
    for x in cells(a):
        if x > 0:
            v += x
            count += 1
    if count == 0:
        return "NONE"
    return v/count

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** No cell meets the condition. The result is `NONE`.
- **Row 3** The selected entries in row order are `2.5 1 2.5`. The result is `2`.

### 327. Border sum

**Method 1 · Direct**  
Work estimate O(m + n).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in take(a,ring(m,n)):
        v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m + n).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    a, m, n = matrix(s)
    v = 0
    for x in take(a,ring(m,n)):
        v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The single corner counts once.
- **Row 2** All three cells are on the border, giving 6.
- **Row 3** The center 5 is excluded, leaving 45 − 5 = 40.

### 328. Positive geometric mean

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Use the number of factors as the root index.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if x > 0:
            v.append(x)
    return geo(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Feed positives one at a time into the scaled product.
2. Recover the root from the mantissa and scale.

```python
def improved(s):
    a, m, n = matrix(s)
    return geo(x for x in cells(a) if x > 0)

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** No cell meets the condition. The result is `NONE`.
- **Row 3** The selected entries in row order are `2.5 1 2.5`. The result is `1.842016`.

### 329. Absolute values

**Method 1 · Direct**  
Work estimate O(N).

1. Read an original entry.
2. Write its transformed value to a new matrix at the same position.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = mag(a[i][j])
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Each new value depends on just one original cell.
2. Overwrite that cell and move on.

```python
def improved(s):
    a, m, n = matrix(s)
    for i,j in path_all(m,n):
        a[i][j] = mag(a[i][j])
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 1), where -1.5 becomes 1.5.
- **Row 3** The first difference is at (1, 3), where -1 becomes 1.

### 330. Round the matrix

**Method 1 · Direct**  
Work estimate O(N).

1. Read an original entry.
2. Write its transformed value to a new matrix at the same position.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = rounded(a[i][j])
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Each new value depends on just one original cell.
2. Overwrite that cell and move on.

```python
def improved(s):
    a, m, n = matrix(s)
    for i,j in path_all(m,n):
        a[i][j] = rounded(a[i][j])
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 1), where 1.5 becomes 2.
- **Row 3** The first difference is at (1, 1), where 0.49 becomes 0.

### 331. Specified row sum

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in a[k]:
        v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = 0
    for x in a[k]:
        v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Row 1 contains `0`. Its result is `0`.
- **Row 2** Row 1 contains `-1.5 -2 -1.5`. Its result is `-5`.
- **Row 3** Row 2 contains `1 -3.5 2.5`. Its result is `0`.

### 332. Odd column sum

**Method 1 · Direct**  
Work estimate O(m).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in column(a,k):
        if is_odd(x):
            v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = 0
    for x in column(a,k):
        if is_odd(x):
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Column 1 contains `1` from top to bottom. Its result is `1`.
- **Row 2** Column 2 contains `2` from top to bottom. Its result is `0`.
- **Row 3** Column 2 contains `4 -4` from top to bottom. Its result is `0`.

### 333. Perfect number sum

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if perfect(x):
            v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    a, m, n = matrix(s)
    v = 0
    for x in cells(a):
        if perfect(x):
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entries in row order are `6 6`. The result is `12`.
- **Row 3** The selected entries in row order are `28 6`. The result is `34`.

### 334. Positive count

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if x > 0:
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    a, m, n = matrix(s)
    v = 0
    for x in cells(a):
        if x > 0:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** No cell meets the condition. The result is `0`.
- **Row 3** The selected entries in row order are `2.5 1 2.5`. The result is `3`.

### 335. Prime count

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if prime(x):
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    a, m, n = matrix(s)
    v = 0
    for x in cells(a):
        if prime(x):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entries in row order are `2 2`. The result is `2`.
- **Row 3** The selected entries in row order are `3 7 11`. The result is `3`.

### 336. Frequency of x

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    target = number(arg)
    v = []
    for x in cells(a):
        if x == target:
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    target = number(arg)
    v = 0
    for x in cells(a):
        if x == target:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entries in row order are `-1.5 -1.5`. The result is `2`.
- **Row 3** The selected entries in row order are `2.5 2.5`. The result is `2`.

### 337. Total digits

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Count their digits and add the counts.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        v.append(x)
    return total(size(digits(x)) for x in v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Add the digit count of each entry.

```python
def improved(s):
    a, m, n = matrix(s)
    v = 0
    for x in cells(a):
        v += size(digits(x))
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The entries have `1` digits respectively, for a total of 1.
- **Row 2** The entries have `2 3` digits respectively, for a total of 5.
- **Row 3** The entries have `3 3 1 5` digits respectively, for a total of 12.

### 338. Positive row count

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in a[k]:
        if x > 0:
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = 0
    for x in a[k]:
        if x > 0:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Row 1 contains `0`. Its result is `0`.
- **Row 2** Row 1 contains `-1.5 -2 -1.5`. Its result is `0`.
- **Row 3** Row 2 contains `1 -3.5 2.5`. Its result is `2`.

### 339. Perfect number row count

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in a[k]:
        if perfect(x):
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = 0
    for x in a[k]:
        if perfect(x):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Row 1 contains `1`. Its result is `0`.
- **Row 2** Row 1 contains `6 6`. Its result is `2`.
- **Row 3** Row 2 contains `6 -1`. Its result is `1`.

### 340. Negative count in a column

**Method 1 · Direct**  
Work estimate O(m).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in column(a,k):
        if x < 0:
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = 0
    for x in column(a,k):
        if x < 0:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Column 1 contains `0` from top to bottom. Its result is `0`.
- **Row 2** Column 2 contains `-2` from top to bottom. Its result is `1`.
- **Row 3** Column 2 contains `0 -3.5` from top to bottom. Its result is `1`.

### 341. Positive border count

**Method 1 · Direct**  
Work estimate O(m + n).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in take(a,ring(m,n)):
        if x > 0:
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m + n).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    a, m, n = matrix(s)
    v = 0
    for x in take(a,ring(m,n)):
        if x > 0:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** A one-cell perimeter has a single position and no separate corners.
- **Row 2** The perimeter in visiting order is `1 2 3`. Each of its 3 positions occurs once.
- **Row 3** The perimeter in visiting order is `1 2 3 6 9 8 7 4`. Each of its 8 positions occurs once.

### 342. Count local maxima

**Method 1 · Direct**  
Work estimate O(N).

1. Collect up to eight neighbors.
2. Test the strict comparisons and exclude isolated cells.

```python
def direct(s):
    a, m, n = matrix(s)
    ans = 0
    for i,j in path_all(m,n):
        v = collect(neighbors(a,m,n,i,j))
        if peak(a[i][j],v,False):
            ans += 1
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track the comparisons that can still hold.
2. Stop when all fail, and require at least one neighbor.

```python
def improved(s):
    a, m, n = matrix(s)
    ans = 0
    for i,j in path_all(m,n):
        above, below, seen = True, False, False
        for x in neighbors(a,m,n,i,j):
            seen = True
            above = above and x < a[i][j]
            below = below and x > a[i][j]
            if not above and not below:
                break
        if seen and (above or below):
            ans += 1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** No cell is strictly extreme in the required direction.
- **Row 2** No cell is strictly extreme in the required direction.
- **Row 3** The qualifying cells are (1, 1), (1, 3), (3, 1).

### 343. Count local extrema

**Method 1 · Direct**  
Work estimate O(N).

1. Collect up to eight neighbors.
2. Test the strict comparisons and exclude isolated cells.

```python
def direct(s):
    a, m, n = matrix(s)
    ans = 0
    for i,j in path_all(m,n):
        v = collect(neighbors(a,m,n,i,j))
        if peak(a[i][j],v,True):
            ans += 1
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track the comparisons that can still hold.
2. Stop when all fail, and require at least one neighbor.

```python
def improved(s):
    a, m, n = matrix(s)
    ans = 0
    for i,j in path_all(m,n):
        above, below, seen = True, True, False
        for x in neighbors(a,m,n,i,j):
            seen = True
            above = above and x < a[i][j]
            below = below and x > a[i][j]
            if not above and not below:
                break
        if seen and (above or below):
            ans += 1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** No cell is strictly extreme in the required direction.
- **Row 2** No cell is strictly extreme in the required direction.
- **Row 3** The qualifying cells are (1, 2), (2, 2).

### 344. Distinct entries

**Method 1 · Direct**  
Work estimate O(N log N).

1. Sort all entries.
2. Count the first value and each change to a new value.

```python
def direct(s):
    a, m, n = matrix(s)
    v = merge_sort(collect(cells(a)))
    return 1 + count_flags(v[j] != v[j-1] for j in span(1,m*n-1))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N) expected.

1. Update one counter for each value.
2. Count the keys once.

```python
def improved(s):
    a, m, n = matrix(s)
    return size(frequencies(cells(a)))

run(improved)
```

**First three examples explained**

- **Row 1** 1 positions contain 1 distinct values.
- **Row 2** 3 positions contain 2 distinct values.
- **Row 3** 6 positions contain 5 distinct values.

### 345. Sum local extrema

**Method 1 · Direct**  
Work estimate O(N).

1. Collect up to eight neighbors.
2. Test the strict comparisons and exclude isolated cells.

```python
def direct(s):
    a, m, n = matrix(s)
    ans = 0
    for i,j in path_all(m,n):
        v = collect(neighbors(a,m,n,i,j))
        if peak(a[i][j],v,True):
            ans += a[i][j]
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track the comparisons that can still hold.
2. Stop when all fail, and require at least one neighbor.

```python
def improved(s):
    a, m, n = matrix(s)
    ans = 0
    for i,j in path_all(m,n):
        above, below, seen = True, True, False
        for x in neighbors(a,m,n,i,j):
            seen = True
            above = above and x < a[i][j]
            below = below and x > a[i][j]
            if not above and not below:
                break
        if seen and (above or below):
            ans += a[i][j]
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** No cell is strictly extreme in the required direction.
- **Row 2** No cell is strictly extreme in the required direction.
- **Row 3** The qualifying cells are (1, 2), (2, 2).

### 346. Queen cells

**Method 1 · Direct**  
Work estimate O(N(m + n)).

1. Visit each cell as a candidate.
2. Rescan its lines to determine the required extremes.

```python
def direct(s):
    a, m, n = matrix(s)
    out = 0
    for i,j in path_all(m,n):
        r = extreme(a[i],True)
        c = extreme(collect(column(a,j)),True)
        ok = r == c == a[i][j]
        for t in span(-m,m):
            for k in [j+t,j-t]:
                if 0 <= i+t < m and 0 <= k < n and a[i+t][k] > r:
                    ok = False
        if ok:
            out += 1
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Store each line’s extreme once.
2. Identify diagonals by equal index sums or differences.
3. Look up those values for each cell.

```python
def improved(s):
    a, m, n = matrix(s)
    rmax = []
    for row in a:
        rmax.append(extreme(row,True))
    col = []
    for j in span(0,n-1):
        col.append(extreme(collect(column(a,j)),True))
    d, e = {}, {}
    for i,j in path_all(m,n):
        x = a[i][j]
        if i-j not in d or x > d[i-j]:
            d[i-j] = x
        if i+j not in e or x > e[i+j]:
            e[i+j] = x
    out = 0
    for i,j in path_all(m,n):
        r,c = rmax[i],col[j]
        if r == c == d[i-j] == e[i+j] == a[i][j]:
            out += 1
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The single value has no larger competitor.
- **Row 2** All three tied entries qualify.
- **Row 3** The bottom two 3s tie and dominate their lines.

### 347. Saddle cells

**Method 1 · Direct**  
Work estimate O(N(m + n)).

1. Visit each cell as a candidate.
2. Rescan its lines to determine the required extremes.

```python
def direct(s):
    a, m, n = matrix(s)
    out = 0
    for i,j in path_all(m,n):
        r = extreme(a[i],True)
        c = extreme(collect(column(a,j)),False)
        if r == c == a[i][j]:
            out += 1
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Store each line’s extreme once.
2. Look up those values for each cell.

```python
def improved(s):
    a, m, n = matrix(s)
    rmax = []
    for row in a:
        rmax.append(extreme(row,True))
    col = []
    for j in span(0,n-1):
        col.append(extreme(collect(column(a,j)),False))
    out = 0
    for i,j in path_all(m,n):
        r,c = rmax[i],col[j]
        if r == c == a[i][j]:
            out += 1
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The first difference is at (1, 1), where 0 becomes 1.
- **Row 2** The dimensions change from 1 × 3 to 1 × 1. The new first row is `3`.
- **Row 3** The dimensions change from 3 × 3 to 1 × 1. The new first row is `2`.

### 348. A positive value

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Test whether the list has any entries.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if x > 0:
            v.append(x)
    return size(v) > 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit cells in order.
2. Stop at the first decisive value and use the fallback only if the scan finishes.

```python
def improved(s):
    a, m, n = matrix(s)
    for x in cells(a):
        if x > 0:
            return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** No cell meets the condition. The result is `0`.
- **Row 3** The selected entries in row order are `2.5 1 2.5`. The result is `1`.

### 349. A perfect number

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Test whether the list has any entries.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if perfect(x):
            v.append(x)
    return size(v) > 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit cells in order.
2. Stop at the first decisive value and use the fallback only if the scan finishes.

```python
def improved(s):
    a, m, n = matrix(s)
    for x in cells(a):
        if perfect(x):
            return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entries in row order are `6 6`. The result is `1`.
- **Row 3** The selected entries in row order are `28 6`. The result is `1`.

### 350. An odd value

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Test whether the list has any entries.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if is_odd(x):
            v.append(x)
    return size(v) > 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit cells in order.
2. Stop at the first decisive value and use the fallback only if the scan finishes.

```python
def improved(s):
    a, m, n = matrix(s)
    for x in cells(a):
        if is_odd(x):
            return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** The selected entry is `1`. The result is `1`.
- **Row 2** No cell meets the condition. The result is `0`.
- **Row 3** The selected entries in row order are `3 5`. The result is `1`.

### 351. Only positive values

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Check that the violation list is empty.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if x <= 0:
            v.append(x)
    return size(v) == 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit cells in order.
2. Stop at the first decisive value and use the fallback only if the scan finishes.

```python
def improved(s):
    a, m, n = matrix(s)
    for x in cells(a):
        if x <= 0:
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entries in row order are `2 3`. The result is `1`.
- **Row 3** The selected entries in row order are `1 4`. The result is `0`.

### 352. Row order

**Method 1 · Direct**  
Work estimate O(n²).

1. Compare every earlier entry with every later entry.
2. Reject a tie or a reversed pair.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = a[k]
    d = size(v)
    for p in span(0,d-1):
        for q in span(p+1,d-1):
            if v[p] >= v[q]:
                return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Compare consecutive entries only.
2. Transitivity guarantees the order for all more distant pairs.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = a[k]
    d = size(v)
    return ordered(v,True)

run(improved)
```

**First three examples explained**

- **Row 1** Row 1 contains `2`. Its result is `1`.
- **Row 2** Row 1 contains `1 2 3`. Its result is `1`.
- **Row 3** Row 2 contains `2 1`. Its result is `0`.

### 353. Column order

**Method 1 · Direct**  
Work estimate O(m²).

1. Compare every earlier entry with every later entry.
2. Reject a tie or a reversed pair.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = collect(column(a,k))
    d = size(v)
    for p in span(0,d-1):
        for q in span(p+1,d-1):
            if v[p] <= v[q]:
                return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Compare consecutive entries only.
2. Transitivity guarantees the order for all more distant pairs.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = collect(column(a,k))
    d = size(v)
    return ordered(v,False)

run(improved)
```

**First three examples explained**

- **Row 1** Column 1 contains `2` from top to bottom. Its result is `1`.
- **Row 2** Column 1 contains `3 2 1` from top to bottom. Its result is `1`.
- **Row 3** Column 2 contains `3 3` from top to bottom. Its result is `0`.

### 354. Decreasing both ways

**Method 1 · Direct**  
Work estimate O(N).

1. Transpose to turn columns into rows.
2. Test each original and transposed row.

```python
def direct(s):
    a, m, n = matrix(s)
    for row in a+flip(a,m,n):
        if not ordered(row,False):
            return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Check the cell directly above and the one on the left when present.
2. Reject the first failed comparison.

```python
def improved(s):
    a, m, n = matrix(s)
    for i,j in path_all(m,n):
        if i and a[i-1][j] <= a[i][j]:
            return False
        if j and a[i][j-1] <= a[i][j]:
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** The rows and columns contain 0 adjacent comparisons. Every comparison passes.
- **Row 2** The rows and columns contain 4 adjacent comparisons. Every comparison passes.
- **Row 3** The rows and columns contain 4 adjacent comparisons. At least one comparison fails.

### 355. Rows with only negative entries

**Method 1 · Direct**  
Work estimate O(N).

1. Count all matches on each line.
2. Decide whether its index belongs in the result.

```python
def direct(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = count_flags(x >= 0 for x in v) == 0
        if ok:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track whether the required condition holds.
2. Stop inspecting the line as soon as its status is settled.

```python
def improved(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = True
        for x in v:
            if x >= 0:
                ok = False
                break
        if ok:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No row satisfies the requirement.
- **Row 2** The qualifying row indices are `1`, in input order.
- **Row 3** No row satisfies the requirement.

### 356. Rows with only even entries

**Method 1 · Direct**  
Work estimate O(N).

1. Count all matches on each line.
2. Decide whether its index belongs in the result.

```python
def direct(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = count_flags(is_odd(x) for x in v) == 0
        if ok:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track whether the required condition holds.
2. Stop inspecting the line as soon as its status is settled.

```python
def improved(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = True
        for x in v:
            if is_odd(x):
                ok = False
                break
        if ok:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No row satisfies the requirement.
- **Row 2** The qualifying row indices are `1`, in input order.
- **Row 3** The qualifying row indices are `2`, in input order.

### 357. Rows with a prime

**Method 1 · Direct**  
Work estimate O(N).

1. Count all matches on each line.
2. Decide whether its index belongs in the result.

```python
def direct(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = count_flags(prime(x) for x in v) > 0
        if ok:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track whether the required condition holds.
2. Stop inspecting the line as soon as its status is settled.

```python
def improved(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = False
        for x in v:
            if prime(x):
                ok = True
                break
        if ok:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No row satisfies the requirement.
- **Row 2** The qualifying row indices are `1`, in input order.
- **Row 3** The qualifying row indices are `1 2`, in input order.

### 358. Rows with an even value

**Method 1 · Direct**  
Work estimate O(N).

1. Count all matches on each line.
2. Decide whether its index belongs in the result.

```python
def direct(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = count_flags(is_even(x) for x in v) > 0
        if ok:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track whether the required condition holds.
2. Stop inspecting the line as soon as its status is settled.

```python
def improved(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = False
        for x in v:
            if is_even(x):
                ok = True
                break
        if ok:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No row satisfies the requirement.
- **Row 2** The qualifying row indices are `1`, in input order.
- **Row 3** The qualifying row indices are `1 2`, in input order.

### 359. Rows with a negative value

**Method 1 · Direct**  
Work estimate O(N).

1. Count all matches on each line.
2. Decide whether its index belongs in the result.

```python
def direct(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = count_flags(x < 0 for x in v) > 0
        if ok:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track whether the required condition holds.
2. Stop inspecting the line as soon as its status is settled.

```python
def improved(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = False
        for x in v:
            if x < 0:
                ok = True
                break
        if ok:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No row satisfies the requirement.
- **Row 2** The qualifying row indices are `1`, in input order.
- **Row 3** The qualifying row indices are `1 2`, in input order.

### 360. Columns with a perfect square

**Method 1 · Direct**  
Work estimate O(N).

1. Count all matches on each line.
2. Decide whether its index belongs in the result.

```python
def direct(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,n-1):
        v = collect(column(a,j))
        ok = count_flags(is_square(x) for x in v) > 0
        if ok:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track whether the required condition holds.
2. Stop inspecting the line as soon as its status is settled.

```python
def improved(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,n-1):
        v = collect(column(a,j))
        ok = False
        for x in v:
            if is_square(x):
                ok = True
                break
        if ok:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No column satisfies the requirement.
- **Row 2** The qualifying column indices are `1 2`, in input order.
- **Row 3** The qualifying column indices are `1 2`, in input order.

### 361. Rows with negative, zero and positive entries

**Method 1 · Direct**  
Work estimate O(N).

1. Count all matches on each line.
2. Decide whether its index belongs in the result.

```python
def direct(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = count_flags(x < 0 for x in v) and count_flags(x == 0 for x in v) and count_flags(x > 0 for x in v)
        if ok:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track whether the required condition holds.
2. Stop inspecting the line as soon as its status is settled.

```python
def improved(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        pos, neg, zero = False, False, False
        for x in v:
            pos = pos or x > 0
            neg = neg or x < 0
            zero = zero or x == 0
            if pos and neg and zero:
                break
        ok = pos and neg and zero
        if ok:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No row satisfies the requirement.
- **Row 2** The qualifying row indices are `1`, in input order.
- **Row 3** The qualifying row indices are `1 2`, in input order.

### 362. Rows with strictly decreasing entries

**Method 1 · Direct**  
Work estimate O(Nn).

1. Test every pair on the line.
2. Record the line only if every comparison holds.

```python
def direct(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        d = size(v)
        ok = True
        for p in span(0,d-1):
            for q in span(p+1,d-1):
                if v[p] <= v[q]:
                    ok = False
        if ok:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Check adjacent positions for strict order.
2. Stop on the first violation.

```python
def improved(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = ordered(v,False)
        if ok:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The qualifying row indices are `1`, in input order.
- **Row 2** No row satisfies the requirement.
- **Row 3** The qualifying row indices are `1`, in input order.

### 363. Columns with strictly increasing entries

**Method 1 · Direct**  
Work estimate O(Nm).

1. Test every pair on the line.
2. Record the line only if every comparison holds.

```python
def direct(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,n-1):
        v = collect(column(a,j))
        d = size(v)
        ok = True
        for p in span(0,d-1):
            for q in span(p+1,d-1):
                if v[p] >= v[q]:
                    ok = False
        if ok:
            out.append(j+1)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Check adjacent positions for strict order.
2. Stop on the first violation.

```python
def improved(s):
    a, m, n = matrix(s)
    out = []
    for j in span(0,n-1):
        v = collect(column(a,j))
        ok = ordered(v,True)
        if ok:
            out.append(j+1)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The qualifying column indices are `1`, in input order.
- **Row 2** No column satisfies the requirement.
- **Row 3** The qualifying column indices are `1`, in input order.

### 364. Submatrix test

**Method 1 · Direct**  
Work estimate O(Nhw).

1. Try all top-left corners where the pattern fits.
2. Copy each block and compare it with the pattern.

```python
def direct(s):
    a, h, w = matrix(s)
    b, m, n = matrix("\n".join(s.splitlines()[h+1:]))
    hits = 0
    for i in span(0,m-h):
        for j in span(0,n-w):
            block = []
            for r in span(i,i+h-1):
                block.append(b[r][j:j+w])
            if block == a:
                hits += 1
    return hits > 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(Nhw).

1. Compare cells at their offsets.
2. Skip a corner after one mismatch and return on the first match.

```python
def improved(s):
    a, h, w = matrix(s)
    b, m, n = matrix("\n".join(s.splitlines()[h+1:]))
    hits = 0
    for i in span(0,m-h):
        for j in span(0,n-w):
            ok = True
            for r,c in path_all(h,w):
                if a[r][c] != b[i+r][j+c]:
                    ok = False
                    break
            if ok:
                return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** Two rows cannot fit in a single row.
- **Row 2** The matrices coincide, so the first corner works.
- **Row 3** There is already a complete match in the first two cells.

### 365. Submatrix frequency

**Method 1 · Direct**  
Work estimate O(Nhw).

1. Try all top-left corners where the pattern fits.
2. Copy each block and compare it with the pattern.

```python
def direct(s):
    a, h, w = matrix(s)
    b, m, n = matrix("\n".join(s.splitlines()[h+1:]))
    hits = 0
    for i in span(0,m-h):
        for j in span(0,n-w):
            block = []
            for r in span(i,i+h-1):
                block.append(b[r][j:j+w])
            if block == a:
                hits += 1
    return hits

run(direct)
```

**Method 2 · Improved**  
Work estimate O(Nhw).

1. Compare cells at their offsets.
2. Skip a corner after one mismatch and continue one column at a time to include overlaps.

```python
def improved(s):
    a, h, w = matrix(s)
    b, m, n = matrix("\n".join(s.splitlines()[h+1:]))
    hits = 0
    for i in span(0,m-h):
        for j in span(0,n-w):
            ok = True
            for r,c in path_all(h,w):
                if a[r][c] != b[i+r][j+c]:
                    ok = False
                    break
            if ok:
                hits += 1
    return hits

run(improved)
```

**First three examples explained**

- **Row 1** The pattern is taller than the target.
- **Row 2** An exact fit gives one placement.
- **Row 3** Two horizontal starts on each of two rows give four placements.

### 366. First even entry

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Read the first match if one exists.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if is_even(x):
            v.append(x)
    return v[0] if v else "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit cells in order.
2. Stop at the first decisive value and use the fallback only if the scan finishes.

```python
def improved(s):
    a, m, n = matrix(s)
    for x in cells(a):
        if is_even(x):
            return x
    return "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** The selected entries in row order are `0 2`. The result is `0`.
- **Row 3** The selected entries in row order are `4 6 -4 2`. The result is `4`.

### 367. Largest entry

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s)
    best = None
    for x in cells(a):
        best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** The selected entry is `0`. The result is `0`.
- **Row 2** The selected entries in row order are `3 1 -2`. The result is `3`.
- **Row 3** The selected entries in row order are `2 -3 2 0 4 -1`. The result is `4`.

### 368. Second distinct maximum

**Method 1 · Direct**  
Work estimate O(N log N).

1. Sort all values.
2. Skip copies of the largest entry from the end.

```python
def direct(s):
    a, m, n = matrix(s)
    v = merge_sort(collect(cells(a)))
    for x in rev(v):
        if x < v[-1]:
            return x
    return "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track two distinct leaders.
2. Demote the old maximum on a new record and ignore ties.

```python
def improved(s):
    a, m, n = matrix(s)
    first, second = None, None
    for x in cells(a):
        if first is None or x > first:
            first, second = x, first
        elif x < first and (second is None or x > second):
            second = x
    return second if second is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** There is only one entry, so a second choice is impossible.
- **Row 2** In ascending order the entries are `-2 1 3`. The answer is `1`.
- **Row 3** In ascending order the entries are `-3 -1 0 2 2 4`. The answer is `2`.

### 369. First positive entry

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Read the first match if one exists.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if x > 0:
            v.append(x)
    return v[0] if v else "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit cells in order.
2. Stop at the first decisive value and use the fallback only if the scan finishes.

```python
def improved(s):
    a, m, n = matrix(s)
    for x in cells(a):
        if x > 0:
            return x
    return "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** No cell meets the condition. The result is `NONE`.
- **Row 3** The selected entries in row order are `2.5 1 2.5`. The result is `2.5`.

### 370. Largest negative entry

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if x < 0:
            v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s)
    best = None
    for x in cells(a):
        if x < 0:
            best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** The selected entries in row order are `-1.5 -2 -1.5`. The result is `-1.5`.
- **Row 3** The selected entries in row order are `-1 -3.5`. The result is `-1`.

### 371. Rows containing a maximum

**Method 1 · Direct**  
Work estimate O(N).

1. Write down each line’s score.
2. Find the best score and gather all indices with that score.

```python
def direct(s):
    a, m, n = matrix(s)
    scores = []
    for v in a:
        scores.append(extreme(v,True))
    best = extreme(scores,True)
    return collect(j+1 for j in span(0,size(scores)-1) if scores[j] == best)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the best score seen so far.
2. Reset the index list on improvement and append on a tie.

```python
def improved(s):
    a, m, n = matrix(s)
    out, best, j = [], None, 0
    for v in a:
        j += 1
        score = extreme(v,True)
        if best is None or score > best:
            best, out = score, [j]
        elif score == best:
            out.append(j)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The qualifying row indices are `1`, in input order.
- **Row 2** The qualifying row indices are `1`, in input order.
- **Row 3** The qualifying row indices are `3`, in input order.

### 372. Maximum in row k

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in a[k]:
        v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    best = None
    for x in a[k]:
        best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** Row 1 contains `0`. Its result is `0`.
- **Row 2** Row 1 contains `-1.5 -2 -1.5`. Its result is `-1.5`.
- **Row 3** Row 2 contains `1 -3.5 2.5`. Its result is `2.5`.

### 373. Minimum in column k

**Method 1 · Direct**  
Work estimate O(m).

1. Collect the qualifying values in order.
2. Scan the list for its smallest entry.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    v = []
    for x in column(a,k):
        v.append(x)
    return extreme(v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    best = None
    for x in column(a,k):
        best = x if best is None or x < best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** Column 1 contains `0` from top to bottom. Its result is `0`.
- **Row 2** Column 2 contains `-2` from top to bottom. Its result is `-2`.
- **Row 3** Column 2 contains `0 -3.5` from top to bottom. Its result is `-3.5`.

### 374. First prime

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Read the first match if one exists.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if prime(x):
            v.append(x)
    return v[0] if v else "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit cells in order.
2. Stop at the first decisive value and use the fallback only if the scan finishes.

```python
def improved(s):
    a, m, n = matrix(s)
    for x in cells(a):
        if prime(x):
            return x
    return "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** The selected entries in row order are `2 2`. The result is `2`.
- **Row 3** The selected entries in row order are `3 7 11`. The result is `3`.

### 375. Largest even entry

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if is_even(x):
            v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s)
    best = None
    for x in cells(a):
        if is_even(x):
            best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** The selected entries in row order are `0 2`. The result is `2`.
- **Row 3** The selected entries in row order are `4 6 -4 2`. The result is `6`.

### 376. Smallest positive entry

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its smallest entry.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if x > 0:
            v.append(x)
    return extreme(v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s)
    best = None
    for x in cells(a):
        if x > 0:
            best = x if best is None or x < best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** No cell meets the condition. The result is `NONE`.
- **Row 3** The selected entries in row order are `2.5 1 2.5`. The result is `1`.

### 377. Largest prime

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if prime(x):
            v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s)
    best = None
    for x in cells(a):
        if prime(x):
            best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** The selected entries in row order are `2 2`. The result is `2`.
- **Row 3** The selected entries in row order are `3 7 11`. The result is `11`.

### 378. Most frequent digit

**Method 1 · Direct**  
Work estimate O(N).

1. For each new value, rescan the entire sequence to count its copies.
2. Resolve ties among the highest counts.

```python
def direct(s):
    a, m, n = matrix(s)
    f = slow_counts(collect(d for x in cells(a) for d in digits(x)))
    best = extreme(collect(f[x] for x in f),True)
    v = collect(x for x in f if f[x] == best)
    return extreme(v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Increment one frequency at a time.
2. Find the largest count and select the smallest tied key.

```python
def improved(s):
    a, m, n = matrix(s)
    f = frequencies(d for x in cells(a) for d in digits(x))
    best = extreme(collect(f[x] for x in f),True)
    v = collect(x for x in f if f[x] == best)
    return extreme(v,False)

run(improved)
```

**First three examples explained**

- **Row 1** The frequencies are 0 × 1.
- **Row 2** The frequencies are 1 × 2, 2 × 2.
- **Row 3** The frequencies are 1 × 2, 2 × 3, 0 × 1.

### 379. Frequency of the minimum

**Method 1 · Direct**  
Work estimate O(N log N).

1. Sort the selected entries.
2. Count copies of the first value, returning zero for no entries.

```python
def direct(s):
    a, m, n = matrix(s)
    v = merge_sort(collect(cells(a)))
    if not v:
        return 0
    return occurrence_count(v,v[0])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track the smallest entry and its count.
2. Reset on a smaller value and increment on equality.

```python
def improved(s):
    a, m, n = matrix(s)
    best, count = None, 0
    for x in cells(a):
        if best is None or x < best:
            best, count = x, 1
        elif x == best:
            count += 1
    return count

run(improved)
```

**First three examples explained**

- **Row 1** The frequencies are 0 × 1.
- **Row 2** The frequencies are 1 × 1, -2 × 2, 0 × 1.
- **Row 3** The frequencies are 7 × 3.

### 380. Frequency of the smallest even entry

**Method 1 · Direct**  
Work estimate O(N log N).

1. Sort the selected entries.
2. Count copies of the first value, returning zero for no entries.

```python
def direct(s):
    a, m, n = matrix(s)
    v = merge_sort(collect(x for x in cells(a) if is_even(x)))
    if not v:
        return 0
    return occurrence_count(v,v[0])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track the smallest entry and its count.
2. Reset on a smaller value and increment on equality.

```python
def improved(s):
    a, m, n = matrix(s)
    best, count = None, 0
    for x in (y for y in cells(a) if is_even(y)):
        if best is None or x < best:
            best, count = x, 1
        elif x == best:
            count += 1
    return count

run(improved)
```

**First three examples explained**

- **Row 1** No even entry is available, so the frequency is zero.
- **Row 2** The frequencies are 0 × 1, 2 × 1.
- **Row 3** The frequencies are -2 × 2, 4 × 1, 6 × 1.

### 381. Most frequent value

**Method 1 · Direct**  
Work estimate O(N²).

1. For each new value, rescan the entire sequence to count its copies.
2. Resolve ties among the highest counts.

```python
def direct(s):
    a, m, n = matrix(s)
    f = slow_counts(collect(cells(a)))
    best = extreme(collect(f[x] for x in f),True)
    v = collect(x for x in f if f[x] == best)
    return extreme(v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N) expected.

1. Increment one frequency at a time.
2. Find the largest count and select the smallest tied key.

```python
def improved(s):
    a, m, n = matrix(s)
    f = frequencies(cells(a))
    best = extreme(collect(f[x] for x in f),True)
    v = collect(x for x in f if f[x] == best)
    return extreme(v,False)

run(improved)
```

**First three examples explained**

- **Row 1** The frequencies are 0 × 1.
- **Row 2** The frequencies are 12 × 1, 21 × 1.
- **Row 3** The frequencies are 12 × 2, -2 × 1, 0 × 1.

### 382. Largest perfect square

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if is_square(x):
            v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s)
    best = None
    for x in cells(a):
        if is_square(x):
            best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** The selected entries in row order are `0 1`. The result is `1`.
- **Row 3** The selected entries in row order are `4 9 16`. The result is `16`.

### 383. Smallest perfect number

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its smallest entry.

```python
def direct(s):
    a, m, n = matrix(s)
    v = []
    for x in cells(a):
        if perfect(x):
            v.append(x)
    return extreme(v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s)
    best = None
    for x in cells(a):
        if perfect(x):
            best = x if best is None or x < best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** The selected entries in row order are `6 6`. The result is `6`.
- **Row 3** The selected entries in row order are `28 6`. The result is `6`.

### 384. Most frequent digits

**Method 1 · Direct**  
Work estimate O(N).

1. For each new value, rescan the entire sequence to count its copies.
2. Resolve ties among the highest counts.

```python
def direct(s):
    a, m, n = matrix(s)
    f = slow_counts(collect(d for x in cells(a) for d in digits(x)))
    best = extreme(collect(f[x] for x in f),True)
    v = collect(x for x in f if f[x] == best)
    return merge_sort(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Increment one frequency at a time.
2. Find the largest count and order the tied digits.

```python
def improved(s):
    a, m, n = matrix(s)
    f = frequencies(d for x in cells(a) for d in digits(x))
    best = extreme(collect(f[x] for x in f),True)
    v = collect(x for x in f if f[x] == best)
    return merge_sort(v)

run(improved)
```

**First three examples explained**

- **Row 1** The frequencies are 0 × 1.
- **Row 2** The frequencies are 1 × 2, 2 × 2.
- **Row 3** The frequencies are 1 × 2, 2 × 3, 0 × 1.

### 385. Rows with the largest sum

**Method 1 · Direct**  
Work estimate O(N).

1. Write down each line’s score.
2. Find the best score and gather all indices with that score.

```python
def direct(s):
    a, m, n = matrix(s)
    scores = []
    for v in a:
        scores.append(total(v))
    best = extreme(scores,True)
    return collect(j+1 for j in span(0,size(scores)-1) if scores[j] == best)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the best score seen so far.
2. Reset the index list on improvement and append on a tie.

```python
def improved(s):
    a, m, n = matrix(s)
    out, best, j = [], None, 0
    for v in a:
        j += 1
        score = total(v)
        if best is None or score > best:
            best, out = score, [j]
        elif score == best:
            out.append(j)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Row scores in original order are `0`.
- **Row 2** Row scores in original order are `2`.
- **Row 3** Row scores in original order are `1 3`.

### 386. Columns with the smallest sum

**Method 1 · Direct**  
Work estimate O(N).

1. Write down each line’s score.
2. Find the best score and gather all indices with that score.

```python
def direct(s):
    a, m, n = matrix(s)
    scores = []
    for v in flip(a,m,n):
        scores.append(total(v))
    best = extreme(scores,False)
    return collect(j+1 for j in span(0,size(scores)-1) if scores[j] == best)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the best score seen so far.
2. Reset the index list on improvement and append on a tie.

```python
def improved(s):
    a, m, n = matrix(s)
    out, best, j = [], None, 0
    for v in flip(a,m,n):
        j += 1
        score = total(v)
        if best is None or score < best:
            best, out = score, [j]
        elif score == best:
            out.append(j)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Column scores in original order are `0`.
- **Row 2** Column scores in original order are `3 1 -2`.
- **Row 3** Column scores in original order are `2 1 1`.

### 387. Rows with the most even entries

**Method 1 · Direct**  
Work estimate O(N).

1. Write down each line’s score.
2. Find the best score and gather all indices with that score.

```python
def direct(s):
    a, m, n = matrix(s)
    scores = []
    for v in a:
        scores.append(count_flags(is_even(x) for x in v))
    best = extreme(scores,True)
    return collect(j+1 for j in span(0,size(scores)-1) if scores[j] == best)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the best score seen so far.
2. Reset the index list on improvement and append on a tie.

```python
def improved(s):
    a, m, n = matrix(s)
    out, best, j = [], None, 0
    for v in a:
        j += 1
        score = count_flags(is_even(x) for x in v)
        if best is None or score > best:
            best, out = score, [j]
        elif score == best:
            out.append(j)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Row scores in original order are `0`.
- **Row 2** Row scores in original order are `2`.
- **Row 3** Row scores in original order are `1 3`.

### 388. Rows with the most primes

**Method 1 · Direct**  
Work estimate O(N).

1. Write down each line’s score.
2. Find the best score and gather all indices with that score.

```python
def direct(s):
    a, m, n = matrix(s)
    scores = []
    for v in a:
        scores.append(count_flags(prime(x) for x in v))
    best = extreme(scores,True)
    return collect(j+1 for j in span(0,size(scores)-1) if scores[j] == best)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the best score seen so far.
2. Reset the index list on improvement and append on a tie.

```python
def improved(s):
    a, m, n = matrix(s)
    out, best, j = [], None, 0
    for v in a:
        j += 1
        score = count_flags(prime(x) for x in v)
        if best is None or score > best:
            best, out = score, [j]
        elif score == best:
            out.append(j)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Row scores in original order are `0`.
- **Row 2** Row scores in original order are `2`.
- **Row 3** Row scores in original order are `1 2`.

### 389. Rows with the most perfect numbers

**Method 1 · Direct**  
Work estimate O(N).

1. Write down each line’s score.
2. Find the best score and gather all indices with that score.

```python
def direct(s):
    a, m, n = matrix(s)
    scores = []
    for v in a:
        scores.append(count_flags(perfect(x) for x in v))
    best = extreme(scores,True)
    return collect(j+1 for j in span(0,size(scores)-1) if scores[j] == best)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the best score seen so far.
2. Reset the index list on improvement and append on a tie.

```python
def improved(s):
    a, m, n = matrix(s)
    out, best, j = [], None, 0
    for v in a:
        j += 1
        score = count_flags(perfect(x) for x in v)
        if best is None or score > best:
            best, out = score, [j]
        elif score == best:
            out.append(j)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Row scores in original order are `0`.
- **Row 2** Row scores in original order are `2`.
- **Row 3** Row scores in original order are `1 1`.

### 390. Columns with the most decimal digits in total

**Method 1 · Direct**  
Work estimate O(N).

1. Write down each line’s score.
2. Find the best score and gather all indices with that score.

```python
def direct(s):
    a, m, n = matrix(s)
    scores = []
    for v in flip(a,m,n):
        scores.append(total(size(digits(x)) for x in v))
    best = extreme(scores,True)
    return collect(j+1 for j in span(0,size(scores)-1) if scores[j] == best)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the best score seen so far.
2. Reset the index list on improvement and append on a tie.

```python
def improved(s):
    a, m, n = matrix(s)
    out, best, j = [], None, 0
    for v in flip(a,m,n):
        j += 1
        score = total(size(digits(x)) for x in v)
        if best is None or score > best:
            best, out = score, [j]
        elif score == best:
            out.append(j)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** Column scores in original order are `1`.
- **Row 2** Column scores in original order are `2 1 2`.
- **Row 3** Column scores in original order are `4 4`.

### 391. Maximum rectangle

**Method 1 · Direct**  
Work estimate O(m²n²).

1. Build a table of sums from the origin.
2. Subtract the two excess strips and restore their intersection for each rectangle.
3. Visit corners in tie order.

```python
def direct(s):
    a, m, n = matrix(s)
    p = prefix_table(a,m,n)
    best = None
    for i,j in path_all(m,n):
        for r in span(i+1,m):
            for c in span(j+1,n):
                v = rectangle(p,i,j,r,c)
                if best is None or v > best[0]:
                    best = [v,i+1,j+1,r,c]
    return best

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m²n).

1. Fix the top row and extend the bottom one row at a time.
2. Add the new row to column totals and drop negative running prefixes.
3. Compare the coordinates explicitly on ties.

```python
def improved(s):
    a, m, n = matrix(s)
    best = None
    for top in span(0,m-1):
        sums = [0]*n
        for bottom in span(top,m-1):
            left, v = 0, 0
            for j in span(0,n-1):
                sums[j] += a[bottom][j]
                if v < 0:
                    v, left = 0, j
                v += sums[j]
                pos = [top+1,left+1,bottom+1,j+1]
                if best is None or v > best[0] or (v == best[0] and pos < best[1:]):
                    best = [v]+pos
    return best

run(improved)
```

**First three examples explained**

- **Row 1** The cell at (1, 2) gives −1, the largest nonempty sum.
- **Row 2** Every sum equals zero, so the first cell alone wins.
- **Row 3** The whole grid sums to 9.

### 392. Exchange rows

**Method 1 · Direct**  
Work estimate O(N).

1. Build a fresh matrix.
2. Exchange the source indices only where they match the requested pair.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    p, q = read(arg)
    p -= 1
    q -= 1
    b = blank(m,n)
    for i,j in path_all(m,n):
        t = i
        if t == p:
            t = q
        elif t == q:
            t = p
        b[i][j] = a[t][j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Convert both positions to zero-based indices.
2. Swap the two row references.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    p, q = read(arg)
    p -= 1
    q -= 1
    a[p],a[q] = a[q],a[p]
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** Both indices refer to the same line, leaving the grid unchanged.
- **Row 2** Only rows 1 and 2 exchange positions.
- **Row 3** Only rows 1 and 2 exchange positions.

### 393. Exchange columns

**Method 1 · Direct**  
Work estimate O(N).

1. Build a fresh matrix.
2. Exchange the source indices only where they match the requested pair.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    p, q = read(arg)
    p -= 1
    q -= 1
    b = blank(m,n)
    for i,j in path_all(m,n):
        t = j
        if t == p:
            t = q
        elif t == q:
            t = p
        b[i][j] = a[i][t]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Convert both positions to zero-based indices.
2. Swap just the two entries of each row.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    p, q = read(arg)
    p -= 1
    q -= 1
    for v in a:
        v[p],v[q] = v[q],v[p]
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** Both indices refer to the same line, leaving the grid unchanged.
- **Row 2** Only columns 1 and 2 exchange positions.
- **Row 3** Only columns 1 and 3 exchange positions.

### 394. Shift down

**Method 1 · Direct**  
Work estimate O(N).

1. Map each destination back to its original cell.
2. Wrap the index with a remainder and fill a copy.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[(i-1)%m][(j+0)%n]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Save the item that wraps around.
2. Shift the remaining rows in a safe direction and put the saved item back.

```python
def improved(s):
    a, m, n = matrix(s)
    v = a
    x = v[-1]
    for j in back(m-1,1):
        v[j] = v[j-1]
    v[0] = x
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 1.
- **Row 2** All 3 cell values stay in place.
- **Row 3** The first difference is at (1, 1), where 1 becomes 5.

### 395. Shift up

**Method 1 · Direct**  
Work estimate O(N).

1. Map each destination back to its original cell.
2. Wrap the index with a remainder and fill a copy.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[(i+1)%m][(j+0)%n]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Save the item that wraps around.
2. Shift the remaining rows in a safe direction and put the saved item back.

```python
def improved(s):
    a, m, n = matrix(s)
    v = a
    x = v[0]
    for j in span(1,m-1):
        v[j-1] = v[j]
    v[-1] = x
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 1.
- **Row 2** All 3 cell values stay in place.
- **Row 3** The first difference is at (1, 1), where 1 becomes 3.

### 396. Shift left

**Method 1 · Direct**  
Work estimate O(N).

1. Map each destination back to its original cell.
2. Wrap the index with a remainder and fill a copy.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[(i+0)%m][(j+1)%n]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Save the item that wraps around.
2. Shift the remaining entries in each row in a safe direction and put the saved item back.

```python
def improved(s):
    a, m, n = matrix(s)
    for v in a:
        x = v[0]
        for j in span(1,n-1):
            v[j-1] = v[j]
        v[-1] = x
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 1.
- **Row 2** The first difference is at (1, 1), where 1 becomes 2.
- **Row 3** The first difference is at (1, 1), where 1 becomes 2.

### 397. Shift right

**Method 1 · Direct**  
Work estimate O(N).

1. Map each destination back to its original cell.
2. Wrap the index with a remainder and fill a copy.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[(i+0)%m][(j-1)%n]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Save the item that wraps around.
2. Shift the remaining entries in each row in a safe direction and put the saved item back.

```python
def improved(s):
    a, m, n = matrix(s)
    for v in a:
        x = v[-1]
        for j in back(n-1,1):
            v[j] = v[j-1]
        v[0] = x
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 1.
- **Row 2** The first difference is at (1, 1), where 1 becomes 3.
- **Row 3** The first difference is at (1, 1), where 1 becomes 2.

### 398. Rotate the border clockwise

**Method 1 · Direct**  
Work estimate O(m + n).

1. List the perimeter once, even for a single row.
2. Rotate a copy of the values and write it back.

```python
def direct(s):
    a, m, n = matrix(s)
    path = collect(ring(m,n))
    v = collect(take(a,path))
    return put(a,path,v[-1:]+v[:-1])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m + n).

1. Walk the boundary in the direction of motion.
2. Carry the displaced value into the next cell without a second value list.

```python
def improved(s):
    a, m, n = matrix(s)
    path = collect(ring(m,n))
    r,c = path[-1]
    carry = a[r][c]
    for i,j in path:
        a[i][j],carry = carry,a[i][j]
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** A one-cell perimeter has a single position and no separate corners.
- **Row 2** The perimeter in visiting order is `1 2 3`. Each of its 3 positions occurs once.
- **Row 3** The perimeter in visiting order is `1 2 3 6 9 8 7 4`. Each of its 8 positions occurs once.

### 399. Rotate the border counterclockwise

**Method 1 · Direct**  
Work estimate O(m + n).

1. List the perimeter once, even for a single row.
2. Rotate a copy of the values and write it back.

```python
def direct(s):
    a, m, n = matrix(s)
    path = collect(ring(m,n))
    v = collect(take(a,path))
    return put(a,path,v[1:]+v[:1])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m + n).

1. Walk the boundary in the direction of motion.
2. Carry the displaced value into the next cell without a second value list.

```python
def improved(s):
    a, m, n = matrix(s)
    path = collect(ring(m,n))
    path = rev(path)
    r,c = path[-1]
    carry = a[r][c]
    for i,j in path:
        a[i][j],carry = carry,a[i][j]
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** A one-cell perimeter has a single position and no separate corners.
- **Row 2** The perimeter in visiting order is `1 2 3`. Each of its 3 positions occurs once.
- **Row 3** The perimeter in visiting order is `1 2 3 6 9 8 7 4`. Each of its 8 positions occurs once.

### 400. Remove one row

**Method 1 · Direct**  
Work estimate O(N).

1. Skip the chosen index as you build a new grid.
2. Return EMPTY when no cells remain.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    b = []
    for j in span(0,m-1):
        if j != k:
            b.append(a[j][:])
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Remove the selected row reference in place.
2. Check for an empty result.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    del a[k]
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** Deleting the sole remaining line leaves no cells.
- **Row 2** The dimensions change from 3 × 1 to 2 × 1. The new first row is `2`.
- **Row 3** The dimensions change from 2 × 3 to 1 × 3. The new first row is `1 2 3`.

### 401. Remove one column

**Method 1 · Direct**  
Work estimate O(N).

1. Skip the chosen index as you build a new grid.
2. Return EMPTY when no cells remain.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    if n == 1:
        return "EMPTY"
    b = []
    for v in a:
        b.append(v[:k]+v[k+1:])
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Remove the selected entry from each row in place.
2. Check for an empty result.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    if n == 1:
        return "EMPTY"
    for v in a:
        del v[k]
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** Deleting the sole remaining line leaves no cells.
- **Row 2** The dimensions change from 1 × 3 to 1 × 2. The new first row is `2 3`.
- **Row 3** The dimensions change from 2 × 3 to 2 × 2. The new first row is `1 3`.

### 402. Rotate 90 degrees clockwise

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate space for the transformed dimensions.
2. Map each destination to the source coordinates shown in the loop.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(n,m)
    for i,j in path_all(n,m):
        b[i][j] = a[m-1-j][i]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Transpose the grid.
2. Reverse each new row.

```python
def improved(s):
    a, m, n = matrix(s)
    return rows(turn(a,True))

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 1.
- **Row 2** The dimensions change from 1 × 3 to 3 × 1. The new first row is `1`.
- **Row 3** The dimensions change from 2 × 3 to 3 × 2. The new first row is `4 1`.

### 403. Rotate 180 degrees

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate space for the transformed dimensions.
2. Map each destination to the source coordinates shown in the loop.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[m-1-i][n-1-j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Reverse each row.
2. Reverse the order of the rows as well.

```python
def improved(s):
    a, m, n = matrix(s)
    return rows(rev(collect(rev(v) for v in a)))

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 1.
- **Row 2** The first difference is at (1, 1), where 1 becomes 3.
- **Row 3** The first difference is at (1, 1), where 1 becomes 6.

### 404. Rotate 270 degrees clockwise

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate space for the transformed dimensions.
2. Map each destination to the source coordinates shown in the loop.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(n,m)
    for i,j in path_all(n,m):
        b[i][j] = a[j][n-1-i]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Transpose the grid.
2. Reverse the order of those rows.

```python
def improved(s):
    a, m, n = matrix(s)
    return rows(turn(a,False))

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 1.
- **Row 2** The dimensions change from 1 × 3 to 3 × 1. The new first row is `3`.
- **Row 3** The dimensions change from 2 × 3 to 3 × 2. The new first row is `3 6`.

### 405. Reflect across the vertical axis

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate space for the transformed dimensions.
2. Map each destination to the source coordinates shown in the loop.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[i][n-1-j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep each row in place.
2. Read its entries from right to left.

```python
def improved(s):
    a, m, n = matrix(s)
    return rows(collect(rev(v) for v in a))

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 1.
- **Row 2** The first difference is at (1, 1), where 1 becomes 3.
- **Row 3** The first difference is at (1, 1), where 1 becomes 3.

### 406. Reflect across the horizontal axis

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate space for the transformed dimensions.
2. Map each destination to the source coordinates shown in the loop.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[m-1-i][j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Leave the entries of each row together.
2. Reverse the order of row references.

```python
def improved(s):
    a, m, n = matrix(s)
    return rows(rev(a))

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 1.
- **Row 2** All 3 cell values stay in place.
- **Row 3** The first difference is at (1, 1), where 1 becomes 4.

### 407. Sort a row in ascending order

**Method 1 · Direct**  
Work estimate O(n²).

1. Collect each requested row.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    b = a
    for j in [k]:
        b[j] = insertion(b[j])
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    b = a
    for j in [k]:
        b[j] = merge_sort(b[j])
    return rows(b)

run(improved)
```

**First three examples explained**

- **Row 1** Row 1 contains `0`. Only this row is eligible for sorting.
- **Row 2** Row 1 contains `3 1 3`. Only this row is eligible for sorting.
- **Row 3** Row 2 contains `5 3 8`. Only this row is eligible for sorting.

### 408. Sort a row in descending order

**Method 1 · Direct**  
Work estimate O(n²).

1. Collect each requested row.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    b = a
    for j in [k]:
        b[j] = insertion(b[j])
        b[j] = rev(b[j])
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    b = a
    for j in [k]:
        b[j] = merge_sort(b[j])
        b[j] = rev(b[j])
    return rows(b)

run(improved)
```

**First three examples explained**

- **Row 1** Row 1 contains `0`. Only this row is eligible for sorting.
- **Row 2** Row 1 contains `3 1 3`. Only this row is eligible for sorting.
- **Row 3** Row 2 contains `5 3 8`. Only this row is eligible for sorting.

### 409. Sort a column in ascending order

**Method 1 · Direct**  
Work estimate O(N + m²).

1. Collect each requested column.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    b = flip(a,m,n)
    for j in [k]:
        b[j] = insertion(b[j])
    return rows(flip(b,n,m))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N + m log m).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    b = flip(a,m,n)
    for j in [k]:
        b[j] = merge_sort(b[j])
    return rows(flip(b,n,m))

run(improved)
```

**First three examples explained**

- **Row 1** Column 1 contains `1` from top to bottom. The other columns stay fixed.
- **Row 2** Column 1 contains `2 2` from top to bottom. The other columns stay fixed.
- **Row 3** Column 2 contains `2 1 3` from top to bottom. The other columns stay fixed.

### 410. Sort a column in descending order

**Method 1 · Direct**  
Work estimate O(N + m²).

1. Collect each requested column.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    b = flip(a,m,n)
    for j in [k]:
        b[j] = insertion(b[j])
        b[j] = rev(b[j])
    return rows(flip(b,n,m))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N + m log m).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    k = number(arg)-1
    b = flip(a,m,n)
    for j in [k]:
        b[j] = merge_sort(b[j])
        b[j] = rev(b[j])
    return rows(flip(b,n,m))

run(improved)
```

**First three examples explained**

- **Row 1** Column 1 contains `1` from top to bottom. The other columns stay fixed.
- **Row 2** Column 1 contains `2 2` from top to bottom. The other columns stay fixed.
- **Row 3** Column 2 contains `2 1 3` from top to bottom. The other columns stay fixed.

### 411. Extract even entries

**Method 1 · Direct**  
Work estimate O(N²).

1. Collect the matching values.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    v = insertion(collect(x for x in cells(a) if is_even(x)))
    return rev(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log N).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    v = merge_sort(collect(x for x in cells(a) if is_even(x)))
    return rev(v)

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `EMPTY`.
- **Row 2** The selected entries in row order are `0 2`. The result is `2 0`.
- **Row 3** The selected entries in row order are `4 6 -4 2`. The result is `6 4 2 -4`.

### 412. Extract primes

**Method 1 · Direct**  
Work estimate O(N²).

1. Collect the matching values.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    v = insertion(collect(x for x in cells(a) if prime(x)))
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log N).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    v = merge_sort(collect(x for x in cells(a) if prime(x)))
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `EMPTY`.
- **Row 2** The selected entries in row order are `2 2`. The result is `2 2`.
- **Row 3** The selected entries in row order are `3 7 11`. The result is `3 7 11`.

### 413. Alternating row order

**Method 1 · Direct**  
Work estimate O(Nn).

1. Collect each requested row.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    b = a
    for j in span(0,m-1):
        b[j] = insertion(b[j])
        if j%2 == 0:
            b[j] = rev(b[j])
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log n).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    b = a
    for j in span(0,m-1):
        b[j] = merge_sort(b[j])
        if j%2 == 0:
            b[j] = rev(b[j])
    return rows(b)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 2), where 1 becomes 3.
- **Row 3** The first difference is at (2, 1), where 5 becomes 3.

### 414. Alternating column order

**Method 1 · Direct**  
Work estimate O(Nm).

1. Collect each requested column.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    b = flip(a,m,n)
    for j in span(0,n-1):
        b[j] = insertion(b[j])
        if j%2 == 1:
            b[j] = rev(b[j])
    return rows(flip(b,n,m))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log m).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    b = flip(a,m,n)
    for j in span(0,n-1):
        b[j] = merge_sort(b[j])
        if j%2 == 1:
            b[j] = rev(b[j])
    return rows(flip(b,n,m))

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** All 3 cell values stay in place.
- **Row 3** The first difference is at (1, 1), where 9 becomes 2.

### 415. Two ways to order all entries

**Method 1 · Direct**  
Work estimate O(N²).

1. For B, insert selected values into a sorted buffer.
2. For I, exchange each out-of-order pair directly in the grid.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    return sort_grid(a,m,n,every,False,arg,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log N) in B and O(N²) in I.

1. For B, merge sorted halves.
2. For I, select the best remaining entry first and swap once per slot, preserving constant extra space.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    return sort_grid(a,m,n,every,False,arg,True)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 1), where 4 becomes 2.
- **Row 3** The first difference is at (1, 1), where 3 becomes -2.

### 416. Two ways to order positive entries

**Method 1 · Direct**  
Work estimate O(N²).

1. For B, insert selected values into a sorted buffer.
2. For I, exchange each out-of-order pair directly in the grid.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    return sort_grid(a,m,n,positive,False,arg,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log N) in B and O(N²) in I.

1. For B, merge sorted halves.
2. For I, select the best remaining entry first and swap once per slot, preserving constant extra space.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    return sort_grid(a,m,n,positive,False,arg,True)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 1), where 4 becomes 2.
- **Row 3** The first difference is at (1, 1), where 3 becomes 2.

### 417. Two ways to order even entries

**Method 1 · Direct**  
Work estimate O(N²).

1. For B, insert selected values into a sorted buffer.
2. For I, exchange each out-of-order pair directly in the grid.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    return sort_grid(a,m,n,is_even,True,arg,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log N) in B and O(N²) in I.

1. For B, merge sorted halves.
2. For I, select the best remaining entry first and swap once per slot, preserving constant extra space.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data)
    return sort_grid(a,m,n,is_even,True,arg,True)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** All 3 cell values stay in place.
- **Row 3** The first difference is at (1, 2), where -2 becomes 4.

### 418. Separate signs

**Method 1 · Direct**  
Work estimate O(N²).

1. Record the slots of each group.
2. Insertion-sort each group and fill only its own positions.

```python
def direct(s):
    a, m, n = matrix(s)
    v = collect(cells(a))
    order_slots(v,negative,False,False)
    order_slots(v,positive,True,False)
    return put(a,path_all(m,n),v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log N).

1. Split each group in half and merge recursively.
2. Reverse the descending group and restore the recorded slots.

```python
def improved(s):
    a, m, n = matrix(s)
    v = collect(cells(a))
    order_slots(v,negative,False,True)
    order_slots(v,positive,True,True)
    return put(a,path_all(m,n),v)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** All 3 cell values stay in place.
- **Row 3** The first difference is at (1, 1), where 3 becomes 4.

### 419. Separate parities

**Method 1 · Direct**  
Work estimate O(N²).

1. Record the slots of each group.
2. Insertion-sort each group and fill only its own positions.

```python
def direct(s):
    a, m, n = matrix(s)
    v = collect(cells(a))
    order_slots(v,is_even,False,False)
    order_slots(v,is_odd,True,False)
    return put(a,path_all(m,n),v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log N).

1. Split each group in half and merge recursively.
2. Reverse the descending group and restore the recorded slots.

```python
def improved(s):
    a, m, n = matrix(s)
    v = collect(cells(a))
    order_slots(v,is_even,False,True)
    order_slots(v,is_odd,True,True)
    return put(a,path_all(m,n),v)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** All 3 cell values stay in place.
- **Row 3** The first difference is at (1, 3), where 2 becomes -2.

### 420. Ordered border

**Method 1 · Direct**  
Work estimate O(P²).

1. Collect the values along the requested path and preserve their coordinates.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    path = collect(ring(m,n))
    v = insertion(collect(take(a,path)))
    return put(a,path,v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(P log P).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    path = collect(ring(m,n))
    v = merge_sort(collect(take(a,path)))
    return put(a,path,v)

run(improved)
```

**First three examples explained**

- **Row 1** A one-cell perimeter has a single position and no separate corners.
- **Row 2** The perimeter in visiting order is `3 1 3`. Each of its 3 positions occurs once.
- **Row 3** The perimeter in visiting order is `9 4 1 8 6 7 2 5`. Each of its 8 positions occurs once.

### 421. Ordered positive border

**Method 1 · Direct**  
Work estimate O(P²).

1. Collect the values along the requested path and preserve their coordinates.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    path = collect(((r,c) for r,c in ring(m,n) if a[r][c] > 0))
    v = insertion(collect(take(a,path)))
    return put(a,path,v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(P log P).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    path = collect(((r,c) for r,c in ring(m,n) if a[r][c] > 0))
    v = merge_sort(collect(take(a,path)))
    return put(a,path,v)

run(improved)
```

**First three examples explained**

- **Row 1** A one-cell perimeter has a single position and no separate corners.
- **Row 2** The perimeter in visiting order is `2 -1 1`. Each of its 3 positions occurs once.
- **Row 3** The perimeter in visiting order is `3 0 2 5 8 7 9 -1`. Each of its 8 positions occurs once.

### 422. Order rows by sum

**Method 1 · Direct**  
Work estimate O(N + m²).

1. Collect row sums paired with original indices for stable ties.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    pairs = []
    for i in span(0,m-1):
        pairs.append((total(a[i]),i))
    return rows(a[i] for score,i in insertion(pairs))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N + m log m).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    pairs = []
    for i in span(0,m-1):
        pairs.append((total(a[i]),i))
    return rows(a[i] for score,i in merge_sort(pairs))

run(improved)
```

**First three examples explained**

- **Row 1** Row scores in original order are `0`. Equal scores retain their original order.
- **Row 2** Row scores in original order are `3 3`. Equal scores retain their original order.
- **Row 3** Row scores in original order are `5 1 0`. Equal scores retain their original order.

### 423. Spiral order

**Method 1 · Direct**  
Work estimate O(P²).

1. Collect the values along the requested path and preserve their coordinates.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    path = collect(spiral(m,n))
    v = insertion(collect(take(a,path)))
    return put(a,path,v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(P log P).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    path = collect(spiral(m,n))
    v = merge_sort(collect(take(a,path)))
    return put(a,path,v)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 1), where 3 becomes 1.
- **Row 3** The first difference is at (1, 1), where 9 becomes 1.

### 424. Zigzag order

**Method 1 · Direct**  
Work estimate O(P²).

1. Collect the values along the requested path and preserve their coordinates.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    path = collect(snake(m,n))
    v = insertion(collect(take(a,path)))
    return put(a,path,v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(P log P).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    path = collect(snake(m,n))
    v = merge_sort(collect(take(a,path)))
    return put(a,path,v)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 1), where 3 becomes 1.
- **Row 3** The first difference is at (1, 1), where 9 becomes 1.

### 425. Extract negative entries

**Method 1 · Direct**  
Work estimate O(N²).

1. Collect the matching values.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s)
    v = insertion(collect(x for x in cells(a) if x < 0))
    return rev(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log N).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s)
    v = merge_sort(collect(x for x in cells(a) if x < 0))
    return rev(v)

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `EMPTY`.
- **Row 2** The selected entries in row order are `-1.5 -2 -1.5`. The result is `-1.5 -1.5 -2`.
- **Row 3** The selected entries in row order are `-1 -3.5`. The result is `-1 -3.5`.

### 426. Absolute matrix

**Method 1 · Direct**  
Work estimate O(N).

1. Read an original entry.
2. Write its transformed value to a new matrix at the same position.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = mag(a[i][j])
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Each new value depends on just one original cell.
2. Overwrite that cell and move on.

```python
def improved(s):
    a, m, n = matrix(s)
    for i,j in path_all(m,n):
        a[i][j] = mag(a[i][j])
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 1), where -1.5 becomes 1.5.
- **Row 3** The first difference is at (1, 3), where -1 becomes 1.

### 427. Row or column maximum

**Method 1 · Direct**  
Work estimate O(N(m + n)).

1. Visit each cell as a candidate.
2. Rescan its lines to determine the required extremes.

```python
def direct(s):
    a, m, n = matrix(s)
    out = blank(m,n)
    for i,j in path_all(m,n):
        r = extreme(a[i],True)
        c = extreme(collect(column(a,j)),True)
        out[i][j] = high(r,c)
    return rows(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Store each line’s extreme once.
2. Look up those values for each cell.

```python
def improved(s):
    a, m, n = matrix(s)
    rmax = []
    for row in a:
        rmax.append(extreme(row,True))
    col = []
    for j in span(0,n-1):
        col.append(extreme(collect(column(a,j)),True))
    out = blank(m,n)
    for i,j in path_all(m,n):
        r,c = rmax[i],col[j]
        out[i][j] = high(r,c)
    return rows(out)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 2), where 1 becomes 3.
- **Row 3** The first difference is at (1, 2), where -3 becomes 4.

### 428. Positive neighbors

**Method 1 · Direct**  
Work estimate O(N).

1. List each cell’s neighbors.
2. Count positive values separately for each list.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        v = collect(neighbors(a,m,n,i,j))
        b[i][j] = count_flags(x > 0 for x in v)
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Start the output at zero.
2. Each positive cell contributes one to each of its existing neighbors.

```python
def improved(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        if a[i][j] > 0:
            for r in span(high(0,i-1),low(i+1,m-1)):
                for c in span(high(0,j-1),low(j+1,n-1)):
                    if (r,c) != (i,j):
                        b[r][c] += 1
    return rows(b)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 2), where 1 becomes 2.
- **Row 3** The first difference is at (2, 1), where 0 becomes 4.

## Unit 07. Square matrices

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [429](#429-read-integer-matrix) · [449](#449-best-square-block) · [469](#469-matrix-sum).

### 429. Read integer matrix

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate a second grid.
2. Copy each entry to the same coordinates and print the copy.

```python
def direct(s):
    a, m, n = matrix(s, True)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[i][j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the original row order.
2. Format the rows directly and avoid the second grid.

```python
def improved(s):
    a, m, n = matrix(s, True)
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The dimensions describe 1 cell. The first output row is `0`.
- **Row 2** The dimensions describe 4 cells. The first output row is `3 3`.
- **Row 3** The dimensions describe 9 cells. The first output row is `2 4 -3`.

### 430. Read decimal matrix

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate a second grid.
2. Copy each entry to the same coordinates and print the copy.

```python
def direct(s):
    a, m, n = matrix(s, True)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[i][j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the original row order.
2. Format the rows directly and avoid the second grid.

```python
def improved(s):
    a, m, n = matrix(s, True)
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The dimensions describe 1 cell. The first output row is `0`.
- **Row 2** The dimensions describe 4 cells. The first output row is `1.5 -2`.
- **Row 3** The dimensions describe 9 cells. The first output row is `2 4 -3`.

### 431. Traverse integer regions

**Method 1 · Direct**  
Work estimate O(N).

1. Check every coordinate against the named diagonal.
2. Use the sign of the difference to select the side.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data, True)
    if arg == "ALL":
        return rows(a)
    out = []
    for i,j in path_all(n,n):
        d = i-j if arg[0] == "M" else i+j-n+1
        suffix = ""
        if d < 0:
            suffix = "U"
        elif d > 0:
            suffix = "L"
        if suffix == arg[1:]:
            out.append(a[i][j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n + P).

1. Find the diagonal’s column in each row.
2. Visit exactly the requested span of columns.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data, True)
    if arg == "ALL":
        return rows(a)
    return collect(take(a,region(n,arg)))

run(improved)
```

**First three examples explained**

- **Row 1** This region is empty because there is only one row and column.
- **Row 2** The region contains `3 1` in row order. The requested output is `3 1`.
- **Row 3** The region contains `-5 2 3` in row order. The requested output is `-5 2 3`.

### 432. Traverse decimal regions

**Method 1 · Direct**  
Work estimate O(N).

1. Check every coordinate against the named diagonal.
2. Use the sign of the difference to select the side.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data, True)
    if arg == "ALL":
        return rows(a)
    out = []
    for i,j in path_all(n,n):
        d = i-j if arg[0] == "M" else i+j-n+1
        suffix = ""
        if d < 0:
            suffix = "U"
        elif d > 0:
            suffix = "L"
        if suffix == arg[1:]:
            out.append(a[i][j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n + P).

1. Find the diagonal’s column in each row.
2. Visit exactly the requested span of columns.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data, True)
    if arg == "ALL":
        return rows(a)
    return collect(take(a,region(n,arg)))

run(improved)
```

**First three examples explained**

- **Row 1** The region contains `0` in row order. The requested output is `0`.
- **Row 2** The region contains `1.5` in row order. The requested output is `1.5`.
- **Row 3** The region contains `1 6 2` in row order. The requested output is `1 6 2`.

### 433. Global maximum

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in cells(a):
        v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s, True)
    best = None
    for x in cells(a):
        best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** The selected entry is `0`. The result is `0`.
- **Row 2** The selected entries in row order are `1.5 -2 -2 1.5`. The result is `1.5`.
- **Row 3** The selected entries in row order are `2 4 -3 1 0 -5 6 2 3`. The result is `6`.

### 434. Even below 2015

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Test whether the list has any entries.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in cells(a):
        if is_even(x) and x < 2015:
            v.append(x)
    return size(v) > 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit cells in order.
2. Stop at the first decisive value and use the fallback only if the scan finishes.

```python
def improved(s):
    a, m, n = matrix(s, True)
    for x in cells(a):
        if is_even(x) and x < 2015:
            return True
    return False

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entry is `2014`. The result is `1`.
- **Row 3** The selected entries in row order are `0 -2`. The result is `1`.

### 435. Prime count in a square

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in cells(a):
        if prime(x):
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = 0
    for x in cells(a):
        if prime(x):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entries in row order are `2 2`. The result is `2`.
- **Row 3** The selected entries in row order are `2 2 3`. The result is `3`.

### 436. Negative sum

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in cells(a):
        if x < 0:
            v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = 0
    for x in cells(a):
        if x < 0:
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `0`.
- **Row 2** The selected entries in row order are `-2 -2`. The result is `-4`.
- **Row 3** The selected entries in row order are `-3 -5`. The result is `-8`.

### 437. Order the matrix

**Method 1 · Direct**  
Work estimate O(P²).

1. Collect the values along the requested path and preserve their coordinates.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s, True)
    path = collect(path_all(m,n))
    v = insertion(collect(take(a,path)))
    return put(a,path,v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(P log P).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s, True)
    path = collect(path_all(m,n))
    v = merge_sort(collect(take(a,path)))
    return put(a,path,v)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** The first difference is at (1, 1), where 1.5 becomes -2.
- **Row 3** The first difference is at (1, 1), where 2 becomes -5.

### 438. Sum above the main diagonal

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"MU")):
        v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = 0
    for x in take(a,region(n,"MU")):
        v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** This region is empty because there is only one row and column.
- **Row 2** The region contains `3` in row order. The requested output is `3`.
- **Row 3** The region contains `4 -3 -5` in row order. The requested output is `-4`.

### 439. Sum below the main diagonal

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"ML")):
        v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = 0
    for x in take(a,region(n,"ML")):
        v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** This region is empty because there is only one row and column.
- **Row 2** The region contains `1` in row order. The requested output is `1`.
- **Row 3** The region contains `1 6 2` in row order. The requested output is `9`.

### 440. Sum on the main diagonal

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"M")):
        v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = 0
    for x in take(a,region(n,"M")):
        v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The region contains `0` in row order. The requested output is `0`.
- **Row 2** The region contains `3 1` in row order. The requested output is `4`.
- **Row 3** The region contains `2 0 3` in row order. The requested output is `5`.

### 441. Sum on the secondary diagonal

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"A")):
        v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = 0
    for x in take(a,region(n,"A")):
        v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The region contains `0` in row order. The requested output is `0`.
- **Row 2** The region contains `3 1` in row order. The requested output is `4`.
- **Row 3** The region contains `-3 0 6` in row order. The requested output is `3`.

### 442. Even border sum

**Method 1 · Direct**  
Work estimate O(m + n).

1. Collect the qualifying values in order.
2. Add the stored values.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,ring(m,n)):
        if is_even(x):
            v.append(x)
    return total(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m + n).

1. Initialize the result to zero.
2. Add each selected entry once.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = 0
    for x in take(a,ring(m,n)):
        if is_even(x):
            v += x
    return v

run(improved)
```

**First three examples explained**

- **Row 1** A one-cell perimeter has a single position and no separate corners.
- **Row 2** The perimeter in visiting order is `3 3 1 1`. Each of its 4 positions occurs once.
- **Row 3** The perimeter in visiting order is `2 4 -3 -5 3 2 6 1`. Each of its 8 positions occurs once.

### 443. Maximum above the main diagonal

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"MU")):
        v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s, True)
    best = None
    for x in take(a,region(n,"MU")):
        best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** This region is empty because there is only one row and column.
- **Row 2** The region contains `3` in row order. The requested output is `3`.
- **Row 3** The region contains `4 -3 -5` in row order. The requested output is `4`.

### 444. Minimum below the main diagonal

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its smallest entry.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"ML")):
        v.append(x)
    return extreme(v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s, True)
    best = None
    for x in take(a,region(n,"ML")):
        best = x if best is None or x < best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** This region is empty because there is only one row and column.
- **Row 2** The region contains `1` in row order. The requested output is `1`.
- **Row 3** The region contains `1 6 2` in row order. The requested output is `1`.

### 445. Maximum on the main diagonal

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"M")):
        v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s, True)
    best = None
    for x in take(a,region(n,"M")):
        best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** The region contains `0` in row order. The requested output is `0`.
- **Row 2** The region contains `3 1` in row order. The requested output is `3`.
- **Row 3** The region contains `2 0 3` in row order. The requested output is `3`.

### 446. Maximum on the secondary diagonal

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"A")):
        v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s, True)
    best = None
    for x in take(a,region(n,"A")):
        best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** The region contains `0` in row order. The requested output is `0`.
- **Row 2** The region contains `3 1` in row order. The requested output is `3`.
- **Row 3** The region contains `-3 0 6` in row order. The requested output is `6`.

### 447. Largest prime

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Scan the list for its largest entry.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in cells(a):
        if prime(x):
            v.append(x)
    return extreme(v,True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Treat the first match as the initial candidate.
2. Replace it only on a strict improvement and handle the empty selection separately.

```python
def improved(s):
    a, m, n = matrix(s, True)
    best = None
    for x in cells(a):
        if prime(x):
            best = x if best is None or x > best else best
    return best if best is not None else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** No cell meets the condition. The result is `NONE`.
- **Row 2** The selected entries in row order are `2 2`. The result is `2`.
- **Row 3** The selected entries in row order are `2 2 3`. The result is `3`.

### 448. Nearest two entries

**Method 1 · Direct**  
Work estimate O(N²).

1. Try each pair of positions once.
2. Compare the gap first and the ordered values second.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = collect(cells(a))
    best = None
    for i in span(0,n*n-1):
        for j in span(i+1,n*n-1):
            x,y = ordered_pair(v[i],v[j])
            key = [y-x,x,y]
            if best is None or key < best:
                best = key
    return best[1:] if best else "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N log N).

1. Sort the entries.
2. A nonadjacent gap contains an adjacent gap no larger, so check consecutive entries and keep the first tie.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = merge_sort(collect(cells(a)))
    best = None
    for j in span(1,n*n-1):
        x,y = v[j-1],v[j]
        if best is None or y-x < best[0]:
            best = [y-x,x,y]
    return best[1:] if best else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** There is only one entry, so a second choice is impossible.
- **Row 2** In ascending order the entries are `1 1 3 3`. The answer is `1 1`.
- **Row 3** In ascending order the entries are `-5 -3 0 1 2 2 3 4 6`. The answer is `2 2`.

### 449. Best square block

**Method 1 · Direct**  
Work estimate O(Nk²).

1. Try each legal corner.
2. Add all k² cells again and keep the first largest sum.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data, True)
    k = number(arg)
    best = None
    for i,j in path_all(n-k+1,n-k+1):
        v = 0
        for r,c in path_all(k,k):
            v += a[i+r][j+c]
        if best is None or v > best[0]:
            best = [v,i+1,j+1]
    return best

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Build the prefix table once.
2. Use four table entries for each sum and keep the first maximum.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data, True)
    k = number(arg)
    p = prefix_table(a,n,n)
    best = None
    for i,j in path_all(n-k+1,n-k+1):
        v = rectangle(p,i,j,i+k,j+k)
        if best is None or v > best[0]:
            best = [v,i+1,j+1]
    return best

run(improved)
```

**First three examples explained**

- **Row 1** The only legal block is the single cell.
- **Row 2** The two cells holding 2 tie, with (1, 1) first.
- **Row 3** 5 + 6 + 8 + 9 = 28, starting at (2, 2).

### 450. Matching reflections

**Method 1 · Direct**  
Work estimate O(N).

1. Compare all off-diagonal cells.
2. Divide the count by two because each pair appears twice.

```python
def direct(s):
    a, m, n = matrix(s, True)
    hits = 0
    for i,j in path_all(n,n):
        if i != j and a[i][j] == a[j][i]:
            hits += 1
    return hits//2

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit only positions above the diagonal.
2. Each reflected pair is now counted once.

```python
def improved(s):
    a, m, n = matrix(s, True)
    return count_flags(a[i][j] == a[j][i] for i,j in region(n,"MU"))

run(improved)
```

**First three examples explained**

- **Row 1** No two distinct positions are reflected partners in this grid.
- **Row 2** 1 of 1 reflected pairs have equal values.
- **Row 3** 0 of 3 reflected pairs have equal values.

### 451. Decreasing row count

**Method 1 · Direct**  
Work estimate O(Nn).

1. Test every pair on the line.
2. Record the line only if every comparison holds.

```python
def direct(s):
    a, m, n = matrix(s, True)
    out = []
    for j in span(0,m-1):
        v = a[j]
        d = size(v)
        ok = True
        for p in span(0,d-1):
            for q in span(p+1,d-1):
                if v[p] <= v[q]:
                    ok = False
        if ok:
            out.append(j+1)
    return size(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Check adjacent positions for strict order.
2. Stop on the first violation.

```python
def improved(s):
    a, m, n = matrix(s, True)
    out = []
    for j in span(0,m-1):
        v = a[j]
        ok = ordered(v,False)
        if ok:
            out.append(j+1)
    return size(out)

run(improved)
```

**First three examples explained**

- **Row 1** 1 of the 1 rows decrease strictly.
- **Row 2** 0 of the 2 rows decrease strictly.
- **Row 3** 1 of the 3 rows decrease strictly.

### 452. Count local maxima

**Method 1 · Direct**  
Work estimate O(N).

1. Collect up to eight neighbors.
2. Test the strict comparisons and exclude isolated cells.

```python
def direct(s):
    a, m, n = matrix(s, True)
    ans = 0
    for i,j in path_all(m,n):
        v = collect(neighbors(a,m,n,i,j))
        if peak(a[i][j],v,False):
            ans += 1
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Track the comparisons that can still hold.
2. Stop when all fail, and require at least one neighbor.

```python
def improved(s):
    a, m, n = matrix(s, True)
    ans = 0
    for i,j in path_all(m,n):
        above, below, seen = True, False, False
        for x in neighbors(a,m,n,i,j):
            seen = True
            above = above and x < a[i][j]
            below = below and x > a[i][j]
            if not above and not below:
                break
        if seen and (above or below):
            ans += 1
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** No cell is strictly extreme in the required direction.
- **Row 2** No cell is strictly extreme in the required direction.
- **Row 3** The qualifying cells are (1, 2), (3, 1), (3, 3).

### 453. Positive count on the main diagonal

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"M")):
        if x > 0:
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = 0
    for x in take(a,region(n,"M")):
        if x > 0:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The region contains `0` in row order. The requested output is `0`.
- **Row 2** The region contains `3 1` in row order. The requested output is `2`.
- **Row 3** The region contains `2 0 3` in row order. The requested output is `2`.

### 454. Negative count on the secondary diagonal

**Method 1 · Direct**  
Work estimate O(n).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"A")):
        if x < 0:
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = 0
    for x in take(a,region(n,"A")):
        if x < 0:
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The region contains `0` in row order. The requested output is `0`.
- **Row 2** The region contains `3 1` in row order. The requested output is `0`.
- **Row 3** The region contains `-3 0 6` in row order. The requested output is `1`.

### 455. Even count above the diagonal

**Method 1 · Direct**  
Work estimate O(N).

1. Collect the qualifying values in order.
2. Count the copied entries.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for x in take(a,region(n,"MU")):
        if is_even(x):
            v.append(x)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Initialize the result to zero.
2. Increment once for each match.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = 0
    for x in take(a,region(n,"MU")):
        if is_even(x):
            v += 1
    return v

run(improved)
```

**First three examples explained**

- **Row 1** This region is empty because there is only one row and column.
- **Row 2** The region contains `3` in row order. The requested output is `0`.
- **Row 3** The region contains `4 -3 -5` in row order. The requested output is `1`.

### 456. Main diagonal strictly increasing

**Method 1 · Direct**  
Work estimate O(n²).

1. Compare every earlier entry with every later entry.
2. Reject a tie or a reversed pair.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = collect(take(a,region(n,"M")))
    d = size(v)
    for p in span(0,d-1):
        for q in span(p+1,d-1):
            if v[p] >= v[q]:
                return False
    return True

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Compare consecutive entries only.
2. Transitivity guarantees the order for all more distant pairs.

```python
def improved(s):
    a, m, n = matrix(s, True)
    v = collect(take(a,region(n,"M")))
    d = size(v)
    return ordered(v,True)

run(improved)
```

**First three examples explained**

- **Row 1** The diagonal in reading order is `2`. There is no adjacent pair to violate strict increase.
- **Row 2** The diagonal in reading order is `3 3`.
- **Row 3** The diagonal in reading order is `-3 0 1`.

### 457. Matrix symmetric across its main diagonal

**Method 1 · Direct**  
Work estimate O(N).

1. Build the reflected matrix.
2. Compare the full copy to the source.

```python
def direct(s):
    a, m, n = matrix(s, True)
    b = blank(n,n)
    for i,j in path_all(n,n):
        r,c = j,i
        b[r][c] = a[i][j]
    return b == a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit one side of the diagonal.
2. Test its partner immediately and stop on a mismatch.

```python
def improved(s):
    a, m, n = matrix(s, True)
    for i,j in region(n,"MU"):
        r,c = j,i
        if a[r][c] != a[i][j]:
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** No two distinct positions are reflected partners in this grid.
- **Row 2** 1 of 1 reflected pairs have equal values.
- **Row 3** 0 of 3 reflected pairs have equal values.

### 458. Matrix symmetric across its secondary diagonal

**Method 1 · Direct**  
Work estimate O(N).

1. Build the reflected matrix.
2. Compare the full copy to the source.

```python
def direct(s):
    a, m, n = matrix(s, True)
    b = blank(n,n)
    for i,j in path_all(n,n):
        r,c = n-1-j,n-1-i
        b[r][c] = a[i][j]
    return b == a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Visit one side of the diagonal.
2. Test its partner immediately and stop on a mismatch.

```python
def improved(s):
    a, m, n = matrix(s, True)
    for i,j in region(n,"AU"):
        r,c = n-1-j,n-1-i
        if a[r][c] != a[i][j]:
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** No two distinct positions are reflected partners in this grid.
- **Row 2** 0 of 1 reflected pairs have equal values.
- **Row 3** 3 of 3 reflected pairs have equal values.

### 459. Equal line sums

**Method 1 · Direct**  
Work estimate O(N).

1. Collect row, column and diagonal sums.
2. Compare the smallest and largest.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = []
    for row in a+flip(a,m,n):
        v.append(total(row))
    for code in ["M","A"]:
        v.append(total(take(a,region(n,code))))
    return extreme(v,True) == extreme(v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Use the first row as the target.
2. Check each line directly and reject the first mismatch.

```python
def improved(s):
    a, m, n = matrix(s, True)
    t = total(a[0])
    for j in span(0,n-1):
        if total(a[j]) != t or total(column(a,j)) != t:
            return False
    for code in ["M","A"]:
        if total(take(a,region(n,code))) != t:
            return False
    return True

run(improved)
```

**First three examples explained**

- **Row 1** Every required line contains the single 5.
- **Row 2** The row sums are 3, whereas the main diagonal sums to 2.
- **Row 3** Every row, column and both diagonals sum to 15.

### 460. Order the main diagonal

**Method 1 · Direct**  
Work estimate O(P²).

1. Collect the values along the requested path and preserve their coordinates.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s, True)
    path = collect(region(n,"M"))
    v = insertion(collect(take(a,path)))
    return put(a,path,v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(P log P).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s, True)
    path = collect(region(n,"M"))
    v = merge_sort(collect(take(a,path)))
    return put(a,path,v)

run(improved)
```

**First three examples explained**

- **Row 1** The diagonal in reading order is `0`.
- **Row 2** The diagonal in reading order is `3 1`.
- **Row 3** The diagonal in reading order is `2 0 3`.

### 461. Order the secondary diagonal

**Method 1 · Direct**  
Work estimate O(P²).

1. Collect the values along the requested path and preserve their coordinates.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s, True)
    path = collect(region(n,"A"))
    v = insertion(collect(take(a,path)))
    return put(a,path,rev(v))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(P log P).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s, True)
    path = collect(region(n,"A"))
    v = merge_sort(collect(take(a,path)))
    return put(a,path,rev(v))

run(improved)
```

**First three examples explained**

- **Row 1** The diagonal in reading order is `0`.
- **Row 2** The diagonal in reading order is `3 1`.
- **Row 3** The diagonal in reading order is `-3 0 6`.

### 462. Exchange rows

**Method 1 · Direct**  
Work estimate O(N).

1. Build a fresh matrix.
2. Exchange the source indices only where they match the requested pair.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data, True)
    p, q = read(arg)
    p -= 1
    q -= 1
    b = blank(m,n)
    for i,j in path_all(m,n):
        t = i
        if t == p:
            t = q
        elif t == q:
            t = p
        b[i][j] = a[t][j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Convert both positions to zero-based indices.
2. Swap the two row references.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data, True)
    p, q = read(arg)
    p -= 1
    q -= 1
    a[p],a[q] = a[q],a[p]
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** Both indices refer to the same line, leaving the grid unchanged.
- **Row 2** Only rows 1 and 2 exchange positions.
- **Row 3** Only rows 1 and 2 exchange positions.

### 463. Exchange columns

**Method 1 · Direct**  
Work estimate O(N).

1. Build a fresh matrix.
2. Exchange the source indices only where they match the requested pair.

```python
def direct(s):
    data, arg = last(s)
    a, m, n = matrix(data, True)
    p, q = read(arg)
    p -= 1
    q -= 1
    b = blank(m,n)
    for i,j in path_all(m,n):
        t = j
        if t == p:
            t = q
        elif t == q:
            t = p
        b[i][j] = a[i][t]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(m).

1. Convert both positions to zero-based indices.
2. Swap just the two entries of each row.

```python
def improved(s):
    data, arg = last(s)
    a, m, n = matrix(data, True)
    p, q = read(arg)
    p -= 1
    q -= 1
    for v in a:
        v[p],v[q] = v[q],v[p]
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** Both indices refer to the same line, leaving the grid unchanged.
- **Row 2** Only columns 1 and 2 exchange positions.
- **Row 3** Only columns 1 and 3 exchange positions.

### 464. Row sum order

**Method 1 · Direct**  
Work estimate O(N + m²).

1. Collect row sums paired with original indices for stable ties.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s, True)
    pairs = []
    for i in span(0,m-1):
        pairs.append((total(a[i]),i))
    return rows(a[i] for score,i in insertion(pairs))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N + m log m).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s, True)
    pairs = []
    for i in span(0,m-1):
        pairs.append((total(a[i]),i))
    return rows(a[i] for score,i in merge_sort(pairs))

run(improved)
```

**First three examples explained**

- **Row 1** Row scores in original order are `0`. Equal scores retain their original order.
- **Row 2** Row scores in original order are `6 2`. Equal scores retain their original order.
- **Row 3** Row scores in original order are `3 -4 11`. Equal scores retain their original order.

### 465. Even entries first

**Method 1 · Direct**  
Work estimate O(N²).

1. Slide each even entry left over adjacent odds.
2. Stop before every earlier even entry.

```python
def direct(s):
    a, m, n = matrix(s, True)
    v = collect(cells(a))
    for i in span(1,n*n-1):
        j = i
        while j and is_even(v[j]) and is_odd(v[j-1]):
            v[j-1],v[j] = v[j],v[j-1]
            j -= 1
    return put(a,path_all(n,n),v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Append entries to separate lists in scan order.
2. Write the even list followed by the odd list.

```python
def improved(s):
    a, m, n = matrix(s, True)
    even, odd = [], []
    for x in cells(a):
        if is_even(x):
            even.append(x)
        else:
            odd.append(x)
    return put(a,path_all(n,n),even+odd)

run(improved)
```

**First three examples explained**

- **Row 1** The only cell keeps its original value of 0.
- **Row 2** All 4 cell values stay in place.
- **Row 3** The first difference is at (1, 3), where -3 becomes 0.

### 466. Order the strict upper triangle

**Method 1 · Direct**  
Work estimate O(P²).

1. Collect the values along the requested path and preserve their coordinates.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s, True)
    path = collect(region(n,"MU"))
    v = insertion(collect(take(a,path)))
    return put(a,path,v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(P log P).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s, True)
    path = collect(region(n,"MU"))
    v = merge_sort(collect(take(a,path)))
    return put(a,path,v)

run(improved)
```

**First three examples explained**

- **Row 1** All 9 cell values stay in place.
- **Row 2** The first difference is at (1, 2), where 4 becomes 1.
- **Row 3** The first difference is at (1, 2), where 4 becomes -5.

### 467. Order the strict lower triangle

**Method 1 · Direct**  
Work estimate O(P²).

1. Collect the values along the requested path and preserve their coordinates.
2. Insert each item into its ordered prefix, moving larger items to the right.

```python
def direct(s):
    a, m, n = matrix(s, True)
    path = collect(region(n,"ML"))
    v = insertion(collect(take(a,path)))
    return put(a,path,rev(v))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(P log P).

1. Use the same selection.
2. Split it in halves, merge sorted halves and use the specified output order.

```python
def improved(s):
    a, m, n = matrix(s, True)
    path = collect(region(n,"ML"))
    v = merge_sort(collect(take(a,path)))
    return put(a,path,rev(v))

run(improved)
```

**First three examples explained**

- **Row 1** The first difference is at (2, 1), where 4 becomes 8.
- **Row 2** The first difference is at (2, 1), where 5 becomes 7.
- **Row 3** The first difference is at (2, 1), where 1 becomes 6.

### 468. Construct a magic square

**Method 1 · Direct**  
Work estimate O(n²).

1. For odd n, move up and right, dropping one row on collision.
2. For multiples of four, complement both diagonals of each 4 × 4 tile.
3. Otherwise build four offset odd squares and exchange the prescribed columns.

```python
def direct(s):
    n = number(s)
    if n == 2:
        return "NONE"
    return rows(magic(n,False))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. For odd n, drop after each group of n entries.
2. For even n, compute each complement or quadrant exchange while writing its final value.

```python
def improved(s):
    n = number(s)
    if n == 2:
        return "NONE"
    return rows(magic(n,True))

run(improved)
```

**First three examples explained**

- **Row 1** The example uses each value from 1 to 1 once. Every required line sums to 1.
- **Row 2** Equality of the two row sums and two column sums forces opposite corners to repeat, contrary to the distinctness rule.
- **Row 3** The example uses each value from 1 to 9 once. Every required line sums to 15.

### 469. Matrix sum

**Method 1 · Direct**  
Work estimate O(n²).

1. Pair entries with matching coordinates.
2. Store the result in a third matrix.

```python
def direct(s):
    lines = s.splitlines()
    n = number(lines[0])
    a,b = [],[]
    for j in span(1,n):
        a.append(read(lines[j]))
        b.append(read(lines[j+n]))
    c = blank(n,n)
    for i,j in path_all(n,n):
        c[i][j] = a[i][j] + b[i][j]
    return rows(c)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Use the same coordinates in both matrices.
2. Update the first entry directly because no other result needs it.

```python
def improved(s):
    lines = s.splitlines()
    n = number(lines[0])
    a,b = [],[]
    for j in span(1,n):
        a.append(read(lines[j]))
        b.append(read(lines[j+n]))
    for i,j in path_all(n,n):
        a[i][j] += b[i][j]
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The top-left entry is 0 + 3 = 3.
- **Row 2** The top-left entry is 1 + 1 = 2.
- **Row 3** The top-left entry is 2 + 1 = 3.

### 470. Matrix difference

**Method 1 · Direct**  
Work estimate O(n²).

1. Pair entries with matching coordinates.
2. Store the result in a third matrix.

```python
def direct(s):
    lines = s.splitlines()
    n = number(lines[0])
    a,b = [],[]
    for j in span(1,n):
        a.append(read(lines[j]))
        b.append(read(lines[j+n]))
    c = blank(n,n)
    for i,j in path_all(n,n):
        c[i][j] = a[i][j] - b[i][j]
    return rows(c)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Use the same coordinates in both matrices.
2. Update the first entry directly because no other result needs it.

```python
def improved(s):
    lines = s.splitlines()
    n = number(lines[0])
    a,b = [],[]
    for j in span(1,n):
        a.append(read(lines[j]))
        b.append(read(lines[j+n]))
    for i,j in path_all(n,n):
        a[i][j] -= b[i][j]
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The top-left entry is 0 − 3 = -3.
- **Row 2** The top-left entry is 1 − 1 = 0.
- **Row 3** The top-left entry is 2 − 1 = 1.

### 471. Matrix product

**Method 1 · Direct**  
Work estimate O(n³).

1. Copy a column of B for each output cell.
2. Add its pairwise products with the row of A.

```python
def direct(s):
    lines = s.splitlines()
    n = number(lines[0])
    a,b = [],[]
    for j in span(1,n):
        a.append(read(lines[j]))
        b.append(read(lines[j+n]))
    c = blank(n,n)
    for i,j in path_all(n,n):
        v = collect(column(b,j))
        for k in span(0,n-1):
            c[i][j] += a[i][k]*v[k]
    return rows(c)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n³).

1. Take one nonzero coefficient of A.
2. Add its multiple of the corresponding row of B into the output row.
3. Skip zeros.

```python
def improved(s):
    lines = s.splitlines()
    n = number(lines[0])
    a,b = [],[]
    for j in span(1,n):
        a.append(read(lines[j]))
        b.append(read(lines[j+n]))
    c = blank(n,n)
    for i,k in path_all(n,n):
        if a[i][k] != 0:
            for j in span(0,n-1):
                c[i][j] += a[i][k]*b[k][j]
    return rows(c)

run(improved)
```

**First three examples explained**

- **Row 1** The top-left entry is 0 × 3 = 0.
- **Row 2** The top-left entry is 1 × 1 + 2 × 0 = 1.
- **Row 3** The top-left entry is 2 × 1 − 1 × 3 = -1.

### 472. Inverse matrix

**Method 1 · Direct**  
Work estimate O(n³).

1. Choose a nonzero pivot and swap rows if necessary.
2. Normalize the pivot row and clear its column in every other row.
3. Carry the identity alongside A to obtain its inverse.

```python
def direct(s):
    a, m, n = matrix(s, True)
    return eliminate(a,n,True,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n³).

1. Skip zero factors and completed columns.
2. Apply row operations to the identity on the right and return that block after elimination.

```python
def improved(s):
    a, m, n = matrix(s, True)
    return eliminate(a,n,True,True)

run(improved)
```

**First three examples explained**

- **Row 1** The inverse of the one-entry matrix [2] is [1/2].
- **Row 2** The rows are dependent, so an inverse does not exist.
- **Row 3** The determinant is −2 even though the first entry is zero.

### 473. Determinant

**Method 1 · Direct**  
Work estimate O(n³).

1. Choose a nonzero pivot and swap rows if necessary.
2. Normalize the pivot row and clear its column in every other row.
3. Multiply the pivots and change the sign for each row exchange.

```python
def direct(s):
    a, m, n = matrix(s, True)
    return eliminate(a,n,False,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n³).

1. Skip zero factors and completed columns.
2. Clear only below the pivot, since the signed pivot product already gives the determinant.

```python
def improved(s):
    a, m, n = matrix(s, True)
    return eliminate(a,n,False,True)

run(improved)
```

**First three examples explained**

- **Row 1** For one cell the determinant equals that entry.
- **Row 2** The two-by-two determinant is 0.
- **Row 3** The two-by-two determinant is -2.

### 474. Construct a magic square

**Method 1 · Direct**  
Work estimate O(n²).

1. For odd n, move up and right, dropping one row on collision.
2. For multiples of four, complement both diagonals of each 4 × 4 tile.
3. Otherwise build four offset odd squares and exchange the prescribed columns.

```python
def direct(s):
    n = number(s)
    if n == 2:
        return "NONE"
    return rows(magic(n,False))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. For odd n, drop after each group of n entries.
2. For even n, compute each complement or quadrant exchange while writing its final value.

```python
def improved(s):
    n = number(s)
    if n == 2:
        return "NONE"
    return rows(magic(n,True))

run(improved)
```

**First three examples explained**

- **Row 1** The example uses each value from 1 to 9 once. Every required line sums to 15.
- **Row 2** The example uses each value from 1 to 16 once. Every required line sums to 34.
- **Row 3** The example uses each value from 1 to 36 once. Every required line sums to 111.

## Unit 08. Data types, algebra and geometry

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [475](#475-fraction-record) · [495](#495-polynomial-product) · [515](#515-compare-fractions) · [535](#535-complex-sum) · [555](#555-space-point-record) · [575](#575-sphere-record).

### 475. Fraction record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['p', 'q']
    record = {}
    for j in span(0,1):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    p, q = v
    return (p, q)

run(improved)
```

**First three examples explained**

- **Row 1** The numerator and denominator stay in input order. The 2 output fields are `0 5`.
- **Row 2** The numerator and denominator stay in input order. The 2 output fields are `-6 8`.
- **Row 3** The numerator and denominator stay in input order. The 2 output fields are `3 -4`.

### 476. Mixed number record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['whole', 'p', 'q']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    whole, p, q = v
    return (whole, p, q)

run(improved)
```

**First three examples explained**

- **Row 1** The whole and fractional fields stay in input order. The 3 output fields are `0 0 1`.
- **Row 2** The whole and fractional fields stay in input order. The 3 output fields are `-2 2 4`.
- **Row 3** The whole and fractional fields stay in input order. The 3 output fields are `1 7 3`.

### 477. Point in the plane

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y']
    record = {}
    for j in span(0,1):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y = v
    return (x, y)

run(improved)
```

**First three examples explained**

- **Row 1** The two coordinates stay in input order. The 2 output fields are `0 0`.
- **Row 2** The two coordinates stay in input order. The 2 output fields are `-2 0`.
- **Row 3** The two coordinates stay in input order. The 2 output fields are `1.5 -3`.

### 478. Point in space

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y', 'z']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y, z = v
    return (x, y, z)

run(improved)
```

**First three examples explained**

- **Row 1** The three coordinates stay in input order. The 3 output fields are `0 0 0`.
- **Row 2** The three coordinates stay in input order. The 3 output fields are `-2 0 4`.
- **Row 3** The three coordinates stay in input order. The 3 output fields are `1.5 -3 2`.

### 479. Monomial record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['coefficient', 'exponent']
    record = {}
    for j in span(0,1):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    coefficient, exponent = v
    return (coefficient, exponent)

run(improved)
```

**First three examples explained**

- **Row 1** The coefficient and exponent stay in input order. The 2 output fields are `0 0`.
- **Row 2** The coefficient and exponent stay in input order. The 2 output fields are `-1 1`.
- **Row 3** The coefficient and exponent stay in input order. The 2 output fields are `3 5`.

### 480. Polynomial record

**Method 1 · Direct**  
Work estimate O(n).

1. Map every exponent to its coefficient.
2. Traverse exponents from the stated degree down to zero.

```python
def direct(s):
    v = read(s)
    a = {}
    for j in span(0,v[0]):
        a[v[0]-j] = v[j+1]
    return [v[0]]+collect(a[k] for k in back(v[0],0))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The input already places the degree first.
2. Retain the ordered coefficient sequence as the record.

```python
def improved(s):
    v = read(s)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** Every resulting coefficient vanishes. The zero polynomial uses two fields, both zero.
- **Row 2** The result has degree 1, leading coefficient 1 and constant coefficient -2.
- **Row 3** The result has degree 3, leading coefficient -1 and constant coefficient 3.

### 481. Date record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['day', 'month', 'year']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    day, month, year = v
    return (day, month, year)

run(improved)
```

**First three examples explained**

- **Row 1** The day, month and year stay in input order. The 3 output fields are `1 1 1`.
- **Row 2** The day, month and year stay in input order. The 3 output fields are `29 2 2000`.
- **Row 3** The day, month and year stay in input order. The 3 output fields are `31 12 9999`.

### 482. Line record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['a', 'b', 'c']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    a, b, c = v
    return (a, b, c)

run(improved)
```

**First three examples explained**

- **Row 1** The three line coefficients stay in input order. The 3 output fields are `1 0 0`.
- **Row 2** The three line coefficients stay in input order. The 3 output fields are `0 -1 3`.
- **Row 3** The three line coefficients stay in input order. The 3 output fields are `2 1.5 -4`.

### 483. Circle record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y', 'radius']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y, radius = v
    return (x, y, radius)

run(improved)
```

**First three examples explained**

- **Row 1** The two center coordinates and radius stay in input order. The 3 output fields are `0 0 1`.
- **Row 2** The two center coordinates and radius stay in input order. The 3 output fields are `-1 3 2`.
- **Row 3** The two center coordinates and radius stay in input order. The 3 output fields are `1.5 -2 0.5`.

### 484. Circle measurements

```math
A=\pi r^2,\qquad C=2\pi r
```

**Method 1 · Direct**  
Work estimate O(1).

1. Extract the radius from the last field.
2. Evaluate the geometric expression with the indicated power or diameter.

```python
def direct(s):
    r = read(s)[-1]
    return [PI*r*r,2*PI*r]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The center does not affect the measurement.
2. Reuse πr for both requested results.

```python
def improved(s):
    r = read(s)[-1]
    d = PI*r
    return [d*r,2*d]

run(improved)
```

**First three examples explained**

- **Row 1** The area is 1π and the circumference is 2π.
- **Row 2** The area is 4π and the circumference is 4π.
- **Row 3** The area is 0.25π and the circumference is 1π.

### 485. Triangle measurements

```math
A=\frac12\lvert (x_2-x_1)(y_3-y_1)-(y_2-y_1)(x_3-x_1)\rvert
```

**Method 1 · Direct**  
Work estimate O(1).

1. Compute the three distances by bisection.
2. Store and add the lengths.

```python
def direct(s):
    a,b,c = triangle_points(s)
    lengths = []
    for x,y in [(a,b),(b,c),(c,a)]:
        lengths.append(root(dist2(x,y)))
    ans = total(lengths)
    return [mag(cross(a,b,c))/2,ans,(a[0]+b[0]+c[0])/3,(a[1]+b[1]+c[1])/3]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Use Newton iteration for each square root.
2. Accumulate distances directly.
3. Halve the magnitude of the cross product and average corresponding coordinates.

```python
def improved(s):
    a,b,c = triangle_points(s)
    ans = 0
    for x,y in [(a,b),(b,c),(c,a)]:
        ans += newton(dist2(x,y))
    return [mag(cross(a,b,c))/2,ans,(a[0]+b[0]+c[0])/3,(a[1]+b[1]+c[1])/3]

run(improved)
```

**First three examples explained**

- **Row 1** The absolute doubled area is 12, so the area is 6.
- **Row 2** The absolute doubled area is 1, so the area is 0.5.
- **Row 3** The absolute doubled area is 12, so the area is 6.

### 486. Monomial product

**Method 1 · Direct**  
Work estimate O(n + m).

1. Represent each monomial as a Term.
2. Count all factors from both powers and multiply coefficients.

```python
def direct(s):
    a,n,b,m = read(s)
    return Term(a,n,False) * Term(b,m,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Combine the coefficients directly.
2. Add the two exponents.
3. Normalize a zero term.

```python
def improved(s):
    a,n,b,m = read(s)
    return mono(a*b,n+m)

run(improved)
```

**First three examples explained**

- **Row 1** A zero coefficient makes the entire term zero, giving the canonical pair `0 0`.
- **Row 2** The coefficient is -5 and the remaining exponent is 2.
- **Row 3** The coefficient is 6 and the remaining exponent is 7.

### 487. Monomial derivative

```math
\frac{d}{dx}(ax^n)=anx^{n-1}\quad(n\ge1)
```

**Method 1 · Direct**  
Work estimate O(1).

1. Apply the power rule once per requested order.
2. Reset a zero derivative to the constant zero.

```python
def direct(s):
    a,n = read(s)
    k = 1
    for j in span(1,k):
        a,n = mono(a*n,n-1)
    return mono(a,n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Multiply the coefficient by the exponent.
2. Lower the power once and normalize zero.

```python
def improved(s):
    a,n = read(s)
    k = 1
    return mono(a*n,n-1)

run(improved)
```

**First three examples explained**

- **Row 1** A zero coefficient makes the entire term zero, giving the canonical pair `0 0`.
- **Row 2** The coefficient is -2 and the remaining exponent is 0.
- **Row 3** The coefficient is 12 and the remaining exponent is 2.

### 488. Monomial quotient

**Method 1 · Direct**  
Work estimate O(n + m).

1. Represent each monomial as a Term.
2. Check the divisor and remove one power at a time.

```python
def direct(s):
    a,n,b,m = read(s)
    return Term(a,n,False) / Term(b,m,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Combine the coefficients directly.
2. Reject a zero divisor, then subtract the exponents.
3. Normalize a zero term.

```python
def improved(s):
    a,n,b,m = read(s)
    return mono(Q(a,b),n-m) if b else "UNDEFINED"

run(improved)
```

**First three examples explained**

- **Row 1** The coefficient of the divisor is zero.
- **Row 2** A zero coefficient makes the entire term zero, giving the canonical pair `0 0`.
- **Row 3** The coefficient is 0.75 and the remaining exponent is -3.

### 489. Monomial derivative

```math
\frac{d^k}{dx^k}(ax^n)=a\frac{n!}{(n-k)!}x^{n-k}\quad(0\le k\le n)
```

**Method 1 · Direct**  
Work estimate O(k).

1. Apply the power rule once per requested order.
2. Reset a zero derivative to the constant zero.

```python
def direct(s):
    a,n,k = read(s)
    for j in span(1,k):
        a,n = mono(a*n,n-1)
    return mono(a,n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(k).

1. Return zero immediately when the order exceeds the degree.
2. Multiply the surviving factors and subtract the order once.

```python
def improved(s):
    a,n,k = read(s)
    if k > n or a == 0:
        return [0,0]
    for j in span(n-k+1,n):
        a *= j
    return mono(a,n-k)

run(improved)
```

**First three examples explained**

- **Row 1** The coefficient is 3 and the remaining exponent is 2.
- **Row 2** A zero coefficient makes the entire term zero, giving the canonical pair `0 0`.
- **Row 3** The coefficient is -36 and the remaining exponent is 2.

### 490. Evaluate a monomial

**Method 1 · Direct**  
Work estimate O(n).

1. Start with one.
2. Multiply by x exactly n times, then scale by a.

```python
def direct(s):
    a,n,x = read(s)
    return a*multiply(x,n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(n + 1)).

1. Square the base after each step.
2. Multiply the result only for odd remaining exponents and halve the exponent.

```python
def improved(s):
    a,n,x = read(s)
    return a*squared_power(x,n)

run(improved)
```

**First three examples explained**

- **Row 1** The base is 0 and the exponent is 0. Applying the coefficient 4 gives 4.
- **Row 2** The base is 0 and the exponent is 4. Applying the coefficient 3 gives 0.
- **Row 3** The base is -2 and the exponent is 3. Applying the coefficient 2 gives -16.

### 491. Monomial product operator

**Method 1 · Direct**  
Work estimate O(n + m).

1. Represent each monomial as a Term.
2. Count all factors from both powers and multiply coefficients.

```python
def direct(s):
    a,n,b,m = read(s)
    return Term(a,n,False) * Term(b,m,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Combine the coefficients directly.
2. Add the two exponents.
3. Normalize a zero term.

```python
def improved(s):
    a,n,b,m = read(s)
    return Term(a,n,True) * Term(b,m,True)

run(improved)
```

**First three examples explained**

- **Row 1** A zero coefficient makes the entire term zero, giving the canonical pair `0 0`.
- **Row 2** The coefficient is -5 and the remaining exponent is 2.
- **Row 3** The coefficient is 6 and the remaining exponent is 7.

### 492. Monomial quotient operator

**Method 1 · Direct**  
Work estimate O(n + m).

1. Represent each monomial as a Term.
2. Check the divisor and remove one power at a time.

```python
def direct(s):
    a,n,b,m = read(s)
    return Term(a,n,False) / Term(b,m,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Combine the coefficients directly.
2. Reject a zero divisor, then subtract the exponents.
3. Normalize a zero term.

```python
def improved(s):
    a,n,b,m = read(s)
    return Term(a,n,True) / Term(b,m,True)

run(improved)
```

**First three examples explained**

- **Row 1** The coefficient of the divisor is zero.
- **Row 2** A zero coefficient makes the entire term zero, giving the canonical pair `0 0`.
- **Row 3** The coefficient is 0.75 and the remaining exponent is -3.

### 493. Polynomial difference

**Method 1 · Direct**  
Work estimate O(d).

1. Align powers by padding both coefficient arrays on the left.
2. Combine corresponding entries and strip leading zeros.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return polynomial(combine(p,q,-1,False))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Create one result of the longer length.
2. Copy from the constant end, then add the signed second coefficient at each matching power.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return polynomial(combine(p,q,-1,True))

run(improved)
```

**First three examples explained**

- **Row 1** The result has degree 2, leading coefficient -1 and constant coefficient 3.
- **Row 2** The result has degree 2, leading coefficient 1 and constant coefficient 0.
- **Row 3** Every resulting coefficient vanishes. The zero polynomial uses two fields, both zero.

### 494. Polynomial sum

**Method 1 · Direct**  
Work estimate O(d).

1. Align powers by padding both coefficient arrays on the left.
2. Combine corresponding entries and strip leading zeros.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return polynomial(combine(p,q,1,False))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Create one result of the longer length.
2. Copy from the constant end, then add the signed second coefficient at each matching power.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return polynomial(combine(p,q,1,True))

run(improved)
```

**First three examples explained**

- **Row 1** The result has degree 2, leading coefficient 1 and constant coefficient 1.
- **Row 2** The result has degree 2, leading coefficient 1 and constant coefficient -2.
- **Row 3** The result has degree 1, leading coefficient 2 and constant coefficient 4.

### 495. Polynomial product

**Method 1 · Direct**  
Work estimate O(d²).

1. Build a shifted copy of the second polynomial for every coefficient of the first.
2. Add each row to the result.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return polynomial(convolution(p,q,False))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d²).

1. Multiply only pairs of nonzero coefficients.
2. Accumulate each product at index i + j directly.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return polynomial(convolution(p,q,True))

run(improved)
```

**First three examples explained**

- **Row 1** The result has degree 3, leading coefficient 1 and constant coefficient -2.
- **Row 2** The result has degree 3, leading coefficient 1 and constant coefficient 1.
- **Row 3** The result has degree 2, leading coefficient 1 and constant coefficient 4.

### 496. Polynomial quotient

**Method 1 · Direct**  
Work estimate O(d²).

1. Divide the leading terms.
2. Subtract the shifted multiple in a fresh remainder array and repeat for each power.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    if q == [0]:
        return "UNDEFINED"
    return polynomial(divide_polys(p,q,False)[0])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d²).

1. Use one working remainder.
2. Cancel one leading term at a time in place and skip zero factors.
3. Keep the quotient.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    if q == [0]:
        return "UNDEFINED"
    return polynomial(divide_polys(p,q,True)[0])

run(improved)
```

**First three examples explained**

- **Row 1** Every resulting coefficient vanishes. The zero polynomial uses two fields, both zero.
- **Row 2** The result has degree 1, leading coefficient 0.5 and constant coefficient 0.5.
- **Row 3** The second polynomial is identically zero, so division is undefined.

### 497. Polynomial remainder

**Method 1 · Direct**  
Work estimate O(d²).

1. Divide the leading terms.
2. Subtract the shifted multiple in a fresh remainder array and repeat for each power.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    if q == [0]:
        return "UNDEFINED"
    return polynomial(divide_polys(p,q,False)[1])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d²).

1. Use one working remainder.
2. Cancel one leading term at a time in place and skip zero factors.
3. Keep the remainder.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    if q == [0]:
        return "UNDEFINED"
    return polynomial(divide_polys(p,q,True)[1])

run(improved)
```

**First three examples explained**

- **Row 1** The result has degree 1, leading coefficient 1 and constant coefficient 2.
- **Row 2** Every resulting coefficient vanishes. The zero polynomial uses two fields, both zero.
- **Row 3** The second polynomial is identically zero, so division is undefined.

### 498. Polynomial derivative

**Method 1 · Direct**  
Work estimate O(d²).

1. Read each term except the constant.
2. Recount coefficients to recover its exponent at every step.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    d = size(p)-1
    out = [0]*d
    for j in span(0,d-1):
        out[j] = p[j]*(size(p)-1-j)
    return polynomial(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Count once and decrease the exponent as you go.
2. Multiply each coefficient by its power and discard the constant.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    return polynomial(derivative(p))

run(improved)
```

**First three examples explained**

- **Row 1** Every resulting coefficient vanishes. The zero polynomial uses two fields, both zero.
- **Row 2** The result has degree 0, leading coefficient 1 and constant coefficient 1.
- **Row 3** The result has degree 2, leading coefficient -3 and constant coefficient 2.

### 499. Polynomial derivative

**Method 1 · Direct**  
Work estimate O(kd).

1. Differentiate the entire sequence once.
2. Repeat k times and retain constant zero when all terms vanish.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    k = number(lines[1])
    for i in span(1,k):
        p = derivative(p)
    return polynomial(p)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Start with the multiplier k! for degree k.
2. Advance to the next degree by multiplying by j + 1 and dividing by j + 1 − k.
3. Reverse the coefficients for output.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    k = number(lines[1])
    d = size(p)-1
    if k > d:
        return [0,0]
    f = fact(k)
    out = []
    for j in span(k,d):
        out.append(p[d-j]*f)
        f = f*(j+1)//(j+1-k)
    return polynomial(rev(out))

run(improved)
```

**First three examples explained**

- **Row 1** The result has degree 1, leading coefficient 3 and constant coefficient 2.
- **Row 2** Every resulting coefficient vanishes. The zero polynomial uses two fields, both zero.
- **Row 3** The result has degree 1, leading coefficient 12 and constant coefficient 0.

### 500. Polynomial evaluation

**Method 1 · Direct**  
Work estimate O(d²).

1. Build every power independently.
2. Multiply by its coefficient and add.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    x = number(lines[1])
    y,d = 0,size(p)-1
    for c in p:
        y += c*multiply(x,d)
        d -= 1
    return y

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Start at the highest coefficient.
2. Multiply the running result by x and add the next coefficient until reaching the constant.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    x = number(lines[1])
    return value_at(p,x)

run(improved)
```

**First three examples explained**

- **Row 1** Substituting x = 0 in the degree-0 input gives 3.
- **Row 2** Substituting x = 1 in the degree-2 input gives 0.
- **Row 3** Substituting x = -2 in the degree-3 input gives -18.

### 501. Polynomial sum operator

**Method 1 · Direct**  
Work estimate O(d).

1. Align powers by padding both coefficient arrays on the left.
2. Combine corresponding entries and strip leading zeros.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return Poly(p,False) + Poly(q,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Create one result of the longer length.
2. Copy from the constant end, then add the signed second coefficient at each matching power.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return Poly(p,True) + Poly(q,True)

run(improved)
```

**First three examples explained**

- **Row 1** The result has degree 2, leading coefficient 1 and constant coefficient 1.
- **Row 2** The result has degree 2, leading coefficient 1 and constant coefficient -2.
- **Row 3** The result has degree 1, leading coefficient 2 and constant coefficient 4.

### 502. Polynomial difference operator

**Method 1 · Direct**  
Work estimate O(d).

1. Align powers by padding both coefficient arrays on the left.
2. Combine corresponding entries and strip leading zeros.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return Poly(p,False) - Poly(q,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Create one result of the longer length.
2. Copy from the constant end, then add the signed second coefficient at each matching power.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return Poly(p,True) - Poly(q,True)

run(improved)
```

**First three examples explained**

- **Row 1** The result has degree 2, leading coefficient -1 and constant coefficient 3.
- **Row 2** The result has degree 2, leading coefficient 1 and constant coefficient 0.
- **Row 3** Every resulting coefficient vanishes. The zero polynomial uses two fields, both zero.

### 503. Polynomial product operator

**Method 1 · Direct**  
Work estimate O(d²).

1. Build a shifted copy of the second polynomial for every coefficient of the first.
2. Add each row to the result.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return Poly(p,False) * Poly(q,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d²).

1. Multiply only pairs of nonzero coefficients.
2. Accumulate each product at index i + j directly.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return Poly(p,True) * Poly(q,True)

run(improved)
```

**First three examples explained**

- **Row 1** The result has degree 3, leading coefficient 1 and constant coefficient -2.
- **Row 2** The result has degree 3, leading coefficient 1 and constant coefficient 1.
- **Row 3** The result has degree 2, leading coefficient 1 and constant coefficient 4.

### 504. Polynomial quotient operator

**Method 1 · Direct**  
Work estimate O(d²).

1. Divide the leading terms.
2. Subtract the shifted multiple in a fresh remainder array and repeat for each power.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return Poly(p,False) / Poly(q,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d²).

1. Use one working remainder.
2. Cancel one leading term at a time in place and skip zero factors.
3. Keep the quotient.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    q = read(lines[1])[1:]
    return Poly(p,True) / Poly(q,True)

run(improved)
```

**First three examples explained**

- **Row 1** Every resulting coefficient vanishes. The zero polynomial uses two fields, both zero.
- **Row 2** The result has degree 1, leading coefficient 0.5 and constant coefficient 0.5.
- **Row 3** The second polynomial is identically zero, so division is undefined.

### 505. Roots on a closed interval

**Method 1 · Direct**  
Work estimate degree and precision dependent.

1. Remove shared factors of the polynomial and its derivative to separate repeated roots.
2. Build a chain beginning with the reduced polynomial and its derivative, then append each negative remainder.
3. Ignore zeros when counting sign changes at each endpoint.
4. The drop in the count gives the number of distinct roots in the interval excluding the left endpoint.
5. Check that endpoint separately and split intervals until every root is isolated.

```python
def direct(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    l,r = read(lines[1])
    return roots(p,l,r,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate degree and precision dependent.

1. Use the same root count but save both endpoint counts with each interval.
2. Evaluate just the new midpoint and reuse that value on both sides.
3. Skip intervals whose endpoint counts agree.
4. Visit left intervals first for increasing output.

```python
def improved(s):
    lines = s.splitlines()
    p = read(lines[0])[1:]
    l,r = read(lines[1])
    return roots(p,l,r,True)

run(improved)
```

**First three examples explained**

- **Row 1** Both −1 and 1 are zeros of x² − 1 and lie on the included endpoints.
- **Row 2** (x − 2)² vanishes twice at the same location.
- **Row 3** x² + 1 stays positive on the entire interval.

### 506. Reduce a fraction

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q = read(s)
    return reduce_pair(p,q,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q = read(s)
    return reduce_pair(p,q,True)

run(improved)
```

**First three examples explained**

- **Row 1** The input reduces to 0. The denominator is written as positive.
- **Row 2** The input reduces to -3/4. The denominator is written as positive.
- **Row 3** The input reduces to -3/4. The denominator is written as positive.

### 507. Fraction sum

```math
\frac{p}{q}+\frac{u}{v}=\frac{pv+uq}{qv}
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q,u,v = read(s)
    return reduce_pair(p*v+u*q,q*v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q,u,v = read(s)
    return reduce_pair(p*v+u*q,q*v,True)

run(improved)
```

**First three examples explained**

- **Row 1** (1/2) + (-1/2) = 0. The requested fields are `0 1`.
- **Row 2** (0) + (4/5) = 4/5. The requested fields are `4 5`.
- **Row 3** (1/3) + (-2/5) = -1/15. The requested fields are `-1 15`.

### 508. Fraction difference

```math
\frac{p}{q}-\frac{u}{v}=\frac{pv-uq}{qv}
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q,u,v = read(s)
    return reduce_pair(p*v-u*q,q*v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q,u,v = read(s)
    return reduce_pair(p*v-u*q,q*v,True)

run(improved)
```

**First three examples explained**

- **Row 1** (1/2) − (-1/2) = 1. The requested fields are `1 1`.
- **Row 2** (0) − (4/5) = -4/5. The requested fields are `-4 5`.
- **Row 3** (1/3) − (-2/5) = 11/15. The requested fields are `11 15`.

### 509. Fraction product

```math
\frac{p}{q}\cdot\frac{u}{v}=\frac{pu}{qv}
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q,u,v = read(s)
    return reduce_pair(p*u,q*v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q,u,v = read(s)
    return reduce_pair(p*u,q*v,True)

run(improved)
```

**First three examples explained**

- **Row 1** (1/2) × (-1/2) = -1/4. The requested fields are `-1 4`.
- **Row 2** (0) × (4/5) = 0. The requested fields are `0 1`.
- **Row 3** (1/3) × (-2/5) = -2/15. The requested fields are `-2 15`.

### 510. Fraction quotient

```math
\frac{p/q}{u/v}=\frac{pv}{qu}\quad(u\ne0)
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q,u,v = read(s)
    return reduce_pair(p*v,q*u,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q,u,v = read(s)
    return reduce_pair(p*v,q*u,True)

run(improved)
```

**First three examples explained**

- **Row 1** The second operand represents zero, so the quotient is undefined.
- **Row 2** (0) ÷ (-1/2) = 0. The requested fields are `0 1`.
- **Row 3** (-3/4) ÷ (5/6) = -9/10. The requested fields are `-9 10`.

### 511. Lowest terms

**Method 1 · Direct**  
Work estimate O(√V).

1. Search for a common factor by testing divisor pairs.
2. The greatest must be one.

```python
def direct(s):
    p,q = read(s)
    return trial_divisor(p,q) == 1

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Apply successive remainders until the second value is zero.
2. Check that the last nonzero divisor equals one.

```python
def improved(s):
    p,q = read(s)
    return divisor(p,q) == 1

run(improved)
```

**First three examples explained**

- **Row 1** The greatest common divisor of 0 and -1 is 1.
- **Row 2** The greatest common divisor of 2 and 4 is 2.
- **Row 3** The greatest common divisor of -3 and 5 is 1.

### 512. Common denominator

**Method 1 · Direct**  
Work estimate O(√V).

1. Reduce both fractional parts by searching divisor pairs.
2. Form their least common denominator and rescale each numerator.

```python
def direct(s):
    p,q,u,v = read(s)
    return same_base(p,q,u,v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Use Euclid’s algorithm for all reductions.
2. Divide out the shared factor before multiplying denominators and then scale each numerator.

```python
def improved(s):
    p,q,u,v = read(s)
    return same_base(p,q,u,v,True)

run(improved)
```

**First three examples explained**

- **Row 1** Both values are represented exactly with common denominator 2.
- **Row 2** Both values are represented exactly with common denominator 5.
- **Row 3** Both values are represented exactly with common denominator 15.

### 513. Positive fraction

**Method 1 · Direct**  
Work estimate O(log(V + 1)).

1. Reduce the fraction to a positive denominator.
2. Compare its numerator with zero.

```python
def direct(s):
    p,q = read(s)
    p,q = reduce_pair(p,q,True)
    return p > 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The sign of the product is the sign of the quotient.
2. Test it directly, leaving zero outside both strict signs.

```python
def improved(s):
    p,q = read(s)
    return p*q > 0

run(improved)
```

**First three examples explained**

- **Row 1** The value 0 is zero.
- **Row 2** The value -3/4 is negative.
- **Row 3** The value 3/4 is positive.

### 514. Negative fraction

**Method 1 · Direct**  
Work estimate O(log(V + 1)).

1. Reduce the fraction to a positive denominator.
2. Compare its numerator with zero.

```python
def direct(s):
    p,q = read(s)
    p,q = reduce_pair(p,q,True)
    return p < 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The sign of the product is the sign of the quotient.
2. Test it directly, leaving zero outside both strict signs.

```python
def improved(s):
    p,q = read(s)
    return p*q < 0

run(improved)
```

**First three examples explained**

- **Row 1** The value 0 is zero.
- **Row 2** The value -3/4 is negative.
- **Row 3** The value 3/4 is positive.

### 515. Compare fractions

**Method 1 · Direct**  
Work estimate O(log(V + 1)).

1. Rewrite the fractions with a common positive denominator.
2. Compare the resulting numerators.

```python
def direct(s):
    p,q,u,v = read(s)
    a,b,d = same_base(p,q,u,v,True)
    return sign(a-b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Cross-multiply once.
2. Account for the sign of the product of denominators before reporting the comparison.

```python
def improved(s):
    p,q,u,v = read(s)
    return sign((p*v-u*q)*q*v)

run(improved)
```

**First three examples explained**

- **Row 1** In lowest terms, 1/2 = 1/2.
- **Row 2** In lowest terms, -1/3 < 1/2.
- **Row 3** In lowest terms, 2/3 > 1/2.

### 516. Fraction sum operator

```math
\frac{p}{q}+\frac{u}{v}=\frac{pv+uq}{qv}
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q,u,v = read(s)
    return Ratio(p,q,False) + Ratio(u,v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q,u,v = read(s)
    return Ratio(p,q,True) + Ratio(u,v,True)

run(improved)
```

**First three examples explained**

- **Row 1** (1/2) + (-1/2) = 0. The requested fields are `0 1`.
- **Row 2** (0) + (4/5) = 4/5. The requested fields are `4 5`.
- **Row 3** (1/3) + (-2/5) = -1/15. The requested fields are `-1 15`.

### 517. Fraction difference operator

```math
\frac{p}{q}-\frac{u}{v}=\frac{pv-uq}{qv}
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q,u,v = read(s)
    return Ratio(p,q,False) - Ratio(u,v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q,u,v = read(s)
    return Ratio(p,q,True) - Ratio(u,v,True)

run(improved)
```

**First three examples explained**

- **Row 1** (1/2) − (-1/2) = 1. The requested fields are `1 1`.
- **Row 2** (0) − (4/5) = -4/5. The requested fields are `-4 5`.
- **Row 3** (1/3) − (-2/5) = 11/15. The requested fields are `11 15`.

### 518. Fraction product operator

```math
\frac{p}{q}\cdot\frac{u}{v}=\frac{pu}{qv}
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q,u,v = read(s)
    return Ratio(p,q,False) * Ratio(u,v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q,u,v = read(s)
    return Ratio(p,q,True) * Ratio(u,v,True)

run(improved)
```

**First three examples explained**

- **Row 1** (1/2) × (-1/2) = -1/4. The requested fields are `-1 4`.
- **Row 2** (0) × (4/5) = 0. The requested fields are `0 1`.
- **Row 3** (1/3) × (-2/5) = -2/15. The requested fields are `-2 15`.

### 519. Fraction quotient operator

```math
\frac{p/q}{u/v}=\frac{pv}{qu}\quad(u\ne0)
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q,u,v = read(s)
    return Ratio(p,q,False) / Ratio(u,v,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q,u,v = read(s)
    return Ratio(p,q,True) / Ratio(u,v,True)

run(improved)
```

**First three examples explained**

- **Row 1** The second operand represents zero, so the quotient is undefined.
- **Row 2** (0) ÷ (-1/2) = 0. The requested fields are `0 1`.
- **Row 3** (-3/4) ÷ (5/6) = -9/10. The requested fields are `-9 10`.

### 520. Increment a fraction

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q = read(s)
    p += q
    return reduce_pair(p,q,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q = read(s)
    p += q
    return reduce_pair(p,q,True)

run(improved)
```

**First three examples explained**

- **Row 1** The input reduces to 0. Adding one gives 1.
- **Row 2** The input reduces to -1. Adding one gives 0.
- **Row 3** The input reduces to -3/4. Adding one gives 1/4.

### 521. Decrement a fraction

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    p,q = read(s)
    p -= q
    return reduce_pair(p,q,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Reduce the pair, treating a zero denominator as undefined.

```python
def improved(s):
    p,q = read(s)
    p -= q
    return reduce_pair(p,q,True)

run(improved)
```

**First three examples explained**

- **Row 1** The input reduces to 0. Subtracting one gives -1.
- **Row 2** The input reduces to -1. Subtracting one gives -2.
- **Row 3** The input reduces to -3/4. Subtracting one gives -7/4.

### 522. Mixed number record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['whole', 'p', 'q']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    whole, p, q = v
    return (whole, p, q)

run(improved)
```

**First three examples explained**

- **Row 1** The whole and fractional fields stay in input order. The 3 output fields are `0 0 1`.
- **Row 2** The whole and fractional fields stay in input order. The 3 output fields are `-2 2 4`.
- **Row 3** The whole and fractional fields stay in input order. The 3 output fields are `1 7 3`.

### 523. Mixed number record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['whole', 'p', 'q']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    whole, p, q = v
    return (whole, p, q)

run(improved)
```

**First three examples explained**

- **Row 1** The whole and fractional fields stay in input order. The 3 output fields are `0 0 1`.
- **Row 2** The whole and fractional fields stay in input order. The 3 output fields are `-2 2 4`.
- **Row 3** The whole and fractional fields stay in input order. The 3 output fields are `1 7 3`.

### 524. Mixed number record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['whole', 'p', 'q']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    whole, p, q = v
    return (whole, p, q)

run(improved)
```

**First three examples explained**

- **Row 1** The whole and fractional fields stay in input order. The 3 output fields are `0 0 1`.
- **Row 2** The whole and fractional fields stay in input order. The 3 output fields are `-2 2 4`.
- **Row 3** The whole and fractional fields stay in input order. The 3 output fields are `1 7 3`.

### 525. Normalize a mixed number

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    w,p,q = read(s)
    p += w*q
    return mixed(reduce_pair(p,q,False))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Use floor division and the nonnegative remainder for the mixed form.

```python
def improved(s):
    w,p,q = read(s)
    p += w*q
    return mixed(reduce_pair(p,q,True))

run(improved)
```

**First three examples explained**

- **Row 1** The fractional part of an integer is written as 0/1.
- **Row 2** −2 + 1/2 is −1.5 with a nonnegative fractional part.
- **Row 3** The whole units in the numerator carry into the whole part.

### 526. Mixed number sum

```math
\frac{p}{q}+\frac{u}{v}=\frac{pv+uq}{qv}
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    w,p,q,z,u,v = read(s)
    p += w*q
    u += z*v
    return mixed(reduce_pair(p*v+u*q,q*v,False))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Use floor division and the nonnegative remainder for the mixed form.

```python
def improved(s):
    w,p,q,z,u,v = read(s)
    p += w*q
    u += z*v
    return mixed(reduce_pair(p*v+u*q,q*v,True))

run(improved)
```

**First three examples explained**

- **Row 1** (1/2) + (1/3) = 5/6. The requested fields are `0 5 6`.
- **Row 2** (-3/2) + (3/2) = 0. The requested fields are `0 0 1`.
- **Row 3** (2) + (0) = 2. The requested fields are `2 0 1`.

### 527. Mixed number difference

```math
\frac{p}{q}-\frac{u}{v}=\frac{pv-uq}{qv}
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    w,p,q,z,u,v = read(s)
    p += w*q
    u += z*v
    return mixed(reduce_pair(p*v-u*q,q*v,False))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Use floor division and the nonnegative remainder for the mixed form.

```python
def improved(s):
    w,p,q,z,u,v = read(s)
    p += w*q
    u += z*v
    return mixed(reduce_pair(p*v-u*q,q*v,True))

run(improved)
```

**First three examples explained**

- **Row 1** (1/2) − (1/3) = 1/6. The requested fields are `0 1 6`.
- **Row 2** (-3/2) − (3/2) = -3. The requested fields are `-3 0 1`.
- **Row 3** (2) − (0) = 2. The requested fields are `2 0 1`.

### 528. Mixed number product

```math
\frac{p}{q}\cdot\frac{u}{v}=\frac{pu}{qv}
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    w,p,q,z,u,v = read(s)
    p += w*q
    u += z*v
    return mixed(reduce_pair(p*u,q*v,False))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Use floor division and the nonnegative remainder for the mixed form.

```python
def improved(s):
    w,p,q,z,u,v = read(s)
    p += w*q
    u += z*v
    return mixed(reduce_pair(p*u,q*v,True))

run(improved)
```

**First three examples explained**

- **Row 1** (1/2) × (1/3) = 1/6. The requested fields are `0 1 6`.
- **Row 2** (-3/2) × (3/2) = -9/4. The requested fields are `-3 3 4`.
- **Row 3** (2) × (0) = 0. The requested fields are `0 0 1`.

### 529. Mixed number quotient

```math
\frac{p/q}{u/v}=\frac{pv}{qu}\quad(u\ne0)
```

**Method 1 · Direct**  
Work estimate O(√V).

1. Form the numerator and denominator shown below.
2. Test paired divisors up to the smaller magnitude’s square root and divide both fields by the greatest common divisor.

```python
def direct(s):
    w,p,q,z,u,v = read(s)
    p += w*q
    u += z*v
    return mixed(reduce_pair(p*v,q*u,False))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Move any denominator sign to the numerator.
2. Use successive remainders to obtain the greatest common divisor.
3. Use floor division and the nonnegative remainder for the mixed form.

```python
def improved(s):
    w,p,q,z,u,v = read(s)
    p += w*q
    u += z*v
    return mixed(reduce_pair(p*v,q*u,True))

run(improved)
```

**First three examples explained**

- **Row 1** (1/2) ÷ (1/3) = 3/2. The requested fields are `1 1 2`.
- **Row 2** (-3/2) ÷ (3/2) = -1. The requested fields are `-1 0 1`.
- **Row 3** The second operand represents zero, so the quotient is undefined.

### 530. Canonical mixed form

**Method 1 · Direct**  
Work estimate O(√V).

1. Search for a common factor by testing divisor pairs.
2. The greatest must be one.

```python
def direct(s):
    w,p,q = read(s)
    return trial_divisor(p,q) == 1 and 0 <= p < q

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Apply successive remainders until the second value is zero.
2. Check that the last nonzero divisor equals one.

```python
def improved(s):
    w,p,q = read(s)
    return 0 <= p < q and divisor(p,q) == 1

run(improved)
```

**First three examples explained**

- **Row 1** The greatest common divisor of 0 and 1 is 1. The numerator is in the proper range.
- **Row 2** The greatest common divisor of 2 and 4 is 2. The numerator is in the proper range.
- **Row 3** The greatest common divisor of 5 and 3 is 1. The numerator is not in the proper range.

### 531. Mixed numbers with a shared denominator

**Method 1 · Direct**  
Work estimate O(√V).

1. Reduce both fractional parts by searching divisor pairs.
2. Form their least common denominator and rescale each numerator.

```python
def direct(s):
    w,p,q,z,u,v = read(s)
    w,p = w+p//q,p%q
    z,u = z+u//v,u%v
    a,b,d = same_base(p,q,u,v,False)
    return rows([[w,a,d],[z,b,d]])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(V + 1)).

1. Use Euclid’s algorithm for all reductions.
2. Divide out the shared factor before multiplying denominators and then scale each numerator.

```python
def improved(s):
    w,p,q,z,u,v = read(s)
    w,p = w+p//q,p%q
    z,u = z+u//v,u%v
    a,b,d = same_base(p,q,u,v,True)
    return rows([[w,a,d],[z,b,d]])

run(improved)
```

**First three examples explained**

- **Row 1** Both values are represented exactly with common denominator 6.
- **Row 2** Both values are represented exactly with common denominator 2.
- **Row 3** Both values are represented exactly with common denominator 1.

### 532. Complex number record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['real', 'imag']
    record = {}
    for j in span(0,1):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    real, imag = v
    return (real, imag)

run(improved)
```

**First three examples explained**

- **Row 1** The real and imaginary parts stay in input order. The 2 output fields are `0 0`.
- **Row 2** The real and imaginary parts stay in input order. The 2 output fields are `0 -2`.
- **Row 3** The real and imaginary parts stay in input order. The 2 output fields are `1.5 3`.

### 533. Complex number record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['real', 'imag']
    record = {}
    for j in span(0,1):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    real, imag = v
    return (real, imag)

run(improved)
```

**First three examples explained**

- **Row 1** The real and imaginary parts stay in input order. The 2 output fields are `0 0`.
- **Row 2** The real and imaginary parts stay in input order. The 2 output fields are `0 -2`.
- **Row 3** The real and imaginary parts stay in input order. The 2 output fields are `1.5 3`.

### 534. Complex number record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['real', 'imag']
    record = {}
    for j in span(0,1):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    real, imag = v
    return (real, imag)

run(improved)
```

**First three examples explained**

- **Row 1** The real and imaginary parts stay in input order. The 2 output fields are `0 0`.
- **Row 2** The real and imaginary parts stay in input order. The 2 output fields are `0 -2`.
- **Row 3** The real and imaginary parts stay in input order. The 2 output fields are `1.5 3`.

### 535. Complex sum

**Method 1 · Direct**  
Work estimate O(1).

1. Write the numbers as two component arrays.
2. Combine matching components in a loop.

```python
def direct(s):
    a,b,c,d = read(s)
    x,y = [a,b],[c,d]
    out = []
    for j in span(0,1):
        out.append(x[j] + y[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Pair real parts directly.
2. Pair imaginary parts separately to avoid intermediate arrays.

```python
def improved(s):
    a,b,c,d = read(s)
    return [a+c,b+d]

run(improved)
```

**First three examples explained**

- **Row 1** The real component is 1 and the imaginary component is 2.
- **Row 2** The real component is 0 and the imaginary component is 2.
- **Row 3** The real component is 6 and the imaginary component is 0.

### 536. Complex difference

**Method 1 · Direct**  
Work estimate O(1).

1. Write the numbers as two component arrays.
2. Combine matching components in a loop.

```python
def direct(s):
    a,b,c,d = read(s)
    x,y = [a,b],[c,d]
    out = []
    for j in span(0,1):
        out.append(x[j] - y[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Pair real parts directly.
2. Pair imaginary parts separately to avoid intermediate arrays.

```python
def improved(s):
    a,b,c,d = read(s)
    return [a-c,b-d]

run(improved)
```

**First three examples explained**

- **Row 1** The real component is 1 and the imaginary component is 2.
- **Row 2** The real component is 0 and the imaginary component is 0.
- **Row 3** The real component is 0 and the imaginary component is -4.

### 537. Complex product

```math
(a+bi)(c+di)=(ac-bd)+(ad+bc)i
```

**Method 1 · Direct**  
Work estimate O(1).

1. Expand all four products.
2. Replace the square of the imaginary unit by −1.

```python
def direct(s):
    a,b,c,d = read(s)
    return cmul([a,b],[c,d])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Save the two diagonal products.
2. Recover the two cross terms together from the product of sums, using three multiplications.

```python
def improved(s):
    a,b,c,d = read(s)
    u,v = a*c,b*d
    return [u-v,(a+b)*(c+d)-u-v]

run(improved)
```

**First three examples explained**

- **Row 1** The real component is 0 and the imaginary component is 0.
- **Row 2** The real component is -1 and the imaginary component is 0.
- **Row 3** The real component is 13 and the imaginary component is 0.

### 538. Complex quotient

```math
\frac{a+bi}{c+di}=\frac{ac+bd}{c^2+d^2}+\frac{bc-ad}{c^2+d^2}i\quad(c^2+d^2>0)
```

**Method 1 · Direct**  
Work estimate O(1).

1. Multiply numerator and denominator by the conjugate.
2. Divide both resulting components by the real denominator.

```python
def direct(s):
    a,b,c,d = read(s)
    if c == d == 0:
        return "UNDEFINED"
    u,v = cmul([a,b],[c,-d])
    t = cmul([c,d],[c,-d])[0]
    return [u/t,v/t]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Reject the zero divisor.
2. Compute the squared magnitude once and use the two expanded numerators.

```python
def improved(s):
    a,b,c,d = read(s)
    if c == d == 0:
        return "UNDEFINED"
    t = c*c+d*d
    return [(a*c+b*d)/t,(b*c-a*d)/t]

run(improved)
```

**First three examples explained**

- **Row 1** Both components of the second complex number vanish.
- **Row 2** The real component is 1 and the imaginary component is 0.
- **Row 3** The real component is 0.384615 and the imaginary component is -0.923077.

### 539. Complex power

**Method 1 · Direct**  
Work estimate O(n).

1. Start at the complex identity.
2. Multiply by the original number n times.

```python
def direct(s):
    a,b,n = read(s)
    x,y = [a,b],[1,0]
    for j in span(1,n):
        y = cmul(y,x)
    return y

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(n + 1)).

1. Consume one binary digit of n at a time.
2. Multiply for a set bit and square the base before halving n.

```python
def improved(s):
    a,b,n = read(s)
    x,y = [a,b],[1,0]
    while n:
        if n%2:
            y = cmul(y,x)
        x = cmul(x,x)
        n //= 2
    return y

run(improved)
```

**First three examples explained**

- **Row 1** Power zero gives real part one and imaginary part zero.
- **Row 2** Four multiplications by i give 1.
- **Row 3** (1 + i)² = 2i, so the cube is −2 + 2i.

### 540. Plane point record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y']
    record = {}
    for j in span(0,1):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y = v
    return (x, y)

run(improved)
```

**First three examples explained**

- **Row 1** The two coordinates stay in input order. The 2 output fields are `0 0`.
- **Row 2** The two coordinates stay in input order. The 2 output fields are `-2 0`.
- **Row 3** The two coordinates stay in input order. The 2 output fields are `1.5 -3`.

### 541. Plane point record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y']
    record = {}
    for j in span(0,1):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y = v
    return (x, y)

run(improved)
```

**First three examples explained**

- **Row 1** The two coordinates stay in input order. The 2 output fields are `0 0`.
- **Row 2** The two coordinates stay in input order. The 2 output fields are `-2 0`.
- **Row 3** The two coordinates stay in input order. The 2 output fields are `1.5 -3`.

### 542. Plane point record

**Method 1 · Direct**  
Work estimate O(1).

1. Walk the punctuation pattern one character at a time.
2. Replace each variable with the next formatted value.

```python
def direct(s):
    v = read(s)
    text = ""
    j = 0
    for c in "(x, y)":
        if "a" <= c <= "z":
            text += show(v[j])
            j += 1
        else:
            text += c
    return text

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the coordinates in input order.
2. Format all fields in a single expression, keeping the required spaces.

```python
def improved(s):
    x,y = read(s)
    return f"({show(x)}, {show(y)})"

run(improved)
```

**First three examples explained**

- **Row 1** The punctuation groups the 2 numeric fields in their original order. This gives `(0, 0)`.
- **Row 2** The punctuation groups the 2 numeric fields in their original order. This gives `(-2, 0)`.
- **Row 3** The punctuation groups the 2 numeric fields in their original order. This gives `(1.5, -3)`.

### 543. Euclidean distance

```math
d=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}
```

**Method 1 · Direct**  
Work estimate O(1).

1. Sum squared coordinate differences.
2. Bisect a scaled interval to find the square root.

```python
def direct(s):
    v = read(s)
    a,b = v[:2],v[2:]
    return root(dist2(a,b))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Compute the same squared distance.
2. Average the current estimate and the quotient until the estimate stabilizes.

```python
def improved(s):
    v = read(s)
    a,b = v[:2],v[2:]
    return newton(dist2(a,b))

run(improved)
```

**First three examples explained**

- **Row 1** The absolute coordinate differences are `0 0`. The requested distance is 0.
- **Row 2** The absolute coordinate differences are `0 3`. The requested distance is 3.
- **Row 3** The absolute coordinate differences are `3 4`. The requested distance is 5.

### 544. Absolute separation along the x-axis

**Method 1 · Direct**  
Work estimate O(1).

1. Find the absolute difference on every axis.
2. Select the requested component.

```python
def direct(s):
    v = read(s)
    a,b = v[:2],v[2:]
    v = []
    for j in span(0,1):
        v.append(mag(a[j]-b[j]))
    return v[0]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read only the chosen pair of coordinates.
2. Subtract and remove the sign.

```python
def improved(s):
    v = read(s)
    a,b = v[:2],v[2:]
    return mag(a[0]-b[0])

run(improved)
```

**First three examples explained**

- **Row 1** The absolute coordinate differences are `0 0`. The requested distance is 0.
- **Row 2** The absolute coordinate differences are `0 3`. The requested distance is 0.
- **Row 3** The absolute coordinate differences are `3 4`. The requested distance is 3.

### 545. Absolute separation along the y-axis

**Method 1 · Direct**  
Work estimate O(1).

1. Find the absolute difference on every axis.
2. Select the requested component.

```python
def direct(s):
    v = read(s)
    a,b = v[:2],v[2:]
    v = []
    for j in span(0,1):
        v.append(mag(a[j]-b[j]))
    return v[1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read only the chosen pair of coordinates.
2. Subtract and remove the sign.

```python
def improved(s):
    v = read(s)
    a,b = v[:2],v[2:]
    return mag(a[1]-b[1])

run(improved)
```

**First three examples explained**

- **Row 1** The absolute coordinate differences are `0 0`. The requested distance is 0.
- **Row 2** The absolute coordinate differences are `0 3`. The requested distance is 3.
- **Row 3** The absolute coordinate differences are `3 4`. The requested distance is 4.

### 546. Reflection in the origin

**Method 1 · Direct**  
Work estimate O(1).

1. Write the reflection as a matrix of signs and zeros.
2. Take each row’s dot product with the point.

```python
def direct(s):
    v = read(s)
    transform = [[-1, 0], [0, -1]]
    out = []
    for row in transform:
        out.append(total(row[j]*v[j] for j in span(0,1)))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read the nonzero component in each transformation row.
2. Copy, swap or negate just those coordinates.

```python
def improved(s):
    x,y = read(s)
    return [-x,-y]

run(improved)
```

**First three examples explained**

- **Row 1** The point `0 0` maps to itself under this reflection.
- **Row 2** The reflection maps `-2 0` to `2 0`, preserving distance from the origin.
- **Row 3** The reflection maps `1.5 -3` to `-1.5 3`, preserving distance from the origin.

### 547. Reflection in the x-axis

**Method 1 · Direct**  
Work estimate O(1).

1. Write the reflection as a matrix of signs and zeros.
2. Take each row’s dot product with the point.

```python
def direct(s):
    v = read(s)
    transform = [[1, 0], [0, -1]]
    out = []
    for row in transform:
        out.append(total(row[j]*v[j] for j in span(0,1)))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read the nonzero component in each transformation row.
2. Copy, swap or negate just those coordinates.

```python
def improved(s):
    x,y = read(s)
    return [x,-y]

run(improved)
```

**First three examples explained**

- **Row 1** The point `0 0` maps to itself under this reflection.
- **Row 2** The point `-2 0` maps to itself under this reflection.
- **Row 3** The reflection maps `1.5 -3` to `1.5 3`, preserving distance from the origin.

### 548. Reflection in the y-axis

**Method 1 · Direct**  
Work estimate O(1).

1. Write the reflection as a matrix of signs and zeros.
2. Take each row’s dot product with the point.

```python
def direct(s):
    v = read(s)
    transform = [[-1, 0], [0, 1]]
    out = []
    for row in transform:
        out.append(total(row[j]*v[j] for j in span(0,1)))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read the nonzero component in each transformation row.
2. Copy, swap or negate just those coordinates.

```python
def improved(s):
    x,y = read(s)
    return [-x,y]

run(improved)
```

**First three examples explained**

- **Row 1** The point `0 0` maps to itself under this reflection.
- **Row 2** The reflection maps `-2 0` to `2 0`, preserving distance from the origin.
- **Row 3** The reflection maps `1.5 -3` to `-1.5 -3`, preserving distance from the origin.

### 549. Reflection in the line y=x

**Method 1 · Direct**  
Work estimate O(1).

1. Write the reflection as a matrix of signs and zeros.
2. Take each row’s dot product with the point.

```python
def direct(s):
    v = read(s)
    transform = [[0, 1], [1, 0]]
    out = []
    for row in transform:
        out.append(total(row[j]*v[j] for j in span(0,1)))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read the nonzero component in each transformation row.
2. Copy, swap or negate just those coordinates.

```python
def improved(s):
    x,y = read(s)
    return [y,x]

run(improved)
```

**First three examples explained**

- **Row 1** The point `0 0` maps to itself under this reflection.
- **Row 2** The reflection maps `-2 0` to `0 -2`, preserving distance from the origin.
- **Row 3** The reflection maps `1.5 -3` to `-3 1.5`, preserving distance from the origin.

### 550. Reflection in the line y=-x

**Method 1 · Direct**  
Work estimate O(1).

1. Write the reflection as a matrix of signs and zeros.
2. Take each row’s dot product with the point.

```python
def direct(s):
    v = read(s)
    transform = [[0, -1], [-1, 0]]
    out = []
    for row in transform:
        out.append(total(row[j]*v[j] for j in span(0,1)))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read the nonzero component in each transformation row.
2. Copy, swap or negate just those coordinates.

```python
def improved(s):
    x,y = read(s)
    return [-y,-x]

run(improved)
```

**First three examples explained**

- **Row 1** The point `0 0` maps to itself under this reflection.
- **Row 2** The reflection maps `-2 0` to `0 2`, preserving distance from the origin.
- **Row 3** The reflection maps `1.5 -3` to `3 -1.5`, preserving distance from the origin.

### 551. Quadrant 1

**Method 1 · Direct**  
Work estimate O(1).

1. Exclude the two axes.
2. Classify the point from the sign pair and compare the quadrant number.

```python
def direct(s):
    x,y = read(s)
    if x == 0 or y == 0:
        return False
    if x > 0:
        quadrant = 1 if y > 0 else 4
    else:
        quadrant = 2 if y > 0 else 3
    return quadrant == 1

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Test the required sign of x.
2. Check the sign of y only when x qualifies.

```python
def improved(s):
    x,y = read(s)
    return x > 0 and y > 0

run(improved)
```

**First three examples explained**

- **Row 1** The point lies on an axis and cannot be strictly inside any quadrant.
- **Row 2** The signs of the coordinates place this point in quadrant 1.
- **Row 3** The signs of the coordinates place this point in quadrant 3.

### 552. Quadrant 2

**Method 1 · Direct**  
Work estimate O(1).

1. Exclude the two axes.
2. Classify the point from the sign pair and compare the quadrant number.

```python
def direct(s):
    x,y = read(s)
    if x == 0 or y == 0:
        return False
    if x > 0:
        quadrant = 1 if y > 0 else 4
    else:
        quadrant = 2 if y > 0 else 3
    return quadrant == 2

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Test the required sign of x.
2. Check the sign of y only when x qualifies.

```python
def improved(s):
    x,y = read(s)
    return x < 0 and y > 0

run(improved)
```

**First three examples explained**

- **Row 1** The point lies on an axis and cannot be strictly inside any quadrant.
- **Row 2** The signs of the coordinates place this point in quadrant 2.
- **Row 3** The signs of the coordinates place this point in quadrant 4.

### 553. Quadrant 3

**Method 1 · Direct**  
Work estimate O(1).

1. Exclude the two axes.
2. Classify the point from the sign pair and compare the quadrant number.

```python
def direct(s):
    x,y = read(s)
    if x == 0 or y == 0:
        return False
    if x > 0:
        quadrant = 1 if y > 0 else 4
    else:
        quadrant = 2 if y > 0 else 3
    return quadrant == 3

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Test the required sign of x.
2. Check the sign of y only when x qualifies.

```python
def improved(s):
    x,y = read(s)
    return x < 0 and y < 0

run(improved)
```

**First three examples explained**

- **Row 1** The point lies on an axis and cannot be strictly inside any quadrant.
- **Row 2** The signs of the coordinates place this point in quadrant 3.
- **Row 3** The signs of the coordinates place this point in quadrant 1.

### 554. Quadrant 4

**Method 1 · Direct**  
Work estimate O(1).

1. Exclude the two axes.
2. Classify the point from the sign pair and compare the quadrant number.

```python
def direct(s):
    x,y = read(s)
    if x == 0 or y == 0:
        return False
    if x > 0:
        quadrant = 1 if y > 0 else 4
    else:
        quadrant = 2 if y > 0 else 3
    return quadrant == 4

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Test the required sign of x.
2. Check the sign of y only when x qualifies.

```python
def improved(s):
    x,y = read(s)
    return x > 0 and y < 0

run(improved)
```

**First three examples explained**

- **Row 1** The point lies on an axis and cannot be strictly inside any quadrant.
- **Row 2** The signs of the coordinates place this point in quadrant 4.
- **Row 3** The signs of the coordinates place this point in quadrant 2.

### 555. Space point record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y', 'z']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y, z = v
    return (x, y, z)

run(improved)
```

**First three examples explained**

- **Row 1** The three coordinates stay in input order. The 3 output fields are `0 0 0`.
- **Row 2** The three coordinates stay in input order. The 3 output fields are `-2 0 4`.
- **Row 3** The three coordinates stay in input order. The 3 output fields are `1.5 -3 2`.

### 556. Space point record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y', 'z']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y, z = v
    return (x, y, z)

run(improved)
```

**First three examples explained**

- **Row 1** The three coordinates stay in input order. The 3 output fields are `0 0 0`.
- **Row 2** The three coordinates stay in input order. The 3 output fields are `-2 0 4`.
- **Row 3** The three coordinates stay in input order. The 3 output fields are `1.5 -3 2`.

### 557. Space point record

**Method 1 · Direct**  
Work estimate O(1).

1. Walk the punctuation pattern one character at a time.
2. Replace each variable with the next formatted value.

```python
def direct(s):
    v = read(s)
    text = ""
    j = 0
    for c in "(x, y, z)":
        if "a" <= c <= "z":
            text += show(v[j])
            j += 1
        else:
            text += c
    return text

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the coordinates in input order.
2. Format all fields in a single expression, keeping the required spaces.

```python
def improved(s):
    x,y,z = read(s)
    return f"({show(x)}, {show(y)}, {show(z)})"

run(improved)
```

**First three examples explained**

- **Row 1** The punctuation groups the 3 numeric fields in their original order. This gives `(0, 0, 0)`.
- **Row 2** The punctuation groups the 3 numeric fields in their original order. This gives `(-2, 0, 4)`.
- **Row 3** The punctuation groups the 3 numeric fields in their original order. This gives `(1.5, -3, 2)`.

### 558. Euclidean distance

```math
d=\sqrt{(x_2-x_1)^2+(y_2-y_1)^2+(z_2-z_1)^2}
```

**Method 1 · Direct**  
Work estimate O(1).

1. Sum squared coordinate differences.
2. Bisect a scaled interval to find the square root.

```python
def direct(s):
    v = read(s)
    a,b = v[:3],v[3:]
    return root(dist2(a,b))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Compute the same squared distance.
2. Average the current estimate and the quotient until the estimate stabilizes.

```python
def improved(s):
    v = read(s)
    a,b = v[:3],v[3:]
    return newton(dist2(a,b))

run(improved)
```

**First three examples explained**

- **Row 1** The absolute coordinate differences are `0 0 0`. The requested distance is 0.
- **Row 2** The absolute coordinate differences are `0 0 8`. The requested distance is 8.
- **Row 3** The absolute coordinate differences are `2 3 6`. The requested distance is 7.

### 559. Absolute separation along the x-axis

**Method 1 · Direct**  
Work estimate O(1).

1. Find the absolute difference on every axis.
2. Select the requested component.

```python
def direct(s):
    v = read(s)
    a,b = v[:3],v[3:]
    v = []
    for j in span(0,2):
        v.append(mag(a[j]-b[j]))
    return v[0]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read only the chosen pair of coordinates.
2. Subtract and remove the sign.

```python
def improved(s):
    v = read(s)
    a,b = v[:3],v[3:]
    return mag(a[0]-b[0])

run(improved)
```

**First three examples explained**

- **Row 1** The absolute coordinate differences are `0 0 0`. The requested distance is 0.
- **Row 2** The absolute coordinate differences are `0 0 8`. The requested distance is 0.
- **Row 3** The absolute coordinate differences are `2 3 6`. The requested distance is 2.

### 560. Absolute separation along the y-axis

**Method 1 · Direct**  
Work estimate O(1).

1. Find the absolute difference on every axis.
2. Select the requested component.

```python
def direct(s):
    v = read(s)
    a,b = v[:3],v[3:]
    v = []
    for j in span(0,2):
        v.append(mag(a[j]-b[j]))
    return v[1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read only the chosen pair of coordinates.
2. Subtract and remove the sign.

```python
def improved(s):
    v = read(s)
    a,b = v[:3],v[3:]
    return mag(a[1]-b[1])

run(improved)
```

**First three examples explained**

- **Row 1** The absolute coordinate differences are `0 0 0`. The requested distance is 0.
- **Row 2** The absolute coordinate differences are `0 0 8`. The requested distance is 0.
- **Row 3** The absolute coordinate differences are `2 3 6`. The requested distance is 3.

### 561. Absolute separation along the z-axis

**Method 1 · Direct**  
Work estimate O(1).

1. Find the absolute difference on every axis.
2. Select the requested component.

```python
def direct(s):
    v = read(s)
    a,b = v[:3],v[3:]
    v = []
    for j in span(0,2):
        v.append(mag(a[j]-b[j]))
    return v[2]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read only the chosen pair of coordinates.
2. Subtract and remove the sign.

```python
def improved(s):
    v = read(s)
    a,b = v[:3],v[3:]
    return mag(a[2]-b[2])

run(improved)
```

**First three examples explained**

- **Row 1** The absolute coordinate differences are `0 0 0`. The requested distance is 0.
- **Row 2** The absolute coordinate differences are `0 0 8`. The requested distance is 8.
- **Row 3** The absolute coordinate differences are `2 3 6`. The requested distance is 6.

### 562. Reflection in the origin

**Method 1 · Direct**  
Work estimate O(1).

1. Write the reflection as a matrix of signs and zeros.
2. Take each row’s dot product with the point.

```python
def direct(s):
    v = read(s)
    transform = [[-1, 0, 0], [0, -1, 0], [0, 0, -1]]
    out = []
    for row in transform:
        out.append(total(row[j]*v[j] for j in span(0,2)))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read the nonzero component in each transformation row.
2. Copy, swap or negate just those coordinates.

```python
def improved(s):
    x,y,z = read(s)
    return [-x,-y,-z]

run(improved)
```

**First three examples explained**

- **Row 1** The point `0 0 0` maps to itself under this reflection.
- **Row 2** The reflection maps `-2 0 4` to `2 0 -4`, preserving distance from the origin.
- **Row 3** The reflection maps `1.5 -3 2` to `-1.5 3 -2`, preserving distance from the origin.

### 563. Reflection in the xy-plane

**Method 1 · Direct**  
Work estimate O(1).

1. Write the reflection as a matrix of signs and zeros.
2. Take each row’s dot product with the point.

```python
def direct(s):
    v = read(s)
    transform = [[1, 0, 0], [0, 1, 0], [0, 0, -1]]
    out = []
    for row in transform:
        out.append(total(row[j]*v[j] for j in span(0,2)))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read the nonzero component in each transformation row.
2. Copy, swap or negate just those coordinates.

```python
def improved(s):
    x,y,z = read(s)
    return [x,y,-z]

run(improved)
```

**First three examples explained**

- **Row 1** The point `0 0 0` maps to itself under this reflection.
- **Row 2** The reflection maps `-2 0 4` to `-2 0 -4`, preserving distance from the origin.
- **Row 3** The reflection maps `1.5 -3 2` to `1.5 -3 -2`, preserving distance from the origin.

### 564. Reflection in the xz-plane

**Method 1 · Direct**  
Work estimate O(1).

1. Write the reflection as a matrix of signs and zeros.
2. Take each row’s dot product with the point.

```python
def direct(s):
    v = read(s)
    transform = [[1, 0, 0], [0, -1, 0], [0, 0, 1]]
    out = []
    for row in transform:
        out.append(total(row[j]*v[j] for j in span(0,2)))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read the nonzero component in each transformation row.
2. Copy, swap or negate just those coordinates.

```python
def improved(s):
    x,y,z = read(s)
    return [x,-y,z]

run(improved)
```

**First three examples explained**

- **Row 1** The point `0 0 0` maps to itself under this reflection.
- **Row 2** The point `-2 0 4` maps to itself under this reflection.
- **Row 3** The reflection maps `1.5 -3 2` to `1.5 3 2`, preserving distance from the origin.

### 565. Reflection in the yz-plane

**Method 1 · Direct**  
Work estimate O(1).

1. Write the reflection as a matrix of signs and zeros.
2. Take each row’s dot product with the point.

```python
def direct(s):
    v = read(s)
    transform = [[-1, 0, 0], [0, 1, 0], [0, 0, 1]]
    out = []
    for row in transform:
        out.append(total(row[j]*v[j] for j in span(0,2)))
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read the nonzero component in each transformation row.
2. Copy, swap or negate just those coordinates.

```python
def improved(s):
    x,y,z = read(s)
    return [-x,y,z]

run(improved)
```

**First three examples explained**

- **Row 1** The point `0 0 0` maps to itself under this reflection.
- **Row 2** The reflection maps `-2 0 4` to `2 0 4`, preserving distance from the origin.
- **Row 3** The reflection maps `1.5 -3 2` to `-1.5 -3 2`, preserving distance from the origin.

### 566. Circle record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y', 'radius']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y, radius = v
    return (x, y, radius)

run(improved)
```

**First three examples explained**

- **Row 1** The two center coordinates and radius stay in input order. The 3 output fields are `0 0 1`.
- **Row 2** The two center coordinates and radius stay in input order. The 3 output fields are `-1 3 2`.
- **Row 3** The two center coordinates and radius stay in input order. The 3 output fields are `1.5 -2 0.5`.

### 567. Circle record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y', 'radius']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y, radius = v
    return (x, y, radius)

run(improved)
```

**First three examples explained**

- **Row 1** The two center coordinates and radius stay in input order. The 3 output fields are `0 0 1`.
- **Row 2** The two center coordinates and radius stay in input order. The 3 output fields are `-1 3 2`.
- **Row 3** The two center coordinates and radius stay in input order. The 3 output fields are `1.5 -2 0.5`.

### 568. Circle record

**Method 1 · Direct**  
Work estimate O(1).

1. Walk the punctuation pattern one character at a time.
2. Replace each variable with the next formatted value.

```python
def direct(s):
    v = read(s)
    text = ""
    j = 0
    for c in "((x, y), r)":
        if "a" <= c <= "z":
            text += show(v[j])
            j += 1
        else:
            text += c
    return text

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the coordinates in input order.
2. Format all fields in a single expression, keeping the required spaces.

```python
def improved(s):
    x,y,r = read(s)
    return f"(({show(x)}, {show(y)}), {show(r)})"

run(improved)
```

**First three examples explained**

- **Row 1** The punctuation groups the 3 numeric fields in their original order. This gives `((0, 0), 1)`.
- **Row 2** The punctuation groups the 3 numeric fields in their original order. This gives `((-1, 3), 2)`.
- **Row 3** The punctuation groups the 3 numeric fields in their original order. This gives `((1.5, -2), 0.5)`.

### 569. Circumference

```math
C=2\pi r
```

**Method 1 · Direct**  
Work estimate O(1).

1. Extract the radius from the last field.
2. Evaluate the geometric expression with the indicated power or diameter.

```python
def direct(s):
    r = read(s)[-1]
    return PI*(r+r)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The center does not affect the measurement.
2. Group constant factors and multiply directly.

```python
def improved(s):
    r = read(s)[-1]
    return 2*PI*r

run(improved)
```

**First three examples explained**

- **Row 1** With radius 1, the factor multiplying π is 2.
- **Row 2** With radius 2, the factor multiplying π is 4.
- **Row 3** With radius 0.5, the factor multiplying π is 1.

### 570. Disk area

```math
A=\pi r^2
```

**Method 1 · Direct**  
Work estimate O(1).

1. Extract the radius from the last field.
2. Evaluate the geometric expression with the indicated power or diameter.

```python
def direct(s):
    r = read(s)[-1]
    return PI*multiply(r,2)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The center does not affect the measurement.
2. Group constant factors and multiply directly.

```python
def improved(s):
    r = read(s)[-1]
    return PI*r*r

run(improved)
```

**First three examples explained**

- **Row 1** With radius 1, the factor multiplying π is 1.
- **Row 2** With radius 2, the factor multiplying π is 4.
- **Row 3** With radius 0.5, the factor multiplying π is 1/4.

### 571. Two circle boundaries

**Method 1 · Direct**  
Work estimate O(1).

1. Compute center distance and compare it with the sum and absolute difference of radii.
2. Recheck tangencies exactly.

```python
def direct(s):
    line1,line2 = s.splitlines()
    a,b = read(line1),read(line2)
    r = a[-1]
    t = b[-1]
    d = dist2(a[:-1],b[:-1])
    return relation(d,r,t,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Handle coincident boundaries first.
2. Compare exact squares to distinguish separation, nesting, tangency and crossing.

```python
def improved(s):
    line1,line2 = s.splitlines()
    a,b = read(line1),read(line2)
    r = a[-1]
    t = b[-1]
    d = dist2(a[:-1],b[:-1])
    return relation(d,r,t,True)

run(improved)
```

**First three examples explained**

- **Row 1** The centers and radii agree.
- **Row 2** The center distance equals the difference in radii.
- **Row 3** The center distance is strictly between the difference and sum of the radii.

### 572. Interior point

**Method 1 · Direct**  
Work estimate O(1).

1. Measure the distance from the center.
2. Recheck near-boundary comparisons using the exact squares.

```python
def direct(s):
    line1,line2 = s.splitlines()
    a,b = read(line1),read(line2)
    r = a[-1]
    d = dist2(a[:-1],b)
    x = root(d)
    if mag(x-r) < 1e-8:
        return d < r*r
    return x < r

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Compute the squared distance.
2. Compare with the squared radius using strict inequality to exclude the boundary.

```python
def improved(s):
    line1,line2 = s.splitlines()
    a,b = read(line1),read(line2)
    r = a[-1]
    d = dist2(a[:-1],b)
    return d < r*r

run(improved)
```

**First three examples explained**

- **Row 1** The squared distance is 0, compared with squared radius 4.
- **Row 2** The squared distance is 4, compared with squared radius 4.
- **Row 3** The squared distance is 5, compared with squared radius 4.

### 573. Area covered by two disks

```math
A_{\rm union}=\pi(r^2+t^2)-A_{\rm overlap}
```

**Method 1 · Direct**  
Work estimate O(1).

1. Handle separation and containment first.
2. For crossing circles, subtract two circular segments, each equal to a sector minus its triangle.

```python
def direct(s):
    line1,line2 = s.splitlines()
    a,b = read(line1),read(line2)
    r = a[-1]
    t = b[-1]
    d = dist2(a[:-1],b[:-1])
    area = PI*(r*r+t*t)
    if d >= (r+t)**2:
        return area
    if d <= (r-t)**2:
        return PI*high(r,t)**2
    x = root(d)
    return area-segment(d,x,r,t,False)-segment(d,x,t,r,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Reuse the squared center distance.
2. Obtain the nonnegative sine of the half-angle from its cosine using a square root and subtract both segments.

```python
def improved(s):
    line1,line2 = s.splitlines()
    a,b = read(line1),read(line2)
    r = a[-1]
    t = b[-1]
    d = dist2(a[:-1],b[:-1])
    area = PI*(r*r+t*t)
    if d >= (r+t)**2:
        return area
    if d <= (r-t)**2:
        return PI*high(r,t)**2
    x = newton(d)
    return area-segment(d,x,r,t,True)-segment(d,x,t,r,True)

run(improved)
```

**First three examples explained**

- **Row 1** Two disjoint unit disks cover 2π.
- **Row 2** The smaller disk lies entirely inside the radius-three disk, giving 9π.
- **Row 3** The overlap of the unit disks is 2π/3 − √3/2.

### 574. Sphere record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y', 'z', 'radius']
    record = {}
    for j in span(0,3):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y, z, radius = v
    return (x, y, z, radius)

run(improved)
```

**First three examples explained**

- **Row 1** The three center coordinates and radius stay in input order. The 4 output fields are `0 0 0 1`.
- **Row 2** The three center coordinates and radius stay in input order. The 4 output fields are `-1 3 2 2`.
- **Row 3** The three center coordinates and radius stay in input order. The 4 output fields are `1.5 -2 0 0.5`.

### 575. Sphere record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x', 'y', 'z', 'radius']
    record = {}
    for j in span(0,3):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x, y, z, radius = v
    return (x, y, z, radius)

run(improved)
```

**First three examples explained**

- **Row 1** The three center coordinates and radius stay in input order. The 4 output fields are `0 0 0 1`.
- **Row 2** The three center coordinates and radius stay in input order. The 4 output fields are `-1 3 2 2`.
- **Row 3** The three center coordinates and radius stay in input order. The 4 output fields are `1.5 -2 0 0.5`.

### 576. Sphere record

**Method 1 · Direct**  
Work estimate O(1).

1. Walk the punctuation pattern one character at a time.
2. Replace each variable with the next formatted value.

```python
def direct(s):
    v = read(s)
    text = ""
    j = 0
    for c in "((x, y, z), r)":
        if "a" <= c <= "z":
            text += show(v[j])
            j += 1
        else:
            text += c
    return text

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the coordinates in input order.
2. Format all fields in a single expression, keeping the required spaces.

```python
def improved(s):
    x,y,z,r = read(s)
    return f"(({show(x)}, {show(y)}, {show(z)}), {show(r)})"

run(improved)
```

**First three examples explained**

- **Row 1** The punctuation groups the 4 numeric fields in their original order. This gives `((0, 0, 0), 1)`.
- **Row 2** The punctuation groups the 4 numeric fields in their original order. This gives `((-1, 3, 2), 2)`.
- **Row 3** The punctuation groups the 4 numeric fields in their original order. This gives `((1.5, -2, 0), 0.5)`.

### 577. Surface area

```math
A=4\pi r^2
```

**Method 1 · Direct**  
Work estimate O(1).

1. Extract the radius from the last field.
2. Evaluate the geometric expression with the indicated power or diameter.

```python
def direct(s):
    r = read(s)[-1]
    return 4*PI*multiply(r,2)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The center does not affect the measurement.
2. Group constant factors and multiply directly.

```python
def improved(s):
    r = read(s)[-1]
    return 4*PI*r*r

run(improved)
```

**First three examples explained**

- **Row 1** With radius 1, the factor multiplying π is 4.
- **Row 2** With radius 2, the factor multiplying π is 16.
- **Row 3** With radius 0.5, the factor multiplying π is 1.

### 578. Volume

```math
V=\frac43\pi r^3
```

**Method 1 · Direct**  
Work estimate O(1).

1. Extract the radius from the last field.
2. Evaluate the geometric expression with the indicated power or diameter.

```python
def direct(s):
    r = read(s)[-1]
    return 4*PI*multiply(r,3)/3

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The center does not affect the measurement.
2. Group constant factors and multiply directly.

```python
def improved(s):
    r = read(s)[-1]
    return (4*PI/3)*r*r*r

run(improved)
```

**First three examples explained**

- **Row 1** With radius 1, the factor multiplying π is 4/3.
- **Row 2** With radius 2, the factor multiplying π is 32/3.
- **Row 3** With radius 0.5, the factor multiplying π is 1/6.

### 579. Two sphere surfaces

**Method 1 · Direct**  
Work estimate O(1).

1. Compute center distance and compare it with the sum and absolute difference of radii.
2. Recheck tangencies exactly.

```python
def direct(s):
    line1,line2 = s.splitlines()
    a,b = read(line1),read(line2)
    r = a[-1]
    t = b[-1]
    d = dist2(a[:-1],b[:-1])
    return relation(d,r,t,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Handle coincident boundaries first.
2. Compare exact squares to distinguish separation, nesting, tangency and crossing.

```python
def improved(s):
    line1,line2 = s.splitlines()
    a,b = read(line1),read(line2)
    r = a[-1]
    t = b[-1]
    d = dist2(a[:-1],b[:-1])
    return relation(d,r,t,True)

run(improved)
```

**First three examples explained**

- **Row 1** The squared center distance is 9. The radii are 1 and 1.
- **Row 2** The squared center distance is 1. The radii are 3 and 1.
- **Row 3** The squared center distance is 9. The radii are 2 and 1.

### 580. Interior point

**Method 1 · Direct**  
Work estimate O(1).

1. Measure the distance from the center.
2. Recheck near-boundary comparisons using the exact squares.

```python
def direct(s):
    line1,line2 = s.splitlines()
    a,b = read(line1),read(line2)
    r = a[-1]
    d = dist2(a[:-1],b)
    x = root(d)
    if mag(x-r) < 1e-8:
        return d < r*r
    return x < r

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Compute the squared distance.
2. Compare with the squared radius using strict inequality to exclude the boundary.

```python
def improved(s):
    line1,line2 = s.splitlines()
    a,b = read(line1),read(line2)
    r = a[-1]
    d = dist2(a[:-1],b)
    return d < r*r

run(improved)
```

**First three examples explained**

- **Row 1** The squared distance is 0, compared with squared radius 4.
- **Row 2** The squared distance is 4, compared with squared radius 4.
- **Row 3** The squared distance is 5, compared with squared radius 4.

### 581. Triangle record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x1', 'y1', 'x2', 'y2', 'x3', 'y3']
    record = {}
    for j in span(0,5):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x1, y1, x2, y2, x3, y3 = v
    return (x1, y1, x2, y2, x3, y3)

run(improved)
```

**First three examples explained**

- **Row 1** The three coordinate pairs stay in input order. The 6 output fields are `0 0 3 0 0 4`.
- **Row 2** The three coordinate pairs stay in input order. The 6 output fields are `0 0 1 0 0 1`.
- **Row 3** The three coordinate pairs stay in input order. The 6 output fields are `-2 0 2 0 0 3`.

### 582. Triangle record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['x1', 'y1', 'x2', 'y2', 'x3', 'y3']
    record = {}
    for j in span(0,5):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    x1, y1, x2, y2, x3, y3 = v
    return (x1, y1, x2, y2, x3, y3)

run(improved)
```

**First three examples explained**

- **Row 1** The three coordinate pairs stay in input order. The 6 output fields are `0 0 3 0 0 4`.
- **Row 2** The three coordinate pairs stay in input order. The 6 output fields are `0 0 1 0 0 1`.
- **Row 3** The three coordinate pairs stay in input order. The 6 output fields are `-2 0 2 0 0 3`.

### 583. Triangle record

**Method 1 · Direct**  
Work estimate O(1).

1. Walk the punctuation pattern one character at a time.
2. Replace each variable with the next formatted value.

```python
def direct(s):
    v = read(s)
    text = ""
    j = 0
    for c in "((a, b), (c, d), (e, f))":
        if "a" <= c <= "z":
            text += show(v[j])
            j += 1
        else:
            text += c
    return text

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the coordinates in input order.
2. Format all fields in a single expression, keeping the required spaces.

```python
def improved(s):
    a,b,c,d,e,f = read(s)
    return f"(({show(a)}, {show(b)}), ({show(c)}, {show(d)}), ({show(e)}, {show(f)}))"

run(improved)
```

**First three examples explained**

- **Row 1** The punctuation groups the 6 numeric fields in their original order. This gives `((0, 0), (3, 0), (0, 4))`.
- **Row 2** The punctuation groups the 6 numeric fields in their original order. This gives `((0, 0), (1, 0), (0, 1))`.
- **Row 3** The punctuation groups the 6 numeric fields in their original order. This gives `((-2, 0), (2, 0), (0, 3))`.

### 584. Valid triangle

**Method 1 · Direct**  
Work estimate O(1).

1. Use the six products of the shoelace expression.
2. Test whether the result is nonzero.

```python
def direct(s):
    a,b,c = triangle_points(s)
    x,y = a
    u,v = b
    p,q = c
    d = x*v+u*q+p*y-y*u-v*p-q*x
    return d != 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Translate the first vertex to the origin.
2. Compute the signed double area with two products and compare with zero.

```python
def improved(s):
    a,b,c = triangle_points(s)
    return cross(a,b,c) != 0

run(improved)
```

**First three examples explained**

- **Row 1** Two vertices coincide.
- **Row 2** All three points lie on y = x.
- **Row 3** The first edge is vertical and the third point lies off it.

### 585. Triangle perimeter

**Method 1 · Direct**  
Work estimate O(1).

1. Compute the three distances by bisection.
2. Store and add the lengths.

```python
def direct(s):
    a,b,c = triangle_points(s)
    lengths = []
    for x,y in [(a,b),(b,c),(c,a)]:
        lengths.append(root(dist2(x,y)))
    ans = total(lengths)
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Use Newton iteration for each square root.
2. Accumulate distances directly.

```python
def improved(s):
    a,b,c = triangle_points(s)
    ans = 0
    for x,y in [(a,b),(b,c),(c,a)]:
        ans += newton(dist2(x,y))
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** The three squared distances are `9 25 16`. Their square roots sum to 12 after rounding.
- **Row 2** The three squared distances are `1 2 1`. Their square roots sum to 3.414214 after rounding.
- **Row 3** The three squared distances are `16 13 13`. Their square roots sum to 11.211103 after rounding.

### 586. Triangle area

```math
A=\frac12\lvert (x_2-x_1)(y_3-y_1)-(y_2-y_1)(x_3-x_1)\rvert
```

**Method 1 · Direct**  
Work estimate O(1).

1. Use the six products of the shoelace expression.
2. Take the absolute value and halve it.

```python
def direct(s):
    a,b,c = triangle_points(s)
    x,y = a
    u,v = b
    p,q = c
    d = x*v+u*q+p*y-y*u-v*p-q*x
    return mag(d)/2

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Translate the first vertex to the origin.
2. Compute the signed double area with two products and halve its magnitude.

```python
def improved(s):
    a,b,c = triangle_points(s)
    return mag(cross(a,b,c))/2

run(improved)
```

**First three examples explained**

- **Row 1** The absolute doubled area is 12, so the area is 6.
- **Row 2** The absolute doubled area is 1, so the area is 0.5.
- **Row 3** The absolute doubled area is 12, so the area is 6.

### 587. Triangle centroid

```math
G=\left(\frac{x_1+x_2+x_3}{3},\frac{y_1+y_2+y_3}{3}\right)
```

**Method 1 · Direct**  
Work estimate O(1).

1. Collect the coordinates by axis.
2. Average each list independently.

```python
def direct(s):
    a,b,c = triangle_points(s)
    x,y = [],[]
    for p in [a,b,c]:
        x.append(p[0])
        y.append(p[1])
    return [total(x)/3,total(y)/3]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Sum the three horizontal coordinates directly.
2. Do the same for vertical coordinates and divide both by three.

```python
def improved(s):
    a,b,c = triangle_points(s)
    return [(a[0]+b[0]+c[0])/3,(a[1]+b[1]+c[1])/3]

run(improved)
```

**First three examples explained**

- **Row 1** The sums by axis are `3 4`. Dividing each by three gives `1 1.333333`.
- **Row 2** The sums by axis are `1 1`. Dividing each by three gives `0.333333 0.333333`.
- **Row 3** The sums by axis are `0 3`. Dividing each by three gives `0 1`.

### 588. Triangle vertex with the greatest x-coordinate

**Method 1 · Direct**  
Work estimate O(1).

1. Find the extreme coordinate first.
2. Return the first vertex with that coordinate.

```python
def direct(s):
    a,b,c = triangle_points(s)
    v = [a,b,c]
    t = extreme([a[0],b[0],c[0]],True)
    for x in v:
        if x[0] == t:
            return x

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Start with the first vertex.
2. Update the candidate only on strict improvement to preserve tie order.

```python
def improved(s):
    a,b,c = triangle_points(s)
    best = a
    for x in [b,c]:
        if x[0] > best[0]:
            best = x
    return best

run(improved)
```

**First three examples explained**

- **Row 1** The compared coordinates are `0 3 3`. The first winning vertex is `3 0`.
- **Row 2** The compared coordinates are `0 1 0`. The first winning vertex is `1 0`.
- **Row 3** The compared coordinates are `-2 2 0`. The first winning vertex is `2 0`.

### 589. Triangle vertex with the least y-coordinate

**Method 1 · Direct**  
Work estimate O(1).

1. Find the extreme coordinate first.
2. Return the first vertex with that coordinate.

```python
def direct(s):
    a,b,c = triangle_points(s)
    v = [a,b,c]
    t = extreme([a[1],b[1],c[1]],False)
    for x in v:
        if x[1] == t:
            return x

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Start with the first vertex.
2. Update the candidate only on strict improvement to preserve tie order.

```python
def improved(s):
    a,b,c = triangle_points(s)
    best = a
    for x in [b,c]:
        if x[1] < best[1]:
            best = x
    return best

run(improved)
```

**First three examples explained**

- **Row 1** The compared coordinates are `0 0 4`. The first winning vertex is `0 0`.
- **Row 2** The compared coordinates are `0 0 1`. The first winning vertex is `0 0`.
- **Row 3** The compared coordinates are `0 0 3`. The first winning vertex is `-2 0`.

### 590. Distance to vertices

**Method 1 · Direct**  
Work estimate O(1).

1. Compute the three distances by bisection.
2. Store and add the lengths.

```python
def direct(s):
    u,v = s.splitlines()
    a,b,c = triangle_points(u)
    p = read(v)
    lengths = []
    for x,y in [(a,p),(b,p),(c,p)]:
        lengths.append(root(dist2(x,y)))
    ans = total(lengths)
    return ans

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Use Newton iteration for each square root.
2. Accumulate distances directly.

```python
def improved(s):
    u,v = s.splitlines()
    a,b,c = triangle_points(u)
    p = read(v)
    ans = 0
    for x,y in [(a,p),(b,p),(c,p)]:
        ans += newton(dist2(x,y))
    return ans

run(improved)
```

**First three examples explained**

- **Row 1** The three squared distances are `2 5 10`. Their square roots sum to 6.812559 after rounding.
- **Row 2** The three squared distances are `0 9 16`. Their square roots sum to 7 after rounding.
- **Row 3** The three squared distances are `25 16 9`. Their square roots sum to 12 after rounding.

### 591. Point in a triangle

**Method 1 · Direct**  
Work estimate O(1).

1. Sum the three unsigned double areas formed with P.
2. Equality with the whole triangle includes the boundary.

```python
def direct(s):
    u,v = s.splitlines()
    a,b,c = triangle_points(u)
    p = read(v)
    return mag(cross(a,b,p))+mag(cross(b,c,p))+mag(cross(c,a,p)) == mag(cross(a,b,c))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Check the orientation of P relative to each directed edge.
2. Allow zeros and require the other signs to agree.

```python
def improved(s):
    u,v = s.splitlines()
    a,b,c = triangle_points(u)
    p = read(v)
    x,y,z = cross(a,b,p),cross(b,c,p),cross(c,a,p)
    return (x >= 0 and y >= 0 and z >= 0) or (x <= 0 and y <= 0 and z <= 0)

run(improved)
```

**First three examples explained**

- **Row 1** The point (1, 1) is strictly inside the triangle.
- **Row 2** The vertex (0, 0) belongs to the closed triangle.
- **Row 3** The point (3, 4) lies beyond the sloping side.

### 592. Triangle by coordinates

**Method 1 · Direct**  
Work estimate O(1).

1. Sort squared lengths and compare for equality.
2. Use the two smaller squares to check the right-angle condition.

```python
def direct(s):
    a,b,c = triangle_points(s)
    x,y,z = dist2(a,b),dist2(b,c),dist2(c,a)
    x,y,z = insertion([x,y,z])
    return by_squares(x,y,z)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Move only the longest squared side to the last position.
2. Check equality and the Pythagorean condition before choosing a label.

```python
def improved(s):
    a,b,c = triangle_points(s)
    x,y,z = dist2(a,b),dist2(b,c),dist2(c,a)
    if x > z:
        x,z = z,x
    if y > z:
        y,z = z,y
    return by_squares(x,y,z)

run(improved)
```

**First three examples explained**

- **Row 1** The squared side lengths are 9, 16 and 25.
- **Row 2** The equal legs have squared length 1 and the hypotenuse has squared length 2.
- **Row 3** Two equal sides have squared length 13 and the base has squared length 16.

## Unit 09. Calendar and structured records

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [593](#593-date-record) · [612](#612-player-details).

### 593. Date record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['day', 'month', 'year']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    day, month, year = v
    return (day, month, year)

run(improved)
```

**First three examples explained**

- **Row 1** The day, month and year stay in input order. The 3 output fields are `1 1 1`.
- **Row 2** The day, month and year stay in input order. The 3 output fields are `29 2 2000`.
- **Row 3** The day, month and year stay in input order. The 3 output fields are `31 12 9999`.

### 594. Date record

**Method 1 · Direct**  
Work estimate O(1).

1. Pair each value with its field name.
2. Retrieve the fields in the original order.

```python
def direct(s):
    v = read(s)
    keys = ['day', 'month', 'year']
    record = {}
    for j in span(0,2):
        record[keys[j]] = v[j]
    return collect(record[k] for k in keys)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Unpack the fixed fields directly.
2. Keep their order in a tuple and avoid the dictionary.

```python
def improved(s):
    v = read(s)
    day, month, year = v
    return (day, month, year)

run(improved)
```

**First three examples explained**

- **Row 1** The day, month and year stay in input order. The 3 output fields are `1 1 1`.
- **Row 2** The day, month and year stay in input order. The 3 output fields are `29 2 2000`.
- **Row 3** The day, month and year stay in input order. The 3 output fields are `31 12 9999`.

### 595. Format a date

**Method 1 · Direct**  
Work estimate O(1).

1. Convert each field to text.
2. Prepend zeros until the widths match and join with slashes.

```python
def direct(s):
    d,m,y = read(s)
    def pad(x,n):
        v = show(x)
        while size(v) < n:
            v = "0"+v
        return v
    return pad(d,2)+"/"+pad(m,2)+"/"+pad(y,4)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Fix the width of each field in the output template.
2. Write the three fields together.

```python
def improved(s):
    d,m,y = read(s)
    return f"{d:02}/{m:02}/{y:04}"

run(improved)
```

**First three examples explained**

- **Row 1** Day and month have width two and year has width four. This gives `01/01/0001`.
- **Row 2** Day and month have width two and year has width four. This gives `29/02/2000`.
- **Row 3** Day and month have width two and year has width four. This gives `31/12/9999`.

### 596. Leap year

**Method 1 · Direct**  
Work estimate O(1).

1. Find how many days precede this year and the next.
2. A difference of 366 identifies a leap year.

```python
def direct(s):
    y = number(s)
    return before_year(y+1)-before_year(y) == 366

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Test multiples of 400 first.
2. Otherwise require a multiple of four outside the century years.

```python
def improved(s):
    y = number(s)
    return leap(y)

run(improved)
```

**First three examples explained**

- **Row 1** 2023 is not divisible by 4.
- **Row 2** 1900 is a century year outside the 400-year exception.
- **Row 3** 2000 is divisible by 400 and is a leap year.

### 597. Day of year

**Method 1 · Direct**  
Work estimate days.

1. Start with January 1 as day one.
2. Count single days up to the requested date.

```python
def direct(s):
    d,m,y = read(s)
    x,t,count = 1,1,1
    while x != d or t != m:
        x,t,y = move_day(x,t,y,1)
        count += 1
    return count

run(direct)
```

**Method 2 · Improved**  
Work estimate months.

1. Add full months before the requested one.
2. Include only the given day count of the last month.

```python
def improved(s):
    d,m,y = read(s)
    return day_in_year(d,m,y)

run(improved)
```

**First three examples explained**

- **Row 1** January 1 counts as day 1.
- **Row 2** 31 + 29 = 60.
- **Row 3** The leap year has 366 days.

### 598. Absolute day number

**Method 1 · Direct**  
Work estimate O(y).

1. Count each earlier year and its possible leap day.
2. Add the day within the last year.

```python
def direct(s):
    v = read(s)
    return serial_slow(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Count leap years by multiples of 4, 100 and 400.
2. Add the current year’s day number.

```python
def improved(s):
    v = read(s)
    return serial(v)

run(improved)
```

**First three examples explained**

- **Row 1** There are 0 complete days before this date, giving day 1.
- **Row 2** There are 730178 complete days before this date, giving day 730179.
- **Row 3** There are 3652058 complete days before this date, giving day 3652059.

### 599. Date within a year

**Method 1 · Direct**  
Work estimate O(k).

1. Start on January 1.
2. Advance k − 1 times.

```python
def direct(s):
    y,k = read(s)
    d,m = 1,1
    for j in span(2,k):
        d,m,y = move_day(d,m,y,1)
    return [d,m,y]

run(direct)
```

**Method 2 · Improved**  
Work estimate months.

1. Subtract whole months while k exceeds their length.
2. Use the remainder as the day of the month.

```python
def improved(s):
    y,k = read(s)
    return calendar_day(y,k)

run(improved)
```

**First three examples explained**

- **Row 1** Day 1 starts the year.
- **Row 2** In 2024, day 60 is February 29.
- **Row 3** Day 366 ends the leap year 2000.

### 600. Date from absolute day number

**Method 1 · Direct**  
Work estimate O(y).

1. Test successive year boundaries until the target lies within a year.
2. Subtract the earlier days.

```python
def direct(s):
    n = number(s)
    return from_day(n,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(y + 1)).

1. Binary-search for the last year starting by day n.
2. Subtract previous years and then whole months.

```python
def improved(s):
    n = number(s)
    return from_day(n,True)

run(improved)
```

**First three examples explained**

- **Row 1** The count starts at 1.
- **Row 2** Day 366 begins year 2 because year 1 has 365 days.
- **Row 3** Day 3652059 ends year 9999.

### 601. Next day

**Method 1 · Direct**  
Work estimate O(log(y + 1)).

1. Convert to an absolute day.
2. Shift by one and locate the year again.

```python
def direct(s):
    v = read(s)
    return from_day(serial(v)+(1),True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Change the day directly.
2. Carry across the month and year only when a boundary is crossed.

```python
def improved(s):
    v = read(s)
    return move_day(v[0],v[1],v[2],1)

run(improved)
```

**First three examples explained**

- **Row 1** February 29 follows February 28 in 2024.
- **Row 2** 1900 has no leap day, so March begins immediately.
- **Row 3** The last day of a year is followed by January 1.

### 602. Previous day

**Method 1 · Direct**  
Work estimate O(log(y + 1)).

1. Convert to an absolute day.
2. Shift by one and locate the year again.

```python
def direct(s):
    v = read(s)
    return from_day(serial(v)+(-1),True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Change the day directly.
2. Carry across the month and year only when a boundary is crossed.

```python
def improved(s):
    v = read(s)
    return move_day(v[0],v[1],v[2],-1)

run(improved)
```

**First three examples explained**

- **Row 1** February 2024 ends on the 29th.
- **Row 2** February 2023 ends on the 28th.
- **Row 3** The previous date is December 31 of the previous year.

### 603. Offset after a date

**Method 1 · Direct**  
Work estimate O(k).

1. Advance one calendar day per iteration in the requested direction.
2. Stop after k steps.

```python
def direct(s):
    d,m,y,k = read(s)
    for j in span(1,k):
        d,m,y = move_day(d,m,y,1)
    return [d,m,y]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(y + 1)).

1. Shift the absolute day by k.
2. Locate the year by binary search and recover the month and day.

```python
def improved(s):
    d,m,y,k = read(s)
    return from_day(serial([d,m,y])+(1)*k,True)

run(improved)
```

**First three examples explained**

- **Row 1** Absolute day 738886 + 0 gives day 738886, corresponding to `1 1 2024`.
- **Row 2** Absolute day 738944 + 2 gives day 738946, corresponding to `1 3 2024`.
- **Row 3** Absolute day 738885 + 1 gives day 738886, corresponding to `1 1 2024`.

### 604. Offset before a date

**Method 1 · Direct**  
Work estimate O(k).

1. Advance one calendar day per iteration in the requested direction.
2. Stop after k steps.

```python
def direct(s):
    d,m,y,k = read(s)
    for j in span(1,k):
        d,m,y = move_day(d,m,y,-1)
    return [d,m,y]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(y + 1)).

1. Shift the absolute day by k.
2. Locate the year by binary search and recover the month and day.

```python
def improved(s):
    d,m,y,k = read(s)
    return from_day(serial([d,m,y])+(-1)*k,True)

run(improved)
```

**First three examples explained**

- **Row 1** Absolute day 738886 − 0 gives day 738886, corresponding to `1 1 2024`.
- **Row 2** Absolute day 738946 − 2 gives day 738944, corresponding to `28 2 2024`.
- **Row 3** Absolute day 738886 − 1 gives day 738885, corresponding to `31 12 2023`.

### 605. Elapsed days

**Method 1 · Direct**  
Work estimate O(y).

1. Count days from year one for each date.
2. Take the absolute difference.

```python
def direct(s):
    v = read(s)
    a,b = v[:3],v[3:]
    return mag(serial_slow(a)-serial_slow(b))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Count completed leap years by division.
2. Subtract the two day numbers and remove the sign.

```python
def improved(s):
    v = read(s)
    a,b = v[:3],v[3:]
    return mag(serial(a)-serial(b))

run(improved)
```

**First three examples explained**

- **Row 1** The same date has zero elapsed days.
- **Row 2** February 29 lies between the two dates, giving two elapsed days.
- **Row 3** The dates straddle midnight on New Year’s Eve, one day apart.

### 606. Compare dates

**Method 1 · Direct**  
Work estimate O(y).

1. Count days from year one for each date.
2. Check the sign of the difference.

```python
def direct(s):
    v = read(s)
    a,b = v[:3],v[3:]
    return sign(serial_slow(a)-serial_slow(b))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Compare years, then months, then days.
2. Return the first nonzero comparison.

```python
def improved(s):
    v = read(s)
    a,b = v[:3],v[3:]
    for j in [2,1,0]:
        if a[j] != b[j]:
            return sign(a[j]-b[j])
    return 0

run(improved)
```

**First three examples explained**

- **Row 1** The dates coincide.
- **Row 2** February 28 comes before March 1 in the same year.
- **Row 3** January 1, 2025 follows December 31, 2024.

### D01. Day of the week

**Method 1 · Direct**  
Work estimate O(y).

1. Count completed years individually.
2. Offset from Monday and reduce by the seven-day cycle.

```python
def direct(s):
    v = read(s)
    names = ["MON","TUE","WED","THU","FRI","SAT","SUN"]
    return names[(serial_slow(v)-1)%7]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Count elapsed leap days arithmetically.
2. Use the remainder of the zero-based day number as the weekday index.

```python
def improved(s):
    v = read(s)
    names = ["MON","TUE","WED","THU","FRI","SAT","SUN"]
    return names[(serial(v)-1)%7]

run(improved)
```

**First three examples explained**

- **Row 1** The zero-based day count leaves remainder 0 after division by 7. Counting from Monday gives `MON`.
- **Row 2** The zero-based day count leaves remainder 1 after division by 7. Counting from Monday gives `TUE`.
- **Row 3** The zero-based day count leaves remainder 4 after division by 7. Counting from Monday gives `FRI`.

### 607. Province details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return record(s,"NTN","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return record(s,"NTN","",True)

run(improved)
```

**First three examples explained**

- **Row 1** This record has 3 fields. The first is `1` and the last is `0.01`.
- **Row 2** This record has 3 fields. The first is `48` and the last is `1285.4`.
- **Row 3** This record has 3 fields. The first is `32767` and the last is `10000000`.

### 608. Milk carton details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return record(s,"TND","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return record(s,"TND","",True)

run(improved)
```

**First three examples explained**

- **Row 1** This record has 3 fields. The first is `A` and the last is `1 1 1`.
- **Row 2** This record has 3 fields. The first is `Blue Milk` and the last is `29 2 2024`.
- **Row 3** This record has 3 fields. The first is `Farm` and the last is `31 12 9999`.

### 609. Movie ticket details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return record(s,"TNHD","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return record(s,"TNHD","",True)

run(improved)
```

**First three examples explained**

- **Row 1** This record has 4 fields. The first is `Sky` and the last is `1 1 2024`.
- **Row 2** This record has 4 fields. The first is `Blue Sea` and the last is `29 2 2024`.
- **Row 3** This record has 4 fields. The first is `Moon` and the last is `31 12 2026`.

### 610. Stock item details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return record(s,"TNN","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return record(s,"TNN","",True)

run(improved)
```

**First three examples explained**

- **Row 1** This record has 3 fields. The first is `Tea` and the last is `4`.
- **Row 2** This record has 3 fields. The first is `Hot Tea` and the last is `0`.
- **Row 3** This record has 3 fields. The first is `Rice` and the last is `200`.

### 611. Flight details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return record(s,"TDHTT","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return record(s,"TDHTT","",True)

run(improved)
```

**First three examples explained**

- **Row 1** This record has 5 fields. The first is `A` and the last is `Hanoi`.
- **Row 2** This record has 5 fields. The first is `VN123` and the last is `Da Nang`.
- **Row 3** This record has 5 fields. The first is `Q9` and the last is `Hue`.

### 612. Player details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return record(s,"TTD","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return record(s,"TTD","",True)

run(improved)
```

**First three examples explained**

- **Row 1** This record has 3 fields. The first is `A` and the last is `1 1 2001`.
- **Row 2** This record has 3 fields. The first is `P10` and the last is `29 2 2000`.
- **Row 3** This record has 3 fields. The first is `ABCDE12345` and the last is `31 12 1999`.

### 613. Team roster

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return roster(s,"TTD","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return roster(s,"TTD","",True)

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero. Only the header is printed.
- **Row 2** The header requires 1 detail line. The roster stays in the same order.
- **Row 3** The header requires 2 detail lines. The roster stays in the same order.

### 614. Employee details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return record(s,"TTN","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return record(s,"TTN","",True)

run(improved)
```

**First three examples explained**

- **Row 1** This record has 3 fields. The first is `A` and the last is `0`.
- **Row 2** This record has 3 fields. The first is `E07` and the last is `1234.5`.
- **Row 3** This record has 3 fields. The first is `A1234` and the last is `1000000000`.

### 615. Applicant details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Add the three marks.

```python
def direct(s):
    return record(s,"TTNNN","sum",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Add the three marks.
3. Format each record once.

```python
def improved(s):
    return record(s,"TTNNN","sum",True)

run(improved)
```

**First three examples explained**

- **Row 1** The total is 0 + 0 + 0 = 0.
- **Row 2** The total is 7.5 + 8 + 9 = 24.5.
- **Row 3** The total is 10 + 10 + 10 = 30.

### 616. Thesis details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return record(s,"TTTTN","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return record(s,"TTTTN","",True)

run(improved)
```

**First three examples explained**

- **Row 1** This record has 5 fields. The first is `A` and the last is `1`.
- **Row 2** This record has 5 fields. The first is `LV012` and the last is `2026`.
- **Row 3** This record has 5 fields. The first is `ABCDEFGHIJ` and the last is `9999`.

### 617. Student details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Divide the two marks’ sum by two.

```python
def direct(s):
    return record(s,"TNN","mean",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Divide the two marks’ sum by two.
3. Format each record once.

```python
def improved(s):
    return record(s,"TNN","mean",True)

run(improved)
```

**First three examples explained**

- **Row 1** The mean is (0 + 0)/2 = 0.
- **Row 2** The mean is (8 + 9)/2 = 8.5.
- **Row 3** The mean is (10 + 10)/2 = 10.

### 618. Class roster

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Append the mean to each student line.

```python
def direct(s):
    return roster(s,"TNN","mean",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Append the mean to each student line.
3. Format each record once.

```python
def improved(s):
    return roster(s,"TNN","mean",True)

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero. Only the header is printed.
- **Row 2** The header requires 1 detail line. The first mean is 7.5.
- **Row 3** The header requires 2 detail lines. The first mean is 0.

### 619. Savings account details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return record(s,"TTTNDN","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return record(s,"TTTNDN","",True)

run(improved)
```

**First three examples explained**

- **Row 1** This record has 6 fields. The first is `A` and the last is `0`.
- **Row 2** This record has 6 fields. The first is `ST123` and the last is `22.5`.
- **Row 3** This record has 6 fields. The first is `Z` and the last is `1000000000000`.

### 620. Agency details

**Method 1 · Direct**  
Work estimate O(L).

1. Separate the fields and parse each by its type.
2. Store a second copy of the typed fields.
3. Write all fields in order.

```python
def direct(s):
    return record(s,"TTNDTT","",False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Reuse the parsed line storage for the typed fields.
2. Write all fields in order.
3. Format each record once.

```python
def improved(s):
    return record(s,"TTNDTT","",True)

run(improved)
```

**First three examples explained**

- **Row 1** This record has 6 fields. The first is `A` and the last is `a@x.co`.
- **Row 2** This record has 6 fields. The first is `DL2` and the last is `a+b@x.vn`.
- **Row 3** This record has 6 fields. The first is `Q1234` and the last is `y@x.vn`.

## Unit 10. Recursion, trees and search

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [702](#702-first-integers) · [722](#722-sum-all-entries) · [742](#742-even-powers) · [762](#762-recursive-odd-digits-only).

### 702. First integers

**Method 1 · Direct**  
Work estimate O(n).

1. Return zero before the first index.
2. Add one term to the answer for the smaller endpoint.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (k)
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves until only one term remains.
2. Add the partial sums on return, reducing stack depth from linear to logarithmic.

```python
def improved(s):
    n = number(s)
    def term(k):
        return k
    return pair_sum(1,n,term)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 2 = 3.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 703. Recursive factorial

**Method 1 · Direct**  
Work estimate O(n).

1. Use one for zero factorial.
2. Multiply by the next integer as recursion returns.

```python
def direct(s):
    n = number(s)
    def f(k):
        if k == 0:
            return 1
        return k*f(k-1)
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the factors at the midpoint.
2. Multiply the two partial products, using only logarithmic call depth.

```python
def improved(s):
    n = number(s)
    def block(i,j):
        if i > j:
            return 1
        if i == j:
            return i
        mid = (i+j)//2
        return block(i,mid)*block(mid+1,j)
    return block(1,n)

run(improved)
```

**First three examples explained**

- **Row 1** The empty product is one.
- **Row 2** The only factor is 1.
- **Row 3** The product from 1 through 20 has 19 decimal digits.

### 704. Sum even entries

**Method 1 · Direct**  
Work estimate O(n).

1. Define one position’s contribution.
2. Add it to the result for the preceding positions, using zero for an empty prefix.

```python
def direct(s):
    a,n = array(s)
    def term(j):
        return a[j] if is_even(a[j]) else 0
    def f(k):
        if not k:
            return 0
        return f(k-1)+term(k-1)
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Break the index interval in half.
2. Add the two recursive results with logarithmic stack depth.

```python
def improved(s):
    a,n = array(s)
    def term(j):
        return a[j] if is_even(a[j]) else 0
    return pair_sum(0,n-1,term)

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** The selected values are -2, 0, 4, giving a total of 2.
- **Row 3** The selected values are 8, 6, 4, giving a total of 18.

### 705. Count positive entries

**Method 1 · Direct**  
Work estimate O(n).

1. Define one position’s contribution.
2. Add it to the result for the preceding positions, using zero for an empty prefix.

```python
def direct(s):
    a,n = array(s)
    def term(j):
        return 1 if a[j] > 0 else 0
    def f(k):
        if not k:
            return 0
        return f(k-1)+term(k-1)
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Break the index interval in half.
2. Add the two recursive results with logarithmic stack depth.

```python
def improved(s):
    a,n = array(s)
    def term(j):
        return 1 if a[j] > 0 else 0
    return pair_sum(0,n-1,term)

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** Positions 1, 4, 5 qualify with values 2.5, 2.5, 1, respectively.

### 706. Recursive cube root

**Method 1 · Direct**  
Work estimate fixed precision.

1. Work on the magnitude between zero and one hundred.
2. Halve the interval sixty times and restore the sign.

```python
def direct(s):
    x = number(s)
    a = mag(x)
    if x == 0:
        return 0
    def find(l,r,k):
        t = (l+r)/2
        if k == 0:
            return t
        if t*t*t < a:
            return find(t,r,k-1)
        return find(l,t,k-1)
    return sign(x)*find(0,100,60)

run(direct)
```

**Method 2 · Improved**  
Work estimate fixed precision.

1. Handle zero first.
2. Use the Newton update for a cube root until the change is small and then restore the sign.

```python
def improved(s):
    x = number(s)
    a = mag(x)
    if x == 0:
        return 0
    def find(t):
        y = (2*t+a/(t*t))/3
        if mag(t-y) < 1e-12:
            return y
        return find(y)
    return sign(x)*find(100.0)

run(improved)
```

**First three examples explained**

- **Row 1** The displayed value -2 cubed approximates -8 to the displayed precision.
- **Row 2** The displayed value 0 cubed approximates 0 to the displayed precision.
- **Row 3** The displayed value 0.493242 cubed approximates 0.12 to the displayed precision.

### 707. Fibonacci number

```math
F_{2k}=F_k(2F_{k+1}-F_k),\qquad F_{2k+1}=F_k^2+F_{k+1}^2
```

**Method 1 · Direct**  
Work estimate O(n).

1. Store the two base cases.
2. Add the preceding two terms and save each new result for reuse.

```python
def direct(s):
    n = number(s)
    known = {0:0,1:1}
    def f(j):
        if j not in known:
            known[j] = f(j-1)+f(j-2)
        return known[j]
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(n + 1)).

1. Find the consecutive pair at half the index.
2. Apply the doubling identities in `fib_pair` and select the pair for even or odd n.

```python
def improved(s):
    n = number(s)
    return fib_pair(n)[0]

run(improved)
```

**First three examples explained**

- **Row 1** The zeroth term is defined as 0.
- **Row 2** The next term is defined as 1.
- **Row 3** The two preceding terms are 317811 and 514229, totaling 832040.

### 708. Doubly linked integers

**Method 1 · Direct**  
Work estimate O(n).

1. Build forward links first.
2. Walk again to set previous pointers, then traverse from both ends.

```python
def direct(s):
    v,n = array(s)
    head,tail = link(v)
    prev = None
    node = head
    while node:
        node.prev = prev
        prev,node = node,node.next
    out = []
    while tail:
        out.append(tail.value)
        tail = tail.prev
    return rows([collect(walk(head)),out])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Set both pointers when appending a node.
2. Keep the head and tail for the two output walks.

```python
def improved(s):
    v,n = array(s)
    head,tail = link(v,True)
    out = []
    while tail:
        out.append(tail.value)
        tail = tail.prev
    return rows([collect(walk(head)),out])

run(improved)
```

**First three examples explained**

- **Row 1** No node or entry can be printed, so the empty sequence marker applies.
- **Row 2** The output traversal visits 1 entry. The backward traversal starts at the original tail.
- **Row 3** The output traversal visits 3 entries. It begins at 4 and ends at -1. The backward traversal starts at the original tail.

### 709. Integer binary tree

**Method 1 · Direct**  
Work estimate O(n²).

1. Read each root before its two subtrees.
2. Concatenate the left traversal, root and right traversal at each node.

```python
def direct(s):
    v = s.split()
    def build(j):
        if v[j] == ".":
            return None,j+1
        a,k = build(j+1)
        b,k = build(k)
        return (number(v[j]),a,b),k
    tree,k = build(0)
    def inorder(t):
        if not t:
            return []
        return inorder(t[1])+[t[0]]+inorder(t[2])
    return inorder(tree)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Parse the same preorder with a moving index.
2. Append each visited node once to a shared output during inorder traversal.

```python
def improved(s):
    v = s.split()
    def build(j):
        if v[j] == ".":
            return None,j+1
        a,k = build(j+1)
        b,k = build(k)
        return (number(v[j]),a,b),k
    tree,k = build(0)
    out = []
    def visit(t):
        if t:
            visit(t[1])
            out.append(t[0])
            visit(t[2])
    visit(tree)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** A dot represents an empty tree.
- **Row 2** Both children of 5 are absent.
- **Row 3** The left subtree outputs 2, 3 before the root 4 and the final 7.

### 710. Factorial denominators

**Method 1 · Direct**  
Work estimate O(n²).

1. Compute the prefix recursively.
2. Rebuild the next term from its defining factors each time.

```python
def direct(s):
    x, n = read(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (multiply(x, k)/fact(k))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Return both the last term and its sum.
2. Update the last term with the new factors and add it exactly once.

```python
def improved(s):
    x, n = read(s)
    def visit(k):
        if k == 0:
            return 1, 0
        v,ans = visit(k-1)
        v = v*x/k
        return v,ans+v
    return visit(n)[1]

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** -2 + 2 − 4/3 + 2/3 ≈ -0.666667.

### 711. Leaves in a fraction tree

**Method 1 · Direct**  
Work estimate O(n²).

1. Insert different fractions in their input order.
2. Concatenate the leaf values from the two children and count them.

```python
def direct(s):
    def insert(t,x):
        if not t:
            return [x,None,None]
        if x != t[0]:
            j = 1 if x < t[0] else 2
            t[j] = insert(t[j],x)
        return t
    tree = None
    for line in s.splitlines()[1:]:
        p,q = read(line)
        tree = insert(tree,Q(p,q))
    def leaves(t):
        if not t:
            return []
        if not t[1] and not t[2]:
            return [t[0]]
        return leaves(t[1])+leaves(t[2])
    return size(leaves(tree))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n²).

1. Preserve the insertion order.
2. Return one at a leaf and zero at a missing child, adding the counts directly.
3. Insertion may still be quadratic.

```python
def improved(s):
    def insert(t,x):
        if not t:
            return [x,None,None]
        if x != t[0]:
            j = 1 if x < t[0] else 2
            t[j] = insert(t[j],x)
        return t
    tree = None
    for line in s.splitlines()[1:]:
        p,q = read(line)
        tree = insert(tree,Q(p,q))
    def leaves(t):
        if not t:
            return 0
        if not t[1] and not t[2]:
            return 1
        return leaves(t[1])+leaves(t[2])
    return leaves(tree)

run(improved)
```

**First three examples explained**

- **Row 1** An empty tree has no leaves.
- **Row 2** 1/2 and 2/4 are equal, so only the root remains.
- **Row 3** The keys 0 and 3/4 become the two leaves of the root 1/2.

### 712. Coupled sequences

**Method 1 · Direct**  
Work estimate O(n).

1. Start from the given pair.
2. Compute both new values from the same previous pair.

```python
def direct(s):
    n = number(s)
    def pair(k):
        if k == 0:
            return [1,0]
        x,y = pair(k-1)
        return [x+y,3*x+2*y]
    return pair(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(n + 1)).

1. Write the update as a two-by-two matrix.
2. Recursively square its half power and take the first column because the initial vector is (1, 0).

```python
def improved(s):
    n = number(s)
    a,b,c,d = power2([1,1,3,2],n)
    return [a,c]

run(improved)
```

**First three examples explained**

- **Row 1** The starting pair is (1, 0).
- **Row 2** Using both initial values gives (1, 3).
- **Row 3** The sequence of pairs passes through (4, 9) and (13, 30).

### 713. Squared weights

```math
X_k=k^2\sum_{i=0}^{k-1}X_i-2k\sum_{i=0}^{k-1}iX_i+\sum_{i=0}^{k-1}i^2X_i
```

**Method 1 · Direct**  
Work estimate O(n²).

1. Build all previous terms once.
2. For term k revisit every smaller index and multiply by its squared distance.

```python
def direct(s):
    n = number(s)
    a = [1]
    def fill(k):
        if not k:
            return
        fill(k-1)
        v = 0
        for j in span(0,k-1):
            v += (k-j)**2*a[j]
        a.append(v)
    fill(n)
    return a[n]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Expand the squared difference.
2. Maintain the three sums of Xᵢ, iXᵢ and i²Xᵢ, updating all three after each new term.

```python
def improved(s):
    n = number(s)
    def prefix(k):
        if k == 0:
            return 1,1,0,0
        x,a,b,c = prefix(k-1)
        x = k*k*a-2*k*b+c
        return x,a+x,b+k*x,c+k*k*x
    return prefix(n)[0]

run(improved)
```

**First three examples explained**

- **Row 1** The initial term is one.
- **Row 2** The first weight is 1², giving 1.
- **Row 3** The previous terms 1, 1, 5 and 18 give 16 + 9 + 20 + 18 = 63.

### 714. Tower of Hanoi

```math
M_0=0,\quad M_n=2M_{n-1}+1=2^n-1
```

**Method 1 · Direct**  
Work estimate O(n·2ⁿ).

1. Transfer the smaller stack to the spare peg.
2. Move the largest disk and return the smaller stack onto it, joining three move lists.

```python
def direct(s):
    n = number(s)
    def moves(k,a,b,c):
        if not k:
            return []
        return moves(k-1,a,c,b)+[[a,c]]+moves(k-1,b,a,c)
    return rows(moves(n,1,2,3))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(2ⁿ).

1. Use the same two recursive transfers.
2. Append each move once to one shared list, avoiding repeated concatenation.

```python
def improved(s):
    n = number(s)
    out = []
    def move(k,a,b,c):
        if k:
            move(k-1,a,c,b)
            out.append([a,c])
            move(k-1,b,a,c)
    move(n,1,2,3)
    return rows(out)

run(improved)
```

**First three examples explained**

- **Row 1** One move places the only disk on peg 3.
- **Row 2** Two moves of the smaller disk surround one move of the larger disk.
- **Row 3** Two three-move transfers and one move of the largest disk give seven moves.

### 715. All permutations

**Method 1 · Direct**  
Work estimate O(n·n!).

1. Sort and choose a remaining value from left to right.
2. Skip equal choices and copy the unused entries into the next call.

```python
def direct(s):
    v = read(s)
    n = v[0]
    a = v[1:] or collect(span(1,n))
    a = merge_sort(a)
    out = []
    def visit(v,prefix):
        if not v:
            out.append(prefix)
            return
        for j in span(0,size(v)-1):
            if j == 0 or v[j] != v[j-1]:
                visit(v[:j]+v[j+1:],prefix+[v[j]])
    visit(a,[])
    return rows(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n·n!).

1. Count each distinct value in sorted order.
2. Decrease its count when choosing it and restore the count after recursion.
3. Copy only complete permutations.

```python
def improved(s):
    v = read(s)
    n = v[0]
    a = v[1:] or collect(span(1,n))
    a = merge_sort(a)
    out = []
    f = frequencies(a)
    keys = collect(f)
    prefix = [0]*n
    def visit(j):
        if j == n:
            out.append(prefix[:])
            return
        for x in keys:
            if f[x] > 0:
                prefix[j] = x
                f[x] -= 1
                visit(j+1)
                f[x] += 1
    visit(0)
    return rows(out)

run(improved)
```

**First three examples explained**

- **Row 1** There is only one distinct arrangement.
- **Row 2** There are 2 arrangements, starting at `1 2` and ending at `2 1`.
- **Row 3** There are 6 arrangements, starting at `1 2 3` and ending at `3 2 1`.

### 716. Eight queens

**Method 1 · Direct**  
Work estimate fixed board.

1. Place rows in order, trying columns from left to right.
2. Compare each candidate with all earlier queens and return the first valid arrangement.

```python
def direct(s):
    v = read(s)
    c = v[0]
    r = v[1] if size(v) > 1 else 1
    a = [0]*8
    def place(i):
        if i == 8:
            return True
        for x in span(1,8):
            if i+1 == r and x != c:
                continue
            ok = True
            for j in span(0,i-1):
                if x == a[j] or mag(x-a[j]) == i-j:
                    ok = False
                    break
            if ok:
                a[i] = x
                if place(i+1):
                    return True
        return False
    return a if place(0) else "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate fixed board.

1. Mark occupied columns and both diagonal indices.
2. Test those three flags directly and clear them on backtracking.
3. Keep the same column order.

```python
def improved(s):
    v = read(s)
    c = v[0]
    r = v[1] if size(v) > 1 else 1
    a = [0]*8
    cols,up,down = [False]*9,[False]*16,[False]*16
    def place(i):
        if i == 8:
            return True
        for x in span(1,8):
            if i+1 == r and x != c:
                continue
            p,q = i+x,i-x+8
            if not cols[x] and not up[p] and not down[q]:
                a[i] = x
                cols[x] = up[p] = down[q] = True
                if place(i+1):
                    return True
                cols[x] = up[p] = down[q] = False
        return False
    return a if place(0) else "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** The first queen is in column 1. The smallest valid continuation begins with columns 5, 8, 6.
- **Row 2** The first queen is in column 4. The smallest valid continuation begins with columns 1, 5, 8.
- **Row 3** The first queen is in column 8. The smallest valid continuation begins with columns 2, 4, 1.

### 717. Knight’s tour

**Method 1 · Direct**  
Work estimate backtracking.

1. Generate legal moves from each cell.
2. Try cells with the fewest free exits first and undo a move if it blocks the tour.

```python
def direct(s):
    r,c = read(s)
    return knight(r,c,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate backtracking.

1. Build the list of possible moves once per cell.
2. Filter it by current occupancy and use the same ordered backtracking.

```python
def improved(s):
    r,c = read(s)
    return knight(r,c,True)

run(improved)
```

**First three examples explained**

- **Row 1** The sample begins at (1, 1), then visits (2, 3), then visits (1, 5).
- **Row 2** The sample begins at (1, 4), then visits (2, 2), then visits (4, 1).
- **Row 3** The sample begins at (4, 4), then visits (2, 3), then visits (1, 1).

### 718. Print the array in input order

**Method 1 · Direct**  
Work estimate O(n²).

1. Return an empty list at the end.
2. Join each item with the list from the deeper call.

```python
def direct(s):
    a,n = array(s)
    def parts(j):
        if j == n:
            return []
        return [a[j]]+parts(j+1)
    return parts(0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Keep one output buffer.
2. Append the next value in the required order and recurse.

```python
def improved(s):
    a,n = array(s)
    out = []
    def visit(j):
        if j < n:
            out.append(a[j])
            visit(j+1)
    visit(0)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The output traversal visits 1 entry.
- **Row 2** The output traversal visits 3 entries. It begins at -3 and ends at -3.
- **Row 3** The output traversal visits 5 entries. It begins at 5 and ends at 1.

### 719. Print the array in reverse

**Method 1 · Direct**  
Work estimate O(n²).

1. Return an empty list at the end.
2. Join each item with the list from the deeper call.

```python
def direct(s):
    a,n = array(s)
    def parts(j):
        if j == n:
            return []
        return parts(j+1)+[a[j]]
    return parts(0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Keep one output buffer.
2. Append the next value in the required order and recurse.

```python
def improved(s):
    a,n = array(s)
    out = []
    def visit(j):
        if j < n:
            out.append(a[n-1-j])
            visit(j+1)
    visit(0)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** The output traversal visits 1 entry.
- **Row 2** The output traversal visits 3 entries. It begins at -3 and ends at -3.
- **Row 3** The output traversal visits 5 entries. It begins at 1 and ends at 5.

### 720. Count positive entries

**Method 1 · Direct**  
Work estimate O(n).

1. Define one position’s contribution.
2. Add it to the result for the preceding positions, using zero for an empty prefix.

```python
def direct(s):
    a,n = array(s)
    def term(j):
        return 1 if a[j] > 0 else 0
    def f(k):
        if not k:
            return 0
        return f(k-1)+term(k-1)
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Break the index interval in half.
2. Add the two recursive results with logarithmic stack depth.

```python
def improved(s):
    a,n = array(s)
    def term(j):
        return 1 if a[j] > 0 else 0
    return pair_sum(0,n-1,term)

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** Positions 1, 4, 5 qualify with values 2.5, 2.5, 1, respectively.

### 721. Recursive distinct count

**Method 1 · Direct**  
Work estimate O(n²).

1. Check each value against all earlier positions.
2. Add one only on a first appearance.

```python
def direct(s):
    a,n = array(s)
    def f(j):
        if j == n:
            return 0
        return (a[j] not in a[:j])+f(j+1)
    return f(0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) expected.

1. Remember every value already visited.
2. Add one on a new key and recurse on the next position.

```python
def improved(s):
    a,n = array(s)
    seen = {}
    def f(j):
        if j == n:
            return 0
        new = a[j] not in seen
        seen[a[j]] = True
        return new+f(j+1)
    return f(0)

run(improved)
```

**First three examples explained**

- **Row 1** In input order, the value counts are 0 × 1.
- **Row 2** In input order, the value counts are 3 × 3.
- **Row 3** In input order, the value counts are 5 × 2, 1 × 2, 2 × 1.

### 722. Sum all entries

**Method 1 · Direct**  
Work estimate O(n).

1. Define one position’s contribution.
2. Add it to the result for the preceding positions, using zero for an empty prefix.

```python
def direct(s):
    a,n = array(s)
    def term(j):
        return a[j]
    def f(k):
        if not k:
            return 0
        return f(k-1)+term(k-1)
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Break the index interval in half.
2. Add the two recursive results with logarithmic stack depth.

```python
def improved(s):
    a,n = array(s)
    def term(j):
        return a[j]
    return pair_sum(0,n-1,term)

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is 0, giving a total of 0.
- **Row 2** The selected values are -1.5, -3, -1.5, giving a total of -6.
- **Row 3** The selected values are 2.5, 0, -2, 2.5, 1, giving a total of 4.

### 723. Sum positive entries

**Method 1 · Direct**  
Work estimate O(n).

1. Define one position’s contribution.
2. Add it to the result for the preceding positions, using zero for an empty prefix.

```python
def direct(s):
    a,n = array(s)
    def term(j):
        return a[j] if a[j] > 0 else 0
    def f(k):
        if not k:
            return 0
        return f(k-1)+term(k-1)
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Break the index interval in half.
2. Add the two recursive results with logarithmic stack depth.

```python
def improved(s):
    a,n = array(s)
    def term(j):
        return a[j] if a[j] > 0 else 0
    return pair_sum(0,n-1,term)

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `0`.
- **Row 2** No entry satisfies the condition. The specified result is `0`.
- **Row 3** The selected values are 2.5, 2.5, 1, giving a total of 6.

### 724. Multiply entries greater than their predecessor

**Method 1 · Direct**  
Work estimate O(n²).

1. Compare the last entry to its predecessor.
2. Multiply the chosen factor by the answer for a copied prefix.

```python
def direct(s):
    a,n = array(s)
    def f(v):
        if size(v) < 2:
            return 1
        factor = v[-1] if v[-1] > v[-2] else 1
        return factor*f(v[:-1])
    return f(a)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start at the second entry.
2. Move an index without copying and use one as the empty product.

```python
def improved(s):
    a,n = array(s)
    def f(j):
        if j == n:
            return 1
        if a[j] > a[j-1]:
            return a[j]*f(j+1)
        return f(j+1)
    return f(1)

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `1`.
- **Row 2** No entry satisfies the condition. The specified result is `1`.
- **Row 3** Positions 2, 3, 4 qualify with values -2, 1.5, 3, respectively.

### 725. Test whether all entries are negative

**Method 1 · Direct**  
Work estimate O(n).

1. Count the negatives in each prefix.
2. Compare the final count to the length.

```python
def direct(s):
    a,n = array(s)
    def f(k):
        if not k:
            return 0
        return (a[k-1] < 0)+f(k-1)
    return f(n) == n

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Inspect the next value only after a negative entry.
2. Return false at the first zero or positive.

```python
def improved(s):
    a,n = array(s)
    def f(j):
        if j == n:
            return True
        return a[j] < 0 and f(j+1)
    return f(0)

run(improved)
```

**First three examples explained**

- **Row 1** 0 of the 1 entries are strictly negative.
- **Row 2** 3 of the 3 entries are strictly negative.
- **Row 3** 1 of the 5 entries are strictly negative.

### 726. Find the largest value

**Method 1 · Direct**  
Work estimate O(n²).

1. Copy a shorter prefix on each call.
2. Compare its maximum with the final value.

```python
def direct(s):
    a,n = array(s)
    def f(v):
        if size(v) == 1:
            return v[0]
        return high(v[-1],f(v[:-1]))
    best = f(a)
    return best

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Pass the last index of the prefix.
2. Return the winning index, retaining the earlier position on ties.

```python
def improved(s):
    a,n = array(s)
    def f(k):
        if not k:
            return 0
        p = f(k-1)
        return k if a[k] > a[p] else p
    return a[f(n-1)]

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is 0 and first occurs at position 1.
- **Row 2** The selected value is -1.5 and first occurs at position 1.
- **Row 3** The selected value is 2.5 and first occurs at position 1.

### 727. Recursive maximum position

**Method 1 · Direct**  
Work estimate O(n²).

1. Copy a shorter prefix on each call.
2. Compare its maximum with the final value.

```python
def direct(s):
    a,n = array(s)
    def f(v):
        if size(v) == 1:
            return v[0]
        return high(v[-1],f(v[:-1]))
    best = f(a)
    for j in span(0,n-1):
        if a[j] == best:
            return j+1

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Pass the last index of the prefix.
2. Return the winning index, retaining the earlier position on ties.

```python
def improved(s):
    a,n = array(s)
    def f(k):
        if not k:
            return 0
        p = f(k-1)
        return k if a[k] > a[p] else p
    return f(n-1)+1

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is 0 and first occurs at position 1.
- **Row 2** The selected value is -1 and first occurs at position 2.
- **Row 3** The selected value is 3 and first occurs at position 3.

### 728. Recursive decimal sort

**Method 1 · Direct**  
Work estimate O(n²).

1. Recursively sort the shorter prefix.
2. Insert the last eligible entry into its correct place.

```python
def direct(s):
    a,n = array(s)
    return insert_recursive(a,n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the eligible sequence in halves.
2. Merge the ordered halves and restore values to the eligible slots.

```python
def improved(s):
    a,n = array(s)
    return merge_sort(a)

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** The values change at positions 1, 2. The first change is -1.5 to -3.
- **Row 3** The values change at positions 1, 3, 5. The first change is 2.5 to -2.

### 729. Recursive even sort

**Method 1 · Direct**  
Work estimate O(n²).

1. Recursively sort the shorter prefix.
2. Insert the last eligible entry into its correct place.

```python
def direct(s):
    a,n = array(s)
    v = collect(x for x in a if is_even(x))
    insert_recursive(v,size(v))
    j = 0
    for k in span(0,n-1):
        if is_even(a[k]):
            a[k] = v[j]
            j += 1
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Split the eligible sequence in halves.
2. Merge the ordered halves and restore values to the eligible slots.

```python
def improved(s):
    a,n = array(s)
    v = collect(x for x in a if is_even(x))
    v = merge_sort(v)
    j = 0
    for k in span(0,n-1):
        if is_even(a[k]):
            a[k] = v[j]
            j += 1
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** All positions retain their original values.
- **Row 3** The values change at positions 4, 5. The first change is 0 to -2.

### 730. First integers

**Method 1 · Direct**  
Work estimate O(n).

1. Return zero before the first index.
2. Add one term to the answer for the smaller endpoint.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (k)
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves until only one term remains.
2. Add the partial sums on return, reducing stack depth from linear to logarithmic.

```python
def improved(s):
    n = number(s)
    def term(k):
        return k
    return pair_sum(1,n,term)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 2 = 3.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 731. Squares

**Method 1 · Direct**  
Work estimate O(n).

1. Return zero before the first index.
2. Add one term to the answer for the smaller endpoint.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (k*k)
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves until only one term remains.
2. Add the partial sums on return, reducing stack depth from linear to logarithmic.

```python
def improved(s):
    n = number(s)
    def term(k):
        return k*k
    return pair_sum(1,n,term)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 4 = 5.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 732. Harmonic sum

**Method 1 · Direct**  
Work estimate O(n).

1. Return zero before the first index.
2. Add one term to the answer for the smaller endpoint.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (1/k)
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves until only one term remains.
2. Add the partial sums on return, reducing stack depth from linear to logarithmic.

```python
def improved(s):
    n = number(s)
    def term(k):
        return 1/k
    return pair_sum(1,n,term)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 1/2 = 1.5.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 733. Even denominators

**Method 1 · Direct**  
Work estimate O(n).

1. Return zero before the first index.
2. Add one term to the answer for the smaller endpoint.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (1/(2*k))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves until only one term remains.
2. Add the partial sums on return, reducing stack depth from linear to logarithmic.

```python
def improved(s):
    n = number(s)
    def term(k):
        return 1/(2*k)
    return pair_sum(1,n,term)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1/2.
- **Row 2** 1/2 + 1/4 = 0.75.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 734. Odd denominators

**Method 1 · Direct**  
Work estimate O(n).

1. Return zero before the first index.
2. Add one term to the answer for the smaller endpoint.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 0:
            return 0
        return visit(k-1) + (1/(2*k+1))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves until only one term remains.
2. Add the partial sums on return, reducing stack depth from linear to logarithmic.

```python
def improved(s):
    n = number(s)
    def term(k):
        return 1/(2*k+1)
    return pair_sum(0,n,term)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 0 contributes, giving 1.
- **Row 2** 1 + 1/3 ≈ 1.333333.
- **Row 3** The last index is 10, so the sum contains 11 terms.

### 735. Consecutive factors

**Method 1 · Direct**  
Work estimate O(n).

1. Return zero before the first index.
2. Add one term to the answer for the smaller endpoint.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (1/(k*(k+1)))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves until only one term remains.
2. Add the partial sums on return, reducing stack depth from linear to logarithmic.

```python
def improved(s):
    n = number(s)
    def term(k):
        return 1/(k*(k+1))
    return pair_sum(1,n,term)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1/2.
- **Row 2** 1/2 + 1/6 ≈ 0.666667.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 736. Consecutive ratios

**Method 1 · Direct**  
Work estimate O(n).

1. Return zero before the first index.
2. Add one term to the answer for the smaller endpoint.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (k/(k+1))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves until only one term remains.
2. Add the partial sums on return, reducing stack depth from linear to logarithmic.

```python
def improved(s):
    n = number(s)
    def term(k):
        return k/(k+1)
    return pair_sum(1,n,term)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1/2.
- **Row 2** 1/2 + 2/3 ≈ 1.166667.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 737. Odd over even

**Method 1 · Direct**  
Work estimate O(n).

1. Return zero before the first index.
2. Add one term to the answer for the smaller endpoint.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 0:
            return 0
        return visit(k-1) + ((2*k+1)/(2*k+2))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves until only one term remains.
2. Add the partial sums on return, reducing stack depth from linear to logarithmic.

```python
def improved(s):
    n = number(s)
    def term(k):
        return (2*k+1)/(2*k+2)
    return pair_sum(0,n,term)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 0 contributes, giving 1/2.
- **Row 2** 1/2 + 3/4 = 1.25.
- **Row 3** The last index is 10, so the sum contains 11 terms.

### 738. Recursive factorial

**Method 1 · Direct**  
Work estimate O(n).

1. Use one for zero factorial.
2. Multiply by the next integer as recursion returns.

```python
def direct(s):
    n = number(s)
    def f(k):
        if k == 0:
            return 1
        return k*f(k-1)
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the factors at the midpoint.
2. Multiply the two partial products, using only logarithmic call depth.

```python
def improved(s):
    n = number(s)
    def block(i,j):
        if i > j:
            return 1
        if i == j:
            return i
        mid = (i+j)//2
        return block(i,mid)*block(mid+1,j)
    return block(1,n)

run(improved)
```

**First three examples explained**

- **Row 1** The empty product is one.
- **Row 2** The only factor is 1.
- **Row 3** The product from 1 through 21 has 20 decimal digits.

### 739. Recursive power

**Method 1 · Direct**  
Work estimate O(n).

1. Return one for exponent zero.
2. Remove one factor of x per call.

```python
def direct(s):
    x,n = read(s)
    def power(k):
        if k == 0:
            return 1
        return x*power(k-1)
    return power(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(n + 1)).

1. Compute the half power only once.
2. Square it and multiply by x for an odd exponent.

```python
def improved(s):
    x,n = read(s)
    def power(k):
        if k == 0:
            return 1
        v = power(k//2)
        if k%2:
            return x*v*v
        return v*v
    return power(n)

run(improved)
```

**First three examples explained**

- **Row 1** Any allowed nonzero base to power zero gives 1.
- **Row 2** Zero times itself a positive number of times gives 0.
- **Row 3** An odd power of −3 is negative, and 3⁵ = 243.

### 740. Sum of factorials

**Method 1 · Direct**  
Work estimate O(n²).

1. Compute the prefix recursively.
2. Rebuild the next term from its defining factors each time.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (fact(k))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Return both the last term and its sum.
2. Update the last term with the new factors and add it exactly once.

```python
def improved(s):
    n = number(s)
    def visit(k):
        if k == 0:
            return 1, 0
        v,ans = visit(k-1)
        v = v*k
        return v,ans+v
    return visit(n)[1]

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 2 = 3.
- **Row 3** The last index is 20, so the sum contains 20 terms.

### 741. Powers of x

**Method 1 · Direct**  
Work estimate O(n²).

1. Compute the prefix recursively.
2. Rebuild the next term from its defining factors each time.

```python
def direct(s):
    x, n = read(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (multiply(x, k))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Return both the last term and its sum.
2. Update the last term with the new factors and add it exactly once.

```python
def improved(s):
    x, n = read(s)
    def visit(k):
        if k == 0:
            return 1, 0
        v,ans = visit(k-1)
        v = v*x
        return v,ans+v
    return visit(n)[1]

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** -2 + 4 − 8 + 16 = 10.

### 742. Even powers

**Method 1 · Direct**  
Work estimate O(n²).

1. Compute the prefix recursively.
2. Rebuild the next term from its defining factors each time.

```python
def direct(s):
    x, n = read(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (multiply(x, 2*k))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Return both the last term and its sum.
2. Update the last term with the new factors and add it exactly once.

```python
def improved(s):
    x, n = read(s)
    def visit(k):
        if k == 0:
            return 1, 0
        v,ans = visit(k-1)
        v = v*x*x
        return v,ans+v
    return visit(n)[1]

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 4.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** 4 + 16 + 64 + 256 = 340.

### 743. Odd powers

**Method 1 · Direct**  
Work estimate O(n²).

1. Compute the prefix recursively.
2. Rebuild the next term from its defining factors each time.

```python
def direct(s):
    x, n = read(s)
    def visit(k):
        if k < 0:
            return 0
        return visit(k-1) + (multiply(x, 2*k+1))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Return both the last term and its sum.
2. Update the last term with the new factors and add it exactly once.

```python
def improved(s):
    x, n = read(s)
    def visit(k):
        if k == 0:
            return x, x
        v,ans = visit(k-1)
        v = v*x*x
        return v,ans+v
    return visit(n)[1]

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 0 contributes, giving 2.
- **Row 2** 0 + 0 + 0 + 0 = 0.
- **Row 3** -2 − 8 − 32 − 128 − 512 = -682.

### 744. Reciprocal triangular numbers

**Method 1 · Direct**  
Work estimate O(n).

1. Return zero before the first index.
2. Add one term to the answer for the smaller endpoint.

```python
def direct(s):
    n = number(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (1/triangle(k))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Split the interval into halves until only one term remains.
2. Add the partial sums on return, reducing stack depth from linear to logarithmic.

```python
def improved(s):
    n = number(s)
    def term(k):
        return 1/triangle(k)
    return pair_sum(1,n,term)

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 1.
- **Row 2** 1 + 1/3 ≈ 1.333333.
- **Row 3** The last index is 10, so the sum contains 10 terms.

### 745. Factorial denominators

**Method 1 · Direct**  
Work estimate O(n²).

1. Compute the prefix recursively.
2. Rebuild the next term from its defining factors each time.

```python
def direct(s):
    x, n = read(s)
    def visit(k):
        if k < 1:
            return 0
        return visit(k-1) + (multiply(x, k)/fact(k))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Return both the last term and its sum.
2. Update the last term with the new factors and add it exactly once.

```python
def improved(s):
    x, n = read(s)
    def visit(k):
        if k == 0:
            return 1, 0
        v,ans = visit(k-1)
        v = v*x/k
        return v,ans+v
    return visit(n)[1]

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 1 contributes, giving 2.
- **Row 2** 0 + 0 + 0 = 0.
- **Row 3** -2 + 2 − 4/3 + 2/3 ≈ -0.666667.

### 746. Even factorial denominators

**Method 1 · Direct**  
Work estimate O(n²).

1. Compute the prefix recursively.
2. Rebuild the next term from its defining factors each time.

```python
def direct(s):
    x, n = read(s)
    def visit(k):
        if k < 0:
            return 0
        return visit(k-1) + (multiply(x, 2*k)/fact(2*k))
    return visit(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Return both the last term and its sum.
2. Update the last term with the new factors and add it exactly once.

```python
def improved(s):
    x, n = read(s)
    def visit(k):
        if k == 0:
            return 1, 1
        v,ans = visit(k-1)
        v = v*x*x/((2*k)*(2*k-1))
        return v,ans+v
    return visit(n)[1]

run(improved)
```

**First three examples explained**

- **Row 1** Only k = 0 contributes, giving 1.
- **Row 2** 1 + 0 + 0 + 0 = 1.
- **Row 3** 1 + 2 + 2/3 + 4/45 + 2/315 ≈ 3.761905.

### 747. Recursive odd divisor

**Method 1 · Direct**  
Work estimate O(√n).

1. Inspect paired divisors.
2. Keep the largest odd member of the pairs.

```python
def direct(s):
    n = number(s)
    def search(l,r):
        if l == r:
            if n%l:
                return 1
            q = n//l
            if q%2:
                return q
            return l if l%2 else 1
        mid = (l+r)//2
        return high(search(l,mid),search(mid+1,r))
    return search(1,root_floor(n))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log n).

1. Remove a factor of two whenever possible.
2. The remaining odd factor contains every odd divisor of n.

```python
def improved(s):
    n = number(s)
    def remove_twos(x):
        if x%2:
            return x
        return remove_twos(x//2)
    return remove_twos(n)

run(improved)
```

**First three examples explained**

- **Row 1** Only 1 qualifies.
- **Row 2** Only 1 qualifies.
- **Row 3** The qualifying divisors are 1, 5, 25.

### 748. Repeated twos

**Method 1 · Direct**  
Work estimate O(n).

1. Start with zero at depth zero.
2. Add the current radicand and evaluate the square root by repeated bisection.

```python
def direct(s):
    n = number(s)
    def f(k):
        if not k:
            return 0
        return root(2+f(k-1))
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Keep the inner-to-outer order.
2. Refine each root with Newton updates and stop when the estimate stabilizes.

```python
def improved(s):
    n = number(s)
    def f(k):
        if not k:
            return 0
        return newton(2+f(k-1))
    return f(n)

run(improved)
```

**First three examples explained**

- **Row 1** The single radical is √2 ≈ 1.414214.
- **Row 2** The outer square root gives √(2 + √2) ≈ 1.847759.
- **Row 3** The 6 nested roots give 1.999398 after rounding the outermost value.

### 749. Increasing outer terms

**Method 1 · Direct**  
Work estimate O(n).

1. Start with zero at depth zero.
2. Add the current radicand and evaluate the square root by repeated bisection.

```python
def direct(s):
    n = number(s)
    def f(k):
        if not k:
            return 0
        return root(k+f(k-1))
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Keep the inner-to-outer order.
2. Refine each root with Newton updates and stop when the estimate stabilizes.

```python
def improved(s):
    n = number(s)
    def f(k):
        if not k:
            return 0
        return newton(k+f(k-1))
    return f(n)

run(improved)
```

**First three examples explained**

- **Row 1** The only radical is √1 = 1.
- **Row 2** The value is √(2 + √1) = √3.
- **Row 3** The 6 nested roots give 2.955652 after rounding the outermost value.

### 750. Decreasing outer terms

**Method 1 · Direct**  
Work estimate O(n).

1. Start with zero at depth zero.
2. Add the current radicand and evaluate the square root by repeated bisection.

```python
def direct(s):
    n = number(s)
    def f(k):
        if not k:
            return 0
        return root(n-k+1+f(k-1))
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Keep the inner-to-outer order.
2. Refine each root with Newton updates and stop when the estimate stabilizes.

```python
def improved(s):
    n = number(s)
    def f(k):
        if not k:
            return 0
        return newton(n-k+1+f(k-1))
    return f(n)

run(improved)
```

**First three examples explained**

- **Row 1** The single layer gives √1 = 1.
- **Row 2** The outside layer gives √(1 + √2).
- **Row 3** The 6 nested roots give 1.757641 after rounding the outermost value.

### 751. Continued fraction

```math
R_n=\frac{F_{n+1}}{F_{n+2}}
```

**Method 1 · Direct**  
Work estimate O(n).

1. Start with the innermost one.
2. Apply the reciprocal of one plus the previous result n times.

```python
def direct(s):
    n = number(s)
    def f(k):
        if not k:
            return 1
        return 1/(1+f(k-1))
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(log(n + 1)).

1. Each step replaces a fraction a/b by b/(a + b).
2. Obtain consecutive Fibonacci numbers by recursive doubling and divide once.

```python
def improved(s):
    n = number(s)
    a,b = fib_pair(n+1)
    return a/b

run(improved)
```

**First three examples explained**

- **Row 1** One bar gives 1/(1 + 1) = 1/2.
- **Row 2** A second bar gives 1/(1 + 1/2) = 2/3.
- **Row 3** Six levels give the exact fraction 13/21, displayed as 0.619048.

### 752. Recursive digit count

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],z+1)
    return f(digits(n),0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,z+1)
    return f(n,0)

run(improved)
```

**First three examples explained**

- **Row 1** The number 7 has 1 decimal place.
- **Row 2** The number 1000 has 4 decimal places, counting all zeros.
- **Row 3** The number 90909 has 5 decimal places, counting all zeros.

### 753. Recursive digit sum

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],z+d)
    return f(digits(n),0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,z+d)
    return f(n,0)

run(improved)
```

**First three examples explained**

- **Row 1** Only the digit 7 contributes.
- **Row 2** 1 + 0 + 0 + 0 = 1.
- **Row 3** 9 + 9 + 9 + 9 + 9 = 45.

### 754. Recursive digit product

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],z*d)
    return f(digits(n),1)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,z*d)
    return f(n,1)

run(improved)
```

**First three examples explained**

- **Row 1** Only the digit 7 contributes.
- **Row 2** 1 × 0 × 2 × 3 = 0.
- **Row 3** 9 × 9 × 9 = 729.

### 755. Recursive odd digit count

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],z+d%2)
    return f(digits(n),0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,z+d%2)
    return f(n,0)

run(improved)
```

**First three examples explained**

- **Row 1** The sole digit 8 is even.
- **Row 2** 3 of 3 digits are odd.
- **Row 3** 3 of 5 digits are odd.

### 756. Recursive even digit sum

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],z+(d if d%2 == 0 else 0))
    return f(digits(n),0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,z+(d if d%2 == 0 else 0))
    return f(n,0)

run(improved)
```

**First three examples explained**

- **Row 1** The empty sum is zero.
- **Row 2** 4 + 0 + 2 = 6.
- **Row 3** 2 + 4 + 8 = 14.

### 757. Recursive odd digit product

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],z*(d if d%2 else 1))
    return f(digits(n),1)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,z*(d if d%2 else 1))
    return f(n,1)

run(improved)
```

**First three examples explained**

- **Row 1** The empty product is one.
- **Row 2** 5 × 7 = 35.
- **Row 3** 1 × 3 × 9 = 27.

### 758. Recursive leading digit

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],d)
    return f(digits(n),0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,d)
    return f(n,0)

run(improved)
```

**First three examples explained**

- **Row 1** The leftmost digit of 8 is 8.
- **Row 2** The leftmost digit of 1000 is 1.
- **Row 3** The leftmost digit of 902 is 9.

### 759. Recursive reversed number

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],z*10+d)
    return f(digits(n),0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,z*10+d)
    return f(n,0)

run(improved)
```

**First three examples explained**

- **Row 1** Reversing gives 7.
- **Row 2** Reversing gives 0021, written as 21 without leading zeros.
- **Row 3** Reversing gives 10501.

### 760. Recursive largest digit

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],high(z,d))
    return f(digits(n),0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,high(z,d))
    return f(n,0)

run(improved)
```

**First three examples explained**

- **Row 1** The largest digit is 7. It appears once.
- **Row 2** The largest digit is 9. It appears once.
- **Row 3** The largest digit is 9. It appears 2 times.

### 761. Recursive largest digit

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],high(z,d))
    return f(digits(n),0)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,high(z,d))
    return f(n,0)

run(improved)
```

**First three examples explained**

- **Row 1** The largest digit is 1. It appears once.
- **Row 2** The largest digit is 8. It appears 2 times.
- **Row 3** The largest digit is 9. It appears once.

### 762. Recursive odd digits only

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],z and d%2 == 1)
    return f(digits(n),True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,z and d%2 == 1)
    return f(n,True)

run(improved)
```

**First three examples explained**

- **Row 1** The sole digit 7 is odd.
- **Row 2** 2 of 3 digits are odd.
- **Row 3** 4 of 4 digits are odd.

### 763. Recursive odd digits only

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],z and d%2 == 1)
    return f(digits(n),True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,z and d%2 == 1)
    return f(n,True)

run(improved)
```

**First three examples explained**

- **Row 1** The sole digit 2 is even.
- **Row 2** 5 of 5 digits are odd.
- **Row 3** 2 of 3 digits are odd.

### 764. Recursive odd digits only

**Method 1 · Direct**  
Work estimate O(d²).

1. Write the decimal digits in a list.
2. Process the last digit and pass a shorter copy with the updated result.

```python
def direct(s):
    n = number(s)
    def f(v,z):
        if not v:
            return z
        d = v[-1]
        return f(v[:-1],z and d%2 == 1)
    return f(digits(n),True)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Read the last digit by remainder.
2. Update the result and remove the digit by integer division, without copying a list.

```python
def improved(s):
    n = number(s)
    def f(x,z):
        if not x:
            return z
        d = x%10
        return f(x//10,z and d%2 == 1)
    return f(n,True)

run(improved)
```

**First three examples explained**

- **Row 1** The sole digit 9 is odd.
- **Row 2** 2 of 3 digits are odd.
- **Row 3** 3 of 3 digits are odd.

### 765. Sum an integer array

**Method 1 · Direct**  
Work estimate O(n).

1. Define one position’s contribution.
2. Add it to the result for the preceding positions, using zero for an empty prefix.

```python
def direct(s):
    a,n = array(s)
    def term(j):
        return a[j]
    def f(k):
        if not k:
            return 0
        return f(k-1)+term(k-1)
    return f(n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Break the index interval in half.
2. Add the two recursive results with logarithmic stack depth.

```python
def improved(s):
    a,n = array(s)
    def term(j):
        return a[j]
    return pair_sum(0,n-1,term)

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is 0, giving a total of 0.
- **Row 2** The selected values are -3, -1, -3, giving a total of -7.
- **Row 3** The selected values are 5, 0, -2, 5, 1, giving a total of 9.

### 766. Recursive matrix sum

**Method 1 · Direct**  
Work estimate O(N).

1. Flatten the grid into a list.
2. Recursively sum its two halves.

```python
def direct(s):
    a, m, n = matrix(s)
    v = collect(cells(a))
    def term(j):
        return v[j]
    return pair_sum(0,m*n-1,term)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Convert each leaf index to its row and column directly.
2. Use the same balanced recursion without a flat copy.

```python
def improved(s):
    a, m, n = matrix(s)
    def term(j):
        return a[j//n][j%n]
    return pair_sum(0,m*n-1,term)

run(improved)
```

**First three examples explained**

- **Row 1** The selected entry is `0`. The result is `0`.
- **Row 2** The selected entries in row order are `3 1 -2`. The result is `2`.
- **Row 3** The selected entries in row order are `2 -3 2 0 4 -1`. The result is `4`.

## Unit 11. References and memory in Python

[Contents](#contents) · [Shared setup](#shared-setup)

### P01. Initialize a reference

**Method 1 · Direct**  
Work estimate O(1).

1. Create a dictionary with one named field.
2. Assign it to a second reference and update that field.

```python
def direct(s):
    x,y = read(s)
    cell = {"value":x}
    other = cell
    other["value"] = y
    return cell["value"]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Store one element in a list.
2. Write through the second reference and read the same slot through the first.

```python
def improved(s):
    x,y = read(s)
    cell = [x]
    other = cell
    other[0] = y
    return cell[0]

run(improved)
```

**First three examples explained**

- **Row 1** The second reference writes 0 over 1, so the first reference reads 0.
- **Row 2** The second reference writes 7 over -2, so the first reference reads 7.
- **Row 3** The second reference writes 5 over 5, so the first reference reads 5.

### P02. Mutation through a parameter

**Method 1 · Direct**  
Work estimate O(1).

1. Save the first value.
2. Copy the second into its place and restore the saved value in the other slot.

```python
def direct(s):
    v = read(s)
    def swap(a):
        t = a[0]
        a[0] = a[1]
        a[1] = t
    swap(v)
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read both original values together.
2. Assign them back to opposite slots in the same object.

```python
def improved(s):
    v = read(s)
    def swap(a):
        a[0],a[1] = a[1],a[0]
    swap(v)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** The first cell receives 1 and the second receives 0.
- **Row 2** The first cell receives -2 and the second receives -2.
- **Row 3** The first cell receives -9 and the second receives 7.

### P03. Dereference a position

**Method 1 · Direct**  
Work estimate O(n).

1. Count from zero at the first cell.
2. Return the value when the counter reaches the offset.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    d = number(arg)
    j = 0
    for x in a:
        if j == d:
            return x
        j += 1

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. An offset of zero denotes the first entry.
2. Read the corresponding array slot directly.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    d = number(arg)
    return a[d]

run(improved)
```

**First three examples explained**

- **Row 1** Offset 0 refers to position 1, which holds 5.
- **Row 2** Offset 1 refers to position 2, which holds 3.
- **Row 3** Offset 1 refers to position 2, which holds 0.

### P04. Storage for pointers

**Method 1 · Direct**  
Work estimate O(1).

1. Take eight bits from every pointer per pass.
2. Add one byte per pointer until the width is consumed.

```python
def direct(s):
    b,n = read(s)
    bytes_used = 0
    while b > 0:
        bytes_used += n
        b -= 8
    return bytes_used

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Convert one pointer width from bits to bytes.
2. Multiply by the number of pointers.

```python
def improved(s):
    b,n = read(s)
    return n*(b//8)

run(improved)
```

**First three examples explained**

- **Row 1** Each pointer occupies 2 bytes. The 0 entries occupy 0 bytes in total.
- **Row 2** Each pointer occupies 4 bytes. The 3 entries occupy 12 bytes in total.
- **Row 3** Each pointer occupies 8 bytes. The 3 entries occupy 24 bytes in total.

### P05. Access an array by reference

**Method 1 · Direct**  
Work estimate O(n).

1. Allocate a second array.
2. Copy each input into the next free position.

```python
def direct(s):
    a,n = array(s)
    out = []
    for x in a:
        out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. The parsed array already has the required order.
2. Return it directly, avoiding another array and copy.

```python
def improved(s):
    a,n = array(s)
    return a

run(improved)
```

**First three examples explained**

- **Row 1** The output traversal visits 1 entry.
- **Row 2** The output traversal visits 3 entries. It begins at -3 and ends at -3.
- **Row 3** The output traversal visits 5 entries. It begins at 5 and ends at 1.

### P06. Edit one array slot

**Method 1 · Direct**  
Work estimate O(n).

1. Split the array at the requested slot.
2. Build a new sequence around the changed element.

```python
def direct(s):
    data,arg = last(s)
    a,n = array(data)
    cmd = arg.split()
    op,k = cmd[0],number(cmd[1])-1
    x = 0 if op == "DEL" else number(cmd[2])
    return edit(a,k,op,x,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n) worst case.

1. Change the same list directly.
2. Move the affected suffix only for insertion or removal.

```python
def improved(s):
    data,arg = last(s)
    a,n = array(data)
    cmd = arg.split()
    op,k = cmd[0],number(cmd[1])-1
    x = 0 if op == "DEL" else number(cmd[2])
    return edit(a,k,op,x,True)

run(improved)
```

**First three examples explained**

- **Row 1** The command leaves 0 entries from an initial length of 1.
- **Row 2** The command leaves 3 entries from an initial length of 2.
- **Row 3** The command leaves 2 entries from an initial length of 2.

### P07. Distinct permutations

**Method 1 · Direct**  
Work estimate O(n·n!).

1. Sort and choose a remaining value from left to right.
2. Skip equal choices and copy the unused entries into the next call.

```python
def direct(s):
    a,n = array(s)
    a = merge_sort(a)
    out = []
    def visit(v,prefix):
        if not v:
            out.append(prefix)
            return
        for j in span(0,size(v)-1):
            if j == 0 or v[j] != v[j-1]:
                visit(v[:j]+v[j+1:],prefix+[v[j]])
    visit(a,[])
    return rows(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n·n!).

1. Count each distinct value in sorted order.
2. Decrease its count when choosing it and restore the count after recursion.
3. Copy only complete permutations.

```python
def improved(s):
    a,n = array(s)
    a = merge_sort(a)
    out = []
    f = frequencies(a)
    keys = collect(f)
    prefix = [0]*n
    def visit(j):
        if j == n:
            out.append(prefix[:])
            return
        for x in keys:
            if f[x] > 0:
                prefix[j] = x
                f[x] -= 1
                visit(j+1)
                f[x] += 1
    visit(0)
    return rows(out)

run(improved)
```

**First three examples explained**

- **Row 1** There is only one distinct arrangement.
- **Row 2** There is only one distinct arrangement.
- **Row 3** There are 3 arrangements, starting at `1 2 2` and ending at `2 2 1`.

### P08. Shared array update

**Method 1 · Direct**  
Work estimate O(n).

1. Find the extreme values.
2. Find each first occurrence and swap them through the shared reference.

```python
def direct(s):
    a,n = array(s)
    v = a
    lo,hi = extreme(v,False),extreme(v,True)
    i,j = 0,0
    while v[i] != lo:
        i += 1
    while v[j] != hi:
        j += 1
    v[i],v[j] = v[j],v[i]
    return a

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track both extreme positions in one pass.
2. Use strict comparisons to keep the first ties and exchange the two entries.

```python
def improved(s):
    a,n = array(s)
    v = a
    i,j = 0,0
    for k in span(1,n-1):
        if v[k] < v[i]:
            i = k
        if v[k] > v[j]:
            j = k
    v[i],v[j] = v[j],v[i]
    return a

run(improved)
```

**First three examples explained**

- **Row 1** All positions retain their original values.
- **Row 2** The values change at positions 1, 2. The first change is -3 to -1.
- **Row 3** The values change at positions 1, 3. The first change is 5 to -2.

### P09. Rebind a reference

**Method 1 · Direct**  
Work estimate O(1).

1. Put the old cell under a dictionary key.
2. Replace that reference inside the function while retaining the original object.

```python
def direct(s):
    x,y = read(s)
    old = [x]
    holder = {"cell":old}
    def change(h):
        h["cell"] = [y]
    change(holder)
    return [old[0],holder["cell"][0]]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Use one holder slot.
2. Replace its reference with a fresh cell and read the two distinct cells.

```python
def improved(s):
    x,y = read(s)
    old = [x]
    holder = [old]
    def change(h):
        h[0] = [y]
    change(holder)
    return [old[0],holder[0][0]]

run(improved)
```

**First three examples explained**

- **Row 1** The original cell keeps 0. The replacement cell contains 2.
- **Row 2** The original cell keeps 2. The replacement cell contains 2.
- **Row 3** The original cell keeps -2. The replacement cell contains 0.

### P10. Generic value

**Method 1 · Direct**  
Work estimate O(L).

1. Store the tag and data together.
2. Read the tag before choosing how to convert the data.

```python
def direct(s):
    tag,data = s.splitlines()
    record = {"tag":tag,"value":data}
    if record["tag"] == "T":
        return record["value"]
    return number(record["value"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Inspect the first line immediately.
2. Return text unchanged and parse only numeric fields.

```python
def improved(s):
    tag,data = s.splitlines()
    if tag == "T":
        return data
    return number(data)

run(improved)
```

**First three examples explained**

- **Row 1** The tag `I` identifies an integer and the displayed value is `-3`.
- **Row 2** The tag `R` identifies a decimal and the displayed value is `2.5`.
- **Row 3** The tag `T` identifies text and the displayed value is `Red fox`.

### P11. Matrix references

**Method 1 · Direct**  
Work estimate O(N).

1. Allocate a second grid.
2. Copy each entry to the same coordinates and print the copy.

```python
def direct(s):
    a, m, n = matrix(s)
    b = blank(m,n)
    for i,j in path_all(m,n):
        b[i][j] = a[i][j]
    return rows(b)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Keep the original row order.
2. Format the rows directly and avoid the second grid.

```python
def improved(s):
    a, m, n = matrix(s)
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** The dimensions describe 1 cell. The first output row is `1`.
- **Row 2** The dimensions describe 3 cells. The first output row is `1 2 3`.
- **Row 3** The dimensions describe 6 cells. The first output row is `1 2 3`.

### P12. Insert or remove a matrix line

**Method 1 · Direct**  
Work estimate O(N).

1. Transpose for a column command.
2. Edit the requested row and transpose back when needed.

```python
def direct(s):
    data,arg = last(s)
    a,m,n = matrix(data)
    op,axis,p,*values = arg.split()
    k = number(p)-1
    v = collect(number(x) for x in values)
    if axis == "C":
        a = flip(a,m,n)
    a = edit(a,k,op,v,False)
    if not a:
        return "EMPTY"
    if axis == "C":
        a = flip(a,size(a),m)
    return rows(a)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(N).

1. Handle a row as one list entry.
2. For a column, edit the specified position within each row and handle deletion of the last column.

```python
def improved(s):
    data,arg = last(s)
    a,m,n = matrix(data)
    op,axis,p,*values = arg.split()
    k = number(p)-1
    v = collect(number(x) for x in values)
    if axis == "R":
        return rows(edit(a,k,op,v,True))
    if n == 1 and op == "DEL":
        return "EMPTY"
    for i in span(0,m-1):
        x = v[i] if op == "INS" else 0
        edit(a[i],k,op,x,True)
    return rows(a)

run(improved)
```

**First three examples explained**

- **Row 1** Deleting the sole remaining line leaves no cells.
- **Row 2** The dimensions change from 1 × 3 to 2 × 3. The new first row is `1 2 3`.
- **Row 3** The dimensions change from 2 × 3 to 2 × 4. The new first row is `0 1 2 3`.

## Unit 12. Singly linked lists

[Contents](#contents) · [Shared setup](#shared-setup)

Jump to exercises [778](#778-linked-integers) · [797](#797-applicant-list).

### 778. Linked integers

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v,n = array(s)
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return collect(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v,n = array(s)
    head,tail = link(v)
    return collect(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first value is `5`.
- **Row 3** The traversal visits 3 nodes. Its first value is `2`.

### 779. List of fractions

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v = []
    for line in s.splitlines()[1:]:
        p,q = read(line)
        v.append(reduce_pair(p,q,True))
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return rows(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v = []
    for line in s.splitlines()[1:]:
        p,q = read(line)
        v.append(reduce_pair(p,q,True))
    head,tail = link(v)
    return rows(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first record is `0 1`.
- **Row 3** The traversal visits 2 nodes. Its first record is `-1 2`.

### 780. List of complex numbers

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v = []
    for line in s.splitlines()[1:]:
        v.append(read(line))
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return rows(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v = []
    for line in s.splitlines()[1:]:
        v.append(read(line))
    head,tail = link(v)
    return rows(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first record is `0 1`.
- **Row 3** The traversal visits 2 nodes. Its first record is `0 0`.

### 781. Initialize a list

**Method 1 · Direct**  
Work estimate O(n).

1. Allocate all nodes first.
2. Start from an empty head and place each node before it.

```python
def direct(s):
    v,n = array(s)
    nodes = collect(Node(x) for x in v)
    head = None
    for node in nodes:
        node.next = head
        head = node
    return rows([0,collect(walk(head))])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start with an empty list.
2. Create and prepend each node immediately, avoiding a second array of nodes.

```python
def improved(s):
    v,n = array(s)
    head = None
    for x in v:
        node = Node(x)
        node.next = head
        head = node
    return rows([0,collect(walk(head))])

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first value is `5`.
- **Row 3** The traversal visits 3 nodes. Its first value is `2`.

### 782. Generic node

**Method 1 · Direct**  
Work estimate O(1).

1. Build a one-element list with the general linking routine.
2. Read the node and check that the successor is empty.

```python
def direct(s):
    value = s
    node,tail = link([value])
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Construct the node directly.
2. Read its fields and check the initial next reference.

```python
def improved(s):
    value = s
    node = Node(value)
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(improved)
```

**First three examples explained**

- **Row 1** A single node stores `X`. Its successor is `NULL`.
- **Row 2** A single node stores `0`. Its successor is `NULL`.
- **Row 3** A single node stores `Red fox`. Its successor is `NULL`.

### 783. Fraction node

**Method 1 · Direct**  
Work estimate O(1).

1. Build a one-element list with the general linking routine.
2. Read the node and check that the successor is empty.

```python
def direct(s):
    p,q = read(s)
    value = reduce_pair(p,q,True)
    node,tail = link([value])
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Construct the node directly.
2. Read its fields and check the initial next reference.

```python
def improved(s):
    p,q = read(s)
    value = reduce_pair(p,q,True)
    node = Node(value)
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(improved)
```

**First three examples explained**

- **Row 1** A single node stores `0 1`. Its successor is `NULL`.
- **Row 2** A single node stores `-3 4`. Its successor is `NULL`.
- **Row 3** A single node stores `-3 4`. Its successor is `NULL`.

### L01. Insert at the front

**Method 1 · Direct**  
Work estimate O(n).

1. Copy the linked values to an array.
2. Insert after k existing items, rebuild the chain and print it.

```python
def direct(s):
    data,arg = last(s)
    v,n = array(data)
    head,tail = link(v)
    x = number(arg)
    k = 0
    copy = edit(collect(walk(head)),k,"INS",x,False)
    head,tail = link(copy)
    return collect(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Create one node.
2. Attach it at the requested end using the existing head or tail.

```python
def improved(s):
    data,arg = last(s)
    v,n = array(data)
    head,tail = link(v)
    x = number(arg)
    k = 0
    node = Node(x)
    node.next = head
    head = node
    return collect(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The inserted node occupies position 1 in the new list of length 1.
- **Row 2** The inserted node occupies position 1 in the new list of length 2.
- **Row 3** The inserted node occupies position 1 in the new list of length 3.

### 784. Traverse the list

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v,n = array(s)
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return collect(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v,n = array(s)
    head,tail = link(v)
    return collect(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first value is `5`.
- **Row 3** The traversal visits 3 nodes. Its first value is `2`.

### 785. List of fractions

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v = []
    for line in s.splitlines()[1:]:
        p,q = read(line)
        v.append(reduce_pair(p,q,True))
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return rows(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v = []
    for line in s.splitlines()[1:]:
        p,q = read(line)
        v.append(reduce_pair(p,q,True))
    head,tail = link(v)
    return rows(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first record is `1 2`.
- **Row 3** The traversal visits 2 nodes. Its first record is `1 2`.

### 786. Read a linked list

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v,n = array(s)
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return collect(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v,n = array(s)
    head,tail = link(v)
    return collect(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first value is `5`.
- **Row 3** The traversal visits 3 nodes. Its first value is `2`.

### 787. List and total

**Method 1 · Direct**  
Work estimate O(n).

1. Traverse once to collect values.
2. Traverse a second time for the total.

```python
def direct(s):
    v,n = array(s)
    head,tail = link(v)
    out = collect(walk(head))
    return rows([out,total(walk(head))])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Append the current value to the output.
2. Add it to the running sum before following the next link.

```python
def improved(s):
    v,n = array(s)
    head,tail = link(v)
    out,ans = [],0
    for x in walk(head):
        out.append(x)
        ans += x
    return rows([out,ans])

run(improved)
```

**First three examples explained**

- **Row 1** The empty list has sum zero.
- **Row 2** The node values `5` sum to 5.
- **Row 3** The node values `2 -1 2` sum to 3.

### 788. Empty list

**Method 1 · Direct**  
Work estimate O(n).

1. Walk the chain and count nodes.
2. Test whether the count is zero.

```python
def direct(s):
    v,n = array(s)
    head,tail = link(v)
    return size(walk(head)) == 0

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1) after construction.

1. Look only at the head after construction.
2. An empty head means there is no first node.

```python
def improved(s):
    v,n = array(s)
    head,tail = link(v)
    return head is None

run(improved)
```

**First three examples explained**

- **Row 1** There is no head node.
- **Row 2** There is a head node and the length is 1.
- **Row 3** There is a head node and the length is 3.

### 789. Insert at the end

**Method 1 · Direct**  
Work estimate O(n).

1. Copy the linked values to an array.
2. Insert after k existing items, rebuild the chain and print it.

```python
def direct(s):
    data,arg = last(s)
    v,n = array(data)
    head,tail = link(v)
    x = number(arg)
    k = n
    copy = edit(collect(walk(head)),k,"INS",x,False)
    head,tail = link(copy)
    return collect(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Create one node.
2. Attach it at the requested end using the existing head or tail.

```python
def improved(s):
    data,arg = last(s)
    v,n = array(data)
    head,tail = link(v)
    x = number(arg)
    k = n
    node = Node(x)
    if tail:
        tail.next = node
    else:
        head = node
    return collect(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The inserted node occupies position 1 in the new list of length 1.
- **Row 2** The inserted node occupies position 2 in the new list of length 2.
- **Row 3** The inserted node occupies position 3 in the new list of length 3.

### 790. Insert after a node

**Method 1 · Direct**  
Work estimate O(n).

1. Copy the linked values to an array.
2. Insert after k existing items, rebuild the chain and print it.

```python
def direct(s):
    data,arg = last(s)
    v,n = array(data)
    head,tail = link(v)
    k,x = read(arg)
    copy = edit(collect(walk(head)),k,"INS",x,False)
    head,tail = link(copy)
    return collect(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Create one node.
2. Find its predecessor, preserve the old successor and redirect the link.
3. Handle insertion at the head separately.

```python
def improved(s):
    data,arg = last(s)
    v,n = array(data)
    head,tail = link(v)
    k,x = read(arg)
    node = Node(x)
    if k == 0:
        node.next = head
        head = node
    else:
        prev = head
        for j in span(1,k-1):
            prev = prev.next
        node.next = prev.next
        prev.next = node
    return collect(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The inserted node occupies position 2 in the new list of length 2.
- **Row 2** The inserted node occupies position 3 in the new list of length 3.
- **Row 3** The inserted node occupies position 3 in the new list of length 4.

### 791. Insert before a node

**Method 1 · Direct**  
Work estimate O(n).

1. Copy the linked values to an array.
2. Insert after k existing items, rebuild the chain and print it.

```python
def direct(s):
    data,arg = last(s)
    v,n = array(data)
    head,tail = link(v)
    k,x = read(arg)
    k -= 1
    copy = edit(collect(walk(head)),k,"INS",x,False)
    head,tail = link(copy)
    return collect(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Create one node.
2. Find its predecessor, preserve the old successor and redirect the link.
3. Handle insertion at the head separately.

```python
def improved(s):
    data,arg = last(s)
    v,n = array(data)
    head,tail = link(v)
    k,x = read(arg)
    k -= 1
    node = Node(x)
    if k == 0:
        node.next = head
        head = node
    else:
        prev = head
        for j in span(1,k-1):
            prev = prev.next
        node.next = prev.next
        prev.next = node
    return collect(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The inserted node occupies position 1 in the new list of length 2.
- **Row 2** The inserted node occupies position 2 in the new list of length 3.
- **Row 3** The inserted node occupies position 2 in the new list of length 4.

### 792. Remove the head

**Method 1 · Direct**  
Work estimate O(n).

1. Copy the list and save the first item.
2. Rebuild from the remaining values.

```python
def direct(s):
    v,n = array(s)
    head,tail = link(v)
    if not head:
        return rows(["NONE","EMPTY"])
    out = collect(walk(head))
    head,tail = link(out[1:])
    return rows([out[0],collect(walk(head))])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1) for removal.

1. Save the current head.
2. Advance the head to its successor and detach the removed node.

```python
def improved(s):
    v,n = array(s)
    head,tail = link(v)
    if not head:
        return rows(["NONE","EMPTY"])
    old = head
    head = head.next
    old.next = None
    return rows([old.value,collect(walk(head))])

run(improved)
```

**First three examples explained**

- **Row 1** No head exists, so there is no removed value.
- **Row 2** Removing the head leaves 0 nodes.
- **Row 3** Removing the head leaves 2 nodes.

### 793. Linked integers

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v,n = array(s)
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return collect(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v,n = array(s)
    head,tail = link(v)
    return collect(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first value is `5`.
- **Row 3** The traversal visits 3 nodes. Its first value is `2`.

### 794. Linked decimals

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v,n = array(s)
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return collect(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v,n = array(s)
    head,tail = link(v)
    return collect(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first value is `1.5`.
- **Row 3** The traversal visits 3 nodes. Its first value is `-1.5`.

### 795. List of plane points

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v = []
    for line in s.splitlines()[1:]:
        v.append(read(line))
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return rows(walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v = []
    for line in s.splitlines()[1:]:
        v.append(read(line))
    head,tail = link(v)
    return rows(walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first record is `0 0`.
- **Row 3** The traversal visits 2 nodes. Its first record is `1.5 0`.

### 796. Student list

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v = []
    for line in s.splitlines()[1:]:
        v.append(line.split(";"))
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return rows(";".join(fields) for fields in walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v = []
    for line in s.splitlines()[1:]:
        v.append(line.split(";"))
    head,tail = link(v)
    return rows(";".join(fields) for fields in walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first record is `An;0;0;0`.
- **Row 3** The traversal visits 2 nodes. Its first record is `Le Mai;8;9;8.5`.

### 797. Applicant list

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v = []
    for line in s.splitlines()[1:]:
        v.append(line.split(";"))
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return rows(";".join(fields) for fields in walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v = []
    for line in s.splitlines()[1:]:
        v.append(line.split(";"))
    head,tail = link(v)
    return rows(";".join(fields) for fields in walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first record is `A;An;0;0;0;0`.
- **Row 3** The traversal visits 2 nodes. Its first record is `T1;Mai Anh;7.5;8;9;24.5`.

### 798. Room list

**Method 1 · Direct**  
Work estimate O(n).

1. Read the values in reverse order.
2. Prepend each new node and traverse from the final head.

```python
def direct(s):
    v = []
    for line in s.splitlines()[1:]:
        v.append(line.split(";"))
    head = None
    for x in rev(v):
        node = Node(x)
        node.next = head
        head = node
    return rows(";".join(fields) for fields in walk(head))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Remember the last node.
2. Append each new value in input order and follow next links for output.

```python
def improved(s):
    v = []
    for line in s.splitlines()[1:]:
        v.append(line.split(";"))
    head,tail = link(v)
    return rows(";".join(fields) for fields in walk(head))

run(improved)
```

**First three examples explained**

- **Row 1** The count is zero, so there is no node to display.
- **Row 2** The traversal visits 1 node. Its first record is `R;A;0;1;0`.
- **Row 3** The traversal visits 2 nodes. Its first record is `A12;Twin;25.5;2;1`.

### 799. Complex node

**Method 1 · Direct**  
Work estimate O(1).

1. Build a one-element list with the general linking routine.
2. Read the node and check that the successor is empty.

```python
def direct(s):
    value = read(s)
    node,tail = link([value])
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Construct the node directly.
2. Read its fields and check the initial next reference.

```python
def improved(s):
    value = read(s)
    node = Node(value)
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(improved)
```

**First three examples explained**

- **Row 1** A single node stores `0 0`. Its successor is `NULL`.
- **Row 2** A single node stores `0 -2`. Its successor is `NULL`.
- **Row 3** A single node stores `1.5 3`. Its successor is `NULL`.

### 800. Integer node

**Method 1 · Direct**  
Work estimate O(1).

1. Build a one-element list with the general linking routine.
2. Read the node and check that the successor is empty.

```python
def direct(s):
    value = read(s)
    node,tail = link([value])
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Construct the node directly.
2. Read its fields and check the initial next reference.

```python
def improved(s):
    value = read(s)
    node = Node(value)
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(improved)
```

**First three examples explained**

- **Row 1** A single node stores `0`. Its successor is `NULL`.
- **Row 2** A single node stores `-1`. Its successor is `NULL`.
- **Row 3** A single node stores `1000000000`. Its successor is `NULL`.

### 801. Decimal node

**Method 1 · Direct**  
Work estimate O(1).

1. Build a one-element list with the general linking routine.
2. Read the node and check that the successor is empty.

```python
def direct(s):
    value = read(s)
    node,tail = link([value])
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Construct the node directly.
2. Read its fields and check the initial next reference.

```python
def improved(s):
    value = read(s)
    node = Node(value)
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(improved)
```

**First three examples explained**

- **Row 1** A single node stores `0`. Its successor is `NULL`.
- **Row 2** A single node stores `-1.25`. Its successor is `NULL`.
- **Row 3** A single node stores `1000000`. Its successor is `NULL`.

### 802. Point node

**Method 1 · Direct**  
Work estimate O(1).

1. Build a one-element list with the general linking routine.
2. Read the node and check that the successor is empty.

```python
def direct(s):
    value = read(s)
    node,tail = link([value])
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Construct the node directly.
2. Read its fields and check the initial next reference.

```python
def improved(s):
    value = read(s)
    node = Node(value)
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(improved)
```

**First three examples explained**

- **Row 1** A single node stores `0 0`. Its successor is `NULL`.
- **Row 2** A single node stores `-2 0`. Its successor is `NULL`.
- **Row 3** A single node stores `1.5 -3`. Its successor is `NULL`.

### 803. Student node

**Method 1 · Direct**  
Work estimate O(1).

1. Build a one-element list with the general linking routine.
2. Read the node and check that the successor is empty.

```python
def direct(s):
    value = s.split(";")
    node,tail = link([value])
    return rows([";".join(node.value),"NULL" if node.next is None else "LINKED"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Construct the node directly.
2. Read its fields and check the initial next reference.

```python
def improved(s):
    value = s.split(";")
    node = Node(value)
    return rows([";".join(node.value),"NULL" if node.next is None else "LINKED"])

run(improved)
```

**First three examples explained**

- **Row 1** A single node stores `An;0;0;0`. Its successor is `NULL`.
- **Row 2** A single node stores `Le Mai;8;9;8.5`. Its successor is `NULL`.
- **Row 3** A single node stores `Hoa;10;10;10`. Its successor is `NULL`.

### 804. Applicant node

**Method 1 · Direct**  
Work estimate O(1).

1. Build a one-element list with the general linking routine.
2. Read the node and check that the successor is empty.

```python
def direct(s):
    value = s.split(";")
    node,tail = link([value])
    return rows([";".join(node.value),"NULL" if node.next is None else "LINKED"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Construct the node directly.
2. Read its fields and check the initial next reference.

```python
def improved(s):
    value = s.split(";")
    node = Node(value)
    return rows([";".join(node.value),"NULL" if node.next is None else "LINKED"])

run(improved)
```

**First three examples explained**

- **Row 1** A single node stores `A;An;0;0;0;0`. Its successor is `NULL`.
- **Row 2** A single node stores `T1;Mai Anh;7.5;8;9;24.5`. Its successor is `NULL`.
- **Row 3** A single node stores `X1234;Giang;10;10;10;30`. Its successor is `NULL`.

### 805. Room node

**Method 1 · Direct**  
Work estimate O(1).

1. Build a one-element list with the general linking routine.
2. Read the node and check that the successor is empty.

```python
def direct(s):
    value = s.split(";")
    node,tail = link([value])
    return rows([";".join(node.value),"NULL" if node.next is None else "LINKED"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Construct the node directly.
2. Read its fields and check the initial next reference.

```python
def improved(s):
    value = s.split(";")
    node = Node(value)
    return rows([";".join(node.value),"NULL" if node.next is None else "LINKED"])

run(improved)
```

**First three examples explained**

- **Row 1** A single node stores `R;A;0;1;0`. Its successor is `NULL`.
- **Row 2** A single node stores `A12;Twin;25.5;2;1`. Its successor is `NULL`.
- **Row 3** A single node stores `R1234;Hall;400;100;0`. Its successor is `NULL`.

### 806. Circle node

**Method 1 · Direct**  
Work estimate O(1).

1. Build a one-element list with the general linking routine.
2. Read the node and check that the successor is empty.

```python
def direct(s):
    value = read(s)
    node,tail = link([value])
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Construct the node directly.
2. Read its fields and check the initial next reference.

```python
def improved(s):
    value = read(s)
    node = Node(value)
    return rows([node.value,"NULL" if node.next is None else "LINKED"])

run(improved)
```

**First three examples explained**

- **Row 1** A single node stores `0 0 1`. Its successor is `NULL`.
- **Row 2** A single node stores `-1 3 2`. Its successor is `NULL`.
- **Row 3** A single node stores `1.5 -2 0.5`. Its successor is `NULL`.

## Unit 13. String functions

[Contents](#contents) · [Shared setup](#shared-setup)

### S01. STRLEN

**Method 1 · Direct**  
Work estimate O(L).

1. Copy the characters to a separate list.
2. Count the list entries.

```python
def direct(s):
    v = collect(s)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Read each character once.
2. Increment a counter without storing a copy.

```python
def improved(s):
    return size(s)

run(improved)
```

**First three examples explained**

- **Row 1** The character count is 1, including 0 spaces.
- **Row 2** The character count is 3, including 1 spaces.
- **Row 3** The character count is 10, including 1 spaces.

### S02. STRCPY

**Method 1 · Direct**  
Work estimate O(L²) worst case.

1. Start with empty text and append one character at a time.
2. Repeated concatenation may copy every earlier character.

```python
def direct(s):
    out = ""
    for part in [s]:
        for c in part:
            out = out+c
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Collect the characters in one pass.
2. Write the buffer as a single string, preserving all whitespace.

```python
def improved(s):
    v = []
    for part in [s]:
        for c in part:
            v.append(c)
    return "".join(v)

run(improved)
```

**First three examples explained**

- **Row 1** The character count is 1, including 0 spaces.
- **Row 2** The character count is 3, including 1 spaces.
- **Row 3** The character count is 10, including 1 spaces.

### S03. STRCMP

**Method 1 · Direct**  
Work estimate O(L).

1. Count both strings first.
2. Compare corresponding characters and break a prefix tie by length.

```python
def direct(s):
    a,b = s.splitlines()
    m,n = size(a),size(b)
    for j in span(0,low(m,n)-1):
        if a[j] != b[j]:
            return 1 if a[j] > b[j] else -1
    return sign(m-n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Count only the second string.
2. Stop on the first different character or the end of a string.

```python
def improved(s):
    a,b = s.splitlines()
    n = size(b)
    i = 0
    for x in a:
        if i == n:
            return 1
        y = b[i]
        if x != y:
            return 1 if x > y else -1
        i += 1
    return sign(i-n)

run(improved)
```

**First three examples explained**

- **Row 1** The first difference is at position 1, comparing `Z` with `a`.
- **Row 2** The two strings have equal lengths and every corresponding character matches under the comparison rule.
- **Row 3** The shorter string is a prefix and therefore comes first.

### S04. STRICMP

**Method 1 · Direct**  
Work estimate O(L).

1. Convert both strings to lowercase first.
2. Compare corresponding characters and break a prefix tie by length.

```python
def direct(s):
    a,b = s.splitlines()
    a = convert(a,UPPER,LOWER,False)
    b = convert(b,UPPER,LOWER,False)
    m,n = size(a),size(b)
    for j in span(0,low(m,n)-1):
        if a[j] != b[j]:
            return 1 if a[j] > b[j] else -1
    return sign(m-n)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Count only the second string.
2. Convert each inspected character on demand.
3. Stop on the first different character or the end of a string.

```python
def improved(s):
    a,b = s.splitlines()
    n = size(b)
    table = mapping(UPPER,LOWER)
    i = 0
    for x in a:
        if i == n:
            return 1
        y = b[i]
        if x in table:
            x = table[x]
        if y in table:
            y = table[y]
        if x != y:
            return 1 if x > y else -1
        i += 1
    return sign(i-n)

run(improved)
```

**First three examples explained**

- **Row 1** The two strings have equal lengths and every corresponding character matches under the comparison rule.
- **Row 2** The shorter string is a prefix and therefore comes first.
- **Row 3** The first difference is at position 1, comparing `z` with `b`.

### S05. STRCAT

**Method 1 · Direct**  
Work estimate O(L²) worst case.

1. Start with empty text and append one character at a time.
2. Repeated concatenation may copy every earlier character.

```python
def direct(s):
    a,b = s.splitlines()
    out = ""
    for part in [a,b]:
        for c in part:
            out = out+c
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Collect the characters in one pass.
2. Write the buffer as a single string, preserving all whitespace.

```python
def improved(s):
    a,b = s.splitlines()
    v = []
    for part in [a,b]:
        for c in part:
            v.append(c)
    return "".join(v)

run(improved)
```

**First three examples explained**

- **Row 1** Lengths 1 and 1 give a combined length of 2.
- **Row 2** Lengths 11 and 1 give a combined length of 12.
- **Row 3** Lengths 3 and 1 give a combined length of 4.

### S06. STRLWR

**Method 1 · Direct**  
Work estimate O(26L).

1. Look through the 26 source letters for each character.
2. Substitute its counterpart if found and copy everything else.

```python
def direct(s):
    return convert(s,UPPER,LOWER,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L + 26).

1. Build a conversion table once.
2. Use one lookup per character, preserving other characters and line breaks.

```python
def improved(s):
    return convert(s,UPPER,LOWER,True)

run(improved)
```

**First three examples explained**

- **Row 1** The case conversion changes 3 of 3 characters.
- **Row 2** The case conversion changes 0 of 3 characters.
- **Row 3** The case conversion changes 1 of 5 characters.

### S07. STRUPR

**Method 1 · Direct**  
Work estimate O(26L).

1. Look through the 26 source letters for each character.
2. Substitute its counterpart if found and copy everything else.

```python
def direct(s):
    return convert(s,LOWER,UPPER,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L + 26).

1. Build a conversion table once.
2. Use one lookup per character, preserving other characters and line breaks.

```python
def improved(s):
    return convert(s,LOWER,UPPER,True)

run(improved)
```

**First three examples explained**

- **Row 1** The case conversion changes 3 of 3 characters.
- **Row 2** The case conversion changes 0 of 3 characters.
- **Row 3** The case conversion changes 1 of 5 characters.

### S08. SUBSTR

**Method 1 · Direct**  
Work estimate O(L).

1. Scan the full string while counting positions.
2. Keep characters in the requested interval.

```python
def direct(s):
    text,arg = last(s)
    p,k = read(arg)
    v = []
    i = 0
    for c in text:
        i += 1
        if p <= i < p+k:
            v.append(c)
    return "".join(v) or "EMPTY"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(k + 1).

1. Start directly at the zero-based offset.
2. Stop after k characters or when the next position is empty.

```python
def improved(s):
    text,arg = last(s)
    p,k = read(arg)
    v = []
    for j in span(p-1,p+k-2):
        if not text[j:j+1]:
            break
        v.append(text[j])
    return "".join(v) or "EMPTY"

run(improved)
```

**First three examples explained**

- **Row 1** The requested start is 1. The result contains 0 characters.
- **Row 2** The requested start is 4. The result contains 0 characters.
- **Row 3** The requested start is 2. The result contains 2 characters.

### S09. STRSTR

**Method 1 · Direct**  
Work estimate O(Lm).

1. Try each starting position.
2. Compare consecutive characters until the whole pattern matches or a mismatch occurs.

```python
def direct(s):
    text,p = s.splitlines()
    return naive(text,p)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L + m).

1. Record the reusable prefix lengths of the pattern.
2. On a mismatch, fall back to the longest compatible prefix without rereading the text.

```python
def improved(s):
    text,p = s.splitlines()
    return kmp(text,p,failure(p))

run(improved)
```

**First three examples explained**

- **Row 1** Both strings coincide, so the first start is 1.
- **Row 2** The occurrences in banana start at 2 and 4, so the first is 2.
- **Row 3** A two-character pattern cannot fit in one character.

### S10. STRREV

**Method 1 · Direct**  
Work estimate O(L²).

1. Prepend the next character to the current answer.
2. Each step copies the earlier result.

```python
def direct(s):
    v = ""
    for c in s:
        v = c+v
    return v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Read characters from the end into a buffer.
2. Write the buffer in one pass.

```python
def improved(s):
    return "".join(rev(s))

run(improved)
```

**First three examples explained**

- **Row 1** The last character `q` becomes the first. The output length remains 1.
- **Row 2** The last character `a` becomes the first. The output length remains 3.
- **Row 3** The last character `2` becomes the first. The output length remains 5.

### S11. ATOI

**Method 1 · Direct**  
Work estimate O(10L).

1. Multiply the current magnitude by ten.
2. Count up to each new digit using the string of digits and restore the sign at the end.

```python
def direct(s):
    return decimal_text(s,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Map each digit to its value once.
2. Accumulate in base ten and apply the sign to the final magnitude.

```python
def improved(s):
    return decimal_text(s,True)

run(improved)
```

**First three examples explained**

- **Row 1** The minus sign has no effect on zero.
- **Row 2** The plus sign and leading zeros leave 42.
- **Row 3** The negative sign is retained for 19.

### S12. ATOF

**Method 1 · Direct**  
Work estimate O(10L).

1. Multiply the current magnitude by ten.
2. Count up to each new digit using the string of digits and restore the sign at the end.
3. Keep the decimal scale for fractional digits.

```python
def direct(s):
    return decimal_text(s,False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Map each digit to its value once.
2. Accumulate in base ten and apply the sign to the final magnitude.
3. Keep the decimal scale for fractional digits.

```python
def improved(s):
    return decimal_text(s,True)

run(improved)
```

**First three examples explained**

- **Row 1** Negative zero normalizes to zero.
- **Row 2** The leading zeros and final fractional zeros are omitted.
- **Row 3** The last fractional digit represents one millionth.

### S13. ITOA

**Method 1 · Direct**  
Work estimate O(d²).

1. Extract the units digit with a remainder.
2. Prepend its character each time and restore the sign.

```python
def direct(s):
    n = number(s)
    x = mag(n)
    if x == 0:
        return "0"
    v = ""
    while x:
        v = DIGIT[x%10]+v
        x //= 10
    return "-"+v if n < 0 else v

run(direct)
```

**Method 2 · Improved**  
Work estimate O(d).

1. Append each extracted digit and any sign to a buffer.
2. Reverse the buffer once.

```python
def improved(s):
    n = number(s)
    x = mag(n)
    if x == 0:
        return "0"
    v = []
    while x:
        v.append(DIGIT[x%10])
        x //= 10
    if n < 0:
        v.append("-")
    return "".join(rev(v))

run(improved)
```

**First three examples explained**

- **Row 1** There are 1 digits. No sign is printed.
- **Row 2** There are 10 digits. A minus sign precedes them.
- **Row 3** There are 5 digits. No sign is printed.

## Unit 14. Text files and data processing

[Contents](#contents) · [Shared setup](#shared-setup)

### F01. Display a file

**Method 1 · Direct**  
Work estimate O(L²) worst case.

1. Start with empty text and append one character at a time.
2. Repeated concatenation may copy every earlier character.

```python
def direct(s):
    out = ""
    for part in [s]:
        for c in part:
            out = out+c
    return out or "EMPTY"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Collect the characters in one pass.
2. Write the buffer as a single string, preserving all whitespace.

```python
def improved(s):
    v = []
    for part in [s]:
        for c in part:
            v.append(c)
    return "".join(v) or "EMPTY"

run(improved)
```

**First three examples explained**

- **Row 1** An empty file contains no lines or characters.
- **Row 2** All 7 characters are preserved, including 0 internal line breaks.
- **Row 3** All 8 characters are preserved, including 1 internal line breaks.

### F02. Copy a file

**Method 1 · Direct**  
Work estimate O(L²) worst case.

1. Start with empty text and append one character at a time.
2. Repeated concatenation may copy every earlier character.

```python
def direct(s):
    out = ""
    for part in [s]:
        for c in part:
            out = out+c
    return out or "EMPTY"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Collect the characters in one pass.
2. Write the buffer as a single string, preserving all whitespace.

```python
def improved(s):
    v = []
    for part in [s]:
        for c in part:
            v.append(c)
    return "".join(v) or "EMPTY"

run(improved)
```

**First three examples explained**

- **Row 1** An empty file contains no lines or characters.
- **Row 2** All 7 characters are preserved, including 0 internal line breaks.
- **Row 3** All 8 characters are preserved, including 1 internal line breaks.

### F03. Uppercase a file

**Method 1 · Direct**  
Work estimate O(26L).

1. Look through the 26 source letters for each character.
2. Substitute its counterpart if found and copy everything else.

```python
def direct(s):
    return convert(s,LOWER,UPPER,False) or "EMPTY"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L + 26).

1. Build a conversion table once.
2. Use one lookup per character, preserving other characters and line breaks.

```python
def improved(s):
    return convert(s,LOWER,UPPER,True) or "EMPTY"

run(improved)
```

**First three examples explained**

- **Row 1** An empty file contains no lines or characters.
- **Row 2** Exactly 4 characters change case. The line boundaries stay fixed.
- **Row 3** Exactly 2 characters change case. The line boundaries stay fixed.

### F04. Display uppercase

**Method 1 · Direct**  
Work estimate O(26L).

1. Look through the 26 source letters for each character.
2. Substitute its counterpart if found and copy everything else.

```python
def direct(s):
    return convert(s,LOWER,UPPER,False) or "EMPTY"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L + 26).

1. Build a conversion table once.
2. Use one lookup per character, preserving other characters and line breaks.

```python
def improved(s):
    return convert(s,LOWER,UPPER,True) or "EMPTY"

run(improved)
```

**First three examples explained**

- **Row 1** An empty file contains no lines or characters.
- **Row 2** Exactly 4 characters change case. The line boundaries stay fixed.
- **Row 3** Exactly 2 characters change case. The line boundaries stay fixed.

### F05. File status

**Method 1 · Direct**  
Work estimate O(L).

1. Read every line.
2. Inspect the status and check for any following data.

```python
def direct(s):
    lines = s.splitlines()
    if lines[0] == "MISSING":
        return "MISSING"
    return "DATA" if size(lines) > 1 else "EMPTY"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1).

1. Read the status prefix.
2. For a present file, inspect the first character after the status line.

```python
def improved(s):
    if s[:7] == "MISSING":
        return "MISSING"
    if s[8:9]:
        return "DATA"
    return "EMPTY"

run(improved)
```

**First three examples explained**

- **Row 1** No file is present.
- **Row 2** The file exists but contains zero characters.
- **Row 3** At least one character follows the status line.

### F06. Read an array

**Method 1 · Direct**  
Work estimate O(n).

1. Read the length and values.
2. Copy each value into a second list for output.

```python
def direct(s):
    v,n = array(s)
    out = []
    for x in v:
        out.append(x)
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(1) after reading.

1. The parser already provides the values in order.
2. Return that list directly.

```python
def improved(s):
    v,n = array(s)
    return v

run(improved)
```

**First three examples explained**

- **Row 1** No node or entry can be printed, so the empty sequence marker applies.
- **Row 2** The output traversal visits 1 entry.
- **Row 3** The output traversal visits 3 entries. It begins at 2 and ends at 2.

### F07. Letter count

**Method 1 · Direct**  
Work estimate O(L).

1. Collect all characters in either English alphabet range.
2. Count the resulting list.

```python
def direct(s):
    v = []
    for c in s:
        if letter(c):
            v.append(c)
    return size(v)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Test each character once.
2. Increment only for a letter without copying it.

```python
def improved(s):
    return count_flags(letter(c) for c in s)

run(improved)
```

**First three examples explained**

- **Row 1** An empty file contains no lines or characters.
- **Row 2** 0 of 4 characters are English letters.
- **Row 3** 4 of 7 characters are English letters.

### F08. Line count

**Method 1 · Direct**  
Work estimate O(L).

1. Separate lines at every line feed.
2. Count the parts, including empty internal ones.

```python
def direct(s):
    if not s:
        return 0
    return size(s.split("\n"))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Use one line for nonempty input.
2. Add one for each line feed after removing the optional file terminator.

```python
def improved(s):
    if not s:
        return 0
    return 1+count_flags(c == "\n" for c in s)

run(improved)
```

**First three examples explained**

- **Row 1** An empty file contains no lines or characters.
- **Row 2** The file has 0 internal line breaks, giving 1 lines.
- **Row 3** The file has 2 internal line breaks, giving 3 lines.

### F09. Word count

**Method 1 · Direct**  
Work estimate O(L).

1. Collect each consecutive run of letters.
2. Count the stored words.

```python
def direct(s):
    return size(collect(words(s)))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Remember whether the preceding character was a letter.
2. Count only transitions into a word.

```python
def improved(s):
    inside = False
    n = 0
    for c in s:
        if letter(c) and not inside:
            n += 1
        inside = letter(c)
    return n

run(improved)
```

**First three examples explained**

- **Row 1** An empty file contains no lines or characters.
- **Row 2** There are no runs of letters.
- **Row 3** The word runs are `go`, `go`, `Stop`.

### F10. Word frequency

**Method 1 · Direct**  
Work estimate O(L²).

1. Normalize the case and collect letter runs.
2. Recount each distinct word by a full scan and insert the keys into sorted order.

```python
def direct(s):
    v = collect(words(convert(s,UPPER,LOWER,True)))
    f = slow_counts(v)
    return rows([w,f[w]] for w in insertion(collect(f)))

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L + u log u) in word operations.

1. Increment one count per word.
2. Merge-sort only the distinct words and print their counts in order.

```python
def improved(s):
    v = collect(words(convert(s,UPPER,LOWER,True)))
    f = frequencies(v)
    return rows([w,f[w]] for w in merge_sort(collect(f)))

run(improved)
```

**First three examples explained**

- **Row 1** There are no letter runs.
- **Row 2** Both copies of Cat normalize to cat.
- **Row 3** The hyphen splits A-a into two copies of a, which sort before zoo.

### F11. Extract primes

**Method 1 · Direct**  
Work estimate O(n).

1. Check each position for the prime values task.
2. Save the test outcomes and read them again to produce the result.

```python
def direct(s):
    a,n = array(s)
    kept = []
    for j in span(0,n-1):
        x = a[j]
        kept.append(prime(x))
    out = []
    for j in span(0,n-1):
        if kept[j]:
            out.append(a[j])
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Check each entry as it is read from the array, without storing a separate list of test results.
2. Append the required value immediately, in original order.
3. Only the result list is needed.

```python
def improved(s):
    a,n = array(s)
    out = []
    for j in span(0,n-1):
        x = a[j]
        if prime(x):
            out.append(x)
    return out

run(improved)
```

**First three examples explained**

- **Row 1** No entry satisfies the condition. The specified result is `EMPTY`.
- **Row 2** Only position 1 qualifies. It holds 2.
- **Row 3** Positions 2, 3, 4, 5 qualify with values 3, 2, 3, 11, respectively.

### F12. Closest pair in a file

**Method 1 · Direct**  
Work estimate O(n²).

1. Compare every pair of positions.
2. On a smaller gap, clear the old answers.
3. Keep equal-gap pairs only once.

```python
def direct(s):
    a,n = array(s)
    if n < 2:
        return "NONE"
    gap = None
    picked = {}
    for j in span(0,n-2):
        for k in span(j+1,n-1):
            u,v = ordered_pair(a[j],a[k])
            if gap is None or v-u < gap:
                gap = v-u
                picked = {}
            if v-u == gap:
                picked[(u,v)] = True
    pairs = []
    for key in picked:
        pairs.append(key)
    pairs = merge_sort(pairs)
    return pairs[0]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n log n).

1. Sort the entries.
2. Only adjacent values can achieve the minimum gap, so compare neighbors in order and keep all tied pairs.

```python
def improved(s):
    a,n = array(s)
    if n < 2:
        return "NONE"
    gap = None
    picked = {}
    a = merge_sort(a)
    for j in span(0,n-2):
        k = j+1
        u,v = ordered_pair(a[j],a[k])
        if gap is None or v-u < gap:
            gap = v-u
            picked = {}
        if v-u == gap:
            picked[(u,v)] = True
    pairs = []
    for key in picked:
        pairs.append(key)
    return pairs[0]

run(improved)
```

**First three examples explained**

- **Row 1** There is only one position, so a pair is impossible.
- **Row 2** The ordered pair (3, 3) has the minimum gap 0.
- **Row 3** The ordered pair (1, 3) has the minimum gap 2.

### F13. Search file lines

**Method 1 · Direct**  
Work estimate O(Lm).

1. Try each line in order with a fresh comparison at every position.
2. Return the first matching line and column.

```python
def direct(s):
    lines = s.split("\n")
    p = lines[0]
    for i in span(1,size(lines)-1):
        j = naive(lines[i],p)
        if j > 0:
            return [i,j]
    return "NONE"

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L + m).

1. Build one prefix table for the pattern.
2. Reuse it on every line and stop at the first match.

```python
def improved(s):
    lines = s.split("\n")
    p = lines[0]
    table = failure(p)
    for i in span(1,size(lines)-1):
        j = kmp(lines[i],p,table)
        if j > 0:
            return [i,j]
    return "NONE"

run(improved)
```

**First three examples explained**

- **Row 1** The pattern is case-sensitive.
- **Row 2** The first occurrence of ana in banana begins at column 2.
- **Row 3** The empty first line still counts, so the match is on line 2.

### F14. Smallest positive

**Method 1 · Direct**  
Work estimate O(n).

1. Store only positive entries.
2. Take their minimum or report NONE when none qualify.

```python
def direct(s):
    v,n = array(s)
    return extreme(collect(x for x in v if x > 0),False)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Keep the least positive value seen.
2. Replace it on a smaller positive entry and test whether a candidate exists.

```python
def improved(s):
    v,n = array(s)
    best = None
    for x in v:
        if x > 0 and (best is None or x < best):
            best = x
    return "NONE" if best is None else best

run(improved)
```

**First three examples explained**

- **Row 1** There is no positive candidate.
- **Row 2** The selected value is 1.5.
- **Row 3** The selected value is 0.1.

### F15. Maximum in a file

**Method 1 · Direct**  
Work estimate O(n).

1. Store a candidate for each entry.
2. From the saved candidates choose the largest score and return its value.

```python
def direct(s):
    a,n = array(s)
    candidates = []
    for j in span(0,n-1):
        x = a[j]
        candidates.append([x, x])
    if not candidates:
        return -1
    best, answer = candidates[0]
    for score, item in candidates:
        if score > best:
            best, answer = score, item
    return answer

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Track the largest qualifying score in one pass.
2. Replace the saved value only on a strict improvement to keep the earliest tie.

```python
def improved(s):
    a,n = array(s)
    best, answer = None, -1
    for j in span(0,n-1):
        x = a[j]
        score = x
        if best is None or score > best:
            best, answer = score, x
    return answer

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is -3 and first occurs at position 1.
- **Row 2** The selected value is 1.5 and first occurs at position 3.
- **Row 3** The selected value is 0.2 and first occurs at position 2.

### F16. Decimal total

**Method 1 · Direct**  
Work estimate O(n).

1. Start a list of prefix sums at zero.
2. Add an entry for each input and take the last one.

```python
def direct(s):
    v,n = array(s)
    partial = [0]
    for x in v:
        partial.append(partial[-1]+x)
    return partial[-1]

run(direct)
```

**Method 2 · Improved**  
Work estimate O(n).

1. Start a single accumulator at zero.
2. Add each number and discard the earlier partial sum.

```python
def improved(s):
    v,n = array(s)
    return total(v)

run(improved)
```

**First three examples explained**

- **Row 1** The selected value is -3, giving a total of -3.
- **Row 2** The selected values are -1, 0, 1.5, 1.5, giving a total of 2.
- **Row 3** The selected values are 0.1, 0.2, -0.3, giving a total of 0.

### F17. Write the first primes

**Method 1 · Direct**  
Work estimate O(V√V).

1. Test consecutive integers for divisibility up to their square roots.
2. Stop after n successful tests.

```python
def direct(s):
    n = number(s)
    out = []
    x,k = 2,0
    while k < n:
        if prime(x):
            out.append(x)
            k += 1
        x += 1
    return out

run(direct)
```

**Method 2 · Improved**  
Work estimate O(V log log V).

1. Mark composite multiples starting with each prime’s square.
2. Double the bound when necessary and stop after the nth prime.

```python
def improved(s):
    n = number(s)
    if n == 0:
        return []
    limit = 2
    while True:
        mark = sieve(limit)
        out = []
        k = 0
        for x in span(2,limit):
            if mark[x]:
                out.append(x)
                k += 1
                if k == n:
                    return out
        limit *= 2

run(improved)
```

**First three examples explained**

- **Row 1** Zero primes were requested.
- **Row 2** The list starts with 2 and its final prime is 2.
- **Row 3** The list starts with 2 and its final prime is 17.

### F18. Student file

**Method 1 · Direct**  
Work estimate O(L).

1. Store the names and two marks in a new list.
2. Compute and append the mean in a second pass.

```python
def direct(s):
    lines = s.splitlines()
    n = number(lines[0])
    students = []
    for j in span(1,n):
        students.append(lines[j].split(";"))
    out = []
    for name,a,b in students:
        avg = (number(a)+number(b))/2
        out.append(";".join([name,a,b,show(avg)]))
    return rows(out)

run(direct)
```

**Method 2 · Improved**  
Work estimate O(L).

1. Read one student record at a time.
2. Replace the line with its original fields and their mean, preserving the order.

```python
def improved(s):
    lines = s.splitlines()
    n = number(lines[0])
    for j in span(1,n):
        lines[j] = record(lines[j],"TNN","mean",True)
    return rows(lines[1:])

run(improved)
```

**First three examples explained**

- **Row 1** There are no student records to process.
- **Row 2** The first student has mean (0 + 0)/2 = 0.
- **Row 3** The first student has mean (8 + 9)/2 = 8.5.

## Shared setup

Copy this entire block once before a selected method. The routines are grouped by topic. They include all numerical, sorting, matrix, date, linked-list and text operations called by the methods. The functions at the end supply the numbered choices in exercise 118.

For typed records, `T` means text, `N` a number, `D` a calendar date and `H` a time of day. The methods assume valid input as specified in the exercise.

```python
# Reading and writing. The computational routines start below.
import sys
from fractions import Fraction as Q

def read(s):
    a = []
    for t in s.split():
        if "." in t:
            a.append(Q(t))
        else:
            a.append(int(t))
    return a

def number(s):
    return read(s)[0]

LARGE_INTEGER = 10**600

def show(x):
    if isinstance(x, bool):
        if x:
            return "1"
        return "0"
    if isinstance(x, (list, tuple)):
        fields = []
        for value in x:
            fields.append(show(value))
        return " ".join(fields) or "EMPTY"
    if isinstance(x, Q):
        sign = ""
        if x < 0:
            sign = "-"
            x = -x
        units = x.numerator*1000000//x.denominator
        rest = x.numerator*1000000% x.denominator
        if 2*rest > x.denominator or (2*rest == x.denominator and units%2):
            units += 1
        if units == 0:
            return "0"
        t = f"{units//1000000}.{units%1000000:06}"
        return sign + t.rstrip("0").rstrip(".")
    if isinstance(x, float):
        text = f"{x:.6f}".rstrip("0").rstrip(".")
        if text == "-0":
            return "0"
        return text
    if isinstance(x,int) and (x >= LARGE_INTEGER or x <= -(LARGE_INTEGER)):
        # Long products can exceed the interpreter’s decimal conversion limit.
        prefix = "-" if x < 0 else ""
        x = mag(x)
        chunks = []
        while x >= 1000000000:
            chunks.append(f"{x%1000000000:09}")
            x //= 1000000000
        return prefix+str(x)+"".join(rev(chunks))
    return str(x)

def rows(a):
    out = []
    for row in a:
        out.append(show(row))
    return "\n".join(out) or "EMPTY"

def run(f):
    text = sys.stdin.read().rstrip("\r\n")
    print(show(f(text)))

def matrix(s, square=False):
    fields = s.splitlines()
    dims = read(fields[0])
    m = dims[0]
    n = m
    if not square:
        n = dims[1]
    a = []
    for i in span(1, m):
        a.append(read(fields[i]))
    return a, m, n

def array(s):
    values = read(s)
    return values[1:], values[0]

def last(s):
    return s.rsplit("\n", 1)

# Counting, copying and arithmetic
def size(a):
    n = 0
    for x in a:
        n += 1
    return n

def span(first, last):
    while first <= last:
        yield first
        first += 1

def back(first, last):
    while first >= last:
        yield first
        first -= 1

def rev(a):
    b = []
    for i in back(size(a)-1, 0):
        b.append(a[i])
    return b

def mag(x):
    if x < 0:
        return -x
    return x

def sign(x):
    if x < 0:
        return -1
    if x > 0:
        return 1
    return 0

def low(a, b):
    if a < b:
        return a
    return b

def high(a, b):
    if a > b:
        return a
    return b

def total(a):
    v = 0
    for x in a:
        v += x
    return v

def multiply(x, n):
    v = 1
    for k in span(1, n):
        v *= x
    return v

def squared_power(x, n):
    v = 1
    while n > 0:
        if n % 2 == 1:
            v *= x
        x *= x
        n //= 2
    return v

def fact(n):
    v = 1
    for x in span(2, n):
        v *= x
    return v

def triangle(n):
    return n*(n+1)//2

def divisor(a, b):
    a, b = mag(a), mag(b)
    while b:
        a, b = b, a % b
    return a

def trial_divisor(a, b):
    a, b = mag(a), mag(b)
    if a*b == 0:
        return a+b
    best = 1
    d = 1
    while d*d <= low(a, b):
        if low(a,b) % d == 0:
            if a % d == 0 and b % d == 0:
                best = high(best,d)
            e = low(a, b)//d
            if a % e == 0 and b % e == 0:
                return e
        d += 1
    return best

def root_floor(n):
    left, right = 0, n
    while left <= right:
        mid = (left+right)//2
        if mid*mid > n:
            right = mid-1
        else:
            left = mid+1
    return right

def is_square(n):
    if n < 0:
        return False
    r = root_floor(n)
    return r*r == n

def prime(n):
    if n < 2:
        return False
    if n % 2 == 0:
        return n == 2
    d = 3
    while d*d <= n:
        if n % d == 0:
            return False
        d += 2
    return True

def sieve(n):
    mark = [True]*(n+1)
    mark[0] = False
    if n >= 1:
        mark[1] = False
    p = 2
    while p*p <= n:
        if mark[p]:
            j = p*p
            while j <= n:
                mark[j] = False
                j += p
        p += 1
    return mark

def proper_sum(n):
    if n < 2:
        return 0
    t, d = 1, 2
    while d*d <= n:
        if n % d == 0:
            t += d
            if d*d != n:
                t += n//d
        d += 1
    return t

def perfect(n):
    return n > 1 and proper_sum(n) == n

def factor_sum(n):
    if n < 2:
        return 0
    left, p, v = n, 2, 1
    while p*p <= left:
        term, subtotal = 1, 1
        while left % p == 0:
            term *= p
            subtotal += term
            left //= p
        v *= subtotal
        p += 1
    if left > 1:
        v *= left+1
    return v-n

def digits(x):
    x = mag(x)
    a = []
    if x == 0:
        return [0]
    while x > 0:
        a.append(x % 10)
        x //= 10
    return rev(a)

def first_digit(x):
    x = mag(x)
    while x > 9:
        x //= 10
    return x

def odd_digits(x):
    x = mag(x)
    if x == 0:
        return False
    while x:
        if x % 2 == 0:
            return False
        x //= 10
    return True

def mirror_number(n):
    v = 0
    while n > 0:
        v = 10*v+n%10
        n //= 10
    return v

def is_power(x, b):
    if x <= 0:
        return False
    while x % b == 0:
        x //= b
    return x == 1

def rounded(x):
    return sign(x)*((2*mag(x)+1)//2)

# Positive roots and trigonometric series
PI = 3.141592653589793

def root(x, k=2):
    if x == 0 or k == 1:
        return x
    scale = 1.0
    y = x*1.0
    step = squared_power(2.0, k)
    while y >= step:
        y /= step
        scale *= 2
    while y < 1:
        y *= step
        scale /= 2
    lo, hi = 1.0, 2.0
    for step_number in span(1, 55):
        mid = (lo+hi)/2
        if squared_power(mid, k) < y:
            lo = mid
        else:
            hi = mid
    return scale*(lo+hi)/2

def newton(x, k=2):
    if x == 0 or k == 1:
        return x
    step = squared_power(2.0, k)
    scale, y = 1.0, x*1.0
    while y >= step:
        y /= step
        scale *= 2
    while y < 1:
        y *= step
        scale /= 2
    g = 2.0
    for j in span(1, 120):
        t = ((k-1)*g + y/squared_power(g, k-1))/k
        if mag(t-g) <= 1e-15:
            return t*scale
        g = t
    return scale*g

def sine(x):
    x = (x+PI) % (2*PI)-PI
    term, answer, j = x, x, 2
    while mag(term) > 1e-16:
        term *= -x*x/(j*(j+1))
        answer += term
        j += 2
    return answer

def angle(c):
    lo, hi = 0.0, PI
    for step in span(1, 56):
        mid = (lo+hi)/2
        if sine(PI/2-mid) > c:
            lo = mid
        else:
            hi = mid
    return (lo+hi)/2

# Stable ordering without a library sort
def insertion(a):
    b = a[:]
    for i in span(1, size(b)-1):
        j, x = i, b[i]
        while j > 0 and b[j-1] > x:
            b[j] = b[j-1]
            j -= 1
        b[j] = x
    return b

def merge(a, b):
    i, j, c = 0, 0, []
    m, n = size(a), size(b)
    while i < m and j < n:
        if a[i] <= b[j]:
            c.append(a[i])
            i += 1
        else:
            c.append(b[j])
            j += 1
    return c+a[i:]+b[j:]

def merge_sort(a):
    n = size(a)
    if n < 2:
        return a[:]
    h = n//2
    return merge(merge_sort(a[:h]), merge_sort(a[h:]))

def frequencies(a):
    f = {}
    for x in a:
        if x not in f:
            f[x] = 0
        f[x] += 1
    return f

def extreme(a, largest):
    if not a:
        return "NONE"
    best = a[0]
    for x in a:
        if (largest and x > best) or (not largest and x < best):
            best = x
    return best

def adj(a, n, i):
    near = []
    if i > 0:
        near.append(a[i-1])
    if i+1 < n:
        near.append(a[i+1])
    return near

def peak(x, near, both):
    if not near:
        return False
    above, below = True, True
    for y in near:
        if x <= y:
            above = False
        if x >= y:
            below = False
    return above or (both and below)

def geo(values):
    # Keep the running product in [1, 2) and store its scale separately.
    n, p, k = 0, 1.0, 0
    for x in values:
        n += 1
        p *= x
        while p >= 2:
            p /= 2
            k += 1
        while p < 1:
            p *= 2
            k -= 1
    if n == 0:
        return "NONE"
    return 2.0**(k/n) * p**(1/n)


def ordered_pair(a, b):
    if a > b:
        return [b, a]
    return [a, b]

def linear(a, b):
    if a:
        return -b/a
    if b:
        return "NONE"
    return "ALL"

def system(a,b,c,d,e,f):
    det = a*e-b*d
    u, v = c*e-b*f, a*f-c*d
    if det != 0:
        return [u/det,v/det]
    if u or v or (a == b == d == e == 0 and (c or f)):
        return "NONE"
    return "MANY"

def classify(a,b,c):
    if a <= 0 or b <= 0 or a+b <= c:
        return "INVALID"
    return by_squares(a*a,b*b,c*c)

def by_squares(a,b,c):
    if a == b == c:
        return "EQUILATERAL"
    if a == b or b == c or a == c:
        if a+b == c:
            return "RIGHT_ISOSCELES"
        return "ISOSCELES"
    if a+b == c:
        return "RIGHT"
    return "SCALENE"

# Gregorian dates
def leap(y):
    return y%400 == 0 or (y%4 == 0 and y%100 != 0)

def month_days(m,y):
    if m == 2:
        if leap(y):
            return 29
        return 28
    if m == 4 or m == 6 or m == 9 or m == 11:
        return 30
    return 31

def move_day(d,m,y,step):
    d += step
    if d > month_days(m,y):
        d,m = 1,m+1
        if m > 12:
            m,y = 1,y+1
    if d < 1:
        m -= 1
        if m == 0:
            m,y = 12,y-1
        d = month_days(m,y)
    return [d,m,y]

def before_year(y):
    t = y-1
    return t*365+t//4-t//100+t//400

def day_in_year(d,m,y):
    prior = [0,31,59,90,120,151,181,212,243,273,304,334]
    d += prior[m-1]
    if m > 2 and leap(y):
        d += 1
    return d

def serial(v):
    d,m,y = v
    return before_year(y)+day_in_year(d,m,y)

def calendar_day(y,k):
    m = 1
    while k > month_days(m,y):
        k -= month_days(m,y)
        m += 1
    return [k,m,y]

def from_day(t, fast):
    y = 1
    if fast:
        end = 9999
        while y < end:
            m = (y+end+1)//2
            if before_year(m) < t:
                y = m
            else:
                end = m-1
    else:
        while before_year(y+1) < t:
            y += 1
    return calendar_day(y,t-before_year(y))

def serial_slow(v):
    d,m,y = v
    count = 0
    for k in span(1,y-1):
        count += 365
        if leap(k):
            count += 1
    for k in span(1,m-1):
        count += month_days(k,y)
    return count+d

def spell(n,fast):
    small = "zero one two three four five six seven eight nine ten eleven twelve thirteen fourteen fifteen sixteen seventeen eighteen nineteen".split()
    tens = "_ _ twenty thirty forty fifty sixty seventy eighty ninety".split()
    words = []
    if n < 0:
        words.append("minus")
        n = -n
    for place in [100,10]:
        if place == 10 and n < 20:
            break
        if fast:
            d, n = n//place, n%place
        else:
            d = 0
            while n >= place:
                n -= place
                d += 1
        if d and place == 100:
            words.append(small[d])
            words.append("hundred")
        elif d:
            words.append(tens[d])
    if n:
        words.append(small[n])
    return words

def shape(h,w,triangle_type,fill,fast):
    out = []
    for i in span(0,h-1):
        left,right = 0,w-1
        if triangle_type == "C":
            left,right = h-1-i,h-1+i
        elif triangle_type == "L":
            right = i
        solid = fill == "S" or i == h-1 or (triangle_type == "R" and i == 0)
        if fast:
            width = right-left+1
            if solid or width <= 2:
                inside = "*"*width
            else:
                inside = "*" + "."*(width-2) + "*"
            text = "."*left + inside + "."*(w-right-1)
        else:
            text = ""
            for j in span(0,w-1):
                if left <= j <= right and (solid or j == left or j == right):
                    text += "*"
                else:
                    text += "."
        out.append(text)
    return rows(out)


def multiply_by_addition(x,k):
    v = 0
    for j in span(1,k):
        v += x
    return v


def occurrence_count(a,x):
    c = 0
    for y in a:
        if y == x:
            c += 1
    return c

def slow_counts(a):
    f = {}
    for x in a:
        if x not in f:
            f[x] = occurrence_count(a,x)
    return f

def matches(a,b,fast):
    m,n = size(a),size(b)
    hits = 0
    if not fast:
        for i in span(0,n-m):
            j = 0
            while j < m and a[j] == b[i+j]:
                j += 1
            if j == m:
                hits += 1
        return hits
    # Prefix lengths for overlapping matches.
    border = [0]*m
    j = 0
    for i in span(1,m-1):
        while j > 0 and a[i] != a[j]:
            j = border[j-1]
        if a[i] == a[j]:
            j += 1
        border[i] = j
    j = 0
    for x in b:
        while j > 0 and x != a[j]:
            j = border[j-1]
        if x == a[j]:
            j += 1
        if j == m:
            hits += 1
            j = border[j-1]
    return hits

def order_slots(a,ok,descending,fast):
    values, slots = [], []
    for j in span(0,size(a)-1):
        if ok(a[j]):
            slots.append(j)
            values.append(a[j])
    if fast:
        values = merge_sort(values)
    else:
        values = insertion(values)
    if descending:
        values = rev(values)
    for j in span(0,size(slots)-1):
        a[slots[j]] = values[j]
    return a

def reverse_slots(a,ok,fast):
    n = size(a)
    if not fast:
        saved = []
        for x in a:
            if ok(x):
                saved.append(x)
        j = size(saved)
        for i in span(0,n-1):
            if ok(a[i]):
                j -= 1
                a[i] = saved[j]
        return a
    i,j = 0,n-1
    while i < j:
        if not ok(a[i]):
            i += 1
        elif not ok(a[j]):
            j -= 1
        else:
            a[i],a[j] = a[j],a[i]
            i,j = i+1,j-1
    return a

def is_odd(x):
    return x%2 == 1

def is_even(x):
    return x%2 == 0

def positive(x):
    return x > 0

def negative(x):
    return x < 0

def every(x):
    return True

def two_arrays(s):
    m,x,n,y = s.splitlines()
    return read(x),read(y)


def ordered(a,rising):
    for i in span(1,size(a)-1):
        if rising and a[i] <= a[i-1]:
            return False
        if not rising and a[i] >= a[i-1]:
            return False
    return True


# Matrices. Coordinate pairs in the program are zero-based.
def blank(m,n):
    a = []
    for i in span(1,m):
        a.append([0]*n)
    return a

def cells(a):
    for row in a:
        for x in row:
            yield x

def collect(seq):
    a = []
    for x in seq:
        a.append(x)
    return a

def column(a,k):
    for row in a:
        yield row[k]

def flip(a,m,n):
    b = []
    for j in span(0,n-1):
        b.append(collect(column(a,j)))
    return b

def ring(m,n,d=0):
    bottom, right = m-d-1, n-d-1
    for j in span(d,right):
        yield d,j
    for i in span(d+1,bottom):
        yield i,right
    if bottom > d:
        for j in back(right-1,d):
            yield bottom,j
    if right > d:
        for i in back(bottom-1,d+1):
            yield i,d

def neighbors(a,m,n,i,j):
    for r in span(high(i-1,0),low(i+1,m-1)):
        for c in span(high(j-1,0),low(j+1,n-1)):
            if (r,c) != (i,j):
                yield a[r][c]

def region(n,code):
    for i in span(0,n-1):
        j = i
        if code[0] == 'A':
            j = n-1-i
        left, right = j,j
        if code in ('ML','AU'):
            left, right = 0,j-1
        if code in ('MU','AL'):
            left, right = j+1,n-1
        for k in span(left,right):
            yield i,k

def put(a,path,values):
    k = 0
    for i,j in path:
        a[i][j] = values[k]
        k += 1
    return rows(a)

def take(a,path):
    for i,j in path:
        yield a[i][j]

def product(seq):
    v = 1
    for x in seq:
        v *= x
    return v

def prefix_table(a,m,n):
    p = blank(m+1,n+1)
    for i in span(1,m):
        for j in span(1,n):
            p[i][j] = a[i-1][j-1]+p[i-1][j]+p[i][j-1]-p[i-1][j-1]
    return p

def rectangle(p,i,j,u,v):
    return p[u][v]-p[i][v]-p[u][j]+p[i][j]

def path_all(m,n):
    for i in span(0,m-1):
        for j in span(0,n-1):
            yield i,j

def count_flags(seq):
    n = 0
    for ok in seq:
        if ok:
            n += 1
    return n

def sort_grid(a,m,n,ok,descending,mode,fast):
    if mode == "B":
        path = []
        for i,j in path_all(m,n):
            if ok(a[i][j]):
                path.append((i,j))
        v = collect(take(a,path))
        if fast:
            v = merge_sort(v)
        else:
            v = insertion(v)
        if descending:
            v = rev(v)
        return put(a,path,v)
    for i,j in path_all(m,n):
        if not ok(a[i][j]):
            continue
        u,v = i,j
        for p in span(i*n+j+1,m*n-1):
            r,c = p//n,p%n
            if not ok(a[r][c]):
                continue
            x,y = a[r][c],a[u][v]
            if (descending and x > y) or (not descending and x < y):
                if fast:
                    u,v = r,c
                else:
                    a[i][j],a[r][c] = x,y
        if fast and (i,j) != (u,v):
            a[i][j],a[u][v] = a[u][v],a[i][j]
    return rows(a)

def turn(a,cw):
    b = flip(a,size(a),size(a[0]))
    if cw:
        for j in span(0,size(b)-1):
            b[j] = rev(b[j])
        return b
    return rev(b)

def spiral(m,n):
    d = 0
    while d*2 < low(m,n):
        for pos in ring(m,n,d):
            yield pos
        d += 1

def snake(m,n):
    for i in span(0,m-1):
        for j in span(0,n-1):
            if is_even(i):
                yield i,j
            else:
                yield i,n-1-j

def magic(n,fast):
    a = blank(n,n)
    if n%2:
        i,j = 0,n//2
        for x in span(1,n*n):
            a[i][j] = x
            u,v = (i-1)%n,(j+1)%n
            if (fast and x%n == 0) or (not fast and a[u][v]):
                i = (i+1)%n
            else:
                i,j = u,v
    elif n%4 == 0:
        for i,j in path_all(n,n):
            a[i][j] = i*n+j+1
            if fast and (i%4 == j%4 or i%4+j%4 == 3):
                a[i][j] = n*n+1-a[i][j]
        if not fast:
            for i,j in path_all(n,n):
                if i%4 == j%4 or i%4+j%4 == 3:
                    a[i][j] = n*n+1-a[i][j]
    else:
        h,k = n//2,n//4
        b = magic(h,fast)
        offsets = [[0,2],[3,1]]
        for i,j in path_all(n,n):
            r,c = i%h,j%h
            q = i//h
            start = 1 if r == k else 0
            if fast and (start <= j < start+k or j > n-k):
                q = 1-q
            a[i][j] = b[r][c]+offsets[q][j//h]*h*h
        if not fast:
            for i,j in path_all(h,n):
                start = 1 if i == k else 0
                if start <= j < start+k or j > n-k:
                    a[i][j],a[i+h][j] = a[i+h][j],a[i][j]
    return a

def eliminate(a,n,inverse,fast):
    # Use exact rational entries throughout row operations.
    w = n
    if inverse:
        w = 2*n
        for i,j in path_all(n,n):
            a[i].append(1 if i == j else 0)
    det = 1
    for j in span(0,n-1):
        p = j
        while p < n and a[p][j] == 0:
            p += 1
        if p == n:
            return "NONE" if inverse else 0
        if j != p:
            a[j],a[p] = a[p],a[j]
            det = -det
        pivot = a[j][j]
        det *= pivot
        start = j if fast else 0
        for k in span(start,w-1):
            a[j][k] = Q(a[j][k])/pivot
        for r in span(0,n-1):
            if r == j or (fast and (not a[r][j] or (not inverse and r < j))):
                continue
            factor = a[r][j]
            for k in span(start,w-1):
                a[r][k] -= factor*a[j][k]
    if inverse:
        return rows(row[n:] for row in a)
    return det

# Polynomials use descending powers. Leading zeros are discarded.
def trim(p):
    i = 0
    for x in p:
        if x:
            return p[i:]
        i += 1
    return [0]

def polynomial(p):
    p = trim(p)
    return [size(p)-1]+p

def value_at(p,x):
    y = 0
    for c in p:
        y = y*x+c
    return y

def derivative(p):
    n = size(p)-1
    d = []
    for c in p:
        if n:
            d.append(n*c)
        n -= 1
    return d or [0]

def divide_polys(p,q,fast):
    p,q = trim(p),trim(q)
    m,n = size(p),size(q)
    result = []
    for i in span(0,m-n):
        f = Q(p[i])/q[0]
        result.append(f)
        if not fast:
            p = p[:]
        if f or not fast:
            for j in span(0,n-1):
                p[i+j] -= f*q[j]
    return trim(result),trim(p)

def roots(p,left,right,fast):
    p = trim(p)
    if size(p) == 1:
        return "ALL" if p[0] == 0 else "NONE"
    # A repeated root is shared by the polynomial and its derivative.
    a,b = p,derivative(p)
    while b != [0]:
        a,b = b,divide_polys(a,b,True)[1]
    p = divide_polys(p,a,True)[0]
    chain = [p,derivative(p)]
    while size(chain[-1]) > 1:
        rem = divide_polys(chain[-2],chain[-1],True)[1]
        chain.append(collect(-c for c in rem))

    def changes(x):
        prev,count = 0,0
        for f in chain:
            y = value_at(f,x)
            if y:
                if prev*y < 0:
                    count += 1
                prev = y
        return count

    # The variation difference counts roots in (a,b].
    left,right = Q(left),Q(right)
    out = []
    if value_at(p,left) == 0:
        out.append(left)
    stack = [(left,right,changes(left),changes(right))]
    while stack:
        a,b,u,v = stack.pop()
        if not fast:
            u,v = changes(a),changes(b)
        if u == v:
            continue
        mid = (a+b)/2
        if u-v == 1 and b-a < Q(1,10**10):
            out.append(mid)
        else:
            w = changes(mid) if fast else 0
            stack.append((mid,b,w,v))
            stack.append((a,mid,u,w))
    return out or "NONE"

def combine(p,q,sign,fast):
    m,n = size(p),size(q)
    if not fast:
        h = high(m,n)
        a = [0]*(h-m)+p
        b = [0]*(h-n)+q
        return collect(a[j]+sign*b[j] for j in span(0,h-1))
    out = [0]*high(m,n)
    for j in span(1,m):
        out[-j] = p[-j]
    for j in span(1,n):
        out[-j] += sign*q[-j]
    return out

def convolution(p,q,fast):
    m,n = size(p),size(q)
    out = [0]*(m+n-1)
    for i in span(0,m-1):
        if fast and not p[i]:
            continue
        if fast:
            for j in span(0,n-1):
                if q[j]:
                    out[i+j] += p[i]*q[j]
        else:
            shifted = [0]*i+collect(p[i]*x for x in q)+[0]*(m-1-i)
            for k in span(0,m+n-2):
                out[k] += shifted[k]
    return out

class Poly:
    def __init__(self,p,fast):
        self.p,self.fast = p,fast

    def __add__(self,b):
        return polynomial(combine(self.p,b.p,1,self.fast))

    def __sub__(self,b):
        return polynomial(combine(self.p,b.p,-1,self.fast))

    def __mul__(self,b):
        return polynomial(convolution(self.p,b.p,self.fast))

    def __truediv__(self,b):
        if trim(b.p) == [0]:
            return "UNDEFINED"
        return polynomial(divide_polys(self.p,b.p,self.fast)[0])

def mono(c,n):
    return [c,n] if c else [0,0]

class Term:
    def __init__(self,c,n,fast):
        self.c,self.n,self.fast = c,n,fast

    def __mul__(self,b):
        if self.fast:
            return mono(self.c*b.c,self.n+b.n)
        powers = [1]*self.n+[1]*b.n
        return mono(self.c*b.c,size(powers))

    def __truediv__(self,b):
        if b.c == 0:
            return "UNDEFINED"
        n = self.n
        if self.fast:
            n -= b.n
        else:
            for j in span(1,b.n):
                n -= 1
        return mono(Q(self.c,b.c),n)

# Fraction pairs and mixed numbers
def reduce_pair(p,q,fast):
    if not q:
        return "UNDEFINED"
    if q < 0:
        p,q = -p,-q
    g = divisor(p,q) if fast else trial_divisor(p,q)
    return [p//g,q//g]

def same_base(p,q,u,v,fast):
    p,q = reduce_pair(p,q,fast)
    u,v = reduce_pair(u,v,fast)
    g = divisor(q,v) if fast else trial_divisor(q,v)
    d = q//g*v
    return p*(d//q),u*(d//v),d

class Ratio:
    def __init__(self,p,q,fast):
        self.p,self.q,self.fast = p,q,fast

    def __add__(self,b):
        return reduce_pair(self.p*b.q+b.p*self.q,self.q*b.q,self.fast)

    def __sub__(self,b):
        return reduce_pair(self.p*b.q-b.p*self.q,self.q*b.q,self.fast)

    def __mul__(self,b):
        return reduce_pair(self.p*b.p,self.q*b.q,self.fast)

    def __truediv__(self,b):
        return reduce_pair(self.p*b.q,self.q*b.p,self.fast)

def mixed(pair):
    if pair == "UNDEFINED":
        return pair
    p,q = pair
    return [p//q,p%q,q]

def cmul(x,y):
    a,b = x
    c,d = y
    return [a*c-b*d,a*d+b*c]

# Coordinates and measurements
def dist2(a,b):
    value = 0
    for i in span(0,size(a)-1):
        diff = a[i]-b[i]
        value += diff*diff
    return value

def cross(a,b,c):
    return (b[0]-a[0])*(c[1]-a[1])-(b[1]-a[1])*(c[0]-a[0])

def triangle_points(s):
    a = read(s)
    return a[:2],a[2:4],a[4:6]

def relation(d,r,t,fast):
    if d == 0 and r == t:
        return "SAME"
    if not fast:
        dist = root(d)
        # Recheck close calls exactly.
        if mag(dist-(r+t)) > 1e-8 and mag(dist-mag(r-t)) > 1e-8:
            if dist > r+t:
                return "APART"
            if dist < mag(r-t):
                return "INSIDE"
            return "CROSS"
    if d > (r+t)**2:
        return "APART"
    if d < (r-t)**2:
        return "INSIDE"
    if d == (r+t)**2 or d == (r-t)**2:
        return "TOUCH"
    return "CROSS"

def segment(d2,d,r,t,fast):
    c = (d2+r*r-t*t)/(2*d*r)
    c = low(1,high(-1,c))
    u = angle(c)
    h = newton(1-c*c) if fast else sine(u)
    return r*r*(u-c*h)

# Record and output adapters. T stands for text, D for date,
# H for a clock time and N for a numeric field.
def field(x,kind):
    if kind == "N":
        return number(x)
    if kind == "D":
        return read(x)
    if kind == "H":
        h,m = x.split(":")
        return f"{int(h):02}:{int(m):02}"
    return x

def record(text,spec,extra,fast):
    parts = text.split(";")
    if fast:
        fields = parts
        for j in span(0,size(spec)-1):
            fields[j] = field(parts[j],spec[j])
    else:
        fields = []
        for j in span(0,size(spec)-1):
            fields.append(field(parts[j],spec[j]))
    if extra == "sum":
        fields.append(fields[-1]+fields[-2]+fields[-3])
    elif extra == "mean":
        fields.append((fields[-1]+fields[-2])/2)
    return ";".join(show(x) for x in fields)

def roster(s,spec,extra,fast):
    lines = s.splitlines()
    n = number(lines[0].split(";")[-1])
    if fast:
        result = lines
    else:
        result = [lines[0]]+[""]*n
    for j in span(1,n):
        result[j] = record(lines[j],spec,extra,fast)
    return rows(result)

# Recursive sequences and linear data structures
def fib_pair(n):
    if n == 0:
        return 0,1
    a,b = fib_pair(n//2)
    c = a*(2*b-a)
    d = a*a+b*b
    if n%2:
        return d,c+d
    return c,d

def pair_sum(i,j,term):
    if i == j:
        return term(i)
    k = (i+j)//2
    return pair_sum(i,k,term)+pair_sum(k+1,j,term)

def combine2(a,b):
    p,q,r,t = a
    u,v,w,z = b
    return [p*u+q*w,p*v+q*z,r*u+t*w,r*v+t*z]

def power2(a,k):
    if not k:
        return [1,0,0,1]
    b = power2(a,k//2)
    b = combine2(b,b)
    if k%2:
        b = combine2(b,a)
    return b

class Node:
    def __init__(self,x):
        self.value = x
        self.next = None
        self.prev = None

def link(a,double=False):
    head,tail = None,None
    for x in a:
        node = Node(x)
        if double:
            node.prev = tail
        if tail:
            tail.next = node
        else:
            head = node
        tail = node
    return head,tail

def walk(node):
    while node:
        yield node.value
        node = node.next

def insert_recursive(a,n):
    if n > 1:
        insert_recursive(a,n-1)
        j = n-1
        while j > 0 and a[j] < a[j-1]:
            a[j],a[j-1] = a[j-1],a[j]
            j -= 1
    return a

def knight(r,c,fast):
    board = blank(8,8)
    offsets = [-2,-1,1,2]
    graph = {}
    def moves(i,j):
        out = []
        for u in offsets:
            for v in offsets:
                x,y = i+u,j+v
                if mag(u)+mag(v) == 3 and 0 <= x < 8 and 0 <= y < 8:
                    out.append((x,y))
        return out
    if fast:
        for i,j in path_all(8,8):
            graph[i,j] = moves(i,j)
    def free(i,j):
        neighbors = graph[i,j] if fast else moves(i,j)
        for x,y in neighbors:
            if not board[x][y]:
                yield x,y
    def tour(i,j,k):
        board[i][j] = k
        if k == 64:
            return True
        options = []
        for x,y in free(i,j):
            options.append((size(free(x,y)),x,y))
        for degree,x,y in insertion(options):
            if tour(x,y,k+1):
                return True
        board[i][j] = 0
        return False
    tour(r-1,c-1,1)
    return rows(board)

def edit(a,i,op,x,fast):
    if not fast:
        if op == "INS":
            return a[:i]+[x]+a[i:]
        if op == "DEL":
            return a[:i]+a[i+1:]
        b = a[:]
        b[i] += x if op == "ADD" else -x
        return b
    if op == "INS":
        n = size(a)
        a.append(x)
        for j in back(n,i+1):
            a[j] = a[j-1]
        a[i] = x
    elif op == "DEL":
        del a[i]
    elif op == "ADD":
        a[i] += x
    else:
        a[i] -= x
    return a

# ASCII text and pattern matching
UPPER = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
LOWER = "abcdefghijklmnopqrstuvwxyz"
DIGIT = "0123456789"

def mapping(source,dest):
    table = {}
    for i in span(0,size(source)-1):
        table[source[i]] = dest[i]
    return table

def convert(text,source,dest,fast):
    if fast:
        table = mapping(source,dest)
    out = []
    for c in text:
        if fast:
            if c in table:
                c = table[c]
        else:
            for j in span(0,25):
                if source[j] == c:
                    c = dest[j]
                    break
        out.append(c)
    return "".join(out)

def letter(c):
    return "a" <= c <= "z" or "A" <= c <= "Z"

def words(text):
    token = []
    for c in text:
        if letter(c):
            token.append(c)
        elif token:
            yield "".join(token)
            token = []
    if token:
        yield "".join(token)

def naive(text,pattern):
    m = size(pattern)
    for i in span(0,size(text)-m):
        j = 0
        while j < m and text[i+j] == pattern[j]:
            j += 1
        if j == m:
            return i+1
    return -1

def failure(p):
    # At each end position, record the longest shorter prefix
    # that is also a suffix of the text matched so far.
    table = [0]*size(p)
    j = 0
    for i in span(1,size(p)-1):
        while j and p[i] != p[j]:
            j = table[j-1]
        if p[i] == p[j]:
            j += 1
        table[i] = j
    return table

def kmp(text,p,table):
    m,j,i = size(p),0,0
    for c in text:
        i += 1
        while j and c != p[j]:
            j = table[j-1]
        if c == p[j]:
            j += 1
        if j == m:
            return i-m+1
    return -1

def decimal_text(s,fast):
    x,scale,frac = 0,1,False
    table = mapping(DIGIT,collect(span(0,9)))
    for c in s:
        if c == ".":
            frac = True
        elif c in table:
            if fast:
                x = x*10+table[c]
            else:
                x = x*10
                for d in DIGIT:
                    if d == c:
                        break
                    x += 1
            if frac:
                scale *= 10
    if s[0] == "-":
        x = -x
    if scale == 1:
        return x
    return Q(x,scale)

# Numbered functions for exercise 118
def ex82_direct(s):
    a, b, c = read(s)
    return insertion([a,b,c])[2]

def ex82_improved(s):
    a, b, c = read(s)
    return high(high(a,b),c)

def ex83_direct(s):
    a, b = read(s)
    if a > 0 and b > 0:
        return True
    if a < 0 and b < 0:
        return True
    return False

def ex83_improved(s):
    a, b = read(s)
    return a*b > 0

def ex84_direct(s):
    a, b = read(s)
    if a != 0:
        return -b/a
    if b == 0:
        return "ALL"
    return "NONE"

def ex84_improved(s):
    a, b = read(s)
    if a == 0:
        if b == 0:
            return "ALL"
        return "NONE"
    if b == 0:
        return 0
    return -b/a

def ex85_direct(s):
    m = number(s)
    q = 1
    while m > 3:
        q += 1
        m -= 3
    return q

def ex85_improved(s):
    m = number(s)
    return (m+2)//3

def ex86_direct(s):
    n = number(s)
    answer = 0
    for k in span(1, n):
        answer += k*k*k
    return answer

def ex86_improved(s):
    n = number(s)
    return triangle(n)*triangle(n)

def ex87_direct(s):
    n = number(s)
    k, acc = 0, 0
    while not (acc > n):
        k += 1
        acc += k
    return k

def ex87_improved(s):
    n = number(s)
    lo, hi = 0, n+1
    while lo < hi:
        k = (lo+hi)//2
        if triangle(k) > n:
            hi = k
        else:
            lo = k+1
    return lo

def ex88_direct(s):
    a, b = s.split()
    alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    out = ""
    for c in alphabet:
        if a <= c <= b:
            out += c
    return out

def ex88_improved(s):
    a, b = s.split()
    alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    out = ""
    started = False
    for c in alphabet:
        if c == a:
            started = True
        if started:
            out += c
        if c == b:
            break
    return out

def ex89_direct(s):
    n = number(s)
    answer = 0
    k = 1
    while k < n:
        answer += k
        k += 2
    return answer

def ex89_improved(s):
    n = number(s)
    k = n//2
    return k*k

def ex90_direct(s):
    n = number(s)
    k, acc = 0, 0
    while not (acc >= n):
        k += 1
        acc += k
    return k-1

def ex90_improved(s):
    n = number(s)
    lo, hi = 0, n+1
    while lo < hi:
        k = (lo+hi)//2
        if triangle(k) >= n:
            hi = k
        else:
            lo = k+1
    return lo-1

def ex91_direct(s):
    n = number(s)
    a = []
    for k in span(1,n-1):
        if k % 2 == 1:
            a.append(k)
    return a

def ex91_improved(s):
    n = number(s)
    a = []
    k = 1
    while k < n:
        a.append(k)
        k += 2
    return a

def ex92_direct(s):
    a, b = read(s)
    g = trial_divisor(a, b)
    return g

def ex92_improved(s):
    a, b = read(s)
    g = divisor(a, b)
    return g

def ex93_direct(s):
    n = number(s)
    if n < 2:
        return False
    d = 2
    while d*d <= n:
        if n % d == 0:
            return False
        d += 1
    return True

def ex93_improved(s):
    n = number(s)
    return prime(n)

def ex94_direct(s):
    n = number(s)
    a = []
    for k in span(1,n-1):
        if k % 2 == 1 and k != 5 and k != 7 and k != 93:
            a.append(k)
    return a

def ex94_improved(s):
    n = number(s)
    a = []
    k = 1
    while k < n:
        if k != 5 and k != 7 and k != 93:
            a.append(k)
        k += 2
    return a

def ex95_direct(s):
    v = read(s)
    out = []
    for x in v:
        out.append(mag(x))
    return out

def ex95_improved(s):
    v = read(s)
    for k in span(0, 2):
        if v[k] < 0:
            v[k] = -v[k]
    return v

def ex96_direct(s):
    x = number(s)
    if x >= 5:
        return 2*x*x+5*x+9
    return -2*x*x+4*x-9

def ex96_improved(s):
    x = number(s)
    if x >= 5:
        return (2*x+5)*x+9
    return (4-2*x)*x-9

def ex97_direct(s):
    a,b,c = read(s)
    sides = insertion([a,b,c])
    return classify(sides[0],sides[1],sides[2])

def ex97_improved(s):
    a,b,c = read(s)
    if a > c:
        a, c = c, a
    if b > c:
        b, c = c, b
    return classify(a,b,c)

def ex98_direct(s):
    a,b,c,d,e,f = read(s)
    if a == 0:
        a,b,c,d,e,f = d,e,f,a,b,c
    if a == 0:
        return system(0,b,c,0,e,f)
    left, right = a*e-d*b, a*f-d*c
    if left == 0:
        if right == 0:
            return "MANY"
        return "NONE"
    y = Q(right, left)
    return [(c-b*y)/a, y]

def ex98_improved(s):
    a,b,c,d,e,f = read(s)
    return system(a,b,c,d,e,f)

def ex99_direct(s):
    a,b,c = read(s)
    for j in span(1,2):
        if a > b:
            a,b = b,a
        if b > c:
            b,c = c,b
    return [a,b,c]

def ex99_improved(s):
    a,b,c = read(s)
    if a > b:
        a,b = b,a
    if b > c:
        b,c = c,b
        if a > b:
            a,b = b,a
    return [a,b,c]

def ex100_direct(s):
    a, b, c = read(s)
    if a == 0:
        return linear(b, c)
    d = b*b-4*a*c
    if d < 0:
        return "NONE"
    if d == 0:
        return -b/(2*a)
    x = (-b-root(d))/(2*a)
    y = (-b+root(d))/(2*a)
    return ordered_pair(x, y)

def ex100_improved(s):
    a, b, c = read(s)
    if a == 0:
        return linear(b, c)
    d = b*b-4*a*c
    if d < 0:
        return "NONE"
    if d == 0:
        return -b/(2*a)
    r = newton(d)
    if b >= 0:
        q = -(b+r)/2
    else:
        q = -(b-r)/2
    return ordered_pair(q/a, c/q)

def ex101_direct(s):
    m,y = read(s)
    d = 1
    while d < 31 and d < month_days(m,y):
        d += 1
    return d

def ex101_improved(s):
    m,y = read(s)
    if m == 2:
        return 28 + leap(y)
    if m <= 7:
        return 30 + m%2
    return 31 - m%2

def ex102_direct(s):
    v = read(s)
    return from_day(serial(v)+(1),True)

def ex102_improved(s):
    v = read(s)
    return move_day(v[0],v[1],v[2],1)

def ex103_direct(s):
    v = read(s)
    return from_day(serial(v)+(-1),True)

def ex103_improved(s):
    v = read(s)
    return move_day(v[0],v[1],v[2],-1)

def ex104_direct(s):
    d,m,y = read(s)
    for k in span(1,m-1):
        d += month_days(k,y)
    return d

def ex104_improved(s):
    d,m,y = read(s)
    return day_in_year(d,m,y)

def ex105_direct(s):
    n = number(s)
    return spell(n,False)

def ex105_improved(s):
    n = number(s)
    return spell(n,True)

def ex106_direct(s):
    n = number(s)
    return spell(n,False)

def ex106_improved(s):
    n = number(s)
    return spell(n,True)

def ex107_direct(s):
    a,b = s.split()
    x,n = number(a),number(b)
    if x < 0 and n%2 == 0:
        return "NONE"
    return sign(x)*root(mag(x),n)

def ex107_improved(s):
    a,b = s.split()
    x,n = number(a),number(b)
    if x < 0 and n%2 == 0:
        return "NONE"
    return sign(x)*newton(mag(x),n)

def ex108_direct(s):
    x,n = read(s)
    if x == 0 and n <= 0:
        return "UNDEFINED"
    p = multiply(x,mag(n))
    if n < 0:
        return Q(1,p)
    return p

def ex108_improved(s):
    x,n = read(s)
    if x == 0 and n <= 0:
        return "UNDEFINED"
    p = squared_power(x,mag(n))
    if n < 0:
        return Q(1,p)
    return p

def ex109_direct(s):
    a,b = read(s)
    out = []
    for x in span(a,b):
        row = []
        for k in span(1,10):
            row.append(multiply_by_addition(x,k))
        out.append(row)
    return rows(out)

def ex109_improved(s):
    a,b = read(s)
    out = []
    for x in span(a,b):
        row, v = [], 0
        for k in span(1,10):
            v += x
            row.append(v)
        out.append(row)
    return rows(out)

def ex110_direct(s):
    t = number(s)
    out = []
    for a in span(0,t):
        for b in span(0,t//2):
            for c in span(0,t//5):
                if a+2*b+5*c == t:
                    out.append([a,b,c])
    return rows(out)

def ex110_improved(s):
    t = number(s)
    out = []
    for a in span(0,t):
        rest = t-a
        b = (3*rest)%5
        while 2*b <= rest:
            out.append([a,b,(rest-2*b)//5])
            b += 5
    return rows(out)

def ex111_direct(s):
    v = s.split()
    h = number(v[0])
    type_code, fill = v[1],v[2]
    w = h
    if type_code == "C":
        w = 2*h-1
    return shape(h,w,type_code,fill,False)

def ex111_improved(s):
    v = s.split()
    h = number(v[0])
    type_code, fill = v[1],v[2]
    w = h
    if type_code == "C":
        w = 2*h-1
    return shape(h,w,type_code,fill,True)

def ex112_direct(s):
    r,c,fill = s.split()
    h,w = number(r),number(c)
    type_code = "R"
    return shape(h,w,type_code,fill,False)

def ex112_improved(s):
    r,c,fill = s.split()
    h,w = number(r),number(c)
    type_code = "R"
    return shape(h,w,type_code,fill,True)

def ex113_direct(s):
    x = number(s)
    x = (x+PI)%(2*PI)-PI
    ans = 0
    for j in span(0,15):
        k = 2*j+1
        ans += multiply(-1,j)*multiply(x,k)/fact(k)
    return ans

def ex113_improved(s):
    x = number(s)
    return sine(x)
```

## Scope and source

The supplied screenshots match the [Lập Trình Không Khó index of Nguyễn Tấn Trần Minh Khang’s programming exercises](https://nguyenvanhieu.vn/1000-bai-tap-lap-trinh/2/). These English specifications and Python implementations were written for this edition. The index title refers to a larger collection. This edition follows the entries on the pictured index page.

- It retains IDs 001–806 where listed. The source skips 035, 055, 058, 081, 114, 121, 195, 621–701 and 767–777. A line containing several IDs is split into separate tasks.
- The unlabeled items use D01, P01–P12, L01, S01–S13 and F01–F18. The six square-matrix traversals are modes of 431 and 432. The variants of 111 and 112 share their respective IDs.
- Some original prompts specify only a topic or fixed input. The exercise file defines concrete interfaces and bounds. Exercises 760–764 intentionally repeat digit tests. Exercises 765 and 766 model the two array headings as recursive sums.
- Mutable containers represent C references in Unit 11. Pointer size uses the supplied architecture width. Python increment and decrement use augmented assignment. Unit 14 uses text streams so no local file paths are required.
