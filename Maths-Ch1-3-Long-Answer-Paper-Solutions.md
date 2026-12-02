# Solutions and Marking Guide: Long Answer Practice Paper (Chapters 1–3)

Companion to *Maths-Ch1-3-Long-Answer-Paper-Questions.md*.
Marks are shown in square brackets. Half marks are used where a step is partly correct. Every numerical answer below was re-computed independently by script before this file was written.

**Syllabus scope (CBSE 2026-27 curriculum):** only these topics are used.
- Real Numbers: statement of the Fundamental Theorem of Arithmetic (HCF and LCM by prime factorisation) and irrationality proofs.
- Polynomials: zeroes of a polynomial, and the relationship between zeroes and coefficients of a **quadratic** polynomial.
- Pair of Linear Equations: graphical method, conditions for the number of solutions, and substitution and elimination methods.

Deliberately left out: Euclid's division lemma, decimal expansions, polynomial division, cubic-polynomial relations, cross-multiplication and equations reducible to linear form.

---

## Answers at a glance

| Q | Answer |
|---|---|
| 1 | Other number = **80** (HCF 40, LCM 560) |
| 2 | (a) **17** (b) **1088** |
| 3 | Largest tile side = **24 cm**; tiles needed = **4290** |
| 4 | (i) 180 min = 3 h, so **9:00 a.m.** (ii) **15, 10, 9** rounds (iii) **4 times**: 9:00 a.m., 12:00 noon, 3:00 p.m., 6:00 p.m. |
| 5 | Proofs by contradiction (see below) |
| 6 | Zeroes **3/2 and −1/3**; new polynomial **6x² + 5x − 4** (or x² + (5/6)x − 2/3) |
| 7 | (i) **k = −16** (ii) **x² − 68x + 256** |
| 8 | (a) α² + β² = **14**, \|α − β\| = **2√3** (b) **33x² − 12x + 1** |
| 9 | (a) proof (b) **k = ±6** |
| 10 | (a) **2x² − 2x − 12** (b) **(0, −12)** (c) **(5, 28) and (−4, 28)** |
| 11 | **a = 5, b = 1** |
| 12 | (i) **k = −6** (ii) **k = 6** (iii) **k ≠ ±6** |
| 13 | **80 km/h and 40 km/h** |
| 14 | Distance **150 km**, speed **25 km/h**, time **6 h** |
| 15 | **64** |
| 16 | (a) **x = b, y = −a** (b) **x = 5, y = 2** |
| 17 | (i) Father **50**, son **14** (ii) after **22 years** |
| 18 | **x = 33, y = 50**; angles **70°, 53°, 110°, 127°** |
| 19 | Vertices **(−1, 0), (4, 0), (2, 3)**; area **7.5 sq. units** |
| 20 | Incomes **₹18000 and ₹14000**; expenditures **₹16000 and ₹12000** |

---

## PART A: REAL NUMBERS

### Q1 (5 marks)
*Level: ★★★. Board-style use of HCF × LCM = product of the numbers.*

Let HCF = h. Then LCM = 14h.
h + 14h = 600, so 15h = 600 and **h = 40** [1½]. LCM = 14 × 40 = **560** [½].

HCF × LCM = product of the two numbers.
40 × 560 = 280 × n, so n = 22400 ÷ 280 = **80** [2].

Verification [1]: 280 = 2³ × 5 × 7 and 80 = 2⁴ × 5.
HCF = 2³ × 5 = 40 ✓. LCM = 2⁴ × 5 × 7 = 560 ✓ (which is 14 × 40, and 40 + 560 = 600 ✓).

**The other number is 80.**

### Q2 (3 + 2 marks)
*Level: ★★★. Part (a) is a board classic; part (b) extends it.*

**(a)** Subtract the remainders: 398 − 7 = 391, 436 − 11 = 425, 542 − 15 = 527 [1].
The required number is the HCF of 391, 425 and 527.
391 = 17 × 23, 425 = 5² × 17, 527 = 17 × 31 [1].
HCF = **17** [½]. Check: 17 is larger than the largest remainder (15) ✓ [½].
Remainder check: 398 = 17 × 23 + 7, 436 = 17 × 25 + 11, 542 = 17 × 31 + 15 ✓.

