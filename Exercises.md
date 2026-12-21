# Programming exercises

**752 exercises · 14 units · 2,256 sample cases**

Each exercise has three independent examples. Run one table row at a time. A line break in a cell means a new line of input or output. *No input* means an empty file. *Blank line* means an empty line inside the file.

The numbers follow the supplied index, including its gaps and repeated topics. The index gives 707 numbered tasks. The other 45 use D for dates, P for references, L for lists, S for strings and F for files. Search for a three-digit ID such as `042.` to jump to a task.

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

## Conventions

These rules apply unless the individual exercise gives a different rule. Inputs meet the stated constraints.

- **Numbers.** Use ordinary base-ten notation. Integers have no leading zeros except 0. Decimal inputs may be integers or have one or two digits after a decimal point. No exponent notation is used. Digit questions ignore a minus sign. Zero has one digit. In a series or polynomial, a term of degree zero is constant even at zero.
- **Results.** Print exact integers. For real results, absolute or relative error up to $10^{-6}$ is accepted. Examples use at most six decimal places and omit trailing zeros. Print a minus sign as `-`. Print the uppercase words shown in the task literally.
- **Lines.** Separate numeric fields with one space. Print lists on one line unless specified otherwise. An empty list is `EMPTY`. An empty sum is 0 and an empty product is 1. A mean or an extremum of an empty collection is `NONE` unless another result is specified.
- **Order.** Positions start at 1. Take the earliest tied position unless all ties or a different rule are requested. Increasing or decreasing means strict when testing a property. Sorting preserves duplicates. Zero is even and has neither a positive nor a negative sign.
- **Number properties.** A prime is an integer greater than 1 with exactly two positive divisors. A perfect number equals the sum of its positive divisors smaller than itself. A square can be 0. Powers of a fixed base include exponent 0. A palindrome reads the same forward and backward.
- **Neighbors.** Use the immediately adjacent positions in an array and up to eight surrounding cells in a matrix, including diagonals. A strict local maximum or minimum needs at least one neighbor and must be greater or less than every existing neighbor. A condition on all adjacent pairs holds if there are no pairs.

The English edition specifies input limits, ties and reporting conventions where the source was silent. Fixed prompts in 087, 088, 091, 094, 109 and 110 accept parameters. Items 765 and 766 give concrete array tasks for topic-only entries. Unit 11 uses observable Python equivalents for C pointer exercises.

