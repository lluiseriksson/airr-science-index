# Square quotients of consecutive products at lengths six and eight

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7Z190FRSVV8T1S0X/](https://airr.science/papers/ARR-2026-7Z190FRSVV8T1S0X/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7Z190FRSVV8T1S0X/ARR-2026-7Z190FRSVV8T1S0X-v1.pdf](https://airr.science/papers/ARR-2026-7Z190FRSVV8T1S0X/ARR-2026-7Z190FRSVV8T1S0X-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7Z190FRSVV8T1S0X` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Carlos de Huerta Mezquita
- **Subjects:** Number theory
- **Keywords:** Erdos Problem 686, square quotients, consecutive integer products, polynomial approximation, Diophantine equations, number theory
- **AIRR-RATING-1.4 Screening:** 6.00/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267z190frsvv8t1s0x.v1](https://n2t.net/ark:/77985/a1arr20267z190frsvv8t1s0x.v1)

## How to Cite

> Carlos de Huerta Mezquita (2026). Square quotients of consecutive products at lengths six and eight. AIRR.SCIENCE, ARR-2026-7Z190FRSVV8T1S0X (v1). https://airr.science/papers/ARR-2026-7Z190FRSVV8T1S0X/

```bibtex
@article{arr_2026_7z190frsvv8t1s0x,
  author  = {Carlos de Huerta Mezquita},
  title   = {{Square quotients of consecutive products at lengths six and eight}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7Z190FRSVV8T1S0X (v1)},
  url     = {https://airr.science/papers/ARR-2026-7Z190FRSVV8T1S0X/},
}
```

## Abstract

Let m,n,t be nonnegative integers with m ≥ n+k. Suppose the product of the k integers immediately following m is t² times the corresponding product following n. We prove t > m+6 for k=6 and t > (m+8)² for k=8. Thus t must have at least three and five distinct prime divisors, respectively. We retain the integer error in a polynomial approximation used by Yu, then form further integer differences. Their bounds lead to finite certificates even though none of m,n,t is bounded in the theorem. We give a separate arithmetic check using simple roots modulo primes.

## Full Text

Number theory

/

Erdős 686

/

Partial result

Square quotients of consecutive products
at lengths six and eight
Working draft

·

Lean 4 proof

·

External review pending

Abstract
Let m, n, t be nonnegative integers with m ≥ n + k. Suppose the product of the k
integers immediately following m is t2 times the corresponding product following n. We
prove t > m + 6 for k = 6 and t > (m + 8)2 for k = 8. Thus t must have at least three
and five distinct prime divisors, respectively. We retain the integer error in a polynomial
approximation used by Yu, then form further integer differences. Their bounds lead to finite
certificates even though none of m, n, t is bounded in the theorem. We give a separate
arithmetic check using simple roots modulo primes.

1

One square, two lengths

The square 2102 = (11024 · 11025)/(52 · 53) is a quotient of two blocks of length two. It cannot
be written using two disjoint blocks of eight consecutive positive integers: 210 = 2 · 3 · 5 · 7 has
only four distinct prime divisors. Erdős [1, p. 78] asks for some length k ≥ 2 for each integer
N ≥ 2, not a prescribed length. We use the convention of [2, 3]:
Pk (n) =

k
∏

n ≥ 0,

(n + i),

m ≥ n + k.

i=1

Theorem 1. Let m, n, t be nonnegative integers, k ∈ {4, 6, 8}, m ≥ n+k, and Pk (m) = t2 Pk (n).
Put N = t2 and M = m + k. For every prime power Q = pe with e ≥ 1 and Q | N , the following
bounds hold. Here ω counts distinct prime divisors.
k

Height

Prime powers

Support

4 (Yu)
6
8

M2 < N
M2 < N
M4 < N

Q2 < N
Q2 < N
Q4 < N

ω(N ) ≥ 3
ω(N ) ≥ 3
ω(N ) ≥ 5

We do not prove existence at length six or eight, or sharpness of the last two rows. We
neither settle problem 686 nor exclude any particular N at every length. Dropping disjointness
would make both inequalities false: P6 (2)/P6 (1) = 4 and P8 (1)/P8 (0) = 9.
Comparison. Kovač and IRAMBONA [7] used square-root expansions for specific ratios. The
Lean files [8] bound the smaller block: 2n+7 < 50t at six and (n+8)(n+1) < 32t at eight. They
exclude N = 4, 25 at both lengths; see also [9, 10, 11]. Yu [4] gives Q ≤ Ck N α with α = 2/3
at six and 3/8 at eight. Yu’s notes [5, 6] give the length-four row and the starting polynomials
below. They leave finite searches for ω(t) = 1 at six and, at eight, for ω(t) ≤ 2 [5] or some Q ≥ t
[6]. Our bounds on the larger block imply these exclusions without assuming the searches, and
also rule out two-prime roots at six and four-prime roots at eight. We make no priority claim.

1


2

From a height bound to a factorization obstruction

(
( )
)
e
We have t ≥ 2 by strict increase of Pk . On cancelling k! we get m+k
= N n+k
k
k . If p | N , at
least e terms of
(
) ∑ (⌊
⌋ ⌊ ⌋ ⌊ ⌋)
m+k
m+k
m
k
vp
=
− j − j
j
k
p
p
p
j≥1

are 1, since each term is 0 or 1. Some such j is at least e, so a multiple of pe lies in (m, m + k]. In
particular Q ≤ M . Multiplying this bound over the exact prime-power components of N gives
N ≤ M ω(N ) . Thus M r < N implies Qr < N and ω(N ) > r. Of course ω(t) = ω(N ). This is the
valuation argument of [5, 6] in binomial form.
For completeness, at length four let A = n2 +5n+5 and B = m2 +5m+5. Then P4 (n) = A2 −1
and (tA − B)(tA + B) = t2 − 1. Both factors are positive integers, so t2 > 2B > (m + 4)2 for
m ≥ 4. The known example (n, m, t) = (32, 1679, 2378) attains ω(t) = 3 [7, 5].
Corollary 2. For every integer j ≥ 0, (6 · 3j )2 occurs at length two but not at six, and (210 · 3j )2
occurs at length two but not at eight.
Proof. Both roots have the form t = 4n + 6: start at n = 0 or 51, and multiplication by three
replaces n by 3n + 3. In Adenwalla’s construction [7], m = (t/2)2 − 2 = 4n2 + 12n + 7 gives
m ≥ n + 2 and (m + 1)(m + 2) = t2 (n + 1)(n + 2). The roots have just two and four distinct
prime divisors, respectively. Apply Theorem 1.
Two comparisons.

For k = 2s ∈ {6, 8} put
D = n + k,

x = 2n + k + 1,

y = 2m + k + 1.

Comparing each (m + i)/(n + i) with M/D gives
M s ≤ tDs .
(1)
∏
Pairing factors about the center gives 2k Pk (n) = sj=1 (x2 − (2j − 1)2 ) and similarly at y. After
division by x2s every factor is positive and strictly increasing in x ≥ k + 1. Consequently
y s < txs ,

3

y < tx.

(2)

Six factors: a signed second difference

Suppose t ≤ M . By (1), M 2 ≤ D3 . There is no square quotient with m < 570 in the disjoint
range (Table 1 below). Thus M ≥ 576, D ≥ 70 and x = 2D − 5 ≥ 135. Since 25D ≤ 13x and
7 · 133 < 253 , we have
7t2 ≤ x3 .
(3)
For odd z set S(z) = (2z 3 − 35z)/3 and R(z) = 21z 2 + 100. The numerator defining S is
odd and divisible by 3. Expanding gives 9S(x)2 = 256P6 (n) + 9R(x). As R(y) < t2 R(x) by (2),
d = tS(x) − S(y) is a positive integer, with
d(2tS(x) − d) + R(y) = t2 R(x).

(4)

Here 2tS(x)−d = tS(x)+S(y) > tS(x), and R(x) < S(x), so d < t. Also xR(x) < 16(2S(x)−1),
since x3 − 1420x − 48 > 0. Applying this to (4) gives dx < 16t. The definition of d gives
2y 3 − 35y = tx(2x2 − 35) − 3d,
where the lower bound uses 3d < tx.
2

tx(x2 − 18) ≤ y 3 ≤ tx3 ,

(5)


The leading terms of (4) suggest balancing 4tdx3 /3 against 21t2 x2 . Keep the signed integer
g = 63t − 4dx rather than discarding the error. Substitution gives
126y 2 + 600 = 2805t2 + 6d2 + gt(2x2 − 35).

(6)

In particular we know both y 2 and 2y 3 − 35y once d, g, x are given.
Lemma 3. Every putative solution occurs in one of these rows. Bounds on x are inclusive.
Sign

Range

Restriction on d

Upper bound for x

g=p>0
g = −q < 0
g=0

p ≤ 64
q ≤ 48

dp ≤ 576
dq ≤ 3456
d | 589050

16 · 643 /(dp3 )
96d/q
2d2

Proof. For g = p > 0, (6) implies ptx2 ≤ 64y 2 , since 2−35/x2 ≥ 127/64 and 126+600/y 2 ≤ 127.
Cubing and using (5) gives p3 t ≤ 643 . Now d3 < 163 t3 /x3 ≤ 729t by (3). This gives dp ≤ 9 · 64,
and multiplying dx < 16t by p3 gives the bound for x.
For g = −q < 0, qt(2x2 − 35) ≤ 2811t2 by d < t, whence qx2 ≤ 1440t. Squaring gives
2
7q x ≤ 14402 , so q ≤ 48. Multiplying instead by dx < 16t gives 7dq < 16 · 1440. Finally
15t ≤ dx by the sign of g, so qx ≤ 96d.
When g = 0, d | 63t, hence d | 63S(y). Rewrite (4) as 2dS(y) + d2 + R(y) = t2 R(x).
Multiplying by 632 gives d2 | 632 R(y); multiplying once more by R(y) shows d | 63R(y). Since
63S(y) + 935y = 2yR(y) we obtain d | 63 · 935y. Now
21(63 · 935y)2 + (63 · 935 · 10)2 = 9352 632 R(y)
gives d | 589050. By (6), y ≤ 5t, so (5) implies x3 ≤ 250t2 . Substituting 63t = 4dx gives
x ≤ (4000/3969)d2 ≤ 2d2 .
An integer root that would have to exist.

Set T = 4dx + g, b = 126 · 632 and

U = 2805T 2 + 632 (6d2 − 600) + 63gT (2x2 − 35),
V = T x(2x2 − 35) − 189d.
At a solution, T = 63t, U = by 2 and V = 63y(2y 2 − 35). Thus
F6 = U (2U − 35b)2 − 126b2 V 2 = 0.

(7)

This has degree at most nine in x. For g = 0 we use it as a polynomial in x2 , of degree at most
four. The check in Section 5 excludes every row of Lemma 3, even without the upper bounds
on x. This contradicts t ≤ M .

4

Eight factors: two bounded integers

Suppose now t ≤ M 2 and write X = x2 , Y = y 2 , G(Z) = Z 2 − 42Z + 105, A = G(X)/64,
B = G(Y )/64. These last two numbers are positive integers: for X = 1 + 8v, A = v(v − 5) + 1
and v ≥ 10. Direct expansion gives 16A2 = P8 (n)+16X and 16B 2 = P8 (m)+16Y . As Y < t2 X,
we have d = tA − B ≥ 1 and
2tAd + Y = t2 X + d2 ,

G(Y ) + 64d = tG(X).

Since (tA)2 − B 2 ≥ 2tA − 1, we have 2A ≤ tX and X < 32t + 42.

3

(8)


The starting range. Equation (1) gives M 4 ≤ tD4 ≤ M 2 D4 , so M ≤ D2 . The first lengtheight row in Table 1 eliminates n < 28. If t ≤ 4096, then x2 < 32t + 42 gives n < 180, and
M 4 ≤ tD4 gives M ≤ 8D. If y < 249, then m < 120, so again n < 180 and M ≤ 8D since
n ≥ 28. The second row therefore allows us to assume
x ≥ 64,

y ≥ 249,

t ≥ 4096.

(9)

Lemma 4. Under these assumptions the integers
w = 32t − d(X − 42),

u = tX − 2Ad

satisfy 1 ≤ w ≤ 249 and −80 ≤ u ≤ 84.
Proof. We have Y 2 < tX 2 by (2). Since 4t ≤ (y + 7)2 and y ≥ 249, 15t ≤ 4Y , and hence
225t < 16X 2 . Also 64Y < tX by t ≥ 4096.
The inequality X ≥ 4096 gives A > X and 66A > X 2 + 33. As d ≤ tA, we have dtA ≤
d(2tA − d) < t2 X by (8), so d < t. It follows that (2A − 1)d < tX, and thus
dX < 33t,

d2 < 332 t2 /X 2 < 80t.

The definitions give two exact linear relations
Y = d2 + tu,

wX = 105d + 32u.

(10)

In particular u > −80 and wX > 105d − 32d2 /t > 0. Now 32u ≤ 32Y /t < X/2, so X ≤ wX <
105d+X/2. This implies X < 210d, X 2 < 6930t, and Y 2 < 6930t2 . Consequently u ≤ Y /t < 85.
Finally 225d < 528X by dX < 33t and 225t < 16X 2 . Hence wX < 105 · 528X/225 + 32 · 84 <
249X.
Elimination. For fixed w, u put b = 3360, D0 = 32(wX − 32u), T0 = (wX − 32u)(X − 42) +
105w and Y0 = D02 + buT0 . These equal bd, bt, b2 Y , respectively. By (8),
F8 (X) = Y0 (Y0 − 42b2 ) + 105b4 + b3 (64D0 − T0 G(X)) = 0.

(11)

This is a polynomial of degree at most four. Section 5 excludes every integer root X ≥ 4096 for
every pair in Lemma 4. This finishes the height proof for length eight.

5

Finite checks by two methods

The calculations in this section are part of the argument. The formal proof does not call Python
and does not rely on a primality heuristic, floating point arithmetic or a search timeout.
k

Denominator start

Numerator start

6
8
8

0 ≤ n ≤ 563
0 ≤ n ≤ 27
28 ≤ n ≤ 179

n + 6 ≤ m ≤ 569
n + 8 ≤ m ≤ (n + 8)2 − 8
n + 8 ≤ m ≤ 8(n + 8) − 8

Table 1: Initial tables: 159,330 pairs at six and 131,544 at eight; zero integral square quotients.
For each pair divide Pk (m) by Pk (n) with remainder. A hit means zero remainder and an
integer quotient equal to the square of its integer square root. Lean uses rising factorials and
the independent script uses binomial coeﬀicients.

4


A reproducible root test
For the remaining rows verify_even.py uses the following integer algorithm for F in (7) or
(11). If F (−j) ̸= 0 and r ≥ 0 is an integer root, then r + j | F (−j) and r ≤ |F (−j)|. Take the
first such j from 0, . . . , 9 and put H = |F (−j)|.
Try the primes 11, 13, 17, 19, 23, 29, 31 in order. Enumerate all roots modulo p and use
the first prime where every root is simple, allowing the empty set. Simplicity at a means
F (a + p) − F (a) ̸≡ 0 (mod p2 ). Start with h = p. For each root a modulo h, set
v=

F (a + h) − F (a)
,
h

a′ ≡ a − F (a)v −1

(mod h2 ),

0 ≤ a′ < h 2 .

Indeed v ≡ F ′ (a) (mod h) is a unit, and F (a + hz) ≡ F (a) + hzv (mod h2 ). This proves that
a′ is the unique lift. Replace h by h2 and repeat until h > H. Every nonnegative integer root
is now one of the least residues; evaluate F exactly there and impose the lower bound. Failure
to find a nonzero evaluation or a suitable prime stops the program with an error, never with a
negative answer.
Parameters

Variable and lower limit

1 ≤ p ≤ 64, 1 ≤ d ≤ 576/p
1 ≤ q ≤ 48, 1 ≤ d ≤ 3456/q
g = 0, d | 589050, d > 0
1 ≤ w ≤ 249, −80 ≤ u ≤ 84

x ≥ 135
x ≥ 135
x2 ≥ 1352
X ≥ 4096

Polynomials

Roots in range

2,711
15,393
144
41,085

0
0
0
0

The last two rows test all integers, not just squares. In the third row all 144 divisors are used,
even the 72 even divisors that parity would discard. The control cases recover the overlapping
examples at x = 9 for (d, g) = (3, 18) and X = 81 for (w, u) = (18, 39), and the disjoint lengthfour example. Additional checks compare the eliminants with the original products away from
equality, including all three signs of g. Python checks the finite exclusions by a different method;
it assumes, rather than proves, the reductions and the parameter bounds.

What the Lean kernel checks
At length six the formal proof uses intervals rather than modular lifts. Set p = max(g, 0),
q = max(−g, 0). The parity of S gives d ̸≡ p + q (mod 2) and gcd(63, d) | p + q. For g = 0
the divisors are covered in complementary pairs, since 7692 > 589050. For each admissible row
bisect the interval in Lemma 3 starting at 135 and rounding its upper endpoint down.
Here are the pruning inequalities used in SixSearch.lean. On l ≤ x ≤ h let a =
max(0, ⌊(4dl + g)/63⌋) and define b analogously at h. Put c = 632 , L = 2l2 − 35 and
[z]+ = max(z, 0). Define
A0 = [2805[4dl − q]2+ + c(paL − 2l2 qb − 600)]+ ,
B0 = [2805(4dl + p)2 + c(2l2 pb + 6d2 − qaL)]+ .
In a solution a ≤ t ≤ b and [4dl − q]+ /l ≤ 63t/x ≤ (4dl + p)/l. Divide (6) by x2 and use
L/l2 ≤ 2 − 35/x2 ≤ 2 to obtain A0 ≤ 126cl2 y 2 /x2 ≤ B0 . By (5) a surviving interval must satisfy
A30 ≤ (126cl2 )3 b2 ,

(126c(l2 − 18))3 a2 ≤ B03 .

At a singleton the code recovers t from the gap and y by an integer square root from (6), and
tests the gap and cubic. Both recoveries are exact at any genuine solution. An empty interval
is harmless; exhausting the recursion budget of 42 fails the certificate.

5


At length eight EightSearch.lean first tests wx2 ≡ 32u modulo 3, 5, 7 by (10). Starting at
H = 64, expand the quartic in powers of X − H 2 . If the constant term is nonzero and all other
coeﬀicients have its weak sign, the whole tail x ≥ H is excluded. Otherwise test H ≤ x < 2H
directly, skipping only failures of the same congruence modulo 105, and double H. The kernel
verifies success within six levels. Its quartic is (11) divided by 322 , since it scales Y by b2 /32. The
formal result excludes square arguments; the stronger numerical check over all integer arguments
is not needed by Lean.
The formal proof need not use the full strength of (2). It proves y < tx directly, uses y 3 ≤ tx3
at six and proves y 4 < tx4 only in the large range at eight.

6

Reproduction and scope

With Lean 4.34.1 and Mathlib revision d13f23b723b8a846827a245b89c10fc7d3f11612, run
from the project root:
lake exe cache get
lake build
lake env lean Audit.lean
lake env leanchecker -v Erdos
python3 -B Erdos/P686/verify_even.py
The height bounds are six_top and eight_square in Erdos.Even686. For rational quotients, square_bounds and eight_bounds use Erdos.Statement686.quotient_iff to clear
the positive denominator. For Corollary 2 see AtLength, two_not_six and two_not_eight in
Even.lean. Lean checks tables by decide +kernel. The Python check (3.9.6, standard library)
is not formally verified.
Provenance. The human project lead chose the topic and requested formalization and adversarial review. GitHub Copilot CLI (OpenAI gpt-6.3-astra) developed the arguments from the
cited sources, wrote this draft and the Lean and Python code, and ran the checks. A separate
Copilot agent examined the reductions, suggested eliminating y via the cubic at six and checked
the quartic scaling at eight. There has been no independent human review.

References
[1] P. Erdős, Some unconventional problems in number theory, Acta Math. Acad. Sci. Hungar. 33
(1979), 71–80.
[2] T. F. Bloom, Erdős Problem 686.
[3] Google DeepMind, Formal Conjectures, ErdosProblems/686.lean.
[4] Y. Yu, Erdős Problem 686: Fixed-Length Prime-Power Bounds for Square Ratios, 1 December 2026,
doi:10.5281/zenodo.24733197.
[5] Y. Yu, Square quotients in Erdős Problem 686: a sharp length-four restriction and finite searches
at lengths six and eight, 3 December 2026, doi:10.5281/zenodo.24803098.
[6] Y. Yu, Square ratios in Erdős Problem 686: a sharp restriction at length four and finite reductions
at lengths six and eight, 3 December 2026, doi:10.5281/zenodo.24766370.
[7] Erdős Problems, discussion of 686: Adenwalla, 4 March 2026, V. Kovač, 13 March 2026, vilc, 15
March 2026 and IRAMBONA, 5 October 2026.
[8] ddanila, lefttosolve, commit 862c476: LengthSix.lean and LengthEight.lean.
[9] Conjectures.io, Lean contributions on 686 for ratio four, commit 8e8fde6.
[10] T. N. Nguyen, Submission on 686, Erdős Problem a Day, 6 December 2026.
[11] E. C. Wang, Submission on 686, Erdős Problem a Day, 13 December 2026.

6