**(b)** 12 = 2² × 3, 15 = 3 × 5, 20 = 2² × 5, 54 = 2 × 3³.
LCM = 2² × 3³ × 5 = **540** [1].
Numbers leaving remainder 8 on division by all four are of the form 540k + 8.
k = 1 gives 548 (three digits). k = 2 gives **1088** [1].

**Answer: (a) 17, (b) 1088.**
*Note: the remainder 8 is less than every divisor, so the form 540k + 8 is valid.*

### Q3 (5 marks)
*Level: ★★. NCERT-Exemplar style: unit conversion, then HCF and a count.*

18 m 72 cm = 1872 cm and 13 m 20 cm = 1320 cm [1].
1872 = 2⁴ × 3² × 13 and 1320 = 2³ × 3 × 5 × 11 [1].
Side of the largest tile = HCF = 2³ × 3 = **24 cm** [1].
Number of tiles = (1872 ÷ 24) × (1320 ÷ 24) = 78 × 55 = **4290** [2].

### Q4 (2 + 1 + 2 marks)
*Level: ★★★. Circular-track LCM problem, extended.*

**(i)** LCM of 12, 18, 20: 12 = 2² × 3, 18 = 2 × 3², 20 = 2² × 5.
LCM = 2² × 3² × 5 = 180 minutes = 3 hours [1].
They meet again at 6:00 a.m. + 3 h = **9:00 a.m.** [1].

**(ii)** Rounds in 180 minutes: Anil 180 ÷ 12 = **15**, Bela 180 ÷ 18 = **10**, Charu 180 ÷ 20 = **9** [1].

**(iii)** They are together at the start after every 3 hours: 9:00 a.m., 12:00 noon, 3:00 p.m., 6:00 p.m. [1½]. The next time would be 9:00 p.m., which is after 8:00 p.m. So they are together **4 times** [½].

### Q5 (3 + 2 marks)
*Level: ★★★. (a) is a standard proof; (b) is a higher-order extension.*

**(a)** Assume, to the contrary, that √3 is rational [½].
Then √3 = a/b, where a and b are co-prime integers and b ≠ 0.
Squaring: 3b² = a², so 3 divides a². Since 3 is prime, 3 divides a [1].
Let a = 3c. Then 3b² = 9c², so b² = 3c². So 3 divides b² and hence 3 divides b [1].
Now 3 is a common factor of a and b. This contradicts that a and b are co-prime [½].
Hence √3 is irrational.

**(b)** Assume √2 + √3 = r, where r is rational (and r > 0) [½].
Then √3 = r − √2. Squaring: 3 = r² − 2r√2 + 2 [½].
So 2r√2 = r² − 1 and √2 = (r² − 1)/(2r) [½].
The right side is a rational number (r ≠ 0), but √2 is irrational. This is a contradiction [½].
Hence √2 + √3 is irrational.

---

## PART B: POLYNOMIALS

### Q6 (2 + 1 + 2 marks)
*Level: ★★★. Pattern: a 5-mark board question that asks for the zeroes of a quadratic and then a polynomial with shifted zeroes.*

6x² − 7x − 3 = 6x² − 9x + 2x − 3 = 3x(2x − 3) + 1(2x − 3) = (2x − 3)(3x + 1).
Zeroes: **x = 3/2 and x = −1/3** [2].

Verification [1]:
Sum = 3/2 − 1/3 = 7/6 = −(−7)/6 ✓.
Product = (3/2)(−1/3) = −1/2 = −3/6 ✓.

New zeroes (each 1 less): 3/2 − 1 = 1/2 and −1/3 − 1 = −4/3 [½].
Sum = 1/2 − 4/3 = −5/6, product = (1/2)(−4/3) = −2/3 [1].
Polynomial: x² + (5/6)x − 2/3, or **6x² + 5x − 4** [½].
(Check: 6x² + 5x − 4 = (2x − 1)(3x + 4), with zeroes 1/2 and −4/3 ✓.)

