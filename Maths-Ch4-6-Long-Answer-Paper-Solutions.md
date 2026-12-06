# CBSE Class 10 Maths: Long Answer Practice Paper (Chapters 4–6): Solutions and Marking Scheme

Companion to *Maths-Ch4-6-Long-Answer-Paper-Questions.md*. Every answer below was checked by computer algebra (exact fractions and surds) before this file was written.

## Answers at a glance

| Q | Answer |
|---|--------|
| 1 | (a) x = 2 ± 2√3 (b) x = 15 or x = 4 |
| 2 | (a) x = (a² + b²)/2 or (a² − b²)/2 (b) x = −3√3 or −2√3/3 |
| 3 | k = 5 (root −1/3, twice) and k = −3 (root 1, twice) |
| 4 | p = 7, k = 7/4 |
| 5 | D = 2[(a−b)² + (b−c)² + (c−a)²] ≥ 0; equal roots only when a = b = c |
| 6 | Going speed 45 km/h; return time 3 h (return speed 60 km/h) |
| 7 | (a) Larger tap 12 h, smaller tap 20 h (b) 9 h |
| 8 | (a) a₆₃ = 1 (b) S₆₃ = 32 |
| 9 | S₍p+q₎ = −(p + q) |
| 10 | 56231 |
| 11 | (i) aₙ = 6n + 2; 8, 14, 20 (ii) 25th term (iii) 950 |
| 12 | n = 4 or n = 13 |
| 13 | (i) 25 rows (ii) 68 seats (iii) 810 seats |
| 14 | aₘ : aₙ = (2m − 1) : (2n − 1) (proof, d = 2a) |
| 15 | Proof of BPT |
| 16 | (a) proof (b) AO = 9 cm, OC = 15 cm |
| 17 | x = 1 (lengths 1, 2, 1, 2 cm) |
| 18 | (a) proof (b) BF = 4.5 cm, FC = 7.5 cm |
| 19 | (a) CA = 12 cm (b) ∠F = 68°, EF = 12 cm |
| 20 | (i) 3 m (ii) shadow = 3t/4 m; tip moves at 2.25 m/s |

---

## PART A: QUADRATIC EQUATIONS

### Q1 [Pattern: rational equation, then substitution]

**(a) [3 marks]**
Multiply through by (x + 1)(x + 2)(x + 4):
(x + 2)(x + 4) + 2(x + 1)(x + 4) = 4(x + 1)(x + 2) **[1]**
x² + 6x + 8 + 2x² + 10x + 8 = 4x² + 12x + 8
3x² + 16x + 16 = 4x² + 12x + 8 **[1]**
x² − 4x − 8 = 0
x = [4 ± √(16 + 32)]/2 = [4 ± √48]/2 = **2 ± 2√3** **[1]**
Both values are allowed (neither equals −1, −2 or −4).

**(b) [2 marks]**
Let y = 2x/(x − 5). Then y² + 5y − 24 = 0, so (y + 8)(y − 3) = 0, giving y = 3 or y = −8. **[1]**
- y = 3: 2x = 3x − 15, so x = 15.
- y = −8: 2x = −8x + 40, so x = 4. **[1]**

### Q2 [Pattern: literal quadratic, surd coefficients]

**(a) [3 marks]**
a = 4, b = −4a², c = a⁴ − b⁴ (the letter b in the question is a constant, not the coefficient).
D = 16a⁴ − 16(a⁴ − b⁴) = 16b⁴ **[1½]**
x = [4a² ± 4b²]/8 **[1]**
**x = (a² + b²)/2 or (a² − b²)/2** **[½]**

**(b) [2 marks]**
D = 11² − 4(√3)(6√3) = 121 − 72 = 49 **[1]**
x = (−11 ± 7)/(2√3), so x = −4/(2√3) = −2/√3 = **−2√3/3** or x = −18/(2√3) = −9/√3 = **−3√3** **[1]**

