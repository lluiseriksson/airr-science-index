# Universal Cubic Factorial-Moment Inequality, Bernstein-Secant Dual Certificates, Global Finite-n Stability on F_3^n, Exact AG(3, 3) Cap-Set & Has-Line Spectrum, Breaking 1/(3 q^2) for All q >= 4 (d >= 3), 3/(8 q^2) at (q = 3, d = 2), and the Universal Quarter-Barrier 1/(4 q^2) Across All q >= 3, d >= 2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0G0VDWMF4H96S9G5/](https://airr.science/papers/ARR-2026-0G0VDWMF4H96S9G5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0G0VDWMF4H96S9G5/ARR-2026-0G0VDWMF4H96S9G5-v1.pdf](https://airr.science/papers/ARR-2026-0G0VDWMF4H96S9G5/ARR-2026-0G0VDWMF4H96S9G5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0G0VDWMF4H96S9G5` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** affine subspace statistics, finite fields, cubic factorial moment inequality, Bernstein-Secant dual certificates, AG(3, 3) cap-set spectrum, Bose 1947 cap bound, Bose-Burton theorem, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.15/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260g0vdwmf4h96s9g5.v1](https://n2t.net/ark:/77985/a1arr20260g0vdwmf4h96s9g5.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Cubic Factorial-Moment Inequality, Bernstein-Secant Dual Certificates, Global Finite-n Stability on F_3^n, Exact AG(3, 3) Cap-Set & Has-Line Spectrum, Breaking 1/(3 q^2) for All q >= 4 (d >= 3), 3/(8 q^2) at (q = 3, d = 2), and the Universal Quarter-Barrier 1/(4 q^2) Across All q >= 3, d >= 2. AIRR.SCIENCE, ARR-2026-0G0VDWMF4H96S9G5 (v1). https://airr.science/papers/ARR-2026-0G0VDWMF4H96S9G5/

```bibtex
@article{arr_2026_0g0vdwmf4h96s9g5,
  author  = {Lluis Eriksson},
  title   = {{Universal Cubic Factorial-Moment Inequality, Bernstein-Secant Dual Certificates, Global Finite-n Stability on F_3^n, Exact AG(3, 3) Cap-Set & Has-Line Spectrum, Breaking 1/(3 q^2) for All q >= 4 (d >= 3), 3/(8 q^2) at (q = 3, d = 2), and the Universal Quarter-Barrier 1/(4 q^2) Across All q >= 3, d >= 2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0G0VDWMF4H96S9G5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0G0VDWMF4H96S9G5/},
}
```

## Abstract