### Q7 (3 + 2 marks)
*Level: ★★★.*

α + β = 6 [½].
3α + 2β = 2(α + β) + α = 12 + α = 20, so **α = 8** [1] and β = 6 − 8 = **−2** [½].
**k = αβ = 8 × (−2) = −16** [1].
(Check: x² − 6x − 16 = (x − 8)(x + 2) ✓.)

(ii) New zeroes α² = 64 and β² = 4.
Sum = 68, product = 256 [1].
Polynomial: **x² − 68x + 256** [1].

### Q8 (2 + 3 marks)
*Level: ★★★★. Pattern: expressions built from α and β, as in recent board papers.*

α + β = 4 and αβ = 1 [½].

(a) α² + β² = (α + β)² − 2αβ = 16 − 2 = **14** [1].
(α − β)² = (α + β)² − 4αβ = 16 − 4 = 12, so |α − β| = **2√3** [½].

(b) Let the new zeroes be 1/p and 1/q, where p = 2α + β and q = α + 2β.
p + q = 3(α + β) = 12 [½].
pq = 2α² + 5αβ + 2β² = 2(α² + β²) + 5αβ = 28 + 5 = 33 [1].
Sum of new zeroes = (p + q)/(pq) = 12/33 = 4/11 [½].
Product of new zeroes = 1/(pq) = 1/33 [½].
Polynomial: x² − (4/11)x + 1/33, or **33x² − 12x + 1** [½].

(Numerical check: α = 2 + √3, β = 2 − √3, so p = 6 + √3 and q = 6 − √3. Then p + q = 12 and pq = 33 ✓.)

### Q9 (3 + 2 marks)
*Level: ★★★. Pattern: board "relation between coefficients" proofs (for example the ratio-of-zeroes type).*

**(a)** Let the zeroes be m and 2m.
Sum: 3m = −b/a, so m = −b/(3a) [1].
Product: 2m² = c/a [1].
Substituting: 2 × b²/(9a²) = c/a, so 2b² = 9ac [1]. ∎

**(b)** For 2x² − kx + 4: a = 2, b = −k, c = 4.
2b² = 9ac gives 2k² = 9 × 2 × 4 = 72, so k² = 36 [1].
**k = 6 or k = −6** [1].
(Check: k = 6 gives 2x² − 6x + 4 = 2(x − 1)(x − 2), with zeroes 1 and 2. k = −6 gives zeroes −1 and −2 ✓.)

### Q10 (2 + 1 + 2 marks)
*Level: ★★★. Graph-based polynomial question.*

**(a)** Since the zeroes are −2 and 3, p(x) = a(x + 2)(x − 3) [1].
p(1) = a(3)(−2) = −6a = −12, so a = 2 [½].
**p(x) = 2(x + 2)(x − 3) = 2x² − 2x − 12** [½].

**(b)** The graph meets the y-axis where x = 0. p(0) = −12.
The point is **(0, −12)** [1].

**(c)** 2x² − 2x − 12 = 28, so x² − x − 20 = 0 [1].
(x − 5)(x + 4) = 0, so x = 5 or x = −4 [½].
Points: **(5, 28) and (−4, 28)** [½].

---

## PART C: PAIR OF LINEAR EQUATIONS IN TWO VARIABLES

### Q11 (5 marks)
*Level: ★★★. A board classic.*

For infinitely many solutions: 2/(a − b) = 3/(a + b) = 7/(3a + b − 2) [1].

From the first two: 2(a + b) = 3(a − b), so **a = 5b** [1].
From the last two: 3(3a + b − 2) = 7(a + b), so 9a + 3b − 6 = 7a + 7b, giving 2a − 4b = 6, so **a − 2b = 3** [1].
Substituting a = 5b: 5b − 2b = 3, so **b = 1 and a = 5** [1].