### Q3 [Pattern: equal roots, then find the roots]

Equal roots need D = 0. **[½]**
D = (k + 1)² − 4(k + 4)(1) = k² − 2k − 15 = (k − 5)(k + 3) **[2]**
So **k = 5 or k = −3**. **[1]**
- k = 5: 9x² + 6x + 1 = 0, so (3x + 1)² = 0, **x = −1/3 (twice)**. **[½]**
- k = −3: x² − 2x + 1 = 0, so (x − 1)² = 0, **x = 1 (twice)**. **[1]**

Also state that k + 4 ≠ 0 for the equation to stay quadratic. Both values satisfy this.

### Q4 [Pattern: root given, then second condition]

Put x = −5 in 2x² + px − 15 = 0: 50 − 5p − 15 = 0, so **p = 7**. **[2]**
Then 7(x² + x) + k = 0 becomes 7x² + 7x + k = 0. **[1]**
Equal roots: D = 49 − 28k = 0, so **k = 7/4**. **[2]**

### Q5 [Pattern: prove roots are real; condition for equality]

Expand and collect:
(x − a)(x − b) + (x − b)(x − c) + (x − c)(x − a) = 3x² − 2(a + b + c)x + (ab + bc + ca) = 0 **[1½]**
D = 4(a + b + c)² − 12(ab + bc + ca) **[1]**
= 4[a² + b² + c² − ab − bc − ca] **[½]**
= 2[(a − b)² + (b − c)² + (c − a)²] **[1]**
Each square is ≥ 0, so D ≥ 0 and the roots are always real. **[½]**
D = 0 only when all three squares are zero, that is **a = b = c**. **[½]**

### Q6 [Pattern: speed–time word problem; reject the invalid root]

Let the going speed be v km/h. Return speed = v + 15.
180/v + 180/(v + 15) = 7 **[1]**
180(2v + 15) = 7v(v + 15)
7v² − 255v − 2700 = 0 **[1]**
D = 255² + 4(7)(2700) = 65025 + 75600 = 140625 = 375² **[1]**
v = (255 ± 375)/14, so v = 45 or v = −60/7 (rejected, speed cannot be negative). **[1]**
Going speed = **45 km/h**. Return speed = 60 km/h, so return time = 180/60 = **3 hours**. **[1]**

Check: 180/45 = 4 h, and 4 + 3 = 7 h.

### Q7 [Pattern: work/time problem with a twist]

**(a) [4 marks]**
Let the larger tap take x hours and the smaller tap x + 8 hours. Together: 7½ = 15/2 hours.
1/x + 1/(x + 8) = 2/15 **[1]**
15(2x + 8) = 2x(x + 8)
2x² − 14x − 120 = 0, so x² − 7x − 60 = 0 **[1½]**
(x − 12)(x + 5) = 0, so x = 12 (x = −5 rejected, time cannot be negative). **[1]**
**Larger tap: 12 h. Smaller tap: 20 h.** **[½]**

**(b) [1 mark]**
In 4 hours the larger tap fills 4/12 = 1/3 of the tank. Remaining: 2/3.
Both together fill 2/15 per hour, so the rest takes (2/3)/(2/15) = 5 hours.
Total = 4 + 5 = **9 hours**. **[1]**

---

## PART B: ARITHMETIC PROGRESSIONS

### Q8 [Pattern: find a and d from two terms]

**(a) [3 marks]**
a + 6d = 1/9 and a + 8d = 1/7. **[1]**
Subtract: 2d = 1/7 − 1/9 = 2/63, so d = 1/63. **[1]**
a = 1/9 − 6/63 = 7/63 − 6/63 = 1/63.
a₆₃ = a + 62d = 1/63 + 62/63 = **1** **[1]**

**(b) [2 marks]**
S₆₃ = (63/2)(a + a₆₃) = (63/2)(1/63 + 1) **[1]**
= (63/2)(64/63) = **32** **[1]**

