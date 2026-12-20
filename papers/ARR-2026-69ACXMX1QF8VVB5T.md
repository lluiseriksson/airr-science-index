# Coupled Schur-Blaschke Rigidity and Sharp Two-Sided Bounds on Harald Bohr's Bidisk Radius K_2

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-69ACXMX1QF8VVB5T/](https://airr.science/papers/ARR-2026-69ACXMX1QF8VVB5T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-69ACXMX1QF8VVB5T/ARR-2026-69ACXMX1QF8VVB5T-v1.pdf](https://airr.science/papers/ARR-2026-69ACXMX1QF8VVB5T/ARR-2026-69ACXMX1QF8VVB5T-v1.pdf)
- **AIRR Identifier:** `ARR-2026-69ACXMX1QF8VVB5T` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Complex Analysis, Operator Theory, Harmonic Analysis
- **Keywords:** Bohr radius, bidisk, Schur functions, Caratheodory functions, rational inner functions, Agler realization, coupled rigidity, affine arithmetic, Gaussian-rational interpolation, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.20/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202669acxmx1qf8vvb5t.v1](https://n2t.net/ark:/77985/a1arr202669acxmx1qf8vvb5t.v1)

## How to Cite

> Lluis Eriksson (2026). Coupled Schur-Blaschke Rigidity and Sharp Two-Sided Bounds on Harald Bohr's Bidisk Radius K_2. AIRR.SCIENCE, ARR-2026-69ACXMX1QF8VVB5T (v1). https://airr.science/papers/ARR-2026-69ACXMX1QF8VVB5T/

```bibtex
@article{arr_2026_69acxmx1qf8vvb5t,
  author  = {Lluis Eriksson},
  title   = {{Coupled Schur-Blaschke Rigidity and Sharp Two-Sided Bounds on Harald Bohr's Bidisk Radius K_2}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-69ACXMX1QF8VVB5T (v1)},
  url     = {https://airr.science/papers/ARR-2026-69ACXMX1QF8VVB5T/},
}
```

## Abstract

Harald Bohr's classical 1914 theorem establishes that the Bohr radius of the unit disk is K_1 = 1/3, whereas the exact Bohr radius K_2 of the bidisk D^2 has remained open since Boas and Khavinson (1997). Prior lower bounds -- culminating in Knese's K_2 > 0.3006 (2025), Patel's K_2 > 0.30158758 (2026), and Tomar's K_2 > 0.301665 (2026) -- rely on bounding homogeneous degrees separately via Sidon constants S_k, a strategy that encounters a structural ceiling near 0.3017. We break this ceiling via coupled Schur-Blaschke rigidity: along every radial slice t -> (t, tw), the Schur iterate forces the degree-2, degree-3, and degree-4 Caratheodory polynomials u_2, u_3, u_4 to lock rigidly onto a rational inner curve whenever ||u_2||_1 approaches sqrt(2). Combining exact Caratheodory reduction, a 4-line elementary proof of S_k <= sqrt(k) together with S_3 = 5/3 (requiring none of the higher-degree Sidon certificates S_5, S_6, S_7), exact Gaussian-rational interpolation of the combined degree-<=4 polynomial Q_4 = 2 h_0 h_2 + h_3 on the Pythagorean 5-node set W_5^{Q[i]} = {1, (7 +- 24i)/25, (-4 +- 3i)/5}, square-root-free Weierstrass polar coordinates, and first-order affine arithmetic with conjugate-pair defect cancellation, we prove three main results: (1) Theorem 1 (New World-Record Lower Bound): K_2 > 3021/10000 = 0.302100, improving the standing bound 0.301665 by +0.000435 (closing 37.5% of the remaining gap [0.301665, 0.30282528]), verified over all 1,285,413 dyadic leaves (FAILURES=0) by a zero-float, zero-libm pure __int128 fixed-point C checker (B = 2^44); (2) Theorem 2 (Bidegree-(1,1) Rational Inner Extremizer and Pure-Kernel Upper Bounds): the explicit family h_lambda(z_1, z_2) = ((z_1+z_2)/2 - lambda z_1 z_2) / (1 - lambda (z_1+z_2)/2) (|lambda|=1) satisfies ||h_lambda||_infty = 1 via a 1-line algebraic Schur identity and an explicit U(3) Agler unitary realization, and Gaussian-rational Pythagorean phases (20,99,101) and (245,1188,1213) yield K_2 < 3028255/10^7 and K_2 < 302825285/10^9, cutting total two-sided uncertainty on K_2 to < 7.26 x 10^{-4}; (3) Theorem 3 (Exact Boundary Rigidity on a+b=1): every bidisk Caratheodory function with ||u_1||_1 = a+b = 1 admits a closed-form fractional Schur representation whose coefficients g_k(w) satisfy deg g_k <= k and |g_k(w)| <= 1 - |lambda|^2, and on the symmetric edge a = b = 1/2 coupling through degree 5 with elementary Parseval-Cauchy-Schwarz remainder bounds yields K_2|_{a=b=1/2} > 3025/10000 = 0.302500 certified in 75 exact-integer 2D boxes. All results are independently verified across a triad of zero-float C (__int128), AST-audited zero-float Python (6/6 pytest), and standalone Init-only Lean 4.36.0 (15/15 theorems, 0 sorryAx, 0 Lean.ofReduceBool).

## Full Text

AIRR.SCIENCE · ARR-2026-69ACXMX1QF8VVB5T v1 [Mathematics] 10 Dec 2026

Coupled Schur–Blaschke Rigidity and Sharp Two-Sided
Bounds on Harald Bohr’s Bidisk Radius K2
Lluis Eriksson
December 2026

Abstract
Harald Bohr’s classical 1914 theorem establishes that the Bohr radius of the unit disk
is K1 = 1/3, whereas the exact Bohr radius K2 of the bidisk D2 has remained open since
Boas and Khavinson (1997). Prior lower bounds—culminating in Knese’s K2 > 0.3006 (2025),
Patel’s K2 > 0.30158758 (2026), and Tomar’s K2 > 0.301665 (2026)—rely primarily on bounding
homogeneous degrees via Sidon constants Sk (and low-degree couplings), leaving a gap of 0.001160
below Patel’s rational-inner upper bound 0.302825279492.
We substantially narrow this gap by exploiting coupled Schur–Blaschke rigidity: along every
radial slice t 7→ (t, tw), the Schur iterate forces the degree-2, degree-3, and degree-4 Carathéodory
polynomials
u2 , u3 , u4 to lock rigidly onto a rational inner curve whenever ∥u2 ∥ℓ1√approaches
√
2. Combining exact Carathéodory reduction, a 4-line elementary proof of Sk ≤ k together
with S3 = 5/3 (requiring none of the higher-degree Sidon certificates S5 , S6 , S7 ), exact Gaussianrational interpolation of the combined degree-≤ 4 polynomial Q4 = 2h0 h2 +h3 on the Pythagorean
Q[i]
−4±3i
5-node set W5 = {1, 7±24i
}, square-root-free Weierstrass polar coordinates, and first25 ,
5
order affine arithmetic with conjugate-pair defect cancellation, we prove three main results:
1. Theorem 1.1 (New World-Record Lower Bound): Assuming S3 = 5/3 [7], K2 >
3021
10000 = 0.302100, improving the standing bound 0.301665 by +0.000435 and closing 37.5%
of the remaining gap [0.301665, 0.30282528] (narrowing total√two-sided uncertainty to
< 7.26 × 10−4 via this lower-bound√advance), using only S2 = 2, S3 = 5/3, S4 ≤ 2, and
the elementary 4-line bound Sk ≤ k (k ≥ 5).
2. Theorem 1.2 (Bidegree-(1, 1) Rational Inner Extremizer and Pure-Kernel UpperBound Certification): The explicit family hλ (z1 , z2 ) =

z1 +z2
−λz1 z2
2
z +z
1−λ 1 2 2

(|λ| = 1) satisfies

∥hλ ∥H ∞ (D2 ) = 1 via a 1-line algebraic identity and an explicit U (3) Agler realization;
Gaussian-rational Pythagorean phases (20, 99, 101) and (245, 1188, 1213) yield pure-kernel
Lean 4.36.0 certified bounds K2 < 3028255
and K2 < 302825285
, independently re-certifying
107
109
Patel’s rational-inner plateau (0.302825279492 [6]) to 8 decimal places.
3. Theorem 1.3 (Exact Boundary Rigidity on a + b = 1): Every bidisk Carathéodory
function with ∥u1 ∥ℓ1 = a + b = 1 admits a closed-form fractional Schur representation whose
coefficients gk (w) satisfy deg gk ≤ k and |gk (w)| ≤ 1 − |λ|2 ; restricted to the symmetric
boundary edge u1 (w) = (1 + w)/2, couplingPthrough degree 5 with elementary Parseval–
∞
Cauchy–Schwarz remainder bounds proves k=1 ∥uk ∥ℓ1 (3025/10000)k < 1/2, certified by
75 exact-integer 2D boxes.
The 1,285,413-leaf Region C binary tree of Theorem 1.1 is verified by an independent zero-float,
zero-libm pure int128 fixed-point C verifier (B = 244 , whose complete per-box enclosure
rules are specified explicitly in Section 5.4) and cross-checked for exact dyadic partition and
SHA-256 integrity by an AST-audited zero-float Python suite; all universal symbolic identities,
the Vandermonde inverse and LDLH spectral norm bound, the analytic Region A and B closures,
both Pythagorean bounds of Theorem 1.2, and all 75 boxes of Theorem 1.3 are additionally
verified inside the pure kernel of standalone Init-only Lean 4.36.0 (15/15 theorems, zero sorryAx,
zero Lean.ofReduceBool).

1


1

Introduction and Main Results

n
For n ≥ 1, the Bohr radius Kn of the open unit polydisk Dn = {z
P ∈ C : |zαj | < 1} is the largest
r ∈ (0, 1) such that every bounded holomorphic function f (z) = α∈Nn cα z with ∥f ∥H ∞ (Dn ) ≤ 1
0
satisfies
X
|cα | r|α| ≤ 1,
|α| = α1 + · · · + αn .
(1)
α∈Nn
0

Bohr [1] proved in 1914 (with the sharp constant due to Riesz, Schur, and Wiener) that K1 = 1/3.
Boas and Khavinson [2] initiated the multivariate study in 1997, establishing 3√1 n < Kn ≤ 13
p
and initiating the determination of Kn ≍ (log n)/n. Despite intense activity on polydisk Bohr
phenomena, the exact value of the very first multivariate constant—the bidisk Bohr radius K2 —
remains open.
Table 1: Chronological progression of rigorous two-sided bounds on the bidisk Bohr radius K2 .
Reference

Lower Bound on K2
√
Boas–Khavinson (1997) [2]
1/(3 2) ≈ 0.23570
Baran–Pikul–Woerdeman–Wojtylak [3] —
Griego [4]
—
Knese (2025) [5]
0.3006
Patel (2026) [6]
0.30158758
Tomar (2026) [8]
0.301665
This paper (2026)
0.302100 (3021/104 )

Upper Bound on K2

Remaining Gap

1/3 ≈ 0.33333
0.3177
0.3174541
—
0.302825279492
—
0.302825285 (Lean cert.)

0.09763
—
—
0.01685
0.001238
0.001160
0.0007253 (vs. Patel)

Table 1 traces the progression of rigorous bounds on K2 . Following Knese’s Carathéodory and
Bohr–Agler framework [5], Patel [6] obtained K2 > 0.30158758 together with a sharp rational-inner
upper bound K2 < 0.302825279492, and Tomar [8] raised the lower bound to K2 > 0.301665 by
combining computer-assisted certificates for the Sidon constants S5 , S6 , S7 with the exact degree-3
Sidon constant S3 = 5/3 [7] and Patel’s degree-(2, 3) coupling (partially formalized in Lean 4).

1.1

Breaking the Degree-by-Degree Sidon Ceiling via Coupled Rigidity

In the Carathéodory reduction (Proposition 2.1), K2 is the largest r > 0 such that
∞
X

∥uk ∥ℓ1 rk ≤

k=1

1
2

(2)

P
2
for every holomorphic G(z1 , z2 ) = 1+2 ∞
k=1 Pk (z1 , z2 ) with Re G ≥ 0 on D , where uk (w) := Pk (1, w)
is a univariate polynomial of degree ≤ k. Because |uk (w)| ≤ 1 on √T, one has ∥uk ∥ℓ1 ≤ Sk :=
sup{∥P ∥ℓ1 : deg P ≤ k, ∥P ∥H ∞ (T) ≤ 1}. Summing S1 = 1, S2 = 2, S3 = 5/3, S4 ≤ 2, and
√
k (k ≥ 5) independently crosses 1/2 already at r ≈ 0.3008 (and combining sharpened S5 , S6√
, S7
with degree-(2, 3) coupling reaches 0.301665 [8]), because the degree-2 extremizer (∥u2 ∥ℓ1 = 2,
at u1 (w) = (1 + w)/2 and h1 (w) = 4i (1 − w)2 ) is algebraically incompatible with simultaneously
achieving ∥u3 ∥ℓ1 = S3 or ∥u4 ∥ℓ1 = S4 .
Along every radial slice t 7→ G(t, tw) (w ∈ T), the Cayley transform h(t, tw) = t hw (t) is a
univariate Schur function. As |h1 (w)| approaches m(w) := 1 − |h0 (w)|2 , the Schur defect
D(w) := m(w) −

|h1 (w)|2
≥0
m(w)
2

(3)

collapses toward zero, rigidly pinning h2 ≈ −h0 h21 /m and h3 ≈ h0 h31 /m2 , and locking u3 , u4 onto the
rational inner family hλ of Theorem 1.2—whose ℓ1 norms lie strictly below S3 and S4 simultaneously.

2


1.2

Main Theorems

Theorem 1.1 (New World-Record Lower Bound). Assuming the exact degree-3 trigonometric Sidon
constant S3 = 5/3 [7] (formally verified in Lean 4 with Mathlib), the bidisk Bohr radius satisfies
K2 >

3021
= 0.302100.
10000

No higher-degree Sidon constant estimates (Sk for k ≥ 5) or prior degree-coupling
inequalities
√
are required: all degrees k =
̸ 3 use solely the elementary 4-line bound Sk ≤ k of Lemma 2.2.
The Region A and B closures, Vandermonde inverse, and spectral-norm certificate are verified in
standalone Lean 4.36.0, while the 1,285,413-leaf Region C split tree is verified by a zero-float, zerolibm pure int128 fixed-point C checker (B = 244 , Section 5.4) and cross-checked in exact-rational
Python.
Theorem 1.2 (Bidegree-(1, 1) Rational Inner Family and Pure-Kernel Upper Bounds). For every
λ ∈ T, the rational function
z1 +z2
− λz1 z2
hλ (z1 , z2 ) := 2
(4)
2
1 − λ z1 +z
2
is a rational inner Schur function on D2 (∥hλ ∥H ∞ (D2 ) = 1) admitting an explicit 3 × 3 Agler unitary
realization V (λ) ∈ U (3). The homogeneous polynomials uk (w) = Pk (1, w) of its Carathéodory
transform Gλ = (1 + hλ )/(1 − hλ ) satisfy the exact two-term recurrence


1+w
,
u1 (w) =
2

1+w
2

u2 (w) = (1 + λ)

uk (w) = (1 + λ)

1+w
uk−1 (w) − λwuk−2 (w)
2

2
− λw,
(k ≥ 3).

(5)

Specializing to exact Gaussian-rational Pythagorean unit phases λ = (p + iq)/n ∈ T ∩ Q[i] yields the
pure-kernel Lean 4.36.0 certified upper bounds:
(a) For (p, q, n) = (20, 99, 101) truncated at degree M = 40: K2 <

3028255
= 0.3028255.
107

(b) For (p, q, n) = (245, 1188, 1213) truncated at degree M = 45: K2 <

302825285
= 0.302825285.
109

Theorem 1.3 (Exact
P Boundary Rigidity on a + b = 1 2and D = 5 Pure-Kernel Bound). Let
G(z1 , z2 ) = 1 + 2 ∞
k=1 Pk (z1 , z2 ) satisfy Re G ≥ 0 on D with u1 (w) = a + bw, a, b > 0, and
a + b = 1. Then its radial-slice Schur function hw (t) = t−1 (G(t, tw) − 1)/(G(t, tw) + 1) admits the
exact representation
hw (t) = h0 (w) +

ab(1 − w)2 t Sew (t)
,
1 − (b + aw) t Sew (t)

Sew (t) = λ +

∞
X

gk (w) tk ,

(6)

k=1

where λ ∈ D is a constant independent of w, each gk is a polynomial of degree ≤ k obeying
1 +bz2 −λz1 z2
|gk (w)| ≤ 1 − |λ|2 for all w ∈ T, and |λ| = 1 holds if and only if h(z1 , z2 ) = az
1−λ(bz1 +az2 ) identically.
Moreover, restricted to the symmetric boundary edge u1 (w) = (1 + w)/2 (i.e., a = b = 1/2), every
such function satisfies


∞
X
3025 k
1
∥uk ∥ℓ1
< ,
10000
2
k=1

certified by an exhaustive tiling of [0, 1] × [−1, 1] into 75 exact-integer 2D affine-arithmetic boxes
(Appendix A.3) verified directly inside the pure Lean 4.36.0 kernel.

3


2

Carathéodory Reduction, Elementary Sk ≤
Machinery

√

k, and Slice Schur

Proposition 2.1 (Exact Carathéodory
Equivalence). Let C(D2 ) denote the class of holomorphic
P∞
functions G(z1 , z2 ) = 1 + 2 k=1 Pk (z1 , z2 ) with Re G ≥ 0 on D2 , where Pk is homogeneous of degree
k, and set uk (w) := Pk (1, w). Then
(
)
∞
X
1
K2 = sup r ∈ (0, 1) :
∥uk ∥ℓ1 rk ≤
for all G ∈ C(D2 ) .
2
k=1

P∞

Proof. Let f (z) = a0 + k=1 Fk (z) satisfy ∥f ∥H ∞ (D2 ) ≤ 1. By rotating f , we may assume a0 ∈ [0, 1].
If a0 = 1, then f ≡ 1 by the maximum modulus principle and (1) holds trivially. If a0 ∈ [0, 1), then
Re(1 − f (z)) = 1 − Re f (z) ≥ 1 − |f (z)| ≥ 0, so

∞ 
X
1 − f (z)
Fk (z)
G(z) :=
=1+2
−
∈ C(D2 ).
1 − a0
2(1 − a0 )
k=1

P∞

P∞
k
k
Since Pk = −FP
k /(2(1 − a0 )), the inequality
k=1 ∥Pk ∥ℓ1 r ≤ 1/2 implies a0 +
k=1 ∥Fk ∥ℓ1 r =
k
a0 + 2(1 − a0 ) ∞
k=1 ∥Pk ∥ℓ1 r ≤ 1.
P
k
Conversely, suppose G ∈ C(D2 ) satisfies M
k=1 ∥uk ∥ℓ1 r > 1/2 for some r ∈ (0, 1) and finite
G(z)−1
M ≥ 1. Its Cayley transform h(z) := G(z)+1 satisfies ∥h∥H ∞ (D2 ) ≤ 1 and h(0) = 0. For any
a0 ∈ (0, 1), the Möbius composition
∞

fa0 (z) :=

X
a0 − h(z)
h(z)m
= a0 − (1 − a20 )
am−1
0
1 − a0 h(z)
m=1

satisfies ∥fa0 ∥H ∞ (D2 ) ≤ 1 and fa0 (0) = a0 . Because h(0) = 0, the homogeneous degree-k part Fa0 ,k (z)
of fa0 (z) receives contributions only from 1 ≤ m ≤ k, so −(1 − a0 )−1 Fa0 ,k (z) is a polynomial in a0
P
2h(z)
m
whose value at a0 = 1 equals the degree-k homogeneous part of 2 ∞
m=1 h(z) = 1−h(z) = G(z) − 1,
namely 2Pk (z). Hence as a0 → 1− ,
!
M
M
X
X
a0 +
∥Fa0 ,k ∥ℓ1 rk = a0 + (1 − a0 ) 2
∥uk ∥ℓ1 rk + o(1) > 1
k=1

k=1

for a0 sufficiently close to 1, proving K2 < r.
LemmaP
2.2 (4-Line Self-Contained Proof of Sk ≤
P (w) = kj=0 cj wj satisfying |P (w)| ≤ 1 on T,
2

(|c0 | + |ck |) +

k−1
X

|cj |2 ≤ 1,

√

k). For every integer k ≥ 1 and every polynomial

and consequently

∥P ∥ℓ1 ≤

√
k.

j=1

Proof. Set q(w) := P
1 − |P (w)|2 ≥ 0 on T. Then q is a trigonometric polynomial of degree ≤ k with
constant term 1 − kj=0 |cj |2 and wk -coefficient −ck c̄0 . Averaging q over the k-th roots of unity
ω = e2πi/k annihilates all modes wm with 1 ≤ |m| ≤ k − 1:


k−1
k
X
X
1
0≤
q(ω r w) = 1 −
|cj |2  − 2 Re(ck c̄0 wk )
(∀w ∈ T).
k
r=0

j=0

P
Choosing w ∈ T so that Re(ck c̄0 wk ) = |c0 ck | yields kj=0 |cj |2 + 2|c0 ck | ≤ 1, i.e., (|c0 | + |ck |)2 +
Pk−1
2
j=1 |cj | ≤ 1.√Applying Cauchy–Schwarz to the k nonnegative numbers (|c0 | + |ck |, |c1 |, . . . , |ck−1 |)
gives ∥P ∥ℓ1 ≤ k.
4


Lemma 2.3 (Symmetry Normalization and Radial-Slice Schur Parametrization). To prove (2)
for all G ∈ C(D2 ), it suffices to assume u1 (w) = a + bw with a ≥ b ≥ 0, s := a + b ∈ [0, 1], and
η := (a − b)/2 ≥ 0. Writing the Cayley transform along the slice z1 = t, z2 = tw (t ∈ D, w ∈ T) as
h(t, tw) =

G(t, tw) − 1
= t hw (t),
G(t, tw) + 1

hw (t) =

∞
X

hm (w) tm ,

m=0

each hm (w) is a polynomial of degree ≤ m + 1, h0 (w) = u1 (w), and for every w ∈ T:
(i) ∥hw ∥H ∞ (D) ≤ 1 and |hm (w)| ≤ m(w) := 1 − |h0 (w)|2 for all m ≥ 1.
(ii) The first four Carathéodory polynomials satisfy
u1 = h0 ,

u2 = h20 + h1 ,

u4 = h40 + 3h20 h1 + h21 + Q4 ,

u3 = h30 + 2h0 h1 + h2 ,
Q4 := 2h0 h2 + h3 .

(iii) Whenever m(w) > 0, the first Schur iterate Sw (t) :=

(7)

P
hw (t)−h0 (w)
j
= ∞
j=0 sj (w)t satisfies
t(1−h0 (w)hw (t))

∥Sw ∥H ∞ (D) ≤ 1, h1 (w) = m(w)s0 (w),
h0 (w)h1 (w)2
+ m(w)s1 (w),
(8)
m(w)


2
2
h0 (w) h1 (w)3
2
Q4 (w) = 2 −
h1 (w) +
+ Eu4 (w),
(9)
m(w)
m(w)2

where Eu4 (w) := 2 h0 (w)m(w) − h0 (w)h1 (w) s1 (w) + m(w)s2 (w). Defining the Schur defect
D(w) := m(w)(1 − |s0 (w)|2 ) = m(w) − |h1 (w)|2 /m(w) ≥ 0, every j ≥ 1 obeys |m(w)sj (w)| ≤
D(w); in particular,
h2 (w) = −

|m(w)s1 (w)| ≤ D(w),


|Eu4 (w)| ≤ 2K(w) + 1 D(w),

K(w) := h0 (w) −

h0 (w)h1 (w)
.
m(w)
(10)

Proof. Torus rotations (z1 , z2 ) 7→ (eiα z1 , eiβ z2 ) and coordinate swap z1 ↔ z2 preserve C(D2 ) and
all ∥uk ∥ℓ1 , reducing to a ≥ b ≥ 0. Evaluating |u1 (w)| ≤ 1 at w = 1 yields s = a + b ≤ 1. By the
Schwarz lemma on t 7→ h(t, tw), ∥hw ∥H ∞ (D) ≤ 1, and homogeneityP
gives deg hm ≤ m + 1.
n
For (i) and the bound |sj (w)| ≤ 1 − |s0 (w)|2 in (iii), let g(t) = ∞
n=0 gn t be any Schur function
(∥g∥H ∞ (D) ≤ 1) and fix j ≥ 1. Averaging over the j-th roots of unity ω = e2πi/j , the function
Pj−1
F (ζ) := 1j r=0
g(ω r ζ 1/j ) = g0 + gj ζ + g2j ζ 2 + . . . is holomorphic on D with ∥F ∥H ∞ (D) ≤ 1; hence
Schwarz–Pick yields |gj | = |F ′ (0)| ≤ 1 − |F (0)|2 = 1 − |g0 |2 . Applying this to hw proves (i), and
applying it to Sw for j = 1, 2 gives |ms1 | ≤ m(1 − |s0 |2 ) = D and |ms2 | ≤ D.
P
P∞ j
thw (t)
j
k
Identity (ii) follows from ∞
k=1 uk (w)t = 1−thw (t) =
j=1 t hw (t) . For (iii), when m(w) > 0,
P
j
2 3
inverting the Schur iterate yields hw (t) = h0 + mtSw (t) ∞
j=0 (−h0 tSw (t)) . Reading off t, t , t gives
2

h1 = ms0 , (8), and h3 = h0 h31 /m2 − 2h0 h1 s1 + ms2 . Forming Q4 = 2h0 h2 + h3 and substituting
|h0 |2 = 1 − m, so −2|h0 |2 /m = 2 − 2/m, gives (9). Finally, by the triangle inequality,
|Eu4 (w)| ≤ 2 h0 (w) −


h0 (w)h1 (w)
|m(w)s1 (w)| + |m(w)s2 (w)| ≤ 2K(w) + 1 D(w).
m(w)

Remark 2.4. Because deg Q4 = deg(2h0 h2 + h3 ) ≤ 4, interpolating Q4 directly on the single 5-node
Q[i]
grid W5 ensures that the degree-≤ 4 remainder polynomial Eu4 (w) := Q4 (w) − IW Q[i] (q4∗ )(w)
5

evaluates at each nontrivial node wm (m = 1, 2, 3, 4) to the exact radial-slice Schur remainder
2(h0 (wm )m(wm )− h̄0 (wm )h1 (wm ))s1 (wm )+m(wm )s2 (wm ) of (9) (bounded in modulus by (2K(wm )+
1)D(wm )). By contrast, forming 2h0 IW4 (h∗2 ) + IW Q[i] (h∗3 ) would introduce an extraneous cross-grid
5

discrepancy 2h0 (wm )(h∗2 (wm ) − IW4 (h∗2 )(wm )) at wm ∈ W5

Q[i]

5

\ W4 .


3

Proof of Theorem 1.2: Bidegree-(1, 1) Rational Inner Extremizer

Proof of Theorem 1.2. Fix λ ∈ T (|λ| = 1). A direct algebraic expansion verifies the 1-line Schur
identity
1−λ

2
1 − |z2 |2
z1 + z2 2
1 − |z1 |2
z1 + z2
2
2
1 − λz2 +
1 − λz1
−
− λz1 z2 =
2
2
2
2

(11)

for all (z1 , z2 ) ∈ C2 (formally verified over Z in Lean 4.36.0 as agler bidegree11 schur identity).
2|
2
On D2 , the denominator satisfies 1 − λ z1 +z
≥ 1 − |z1 |+|z
> 0 and the right-hand side of (11) is
2
2
nonnegative, proving ∥hλ ∥H ∞ (D2 ) ≤ 1; moreover, on T2 where |z1 | = |z2 | = 1, the right-hand side
vanishes identically, so hλ is a rational inner function. Equivalently, hλ (z) = B∆(z)(I2 − D∆(z))−1 C
with ∆(z) = diag(z1 , z2 ) and the explicit 3 × 3 Agler unitary matrix
√
√ 



0√ 1/ 2 1/ 2
0 B
V (λ) =
= 1/√2 λ/2 −λ/2 ∈ U (3),
C D
1/ 2 −λ/2 λ/2
2
to (4).
whose transfer function simplifies via det(I2 − D∆(z)) = 1 − λ z1 +z
2
P
1+w
k
Along z1 = t, z2 = tw, let h0 (w) = 2 . The generating function U (t) = ∞
k=1 uk (w)t =
hλ (t,tw)
1−hλ (t,tw) satisfies
h0 (w) t − λw t2
.
U (t) =
1 − (1 + λ)h0 (w) t + λw t2

Multiplying through by the denominator 1 − (1 + λ)h0 (w)t + λwt2 and equating powers of t yields
the exact recurrence (5).
Now let (p, q, n) be any primitive Pythagorean triple (p2 +q 2 = n2 ) and set λ = (p+iq)/n ∈ T∩Q[i].
Clearing denominators by defining Uk (w) := 2k nk−1 uk (w) ∈ Z[i][w] gives the exact integer recurrence
U1 (w) = 1 + w,

U2 (w) = (n + p + iq) + 2(n − p − iq)w + (n + p + iq)w2 ,

Uk (w) = (n + p + iq)(1 + w) Uk−1 (w) − 4n(p + iq)w Uk−2 (w)

(k ≥ 3).

For a candidate rational r = rN /rD and truncation degree M , every coefficient Uk,j ∈ Z[i] is lowerbounded in modulus by an integer witness ak,j ≥ 0 at scale S = 1011 satisfying (ak,j · 2k nk−1 )2 ≤
S 2 |Uk,j |2 . Checking


M
k
X
X
k M −k
M

2
ak,j  rN
rD
> S rD
k=1

j=0

PM

in exact integer arithmetic guarantees k=1 ∥uk ∥ℓ1 rk > 1/2, whence K2 < r by Proposition 2.1.
Both witnesses—(20, 99, 101) at M = 40 (r = 3028255/107 ) and (245, 1188, 1213) at M = 45
(r = 302825285/109 )—are verified inside the pure Lean 4.36.0 kernel (theorem2 ub 101 exact and
theorem2 ub 1213 exact) and by our AST-audited Python verifier.
Remark 3.1 (Global Agler Plateau). Unconstrained numerical optimization over higher-degree Agler
unitary realizations V ∈ U (3), . . . , U (13) (up to 169 real parameters) converges to the exact same
rational-inner plateau r∗ (hλ∗ ) ≈ 0.302825279492 (matching Patel [6]), with the optimal bidegree-(1, 1)
phase near λ∗ = eiϕ∗ , ϕ∗ ≈ 1.3676 rad (cos ϕ∗ ≈ 245/1213).

4

Proof of Theorem 1.3: Exact Boundary Rigidity on a + b = 1

Proof of Theorem 1.3. Assume u1 (w) = h0 (w) = a + bw with a, b > 0 and a + b = 1. For every
w ∈ T,
m(w) = 1 − |a + bw|2 = 1 − (a2 + b2 + 2ab Re w) = 2ab(1 − Re w) = ab|1 − w|2 = −abw̄(1 − w)2 .
6


By Lemma 2.3(i), each polynomial hm (w) (m ≥ 1, deg hm ≤ m+1) satisfies |hm (eiθ )| ≤ ab|1−eiθ |2 =
O(θ2 ) as θ → 0. Hence hm (1) = h′m (1) = 0, so (1 − w)2 divides hm (w), and
qm (w) :=

hm (w)
ab(1 − w)2

is a polynomial of degree ≤ m − 1. In particular, q1 (w) ≡ λ is a constant with |λ| ≤ 1.
For every w ∈ T \ {1}, define the rotated first Schur iterate Sew (t) := −w̄ Sw (t), which satisfies
λab(1−w)2
∥Sew ∥H ∞ (D) ≤ 1 and Sew (0) = −w̄ −ab
= λ. Using h0 (w) = a + bw̄ = w̄(b + aw) and
w̄(1−w)2
h
(w)+tS
(t)
w
Sw (t) = −wSew (t) in hw (t) = 0
yields
1+h0 (w)tSw (t)


(a + bw)(b + aw) − w tSew (t)
a + bw − wtSew (t)
hw (t) =
= h0 (w) +
.
1 − (b + aw)tSew (t)
1 − (b + aw)tSew (t)
Since a + b = 1, we have (a + bw)(b + aw) − w = ab + (a2 + b2 − (a + b)2 )w + abw2 = ab(1 − w)2 ,
proving (6). Solving (6) for Sew (t) and cancelling ab(1 − w)2 yields
P∞
∞
m−1
X
m (w)t
m=1 qP
e
=λ+
Sw (t) =
gk (w) tk .
m
1 + (b + aw) ∞
q
(w)t
m=1 m
k=1

Equating powers of tk gives g0 = λ and the triangular polynomial recurrence
gk (w) = qk+1 (w) − (b + aw)

k−1
X

gj (w) qk−j (w),

j=0

whence induction on k immediately gives deg gk ≤ k (since deg qk+1 ≤ k and 1 + j + (k − j − 1) =
k). Applying k-th root-of-unity averaging and Schwarz–Pick to Sew (as in Lemma 2.3) yields
|gk (w)| ≤ 1 − |λ|2 for all w ∈ T and all k ≥ 1. If |λ| = 1, then all gk ≡ 0, so Sew (t) ≡ λ and
1 +bz2 −λz1 z2
h(z1 , z2 ) = thw (t) = az
1−λ(bz1 +az2 ) .
2

(1−w)
Now specialize to the symmetric edge a = b = 1/2, where h0 (w) = 1+w
.
2 and e(w) :=
4
P
∞
k−1
2
e
Writing Sw (t) = λ + t∆(t) with ∆(t) = k=1 gk (w)t
and D0 (t) := 1 − (1 + λ)h0 (w)t + λwt , the
P∞
ew (t)
h0 t−wt2 S
k
exact perturbation identity for U (t) = k=1 uk (w)t =
ew (t))+wt2 S
ew (t) around the ∆ = 0
1−h0 t(1+S
P
(0)
k
2
solution U (0) (t) = ∞
k=1 uk (w)t simplifies identically via h0 − w = e(w) to

U (t) − U (0) (t) =

e(w) t3 ∆(t)
.
D0 (t) D0 (t) − t2 (h0 (w) − wt)∆(t)

(12)

Expanding (12) through t5 yields exact closed-form remainder formulas:
(0)

u3 − u3 = e g1 ,
(0)

u4 − u4 = 2(1 + λ)h0 e g1 + e g2 ,

(0)
u5 − u5 = 3(1 + λ)2 h20 − 2λw e g1 + 2(1 + λ)h0 e g2 + e g3 + h0 e g12 .
Set d := 1 − |λ|2 . Since deg gk ≤ k and |gk | ≤ d on T, Lemma 2.2 gives ∥g1 ∥ℓ1 ≤ d. Moreover,
2 +w 3
∥e∥2L2 (T) = 1+4+1
= 38 and ∥2h0 e∥2L2 (T) = ∥ 1−w−w
∥2L2 (T) = 14 , so Parseval’s identity and Cauchy–
16
4
Schwarz give elementary, self-contained remainder bounds:
∥eg1 ∥ℓ1 ≤ ∥e∥ℓ1 ∥g1 ∥ℓ1 ≤ d,
q
√ q
∥eg2 ∥ℓ1 ≤ 5 · 38 d = 15
8 d,
q
√
∥eg3 ∥ℓ1 ≤ 6 · 38 d = 23 d,

∥2h0 eg1 ∥ℓ1 ≤ ∥2h0 e∥ℓ1 ∥g1 ∥ℓ1 ≤ d,
q
√
∥2h0 eg2 ∥ℓ1 ≤ 6 · 12 d = 32 d,
∥h0 eg12 ∥ℓ1 ≤ ∥h0 e∥ℓ1 ∥g1 ∥2ℓ1 ≤ 12 d2 .
7


P
P∞ √ k
k
For k ≥ 6, Lemma 2.2 gives ∞
integer
k=6 ∥uk
√∥ℓ1 r ≤ k=6 k r . At r = 3025/10000, using exact
2 − 144k =
ceiling bounds for 6 ≤ k ≤ 35 and
k
≤
(k
+
36)/12
(valid
for
all
k
since
(k
+
36)
√ k
P
12
(k − 36)2 ≥ 0) for k ≥ 36 proves ∞
k=6 k r ≤ 2781709337/10 .
Finally, by conjugation symmetry G(z1 , z2 ) 7→ G(z̄1 , z̄2 ), we may assume Im λ ≥ 0 and parametrize
2)
λ = ρ θ(u) with (ρ, u) ∈ [0, 1] × [−1, 1] and θ(u) = −2u+i(1−u
. Because d = 1 − ρ2 is tracked as a
1+u2
(0)

first-order affine form in ρ, its negative slope in ρ cancels the positive slope of ∥uk ∥ℓ1 across each
box. The 75 dyadic rectangles printed verbatim in Appendix A.3 exhaustively tile [0, 1] × [−1, 1]
and pass pure-integer fixed-point (B = 232 ) 2D affine-arithmetic verification with maximum upper
bound 2147465494/232 < 1/2 (margin 18154 ulps), checked directly inside the pure Lean 4.36.0
kernel (thm3 boxes tile exact, thm3 all boxes certified).

5

Proof of Theorem 1.1: Full Triangle Bound K2 > 3021/10000

Fix r = 3021/10000. By Lemma 2.2 and (k + 36)2 − 144k = (k − 36)2 ≥ 0, the exact rational tail
bound
TAIL5 (r) :=

∞ √
X
k=5


30 √
X
r31
67
8384468431
r
k
kr ≤
≤
⌈ k⌉10−10 r +
+
2
12 1 − r (1 − r)
1012
k

(13)

k=5

is verified in exact integer arithmetic (Lean theorem theorem1 closures exact). By Lemma 2.3,
we consider
u1 (w) = a + bw on the triangle a ≥ b ≥ 0, s = a + b ∈ [0, 1], and set d0 := 1 − s2 ,
√
t := d0 ∈ [0, 1], and η := (a − b)/2 ∈ [0, 1/2]. We partition the triangle exhaustively into three
regions:

5.1

Regions A and B: Analytic Closures

Region A (t ≥ 1/8, i.e., s ≤
S3 = 5/3 [7], and (13),
∞
X

∥uk ∥ℓ1 rk ≤ r

p
63/64 < 0.9921567417).

q

2
63
64 + r

√

k=1

Region B (t ∈ [0, 1/8] and η ≥ 15/32).
basis {(1 − w)2 , 1 − w2 , ((1 + w)/2)2 }:

By Lemma 2.2 (S2 ≤

√

2, S4 ≤ 2),

1
2 + 53 r3 + 2r4 + TAIL5 (r) < 0.49980 < .
2
Write the degree-≤ 2 polynomial h1 (w) uniquely in the

2

2

h1 (w) = µ̃(1 − w) + ν(1 − w ) + ϵ0


1+w
2

2
.

(14)

Evaluating |h1 (w)| ≤ m(w) = d0 + 4ab sin2 (θ/2) (w = eiθ ) at w = 1, −1, ±i gives |ϵ0 | ≤ d0 ,
4|µ̃| ≤ d0 + 4ab, and (by the parallelogram law on h1 (±i)) 2|ν| ≤ m(i) = d0 + 2ab. Hence
∥u2 ∥ℓ1 = ∥h20 + h1 ∥ℓ1 ≤ s2 + 4|µ̃| + 2|ν| + |ϵ0 | ≤ 1 + 6ab + 3d0 .
1
225
31
1258
2
0
On Region B, d0 ≤ 1/64 and ab = 1−d
4 − η ≤ 4 − 1024 = 1024 , so ∥u2 ∥ℓ1 ≤ 1024 and
∞
X
k=1

∥uk ∥ℓ1 rk ≤ r + r2

1258 5 3
1
+ 3 r + 2r4 + TAIL5 (r) < 0.48522 < .
1024
2

Both Region A and Region B closures are verified in pure integer arithmetic in Lean 4.36.0
(theorem1 closures exact).

8


5.2

Region C (t ∈ [0, 1/8], η ∈ [0, 15/32]): Weierstrass Polar Parametrization and
Scale-Invariant Feasibility

225
27
8
iθ
On Region C, we have 4ab = 1 − d0 − 4η 2 ≥ 63
64 − 256 = 256 > 2d0 = 256 . Factoring e out of (14)
at w = e±iθ with x = sin2 (θ/2) ∈ [0, 1] gives

e∓iθ h1 (e±iθ ) = −4xµ̃ + (1 − x)ϵ0 ∓ 2i sin θ ν.

(15)

Averaging |h1 (eiθ )|2 and |h1 (e−iθ )|2 via the parallelogram law gives
−4xµ̃ + (1 − x)ϵ0

2

+ 16x(1 − x)|ν|2 ≤ (d0 + 4abx)2

(∀x ∈ [0, 1]).

(16)

If t = 0 (d0 = 0), dividing (16) by x and letting x → 0+ forces ν = 0 (and |ϵ0 | ≤ d0 = 0 =⇒ ϵ0 = 0).
If t > 0, substituting x0 = d0 /(4ab) ∈ (0, 1/2) into (16) yields
4(ab)2
(4ab)2 /4
1/4
16
|ν|2
≤
=
≤
≤
<
d0
4ab − d0
4ab − d0
1 − d0
63


9
16

2
,

since y 7→ y 2 /(4(y − d0 )) is nondecreasing on y ≥ 2d0 .
By conjugation symmetry G(z1 , z2 ) 7→ G(z̄1 , z̄2 ), we may assume Im µ̃ ≥ 0 and parametrize the
8-dimensional compact box
 


1
15
9 9 2
2
B = 0,
× 0,
× [0, 1] × [−1, 1] × [−1, 1] × − ,
8
32
16 16
in (t, η, ρ, u, ê∥ , ê⊥ , ν̂∥ , ν̂⊥ ) via
−2u + i(1 − u2 )
θ(u) :=
,
1 + u2


µ̃ =

d0
ab +
4


ρ θ(u),

ϵ0 = d0 (ê∥ + iê⊥ )θ(u),

ν = t(ν̂∥ + iν̂⊥ )θ(u),

taking ê∥ = ê⊥ = ν̂∥ = ν̂⊥ = 0 canonically when t = 0.
Scale-Invariant t4 -Cancelled Feasibility. Dividing (15) by θ(u) removes the phase variable u
identically. Setting x = αd0 for α ∈ { 12 , 1, 2, 4, 8} (whenever 1 − αd0 > 0) and dividing |h1 (e±iθ )|2 ≤
(d0 + 4abx)2 by t4 = d20 yields three frame-invariant, scale-invariant inequalities:
2
A2α + Bα2 + 16α(1 − αd0 )(ν̂∥2 + ν̂⊥
) ≤ (1 + 4αab)2 ,
p
p
2
2
Aα ± 4 α(1 − αd0 ) ν̂⊥ + Bα ∓ 4 α(1 − αd0 ) ν̂∥ ≤ (1 + 4αab)2 ,

(17)
(18)

where Aα = −4αρt + (1 − αd0 )ê∥ , Bα = (1 − αd0 )ê⊥ , and ρt = (ab + d0 /4)ρ. Crucially, at t = 0 with
our canonical choice ê = ν̂ = 0, we have A2α + Bα2 = (4αabρ)2 < (1 + 4αab)2 , so (17)–(18) remain
strictly satisfied at t = 0 and never discard any feasible t = 0 point.

5.3

Q[i]

Tier 1A Parallelogram Bound and Tier 2 Coupled W4 /W5

Interpolation

Tier 1A (Phase-Independent u2 Parallelogram Bound). For u2 (w) = u2,0 + u2,1 w + u2,2 w2 ,
set X = u2,0 + u2,2 , Y = u2,0 − u2,2 , and Z = u2,1 . Then X + Z = s2 + ϵ0 (so |X + Z| ≤ 1),
X − Z = 4η 2 + 4µ̃, and Y = 2sη + 2ν. Applying Cauchy–Schwarz with weights (1/2, 1/4, 1/4)
to ∥u2 ∥ℓ1 = |Z| + |u2,0 | + |u2,2 | and using the parallelogram identity 2|Z|2 + 4(|u2,0 |2 + |u2,2 |2 ) =
|X + Z|2 + |X − Z|2 + 2|Y |2 (Lean theorem parallelogram u2 core) gives
q
2
2
∥u2 ∥ℓ1 ≤ 1 + 4 2η 2 + 2|µ̃| + 8 sη + |ν| ,
which prunes the bulk of B in O(1) operations.

9


Q[i]

Tier 2 (Exact Q[i] Interpolation of h2 on W4 and Q4 on W5 ). Write h2 (w) =
hmain
(w) + Eh2 (w) where hmain
is the unique degree-≤ 3 polynomial interpolating 0 at w = 1
2
2
2
and −h0 (w)h1 (w) /m(w) at w ∈ {i, −1, −i}. By Lemma 2.3, |Eh2 (1)| = |h2 (1)| ≤ d0 and
|Eh2 (w)| = |m(w)s1 (w)| ≤ D(w) for w ∈ {i, −1, −i}. Since the 4-point inverse DFT on
W4 = {1, i, −1, −i} has ℓ2 norm 1/2, Cauchy–Schwarz yields
s
q
1 X
∥Eh2 ∥ℓ1 ≤ 2 ·
|Eh2 (w)|2 ≤ d20 + D(−1)2 + D(i)2 + D(−i)2 .
2
w∈W4

Similarly, decompose Q4 (w) = 2h0 (w)h2 (w) + h3 (w) = q4main (w) + Eu4 (w) (deg Q4 ≤ 4), where
main
q4
is the unique degree-≤ 4 polynomial interpolating 0 at w0 = 1 and the leading Schur term
q4∗ (wm ) :=


2−

2
m(wm )


2

h0 (wm ) h1 (wm )3
h1 (wm ) +
m(wm )2
2

at the four nontrivial nodes of the Pythagorean Gaussian-rational grid


7 + 24i −4 + 3i −4 − 3i 7 − 24i
Q[i]
⊂ T ∩ Q[i].
,
,
,
W5 := 1,
25
5
5
25
1
Let L = V (W5 )−1 ∈ 77760
Z[i]5×5 be the exact Vandermonde inverse (printed verbatim in Appendix A.1). By exact rational LDLH factorization plus Gershgorin diagonal dominance (Lean
2
theorem spectral norm bound exact), the matrix 1031
I5 − 5LH L is strictly positive definite,
1000
√
1031
proving 5 σmax (L) ≤ 1000 . By Lemma 2.3(i),(iii), |Eu4 (1)| = |2h0 (1)h2 (1) + h3 (1)| ≤ (2s + 1)d0
and |Eu4 (wm )| ≤ (2K(wm ) + 1)D(wm ) for m = 1, 2, 3, 4; hence Cauchy–Schwarz gives
v
u
4
X
2
1031 u
t(2s + 1)2 d2 +
∥Eu4 ∥ℓ1 ≤
2K(wm ) + 1 D(wm )2 .
0
1000
Q[i]

m=1

Conjugate-Pair Defect Cancellation and AM–GM Affine Linearization. Because D(w) =
def(w)/m(w) where def(w) = m(w)2 − |h1 (w)|2 , summing over any conjugate pair (w, w̄) cancels
the O(t) linear cross-term between µ̃ and ν in (15) identically:


2
def(w) + def(w̄) = 2m(w)2 − 2 A2x + Bx2 + 4 sin2 θ d0 (ν̂∥2 + ν̂⊥
) .
Using x2 + y 2 ≤ (x + y)2 for x, y ≥ 0, each conjugate pair (i, −i), (w1 , w4 ), and (w2 , w3 ) can be
bounded either
individually or via its exact cross-term-free
+ def(w̄). Finally,
√
√ pair Usum def(w)
S0
replacing U by the exact 1-line AM–GM upper bound U ≤ 2S0 + 2 (valid for any positive
scalar S0 > 0; Lean theorem am gm sqrt core) keeps both ∥Eh2 ∥ℓ1 and ∥Eu4 ∥ℓ1 as first-order affine
forms whose negative ρ-slopes cancel the positive ρ-slopes of ∥u2 ∥ℓ1 , ∥umain
∥ℓ1 , ∥umain
∥ℓ1 inside every
3
4
dyadic box.

5.4

Exact Fixed-Point First-Order Affine Arithmetic Specification (B = 244 )

To make the Region C certification completely auditable from the manuscript alone, we specify every fixed-point affine-arithmetic primitive and per-box enclosure rule implemented in
src/verify tree exact int.c. Fix the scaling constant B := 244 = 17592186044416 and
H := B/2 = 243 = 8796093022208. For integers a, b with b > 0, define exact nearest-integer
division near(a, b) := sgn(a)⌊(|a| + ⌊b/2⌋)/b⌋, exact ceiling division ⌈a/b⌉, and exact integer
√
√
square roots isqrt↓ (n) := ⌊ n⌋ and isqrt↑ (n) := ⌈ n⌉ for n ≥ 0; for a scaled nonnegative
p
integer x, define fpsqrt↓ (x) := isqrt↓ (xB) and fpsqrt↑ (x) := isqrt↑ (xB), which enclose x/B as
[fpsqrt↓ (x), fpsqrt↑ (x)]/B.
10


An 8-variable first-order affine form is a 10-tuple x̂ = (c; g0 , . . . , g7 ; r) ∈ Z10 with r ≥ 0,
representing the set of real values
(
!
)
7
X
1
c+
gk ξk + δ : ξ ∈ [−1, 1]8 , |δ| ≤ r .
γ(x̂) :=
B
k=0

P
Its total radius is R(x̂) := 7k=0 |gk | + r, so γ(x̂) ⊆ [lo(x̂), hi(x̂)]/B where lo(x̂) := c − R(x̂) and
hi(x̂) := c + R(x̂). Every dyadic coordinate interval [Lk , Uk ]/B with Lk + Uk even is represented
exactly by (c = (Lk + Uk )/2; gk = (Uk − Lk )/2, gj̸=k = 0; r = 0).
Primitive Operations and Directed Rounding Soundness. Let â = (ca ; ga ; ra ) and b̂ =
(cb ; gb ; rb ) with radii Ra = R(â), Rb = R(b̂). Whenever a quotient q ′ = near(N, D) is formed, the
truncation error |N/D − q ′ | is bounded by 1 if q ′ D =
̸ N and 0 if q ′ D = N ; we denote by eround the
sum of these indicator bits over the center and eight generators.
1. Addition / Subtraction / Negation: â ± b̂ = (ca ± cb ; ga ± gb ; ra + rb ) (exact, zero rounding
error).
2. Exact Rational Scaling (â · p/q, q > 0): c′ = near(ca p, q), gk′ = near(ga,k p, q), and
r′ = ⌈ra |p|/q⌉ + eround .
−1 (c + ∆ ) and b = B −1 (c + ∆ ) with |∆ | ≤ R ,
3. Multiplication (â · b̂): Writing a = BP
a
a
a
a
b
b
−1
|∆b | ≤ Rb , we have Bab = B (ca cb + k (ca gb,k + cb ga,k )ξk + ca δb + cb δa + ∆a ∆b ). Setting
c′ = near(ca cb , B), gk′ = near(ca gb,k + cb ga,k , B), and r′ = ⌈(|ca |rb + |cb |ra + Ra Rb )/B⌉ + eround
is sound.

4. Squaring (â2 ): Since ∆2a ∈ [0, Ra2 ], shifting the center by h := ⌈Ra2 /(2B)⌉ halves the quadratic
radius: c′ = near(c2a , B) + h, gk′ = near(2ca ga,k , B), and r′ = ⌈2|ca |ra /B⌉ + h + eround .
2

1
∆
5. Reciprocal (1/â for alo := lo(â) > 0): Using the exact identity c+∆
= 1c − c∆2 + c2 (c+∆)
,
2
2
compute integer brackets qlo := ⌊B /ca ⌋ and qhi := ⌈B /ca ⌉ (so B/ca ∈ [qlo , qhi ]/B), midpoint
q := ⌊(qlo +qhi )/2⌋, half-width δq := max(qhi −q, q −qlo ), and squared brackets plo := ⌊(qlo )2 /B⌋
and phi := ⌈(qhi )2 /B⌉ (so (B/ca )2 ∈ [plo , phi ]/B), with midpoint p := ⌊(plo + phi )/2⌋ and halfwidth δp := max(phi − p, p − plo ). Then c′ = q, gk′ = near(−ga,k · p, B), and
′

r =

lr · p m
a

hi

B

  2

Ra · δ p
⌈Ra /B⌉ · phi
+
+
+ δq + eround .
B
alo


If alo ≤ 0, the operation aborts and the leaf is marked FAIL.
√
√
1
1
6. Square Root ( â for alo > 0): Since |( t)′′ | = 4t3/2
≤ 4(a /B)
3/2 on γ(â), Taylor’s
lo
√
√
2
∆
√ | ≤
theorem gives | c + ∆ − c − 2∆
. Set sclo = fpsqrt↓ (ca ), schi = fpsqrt↑ (ca ),
c
8(alo /B)3/2
1
slo = fpsqrt↓ (alo ), and bracket √
via inv2lo = ⌊B 2 /(2schi )⌋, inv2hi = ⌈B 2 /(2sclo )⌉,
2

ca /B

midpoint inv2, half-width δinv2 . Then c′ = sclo , gk′ = near(ga,k · inv2, B), and
 
 

ra · inv2hi
Ra · δinv2
⌈Ra2 /B⌉B
r =
+
+
+ (schi − sclo ) + eround .
B
B
⌊8alo slo /B⌋
′


7. Affine Complex Modulus Upper Bound
Write x̂ = (x0 ; gx ; rxrem
P7 (|x̂ + iŷ|):rem
P ) and ŷ =
rem
(y0 ; gy ; ry ) with total radii Rx := R(x̂) = k=0 |gx,k | + rx and Ry := R(ŷ) = 7k=0 |gy,k | +
ryrem . Compute r0 = fpsqrt↑ (⌈(x20 + y02 )/B⌉) and rxy = fpsqrt↑ (⌈(Rx2 + Ry2 )/B⌉). If r0 ≤ rxy or
r0 < B/218 , return the constant affine upper bound fpsqrt↑ (⌈((|x0 | + Rx )2 + (|y0 | + Ry )2 )/B⌉).

11


Otherwise, by AM–GM (Lean theorem complex abs am gm core), for any (dx, dy) with |dx| ≤
Rx , |dy| ≤ Ry ,
p
x20 + y02 + r02 + Rx2 + Ry2
x0 dx + y0 dy
+
.
(x0 + dx)2 + (y0 + dy)2 ≤
2r0
r0
Hence setting c′ = ⌈(x20 + y02 + r02 + Rx2 + Ry2 )/(2r0 )⌉, gk′ = near(x0 gx,k + y0 gy,k , r0 ), and
r′ = ⌈(|x0 |rxrem + |y0 |ryrem )/r0 ⌉ + eround yields a sound affine upper bound preserving first-order
correlations across variables.
Per-Box Evaluation Pipeline and Overflow Safety. On each leaf box I ⊆ B, the verifier
constructs affine variables t̂, η̂, ρ̂, û, ê∥ , ê⊥ , ν̂∥ , ν̂⊥ and executes five deterministic stages:
1. Feasibility Pruning: Reject as infeasible if lo(ê2∥ + ê2⊥ ) > B, hi(b̂) < 0, hi(âb̂) < 0, any of the five
t4 -cancelled inequalities (17)–(18) has lo > 0, or any node defect def(w) = m(w)2 − |h1 (w)|2
Q[i]
(or conjugate-pair sum def(w) + def(w̄)) at W4 \ {1} or W5 \ {1} has hi < 0.
2. Tier 1A & Tier 1B Early
P Exit: Check the phase-free parallelogram bound on ∥u2 ∥ℓ1 and then
the affine bound n̂2 = 2j=0 |û2,j |ub combined with (S3 , S4 , TAIL5 ).
via the exact 4-point
3. Degree-3 Enclosure (n̂3 ): Compute inv(m̂(i)) and inv(m̂(−1)), form ĥmain
2
inverse DFT on W4 , enclose D̂(w) = def(w) · inv(m̂(w)) and Û2 = minhi (Û2,ind , Û2,pair ), apply
AM–GM with scalar S2,0 = fpsqrt↑ (max(B/226 , (max(0, cU2 ) + max(0, hi(Û2 )))/2)) to obtain
P
err
c h2 = Û2 · B/(2S2,0 ) + ⌈S2,0 /2⌉, and sum n̂3 = 3j=0 |ûmain
c h2 .
3,j |ub + err
Q[i]

4. Degree-4 Enclosure (n̂4 ): At each wm ∈ W5
2

\ {1}, compute inv(m̂(wm )) and q̂4∗ (wm ) =

(2 − 2 inv(m̂(wm )))ĥ1 (wm )2 + ĥ0 (wm ) ĥ1 (wm )3 inv(m̂(wm ))2 ; reconstruct q̂4main = Lq̂4∗
using exact integer scaling by 77760L; compute the scalar upper bound K1 (wm ) =
fpsqrt↑ (max(0, hi(|ĥ0 (wm ) − ĥ0 (wm )ĥ1 (wm ) inv(m̂(wm ))|2 ))) and φm = 2K1 (wm ) + B; form
Û4 choosing the tighter of individual vs. conjugate-pair bounds on (w1 , w4 ) and (w2 , w3 );
linearize
AM–GM with scalar S4,0 and scale by 1031/1000 to obtain err
c u4 ; and set
P4 via main
n̂4 = j=0 |û4,j |ub + err
c u4 .
5. Combined Closure: Scale ŝ, n̂2 , n̂3 , n̂4 by exact rational factors rk = (3021/10000)k (k =
1, 2, 3, 4) and take the minimum of hi(r̂1 + t̂2 + t̂3 + t̂4 ) + ⌈TAIL5 ·B⌉ over all 23 = 8 choices
t̂k ∈ {rk n̂k , ⌈rk Sk B⌉} (k = 2, 3, 4). A leaf certifies if and only if this integer is strictly less
than H = 243 .
27
9
· 256
> 2−5 at every nontrivial
On Region C, 4ab ≥ 27/256 implies m(wm ) = d0 + 4abxm ≥ 25

node wm ∈ W4 ∪ W5 , so 1/m(wm ) < 25 , 1/m(wm )2 < 210 , and |q4∗ (wm )| < 210 ; similarly,
|77760Ljm | ≤ 16560 < 215 . Hence every scaled quantity passed to aa mul, aa sq, or aa inv satisfies
|v| < 212 B = 256 , so all binary products satisfy |v1 v2 | < 2112 ≪ 2127 − 1 and all aa scale rat
products by 77760Ljm satisfy |v · 16560| < 271 ≪ 2127 − 1, guaranteeing overflow-free signed 128-bit
arithmetic throughout.
Q[i]

5.5

Zero-Float Exact

int128 Tree Verification

Pre-seeding u ∈ [−1, 1] into 16 dyadic subintervals of width 1/8, recursive strong-branching bisection
produces the compact preorder binary split tree certs/bohr k2 cert 3021.bin (1, 285, 397 dyadic
splits, 1, 094, 018 certified leaves, 191, 395 infeasible leaves, maximum depth 38, zero unresolved leaves).
Compiling src/verify tree exact int.c with gcc -O3 -Wall -Wextra -Werror without -lm,
math.h, float, or double and running it on certs/bohr k2 cert 3021.bin confirms FAILURES=0
across all 1, 285, 413 leaves with maximum certified upper bound 8796075428343/244 < 1/2 (strict
margin 17, 593, 865 ulps). This completes the proof of Theorem 1.1.
12


6

Independent Verification Triad and Open Problems

All artifacts are released publicly under the MIT license at https://github.com/lluiseriksson/
bohr-bidisk-coupled-rigidity. Table 2 summarizes the three independent verification layers.
Table 2: Verification layers and exact scope for Theorems 1.1–1.3.
Layer

Constraints

Exact Scope Verified

Outcome

C Exact-Int gcc -O3 -Werror, no -lm/double Region C tree (1,285,413 leaves, B = 244 )
FAILURES=0
Python AST No floats//, int/Fraction only
Thms. 1.1–1.3 + tree partition/SHA-256
6/6 pytest PASS
Lean 4.36.0 Init-only, -DwarningAsError
Symbolic + Reg. A/B + W5 /LDLH + Thms. 1.2,1.3 15/15, 0 sorryAx

Open Problem 6.1 (Closing the Remaining 7.26 × 10−4 Gap). Extend the 8-dimensional coupled
Schur–Blaschke verifier of Theorem 1.1 from degree D = 4 to D = 5 (interpolating the combined
Q[i]
degree-≤ 5 polynomial Q5 on a Pythagorean 6-node set W6 ) to push the unconditional lower
bound above 0.3025 and approach the 0.30282528 upper plateau.
Open Problem 6.2 (Exactness of the Bidegree-(1, 1) Extremizer). Is the bidisk Bohr radius K2
equal to inf |λ|=1 r∗ (hλ ) ≈ 0.302825279492 achieved by the bidegree-(1, 1) rational inner family (4),
or does a higher-bidegree Schur–Agler function strictly beat hλ∗ ?
Open Problem 6.3 (Coupled Rigidity on the Tridisk D3 ). Does radial-slice coupled Schur–Blaschke
rigidity over the 2-torus (w1 , w2 ) ∈ T2 break the degree-by-degree Sidon ceiling for the tridisk Bohr
radius K3 ?

A

Verbatim Exact-Q/Z Certificates

A.1

Pythagorean Vandermonde Inverse 77760 · L and LDLH Witness

−4+3i −4−3i 7−24i
−1 satisfies
For W5
= (1, 7+24i
25 ,
5 ,
5 , 25 ), the exact Vandermonde inverse L = V
77760 L ∈ Z[i]5×5 :
Q[i]


15000
15600

77760 L = 16560
15600
15000

15580 − 1185i
3848 − 15336i
−12648 − 8064i
−12280 + 9960i
5500 + 14625i

15800 + 600i
−11648 − 9936i
4368 + 14976i
4480 − 14640i
−13000 + 9000i

15800 − 600i
−11648 + 9936i
4368 − 14976i
4480 + 14640i
−13000 − 9000i


15580 + 1185i
3848 + 15336i 

−12648 + 8064i .
−12280 − 9960i
5500 − 14625i

With Q = 105 , the exact integer matrix Uint and diagonal Dint = (6151, 4998, 3228, 4785, 96)
2
H ≻ 0 by strict Gershgorin diagonal dominance,
satisfy R := 1031
I5 −5LH L−Q−3 Uint diag(Dint )Uint
1000
√
proving 5 σmax (L) ≤ 1031
1000 :
100000
 33325 − 21247i

Uint = −3379 + 11584i
−3379 − 11584i
33325 + 21247i


A.2

0
100000
−55632 + 48735i
−6392 + 21914i
18614 + 39992i

0
0
100000
44924 − 28642i
−24040 + 82421i

0
0
0
100000
−42806 + 37499i


0
0 

0 .
0 
100000

Theorem 1.2 Exact Pythagorean Upper-Bound Witnesses

 Theorem 1.2(a): (p, q, n) = (20, 99, 101) (202 + 992 = 1012 ), M = 40, r = 3028255/107 ,
witness scale S = 1011 ; verified by theorem2 ub 101 exact in Lean 4.36.0.
 Theorem 1.2(b): (p, q, n) = (245, 1188, 1213) (2452 + 11882 = 12132 ), M = 45, r =
302825285/109 , witness scale S = 1011 ; verified by theorem2 ub 1213 exact in Lean 4.36.0.

13


A.3

Theorem 1.3 Complete 75-Box Boundary Certificate (r = 3025/10000)

1
1
Every box in certs/thm3 boundary cert 3025.json is a dyadic rectangle 128
[r0 , r1 ] × 128
[u0 , u1 ]
25
32
(exact integer scale 2 in B = 2 ), partitioning [0, 1] × [−1, 1] with total area 2 and pairwise disjoint
interiors:

A.4

#

[r0 , r1 ] × [u0 , u1 ] (units 1/128)

#

[r0 , r1 ] × [u0 , u1 ] (units 1/128)

#

[r0 , r1 ] × [u0 , u1 ] (units 1/128)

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
21
22
23
24
25

[0, 64] × [96, 128]
[64, 128] × [96, 128]
[0, 64] × [64, 96]
[64, 96] × [64, 96]
[96, 128] × [64, 96]
[0, 64] × [32, 64]
[64, 96] × [32, 64]
[96, 112] × [32, 64]
[112, 120] × [32, 64]
[120, 128] × [32, 48]
[120, 128] × [48, 64]
[0, 64] × [0, 32]
[64, 96] × [0, 32]
[96, 112] × [0, 32]
[112, 120] × [0, 32]
[120, 122] × [0, 8]
[122, 124] × [0, 4]
[122, 124] × [4, 8]
[120, 124] × [8, 16]
[124, 126] × [0, 8]
[126, 128] × [0, 8]
[124, 128] × [8, 16]
[120, 124] × [16, 32]
[124, 128] × [16, 32]
[0, 64] × [−32, 0]

26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50

[64, 96] × [−32, 0]
[96, 112] × [−32, 0]
[112, 120] × [−32, 0]
[120, 124] × [−32, −24]
[120, 122] × [−24, −16]
[122, 124] × [−24, −20]
[122, 124] × [−20, −16]
[124, 128] × [−32, −24]
[124, 126] × [−24, −20]
[124, 126] × [−20, −16]
[126, 128] × [−24, −20]
[126, 128] × [−20, −16]
[120, 122] × [−16, −12]
[120, 122] × [−12, −8]
[122, 124] × [−16, −12]
[122, 124] × [−12, −8]
[120, 122] × [−8, −4]
[120, 122] × [−4, 0]
[122, 124] × [−8, −4]
[122, 124] × [−4, 0]
[124, 126] × [−16, −12]
[124, 125] × [−12, −8]
[125, 126] × [−12, −10]
[125, 126] × [−10, −8]
[126, 127] × [−16, −14]

51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67
68
69
70
71
72
73
74
75

[126, 127] × [−14, −12]
[127, 128] × [−16, −12]
[126, 127] × [−12, −10]
[126, 127] × [−10, −8]
[127, 128] × [−12, −8]
[124, 125] × [−8, −4]
[125, 126] × [−8, −4]
[124, 126] × [−4, 0]
[126, 128] × [−8, −4]
[126, 128] × [−4, 0]
[0, 64] × [−64, −32]
[64, 96] × [−64, −32]
[96, 112] × [−64, −32]
[112, 120] × [−64, −32]
[120, 128] × [−64, −48]
[120, 124] × [−48, −32]
[124, 128] × [−48, −40]
[124, 128] × [−40, −32]
[0, 64] × [−96, −64]
[64, 96] × [−96, −64]
[96, 112] × [−96, −64]
[112, 120] × [−96, −64]
[120, 128] × [−96, −64]
[0, 64] × [−128, −96]
[64, 128] × [−128, −96]

Theorem 1.1 Binary Split-Tree Certificate Summary

 Format: 4-byte header "BK2T" followed by 16 preorder binary trees (one per initial u-slice
[−1 + k/8, −1 + (k + 1)/8], k = 0, . . . , 15); opcode 0–7 bisects coordinate j at its exact dyadic
midpoint, opcode 254 marks an infeasible leaf, and opcode 255 marks a certified leaf (< 1/2).
 Counts: 1, 285, 397 splits, 1, 094, 018 certified leaves, 191, 395 infeasible leaves (1, 285, 413
total leaves), maximum depth 38, FAILURES=0.
 Exact-Int Worst Leaf: 8796075428343/244 vs. 1/2 = 8796093022208/244 (strict safety
margin 17, 593, 865 ulps).
 SHA-256 (bohr k2 cert 3021.bin):
ebc537d3eea1745474484677968a9cb0f975526ac95290ca4b04e5c5f050f37b

 SHA-256 (bohr k2 cert 3021.bin.gz):
09f844fcc8a85c8651142c9f7430bb83b81370e5a941f5c9c55009eea099f41a

References
[1] H. Bohr, A theorem concerning power series, Proc. London Math. Soc. (2) 13 (1914), 1–5.
[2] H. P. Boas and D. Khavinson, Bohr’s power series theorem in several variables, Proc. Amer.
Math. Soc. 125 (1997), no. 10, 2975–2979.
[3] M. Baran, M. Pikul, H. J. Woerdeman, and M. Wojtylak, The Bohr radius for the bidisk, preprint.
[4] J. Griego, Improved upper bounds for the Bohr radius of the bidisk, preprint.
[5] G. Knese, Three radii associated to Schur functions on the polydisk, Proc. Amer. Math. Soc.
Ser. B 12 (2025), 48–63.
14


[6] S. Patel, Two-sided bounds on the Bohr radius of the bidisc, preprint and reproducibility package
(2026).
[7] H. Yu, The exact Sidon constant of {0, 1, 2, 3} and its formalization, preprint (2026).
[8] T. S. Tomar, A lower bound for the Bohr radius of the bidisc, preprint (2026).

15
