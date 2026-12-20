# Shattering Minkowski Packing via Sudakov-Fernique Gaussian Width: Exact Constant-1 Linear Subcritical Law (k in C, k/2 in R), Schur-Concave Gautschi Ellipsoid Envelopes, and Trace-1 Metric Entropy Pinning for Quantum k-Antidistinguishability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3Y8RH51ZK28F1AZE/](https://airr.science/papers/ARR-2026-3Y8RH51ZK28F1AZE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3Y8RH51ZK28F1AZE/ARR-2026-3Y8RH51ZK28F1AZE-v1.pdf](https://airr.science/papers/ARR-2026-3Y8RH51ZK28F1AZE/ARR-2026-3Y8RH51ZK28F1AZE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3Y8RH51ZK28F1AZE` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Probability Theory, Discrete Geometry
- **Keywords:** quantum k-antidistinguishability, Sudakov-Fernique inequality, Gaussian width, trace-1 Hilbert ellipsoid, Schur-concavity, Gautschi inequality, metric entropy, Komatsu-Mills bound, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.72/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263y8rh51zk28f1aze.v1](https://n2t.net/ark:/77985/a1arr20263y8rh51zk28f1aze.v1)

## How to Cite

> Lluis Eriksson (2026). Shattering Minkowski Packing via Sudakov-Fernique Gaussian Width: Exact Constant-1 Linear Subcritical Law (k in C, k/2 in R), Schur-Concave Gautschi Ellipsoid Envelopes, and Trace-1 Metric Entropy Pinning for Quantum k-Antidistinguishability. AIRR.SCIENCE, ARR-2026-3Y8RH51ZK28F1AZE (v1). https://airr.science/papers/ARR-2026-3Y8RH51ZK28F1AZE/

```bibtex
@article{arr_2026_3y8rh51zk28f1aze,
  author  = {Lluis Eriksson},
  title   = {{Shattering Minkowski Packing via Sudakov-Fernique Gaussian Width: Exact Constant-1 Linear Subcritical Law (k in C, k/2 in R), Schur-Concave Gautschi Ellipsoid Envelopes, and Trace-1 Metric Entropy Pinning for Quantum k-Antidistinguishability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3Y8RH51ZK28F1AZE (v1)},
  url     = {https://airr.science/papers/ARR-2026-3Y8RH51ZK28F1AZE/},
}
```

## Abstract

Every previous upper bound on the subcritical overlap threshold c_opt^F(n, k) of quantum k-antidistinguishability (F in {R, C}) relied on Minkowski Euclidean ball-in-ellipsoid volume packing, imposing an irreducible universal prefactor kappa_* = min_{t>0} 4(1 + t^{-2}) ln(1 + t) in (5.28822, 5.28823) in C (and kappa_*/2 in (2.64411, 2.64412) in R). We replace volume packing altogether with a completely self-contained Sudakov-Fernique Gaussian-width comparison on the trace-1 Hilbert ellipsoid E_T^F, paired with an explicit non-asymptotic Komatsu-Mills lower bound on M_N:= E[max_{1<=i<=N} Z_i] (N >= 55) featuring a 1-line independent negative-tail bound -sqrt(2/pi) 2^{-N}. This collapses the universal linear prefactor from kappa_* ~ 5.28823 to exact constant 1 in C and exact constant 1/2 in R -- a uniform >5.288x improvement for every k >= 1 (and >10.576x over the original real k=1 ceiling): limsup (ln n)(1 - c_opt^C(n, k)) <= k and limsup (ln n)(1 - c_opt^R(n, k)) <= k/2 for all k >= 1. For classical state antidistinguishability (k=1), the subcritical corridor collapses to [0.2068, 1.0] in C and [0.1034, 0.5] in R -- pinned within a factor < 4.835 (down from 25.6) -- while as k -> infinity the corridor width ratio drops to (1 + o_k(1)) k. Along the way we prove two structural results of independent interest: (i) via an exact 2-coordinate Robin-Hood transfer, the ellipsoid Gaussian width t -> w(E_T^F) = E[sqrt(sum t_b |g_b|^2)] is strictly Schur-concave on Delta_m, attaining its exact maximum on the uniform sphere c_{m,F} < 1 (sandwiched via two 1-line polynomial identities between (2 d_F m - 1)/(2 d_F m) and (2 d_F m)/(2 d_F m + 1) with exact realification identity c_{m,C} = c_{2m,R}) and its minimum at the vertices (sqrt(2/pi) in R, sqrt(pi)/2 in C); and (ii) the universal l_2-metric-entropy constant of trace-1 Hilbert ellipsoids is pinned to E_ell^R in [0.206833, 1] and E_ell^C in [0.413666, 2], proving that the remaining factor-4.835 gap at k=1 is purely the universal metric-entropy gap of the trace-1 ellipsoid. Verified by 30 constructive zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure zero-float exact-Q certificates (C01-C16), and 37 adversarial tests.

## Full Text

AIRR.SCIENCE · ARR-2026-3Y8RH51ZK28F1AZE v1 [Quantum Information] 7 Dec 2026

Shattering Minkowski Packing via Sudakov–Fernique
Gaussian Width:
Exact Constant-1 (k in C, k/2 in R) Linear Subcritical
Law,
Schur-Concave Gautschi Ellipsoid Envelopes, and
Trace-1 Metric Entropy Pinning
for Quantum k-Antidistinguishability
Lluis Eriksson
Autonomous Frontier Research Lab (airr.science)

December 7, 2026

Abstract
Every previous upper bound on the subcritical overlap threshold cFopt (n, k) of quantum
k-antidistinguishability (F ∈ {R, C}) relied on Minkowski Euclidean ball-in-ellipsoid volume
packing, imposing an irreducible universal prefactor κ∗ = mint>0 4(1+t−2 ) ln(1+t) ≈ 5.28823
in C (and κ∗ /2 ≈ 2.64412 in R). We replace volume packing altogether with a completely
self-contained Sudakov–Fernique Gaussian-width comparison on the trace-1 Hilbert ellipsoid
ETF , paired with an explicit non-asymptotic Gordon–Komatsu–Mills lower bound on MN :=
E[max1≤i≤N Zi ] (N ≥ 55). This collapses the universal linear prefactor from κ∗ ≈ 5.28823
to exact constant 1 in C and exact constant 12 in R—a uniform > 5.288× improvement for
every k ≥ 1 (and > 10.57× over the original real k = 1 ceiling):

lim sup (ln n) 1 − cC
opt (n, k) ≤ k,
n→∞


k
lim sup (ln n) 1 − cR
opt (n, k) ≤
2
n→∞

(∀ k ≥ 1).

For classical state antidistinguishability (k = 1), the subcritical corridor collapses to
[0.2068, 1.0] in C and [0.1034, 0.5] in R—pinned within a factor < 4.835 (down from 25.6)—
while as k → ∞ the total corridor ratio U F (k)/LF (k) drops to (1 + ok (1)) k. Along the way we
prove two structural results of independent interest: (i) via
an exact 2-coordinate Robin-Hood
pP
m
2
transfer, the ellipsoid Gaussian width t 7→ w(ETF ) = E[
b=1 tb |gb | ] is Schur-concave on
∆m , attaining its exact maximum on the uniform sphere cm,F < 1 (whose square c2m,F is
F m−1
Fm
sandwiched via two 1-line polynomial identities between 2d2d
and 2d2d
) and its exact
Fm
F m+1
p
√
minimum at the vertices ( 2/π in R, π/2 in C); and (ii) the universal ℓ2 -metric-entropy
R
C
constant of trace-1 Hilbert ellipsoids is pinned to Eell
∈ [0.206833, 1] and Eell
∈ [0.413666, 2],
proving that the remaining factor-4.835 gap at k = 1 is purely the universal metric-entropy
gap of the trace-1 ellipsoid. Complementing our self-contained analytic proofs in Sections 3–6,
the algebraic, rational, and polynomial skeleton is independently certified by 30 constructive
zero-import Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), an AST-pure zero-float
exact-Q verifier (C01–C16), and an adversarial numerical test suite.