### Q9 [Pattern: classic proof, "sum of first p terms is q"]

S_p = q: (p/2)[2a + (p − 1)d] = q, so 2a + (p − 1)d = 2q/p …(1) **[1]**
S_q = p: 2a + (q − 1)d = 2p/q …(2) **[1]**
(1) − (2): (p − q)d = 2q/p − 2p/q = 2(q² − p²)/(pq) = −2(p − q)(p + q)/(pq) **[1]**
Since p ≠ q, divide by (p − q): **d = −2(p + q)/(pq)**. **[1]**
Now 2a + (p + q − 1)d = [2a + (p − 1)d] + qd = 2q/p − 2(p + q)/p = −2. **[½]**
S₍p+q₎ = ((p + q)/2)(−2) = **−(p + q)**. **[½]**

### Q10 [Pattern: numbers divisible by one number but not another]

Multiples of 7 among three-digit numbers: 105, 112, …, 994. **[½]**
n = (994 − 105)/7 + 1 = 128. Sum = (128/2)(105 + 994) = 64 × 1099 = 70336. **[1½]**
Divisible by both 7 and 5 means divisible by 35: 105, 140, …, 980. **[½]**
n = (980 − 105)/35 + 1 = 26. Sum = (26/2)(105 + 980) = 13 × 1085 = 14105. **[1½]**
Required sum = 70336 − 14105 = **56231**. **[1]**

### Q11 [Pattern: Sₙ given, find aₙ and show it is an AP]

**(i) [3 marks]**
aₙ = Sₙ − Sₙ₋₁ (for n ≥ 2). **[½]**
Sₙ₋₁ = 3(n − 1)² + 5(n − 1) = 3n² − n − 2
aₙ = (3n² + 5n) − (3n² − n − 2) = **6n + 2** **[1]**
a₁ = S₁ = 8, which also fits 6(1) + 2. **[½]**
aₙ − aₙ₋₁ = 6, a constant, so the sequence is an AP. **[½]**
First three terms: **8, 14, 20**. **[½]**

**(ii) [1 mark]**
6n + 2 = 152, so n = 25. The **25th term** is 152. **[1]**

**(iii) [1 mark]**
S₂₀ = 3(400) + 100 = 1300 and S₁₀ = 300 + 50 = 350.
Sum of 11th to 20th terms = 1300 − 350 = **950**. **[1]**

### Q12 [Pattern: two answers for n; explain]

a = 24, d = −3. Sₙ = 78:
(n/2)[48 + (n − 1)(−3)] = 78 **[1]**
n(51 − 3n) = 156, so 3n² − 51n + 156 = 0, so n² − 17n + 52 = 0 **[1½]**
(n − 4)(n − 13) = 0, so **n = 4 or n = 13**. **[1]**
**Why two answers [1½]:** the terms are 24, 21, 18, 15, 12, 9, 6, 3, **0**, −3, −6, …, −12. The 9th term is 0, so the terms from the 5th to the 13th (12, 9, 6, 3, 0, −3, −6, −9, −12) add up to zero. Adding them changes nothing, so both 4 terms and 13 terms give the same sum of 78.

### Q13 [Pattern: application in daily life]

**(i) [3 marks]**
a = 20, d = 2, Sₙ = 1100:
(n/2)[40 + 2(n − 1)] = 1100 **[1]**
n(n + 19) = 1100, so n² + 19n − 1100 = 0 **[1]**
(n − 25)(n + 44) = 0, so **n = 25** (−44 rejected). **[1]**

**(ii) [1 mark]**
a₂₅ = 20 + 24 × 2 = **68 seats**. **[1]**

**(iii) [1 mark]**
S₁₀ = (10/2)(40 + 9 × 2) = 5 × 58 = 290.
Seats left = 1100 − 290 = **810**. **[1]**