## Unit 01. Sums, products and number properties

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [001](#001-first-integers) · [021](#021-divisor-sum) · [042](#042-strict-sum-limit) · [064](#064-linear-equation).

### 001. First integers

Evaluate $\displaystyle\sum_{k=1}^{n}k$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| Minimum | `1` | `1` |
| Two terms | `2` | `3` |
| Upper bound | `100000` | `5000050000` |

### 002. Squares

Evaluate $\displaystyle\sum_{k=1}^{n}k^2$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| Minimum | `1` | `1` |
| Two terms | `2` | `5` |
| Upper bound | `100000` | `333338333350000` |

### 003. Harmonic sum

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{1}{k}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `1` |
| Two terms | `2` | `1.5` |
| Longer sum | `10` | `2.928968` |

### 004. Even denominators

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{1}{2k}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `0.5` |
| Two terms | `2` | `0.75` |
| Longer sum | `10` | `1.464484` |

### 005. Odd denominators

Evaluate $\displaystyle\sum_{k=0}^{n}\frac{1}{2k+1}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `0` | `1` |
| Two terms | `1` | `1.333333` |
| Longer sum | `10` | `2.180875` |

### 006. Consecutive factors

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{1}{k(k+1)}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `0.5` |
| Two terms | `2` | `0.666667` |
| Longer sum | `10` | `0.909091` |

### 007. Consecutive ratios

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{k}{k+1}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `0.5` |
| Two terms | `2` | `1.166667` |
| Longer sum | `10` | `7.980123` |

### 008. Odd over even

Evaluate $\displaystyle\sum_{k=0}^{n}\frac{2k+1}{2k+2}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `0` | `0.5` |
| Two terms | `1` | `1.25` |
| Longer sum | `10` | `9.490061` |

### 009. Factorial

Compute $n!=1\cdot 2\cdot \ldots\cdot n$ with $0!=1$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $0\le n\le 500$.

| Case | Input | Output |
|:---|:---|:---|
| Empty product | `0` | `1` |
| One factor | `1` | `1` |
| Large result | `21` | `51090942171709440000` |

### 010. Integer power

Evaluate $x^n$.

- **Input** Two integers $x,n$.
- **Output** Print one integer.
- **Constraints** $-100\le x\le 100$, $0\le n\le 500$, $(x,n)\ne (0,0)$.

| Case | Input | Output |
|:---|:---|:---|
| Zero exponent | `-5 0` | `1` |
| Zero base | `0 7` | `0` |
| Odd exponent | `-3 5` | `-243` |

### 011. Sum of factorials

Evaluate $\displaystyle\sum_{k=1}^{n}k!$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$.

| Case | Input | Output |
|:---|:---|:---|
| First | `1` | `1` |
| Two terms | `2` | `3` |
| Large product | `20` | `2561327494111820313` |

### 012. Powers of x

Evaluate $\displaystyle\sum_{k=1}^{n}x^k$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `10` |

### 013. Even powers

Evaluate $\displaystyle\sum_{k=1}^{n}x^{2k}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `4` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `340` |

### 014. Odd powers

Evaluate $\displaystyle\sum_{k=0}^{n}x^{2k+1}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 0` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `-682` |

### 015. Reciprocal triangular numbers

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{1}{1+2+\cdots+k}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `1` |
| Two terms | `2` | `1.333333` |
| Longer sum | `10` | `1.818182` |

### 016. Weighted powers

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{x^k}{1+2+\cdots+k}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `-0.4` |

### 017. Factorial denominators

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{x^k}{k!}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `-0.666667` |

### 018. Even factorial denominators

Evaluate $\displaystyle\sum_{k=0}^{n}\frac{x^{2k}}{(2k)!}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 0` | `1` |
| Zero base | `0 3` | `1` |
| Negative base | `-2 4` | `3.761905` |

### 019. Odd factorial denominators

Evaluate $1 + \displaystyle\sum_{k=0}^{n}\frac{x^{2k+1}}{(2k+1)!}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 0` | `3` |
| Zero base | `0 3` | `1` |
| Negative base | `-2 4` | `-2.626808` |

### 020. Positive divisors

List the positive divisors of $n$.

- **Input** One integer $n$.
- **Output** Print the divisors in increasing order.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `1` |
| Prime | `13` | `1 13` |
| Square | `36` | `1 2 3 4 6 9 12 18 36` |

### 021. Divisor sum

Add all positive divisors of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `1` |
| Prime | `13` | `14` |
| Square | `36` | `91` |

### 022. Divisor product

Multiply the positive divisors of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `1` |
| Prime | `13` | `13` |
| Square | `36` | `10077696` |

### 023. Divisor count

Count the positive divisors of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `1` |
| Prime | `13` | `2` |
| Square | `36` | `9` |

### 024. Odd divisors

List the odd positive divisors of $n$.

- **Input** One integer $n$.
- **Output** Print them in increasing order.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `1` |
| Power of two | `16` | `1` |
| Odd composite | `45` | `1 3 5 9 15 45` |

### 025. Even divisor sum

Sum the even positive divisors of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `0` |
| Odd prime | `7` | `0` |
| Mixed divisors | `12` | `24` |

### 026. Odd divisor product

Multiply the odd positive divisors of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `1` |
| Power of two | `32` | `1` |
| Odd composite | `45` | `91125` |

### 027. Even divisor count

Count the even positive divisors of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `0` |
| Odd prime | `7` | `0` |
| Mixed divisors | `12` | `4` |

### 028. Proper divisor sum

Sum the proper positive divisors of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `0` |
| Prime | `13` | `1` |
| Square | `28` | `28` |

### 029. Largest odd divisor

Find the largest odd divisor of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `1` |
| Power of two | `64` | `1` |
| Even composite | `100` | `25` |

### 030. Perfect number

Is $n$ equal to the sum of its positive proper divisors?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `0` |
| Nonperfect | `12` | `0` |
| Perfect | `28` | `1` |

### 031. Primality

Is $n$ prime?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `0` |
| Smallest prime | `2` | `1` |
| Square | `49` | `0` |

### 032. Square number

Is $n$ the square of an integer?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `1` |
| Below a square | `15` | `0` |
| Square | `16` | `1` |

### 033. Repeated twos

Evaluate $\sqrt{2+\sqrt{2+\cdots+\sqrt{2}}}$ with $n$ radicals.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `1` | `1.414214` |
| Two layers | `2` | `1.847759` |
| Several layers | `6` | `1.999398` |

### 034. Increasing outer terms

Evaluate $\sqrt{n+\sqrt{n-1+\cdots+\sqrt{1}}}$ with $n$ radicals.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `1` | `1` |
| Two layers | `2` | `1.732051` |
| Several layers | `6` | `2.955652` |

### 036. Nested factorials

Evaluate $\sqrt{n!+\sqrt{(n-1)!+\cdots+\sqrt{1!}}}$ with $n$ radicals.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `1` | `1` |
| Two layers | `2` | `1.732051` |
| Several layers | `6` | `27.040491` |

### 037. Changing root order

Evaluate $\sqrt[n]{n+\sqrt[n-1]{n-1+\cdots+\sqrt{2}}}$ with $n-1$ radicals.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $2\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `2` | `1.414214` |
| Two layers | `3` | `1.640405` |
| Several layers | `6` | `1.397709` |

### 038. Root order one higher

Evaluate $\sqrt[n+1]{n+\sqrt[n]{n-1+\cdots+\sqrt{1}}}$ with $n$ radicals.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `1` | `1` |
| Two layers | `2` | `1.44225` |
| Several layers | `6` | `1.330034` |

### 039. Factorials with changing roots

Evaluate $\sqrt[n+1]{n!+\sqrt[n]{(n-1)!+\cdots+\sqrt{1!}}}$ with $n$ radicals.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `1` | `1` |
| Two layers | `2` | `1.44225` |
| Several layers | `6` | `2.560837` |

### 040. Nested powers

Evaluate $\sqrt{x^n+\sqrt{x^{n-1}+\cdots+\sqrt{x}}}$ with $n$ radicals.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$, $0\le x\le 10$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 3` | `0` |
| One root | `3 1` | `1.732051` |
| Powers | `2 4` | `4.383325` |

### 041. Continued fraction

Evaluate $\frac{1}{1+\frac{1}{1+\cdots+\frac{1}{1+1}}}$ with $n$ fraction bars.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `1` | `0.5` |
| Two layers | `2` | `0.666667` |
| Several layers | `6` | `0.619048` |

### 042. Strict sum limit

Find the largest positive $k$ with $\sum_{i=1}^{k}i\lt n$.

- **Input** One integer $n$.
- **Output** Print $k$, or 0 if none exists.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| No valid k | `1` | `0` |
| Exact threshold | `6` | `2` |
| One beyond | `7` | `3` |

### 043. Digit count

Count the digits of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `1` |
| Power of ten | `1000` | `4` |
| Internal zeros | `90909` | `5` |

### 044. Digit sum

Add the digits of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `7` |
| Power of ten | `1000` | `1` |
| Repeated nines | `99999` | `45` |

### 045. Digit product

Multiply the digits of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `7` |
| Zero factor | `1023` | `0` |
| Repeated nines | `999` | `729` |

### 046. Odd digit count

Count the odd digits of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| Even only | `8` | `0` |
| Odd only | `135` | `3` |
| Mixed digits | `10457` | `3` |

### 047. Even digit sum

Sum the even digits of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `7` | `0` |
| Includes zero | `402` | `6` |
| All even | `248` | `14` |

### 048. Odd digit product

Multiply the odd digits of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| No odd digits | `248` | `1` |
| Includes zero | `507` | `35` |
| All odd | `139` | `27` |

### 049. Leading digit

Find the first digit of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `8` | `8` |
| Power of ten | `1000` | `1` |
| Internal zero | `902` | `9` |

### 050. Reversed number

Reverse the digits and discard leading zeros in the result.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `7` |
| Trailing zeros | `1200` | `21` |
| Palindrome | `10501` | `10501` |

### 051. Largest digit

Find the largest digit of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `7` |
| First digit largest | `910` | `9` |
| Repeated maximum | `2299` | `9` |

### 052. Smallest digit

Find the smallest digit of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `7` |
| Contains zero | `107` | `0` |
| Repeated minimum | `335` | `3` |

### 053. Largest digit frequency

Count occurrences of the largest digit of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `1` |
| All equal | `7777` | `4` |
| Repeated maximum | `12929` | `2` |

### 054. Smallest digit frequency

Count occurrences of the smallest digit of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `1` |
| All equal | `7777` | `4` |
| Repeated minimum | `10021` | `2` |

### 056. Odd digits only

Are all digits odd?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `1` |
| Includes zero | `107` | `0` |
| All odd | `1379` | `1` |

### 057. Even digits only

Are all digits even?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `2` | `1` |
| Includes zero | `2008` | `1` |
| Odd final digit | `2481` | `0` |

### 059. Palindrome

Does the number read the same in both directions?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `1` |
| Even length | `1001` | `1` |
| Trailing zero | `120` | `0` |

### 060. Increasing digits

Do the digits increase strictly from left to right?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `7` | `1` |
| Strict increase | `1239` | `1` |
| Equal neighbors | `1223` | `0` |

### 061. Decreasing digits

Do the digits decrease strictly from left to right?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `7` | `1` |
| Strict decrease | `9310` | `1` |
| Equal neighbors | `9551` | `0` |

### 062. Greatest common divisor

Find the greatest common divisor of $a$ and $b$.

- **Input** Integers $a,b$.
- **Output** Print one integer.
- **Constraints** $1\le a,b\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1 19` | `1` |
| Equal | `14 14` | `14` |
| Shared factors | `12 18` | `6` |

### 063. Least common multiple

Find the least common multiple of $a$ and $b$.

- **Input** Integers $a,b$.
- **Output** Print one integer.
- **Constraints** $1\le a,b\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1 19` | `19` |
| Equal | `14 14` | `14` |
| Shared factors | `12 18` | `36` |

### 064. Linear equation

Solve $ax+b=0$ over the reals.

- **Input** Integer coefficients $a,b$.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient is in $[-10^4,10^4]$. Leading zeros are valid.

| Case | Input | Output |
|:---|:---|:---|
| One root | `2 -3` | `1.5` |
| No roots | `0 5` | `NONE` |
| Identity | `0 0` | `ALL` |

### 065. Quadratic equation

Solve $ax^2+bx+c=0$ over the reals.

- **Input** Integer coefficients $a,b,c$.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient is in $[-10^4,10^4]$. Leading zeros are valid.

| Case | Input | Output |
|:---|:---|:---|
| Repeated | `1 -4 4` | `2` |
| Complex only | `1 0 1` | `NONE` |
| Two roots | `-1 0 4` | `-2 2` |

### 066. Quartic equation

Solve $ax^4+bx^3+cx^2+dx+e=0$ over the reals.

- **Input** Integer coefficients $a,b,c,d,e$.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient is in $[-10^4,10^4]$. Leading zeros are valid.

| Case | Input | Output |
|:---|:---|:---|
| Four roots | `1 0 -5 0 4` | `-2 -1 1 2` |
| Repeated | `1 -4 6 -4 1` | `1` |
| Lower degree | `0 0 1 0 1` | `NONE` |

### 067. Alternating powers

Evaluate $\displaystyle\sum_{k=1}^{n}(-1)^{k+1}x^k$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `-30` |

### 068. Alternating even powers

Evaluate $\displaystyle\sum_{k=1}^{n}(-1)^k x^{2k}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `-4` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `204` |

### 069. Alternating odd powers

Evaluate $\displaystyle\sum_{k=0}^{n}(-1)^k x^{2k+1}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 0` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `-410` |

### 070. Alternating triangular fractions

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{(-1)^{k+1}}{1+2+\cdots+k}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `1` |
| Two terms | `2` | `0.666667` |
| Longer sum | `10` | `0.764358` |

### 071. Signed weighted powers

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{(-1)^k x^k}{1+2+\cdots+k}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `-2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `6.266667` |

### 072. Signed factorial series

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{(-1)^k x^k}{k!}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `-2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `6` |

### 073. Alternating even factorial series

Evaluate $\displaystyle\sum_{k=0}^{n}\frac{(-1)^{k+1}x^{2k}}{(2k)!}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 0` | `-1` |
| Zero base | `0 3` | `-1` |
| Negative base | `-2 4` | `0.415873` |

### 074. Alternating odd factorial series

Evaluate $1 + \displaystyle\sum_{k=0}^{n}\frac{(-1)^{k+1}x^{2k+1}}{(2k+1)!}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 0` | `-1` |
| Zero base | `0 3` | `1` |
| Negative base | `-2 4` | `1.909347` |

### 075. Power of 2

Is $n$ equal to $2^k$ for some integer $k\ge 0$?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $-2^{31}\le n\le 2^{31}-1$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0` | `0` |
| Exponent zero | `1` | `1` |
| High power | `1073741824` | `1` |

### 076. Power of 3

Is $n$ equal to $3^k$ for some integer $k\ge 0$?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $-2^{31}\le n\le 2^{31}-1$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0` | `0` |
| Exponent zero | `1` | `1` |
| High power | `1162261467` | `1` |

## Unit 02. Basic programs

[Contents](#contents) · [Conventions](#conventions)

### 077. First integers

Evaluate $\displaystyle\sum_{k=1}^{n}k$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| Minimum | `1` | `1` |
| Two terms | `2` | `3` |
| Upper bound | `100000` | `5000050000` |

### 078. Positive divisors

List the positive divisors of $n$.

- **Input** One integer $n$.
- **Output** Print them in increasing order.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `1` |
| Prime | `13` | `1 13` |
| Square | `36` | `1 2 3 4 6 9 12 18 36` |

### 079. Digit count

Count the digits of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `1` |
| Power of ten | `1000` | `4` |
| Internal zeros | `90909` | `5` |

### 080. Weighted powers

Evaluate $\displaystyle\sum_{k=1}^{n}\frac{x^k}{1+2+\cdots+k}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `-0.4` |

## Unit 03. Conditions, loops and dates

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [082](#082-largest-of-three) · [102](#102-next-day).

### 082. Largest of three

Find the largest input.

- **Input** Three decimals $a,b,c$.
- **Output** Print the value.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| All negative | `-7 -2.5 -4` | `-2.5` |
| Tie | `3 3 1` | `3` |
| Last wins | `0 -2 8` | `8` |

### 083. Same sign

Are both numbers positive or both negative?

- **Input** Two decimals $a,b$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0` | `0` |
| Opposite | `-1 3` | `0` |
| Both negative | `-2 -3` | `1` |

### 084. Linear equation

Solve $ax+b=0$ over the reals.

- **Input** Integer coefficients $a,b$.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient is in $[-10^4,10^4]$. Leading zeros are valid.

| Case | Input | Output |
|:---|:---|:---|
| One root | `2 -3` | `1.5` |
| No roots | `0 5` | `NONE` |
| Identity | `0 0` | `ALL` |

### 085. Calendar quarter

Which calendar quarter contains month $m$?

- **Input** An integer month $m$.
- **Output** Print the quarter, from 1 to 4.
- **Constraints** $1\le m\le 12$.

| Case | Input | Output |
|:---|:---|:---|
| End of Q1 | `3` | `1` |
| Start of Q2 | `4` | `2` |
| Year end | `12` | `4` |

### 086. Cubes

Evaluate $\displaystyle\sum_{k=1}^{n}k^3$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| Minimum | `1` | `1` |
| Two terms | `2` | `9` |
| Upper bound | `100000` | `25000500002500000000` |

### 087. First sum above a threshold

Find the smallest $n\ge 1$ with $\sum_{k=1}^{n}k\gt T$.

- **Input** Integer $T$.
- **Output** Print $n$.
- **Constraints** $0\le T\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0` | `1` |
| Exact sum | `6` | `4` |
| Original threshold | `10000` | `141` |

### 088. Uppercase interval

Print each uppercase letter from $a$ through $b$ once, in alphabetical order.

- **Input** Two letters $a,b$.
- **Output** Print one continuous string.
- **Constraints** Uppercase English letters, $a\le b$.

| Case | Input | Output |
|:---|:---|:---|
| One letter | `Z Z` | `Z` |
| Short interval | `D G` | `DEFG` |
| Full alphabet | `A Z` | `ABCDEFGHIJKLMNOPQRSTUVWXYZ` |

### 089. Odd sum below n

Sum all positive odd integers strictly below $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `1` | `0` |
| Even limit | `6` | `9` |
| Odd limit | `7` | `9` |

### 090. Strict sum limit

Find the largest positive $k$ with $\sum_{i=1}^{k}i\lt n$.

- **Input** One integer $n$.
- **Output** Print $k$, or 0 if none exists.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| No valid k | `1` | `0` |
| Exact threshold | `6` | `2` |
| One beyond | `7` | `3` |

### 091. Odd integers below a limit

List positive odd integers below $n$.

- **Input** One integer $n$.
- **Output** Print in ascending order, or `EMPTY`.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `1` | `EMPTY` |
| Boundary | `8` | `1 3 5 7` |
| Full interval | `100` | `1 3 5 7 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 49 51 53 55 57 59 61 63 65 67 69 71 73 75 77 79 81 83 85 87 89 91 93 95 97 99` |

### 092. Greatest common divisor

Find the greatest common divisor of $a$ and $b$.

- **Input** Integers $a,b$.
- **Output** Print one integer.
- **Constraints** $1\le a,b\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1 19` | `1` |
| Equal | `14 14` | `14` |
| Shared factors | `12 18` | `6` |

### 093. Primality

Is $n$ prime?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $-10^9\le n\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Negative | `-3` | `0` |
| Smallest prime | `2` | `1` |
| Square | `121` | `0` |

### 094. Odd integers below a limit with exclusions

List positive odd integers below $n$, excluding 5, 7 and 93.

- **Input** One integer $n$.
- **Output** Print in ascending order, or `EMPTY`.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `1` | `EMPTY` |
| Boundary | `8` | `1 3` |
| Full interval | `100` | `1 3 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 49 51 53 55 57 59 61 63 65 67 69 71 73 75 77 79 81 83 85 87 89 91 95 97 99` |

### 095. Remove negative signs

Replace negative entries by their absolute values.

- **Input** Three decimals $a,b,c$.
- **Output** Print all three values in order.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0 0` | `0 0 0` |
| Mixed | `-2 3 -4.5` | `2 3 4.5` |
| Positive | `1 2 7` | `1 2 7` |

### 096. Piecewise function

Evaluate $f(x)=2x^2+5x+9$ for $x\ge 5$ and $f(x)=-2x^2+4x-9$ otherwise.

- **Input** One decimal $x$.
- **Output** Print the value.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Below | `4.99` | `-38.8402` |
| Boundary | `5` | `84` |
| Above | `6` | `111` |

### 097. Triangle by sides

Classify three proposed side lengths.

- **Input** Three decimals $a,b,c$.
- **Output** Print `EQUILATERAL`, `RIGHT_ISOSCELES`, `RIGHT`, `ISOSCELES` or `SCALENE`. Use the first applicable label. Print `INVALID` if they form no triangle.
- **Constraints** Each length is in $[0,10^4]$.

| Case | Input | Output |
|:---|:---|:---|
| Degenerate | `1 2 3` | `INVALID` |
| Right | `5 3 4` | `RIGHT` |
| Equilateral | `2 2 2` | `EQUILATERAL` |

### 098. Two linear equations

Solve $ax+by=c$ and $dx+ey=f$.

- **Input** Integers $a,b,c,d,e,f$.
- **Output** Print $x$ and $y$, `NONE` if inconsistent, or `MANY` if infinitely many pairs work.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Unique | `1 1 3 1 -1 1` | `2 1` |
| Inconsistent | `0 0 1 1 2 3` | `NONE` |
| Dependent | `1 2 3 2 4 6` | `MANY` |

### 099. Three values in order

Sort the three values using at most one extra numeric variable.

- **Input** Three decimals $a,b,c$.
- **Output** Print them in nondecreasing order.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Equal | `1 1 1` | `1 1 1` |
| Reversed | `3 2 1` | `1 2 3` |
| Mixed | `0 -3.2 1` | `-3.2 0 1` |

### 100. Quadratic equation

Solve $ax^2+bx+c=0$ over the reals.

- **Input** Integer coefficients $a,b,c$.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient is in $[-10^4,10^4]$. Leading zeros are valid.

| Case | Input | Output |
|:---|:---|:---|
| Linear | `0 2 4` | `-2` |
| Identity | `0 0 0` | `ALL` |
| Two roots | `2 3 1` | `-1 -0.5` |

### 101. Days in a month

How many days does the given month have?

- **Input** Integers $m,y$ for month and year.
- **Output** Print the count.
- **Constraints** $1\le m\le 12$, $1\le y\le 9999$.

| Case | Input | Output |
|:---|:---|:---|
| Century | `2 1900` | `28` |
| Leap century | `2 2000` | `29` |
| Thirty days | `4 2026` | `30` |

### 102. Next day

Find the next calendar date.

- **Input** A date in day, month, year order.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. The result must also be valid.

| Case | Input | Output |
|:---|:---|:---|
| Leap day | `28 2 2024` | `29 2 2024` |
| Century | `28 2 1900` | `1 3 1900` |
| Year change | `31 12 2025` | `1 1 2026` |

### 103. Previous day

Find the previous calendar date.

- **Input** A date in day, month, year order.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. The result must also be valid.

| Case | Input | Output |
|:---|:---|:---|
| Leap year | `1 3 2024` | `29 2 2024` |
| Ordinary year | `1 3 2023` | `28 2 2023` |
| Year change | `1 1 2026` | `31 12 2025` |

### 104. Day of year

Find the day number within the year, counting January 1 as day 1.

- **Input** A date in day, month, year order.
- **Output** Print one integer.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| New Year | `1 1 1` | `1` |
| Leap day | `29 2 2000` | `60` |
| Leap year end | `31 12 2024` | `366` |

### 105. Read a 2-digit number

Spell the number in English.

- **Input** One integer $n$.
- **Output** Print lowercase words separated by single spaces. Prefix negative values with “minus”. Omit hyphens and “and”.
- **Constraints** $10\le \lvert n\rvert\le 99$.

| Case | Input | Output |
|:---|:---|:---|
| Teen | `11` | `eleven` |
| Full tens | `20` | `twenty` |
| Negative | `-99` | `minus ninety nine` |

### 106. Read a 3-digit number

Spell the number in English.

- **Input** One integer $n$.
- **Output** Print lowercase words separated by single spaces. Prefix negative values with “minus”. Omit hyphens and “and”.
- **Constraints** $100\le \lvert n\rvert\le 999$.

| Case | Input | Output |
|:---|:---|:---|
| Full hundred | `100` | `one hundred` |
| Internal zero | `105` | `one hundred five` |
| Negative with teen ending | `-819` | `minus eight hundred nineteen` |

### 107. Real nth root

Find $\sqrt[n]{x}$. For even $n$, take the nonnegative real root.

- **Input** Decimal $x$ and integer $n$.
- **Output** Print the root, or `NONE` if it is not real.
- **Constraints** $-10^6\le x\le 10^6$, $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| Negative odd | `-8 3` | `-2` |
| Negative even | `-4 2` | `NONE` |
| Zero | `0 7` | `0` |

### 108. Signed exponent

Evaluate $x^y$ for integer exponents.

- **Input** Integers $x,y$.
- **Output** Print the value or `UNDEFINED` if $x=0$ and $y\le 0$.
- **Constraints** $-100\le x,y\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| Negative power | `2 -3` | `0.125` |
| Indeterminate | `0 0` | `UNDEFINED` |
| Odd power | `-3 3` | `-27` |

### 109. Multiplication table

Print the multiplication tables for integers from $a$ to $b$.

- **Input** Integers $a,b$.
- **Output** For each integer in order, print its products with 1 through 10 on one line.
- **Constraints** $1\le a\le b\le 10$.

| Case | Input | Output |
|:---|:---|:---|
| Identity | `1 1` | `1 2 3 4 5 6 7 8 9 10` |
| Two rows | `2 3` | `2 4 6 8 10 12 14 16 18 20`<br>`3 6 9 12 15 18 21 24 27 30` |
| Last table | `10 10` | `10 20 30 40 50 60 70 80 90 100` |

### 110. Banknote combinations

Pay $t$ thousand đồng using 1,000, 2,000 and 5,000 đồng notes. Find every combination.

- **Input** Integer $t$ in thousands.
- **Output** Print the three nonnegative note counts in denomination order, one triple per line in lexicographic order.
- **Constraints** $0\le t\le 200$.

| Case | Input | Output |
|:---|:---|:---|
| No payment | `0` | `0 0 0` |
| Two denominations | `2` | `0 1 0`<br>`2 0 0` |
| All denominations | `5` | `0 0 1`<br>`1 2 0`<br>`3 1 0`<br>`5 0 0` |

### 111. Four triangle patterns

Draw a centered isosceles triangle (C) or a left-aligned right triangle (L), solid (S) or hollow (H).

- **Input** Integer height $h$ followed by the shape and fill codes.
- **Output** Print the pattern with stars for filled cells and dots for blanks. Keep all $2h-1$ columns for C or $h$ for L. The last row is the base.
- **Constraints** $1\le h\le 100$. Shape C or L, fill S or H.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 L H` | `*` |
| Centered hollow | `4 C H` | `...*...`<br>`..*.*..`<br>`.*...*.`<br>`*******` |
| Solid left | `3 L S` | `*..`<br>`**.`<br>`***` |

### 112. Rectangle patterns

Draw a solid or hollow rectangle.

- **Input** Rows $m$, columns $n$, then S for solid or H for hollow.
- **Output** Print $m$ rows of $n$ characters. Use stars for the shape and dots for empty cells.
- **Constraints** $1\le m,n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One row | `1 4 H` | `****` |
| Hollow | `3 4 H` | `****`<br>`*..*`<br>`****` |
| Solid | `2 3 S` | `***`<br>`***` |

### 113. Sine in radians

Evaluate $\sin x$ in radians without a trigonometric library function.

- **Input** One decimal $x$.
- **Output** Print the result with absolute error at most $10^{-5}$.
- **Constraints** $-1000\le x\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0` | `0` |
| Negative | `-1.57` | `-1` |
| Large angle | `1000` | `0.82688` |

## Unit 04. Functions

[Contents](#contents) · [Conventions](#conventions)

### 115. Student average

Report the arithmetic mean of the math and literature marks.

- **Input** A full name on line 1 and two decimal marks on line 2.
- **Output** Print the name on line 1 and the mean on line 2.
- **Constraints** The name has 1 to 50 characters. Both marks lie in $[0,10]$.

| Case | Input | Output |
|:---|:---|:---|
| Min | `An`<br>`0 0` | `An`<br>`0` |
| Max | `Mai Anh`<br>`10 10` | `Mai Anh`<br>`10` |
| Mixed | `Bao`<br>`5.5 8` | `Bao`<br>`6.75` |

### 116. First integers

Evaluate $\displaystyle\sum_{k=1}^{n}k$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| Minimum | `1` | `1` |
| Two terms | `2` | `3` |
| Upper bound | `100000` | `5000050000` |

### 117. Powers of x

Evaluate $\displaystyle\sum_{k=1}^{n}x^k$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `10` |

### 118. Function versions

Implement exercises 82–113 as separate functions. Run the selected one.

- **Input** An exercise number on line 1, then its complete input.
- **Output** Use the selected exercise’s output format.
- **Constraints** The number is from 82 to 113 inclusive. Its original constraints apply.

| Case | Input | Output |
|:---|:---|:---|
| Quarter | `85`<br>`12` | `4` |
| Prime | `93`<br>`1` | `0` |
| Date | `102`<br>`31 12 2023` | `1 1 2024` |

### 119. Primes below n

List all primes strictly below $n$.

- **Input** One integer $n$.
- **Output** Print them in ascending order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| Minimum | `1` | `EMPTY` |
| Boundary | `4` | `2 3` |
| Larger | `17` | `2 3 5 7 11 13` |

### 120. Nonnegative perfect squares below n

List all nonnegative perfect squares strictly below $n$.

- **Input** One integer $n$.
- **Output** Print them in ascending order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$.

| Case | Input | Output |
|:---|:---|:---|
| Minimum | `1` | `0` |
| Boundary | `4` | `0 1` |
| Larger | `17` | `0 1 4 9 16` |

## Unit 05. One-dimensional arrays

**Array input.** An array has its length $n$ on one line and $n$ space-separated entries on the next. For two arrays, include a separate length for each. Omit the entry line when $n=0$.

**Subarrays.** A subarray is a nonempty contiguous block. Its inclusive endpoints $l,r$ satisfy $1\le l\le r\le n$. List intervals by increasing $l$, then $r$. Use that same order for ties. A single entry is both strictly increasing and strictly decreasing.

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [122](#122-maximum-value) · [142](#142-minimum-value) · [162](#162-product-of-neighbors) · [182](#182-opposite-sign-neighbors) · [203](#203-tens-digit-five) · [223](#223-prime-count) · [243](#243-prime-value) · [263](#263-order-within-signs) · [283](#283-reverse-the-array) · [303](#303-longest-positive-subarray).

### 122. Maximum value

Find the largest entry.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `2.5` |

### 123. First minimum position

Where does the minimum first occur?

- **Input** One integer array $A$.
- **Output** Print its position.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`5` | `1` |
| Tied minimum | `3`<br>`-1 0 -1` | `1` |
| Last entry | `3`<br>`3 1 0` | `3` |

### 124. Even below 2004

Is any entry even and strictly below 2004?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| At limit | `1`<br>`2004` | `0` |
| Below limit | `2`<br>`2002 2005` | `1` |
| Nonpositive | `2`<br>`-2 0` | `1` |

### 125. Primes below 100

Count prime entries below 100.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1`<br>`1` | `0` |
| Around 100 | `2`<br>`97 101` | `1` |
| Repeated prime | `3`<br>`2 2 99` | `2` |

### 126. Negative sum

Sum only the negative entries.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-6` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `-2` |

### 127. Decimal ordering

Sort the array in nondecreasing order.

- **Input** One decimal array $A$.
- **Output** Print the sorted array.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-3 -1.5 -1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `-2 0 1 2.5 2.5` |

### 128. Read decimals

Read and store the array.

- **Input** One decimal array $A$.
- **Output** Print the entries unchanged in input order.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-1.5 -3 -1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `2.5 0 -2 2.5 1` |

### 129. Read integers

Read and store the array.

- **Input** One integer array $A$.
- **Output** Print the entries unchanged in input order.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `5 0 -2 5 1` |

### 130. Write decimals

Write the array on one line.

- **Input** One decimal array $A$.
- **Output** Print the entries unchanged in input order.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-1.5 -3 -1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `2.5 0 -2 2.5 1` |

### 131. Write integers

Write the array on one line.

- **Input** One integer array $A$.
- **Output** Print the entries unchanged in input order.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `5 0 -2 5 1` |

### 132. Even entries

List all even values.

- **Input** One integer array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `EMPTY` |
| Even only | `3`<br>`-2 0 4` | `-2 0 4` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `8 6 4` |

### 133. Negative positions

List the positions of negative entries.

- **Input** One decimal array $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `EMPTY` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `1 2 3` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `3` |

### 134. Maximum value

Find the largest entry.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `2.5` |

### 135. First positive entry

Find the first positive entry.

- **Input** One decimal array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`0` | `-1` |
| One match | `1`<br>`1.5` | `1.5` |
| Several matches | `4`<br>`-3 0 4 1` | `4` |

### 136. Last even entry

Find the last even entry.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `-1` |
| Even only | `3`<br>`-2 0 4` | `4` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `4` |

### 137. Smallest entry position

Find the position of the smallest entry.

- **Input** One decimal array $A$.
- **Output** Print the first minimum position.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `1` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `2` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `3` |

### 138. First even entry position

Find the position of the first even entry.

- **Input** One integer array $A$.
- **Output** Print the position, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `-1` |
| Even only | `3`<br>`-2 0 4` | `1` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `2` |

### 139. Last perfect number position

Find the position of the last perfect number.

- **Input** One integer array $A$.
- **Output** Print the position, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No perfect number | `3`<br>`0 1 -6` | `-1` |
| One match | `1`<br>`6` | `1` |
| Repeated matches | `4`<br>`28 6 5 28` | `4` |

### 140. Smallest positive entry

Find the smallest positive entry.

- **Input** One decimal array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`0` | `-1` |
| One match | `1`<br>`1.5` | `1.5` |
| Several matches | `4`<br>`-3 4 1 1` | `1` |

### 141. Smallest positive entry position

Find the position of the smallest positive entry.

- **Input** One decimal array $A$.
- **Output** Print the position, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`0` | `-1` |
| One match | `1`<br>`1.5` | `1` |
| Several matches | `4`<br>`-3 4 1 1` | `3` |

### 142. Minimum value

Find the smallest entry.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-3` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `-2` |

### 143. First even entry

Find the first even entry.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `-1` |
| Even only | `3`<br>`-2 0 4` | `-2` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `8` |

### 144. First prime

Find the first prime.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `-1` |
| Smallest prime | `1`<br>`2` | `2` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `3` |

### 145. First perfect number

Find the first perfect number.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No perfect number | `3`<br>`0 1 -6` | `-1` |
| One match | `1`<br>`6` | `6` |
| Repeated matches | `4`<br>`28 6 5 28` | `28` |

### 146. First negative entry

Find the first negative entry.

- **Input** One decimal array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No negatives | `1`<br>`0` | `-1` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `-2` |

### 147. Last positive entry

Find the last positive entry.

- **Input** One decimal array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`0` | `-1` |
| One match | `1`<br>`1.5` | `1.5` |
| Several matches | `5`<br>`-3 4 0 1 -1` | `1` |

### 148. Last prime

Find the last prime.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `-1` |
| Smallest prime | `1`<br>`2` | `2` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `11` |

### 149. Last perfect number

Find the last perfect number.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No perfect number | `3`<br>`0 1 -6` | `-1` |
| One match | `1`<br>`6` | `6` |
| Repeated matches | `4`<br>`28 6 5 28` | `28` |

### 150. Largest negative entry

Find the largest negative entry.

- **Input** One decimal array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No negatives | `1`<br>`0` | `-1` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `-2` |

### 151. Largest prime

Find the largest prime.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `-1` |
| Smallest prime | `1`<br>`2` | `2` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `11` |

### 152. Smallest perfect number

Find the smallest perfect number.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No perfect number | `3`<br>`0 1 -6` | `-1` |
| One match | `1`<br>`6` | `6` |
| Repeated matches | `4`<br>`28 6 5 28` | `6` |

### 153. Smallest even entry

Find the smallest even entry.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `-1` |
| Even only | `3`<br>`-2 0 4` | `-2` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `4` |

### 154. Smallest negative entry position

Find the position of the smallest negative entry.

- **Input** One decimal array $A$.
- **Output** Print the position, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No negatives | `1`<br>`0` | `-1` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `2` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `3` |

### 155. Entry farthest from x

Which entry is farthest from $x$?

- **Input** One decimal array $A$. Next line gives a decimal $x$.
- **Output** Print the first value in case of a tie.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$. $-10^4\le x\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One entry | `1`<br>`5`<br>`5` | `5` |
| Tied distance | `2`<br>`-3 3`<br>`0` | `-3` |
| Last farthest | `3`<br>`-1 4.5 9`<br>`2` | `9` |

### 156. Entry closest to x

Which entry is closest to $x$?

- **Input** One decimal array $A$. Next line gives a decimal $x$.
- **Output** Print the first value in case of a tie.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$. $-10^4\le x\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`5`<br>`5` | `5` |
| Tie | `2`<br>`-3 3`<br>`0` | `-3` |
| Unequal distances | `3`<br>`-1 4.5 9`<br>`4` | `4.5` |

### 157. Covering interval

Find the shortest closed interval $[l,r]$ containing every entry.

- **Input** One decimal array $A$.
- **Output** Print $l$ and $r$.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0 0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-3 -1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `-2 2.5` |

### 158. Symmetric interval

Find the least $x\ge 0$ for which $[-x,x]$ contains every entry.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `3` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `2.5` |

### 159. First value above 2003

Find the first value above 2003.

- **Input** One decimal array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`2003` | `-1` |
| One match | `1`<br>`2003.01` | `2003.01` |
| Several matches | `3`<br>`3 2005 2004` | `2005` |

### 160. Last value between minus one and zero

Find the last value strictly between $-1$ and $0$.

- **Input** One decimal array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `2`<br>`-1 0` | `-1` |
| One match | `1`<br>`-0.5` | `-0.5` |
| Several matches | `3`<br>`-0.3 -0.8 1` | `-0.8` |

### 161. First value in range

Find the first value in $[l,r]$.

- **Input** One decimal array $A$. Next line gives decimals $l,r$.
- **Output** Print the value or −1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$. $-10^4\le l\le r\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Outside | `1`<br>`1`<br>`2 3` | `-1` |
| Point interval | `3`<br>`0 2 2`<br>`2 2` | `2` |
| Endpoints | `4`<br>`-2 3 4 7`<br>`-2 4` | `-2` |

### 162. Product of neighbors

Find the first interior position $i$ with $a_i=a_{i-1}a_{i+1}$.

- **Input** One decimal array $A$.
- **Output** Print its position or −1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No interior | `2`<br>`1 2` | `-1` |
| Exact match | `3`<br>`2 6 3` | `2` |
| No match | `3`<br>`2 5 3` | `-1` |

### 163. First nonnegative square

Find the first nonnegative square.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `2`<br>`-1 2` | `-1` |
| One match | `1`<br>`0` | `0` |
| Several matches | `4`<br>`9 2 16 9` | `9` |

### 164. First nonnegative palindrome

Find the first nonnegative palindrome.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `2`<br>`-11 12` | `-1` |
| One match | `1`<br>`0` | `0` |
| Several matches | `3`<br>`23 121 9` | `121` |

### 165. First entry with an odd leading digit

Find the first entry with an odd leading digit.

- **Input** One integer array $A$.
- **Output** Print the value, or -1 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`0` | `-1` |
| One match | `3`<br>`-21 11 49` | `11` |
| Several matches | `4`<br>`123 135 555 -5` | `123` |

### 166. First power of two

Find the first power of two present in the array.

- **Input** One integer array $A$.
- **Output** Print the value, or 0 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `2`<br>`0 -2` | `0` |
| One match | `1`<br>`1` | `1` |
| Several matches | `3`<br>`3 8 2` | `8` |

### 167. Largest entry with only odd digits

Find the largest entry with only odd digits.

- **Input** One integer array $A$.
- **Output** Print the value, or 0 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`0` | `0` |
| One match | `3`<br>`-21 11 49` | `11` |
| Several matches | `4`<br>`123 135 555 -5` | `555` |

### 168. Largest power of five

Find the largest power of five present in the array.

- **Input** One integer array $A$.
- **Output** Print the value, or 0 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `2`<br>`0 10` | `0` |
| One match | `1`<br>`1` | `1` |
| Several matches | `3`<br>`5 125 25` | `125` |

### 169. Next even integer

Find the smallest even integer strictly above every entry.

- **Input** One integer array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Negative | `1`<br>`-3` | `-2` |
| Zero | `1`<br>`0` | `2` |
| Even maximum | `3`<br>`5 6 4` | `8` |

### 170. Next prime

Find the smallest prime strictly above every entry.

- **Input** One integer array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Nonpositive | `2`<br>`-3 0` | `2` |
| Smallest prime | `1`<br>`2` | `3` |
| Composite maximum | `3`<br>`7 9 4` | `11` |

### 171. Array GCD

Find the nonnegative greatest common divisor of all entries.

- **Input** One integer array $A$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 100$, $-1000\le a_i\le 1000$. The GCD of all zeros and any LCM involving zero are 0.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| Mixed signs | `2`<br>`-6 9` | `3` |
| Includes zero | `3`<br>`4 0 8` | `4` |

### 172. Array LCM

Find the nonnegative least common multiple of all entries.

- **Input** One integer array $A$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 100$, $-1000\le a_i\le 1000$. The GCD of all zeros and any LCM involving zero are 0.

| Case | Input | Output |
|:---|:---|:---|
| All zero | `1`<br>`0` | `0` |
| Coprime factors | `2`<br>`-5 7` | `35` |
| Shared factor | `3`<br>`4 6 8` | `24` |

### 173. Rarest digit

Which of the digits present occurs least often?

- **Input** One integer array $A$.
- **Output** Print the smallest tied digit.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| Frequency tie | `2`<br>`12 21` | `1` |
| Repeated digits | `3`<br>`-111 20 0` | `2` |

### 174. Value pairs

List all pairs of values from distinct positions, smaller value first.

- **Input** One decimal array $A$.
- **Output** Print one sorted pair per line in lexicographic order.
- **Constraints** $3\le n\le 200$, $-10^4\le a_i\le 10^4$. All entries differ.

| Case | Input | Output |
|:---|:---|:---|
| Three entries | `3`<br>`3 1 2` | `1 2`<br>`1 3`<br>`2 3` |
| Negative decimal | `3`<br>`-1.5 0 4` | `-1.5 0`<br>`-1.5 4`<br>`0 4` |
| Four entries | `4`<br>`9 1 7 3` | `1 3`<br>`1 7`<br>`1 9`<br>`3 7`<br>`3 9`<br>`7 9` |

### 175. Closest pair

Find the pair from different positions with the smallest absolute difference.

- **Input** One decimal array $A$.
- **Output** Print the lexicographically first sorted pair.
- **Constraints** $3\le n\le 10^5$, $-10^4\le a_i\le 10^4$. All entries differ.

| Case | Input | Output |
|:---|:---|:---|
| Tie | `3`<br>`3 1 2` | `1 2` |
| Negative pair | `3`<br>`-4 -3.5 2` | `-4 -3.5` |
| Late closest pair | `4`<br>`10 0 2 9` | `9 10` |

### 176. Negative values

List negative entries.

- **Input** One decimal array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `EMPTY` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-1.5 -3 -1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `-2` |

### 177. Values in range

List all values in $[l,r]$.

- **Input** One decimal array $A$. Next line gives decimals $l,r$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$. $-10^4\le l\le r\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Outside | `1`<br>`1`<br>`2 3` | `EMPTY` |
| Point interval | `3`<br>`0 2 2`<br>`2 2` | `2 2` |
| Endpoints | `4`<br>`-2 3 4 7`<br>`-2 4` | `-2 3 4` |

### 178. Even values in range

List all even values in $[l,r]$.

- **Input** One integer array $A$. Next line gives integers $l,r$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $-10^4\le l\le r\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Outside | `1`<br>`1`<br>`2 3` | `EMPTY` |
| Point interval | `3`<br>`0 2 2`<br>`2 2` | `2 2` |
| Endpoints | `4`<br>`-2 3 4 7`<br>`-2 4` | `-2 4` |

### 179. Above the next absolute value

List entries $a_i$ with $i\lt n$ and $a_i\gt \lvert a_{i+1}\rvert$.

- **Input** One decimal array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No successor | `1`<br>`5` | `EMPTY` |
| Equal magnitude | `2`<br>`3 -3` | `EMPTY` |
| Several matches | `4`<br>`4 -2 6 1` | `4 6` |

### 180. Between neighbor magnitudes

List interior values with $\lvert a_{i-1}\rvert\lt a_i\lt \lvert a_{i+1}\rvert$.

- **Input** One decimal array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No interior | `2`<br>`1 2` | `EMPTY` |
| Negative neighbors | `3`<br>`-1 2 -3` | `2` |
| Equal boundary | `4`<br>`2 2 3 4` | `3` |

### 181. Adjacent evens

List even entries next to at least one even entry.

- **Input** One integer array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`2` | `EMPTY` |
| Separated | `3`<br>`2 1 4` | `EMPTY` |
| Consecutive | `4`<br>`2 0 4 1` | `2 0 4` |

### 182. Opposite-sign neighbors

List values next to at least one value of the opposite sign.

- **Input** One decimal array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `EMPTY` |
| Zero separator | `3`<br>`-2 0 3` | `EMPTY` |
| Alternating | `4`<br>`-1 2 -3 4` | `-1 2 -3 4` |

### 183. Maximum positions

List the positions of entries equal to the maximum.

- **Input** One decimal array $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `1` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `1 3` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `1 4` |

### 184. Prime positions

List the positions of prime entries.

- **Input** One integer array $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `EMPTY` |
| Smallest prime | `1`<br>`2` | `1` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `2 3 4 5` |

### 185. Square positions

List the positions of nonnegative perfect squares.

- **Input** One integer array $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No squares | `2`<br>`-1 2` | `EMPTY` |
| Zero | `1`<br>`0` | `1` |
| Multiple positions | `4`<br>`9 2 16 9` | `1 3 4` |

### 186. First negative matches

List the positions of entries equal to the first negative value.

- **Input** One decimal array $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`0` | `EMPTY` |
| One match | `1`<br>`-1` | `1` |
| Several matches | `3`<br>`-2 -3 -2` | `1 3` |

### 187. Smallest positive matches

List the positions of entries equal to the smallest positive value.

- **Input** One decimal array $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`0` | `EMPTY` |
| One match | `1`<br>`3` | `1` |
| Several matches | `4`<br>`1 -3 1 5` | `1 3` |

### 188. Largest even matches

List the positions of entries equal to the largest even value.

- **Input** One integer array $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`3` | `EMPTY` |
| One match | `1`<br>`0` | `1` |
| Several matches | `4`<br>`-4 2 3 2` | `2 4` |

### 189. Odd leading digit values

List entries with an odd leading digit.

- **Input** One integer array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `EMPTY` |
| Mixed signs | `3`<br>`-21 11 49` | `11` |
| Several digits | `4`<br>`123 135 555 -5` | `123 135 555 -5` |

### 190. Only odd digits

List entries whose digits are all odd.

- **Input** One integer array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `EMPTY` |
| Mixed signs | `3`<br>`-21 11 49` | `11` |
| Several digits | `4`<br>`123 135 555 -5` | `135 555 -5` |

### 191. Local maxima

List strict local maxima.

- **Input** One decimal array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `EMPTY` |
| Plateau | `3`<br>`2 2 2` | `EMPTY` |
| Peaks and dips | `5`<br>`0 -1 3 1 0` | `0 3` |

### 192. Even leading digit values

List entries with an even leading digit.

- **Input** One integer array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| Mixed signs | `3`<br>`-21 11 49` | `-21 49` |
| Several digits | `4`<br>`123 135 555 -5` | `EMPTY` |

### 193. Powers of three

List entries of the form $3^k$ for integer $k\ge 0$.

- **Input** One integer array $A$.
- **Output** Print the matching values in input order, or 0 if absent.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `2`<br>`0 -3` | `0` |
| One match | `1`<br>`1` | `1` |
| Several matches | `4`<br>`3 9 10 27` | `3 9 27` |

### 194. All closest pairs

Find all distinct value pairs from different positions with the smallest absolute difference.

- **Input** One integer array $A$.
- **Output** Print one sorted pair per line in lexicographic order.
- **Constraints** $3\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One duplicate | `3`<br>`1 1 2` | `1 1` |
| Equal gaps | `4`<br>`-1 0 1 2` | `-1 0`<br>`0 1`<br>`1 2` |
| Two duplicates | `4`<br>`7 7 8 8` | `7 7`<br>`8 8` |

### 196. Negative integer values

List negative entries.

- **Input** One integer array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `EMPTY` |
| All negative | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `-2` |

### 197. Odd leading digit values

List entries with an odd leading digit.

- **Input** One integer array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `EMPTY` |
| Mixed signs | `3`<br>`-21 11 49` | `11` |
| Several digits | `4`<br>`123 135 555 -5` | `123 135 555 -5` |

### 198. Maximum positions

List the positions of entries equal to the maximum.

- **Input** One decimal array $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `1` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `1 3` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `1 4` |

### 199. Prime positions

List the positions of prime entries.

- **Input** One integer array $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `EMPTY` |
| Smallest prime | `1`<br>`2` | `1` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `2 3 4 5` |

### 200. Array sum

Sum every entry.

- **Input** One integer array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-3 -1 -3` | `-7` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `9` |

### 201. Positive sum

Sum positive entries.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No positives | `2`<br>`0 -3` | `0` |
| One positive | `1`<br>`1.5` | `1.5` |
| Mixed signs | `4`<br>`1 -5 4 16` | `21` |

### 202. Odd leading digit sum

Sum entries with an odd leading digit.

- **Input** One integer array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| Mixed signs | `3`<br>`-21 11 49` | `11` |
| Several digits | `4`<br>`123 135 555 -5` | `808` |

### 203. Tens digit five

Sum entries whose tens digit is 5.

- **Input** One integer array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Single digit | `1`<br>`5` | `0` |
| Either sign | `2`<br>`50 -59` | `-9` |
| Three digits | `3`<br>`150 15 55` | `205` |

### 204. Above predecessor

Sum entries larger than their immediate predecessor.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No predecessor | `1`<br>`1` | `0` |
| Constant | `2`<br>`2 2` | `0` |
| Two increases | `4`<br>`1 3 2 5` | `8` |

### 205. Sum above the next absolute value

Sum entries $a_i$ with $i\lt n$ and $a_i\gt \lvert a_{i+1}\rvert$.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No successor | `1`<br>`5` | `0` |
| Equal magnitude | `2`<br>`3 -3` | `0` |
| Several matches | `4`<br>`4 -2 6 1` | `10` |

### 206. Local maximum sum

Sum strict local maxima.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `0` |
| Plateau | `3`<br>`2 2 2` | `0` |
| Peaks and dips | `5`<br>`0 -1 3 1 0` | `3` |

### 207. Local extremum sum

Sum strict local maxima and minima.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `0` |
| Plateau | `3`<br>`2 2 2` | `0` |
| Peaks and dips | `5`<br>`0 -1 3 1 0` | `2` |

### 208. Square sum

Sum nonnegative perfect squares.

- **Input** One integer array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No squares | `2`<br>`-1 2` | `0` |
| Zero | `1`<br>`0` | `0` |
| Repeated squares | `4`<br>`9 2 16 9` | `34` |

### 209. Palindrome sum

Sum nonnegative palindromes.

- **Input** One integer array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| Negative excluded | `2`<br>`12 -11` | `0` |
| All palindromes | `3`<br>`101 44 6` | `151` |

### 210. Even leading digit sum

Sum entries with an even leading digit.

- **Input** One integer array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| Mixed signs | `3`<br>`-21 11 49` | `28` |
| Several digits | `4`<br>`123 135 555 -5` | `0` |

### 211. Prime average

Find the arithmetic mean of prime entries.

- **Input** One integer array $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `NONE` |
| Smallest prime | `1`<br>`2` | `2` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `4.75` |

### 212. Positive average

Find the arithmetic mean of positive entries.

- **Input** One decimal array $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No positives | `2`<br>`0 -3` | `NONE` |
| One positive | `1`<br>`1.5` | `1.5` |
| Mixed signs | `4`<br>`1 -5 4 16` | `7` |

### 213. Mean above x

Find the arithmetic mean of values strictly above $x$.

- **Input** One decimal array $A$. Next line gives a decimal $x$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$. $-10^4\le x\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| At threshold | `1`<br>`0`<br>`0` | `NONE` |
| One above | `2`<br>`1 2`<br>`1` | `2` |
| Several above | `3`<br>`2 3 -1`<br>`-1` | `2.5` |

### 214. Positive geometric mean

Find the geometric mean of positive entries.

- **Input** One decimal array $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No positives | `2`<br>`0 -3` | `NONE` |
| One positive | `1`<br>`1.5` | `1.5` |
| Mixed signs | `4`<br>`1 -5 4 16` | `4` |

### 215. Mean pair distance

Find the mean of $\lvert a_i-a_j\rvert$ over all $i\lt j$.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $2\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Repeated value | `2`<br>`1 1` | `0` |
| Opposite signs | `2`<br>`-3 4` | `7` |
| Uneven gaps | `3`<br>`1 2 5` | `2.666667` |

### 216. Even count

Count all even values, including zero.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `0` |
| Even only | `3`<br>`-2 0 4` | `3` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `3` |

### 217. Positive multiples of seven

Count positive multiples of 7.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| Opposite signs | `2`<br>`-7 7` | `1` |
| Repeated multiple | `3`<br>`14 14 3` | `2` |

### 218. Palindrome count

Count nonnegative palindromes.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `1` |
| Negative excluded | `2`<br>`12 -11` | `0` |
| All palindromes | `3`<br>`101 44 6` | `3` |

### 219. Target frequency

Count entries equal to $x$.

- **Input** One integer array $A$. Next line gives an integer $x$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $-10^6\le x\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`1`<br>`0` | `0` |
| Singleton | `1`<br>`2`<br>`2` | `1` |
| Repeated | `3`<br>`0 -1 0`<br>`0` | `2` |

### 220. Final digit five

Count entries ending in the digit 5.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| Negative ending | `1`<br>`-5` | `1` |
| Mixed endings | `3`<br>`15 25 52` | `2` |

### 221. Compare parity counts

Compare the number of even entries with the number of odd entries.

- **Input** One integer array $A$.
- **Output** Print $-1$ if evens outnumber odds, $0$ for a tie, or $1$ if odds outnumber evens.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| More even | `1`<br>`0` | `-1` |
| Equal counts | `2`<br>`1 2` | `0` |
| More odd | `3`<br>`1 3 4` | `1` |

### 222. Local extremum count

Count strict local maxima and minima.

- **Input** One decimal array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `0` |
| Plateau | `3`<br>`2 2 2` | `0` |
| Peaks and dips | `5`<br>`0 -1 3 1 0` | `4` |

### 223. Prime count

Count prime entries.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `0` |
| Smallest prime | `1`<br>`2` | `1` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `4` |

### 224. Perfect numbers

Count perfect numbers.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No perfect number | `3`<br>`0 1 -6` | `0` |
| One match | `1`<br>`6` | `1` |
| Repeated matches | `4`<br>`28 6 5 28` | `3` |

### 225. Maximum count

Count entries equal to the maximum.

- **Input** One decimal array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `1` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `2` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `2` |

### 226. Adjacent evens

Count adjacent pairs where both are even.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| One value | `1`<br>`2` | `0` |
| Separated | `3`<br>`2 3 4` | `0` |
| Overlapping pairs | `3`<br>`0 2 4` | `2` |

### 227. Sign changes

Count adjacent pairs where their signs are opposite.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`-1` | `0` |
| Zero separator | `3`<br>`-1 0 1` | `0` |
| Alternating | `3`<br>`-2 3 -1` | `2` |

### 228. Growing magnitude

Count adjacent pairs where they have the same nonzero sign and the second has greater absolute value.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`2` | `0` |
| Equal magnitudes | `3`<br>`2 2 0` | `0` |
| Both signs | `4`<br>`-2 -3 1 4` | `2` |

### 229. Distinct count

How many different values occur?

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `1` |
| All equal | `3`<br>`3 3 3` | `1` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `3` |

### 230. Frequency table

Report each distinct value and its frequency.

- **Input** One integer array $A$.
- **Output** Print one value and count per line in first-appearance order.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `0 1` |
| All equal | `3`<br>`3 3 3` | `3 3` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `5 2`<br>`1 2`<br>`2 1` |

### 231. Values seen exactly once

Which values occur exactly once?

- **Input** One integer array $A$.
- **Output** Print each selected value once in first-appearance order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `0` |
| All equal | `3`<br>`3 3 3` | `EMPTY` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `2` |

### 232. Values seen at least twice

Which values occur at least twice?

- **Input** One integer array $A$.
- **Output** Print each selected value once in first-appearance order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `EMPTY` |
| All equal | `3`<br>`3 3 3` | `3` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `5 1` |

### 233. Frequency table

Report each distinct value and its frequency.

- **Input** One integer array $A$.
- **Output** Print one value and count per line in first-appearance order.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `0 1` |
| All equal | `3`<br>`3 3 3` | `3 3` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `5 2`<br>`1 2`<br>`2 1` |

### 234. Exclusive value count

How many distinct values occur in exactly one array?

- **Input** Two integer arrays $A,B$, each with its own length.
- **Output** Print the count.
- **Constraints** $1\le n,m\le 10^5$, entries in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Identical | `1`<br>`1`<br>`1`<br>`1` | `0` |
| Overlap | `3`<br>`1 1 2`<br>`2`<br>`2 3` | `2` |
| Disjoint | `2`<br>`0 5`<br>`2`<br>`-1 4` | `4` |

### 235. Exclusive values

List distinct values appearing in exactly one array.

- **Input** Two integer arrays $A,B$, each with its own length.
- **Output** Print in ascending order, or `EMPTY`.
- **Constraints** $1\le n,m\le 10^5$, entries in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Identical | `1`<br>`1`<br>`1`<br>`1` | `EMPTY` |
| Overlap | `3`<br>`1 1 2`<br>`2`<br>`2 3` | `1 3` |
| Disjoint | `2`<br>`0 5`<br>`2`<br>`-1 4` | `-1 0 4 5` |

### 236. Overlapping matches

Count occurrences of $A$ as a contiguous block in $B$, including overlaps.

- **Input** Two integer arrays $A,B$, each with its own length.
- **Output** Print the count.
- **Constraints** $1\le n,m\le 1000$, entries in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Pattern longer | `2`<br>`2 1`<br>`1`<br>`2` | `0` |
| Exact match | `2`<br>`1 2`<br>`2`<br>`1 2` | `1` |
| Overlapping | `2`<br>`1 1`<br>`3`<br>`1 1 1` | `2` |

### 237. Most frequent entries

Which values share the highest frequency?

- **Input** One integer array $A$.
- **Output** Print each selected value once in first-appearance order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `0` |
| All equal | `3`<br>`3 3 3` | `3` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `5 1` |

### 238. Most frequent entries

Which values share the highest frequency?

- **Input** One integer array $A$.
- **Output** Print each selected value once in first-appearance order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `0` |
| All equal | `3`<br>`3 3 3` | `3` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `5 1` |

### 239. Distinct primes

How many different prime values occur?

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `0` |
| Smallest prime | `1`<br>`2` | `1` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `3` |

### 240. Zero

Is zero present?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero alone | `1`<br>`0` | `1` |
| Absent | `1`<br>`1` | `0` |
| Interior zero | `3`<br>`1 0 -1` | `1` |

### 241. Consecutive zeros

Are two consecutive entries both zero?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Single zero | `1`<br>`0` | `0` |
| Separated | `3`<br>`0 1 0` | `0` |
| Consecutive | `3`<br>`1 0 0` | `1` |

### 242. Even value

Is there an even entry?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `0` |
| Even only | `3`<br>`-2 0 4` | `1` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `1` |

### 243. Prime value

Is there a prime entry?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `0` |
| Smallest prime | `1`<br>`2` | `1` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `1` |

### 244. Large perfect numbers

Is the array free of perfect numbers greater than 256?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Small perfect | `1`<br>`28` | `1` |
| At threshold | `2`<br>`256 257` | `1` |
| Large perfect | `2`<br>`6 496` | `0` |

### 245. All even

Are all entries even?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `0` |
| Even only | `3`<br>`-2 0 4` | `1` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `0` |

### 246. Mirror order

Is the array identical when read backward?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`5` | `1` |
| Even length | `4`<br>`1 2 2 1` | `1` |
| Asymmetric | `3`<br>`1 2 3` | `0` |

### 247. Odd adjacent sums

Is every adjacent sum odd?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Alternating | `3`<br>`1 2 3` | `1` |
| Same parity | `2`<br>`0 2` | `0` |

### 248. Increasing sequence

Is the array strictly increasing?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Strict rise | `3`<br>`1 2 3` | `1` |
| Tie | `3`<br>`1 1 2` | `0` |

### 249. Decreasing sequence

Is the array strictly decreasing?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Strict fall | `3`<br>`3 2 1` | `1` |
| Tie | `3`<br>`2 2 1` | `0` |

### 250. Arithmetic progression

Does the sequence have a constant difference?

- **Input** One integer array $A$.
- **Output** Print 1 and the difference, or just 0 if absent. For a singleton use difference 0.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`5` | `1 0` |
| Negative step | `3`<br>`5 3 1` | `1 -2` |
| Uneven steps | `3`<br>`1 2 4` | `0` |

### 251. Constant sequence

Are all entries equal?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `1` |
| All equal | `3`<br>`3 3 3` | `1` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `0` |

### 252. Wave

Is every interior entry a strict local maximum or minimum?

- **Input** One integer array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No interior | `2`<br>`1 1` | `1` |
| Alternating | `4`<br>`1 3 1 4` | `1` |
| Tied neighbors | `3`<br>`1 2 2` | `0` |

### 253. Inclusion

Is every distinct entry of $A$ present in $B$?

- **Input** Two integer arrays $A,B$, each with its own length.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n,m\le 10^5$, entries in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Repeated subset | `2`<br>`1 1`<br>`1`<br>`1` | `1` |
| Missing entry | `2`<br>`1 3`<br>`2`<br>`1 2` | `0` |
| Proper subset | `2`<br>`2 1`<br>`3`<br>`1 2 4` | `1` |

### 254. Record highs

Count entries strictly greater than every earlier entry. Include the first.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`7` | `1` |
| Tied values | `3`<br>`2 2 2` | `1` |
| Several records | `4`<br>`-3 -1 -2 4` | `3` |

### 255. All entries in nondecreasing order

Sort all entries in nondecreasing order.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `2 2 3 3` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `-4 -2 0 1 3 5` |

### 256. All entries in nonincreasing order

Sort all entries in nonincreasing order.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `3 3 2 2` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `5 3 1 0 -2 -4` |

### 257. Odd entries in nondecreasing order

Sort odd entries in nondecreasing order. Keep other positions unchanged.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `3 3 2 2` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `1 -4 3 0 -2 5` |

### 258. Primes in nondecreasing order

Sort primes in nondecreasing order. Keep other positions unchanged.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `1`<br>`1` | `1` |
| Equal primes | `2`<br>`3 3` | `3 3` |
| Fixed composite | `4`<br>`7 4 3 2` | `2 4 3 7` |

### 259. Perfect numbers in nonincreasing order

Sort perfect numbers in nonincreasing order. Keep other positions unchanged.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No matches | `1`<br>`1` | `1` |
| Equal perfects | `2`<br>`6 6` | `6 6` |
| Fixed nonmatch | `4`<br>`6 7 28 496` | `496 7 28 6` |

### 260. Same multiset

Is $B$ a permutation of $A$, including multiplicities?

- **Input** Two integer arrays $A,B$, each with its own length.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n,m\le 10^5$, entries in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Identical | `1`<br>`1`<br>`1`<br>`1` | `1` |
| Wrong counts | `3`<br>`1 1 2`<br>`3`<br>`1 2 2` | `0` |
| Reordered | `3`<br>`3 1 1`<br>`3`<br>`1 3 1` | `1` |

### 261. Positive entries in nondecreasing order

Sort positive entries in nondecreasing order. Keep other positions unchanged.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `2 2 3 3` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `1 -4 3 0 -2 5` |

### 262. Order within parity

Sort evens and odds separately in ascending order. Keep the parity of each position.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `3 3 2 2` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `1 -4 3 -2 0 5` |

### 263. Order within signs

Sort positives ascending and negatives descending. Preserve each sign and every zero.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `2 2 3 3` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `1 -2 3 0 -4 5` |

### 264. Merge in ascending order

Merge both arrays in ascending order, including duplicates.

- **Input** Two integer arrays $A,B$, each with its own length.
- **Output** Print the resulting array.
- **Constraints** $1\le n,m\le 10^5$, entries in $[-10^6,10^6]$. Both arrays are nondecreasing.

| Case | Input | Output |
|:---|:---|:---|
| Equal values | `1`<br>`1`<br>`1`<br>`1` | `1 1` |
| Disjoint ranges | `2`<br>`1 2`<br>`2`<br>`3 4` | `1 2 3 4` |
| Interleaved | `3`<br>`-2 1 3`<br>`2`<br>`0 1` | `-2 0 1 1 3` |

### 265. Descending merge

Merge both arrays in descending order, including duplicates.

- **Input** Two integer arrays $A,B$, each with its own length.
- **Output** Print the resulting array.
- **Constraints** $1\le n,m\le 10^5$, entries in $[-10^6,10^6]$. Both arrays are nondecreasing.

| Case | Input | Output |
|:---|:---|:---|
| Equal values | `1`<br>`1`<br>`1`<br>`1` | `1 1` |
| Disjoint ranges | `2`<br>`1 2`<br>`2`<br>`3 4` | `4 3 2 1` |
| Interleaved | `3`<br>`-2 1 3`<br>`2`<br>`0 1` | `3 1 1 0 -2` |

### 266. Insert at a position

Insert $x$ into position $k$ of the new array.

- **Input** One integer array $A$. Next line gives integers $k,x$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $1\le k\le n+1$, $-10^6\le x\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Front | `1`<br>`1`<br>`1 9` | `9 1` |
| Append | `2`<br>`1 2`<br>`3 5` | `1 2 5` |
| Middle | `2`<br>`1 3`<br>`2 2` | `1 2 3` |

### 267. Maintain descending order

Keep the running array in descending order after each insertion.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 3000$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `3 3 2 2` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `5 3 1 0 -2 -4` |

### 268. Parity flags

Replace each even value with 0 and each odd value with 1.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `1` |
| Even only | `3`<br>`-2 0 4` | `0 0 0` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `1 0 1 0 0` |

### 269. Sorted insertion

Insert $x$ into the nondecreasing array and preserve its order.

- **Input** One integer array $A$. Next line gives an integer $x$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. Input is nondecreasing. $-10^6\le x\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| New minimum | `1`<br>`2`<br>`1` | `1 2` |
| New maximum | `2`<br>`1 2`<br>`3` | `1 2 3` |
| Duplicate | `3`<br>`1 2 2`<br>`2` | `1 2 2 2` |

### 270. Maintain ascending order

Keep the running array in ascending order after each insertion.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 3000$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `2 2 3 3` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `-4 -2 0 1 3 5` |

### 271. Delete by position

Remove the entry at $k$.

- **Input** One integer array $A$. Next line gives integer $k$.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| Only entry | `1`<br>`5`<br>`1` | `EMPTY` |
| First | `3`<br>`1 2 3`<br>`1` | `2 3` |
| Last | `3`<br>`1 2 3`<br>`3` | `1 2` |

### 272. Remove maximum values

Remove all maximum values.

- **Input** One decimal array $A$.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `EMPTY` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-3` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `0 -2 1` |

### 273. Remove negative values

Remove all negative values.

- **Input** One integer array $A$.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-3 -1 -3` | `EMPTY` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `5 0 5 1` |

### 274. Remove even values

Remove all even values.

- **Input** One integer array $A$.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `3` |
| Even only | `3`<br>`-2 0 4` | `EMPTY` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `9 7` |

### 275. Remove perfect squares

Remove all perfect squares.

- **Input** One integer array $A$.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No squares | `2`<br>`-1 2` | `-1 2` |
| Zero | `1`<br>`0` | `EMPTY` |
| Repeated squares | `4`<br>`9 2 16 9` | `2` |

### 276. Remove x

Delete every occurrence of $x$.

- **Input** One integer array $A$. Next line gives an integer $x$.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $-10^6\le x\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Only entry | `1`<br>`1`<br>`1` | `EMPTY` |
| Absent | `2`<br>`1 3`<br>`2` | `1 3` |
| Repeated | `3`<br>`2 2 3`<br>`2` | `3` |

### 277. Remove prime values

Remove all prime values.

- **Input** One integer array $A$.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `1 0 -2` |
| One prime | `1`<br>`2` | `EMPTY` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `4 9` |

### 278. Keep first occurrences

Keep only the first occurrence of each value.

- **Input** One integer array $A$.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `0` |
| All equal | `3`<br>`3 3 3` | `3` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `5 1 2` |

### 279. Remove all repeats

Delete every occurrence of values that occur more than once.

- **Input** One integer array $A$.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `0` |
| All equal | `3`<br>`3 3 3` | `EMPTY` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `2` |

### 280. Ones first

Put ones first. Preserve order within each group.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All ones | `3`<br>`1 1 1` | `1 1 1` |
| Mixed values | `7`<br>`3 0 4 1 -6 0 5` | `1 3 0 4 -6 0 5` |

### 281. Evens, zeros and odds

Put nonzero evens first, then zeros, then odds. Preserve order within each group.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All ones | `3`<br>`1 1 1` | `1 1 1` |
| Mixed values | `7`<br>`3 0 4 1 -6 0 5` | `4 -6 0 0 3 1 5` |

### 282. Multiples of three first

Put multiples of 3 first. Preserve order within each group.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All ones | `3`<br>`1 1 1` | `1 1 1` |
| Mixed values | `7`<br>`3 0 4 1 -6 0 5` | `3 0 -6 0 4 1 5` |

### 283. Reverse the array

Reverse the order of every entry.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `2 2 3 3` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `1 -2 0 3 -4 5` |

### 284. Reverse even entries

Reverse the even entries within their original slots. Other positions stay fixed.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `3 3 2 2` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `5 -2 3 0 -4 1` |

### 285. Reverse positive entries

Reverse the positive entries within their original slots. Other positions stay fixed.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `2 2 3 3` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `1 -4 3 0 -2 5` |

### 286. Rotate left

Rotate the array left by $k$ places.

- **Input** One integer array $A$. Next line gives integer $k$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $0\le k\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| No shift | `2`<br>`1 2`<br>`0` | `1 2` |
| Full turn | `2`<br>`1 2`<br>`2` | `1 2` |
| More than length | `3`<br>`1 2 3`<br>`4` | `2 3 1` |

### 287. Rotate right

Rotate the array right by $k$ places.

- **Input** One integer array $A$. Next line gives integer $k$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $0\le k\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| No shift | `2`<br>`1 2`<br>`0` | `1 2` |
| Full turn | `2`<br>`1 2`<br>`2` | `1 2` |
| More than length | `3`<br>`1 2 3`<br>`4` | `3 1 2` |

### 288. Parity colors

Label even numbers yellow and odd numbers white.

- **Input** One integer array $A$.
- **Output** Prefix each value with Y: or W: and print in order.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `W:3` |
| Even only | `3`<br>`-2 0 4` | `Y:-2 Y:0 Y:4` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `W:9 Y:8 W:7 Y:6 Y:4` |

### 289. Two parity rows

Separate even and odd values while preserving their order.

- **Input** One integer array $A$.
- **Output** Print evens on line 1 and odds on line 2. Use `EMPTY` for an empty row.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `EMPTY`<br>`3` |
| Even only | `3`<br>`-2 0 4` | `-2 0 4`<br>`EMPTY` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `8 6 4`<br>`9 7` |

### 290. Reverse even and odd entries

Reverse the even and odd entries separately in their original slots.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `3 3 2 2` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `1 -2 3 0 -4 5` |

### 291. Swap the extremes

Exchange every minimum with the maximum and vice versa.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`0` | `0` |
| All equal | `3`<br>`3 3 3` | `3 3 3` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `1 5 5 1 2` |

### 292. Nearest integers

Round each entry to the nearest integer, breaking half ties away from zero.

- **Input** One decimal array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| Half ties | `2`<br>`-1.5 1.5` | `-2 2` |
| Either side | `3`<br>`1.49 -1.51 2` | `1 -2 2` |

### 293. All subarrays

List nonempty subarrays.

- **Input** One integer array $A$.
- **Output** Print one pair $l,r$ per line, or `EMPTY`.
- **Constraints** $1\le n\le 100$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`2` | `1 1` |
| Repeated value | `2`<br>`1 1` | `1 1`<br>`1 2`<br>`2 2` |
| Three entries | `3`<br>`3 1 2` | `1 1`<br>`1 2`<br>`1 3`<br>`2 2`<br>`2 3`<br>`3 3` |

### 294. At least three

List subarrays of length at least 3.

- **Input** One integer array $A$.
- **Output** Print one pair $l,r$ per line, or `EMPTY`.
- **Constraints** $1\le n\le 100$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Too short | `2`<br>`1 2` | `EMPTY` |
| Exactly three | `3`<br>`3 2 1` | `1 3` |
| Overlapping | `4`<br>`1 1 2 4` | `1 3`<br>`1 4`<br>`2 4` |

### 295. Increasing runs

List strictly increasing subarrays.

- **Input** One integer array $A$.
- **Output** Print one pair $l,r$ per line, or `EMPTY`.
- **Constraints** $1\le n\le 100$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`5` | `1 1` |
| Tied neighbors | `2`<br>`1 1` | `1 1`<br>`2 2` |
| Break in order | `3`<br>`1 3 2` | `1 1`<br>`1 2`<br>`2 2`<br>`3 3` |

### 296. Runs containing a maximum

List strictly increasing subarrays containing the array maximum.

- **Input** One integer array $A$.
- **Output** Print one pair $l,r$ per line, or `EMPTY`.
- **Constraints** $1\le n\le 100$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`5` | `1 1` |
| Tied maxima | `2`<br>`2 2` | `1 1`<br>`2 2` |
| Interior maximum | `3`<br>`1 3 2` | `1 2`<br>`2 2` |

### 297. Increasing sums

Report the sum of each of the strictly increasing subarrays.

- **Input** One integer array $A$.
- **Output** Print the sums on one line in interval order.
- **Constraints** $1\le n\le 100$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| Tied neighbors | `2`<br>`2 2` | `2 2` |
| Mixed signs | `3`<br>`-1 2 3` | `-1 1 4 2 5 3` |

### 298. Increasing runs of length two or more

Count strictly increasing subarrays of length at least 2.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 1500$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `0` |
| Tied neighbors | `2`<br>`1 1` | `0` |
| Strict rise | `3`<br>`1 2 3` | `3` |

### 299. Positive runs

List all-positive subarrays of length at least 2.

- **Input** One integer array $A$.
- **Output** Print one pair $l,r$ per line, or `EMPTY`.
- **Constraints** $1\le n\le 100$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `EMPTY` |
| Zero separator | `3`<br>`2 0 3` | `EMPTY` |
| All positive | `3`<br>`1 2 3` | `1 2`<br>`1 3`<br>`2 3` |

### 300. Decreasing subarrays

Count strictly decreasing subarrays, including singletons.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 1500$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`2` | `1` |
| Tied neighbors | `2`<br>`1 1` | `2` |
| Strict fall | `3`<br>`3 2 1` | `6` |

### 301. Contiguous match

Does $A$ occur contiguously in $B$?

- **Input** Two integer arrays $A,B$, each with its own length.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n,m\le 1000$, entries in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Pattern longer | `2`<br>`2 1`<br>`1`<br>`2` | `0` |
| Exact match | `2`<br>`1 2`<br>`2`<br>`1 2` | `1` |
| Overlapping | `2`<br>`1 1`<br>`3`<br>`1 1 1` | `1` |

### 302. Overlapping matches

Count occurrences of $A$ as a contiguous block in $B$, including overlaps.

- **Input** Two integer arrays $A,B$, each with its own length.
- **Output** Print the count.
- **Constraints** $1\le n,m\le 1000$, entries in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Pattern longer | `2`<br>`2 1`<br>`1`<br>`2` | `0` |
| Exact match | `2`<br>`1 2`<br>`2`<br>`1 2` | `1` |
| Overlapping | `2`<br>`1 1`<br>`3`<br>`1 1 1` | `2` |

### 303. Longest positive subarray

Find the longest all-positive subarray.

- **Input** One integer array $A$.
- **Output** Print $l,r$, or `NONE` if absent.
- **Constraints** $1\le n\le 1500$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No positives | `2`<br>`0 -1` | `NONE` |
| Length tie | `3`<br>`2 0 3` | `1 1` |
| All positive | `3`<br>`1 2 3` | `1 3` |

### 304. Target sum

Find a subarray with sum $M$.

- **Input** One integer array $A$. Next line gives integer $M$.
- **Output** Print $l,r$, or `NONE` if absent.
- **Constraints** $1\le n\le 1500$, $-10^6\le a_i\le 10^6$. $-10^9\le M\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1`<br>`1`<br>`0` | `NONE` |
| Zero target | `2`<br>`0 0`<br>`0` | `1 1` |
| Negative entry | `3`<br>`2 -1 3`<br>`1` | `1 2` |

### 305. Best positive subarray

Find an all-positive subarray of maximum sum.

- **Input** One integer array $A$.
- **Output** Print $l,r$, or `NONE` if absent.
- **Constraints** $1\le n\le 1500$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No positives | `2`<br>`-2 0` | `NONE` |
| Tied sums | `3`<br>`2 0 2` | `1 1` |
| Separated runs | `4`<br>`1 2 -1 5` | `4 4` |

### 306. Maximum subarray

Find a nonempty subarray of maximum sum.

- **Input** One integer array $A$.
- **Output** Print $l,r$, or `NONE` if absent.
- **Constraints** $1\le n\le 1500$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| All negative | `2`<br>`-3 -1` | `2 2` |
| Tied sums | `2`<br>`0 0` | `1 1` |
| Interior loss | `4`<br>`2 -1 3 -5` | `1 3` |

### 307. Odd entries

List odd entries.

- **Input** One integer array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `3` |
| Even only | `3`<br>`-2 0 4` | `EMPTY` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `9 7` |

### 308. Negative integer values

Create a new array containing only the negative entries.

- **Input** One integer array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `EMPTY` |
| All negative | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `-2` |

### 309. Neighbor sums

For every position, report the sum of its existing immediate neighbors.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No neighbors | `1`<br>`9` | `0` |
| Endpoints | `2`<br>`2 3` | `3 2` |
| Interior cells | `4`<br>`1 -5 2 0` | `-5 3 -5 2` |

### 310. Prime values

Create a new array containing only the prime entries.

- **Input** One integer array $A$.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `EMPTY` |
| Smallest prime | `1`<br>`2` | `2` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `3 2 3 11` |

## Unit 06. Rectangular matrices

**Matrix input.** The first line gives $m$ rows and $n$ columns. The next $m$ lines have $n$ entries each. Matrix output gives only the rows. Row-major order means left to right, then top to bottom.

**Border order.** Begin at the top left, move clockwise along the top, right, bottom and left edges, and visit each cell once. For a single row or column, use left to right or top to bottom. A clockwise shift moves each value to the next position in this order.

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [311](#311-read-integer-matrix) · [331](#331-specified-row-sum) · [351](#351-only-positive-values) · [371](#371-rows-containing-a-maximum) · [391](#391-maximum-rectangle) · [411](#411-extract-even-entries).

### 311. Read integer matrix

Read the matrix in row order.

- **Input** One integer matrix $A$.
- **Output** Print the rows unchanged.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Single row | `1 3`<br>`3 1 -2` | `3 1 -2` |
| Rectangular | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2 -3 2`<br>`0 4 -1` |

### 312. Read decimal matrix

Read the matrix in row order.

- **Input** One decimal matrix $A$.
- **Output** Print the rows unchanged.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `0` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `-1.5 -2 -1.5` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5 0 -1`<br>`1 -3.5 2.5` |

### 313. Write integer matrix

Write the matrix in row order.

- **Input** One integer matrix $A$.
- **Output** Print the rows unchanged.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Single row | `1 3`<br>`3 1 -2` | `3 1 -2` |
| Rectangular | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2 -3 2`<br>`0 4 -1` |

### 314. Write decimal matrix

Write the matrix in row order.

- **Input** One decimal matrix $A$.
- **Output** Print the rows unchanged.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `0` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `-1.5 -2 -1.5` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5 0 -1`<br>`1 -3.5 2.5` |

### 315. Global maximum

Find the largest entry.

- **Input** One decimal matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `0` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `-1.5` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5` |

### 316. Even below 2015

Does any even entry fall strictly below 2015?

- **Input** One integer matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Above limit | `1 1`<br>`2016` | `0` |
| Below limit | `2 2`<br>`2014 2015`<br>`2015 2017` | `1` |
| Nonpositive | `2 2`<br>`0 -1`<br>`-2 9` | `1` |

### 317. Prime count

Count all prime entries.

- **Input** One integer matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `1 1`<br>`1` | `0` |
| Repeated prime | `1 2`<br>`2 2` | `2` |
| Mixed values | `2 3`<br>`9 3 4`<br>`7 11 -5` | `3` |

### 318. Negative sum

Add all negative entries.

- **Input** One decimal matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `0` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `-5` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `-4.5` |

### 319. Order the matrix

Sort all entries in ascending row-major order.

- **Input** One decimal matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `0` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `-2 -1.5 -1.5` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `-3.5 -1 0`<br>`1 2.5 2.5` |

### 320. Positive sum

Sum positive entries.

- **Input** One decimal matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `0` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `0` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `6` |

### 321. Odd product

Multiply odd entries.

- **Input** One integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 30$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One odd | `1 1`<br>`1` | `1` |
| Even row | `1 2`<br>`0 2` | `1` |
| Mixed parity | `2 3`<br>`3 4 5`<br>`6 -4 2` | `15` |

### 322. Row sum

Sum all entries in row $k$.

- **Input** One decimal matrix $A$. Next line gives row index $k$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le m$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0`<br>`1` | `0` |
| Negative row | `1 3`<br>`-1.5 -2 -1.5`<br>`1` | `-5` |
| Mixed row | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `0` |

### 323. Positive column product

Multiply positive entries in column $k$.

- **Input** One decimal matrix $A$. Next line gives column index $k$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| No positive entry | `1 1`<br>`0`<br>`1` | `1` |
| One factor | `1 2`<br>`-2 1.5`<br>`2` | `1.5` |
| Several factors | `3 2`<br>`0 2`<br>`4 -1`<br>`0 3`<br>`2` | `6` |

### 324. Positive row sum

Sum positive entries in row $k$.

- **Input** One decimal matrix $A$. Next line gives row index $k$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le m$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0`<br>`1` | `0` |
| Negative row | `1 3`<br>`-1.5 -2 -1.5`<br>`1` | `0` |
| Mixed row | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `3.5` |

### 325. Even column product

Multiply even entries in column $k$.

- **Input** One integer matrix $A$. Next line gives column index $k$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| No even entry | `1 1`<br>`1`<br>`1` | `1` |
| Zero factor | `1 2`<br>`1 0`<br>`2` | `0` |
| Negative product | `2 2`<br>`-1 -4`<br>`0 2`<br>`2` | `-8` |

### 326. Positive mean

Find the arithmetic mean of positive entries.

- **Input** One decimal matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `NONE` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `NONE` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2` |

### 327. Border sum

Add the border values. Count each cell once.

- **Input** One decimal matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Single row | `1 3`<br>`1 2 3` | `6` |
| Interior excluded | `3 3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `40` |

### 328. Positive geometric mean

Find the geometric mean of positive entries.

- **Input** One decimal matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `NONE` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `NONE` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `1.842016` |

### 329. Absolute values

Replace each negative entry by its absolute value.

- **Input** One decimal matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `0` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `1.5 2 1.5` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5 0 1`<br>`1 3.5 2.5` |

### 330. Round the matrix

Round each entry to the nearest integer. At a half, round away from zero.

- **Input** One decimal matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1 1`<br>`0` | `0` |
| Half ties | `1 2`<br>`1.5 -1.5` | `2 -2` |
| Either side | `2 2`<br>`0.49 0.51`<br>`-2.7 3` | `0 1`<br>`-3 3` |

### 331. Specified row sum

Sum all entries in row $k$.

- **Input** One decimal matrix $A$. Next line gives row index $k$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le m$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0`<br>`1` | `0` |
| Negative row | `1 3`<br>`-1.5 -2 -1.5`<br>`1` | `-5` |
| Mixed row | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `0` |

### 332. Odd column sum

Sum odd entries in column $k$.

- **Input** One integer matrix $A$. Next line gives column index $k$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| One odd | `1 1`<br>`1`<br>`1` | `1` |
| Even only | `1 2`<br>`0 2`<br>`2` | `0` |
| Mixed parity | `2 3`<br>`3 4 5`<br>`6 -4 2`<br>`2` | `0` |

### 333. Perfect number sum

Sum perfect numbers.

- **Input** One integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No perfects | `1 1`<br>`1` | `0` |
| Repeated perfect | `1 2`<br>`6 6` | `12` |
| Mixed values | `2 2`<br>`28 0`<br>`6 -1` | `34` |

### 334. Positive count

Count positive entries.

- **Input** One decimal matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `0` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `0` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `3` |

### 335. Prime count

Count prime entries.

- **Input** One integer matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `1 1`<br>`1` | `0` |
| Repeated prime | `1 2`<br>`2 2` | `2` |
| Mixed values | `2 3`<br>`9 3 4`<br>`7 11 -5` | `3` |

### 336. Frequency of x

How many entries equal $x$?

- **Input** One decimal matrix $A$. Next line gives decimal $x$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $-10^4\le x\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Absent | `1 1`<br>`0`<br>`1` | `0` |
| Repeated in row | `1 3`<br>`-1.5 -2 -1.5`<br>`-1.5` | `2` |
| Across rows | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2.5` | `2` |

### 337. Total digits

Count the decimal digits in all entries.

- **Input** One integer matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $1\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `1 1`<br>`1` | `1` |
| Powers of ten | `1 2`<br>`10 100` | `5` |
| Mixed widths | `2 2`<br>`123 999`<br>`1 10000` | `12` |

### 338. Positive row count

Count positive entries in row $k$.

- **Input** One decimal matrix $A$. Next line gives row index $k$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le m$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0`<br>`1` | `0` |
| Negative row | `1 3`<br>`-1.5 -2 -1.5`<br>`1` | `0` |
| Mixed row | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `2` |

### 339. Perfect number row count

Count perfect numbers in row $k$.

- **Input** One integer matrix $A$. Next line gives row index $k$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le m$.

| Case | Input | Output |
|:---|:---|:---|
| No perfects | `1 1`<br>`1`<br>`1` | `0` |
| Two perfects | `1 2`<br>`6 6`<br>`1` | `2` |
| One perfect | `2 2`<br>`28 0`<br>`6 -1`<br>`2` | `1` |

### 340. Negative count in a column

Count negative entries in column $k$.

- **Input** One decimal matrix $A$. Next line gives column index $k$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1 1`<br>`0`<br>`1` | `0` |
| One negative | `1 3`<br>`-1.5 -2 -1.5`<br>`2` | `1` |
| Zero and negative | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `1` |

### 341. Positive border count

How many border cells have positive values?

- **Input** One decimal matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Single row | `1 3`<br>`1 2 3` | `3` |
| Interior excluded | `3 3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `8` |

### 342. Count local maxima

Count the cells that are strict local maxima.

- **Input** One decimal matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No neighbors | `1 1`<br>`0` | `0` |
| Equal neighbors | `1 3`<br>`1 1 1` | `0` |
| Several peaks | `3 3`<br>`4 1 5`<br>`0 -1 2`<br>`3 1 1` | `3` |

### 343. Count local extrema

Count the cells that are strict local maxima or minima.

- **Input** One decimal matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Plateau | `1 3`<br>`1 1 1` | `0` |
| Unequal neighbors | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `2` |

### 344. Distinct entries

Count the distinct values.

- **Input** One decimal matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `1` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `2` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `5` |

### 345. Sum local extrema

Sum the values at strict local maxima and minima.

- **Input** One decimal matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Plateau | `1 3`<br>`1 1 1` | `0` |
| Unequal neighbors | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `1` |

### 346. Queen cells

Count cells maximal in their row, column and both diagonals through them. Ties qualify.

- **Input** One integer matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `1` |
| Plateau | `1 3`<br>`1 1 1` | `3` |
| Unequal neighbors | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `2` |

### 347. Saddle cells

Count cells maximal in their row and minimal in their column. Ties qualify.

- **Input** One integer matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `1` |
| Plateau | `1 3`<br>`1 1 1` | `3` |
| Unequal neighbors | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `2` |

### 348. A positive value

Does the matrix contain a positive value?

- **Input** One decimal matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `0` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `0` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `1` |

### 349. A perfect number

Does the matrix contain a perfect number?

- **Input** One integer matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No perfects | `1 1`<br>`1` | `0` |
| Repeated perfect | `1 2`<br>`6 6` | `1` |
| Mixed values | `2 2`<br>`28 0`<br>`6 -1` | `1` |

### 350. An odd value

Does the matrix contain an odd value?

- **Input** One integer matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One odd | `1 1`<br>`1` | `1` |
| Even row | `1 2`<br>`0 2` | `0` |
| Mixed parity | `2 3`<br>`3 4 5`<br>`6 -4 2` | `1` |

### 351. Only positive values

Does the matrix contain only positive values?

- **Input** One decimal matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1 1`<br>`0` | `0` |
| All positive | `1 2`<br>`2 3` | `1` |
| Mixed signs | `2 2`<br>`1 0`<br>`-1 4` | `0` |

### 352. Row order

Is row $k$ strictly increasing?

- **Input** One integer matrix $A$. Next line gives row index $k$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le m$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`2`<br>`1` | `1` |
| Strict rise | `1 3`<br>`1 2 3`<br>`1` | `1` |
| Decrease | `2 2`<br>`2 3`<br>`2 1`<br>`2` | `0` |

### 353. Column order

Is column $k$ strictly decreasing?

- **Input** One integer matrix $A$. Next line gives column index $k$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`2`<br>`1` | `1` |
| Decreasing | `3 1`<br>`3`<br>`2`<br>`1`<br>`1` | `1` |
| Equal neighbors | `2 2`<br>`2 3`<br>`2 3`<br>`2` | `0` |

### 354. Decreasing both ways

Does every row decrease strictly to the right and every column strictly downward?

- **Input** One integer matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Strict both ways | `2 2`<br>`3 2`<br>`2 1` | `1` |
| Tied column | `2 2`<br>`3 2`<br>`3 1` | `0` |

### 355. Rows with only negative entries

List the indices of rows with only negative entries.

- **Input** One decimal matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `EMPTY` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `1` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `EMPTY` |

### 356. Rows with only even entries

List the indices of rows with only even entries.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One odd | `1 1`<br>`1` | `EMPTY` |
| Even row | `1 2`<br>`0 2` | `1` |
| Mixed parity | `2 3`<br>`3 4 5`<br>`6 -4 2` | `2` |

### 357. Rows with a prime

List the indices of rows with a prime.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `1 1`<br>`1` | `EMPTY` |
| Repeated prime | `1 2`<br>`2 2` | `1` |
| Mixed values | `2 3`<br>`9 3 4`<br>`7 11 -5` | `1 2` |

### 358. Rows with an even value

List the indices of rows with an even value.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One odd | `1 1`<br>`1` | `EMPTY` |
| Even row | `1 2`<br>`0 2` | `1` |
| Mixed parity | `2 3`<br>`3 4 5`<br>`6 -4 2` | `1 2` |

### 359. Rows with a negative value

List the indices of rows with a negative value.

- **Input** One decimal matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `EMPTY` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `1` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `1 2` |

### 360. Columns with a perfect square

List the indices of columns with a perfect square.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No squares | `1 1`<br>`2` | `EMPTY` |
| Zero and one | `1 3`<br>`0 1 2` | `1 2` |
| Mixed columns | `2 2`<br>`2 4`<br>`9 8` | `1 2` |

### 361. Rows with negative, zero and positive entries

List the indices of rows with a negative value, a zero and a positive value.

- **Input** One decimal matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero alone | `1 1`<br>`0` | `EMPTY` |
| One row | `1 3`<br>`0 1 -1` | `1` |
| Two matches | `2 3`<br>`-2 0 1`<br>`0 -1 5` | `1 2` |

### 362. Rows with strictly decreasing entries

List the indices of rows with strictly decreasing entries.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1 1`<br>`1` | `1` |
| Tied entries | `1 2`<br>`2 2` | `EMPTY` |
| Mixed rows | `2 2`<br>`2 1`<br>`3 4` | `1` |

### 363. Columns with strictly increasing entries

List the indices of columns with strictly increasing entries.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1 1`<br>`1` | `1` |
| Tied entries | `2 1`<br>`2`<br>`2` | `EMPTY` |
| Mixed columns | `2 2`<br>`2 1`<br>`3 0` | `1` |

### 364. Submatrix test

Does $A$ occur as a contiguous rectangle of $B$?

- **Input** Integer matrices $A$ and $B$, each with its own dimensions.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** All dimensions are 1 to 40. Entries lie in $[-10^4,10^4]$.

| Case | Input | Output |
|:---|:---|:---|
| Larger pattern | `2 1`<br>`1`<br>`2`<br>`1 1`<br>`1` | `0` |
| Exact fit | `1 2`<br>`1 2`<br>`1 2`<br>`1 2` | `1` |
| Overlap | `1 2`<br>`3 3`<br>`2 3`<br>`3 3 3`<br>`3 3 3` | `1` |

### 365. Submatrix frequency

Count occurrences of $A$ as a contiguous rectangle of $B$. Overlaps count.

- **Input** Integer matrices $A$ and $B$, each with its own dimensions.
- **Output** Print the count.
- **Constraints** All dimensions are 1 to 40. Entries lie in $[-10^4,10^4]$.

| Case | Input | Output |
|:---|:---|:---|
| Larger pattern | `2 1`<br>`1`<br>`2`<br>`1 1`<br>`1` | `0` |
| Exact fit | `1 2`<br>`1 2`<br>`1 2`<br>`1 2` | `1` |
| Overlap | `1 2`<br>`3 3`<br>`2 3`<br>`3 3 3`<br>`3 3 3` | `4` |

### 366. First even entry

Find the first even entry.

- **Input** One integer matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One odd | `1 1`<br>`1` | `NONE` |
| Even row | `1 2`<br>`0 2` | `0` |
| Mixed parity | `2 3`<br>`3 4 5`<br>`6 -4 2` | `4` |

### 367. Largest entry

Find the largest entry.

- **Input** One integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Single row | `1 3`<br>`3 1 -2` | `3` |
| Rectangular | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `4` |

### 368. Second distinct maximum

Find the second largest distinct value.

- **Input** One integer matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `NONE` |
| Single row | `1 3`<br>`3 1 -2` | `1` |
| Rectangular | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2` |

### 369. First positive entry

Find the first positive entry.

- **Input** One decimal matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `NONE` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `NONE` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5` |

### 370. Largest negative entry

Find the largest negative entry.

- **Input** One decimal matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `NONE` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `-1.5` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `-1` |

### 371. Rows containing a maximum

Which rows contain the global maximum?

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `1` |
| Plateau | `1 3`<br>`1 1 1` | `1` |
| Unequal neighbors | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `3` |

### 372. Maximum in row k

Find the maximum in row $k$.

- **Input** One decimal matrix $A$. Next line gives row index $k$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le m$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0`<br>`1` | `0` |
| Negative row | `1 3`<br>`-1.5 -2 -1.5`<br>`1` | `-1.5` |
| Mixed row | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `2.5` |

### 373. Minimum in column k

Find the minimum in column $k$.

- **Input** One decimal matrix $A$. Next line gives column index $k$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1 1`<br>`0`<br>`1` | `0` |
| One negative | `1 3`<br>`-1.5 -2 -1.5`<br>`2` | `-2` |
| Zero and negative | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `-3.5` |

### 374. First prime

Find the first prime.

- **Input** One integer matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `1 1`<br>`1` | `NONE` |
| Repeated prime | `1 2`<br>`2 2` | `2` |
| Mixed values | `2 3`<br>`9 3 4`<br>`7 11 -5` | `3` |

### 375. Largest even entry

Find the largest even entry.

- **Input** One integer matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One odd | `1 1`<br>`1` | `NONE` |
| Even row | `1 2`<br>`0 2` | `2` |
| Mixed parity | `2 3`<br>`3 4 5`<br>`6 -4 2` | `6` |

### 376. Smallest positive entry

Find the smallest positive entry.

- **Input** One decimal matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `NONE` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `NONE` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `1` |

### 377. Largest prime

Find the largest prime.

- **Input** One integer matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `1 1`<br>`1` | `NONE` |
| Repeated prime | `1 2`<br>`2 2` | `2` |
| Mixed values | `2 3`<br>`9 3 4`<br>`7 11 -5` | `11` |

### 378. Most frequent digit

Find the most frequent digit.

- **Input** One integer matrix $A$.
- **Output** Print the smallest tied digit.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1 1`<br>`0` | `0` |
| Tie | `1 2`<br>`12 21` | `1` |
| Several repeats | `2 2`<br>`12 12`<br>`-2 0` | `2` |

### 379. Frequency of the minimum

Find the frequency of the minimum.

- **Input** One integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `1` |
| Tied minimum | `2 2`<br>`1 -2`<br>`-2 0` | `2` |
| All equal | `1 3`<br>`7 7 7` | `3` |

### 380. Frequency of the smallest even entry

Find the frequency of the smallest even entry.

- **Input** One integer matrix $A$.
- **Output** Print 0 if there is no even value, otherwise print the frequency.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No even value | `1 1`<br>`1` | `0` |
| One minimum | `1 2`<br>`0 2` | `1` |
| Repeated minimum | `2 2`<br>`-2 4`<br>`6 -2` | `2` |

### 381. Most frequent value

Find the most frequent value.

- **Input** One integer matrix $A$.
- **Output** Print the smallest tied value.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1 1`<br>`0` | `0` |
| Tie | `1 2`<br>`12 21` | `12` |
| Several repeats | `2 2`<br>`12 12`<br>`-2 0` | `12` |

### 382. Largest perfect square

Find the largest perfect square.

- **Input** One integer matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Negative | `1 1`<br>`-1` | `NONE` |
| Zero and one | `1 2`<br>`0 1` | `1` |
| Multiple squares | `2 2`<br>`2 4`<br>`9 16` | `16` |

### 383. Smallest perfect number

Find the smallest perfect number.

- **Input** One integer matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No perfects | `1 1`<br>`1` | `NONE` |
| Repeated perfect | `1 2`<br>`6 6` | `6` |
| Mixed values | `2 2`<br>`28 0`<br>`6 -1` | `6` |

### 384. Most frequent digits

Find all most frequent digits.

- **Input** One integer matrix $A$.
- **Output** Print all tied digits in increasing order.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1 1`<br>`0` | `0` |
| Tie | `1 2`<br>`12 21` | `1 2` |
| Several repeats | `2 2`<br>`12 12`<br>`-2 0` | `2` |

### 385. Rows with the largest sum

List all rows with the largest sum.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `1` |
| Single row | `1 3`<br>`3 1 -2` | `1` |
| Rectangular | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2` |

### 386. Columns with the smallest sum

List all columns with the smallest sum.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `1` |
| Single row | `1 3`<br>`3 1 -2` | `3` |
| Rectangular | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2 3` |

### 387. Rows with the most even entries

List all rows with the most even entries.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One odd | `1 1`<br>`1` | `1` |
| Even row | `1 2`<br>`0 2` | `1` |
| Mixed parity | `2 3`<br>`3 4 5`<br>`6 -4 2` | `2` |

### 388. Rows with the most primes

List all rows with the most primes.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `1 1`<br>`1` | `1` |
| Repeated prime | `1 2`<br>`2 2` | `1` |
| Mixed values | `2 3`<br>`9 3 4`<br>`7 11 -5` | `2` |

### 389. Rows with the most perfect numbers

List all rows with the most perfect numbers.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No perfects | `1 1`<br>`1` | `1` |
| Repeated perfect | `1 2`<br>`6 6` | `1` |
| Mixed values | `2 2`<br>`28 0`<br>`6 -1` | `1 2` |

### 390. Columns with the most decimal digits in total

List all columns with the most decimal digits in total.

- **Input** One integer matrix $A$.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1 1`<br>`0` | `1` |
| Single row | `1 3`<br>`12 3 11` | `1 3` |
| Tied totals | `2 2`<br>`12 222`<br>`10 1` | `1 2` |

### 391. Maximum rectangle

Find a nonempty contiguous rectangle with the largest sum.

- **Input** One integer matrix $A$.
- **Output** Print sum, top, left, bottom and right. Break ties by the smallest coordinate tuple.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| All negative | `1 2`<br>`-3 -1` | `-1 1 2 1 2` |
| Tie | `1 2`<br>`0 0` | `0 1 1 1 1` |
| Several rows | `2 3`<br>`1 -2 3`<br>`4 -1 4` | `9 1 1 2 3` |

### 392. Exchange rows

Swap rows $p$ and $q$. Equal indices leave the matrix unchanged.

- **Input** One integer matrix $A$. Next line gives row indices $p,q$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le p,q\le m$.

| Case | Input | Output |
|:---|:---|:---|
| Same index | `1 1`<br>`1`<br>`1 1` | `1` |
| One column | `2 1`<br>`1`<br>`2`<br>`1 2` | `2`<br>`1` |
| Two rows | `2 3`<br>`1 2 3`<br>`4 5 6`<br>`1 2` | `4 5 6`<br>`1 2 3` |

### 393. Exchange columns

Swap columns $p$ and $q$. Equal indices leave the matrix unchanged.

- **Input** One integer matrix $A$. Next line gives column indices $p,q$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le p,q\le n$.

| Case | Input | Output |
|:---|:---|:---|
| Same index | `1 1`<br>`1`<br>`1 1` | `1` |
| One row | `1 3`<br>`1 2 3`<br>`1 2` | `2 1 3` |
| Outer columns | `2 3`<br>`1 2 3`<br>`4 5 6`<br>`1 3` | `3 2 1`<br>`6 5 4` |

### 394. Shift down

Move all rows one step down with wraparound.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Single row | `1 3`<br>`1 2 3` | `1 2 3` |
| Rectangular | `3 2`<br>`1 2`<br>`3 4`<br>`5 6` | `5 6`<br>`1 2`<br>`3 4` |

### 395. Shift up

Move all rows one step up with wraparound.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Single row | `1 3`<br>`1 2 3` | `1 2 3` |
| Rectangular | `3 2`<br>`1 2`<br>`3 4`<br>`5 6` | `3 4`<br>`5 6`<br>`1 2` |

### 396. Shift left

Move all columns one step left with wraparound.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Single row | `1 3`<br>`1 2 3` | `2 3 1` |
| Rectangular | `3 2`<br>`1 2`<br>`3 4`<br>`5 6` | `2 1`<br>`4 3`<br>`6 5` |

### 397. Shift right

Move all columns one step right with wraparound.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Single row | `1 3`<br>`1 2 3` | `3 1 2` |
| Rectangular | `3 2`<br>`1 2`<br>`3 4`<br>`5 6` | `2 1`<br>`4 3`<br>`6 5` |

### 398. Rotate the border clockwise

Shift the border one place clockwise. Leave interior cells fixed.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Single row | `1 3`<br>`1 2 3` | `3 1 2` |
| Interior excluded | `3 3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `4 1 2`<br>`7 5 3`<br>`8 9 6` |

### 399. Rotate the border counterclockwise

Shift the border one place counterclockwise. Leave interior cells fixed.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Single row | `1 3`<br>`1 2 3` | `2 3 1` |
| Interior excluded | `3 3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `2 3 6`<br>`1 5 9`<br>`4 7 8` |

### 400. Remove one row

Delete row $k$.

- **Input** One integer matrix $A$. Next line gives row index $k$.
- **Output** Print the resulting matrix. Print `EMPTY` if no cells remain.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le m$.

| Case | Input | Output |
|:---|:---|:---|
| Only row | `1 1`<br>`1`<br>`1` | `EMPTY` |
| First row | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `2`<br>`3` |
| Last row | `2 3`<br>`1 2 3`<br>`4 5 6`<br>`2` | `1 2 3` |

### 401. Remove one column

Delete column $k$.

- **Input** One integer matrix $A$. Next line gives column index $k$.
- **Output** Print the resulting matrix. Print `EMPTY` if no cells remain.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| Only column | `1 1`<br>`1`<br>`1` | `EMPTY` |
| First column | `1 3`<br>`1 2 3`<br>`1` | `2 3` |
| Middle column | `2 3`<br>`1 2 3`<br>`4 5 6`<br>`2` | `1 3`<br>`4 6` |

### 402. Rotate 90 degrees clockwise

Rotate 90 degrees clockwise about the matrix center.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Single row | `1 3`<br>`1 2 3` | `1`<br>`2`<br>`3` |
| Rectangular | `2 3`<br>`1 2 3`<br>`4 5 6` | `4 1`<br>`5 2`<br>`6 3` |

### 403. Rotate 180 degrees

Rotate 180 degrees about the matrix center.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Single row | `1 3`<br>`1 2 3` | `3 2 1` |
| Rectangular | `2 3`<br>`1 2 3`<br>`4 5 6` | `6 5 4`<br>`3 2 1` |

### 404. Rotate 270 degrees clockwise

Rotate 270 degrees clockwise about the matrix center.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Single row | `1 3`<br>`1 2 3` | `3`<br>`2`<br>`1` |
| Rectangular | `2 3`<br>`1 2 3`<br>`4 5 6` | `3 6`<br>`2 5`<br>`1 4` |

### 405. Reflect across the vertical axis

Reflect across the vertical axis through the center.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Single row | `1 3`<br>`1 2 3` | `3 2 1` |
| Rectangular | `2 3`<br>`1 2 3`<br>`4 5 6` | `3 2 1`<br>`6 5 4` |

### 406. Reflect across the horizontal axis

Reflect across the horizontal axis through the center.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Single row | `1 3`<br>`1 2 3` | `1 2 3` |
| Rectangular | `2 3`<br>`1 2 3`<br>`4 5 6` | `4 5 6`<br>`1 2 3` |

### 407. Sort a row in ascending order

Sort only row $k$ in ascending order.

- **Input** One integer matrix $A$. Next line gives row index $k$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le m$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0`<br>`1` | `0` |
| Repeated entries | `1 3`<br>`3 1 3`<br>`1` | `1 3 3` |
| Middle row | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6`<br>`2` | `9 4 1`<br>`3 5 8`<br>`2 7 6` |

### 408. Sort a row in descending order

Sort only row $k$ in descending order.

- **Input** One integer matrix $A$. Next line gives row index $k$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le m$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0`<br>`1` | `0` |
| Repeated entries | `1 3`<br>`3 1 3`<br>`1` | `3 3 1` |
| Middle row | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6`<br>`2` | `9 4 1`<br>`8 5 3`<br>`2 7 6` |

### 409. Sort a column in ascending order

Sort only column $k$ in ascending order.

- **Input** One integer matrix $A$. Next line gives column index $k$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| Single entry | `1 1`<br>`1`<br>`1` | `1` |
| Equal entries | `2 1`<br>`2`<br>`2`<br>`1` | `2`<br>`2` |
| Unsorted column | `3 2`<br>`4 2`<br>`3 1`<br>`1 3`<br>`2` | `4 1`<br>`3 2`<br>`1 3` |

### 410. Sort a column in descending order

Sort only column $k$ in descending order.

- **Input** One integer matrix $A$. Next line gives column index $k$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| Single entry | `1 1`<br>`1`<br>`1` | `1` |
| Equal entries | `2 1`<br>`2`<br>`2`<br>`1` | `2`<br>`2` |
| Unsorted column | `3 2`<br>`4 2`<br>`3 1`<br>`1 3`<br>`2` | `4 3`<br>`3 2`<br>`1 1` |

### 411. Extract even entries

List all even entries in descending order.

- **Input** One integer matrix $A$.
- **Output** Print the sorted list, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One odd | `1 1`<br>`1` | `EMPTY` |
| Even row | `1 2`<br>`0 2` | `2 0` |
| Mixed parity | `2 3`<br>`3 4 5`<br>`6 -4 2` | `6 4 2 -4` |

### 412. Extract primes

List all primes in ascending order.

- **Input** One integer matrix $A$.
- **Output** Print the sorted list, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `1 1`<br>`1` | `EMPTY` |
| Repeated prime | `1 2`<br>`2 2` | `2 2` |
| Mixed values | `2 3`<br>`9 3 4`<br>`7 11 -5` | `3 7 11` |

### 413. Alternating row order

Sort odd rows descending and even rows ascending.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Repeated entries | `1 3`<br>`3 1 3` | `3 3 1` |
| Interior cell | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `9 4 1`<br>`3 5 8`<br>`7 6 2` |

### 414. Alternating column order

Sort odd columns ascending and even columns descending.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Repeated entries | `1 3`<br>`3 1 3` | `3 1 3` |
| Interior cell | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `2 7 1`<br>`5 4 6`<br>`9 3 8` |

### 415. Two ways to order all entries

Sort all entries in ascending row-major order. Other positions stay fixed.

- **Input** One integer matrix $A$. Next line gives a mode.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 30$, $-10^4\le a_{ij}\le 10^4$. B allows a buffer. I permits only constant auxiliary space for sorting.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0`<br>`I` | `0` |
| Buffer mode | `1 3`<br>`4 2 2`<br>`B` | `2 2 4` |
| In place | `2 3`<br>`3 -2 4`<br>`2 0 9`<br>`I` | `-2 0 2`<br>`3 4 9` |

### 416. Two ways to order positive entries

Sort positive entries in ascending row-major order. Other positions stay fixed.

- **Input** One integer matrix $A$. Next line gives a mode.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 30$, $-10^4\le a_{ij}\le 10^4$. B allows a buffer. I permits only constant auxiliary space for sorting.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0`<br>`I` | `0` |
| Buffer mode | `1 3`<br>`4 2 2`<br>`B` | `2 2 4` |
| In place | `2 3`<br>`3 -2 4`<br>`2 0 9`<br>`I` | `2 -2 3`<br>`4 0 9` |

### 417. Two ways to order even entries

Sort even entries in descending row-major order. Other positions stay fixed.

- **Input** One integer matrix $A$. Next line gives a mode.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 30$, $-10^4\le a_{ij}\le 10^4$. B allows a buffer. I permits only constant auxiliary space for sorting.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0`<br>`I` | `0` |
| Buffer mode | `1 3`<br>`4 2 2`<br>`B` | `4 2 2` |
| In place | `2 3`<br>`3 -2 4`<br>`2 0 9`<br>`I` | `3 4 2`<br>`0 -2 9` |

### 418. Separate signs

Sort negatives ascending and positives descending, keeping zeros fixed. Keep each group in its original slots.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Repeated entries | `1 3`<br>`2 2 1` | `2 2 1` |
| Mixed signs | `2 3`<br>`3 -1 2`<br>`4 -2 0` | `4 -2 3`<br>`2 -1 0` |

### 419. Separate parities

Sort evens ascending and odds descending. Keep each group in its original slots.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Repeated entries | `1 3`<br>`2 2 1` | `2 2 1` |
| Mixed signs | `2 3`<br>`3 -1 2`<br>`4 -2 0` | `3 -1 -2`<br>`0 2 4` |

### 420. Ordered border

Sort all border values in ascending clockwise order. Leave all other cells fixed.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Repeated entries | `1 3`<br>`3 1 3` | `1 3 3` |
| Interior cell | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `1 2 4`<br>`9 3 5`<br>`8 7 6` |

### 421. Ordered positive border

Sort only positive border values in ascending clockwise order. Leave all other cells fixed.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No positives | `1 1`<br>`0` | `0` |
| Negative fixed | `1 3`<br>`2 -1 1` | `1 -1 2` |
| Interior fixed | `3 3`<br>`3 0 2`<br>`-1 4 5`<br>`9 7 8` | `2 0 3`<br>`-1 4 5`<br>`9 8 7` |

### 422. Order rows by sum

Sort rows by increasing sum, retaining input order for ties.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Tied sums | `2 2`<br>`2 1`<br>`1 2` | `2 1`<br>`1 2` |
| Negative entries | `3 2`<br>`3 2`<br>`1 0`<br>`-1 1` | `-1 1`<br>`1 0`<br>`3 2` |

### 423. Spiral order

Place all entries in ascending order along a clockwise inward spiral, starting at the top left and moving right.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Repeated entries | `1 3`<br>`3 1 3` | `1 3 3` |
| Interior cell | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `1 2 3`<br>`8 9 4`<br>`7 6 5` |

### 424. Zigzag order

Place sorted entries along alternating rows, starting left to right on row 1.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Repeated entries | `1 3`<br>`3 1 3` | `1 3 3` |
| Interior cell | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `1 2 3`<br>`6 5 4`<br>`7 8 9` |

### 425. Extract negative entries

List all negative entries in descending order.

- **Input** One decimal matrix $A$.
- **Output** Print the sorted list, or `EMPTY`.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `EMPTY` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `-1.5 -1.5 -2` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `-1 -3.5` |

### 426. Absolute matrix

Build $B$ with $b_{ij}=\lvert a_{ij}\rvert$.

- **Input** One decimal matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One zero | `1 1`<br>`0` | `0` |
| All negative | `1 3`<br>`-1.5 -2 -1.5` | `1.5 2 1.5` |
| Mixed signs | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5 0 1`<br>`1 3.5 2.5` |

### 427. Row or column maximum

Set $b_{ij}$ to the largest entry in row $i$ or column $j$ of $A$.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Single row | `1 3`<br>`3 1 -2` | `3 3 3` |
| Rectangular | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2 4 2`<br>`4 4 4` |

### 428. Positive neighbors

Set $b_{ij}$ to the number of positive neighbors of cell $(i,j)$.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Plateau | `1 3`<br>`1 1 1` | `1 2 1` |
| Unequal neighbors | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `1 2 1`<br>`4 6 4`<br>`1 2 1` |

## Unit 07. Square matrices

**Square input.** An order-$n$ square starts with $n$ alone followed by $n$ rows of $n$ entries. Print only the rows. For a secondary diagonal, read from the top right to the bottom left. Strict triangles exclude their diagonal.

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [429](#429-read-integer-matrix) · [449](#449-best-square-block) · [469](#469-matrix-sum).

### 429. Read integer matrix

Read the matrix in row order.

- **Input** One square integer matrix $A$.
- **Output** Print the rows unchanged.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `3 3`<br>`1 1` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 4 -3`<br>`1 0 -5`<br>`6 2 3` |

### 430. Read decimal matrix

Read the matrix in row order.

- **Input** One square decimal matrix $A$.
- **Output** Print the rows unchanged.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Symmetric | `2`<br>`1.5 -2`<br>`-2 1.5` | `1.5 -2`<br>`-2 1.5` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 4 -3`<br>`1 0 -5`<br>`6 2 3` |

### 431. Traverse integer regions

Print the chosen region in row-major order. M is the main diagonal and A the other diagonal. U and L select cells strictly above or below the named diagonal.

- **Input** One square integer matrix $A$. Next line gives one region code.
- **Output** For `ALL` print the matrix. Otherwise print one list, or `EMPTY`.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$. Allowed codes are `ALL`, M, MU, ML, A, AU, AL.

| Case | Input | Output |
|:---|:---|:---|
| Empty region | `1`<br>`0`<br>`MU` | `EMPTY` |
| Main diagonal | `2`<br>`3 3`<br>`1 1`<br>`M` | `3 1` |
| Below secondary | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3`<br>`AL` | `-5 2 3` |

### 432. Traverse decimal regions

Print the chosen region in row-major order. M is the main diagonal and A the other diagonal. U and L select cells strictly above or below the named diagonal.

- **Input** One square decimal matrix $A$. Next line gives one region code.
- **Output** For `ALL` print the matrix. Otherwise print one list, or `EMPTY`.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$. Allowed codes are `ALL`, M, MU, ML, A, AU, AL.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0`<br>`A` | `0` |
| Above secondary | `2`<br>`1.5 -2`<br>`-2 1.5`<br>`AU` | `1.5` |
| Below main | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3`<br>`ML` | `1 6 2` |

### 433. Global maximum

Find the largest entry.

- **Input** One square decimal matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Symmetric | `2`<br>`1.5 -2`<br>`-2 1.5` | `1.5` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `6` |

### 434. Even below 2015

Does any even entry fall strictly below 2015?

- **Input** One square integer matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Above limit | `1`<br>`2016` | `0` |
| Below limit | `2`<br>`2014 2015`<br>`2015 2017` | `1` |
| Nonpositive | `2`<br>`0 -1`<br>`-2 9` | `1` |

### 435. Prime count in a square

Count all prime entries.

- **Input** One square integer matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `1`<br>`1` | `0` |
| Repeated prime | `2`<br>`2 2`<br>`4 1` | `2` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `3` |

### 436. Negative sum

Add all negative entries.

- **Input** One square decimal matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Symmetric | `2`<br>`1.5 -2`<br>`-2 1.5` | `-4` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `-8` |

### 437. Order the matrix

Sort all entries in ascending row-major order.

- **Input** One square decimal matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Symmetric | `2`<br>`1.5 -2`<br>`-2 1.5` | `-2 -2`<br>`1.5 1.5` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `-5 -3 0`<br>`1 2 2`<br>`3 4 6` |

### 438. Sum above the main diagonal

Sum the entries strictly above the main diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `3` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `-4` |

### 439. Sum below the main diagonal

Sum the entries strictly below the main diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `1` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `9` |

### 440. Sum on the main diagonal

Sum the entries on the main diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `4` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `5` |

### 441. Sum on the secondary diagonal

Sum the entries on the secondary diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `4` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `3` |

### 442. Even border sum

Sum the even entries on the border.

- **Input** One square integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `0` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `14` |

### 443. Maximum above the main diagonal

Find the largest of the entries strictly above the main diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `NONE` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `3` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `4` |

### 444. Minimum below the main diagonal

Find the smallest of the entries strictly below the main diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `NONE` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `1` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `1` |

### 445. Maximum on the main diagonal

Find the largest of the entries on the main diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `3` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `3` |

### 446. Maximum on the secondary diagonal

Find the largest of the entries on the secondary diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `3` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `6` |

### 447. Largest prime

Find the largest prime entry.

- **Input** One square integer matrix $A$.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `1`<br>`1` | `NONE` |
| Repeated prime | `2`<br>`2 2`<br>`4 1` | `2` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `3` |

### 448. Nearest two entries

Which two different cells have values with the smallest absolute difference?

- **Input** One square integer matrix $A$.
- **Output** Print the lexicographically smallest sorted value pair, or `NONE`.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `NONE` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `1 1` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 2` |

### 449. Best square block

Find the contiguous $k\times k$ block with largest sum.

- **Input** One square integer matrix $A$. Next line gives an integer $k$.
- **Output** Print its sum and top-left row and column. Take the first tied block.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le k\le n$.

| Case | Input | Output |
|:---|:---|:---|
| Whole matrix | `1`<br>`-1`<br>`1` | `-1 1 1` |
| Tied best cells | `2`<br>`2 1`<br>`1 2`<br>`1` | `2 1 1` |
| Interior start | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`2` | `28 2 2` |

### 450. Matching reflections

Count equal pairs of cells reflected across the main diagonal. Exclude the diagonal itself.

- **Input** One square decimal matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Symmetric | `2`<br>`1.5 -2`<br>`-2 1.5` | `1` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `0` |

### 451. Decreasing row count

How many rows decrease strictly?

- **Input** One square integer matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `1` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `0` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `1` |

### 452. Count local maxima

Count strict local maxima.

- **Input** One square decimal matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Symmetric | `2`<br>`1.5 -2`<br>`-2 1.5` | `0` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `3` |

### 453. Positive count on the main diagonal

Count the positive entries on the main diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `2` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2` |

### 454. Negative count on the secondary diagonal

Count the negative entries on the secondary diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `0` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `1` |

### 455. Even count above the diagonal

Count the even entries strictly above the main diagonal.

- **Input** One square integer matrix $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `0` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `1` |

### 456. Main diagonal strictly increasing

Is the main diagonal strictly increasing?

- **Input** One square decimal matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`2` | `1` |
| Equal entries | `2`<br>`3 0`<br>`1 3` | `0` |
| Increasing diagonal | `3`<br>`-3 2 4`<br>`8 0 9`<br>`2 3 1` | `1` |

### 457. Matrix symmetric across its main diagonal

Is the matrix symmetric across its main diagonal?

- **Input** One square integer matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`2` | `1` |
| Symmetric | `2`<br>`1 2`<br>`2 1` | `1` |
| Asymmetric | `3`<br>`1 2 3`<br>`4 5 2`<br>`7 4 1` | `0` |

### 458. Matrix symmetric across its secondary diagonal

Is the matrix symmetric across its secondary diagonal?

- **Input** One square integer matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`1` | `1` |
| Asymmetric | `2`<br>`1 2`<br>`3 4` | `0` |
| Symmetric | `3`<br>`1 2 3`<br>`4 5 2`<br>`7 4 1` | `1` |

### 459. Equal line sums

Do all row sums, column sums and both diagonal sums agree? Repeated values are allowed.

- **Input** One square integer matrix $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`5` | `1` |
| Diagonals differ | `2`<br>`1 2`<br>`2 1` | `0` |
| Magic square | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |

### 460. Order the main diagonal

Sort only the main diagonal in ascending row-major order.

- **Input** One square integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `1 3`<br>`1 3` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `0 4 -3`<br>`1 2 -5`<br>`6 2 3` |

### 461. Order the secondary diagonal

Sort only the secondary diagonal in descending row-major order.

- **Input** One square integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `3 3`<br>`1 1` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 4 6`<br>`1 0 -5`<br>`-3 2 3` |

### 462. Exchange rows

Swap rows $p$ and $q$. Equal indices leave the matrix unchanged.

- **Input** One square integer matrix $A$. Next line gives row indices $p,q$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le p,q\le n$.

| Case | Input | Output |
|:---|:---|:---|
| Same index | `1`<br>`0`<br>`1 1` | `0` |
| Both rows | `2`<br>`3 3`<br>`1 1`<br>`1 2` | `1 1`<br>`3 3` |
| First two rows | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3`<br>`1 2` | `1 0 -5`<br>`2 4 -3`<br>`6 2 3` |

### 463. Exchange columns

Swap columns $p$ and $q$. Equal indices leave the matrix unchanged.

- **Input** One square integer matrix $A$. Next line gives column indices $p,q$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$. $1\le p,q\le n$.

| Case | Input | Output |
|:---|:---|:---|
| Same index | `1`<br>`0`<br>`1 1` | `0` |
| Identical columns | `2`<br>`3 3`<br>`1 1`<br>`1 2` | `3 3`<br>`1 1` |
| Outer columns | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3`<br>`1 3` | `-3 4 2`<br>`-5 0 1`<br>`3 2 6` |

### 464. Row sum order

Sort rows by ascending sum. Keep tied rows in their original order.

- **Input** One square integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `1 1`<br>`3 3` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `1 0 -5`<br>`2 4 -3`<br>`6 2 3` |

### 465. Even entries first

Place all evens before the odds in row-major order, preserving the order within each group.

- **Input** One square integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0` | `0` |
| Repeated values | `2`<br>`3 3`<br>`1 1` | `3 3`<br>`1 1` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 4 0`<br>`6 2 -3`<br>`1 -5 3` |

### 466. Order the strict upper triangle

Sort only the strict upper triangle in ascending row-major order.

- **Input** One square integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $3\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Ascending input | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `1 2 3`<br>`4 5 6`<br>`7 8 9` |
| Unordered | `3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `9 1 4`<br>`5 3 8`<br>`2 7 6` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 -5 -3`<br>`1 0 4`<br>`6 2 3` |

### 467. Order the strict lower triangle

Sort only the strict lower triangle in descending row-major order.

- **Input** One square integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $3\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Ascending input | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `1 2 3`<br>`8 5 6`<br>`7 4 9` |
| Unordered | `3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `9 4 1`<br>`7 3 8`<br>`5 2 6` |
| Mixed signs | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 4 -3`<br>`6 0 -5`<br>`2 1 3` |

### 468. Construct a magic square

Arrange $1,\ldots,n^2$ exactly once so that the sum of every row, column and both diagonals is the same.

- **Input** One integer $n$.
- **Output** Print any valid square, or `NONE` if impossible.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1` | `1` |
| Impossible | `2` | `NONE` |
| Odd order | `3` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |

### 469. Matrix sum

Compute $A+B$.

- **Input** Integer $n$ once, then $n$ rows of $A$ and $n$ rows of $B$, each with $n$ integers.
- **Output** Print the resulting matrix.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0`<br>`3` | `3` |
| Identity | `2`<br>`1 2`<br>`3 4`<br>`1 0`<br>`0 1` | `2 2`<br>`3 5` |
| Mixed signs | `2`<br>`2 -1`<br>`0 3`<br>`1 2`<br>`3 4` | `3 1`<br>`3 7` |

### 470. Matrix difference

Compute $A-B$.

- **Input** Integer $n$ once, then $n$ rows of $A$ and $n$ rows of $B$, each with $n$ integers.
- **Output** Print the resulting matrix.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0`<br>`3` | `-3` |
| Identity | `2`<br>`1 2`<br>`3 4`<br>`1 0`<br>`0 1` | `0 2`<br>`3 3` |
| Mixed signs | `2`<br>`2 -1`<br>`0 3`<br>`1 2`<br>`3 4` | `1 -3`<br>`-3 -1` |

### 471. Matrix product

Compute $AB$.

- **Input** Integer $n$ once, then $n$ rows of $A$ and $n$ rows of $B$, each with $n$ integers.
- **Output** Print the resulting matrix.
- **Constraints** $1\le n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`0`<br>`3` | `0` |
| Identity | `2`<br>`1 2`<br>`3 4`<br>`1 0`<br>`0 1` | `1 2`<br>`3 4` |
| Mixed signs | `2`<br>`2 -1`<br>`0 3`<br>`1 2`<br>`3 4` | `-1 0`<br>`9 12` |

### 472. Inverse matrix

Compute $A^{-1}$ if it exists.

- **Input** One square integer matrix $A$.
- **Output** Print the inverse, or `NONE` for a singular matrix.
- **Constraints** $1\le n\le 25$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`2` | `0.5` |
| Singular | `2`<br>`1 2`<br>`2 4` | `NONE` |
| Zero first pivot | `2`<br>`0 1`<br>`2 3` | `-1.5 0.5`<br>`1 0` |

### 473. Determinant

Compute $\det(A)$.

- **Input** One square integer matrix $A$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 25$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1`<br>`2` | `2` |
| Singular | `2`<br>`1 2`<br>`2 4` | `0` |
| Zero first pivot | `2`<br>`0 1`<br>`2 3` | `-2` |

### 474. Construct a magic square

Arrange $1,\ldots,n^2$ exactly once so that the sum of every row, column and both diagonals is the same.

- **Input** One integer $n$.
- **Output** Print any valid square, or `NONE` if impossible.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| Odd | `3` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Multiple of four | `4` | `16 2 3 13`<br>`5 11 10 8`<br>`9 7 6 12`<br>`4 14 15 1` |
| Other even | `6` | `35 1 6 26 19 24`<br>`3 32 7 21 23 25`<br>`31 9 2 22 27 20`<br>`8 28 33 17 10 15`<br>`30 5 34 12 14 16`<br>`4 36 29 13 18 11` |

## Unit 08. Data types, algebra and geometry

**Fields.** Read fields on one line unless the exercise says otherwise. A mixed number represents $w+p/q$, even for negative $w$. A written fraction requires a nonzero denominator. For polynomial outputs, omit leading zero coefficients. All coordinate axes use the usual Cartesian orientation.

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [475](#475-fraction-record) · [495](#495-polynomial-product) · [515](#515-compare-fractions) · [535](#535-complex-sum) · [555](#555-space-point-record) · [575](#575-sphere-record).

### 475. Fraction record

Define a record for a fraction and read its fields.

- **Input** Integers $p,q$ representing $p/q$.
- **Output** Print the fields in input order.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Zero numerator | `0 5` | `0 5` |
| Reducible | `-6 8` | `-6 8` |
| Negative divisor | `3 -4` | `3 -4` |

### 476. Mixed number record

Define a record for a mixed number and read its fields.

- **Input** Integers $w,p,q$ representing $w+p/q$.
- **Output** Print the fields in input order.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0 1` | `0 0 1` |
| Negative whole | `-2 2 4` | `-2 2 4` |
| Improper fraction | `1 7 3` | `1 7 3` |

### 477. Point in the plane

Define a record for a point in the plane and read its fields.

- **Input** Decimal coordinates $x,y$.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0` | `0 0` |
| On an axis | `-2 0` | `-2 0` |
| Fractional coordinate | `1.5 -3` | `1.5 -3` |

### 478. Point in space

Define a record for a point in space and read its fields.

- **Input** Decimal coordinates $x,y,z$.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0 0` | `0 0 0` |
| On a plane | `-2 0 4` | `-2 0 4` |
| Fractional coordinate | `1.5 -3 2` | `1.5 -3 2` |

### 479. Monomial record

Define a record for a monomial and read its fields.

- **Input** Integers $a,n$ for $ax^n$.
- **Output** Print the fields in input order.
- **Constraints** $-100\le a\le 100$, $0\le n\le 30$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0` | `0 0` |
| Linear | `-1 1` | `-1 1` |
| Higher degree | `3 5` | `3 5` |

### 480. Polynomial record

Store a polynomial and report its degree and coefficients.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$.
- **Output** Print the same fields in descending degree order.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Zero polynomial | `0 0` | `0 0` |
| Linear | `1 1 -2` | `1 1 -2` |
| Missing power | `3 -1 0 2 3` | `3 -1 0 2 3` |

### 481. Date record

Define a record for a date and read its fields.

- **Input** A date in day, month, year order.
- **Output** Print the fields in input order.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| First date | `1 1 1` | `1 1 1` |
| Leap day | `29 2 2000` | `29 2 2000` |
| Last date | `31 12 9999` | `31 12 9999` |

### 482. Line record

Define a record for a line and read its fields.

- **Input** Decimals $a,b,c$ for $ax+by+c=0$.
- **Output** Print the fields in input order.
- **Constraints** Each value is in $[-10^6,10^6]$. $a$ and $b$ cannot both be zero.

| Case | Input | Output |
|:---|:---|:---|
| Vertical | `1 0 0` | `1 0 0` |
| Horizontal | `0 -1 3` | `0 -1 3` |
| Oblique | `2 1.5 -4` | `2 1.5 -4` |

### 483. Circle record

Define a record for a circle and read its fields.

- **Input** Decimals $x,y,r$ for center and radius.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit circle | `0 0 1` | `0 0 1` |
| Shifted center | `-1 3 2` | `-1 3 2` |
| Small radius | `1.5 -2 0.5` | `1.5 -2 0.5` |

### 484. Circle measurements

Find the area and circumference of the circle.

- **Input** Decimals $x,y,r$ for center and radius.
- **Output** Print area followed by circumference.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit circle | `0 0 1` | `3.141593 6.283185` |
| Shifted center | `-1 3 2` | `12.566371 12.566371` |
| Small radius | `1.5 -2 0.5` | `0.785398 3.141593` |

### 485. Triangle measurements

Find the area, perimeter and centroid of a triangle.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print area, perimeter and both centroid coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Right triangle | `0 0 3 0 0 4` | `6 12 1 1.333333` |
| Right isosceles | `0 0 1 0 0 1` | `0.5 3.414214 0.333333 0.333333` |
| Isosceles | `-2 0 2 0 0 3` | `6 11.211103 0 1` |

### 486. Monomial product

Compute the product of the two monomials.

- **Input** Integers $a,n,b,m$ for $ax^n$ and $bx^m$.
- **Output** Print coefficient and exponent. Use 0 0 for zero.
- **Constraints** $-100\le a,b\le 100$, $0\le n,m\le 30$.

| Case | Input | Output |
|:---|:---|:---|
| Zero factor | `0 3 2 2` | `0 0` |
| Constant | `-1 0 5 2` | `-5 2` |
| Higher powers | `3 3 2 4` | `6 7` |

### 487. Monomial derivative

Find the first derivative of $ax^n$.

- **Input** Integers $a,n$ for $ax^n$.
- **Output** Print coefficient and exponent, using 0 0 for a zero polynomial.
- **Constraints** $-100\le a\le 100$, $0\le n\le 30$.

| Case | Input | Output |
|:---|:---|:---|
| Constant | `3 0` | `0 0` |
| Linear | `-2 1` | `-2 0` |
| Cubic | `4 3` | `12 2` |

### 488. Monomial quotient

Compute the quotient of the first monomial by the second.

- **Input** Integers $a,n,b,m$ for $ax^n$ and $bx^m$.
- **Output** Print coefficient and exponent. Use 0 0 for zero. Negative exponents are allowed. Print `UNDEFINED` for division by zero.
- **Constraints** $-100\le a,b\le 100$, $0\le n,m\le 30$.

| Case | Input | Output |
|:---|:---|:---|
| Zero divisor | `2 1 0 5` | `UNDEFINED` |
| Zero dividend | `0 3 -2 0` | `0 0` |
| Negative exponent | `3 2 4 5` | `0.75 -3` |

### 489. Monomial derivative

Find the $k$th derivative of $ax^n$.

- **Input** Integers $a,n$ for $ax^n$. Append an integer $k$.
- **Output** Print coefficient and exponent, using 0 0 for a zero polynomial.
- **Constraints** $-100\le a\le 100$, $0\le n\le 30$. $0\le k\le 40$. Order 0 leaves the function unchanged.

| Case | Input | Output |
|:---|:---|:---|
| Order zero | `3 2 0` | `3 2` |
| Above degree | `4 2 3` | `0 0` |
| Second derivative | `-3 4 2` | `-36 2` |

### 490. Evaluate a monomial

Find the value of $ax^n$.

- **Input** Integers $a,n,x$.
- **Output** Print the value.
- **Constraints** $-100\le a\le 100$, $0\le n\le 30$. $-10\le x\le 10$. At $n=0$ the value is $a$.

| Case | Input | Output |
|:---|:---|:---|
| Constant at zero | `4 0 0` | `4` |
| Zero input | `3 4 0` | `0` |
| Negative input | `2 3 -2` | `-16` |

### 491. Monomial product operator

Overload `*` to compute the product of the two monomials.

- **Input** Integers $a,n,b,m$ for $ax^n$ and $bx^m$.
- **Output** Print coefficient and exponent. Use 0 0 for zero.
- **Constraints** $-100\le a,b\le 100$, $0\le n,m\le 30$.

| Case | Input | Output |
|:---|:---|:---|
| Zero factor | `0 3 2 2` | `0 0` |
| Constant | `-1 0 5 2` | `-5 2` |
| Higher powers | `3 3 2 4` | `6 7` |

### 492. Monomial quotient operator

Overload `/` to compute the quotient of the first monomial by the second.

- **Input** Integers $a,n,b,m$ for $ax^n$ and $bx^m$.
- **Output** Print coefficient and exponent. Use 0 0 for zero. Negative exponents are allowed. Print `UNDEFINED` for division by zero.
- **Constraints** $-100\le a,b\le 100$, $0\le n,m\le 30$.

| Case | Input | Output |
|:---|:---|:---|
| Zero divisor | `2 1 0 5` | `UNDEFINED` |
| Zero dividend | `0 3 -2 0` | `0 0` |
| Negative exponent | `3 2 4 5` | `0.75 -3` |

### 493. Polynomial difference

Compute the difference of $P$ and $Q$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives $Q$ in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Lower first degree | `1 1 2`<br>`2 1 0 -1` | `2 -1 1 3` |
| Common factor | `2 1 0 -1`<br>`1 1 -1` | `2 1 -1 0` |
| Equal polynomials | `1 1 2`<br>`1 1 2` | `0 0` |

### 494. Polynomial sum

Compute the sum of $P$ and $Q$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives $Q$ in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Lower first degree | `1 1 2`<br>`2 1 0 -1` | `2 1 1 1` |
| Common factor | `2 1 0 -1`<br>`1 1 -1` | `2 1 1 -2` |
| Equal polynomials | `1 1 2`<br>`1 1 2` | `1 2 4` |

### 495. Polynomial product

Compute the product of $P$ and $Q$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives $Q$ in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Lower first degree | `1 1 2`<br>`2 1 0 -1` | `3 1 2 -1 -2` |
| Common factor | `2 1 0 -1`<br>`1 1 -1` | `3 1 -1 -1 1` |
| Equal polynomials | `1 1 2`<br>`1 1 2` | `2 1 4 4` |

### 496. Polynomial quotient

Find the polynomial quotient when $P$ is divided by $Q$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives $Q$ in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0. Print `UNDEFINED` for a zero divisor.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Smaller dividend | `1 1 2`<br>`2 1 0 -1` | `0 0` |
| Exact division | `2 1 0 -1`<br>`1 2 -2` | `1 0.5 0.5` |
| Zero divisor | `1 1 2`<br>`0 0` | `UNDEFINED` |

### 497. Polynomial remainder

Find the polynomial remainder when $P$ is divided by $Q$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives $Q$ in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0. Print `UNDEFINED` for a zero divisor.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Smaller dividend | `1 1 2`<br>`2 1 0 -1` | `1 1 2` |
| Exact division | `2 1 0 -1`<br>`1 2 -2` | `0 0` |
| Zero divisor | `1 1 2`<br>`0 0` | `UNDEFINED` |

### 498. Polynomial derivative

Find the first derivative of $P$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Zero polynomial | `0 0` | `0 0` |
| Linear | `1 1 -2` | `0 1` |
| Missing power | `3 -1 0 2 3` | `2 -3 0 2` |

### 499. Polynomial derivative

Find the $k$th derivative of $P$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives integer $k$.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$. $0\le k\le 25$. Order zero returns $P$.

| Case | Input | Output |
|:---|:---|:---|
| Order zero | `1 3 2`<br>`0` | `1 3 2` |
| Above degree | `1 1 3`<br>`2` | `0 0` |
| Missing power | `3 2 0 1 2`<br>`2` | `1 12 0` |

### 500. Polynomial evaluation

Evaluate $P(x)$ at the specified point.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives integer $x$.
- **Output** Print the value.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$. $-100\le x\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| Constant | `0 3`<br>`0` | `3` |
| Root | `2 1 0 -1`<br>`1` | `0` |
| Negative argument | `3 2 0 3 4`<br>`-2` | `-18` |

### 501. Polynomial sum operator

Overload `+` to compute the sum of $P$ and $Q$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives $Q$ in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Lower first degree | `1 1 2`<br>`2 1 0 -1` | `2 1 1 1` |
| Common factor | `2 1 0 -1`<br>`1 1 -1` | `2 1 1 -2` |
| Equal polynomials | `1 1 2`<br>`1 1 2` | `1 2 4` |

### 502. Polynomial difference operator

Overload `-` to compute the difference of $P$ and $Q$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives $Q$ in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Lower first degree | `1 1 2`<br>`2 1 0 -1` | `2 -1 1 3` |
| Common factor | `2 1 0 -1`<br>`1 1 -1` | `2 1 -1 0` |
| Equal polynomials | `1 1 2`<br>`1 1 2` | `0 0` |

### 503. Polynomial product operator

Overload `*` to compute the product of $P$ and $Q$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives $Q$ in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Lower first degree | `1 1 2`<br>`2 1 0 -1` | `3 1 2 -1 -2` |
| Common factor | `2 1 0 -1`<br>`1 1 -1` | `3 1 -1 -1 1` |
| Equal polynomials | `1 1 2`<br>`1 1 2` | `2 1 4 4` |

### 504. Polynomial quotient operator

Overload `/` to return the polynomial quotient when $P$ is divided by $Q$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives $Q$ in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0. Print `UNDEFINED` for a zero divisor.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 20$. The leading coefficient is nonzero unless $n=0$.

| Case | Input | Output |
|:---|:---|:---|
| Smaller dividend | `1 1 2`<br>`2 1 0 -1` | `0 0` |
| Exact division | `2 1 0 -1`<br>`1 2 -2` | `1 0.5 0.5` |
| Zero divisor | `1 1 2`<br>`0 0` | `UNDEFINED` |

### 505. Roots on a closed interval

Find all real zeros of $P$ on $[l,r]$.

- **Input** A polynomial $P$ on one line as $n,a_n,\ldots,a_0$ for $P(x)=\sum_{j=0}^n a_j x^j$. Line 2 gives integers $l,r$.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Integer coefficients in $[-100,100]$, $0\le n\le 8$. The leading coefficient is nonzero unless $n=0$. $-1000\le l\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Both endpoints | `2 1 0 -1`<br>`-1 1` | `-1 1` |
| Double root | `2 1 -4 4`<br>`0 3` | `2` |
| No roots | `2 1 0 1`<br>`-3 3` | `NONE` |

### 506. Reduce a fraction

Write the fraction in lowest terms.

- **Input** Integers $p,q$ representing $p/q$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Zero numerator | `0 5` | `0 1` |
| Reducible | `-6 8` | `-3 4` |
| Negative divisor | `3 -4` | `-3 4` |

### 507. Fraction sum

Compute the sum of the first and second fractions.

- **Input** Two fractions $p/q,u/v$ as four integers $p,q,u,v$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$. The same limits apply to $u,v$.

| Case | Input | Output |
|:---|:---|:---|
| Opposite values | `1 2 -1 2` | `0 1` |
| Zero first | `0 -3 4 5` | `4 5` |
| Negative denominator | `1 3 2 -5` | `-1 15` |

### 508. Fraction difference

Compute the difference of the first and second fractions.

- **Input** Two fractions $p/q,u/v$ as four integers $p,q,u,v$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$. The same limits apply to $u,v$.

| Case | Input | Output |
|:---|:---|:---|
| Opposite values | `1 2 -1 2` | `1 1` |
| Zero first | `0 -3 4 5` | `-4 5` |
| Negative denominator | `1 3 2 -5` | `11 15` |

### 509. Fraction product

Compute the product of the first and second fractions.

- **Input** Two fractions $p/q,u/v$ as four integers $p,q,u,v$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$. The same limits apply to $u,v$.

| Case | Input | Output |
|:---|:---|:---|
| Opposite values | `1 2 -1 2` | `-1 4` |
| Zero first | `0 -3 4 5` | `0 1` |
| Negative denominator | `1 3 2 -5` | `-2 15` |

### 510. Fraction quotient

Compute the quotient of the first and second fractions.

- **Input** Two fractions $p/q,u/v$ as four integers $p,q,u,v$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero. Print `UNDEFINED` for a zero divisor.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$. The same limits apply to $u,v$.

| Case | Input | Output |
|:---|:---|:---|
| Zero divisor | `1 2 0 5` | `UNDEFINED` |
| Zero dividend | `0 3 -1 2` | `0 1` |
| Negative sign | `3 -4 5 6` | `-9 10` |

### 511. Lowest terms

Are the numerator and denominator coprime? Either denominator sign is allowed.

- **Input** Integers $p,q$ representing $p/q$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 -1` | `1` |
| Reducible | `2 4` | `0` |
| Coprime | `-3 5` | `1` |

### 512. Common denominator

Express the two fractions using their smallest shared positive denominator.

- **Input** Two fractions $p/q,u/v$ as four integers $p,q,u,v$.
- **Output** Print the first numerator, second numerator and common denominator.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$. The same limits apply to $u,v$.

| Case | Input | Output |
|:---|:---|:---|
| Opposite values | `1 2 -1 2` | `1 -1 2` |
| Zero first | `0 -3 4 5` | `0 4 5` |
| Negative denominator | `1 3 2 -5` | `5 -6 15` |

### 513. Positive fraction

Is the fraction strictly positive?

- **Input** Integers $p,q$ representing $p/q$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 5` | `0` |
| Negative | `-6 8` | `0` |
| Two negative signs | `-3 -4` | `1` |

### 514. Negative fraction

Is the fraction strictly negative?

- **Input** Integers $p,q$ representing $p/q$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 5` | `0` |
| Negative | `-6 8` | `1` |
| Two negative signs | `-3 -4` | `0` |

### 515. Compare fractions

Compare the first fraction with the second.

- **Input** Two fractions $p/q,u/v$ as four integers $p,q,u,v$.
- **Output** Print $-1$, $0$ or $1$ for less than, equal or greater than.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$. The same limits apply to $u,v$.

| Case | Input | Output |
|:---|:---|:---|
| Equal | `1 2 2 4` | `0` |
| Smaller | `1 -3 1 2` | `-1` |
| Larger | `2 3 -1 -2` | `1` |

### 516. Fraction sum operator

Overload `+` to compute the sum of the first and second fractions.

- **Input** Two fractions $p/q,u/v$ as four integers $p,q,u,v$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$. The same limits apply to $u,v$.

| Case | Input | Output |
|:---|:---|:---|
| Opposite values | `1 2 -1 2` | `0 1` |
| Zero first | `0 -3 4 5` | `4 5` |
| Negative denominator | `1 3 2 -5` | `-1 15` |

### 517. Fraction difference operator

Overload `-` to compute the difference of the first and second fractions.

- **Input** Two fractions $p/q,u/v$ as four integers $p,q,u,v$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$. The same limits apply to $u,v$.

| Case | Input | Output |
|:---|:---|:---|
| Opposite values | `1 2 -1 2` | `1 1` |
| Zero first | `0 -3 4 5` | `-4 5` |
| Negative denominator | `1 3 2 -5` | `11 15` |

### 518. Fraction product operator

Overload `*` to compute the product of the first and second fractions.

- **Input** Two fractions $p/q,u/v$ as four integers $p,q,u,v$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$. The same limits apply to $u,v$.

| Case | Input | Output |
|:---|:---|:---|
| Opposite values | `1 2 -1 2` | `-1 4` |
| Zero first | `0 -3 4 5` | `0 1` |
| Negative denominator | `1 3 2 -5` | `-2 15` |

### 519. Fraction quotient operator

Overload `/` to compute the quotient of the first and second fractions.

- **Input** Two fractions $p/q,u/v$ as four integers $p,q,u,v$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero. Print `UNDEFINED` for a zero divisor.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$. The same limits apply to $u,v$.

| Case | Input | Output |
|:---|:---|:---|
| Zero divisor | `1 2 0 5` | `UNDEFINED` |
| Zero dividend | `0 3 -1 2` | `0 1` |
| Negative sign | `3 -4 5 6` | `-9 10` |

### 520. Increment a fraction

Increment the fraction by one.

- **Input** Integers $p,q$ representing $p/q$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 2` | `1 1` |
| Negative integer | `-1 1` | `0 1` |
| Negative denominator | `3 -4` | `1 4` |

### 521. Decrement a fraction

Decrement the fraction by one.

- **Input** Integers $p,q$ representing $p/q$.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 2` | `-1 1` |
| Negative integer | `-1 1` | `-2 1` |
| Negative denominator | `3 -4` | `-7 4` |

### 522. Mixed number record

Define a mixed-number record and read it.

- **Input** Integers $w,p,q$ representing $w+p/q$.
- **Output** Print the fields in input order.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0 1` | `0 0 1` |
| Negative whole | `-2 2 4` | `-2 2 4` |
| Improper fraction | `1 7 3` | `1 7 3` |

### 523. Mixed number record

Read a mixed number and preserve all fields.

- **Input** Integers $w,p,q$ representing $w+p/q$.
- **Output** Print the fields in input order.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0 1` | `0 0 1` |
| Negative whole | `-2 2 4` | `-2 2 4` |
| Improper fraction | `1 7 3` | `1 7 3` |

### 524. Mixed number record

Write the whole part, numerator and denominator unchanged.

- **Input** Integers $w,p,q$ representing $w+p/q$.
- **Output** Print the fields in input order.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0 1` | `0 0 1` |
| Negative whole | `-2 2 4` | `-2 2 4` |
| Improper fraction | `1 7 3` | `1 7 3` |

### 525. Normalize a mixed number

Write the value in canonical mixed form.

- **Input** Integers $w,p,q$ representing $w+p/q$.
- **Output** Print $w,p,q$ with $0\le p\lt q$ and a reduced fractional part. Use 0 1 for the fractional part of an integer.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0 1` | `0 0 1` |
| Negative whole | `-2 2 4` | `-2 1 2` |
| Improper fraction | `1 7 3` | `3 1 3` |

### 526. Mixed number sum

Find the sum of the first and second mixed numbers.

- **Input** Two mixed numbers, one per line. Integers $w,p,q$ representing $w+p/q$.
- **Output** Print $w,p,q$ with $0\le p\lt q$ and a reduced fractional part. Use 0 1 for the fractional part of an integer.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Unlike fractions | `0 1 2`<br>`0 1 3` | `0 5 6` |
| Opposite values | `-2 1 2`<br>`1 1 2` | `0 0 1` |
| Zero second | `2 0 1`<br>`0 0 1` | `2 0 1` |

### 527. Mixed number difference

Find the difference of the first and second mixed numbers.

- **Input** Two mixed numbers, one per line. Integers $w,p,q$ representing $w+p/q$.
- **Output** Print $w,p,q$ with $0\le p\lt q$ and a reduced fractional part. Use 0 1 for the fractional part of an integer.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Unlike fractions | `0 1 2`<br>`0 1 3` | `0 1 6` |
| Opposite values | `-2 1 2`<br>`1 1 2` | `-3 0 1` |
| Zero second | `2 0 1`<br>`0 0 1` | `2 0 1` |

### 528. Mixed number product

Find the product of the first and second mixed numbers.

- **Input** Two mixed numbers, one per line. Integers $w,p,q$ representing $w+p/q$.
- **Output** Print $w,p,q$ with $0\le p\lt q$ and a reduced fractional part. Use 0 1 for the fractional part of an integer.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Unlike fractions | `0 1 2`<br>`0 1 3` | `0 1 6` |
| Opposite values | `-2 1 2`<br>`1 1 2` | `-3 3 4` |
| Zero second | `2 0 1`<br>`0 0 1` | `0 0 1` |

### 529. Mixed number quotient

Find the quotient of the first and second mixed numbers.

- **Input** Two mixed numbers, one per line. Integers $w,p,q$ representing $w+p/q$.
- **Output** Print $w,p,q$ with $0\le p\lt q$ and a reduced fractional part. Use 0 1 for the fractional part of an integer. Print `UNDEFINED` for division by zero.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Unlike fractions | `0 1 2`<br>`0 1 3` | `1 1 2` |
| Opposite values | `-2 1 2`<br>`1 1 2` | `-1 0 1` |
| Zero second | `2 0 1`<br>`0 0 1` | `UNDEFINED` |

### 530. Canonical mixed form

Is the fraction proper, nonnegative and reduced?

- **Input** Integers $w,p,q$ representing $w+p/q$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0 1` | `1` |
| Reducible | `-2 2 4` | `0` |
| Improper part | `3 5 3` | `0` |

### 531. Mixed numbers with a shared denominator

Express both numbers with proper, nonnegative fractional parts sharing the smallest possible denominator.

- **Input** Two mixed numbers, one per line. Integers $w,p,q$ representing $w+p/q$.
- **Output** Print two lines, each containing whole part, numerator and shared denominator.
- **Constraints** $-10^4\le w,p\le 10^4$, $1\le q\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Unlike fractions | `0 1 2`<br>`0 1 3` | `0 3 6`<br>`0 2 6` |
| Opposite values | `-2 1 2`<br>`1 1 2` | `-2 1 2`<br>`1 1 2` |
| Zero second | `2 0 1`<br>`0 0 1` | `2 0 1`<br>`0 0 1` |

### 532. Complex number record

Define a type for a complex number with real and imaginary components.

- **Input** Decimals $a,b$ for $a+bi$.
- **Output** Print the fields in input order.
- **Constraints** Each component lies in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0` | `0 0` |
| Imaginary | `0 -2` | `0 -2` |
| Mixed parts | `1.5 3` | `1.5 3` |

### 533. Complex number record

Read a complex number with real and imaginary components.

- **Input** Decimals $a,b$ for $a+bi$.
- **Output** Print the fields in input order.
- **Constraints** Each component lies in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0` | `0 0` |
| Imaginary | `0 -2` | `0 -2` |
| Mixed parts | `1.5 3` | `1.5 3` |

### 534. Complex number record

Write a complex number with real and imaginary components.

- **Input** Decimals $a,b$ for $a+bi$.
- **Output** Print the fields in input order.
- **Constraints** Each component lies in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0` | `0 0` |
| Imaginary | `0 -2` | `0 -2` |
| Mixed parts | `1.5 3` | `1.5 3` |

### 535. Complex sum

Find the sum of the first and second complex numbers.

- **Input** Decimals $a,b,c,d$ for $a+bi$ and $c+di$.
- **Output** Print real then imaginary part.
- **Constraints** Each component lies in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero second | `1 2 0 0` | `1 2` |
| Imaginary units | `0 1 0 1` | `0 2` |
| Conjugates | `3 -2 3 2` | `6 0` |

### 536. Complex difference

Find the difference of the first and second complex numbers.

- **Input** Decimals $a,b,c,d$ for $a+bi$ and $c+di$.
- **Output** Print real then imaginary part.
- **Constraints** Each component lies in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero second | `1 2 0 0` | `1 2` |
| Imaginary units | `0 1 0 1` | `0 0` |
| Conjugates | `3 -2 3 2` | `0 -4` |

### 537. Complex product

Find the product of the first and second complex numbers.

- **Input** Decimals $a,b,c,d$ for $a+bi$ and $c+di$.
- **Output** Print real then imaginary part.
- **Constraints** Each component lies in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero second | `1 2 0 0` | `0 0` |
| Imaginary units | `0 1 0 1` | `-1 0` |
| Conjugates | `3 -2 3 2` | `13 0` |

### 538. Complex quotient

Find the quotient of the first and second complex numbers.

- **Input** Decimals $a,b,c,d$ for $a+bi$ and $c+di$.
- **Output** Print real then imaginary part. Print `UNDEFINED` for division by zero.
- **Constraints** Each component lies in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero second | `1 2 0 0` | `UNDEFINED` |
| Imaginary units | `0 1 0 1` | `1 0` |
| Conjugates | `3 -2 3 2` | `0.384615 -0.923077` |

### 539. Complex power

Evaluate $(a+bi)^n$.

- **Input** Integers $a,b,n$.
- **Output** Print real then imaginary part.
- **Constraints** $-10\le a,b\le 10$, $0\le n\le 50$. Exclude $0^0$.

| Case | Input | Output |
|:---|:---|:---|
| Exponent zero | `2 3 0` | `1 0` |
| Imaginary unit | `0 1 4` | `1 0` |
| Mixed parts | `1 1 3` | `-2 2` |

### 540. Plane point record

Define and read a plane point using the specified fields.

- **Input** Decimal coordinates $x,y$.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0` | `0 0` |
| On an axis | `-2 0` | `-2 0` |
| Fractional coordinate | `1.5 -3` | `1.5 -3` |

### 541. Plane point record

Read a plane point using the specified fields.

- **Input** Decimal coordinates $x,y$.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0` | `0 0` |
| On an axis | `-2 0` | `-2 0` |
| Fractional coordinate | `1.5 -3` | `1.5 -3` |

### 542. Plane point record

Format a plane point using the specified fields.

- **Input** Decimal coordinates $x,y$.
- **Output** Print `(x, y)` with the indicated punctuation.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0` | `(0, 0)` |
| On an axis | `-2 0` | `(-2, 0)` |
| Fractional coordinate | `1.5 -3` | `(1.5, -3)` |

### 543. Euclidean distance

Find the Euclidean distance between the points.

- **Input** Two 2D points on one line. Decimal coordinates $x,y$. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Coincident | `0 0 0 0` | `0` |
| Vertical | `-3 1 -3 4` | `3` |
| Diagonal | `1 2 4 6` | `5` |

### 544. Absolute separation along the x-axis

Find the absolute separation along the x-axis between the points.

- **Input** Two 2D points on one line. Decimal coordinates $x,y$. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Coincident | `0 0 0 0` | `0` |
| Vertical | `-3 1 -3 4` | `0` |
| Diagonal | `1 2 4 6` | `3` |

### 545. Absolute separation along the y-axis

Find the absolute separation along the y-axis between the points.

- **Input** Two 2D points on one line. Decimal coordinates $x,y$. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Coincident | `0 0 0 0` | `0` |
| Vertical | `-3 1 -3 4` | `3` |
| Diagonal | `1 2 4 6` | `4` |

### 546. Reflection in the origin

Reflect the point through the origin.

- **Input** Decimal coordinates $x,y$.
- **Output** Print the reflected coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0` | `0 0` |
| On an axis | `-2 0` | `2 0` |
| Fractional coordinate | `1.5 -3` | `-1.5 3` |

### 547. Reflection in the x-axis

Reflect the point through the x-axis.

- **Input** Decimal coordinates $x,y$.
- **Output** Print the reflected coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0` | `0 0` |
| On an axis | `-2 0` | `-2 0` |
| Fractional coordinate | `1.5 -3` | `1.5 3` |

### 548. Reflection in the y-axis

Reflect the point through the y-axis.

- **Input** Decimal coordinates $x,y$.
- **Output** Print the reflected coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0` | `0 0` |
| On an axis | `-2 0` | `2 0` |
| Fractional coordinate | `1.5 -3` | `-1.5 -3` |

### 549. Reflection in the line y=x

Reflect the point through the line $y=x$.

- **Input** Decimal coordinates $x,y$.
- **Output** Print the reflected coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0` | `0 0` |
| On an axis | `-2 0` | `0 -2` |
| Fractional coordinate | `1.5 -3` | `-3 1.5` |

### 550. Reflection in the line y=-x

Reflect the point through the line $y=-x$.

- **Input** Decimal coordinates $x,y$.
- **Output** Print the reflected coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0` | `0 0` |
| On an axis | `-2 0` | `0 2` |
| Fractional coordinate | `1.5 -3` | `3 -1.5` |

### 551. Quadrant 1

Does the point lie strictly inside quadrant 1 of the Cartesian plane?

- **Input** Decimal coordinates $x,y$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Axis | `0 1` | `0` |
| Inside | `1 1` | `1` |
| Opposite | `-1 -1` | `0` |

### 552. Quadrant 2

Does the point lie strictly inside quadrant 2 of the Cartesian plane?

- **Input** Decimal coordinates $x,y$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Axis | `0 1` | `0` |
| Inside | `-1 1` | `1` |
| Opposite | `1 -1` | `0` |

### 553. Quadrant 3

Does the point lie strictly inside quadrant 3 of the Cartesian plane?

- **Input** Decimal coordinates $x,y$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Axis | `0 -1` | `0` |
| Inside | `-1 -1` | `1` |
| Opposite | `1 1` | `0` |

### 554. Quadrant 4

Does the point lie strictly inside quadrant 4 of the Cartesian plane?

- **Input** Decimal coordinates $x,y$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Axis | `0 -1` | `0` |
| Inside | `1 -1` | `1` |
| Opposite | `-1 1` | `0` |

### 555. Space point record

Define and read a space point using the specified fields.

- **Input** Decimal coordinates $x,y,z$.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0 0` | `0 0 0` |
| On a plane | `-2 0 4` | `-2 0 4` |
| Fractional coordinate | `1.5 -3 2` | `1.5 -3 2` |

### 556. Space point record

Read a space point using the specified fields.

- **Input** Decimal coordinates $x,y,z$.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0 0` | `0 0 0` |
| On a plane | `-2 0 4` | `-2 0 4` |
| Fractional coordinate | `1.5 -3 2` | `1.5 -3 2` |

### 557. Space point record

Format a space point using the specified fields.

- **Input** Decimal coordinates $x,y,z$.
- **Output** Print `(x, y, z)` with the indicated punctuation.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0 0` | `(0, 0, 0)` |
| On a plane | `-2 0 4` | `(-2, 0, 4)` |
| Fractional coordinate | `1.5 -3 2` | `(1.5, -3, 2)` |

### 558. Euclidean distance

Find the Euclidean distance between the points.

- **Input** Two 3D points on one line. Decimal coordinates $x,y,z$. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Coincident | `0 0 0 0 0 0` | `0` |
| Along z | `-3 1 4 -3 1 -4` | `8` |
| All axes | `1 2 3 3 5 9` | `7` |

### 559. Absolute separation along the x-axis

Find the absolute separation along the x-axis between the points.

- **Input** Two 3D points on one line. Decimal coordinates $x,y,z$. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Coincident | `0 0 0 0 0 0` | `0` |
| Along z | `-3 1 4 -3 1 -4` | `0` |
| All axes | `1 2 3 3 5 9` | `2` |

### 560. Absolute separation along the y-axis

Find the absolute separation along the y-axis between the points.

- **Input** Two 3D points on one line. Decimal coordinates $x,y,z$. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Coincident | `0 0 0 0 0 0` | `0` |
| Along z | `-3 1 4 -3 1 -4` | `0` |
| All axes | `1 2 3 3 5 9` | `3` |

### 561. Absolute separation along the z-axis

Find the absolute separation along the z-axis between the points.

- **Input** Two 3D points on one line. Decimal coordinates $x,y,z$. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Coincident | `0 0 0 0 0 0` | `0` |
| Along z | `-3 1 4 -3 1 -4` | `8` |
| All axes | `1 2 3 3 5 9` | `6` |

### 562. Reflection in the origin

Reflect the point through the origin.

- **Input** Decimal coordinates $x,y,z$.
- **Output** Print the reflected coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0 0` | `0 0 0` |
| On a plane | `-2 0 4` | `2 0 -4` |
| Fractional coordinate | `1.5 -3 2` | `-1.5 3 -2` |

### 563. Reflection in the xy-plane

Reflect the point through the xy-plane.

- **Input** Decimal coordinates $x,y,z$.
- **Output** Print the reflected coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0 0` | `0 0 0` |
| On a plane | `-2 0 4` | `-2 0 -4` |
| Fractional coordinate | `1.5 -3 2` | `1.5 -3 -2` |

### 564. Reflection in the xz-plane

Reflect the point through the xz-plane.

- **Input** Decimal coordinates $x,y,z$.
- **Output** Print the reflected coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0 0` | `0 0 0` |
| On a plane | `-2 0 4` | `-2 0 4` |
| Fractional coordinate | `1.5 -3 2` | `1.5 3 2` |

### 565. Reflection in the yz-plane

Reflect the point through the yz-plane.

- **Input** Decimal coordinates $x,y,z$.
- **Output** Print the reflected coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0 0` | `0 0 0` |
| On a plane | `-2 0 4` | `2 0 4` |
| Fractional coordinate | `1.5 -3 2` | `-1.5 -3 2` |

### 566. Circle record

Define and read a circle using the specified fields.

- **Input** Decimals $x,y,r$ for center and radius.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit circle | `0 0 1` | `0 0 1` |
| Shifted center | `-1 3 2` | `-1 3 2` |
| Small radius | `1.5 -2 0.5` | `1.5 -2 0.5` |

### 567. Circle record

Read a circle using the specified fields.

- **Input** Decimals $x,y,r$ for center and radius.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit circle | `0 0 1` | `0 0 1` |
| Shifted center | `-1 3 2` | `-1 3 2` |
| Small radius | `1.5 -2 0.5` | `1.5 -2 0.5` |

### 568. Circle record

Format a circle using the specified fields.

- **Input** Decimals $x,y,r$ for center and radius.
- **Output** Print `((x, y), r)` with the indicated punctuation.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit circle | `0 0 1` | `((0, 0), 1)` |
| Shifted center | `-1 3 2` | `((-1, 3), 2)` |
| Small radius | `1.5 -2 0.5` | `((1.5, -2), 0.5)` |

### 569. Circumference

Find the circumference of the circle.

- **Input** Decimals $x,y,r$ for center and radius.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit circle | `0 0 1` | `6.283185` |
| Shifted center | `-1 3 2` | `12.566371` |
| Small radius | `1.5 -2 0.5` | `3.141593` |

### 570. Disk area

Find the area of the disk.

- **Input** Decimals $x,y,r$ for center and radius.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit circle | `0 0 1` | `3.141593` |
| Shifted center | `-1 3 2` | `12.566371` |
| Small radius | `1.5 -2 0.5` | `0.785398` |

### 571. Two circle boundaries

How do the boundaries of the two circles meet?

- **Input** Decimals $x,y,r$ for center and radius. Repeat on a second line.
- **Output** Print `SAME` for coincident boundaries, `APART` for external separation, `INSIDE` for strict nesting, `TOUCH` for tangency, or `CROSS` otherwise.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Coincident | `0 0 2`<br>`0 0 2` | `SAME` |
| Internal tangency | `0 0 2`<br>`1 0 1` | `TOUCH` |
| Two intersections | `0 0 2`<br>`2 0 2` | `CROSS` |

### 572. Interior point

Is the given point strictly inside the circle? Boundary points are outside.

- **Input** Decimals $x,y,r$ for center and radius. Line 2 gives the point in 2 dimensions.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Center | `0 0 2`<br>`0 0` | `1` |
| Boundary | `0 0 2`<br>`2 0` | `0` |
| Exterior | `0 0 2`<br>`2 1` | `0` |

### 573. Area covered by two disks

Find the area covered by at least one disk. Count their overlap once.

- **Input** Decimals $x,y,r$ for center and radius. Repeat on a second line.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Disjoint | `0 0 1`<br>`3 0 1` | `6.283185` |
| Nested | `0 0 3`<br>`1 0 1` | `28.274334` |
| Partial overlap | `0 0 1`<br>`1 0 1` | `5.054816` |

### 574. Sphere record

Define and read a sphere using the specified fields.

- **Input** Decimals $x,y,z,r$ for center and radius.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit sphere | `0 0 0 1` | `0 0 0 1` |
| Shifted center | `-1 3 2 2` | `-1 3 2 2` |
| Small radius | `1.5 -2 0 0.5` | `1.5 -2 0 0.5` |

### 575. Sphere record

Read a sphere using the specified fields.

- **Input** Decimals $x,y,z,r$ for center and radius.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit sphere | `0 0 0 1` | `0 0 0 1` |
| Shifted center | `-1 3 2 2` | `-1 3 2 2` |
| Small radius | `1.5 -2 0 0.5` | `1.5 -2 0 0.5` |

### 576. Sphere record

Format a sphere using the specified fields.

- **Input** Decimals $x,y,z,r$ for center and radius.
- **Output** Print `((x, y, z), r)` with the indicated punctuation.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit sphere | `0 0 0 1` | `((0, 0, 0), 1)` |
| Shifted center | `-1 3 2 2` | `((-1, 3, 2), 2)` |
| Small radius | `1.5 -2 0 0.5` | `((1.5, -2, 0), 0.5)` |

### 577. Surface area

Find the surface area of the sphere.

- **Input** Decimals $x,y,z,r$ for center and radius.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit sphere | `0 0 0 1` | `12.566371` |
| Shifted center | `-1 3 2 2` | `50.265482` |
| Small radius | `1.5 -2 0 0.5` | `3.141593` |

### 578. Volume

Find the volume of the sphere.

- **Input** Decimals $x,y,z,r$ for center and radius.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit sphere | `0 0 0 1` | `4.18879` |
| Shifted center | `-1 3 2 2` | `33.510322` |
| Small radius | `1.5 -2 0 0.5` | `0.523599` |

### 579. Two sphere surfaces

How do the boundaries of the two spheres meet?

- **Input** Decimals $x,y,z,r$ for center and radius. Repeat on a second line.
- **Output** Print `SAME` for coincident boundaries, `APART` for external separation, `INSIDE` for strict nesting, `TOUCH` for tangency, or `CROSS` otherwise.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Separated | `0 0 0 1`<br>`3 0 0 1` | `APART` |
| Nested | `0 0 0 3`<br>`1 0 0 1` | `INSIDE` |
| External tangency | `0 0 0 2`<br>`3 0 0 1` | `TOUCH` |

### 580. Interior point

Is the point strictly inside the sphere? Exclude points on the surface.

- **Input** Decimals $x,y,z,r$ for center and radius. Line 2 gives the point in 3 dimensions.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Center | `0 0 0 2`<br>`0 0 0` | `1` |
| On surface | `0 0 0 2`<br>`0 2 0` | `0` |
| Exterior | `0 0 0 2`<br>`1 2 0` | `0` |

### 581. Triangle record

Define and read a triangle using the specified fields.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Right triangle | `0 0 3 0 0 4` | `0 0 3 0 0 4` |
| Right isosceles | `0 0 1 0 0 1` | `0 0 1 0 0 1` |
| Isosceles | `-2 0 2 0 0 3` | `-2 0 2 0 0 3` |

### 582. Triangle record

Read a triangle using the specified fields.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print the fields in input order.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Right triangle | `0 0 3 0 0 4` | `0 0 3 0 0 4` |
| Right isosceles | `0 0 1 0 0 1` | `0 0 1 0 0 1` |
| Isosceles | `-2 0 2 0 0 3` | `-2 0 2 0 0 3` |

### 583. Triangle record

Format a triangle using the specified fields.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print `((x1, y1), (x2, y2), (x3, y3))` with the indicated punctuation.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Right triangle | `0 0 3 0 0 4` | `((0, 0), (3, 0), (0, 4))` |
| Right isosceles | `0 0 1 0 0 1` | `((0, 0), (1, 0), (0, 1))` |
| Isosceles | `-2 0 2 0 0 3` | `((-2, 0), (2, 0), (0, 3))` |

### 584. Valid triangle

Do the points form a triangle with nonzero area?

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Repeated | `0 0 0 0 1 1` | `0` |
| Collinear | `0 0 1 1 2 2` | `0` |
| Valid | `0 0 0 1 2 3` | `1` |

### 585. Triangle perimeter

Find the perimeter of the triangle.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Right triangle | `0 0 3 0 0 4` | `12` |
| Right isosceles | `0 0 1 0 0 1` | `3.414214` |
| Isosceles | `-2 0 2 0 0 3` | `11.211103` |

### 586. Triangle area

Find the area of the triangle.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Right triangle | `0 0 3 0 0 4` | `6` |
| Right isosceles | `0 0 1 0 0 1` | `0.5` |
| Isosceles | `-2 0 2 0 0 3` | `6` |

### 587. Triangle centroid

Find the centroid of the triangle.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print the two centroid coordinates.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Right triangle | `0 0 3 0 0 4` | `1 1.333333` |
| Right isosceles | `0 0 1 0 0 1` | `0.333333 0.333333` |
| Isosceles | `-2 0 2 0 0 3` | `0 1` |

### 588. Triangle vertex with the greatest x-coordinate

Find the vertex with the greatest x-coordinate of the triangle.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print both coordinates. Use the first vertex in a tie.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Tied x | `0 0 3 0 3 4` | `3 0` |
| Second vertex | `0 0 1 0 0 1` | `1 0` |
| Tied base height | `-2 0 2 0 0 3` | `2 0` |

### 589. Triangle vertex with the least y-coordinate

Find the vertex with the least y-coordinate of the triangle.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print both coordinates. Use the first vertex in a tie.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Right triangle | `0 0 3 0 0 4` | `0 0` |
| Right isosceles | `0 0 1 0 0 1` | `0 0` |
| Isosceles | `-2 0 2 0 0 3` | `-2 0` |

### 590. Distance to vertices

Find the sum of the distances from $P$ to the vertices.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$. Line 2 gives two decimal coordinates for $P$.
- **Output** Print the value.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Interior | `0 0 3 0 0 4`<br>`1 1` | `6.812559` |
| Vertex | `0 0 3 0 0 4`<br>`0 0` | `7` |
| Exterior | `0 0 3 0 0 4`<br>`3 4` | `12` |

### 591. Point in a triangle

Is $P$ inside the triangle or on its boundary?

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$. Line 2 gives two decimal coordinates for $P$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Interior | `0 0 3 0 0 4`<br>`1 1` | `1` |
| Vertex | `0 0 3 0 0 4`<br>`0 0` | `1` |
| Exterior | `0 0 3 0 0 4`<br>`3 4` | `0` |

### 592. Triangle by coordinates

Classify the triangle by its vertices.

- **Input** Six decimals $x_1,y_1,x_2,y_2,x_3,y_3$ for vertices $A,B,C$.
- **Output** Print `EQUILATERAL`, `RIGHT_ISOSCELES`, `RIGHT`, `ISOSCELES` or `SCALENE`. Use the first applicable label.
- **Constraints** Every coordinate is in $[-1000,1000]$. The vertices are noncollinear.

| Case | Input | Output |
|:---|:---|:---|
| Right triangle | `0 0 3 0 0 4` | `RIGHT` |
| Right isosceles | `0 0 1 0 0 1` | `RIGHT_ISOSCELES` |
| Isosceles | `-2 0 2 0 0 3` | `ISOSCELES` |

## Unit 09. Calendar and structured records

**Dates and records.** Write dates as `day month year` without padding unless a display format is specified. Use the proleptic Gregorian calendar for all years. Use 24-hour times from `00:00` through `23:59`.

For 607–620, each record occupies one line. Separate fields with `;` and no surrounding spaces. Names and text fields are nonempty, have no delimiter or line break, and respect the stated character limits. Text IDs contain letters or digits. Keep all fields in input order. Normalize numeric output as above.

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [593](#593-date-record) · [612](#612-player-details).

### 593. Date record

Define a record for a calendar date.

- **Input** A date in day, month, year order.
- **Output** Print the fields in input order.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| First date | `1 1 1` | `1 1 1` |
| Leap day | `29 2 2000` | `29 2 2000` |
| Last date | `31 12 9999` | `31 12 9999` |

### 594. Date record

Read a calendar date into a record.

- **Input** A date in day, month, year order.
- **Output** Print the fields in input order.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| First date | `1 1 1` | `1 1 1` |
| Leap day | `29 2 2000` | `29 2 2000` |
| Last date | `31 12 9999` | `31 12 9999` |

### 595. Format a date

Write the date with leading zeros.

- **Input** A date in day, month, year order.
- **Output** Print DD/MM/YYYY.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| First date | `1 1 1` | `01/01/0001` |
| Leap day | `29 2 2000` | `29/02/2000` |
| Last date | `31 12 9999` | `31/12/9999` |

### 596. Leap year

Is this a Gregorian leap year?

- **Input** Integer year $y$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le y\le 9999$.

| Case | Input | Output |
|:---|:---|:---|
| Ordinary | `2023` | `0` |
| Non-leap century | `1900` | `0` |
| Leap century | `2000` | `1` |

### 597. Day of year

Find the day number within the year, counting January 1 as day 1.

- **Input** A date in day, month, year order.
- **Output** Print one integer.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| New Year | `1 1 1` | `1` |
| Leap day | `29 2 2000` | `60` |
| Leap year end | `31 12 2024` | `366` |

### 598. Absolute day number

Find the day number counting 1 January, year 1 as day 1.

- **Input** A date in day, month, year order.
- **Output** Print one integer.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| First date | `1 1 1` | `1` |
| Leap day | `29 2 2000` | `730179` |
| Last date | `31 12 9999` | `3652059` |

### 599. Date within a year

Find day $k$ of year $y$, counting from 1.

- **Input** Integers $y,k$.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. $1\le k\le 365$ or $1\le k\le 366$ in a leap year.

| Case | Input | Output |
|:---|:---|:---|
| Year start | `2023 1` | `1 1 2023` |
| Leap day | `2024 60` | `29 2 2024` |
| Year end | `2000 366` | `31 12 2000` |

### 600. Date from absolute day number

Find the date with absolute day number $n$. Day 1 is 1 January, year 1.

- **Input** One integer $n$.
- **Output** Print day, month and year.
- **Constraints** $1\le n\le 3652059$.

| Case | Input | Output |
|:---|:---|:---|
| First date | `1` | `1 1 1` |
| Year transition | `366` | `1 1 2` |
| Last date | `3652059` | `31 12 9999` |

### 601. Next day

Find the next calendar date.

- **Input** A date in day, month, year order.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. The result must also be valid.

| Case | Input | Output |
|:---|:---|:---|
| Leap day | `28 2 2024` | `29 2 2024` |
| Century | `28 2 1900` | `1 3 1900` |
| Year change | `31 12 2025` | `1 1 2026` |

### 602. Previous day

Find the previous calendar date.

- **Input** A date in day, month, year order.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. The result must also be valid.

| Case | Input | Output |
|:---|:---|:---|
| Leap year | `1 3 2024` | `29 2 2024` |
| Ordinary year | `1 3 2023` | `28 2 2023` |
| Year change | `1 1 2026` | `31 12 2025` |

### 603. Offset after a date

Find the date $k$ days after the input date.

- **Input** A date in day, month, year order. Line 2 gives integer $k$.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. $0\le k\le 3652058$. The resulting year must also lie in range.

| Case | Input | Output |
|:---|:---|:---|
| No shift | `1 1 2024`<br>`0` | `1 1 2024` |
| Leap crossing | `28 2 2024`<br>`2` | `1 3 2024` |
| New year | `31 12 2023`<br>`1` | `1 1 2024` |

### 604. Offset before a date

Find the date $k$ days before the input date.

- **Input** A date in day, month, year order. Line 2 gives integer $k$.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. $0\le k\le 3652058$. The resulting year must also lie in range.

| Case | Input | Output |
|:---|:---|:---|
| No shift | `1 1 2024`<br>`0` | `1 1 2024` |
| Leap crossing | `1 3 2024`<br>`2` | `28 2 2024` |
| Previous year | `1 1 2024`<br>`1` | `31 12 2023` |

### 605. Elapsed days

Find the absolute number of days between the two dates.

- **Input** A date in day, month, year order. Repeat on line 2.
- **Output** Print one integer.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| Same date | `1 1 1`<br>`1 1 1` | `0` |
| Leap crossing | `28 2 2024`<br>`1 3 2024` | `2` |
| Reverse order | `1 1 2025`<br>`31 12 2024` | `1` |

### 606. Compare dates

Compare the first date with the second.

- **Input** A date in day, month, year order. Repeat on line 2.
- **Output** Print $-1$, $0$ or $1$ if the first is earlier, equal or later.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| Same date | `1 1 1`<br>`1 1 1` | `0` |
| Leap crossing | `28 2 2024`<br>`1 3 2024` | `-1` |
| Reverse order | `1 1 2025`<br>`31 12 2024` | `1` |

### D01. Day of the week

Which weekday contains the date?

- **Input** A date in day, month, year order.
- **Output** Print `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` or `SUN`.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| First date | `1 1 1` | `MON` |
| Leap day | `29 2 2000` | `TUE` |
| Last date | `31 12 9999` | `FRI` |

### 607. Province details

Store the province in a typed record.

- **Input** One record containing integer code, province name, decimal area.
- **Output** Print the record in the same field order.
- **Constraints** Integer code from 1 to 32767, name up to 30 characters, area in $(0,10^7]$.

| Case | Input | Output |
|:---|:---|:---|
| Lower bounds | `1;Nam;0.01` | `1;Nam;0.01` |
| Spaced name | `48;Da Nang;1285.4` | `48;Da Nang;1285.4` |
| Upper bounds | `32767;Ban Mai;10000000` | `32767;Ban Mai;10000000` |

### 608. Milk carton details

Store the milk carton in a typed record.

- **Input** One record containing brand, decimal weight in grams, expiry date.
- **Output** Print the record in the same field order.
- **Constraints** Brand up to 20 characters, weight in $(0,10^6]$ grams. Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| Minimum weight | `A;0.01;1 1 1` | `A;0.01;1 1 1` |
| Leap date | `Blue Milk;250;29 2 2024` | `Blue Milk;250;29 2 2024` |
| Largest weight | `Farm;1000000;31 12 9999` | `Farm;1000000;31 12 9999` |

### 609. Movie ticket details

Store the movie ticket in a typed record.

- **Input** One record containing film title, integer price, time, date.
- **Output** Print the record in the same field order.
- **Constraints** Title up to 20 characters. Price 0 to 2147483647. Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| Free ticket | `Sky;0;00:00;1 1 2024` | `Sky;0;00:00;1 1 2024` |
| Leap date | `Blue Sea;90000;12:30;29 2 2024` | `Blue Sea;90000;12:30;29 2 2024` |
| Last minute | `Moon;2147483647;23:59;31 12 2026` | `Moon;2147483647;23:59;31 12 2026` |

### 610. Stock item details

Store the stock item in a typed record.

- **Input** One record containing item name, integer unit price, integer stock.
- **Output** Print the record in the same field order.
- **Constraints** Name up to 20 characters. Both numbers are in $[0,2147483647]$.

| Case | Input | Output |
|:---|:---|:---|
| Free item | `Tea;0;4` | `Tea;0;4` |
| No stock | `Hot Tea;20;0` | `Hot Tea;20;0` |
| Highest price | `Rice;2147483647;200` | `Rice;2147483647;200` |

### 611. Flight details

Store the flight in a typed record.

- **Input** One record containing flight ID, date, time, origin, destination.
- **Output** Print the record in the same field order.
- **Constraints** ID up to 5 characters, locations up to 20 each. Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| Midnight | `A;1 1 2024;00:00;Hue;Hanoi` | `A;1 1 2024;00:00;Hue;Hanoi` |
| Leap date | `VN123;29 2 2024;09:15;Ha Noi;Da Nang` | `VN123;29 2 2024;09:15;Ha Noi;Da Nang` |
| Last minute | `Q9;31 12 2026;23:59;Da Lat;Hue` | `Q9;31 12 2026;23:59;Da Lat;Hue` |

### 612. Player details

Store the player in a typed record.

- **Input** One record containing player ID, name, date of birth.
- **Output** Print the record in the same field order.
- **Constraints** ID up to 10 characters, name up to 30. Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| Short ID | `A;An;1 1 2001` | `A;An;1 1 2001` |
| Leap birthday | `P10;Minh Anh;29 2 2000` | `P10;Minh Anh;29 2 2000` |
| Longest ID | `ABCDE12345;Nam;31 12 1999` | `ABCDE12345;Nam;31 12 1999` |

### 613. Team roster

Read a team record and its roster.

- **Input** Team ID, name and count $n$ on line 1. Then $n$ player records, each with ID, name and birth date.
- **Output** Print the header followed by the records in order.
- **Constraints** Team ID up to 5 characters, team name up to 30, $0\le n\le 30$. ID up to 10 characters, name up to 30. Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| Empty team | `T;City;0` | `T;City;0` |
| One player | `Q1;United;1`<br>`P1;Linh;29 2 2004` | `Q1;United;1`<br>`P1;Linh;29 2 2004` |
| Two players | `A1234;Blue Sky;2`<br>`A;An;1 1 1999`<br>`B;Bao;3 2 2002` | `A1234;Blue Sky;2`<br>`A;An;1 1 1999`<br>`B;Bao;3 2 2002` |

### 614. Employee details

Store the employee in a typed record.

- **Input** One record containing employee ID, name, decimal salary.
- **Output** Print the record in the same field order.
- **Constraints** ID up to 5 characters, name up to 30, salary in $[0,10^9]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero salary | `A;An;0` | `A;An;0` |
| Decimal salary | `E07;Minh An;1234.5` | `E07;Minh An;1234.5` |
| Upper bound | `A1234;Bao;1000000000` | `A1234;Bao;1000000000` |

### 615. Applicant details

Read the applicant details and compute the total mark.

- **Input** One record containing ID, name, decimal math, physics and chemistry marks.
- **Output** Print the record in the same field order. Append the sum of the marks.
- **Constraints** ID up to 5 characters, name up to 30, each mark in $[0,10]$.

| Case | Input | Output |
|:---|:---|:---|
| All zero | `A;An;0;0;0` | `A;An;0;0;0;0` |
| Fractional mark | `T1;Mai Anh;7.5;8;9` | `T1;Mai Anh;7.5;8;9;24.5` |
| Full marks | `X1234;Giang;10;10;10` | `X1234;Giang;10;10;10;30` |

### 616. Thesis details

Store the thesis in a typed record.

- **Input** One record containing ID, title, student, supervisor, integer year.
- **Output** Print the record in the same field order.
- **Constraints** ID up to 10 characters, title up to 100, each name up to 30. Year 1 to 9999.

| Case | Input | Output |
|:---|:---|:---|
| First year | `A;AI;An;Le;1` | `A;AI;An;Le;1` |
| Multiple words | `LV012;River Travel;Mai Anh;Bao Le;2026` | `LV012;River Travel;Mai Anh;Bao Le;2026` |
| Last year | `ABCDEFGHIJ;Math;Nam;Long;9999` | `ABCDEFGHIJ;Math;Nam;Long;9999` |

### 617. Student details

Read the student details and compute the average mark.

- **Input** One record containing name, integer marks for math and literature.
- **Output** Print the record in the same field order. Append the arithmetic mean of the marks.
- **Constraints** Name up to 30 characters, both marks in $[0,10]$.

| Case | Input | Output |
|:---|:---|:---|
| All zero | `An;0;0` | `An;0;0;0` |
| Half mark | `Le Mai;8;9` | `Le Mai;8;9;8.5` |
| Full marks | `Hoa;10;10` | `Hoa;10;10;10` |

### 618. Class roster

Read a class record and its roster.

- **Input** Class name and count $n$ on line 1. Then $n$ records with name and two integer marks for math and literature.
- **Output** Print the header followed by the records in order. Append each student’s mean to their record.
- **Constraints** Class name up to 30 characters, $0\le n\le 50$. Name up to 30 characters, both marks in $[0,10]$.

| Case | Input | Output |
|:---|:---|:---|
| Empty class | `A;0` | `A;0` |
| One student | `Grade 1;1`<br>`Mai;7;8` | `Grade 1;1`<br>`Mai;7;8;7.5` |
| Two students | `K12;2`<br>`An;0;0`<br>`Bao;10;10` | `K12;2`<br>`An;0;0;0`<br>`Bao;10;10;10` |

### 619. Savings account details

Store the savings account in a typed record.

- **Input** One record containing ID, savings type, customer, integer identity number, opening date, decimal deposit.
- **Output** Print the record in the same field order.
- **Constraints** Lengths up to 5, 10 and 30 characters respectively. Identity 1 to 2147483647, deposit in $[0,10^{12}]$. Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| Zero deposit | `A;Flex;An;1;1 1 2024;0` | `A;Flex;An;1;1 1 2024;0` |
| Leap date | `ST123;Fixed;Mai Anh;1234;29 2 2024;22.5` | `ST123;Fixed;Mai Anh;1234;29 2 2024;22.5` |
| Maximum deposit | `Z;Long;Binh;2147483647;31 12 2026;1000000000000` | `Z;Long;Binh;2147483647;31 12 2026;1000000000000` |

### 620. Agency details

Store the agency in a typed record.

- **Input** One record containing ID, name, integer phone number, start date, address, email.
- **Output** Print the record in the same field order.
- **Constraints** ID up to 5 characters, name up to 30, address and email up to 50 each. Phone 1 to 2147483647. Valid Gregorian dates, years 1 through 9999.

| Case | Input | Output |
|:---|:---|:---|
| Smallest phone | `A;An;1;1 1 2001;Hue;a@x.co` | `A;An;1;1 1 2001;Hue;a@x.co` |
| Leap date | `DL2;Sun Tours;123456;29 2 2024;Ha Noi;a+b@x.vn` | `DL2;Sun Tours;123456;29 2 2024;Ha Noi;a+b@x.vn` |
| Maximum phone | `Q1234;Bay;2147483647;31 12 2026;Da Lat;y@x.vn` | `Q1234;Bay;2147483647;31 12 2026;Da Lat;y@x.vn` |

## Unit 10. Recursion, trees and search

**Recursion.** Each task in this unit calls for a recursive implementation unless it asks for a data structure. Array and matrix formats follow Units 05 and 06. For repeated tasks 760–764 the goals follow the index, including repetitions.

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [702](#702-first-integers) · [722](#722-sum-all-entries) · [742](#742-even-powers) · [762](#762-recursive-odd-digits-only).

### 702. First integers

Recursively evaluate $\displaystyle\sum_{k=1}^{n}k$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `1` |
| Two terms | `2` | `3` |
| Longer sum | `10` | `55` |

### 703. Recursive factorial

Compute $n!$ recursively, including $0!=1$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $0\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0` | `1` |
| One | `1` | `1` |
| Large result | `20` | `2432902008176640000` |

### 704. Sum even entries

Use recursion to sum even entries.

- **Input** One integer array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `1`<br>`3` | `0` |
| Even only | `3`<br>`-2 0 4` | `2` |
| Mixed parity | `5`<br>`9 8 7 6 4` | `18` |

### 705. Count positive entries

Use recursion to count positive entries.

- **Input** One decimal array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 400$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `0` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `3` |

### 706. Recursive cube root

Evaluate $\sqrt[3]{x}$ recursively over the real numbers.

- **Input** One decimal $x$.
- **Output** Print the value.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Negative | `-8` | `-2` |
| Zero | `0` | `0` |
| Fraction | `0.12` | `0.493242` |

### 707. Fibonacci number

Compute the term $F_n$ recursively for $F_0=0$, $F_1=1$ and $F_n=F_{n-1}+F_{n-2}$ for $n\ge 2$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $0\le n\le 300$.

| Case | Input | Output |
|:---|:---|:---|
| Index zero | `0` | `0` |
| Index one | `1` | `1` |
| Later term | `30` | `832040` |

### 708. Doubly linked integers

Build a doubly linked list and traverse it in both directions.

- **Input** An integer array, possibly empty.
- **Output** Print the forward and backward traversals on separate lines. Use `EMPTY` per empty line.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY`<br>`EMPTY` |
| Singleton | `1`<br>`1` | `1`<br>`1` |
| Several nodes | `3`<br>`4 0 -1` | `4 0 -1`<br>`-1 0 4` |

### 709. Integer binary tree

Build the binary tree described in preorder. Print its inorder traversal.

- **Input** One line of space-separated integer node values. A dot represents an empty subtree.
- **Output** Print the inorder values, or `EMPTY`.
- **Constraints** A complete encoding of one tree with 0 to 400 nodes. Values in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `.` | `EMPTY` |
| Leaf | `5 . .` | `5` |
| Asymmetric | `4 2 . 3 . . 7 . .` | `2 3 4 7` |

### 710. Factorial denominators

Recursively evaluate $\displaystyle\sum_{k=1}^{n}\frac{x^k}{k!}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `-0.666667` |

### 711. Leaves in a fraction tree

Insert fractions into a binary search tree in input order. Ignore equal values and count the leaves recursively.

- **Input** Count $n$ on line 1, followed by $n$ pairs $p,q$ for $p/q$, one pair per line.
- **Output** Print the count.
- **Constraints** $0\le n\le 400$. $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `0` |
| Equivalent | `2`<br>`1 2`<br>`2 4` | `1` |
| Two leaves | `3`<br>`1 2`<br>`0 1`<br>`3 4` | `2` |

### 712. Coupled sequences

Given $X_0=1,Y_0=0$, find $X_n,Y_n$ where $X_k=X_{k-1}+Y_{k-1}$ and $Y_k=3X_{k-1}+2Y_{k-1}$ for $k\ge 1$.

- **Input** One integer $n$.
- **Output** Print $X_n$ and $Y_n$.
- **Constraints** $0\le n\le 300$.

| Case | Input | Output |
|:---|:---|:---|
| Initial pair | `0` | `1 0` |
| First step | `1` | `1 3` |
| Later pair | `5` | `142 327` |

### 713. Squared weights

Find $X_n$ given $X_0=1$ and $X_k=\sum_{i=0}^{k-1}(k-i)^2X_i$ for $k\ge 1$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $0\le n\le 200$.

| Case | Input | Output |
|:---|:---|:---|
| Initial term | `0` | `1` |
| First step | `1` | `1` |
| Later term | `4` | `63` |

### 714. Tower of Hanoi

Move all $n$ disks from peg 1 to peg 3 using peg 2. Move one top disk at a time and never place a larger disk above a smaller one.

- **Input** One integer $n$.
- **Output** Print a shortest move list, one source and destination peg per line.
- **Constraints** $1\le n\le 15$.

| Case | Input | Output |
|:---|:---|:---|
| One item | `1` | `1 3` |
| Two items | `2` | `1 2`<br>`1 3`<br>`2 3` |
| Three items | `3` | `1 3`<br>`1 2`<br>`3 2`<br>`1 3`<br>`2 1`<br>`2 3`<br>`1 3` |

### 715. All permutations

Generate every permutation of $1,\ldots,n$.

- **Input** One integer $n$.
- **Output** Print one permutation per line in lexicographic order.
- **Constraints** $1\le n\le 8$.

| Case | Input | Output |
|:---|:---|:---|
| One item | `1` | `1` |
| Two items | `2` | `1 2`<br>`2 1` |
| Three items | `3` | `1 2 3`<br>`1 3 2`<br>`2 1 3`<br>`2 3 1`<br>`3 1 2`<br>`3 2 1` |

### 716. Eight queens

Place eight mutually nonattacking queens on an $8\times 8$ board. The first queen must be in column $c$ of row 1.

- **Input** An integer $c$.
- **Output** Print the lexicographically smallest list of column numbers in row order, or `NONE`.
- **Constraints** $1\le c\le 8$.

| Case | Input | Output |
|:---|:---|:---|
| Left edge | `1` | `1 5 8 6 3 7 2 4` |
| Middle | `4` | `4 1 5 8 2 7 3 6` |
| Right edge | `8` | `8 2 4 1 7 5 3 6` |

### 717. Knight’s tour

Visit every cell of an $8\times 8$ board once by legal knight moves, starting at $(r,c)$. A move changes one coordinate by 1 and the other by 2 in absolute value.

- **Input** Integers $r,c$.
- **Output** Print any valid tour as eight rows of visit numbers from 1 to 64.
- **Constraints** $1\le r,c\le 8$.

| Case | Input | Output |
|:---|:---|:---|
| Corner | `1 1` | `1 16 31 40 3 18 21 56`<br>`30 39 2 17 42 55 4 19`<br>`15 32 41 46 53 20 57 22`<br>`38 29 48 43 58 45 54 5`<br>`33 14 37 52 47 60 23 62`<br>`28 49 34 59 44 63 6 9`<br>`13 36 51 26 11 8 61 24`<br>`50 27 12 35 64 25 10 7` |
| Edge | `1 4` | `34 19 16 1 32 49 14 63`<br>`17 2 33 50 15 62 31 48`<br>`20 35 18 43 54 47 64 13`<br>`3 40 51 46 61 42 53 30`<br>`36 21 44 41 52 55 12 59`<br>`7 4 39 56 45 60 29 26`<br>`22 37 6 9 24 27 58 11`<br>`5 8 23 38 57 10 25 28` |
| Center | `4 4` | `3 40 5 22 19 26 29 24`<br>`6 21 2 41 30 23 18 27`<br>`47 4 39 20 59 28 25 32`<br>`38 7 48 1 42 31 58 17`<br>`11 46 37 60 49 62 33 56`<br>`8 51 10 43 36 57 16 63`<br>`45 12 53 50 61 14 55 34`<br>`52 9 44 13 54 35 64 15` |

### 718. Print the array in input order

Use recursion to print the array in input order.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 400$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `5 0 -2 5 1` |

### 719. Print the array in reverse

Use recursion to print the array in reverse.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 400$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `1 5 -2 0 5` |

### 720. Count positive entries

Use recursion to count positive entries.

- **Input** One decimal array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 400$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `0` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `3` |

### 721. Recursive distinct count

Count distinct values recursively.

- **Input** One integer array $A$.
- **Output** Print the count.
- **Constraints** $1\le n\le 400$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| One value | `1`<br>`0` | `1` |
| All equal | `3`<br>`3 3 3` | `1` |
| Tied frequencies | `5`<br>`5 1 1 5 2` | `3` |

### 722. Sum all entries

Use recursion to sum all entries.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-6` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `4` |

### 723. Sum positive entries

Use recursion to sum positive entries.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `0` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `6` |

### 724. Multiply entries greater than their predecessor

Use recursion to multiply entries greater than their predecessor.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Constant | `2`<br>`1 1` | `1` |
| Mixed signs | `4`<br>`-3 -2 1.5 3` | `-9` |

### 725. Test whether all entries are negative

Use recursion to test whether all entries are negative.

- **Input** One decimal array $A$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 400$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `1` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `0` |

### 726. Find the largest value

Use recursion to find the largest value.

- **Input** One decimal array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `2.5` |

### 727. Recursive maximum position

Find the first maximum position recursively.

- **Input** One decimal array $A$.
- **Output** Print its position.
- **Constraints** $1\le n\le 400$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One value | `1`<br>`0` | `1` |
| Tied maximum | `3`<br>`-2 -1 -1` | `2` |
| Final maximum | `3`<br>`1 2 3` | `3` |

### 728. Recursive decimal sort

Sort the entries in ascending order recursively.

- **Input** One decimal array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 400$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-1.5 -3 -1.5` | `-3 -1.5 -1.5` |
| Mixed signs | `5`<br>`2.5 0 -2 2.5 1` | `-2 0 1 2.5 2.5` |

### 729. Recursive even sort

Sort only even entries in their original slots in ascending order recursively.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 400$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Singleton | `1`<br>`1` | `1` |
| Repeated entries | `4`<br>`3 3 2 2` | `3 3 2 2` |
| Mixed signs | `6`<br>`5 -4 3 0 -2 1` | `5 -4 3 -2 0 1` |

### 730. First integers

Recursively evaluate $\displaystyle\sum_{k=1}^{n}k$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `1` |
| Two terms | `2` | `3` |
| Longer sum | `10` | `55` |

### 731. Squares

Recursively evaluate $\displaystyle\sum_{k=1}^{n}k^2$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `1` |
| Two terms | `2` | `5` |
| Longer sum | `10` | `385` |

### 732. Harmonic sum

Recursively evaluate $\displaystyle\sum_{k=1}^{n}\frac{1}{k}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `1` |
| Two terms | `2` | `1.5` |
| Longer sum | `10` | `2.928968` |

### 733. Even denominators

Recursively evaluate $\displaystyle\sum_{k=1}^{n}\frac{1}{2k}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `0.5` |
| Two terms | `2` | `0.75` |
| Longer sum | `10` | `1.464484` |

### 734. Odd denominators

Recursively evaluate $\displaystyle\sum_{k=0}^{n}\frac{1}{2k+1}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `0` | `1` |
| Two terms | `1` | `1.333333` |
| Longer sum | `10` | `2.180875` |

### 735. Consecutive factors

Recursively evaluate $\displaystyle\sum_{k=1}^{n}\frac{1}{k(k+1)}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `0.5` |
| Two terms | `2` | `0.666667` |
| Longer sum | `10` | `0.909091` |

### 736. Consecutive ratios

Recursively evaluate $\displaystyle\sum_{k=1}^{n}\frac{k}{k+1}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `0.5` |
| Two terms | `2` | `1.166667` |
| Longer sum | `10` | `7.980123` |

### 737. Odd over even

Recursively evaluate $\displaystyle\sum_{k=0}^{n}\frac{2k+1}{2k+2}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `0` | `0.5` |
| Two terms | `1` | `1.25` |
| Longer sum | `10` | `9.490061` |

### 738. Recursive factorial

Compute $n!$ recursively.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $0\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| Empty product | `0` | `1` |
| One factor | `1` | `1` |
| Large result | `21` | `51090942171709440000` |

### 739. Recursive power

Evaluate $x^n$ recursively.

- **Input** Two integers $x,n$.
- **Output** Print one integer.
- **Constraints** $-100\le x\le 100$, $0\le n\le 500$, $(x,n)\ne (0,0)$.

| Case | Input | Output |
|:---|:---|:---|
| Zero exponent | `-5 0` | `1` |
| Zero base | `0 7` | `0` |
| Odd exponent | `-3 5` | `-243` |

### 740. Sum of factorials

Recursively evaluate $\displaystyle\sum_{k=1}^{n}k!$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$.

| Case | Input | Output |
|:---|:---|:---|
| First | `1` | `1` |
| Two terms | `2` | `3` |
| Large product | `20` | `2561327494111820313` |

### 741. Powers of x

Recursively evaluate $\displaystyle\sum_{k=1}^{n}x^k$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `10` |

### 742. Even powers

Recursively evaluate $\displaystyle\sum_{k=1}^{n}x^{2k}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `4` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `340` |

### 743. Odd powers

Recursively evaluate $\displaystyle\sum_{k=0}^{n}x^{2k+1}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 0` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `-682` |

### 744. Reciprocal triangular numbers

Recursively evaluate $\displaystyle\sum_{k=1}^{n}\frac{1}{1+2+\cdots+k}$.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `1` | `1` |
| Two terms | `2` | `1.333333` |
| Longer sum | `10` | `1.818182` |

### 745. Factorial denominators

Recursively evaluate $\displaystyle\sum_{k=1}^{n}\frac{x^k}{k!}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 1` | `2` |
| Zero base | `0 3` | `0` |
| Negative base | `-2 4` | `-0.666667` |

### 746. Even factorial denominators

Recursively evaluate $\displaystyle\sum_{k=0}^{n}\frac{x^{2k}}{(2k)!}$.

- **Input** Two integers $x,n$.
- **Output** Print the value.
- **Constraints** $0\le n\le 60$, $-5\le x\le 5$.

| Case | Input | Output |
|:---|:---|:---|
| First index | `2 0` | `1` |
| Zero base | `0 3` | `1` |
| Negative base | `-2 4` | `3.761905` |

### 747. Recursive odd divisor

Find the largest odd divisor of $n$ recursively.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Unit | `1` | `1` |
| Power of two | `64` | `1` |
| Even composite | `100` | `25` |

### 748. Repeated twos

Recursively evaluate $\sqrt{2+\sqrt{2+\cdots+\sqrt{2}}}$ with $n$ radicals.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `1` | `1.414214` |
| Two layers | `2` | `1.847759` |
| Several layers | `6` | `1.999398` |

### 749. Increasing outer terms

Recursively evaluate $\sqrt{n+\sqrt{n-1+\cdots+\sqrt{1}}}$ with $n$ radicals.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `1` | `1` |
| Two layers | `2` | `1.732051` |
| Several layers | `6` | `2.955652` |

### 750. Decreasing outer terms

Recursively evaluate $\sqrt{1+\sqrt{2+\cdots+\sqrt{n}}}$ with $n$ radicals.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `1` | `1` |
| Two layers | `2` | `1.553774` |
| Several layers | `6` | `1.757641` |

### 751. Continued fraction

Recursively evaluate $\frac{1}{1+\frac{1}{1+\cdots+\frac{1}{1+1}}}$ with $n$ fraction bars.

- **Input** One integer $n$.
- **Output** Print the value.
- **Constraints** $1\le n\le 100$.

| Case | Input | Output |
|:---|:---|:---|
| One layer | `1` | `0.5` |
| Two layers | `2` | `0.666667` |
| Several layers | `6` | `0.619048` |

### 752. Recursive digit count

Count the digits of $n$. Use recursion.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `1` |
| Power of ten | `1000` | `4` |
| Internal zeros | `90909` | `5` |

### 753. Recursive digit sum

Add the digits of $n$. Use recursion.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `7` |
| Power of ten | `1000` | `1` |
| Repeated nines | `99999` | `45` |

### 754. Recursive digit product

Multiply the digits of $n$. Use recursion.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `7` |
| Zero factor | `1023` | `0` |
| Repeated nines | `999` | `729` |

### 755. Recursive odd digit count

Count the odd digits of $n$. Use recursion.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| Even only | `8` | `0` |
| Odd only | `135` | `3` |
| Mixed digits | `10457` | `3` |

### 756. Recursive even digit sum

Sum the even digits of $n$. Use recursion.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| Odd only | `7` | `0` |
| Includes zero | `402` | `6` |
| All even | `248` | `14` |

### 757. Recursive odd digit product

Multiply the odd digits of $n$. Use recursion.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| No odd digits | `248` | `1` |
| Includes zero | `507` | `35` |
| All odd | `139` | `27` |

### 758. Recursive leading digit

Find the first digit of $n$. Use recursion.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `8` | `8` |
| Power of ten | `1000` | `1` |
| Internal zero | `902` | `9` |

### 759. Recursive reversed number

Reverse the digits and discard leading zeros in the result. Use recursion.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `7` |
| Trailing zeros | `1200` | `21` |
| Palindrome | `10501` | `10501` |

### 760. Recursive largest digit

Find the largest digit of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `7` |
| First digit largest | `910` | `9` |
| Repeated maximum | `2299` | `9` |

### 761. Recursive largest digit

Find the largest digit of $n$.

- **Input** One integer $n$.
- **Output** Print one integer.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `1` | `1` |
| Repeated maximum | `2881` | `8` |
| Maximum at end | `1209` | `9` |

### 762. Recursive odd digits only

Are all digits odd?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| One digit | `7` | `1` |
| Includes zero | `107` | `0` |
| All odd | `1379` | `1` |

### 763. Recursive odd digits only

Are all digits odd?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| Even digit | `2` | `0` |
| All odd | `13579` | `1` |
| Mixed | `123` | `0` |

### 764. Recursive odd digits only

Are all digits odd?

- **Input** One integer $n$.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $1\le n\le 10^{18}$.

| Case | Input | Output |
|:---|:---|:---|
| Single digit | `9` | `1` |
| Zero in middle | `101` | `0` |
| Repeated odd | `333` | `1` |

### 765. Sum an integer array

Use recursion to sum an integer array.

- **Input** One integer array $A$.
- **Output** Print the value.
- **Constraints** $1\le n\le 400$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-3 -1 -3` | `-7` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `9` |

### 766. Recursive matrix sum

Compute the sum of an integer matrix recursively.

- **Input** One integer matrix $A$.
- **Output** Print one integer.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`0` | `0` |
| Single row | `1 3`<br>`3 1 -2` | `2` |
| Rectangular | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `4` |

## Unit 11. References and memory in Python

**References.** The tasks specify observable behavior. Array and matrix formats follow Units 05 and 06. A reference denotes the same object until it is reassigned.

[Contents](#contents) · [Conventions](#conventions)

### P01. Initialize a reference

Create two references to one mutable cell containing $x$. Write $y$ through the second reference. Report the first cell.

- **Input** Integers $x,y$.
- **Output** Print one integer.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Write zero | `1 0` | `0` |
| Change sign | `-2 7` | `7` |
| Same value | `5 5` | `5` |

### P02. Mutation through a parameter

Swap the contents of two cells inside a function.

- **Input** Integers $x,y$.
- **Output** Print the two new values in order.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Includes zero | `0 1` | `1 0` |
| Equal values | `-2 -2` | `-2 -2` |
| Opposite signs | `7 -9` | `-9 7` |

### P03. Dereference a position

Read the cell $d$ places from the start of the array. Here $d$ is a zero-based offset.

- **Input** One integer array $A$. Next line gives integer $d$.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $0\le d\lt n$.

| Case | Input | Output |
|:---|:---|:---|
| Zero offset | `1`<br>`5`<br>`0` | `5` |
| Final offset | `2`<br>`4 3`<br>`1` | `3` |
| Interior offset | `3`<br>`3 0 1`<br>`1` | `0` |

### P04. Storage for pointers

How many bytes does a table of $n$ pointers occupy on a machine with $b$-bit pointers? Ignore padding.

- **Input** Integers $b,n$.
- **Output** Print the byte count.
- **Constraints** $b\in\{16,32,64\}$, $0\le n\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Zero pointers | `16 0` | `0` |
| 32 bits | `32 3` | `12` |
| 64 bits | `64 3` | `24` |

### P05. Access an array by reference

Pass the array to a function that returns its values in input order.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `5 0 -2 5 1` |

### P06. Edit one array slot

Apply one command at position $k$. INS inserts before $k$, DEL removes it, ADD adds $x$ and SUB subtracts $x$.

- **Input** One integer array $A$. Next line gives the command, $k$ and integer $x$ except for DEL.
- **Output** Print the resulting array. Use `EMPTY` if necessary.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $1\le k\le n$, also $k=n+1$ for INS. $-10^6\le x\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Delete only item | `1`<br>`1`<br>`DEL 1` | `EMPTY` |
| Append | `2`<br>`2 3`<br>`INS 3 4` | `2 3 4` |
| Negative operand | `2`<br>`2 0`<br>`SUB 2 -5` | `2 5` |

### P07. Distinct permutations

Generate all distinct permutations of the input array.

- **Input** One integer array $A$.
- **Output** Print one permutation per line in lexicographic order.
- **Constraints** $1\le n\le 8$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| One item | `1`<br>`3` | `3` |
| All equal | `2`<br>`2 2` | `2 2` |
| Some repeats | `3`<br>`2 1 2` | `1 2 2`<br>`2 1 2`<br>`2 2 1` |

### P08. Shared array update

Update a shared array by swapping the first minimum with the first maximum. Report the original reference.

- **Input** One integer array $A$.
- **Output** Print the resulting array.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `1`<br>`0` | `0` |
| All negative | `3`<br>`-3 -1 -3` | `-1 -3 -3` |
| Mixed signs | `5`<br>`5 0 -2 5 1` | `-2 0 5 5 1` |

### P09. Rebind a reference

A holder points to a cell containing $x$. A function replaces it with a new cell containing $y$. What do the old cell and the holder now contain?

- **Input** Integers $x,y$.
- **Output** Print the old cell’s value and the new cell’s value.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Old zero | `0 2` | `0 2` |
| Equal values | `2 2` | `2 2` |
| New zero | `-2 0` | `-2 0` |

### P10. Generic value

Read a tagged value. Return the value according to its declared type.

- **Input** A tag I for integer, R for decimal or T for text on line 1. The value is on line 2.
- **Output** Print a normalized number or the original text.
- **Constraints** Each value is in $[-10^6,10^6]$. Text has 1 to 100 characters.

| Case | Input | Output |
|:---|:---|:---|
| Integer | `I`<br>`-3` | `-3` |
| Decimal | `R`<br>`2.50` | `2.5` |
| Text | `T`<br>`Red fox` | `Red fox` |

### P11. Matrix references

Access each row through a reference and print the matrix without changes.

- **Input** One integer matrix $A$.
- **Output** Print the resulting matrix.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| One cell | `1 1`<br>`1` | `1` |
| Single row | `1 3`<br>`1 2 3` | `1 2 3` |
| Rectangular | `2 3`<br>`1 2 3`<br>`4 5 6` | `1 2 3`<br>`4 5 6` |

### P12. Insert or remove a matrix line

Insert or delete one row or column. INS places the new line before $k$. DEL removes line $k$.

- **Input** One integer matrix $A$. Next line gives INS or DEL, R or C, integer $k$, then the new values for INS only.
- **Output** Print the resulting matrix. Print `EMPTY` if no cells remain.
- **Constraints** $1\le m,n\le 100$, $-10^4\le a_{ij}\le 10^4$. For an axis of length $t$, $1\le k\le t$ or also $k=t+1$ for INS. Supply exactly one integer per cell of a new line within the original bounds.

| Case | Input | Output |
|:---|:---|:---|
| Delete only row | `1 1`<br>`1`<br>`DEL R 1` | `EMPTY` |
| Append row | `1 3`<br>`1 2 3`<br>`INS R 2 4 5 6` | `1 2 3`<br>`4 5 6` |
| Prepend column | `2 3`<br>`1 2 3`<br>`4 5 6`<br>`INS C 1 0 -1` | `0 1 2 3`<br>`-1 4 5 6` |

## Unit 12. Singly linked lists

**Lists.** Each task uses a singly linked list. An array input starts with its count on one line and its values on the next. For an empty list enter just `0`. When records are specified, put each record on a separate line with `;` between fields as in Unit 09. One position means one node, even for records with several fields.

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [778](#778-linked-integers) · [797](#797-applicant-list).

### 778. Linked integers

Define a generic list type and store integer values.

- **Input** An integer array, possibly empty.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| One node | `1`<br>`5` | `5` |
| Several nodes | `3`<br>`2 -1 2` | `2 -1 2` |

### 779. List of fractions

Build a singly linked list of fractions.

- **Input** Line 1 gives $n$. Each of the next $n$ lines has one value. Integers $p,q$ representing $p/q$.
- **Output** Print each node on its own line in input order, or `EMPTY`. Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** The count $n$ is between 0 and $10^4$ inclusive. $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| Zero numerator | `1`<br>`0 3` | `0 1` |
| Negative denominator | `2`<br>`2 -4`<br>`3 5` | `-1 2`<br>`3 5` |

### 780. List of complex numbers

Build a singly linked list of complex numbers.

- **Input** Line 1 gives $n$. Each of the next $n$ lines has one value. Decimals $a,b$ for $a+bi$.
- **Output** Print each node on its own line in input order, or `EMPTY`.
- **Constraints** The count $n$ is between 0 and $10^4$ inclusive. Each component lies in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| Imaginary | `1`<br>`0 1` | `0 1` |
| Mixed parts | `2`<br>`0 0`<br>`1 -2.5` | `0 0`<br>`1 -2.5` |

### 781. Initialize a list

Create a fresh empty list. Apply the given number of front insertions in order.

- **Input** An integer array, possibly empty.
- **Output** Print the initial size on line 1, then the final list or `EMPTY`.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `0`<br>`EMPTY` |
| One node | `1`<br>`5` | `0`<br>`5` |
| Several nodes | `3`<br>`2 -1 2` | `0`<br>`2 -1 2` |

### 782. Generic node

Create a single generic node with no successor.

- **Input** A text value on one line.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** 1 to 50 printable characters.

| Case | Input | Output |
|:---|:---|:---|
| Single letter | `X` | `X`<br>`NULL` |
| Digit text | `0` | `0`<br>`NULL` |
| Two words | `Red fox` | `Red fox`<br>`NULL` |

### 783. Fraction node

Create a single fraction node with no successor.

- **Input** Integers $p,q$ representing $p/q$.
- **Output** Print its stored fields in reduced form. Print the reduced numerator and positive denominator, using 0 1 for zero. On the next line print `NULL`.
- **Constraints** $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Zero numerator | `0 5` | `0 1`<br>`NULL` |
| Reducible | `-6 8` | `-3 4`<br>`NULL` |
| Negative divisor | `3 -4` | `-3 4`<br>`NULL` |

### L01. Insert at the front

Insert $x$ at the front of the list.

- **Input** An integer array, possibly empty. The last line gives integer $x$.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $-10^6\le x\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty list | `0`<br>`7` | `7` |
| Repeated value | `1`<br>`5`<br>`5` | `5 5` |
| Mixed signs | `2`<br>`2 -3`<br>`0` | `0 2 -3` |

### 784. Traverse the list

Traverse the nodes from head to tail.

- **Input** An integer array, possibly empty.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| One node | `1`<br>`5` | `5` |
| Several nodes | `3`<br>`2 -1 2` | `2 -1 2` |

### 785. List of fractions

Print a singly linked list of fractions.

- **Input** Line 1 gives $n$. Each of the next $n$ lines has one value. Integers $p,q$ representing $p/q$.
- **Output** Print each node on its own line in input order, or `EMPTY`. Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** The count $n$ is between 0 and $10^4$ inclusive. $-10^6\le p,q\le 10^6$, $q\ne 0$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| One fraction | `1`<br>`1 2` | `1 2` |
| Signs and reduction | `2`<br>`2 4`<br>`1 -2` | `1 2`<br>`-1 2` |

### 786. Read a linked list

Read integer values into a generic linked list.

- **Input** An integer array, possibly empty.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| One node | `1`<br>`5` | `5` |
| Several nodes | `3`<br>`2 -1 2` | `2 -1 2` |

### 787. List and total

Build a linked list, display it and add its values.

- **Input** An integer array, possibly empty.
- **Output** Print the list or `EMPTY` on line 1, then the sum on line 2.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY`<br>`0` |
| One node | `1`<br>`5` | `5`<br>`5` |
| Several nodes | `3`<br>`2 -1 2` | `2 -1 2`<br>`3` |

### 788. Empty list

Is the given linked list empty?

- **Input** An integer array, possibly empty.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `1` |
| One node | `1`<br>`5` | `0` |
| Several nodes | `3`<br>`2 -1 2` | `0` |

### 789. Insert at the end

Insert $x$ at the end of the list.

- **Input** An integer array, possibly empty. The last line gives integer $x$.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $-10^6\le x\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty list | `0`<br>`7` | `7` |
| Repeated value | `1`<br>`5`<br>`5` | `5 5` |
| Mixed signs | `2`<br>`2 -3`<br>`0` | `2 -3 0` |

### 790. Insert after a node

Insert $x$ after node $k$.

- **Input** One integer array $A$. The last line gives integers $k,x$.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $1\le k\le n$. $-10^6\le x\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Only node | `1`<br>`5`<br>`1 0` | `5 0` |
| Last node | `2`<br>`1 2`<br>`2 9` | `1 2 9` |
| Repeated value | `3`<br>`1 2 2`<br>`2 -1` | `1 2 -1 2` |

### 791. Insert before a node

Insert $x$ before node $k$.

- **Input** One integer array $A$. The last line gives integers $k,x$.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$. $1\le k\le n$. $-10^6\le x\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Only node | `1`<br>`5`<br>`1 0` | `0 5` |
| Last node | `2`<br>`1 2`<br>`2 9` | `1 9 2` |
| Repeated value | `3`<br>`1 2 2`<br>`2 -1` | `1 -1 2 2` |

### 792. Remove the head

Remove the first node if the list is nonempty.

- **Input** An integer array, possibly empty.
- **Output** Print the removed value or `NONE`, then the remaining list or `EMPTY` on a new line.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `NONE`<br>`EMPTY` |
| One node | `1`<br>`5` | `5`<br>`EMPTY` |
| Several nodes | `3`<br>`2 -1 2` | `2`<br>`-1 2` |

### 793. Linked integers

Declare and populate a singly linked list of integers.

- **Input** An integer array, possibly empty.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| One node | `1`<br>`5` | `5` |
| Several nodes | `3`<br>`2 -1 2` | `2 -1 2` |

### 794. Linked decimals

Declare and populate a singly linked list of decimals.

- **Input** A decimal array, possibly empty.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** $0\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| One node | `1`<br>`1.5` | `1.5` |
| Mixed signs | `3`<br>`-1.5 0 2.2` | `-1.5 0 2.2` |

### 795. List of plane points

Build a singly linked list of plane points.

- **Input** Line 1 gives $n$. Each of the next $n$ lines has one value. Decimal coordinates $x,y$.
- **Output** Print each node on its own line in input order, or `EMPTY`.
- **Constraints** The count $n$ is between 0 and $10^4$ inclusive. Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| Origin | `1`<br>`0 0` | `0 0` |
| Mixed coordinates | `2`<br>`1.5 0`<br>`-2 -1` | `1.5 0`<br>`-2 -1` |

### 796. Student list

Store student records in a singly linked list.

- **Input** Count $n$ followed by $n$ separate records containing name, integer marks for math and literature. Include the supplied mean.
- **Output** Print one record per line in order, or `EMPTY`.
- **Constraints** The count $n$ is between 0 and $10^4$ inclusive. Name up to 30 characters, both marks in $[0,10]$. Supplied results are exact.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| One student | `1`<br>`An;0;0;0` | `An;0;0;0` |
| Two students | `2`<br>`Le Mai;8;9;8.5`<br>`Hoa;10;10;10` | `Le Mai;8;9;8.5`<br>`Hoa;10;10;10` |

### 797. Applicant list

Store applicant records in a singly linked list.

- **Input** Count $n$ followed by $n$ separate records containing ID, name, decimal math, physics and chemistry marks. Include the supplied total.
- **Output** Print one record per line in order, or `EMPTY`.
- **Constraints** The count $n$ is between 0 and $10^4$ inclusive. ID up to 5 characters, name up to 30, each mark in $[0,10]$. Supplied results are exact.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| One applicant | `1`<br>`A;An;0;0;0;0` | `A;An;0;0;0;0` |
| Two applicants | `2`<br>`T1;Mai Anh;7.5;8;9;24.5`<br>`X1234;Giang;10;10;10;30` | `T1;Mai Anh;7.5;8;9;24.5`<br>`X1234;Giang;10;10;10;30` |

### 798. Room list

Store room records in a singly linked list.

- **Input** Count $n$ followed by $n$ separate records containing room ID, name, decimal rate, integer bed count, occupancy flag.
- **Output** Print one record per line in order, or `EMPTY`.
- **Constraints** The count $n$ is between 0 and $10^4$ inclusive. ID up to 5 characters, name up to 30. Rate in $[0,10^9]$, 1 to 100 beds, flag 0 for free or 1 for occupied.

| Case | Input | Output |
|:---|:---|:---|
| Empty | `0` | `EMPTY` |
| One room | `1`<br>`R;A;0;1;0` | `R;A;0;1;0` |
| Two rooms | `2`<br>`A12;Twin;25.5;2;1`<br>`R1234;Hall;400;100;0` | `A12;Twin;25.5;2;1`<br>`R1234;Hall;400;100;0` |

### 799. Complex node

Create a single complex node with no successor.

- **Input** Decimals $a,b$ for $a+bi$.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** Each component lies in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0 0` | `0 0`<br>`NULL` |
| Imaginary | `0 -2` | `0 -2`<br>`NULL` |
| Mixed parts | `1.5 3` | `1.5 3`<br>`NULL` |

### 800. Integer node

Create a single integer node with no successor.

- **Input** One integer $n$.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** $-10^9\le n\le 10^9$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0` | `0`<br>`NULL` |
| Negative | `-1` | `-1`<br>`NULL` |
| Upper bound | `1000000000` | `1000000000`<br>`NULL` |

### 801. Decimal node

Create a single decimal node with no successor.

- **Input** One decimal $x$.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** Each value is in $[-10^6,10^6]$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0` | `0`<br>`NULL` |
| Negative decimal | `-1.25` | `-1.25`<br>`NULL` |
| Upper bound | `1000000` | `1000000`<br>`NULL` |

### 802. Point node

Create a single point node with no successor.

- **Input** Decimal coordinates $x,y$.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** Every coordinate is in $[-1000,1000]$.

| Case | Input | Output |
|:---|:---|:---|
| Origin | `0 0` | `0 0`<br>`NULL` |
| On an axis | `-2 0` | `-2 0`<br>`NULL` |
| Fractional coordinate | `1.5 -3` | `1.5 -3`<br>`NULL` |

### 803. Student node

Store one student record in a node without a successor.

- **Input** One record containing name, integer marks for math and literature. Include the supplied mean.
- **Output** Print the stored record and then `NULL` on a new line.
- **Constraints** Name up to 30 characters, both marks in $[0,10]$. Supplied results are exact.

| Case | Input | Output |
|:---|:---|:---|
| All zero | `An;0;0;0` | `An;0;0;0`<br>`NULL` |
| Half mark | `Le Mai;8;9;8.5` | `Le Mai;8;9;8.5`<br>`NULL` |
| Full marks | `Hoa;10;10;10` | `Hoa;10;10;10`<br>`NULL` |

### 804. Applicant node

Store one applicant record in a node without a successor.

- **Input** One record containing ID, name, decimal math, physics and chemistry marks. Include the supplied total.
- **Output** Print the stored record and then `NULL` on a new line.
- **Constraints** ID up to 5 characters, name up to 30, each mark in $[0,10]$. Supplied results are exact.

| Case | Input | Output |
|:---|:---|:---|
| All zero | `A;An;0;0;0;0` | `A;An;0;0;0;0`<br>`NULL` |
| Decimal mark | `T1;Mai Anh;7.5;8;9;24.5` | `T1;Mai Anh;7.5;8;9;24.5`<br>`NULL` |
| Full marks | `X1234;Giang;10;10;10;30` | `X1234;Giang;10;10;10;30`<br>`NULL` |

### 805. Room node

Store one room record in a node without a successor.

- **Input** One record containing room ID, name, decimal rate, integer bed count, occupancy flag.
- **Output** Print the stored record and then `NULL` on a new line.
- **Constraints** ID up to 5 characters, name up to 30. Rate in $[0,10^9]$, 1 to 100 beds, flag 0 for free or 1 for occupied.

| Case | Input | Output |
|:---|:---|:---|
| Free room | `R;A;0;1;0` | `R;A;0;1;0`<br>`NULL` |
| Occupied | `A12;Twin;25.5;2;1` | `A12;Twin;25.5;2;1`<br>`NULL` |
| Maximum beds | `R1234;Hall;400;100;0` | `R1234;Hall;400;100;0`<br>`NULL` |

### 806. Circle node

Create a single circle node with no successor.

- **Input** Decimals $x,y,r$ for center and radius.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** Every coordinate is in $[-1000,1000]$. Each radius satisfies $0\lt r\le 1000$.

| Case | Input | Output |
|:---|:---|:---|
| Unit circle | `0 0 1` | `0 0 1`<br>`NULL` |
| Shifted center | `-1 3 2` | `-1 3 2`<br>`NULL` |
| Small radius | `1.5 -2 0.5` | `1.5 -2 0.5`<br>`NULL` |

## Unit 13. String functions

**Strings.** The tasks use ASCII text. Preserve case, punctuation and spaces unless a change is requested. A line terminator is never part of the string. The text conversion exercises specify their own number formats.

[Contents](#contents) · [Conventions](#conventions)

### S01. STRLEN

Count every character, including spaces.

- **Input** One ASCII string on a single line.
- **Output** Print the count.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| Case | Input | Output |
|:---|:---|:---|
| One character | `a` | `1` |
| Space | `a b` | `3` |
| Punctuation | `Hello, 42!` | `10` |

### S02. STRCPY

Copy the source string without changing its contents.

- **Input** One ASCII string on a single line.
- **Output** Print the copy.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| Case | Input | Output |
|:---|:---|:---|
| One character | `a` | `a` |
| Space | `a b` | `a b` |
| Punctuation | `Hello, 42!` | `Hello, 42!` |

### S03. STRCMP

Compare the two strings lexicographically by ASCII code.

- **Input** Two ASCII strings on separate lines.
- **Output** Print −1, 0 or 1 for less than, equal or greater than.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| Case | Input | Output |
|:---|:---|:---|
| Different case | `Z`<br>`a` | `-1` |
| Equal | `cat`<br>`cat` | `0` |
| First string longer | `cats`<br>`cat` | `1` |

### S04. STRICMP

Compare lexicographically after ignoring letter case.

- **Input** Two ASCII strings on separate lines.
- **Output** Print −1, 0 or 1 for less than, equal or greater than.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| Case | Input | Output |
|:---|:---|:---|
| Case only | `Alpha`<br>`alpha` | `0` |
| Prefix | `a`<br>`AB` | `-1` |
| Greater first letter | `Z`<br>`b` | `1` |

### S05. STRCAT

Join the first string directly to the second.

- **Input** Two ASCII strings on separate lines.
- **Output** Print the combined string without a separator.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| Case | Input | Output |
|:---|:---|:---|
| One character each | `a`<br>`b` | `ab` |
| Embedded space | `Hello there`<br>`!` | `Hello there!` |
| Punctuation | `123`<br>`!` | `123!` |

### S06. STRLWR

Convert uppercase letters to lowercase. Preserve all other characters.

- **Input** One ASCII string on a single line.
- **Output** Print the converted string.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| Case | Input | Output |
|:---|:---|:---|
| All uppercase | `ABC` | `abc` |
| All lowercase | `abc` | `abc` |
| Mixed | `Go 2!` | `go 2!` |

### S07. STRUPR

Convert lowercase letters to uppercase. Preserve all other characters.

- **Input** One ASCII string on a single line.
- **Output** Print the converted string.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| Case | Input | Output |
|:---|:---|:---|
| All lowercase | `abc` | `ABC` |
| All uppercase | `ABC` | `ABC` |
| Mixed | `Go 2!` | `GO 2!` |

### S08. SUBSTR

Extract up to $k$ characters starting at position $p$. Stop at the end.

- **Input** One ASCII string on a single line. Line 2 gives integers $p,k$.
- **Output** Print that substring, or `EMPTY`.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces. $1\le p\le n+1$, $0\le k\le 1000$, where $n$ is the string length.

| Case | Input | Output |
|:---|:---|:---|
| Zero length | `abc`<br>`1 0` | `EMPTY` |
| Past the end | `abc`<br>`4 1` | `EMPTY` |
| Truncation | `abc`<br>`2 9` | `bc` |

### S09. STRSTR

Find the first exact occurrence of the second string inside the first.

- **Input** Two ASCII strings on separate lines.
- **Output** Print its starting position, or −1 if absent.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| Case | Input | Output |
|:---|:---|:---|
| Entire text | `aba`<br>`aba` | `1` |
| Overlapping | `banana`<br>`ana` | `2` |
| Pattern longer | `a`<br>`ab` | `-1` |

### S10. STRREV

Reverse every character of the string.

- **Input** One ASCII string on a single line.
- **Output** Print the reversed string.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| Case | Input | Output |
|:---|:---|:---|
| Single character | `q` | `q` |
| Palindrome | `aba` | `aba` |
| Space and digits | `ab 12` | `21 ba` |

### S11. ATOI

Interpret a signed base-ten digit string as an integer.

- **Input** One ASCII string on a single line.
- **Output** Print the integer with no leading zeros or plus sign.
- **Constraints** Optional leading sign followed by 1 to 18 digits.

| Case | Input | Output |
|:---|:---|:---|
| Negative zero | `-000` | `0` |
| Leading zeros | `+0042` | `42` |
| Negative | `-19` | `-19` |

### S12. ATOF

Interpret the given text as a decimal number.

- **Input** One ASCII string on a single line.
- **Output** Print the normalized value.
- **Constraints** Optional sign, 1 to 6 integer digits, optionally a point followed by 1 to 6 digits. No exponent.

| Case | Input | Output |
|:---|:---|:---|
| Signed zero | `-0.000` | `0` |
| Padded decimal | `+003.2500` | `3.25` |
| Small negative | `-0.000001` | `-0.000001` |

### S13. ITOA

Convert the integer to its decimal string.

- **Input** One integer $n$.
- **Output** Print the signed digits. Omit the sign for nonnegative numbers.
- **Constraints** $-2^{31}\le n\le 2^{31}-1$.

| Case | Input | Output |
|:---|:---|:---|
| Zero | `0` | `0` |
| Lower bound | `-2147483648` | `-2147483648` |
| Positive | `12345` | `12345` |

## Unit 14. Text files and data processing

**Files.** Read the file contents from standard input and write the result to standard output. An empty input represents a file containing zero characters. Use line feeds between lines. A final line terminator is optional. Treat blank lines inside the file as part of its content. Records follow the Unit 09 field format.

[Contents](#contents) · [Conventions](#conventions)

### F01. Display a file

Read a text file and display it unchanged.

- **Input** The entire input is the file content.
- **Output** Print its contents. Print `EMPTY` for an empty file.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| Case | Input | Output |
|:---|:---|:---|
| Empty | *no input* | `EMPTY` |
| Single line | `Red Fox` | `Red Fox` |
| Two lines | `Ab 3`<br>`xY!` | `Ab 3`<br>`xY!` |

### F02. Copy a file

Copy the entire source into an initially empty destination.

- **Input** The entire input is the file content.
- **Output** Print the destination contents. Print `EMPTY` for an empty file.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| Case | Input | Output |
|:---|:---|:---|
| Empty | *no input* | `EMPTY` |
| Single line | `Red Fox` | `Red Fox` |
| Two lines | `Ab 3`<br>`xY!` | `Ab 3`<br>`xY!` |

### F03. Uppercase a file

Replace every lowercase English letter in a file by its uppercase form.

- **Input** The entire input is the file content.
- **Output** Print the updated content. Print `EMPTY` for an empty file.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| Case | Input | Output |
|:---|:---|:---|
| Empty | *no input* | `EMPTY` |
| Single line | `Red Fox` | `RED FOX` |
| Two lines | `Ab 3`<br>`xY!` | `AB 3`<br>`XY!` |

### F04. Display uppercase

Display all letters in uppercase while keeping the input unchanged.

- **Input** The entire input is the file content.
- **Output** Print the converted content. Print `EMPTY` for an empty file.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| Case | Input | Output |
|:---|:---|:---|
| Empty | *no input* | `EMPTY` |
| Single line | `Red Fox` | `RED FOX` |
| Two lines | `Ab 3`<br>`xY!` | `AB 3`<br>`XY!` |

### F05. File status

Classify an input file as missing, empty or containing data.

- **Input** Line 1 contains `MISSING` or `PRESENT`. Only `PRESENT` may be followed by file contents.
- **Output** Print `MISSING`, `EMPTY` or `DATA`.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line. The limit excludes the status line.

| Case | Input | Output |
|:---|:---|:---|
| Missing | `MISSING` | `MISSING` |
| Empty | `PRESENT` | `EMPTY` |
| Nonempty | `PRESENT`<br>`0` | `DATA` |

### F06. Read an array

Read an integer array stored in a file.

- **Input** A file containing an integer array, possibly empty.
- **Output** Print its entries in order, or `EMPTY`.
- **Constraints** $0\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Empty array | `0` | `EMPTY` |
| One entry | `1`<br>`5` | `5` |
| Mixed signs | `3`<br>`2 -1 2` | `2 -1 2` |

### F07. Letter count

Count English letters, ignoring digits, punctuation and whitespace.

- **Input** The entire input is the file content.
- **Output** Print the count.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| Case | Input | Output |
|:---|:---|:---|
| Empty | *no input* | `0` |
| No letters | `123!` | `0` |
| Two lines | `Ab1`<br>`x Y` | `4` |

### F08. Line count

Count all lines, including internal blank lines. An empty file has zero lines.

- **Input** The entire input is the file content.
- **Output** Print the count.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| Case | Input | Output |
|:---|:---|:---|
| Empty | *no input* | `0` |
| One line | `Hello` | `1` |
| Blank middle line | `A`<br>*blank line*<br>`B` | `3` |

### F09. Word count

Count words in the file. A word is a maximal run of English letters.

- **Input** The entire input is the file content.
- **Output** Print the count.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| Case | Input | Output |
|:---|:---|:---|
| Empty | *no input* | `0` |
| No words | `3,7!` | `0` |
| Hyphen and newline | `go-go`<br>`Stop!` | `3` |

### F10. Word frequency

Count each word without regard to case. A word is a maximal run of English letters.

- **Input** The entire input is the file content.
- **Output** Print lowercase words in alphabetical order, one word and count per line, or `EMPTY`.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| Case | Input | Output |
|:---|:---|:---|
| Empty | *no input* | `EMPTY` |
| Mixed case | `Cat, cat!` | `cat 2` |
| Repeated word | `Zoo`<br>`A-a` | `a 2`<br>`zoo 1` |

### F11. Extract primes

Copy only prime entries to the output in their original order.

- **Input** A file containing one integer array.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| No primes | `3`<br>`1 0 -2` | `EMPTY` |
| One prime | `1`<br>`2` | `2` |
| Repeated prime | `6`<br>`4 3 2 3 11 9` | `3 2 3 11` |

### F12. Closest pair in a file

Find two entries from different positions with the smallest absolute difference.

- **Input** A file containing one integer array.
- **Output** Print the lexicographically smallest sorted value pair, or `NONE`.
- **Constraints** $1\le n\le 10^5$, $-10^6\le a_i\le 10^6$.

| Case | Input | Output |
|:---|:---|:---|
| Too short | `1`<br>`7` | `NONE` |
| Duplicate | `3`<br>`3 3 1` | `3 3` |
| Tied distances | `4`<br>`1 3 5 7` | `1 3` |

### F13. Search file lines

Find the first line containing the pattern as a case-sensitive substring.

- **Input** A pattern on line 1, then the file text starting on line 2.
- **Output** Print the file line number and starting column, or `NONE`. Count both from 1.
- **Constraints** Pattern length 1 to 100. 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| Case | Input | Output |
|:---|:---|:---|
| Case mismatch | `ab`<br>`AB` | `NONE` |
| First occurrence | `ana`<br>`banana` | `1 2` |
| Blank first line | `x`<br>*blank line*<br>`x x` | `2 1` |

### F14. Smallest positive

Find the smallest strictly positive entry.

- **Input** A file containing one decimal array.
- **Output** Print the value, or `NONE`.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| All negative | `1`<br>`-3` | `NONE` |
| Repeated maximum | `4`<br>`-1 0 1.5 1.5` | `1.5` |
| Decimal entries | `3`<br>`0.1 0.2 -0.3` | `0.1` |

### F15. Maximum in a file

Find the greatest entry.

- **Input** A file containing one decimal array.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| All negative | `1`<br>`-3` | `-3` |
| Repeated maximum | `4`<br>`-1 0 1.5 1.5` | `1.5` |
| Decimal entries | `3`<br>`0.1 0.2 -0.3` | `0.2` |

### F16. Decimal total

Sum all values in the file.

- **Input** A file containing one decimal array.
- **Output** Print the value.
- **Constraints** $1\le n\le 10^5$, $-10^4\le a_i\le 10^4$.

| Case | Input | Output |
|:---|:---|:---|
| All negative | `1`<br>`-3` | `-3` |
| Repeated maximum | `4`<br>`-1 0 1.5 1.5` | `2` |
| Decimal entries | `3`<br>`0.1 0.2 -0.3` | `0` |

### F17. Write the first primes

Write the first $n$ primes to a file.

- **Input** One integer $n$.
- **Output** Print the resulting file in ascending order, or `EMPTY`.
- **Constraints** $0\le n\le 10000$.

| Case | Input | Output |
|:---|:---|:---|
| None requested | `0` | `EMPTY` |
| First prime | `1` | `2` |
| Several primes | `7` | `2 3 5 7 11 13 17` |

### F18. Student file

Read the student list and append each student’s average mark.

- **Input** Line 1 gives $n$. Each of the next $n$ records contains a name, integer math mark and integer literature mark.
- **Output** Print each input record followed by the average as a fourth field. Preserve order. Use `EMPTY` if there are no students.
- **Constraints** $0\le n\le 10^4$, names up to 30 characters, marks from 0 to 10.

| Case | Input | Output |
|:---|:---|:---|
| No students | `0` | `EMPTY` |
| One student | `1`<br>`An;0;0` | `An;0;0;0` |
| Several students | `2`<br>`Bao;8;9`<br>`Minh Anh;10;10` | `Bao;8;9;8.5`<br>`Minh Anh;10;10;10` |