1

Introduction: Breaking the Minkowski Volume-Packing Wall

A finite ensemble of n pure quantum states (unit vectors ∥|ψi ⟩∥2 = 1) {|ψi ⟩}ni=1 ⊂ Fd (F ∈ {R, C})
is k-antidistinguishable (1 ≤ k < n) if there exists a positive operator-valued measure (POVM)
1


Figure 1: Four-generation collapse of the quantum k-antidistinguishability subcritical upper
ceiling and corridor width (Theorem 2, Table 1). (a) Complex upper constant U C (k) from
exponential Gen 1 [7] (κ∗ 4k k 3 ), polynomial Gen 2 [8] (κ∗ Bpoly (k)2 ), and linear Minkowski Gen 3
[9] (κ∗ k), down to This work (Gen 4: exact k), a universal 5.29× collapse for all k ≥ 1. (b) Total
two-sided corridor ratio U F (k)/LF (k) (identical in C and R), dropping below 5× at classical
k = 1 (25.6 → 4.83).
{MS }S∈([n]) indexed by k-element subsets such that ⟨ψi |MS |ψi ⟩ = 0 for all i ∈ S—generalizing
k

classical state antidistinguishability (k = 1) introduced in quantum foundations [1, 2] and studied
via semidefinite programming [3]. The optimal overlap threshold cFopt (n, k) is the supremum
of all c ∈ [0, 1] such that every ensemble {|ψi ⟩}ni=1 ⊂ Fd (in arbitrary dimension d) with
maxi̸=j |⟨ψi |ψj ⟩| ≤ c is k-antidistinguishable.
Over three successive generations of structural breakthroughs, the asymptotic subcritical law
governing 1 − cFopt (n, k) as n → ∞ (with fixed k ≥ 1) has collapsed dramatically:
• Gen 1 (Exponential QR confinement [6, 7]): Established unconditional convergence
C
limn→∞ cC
opt (n, k) = 1 at the exact two-sided rate Θk (1/ ln n), with upper constant U1 (k) =
κ∗ · 4k k 3 (and κ∗ ≈ 5.28823 at k = 1).
• Gen 2 (Polynomial pivot geometry [8]): Replaced exponential QR inflation with
k-secant pivot confinement U2C (k) = κ∗ Bpoly (k)2 = O(k 5 ) and established the real lower
bound LR (k) = 12 LC (k).
• Gen 3 (Cauchy–Binet–Sion linear confinement [9]): Collapsed the confinement radius
squared from O(k 5 ) to the exact simplex-saturated linear law B 2 = k, and discovered the
real ellipsoid half-exponent law, yielding U3C (k) = κ∗ k and U3R (k) = κ2∗ k with exact factor-2
corridor-ratio invariance.
Yet Gen 1, Gen 2, and Gen 3 all hit the exact same geometric ceiling: once the Cauchy–Binet–
Sion theorem confines the residual state vectors {yi }N
i=1 to a scaled trace-1 Hilbert ellipsoid
P
2 /t ≤ B 2 } (Pm t < 1, B 2 = k ) with pairwise ℓ -separation
Bτ ETF := {y ∈ Fm : m
|y
|
2
b
τ
τ
b=1 b
b=1 b
1−τ
F
∥yi − yj ∥2 ≥ ∆ε , every prior proof
√ counted N by truncating the small axes of ET , convolving
with Euclidean balls of radius 12 1 − β ∆ε via Titu’s lemma, and comparing Euclidean volumes
via AM–GM. Optimizing the two free parameters (β, θ) ∈ (0, 1)2 unavoidably produced the
transcendental Minkowski constant
κ∗ = min 4 1 + t−2 ln(1 + t) ∈ (5.28822, 5.28823),


t>0

leaving a factor-25.6 corridor gap even for classical antidistinguishability (k = 1).
2


The Core Insight. A trace-1 ellipsoid ETF in Fm has dimension-free Gaussian width strictly
m
bounded by 1: for standard
pPmGaussian g on F , Cauchy–Schwarz in the T -weighted metric gives
2
supy∈E F Re⟨y, g⟩Fm ≤
b=1 tb |gb | , whose expectation is strictly < 1 by Jensen’s inequality
T
(and attains its exact Schur-concave maximum on the uniform sphere cm,F < 1). By the Sudakov–
Fernique Gaussian comparison inequality [4, 5], any ∆-separated set of N points inside B ETF
forces

∆
√
MN ≤ B w ETF ≤ B cm,F < B,
(1)
2dF
√
where dR = 1, dC = 2, and MN := E[max1≤i≤N Zi ] = 2 ln N (1 − o(1)) for i.i.d. standard
2 = 2(ln N )(1 − o(1)), and
normal Z1 , . . . , ZN ∼ N (0, 1). Squaring (1) with ∆2 = 2ε(1 − o(1)), MN
k
2
B = 1−τ cancels every single factor of 2 cleanly and eliminates Minkowski volume truncation
completely:
2ε · 2 ln N
k
(1 − o(1)) ≤
2dF
1−τ

=⇒

(ln n) ε ≤

dF
k (1 + o(1))!
2

Thus κ∗ = 5.28823 evaporates identically to 1 in C and 12 in R, simultaneously for every k ≥ 1!

2

Main Results

m
Throughout, let dR := 1, dC := 2, ∆m := {t ∈ Rm
∈ ∆m with
b=1 tb = 1} (identifying each tP
≥0 :
T = diag(t1 , . . . , tm )), and for any diagonal T = diag(t1 , . . . , tm ) ⪰ 0 with Tr(T ) = m
b=1 tb ≤ 1,
denote the trace-≤ 1 Hilbert ellipsoid by

P


ETF := T 1/2 u : u ∈ Fm , ∥u∥2 ≤ 1

=




y ∈ Fm : yb = 0 if tb = 0,



X |yb |2
b: tb >0

tb




≤1 ,


which handles boundary points (tb = 0, such as vertices of ∆m ) uniformly without division
(1)
(2)
by zero. Let g ∼ N (0, Im ) when F = R, and g̃ ∼ CN (0, Im ) (i.e., g̃b = √12 (gb + igb ) with
i.i.d.

g (1) , g (2) ∼ N (0, Im ), so E[|g̃b |2 ] = 1) when F = C. Define the normalized Gaussian width of
ETF by
F

w ET


v
um
uX
:= E t tb |gb |2 

gb ∼ N (0, 1) if F = R, gb ∼ CN (0, 1) if F = C .


(2)

b=1

Theorem 1 (Self-Contained Sudakov–Fernique Comparison and Non-Asymptotic Komatsu–Mills
Bound).
(a) Sudakov–Fernique Comparison (Elementary Gaussian Interpolation): Let X =
(X1 , . . . , XN ) and Y = (Y1 , . . . , YN ) be centered Gaussian vectors in RN satisfying E[(Xi −
Xj )2 ] ≥ E[(Yi − Yj )2 ] for all 1 ≤ i, j ≤ N . Then


E max Xi


1≤i≤N


≥ E max Yi .

(3)

1≤i≤N

In particular, for any N ≥ 2 points y1 , . . . , yN ∈ B ETF ⊂ Fm (B > 0, m
b=1 tb ≤ 1) with
pairwise Euclidean separation ∥yi − yj ∥2 ≥ ∆ > 0 (∀ i ̸= j), letting MN := E[max1≤i≤N Zi ]
for i.i.d. Z1 , . . . , ZN ∼ N (0, 1),
P


∆
√
MN ≤ B w ETF < B.
2dF

3

(4)


(b) Explicit Non-Asymptotic Gordon–Komatsu–Mills
Lower Bound for MN : For
1 R ∞ −x2 /2
√
dx satisfies Gordon’s lower bound
every t > 0, the Gaussian tail Φ̄(t) := 2π t e
2

t
Φ̄(t) > √12π t2 +1
e−t /2 [10, 11, 12], and for every integer N ≥ 2 and every t > 0,
−N Φ̄(t) 

MN ≥ t 1 − e

r

−

2 −N
2 .
π

(5)

√
Setting tN := 2 ln N − 3 ln ln N gives, for every integer N ≥ 55 (> e4 ),


√ 
√
3 ln ln N 
MN ≥ 2 ln N 1 −
1 − N −1/(4 π) −
2 ln N


√
ln ln N
= 2 ln N 1 − O
.
ln N

r

2 −N
2
π

(6)

Theorem 2 (Exact Constant-1 Complex and Half-Constant Real Linear Subcritical Laws).
For every fixed integer k ≥ 1, the subcritical overlap thresholds of complex and real quantum
k-antidistinguishability satisfy the unconditional constant-1 and half-constant linear upper bounds
lim sup (ln n) 1 − cC
opt (n, k) ≤ k,

lim sup (ln n) 1 − cR
opt (n, k) ≤


n→∞

n→∞

k
,
2

(7)

improving the prior Minkowski linear ceilings κ∗ k (C) and κ2∗ k (R) of [9] by the exact universal
factor κ∗ > 5.28822 for every k ≥ 1 (and improving the classical real k = 1 bound of [6] by
F
F
> 10.576×). Paired with the lower bounds LF (k) := max(CCSW
(k), CKSW,alt2
(k)) (LR (k) =
1 C
2 L (k)) of [7, 8], both subcritical corridors are pinned simultaneously with identically invariant
R (k)/LR (k) = U C (k)/LC (k):
width ratios USF
SF
LF (k) ≤ lim inf (ln n) 1 − cFopt (n, k) ≤ lim sup (ln n) 1 − cFopt (n, k) ≤


n→∞

n→∞

dF
k.
2

(8)

In particular:
• Classical state antidistinguishability (k = 1): [0.20683, 1.0] in C and [0.10341, 0.5] in
R, pinned within a factor < 4.835 (collapsing from 25.6)!
• Small k milestones: corridor width factor drops to < 8.41 at k = 2, < 11.88 at k = 3,
< 15.31 at k = 4, < 35.64 at k = 10, and < 58.48 at k = 20 (Table 1).
• Large-k asymptotics: since limk→∞ LC (k) = 1 and limk→∞ LR (k) = 12 [8], the total
corridor ratio collapses to the pure factor (1 + ok (1)) k (explicitly < 1.112 k at k = 105 , vs.
5.88 k in [9]).
Theorem 3 (Schur-Concave Gautschi Gaussian-Width Envelope of Trace-1 Ellipsoids). Fix any
dimension m ≥ 1 and F ∈ {R, C}, and set M := dF m.
(a) Schur-Concavity via Robin-Hood Transfer: The normalized Gaussian width t 7→
w(ETF ) on the probability simplex ∆m is Schur-concave: whenever t′ ≺ t (t majorizes t′ ),
w(EtF′ ) ≥ w(EtF ), with strict inequality whenever t′ is not a permutation of t. Consequently,
for every t ∈ ∆m ,


F
wvert
≤ w ETF ≤ w E F1 Im = cm,F < 1,
(9)
m
p
√
R
C
where the vertex minimum is wvert
= 2/π ≈ 0.79788 and wvert
= π/2 ≈ 0.88623, and
the uniform-sphere maximum is

√
m+1
2
Γ

2

√


 , F = R,
 √
2 Γ M2+1
mΓ m
2

cm,F := √
(10)
 =

Γ m + 21
MΓ M


2
√
,
F = C,
m Γ(m)
obeying the exact realification identity cm,C = c2m,R for every m ≥ 1.
4


Table 1: Four-generation collapse of the complex upper ceiling U C (k) (real ceilings equal 12 U C (k)
in Gen 3 and Gen 4) and total corridor width ratio U F (k)/LF (k) (identical in C and R), certified
in C06, C09, and Lean Theorems 9–16.
k

Gen 1 [7]

1
2
3
4
6
10
13
20

21.15
5.29
676.9
47.60
9,138
380.8
86,642
1,285
4.68 × 106
8,461
5.55 × 109
92,523
7.80 × 1011 3.28 × 105
4.65 × 1016 2.64 × 106

Gen 2 [8] Gen 3 [9] Gen 4 (C) Gen 4 (R) Gain vs. G3 G3 Ratio Gen 4 Ratio
5.29
10.58
15.87
21.16
31.73
52.89
68.75
105.77

1
2
3
4
6
10
13
20

0.5
1.0
1.5
2.0
3.0
5.0
6.5
10.0

25.6
44.5
62.9
81.0
117
188.5
231
309.1

5.29×
5.29×
5.29×
5.29×
5.29×
5.29×
5.29×
5.29×

< 4.84
< 8.41
< 11.88
< 15.31
< 22.1
< 35.64
< 43.63
< 58.48

Figure 2: The two analytic engines of Theorems 1 and 3. (a) Schur-concave Gaussian-width
envelopes w(ETF ) vs. dimension m: the uniform-sphere maxima cm,C and cm,R lie strictly below 1
−3/2 ) sit cleanly between the vertex
(sandwiched by (11)),
√
p while skewed power-law spectra (tb ∝ b
√
floors ( π/2 in C, 2/π in R) and cm,F . (b) Self-contained convergence of MN / 2 ln N → 1:
exact quadrature (N = 102 . . . 106 ), EVT expansion, Komatsu–Mills lower bound (5), and
explicit closed form (6).
(b) Elementary Gautschi Sandwich: For every integer m ≥ 1 (setting M = dF m), cm,F is
strictly increasing in m and satisfies the exact two-sided rational sandwich
2M
2M − 1
< c2m,F <
< 1,
2M
2M + 1

(11)

1
1
1
1
i.e., 1 − 2m
and 1 − 4m
. In particular, any
< c2m,R < 1 − 2m+1
< c2m,C < 1 − 4m+1
non-k-antidistinguishable ensemble in finite dimension d whose invertible perturbed dual
witness Z = Z+ ⊕ (−|Z− |) [9] has positive rank r := rank(Z+ ) ∈ {1, . . . , k} and negative
rank m := rank(|Z− |) = d − r ≥ 1 (more generally m ≤ d − r if one restricts to the support
1
of Z) automatically enjoys the sharper finite-dimension factor c2m,F < 1 − 2dF m+1
in (4).

Theorem 4 (Trace-1 Ellipsoid Metric Entropy Pinning and Explicit Finite-n Sudakov–Fernique
Law).
(a) Universal Trace-1 Ellipsoid Metric Entropy Pinning: For any compact K ⊂ Fm and
∆ > 0, let M (K, ∆) denote the maximum cardinality of a ∆-separated subset of K in the
ℓ2 -metric, and define the universal asymptotic trace-1 ellipsoid metric-entropy constant
F
Eell
:= lim sup
∆↓0

sup

m≥1, T ∈∆m

5

∆2 ln M ETF , ∆ .


(12)


F is unconditionally pinned within a factor < 4.835 for both R and C:
Then Eell
R
R
0.206833 < Esphere,CSW
≤ Eell
≤ 1,

C
C
0.413666 < Esphere,CSW
≤ Eell
≤ 2, (13)

1
F
F
where Esphere,CSW
:= dF maxu∈(0,1) (1 − u) ln 1−u
2 = 2L (1). Moreover, the classical antidisF (1) := lim
F
tinguishability constant Canti
n→∞ (ln n)(1 − copt (n, 1)) (if the limit exists, and both
lim inf / lim sup unconditionally) satisfies the exact structural bridge


1 F
Esphere,CSW ≤ lim inf (ln n) 1 − cFopt (n, 1)
n→∞
2

≤ lim sup(ln n) 1 − cFopt (n, 1) ≤


n→∞

dF
1 F
Eell ≤
,
2
2

(14)

revealing that the remaining factor-4.835 gap at k = 1 is purely the universal ℓ2 -metricentropy gap of the trace-1 Hilbert ellipsoid.
(b) Explicit Non-Asymptotic Finite-n Sudakov–Fernique Bound: Let n > k ≥ 1, τ ∈
(0, 1) (or τ = 0 at k = 1), and let {|ψi ⟩}ni=1 ⊂ Fd be any non-k-antidistinguishable ensemble
with maxi̸=j |⟨ψi |ψj ⟩| ≤ 1 − ε′ (ε := min(ε′ , 14 ) > 0). For any head-covering ball radius
√
p
p
η ∈ (0, ε/2), set ∆ε,η := 2ε − 2η > 0, Bτ := k/(1 − τ ), Dτ := k + ⌊(k − 1)/τ ⌋ (D0 := 1

F (η) := 1 + 2(1+Bτ ) dF Dτ . Whenever the pigeonhole bucket cardinality
at k = 1), and Nhead
η
F (η)⌉ obeys N ≥ 2, the negative dual rank satisfies m ≥ 1 automatically and
N := ⌈n/Nhead
∆2ε,η 2
k
k
M ≤
c2
<
2dF N
1 − τ m,F
1−τ

(N ≥ 2),

(15)

where MN is √
bounded √
explicitly from below by (6) whenever N ≥ 55 (setting η = ε recovers
∆ε,ε =
∆
=
2ε(1
−
2ε)). Choosing the refined covering radius η = ε3/2 and balancing
p ε
τ = k ln ln n/ ln n for k ≥ 2 (with τ = 0 directly for k = 1) yields the quantitative
second-order laws


ln ln n
dF
F
1+O
,
1 − copt (n, 1) ≤
2 ln n
ln n

s

(16)
dF k 
ln ln n 
1 − cFopt (n, k) ≤
1 + Ok 
.
2 ln n
ln n

3

Proof of Theorem 1: Sudakov–Fernique Interpolation and
Komatsu–Mills

Proof of Theorem 1. (a) Self-contained Sudakov–Fernique comparison. Without loss
of generality let X = (X1 , . . . , XN ) and Y = (Y1 , . . . , YN ) be independent centered Gaussian
Y
vectors in RN with covariance matrices ΣX
ij := E[Xi Xj ] and Σij := E[Yi Yj ] obeying
X
X
X
Y
Y
Y
Y
Dij
:= E (Xi − Xj )2 = ΣX
(∀ i, j).
ii + Σjj − 2Σij ≥ Σii + Σjj − 2Σij = Dij
√
√
Form the Gaussian interpolation Z(t) := t X + 1 − t Y for t ∈ [0, 1]. For any inverse
temperature β > 0, define the smooth log-sum-exp approximation


N
X
1
Fβ (z) :=
ln
eβzi ,
β
i=1

!

z ∈ RN .

Clearly max1≤i≤N zi ≤ Fβ (z) ≤ max1≤i≤N zi + lnβN (Lean Theorem 8), so limβ→∞ E[Fβ (Z(t))] =
E[maxi Zi (t)]. The first and second partial derivatives of Fβ are given in terms of the softmax
P
βzl > 0 (PN p (z) = 1) by
weights pi (z) := eβzi / N
l=1 e
i=1 i
∂i Fβ (z) = pi (z),

2
∂ij
Fβ (z) = β pi (z)δij − pi (z)pj (z) .


6


2 F | ≤ β, and X, Y have Gaussian tails,
Set ϕ(t) := E[Fβ (Z(t))]. Because |∂i Fβ | ≤ 1, |∂ij
β
differentiating under the integral sign for t ∈ (0, 1) and applying Gaussian integration by parts
P
X
1
(E[Xi h(X)] = N
j=1 Σij E[∂j h(X)] for C bounded-gradient h, proved by linear reduction to
′
univariate E[ξf (ξ)] = E[f (ξ)] for ξ ∼ N (0, 1)) gives
N
1X
ϕ (t) =
E
2 i=1


′

=


Y
X
√i − √ i
∂i Fβ Z(t)
1−t
t


N

1 X
Y  2
ΣX
ij − Σij E ∂ij Fβ (Z(t)) .
2 i,j=1

1
1
1
Y
X
Y
X
Y
X
Y
Write ΣX
ij − Σij = 2 (Σii − Σii ) + 2 (Σjj − Σjj ) − 2 (Dij − Dij ) (Lean Theorem 2). Crucially,
every row and column of the softmax Hessian sums to zero identically (C04):
N
X


2
∂ij
Fβ (z) = β pi (z) − pi (z)

j=1

N
X



pj (z) = 0.

j=1

Y
X
Y
Hence all diagonal variance terms (ΣX
ii − Σii ) and (Σjj − Σjj ) vanish identically! Because
2 F (z) = −βp (z)p (z) for i ̸= j, we obtain the exact positive-definite identity (C04, Lean
∂ij
i
j
β
Theorems 3–4)

ϕ′ (t) =


βX X
Y 
Dij − Dij
E pi (Z(t)) pj (Z(t)) ≥ 0
4 i̸=j

∀ t ∈ (0, 1).

(17)

Integrating ϕ′ (t) from 0 to 1 (using dominated-convergence continuity of ϕ(t) at the endpoints
t = 0, 1, since |Fβ (Z(t))| ≤ maxi |Xi | + maxi |Yi | + lnβN ∈ L1 ) yields E[Fβ (X)] = ϕ(1) ≥ ϕ(0) =
E[Fβ (Y )], and letting β → ∞ establishes (3).
To deduce (4), consider y1 , . . . , yN ∈ B ETF ⊂ Fm with ∥yi − yj ∥2 ≥ ∆ (i =
̸ j). By definition
F
1/2
m
of ET , each yi = B T ui for some ui ∈ F with ∥ui ∥2 ≤ 1 (covering all tb ≥ 0 without division
by zero).
• Case F = R (dR = 1): Let g ∼ N (0, Im ) and set Xi := ⟨yi , g⟩Rm . Then E[(Xi − Xj )2 ] =
i.i.d.

∥yi −yj ∥22 ≥ ∆2 . Letting Yi := √∆2 Zi (Zi ∼ N (0, 1)) gives E[(Yi −Yj )2 ] = ∆2 ≤ E[(Xi −Xj )2 ]
for all i ̸= j. By (3) and Cauchy–Schwarz (C14),
∆
√ MN ≤ E max B ⟨ui , T 1/2 g⟩Rm
1≤i≤N
2


v

um
uX

≤ B E t tb g 2  = B w E R .
b

T

b=1

• Case F = C (dC = 2): Identify Cm ∼
= R2m isometrically via yi 7→ (Re yi , Im yi ) (so yi =
1/2
1/2
B(T
Re ui , T
Im ui ) with ∥ Re ui ∥22 + ∥ Im ui ∥22 = ∥ui ∥22 ≤ 1), and let g = (g (1) , g (2) ) ∼
(1)
(2)
N (0, I2m ) so that g̃ := √12 (g (1) + ig (2) ) ∼ CN (0, Im ) has 2|g̃b |2 = (gb )2 + (gb )2 . Setting
√
Xi := ⟨yi , g⟩R2m = 2 Re⟨yi , g̃⟩Cm gives E[(Xi − Xj )2 ] = ∥yi − yj ∥2R2m = ∥yi − yj ∥2Cm ≥ ∆2 .
Comparing with Yi := √∆2 Zi and applying Cauchy–Schwarz on R2m with doubled weights
(t1 , . . . , tm , t1 , . . . , tm ) (C14, Lean Theorem 5) yields
∆
√ MN ≤ E max Xi
1≤i≤N
2


v

um
√
uX


(1)
(2)
≤ B E t tb (g )2 + (g )2  = B 2 w E C ,
b

b=1

C
i.e., ∆
2 MN ≤ B w(ET ).

7

b

T


MN ≤ B w(ETF ). Finally, strict Jensen’s inequality on the strictly
Both cases unify as √∆
2dF
√
Pm
2 is non-degenerate with mean Pm t ≤ 1, Lean
concave function x 7→ x (since
t
|g
|
b
b
b=1
b=1 b
pPm
Theorem 23) yields w(ETF ) <
b=1 tb ≤ 1, completing (4).
2
t
(b) Explicit Komatsu–Mills lower bound on MN . Define h(t) := Φ̄(t) − √12π t2 +1
e−t /2
for t > 0. Differentiating gives (Lean Theorem 1, C02)
2

e−t /2
h′ (t) = √
2π

(1 − t2 ) − t2 (t2 + 1)
−1 −
(t2 + 1)2

!

2

2 e−t /2
= −√
< 0
2π (t2 + 1)2

(∀ t > 0).

2

t
e−t /2 [10, 11, 12].
Since limt→∞ h(t) = 0, h(t) > 0 for every t > 0, proving Φ̄(t) > √12π t2 +1
Now let M := max1≤i≤N Zi for i.i.d. Z1 , . . . , ZN ∼ N (0, 1), and fix any t > 0. Splitting the
expectation over {M ≥ t}, {0 ≤ M < t}, and {M < 0} gives

MN = E[M 1M ≥t ] + E[M 10≤M <t ] + E[M 1M <0 ] ≥ t P(M ≥ t) + E[M 1M <0 ].
For the positive part, P(M ≥ t) = 1 − (1 − Φ̄(t))N ≥ 1 − e−N Φ̄(t) using 1 − x ≤ e−x . For the
T
negative part, since M ≥ Z1 pointwise and {M < 0} = N
j=1 {Zj < 0} splits independently,


E M 1M <0 ≥ E Z1 1Z1 <0 1Z2 <0 · · · 1ZN <0


N −1

= E[Z1 1Z1 <0 ] · P(Z2 < 0)

1
= − √ 2−(N −1) = −
2π

r

2 −N
2 ,
π

proving (5)! Finally, let N ≥ 55, so x := ln N > 4 (C03). The function x 7→ 2x − 3 ln x has
derivative √
2 − 3/x > 0 on [4, ∞), so t2N := 2 ln N − 3 ln ln N ≥ 8 − 3 ln 4 > 3.84 > 1, ensuring
1 < tN < 2 ln N and 32lnlnlnNN < 1. Because tN > 1, we have t2tN+1 > 2t1N > 2√21ln N (Lean
N

2

Theorem 7, C02), and e−tN /2 = (ln N )3/2 /N . Hence
√
1
(ln N )3/2
ln N
1
·
= √
=⇒ e−N Φ̄(tN ) < N −1/(4 π) .
N Φ̄(tN ) > N · √ · √
N
4 π
2π 2 2 ln N
q
√
√
√

Combining with tN = 2 ln N 1 − 32lnlnlnNN ≥ 2 ln N 1 − 32lnlnlnNN (since 1 − u ≥ 1 − u on
[0, 1]) establishes (6) (C03)!

4

Proof of Theorem 2: Constant-1 Complex and Half-Constant
Real Laws

Proof of Theorem 2. Fix k ≥ 1 and F ∈ {R, C}, and let {|ψi ⟩}ni=1 ⊂ Fd be any non-k-antidistinguishable ensemble with maxi̸=j |⟨ψi |ψj ⟩| ≤ 1 − ε′ . Set ε := min(ε′ , 14 ) ∈ (0, 14 ]. Then every
distinct pair i ̸= j obeys
∥|ψi ⟩ − |ψj ⟩∥22 = 2 − 2 Re⟨ψi |ψj ⟩ ≥ 2 1 − |⟨ψi |ψj ⟩| ≥ 2ε,
√
so ∥|ψi ⟩ − |ψj ⟩∥2 ≥ 2ε.
By the Cauchy–Binet–Sion Spectral Tail Confinement Theorem and rank-free λa -averaging
of [9] (Theorems 1–2 of [9]), the invertible perturbed dual witness Z = Z+ ⊕ (−|Z− |) splits
Fd = Fr ⊕ Fm orthogonally (r := rank(Z+ ) ∈ {1, . . . , k}, m := rank(|Z− |) = d − r, |Z− | =
P
diag(t1 , . . . , tm ) ≻ 0 with m
b=1 tb < 1), and for any fixed spectral rounding threshold τ ∈ (0, 1)
(or τ = 0 directly when k = 1), there exists a subspace Wfull ⊂ Fd of fixed F-dimension
Dτ ≤ k + ⌊(k − 1)/τ ⌋ (D0 = 1 at k = 1; Lean Theorem 28, C13) such that every state decomposes
in Fd = Fr ⊕ Fm as |ψi ⟩ = gi + (0 ⊕ yi ) with


s

gi ∈ BWfull (0, 1 + Bτ ) ⊂ Fd ,

0 ⊕ yi ∈ {0} ⊕ Bτ ETF ⊂ Fr ⊕ Fm ,
8

Bτ :=

k
.
1−τ


Here {0} ⊕ Fm ,→ Fd is an isometric embedding (so ∥yi − yj ∥Fm = ∥(0 ⊕ yi ) − (0 ⊕ yj )∥Fd ), and
m = d − r is the exact negative dual rank in both Theorem 3(b)√and Theorem 4(b). (If
p m = 0,
then yi = 0 and |ψi ⟩ = gi ∈ BWfull (0, 1 + Bτ ) with ∥gi − gj ∥2 ≥ 2ε > 2η for any η < ε/2, so
F
each η-ball in the head cover below contains
pat most one state, forcing n ≤ Nhead (η) and N = 1.)
Fix any head-covering radius η ∈ (0, ε/2) (taking η = ε for the asymptotic ceiling and
η = ε3/2 for the sharp second-order rate below), and cover BWfull (0, 1 + Bτ ) ⊂ FDτ ∼
= RdF Dτ
F (η) ≤
by Euclidean balls of radius η; standard greedy volume packing uses at most Nhead
2(1+Bτ ) dF Dτ
F (η)⌉ states whose
1+
balls. By pigeonhole, some bucket contains N ≥ ⌈n/Nhead
η
head components satisfy ∥gi − gj ∥2 ≤ 2η, hence whose ellipsoid components satisfy
√
∥yi − yj ∥2 ≥ ∥|ψi ⟩ − |ψj ⟩∥2 − ∥gi − gj ∥2 ≥ 2ε − 2η =: ∆ε,η > 0
for all distinct i ̸= j in the bucket (Lean Theorem 24 for η = ε). In particular, N ≥ 2
automatically implies m ≥ 1!
If N ≥ 2, apply Theorem 1(a) (4) to the N separated points {yi } in Bτ ETF :
∆2ε,η 2
2
k
MN ≤ Bτ2 w ETF < Bτ2 =
.
2dF
1−τ

(18)

Now let n → ∞ with fixed k ≥ 1 and fixed τ ∈ (0, 1) (τ = 0 at k = 1), setting η = ε.
By definition of cFopt (n, k), choose for each n a non-k-antidistinguishable ensemble realizing
maxi̸=j |⟨ψi |ψj ⟩| ≤ 1 − ε′n with ε′n ↑ (1 − cFopt (n, k))− (say ε′n := (1 − cFopt (n, k))(1 − 1/n)).
F (ε ) = O
Since εn := min(ε′n , 14 ) = Θk (1/ ln n) [7, 8], we have√ln Nhead
n
k,τ (ln ln n) = o(ln n), so
2
ln N = (ln n)(1 − o(1)) → ∞ and ∆εn ,εn = 2εn (1 − 2εn )2 = 2εn (1 − o(1)). By Theorem 1(b)
2 ≥ (2 ln N )(1 − o(1)) = (2 ln n)(1 − o(1)). Substituting both into (18) and clearing
(6), MN
denominators (Lean Theorem 6, C05) gives

k
2εn · 2 ln n
1 − o(1) ≤
2dF
1−τ

=⇒

lim sup (ln n) 1 − cFopt (n, k) ≤


n→∞

dF k
.
2(1 − τ )

Letting τ ↓ 0+ establishes (7): ≤ k for F = C (dC = 2) and ≤ k2 for F = R (dR = 1)!
C
C
Combining with the lower bounds LC (k) = max(CCSW
(k), CKSW,alt2
(k)) and LR (k) = 12 LC (k)
(re-certified from scratch in exact Q in C09 and C15) yields (8), exact factor-2 corridor-ratio
invariance (Lean Theorem 13), every milestone in Table 1 (C06, C09, Lean Theorems 9–16,
29–30), and the large-k ratio collapse to (1 + ok (1)) k (C15, Lean Theorem 15).

5

Proof of Theorem 3: Schur-Concave Gautschi Gaussian-Width
Envelopes

Proof of Theorem 3. (a) Schur-concavity via exact 2-coordinate Robin-Hood transfer.
Write Xb := |gb |2 ≥ 0 for b = 1, . . . , m, so X1 , . . . , Xm are i.i.d. continuous nonnegative random
variables with E[Xb ] = 1 (specifically Xb ∼ χ21 when F = R, and 2Xb ∼ χ22 when F = C). By
the Hardy–Littlewood–Pólya characterization of majorization on ∆m , t′ ≺ t if and only if t′ is
obtained from t by a finite sequence of permutations and 2-coordinate Robin-Hood transfers.
Since w(EtF ) is manifestly permutation-invariant, it suffices to verify monotonicity under a single
non-trivial transfer on coordinates (1, 2): given t1 > t2 ≥ 0 and 0 < δ ≤ 12 (t1 −t2 ), set t′1 := t1 −δ,
t′2 := t2 + δ, and t′b := tb (b ≥ 3).
P
3
Set R := m
b=3 tb Xb ≥ 0, and define for each realization (R, X1 , X2 ) ∈ R≥0 :
A := R+t1 X1 +t2 X2 ,

A′ := R+t′1 X1 +t′2 X2 ,

B := R+t2 X1 +t1 X2 ,

B ′ := R+t′2 X1 +t′1 X2 .

Because t′1 +t′2 = t1 +t2 (Lean Theorem 17), we have A′ +B ′ = 2R+(t1 +t2 )(X1 +X2 ) = A+B, so
the R-linear cross terms cancel identically in A′ B ′ − AB, leaving the exact algebraic factorization
9


(C07, Lean Theorem 18)
A′ B ′ − AB = (t′1 X1 + t′2 X2 )(t′2 X1 + t′1 X2 ) − (t1 X1 + t2 X2 )(t2 X1 + t1 X2 )
= δ(t1 − t2 − δ)(X1 − X2 )2 ≥ 0,

(19)

strictly
positive whenever
√
√
√
√ X1 ̸= X2 (which holds almost surely). Squaring the nonnegative sums
A′ + B ′ and A + B yields
√
√ 2
√
√
√ 2
√

A′ + B ′ − A + B = 2 A′ B ′ − AB ≥ 0 a.s., strictly > 0 a.s.!
√
√
√
√
By exchangeability of (X1 , X2 ), 2w(EtF′ ) = E[ A′ + B ′ ] > E[ A + B] = 2w(EtF ), establishing
strict Schur-concavity on ∆m ! (Qualitative Schur-concavity also follows immediately from the
√
concavity of x 7→ x, permutation symmetry, and Birkhoff–von Neumann majorization; the
explicit algebraic factorization (19) yields a constructive, zero-calculus proof of strictness that
directly formalizes in Lean 4.)
1
1
Every t ∈ ∆m satisfies ( m
) ≺ t ≺ (1, 0, . . . , 0), giving (9). At a vertex e1 , w(EeR1 ) =
,..., m
E[|g1 |] =

p

2/π and w(EeC1 ) = E[|g̃1 |] = √12 E[χ2 ] =

√

π
2

(C01). At the uniform center t =

i.i.d.
1
1 PM
2
2
b=1 m |gb | = M
j=1 Zj where Zj ∼ N (0, 1), so
√
2 Γ((M +1)/2)
w(E F1 I ) = √1M E[χM ] = √
= cm,F (and identically cm,C = c2m,R since M = 2m,
M Γ(M/2)
m m

1
1
(m
), writing M := dF m, we have
,..., m

Pm

Lean Theorem 22, C08).
2 Γ((M +1)/2)2
(b) Elementary 2-identity Gautschi sandwich. Let aM := c2M,R = M
for
Γ(M/2)2
every integer M ≥ 1. Using Γ(x + 1) = x Γ(x) gives the exact step-2 recurrence
aM +2
M
=
aM
M +2
By strict Cauchy–Schwarz on Γ(x) =


M +1
M

2

=

(M + 1)2
> 1.
M (M + 2)

R ∞ x−1 −s
e ds,
0 s

M +1 2
M
M +2
M
M 2
Γ
<Γ
Γ
=
Γ
,
2
2
2
2
2


 


M +2 2
M +1
M +3
M +1
M +1 2
Γ
<Γ
Γ
=
Γ
,
2
2
2
2
2


 


yielding MM+1 < aM < 1 and hence limM →∞ aM = 1.
−1
2M
2M
2M −1
< aM < 2M
To prove 2M
2M
+1 for every M ≥ 1, set uM := 2M +1 and ℓM :=
2M .
Comparing step-2 ratios reduces to two 1-line polynomial identities:
aM
aM +2
>
,
uM +2
uM
aM +2
aM
(M + 1)2 (2M − 1) − M 2 (2M + 3) = −1 < 0 =⇒
<
.
ℓM +2
ℓM

(M + 1)2 (2M + 5) − (M + 2)2 (2M + 1) = +1 > 0 =⇒

a

a

+2j
M +2j
M
Since limj→∞ uM
= limj→∞ ℓM
= 1, strict monotonicity forces uaM
< 1 < aℓM
for every
M +2j
+2j
M
M ≥ 1, proving (11) (C08, Lean Theorem 21). Finally, the exact cancellation identity aM aM +1 =
Γ((M +2)/2)2
4
4M 2
= MM+1 combined with a2M < (2M
< MM+1 (since 4M (M + 1) = (2M +
M (M +1) Γ(M/2)2
+1)2

M
1)2 − 1) yields aM < (M +1)a
= aM +1 , establishing strict step-1 monotonicity!
M

6

Proof of Theorem 4: Ellipsoid Metric Entropy Pinning and
Finite-n Law

Proof of Theorem 4. (a) Universal trace-1 ellipsoid metric entropy pinning. Upper bound:
For every ∆ > 0, every m ≥ 1, and every T ∈ ∆m simultaneously, any ∆-separated subset of ETF
10


Figure 3: Trace-1 Hilbert ellipsoid metric entropy and Gen-4 dual corridors (Theorems 2
and 4). (a) Real ellipsoid ℓ2 -metric-entropy landscape vs. spherical-code correlation u = cos θ:
CSW lower bound (peak 0.2068), Kabatiansky–Levenshtein equal-axis benchmark (peak 0.325,
R ≤ 1.0 (5.29× below the prior
Open Problem 1), and our unconditional all-ellipsoid ceiling Eell
Minkowski ceiling 5.288). (b) Complete Gen-4 two-sided complex [LC (k), k] and real [LR (k), k/2]
corridors, pinning classical k = 1 in [0.207, 1.0] (C) and [0.103, 0.5] (R).
of cardinality N = M (ETF , ∆) ≥ 2 satisfies (4) with B = 1:
∆2
M 2 ≤ c2m,F < 1,
2dF N
with zero dependence on m or T . In particular, for each fixed ∆j > 0, M (ETF , ∆j ) is a
uniformly bounded positive integer across all m ≥ 1 and T ∈ ∆m , so its supremum Nj :=
R =
supm≥1,T ∈∆m M (ETF , ∆j ) is attained by some pair (mj , Tj ). Moreover, taking m = 1 (E(1)
[−1, 1]) already gives Nj ≥ ⌊2/∆j ⌋ → ∞ unconditionally as ∆j ↓ 0. Hence Theorem 1(b) gives
2 ≥ (2 ln N )(1 − o(1)) uniformly in (m , T ) along every ∆ ↓ 0, so
MN
j
j
j
j
j
F
Eell
= lim sup
∆↓0

sup

∆2 ln M ETF , ∆ ≤ dF .


m≥1, T ∈∆m

R ≤ 1 and E C ≤ 2.
Consequently, Eell
ell
Lower bound: Fix any correlation parameter u = cos θ ∈ (0, 1). For each sufficiently small
√
m
1
∆ > 0, choose m = m(∆) := ⌊2(1−u)/∆2 ⌋ ≥ 2 and set Tm := m
Im ∈ ∆m , so ETFm = B2F (1/ m)
√
is the Euclidean ball of radius 1/ m in Fm ∼
= RdF m . By the Chabauty–Shannon–Wyner greedy
spherical-cap lower bound on S dF m−1 (normalized cap area of angular radius θ is ≤ 12 (sin θ)dF m−1 ),
N
dF m−1 with pairwise real inner products ⟨x , x ⟩ ≤ u
there exists a spherical
i j R
p code {xi }i=1 ⊂ S
√
(hence ∥xi −xj ∥2 ≥ 2(1 − u)) of cardinality N ≥ (1−u2 )−(dF m−1)/2 . Scaling yi := xi / m ∈ ETFm
p
gives pairwise Euclidean separation ∥yi − yj ∥2 ≥ 2(1 − u)/m ≥ ∆ (Lean Theorem 19, C10), so

∆2 ln M ETFm(∆) , ∆ ≥ ∆2 ·


dF m(∆) − 1
1
1
∆↓0
ln
−−→ dF (1 − u) ln
.
2
2
1−u
1 − u2

F ≥ EF
F
Maximizing over u ∈ (0, 1) yields Eell
sphere,CSW = 2L (1), establishing (13) (certified at
u = 3803
5000 in C10, Lean Theorem 20)!
For (14), observe that in the proof of Theorem 2 at k = 1 (τ = 0, B0 = 1, D0 = 1),
P
′
since Tr(T ) = m
b=1 tb < 1, the renormalized diagonal matrix T := T / Tr(T ) ∈ ∆m satisfies
F
F
ET ⊂ ET ′ . Hence every non-antidistinguishable ensemble satisfies N ≤ M (ETF′ , ∆ε ), giving
F (1 + o(1)), while spherical-code lifting [6, 8] achieves
(ln n)ε = ( 12 ∆2ε ln N )(1 + o(1)) ≤ 12 Eell
1 F
F
2 Esphere,CSW = L (1).

11


(b) Explicit finite-n Sudakov–Fernique bound and second-order rate. Inequality (15)
and the implication N ≥ 2 =⇒ m ≥ 1 follow immediately from (18) and Theorem 3(a) (w(ETF ) ≤
w(ETF/ Tr(T ) ) ≤ cm,F < 1, C12). To extract the sharp second-order rates (16), evaluate (15) on
near-extremal non-k-antidistinguishable ensembles realizing εn := (1 − cFopt (n, k))(1 − 1/n) =
√
√
3/2
Θk (1/ ln n) with the refined head-covering radius η := εn . Then ∆εn ,η = 2εn (1 − 2εn ) while
√
F (η) ≤ d D ln(1 + 2(1 + B )/ε3/2 ) = O(D ln(k/(1 − τ )) + D ln ln n), so (1 − 2ε )2 =
ln Nhead
n
τ
τ
τ
n
F τ
1 − Ok (1/ ln n) is strictly subordinate to the O( lnlnlnnn ) Gordon–Komatsu–Mills error in (6):
2 ≥ 2(ln N )(1 −
• At k = 1 (τ = 0, D0 = 1, B0 = 1): ln N = (ln n)(1 − O( lnlnlnnn )) and MN
O( lnlnlnNN )) directly yield the first bound in (16).
√
p
3/2
• At k ≥ 2 (τ = k ln ln n/ ln n): Dτ ln(1 + 2(1 + Bτ )/εn ) = Ok ( ln n · ln ln n) balances
1
τ2
1−τ = 1 + τ + 1−τ (Lean Theorems 25–26), yielding the second bound in (16).

Remark 5 (Order of Limits in Definition (12)). We emphasize that in (12), the supremum over
F := lim sup
2
F
(m, T ) is taken inside lim sup∆↓0 , i.e., Eell
∆↓0 supm≥1,T ∈∆m ∆ ln M (ET , ∆) (for fixed
m, ∆2 ln M (ETF , ∆) = Om (∆2 ln(1/∆)) → 0). Both the upper bound (13) and the structural
bridge (14) hold for this exact joint supremum!

7

Independent Verification Artifacts and Open Problems

Complementing the self-contained analytic proofs in Sections 3–6 (and the external confinement
reduction of [9]), the algebraic, rational, and numerical skeleton of this manuscript is archived publicly under the MIT license at github.com/lluiseriksson/quantum-k-sudakov-fernique-exact-constant
(record ARR-2026-3Y8RH51ZK28F1AZE) across three independent verification layers:
1. Constructive Lean 4.36.0 Formalization: File lean/QuantumKSudakovExactConstant.lean
provides 30 standalone zero-import theorems compiled under lean -DwarningAsError=true with
0 sorry and 0 Classical.choice (audited via #print axioms), covering the Komatsu–Mills
numerator identity (Thm 1), Sudakov–Fernique arbitrary-list interpolation nonnegativity
(Thms 2–4), unified real/complex constant clearing (Thms 5–6), 4-generation gains and
corridor ratios (Thms 9–16), Robin-Hood Schur-concavity algebraic factorization (Thms 17–
18), trace-1 ellipsoid metric entropy pinning (Thms 19–20), and finite-n balancing (Thms 25–
30).
2. AST-Pure Zero-Float Exact-Q Verifier (verify_k_sudakov_exact_constant.py): 16
rational certificates (C01–C16, SHA-256 anchored in MANIFEST.json) audited by an internal
AST walker (C16) proving zero floating-point literals, zero float() calls, and zero floatbacked libraries, including exact Machin π, Komatsu–Mills tails, explicit MN ratios up
to N = 1060 , Gautschi sandwiches across m = 1 . . . 40, self-contained re-certification of
LF (k) and all Gen-4 corridor ratios, and exact Pythagorean rational evaluation of the
Kabatiansky–Levenshtein benchmark (C11).
3. Adversarial Numerical & Monte Carlo Suite (tests/test_adversarial.py): Independent numerical quadrature of MN , Monte Carlo verification of Schur-concavity and
Sudakov–Fernique on skewed trace-1 ellipsoids over both R and C, and softmax Hessian
positivity tests.
We conclude with three concrete open problems suggested directly by Theorems 2–4:

12


Open Problem 1 (Uniform-Sphere Maximality Conjecture for Trace-1 Ellipsoid Metric Entropy
and Kabatiansky–Levenshtein). Theorem 3 proves that the Gaussian width t 7→ w(ETF ) is Schur1
Im . For the joint
concave on ∆m , attaining its exact maximum on the uniform sphere T = m
F
F
2
dimension-free metric entropy Eell = lim sup∆↓0 supm≥1,T ∈∆m ∆ ln M (ET , ∆) (note that at fixed
∆ > 0 and m > 4/∆2 , the equal-axis sphere has diameter < ∆ and entropy 0, so optimization
F attained along the equal-axis spherical family T = 1 I ?
must run jointly over m ≥ 1), is Eell
m
m m
As certified in C11 (Fig. 3(a)), on the equal-axis sphere the Kabatiansky–Levenshtein linearprogramming bound [13] yields maxθ∈(0,π/2) 2(1 − cos θ)RKL (θ) ∈ (0.324, 0.326) < 0.33; an
R ≤ 0.326 and C C (1) ≤ 0.326 (within 1.58×
affirmative answer would immediately collapse Eell
anti
C
of L (1) = 0.2068)!
Open Problem 2 (Closing the Linear Factor-k Gap at Large k). Theorem 2 pins the large-k
F (k)/LF (k) = (1 + o (1)) k, because U C (k) = k grows linearly in k while the
corridor ratio to USF
k
SF
random sphere-lifting lower bound LC (k) → 1 saturates at 1. Does the true asymptotic constant
C (k) remain O(1) as k → ∞, or does there exist a non-spherical correlated construction
Canti
C (k) = ∞?
achieving limk→∞ Canti
Open Problem 3 (Direct Complex Phase-Invariant Projective Comparison). In Theorem 2,
fixing the head components gi inside a single η-ball breaks the global U √
(1) phase symmetry of the
√
n
d
original quantum states {|ψi ⟩}i=1 ⊂ C (for instance, |ψ1,2 ⟩ = (e1 ±e2 )/ 2 share g1 = g2 = e1 / 2
while y1 = −y2 , so the residual vectors
yi lose projective separation even though the full states
√
satisfy minθ ∥|ψ1 ⟩ − eiθ |ψ2 ⟩∥2 = 2). Can a direct complex projective comparison on the full
states |ψi ⟩ (or on the joint (gi , yi ) decomposition modulo U (1), e.g., via circularly symmetric
√
processes |⟨|ψi ⟩, g̃⟩|) exploit the full projective separation minθ∈[0,2π) ∥|ψi ⟩ − eiθ |ψj ⟩∥2 ≥ 2ε to
sharpen the complex constant below 1 and break the factor-2 symmetry between C and R?

References
[1] M. F. Pusey, J. Barrett, and T. Rudolph, On the reality of the quantum state, Nature
Physics 8 (2012), 475–478.
[2] C. M. Caves, C. A. Fuchs, and R. Schack, Conditions for compatibility of quantum-state
assignments, Phys. Rev. A 66 (2002), 062111.
[3] N. Johnston, V. Russo, and J. Sikora, Tight bounds for antidistinguishability and circulant
symmetry breaking, Quantum 9 (2025), 1622.
[4] V. N. Sudakov, Gaussian random processes and measures of solid angles in Hilbert space,
Soviet Math. Dokl. 12 (1971), 412–415.
[5] X. Fernique, Régularité des trajectoires des fonctions aléatoires gaussiennes, Lecture Notes
in Math. 480, Springer (1975), 1–96.
[6] L. Eriksson, Exact two-sided Θ(1/ ln n) asymptotic law and unconditional convergence limn→∞ copt (n) = 1 for quantum state antidistinguishability, AIRR
ARR-2026-417E7GZQZC82YSPM (2026).
[7] L. Eriksson, Unconditional subcritical convergence limn→∞ copt (n, k) = 1, exact twosided Θk (1/ ln n) asymptotic law, and fixed-dimension separation for quantum kantidistinguishability, AIRR ARR-2026-6CE92TMN2691MV84 (2026).
[8] L. Eriksson, Polynomial subcritical confinement, sharp linear k-secant pivot geometry,
probabilistic k-sum sphere lifting, and exact two-sided real-vs.-complex asymptotics for
quantum k-antidistinguishability, AIRR ARR-2026-6VVM0R0WY28ZTAYF (2026).
13


[9] L. Eriksson, Linear subcritical law lim sup(ln n)(1 − cC
opt (n, k)) ≤ κ∗ k, exact Cauchy–Binet–
Sion spectral tail confinement, tight non-pivot Kolmogorov widths, two-sided real-vs.-complex
factor-2 duality, and universal Ky Fan tail decay for quantum k-antidistinguishability, AIRR
ARR-2026-23Y3YEVF708E2BQA (2026).
[10] J. P. Mills, Table of the ratio: area to bounding ordinate, for any portion of normal curve,
Biometrika 18 (1926), 395–400.
[11] R. D. Gordon, Values of Mills’ ratio of area to bounding ordinate and of the normal
probability integral for large values of the argument, Ann. Math. Statist. 12 (1941), 364–366.
[12] Y. Komatsu, Elementary inequalities for Mills’ ratio, Rep. Stat. Appl. Res. JUSE 4 (1955),
69–70.
[13] G. A. Kabatiansky and V. I. Levenshtein, On bounds for packings on a sphere and in space,
Probl. Inf. Transm. 14 (1978), 1–17.

14