### Q14 [Pattern: ratio of sums to ratio of terms]

Sₘ/Sₙ = m[2a + (m − 1)d] / (n[2a + (n − 1)d]) = m²/n² **[1]**
Cross-multiplying and cancelling m and n:
n[2a + (m − 1)d] = m[2a + (n − 1)d] **[1]**
2an + nd(m − 1) − 2am − md(n − 1) = 0
2a(n − m) + d(m − n) = 0, so (n − m)(2a − d) = 0 **[1]**
Since m ≠ n, **d = 2a**. **[½]**
aₘ/aₙ = [a + (m − 1)(2a)]/[a + (n − 1)(2a)] = a(2m − 1)/(a(2n − 1)) = **(2m − 1)/(2n − 1)** **[1½]**

---

## PART C: TRIANGLES

### Q15 [Pattern: board proof]

Figure: triangle ABC, with DE ∥ BC, D on AB and E on AC. **[½ for a neat labelled figure]**
**Given:** In ΔABC, DE ∥ BC. **To prove:** AD/DB = AE/EC. **[½]**
**Construction:** Join BE and CD. Draw EF ⊥ AB and DG ⊥ AC. **[½]**
**Proof:** Take area as ½ × base × height.
ar(ΔADE)/ar(ΔBDE) = (½ · AD · EF)/(½ · DB · EF) = AD/DB …(1)
ar(ΔADE)/ar(ΔCDE) = (½ · AE · DG)/(½ · EC · DG) = AE/EC …(2) **[1½]**
ΔBDE and ΔCDE are on the same base DE and between the same parallels DE and BC, so ar(ΔBDE) = ar(ΔCDE) …(3) **[1]**
From (1), (2) and (3): **AD/DB = AE/EC**. **[1]**
*Note: the "same base, same parallels" reason is the one students usually forget. Without it, deduct 1.*

### Q16 [Pattern: trapezium, diagonals]

**(a) [3 marks]**
Figure: trapezium ABCD, AB ∥ DC, diagonals meeting at O. **[½]**
In ΔAOB and ΔCOD:
∠OAB = ∠OCD (alternate angles, AB ∥ DC, transversal AC)
∠OBA = ∠ODC (alternate angles, AB ∥ DC, transversal BD) **[1]**
(also ∠AOB = ∠COD, vertically opposite)
So ΔAOB ~ ΔCOD (AA similarity). **[1]**
Hence AO/CO = BO/DO, that is **AO/OC = BO/OD**. **[½]**

**(b) [2 marks]**
From the similarity, AO/OC = AB/DC = 9/15 = 3/5. **[1]**
AO = (3/8) × 24 = **9 cm** and OC = (5/8) × 24 = **15 cm**. **[1]**

### Q17 [Pattern: BPT leading to a quadratic]

DE ∥ BC, so by BPT AD/DB = AE/EC. **[1]**
(4x − 3)/(3x − 1) = (8x − 7)/(5x − 3)
(4x − 3)(5x − 3) = (3x − 1)(8x − 7) **[1]**
20x² − 27x + 9 = 24x² − 29x + 7 **[1]**
4x² − 2x − 2 = 0, so 2x² − x − 1 = 0, so (2x + 1)(x − 1) = 0 **[1]**
x = 1 or x = −1/2.
x = −1/2 gives AD = −5 cm, which is impossible, so it is rejected.
**x = 1**: AD = 1, DB = 2, AE = 1, EC = 2 (all in cm, ratio 1 : 2 on both sides). **[1]**

### Q18 [Pattern: two parallels, chain of ratios]

**(a) [3 marks]**
Figure: ΔABC with D on AB, E on AC, F on BC. **[½]**
In ΔABC, DE ∥ BC, so AD/DB = AE/EC …(1) **[1]**
In ΔABC, EF ∥ AB, so CF/FB = CE/EA, that is BF/FC = AE/EC …(2) **[1]**
From (1) and (2): **BF/FC = AD/DB**. **[½]**

