# Explicit Two-Sided Constants, Exact Multi-Bubble Axis Reduction, and All-Dimension Stability Bounds for the Bianchi-Egnell Inequality and Its Gaussian Log-Sobolev Limit

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3M4RTA1X5W8MQVZ7/](https://airr.science/papers/ARR-2026-3M4RTA1X5W8MQVZ7/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3M4RTA1X5W8MQVZ7/ARR-2026-3M4RTA1X5W8MQVZ7-v1.pdf](https://airr.science/papers/ARR-2026-3M4RTA1X5W8MQVZ7/ARR-2026-3M4RTA1X5W8MQVZ7-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3M4RTA1X5W8MQVZ7` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluís Eriksson
- **Subjects:** Partial Differential Equations, Functional Analysis, Calculus of Variations, Mathematical Physics
- **Keywords:** bianchi-egnell-inequality, sobolev-stability, gaussian-log-sobolev-inequality, aubin-talenti-bubbles, competing-symmetries, hypergeometric-functions, interval-arithmetic, lean4-formalization
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263m4rta1x5w8mqvz7.v1](https://n2t.net/ark:/77985/a1arr20263m4rta1x5w8mqvz7.v1)

## How to Cite

> Lluís Eriksson (2026). Explicit Two-Sided Constants, Exact Multi-Bubble Axis Reduction, and All-Dimension Stability Bounds for the Bianchi-Egnell Inequality and Its Gaussian Log-Sobolev Limit. AIRR.SCIENCE, ARR-2026-3M4RTA1X5W8MQVZ7 (v1). https://airr.science/papers/ARR-2026-3M4RTA1X5W8MQVZ7/

```bibtex
@article{arr_2026_3m4rta1x5w8mqvz7,
  author  = {Lluís Eriksson},
  title   = {{Explicit Two-Sided Constants, Exact Multi-Bubble Axis Reduction, and All-Dimension Stability Bounds for the Bianchi-Egnell Inequality and Its Gaussian Log-Sobolev Limit}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3M4RTA1X5W8MQVZ7 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3M4RTA1X5W8MQVZ7/},
}
```

## Abstract

We establish explicit two-sided bounds for the best constant c_BE(d) in the Bianchi-Egnell quantitative stability inequality for the critical Sobolev inequality on R^d across all dimensions d >= 3, together with explicit two-sided bounds for its d -> infinity Gaussian logarithmic Sobolev limit. On the lower-bound side, we pair a conformally invariant Pythagorean-correlation globalization based on the exact distance identity d(u) = Q_d(u) - Phi(u)^2 along the continuous competing symmetries flow of Dolbeault-Esteban-Figalli-Frank-Loss (DEFFL) with a new six-line harmonic-mean sign-changing reduction c_BE(d) >= (1/c_BE^+(d) + 1/(2 - 2^{1-2/d}))^{-1} for all d >= 3, incurring only 1.8%-5.3% loss in low dimensions and O(1/d) relative loss as d -> infinity. Combining this framework with exact polynomial-Holder expansions (d=3,4,6) and a subadditive binomial identity (d >= 6) yields explicit low-dimension lower bounds c_BE(3) >= 0.013629, c_BE(4) >= 0.020445, c_BE(5) >= 0.021942, c_BE(6) >= 0.021844, c_BE(7) >= 0.008486, c_BE(8) >= 0.003138, c_BE(9) >= 0.001115, c_BE(10) >= 0.000382. Furthermore, via a two-piece Lipschitz truncation, uniform L^8 spherical projection control, two concavity tangents, and a one-variable concavity check on [0, 1/2], we obtain a completely self-contained, pen-and-paper (zero-box) universal lower bound c_BE(d) >= 10^{-5}/d for every integer d >= 3, yielding an explicit dimension-free Gross Gaussian log-Sobolev stability constant kappa_LSI >= 5e-6. On the upper-bound side, we prove two structural theorems on S^d: first, an exact term-by-term hypergeometric optimality threshold a_crit(d) = (d-2)(d+3)/(2(d+4)) showing that u_{d,a_crit}(omega) = 1 + a_crit(d) phi_2(omega. e_0) > 1/2 has exact global nearest Aubin-Talenti bubble h_0 = 1 for every d >= 3 (giving purely rational upper bounds c_BE(3) <= 12949/25000, c_BE(4) <= 21869/50000, c_BE(6) <= 16679/50000); second, a collinear axis-reduction theorem for positive combinations of collinear Aubin-Talenti bubbles, certifying multi-bubble upper bounds 13.6%-25.7% below min(4/(d+4), 2 - 2^{1-2/d}) across d in {3,...,100} (including c_BE(3) <= 0.49357, c_BE(4) <= 0.40642, c_BE(6) <= 0.30145, c_BE(7) <= 0.26698) and proving limsup_{d->infinity} d c_BE(d) <= 2.29670 < 4 ln 2 (-17.2%), equivalently kappa_LSI <= 1.14835 < 2 ln 2. Every universal algebraic/inductive identity and exact integer certificate (23 theorems) is formalized in standalone Init-only Lean 4.36.0 (zero sorryAx, zero Classical.choice), and all transcendental and integral enclosures are verified by an AST-audited zero-float Fraction/mpmath.iv suite.

## Full Text

Explicit Two-Sided Constants, Exact Multi-Bubble
Axis Reduction, and All-Dimension Stability Bounds
for the Bianchi–Egnell Inequality and Its Gaussian
Log-Sobolev Limit
Lluís Eriksson
December 2026

Abstract
We establish explicit two-sided bounds for the best constant cBE (d) in the Bianchi–Egnell
quantitative stability inequality for the critical Sobolev inequality on Rd across all dimensions
d ≥ 3, together with explicit two-sided bounds for its d → ∞ Gaussian logarithmic Sobolev
limit. On the lower-bound side, we pair a conformally invariant Pythagorean–correlation
globalization based on the exact distance identity d(u) = Qd (u) − Φ(u)2 along the continuous
competing symmetries flow of Dolbeault–Esteban–Figalli–Frank–Loss (DEFFL) with a new
six-line harmonic-mean sign-changing reduction
cBE (d) ≥


1
1
+
1−2/d
2
−
2
c+
(d)
BE

−1

(∀ d ≥ 3),

which incurs only 1.8%–5.3% loss in low dimensions and O(1/d) relative loss as d → ∞.
Combining this framework with exact polynomial–Hölder expansions (d = 3, 4, 6) and a
subadditive binomial identity (d ≥ 6) yields explicit low-dimension lower bounds cBE (3) ≥
0.013629, cBE (4) ≥ 0.020445, cBE (5) ≥ 0.021942, cBE (6) ≥ 0.021844. Furthermore, via a twopiece Lipschitz truncation, uniform L8 spherical projection control, two concavity tangents, and
a one-variable concavity check on [0, 1/2], we obtain a completely self-contained, pen-and-paper
(zero-box) universal lower bound with optimal O(1/d) scaling:
cBE (d) ≥

1
10−5
=
d
100000 d

for every integer d ≥ 3,

yielding an explicit dimension-free Gross Gaussian log-Sobolev stability constant κLSI ≥ 5×10−6 .
On the upper-bound side, we prove two structural theorems on Sd : first, an exact termby-term hypergeometric optimality threshold acrit (d) = (d − 2)(d + 3)/(2(d + 4)) showing
that ud,acrit (d) (ω) = 1 + acrit (d)ϕ2 (ω · e0 ) > 1/2 has exact global nearest Aubin–Talenti
bubble h0 ≡ 1 for every d ≥ 3 (giving purely rational upper bounds cBE (3) ≤ 12949/25000,
cBE (4) ≤ 21869/50000, cBE (6) ≤ 16679/50000); second, a collinear axis-reduction theorem for
positive combinations of collinear Aubin–Talenti bubbles, which yields certified multi-bubble
upper bounds 13.6%–25.7% below min(4/(d + 4), 2 − 21−2/d ) across d ∈ {3, . . . , 100} (including
cBE (3) ≤ 0.49357, cBE (4) ≤ 0.40642, cBE (6) ≤ 0.30145, cBE (7) ≤ 0.26698) and proves the
Gaussian limit upper bound
lim sup d cBE (d) ≤ 2.29670 < 4 ln 2 ≈ 2.77259

(−17.2%),

d→∞

equivalently κLSI ≤ 1.14835 < 2 ln 2. Every universal algebraic/inductive identity and exact
integer certificate (23 theorems) is formalized in standalone Init-only Lean 4.36.0 (zero
sorryAx, zero Classical.choice), and all transcendental and integral enclosures are verified
by an AST-audited zero-float Fraction/mpmath.iv suite.

1


1

Introduction and Main Results

For d ≥ 3 and critical exponent p := 2∗ = 2d/(d − 2) ∈ (2, 6], the sharp Sobolev inequality [1, 13]
asserts that for every f ∈ Ḣ 1 (Rd ),
(1)

∥∇f ∥2L2 (Rd ) ≥ Sd ∥f ∥2Lp (Rd ) ,

with equality if and only if f belongs to the (d + 2)-dimensional manifold MRd of Aubin–Talenti
extremals g(x) = c (a + |x − x0 |2 )−(d−2)/2 (c ∈ R, a > 0, x0 ∈ Rd ). Answering a question of Brezis
and Lieb [4], Bianchi and Egnell [3] proved the existence of a strictly positive constant cBE (d) > 0
such that
∥∇f ∥2L2 (Rd ) − Sd ∥f ∥2Lp (Rd ) ≥ cBE (d) inf ∥∇(f − g)∥2L2 (Rd ) .
(2)
g∈MRd

We denote by cBE (d) the largest such constant over all f ∈ Ḣ 1 (Rd ) \ MRd , and by c+
BE (d) the
corresponding best constant restricted to nonnegative functions f ≥ 0.
Two classical barriers bound cBE (d) from above: local second-variation spectral analysis around
4
an Aubin–Talenti bubble gives cBE (d) ≤ d+4
[3], while two widely separated bubbles of equal mass
4
4
1−2/d
give cBE (d) ≤ κd := 2 − 2
[11]. Notice that d+4
< κd for d ∈ {3, 4, 5, 6}, whereas κd < d+4
4
for all d ≥ 7, with large-dimension asymptotics d · d+4 → 4 and d κd → 4 ln 2 ≈ 2.77259.
Recent breakthroughs transformed the qualitative theory of cBE (d) on both sides:
• Constructive lower bounds: Because Bianchi and Egnell’s proof relied on concentrationcompactness by contradiction, it yielded neither an explicit value nor dimensional scaling.
In a landmark paper, Dolbeault, Esteban, Figalli, Frank, and Loss [8] combined Brock’s
continuous Steiner symmetrization [5] with Carlen–Loss competing symmetries [6] and a
local truncation analysis to prove the first constructive lower bound with optimal dimensional
scaling, cBE (d) ≥ β/d for all d ≥ 3, together with a dimension-free stability inequality for
Gross’s Gaussian log-Sobolev inequality [9] as d → ∞. However, their proof tracks symbolic
parameters across multiple stages without evaluating a numerical value for β or optimizing
low-dimension constants.
• Qualitative upper
bounds and minimizers: König [10, 11] proved that cBE (d) <

4
min d+4
, 2 − 21−2/d strictly for every d ≥ 3, establishing existence of a global minimizer for
the Bianchi–Egnell quotient, via perturbative expansions around bubbles without producing
explicit quantitative upper bounds away from the threshold.
The goal of this paper is to close both quantitative gaps simultaneously with self-contained
analytic arguments and rigorous zero-float and formal machine certification.

1.1

Conformal Sphere Formulation

Via stereographic projection from
Rd to the unit sphere Sd ⊂ Rd+1 equipped with normalized
R
surface probability measure dω ( Sd dω = 1), inequality (2) is identically equivalent [12, 2] to the
conformal Sobolev stability inequality on Sd :
Qd (u) − ∥u∥2Lp (Sd ) ≥ cBE (d) d(u),

(3)

where the conformal Dirichlet form and associated elliptic operator are
4
∆ d + 1.
d(d − 2) S
Sd
Sd
(4)
The manifold of extremals is M = {c hb : c ∈ R, b ∈ B d+1 }, where the unit-normalized Aubin–
Talenti bubbles are
Qd (u) :=

4
d(d − 2)

Z

hb (ω) :=

|∇Sd u|2 dω +

1 − |b|2
1−b·ω

p

Z

u2 dω = ⟨u, Ld u⟩L2 (Sd ) ,

Ld := −

! d−2
2

,

b ∈ B d+1 := {y ∈ Rd+1 : |y| < 1},
2

(5)


which satisfy
∥hb ∥p = 1, Qd (hb ) = 1, and the Euler–Lagrange equation Ld hb = hp−1
. Writing
b
R
1
d
⟨u, v⟩Qd := Sd u(Ld v) dω, the squared conformal distance from u ∈ H (S ) to M is
d(u) :=

inf

c∈R, b∈B d+1

Qd (u − c hb ) = Qd (u) − sup ⟨u, hb ⟩2Qd
b∈B d+1

Z

= Qd (u) − sup

b∈B d+1

Sd

u(ω) hb (ω)p−1 dω

2

.

(6)

For any nonzero u ∈ H 1 (Sd ), we denote the normalized Aubin–Talenti correlation and Bianchi–
Egnell quotient by
1
sup
Φ(u) :=
∥u∥p b∈B d+1

Z
Sd

u hp−1
dω ∈ [0, 1],
b

QBE (u) :=

Qd (u) − ∥u∥2p
.
d(u)

(7)

On the space Hℓ (Sd ) of degree-ℓ spherical harmonics (ℓ ≥ 0), Ld acts as scalar multiplication by
4ℓ(ℓ + d − 1)
,
d(d − 2)

(d + 2)(d + 4)
.
d(d − 2)
(8)
4
d
⊥
Thus 1 − µ1 (d)/µ2 (d) = d+4 , which is the exact local spectral gap on H≥2 (S ) := (H0 ⊕ H1 ) .
µℓ (d) = 1 +

1.2

so µ0 (d) = 1,

µ1 (d) =

d+2
= p − 1,
d−2

µ2 (d) =

Summary of Main Theorems

Theorem 1.1 (Pythagorean–Correlation Globalization and Harmonic-Mean Sign-Changing Reduction). Let d ≥ 3 and κd := 2 − 21−2/d .
(a) Pythagorean–correlation globalization. Suppose Fd : [0, τ∗ ] → [1, ∞) is a strictly increasing
function (with Fd (0) = 1) such that every aligned nonnegative perturbation v = 1 + w ≥ 0
with w ∈ H≥2 (Sd ) and Qd (w) ≤ τ∗ satisfies ∥1 + w∥2p ≤ Fd (Qd (w)). Then
c+
BE (d)

1 + τ − Fd (τ )
Fd (τ∗ )
≥ min inf
, 1−
.
0<τ ≤τ∗
τ
1 + τ∗


(9)

(b) Harmonic-mean sign-changing reduction. For every d ≥ 3,
cBE (d) ≥

1
1
+
+
cBE (d) κd

!−1

=

c+
BE (d) κd
.
+
cBE (d) + κd

(10)

Theorem 1.1 eliminates two classical sources of constant degradation in [8]: the exterior
stopping-time bound 1 − Fd (τ∗ )/(1 + τ∗ ) avoids squaring the local threshold (ε20 -loss), and (10)
replaces the factor-of-2 or factor-of-4 sign-changing loss with a harmonic mean against the twobubble constant κd (only 1.84% loss at d = 3, 3.49% at d = 4, and O(1/d) relative loss as
d → ∞).
Theorem 1.2 (Explicit Low-Dimension and Universal All-Dimension O(1/d) Lower Bounds).
(a) Low dimensions (d ∈ {3, . . . , 10, 12}). The sharp constants cBE (d) satisfy the certified explicit
lower bounds listed in Table 1; in particular,
cBE (3) ≥ 0.013629 > 1/74,

cBE (4) ≥ 0.020445 > 1/49,

cBE (5) ≥ 0.021942 > 1/46,

cBE (6) ≥ 0.021844 > 1/46,

cBE (7) ≥ 0.008486 > 1/118,

cBE (8) ≥ 0.003138 > 1/319.

(b) Universal optimal-O(1/d) bound for all d ≥ 3. For every integer d ≥ 3,
cBE (d) ≥

10−5
1
=
.
d
100000 d
3

(11)


(c) Dimension-free Gaussian log-Sobolev stability. For every N ≥ 1 and every g ∈ H 1 (RN , γN )
2
with standard Gaussian measure dγN (x) = (2π)−N/2 e−|x| /2 dx,
2

Z

|∇g| dγN − EntγN (g ) ≥ κLSI
2

RN

inf

2

a∈R, b∈RN

Z

2

RN

g(x) − a eb·x dγN ,

κLSI ≥ 5 × 10−6 .
(12)

Theorem 1.3 (Exact K = 2 Aubin–Talenti Optimality Threshold and Closed-Form Rational
2 −1
Upper Bounds). For every d ≥ 3, let ϕ2 (t) := (d+1)t
be the normalized degree-2 zonal Gegenbauer
d
d
polynomial on S and set
(d − 2)(d + 3)
.
(13)
acrit (d) :=
2(d + 4)
Then for every a ∈ [0, acrit (d)], the strictly positive perturbation ud,a (ω) := 1 + a ϕ2 (ω · e0 ) > 12 has
exact global nearest Aubin–Talenti bubble h0 ≡ 1 over all b ∈ B d+1 :
sup |⟨ud,a , hb ⟩Qd | = 1,

b∈B d+1

d(ud,a ) = Qd (ud,a ) − 1 =

2(d + 2)(d + 4) 2
a .
d2 (d − 2)(d + 3)

(14)

In particular, evaluating at a = acrit (d) yields purely rational closed-form polynomial upper bounds
in d ∈ {3, 4, 6} (certified in exact integer arithmetic with zero roots):
cBE (3) ≤ c+
BE (3) ≤ 12949/25000 = 0.51796 < 4/7,
cBE (4) ≤ c+
BE (4) ≤ 21869/50000 = 0.43738 < 1/2,
cBE (6) ≤ c+
BE (6) ≤ 16679/50000 = 0.33358 < 2/5.
Theorem 1.4 (Collinear Axis-Reduction and Explicit Multi-Bubble Upper Bounds Across d ≥ 3
and d → ∞).
(a) Collinear axis-reduction. Let u(ω) = m
j=1 cj hrj e0 (ω) with cj > 0 and rj ∈ (−1, 1). Then
the global supremum supb∈B d+1 ⟨u, hb ⟩Qd is attained strictly on the axis b = se0 for some
s ∈ [minj rj , maxj rj ].
P

(b) Finite-dimensional multi-bubble bounds. Evaluating the symmetric two- and three-bubble
family ur,α := hre0 + α h0 + h−re0 (α ≥ 0) certifies the upper bounds in Table 1, beating
4
min d+4
, κd by 13.6% to 25.7% across d ∈ {3, 4, 5, 6, 7, 8, 10, 20, 50, 100}; in particular,
cBE (3) ≤ 0.49357 (−13.6%),

cBE (4) ≤ 0.40642 (−18.7%),

cBE (5) ≤ 0.34603 (−22.1%),

cBE (6) ≤ 0.30145 (−24.6%),

cBE (7) ≤ 0.26698 (−25.7%),

cBE (100) ≤ 0.02279 (−17.3%).

(c) Sharp Gaussian log-Sobolev limit upper bound. Evaluating g(z) = cosh(cz) + α at (c, α) =
71
53
( 121
100 , 100 ) (and the one-parameter witness g(z) = cosh( 50 z)) yields
lim sup d cBE (d) ≤ 2.29670 < 4 ln 2 ≈ 2.77259
d→∞

(−17.16%),

(15)

and hence the sharp constant κLSI in (12) satisfies κLSI ≤ 1.14835 < 2 ln 2 ≈ 1.38629 (with
one-parameter cosh( 53
50 z) already yielding d cBE ≤ 2.32084 and κLSI ≤ 1.16042).

4


Table 1: Certified two-sided bounds for cBE (d) across dimensions d ≥ 3 and the d → ∞ Gaussian
log-Sobolev limit (all numbers bit-exact against certificates_cycle11.json, verified with zerofloat Fraction/mpmath.iv).
c+
BE (d) LB

cBE (d) LB

3
0.013884
4
0.021184
5
0.022983
6
0.023065
7
0.008692
8
0.003169
9
0.001119
10
0.000383
12 4.07 × 10−5
20
10−5 /20
50
10−5 /50
100 10−5 /100

0.013629
0.020445
0.021942
0.021844
0.008486
0.003138
0.001115
0.000382
4.07 × 10−5
5.00 × 10−7
2.00 × 10−7
1.00 × 10−7

0.49357
0.40642
0.34603
0.30145
0.26698
0.23982
—
0.19897
—
0.10681
0.04477
0.02279

1.4807
1.6257
1.7301
1.8087
1.8688
1.9185
—
1.9897
—
2.1360
2.2380
2.2781

∞ (d · cBE ) 1.00 × 10−5 1.00 × 10−5

2.29670

2.2967

d

2

4
cBE (d) UB d · UB min d+4
, κd


Gap vs. lit.

Witness (r, α)

0.57143
0.50000
0.44444
0.40000
0.35933
0.31821
0.28551
0.25890
0.21820
0.13393
0.05469
0.02753

−13.63%
−18.72%
−22.14%
−24.64%
−25.70%
−24.64%
—
−23.15%
—
−20.26%
−18.16%
−17.27%

(23/25, 0)
(21/25, 0)
(39/50, 0)
(73/100, 0)
(71/100, 1/10)
(67/100, 1/10)
—
(31/50, 1/10)
—
(49/100, 3/10)
(33/100, 3/10)
(47/200, 3/10)

2.77259

−17.16%

71
121
z) + 100
cosh( 100

Pythagorean–Correlation Globalization and Sign-Changing Reduction

We begin by proving the regularity, attainment, and flow-continuity properties of the Aubin–Talenti
correlation functional Φ defined in (7).
Lemma 2.1 (Properties of the Aubin–Talenti Correlation Φ). Let d ≥ 3 and p = 2d/(d − 2). On
the unit sphere Sp := {u ∈ Lp (Sd ) : ∥u∥p = 1}:
(i) Conformal invariance and 1-Lipschitz continuity. Φ is invariant under the full conformal
Möbius group Conf(Sd ), takes values in [0, 1], and satisfies |Φ(u) − Φ(v)| ≤ ∥u − v∥p for all
u, v ∈ Sp .
(ii) Attainment and orthogonality. For every u ∈ Sp ∩ H 1 (Sd ) with u ≥ 0, the supremum in Φ(u)
is strictly attained at an interior point b∗ ∈ B d+1 . Pulling back by the Möbius map sending
b∗ 7→ 0 produces an aligned function v = Φ(u)(1 + w) ≥ 0 with ∥v∥p = 1, Qd (v) = Qd (u),
d(v) = d(u), Φ(v) = Φ(u) > 0, and w ∈ H≥2 (Sd ).
Proof. (i) Conformal invariance follows from the covariance of ⟨u, hb ⟩Qd = Sd u hp−1
dω under
b
p
2d
p−1 = 1, so Hölder’s inequality
′
Möbius pullbacks. With p′ = p−1
= d+2
, we have ∥hp−1
∥
=
∥h
∥
b p
p
b
yields
Z
R

|Φ(u) − Φ(v)| ≤

sup

b∈B d+1

Sd

(u − v) hbp−1 dω ≤ ∥u − v∥p .

(ii)
u ≥ 0 and ∥u∥p = 1, we have Φ(u) ≥ Sd u dω > 0. As |b| → 1− , hb (ω)p−1 =
√ Since
1−|b|2 (d+2)/2
→ 0 for every ω ̸= b/|b|, hence almost everywhere on Sd , while ∥hp−1
∥p′ = 1 stays
b
1−b·ω
′
p
d
bounded in the reflexive space L (S ). Every weakly convergent subsequence
therefore has weak
R
′
limit 0, so hbp−1 ⇀ 0 weakly in Lp (Sd ) as |b| → 1− , giving lim|b|→1− Sd u hp−1
dω = 0 < Φ(u).
b
R
p−1
d+1
Because b 7→ Sd u hb dω is continuous on B
by dominated convergence on compact subsets,
its supremum is attained at someR b∗ ∈ B d+1 . Pulling back b∗ 7→ 0 yields v ≥ R0 attaining its
maximum
at b = 0, where Φ(v) = Sd v dω > 0 and first-order stationarity ∇b |b=0 Sd v hp−1
dω =
b
d+2 R
d ).
v(ω)
ω
dω
=
0
implies
w
:=
v/Φ(v)
−
1
∈
H
(S
d
≥2
S
2
R

Proof of Theorem 1.1. Part (a). Let u ∈ H 1 (Sd ) be nonnegative with ∥u∥p = 1, and denote
E(u) := Qd (u) − 1 ≥ 0. By (6), d(u) = E(u) + 1 − Φ(u)2 . Set Φ∗ := Fd (τ∗ )−1/2 ∈ (0, 1),
d (τ )
d (τ∗ )
cin := inf 0<τ ≤τ∗ 1+τ −F
, and cext := 1 − F1+τ
.
τ
∗
5


Figure 1: Overview of certified two-sided Bianchi–Egnell stability bounds (d ≥ 3) and the Gaussian
log-Sobolev limit. (a) Log-log envelope comparing our certified lower bounds (Theorem 1.2) and
4
exact-K = 2 / multi-bubble upper bounds (Theorems 1.3–1.4) against d+4
and 2 − 21−2/d .
(b) Rescaled upper bounds d · cBE (d) converging smoothly below 4 ln 2 with a certified −17.16%
gap in the Gaussian LSI limit. (c) Exact K = 2 axis correlation γ0 (d, r) + acrit (d)γ2 (d, r) ≤ 1,
proving h0 ≡ 1 is the global nearest bubble. (d) Pythagorean–correlation exterior lower-bound
profiles 1 − Fd (τ )/(1 + τ ) in low dimensions.
Case 1: Φ(u) ≥ Φ∗ . By Lemma 2.1(ii), after Möbius alignment we write u = Φ(1 + w) with
2
2
w ∈ H≥2 (Sd ), ∥1 + w∥p = Φ−1 ≤ Φ−1
∗ , Qd (u) = Φ (1 + Qd (w)), and d(u) = Φ Qd (w). Hence
QBE (u) =

1 + Qd (w) − ∥1 + w∥2p
Φ2 (1 + Qd (w)) − 1
=
.
Φ2 Qd (w)
Qd (w)

d (τ )
If τ := Qd (w) ≤ τ∗ , then ∥1 + w∥2p ≤ Fd (τ ) gives QBE (u) ≥ 1+τ −F
≥ cin . If instead τ > τ∗ ,
τ
2
−2
−2
then ∥1 + w∥p = Φ ≤ Φ∗ = Fd (τ∗ ) gives

QBE (u) = 1 −

∥1 + w∥2p − 1
Fd (τ∗ ) − 1
1 + τ∗ − Fd (τ∗ )
≥ 1−
=
≥ cin .
τ
τ∗
τ∗

Case 2: Φ(u) < Φ∗ . Invoke the continuous competing symmetries flow (ut )t≥0 ⊂ H 1 (Sd ) of [8,
Theorem 3.1] (constructed by alternating Brock’s continuous Steiner symmetrization [5] with
Carlen–Loss conformal rotations [6]): u0 = u, ut ≥ 0, ∥ut ∥p = 1, t 7→ Qd (ut ) is non-increasing,
t 7→ ut is Lp -continuous across each Steiner segment, and limt→∞ ∥ut − 1∥p = 0. By Lemma 2.1(i),
Φ is conformally invariant (hence incurs zero jump at each Carlen–Loss rotation) and 1-Lipschitz
in Lp (Sd ), so t 7→ Φ(ut ) is continuous on [0, ∞) with Φ(u0 ) < Φ∗ < 1 = limt→∞ Φ(ut ). By the
Intermediate Value Theorem there exists t∗ > 0 with Φ(ut∗ ) = Φ∗ . Aligning ut∗ = Φ∗ (1 + w∗ )
6


2
via Lemma 2.1(ii), we have Fd (τ∗ ) = Φ−2
∗ = ∥1 + w∗ ∥p . Because Fd is strictly increasing on
[0, τ∗ ], we must have Qd (w∗ ) ≥ τ∗ (for if Qd (w∗ ) < τ∗ , then ∥1 + w∗ ∥2p ≤ Fd (Qd (w∗ )) < Fd (τ∗ ), a
contradiction). Therefore

E(u) ≥ E(ut∗ ) = Φ2∗ 1 + Qd (w∗ ) − 1 ≥


1 + τ∗
− 1 =: E∗ .
Fd (τ∗ )

E
Since d(u) = E(u) + 1 − Φ(u)2 ≤ E(u) + 1 and E 7→ E+1
is strictly increasing on [0, ∞), we
conclude
E(u)
E∗
Fd (τ∗ )
QBE (u) ≥
= cext .
≥
= 1−
E(u) + 1
E∗ + 1
1 + τ∗

Part (b). Let u ∈ H 1 (Sd ) with ∥u∥p = 1, and decompose u = u+ − u− with u± ≥ 0 disjointly
supported. Set θ := ∥u+ ∥pp ∈ [0, 1], so ∥u− ∥pp = 1 − θ; replacing u by −u if necessary, assume
θ ∈ [ 12 , 1]. If θ = 1, then u ≥ 0 and (10) holds trivially. Assume θ ∈ [ 12 , 1). Let g+ = c∗+ hb+ ∈ M
attain d(u+ ) = Qd (u+ − g+ ) (so c∗+ = ⟨u+ , hb+ ⟩Qd > 0 by Lemma 2.1(ii)). Because u+ u− ≡ 0 and
∇u+ · ∇u− ≡ 0 a.e., we have ⟨u+ , u− ⟩Qd = 0 and Qd (u) = Qd (u+ ) + Qd (u− ), whence
d(u) ≤ Qd (u − g+ ) = Qd (u+ − g+ ) + Qd (u− ) + 2⟨g+ , u− ⟩Qd = d(u+ ) + Qd (u− ) + 2⟨g+ , u− ⟩Qd .
(16)
R
Let A := {u+ = 0} ⊂ Sd and α := A hpb+ dω ∈ [0, 1]. Since u− is supported on A, Hölder’s
inequality gives
⟨g+ , u− ⟩Qd =

c∗+

Z
A

∗
1−1/p
u− hp−1
≤ (1 − θ)1/p c∗+ α1/p ,
b+ dω ≤ c+ ∥u− ∥p α


where the second inequality uses α ∈ [0, 1] and 1 − p1 > p1 (since p > 2). On the other hand,
u+ − g+ = −c∗+ hb+ on A, so the sharp Sobolev inequality applied to u+ − g+ gives
d(u+ ) = Qd (u+ − g+ ) ≥

Z

∥u+ − g+ ∥2p

≥
A

(c∗+ hb+ )p dω

2/p

= (c∗+ )2 α2/p ,

so c∗+ α1/p ≤ d(u+ ). Applying Young’s inequality 2(1 − θ)1/p d(u+ ) ≤ λ d(u+ ) + λ−1 (1 − θ)2/p
for arbitrary λ > 0 inside (16), and writing Qd (u+ ) = θ2/p + e+ (e+ ≥ c+
BE (d) d(u+ )) and
Qd (u− ) = (1 − θ)2/p + e− (e− ≥ 0), we obtain
p

p

1+λ
1
d(u) ≤ +
e+ + e− + 1 +
(1 − θ)2/p ,
λ
cBE (d)


E(u) = θ2/p + (1 − θ)2/p − 1 + e+ + e− .


q

Set q := p2 = 1 − d2 ∈ (0, 1) and x := 1 − θ ∈ (0, 12 ]. The ratio f (x) := 1−(1−x)
has derivative
xq
q xq−1 (1 − x)q−1 − 1
f (x) =
x2q


′


> 0

∀ x ∈ (0, 12 ]

because q − 1 < 0 and 0 < 1 − x < 1. Hence f (x) ≤ f ( 12 ) = 2q − 1, which implies
(1 − x)q + xq − 1 = xq 1 − f (x) ≥ (2 − 2q ) xq = κd (1 − θ)2/p .


−1

1+λ
1+λ
Choosing the optimal balancing parameter λ := c+
BE (d)/κd yields c+ (d) =
κd

and therefore d(u) ≤

3

1
c+
BE (d)

+ κ1d E(u), proving (10).

BE

= c+ 1(d) + κ1d > 1,
BE


Explicit Low-Dimension and Universal O(1/d) Lower Bounds

We now prove Theorem 1.2 by supplying explicit functions Fd (τ ) to Theorem 1.1 in two complementary regimes: exact binomial/Hölder bounds for d ≤ 12, and a two-piece Lipschitz decomposition
for all d ≥ 3 with optimal O(1/d) dimensional scaling.
7


3.1

Low Dimensions (d ∈ {3, . . . , 10, 12})

Let w ∈ H≥2 (Sd ) satisfy 1 + w ≥ 0 and τ := Qd (w). By (8)Rand the sharp Sobolev inequality
applied to w, we have ∥w∥22 ≤ µ2 (d)−1 τ and ∥w∥2p ≤ τ , while Sd w dω = 0.
• Integer exponents d = 3, 4, 6 (p = 6, 4, 3): Expanding (1 + w)p exactly and interpolating
k(1−θk )
k
intermediate norms via Hölder’s inequality between L2 and Lp (∥w∥kk ≤ ∥w∥kθ
)
2 ∥w∥p
2
2/p
gives ∥1 + w∥p ≤ Fd (τ ) := Gd (τ )
with:
G3 (τ ) = 1 + (9/7)τ + 20µ2 (3)−3/4 τ 3/2 + 15µ2 (3)−1/2 τ 2 + 6µ2 (3)−1/4 τ 5/2 + τ 3 ,
√
G4 (τ ) = 1 + τ + (4/ 6)τ 3/2 + τ 2 ,
G6 (τ ) = 1 + (9/10)τ + τ 3/2 .
• Subadditive binomial bound for d ≥ 6 (2 < p ≤ 3): For all t ≥ −1 and p ∈ (2, 3],
(1 + t)p ≤ 1 + p t +

p(p − 1) 2
t + tp+ .
2

(17)

Indeed, on t ∈ [−1, 0], h(t) := 1 + pt + p(p−1)
t2 − (1 + t)p satisfies h(0) = h′ (0) = h′′ (0) = 0
2
and h′′′ (t) = −p(p−1)(p−2)(1+t)p−3 ≤ 0, hence h(t) ≥ 0; on t ≥ 0, g(t) := h(t)+tp satisfies
g(0) = g ′ (0) = g ′′ (0) = 0 and g ′′ (t) = p(p − 1)[1 + tp−2 − (1 + t)p−2 ] ≥ 0 by subadditivity of
d
τ + τ p/2 .
x 7→ xp−2 for p − 2 ∈ (0, 1]. Integrating (17) yields Gd (τ ) = 1 + p2 d+4
• Dimension d = 5 (p = 10
3 ): We certify in zero-float mpmath.iv the elementary two-term
10/3

196 2
141
pointwise bound (1 + t)10/3 ≤ 1 + 10
for all t ≥ −1 (using h′′ (t) > 0
3 t + 45 t + 100 t+
1
1
1 10/3
on [0, 20
], interval subdivision on [ 20
)
, 12], and (1 + 12
< 141
100 on [12, ∞)), yielding
196
141 5/3
G5 (τ ) = 1 + 45µ2 (5) τ + 100 τ .

For each d ∈ {3, 4, 5, 6, 7, 8, 9, 10, 12}, writing Gd (τ ) = 1 + α1 τ + Rd (τ ), strict concavity of x 7→
d (τ )
(1 + x)2/p implies 1+τ −F
≥ (1 − p2 α1 ) − p2 Rdτ(τ ) on (0, τ∗ /8], while [τ∗ /8, τ∗ ] is certified directly by
τ
d (τ )
d (τ∗ )
64-subinterval mpmath.iv evaluation (Claim C02), proving inf 0<τ ≤τ∗ 1+τ −F
> cext = 1 − F1+τ
.
τ
∗
Applying Theorem 1.1(a)–(b) yields all low-dimension bounds
in
Table
1.
Moreover,
for
d
∈
 261 2 37 2 93 2
) , ( 100 ) , ( 200 ) turns both (9)
{3, 4, 6}, choosing perfect-square rational thresholds τ∗ ∈ ( 1000
and (10) into pure integer inequalities, formalized directly in Lean 4.36.0 (cert_lower_d3_exact,
cert_lower_d4_exact, cert_lower_d6_exact, cert_sign_changing_d3_d4_d6).

3.2

Universal All-Dimension O(1/d) Bound and Gaussian Limit

As d → ∞, p = 2+ϵ with ϵ := 4/(d−2) → 0+ , so single-piece bounds double-count w2 and |w|p . To
prove Theorem 1.2(b) with optimal O(1/d) scaling in a completely self-contained, pen-and-paper
argument (with zero interval-box subdivisions), fix a cutoff M > 0, set a := 1 + M , and let
η ∈ (0, 1). For w ∈ H≥2 (Sd ) with w ≥ −1 and Qd (w) ≤ τ , decompose w = w< + w> into the
Lipschitz truncation
w< := min(w, M ) ∈ [−1, M ],

w> := (w − M )+ ≥ 0.

Because ∇w< and ∇w> have disjoint supports and w< = M on {w > M }, we have the exact
energy identity
Z
Qd (w) = Qd (w< ) + Qd (w> ) + 2M

Sd

w> dω.

(18)

Lemma 3.1 (Two-Piece Local Stability and L8 Spherical Projection Control). Let d ≥ 3, M > 0,
a = 1 + M , η ∈ (0, 1), and set Asm (d) := (ap − 1 − pM )/M 2 and γmax (d) := (1 − η)µ2 (d)(p/2) −
Asm (d). Suppose Bp ≥ 1 and τ > 0 satisfy:
8


(i) (a + y)p − ap − p 1 + (1 − η)M y − γmax (d)M 2 − Bp y p ≤ 0 for all y ≥ 0;


(ii) with m := τ /(µ2 (d)M 2 ) ≤ 1,
i

h

(1 − η) (µ2 (d) − 1)m + (µ2 (d) − µ1 (d)) 1051/4 m3/4 m2/d +

2
Bp τ ϵ/2 ≤ 1 − η.
p

(19)

Then every w ∈ H≥2 (Sd ) with w ≥ −1 and Qd (w) ≤ τ satisfies ∥1 + w∥2p − 1 ≤ (1 − η)Qd (w), and
hence
ηδ
(1 − η)τ
c+
,
δ :=
.
(20)
BE (d) ≥
1 − η(1 − δ)
1 + (1 − η)τ
p

Proof. For every t ∈ [−1, M ], the integral identity (1+t) t2−1−pt = p(p − 1) 01 (1 − s)(1 + ts)p−2 ds is
2 . Adding condition (i) on {w > M }
strictly increasing in t, hence (1
+ w< )p − 1 − pw< ≤ Asm (d)w<
R
2
2
(where w< = M ) and using Sd w dω = 0 gives
Z
Sd

R

(1 + w)p dω − 1 ≤ Amax (d)∥w< ∥22 + p(1 − η)M

Z
Sd

w> dω + Bp ∥w> ∥pp ,

(21)

where Amax (d) := Asm (d) + γmax (d) = (1 − η)µ2 (d)(p/2). To relate ∥w< ∥22 to Qd (w< ), denote by
P0 , P1 the orthogonal projections onto H0 (Sd ), H1 (Sd ). Since w = w< + w> ∈ H≥2 (Sd ), we have
P0 w< = −P0 w> and P1 w< = −P1 w> , so Parseval’s identity yields
µ2 (d)∥w< ∥22 ≤ Qd (w< ) + (µ2 (d) − 1)∥P0 w> ∥22 + (µ2 (d) − µ1 (d))∥P1 w> ∥22 .
Let EM := {w > M }. By Markov’s inequality, |EM | ≤ ∥w∥22 /M 2 ≤ τ /(µ2 (d)M 2 ) = m. By
Cauchy–Schwarz,
∥P0 w> ∥22 ≤ m∥w> ∥22 . For P1 w> , choosing a unit vector e ∈ Sd aligned with
R
w> ω dω and applying Hölder’s inequality with exponents (2, 8, 8/3) yields
∥P1 w> ∥2 =

Z
EM

√
√
w> (ω) d + 1 (ω · e) dω ≤ ∥w> ∥2 ∥ d + 1 ω1 ∥8 |EM |3/8 .

The exact spherical Beta moment satisfies

 √
ESd ( d + 1 ω1 )8 =

105(d + 1)3
< 105
(d + 3)(d + 5)(d + 7)

(∀ d ≥ 3),

so ∥P1 w> ∥22 ≤ 1051/4 m3/4 ∥w> ∥22 . Moreover, by Hölder’s inequality with (p/2, d/2) and Sobolev
on w> , ∥w> ∥22 ≤ |EM |2/d ∥w> ∥2p ≤ m2/d Qd (w> ), while ∥w> ∥pp ≤ Qd (w> )p/2 R≤ τ ϵ/2 Qd (w>).
Substituting these bounds into (21), applying concavity ∥1 + w∥2p − 1 ≤ (2/p) (1 + w)p − 1 ,
and comparing term-by-term with (18) via (19) yields ∥1 + w∥2p − 1 ≤ (1 − η)Qd (w). Applying
Theorem 1.1(a) with Fd (t) = 1 + (1 − η)t on [0, τ ] gives (20).
Proof of Theorem 1.2(b)–(c). For every d ∈ {3, . . . , 9}, Table 1 directly verifies d cBE (d) ≥
min3≤k≤9 k cBE (k) ≥ 9 × 0.001115 = 0.010035 > 10−5 . It therefore suffices to establish cBE (d) ≥
10−5 /d for every d ≥ 10, i.e., every ϵ = 4/(d − 2) ∈ (0, 1/2]. Fix the rational parameters
M := 7/20,

a := 27/20,

θ := 3/2,

s := 1/5 (u0 = 27/4),

and the uniform energy threshold τ := 1/24000 (with r :=
ϵ
cancellation p η M = (2 + ϵ) 8(2+ϵ)
M = (M/8)ϵ.

√

η :=

1
ϵ
=
,
4d
16 + 8ϵ

√
τ = 1/(40 15)). Note the exact

Step 1: Two-tangent reduction of Lemma 3.1(i) for all y ≥ 0 and ϵ ∈ (0, 1/2]. Write
(a + y)p − ap − y p − p(a − ηM )y = (a2 + 2ay)(a + y)ϵ − a2+ϵ − (2 + ϵ)ay +
9


M
ϵy + y 2 (a + y)ϵ − y ϵ .
8


Since t 7→ tϵ is strictly concave on (0, ∞), its tangent at θ = 3/2 gives (a + y)ϵ ≤ α0 + α1 y, where
α0 := (1 − ϵ)θϵ + ϵθϵ−1 a = θϵ (1 − ϵ/10) and α1 := ϵθϵ−1 . Likewise, concavity of u 7→ (1 + u)ϵ at
u0 = 27/4 (1 + u0 = 31/4) gives for all y > 0
h

y 2 (a + y)ϵ − y ϵ = y p 1 + a/y


ϵ

i

− 1 ≤ Qp (ϵ) y p + P1ϵ (ϵ) y 1+ϵ ,

27
ϵ
where Qp (ϵ) := (31/4)ϵ (1 − 27
31 ϵ) − 1 > 0 and P1ϵ (ϵ) := 155 ϵ(31/4) (holding trivially at y = 0).
Combining both tangents and applying convexity y 1+ϵ = y (1−ϵ)·1+ϵ·2 ≤ (1 − ϵ)y + ϵy 2 yields, for
every y ≥ 0,

(a + y)p − ap − y p − p(a − ηM )y ≤ a2 (α0 − aϵ ) + Ptot (ϵ) y + Qtot (ϵ) y 2 + Qp (ϵ) y p ,
where Cy (ϵ) := a2 α1 +2a(α0 −1)−ϵa+(M/8)ϵ, Q2 (ϵ) := 2aα1 = (9/5)ϵ(3/2)ϵ , Ptot := Cy +(1−ϵ)P1ϵ ,
and Qtot := Q2 + ϵP1ϵ .
When we subtract the constant cost a2 (α0 − aϵ ) from γmax (d)M 2 , the a2+ϵ terms cancel
ϵ
identically. Using µ2 (d)(p/2) = (1 + ϵ)(1 + 32 ϵ) and the exact identity (1 − 16+8ϵ
)(1 + 52 ϵ + 32 ϵ2 ) =
13
19
21 2
1
2
2
ϵ
16 + 8 ϵ + 16 ϵ + 4(2+ϵ) , the remaining budget G(ϵ) := γmax (d)M − a (α0 − a ) equals
G(ϵ) = M 2


21
1
13 19
+ ϵ + ϵ2 +
16
8
16
4(2 + ϵ)


3
2

 ϵ 

1−

ϵ
,
10

> 0.1395 >

139
,
1000

+ 1 + (2 + ϵ)M − a2


with G(0) = 0. Differentiating twice on [0, 1/2],
′′

G (ϵ) ≥ M

2


1
21
+
8
2(5/2)3


−a

2

3
2

 1/2 

3
ln
2


3 1
ln −
2 5


3
1
2
2
and G′ (0) = 39
16 M + M − a (ln 2 − 10 ) = 0.0918835 · · · > Glo := 0.09188. By Taylor’s theorem
and concavity of ϵ 7→ ln(1 + cϵ) on [0, 1/2],

G(ϵ)
139
≥ Glo +
ϵ ≥ Glo eλG ϵ ,
ϵ
2000

139
λG := 2 ln 1 +
4000 Glo


≈ 0.64157.

(22)

ϵ
ϵ
Now split G(ϵ) = G1 + G2 with G2 := 4p
G(ϵ) and G1 := (1 − 4p
)G(ϵ). Completing the square
P2

2 /(4G ). Applying
tot 2
gives Ptot y ≤ G1 + 4G
y , so Ptot y +Qtot y 2 ≤ G1 +Qeff y 2 with Qeff := Qtot +Ptot
1
1
2
ϵ/2
weighted AM–GM with exponents (p/ϵ, p/2) to Qeff y at scale ν := (Qeff ϵ/(pG2 )) = (4Qeff /G)ϵ/2
(where both ϵ and p cancel) yields Qeff y 2 ≤ G2 + Bquad (ϵ)y p with Bquad (ϵ) := p2 Qeff (4Qeff /G)ϵ/2 .
Thus Lemma 3.1(i) holds for every d ≥ 10 with

Bp (ϵ) := 1 + Qp (ϵ) + Bquad (ϵ) =


27
2
4 Qeff (ϵ) ϵ/2
31 ϵ
1 − ϵ + Qeff (ϵ)
> 1.
4
31
p
G(ϵ)


Step 2: Elementary single-exponential envelopes on [0, 1/2]. WeR bound Qeff (ϵ)/ϵ on [0, 1/2]
ϵ
using only two one-line tools: (i) trapezoidal convexity θ ϵ−1 = ln θ 01 θtϵ dt ≤ ln2θ (1 + θϵ ) and
log-concavity of A1 θϵ − B1 (A1 > B1 > 0); and (ii) Hölder’s
P inequality for positive exponential
sums on [0, E] (E := 1/2),

P

j uj e

u eλj E 

j j
P

λj ϵ ≤ (P u ) exp ϵ ln
j j
E

j

uj

. Specifically:

2

• Cy (ϵ)/ϵ ≤ A1 θϵ −B1 ≤ (A1 −B1 )eλ1 ϵ , where A1 = aθ +a ln θ− a5 , B1 = a− M
8 −a ln θ > 0, and
A1 ln θ
−ϵ
λ
λ1 = A1 −B1 . Using 1−ϵ ≤ e and Hölder on [0, 1/2] gives Ptot (ϵ)/ϵ ≤ P0 e P ϵ (P0 ≈ 0.90770,
λP ≈ 0.86969).
7

ϵ
3 ϵ
20
• Using ϵ ≤ 20
− 1) and (31/4)ϵ ≥ (3/2)ϵ , we have Qtot (ϵ)/ϵ ≤ ( 95 − 108
7 (e
217 )( 2 ) +
108 31 7/20 ϵ
) ≤ Q0 eλQ ϵ on [0, 1/2] (Q0 = 9/5, λQ ≈ 1.17901).
217 ( 4 e

10


ϵ
ϵ
• Since (1 − 8+4ϵ
)−1 = 1 + 8+3ϵ
≤ eϵ/8 , combining (22) with Hölder on [0, 1/2] yields

Qeff (ϵ)
≤ A0 eλeff ϵ
ϵ

(∀ ϵ ∈ (0, 1/2]),

A0 ≈ 4.04183,

λeff ≈ 1.20337.

Step 3: One-line concavity verification of Lemma 3.1(ii) for all ϵ ∈ (0, 1/2]. On [0, 1/2],
2
2
−(27/31)ϵ . Setting
convexity of ln 2+ϵ
gives 2+ϵ
≤ e−k2 ϵ with k2 := 2 ln(5/4), while 1 − 27
31 ϵ ≤ e
p
p
bmax := 4A0 /Glo e(λeff −λG )/4 r ≈ 0.09854 < 1, we have 4Qeff (ϵ)/G(ϵ) r ≤ bmax throughout
5ϵ
(0, 1/2]. Meanwhile m ≤ mhi := τ /M 2 , m2/d ≤ 1, µ2 − 1 = ϵ( 32 + 4+2ϵ
) ≤ 2ϵ, µ2 − µ1 =
ϵ
6
ϵ/2
ϵ
ϵ(1 + 2+ϵ ) ≤ 5 ϵ, and η ≤ ϵ/16 on (0, 1/2]. Multiplying Bp (ϵ) by τ
= r therefore gives, for
every ϵ ∈ (0, 1/2],
LHS(19) + η ≤ H(ϵ) := e−c1 ϵ + A0 ϵ e−c2 ϵ + γ ϵ,
4
1
6
with c1 := k2 + ln 31r
+ 27
31 ≈ 4.31247, c2 := 2k2 − λeff − ln bmax ≈ 2.00652, and γ := 16 + 2mhi + 5 ·
3/4

1051/4 mhi ≈ 0.07280. Notice H(0) = 1, and define K(ϵ) := ec2 ϵ H ′ (ϵ) = −c1 e−(c1 −c2 )ϵ + A0 (1 −
c2 ϵ) + γec2 ϵ . On [0, 1/2],
K ′′ (ϵ) = −c1 (c1 − c2 )2 e−(c1 −c2 )ϵ + γc22 ec2 ϵ ≤ −c1 (c1 − c2 )2 e−(c1 −c2 )/2 + γc22 ec2 /2 < −6.43 < 0,
so K is strictly concave on [0, 1/2]. Hence its tangent line at ϵ0 = 1/10 bounds K from above
throughout [0, 1/2]: evaluating at the endpoints ϵ = 0 and ϵ = 1/2 yields, for all ϵ ∈ [0, 1/2],
K(ϵ) ≤ K(1/10) + K ′ (1/10) (ϵ − 1/10) ≤ max(−0.10104, −0.11860) < −0.101 < 0.
Thus H ′ (ϵ) < 0 everywhere on [0, 1/2], so H(ϵ) < H(0) = 1 for every ϵ ∈ (0, 1/2] (every d ≥ 10).
Every constant in Steps 1–3 is independently enclosed in 30-digit mpmath.iv (Claim C03, zero
subdivision boxes). By (20) and Theorem 1.1(b), for every d ≥ 10 (1 − η ≥ 39/40, dκd ≥ 10κ10 >
2.588),
d c+
BE (d) ≥

1 (39/40)τ
> 1.01558 × 10−5 ,
4 1+τ

d cBE (d) ≥ 1.01557 × 10−5 > 10−5 ,

proving (11) for every integer d ≥ 3.
For Part (c), fix N ≥ 1 and g ∈ Cc∞ (RN ) supported in {|x| ≤ R} with ∥g∥L2 (γN ) = 1.
√
d (d > N ) via u (ω) := g( d + 1 ω ′ ), where ω ′ =
Following [2] and [8, Section
4],
lift
g
to
S
d
√
(ω1 , . . . , ωN ). As d → ∞, d + 1 ω ′ ⇒ γN , giving Qd (ud ) → ∥g∥2L2 (γN ) and
d Qd (ud ) − ∥ud ∥2p


−→ 4

Z
RN

|∇g|2 dγN − 2 EntγN (g 2 ).

To lower-bound lim inf d→∞ d(ud ), let bd = (b′d , b′′d ) ∈ B d+1 be any sequence with b′d ∈ RN
and√ b′′d ∈ Rd+1−N . By Lemma 4.1(ii) (proved independently in Section 4 below), γ0 (d, r) ≤

(d−2)/2

2
2 √1−r2 (d−2)/2
2 for all r ∈ [0, 1). Since hp−1 > 0,
= 1 − (1+√r1−r2 )2
≤ exp − d−2
bd
8 r
1+ 1−r2
d−2
|bd |2 ,
|⟨ud , hbd ⟩Qd | ≤
= ∥g∥∞ γ0 (d, |bd |) ≤ ∥g∥∞ exp −
8
√
which
vanishes
along
any
subsequence
with
d + 1 |bd | → ∞. On any bounded subsequence
√
2
′
′′
√
d + 1 |bd | ≤ M , write bd = d+1 (cd , cd ) with c′d → c′ ∈ RN and |c′′d | → τ ≥ 0; by rotational
invariance
in the last d + 1 − N coordinates we may set c′′d = (τd , 0, . . . , 0) with τd → τ . On
√
′
{| d + 1ω | ≤ R}, for all large d we have |bd | ≤ 12 , so − ln(1 − u) ≤ 2u (u ∈ [0, 12 ]) and


Z

∥g∥∞
hp−1
bd dω
Sd

−

d−2


z2

(1 − z 2 /(d + 1))(d−2)/2 ≤ e 2(d+1) provide an integrable Gaussian majorant for hp−1
bd . Dominated
convergence and independence of X ′ ∼ γN and XN +1 ∼ γ1 then yield
′

′

′ 2

⟨ud , hbd ⟩Qd −→ E g(X ′ )ec ·X −|c | E eτ XN +1 −τ


 

11

2


2

′

′

′ 2

= e−τ /2 E g(X ′ )ec ·X −|c | .


2

Because e−τ /2 ≤ 1, taking the supremum over b ∈ B d+1 gives
2

lim sup sup ⟨ud , hb ⟩Qd ≤ sup ⟨g, ec·x−|c| ⟩L2 (γN ) ,
c∈RN

d→∞ b∈B d+1

and hence
lim inf d(ud ) ≥
d→∞

2
∥g∥2L2 (γN ) − sup ⟨g, ec·x−|c| ⟩2L2 (γN )
c∈RN

=

inf

Z

a∈R, c∈RN

2

RN

g(x) − a ec·x dγN (x),

2

using ∥ec·x ∥L2 (γN ) = e|c| . Dividing (11) by 2 and letting d → ∞ gives (12) with κLSI ≥ 5 × 10−6
for all g ∈ Cc∞ (RN ), extending to all g ∈ H 1 (RN , γN ) by standard density (see [8, Section 4]).

4

Exact K = 2 Optimality Threshold and Multi-Bubble Upper
Bounds

We now turn to sharp certified upper bounds on cBE (d). Both Theorems 1.3 and 1.4 rest on the
d
exact Funk–Hecke spectral decomposition of the Aubin–Talenti bubble kernel hp−1
rη on S .
Lemma 4.1 (Exact Funk–Hecke Eigenvalues and Gauss Quadratic Transformation). For every
(d−1)/2
(d−1)/2
d ≥ 3, k ≥ 0, and r ∈ [0, 1), let ϕk (t) := Ck
(t)/Ck
(1) be the normalized degree-k
d
d
Gegenbauer polynomial on S . Then for any unit vector η ∈ S ,
Z
Sd

ϕk (ω · e0 ) hrη (ω)p−1 dω = γk (d, r) ϕk (η · e0 ),

where, with z := r2 ∈ [0, 1) and x :=

√

1 − r2 ∈ (0, 1],


d+2
d−2
k d−2
2 k
k
4
+
,
 r (1 − z)
2 F1
d+1
k
2
4
2 2 k


γk (d, r) =

(23)

k d
d+1
+ ; k+
; z
2 4
2


≥ 0.

(24)

1−x
∈ [0, 1),
1+x

(25)

Furthermore, for k = 0:
(i) γ0 (d, r) is strictly decreasing in r ∈ [0, 1) for every d ≥ 3;
(ii) γ0 (d, r) satisfies the exact Gauss quadratic transformation
γ0 (d, r) =


2x
1+x

 d−2
2


2 F1

d−2
1 d+1
, − ;
; w ,
2
2
2


w :=

m has strictly positive c (d) with c
whose series 1 − ∞
m
m+1 (d)/cm (d) < 1 for all
m=1 cm (d) w
d ≥ 3 and m ≥ 1.

P

Proof. By Rodrigues’ formula for ϕk (t) with spherical weight cd (1 − t2 )(d−2)/2 dt, integrating
by parts k times against (1 − rt)−(d+2)/2 , expanding in even powers of rt, and applying Euler’s
transformation 2 F1 (α, β; γ; z) = (1−z)γ−α−β 2 F1 (γ −α, γ −β; γ; z) (with γ −α−β = −1) yields (24).
d−2

For (i), write γ0 (d, r) = (1 − z) 4
coefficient of z m in (1 − z)

P∞

m=0 βm z

P

j≥1 jβj z

m with β

m =

j−1 − d−2 P
j
j≥0 βj z is
4

( d−2
)m ( d4 )m
4
. Differentiating in z, the
d+1
( 2 )m m!

d
d−2
d−2
4 +m
(m+1)βm+1 − m +
βm = m +
βm d+1
−1 < 0
(∀ m ≥ 0, d ≥ 3),
4
4
2 +m
√
d
proving dz
γ0 (d, z) < 0 everywhere on [0, 1). For (ii), applying Gauss’s quadratic transformation


!


√
√
1+ 1−z −2α
1−√1−z 
1
d+1
F
2α,
2α
−
γ
+
1;
γ;
with α = d−2
2 F1 (α, α + 2 ; γ; z) =
2
1
2
4 and γ = 2 yields
1+ 1−z
2α − γ + 1 = − 12 and (25). Since (− 12 )m < 0 for every m ≥ 1, all terms m ≥ 1 are negative with
positive coefficients cm (d) satisfying
1
( d−2
cm+1 (d)
2 + m)(m − 2 )
= d+1
< 1
cm (d)
( 2 + m)(m + 1)

(∀ d ≥ 3, m ≥ 1),

Both inequalities are formally verified in Lean 4.36.0 (see Table 2).
12


4.1

Exact K = 2 Optimality Threshold and Rational Upper Bounds
2

−1
∈ [− d1 , 1] and a ≤ acrit (d) = (d−2)(d+3)
< d2 for all
Proof of Theorem 1.3. Since ϕ2 (t) = (d+1)t
d
2(d+4)
d ≥ 3 (acrit_positivity_all_d), we have ud,a (ω) ≥ 1 − ad > 12 > 0. By Lemma 4.1, for any
b = rη ∈ B d+1 (r ∈ [0, 1), η ∈ Sd ),

⟨ud,a , hrη ⟩Qd = γ0 (d, r) + a γ2 (d, r) ϕ2 (η · e0 ).
Because γ0 (d, r) > 0, γ2 (d, r) ≥ 0, a ≥ 0, and − d1 ≤ ϕ2 (s) ≤ 1 (attaining +1 at s = ±1),
we have |γ0 + aγ2 ϕ2 (s)| ≤ γ0 + aγ2 for all s ∈ [−1, 1]. Indeed, if γ0 + aγ2 ϕ2 (s) < 0, then
|γ0 + aγ2 ϕ2 (s)| ≤ ad γ2 − γ0 < aγ2 < γ0 + aγ2 . Thus it suffices to prove that for a = acrit (d) and all
z = r2 ∈ [0, 1),
√
√
γ0 (d, z) + acrit (d) γ2 (d, z) ≤ 1.
(26)
d−2

( d−2 )

m
m
4
Multiplying (26) by (1 − z)− 4 = ∞
> 0, we compare the
m=0 Rm z , where Rm :=
m!
m
coefficient of z on both sides. At m = 0 both sides equal 1. For m ≥ 1, factoring out Rm
d−2
d−2
d+4
d
d
d+5
d+1
d+1
from (24) (using ( d+2
4 )m−1 = ( 4 )m / 4 , ( 4 )m−1 = ( 4 )m / 4 , and ( 2 )m−1 = ( 2 )m ( 2 +
d+1 d+3
m)/( 2 2 )) reduces the z m -coefficient ratio to

P

d
4 m
 Bm (d),
d+1
2 m


Tm (d) :=

Bm (d) := 1 +

(d + 2)(d + 3) m
.
d(d + 1 + 2m)

d
At m = 1, T1 (d) = 2(d+1)
1 + d+2
= 1 identically (thm3_m1_exact). For every m ≥ 1,
d


(m + 1)(d + 1 + 2m)
Bm+1 (d)
≤
,
Bm (d)
m(d + 3 + 2m)
so the factor (d + 1 + 2m) cancels against

( d4 )m+1 /( d+1
)m+1
d+4m
2
= 2(d+1+2m)
, yielding
( d4 )m /( d+1
)m
2

Tm+1 (d)
(m + 1)(d + 4m)
≤
< 1
Tm (d)
2m(d + 3 + 2m)

(∀ d ≥ 3, m ≥ 1),

since (m + 1)(d + 4m) − 2m(d + 3 + 2m) = −(m − 1)d − 2m < 0. By induction on m, Tm (d) ≤ 1
for every d ≥ 3 and m ≥ 1 (strictly for m ≥ 2, formalized completely in Lean 4.36.0 as
2
.
thm3_all_m_le_one). This establishes (26) and (14) using ∥ϕ2 ∥22 = d(d+3)

R
P
p
Finally, for d ∈ {3, 4, 6}, p ∈ {6, 4, 3} is an integer, so Mp := Sd ud,acrit dω = pk=0 kp (1 −
acrit p−k (d+1)acrit k
(
) ESd [t2k ] and Qd (ud,acrit ) are exact rationals:
d )
d

d = 3 : acrit = 3/7,

Q3 = 26/21,

M6 = 162996/117649,

d = 4 : acrit = 7/8,

Q4 = 85/64,

M4 = 379375/270336,

d = 6 : acrit = 9/5,

Q6 = 7/5,

M3 = 392/275.

Clearing roots and denominators verifies QBE (ud,acrit ) ≤ Ud in pure integer arithmetic (Claim C01
and Lean theorems cert_upper_K2_d3, cert_upper_K2_d4, cert_upper_K2_d6).

4.2

Collinear Axis-Reduction and Multi-Bubble Upper Bounds

Proof of Theorem 1.4. Part (a). By conformal invariance of the inner product ⟨hb1 , hb2 ⟩Qd , for
any b1 , b2 ∈ B d+1 we have ⟨hb1 , hb2 ⟩Qd = γ0 (d, r̃), where the hyperbolic invariant is
x(b1 , b2 ) :=

p

1 − r̃2 =

(1 − |b1 |2 )(1 − |b2 |2 )
∈ (0, 1].
1 − b1 · b2

p

13


Write any b ∈ B d+1 as b = se0 + b⊥ with b⊥ ⊥ e0 and s2 + |b⊥ |2 < 1. For every collinear center
bj = rj e0 ,
q

(1 − s2 − |b⊥ |2 )(1 − rj2 )

x(b, rj e0 ) =

1 − srj

q

≤

(1 − s2 )(1 − rj2 )
1 − srj

= x(se0 , rj e0 ),

√
with strict inequality whenever b⊥ ̸= 0. By Lemma 4.1(i), γ0 (d, 1 − x2 ) is strictly increasing
in x ∈ (0, 1]. Because every weight cj > 0, setting b⊥ = 0 strictly increases every term in
P
⟨u, hb ⟩Qd = m
j=1 cj ⟨hrj e0 , hb ⟩Qd simultaneously. Moreover, for s > maxj rj , each x(se0 , rj e0 )
r −s
is strictly decreasing in s (its logarithmic derivative is (1−s2j)(1−srj ) < 0), and symmetrically
increasing for s < minj rj . Hence the global supremum over B d+1 is attained at b = s∗ e0 with
s∗ ∈ [minj rj , maxj rj ].
Part (b). For ur,α = hre0 +αh0 +h−re0 (r ∈ (0, 1), α ≥ 0), symmetry s 7→ −s and Part (a) restrict
the supremum to s ∈ [0, r]. On [0, r], ⟨hre0 , hse0 ⟩Qd is strictly increasing in s, while ⟨h−re0 , hse0 ⟩Qd
and α⟨h0 , hse0 ⟩Qd are strictly decreasing in s. On every subinterval [sj , sj+1 ] ⊂ [0, r], we therefore
have the exact monotone upper bound
sup
s∈[sj ,sj+1 ]

⟨ur,α , hse0 ⟩Qd ≤ ⟨hre0 , hsj+1 e0 ⟩Qd + ⟨h−re0 , hsj e0 ⟩Qd + α⟨h0 , hsj e0 ⟩Qd ,

evaluated via the rapidly convergent Gauss quadratic series (25) with rigorous geometric tail bound
R π/2
cK wK+1 /(1−w) (Lemma 4.1(ii)). The norm ∥ur,α ∥pp = Zd−1 0 ur,α (cos θ)p sind−1 θ dθ is enclosed
3
via 2nd-order automatic-differentiation (Jet2) midpoint quadrature h g(θm ) + h24 g ′′ ([θj , θj+1 ]) in
30-digit mpmath.iv (Claim C04), yielding every certified upper bound in Table 1.
Part (c). Let g(z) = cosh(cz) + α with c > 0, α ≥ 0, and Z ∼ N (0, 1). Evaluating the closed-form
Gaussian integrals gives
2

2

∥g∥2L2 (γ1 )

e2c + 1
2
=
+ 2αec /2 + α2 ,
2

∥g ′ ∥2L2 (γ1 )

c2 (e2c − 1)
=
,
2
2

and for every a ∈ R, the normalized exponential projection F (a) := E[g(Z)eaZ−a ] is
F (a) =

1 c2 −(a−c)2 /2 1 c2 −(a+c)2 /2
2
e
+ e
+ αe−a /2 .
2
2

By symmetry F (−a) = F (a), and all three terms are strictly decreasing on [c, ∞), so supa∈R F (a) =
supa∈[0,c] F (a), which is enclosed via exact monotone splitting on [0, c] (400 subintervals). Because
g(z) ≥ 1 + α ≥ 1 everywhere on R, the integrand g(z)2 ln(g(z)2 ) ≥ 0 is everywhere nonnegative,
so restricting the integral to [−9, 9] provides an unconditional lower bound on Entγ1 (g 2 ), enclosed
121 71
via Jet2 midpoint quadrature (200 subintervals, Claim C05). At (c, α) = ( 100
, 100 ) this certifies
4∥g ′ ∥2L2 (γ1 ) − 2 Entγ1 (g 2 )
∥g∥2L2 (γ1 ) − supa∈R F (a)2

≤ 2.29670 < 4 ln 2 ≈ 2.77259.

Directly evaluating the Gaussian log-Sobolev stability quotient at g ∈ H 1 (R, γ1 ) immediately
certifies κLSI ≤ 21 · 2.29670 = 1.14835. To deduce (15) for lim supd→∞ d cBE (d) directly without
any external limit theorem, define for all d > 16c2 the positive collinear three-bubble witness
2

2

ec
ec
vd (ω) :=
hrd e0 (ω) + α h0 (ω) +
h−rd e0 (ω),
2
2

rd := √


2c
∈ 0, 12 .
d+1

By Part (a) and symmetry, supb∈B d+1 ⟨vd , hb ⟩Qd = sups∈[0,rd ] ⟨vd , hse0 ⟩Qd for every finite d > 16c2 .
√
Parametrize s = 2a/ d + 1 with a ∈ [0, c]. For d ≥ 32c2 , |rd |, |s| ≤ 1/2 and the hyperbolic
14


invariant x± (a) := x(±rd e0 , se0 ) =

q

(1 − rd2 )(1 − s2 )/(1 ∓ rd s) satisfies

2(a ∓ c)2
c4
1 − x± (a) =
+O
d+1
(d + 1)2

!

,

1 − x± (a)
c4
(a ∓ c)2
+O
w± (a) :=
=
1 + x± (a)
d+1
(d + 1)2

!

uniformly over a ∈ [0, c] (since (1 − u)1/2 = 1 − u/2 + O(u2 ) and (1 ∓ rd s)−1 = 1 ± rd s + O(rd2 )
1 d+1
with |rd s| ≤ 4c2 /(d + 1)). In Lemma 4.1(ii), 0 ≤ 1 − 2 F1 ( d−2
2 , − 2 ; 2 ; w± ) ≤ c1 (d)w± /(1 −
d−2
w± ) = O(c2 /d) uniformly in a ∈ [0, c] (as c1 (d) = 2(d+1)
< 21 ), while

2x± (d−2)/2
1+x±

= (1 −

2
−(a∓c)2 /2 + O(d−1 ) uniformly in a ∈ [0, c] (and identiw± )(d−2)/2 = exp − d−2
2 w± + O(dw± ) = e
2
cally ⟨h0 , hse0 ⟩Qd = e−a /2 + O(d−1 ) uniformly). Hence supb∈B d+1 ⟨vd , hb ⟩Qd → supa∈[0,c] F (a) =
supa∈R F (a) and Qd (vd ) → ∥g∥2L2 (γ1 ) , so d(vd ) → ∥g∥2L2 (γ1 ) − supa∈R F (a)2 .
4 R
2
2
2
For the numerator d(Qd (vd ) − ∥vd ∥2p ) = d−2
Sd |∇Sd vd | dω + d(∥vd ∥2 − ∥vd ∥p ), change
√
√
√
variables to z := d + 1 ω1 ∈ [− d + 1, d + 1], whose law has density ρd (z) = Zd−1 (1 −
√
√
2
z 2 (d−2)/2
1|z|≤√d+1 with Zd = d + 1 B( 12 , d2 ) → 2π and ρd (z) ≤ C0 e−z /4 for all d ≥ 4. Since
d+1 )
rd |ω1 | ≤ rd ≤ 1/2 for d ≥ 16c2 , the elementary bound − ln(1 − u) ≤ 2u (u ∈ [0, 1/2]) gives


0 < h±rd e0 (ω) ≤ (1 − rd |ω1 |)−(d−2)/2 ≤ exp (d − 2)rd |ω1 | ≤ e2c|z| ,


whence, by AM–GM on hrd e0 + h−rd e0 ≥ 2(1 − rd2 )(d−2)/4 (1 − rd2 ω12 )−(d−2)/4 ≥ 2(1 − rd2 )(d−2)/4 ,
2
2
we have the uniform two-sided bound e−c ≤ vd (ω) ≤ (ec + α)e2c|z| (for all d ≥ 32c2 ), so
| ln vd (ω)| ≤ C + 2c|z|. Because vd depends solely on ω1 ,
|∇Sd vd (ω)|

2


= (1 − ω12 )

√
∂h±rd e0
rd
d−2
(ω) =
h±rd e0 (ω) ≤ 2c d + 1 e2c|z| ,
∂ω1
2 1 ∓ rd ω1

∂vd 2
,
∂ω1


2

4
so d−2
|∇Sd vd |2 ρd (z) ≤ C1 e4c|z|−z /4 ∈ L1 (R) uniformly for all d ≥ max(4, 16c2 ); dominated
4 R
2
′ 2
convergence yields d−2
Sd |∇Sd vd | dω → 4∥g ∥L2 (γ1 ) . Finally, with ϵ = 4/(d − 2) ∈ (0, 1], Taylor’s

formula gives vd2+ϵ − vd2 = ϵvd2 ln vd + ϵ2 01 (1 − t)vd2+tϵ (ln vd )2 dt; since (vd2 + vd3 )(ln vd )2 ρd (z) ≤
R
R
2
C2 e7c|z|−z /4 ∈ L1 (R), dominated convergence gives Sd vdp dω = ∥vd ∥22 + 2ϵ Sd vd2 ln(vd2 ) dω + O(ϵ2 ),
and taking the 2/(2 + ϵ)-th power yields d(∥vd ∥22 − ∥vd ∥2p ) → −2 Entγ1 (g 2 ), proving (15).
R

5

Machine Certification, Formal Verification, and Scope

All numerical enclosures and algebraic proofs in this paper are independently machine-verified
across two complementary layers, publicly released under the MIT license at https://github.
com/lluiseriksson/bianchi-egnell-sharp-constants together with an adversarial pytest
suite (10/10 tests passing under pytest -v -W error):
1. Zero-Float Exact-Q / Interval-Arithmetic Verifier (verify_zero_float.py): Audited by Python’s ast module with AST_AUDIT = (0 float literals, 0 float() calls,
0 NumPy/SciPy imports). Certifies Claims C01–C05 in exact fractions.Fraction and
30-digit mpmath.iv interval arithmetic, outputting certificates_cycle11.json.
2. Standalone Init-Only Lean 4.36.0 Formalization (BianchiEgnellStability.lean):
Compiles cleanly under lean -DwarningAsError=true with zero Mathlib dependencies,
zero sorryAx, zero Classical.choice, and zero Lean.ofReduceBool across 23 theorems
(Table 2).

15


Table 2: The 23 standalone Init-only Lean 4.36.0 theorems in BianchiEgnellStability.lean
(zero sorryAx, Classical.choice, or Lean.ofReduceBool).
Theorem group

Quantifier / Scope Role in manuscript

spectral_gap_exact,
quadratic_spectral_ratio
phi2_l2_norm_identity,
k2_energy_at_acrit
acrit_positivity_all_d,
thm3_all_m_le_one (+4 lemmas)
gamma0_strictly_decreasing_terms,
gauss_quadratic_ratio_lt_one
harmonic_mean_exact_identity,
spherical_L8_moment_lt_105
uniform_eps_margin_all_d,
mu2_times_p_half_exact
cert_upper_K2_d3, _d4, _d6

∀d ≥ 3

Conformal eigenvalues (8)

∀d ≥ 3

Exact K = 2 energy (14)

∀ d ≥ 3, ∀ m ≥ 1

Complete proof of (26)

∀ d ≥ 3, ∀ m ≥ 1

Lemma 4.1(i)–(ii)

∀d ≥ 3

Theorems 1.1(b) & 1.2(b)

∀ d ≥ 3, ϵ ≤ 81

Uniform ϵ-margin in Thm. 1.2(b)

Exact N (decide)

cert_lower_d3_exact, _d4_exact, _d6_exact

Exact N (decide)

cert_sign_changing_d3_d4_d6

Exact N (decide)

Rational K = 2 upper bounds
(Thm. 1.3)
Rational low-d lower bounds
(Thm. 1.2)
Harmonic-mean
cBE (3), cBE (4), cBE (6)

Honest scope, limitations, and open problems. Three boundaries of the present work
should be stated clearly. First, while Theorem 1.2 provides explicit constants across all dimensions
(cBE (d) ≥ 10−5 /d by a completely pen-and-paper argument, and cBE (3..6) ∈ [0.0136, 0.0220]), a
factor of 14×–36× remains between our lower and upper bounds in d ∈ {3, 4, 5, 6}, and a factor of
∼ 2.3 × 105 remains as d → ∞; narrowing the two-piece exponential barrier τ ∼ e−2b∗ (shared by
tail-truncation proofs relying on sharp Sobolev/Gross LSI on w> ) is an important open analytic
problem. Second, our globalization invokes the existence, monotonicity, and Lp -continuity of the
continuous competing symmetries flow [8, Theorem 3.1] as a black-box result from the literature
rather than reproving Brock’s continuous Steiner rearrangement [5]. Third, our standalone
Lean 4.36.0 file formalizes the universal algebraic/inductive identities and exact integer certificates
(d = 3, 4, 6), whereas the analytic steps (Funk–Hecke, Sobolev, flow) are proved in prose and the
numerical integral/interval enclosures in Claims C02, C04, C05 (plus the independent 30-digit
cross-check of the zero-box pen-and-paper proof in Claim C03) are verified by the AST-audited
zero-float mpmath.iv suite. Natural next steps include extending the collinear axis-reduction
principle to fractional Sobolev stability s ∈ (0, d/2) [7, 10] and investigating whether the global
minimizer of cBE (d) for d ≥ 3 is axially symmetric and strictly positive.

References
[1] Thierry Aubin. Problèmes isopérimétriques et espaces de Sobolev. Journal of Differential
Geometry, 11(4):573–598, 1976.
[2] William Beckner. Sharp Sobolev inequalities on the sphere and the Moser–Trudinger inequality.
Annals of Mathematics, 138(1):213–242, 1993.
[3] Gabriele Bianchi and Henrik Egnell. A note on the Sobolev inequality. Journal of Functional
Analysis, 100(1):18–24, 1991.
[4] Haïm Brezis and Elliott H. Lieb. Sobolev inequalities with remainder terms. Journal of
Functional Analysis, 62(1):73–86, 1985.

16


[5] Friedemann Brock. Continuous rearrangement and symmetry of solutions of elliptic problems.
Proceedings of the Indian Academy of Sciences – Mathematical Sciences, 110(2):157–204,
2000.
[6] Eric A. Carlen and Michael Loss. Extremals of functionals with competing symmetries.
Journal of Functional Analysis, 88(2):437–456, 1990.
[7] Sidy Chen, Rupert L. Frank, and Tobias Weth. Remainder terms in the fractional Sobolev
inequality. Indiana University Mathematics Journal, 62(4):1381–1397, 2013.
[8] Jean Dolbeault, Maria J. Esteban, Alessio Figalli, Rupert L. Frank, and Michael Loss. Sharp
stability for Sobolev and log-Sobolev inequalities, with optimal dimensional dependence.
Cambridge Journal of Mathematics, 13(2):359–430, 2025. arXiv:2209.08651.
[9] Leonard Gross. Logarithmic Sobolev inequalities. American Journal of Mathematics,
97(4):1061–1083, 1975.
[10] Tobias König. On the sharp constant in the Bianchi–Egnell stability inequality. Bulletin of
the London Mathematical Society, 55(4):2070–2075, 2023.
[11] Tobias König. Stability for the Sobolev inequality: existence of a minimizer. Journal of the
European Mathematical Society, 27(12):5071–5104, 2025. arXiv:2211.14185.
[12] Elliott H. Lieb and Michael Loss. Analysis, volume 14 of Graduate Studies in Mathematics.
American Mathematical Society, Providence, RI, 2nd edition, 2001.
[13] Giorgio Talenti. Best constant in Sobolev inequality. Annali di Matematica Pura ed Applicata,
110:353–372, 1976.

17