Verification [1]: the second equation becomes 4x + 6y = 14. This is exactly 2 × (2x + 3y = 7), so the two lines coincide and there are infinitely many solutions ✓.

### Q12 (5 marks)
*Level: ★★★.*

a₁/a₂ = k/12, b₁/b₂ = 3/k, c₁/c₂ = (k − 3)/k [1].

The lines can only be parallel or coincident when k/12 = 3/k, so k² = 36 and **k = ±6** [1].

- **k = 6:** 3/6 = 1/2 and (6 − 3)/6 = 1/2. All three ratios are equal, so there are **infinitely many solutions** [1].
- **k = −6:** 3/(−6) = −1/2 but (−6 − 3)/(−6) = 3/2. The first two ratios are equal but the third is different, so there is **no solution** [1½].
- **k ≠ ±6:** a₁/a₂ ≠ b₁/b₂, so there is a **unique solution** [½].

**(i) k = −6, (ii) k = 6, (iii) every k other than 6 and −6.**

### Q13 (5 marks)
*Level: ★★. NCERT-style: relative speed.*

Let the speeds of X and Y be x and y km/h, with x > y [½].

Same direction: X gains 240 km on Y in 6 hours, so 6(x − y) = 240, giving **x − y = 40** [1½].
Towards each other: they cover 240 km together in 2 hours, so 2(x + y) = 240, giving **x + y = 120** [1½].

Adding: 2x = 160, so **x = 80**. Then y = 40 [1½].

**Speeds: X = 80 km/h and Y = 40 km/h.**
(Check: 6 × (80 − 40) = 240 ✓ and 2 × 120 = 240 ✓.)

### Q14 (5 marks)
*Level: ★★★★. Based on an NCERT-style speed–time problem, with changed numbers.*

Let the speed be v km/h, the time t hours and the distance d = vt [½].

Faster: (v + 5)(t − 1) = vt, so −v + 5t − 5 = 0, giving **v = 5t − 5** … (1) [1½].
Slower: (v − 5)(t + 3/2) = vt, so (3/2)v − 5t − 15/2 = 0, giving **3v − 10t = 15** … (2) [1½].

Substituting (1) in (2): 3(5t − 5) − 10t = 15, so 5t = 30, giving **t = 6** and v = 25 [1].
**Distance = 25 × 6 = 150 km** [½].

(Check: (25 + 5)(6 − 1) = 150 ✓ and (25 − 5)(6 + 1.5) = 150 ✓.)

### Q15 (5 marks)
*Level: ★★★. A board classic.*

Let the tens digit be x and the units digit y. The number is 10x + y [½].

Condition 1: 10x + y = 6(x + y) + 4, so **4x − 5y = 4** … (1) [1½].
Condition 2: (10x + y) − 18 = 10y + x, so 9x − 9y = 18, giving **x − y = 2** … (2) [1½].

From (2): x = y + 2. Substituting in (1): 4y + 8 − 5y = 4, so y = 4 and x = 6 [1½].

**The number is 64.** [½]
(Check: 6 × (6 + 4) + 4 = 64 ✓ and 64 − 18 = 46 ✓.)

### Q16 (3 + 2 marks)
*Level: ★★★★. Literal coefficients, then a "big coefficients" shortcut.*

**(a)** Multiply the first equation by ab:
a²x − b²y = ab(a + b) … (1) [1]
The second equation is ax − by = 2ab … (2).

Multiply (2) by b: abx − b²y = 2ab² … (3).
Subtract (3) from (1): a²x − abx = a²b + ab² − 2ab² = a²b − ab².
So a(a − b)x = ab(a − b). Since a ≠ b, **x = b** [1½].

From (2): by = ax − 2ab = ab − 2ab = −ab, so **y = −a** [½].

(Check in the first equation: a·b/b − b(−a)/a = a + b ✓.)

*Note: if a = b the two equations reduce to the same line, so there would be infinitely many solutions. That is why a ≠ b is given.*

