# Programming exercises

**752 exercises · 14 units · 10,266 test cases · 10–26 cases per exercise**

Each table row is one independent run. The **first three rows** highlight key cases. The other rows cover additional boundaries, ties, signs and input shapes. Line breaks inside a cell are part of the input or output. *No input* means an empty file. *Blank line* means an empty line within the file. Long results open under **Full output**.

Use the contents to jump to a unit or search for an number such as `042` in the exercise headings. The original numbering has gaps and repeated topics. The 45 lettered exercises cover dates (D), references (P), lists (L), strings (S) and files (F).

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

Each input satisfies its constraints. A rule stated in an exercise takes priority over these conventions.

- **Numbers.** Use ordinary base-ten notation. Integers have no leading zeros except 0. Decimal inputs may be integers or have one or two digits after a decimal point. No exponent notation is used. Use the stated format for text, time and digit-string inputs. Digit questions ignore a minus sign. Zero has one digit. In a series or polynomial, a term of degree zero is constant even at zero.
- **Results.** Print exact results for integer-valued tasks. For real results, absolute or relative error up to 10⁻⁶ is accepted. Examples use at most six decimal places and omit trailing zeros. Print a minus sign as `-`. Print uppercase output labels exactly as written.
- **Lines.** Separate numeric fields with one space. Print lists on one line unless specified otherwise. An empty list is `EMPTY`. An empty sum is 0 and an empty product is 1. A mean or an extremum of an empty collection is `NONE` unless another result is specified.
- **Order.** Positions start at 1. Take the earliest tied position unless all ties or a different rule are requested. Increasing or decreasing means strict when testing a property. Sorting preserves duplicates. Zero is even and is neither positive nor negative. Lexicographic order compares the first unequal entries, placing a shorter matching prefix first.
- **Number properties.** A prime is an integer greater than 1 with exactly two positive divisors. A perfect number is a positive integer equal to the sum of its positive divisors smaller than itself. A perfect square is an integer of the form k², including 0. Powers of a fixed base include exponent 0. A palindrome reads the same forward and backward.
- **Notation.** An interval [a, b] includes both endpoints. A round bracket excludes that endpoint. The symbol ∣x∣ denotes absolute value. In a sum, both index limits are included. The factorial n! is the product of the positive integers through n, with 0! = 1. A bound such as −10⁶ ≤ a, b ≤ 10⁶ applies separately to a and b.
- **Neighbors.** Use the immediately adjacent positions in an array and up to eight surrounding cells in a matrix, including diagonals. A strict local maximum or minimum needs at least one neighbor and must be greater or less than every existing neighbor. A condition on all adjacent pairs holds if there are no pairs.

This edition specifies input limits, ties and reporting conventions where the source was silent. Fixed prompts in 087, 088, 091, 094, 109 and 110 accept parameters. Exercises 765 and 766 give concrete array tasks for topic-only entries. Exercises 715 and 716 also accept optional fields to allow more than eight distinct inputs. Unit 11 uses Python equivalents for C pointers.

## Unit 01. Sums, products and number properties

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [001](#001-first-integers) · [021](#021-divisor-sum) · [042](#042-strict-sum-limit) · [064](#064-linear-equation).

### 001. First integers

Find the sum of the first n positive integers.

```math
S_n = \sum_{k=1}^{n}k
```

- **Input** One integer n.
- **Output** Print the sum as an exact integer.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `3` |
| **Largest allowed index** | `100000` | `5000050000` |
| The last index is 3 (odd) | `3` | `6` |
| The last index is 4 (even) | `4` | `10` |
| The last index is 5 (odd) | `5` | `15` |
| The last index is 7 (odd) | `7` | `28` |
| The last index is 10 (even) | `10` | `55` |
| The last index is 12 (even) | `12` | `78` |
| The total has 3 decimal digits | `20` | `210` |
| The total has 3 decimal digits | `31` | `496` |
| The total has 4 decimal digits | `50` | `1275` |

### 002. Squares

Find the sum of the first n squares.

```math
S_n = \sum_{k=1}^{n}k^2
```

- **Input** One integer n.
- **Output** Print the sum as an exact integer.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `5` |
| **Largest allowed index** | `100000` | `333338333350000` |
| The last index is 3 (odd) | `3` | `14` |
| The last index is 4 (even) | `4` | `30` |
| The last index is 5 (odd) | `5` | `55` |
| The last index is 7 (odd) | `7` | `140` |
| The last index is 10 (even) | `10` | `385` |
| The last index is 12 (even) | `12` | `650` |
| The total has 4 decimal digits | `20` | `2870` |
| The total has 5 decimal digits | `31` | `10416` |
| The total has 5 decimal digits | `50` | `42925` |

### 003. Harmonic sum

Find the sum of the first n reciprocals.

```math
S_n = \sum_{k=1}^{n}\frac{1}{k}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `1.5` |
| **Fractional sum with 10 terms** | `10` | `2.928968` |
| Fractional sum with 3 terms | `3` | `1.833333` |
| Fractional sum with 4 terms | `4` | `2.083333` |
| Fractional sum with 5 terms | `5` | `2.283333` |
| Fractional sum with 7 terms | `7` | `2.592857` |
| Fractional sum with 12 terms | `12` | `3.103211` |
| Fractional sum with 20 terms | `20` | `3.59774` |
| Fractional sum with 31 terms | `31` | `4.027245` |
| Fractional sum with 50 terms | `50` | `4.499205` |
| Largest allowed index | `100000` | `12.090146` |

### 004. Even denominators

Find the sum of the reciprocals of the first n positive even numbers.

```math
S_n = \sum_{k=1}^{n}\frac{1}{2k}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `0.5` |
| **Two terms with indices 1 and 2** | `2` | `0.75` |
| **Fractional sum with 10 terms** | `10` | `1.464484` |
| Fractional sum with 3 terms | `3` | `0.916667` |
| Fractional sum with 4 terms | `4` | `1.041667` |
| Fractional sum with 5 terms | `5` | `1.141667` |
| Fractional sum with 7 terms | `7` | `1.296429` |
| Fractional sum with 12 terms | `12` | `1.551605` |
| Fractional sum with 20 terms | `20` | `1.79887` |
| Fractional sum with 31 terms | `31` | `2.013623` |
| Fractional sum with 50 terms | `50` | `2.249603` |
| Largest allowed index | `100000` | `6.045073` |

### 005. Odd denominators

Find the sum of the reciprocals of the first n + 1 positive odd numbers.

```math
S_n = \sum_{k=0}^{n}\frac{1}{2k+1}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 0** | `0` | `1` |
| **Two terms with indices 0 and 1** | `1` | `1.333333` |
| **Fractional sum with 11 terms** | `10` | `2.180875` |
| Indices 0 through 2 give 3 terms | `2` | `1.533333` |
| Fractional sum with 4 terms | `3` | `1.67619` |
| Fractional sum with 5 terms | `4` | `1.787302` |
| Fractional sum with 6 terms | `5` | `1.878211` |
| Fractional sum with 8 terms | `7` | `2.0218` |
| Fractional sum with 13 terms | `12` | `2.264353` |
| Fractional sum with 21 terms | `20` | `2.504063` |
| Fractional sum with 32 terms | `31` | `2.714643` |
| Fractional sum with 51 terms | `50` | `2.947676` |
| Largest allowed index | `100000` | `6.738223` |

### 006. Consecutive factors

Find the sum of the reciprocals of consecutive products.

```math
S_n = \sum_{k=1}^{n}\frac{1}{k(k+1)}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `0.5` |
| **Two terms with indices 1 and 2** | `2` | `0.666667` |
| **Fractional sum with 10 terms** | `10` | `0.909091` |
| Fractional sum with 3 terms | `3` | `0.75` |
| Fractional sum with 4 terms | `4` | `0.8` |
| Fractional sum with 5 terms | `5` | `0.833333` |
| Fractional sum with 7 terms | `7` | `0.875` |
| Fractional sum with 12 terms | `12` | `0.923077` |
| Fractional sum with 20 terms | `20` | `0.952381` |
| Fractional sum with 31 terms | `31` | `0.96875` |
| Fractional sum with 50 terms | `50` | `0.980392` |
| Largest allowed index | `100000` | `0.99999` |

### 007. Consecutive ratios

Find the sum of the ratios of consecutive integers.

```math
S_n = \sum_{k=1}^{n}\frac{k}{k+1}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `0.5` |
| **Two terms with indices 1 and 2** | `2` | `1.166667` |
| **Fractional sum with 10 terms** | `10` | `7.980123` |
| Fractional sum with 3 terms | `3` | `1.916667` |
| Fractional sum with 4 terms | `4` | `2.716667` |
| Fractional sum with 5 terms | `5` | `3.55` |
| Fractional sum with 7 terms | `7` | `5.282143` |
| Fractional sum with 12 terms | `12` | `9.819866` |
| Fractional sum with 20 terms | `20` | `17.354641` |
| Fractional sum with 31 terms | `31` | `27.941505` |
| Fractional sum with 50 terms | `50` | `46.481187` |
| Largest allowed index | `100000` | `99988.909844` |

### 008. Odd over even

Find the sum of the first n + 1 odd-to-even ratios.

```math
S_n = \sum_{k=0}^{n}\frac{2k+1}{2k+2}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 0** | `0` | `0.5` |
| **Two terms with indices 0 and 1** | `1` | `1.25` |
| **Fractional sum with 11 terms** | `10` | `9.490061` |
| Indices 0 through 2 give 3 terms | `2` | `2.083333` |
| Fractional sum with 4 terms | `3` | `2.958333` |
| Fractional sum with 5 terms | `4` | `3.858333` |
| Fractional sum with 6 terms | `5` | `4.775` |
| Fractional sum with 8 terms | `7` | `6.641071` |
| Fractional sum with 13 terms | `12` | `11.409933` |
| Fractional sum with 21 terms | `20` | `19.177321` |
| Fractional sum with 32 terms | `31` | `29.970752` |
| Fractional sum with 51 terms | `50` | `48.740593` |
| Largest allowed index | `100000` | `99994.954922` |

### 009. Factorial

Compute n! = 1 · 2 · … · n with 0! = 1.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 0 ≤ n ≤ 500.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty product** | `0` | `1` |
| **One factor** | `1` | `1` |
| **Large result** | `21` | `51090942171709440000` |
| 2! has 1 decimal digit | `2` | `2` |
| 3! has 1 decimal digit | `3` | `6` |
| 4! has 2 decimal digits | `4` | `24` |
| The last factor is 5 | `5` | `120` |
| 7! has 4 decimal digits | `7` | `5040` |
| 10! has 7 decimal digits | `10` | `3628800` |
| 12! has 9 decimal digits | `12` | `479001600` |
| 20! has 19 decimal digits | `20` | `2432902008176640000` |
| 31! has 34 decimal digits | `31` | `8222838654177922817725562880000000` |
| 50! has 65 decimal digits | `50` | `30414093201713378043612608166064768844377641568960512000000000000` |
| 500! has 1135 decimal digits | `500` | [Full output](#output-009-sample-14) |

#### Output 009 sample 14

<details>
<summary>Show 1135 characters</summary>

```text
1220136825991110068701238785423046926253574342803192842192413588385845373153881997605496447502203281863013616477148203584163378722078177200480785205159329285477907571939330603772960859086270429174547882424912726344305670173270769461062802310452644218878789465754777149863494367781037644274033827365397471386477878495438489595537537990423241061271326984327745715546309977202781014561081188373709531016356324432987029563896628911658974769572087926928871281780070265174507768410719624390394322536422605234945850129918571501248706961568141625359056693423813008856249246891564126775654481886506593847951775360894005745238940335798476363944905313062323749066445048824665075946735862074637925184200459369692981022263971952597190945217823331756934581508552332820762820023402626907898342451712006207714640979456116127629145951237229913340169552363850942885592018727433795173014586357570828355780158735432768888680120399882384702151467605445407663535984174430480128938313896881639487469658817504506926365338175055478128640000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
```

</details>

### 010. Integer power

Evaluate xⁿ.

- **Input** Two integers x, n.
- **Output** Print one integer.
- **Constraints** −100 ≤ x ≤ 100, 0 ≤ n ≤ 500, (x, n) ≠ (0, 0).

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The exponent is zero** | `-5 0` | `1` |
| **The base is zero** | `0 7` | `0` |
| **Odd exponent** | `-3 5` | `-243` |
| Zero raised to positive powers | `0 2` | `0` |
| Unit base and index | `1 1` | `1` |
| Even index with unit base | `1 4` | `1` |
| Two as base and index | `2 2` | `4` |
| Odd index | `3 3` | `27` |
| Minimum index | `2 0` | `1` |
| Larger base | `5 2` | `25` |
| The last index is 5 | `2 5` | `32` |
| Six as endpoint | `3 6` | `729` |
| Largest allowed index | `1 500` | `1` |
| Negative unit, odd index | `-1 3` | `-1` |
| Negative unit, even index | `-1 4` | `1` |
| Negative endpoint | `-5 3` | `-125` |
| Negative base, even index | `-2 2` | `4` |
| Minimum base, odd power | `-100 3` | `-1000000` |
| Minimum base, even power | `-100 2` | `10000` |
| Maximum base, zero power | `100 0` | `1` |
| Negative unit at high odd power | `-1 499` | `-1` |

### 011. Sum of factorials

Find the sum of the first n positive factorials.

```math
S_n = \sum_{k=1}^{n}k!
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `3` |
| **The last term is 20!** | `20` | `2561327494111820313` |
| The last term is 3! | `3` | `9` |
| The last term is 4! | `4` | `33` |
| The last term is 5! | `5` | `153` |
| The last term is 7! | `7` | `5913` |
| The last term is 10! | `10` | `4037913` |
| The last term is 12! | `12` | `522956313` |
| The last term is 31! | `31` | `8497249472648064951935266660940313` |
| The last term is 50! | `50` | `31035053229546199656252032972759319953190362094566672920420940313` |
| Largest allowed index | `60` | `8462062043468059715276872005310364902965828848477685901450258075155728920420940313` |

### 012. Powers of x

Find the sum of powers from x to xⁿ.

```math
S_n(x) = \sum_{k=1}^{n}x^k
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `10` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `4` |
| Two terms with indices 1 and 2 | `2 2` | `6` |
| Base 3 with 3 terms in the sum | `3 3` | `39` |
| Two terms with indices 1 and 2 | `5 2` | `30` |
| Base 2 with 5 terms in the sum | `2 5` | `62` |
| Base 3 with 6 terms in the sum | `3 6` | `1092` |
| Largest index with x = 1 | `1 60` | `60` |
| Negative base with odd last index 3 | `-1 3` | `-1` |
| Negative base with even last index 4 | `-1 4` | `0` |
| Negative base with odd last index 3 | `-5 3` | `-105` |
| Negative base with even last index 2 | `-2 2` | `2` |
| Largest index with x = 5 | `5 60` | `1084202172485504434007452800869941711425780` |
| Largest index with x = −5 | `-5 60` | `722801448323669622671635200579961140950520` |

### 013. Even powers

Find the sum of the first n positive even powers of x.

```math
S_n(x) = \sum_{k=1}^{n}x^{2k}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `4` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `340` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `4` |
| Two terms with indices 1 and 2 | `2 2` | `20` |
| Base 3 with 3 terms in the sum | `3 3` | `819` |
| Two terms with indices 1 and 2 | `5 2` | `650` |
| Base 2 with 5 terms in the sum | `2 5` | `1364` |
| Base 3 with 6 terms in the sum | `3 6` | `597870` |
| Largest index with x = 1 | `1 60` | `60` |
| Negative base with odd last index 3 | `-1 3` | `3` |
| Negative base with even last index 4 | `-1 4` | `4` |
| Negative base with odd last index 3 | `-5 3` | `16275` |
| Negative base with even last index 2 | `-2 2` | `20` |
| Largest index with x = 5 | `5 60` | `783662900548191671979157691481497118545777037848058347672501137518944839636484781900` |
| Largest index with x = −5 | `-5 60` | `783662900548191671979157691481497118545777037848058347672501137518944839636484781900` |

### 014. Odd powers

Find the sum of the first n + 1 odd powers of x.

```math
S_n(x) = \sum_{k=0}^{n}x^{2k+1}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 0 is in the sum** | `2 0` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `-682` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Two terms with indices 0 and 1 | `1 1` | `2` |
| Base 1 with 5 terms in the sum | `1 4` | `5` |
| Base 2 with 3 terms in the sum | `2 2` | `42` |
| Base 3 with 4 terms in the sum | `3 3` | `2460` |
| Base 5 with 3 terms in the sum | `5 2` | `3255` |
| Base 2 with 6 terms in the sum | `2 5` | `2730` |
| Base 3 with 7 terms in the sum | `3 6` | `1793613` |
| Largest index with x = 1 | `1 60` | `61` |
| Negative base with odd last index 3 | `-1 3` | `-4` |
| Negative base with even last index 4 | `-1 4` | `-5` |
| Negative base with odd last index 3 | `-5 3` | `-81380` |
| Negative base with even last index 2 | `-2 2` | `-42` |
| Largest index with x = 5 | `5 60` | `3918314502740958359895788457407485592728885189240291738362505687594724198182423909505` |
| Largest index with x = −5 | `-5 60` | `-3918314502740958359895788457407485592728885189240291738362505687594724198182423909505` |

### 015. Reciprocal triangular numbers

Find the sum of the reciprocals of the first n triangular numbers.

```math
S_n = \sum_{k=1}^{n}\frac{1}{1+2+\cdots+k}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `1.333333` |
| **Fractional sum with 10 terms** | `10` | `1.818182` |
| Fractional sum with 3 terms | `3` | `1.5` |
| Fractional sum with 4 terms | `4` | `1.6` |
| Fractional sum with 5 terms | `5` | `1.666667` |
| Fractional sum with 7 terms | `7` | `1.75` |
| Fractional sum with 12 terms | `12` | `1.846154` |
| Fractional sum with 20 terms | `20` | `1.904762` |
| Fractional sum with 31 terms | `31` | `1.9375` |
| Fractional sum with 50 terms | `50` | `1.960784` |
| Largest allowed index | `100000` | `1.99998` |

### 016. Weighted powers

Find the sum of powers of x divided by the corresponding triangular numbers.

```math
S_n(x) = \sum_{k=1}^{n}\frac{x^k}{1+2+\cdots+k}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `-0.4` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `1.6` |
| Two terms with indices 1 and 2 | `2 2` | `3.333333` |
| Base 3 with 3 terms in the sum | `3 3` | `10.5` |
| Two terms with indices 1 and 2 | `5 2` | `13.333333` |
| Base 2 with 5 terms in the sum | `2 5` | `8.4` |
| Base 3 with 6 terms in the sum | `3 6` | `69.514286` |
| Largest index with x = 1 | `1 60` | `1.967213` |
| Negative base with odd last index 3 | `-1 3` | `-0.833333` |
| Negative base with even last index 4 | `-1 4` | `-0.733333` |
| Negative base with odd last index 3 | `-5 3` | `-17.5` |
| Negative base with even last index 2 | `-2 2` | `-0.666667` |
| Largest index with x = 5 | `5 60` | `597547142673165017994166470905572622336` |
| Largest index with x = −5 | `-5 60` | `392760995768514805603252060994792325120` |

### 017. Factorial denominators

Find the sum of powers of x divided by the corresponding factorials.

```math
S_n(x) = \sum_{k=1}^{n}\frac{x^k}{k!}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `-0.666667` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `1.708333` |
| Two terms with indices 1 and 2 | `2 2` | `4` |
| Base 3 with 3 terms in the sum | `3 3` | `12` |
| Two terms with indices 1 and 2 | `5 2` | `17.5` |
| Base 2 with 5 terms in the sum | `2 5` | `6.266667` |
| Base 3 with 6 terms in the sum | `3 6` | `18.4125` |
| Largest index with x = 1 | `1 60` | `1.718282` |
| Negative base with odd last index 3 | `-1 3` | `-0.666667` |
| Negative base with even last index 4 | `-1 4` | `-0.625` |
| Negative base with odd last index 3 | `-5 3` | `-13.333333` |
| Negative base with even last index 2 | `-2 2` | `0` |
| Largest index with x = 5 | `5 60` | `147.413159` |
| Largest index with x = −5 | `-5 60` | `-0.993262` |

### 018. Even factorial denominators

Find the sum of even powers through degree 2n, including the constant term.

```math
S_n(x) = \sum_{k=0}^{n}\frac{x^{2k}}{(2k)!}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 0 is in the sum** | `2 0` | `1` |
| **Zero base with a nonzero constant term** | `0 3` | `1` |
| **Negative base with even last index 4** | `-2 4` | `3.761905` |
| Zero base with a nonzero constant term | `0 2` | `1` |
| Two terms with indices 0 and 1 | `1 1` | `1.5` |
| Base 1 with 5 terms in the sum | `1 4` | `1.54308` |
| Base 2 with 3 terms in the sum | `2 2` | `3.666667` |
| Base 3 with 4 terms in the sum | `3 3` | `9.8875` |
| Base 5 with 3 terms in the sum | `5 2` | `39.541667` |
| Base 2 with 6 terms in the sum | `2 5` | `3.762187` |
| Base 3 with 7 terms in the sum | `3 6` | `10.067605` |
| Largest index with x = 1 | `1 60` | `1.543081` |
| Negative base with odd last index 3 | `-1 3` | `1.543056` |
| Negative base with even last index 4 | `-1 4` | `1.54308` |
| Negative base with odd last index 3 | `-5 3` | `61.243056` |
| Negative base with even last index 2 | `-2 2` | `3.666667` |
| Largest index with x = 5 | `5 60` | `74.209949` |
| Largest index with x = −5 | `-5 60` | `74.209949` |

### 019. Odd factorial denominators

Find one plus the sum of the odd-power terms through degree 2n + 1.

```math
S_n(x) = 1 + \sum_{k=0}^{n}\frac{x^{2k+1}}{(2k+1)!}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 0 is in the sum** | `2 0` | `3` |
| **Zero base with a nonzero constant term** | `0 3` | `1` |
| **Negative base with even last index 4** | `-2 4` | `-2.626808` |
| Zero base with a nonzero constant term | `0 2` | `1` |
| Two terms with indices 0 and 1 | `1 1` | `2.166667` |
| Base 1 with 5 terms in the sum | `1 4` | `2.175201` |
| Base 2 with 3 terms in the sum | `2 2` | `4.6` |
| Base 3 with 4 terms in the sum | `3 3` | `10.958929` |
| Base 5 with 3 terms in the sum | `5 2` | `52.875` |
| Base 2 with 6 terms in the sum | `2 5` | `4.626859` |
| Base 3 with 7 terms in the sum | `3 6` | `11.017864` |
| Largest index with x = 1 | `1 60` | `2.175201` |
| Negative base with odd last index 3 | `-1 3` | `-0.175198` |
| Negative base with even last index 4 | `-1 4` | `-0.175201` |
| Negative base with odd last index 3 | `-5 3` | `-66.375992` |
| Negative base with even last index 2 | `-2 2` | `-2.6` |
| Largest index with x = 5 | `5 60` | `75.203211` |
| Largest index with x = −5 | `-5 60` | `-73.203211` |

### 020. Positive divisors

List the positive divisors of n.

- **Input** One integer n.
- **Output** Print the divisors in increasing order.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `1` |
| **The only positive divisors are 1 and the number itself** | `13` | `1 13` |
| **A perfect square has a repeated factor** | `36` | `1 2 3 4 6 9 12 18 36` |
| 2 is the smallest prime | `2` | `1 2` |
| Odd prime | `3` | `1 3` |
| First nontrivial square | `4` | `1 2 4` |
| Small perfect number | `6` | `1 2 3 6` |
| Several factor pairs | `12` | `1 2 3 4 6 12` |
| No odd divisor other than 1 | `16` | `1 2 4 8 16` |
| Odd square | `25` | `1 5 25` |
| Power of three | `27` | `1 3 9 27` |
| Even perfect number | `28` | `1 2 4 7 14 28` |
| Prime above 30 | `31` | `1 31` |
| Prime squared | `49` | `1 7 49` |
| Repeated factors | `64` | `1 2 4 8 16 32 64` |
| An odd prime raised to a power | `81` | `1 3 9 27 81` |
| Composite ending in zeros | `100` | `1 2 4 5 10 20 25 50 100` |
| Largest permitted input, a square | `1000000` | `1 2 4 5 8 10 16 20 25 32 40 50 64 80 100 125 160 200 250 320 400 500 625 800 1000 1250 1600 2000 2500 3125 4000 5000 6250 8000 10000 12500 15625 20000 25000 31250 40000 50000 62500 100000 125000 200000 250000 500000 1000000` |

### 021. Divisor sum

Add all positive divisors of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `1` |
| **The only positive divisors are 1 and the number itself** | `13` | `14` |
| **A perfect square has a repeated factor** | `36` | `91` |
| 2 is the smallest prime | `2` | `3` |
| Odd prime | `3` | `4` |
| First nontrivial square | `4` | `7` |
| Small perfect number | `6` | `12` |
| Several factor pairs | `12` | `28` |
| No odd divisor other than 1 | `16` | `31` |
| Odd square | `25` | `31` |
| Power of three | `27` | `40` |
| Even perfect number | `28` | `56` |
| Prime above 30 | `31` | `32` |
| Prime squared | `49` | `57` |
| Repeated factors | `64` | `127` |
| An odd prime raised to a power | `81` | `121` |
| Composite ending in zeros | `100` | `217` |
| Largest permitted input, a square | `1000000` | `2480437` |

### 022. Divisor product

Multiply the positive divisors of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `1` |
| **The only positive divisors are 1 and the number itself** | `13` | `13` |
| **A perfect square has a repeated factor** | `36` | `10077696` |
| 2 is the smallest prime | `2` | `2` |
| Odd prime | `3` | `3` |
| First nontrivial square | `4` | `8` |
| Small perfect number | `6` | `36` |
| Several factor pairs | `12` | `1728` |
| No odd divisor other than 1 | `16` | `1024` |
| Odd square | `25` | `125` |
| Power of three | `27` | `729` |
| Even perfect number | `28` | `21952` |
| Prime above 30 | `31` | `31` |
| Prime squared | `49` | `343` |
| Repeated factors | `64` | `2097152` |
| An odd prime raised to a power | `81` | `59049` |
| Composite ending in zeros | `100` | `1000000000` |
| Largest permitted input, a square | `1000000` | `1000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000` |

### 023. Divisor count

Count the positive divisors of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `1` |
| **The only positive divisors are 1 and the number itself** | `13` | `2` |
| **A perfect square has a repeated factor** | `36` | `9` |
| 2 is the smallest prime | `2` | `2` |
| Odd prime | `3` | `2` |
| First nontrivial square | `4` | `3` |
| Small perfect number | `6` | `4` |
| Several factor pairs | `12` | `6` |
| No odd divisor other than 1 | `16` | `5` |
| Odd square | `25` | `3` |
| Power of three | `27` | `4` |
| Even perfect number | `28` | `6` |
| Prime above 30 | `31` | `2` |
| Prime squared | `49` | `3` |
| Repeated factors | `64` | `7` |
| An odd prime raised to a power | `81` | `5` |
| Composite ending in zeros | `100` | `9` |
| Largest permitted input, a square | `1000000` | `49` |

### 024. Odd divisors

List the odd positive divisors of n.

- **Input** One integer n.
- **Output** Print them in increasing order.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `1` |
| **No odd divisor other than 1** | `16` | `1` |
| **Odd composite** | `45` | `1 3 5 9 15 45` |
| 2 is the smallest prime | `2` | `1` |
| Odd prime | `3` | `1 3` |
| First nontrivial square | `4` | `1` |
| Small perfect number | `6` | `1 3` |
| Several factor pairs | `12` | `1 3` |
| Odd square | `25` | `1 5 25` |
| Power of three | `27` | `1 3 9 27` |
| Even perfect number | `28` | `1 7` |
| Prime above 30 | `31` | `1 31` |
| Square with several factors | `36` | `1 3 9` |
| Prime squared | `49` | `1 7 49` |
| Repeated factors | `64` | `1` |
| An odd prime raised to a power | `81` | `1 3 9 27 81` |
| Composite ending in zeros | `100` | `1 5 25` |
| Largest permitted input, a square | `1000000` | `1 5 25 125 625 3125 15625` |

### 025. Even divisor sum

Sum the even positive divisors of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `0` |
| **Odd prime** | `7` | `0` |
| **Mixed divisors** | `12` | `24` |
| 2 is the smallest prime | `2` | `2` |
| Odd prime | `3` | `0` |
| First nontrivial square | `4` | `6` |
| Small perfect number | `6` | `8` |
| No odd divisor other than 1 | `16` | `30` |
| Odd square | `25` | `0` |
| Power of three | `27` | `0` |
| Even perfect number | `28` | `48` |
| Prime above 30 | `31` | `0` |
| Square with several factors | `36` | `78` |
| Prime squared | `49` | `0` |
| Repeated factors | `64` | `126` |
| An odd prime raised to a power | `81` | `0` |
| Composite ending in zeros | `100` | `186` |
| Largest permitted input, a square | `1000000` | `2460906` |

### 026. Odd divisor product

Multiply the odd positive divisors of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `1` |
| **No odd divisor other than 1** | `32` | `1` |
| **Odd composite** | `45` | `91125` |
| 2 is the smallest prime | `2` | `1` |
| Odd prime | `3` | `3` |
| First nontrivial square | `4` | `1` |
| Small perfect number | `6` | `3` |
| Several factor pairs | `12` | `3` |
| No odd divisor other than 1 | `16` | `1` |
| Odd square | `25` | `125` |
| Power of three | `27` | `729` |
| Even perfect number | `28` | `7` |
| Prime above 30 | `31` | `31` |
| Square with several factors | `36` | `27` |
| Prime squared | `49` | `343` |
| Repeated factors | `64` | `1` |
| An odd prime raised to a power | `81` | `59049` |
| Composite ending in zeros | `100` | `125` |
| Largest permitted input, a square | `1000000` | `476837158203125` |

### 027. Even divisor count

Count the even positive divisors of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `0` |
| **Odd prime** | `7` | `0` |
| **Mixed divisors** | `12` | `4` |
| 2 is the smallest prime | `2` | `1` |
| Odd prime | `3` | `0` |
| First nontrivial square | `4` | `2` |
| Small perfect number | `6` | `2` |
| No odd divisor other than 1 | `16` | `4` |
| Odd square | `25` | `0` |
| Power of three | `27` | `0` |
| Even perfect number | `28` | `4` |
| Prime above 30 | `31` | `0` |
| Square with several factors | `36` | `6` |
| Prime squared | `49` | `0` |
| Repeated factors | `64` | `6` |
| An odd prime raised to a power | `81` | `0` |
| Composite ending in zeros | `100` | `6` |
| Largest permitted input, a square | `1000000` | `42` |

### 028. Proper divisor sum

Sum the proper positive divisors of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `0` |
| **The only positive divisors are 1 and the number itself** | `13` | `1` |
| **A perfect square has a repeated factor** | `28` | `28` |
| 2 is the smallest prime | `2` | `1` |
| Odd prime | `3` | `1` |
| First nontrivial square | `4` | `3` |
| Small perfect number | `6` | `6` |
| Several factor pairs | `12` | `16` |
| No odd divisor other than 1 | `16` | `15` |
| Odd square | `25` | `6` |
| Power of three | `27` | `13` |
| Prime above 30 | `31` | `1` |
| Square with several factors | `36` | `55` |
| Prime squared | `49` | `8` |
| Repeated factors | `64` | `63` |
| An odd prime raised to a power | `81` | `40` |
| Composite ending in zeros | `100` | `117` |
| Largest permitted input, a square | `1000000` | `1480437` |

### 029. Largest odd divisor

Find the largest odd divisor of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `1` |
| **No odd divisor other than 1** | `64` | `1` |
| **Even composite** | `100` | `25` |
| 2 is the smallest prime | `2` | `1` |
| Odd prime | `3` | `3` |
| First nontrivial square | `4` | `1` |
| Small perfect number | `6` | `3` |
| Several factor pairs | `12` | `3` |
| No odd divisor other than 1 | `16` | `1` |
| Odd square | `25` | `25` |
| Power of three | `27` | `27` |
| Even perfect number | `28` | `7` |
| Prime above 30 | `31` | `31` |
| Square with several factors | `36` | `9` |
| Prime squared | `49` | `49` |
| An odd prime raised to a power | `81` | `81` |
| Largest permitted input, a square | `1000000` | `15625` |

### 030. Perfect number

Is n equal to the sum of its positive proper divisors?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `0` |
| **Nonperfect** | `12` | `0` |
| **Perfect** | `28` | `1` |
| 2 is the smallest prime | `2` | `0` |
| Odd prime | `3` | `0` |
| First nontrivial square | `4` | `0` |
| Small perfect number | `6` | `1` |
| No odd divisor other than 1 | `16` | `0` |
| Odd square | `25` | `0` |
| Power of three | `27` | `0` |
| Prime above 30 | `31` | `0` |
| Square with several factors | `36` | `0` |
| Prime squared | `49` | `0` |
| Repeated factors | `64` | `0` |
| An odd prime raised to a power | `81` | `0` |
| Composite ending in zeros | `100` | `0` |
| Upper limit | `1000000000` | `0` |
| Largest square in range | `999950884` | `0` |
| One less than a large square | `999950883` | `0` |
| One more than a large square | `999950885` | `0` |
| Large perfect number | `33550336` | `1` |

### 031. Primality

Is n prime?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `0` |
| **2 is the smallest prime** | `2` | `1` |
| **A perfect square has a repeated factor** | `49` | `0` |
| Odd prime | `3` | `1` |
| First nontrivial square | `4` | `0` |
| Small perfect number | `6` | `0` |
| Several factor pairs | `12` | `0` |
| No odd divisor other than 1 | `16` | `0` |
| Odd square | `25` | `0` |
| Power of three | `27` | `0` |
| Even perfect number | `28` | `0` |
| Prime above 30 | `31` | `1` |
| Square with several factors | `36` | `0` |
| Repeated factors | `64` | `0` |
| An odd prime raised to a power | `81` | `0` |
| Composite ending in zeros | `100` | `0` |
| Upper limit | `1000000000` | `0` |
| Largest square in range | `999950884` | `0` |
| One less than a large square | `999950883` | `0` |
| One more than a large square | `999950885` | `0` |
| Large perfect number | `33550336` | `0` |

### 032. Square number

Is n the square of an integer?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `1` |
| **Below a square** | `15` | `0` |
| **A perfect square has a repeated factor** | `16` | `1` |
| 2 is the smallest prime | `2` | `0` |
| Odd prime | `3` | `0` |
| First nontrivial square | `4` | `1` |
| Small perfect number | `6` | `0` |
| Several factor pairs | `12` | `0` |
| Odd square | `25` | `1` |
| Power of three | `27` | `0` |
| Even perfect number | `28` | `0` |
| Prime above 30 | `31` | `0` |
| Square with several factors | `36` | `1` |
| Prime squared | `49` | `1` |
| Repeated factors | `64` | `1` |
| An odd prime raised to a power | `81` | `1` |
| Composite ending in zeros | `100` | `1` |
| Upper limit | `1000000000` | `0` |
| Largest square in range | `999950884` | `1` |
| One less than a large square | `999950883` | `0` |
| One more than a large square | `999950885` | `0` |
| Large perfect number | `33550336` | `0` |

### 033. Repeated twos

Evaluate the expression with n square roots, each with a term of 2.

```math
R_n = \sqrt{2+\sqrt{2+\cdots+\sqrt{2}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `1` | `1.414214` |
| **One expression is nested inside a second** | `2` | `1.847759` |
| **More than two nested levels** | `6` | `1.999398` |
| 3 nested levels | `3` | `1.961571` |
| 4 nested levels | `4` | `1.990369` |
| 5 nested levels | `5` | `1.997591` |
| 7 nested levels | `7` | `1.999849` |
| 8 nested levels | `8` | `1.999962` |
| 9 nested levels | `9` | `1.999991` |
| 10 nested levels | `10` | `1.999998` |
| 11 nested levels | `11` | `1.999999` |
| 12 nested levels | `12` | `2` |
| Maximum depth | `100` | `2` |

### 034. Increasing outer terms

Evaluate the expression with n square roots, from n on the outside to 1 on the inside.

```math
R_n = \sqrt{n+\sqrt{n-1+\cdots+\sqrt{1}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `1` | `1` |
| **One expression is nested inside a second** | `2` | `1.732051` |
| **More than two nested levels** | `6` | `2.955652` |
| 3 nested levels | `3` | `2.175328` |
| 4 nested levels | `4` | `2.485021` |
| 5 nested levels | `5` | `2.735877` |
| 7 nested levels | `7` | `3.155258` |
| 8 nested levels | `8` | `3.339949` |
| 9 nested levels | `9` | `3.512826` |
| 10 nested levels | `10` | `3.67598` |
| 11 nested levels | `11` | `3.830924` |
| 12 nested levels | `12` | `3.978809` |
| Maximum depth | `100` | `10.509991` |

### 036. Nested factorials

Evaluate the expression with n square roots, from n! on the outside to 1! on the inside.

```math
R_n = \sqrt{n!+\sqrt{(n-1)!+\cdots+\sqrt{1!}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `1` | `1` |
| **One expression is nested inside a second** | `2` | `1.732051` |
| **More than two nested levels** | `6` | `27.040491` |
| 3 nested levels | `3` | `2.780657` |
| 4 nested levels | `4` | `5.175003` |
| 5 nested levels | `5` | `11.188164` |
| 7 nested levels | `7` | `71.183148` |
| 8 nested levels | `8` | `200.975578` |
| 9 nested levels | `9` | `602.56201` |
| 10 nested levels | `10` | `1905.099095` |
| 11 nested levels | `11` | `6318.125125` |
| 12 nested levels | `12` | `21886.249522` |
| Maximum depth | `100` | `9660549437994930129594701507121856436361758540629658096216407924247537697947648` |

### 037. Changing root order

Evaluate the expression with n − 1 roots, with orders decreasing from n to 2.

```math
R_n = \sqrt[n]{n+\sqrt[n-1]{n-1+\cdots+\sqrt{2}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 2 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `2` | `1.414214` |
| **One expression is nested inside a second** | `3` | `1.640405` |
| **More than two nested levels** | `6` | `1.397709` |
| 3 nested levels | `4` | `1.541088` |
| 4 nested levels | `5` | `1.455895` |
| 6 nested levels | `7` | `1.355261` |
| 7 nested levels | `8` | `1.322458` |
| 8 nested levels | `9` | `1.296112` |
| 9 nested levels | `10` | `1.274362` |
| 10 nested levels | `11` | `1.25603` |
| 11 nested levels | `12` | `1.240322` |
| Maximum depth | `100` | `1.047238` |

### 038. Root order one higher

Evaluate the expression with n roots, with orders decreasing from n + 1 to 2.

```math
R_n = \sqrt[n+1]{n+\sqrt[n]{n-1+\cdots+\sqrt{1}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `1` | `1` |
| **One expression is nested inside a second** | `2` | `1.44225` |
| **More than two nested levels** | `6` | `1.330034` |
| 3 nested levels | `3` | `1.45178` |
| 4 nested levels | `4` | `1.403808` |
| 5 nested levels | `5` | `1.362719` |
| 7 nested levels | `7` | `1.303409` |
| 8 nested levels | `8` | `1.281229` |
| 9 nested levels | `9` | `1.262422` |
| 10 nested levels | `10` | `1.246243` |
| 11 nested levels | `11` | `1.232159` |
| 12 nested levels | `12` | `1.219774` |
| Maximum depth | `100` | `1.046759` |

### 039. Factorials with changing roots

Evaluate the expression with n roots of factorial expressions, with orders decreasing from n + 1 to 2.

```math
R_n = \sqrt[n+1]{n!+\sqrt[n]{(n-1)!+\cdots+\sqrt{1!}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `1` | `1` |
| **One expression is nested inside a second** | `2` | `1.44225` |
| **More than two nested levels** | `6` | `2.560837` |
| 3 nested levels | `3` | `1.651681` |
| 4 nested levels | `4` | `1.913477` |
| 5 nested levels | `5` | `2.22677` |
| 7 nested levels | `7` | `2.902895` |
| 8 nested levels | `8` | `3.248837` |
| 9 nested levels | `9` | `3.5973` |
| 10 nested levels | `10` | `3.947682` |
| 11 nested levels | `11` | `4.299616` |
| 12 nested levels | `12` | `4.652841` |
| Maximum depth | `100` | `36.648773` |

### 040. Nested powers

Evaluate the expression with n square roots, from xⁿ on the outside to x on the inside.

```math
R_n = \sqrt{x^n+\sqrt{x^{n-1}+\cdots+\sqrt{x}}}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100, 0 ≤ x ≤ 10.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 3` | `0` |
| **One root** | `3 1` | `1.732051` |
| **Powers** | `2 4` | `4.383325` |
| Zero raised to positive powers | `0 2` | `0` |
| Unit base and index | `1 1` | `1` |
| Even index with unit base | `1 4` | `1.598053` |
| Two as base and index | `2 2` | `2.326846` |
| Odd index | `3 3` | `5.502361` |
| Minimum index | `2 1` | `1.414214` |
| Larger base | `5 2` | `5.218819` |
| The last index is 5 | `2 5` | `6.031859` |
| Six as endpoint | `3 6` | `27.292563` |
| Largest allowed index | `1 100` | `1.618034` |
| Maximum base and depth | `10 100` | `100000000000000007629769841091887003294964970946560` |

### 041. Continued fraction

Evaluate the expression with n fraction bars and an innermost denominator of 1 + 1.

```math
R_n = \frac{1}{1+\frac{1}{1+\cdots+\frac{1}{1+1}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `1` | `0.5` |
| **One expression is nested inside a second** | `2` | `0.666667` |
| **More than two nested levels** | `6` | `0.619048` |
| 3 nested levels | `3` | `0.6` |
| 4 nested levels | `4` | `0.625` |
| 5 nested levels | `5` | `0.615385` |
| 7 nested levels | `7` | `0.617647` |
| 8 nested levels | `8` | `0.618182` |
| 9 nested levels | `9` | `0.617978` |
| 10 nested levels | `10` | `0.618056` |
| 11 nested levels | `11` | `0.618026` |
| 12 nested levels | `12` | `0.618037` |
| Maximum depth | `100` | `0.618034` |

### 042. Strict sum limit

Find the largest positive integer k for which this strict inequality holds.

```math
\sum_{i=1}^{k} i \lt n
```

- **Input** One integer n.
- **Output** Print k, or 0 if none exists.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Even the first sum reaches the limit** | `1` | `0` |
| **Equality at 6 is excluded** | `6` | `2` |
| **6 is strictly below 7** | `7` | `3` |
| First even limit | `2` | `1` |
| Small triangular limit | `3` | `1` |
| First nontrivial square | `4` | `2` |
| Odd prime limit | `5` | `2` |
| Even endpoint | `8` | `3` |
| Odd square | `9` | `3` |
| Two-digit triangular limit | `10` | `3` |
| Just above ten | `11` | `4` |
| Triangular endpoint | `15` | `4` |
| Square endpoint | `16` | `5` |
| One more than a perfect square | `17` | `5` |
| One below 210 | `209` | `19` |
| Exact total at 20 | `210` | `19` |
| One above 210 | `211` | `20` |

### 043. Digit count

Count the digits of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `1` |
| **A 1 is followed by zeros** | `1000` | `4` |
| **Internal zeros** | `90909` | `5` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `1` |
| Trailing zero | `10` | `2` |
| Equal adjacent digits | `11` | `2` |
| Zero inside | `101` | `3` |
| Ends with zero | `120` | `3` |
| Strictly increasing | `1234` | `4` |
| Strictly decreasing | `4321` | `4` |
| Only odd digits | `1357` | `4` |
| Only even digits | `8642` | `4` |
| Repeated extremes | `9090` | `4` |
| Even-length palindrome | `1001` | `4` |
| All digits equal | `99999` | `5` |
| Maximum value | `1000000000000000000` | `19` |

### 044. Digit sum

Add the digits of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `7` |
| **A 1 is followed by zeros** | `1000` | `1` |
| **Repeated nines** | `99999` | `45` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `2` |
| Zero inside | `101` | `2` |
| Ends with zero | `120` | `3` |
| Strictly increasing | `1234` | `10` |
| Strictly decreasing | `4321` | `10` |
| Only odd digits | `1357` | `16` |
| Only even digits | `8642` | `20` |
| Repeated extremes | `9090` | `18` |
| Even-length palindrome | `1001` | `2` |
| Maximum value | `1000000000000000000` | `1` |

### 045. Digit product

Multiply the digits of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `7` |
| **Zero factor** | `1023` | `0` |
| **Repeated nines** | `999` | `729` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `0` |
| Strictly increasing | `1234` | `24` |
| Strictly decreasing | `4321` | `24` |
| Only odd digits | `1357` | `105` |
| Only even digits | `8642` | `384` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `59049` |
| Maximum value | `1000000000000000000` | `0` |

### 046. Odd digit count

Count the odd digits of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only even values occur** | `8` | `0` |
| **Only odd values occur** | `135` | `3` |
| **Mixed digits** | `10457` | `3` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `0` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `2` |
| Zero inside | `101` | `2` |
| Ends with zero | `120` | `1` |
| Strictly increasing | `1234` | `2` |
| Strictly decreasing | `4321` | `2` |
| Only odd digits | `1357` | `4` |
| Only even digits | `8642` | `0` |
| Repeated extremes | `9090` | `2` |
| Even-length palindrome | `1001` | `2` |
| All digits equal | `99999` | `5` |
| Maximum value | `1000000000000000000` | `1` |

### 047. Even digit sum

Sum the even digits of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `7` | `0` |
| **Includes zero** | `402` | `6` |
| **All even** | `248` | `14` |
| Smallest positive digit | `1` | `0` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `0` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `2` |
| Strictly increasing | `1234` | `6` |
| Strictly decreasing | `4321` | `6` |
| Only odd digits | `1357` | `0` |
| Only even digits | `8642` | `20` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `0` |
| Maximum value | `1000000000000000000` | `0` |

### 048. Odd digit product

Multiply the odd digits of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No odd digits** | `248` | `1` |
| **Includes zero** | `507` | `35` |
| **All odd** | `139` | `27` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `1` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `1` |
| Ends with zero | `120` | `1` |
| Strictly increasing | `1234` | `3` |
| Strictly decreasing | `4321` | `3` |
| Only odd digits | `1357` | `105` |
| Only even digits | `8642` | `1` |
| Repeated extremes | `9090` | `81` |
| Even-length palindrome | `1001` | `1` |
| All digits equal | `99999` | `59049` |
| Maximum value | `1000000000000000000` | `1` |

### 049. Leading digit

Find the first digit of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `8` | `8` |
| **A 1 is followed by zeros** | `1000` | `1` |
| **Internal zero** | `902` | `9` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `1` |
| Ends with zero | `120` | `1` |
| Strictly increasing | `1234` | `1` |
| Strictly decreasing | `4321` | `4` |
| Only odd digits | `1357` | `1` |
| Only even digits | `8642` | `8` |
| Repeated extremes | `9090` | `9` |
| Even-length palindrome | `1001` | `1` |
| All digits equal | `99999` | `9` |
| Maximum value | `1000000000000000000` | `1` |

### 050. Reversed number

Reverse the digits and discard leading zeros in the result.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `7` |
| **The input ends in more than one zero** | `1200` | `21` |
| **The digits read the same in both directions** | `10501` | `10501` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `11` |
| Zero inside | `101` | `101` |
| Ends with zero | `120` | `21` |
| Strictly increasing | `1234` | `4321` |
| Strictly decreasing | `4321` | `1234` |
| Only odd digits | `1357` | `7531` |
| Only even digits | `8642` | `2468` |
| Repeated extremes | `9090` | `909` |
| Even-length palindrome | `1001` | `1001` |
| All digits equal | `99999` | `99999` |
| Maximum value | `1000000000000000000` | `1` |

### 051. Largest digit

Find the largest digit of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `7` |
| **First digit largest** | `910` | `9` |
| **The maximum occurs more than once** | `2299` | `9` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `1` |
| Ends with zero | `120` | `2` |
| Strictly increasing | `1234` | `4` |
| Strictly decreasing | `4321` | `4` |
| Only odd digits | `1357` | `7` |
| Only even digits | `8642` | `8` |
| Repeated extremes | `9090` | `9` |
| Even-length palindrome | `1001` | `1` |
| All digits equal | `99999` | `9` |
| Maximum value | `1000000000000000000` | `1` |

### 052. Smallest digit

Find the smallest digit of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `7` |
| **Contains zero** | `107` | `0` |
| **Repeated minimum** | `335` | `3` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `0` |
| Strictly increasing | `1234` | `1` |
| Strictly decreasing | `4321` | `1` |
| Only odd digits | `1357` | `1` |
| Only even digits | `8642` | `2` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `9` |
| Maximum value | `1000000000000000000` | `0` |

### 053. Largest digit frequency

Count occurrences of the largest digit of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `1` |
| **Every digit has the same value** | `7777` | `4` |
| **The maximum occurs more than once** | `12929` | `2` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `1` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `2` |
| Zero inside | `101` | `2` |
| Ends with zero | `120` | `1` |
| Strictly increasing | `1234` | `1` |
| Strictly decreasing | `4321` | `1` |
| Only odd digits | `1357` | `1` |
| Only even digits | `8642` | `1` |
| Repeated extremes | `9090` | `2` |
| Even-length palindrome | `1001` | `2` |
| All digits equal | `99999` | `5` |
| Maximum value | `1000000000000000000` | `1` |

### 054. Smallest digit frequency

Count occurrences of the smallest digit of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `1` |
| **Every digit has the same value** | `7777` | `4` |
| **Repeated minimum** | `10021` | `2` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `1` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `2` |
| Zero inside | `101` | `1` |
| Ends with zero | `120` | `1` |
| Strictly increasing | `1234` | `1` |
| Strictly decreasing | `4321` | `1` |
| Only odd digits | `1357` | `1` |
| Only even digits | `8642` | `1` |
| Repeated extremes | `9090` | `2` |
| Even-length palindrome | `1001` | `2` |
| All digits equal | `99999` | `5` |
| Maximum value | `1000000000000000000` | `18` |

### 056. Odd digits only

Are all digits odd?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `1` |
| **Includes zero** | `107` | `0` |
| **All odd** | `1379` | `1` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `0` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `0` |
| Strictly increasing | `1234` | `0` |
| Strictly decreasing | `4321` | `0` |
| Only odd digits | `1357` | `1` |
| Only even digits | `8642` | `0` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `1` |
| Maximum value | `1000000000000000000` | `0` |

### 057. Even digits only

Are all digits even?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `2` | `1` |
| **Includes zero** | `2008` | `1` |
| **Odd final digit** | `2481` | `0` |
| Smallest positive digit | `1` | `0` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `0` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `0` |
| Strictly increasing | `1234` | `0` |
| Strictly decreasing | `4321` | `0` |
| Only odd digits | `1357` | `0` |
| Only even digits | `8642` | `1` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `0` |
| Maximum value | `1000000000000000000` | `0` |

### 059. Palindrome

Does the number read the same in both directions?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `1` |
| **Even length** | `1001` | `1` |
| **Trailing zero** | `120` | `0` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `1` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `1` |
| Strictly increasing | `1234` | `0` |
| Strictly decreasing | `4321` | `0` |
| Only odd digits | `1357` | `0` |
| Only even digits | `8642` | `0` |
| Repeated extremes | `9090` | `0` |
| All digits equal | `99999` | `1` |
| Maximum value | `1000000000000000000` | `0` |

### 060. Increasing digits

Do the digits increase strictly from left to right?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one entry is present** | `7` | `1` |
| **Strict increase** | `1239` | `1` |
| **Equal neighbors** | `1223` | `0` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `1` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `0` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `0` |
| Strictly increasing | `1234` | `1` |
| Strictly decreasing | `4321` | `0` |
| Only odd digits | `1357` | `1` |
| Only even digits | `8642` | `0` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `0` |
| Maximum value | `1000000000000000000` | `0` |

### 061. Decreasing digits

Do the digits decrease strictly from left to right?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one entry is present** | `7` | `1` |
| **Strict decrease** | `9310` | `1` |
| **Equal neighbors** | `9551` | `0` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `1` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `0` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `0` |
| Strictly increasing | `1234` | `0` |
| Strictly decreasing | `4321` | `1` |
| Only odd digits | `1357` | `0` |
| Only even digits | `8642` | `1` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `0` |
| Maximum value | `1000000000000000000` | `0` |

### 062. Greatest common divisor

Find the greatest common divisor of a and b.

- **Input** Integers a, b.
- **Output** Print one integer.
- **Constraints** 1 ≤ a, b ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unit** | `1 19` | `1` |
| **Equal** | `14 14` | `14` |
| **Shared factors** | `12 18` | `6` |
| Both units | `1 1` | `1` |
| Unit second | `2 1` | `1` |
| First divides second | `7 14` | `7` |
| Second divides first | `14 7` | `7` |
| Shared odd factor | `21 35` | `7` |
| Distinct primes | `17 19` | `1` |
| Two powers of two | `8 32` | `8` |
| Several shared factors | `36 60` | `12` |
| Consecutive numbers | `1024 1023` | `1` |
| Upper boundary | `1000000000 999999999` | `1` |

### 063. Least common multiple

Find the least common multiple of a and b.

- **Input** Integers a, b.
- **Output** Print one integer.
- **Constraints** 1 ≤ a, b ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unit** | `1 19` | `19` |
| **Equal** | `14 14` | `14` |
| **Shared factors** | `12 18` | `36` |
| Both units | `1 1` | `1` |
| Unit second | `2 1` | `2` |
| First divides second | `7 14` | `14` |
| Second divides first | `14 7` | `14` |
| Shared odd factor | `21 35` | `105` |
| Distinct primes | `17 19` | `323` |
| Two powers of two | `8 32` | `32` |
| Several shared factors | `36 60` | `180` |
| Consecutive numbers | `1024 1023` | `1047552` |
| Upper boundary | `1000000000 999999999` | `999999999000000000` |

### 064. Linear equation

Solve ax + b = 0 over the reals.

- **Input** Integer coefficients a, b.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient v satisfies −10⁴ ≤ v ≤ 10⁴. Leading coefficients may be zero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The variable has a nonzero coefficient** | `2 -3` | `1.5` |
| **The constant equation is false** | `0 5` | `NONE` |
| **Every real number is valid** | `0 0` | `ALL` |
| Root at zero · 1 distinct root | `1 0` | `0` |
| Negative leading term · 1 distinct root | `-1 2` | `2` |
| Fractional root · 1 distinct root | `3 1` | `-0.333333` |
| Negative root · 1 distinct root | `2 6` | `-3` |
| Equal coefficients · 1 distinct root | `-3 -3` | `-1` |
| Inconsistent constant · no root qualifies | `0 7` | `NONE` |
| Largest slope · 1 distinct root | `10000 -1` | `0.0001` |
| Largest intercept · 1 distinct root | `1 -10000` | `10000` |
| Negative slope · 1 distinct root | `-9 0` | `0` |

### 065. Quadratic equation

Solve ax² + bx + c = 0 over the reals.

- **Input** Integer coefficients a, b, c.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient v satisfies −10⁴ ≤ v ≤ 10⁴. Leading coefficients may be zero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Repeated** | `1 -4 4` | `2` |
| **Complex only** | `1 0 1` | `NONE` |
| **Two roots** | `-1 0 4` | `-2 2` |
| Identity · every value qualifies | `0 0 0` | `ALL` |
| Nonzero constant · no root qualifies | `0 0 7` | `NONE` |
| Linear through zero · 1 distinct root | `0 1 0` | `0` |
| Noninteger linear root · 1 distinct root | `0 3 1` | `-0.333333` |
| Repeated zero · 1 distinct root | `1 0 0` | `0` |
| No real roots · no root qualifies | `1 0 2` | `NONE` |
| Two positive roots · 2 distinct roots | `1 -3 2` | `1 2` |
| Negative leading term · 2 distinct roots | `-2 -3 2` | `-2 0.5` |
| Irrational roots · 2 distinct roots | `1 0 -2` | `-1.414214 1.414214` |
| Upper coefficient bound · 2 distinct roots | `10000 1 0` | `-0.0001 0` |

### 066. Quartic equation

Solve ax⁴ + bx³ + cx² + dx + e = 0 over the reals.

- **Input** Integer coefficients a, b, c, d, e.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient v satisfies −10⁴ ≤ v ≤ 10⁴. Leading coefficients may be zero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Four distinct real roots** | `1 0 -5 0 4` | `-2 -1 1 2` |
| **A repeated root appears only once** | `1 -4 6 -4 1` | `1` |
| **Leading coefficients vanish** | `0 0 1 0 1` | `NONE` |
| Identity · every value qualifies | `0 0 0 0 0` | `ALL` |
| Nonzero constant · no root qualifies | `0 0 0 0 7` | `NONE` |
| Linear through zero · 1 distinct root | `0 0 0 1 0` | `0` |
| Noninteger linear root · 1 distinct root | `0 0 0 3 1` | `-0.333333` |
| Repeated zero · 1 distinct root | `0 0 1 0 0` | `0` |
| No real roots · no root qualifies | `0 0 1 0 2` | `NONE` |
| Two positive roots · 2 distinct roots | `0 0 1 -3 2` | `1 2` |
| Negative leading term · 2 distinct roots | `0 0 -2 -3 2` | `-2 0.5` |
| Irrational roots · 2 distinct roots | `0 0 1 0 -2` | `-1.414214 1.414214` |
| Upper coefficient bound · 2 distinct roots | `0 0 10000 1 0` | `-0.0001 0` |
| Positive quartic · no root qualifies | `1 0 0 0 1` | `NONE` |
| Two double roots · 2 distinct roots | `1 0 -2 0 1` | `-1 1` |
| Cubic degeneration · 3 distinct roots | `0 1 0 -1 0` | `-1 0 1` |
| Fourfold zero · 1 distinct root | `1 0 0 0 0` | `0` |

### 067. Alternating powers

Find the alternating sum of the first n powers of x.

```math
S_n(x) = \sum_{k=1}^{n}(-1)^{k+1}x^k
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `-30` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `0` |
| Two terms with indices 1 and 2 | `2 2` | `-2` |
| Base 3 with 3 terms in the sum | `3 3` | `21` |
| Two terms with indices 1 and 2 | `5 2` | `-20` |
| Base 2 with 5 terms in the sum | `2 5` | `22` |
| Base 3 with 6 terms in the sum | `3 6` | `-546` |
| Largest index with x = 1 | `1 60` | `0` |
| Negative base with odd last index 3 | `-1 3` | `-3` |
| Negative base with even last index 4 | `-1 4` | `-4` |
| Negative base with odd last index 3 | `-5 3` | `-155` |
| Negative base with even last index 2 | `-2 2` | `-6` |
| Largest index with x = 5 | `5 60` | `-722801448323669622671635200579961140950520` |
| Largest index with x = −5 | `-5 60` | `-1084202172485504434007452800869941711425780` |

### 068. Alternating even powers

Find the alternating sum of even powers of x, starting with a negative sign.

```math
S_n(x) = \sum_{k=1}^{n}(-1)^k x^{2k}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `-4` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `204` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `-1` |
| Base 1 with 4 terms in the sum | `1 4` | `0` |
| Two terms with indices 1 and 2 | `2 2` | `12` |
| Base 3 with 3 terms in the sum | `3 3` | `-657` |
| Two terms with indices 1 and 2 | `5 2` | `600` |
| Base 2 with 5 terms in the sum | `2 5` | `-820` |
| Base 3 with 6 terms in the sum | `3 6` | `478296` |
| Largest index with x = 1 | `1 60` | `0` |
| Negative base with odd last index 3 | `-1 3` | `-1` |
| Negative base with even last index 4 | `-1 4` | `0` |
| Negative base with odd last index 3 | `-5 3` | `-15025` |
| Negative base with even last index 2 | `-2 2` | `12` |
| Largest index with x = 5 | `5 60` | `723381138967561543365376330598305032503794188782823090159231819248256775049062875600` |
| Largest index with x = −5 | `-5 60` | `723381138967561543365376330598305032503794188782823090159231819248256775049062875600` |

### 069. Alternating odd powers

Find the alternating sum of odd powers of x, starting with x.

```math
S_n(x) = \sum_{k=0}^{n}(-1)^k x^{2k+1}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 0 is in the sum** | `2 0` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `-410` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Two terms with indices 0 and 1 | `1 1` | `0` |
| Base 1 with 5 terms in the sum | `1 4` | `1` |
| Base 2 with 3 terms in the sum | `2 2` | `26` |
| Base 3 with 4 terms in the sum | `3 3` | `-1968` |
| Base 5 with 3 terms in the sum | `5 2` | `3005` |
| Base 2 with 6 terms in the sum | `2 5` | `-1638` |
| Base 3 with 7 terms in the sum | `3 6` | `1434891` |
| Largest index with x = 1 | `1 60` | `1` |
| Negative base with odd last index 3 | `-1 3` | `0` |
| Negative base with even last index 4 | `-1 4` | `-1` |
| Negative base with odd last index 3 | `-5 3` | `75120` |
| Negative base with even last index 2 | `-2 2` | `-26` |
| Largest index with x = 5 | `5 60` | `3616905694837807716826881652991525162518970943914115450796159096241283875245314378005` |
| Largest index with x = −5 | `-5 60` | `-3616905694837807716826881652991525162518970943914115450796159096241283875245314378005` |

### 070. Alternating triangular fractions

Find the alternating sum of reciprocals of triangular numbers.

```math
S_n = \sum_{k=1}^{n}\frac{(-1)^{k+1}}{1+2+\cdots+k}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `0.666667` |
| **Fractional sum with 10 terms** | `10` | `0.764358` |
| Fractional sum with 3 terms | `3` | `0.833333` |
| Fractional sum with 4 terms | `4` | `0.733333` |
| Fractional sum with 5 terms | `5` | `0.8` |
| Fractional sum with 7 terms | `7` | `0.788095` |
| Fractional sum with 12 terms | `12` | `0.766689` |
| Fractional sum with 20 terms | `20` | `0.770324` |
| Fractional sum with 31 terms | `31` | `0.773565` |
| Fractional sum with 50 terms | `50` | `0.772204` |
| Largest allowed index | `100000` | `0.772589` |

### 071. Signed weighted powers

Find the signed sum of powers divided by triangular numbers.

```math
S_n(x) = \sum_{k=1}^{n}\frac{(-1)^k x^k}{1+2+\cdots+k}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `-2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `6.266667` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `-1` |
| Base 1 with 4 terms in the sum | `1 4` | `-0.733333` |
| Two terms with indices 1 and 2 | `2 2` | `-0.666667` |
| Base 3 with 3 terms in the sum | `3 3` | `-4.5` |
| Two terms with indices 1 and 2 | `5 2` | `3.333333` |
| Base 2 with 5 terms in the sum | `2 5` | `-2.533333` |
| Base 3 with 6 terms in the sum | `3 6` | `22.114286` |
| Largest index with x = 1 | `1 60` | `-0.77232` |
| Negative base with odd last index 3 | `-1 3` | `1.5` |
| Negative base with even last index 4 | `-1 4` | `1.6` |
| Negative base with odd last index 3 | `-5 3` | `34.166667` |
| Negative base with even last index 2 | `-2 2` | `3.333333` |
| Largest index with x = 5 | `5 60` | `392760995768514805603252060994792325120` |
| Largest index with x = −5 | `-5 60` | `597547142673165017994166470905572622336` |

### 072. Signed factorial series

Find the signed sum of powers divided by factorials.

```math
S_n(x) = \sum_{k=1}^{n}\frac{(-1)^k x^k}{k!}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `-2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `6` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `-1` |
| Base 1 with 4 terms in the sum | `1 4` | `-0.625` |
| Two terms with indices 1 and 2 | `2 2` | `0` |
| Base 3 with 3 terms in the sum | `3 3` | `-3` |
| Two terms with indices 1 and 2 | `5 2` | `7.5` |
| Base 2 with 5 terms in the sum | `2 5` | `-0.933333` |
| Base 3 with 6 terms in the sum | `3 6` | `-0.6375` |
| Largest index with x = 1 | `1 60` | `-0.632121` |
| Negative base with odd last index 3 | `-1 3` | `1.666667` |
| Negative base with even last index 4 | `-1 4` | `1.708333` |
| Negative base with odd last index 3 | `-5 3` | `38.333333` |
| Negative base with even last index 2 | `-2 2` | `4` |
| Largest index with x = 5 | `5 60` | `-0.993262` |
| Largest index with x = −5 | `-5 60` | `147.413159` |

### 073. Alternating even factorial series

Find the alternating sum of the even-power terms, starting with −1.

```math
S_n(x) = \sum_{k=0}^{n}\frac{(-1)^{k+1}x^{2k}}{(2k)!}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 0 is in the sum** | `2 0` | `-1` |
| **Zero base with a nonzero constant term** | `0 3` | `-1` |
| **Negative base with even last index 4** | `-2 4` | `0.415873` |
| Zero base with a nonzero constant term | `0 2` | `-1` |
| Two terms with indices 0 and 1 | `1 1` | `-0.5` |
| Base 1 with 5 terms in the sum | `1 4` | `-0.540303` |
| Base 2 with 3 terms in the sum | `2 2` | `0.333333` |
| Base 3 with 4 terms in the sum | `3 3` | `1.1375` |
| Base 5 with 3 terms in the sum | `5 2` | `-14.541667` |
| Base 2 with 6 terms in the sum | `2 5` | `0.416155` |
| Base 3 with 7 terms in the sum | `3 6` | `0.98994` |
| Largest index with x = 1 | `1 60` | `-0.540302` |
| Negative base with odd last index 3 | `-1 3` | `-0.540278` |
| Negative base with even last index 4 | `-1 4` | `-0.540303` |
| Negative base with odd last index 3 | `-5 3` | `7.159722` |
| Negative base with even last index 2 | `-2 2` | `0.333333` |
| Largest index with x = 5 | `5 60` | `-0.283662` |
| Largest index with x = −5 | `-5 60` | `-0.283662` |

### 074. Alternating odd factorial series

Find one plus the alternating odd-power sum, starting with the term −x.

```math
S_n(x) = 1 + \sum_{k=0}^{n}\frac{(-1)^{k+1}x^{2k+1}}{(2k+1)!}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 0 is in the sum** | `2 0` | `-1` |
| **Zero base with a nonzero constant term** | `0 3` | `1` |
| **Negative base with even last index 4** | `-2 4` | `1.909347` |
| Zero base with a nonzero constant term | `0 2` | `1` |
| Two terms with indices 0 and 1 | `1 1` | `0.166667` |
| Base 1 with 5 terms in the sum | `1 4` | `0.158529` |
| Base 2 with 3 terms in the sum | `2 2` | `0.066667` |
| Base 3 with 4 terms in the sum | `3 3` | `0.908929` |
| Base 5 with 3 terms in the sum | `5 2` | `-9.208333` |
| Base 2 with 6 terms in the sum | `2 5` | `0.090704` |
| Base 3 with 7 terms in the sum | `3 6` | `0.858869` |
| Largest index with x = 1 | `1 60` | `0.158529` |
| Negative base with odd last index 3 | `-1 3` | `1.841468` |
| Negative base with even last index 4 | `-1 4` | `1.841471` |
| Negative base with odd last index 3 | `-5 3` | `-4.292659` |
| Negative base with even last index 2 | `-2 2` | `1.933333` |
| Largest index with x = 5 | `5 60` | `1.958924` |
| Largest index with x = −5 | `-5 60` | `0.041076` |

### 075. Power of 2

Is n equal to 2ᵏ for some integer k ≥ 0?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** −2³¹ ≤ n ≤ 2³¹ − 1.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero is outside the set of powers** | `0` | `0` |
| **Exponent zero is allowed** | `1` | `1` |
| **Largest in-range power of two** | `1073741824` | `1` |
| 2 is the smallest prime | `2` | `1` |
| Odd prime | `3` | `0` |
| First nontrivial square | `4` | `1` |
| Small perfect number | `6` | `0` |
| Several factor pairs | `12` | `0` |
| Power of two | `16` | `1` |
| Odd square | `25` | `0` |
| Power of three | `27` | `0` |
| Even perfect number | `28` | `0` |
| Prime above 30 | `31` | `0` |
| Square with several factors | `36` | `0` |
| Prime squared | `49` | `0` |
| Repeated factors | `64` | `1` |
| An odd prime raised to a power | `81` | `0` |
| Composite ending in zeros | `100` | `0` |
| The input is −1 | `-1` | `0` |
| Smallest permitted integer | `-2147483648` | `0` |
| Largest permitted integer | `2147483647` | `0` |

### 076. Power of 3

Is n equal to 3ᵏ for some integer k ≥ 0?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** −2³¹ ≤ n ≤ 2³¹ − 1.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0` | `0` |
| **Exponent zero** | `1` | `1` |
| **High power** | `1162261467` | `1` |
| 2 is the smallest prime | `2` | `0` |
| Odd prime | `3` | `1` |
| First nontrivial square | `4` | `0` |
| Small perfect number | `6` | `0` |
| Several factor pairs | `12` | `0` |
| Power of two | `16` | `0` |
| Odd square | `25` | `0` |
| Power of three | `27` | `1` |
| Even perfect number | `28` | `0` |
| Prime above 30 | `31` | `0` |
| Square with several factors | `36` | `0` |
| Prime squared | `49` | `0` |
| Repeated factors | `64` | `0` |
| An odd prime raised to a power | `81` | `1` |
| Composite ending in zeros | `100` | `0` |
| The input is −1 | `-1` | `0` |
| Smallest permitted integer | `-2147483648` | `0` |
| Largest permitted integer | `2147483647` | `0` |

## Unit 02. Basic programs

[Contents](#contents) · [Conventions](#conventions)

### 077. First integers

Find the sum of the first n positive integers.

```math
S_n = \sum_{k=1}^{n}k
```

- **Input** One integer n.
- **Output** Print the sum as an exact integer.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `3` |
| **Largest allowed index** | `100000` | `5000050000` |
| The last index is 3 (odd) | `3` | `6` |
| The last index is 4 (even) | `4` | `10` |
| The last index is 5 (odd) | `5` | `15` |
| The last index is 7 (odd) | `7` | `28` |
| The last index is 10 (even) | `10` | `55` |
| The last index is 12 (even) | `12` | `78` |
| The total has 3 decimal digits | `20` | `210` |
| The total has 3 decimal digits | `31` | `496` |
| The total has 4 decimal digits | `50` | `1275` |

### 078. Positive divisors

List the positive divisors of n.

- **Input** One integer n.
- **Output** Print them in increasing order.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `1` |
| **The only positive divisors are 1 and the number itself** | `13` | `1 13` |
| **A perfect square has a repeated factor** | `36` | `1 2 3 4 6 9 12 18 36` |
| 2 is the smallest prime | `2` | `1 2` |
| Odd prime | `3` | `1 3` |
| First nontrivial square | `4` | `1 2 4` |
| Small perfect number | `6` | `1 2 3 6` |
| Several factor pairs | `12` | `1 2 3 4 6 12` |
| No odd divisor other than 1 | `16` | `1 2 4 8 16` |
| Odd square | `25` | `1 5 25` |
| Power of three | `27` | `1 3 9 27` |
| Even perfect number | `28` | `1 2 4 7 14 28` |
| Prime above 30 | `31` | `1 31` |
| Prime squared | `49` | `1 7 49` |
| Repeated factors | `64` | `1 2 4 8 16 32 64` |
| An odd prime raised to a power | `81` | `1 3 9 27 81` |
| Composite ending in zeros | `100` | `1 2 4 5 10 20 25 50 100` |
| Largest permitted input, a square | `1000000` | `1 2 4 5 8 10 16 20 25 32 40 50 64 80 100 125 160 200 250 320 400 500 625 800 1000 1250 1600 2000 2500 3125 4000 5000 6250 8000 10000 12500 15625 20000 25000 31250 40000 50000 62500 100000 125000 200000 250000 500000 1000000` |

### 079. Digit count

Count the digits of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `1` |
| **A 1 is followed by zeros** | `1000` | `4` |
| **Internal zeros** | `90909` | `5` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `1` |
| Trailing zero | `10` | `2` |
| Equal adjacent digits | `11` | `2` |
| Zero inside | `101` | `3` |
| Ends with zero | `120` | `3` |
| Strictly increasing | `1234` | `4` |
| Strictly decreasing | `4321` | `4` |
| Only odd digits | `1357` | `4` |
| Only even digits | `8642` | `4` |
| Repeated extremes | `9090` | `4` |
| Even-length palindrome | `1001` | `4` |
| All digits equal | `99999` | `5` |
| Maximum value | `1000000000000000000` | `19` |

### 080. Weighted powers

Find the sum of powers of x divided by the corresponding triangular numbers.

```math
S_n(x) = \sum_{k=1}^{n}\frac{x^k}{1+2+\cdots+k}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `-0.4` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `1.6` |
| Two terms with indices 1 and 2 | `2 2` | `3.333333` |
| Base 3 with 3 terms in the sum | `3 3` | `10.5` |
| Two terms with indices 1 and 2 | `5 2` | `13.333333` |
| Base 2 with 5 terms in the sum | `2 5` | `8.4` |
| Base 3 with 6 terms in the sum | `3 6` | `69.514286` |
| Largest index with x = 1 | `1 60` | `1.967213` |
| Negative base with odd last index 3 | `-1 3` | `-0.833333` |
| Negative base with even last index 4 | `-1 4` | `-0.733333` |
| Negative base with odd last index 3 | `-5 3` | `-17.5` |
| Negative base with even last index 2 | `-2 2` | `-0.666667` |
| Largest index with x = 5 | `5 60` | `597547142673165017994166470905572622336` |
| Largest index with x = −5 | `-5 60` | `392760995768514805603252060994792325120` |

## Unit 03. Conditions, loops and dates

[Contents](#contents) · [Conventions](#conventions)

Jump to exercises [082](#082-largest-of-three) · [102](#102-next-day).

### 082. Largest of three

Find the largest input.

- **Input** Three decimals a, b, c.
- **Output** Print the value.
- **Constraints** −10⁶ ≤ a, b, c ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All negative** | `-7 -2.5 -4` | `-2.5` |
| **Tie** | `3 3 1` | `3` |
| **Last wins** | `0 -2 8` | `8` |
| All zeros | `0 0 0` | `0` |
| Already increasing | `1 2 3` | `3` |
| Reverse order | `3 2 1` | `3` |
| Positive in middle | `-9 6 -2` | `6` |
| Two zero values | `0 -5 0` | `0` |
| Hundredths near zero | `-0.01 0 0.01` | `0.01` |
| Both limits | `1000000 -1000000 3` | `1000000` |
| Equal negatives | `-7 -7 -7` | `-7` |
| Tied endpoints | `3 1 3` | `3` |
| Close decimals | `1.25 1.26 1.24` | `1.26` |

### 083. Same sign

Are both numbers positive or both negative?

- **Input** Two decimals a, b.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** −10⁶ ≤ a, b ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero has neither sign** | `0 0` | `0` |
| **A positive and a negative differ in sign** | `-1 3` | `0` |
| **Both inputs are strictly negative** | `-2 -3` | `1` |
| Both positive | `1 2` | `1` |
| The first value is zero | `0 5` | `0` |
| The second value is zero | `-1 0` | `0` |
| Reverse signs | `1 -9` | `0` |
| Small positives | `0.01 0.02` | `1` |
| Opposite limits | `-1000000 1000000` | `0` |
| Equal positives | `7 7` | `1` |
| Equal negatives | `-1 -1` | `1` |

### 084. Linear equation

Solve ax + b = 0 over the reals.

- **Input** Integer coefficients a, b.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient v satisfies −10⁴ ≤ v ≤ 10⁴. Leading coefficients may be zero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One root** | `2 -3` | `1.5` |
| **No real number satisfies the equation** | `0 5` | `NONE` |
| **Identity** | `0 0` | `ALL` |
| Root at zero · 1 distinct root | `1 0` | `0` |
| Negative leading term · 1 distinct root | `-1 2` | `2` |
| Fractional root · 1 distinct root | `3 1` | `-0.333333` |
| Negative root · 1 distinct root | `2 6` | `-3` |
| Equal coefficients · 1 distinct root | `-3 -3` | `-1` |
| Inconsistent constant · no root qualifies | `0 7` | `NONE` |
| Largest slope · 1 distinct root | `10000 -1` | `0.0001` |
| Largest intercept · 1 distinct root | `1 -10000` | `10000` |
| Negative slope · 1 distinct root | `-9 0` | `0` |

### 085. Calendar quarter

Which calendar quarter contains month m?

- **Input** An integer month m.
- **Output** Print the quarter, from 1 to 4.
- **Constraints** 1 ≤ m ≤ 12.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Month 3 is in quarter 1** | `3` | `1` |
| **Month 4 is in quarter 2** | `4` | `2` |
| **Month 12 is in quarter 4** | `12` | `4` |
| Month 1 is in quarter 1 | `1` | `1` |
| Month 2 is in quarter 1 | `2` | `1` |
| Month 5 is in quarter 2 | `5` | `2` |
| Month 6 is in quarter 2 | `6` | `2` |
| Month 7 is in quarter 3 | `7` | `3` |
| Month 8 is in quarter 3 | `8` | `3` |
| Month 9 is in quarter 3 | `9` | `3` |
| Month 10 is in quarter 4 | `10` | `4` |
| Month 11 is in quarter 4 | `11` | `4` |

### 086. Cubes

Find the sum of the first n positive cubes.

```math
S_n = \sum_{k=1}^{n}k^3
```

- **Input** One integer n.
- **Output** Print the sum as an exact integer.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `9` |
| **Largest allowed index** | `100000` | `25000500002500000000` |
| The last index is 3 (odd) | `3` | `36` |
| The last index is 4 (even) | `4` | `100` |
| The last index is 5 (odd) | `5` | `225` |
| The last index is 7 (odd) | `7` | `784` |
| The last index is 10 (even) | `10` | `3025` |
| The last index is 12 (even) | `12` | `6084` |
| The total has 5 decimal digits | `20` | `44100` |
| The total has 6 decimal digits | `31` | `246016` |
| The total has 7 decimal digits | `50` | `1625625` |

### 087. First sum above a threshold

Find the smallest positive integer n for which the sum exceeds T.

```math
\sum_{k=1}^{n} k \gt T
```

- **Input** Integer T.
- **Output** Print n.
- **Constraints** 0 ≤ T ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0` | `1` |
| **Exact sum** | `6` | `4` |
| **Original threshold** | `10000` | `141` |
| Minimum positive input | `1` | `2` |
| First even limit | `2` | `2` |
| Small triangular limit | `3` | `3` |
| First nontrivial square | `4` | `3` |
| Odd prime limit | `5` | `3` |
| One above the triangular number 6 | `7` | `4` |
| Even endpoint | `8` | `4` |
| Odd square | `9` | `4` |
| Two-digit triangular limit | `10` | `5` |
| Just above ten | `11` | `5` |
| Triangular endpoint | `15` | `6` |
| Square endpoint | `16` | `6` |
| One more than a perfect square | `17` | `6` |
| One below 210 | `209` | `20` |
| Exact total at 20 | `210` | `21` |
| One above 210 | `211` | `21` |

### 088. Uppercase interval

Print each uppercase letter from a through b once, in alphabetical order.

- **Input** Two letters a, b.
- **Output** Print one continuous string.
- **Constraints** Uppercase English letters, a ≤ b.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One letter** | `Z Z` | `Z` |
| **Short interval** | `D G` | `DEFG` |
| **Full alphabet** | `A Z` | `ABCDEFGHIJKLMNOPQRSTUVWXYZ` |
| First only | `A A` | `A` |
| Adjacent letters | `B C` | `BC` |
| Final pair | `Y Z` | `YZ` |
| Starts at A | `A C` | `ABC` |
| Interior singleton | `F F` | `F` |
| Interior interval | `G M` | `GHIJKLM` |
| Ends at Z | `P Z` | `PQRSTUVWXYZ` |
| Exclude both ends | `B Y` | `BCDEFGHIJKLMNOPQRSTUVWXY` |

### 089. Odd sum below n

Sum all positive odd integers strictly below n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty** | `1` | `0` |
| **Even limit** | `6` | `9` |
| **Odd limit** | `7` | `9` |
| First even limit | `2` | `1` |
| Small triangular limit | `3` | `1` |
| First nontrivial square | `4` | `4` |
| Odd prime limit | `5` | `4` |
| Even endpoint | `8` | `16` |
| Odd square | `9` | `16` |
| Two-digit triangular limit | `10` | `25` |
| Just above ten | `11` | `25` |
| Triangular endpoint | `15` | `49` |
| Square endpoint | `16` | `64` |
| One more than a perfect square | `17` | `64` |

### 090. Strict sum limit

Find the largest positive integer k for which this strict inequality holds.

```math
\sum_{i=1}^{k} i \lt n
```

- **Input** One integer n.
- **Output** Print k, or 0 if none exists.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Even the first sum reaches the limit** | `1` | `0` |
| **Equality at 6 is excluded** | `6` | `2` |
| **6 is strictly below 7** | `7` | `3` |
| First even limit | `2` | `1` |
| Small triangular limit | `3` | `1` |
| First nontrivial square | `4` | `2` |
| Odd prime limit | `5` | `2` |
| Even endpoint | `8` | `3` |
| Odd square | `9` | `3` |
| Two-digit triangular limit | `10` | `3` |
| Just above ten | `11` | `4` |
| Triangular endpoint | `15` | `4` |
| Square endpoint | `16` | `5` |
| One more than a perfect square | `17` | `5` |
| One below 210 | `209` | `19` |
| Exact total at 20 | `210` | `19` |
| One above 210 | `211` | `20` |

### 091. Odd integers below a limit

List positive odd integers below n.

- **Input** One integer n.
- **Output** Print in ascending order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty** | `1` | `EMPTY` |
| **Boundary** | `8` | `1 3 5 7` |
| **Both ends of the interval are tested** | `100` | `1 3 5 7 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 49 51 53 55 57 59 61 63 65 67 69 71 73 75 77 79 81 83 85 87 89 91 93 95 97 99` |
| First even limit | `2` | `1` |
| Small triangular limit | `3` | `1` |
| First nontrivial square | `4` | `1 3` |
| Odd prime limit | `5` | `1 3` |
| Exact triangular limit | `6` | `1 3 5` |
| Upper limit of 7 | `7` | `1 3 5` |
| Odd square | `9` | `1 3 5 7` |
| Two-digit triangular limit | `10` | `1 3 5 7 9` |
| Just above ten | `11` | `1 3 5 7 9` |
| Triangular endpoint | `15` | `1 3 5 7 9 11 13` |
| Square endpoint | `16` | `1 3 5 7 9 11 13 15` |
| One more than a perfect square | `17` | `1 3 5 7 9 11 13 15` |
| Just beyond 93 | `94` | `1 3 5 7 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 49 51 53 55 57 59 61 63 65 67 69 71 73 75 77 79 81 83 85 87 89 91 93` |

### 092. Greatest common divisor

Find the greatest common divisor of a and b.

- **Input** Integers a, b.
- **Output** Print one integer.
- **Constraints** 1 ≤ a, b ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unit** | `1 19` | `1` |
| **Equal** | `14 14` | `14` |
| **Shared factors** | `12 18` | `6` |
| Both units | `1 1` | `1` |
| Unit second | `2 1` | `1` |
| First divides second | `7 14` | `7` |
| Second divides first | `14 7` | `7` |
| Shared odd factor | `21 35` | `7` |
| Distinct primes | `17 19` | `1` |
| Two powers of two | `8 32` | `8` |
| Several shared factors | `36 60` | `12` |
| Consecutive numbers | `1024 1023` | `1` |
| Upper boundary | `1000000000 999999999` | `1` |

### 093. Primality

Is n prime?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** −10⁹ ≤ n ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Negative** | `-3` | `0` |
| **2 is the smallest prime** | `2` | `1` |
| **Square** | `121` | `0` |
| There is exactly one positive divisor | `1` | `0` |
| Odd prime | `3` | `1` |
| First nontrivial square | `4` | `0` |
| Small perfect number | `6` | `0` |
| Several factor pairs | `12` | `0` |
| Power of two | `16` | `0` |
| Odd square | `25` | `0` |
| Power of three | `27` | `0` |
| Even perfect number | `28` | `0` |
| Prime above 30 | `31` | `1` |
| Square with several factors | `36` | `0` |
| Prime squared | `49` | `0` |
| Repeated factors | `64` | `0` |
| An odd prime raised to a power | `81` | `0` |
| Composite ending in zeros | `100` | `0` |
| The input is −1 | `-1` | `0` |
| Zero | `0` | `0` |
| Smallest permitted integer | `-1000000000` | `0` |
| Largest permitted integer | `1000000000` | `0` |
| Largest square in range | `999950884` | `0` |
| One less than a large square | `999950883` | `0` |
| One more than a large square | `999950885` | `0` |
| Large perfect number | `33550336` | `0` |

### 094. Odd integers below a limit with exclusions

List positive odd integers below n, excluding 5, 7 and 93.

- **Input** One integer n.
- **Output** Print in ascending order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty** | `1` | `EMPTY` |
| **Boundary** | `8` | `1 3` |
| **Both ends of the interval are tested** | `100` | `1 3 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 49 51 53 55 57 59 61 63 65 67 69 71 73 75 77 79 81 83 85 87 89 91 95 97 99` |
| First even limit | `2` | `1` |
| Small triangular limit | `3` | `1` |
| First nontrivial square | `4` | `1 3` |
| Odd prime limit | `5` | `1 3` |
| Exact triangular limit | `6` | `1 3` |
| Upper limit of 7 | `7` | `1 3` |
| Odd square | `9` | `1 3` |
| Two-digit triangular limit | `10` | `1 3 9` |
| Just above ten | `11` | `1 3 9` |
| Triangular endpoint | `15` | `1 3 9 11 13` |
| Square endpoint | `16` | `1 3 9 11 13 15` |
| One more than a perfect square | `17` | `1 3 9 11 13 15` |
| Just beyond 93 | `94` | `1 3 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39 41 43 45 47 49 51 53 55 57 59 61 63 65 67 69 71 73 75 77 79 81 83 85 87 89 91` |

### 095. Remove negative signs

Replace negative entries by their absolute values.

- **Input** Three decimals a, b, c.
- **Output** Print all three values in order.
- **Constraints** −10⁶ ≤ a, b, c ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0 0` | `0 0 0` |
| **Mixed** | `-2 3 -4.5` | `2 3 4.5` |
| **Positive** | `1 2 7` | `1 2 7` |
| Already increasing | `1 2 3` | `1 2 3` |
| Reverse order | `3 2 1` | `3 2 1` |
| Positive in middle | `-9 6 -2` | `9 6 2` |
| Two zero values | `0 -5 0` | `0 5 0` |
| Hundredths near zero | `-0.01 0 0.01` | `0.01 0 0.01` |
| Both limits | `1000000 -1000000 3` | `1000000 1000000 3` |
| Equal negatives | `-7 -7 -7` | `7 7 7` |
| Tied endpoints | `3 1 3` | `3 1 3` |
| Close decimals | `1.25 1.26 1.24` | `1.25 1.26 1.24` |

### 096. Piecewise function

Find the value of f(x) for the given x.

```math
f(x)=\begin{cases}2x^2+5x+9 & x\ge 5,\\ -2x^2+4x-9 & x\lt 5.\end{cases}
```

- **Input** One decimal x.
- **Output** Print the value.
- **Constraints** −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **4.99 is below the cutoff** | `4.99` | `-38.8402` |
| **Equality belongs to x ≥ 5** | `5` | `84` |
| **The input lies above the cutoff** | `6` | `111` |
| Minimum | `-1000000` | `-2000004000009` |
| Negative cube | `-27` | `-1575` |
| The input is −1 | `-1` | `-15` |
| Just below zero | `-0.01` | `-9.0402` |
| Zero | `0` | `-9` |
| Just above zero | `0.01` | `-8.9602` |
| Unit | `1` | `-7` |
| Above five | `5.01` | `84.2502` |
| Positive cube | `8` | `177` |
| Maximum | `1000000` | `2000005000009` |

### 097. Triangle by sides

Classify the proposed side lengths. A triangle must have three positive sides and nonzero area.

- **Input** Three decimals a, b, c.
- **Output** Print `EQUILATERAL`, `RIGHT_ISOSCELES`, `RIGHT`, `ISOSCELES` or `SCALENE`. Use the first applicable label. Print `INVALID` if they form no triangle.
- **Constraints** For each of the three side lengths s, 0 ≤ s ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Degenerate** | `1 2 3` | `INVALID` |
| **Right** | `5 3 4` | `RIGHT` |
| **Equilateral** | `2 2 2` | `EQUILATERAL` |
| Zero side · zero or impossible area | `0 1 1` | `INVALID` |
| Too long · zero or impossible area | `1 1 3` | `INVALID` |
| Scalene | `2 3 4` | `SCALENE` |
| Equal pair | `5 5 6` | `ISOSCELES` |
| Right angle | `3 4 5` | `RIGHT` |
| Longer right sides | `5 12 13` | `RIGHT` |
| Small equal sides | `0.1 0.1 0.1` | `EQUILATERAL` |
| Just inside boundary | `1 1 1.99` | `ISOSCELES` |
| Maximum sides | `10000 10000 10000` | `EQUILATERAL` |

### 098. Two linear equations

Solve the two equations for the real numbers x and y.

```math
\begin{cases}ax+by=c,\\ dx+ey=f.\end{cases}
```

- **Input** Integers a, b, c, d, e, f.
- **Output** Print x and y, `NONE` if inconsistent, or `MANY` if infinitely many pairs work.
- **Constraints** −10⁶ ≤ a, b, c, d, e, f ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The lines have exactly one intersection** | `1 1 3 1 -1 1` | `2 1` |
| **One equation is a contradiction** | `0 0 1 1 2 3` | `NONE` |
| **Both equations describe the same line** | `1 2 3 2 4 6` | `MANY` |
| Both identities | `0 0 0 0 0 0` | `MANY` |
| One free equation | `0 0 0 1 2 3` | `MANY` |
| Independent axes | `1 0 1 0 1 -2` | `1 -2` |
| Parallel lines | `1 1 1 1 1 2` | `NONE` |
| Fractional coordinates | `2 0 1 0 3 1` | `0.5 0.333333` |
| All coordinates are zero | `1 2 0 3 4 0` | `0 0` |
| Exchanged axes | `0 1 7 2 0 6` | `3 7` |
| Opposite equations | `1 -1 2 -1 1 -2` | `MANY` |
| No variables, two contradictions | `0 0 4 0 0 7` | `NONE` |
| Identity and contradiction | `0 0 0 0 0 -1` | `NONE` |
| Same vertical line | `1 0 1 1 0 1` | `MANY` |

### 099. Three values in order

Sort the three values using at most one extra numeric variable.

- **Input** Three decimals a, b, c.
- **Output** Print them in nondecreasing order.
- **Constraints** −10⁶ ≤ a, b, c ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Equal** | `1 1 1` | `1 1 1` |
| **Reversed** | `3 2 1` | `1 2 3` |
| **Mixed** | `0 -3.2 1` | `-3.2 0 1` |
| All zeros | `0 0 0` | `0 0 0` |
| Already increasing | `1 2 3` | `1 2 3` |
| Positive in middle | `-9 6 -2` | `-9 -2 6` |
| Two zero values | `0 -5 0` | `-5 0 0` |
| Hundredths near zero | `-0.01 0 0.01` | `-0.01 0 0.01` |
| Both limits | `1000000 -1000000 3` | `-1000000 3 1000000` |
| Equal negatives | `-7 -7 -7` | `-7 -7 -7` |
| Tied endpoints | `3 1 3` | `1 3 3` |
| Close decimals | `1.25 1.26 1.24` | `1.24 1.25 1.26` |

### 100. Quadratic equation

Solve ax² + bx + c = 0 over the reals.

- **Input** Integer coefficients a, b, c.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient v satisfies −10⁴ ≤ v ≤ 10⁴. Leading coefficients may be zero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Linear** | `0 2 4` | `-2` |
| **Identity** | `0 0 0` | `ALL` |
| **Two roots** | `2 3 1` | `-1 -0.5` |
| Nonzero constant · no root qualifies | `0 0 7` | `NONE` |
| Linear through zero · 1 distinct root | `0 1 0` | `0` |
| Noninteger linear root · 1 distinct root | `0 3 1` | `-0.333333` |
| Repeated zero · 1 distinct root | `1 0 0` | `0` |
| No real roots · no root qualifies | `1 0 2` | `NONE` |
| Two positive roots · 2 distinct roots | `1 -3 2` | `1 2` |
| Negative leading term · 2 distinct roots | `-2 -3 2` | `-2 0.5` |
| Irrational roots · 2 distinct roots | `1 0 -2` | `-1.414214 1.414214` |
| Upper coefficient bound · 2 distinct roots | `10000 1 0` | `-0.0001 0` |

### 101. Days in a month

How many days does the given month have?

- **Input** Integers m, y for month and year.
- **Output** Print the count.
- **Constraints** 1 ≤ m ≤ 12, 1 ≤ y ≤ 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A century year with a 28-day February** | `2 1900` | `28` |
| **A leap century has 29 days in February** | `2 2000` | `29` |
| **A month with exactly 30 days** | `4 2026` | `30` |
| First month | `1 1` | `31` |
| Leap year | `2 4` | `29` |
| A century year that is not divisible by 400 | `2 100` | `28` |
| The century year is divisible by 400 | `2 400` | `29` |
| Ordinary February | `2 2023` | `28` |
| Leap February | `2 2024` | `29` |
| September | `9 2023` | `30` |
| Last month | `12 9999` | `31` |
| July | `7 2000` | `31` |

### 102. Next day

Find the next calendar date.

- **Input** A date in day, month, year order.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. The result must also be valid.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Leap day** | `28 2 2024` | `29 2 2024` |
| **Century** | `28 2 1900` | `1 3 1900` |
| **The result crosses a year boundary** | `31 12 2025` | `1 1 2026` |
| The earliest valid date | `1 1 1` | `2 1 1` |
| Second date | `2 1 1` | `3 1 1` |
| March after 28 days | `1 3 1900` | `2 3 1900` |
| The century year is divisible by 400 | `29 2 2000` | `1 3 2000` |
| March after 29 days | `1 3 2000` | `2 3 2000` |
| End of April | `30 4 2024` | `1 5 2024` |
| Start of May | `1 5 2024` | `2 5 2024` |
| Year end | `31 12 2023` | `1 1 2024` |
| New year | `1 1 2024` | `2 1 2024` |
| Penultimate date | `30 12 9999` | `31 12 9999` |

### 103. Previous day

Find the previous calendar date.

- **Input** A date in day, month, year order.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. The result must also be valid.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Leap year** | `1 3 2024` | `29 2 2024` |
| **Ordinary year** | `1 3 2023` | `28 2 2023` |
| **The result crosses a year boundary** | `1 1 2026` | `31 12 2025` |
| Second date | `2 1 1` | `1 1 1` |
| A century year that is not divisible by 400 | `28 2 1900` | `27 2 1900` |
| March after 28 days | `1 3 1900` | `28 2 1900` |
| The century year is divisible by 400 | `29 2 2000` | `28 2 2000` |
| March after 29 days | `1 3 2000` | `29 2 2000` |
| End of April | `30 4 2024` | `29 4 2024` |
| Start of May | `1 5 2024` | `30 4 2024` |
| Year end | `31 12 2023` | `30 12 2023` |
| New year | `1 1 2024` | `31 12 2023` |
| Before leap day | `28 2 2024` | `27 2 2024` |
| Penultimate date | `30 12 9999` | `29 12 9999` |
| Final date | `31 12 9999` | `30 12 9999` |

### 104. Day of year

Find the day number within the year, counting January 1 as day 1.

- **Input** A date in day, month, year order.
- **Output** Print one integer.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **New Year** | `1 1 1` | `1` |
| **Leap day** | `29 2 2000` | `60` |
| **Leap year end** | `31 12 2024` | `366` |
| Second date | `2 1 1` | `2` |
| A century year that is not divisible by 400 | `28 2 1900` | `59` |
| March after 28 days | `1 3 1900` | `60` |
| March after 29 days | `1 3 2000` | `61` |
| End of April | `30 4 2024` | `121` |
| Start of May | `1 5 2024` | `122` |
| Year end | `31 12 2023` | `365` |
| New year | `1 1 2024` | `1` |
| Before leap day | `28 2 2024` | `59` |
| Penultimate date | `30 12 9999` | `364` |
| Final date | `31 12 9999` | `365` |

### 105. Read a 2-digit number

Spell the number in English.

- **Input** One integer n.
- **Output** Print lowercase words separated by single spaces. Prefix negative values with “minus”. Omit hyphens and “and”.
- **Constraints** 10 ≤ ∣n∣ ≤ 99.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Teen** | `11` | `eleven` |
| **Full tens** | `20` | `twenty` |
| **Negative** | `-99` | `minus ninety nine` |
| Negative round number | `-10` | `minus ten` |
| Smallest positive | `10` | `ten` |
| Low positive | `12` | `twelve` |
| Teen or tens | `15` | `fifteen` |
| Repeated or teen digits | `19` | `nineteen` |
| Next tens group | `21` | `twenty one` |
| Round or internal zero | `40` | `forty` |
| Near maximum | `90` | `ninety` |
| Largest positive | `99` | `ninety nine` |

### 106. Read a 3-digit number

Spell the number in English.

- **Input** One integer n.
- **Output** Print lowercase words separated by single spaces. Prefix negative values with “minus”. Omit hyphens and “and”.
- **Constraints** 100 ≤ ∣n∣ ≤ 999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Full hundred** | `100` | `one hundred` |
| **Internal zero** | `105` | `one hundred five` |
| **Negative with teen ending** | `-819` | `minus eight hundred nineteen` |
| Lower bound | `-999` | `minus nine hundred ninety nine` |
| Negative round number | `-100` | `minus one hundred` |
| Low positive | `101` | `one hundred one` |
| Teen or tens | `110` | `one hundred ten` |
| Repeated or teen digits | `111` | `one hundred eleven` |
| Next tens group | `120` | `one hundred twenty` |
| Round or internal zero | `201` | `two hundred one` |
| Near maximum | `990` | `nine hundred ninety` |
| Largest positive | `999` | `nine hundred ninety nine` |

### 107. Real nth root

Find the real nth root of x. For even n, take the nonnegative root.

```math
y=\sqrt[n]{x}
```

- **Input** Decimal x and integer n.
- **Output** Print the root, or `NONE` if it is not real.
- **Constraints** −10⁶ ≤ x ≤ 10⁶, 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Odd roots can be negative** | `-8 3` | `-2` |
| **An even root of a negative is not real** | `-4 2` | `NONE` |
| **The radicand is zero** | `0 7` | `0` |
| The base is zero | `0 1` | `0` |
| Order one | `1 1` | `1` |
| The base is −1 | `-1 3` | `-1` |
| Even order | `4 2` | `2` |
| Odd order | `27 3` | `3` |
| Negative with odd order | `-27 3` | `-3` |
| Fourth order | `16 4` | `2` |
| Fifth order | `2 5` | `1.148698` |
| Maximum root order | `1 100` | `1` |
| Zero with even order | `0 2` | `0` |
| Large negative radicand | `-1000000 99` | `-1.149757` |
| Upper bounds | `1000000 100` | `1.148154` |
| Smallest positive at maximum degree | `0.01 100` | `0.954993` |
| Order one with a decimal | `0.01 1` | `0.01` |

### 108. Signed exponent

Evaluate xʸ for integer exponents.

- **Input** Integers x, y.
- **Output** Print the value or `UNDEFINED` if x = 0 and y ≤ 0.
- **Constraints** −100 ≤ x, y ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Negative power** | `2 -3` | `0.125` |
| **Indeterminate** | `0 0` | `UNDEFINED` |
| **Odd power** | `-3 3` | `-27` |
| The base is zero | `0 1` | `0` |
| Order one | `1 1` | `1` |
| The base is −1 | `-1 3` | `-1` |
| Even order | `4 2` | `16` |
| Odd order | `27 3` | `19683` |
| Negative with odd order | `-27 3` | `-19683` |
| Fourth order | `16 4` | `65536` |
| Fifth order | `2 5` | `32` |
| Maximum exponent | `1 100` | `1` |
| Zero with even order | `0 2` | `0` |
| Negative exponent at zero | `0 -1` | `UNDEFINED` |
| Negative base and exponent | `-2 -3` | `-0.125` |
| Nonzero to power zero | `5 0` | `1` |
| Negative limits | `-100 -100` | `0` |
| Positive limits | `100 100` | `100000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000` |
| Odd negative power of −1 | `-1 -99` | `-1` |
| Zero power of −1 | `-1 0` | `1` |

### 109. Multiplication table

Print the multiplication tables for integers from a to b.

- **Input** Integers a, b.
- **Output** For each integer in order, print its products with 1 through 10 on one line.
- **Constraints** 1 ≤ a ≤ b ≤ 10.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Identity** | `1 1` | `1 2 3 4 5 6 7 8 9 10` |
| **Two rows** | `2 3` | `2 4 6 8 10 12 14 16 18 20`<br>`3 6 9 12 15 18 21 24 27 30` |
| **Last table** | `10 10` | `10 20 30 40 50 60 70 80 90 100` |
| Table of 2 | `2 2` | `2 4 6 8 10 12 14 16 18 20` |
| Table of 3 | `3 3` | `3 6 9 12 15 18 21 24 27 30` |
| Table of 4 | `4 4` | `4 8 12 16 20 24 28 32 36 40` |
| Table of 5 | `5 5` | `5 10 15 20 25 30 35 40 45 50` |
| Table of 6 | `6 6` | `6 12 18 24 30 36 42 48 54 60` |
| Table of 7 | `7 7` | `7 14 21 28 35 42 49 56 63 70` |
| Table of 8 | `8 8` | `8 16 24 32 40 48 56 64 72 80` |
| Table of 9 | `9 9` | `9 18 27 36 45 54 63 72 81 90` |

### 110. Banknote combinations

Pay t thousand đồng using 1,000, 2,000 and 5,000 đồng notes. Find every combination.

- **Input** Integer t in thousands.
- **Output** Print the three nonnegative note counts in denomination order, one triple per line in lexicographic order.
- **Constraints** 0 ≤ t ≤ 200.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No payment** | `0` | `0 0 0` |
| **Two denominations** | `2` | `0 1 0`<br>`2 0 0` |
| **All denominations** | `5` | `0 0 1`<br>`1 2 0`<br>`3 1 0`<br>`5 0 0` |
| One note | `1` | `1 0 0` |
| Below five | `3` | `1 1 0`<br>`3 0 0` |
| Two two-unit notes | `4` | `0 2 0`<br>`2 1 0`<br>`4 0 0` |
| Just above five | `6` | `0 3 0`<br>`1 0 1`<br>`2 2 0`<br>`4 1 0`<br>`6 0 0` |
| Odd total | `7` | `0 1 1`<br>`1 3 0`<br>`2 0 1`<br>`3 2 0`<br>`5 1 0`<br>`7 0 0` |
| Even total | `8` | `0 4 0`<br>`1 1 1`<br>`2 3 0`<br>`3 0 1`<br>`4 2 0`<br>`6 1 0`<br>`8 0 0` |
| Just below ten | `9` | `0 2 1`<br>`1 4 0`<br>`2 1 1`<br>`3 3 0`<br>`4 0 1`<br>`5 2 0`<br>`7 1 0`<br>`9 0 0` |
| Two five-unit notes | `10` | `0 0 2`<br>`0 5 0`<br>`1 2 1`<br>`2 4 0`<br>`3 1 1`<br>`4 3 0`<br>`5 0 1`<br>`6 2 0`<br>`8 1 0`<br>`10 0 0` |
| Just above ten | `11` | `0 3 1`<br>`1 0 2`<br>`1 5 0`<br>`2 2 1`<br>`3 4 0`<br>`4 1 1`<br>`5 3 0`<br>`6 0 1`<br>`7 2 0`<br>`9 1 0`<br>`11 0 0` |

### 111. Four triangle patterns

Draw a centered isosceles triangle (C) or a left-aligned right triangle (L), solid (S) or hollow (H).

- **Input** Integer height h followed by the shape and fill codes.
- **Output** Print the pattern with stars for filled cells and dots for blanks. Keep all 2h − 1 columns for C or h for L. The last row is the base.
- **Constraints** 1 ≤ h ≤ 100. Shape C or L, fill S or H.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One cell** | `1 L H` | `*` |
| **Centered hollow** | `4 C H` | `...*...`<br>`..*.*..`<br>`.*...*.`<br>`*******` |
| **Solid left** | `3 L S` | `*..`<br>`**.`<br>`***` |
| Centered, solid at height 1 | `1 C S` | `*` |
| Centered, hollow at height 1 | `1 C H` | `*` |
| Left, solid at height 1 | `1 L S` | `*` |
| Centered, solid at height 2 | `2 C S` | `.*.`<br>`***` |
| Centered, hollow at height 2 | `2 C H` | `.*.`<br>`***` |
| Left, solid at height 2 | `2 L S` | `*.`<br>`**` |
| Left, hollow at height 2 | `2 L H` | `*.`<br>`**` |
| Centered, solid at height 4 | `4 C S` | `...*...`<br>`..***..`<br>`.*****.`<br>`*******` |
| Left, solid at height 4 | `4 L S` | `*...`<br>`**..`<br>`***.`<br>`****` |
| Left, hollow at height 4 | `4 L H` | `*...`<br>`**..`<br>`*.*.`<br>`****` |

### 112. Rectangle patterns

Draw a solid or hollow rectangle.

- **Input** Rows m, columns n, then S for solid or H for hollow.
- **Output** Print m rows of n characters. Use stars for the shape and dots for empty cells.
- **Constraints** 1 ≤ m, n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One row** | `1 4 H` | `****` |
| **Hollow** | `3 4 H` | `****`<br>`*..*`<br>`****` |
| **Solid** | `2 3 S` | `***`<br>`***` |
| 1 × 1 border | `1 1 H` | `*` |
| 1 × 1 filled | `1 1 S` | `*` |
| 1 × 3 border | `1 3 H` | `***` |
| 1 × 3 filled | `1 3 S` | `***` |
| 4 × 1 border | `4 1 H` | `*`<br>`*`<br>`*`<br>`*` |
| 4 × 1 filled | `4 1 S` | `*`<br>`*`<br>`*`<br>`*` |
| 2 × 2 border | `2 2 H` | `**`<br>`**` |
| 2 × 2 filled | `2 2 S` | `**`<br>`**` |
| 3 × 4 filled | `3 4 S` | `****`<br>`****`<br>`****` |

### 113. Sine in radians

Evaluate sin x in radians without a trigonometric library function.

- **Input** One decimal x.
- **Output** Print the result with absolute error at most 10⁻⁵.
- **Constraints** −1000 ≤ x ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0` | `0` |
| **Negative** | `-1.57` | `-1` |
| **Large angle** | `1000` | `0.82688` |
| Lower bound | `-1000` | `-0.82688` |
| Near a negative turn | `-6.28` | `0.003185` |
| Near negative pi | `-3.14` | `-0.001593` |
| Small negative | `-0.01` | `-0.01` |
| Small positive | `0.01` | `0.01` |
| One radian | `1` | `0.841471` |
| Near a maximum | `1.57` | `1` |
| Near pi | `3.14` | `0.001593` |
| Near a full turn | `6.28` | `-0.003185` |
| Several half turns | `9.42` | `0.004778` |

## Unit 04. Functions

[Contents](#contents) · [Conventions](#conventions)

### 115. Student average

Report the arithmetic mean of the math and literature marks.

- **Input** A full name on line 1 and two decimal marks on line 2.
- **Output** Print the name on line 1 and the mean on line 2.
- **Constraints** The name has 1 to 50 characters. Both marks lie in [0, 10].

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Min** | `An`<br>`0 0` | `An`<br>`0` |
| **Max** | `Mai Anh`<br>`10 10` | `Mai Anh`<br>`10` |
| **Mixed** | `Bao`<br>`5.5 8` | `Bao`<br>`6.75` |
| Opposite endpoints | `A`<br>`0 10` | `A`<br>`5` |
| Reversed endpoints | `Lee`<br>`10 0` | `Lee`<br>`5` |
| Equal decimals | `Kim`<br>`7.5 7.5` | `Kim`<br>`7.5` |
| Smallest nonzero mark | `Jordan Vu`<br>`0.01 0` | `Jordan Vu`<br>`0.005` |
| Close to ten | `A B C`<br>`9.99 10` | `A B C`<br>`9.995` |
| Unequal integers | `Tam`<br>`4 5` | `Tam`<br>`4.5` |
| Longest name | `MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM`<br>`5 5` | `MMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMMM`<br>`5` |

### 116. First integers

Find the sum of the first n positive integers.

```math
S_n = \sum_{k=1}^{n}k
```

- **Input** One integer n.
- **Output** Print the sum as an exact integer.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `3` |
| **Largest allowed index** | `100000` | `5000050000` |
| The last index is 3 (odd) | `3` | `6` |
| The last index is 4 (even) | `4` | `10` |
| The last index is 5 (odd) | `5` | `15` |
| The last index is 7 (odd) | `7` | `28` |
| The last index is 10 (even) | `10` | `55` |
| The last index is 12 (even) | `12` | `78` |
| The total has 3 decimal digits | `20` | `210` |
| The total has 3 decimal digits | `31` | `496` |
| The total has 4 decimal digits | `50` | `1275` |

### 117. Powers of x

Find the sum of powers from x to xⁿ.

```math
S_n(x) = \sum_{k=1}^{n}x^k
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `10` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `4` |
| Two terms with indices 1 and 2 | `2 2` | `6` |
| Base 3 with 3 terms in the sum | `3 3` | `39` |
| Two terms with indices 1 and 2 | `5 2` | `30` |
| Base 2 with 5 terms in the sum | `2 5` | `62` |
| Base 3 with 6 terms in the sum | `3 6` | `1092` |
| Largest index with x = 1 | `1 60` | `60` |
| Negative base with odd last index 3 | `-1 3` | `-1` |
| Negative base with even last index 4 | `-1 4` | `0` |
| Negative base with odd last index 3 | `-5 3` | `-105` |
| Negative base with even last index 2 | `-2 2` | `2` |
| Largest index with x = 5 | `5 60` | `1084202172485504434007452800869941711425780` |
| Largest index with x = −5 | `-5 60` | `722801448323669622671635200579961140950520` |

### 118. Function versions

Implement exercises 82–113 as separate functions. Run the selected one.

- **Input** An exercise number on line 1, then its complete input.
- **Output** Use the selected exercise’s output format.
- **Constraints** The number is from 82 to 113 inclusive. Its original constraints apply.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Quarter** | `85`<br>`12` | `4` |
| **Prime** | `93`<br>`1` | `0` |
| **Date** | `102`<br>`31 12 2023` | `1 1 2024` |
| First function | `82`<br>`0 1 2` | `2` |
| Sign test | `83`<br>`0 0` | `0` |
| No root | `84`<br>`0 1` | `NONE` |
| Three values | `95`<br>`1 0 -3` | `1 0 3` |
| Descending input | `99`<br>`3 1 2` | `1 2 3` |
| Zero root | `100`<br>`1 -1 0` | `0 1` |
| The century year is divisible by 400 | `101`<br>`2 2000` | `29` |
| Last function | `113`<br>`0` | `0` |

### 119. Primes below n

List all primes strictly below n.

- **Input** One integer n.
- **Output** Print them in ascending order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Minimum** | `1` | `EMPTY` |
| **Boundary** | `4` | `2 3` |
| **Larger** | `17` | `2 3 5 7 11 13` |
| First even limit | `2` | `EMPTY` |
| Small triangular limit | `3` | `2` |
| Odd prime limit | `5` | `2 3` |
| Exact triangular limit | `6` | `2 3 5` |
| Upper limit of 7 | `7` | `2 3 5` |
| Even endpoint | `8` | `2 3 5 7` |
| Odd square | `9` | `2 3 5 7` |
| Two-digit triangular limit | `10` | `2 3 5 7` |
| Just above ten | `11` | `2 3 5 7` |
| Triangular endpoint | `15` | `2 3 5 7 11 13` |
| Square endpoint | `16` | `2 3 5 7 11 13` |

### 120. Nonnegative perfect squares below n

List all nonnegative perfect squares strictly below n.

- **Input** One integer n.
- **Output** Print them in ascending order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Minimum** | `1` | `0` |
| **Boundary** | `4` | `0 1` |
| **Larger** | `17` | `0 1 4 9 16` |
| First even limit | `2` | `0 1` |
| Small triangular limit | `3` | `0 1` |
| Odd prime limit | `5` | `0 1 4` |
| Exact triangular limit | `6` | `0 1 4` |
| Upper limit of 7 | `7` | `0 1 4` |
| Even endpoint | `8` | `0 1 4` |
| Odd square | `9` | `0 1 4` |
| Two-digit triangular limit | `10` | `0 1 4 9` |
| Just above ten | `11` | `0 1 4 9` |
| Triangular endpoint | `15` | `0 1 4 9` |
| Square endpoint | `16` | `0 1 4 9` |

## Unit 05. One-dimensional arrays

[Contents](#contents) · [Conventions](#conventions)

**Array input.** An array has its length n on one line and n space-separated entries on the next. For two arrays, include a separate length for each. Omit the entry line when n = 0.

**Subarrays.** A subarray is a nonempty contiguous block. Its inclusive endpoints l, r satisfy 1 ≤ l ≤ r ≤ n. List intervals by increasing l, then r. Use that same order for ties. A single entry is both strictly increasing and strictly decreasing.

Jump to exercises [122](#122-maximum-value) · [142](#142-minimum-value) · [162](#162-product-of-neighbors) · [182](#182-opposite-sign-neighbors) · [203](#203-tens-digit-five) · [223](#223-prime-count) · [243](#243-prime-value) · [263](#263-order-within-signs) · [283](#283-reverse-the-array) · [303](#303-longest-positive-subarray).

### 122. Maximum value

Find the largest entry.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `2.5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |

### 123. First minimum position

Where does the minimum first occur?

- **Input** One integer array A.
- **Output** Print its position.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`5` | `1` |
| **Tied minimum** | `3`<br>`-1 0 -1` | `1` |
| **Last entry** | `3`<br>`3 1 0` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `2` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 124. Even below 2004

Is any entry even and strictly below 2004?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **2004 itself is excluded** | `1`<br>`2004` | `0` |
| **An even entry is strictly below 2004** | `2`<br>`2002 2005` | `1` |
| **Zero and negative evens are allowed** | `2`<br>`-2 0` | `1` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| At and around the threshold | `3`<br>`2003 2004 2005` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |
| Both sides of the cutoff | `3`<br>`2004 2005 2002` | `1` |

### 125. Primes below 100

Count prime entries below 100.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unit** | `1`<br>`1` | `0` |
| **Around 100** | `2`<br>`97 101` | `1` |
| **A prime occurs at two different positions** | `3`<br>`2 2 99` | `2` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 126. Negative sum

Sum only the negative entries.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-6` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `-2` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-12` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75` |

### 127. Decimal ordering

Sort the array in nondecreasing order.

- **Input** One decimal array A.
- **Output** Print the sorted array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-3 -1.5 -1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `-2 0 1 2.5 2.5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 0 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -4 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 0 2 2 5` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000 10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75 0 0.5 0.5` |

### 128. Read decimals

Read and store the array.

- **Input** One decimal array A.
- **Output** Print the entries unchanged in input order.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-1.5 -3 -1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `2.5 0 -2 2.5 1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000 10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75 0 0.5 0.5` |

### 129. Read integers

Read and store the array.

- **Input** One integer array A.
- **Output** Print the entries unchanged in input order.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `5 0 -2 5 1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 130. Write decimals

Write the array on one line.

- **Input** One decimal array A.
- **Output** Print the entries unchanged in input order.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-1.5 -3 -1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `2.5 0 -2 2.5 1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000 10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75 0 0.5 0.5` |

### 131. Write integers

Write the array on one line.

- **Input** One integer array A.
- **Output** Print the entries unchanged in input order.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `5 0 -2 5 1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 132. Even entries

List all even values.

- **Input** One integer array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `EMPTY` |
| **Only even values occur** | `3`<br>`-2 0 4` | `-2 0 4` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `8 6 4` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 2` |
| Decreasing | `4`<br>`9 8 7 6` | `8 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 2 0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2 4 6 28` |

### 133. Negative positions

List the positions of negative entries.

- **Input** One decimal array A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `EMPTY` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `1 2 3` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `3` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `2` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1 2 3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `EMPTY` |
| Decreasing | `4`<br>`9 8 7 6` | `EMPTY` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-10000 10000` | `1` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `1` |

### 134. Maximum value

Find the largest entry.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `2.5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |

### 135. First positive entry

Find the first positive entry.

- **Input** One decimal array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`0` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`1.5` | `1.5` |
| **More than one entry qualifies** | `4`<br>`-3 0 4 1` | `4` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |

### 136. Last even entry

Find the last even entry.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `-1` |
| **Only even values occur** | `3`<br>`-2 0 4` | `4` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `4` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `28` |

### 137. Smallest entry position

Find the position of the smallest entry.

- **Input** One decimal array A.
- **Output** Print the first minimum position.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `1` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `2` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `2` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-10000 10000` | `1` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `1` |

### 138. First even entry position

Find the position of the first even entry.

- **Input** One integer array A.
- **Output** Print the position, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `-1` |
| **Only even values occur** | `3`<br>`-2 0 4` | `1` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `2` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `3` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `2` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |

### 139. Last perfect number position

Find the position of the last perfect number.

- **Input** One integer array A.
- **Output** Print the position, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No perfect number** | `3`<br>`0 1 -6` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`6` | `1` |
| **Repeated matches** | `4`<br>`28 6 5 28` | `4` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Perfect values on both sides of 256 | `4`<br>`6 28 496 8128` | `4` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `-1` |
| Decreasing | `4`<br>`9 8 7 6` | `4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `5` |

### 140. Smallest positive entry

Find the smallest positive entry.

- **Input** One decimal array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`0` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`1.5` | `1.5` |
| **More than one entry qualifies** | `4`<br>`-3 4 1 1` | `1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |

### 141. Smallest positive entry position

Find the position of the smallest positive entry.

- **Input** One decimal array A.
- **Output** Print the position, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`0` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`1.5` | `1` |
| **More than one entry qualifies** | `4`<br>`-3 4 1 1` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-10000 10000` | `2` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `3` |

### 142. Minimum value

Find the smallest entry.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-3` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `-2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75` |

### 143. First even entry

Find the first even entry.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `-1` |
| **Only even values occur** | `3`<br>`-2 0 4` | `-2` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `8` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `8` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |

### 144. First prime

Find the first prime.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `-1` |
| **2 is the smallest prime** | `1`<br>`2` | `2` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `3` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `97` |

### 145. First perfect number

Find the first perfect number.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No perfect number** | `3`<br>`0 1 -6` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`6` | `6` |
| **Repeated matches** | `4`<br>`28 6 5 28` | `28` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Perfect values on both sides of 256 | `4`<br>`6 28 496 8128` | `6` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `-1` |
| Decreasing | `4`<br>`9 8 7 6` | `6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `6` |

### 146. First negative entry

Find the first negative entry.

- **Input** One decimal array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No negatives** | `1`<br>`0` | `-1` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `-2` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `-1` |
| Decreasing | `4`<br>`9 8 7 6` | `-1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75` |

### 147. Last positive entry

Find the last positive entry.

- **Input** One decimal array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`0` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`1.5` | `1.5` |
| **More than one entry qualifies** | `5`<br>`-3 4 0 1 -1` | `1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |

### 148. Last prime

Find the last prime.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `-1` |
| **2 is the smallest prime** | `1`<br>`2` | `2` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `11` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `101` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `2` |

### 149. Last perfect number

Find the last perfect number.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No perfect number** | `3`<br>`0 1 -6` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`6` | `6` |
| **Repeated matches** | `4`<br>`28 6 5 28` | `28` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Perfect values on both sides of 256 | `4`<br>`6 28 496 8128` | `8128` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `-1` |
| Decreasing | `4`<br>`9 8 7 6` | `6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `28` |

### 150. Largest negative entry

Find the largest negative entry.

- **Input** One decimal array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No negatives** | `1`<br>`0` | `-1` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `-2` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `-1` |
| Decreasing | `4`<br>`9 8 7 6` | `-1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75` |

### 151. Largest prime

Find the largest prime.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `-1` |
| **2 is the smallest prime** | `1`<br>`2` | `2` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `11` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `101` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `101` |

### 152. Smallest perfect number

Find the smallest perfect number.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No perfect number** | `3`<br>`0 1 -6` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`6` | `6` |
| **Repeated matches** | `4`<br>`28 6 5 28` | `6` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Perfect values on both sides of 256 | `4`<br>`6 28 496 8128` | `6` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `-1` |
| Decreasing | `4`<br>`9 8 7 6` | `6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `6` |

### 153. Smallest even entry

Find the smallest even entry.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `-1` |
| **Only even values occur** | `3`<br>`-2 0 4` | `-2` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `4` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |

### 154. Smallest negative entry position

Find the position of the smallest negative entry.

- **Input** One decimal array A.
- **Output** Print the position, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No negatives** | `1`<br>`0` | `-1` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `2` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `3` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `2` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `-1` |
| Decreasing | `4`<br>`9 8 7 6` | `-1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-10000 10000` | `1` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `1` |

### 155. Entry farthest from x

Which entry is farthest from x?

- **Input** One decimal array A. Next line gives a decimal x.
- **Output** Print the first value in case of a tie.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴. −10⁴ ≤ x ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One entry** | `1`<br>`5`<br>`5` | `5` |
| **Tied distance** | `2`<br>`-3 3`<br>`0` | `-3` |
| **Last farthest** | `3`<br>`-1 4.5 9`<br>`2` | `9` |
| One positive entry | `1`<br>`1`<br>`0` | `1` |
| One negative entry | `1`<br>`-1`<br>`1` | `-1` |
| Two zero values | `2`<br>`0 0`<br>`0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`-1` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`-4` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`2` | `0` |
| Decreasing | `4`<br>`9 8 7 6`<br>`8` | `6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`3` | `-3` |
| Both value limits occur | `2`<br>`-10000 10000`<br>`0` | `-10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5`<br>`1` | `-3.75` |

### 156. Entry closest to x

Which entry is closest to x?

- **Input** One decimal array A. Next line gives a decimal x.
- **Output** Print the first value in case of a tie.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴. −10⁴ ≤ x ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`5`<br>`5` | `5` |
| **Tie** | `2`<br>`-3 3`<br>`0` | `-3` |
| **Unequal distances** | `3`<br>`-1 4.5 9`<br>`4` | `4.5` |
| One positive entry | `1`<br>`1`<br>`0` | `1` |
| One negative entry | `1`<br>`-1`<br>`1` | `-1` |
| Two zero values | `2`<br>`0 0`<br>`0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`-1` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`-4` | `-4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`2` | `2` |
| Decreasing | `4`<br>`9 8 7 6`<br>`8` | `8` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`3` | `2` |
| Both value limits occur | `2`<br>`-10000 10000`<br>`0` | `-10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5`<br>`1` | `0.5` |

### 157. Covering interval

Find the shortest closed interval [l, r] containing every entry.

- **Input** One decimal array A.
- **Output** Print l and r.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0 0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-3 -1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `-2 2.5` |
| One positive entry | `1`<br>`1` | `1 1` |
| One negative entry | `1`<br>`-1` | `-1 -1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 3` |
| Decreasing | `4`<br>`9 8 7 6` | `6 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 5` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000 10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75 0.5` |

### 158. Symmetric interval

Find the least x ≥ 0 for which [−x, x] contains every entry.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `3` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `2.5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `3.75` |

### 159. First value above 2003

Find the first value above 2003.

- **Input** One decimal array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`2003` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`2003.01` | `2003.01` |
| **More than one entry qualifies** | `3`<br>`3 2005 2004` | `2005` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| At and around the threshold | `3`<br>`2003 2004 2005` | `2004` |
| Increasing from zero | `4`<br>`0 1 2 3` | `-1` |
| Decreasing | `4`<br>`9 8 7 6` | `-1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-1` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-1` |
| Both sides of the cutoff | `3`<br>`2004 2005 2002` | `2004` |

### 160. Last value between minus one and zero

Find the last value strictly between −1 and 0.

- **Input** One decimal array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Both endpoints are excluded** | `2`<br>`-1 0` | `-1` |
| **One entry is strictly inside** | `1`<br>`-0.5` | `-0.5` |
| **The last matching position is required** | `3`<br>`-0.3 -0.8 1` | `-0.8` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Both endpoints and two interior values | `4`<br>`-1 -0.99 -0.01 0` | `-0.01` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `-1` |
| Decreasing | `4`<br>`9 8 7 6` | `-1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-1` |
| Both value limits occur | `2`<br>`-10000 10000` | `-1` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-1` |

### 161. First value in range

Find the first value in [l, r].

- **Input** One decimal array A. Next line gives decimals l, r.
- **Output** Print the value or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴. −10⁴ ≤ l ≤ r ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Outside** | `1`<br>`1`<br>`2 3` | `-1` |
| **Point interval** | `3`<br>`0 2 2`<br>`2 2` | `2` |
| **Endpoints** | `4`<br>`-2 3 4 7`<br>`-2 4` | `-2` |
| One positive entry | `1`<br>`1`<br>`1 1` | `1` |
| One negative entry | `1`<br>`-1`<br>`-1 0` | `-1` |
| Two zero values | `2`<br>`0 0`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`-1 1` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`-5 -2` | `-4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`6 7` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`1 2` | `1` |
| Decreasing | `4`<br>`9 8 7 6`<br>`5 9` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`-3 0` | `-3` |
| Both value limits occur | `2`<br>`-10000 10000`<br>`-10000 10000` | `-10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5`<br>`0 1` | `0` |

### 162. Product of neighbors

Find the first interior position i that satisfies the equality.

```math
1\lt i\lt n,\qquad a_i=a_{i-1}a_{i+1}
```

- **Input** One decimal array A.
- **Output** Print its position or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No interior** | `2`<br>`1 2` | `-1` |
| **Exact match** | `3`<br>`2 6 3` | `2` |
| **No match** | `3`<br>`2 5 3` | `-1` |
| One positive entry | `1`<br>`1` | `-1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Two matching centers | `4`<br>`1 2 2 1` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `-1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-1` |
| Both value limits occur | `2`<br>`-10000 10000` | `-1` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-1` |

### 163. First nonnegative square

Find the first nonnegative square.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `2`<br>`-1 2` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`0` | `0` |
| **More than one entry qualifies** | `4`<br>`9 2 16 9` | `9` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `-1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |
| Zero and the largest square | `5`<br>`-1 0 1 999999 1000000` | `0` |

### 164. First nonnegative palindrome

Find the first nonnegative palindrome.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `2`<br>`-11 12` | `-1` |
| **Exactly one entry qualifies** | `1`<br>`0` | `0` |
| **More than one entry qualifies** | `3`<br>`23 121 9` | `121` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `55` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 165. First entry with an odd leading digit

Find the first entry with an odd leading digit.

- **Input** One integer array A.
- **Output** Print the value, or −1 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`0` | `-1` |
| **Exactly one entry qualifies** | `3`<br>`-21 11 49` | `11` |
| **More than one entry qualifies** | `4`<br>`123 135 555 -5` | `123` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `55` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 166. First power of two

Find the first power of two present in the array.

- **Input** One integer array A.
- **Output** Print the value, or 0 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `2`<br>`0 -2` | `0` |
| **Exactly one entry qualifies** | `1`<br>`1` | `1` |
| **More than one entry qualifies** | `3`<br>`3 8 2` | `8` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `8` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 167. Largest entry with only odd digits

Find the largest entry with only odd digits.

- **Input** One integer array A.
- **Output** Print the value, or 0 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`0` | `0` |
| **Exactly one entry qualifies** | `3`<br>`-21 11 49` | `11` |
| **More than one entry qualifies** | `4`<br>`123 135 555 -5` | `555` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `151` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 168. Largest power of five

Find the largest power of five present in the array.

- **Input** One integer array A.
- **Output** Print the value, or 0 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `2`<br>`0 10` | `0` |
| **Exactly one entry qualifies** | `1`<br>`1` | `1` |
| **More than one entry qualifies** | `3`<br>`5 125 25` | `125` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 169. Next even integer

Find the smallest even integer strictly above every entry.

- **Input** One integer array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Negative** | `1`<br>`-3` | `-2` |
| **A single zero** | `1`<br>`0` | `2` |
| **Even maximum** | `3`<br>`5 6 4` | `8` |
| One positive entry | `1`<br>`1` | `2` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `2` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `6` |
| Increasing from zero | `4`<br>`0 1 2 3` | `4` |
| Decreasing | `4`<br>`9 8 7 6` | `10` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `6` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000002` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `30` |

### 170. Next prime

Find the smallest prime strictly above every entry.

- **Input** One integer array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Nonpositive** | `2`<br>`-3 0` | `2` |
| **2 is the smallest prime** | `1`<br>`2` | `3` |
| **Composite maximum** | `3`<br>`7 9 4` | `11` |
| One positive entry | `1`<br>`1` | `2` |
| One negative entry | `1`<br>`-1` | `2` |
| Two zero values | `2`<br>`0 0` | `2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `2` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `103` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `7` |
| Increasing from zero | `4`<br>`0 1 2 3` | `5` |
| Decreasing | `4`<br>`9 8 7 6` | `11` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `7` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000003` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `29` |

### 171. Array GCD

Find the nonnegative greatest common divisor of all entries.

- **Input** One integer array A.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 100, −1000 ≤ aᵢ ≤ 1000. The GCD of all zeros is 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **Positive and negative values occur together** | `2`<br>`-6 9` | `3` |
| **Includes zero** | `3`<br>`4 0 8` | `4` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-1000 1000` | `1000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |
| Shared factor with signed inputs | `3`<br>`-21 35 -70` | `7` |

### 172. Array LCM

Find the nonnegative least common multiple of all entries.

- **Input** One integer array A.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 100, −1000 ≤ aᵢ ≤ 1000. The LCM is 0 when any input is 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All zero** | `1`<br>`0` | `0` |
| **Coprime factors** | `2`<br>`-5 7` | `35` |
| **Shared factor** | `3`<br>`4 6 8` | `24` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `12` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `504` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000 1000` | `1000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `84` |
| Shared factor with signed inputs | `3`<br>`-21 35 -70` | `210` |

### 173. Rarest digit

Which of the digits present occurs least often?

- **Input** One integer array A.
- **Output** Print the smallest tied digit.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **Frequency tie** | `2`<br>`12 21` | `1` |
| **Repeated digits** | `3`<br>`-111 20 0` | `2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `6` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 174. Value pairs

List all pairs of values from distinct positions, smaller value first.

- **Input** One decimal array A.
- **Output** Print one sorted pair per line in lexicographic order.
- **Constraints** 3 ≤ n ≤ 200, −10⁴ ≤ aᵢ ≤ 10⁴. All entries differ.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Three entries** | `3`<br>`3 1 2` | `1 2`<br>`1 3`<br>`2 3` |
| **Negative decimal** | `3`<br>`-1.5 0 4` | `-1.5 0`<br>`-1.5 4`<br>`0 4` |
| **Four entries** | `4`<br>`9 1 7 3` | `1 3`<br>`1 7`<br>`1 9`<br>`3 7`<br>`3 9`<br>`7 9` |
| Consecutive values starting at zero | `3`<br>`0 1 2` | `0 1`<br>`0 2`<br>`1 2` |
| Adjacent negatives have the same gap | `3`<br>`-3 -2 -1` | `-3 -2`<br>`-3 -1`<br>`-2 -1` |
| Input order runs from high to low | `3`<br>`3 2 1` | `1 2`<br>`1 3`<br>`2 3` |
| Unequal gaps between sorted values | `4`<br>`1 3 9 12` | `1 3`<br>`1 9`<br>`1 12`<br>`3 9`<br>`3 12`<br>`9 12` |
| The two value limits are equally far from zero | `3`<br>`-10000 0 10000` | `-10000 0`<br>`-10000 10000`<br>`0 10000` |
| Several close pairs appear out of order | `5`<br>`2 6 3 9 8` | `2 3`<br>`2 6`<br>`2 8`<br>`2 9`<br>`3 6`<br>`3 8`<br>`3 9`<br>`6 8`<br>`6 9`<br>`8 9` |
| Negative and nonnegative values interleave | `4`<br>`-3 1 -2 0` | `-3 -2`<br>`-3 0`<br>`-3 1`<br>`-2 0`<br>`-2 1`<br>`0 1` |
| Equal spacing on both sides of zero | `5`<br>`-4 -2 0 2 4` | `-4 -2`<br>`-4 0`<br>`-4 2`<br>`-4 4`<br>`-2 0`<br>`-2 2`<br>`-2 4`<br>`0 2`<br>`0 4`<br>`2 4` |

### 175. Closest pair

Find the pair from different positions with the smallest absolute difference.

- **Input** One decimal array A.
- **Output** Print the lexicographically first sorted pair.
- **Constraints** 3 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴. All entries differ.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Tie** | `3`<br>`3 1 2` | `1 2` |
| **Negative pair** | `3`<br>`-4 -3.5 2` | `-4 -3.5` |
| **Late closest pair** | `4`<br>`10 0 2 9` | `9 10` |
| Consecutive values starting at zero | `3`<br>`0 1 2` | `0 1` |
| Adjacent negatives have the same gap | `3`<br>`-3 -2 -1` | `-3 -2` |
| Input order runs from high to low | `3`<br>`3 2 1` | `1 2` |
| Unequal gaps between sorted values | `4`<br>`1 3 9 12` | `1 3` |
| The two value limits are equally far from zero | `3`<br>`-10000 0 10000` | `-10000 0` |
| Several close pairs appear out of order | `5`<br>`2 6 3 9 8` | `2 3` |
| Negative and nonnegative values interleave | `4`<br>`-3 1 -2 0` | `-3 -2` |
| Equal spacing on both sides of zero | `5`<br>`-4 -2 0 2 4` | `-4 -2` |

### 176. Negative values

List negative entries.

- **Input** One decimal array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `EMPTY` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-1.5 -3 -1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `-2` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `EMPTY` |
| Decreasing | `4`<br>`9 8 7 6` | `EMPTY` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75` |

### 177. Values in range

List all values in [l, r].

- **Input** One decimal array A. Next line gives decimals l, r.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴. −10⁴ ≤ l ≤ r ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Outside** | `1`<br>`1`<br>`2 3` | `EMPTY` |
| **Point interval** | `3`<br>`0 2 2`<br>`2 2` | `2 2` |
| **Endpoints** | `4`<br>`-2 3 4 7`<br>`-2 4` | `-2 3 4` |
| One positive entry | `1`<br>`1`<br>`1 1` | `1` |
| One negative entry | `1`<br>`-1`<br>`-1 0` | `-1` |
| Two zero values | `2`<br>`0 0`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`-1 1` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`-5 -2` | `-4 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`6 7` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`1 2` | `1 2` |
| Decreasing | `4`<br>`9 8 7 6`<br>`5 9` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`-3 0` | `-3 0` |
| Both value limits occur | `2`<br>`-10000 10000`<br>`-10000 10000` | `-10000 10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5`<br>`0 1` | `0 0.5 0.5` |

### 178. Even values in range

List all even values in [l, r].

- **Input** One integer array A. Next line gives integers l, r.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. −10⁴ ≤ l ≤ r ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Outside** | `1`<br>`1`<br>`2 3` | `EMPTY` |
| **Point interval** | `3`<br>`0 2 2`<br>`2 2` | `2 2` |
| **Endpoints** | `4`<br>`-2 3 4 7`<br>`-2 4` | `-2 4` |
| One positive entry | `1`<br>`1`<br>`1 1` | `EMPTY` |
| One negative entry | `1`<br>`-1`<br>`-1 0` | `EMPTY` |
| Two zero values | `2`<br>`0 0`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`-1 1` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`-5 -2` | `-4 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`6 7` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`1 2` | `2` |
| Decreasing | `4`<br>`9 8 7 6`<br>`5 9` | `8 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`-3 0` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000`<br>`-10000 10000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28`<br>`0 1` | `EMPTY` |

### 179. Above the next absolute value

List the entries that satisfy both conditions.

```math
1\le i\lt n,\qquad a_i\gt\lvert a_{i+1}\rvert
```

- **Input** One decimal array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No successor** | `1`<br>`5` | `EMPTY` |
| **Equal magnitude** | `2`<br>`3 -3` | `EMPTY` |
| **More than one entry qualifies** | `4`<br>`4 -2 6 1` | `4 6` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `EMPTY` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `EMPTY` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-10000 10000` | `EMPTY` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `EMPTY` |

### 180. Between neighbor magnitudes

List the interior entries that satisfy both strict inequalities.

```math
1\lt i\lt n,\qquad \lvert a_{i-1}\rvert\lt a_i\lt \lvert a_{i+1}\rvert
```

- **Input** One decimal array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No interior** | `2`<br>`1 2` | `EMPTY` |
| **Negative neighbors** | `3`<br>`-1 2 -3` | `2` |
| **Equal boundary** | `4`<br>`2 2 3 4` | `3` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `EMPTY` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 2` |
| Decreasing | `4`<br>`9 8 7 6` | `EMPTY` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `EMPTY` |
| Both value limits occur | `2`<br>`-10000 10000` | `EMPTY` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `EMPTY` |

### 181. Adjacent evens

List even entries next to at least one even entry.

- **Input** One integer array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One entry with no neighbors** | `1`<br>`2` | `EMPTY` |
| **Separated** | `3`<br>`2 1 4` | `EMPTY` |
| **Consecutive** | `4`<br>`2 0 4 1` | `2 0 4` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `EMPTY` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `EMPTY` |
| Decreasing | `4`<br>`9 8 7 6` | `EMPTY` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2 4 6 28` |

### 182. Opposite-sign neighbors

List values next to at least one value of the opposite sign.

- **Input** One decimal array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero has no opposite sign** | `1`<br>`0` | `EMPTY` |
| **Zero separates the two signs** | `3`<br>`-2 0 3` | `EMPTY` |
| **Every adjacent pair has opposite signs** | `4`<br>`-1 2 -3 4` | `-1 2 -3 4` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `EMPTY` |
| Decreasing | `4`<br>`9 8 7 6` | `EMPTY` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000 10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `EMPTY` |

### 183. Maximum positions

List the positions of entries equal to the maximum.

- **Input** One decimal array A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `1` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `1 3` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `1 4` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1 2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 2 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `4` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-10000 10000` | `2` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `3 4` |

### 184. Prime positions

List the positions of prime entries.

- **Input** One integer array A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `EMPTY` |
| **2 is the smallest prime** | `1`<br>`2` | `1` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `2 3 4 5` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `EMPTY` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `2 3 7 8` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 2 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3 4` |
| Decreasing | `4`<br>`9 8 7 6` | `3` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1 3 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |

### 185. Square positions

List the positions of nonnegative perfect squares.

- **Input** One integer array A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No squares** | `2`<br>`-1 2` | `EMPTY` |
| **A single zero** | `1`<br>`0` | `1` |
| **Multiple positions** | `4`<br>`9 2 16 9` | `1 3 4` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `1 2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 3` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 2` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `4` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 3` |
| Zero and the largest square | `5`<br>`-1 0 1 999999 1000000` | `2 3 5` |

### 186. First negative matches

List the positions of entries equal to the first negative value.

- **Input** One decimal array A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`0` | `EMPTY` |
| **Exactly one entry qualifies** | `1`<br>`-1` | `1` |
| **More than one entry qualifies** | `3`<br>`-2 -3 -2` | `1 3` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `2` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `EMPTY` |
| Decreasing | `4`<br>`9 8 7 6` | `EMPTY` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-10000 10000` | `1` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `1` |

### 187. Smallest positive matches

List the positions of entries equal to the smallest positive value.

- **Input** One decimal array A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`0` | `EMPTY` |
| **Exactly one entry qualifies** | `1`<br>`3` | `1` |
| **More than one entry qualifies** | `4`<br>`1 -3 1 5` | `1 3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 2 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1 3` |
| Both value limits occur | `2`<br>`-10000 10000` | `2` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `3 4` |

### 188. Largest even matches

List the positions of entries equal to the largest even value.

- **Input** One integer array A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`3` | `EMPTY` |
| **Exactly one entry qualifies** | `1`<br>`0` | `1` |
| **The largest even value occurs twice** | `4`<br>`-4 2 3 2` | `2 4` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `1 2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `3` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `2` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1 3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `5` |

### 189. Odd leading digit values

List entries with an odd leading digit.

- **Input** One integer array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `EMPTY` |
| **Positive and negative values occur together** | `3`<br>`-21 11 49` | `11` |
| **Several digits** | `4`<br>`123 135 555 -5` | `123 135 555 -5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 7` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `55 -105 111 151` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 190. Only odd digits

List entries whose digits are all odd.

- **Input** One integer array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `EMPTY` |
| **Positive and negative values occur together** | `3`<br>`-21 11 49` | `11` |
| **Several digits** | `4`<br>`123 135 555 -5` | `135 555 -5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 7` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `55 111 151` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 191. Local maxima

List strict local maxima.

- **Input** One decimal array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One entry with no neighbors** | `1`<br>`1` | `EMPTY` |
| **Plateau** | `3`<br>`2 2 2` | `EMPTY` |
| **Peaks and dips** | `5`<br>`0 -1 3 1 0` | `0 3` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 2 5` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `EMPTY` |
| Alternating strict peaks and valleys | `5`<br>`3 1 3 1 3` | `3 3 3` |
| Two plateaus | `5`<br>`-1 -1 2 2 -1` | `EMPTY` |

### 192. Even leading digit values

List entries with an even leading digit.

- **Input** One integer array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **Positive and negative values occur together** | `3`<br>`-21 11 49` | `-21 49` |
| **Several digits** | `4`<br>`123 135 555 -5` | `EMPTY` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 2` |
| Decreasing | `4`<br>`9 8 7 6` | `8 6` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `22` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2 4 6 28` |

### 193. Powers of three

List entries of the form 3ᵏ for integer k ≥ 0.

- **Input** One integer array A.
- **Output** Print the matching values in input order, or 0 if absent.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `2`<br>`0 -3` | `0` |
| **Exactly one entry qualifies** | `1`<br>`1` | `1` |
| **More than one entry qualifies** | `4`<br>`3 9 10 27` | `3 9 27` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 194. All closest pairs

Find all distinct value pairs from different positions with the smallest absolute difference.

- **Input** One integer array A.
- **Output** Print one sorted pair per line in lexicographic order.
- **Constraints** 3 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one value occurs twice** | `3`<br>`1 1 2` | `1 1` |
| **Several different pairs tie** | `4`<br>`-1 0 1 2` | `-1 0`<br>`0 1`<br>`1 2` |
| **Two values each give a zero gap** | `4`<br>`7 7 8 8` | `7 7`<br>`8 8` |
| Consecutive values starting at zero | `3`<br>`0 1 2` | `0 1`<br>`1 2` |
| Adjacent negatives have the same gap | `3`<br>`-3 -2 -1` | `-3 -2`<br>`-2 -1` |
| Input order runs from high to low | `3`<br>`3 2 1` | `1 2`<br>`2 3` |
| Unequal gaps between sorted values | `4`<br>`1 3 9 12` | `1 3` |
| The two value limits are equally far from zero | `3`<br>`-10000 0 10000` | `-10000 0`<br>`0 10000` |
| Several close pairs appear out of order | `5`<br>`2 6 3 9 8` | `2 3`<br>`8 9` |
| Negative and nonnegative values interleave | `4`<br>`-3 1 -2 0` | `-3 -2`<br>`0 1` |
| Equal spacing on both sides of zero | `5`<br>`-4 -2 0 2 4` | `-4 -2`<br>`-2 0`<br>`0 2`<br>`2 4` |
| All three values are identical | `3`<br>`1 1 1` | `1 1` |

### 196. Negative integer values

List negative entries.

- **Input** One integer array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `EMPTY` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `-2` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `EMPTY` |
| Decreasing | `4`<br>`9 8 7 6` | `EMPTY` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `EMPTY` |

### 197. Odd leading digit values

List entries with an odd leading digit.

- **Input** One integer array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `EMPTY` |
| **Positive and negative values occur together** | `3`<br>`-21 11 49` | `11` |
| **Several digits** | `4`<br>`123 135 555 -5` | `123 135 555 -5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 7` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `55 -105 111 151` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 198. Maximum positions

List the positions of entries equal to the maximum.

- **Input** One decimal array A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `1` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `1 3` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `1 4` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1 2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 2 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `4` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-10000 10000` | `2` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `3 4` |

### 199. Prime positions

List the positions of prime entries.

- **Input** One integer array A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `EMPTY` |
| **2 is the smallest prime** | `1`<br>`2` | `1` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `2 3 4 5` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `EMPTY` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `2 3 7 8` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 2 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3 4` |
| Decreasing | `4`<br>`9 8 7 6` | `3` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1 3 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |

### 200. Array sum

Sum every entry.

- **Input** One integer array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `-7` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `9` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-12` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `15` |
| Increasing from zero | `4`<br>`0 1 2 3` | `6` |
| Decreasing | `4`<br>`9 8 7 6` | `30` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `6` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `41` |

### 201. Positive sum

Sum positive entries.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No entry is strictly positive** | `2`<br>`0 -3` | `0` |
| **One positive entry** | `1`<br>`1.5` | `1.5` |
| **Positive and negative values occur together** | `4`<br>`1 -5 4 16` | `21` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `15` |
| Increasing from zero | `4`<br>`0 1 2 3` | `6` |
| Decreasing | `4`<br>`9 8 7 6` | `30` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `9` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `1` |

### 202. Odd leading digit sum

Sum entries with an odd leading digit.

- **Input** One integer array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **Positive and negative values occur together** | `3`<br>`-21 11 49` | `11` |
| **Several digits** | `4`<br>`123 135 555 -5` | `808` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `15` |
| Increasing from zero | `4`<br>`0 1 2 3` | `4` |
| Decreasing | `4`<br>`9 8 7 6` | `16` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `212` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 203. Tens digit five

Sum entries whose tens digit is 5.

- **Input** One integer array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Single digit** | `1`<br>`5` | `0` |
| **Either sign** | `2`<br>`50 -59` | `-9` |
| **Three digits** | `3`<br>`150 15 55` | `205` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `206` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 204. Above predecessor

Sum entries larger than their immediate predecessor.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No predecessor** | `1`<br>`1` | `0` |
| **Constant** | `2`<br>`2 2` | `0` |
| **Two increases** | `4`<br>`1 3 2 5` | `8` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `6` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `7` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |

### 205. Sum above the next absolute value

Sum the entries that satisfy both conditions.

```math
1\le i\lt n,\qquad a_i\gt\lvert a_{i+1}\rvert
```

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No successor** | `1`<br>`5` | `0` |
| **Equal magnitude** | `2`<br>`3 -3` | `0` |
| **More than one entry qualifies** | `4`<br>`4 -2 6 1` | `10` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `24` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-10000 10000` | `0` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0` |

### 206. Local maximum sum

Sum strict local maxima.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One entry with no neighbors** | `1`<br>`1` | `0` |
| **Plateau** | `3`<br>`2 2 2` | `0` |
| **Peaks and dips** | `5`<br>`0 -1 3 1 0` | `3` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `9` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0` |
| Alternating strict peaks and valleys | `5`<br>`3 1 3 1 3` | `9` |
| Two plateaus | `5`<br>`-1 -1 2 2 -1` | `0` |

### 207. Local extremum sum

Sum strict local maxima and minima.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One entry with no neighbors** | `1`<br>`1` | `0` |
| **Plateau** | `3`<br>`2 2 2` | `0` |
| **Peaks and dips** | `5`<br>`0 -1 3 1 0` | `2` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-12` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `15` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `6` |
| Both value limits occur | `2`<br>`-10000 10000` | `0` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75` |
| Alternating strict peaks and valleys | `5`<br>`3 1 3 1 3` | `11` |
| Two plateaus | `5`<br>`-1 -1 2 2 -1` | `-1` |

### 208. Square sum

Sum nonnegative perfect squares.

- **Input** One integer array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No squares** | `2`<br>`-1 2` | `0` |
| **A single zero** | `1`<br>`0` | `0` |
| **Repeated squares** | `4`<br>`9 2 16 9` | `34` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `5` |
| Zero and the largest square | `5`<br>`-1 0 1 999999 1000000` | `1000001` |

### 209. Palindrome sum

Sum nonnegative palindromes.

- **Input** One integer array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **Negative excluded** | `2`<br>`12 -11` | `0` |
| **All palindromes** | `3`<br>`101 44 6` | `151` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `15` |
| Increasing from zero | `4`<br>`0 1 2 3` | `6` |
| Decreasing | `4`<br>`9 8 7 6` | `30` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `339` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `13` |

### 210. Even leading digit sum

Sum entries with an even leading digit.

- **Input** One integer array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **Positive and negative values occur together** | `3`<br>`-21 11 49` | `28` |
| **Several digits** | `4`<br>`123 135 555 -5` | `0` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-12` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `14` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `22` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `40` |

### 211. Prime average

Find the arithmetic mean of prime entries. Let v₁, …, vₖ be the k selected entries. The formula applies when k > 0.

```math
A=\frac{1}{k}\sum_{j=1}^{k}v_j
```

- **Input** One integer array A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `NONE` |
| **2 is the smallest prime** | `1`<br>`2` | `2` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `4.75` |
| One positive entry | `1`<br>`1` | `NONE` |
| One negative entry | `1`<br>`-1` | `NONE` |
| Two zero values | `2`<br>`0 0` | `NONE` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `NONE` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `50.75` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2.5` |
| Decreasing | `4`<br>`9 8 7 6` | `7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `NONE` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `74.25` |

### 212. Positive average

Find the arithmetic mean of positive entries. Let v₁, …, vₖ be the k selected entries. The formula applies when k > 0.

```math
A=\frac{1}{k}\sum_{j=1}^{k}v_j
```

- **Input** One decimal array A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No entry is strictly positive** | `2`<br>`0 -3` | `NONE` |
| **One positive entry** | `1`<br>`1.5` | `1.5` |
| **Positive and negative values occur together** | `4`<br>`1 -5 4 16` | `7` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `NONE` |
| Two zero values | `2`<br>`0 0` | `NONE` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `NONE` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `7.5` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `3` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |

### 213. Mean above x

Find the arithmetic mean of values strictly above x. Let v₁, …, vₖ be the k selected entries. The formula applies when k > 0.

```math
A=\frac{1}{k}\sum_{j=1}^{k}v_j
```

- **Input** One decimal array A. Next line gives a decimal x.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴. −10⁴ ≤ x ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Equality with x does not qualify** | `1`<br>`0`<br>`0` | `NONE` |
| **Only one entry exceeds x** | `2`<br>`1 2`<br>`1` | `2` |
| **Several entries exceed x** | `3`<br>`2 3 -1`<br>`-1` | `2.5` |
| One positive entry | `1`<br>`1`<br>`0` | `1` |
| One negative entry | `1`<br>`-1`<br>`1` | `NONE` |
| Two zero values | `2`<br>`0 0`<br>`0` | `NONE` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`-1` | `0.5` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`-4` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`5` | `NONE` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`2` | `3` |
| Decreasing | `4`<br>`9 8 7 6`<br>`8` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`3` | `5` |
| Both value limits occur | `2`<br>`-10000 10000`<br>`0` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5`<br>`1` | `NONE` |

### 214. Positive geometric mean

Find the geometric mean of positive entries. Let v₁, …, vₖ be the k selected entries. The formula applies when k > 0.

```math
G=\sqrt[k]{\prod_{j=1}^{k}v_j}
```

- **Input** One decimal array A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **There are no positive factors** | `2`<br>`0 -3` | `NONE` |
| **A single positive entry remains** | `1`<br>`1.5` | `1.5` |
| **The negative entry is excluded** | `4`<br>`1 -5 4 16` | `4` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `NONE` |
| Two zero values | `2`<br>`0 0` | `NONE` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `NONE` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1.817121` |
| Decreasing | `4`<br>`9 8 7 6` | `7.415586` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2.714418` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |

### 215. Mean pair distance

Find the mean absolute difference over all pairs of distinct positions i < j.

```math
D=\frac{\sum_{1\le i\lt j\le n}\lvert a_i-a_j\rvert}{\binom{n}{2}}
```

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 2 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The same value occurs more than once** | `2`<br>`1 1` | `0` |
| **Opposite signs** | `2`<br>`-3 4` | `7` |
| **Uneven gaps** | `3`<br>`1 2 5` | `2.666667` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1.333333` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `2.666667` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1.666667` |
| Decreasing | `4`<br>`9 8 7 6` | `1.666667` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `3.6` |
| Both value limits occur | `2`<br>`-10000 10000` | `20000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `2.208333` |

### 216. Even count

Count all even values, including zero.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `0` |
| **Only even values occur** | `3`<br>`-2 0 4` | `3` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `3` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `2` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `4` |

### 217. Positive multiples of seven

Count positive multiples of 7.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **Opposite signs** | `2`<br>`-7 7` | `1` |
| **Repeated multiple** | `3`<br>`14 14 3` | `2` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 218. Palindrome count

Count nonnegative palindromes.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `1` |
| **Negative excluded** | `2`<br>`12 -11` | `0` |
| **All palindromes** | `3`<br>`101 44 6` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `2` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `4` |
| Decreasing | `4`<br>`9 8 7 6` | `4` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `4` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `4` |

### 219. Target frequency

Count entries equal to x.

- **Input** One integer array A. Next line gives an integer x.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1`<br>`1`<br>`0` | `0` |
| **The array contains a single entry** | `1`<br>`2`<br>`2` | `1` |
| **Repeated** | `3`<br>`0 -1 0`<br>`0` | `2` |
| One negative entry | `1`<br>`-1`<br>`1` | `0` |
| Two zero values | `2`<br>`0 0`<br>`0` | `2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`-1` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`-4` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`5` | `3` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`2` | `1` |
| Decreasing | `4`<br>`9 8 7 6`<br>`8` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`3` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000`<br>`0` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28`<br>`1` | `1` |

### 220. Final digit five

Count entries ending in the digit 5.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **Negative ending** | `1`<br>`-5` | `1` |
| **Mixed endings** | `3`<br>`15 25 52` | `2` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| Different leading and trailing digits | `5`<br>`55 -105 111 22 151` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 221. Compare parity counts

Compare the number of even entries with the number of odd entries.

- **Input** One integer array A.
- **Output** Print −1 if evens outnumber odds, 0 for a tie, or 1 if odds outnumber evens.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Even values outnumber odd values** | `1`<br>`0` | `-1` |
| **Equal counts** | `2`<br>`1 2` | `0` |
| **Odd values outnumber even values** | `3`<br>`1 3 4` | `1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `-1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `-1` |

### 222. Local extremum count

Count strict local maxima and minima.

- **Input** One decimal array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `0` |
| **Plateau** | `3`<br>`2 2 2` | `0` |
| **Peaks and dips** | `5`<br>`0 -1 3 1 0` | `4` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `3` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `2` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-10000 10000` | `2` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `1` |

### 223. Prime count

Count prime entries.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `0` |
| **2 is the smallest prime** | `1`<br>`2` | `1` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `4` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `4` |

### 224. Perfect numbers

Count perfect numbers.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No perfect number** | `3`<br>`0 1 -6` | `0` |
| **Exactly one entry qualifies** | `1`<br>`6` | `1` |
| **Repeated matches** | `4`<br>`28 6 5 28` | `3` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Perfect values on both sides of 256 | `4`<br>`6 28 496 8128` | `4` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |

### 225. Maximum count

Count entries equal to the maximum.

- **Input** One decimal array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `1` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `2` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-10000 10000` | `1` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `2` |

### 226. Adjacent evens

Count adjacent pairs where both are even.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One value** | `1`<br>`2` | `0` |
| **Separated** | `3`<br>`2 3 4` | `0` |
| **Overlapping pairs** | `3`<br>`0 2 4` | `2` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `3` |

### 227. Sign changes

Count adjacent pairs where their signs are opposite.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One entry with no neighbors** | `1`<br>`-1` | `0` |
| **Zero separator** | `3`<br>`-1 0 1` | `0` |
| **Alternating** | `3`<br>`-2 3 -1` | `2` |
| One positive entry | `1`<br>`1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 228. Growing magnitude

Count adjacent pairs where they have the same nonzero sign and the second has greater absolute value.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One entry with no neighbors** | `1`<br>`2` | `0` |
| **Equal magnitudes** | `3`<br>`2 2 0` | `0` |
| **Both signs** | `4`<br>`-2 -3 1 4` | `2` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `4` |

### 229. Distinct count

How many different values occur?

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `1` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `1` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `3` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `4` |
| Decreasing | `4`<br>`9 8 7 6` | `4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `4` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `5` |

### 230. Frequency table

Report each distinct value and its frequency.

- **Input** One integer array A.
- **Output** Print one value and count per line in first-appearance order.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `0 1` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `3 3` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `5 2`<br>`1 2`<br>`2 1` |
| One positive entry | `1`<br>`1` | `1 1` |
| One negative entry | `1`<br>`-1` | `-1 1` |
| Two zero values | `2`<br>`0 0` | `0 2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 1`<br>`-1 1`<br>`0 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 1`<br>`-2 1`<br>`-6 1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1`<br>`1 1`<br>`2 1`<br>`3 1` |
| Decreasing | `4`<br>`9 8 7 6` | `9 1`<br>`8 1`<br>`7 1`<br>`6 1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 2`<br>`-3 1`<br>`0 1`<br>`5 1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1`<br>`1000000 1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 1`<br>`2 1`<br>`4 1`<br>`6 1`<br>`28 1` |

### 231. Values seen exactly once

Which values occur exactly once?

- **Input** One integer array A.
- **Output** Print each selected value once in first-appearance order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `0` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `EMPTY` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 232. Values seen at least twice

Which values occur at least twice?

- **Input** One integer array A.
- **Output** Print each selected value once in first-appearance order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `EMPTY` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `3` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `5 1` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `EMPTY` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `EMPTY` |
| Decreasing | `4`<br>`9 8 7 6` | `EMPTY` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `EMPTY` |

### 233. Frequency table

Report each distinct value and its frequency.

- **Input** One integer array A.
- **Output** Print one value and count per line in first-appearance order.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `0 1` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `3 3` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `5 2`<br>`1 2`<br>`2 1` |
| One positive entry | `1`<br>`1` | `1 1` |
| One negative entry | `1`<br>`-1` | `-1 1` |
| Two zero values | `2`<br>`0 0` | `0 2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 1`<br>`-1 1`<br>`0 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 1`<br>`-2 1`<br>`-6 1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1`<br>`1 1`<br>`2 1`<br>`3 1` |
| Decreasing | `4`<br>`9 8 7 6` | `9 1`<br>`8 1`<br>`7 1`<br>`6 1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 2`<br>`-3 1`<br>`0 1`<br>`5 1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1`<br>`1000000 1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 1`<br>`2 1`<br>`4 1`<br>`6 1`<br>`28 1` |

### 234. Exclusive value count

How many distinct values occur in exactly one array?

- **Input** Two integer arrays A, B, each with its own length.
- **Output** Print the count.
- **Constraints** 1 ≤ n, m ≤ 10⁵, with −10⁶ ≤ v ≤ 10⁶ for each entry v.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Identical** | `1`<br>`1`<br>`1`<br>`1` | `0` |
| **Overlap** | `3`<br>`1 1 2`<br>`2`<br>`2 3` | `2` |
| **Disjoint** | `2`<br>`0 5`<br>`2`<br>`-1 4` | `4` |
| Equal zeros | `1`<br>`0`<br>`1`<br>`0` | `0` |
| Disjoint singletons | `1`<br>`0`<br>`1`<br>`1` | `2` |
| Longer first array | `2`<br>`1 2`<br>`1`<br>`1` | `1` |
| Repeated second value | `1`<br>`1`<br>`2`<br>`1 1` | `0` |
| Interior match | `1`<br>`1`<br>`3`<br>`0 1 2` | `2` |
| Different signs | `2`<br>`-2 -1`<br>`2`<br>`0 1` | `4` |
| Repeated overlaps | `2`<br>`2 2`<br>`3`<br>`2 2 2` | `0` |
| Unequal multiplicities | `3`<br>`0 3 3`<br>`3`<br>`0 0 3` | `0` |
| Interleaved values | `2`<br>`1 5`<br>`2`<br>`2 4` | `4` |
| Identical arrays | `2`<br>`-1 3`<br>`2`<br>`-1 3` | `0` |

### 235. Exclusive values

List distinct values appearing in exactly one array.

- **Input** Two integer arrays A, B, each with its own length.
- **Output** Print in ascending order, or `EMPTY`.
- **Constraints** 1 ≤ n, m ≤ 10⁵, with −10⁶ ≤ v ≤ 10⁶ for each entry v.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Identical** | `1`<br>`1`<br>`1`<br>`1` | `EMPTY` |
| **Overlap** | `3`<br>`1 1 2`<br>`2`<br>`2 3` | `1 3` |
| **Disjoint** | `2`<br>`0 5`<br>`2`<br>`-1 4` | `-1 0 4 5` |
| Equal zeros | `1`<br>`0`<br>`1`<br>`0` | `EMPTY` |
| Disjoint singletons | `1`<br>`0`<br>`1`<br>`1` | `0 1` |
| Longer first array | `2`<br>`1 2`<br>`1`<br>`1` | `2` |
| Repeated second value | `1`<br>`1`<br>`2`<br>`1 1` | `EMPTY` |
| Interior match | `1`<br>`1`<br>`3`<br>`0 1 2` | `0 2` |
| Different signs | `2`<br>`-2 -1`<br>`2`<br>`0 1` | `-2 -1 0 1` |
| Repeated overlaps | `2`<br>`2 2`<br>`3`<br>`2 2 2` | `EMPTY` |
| Unequal multiplicities | `3`<br>`0 3 3`<br>`3`<br>`0 0 3` | `EMPTY` |
| Interleaved values | `2`<br>`1 5`<br>`2`<br>`2 4` | `1 2 4 5` |
| Identical arrays | `2`<br>`-1 3`<br>`2`<br>`-1 3` | `EMPTY` |

### 236. Overlapping matches

Count occurrences of A as a contiguous block in B, including overlaps.

- **Input** Two integer arrays A, B, each with its own length.
- **Output** Print the count.
- **Constraints** 1 ≤ n, m ≤ 1000, with −10⁶ ≤ v ≤ 10⁶ for each entry v.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The pattern cannot fit** | `2`<br>`2 1`<br>`1`<br>`2` | `0` |
| **The pattern fills the whole array** | `2`<br>`1 2`<br>`2`<br>`1 2` | `1` |
| **The two occurrences share a position** | `2`<br>`1 1`<br>`3`<br>`1 1 1` | `2` |
| Equal zeros | `1`<br>`0`<br>`1`<br>`0` | `1` |
| Disjoint singletons | `1`<br>`0`<br>`1`<br>`1` | `0` |
| Longer first array | `2`<br>`1 2`<br>`1`<br>`1` | `0` |
| Repeated second value | `1`<br>`1`<br>`2`<br>`1 1` | `2` |
| Interior match | `1`<br>`1`<br>`3`<br>`0 1 2` | `1` |
| Different signs | `2`<br>`-2 -1`<br>`2`<br>`0 1` | `0` |
| Repeated overlaps | `2`<br>`2 2`<br>`3`<br>`2 2 2` | `2` |
| Unequal multiplicities | `3`<br>`0 3 3`<br>`3`<br>`0 0 3` | `0` |
| Interleaved values | `2`<br>`1 5`<br>`2`<br>`2 4` | `0` |
| Identical arrays | `2`<br>`-1 3`<br>`2`<br>`-1 3` | `1` |
| Matches share one endpoint | `3`<br>`1 2 1`<br>`5`<br>`1 2 1 2 1` | `2` |
| Adjacent nonoverlapping matches | `2`<br>`1 2`<br>`4`<br>`1 2 1 2` | `2` |

### 237. Most frequent entries

Which values share the highest frequency?

- **Input** One integer array A.
- **Output** Print each selected value once in first-appearance order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `0` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `3` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `5 1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 238. Most frequent entries

Which values share the highest frequency?

- **Input** One integer array A.
- **Output** Print each selected value once in first-appearance order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `0` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `3` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `5 1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 239. Distinct primes

How many different prime values occur?

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `0` |
| **2 is the smallest prime** | `1`<br>`2` | `1` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `3` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `3` |

### 240. Zero

Is zero present?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero alone** | `1`<br>`0` | `1` |
| **No matching entry** | `1`<br>`1` | `0` |
| **Interior zero** | `3`<br>`1 0 -1` | `1` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 241. Consecutive zeros

Are two consecutive entries both zero?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Single zero** | `1`<br>`0` | `0` |
| **Separated** | `3`<br>`0 1 0` | `0` |
| **Consecutive** | `3`<br>`1 0 0` | `1` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 242. Even value

Is there an even entry?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `0` |
| **Only even values occur** | `3`<br>`-2 0 4` | `1` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `1` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 243. Prime value

Is there a prime entry?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `0` |
| **2 is the smallest prime** | `1`<br>`2` | `1` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `1` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `1` |

### 244. Large perfect numbers

Is the array free of perfect numbers greater than 256?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Small perfect** | `1`<br>`28` | `1` |
| **An input equals the threshold** | `2`<br>`256 257` | `1` |
| **Large perfect** | `2`<br>`6 496` | `0` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Perfect values on both sides of 256 | `4`<br>`6 28 496 8128` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 245. All even

Are all entries even?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `0` |
| **Only even values occur** | `3`<br>`-2 0 4` | `1` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `0` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 246. Mirror order

Is the array identical when read backward?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`5` | `1` |
| **Even length** | `4`<br>`1 2 2 1` | `1` |
| **Asymmetric** | `3`<br>`1 2 3` | `0` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 247. Odd adjacent sums

Is every adjacent sum odd?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Alternating** | `3`<br>`1 2 3` | `1` |
| **Same parity** | `2`<br>`0 2` | `0` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 248. Increasing sequence

Is the array strictly increasing?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Strict rise** | `3`<br>`1 2 3` | `1` |
| **Tie** | `3`<br>`1 1 2` | `0` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 249. Decreasing sequence

Is the array strictly decreasing?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Strict fall** | `3`<br>`3 2 1` | `1` |
| **Tie** | `3`<br>`2 2 1` | `0` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 250. Arithmetic progression

Does the sequence have a constant difference?

- **Input** One integer array A.
- **Output** Print 1 and the difference, or just 0 if absent. For a singleton use difference 0.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`5` | `1 0` |
| **Negative step** | `3`<br>`5 3 1` | `1 -2` |
| **Uneven steps** | `3`<br>`1 2 4` | `0` |
| One positive entry | `1`<br>`1` | `1 0` |
| One negative entry | `1`<br>`-1` | `1 0` |
| Two zero values | `2`<br>`0 0` | `1 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 1` |
| Decreasing | `4`<br>`9 8 7 6` | `1 -1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1 2000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 251. Constant sequence

Are all entries equal?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `1` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `1` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `0` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 252. Wave

Is every interior entry a strict local maximum or minimum?

- **Input** One integer array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No interior** | `2`<br>`1 1` | `1` |
| **Alternating** | `4`<br>`1 3 1 4` | `1` |
| **Tied neighbors** | `3`<br>`1 2 2` | `0` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |
| Alternating strict peaks and valleys | `5`<br>`3 1 3 1 3` | `1` |
| Two plateaus | `5`<br>`-1 -1 2 2 -1` | `0` |

### 253. Inclusion

Is every distinct entry of A present in B?

- **Input** Two integer arrays A, B, each with its own length.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n, m ≤ 10⁵, with −10⁶ ≤ v ≤ 10⁶ for each entry v.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Repeated subset** | `2`<br>`1 1`<br>`1`<br>`1` | `1` |
| **Missing entry** | `2`<br>`1 3`<br>`2`<br>`1 2` | `0` |
| **Proper subset** | `2`<br>`2 1`<br>`3`<br>`1 2 4` | `1` |
| Equal zeros | `1`<br>`0`<br>`1`<br>`0` | `1` |
| Disjoint singletons | `1`<br>`0`<br>`1`<br>`1` | `0` |
| Longer first array | `2`<br>`1 2`<br>`1`<br>`1` | `0` |
| Repeated second value | `1`<br>`1`<br>`2`<br>`1 1` | `1` |
| Interior match | `1`<br>`1`<br>`3`<br>`0 1 2` | `1` |
| Different signs | `2`<br>`-2 -1`<br>`2`<br>`0 1` | `0` |
| Repeated overlaps | `2`<br>`2 2`<br>`3`<br>`2 2 2` | `1` |
| Unequal multiplicities | `3`<br>`0 3 3`<br>`3`<br>`0 0 3` | `1` |
| Interleaved values | `2`<br>`1 5`<br>`2`<br>`2 4` | `0` |
| Identical arrays | `2`<br>`-1 3`<br>`2`<br>`-1 3` | `1` |

### 254. Record highs

Count entries strictly greater than every earlier entry. Include the first.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`7` | `1` |
| **Tied values** | `3`<br>`2 2 2` | `1` |
| **Several records** | `4`<br>`-3 -1 -2 4` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `4` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `5` |

### 255. All entries in nondecreasing order

Sort all entries in nondecreasing order.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `2 2 3 3` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `-4 -2 0 1 3 5` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 0 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -4 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 0 2 2 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 256. All entries in nonincreasing order

Sort all entries in nonincreasing order.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `3 3 2 2` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `5 3 1 0 -2 -4` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 0 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2 -4 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3 2 1 0` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5 2 2 0 -3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `28 6 4 2 1` |

### 257. Odd entries in nondecreasing order

Sort odd entries in nondecreasing order. Keep other positions unchanged.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `3 3 2 2` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `1 -4 3 0 -2 5` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `7 8 9 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 258. Primes in nondecreasing order

Sort primes in nondecreasing order. Keep other positions unchanged.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `1`<br>`1` | `1` |
| **Equal primes** | `2`<br>`3 3` | `3 3` |
| **Fixed composite** | `4`<br>`7 4 3 2` | `2 4 3 7` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `1 2 3 4 9 25 97 101` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `2 97 97 1 -13 101` |

### 259. Perfect numbers in nonincreasing order

Sort perfect numbers in nonincreasing order. Keep other positions unchanged.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matches** | `1`<br>`1` | `1` |
| **Equal perfects** | `2`<br>`6 6` | `6 6` |
| **Fixed nonmatch** | `4`<br>`6 7 28 496` | `496 7 28 6` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Perfect values on both sides of 256 | `4`<br>`6 28 496 8128` | `8128 496 28 6` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 28 6` |

### 260. Same multiset

Is B a permutation of A, including multiplicities?

- **Input** Two integer arrays A, B, each with its own length.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n, m ≤ 10⁵, with −10⁶ ≤ v ≤ 10⁶ for each entry v.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Identical** | `1`<br>`1`<br>`1`<br>`1` | `1` |
| **Wrong counts** | `3`<br>`1 1 2`<br>`3`<br>`1 2 2` | `0` |
| **Reordered** | `3`<br>`3 1 1`<br>`3`<br>`1 3 1` | `1` |
| Equal zeros | `1`<br>`0`<br>`1`<br>`0` | `1` |
| Disjoint singletons | `1`<br>`0`<br>`1`<br>`1` | `0` |
| Longer first array | `2`<br>`1 2`<br>`1`<br>`1` | `0` |
| Repeated second value | `1`<br>`1`<br>`2`<br>`1 1` | `0` |
| Interior match | `1`<br>`1`<br>`3`<br>`0 1 2` | `0` |
| Different signs | `2`<br>`-2 -1`<br>`2`<br>`0 1` | `0` |
| Repeated overlaps | `2`<br>`2 2`<br>`3`<br>`2 2 2` | `0` |
| Unequal multiplicities | `3`<br>`0 3 3`<br>`3`<br>`0 0 3` | `0` |
| Interleaved values | `2`<br>`1 5`<br>`2`<br>`2 4` | `0` |
| Identical arrays | `2`<br>`-1 3`<br>`2`<br>`-1 3` | `1` |

### 261. Positive entries in nondecreasing order

Sort positive entries in nondecreasing order. Keep other positions unchanged.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `2 2 3 3` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `1 -4 3 0 -2 5` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 262. Order within parity

Sort evens and odds separately in ascending order. Keep the parity of each position.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `3 3 2 2` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `1 -4 3 -2 0 5` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -4 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `7 6 9 8` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0 -3 2 2 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 263. Order within signs

Sort positives ascending and negatives descending. Preserve each sign and every zero.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `2 2 3 3` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `1 -2 3 0 -4 5` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2 -4 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 264. Merge in ascending order

Merge both arrays in ascending order, including duplicates.

- **Input** Two integer arrays A, B, each with its own length.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n, m ≤ 10⁵, with −10⁶ ≤ v ≤ 10⁶ for each entry v. Both arrays are nondecreasing.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Equal values** | `1`<br>`1`<br>`1`<br>`1` | `1 1` |
| **Disjoint ranges** | `2`<br>`1 2`<br>`2`<br>`3 4` | `1 2 3 4` |
| **Interleaved** | `3`<br>`-2 1 3`<br>`2`<br>`0 1` | `-2 0 1 1 3` |
| Equal zeros | `1`<br>`0`<br>`1`<br>`0` | `0 0` |
| Disjoint singletons | `1`<br>`0`<br>`1`<br>`1` | `0 1` |
| Longer first array | `2`<br>`1 2`<br>`1`<br>`1` | `1 1 2` |
| Repeated second value | `1`<br>`1`<br>`2`<br>`1 1` | `1 1 1` |
| Interior match | `1`<br>`1`<br>`3`<br>`0 1 2` | `0 1 1 2` |
| Different signs | `2`<br>`-2 -1`<br>`2`<br>`0 1` | `-2 -1 0 1` |
| Repeated overlaps | `2`<br>`2 2`<br>`3`<br>`2 2 2` | `2 2 2 2 2` |
| Unequal multiplicities | `3`<br>`0 3 3`<br>`3`<br>`0 0 3` | `0 0 0 3 3 3` |
| Interleaved values | `2`<br>`1 5`<br>`2`<br>`2 4` | `1 2 4 5` |
| Identical arrays | `2`<br>`-1 3`<br>`2`<br>`-1 3` | `-1 -1 3 3` |

### 265. Descending merge

Merge both arrays in descending order, including duplicates.

- **Input** Two integer arrays A, B, each with its own length.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n, m ≤ 10⁵, with −10⁶ ≤ v ≤ 10⁶ for each entry v. Both arrays are nondecreasing.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Equal values** | `1`<br>`1`<br>`1`<br>`1` | `1 1` |
| **Disjoint ranges** | `2`<br>`1 2`<br>`2`<br>`3 4` | `4 3 2 1` |
| **Interleaved** | `3`<br>`-2 1 3`<br>`2`<br>`0 1` | `3 1 1 0 -2` |
| Equal zeros | `1`<br>`0`<br>`1`<br>`0` | `0 0` |
| Disjoint singletons | `1`<br>`0`<br>`1`<br>`1` | `1 0` |
| Longer first array | `2`<br>`1 2`<br>`1`<br>`1` | `2 1 1` |
| Repeated second value | `1`<br>`1`<br>`2`<br>`1 1` | `1 1 1` |
| Interior match | `1`<br>`1`<br>`3`<br>`0 1 2` | `2 1 1 0` |
| Different signs | `2`<br>`-2 -1`<br>`2`<br>`0 1` | `1 0 -1 -2` |
| Repeated overlaps | `2`<br>`2 2`<br>`3`<br>`2 2 2` | `2 2 2 2 2` |
| Unequal multiplicities | `3`<br>`0 3 3`<br>`3`<br>`0 0 3` | `3 3 3 0 0 0` |
| Interleaved values | `2`<br>`1 5`<br>`2`<br>`2 4` | `5 4 2 1` |
| Identical arrays | `2`<br>`-1 3`<br>`2`<br>`-1 3` | `3 3 -1 -1` |

### 266. Insert at a position

Insert x into position k of the new array.

- **Input** One integer array A. Next line gives integers k, x.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. 1 ≤ k ≤ n + 1, −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Front** | `1`<br>`1`<br>`1 9` | `9 1` |
| **Append** | `2`<br>`1 2`<br>`3 5` | `1 2 5` |
| **Middle** | `2`<br>`1 3`<br>`2 2` | `1 2 3` |
| One positive entry | `1`<br>`1`<br>`1 -2` | `-2 1` |
| One negative entry | `1`<br>`-1`<br>`2 -1` | `-1 -1` |
| Two zero values | `2`<br>`0 0`<br>`2 0` | `0 0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`1 1` | `1 1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`4 2` | `-4 -2 -6 2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`2 3` | `5 3 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`1 4` | `4 0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6`<br>`5 5` | `9 8 7 6 5` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`2 6` | `2 6 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000`<br>`1 7` | `7 -1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28`<br>`6 8` | `1 2 4 6 28 8` |

### 267. Maintain descending order

Insert the values one at a time. After each insertion the array must be in nonincreasing order.

- **Input** One integer array A.
- **Output** Print the array after the last insertion.
- **Constraints** 1 ≤ n ≤ 3000, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `3 3 2 2` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `5 3 1 0 -2 -4` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 0 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2 -4 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3 2 1 0` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5 2 2 0 -3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `28 6 4 2 1` |
| Separated duplicates and a singleton | `7`<br>`7 -4 7 0 -4 0 3` | `7 7 3 0 0 -4 -4` |

### 268. Parity flags

Replace each even value with 0 and each odd value with 1.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `1` |
| **Only even values occur** | `3`<br>`-2 0 4` | `0 0 0` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `1 0 1 0 0` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0 0 0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 1 1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 0 1` |
| Decreasing | `4`<br>`9 8 7 6` | `1 0 1 0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0 1 0 0 1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0 0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 0 0 0 0` |

### 269. Sorted insertion

Insert x into the nondecreasing array and preserve its order.

- **Input** One integer array A. Next line gives an integer x.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. Input is nondecreasing. −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **New first entry** | `1`<br>`2`<br>`1` | `1 2` |
| **New last entry** | `2`<br>`1 2`<br>`3` | `1 2 3` |
| **Another copy of an existing value** | `3`<br>`1 2 2`<br>`2` | `1 2 2 2` |
| New first entry | `1`<br>`1`<br>`0` | `0 1` |
| New last entry | `1`<br>`-1`<br>`1` | `-1 1` |
| Another copy of an existing value | `2`<br>`0 0`<br>`0` | `0 0 0` |
| Another copy of an existing value | `3`<br>`-1 0 1`<br>`-1` | `-1 -1 0 1` |
| Another copy of an existing value | `3`<br>`-6 -4 -2`<br>`-4` | `-6 -4 -4 -2` |
| Another copy of an existing value | `3`<br>`5 5 5`<br>`5` | `5 5 5 5` |
| Another copy of an existing value | `4`<br>`0 1 2 3`<br>`2` | `0 1 2 2 3` |
| Another copy of an existing value | `4`<br>`6 7 8 9`<br>`8` | `6 7 8 8 9` |
| New entry between two values | `5`<br>`-3 0 2 2 5`<br>`3` | `-3 0 2 2 3 5` |
| New entry between two values | `2`<br>`-1000000 1000000`<br>`0` | `-1000000 0 1000000` |
| Another copy of an existing value | `5`<br>`1 2 4 6 28`<br>`1` | `1 1 2 4 6 28` |

### 270. Maintain ascending order

Insert the values one at a time. After each insertion the array must be in nondecreasing order.

- **Input** One integer array A.
- **Output** Print the array after the last insertion.
- **Constraints** 1 ≤ n ≤ 3000, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `2 2 3 3` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `-4 -2 0 1 3 5` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 0 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -4 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 0 2 2 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |
| Separated duplicates and a singleton | `7`<br>`7 -4 7 0 -4 0 3` | `-4 -4 0 0 3 7 7` |

### 271. Delete by position

Remove the entry at k.

- **Input** One integer array A. Next line gives integer k.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`5`<br>`1` | `EMPTY` |
| **First** | `3`<br>`1 2 3`<br>`1` | `2 3` |
| **Last** | `3`<br>`1 2 3`<br>`3` | `1 2` |
| One positive entry | `1`<br>`1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1`<br>`1` | `EMPTY` |
| Two zero values | `2`<br>`0 0`<br>`2` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`1` | `-1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`3` | `-4 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`1` | `5 5` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`4` | `0 1 2` |
| Decreasing | `4`<br>`9 8 7 6`<br>`1` | `8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`5` | `2 -3 2 0` |
| Both value limits occur | `2`<br>`-1000000 1000000`<br>`1` | `1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28`<br>`5` | `1 2 4 6` |

### 272. Remove maximum values

Remove all maximum values.

- **Input** One decimal array A.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `EMPTY` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-3` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `0 -2 1` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2` |
| Decreasing | `4`<br>`9 8 7 6` | `8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75 0` |

### 273. Remove negative values

Remove all negative values.

- **Input** One integer array A.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `EMPTY` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `5 0 5 1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 274. Remove even values

Remove all even values.

- **Input** One integer array A.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `3` |
| **Only even values occur** | `3`<br>`-2 0 4` | `EMPTY` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `9 7` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 275. Remove perfect squares

Remove all perfect squares.

- **Input** One integer array A.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No squares** | `2`<br>`-1 2` | `-1 2` |
| **A single zero** | `1`<br>`0` | `EMPTY` |
| **Repeated squares** | `4`<br>`9 2 16 9` | `2` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2 6 28` |
| Zero and the largest square | `5`<br>`-1 0 1 999999 1000000` | `-1 999999` |

### 276. Remove x

Delete every occurrence of x.

- **Input** One integer array A. Next line gives an integer x.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1`<br>`1` | `EMPTY` |
| **No matching entry** | `2`<br>`1 3`<br>`2` | `1 3` |
| **Repeated** | `3`<br>`2 2 3`<br>`2` | `3` |
| One positive entry | `1`<br>`1`<br>`0` | `1` |
| One negative entry | `1`<br>`-1`<br>`1` | `-1` |
| Two zero values | `2`<br>`0 0`<br>`0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`-1` | `1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`-4` | `-2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`2` | `0 1 3` |
| Decreasing | `4`<br>`9 8 7 6`<br>`8` | `9 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`3` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000`<br>`0` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28`<br>`1` | `2 4 6 28` |

### 277. Remove prime values

Remove all prime values.

- **Input** One integer array A.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `1 0 -2` |
| **One prime** | `1`<br>`2` | `EMPTY` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `4 9` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `1 4 9 25` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 4 6 28` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `1 -13` |

### 278. Keep first occurrences

Keep only the first occurrence of each value.

- **Input** One integer array A.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `0` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `3` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `5 1 2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |
| Separated duplicates and a singleton | `7`<br>`7 -4 7 0 -4 0 3` | `7 -4 0 3` |

### 279. Remove all repeats

Delete every occurrence of values that occur more than once.

- **Input** One integer array A.
- **Output** Print the remaining entries in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `0` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `EMPTY` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |
| Separated duplicates and a singleton | `7`<br>`7 -4 7 0 -4 0 3` | `3` |

### 280. Ones first

Put ones first. Preserve order within each group.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **All ones** | `3`<br>`1 1 1` | `1 1 1` |
| **Mixed values** | `7`<br>`3 0 4 1 -6 0 5` | `1 3 0 4 -6 0 5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 0 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 281. Evens, zeros and odds

Put nonzero evens first, then zeros, then odds. Preserve order within each group.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **All ones** | `3`<br>`1 1 1` | `1 1 1` |
| **Mixed values** | `7`<br>`3 0 4 1 -6 0 5` | `4 -6 0 0 3 1 5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0 1 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2 0 1 3` |
| Decreasing | `4`<br>`9 8 7 6` | `8 6 9 7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 2 0 -3 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2 4 6 28 1` |

### 282. Multiples of three first

Put multiples of 3 first. Preserve order within each group.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **All ones** | `3`<br>`1 1 1` | `1 1 1` |
| **Mixed values** | `7`<br>`3 0 4 1 -6 0 5` | `3 0 -6 0 4 1 5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0 1 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -4 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 3 1 2` |
| Decreasing | `4`<br>`9 8 7 6` | `9 6 8 7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 0 2 2 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `6 1 2 4 28` |

### 283. Reverse the array

Reverse the order of every entry.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `2 2 3 3` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `1 -2 0 3 -4 5` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0 -1 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -2 -4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3 2 1 0` |
| Decreasing | `4`<br>`9 8 7 6` | `6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5 0 2 -3 2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `28 6 4 2 1` |

### 284. Reverse even entries

Reverse the even entries within their original slots. Other positions stay fixed.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `3 3 2 2` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `5 -2 3 0 -4 1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -2 -4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2 1 0 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 6 7 8` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0 -3 2 2 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 28 6 4 2` |

### 285. Reverse positive entries

Reverse the positive entries within their original slots. Other positions stay fixed.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `2 2 3 3` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `1 -4 3 0 -2 5` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 3 2 1` |
| Decreasing | `4`<br>`9 8 7 6` | `6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5 -3 2 0 2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `28 6 4 2 1` |

### 286. Rotate left

Rotate the array left by k places.

- **Input** One integer array A. Next line gives integer k.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. 0 ≤ k ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The day offset is zero** | `2`<br>`1 2`<br>`0` | `1 2` |
| **Full turn** | `2`<br>`1 2`<br>`2` | `1 2` |
| **More than length** | `3`<br>`1 2 3`<br>`4` | `2 3 1` |
| One positive, shift 0 | `1`<br>`1`<br>`0` | `1` |
| One negative, shift 1 | `1`<br>`-1`<br>`1` | `-1` |
| Two zeros, shift 3 | `2`<br>`0 0`<br>`3` | `0 0` |
| Three signs, shift 3 | `3`<br>`1 -1 0`<br>`3` | `1 -1 0` |
| Negative evens, shift 4 | `3`<br>`-4 -2 -6`<br>`4` | `-2 -6 -4` |
| Equal odd entries, shift 1000000000 | `3`<br>`5 5 5`<br>`1000000000` | `5 5 5` |
| Increasing from zero, shift 2 | `4`<br>`0 1 2 3`<br>`2` | `2 3 0 1` |
| Decreasing, shift 1 | `4`<br>`9 8 7 6`<br>`1` | `8 7 6 9` |
| Repeated nonadjacent value, shift 5 | `5`<br>`2 -3 2 0 5`<br>`5` | `2 -3 2 0 5` |
| Value limits, shift 4 | `2`<br>`-1000000 1000000`<br>`4` | `-1000000 1000000` |
| Mixed number properties, shift 3 | `5`<br>`1 2 4 6 28`<br>`3` | `6 28 1 2 4` |

### 287. Rotate right

Rotate the array right by k places.

- **Input** One integer array A. Next line gives integer k.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. 0 ≤ k ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The day offset is zero** | `2`<br>`1 2`<br>`0` | `1 2` |
| **Full turn** | `2`<br>`1 2`<br>`2` | `1 2` |
| **More than length** | `3`<br>`1 2 3`<br>`4` | `3 1 2` |
| One positive, shift 0 | `1`<br>`1`<br>`0` | `1` |
| One negative, shift 1 | `1`<br>`-1`<br>`1` | `-1` |
| Two zeros, shift 3 | `2`<br>`0 0`<br>`3` | `0 0` |
| Three signs, shift 3 | `3`<br>`1 -1 0`<br>`3` | `1 -1 0` |
| Negative evens, shift 4 | `3`<br>`-4 -2 -6`<br>`4` | `-6 -4 -2` |
| Equal odd entries, shift 1000000000 | `3`<br>`5 5 5`<br>`1000000000` | `5 5 5` |
| Increasing from zero, shift 2 | `4`<br>`0 1 2 3`<br>`2` | `2 3 0 1` |
| Decreasing, shift 1 | `4`<br>`9 8 7 6`<br>`1` | `6 9 8 7` |
| Repeated nonadjacent value, shift 5 | `5`<br>`2 -3 2 0 5`<br>`5` | `2 -3 2 0 5` |
| Value limits, shift 4 | `2`<br>`-1000000 1000000`<br>`4` | `-1000000 1000000` |
| Mixed number properties, shift 3 | `5`<br>`1 2 4 6 28`<br>`3` | `4 6 28 1 2` |

### 288. Parity colors

Label even numbers yellow and odd numbers white.

- **Input** One integer array A.
- **Output** Prefix every even entry with `Y:` and every odd entry with `W:`. Keep the input order.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `W:3` |
| **Only even values occur** | `3`<br>`-2 0 4` | `Y:-2 Y:0 Y:4` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `W:9 Y:8 W:7 Y:6 Y:4` |
| One positive entry | `1`<br>`1` | `W:1` |
| One negative entry | `1`<br>`-1` | `W:-1` |
| Two zero values | `2`<br>`0 0` | `Y:0 Y:0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `W:1 W:-1 Y:0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `Y:-4 Y:-2 Y:-6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `W:5 W:5 W:5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `Y:0 W:1 Y:2 W:3` |
| Decreasing | `4`<br>`9 8 7 6` | `W:9 Y:8 W:7 Y:6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `Y:2 W:-3 Y:2 Y:0 W:5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `Y:-1000000 Y:1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `W:1 Y:2 Y:4 Y:6 Y:28` |

### 289. Two parity rows

Separate even and odd values while preserving their order.

- **Input** One integer array A.
- **Output** Print evens on line 1 and odds on line 2. Use `EMPTY` for an empty row.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `EMPTY`<br>`3` |
| **Only even values occur** | `3`<br>`-2 0 4` | `-2 0 4`<br>`EMPTY` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `8 6 4`<br>`9 7` |
| One positive entry | `1`<br>`1` | `EMPTY`<br>`1` |
| One negative entry | `1`<br>`-1` | `EMPTY`<br>`-1` |
| Two zero values | `2`<br>`0 0` | `0 0`<br>`EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0`<br>`1 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6`<br>`EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY`<br>`5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 2`<br>`1 3` |
| Decreasing | `4`<br>`9 8 7 6` | `8 6`<br>`9 7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 2 0`<br>`-3 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000`<br>`EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2 4 6 28`<br>`1` |

### 290. Reverse even and odd entries

Reverse the even and odd entries separately in their original slots.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `1` |
| **Equal entries occupy different positions** | `4`<br>`3 3 2 2` | `3 3 2 2` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `1 -2 3 0 -4 5` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -2 -4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2 3 0 1` |
| Decreasing | `4`<br>`9 8 7 6` | `7 6 9 8` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0 5 2 2 -3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 28 6 4 2` |
| Separated duplicates and a singleton | `7`<br>`7 -4 7 0 -4 0 3` | `3 0 7 -4 0 -4 7` |

### 291. Swap the extremes

Exchange every minimum with the maximum and vice versa.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`0` | `0` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `3 3 3` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `1 5 5 1 2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -6 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3 1 2 0` |
| Decreasing | `4`<br>`9 8 7 6` | `6 8 7 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 5 2 0 -3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `28 2 4 6 1` |
| Separated duplicates and a singleton | `7`<br>`7 -4 7 0 -4 0 3` | `-4 7 -4 0 7 0 3` |

### 292. Nearest integers

Round each entry to the nearest integer, breaking half ties away from zero.

- **Input** One decimal array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero remains zero** | `1`<br>`0` | `0` |
| **Exact halves round away from zero** | `2`<br>`-1.5 1.5` | `-2 2` |
| **Values on opposite sides of a half** | `3`<br>`1.49 -1.51 2` | `1 -2 2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000 10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-4 0 1 1` |
| Both sides of the half-unit ties | `7`<br>`-0.51 -0.5 -0.49 0 0.49 0.5 0.51` | `-1 -1 0 0 0 1 1` |

### 293. All subarrays

List nonempty subarrays.

- **Input** One integer array A.
- **Output** Print one pair l, r per line, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 100, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`2` | `1 1` |
| **The same value occurs more than once** | `2`<br>`1 1` | `1 1`<br>`1 2`<br>`2 2` |
| **Three entries** | `3`<br>`3 1 2` | `1 1`<br>`1 2`<br>`1 3`<br>`2 2`<br>`2 3`<br>`3 3` |
| One positive entry | `1`<br>`1` | `1 1` |
| One negative entry | `1`<br>`-1` | `1 1` |
| Two zero values | `2`<br>`0 0` | `1 1`<br>`1 2`<br>`2 2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 1`<br>`1 2`<br>`1 3`<br>`2 2`<br>`2 3`<br>`3 3` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1 1`<br>`1 2`<br>`1 3`<br>`2 2`<br>`2 3`<br>`3 3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 1`<br>`1 2`<br>`1 3`<br>`2 2`<br>`2 3`<br>`3 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 1`<br>`1 2`<br>`1 3`<br>`1 4`<br>`2 2`<br>`2 3`<br>`2 4`<br>`3 3`<br>`3 4`<br>`4 4` |
| Decreasing | `4`<br>`9 8 7 6` | `1 1`<br>`1 2`<br>`1 3`<br>`1 4`<br>`2 2`<br>`2 3`<br>`2 4`<br>`3 3`<br>`3 4`<br>`4 4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1 1`<br>`1 2`<br>`1 3`<br>`1 4`<br>`1 5`<br>`2 2`<br>`2 3`<br>`2 4`<br>`2 5`<br>`3 3`<br>`3 4`<br>`3 5`<br>`4 4`<br>`4 5`<br>`5 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1 1`<br>`1 2`<br>`2 2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 1`<br>`1 2`<br>`1 3`<br>`1 4`<br>`1 5`<br>`2 2`<br>`2 3`<br>`2 4`<br>`2 5`<br>`3 3`<br>`3 4`<br>`3 5`<br>`4 4`<br>`4 5`<br>`5 5` |

### 294. At least three

List subarrays of length at least 3.

- **Input** One integer array A.
- **Output** Print one pair l, r per line, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 100, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Too short** | `2`<br>`1 2` | `EMPTY` |
| **Exactly three** | `3`<br>`3 2 1` | `1 3` |
| **Overlapping** | `4`<br>`1 1 2 4` | `1 3`<br>`1 4`<br>`2 4` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 3` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1 3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 3`<br>`1 4`<br>`2 4` |
| Decreasing | `4`<br>`9 8 7 6` | `1 3`<br>`1 4`<br>`2 4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1 3`<br>`1 4`<br>`1 5`<br>`2 4`<br>`2 5`<br>`3 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 3`<br>`1 4`<br>`1 5`<br>`2 4`<br>`2 5`<br>`3 5` |

### 295. Increasing runs

List strictly increasing subarrays.

- **Input** One integer array A.
- **Output** Print one pair l, r per line, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 100, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`5` | `1 1` |
| **Tied neighbors** | `2`<br>`1 1` | `1 1`<br>`2 2` |
| **Break in order** | `3`<br>`1 3 2` | `1 1`<br>`1 2`<br>`2 2`<br>`3 3` |
| One positive entry | `1`<br>`1` | `1 1` |
| One negative entry | `1`<br>`-1` | `1 1` |
| Two zero values | `2`<br>`0 0` | `1 1`<br>`2 2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 1`<br>`2 2`<br>`2 3`<br>`3 3` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1 1`<br>`1 2`<br>`2 2`<br>`3 3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 1`<br>`2 2`<br>`3 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 1`<br>`1 2`<br>`1 3`<br>`1 4`<br>`2 2`<br>`2 3`<br>`2 4`<br>`3 3`<br>`3 4`<br>`4 4` |
| Decreasing | `4`<br>`9 8 7 6` | `1 1`<br>`2 2`<br>`3 3`<br>`4 4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1 1`<br>`2 2`<br>`2 3`<br>`3 3`<br>`4 4`<br>`4 5`<br>`5 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1 1`<br>`1 2`<br>`2 2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 1`<br>`1 2`<br>`1 3`<br>`1 4`<br>`1 5`<br>`2 2`<br>`2 3`<br>`2 4`<br>`2 5`<br>`3 3`<br>`3 4`<br>`3 5`<br>`4 4`<br>`4 5`<br>`5 5` |

### 296. Runs containing a maximum

List strictly increasing subarrays containing the array maximum.

- **Input** One integer array A.
- **Output** Print one pair l, r per line, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 100, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`5` | `1 1` |
| **Tied maxima** | `2`<br>`2 2` | `1 1`<br>`2 2` |
| **Interior maximum** | `3`<br>`1 3 2` | `1 2`<br>`2 2` |
| One positive entry | `1`<br>`1` | `1 1` |
| One negative entry | `1`<br>`-1` | `1 1` |
| Two zero values | `2`<br>`0 0` | `1 1`<br>`2 2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1 2`<br>`2 2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 1`<br>`2 2`<br>`3 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 4`<br>`2 4`<br>`3 4`<br>`4 4` |
| Decreasing | `4`<br>`9 8 7 6` | `1 1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `4 5`<br>`5 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1 2`<br>`2 2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 5`<br>`2 5`<br>`3 5`<br>`4 5`<br>`5 5` |

### 297. Increasing sums

Report the sum of each of the strictly increasing subarrays.

- **Input** One integer array A.
- **Output** Print the sums on one line in interval order.
- **Constraints** 1 ≤ n ≤ 100, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `0` |
| **Tied neighbors** | `2`<br>`2 2` | `2 2` |
| **Positive and negative values occur together** | `3`<br>`-1 2 3` | `-1 1 4 2 5 3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -6 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 3 6 1 3 6 2 5 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 -1 2 0 5 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 0 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 3 7 13 41 2 6 12 40 4 10 38 6 34 28` |

### 298. Increasing runs of length two or more

Count strictly increasing subarrays of length at least 2.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 1500, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `0` |
| **Tied neighbors** | `2`<br>`1 1` | `0` |
| **Strict rise** | `3`<br>`1 2 3` | `3` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `6` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `10` |

### 299. Positive runs

List all-positive subarrays of length at least 2.

- **Input** One integer array A.
- **Output** Print one pair l, r per line, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 100, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`1` | `EMPTY` |
| **Zero separator** | `3`<br>`2 0 3` | `EMPTY` |
| **All positive** | `3`<br>`1 2 3` | `1 2`<br>`1 3`<br>`2 3` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `EMPTY` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 2`<br>`1 3`<br>`2 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2 3`<br>`2 4`<br>`3 4` |
| Decreasing | `4`<br>`9 8 7 6` | `1 2`<br>`1 3`<br>`1 4`<br>`2 3`<br>`2 4`<br>`3 4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `EMPTY` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2`<br>`1 3`<br>`1 4`<br>`1 5`<br>`2 3`<br>`2 4`<br>`2 5`<br>`3 4`<br>`3 5`<br>`4 5` |

### 300. Decreasing subarrays

Count strictly decreasing subarrays, including singletons.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 1500, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The array contains a single entry** | `1`<br>`2` | `1` |
| **Tied neighbors** | `2`<br>`1 1` | `2` |
| **Strict fall** | `3`<br>`3 2 1` | `6` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `2` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `4` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `4` |
| Decreasing | `4`<br>`9 8 7 6` | `10` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `7` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `5` |

### 301. Contiguous match

Does A occur contiguously in B?

- **Input** Two integer arrays A, B, each with its own length.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n, m ≤ 1000, with −10⁶ ≤ v ≤ 10⁶ for each entry v.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Pattern longer** | `2`<br>`2 1`<br>`1`<br>`2` | `0` |
| **Exact match** | `2`<br>`1 2`<br>`2`<br>`1 2` | `1` |
| **Overlapping** | `2`<br>`1 1`<br>`3`<br>`1 1 1` | `1` |
| Equal zeros | `1`<br>`0`<br>`1`<br>`0` | `1` |
| Disjoint singletons | `1`<br>`0`<br>`1`<br>`1` | `0` |
| Longer first array | `2`<br>`1 2`<br>`1`<br>`1` | `0` |
| Repeated second value | `1`<br>`1`<br>`2`<br>`1 1` | `1` |
| Interior match | `1`<br>`1`<br>`3`<br>`0 1 2` | `1` |
| Different signs | `2`<br>`-2 -1`<br>`2`<br>`0 1` | `0` |
| Repeated overlaps | `2`<br>`2 2`<br>`3`<br>`2 2 2` | `1` |
| Unequal multiplicities | `3`<br>`0 3 3`<br>`3`<br>`0 0 3` | `0` |
| Interleaved values | `2`<br>`1 5`<br>`2`<br>`2 4` | `0` |
| Identical arrays | `2`<br>`-1 3`<br>`2`<br>`-1 3` | `1` |
| Matches share one endpoint | `3`<br>`1 2 1`<br>`5`<br>`1 2 1 2 1` | `1` |
| Adjacent nonoverlapping matches | `2`<br>`1 2`<br>`4`<br>`1 2 1 2` | `1` |

### 302. Overlapping matches

Count occurrences of A as a contiguous block in B, including overlaps.

- **Input** Two integer arrays A, B, each with its own length.
- **Output** Print the count.
- **Constraints** 1 ≤ n, m ≤ 1000, with −10⁶ ≤ v ≤ 10⁶ for each entry v.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Pattern longer** | `2`<br>`2 1`<br>`1`<br>`2` | `0` |
| **Exact match** | `2`<br>`1 2`<br>`2`<br>`1 2` | `1` |
| **Overlapping** | `2`<br>`1 1`<br>`3`<br>`1 1 1` | `2` |
| Equal zeros | `1`<br>`0`<br>`1`<br>`0` | `1` |
| Disjoint singletons | `1`<br>`0`<br>`1`<br>`1` | `0` |
| Longer first array | `2`<br>`1 2`<br>`1`<br>`1` | `0` |
| Repeated second value | `1`<br>`1`<br>`2`<br>`1 1` | `2` |
| Interior match | `1`<br>`1`<br>`3`<br>`0 1 2` | `1` |
| Different signs | `2`<br>`-2 -1`<br>`2`<br>`0 1` | `0` |
| Repeated overlaps | `2`<br>`2 2`<br>`3`<br>`2 2 2` | `2` |
| Unequal multiplicities | `3`<br>`0 3 3`<br>`3`<br>`0 0 3` | `0` |
| Interleaved values | `2`<br>`1 5`<br>`2`<br>`2 4` | `0` |
| Identical arrays | `2`<br>`-1 3`<br>`2`<br>`-1 3` | `1` |
| Matches share one endpoint | `3`<br>`1 2 1`<br>`5`<br>`1 2 1 2 1` | `2` |
| Adjacent nonoverlapping matches | `2`<br>`1 2`<br>`4`<br>`1 2 1 2` | `2` |

### 303. Longest positive subarray

Find the longest all-positive subarray.

- **Input** One integer array A.
- **Output** Print l and r. Use the smallest l, then the smallest r for ties. Print `NONE` if no such subarray exists.
- **Constraints** 1 ≤ n ≤ 1500, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No entry is strictly positive** | `2`<br>`0 -1` | `NONE` |
| **Length tie** | `3`<br>`2 0 3` | `1 1` |
| **All positive** | `3`<br>`1 2 3` | `1 3` |
| One positive entry | `1`<br>`1` | `1 1` |
| One negative entry | `1`<br>`-1` | `NONE` |
| Two zero values | `2`<br>`0 0` | `NONE` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `NONE` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2 4` |
| Decreasing | `4`<br>`9 8 7 6` | `1 4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `1 1` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `2 2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 5` |
| Two tied positive blocks | `5`<br>`1 2 -8 2 1` | `1 2` |

### 304. Target sum

Find a subarray with sum M.

- **Input** One integer array A. Next line gives integer M.
- **Output** Print l and r. Use the smallest l, then the smallest r for ties. Print `NONE` if no such subarray exists.
- **Constraints** 1 ≤ n ≤ 1500, −10⁶ ≤ aᵢ ≤ 10⁶. −10⁹ ≤ M ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No nonempty interval qualifies** | `1`<br>`1`<br>`0` | `NONE` |
| **The shortest first interval wins this tie** | `2`<br>`0 0`<br>`0` | `1 1` |
| **The required interval contains a negative** | `3`<br>`2 -1 3`<br>`1` | `1 2` |
| One negative entry | `1`<br>`-1`<br>`1` | `NONE` |
| Negative, zero and positive entries | `3`<br>`1 -1 0`<br>`-1` | `2 2` |
| All entries are negative and even | `3`<br>`-4 -2 -6`<br>`-4` | `1 1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5`<br>`5` | `1 1` |
| Increasing from zero | `4`<br>`0 1 2 3`<br>`2` | `3 3` |
| Decreasing | `4`<br>`9 8 7 6`<br>`8` | `2 2` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5`<br>`3` | `NONE` |
| Both value limits occur | `2`<br>`-1000000 1000000`<br>`0` | `1 2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28`<br>`1` | `1 1` |
| Nonempty zero sums in different positions | `4`<br>`3 -3 7 -7`<br>`0` | `1 2` |

### 305. Best positive subarray

Find an all-positive subarray of maximum sum.

- **Input** One integer array A.
- **Output** Print l and r. Use the smallest l, then the smallest r for ties. Print `NONE` if no such subarray exists.
- **Constraints** 1 ≤ n ≤ 1500, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No entry is strictly positive** | `2`<br>`-2 0` | `NONE` |
| **Tied sums** | `3`<br>`2 0 2` | `1 1` |
| **Separated runs** | `4`<br>`1 2 -1 5` | `4 4` |
| One positive entry | `1`<br>`1` | `1 1` |
| One negative entry | `1`<br>`-1` | `NONE` |
| Two zero values | `2`<br>`0 0` | `NONE` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `NONE` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2 4` |
| Decreasing | `4`<br>`9 8 7 6` | `1 4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `2 2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 5` |
| Two tied positive blocks | `5`<br>`1 2 -8 2 1` | `1 2` |

### 306. Maximum subarray

Find a nonempty subarray of maximum sum.

- **Input** One integer array A.
- **Output** Print l and r. Use the smallest l, then the smallest r for ties.
- **Constraints** 1 ≤ n ≤ 1500, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The result must be nonempty** | `2`<br>`-3 -1` | `2 2` |
| **The earliest start and end break the tie** | `2`<br>`0 0` | `1 1` |
| **A negative entry lies inside the best block** | `4`<br>`2 -1 3 -5` | `1 3` |
| One positive entry | `1`<br>`1` | `1 1` |
| One negative entry | `1`<br>`-1` | `1 1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `2 2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1 3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 4` |
| Decreasing | `4`<br>`9 8 7 6` | `1 4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `3 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `2 2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 5` |
| Two tied positive blocks | `5`<br>`1 2 -8 2 1` | `1 2` |

### 307. Odd entries

List odd entries.

- **Input** One integer array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `3` |
| **Only even values occur** | `3`<br>`-2 0 4` | `EMPTY` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `9 7` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `EMPTY` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1` |

### 308. Negative integer values

Create a new array containing only the negative entries.

- **Input** One integer array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1`<br>`0` | `EMPTY` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `-2` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `EMPTY` |
| Increasing from zero | `4`<br>`0 1 2 3` | `EMPTY` |
| Decreasing | `4`<br>`9 8 7 6` | `EMPTY` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `EMPTY` |

### 309. Neighbor sums

For every position, report the sum of its existing immediate neighbors.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **An isolated entry has no neighbors** | `1`<br>`9` | `0` |
| **Each endpoint has just one neighbor** | `2`<br>`2 3` | `3 2` |
| **Interior entries have two neighbors** | `4`<br>`1 -5 2 0` | `-5 3 -5 2` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 1 -1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2 -10 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 10 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1 2 4 2` |
| Decreasing | `4`<br>`9 8 7 6` | `8 16 14 7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 4 -3 7 0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2 5 8 32 6` |

### 310. Prime values

Create a new array containing only the prime entries.

- **Input** One integer array A.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `EMPTY` |
| **2 is the smallest prime** | `1`<br>`2` | `2` |
| **A prime occurs at two different positions** | `6`<br>`4 3 2 3 11 9` | `3 2 3 11` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `EMPTY` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `2 3 97 101` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 2 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `97 97 101 2` |

## Unit 06. Rectangular matrices

[Contents](#contents) · [Conventions](#conventions)

**Matrix input.** The first line gives m rows and n columns. The next m lines have n entries each. Matrix output gives only the rows. Row-major order means left to right, then top to bottom.

**Border order.** Begin at the top left, move clockwise along the top, right, bottom and left edges, and visit each cell once. For a single row or column, use left to right or top to bottom. A clockwise shift moves each value to the next position in this order.

Jump to exercises [311](#311-read-integer-matrix) · [331](#331-specified-row-sum) · [351](#351-only-positive-values) · [371](#371-rows-containing-a-maximum) · [391](#391-maximum-rectangle) · [411](#411-extract-even-entries).

### 311. Read integer matrix

Read the matrix in row order.

- **Input** One integer matrix A.
- **Output** Print the rows unchanged.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Only one row, with no cells above or below** | `1 3`<br>`3 1 -2` | `3 1 -2` |
| **The row and column counts differ** | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2 -3 2`<br>`0 4 -1` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 312. Read decimal matrix

Read the matrix in row order.

- **Input** One decimal matrix A.
- **Output** Print the rows unchanged.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `0` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `-1.5 -2 -1.5` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5 0 -1`<br>`1 -3.5 2.5` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0.5 -0.5`<br>`1.49 -1.51` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 313. Write integer matrix

Write the matrix in row order.

- **Input** One integer matrix A.
- **Output** Print the rows unchanged.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Only one row, with no cells above or below** | `1 3`<br>`3 1 -2` | `3 1 -2` |
| **The row and column counts differ** | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2 -3 2`<br>`0 4 -1` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 314. Write decimal matrix

Write the matrix in row order.

- **Input** One decimal matrix A.
- **Output** Print the rows unchanged.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `0` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `-1.5 -2 -1.5` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5 0 -1`<br>`1 -3.5 2.5` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0.5 -0.5`<br>`1.49 -1.51` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 315. Global maximum

Find the largest entry.

- **Input** One decimal matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `0` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `-1.5` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `1.49` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `10` |

### 316. Even below 2015

Does any even entry fall strictly below 2015?

- **Input** One integer matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Above limit** | `1 1`<br>`2016` | `0` |
| **Below limit** | `2 2`<br>`2014 2015`<br>`2015 2017` | `1` |
| **Nonpositive** | `2 2`<br>`0 -1`<br>`-2 9` | `1` |
| One positive entry | `1 1`<br>`1` | `0` |
| One negative entry | `1 1`<br>`-1` | `0` |
| Around the cutoff | `2 2`<br>`2014 2015`<br>`2016 2017` | `1` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `1` |

### 317. Prime count

Count all prime entries.

- **Input** One integer matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `1 1`<br>`1` | `0` |
| **Repeated prime** | `1 2`<br>`2 2` | `2` |
| **Mixed values** | `2 3`<br>`9 3 4`<br>`7 11 -5` | `3` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `2` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `0` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `6` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `4` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 318. Negative sum

Add all negative entries.

- **Input** One decimal matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `0` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `-5` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `-4.5` |
| One positive entry | `1 1`<br>`1` | `0` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `0` |
| One descending row | `1 4`<br>`4 3 2 1` | `0` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-4` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `-2.01` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `0` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-20000` |

### 319. Order the matrix

Sort all entries in ascending row-major order.

- **Input** One decimal matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `0` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `-2 -1.5 -1.5` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `-3.5 -1 0`<br>`1 2.5 2.5` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 -2`<br>`1 1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `-1.51 -0.5`<br>`0.5 1.49` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2 3`<br>`4 5 6`<br>`7 8 9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 -10000`<br>`10000 10000` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `-2 -1 -1 0`<br>`0 1 9 9`<br>`9 9 10 10` |

### 320. Positive sum

Sum positive entries.

- **Input** One decimal matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `0` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `0` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `6` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `6` |
| One descending row | `1 4`<br>`4 3 2 1` | `10` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `2` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `1.99` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `41` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `45` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `20000` |

### 321. Odd product

Multiply odd entries.

- **Input** One integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 30, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One odd** | `1 1`<br>`1` | `1` |
| **Even row** | `1 2`<br>`0 2` | `1` |
| **Mixed parity** | `2 3`<br>`3 4 5`<br>`6 -4 2` | `15` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1` | `3` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `15015` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `945` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1` |

### 322. Row sum

Sum all entries in row k.

- **Input** One decimal matrix A. Next line gives row index k.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0`<br>`1` | `0` |
| **Negative row** | `1 3`<br>`-1.5 -2 -1.5`<br>`1` | `-5` |
| **Mixed row** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `0` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `10` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `-1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51`<br>`1` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`2` | `31` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `15` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `0` |

### 323. Positive column product

Multiply positive entries in column k.

- **Input** One decimal matrix A. Next line gives column index k.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No positive entry** | `1 1`<br>`0`<br>`1` | `1` |
| **One factor** | `1 2`<br>`-2 1.5`<br>`2` | `1.5` |
| **Several factors** | `3 2`<br>`0 2`<br>`4 -1`<br>`0 3`<br>`2` | `6` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `1` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `6` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51`<br>`1` | `0.745` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`3` | `65` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `96` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `10000` |

### 324. Positive row sum

Sum positive entries in row k.

- **Input** One decimal matrix A. Next line gives row index k.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0`<br>`1` | `0` |
| **Negative row** | `1 3`<br>`-1.5 -2 -1.5`<br>`1` | `0` |
| **Mixed row** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `3.5` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `10` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51`<br>`1` | `0.5` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`2` | `31` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `15` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `10000` |

### 325. Even column product

Multiply even entries in column k.

- **Input** One integer matrix A. Next line gives column index k.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No even entry** | `1 1`<br>`1`<br>`1` | `1` |
| **Zero factor** | `1 2`<br>`1 0`<br>`2` | `0` |
| **Negative product** | `2 2`<br>`-1 -4`<br>`0 2`<br>`2` | `-8` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `2` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `-2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `2976` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`3` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `32` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `-100000000` |

### 326. Positive mean

Find the arithmetic mean of positive entries. Let v₁, …, vₖ be the k selected entries. The formula applies when k > 0.

```math
A=\frac{1}{k}\sum_{j=1}^{k}v_j
```

- **Input** One decimal matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `NONE` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `NONE` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `NONE` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `NONE` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `2.5` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0.995` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `6.833333` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `5` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 327. Border sum

Add the border values. Count each cell once.

- **Input** One decimal matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The single cell counts once** | `1 1`<br>`0` | `0` |
| **A one-row border has no duplicates** | `1 3`<br>`1 2 3` | `6` |
| **The center lies outside the border** | `3 3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `40` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `6` |
| One descending row | `1 4`<br>`4 3 2 1` | `10` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `-0.02` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `41` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `40` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `33` |

### 328. Positive geometric mean

Find the geometric mean of positive entries. Let v₁, …, vₖ be the k selected entries. The formula applies when k > 0.

```math
G=\sqrt[k]{\prod_{j=1}^{k}v_j}
```

- **Input** One decimal matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `NONE` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `NONE` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `1.842016` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `NONE` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `NONE` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1.817121` |
| One descending row | `1 4`<br>`4 3 2 1` | `2.213364` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0.863134` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `5.575184` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `4.147166` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 329. Absolute values

Replace each negative entry by its absolute value.

- **Input** One decimal matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `0` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `1.5 2 1.5` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5 0 1`<br>`1 3.5 2.5` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2`<br>`2 1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0.5 0.5`<br>`1.49 1.51` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 10000`<br>`10000 10000` |

### 330. Round the matrix

Round each entry to the nearest integer. At a half, round away from zero.

- **Input** One decimal matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1 1`<br>`0` | `0` |
| **Both signs at a half-unit tie** | `1 2`<br>`1.5 -1.5` | `2 -2` |
| **Either side** | `2 2`<br>`0.49 0.51`<br>`-2.7 3` | `0 1`<br>`-3 3` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `1 -1`<br>`1 -2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |
| Both sides of the half-unit ties | `1 7`<br>`-0.51 -0.5 -0.49 0 0.49 0.5 0.51` | `-1 -1 0 0 0 1 1` |

### 331. Specified row sum

Sum all entries in row k.

- **Input** One decimal matrix A. Next line gives row index k.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0`<br>`1` | `0` |
| **Negative row** | `1 3`<br>`-1.5 -2 -1.5`<br>`1` | `-5` |
| **Mixed row** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `0` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `10` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `-1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51`<br>`1` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`2` | `31` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `15` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `0` |

### 332. Odd column sum

Sum odd entries in column k.

- **Input** One integer matrix A. Next line gives column index k.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One odd** | `1 1`<br>`1`<br>`1` | `1` |
| **Only even values occur** | `1 2`<br>`0 2`<br>`2` | `0` |
| **Mixed parity** | `2 3`<br>`3 4 5`<br>`6 -4 2`<br>`2` | `0` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `4` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `0` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`3` | `18` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `0` |

### 333. Perfect number sum

Sum perfect numbers.

- **Input** One integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No perfects** | `1 1`<br>`1` | `0` |
| **Repeated perfect** | `1 2`<br>`6 6` | `12` |
| **Mixed values** | `2 2`<br>`28 0`<br>`6 -1` | `34` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `0` |
| One descending row | `1 4`<br>`4 3 2 1` | `0` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `0` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `530` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `0` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `6` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 334. Positive count

Count positive entries.

- **Input** One decimal matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `0` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `0` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `3` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `2` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `6` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `2` |

### 335. Prime count

Count prime entries.

- **Input** One integer matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `1 1`<br>`1` | `0` |
| **Repeated prime** | `1 2`<br>`2 2` | `2` |
| **Mixed values** | `2 3`<br>`9 3 4`<br>`7 11 -5` | `3` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `2` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `0` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `6` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `4` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 336. Frequency of x

How many entries equal x?

- **Input** One decimal matrix A. Next line gives decimal x.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. −10⁴ ≤ x ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No matching entry** | `1 1`<br>`0`<br>`1` | `0` |
| **Repeated in row** | `1 3`<br>`-1.5 -2 -1.5`<br>`-1.5` | `2` |
| **Across rows** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2.5` | `2` |
| One positive entry | `1 1`<br>`1`<br>`0` | `0` |
| One negative entry | `1 1`<br>`-1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`0` | `4` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`2` | `1` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`-2` | `2` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51`<br>`-0.5` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`8` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`10000` | `2` |

### 337. Total digits

Count the decimal digits in all entries.

- **Input** One integer matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, 1 ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **1 entry with 1 digit in total** | `1 1`<br>`1` | `1` |
| **2 entries with 5 digits in total** | `1 2`<br>`10 100` | `5` |
| **4 entries with 12 digits in total** | `2 2`<br>`123 999`<br>`1 10000` | `12` |
| 1 entry with 2 digits in total | `1 1`<br>`10` | `2` |
| 1 entry with 5 digits in total | `1 1`<br>`10000` | `5` |
| 3 entries with 4 digits in total | `1 3`<br>`1 9 99` | `4` |
| 2 entries with 7 digits in total | `2 1`<br>`999`<br>`1000` | `7` |
| 4 entries with 8 digits in total | `2 2`<br>`10 10`<br>`10 10` | `8` |
| 2 entries with 7 digits in total | `1 2`<br>`123 4567` | `7` |
| 3 entries with 6 digits in total | `3 1`<br>`8`<br>`77`<br>`666` | `6` |
| 4 entries with 10 digits in total | `2 2`<br>`1 11`<br>`111 1111` | `10` |
| 2 entries with 6 digits in total | `1 2`<br>`10000 1` | `6` |

### 338. Positive row count

Count positive entries in row k.

- **Input** One decimal matrix A. Next line gives row index k.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0`<br>`1` | `0` |
| **Negative row** | `1 3`<br>`-1.5 -2 -1.5`<br>`1` | `0` |
| **Mixed row** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `2` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51`<br>`1` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`2` | `3` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `1` |

### 339. Perfect number row count

Count perfect numbers in row k.

- **Input** One integer matrix A. Next line gives row index k.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No perfects** | `1 1`<br>`1`<br>`1` | `0` |
| **Two perfects** | `1 2`<br>`6 6`<br>`1` | `2` |
| **One perfect** | `2 2`<br>`28 0`<br>`6 -1`<br>`2` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3` | `0` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `0` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `0` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`2` | `0` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `0` |

### 340. Negative count in a column

Count negative entries in column k.

- **Input** One decimal matrix A. Next line gives column index k.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1 1`<br>`0`<br>`1` | `0` |
| **One negative entry** | `1 3`<br>`-1.5 -2 -1.5`<br>`2` | `1` |
| **Zero and negative** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `1` |
| One positive entry | `1 1`<br>`1`<br>`1` | `0` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `0` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `0` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51`<br>`1` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`3` | `0` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `0` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `1` |

### 341. Positive border count

How many border cells have positive values?

- **Input** One decimal matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `3` |
| **Interior excluded** | `3 3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `8` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `2` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `6` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `2` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `5` |

### 342. Count local maxima

Count the cells that are strict local maxima.

- **Input** One decimal matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No neighbors** | `1 1`<br>`0` | `0` |
| **Equal neighbors** | `1 3`<br>`1 1 1` | `0` |
| **Several peaks** | `3 3`<br>`4 1 5`<br>`0 -1 2`<br>`3 1 1` | `3` |
| One positive entry | `1 1`<br>`1` | `0` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `0` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `0` |

### 343. Count local extrema

Count the cells that are strict local maxima or minima.

- **Input** One decimal matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **An isolated cell has no neighbors** | `1 1`<br>`0` | `0` |
| **Plateau** | `1 3`<br>`1 1 1` | `0` |
| **Unequal neighbors** | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `2` |
| One positive entry | `1 1`<br>`1` | `0` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `2` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `0` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `4` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `2` |

### 344. Distinct entries

Count the distinct values.

- **Input** One decimal matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `1` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `2` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `5` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `2` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `4` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `6` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `2` |

### 345. Sum local extrema

Sum the values at strict local maxima and minima.

- **Input** One decimal matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **An isolated cell has no neighbors** | `1 1`<br>`0` | `0` |
| **Plateau** | `1 3`<br>`1 1 1` | `0` |
| **Unequal neighbors** | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `1` |
| One positive entry | `1 1`<br>`1` | `0` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `4` |
| One descending row | `1 4`<br>`4 3 2 1` | `5` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `0` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `-0.02` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `15` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `20` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `-3` |

### 346. Queen cells

Count cells maximal in their row, column and both diagonals through them. Ties qualify.

- **Input** One integer matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No other cell competes with this one** | `1 1`<br>`0` | `1` |
| **Tied maxima all qualify** | `1 3`<br>`1 1 1` | `3` |
| **Several lines pass through a candidate** | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `2` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `4` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `2` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `2` |

### 347. Saddle cells

Count cells maximal in their row and minimal in their column. Ties qualify.

- **Input** One integer matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `1` |
| **Plateau** | `1 3`<br>`1 1 1` | `3` |
| **Unequal neighbors** | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `2` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `4` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `0` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `0` |

### 348. A positive value

Does the matrix contain a positive value?

- **Input** One decimal matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `0` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `0` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `1` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1` |

### 349. A perfect number

Does the matrix contain a perfect number?

- **Input** One integer matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No perfects** | `1 1`<br>`1` | `0` |
| **Repeated perfect** | `1 2`<br>`6 6` | `1` |
| **Mixed values** | `2 2`<br>`28 0`<br>`6 -1` | `1` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `0` |
| One descending row | `1 4`<br>`4 3 2 1` | `0` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `0` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `0` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 350. An odd value

Does the matrix contain an odd value?

- **Input** One integer matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One odd** | `1 1`<br>`1` | `1` |
| **Even row** | `1 2`<br>`0 2` | `0` |
| **Mixed parity** | `2 3`<br>`3 4 5`<br>`6 -4 2` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 351. Only positive values

Does the matrix contain only positive values?

- **Input** One decimal matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1 1`<br>`0` | `0` |
| **All positive** | `1 2`<br>`2 3` | `1` |
| **Positive and negative values occur together** | `2 2`<br>`1 0`<br>`-1 4` | `0` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `0` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 352. Row order

Is row k strictly increasing?

- **Input** One integer matrix A. Next line gives row index k.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`2`<br>`1` | `1` |
| **Strict rise** | `1 3`<br>`1 2 3`<br>`1` | `1` |
| **Decrease** | `2 2`<br>`2 3`<br>`2 1`<br>`2` | `0` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `0` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`2` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `0` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `0` |

### 353. Column order

Is column k strictly decreasing?

- **Input** One integer matrix A. Next line gives column index k.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`2`<br>`1` | `1` |
| **Decreasing** | `3 1`<br>`3`<br>`2`<br>`1`<br>`1` | `1` |
| **Equal neighbors** | `2 2`<br>`2 3`<br>`2 3`<br>`2` | `0` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `0` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `0` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`3` | `0` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `0` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `1` |

### 354. Decreasing both ways

Does every row decrease strictly to the right and every column strictly downward?

- **Input** One integer matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Strict both ways** | `2 2`<br>`3 2`<br>`2 1` | `1` |
| **Tied column** | `2 2`<br>`3 2`<br>`3 1` | `0` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `0` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `0` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `0` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `0` |

### 355. Rows with only negative entries

List the indices of rows with only negative entries.

- **Input** One decimal matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `EMPTY` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `1` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `EMPTY` |
| One positive entry | `1 1`<br>`1` | `EMPTY` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `EMPTY` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `EMPTY` |
| One descending row | `1 4`<br>`4 3 2 1` | `EMPTY` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `EMPTY` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `EMPTY` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `EMPTY` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `EMPTY` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `EMPTY` |

### 356. Rows with only even entries

List the indices of rows with only even entries.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One odd** | `1 1`<br>`1` | `EMPTY` |
| **Even row** | `1 2`<br>`0 2` | `1` |
| **Mixed parity** | `2 3`<br>`3 4 5`<br>`6 -4 2` | `2` |
| One negative entry | `1 1`<br>`-1` | `EMPTY` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1 2` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `EMPTY` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `EMPTY` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1 2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `EMPTY` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `EMPTY` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 357. Rows with a prime

List the indices of rows with a prime.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `1 1`<br>`1` | `EMPTY` |
| **Repeated prime** | `1 2`<br>`2 2` | `1` |
| **Mixed values** | `2 3`<br>`9 3 4`<br>`7 11 -5` | `1 2` |
| One negative entry | `1 1`<br>`-1` | `EMPTY` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `EMPTY` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2 3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `EMPTY` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `EMPTY` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1 2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `2 3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `EMPTY` |

### 358. Rows with an even value

List the indices of rows with an even value.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One odd** | `1 1`<br>`1` | `EMPTY` |
| **Even row** | `1 2`<br>`0 2` | `1` |
| **Mixed parity** | `2 3`<br>`3 4 5`<br>`6 -4 2` | `1 2` |
| One negative entry | `1 1`<br>`-1` | `EMPTY` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1 2` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1 2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 359. Rows with a negative value

List the indices of rows with a negative value.

- **Input** One decimal matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `EMPTY` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `1` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `1 2` |
| One positive entry | `1 1`<br>`1` | `EMPTY` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `EMPTY` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `EMPTY` |
| One descending row | `1 4`<br>`4 3 2 1` | `EMPTY` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `1 2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `EMPTY` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `EMPTY` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 360. Columns with a perfect square

List the indices of columns with a perfect square.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No squares** | `1 1`<br>`2` | `EMPTY` |
| **Zero and one** | `1 3`<br>`0 1 2` | `1 2` |
| **Mixed columns** | `2 2`<br>`2 4`<br>`9 8` | `1 2` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `EMPTY` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1 2` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `EMPTY` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 361. Rows with negative, zero and positive entries

List the indices of rows with a negative value, a zero and a positive value.

- **Input** One decimal matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero alone** | `1 1`<br>`0` | `EMPTY` |
| **One row** | `1 3`<br>`0 1 -1` | `1` |
| **Two matches** | `2 3`<br>`-2 0 1`<br>`0 -1 5` | `1 2` |
| One positive entry | `1 1`<br>`1` | `EMPTY` |
| One negative entry | `1 1`<br>`-1` | `EMPTY` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `EMPTY` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `EMPTY` |
| One descending row | `1 4`<br>`4 3 2 1` | `EMPTY` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `EMPTY` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `EMPTY` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `EMPTY` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `EMPTY` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `EMPTY` |

### 362. Rows with strictly decreasing entries

List the indices of rows with strictly decreasing entries.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one entry is present** | `1 1`<br>`1` | `1` |
| **Tied entries** | `1 2`<br>`2 2` | `EMPTY` |
| **Mixed rows** | `2 2`<br>`2 1`<br>`3 4` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `EMPTY` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1 2 3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `EMPTY` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `EMPTY` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `2` |

### 363. Columns with strictly increasing entries

List the indices of columns with strictly increasing entries.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one entry is present** | `1 1`<br>`1` | `1` |
| **Tied entries** | `2 1`<br>`2`<br>`2` | `EMPTY` |
| **Mixed columns** | `2 2`<br>`2 1`<br>`3 0` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `EMPTY` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1 2 3` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1` |

### 364. Submatrix test

Does A occur as a contiguous rectangle of B?

- **Input** Integer matrices A and B, each with its own dimensions.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** All dimensions are 1 to 40. Each entry v satisfies −10⁴ ≤ v ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Larger pattern** | `2 1`<br>`1`<br>`2`<br>`1 1`<br>`1` | `0` |
| **Exact fit** | `1 2`<br>`1 2`<br>`1 2`<br>`1 2` | `1` |
| **Overlap** | `1 2`<br>`3 3`<br>`2 3`<br>`3 3 3`<br>`3 3 3` | `1` |
| One equal cell | `1 1`<br>`0`<br>`1 1`<br>`0` | `1` |
| No match | `1 1`<br>`1`<br>`1 1`<br>`2` | `0` |
| Three positions | `1 1`<br>`1`<br>`2 2`<br>`1 1`<br>`1 0` | `1` |
| Width mismatch | `1 2`<br>`1 1`<br>`2 1`<br>`1`<br>`1` | `0` |
| Vertical overlap | `2 1`<br>`2`<br>`2`<br>`3 1`<br>`2`<br>`2`<br>`2` | `1` |
| Full matrix | `2 2`<br>`1 2`<br>`3 4`<br>`2 2`<br>`1 2`<br>`3 4` | `1` |
| Last column | `1 1`<br>`0`<br>`1 3`<br>`1 2 0` | `1` |
| Diagonal matches | `1 1`<br>`-1`<br>`2 2`<br>`-1 0`<br>`0 -1` | `1` |

### 365. Submatrix frequency

Count occurrences of A as a contiguous rectangle of B. Overlaps count.

- **Input** Integer matrices A and B, each with its own dimensions.
- **Output** Print the count.
- **Constraints** All dimensions are 1 to 40. Each entry v satisfies −10⁴ ≤ v ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Larger pattern** | `2 1`<br>`1`<br>`2`<br>`1 1`<br>`1` | `0` |
| **Exact fit** | `1 2`<br>`1 2`<br>`1 2`<br>`1 2` | `1` |
| **Overlap** | `1 2`<br>`3 3`<br>`2 3`<br>`3 3 3`<br>`3 3 3` | `4` |
| One equal cell | `1 1`<br>`0`<br>`1 1`<br>`0` | `1` |
| No match | `1 1`<br>`1`<br>`1 1`<br>`2` | `0` |
| Three positions | `1 1`<br>`1`<br>`2 2`<br>`1 1`<br>`1 0` | `3` |
| Width mismatch | `1 2`<br>`1 1`<br>`2 1`<br>`1`<br>`1` | `0` |
| Vertical overlap | `2 1`<br>`2`<br>`2`<br>`3 1`<br>`2`<br>`2`<br>`2` | `2` |
| Full matrix | `2 2`<br>`1 2`<br>`3 4`<br>`2 2`<br>`1 2`<br>`3 4` | `1` |
| Last column | `1 1`<br>`0`<br>`1 3`<br>`1 2 0` | `1` |
| Diagonal matches | `1 1`<br>`-1`<br>`2 2`<br>`-1 0`<br>`0 -1` | `2` |

### 366. First even entry

Find the first even entry.

- **Input** One integer matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One odd** | `1 1`<br>`1` | `NONE` |
| **Even row** | `1 2`<br>`0 2` | `0` |
| **Mixed parity** | `2 3`<br>`3 4 5`<br>`6 -4 2` | `4` |
| One negative entry | `1 1`<br>`-1` | `NONE` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `6` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000` |

### 367. Largest entry

Find the largest entry.

- **Input** One integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Only one row, with no cells above or below** | `1 3`<br>`3 1 -2` | `3` |
| **The row and column counts differ** | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `4` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 368. Second distinct maximum

Find the second largest distinct value.

- **Input** One integer matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `NONE` |
| **Only one row, with no cells above or below** | `1 3`<br>`3 1 -2` | `1` |
| **The row and column counts differ** | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2` |
| One positive entry | `1 1`<br>`1` | `NONE` |
| One negative entry | `1 1`<br>`-1` | `NONE` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `NONE` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `3` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `28` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `11` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000` |

### 369. First positive entry

Find the first positive entry.

- **Input** One decimal matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `NONE` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `NONE` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `NONE` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `NONE` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0.5` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 370. Largest negative entry

Find the largest negative entry.

- **Input** One decimal matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `NONE` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `-1.5` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `-1` |
| One positive entry | `1 1`<br>`1` | `NONE` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `NONE` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `NONE` |
| One descending row | `1 4`<br>`4 3 2 1` | `NONE` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `-0.5` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `NONE` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `NONE` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000` |

### 371. Rows containing a maximum

Which rows contain the global maximum?

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `1` |
| **Plateau** | `1 3`<br>`1 1 1` | `1` |
| **Unequal neighbors** | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `3` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1 2` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 372. Maximum in row k

Find the maximum in row k.

- **Input** One decimal matrix A. Next line gives row index k.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0`<br>`1` | `0` |
| **Negative row** | `1 3`<br>`-1.5 -2 -1.5`<br>`1` | `-1.5` |
| **Mixed row** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `2.5` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51`<br>`1` | `0.5` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`2` | `13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `8` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `10000` |

### 373. Minimum in column k

Find the minimum in column k.

- **Input** One decimal matrix A. Next line gives column index k.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1 1`<br>`0`<br>`1` | `0` |
| **One negative entry** | `1 3`<br>`-1.5 -2 -1.5`<br>`2` | `-2` |
| **Zero and negative** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5`<br>`2` | `-3.5` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `1` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `-2` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51`<br>`1` | `0.5` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`3` | `5` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `-10000` |

### 374. First prime

Find the first prime.

- **Input** One integer matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `1 1`<br>`1` | `NONE` |
| **Repeated prime** | `1 2`<br>`2 2` | `2` |
| **Mixed values** | `2 3`<br>`9 3 4`<br>`7 11 -5` | `3` |
| One negative entry | `1 1`<br>`-1` | `NONE` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `NONE` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `3` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `NONE` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `NONE` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `NONE` |

### 375. Largest even entry

Find the largest even entry.

- **Input** One integer matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One odd** | `1 1`<br>`1` | `NONE` |
| **Even row** | `1 2`<br>`0 2` | `2` |
| **Mixed parity** | `2 3`<br>`3 4 5`<br>`6 -4 2` | `6` |
| One negative entry | `1 1`<br>`-1` | `NONE` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 376. Smallest positive entry

Find the smallest positive entry.

- **Input** One decimal matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `NONE` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `NONE` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `1` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `NONE` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `NONE` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0.5` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 377. Largest prime

Find the largest prime.

- **Input** One integer matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `1 1`<br>`1` | `NONE` |
| **Repeated prime** | `1 2`<br>`2 2` | `2` |
| **Mixed values** | `2 3`<br>`9 3 4`<br>`7 11 -5` | `11` |
| One negative entry | `1 1`<br>`-1` | `NONE` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `NONE` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1` | `3` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `NONE` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `NONE` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `7` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `NONE` |

### 378. Most frequent digit

Find the most frequent digit.

- **Input** One integer matrix A.
- **Output** Print the smallest tied digit.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1 1`<br>`0` | `0` |
| **Tie** | `1 2`<br>`12 21` | `1` |
| **Several repeats** | `2 2`<br>`12 12`<br>`-2 0` | `2` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `6` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 379. Frequency of the minimum

Find the frequency of the minimum.

- **Input** One integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `1` |
| **Tied minimum** | `2 2`<br>`1 -2`<br>`-2 0` | `2` |
| **All positions hold the same value** | `1 3`<br>`7 7 7` | `3` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `4` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `2` |

### 380. Frequency of the smallest even entry

Find the frequency of the smallest even entry.

- **Input** One integer matrix A.
- **Output** Print 0 if there is no even value, otherwise print the frequency.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No even value** | `1 1`<br>`1` | `0` |
| **One minimum** | `1 2`<br>`0 2` | `1` |
| **Repeated minimum** | `2 2`<br>`-2 4`<br>`6 -2` | `2` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `4` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `2` |

### 381. Most frequent value

Find the most frequent value.

- **Input** One integer matrix A.
- **Output** Print the smallest tied value.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1 1`<br>`0` | `0` |
| **Tie** | `1 2`<br>`12 21` | `12` |
| **Several repeats** | `2 2`<br>`12 12`<br>`-2 0` | `12` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000` |

### 382. Largest perfect square

Find the largest perfect square.

- **Input** One integer matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Negative** | `1 1`<br>`-1` | `NONE` |
| **Zero and one** | `1 2`<br>`0 1` | `1` |
| **Multiple squares** | `2 2`<br>`2 4`<br>`9 16` | `16` |
| One positive entry | `1 1`<br>`1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `NONE` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 383. Smallest perfect number

Find the smallest perfect number.

- **Input** One integer matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No perfects** | `1 1`<br>`1` | `NONE` |
| **Repeated perfect** | `1 2`<br>`6 6` | `6` |
| **Mixed values** | `2 2`<br>`28 0`<br>`6 -1` | `6` |
| One negative entry | `1 1`<br>`-1` | `NONE` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `NONE` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `NONE` |
| One descending row | `1 4`<br>`4 3 2 1` | `NONE` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `NONE` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `6` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `NONE` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `6` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `NONE` |

### 384. Most frequent digits

Find all most frequent digits.

- **Input** One integer matrix A.
- **Output** Print all tied digits in increasing order.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1 1`<br>`0` | `0` |
| **Tie** | `1 2`<br>`12 21` | `1 2` |
| **Several repeats** | `2 2`<br>`12 12`<br>`-2 0` | `2` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1 2 3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `6` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2 3 4 5 6 7 8 9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 385. Rows with the largest sum

List all rows with the largest sum.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`3 1 -2` | `1` |
| **The row and column counts differ** | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1 2` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2 3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 386. Columns with the smallest sum

List all columns with the smallest sum.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`3 1 -2` | `3` |
| **The row and column counts differ** | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2 3` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1 2` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2 3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 387. Rows with the most even entries

List all rows with the most even entries.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One odd** | `1 1`<br>`1` | `1` |
| **Even row** | `1 2`<br>`0 2` | `1` |
| **Mixed parity** | `2 3`<br>`3 4 5`<br>`6 -4 2` | `2` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1 2` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1 2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 388. Rows with the most primes

List all rows with the most primes.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `1 1`<br>`1` | `1` |
| **Repeated prime** | `1 2`<br>`2 2` | `1` |
| **Mixed values** | `2 3`<br>`9 3 4`<br>`7 11 -5` | `2` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1 2` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2 3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1 2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1 2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 389. Rows with the most perfect numbers

List all rows with the most perfect numbers.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No perfects** | `1 1`<br>`1` | `1` |
| **Repeated perfect** | `1 2`<br>`6 6` | `1` |
| **Mixed values** | `2 2`<br>`28 0`<br>`6 -1` | `1 2` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1 2` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1 2 3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `1 2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 390. Columns with the most decimal digits in total

List all columns with the most decimal digits in total.

- **Input** One integer matrix A.
- **Output** Print the positions in increasing order, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single zero** | `1 1`<br>`0` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`12 3 11` | `1 3` |
| **Tied totals** | `2 2`<br>`12 222`<br>`10 1` | `1 2` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `1 2` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `1` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2 3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `1 2` |

### 391. Maximum rectangle

Find a nonempty contiguous rectangle with the largest sum.

- **Input** One integer matrix A.
- **Output** Print sum, top, left, bottom and right. Break ties by the smallest coordinate tuple.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Even the best rectangle is negative** | `1 2`<br>`-3 -1` | `-1 1 2 1 2` |
| **The earliest coordinate tuple wins** | `1 2`<br>`0 0` | `0 1 1 1 1` |
| **The best region spans multiple rows** | `2 3`<br>`1 -2 3`<br>`4 -1 4` | `9 1 1 2 3` |
| One positive entry | `1 1`<br>`1` | `1 1 1 1 1` |
| One negative entry | `1 1`<br>`-1` | `-1 1 1 1 1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 1 1 1 1` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `6 1 1 3 1` |
| One descending row | `1 4`<br>`4 3 2 1` | `10 1 1 1 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 1 1 1 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `530 1 1 2 2` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `41 1 1 2 3` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `45 1 1 3 3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 1 2 1 2` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `53 1 1 3 4` |

### 392. Exchange rows

Swap rows p and q. Equal indices leave the matrix unchanged.

- **Input** One integer matrix A. Next line gives row indices p, q.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ p, q ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Both indices refer to the same position** | `1 1`<br>`1`<br>`1 1` | `1` |
| **Only one column, with no horizontal neighbors** | `2 1`<br>`1`<br>`2`<br>`1 2` | `2`<br>`1` |
| **Two rows** | `2 3`<br>`1 2 3`<br>`4 5 6`<br>`1 2` | `4 5 6`<br>`1 2 3` |
| One negative entry | `1 1`<br>`-1`<br>`1 1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1 2` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3 3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`1 2` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`2 2` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`1 2` | `7 11 13`<br>`2 3 5` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1 3` | `4 9 2`<br>`3 5 7`<br>`8 1 6` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2 2` | `-10000 10000`<br>`10000 -10000` |

### 393. Exchange columns

Swap columns p and q. Equal indices leave the matrix unchanged.

- **Input** One integer matrix A. Next line gives column indices p, q.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ p, q ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Both indices refer to the same position** | `1 1`<br>`1`<br>`1 1` | `1` |
| **One row** | `1 3`<br>`1 2 3`<br>`1 2` | `2 1 3` |
| **Outer columns** | `2 3`<br>`1 2 3`<br>`4 5 6`<br>`1 3` | `3 2 1`<br>`6 5 4` |
| One negative entry | `1 1`<br>`-1`<br>`1 1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1 2` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`1 1` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1 4` | `1 3 2 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`1 2` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`2 2` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`1 3` | `5 3 2`<br>`13 11 7` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1 3` | `6 1 8`<br>`7 5 3`<br>`2 9 4` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2 2` | `-10000 10000`<br>`10000 -10000` |

### 394. Shift down

Move all rows one step down with wraparound.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `1 2 3` |
| **The row and column counts differ** | `3 2`<br>`1 2`<br>`3 4`<br>`5 6` | `5 6`<br>`1 2`<br>`3 4` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3`<br>`1`<br>`2` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `496 0`<br>`6 28` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `7 11 13`<br>`2 3 5` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `4 9 2`<br>`8 1 6`<br>`3 5 7` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |

### 395. Shift up

Move all rows one step up with wraparound.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `1 2 3` |
| **The row and column counts differ** | `3 2`<br>`1 2`<br>`3 4`<br>`5 6` | `3 4`<br>`5 6`<br>`1 2` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2`<br>`3`<br>`1` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `496 0`<br>`6 28` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `7 11 13`<br>`2 3 5` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `3 5 7`<br>`4 9 2`<br>`8 1 6` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |

### 396. Shift left

Move all columns one step left with wraparound.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `2 3 1` |
| **The row and column counts differ** | `3 2`<br>`1 2`<br>`3 4`<br>`5 6` | `2 1`<br>`4 3`<br>`6 5` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `3 2 1 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `28 6`<br>`0 496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `3 5 2`<br>`11 13 7` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 6 8`<br>`5 7 3`<br>`9 2 4` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |

### 397. Shift right

Move all columns one step right with wraparound.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `3 1 2` |
| **The row and column counts differ** | `3 2`<br>`1 2`<br>`3 4`<br>`5 6` | `2 1`<br>`4 3`<br>`6 5` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 4 3 2` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `28 6`<br>`0 496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `5 2 3`<br>`13 7 11` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `6 8 1`<br>`7 3 5`<br>`2 4 9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |

### 398. Rotate the border clockwise

Shift the border one place clockwise. Leave interior cells fixed.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `3 1 2` |
| **Interior excluded** | `3 3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `4 1 2`<br>`7 5 3`<br>`8 9 6` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3`<br>`1`<br>`2` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 4 3 2` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `496 6`<br>`0 28` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `7 2 3`<br>`11 13 5` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `3 8 1`<br>`4 5 6`<br>`9 2 7` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `-1 9 -2 9`<br>`9 10 10 0`<br>`1 0 9 -1` |

### 399. Rotate the border counterclockwise

Shift the border one place counterclockwise. Leave interior cells fixed.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `2 3 1` |
| **Interior excluded** | `3 3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `2 3 6`<br>`1 5 9`<br>`4 7 8` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2`<br>`3`<br>`1` |
| One descending row | `1 4`<br>`4 3 2 1` | `3 2 1 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `28 0`<br>`6 496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `3 5 13`<br>`2 7 11` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 6 7`<br>`8 5 2`<br>`3 4 9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `-2 9 0 -1`<br>`9 10 10 9`<br>`-1 9 1 0` |

### 400. Remove one row

Delete row k.

- **Input** One integer matrix A. Next line gives row index k.
- **Output** Print the resulting matrix. Print `EMPTY` if no cells remain.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only row** | `1 1`<br>`1`<br>`1` | `EMPTY` |
| **First row** | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `2`<br>`3` |
| **Last row** | `2 3`<br>`1 2 3`<br>`4 5 6`<br>`2` | `1 2 3` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `EMPTY` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3` | `1`<br>`2` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `EMPTY` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`2` | `2 3 5` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `-10000 10000` |

### 401. Remove one column

Delete column k.

- **Input** One integer matrix A. Next line gives column index k.
- **Output** Print the resulting matrix. Print `EMPTY` if no cells remain.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only column** | `1 1`<br>`1`<br>`1` | `EMPTY` |
| **First column** | `1 3`<br>`1 2 3`<br>`1` | `2 3` |
| **Middle column** | `2 3`<br>`1 2 3`<br>`4 5 6`<br>`2` | `1 3`<br>`4 6` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `EMPTY` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0`<br>`0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `EMPTY` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1`<br>`-2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `28`<br>`0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`3` | `2 3`<br>`7 11` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `1 6`<br>`5 7`<br>`9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `-10000`<br>`10000` |

### 402. Rotate 90 degrees clockwise

Rotate 90 degrees clockwise about the matrix center.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `1`<br>`2`<br>`3` |
| **The row and column counts differ** | `2 3`<br>`1 2 3`<br>`4 5 6` | `4 1`<br>`5 2`<br>`6 3` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3 2 1` |
| One descending row | `1 4`<br>`4 3 2 1` | `4`<br>`3`<br>`2`<br>`1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `496 6`<br>`0 28` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `7 2`<br>`11 3`<br>`13 5` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `4 3 8`<br>`9 5 1`<br>`2 7 6` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |

### 403. Rotate 180 degrees

Rotate 180 degrees about the matrix center.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `3 2 1` |
| **The row and column counts differ** | `2 3`<br>`1 2 3`<br>`4 5 6` | `6 5 4`<br>`3 2 1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3`<br>`2`<br>`1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0 496`<br>`28 6` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `13 11 7`<br>`5 3 2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `2 9 4`<br>`7 5 3`<br>`6 1 8` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 404. Rotate 270 degrees clockwise

Rotate 270 degrees clockwise about the matrix center.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `3`<br>`2`<br>`1` |
| **The row and column counts differ** | `2 3`<br>`1 2 3`<br>`4 5 6` | `3 6`<br>`2 5`<br>`1 4` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1 2 3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1`<br>`2`<br>`3`<br>`4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `28 0`<br>`6 496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `5 13`<br>`3 11`<br>`2 7` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `6 7 2`<br>`1 5 9`<br>`8 3 4` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |

### 405. Reflect across the vertical axis

Reflect across the vertical axis through the center.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `3 2 1` |
| **The row and column counts differ** | `2 3`<br>`1 2 3`<br>`4 5 6` | `3 2 1`<br>`6 5 4` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `28 6`<br>`0 496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `5 3 2`<br>`13 11 7` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `6 1 8`<br>`7 5 3`<br>`2 9 4` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |

### 406. Reflect across the horizontal axis

Reflect across the horizontal axis through the center.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `1 2 3` |
| **The row and column counts differ** | `2 3`<br>`1 2 3`<br>`4 5 6` | `4 5 6`<br>`1 2 3` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3`<br>`2`<br>`1` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `496 0`<br>`6 28` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `7 11 13`<br>`2 3 5` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `4 9 2`<br>`3 5 7`<br>`8 1 6` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |

### 407. Sort a row in ascending order

Sort only row k in ascending order.

- **Input** One integer matrix A. Next line gives row index k.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0`<br>`1` | `0` |
| **Equal entries occupy different positions** | `1 3`<br>`3 1 3`<br>`1` | `1 3 3` |
| **Middle row** | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6`<br>`2` | `9 4 1`<br>`3 5 8`<br>`2 7 6` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`2` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `1 6 8`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `-10000 10000`<br>`-10000 10000` |

### 408. Sort a row in descending order

Sort only row k in descending order.

- **Input** One integer matrix A. Next line gives row index k.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ m.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0`<br>`1` | `0` |
| **Equal entries occupy different positions** | `1 3`<br>`3 1 3`<br>`1` | `3 3 1` |
| **Middle row** | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6`<br>`2` | `9 4 1`<br>`8 5 3`<br>`2 7 6` |
| One positive entry | `1 1`<br>`1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1 -2`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `28 6`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`2` | `2 3 5`<br>`13 11 7` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `8 6 1`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `-10000 10000`<br>`10000 -10000` |

### 409. Sort a column in ascending order

Sort only column k in ascending order.

- **Input** One integer matrix A. Next line gives column index k.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Single entry** | `1 1`<br>`1`<br>`1` | `1` |
| **Equal entries** | `2 1`<br>`2`<br>`2`<br>`1` | `2`<br>`2` |
| **Unsorted column** | `3 2`<br>`4 2`<br>`3 1`<br>`1 3`<br>`2` | `4 1`<br>`3 2`<br>`1 3` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`3` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `3 1 6`<br>`4 5 7`<br>`8 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `-10000 -10000`<br>`10000 10000` |

### 410. Sort a column in descending order

Sort only column k in descending order.

- **Input** One integer matrix A. Next line gives column index k.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Single entry** | `1 1`<br>`1`<br>`1` | `1` |
| **Equal entries** | `2 1`<br>`2`<br>`2`<br>`1` | `2`<br>`2` |
| **Unsorted column** | `3 2`<br>`4 2`<br>`3 1`<br>`1 3`<br>`2` | `4 3`<br>`3 2`<br>`1 1` |
| One negative entry | `1 1`<br>`-1`<br>`1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`1` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`1` | `3`<br>`2`<br>`1` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`2` | `1 1`<br>`-2 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`1` | `496 28`<br>`6 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`3` | `2 3 13`<br>`7 11 5` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1` | `8 1 6`<br>`4 5 7`<br>`3 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `-10000 10000`<br>`10000 -10000` |

### 411. Extract even entries

List all even entries in descending order.

- **Input** One integer matrix A.
- **Output** Print the sorted list, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One odd** | `1 1`<br>`1` | `EMPTY` |
| **Even row** | `1 2`<br>`0 2` | `2 0` |
| **Mixed parity** | `2 3`<br>`3 4 5`<br>`6 -4 2` | `6 4 2 -4` |
| One negative entry | `1 1`<br>`-1` | `EMPTY` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0 0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 2` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `496 28 6 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 6 4 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 10000 -10000 -10000` |

### 412. Extract primes

List all primes in ascending order.

- **Input** One integer matrix A.
- **Output** Print the sorted list, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `1 1`<br>`1` | `EMPTY` |
| **Repeated prime** | `1 2`<br>`2 2` | `2 2` |
| **Mixed values** | `2 3`<br>`9 3 4`<br>`7 11 -5` | `3 7 11` |
| One negative entry | `1 1`<br>`-1` | `EMPTY` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `EMPTY` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `2 3` |
| One descending row | `1 4`<br>`4 3 2 1` | `2 3` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `EMPTY` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `EMPTY` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5 7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `2 3 5 7` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `EMPTY` |

### 413. Alternating row order

Sort odd rows descending and even rows ascending.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Equal entries occupy different positions** | `1 3`<br>`3 1 3` | `3 3 1` |
| **Interior cell** | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `9 4 1`<br>`3 5 8`<br>`7 6 2` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `28 6`<br>`0 496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `5 3 2`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 6 1`<br>`3 5 7`<br>`9 4 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 -10000`<br>`-10000 10000` |

### 414. Alternating column order

Sort odd columns ascending and even columns descending.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Equal entries occupy different positions** | `1 3`<br>`3 1 3` | `3 1 3` |
| **Interior cell** | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `2 7 1`<br>`5 4 6`<br>`9 3 8` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 11 5`<br>`7 3 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `3 9 2`<br>`4 5 6`<br>`8 1 7` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 415. Two ways to order all entries

Sort all entries in ascending row-major order.

- **Input** One integer matrix A. Next line gives a mode.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 30, −10⁴ ≤ aᵢⱼ ≤ 10⁴. B allows a buffer. I permits only constant auxiliary space for sorting.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0`<br>`I` | `0` |
| **Buffer mode** | `1 3`<br>`4 2 2`<br>`B` | `2 2 4` |
| **In place** | `2 3`<br>`3 -2 4`<br>`2 0 9`<br>`I` | `-2 0 2`<br>`3 4 9` |
| One positive entry | `1 1`<br>`1`<br>`I` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`B` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`I` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`B` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`I` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`B` | `-2 -2`<br>`1 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`I` | `0 6`<br>`28 496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`B` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`I` | `1 2 3`<br>`4 5 6`<br>`7 8 9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`B` | `-10000 -10000`<br>`10000 10000` |

### 416. Two ways to order positive entries

Sort positive entries in ascending row-major order. Other positions stay fixed.

- **Input** One integer matrix A. Next line gives a mode.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 30, −10⁴ ≤ aᵢⱼ ≤ 10⁴. B allows a buffer. I permits only constant auxiliary space for sorting.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0`<br>`I` | `0` |
| **Buffer mode** | `1 3`<br>`4 2 2`<br>`B` | `2 2 4` |
| **In place** | `2 3`<br>`3 -2 4`<br>`2 0 9`<br>`I` | `2 -2 3`<br>`4 0 9` |
| One positive entry | `1 1`<br>`1`<br>`I` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`B` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`I` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`B` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`I` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`B` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`I` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`B` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`I` | `1 2 3`<br>`4 5 6`<br>`7 8 9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`B` | `-10000 10000`<br>`10000 -10000` |

### 417. Two ways to order even entries

Sort even entries in descending row-major order. Other positions stay fixed.

- **Input** One integer matrix A. Next line gives a mode.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 30, −10⁴ ≤ aᵢⱼ ≤ 10⁴. B allows a buffer. I permits only constant auxiliary space for sorting.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0`<br>`I` | `0` |
| **Buffer mode** | `1 3`<br>`4 2 2`<br>`B` | `4 2 2` |
| **In place** | `2 3`<br>`3 -2 4`<br>`2 0 9`<br>`I` | `3 4 2`<br>`0 -2 9` |
| One positive entry | `1 1`<br>`1`<br>`I` | `1` |
| One negative entry | `1 1`<br>`-1`<br>`B` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0`<br>`I` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3`<br>`B` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1`<br>`I` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1`<br>`B` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0`<br>`I` | `496 28`<br>`6 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13`<br>`B` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`I` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000`<br>`B` | `10000 10000`<br>`-10000 -10000` |

### 418. Separate signs

Sort negatives ascending and positives descending, keeping zeros fixed. Keep each group in its original slots.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Equal entries occupy different positions** | `1 3`<br>`2 2 1` | `2 2 1` |
| **Positive and negative values occur together** | `2 3`<br>`3 -1 2`<br>`4 -2 0` | `4 -2 3`<br>`2 -1 0` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3`<br>`2`<br>`1` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `496 28`<br>`6 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `13 11 7`<br>`5 3 2` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `9 8 7`<br>`6 5 4`<br>`3 2 1` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 419. Separate parities

Sort evens ascending and odds descending. Keep each group in its original slots.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Equal entries occupy different positions** | `1 3`<br>`2 2 1` | `2 2 1` |
| **Positive and negative values occur together** | `2 3`<br>`3 -1 2`<br>`4 -2 0` | `3 -1 -2`<br>`0 2 4` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3`<br>`2`<br>`1` |
| One descending row | `1 4`<br>`4 3 2 1` | `2 3 4 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0 6`<br>`28 496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 13 11`<br>`7 5 3` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `2 9 4`<br>`7 5 3`<br>`6 1 8` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 -10000`<br>`10000 10000` |

### 420. Ordered border

Sort all border values in ascending clockwise order. Leave all other cells fixed.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Equal entries occupy different positions** | `1 3`<br>`3 1 3` | `1 3 3` |
| **Interior cell** | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `1 2 4`<br>`9 3 5`<br>`8 7 6` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 -2`<br>`1 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0 6`<br>`496 28` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`13 11 7` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2 3`<br>`9 5 4`<br>`8 7 6` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 -10000`<br>`10000 10000` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `-2 -1 -1 0`<br>`9 10 10 0`<br>`9 9 9 1` |

### 421. Ordered positive border

Sort only positive border values in ascending clockwise order. Leave all other cells fixed.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No entry is strictly positive** | `1 1`<br>`0` | `0` |
| **Negative fixed** | `1 3`<br>`2 -1 1` | `1 -1 2` |
| **Interior fixed** | `3 3`<br>`3 0 2`<br>`-1 4 5`<br>`9 7 8` | `2 0 3`<br>`-1 4 5`<br>`9 8 7` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`13 11 7` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2 3`<br>`9 5 4`<br>`8 7 6` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `1 -2 9 0`<br>`-1 10 10 -1`<br>`9 9 0 9` |

### 422. Order rows by sum

Sort rows by increasing sum, retaining input order for ties.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Tied sums** | `2 2`<br>`2 1`<br>`1 2` | `2 1`<br>`1 2` |
| **Negative entries** | `3 2`<br>`3 2`<br>`1 0`<br>`-1 1` | `-1 1`<br>`1 0`<br>`3 2` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 423. Spiral order

Place all entries in ascending order along a clockwise inward spiral, starting at the top left and moving right.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Equal entries occupy different positions** | `1 3`<br>`3 1 3` | `1 3 3` |
| **Interior cell** | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `1 2 3`<br>`8 9 4`<br>`7 6 5` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 -2`<br>`1 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0 6`<br>`496 28` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`13 11 7` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2 3`<br>`8 9 4`<br>`7 6 5` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 -10000`<br>`10000 10000` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `-2 -1 -1 0`<br>`9 10 10 0`<br>`9 9 9 1` |

### 424. Zigzag order

Place sorted entries along alternating rows, starting left to right on row 1.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Equal entries occupy different positions** | `1 3`<br>`3 1 3` | `1 3 3` |
| **Interior cell** | `3 3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `1 2 3`<br>`6 5 4`<br>`7 8 9` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 3 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 -2`<br>`1 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `0 6`<br>`496 28` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`13 11 7` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2 3`<br>`6 5 4`<br>`7 8 9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 -10000`<br>`10000 10000` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `-2 -1 -1 0`<br>`9 9 1 0`<br>`9 9 10 10` |

### 425. Extract negative entries

List all negative entries in descending order.

- **Input** One decimal matrix A.
- **Output** Print the sorted list, or `EMPTY`.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `EMPTY` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `-1.5 -1.5 -2` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `-1 -3.5` |
| One positive entry | `1 1`<br>`1` | `EMPTY` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `EMPTY` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `EMPTY` |
| One descending row | `1 4`<br>`4 3 2 1` | `EMPTY` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2 -2` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `-0.5 -1.51` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `EMPTY` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `EMPTY` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 -10000` |

### 426. Absolute matrix

Build B with bᵢⱼ = ∣aᵢⱼ∣.

- **Input** One decimal matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One zero entry** | `1 1`<br>`0` | `0` |
| **No entry is zero or positive** | `1 3`<br>`-1.5 -2 -1.5` | `1.5 2 1.5` |
| **Positive and negative values occur together** | `2 3`<br>`2.5 0 -1`<br>`1 -3.5 2.5` | `2.5 0 1`<br>`1 3.5 2.5` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2`<br>`2 1` |
| Includes 0.5 and −0.5 | `2 2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0.5 0.5`<br>`1.49 1.51` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 10000`<br>`10000 10000` |

### 427. Row or column maximum

Set bᵢⱼ to the largest entry in row i or column j of A.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`0` | `0` |
| **Only one row, with no cells above or below** | `1 3`<br>`3 1 -2` | `3 3 3` |
| **The row and column counts differ** | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `2 4 2`<br>`4 4 4` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `3`<br>`3`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 4 4 4` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 1`<br>`1 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `496 28`<br>`496 496` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `7 11 13`<br>`13 13 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 9 8`<br>`8 9 7`<br>`9 9 9` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `10000 10000`<br>`10000 10000` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `9 10 10 9`<br>`10 10 10 10`<br>`9 10 10 9` |

### 428. Positive neighbors

Set bᵢⱼ to the number of positive neighbors of cell (i, j).

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **An isolated cell has no neighbors** | `1 1`<br>`0` | `0` |
| **Plateau** | `1 3`<br>`1 1 1` | `1 2 1` |
| **Unequal neighbors** | `3 3`<br>`1 2 1`<br>`0 -1 0`<br>`3 3 1` | `1 2 1`<br>`4 6 4`<br>`1 2 1` |
| One positive entry | `1 1`<br>`1` | `0` |
| One negative entry | `1 1`<br>`-1` | `0` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`1` |
| One descending row | `1 4`<br>`4 3 2 1` | `1 2 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 2`<br>`2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `2 2`<br>`2 3` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `3 5 3`<br>`3 5 3` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `3 5 3`<br>`5 8 5`<br>`3 5 3` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `2 1`<br>`1 2` |
| Tied interior maxima and equal corners | `3 4`<br>`9 -2 9 0`<br>`-1 10 10 -1`<br>`9 1 0 9` | `1 4 2 2`<br>`4 5 4 3`<br>`2 3 4 1` |

## Unit 07. Square matrices

[Contents](#contents) · [Conventions](#conventions)

**Square input.** An order-n square starts with n alone followed by n rows of n entries. Print only the rows. For a secondary diagonal, read from the top right to the bottom left. Strict triangles exclude their diagonal.

The main diagonal runs from top left to bottom right. For either diagonal, “above” and “below” refer to the position of a cell relative to the diagonal in its column.

Jump to exercises [429](#429-read-integer-matrix) · [449](#449-best-square-block) · [469](#469-matrix-sum).

### 429. Read integer matrix

Read the matrix in row order.

- **Input** One square integer matrix A.
- **Output** Print the rows unchanged.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `3 3`<br>`1 1` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 4 -3`<br>`1 0 -5`<br>`6 2 3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1 2`<br>`3 4` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `4 3`<br>`2 1` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `6 28`<br>`496 0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `2 3 5`<br>`7 11 13`<br>`0 -1 4` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 430. Read decimal matrix

Read the matrix in row order.

- **Input** One square decimal matrix A.
- **Output** Print the rows unchanged.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Symmetric** | `2`<br>`1.5 -2`<br>`-2 1.5` | `1.5 -2`<br>`-2 1.5` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 4 -3`<br>`1 0 -5`<br>`6 2 3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1 2`<br>`3 4` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `4 3`<br>`2 1` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Includes 0.5 and −0.5 | `2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0.5 -0.5`<br>`1.49 -1.51` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `2 3 5`<br>`7 11 13`<br>`0 -1 4` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 431. Traverse integer regions

Print the chosen region in row-major order. M is the main diagonal and A the other diagonal. U and L select cells strictly above or below the named diagonal.

- **Input** One square integer matrix A. Next line gives one region code.
- **Output** For `ALL` print the matrix. Otherwise print one list, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. Allowed codes are `ALL`, M, MU, ML, A, AU, AL.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No cells belong to this region** | `1`<br>`0`<br>`MU` | `EMPTY` |
| **Main diagonal** | `2`<br>`3 3`<br>`1 1`<br>`M` | `3 1` |
| **Below secondary** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3`<br>`AL` | `-5 2 3` |
| All rows and columns | `1`<br>`1`<br>`ALL` | `1` |
| Main diagonal only | `1`<br>`-1`<br>`M` | `-1` |
| Secondary diagonal only | `2`<br>`0 0`<br>`0 0`<br>`A` | `0 0` |
| Strictly above the main diagonal | `2`<br>`1 2`<br>`3 4`<br>`MU` | `2` |
| Strictly below the main diagonal | `2`<br>`4 3`<br>`2 1`<br>`ML` | `2` |
| Strictly above the secondary diagonal | `2`<br>`1 -2`<br>`-2 1`<br>`AU` | `1` |
| Strictly below the secondary diagonal | `2`<br>`6 28`<br>`496 0`<br>`AL` | `0` |
| Secondary diagonal only | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4`<br>`A` | `5 11 0` |
| Main diagonal only | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`M` | `8 5 2` |
| All rows and columns | `2`<br>`-10000 10000`<br>`10000 -10000`<br>`ALL` | `-10000 10000`<br>`10000 -10000` |
| All rows and columns | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`ALL` | `1 2 3`<br>`4 5 6`<br>`7 8 9` |
| Main diagonal only | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`M` | `1 5 9` |
| Strictly above the main diagonal | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`MU` | `2 3 6` |
| Strictly below the main diagonal | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`ML` | `4 7 8` |
| Secondary diagonal only | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`A` | `3 5 7` |
| Strictly above the secondary diagonal | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`AU` | `1 2 4` |
| Strictly below the secondary diagonal | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`AL` | `6 8 9` |

### 432. Traverse decimal regions

Print the chosen region in row-major order. M is the main diagonal and A the other diagonal. U and L select cells strictly above or below the named diagonal.

- **Input** One square decimal matrix A. Next line gives one region code.
- **Output** For `ALL` print the matrix. Otherwise print one list, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. Allowed codes are `ALL`, M, MU, ML, A, AU, AL.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0`<br>`A` | `0` |
| **Above secondary** | `2`<br>`1.5 -2`<br>`-2 1.5`<br>`AU` | `1.5` |
| **Below main** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3`<br>`ML` | `1 6 2` |
| All rows and columns | `1`<br>`1`<br>`ALL` | `1` |
| Main diagonal only | `1`<br>`-1`<br>`M` | `-1` |
| Secondary diagonal only | `2`<br>`0 0`<br>`0 0`<br>`A` | `0 0` |
| Strictly above the main diagonal | `2`<br>`1 2`<br>`3 4`<br>`MU` | `2` |
| Strictly below the main diagonal | `2`<br>`4 3`<br>`2 1`<br>`ML` | `2` |
| Strictly above the secondary diagonal | `2`<br>`1 -2`<br>`-2 1`<br>`AU` | `1` |
| Strictly below the secondary diagonal | `2`<br>`0.5 -0.5`<br>`1.49 -1.51`<br>`AL` | `-1.51` |
| Secondary diagonal only | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4`<br>`A` | `5 11 0` |
| Main diagonal only | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`M` | `8 5 2` |
| All rows and columns | `2`<br>`-10000 10000`<br>`10000 -10000`<br>`ALL` | `-10000 10000`<br>`10000 -10000` |
| All rows and columns | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`ALL` | `1 2 3`<br>`4 5 6`<br>`7 8 9` |
| Main diagonal only | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`M` | `1 5 9` |
| Strictly above the main diagonal | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`MU` | `2 3 6` |
| Strictly below the main diagonal | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`ML` | `4 7 8` |
| Secondary diagonal only | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`A` | `3 5 7` |
| Strictly above the secondary diagonal | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`AU` | `1 2 4` |
| Strictly below the secondary diagonal | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`AL` | `6 8 9` |

### 433. Global maximum

Find the largest entry.

- **Input** One square decimal matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Symmetric** | `2`<br>`1.5 -2`<br>`-2 1.5` | `1.5` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `6` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `4` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `4` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1` |
| Includes 0.5 and −0.5 | `2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `1.49` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `13` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `9` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 434. Even below 2015

Does any even entry fall strictly below 2015?

- **Input** One square integer matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Above limit** | `1`<br>`2016` | `0` |
| **Below limit** | `2`<br>`2014 2015`<br>`2015 2017` | `1` |
| **Nonpositive** | `2`<br>`0 -1`<br>`-2 9` | `1` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Around the cutoff | `2`<br>`2014 2015`<br>`2016 2017` | `1` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `1` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `1` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `1` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `1` |

### 435. Prime count in a square

Count all prime entries.

- **Input** One square integer matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `1`<br>`1` | `0` |
| **Repeated prime** | `2`<br>`2 2`<br>`4 1` | `2` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `3` |
| One negative entry | `1`<br>`-1` | `0` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `2` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `2` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `0` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `6` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `4` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 436. Negative sum

Add all negative entries.

- **Input** One square decimal matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Symmetric** | `2`<br>`1.5 -2`<br>`-2 1.5` | `-4` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `-8` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `0` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `0` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-4` |
| Includes 0.5 and −0.5 | `2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `-2.01` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `-1` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-20000` |

### 437. Order the matrix

Sort all entries in ascending row-major order.

- **Input** One square decimal matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Symmetric** | `2`<br>`1.5 -2`<br>`-2 1.5` | `-2 -2`<br>`1.5 1.5` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `-5 -3 0`<br>`1 2 2`<br>`3 4 6` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1 2`<br>`3 4` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `1 2`<br>`3 4` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-2 -2`<br>`1 1` |
| Includes 0.5 and −0.5 | `2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `-1.51 -0.5`<br>`0.5 1.49` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `-1 0 2`<br>`3 4 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2 3`<br>`4 5 6`<br>`7 8 9` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 -10000`<br>`10000 10000` |

### 438. Sum above the main diagonal

Sum the entries strictly above the main diagonal.

- **Input** One square integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **There are no off-diagonal positions** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `3` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `-4` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `2` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `3` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `28` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `21` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `14` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 439. Sum below the main diagonal

Sum the entries strictly below the main diagonal.

- **Input** One square integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **There are no off-diagonal positions** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `1` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `9` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `3` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `2` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `496` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `6` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `16` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 440. Sum on the main diagonal

Sum the entries on the main diagonal.

- **Input** One square integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `4` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `5` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `5` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `6` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `17` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `15` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-20000` |

### 441. Sum on the secondary diagonal

Sum the entries on the secondary diagonal.

- **Input** One square integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `4` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `5` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `5` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-4` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `524` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `16` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `15` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `20000` |

### 442. Even border sum

Sum the even entries on the border.

- **Input** One square integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `0` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `14` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `6` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `6` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-4` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `530` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `6` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `20` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 443. Maximum above the main diagonal

Find the largest of the entries strictly above the main diagonal.

- **Input** One square integer matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **There are no off-diagonal positions** | `1`<br>`0` | `NONE` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `3` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `4` |
| One positive entry | `1`<br>`1` | `NONE` |
| One negative entry | `1`<br>`-1` | `NONE` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `2` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `3` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `28` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `13` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `7` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 444. Minimum below the main diagonal

Find the smallest of the entries strictly below the main diagonal.

- **Input** One square integer matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **There are no off-diagonal positions** | `1`<br>`0` | `NONE` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `1` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `1` |
| One positive entry | `1`<br>`1` | `NONE` |
| One negative entry | `1`<br>`-1` | `NONE` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `3` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `2` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `496` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `-1` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `3` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 445. Maximum on the main diagonal

Find the largest of the entries on the main diagonal.

- **Input** One square integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `3` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `4` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `4` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `6` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `11` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-10000` |

### 446. Maximum on the secondary diagonal

Find the largest of the entries on the secondary diagonal.

- **Input** One square integer matrix A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `3` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `6` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `3` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `3` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `496` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `11` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `6` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `10000` |

### 447. Largest prime

Find the largest prime entry.

- **Input** One square integer matrix A.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `1`<br>`1` | `NONE` |
| **Repeated prime** | `2`<br>`2 2`<br>`4 1` | `2` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `3` |
| One negative entry | `1`<br>`-1` | `NONE` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `NONE` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `3` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `3` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `NONE` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `NONE` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `13` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `7` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `NONE` |

### 448. Nearest two entries

Which two different cells have values with the smallest absolute difference?

- **Input** One square integer matrix A.
- **Output** Print the lexicographically smallest sorted value pair, or `NONE`.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A pair needs two different cells** | `1`<br>`0` | `NONE` |
| **Equal entries allow a zero gap** | `2`<br>`3 3`<br>`1 1` | `1 1` |
| **Equal entries occur at different positions** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 2` |
| One positive entry | `1`<br>`1` | `NONE` |
| One negative entry | `1`<br>`-1` | `NONE` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1 2` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `1 2` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-2 -2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `0 6` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `-1 0` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1 2` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 -10000` |

### 449. Best square block

Find the contiguous k × k block with largest sum.

- **Input** One square integer matrix A. Next line gives an integer k.
- **Output** Print its sum and top-left row and column. Take the first tied block.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ k ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **There is only one possible block** | `1`<br>`-1`<br>`1` | `-1 1 1` |
| **The first tied corner wins** | `2`<br>`2 1`<br>`1 2`<br>`1` | `2 1 1` |
| **The best block starts away from both edges** | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9`<br>`2` | `28 2 2` |
| One positive entry | `1`<br>`1`<br>`1` | `1 1 1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0`<br>`1` | `0 1 1` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4`<br>`2` | `10 1 1` |
| Reverse order | `2`<br>`4 3`<br>`2 1`<br>`1` | `4 1 1` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1`<br>`2` | `-2 1 1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0`<br>`1` | `496 2 1` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4`<br>`2` | `32 1 2` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`2` | `23 2 2` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000`<br>`2` | `0 1 1` |

### 450. Matching reflections

Count equal pairs of cells reflected across the main diagonal. Exclude the diagonal itself.

- **Input** One square decimal matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **There are no off-diagonal positions** | `1`<br>`0` | `0` |
| **Symmetric** | `2`<br>`1.5 -2`<br>`-2 1.5` | `1` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `0` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `1` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `0` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `0` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1` |
| Includes 0.5 and −0.5 | `2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `0` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `1` |
| Exchanged identity rows | `3`<br>`0 1 0`<br>`1 0 0`<br>`0 0 1` | `3` |
| Zero row with dependent rows | `3`<br>`1 2 -1`<br>`0 0 0`<br>`2 4 -2` | `0` |

### 451. Decreasing row count

How many rows decrease strictly?

- **Input** One square integer matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `1` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `0` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `0` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `2` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `1` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `0` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `1` |

### 452. Count local maxima

Count strict local maxima.

- **Input** One square decimal matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **An isolated cell has no neighbors** | `1`<br>`0` | `0` |
| **Symmetric** | `2`<br>`1.5 -2`<br>`-2 1.5` | `0` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `3` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `1` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `0` |
| Includes 0.5 and −0.5 | `2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `1` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `1` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `2` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 453. Positive count on the main diagonal

Count the positive entries on the main diagonal.

- **Input** One square integer matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `2` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `0` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `2` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `2` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `1` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `3` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `3` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 454. Negative count on the secondary diagonal

Count the negative entries on the secondary diagonal.

- **Input** One square integer matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `0` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `1` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `0` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `0` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `0` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 455. Even count above the diagonal

Count the even entries strictly above the main diagonal.

- **Input** One square integer matrix A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **There are no off-diagonal positions** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `0` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `1` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `1` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `0` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `1` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `0` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `1` |

### 456. Main diagonal strictly increasing

Is the main diagonal strictly increasing?

- **Input** One square decimal matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`2` | `1` |
| **Equal entries** | `2`<br>`3 0`<br>`1 3` | `0` |
| **Increasing diagonal** | `3`<br>`-3 2 4`<br>`8 0 9`<br>`2 3 1` | `1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `0` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `0` |
| Includes 0.5 and −0.5 | `2`<br>`0.5 -0.5`<br>`1.49 -1.51` | `0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `0` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

### 457. Matrix symmetric across its main diagonal

Is the matrix symmetric across its main diagonal?

- **Input** One square integer matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`2` | `1` |
| **Symmetric** | `2`<br>`1 2`<br>`2 1` | `1` |
| **Asymmetric** | `3`<br>`1 2 3`<br>`4 5 2`<br>`7 4 1` | `0` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `1` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `0` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `0` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `0` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `1` |
| Exchanged identity rows | `3`<br>`0 1 0`<br>`1 0 0`<br>`0 0 1` | `1` |
| Zero row with dependent rows | `3`<br>`1 2 -1`<br>`0 0 0`<br>`2 4 -2` | `0` |

### 458. Matrix symmetric across its secondary diagonal

Is the matrix symmetric across its secondary diagonal?

- **Input** One square integer matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`1` | `1` |
| **Asymmetric** | `2`<br>`1 2`<br>`3 4` | `0` |
| **Symmetric** | `3`<br>`1 2 3`<br>`4 5 2`<br>`7 4 1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `1` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `0` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `0` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `1` |
| Exchanged identity rows | `3`<br>`0 1 0`<br>`1 0 0`<br>`0 0 1` | `0` |
| Zero row with dependent rows | `3`<br>`1 2 -1`<br>`0 0 0`<br>`2 4 -2` | `0` |

### 459. Equal line sums

Do all row sums, column sums and both diagonal sums agree? Repeated values are allowed.

- **Input** One square integer matrix A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All required lines share one cell** | `1`<br>`5` | `1` |
| **At least one diagonal sum differs** | `2`<br>`1 2`<br>`2 1` | `0` |
| **All required sums agree** | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `1` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `0` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `0` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `0` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `0` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `0` |
| Exchanged identity rows | `3`<br>`0 1 0`<br>`1 0 0`<br>`0 0 1` | `0` |
| Zero row with dependent rows | `3`<br>`1 2 -1`<br>`0 0 0`<br>`2 4 -2` | `0` |

### 460. Order the main diagonal

Sort only the main diagonal in ascending row-major order.

- **Input** One square integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `1 3`<br>`1 3` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `0 4 -3`<br>`1 2 -5`<br>`6 2 3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1 2`<br>`3 4` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `1 3`<br>`2 4` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `0 28`<br>`496 6` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `2 3 5`<br>`7 4 13`<br>`0 -1 11` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `2 1 6`<br>`3 5 7`<br>`4 9 8` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 461. Order the secondary diagonal

Sort only the secondary diagonal in descending row-major order.

- **Input** One square integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `3 3`<br>`1 1` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 4 6`<br>`1 0 -5`<br>`-3 2 3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1 3`<br>`2 4` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `4 3`<br>`2 1` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `6 496`<br>`28 0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `2 3 11`<br>`7 5 13`<br>`0 -1 4` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 462. Exchange rows

Swap rows p and q. Equal indices leave the matrix unchanged.

- **Input** One square integer matrix A. Next line gives row indices p, q.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ p, q ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Both indices refer to the same position** | `1`<br>`0`<br>`1 1` | `0` |
| **Both rows** | `2`<br>`3 3`<br>`1 1`<br>`1 2` | `1 1`<br>`3 3` |
| **First two rows** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3`<br>`1 2` | `1 0 -5`<br>`2 4 -3`<br>`6 2 3` |
| One positive entry | `1`<br>`1`<br>`1 1` | `1` |
| One negative entry | `1`<br>`-1`<br>`1 1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0`<br>`1 2` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4`<br>`2 2` | `1 2`<br>`3 4` |
| Reverse order | `2`<br>`4 3`<br>`2 1`<br>`1 2` | `2 1`<br>`4 3` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1`<br>`1 2` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0`<br>`2 2` | `6 28`<br>`496 0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4`<br>`1 3` | `0 -1 4`<br>`7 11 13`<br>`2 3 5` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1 3` | `4 9 2`<br>`3 5 7`<br>`8 1 6` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000`<br>`2 2` | `-10000 10000`<br>`10000 -10000` |

### 463. Exchange columns

Swap columns p and q. Equal indices leave the matrix unchanged.

- **Input** One square integer matrix A. Next line gives column indices p, q.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. 1 ≤ p, q ≤ n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Both indices refer to the same position** | `1`<br>`0`<br>`1 1` | `0` |
| **Identical columns** | `2`<br>`3 3`<br>`1 1`<br>`1 2` | `3 3`<br>`1 1` |
| **Outer columns** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3`<br>`1 3` | `-3 4 2`<br>`-5 0 1`<br>`3 2 6` |
| One positive entry | `1`<br>`1`<br>`1 1` | `1` |
| One negative entry | `1`<br>`-1`<br>`1 1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0`<br>`1 2` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4`<br>`2 2` | `1 2`<br>`3 4` |
| Reverse order | `2`<br>`4 3`<br>`2 1`<br>`1 2` | `3 4`<br>`1 2` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1`<br>`1 2` | `-2 1`<br>`1 -2` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0`<br>`2 2` | `6 28`<br>`496 0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4`<br>`1 3` | `5 3 2`<br>`13 11 7`<br>`4 -1 0` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`1 3` | `6 1 8`<br>`7 5 3`<br>`2 9 4` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000`<br>`2 2` | `-10000 10000`<br>`10000 -10000` |

### 464. Row sum order

Sort rows by ascending sum. Keep tied rows in their original order.

- **Input** One square integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `1 1`<br>`3 3` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `1 0 -5`<br>`2 4 -3`<br>`6 2 3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `1 2`<br>`3 4` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `2 1`<br>`4 3` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `6 28`<br>`496 0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `0 -1 4`<br>`2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 465. Even entries first

Place all evens before the odds in row-major order, preserving the order within each group.

- **Input** One square integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0` | `0` |
| **Several cells have identical values** | `2`<br>`3 3`<br>`1 1` | `3 3`<br>`1 1` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 4 0`<br>`6 2 -3`<br>`1 -5 3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `2 4`<br>`1 3` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `4 2`<br>`3 1` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-2 -2`<br>`1 1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `6 28`<br>`496 0` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `2 0 4`<br>`3 5 7`<br>`11 13 -1` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 6 4`<br>`2 1 3`<br>`5 7 9` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### 466. Order the strict upper triangle

Sort only the strict upper triangle in ascending row-major order.

- **Input** One square integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 3 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Ascending input** | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `1 2 3`<br>`4 5 6`<br>`7 8 9` |
| **Unordered** | `3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `9 1 4`<br>`5 3 8`<br>`2 7 6` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 -5 -3`<br>`1 0 4`<br>`6 2 3` |
| Upper triangle with 5 distinct values in the matrix | `3`<br>`0 -4 0`<br>`1 0 0`<br>`2 -5 0` | `0 -4 0`<br>`1 0 0`<br>`2 -5 0` |
| Upper triangle with 7 distinct values in the matrix | `3`<br>`1 3 9`<br>`-1 1 -2`<br>`5 4 1` | `1 -2 3`<br>`-1 1 9`<br>`5 4 1` |
| Upper triangle with 5 distinct values in the matrix | `3`<br>`2 7 8`<br>`2 2 1`<br>`6 6 2` | `2 1 7`<br>`2 2 8`<br>`6 6 2` |
| Upper triangle with 7 distinct values in the matrix | `3`<br>`3 5 11`<br>`9 3 10`<br>`15 4 3` | `3 5 10`<br>`9 3 11`<br>`15 4 3` |
| Upper triangle with 6 distinct values in the matrix | `3`<br>`4 13 14`<br>`8 4 7`<br>`12 12 4` | `4 7 13`<br>`8 4 14`<br>`12 12 4` |
| Upper triangle with 7 distinct values in the matrix | `3`<br>`5 15 21`<br>`11 5 10`<br>`17 16 5` | `5 10 15`<br>`11 5 21`<br>`17 16 5` |
| Upper triangle with 6 distinct values in the matrix | `3`<br>`6 14 18`<br>`19 6 18`<br>`20 13 6` | `6 14 18`<br>`19 6 18`<br>`20 13 6` |
| Upper triangle with 9 distinct values in the matrix | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `2 3 5`<br>`7 11 13`<br>`0 -1 4` |
| Upper triangle with 9 distinct values in the matrix | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Upper triangle with 7 distinct values in the matrix | `3`<br>`9 23 29`<br>`27 9 28`<br>`33 22 9` | `9 23 28`<br>`27 9 29`<br>`33 22 9` |

### 467. Order the strict lower triangle

Sort only the strict lower triangle in descending row-major order.

- **Input** One square integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 3 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Ascending input** | `3`<br>`1 2 3`<br>`4 5 6`<br>`7 8 9` | `1 2 3`<br>`8 5 6`<br>`7 4 9` |
| **Unordered** | `3`<br>`9 4 1`<br>`5 3 8`<br>`2 7 6` | `9 4 1`<br>`7 3 8`<br>`5 2 6` |
| **Positive and negative values occur together** | `3`<br>`2 4 -3`<br>`1 0 -5`<br>`6 2 3` | `2 4 -3`<br>`6 0 -5`<br>`2 1 3` |
| Lower triangle with 5 distinct values in the matrix | `3`<br>`0 -4 0`<br>`1 0 0`<br>`2 -5 0` | `0 -4 0`<br>`2 0 0`<br>`1 -5 0` |
| Lower triangle with 7 distinct values in the matrix | `3`<br>`1 3 9`<br>`-1 1 -2`<br>`5 4 1` | `1 3 9`<br>`5 1 -2`<br>`4 -1 1` |
| Lower triangle with 5 distinct values in the matrix | `3`<br>`2 7 8`<br>`2 2 1`<br>`6 6 2` | `2 7 8`<br>`6 2 1`<br>`6 2 2` |
| Lower triangle with 7 distinct values in the matrix | `3`<br>`3 5 11`<br>`9 3 10`<br>`15 4 3` | `3 5 11`<br>`15 3 10`<br>`9 4 3` |
| Lower triangle with 6 distinct values in the matrix | `3`<br>`4 13 14`<br>`8 4 7`<br>`12 12 4` | `4 13 14`<br>`12 4 7`<br>`12 8 4` |
| Lower triangle with 7 distinct values in the matrix | `3`<br>`5 15 21`<br>`11 5 10`<br>`17 16 5` | `5 15 21`<br>`17 5 10`<br>`16 11 5` |
| Lower triangle with 6 distinct values in the matrix | `3`<br>`6 14 18`<br>`19 6 18`<br>`20 13 6` | `6 14 18`<br>`20 6 18`<br>`19 13 6` |
| Lower triangle with 9 distinct values in the matrix | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `2 3 5`<br>`7 11 13`<br>`0 -1 4` |
| Lower triangle with 9 distinct values in the matrix | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`9 5 7`<br>`4 3 2` |
| Lower triangle with 7 distinct values in the matrix | `3`<br>`9 23 29`<br>`27 9 28`<br>`33 22 9` | `9 23 29`<br>`33 9 28`<br>`27 22 9` |

### 468. Construct a magic square

Arrange 1, …, n² exactly once so that the sum of every row, column and both diagonals is the same.

- **Input** One integer n.
- **Output** Print any valid square, or `NONE` if impossible. Each example shows one possible output.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one cell and one allowed value** | `1` | `1` |
| **No order-two square meets the conditions** | `2` | `NONE` |
| **Order 3 with all line sums equal to 15** | `3` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Order 4 with all line sums equal to 34 | `4` | `16 2 3 13`<br>`5 11 10 8`<br>`9 7 6 12`<br>`4 14 15 1` |
| Order 5 with all line sums equal to 65 | `5` | `17 24 1 8 15`<br>`23 5 7 14 16`<br>`4 6 13 20 22`<br>`10 12 19 21 3`<br>`11 18 25 2 9` |
| Order 6 with all line sums equal to 111 | `6` | `35 1 6 26 19 24`<br>`3 32 7 21 23 25`<br>`31 9 2 22 27 20`<br>`8 28 33 17 10 15`<br>`30 5 34 12 14 16`<br>`4 36 29 13 18 11` |
| Order 7 with all line sums equal to 175 | `7` | `30 39 48 1 10 19 28`<br>`38 47 7 9 18 27 29`<br>`46 6 8 17 26 35 37`<br>`5 14 16 25 34 36 45`<br>`13 15 24 33 42 44 4`<br>`21 23 32 41 43 3 12`<br>`22 31 40 49 2 11 20` |
| Order 8 with all line sums equal to 260 | `8` | `64 2 3 61 60 6 7 57`<br>`9 55 54 12 13 51 50 16`<br>`17 47 46 20 21 43 42 24`<br>`40 26 27 37 36 30 31 33`<br>`32 34 35 29 28 38 39 25`<br>`41 23 22 44 45 19 18 48`<br>`49 15 14 52 53 11 10 56`<br>`8 58 59 5 4 62 63 1` |
| Order 9 with all line sums equal to 369 | `9` | `47 58 69 80 1 12 23 34 45`<br>`57 68 79 9 11 22 33 44 46`<br>`67 78 8 10 21 32 43 54 56`<br>`77 7 18 20 31 42 53 55 66`<br>`6 17 19 30 41 52 63 65 76`<br>`16 27 29 40 51 62 64 75 5`<br>`26 28 39 50 61 72 74 4 15`<br>`36 38 49 60 71 73 3 14 25`<br>`37 48 59 70 81 2 13 24 35` |
| Order 10 with all line sums equal to 505 | `10` | `92 99 1 8 15 67 74 51 58 40`<br>`98 80 7 14 16 73 55 57 64 41`<br>`4 81 88 20 22 54 56 63 70 47`<br>`85 87 19 21 3 60 62 69 71 28`<br>`86 93 25 2 9 61 68 75 52 34`<br>`17 24 76 83 90 42 49 26 33 65`<br>`23 5 82 89 91 48 30 32 39 66`<br>`79 6 13 95 97 29 31 38 45 72`<br>`10 12 94 96 78 35 37 44 46 53`<br>`11 18 100 77 84 36 43 50 27 59` |

### 469. Matrix sum

Compute A + B.

- **Input** Integer n once, then n rows of A and n rows of B, each with n integers.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0`<br>`3` | `3` |
| **Identity** | `2`<br>`1 2`<br>`3 4`<br>`1 0`<br>`0 1` | `2 2`<br>`3 5` |
| **Positive and negative values occur together** | `2`<br>`2 -1`<br>`0 3`<br>`1 2`<br>`3 4` | `3 1`<br>`3 7` |
| Both matrices contain a single 1 | `1`<br>`1`<br>`1` | `2` |
| Both matrices contain a single −1 | `1`<br>`-1`<br>`-1` | `-2` |
| All cells are zero | `2`<br>`0 0`<br>`0 0`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4`<br>`3 4`<br>`1 2` | `4 6`<br>`4 6` |
| Reverse order | `2`<br>`4 3`<br>`2 1`<br>`3 4`<br>`1 2` | `7 7`<br>`3 3` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1`<br>`-2 1`<br>`1 -2` | `-1 -1`<br>`-1 -1` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0`<br>`28 6`<br>`0 496` | `34 34`<br>`496 496` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4`<br>`0 -1 4`<br>`7 11 13`<br>`2 3 5` | `2 2 9`<br>`14 22 26`<br>`2 2 9` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`6 1 8`<br>`7 5 3`<br>`2 9 4` | `14 2 14`<br>`10 10 10`<br>`6 18 6` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000`<br>`10000 -10000`<br>`-10000 10000` | `0 0`<br>`0 0` |

### 470. Matrix difference

Compute A − B.

- **Input** Integer n once, then n rows of A and n rows of B, each with n integers.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0`<br>`3` | `-3` |
| **Identity** | `2`<br>`1 2`<br>`3 4`<br>`1 0`<br>`0 1` | `0 2`<br>`3 3` |
| **Positive and negative values occur together** | `2`<br>`2 -1`<br>`0 3`<br>`1 2`<br>`3 4` | `1 -3`<br>`-3 -1` |
| Both matrices contain a single 1 | `1`<br>`1`<br>`1` | `0` |
| Both matrices contain a single −1 | `1`<br>`-1`<br>`-1` | `0` |
| All cells are zero | `2`<br>`0 0`<br>`0 0`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4`<br>`3 4`<br>`1 2` | `-2 -2`<br>`2 2` |
| Reverse order | `2`<br>`4 3`<br>`2 1`<br>`3 4`<br>`1 2` | `1 -1`<br>`1 -1` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1`<br>`-2 1`<br>`1 -2` | `3 -3`<br>`-3 3` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0`<br>`28 6`<br>`0 496` | `-22 22`<br>`496 -496` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4`<br>`0 -1 4`<br>`7 11 13`<br>`2 3 5` | `2 4 1`<br>`0 0 0`<br>`-2 -4 -1` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`6 1 8`<br>`7 5 3`<br>`2 9 4` | `2 0 -2`<br>`-4 0 4`<br>`2 0 -2` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000`<br>`10000 -10000`<br>`-10000 10000` | `-20000 20000`<br>`20000 -20000` |

### 471. Matrix product

Compute AB.

- **Input** Integer n once, then n rows of A and n rows of B, each with n integers.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`0`<br>`3` | `0` |
| **Identity** | `2`<br>`1 2`<br>`3 4`<br>`1 0`<br>`0 1` | `1 2`<br>`3 4` |
| **Positive and negative values occur together** | `2`<br>`2 -1`<br>`0 3`<br>`1 2`<br>`3 4` | `-1 0`<br>`9 12` |
| Both matrices contain a single 1 | `1`<br>`1`<br>`1` | `1` |
| Both matrices contain a single −1 | `1`<br>`-1`<br>`-1` | `1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4`<br>`3 4`<br>`1 2` | `5 8`<br>`13 20` |
| Reverse order | `2`<br>`4 3`<br>`2 1`<br>`3 4`<br>`1 2` | `15 22`<br>`7 10` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1`<br>`-2 1`<br>`1 -2` | `-4 5`<br>`5 -4` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0`<br>`28 6`<br>`0 496` | `168 13924`<br>`13888 2976` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4`<br>`0 -1 4`<br>`7 11 13`<br>`2 3 5` | `31 46 72`<br>`103 153 236`<br>`1 1 7` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2`<br>`6 1 8`<br>`7 5 3`<br>`2 9 4` | `67 67 91`<br>`67 91 67`<br>`91 67 67` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000`<br>`10000 -10000`<br>`-10000 10000` | `-200000000 200000000`<br>`200000000 -200000000` |

### 472. Inverse matrix

Compute A⁻¹ if it exists.

- **Input** One square integer matrix A.
- **Output** Print the inverse, or `NONE` for a singular matrix.
- **Constraints** 1 ≤ n ≤ 25, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A nonzero scalar has an inverse** | `1`<br>`2` | `0.5` |
| **Dependent rows make the inverse undefined** | `2`<br>`1 2`<br>`2 4` | `NONE` |
| **A zero top-left entry can still give an inverse** | `2`<br>`0 1`<br>`2 3` | `-1.5 0.5`<br>`1 0` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `NONE` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `-2 1`<br>`1.5 -0.5` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `-0.5 1.5`<br>`1 -2` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-0.333333 -0.666667`<br>`-0.666667 -0.333333` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `0 0.002016`<br>`0.035714 -0.000432` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `-11.4 3.4 3.2`<br>`5.6 -1.6 -1.8`<br>`1.4 -0.4 -0.2` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `0.147222 -0.144444 0.063889`<br>`-0.061111 0.022222 0.105556`<br>`-0.019444 0.188889 -0.102778` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `NONE` |
| Exchanged identity rows | `3`<br>`0 1 0`<br>`1 0 0`<br>`0 0 1` | `0 1 0`<br>`1 0 0`<br>`0 0 1` |
| Zero row with dependent rows | `3`<br>`1 2 -1`<br>`0 0 0`<br>`2 4 -2` | `NONE` |

### 473. Determinant

Compute det(A).

- **Input** One square integer matrix A.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 25, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1`<br>`2` | `2` |
| **Singular** | `2`<br>`1 2`<br>`2 4` | `0` |
| **The top-left entry is zero** | `2`<br>`0 1`<br>`2 3` | `-2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| All cells are zero | `2`<br>`0 0`<br>`0 0` | `0` |
| Increasing along both axes | `2`<br>`1 2`<br>`3 4` | `-2` |
| Reverse order | `2`<br>`4 3`<br>`2 1` | `-2` |
| Symmetric mixed signs | `2`<br>`1 -2`<br>`-2 1` | `-3` |
| Several perfect numbers | `2`<br>`6 28`<br>`496 0` | `-13888` |
| Prime-rich square | `3`<br>`2 3 5`<br>`7 11 13`<br>`0 -1 4` | `-5` |
| All row, column and main diagonal sums match | `3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `-360` |
| Both value limits occur in the matrix | `2`<br>`-10000 10000`<br>`10000 -10000` | `0` |
| Exchanged identity rows | `3`<br>`0 1 0`<br>`1 0 0`<br>`0 0 1` | `-1` |
| Zero row with dependent rows | `3`<br>`1 2 -1`<br>`0 0 0`<br>`2 4 -2` | `0` |

### 474. Construct a magic square

Arrange 1, …, n² exactly once so that the sum of every row, column and both diagonals is the same.

- **Input** One integer n.
- **Output** Print any valid square, or `NONE` if impossible. Each example shows one possible output.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Order 3 with all line sums equal to 15** | `3` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| **Order 4 with all line sums equal to 34** | `4` | `16 2 3 13`<br>`5 11 10 8`<br>`9 7 6 12`<br>`4 14 15 1` |
| **Order 6 with all line sums equal to 111** | `6` | `35 1 6 26 19 24`<br>`3 32 7 21 23 25`<br>`31 9 2 22 27 20`<br>`8 28 33 17 10 15`<br>`30 5 34 12 14 16`<br>`4 36 29 13 18 11` |
| Only one cell and one allowed value | `1` | `1` |
| No order-two square meets the conditions | `2` | `NONE` |
| Order 5 with all line sums equal to 65 | `5` | `17 24 1 8 15`<br>`23 5 7 14 16`<br>`4 6 13 20 22`<br>`10 12 19 21 3`<br>`11 18 25 2 9` |
| Order 7 with all line sums equal to 175 | `7` | `30 39 48 1 10 19 28`<br>`38 47 7 9 18 27 29`<br>`46 6 8 17 26 35 37`<br>`5 14 16 25 34 36 45`<br>`13 15 24 33 42 44 4`<br>`21 23 32 41 43 3 12`<br>`22 31 40 49 2 11 20` |
| Order 8 with all line sums equal to 260 | `8` | `64 2 3 61 60 6 7 57`<br>`9 55 54 12 13 51 50 16`<br>`17 47 46 20 21 43 42 24`<br>`40 26 27 37 36 30 31 33`<br>`32 34 35 29 28 38 39 25`<br>`41 23 22 44 45 19 18 48`<br>`49 15 14 52 53 11 10 56`<br>`8 58 59 5 4 62 63 1` |
| Order 9 with all line sums equal to 369 | `9` | `47 58 69 80 1 12 23 34 45`<br>`57 68 79 9 11 22 33 44 46`<br>`67 78 8 10 21 32 43 54 56`<br>`77 7 18 20 31 42 53 55 66`<br>`6 17 19 30 41 52 63 65 76`<br>`16 27 29 40 51 62 64 75 5`<br>`26 28 39 50 61 72 74 4 15`<br>`36 38 49 60 71 73 3 14 25`<br>`37 48 59 70 81 2 13 24 35` |
| Order 10 with all line sums equal to 505 | `10` | `92 99 1 8 15 67 74 51 58 40`<br>`98 80 7 14 16 73 55 57 64 41`<br>`4 81 88 20 22 54 56 63 70 47`<br>`85 87 19 21 3 60 62 69 71 28`<br>`86 93 25 2 9 61 68 75 52 34`<br>`17 24 76 83 90 42 49 26 33 65`<br>`23 5 82 89 91 48 30 32 39 66`<br>`79 6 13 95 97 29 31 38 45 72`<br>`10 12 94 96 78 35 37 44 46 53`<br>`11 18 100 77 84 36 43 50 27 59` |

## Unit 08. Data types, algebra and geometry

[Contents](#contents) · [Conventions](#conventions)

**Fields.** Read fields on one line unless the exercise says otherwise. A mixed number represents w + p/q, even for negative w. A written fraction requires a nonzero denominator. For polynomial outputs, omit leading zero coefficients. All coordinate axes use the usual Cartesian orientation.

For a polynomial, n is the largest exponent. Supply each coefficient once, including zeros for missing powers. A constant has degree 0 in the input format. Use the output format `0 0` for the zero polynomial.

Jump to exercises [475](#475-fraction-record) · [495](#495-polynomial-product) · [515](#515-compare-fractions) · [535](#535-complex-sum) · [555](#555-space-point-record) · [575](#575-sphere-record).

### 475. Fraction record

Define a record for a fraction and read its fields.

- **Input** Integers p, q representing p/q.
- **Output** Print all fields in input order.
- **Constraints** −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The fraction has a zero numerator** | `0 5` | `0 5` |
| **Reducible** | `-6 8` | `-6 8` |
| **Negative divisor** | `3 -4` | `3 -4` |
| Both fields equal one | `1 1` | `1 1` |
| Negative integer | `-1 1` | `-1 1` |
| Zero with a negative denominator | `0 -1` | `0 -1` |
| Small positive | `1 1000000` | `1 1000000` |
| Top numerator bound | `1000000 1` | `1000000 1` |
| Both fields are negative | `-2 -4` | `-2 -4` |
| Reducible with negative denominator | `12 -18` | `12 -18` |
| Proper fraction | `2 3` | `2 3` |
| Equal parts | `8 8` | `8 8` |
| Zero reducible | `0 10` | `0 10` |

### 476. Mixed number record

Define a record for a mixed number and read its fields.

- **Input** Integers w, p, q representing w + p/q.
- **Output** Print all fields in input order.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0 1` | `0 0 1` |
| **Negative whole** | `-2 2 4` | `-2 2 4` |
| **Improper fraction** | `1 7 3` | `1 7 3` |
| Zero over four | `0 0 4` | `0 0 4` |
| Whole only | `1 0 1` | `1 0 1` |
| Proper | `0 1 2` | `0 1 2` |
| Negative remainder | `0 -1 2` | `0 -1 2` |
| Negative whole | `-1 1 2` | `-1 1 2` |
| Integer carry | `2 4 2` | `2 4 2` |
| Both parts negative | `-2 -3 4` | `-2 -3 4` |
| Large positive | `10000 1 10000` | `10000 1 10000` |
| Smallest whole | `-10000 0 1` | `-10000 0 1` |
| Improper reducible | `3 12 8` | `3 12 8` |

### 477. Point in the plane

Define a record for a point in the plane and read its fields.

- **Input** Decimal coordinates x, y.
- **Output** Print all fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0` | `0 0` |
| **On an axis** | `-2 0` | `-2 0` |
| **At least one coordinate is fractional** | `1.5 -3` | `1.5 -3` |
| Positive pair | `1 1` | `1 1` |
| Negative first | `-1 1` | `-1 1` |
| Both negative | `-1 -1` | `-1 -1` |
| Negative second | `1 -1` | `1 -1` |
| Vertical axis | `0 4` | `0 4` |
| Horizontal axis | `5 0` | `5 0` |
| Hundredths | `0.01 -0.01` | `0.01 -0.01` |
| Boundary coordinates | `-1000 1000` | `-1000 1000` |
| Decimal pair | `3.5 2.75` | `3.5 2.75` |

### 478. Point in space

Define a record for a point in space and read its fields.

- **Input** Decimal coordinates x, y, z.
- **Output** Print all fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0 0` | `0 0 0` |
| **On a plane** | `-2 0 4` | `-2 0 4` |
| **At least one coordinate is fractional** | `1.5 -3 2` | `1.5 -3 2` |
| Positive coordinates | `1 1 1` | `1 1 1` |
| Negative z-axis | `0 0 -1` | `0 0 -1` |
| On xy-plane | `2 -1 0` | `2 -1 0` |
| On xz-plane | `-1 0 1` | `-1 0 1` |
| On yz-plane | `0 -2 -3` | `0 -2 -3` |
| Decimals | `-1.5 1.5 0.25` | `-1.5 1.5 0.25` |
| Bounds | `-1000 1000 -1000` | `-1000 1000 -1000` |
| Along x | `1 0 0` | `1 0 0` |
| Along y | `0 1 0` | `0 1 0` |

### 479. Monomial record

Define a record for a monomial and read its fields.

- **Input** Integers a, n for axⁿ.
- **Output** Print all fields in input order.
- **Constraints** −100 ≤ a ≤ 100, 0 ≤ n ≤ 30.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0` | `0 0` |
| **Linear** | `-1 1` | `-1 1` |
| **Higher degree** | `3 5` | `3 5` |
| Unit constant | `1 0` | `1 0` |
| Negative constant | `-1 0` | `-1 0` |
| Zero factor | `0 9` | `0 9` |
| Linear | `1 1` | `1 1` |
| Square | `-2 2` | `-2 2` |
| Cube | `3 3` | `3 3` |
| Both bounds | `-100 30` | `-100 30` |
| Maximum coefficient | `100 1` | `100 1` |
| Largest degree | `1 30` | `1 30` |

### 480. Polynomial record

Store a polynomial and report its degree and coefficients.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀.
- **Output** Print the same fields in descending degree order.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero polynomial** | `0 0` | `0 0` |
| **Linear** | `1 1 -2` | `1 1 -2` |
| **Missing power** | `3 -1 0 2 3` | `3 -1 0 2 3` |
| Constant | `0 1` | `0 1` |
| Linear through zero | `1 1 0` | `1 1 0` |
| Negative slope | `1 -2 1` | `1 -2 1` |
| Two simple roots | `2 1 0 -1` | `2 1 0 -1` |
| Repeated root | `2 1 -2 1` | `2 1 -2 1` |
| Missing terms | `3 2 0 0 -4` | `3 2 0 0 -4` |
| Four simple roots | `4 1 0 -5 0 4` | `4 1 0 -5 0 4` |
| Negative quadratic | `2 -1 0 -1` | `2 -1 0 -1` |
| Triple zero | `3 1 0 0 0` | `3 1 0 0 0` |

### 481. Date record

Define a record for a date and read its fields.

- **Input** A date in day, month, year order.
- **Output** Print all fields in input order.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The earliest valid date** | `1 1 1` | `1 1 1` |
| **February 29 is a valid date in this year** | `29 2 2000` | `29 2 2000` |
| **Last representable date** | `31 12 9999` | `31 12 9999` |
| Second date | `2 1 1` | `2 1 1` |
| A century year that is not divisible by 400 | `28 2 1900` | `28 2 1900` |
| March after 28 days | `1 3 1900` | `1 3 1900` |
| March after 29 days | `1 3 2000` | `1 3 2000` |
| End of April | `30 4 2024` | `30 4 2024` |
| Start of May | `1 5 2024` | `1 5 2024` |
| Year end | `31 12 2023` | `31 12 2023` |
| New year | `1 1 2024` | `1 1 2024` |
| Before leap day | `28 2 2024` | `28 2 2024` |
| Penultimate date | `30 12 9999` | `30 12 9999` |

### 482. Line record

Define a record for a line and read its fields.

- **Input** Decimals a, b, c for ax + by + c = 0.
- **Output** Print all fields in input order.
- **Constraints** −10⁶ ≤ a, b, c ≤ 10⁶. a and b cannot both be zero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Vertical** | `1 0 0` | `1 0 0` |
| **Horizontal** | `0 -1 3` | `0 -1 3` |
| **Oblique** | `2 1.5 -4` | `2 1.5 -4` |
| Vertical | `1 0 1` | `1 0 1` |
| Horizontal | `0 1 -2` | `0 1 -2` |
| Through origin | `1 1 0` | `1 1 0` |
| Diagonal | `1 -1 0` | `1 -1 0` |
| Scaled coefficients | `2 2 4` | `2 2 4` |
| All negative | `-1 -3 -4` | `-1 -3 -4` |
| Small decimal | `0.01 0 0` | `0.01 0 0` |
| Maximum coefficient | `1000000 1 -1` | `1000000 1 -1` |

### 483. Circle record

Define a record for a circle and read its fields.

- **Input** Decimals x, y, r for center and radius.
- **Output** Print all fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The radius is one** | `0 0 1` | `0 0 1` |
| **The center is away from the origin** | `-1 3 2` | `-1 3 2` |
| **The radius is less than one** | `1.5 -2 0.5` | `1.5 -2 0.5` |
| Radius 0.01 | `0 0 0.01` | `0 0 0.01` |
| Radius 1 | `1 1 1` | `1 1 1` |
| Radius 2 | `-1 1 2` | `-1 1 2` |
| Radius 3 | `-1 -1 3` | `-1 -1 3` |
| Radius 4 | `1 -1 4` | `1 -1 4` |
| Radius 1000 | `0 4 1000` | `0 4 1000` |
| Radius 0.5 | `5 0 0.5` | `5 0 0.5` |
| Radius 3.25 | `0.01 -0.01 3.25` | `0.01 -0.01 3.25` |
| Radius 5 | `-1000 1000 5` | `-1000 1000 5` |
| Radius 10 | `3.5 2.75 10` | `3.5 2.75 10` |

### 484. Circle measurements

Find the area of the disk and the circumference of its boundary.

- **Input** Decimals x, y, r for center and radius.
- **Output** Print area followed by circumference.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The radius is one** | `0 0 1` | `3.141593 6.283185` |
| **The center is away from the origin** | `-1 3 2` | `12.566371 12.566371` |
| **The radius is less than one** | `1.5 -2 0.5` | `0.785398 3.141593` |
| Radius 0.01 | `0 0 0.01` | `0.000314 0.062832` |
| Radius 1 | `1 1 1` | `3.141593 6.283185` |
| Radius 2 | `-1 1 2` | `12.566371 12.566371` |
| Radius 3 | `-1 -1 3` | `28.274334 18.849556` |
| Radius 4 | `1 -1 4` | `50.265482 25.132741` |
| Radius 1000 | `0 4 1000` | `3141592.65359 6283.185307` |
| Radius 0.5 | `5 0 0.5` | `0.785398 3.141593` |
| Radius 3.25 | `0.01 -0.01 3.25` | `33.183072 20.420352` |
| Radius 5 | `-1000 1000 5` | `78.539816 31.415927` |
| Radius 10 | `3.5 2.75 10` | `314.159265 62.831853` |

### 485. Triangle measurements

Find the area, perimeter and centroid of a triangle.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print area, perimeter and both centroid coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Right triangle** | `0 0 3 0 0 4` | `6 12 1 1.333333` |
| **Right isosceles** | `0 0 1 0 0 1` | `0.5 3.414214 0.333333 0.333333` |
| **Isosceles** | `-2 0 2 0 0 3` | `6 11.211103 0 1` |
| Reversed orientation | `0 0 0 1 1 0` | `0.5 3.414214 0.333333 0.333333` |
| No vertex is at the origin | `1 1 4 1 1 5` | `6 12 2 2.333333` |
| Vertical base | `-1 -2 -1 2 3 1` | `8 13.123106 0.333333 0.333333` |
| Isosceles | `0 0 2 0 1 3` | `3 8.324555 1 1` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `0.00005 0.034142 0.003333 0.003333` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `1000000 4828.427125 0 333.333333` |
| Almost collinear | `0 0 1 1 2 2.01` | `0.005 5.671023 1 1.003333` |
| Equal base heights | `2 1 3 5 4 1` | `4 10.246211 3 2.333333` |
| Mixed signs | `1 -4 3 2 5 6` | `2 21.567021 3 1.333333` |

### 486. Monomial product

Compute the product of the two monomials.

- **Input** Integers a, n, b, m for axⁿ and bxᵐ.
- **Output** Print coefficient and exponent. Use 0 0 for zero.
- **Constraints** −100 ≤ a, b ≤ 100, 0 ≤ n, m ≤ 30.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero factor** | `0 3 2 2` | `0 0` |
| **Constant** | `-1 0 5 2` | `-5 2` |
| **Higher powers** | `3 3 2 4` | `6 7` |
| Constants | `1 0 1 0` | `1 0` |
| First zero | `0 0 1 3` | `0 0` |
| Second zero | `1 3 0 0` | `0 0` |
| Different degrees | `-2 1 3 2` | `-6 3` |
| Equal powers | `1 5 2 5` | `2 10` |
| Opposite signs | `2 3 -2 1` | `-4 4` |
| Two negatives | `-3 4 -4 2` | `12 6` |
| Highest degrees | `100 30 100 30` | `10000 60` |
| Constant and high power | `-100 0 1 30` | `-100 30` |
| Equal terms | `1 1 1 1` | `1 2` |

### 487. Monomial derivative

Find the first derivative of axⁿ.

- **Input** Integers a, n for axⁿ.
- **Output** Print coefficient and exponent, using 0 0 for a zero polynomial.
- **Constraints** −100 ≤ a ≤ 100, 0 ≤ n ≤ 30.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Constant** | `3 0` | `0 0` |
| **Linear** | `-2 1` | `-2 0` |
| **Cubic** | `4 3` | `12 2` |
| Constant | `1 0` | `0 0` |
| Zero coefficient | `0 3` | `0 0` |
| Linear | `1 1` | `1 0` |
| Negative quadratic | `-2 2` | `-4 1` |
| Cubic | `3 3` | `9 2` |
| High odd degree | `-5 9` | `-45 8` |
| Highest power | `100 30` | `3000 29` |
| Lowest coefficient | `-100 1` | `-100 0` |
| Even power | `2 6` | `12 5` |
| Largest degree | `1 30` | `30 29` |

### 488. Monomial quotient

Compute the quotient of the first monomial by the second.

- **Input** Integers a, n, b, m for axⁿ and bxᵐ.
- **Output** Print coefficient and exponent. Use 0 0 for zero. Negative exponents are allowed. Print `UNDEFINED` for division by zero.
- **Constraints** −100 ≤ a, b ≤ 100, 0 ≤ n, m ≤ 30.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Division by zero is undefined** | `2 1 0 5` | `UNDEFINED` |
| **Zero dividend** | `0 3 -2 0` | `0 0` |
| **Negative exponent** | `3 2 4 5` | `0.75 -3` |
| Constants | `1 0 1 0` | `1 0` |
| First zero | `0 0 1 3` | `0 0` |
| Second zero | `1 3 0 0` | `UNDEFINED` |
| Different degrees | `-2 1 3 2` | `-0.666667 -1` |
| Equal powers | `1 5 2 5` | `0.5 0` |
| Opposite signs | `2 3 -2 1` | `-1 2` |
| Two negatives | `-3 4 -4 2` | `0.75 2` |
| Highest degrees | `100 30 100 30` | `1 0` |
| Constant and high power | `-100 0 1 30` | `-100 -30` |
| Equal terms | `1 1 1 1` | `1 0` |

### 489. Monomial derivative

Find the kth derivative of axⁿ.

- **Input** Integers a, n for axⁿ. Append an integer k.
- **Output** Print coefficient and exponent, using 0 0 for a zero polynomial.
- **Constraints** −100 ≤ a ≤ 100, 0 ≤ n ≤ 30. 0 ≤ k ≤ 40. Order 0 leaves the function unchanged.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Order zero** | `3 2 0` | `3 2` |
| **Above degree** | `4 2 3` | `0 0` |
| **Second derivative** | `-3 4 2` | `-36 2` |
| Constant | `1 0 0` | `1 0` |
| Zero coefficient | `0 3 2` | `0 0` |
| Linear | `1 1 1` | `1 0` |
| Negative quadratic | `-2 2 2` | `-4 0` |
| Cubic | `3 3 4` | `0 0` |
| High odd degree | `-5 9 8` | `-1814400 1` |
| Highest power | `100 30 30` | `26525285981219105863630848000000000 0` |
| Lowest coefficient | `-100 1 40` | `0 0` |
| Even power | `2 6 1` | `12 5` |
| Largest degree | `1 30 0` | `1 30` |

### 490. Evaluate a monomial

Find the value of axⁿ.

- **Input** Integers a, n, x.
- **Output** Print the value.
- **Constraints** −100 ≤ a ≤ 100, 0 ≤ n ≤ 30. −10 ≤ x ≤ 10. At n = 0 the value is a.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Constant at zero** | `4 0 0` | `4` |
| **Zero input** | `3 4 0` | `0` |
| **Negative input** | `2 3 -2` | `-16` |
| Constant | `1 0 0` | `1` |
| Zero coefficient | `0 3 2` | `0` |
| Linear | `1 1 -1` | `-1` |
| Negative quadratic | `-2 2 -3` | `-18` |
| Cubic | `3 3 -2` | `-24` |
| High odd degree | `-5 9 1` | `-5` |
| Highest power | `100 30 10` | `100000000000000000000000000000000` |
| Lowest coefficient | `-100 1 -10` | `1000` |
| Even power | `2 6 0` | `0` |
| Largest degree | `1 30 2` | `1073741824` |

### 491. Monomial product operator

Overload `*` to compute the product of the two monomials.

- **Input** Integers a, n, b, m for axⁿ and bxᵐ.
- **Output** Print coefficient and exponent. Use 0 0 for zero.
- **Constraints** −100 ≤ a, b ≤ 100, 0 ≤ n, m ≤ 30.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero factor** | `0 3 2 2` | `0 0` |
| **Constant** | `-1 0 5 2` | `-5 2` |
| **Higher powers** | `3 3 2 4` | `6 7` |
| Constants | `1 0 1 0` | `1 0` |
| First zero | `0 0 1 3` | `0 0` |
| Second zero | `1 3 0 0` | `0 0` |
| Different degrees | `-2 1 3 2` | `-6 3` |
| Equal powers | `1 5 2 5` | `2 10` |
| Opposite signs | `2 3 -2 1` | `-4 4` |
| Two negatives | `-3 4 -4 2` | `12 6` |
| Highest degrees | `100 30 100 30` | `10000 60` |
| Constant and high power | `-100 0 1 30` | `-100 30` |
| Equal terms | `1 1 1 1` | `1 2` |

### 492. Monomial quotient operator

Overload `/` to compute the quotient of the first monomial by the second.

- **Input** Integers a, n, b, m for axⁿ and bxᵐ.
- **Output** Print coefficient and exponent. Use 0 0 for zero. Negative exponents are allowed. Print `UNDEFINED` for division by zero.
- **Constraints** −100 ≤ a, b ≤ 100, 0 ≤ n, m ≤ 30.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Division by zero is undefined** | `2 1 0 5` | `UNDEFINED` |
| **Zero dividend** | `0 3 -2 0` | `0 0` |
| **Negative exponent** | `3 2 4 5` | `0.75 -3` |
| Constants | `1 0 1 0` | `1 0` |
| First zero | `0 0 1 3` | `0 0` |
| Second zero | `1 3 0 0` | `UNDEFINED` |
| Different degrees | `-2 1 3 2` | `-0.666667 -1` |
| Equal powers | `1 5 2 5` | `0.5 0` |
| Opposite signs | `2 3 -2 1` | `-1 2` |
| Two negatives | `-3 4 -4 2` | `0.75 2` |
| Highest degrees | `100 30 100 30` | `1 0` |
| Constant and high power | `-100 0 1 30` | `-100 -30` |
| Equal terms | `1 1 1 1` | `1 0` |

### 493. Polynomial difference

Compute the difference of P and Q.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives Q in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Lower first degree** | `1 1 2`<br>`2 1 0 -1` | `2 -1 1 3` |
| **Common factor** | `2 1 0 -1`<br>`1 1 -1` | `2 1 -1 0` |
| **Equal polynomials** | `1 1 2`<br>`1 1 2` | `0 0` |
| Zero polynomial | `0 0`<br>`1 1 0` | `1 -1 0` |
| Constant | `0 1`<br>`0 0` | `0 1` |
| Linear through zero | `1 1 0`<br>`2 1 -2 1` | `2 -1 3 -1` |
| Negative slope | `1 -2 1`<br>`0 1` | `1 -2 0` |
| Two simple roots | `2 1 0 -1`<br>`1 1 0` | `2 1 -1 -1` |
| Repeated root | `2 1 -2 1`<br>`2 1 -2 1` | `0 0` |
| Missing terms | `3 2 0 0 -4`<br>`2 1 0 -1` | `3 2 -1 0 -3` |
| Four simple roots | `4 1 0 -5 0 4`<br>`1 -2 1` | `4 1 0 -5 2 3` |
| Negative quadratic | `2 -1 0 -1`<br>`4 1 0 -5 0 4` | `4 -1 0 4 0 -5` |
| Triple zero | `3 1 0 0 0`<br>`2 -1 0 -1` | `3 1 1 0 1` |

### 494. Polynomial sum

Compute the sum of P and Q.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives Q in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Lower first degree** | `1 1 2`<br>`2 1 0 -1` | `2 1 1 1` |
| **Common factor** | `2 1 0 -1`<br>`1 1 -1` | `2 1 1 -2` |
| **Equal polynomials** | `1 1 2`<br>`1 1 2` | `1 2 4` |
| Zero polynomial | `0 0`<br>`1 1 0` | `1 1 0` |
| Constant | `0 1`<br>`0 0` | `0 1` |
| Linear through zero | `1 1 0`<br>`2 1 -2 1` | `2 1 -1 1` |
| Negative slope | `1 -2 1`<br>`0 1` | `1 -2 2` |
| Two simple roots | `2 1 0 -1`<br>`1 1 0` | `2 1 1 -1` |
| Repeated root | `2 1 -2 1`<br>`2 1 -2 1` | `2 2 -4 2` |
| Missing terms | `3 2 0 0 -4`<br>`2 1 0 -1` | `3 2 1 0 -5` |
| Four simple roots | `4 1 0 -5 0 4`<br>`1 -2 1` | `4 1 0 -5 -2 5` |
| Negative quadratic | `2 -1 0 -1`<br>`4 1 0 -5 0 4` | `4 1 0 -6 0 3` |
| Triple zero | `3 1 0 0 0`<br>`2 -1 0 -1` | `3 1 -1 0 -1` |

### 495. Polynomial product

Compute the product of P and Q.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives Q in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Lower first degree** | `1 1 2`<br>`2 1 0 -1` | `3 1 2 -1 -2` |
| **Common factor** | `2 1 0 -1`<br>`1 1 -1` | `3 1 -1 -1 1` |
| **Equal polynomials** | `1 1 2`<br>`1 1 2` | `2 1 4 4` |
| Zero polynomial | `0 0`<br>`1 1 0` | `0 0` |
| Constant | `0 1`<br>`0 0` | `0 0` |
| Linear through zero | `1 1 0`<br>`2 1 -2 1` | `3 1 -2 1 0` |
| Negative slope | `1 -2 1`<br>`0 1` | `1 -2 1` |
| Two simple roots | `2 1 0 -1`<br>`1 1 0` | `3 1 0 -1 0` |
| Repeated root | `2 1 -2 1`<br>`2 1 -2 1` | `4 1 -4 6 -4 1` |
| Missing terms | `3 2 0 0 -4`<br>`2 1 0 -1` | `5 2 0 -2 -4 0 4` |
| Four simple roots | `4 1 0 -5 0 4`<br>`1 -2 1` | `5 -2 1 10 -5 -8 4` |
| Negative quadratic | `2 -1 0 -1`<br>`4 1 0 -5 0 4` | `6 -1 0 4 0 1 0 -4` |
| Triple zero | `3 1 0 0 0`<br>`2 -1 0 -1` | `5 -1 0 -1 0 0 0` |

### 496. Polynomial quotient

Find the polynomial quotient when P is divided by Q.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives Q in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0. Print `UNDEFINED` for a zero divisor.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Smaller dividend** | `1 1 2`<br>`2 1 0 -1` | `0 0` |
| **Exact division** | `2 1 0 -1`<br>`1 2 -2` | `1 0.5 0.5` |
| **Division by zero is undefined** | `1 1 2`<br>`0 0` | `UNDEFINED` |
| Zero polynomial | `0 0`<br>`1 1 0` | `0 0` |
| Constant | `0 1`<br>`0 0` | `UNDEFINED` |
| Linear through zero | `1 1 0`<br>`2 1 -2 1` | `0 0` |
| Negative slope | `1 -2 1`<br>`0 1` | `1 -2 1` |
| Two simple roots | `2 1 0 -1`<br>`1 1 0` | `1 1 0` |
| Repeated root | `2 1 -2 1`<br>`2 1 -2 1` | `0 1` |
| Missing terms | `3 2 0 0 -4`<br>`2 1 0 -1` | `1 2 0` |
| Four simple roots | `4 1 0 -5 0 4`<br>`1 -2 1` | `3 -0.5 -0.25 2.375 1.1875` |
| Negative quadratic | `2 -1 0 -1`<br>`4 1 0 -5 0 4` | `0 0` |
| Triple zero | `3 1 0 0 0`<br>`2 -1 0 -1` | `1 -1 0` |

### 497. Polynomial remainder

Find the polynomial remainder when P is divided by Q.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives Q in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0. Print `UNDEFINED` for a zero divisor.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Smaller dividend** | `1 1 2`<br>`2 1 0 -1` | `1 1 2` |
| **Exact division** | `2 1 0 -1`<br>`1 2 -2` | `0 0` |
| **Division by zero is undefined** | `1 1 2`<br>`0 0` | `UNDEFINED` |
| Zero polynomial | `0 0`<br>`1 1 0` | `0 0` |
| Constant | `0 1`<br>`0 0` | `UNDEFINED` |
| Linear through zero | `1 1 0`<br>`2 1 -2 1` | `1 1 0` |
| Negative slope | `1 -2 1`<br>`0 1` | `0 0` |
| Two simple roots | `2 1 0 -1`<br>`1 1 0` | `0 -1` |
| Repeated root | `2 1 -2 1`<br>`2 1 -2 1` | `0 0` |
| Missing terms | `3 2 0 0 -4`<br>`2 1 0 -1` | `1 2 -4` |
| Four simple roots | `4 1 0 -5 0 4`<br>`1 -2 1` | `0 2.8125` |
| Negative quadratic | `2 -1 0 -1`<br>`4 1 0 -5 0 4` | `2 -1 0 -1` |
| Triple zero | `3 1 0 0 0`<br>`2 -1 0 -1` | `1 -1 0` |

### 498. Polynomial derivative

Find the first derivative of P.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero polynomial** | `0 0` | `0 0` |
| **Linear** | `1 1 -2` | `0 1` |
| **Missing power** | `3 -1 0 2 3` | `2 -3 0 2` |
| Constant | `0 1` | `0 0` |
| Linear through zero | `1 1 0` | `0 1` |
| Negative slope | `1 -2 1` | `0 -2` |
| Two simple roots | `2 1 0 -1` | `1 2 0` |
| Repeated root | `2 1 -2 1` | `1 2 -2` |
| Missing terms | `3 2 0 0 -4` | `2 6 0 0` |
| Four simple roots | `4 1 0 -5 0 4` | `3 4 0 -10 0` |
| Negative quadratic | `2 -1 0 -1` | `1 -2 0` |
| Triple zero | `3 1 0 0 0` | `2 3 0 0` |

### 499. Polynomial derivative

Find the kth derivative of P.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives integer k.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0. 0 ≤ k ≤ 25. Order zero returns P.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Order zero** | `1 3 2`<br>`0` | `1 3 2` |
| **Above degree** | `1 1 3`<br>`2` | `0 0` |
| **Missing power** | `3 2 0 1 2`<br>`2` | `1 12 0` |
| Zero polynomial | `0 0`<br>`0` | `0 0` |
| Constant | `0 1`<br>`1` | `0 0` |
| Linear through zero | `1 1 0`<br>`2` | `0 0` |
| Negative slope | `1 -2 1`<br>`1` | `0 -2` |
| Two simple roots | `2 1 0 -1`<br>`2` | `0 2` |
| Repeated root | `2 1 -2 1`<br>`3` | `0 0` |
| Missing terms | `3 2 0 0 -4`<br>`0` | `3 2 0 0 -4` |
| Four simple roots | `4 1 0 -5 0 4`<br>`3` | `1 24 0` |
| Negative quadratic | `2 -1 0 -1`<br>`25` | `0 0` |
| Triple zero | `3 1 0 0 0`<br>`2` | `1 6 0` |

### 500. Polynomial evaluation

Evaluate P(x) at the specified point.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives integer x.
- **Output** Print the value.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0. −100 ≤ x ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Constant** | `0 3`<br>`0` | `3` |
| **Root** | `2 1 0 -1`<br>`1` | `0` |
| **Negative argument** | `3 2 0 3 4`<br>`-2` | `-18` |
| Zero polynomial | `0 0`<br>`-100` | `0` |
| Constant | `0 1`<br>`100` | `1` |
| Linear through zero | `1 1 0`<br>`0` | `0` |
| Negative slope | `1 -2 1`<br>`2` | `-3` |
| Repeated root | `2 1 -2 1`<br>`-1` | `4` |
| Missing terms | `3 2 0 0 -4`<br>`-2` | `-20` |
| Four simple roots | `4 1 0 -5 0 4`<br>`3` | `40` |
| Negative quadratic | `2 -1 0 -1`<br>`2` | `-5` |
| Triple zero | `3 1 0 0 0`<br>`-2` | `-8` |

### 501. Polynomial sum operator

Overload `+` to compute the sum of P and Q.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives Q in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Lower first degree** | `1 1 2`<br>`2 1 0 -1` | `2 1 1 1` |
| **Common factor** | `2 1 0 -1`<br>`1 1 -1` | `2 1 1 -2` |
| **Equal polynomials** | `1 1 2`<br>`1 1 2` | `1 2 4` |
| Zero polynomial | `0 0`<br>`1 1 0` | `1 1 0` |
| Constant | `0 1`<br>`0 0` | `0 1` |
| Linear through zero | `1 1 0`<br>`2 1 -2 1` | `2 1 -1 1` |
| Negative slope | `1 -2 1`<br>`0 1` | `1 -2 2` |
| Two simple roots | `2 1 0 -1`<br>`1 1 0` | `2 1 1 -1` |
| Repeated root | `2 1 -2 1`<br>`2 1 -2 1` | `2 2 -4 2` |
| Missing terms | `3 2 0 0 -4`<br>`2 1 0 -1` | `3 2 1 0 -5` |
| Four simple roots | `4 1 0 -5 0 4`<br>`1 -2 1` | `4 1 0 -5 -2 5` |
| Negative quadratic | `2 -1 0 -1`<br>`4 1 0 -5 0 4` | `4 1 0 -6 0 3` |
| Triple zero | `3 1 0 0 0`<br>`2 -1 0 -1` | `3 1 -1 0 -1` |

### 502. Polynomial difference operator

Overload `-` to compute the difference of P and Q.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives Q in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Lower first degree** | `1 1 2`<br>`2 1 0 -1` | `2 -1 1 3` |
| **Common factor** | `2 1 0 -1`<br>`1 1 -1` | `2 1 -1 0` |
| **Equal polynomials** | `1 1 2`<br>`1 1 2` | `0 0` |
| Zero polynomial | `0 0`<br>`1 1 0` | `1 -1 0` |
| Constant | `0 1`<br>`0 0` | `0 1` |
| Linear through zero | `1 1 0`<br>`2 1 -2 1` | `2 -1 3 -1` |
| Negative slope | `1 -2 1`<br>`0 1` | `1 -2 0` |
| Two simple roots | `2 1 0 -1`<br>`1 1 0` | `2 1 -1 -1` |
| Repeated root | `2 1 -2 1`<br>`2 1 -2 1` | `0 0` |
| Missing terms | `3 2 0 0 -4`<br>`2 1 0 -1` | `3 2 -1 0 -3` |
| Four simple roots | `4 1 0 -5 0 4`<br>`1 -2 1` | `4 1 0 -5 2 3` |
| Negative quadratic | `2 -1 0 -1`<br>`4 1 0 -5 0 4` | `4 -1 0 4 0 -5` |
| Triple zero | `3 1 0 0 0`<br>`2 -1 0 -1` | `3 1 1 0 1` |

### 503. Polynomial product operator

Overload `*` to compute the product of P and Q.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives Q in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Lower first degree** | `1 1 2`<br>`2 1 0 -1` | `3 1 2 -1 -2` |
| **Common factor** | `2 1 0 -1`<br>`1 1 -1` | `3 1 -1 -1 1` |
| **Equal polynomials** | `1 1 2`<br>`1 1 2` | `2 1 4 4` |
| Zero polynomial | `0 0`<br>`1 1 0` | `0 0` |
| Constant | `0 1`<br>`0 0` | `0 0` |
| Linear through zero | `1 1 0`<br>`2 1 -2 1` | `3 1 -2 1 0` |
| Negative slope | `1 -2 1`<br>`0 1` | `1 -2 1` |
| Two simple roots | `2 1 0 -1`<br>`1 1 0` | `3 1 0 -1 0` |
| Repeated root | `2 1 -2 1`<br>`2 1 -2 1` | `4 1 -4 6 -4 1` |
| Missing terms | `3 2 0 0 -4`<br>`2 1 0 -1` | `5 2 0 -2 -4 0 4` |
| Four simple roots | `4 1 0 -5 0 4`<br>`1 -2 1` | `5 -2 1 10 -5 -8 4` |
| Negative quadratic | `2 -1 0 -1`<br>`4 1 0 -5 0 4` | `6 -1 0 4 0 1 0 -4` |
| Triple zero | `3 1 0 0 0`<br>`2 -1 0 -1` | `5 -1 0 -1 0 0 0` |

### 504. Polynomial quotient operator

Overload `/` to return the polynomial quotient when P is divided by Q.

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives Q in the same format.
- **Output** Print degree then coefficients from highest to lowest. Represent zero as 0 0. Print `UNDEFINED` for a zero divisor.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 20. The leading coefficient is nonzero unless n = 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Smaller dividend** | `1 1 2`<br>`2 1 0 -1` | `0 0` |
| **Exact division** | `2 1 0 -1`<br>`1 2 -2` | `1 0.5 0.5` |
| **Division by zero is undefined** | `1 1 2`<br>`0 0` | `UNDEFINED` |
| Zero polynomial | `0 0`<br>`1 1 0` | `0 0` |
| Constant | `0 1`<br>`0 0` | `UNDEFINED` |
| Linear through zero | `1 1 0`<br>`2 1 -2 1` | `0 0` |
| Negative slope | `1 -2 1`<br>`0 1` | `1 -2 1` |
| Two simple roots | `2 1 0 -1`<br>`1 1 0` | `1 1 0` |
| Repeated root | `2 1 -2 1`<br>`2 1 -2 1` | `0 1` |
| Missing terms | `3 2 0 0 -4`<br>`2 1 0 -1` | `1 2 0` |
| Four simple roots | `4 1 0 -5 0 4`<br>`1 -2 1` | `3 -0.5 -0.25 2.375 1.1875` |
| Negative quadratic | `2 -1 0 -1`<br>`4 1 0 -5 0 4` | `0 0` |
| Triple zero | `3 1 0 0 0`<br>`2 -1 0 -1` | `1 -1 0` |

### 505. Roots on a closed interval

Find all real zeros of P on [l, r].

```math
P(x)=\sum_{j=0}^{n} a_j x^j
```

- **Input** Line 1 gives n followed by the n + 1 coefficients of P, from aₙ down to a₀. Line 2 gives integers l, r.
- **Output** Print distinct real roots in ascending order, or `ALL` for an identity, `NONE` for no roots.
- **Constraints** Each coefficient aⱼ is an integer with −100 ≤ aⱼ ≤ 100. 0 ≤ n ≤ 8. The leading coefficient is nonzero unless n = 0. −1000 ≤ l < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Both interval endpoints are included** | `2 1 0 -1`<br>`-1 1` | `-1 1` |
| **A double root appears once** | `2 1 -4 4`<br>`0 3` | `2` |
| **The interval contains no real root** | `2 1 0 1`<br>`-3 3` | `NONE` |
| Zero polynomial · every value qualifies | `0 0`<br>`-2 2` | `ALL` |
| Constant · no root qualifies | `0 1`<br>`-1 1` | `NONE` |
| Linear through zero · 1 distinct root | `1 1 0`<br>`0 1` | `0` |
| Negative slope · no root qualifies | `1 -2 1`<br>`-1 0` | `NONE` |
| Two simple roots · 1 distinct root | `2 1 0 -1`<br>`-1 0` | `-1` |
| Repeated root · 1 distinct root | `2 1 -2 1`<br>`1 3` | `1` |
| Missing terms · 1 distinct root | `3 2 0 0 -4`<br>`-2 2` | `1.259921` |
| Four simple roots · 4 distinct roots | `4 1 0 -5 0 4`<br>`-3 3` | `-2 -1 1 2` |
| Negative quadratic · no root qualifies | `2 -1 0 -1`<br>`-2 2` | `NONE` |
| Triple zero · 1 distinct root | `3 1 0 0 0`<br>`-1 1` | `0` |

### 506. Reduce a fraction

Write the fraction in lowest terms.

- **Input** Integers p, q representing p/q.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The fraction has a zero numerator** | `0 5` | `0 1` |
| **Reducible** | `-6 8` | `-3 4` |
| **Negative divisor** | `3 -4` | `-3 4` |
| Both fields equal one | `1 1` | `1 1` |
| Negative integer | `-1 1` | `-1 1` |
| Zero with a negative denominator | `0 -1` | `0 1` |
| Small positive | `1 1000000` | `1 1000000` |
| Top numerator bound | `1000000 1` | `1000000 1` |
| Both fields are negative | `-2 -4` | `1 2` |
| Reducible with negative denominator | `12 -18` | `-2 3` |
| Proper fraction | `2 3` | `2 3` |
| Equal parts | `8 8` | `1 1` |
| Zero reducible | `0 10` | `0 1` |
| Both fields at their lower limit | `-1000000 -1000000` | `1 1` |

### 507. Fraction sum

Compute the sum of the first and second fractions.

- **Input** Two fractions p/q, u/v as four integers p, q, u, v.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** −10⁶ ≤ p, q, u, v ≤ 10⁶. Both q and v must be nonzero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The values are additive inverses** | `1 2 -1 2` | `0 1` |
| **The first value is zero** | `0 -3 4 5` | `4 5` |
| **A denominator is negative** | `1 3 2 -5` | `-1 15` |
| Both zero | `0 1 0 1` | `0 1` |
| The first value is zero | `0 2 1 2` | `1 2` |
| The second value is zero | `1 2 0 1` | `1 2` |
| Equivalent values | `1 2 2 4` | `1 1` |
| Coprime denominators | `1 3 1 7` | `10 21` |
| Both negative | `-1 2 -5 6` | `-4 3` |
| Negative denominators | `6 -8 7 -3` | `-37 12` |
| Equivalent signs | `-1 -2 1 2` | `1 1` |
| Limits | `1000000 1 1 1000000` | `1000000000001 1000000` |
| Exactly one negative denominator | `-2 3 9 -6` | `-13 6` |

### 508. Fraction difference

Compute the difference of the first and second fractions.

- **Input** Two fractions p/q, u/v as four integers p, q, u, v.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** −10⁶ ≤ p, q, u, v ≤ 10⁶. Both q and v must be nonzero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The values are additive inverses** | `1 2 -1 2` | `1 1` |
| **The first value is zero** | `0 -3 4 5` | `-4 5` |
| **A denominator is negative** | `1 3 2 -5` | `11 15` |
| Both zero | `0 1 0 1` | `0 1` |
| The first value is zero | `0 2 1 2` | `-1 2` |
| The second value is zero | `1 2 0 1` | `1 2` |
| Equivalent values | `1 2 2 4` | `0 1` |
| Coprime denominators | `1 3 1 7` | `4 21` |
| Both negative | `-1 2 -5 6` | `1 3` |
| Negative denominators | `6 -8 7 -3` | `19 12` |
| Equivalent signs | `-1 -2 1 2` | `0 1` |
| Limits | `1000000 1 1 1000000` | `999999999999 1000000` |
| Exactly one negative denominator | `-2 3 9 -6` | `5 6` |

### 509. Fraction product

Compute the product of the first and second fractions.

- **Input** Two fractions p/q, u/v as four integers p, q, u, v.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** −10⁶ ≤ p, q, u, v ≤ 10⁶. Both q and v must be nonzero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The values are additive inverses** | `1 2 -1 2` | `-1 4` |
| **The first value is zero** | `0 -3 4 5` | `0 1` |
| **A denominator is negative** | `1 3 2 -5` | `-2 15` |
| Both zero | `0 1 0 1` | `0 1` |
| The first value is zero | `0 2 1 2` | `0 1` |
| The second value is zero | `1 2 0 1` | `0 1` |
| Equivalent values | `1 2 2 4` | `1 4` |
| Coprime denominators | `1 3 1 7` | `1 21` |
| Both negative | `-1 2 -5 6` | `5 12` |
| Negative denominators | `6 -8 7 -3` | `7 4` |
| Equivalent signs | `-1 -2 1 2` | `1 4` |
| Limits | `1000000 1 1 1000000` | `1 1` |
| Exactly one negative denominator | `-2 3 9 -6` | `1 1` |

### 510. Fraction quotient

Compute the quotient of the first and second fractions.

- **Input** Two fractions p/q, u/v as four integers p, q, u, v.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero. Print `UNDEFINED` for a zero divisor.
- **Constraints** −10⁶ ≤ p, q, u, v ≤ 10⁶. Both q and v must be nonzero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A zero divisor is undefined** | `1 2 0 5` | `UNDEFINED` |
| **A zero dividend gives canonical zero** | `0 3 -1 2` | `0 1` |
| **The result carries a negative sign** | `3 -4 5 6` | `-9 10` |
| Both zero | `0 1 0 1` | `UNDEFINED` |
| The first value is zero | `0 2 1 2` | `0 1` |
| The second value is zero | `1 2 0 1` | `UNDEFINED` |
| Equivalent values | `1 2 2 4` | `1 1` |
| Opposites | `1 2 -1 2` | `-1 1` |
| Coprime denominators | `1 3 1 7` | `7 3` |
| Both negative | `-1 2 -5 6` | `3 5` |
| Negative denominators | `6 -8 7 -3` | `9 28` |
| Equivalent signs | `-1 -2 1 2` | `1 1` |
| Limits | `1000000 1 1 1000000` | `1000000000000 1` |
| Exactly one negative denominator | `-2 3 9 -6` | `4 9` |

### 511. Lowest terms

Are the numerator and denominator coprime? Either denominator sign is allowed.

- **Input** Integers p, q representing p/q.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 -1` | `1` |
| **Reducible** | `2 4` | `0` |
| **Coprime** | `-3 5` | `1` |
| Both fields equal one | `1 1` | `1` |
| Negative integer | `-1 1` | `1` |
| Small positive | `1 1000000` | `1` |
| Top numerator bound | `1000000 1` | `1` |
| Both fields are negative | `-2 -4` | `0` |
| Reducible with negative denominator | `12 -18` | `0` |
| Proper fraction | `2 3` | `1` |
| Equal parts | `8 8` | `0` |
| Zero reducible | `0 10` | `0` |
| Both fields at their lower limit | `-1000000 -1000000` | `0` |

### 512. Common denominator

Express the two fractions using their smallest shared positive denominator.

- **Input** Two fractions p/q, u/v as four integers p, q, u, v.
- **Output** Print the first numerator, second numerator and common denominator.
- **Constraints** −10⁶ ≤ p, q, u, v ≤ 10⁶. Both q and v must be nonzero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The values are additive inverses** | `1 2 -1 2` | `1 -1 2` |
| **The first value is zero** | `0 -3 4 5` | `0 4 5` |
| **A denominator is negative** | `1 3 2 -5` | `5 -6 15` |
| Both zero | `0 1 0 1` | `0 0 1` |
| The first value is zero | `0 2 1 2` | `0 1 2` |
| The second value is zero | `1 2 0 1` | `1 0 2` |
| Equivalent values | `1 2 2 4` | `1 1 2` |
| Coprime denominators | `1 3 1 7` | `7 3 21` |
| Both negative | `-1 2 -5 6` | `-3 -5 6` |
| Negative denominators | `6 -8 7 -3` | `-9 -28 12` |
| Equivalent signs | `-1 -2 1 2` | `1 1 2` |
| Limits | `1000000 1 1 1000000` | `1000000000000 1 1000000` |
| Exactly one negative denominator | `-2 3 9 -6` | `-4 -9 6` |

### 513. Positive fraction

Is the fraction strictly positive?

- **Input** Integers p, q representing p/q.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 5` | `0` |
| **Negative** | `-6 8` | `0` |
| **Two negative signs** | `-3 -4` | `1` |
| Both fields equal one | `1 1` | `1` |
| Negative integer | `-1 1` | `0` |
| Zero with a negative denominator | `0 -1` | `0` |
| Small positive | `1 1000000` | `1` |
| Top numerator bound | `1000000 1` | `1` |
| Both fields are negative | `-2 -4` | `1` |
| Reducible with negative denominator | `12 -18` | `0` |
| Proper fraction | `2 3` | `1` |
| Equal parts | `8 8` | `1` |
| Zero reducible | `0 10` | `0` |
| Both fields at their lower limit | `-1000000 -1000000` | `1` |

### 514. Negative fraction

Is the fraction strictly negative?

- **Input** Integers p, q representing p/q.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 5` | `0` |
| **Negative** | `-6 8` | `1` |
| **Two negative signs** | `-3 -4` | `0` |
| Both fields equal one | `1 1` | `0` |
| Negative integer | `-1 1` | `1` |
| Zero with a negative denominator | `0 -1` | `0` |
| Small positive | `1 1000000` | `0` |
| Top numerator bound | `1000000 1` | `0` |
| Both fields are negative | `-2 -4` | `0` |
| Reducible with negative denominator | `12 -18` | `1` |
| Proper fraction | `2 3` | `0` |
| Equal parts | `8 8` | `0` |
| Zero reducible | `0 10` | `0` |
| Both fields at their lower limit | `-1000000 -1000000` | `0` |

### 515. Compare fractions

Compare the first fraction with the second.

- **Input** Two fractions p/q, u/v as four integers p, q, u, v.
- **Output** Print −1, 0 or 1 for less than, equal or greater than.
- **Constraints** −10⁶ ≤ p, q, u, v ≤ 10⁶. Both q and v must be nonzero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Equal** | `1 2 2 4` | `0` |
| **Smaller** | `1 -3 1 2` | `-1` |
| **Larger** | `2 3 -1 -2` | `1` |
| Both zero | `0 1 0 1` | `0` |
| The first value is zero | `0 2 1 2` | `-1` |
| The second value is zero | `1 2 0 1` | `1` |
| Opposites | `1 2 -1 2` | `1` |
| Coprime denominators | `1 3 1 7` | `1` |
| Both negative | `-1 2 -5 6` | `1` |
| Negative denominators | `6 -8 7 -3` | `1` |
| Equivalent signs | `-1 -2 1 2` | `0` |
| Limits | `1000000 1 1 1000000` | `1` |
| Exactly one negative denominator | `-2 3 9 -6` | `1` |

### 516. Fraction sum operator

Overload `+` to compute the sum of the first and second fractions.

- **Input** Two fractions p/q, u/v as four integers p, q, u, v.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** −10⁶ ≤ p, q, u, v ≤ 10⁶. Both q and v must be nonzero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The values are additive inverses** | `1 2 -1 2` | `0 1` |
| **The first value is zero** | `0 -3 4 5` | `4 5` |
| **A denominator is negative** | `1 3 2 -5` | `-1 15` |
| Both zero | `0 1 0 1` | `0 1` |
| The first value is zero | `0 2 1 2` | `1 2` |
| The second value is zero | `1 2 0 1` | `1 2` |
| Equivalent values | `1 2 2 4` | `1 1` |
| Coprime denominators | `1 3 1 7` | `10 21` |
| Both negative | `-1 2 -5 6` | `-4 3` |
| Negative denominators | `6 -8 7 -3` | `-37 12` |
| Equivalent signs | `-1 -2 1 2` | `1 1` |
| Limits | `1000000 1 1 1000000` | `1000000000001 1000000` |
| Exactly one negative denominator | `-2 3 9 -6` | `-13 6` |

### 517. Fraction difference operator

Overload `-` to compute the difference of the first and second fractions.

- **Input** Two fractions p/q, u/v as four integers p, q, u, v.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** −10⁶ ≤ p, q, u, v ≤ 10⁶. Both q and v must be nonzero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The values are additive inverses** | `1 2 -1 2` | `1 1` |
| **The first value is zero** | `0 -3 4 5` | `-4 5` |
| **A denominator is negative** | `1 3 2 -5` | `11 15` |
| Both zero | `0 1 0 1` | `0 1` |
| The first value is zero | `0 2 1 2` | `-1 2` |
| The second value is zero | `1 2 0 1` | `1 2` |
| Equivalent values | `1 2 2 4` | `0 1` |
| Coprime denominators | `1 3 1 7` | `4 21` |
| Both negative | `-1 2 -5 6` | `1 3` |
| Negative denominators | `6 -8 7 -3` | `19 12` |
| Equivalent signs | `-1 -2 1 2` | `0 1` |
| Limits | `1000000 1 1 1000000` | `999999999999 1000000` |
| Exactly one negative denominator | `-2 3 9 -6` | `5 6` |

### 518. Fraction product operator

Overload `*` to compute the product of the first and second fractions.

- **Input** Two fractions p/q, u/v as four integers p, q, u, v.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** −10⁶ ≤ p, q, u, v ≤ 10⁶. Both q and v must be nonzero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The values are additive inverses** | `1 2 -1 2` | `-1 4` |
| **The first value is zero** | `0 -3 4 5` | `0 1` |
| **A denominator is negative** | `1 3 2 -5` | `-2 15` |
| Both zero | `0 1 0 1` | `0 1` |
| The first value is zero | `0 2 1 2` | `0 1` |
| The second value is zero | `1 2 0 1` | `0 1` |
| Equivalent values | `1 2 2 4` | `1 4` |
| Coprime denominators | `1 3 1 7` | `1 21` |
| Both negative | `-1 2 -5 6` | `5 12` |
| Negative denominators | `6 -8 7 -3` | `7 4` |
| Equivalent signs | `-1 -2 1 2` | `1 4` |
| Limits | `1000000 1 1 1000000` | `1 1` |
| Exactly one negative denominator | `-2 3 9 -6` | `1 1` |

### 519. Fraction quotient operator

Overload `/` to compute the quotient of the first and second fractions.

- **Input** Two fractions p/q, u/v as four integers p, q, u, v.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero. Print `UNDEFINED` for a zero divisor.
- **Constraints** −10⁶ ≤ p, q, u, v ≤ 10⁶. Both q and v must be nonzero.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Division by zero is undefined** | `1 2 0 5` | `UNDEFINED` |
| **Zero dividend** | `0 3 -1 2` | `0 1` |
| **Negative sign** | `3 -4 5 6` | `-9 10` |
| Both zero | `0 1 0 1` | `UNDEFINED` |
| The first value is zero | `0 2 1 2` | `0 1` |
| The second value is zero | `1 2 0 1` | `UNDEFINED` |
| Equivalent values | `1 2 2 4` | `1 1` |
| Opposites | `1 2 -1 2` | `-1 1` |
| Coprime denominators | `1 3 1 7` | `7 3` |
| Both negative | `-1 2 -5 6` | `3 5` |
| Negative denominators | `6 -8 7 -3` | `9 28` |
| Equivalent signs | `-1 -2 1 2` | `1 1` |
| Limits | `1000000 1 1 1000000` | `1000000000000 1` |
| Exactly one negative denominator | `-2 3 9 -6` | `4 9` |

### 520. Increment a fraction

Increment the fraction by one.

- **Input** Integers p, q representing p/q.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 2` | `1 1` |
| **Negative integer** | `-1 1` | `0 1` |
| **A denominator is negative** | `3 -4` | `1 4` |
| Both fields equal one | `1 1` | `2 1` |
| Zero with a negative denominator | `0 -1` | `1 1` |
| Small positive | `1 1000000` | `1000001 1000000` |
| Top numerator bound | `1000000 1` | `1000001 1` |
| Both fields are negative | `-2 -4` | `3 2` |
| Reducible with negative denominator | `12 -18` | `1 3` |
| Proper fraction | `2 3` | `5 3` |
| Equal parts | `8 8` | `2 1` |
| Zero reducible | `0 10` | `1 1` |
| Both fields at their lower limit | `-1000000 -1000000` | `2 1` |

### 521. Decrement a fraction

Decrement the fraction by one.

- **Input** Integers p, q representing p/q.
- **Output** Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 2` | `-1 1` |
| **Negative integer** | `-1 1` | `-2 1` |
| **A denominator is negative** | `3 -4` | `-7 4` |
| Both fields equal one | `1 1` | `0 1` |
| Zero with a negative denominator | `0 -1` | `-1 1` |
| Small positive | `1 1000000` | `-999999 1000000` |
| Top numerator bound | `1000000 1` | `999999 1` |
| Both fields are negative | `-2 -4` | `-1 2` |
| Reducible with negative denominator | `12 -18` | `-5 3` |
| Proper fraction | `2 3` | `-1 3` |
| Equal parts | `8 8` | `0 1` |
| Zero reducible | `0 10` | `-1 1` |
| Both fields at their lower limit | `-1000000 -1000000` | `0 1` |

### 522. Mixed number record

Define a mixed-number record and read it.

- **Input** Integers w, p, q representing w + p/q.
- **Output** Print the fields in input order.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0 1` | `0 0 1` |
| **Negative whole** | `-2 2 4` | `-2 2 4` |
| **Improper fraction** | `1 7 3` | `1 7 3` |
| Zero over four | `0 0 4` | `0 0 4` |
| Whole only | `1 0 1` | `1 0 1` |
| Proper | `0 1 2` | `0 1 2` |
| Negative remainder | `0 -1 2` | `0 -1 2` |
| Negative whole | `-1 1 2` | `-1 1 2` |
| Integer carry | `2 4 2` | `2 4 2` |
| Both parts negative | `-2 -3 4` | `-2 -3 4` |
| Large positive | `10000 1 10000` | `10000 1 10000` |
| Smallest whole | `-10000 0 1` | `-10000 0 1` |
| Improper reducible | `3 12 8` | `3 12 8` |

### 523. Mixed number record

Read a mixed number and preserve all fields.

- **Input** Integers w, p, q representing w + p/q.
- **Output** Print the fields in input order.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0 1` | `0 0 1` |
| **Negative whole** | `-2 2 4` | `-2 2 4` |
| **Improper fraction** | `1 7 3` | `1 7 3` |
| Zero over four | `0 0 4` | `0 0 4` |
| Whole only | `1 0 1` | `1 0 1` |
| Proper | `0 1 2` | `0 1 2` |
| Negative remainder | `0 -1 2` | `0 -1 2` |
| Negative whole | `-1 1 2` | `-1 1 2` |
| Integer carry | `2 4 2` | `2 4 2` |
| Both parts negative | `-2 -3 4` | `-2 -3 4` |
| Large positive | `10000 1 10000` | `10000 1 10000` |
| Smallest whole | `-10000 0 1` | `-10000 0 1` |
| Improper reducible | `3 12 8` | `3 12 8` |

### 524. Mixed number record

Write the whole part, numerator and denominator unchanged.

- **Input** Integers w, p, q representing w + p/q.
- **Output** Print the fields in input order.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0 1` | `0 0 1` |
| **Negative whole** | `-2 2 4` | `-2 2 4` |
| **Improper fraction** | `1 7 3` | `1 7 3` |
| Zero over four | `0 0 4` | `0 0 4` |
| Whole only | `1 0 1` | `1 0 1` |
| Proper | `0 1 2` | `0 1 2` |
| Negative remainder | `0 -1 2` | `0 -1 2` |
| Negative whole | `-1 1 2` | `-1 1 2` |
| Integer carry | `2 4 2` | `2 4 2` |
| Both parts negative | `-2 -3 4` | `-2 -3 4` |
| Large positive | `10000 1 10000` | `10000 1 10000` |
| Smallest whole | `-10000 0 1` | `-10000 0 1` |
| Improper reducible | `3 12 8` | `3 12 8` |

### 525. Normalize a mixed number

Write the value in canonical mixed form.

- **Input** Integers w, p, q representing w + p/q.
- **Output** Print w, p, q with 0 ≤ p < q and a reduced fractional part. Use 0 1 for the fractional part of an integer.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **An integer has fractional part 0/1** | `0 0 1` | `0 0 1` |
| **The fractional part must stay nonnegative** | `-2 2 4` | `-2 1 2` |
| **The fractional part exceeds one initially** | `1 7 3` | `3 1 3` |
| Zero over four | `0 0 4` | `0 0 1` |
| Whole only | `1 0 1` | `1 0 1` |
| Proper | `0 1 2` | `0 1 2` |
| Negative remainder | `0 -1 2` | `-1 1 2` |
| Negative whole | `-1 1 2` | `-1 1 2` |
| Integer carry | `2 4 2` | `4 0 1` |
| Both parts negative | `-2 -3 4` | `-3 1 4` |
| Large positive | `10000 1 10000` | `10000 1 10000` |
| Smallest whole | `-10000 0 1` | `-10000 0 1` |
| Improper reducible | `3 12 8` | `4 1 2` |

### 526. Mixed number sum

Find the sum of the first and second mixed numbers.

- **Input** Two mixed numbers, one per line. Integers w, p, q representing w + p/q.
- **Output** Print w, p, q with 0 ≤ p < q and a reduced fractional part. Use 0 1 for the fractional part of an integer.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unlike fractions** | `0 1 2`<br>`0 1 3` | `0 5 6` |
| **The values are additive inverses** | `-2 1 2`<br>`1 1 2` | `0 0 1` |
| **The second value is zero** | `2 0 1`<br>`0 0 1` | `2 0 1` |
| First input · zero over four | `0 0 4`<br>`0 1 2` | `0 1 2` |
| First input · whole only | `1 0 1`<br>`0 0 4` | `1 0 1` |
| First input · proper | `0 1 2`<br>`0 1 2` | `1 0 1` |
| First input · negative remainder | `0 -1 2`<br>`-1 1 2` | `-1 0 1` |
| First input · negative whole | `-1 1 2`<br>`2 4 2` | `3 1 2` |
| First input · integer carry | `2 4 2`<br>`-2 -3 4` | `1 1 4` |
| First input · both parts negative | `-2 -3 4`<br>`10000 1 10000` | `9997 2501 10000` |
| First input · large positive | `10000 1 10000`<br>`1 0 1` | `10001 1 10000` |
| First input · smallest whole | `-10000 0 1`<br>`3 12 8` | `-9996 1 2` |
| First input · improper reducible | `3 12 8`<br>`0 -1 2` | `4 0 1` |

### 527. Mixed number difference

Find the difference of the first and second mixed numbers.

- **Input** Two mixed numbers, one per line. Integers w, p, q representing w + p/q.
- **Output** Print w, p, q with 0 ≤ p < q and a reduced fractional part. Use 0 1 for the fractional part of an integer.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unlike fractions** | `0 1 2`<br>`0 1 3` | `0 1 6` |
| **The values are additive inverses** | `-2 1 2`<br>`1 1 2` | `-3 0 1` |
| **The second value is zero** | `2 0 1`<br>`0 0 1` | `2 0 1` |
| First input · zero over four | `0 0 4`<br>`0 1 2` | `-1 1 2` |
| First input · whole only | `1 0 1`<br>`0 0 4` | `1 0 1` |
| First input · proper | `0 1 2`<br>`0 1 2` | `0 0 1` |
| First input · negative remainder | `0 -1 2`<br>`-1 1 2` | `0 0 1` |
| First input · negative whole | `-1 1 2`<br>`2 4 2` | `-5 1 2` |
| First input · integer carry | `2 4 2`<br>`-2 -3 4` | `6 3 4` |
| First input · both parts negative | `-2 -3 4`<br>`10000 1 10000` | `-10003 2499 10000` |
| First input · large positive | `10000 1 10000`<br>`1 0 1` | `9999 1 10000` |
| First input · smallest whole | `-10000 0 1`<br>`3 12 8` | `-10005 1 2` |
| First input · improper reducible | `3 12 8`<br>`0 -1 2` | `5 0 1` |

### 528. Mixed number product

Find the product of the first and second mixed numbers.

- **Input** Two mixed numbers, one per line. Integers w, p, q representing w + p/q.
- **Output** Print w, p, q with 0 ≤ p < q and a reduced fractional part. Use 0 1 for the fractional part of an integer.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unlike fractions** | `0 1 2`<br>`0 1 3` | `0 1 6` |
| **The values are additive inverses** | `-2 1 2`<br>`1 1 2` | `-3 3 4` |
| **The second value is zero** | `2 0 1`<br>`0 0 1` | `0 0 1` |
| First input · zero over four | `0 0 4`<br>`0 1 2` | `0 0 1` |
| First input · whole only | `1 0 1`<br>`0 0 4` | `0 0 1` |
| First input · proper | `0 1 2`<br>`0 1 2` | `0 1 4` |
| First input · negative remainder | `0 -1 2`<br>`-1 1 2` | `0 1 4` |
| First input · negative whole | `-1 1 2`<br>`2 4 2` | `-2 0 1` |
| First input · integer carry | `2 4 2`<br>`-2 -3 4` | `-11 0 1` |
| First input · both parts negative | `-2 -3 4`<br>`10000 1 10000` | `-27501 39989 40000` |
| First input · large positive | `10000 1 10000`<br>`1 0 1` | `10000 1 10000` |
| First input · smallest whole | `-10000 0 1`<br>`3 12 8` | `-45000 0 1` |
| First input · improper reducible | `3 12 8`<br>`0 -1 2` | `-3 3 4` |

### 529. Mixed number quotient

Find the quotient of the first and second mixed numbers.

- **Input** Two mixed numbers, one per line. Integers w, p, q representing w + p/q.
- **Output** Print w, p, q with 0 ≤ p < q and a reduced fractional part. Use 0 1 for the fractional part of an integer. Print `UNDEFINED` for division by zero.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unlike fractions** | `0 1 2`<br>`0 1 3` | `1 1 2` |
| **The values are additive inverses** | `-2 1 2`<br>`1 1 2` | `-1 0 1` |
| **The second value is zero** | `2 0 1`<br>`0 0 1` | `UNDEFINED` |
| First input · zero over four | `0 0 4`<br>`0 1 2` | `0 0 1` |
| First input · whole only | `1 0 1`<br>`0 0 4` | `UNDEFINED` |
| First input · proper | `0 1 2`<br>`0 1 2` | `1 0 1` |
| First input · negative remainder | `0 -1 2`<br>`-1 1 2` | `1 0 1` |
| First input · negative whole | `-1 1 2`<br>`2 4 2` | `-1 7 8` |
| First input · integer carry | `2 4 2`<br>`-2 -3 4` | `-2 6 11` |
| First input · both parts negative | `-2 -3 4`<br>`10000 1 10000` | `-1 99972501 100000001` |
| First input · large positive | `10000 1 10000`<br>`1 0 1` | `10000 1 10000` |
| First input · smallest whole | `-10000 0 1`<br>`3 12 8` | `-2223 7 9` |
| First input · improper reducible | `3 12 8`<br>`0 -1 2` | `-9 0 1` |

### 530. Canonical mixed form

Is the fraction proper, nonnegative and reduced?

- **Input** Integers w, p, q representing w + p/q.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0 1` | `1` |
| **Reducible** | `-2 2 4` | `0` |
| **Improper part** | `3 5 3` | `0` |
| Zero over four | `0 0 4` | `0` |
| Whole only | `1 0 1` | `1` |
| Proper | `0 1 2` | `1` |
| Negative remainder | `0 -1 2` | `0` |
| Negative whole | `-1 1 2` | `1` |
| Integer carry | `2 4 2` | `0` |
| Both parts negative | `-2 -3 4` | `0` |
| Large positive | `10000 1 10000` | `1` |
| Smallest whole | `-10000 0 1` | `1` |
| Improper reducible | `3 12 8` | `0` |

### 531. Mixed numbers with a shared denominator

Express both numbers with proper, nonnegative fractional parts sharing the smallest possible denominator.

- **Input** Two mixed numbers, one per line. Integers w, p, q representing w + p/q.
- **Output** Print two lines, each containing whole part, numerator and shared denominator.
- **Constraints** −10⁴ ≤ w, p ≤ 10⁴, 1 ≤ q ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unlike fractions** | `0 1 2`<br>`0 1 3` | `0 3 6`<br>`0 2 6` |
| **The values are additive inverses** | `-2 1 2`<br>`1 1 2` | `-2 1 2`<br>`1 1 2` |
| **The second value is zero** | `2 0 1`<br>`0 0 1` | `2 0 1`<br>`0 0 1` |
| First input · zero over four | `0 0 4`<br>`0 1 2` | `0 0 2`<br>`0 1 2` |
| First input · whole only | `1 0 1`<br>`0 0 4` | `1 0 1`<br>`0 0 1` |
| First input · proper | `0 1 2`<br>`0 1 2` | `0 1 2`<br>`0 1 2` |
| First input · negative remainder | `0 -1 2`<br>`-1 1 2` | `-1 1 2`<br>`-1 1 2` |
| First input · negative whole | `-1 1 2`<br>`2 4 2` | `-1 1 2`<br>`4 0 2` |
| First input · integer carry | `2 4 2`<br>`-2 -3 4` | `4 0 4`<br>`-3 1 4` |
| First input · both parts negative | `-2 -3 4`<br>`10000 1 10000` | `-3 2500 10000`<br>`10000 1 10000` |
| First input · large positive | `10000 1 10000`<br>`1 0 1` | `10000 1 10000`<br>`1 0 10000` |
| First input · smallest whole | `-10000 0 1`<br>`3 12 8` | `-10000 0 2`<br>`4 1 2` |
| First input · improper reducible | `3 12 8`<br>`0 -1 2` | `4 1 2`<br>`-1 1 2` |

### 532. Complex number record

Define a type for a complex number with real and imaginary components.

- **Input** Decimals a, b for a + bi.
- **Output** Print the fields in input order.
- **Constraints** Each component v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0` | `0 0` |
| **Imaginary** | `0 -2` | `0 -2` |
| **Mixed parts** | `1.5 3` | `1.5 3` |
| Positive pair | `1 1` | `1 1` |
| Negative first | `-1 1` | `-1 1` |
| Both negative | `-1 -1` | `-1 -1` |
| Negative second | `1 -1` | `1 -1` |
| Vertical axis | `0 4` | `0 4` |
| Horizontal axis | `5 0` | `5 0` |
| Hundredths | `0.01 -0.01` | `0.01 -0.01` |
| Boundary coordinates | `-1000 1000` | `-1000 1000` |
| Decimal pair | `3.5 2.75` | `3.5 2.75` |

### 533. Complex number record

Read a complex number with real and imaginary components.

- **Input** Decimals a, b for a + bi.
- **Output** Print the fields in input order.
- **Constraints** Each component v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0` | `0 0` |
| **Imaginary** | `0 -2` | `0 -2` |
| **Mixed parts** | `1.5 3` | `1.5 3` |
| Positive pair | `1 1` | `1 1` |
| Negative first | `-1 1` | `-1 1` |
| Both negative | `-1 -1` | `-1 -1` |
| Negative second | `1 -1` | `1 -1` |
| Vertical axis | `0 4` | `0 4` |
| Horizontal axis | `5 0` | `5 0` |
| Hundredths | `0.01 -0.01` | `0.01 -0.01` |
| Boundary coordinates | `-1000 1000` | `-1000 1000` |
| Decimal pair | `3.5 2.75` | `3.5 2.75` |

### 534. Complex number record

Write a complex number with real and imaginary components.

- **Input** Decimals a, b for a + bi.
- **Output** Print the fields in input order.
- **Constraints** Each component v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0` | `0 0` |
| **Imaginary** | `0 -2` | `0 -2` |
| **Mixed parts** | `1.5 3` | `1.5 3` |
| Positive pair | `1 1` | `1 1` |
| Negative first | `-1 1` | `-1 1` |
| Both negative | `-1 -1` | `-1 -1` |
| Negative second | `1 -1` | `1 -1` |
| Vertical axis | `0 4` | `0 4` |
| Horizontal axis | `5 0` | `5 0` |
| Hundredths | `0.01 -0.01` | `0.01 -0.01` |
| Boundary coordinates | `-1000 1000` | `-1000 1000` |
| Decimal pair | `3.5 2.75` | `3.5 2.75` |

### 535. Complex sum

Find the sum of the first and second complex numbers.

- **Input** Decimals a, b, c, d for a + bi and c + di.
- **Output** Print real then imaginary part.
- **Constraints** Each component v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The second value is zero** | `1 2 0 0` | `1 2` |
| **Imaginary units** | `0 1 0 1` | `0 2` |
| **Conjugates** | `3 -2 3 2` | `6 0` |
| Both zero | `0 0 0 0` | `0 0` |
| The first value is zero | `0 0 1 0` | `1 0` |
| The second value is zero | `1 0 0 0` | `1 0` |
| Conjugates | `1 1 1 -1` | `2 0` |
| Real only | `-1 0 2 0` | `1 0` |
| Imaginary only | `0 2 0 -2` | `0 0` |
| Equal pair | `1 1 1 1` | `2 2` |
| Small components | `0.01 0.01 1 0` | `1.01 0.01` |
| Bounds | `-1000 1000 1 1` | `-999 1001` |
| General pair | `3 4 1 -2` | `4 2` |

### 536. Complex difference

Find the difference of the first and second complex numbers.

- **Input** Decimals a, b, c, d for a + bi and c + di.
- **Output** Print real then imaginary part.
- **Constraints** Each component v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The second value is zero** | `1 2 0 0` | `1 2` |
| **Imaginary units** | `0 1 0 1` | `0 0` |
| **Conjugates** | `3 -2 3 2` | `0 -4` |
| Both zero | `0 0 0 0` | `0 0` |
| The first value is zero | `0 0 1 0` | `-1 0` |
| The second value is zero | `1 0 0 0` | `1 0` |
| Conjugates | `1 1 1 -1` | `0 2` |
| Real only | `-1 0 2 0` | `-3 0` |
| Imaginary only | `0 2 0 -2` | `0 4` |
| Equal pair | `1 1 1 1` | `0 0` |
| Small components | `0.01 0.01 1 0` | `-0.99 0.01` |
| Bounds | `-1000 1000 1 1` | `-1001 999` |
| General pair | `3 4 1 -2` | `2 6` |

### 537. Complex product

Find the product of the first and second complex numbers.

- **Input** Decimals a, b, c, d for a + bi and c + di.
- **Output** Print real then imaginary part.
- **Constraints** Each component v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The second value is zero** | `1 2 0 0` | `0 0` |
| **Imaginary units** | `0 1 0 1` | `-1 0` |
| **Conjugates** | `3 -2 3 2` | `13 0` |
| Both zero | `0 0 0 0` | `0 0` |
| The first value is zero | `0 0 1 0` | `0 0` |
| The second value is zero | `1 0 0 0` | `0 0` |
| Conjugates | `1 1 1 -1` | `2 0` |
| Real only | `-1 0 2 0` | `-2 0` |
| Imaginary only | `0 2 0 -2` | `4 0` |
| Equal pair | `1 1 1 1` | `0 2` |
| Small components | `0.01 0.01 1 0` | `0.01 0.01` |
| Bounds | `-1000 1000 1 1` | `-2000 0` |
| General pair | `3 4 1 -2` | `11 -2` |

### 538. Complex quotient

Find the quotient of the first and second complex numbers.

- **Input** Decimals a, b, c, d for a + bi and c + di.
- **Output** Print real then imaginary part. Print `UNDEFINED` for division by zero.
- **Constraints** Each component v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The second value is zero** | `1 2 0 0` | `UNDEFINED` |
| **Imaginary units** | `0 1 0 1` | `1 0` |
| **Conjugates** | `3 -2 3 2` | `0.384615 -0.923077` |
| Both zero | `0 0 0 0` | `UNDEFINED` |
| The first value is zero | `0 0 1 0` | `0 0` |
| The second value is zero | `1 0 0 0` | `UNDEFINED` |
| Conjugates | `1 1 1 -1` | `0 1` |
| Real only | `-1 0 2 0` | `-0.5 0` |
| Imaginary only | `0 2 0 -2` | `-1 0` |
| Equal pair | `1 1 1 1` | `1 0` |
| Small components | `0.01 0.01 1 0` | `0.01 0.01` |
| Bounds | `-1000 1000 1 1` | `0 1000` |
| General pair | `3 4 1 -2` | `-1 2` |

### 539. Complex power

Evaluate (a + bi)ⁿ.

- **Input** Integers a, b, n.
- **Output** Print real then imaginary part.
- **Constraints** −10 ≤ a, b ≤ 10, 0 ≤ n ≤ 50. Exclude 0⁰.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Exponent zero** | `2 3 0` | `1 0` |
| **Imaginary unit** | `0 1 4` | `1 0` |
| **Mixed parts** | `1 1 3` | `-2 2` |
| The base is zero | `0 0 1` | `0 0` |
| Power zero | `0 1 0` | `1 0` |
| Imaginary square | `0 1 2` | `-1 0` |
| Negative imaginary | `0 -1 3` | `0 1` |
| Even power | `-1 0 2` | `1 0` |
| Odd power | `-1 0 3` | `-1 0` |
| Mixed square | `2 3 2` | `-5 12` |
| Upper bounds | `-10 10 50` | `0 -3355443200000000000000000000000000000000000000000000000000` |
| Multiple of four | `1 -1 4` | `-4 0` |

### 540. Plane point record

Define and read a plane point using the specified fields.

- **Input** Decimal coordinates x, y.
- **Output** Print the fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0` | `0 0` |
| **On an axis** | `-2 0` | `-2 0` |
| **At least one coordinate is fractional** | `1.5 -3` | `1.5 -3` |
| Positive pair | `1 1` | `1 1` |
| Negative first | `-1 1` | `-1 1` |
| Both negative | `-1 -1` | `-1 -1` |
| Negative second | `1 -1` | `1 -1` |
| Vertical axis | `0 4` | `0 4` |
| Horizontal axis | `5 0` | `5 0` |
| Hundredths | `0.01 -0.01` | `0.01 -0.01` |
| Boundary coordinates | `-1000 1000` | `-1000 1000` |
| Decimal pair | `3.5 2.75` | `3.5 2.75` |

### 541. Plane point record

Read a plane point using the specified fields.

- **Input** Decimal coordinates x, y.
- **Output** Print the fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0` | `0 0` |
| **On an axis** | `-2 0` | `-2 0` |
| **At least one coordinate is fractional** | `1.5 -3` | `1.5 -3` |
| Positive pair | `1 1` | `1 1` |
| Negative first | `-1 1` | `-1 1` |
| Both negative | `-1 -1` | `-1 -1` |
| Negative second | `1 -1` | `1 -1` |
| Vertical axis | `0 4` | `0 4` |
| Horizontal axis | `5 0` | `5 0` |
| Hundredths | `0.01 -0.01` | `0.01 -0.01` |
| Boundary coordinates | `-1000 1000` | `-1000 1000` |
| Decimal pair | `3.5 2.75` | `3.5 2.75` |

### 542. Plane point record

Format a plane point using the specified fields.

- **Input** Decimal coordinates x, y.
- **Output** Print `(x, y)` with the indicated punctuation.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0` | `(0, 0)` |
| **On an axis** | `-2 0` | `(-2, 0)` |
| **At least one coordinate is fractional** | `1.5 -3` | `(1.5, -3)` |
| Positive pair | `1 1` | `(1, 1)` |
| Negative first | `-1 1` | `(-1, 1)` |
| Both negative | `-1 -1` | `(-1, -1)` |
| Negative second | `1 -1` | `(1, -1)` |
| Vertical axis | `0 4` | `(0, 4)` |
| Horizontal axis | `5 0` | `(5, 0)` |
| Hundredths | `0.01 -0.01` | `(0.01, -0.01)` |
| Boundary coordinates | `-1000 1000` | `(-1000, 1000)` |
| Decimal pair | `3.5 2.75` | `(3.5, 2.75)` |

### 543. Euclidean distance

Find the Euclidean distance between the points.

- **Input** Two 2D points on one line. Decimal coordinates x, y. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The two objects coincide** | `0 0 0 0` | `0` |
| **Vertical** | `-3 1 -3 4` | `3` |
| **Diagonal** | `1 2 4 6` | `5` |
| First point at (1, 1) | `1 1 0 0` | `1.414214` |
| First point at (-1, 1) | `-1 1 0 0` | `1.414214` |
| First point at (-1, -1) | `-1 -1 1 1` | `2.828427` |
| First point at (1, -1) | `1 -1 1 1` | `2` |
| First point at (0, 4) | `0 4 1 1` | `3.162278` |
| First point at (5, 0) | `5 0 -1 1` | `6.082763` |
| First point at (0.01, -0.01) | `0.01 -0.01 -1 1` | `1.428356` |
| First point at (-1000, 1000) | `-1000 1000 -1 1` | `1412.799349` |
| First point at (3.5, 2.75) | `3.5 2.75 -1 -1` | `5.857687` |

### 544. Absolute separation along the x-axis

Find the absolute separation along the x-axis between the points.

- **Input** Two 2D points on one line. Decimal coordinates x, y. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The two objects coincide** | `0 0 0 0` | `0` |
| **Vertical** | `-3 1 -3 4` | `0` |
| **Diagonal** | `1 2 4 6` | `3` |
| First point at (1, 1) | `1 1 0 0` | `1` |
| First point at (-1, 1) | `-1 1 0 0` | `1` |
| First point at (-1, -1) | `-1 -1 1 1` | `2` |
| First point at (1, -1) | `1 -1 1 1` | `0` |
| First point at (0, 4) | `0 4 1 1` | `1` |
| First point at (5, 0) | `5 0 -1 1` | `6` |
| First point at (0.01, -0.01) | `0.01 -0.01 -1 1` | `1.01` |
| First point at (-1000, 1000) | `-1000 1000 -1 1` | `999` |
| First point at (3.5, 2.75) | `3.5 2.75 -1 -1` | `4.5` |

### 545. Absolute separation along the y-axis

Find the absolute separation along the y-axis between the points.

- **Input** Two 2D points on one line. Decimal coordinates x, y. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The two objects coincide** | `0 0 0 0` | `0` |
| **Vertical** | `-3 1 -3 4` | `3` |
| **Diagonal** | `1 2 4 6` | `4` |
| First point at (1, 1) | `1 1 0 0` | `1` |
| First point at (-1, 1) | `-1 1 0 0` | `1` |
| First point at (-1, -1) | `-1 -1 1 1` | `2` |
| First point at (1, -1) | `1 -1 1 1` | `2` |
| First point at (0, 4) | `0 4 1 1` | `3` |
| First point at (5, 0) | `5 0 -1 1` | `1` |
| First point at (0.01, -0.01) | `0.01 -0.01 -1 1` | `1.01` |
| First point at (-1000, 1000) | `-1000 1000 -1 1` | `999` |
| First point at (3.5, 2.75) | `3.5 2.75 -1 -1` | `3.75` |

### 546. Reflection in the origin

Reflect the point through the origin.

- **Input** Decimal coordinates x, y.
- **Output** Print the reflected coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0` | `0 0` |
| **On an axis** | `-2 0` | `2 0` |
| **At least one coordinate is fractional** | `1.5 -3` | `-1.5 3` |
| Positive pair | `1 1` | `-1 -1` |
| Negative first | `-1 1` | `1 -1` |
| Both negative | `-1 -1` | `1 1` |
| Negative second | `1 -1` | `-1 1` |
| Vertical axis | `0 4` | `0 -4` |
| Horizontal axis | `5 0` | `-5 0` |
| Hundredths | `0.01 -0.01` | `-0.01 0.01` |
| Boundary coordinates | `-1000 1000` | `1000 -1000` |
| Decimal pair | `3.5 2.75` | `-3.5 -2.75` |

### 547. Reflection in the x-axis

Reflect the point through the x-axis.

- **Input** Decimal coordinates x, y.
- **Output** Print the reflected coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0` | `0 0` |
| **On an axis** | `-2 0` | `-2 0` |
| **At least one coordinate is fractional** | `1.5 -3` | `1.5 3` |
| Positive pair | `1 1` | `1 -1` |
| Negative first | `-1 1` | `-1 -1` |
| Both negative | `-1 -1` | `-1 1` |
| Negative second | `1 -1` | `1 1` |
| Vertical axis | `0 4` | `0 -4` |
| Horizontal axis | `5 0` | `5 0` |
| Hundredths | `0.01 -0.01` | `0.01 0.01` |
| Boundary coordinates | `-1000 1000` | `-1000 -1000` |
| Decimal pair | `3.5 2.75` | `3.5 -2.75` |

### 548. Reflection in the y-axis

Reflect the point through the y-axis.

- **Input** Decimal coordinates x, y.
- **Output** Print the reflected coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0` | `0 0` |
| **On an axis** | `-2 0` | `2 0` |
| **At least one coordinate is fractional** | `1.5 -3` | `-1.5 -3` |
| Positive pair | `1 1` | `-1 1` |
| Negative first | `-1 1` | `1 1` |
| Both negative | `-1 -1` | `1 -1` |
| Negative second | `1 -1` | `-1 -1` |
| Vertical axis | `0 4` | `0 4` |
| Horizontal axis | `5 0` | `-5 0` |
| Hundredths | `0.01 -0.01` | `-0.01 -0.01` |
| Boundary coordinates | `-1000 1000` | `1000 1000` |
| Decimal pair | `3.5 2.75` | `-3.5 2.75` |

### 549. Reflection in the line y=x

Reflect the point through the line y = x.

- **Input** Decimal coordinates x, y.
- **Output** Print the reflected coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0` | `0 0` |
| **On an axis** | `-2 0` | `0 -2` |
| **At least one coordinate is fractional** | `1.5 -3` | `-3 1.5` |
| Positive pair | `1 1` | `1 1` |
| Negative first | `-1 1` | `1 -1` |
| Both negative | `-1 -1` | `-1 -1` |
| Negative second | `1 -1` | `-1 1` |
| Vertical axis | `0 4` | `4 0` |
| Horizontal axis | `5 0` | `0 5` |
| Hundredths | `0.01 -0.01` | `-0.01 0.01` |
| Boundary coordinates | `-1000 1000` | `1000 -1000` |
| Decimal pair | `3.5 2.75` | `2.75 3.5` |

### 550. Reflection in the line y=-x

Reflect the point through the line y = −x.

- **Input** Decimal coordinates x, y.
- **Output** Print the reflected coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0` | `0 0` |
| **On an axis** | `-2 0` | `0 2` |
| **At least one coordinate is fractional** | `1.5 -3` | `3 -1.5` |
| Positive pair | `1 1` | `-1 -1` |
| Negative first | `-1 1` | `-1 1` |
| Both negative | `-1 -1` | `1 1` |
| Negative second | `1 -1` | `1 -1` |
| Vertical axis | `0 4` | `-4 0` |
| Horizontal axis | `5 0` | `0 -5` |
| Hundredths | `0.01 -0.01` | `0.01 -0.01` |
| Boundary coordinates | `-1000 1000` | `-1000 1000` |
| Decimal pair | `3.5 2.75` | `-2.75 -3.5` |

### 551. Quadrant 1

Does the point lie strictly inside quadrant 1 of the Cartesian plane?

- **Input** Decimal coordinates x, y.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Axis** | `0 1` | `0` |
| **Inside** | `1 1` | `1` |
| **Opposite** | `-1 -1` | `0` |
| All input coordinates are zero | `0 0` | `0` |
| Negative first | `-1 1` | `0` |
| Negative second | `1 -1` | `0` |
| Vertical axis | `0 4` | `0` |
| Horizontal axis | `5 0` | `0` |
| Hundredths | `0.01 -0.01` | `0` |
| Boundary coordinates | `-1000 1000` | `0` |
| Decimal pair | `3.5 2.75` | `1` |

### 552. Quadrant 2

Does the point lie strictly inside quadrant 2 of the Cartesian plane?

- **Input** Decimal coordinates x, y.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Axis** | `0 1` | `0` |
| **Inside** | `-1 1` | `1` |
| **Opposite** | `1 -1` | `0` |
| All input coordinates are zero | `0 0` | `0` |
| Positive pair | `1 1` | `0` |
| Both negative | `-1 -1` | `0` |
| Vertical axis | `0 4` | `0` |
| Horizontal axis | `5 0` | `0` |
| Hundredths | `0.01 -0.01` | `0` |
| Boundary coordinates | `-1000 1000` | `1` |
| Decimal pair | `3.5 2.75` | `0` |

### 553. Quadrant 3

Does the point lie strictly inside quadrant 3 of the Cartesian plane?

- **Input** Decimal coordinates x, y.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Axis** | `0 -1` | `0` |
| **Inside** | `-1 -1` | `1` |
| **Opposite** | `1 1` | `0` |
| All input coordinates are zero | `0 0` | `0` |
| Negative first | `-1 1` | `0` |
| Negative second | `1 -1` | `0` |
| Vertical axis | `0 4` | `0` |
| Horizontal axis | `5 0` | `0` |
| Hundredths | `0.01 -0.01` | `0` |
| Boundary coordinates | `-1000 1000` | `0` |
| Decimal pair | `3.5 2.75` | `0` |

### 554. Quadrant 4

Does the point lie strictly inside quadrant 4 of the Cartesian plane?

- **Input** Decimal coordinates x, y.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Axis** | `0 -1` | `0` |
| **Inside** | `1 -1` | `1` |
| **Opposite** | `-1 1` | `0` |
| All input coordinates are zero | `0 0` | `0` |
| Positive pair | `1 1` | `0` |
| Both negative | `-1 -1` | `0` |
| Vertical axis | `0 4` | `0` |
| Horizontal axis | `5 0` | `0` |
| Hundredths | `0.01 -0.01` | `1` |
| Boundary coordinates | `-1000 1000` | `0` |
| Decimal pair | `3.5 2.75` | `0` |

### 555. Space point record

Define and read a space point using the specified fields.

- **Input** Decimal coordinates x, y, z.
- **Output** Print the fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0 0` | `0 0 0` |
| **On a plane** | `-2 0 4` | `-2 0 4` |
| **At least one coordinate is fractional** | `1.5 -3 2` | `1.5 -3 2` |
| Positive coordinates | `1 1 1` | `1 1 1` |
| Negative z-axis | `0 0 -1` | `0 0 -1` |
| On xy-plane | `2 -1 0` | `2 -1 0` |
| On xz-plane | `-1 0 1` | `-1 0 1` |
| On yz-plane | `0 -2 -3` | `0 -2 -3` |
| Decimals | `-1.5 1.5 0.25` | `-1.5 1.5 0.25` |
| Bounds | `-1000 1000 -1000` | `-1000 1000 -1000` |
| Along x | `1 0 0` | `1 0 0` |
| Along y | `0 1 0` | `0 1 0` |

### 556. Space point record

Read a space point using the specified fields.

- **Input** Decimal coordinates x, y, z.
- **Output** Print the fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0 0` | `0 0 0` |
| **On a plane** | `-2 0 4` | `-2 0 4` |
| **At least one coordinate is fractional** | `1.5 -3 2` | `1.5 -3 2` |
| Positive coordinates | `1 1 1` | `1 1 1` |
| Negative z-axis | `0 0 -1` | `0 0 -1` |
| On xy-plane | `2 -1 0` | `2 -1 0` |
| On xz-plane | `-1 0 1` | `-1 0 1` |
| On yz-plane | `0 -2 -3` | `0 -2 -3` |
| Decimals | `-1.5 1.5 0.25` | `-1.5 1.5 0.25` |
| Bounds | `-1000 1000 -1000` | `-1000 1000 -1000` |
| Along x | `1 0 0` | `1 0 0` |
| Along y | `0 1 0` | `0 1 0` |

### 557. Space point record

Format a space point using the specified fields.

- **Input** Decimal coordinates x, y, z.
- **Output** Print `(x, y, z)` with the indicated punctuation.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0 0` | `(0, 0, 0)` |
| **On a plane** | `-2 0 4` | `(-2, 0, 4)` |
| **At least one coordinate is fractional** | `1.5 -3 2` | `(1.5, -3, 2)` |
| Positive coordinates | `1 1 1` | `(1, 1, 1)` |
| Negative z-axis | `0 0 -1` | `(0, 0, -1)` |
| On xy-plane | `2 -1 0` | `(2, -1, 0)` |
| On xz-plane | `-1 0 1` | `(-1, 0, 1)` |
| On yz-plane | `0 -2 -3` | `(0, -2, -3)` |
| Decimals | `-1.5 1.5 0.25` | `(-1.5, 1.5, 0.25)` |
| Bounds | `-1000 1000 -1000` | `(-1000, 1000, -1000)` |
| Along x | `1 0 0` | `(1, 0, 0)` |
| Along y | `0 1 0` | `(0, 1, 0)` |

### 558. Euclidean distance

Find the Euclidean distance between the points.

- **Input** Two 3D points on one line. Decimal coordinates x, y, z. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The two objects coincide** | `0 0 0 0 0 0` | `0` |
| **Along z** | `-3 1 4 -3 1 -4` | `8` |
| **All axes** | `1 2 3 3 5 9` | `7` |
| First point at (1, 1, 1) | `1 1 1 0 0 0` | `1.732051` |
| First point at (0, 0, -1) | `0 0 -1 0 0 0` | `1` |
| First point at (2, -1, 0) | `2 -1 0 1 1 1` | `2.44949` |
| First point at (-1, 0, 1) | `-1 0 1 1 1 1` | `2.236068` |
| First point at (0, -2, -3) | `0 -2 -3 1 1 1` | `5.09902` |
| First point at (-1.5, 1.5, 0.25) | `-1.5 1.5 0.25 0 0 -1` | `2.462214` |
| First point at (-1000, 1000, -1000) | `-1000 1000 -1000 0 0 -1` | `1731.47365` |
| First point at (1, 0, 0) | `1 0 0 0 0 -1` | `1.414214` |
| First point at (0, 1, 0) | `0 1 0 2 -1 0` | `2.828427` |

### 559. Absolute separation along the x-axis

Find the absolute separation along the x-axis between the points.

- **Input** Two 3D points on one line. Decimal coordinates x, y, z. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The two objects coincide** | `0 0 0 0 0 0` | `0` |
| **Along z** | `-3 1 4 -3 1 -4` | `0` |
| **All axes** | `1 2 3 3 5 9` | `2` |
| First point at (1, 1, 1) | `1 1 1 0 0 0` | `1` |
| First point at (0, 0, -1) | `0 0 -1 0 0 0` | `0` |
| First point at (2, -1, 0) | `2 -1 0 1 1 1` | `1` |
| First point at (-1, 0, 1) | `-1 0 1 1 1 1` | `2` |
| First point at (0, -2, -3) | `0 -2 -3 1 1 1` | `1` |
| First point at (-1.5, 1.5, 0.25) | `-1.5 1.5 0.25 0 0 -1` | `1.5` |
| First point at (-1000, 1000, -1000) | `-1000 1000 -1000 0 0 -1` | `1000` |
| First point at (1, 0, 0) | `1 0 0 0 0 -1` | `1` |
| First point at (0, 1, 0) | `0 1 0 2 -1 0` | `2` |

### 560. Absolute separation along the y-axis

Find the absolute separation along the y-axis between the points.

- **Input** Two 3D points on one line. Decimal coordinates x, y, z. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The two objects coincide** | `0 0 0 0 0 0` | `0` |
| **Along z** | `-3 1 4 -3 1 -4` | `0` |
| **All axes** | `1 2 3 3 5 9` | `3` |
| First point at (1, 1, 1) | `1 1 1 0 0 0` | `1` |
| First point at (0, 0, -1) | `0 0 -1 0 0 0` | `0` |
| First point at (2, -1, 0) | `2 -1 0 1 1 1` | `2` |
| First point at (-1, 0, 1) | `-1 0 1 1 1 1` | `1` |
| First point at (0, -2, -3) | `0 -2 -3 1 1 1` | `3` |
| First point at (-1.5, 1.5, 0.25) | `-1.5 1.5 0.25 0 0 -1` | `1.5` |
| First point at (-1000, 1000, -1000) | `-1000 1000 -1000 0 0 -1` | `1000` |
| First point at (1, 0, 0) | `1 0 0 0 0 -1` | `0` |
| First point at (0, 1, 0) | `0 1 0 2 -1 0` | `2` |

### 561. Absolute separation along the z-axis

Find the absolute separation along the z-axis between the points.

- **Input** Two 3D points on one line. Decimal coordinates x, y, z. Repeat the coordinates for the second point.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The two objects coincide** | `0 0 0 0 0 0` | `0` |
| **Along z** | `-3 1 4 -3 1 -4` | `8` |
| **All axes** | `1 2 3 3 5 9` | `6` |
| First point at (1, 1, 1) | `1 1 1 0 0 0` | `1` |
| First point at (0, 0, -1) | `0 0 -1 0 0 0` | `1` |
| First point at (2, -1, 0) | `2 -1 0 1 1 1` | `1` |
| First point at (-1, 0, 1) | `-1 0 1 1 1 1` | `0` |
| First point at (0, -2, -3) | `0 -2 -3 1 1 1` | `4` |
| First point at (-1.5, 1.5, 0.25) | `-1.5 1.5 0.25 0 0 -1` | `1.25` |
| First point at (-1000, 1000, -1000) | `-1000 1000 -1000 0 0 -1` | `999` |
| First point at (1, 0, 0) | `1 0 0 0 0 -1` | `1` |
| First point at (0, 1, 0) | `0 1 0 2 -1 0` | `0` |

### 562. Reflection in the origin

Reflect the point through the origin.

- **Input** Decimal coordinates x, y, z.
- **Output** Print the reflected coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0 0` | `0 0 0` |
| **On a plane** | `-2 0 4` | `2 0 -4` |
| **At least one coordinate is fractional** | `1.5 -3 2` | `-1.5 3 -2` |
| Positive coordinates | `1 1 1` | `-1 -1 -1` |
| Negative z-axis | `0 0 -1` | `0 0 1` |
| On xy-plane | `2 -1 0` | `-2 1 0` |
| On xz-plane | `-1 0 1` | `1 0 -1` |
| On yz-plane | `0 -2 -3` | `0 2 3` |
| Decimals | `-1.5 1.5 0.25` | `1.5 -1.5 -0.25` |
| Bounds | `-1000 1000 -1000` | `1000 -1000 1000` |
| Along x | `1 0 0` | `-1 0 0` |
| Along y | `0 1 0` | `0 -1 0` |

### 563. Reflection in the xy-plane

Reflect the point through the xy-plane.

- **Input** Decimal coordinates x, y, z.
- **Output** Print the reflected coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0 0` | `0 0 0` |
| **On a plane** | `-2 0 4` | `-2 0 -4` |
| **At least one coordinate is fractional** | `1.5 -3 2` | `1.5 -3 -2` |
| Positive coordinates | `1 1 1` | `1 1 -1` |
| Negative z-axis | `0 0 -1` | `0 0 1` |
| On xy-plane | `2 -1 0` | `2 -1 0` |
| On xz-plane | `-1 0 1` | `-1 0 -1` |
| On yz-plane | `0 -2 -3` | `0 -2 3` |
| Decimals | `-1.5 1.5 0.25` | `-1.5 1.5 -0.25` |
| Bounds | `-1000 1000 -1000` | `-1000 1000 1000` |
| Along x | `1 0 0` | `1 0 0` |
| Along y | `0 1 0` | `0 1 0` |

### 564. Reflection in the xz-plane

Reflect the point through the xz-plane.

- **Input** Decimal coordinates x, y, z.
- **Output** Print the reflected coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0 0` | `0 0 0` |
| **On a plane** | `-2 0 4` | `-2 0 4` |
| **At least one coordinate is fractional** | `1.5 -3 2` | `1.5 3 2` |
| Positive coordinates | `1 1 1` | `1 -1 1` |
| Negative z-axis | `0 0 -1` | `0 0 -1` |
| On xy-plane | `2 -1 0` | `2 1 0` |
| On xz-plane | `-1 0 1` | `-1 0 1` |
| On yz-plane | `0 -2 -3` | `0 2 -3` |
| Decimals | `-1.5 1.5 0.25` | `-1.5 -1.5 0.25` |
| Bounds | `-1000 1000 -1000` | `-1000 -1000 -1000` |
| Along x | `1 0 0` | `1 0 0` |
| Along y | `0 1 0` | `0 -1 0` |

### 565. Reflection in the yz-plane

Reflect the point through the yz-plane.

- **Input** Decimal coordinates x, y, z.
- **Output** Print the reflected coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All input coordinates are zero** | `0 0 0` | `0 0 0` |
| **On a plane** | `-2 0 4` | `2 0 4` |
| **At least one coordinate is fractional** | `1.5 -3 2` | `-1.5 -3 2` |
| Positive coordinates | `1 1 1` | `-1 1 1` |
| Negative z-axis | `0 0 -1` | `0 0 -1` |
| On xy-plane | `2 -1 0` | `-2 -1 0` |
| On xz-plane | `-1 0 1` | `1 0 1` |
| On yz-plane | `0 -2 -3` | `0 -2 -3` |
| Decimals | `-1.5 1.5 0.25` | `1.5 1.5 0.25` |
| Bounds | `-1000 1000 -1000` | `1000 1000 -1000` |
| Along x | `1 0 0` | `-1 0 0` |
| Along y | `0 1 0` | `0 1 0` |

### 566. Circle record

Define and read a circle using the specified fields.

- **Input** Decimals x, y, r for center and radius.
- **Output** Print the fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The radius is one** | `0 0 1` | `0 0 1` |
| **The center is away from the origin** | `-1 3 2` | `-1 3 2` |
| **The radius is less than one** | `1.5 -2 0.5` | `1.5 -2 0.5` |
| Radius 0.01 | `0 0 0.01` | `0 0 0.01` |
| Radius 1 | `1 1 1` | `1 1 1` |
| Radius 2 | `-1 1 2` | `-1 1 2` |
| Radius 3 | `-1 -1 3` | `-1 -1 3` |
| Radius 4 | `1 -1 4` | `1 -1 4` |
| Radius 1000 | `0 4 1000` | `0 4 1000` |
| Radius 0.5 | `5 0 0.5` | `5 0 0.5` |
| Radius 3.25 | `0.01 -0.01 3.25` | `0.01 -0.01 3.25` |
| Radius 5 | `-1000 1000 5` | `-1000 1000 5` |
| Radius 10 | `3.5 2.75 10` | `3.5 2.75 10` |

### 567. Circle record

Read a circle using the specified fields.

- **Input** Decimals x, y, r for center and radius.
- **Output** Print the fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The radius is one** | `0 0 1` | `0 0 1` |
| **The center is away from the origin** | `-1 3 2` | `-1 3 2` |
| **The radius is less than one** | `1.5 -2 0.5` | `1.5 -2 0.5` |
| Radius 0.01 | `0 0 0.01` | `0 0 0.01` |
| Radius 1 | `1 1 1` | `1 1 1` |
| Radius 2 | `-1 1 2` | `-1 1 2` |
| Radius 3 | `-1 -1 3` | `-1 -1 3` |
| Radius 4 | `1 -1 4` | `1 -1 4` |
| Radius 1000 | `0 4 1000` | `0 4 1000` |
| Radius 0.5 | `5 0 0.5` | `5 0 0.5` |
| Radius 3.25 | `0.01 -0.01 3.25` | `0.01 -0.01 3.25` |
| Radius 5 | `-1000 1000 5` | `-1000 1000 5` |
| Radius 10 | `3.5 2.75 10` | `3.5 2.75 10` |

### 568. Circle record

Format a circle using the specified fields.

- **Input** Decimals x, y, r for center and radius.
- **Output** Print `((x, y), r)` with the indicated punctuation.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The radius is one** | `0 0 1` | `((0, 0), 1)` |
| **The center is away from the origin** | `-1 3 2` | `((-1, 3), 2)` |
| **The radius is less than one** | `1.5 -2 0.5` | `((1.5, -2), 0.5)` |
| Radius 0.01 | `0 0 0.01` | `((0, 0), 0.01)` |
| Radius 1 | `1 1 1` | `((1, 1), 1)` |
| Radius 2 | `-1 1 2` | `((-1, 1), 2)` |
| Radius 3 | `-1 -1 3` | `((-1, -1), 3)` |
| Radius 4 | `1 -1 4` | `((1, -1), 4)` |
| Radius 1000 | `0 4 1000` | `((0, 4), 1000)` |
| Radius 0.5 | `5 0 0.5` | `((5, 0), 0.5)` |
| Radius 3.25 | `0.01 -0.01 3.25` | `((0.01, -0.01), 3.25)` |
| Radius 5 | `-1000 1000 5` | `((-1000, 1000), 5)` |
| Radius 10 | `3.5 2.75 10` | `((3.5, 2.75), 10)` |

### 569. Circumference

Find the circumference of the circle.

- **Input** Decimals x, y, r for center and radius.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The radius is one** | `0 0 1` | `6.283185` |
| **The center is away from the origin** | `-1 3 2` | `12.566371` |
| **The radius is less than one** | `1.5 -2 0.5` | `3.141593` |
| Radius 0.01 | `0 0 0.01` | `0.062832` |
| Radius 1 | `1 1 1` | `6.283185` |
| Radius 2 | `-1 1 2` | `12.566371` |
| Radius 3 | `-1 -1 3` | `18.849556` |
| Radius 4 | `1 -1 4` | `25.132741` |
| Radius 1000 | `0 4 1000` | `6283.185307` |
| Radius 0.5 | `5 0 0.5` | `3.141593` |
| Radius 3.25 | `0.01 -0.01 3.25` | `20.420352` |
| Radius 5 | `-1000 1000 5` | `31.415927` |
| Radius 10 | `3.5 2.75 10` | `62.831853` |

### 570. Disk area

Find the area of the disk.

- **Input** Decimals x, y, r for center and radius.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The radius is one** | `0 0 1` | `3.141593` |
| **The center is away from the origin** | `-1 3 2` | `12.566371` |
| **The radius is less than one** | `1.5 -2 0.5` | `0.785398` |
| Radius 0.01 | `0 0 0.01` | `0.000314` |
| Radius 1 | `1 1 1` | `3.141593` |
| Radius 2 | `-1 1 2` | `12.566371` |
| Radius 3 | `-1 -1 3` | `28.274334` |
| Radius 4 | `1 -1 4` | `50.265482` |
| Radius 1000 | `0 4 1000` | `3141592.65359` |
| Radius 0.5 | `5 0 0.5` | `0.785398` |
| Radius 3.25 | `0.01 -0.01 3.25` | `33.183072` |
| Radius 5 | `-1000 1000 5` | `78.539816` |
| Radius 10 | `3.5 2.75 10` | `314.159265` |

### 571. Two circle boundaries

How do the boundaries of the two circles meet?

- **Input** Decimals x, y, r for center and radius. Line 2 gives the second center and radius in the same order.
- **Output** Print `SAME` for coincident boundaries, `APART` for external separation, `INSIDE` for strict nesting, `TOUCH` for tangency, or `CROSS` otherwise.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Both boundaries coincide** | `0 0 2`<br>`0 0 2` | `SAME` |
| **The smaller circle touches from inside** | `0 0 2`<br>`1 0 1` | `TOUCH` |
| **The boundaries have two common points** | `0 0 2`<br>`2 0 2` | `CROSS` |
| The two objects coincide | `0 0 1`<br>`0 0 1` | `SAME` |
| Concentric | `0 0 1`<br>`0 0 3` | `INSIDE` |
| Nested | `0 0 3`<br>`1 0 1` | `INSIDE` |
| Reversed touch | `0 0 1`<br>`1 0 2` | `TOUCH` |
| Overlap | `0 0 1`<br>`1 0 1` | `CROSS` |
| External touch | `0 0 1`<br>`2 0 1` | `TOUCH` |
| Separated | `0 0 1`<br>`3 0 1` | `APART` |
| Just inside contact | `0 0 1`<br>`1.99 0 1` | `CROSS` |
| Just outside contact | `0 0 1`<br>`2.01 0 1` | `APART` |
| Small radius | `0 0 0.01`<br>`1 0 1` | `CROSS` |

### 572. Interior point

Is the given point strictly inside the circle? Boundary points are outside.

- **Input** Decimals x, y, r for center and radius. Line 2 gives the point in 2 dimensions.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The point is the center** | `0 0 2`<br>`0 0` | `1` |
| **Boundary** | `0 0 2`<br>`2 0` | `0` |
| **Exterior** | `0 0 2`<br>`2 1` | `0` |
| Point at x = -3 | `0 0 2`<br>`-3 0` | `0` |
| Point at x = -2 | `0 0 2`<br>`-2 0` | `0` |
| Point at x = -1.99 | `0 0 2`<br>`-1.99 0` | `1` |
| Point at x = -1 | `0 0 2`<br>`-1 0` | `1` |
| Point at x = 0.01 | `0 0 2`<br>`0.01 0` | `1` |
| Point at x = 1 | `0 0 2`<br>`1 0` | `1` |
| Point at x = 1.99 | `0 0 2`<br>`1.99 0` | `1` |
| Point at x = 3 | `0 0 2`<br>`3 0` | `0` |
| Off-axis boundary point | `0 0 1`<br>`0.6 0.8` | `0` |

### 573. Area covered by two disks

Find the area covered by at least one disk. Count their overlap once.

- **Input** Decimals x, y, r for center and radius. Line 2 gives the second center and radius in the same order.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The disks are disjoint** | `0 0 1`<br>`3 0 1` | `6.283185` |
| **One disk contains the other** | `0 0 3`<br>`1 0 1` | `28.274334` |
| **The overlap counts only once** | `0 0 1`<br>`1 0 1` | `5.054816` |
| The two objects coincide | `0 0 1`<br>`0 0 1` | `3.141593` |
| Concentric | `0 0 1`<br>`0 0 3` | `28.274334` |
| Internal touch | `0 0 2`<br>`1 0 1` | `12.566371` |
| Reversed touch | `0 0 1`<br>`1 0 2` | `12.566371` |
| External touch | `0 0 1`<br>`2 0 1` | `6.283185` |
| Just inside contact | `0 0 1`<br>`1.99 0 1` | `6.281853` |
| Just outside contact | `0 0 1`<br>`2.01 0 1` | `6.283185` |
| Small radius | `0 0 0.01`<br>`1 0 1` | `3.14175` |

### 574. Sphere record

Define and read a sphere using the specified fields.

- **Input** Decimals x, y, z, r for center and radius.
- **Output** Print the fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unit sphere** | `0 0 0 1` | `0 0 0 1` |
| **The center is away from the origin** | `-1 3 2 2` | `-1 3 2 2` |
| **The radius is less than one** | `1.5 -2 0 0.5` | `1.5 -2 0 0.5` |
| Radius 0.01 | `0 0 0 0.01` | `0 0 0 0.01` |
| Radius 1 | `1 1 1 1` | `1 1 1 1` |
| Radius 2 | `0 0 -1 2` | `0 0 -1 2` |
| Radius 3 | `2 -1 0 3` | `2 -1 0 3` |
| Radius 4 | `-1 0 1 4` | `-1 0 1 4` |
| Radius 1000 | `0 -2 -3 1000` | `0 -2 -3 1000` |
| Radius 0.5 | `-1.5 1.5 0.25 0.5` | `-1.5 1.5 0.25 0.5` |
| Radius 3.25 | `-1000 1000 -1000 3.25` | `-1000 1000 -1000 3.25` |
| Radius 5 | `1 0 0 5` | `1 0 0 5` |
| Radius 10 | `0 1 0 10` | `0 1 0 10` |

### 575. Sphere record

Read a sphere using the specified fields.

- **Input** Decimals x, y, z, r for center and radius.
- **Output** Print the fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unit sphere** | `0 0 0 1` | `0 0 0 1` |
| **The center is away from the origin** | `-1 3 2 2` | `-1 3 2 2` |
| **The radius is less than one** | `1.5 -2 0 0.5` | `1.5 -2 0 0.5` |
| Radius 0.01 | `0 0 0 0.01` | `0 0 0 0.01` |
| Radius 1 | `1 1 1 1` | `1 1 1 1` |
| Radius 2 | `0 0 -1 2` | `0 0 -1 2` |
| Radius 3 | `2 -1 0 3` | `2 -1 0 3` |
| Radius 4 | `-1 0 1 4` | `-1 0 1 4` |
| Radius 1000 | `0 -2 -3 1000` | `0 -2 -3 1000` |
| Radius 0.5 | `-1.5 1.5 0.25 0.5` | `-1.5 1.5 0.25 0.5` |
| Radius 3.25 | `-1000 1000 -1000 3.25` | `-1000 1000 -1000 3.25` |
| Radius 5 | `1 0 0 5` | `1 0 0 5` |
| Radius 10 | `0 1 0 10` | `0 1 0 10` |

### 576. Sphere record

Format a sphere using the specified fields.

- **Input** Decimals x, y, z, r for center and radius.
- **Output** Print `((x, y, z), r)` with the indicated punctuation.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unit sphere** | `0 0 0 1` | `((0, 0, 0), 1)` |
| **The center is away from the origin** | `-1 3 2 2` | `((-1, 3, 2), 2)` |
| **The radius is less than one** | `1.5 -2 0 0.5` | `((1.5, -2, 0), 0.5)` |
| Radius 0.01 | `0 0 0 0.01` | `((0, 0, 0), 0.01)` |
| Radius 1 | `1 1 1 1` | `((1, 1, 1), 1)` |
| Radius 2 | `0 0 -1 2` | `((0, 0, -1), 2)` |
| Radius 3 | `2 -1 0 3` | `((2, -1, 0), 3)` |
| Radius 4 | `-1 0 1 4` | `((-1, 0, 1), 4)` |
| Radius 1000 | `0 -2 -3 1000` | `((0, -2, -3), 1000)` |
| Radius 0.5 | `-1.5 1.5 0.25 0.5` | `((-1.5, 1.5, 0.25), 0.5)` |
| Radius 3.25 | `-1000 1000 -1000 3.25` | `((-1000, 1000, -1000), 3.25)` |
| Radius 5 | `1 0 0 5` | `((1, 0, 0), 5)` |
| Radius 10 | `0 1 0 10` | `((0, 1, 0), 10)` |

### 577. Surface area

Find the surface area of the sphere.

- **Input** Decimals x, y, z, r for center and radius.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unit sphere** | `0 0 0 1` | `12.566371` |
| **The center is away from the origin** | `-1 3 2 2` | `50.265482` |
| **The radius is less than one** | `1.5 -2 0 0.5` | `3.141593` |
| Radius 0.01 | `0 0 0 0.01` | `0.001257` |
| Radius 1 | `1 1 1 1` | `12.566371` |
| Radius 2 | `0 0 -1 2` | `50.265482` |
| Radius 3 | `2 -1 0 3` | `113.097336` |
| Radius 4 | `-1 0 1 4` | `201.06193` |
| Radius 1000 | `0 -2 -3 1000` | `12566370.614359` |
| Radius 0.5 | `-1.5 1.5 0.25 0.5` | `3.141593` |
| Radius 3.25 | `-1000 1000 -1000 3.25` | `132.73229` |
| Radius 5 | `1 0 0 5` | `314.159265` |
| Radius 10 | `0 1 0 10` | `1256.637061` |

### 578. Volume

Find the volume of the sphere.

- **Input** Decimals x, y, z, r for center and radius.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unit sphere** | `0 0 0 1` | `4.18879` |
| **The center is away from the origin** | `-1 3 2 2` | `33.510322` |
| **The radius is less than one** | `1.5 -2 0 0.5` | `0.523599` |
| Radius 0.01 | `0 0 0 0.01` | `0.000004` |
| Radius 1 | `1 1 1 1` | `4.18879` |
| Radius 2 | `0 0 -1 2` | `33.510322` |
| Radius 3 | `2 -1 0 3` | `113.097336` |
| Radius 4 | `-1 0 1 4` | `268.082573` |
| Radius 1000 | `0 -2 -3 1000` | `4188790204.786391` |
| Radius 0.5 | `-1.5 1.5 0.25 0.5` | `0.523599` |
| Radius 3.25 | `-1000 1000 -1000 3.25` | `143.793314` |
| Radius 5 | `1 0 0 5` | `523.598776` |
| Radius 10 | `0 1 0 10` | `4188.790205` |

### 579. Two sphere surfaces

How do the boundaries of the two spheres meet?

- **Input** Decimals x, y, z, r for center and radius. Line 2 gives the second center and radius in the same order.
- **Output** Print `SAME` for coincident boundaries, `APART` for external separation, `INSIDE` for strict nesting, `TOUCH` for tangency, or `CROSS` otherwise.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Separated** | `0 0 0 1`<br>`3 0 0 1` | `APART` |
| **Nested** | `0 0 0 3`<br>`1 0 0 1` | `INSIDE` |
| **External tangency** | `0 0 0 2`<br>`3 0 0 1` | `TOUCH` |
| The two objects coincide | `0 0 0 1`<br>`0 0 0 1` | `SAME` |
| Concentric | `0 0 0 1`<br>`0 0 0 3` | `INSIDE` |
| Internal touch | `0 0 0 2`<br>`1 0 0 1` | `TOUCH` |
| Reversed touch | `0 0 0 1`<br>`1 0 0 2` | `TOUCH` |
| Overlap | `0 0 0 1`<br>`1 0 0 1` | `CROSS` |
| External touch | `0 0 0 1`<br>`2 0 0 1` | `TOUCH` |
| Just inside contact | `0 0 0 1`<br>`1.99 0 0 1` | `CROSS` |
| Just outside contact | `0 0 0 1`<br>`2.01 0 0 1` | `APART` |
| Small radius | `0 0 0 0.01`<br>`1 0 0 1` | `CROSS` |

### 580. Interior point

Is the point strictly inside the sphere? Exclude points on the surface.

- **Input** Decimals x, y, z, r for center and radius. Line 2 gives the point in 3 dimensions.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The point is the center** | `0 0 0 2`<br>`0 0 0` | `1` |
| **On surface** | `0 0 0 2`<br>`0 2 0` | `0` |
| **Exterior** | `0 0 0 2`<br>`1 2 0` | `0` |
| Point at x = -3 | `0 0 0 2`<br>`-3 0 0` | `0` |
| Point at x = -2 | `0 0 0 2`<br>`-2 0 0` | `0` |
| Point at x = -1.99 | `0 0 0 2`<br>`-1.99 0 0` | `1` |
| Point at x = -1 | `0 0 0 2`<br>`-1 0 0` | `1` |
| Point at x = 0.01 | `0 0 0 2`<br>`0.01 0 0` | `1` |
| Point at x = 1 | `0 0 0 2`<br>`1 0 0` | `1` |
| Point at x = 1.99 | `0 0 0 2`<br>`1.99 0 0` | `1` |
| Point at x = 2 | `0 0 0 2`<br>`2 0 0` | `0` |
| Point at x = 3 | `0 0 0 2`<br>`3 0 0` | `0` |
| Off-axis boundary point | `0 0 0 1`<br>`0.6 0.8 0` | `0` |

### 581. Triangle record

Define and read a triangle using the specified fields.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print the fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Right triangle** | `0 0 3 0 0 4` | `0 0 3 0 0 4` |
| **Right isosceles** | `0 0 1 0 0 1` | `0 0 1 0 0 1` |
| **Isosceles** | `-2 0 2 0 0 3` | `-2 0 2 0 0 3` |
| Reversed orientation | `0 0 0 1 1 0` | `0 0 0 1 1 0` |
| No vertex is at the origin | `1 1 4 1 1 5` | `1 1 4 1 1 5` |
| Vertical base | `-1 -2 -1 2 3 1` | `-1 -2 -1 2 3 1` |
| Isosceles | `0 0 2 0 1 3` | `0 0 2 0 1 3` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `0 0 0.01 0 0 0.01` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `-1000 0 0 1000 1000 0` |
| Almost collinear | `0 0 1 1 2 2.01` | `0 0 1 1 2 2.01` |
| Equal base heights | `2 1 3 5 4 1` | `2 1 3 5 4 1` |
| Mixed signs | `1 -4 3 2 5 6` | `1 -4 3 2 5 6` |

### 582. Triangle record

Read a triangle using the specified fields.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print the fields in input order.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Right triangle** | `0 0 3 0 0 4` | `0 0 3 0 0 4` |
| **Right isosceles** | `0 0 1 0 0 1` | `0 0 1 0 0 1` |
| **Isosceles** | `-2 0 2 0 0 3` | `-2 0 2 0 0 3` |
| Reversed orientation | `0 0 0 1 1 0` | `0 0 0 1 1 0` |
| No vertex is at the origin | `1 1 4 1 1 5` | `1 1 4 1 1 5` |
| Vertical base | `-1 -2 -1 2 3 1` | `-1 -2 -1 2 3 1` |
| Isosceles | `0 0 2 0 1 3` | `0 0 2 0 1 3` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `0 0 0.01 0 0 0.01` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `-1000 0 0 1000 1000 0` |
| Almost collinear | `0 0 1 1 2 2.01` | `0 0 1 1 2 2.01` |
| Equal base heights | `2 1 3 5 4 1` | `2 1 3 5 4 1` |
| Mixed signs | `1 -4 3 2 5 6` | `1 -4 3 2 5 6` |

### 583. Triangle record

Format a triangle using the specified fields.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print `((x1, y1), (x2, y2), (x3, y3))` with the indicated punctuation.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Right triangle** | `0 0 3 0 0 4` | `((0, 0), (3, 0), (0, 4))` |
| **Right isosceles** | `0 0 1 0 0 1` | `((0, 0), (1, 0), (0, 1))` |
| **Isosceles** | `-2 0 2 0 0 3` | `((-2, 0), (2, 0), (0, 3))` |
| Reversed orientation | `0 0 0 1 1 0` | `((0, 0), (0, 1), (1, 0))` |
| No vertex is at the origin | `1 1 4 1 1 5` | `((1, 1), (4, 1), (1, 5))` |
| Vertical base | `-1 -2 -1 2 3 1` | `((-1, -2), (-1, 2), (3, 1))` |
| Isosceles | `0 0 2 0 1 3` | `((0, 0), (2, 0), (1, 3))` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `((0, 0), (0.01, 0), (0, 0.01))` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `((-1000, 0), (0, 1000), (1000, 0))` |
| Almost collinear | `0 0 1 1 2 2.01` | `((0, 0), (1, 1), (2, 2.01))` |
| Equal base heights | `2 1 3 5 4 1` | `((2, 1), (3, 5), (4, 1))` |
| Mixed signs | `1 -4 3 2 5 6` | `((1, -4), (3, 2), (5, 6))` |

### 584. Valid triangle

Do the points form a triangle with nonzero area?

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Repeated** | `0 0 0 0 1 1` | `0` |
| **Collinear** | `0 0 1 1 2 2` | `0` |
| **Valid** | `0 0 0 1 2 3` | `1` |
| Right angle | `0 0 1 0 0 1` | `1` |
| Reversed orientation | `0 0 0 1 1 0` | `1` |
| No vertex is at the origin | `1 1 4 1 1 5` | `1` |
| Vertical base | `-1 -2 -1 2 3 1` | `1` |
| Isosceles | `0 0 2 0 1 3` | `1` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `1` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `1` |
| Almost collinear | `0 0 1 1 2 2.01` | `1` |
| Equal base heights | `2 1 3 5 4 1` | `1` |
| Mixed signs | `1 -4 3 2 5 6` | `1` |

### 585. Triangle perimeter

Find the perimeter of the triangle.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Right triangle** | `0 0 3 0 0 4` | `12` |
| **Right isosceles** | `0 0 1 0 0 1` | `3.414214` |
| **Isosceles** | `-2 0 2 0 0 3` | `11.211103` |
| Reversed orientation | `0 0 0 1 1 0` | `3.414214` |
| No vertex is at the origin | `1 1 4 1 1 5` | `12` |
| Vertical base | `-1 -2 -1 2 3 1` | `13.123106` |
| Isosceles | `0 0 2 0 1 3` | `8.324555` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `0.034142` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `4828.427125` |
| Almost collinear | `0 0 1 1 2 2.01` | `5.671023` |
| Equal base heights | `2 1 3 5 4 1` | `10.246211` |
| Mixed signs | `1 -4 3 2 5 6` | `21.567021` |

### 586. Triangle area

Find the area of the triangle.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Right triangle** | `0 0 3 0 0 4` | `6` |
| **Right isosceles** | `0 0 1 0 0 1` | `0.5` |
| **Isosceles** | `-2 0 2 0 0 3` | `6` |
| Reversed orientation | `0 0 0 1 1 0` | `0.5` |
| No vertex is at the origin | `1 1 4 1 1 5` | `6` |
| Vertical base | `-1 -2 -1 2 3 1` | `8` |
| Isosceles | `0 0 2 0 1 3` | `3` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `0.00005` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `1000000` |
| Almost collinear | `0 0 1 1 2 2.01` | `0.005` |
| Equal base heights | `2 1 3 5 4 1` | `4` |
| Mixed signs | `1 -4 3 2 5 6` | `2` |

### 587. Triangle centroid

Find the centroid of the triangle.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print the two centroid coordinates.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Right triangle** | `0 0 3 0 0 4` | `1 1.333333` |
| **Right isosceles** | `0 0 1 0 0 1` | `0.333333 0.333333` |
| **Isosceles** | `-2 0 2 0 0 3` | `0 1` |
| Reversed orientation | `0 0 0 1 1 0` | `0.333333 0.333333` |
| No vertex is at the origin | `1 1 4 1 1 5` | `2 2.333333` |
| Vertical base | `-1 -2 -1 2 3 1` | `0.333333 0.333333` |
| Isosceles | `0 0 2 0 1 3` | `1 1` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `0.003333 0.003333` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `0 333.333333` |
| Almost collinear | `0 0 1 1 2 2.01` | `1 1.003333` |
| Equal base heights | `2 1 3 5 4 1` | `3 2.333333` |
| Mixed signs | `1 -4 3 2 5 6` | `3 1.333333` |

### 588. Triangle vertex with the greatest x-coordinate

Find the vertex with the greatest x-coordinate of the triangle.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print both coordinates. Use the first vertex in a tie.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Tied x** | `0 0 3 0 3 4` | `3 0` |
| **Second vertex** | `0 0 1 0 0 1` | `1 0` |
| **Tied base height** | `-2 0 2 0 0 3` | `2 0` |
| Reversed orientation | `0 0 0 1 1 0` | `1 0` |
| No vertex is at the origin | `1 1 4 1 1 5` | `4 1` |
| Vertical base | `-1 -2 -1 2 3 1` | `3 1` |
| Isosceles | `0 0 2 0 1 3` | `2 0` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `0.01 0` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `1000 0` |
| Almost collinear | `0 0 1 1 2 2.01` | `2 2.01` |
| Equal base heights | `2 1 3 5 4 1` | `4 1` |
| Mixed signs | `1 -4 3 2 5 6` | `5 6` |

### 589. Triangle vertex with the least y-coordinate

Find the vertex with the least y-coordinate of the triangle.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print both coordinates. Use the first vertex in a tie.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Right triangle** | `0 0 3 0 0 4` | `0 0` |
| **Right isosceles** | `0 0 1 0 0 1` | `0 0` |
| **Isosceles** | `-2 0 2 0 0 3` | `-2 0` |
| Reversed orientation | `0 0 0 1 1 0` | `0 0` |
| No vertex is at the origin | `1 1 4 1 1 5` | `1 1` |
| Vertical base | `-1 -2 -1 2 3 1` | `-1 -2` |
| Isosceles | `0 0 2 0 1 3` | `0 0` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `0 0` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `-1000 0` |
| Almost collinear | `0 0 1 1 2 2.01` | `0 0` |
| Equal base heights | `2 1 3 5 4 1` | `2 1` |
| Mixed signs | `1 -4 3 2 5 6` | `1 -4` |

### 590. Distance to vertices

Find the sum of the distances from P to the vertices.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C. Line 2 gives two decimal coordinates for P.
- **Output** Print the value.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Interior** | `0 0 3 0 0 4`<br>`1 1` | `6.812559` |
| **Vertex** | `0 0 3 0 0 4`<br>`0 0` | `7` |
| **Exterior** | `0 0 3 0 0 4`<br>`3 4` | `12` |
| Vertex B | `0 0 3 0 0 4`<br>`3 0` | `8` |
| Vertex C | `0 0 3 0 0 4`<br>`0 4` | `9` |
| Horizontal edge | `0 0 3 0 0 4`<br>`1 0` | `7.123106` |
| Vertical edge | `0 0 3 0 0 4`<br>`0 1` | `7.162278` |
| Sloping edge | `0 0 3 0 0 4`<br>`1.5 2` | `7.5` |
| Extended edge | `0 0 3 0 0 4`<br>`-1 0` | `9.123106` |
| Near vertex | `0 0 3 0 0 4`<br>`0.01 0.01` | `6.994171` |
| Just outside | `0 0 3 0 0 4`<br>`1.5 2.01` | `7.508022` |

### 591. Point in a triangle

Is P inside the triangle or on its boundary?

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C. Line 2 gives two decimal coordinates for P.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A strictly interior point qualifies** | `0 0 3 0 0 4`<br>`1 1` | `1` |
| **A vertex lies on the included boundary** | `0 0 3 0 0 4`<br>`0 0` | `1` |
| **The point is outside the triangle** | `0 0 3 0 0 4`<br>`3 4` | `0` |
| Vertex B | `0 0 3 0 0 4`<br>`3 0` | `1` |
| Vertex C | `0 0 3 0 0 4`<br>`0 4` | `1` |
| Horizontal edge | `0 0 3 0 0 4`<br>`1 0` | `1` |
| Vertical edge | `0 0 3 0 0 4`<br>`0 1` | `1` |
| Sloping edge | `0 0 3 0 0 4`<br>`1.5 2` | `1` |
| Extended edge | `0 0 3 0 0 4`<br>`-1 0` | `0` |
| Near vertex | `0 0 3 0 0 4`<br>`0.01 0.01` | `1` |
| Just outside | `0 0 3 0 0 4`<br>`1.5 2.01` | `0` |

### 592. Triangle by coordinates

Classify the triangle by its vertices.

- **Input** Six decimals x₁, y₁, x₂, y₂, x₃, y₃ for vertices A, B, C.
- **Output** Print `EQUILATERAL`, `RIGHT_ISOSCELES`, `RIGHT`, `ISOSCELES` or `SCALENE`. Use the first applicable label.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. The vertices are noncollinear.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A right angle with unequal legs** | `0 0 3 0 0 4` | `RIGHT` |
| **Two classifications apply to the same triangle** | `0 0 1 0 0 1` | `RIGHT_ISOSCELES` |
| **Two equal sides without a right angle** | `-2 0 2 0 0 3` | `ISOSCELES` |
| Reversed orientation | `0 0 0 1 1 0` | `RIGHT_ISOSCELES` |
| No vertex is at the origin | `1 1 4 1 1 5` | `RIGHT` |
| Vertical base | `-1 -2 -1 2 3 1` | `SCALENE` |
| Isosceles | `0 0 2 0 1 3` | `ISOSCELES` |
| Smallest grid step | `0 0 0.01 0 0 0.01` | `RIGHT_ISOSCELES` |
| Coordinate bounds | `-1000 0 0 1000 1000 0` | `RIGHT_ISOSCELES` |
| Almost collinear | `0 0 1 1 2 2.01` | `SCALENE` |
| Equal base heights | `2 1 3 5 4 1` | `ISOSCELES` |
| Mixed signs | `1 -4 3 2 5 6` | `SCALENE` |

## Unit 09. Calendar and structured records

[Contents](#contents) · [Conventions](#conventions)

**Dates and records.** Write dates as `day month year` without padding unless a display format is specified. Use the proleptic Gregorian calendar for all years. Use 24-hour times from `00:00` through `23:59`.

For 607–620, each record occupies one line. Separate fields with `;` and no surrounding spaces. Names and text fields are nonempty, have no delimiter or line break, and respect the stated character limits. Text IDs contain letters or digits. Keep all fields in input order. Normalize numeric output as above.

Jump to exercises [593](#593-date-record) · [612](#612-player-details).

### 593. Date record

Define a record for a calendar date.

- **Input** A date in day, month, year order.
- **Output** Print the fields in input order.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The earliest valid date** | `1 1 1` | `1 1 1` |
| **February 29 is a valid date in this year** | `29 2 2000` | `29 2 2000` |
| **Last representable date** | `31 12 9999` | `31 12 9999` |
| Second date | `2 1 1` | `2 1 1` |
| A century year that is not divisible by 400 | `28 2 1900` | `28 2 1900` |
| March after 28 days | `1 3 1900` | `1 3 1900` |
| March after 29 days | `1 3 2000` | `1 3 2000` |
| End of April | `30 4 2024` | `30 4 2024` |
| Start of May | `1 5 2024` | `1 5 2024` |
| Year end | `31 12 2023` | `31 12 2023` |
| New year | `1 1 2024` | `1 1 2024` |
| Before leap day | `28 2 2024` | `28 2 2024` |
| Penultimate date | `30 12 9999` | `30 12 9999` |

### 594. Date record

Read a calendar date into a record.

- **Input** A date in day, month, year order.
- **Output** Print the fields in input order.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The earliest valid date** | `1 1 1` | `1 1 1` |
| **February 29 is a valid date in this year** | `29 2 2000` | `29 2 2000` |
| **Last representable date** | `31 12 9999` | `31 12 9999` |
| Second date | `2 1 1` | `2 1 1` |
| A century year that is not divisible by 400 | `28 2 1900` | `28 2 1900` |
| March after 28 days | `1 3 1900` | `1 3 1900` |
| March after 29 days | `1 3 2000` | `1 3 2000` |
| End of April | `30 4 2024` | `30 4 2024` |
| Start of May | `1 5 2024` | `1 5 2024` |
| Year end | `31 12 2023` | `31 12 2023` |
| New year | `1 1 2024` | `1 1 2024` |
| Before leap day | `28 2 2024` | `28 2 2024` |
| Penultimate date | `30 12 9999` | `30 12 9999` |

### 595. Format a date

Write the date with leading zeros.

- **Input** A date in day, month, year order.
- **Output** Print DD/MM/YYYY.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The earliest valid date** | `1 1 1` | `01/01/0001` |
| **February 29 is a valid date in this year** | `29 2 2000` | `29/02/2000` |
| **Last representable date** | `31 12 9999` | `31/12/9999` |
| Second date | `2 1 1` | `02/01/0001` |
| A century year that is not divisible by 400 | `28 2 1900` | `28/02/1900` |
| March after 28 days | `1 3 1900` | `01/03/1900` |
| March after 29 days | `1 3 2000` | `01/03/2000` |
| End of April | `30 4 2024` | `30/04/2024` |
| Start of May | `1 5 2024` | `01/05/2024` |
| Year end | `31 12 2023` | `31/12/2023` |
| New year | `1 1 2024` | `01/01/2024` |
| Before leap day | `28 2 2024` | `28/02/2024` |
| Penultimate date | `30 12 9999` | `30/12/9999` |

### 596. Leap year

Is this a Gregorian leap year?

- **Input** Integer year y.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ y ≤ 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Ordinary** | `2023` | `0` |
| **A century year that is not divisible by 400** | `1900` | `0` |
| **The century year is divisible by 400** | `2000` | `1` |
| First year | `1` | `0` |
| First leap year | `4` | `1` |
| First century | `100` | `0` |
| Fourth century | `400` | `1` |
| The century year is divisible by 400 | `1600` | `1` |
| Century exception | `1700` | `0` |
| Century exception | `1800` | `0` |
| Next century | `2100` | `0` |
| The century year is divisible by 400 | `2400` | `1` |
| Last year | `9999` | `0` |

### 597. Day of year

Find the day number within the year, counting January 1 as day 1.

- **Input** A date in day, month, year order.
- **Output** Print one integer.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **New Year** | `1 1 1` | `1` |
| **February 29 is a valid date in this year** | `29 2 2000` | `60` |
| **Leap year end** | `31 12 2024` | `366` |
| Second date | `2 1 1` | `2` |
| A century year that is not divisible by 400 | `28 2 1900` | `59` |
| March after 28 days | `1 3 1900` | `60` |
| March after 29 days | `1 3 2000` | `61` |
| End of April | `30 4 2024` | `121` |
| Start of May | `1 5 2024` | `122` |
| Year end | `31 12 2023` | `365` |
| New year | `1 1 2024` | `1` |
| Before leap day | `28 2 2024` | `59` |
| Penultimate date | `30 12 9999` | `364` |
| Final date | `31 12 9999` | `365` |

### 598. Absolute day number

Find the day number counting 1 January, year 1 as day 1.

- **Input** A date in day, month, year order.
- **Output** Print one integer.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The earliest valid date** | `1 1 1` | `1` |
| **February 29 is a valid date in this year** | `29 2 2000` | `730179` |
| **Last representable date** | `31 12 9999` | `3652059` |
| Second date | `2 1 1` | `2` |
| A century year that is not divisible by 400 | `28 2 1900` | `693654` |
| March after 28 days | `1 3 1900` | `693655` |
| March after 29 days | `1 3 2000` | `730180` |
| End of April | `30 4 2024` | `739006` |
| Start of May | `1 5 2024` | `739007` |
| Year end | `31 12 2023` | `738885` |
| New year | `1 1 2024` | `738886` |
| Before leap day | `28 2 2024` | `738944` |
| Penultimate date | `30 12 9999` | `3652058` |

### 599. Date within a year

Find day k of year y, counting from 1.

- **Input** Integers y, k.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. 1 ≤ k ≤ 365 or 1 ≤ k ≤ 366 in a leap year.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The first day is January 1** | `2023 1` | `1 1 2023` |
| **Day 60 is February 29 in a leap year** | `2024 60` | `29 2 2024` |
| **The final day of a leap year** | `2000 366` | `31 12 2000` |
| First day | `1 1` | `1 1 1` |
| First year end | `1 365` | `31 12 1` |
| First leap year end | `4 366` | `31 12 4` |
| Ordinary century | `1900 60` | `1 3 1900` |
| The century year is divisible by 400 | `2000 60` | `29 2 2000` |
| Before leap day | `2024 59` | `28 2 2024` |
| After leap day | `2024 61` | `1 3 2024` |
| Ordinary year end | `2023 365` | `31 12 2023` |
| Leap year end | `2024 366` | `31 12 2024` |
| Final date | `9999 365` | `31 12 9999` |

### 600. Date from absolute day number

Find the date with absolute day number n. Day 1 is 1 January, year 1.

- **Input** One integer n.
- **Output** Print day, month and year.
- **Constraints** 1 ≤ n ≤ 3652059.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **First date allowed** | `1` | `1 1 1` |
| **The first day of the second year** | `366` | `1 1 2` |
| **Last date allowed** | `3652059` | `31 12 9999` |
| Next day | `2` | `2 1 1` |
| End of January | `31` | `31 1 1` |
| February start | `32` | `1 2 1` |
| February end | `59` | `28 2 1` |
| March start | `60` | `1 3 1` |
| Year end | `365` | `31 12 1` |
| End of fourth year | `1461` | `31 12 4` |
| Fifth year | `1462` | `1 1 5` |

### 601. Next day

Find the next calendar date.

- **Input** A date in day, month, year order.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. The result must also be valid.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **February 29 is a valid date in this year** | `28 2 2024` | `29 2 2024` |
| **Century** | `28 2 1900` | `1 3 1900` |
| **The result crosses a year boundary** | `31 12 2025` | `1 1 2026` |
| The earliest valid date | `1 1 1` | `2 1 1` |
| Second date | `2 1 1` | `3 1 1` |
| March after 28 days | `1 3 1900` | `2 3 1900` |
| The century year is divisible by 400 | `29 2 2000` | `1 3 2000` |
| March after 29 days | `1 3 2000` | `2 3 2000` |
| End of April | `30 4 2024` | `1 5 2024` |
| Start of May | `1 5 2024` | `2 5 2024` |
| Year end | `31 12 2023` | `1 1 2024` |
| New year | `1 1 2024` | `2 1 2024` |
| Penultimate date | `30 12 9999` | `31 12 9999` |

### 602. Previous day

Find the previous calendar date.

- **Input** A date in day, month, year order.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. The result must also be valid.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Leap year** | `1 3 2024` | `29 2 2024` |
| **Ordinary year** | `1 3 2023` | `28 2 2023` |
| **The result crosses a year boundary** | `1 1 2026` | `31 12 2025` |
| Second date | `2 1 1` | `1 1 1` |
| A century year that is not divisible by 400 | `28 2 1900` | `27 2 1900` |
| March after 28 days | `1 3 1900` | `28 2 1900` |
| The century year is divisible by 400 | `29 2 2000` | `28 2 2000` |
| March after 29 days | `1 3 2000` | `29 2 2000` |
| End of April | `30 4 2024` | `29 4 2024` |
| Start of May | `1 5 2024` | `30 4 2024` |
| Year end | `31 12 2023` | `30 12 2023` |
| New year | `1 1 2024` | `31 12 2023` |
| Before leap day | `28 2 2024` | `27 2 2024` |
| Penultimate date | `30 12 9999` | `29 12 9999` |
| Final date | `31 12 9999` | `30 12 9999` |

### 603. Offset after a date

Find the date k days after the input date.

- **Input** A date in day, month, year order. Line 2 gives integer k.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. 0 ≤ k ≤ 3652058. The resulting year must also lie in range.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The day offset is zero** | `1 1 2024`<br>`0` | `1 1 2024` |
| **The interval crosses a leap day** | `28 2 2024`<br>`2` | `1 3 2024` |
| **New year** | `31 12 2023`<br>`1` | `1 1 2024` |
| No movement | `1 1 2000`<br>`0` | `1 1 2000` |
| A century year that is not divisible by 400 | `28 2 1900`<br>`1` | `1 3 1900` |
| February 29 is a valid date in this year | `29 2 2024`<br>`1` | `1 3 2024` |
| March boundary | `1 3 2024`<br>`2` | `3 3 2024` |
| Month change | `30 4 2020`<br>`30` | `30 5 2020` |
| Year boundary | `31 12 2020`<br>`31` | `31 1 2021` |
| Ordinary year | `1 1 2023`<br>`365` | `1 1 2024` |
| 366 days | `31 12 2000`<br>`366` | `1 1 2002` |
| Long interval | `15 6 1900`<br>`10000` | `1 11 1927` |
| Full date range | `1 1 1`<br>`3652058` | `31 12 9999` |

### 604. Offset before a date

Find the date k days before the input date.

- **Input** A date in day, month, year order. Line 2 gives integer k.
- **Output** Print day, month and year.
- **Constraints** Valid Gregorian dates, years 1 through 9999. 0 ≤ k ≤ 3652058. The resulting year must also lie in range.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The day offset is zero** | `1 1 2024`<br>`0` | `1 1 2024` |
| **The interval crosses a leap day** | `1 3 2024`<br>`2` | `28 2 2024` |
| **Previous year** | `1 1 2024`<br>`1` | `31 12 2023` |
| No movement | `1 1 2000`<br>`0` | `1 1 2000` |
| A century year that is not divisible by 400 | `28 2 1900`<br>`1` | `27 2 1900` |
| February 29 is a valid date in this year | `29 2 2024`<br>`1` | `28 2 2024` |
| Month change | `30 4 2020`<br>`30` | `31 3 2020` |
| Year boundary | `31 12 2020`<br>`31` | `30 11 2020` |
| Ordinary year | `1 1 2023`<br>`365` | `1 1 2022` |
| 366 days | `31 12 2000`<br>`366` | `31 12 1999` |
| Long interval | `15 6 1900`<br>`10000` | `27 1 1873` |
| Full date range | `31 12 9999`<br>`3652058` | `1 1 1` |

### 605. Elapsed days

Find the absolute number of days between the two dates.

- **Input** A date in day, month, year order. Repeat on line 2.
- **Output** Print one integer.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Same date** | `1 1 1`<br>`1 1 1` | `0` |
| **The interval crosses a leap day** | `28 2 2024`<br>`1 3 2024` | `2` |
| **Reverse order** | `1 1 2025`<br>`31 12 2024` | `1` |
| The years are 1 and 9999 | `1 1 1`<br>`30 12 9999` | `3652057` |
| The years are 2000 and 2024 | `29 2 2000`<br>`28 2 2024` | `8765` |
| The years are 9999 and 2024 | `31 12 9999`<br>`1 1 2024` | `2913173` |
| The years are 1 and 2023 | `2 1 1`<br>`31 12 2023` | `738883` |
| The years are 1900 and 2024 | `28 2 1900`<br>`1 5 2024` | `45353` |
| The years are 1900 and 2024 | `1 3 1900`<br>`30 4 2024` | `45351` |
| The dates coincide | `1 3 2000`<br>`1 3 2000` | `0` |
| The years are 2024 and 1900 | `30 4 2024`<br>`1 3 1900` | `45351` |
| The years are 2024 and 1900 | `1 5 2024`<br>`28 2 1900` | `45353` |
| The years are 2023 and 1 | `31 12 2023`<br>`2 1 1` | `738883` |
| The years are 2024 and 9999 | `1 1 2024`<br>`31 12 9999` | `2913173` |
| The years are 2024 and 2000 | `28 2 2024`<br>`29 2 2000` | `8765` |
| The years are 9999 and 1 | `30 12 9999`<br>`1 1 1` | `3652057` |

### 606. Compare dates

Compare the first date with the second.

- **Input** A date in day, month, year order. Repeat on line 2.
- **Output** Print −1, 0 or 1 if the first is earlier, equal or later.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Same date** | `1 1 1`<br>`1 1 1` | `0` |
| **The interval crosses a leap day** | `28 2 2024`<br>`1 3 2024` | `-1` |
| **Reverse order** | `1 1 2025`<br>`31 12 2024` | `1` |
| The years are 1 and 9999 | `1 1 1`<br>`30 12 9999` | `-1` |
| The years are 2000 and 2024 | `29 2 2000`<br>`28 2 2024` | `-1` |
| The years are 9999 and 2024 | `31 12 9999`<br>`1 1 2024` | `1` |
| The years are 1 and 2023 | `2 1 1`<br>`31 12 2023` | `-1` |
| The years are 1900 and 2024 | `28 2 1900`<br>`1 5 2024` | `-1` |
| The years are 1900 and 2024 | `1 3 1900`<br>`30 4 2024` | `-1` |
| The dates coincide | `1 3 2000`<br>`1 3 2000` | `0` |
| The years are 2024 and 1900 | `30 4 2024`<br>`1 3 1900` | `1` |
| The years are 2024 and 1900 | `1 5 2024`<br>`28 2 1900` | `1` |
| The years are 2023 and 1 | `31 12 2023`<br>`2 1 1` | `1` |
| The years are 2024 and 9999 | `1 1 2024`<br>`31 12 9999` | `-1` |
| The years are 2024 and 2000 | `28 2 2024`<br>`29 2 2000` | `1` |
| The years are 9999 and 1 | `30 12 9999`<br>`1 1 1` | `1` |

### D01. Day of the week

Which weekday contains the date?

- **Input** A date in day, month, year order.
- **Output** Print `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` or `SUN`.
- **Constraints** Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The first supported date** | `1 1 1` | `MON` |
| **February 29 is a valid date in this year** | `29 2 2000` | `TUE` |
| **Last representable date** | `31 12 9999` | `FRI` |
| Calendar date 2 1 1 | `2 1 1` | `TUE` |
| Calendar date 28 2 1900 | `28 2 1900` | `WED` |
| Calendar date 1 3 1900 | `1 3 1900` | `THU` |
| Calendar date 1 3 2000 | `1 3 2000` | `WED` |
| Calendar date 30 4 2024 | `30 4 2024` | `TUE` |
| Calendar date 1 5 2024 | `1 5 2024` | `WED` |
| Calendar date 31 12 2023 | `31 12 2023` | `SUN` |
| Calendar date 1 1 2024 | `1 1 2024` | `MON` |
| Calendar date 28 2 2024 | `28 2 2024` | `WED` |
| Calendar date 30 12 9999 | `30 12 9999` | `THU` |

### 607. Province details

Store the province in a typed record.

- **Input** One record containing integer code, province name, decimal area.
- **Output** Print the record in the same field order.
- **Constraints** Integer code from 1 to 32767, name up to 30 characters, area in (0, 10⁷].

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Lower bounds** | `1;Nam;0.01` | `1;Nam;0.01` |
| **Spaced name** | `48;Da Nang;1285.4` | `48;Da Nang;1285.4` |
| **Upper bounds** | `32767;Ban Mai;10000000` | `32767;Ban Mai;10000000` |
| Area 1 | `101;Da Nang;1` | `101;Da Nang;1` |
| Area 100 | `102;Ban Mai;100` | `102;Ban Mai;100` |
| Area 35.75 | `103;Nam;35.75` | `103;Nam;35.75` |
| Area 10 | `104;Da Nang;10` | `104;Da Nang;10` |
| Area 9999999 | `105;Ban Mai;9999999` | `105;Ban Mai;9999999` |
| Area 3000 | `106;Nam;3000` | `106;Nam;3000` |
| Area 1234.5 | `107;Da Nang;1234.5` | `107;Da Nang;1234.5` |
| Area 0.02 | `108;Ban Mai;0.02` | `108;Ban Mai;0.02` |
| Area 0.1 | `109;Nam;0.1` | `109;Nam;0.1` |

### 608. Milk carton details

Store the milk carton in a typed record.

- **Input** One record containing brand, decimal weight in grams, expiry date.
- **Output** Print the record in the same field order.
- **Constraints** Brand up to 20 characters, weight in (0, 10⁶] grams. Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The weight is at its lower limit** | `A;0.01;1 1 1` | `A;0.01;1 1 1` |
| **Leap date** | `Blue Milk;250;29 2 2024` | `Blue Milk;250;29 2 2024` |
| **Largest weight** | `Farm;1000000;31 12 9999` | `Farm;1000000;31 12 9999` |
| Expiry 1 1 1 | `R1;100.5;1 1 1` | `R1;100.5;1 1 1` |
| Expiry 28 2 1900 | `R2;200.5;28 2 1900` | `R2;200.5;28 2 1900` |
| Expiry 29 2 2000 | `R3;300.5;29 2 2000` | `R3;300.5;29 2 2000` |
| Expiry 30 4 2024 | `R4;400.5;30 4 2024` | `R4;400.5;30 4 2024` |
| Expiry 31 5 2024 | `R5;500.5;31 5 2024` | `R5;500.5;31 5 2024` |
| Expiry 1 3 2025 | `R6;600.5;1 3 2025` | `R6;600.5;1 3 2025` |
| Expiry 1 1 2026 | `R7;700.5;1 1 2026` | `R7;700.5;1 1 2026` |
| Expiry 31 12 2026 | `R8;800.5;31 12 2026` | `R8;800.5;31 12 2026` |
| Expiry 31 12 9999 | `R9;900.5;31 12 9999` | `R9;900.5;31 12 9999` |

### 609. Movie ticket details

Store the movie ticket in a typed record.

- **Input** One record containing film title, integer price, time, date.
- **Output** Print the record in the same field order.
- **Constraints** Title up to 20 characters. Price 0 to 2147483647. Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Free ticket** | `Sky;0;00:00;1 1 2024` | `Sky;0;00:00;1 1 2024` |
| **Leap date** | `Blue Sea;90000;12:30;29 2 2024` | `Blue Sea;90000;12:30;29 2 2024` |
| **Last minute** | `Moon;2147483647;23:59;31 12 2026` | `Moon;2147483647;23:59;31 12 2026` |
| Time 00:01 | `R1;90000;00:01;29 2 2024` | `R1;90000;00:01;29 2 2024` |
| Time 01:00 | `R2;2147483647;01:00;31 12 2026` | `R2;2147483647;01:00;31 12 2026` |
| Time 09:59 | `R3;0;09:59;1 1 2024` | `R3;0;09:59;1 1 2024` |
| Time 10:00 | `R4;90000;10:00;29 2 2024` | `R4;90000;10:00;29 2 2024` |
| Time 11:59 | `R5;2147483647;11:59;31 12 2026` | `R5;2147483647;11:59;31 12 2026` |
| Time 12:00 | `R6;0;12:00;1 1 2024` | `R6;0;12:00;1 1 2024` |
| Time 12:01 | `R7;90000;12:01;29 2 2024` | `R7;90000;12:01;29 2 2024` |
| Time 23:00 | `R8;2147483647;23:00;31 12 2026` | `R8;2147483647;23:00;31 12 2026` |
| Time 23:58 | `R9;0;23:58;1 1 2024` | `R9;0;23:58;1 1 2024` |

### 610. Stock item details

Store the stock item in a typed record.

- **Input** One record containing item name, integer unit price, integer stock.
- **Output** Print the record in the same field order.
- **Constraints** Name up to 20 characters. Both numbers are in [0, 2147483647].

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Free item** | `Tea;0;4` | `Tea;0;4` |
| **No stock** | `Hot Tea;20;0` | `Hot Tea;20;0` |
| **Highest price** | `Rice;2147483647;200` | `Rice;2147483647;200` |
| Stock 9 | `R1;0;9` | `R1;0;9` |
| Stock 8 | `R2;1;8` | `R2;1;8` |
| Stock 7 | `R3;2;7` | `R3;2;7` |
| Stock 6 | `R4;3;6` | `R4;3;6` |
| Stock 5 | `R5;4;5` | `R5;4;5` |
| Stock 4 | `R6;5;4` | `R6;5;4` |
| Stock 3 | `R7;6;3` | `R7;6;3` |
| Stock 2 | `R8;7;2` | `R8;7;2` |
| Stock 1 | `R9;8;1` | `R9;8;1` |

### 611. Flight details

Store the flight in a typed record.

- **Input** One record containing flight ID, date, time, origin, destination.
- **Output** Print the record in the same field order.
- **Constraints** ID up to 5 characters, locations up to 20 each. Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Midnight** | `A;1 1 2024;00:00;Hue;Hanoi` | `A;1 1 2024;00:00;Hue;Hanoi` |
| **Leap date** | `VN123;29 2 2024;09:15;Ha Noi;Da Nang` | `VN123;29 2 2024;09:15;Ha Noi;Da Nang` |
| **Last minute** | `Q9;31 12 2026;23:59;Da Lat;Hue` | `Q9;31 12 2026;23:59;Da Lat;Hue` |
| Departure 00:01 | `R1;29 2 2024;00:01;Ha Noi;Da Nang` | `R1;29 2 2024;00:01;Ha Noi;Da Nang` |
| Departure 01:00 | `R2;31 12 2026;01:00;Da Lat;Hue` | `R2;31 12 2026;01:00;Da Lat;Hue` |
| Departure 09:59 | `R3;1 1 2024;09:59;Hue;Hanoi` | `R3;1 1 2024;09:59;Hue;Hanoi` |
| Departure 10:00 | `R4;29 2 2024;10:00;Ha Noi;Da Nang` | `R4;29 2 2024;10:00;Ha Noi;Da Nang` |
| Departure 11:59 | `R5;31 12 2026;11:59;Da Lat;Hue` | `R5;31 12 2026;11:59;Da Lat;Hue` |
| Departure 12:00 | `R6;1 1 2024;12:00;Hue;Hanoi` | `R6;1 1 2024;12:00;Hue;Hanoi` |
| Departure 12:01 | `R7;29 2 2024;12:01;Ha Noi;Da Nang` | `R7;29 2 2024;12:01;Ha Noi;Da Nang` |
| Departure 23:00 | `R8;31 12 2026;23:00;Da Lat;Hue` | `R8;31 12 2026;23:00;Da Lat;Hue` |
| Departure 23:58 | `R9;1 1 2024;23:58;Hue;Hanoi` | `R9;1 1 2024;23:58;Hue;Hanoi` |

### 612. Player details

Store the player in a typed record.

- **Input** One record containing player ID, name, date of birth.
- **Output** Print the record in the same field order.
- **Constraints** ID up to 10 characters, name up to 30. Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Short ID** | `A;An;1 1 2001` | `A;An;1 1 2001` |
| **Leap birthday** | `P10;Minh Anh;29 2 2000` | `P10;Minh Anh;29 2 2000` |
| **Longest ID** | `ABCDE12345;Nam;31 12 1999` | `ABCDE12345;Nam;31 12 1999` |
| Birth date 1 1 1999 | `R1;Minh Anh;1 1 1999` | `R1;Minh Anh;1 1 1999` |
| Birth date 1 3 2000 | `R2;Nam;1 3 2000` | `R2;Nam;1 3 2000` |
| Birth date 29 2 2004 | `R3;An;29 2 2004` | `R3;An;29 2 2004` |
| Birth date 30 4 2005 | `R4;Minh Anh;30 4 2005` | `R4;Minh Anh;30 4 2005` |
| Birth date 31 8 2006 | `R5;Nam;31 8 2006` | `R5;Nam;31 8 2006` |
| Birth date 28 2 2007 | `R6;An;28 2 2007` | `R6;An;28 2 2007` |
| Birth date 29 2 2008 | `R7;Minh Anh;29 2 2008` | `R7;Minh Anh;29 2 2008` |
| Birth date 1 1 2009 | `R8;Nam;1 1 2009` | `R8;Nam;1 1 2009` |
| Birth date 31 12 2010 | `R9;An;31 12 2010` | `R9;An;31 12 2010` |

### 613. Team roster

Read a team record and its roster.

- **Input** Team ID, name and count n on line 1. Then n player records, each with ID, name and birth date.
- **Output** Print the header followed by the records in order.
- **Constraints** Team ID up to 5 characters, team name up to 30, 0 ≤ n ≤ 30. ID up to 10 characters, name up to 30. Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty team** | `T;City;0` | `T;City;0` |
| **One player** | `Q1;United;1`<br>`P1;Linh;29 2 2004` | `Q1;United;1`<br>`P1;Linh;29 2 2004` |
| **Two players** | `A1234;Blue Sky;2`<br>`A;An;1 1 1999`<br>`B;Bao;3 2 2002` | `A1234;Blue Sky;2`<br>`A;An;1 1 1999`<br>`B;Bao;3 2 2002` |
| Birth date 1 1 1999 | `T0;City;1`<br>`R1;Minh Anh;1 1 1999` | `T0;City;1`<br>`R1;Minh Anh;1 1 1999` |
| Birth date 1 3 2000 | `T1;City;2`<br>`R2;Nam;1 3 2000`<br>`R3;An;29 2 2004` | `T1;City;2`<br>`R2;Nam;1 3 2000`<br>`R3;An;29 2 2004` |
| Birth date 29 2 2004 | `T2;City;1`<br>`R3;An;29 2 2004` | `T2;City;1`<br>`R3;An;29 2 2004` |
| Birth date 30 4 2005 | `T3;City;2`<br>`R4;Minh Anh;30 4 2005`<br>`R5;Nam;31 8 2006` | `T3;City;2`<br>`R4;Minh Anh;30 4 2005`<br>`R5;Nam;31 8 2006` |
| Birth date 31 8 2006 | `T4;City;1`<br>`R5;Nam;31 8 2006` | `T4;City;1`<br>`R5;Nam;31 8 2006` |
| Birth date 28 2 2007 | `T5;City;2`<br>`R6;An;28 2 2007`<br>`R7;Minh Anh;29 2 2008` | `T5;City;2`<br>`R6;An;28 2 2007`<br>`R7;Minh Anh;29 2 2008` |
| Birth date 29 2 2008 | `T6;City;1`<br>`R7;Minh Anh;29 2 2008` | `T6;City;1`<br>`R7;Minh Anh;29 2 2008` |
| Birth date 1 1 2009 | `T7;City;2`<br>`R8;Nam;1 1 2009`<br>`R9;An;31 12 2010` | `T7;City;2`<br>`R8;Nam;1 1 2009`<br>`R9;An;31 12 2010` |

### 614. Employee details

Store the employee in a typed record.

- **Input** One record containing employee ID, name, decimal salary.
- **Output** Print the record in the same field order.
- **Constraints** ID up to 5 characters, name up to 30, salary in [0, 10⁹].

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero salary** | `A;An;0` | `A;An;0` |
| **Decimal salary** | `E07;Minh An;1234.5` | `E07;Minh An;1234.5` |
| **Upper limit** | `A1234;Bao;1000000000` | `A1234;Bao;1000000000` |
| Salary 99.99 | `R1;Minh An;99.99` | `R1;Minh An;99.99` |
| Salary 199.99 | `R2;Bao;199.99` | `R2;Bao;199.99` |
| Salary 299.99 | `R3;An;299.99` | `R3;An;299.99` |
| Salary 399.99 | `R4;Minh An;399.99` | `R4;Minh An;399.99` |
| Salary 499.99 | `R5;Bao;499.99` | `R5;Bao;499.99` |
| Salary 599.99 | `R6;An;599.99` | `R6;An;599.99` |
| Salary 699.99 | `R7;Minh An;699.99` | `R7;Minh An;699.99` |
| Salary 799.99 | `R8;Bao;799.99` | `R8;Bao;799.99` |
| Salary 899.99 | `R9;An;899.99` | `R9;An;899.99` |

### 615. Applicant details

Read the applicant details and compute the total mark.

- **Input** One record containing ID, name, decimal math, physics and chemistry marks.
- **Output** Print the record in the same field order. Append the sum of the marks.
- **Constraints** ID up to 5 characters, name up to 30, each mark in [0, 10].

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All zero** | `A;An;0;0;0` | `A;An;0;0;0;0` |
| **Fractional mark** | `T1;Mai Anh;7.5;8;9` | `T1;Mai Anh;7.5;8;9;24.5` |
| **All marks are at the upper limit** | `X1234;Giang;10;10;10` | `X1234;Giang;10;10;10;30` |
| Math mark 1 | `R1;Mai Anh;1;0;9` | `R1;Mai Anh;1;0;9;10` |
| Math mark 2 | `R2;Giang;2;1;8` | `R2;Giang;2;1;8;11` |
| Math mark 3 | `R3;An;3;2;7` | `R3;An;3;2;7;12` |
| Math mark 4 | `R4;Mai Anh;4;3;6` | `R4;Mai Anh;4;3;6;13` |
| Math mark 5 | `R5;Giang;5;4;5` | `R5;Giang;5;4;5;14` |
| Math mark 6 | `R6;An;6;5;4` | `R6;An;6;5;4;15` |
| Math mark 7 | `R7;Mai Anh;7;6;3` | `R7;Mai Anh;7;6;3;16` |
| Math mark 8 | `R8;Giang;8;7;2` | `R8;Giang;8;7;2;17` |
| Math mark 9 | `R9;An;9;8;1` | `R9;An;9;8;1;18` |

### 616. Thesis details

Store the thesis in a typed record.

- **Input** One record containing ID, title, student, supervisor, integer year.
- **Output** Print the record in the same field order.
- **Constraints** ID up to 10 characters, title up to 100, each name up to 30. Year 1 to 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **First year** | `A;AI;An;Le;1` | `A;AI;An;Le;1` |
| **Multiple words** | `LV012;River Travel;Mai Anh;Bao Le;2026` | `LV012;River Travel;Mai Anh;Bao Le;2026` |
| **Last year** | `ABCDEFGHIJ;Math;Nam;Long;9999` | `ABCDEFGHIJ;Math;Nam;Long;9999` |
| Year 2011 | `R1;River Travel;Mai Anh;Bao Le;2011` | `R1;River Travel;Mai Anh;Bao Le;2011` |
| Year 2012 | `R2;Math;Nam;Long;2012` | `R2;Math;Nam;Long;2012` |
| Year 2013 | `R3;AI;An;Le;2013` | `R3;AI;An;Le;2013` |
| Year 2014 | `R4;River Travel;Mai Anh;Bao Le;2014` | `R4;River Travel;Mai Anh;Bao Le;2014` |
| Year 2015 | `R5;Math;Nam;Long;2015` | `R5;Math;Nam;Long;2015` |
| Year 2016 | `R6;AI;An;Le;2016` | `R6;AI;An;Le;2016` |
| Year 2017 | `R7;River Travel;Mai Anh;Bao Le;2017` | `R7;River Travel;Mai Anh;Bao Le;2017` |
| Year 2018 | `R8;Math;Nam;Long;2018` | `R8;Math;Nam;Long;2018` |
| Year 2019 | `R9;AI;An;Le;2019` | `R9;AI;An;Le;2019` |

### 617. Student details

Read the student details and compute the average mark.

- **Input** One record containing name, integer marks for math and literature.
- **Output** Print the record in the same field order. Append the arithmetic mean of the marks.
- **Constraints** Name up to 30 characters, both marks in [0, 10].

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All zero** | `An;0;0` | `An;0;0;0` |
| **Half mark** | `Le Mai;8;9` | `Le Mai;8;9;8.5` |
| **All marks are at the upper limit** | `Hoa;10;10` | `Hoa;10;10;10` |
| Math mark 1 | `Bo;1;0` | `Bo;1;0;0.5` |
| Math mark 2 | `Cy;2;1` | `Cy;2;1;1.5` |
| Math mark 3 | `DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2` | `DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5` |
| Math mark 4 | `E;4;3` | `E;4;3;3.5` |
| Math mark 5 | `Fin;5;4` | `Fin;5;4;4.5` |
| Math mark 6 | `G;6;5` | `G;6;5;5.5` |
| Math mark 7 | `Ho;7;6` | `Ho;7;6;6.5` |
| Math mark 8 | `Ina;8;7` | `Ina;8;7;7.5` |
| Math mark 9 | `J;9;8` | `J;9;8;8.5` |

### 618. Class roster

Read a class record and its roster.

- **Input** Class name and count n on line 1. Then n records with name and two integer marks for math and literature.
- **Output** Print the header followed by the records in order. Append each student’s mean to their record.
- **Constraints** Class name up to 30 characters, 0 ≤ n ≤ 50. Name up to 30 characters, both marks in [0, 10].

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty class** | `A;0` | `A;0` |
| **The class has one student** | `Grade 1;1`<br>`Mai;7;8` | `Grade 1;1`<br>`Mai;7;8;7.5` |
| **Two student records in input order** | `K12;2`<br>`An;0;0`<br>`Bao;10;10` | `K12;2`<br>`An;0;0;0`<br>`Bao;10;10;10` |
| Math mark 1 | `Group 0;1`<br>`Bo;1;0` | `Group 0;1`<br>`Bo;1;0;0.5` |
| Math mark 2 | `Group 1;2`<br>`Cy;2;1`<br>`DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2` | `Group 1;2`<br>`Cy;2;1;1.5`<br>`DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5` |
| Math mark 3 | `Group 2;1`<br>`DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2` | `Group 2;1`<br>`DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5` |
| Math mark 4 | `Group 3;2`<br>`E;4;3`<br>`Fin;5;4` | `Group 3;2`<br>`E;4;3;3.5`<br>`Fin;5;4;4.5` |
| Math mark 5 | `Group 4;1`<br>`Fin;5;4` | `Group 4;1`<br>`Fin;5;4;4.5` |
| Math mark 6 | `Group 5;2`<br>`G;6;5`<br>`Ho;7;6` | `Group 5;2`<br>`G;6;5;5.5`<br>`Ho;7;6;6.5` |
| Math mark 7 | `Group 6;1`<br>`Ho;7;6` | `Group 6;1`<br>`Ho;7;6;6.5` |
| Math mark 8 | `Group 7;2`<br>`Ina;8;7`<br>`J;9;8` | `Group 7;2`<br>`Ina;8;7;7.5`<br>`J;9;8;8.5` |

### 619. Savings account details

Store the savings account in a typed record.

- **Input** One record containing ID, savings type, customer, integer identity number, opening date, decimal deposit.
- **Output** Print the record in the same field order.
- **Constraints** Lengths up to 5, 10 and 30 characters respectively. Identity 1 to 2147483647, deposit in [0, 10¹²]. Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero deposit** | `A;Flex;An;1;1 1 2024;0` | `A;Flex;An;1;1 1 2024;0` |
| **Leap date** | `ST123;Fixed;Mai Anh;1234;29 2 2024;22.5` | `ST123;Fixed;Mai Anh;1234;29 2 2024;22.5` |
| **Maximum deposit** | `Z;Long;Binh;2147483647;31 12 2026;1000000000000` | `Z;Long;Binh;2147483647;31 12 2026;1000000000000` |
| Deposit 100.25 | `R1;Fixed;Mai Anh;1234;29 2 2024;100.25` | `R1;Fixed;Mai Anh;1234;29 2 2024;100.25` |
| Deposit 200.5 | `R2;Long;Binh;2147483647;31 12 2026;200.5` | `R2;Long;Binh;2147483647;31 12 2026;200.5` |
| Deposit 300.75 | `R3;Flex;An;1;1 1 2024;300.75` | `R3;Flex;An;1;1 1 2024;300.75` |
| Deposit 401.0 | `R4;Fixed;Mai Anh;1234;29 2 2024;401.0` | `R4;Fixed;Mai Anh;1234;29 2 2024;401` |
| Deposit 501.25 | `R5;Long;Binh;2147483647;31 12 2026;501.25` | `R5;Long;Binh;2147483647;31 12 2026;501.25` |
| Deposit 601.5 | `R6;Flex;An;1;1 1 2024;601.5` | `R6;Flex;An;1;1 1 2024;601.5` |
| Deposit 701.75 | `R7;Fixed;Mai Anh;1234;29 2 2024;701.75` | `R7;Fixed;Mai Anh;1234;29 2 2024;701.75` |
| Deposit 802.0 | `R8;Long;Binh;2147483647;31 12 2026;802.0` | `R8;Long;Binh;2147483647;31 12 2026;802` |
| Deposit 902.25 | `R9;Flex;An;1;1 1 2024;902.25` | `R9;Flex;An;1;1 1 2024;902.25` |

### 620. Agency details

Store the agency in a typed record.

- **Input** One record containing ID, name, integer phone number, start date, address, email.
- **Output** Print the record in the same field order.
- **Constraints** ID up to 5 characters, name up to 30, address and email up to 50 each. Phone 1 to 2147483647. Valid Gregorian dates, years 1 through 9999.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Smallest phone** | `A;An;1;1 1 2001;Hue;a@x.co` | `A;An;1;1 1 2001;Hue;a@x.co` |
| **Leap date** | `DL2;Sun Tours;123456;29 2 2024;Ha Noi;a+b@x.vn` | `DL2;Sun Tours;123456;29 2 2024;Ha Noi;a+b@x.vn` |
| **Maximum phone** | `Q1234;Bay;2147483647;31 12 2026;Da Lat;y@x.vn` | `Q1234;Bay;2147483647;31 12 2026;Da Lat;y@x.vn` |
| Phone 123456 | `R1;Sun Tours;123456;29 2 2024;Ha Noi;a+b@x.vn` | `R1;Sun Tours;123456;29 2 2024;Ha Noi;a+b@x.vn` |
| Phone 246912 | `R2;Bay;246912;31 12 2026;Da Lat;y@x.vn` | `R2;Bay;246912;31 12 2026;Da Lat;y@x.vn` |
| Phone 370368 | `R3;An;370368;1 1 2001;Hue;a@x.co` | `R3;An;370368;1 1 2001;Hue;a@x.co` |
| Phone 493824 | `R4;Sun Tours;493824;29 2 2024;Ha Noi;a+b@x.vn` | `R4;Sun Tours;493824;29 2 2024;Ha Noi;a+b@x.vn` |
| Phone 617280 | `R5;Bay;617280;31 12 2026;Da Lat;y@x.vn` | `R5;Bay;617280;31 12 2026;Da Lat;y@x.vn` |
| Phone 740736 | `R6;An;740736;1 1 2001;Hue;a@x.co` | `R6;An;740736;1 1 2001;Hue;a@x.co` |
| Phone 864192 | `R7;Sun Tours;864192;29 2 2024;Ha Noi;a+b@x.vn` | `R7;Sun Tours;864192;29 2 2024;Ha Noi;a+b@x.vn` |
| Phone 987648 | `R8;Bay;987648;31 12 2026;Da Lat;y@x.vn` | `R8;Bay;987648;31 12 2026;Da Lat;y@x.vn` |
| Phone 1111104 | `R9;An;1111104;1 1 2001;Hue;a@x.co` | `R9;An;1111104;1 1 2001;Hue;a@x.co` |

## Unit 10. Recursion, trees and search

[Contents](#contents) · [Conventions](#conventions)

**Recursion.** Each task in this unit calls for a recursive implementation unless it asks for a data structure. Array and matrix formats follow Units 05 and 06. Exercises 760–764 retain the repeated questions in the index.

Jump to exercises [702](#702-first-integers) · [722](#722-sum-all-entries) · [742](#742-even-powers) · [762](#762-recursive-odd-digits-only).

### 702. First integers

Use recursion to find the sum of the first n positive integers.

```math
S_n = \sum_{k=1}^{n}k
```

- **Input** One integer n.
- **Output** Print the sum as an exact integer.
- **Constraints** 1 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `3` |
| **The last index is 10 (even)** | `10` | `55` |
| The last index is 3 (odd) | `3` | `6` |
| The last index is 4 (even) | `4` | `10` |
| The last index is 5 (odd) | `5` | `15` |
| The last index is 7 (odd) | `7` | `28` |
| The last index is 12 (even) | `12` | `78` |
| The total has 3 decimal digits | `20` | `210` |
| The total has 3 decimal digits | `31` | `496` |
| The total has 4 decimal digits | `50` | `1275` |
| Largest allowed index | `400` | `80200` |

### 703. Recursive factorial

Compute n! recursively, including 0! = 1.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 0 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0` | `1` |
| **One** | `1` | `1` |
| **Large result** | `20` | `2432902008176640000` |
| 2! has 1 decimal digit | `2` | `2` |
| 3! has 1 decimal digit | `3` | `6` |
| 4! has 2 decimal digits | `4` | `24` |
| The last factor is 5 | `5` | `120` |
| 7! has 4 decimal digits | `7` | `5040` |
| 10! has 7 decimal digits | `10` | `3628800` |
| 12! has 9 decimal digits | `12` | `479001600` |
| 31! has 34 decimal digits | `31` | `8222838654177922817725562880000000` |
| 50! has 65 decimal digits | `50` | `30414093201713378043612608166064768844377641568960512000000000000` |
| 400! has 869 decimal digits | `400` | [Full output](#output-703-sample-13) |

#### Output 703 sample 13

<details>
<summary>Show 869 characters</summary>

```text
64034522846623895262347970319503005850702583026002959458684445942802397169186831436278478647463264676294350575035856810848298162883517435228961988646802997937341654150838162426461942352307046244325015114448670890662773914918117331955996440709549671345290477020322434911210797593280795101545372667251627877890009349763765710326350331533965349868386831339352024373788157786791506311858702618270169819740062983025308591298346162272304558339520759611505302236086810433297255194852674432232438669948422404232599805551610635942376961399231917134063858996537970147827206606320217379472010321356624613809077942304597360699567595836096158715129913822286578579549361617654480453222007825818400848436415591229454275384803558374518022675900061399560145595206127211192918105032491008000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
```

</details>

### 704. Sum even entries

Use recursion to sum even entries.

- **Input** One integer array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `1`<br>`3` | `0` |
| **Only even values occur** | `3`<br>`-2 0 4` | `2` |
| **Mixed parity** | `5`<br>`9 8 7 6 4` | `18` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-12` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2` |
| Decreasing | `4`<br>`9 8 7 6` | `14` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `4` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `40` |

### 705. Count positive entries

Use recursion to count positive entries.

- **Input** One decimal array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 400, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `0` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `3` |
| Both value limits occur | `2`<br>`-10000 10000` | `1` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `2` |

### 706. Recursive cube root

Use recursion to find the real cube root of x.

```math
y=\sqrt[3]{x}
```

- **Input** One decimal x.
- **Output** Print the value.
- **Constraints** −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Negative** | `-8` | `-2` |
| **Zero** | `0` | `0` |
| **Fraction** | `0.12` | `0.493242` |
| Minimum | `-1000000` | `-100` |
| Negative cube | `-27` | `-3` |
| The input is −1 | `-1` | `-1` |
| Just below zero | `-0.01` | `-0.215443` |
| Just above zero | `0.01` | `0.215443` |
| Unit | `1` | `1` |
| At five | `5` | `1.709976` |
| Above five | `5.01` | `1.711115` |
| Positive cube | `8` | `2` |
| Maximum | `1000000` | `100` |

### 707. Fibonacci number

Use recursion to find the Fibonacci number Fₙ.

```math
F_0=0,\quad F_1=1,\quad F_n=F_{n-1}+F_{n-2}\quad(n\ge 2)
```

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 0 ≤ n ≤ 300.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Index zero** | `0` | `0` |
| **Index one** | `1` | `1` |
| **Later term** | `30` | `832040` |
| Index 2 | `2` | `1` |
| Index 3 | `3` | `2` |
| Index 4 | `4` | `3` |
| Index 5 | `5` | `5` |
| Index 6 | `6` | `8` |
| Index 7 | `7` | `13` |
| Index 8 | `8` | `21` |
| Index 9 | `9` | `34` |
| Index 10 | `10` | `55` |
| Largest allowed index | `300` | `222232244629420445529739893461909967206666939096499764990979600` |

### 708. Doubly linked integers

Build a doubly linked list and traverse it in both directions.

- **Input** An integer array, possibly empty.
- **Output** Print the forward and backward traversals on separate lines. Use `EMPTY` per empty line.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty** | `0` | `EMPTY`<br>`EMPTY` |
| **Only one entry is present** | `1`<br>`1` | `1`<br>`1` |
| **Several nodes** | `3`<br>`4 0 -1` | `4 0 -1`<br>`-1 0 4` |
| One negative entry | `1`<br>`-1` | `-1`<br>`-1` |
| Two zero values | `2`<br>`0 0` | `0 0`<br>`0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0`<br>`0 -1 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6`<br>`-6 -2 -4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5`<br>`5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3`<br>`3 2 1 0` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6`<br>`6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5`<br>`5 0 2 -3 2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000`<br>`1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28`<br>`28 6 4 2 1` |

### 709. Integer binary tree

Build the binary tree described in preorder. Print its inorder traversal.

- **Input** One line of space-separated integer node values. A dot represents an empty subtree.
- **Output** Print the inorder values, or `EMPTY`.
- **Constraints** A complete encoding of one tree with 0 to 400 nodes. Each node value v satisfies −10⁶ ≤ v ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty** | `.` | `EMPTY` |
| **Leaf** | `5 . .` | `5` |
| **Asymmetric** | `4 2 . 3 . . 7 . .` | `2 3 4 7` |
| Zero leaf | `0 . .` | `0` |
| Negative leaf | `-5 . .` | `-5` |
| Left child | `1 2 . . .` | `2 1` |
| Right child | `1 . 2 . .` | `1 2` |
| Two children | `2 1 . . 3 . .` | `1 2 3` |
| Equal values | `1 1 . . 1 . .` | `1 1 1` |
| Right chain | `0 . -1 . 2 . .` | `0 -1 2` |
| Left chain | `4 2 1 . . . .` | `1 2 4` |
| Inner left branch | `8 3 . 5 . . 10 . .` | `3 5 8 10` |
| Inner right branch | `6 2 . . 9 7 . . .` | `2 6 7 9` |

### 710. Factorial denominators

Use recursion to find the sum of powers of x divided by the corresponding factorials.

```math
S_n(x) = \sum_{k=1}^{n}\frac{x^k}{k!}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `-0.666667` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `1.708333` |
| Two terms with indices 1 and 2 | `2 2` | `4` |
| Base 3 with 3 terms in the sum | `3 3` | `12` |
| Two terms with indices 1 and 2 | `5 2` | `17.5` |
| Base 2 with 5 terms in the sum | `2 5` | `6.266667` |
| Base 3 with 6 terms in the sum | `3 6` | `18.4125` |
| Largest index with x = 1 | `1 60` | `1.718282` |
| Negative base with odd last index 3 | `-1 3` | `-0.666667` |
| Negative base with even last index 4 | `-1 4` | `-0.625` |
| Negative base with odd last index 3 | `-5 3` | `-13.333333` |
| Negative base with even last index 2 | `-2 2` | `0` |
| Largest index with x = 5 | `5 60` | `147.413159` |
| Largest index with x = −5 | `-5 60` | `-0.993262` |

### 711. Leaves in a fraction tree

Insert fractions into a binary search tree in input order. Ignore equal values and count the leaves recursively.

- **Input** Count n on line 1, followed by n pairs p, q for p/q, one pair per line.
- **Output** Print the count.
- **Constraints** 0 ≤ n ≤ 400. −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty** | `0` | `0` |
| **Equivalent** | `2`<br>`1 2`<br>`2 4` | `1` |
| **Two leaves** | `3`<br>`1 2`<br>`0 1`<br>`3 4` | `2` |
| One pair | `1`<br>`1 2` | `1` |
| Negative first | `1`<br>`-1 3` | `1` |
| Zero then negative | `2`<br>`0 1`<br>`-2 3` | `1` |
| Shared first field | `3`<br>`1 3`<br>`1 2`<br>`1 1` | `1` |
| Decreasing second field | `3`<br>`1 1`<br>`1 2`<br>`1 3` | `1` |
| Different denominators | `3`<br>`1 2`<br>`2 3`<br>`1 3` | `2` |
| Three leading zeros | `3`<br>`0 1`<br>`0 2`<br>`0 3` | `1` |
| Negative second field | `3`<br>`1 -2`<br>`2 3`<br>`3 5` | `1` |
| Four entries | `4`<br>`2 4`<br>`3 5`<br>`5 8`<br>`6 9` | `1` |

### 712. Coupled sequences

Find Xₙ and Yₙ for the two sequences, starting at X₀ = 1 and Y₀ = 0.

```math
X_k=X_{k-1}+Y_{k-1},\qquad Y_k=3X_{k-1}+2Y_{k-1}\quad(k\ge 1)
```

- **Input** One integer n.
- **Output** Print Xₙ and Yₙ.
- **Constraints** 0 ≤ n ≤ 300.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Initial pair** | `0` | `1 0` |
| **First step** | `1` | `1 3` |
| **Later pair** | `5` | `142 327` |
| Index 2 | `2` | `4 9` |
| Index 3 | `3` | `13 30` |
| Index 4 | `4` | `43 99` |
| Index 6 | `6` | `469 1080` |
| Index 7 | `7` | `1549 3567` |
| Index 8 | `8` | `5116 11781` |
| Index 9 | `9` | `16897 38910` |
| Index 10 | `10` | `55807 128511` |
| Largest allowed index | `300` | `166578783824106933653809647581036664368074521556974771102352947490631302895917709100610612562036870004505209546701025607868843335311023205960372900885459001 383593565153177918090425188633888448417121268362655203760885605403398595226474599446378909683420514353747602663681994516070004324944605334235170028246246000` |

### 713. Squared weights

Find Xₙ for the sequence starting at X₀ = 1.

```math
X_k=\sum_{i=0}^{k-1}(k-i)^2X_i \quad(k\ge 1)
```

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 0 ≤ n ≤ 200.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Initial term** | `0` | `1` |
| **First step** | `1` | `1` |
| **Later term** | `4` | `63` |
| Index 2 | `2` | `5` |
| Index 3 | `3` | `18` |
| Index 5 | `5` | `221` |
| Index 6 | `6` | `776` |
| Index 7 | `7` | `2725` |
| Index 8 | `8` | `9569` |
| Index 9 | `9` | `33602` |
| Index 10 | `10` | `117995` |
| Largest allowed index | `200` | `5206899400382174928379250155985664375455412719298890905213695916195223094244961413578080218792939741266286049` |

### 714. Tower of Hanoi

Move all n disks from peg 1 to peg 3 using peg 2. Move one top disk at a time and never place a larger disk above a smaller one.

- **Input** One integer n.
- **Output** Print a shortest move list, one source and destination peg per line.
- **Constraints** 1 ≤ n ≤ 15.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One disk moves directly to its destination** | `1` | `1 3` |
| **The smaller disk must finish on top** | `2` | `1 2`<br>`1 3`<br>`2 3` |
| **All three disks finish on peg 3** | `3` | `1 3`<br>`1 2`<br>`3 2`<br>`1 3`<br>`2 1`<br>`2 3`<br>`1 3` |
| 4 disks with 15 moves in a shortest list | `4` | `1 2`<br>`1 3`<br>`2 3`<br>`1 2`<br>`3 1`<br>`3 2`<br>`1 2`<br>`1 3`<br>`2 3`<br>`2 1`<br>`3 1`<br>`2 3`<br>`1 2`<br>`1 3`<br>`2 3` |
| 5 disks with 31 moves in a shortest list | `5` | [Full output](#output-714-sample-5) |
| 6 disks with 63 moves in a shortest list | `6` | [Full output](#output-714-sample-6) |
| 7 disks with 127 moves in a shortest list | `7` | [Full output](#output-714-sample-7) |
| 8 disks with 255 moves in a shortest list | `8` | [Full output](#output-714-sample-8) |
| 9 disks with 511 moves in a shortest list | `9` | [Full output](#output-714-sample-9) |
| 10 disks with 1023 moves in a shortest list | `10` | [Full output](#output-714-sample-10) |

#### Output 714 sample 5

<details>
<summary>Show 31 lines</summary>

```text
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
```

</details>

#### Output 714 sample 6

<details>
<summary>Show 63 lines</summary>

```text
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
```

</details>

#### Output 714 sample 7

<details>
<summary>Show 127 lines</summary>

```text
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
```

</details>

#### Output 714 sample 8

<details>
<summary>Show 255 lines</summary>

```text
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
```

</details>

#### Output 714 sample 9

<details>
<summary>Show 511 lines</summary>

```text
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
3 2
1 3
1 2
3 2
3 1
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
1 2
3 2
3 1
2 1
3 2
1 3
1 2
3 2
1 3
2 1
2 3
1 3
2 1
3 2
3 1
2 1
2 3
1 3
1 2
3 2
1 3
2 1
2 3
1 3
```

</details>

#### Output 714 sample 10

<details>
<summary>Show 1023 lines</summary>

```text
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
3 1
2 3
2 1
3 1
3 2
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
2 1
3 1
3 2
1 2
3 1
2 3
2 1
3 1
2 3
1 2
1 3
2 3
1 2
3 1
3 2
1 2
1 3
2 3
2 1
3 1
2 3
1 2
1 3
2 3
```

</details>

### 715. All permutations

List every permutation of the supplied values. If only n is given, the values are 1 through n.

- **Input** Line 1 gives n. An optional second line gives n distinct integers.
- **Output** Print one permutation per line in lexicographic order.
- **Constraints** 1 ≤ n ≤ 8. Optional entries are integers between −100 and 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One item · 1 distinct permutation** | `1` | `1` |
| **Two items · 2 distinct permutations** | `2` | `1 2`<br>`2 1` |
| **Three items · 6 distinct permutations** | `3` | `1 2 3`<br>`1 3 2`<br>`2 1 3`<br>`2 3 1`<br>`3 1 2`<br>`3 2 1` |
| Four values · 24 distinct permutations | `4` | [Full output](#output-715-sample-4) |
| Five values · 120 distinct permutations | `5` | [Full output](#output-715-sample-5) |
| Negative singleton · 1 distinct permutation | `1`<br>`-1` | `-1` |
| Includes zero · 2 distinct permutations | `2`<br>`0 1` | `0 1`<br>`1 0` |
| Negative and positive · 2 distinct permutations | `2`<br>`3 -3` | `-3 3`<br>`3 -3` |
| Unordered input · 6 distinct permutations | `3`<br>`3 2 1` | `1 2 3`<br>`1 3 2`<br>`2 1 3`<br>`2 3 1`<br>`3 1 2`<br>`3 2 1` |
| Symmetric triple · 6 distinct permutations | `3`<br>`-2 0 2` | `-2 0 2`<br>`-2 2 0`<br>`0 -2 2`<br>`0 2 -2`<br>`2 -2 0`<br>`2 0 -2` |
| Zero-based triple · 6 distinct permutations | `3`<br>`0 1 2` | `0 1 2`<br>`0 2 1`<br>`1 0 2`<br>`1 2 0`<br>`2 0 1`<br>`2 1 0` |

#### Output 715 sample 4

<details>
<summary>Show 24 lines</summary>

```text
1 2 3 4
1 2 4 3
1 3 2 4
1 3 4 2
1 4 2 3
1 4 3 2
2 1 3 4
2 1 4 3
2 3 1 4
2 3 4 1
2 4 1 3
2 4 3 1
3 1 2 4
3 1 4 2
3 2 1 4
3 2 4 1
3 4 1 2
3 4 2 1
4 1 2 3
4 1 3 2
4 2 1 3
4 2 3 1
4 3 1 2
4 3 2 1
```

</details>

#### Output 715 sample 5

<details>
<summary>Show 120 lines</summary>

```text
1 2 3 4 5
1 2 3 5 4
1 2 4 3 5
1 2 4 5 3
1 2 5 3 4
1 2 5 4 3
1 3 2 4 5
1 3 2 5 4
1 3 4 2 5
1 3 4 5 2
1 3 5 2 4
1 3 5 4 2
1 4 2 3 5
1 4 2 5 3
1 4 3 2 5
1 4 3 5 2
1 4 5 2 3
1 4 5 3 2
1 5 2 3 4
1 5 2 4 3
1 5 3 2 4
1 5 3 4 2
1 5 4 2 3
1 5 4 3 2
2 1 3 4 5
2 1 3 5 4
2 1 4 3 5
2 1 4 5 3
2 1 5 3 4
2 1 5 4 3
2 3 1 4 5
2 3 1 5 4
2 3 4 1 5
2 3 4 5 1
2 3 5 1 4
2 3 5 4 1
2 4 1 3 5
2 4 1 5 3
2 4 3 1 5
2 4 3 5 1
2 4 5 1 3
2 4 5 3 1
2 5 1 3 4
2 5 1 4 3
2 5 3 1 4
2 5 3 4 1
2 5 4 1 3
2 5 4 3 1
3 1 2 4 5
3 1 2 5 4
3 1 4 2 5
3 1 4 5 2
3 1 5 2 4
3 1 5 4 2
3 2 1 4 5
3 2 1 5 4
3 2 4 1 5
3 2 4 5 1
3 2 5 1 4
3 2 5 4 1
3 4 1 2 5
3 4 1 5 2
3 4 2 1 5
3 4 2 5 1
3 4 5 1 2
3 4 5 2 1
3 5 1 2 4
3 5 1 4 2
3 5 2 1 4
3 5 2 4 1
3 5 4 1 2
3 5 4 2 1
4 1 2 3 5
4 1 2 5 3
4 1 3 2 5
4 1 3 5 2
4 1 5 2 3
4 1 5 3 2
4 2 1 3 5
4 2 1 5 3
4 2 3 1 5
4 2 3 5 1
4 2 5 1 3
4 2 5 3 1
4 3 1 2 5
4 3 1 5 2
4 3 2 1 5
4 3 2 5 1
4 3 5 1 2
4 3 5 2 1
4 5 1 2 3
4 5 1 3 2
4 5 2 1 3
4 5 2 3 1
4 5 3 1 2
4 5 3 2 1
5 1 2 3 4
5 1 2 4 3
5 1 3 2 4
5 1 3 4 2
5 1 4 2 3
5 1 4 3 2
5 2 1 3 4
5 2 1 4 3
5 2 3 1 4
5 2 3 4 1
5 2 4 1 3
5 2 4 3 1
5 3 1 2 4
5 3 1 4 2
5 3 2 1 4
5 3 2 4 1
5 3 4 1 2
5 3 4 2 1
5 4 1 2 3
5 4 1 3 2
5 4 2 1 3
5 4 2 3 1
5 4 3 1 2
5 4 3 2 1
```

</details>

### 716. Eight queens

Place eight mutually nonattacking queens on an 8 × 8 board. One queen must occupy row r, column c.

- **Input** One line gives column c and optionally row r. If r is omitted, use row 1.
- **Output** Print the lexicographically smallest list of column numbers in row order, or `NONE`.
- **Constraints** Both coordinates are integers with 1 ≤ c, r ≤ 8.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The queen in row 1 must be in column 1** | `1` | `1 5 8 6 3 7 2 4` |
| **The queen in row 1 must be in column 4** | `4` | `4 1 5 8 2 7 3 6` |
| **The queen in row 1 must be in column 8** | `8` | `8 2 4 1 7 5 3 6` |
| The queen in row 1 must be in column 2 | `2` | `2 4 6 8 3 1 7 5` |
| The queen in row 1 must be in column 3 | `3` | `3 1 7 5 8 2 4 6` |
| The queen in row 1 must be in column 5 | `5` | `5 1 4 6 8 2 7 3` |
| The queen in row 1 must be in column 6 | `6` | `6 1 5 2 8 3 7 4` |
| The queen in row 1 must be in column 7 | `7` | `7 1 3 8 6 4 2 5` |
| The queen in row 8 must be in column 1 | `1 8` | `3 5 2 8 6 4 7 1` |
| The queen in row 8 must be in column 8 | `8 8` | `4 7 5 2 6 1 3 8` |
| The queen in row 4 must be in column 4 | `4 4` | `2 5 7 4 1 8 6 3` |
| The queen in row 5 must be in column 5 | `5 5` | `3 6 2 7 5 1 8 4` |

### 717. Knight’s tour

Visit every cell of an 8 × 8 board once by legal knight moves, starting at (r, c). A move changes one coordinate by 1 and the other by 2 in absolute value.

- **Input** Integers r, c.
- **Output** Print any valid tour as eight rows of visit numbers from 1 to 64. Each example shows one possible output.
- **Constraints** 1 ≤ r, c ≤ 8.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Corner start · move 1 is at (1, 1)** | `1 1` | `1 16 31 40 3 18 21 56`<br>`30 39 2 17 42 55 4 19`<br>`15 32 41 46 53 20 57 22`<br>`38 29 48 43 58 45 54 5`<br>`33 14 37 52 47 60 23 62`<br>`28 49 34 59 44 63 6 9`<br>`13 36 51 26 11 8 61 24`<br>`50 27 12 35 64 25 10 7` |
| **Edge start · move 1 is at (1, 4)** | `1 4` | `34 19 16 1 32 49 14 63`<br>`17 2 33 50 15 62 31 48`<br>`20 35 18 43 54 47 64 13`<br>`3 40 51 46 61 42 53 30`<br>`36 21 44 41 52 55 12 59`<br>`7 4 39 56 45 60 29 26`<br>`22 37 6 9 24 27 58 11`<br>`5 8 23 38 57 10 25 28` |
| **Center start · move 1 is at (4, 4)** | `4 4` | `3 40 5 22 19 26 29 24`<br>`6 21 2 41 30 23 18 27`<br>`47 4 39 20 59 28 25 32`<br>`38 7 48 1 42 31 58 17`<br>`11 46 37 60 49 62 33 56`<br>`8 51 10 43 36 57 16 63`<br>`45 12 53 50 61 14 55 34`<br>`52 9 44 13 54 35 64 15` |
| Upper right start · move 1 is at (1, 8) | `1 8` | `50 21 18 3 40 31 16 1`<br>`19 4 49 42 17 2 39 30`<br>`22 51 20 57 46 41 32 15`<br>`5 48 45 52 43 58 29 38`<br>`54 23 56 47 62 37 14 33`<br>`9 6 53 44 59 34 63 28`<br>`24 55 8 11 26 61 36 13`<br>`7 10 25 60 35 12 27 64` |
| Lower left start · move 1 is at (8, 1) | `8 1` | `38 19 40 5 36 9 46 7`<br>`41 4 37 20 55 6 35 10`<br>`18 39 54 43 58 45 8 47`<br>`3 42 21 56 53 62 11 34`<br>`22 17 52 59 44 57 48 61`<br>`27 2 25 30 63 60 33 12`<br>`16 23 28 51 14 31 64 49`<br>`1 26 15 24 29 50 13 32` |
| Lower right start · move 1 is at (8, 8) | `8 8` | `7 46 9 36 5 40 19 38`<br>`10 35 6 55 20 37 4 41`<br>`47 8 45 58 43 54 39 18`<br>`34 11 62 53 56 21 42 3`<br>`61 48 57 44 59 52 17 22`<br>`12 33 60 63 30 25 2 27`<br>`49 64 31 14 51 28 23 16`<br>`32 13 50 29 24 15 26 1` |
| Left edge start · move 1 is at (4, 1) | `4 1` | `20 17 34 3 22 7 40 5`<br>`33 2 21 18 39 4 23 8`<br>`16 19 38 35 24 47 6 41`<br>`1 32 25 46 37 42 9 48`<br>`26 15 36 59 52 45 56 43`<br>`31 60 29 64 55 58 49 10`<br>`14 27 62 53 12 51 44 57`<br>`61 30 13 28 63 54 11 50` |
| Right edge start · move 1 is at (4, 8) | `4 8` | `5 40 7 22 3 34 17 20`<br>`8 23 4 39 18 21 2 33`<br>`41 6 47 24 35 38 19 16`<br>`46 9 42 37 48 25 32 1`<br>`43 50 45 56 59 36 15 26`<br>`10 53 58 49 64 29 60 31`<br>`51 44 55 12 57 62 27 14`<br>`54 11 52 63 28 13 30 61` |
| Lower edge start · move 1 is at (8, 4) | `8 4` | `5 42 23 36 7 52 25 34`<br>`22 37 6 57 24 35 8 53`<br>`43 4 41 38 51 58 33 26`<br>`40 21 56 45 60 27 54 9`<br>`3 44 39 50 55 32 59 28`<br>`20 49 18 31 46 61 10 13`<br>`17 2 47 62 15 12 29 64`<br>`48 19 16 1 30 63 14 11` |
| Other center start · move 1 is at (5, 5) | `5 5` | `9 6 11 40 23 4 21 42`<br>`12 39 8 5 44 41 24 3`<br>`7 10 45 48 51 22 43 20`<br>`38 13 52 57 46 49 2 25`<br>`53 58 47 50 1 60 19 32`<br>`14 37 62 59 56 31 26 29`<br>`63 54 35 16 61 28 33 18`<br>`36 15 64 55 34 17 30 27` |
| Interior start · move 1 is at (3, 3) | `3 3` | `23 2 19 34 41 38 17 36`<br>`20 33 22 51 18 35 44 39`<br>`3 24 1 42 59 40 37 16`<br>`32 21 50 29 52 43 58 45`<br>`25 4 31 60 49 62 15 56`<br>`10 7 28 53 30 57 46 63`<br>`5 26 9 12 61 48 55 14`<br>`8 11 6 27 54 13 64 47` |

### 718. Print the array in input order

Use recursion to print the array in input order.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 400, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `5 0 -2 5 1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 719. Print the array in reverse

Use recursion to print the array in reverse.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 400, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `1 5 -2 0 5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0 -1 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -2 -4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3 2 1 0` |
| Decreasing | `4`<br>`9 8 7 6` | `6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5 0 2 -3 2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `28 6 4 2 1` |

### 720. Count positive entries

Use recursion to count positive entries.

- **Input** One decimal array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 400, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `0` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `3` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `3` |
| Both value limits occur | `2`<br>`-10000 10000` | `1` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `2` |

### 721. Recursive distinct count

Count distinct values recursively.

- **Input** One integer array A.
- **Output** Print the count.
- **Constraints** 1 ≤ n ≤ 400, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One value** | `1`<br>`0` | `1` |
| **All positions hold the same value** | `3`<br>`3 3 3` | `1` |
| **Several distinct values share a count** | `5`<br>`5 1 1 5 2` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `3` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `3` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `4` |
| Decreasing | `4`<br>`9 8 7 6` | `4` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `4` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `2` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `5` |

### 722. Sum all entries

Use recursion to sum all entries.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-6` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `4` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-12` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `15` |
| Increasing from zero | `4`<br>`0 1 2 3` | `6` |
| Decreasing | `4`<br>`9 8 7 6` | `30` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `6` |
| Both value limits occur | `2`<br>`-10000 10000` | `0` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-2.75` |

### 723. Sum positive entries

Use recursion to sum positive entries.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `0` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `6` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `15` |
| Increasing from zero | `4`<br>`0 1 2 3` | `6` |
| Decreasing | `4`<br>`9 8 7 6` | `30` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `9` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `1` |

### 724. Multiply entries greater than their predecessor

Use recursion to multiply entries greater than their predecessor.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one entry is present** | `1`<br>`1` | `1` |
| **Constant** | `2`<br>`1 1` | `1` |
| **Positive and negative values occur together** | `4`<br>`-3 -2 1.5 3` | `-9` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `6` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `10` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0` |

### 725. Test whether all entries are negative

Use recursion to test whether all entries are negative.

- **Input** One decimal array A.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 400, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `1` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `0` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `1` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-10000 10000` | `0` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0` |

### 726. Find the largest value

Use recursion to find the largest value.

- **Input** One decimal array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `2.5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |

### 727. Recursive maximum position

Find the first maximum position recursively.

- **Input** One decimal array A.
- **Output** Print its position.
- **Constraints** 1 ≤ n ≤ 400, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One value** | `1`<br>`0` | `1` |
| **Tied maximum** | `3`<br>`-2 -1 -1` | `2` |
| **Final maximum** | `3`<br>`1 2 3` | `3` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `1` |
| Two zero values | `2`<br>`0 0` | `1` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `1` |
| Increasing from zero | `4`<br>`0 1 2 3` | `4` |
| Decreasing | `4`<br>`9 8 7 6` | `1` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-10000 10000` | `2` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `3` |

### 728. Recursive decimal sort

Sort the entries in ascending order recursively.

- **Input** One decimal array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 400, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-1.5 -3 -1.5` | `-3 -1.5 -1.5` |
| **Positive and negative values occur together** | `5`<br>`2.5 0 -2 2.5 1` | `-2 0 1 2.5 2.5` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 0 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -4 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `-3 0 2 2 5` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000 10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75 0 0.5 0.5` |

### 729. Recursive even sort

Sort only even entries in their original slots in ascending order recursively.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 400, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one entry is present** | `1`<br>`1` | `1` |
| **Repeated entries** | `4`<br>`3 3 2 2` | `3 3 2 2` |
| **Positive and negative values occur together** | `6`<br>`5 -4 3 0 -2 1` | `5 -4 3 -2 0 1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -4 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 6 7 8` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0 -3 2 2 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 730. First integers

Use recursion to find the sum of the first n positive integers.

```math
S_n = \sum_{k=1}^{n}k
```

- **Input** One integer n.
- **Output** Print the sum as an exact integer.
- **Constraints** 1 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `3` |
| **The last index is 10 (even)** | `10` | `55` |
| The last index is 3 (odd) | `3` | `6` |
| The last index is 4 (even) | `4` | `10` |
| The last index is 5 (odd) | `5` | `15` |
| The last index is 7 (odd) | `7` | `28` |
| The last index is 12 (even) | `12` | `78` |
| The total has 3 decimal digits | `20` | `210` |
| The total has 3 decimal digits | `31` | `496` |
| The total has 4 decimal digits | `50` | `1275` |
| Largest allowed index | `400` | `80200` |

### 731. Squares

Use recursion to find the sum of the first n squares.

```math
S_n = \sum_{k=1}^{n}k^2
```

- **Input** One integer n.
- **Output** Print the sum as an exact integer.
- **Constraints** 1 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `5` |
| **The last index is 10 (even)** | `10` | `385` |
| The last index is 3 (odd) | `3` | `14` |
| The last index is 4 (even) | `4` | `30` |
| The last index is 5 (odd) | `5` | `55` |
| The last index is 7 (odd) | `7` | `140` |
| The last index is 12 (even) | `12` | `650` |
| The total has 4 decimal digits | `20` | `2870` |
| The total has 5 decimal digits | `31` | `10416` |
| The total has 5 decimal digits | `50` | `42925` |
| Largest allowed index | `400` | `21413400` |

### 732. Harmonic sum

Use recursion to find the sum of the first n reciprocals.

```math
S_n = \sum_{k=1}^{n}\frac{1}{k}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `1.5` |
| **Fractional sum with 10 terms** | `10` | `2.928968` |
| Fractional sum with 3 terms | `3` | `1.833333` |
| Fractional sum with 4 terms | `4` | `2.083333` |
| Fractional sum with 5 terms | `5` | `2.283333` |
| Fractional sum with 7 terms | `7` | `2.592857` |
| Fractional sum with 12 terms | `12` | `3.103211` |
| Fractional sum with 20 terms | `20` | `3.59774` |
| Fractional sum with 31 terms | `31` | `4.027245` |
| Fractional sum with 50 terms | `50` | `4.499205` |
| Largest allowed index | `400` | `6.56993` |

### 733. Even denominators

Use recursion to find the sum of the reciprocals of the first n positive even numbers.

```math
S_n = \sum_{k=1}^{n}\frac{1}{2k}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `0.5` |
| **Two terms with indices 1 and 2** | `2` | `0.75` |
| **Fractional sum with 10 terms** | `10` | `1.464484` |
| Fractional sum with 3 terms | `3` | `0.916667` |
| Fractional sum with 4 terms | `4` | `1.041667` |
| Fractional sum with 5 terms | `5` | `1.141667` |
| Fractional sum with 7 terms | `7` | `1.296429` |
| Fractional sum with 12 terms | `12` | `1.551605` |
| Fractional sum with 20 terms | `20` | `1.79887` |
| Fractional sum with 31 terms | `31` | `2.013623` |
| Fractional sum with 50 terms | `50` | `2.249603` |
| Largest allowed index | `400` | `3.284965` |

### 734. Odd denominators

Use recursion to find the sum of the reciprocals of the first n + 1 positive odd numbers.

```math
S_n = \sum_{k=0}^{n}\frac{1}{2k+1}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 0** | `0` | `1` |
| **Two terms with indices 0 and 1** | `1` | `1.333333` |
| **Fractional sum with 11 terms** | `10` | `2.180875` |
| Indices 0 through 2 give 3 terms | `2` | `1.533333` |
| Fractional sum with 4 terms | `3` | `1.67619` |
| Fractional sum with 5 terms | `4` | `1.787302` |
| Fractional sum with 6 terms | `5` | `1.878211` |
| Fractional sum with 8 terms | `7` | `2.0218` |
| Fractional sum with 13 terms | `12` | `2.264353` |
| Fractional sum with 21 terms | `20` | `2.504063` |
| Fractional sum with 32 terms | `31` | `2.714643` |
| Fractional sum with 51 terms | `50` | `2.947676` |
| Largest allowed index | `400` | `3.978736` |

### 735. Consecutive factors

Use recursion to find the sum of the reciprocals of consecutive products.

```math
S_n = \sum_{k=1}^{n}\frac{1}{k(k+1)}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `0.5` |
| **Two terms with indices 1 and 2** | `2` | `0.666667` |
| **Fractional sum with 10 terms** | `10` | `0.909091` |
| Fractional sum with 3 terms | `3` | `0.75` |
| Fractional sum with 4 terms | `4` | `0.8` |
| Fractional sum with 5 terms | `5` | `0.833333` |
| Fractional sum with 7 terms | `7` | `0.875` |
| Fractional sum with 12 terms | `12` | `0.923077` |
| Fractional sum with 20 terms | `20` | `0.952381` |
| Fractional sum with 31 terms | `31` | `0.96875` |
| Fractional sum with 50 terms | `50` | `0.980392` |
| Largest allowed index | `400` | `0.997506` |

### 736. Consecutive ratios

Use recursion to find the sum of the ratios of consecutive integers.

```math
S_n = \sum_{k=1}^{n}\frac{k}{k+1}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `0.5` |
| **Two terms with indices 1 and 2** | `2` | `1.166667` |
| **Fractional sum with 10 terms** | `10` | `7.980123` |
| Fractional sum with 3 terms | `3` | `1.916667` |
| Fractional sum with 4 terms | `4` | `2.716667` |
| Fractional sum with 5 terms | `5` | `3.55` |
| Fractional sum with 7 terms | `7` | `5.282143` |
| Fractional sum with 12 terms | `12` | `9.819866` |
| Fractional sum with 20 terms | `20` | `17.354641` |
| Fractional sum with 31 terms | `31` | `27.941505` |
| Fractional sum with 50 terms | `50` | `46.481187` |
| Largest allowed index | `400` | `394.427577` |

### 737. Odd over even

Use recursion to find the sum of the first n + 1 odd-to-even ratios.

```math
S_n = \sum_{k=0}^{n}\frac{2k+1}{2k+2}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 0** | `0` | `0.5` |
| **Two terms with indices 0 and 1** | `1` | `1.25` |
| **Fractional sum with 11 terms** | `10` | `9.490061` |
| Indices 0 through 2 give 3 terms | `2` | `2.083333` |
| Fractional sum with 4 terms | `3` | `2.958333` |
| Fractional sum with 5 terms | `4` | `3.858333` |
| Fractional sum with 6 terms | `5` | `4.775` |
| Fractional sum with 8 terms | `7` | `6.641071` |
| Fractional sum with 13 terms | `12` | `11.409933` |
| Fractional sum with 21 terms | `20` | `19.177321` |
| Fractional sum with 32 terms | `31` | `29.970752` |
| Fractional sum with 51 terms | `50` | `48.740593` |
| Largest allowed index | `400` | `397.713788` |

### 738. Recursive factorial

Compute n! recursively.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 0 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty product** | `0` | `1` |
| **One factor** | `1` | `1` |
| **Large result** | `21` | `51090942171709440000` |
| 2! has 1 decimal digit | `2` | `2` |
| 3! has 1 decimal digit | `3` | `6` |
| 4! has 2 decimal digits | `4` | `24` |
| The last factor is 5 | `5` | `120` |
| 7! has 4 decimal digits | `7` | `5040` |
| 10! has 7 decimal digits | `10` | `3628800` |
| 12! has 9 decimal digits | `12` | `479001600` |
| 20! has 19 decimal digits | `20` | `2432902008176640000` |
| 31! has 34 decimal digits | `31` | `8222838654177922817725562880000000` |
| 50! has 65 decimal digits | `50` | `30414093201713378043612608166064768844377641568960512000000000000` |
| 400! has 869 decimal digits | `400` | [Full output](#output-738-sample-14) |

#### Output 738 sample 14

<details>
<summary>Show 869 characters</summary>

```text
64034522846623895262347970319503005850702583026002959458684445942802397169186831436278478647463264676294350575035856810848298162883517435228961988646802997937341654150838162426461942352307046244325015114448670890662773914918117331955996440709549671345290477020322434911210797593280795101545372667251627877890009349763765710326350331533965349868386831339352024373788157786791506311858702618270169819740062983025308591298346162272304558339520759611505302236086810433297255194852674432232438669948422404232599805551610635942376961399231917134063858996537970147827206606320217379472010321356624613809077942304597360699567595836096158715129913822286578579549361617654480453222007825818400848436415591229454275384803558374518022675900061399560145595206127211192918105032491008000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
```

</details>

### 739. Recursive power

Evaluate xⁿ recursively.

- **Input** Two integers x, n.
- **Output** Print one integer.
- **Constraints** −100 ≤ x ≤ 100, 0 ≤ n ≤ 500, (x, n) ≠ (0, 0).

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The exponent is zero** | `-5 0` | `1` |
| **The base is zero** | `0 7` | `0` |
| **Odd exponent** | `-3 5` | `-243` |
| Zero raised to positive powers | `0 2` | `0` |
| Unit base and index | `1 1` | `1` |
| Even index with unit base | `1 4` | `1` |
| Two as base and index | `2 2` | `4` |
| Odd index | `3 3` | `27` |
| Minimum index | `2 0` | `1` |
| Larger base | `5 2` | `25` |
| The last index is 5 | `2 5` | `32` |
| Six as endpoint | `3 6` | `729` |
| Largest allowed index | `1 500` | `1` |
| Negative unit, odd index | `-1 3` | `-1` |
| Negative unit, even index | `-1 4` | `1` |
| Negative endpoint | `-5 3` | `-125` |
| Negative base, even index | `-2 2` | `4` |
| Minimum base, odd power | `-100 3` | `-1000000` |
| Minimum base, even power | `-100 2` | `10000` |
| Maximum base, zero power | `100 0` | `1` |
| Negative unit at high odd power | `-1 499` | `-1` |

### 740. Sum of factorials

Use recursion to find the sum of the first n positive factorials.

```math
S_n = \sum_{k=1}^{n}k!
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `3` |
| **The last term is 20!** | `20` | `2561327494111820313` |
| The last term is 3! | `3` | `9` |
| The last term is 4! | `4` | `33` |
| The last term is 5! | `5` | `153` |
| The last term is 7! | `7` | `5913` |
| The last term is 10! | `10` | `4037913` |
| The last term is 12! | `12` | `522956313` |
| The last term is 31! | `31` | `8497249472648064951935266660940313` |
| The last term is 50! | `50` | `31035053229546199656252032972759319953190362094566672920420940313` |
| Largest allowed index | `60` | `8462062043468059715276872005310364902965828848477685901450258075155728920420940313` |

### 741. Powers of x

Use recursion to find the sum of powers from x to xⁿ.

```math
S_n(x) = \sum_{k=1}^{n}x^k
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `10` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `4` |
| Two terms with indices 1 and 2 | `2 2` | `6` |
| Base 3 with 3 terms in the sum | `3 3` | `39` |
| Two terms with indices 1 and 2 | `5 2` | `30` |
| Base 2 with 5 terms in the sum | `2 5` | `62` |
| Base 3 with 6 terms in the sum | `3 6` | `1092` |
| Largest index with x = 1 | `1 60` | `60` |
| Negative base with odd last index 3 | `-1 3` | `-1` |
| Negative base with even last index 4 | `-1 4` | `0` |
| Negative base with odd last index 3 | `-5 3` | `-105` |
| Negative base with even last index 2 | `-2 2` | `2` |
| Largest index with x = 5 | `5 60` | `1084202172485504434007452800869941711425780` |
| Largest index with x = −5 | `-5 60` | `722801448323669622671635200579961140950520` |

### 742. Even powers

Use recursion to find the sum of the first n positive even powers of x.

```math
S_n(x) = \sum_{k=1}^{n}x^{2k}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `4` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `340` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `4` |
| Two terms with indices 1 and 2 | `2 2` | `20` |
| Base 3 with 3 terms in the sum | `3 3` | `819` |
| Two terms with indices 1 and 2 | `5 2` | `650` |
| Base 2 with 5 terms in the sum | `2 5` | `1364` |
| Base 3 with 6 terms in the sum | `3 6` | `597870` |
| Largest index with x = 1 | `1 60` | `60` |
| Negative base with odd last index 3 | `-1 3` | `3` |
| Negative base with even last index 4 | `-1 4` | `4` |
| Negative base with odd last index 3 | `-5 3` | `16275` |
| Negative base with even last index 2 | `-2 2` | `20` |
| Largest index with x = 5 | `5 60` | `783662900548191671979157691481497118545777037848058347672501137518944839636484781900` |
| Largest index with x = −5 | `-5 60` | `783662900548191671979157691481497118545777037848058347672501137518944839636484781900` |

### 743. Odd powers

Use recursion to find the sum of the first n + 1 odd powers of x.

```math
S_n(x) = \sum_{k=0}^{n}x^{2k+1}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 0 is in the sum** | `2 0` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `-682` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Two terms with indices 0 and 1 | `1 1` | `2` |
| Base 1 with 5 terms in the sum | `1 4` | `5` |
| Base 2 with 3 terms in the sum | `2 2` | `42` |
| Base 3 with 4 terms in the sum | `3 3` | `2460` |
| Base 5 with 3 terms in the sum | `5 2` | `3255` |
| Base 2 with 6 terms in the sum | `2 5` | `2730` |
| Base 3 with 7 terms in the sum | `3 6` | `1793613` |
| Largest index with x = 1 | `1 60` | `61` |
| Negative base with odd last index 3 | `-1 3` | `-4` |
| Negative base with even last index 4 | `-1 4` | `-5` |
| Negative base with odd last index 3 | `-5 3` | `-81380` |
| Negative base with even last index 2 | `-2 2` | `-42` |
| Largest index with x = 5 | `5 60` | `3918314502740958359895788457407485592728885189240291738362505687594724198182423909505` |
| Largest index with x = −5 | `-5 60` | `-3918314502740958359895788457407485592728885189240291738362505687594724198182423909505` |

### 744. Reciprocal triangular numbers

Use recursion to find the sum of the reciprocals of the first n triangular numbers.

```math
S_n = \sum_{k=1}^{n}\frac{1}{1+2+\cdots+k}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The sum has only the term at k = 1** | `1` | `1` |
| **Two terms with indices 1 and 2** | `2` | `1.333333` |
| **Fractional sum with 10 terms** | `10` | `1.818182` |
| Fractional sum with 3 terms | `3` | `1.5` |
| Fractional sum with 4 terms | `4` | `1.6` |
| Fractional sum with 5 terms | `5` | `1.666667` |
| Fractional sum with 7 terms | `7` | `1.75` |
| Fractional sum with 12 terms | `12` | `1.846154` |
| Fractional sum with 20 terms | `20` | `1.904762` |
| Fractional sum with 31 terms | `31` | `1.9375` |
| Fractional sum with 50 terms | `50` | `1.960784` |
| Largest allowed index | `400` | `1.995012` |

### 745. Factorial denominators

Use recursion to find the sum of powers of x divided by the corresponding factorials.

```math
S_n(x) = \sum_{k=1}^{n}\frac{x^k}{k!}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 1 is in the sum** | `2 1` | `2` |
| **All powers have positive exponents and base zero** | `0 3` | `0` |
| **Negative base with even last index 4** | `-2 4` | `-0.666667` |
| All powers have positive exponents and base zero | `0 2` | `0` |
| Only the term at k = 1 is in the sum | `1 1` | `1` |
| Base 1 with 4 terms in the sum | `1 4` | `1.708333` |
| Two terms with indices 1 and 2 | `2 2` | `4` |
| Base 3 with 3 terms in the sum | `3 3` | `12` |
| Two terms with indices 1 and 2 | `5 2` | `17.5` |
| Base 2 with 5 terms in the sum | `2 5` | `6.266667` |
| Base 3 with 6 terms in the sum | `3 6` | `18.4125` |
| Largest index with x = 1 | `1 60` | `1.718282` |
| Negative base with odd last index 3 | `-1 3` | `-0.666667` |
| Negative base with even last index 4 | `-1 4` | `-0.625` |
| Negative base with odd last index 3 | `-5 3` | `-13.333333` |
| Negative base with even last index 2 | `-2 2` | `0` |
| Largest index with x = 5 | `5 60` | `147.413159` |
| Largest index with x = −5 | `-5 60` | `-0.993262` |

### 746. Even factorial denominators

Use recursion to find the sum of even powers through degree 2n, including the constant term.

```math
S_n(x) = \sum_{k=0}^{n}\frac{x^{2k}}{(2k)!}
```

- **Input** Two integers x, n.
- **Output** Print the value.
- **Constraints** 0 ≤ n ≤ 60, −5 ≤ x ≤ 5.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only the term at k = 0 is in the sum** | `2 0` | `1` |
| **Zero base with a nonzero constant term** | `0 3` | `1` |
| **Negative base with even last index 4** | `-2 4` | `3.761905` |
| Zero base with a nonzero constant term | `0 2` | `1` |
| Two terms with indices 0 and 1 | `1 1` | `1.5` |
| Base 1 with 5 terms in the sum | `1 4` | `1.54308` |
| Base 2 with 3 terms in the sum | `2 2` | `3.666667` |
| Base 3 with 4 terms in the sum | `3 3` | `9.8875` |
| Base 5 with 3 terms in the sum | `5 2` | `39.541667` |
| Base 2 with 6 terms in the sum | `2 5` | `3.762187` |
| Base 3 with 7 terms in the sum | `3 6` | `10.067605` |
| Largest index with x = 1 | `1 60` | `1.543081` |
| Negative base with odd last index 3 | `-1 3` | `1.543056` |
| Negative base with even last index 4 | `-1 4` | `1.54308` |
| Negative base with odd last index 3 | `-5 3` | `61.243056` |
| Negative base with even last index 2 | `-2 2` | `3.666667` |
| Largest index with x = 5 | `5 60` | `74.209949` |
| Largest index with x = −5 | `-5 60` | `74.209949` |

### 747. Recursive odd divisor

Find the largest odd divisor of n recursively.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One has just one positive divisor** | `1` | `1` |
| **No odd divisor other than 1** | `64` | `1` |
| **Even composite** | `100` | `25` |
| 2 is the smallest prime | `2` | `1` |
| Odd prime | `3` | `3` |
| First nontrivial square | `4` | `1` |
| Small perfect number | `6` | `3` |
| Several factor pairs | `12` | `3` |
| No odd divisor other than 1 | `16` | `1` |
| Odd square | `25` | `25` |
| Power of three | `27` | `27` |
| Even perfect number | `28` | `7` |
| Prime above 30 | `31` | `31` |
| Square with several factors | `36` | `9` |
| Prime squared | `49` | `49` |
| An odd prime raised to a power | `81` | `81` |
| Largest permitted input, a square | `1000000` | `15625` |

### 748. Repeated twos

Recursively evaluate the expression with n square roots, each with a term of 2.

```math
R_n = \sqrt{2+\sqrt{2+\cdots+\sqrt{2}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `1` | `1.414214` |
| **One expression is nested inside a second** | `2` | `1.847759` |
| **More than two nested levels** | `6` | `1.999398` |
| 3 nested levels | `3` | `1.961571` |
| 4 nested levels | `4` | `1.990369` |
| 5 nested levels | `5` | `1.997591` |
| 7 nested levels | `7` | `1.999849` |
| 8 nested levels | `8` | `1.999962` |
| 9 nested levels | `9` | `1.999991` |
| 10 nested levels | `10` | `1.999998` |
| 11 nested levels | `11` | `1.999999` |
| 12 nested levels | `12` | `2` |
| Maximum depth | `100` | `2` |

### 749. Increasing outer terms

Recursively evaluate the expression with n square roots, from n on the outside to 1 on the inside.

```math
R_n = \sqrt{n+\sqrt{n-1+\cdots+\sqrt{1}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `1` | `1` |
| **One expression is nested inside a second** | `2` | `1.732051` |
| **More than two nested levels** | `6` | `2.955652` |
| 3 nested levels | `3` | `2.175328` |
| 4 nested levels | `4` | `2.485021` |
| 5 nested levels | `5` | `2.735877` |
| 7 nested levels | `7` | `3.155258` |
| 8 nested levels | `8` | `3.339949` |
| 9 nested levels | `9` | `3.512826` |
| 10 nested levels | `10` | `3.67598` |
| 11 nested levels | `11` | `3.830924` |
| 12 nested levels | `12` | `3.978809` |
| Maximum depth | `100` | `10.509991` |

### 750. Decreasing outer terms

Recursively evaluate the expression with n square roots, from 1 on the outside to n on the inside.

```math
R_n = \sqrt{1+\sqrt{2+\cdots+\sqrt{n}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `1` | `1` |
| **One expression is nested inside a second** | `2` | `1.553774` |
| **More than two nested levels** | `6` | `1.757641` |
| 3 nested levels | `3` | `1.712265` |
| 4 nested levels | `4` | `1.748763` |
| 5 nested levels | `5` | `1.756238` |
| 7 nested levels | `7` | `1.757886` |
| 8 nested levels | `8` | `1.757926` |
| 9 nested levels | `9` | `1.757932` |
| 10 nested levels | `10` | `1.757933` |
| 11 nested levels | `11` | `1.757933` |
| 12 nested levels | `12` | `1.757933` |
| Maximum depth | `100` | `1.757933` |

### 751. Continued fraction

Recursively evaluate the expression with n fraction bars and an innermost denominator of 1 + 1.

```math
R_n = \frac{1}{1+\frac{1}{1+\cdots+\frac{1}{1+1}}}
```

- **Input** One integer n.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 100.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only one level is present** | `1` | `0.5` |
| **One expression is nested inside a second** | `2` | `0.666667` |
| **More than two nested levels** | `6` | `0.619048` |
| 3 nested levels | `3` | `0.6` |
| 4 nested levels | `4` | `0.625` |
| 5 nested levels | `5` | `0.615385` |
| 7 nested levels | `7` | `0.617647` |
| 8 nested levels | `8` | `0.618182` |
| 9 nested levels | `9` | `0.617978` |
| 10 nested levels | `10` | `0.618056` |
| 11 nested levels | `11` | `0.618026` |
| 12 nested levels | `12` | `0.618037` |
| Maximum depth | `100` | `0.618034` |

### 752. Recursive digit count

Count the digits of n. Use recursion.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `1` |
| **A 1 is followed by zeros** | `1000` | `4` |
| **Internal zeros** | `90909` | `5` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `1` |
| Trailing zero | `10` | `2` |
| Equal adjacent digits | `11` | `2` |
| Zero inside | `101` | `3` |
| Ends with zero | `120` | `3` |
| Strictly increasing | `1234` | `4` |
| Strictly decreasing | `4321` | `4` |
| Only odd digits | `1357` | `4` |
| Only even digits | `8642` | `4` |
| Repeated extremes | `9090` | `4` |
| Even-length palindrome | `1001` | `4` |
| All digits equal | `99999` | `5` |
| Maximum value | `1000000000000000000` | `19` |

### 753. Recursive digit sum

Add the digits of n. Use recursion.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `7` |
| **A 1 is followed by zeros** | `1000` | `1` |
| **Repeated nines** | `99999` | `45` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `2` |
| Zero inside | `101` | `2` |
| Ends with zero | `120` | `3` |
| Strictly increasing | `1234` | `10` |
| Strictly decreasing | `4321` | `10` |
| Only odd digits | `1357` | `16` |
| Only even digits | `8642` | `20` |
| Repeated extremes | `9090` | `18` |
| Even-length palindrome | `1001` | `2` |
| Maximum value | `1000000000000000000` | `1` |

### 754. Recursive digit product

Multiply the digits of n. Use recursion.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `7` |
| **Zero factor** | `1023` | `0` |
| **Repeated nines** | `999` | `729` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `0` |
| Strictly increasing | `1234` | `24` |
| Strictly decreasing | `4321` | `24` |
| Only odd digits | `1357` | `105` |
| Only even digits | `8642` | `384` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `59049` |
| Maximum value | `1000000000000000000` | `0` |

### 755. Recursive odd digit count

Count the odd digits of n. Use recursion.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only even values occur** | `8` | `0` |
| **Only odd values occur** | `135` | `3` |
| **Mixed digits** | `10457` | `3` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `0` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `2` |
| Zero inside | `101` | `2` |
| Ends with zero | `120` | `1` |
| Strictly increasing | `1234` | `2` |
| Strictly decreasing | `4321` | `2` |
| Only odd digits | `1357` | `4` |
| Only even digits | `8642` | `0` |
| Repeated extremes | `9090` | `2` |
| Even-length palindrome | `1001` | `2` |
| All digits equal | `99999` | `5` |
| Maximum value | `1000000000000000000` | `1` |

### 756. Recursive even digit sum

Sum the even digits of n. Use recursion.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only odd values occur** | `7` | `0` |
| **Includes zero** | `402` | `6` |
| **All even** | `248` | `14` |
| Smallest positive digit | `1` | `0` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `0` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `2` |
| Strictly increasing | `1234` | `6` |
| Strictly decreasing | `4321` | `6` |
| Only odd digits | `1357` | `0` |
| Only even digits | `8642` | `20` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `0` |
| Maximum value | `1000000000000000000` | `0` |

### 757. Recursive odd digit product

Multiply the odd digits of n. Use recursion.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No odd digits** | `248` | `1` |
| **Includes zero** | `507` | `35` |
| **All odd** | `139` | `27` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `1` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `1` |
| Ends with zero | `120` | `1` |
| Strictly increasing | `1234` | `3` |
| Strictly decreasing | `4321` | `3` |
| Only odd digits | `1357` | `105` |
| Only even digits | `8642` | `1` |
| Repeated extremes | `9090` | `81` |
| Even-length palindrome | `1001` | `1` |
| All digits equal | `99999` | `59049` |
| Maximum value | `1000000000000000000` | `1` |

### 758. Recursive leading digit

Find the first digit of n. Use recursion.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `8` | `8` |
| **A 1 is followed by zeros** | `1000` | `1` |
| **Internal zero** | `902` | `9` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `1` |
| Ends with zero | `120` | `1` |
| Strictly increasing | `1234` | `1` |
| Strictly decreasing | `4321` | `4` |
| Only odd digits | `1357` | `1` |
| Only even digits | `8642` | `8` |
| Repeated extremes | `9090` | `9` |
| Even-length palindrome | `1001` | `1` |
| All digits equal | `99999` | `9` |
| Maximum value | `1000000000000000000` | `1` |

### 759. Recursive reversed number

Reverse the digits and discard leading zeros in the result. Use recursion.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `7` |
| **The input ends in more than one zero** | `1200` | `21` |
| **The digits read the same in both directions** | `10501` | `10501` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `11` |
| Zero inside | `101` | `101` |
| Ends with zero | `120` | `21` |
| Strictly increasing | `1234` | `4321` |
| Strictly decreasing | `4321` | `1234` |
| Only odd digits | `1357` | `7531` |
| Only even digits | `8642` | `2468` |
| Repeated extremes | `9090` | `909` |
| Even-length palindrome | `1001` | `1001` |
| All digits equal | `99999` | `99999` |
| Maximum value | `1000000000000000000` | `1` |

### 760. Recursive largest digit

Find the largest digit of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `7` |
| **First digit largest** | `910` | `9` |
| **The maximum occurs more than once** | `2299` | `9` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `1` |
| Ends with zero | `120` | `2` |
| Strictly increasing | `1234` | `4` |
| Strictly decreasing | `4321` | `4` |
| Only odd digits | `1357` | `7` |
| Only even digits | `8642` | `8` |
| Repeated extremes | `9090` | `9` |
| Even-length palindrome | `1001` | `1` |
| All digits equal | `99999` | `9` |
| Maximum value | `1000000000000000000` | `1` |

### 761. Recursive largest digit

Find the largest digit of n.

- **Input** One integer n.
- **Output** Print one integer.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `1` | `1` |
| **The maximum occurs more than once** | `2881` | `8` |
| **Maximum at end** | `1209` | `9` |
| Single even digit | `2` | `2` |
| Trailing zero | `10` | `1` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `1` |
| Ends with zero | `120` | `2` |
| Strictly increasing | `1234` | `4` |
| Strictly decreasing | `4321` | `4` |
| Only odd digits | `1357` | `7` |
| Only even digits | `8642` | `8` |
| Repeated extremes | `9090` | `9` |
| Even-length palindrome | `1001` | `1` |
| All digits equal | `99999` | `9` |
| Maximum value | `1000000000000000000` | `1` |

### 762. Recursive odd digits only

Are all digits odd?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The input contains one digit** | `7` | `1` |
| **Includes zero** | `107` | `0` |
| **All odd** | `1379` | `1` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `0` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `0` |
| Strictly increasing | `1234` | `0` |
| Strictly decreasing | `4321` | `0` |
| Only odd digits | `1357` | `1` |
| Only even digits | `8642` | `0` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `1` |
| Maximum value | `1000000000000000000` | `0` |

### 763. Recursive odd digits only

Are all digits odd?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Even digit** | `2` | `0` |
| **All odd** | `13579` | `1` |
| **Mixed** | `123` | `0` |
| Smallest positive digit | `1` | `1` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `1` |
| Zero inside | `101` | `0` |
| Ends with zero | `120` | `0` |
| Strictly increasing | `1234` | `0` |
| Strictly decreasing | `4321` | `0` |
| Only odd digits | `1357` | `1` |
| Only even digits | `8642` | `0` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `1` |
| Maximum value | `1000000000000000000` | `0` |

### 764. Recursive odd digits only

Are all digits odd?

- **Input** One integer n.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 1 ≤ n ≤ 10¹⁸.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Single digit** | `9` | `1` |
| **Zero in middle** | `101` | `0` |
| **Repeated odd** | `333` | `1` |
| Smallest positive digit | `1` | `1` |
| Single even digit | `2` | `0` |
| Trailing zero | `10` | `0` |
| Equal adjacent digits | `11` | `1` |
| Ends with zero | `120` | `0` |
| Strictly increasing | `1234` | `0` |
| Strictly decreasing | `4321` | `0` |
| Only odd digits | `1357` | `1` |
| Only even digits | `8642` | `0` |
| Repeated extremes | `9090` | `0` |
| Even-length palindrome | `1001` | `0` |
| All digits equal | `99999` | `1` |
| Maximum value | `1000000000000000000` | `0` |

### 765. Sum an integer array

Use recursion to sum an integer array.

- **Input** One integer array A.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 400, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `-7` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `9` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-12` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `15` |
| Increasing from zero | `4`<br>`0 1 2 3` | `6` |
| Decreasing | `4`<br>`9 8 7 6` | `30` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `6` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `41` |

### 766. Recursive matrix sum

Compute the sum of an integer matrix recursively.

- **Input** One integer matrix A.
- **Output** Print one integer.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One cell** | `1 1`<br>`0` | `0` |
| **Single row** | `1 3`<br>`3 1 -2` | `2` |
| **The row and column counts differ** | `2 3`<br>`2 -3 2`<br>`0 4 -1` | `4` |
| One positive entry | `1 1`<br>`1` | `1` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0` |
| A single column is present | `3 1`<br>`1`<br>`2`<br>`3` | `6` |
| One descending row | `1 4`<br>`4 3 2 1` | `10` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `-2` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `530` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `41` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `45` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `0` |

## Unit 11. References and memory in Python

[Contents](#contents) · [Conventions](#conventions)

**References.** The tasks specify observable behavior. Array and matrix formats follow Units 05 and 06. A reference denotes the same object until it is reassigned.

### P01. Initialize a reference

Create two references to one mutable cell containing x. Write y through the second reference. Report the first cell.

- **Input** Integers x, y.
- **Output** Print one integer.
- **Constraints** −10⁶ ≤ x, y ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Write zero** | `1 0` | `0` |
| **Change sign** | `-2 7` | `7` |
| **Same value** | `5 5` | `5` |
| Two zero values | `0 0` | `0` |
| First zero | `0 1` | `1` |
| Equal positives | `1 1` | `1` |
| Opposite signs | `1 -1` | `-1` |
| Change sign | `-1 1` | `1` |
| Equal negatives | `-5 -5` | `-5` |
| Unequal positives | `10 20` | `20` |
| Lower then upper | `-1000000 1000000` | `1000000` |
| Upper then lower | `1000000 -1000000` | `-1000000` |

### P02. Mutation through a parameter

Swap the contents of two cells inside a function.

- **Input** Integers x, y.
- **Output** Print the two new values in order.
- **Constraints** −10⁶ ≤ x, y ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Includes zero** | `0 1` | `1 0` |
| **Equal values** | `-2 -2` | `-2 -2` |
| **Opposite signs** | `7 -9` | `-9 7` |
| Two zero values | `0 0` | `0 0` |
| Second zero | `1 0` | `0 1` |
| Equal positives | `1 1` | `1 1` |
| Opposite signs | `1 -1` | `-1 1` |
| Change sign | `-1 1` | `1 -1` |
| Equal negatives | `-5 -5` | `-5 -5` |
| Unequal positives | `10 20` | `20 10` |
| Lower then upper | `-1000000 1000000` | `1000000 -1000000` |
| Upper then lower | `1000000 -1000000` | `-1000000 1000000` |

### P03. Dereference a position

Read the cell d places from the start of the array. Here d is a zero-based offset.

- **Input** One integer array A. Next line gives integer d.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. 0 ≤ d < n.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero offset** | `1`<br>`5`<br>`0` | `5` |
| **Final offset** | `2`<br>`4 3`<br>`1` | `3` |
| **Interior offset** | `3`<br>`3 0 1`<br>`1` | `0` |
| Offset 0 | `10`<br>`3 4 5 6 7 8 9 10 11 12`<br>`0` | `3` |
| Offset 1 | `10`<br>`3 4 5 6 7 8 9 10 11 12`<br>`1` | `4` |
| Offset 2 | `10`<br>`3 4 5 6 7 8 9 10 11 12`<br>`2` | `5` |
| Offset 3 | `10`<br>`3 4 5 6 7 8 9 10 11 12`<br>`3` | `6` |
| Offset 4 | `10`<br>`3 4 5 6 7 8 9 10 11 12`<br>`4` | `7` |
| Offset 5 | `10`<br>`3 4 5 6 7 8 9 10 11 12`<br>`5` | `8` |
| Offset 6 | `10`<br>`3 4 5 6 7 8 9 10 11 12`<br>`6` | `9` |
| Offset 7 | `10`<br>`3 4 5 6 7 8 9 10 11 12`<br>`7` | `10` |
| Offset 8 | `10`<br>`3 4 5 6 7 8 9 10 11 12`<br>`8` | `11` |
| Offset 9 | `10`<br>`3 4 5 6 7 8 9 10 11 12`<br>`9` | `12` |

### P04. Storage for pointers

How many bytes does a table of n pointers occupy on a machine with b-bit pointers? Ignore padding.

- **Input** Integers b, n.
- **Output** Print the byte count.
- **Constraints** b ∈ {16, 32, 64}, 0 ≤ n ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero pointers** | `16 0` | `0` |
| **32 bits** | `32 3` | `12` |
| **64 bits** | `64 3` | `24` |
| 16 bits, 1 entries | `16 1` | `2` |
| 16 bits, 2 entries | `16 2` | `4` |
| 16 bits, 1000000000 entries | `16 1000000000` | `2000000000` |
| 32 bits, 0 entries | `32 0` | `0` |
| 32 bits, 1 entries | `32 1` | `4` |
| 32 bits, 2 entries | `32 2` | `8` |
| 32 bits, 1000000000 entries | `32 1000000000` | `4000000000` |
| 64 bits, 0 entries | `64 0` | `0` |
| 64 bits, 1 entries | `64 1` | `8` |
| 64 bits, 2 entries | `64 2` | `16` |
| 64 bits, 1000000000 entries | `64 1000000000` | `8000000000` |

### P05. Access an array by reference

Pass the array to a function that returns its values in input order.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `-3 -1 -3` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `5 0 -2 5 1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### P06. Edit one array slot

Apply one command at position k. INS inserts before k, DEL removes it, ADD adds x and SUB subtracts x.

- **Input** One integer array A. Next line gives the command, k and integer x except for DEL.
- **Output** Print the resulting array. Use `EMPTY` if necessary.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. 1 ≤ k ≤ n, also k = n + 1 for INS. −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Delete only item** | `1`<br>`1`<br>`DEL 1` | `EMPTY` |
| **Append** | `2`<br>`2 3`<br>`INS 3 4` | `2 3 4` |
| **Negative operand** | `2`<br>`2 0`<br>`SUB 2 -5` | `2 5` |
| INS 1 5 | `3`<br>`1 2 3`<br>`INS 1 5` | `5 1 2 3` |
| INS 4 -1 | `3`<br>`1 2 3`<br>`INS 4 -1` | `1 2 3 -1` |
| DEL 1 | `3`<br>`1 2 3`<br>`DEL 1` | `2 3` |
| DEL 3 | `3`<br>`1 2 3`<br>`DEL 3` | `1 2` |
| ADD 2 0 | `3`<br>`1 2 3`<br>`ADD 2 0` | `1 2 3` |
| ADD 1 -10 | `3`<br>`1 2 3`<br>`ADD 1 -10` | `-9 2 3` |
| SUB 3 1 | `3`<br>`1 2 3`<br>`SUB 3 1` | `1 2 2` |
| SUB 2 -1 | `3`<br>`1 2 3`<br>`SUB 2 -1` | `1 3 3` |

### P07. Distinct permutations

Generate all distinct permutations of the input array.

- **Input** One integer array A.
- **Output** Print one permutation per line in lexicographic order.
- **Constraints** 1 ≤ n ≤ 8, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One item · 1 distinct permutation** | `1`<br>`3` | `3` |
| **All equal · 1 distinct permutation** | `2`<br>`2 2` | `2 2` |
| **Some repeats · 3 distinct permutations** | `3`<br>`2 1 2` | `1 2 2`<br>`2 1 2`<br>`2 2 1` |
| One positive · 1 distinct permutation | `1`<br>`1` | `1` |
| One negative · 1 distinct permutation | `1`<br>`-1` | `-1` |
| Two zeros · 1 distinct permutation | `2`<br>`0 0` | `0 0` |
| Three signs · 6 distinct permutations | `3`<br>`1 -1 0` | `-1 0 1`<br>`-1 1 0`<br>`0 -1 1`<br>`0 1 -1`<br>`1 -1 0`<br>`1 0 -1` |
| Negative evens · 6 distinct permutations | `3`<br>`-4 -2 -6` | `-6 -4 -2`<br>`-6 -2 -4`<br>`-4 -6 -2`<br>`-4 -2 -6`<br>`-2 -6 -4`<br>`-2 -4 -6` |
| Equal odd entries · 1 distinct permutation | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero · 24 distinct permutations | `4`<br>`0 1 2 3` | [Full output](#output-p07-sample-10) |
| Decreasing · 24 distinct permutations | `4`<br>`9 8 7 6` | [Full output](#output-p07-sample-11) |
| Repeated nonadjacent value · 60 distinct permutations | `5`<br>`2 -3 2 0 5` | [Full output](#output-p07-sample-12) |
| Value limits · 2 distinct permutations | `2`<br>`-1000000 1000000` | `-1000000 1000000`<br>`1000000 -1000000` |
| Five distinct values · 120 permutations | `5`<br>`1 2 4 6 28` | [Full output](#output-p07-sample-14) |

#### Output P07 sample 10

<details>
<summary>Show 24 lines</summary>

```text
0 1 2 3
0 1 3 2
0 2 1 3
0 2 3 1
0 3 1 2
0 3 2 1
1 0 2 3
1 0 3 2
1 2 0 3
1 2 3 0
1 3 0 2
1 3 2 0
2 0 1 3
2 0 3 1
2 1 0 3
2 1 3 0
2 3 0 1
2 3 1 0
3 0 1 2
3 0 2 1
3 1 0 2
3 1 2 0
3 2 0 1
3 2 1 0
```

</details>

#### Output P07 sample 11

<details>
<summary>Show 24 lines</summary>

```text
6 7 8 9
6 7 9 8
6 8 7 9
6 8 9 7
6 9 7 8
6 9 8 7
7 6 8 9
7 6 9 8
7 8 6 9
7 8 9 6
7 9 6 8
7 9 8 6
8 6 7 9
8 6 9 7
8 7 6 9
8 7 9 6
8 9 6 7
8 9 7 6
9 6 7 8
9 6 8 7
9 7 6 8
9 7 8 6
9 8 6 7
9 8 7 6
```

</details>

#### Output P07 sample 12

<details>
<summary>Show 60 lines</summary>

```text
-3 0 2 2 5
-3 0 2 5 2
-3 0 5 2 2
-3 2 0 2 5
-3 2 0 5 2
-3 2 2 0 5
-3 2 2 5 0
-3 2 5 0 2
-3 2 5 2 0
-3 5 0 2 2
-3 5 2 0 2
-3 5 2 2 0
0 -3 2 2 5
0 -3 2 5 2
0 -3 5 2 2
0 2 -3 2 5
0 2 -3 5 2
0 2 2 -3 5
0 2 2 5 -3
0 2 5 -3 2
0 2 5 2 -3
0 5 -3 2 2
0 5 2 -3 2
0 5 2 2 -3
2 -3 0 2 5
2 -3 0 5 2
2 -3 2 0 5
2 -3 2 5 0
2 -3 5 0 2
2 -3 5 2 0
2 0 -3 2 5
2 0 -3 5 2
2 0 2 -3 5
2 0 2 5 -3
2 0 5 -3 2
2 0 5 2 -3
2 2 -3 0 5
2 2 -3 5 0
2 2 0 -3 5
2 2 0 5 -3
2 2 5 -3 0
2 2 5 0 -3
2 5 -3 0 2
2 5 -3 2 0
2 5 0 -3 2
2 5 0 2 -3
2 5 2 -3 0
2 5 2 0 -3
5 -3 0 2 2
5 -3 2 0 2
5 -3 2 2 0
5 0 -3 2 2
5 0 2 -3 2
5 0 2 2 -3
5 2 -3 0 2
5 2 -3 2 0
5 2 0 -3 2
5 2 0 2 -3
5 2 2 -3 0
5 2 2 0 -3
```

</details>

#### Output P07 sample 14

<details>
<summary>Show 120 lines</summary>

```text
1 2 4 6 28
1 2 4 28 6
1 2 6 4 28
1 2 6 28 4
1 2 28 4 6
1 2 28 6 4
1 4 2 6 28
1 4 2 28 6
1 4 6 2 28
1 4 6 28 2
1 4 28 2 6
1 4 28 6 2
1 6 2 4 28
1 6 2 28 4
1 6 4 2 28
1 6 4 28 2
1 6 28 2 4
1 6 28 4 2
1 28 2 4 6
1 28 2 6 4
1 28 4 2 6
1 28 4 6 2
1 28 6 2 4
1 28 6 4 2
2 1 4 6 28
2 1 4 28 6
2 1 6 4 28
2 1 6 28 4
2 1 28 4 6
2 1 28 6 4
2 4 1 6 28
2 4 1 28 6
2 4 6 1 28
2 4 6 28 1
2 4 28 1 6
2 4 28 6 1
2 6 1 4 28
2 6 1 28 4
2 6 4 1 28
2 6 4 28 1
2 6 28 1 4
2 6 28 4 1
2 28 1 4 6
2 28 1 6 4
2 28 4 1 6
2 28 4 6 1
2 28 6 1 4
2 28 6 4 1
4 1 2 6 28
4 1 2 28 6
4 1 6 2 28
4 1 6 28 2
4 1 28 2 6
4 1 28 6 2
4 2 1 6 28
4 2 1 28 6
4 2 6 1 28
4 2 6 28 1
4 2 28 1 6
4 2 28 6 1
4 6 1 2 28
4 6 1 28 2
4 6 2 1 28
4 6 2 28 1
4 6 28 1 2
4 6 28 2 1
4 28 1 2 6
4 28 1 6 2
4 28 2 1 6
4 28 2 6 1
4 28 6 1 2
4 28 6 2 1
6 1 2 4 28
6 1 2 28 4
6 1 4 2 28
6 1 4 28 2
6 1 28 2 4
6 1 28 4 2
6 2 1 4 28
6 2 1 28 4
6 2 4 1 28
6 2 4 28 1
6 2 28 1 4
6 2 28 4 1
6 4 1 2 28
6 4 1 28 2
6 4 2 1 28
6 4 2 28 1
6 4 28 1 2
6 4 28 2 1
6 28 1 2 4
6 28 1 4 2
6 28 2 1 4
6 28 2 4 1
6 28 4 1 2
6 28 4 2 1
28 1 2 4 6
28 1 2 6 4
28 1 4 2 6
28 1 4 6 2
28 1 6 2 4
28 1 6 4 2
28 2 1 4 6
28 2 1 6 4
28 2 4 1 6
28 2 4 6 1
28 2 6 1 4
28 2 6 4 1
28 4 1 2 6
28 4 1 6 2
28 4 2 1 6
28 4 2 6 1
28 4 6 1 2
28 4 6 2 1
28 6 1 2 4
28 6 1 4 2
28 6 2 1 4
28 6 2 4 1
28 6 4 1 2
28 6 4 2 1
```

</details>

### P08. Shared array update

Update a shared array by swapping the first minimum with the first maximum. Report the original reference.

- **Input** One integer array A.
- **Output** Print the resulting array.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `1`<br>`0` | `0` |
| **No entry is zero or positive** | `3`<br>`-3 -1 -3` | `-1 -3 -3` |
| **Positive and negative values occur together** | `5`<br>`5 0 -2 5 1` | `-2 0 5 5 1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -6 -2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3 1 2 0` |
| Decreasing | `4`<br>`9 8 7 6` | `6 8 7 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 5 2 0 -3` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `28 2 4 6 1` |

### P09. Rebind a reference

A holder points to a cell containing x. A function replaces it with a new cell containing y. What do the old cell and the holder now contain?

- **Input** Integers x, y.
- **Output** Print the old cell’s value and the new cell’s value.
- **Constraints** −10⁶ ≤ x, y ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Old zero** | `0 2` | `0 2` |
| **Equal values** | `2 2` | `2 2` |
| **New zero** | `-2 0` | `-2 0` |
| Two zero values | `0 0` | `0 0` |
| First zero | `0 1` | `0 1` |
| Second zero | `1 0` | `1 0` |
| Equal positives | `1 1` | `1 1` |
| Opposite signs | `1 -1` | `1 -1` |
| Change sign | `-1 1` | `-1 1` |
| Equal negatives | `-5 -5` | `-5 -5` |
| Unequal positives | `10 20` | `10 20` |
| Lower then upper | `-1000000 1000000` | `-1000000 1000000` |
| Upper then lower | `1000000 -1000000` | `1000000 -1000000` |

### P10. Generic value

Read a tagged value. Return the value according to its declared type.

- **Input** A tag I for integer, R for decimal or T for text on line 1. The value is on line 2.
- **Output** Print a normalized number or the original text.
- **Constraints** Each numeric input x satisfies −10⁶ ≤ x ≤ 10⁶. Text has 1 to 100 characters.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Integer** | `I`<br>`-3` | `-3` |
| **Decimal** | `R`<br>`2.50` | `2.5` |
| **Text** | `T`<br>`Red fox` | `Red fox` |
| Zero | `I`<br>`0` | `0` |
| Upper limit | `I`<br>`1000000` | `1000000` |
| Lower bound | `I`<br>`-1000000` | `-1000000` |
| Small negative | `R`<br>`-0.01` | `-0.01` |
| Decimal | `R`<br>`1.25` | `1.25` |
| Numeric text | `T`<br>`0` | `0` |
| Punctuation | `T`<br>`!` | `!` |
| Longest text | `T`<br>`AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA` | `AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA` |

### P11. Matrix references

Access each row through a reference and print the matrix without changes.

- **Input** One integer matrix A.
- **Output** Print the resulting matrix.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **A single cell belongs to one row and one column** | `1 1`<br>`1` | `1` |
| **Only one row, with no cells above or below** | `1 3`<br>`1 2 3` | `1 2 3` |
| **The row and column counts differ** | `2 3`<br>`1 2 3`<br>`4 5 6` | `1 2 3`<br>`4 5 6` |
| One negative entry | `1 1`<br>`-1` | `-1` |
| All cells are zero | `2 2`<br>`0 0`<br>`0 0` | `0 0`<br>`0 0` |
| Only one column, with no horizontal neighbors | `3 1`<br>`1`<br>`2`<br>`3` | `1`<br>`2`<br>`3` |
| One descending row | `1 4`<br>`4 3 2 1` | `4 3 2 1` |
| Symmetric mixed signs | `2 2`<br>`1 -2`<br>`-2 1` | `1 -2`<br>`-2 1` |
| Several perfect numbers | `2 2`<br>`6 28`<br>`496 0` | `6 28`<br>`496 0` |
| Two rows of primes | `2 3`<br>`2 3 5`<br>`7 11 13` | `2 3 5`<br>`7 11 13` |
| All row, column and main diagonal sums match | `3 3`<br>`8 1 6`<br>`3 5 7`<br>`4 9 2` | `8 1 6`<br>`3 5 7`<br>`4 9 2` |
| Both value limits occur in the matrix | `2 2`<br>`-10000 10000`<br>`10000 -10000` | `-10000 10000`<br>`10000 -10000` |

### P12. Insert or remove a matrix line

Insert or delete one row or column. INS places the new line before k. DEL removes line k.

- **Input** One integer matrix A. Next line gives INS or DEL, R or C, integer k, then the new values for INS only.
- **Output** Print the resulting matrix. Print `EMPTY` if no cells remain.
- **Constraints** 1 ≤ m, n ≤ 100, −10⁴ ≤ aᵢⱼ ≤ 10⁴. For an axis of length t, 1 ≤ k ≤ t or also k = t + 1 for INS. Supply exactly one integer per cell of a new line within the original bounds.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Delete only row** | `1 1`<br>`1`<br>`DEL R 1` | `EMPTY` |
| **Append row** | `1 3`<br>`1 2 3`<br>`INS R 2 4 5 6` | `1 2 3`<br>`4 5 6` |
| **Prepend column** | `2 3`<br>`1 2 3`<br>`4 5 6`<br>`INS C 1 0 -1` | `0 1 2 3`<br>`-1 4 5 6` |
| DEL R 1 | `2 2`<br>`1 2`<br>`3 4`<br>`DEL R 1` | `3 4` |
| DEL R 2 | `2 2`<br>`1 2`<br>`3 4`<br>`DEL R 2` | `1 2` |
| DEL C 1 | `2 2`<br>`1 2`<br>`3 4`<br>`DEL C 1` | `2`<br>`4` |
| DEL C 2 | `2 2`<br>`1 2`<br>`3 4`<br>`DEL C 2` | `1`<br>`3` |
| INS R 1 0 1 | `2 2`<br>`1 2`<br>`3 4`<br>`INS R 1 0 1` | `0 1`<br>`1 2`<br>`3 4` |
| INS C 1 0 1 | `2 2`<br>`1 2`<br>`3 4`<br>`INS C 1 0 1` | `0 1 2`<br>`1 3 4` |
| INS C 3 3 4 | `2 2`<br>`1 2`<br>`3 4`<br>`INS C 3 3 4` | `1 2 3`<br>`3 4 4` |
| INS R 3 -1 -2 | `2 2`<br>`1 2`<br>`3 4`<br>`INS R 3 -1 -2` | `1 2`<br>`3 4`<br>`-1 -2` |

## Unit 12. Singly linked lists

[Contents](#contents) · [Conventions](#conventions)

**Lists.** Each task uses a singly linked list. An array input starts with its count on one line and its values on the next. For an empty list enter just `0`. When records are specified, put each record on a separate line with `;` between fields as in Unit 09. One position means one node, even for records with several fields.

Jump to exercises [778](#778-linked-integers) · [797](#797-applicant-list).

### 778. Linked integers

Define a generic list type and store integer values.

- **Input** An integer array, possibly empty.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **The head is also the last node** | `1`<br>`5` | `5` |
| **Several nodes** | `3`<br>`2 -1 2` | `2 -1 2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 779. List of fractions

Build a singly linked list of fractions.

- **Input** Line 1 gives n. Each of the next n lines has one value. Integers p, q representing p/q.
- **Output** Print each node on its own line in input order, or `EMPTY`. Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** The count n is between 0 and 10⁴ inclusive. −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **The fraction has a zero numerator** | `1`<br>`0 3` | `0 1` |
| **A denominator is negative** | `2`<br>`2 -4`<br>`3 5` | `-1 2`<br>`3 5` |
| One pair | `1`<br>`1 2` | `1 2` |
| Negative first | `1`<br>`-1 3` | `-1 3` |
| Proportional pairs | `2`<br>`1 2`<br>`2 4` | `1 2`<br>`1 2` |
| Zero then negative | `2`<br>`0 1`<br>`-2 3` | `0 1`<br>`-2 3` |
| Shared first field | `3`<br>`1 3`<br>`1 2`<br>`1 1` | `1 3`<br>`1 2`<br>`1 1` |
| Decreasing second field | `3`<br>`1 1`<br>`1 2`<br>`1 3` | `1 1`<br>`1 2`<br>`1 3` |
| Different denominators | `3`<br>`1 2`<br>`2 3`<br>`1 3` | `1 2`<br>`2 3`<br>`1 3` |
| Three leading zeros | `3`<br>`0 1`<br>`0 2`<br>`0 3` | `0 1`<br>`0 1`<br>`0 1` |
| Negative second field | `3`<br>`1 -2`<br>`2 3`<br>`3 5` | `-1 2`<br>`2 3`<br>`3 5` |
| Four entries | `4`<br>`2 4`<br>`3 5`<br>`5 8`<br>`6 9` | `1 2`<br>`3 5`<br>`5 8`<br>`2 3` |

### 780. List of complex numbers

Build a singly linked list of complex numbers.

- **Input** Line 1 gives n. Each of the next n lines has one value. Decimals a, b for a + bi.
- **Output** Print each node on its own line in input order, or `EMPTY`.
- **Constraints** The count n is between 0 and 10⁴ inclusive. Each component v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **Imaginary** | `1`<br>`0 1` | `0 1` |
| **Mixed parts** | `2`<br>`0 0`<br>`1 -2.5` | `0 0`<br>`1 -2.5` |
| One pair | `1`<br>`1 2` | `1 2` |
| Negative first | `1`<br>`-1 3` | `-1 3` |
| Proportional pairs | `2`<br>`1 2`<br>`2 4` | `1 2`<br>`2 4` |
| Zero then negative | `2`<br>`0 1`<br>`-2 3` | `0 1`<br>`-2 3` |
| Shared first field | `3`<br>`1 3`<br>`1 2`<br>`1 1` | `1 3`<br>`1 2`<br>`1 1` |
| Decreasing second field | `3`<br>`1 1`<br>`1 2`<br>`1 3` | `1 1`<br>`1 2`<br>`1 3` |
| Three pairs | `3`<br>`1 2`<br>`2 3`<br>`1 3` | `1 2`<br>`2 3`<br>`1 3` |
| Three leading zeros | `3`<br>`0 1`<br>`0 2`<br>`0 3` | `0 1`<br>`0 2`<br>`0 3` |
| Negative second field | `3`<br>`1 -2`<br>`2 3`<br>`3 5` | `1 -2`<br>`2 3`<br>`3 5` |
| Four entries | `4`<br>`2 4`<br>`3 5`<br>`5 8`<br>`6 9` | `2 4`<br>`3 5`<br>`5 8`<br>`6 9` |

### 781. Initialize a list

Create a fresh empty list. Apply the given number of front insertions in order.

- **Input** An integer array, possibly empty.
- **Output** Print the initial size on line 1, then the final list or `EMPTY`.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `0`<br>`EMPTY` |
| **The head is also the last node** | `1`<br>`5` | `0`<br>`5` |
| **Several nodes** | `3`<br>`2 -1 2` | `0`<br>`2 -1 2` |
| One positive entry | `1`<br>`1` | `0`<br>`1` |
| One negative entry | `1`<br>`-1` | `0`<br>`-1` |
| Two zero values | `2`<br>`0 0` | `0`<br>`0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0`<br>`0 -1 1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0`<br>`-6 -2 -4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0`<br>`5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0`<br>`3 2 1 0` |
| Decreasing | `4`<br>`9 8 7 6` | `0`<br>`6 7 8 9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0`<br>`5 0 2 -3 2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0`<br>`1000000 -1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0`<br>`28 6 4 2 1` |

### 782. Generic node

Create a single generic node with no successor.

- **Input** A text value on one line.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** 1 to 50 printable characters.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Single letter** | `X` | `X`<br>`NULL` |
| **Digit text** | `0` | `0`<br>`NULL` |
| **Two words** | `Red fox` | `Red fox`<br>`NULL` |
| One letter | `A` | `A`<br>`NULL` |
| Two letters | `AB` | `AB`<br>`NULL` |
| The input contains one digit | `1` | `1`<br>`NULL` |
| Punctuation | `Hello!` | `Hello!`<br>`NULL` |
| Space | `x y` | `x y`<br>`NULL` |
| Several spaces | `a b c` | `a b c`<br>`NULL` |
| Longest text | `ZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ` | `ZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZ`<br>`NULL` |
| Initial zeros belong to the input text | `007` | `007`<br>`NULL` |

### 783. Fraction node

Create a single fraction node with no successor.

- **Input** Integers p, q representing p/q.
- **Output** Print its stored fields in reduced form. Print the reduced numerator and positive denominator, using 0 1 for zero. On the next line print `NULL`.
- **Constraints** −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The fraction has a zero numerator** | `0 5` | `0 1`<br>`NULL` |
| **Reducible** | `-6 8` | `-3 4`<br>`NULL` |
| **Negative divisor** | `3 -4` | `-3 4`<br>`NULL` |
| Both fields equal one | `1 1` | `1 1`<br>`NULL` |
| Negative integer | `-1 1` | `-1 1`<br>`NULL` |
| Zero with a negative denominator | `0 -1` | `0 1`<br>`NULL` |
| Small positive | `1 1000000` | `1 1000000`<br>`NULL` |
| Top numerator bound | `1000000 1` | `1000000 1`<br>`NULL` |
| Both fields are negative | `-2 -4` | `1 2`<br>`NULL` |
| Reducible with negative denominator | `12 -18` | `-2 3`<br>`NULL` |
| Proper fraction | `2 3` | `2 3`<br>`NULL` |
| Equal parts | `8 8` | `1 1`<br>`NULL` |
| Zero reducible | `0 10` | `0 1`<br>`NULL` |
| Both fields at their lower limit | `-1000000 -1000000` | `1 1`<br>`NULL` |

### L01. Insert at the front

Insert x at the front of the list.

- **Input** An integer array, possibly empty. The last line gives integer x.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty list** | `0`<br>`7` | `7` |
| **The same value occurs more than once** | `1`<br>`5`<br>`5` | `5 5` |
| **Positive and negative values occur together** | `2`<br>`2 -3`<br>`0` | `0 2 -3` |
| 1 original nodes | `1`<br>`0`<br>`2` | `2 0` |
| 2 original nodes | `2`<br>`0 1`<br>`1` | `1 0 1` |
| 3 original nodes | `3`<br>`2 1 0`<br>`0` | `0 2 1 0` |
| 4 original nodes | `4`<br>`0 1 2 3`<br>`-1` | `-1 0 1 2 3` |
| 5 original nodes | `5`<br>`4 3 2 1 0`<br>`-2` | `-2 4 3 2 1 0` |
| 6 original nodes | `6`<br>`0 1 2 3 4 5`<br>`-3` | `-3 0 1 2 3 4 5` |
| 7 original nodes | `7`<br>`6 5 4 3 2 1 0`<br>`-4` | `-4 6 5 4 3 2 1 0` |
| 8 original nodes | `8`<br>`0 1 2 3 4 5 6 7`<br>`-5` | `-5 0 1 2 3 4 5 6 7` |

### 784. Traverse the list

Traverse the nodes from head to tail.

- **Input** An integer array, possibly empty.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **The head is also the last node** | `1`<br>`5` | `5` |
| **Several nodes** | `3`<br>`2 -1 2` | `2 -1 2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 785. List of fractions

Print a singly linked list of fractions.

- **Input** Line 1 gives n. Each of the next n lines has one value. Integers p, q representing p/q.
- **Output** Print each node on its own line in input order, or `EMPTY`. Print the reduced numerator and positive denominator, using 0 1 for zero.
- **Constraints** The count n is between 0 and 10⁴ inclusive. −10⁶ ≤ p, q ≤ 10⁶, q ≠ 0.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **One fraction** | `1`<br>`1 2` | `1 2` |
| **Signs and reduction** | `2`<br>`2 4`<br>`1 -2` | `1 2`<br>`-1 2` |
| Negative first | `1`<br>`-1 3` | `-1 3` |
| Proportional pairs | `2`<br>`1 2`<br>`2 4` | `1 2`<br>`1 2` |
| Zero then negative | `2`<br>`0 1`<br>`-2 3` | `0 1`<br>`-2 3` |
| Shared first field | `3`<br>`1 3`<br>`1 2`<br>`1 1` | `1 3`<br>`1 2`<br>`1 1` |
| Decreasing second field | `3`<br>`1 1`<br>`1 2`<br>`1 3` | `1 1`<br>`1 2`<br>`1 3` |
| Different denominators | `3`<br>`1 2`<br>`2 3`<br>`1 3` | `1 2`<br>`2 3`<br>`1 3` |
| Three leading zeros | `3`<br>`0 1`<br>`0 2`<br>`0 3` | `0 1`<br>`0 1`<br>`0 1` |
| Negative second field | `3`<br>`1 -2`<br>`2 3`<br>`3 5` | `-1 2`<br>`2 3`<br>`3 5` |
| Four entries | `4`<br>`2 4`<br>`3 5`<br>`5 8`<br>`6 9` | `1 2`<br>`3 5`<br>`5 8`<br>`2 3` |

### 786. Read a linked list

Read integer values into a generic linked list.

- **Input** An integer array, possibly empty.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **The head is also the last node** | `1`<br>`5` | `5` |
| **Several nodes** | `3`<br>`2 -1 2` | `2 -1 2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 787. List and total

Build a linked list, display it and add its values.

- **Input** An integer array, possibly empty.
- **Output** Print the list or `EMPTY` on line 1, then the sum on line 2.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY`<br>`0` |
| **The head is also the last node** | `1`<br>`5` | `5`<br>`5` |
| **Several nodes** | `3`<br>`2 -1 2` | `2 -1 2`<br>`3` |
| One positive entry | `1`<br>`1` | `1`<br>`1` |
| One negative entry | `1`<br>`-1` | `-1`<br>`-1` |
| Two zero values | `2`<br>`0 0` | `0 0`<br>`0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0`<br>`0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6`<br>`-12` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5`<br>`15` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3`<br>`6` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6`<br>`30` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5`<br>`6` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000`<br>`0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28`<br>`41` |

### 788. Empty list

Is the given linked list empty?

- **Input** An integer array, possibly empty.
- **Output** Print 1 for yes and 0 for no.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `1` |
| **The head is also the last node** | `1`<br>`5` | `0` |
| **Several nodes** | `3`<br>`2 -1 2` | `0` |
| One positive entry | `1`<br>`1` | `0` |
| One negative entry | `1`<br>`-1` | `0` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `0` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `0` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0` |
| Decreasing | `4`<br>`9 8 7 6` | `0` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `0` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `0` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `0` |

### 789. Insert at the end

Insert x at the end of the list.

- **Input** An integer array, possibly empty. The last line gives integer x.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty list** | `0`<br>`7` | `7` |
| **The same value occurs more than once** | `1`<br>`5`<br>`5` | `5 5` |
| **Positive and negative values occur together** | `2`<br>`2 -3`<br>`0` | `2 -3 0` |
| 1 original nodes | `1`<br>`0`<br>`2` | `0 2` |
| 2 original nodes | `2`<br>`0 1`<br>`1` | `0 1 1` |
| 3 original nodes | `3`<br>`2 1 0`<br>`0` | `2 1 0 0` |
| 4 original nodes | `4`<br>`0 1 2 3`<br>`-1` | `0 1 2 3 -1` |
| 5 original nodes | `5`<br>`4 3 2 1 0`<br>`-2` | `4 3 2 1 0 -2` |
| 6 original nodes | `6`<br>`0 1 2 3 4 5`<br>`-3` | `0 1 2 3 4 5 -3` |
| 7 original nodes | `7`<br>`6 5 4 3 2 1 0`<br>`-4` | `6 5 4 3 2 1 0 -4` |
| 8 original nodes | `8`<br>`0 1 2 3 4 5 6 7`<br>`-5` | `0 1 2 3 4 5 6 7 -5` |

### 790. Insert after a node

Insert x after node k.

- **Input** One integer array A. The last line gives integers k, x.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. 1 ≤ k ≤ n. −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list contains exactly one node** | `1`<br>`5`<br>`1 0` | `5 0` |
| **Last node** | `2`<br>`1 2`<br>`2 9` | `1 2 9` |
| **The same value occurs more than once** | `3`<br>`1 2 2`<br>`2 -1` | `1 2 -1 2` |
| 1 original nodes | `1`<br>`0`<br>`1 2` | `0 2` |
| 2 original nodes | `2`<br>`0 1`<br>`2 1` | `0 1 1` |
| 3 original nodes | `3`<br>`2 1 0`<br>`1 0` | `2 0 1 0` |
| 4 original nodes | `4`<br>`0 1 2 3`<br>`4 -1` | `0 1 2 3 -1` |
| 5 original nodes | `5`<br>`4 3 2 1 0`<br>`1 -2` | `4 -2 3 2 1 0` |
| 6 original nodes | `6`<br>`0 1 2 3 4 5`<br>`6 -3` | `0 1 2 3 4 5 -3` |
| 7 original nodes | `7`<br>`6 5 4 3 2 1 0`<br>`1 -4` | `6 -4 5 4 3 2 1 0` |
| 8 original nodes | `8`<br>`0 1 2 3 4 5 6 7`<br>`8 -5` | `0 1 2 3 4 5 6 7 -5` |

### 791. Insert before a node

Insert x before node k.

- **Input** One integer array A. The last line gives integers k, x.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶. 1 ≤ k ≤ n. −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list contains exactly one node** | `1`<br>`5`<br>`1 0` | `0 5` |
| **Last node** | `2`<br>`1 2`<br>`2 9` | `1 9 2` |
| **The same value occurs more than once** | `3`<br>`1 2 2`<br>`2 -1` | `1 -1 2 2` |
| 1 original nodes | `1`<br>`0`<br>`1 2` | `2 0` |
| 2 original nodes | `2`<br>`0 1`<br>`2 1` | `0 1 1` |
| 3 original nodes | `3`<br>`2 1 0`<br>`1 0` | `0 2 1 0` |
| 4 original nodes | `4`<br>`0 1 2 3`<br>`4 -1` | `0 1 2 -1 3` |
| 5 original nodes | `5`<br>`4 3 2 1 0`<br>`1 -2` | `-2 4 3 2 1 0` |
| 6 original nodes | `6`<br>`0 1 2 3 4 5`<br>`6 -3` | `0 1 2 3 4 -3 5` |
| 7 original nodes | `7`<br>`6 5 4 3 2 1 0`<br>`1 -4` | `-4 6 5 4 3 2 1 0` |
| 8 original nodes | `8`<br>`0 1 2 3 4 5 6 7`<br>`8 -5` | `0 1 2 3 4 5 6 -5 7` |

### 792. Remove the head

Remove the first node if the list is nonempty.

- **Input** An integer array, possibly empty.
- **Output** Print the removed value or `NONE`, then the remaining list or `EMPTY` on a new line.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `NONE`<br>`EMPTY` |
| **The head is also the last node** | `1`<br>`5` | `5`<br>`EMPTY` |
| **Several nodes** | `3`<br>`2 -1 2` | `2`<br>`-1 2` |
| One positive entry | `1`<br>`1` | `1`<br>`EMPTY` |
| One negative entry | `1`<br>`-1` | `-1`<br>`EMPTY` |
| Two zero values | `2`<br>`0 0` | `0`<br>`0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1`<br>`-1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4`<br>`-2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5`<br>`5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0`<br>`1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9`<br>`8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2`<br>`-3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000`<br>`1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1`<br>`2 4 6 28` |

### 793. Linked integers

Declare and populate a singly linked list of integers.

- **Input** An integer array, possibly empty.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **The head is also the last node** | `1`<br>`5` | `5` |
| **Several nodes** | `3`<br>`2 -1 2` | `2 -1 2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### 794. Linked decimals

Declare and populate a singly linked list of decimals.

- **Input** A decimal array, possibly empty.
- **Output** Print the linked values in order, or `EMPTY`.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **The head is also the last node** | `1`<br>`1.5` | `1.5` |
| **Positive and negative values occur together** | `3`<br>`-1.5 0 2.2` | `-1.5 0 2.2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-10000 10000` | `-10000 10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-3.75 0 0.5 0.5` |

### 795. List of plane points

Build a singly linked list of plane points.

- **Input** Line 1 gives n. Each of the next n lines has one value. Decimal coordinates x, y.
- **Output** Print each node on its own line in input order, or `EMPTY`.
- **Constraints** The count n is between 0 and 10⁴ inclusive. Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **All coordinates are zero** | `1`<br>`0 0` | `0 0` |
| **Mixed coordinates** | `2`<br>`1.5 0`<br>`-2 -1` | `1.5 0`<br>`-2 -1` |
| One pair | `1`<br>`1 2` | `1 2` |
| Negative first | `1`<br>`-1 3` | `-1 3` |
| Proportional pairs | `2`<br>`1 2`<br>`2 4` | `1 2`<br>`2 4` |
| Zero then negative | `2`<br>`0 1`<br>`-2 3` | `0 1`<br>`-2 3` |
| Shared first field | `3`<br>`1 3`<br>`1 2`<br>`1 1` | `1 3`<br>`1 2`<br>`1 1` |
| Decreasing second field | `3`<br>`1 1`<br>`1 2`<br>`1 3` | `1 1`<br>`1 2`<br>`1 3` |
| Three pairs | `3`<br>`1 2`<br>`2 3`<br>`1 3` | `1 2`<br>`2 3`<br>`1 3` |
| Three leading zeros | `3`<br>`0 1`<br>`0 2`<br>`0 3` | `0 1`<br>`0 2`<br>`0 3` |
| Negative second field | `3`<br>`1 -2`<br>`2 3`<br>`3 5` | `1 -2`<br>`2 3`<br>`3 5` |
| Four entries | `4`<br>`2 4`<br>`3 5`<br>`5 8`<br>`6 9` | `2 4`<br>`3 5`<br>`5 8`<br>`6 9` |

### 796. Student list

Store student records in a singly linked list.

- **Input** Count n followed by n separate records containing name, integer marks for math and literature. The fourth field is the supplied mean.
- **Output** Print one record per line in order, or `EMPTY`.
- **Constraints** The count n is between 0 and 10⁴ inclusive. Name up to 30 characters, both marks in [0, 10]. Supplied results are exact.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **The class has one student** | `1`<br>`An;0;0;0` | `An;0;0;0` |
| **Two student records in input order** | `2`<br>`Le Mai;8;9;8.5`<br>`Hoa;10;10;10` | `Le Mai;8;9;8.5`<br>`Hoa;10;10;10` |
| Mean 0.5 | `1`<br>`Bo;1;0;0.5` | `Bo;1;0;0.5` |
| Mean 1.5 | `2`<br>`Cy;2;1;1.5`<br>`DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5` | `Cy;2;1;1.5`<br>`DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5` |
| Mean 2.5 | `1`<br>`DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5` | `DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5` |
| Mean 3.5 | `2`<br>`E;4;3;3.5`<br>`Fin;5;4;4.5` | `E;4;3;3.5`<br>`Fin;5;4;4.5` |
| Mean 4.5 | `1`<br>`Fin;5;4;4.5` | `Fin;5;4;4.5` |
| Mean 5.5 | `2`<br>`G;6;5;5.5`<br>`Ho;7;6;6.5` | `G;6;5;5.5`<br>`Ho;7;6;6.5` |
| Mean 6.5 | `1`<br>`Ho;7;6;6.5` | `Ho;7;6;6.5` |
| Mean 7.5 | `2`<br>`Ina;8;7;7.5`<br>`J;9;8;8.5` | `Ina;8;7;7.5`<br>`J;9;8;8.5` |

### 797. Applicant list

Store applicant records in a singly linked list.

- **Input** Count n followed by n separate records containing ID, name, decimal math, physics and chemistry marks. The sixth field is the supplied total.
- **Output** Print one record per line in order, or `EMPTY`.
- **Constraints** The count n is between 0 and 10⁴ inclusive. ID up to 5 characters, name up to 30, each mark in [0, 10]. Supplied results are exact.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **One applicant** | `1`<br>`A;An;0;0;0;0` | `A;An;0;0;0;0` |
| **Two applicants** | `2`<br>`T1;Mai Anh;7.5;8;9;24.5`<br>`X1234;Giang;10;10;10;30` | `T1;Mai Anh;7.5;8;9;24.5`<br>`X1234;Giang;10;10;10;30` |
| Total 10 | `1`<br>`R1;Mai Anh;1;0;9;10` | `R1;Mai Anh;1;0;9;10` |
| Total 11 | `2`<br>`R2;Giang;2;1;8;11`<br>`R3;An;3;2;7;12` | `R2;Giang;2;1;8;11`<br>`R3;An;3;2;7;12` |
| Total 12 | `1`<br>`R3;An;3;2;7;12` | `R3;An;3;2;7;12` |
| Total 13 | `2`<br>`R4;Mai Anh;4;3;6;13`<br>`R5;Giang;5;4;5;14` | `R4;Mai Anh;4;3;6;13`<br>`R5;Giang;5;4;5;14` |
| Total 14 | `1`<br>`R5;Giang;5;4;5;14` | `R5;Giang;5;4;5;14` |
| Total 15 | `2`<br>`R6;An;6;5;4;15`<br>`R7;Mai Anh;7;6;3;16` | `R6;An;6;5;4;15`<br>`R7;Mai Anh;7;6;3;16` |
| Total 16 | `1`<br>`R7;Mai Anh;7;6;3;16` | `R7;Mai Anh;7;6;3;16` |
| Total 17 | `2`<br>`R8;Giang;8;7;2;17`<br>`R9;An;9;8;1;18` | `R8;Giang;8;7;2;17`<br>`R9;An;9;8;1;18` |

### 798. Room list

Store room records in a singly linked list.

- **Input** Count n followed by n separate records containing room ID, name, decimal rate, integer bed count, occupancy flag.
- **Output** Print one record per line in order, or `EMPTY`.
- **Constraints** The count n is between 0 and 10⁴ inclusive. ID up to 5 characters, name up to 30. Rate in [0, 10⁹], 1 to 100 beds, flag 0 for free or 1 for occupied.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The list initially contains no nodes** | `0` | `EMPTY` |
| **One room** | `1`<br>`R;A;0;1;0` | `R;A;0;1;0` |
| **Two rooms** | `2`<br>`A12;Twin;25.5;2;1`<br>`R1234;Hall;400;100;0` | `A12;Twin;25.5;2;1`<br>`R1234;Hall;400;100;0` |
| Beds 1 | `1`<br>`R1;Twin;25.5;1;1` | `R1;Twin;25.5;1;1` |
| Beds 2 | `2`<br>`R2;Hall;400;2;0`<br>`R3;A;0;3;1` | `R2;Hall;400;2;0`<br>`R3;A;0;3;1` |
| Beds 3 | `1`<br>`R3;A;0;3;1` | `R3;A;0;3;1` |
| Beds 4 | `2`<br>`R4;Twin;25.5;4;0`<br>`R5;Hall;400;5;1` | `R4;Twin;25.5;4;0`<br>`R5;Hall;400;5;1` |
| Beds 5 | `1`<br>`R5;Hall;400;5;1` | `R5;Hall;400;5;1` |
| Beds 6 | `2`<br>`R6;A;0;6;0`<br>`R7;Twin;25.5;7;1` | `R6;A;0;6;0`<br>`R7;Twin;25.5;7;1` |
| Beds 7 | `1`<br>`R7;Twin;25.5;7;1` | `R7;Twin;25.5;7;1` |
| Beds 8 | `2`<br>`R8;Hall;400;8;0`<br>`R9;A;0;9;1` | `R8;Hall;400;8;0`<br>`R9;A;0;9;1` |

### 799. Complex node

Create a single complex node with no successor.

- **Input** Decimals a, b for a + bi.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** Each component v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0 0` | `0 0`<br>`NULL` |
| **Imaginary** | `0 -2` | `0 -2`<br>`NULL` |
| **Mixed parts** | `1.5 3` | `1.5 3`<br>`NULL` |
| Positive pair | `1 1` | `1 1`<br>`NULL` |
| Negative first | `-1 1` | `-1 1`<br>`NULL` |
| Both negative | `-1 -1` | `-1 -1`<br>`NULL` |
| Negative second | `1 -1` | `1 -1`<br>`NULL` |
| Vertical axis | `0 4` | `0 4`<br>`NULL` |
| Horizontal axis | `5 0` | `5 0`<br>`NULL` |
| Hundredths | `0.01 -0.01` | `0.01 -0.01`<br>`NULL` |
| Boundary coordinates | `-1000 1000` | `-1000 1000`<br>`NULL` |
| Decimal pair | `3.5 2.75` | `3.5 2.75`<br>`NULL` |

### 800. Integer node

Create a single integer node with no successor.

- **Input** One integer n.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** −10⁹ ≤ n ≤ 10⁹.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero input** | `0` | `0`<br>`NULL` |
| **Negative integer** | `-1` | `-1`<br>`NULL` |
| **Positive integer** | `1000000000` | `1000000000`<br>`NULL` |
| Negative integer | `-1000000000` | `-1000000000`<br>`NULL` |
| Negative integer | `-100` | `-100`<br>`NULL` |
| Positive integer | `1` | `1`<br>`NULL` |
| Positive integer | `2` | `2`<br>`NULL` |
| Positive integer | `10` | `10`<br>`NULL` |
| Positive integer | `21` | `21`<br>`NULL` |
| Positive integer | `22` | `22`<br>`NULL` |
| Positive integer | `1000` | `1000`<br>`NULL` |

### 801. Decimal node

Create a single decimal node with no successor.

- **Input** One decimal x.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** −10⁶ ≤ x ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero input** | `0` | `0`<br>`NULL` |
| **Negative decimal** | `-1.25` | `-1.25`<br>`NULL` |
| **Positive integer** | `1000000` | `1000000`<br>`NULL` |
| Negative integer | `-1000000` | `-1000000`<br>`NULL` |
| Positive integer | `1` | `1`<br>`NULL` |
| Negative integer | `-1` | `-1`<br>`NULL` |
| Negative decimal | `-0.01` | `-0.01`<br>`NULL` |
| Positive decimal | `0.01` | `0.01`<br>`NULL` |
| Positive decimal | `2.5` | `2.5`<br>`NULL` |
| Positive integer | `100` | `100`<br>`NULL` |
| Positive decimal | `0.5` | `0.5`<br>`NULL` |

### 802. Point node

Create a single point node with no successor.

- **Input** Decimal coordinates x, y.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All coordinates are zero** | `0 0` | `0 0`<br>`NULL` |
| **On an axis** | `-2 0` | `-2 0`<br>`NULL` |
| **Fractional coordinate** | `1.5 -3` | `1.5 -3`<br>`NULL` |
| Positive pair | `1 1` | `1 1`<br>`NULL` |
| Negative first | `-1 1` | `-1 1`<br>`NULL` |
| Both negative | `-1 -1` | `-1 -1`<br>`NULL` |
| Negative second | `1 -1` | `1 -1`<br>`NULL` |
| Vertical axis | `0 4` | `0 4`<br>`NULL` |
| Horizontal axis | `5 0` | `5 0`<br>`NULL` |
| Hundredths | `0.01 -0.01` | `0.01 -0.01`<br>`NULL` |
| Boundary coordinates | `-1000 1000` | `-1000 1000`<br>`NULL` |
| Decimal pair | `3.5 2.75` | `3.5 2.75`<br>`NULL` |

### 803. Student node

Store one student record in a node without a successor.

- **Input** One record containing name, integer marks for math and literature. The fourth field is the supplied mean.
- **Output** Print the stored record and then `NULL` on a new line.
- **Constraints** Name up to 30 characters, both marks in [0, 10]. Supplied results are exact.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All zero** | `An;0;0;0` | `An;0;0;0`<br>`NULL` |
| **Half mark** | `Le Mai;8;9;8.5` | `Le Mai;8;9;8.5`<br>`NULL` |
| **All marks are at the upper limit** | `Hoa;10;10;10` | `Hoa;10;10;10`<br>`NULL` |
| Mean 0.5 | `Bo;1;0;0.5` | `Bo;1;0;0.5`<br>`NULL` |
| Mean 1.5 | `Cy;2;1;1.5` | `Cy;2;1;1.5`<br>`NULL` |
| Mean 2.5 | `DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5` | `DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5`<br>`NULL` |
| Mean 3.5 | `E;4;3;3.5` | `E;4;3;3.5`<br>`NULL` |
| Mean 4.5 | `Fin;5;4;4.5` | `Fin;5;4;4.5`<br>`NULL` |
| Mean 5.5 | `G;6;5;5.5` | `G;6;5;5.5`<br>`NULL` |
| Mean 6.5 | `Ho;7;6;6.5` | `Ho;7;6;6.5`<br>`NULL` |
| Mean 7.5 | `Ina;8;7;7.5` | `Ina;8;7;7.5`<br>`NULL` |
| Mean 8.5 | `J;9;8;8.5` | `J;9;8;8.5`<br>`NULL` |

### 804. Applicant node

Store one applicant record in a node without a successor.

- **Input** One record containing ID, name, decimal math, physics and chemistry marks. The sixth field is the supplied total.
- **Output** Print the stored record and then `NULL` on a new line.
- **Constraints** ID up to 5 characters, name up to 30, each mark in [0, 10]. Supplied results are exact.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All zero** | `A;An;0;0;0;0` | `A;An;0;0;0;0`<br>`NULL` |
| **Decimal mark** | `T1;Mai Anh;7.5;8;9;24.5` | `T1;Mai Anh;7.5;8;9;24.5`<br>`NULL` |
| **All marks are at the upper limit** | `X1234;Giang;10;10;10;30` | `X1234;Giang;10;10;10;30`<br>`NULL` |
| Total 10 | `R1;Mai Anh;1;0;9;10` | `R1;Mai Anh;1;0;9;10`<br>`NULL` |
| Total 11 | `R2;Giang;2;1;8;11` | `R2;Giang;2;1;8;11`<br>`NULL` |
| Total 12 | `R3;An;3;2;7;12` | `R3;An;3;2;7;12`<br>`NULL` |
| Total 13 | `R4;Mai Anh;4;3;6;13` | `R4;Mai Anh;4;3;6;13`<br>`NULL` |
| Total 14 | `R5;Giang;5;4;5;14` | `R5;Giang;5;4;5;14`<br>`NULL` |
| Total 15 | `R6;An;6;5;4;15` | `R6;An;6;5;4;15`<br>`NULL` |
| Total 16 | `R7;Mai Anh;7;6;3;16` | `R7;Mai Anh;7;6;3;16`<br>`NULL` |
| Total 17 | `R8;Giang;8;7;2;17` | `R8;Giang;8;7;2;17`<br>`NULL` |
| Total 18 | `R9;An;9;8;1;18` | `R9;An;9;8;1;18`<br>`NULL` |

### 805. Room node

Store one room record in a node without a successor.

- **Input** One record containing room ID, name, decimal rate, integer bed count, occupancy flag.
- **Output** Print the stored record and then `NULL` on a new line.
- **Constraints** ID up to 5 characters, name up to 30. Rate in [0, 10⁹], 1 to 100 beds, flag 0 for free or 1 for occupied.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Free room** | `R;A;0;1;0` | `R;A;0;1;0`<br>`NULL` |
| **Occupied** | `A12;Twin;25.5;2;1` | `A12;Twin;25.5;2;1`<br>`NULL` |
| **Maximum beds** | `R1234;Hall;400;100;0` | `R1234;Hall;400;100;0`<br>`NULL` |
| Beds 1 | `R1;Twin;25.5;1;1` | `R1;Twin;25.5;1;1`<br>`NULL` |
| Beds 2 | `R2;Hall;400;2;0` | `R2;Hall;400;2;0`<br>`NULL` |
| Beds 3 | `R3;A;0;3;1` | `R3;A;0;3;1`<br>`NULL` |
| Beds 4 | `R4;Twin;25.5;4;0` | `R4;Twin;25.5;4;0`<br>`NULL` |
| Beds 5 | `R5;Hall;400;5;1` | `R5;Hall;400;5;1`<br>`NULL` |
| Beds 6 | `R6;A;0;6;0` | `R6;A;0;6;0`<br>`NULL` |
| Beds 7 | `R7;Twin;25.5;7;1` | `R7;Twin;25.5;7;1`<br>`NULL` |
| Beds 8 | `R8;Hall;400;8;0` | `R8;Hall;400;8;0`<br>`NULL` |
| Beds 9 | `R9;A;0;9;1` | `R9;A;0;9;1`<br>`NULL` |

### 806. Circle node

Create a single circle node with no successor.

- **Input** Decimals x, y, r for center and radius.
- **Output** Print its stored fields in input order. On the next line print `NULL`.
- **Constraints** Each coordinate v satisfies −1000 ≤ v ≤ 1000. Each radius r satisfies 0 < r ≤ 1000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Unit circle** | `0 0 1` | `0 0 1`<br>`NULL` |
| **The center is away from the origin** | `-1 3 2` | `-1 3 2`<br>`NULL` |
| **Small radius** | `1.5 -2 0.5` | `1.5 -2 0.5`<br>`NULL` |
| Radius 0.01 | `0 0 0.01` | `0 0 0.01`<br>`NULL` |
| Radius 1 | `1 1 1` | `1 1 1`<br>`NULL` |
| Radius 2 | `-1 1 2` | `-1 1 2`<br>`NULL` |
| Radius 3 | `-1 -1 3` | `-1 -1 3`<br>`NULL` |
| Radius 4 | `1 -1 4` | `1 -1 4`<br>`NULL` |
| Radius 1000 | `0 4 1000` | `0 4 1000`<br>`NULL` |
| Radius 0.5 | `5 0 0.5` | `5 0 0.5`<br>`NULL` |
| Radius 3.25 | `0.01 -0.01 3.25` | `0.01 -0.01 3.25`<br>`NULL` |
| Radius 5 | `-1000 1000 5` | `-1000 1000 5`<br>`NULL` |
| Radius 10 | `3.5 2.75 10` | `3.5 2.75 10`<br>`NULL` |

## Unit 13. String functions

[Contents](#contents) · [Conventions](#conventions)

**Strings.** The tasks use ASCII text. Preserve case, punctuation and spaces unless a change is requested. A line terminator is never part of the string. The text conversion exercises specify their own number formats.

In these exercises n denotes the number of characters. Spaces between words count individually.

### S01. STRLEN

Count every character, including spaces.

- **Input** One ASCII string on a single line.
- **Output** Print the count.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The string contains a single character** | `a` | `1` |
| **Space** | `a b` | `3` |
| **Punctuation** | `Hello, 42!` | `10` |
| One uppercase | `Z` | `1` |
| One lowercase | `z` | `1` |
| The only character is a digit | `9` | `1` |
| Punctuation | `!` | `1` |
| Space | `A B` | `3` |
| Uppercase and lowercase letters | `abc ABC` | `7` |
| Hyphen and digits | `Mixed-Case 42` | `13` |
| The text reads the same in both directions | `aba` | `3` |
| Two spaces occur in a row | `a  b` | `4` |
| Letters and digits | `aZ09` | `4` |

### S02. STRCPY

Copy the source string without changing its contents.

- **Input** One ASCII string on a single line.
- **Output** Print the copy.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The string contains a single character** | `a` | `a` |
| **Space** | `a b` | `a b` |
| **Punctuation** | `Hello, 42!` | `Hello, 42!` |
| One uppercase | `Z` | `Z` |
| One lowercase | `z` | `z` |
| The only character is a digit | `9` | `9` |
| Punctuation | `!` | `!` |
| Space | `A B` | `A B` |
| Uppercase and lowercase letters | `abc ABC` | `abc ABC` |
| Hyphen and digits | `Mixed-Case 42` | `Mixed-Case 42` |
| The text reads the same in both directions | `aba` | `aba` |
| Two spaces occur in a row | `a  b` | `a  b` |
| Letters and digits | `aZ09` | `aZ09` |

### S03. STRCMP

Compare the two strings lexicographically by ASCII code.

- **Input** Two ASCII strings on separate lines.
- **Output** Print −1, 0 or 1 for less than, equal or greater than.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Different case** | `Z`<br>`a` | `-1` |
| **Equal** | `cat`<br>`cat` | `0` |
| **First string longer** | `cats`<br>`cat` | `1` |
| Equal | `x`<br>`x` | `0` |
| Case only | `z`<br>`Z` | `1` |
| Case and order | `A`<br>`z` | `-1` |
| Shorter first | `a`<br>`ab` | `-1` |
| Longer first | `ab`<br>`a` | `1` |
| Disjoint | `aa`<br>`bb` | `-1` |
| Digits | `123`<br>`12` | `1` |
| Repeated text | `abc abc`<br>`bc` | `-1` |
| Punctuation | `Look!`<br>`!` | `1` |
| Final word | `one two`<br>`two` | `-1` |

### S04. STRICMP

Compare lexicographically after ignoring letter case.

- **Input** Two ASCII strings on separate lines.
- **Output** Print −1, 0 or 1 for less than, equal or greater than.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Only capitalization differs** | `Alpha`<br>`alpha` | `0` |
| **Prefix** | `a`<br>`AB` | `-1` |
| **Greater first letter** | `Z`<br>`b` | `1` |
| Equal | `x`<br>`x` | `0` |
| Only capitalization differs | `z`<br>`Z` | `0` |
| Case and order | `A`<br>`z` | `-1` |
| Shorter first | `a`<br>`ab` | `-1` |
| Longer first | `ab`<br>`a` | `1` |
| Disjoint | `aa`<br>`bb` | `-1` |
| Digits | `123`<br>`12` | `1` |
| Repeated text | `abc abc`<br>`bc` | `-1` |
| Punctuation | `Look!`<br>`!` | `1` |
| Final word | `one two`<br>`two` | `-1` |

### S05. STRCAT

Join the first string directly to the second.

- **Input** Two ASCII strings on separate lines.
- **Output** Print the combined string without a separator.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **One character each** | `a`<br>`b` | `ab` |
| **Embedded space** | `Hello there`<br>`!` | `Hello there!` |
| **Punctuation** | `123`<br>`!` | `123!` |
| Equal | `x`<br>`x` | `xx` |
| Case only | `z`<br>`Z` | `zZ` |
| Case and order | `A`<br>`z` | `Az` |
| Shorter first | `a`<br>`ab` | `aab` |
| Longer first | `ab`<br>`a` | `aba` |
| Disjoint | `aa`<br>`bb` | `aabb` |
| Digits | `123`<br>`12` | `12312` |
| Repeated text | `abc abc`<br>`bc` | `abc abcbc` |
| Punctuation | `Look!`<br>`!` | `Look!!` |
| Final word | `one two`<br>`two` | `one twotwo` |

### S06. STRLWR

Convert uppercase letters to lowercase. Preserve all other characters.

- **Input** One ASCII string on a single line.
- **Output** Print the converted string.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All uppercase** | `ABC` | `abc` |
| **All lowercase** | `abc` | `abc` |
| **Mixed** | `Go 2!` | `go 2!` |
| One uppercase | `Z` | `z` |
| One lowercase | `z` | `z` |
| The only character is a digit | `9` | `9` |
| Punctuation | `!` | `!` |
| Space | `A B` | `a b` |
| Uppercase and lowercase letters | `abc ABC` | `abc abc` |
| Hyphen and digits | `Mixed-Case 42` | `mixed-case 42` |
| The text reads the same in both directions | `aba` | `aba` |
| Two spaces occur in a row | `a  b` | `a  b` |
| Letters and digits | `aZ09` | `az09` |

### S07. STRUPR

Convert lowercase letters to uppercase. Preserve all other characters.

- **Input** One ASCII string on a single line.
- **Output** Print the converted string.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **All lowercase** | `abc` | `ABC` |
| **All uppercase** | `ABC` | `ABC` |
| **Mixed** | `Go 2!` | `GO 2!` |
| One uppercase | `Z` | `Z` |
| One lowercase | `z` | `Z` |
| The only character is a digit | `9` | `9` |
| Punctuation | `!` | `!` |
| Space | `A B` | `A B` |
| Uppercase and lowercase letters | `abc ABC` | `ABC ABC` |
| Hyphen and digits | `Mixed-Case 42` | `MIXED-CASE 42` |
| The text reads the same in both directions | `aba` | `ABA` |
| Two spaces occur in a row | `a  b` | `A  B` |
| Letters and digits | `aZ09` | `AZ09` |

### S08. SUBSTR

Extract up to k characters starting at position p. Stop at the end.

- **Input** One ASCII string on a single line. Line 2 gives integers p, k.
- **Output** Print that substring, or `EMPTY`.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces. 1 ≤ p ≤ n + 1, 0 ≤ k ≤ 1000, where n is the string length.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No characters were requested** | `abc`<br>`1 0` | `EMPTY` |
| **Past the end** | `abc`<br>`4 1` | `EMPTY` |
| **Truncation** | `abc`<br>`2 9` | `bc` |
| Only one entry is present | `a`<br>`1 1` | `a` |
| Past end | `a`<br>`1 2` | `a` |
| Every character is included | `abc`<br>`1 3` | `abc` |
| Only the final character is requested | `abc`<br>`3 1` | `c` |
| Middle letter | `abc`<br>`2 1` | `b` |
| A space counts as a character | `a b`<br>`1 3` | `a b` |
| Final block | `abcdef`<br>`4 3` | `def` |
| Maximum request | `abcdef`<br>`1 1000` | `abcdef` |

### S09. STRSTR

Find the first exact occurrence of the second string inside the first.

- **Input** Two ASCII strings on separate lines.
- **Output** Print its starting position, or −1 if absent.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Entire text** | `aba`<br>`aba` | `1` |
| **Overlapping** | `banana`<br>`ana` | `2` |
| **Pattern longer** | `a`<br>`ab` | `-1` |
| Equal | `x`<br>`x` | `1` |
| Case only | `z`<br>`Z` | `-1` |
| Case and order | `A`<br>`z` | `-1` |
| Longer first | `ab`<br>`a` | `1` |
| Disjoint | `aa`<br>`bb` | `-1` |
| Digits | `123`<br>`12` | `1` |
| Repeated text | `abc abc`<br>`bc` | `2` |
| Punctuation | `Look!`<br>`!` | `5` |
| Final word | `one two`<br>`two` | `5` |
| Repeated partial prefixes | `ababababac`<br>`ababac` | `5` |
| Overlapping prefix and suffix | `aaaaab`<br>`aaab` | `3` |
| Pattern includes a space | `a b c`<br>`b c` | `3` |

### S10. STRREV

Reverse every character of the string.

- **Input** One ASCII string on a single line.
- **Output** Print the reversed string.
- **Constraints** Each string has 1 to 1000 printable ASCII characters, with no leading or trailing spaces.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Single character** | `q` | `q` |
| **The text reads the same in both directions** | `aba` | `aba` |
| **Space and digits** | `ab 12` | `21 ba` |
| One uppercase | `Z` | `Z` |
| One lowercase | `z` | `z` |
| The only character is a digit | `9` | `9` |
| Punctuation | `!` | `!` |
| Space | `A B` | `B A` |
| Uppercase and lowercase letters | `abc ABC` | `CBA cba` |
| Hyphen and digits | `Mixed-Case 42` | `24 esaC-dexiM` |
| Two spaces occur in a row | `a  b` | `b  a` |
| Letters and digits | `aZ09` | `90Za` |

### S11. ATOI

Interpret a signed base-ten digit string as an integer.

- **Input** One ASCII string on a single line.
- **Output** Print the integer with no leading zeros or plus sign.
- **Constraints** Optional leading sign followed by 1 to 18 digits.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The signed text represents zero** | `-000` | `0` |
| **Initial zeros belong to the input text** | `+0042` | `42` |
| **Negative** | `-19` | `-19` |
| Zero | `0` | `0` |
| Plus sign | `+1` | `1` |
| Minus sign | `-1` | `-1` |
| Padded | `00004` | `4` |
| A plus sign precedes leading zeros | `+0002` | `2` |
| A minus sign precedes leading zeros | `-0001` | `-1` |
| Six digits | `123456` | `123456` |
| Negative limit for six digits | `-999999` | `-999999` |
| Positive six digits | `+999999` | `999999` |
| Initial zero | `01` | `1` |
| Largest magnitude | `999999999999999999` | `999999999999999999` |
| Negative extreme | `-999999999999999999` | `-999999999999999999` |

### S12. ATOF

Interpret the given text as a decimal number.

- **Input** One ASCII string on a single line.
- **Output** Print the normalized value.
- **Constraints** Optional sign, 1 to 6 integer digits, optionally a point followed by 1 to 6 digits. No exponent.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Signed zero** | `-0.000` | `0` |
| **Padded decimal** | `+003.2500` | `3.25` |
| **Small negative** | `-0.000001` | `-0.000001` |
| Zero | `0` | `0` |
| Plus sign | `+1` | `1` |
| Minus sign | `-1` | `-1` |
| Padded | `00004` | `4` |
| A plus sign precedes leading zeros | `+0002` | `2` |
| A minus sign precedes leading zeros | `-0001` | `-1` |
| Six digits | `123456` | `123456` |
| Negative limit for six digits | `-999999` | `-999999` |
| Positive six digits | `+999999` | `999999` |
| Initial zero | `01` | `1` |
| Hundredth | `0.01` | `0.01` |
| Trailing zero | `+3.50` | `3.5` |
| Negative decimal | `-0.01` | `-0.01` |
| Largest magnitude | `999999.999999` | `999999.999999` |

### S13. ITOA

Convert the integer to its decimal string.

- **Input** One integer n.
- **Output** Print the signed digits. Omit the sign for nonnegative numbers.
- **Constraints** −2³¹ ≤ n ≤ 2³¹ − 1.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Zero** | `0` | `0` |
| **Lower bound** | `-2147483648` | `-2147483648` |
| **Positive** | `12345` | `12345` |
| Negative digit | `-1` | `-1` |
| One | `1` | `1` |
| A 1 is followed by zeros | `10` | `10` |
| Negative ten | `-10` | `-10` |
| Two trailing zeros | `100` | `100` |
| Repeated digits | `-999` | `-999` |
| Largest permitted integer | `2147483647` | `2147483647` |
| Long number | `2000000000` | `2000000000` |

## Unit 14. Text files and data processing

[Contents](#contents) · [Conventions](#conventions)

**Files.** Read the file contents from standard input and write the result to standard output. An empty input represents a file containing zero characters. Use line feeds between lines. A final line terminator is optional. Treat blank lines inside the file as part of its content. Records follow the Unit 09 field format.

### F01. Display a file

Read a text file and display it unchanged.

- **Input** The entire input is the file content.
- **Output** Print its contents. Print `EMPTY` for an empty file.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The file contains no characters** | *no input* | `EMPTY` |
| **The text has one line** | `Red Fox` | `Red Fox` |
| **Two lines** | `Ab 3`<br>`xY!` | `Ab 3`<br>`xY!` |
| One uppercase | `Z` | `Z` |
| One lowercase | `z` | `z` |
| The only character is a digit | `9` | `9` |
| Punctuation | `!` | `!` |
| Space | `A B` | `A B` |
| Uppercase and lowercase letters | `abc ABC` | `abc ABC` |
| Hyphen and digits | `Mixed-Case 42` | `Mixed-Case 42` |
| The text reads the same in both directions | `aba` | `aba` |
| Two spaces occur in a row | `a  b` | `a  b` |
| Letters and digits | `aZ09` | `aZ09` |
| There is an empty line between two lines of text | `a`<br>*blank line*<br>`b` | `a`<br>*blank line*<br>`b` |
| Several lines | `a`<br>`A!`<br>`7` | `a`<br>`A!`<br>`7` |

### F02. Copy a file

Copy the entire source into an initially empty destination.

- **Input** The entire input is the file content.
- **Output** Print the destination contents. Print `EMPTY` for an empty file.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The file contains no characters** | *no input* | `EMPTY` |
| **The text has one line** | `Red Fox` | `Red Fox` |
| **Two lines** | `Ab 3`<br>`xY!` | `Ab 3`<br>`xY!` |
| One uppercase | `Z` | `Z` |
| One lowercase | `z` | `z` |
| The only character is a digit | `9` | `9` |
| Punctuation | `!` | `!` |
| Space | `A B` | `A B` |
| Uppercase and lowercase letters | `abc ABC` | `abc ABC` |
| Hyphen and digits | `Mixed-Case 42` | `Mixed-Case 42` |
| The text reads the same in both directions | `aba` | `aba` |
| Two spaces occur in a row | `a  b` | `a  b` |
| Letters and digits | `aZ09` | `aZ09` |
| There is an empty line between two lines of text | `a`<br>*blank line*<br>`b` | `a`<br>*blank line*<br>`b` |
| Several lines | `a`<br>`A!`<br>`7` | `a`<br>`A!`<br>`7` |

### F03. Uppercase a file

Replace every lowercase English letter in a file by its uppercase form.

- **Input** The entire input is the file content.
- **Output** Print the updated content. Print `EMPTY` for an empty file.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The file contains no characters** | *no input* | `EMPTY` |
| **The text has one line** | `Red Fox` | `RED FOX` |
| **Two lines** | `Ab 3`<br>`xY!` | `AB 3`<br>`XY!` |
| One uppercase | `Z` | `Z` |
| One lowercase | `z` | `Z` |
| The only character is a digit | `9` | `9` |
| Punctuation | `!` | `!` |
| Space | `A B` | `A B` |
| Uppercase and lowercase letters | `abc ABC` | `ABC ABC` |
| Hyphen and digits | `Mixed-Case 42` | `MIXED-CASE 42` |
| The text reads the same in both directions | `aba` | `ABA` |
| Two spaces occur in a row | `a  b` | `A  B` |
| Letters and digits | `aZ09` | `AZ09` |
| There is an empty line between two lines of text | `a`<br>*blank line*<br>`b` | `A`<br>*blank line*<br>`B` |
| Several lines | `a`<br>`A!`<br>`7` | `A`<br>`A!`<br>`7` |

### F04. Display uppercase

Display all letters in uppercase while keeping the input unchanged.

- **Input** The entire input is the file content.
- **Output** Print the converted content. Print `EMPTY` for an empty file.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The file contains no characters** | *no input* | `EMPTY` |
| **The text has one line** | `Red Fox` | `RED FOX` |
| **Two lines** | `Ab 3`<br>`xY!` | `AB 3`<br>`XY!` |
| One uppercase | `Z` | `Z` |
| One lowercase | `z` | `Z` |
| The only character is a digit | `9` | `9` |
| Punctuation | `!` | `!` |
| Space | `A B` | `A B` |
| Uppercase and lowercase letters | `abc ABC` | `ABC ABC` |
| Hyphen and digits | `Mixed-Case 42` | `MIXED-CASE 42` |
| The text reads the same in both directions | `aba` | `ABA` |
| Two spaces occur in a row | `a  b` | `A  B` |
| Letters and digits | `aZ09` | `AZ09` |
| There is an empty line between two lines of text | `a`<br>*blank line*<br>`b` | `A`<br>*blank line*<br>`B` |
| Several lines | `a`<br>`A!`<br>`7` | `A`<br>`A!`<br>`7` |

### F05. File status

Classify an input file as missing, empty or containing data.

- **Input** Line 1 contains `MISSING` or `PRESENT`. Only `PRESENT` may be followed by file contents.
- **Output** Print `MISSING`, `EMPTY` or `DATA`.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line. The limit excludes the status line.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Missing** | `MISSING` | `MISSING` |
| **Empty** | `PRESENT` | `EMPTY` |
| **Nonempty** | `PRESENT`<br>`0` | `DATA` |
| Uppercase | `PRESENT`<br>`A` | `DATA` |
| Lowercase | `PRESENT`<br>`abc` | `DATA` |
| The input contains one digit | `PRESENT`<br>`1` | `DATA` |
| Two lines | `PRESENT`<br>`X`<br>`Y` | `DATA` |
| Repeated lines | `PRESENT`<br>`abc`<br>`abc` | `DATA` |
| There is an empty line between two nonempty lines | `PRESENT`<br>`y`<br>*blank line*<br>`abc` | `DATA` |
| Symbols | `PRESENT`<br>`!!!` | `DATA` |
| Two zero lines | `PRESENT`<br>`0`<br>`0` | `DATA` |

### F06. Read an array

Read an integer array stored in a file.

- **Input** A file containing an integer array, possibly empty. Give n on line 1 and the entries on line 2 when n > 0.
- **Output** Print its entries in order, or `EMPTY`.
- **Constraints** 0 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Empty array** | `0` | `EMPTY` |
| **One entry** | `1`<br>`5` | `5` |
| **Positive and negative values occur together** | `3`<br>`2 -1 2` | `2 -1 2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1 -1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-4 -2 -6` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1 2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `9 8 7 6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 -3 2 0 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2 4 6 28` |

### F07. Letter count

Count English letters, ignoring digits, punctuation and whitespace.

- **Input** The entire input is the file content.
- **Output** Print the count.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The file contains no characters** | *no input* | `0` |
| **No letters** | `123!` | `0` |
| **Two lines** | `Ab1`<br>`x Y` | `4` |
| One uppercase | `Z` | `1` |
| One lowercase | `z` | `1` |
| The only character is a digit | `9` | `0` |
| Punctuation | `!` | `0` |
| Space | `A B` | `2` |
| Uppercase and lowercase letters | `abc ABC` | `6` |
| Hyphen and digits | `Mixed-Case 42` | `9` |
| The text reads the same in both directions | `aba` | `3` |
| Two spaces occur in a row | `a  b` | `2` |
| Letters and digits | `aZ09` | `2` |
| There is an empty line between two lines of text | `a`<br>*blank line*<br>`b` | `2` |
| Several lines | `a`<br>`A!`<br>`7` | `2` |

### F08. Line count

Count all lines, including internal blank lines. An empty file has zero lines.

- **Input** The entire input is the file content.
- **Output** Print the count.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The file contains no characters** | *no input* | `0` |
| **One line** | `Hello` | `1` |
| **There is an empty line between two nonempty lines** | `A`<br>*blank line*<br>`B` | `3` |
| One uppercase | `Z` | `1` |
| One lowercase | `z` | `1` |
| The only character is a digit | `9` | `1` |
| Punctuation | `!` | `1` |
| Space | `A B` | `1` |
| Uppercase and lowercase letters | `abc ABC` | `1` |
| Hyphen and digits | `Mixed-Case 42` | `1` |
| The text reads the same in both directions | `aba` | `1` |
| Two spaces occur in a row | `a  b` | `1` |
| Letters and digits | `aZ09` | `1` |
| There is an empty line between two lines of text | `a`<br>*blank line*<br>`b` | `3` |
| Several lines | `a`<br>`A!`<br>`7` | `3` |

### F09. Word count

Count words in the file. A word is a maximal run of English letters.

- **Input** The entire input is the file content.
- **Output** Print the count.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The file contains no characters** | *no input* | `0` |
| **No words** | `3,7!` | `0` |
| **Hyphen and newline** | `go-go`<br>`Stop!` | `3` |
| One uppercase | `Z` | `1` |
| One lowercase | `z` | `1` |
| The only character is a digit | `9` | `0` |
| Punctuation | `!` | `0` |
| Space | `A B` | `2` |
| Uppercase and lowercase letters | `abc ABC` | `2` |
| Hyphen and digits | `Mixed-Case 42` | `2` |
| The text reads the same in both directions | `aba` | `1` |
| Two spaces occur in a row | `a  b` | `2` |
| Letters and digits | `aZ09` | `1` |
| There is an empty line between two lines of text | `a`<br>*blank line*<br>`b` | `2` |
| Several lines | `a`<br>`A!`<br>`7` | `2` |

### F10. Word frequency

Count each word without regard to case. A word is a maximal run of English letters.

- **Input** The entire input is the file content.
- **Output** Print lowercase words in alphabetical order, one word and count per line, or `EMPTY`.
- **Constraints** 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **The file contains no characters** | *no input* | `EMPTY` |
| **Mixed case** | `Cat, cat!` | `cat 2` |
| **Repeated word** | `Zoo`<br>`A-a` | `a 2`<br>`zoo 1` |
| One uppercase | `Z` | `z 1` |
| One lowercase | `z` | `z 1` |
| The only character is a digit | `9` | `EMPTY` |
| Punctuation | `!` | `EMPTY` |
| Space | `A B` | `a 1`<br>`b 1` |
| Uppercase and lowercase letters | `abc ABC` | `abc 2` |
| Hyphen and digits | `Mixed-Case 42` | `case 1`<br>`mixed 1` |
| The text reads the same in both directions | `aba` | `aba 1` |
| Two spaces occur in a row | `a  b` | `a 1`<br>`b 1` |
| Letters and digits | `aZ09` | `az 1` |
| There is an empty line between two lines of text | `a`<br>*blank line*<br>`b` | `a 1`<br>`b 1` |
| Several lines | `a`<br>`A!`<br>`7` | `a 2` |
| Punctuation splits words and case is ignored | `A1a.AB-ab`<br>`AB!a` | `a 3`<br>`ab 3` |

### F11. Extract primes

Copy only prime entries to the output in their original order.

- **Input** A file containing one integer array. Give n on line 1 and the entries on line 2.
- **Output** Print the values in input order, or `EMPTY`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No prime appears in the input** | `3`<br>`1 0 -2` | `EMPTY` |
| **One prime** | `1`<br>`2` | `2` |
| **Repeated prime** | `6`<br>`4 3 2 3 11 9` | `3 2 3 11` |
| One positive entry | `1`<br>`1` | `EMPTY` |
| One negative entry | `1`<br>`-1` | `EMPTY` |
| Two zero values | `2`<br>`0 0` | `EMPTY` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `EMPTY` |
| Primes, squares and one | `8`<br>`1 2 3 4 9 25 97 101` | `2 3 97 101` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `2 3` |
| Decreasing | `4`<br>`9 8 7 6` | `7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 2 5` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `EMPTY` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `2` |
| Repeated primes, one and a negative | `6`<br>`97 97 101 1 -13 2` | `97 97 101 2` |

### F12. Closest pair in a file

Find two entries from different positions with the smallest absolute difference.

- **Input** A file containing one integer array. Give n on line 1 and the entries on line 2.
- **Output** Print the lexicographically smallest sorted value pair, or `NONE`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁶ ≤ aᵢ ≤ 10⁶.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Too short** | `1`<br>`7` | `NONE` |
| **Duplicate** | `3`<br>`3 3 1` | `3 3` |
| **Tied distances** | `4`<br>`1 3 5 7` | `1 3` |
| One positive entry | `1`<br>`1` | `NONE` |
| One negative entry | `1`<br>`-1` | `NONE` |
| Two zero values | `2`<br>`0 0` | `0 0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `-1 0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-6 -4` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5 5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `0 1` |
| Decreasing | `4`<br>`9 8 7 6` | `6 7` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2 2` |
| Both value limits occur | `2`<br>`-1000000 1000000` | `-1000000 1000000` |
| Includes 1, 2, 4, 6 and 28 | `5`<br>`1 2 4 6 28` | `1 2` |
| Zero | `1`<br>`0` | `NONE` |
| Increasing | `2`<br>`1 2` | `1 2` |
| Decreasing | `2`<br>`2 1` | `1 2` |
| Tie | `2`<br>`4 4` | `4 4` |
| Equal gaps | `3`<br>`1 3 5` | `1 3` |
| Positive and negative values occur together | `3`<br>`2 -4 3` | `2 3` |
| Repeated entry | `3`<br>`7 0 7` | `7 7` |
| Zero total | `3`<br>`0 -1 1` | `-1 0` |

### F13. Search file lines

Find the first line containing the pattern as a case-sensitive substring.

- **Input** A pattern on line 1, then the file text starting on line 2.
- **Output** Print the file line number and starting column, or `NONE`. Count both from 1.
- **Constraints** Pattern length 1 to 100. 0 to 10000 printable ASCII characters, including internal line breaks. No final blank line.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **Case mismatch** | `ab`<br>`AB` | `NONE` |
| **First occurrence** | `ana`<br>`banana` | `1 2` |
| **Blank first line** | `x`<br>*blank line*<br>`x x` | `2 1` |
| Uppercase | `a`<br>`A` | `NONE` |
| Lowercase | `a`<br>`abc` | `1 1` |
| The input contains one digit | `a`<br>`1` | `NONE` |
| Two lines | `a`<br>`X`<br>`Y` | `NONE` |
| Repeated lines | `a`<br>`abc`<br>`abc` | `1 1` |
| There is an empty line between two nonempty lines | `a`<br>`y`<br>*blank line*<br>`abc` | `3 1` |
| Symbols | `a`<br>`!!!` | `NONE` |
| Two zero lines | `a`<br>`0`<br>`0` | `NONE` |
| A partial line precedes a full match | `aaaaab`<br>`aaaaa`<br>`aaaaab` | `2 1` |
| Pattern followed by an empty file | `abc` | `NONE` |

### F14. Smallest positive

Find the smallest strictly positive entry.

- **Input** A file containing one decimal array. Give n on line 1 and the entries on line 2.
- **Output** Print the value, or `NONE`.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No entry is zero or positive** | `1`<br>`-3` | `NONE` |
| **The maximum occurs more than once** | `4`<br>`-1 0 1.5 1.5` | `1.5` |
| **Decimal entries** | `3`<br>`0.1 0.2 -0.3` | `0.1` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `NONE` |
| Two zero values | `2`<br>`0 0` | `NONE` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `NONE` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `1` |
| Decreasing | `4`<br>`9 8 7 6` | `6` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `2` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |
| Zero | `1`<br>`0` | `NONE` |
| Increasing | `2`<br>`1 2` | `1` |
| Decreasing | `2`<br>`2 1` | `1` |
| Tie | `2`<br>`4 4` | `4` |
| Equal gaps | `3`<br>`1 3 5` | `1` |
| Positive and negative values occur together | `3`<br>`2 -4 3` | `2` |
| Repeated entry | `3`<br>`7 0 7` | `7` |
| Zero total | `3`<br>`0 -1 1` | `1` |

### F15. Maximum in a file

Find the greatest entry.

- **Input** A file containing one decimal array. Give n on line 1 and the entries on line 2.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No entry is zero or positive** | `1`<br>`-3` | `-3` |
| **The maximum occurs more than once** | `4`<br>`-1 0 1.5 1.5` | `1.5` |
| **Decimal entries** | `3`<br>`0.1 0.2 -0.3` | `0.2` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `1` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-2` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `5` |
| Increasing from zero | `4`<br>`0 1 2 3` | `3` |
| Decreasing | `4`<br>`9 8 7 6` | `9` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `5` |
| Both value limits occur | `2`<br>`-10000 10000` | `10000` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `0.5` |
| Zero | `1`<br>`0` | `0` |
| Increasing | `2`<br>`1 2` | `2` |
| Decreasing | `2`<br>`2 1` | `2` |
| Tie | `2`<br>`4 4` | `4` |
| Equal gaps | `3`<br>`1 3 5` | `5` |
| Positive and negative values occur together | `3`<br>`2 -4 3` | `3` |
| Repeated entry | `3`<br>`7 0 7` | `7` |
| Zero total | `3`<br>`0 -1 1` | `1` |

### F16. Decimal total

Sum all values in the file.

- **Input** A file containing one decimal array. Give n on line 1 and the entries on line 2.
- **Output** Print the value.
- **Constraints** 1 ≤ n ≤ 10⁵, −10⁴ ≤ aᵢ ≤ 10⁴.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No entry is zero or positive** | `1`<br>`-3` | `-3` |
| **The maximum occurs more than once** | `4`<br>`-1 0 1.5 1.5` | `2` |
| **Decimal entries** | `3`<br>`0.1 0.2 -0.3` | `0` |
| One positive entry | `1`<br>`1` | `1` |
| One negative entry | `1`<br>`-1` | `-1` |
| Two zero values | `2`<br>`0 0` | `0` |
| Negative, zero and positive entries | `3`<br>`1 -1 0` | `0` |
| All entries are negative and even | `3`<br>`-4 -2 -6` | `-12` |
| All entries are copies of the same odd number | `3`<br>`5 5 5` | `15` |
| Increasing from zero | `4`<br>`0 1 2 3` | `6` |
| Decreasing | `4`<br>`9 8 7 6` | `30` |
| A value repeats after a gap | `5`<br>`2 -3 2 0 5` | `6` |
| Both value limits occur | `2`<br>`-10000 10000` | `0` |
| Two equal decimal entries | `4`<br>`-3.75 0 0.5 0.5` | `-2.75` |
| Zero | `1`<br>`0` | `0` |
| Increasing | `2`<br>`1 2` | `3` |
| Decreasing | `2`<br>`2 1` | `3` |
| Tie | `2`<br>`4 4` | `8` |
| Equal gaps | `3`<br>`1 3 5` | `9` |
| Positive and negative values occur together | `3`<br>`2 -4 3` | `1` |
| Repeated entry | `3`<br>`7 0 7` | `14` |
| Zero total | `3`<br>`0 -1 1` | `0` |

### F17. Write the first primes

Write the first n primes to a file.

- **Input** One integer n.
- **Output** Print the resulting file in ascending order, or `EMPTY`.
- **Constraints** 0 ≤ n ≤ 10000.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **None requested** | `0` | `EMPTY` |
| **First prime** | `1` | `2` |
| **Several primes** | `7` | `2 3 5 7 11 13 17` |
| First 2 values | `2` | `2 3` |
| First 3 values | `3` | `2 3 5` |
| First 4 values | `4` | `2 3 5 7` |
| First 5 values | `5` | `2 3 5 7 11` |
| First 6 values | `6` | `2 3 5 7 11 13` |
| First 8 values | `8` | `2 3 5 7 11 13 17 19` |
| First 9 values | `9` | `2 3 5 7 11 13 17 19 23` |
| First 10 values | `10` | `2 3 5 7 11 13 17 19 23 29` |
| First 20 values | `20` | `2 3 5 7 11 13 17 19 23 29 31 37 41 43 47 53 59 61 67 71` |

### F18. Student file

Read the student list and append each student’s average mark.

- **Input** Line 1 gives n. Each of the next n records contains a name, integer math mark and integer literature mark.
- **Output** Print each input record followed by the average as a fourth field. Preserve order. Use `EMPTY` if there are no students.
- **Constraints** 0 ≤ n ≤ 10⁴, names up to 30 characters, marks from 0 to 10.

| What the case checks | Input | Expected output |
|:---|:---|:---|
| **No students** | `0` | `EMPTY` |
| **The class has one student** | `1`<br>`An;0;0` | `An;0;0;0` |
| **Several students** | `2`<br>`Bao;8;9`<br>`Minh Anh;10;10` | `Bao;8;9;8.5`<br>`Minh Anh;10;10;10` |
| Math mark 1 | `1`<br>`Bo;1;0` | `Bo;1;0;0.5` |
| Math mark 2 | `2`<br>`Cy;2;1`<br>`DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2` | `Cy;2;1;1.5`<br>`DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5` |
| Math mark 3 | `1`<br>`DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2` | `DDDDDDDDDDDDDDDDDDDDDDDDDDDDDD;3;2;2.5` |
| Math mark 4 | `2`<br>`E;4;3`<br>`Fin;5;4` | `E;4;3;3.5`<br>`Fin;5;4;4.5` |
| Math mark 5 | `1`<br>`Fin;5;4` | `Fin;5;4;4.5` |
| Math mark 6 | `2`<br>`G;6;5`<br>`Ho;7;6` | `G;6;5;5.5`<br>`Ho;7;6;6.5` |
| Math mark 7 | `1`<br>`Ho;7;6` | `Ho;7;6;6.5` |
| Math mark 8 | `2`<br>`Ina;8;7`<br>`J;9;8` | `Ina;8;7;7.5`<br>`J;9;8;8.5` |