For a prime power q = p^e >= 3 and integers n >= d >= 1, let lambda*_q(d, 1) be the asymptotic maximum fraction of d-dimensional affine subspaces in F_q^n intersecting a subset A in a single point, with codimension-d subspace benchmark c_q(d, 0) = prod_{i=1}^d (1 - q^{-i}). Prior work established exactness for all prime powers q >= 7, d >= 2 and for (q, d) = (5, 2), leaving only five open regimes: (3, 2), (3, d >= 3), (4, 2), (4, d >= 3), and (5, d >= 3), with universal bound 7/(40 q^2) across all q >= 3, d >= 2. Prior duals enforced concave quadratics (c_2 <= 0), leaving them blind to third factorial moments. We break this quadratic barrier and advance all five open regimes simultaneously via three elementary mechanisms: (1) Universal Cubic Factorial-Moment Inequality & Bernstein-Secant Dual Engine (all q >= 3, d >= 2): from a(a - 1)(a - 2) <= (q - 3)a(a - 1) + q(q - 1)1[a = q], every A with mu_line(A) < (1 - eta_0) alpha^2 satisfies E[k(k - 1)(k - 2)] <= (q - 2 - eta_0) m_2^hi lambda^2 + m_3^hi lambda^3 + O_{q,d}(q^{-n}), unlocking positive quadratic curvature c_2^+ > 0 certified on every real lambda in [lambda_A, lambda_B] by convex secant bounding of p(lambda) and four positive exact rational degree-3 Bernstein coefficients b_0, b_1, b_2, b_3 > 0, plus universal cubic decreasing-tail monotonicity for all k >= K_0 + 1. (2) Global Finite-n Stability on F_3^n & Exact AG(3, 3) Spectrum: exhaustive 512-subset F_3^2 scan (C_{3,cross} = 1, C_{3,glob} = 7/8), 1-line Matching Pair-Hit, and a direct 1-line vacuous c = d upper-branch contradiction mu_min > M_max (zero grid!) prove finite-n stability on F_3^n up to eta_0 = 157/1000 (d = 2) and 108/1000 (all d >= 3). On AG(3, 3), a 3,865-node AGL(3, 3)-canonical cap-set DFS proves zero line-free 10-sets (Bose's 1947 cap bound inside Lean 4) and exact N_1(S) <= [0, 13, 18, 18, 16, 15, 10, 8, 8, 9] (k = 0..9), while exhaustive planar and 1,794 non-planar checks certify has-line N_1(S) <= [27, 21, 18, 15, 11, 8] (k = 3..8). (3) Five Simultaneous Frontier Surges & Universal Quarter-Barrier 1/(4 q^2): piecewise Bernstein-Secant cubic duals prove lambda*_3(2, 1) <= 5/8 (3/(8 q^2), +114.0%, closing 56.25% of c_3(2, 0)), sup_{d>=3} lambda*_3(d, 1) <= 23/36 (1/(4 q^2), +21.4%), lambda*_4(2, 1) <= 11/15 (4/(15 q^2), +20.0%), sup_{d>=3} lambda*_4(d, 1) <= 35/48 (1/(3 q^2), +14.3%), sup_{d>=3} lambda*_5(d, 1) <= 367/475 (13/(19 q^2), +0.62%), and the zero-exception universal quarter-barrier lambda*_q(d, 1) <= (q - 1)/q - 1/(4 q^2) for all q >= 3, d >= 2 (+42.9% over 7/(40 q^2)). Verified by 20 zero-dependency Lean 4.31.0 theorems (10 zero-axiom + 2 [propext] + 8 [propext, Quot.sound], 0 sorry, 0 Classical.choice) and dual AST-audited zero-float stdlib Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-0G0VDWMF4H96S9G5 v1 [Combinatorics] 7 Dec 2026

Universal Cubic Factorial-Moment Inequality,
Bernstein–Secant Dual Certificates, Global Finite-n
Stability on Fn3 , Exact AG(3, 3) Cap-Set & Has-Line
Spectrum, Breaking 3q12 for All q ≥ 4 (d ≥ 3), 8q32 at
(q = 3, d = 2), and the Universal Quarter-Barrier 4q12
Across All q ≥ 3, d ≥ 2
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
For a prime power q = p ≥ 3 and integers n ≥ d ≥ 1, let λ∗q (n, d, 1, A) be the fraction of affine d-flats F ⊆ Fnq with |F ∩ A| = 1, with asymptotic maximum λ∗q (d, 1) :=
Qd
limn→∞ maxA⊆Fnq λ∗q (n, d, 1, A) and subspace benchmark cq (d, 0) := i=1 (1 − q −i ). Prior
work [13, 15, 16] established exactness λ∗q (d, 1) = cq (d, 0) for all q ≥ 7, d ≥ 2 and for
(q, d) = (5, 2), leaving only five open regimes: (3, 2), (3, d ≥ 3), (4, 2), (4, d ≥ 3), and (5, d ≥ 3),
219
20589
∗
where the sharpest normalized gaps q 2 ( q−1
q − λq (d, 1)) stood at 1250 (q = 3, d = 2), 100000
2
7
17
(q = 3, d ≥ 3), 9 (q = 4, d = 2), 24 (q = 4, d ≥ 3), and 25 (q = 5, d ≥ 3), with universal bound
7
40q 2 across all q ≥ 3, d ≥ 2. Prior duals enforced concave quadratics (c2 ≤ 0), leaving them
blind to third factorial moments and unable to exploit E[k(k−1)] ≈ m2 λ2 > q(q−1) at full-line
weights. We break this quadratic barrier and advance all five open regimes simultaneously
through three elementary mechanisms:
e

(1) Universal Cubic Factorial-Moment Inequality & Bernstein–Secant Dual Engine (∀q ≥
3, d ≥ 2): From the universal integer collinear-triple bound a(a − 1)(a − 2) ≤ (q − 3)a(a −
1) + q(q − 1)1[a = q] (0 ≤ a ≤ q), every A ⊆ Fnq with µline (A) < (1 − η0 )α2 satisfies


2
hi 3
−n
E k(k − 1)(k − 2) ≤ (q − 2 − η0 ) mhi
),
2 λ + m3 λ + O(q
3

3

2

q −1 (q −1)(q −1)
hi
where (mhi
) at d = 2 and (1, 1) for all d ≥ 3. This unlocks
2 , m3 ) = ( q 3 ,
q5
+
positive quadratic curvature c2 > 0 balanced by −c−
3 k(k − 1)(k − 2), certified over every
real λ ∈ [λA , λB ] by bounding the convex Paley–Zygmund function p(λ) above by its
secant line and verifying four exact rational degree-3 Bernstein coefficients b0 , b1 , b2 , b3 > 0,
together with universal cubic decreasing-tail monotonicity for all k ≥ K0 + 1.

(2) Global Finite-n Stability on Fn3 and Exact AG(3, 3) Cap-Set & Has-Line Spectrum: Exhaustive verification of all 512 subsets of F23 confirms C3,cross = 1 and C3,glob = 87 ≤ 1;
4
13
combined with 1-line Matching Pair-Hit (ppair ≥ 39
at d = 2, ≥ 120
for d ≥ 3) and
a direct 1-line vacuous upper-branch contradiction µmin > Mmax at c = d (zero grid!),
157
this yields global finite-n stability on Fn3 (zero 3−n error) up to η0 = 1000
(d = 2) and
108
η0 = 1000 (all d ≥ 3). On AG(3, 3), an AGL(3, 3)-canonical 3,865-node cap-set DFS
proves zero line-free 10-sets (Bose’s 1947 cap bound [1] inside Lean 4) and exact maxima N1 (S) ≤ [0, 13, 18, 18, 16, 15, 10, 8, 8, 9] (k = 0 . . . 9), while exhaustive planar and 1,794
non-planar checks certify exact has-line maxima N1 (S) ≤ [27, 21, 18, 15, 11, 8] (k = 3 . . . 8).

1


(3) Five Simultaneous Frontier Surges and the Universal Quarter-Barrier 4q12 Across All q ≥
3, d ≥ 2: Piecewise Bernstein–Secant cubic duals prove
5
3
2
= ,
−
3 8 · 32
8
11
4
3
=
λ∗4 (2, 1) ≤ −
,
4 15 · 42
15
367
13
4
=
.
sup λ∗5 (d, 1) ≤ −
2
5
19
·
5
475
d≥3
λ∗3 (2, 1) ≤

23
1
2
=
−
,
2
3
4
·
3
36
d≥3
35
1
3
=
sup λ∗4 (d, 1) ≤ −
,
2
4
3
·
4
48
d≥3
sup λ∗3 (d, 1) ≤

Hence (q = 3, d = 2) jumps +114.0% over [4] (closing 56.25% of the exact c3 (2, 0) = 16
27
gap), q ≥ 4 breaks 4q12 for all d ≥ 2 and 3q12 for all d ≥ 3, and the zero-exception universal
7
1
bound across all prime powers q ≥ 3, d ≥ 2 leaps +42.9% from 40q
2 straight over 5q 2 and
1
2
9q 2 to the quarter-barrier 4q 2 .
All 20 formally audited theorems in Table 3 are verified in zero-dependency Lean 4.31.0
(0 sorry, 0 warnings, 0 Classical.choice, 0 Lean.ofReduceBool, zero hardcoded drop
lookup tables, with the AG(3, 3) spectrum proved exhaustively inside the same kernel and four
proved special-case caps from [15] encoded as named guards in planarN1UbC54 and dropC54),
while the finite-geometry and probabilistic reductions of Theorems 1–3 are proved in the
text; all computations are independently cross-checked by dual AST-audited zero-float stdlib
Python verifiers.

1

Introduction and Main Results

For a prime power q = pe ≥ 3 and integers n ≥ d ≥ 1, let Aff q (n, d) denote the family of
d-dimensional affine subspaces (d-flats) of Fnq . For A ⊆ Fnq , define
λ∗q (n, d, 1, A) :=

{F ∈ Aff q (n, d) : |F ∩ A| = 1}
,
|Aff q (n, d)|

λ∗q (d, 1) := lim maxn λ∗q (n, d, 1, A).
n→∞ A⊆Fq

A codimension-d affine subspace V ⊆ Fnq attains λ∗q (n, d, 1, V ) = p1 (n, d), where
d
Y

cq (d, 0)
1 − q −i
−→ cq (d, 0) :=
−(n−j) )
j=0 (1 − q
i=1

p1 (n, d) := Qd−1

(n → ∞).

The Bose–Burton theorem [2] yields the ceiling λ∗q (d, 1) ≤ q−1
q . Recent work [4, 5, 6, 7, 8, 9, 10,
∗
11, 12, 13, 14, 15, 16] determined λq (d, 1) = cq (d, 0) exactly for all prime powers q ≥ 7, d ≥ 2
and for (q, d) = (5, 2), leaving only five open regimes: (q, d) = (3, 2), (3, d ≥ 3), (4, 2), (4, d ≥ 3),
and (5, d ≥ 3). In [16], introducing F∗q -averaged spectral gaps lifted q = 4 to 9q22 (d = 2) and
17
809
7
∗
(d ≥ 3) and q = 5, d ≥ 3 to 25q
2 , leaving the ternary case q = 3 (λ3 (2, 1) ≤ 1250 , normalized
24q 2
219
64379
20589
gap 1250
, and supd≥3 λ∗3 (d, 1) ≤ 100000
, gap 100000
[4]) as the sole bottleneck holding the universal
7
bound across all q ≥ 3, d ≥ 2 at 40q2 .
The core obstruction in every prior dual framework was the concavity restriction c2 ≤ 0 on the
test polynomial g(k) = c0 +c1 k+c2 k(k−1): because a full line (k = q) incurs a negative drop −εq,d
while E[k(k −1)] ≈ m2 λ2 rises quadratically past q(q −1), a concave quadratic is forced downward
near λ ∈ [q, q + 1] and cannot separate full lines from larger intersections without high η0 . Here
we eliminate this structural obstruction by bounding the third factorial moment E[k(k −1)(k −2)]
universally in terms of λ2 , λ3 , and η0 , unlocking positive quadratic curvature c+
2 > 0 stabilized by
−c−
k(k
−1)(k
−2)
and
certified
across
every
real
λ
∈
[λ
,
λ
]
via
a
4-coefficient
Bernstein–Secant
A B
3
certificate.

2


1.1

Statements of the Main Theorems

For nonempty A ⊆ Fnq of density α := |A|/q n , define B := {(x, y) ∈ A2 : x ̸= y, ℓ(x, y) ̸⊆ A}
(where ℓ(x, y) := {(1 − t)x + ty : t ∈ Fq }), µline (A) := |{L ∈ Aff q (n, 1) : L ⊆ A}|/|Aff q (n, 1)|, and
for a uniform random (d + 1)-flat W ∈ Aff q (n, d + 1), set k := |W ∩ A| and λ := E[k] = q d+1 α.
Define the moment constants

hi
hi
(mlo
2 , m2 , m3 ) :=

 3
3
3
2


 q − 1 , q − 1 , (q − 1)(q − 1) ,


3
3
5

q
q
 q4 − 1





,
1,
1
,
q4

q

d = 2,
d ≥ 3.

Theorem 1 (Universal Cubic Factorial-Moment Inequality & Bernstein–Secant Dual Engine).
Let q ≥ 3 be a prime power and n ≥ d + 1 ≥ 3.
(A) (Universal collinear-triple bound): For every integer a ∈ {0, 1, . . . , q},
a(a − 1)(a − 2) ≤ (q − 3) a(a − 1) + q(q − 1) 1[a = q],

(1)

with equality at a ∈ {0, 1, q − 1, q} (and hence also at a = 2 when q = 3).
(B) (Universal cubic factorial-moment bound): For every nonempty A ⊆ Fnq with µline (A) <
(1 − η0 )α2 (η0 ∈ [0, 1)), a uniform random (d + 1)-flat W ∈ Aff q (n, d + 1) with k = |W ∩ A|
and λ = q d+1 α satisfies
E k(k − 1)(k − 2) ≤ (q − 2 − η0 ) m2 (n, d) λ2 + m3 (n, d) λ3 ,


(2)


n

d+1

2n

d+1

d+1

d

(q
−1)
q (q
−1)(q −1)
hi
where m2 (n, d) := qqd+1
→ q qd+1−1 ∈ [mlo
2 , m2 ] and m3 (n, d) := q 2d+1 (q n −1)(q n −q) →
(q n −1)
(q d+1 −1)(q d −1)
−n ) moment error uniformly over
≤ mhi
3 as n → ∞ (for fixed d, with Oq,d (q
q 2d+1

bounded λ).
(C) (Bernstein–Secant certificate and cubic tail monotonicity): Fix [λA , λB ] ⊂ (0, ∞), target
−
− −
+
τ > 0, integer K0 ≥ 2q, and real parameters c0 , c1 ∈ R, c+
2 , c2 , c3 , γ ≥ 0 with c2 := c2 − c2 .
(1−η )mhi λ2

d0

q −1
0
2
Let g(k) := c0 + c1 k + c2 k(k − 1) − c−
3 k(k − 1)(k − 2) and p(λ) := q(q−1)+dden λ (dden := q d0
for d0 ∈ {2, 3}). If:

(i) g(k) dominates the pointwise drop lower bounds for all k ≤ K0 (both line-free and hasline with Paley–Zygmund weight −γwu , plus g(q) − γ ≤ −εq,d0 at k = q);
−
(ii) if c−
3 > 0, then 2c2 ≤ 3c3 (2K0 + 1), ∆g(K0 + 1) ≤ 0, and g(K0 + 1) ≤ dropjp (q, K0 +
2

(c1 −c2 )
1) (while if c−
3 = 0, then c2 < 0 and the quadratic vertex satisfies c0 + −4c2
dropjp (q, K0 + 1));

≤

A)
(iii) writing sp (λ) := p(λA ) + p(λλBB)−p(λ
(λ − λA ) for the secant line of the convex function
−λA
p(λ) on [λA , λB ], the cubic polynomial


− hi
−
− hi 3
lo
hi
2
Q3 (λ) − τ := c0 − γsp (λ) − τ + c1 λ + c+
2 m2 − c2 m2 − c3 (q − 2 − η0 )m2 λ − c3 m3 λ


has all four degree-3 Bernstein coefficients on [λA , λB ] strictly positive (b0 , b1 , b2 , b3 > 0);
then Q3 (λ) > τ for every real λ ∈ [λA , λB ], g(k) ≤ dropjp (q, k) for every integer k ≥ K0 + 1,
∗
and every A ⊆ Fnq with µline (A) < (1 − η0 )α2 and λ ∈ [λA , λB ] satisfies q−1
q − λq (n, d, 1, A) ≥
τ + on (1).
Theorem 2 (Global Finite-n Stability on Fn3 and Exact AG(3, 3) Cap-Set & Has-Line Spectrum).

3


(A) (Global finite-n stability on Fn3 , zero 3−n error): Exhaustive verification of all 512 subsets of
F23 confirms C3,cross = 1 and C3,glob = 87 ≤ 1, so every nonempty A ⊆ Fn3 with |B| ≤ η0 |A|2
and every v ∈ Fn3 \ {0} satisfies ptr (v)(1 − ptr (v)) ≤ η0 . Let n ≥ d ≥ 2 and let A ⊆ Fn3 be
nonempty with λ∗3 (n, d, 1, A) ≥ p1 (n, d) and µline (A) ≥ (1 − η0 )α2 , where
η0 =

157
1000

(d = 2),

or

η0 =

108
1000

(all d ≥ 3).

√

0
Then W := {v ∈ Fn3 : ptr (v) ≥ r+ (η0 )} (with r± (η0 ) := 1± 1−4η
) is an exact codimension2
5
277
< 18
(d =
d F3 -subspace, its dominant coset V satisfies ∆1 (A, V ) := |A△V |/|V | < 1000
180
1803
2) or ∆1 (A, V ) < 1000 < 10000 (d ≥ 3), and A is a codimension-d affine subspace with
λ∗3 (n, d, 1, A) = p1 (n, d).

(B) (Exact AG(3, 3) cap-set and has-line tangent-plane spectrum): For every S ⊆ AG(3, 3), let
N1 (S) be the number of affine 2-planes H ⊆ AG(3, 3) (out of 39) with |H ∩ S| = 1.
(i) If S is line-free (a cap in AG(3, 3)), then |S| ≤ 9 (recovering Bose’s 1947 cap bound [1]
by an exhaustive 3,865-node AGL(3, 3)-canonical DFS inside Lean 4) and
max

S⊆AG(3,3) line-free
|S|=k

N1 (S) = 0, 13, 18, 18, 16, 15, 10, 8, 8, 9

(k = 0, 1, . . . , 9).


(ii) If S contains at least one full affine line, then for k = 3, 4, 5, 6, 7, 8,
max

N1 (S) = 27, 21, 18, 15, 11, 8 ,


S⊆AG(3,3) has-line
|S|=k

verified exhaustively over all planar and all 1 + 22 + 231 + 1,540 = 1,794 AGL(3, 3)canonical non-planar has-line subsets.
Theorem 3 (Five Simultaneous Frontier Surges and the Universal Quarter-Barrier 4q12 ). For all
prime powers q ≥ 3 and integers d ≥ 2:
2
3
5
−
= = 0.6250,
2
3 8·3
8
2
1
23
∗
sup λ3 (d, 1) ≤ −
=
≈ 0.63889,
2
3 4·3
36
d≥3
3
4
11
λ∗4 (2, 1) ≤ −
=
≈ 0.73333,
2
4 15 · 4
15
3
1
35
sup λ∗4 (d, 1) ≤ −
=
≈ 0.72917,
2
4 3·4
48
d≥3
4
13
367
sup λ∗5 (d, 1) ≤ −
=
≈ 0.77263,
2
5
19
·
5
475
d≥3
λ∗3 (2, 1) ≤

809
+114.0% over 1250
of [4] ,

(3)

64379
of [4] ,
+21.4% over 100000


(4)

+20.0% over 9q22 of [16] ,

(5)

7
+14.3% over 24q
2 of [16] ,


(6)

17
+0.62% over 25q
2 of [16] .

(7)


Combined with exactness λ∗q (d, 1) = cq (d, 0) for q ≥ 7, d ≥ 2 [13] (where q 2 ( q−1
q − cq (d, 0)) ≥
q−1
6
4
q ≥ 7 ) and for (q, d) = (5, 2) [15] (normalized gap 5 ), every prime power q ≥ 3 and every
d ≥ 2 satisfy the zero-exception universal hierarchy:

λ∗q (d, 1) ≤


q−1
1


−
,


q
4q 2




q−1
4



−
,

2

q
15q
q
−
1
1



− 2,


q
3q




q−1
13



−
,
q
19q 2

∀ q ≥ 3, d ≥ 2
∀ q ≥ 4, d ≥ 2,
∀ q ≥ 4, d ≥ 3,
∀ q ≥ 5, d ≥ 2.

4

7
(+42.9% over 40q
2 of [16]),

(8)


Cycle 55: Universal Cubic Factorial-Moment Inequality, Exact AG(3; 3) Cap-Set Cliffs, and Universal Quarter-Barrier 1=(4q 2 )
©

ª

(b) All 5 open 3; 4; 5 regimes surge at once
cq (d0 ; 0) exact gap
Universal 1=4 barrier

Prior (C42 / C54)
Cycle 55 (new)

´

0.25

0.8

13=19

(+0.6%)

³

No line-free
k ¸ 10
(Bose cap)

0.4

0.6

0.2

0.4

0.0

−0.2
0

Exact AG(3; 3) cap-set (k ∙ 9)
Prior analytical cliff (k ¸ 6)
Exact has-line (3 ∙ k ∙ 8)

1

2

3

4

5

6

7

8

9

10

0.0

Single-cycle universal leap (+42.9%):
² 8q ¸ 3; d ¸ 2: 1=(4q 2 )
² 8q ¸ 4; d ¸ 2: 4=(15q 2 )
² 8q ¸ 4; d ¸ 3: 1=(3q 2 )
² (q = 3; d = 2): 3=(8q 2 ) ( ∙ 5=8)

0.20

3=8

(+114%)

1=3

4=15

1=4

(+20%)

(+21%)

(+14%)

1=6

q=3
d=2

q=3
d¸3

q=4
d=2

q=4
d¸3

q=5
d¸3

0.00

7=40

1=9

0.10
0.05

1=4

1=7

0.15

0.2

Subset size k = jW \ Aj in AG(3; 3)

(c) Universal bound leaps +42:9% to 1=(4q 2 )
0.30

1.0

Normalized gap q 2 q ¡q 1 ¡ ¸q¤ (d; 1)

Exact deficit 23 ¡ N391(S)

0.6

1.2

Universal constant c in q ¡q 1 ¡ qc2

(a) Exact AG(3; 3) cap-set & has-line cliffs

1=12
1=19

C48

1=(5q 2 ) milestone (skipped!)
1=(4q 2 ) quarter-barrier (BROKEN!)
Universal (8q ¸ 3; d ¸ 2)

C49

C50

C52

C53

Verified AIRR release cycle

C54

C55

Figure 1: Cycle 55 breakthroughs. (a) Exact AG(3, 3) cap-set (3,865-node DFS, zero linefree k ≥ 10 sets) and has-line (3 ≤ k ≤ 8) tangent-plane drop spectra versus prior generic
bounds [16]. (b) Simultaneous Cycle 55 advances across all five remaining open {3, 4, 5} regimes
∗
(Prior C42/C54 vs. Cycle 55 normalized gaps q 2 ( q−1
q − λq (d, 1)) and exact subspace benchmarks
cq (d0 , 0)), led by (q = 3, d = 2) surging +114.0% to 8q32 and (q = 4, d ≥ 3) breaking 3q12 .
(c) Progression of the zero-exception universal bound c/q 2 across all prime powers q ≥ 3, d ≥ 2
1
1
7
1
from Cycle 48 ( 19q
2 ) to Cycle 55 ( 4q 2 ), leaping +42.9% over Cycle 54’s 40q 2 straight across 5q 2
and 9q22 .

2

Proof of Theorem 1: Universal Cubic Moment and Bernstein–
Secant Engine

Proof of Theorem 1. Part (A): For a = q, both sides of (1) equal q(q−1)(q−2). For 0 ≤ a ≤ q−1,
we have a(a − 1) ≥ 0 and a − 2 ≤ q − 3, so a(a − 1)(a − 2) ≤ (q − 3)a(a − 1) (formalized for all
integers q ≥ 3, 0 ≤ a ≤ q in Lean 4 Theorem 5).
Part (B): For a uniform random (d + 1)-flat W ∈ Aff q (n, d + 1), the third factorial moment
E[k(k − 1)(k − 2)] counts ordered triples (x, y, z) ∈ A3 of pairwise distinct points weighted by
P[{x, y, z} ⊆ W ]. Partition these ordered triples into collinear and non-collinear triples:
• Collinear triples: Every ordered collinear triple lies on a unique affine line L ∈ Aff q (n, 1),
and {x, y, z} ⊆ W holds if and only if L ⊆ W , which occurs with probability π2 (n, d) :=
q d+1 (q d+1 −1)
= π1 (n, d)2 m2 (n, d) (where π1 (n, d) := q d+1−n ). Letting aL := |L∩A| ∈ {0, . . . , q}
q n (q n −1)
and summing (1) over all L ∈ Aff q (n, 1) gives
X

aL (aL − 1)(aL − 2) ≤ (q − 3)

L

X

aL (aL − 1) + q(q − 1) Lfull (A),

L

where Lfull (A) := |{L ∈ Aff q (n, 1) : L ⊆ A}| = µline (A) |Aff q (n, 1)|. Because every ordered
P
pair of distinct points of A determines a unique line, L aL (aL − 1) = |A|(|A| − 1) ≤ |A|2 .
n (q n −1)
Moreover, |Aff q (n, 1)| = q q(q−1)
, so the hypothesis µline (A) < (1 − η0 )α2 yields
q(q − 1) Lfull (A) = µline (A) q n (q n − 1) < (1 − η0 )α2 q n (q n − 1) < (1 − η0 )|A|2 .
Multiplying by π2 (n, d) = m2 (n, d) π1 (n, d)2 bounds the collinear contribution by (q − 2 −
η0 )m2 (n, d)λ2 .
• Non-collinear triples: Any three non-collinear points span a unique 2-flat Π ∈ Aff q (n, 2), and
Π ⊆ W holds with probability
π3nc (n, d) :=

q d+1 (q d+1 − 1)(q d+1 − q)
= π1 (n, d)3 m3 (n, d).
q n (q n − 1)(q n − q)
5


Since there are fewer than |A|3 non-collinear ordered triples in A3 , their contribution is strictly
below π3nc (n, d)|A|3 = m3 (n, d)λ3 .
d+1

hi
Adding the two contributions gives (2). As n → ∞, m2 (n, d) → q qd+1−1 ∈ [mlo
2 , m2 ] and
d+1

d

−1)
m3 (n, d) → (q q−1)(q
≤ mhi
2d+1
3 (with equality at d = 2 and strict inequality < 1 for all d ≥ 3).
Part (C): For any k ≥ 0, the discrete forward differences of g(k) = c0 + c1 k + c2 k(k − 1) −
c−
3 k(k − 1)(k − 2) are

∆g(k) := g(k +1)−g(k) = c1 +2c2 k −3c−
3 k(k −1),

∆2 g(k) := ∆g(k +1)−∆g(k) = 2c2 −6c−
3 k.

−
When c−
3 > 0 and 2c2 ≤ 3c3 (2K0 + 1), every k ≥ K0 + 1 satisfies 2k ≥ 2K0 + 2 > 2K0 + 1,
2
hence ∆ g(k) ≤ 0. By induction from ∆g(K0 + 1) ≤ 0, we obtain ∆g(k) ≤ 0 and therefore
g(k) ≤ g(K0 +1) ≤ dropjp (q, K0 +1) ≤ dropjp (q, k) for every k ≥ K0 +1 (using strict monotonicity
of dropjp (q, k) for k > q; formalized in Lean 4 Theorems 7 and 14). When c−
3 = 0 and c2 < 0,
2

−c2 )
≤ dropjp (q, K0 + 1).
g(k) is bounded globally by its vertex c0 + (c1−4c
2
Next, recall from [15, 16] that for any W ∈ Aff q (n, d + 1) containing a full line L ⊆ A,
d
−n ) (since each x ∈ A \ L
conditioning on L ⊆ W yields E[|W ∩ A| − q | L ⊆ W ] = q q−1
d λ + O(q
d+1

d0

d

−q
≥ dden := q qd−1
belongs to W with probability q qn −q
). Because q q−1
for all d ≥ d0 , we have
d
0
both:
d

(1) M (λ) := q(q − 1) + q q−1
d λ ≥ Mmin := q(q − 1) + dden λA on [λA , λB ], so the Paley–Zygmund
weight wu (λ) := max(0, 1 − u/M (λ))2 satisfies −γwu (λ) ≤ −γ max(0, 1 − u/Mmin )2 ; and
2

)m2 (n,d)λ
, while the Paley–Zygmund weighted
(2) P[W contains a full line] ≤ E[Lfull1 (W )] ≤ (1−η0q(q−1)

line expectation satisfies E 1[Lfull (W ) ≥ 1] wk−q (λ) ≤ (1−η0 )m2 q(n,d)λ
d −1


q(q−1)+

qd

2

λ

≤ p(λ) + O(q −n )

−n )).
(by [15, Lemma 4] and m2 (n, d) ≤ mhi
2 + O(q

For a = q(q − 1) > 0 and b = dden > 0, the exact midpoint identity (formalized over any
OrderedCommRing in Lean 4 Theorem 13)
(2a+b(x1 +x2 )) a(x21 +x22 )+bx1 x2 (x1 +x2 ) −(x1 +x2 )2 a2 +ab(x1 +x2 )+b2 x1 x2 = a2 (x1 −x2 )2 ≥ 0


2

λ
implies strict convexity of λ 7→ a+bλ
on (0, ∞), so p(λ) ≤ sp (λ) for all λ ∈ [λA , λB ]. Taking
expectations of the pointwise lower bound drop(W ) ≥ g(k) − γ1[Lfull (W ) ≥ 1] wk−q (λ) using
2
hi 2
−n ), (2), c+ , c− , c− , γ ≥ 0,
E[k] = λ, E[k(k −1)] = m2 (n, d)λ2 +Oq,d (q −n ) ∈ [mlo
2 λ , m2 λ ]+Oq,d (q
2
2
3
and p(λ) ≤ sp (λ) yields (for fixed d as n → ∞)

q−1
− λ∗q (n, d, 1, A) = E[drop(W )] ≥ Q3 (λ) + Oq,d (q −n ).
q
Finally, substituting λ = (1 − t)λA + tλB (t ∈ [0, 1], h := λB − λA ) rewrites Q3 (λ) − τ =
d0 + d1 t + d2 t2 + d3 t3 , which by the exact degree-3 Bernstein identity (formalized over any
OrderedCommRing in Lean 4 Theorem 6) equals
b0 (1 − t)3 + 3b1 t(1 − t)2 + 3b2 t2 (1 − t) + b3 t3 ,
with b0 = d0 , b1 = d0 + d31 , b2 = d0 + 2d13+d2 , and b3 = d0 + d1 + d2 + d3 . Since (1 − t)3 + 3t(1 −
t)2 + 3t2 (1 − t) + t3 = 1 and all terms are nonnegative on t ∈ [0, 1], b0 , b1 , b2 , b3 > 0 certifies
Q3 (λ) − τ ≥ min(b0 , b1 , b2 , b3 ) > 0 for every real λ ∈ [λA , λB ].

6


3

Proof of Theorem 2: Global Fn3 Stability and Exact AG(3, 3)
Spectrum

3.1

Global Finite-n Stability on Fn3 (Zero 3−n Error)

For A ⊆ Fn3 and v ∈ Fn3 \ {0}, write G(v) := {x ∈ A : x + v ∈ A}, H(v) := A \ G(v), and
ptr (v) := |G(v)|/|A|. Since F∗3 = {1, −1} and x + v ∈ A ⇐⇒ (x + v) − v ∈ A, we have
ptr (−v) = ptr (v) identically.
Lemma 1 (Exact F23 Column-Profile Constant C3,cross = 1, C3,glob = 87 ). For every n ≥ 1, every
nonempty A ⊆ Fn3 with |B| ≤ η0 |A|2 , and every v ∈ Fn3 \ {0}, ptr (v)(1 − ptr (v)) ≤ η0 .
Proof. Partition Fn3 into v-lines {Li } and decompose G(v) × H(v) across pairs of v-lines (Li , Lj ).
For i = j (a single v-line with ai := |Li ∩ A|), if ai ∈ {0, 3} then Gi × Hi = ∅, while if ai = 2
then |Gi × Hi | = 1 and Li contributes 2 ordered bad pairs in B (and ai = 1 has Gi = ∅). For
unord (Π)
i ̸= j, the 2-plane Π = span(Li , Lj ) is isomorphic to F23 with vertical direction v. Write Bcross
unord
unord
unord
and Btot (Π) = Bvert (Π) + Bcross (Π) for the counts of unordered bad pairs inside Π (half the
corresponding ordered counts in B). An exhaustive scan of all 29 − 1 = 511 nonempty subsets of
F23 (Lean 4 Theorem 8 and verify_independent.py) confirms that every subset satisfies both the
unord (Π) ≥ 1 GH
unord
cross-column bound Bcross
cross (Π) (i.e. 2Bcross (Π) ≥ GHcross (Π), giving C3,cross = 1,
2
attained exactly at sorted column profiles (1, 2, 2), (2, 2, 2), (2, 2, 3), (2, 3, 3)) and the global plane
7
unord (Π) ≥ 4 GH (Π) (i.e. 2B unord (Π) ≥ 8 GH (Π), giving C
bound Btot
tot
tot
3,glob = 8 ≤ 1, attained
tot
7
7
unord
unord
uniquely at (2, 3, 3) where Bcross = 3, Bvert = 1, GHtot = 7). Summing ordered bad pairs
over all v-lines and all 2-planes containing v-lines (each unordered pair of distinct v-lines lies in
a unique such 2-plane) yields |B| ≥ |G(v)| |H(v)|, hence ptr (v)(1 − ptr (v)) ≤ η0 .
Proof of Theorem 2(A). Let A ⊆ Fn3 satisfy λ∗3 (n, d, 1, A) ≥ p1 (n, d) > clb (with clb = 16
27 at d = 2
5601
5601
and clb = 10000
< c3 (∞, 0) for d ≥ 3; the 15-term Euler product tail certifies c3 (∞, 0) > 10000
in
2
2
−n
Lean 4 Theorem 10) and µline (A) ≥ (1−η0 )α , so |B| ≤ η0 |A| with zero
3 error [7, Lemma 1(i)].
√
157
108
0
Both η0 = 1000
and η0 = 1000
satisfy η0 < 92 . Let r± := r± (η0 ) = 1± 1−4η
; then 2r− < r+ . By
2
n
Lemma 1, every v ∈ F3 satisfies ptr (v) ∈ [0, r− ] ∪ [r+ , 1]. Hence W := {v ∈ Fn3 : ptr (v) ≥ r+ } is
closed under negation and addition (if u, v ∈ W , then ptr (u+v) ≥ 2r+ −1 > r− since 2r− < r+ and
r+ + r− = 1, forcing u + v ∈ W ), so W is an exact F3 -subspace of codimension c := n − dim(W ).
Because F3 has odd characteristic, midpoint additive energy [11] (using x + y = 2z ⇐⇒
P
{x, y, z} is a full line when x ̸= y, plus (x, x)) gives v∈Fn3 ptr (v)2 ≥ (1 − η0 )2 |A| with zero 3−n
error. Writing M := |A|/|W | and splitting into v ∈ W (ptr (v) ≤ 1) and v ∈
/ W (ptr (v) ≤ r− )
yields
|W |
(1 − η0 )2 − r−
1
≥ σ0 :=
=⇒ M ≤
< Mmax .
|A|
1 − r−
σ0
Let C1 , C2 , . . . be the cosets of W sorted by descending density ρi := |A ∩ Ci |/|W | ( i ρi = M ,
P 2
|A| 1 P
2
v∈W ptr (v) ≥ σ0 M ), and set V := C1 . Every v ∈ W satisfies ptr (v) ≥
i ρi = |W | |W |
1 P 2
r+ ; averaging ptr (v) over v ∈ W gives M
i ρi ≥ r+ , whence ρ1 ≥ r+ . We eliminate every
codimension c ̸= d via the exact rational inequalities audited in Table 1 (Lean 4 Theorems 9–10):
P

• Case c < d: For a uniform random d-flat F ∈ Aff 3 (n, d), the event F ∩V = ∅ occurs only when
F projects into a proper affine subspace of Fn3 /W ∼
= Fc3 missing V /W , which has probability
d−1
c
P[F ∩ V = ∅] < 3 2−1 · 3−d ≤ 3 2·3d−1 < 61 (as in [13, Lemma 4] and [16, Section 2]). On the
complementary event F ∩ V ̸= ∅, we have dim(F ∩ V ) ≥ d − c ≥ 1; picking a uniform random
line L ⊆ F ∩V yields a uniform random line of V , and any 3-point line L ⊆ V with |F ∩A| = 1
satisfies |L ∩ A| ≤ 1, hence 2 1[|L ∩ A| ≤ 1] ≤ |L ∩ (V \ A)|. Taking expectations over L ⊆ V
gives P[|F ∩ A| = 1, F ∩ V ̸= ∅] ≤ 32 (1 − ρ1 ) ≤ 32 r− . Combining both contributions yields
λ∗3 (n, d, 1, A) < 61 + 32 r− < clb .

7


Table 1: Exact zero-float stability audit for Fn3 (Theorem 2(A), Lean 4 Theorems 9–10, zero 3−n
error; all codimension c ̸= d upper bounds lie strictly below clb , the c = d upper branch is vacuous
via µmin > Mmax , and ∆1 < ∆cap
< 32 (2clb − 1)).
1
Regime

η0

clb

Mmax

ppair

Fn
3, d = 2
Fn
3, d ≥ 3

157
1000
108
1000

16
(0.5926)
27
5601
(0.5601)
10000

157
100
131
100

4
39
13
120

c<d
0.4592
0.3515

c ≥ d+2
0.1735
0.1449

c = d+1 (match)

µmin (> Mmax )

∆1

Basin

0.4640
0.4024

16099
(1.8896)
8520
2192
(2.2254)
985

313951
277
(< 1000
)
1135000
5263
180
(< 1000
)
29375

5
(0.2778)
18
1803
(0.1803)
10000

• Case c ≥ d + 2: By Markov’s inequality on |F ∩ A|, λ∗3 (n, d, 1, A) ≤ E[|F ∩ A|] = 3d−c M ≤
1
9σ0 < clb .
• Case c = d + 1: A d-flat F either is non-transverse to W (contributing at most r− M/3 < clb
by the H(v) shift bound [15]) or is transverse to W , intersecting each coset Ci in Xi ∈ {0, 1}
d −1
points with P[Xi = 1] = ρi /3 and P[Xi = Xj = 1] = ρi ρj ppair (d), where ppair (d) = 3(33d+1
≥
−1)
4
13
ppair (d0 ) (= 39
for d ≥ 2 and 120
for d ≥ 3, proved for all d ≥ d0 in Lean 4 Theorem 8).
P
P
P
Applying the 1-line Matching Pair-Hit inequality [16] 1[ Xi = 1] ≤ Xi − 2 r≥1 X2r−1 X2r
P
P
and 2 r≥1 ρ2r−1 ρ2r ≥ i≥2 ρ2i ≥ σ0 M 2 − 1 yields

λ∗3 (n, d, 1, A) ≤

M
− ppair (d0 ) (σ0 M 2 − 1).
3

Since 6 ppair (d0 ) σ0 Mmax < 1, the right-hand side is strictly increasing on [0, Mmax ] and attains
its maximum at the single endpoint M = Mmax , where it lies strictly below clb .
• Case c = d: Letting s := 1 − ρ1 /M ∈ [0, 1 − r+ /Mmax ), the exact 3-bucket inequality [13, 16]
gives
2·3 2
s − 2s + η0 = 3s2 − 2s + η0 ≥ 0.
q3 (s) :=
3−1
Since q3 (slo ) < 0 and q3 (shi ) < 0, the mass fraction s must satisfy either s ≤ slo or s ≥ shi .
However, on the upper branch s ≥ shi , we would have
M=

ρ1
r+
≥
=: µmin > Mmax > M
1−s
1 − shi

2192
(equivalently shi > 1 − r+ /Mmax : µmin = 16099
8520 ≈ 1.8896 > 1.57 at d = 2 and µmin = 985 ≈
2.2254 > 1.31 for d ≥ 3; Table 1), an immediate contradiction eliminating the upper branch
in one line without any grid. Thus s ≤ slo , yielding

∆1 (A, V ) =

|A△V |
1 − 2slo
3
< (2clb − 1),
= 1 − ρ1 + (M − ρ1 ) ≤ 1 − r+
< ∆cap
1
|V |
1 − slo
2

which places A strictly inside the exact L1 uniqueness basin of [6, Theorem 2], forcing A = V
and λ∗3 (n, d, 1, A) = p1 (n, d).

3.2

Exact AG(3, 3) Cap-Set and Has-Line Spectrum

Proof of Theorem 2(B). Identify AG(3, 3) = F33 with {0, 1, . . . , 26} via (x, y, z) 7→ 9x + 3y + z.
The 39 affine 2-planes are given by ax + by + cz = d over the 13 normalized nonzero vectors
(a, b, c) ∈ PG(2, 3) and d ∈ F3 .
(i) Line-free subsets (caps): For k ∈ {0, 1, 2}, AGL(3, 3) acts transitively on k-subsets, giving
exact values N1 (∅) = 0, N1 ({0}) = 13, and N1 ({0, 1}) = 18. Every line-free k-subset with k ≥
3 contains three non-collinear points, which AGL(3, 3) maps to {(0, 0, 0), (0, 0, 1), (0, 1, 0)} =
{0, 1, 3} (forbidding the third collinear points 2 = (0, 0, 2), 6 = (0, 2, 0), and 8 = (0, 2, 2)). An
8


exhaustive depth-first search extending {0, 1, 3} by strictly increasing indices p ∈ {4, . . . , 26}
while banning every third point −(p + q) mod 3 visits exactly 3,865 nodes, terminates with
zero line-free subsets of size k = 10 (re-proving Bose’s 1947 cap bound [1] inside Lean 4),
and verifies the exact upper bounds N1 (S) ≤ [18, 16, 15, 10, 8, 8, 9] for k = 3 . . . 9 (Lean 4
Theorem 11, using exact Base-16 packed GMP Nat plane counters with zero bitwise overhead;
attainment is confirmed in verify_zero_float.py).
(ii) Has-line subsets (k = 3 . . . 8): Any S ⊆ AG(3, 3) containing a full line L can be mapped by
AGL(3, 3) so that L = {0, 1, 2}. For k = 3, N1 ({0, 1, 2}) = 27. For k ≥ 4, S contains a fourth
point outside L, which AGL(3, 3) maps to 3 = (0, 1, 0) inside the plane x = 0 ({0, . . . , 8}).
5
Either S is planar (S ⊆ {0, . . . , 8}, checked exhaustively across all k−4
choices of the remaining k − 4 points) or S is non-planar (k ≥ 5), in which case AGL(3,
3) fixes {0, 1, 2, 3} and
22 
maps a fifth point outside x = 0 to 9 = (1, 0, 0). Checking all k−5
extensions for k = 5, 6, 7, 8
(1 + 22 + 231 + 1,540 = 1,794 non-planar subsets plus all planar subsets) proves exact maxima
N1 (S) ≤ [27, 21, 18, 15, 11, 8] (Lean 4 Theorem 12 and verify_zero_float.py).

4

Proof of Theorem 3: Five Frontier Surges and Universal 4q12

For each of the five open regimes in Theorem 3, fix q ∈ {3, 4, 5}, d0 ∈ {2, 3}, target gap τ > 0,
stability threshold η0 (from Theorem 2(A) for q = 3, and from [16, Theorem 1] for q = 4
249
330
with η0 = 1000
and q = 5, d ≥ 3 with η0 = 1000
), cutoff K0 , and parameter t > 0. Let
n
∗
A ⊆ Fq satisfy λq (n, d, 1, A) ≥ p1 (n, d) (where d = 2 if d0 = 2 and d ≥ 3 if d0 = 3). If
µline (A) ≥ (1 − η0 )α2 , global finite-n stability forces A to be a codimension-d affine subspace with
2
λ∗q (n, d, 1, A) = p1 (n, d) → cq (d, 0) < q−1
q − τ . Thus we may assume µline (A) < (1 − η0 )α .
Let λ := q d+1 α = E[|W ∩ A|] for a uniform random (d + 1)-flat W ∈ Aff q (n, d + 1):
(1) Low density (λ < λmin ): By Markov’s inequality, λ∗q (n, d, 1, A) ≤ E[|F ∩A|] = λ/q < λmin /q ≤
q−1
q − τ.
(2) High density (λ > q + t, Subcase 2b): Let afull
:= min1≤u≤q min(dropfree (q + u), drophas (q +
q
(s
∈
(0,
1]),
set
u
:=
⌊drop
u))/u, scale aq := s afull
cut
jp (q, 2q)/aq ⌋ ≥ q and bcut := dropjp (q, q+
q
ucut ). Applying the two-piece linear–quadratic tail bound of [15, Section 4] (with θ-rescaling
of Var(k) ≤ λ for λ > q + t, where the interior condition aq (t2 + q + t) < 2bcut t guarantees
the minimum over λ ≥ q + t occurs at λ = q + t) yields
a2q (t2 + q + t)
q−1
− λ∗q (n, d, 1, A) ≥ aq t −
− εq,d0 + on (1) > τ + on (1),
q
4bcut
where εq,d0 := q(qdq−1
. All five Subcase 2b margins exceed 1.069×–1.256× (Table 2).
0 +1 −1)
(3) Intermediate density (λ ∈ [λmin , q + t]): Partition [λmin , q + t] into three or four contiguous
subintervals [λA , λB ] (Table 2). On each subinterval, we apply Theorem 1(C):
• For (q = 3, d = 2), the exact AG(3, 3) cap-set and has-line drops from Theorem 2(B)
N1free (k)
for k = 0 . . . 9 (no line-free subsets exist for k ≥ 10!) and
39
has (k)
N
drophas (k) = 32 − 1 39 for k = 4 . . . 8, with max(dropjp , 23 −pJBS
1 ) for has-line k = 9 . . . 60.

give dropfree (k) = 23 −

• For the other four regimes, we use the generic drop engine dropC54 of [16] (incorporating
the Max-2-Plane bon Cap, Projective Tangent-Collision Slices, Greedy-Matching JBS, and
JBS
four proved special-case caps from [15]) for k ≤ 2q and max(dropjp , q−1
q −p1 ) for 2q +1 ≤
k ≤ K0 .

9


Table 2: Complete 19-piece Bernstein–Secant cubic dual certificates for all five open regimes of
−
Theorem 3 (exact rational parameters audited in zero-axiom Lean 4 Theorems 15–19; c2 = c+
2 −c2 ,
min bi /τ denotes min0≤i≤3 (bi + τ )/τ > 1).
Regime

Piece

[λA , λB ]

c0

c1

−
c2 = c+
2 − c2

c−
3

γ

min bi /τ

q = 3, d = 2 ( 8q32 , 5/8)
τ = 1/24, η0 = 157/1000, K0 = 60
t = 5, s = 3/10, 2b 1.1153× (+114.0%)

P1
P2
P3

[15/8, 16/5]
[16/5, 39/10]
[39/10, 8]

3333/5000
3299/5000
−4903/10000

−2033/5000
−4033/10000
1709/10000

+473/5000
+941/10000
−17/2000

17/2500
67/10000
0

0
0
0

1.2252×
1.0143×
1.2411×

q = 3, d ≥ 3 ( 4q12 , 23/36)
τ = 1/36, η0 = 108/1000, K0 = 80
t = 2, s = 3/10, 2b 1.0699× (+21.4%)

P1
P2
P3
P4

[23/12, 16/5]
[16/5, 18/5]
[18/5, 41/10]
[41/10, 5]

3333/5000
33333/50000
12303/50000
−89/400

−3381/10000
−3381/10000
−14181/100000
753/10000

+597/10000
+597/10000
+301/10000
−1/500

2/625
79/25000
319/200000
0

0
0
0
0

1.9575×
1.0691×
1.0067×
1.8940×

4
q = 4, d = 2 ( 15q
2 , 11/15)
τ = 1/60, η0 = 249/1000, K0 = 100
t = 13/10, s = 9/20, 2b 1.2123× (+20.0%)

P1
P2
P3
P4

[44/15, 21/5]
[21/5, 9/2]
[9/2, 24/5]
[24/5, 53/10]

3/4
35917/100000
−19567/1000000
−893/2500

−1261/5000
−3389/40000
3581/200000
469/5000

+4/125
+2541/200000
+433/125000
−1/400

3/2500
89/200000
81/500000
0

219/2000
34793/200000
2033/20000
0

2.2974×
1.0582×
1.0170×
2.1804×

q = 4, d ≥ 3 ( 3q12 , 35/48)
τ = 1/48, η0 = 249/1000, K0 = 40
t = 6/5, s = 13/20, 2b 1.2566× (+14.3%)

P1
P2
P3
P4

[35/12, 21/5]
[21/5, 9/2]
[9/2, 47/10]
[47/10, 26/5]

7431/10000
21277/50000
6604/78125
−319/1250

−2431/10000
−5423/50000
−20421/625000
42/625

+37/1250
+147/10000
+44277/5000000
−7/5000

11/10000
13/25000
3533/10000000
0

521/5000
3969/25000
272819/5000000
0

1.9754×
1.0179×
1.0029×
1.4263×

13
q = 5, d ≥ 3 ( 19q
2 , 367/475)
τ = 13/475, η0 = 330/1000, K0 = 220
t = 13/10, s = 9/10, 2b 1.1508× (+0.62%)

P1
P2
P3
P4

[367/95, 27/5]
[27/5, 573/100]
[573/100, 144/25]
[144/25, 63/10]

2363/10000
9349/50000
−61431/2500000
−2733/31250

−29/1000
−477/40000
10323/500000
29239/1000000

+17/5000
+17/10000
+2747/10000000
0

1/10000
3/100000
23/2500000
7/1000000

1557/10000
16089/100000
84883/1000000
59611/1000000

1.2857×
1.0341×
1.0046×
1.0037×

Every single one of the 19 pieces across all five regimes satisfies all pointwise k ≤ K0 bounds,
the infinite tail k ≥ K0 + 1 condition, and strictly positive degree-3 Bernstein coefficients
b0 , b1 , b2 , b3 > 0 (all verified in zero-axiom Lean 4 Theorems 15–19 and independently evaluated at 494 rational sample points—456 strictly interior points plus 38 interval endpoints—in
verify_independent.py).
1
1
3
1
11 3
1
35
Finally, the exact endpoint identities 23 − 24
= 58 , 23 − 36
= 23
36 , 4 − 60 = 15 , 4 − 48 = 48 , and
4
13
367
5 − 475 = 475 , together with the strict rational chain

7
1
2
1
4
7
1
3
17
13
4
6
< < < <
<
< < <
<
< <
40
5
9
4
15
24
3
8
25
19
5
7
(Lean 4 Theorem 20), yield (3)–(8), completing the proof of Theorem 3.

5

Formal Verification in Zero-Dependency Lean 4.31.0

The zero-dependency Lean 4.31.0 library FiniteFieldAffineStatsCubicC55 formalizes every
algebraic identity, degree-3 Bernstein expansion, cubic tail monotonicity theorem, F23 512-subset
scan, Fn3 stability certificate, AG(3, 3) 3,865-node cap-set DFS, AG(3, 3) has-line k = 3 . . . 8 enumeration, and all five Bernstein–Secant cubic dual certificates (0 Mathlib, 0 sorry, 0 warnings, 0
Classical.choice, 0 Lean.ofReduceBool), audited via #print axioms in AuditAxioms.lean
(Table 3). The finite-geometry and probabilistic reductions of Theorems 1–3 are proved in Sections 2–4; inside planarN1UbC54 and dropC54, four proved special-case caps from [15] (18, 16,
16
61
31 , 126 ) are encoded as named guards with zero hardcoded drop lookup tables, whereas the
exact AG(3, 3) drops used at (q = 3, d = 2) (exactFreeDropQ3D2, exactHasDropQ3D2) transcribe 1:1 the maxima proved exhaustively inside the same Lean 4 kernel (Theorems 11–12).
Two independent AST-audited zero-float stdlib Python scripts (verify_zero_float.py and
verify_independent.py) cross-verify every computation. All artifacts are archived under the
MIT license at:
https://github.com/lluiseriksson/affine-subspace-cubic-universal-quarter-c55.
Remark 1 (Remaining Frontier). Across all five remaining open regimes, the cubic Bernstein–
16
Secant engine now closes 56.25% of the exact c3 (2, 0) = 27
gap at (q = 3, d = 2), 28.93% of the
c3 (3, 0) gap at (q = 3, d ≥ 3), 35.56% of the c4 (2, 0) gap at (q = 4, d = 2), 36.01% of the c4 (3, 0)
gap at (q = 4, d ≥ 3), and 71.75% of the c5 (3, 0) gap (85.53% of the c5 (2, 0) gap) at (q = 5, d ≥ 3),
while lifting the zero-exception universal bound across all q ≥ 3, d ≥ 2 to the quarter-barrier 4q12 .
Natural next targets include quartic (4th factorial moment) extensions, exact AG(4, 3) cap-set
10


Table 3: FiniteFieldAffineStatsCubicC55 #print axioms audit (20 Lean 4.31.0 theorems; 0
sorry, 0 warnings, 0 Classical.choice, 0 Lean.ofReduceBool).
#

Audited Lean 4.31.0 Theorem

Exact Axiom Footprint

1–4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20

BExpr.norm_eval, bexpr_nonneg_of_norm, norm_evalR, bexpr_nonneg_of_normR
thm1_cubic_collinear_triple_universal_int (∀q ≥ 3, 0 ≤ a ≤ q)
thm1_bernstein_cubic_basis_identity_ring (any OrderedCommRing R)
thm1_cubic_tail_monotone_universal_int (∀k ≥ K0 + 1)
thm2a_f3_plane_exhaustive_512_c3_and_pair_bounds (512 subsets + ∀d ≥ 2, 3)
thm2a_f3_d2_eta_157_stability_verified (Fn
3 , d = 2: η0 = 157/1000)
thm2a_f3_d3_eta_108_stability_verified (Fn
3 , d ≥ 3: η0 = 108/1000)
thm2b_ag33_capset_exact_3865_dfs_and_no_k10_verified (Bose 1947 + N1 )
thm2b_ag33_hasline_k7_k8_exact_1771_verified (all planar + 1,794 non-planar k = 3..8)
thm3_concavity_rational_convexity_identity (any OrderedCommRing R)
thm3_drop_jp_strictly_increasing (∀q ≥ 3, k > q)
thm3_q3_d2_three_eighths_verified (q = 3, d = 2: 8q32 , 5/8, 3 pieces)
thm3_q3_d3_one_quarter_verified (q = 3, d ≥ 3: 4q12 , 23/36, 4 pieces)
4
thm3_q4_d2_four_fifteenths_verified (q = 4, d = 2: 15q
2 , 11/15, 4 pieces)
thm3_q4_d3_one_third_verified (q = 4, d ≥ 3: 3q12 , 35/48, 4 pieces)
13
thm3_q5_d3_thirteen_nineteenths_verified (q = 5, d ≥ 3: 19q
2 , 367/475, 4 pieces)
thm3_universal_quarter_barrier_and_strict_chain_verified ( 4q12 chain)

[propext, Quot.sound]
[propext]
[propext, Quot.sound]
[propext, Quot.sound]
[propext]
None (zero axioms)
None (zero axioms)
None (zero axioms)
None (zero axioms)
[propext, Quot.sound]
[propext, Quot.sound]
None (zero axioms)
None (zero axioms)
None (zero axioms)
None (zero axioms)
None (zero axioms)
None (zero axioms)

and has-line tangent-hyperplane drops for q = 3, d ≥ 3, and exact AG(3, 4) / AG(4, 5) structural
cliffs pushing the universal bound toward 3q12 .

References
[1] R. C. Bose, Mathematical theory of the symmetrical factorial design, Sankhyā 8 (1947),
107–166.
[2] R. C. Bose and R. C. Burton, A characterization of flat spaces in a finite geometry and the
uniqueness of the Hamming and the MacDonald codes, J. Combin. Theory 1 (1966), 96–104.
[3] R. E. A. C. Paley and A. Zygmund, A note on analytic functions in the unit circle, Proc.
Cambridge Philos. Soc. 28 (1932), 266–272.
[4] L. Eriksson, The Coprime Affine-Subspace 1-Hitting Barrier in Fnq , Sharp Ternary
Asymptotics λ∗3 (d, 1) ≤ 809/1250, and Exact Uniqueness in F2q , AIRR.SCIENCE
ARR-2026-681SBF3WQX9MTSW6 (2026).
[5] L. Eriksson, Exact Determination of the Affine-Subspace 1-Hitting Threshold
Q
λ∗q (d, 1) = di=1 (1 − q −i ) for Large Finite Fields and Universal Θ(q −2 ) Breaking of the
Bose–Burton Ceiling, AIRR.SCIENCE ARR-2026-12NAJK3WHW9HJVBS (2026).
[6] L. Eriksson, Sharp Quantitative L1 Stability of the Affine-Subspace 1-Hitting Problem, 65×
Reduction of the Exact Threshold q0 , and Unconditional Θ(q −2 ) Breaking of the
Bose–Burton Ceiling Across All Prime Powers q ≥ 3, AIRR.SCIENCE
ARR-2026-77AHEGFZCG81ZB5M (2026).
[7] L. Eriksson, Elementary Affine-Line Closure Rigidity in Fnq , Exact Determination
λ∗q (d, 1) = cq (d, 0) Down to q ≥ 157, O(1)-Constant Universal Θ(q −2 ) Breaking, and Conic
Freiman–Kneser Structure, AIRR.SCIENCE ARR-2026-6XG0C8JXNX9C18EY (2026).
[8] L. Eriksson, Ω(q) Conic Doubling in F3q , Symmetric Ternary Affine-Line Closure Rigidity,
Non-Square Hyperplane-Cliff Amplification, and Exact Determination λ∗q (d, 1) = cq (d, 0)
Across 20 New Prime Powers Down to q = 37, AIRR.SCIENCE
ARR-2026-27NJFP2FZX8MTAGP (2026).

11


[9] L. Eriksson, Sharp Factor-1 Affine-Line Spectral Gaps Across All Prime Powers q ≥ 3,
3
∗
16 -Closure Rigidity, Exact Determination λq (d, 1) = cq (d, 0) Across 15 New Prime Powers
Down to q = 17, and Sharpened Universal O(1)-Constant Θ(q −2 ) Breaking,
AIRR.SCIENCE ARR-2026-1NTM6KM2NK81S8VE (2026).
√
[10] L. Eriksson, Anchor Hamming-Metric Closure Rigidity up to 3 3 − 5, Planar–Nonplanar
Jamison–Brouwer–Schrijver and Max-2-Plane Non-Line Cliffs, and Exact Determination
λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 13, AIRR.SCIENCE
ARR-2026-60ET47YATR841AN6 (2026).
[11] L. Eriksson, Translation Midpoint Spectral Gaps, Companion-Subgroup 29 -Closure Rigidity
Across All Odd Prime Powers, and Exact Determination λ∗q (d, 1) = cq (d, 0) for All Prime
Powers q ≥ 9, AIRR.SCIENCE ARR-2026-6D008BRN068VKAK4 (2026).
[12] L. Eriksson, Cyclic Dilation-Chain 92 -Closure Rigidity Across All Prime Powers q ≥ 3,
Integer d-Flat Moment and Projected Jamison–Brouwer–Schrijver Cliffs, and Exact
Determination λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 8, AIRR.SCIENCE
ARR-2026-24QCX4CTBC8YFR2Z (2026).
[13] L. Eriksson, Sub-Unit Translation Spectral Gaps via 2D Column-Profile Cauchy–Schwarz,
Additive-Energy and 3-Bucket Coset Stability Beyond 14 , and Exact Determination
λ∗q (d, 1) = cq (d, 0) for All Prime Powers q ≥ 7, AIRR.SCIENCE
ARR-2026-15RDBS4NMR8XE9M1 (2026).
[14] L. Eriksson, Exact Sharp Translation Spectral Constant C5 = 5/8 on Fn5 , Zero-Square-Root
η0 = 3/10 Stability, Full 2/9-Ceiling Fn4 Stability, Fano & Greedy-Matching JBS Cliffs,
Breaking 1/(2q 2 ) for All q ≥ 5, and Universal 1/(7q 2 ) Across All q ≥ 3, d ≥ 2,
AIRR.SCIENCE ARR-2026-0WQC52FR208JB90S (2026).
[15] L. Eriksson, Exact Determination of λ∗5 (2, 1) = 96/125 via K-Coset Transverse Pair-Hit &
Cantelli–H(v) Stability at η0 = 328/1000, Hesse Non-Embeddability, Projective
Tangent-Collision Slices, 2-Parallel-Plane (t, z)-Duals, Breaking 2/(3q 2 ) for All q ≥ 5, and
Universal 1/(6q 2 ) Across All q ≥ 3, d ≥ 2, AIRR.SCIENCE ARR-2026-3B4WPVV1XE93A81S
(2026).
[16] L. Eriksson, First Sub-Unit Translation Spectral Constant on a Non-Prime Field (C̄4 = 8/9
on Fn4 ), Zero-Exception C̄5 = 5/8, 1-Line Matching Pair-Hit Stability to η0 = 249/1000 &
330/1000, Max-2-Plane Cliffs, Breaking 1/(5q 2 ) & 1/(4q 2 ) for All q ≥ 4, and Universal
7/(40q 2 ) Across All q ≥ 3, d ≥ 2, AIRR.SCIENCE ARR-2026-5WVW1BC9AM9QRTZS (2026).

12