**(b)** Add the two equations: 200x + 100y = 1200, so **2x + y = 12** … (1) [½].
Subtract: 6x + 2y = 34, so **3x + y = 17** … (2) [½].
(2) − (1): **x = 5** [½]. Then y = 12 − 10 = **2** [½].

### Q17 (3 + 2 marks)
*Level: ★★★. Age problem with an extension.*

(i) Let the father's age be f and the son's age s.
Eight years ago: f − 8 = 7(s − 8), so f − 7s = −48 … (1) [1].
After 4 years: f + 4 = 3(s + 4), so f − 3s = 8 … (2) [1].
(2) − (1): 4s = 56, so **s = 14** and f = 50 [1].

(ii) After t years: 50 + t = 2(14 + t), so 50 + t = 28 + 2t [1].
**t = 22 years** [1].
(Check: father 72, son 36 ✓. Also, 8 years ago they were 42 and 6, and 42 = 7 × 6 ✓. After 4 years they will be 54 and 18, and 54 = 3 × 18 ✓.)

### Q18 (5 marks)
*Level: ★★★. NCERT-exercise type; uses the cyclic-quadrilateral property.*

Opposite angles of a cyclic quadrilateral are supplementary [1].

∠A + ∠C = 180°: (2x + 4) + (2y + 10) = 180, so **x + y = 83** … (1) [1].
∠B + ∠D = 180°: (y + 3) + (4x − 5) = 180, so **4x + y = 182** … (2) [1].
(2) − (1): 3x = 99, so **x = 33** and **y = 50** [1].

Angles [1]:
∠A = 2(33) + 4 = **70°**, ∠B = 50 + 3 = **53°**, ∠C = 2(50) + 10 = **110°**, ∠D = 4(33) − 5 = **127°**.
Check: 70 + 53 + 110 + 127 = 360° ✓.

### Q19 (5 marks)
*Level: ★★★. A board classic (graph and area).*

**Table of values** [1 + 1]:

| x − y + 1 = 0 | x: −1, 0, 2 | y: 0, 1, 3 |
|---|---|---|
| 3x + 2y = 12 | x: 0, 2, 4 | y: 6, 3, 0 |

**Graph** [1]: plot the points, using 1 cm = 1 unit on both axes, and draw both lines with a ruler. Label each line. State the scale.
The lines meet at **(2, 3)**.

**Vertices of the triangle** [1]: the first line meets the x-axis at (−1, 0), the second at (4, 0), and they meet each other at (2, 3).
So the vertices are **(−1, 0), (4, 0) and (2, 3)**. Shade this region.

**Area** [1]: base = 4 − (−1) = 5 units, height = 3 units (the y-coordinate of (2, 3)).
Area = ½ × 5 × 3 = **7.5 sq. units**.

### Q20 (5 marks)
*Level: ★★★. NCERT-style ratio problem.*

Let the incomes be 9x and 7x, and the expenditures 4y and 3y [1].

9x − 4y = 2000 … (1) [1]
7x − 3y = 2000 … (2) [1]

Multiply (1) by 3 and (2) by 4: 27x − 12y = 6000 and 28x − 12y = 8000.
Subtract: **x = 2000** [1]. Then 18000 − 4y = 2000, so y = 4000.

**Incomes: 9 × 2000 = ₹18000 and 7 × 2000 = ₹14000. Expenditures: 4 × 4000 = ₹16000 and 3 × 4000 = ₹12000** [1].
Check: 18000 − 16000 = 2000 ✓ and 14000 − 12000 = 2000 ✓.

---

## Habits to watch (from recent papers)

- **Read the question to the end, and check what it asks for.** Q6 asks for a polynomial with zeroes *1 less* than the given zeroes, not 1 more. Q8 asks about the *reciprocals* of 2α + β and α + 2β.
- **Keep p in the sum and product** when the polynomial has a leading coefficient other than 1: α + β = −b/a and αβ = c/a (Q9).
- **Reject answers that don't fit the situation** (Q10(c), Q13, Q18).
- **Always state the scale and label the lines** on a graph (Q19).
- **Check unknowns against the conditions** in word problems (Q14, Q15, Q17).