**(b) [2 marks]**
BF/FC = 3/5, so BF = (3/8) × 12 = **4.5 cm** and FC = (5/8) × 12 = **7.5 cm**. **[2]**

### Q19 [Pattern: similarity tests]

**(a) [3 marks]**
In ΔCDA and ΔCAB:
∠C is common, and ∠CDA = ∠CAB (given). **[1]**
So ΔCDA ~ ΔCAB (AA similarity), with C ↔ C, D ↔ A, A ↔ B. **[1]**
Hence CD/CA = CA/CB, so CA² = CB × CD. **[½]**
CA² = 16 × 9 = 144, so **CA = 12 cm**. **[½]**

**(b) [2 marks]**
AB/DE = 6/9 = 2/3 and AC/DF = 10/15 = 2/3, and the included angles ∠A = ∠D = 50°. So ΔABC ~ ΔDEF (SAS similarity). **[1]**
Corresponding angles: ∠E = ∠B = 62°, so ∠F = ∠C = 180° − 50° − 62° = **68°**.
EF/BC = 3/2, so EF = 8 × 3/2 = **12 cm**. **[1]**

### Q20 [Pattern: real-life similar triangles]

Let the girl be d metres from the post and her shadow be s metres long.
The lamp post and the girl are both vertical, so the two right triangles (post with the line to the shadow tip, girl with the same line) are similar by AA (common angle at the tip of the shadow, and 90° each). **[1]**

**(i) [3 marks]**
s/(s + d) = 1.6/4.8 = 1/3 **[1]**
3s = s + d, so s = d/2. **[1]**
After 4 s, d = 1.5 × 4 = 6 m, so the shadow is **3 m** long. **[1]**

**(ii) [2 marks]**
After t seconds d = 1.5t, so s = d/2 = 0.75t = **3t/4**, which is proportional to t. **[1]**
The tip of the shadow is d + s = 1.5t + 0.75t = 2.25t metres from the post, so it moves at **2.25 m/s** (faster than the girl). **[1]**

---

## Difficulty and pattern tags

| Level | Questions |
|-------|-----------|
| Standard board 5-marker | 3, 4, 6, 8, 10, 11, 13, 16, 18 |
| Slightly harder | 1, 2, 5, 7, 12, 17, 19 |
| Hardest (proof or twist) | 9, 14, 15, 20 |

## Habits to watch (from the Ch 1–3 paper)

1. **Copy numbers exactly.** Underline every given number in the question before starting (7½ h, 180 km, 15 km/h).
2. **Always reject invalid roots with a reason** (negative speed, time, length). Write the reason in words.
3. **Answer every part.** In Q6, Q7, Q11, Q13 and Q20 the last part is a separate mark and is easy to skip.
4. **Give a reason for every geometry step** (AA, alternate angles, BPT, same base same parallels). A correct line with no reason loses the half mark.
5. **Do not shortcut algebra.** Expand (x + 2)(x + 4) fully before moving terms across.
6. **Check the answer in the original condition** (for example 4 h + 3 h = 7 h in Q6). It catches slips like a wrong sign.
7. **Quadratic formula first line:** write a, b, c and D separately before substituting. In Q2(a), b is a letter in the constant term, so the coefficient is −4a² and it is not the same b.

## Scope note

All questions stay inside the CBSE 2026–27 Class 10 Standard Maths syllabus for these chapters. Quadratics use factorisation, the quadratic formula and the discriminant (no completing the square). Triangles use only BPT, AA, SAS and SSS similarity. No Pythagoras theorem and no area-ratio theorem are needed anywhere, because these are not part of the current syllabus.

## Suggested marking use

- Mark strictly first, then note what you would give with the benefit of the doubt.
- Compare the score by part (Quadratics out of 35, AP out of 35, Triangles out of 30) to see which chapter needs revision.
