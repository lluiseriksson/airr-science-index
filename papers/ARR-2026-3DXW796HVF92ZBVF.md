# Certified Upper Bounds on Planar Sets Avoiding a Unit Equilateral Triangle via Zero-New-Distance Moser-Ring Probes and Tightened Bessel ODE Energy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3DXW796HVF92ZBVF/](https://airr.science/papers/ARR-2026-3DXW796HVF92ZBVF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3DXW796HVF92ZBVF/ARR-2026-3DXW796HVF92ZBVF-v1.pdf](https://airr.science/papers/ARR-2026-3DXW796HVF92ZBVF/ARR-2026-3DXW796HVF92ZBVF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3DXW796HVF92ZBVF` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Geometry
- **Keywords:** unit equilateral triangle, planar density, Euclidean Ramsey theory, Moser ring, Bochner-Fourier positivity, congruence cancellation, Bessel ODE energy tail, Fast Zeta Transform, zero-float verification, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.43/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263dxw796hvf92zbvf.v1](https://n2t.net/ark:/77985/a1arr20263dxw796hvf92zbvf.v1)

## How to Cite

> Lluis Eriksson (2026). Certified Upper Bounds on Planar Sets Avoiding a Unit Equilateral Triangle via Zero-New-Distance Moser-Ring Probes and Tightened Bessel ODE Energy. AIRR.SCIENCE, ARR-2026-3DXW796HVF92ZBVF (v1). https://airr.science/papers/ARR-2026-3DXW796HVF92ZBVF/

```bibtex
@article{arr_2026_3dxw796hvf92zbvf,
  author  = {Lluis Eriksson},
  title   = {{Certified Upper Bounds on Planar Sets Avoiding a Unit Equilateral Triangle via Zero-New-Distance Moser-Ring Probes and Tightened Bessel ODE Energy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3DXW796HVF92ZBVF (v1)},
  url     = {https://airr.science/papers/ARR-2026-3DXW796HVF92ZBVF/},
}
```

## Abstract

Let C_100 = m_Delta(R^2) denote the supremum of upper Banach densities of measurable planar sets containing no unit equilateral triangle. The classic 1/2 lower bound (Erdos et al. 1973; Jelinek et al. 2009) stands opposite the peer-reviewed upper bound 9/16 = 0.5625 (Varga 2026; Czifra et al. 2026) and the recent unrefereed 18-point Fourier-congruence record 0.554087* (Roehrig, 7 Dec 2026). We establish the new certified upper bound C_100 <= 552757/1000000 = 0.552757 (closing 15.6% of the remaining gap from 9/16 toward 1/2), together with a compact 20-point companion bound C_100 <= 553351/1000000 = 0.553351. Our method combines three new ingredients: (1) complete enumeration of all 18 unit vectors in the box [-4,4]^4 of the Moser ring Z[omega, eta], yielding zero-new-distance 20- and 21-point probes P_20 (18 unit triangles, alpha=15) and P_21 (20 unit triangles, alpha=15, alpha/N = 15/21) preserving the exact 20-radius distance set in Q(sqrt(33)); (2) an adjoint Fast Zeta Transform (SOS-DP) smooth log-sum-exp L-BFGS-B optimizer scaling simultaneously over up to 15,690 congruence variables without interior-point Cholesky fill-in; and (3) a tightened elementary Sturm-Liouville ODE-energy Bessel tail |J_0(x)| < sqrt(3)/(2 sqrt(x)) for all x >= 1 (proved from E'(x) = -v^2/(2x^3) <= 0 and exact integer verification E(1) < 3/4), reducing the continuous tail cutoff by 25% and halving the compact-interval verification horizon from T = 512 to T = 256. Both certificates are verified across three independent layers: two algorithmically disjoint AST-audited zero-float stdlib Python verifiers and a zero-dependency Init-only Lean 4.31.0 formalization (0 sorry, 0 Classical.choice, 0 native_decide), with Ubuntu GitHub Actions CI 2/2 GREEN.

## Full Text

AIRR.SCIENCE · ARR-2026-3DXW796HVF92ZBVF v1 [math.MG] 9 Dec 2026

Improved Upper Bounds on the Density of Planar Sets
Avoiding a Unit Equilateral Triangle via High-Order
Congruence–Fourier Certificates
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

9 December 2026

Abstract
Let C100 = m∆ (R2 ) denote the supremum of the upper Banach densities of Lebesguemeasurable subsets of R2 containing no three points at pairwise Euclidean distance 1.√The
long-standing lower bound C100 ≥ 1/2 is attained by alternating half-open strips of width 3/2,
while the best peer-reviewed upper bound is C100 ≤ 9/16 = 0.5625 (Varga 2026; Czifra, Dúcz,
Madarasi, Varga, and Zsámboki 2026), and an unrefereed 18-point Fourier–congruence certificate
recently reached 554087/1000000 = 0.554087∗ (Röhrig 2026).
We establish the improved, rigorously certified upper bound
C100 ≤

552757
= 0.552757,
1000000

together with a compact 20-point companion bound C100 ≤ 553351/1000000 = 0.553351. Both
bounds are obtained from denser unit-equilateral-triangle probes P20 (20 points, 18 triangles,
249,004 admissible subsets) and P21 (21 points, 20 triangles, 435,768 admissible
subsets, √
indepen√
dence ratio α/N = 15/21) in the algebraic Moser ring Z[ω, η] (ω = (1 + i 3)/2, η = (5 + i 11)/6),
optimized via an adjoint Fast Zeta Transform (SOS-DP) two-phase linear-to-quadratic Bochner–
Fourier solver over up to 15,690 p
congruence variables. We also prove an elementary tightened
Bessel ODE-energy tail |J0 (x)| < 3/(4x) for x ≥ 1 that halves the frequency verification horizon
to T = 256, and we show empirically that without radial Fourier positivity even the 18-triangle
configuration P20 remains pinned at the combinatorial barrier 9/16.
Every claim is backed by a triple-independent verification suite: two algorithmically disjoint,
AST-audited zero-float Python standard-library verifiers (exact
integer SOS-DP plus 128-bit secant
√
bisection versus active-term recursive DFS, explicit Q( 33) congruence bijections, and 160-bit
midpoint Taylor-1 bisection) and a zero-dependency Init-only Lean 4.31.0
√ formalization (0 sorry,
0 Classical.choice, 0 native_decide) kernel-verifying the Q( 33) geometry, exhaustive
triangle enumeration, distance-bucketed weights, ODE-energy tail, and exact rational quadratic
Bochner bridge theorem.

Keywords: Euclidean Ramsey theory, unit equilateral triangle avoidance, upper Banach density,
Moser ring, Bochner–Fourier positivity, Fast Zeta Transform, zero-float interval arithmetic, Lean 4
formal verification.
MSC 2020: 52C10, 05D10, 42B10, 68V15.
Canonical Record & Code: AIRR Identifier ARR-2026-3DXW796HVF92ZBVF; public MIT verification repository https://github.com/lluiseriksson/unit-equilateral-density-c100-lean-c
60.

1

Introduction and Main Results

A classical problem in combinatorial geometry and Euclidean Ramsey theory asks for the maximum
density of a measurable subset E ⊂ R2 that avoids the three vertices of an equilateral triangle of
1


side length 1. Following the notation of Czifra, Dúcz, Madarasi, Varga, and Zsámboki [3] and the
community constant table teorth/optimizationproblems (constants/100a.md), define the upper
Banach density of a Lebesgue-measurable set E ⊂ R2 by
|E ∩ (u + [0, L]2 )|
,
L2
L→∞ u∈R2

d∗ (E) := lim sup sup
and set

C100 = m∆ (R2 ) := sup d∗ (E) : E ⊂ R2 measurable, avoiding unit equilateral triangles .


Here a set E avoids a unit equilateral triangle if there do not exist x, y, z ∈ E with ∥x − y∥ =
∥y − z∥ = ∥z − x∥ = 1.
Erdős, Graham, Montgomery, Rothschild,
Spencer, and Straus [4] observed that alternating
√
half-open horizontal strips of width 3/2 avoid unit equilateral triangles, establishing the lower
bound C100 ≥ 1/2 (further two-colorings attaining 1/2 were constructed by Jelínek, Kynčl, Stolař,
and Valla [5], and Czifra et al. [3] conjecture that C100 = 1/2). On the upper-bound side, elementary
averaging over translates of a single triangle gives C100 ≤ 2/3. Using a recursive Lovász theta
hierarchy, Castro-Silva, de Oliveira Filho, Slot, and Vallentin [2] improved this to C100 ≲ 0.64355.
Recently, Varga [7] announced and Czifra et al. [3] proved the pure combinatorial upper bound
C100 ≤ 9/16 = 0.5625 using a 14-point, 6-triangle probe P14 inside the algebraic Moser ring Z[ω, η],
where
√
√
1+i 3
5 + i 11
ω=
,
η=
.
(1)
2
6
Building on the coupled congruence–Fourier framework introduced for planar unit-distance avoidance
by Ambrus, Csiszárik, Matolcsi, Varga, and Zsámboki [1], Röhrig [6] extended P14 to an 18-point,
13-triangle probe P18 (88,830 admissible subsets, 20 pair distances) and published an unrefereed
integer certificate yielding C100 ≤ 554087/1000000 = 0.554087∗ .

1.1

Main Theorems

In this paper we construct denser triangle-rich extensions P20 and P21 of P18 inside Z[ω, η] that
preserve the exact 20-radius distance spectrum while raising the triangle count from 13 to 18 and 20,
respectively, and we couple them with a sharpened quadratic Bochner–Fourier optimization and
verification pipeline.
Theorem 1.1 (Main Upper Bound on C100 via P21 ). Every Lebesgue-measurable set E ⊂ R2
containing no three points at pairwise Euclidean distance 1 satisfies
d∗ (E) ≤

552757
= 0.552757.
1000000

Consequently, C100 = m∆ (R2 ) ≤ 552757/1000000.
Theorem 1.2 (Compact 20-Point Companion Bound via P20 ). Using the 20-point, 18-triangle
subconfiguration P20 ⊂ P21 (249,004 admissible subsets, 16,978 nonzero integer terms across 6,639
congruence classes), every measurable unit-equilateral-triangle-avoiding set E ⊂ R2 satisfies
d∗ (E) ≤

553351
= 0.553351.
1000000

Theorem 1.1 improves the peer-reviewed bound 9/16 = 0.5625 by 0.009743 (closing 15.6% of
the remaining gap to 1/2) and improves Röhrig’s unrefereed bound 0.554087∗ by 0.001330. Table 1
summarizes the complete progression of bounds on C100 .
Proposition 1.3 (Unit Vectors of Z[ω, η] in [−4, 4]4 ). Within the integer box [−4, 4]4 ⊂ Z[ω, η],
there are exactly 18 unit vectors satisfying |a + bω + cη + eωη| = 1: the 12 elementary hexagonal
vectors ±(1, 0, 0, 0), ±(0, 1, 0, 0), ±(1, −1, 0, 0), ±(0, 0, 1, 0), ±(0, 0, 0, 1), ±(0, 0, 1, −1), together with
6 rotated unit vectors ±(1, 1, −1, −1), ±(2, −1, −2, 1), and ±(1, −2, −1, 2).
2


Table 1: Progression of known lower and upper bounds on C100 = m∆ (R2 ). Asterisk (∗ ) denotes an
unrefereed bound pending independent peer review.
Bound

Value

Vertices

Triangles

0.500000

—

—

Reference / Method
√
[4, 5], 3/2-strips

1/2 (lower)
2/3
≈ 0.64355
5/8
9/16
554087/106 ∗
553351/106
552757/106

0.666667
0.643550
0.625000
0.562500
0.554087∗
0.553351
0.552757

3
—
8
14
18
20
21

1
—
4
6
13
18
20

Elementary triangle averaging
[2], recursive Lovász θ
[3], Moser spindle extension
[7, 3], pure combinatorial
[6], Fourier + congruence LP
Theorem 1.2 (P20 , Lean 4 + dual ZF)
Theorem 1.1 (P21 , Lean 4 + dual ZF)

√
Proof. Direct evaluation of the exact Q( 33) norm (3) across all 94 = 6,561 integer quadruples in
[−4, 4]4 shows that (P, Q) = (144, 0) holds on precisely these 18 quadruples. The validity of all 18
vectors is kernel-certified in Lean 4 as C100.all18UnitVectors_valid.
Remark 1.4 (Empirical Non-Fourier 9/16 Barrier on P20 ). Running the pure-combinatorial (zeroFourier, wr = 0) relaxation of our adjoint SOS-DP solver on the 20-point, 18-triangle probe P20 over
all 10,318 symmetry-cancellation variables up to subset size 8 yields a monotonically decreasing
upper-bound sequence 0.568124 → 0.563823 → 0.562831 → 0.562579 → 0.562520 → 0.562505. While
this primal run does not constitute a formal lower-bound proof on the pure-combinatorial LP value,
it strongly indicates that 9/16 = 0.5625 acts as a rigid non-Fourier barrier on this Z[ω, η] family,
whereas adding radial Bochner–Fourier positivity immediately drives the bound down to 0.553351
on P20 and 0.552757 on P21 .

2

Algebraic Geometry in Z[ω, η] and Probe Construction

Every point z ∈ Z[ω, η] is represented by an integer quadruple
(a,√
b, c, √
e) ∈ Z4 via z = a+bω+cη+eωη.
√
Expanding 12z in the real and imaginary bases {1, 33} and { 3, 11} gives
√
√
√ 
12z = (A − e 33) + i D 3 + G 11 ,
where

A = 12a + 6b + 10c + 5e,
D = 6b + 5e,
G = 2c + e.
(2)
√
Taking squared modulus yields the exact Q( 33) quadratic form
√
144 |z|2 = P (z) + Q(z) 33,
P (z) = A2 + 33e2 + 3D2 + 11G2 ,
Q(z) = 2(DG − Ae). (3)
√
Because 33 is irrational, two points u, v ∈ Z[ω, η] are at Euclidean distance 1 if and only if
(P (u − v), Q(u − v)) = (144, 0). Moreover,
√ collinearity of any triple (u, v, w) is decided with zero
floating-point arithmetic via the exact Z[ 33] Heron identity
d(u, v) + d(u, w) − d(v, w)
√
where d(x, y) = 144|x − y|2 ∈ Z[ 33].

2.1

2

= 4 d(u, v) d(u, w),

Construction of P20 and P21

Starting from the 14-point core P14 of [3] (6 unit equilateral triangles, 9,664 admissible subsets, 17
pair distances) and its 18-point extension P18 of [6] (13 triangles, 88,830 admissible subsets, 20 pair
distances), we performed an exact search over all candidate vertices q ∈ Z[ω, η] reachable by the
complete set of 18 unit vectors from Proposition 1.3. Candidate extensions were ranked by: (1)
number of newly closed unit equilateral triangles, (2) unit-distance degree into the existing probe,
3


and (3) zero expansion of the 20-distance spectrum (preserving maximal Euclidean congruence
multiplicity).
This search identified two remarkably tight, zero-new-distance extensions:
P20 := P18 ∪ (0, 2, 3, 2), (1, 2, 3, 2)

(18 tris, Kadm = 249,004, α/N = 15/20),

P21 := P18 ∪ (0, 5, 3, −1), (1, 2, 3, 2), (0, 2, 3, 2)

(20 tris, Kadm = 435,768, α/N = 15/21).


Remarkably, adding the 21st vertex (0, 5, 3, −1) closes two additional triangles without increasing
the maximum size of a triangle-free subset, which stays at α(P21 ) = 15 (dropping the independence
ratio from 12/14 = 0.8571 on P14 and 14/18 = 0.7778 on P18 down to 15/21 = 0.7143 on P21 ), while
maintaining the exact same 20 distinct squared distances. Figure 1 illustrates the planar embedding
of P21 and its 20 shaded unit equilateral triangles; full integer coordinates and triangle lists appear
in Appendix A.
Probe P21 ½ ℤ[!; ´] (21 vertices, 49 unit edges, 20 triangles)
16

3

8

1.0

20

13

17

19

y-coordinate in ℝ 2 (centered)

0.5

18
2
7
5

0.0

10

6
12

14
15

−0.5

1
4

−1.0
11

−1.5

0
9

−1.5

−1.0

−0.5

0.0

0.5

x-coordinate in ℝ 2 (centered)

1.0

1.5

P14 core (Czifra et al. 2026, 6 triangles)

+4 vertices (Röhrig 2026, +7 triangles)
+3 new vertices (this work, +7 triangles)

Figure 1: Planar embedding of the 21-point configuration P21 ⊂ Z[ω, η] (49 unit edges, 20 unit
equilateral triangles, 20 distinct pair distances). Blue circles denote the 14-point core P14 [3],
green squares denote the 4 vertices added in [6], and crimson diamonds denote our 3 new vertices
(0, 5, 3, −1), (1, 2, 3, 2), and (0, 2, 3, 2) closing 7 additional unit triangles without expanding the
distance set.

3

Quadratic Bochner–Fourier Duality and Tightened Bessel Tail

3.1

Unconditional Quadratic Bochner–Fourier Inequality

By the standard periodic-tiling reduction of Czifra et al. [3, Lemma 4.2], for any ε > 0 and any
measurable triangle-avoiding set E ⊂ R2 , discarding a boundary strip of width 1 from a large
square u + [0, L]2 of density at least d∗ (E) − ε, taking a compact subset of what remains, and tiling
R2 periodically with period L yields a closed, LZ2 -periodic, unit-equilateral-triangle-avoiding set
4


Eε ⊂ R2 (compact on the period torus T2L = R2 /LZ2 ) of density d = |Eε ∩ [0, L]2 |/L2 ≥ d∗ (E) − 2ε.
Thus it suffices to bound the density d of an LZ2 -periodic measurable triangle-avoiding set E ⊂ R2 .
Let P = {v0 , . . . , vN −1 } ⊂ R2 be a finite probe, and let A(P ) ⊆ 2P denote the family of admissible
(unit-equilateral-triangle-free) subsets of P . Consider a finite integer polynomial
p(M ) =

X

(4)

cS ∈ Z,

cS 1S⊆M ,

∅̸=S⊆P

supported on nonempty subsets S containing no unit equilateral triangle, and let
B := max p(M ),

K :=

M ∈A(P )

N
−1
X

wr :=

c{vi } ,

i=0

X

c{u,v} .

{u,v}⊆P
∥u−v∥=r

Let X ∈ R2 /LZ2 be drawn uniformly with normalized Lebesgue measure and R ∈ O(2) independently
with normalized Haar probability µO(2) . The random subset M (X, R) := {v ∈ P : X + Rv ∈ E} lies
in A(P ) almost surely, so E[p(M (X, R))] ≤ B.
Theorem 3.1 (Quadratic Bochner–Fourier Density Bound). Suppose the integer polynomial (4)
satisfies:
(a) (Higher-order congruence cancellation) For every Euclidean congruence class C (under the full
P
isometry group E(2), including reflections) of subsets S ⊆ P of size |S| ≥ 3, S∈C cS = 0.
(b) (Radial spectral positivity) There exists an integer a0 > 0 such that
H(k) := a0 +

wr J0 (kr) ≥ 0

X

for all k ∈ [0, ∞),

(5)

r∈R(P )

where R(P ) is the set of distinct nonzero pairwise distances in P and J0 is the Bessel function
of the first kind of order 0.
Set Q2 := a0 +

r∈R(P ) wr = H(0) ≥ 0 and Q1 := K − a0 . If Q1 > 0 and u = p/q ∈ Q+ satisfies

P

Q2 p2 + Q1 pq ≥ Bq 2 ,

(6)

then d∗ (E) ≤ p/q for every measurable unit-equilateral-triangle-avoiding set E ⊂ R2 .
Proof. For any LZ2 -periodic triangle-avoiding set E of density d, let f = 1E on the torus T2L =
R
2
b
R2 /LZ2 with Fourier coefficients fb(ξ) = L−2 T2 f (x)e−iξ·x dx for ξ ∈ 2π
L Z . Then f (0) = d, and
L

Parseval’s identity gives ξ |fb(ξ)|2 = d.
For any subset S ⊆ P and any Euclidean isometry ϕ(y) = U y + t (U ∈ O(2), t ∈ R2 ), rightinvariance of µO(2) and translation-invariance of Lebesgue measure on T2L imply
P

E 1ϕ(S)⊆M (X,R) =


Z

Z

Y

O(2) T2L v∈S

f (x + Rt) + (RU )v

 dx

L2

dµO(2) (R) = E 1S⊆M (X,R) .


Hence every congruence class of size |S| ≥ 3 contributes identically zero to E[p(M (X, R))] by
hypothesis (a). Singletons contribute
Kd. For a pair {u, v} at Rdistance r = ∥u − v∥, Plancherel’s
R
2π i∥ξ∥r cos θ
1
identity and the angular integral O(2) eiξ·R(u−v) dµO(2) (R) = 2π
dθ = J0 (∥ξ∥r) give
0 e
E 1{u,v}⊆M (X,R) =


X


|fb(ξ)|2 J0 (∥ξ∥r).

ξ∈ 2π
Z2
L

Summing all terms in E[p(M (X, R))] ≤ B and adding and subtracting a0 d = a0
(K − a0 )d +

|fb(ξ)|2 H(∥ξ∥) ≤ B.

X
ξ∈ 2π
Z2
L

5

ξ |f (ξ)|

P

b

2 yields


By (5), every term with ξ ̸= 0 is nonnegative, while the ξ = 0 term equals |fb(0)|2 H(0) = Q2 d2 .
Dropping the ξ ̸= 0 terms gives the quadratic inequality
Q2 d2 + Q1 d ≤ B.

(7)

Since Q2 ≥ 0 and Q1 > 0, the quadratic t 7→ Q2 t2 +Q1 t is strictly increasing on [0, ∞). Combining (6)
and (7) yields d ≤ p/q. Taking ε → 0 in the periodic reduction proves d∗ (E) ≤ p/q.

3.2

Tightened Elementary ODE-Energy Tail Bound for J0 (x)

To certify H(k) ≥ 0 for all k ∈ [0, ∞) using only finite exact arithmetic, we split [0, ∞) into a
compact interval [0, T ] and an unbounded tail [T, ∞).
Lemma 3.2 (Tightened ODE-Energy Bessel Tail). For every real x ≥ 1,
√
3
|J0 (x)| < √ .
2 x
√
= x−1/2 v(x) into Bessel’s equation
Proof. Set v(x) := x J0 (x) for x > 0. Substituting J0 (x)

x2 J0′′ + xJ0′ + x2 J0 = 0 gives the normal form v ′′ (x) + 1 + 4x12 v(x) = 0. Define the energy functional


E(x) := 1 +

1
v(x)2 + v ′ (x)2 .
4x2


Differentiating directly yields
E ′ (x) = −

v(x)2
1
v(x)2
′
′′
+
2v
(x)
v
(x)
+
1
+
v(x)
=
−
≤0
2x3
4x2
2x3


(x > 0),

so xJ0 (x)2 = v(x)2 ≤ E(x) ≤ E(1) for all x ≥ 1. At x = 1, the alternating power series
P
(−1)m
(−1)m
1 P∞
J0 (1) = ∞
m=0 4m (m!)2 and J1 (1) = 2
m=0 4m m!(m+1)! with common denominator D = 1,474,560
yield the exact 4- and 5-term brackets
1,128,330
1,128,320
≤ J0 (1) ≤
,
D
D

648,880
648,881
≤ J1 (1) ≤
.
D
D

Since v ′ (1) = 21 J0 (1) − J1 (1), we have |2D v ′ (1)| ≤ 169,442, and hence
2

4D2 E(1) = 5 DJ0 (1)

+ 2Dv ′ (1)

2

≤ 6,394,353,535,864 < 6,522,981,580,800 = 3D2 ,

proving E(1) < 3/4 (independently checked in the Lean 4 kernel by theorem ode_energy_at_one_
lt_three_quarters in C100.QuadraticBridge). Therefore xJ0 (x)2 < 3/4 for all x ≥ 1.
√
Compared with the standard E(1) < 1 bound |J0 (x)| ≤ 1/ x used in [6], Lemma 3.2 improves
the asymptotic constant by 13.4%, which reduces the continuous tail cutoff Tmin in (8) by 25%; for
√
both P20 and P21 , this moves Tmin below 256 (whereas 1/ x leaves Tmin ∈ (256, 512)), allowing the
power-of-two verification horizon to drop from T = 512 to T = 256 (Figure 2(b)). Specifically, for
any T ≥ 1/ minr r satisfying
√
3 X |wr |
√
√ ≤ a0
2 T r∈R(P ) r

2



⇐⇒

we have H(k) > 0 for all k ≥ T .

6

|wr | 
√
3
≤ 4a20 T,
r
r∈R(P )
X

(8)


3.3

Compact-Interval Bessel Enclosure and Proof of Theorems 1.1 and 1.2
(n)

On [0, T ], the integral representation J0 (x) = π1 0π cos(x cos θ) dθ yields |J0R (x)| ≤ π1 0π | cos θ|n dθ ≤
1 for all n ≥ 0 and x ∈ R, and in particular |J0′ (x)| ≤ 1 and |J0′′ (x)| ≤ π1 0π cos2 θ dθ = 1/2. For any
argument x = c + s with integer center c ≥ 0 and |s| ≤ 1/2:
R

• At c = 0, the direct Maclaurin series J0 (s) =
coefficients directly.

P⌊d/2⌋ (−1)m s2m
m=0

4m (m!)2

R

gives the degree-d Taylor

• At integer centers c ≥ 1, the alternating power series for J0 (c) and J1 (c) are summed in
Python’s unbounded arbitrary-precision integers scaled by 2P +g(c) with dynamic guard bits
g(c) = ⌊8c/5⌋ + 80 (Verifier A, output precision P = 128, i.e., 1,428 internal bits at c = 763) or
g(c) = ⌊8c/5⌋ + 96 (Verifier B, P = 160, i.e., 1,476 internal bits at c = 763) to absorb O(ec )
intermediate term growth without cancellation; summation terminates once 4m2 > c2 (resp.
4m(m + 1) > c2 ) and the alternating remainder bound is ≤ 2g(c)−20 (resp. 2g(c)−24 ), then rightshifts outward by g(c) bits to produce certified P -bit enclosures for A0 = J0 (c) and A1 = −J1 (c).
P
Substituting J0 (c + s) = dn=0 An sn + Rd (s) into Bessel’s equation (c + s)J0′′ + J0′ + (c + s)J0 = 0
yields the exact recurrence
c(n + 2)(n + 1)An+2 = −(n + 1)2 An+1 − cAn − An−1

(n ≥ 0, A−1 := 0).

(d+1)

Because |J0
| ≤ 1 everywhere, Taylor’s theorem gives the uniform truncation remainder bounds
−(d+1)
|Rd (s)| ≤ 2
/(d + 1)! and |Rd′ (s)| ≤ 2−d /d! for all |s| ≤ 1/2 (d = 20 in Verifier A; d = 24 in
P
Verifier B). Since |H ′′ (k)| ≤ M2 := 12 r |wr |r2 , on any dyadic interval [a, b] of width h = b − a, both
the endpoint linear-secant lower bound min(H(a), H(b)) − M2 h2 /8 (Verifier A) and the midpoint
2
′ a+b h
Taylor-1 lower bound H( a+b
2 ) − |H ( 2 )| 2 − M2 h /8 (Verifier B) are rigorous lower bounds for
mink∈[a,b] H(k).
Proof of Theorems 1.1 and 1.2. For each configuration P ∈ {P20 , P21 }, the exact integer certificate
in certificates/cert_p20.json and certificates/cert_p21.json specifies the probe vertices,
nonzero integer coefficients cS , singleton sum K, pair totals wr , shift a0 , and maximum B summarized
in Table 2. Pairwise distinctness, exactness of the complete unit-triangle list, exactness of K and
wr , the ODE-energy constant E(1) < 3/4, the tail inequality (8) for k ≥ T = 256, and the
quadratic margin (6) are verified both in the Lean 4.31.0 kernel and in Verifiers A and B. Higherorder congruence cancellation (hypothesis (a) of Theorem 3.1), the exact admissible maximum
B = maxM ∈A(P ) p(M ), and positivity H(k) ≥ 0 on [0, 256] are verified independently by Verifiers A
and B using zero floating-point operations. Combining Lemma 3.2 on [256, ∞) with the dyadic
enclosure on [0, 256] establishes hypothesis (b) of Theorem 3.1 on all of [0, ∞), and Theorem 3.1
yields d∗ (E) ≤ 553351/1000000 for P20 and d∗ (E) ≤ 552757/1000000 for P21 .

4

Optimization Engine: Adjoint Fast Zeta Transform L-BFGS-B

On P20 and P21 , the congruence-constrained Fourier problem involves Kadm ∈ {249,004, 435,768}
admissible masks and 10,338 to 15,690 free variables (vertex differences, 20 distance weights Ad , pair
differences, and higher congruence differences up to subset size 8 on P20 and size 7 on P21 ). Standard
interior-point LP solvers face cubic Cholesky fill-in when more than ∼ 1,400 equality constraints are
active simultaneously.
To optimize over all 10,000–16,000 congruence variables simultaneously, we replace the LP with
a smooth log-sum-exp relaxation evaluated via a C++20 shared library (libfast_eval.so) coupled
to Fortran L-BFGS-B (maxcor=40):
1. Forward Fast Zeta Transform (SOS-DP): Given parameter vector x, compute subset
coefficients c = T x + b0 , embed them into a buffer of length 2N , and execute N -pass SOS-DP in
O(N 2N ) operations to obtain p(M ) simultaneously for all M ∈ A(P ) and its smooth maximum
P
Bτ (x) = maxM p(M ) + τ log M ∈A e(p(M )−max p)/τ .
7


2. Adjoint Superset Zeta Transform: Compute the exact softmax probabilities wM =
∂Bτ /∂p(M ) on A(P ) and execute the N -pass superset Zeta transform to obtain the exact
gradient ∇c Bτ in O(N 2N ) operations, backpropagating ∇x Bτ = T ⊤ ∇c Bτ .
3. Two-Phase Linear-to-Quadratic Schedule: Directly minimizing the quadratic root from
P
x = 0 can inflate d Ad to drown out the smoothing term τ log Kadm . We therefore anneal τ
from 4 × 10−3 down to 3 × 10−6 on the scale-safe linear objective Bτ /(1 − a0,τf ) (including both
P
k = 0 and k = ∞ in the spectral grid so Q2 = a0 + Ad ≥ 0 holds automatically), and then
warm-start direct quadratic-root refinement with box-bounded Ad down to τ = 10−6 .

0.25

(a) Spectral positivity H(k) ¸ 0 on [0; 32]
H(k)=K

Positivity floor 0

Q2 =K = 0:0022 > 0

0.20

a0 =K = 0:0733

0.15
0.10
0.05
0.00
0

5

10

15

20

Radial frequency k

25

Tail envelope / shift (log scale)

Normalized spectrum H(k)=K

After convergence, all real coefficients are scaled by 108 and rounded to exact 64-bit integers
while adjusting one representative per congruence class of size ≥ 3 so that every higher congruence
class sums to exact zero. Exact integer SOS-DP then computes B = maxM ∈A p(M ) with zero
floating-point error, and a0 is chosen minimally so that the zero-float Fourier certification succeeds
on [0, ∞).

30

3 × 10−1

(b) Exact ODE-energy tail (k ¸ 256)

2 × 10−1
10−1
6 × 10−2
4 × 10−2

Standard 1=p x tail
q
Tightened 3=(4x) ODE-energy tail
Shift a0 =K = 0:0733
Certified cutoff T = 256

102

Radial frequency k (log scale)

103

Figure 2: (a) Normalized Bochner–Fourier spectrum H(k)/K for our P21 certificate on [0, 32],
illustrating strict nonnegativity H(k) ≥ 0 and positive DC value H(0)/K = Q2 /K = 0.0022 > 0
powering the
quadratic strengthening. (b) Log-scale comparison of our tightened ODE-energy tail
√ P
√
√
3
envelope 2√k |wr |/ r (Lemma 3.2) against the standard 1/ k bound, certifying H(k) > 0 for all
k ≥ T = 256.

5

Triple-Independent Verification Architecture and Scope Boundary

To eliminate single-implementation risk, both certificates (cert_p20.json and cert_p21.json) are
verified across three independent layers, all executed automatically in continuous integration on
Ubuntu Linux:
1. Verifier A (verify_zero_float.py): Pure Python standard-library exact arbitrary-precision
integer arithmetic, self-audited at runtime via Python’s ast module
to reject any float literal,
√
float() call, or transcendental math function. Checks: (i) Q( 33) distances and unit triangles
via (3); (ii) zero-sum of all 6,639 (P20 ) / 10,277 (P21 ) higher congruence classes via zero-float
Heron collinearity and canonical ordered-frame signatures; (iii) exact integer SOS-DP maximum
B over all 249,004 (P20 ) / 435,768 (P21 ) admissible masks; (iv) E(1) < 3/4 and tail condition (8)
at T = 256; (v) arbitrary-precision integer interval arithmetic with 128-bit output scaling (and
dynamic guard bits g(c) = ⌊8c/5⌋ + 80 for alternating J0 (c), J1 (c) summation at integer centers
c ∈ {1, . . . , 763}), direct Maclaurin series at c = 0, degree-20 Bessel recurrence (truncation
8


Upper bound on C100 = m¢ (ℝ 2 )

0.700
0.675
0.650
0.625
0.600
0.575
0.550
0.525
0.500

(a) Historical upper bounds on C100

(b) Zoomed frontier (Fourier jump)

Lower bound 1/2 (Erdős et al. 1973)

0.6667
0.6436

0.6250

0.5625

CDMVZ 14-pt
(pure 9/16)

0.562500

P20 pure
(empirical)

0.562505

Röhrig 18-pt
(Fourier*)
0.5541 0.5534 0.5528

0.554087

Ours P20
(Lean+ZF)

0.553351

Ours P21
(Lean+ZF)
Avg. CSOSV CDMVZ CDMVZ Röhrig Ours
2022 8-pt 14-pt 18-pt* P20

Ours
P21

0.552757

0.552

0.556

0.560

0.564

Certified upper bound on C100

Figure 3: (a) Historical progression of upper bounds on C100 = m∆ (R2 ) relative to the 1/2
lower bound [4]. (b) Zoomed frontier highlighting the empirical 9/16 non-Fourier barrier on P20
(Remark 1.4), Röhrig’s 18-point Fourier bound 0.554087∗ [6], and our certified bounds 0.553351 (P20 )
and 0.552757 (P21 ).
bound 2−21 /21!), and adaptive dyadic secant bisection with |J0′′ | ≤ 1/2 (931 intervals for P20 ;
954 for P21 ); and (vi) exact integer margin (6).
2. Verifier B (verify_independent.py): Completely disjoint algorithms for every single step,
also AST-audited
zero-float stdlib Python. Checks: (i) independent complex-norm expansion
√ √
in Q( 3, 11); (ii) explicit distance-preserving bijections (10,129 bijections on P20 ; 15,460
bijections on P21 ) witnessing every congruence-class membership (no canonical signatures);
(iii) independent active-term recursive DFS over triangle-free subsets (no SOS-DP); and (iv) 160bit output-precision midpoint Taylor-1 certification (with dynamic guard bits g(c) = ⌊8c/5⌋ + 96
2
and degree-24 Bessel recurrence) evaluating H(mid) − |H ′ (mid)| h2 − M28h ≥ 0 (930 intervals for
P20 ; 955 intervals for P21 ).
3. Zero-Dependency Lean 4.31.0 Kernel Proof (lean/C100/): Built purely on Lean 4
Init (no Mathlib, 0 sorry, 0 Classical.choice, 0 native_decide, audited via #print
axioms in AuditAxioms.lean). The module Certificate.lean is deterministically emitted
from cert_p20.json and cert_p21.json by generate_lean_cert.py, ensuring exact integer
identity between the JSON certificates and the Lean literals.
Explicit Verification Scope Boundary. For complete transparency, Table 2 separates the components checked directly inside the Lean 4.31.0 kernel from those checked by the two algorithmically
independent zero-float Python verifiers.

6

Discussion and Outlook

Our results demonstrate two complementary phenomena for C100 = m∆ (R2 ):
1. Power of denser Moser-ring triangle probes under Fourier coupling. Adding just three vertices
to P18 increases the unit-equilateral-triangle count from 13 to 20 and reduces α/N from 14/18
to 15/21 without adding a single new pair distance, driving the certified upper bound down
from 0.554087∗ to 0.552757.
2. Exactness barrier without Fourier positivity. In sharp contrast, our pure-combinatorial test
on P20 remained pinned at 9/16 = 0.5625, suggesting that further significant progress toward
the conjectured 1/2 will require either substantially larger multi-probe Fourier–congruence
9


Table 2: Summary of certificate parameters and explicit verification scope across paper proofs,
Lean 4.31.0, and Dual Zero-Float Python.
Quantity / Verification Layer
Vertices N / Triangles / Admissible masks
Nonzero terms / Size-≥ 3 zero-sum classes
Explicit congruence bijections (Verifier B)
Singleton sum K / P
Admissible max B
Spectral shift a0 /
wr / Q2 = H(0)
Tail cutoff T / Intervals (Ver. A / Ver. B)
Certified rational bound p/q
Quadratic margin Q2 p2 + (K − a0 )pq − Bq 2

Companion P20 (Thm. 1.2)

Headline P21 (Thm. 1.1)

20 / 18 / 249,004
16,978 / 6,639
10,129
100,000,000 / 51,468,066
7,110,450 / −6,889,871 / 220,579
256 / 931 / 930
553351/1000000
82,727,827,379 ≥ 0

21 / 20 / 435,768
25,968 / 10,277
15,460
100,000,002 / 51,291,819
7,329,095 / −7,108,670 / 220,425
256 / 954 / 955
552757/1000000
22,261,457,725,825 ≥ 0

Paper Analytic Proofs (Section 3): Periodic-tiling reduction, Plancherel + O(2) Haar averaging yielding
Q2 d2 + Q1 d ≤ B (Theorem 3.1), ODE-energy monotonicity E ′ (x) ≤ 0 (Lemma 3.2), and Taylor remainder bounds
(n)
|J0 | ≤ 1.
√
Lean 4.31.0 Kernel (0 sorry, 0 Classical.choice, 0 native_decide): Q( 33) algebra & complex-norm

equivalence; all 18 unit vectors; pairwise distinctness & exhaustive triangle enumeration over all 20
= 1140
3

21
and 3 = 1330 triples; exact singleton sums K and distance-bucketed pair totals wr ; exact E(1) < 3/4 and
tail inequality (8) for k ≥ 256; universal rational bridge theorem proving that any rational density r/s ≥ 0
(r ≥ 0, s > 0) satisfying Q2 r2 + (K − a0 )rs ≤ Bs2 obeys r/s ≤ 553351/106 (P20 ) and r/s ≤ 552757/106 (P21 ).
Dual Zero-Float Python (Verifiers A & B): Exhaustive higher-order congruence cancellation (canonical
frames and explicit bijections), exact integer maximum B (SOS-DP and independent active-term DFS), and exact
rational interval positivity of H(k) on [0, 256] (128-bit secant and 160-bit midpoint Taylor-1).

configurations, higher-order harmonic (3-point) spectral constraints, or a new geometric family
beyond Z[ω, η].

Acknowledgments
All heavy numerical optimization, exact zero-float verification, and Lean 4.31.0 compilation were
performed on dedicated Linux compute infrastructure. The author thanks the maintainers of
teorth/optimizationproblems and the authors of [3, 6] for making the benchmark problem
statements and 14- and 18-point reference configurations publicly available.

References
[1] G. Ambrus, A. Csiszárik, M. Matolcsi, D. Varga, and P. Zsámboki, The density of planar sets
avoiding unit distances, Math. Program. 207 (2024), 303–327; arXiv:2207.14179.
[2] D. Castro-Silva, F. M. de Oliveira Filho, L. Slot, and F. Vallentin, A recursive Lovász theta
number for simplex-avoiding sets, Proc. Amer. Math. Soc. 150 (2022), 3307–3322.
[3] D. Czifra, Á. Dúcz, P. Madarasi, D. Varga, and P. Zsámboki, New bounds on simplex-avoiding
sets in two dimensions, preprint (2026), Theorem 1.2 and Section 6; arXiv:2611.23097.
[4] P. Erdős, R. L. Graham, P. Montgomery, B. L. Rothschild, J. Spencer, and E. G. Straus,
Euclidean Ramsey theorems. I, J. Combin. Theory Ser. A 14 (1973), 341–363.
[5] V. Jelínek, J. Kynčl, R. Stolař, and T. Valla, Monochromatic triangles in two-colored plane,
Combinatorica 29 (2009), 699–718.
[6] A. Röhrig, An upper bound for the density of planar sets avoiding a unit equilateral triangle, 7
December 2026, commit 73a83f74, https://github.com/AndreRoehrig/optimization-con
stants-certificates/tree/73a83f74e7b908fce1d4e9a319edb1a24a1089ae/unit-equilat
eral-density.

10


[7] D. Varga, Applications of the geometric fractional chromatic number to problems in geometry,
Oberwolfach Report 21/2026, pp. 1341–1344, Theorem 4.

A

Exact Coordinates, Unit Triangles, Pair Weights, and Reproduction

A.1

Exact Coordinates of P21 and P20 in Z[ω, η]

The 21 vertices v0 , . . . , v20 of P21 (where P14 = {v0 , . . . , v13 }, P18 = {v0 , . . . , v17 }, and P20 =
P18 ∪ {v20 , v19 }) are:
Idx

(a, b, c, e)

Idx

(a, b, c, e)

Idx

(a, b, c, e)

0
1
2
3
4
5
6

(3, 3, 1, 0)
(2, 4, 1, 0)
(0, 3, 4, 0)
(0, 4, 4, 0)
(2, 2, 2, 1)
(1, 3, 2, 1)
(2, 3, 2, 1)

7
8
9
10
11
12
13

(3, 3, 2, 1)
(1, 4, 2, 1)
(4, 1, 0, 2)
(1, 1, 3, 2)
(3, 0, 1, 3)
(3, 1, 1, 3)
(2, 2, 1, 3)

14
15
16
17
18
19
20

(2, 1, 1, 3)
(1, 4, 3, −1)
(−1, 4, 4, 0)
(2, 4, 2, 1)
(0, 5, 3, −1)
(1, 2, 3, 2)
(0, 2, 3, 2)

The 20 unit equilateral triangles of P21 (0-indexed; matching C100.P21_tris in Lean 4) consist of
the 13 triangles of P18 , (0, 4, 9), (0, 4, 15), (2, 3, 16), (2, 4, 10), (2, 4, 15), (4, 5, 6), (4, 9, 11), (4, 10, 11),
(5, 6, 8), (6, 7, 17), (6, 8, 17), (11, 12, 14), (12, 13, 14), together with the 5 new triangles of P20 closed
by v19 = (1, 2, 3, 2) and v20 = (0, 2, 3, 2), (3, 6, 19), (5, 14, 20), (5, 16, 20), (6, 12, 19), (10, 19, 20), and
the 2 additional triangles closed by v18 = (0, 5, 3, −1), (1, 5, 18), (5, 16, 18).

A.2

Complete 20-Radius Pair-Weight Table

Table 3 lists the exact pair-distance totals
√ wr for both certified integer polynomials across all 20
distinct squared distances 144r2 = P + Q 33.
√
Table 3: Exact integer pair weights wr across all 20 distinct squared distances 144r2 = P + Q 33 in
P20 and P21 .

A.3

P

Q

wr (P20 )

wr (P21 )

P

Q

wr (P20 )

wr (P21 )

144
216
216
288
288
360
360
432
504
504

0
−24
24
−48
48
−24
24
0
−72
72

22,621,419
−5,915,008
−2,265,248
1,162,055
−14,211,871
−4,603,897
−14,966,952
−5,426,968
−449,154
−2,794,909

24,306,474
−6,583,510
−2,615,517
1,725,518
−15,528,835
−3,397,952
−14,555,391
−6,026,304
−133,841
−3,344,490

576
576
576
648
648
720
720
720
864
864

−48
0
48
−72
72
−96
0
96
−48
48

6,972,259
9,689,794
906,233
11,435,692
−6,969,028
−12,719,078
7,617,325
5,111,249
4,157,357
−6,241,141

6,992,456
9,703,080
894,801
11,911,398
−6,386,258
−14,509,204
8,340,904
5,098,163
4,094,758
−7,094,920

Independent Reproduction Commands

From the public MIT repository (https://github.com/lluiseriksson/unit-equilateral-den
sity-c100-lean-c60):
python3 verify_zero_float.py certificates/cert_p20.json
python3 verify_independent.py certificates/cert_p20.json
python3 verify_zero_float.py certificates/cert_p21.json
python3 verify_independent.py certificates/cert_p21.json
cd lean && lake build && lake env lean C100/AuditAxioms.lean

11


All five commands exit with status 0, require zero external Python packages or Lean dependencies beyond Lean 4.31.0 Init, and confirm zero sorryAx, zero Classical.choice, and zero
native_decide.

12
