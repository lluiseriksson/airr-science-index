# An Improved Upper Bound on the Density of Planar Sets Avoiding a Unit Equilateral Triangle via Short-Distance Bochner-Bessel Resonance and Zero-Float Certification

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6DNTVSQZHW9HYV8R/](https://airr.science/papers/ARR-2026-6DNTVSQZHW9HYV8R/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6DNTVSQZHW9HYV8R/ARR-2026-6DNTVSQZHW9HYV8R-v1.pdf](https://airr.science/papers/ARR-2026-6DNTVSQZHW9HYV8R/ARR-2026-6DNTVSQZHW9HYV8R-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6DNTVSQZHW9HYV8R` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Euclidean Ramsey theory, unit equilateral triangle, upper Banach density, Bochner-Bessel Fourier positivity, congruence probes, Sum-Over-Subsets dynamic programming, zero-float interval arithmetic, Lean 4 formalization, Constant C100
- **AIRR-RATING-1.4 Screening:** 6.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266dntvsqzhw9hyv8r.v1](https://n2t.net/ark:/77985/a1arr20266dntvsqzhw9hyv8r.v1)

## How to Cite

> Lluis Eriksson (2026). An Improved Upper Bound on the Density of Planar Sets Avoiding a Unit Equilateral Triangle via Short-Distance Bochner-Bessel Resonance and Zero-Float Certification. AIRR.SCIENCE, ARR-2026-6DNTVSQZHW9HYV8R (v1). https://airr.science/papers/ARR-2026-6DNTVSQZHW9HYV8R/

```bibtex
@article{arr_2026_6dntvsqzhw9hyv8r,
  author  = {Lluis Eriksson},
  title   = {{An Improved Upper Bound on the Density of Planar Sets Avoiding a Unit Equilateral Triangle via Short-Distance Bochner-Bessel Resonance and Zero-Float Certification}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6DNTVSQZHW9HYV8R (v1)},
  url     = {https://airr.science/papers/ARR-2026-6DNTVSQZHW9HYV8R/},
}
```

## Abstract

Let m_Delta(R^2) (Constant C_100 in the Erdos-Graham-Montgomery-Rothschild-Spencer-Straus / Tao optimization catalog) denote the supremum of upper Banach densities of Lebesgue-measurable subsets of R^2 containing no three points at pairwise Euclidean distance 1. Alternating horizontal strips of width sqrt(3)/2 show m_Delta(R^2) >= 1/2, which is conjectured to be sharp. Recently, Czifra, Ducz, Madarasi, Varga, and Zsamboki (arXiv:2611.23097) established the published upper bound m_Delta(R^2) <= 9/16 = 0.5625 using a 14-point probe in the rank-4 Z-module Lambda = Z[omega] + Z[omega]*eta (where omega = (1+i*sqrt(3))/2 and eta = (5+i*sqrt(11))/6), and Rohrig (Dec. 7, 2026) announced an unrefereed 18-point Fourier-coupled improvement to 554087/1000000 = 0.554087*. We prove the unconditional upper bound m_Delta(R^2) <= 552712/1000000 = 0.552712, improving the published 9/16 bound by 0.009788 (closing 15.66% of the remaining gap toward 1/2) and improving upon 0.554087* by 0.001375, together with a compact 20-point certificate proving m_Delta(R^2) <= 5529/10000 = 0.552900. Our advance combines: (1) an exact alternating-strip slack identity proving an unconditional slope-normalized spectral-lock criterion at odd strip harmonics 2*pi*(2m-1)/sqrt(3), a global Cauchy-Schwarz classification of all 18 unit vectors in Lambda (|a|,|b|,|c|,|e| <= 2), and a three-rung algebraic short-distance resonance ladder (r_0 = sqrt(2-sqrt(33)/3) ~ 0.29180, sqrt(3)*r_0 ~ 0.50541, 2*r_0 ~ 0.58360) activated by three interlocking core vertices (including the interior vertex (3,3,0,2) within sqrt(3) of all 20 remaining vertices) to enter a strongly quadratic Bochner-Bessel regime (C/K_sing ~ 10.96); (2) a matrix-free O(m*2^m) single-threaded AVX2 Zeta/Mobius SOS-DP smooth-dual homotopy solver handling all 559,888 admissible subsets at m=21; and (3) a two-layer exact verification architecture pairing 23 standalone pure-Init Lean 4.36.0 theorems (C100Equilateral.lean, zero sorryAx, zero native_decide) with an AST-audited pure-stdlib zero-float Python verifier (verify_zero_float.py, AST=(0,0,[])) certifying all 6,940 zero-sum E(2)-congruence classes, the 559,888-subset exact integer ceiling M_sum = 33,213,065, unconditional positivity of F_w(rho) on [0, infinity) via Nicholson's envelope, Hankel-Watson asymptotics, and Parseval's |J_1| < 3/4 bound, and exact integer quadratic clearing. Public MIT companion repository: https://github.com/lluiseriksson/equilateral-triangle-density-c100.

## Full Text

AIRR.SCIENCE · ARR-2026-6DNTVSQZHW9HYV8R v1 [Mathematics] 13 Dec 2026

An Improved Upper Bound on the Density of Planar
Sets
Avoiding a Unit Equilateral Triangle via Short-Distance
Bochner–Bessel Resonance and Zero-Float Certification
Lluis Eriksson
Eriksson Research Laboratory
https://github.com/lluiseriksson/equilateral-triangle-density-c100

December 9, 2026

Abstract
Let m∆ (R2 ) (Constant C100 in the Erdős–Graham–Montgomery–Rothschild–Spencer–Straus /
Tao optimization catalog) denote the supremum of upper Banach densities of Lebesgue-measurable
subsets of R2 containing
no three points at pairwise Euclidean distance 1. Alternating horizontal
√
strips of width 3/2 show m∆ (R2 ) ≥ 1/2, which is conjectured to be sharp. Recently, Czifra,
Dúcz, Madarasi, Varga, and Zsámboki (arXiv:2611.23097) established the published upper
bound m∆ (R2 ) ≤
√9/16 = 0.5625 using√a 14-point probe in the rank-4 Z-module Λ = Z[ω] + Z[ω]η,
where ω = (1 + i 3)/2 and η = (5 + i 11)/6, and Röhrig (Dec. 7, 2026) announced an unrefereed
18-point Fourier-coupled improvement to 554087/1000000 = 0.554087∗ .
We prove the unconditional upper bound
m∆ (R2 ) ≤

552712
= 0.552712,
1000000

improving the published 9/16 bound by 0.009788 (closing 15.66% of the remaining gap toward 1/2)
and improving upon 0.554087∗ by 0.001375, together with a compact 20-point certificate proving
m∆ (R2 ) ≤ 5529/10000 = 0.552900. Our advance combines three structural and algorithmic
contributions:
1. Strip-harmonic spectral-lock criterion, short-distance resonance ladder, and
quadratic Bochner coupling: We prove an exact strip-slack identity showing that along
any sequence of Bochner–Bessel dual certificates approaching 1/2, the normalized
√ spectral
strip
filter Fw (ρ)/g ′ (dub ) must vanish
at
every
odd
strip
harmonic
ρ
=
2π(2m
−
1)/
3, whereas
m
√
even harmonics such as 4π/ 3 ≈ 7.255 carry zero strip mass. We classify globally all 18 unit
vectors of Λ via a sharp Cauchy–Schwarz coordinate
(|a|, |b|, |c|, |e| ≤ 2) and identify
q bound
√
√
a three-rung algebraic short-distance ladder r0 = 2 − 33/3 ≈ 0.29180, 3 r0 ≈ 0.50541,
and 2r0 ≈ 0.58360. Appending √
three interlocking core vertices, including the interior vertex
(3, 3, 0, 2) lying within distance 3 of all 20 remaining vertices, activates a strongly√quadratic
Bochner–Bessel mode (C/Ksing ≈ 10.96) that lifts the spurious even harmonic 4π/ 3 strictly
off zero.
2. Matrix-free Zeta/Möbius SOS-DP smooth-dual homotopy: Replacing dense O(m3 )
simplex/IPM factorizations with single-threaded AVX2 Sum-Over-Subsets dynamic programming (O(m2m ) per value-and-gradient pass) enables full optimization across all congruence
sizes up to m = 21 (559,888 admissible subsets) and generalizes to additive-complexity
multi-probe shared-congruence ensembles.
3. Two-layer exact verification: In Layer 1, the finite algebraic invariants of Λ (including
the global coordinate bound for unit vectors), the discrete scaled-integer algebraic core of the
duality and convex-clearing arguments, the 3-colorable pure-probe 2/3 barrier, the discrete
interval-soundness inequalities, the 21-point probe geometry (all 16 unit equilateral triangles
and all 3 resonance rungs), and the final integer quadratic clearings are machine-checked

1


in standalone pure-Init Lean 4.36.0 (23 theorems, zero sorryAx, zero native_decide). In
Layer 2, the analytic reduction and classical Bessel bounds are proved in the text, while
the complete finite certificate (6,940 explicit E(2)-isometry congruence classes, exact integer
SOS-DP ceiling over 559,888 subsets, and positivity of Fw (ρ) on all ρ ∈ [0, ∞) via Machin π,
Watson’s tail, Hankel–Watson asymptotics, and Parseval’s |J1 | < 3/4 bound) is independently
verified by an AST-audited pure-stdlib zero-float Python verifier.

1

Introduction and Main Results

For a Lebesgue-measurable set E ⊂ R2 , its upper Banach density is
|E ∩ (u + [0, L]2 )|
,
L2
L→∞ u∈R2

d∗ (E) := lim sup sup

(1)

where | · | denotes two-dimensional Lebesgue measure. A classical question in Euclidean Ramsey
theory, initiated by Erdős, Graham, Montgomery, Rothschild, Spencer, and Straus [5], asks for the
extremal density
m∆ (R2 ) := sup d∗ (E) : E ⊂ R2 measurable, E contains no unit equilateral triangle ,


catalogued as Constant C100 in the √
teorth/optimizationproblems benchmark [9]. Alternating
half-open horizontal strips of width 3/2 avoid all unit equilateral triangles and achieve density
1/2 [5] (further 2-colorings achieving density 1/2 are constructed in [6]). It is conjectured [3] that
m∆ (R2 ) = 1/2.
Historically, upper bounds progressed slowly from the elementary averaging bound 2/3 to the
recursive Lovász theta bound ≈ 0.64355 of Castro-Silva, de Oliveira Filho, Slot, and Vallentin [2]. A
major advance arrived in 2026 when Varga [10] and Czifra, Dúcz, Madarasi, Varga, and Zsámboki [3]
introduced finite geometric congruence probes in the rank-4 Z-module Λ := Z[ω] + Z[ω]η =
Z ⊕ Zω ⊕ Zη ⊕ Zωη ⊂ C, where
√
√
1+i 3
5 + i 11
ω =
,
η =
,
(2)
2
6
obtaining 5/8 = 0.625 from an 8-point Moser-spindle extension and the published bound 9/16 =
0.5625 from a 14-point probe ([3, Theorem 1.2 and Table 2]). Combining finite congruence constraints
with radial Bochner–Bessel Fourier positivity—a hybrid technique pioneered for unit-distance-avoiding
sets by Ambrus, Csiszárik, Matolcsi, Varga, and Zsámboki [1]—Röhrig [8] recently announced an
unrefereed 18-point, 13-triangle improvement to 554087/1000000 = 0.554087∗ .
Theorem 1.1 (Primary Upper Bound). Every Lebesgue-measurable subset E ⊂ R2 containing no
three points at pairwise Euclidean distance 1 satisfies
d∗ (E) ≤

552712
= 0.552712.
1000000

(3)

Consequently, 1/2 ≤ m∆ (R2 ) ≤ 0.552712.
Swap2
Theorem 1.2 (Compact 20-Point Companion Bound). Using a 20-point probe P20
⊂ Λ with
only 13 forbidden unit equilateral triangles (325,224 admissible subsets) obtained by replacing two
low-weight vertices of Röhrig’s 18-point probe with four short-distance resonant vertices, one already
obtains the unconditional bound

m∆ (R2 ) ≤

552900
5529
=
= 0.552900.
1000000
10000

(4)

Table 1 summarizes the progression of upper bounds on m∆ (R2 ), including intermediate probes
discovered during our systematic geometric and multi-probe study.
2


Table 1: Progression of upper bounds on C100 = m∆ (R2 ) (conjectured optimum 1/2). Entries
marked ZF are certified by our AST-audited pure-stdlib zero-float verifier; Lean 4.36.0 kernel proofs
cover the module algebra, duality, clearing, and probe geometry.
Reference / Probe

Pts

Tris

Dists

Upper Bound

Method / Regime

Elementary averaging
CSOSV 2022 [2]
CDMVZ 2026 [3] (Thm. 6.1)
CDMVZ 2026 [3] (Thm. 1.2)
Röhrig 2026 [8]

3
—
8
14
18

1
—
5
6
13

1
—
9
17
20

2/3 ≈ 0.666667
≈ 0.64355
5/8 = 0.625000
9/16 = 0.562500
0.554087∗

Single triangle averaging
Recursive Lovász ϑ
Moser extension, pure probe
Pure congruence in Λ
Single probe + J0 (C/K = 0)

22
29
25
27
26
26

0.553988
0.553636
0.553082
0.552895
0.552900
0.552712

nd3 , SOS-DP)
This work (P19
19
14
This work (Multi 2×20, 22-pt union)
20+20 15+15
B , SOS-DP)
This work (P20
20
15
Triple
, ZF)
21
16
This work (P21
Swap2
, Thm. 1.2, ZF)
20
13
This work (P20
DC , Thm. 1.1, ZF)
This work (P21
21
16

+ (3, 2, 1, 3) (C/K = 2.31)
Multi-probe (C/K = 6.02)
+ (3, 2, 1, 3), (−1, 3, 4, 0) (C/K = 8.53)
+ (4, 0, 1, 3) (C/K = 8.28, ZF)
√
2-swap +r0 , 3r0 , 2r0 (C/K = 11.18)
Dead-center (3, 3, 0, 2) (C/K = 10.96)

Paper organization. Section 2 establishes the reduction to periodic sets and proves the MultiProbe Shared-Congruence and Bochner–Bessel Quadratic Duality Theorem (together with the
3-colorable pure-probe 2/3 barrier). Section 3 analyzes the algebraic geometry of Λ = Z[ω] + Z[ω]η,
proves the global classification of its 18 unit vectors and three-rung short-distance resonance ladder,
and establishes the exact alternating-strip spectral-lock criterion. Section 4 introduces our O(m2m )
matrix-free Zeta/Möbius SOS-DP smooth-dual homotopy solver. Section 5 details the exact two-layer
verification architecture (Lean 4.36.0 + AST-audited zero-float Python), and Section 6 records the
complete explicit coordinates, forbidden triangles, singleton weights, and spectral pair weights of
DC .
P21

2

Multi-Probe Congruence and Bochner–Bessel Duality

2.1

Reduction to Periodic Measurable Sets

We begin with the standard reduction from arbitrary measurable subsets of R2 to lattice-periodic
measurable sets (cf. [3, Lemma 4.2], [1]).
Lemma 2.1 (Periodic Reduction). For every measurable unit-equilateral-triangle-free set E ⊂ R2
and every ε > 0, there exists a square-lattice-periodic measurable unit-equilateral-triangle-free set
e ⊂ R2 of period T > 2 whose mean density d(E)
e := T −2 |E
e ∩ [0, T )2 | satisfies d(E)
e ≥ d∗ (E) − ε.
E
Proof. Fix ε > 0. By (1), choose L > max(4, 16/ε) and u ∈ R2 such that |E ∩ (u + [0, L]2 )| ≥
(d∗ (E) − ε/2)L2 . Let Qin := u + [1, L − 1]2 and set E0 := E ∩ Qin . Removing the boundary collar of
width 1 loses at most 4L in area, so |E0 | ≥ (d∗ (E) − ε/2)L2 − 4L ≥ (d∗ (E) − ε)L2 since 4/L < ε/4.
e := E0 + LZ2 . Distinct translates Qin + Lk (k ∈ Z2 ) are separated by
Define the LZ2 -periodic set E
Euclidean distance at least 2. Since any unit equilateral triangle has diameter 1 < 2, all three vertices
e must lie inside a single translate of E0 , which is impossible
of any unit equilateral triangle in E
e = |E0 |/L2 ≥ d∗ (E) − ε.
because E0 ⊂ E avoids unit equilateral triangles. Finally, d(E)

2.2

Haar Averaging and Radial Autocorrelation

Let E ⊂ R2 be T Z2 -periodic, measurable, and unit-equilateral-triangle-free, with indicator F = 1E
on the
torus T2T = R2 /T Z2 equipped with normalized Haar probability measure λ and density
R
d = T2 F dλ. Let O(2) carry its normalized Haar probability measure σ. For any finite configuration
T
U ⊂ R2 , define its E(2)-averaged inclusion probability
pE (U ) :=

Z

Z

Y

O(2) T2T x∈U

F (y + Rx) dλ(y) dσ(R).

3

(5)


By right-invariance of σ on O(2) and translation-invariance of λ on T2T , pE (U ) = pE (U ′ ) whenever
U ′ = R0 U + v is Euclidean-congruent to U (U ∼
= U ′ ). In particular:
• For every singleton {x}, pE ({x}) = d.
• For every pair {x, y} at Euclidean distance r = ∥x − y∥ > 0, pE ({x, y}) =: f (r) depends only on
r.
• For every U containing a unit equilateral triangle, pE (U ) = 0.
Expanding F ∈ L2 (T2T ) in Fourier series F (y) = ξ∈T −1 Z2 Fb (ξ) e2πiξ·y gives Fb (0) = d and
R
P
P
Parseval’s identity ξ |Fb (ξ)|2 = ∥F ∥22 = d. Since ξ |Fb (ξ)|2 < ∞, the autocorrelation T2 F (y)F (y +
P

T

v) dλ(y) = ξ |Fb (ξ)|2 e2πiξ·v converges absolutely and uniformly in v. Averaging v = R(re1 ) over
R ∈ O(2) yields the Bochner–Bessel representation
P

f (r) = d2 +

X

|Fb (ξ)|2 J0 (2π∥ξ∥r),

X

ξ̸=0
1
where J0 (z) = 2π

2.3

|Fb (ξ)|2 = d − d2 ,

(6)

ξ̸=0

R 2π iz cos θ
e
dθ is the Bessel function of the first kind of order zero.
0

Multi-Probe Shared-Congruence and Bochner–Bessel Duality

Let P1 , . . . , PK ⊂ R2 be a finite ensemble of probes with forbidden unit-equilateral-triangle hypergraphs Tk = {{x, y, z} ⊂ Pk : ∥x − y∥ = ∥x − z∥ = ∥y − z∥ = 1} and admissible (triangle-free) subset
families Ik = {S ⊆ Pk : T ̸⊆ S ∀T ∈ Tk }. Let 0 < r1 < · · · < rL enumerate all distinct nonzero pair
distances occurring within the probes P1 , . . . , PK .
Theorem 2.2 (Multi-Probe Congruence and Bochner–Bessel Quadratic Duality). For each probe
(k)
k ∈ {1, . . . , K}, assign real weights cU ∈ R to subsets U ⊆ Pk (|U | ≥ 1) such that:
(i) Cross-probe zero-sum congruence cancellation: For every Euclidean congruence class C of
subsets of size |U | ≥ 3,
K X
X

(k)

cU

= 0.

k=1 U ⊆Pk
U ∈C

(ii) Combinatorial ceilings: For each k ∈ {1, . . . , K},
Mk∗ := max
S∈Ik

X (k)

Msum :=

cU ,

U ⊆S

(iii) Bessel spectral positivity: Let Ksing :=

Mk∗ .

k=1

PK

k=1

Suppose w0 ∈ R satisfies
Fw (ρ) := w0 +

K
X

L
X

PK P
(k)
(k)
{u,v}⊆Pk c{u,v} .
v∈Pk c{v} and Wℓ :=
k=1
∥u−v∥=rℓ

P

Wℓ J0 (ρrℓ ) ≥ 0

∀ ρ > 0.

(7)

ℓ=1

Set C := Fw (0) = w0 + L
ℓ=1 Wℓ (note C ≥ 0 by continuity of J0 at 0). Then every periodic
measurable unit-equilateral-triangle-free set E ⊂ R2 of density d satisfies
P

C d2 + (Ksing − w0 ) d ≤ Msum .

(8)

Moreover, if p/q ∈ Q>0 satisfies C ≥ 0, 2Cp+(Ksing −w0 )q ≥ 0, and Cp2 +(Ksing −w0 )pq > Msum q 2 ,
then m∆ (R2 ) ≤ p/q.
4


Proof. For each (y, R) ∈ T2T ×O(2) and each k, the random hit set Sk (y, R) := {x ∈ Pk : y +Rx ∈ E}
P
(k)
belongs to Ik , so U ⊆Sk (y,R) cU ≤ Mk∗ . Integrating over T2T × O(2) and summing over k = 1, . . . , K
yields
K X
X

K
X

(k)

cU pE (U ) ≤

k=1 U ⊆Pk

Mk∗ = Msum .

k=1

By hypothesis (i) and E(2)-invariance of pE (·), all terms with |U | ≥ 3 cancel identically, leaving
Ksing d +

L
X

Wℓ f (rℓ ) ≤ Msum .

(9)

ℓ=1

Substituting (6) into (9) and using
L
X
ℓ=1

Wℓ f (rℓ ) =

ξ̸=0 |F (ξ)|

P

L
X

b

2 = d − d2 together with (7):


Wℓ d2 +

ℓ=1

X
ξ̸=0

= (C − w0 )d2 +

X

|Fb (ξ)|2

L
X

Wℓ J0 (2π∥ξ∥rℓ )

ℓ=1

|Fb (ξ)|2 Fw (2π∥ξ∥) − w0


ξ̸=0

≥ (C − w0 )d − w0 (d − d2 ) = C d2 − w0 d.
2

Adding Ksing d gives (8). For the clearing statement, g(x) := Cx2 + (Ksing − w0 )x is convex (C ≥ 0)
with g ′ (p/q) = (2Cp + (Ksing − w0 )q)/q ≥ 0, so g is nondecreasing on [p/q, ∞). Since g(p/q) > Msum ,
no periodic triangle-free set can have density d ≥ p/q. Passing to arbitrary measurable sets via
Lemma 2.1 yields m∆ (R2 ) ≤ p/q.
Remark 2.3 (Additive complexity of multi-probe coupling). In Theorem 2.2, the combinatorial
ceilings Mk∗ are evaluated independently S
on each probe Pk , so complexity scales additively as
PK
| Pk |
, while cross-probe congruence classes and radial J0
k=1 |Ik | rather than multiplicatively as 2
modes couple all probes globally.
Proposition 2.4 (Pure 3-Colorable Probe Barrier). Let P ⊂ R2 be any finite probe whose unittriangle hypergraph (P, T ) is properly 3-colorable (for example, any finite subset of the triangular
lattice Z[ω]). Then any pure combinatorial bound (without Fourier coupling, i.e., Wℓ = 0 for all ℓ)
yields at best 2/3.
Proof. Let χ : P → {0, 1, 2} be a proper 3-coloring (no unit triangle is monochromatic). Consider
the uniform distribution assigning probability 1/3 to each of the three color-complements Sc = {v ∈
P : χ(v) ̸= c} (c ∈ {0, 1, 2}). Every Sc avoids every unit triangle (since any triangle contains all
three colors, hence omits at least one vertex in Sc ), and every vertex belongs to exactly two of the
three sets Sc , achieving uniform marginal density 2/3. Both steps are formally verified in Lean 4.36.0
(three_colorable_pure_barrier, three_colorable_avoids_tri).

3

Algebraic Geometry of Λ = Z[ω] + Z[ω]η and Spectral Locking

3.1

Exact Norm Arithmetic and Global Classification of the 18 Unit Vectors

Represent an element z = a + bω + cη + eωη of the rank-4 Z-module Λ := Z[ω] + Z[ω]η by
the integer quadruple (a, b, c, e) ∈ Z4 . (Note that Λ is√a Z[ω]-module rather
than a subring of
√
√
1+i 3
5+i 11
2
C, since η = (7 + 5i 11)/18 ∈
/ Λ.) Using ω =
and η =
, direct expansion of
2
6
144 |z|2 = 144 (Re z)2 + 144 (Im z)2 yields the exact identity (cf. [8]):
√

144 |a + bω + cη + eωη|2 = A2 + 33e2 + 3D2 + 11G2 + 2(DG − Ae) 33,
(10)
√
where A = 12a + 6b + 10c + 5e, D = 6b + 5e, and G = 2c + e. Because 33 ∈
/ Q, two points p, q ∈ Λ
lie at unit Euclidean distance if and only if norm2 (p − q) = (144, 0), a purely integer equality.
5


Proposition 3.1 (Global Classification of Unit Vectors in Λ). Every element z = (a, b, c, e) ∈ Λ with
|z| = 1 satisfies |a|, |b|, |c|, |e| ≤ 2. Consequently, Λ contains exactly 18 unit vectors, partitioning
into three interlocking regular hexagons of six unit vectors each at angles 0◦ , θ0 /2 ≈ 16.7787◦ , and
θ0 := arccos(5/6) ≈ 33.5573◦ (mod 60◦ ).
Proof. If |z| = 1, then by (10) we have A2 + 33e2 + 3D2 + 11G2 = 144. Immediately 33e2 ≤ 144 =⇒
|e| ≤ 2, 11G2 ≤ 144 =⇒ |G| ≤ 3, and 3D2 ≤ 144 =⇒ |D| ≤ 6. From G = 2c + e we get
2|c| ≤ |G| + |e| ≤ 5 =⇒ |c| ≤ 2; from D = 6b + 5e we get 6|b| ≤ |D| + 5|e| ≤ 16 =⇒ |b| ≤ 2.
Finally, the exact identity 12a = A − D − 5G + 5e together with Cauchy–Schwarz gives
(12a)2 = (A − D − 5G + 5e)2 ≤


1442
1 25 25  2
144
· 144 =
,
1+ + +
A + 3D2 + 11G2 + 33e2 =
3 11 33
33
33

whence 33a2 ≤ 144 and therefore |a| ≤ 2. (This integer coordinate bound is also proved formally
in Lean 4.36.0 as unit_vector_coord_bounds.) Exhaustive verification over [−2, 2]4 confirms that
exactly 18 quadruples satisfy norm2 (z) = (144, 0):
1. 0◦ (mod 60◦ ): ±1, ±ω, ±(ω − 1) (standard triangular lattice Z[ω]);
2. θ0 = arccos(5/6) ≈ 33.5573◦ (mod 60◦ ): ±η, ±ωη, ±(ω − 1)η (the Moser-spindle rotation);

√
◦ (mod 60◦ ): ±(1 + ω)(1 − η) and its 60◦ rotations, arising from |1 − η| = 1/ 3
3. θ0 /2 ≈ 16.7787√
and |1 + ω| = 3.

3.2

Exact Strip-Harmonic Spectral-Lock Criterion and the Short-Distance Resonance Ladder

To understand the spectral structure of Bochner–Bessel dual certificates, we compute the exact
radial autocorrelation of the conjectured d = 1/2 alternating-strip extremizer [5].
Proposition√3.2 (Alternating-Strip
Slack √
Identity and Spectral-Lock Criterion). Let Estrip :=
√ 
S
1
2 be the
[k
3,
(k
+
)
3)
⊂
R
3-periodic alternating-strip set of density 1/2. Its
R
×
k∈Z
2
E(2)-averaged radial autocorrelation is
∞
J0 ρstrip
1
2 X
m r
fstrip (r) = + 2
,
4 π m=1 (2m − 1)2


ρstrip
:=
m

2π(2m − 1)
√
.
3

(11)

Consequently, every valid Bochner–Bessel dual certificate (Ksing , W, w0 , Msum ) satisfying hypotheses (i)–(iii) of Theorem 2.2 obeys the exact identity
Msum −

C

4

+

L
∞
h
K
i
X
Ksing − w0 
2 X
Fw (ρstrip
sing
m )
Wℓ fstrip (rℓ ) + 2
= Msum −
+
,
2
2
π m=1 (2m − 1)2
ℓ=1

(12)

where both terms on the right-hand side are nonnegative. Writing g(d) := Cd2 + (Ksing − w0 )d and
letting dub ≥ 1/2 satisfy g(dub ) = Msum with g ′ (dub ) = 2Cdub + Ksing − w0 > 0, convexity of g
(C ≥ 0) yields the unconditional slope-normalized bound
∞
2 X
Fw (ρstrip
1
m )
≤ dub − .
2
′
2
π m=1 g (dub ) (2m − 1)
2

(13)

′
In particular, whenever dub → 1/2 along a sequence of certificates, Fw (ρstrip
m )/g (dub ) → 0 uncondistrip
tionally (and Fw (ρm )/Ksing → 0 whenever C/Ksing stays bounded) at√every odd strip harmonic
ρstrip
∈ {3.6276, 10.8828, 18.1380, . . . }, whereas even harmonics 4πk/ 3 carry zero spectral mass
m
in Estrip .

6


√
Proof. The one-dimensional indicator g0 (y) = 1[0,√3/2) (y mod 3) has mean gb0 (0) = 1/2, zero even
1
Fourier coefficients gb0 (2k) = 0 (k =
̸ 0), and odd Fourier coefficients |gb0 (±(2m − 1))|2 = π2 (2m−1)
2
√
at wavevectors of Euclidean norm (2m − 1)/ 3. Summing positive and negative odd modes
in (6) yields (11). Since Estrip avoids unit equilateral triangles, inequality (9) at d = 1/2 gives
P
2 P∞
−2 = 1
Msum − 21 Ksing − L
m=1 (2m − 1)
ℓ=1 Wℓ fstrip (rℓ ) ≥ 0. Substituting (11) and noting π 2
4
P
together with ℓ Wℓ = C − w0 yields
∞
∞
C − w0
2 X
Fw (ρstrip
C
w0
2 X
Fw (ρstrip
m ) − w0
m )
Wℓ fstrip (rℓ ) =
+ 2
=
−
+
,
2
2
4
π m=1 (2m − 1)
4
2
π m=1 (2m − 1)2
ℓ=1

L
X

which rearranges directly to (12). Because Fw ≥ 0, every summand on the right-hand side of (12) is
nonnegative. Moreover, since C ≥ 0, g is convex on [1/2, dub ], so Msum − g(1/2) = g(dub ) − g(1/2) ≤
g ′ (dub ) (dub − 1/2). Dividing (12) by g ′ (dub ) > 0 gives (13); since g ′ (dub )/Ksing ≤ 2dub (C/Ksing ) + 1,
boundedness of C/Ksing also forces Fw (ρstrip
m )/Ksing → 0.
Diagnostic inspection of Röhrig’s 18-point certificate [8] (d ≤ 0.554087∗ ) through the lens of
Proposition 3.2 explains both its strength and its bottleneck:
1. Pure congruence saturation: Without Fourier coupling (Wℓ = 0), the 18-point probe still achieves
only 9/16 = 0.5625 (matching [3]); its entire −0.00841 improvement arises from coupling its 20
pair distances to J0 .
2. Degenerate linear regime and spurious even-harmonic lock: Normalizing by Ksing = 107,284,231,
P
the 18-point certificate satisfies w0 /Ksing = 0.067899 and ℓ Wℓ /Ksing = −0.067897, so
C/Ksing ≈ 0. Its spectral filter Fw (ρ) has near-zeros not only near the required odd strip
harmonics (ρ ≈ 3.55,
√ 3.87, 10.71, 16.73) but also a tight pin at the spurious even harmonic
ρ = 7.2339 ≈ 4π/ 3.
To lift this spurious even harmonic while preserving dense congruence overlap, we exploit sub-unit
distances inside Λ that phase-shift J0 (ρr) relative to J0 (ρ). Taking the difference of two unit vectors
separated by the half-angle θ0 /2 ≈ 16.78◦ , namely v1 := (0, 1, 0, 0) − (−2, 1, 2, −1) = (2, 0, −2, 1),
yields a three-rung algebraic short-distance ladder (Lean 4.36.0: short_resonance_ladder):
v1 = (2, 0, −2, 1) =⇒ norm2 (v1 ) = (288, −48),
(1 + ω)v1 = (2, 2, −3, 0) =⇒ norm2 = (864, −144),
2v1 = (4, 0, −4, 2) =⇒ norm2 = (1152, −192),

√

r0 =

q

2−

3 r0 =

q

6−

2r0 =

q

√

33
3 ≈ 0.291798,

(14)

√
33 ≈ 0.505408,

(15)

√
8 − 4 333 ≈ 0.583595.

(16)

Röhrig’s 18-point probe contains only the first rung r0 ≈ 0.29180. Appending three interlocking
DC (using 1-based vertex numbering
core vertices in Λ produces our primary 21-point probe P21
matching Table 2):
• v19 = (3, 2, 1, 3): adds unit equilateral triangle {13, 14, 19} and +2,431 congruence terms
(d ≤ 0.553988 at 19 points).
• v20 = (−1, 3, 4, 0): lies within Euclidean distance 2.274 √
of every vertex of P19 , adds unit
equilateral triangle {3, 17, 20}, and activates the second rungq 3 r0 ≈ 0.505408 (carrying spectral
√
weight W2 /Ksing = +1.463) plus the near-unit distance 9.5 − 1.5 33 ≈ 0.939764, raising
C/Ksing from 2.31 to 8.53 and reducing the bound to 0.553082 at 20 points.
√
• v21 = (3, 3, 0, 2): an interior central vertex lying within Euclidean distance 3 ≈ 1.732 of all
20 remaining vertices. It adds unit equilateral triangle {9, 14, 21}, five short pairs below 0.6,
and activates the third rung 2r0 ≈ 0.583595, raising C/Ksing to 10.96 and driving the certified
bound to 0.552712 (Figure 1).

7


(a) 21-Point Probe

P

DC

21

(b) Spectral Pair Weights (

(16 unit triangles, 26 pair distances)
17

4

9

1.0

5

18

14

11

ℓ /K
W

8

13 21
16

y

15

7

Normalized pair weight

0.0

3

6

20

2

−0.5

5
12

−1.0
−1.5

r0

√

≈

2 r0

−1.5

Czifra et al. (14 pts) 1
Röhrig ext. (4 pts)
10 resonant core (3 pts)
New

0.292

3 r0

≈

≈

0.505

0.584

−1.0

−0.5

0.0

4

sing

19

0.5

0.5

3
2

√

1

3 r0

r0

0
2r0

−1

1.0

)

C/K = 10.96

r = 1

1.5

0.5

x

1.0

1.5

2.0

Pair distance ℓ

2.5

3.0

3.5

r

DC ⊂ Λ showing the 14 Czifra et al. vertices
Figure 1: (a) Euclidean layout of our 21-point probe P21
(blue circles), 4 Röhrig extension vertices (gray diamonds), and our 3 resonant core vertices (red
stars: v19 , v20 , v21 ), together with all
√ 16 forbidden unit equilateral triangles and the three-rung
short-distance resonance ladder (r0 , 3 r0 , 2r0 ). (b) Normalized exact integer spectral pair weights
Wℓ /Ksing across all 26 pair distances (C/Ksing = 10.96).

As shown in Figure 2, this strongly quadratic Bochner
√ mode
√ (C/K√sing = 10.96) preserves the
required near-zeros √
near the odd strip harmonics 2π/ 3, 6π/ 3, 10π/ 3 while lifting the spurious
even harmonic 4π/ 3 ≈ 7.255 strictly off zero and compressing the analytic Watson tail cutoff to
ρmax = 273.

4

Matrix-Free Zeta/Möbius SOS-DP Smooth-Dual Homotopy

A central computational obstacle to advancing beyond 18 points is LP matrix fill-in: an 18-point
probe already has 88,830 admissible subsets and ≈ 2,100 dense congruence equality constraints
(∼ 15 × 106 nonzeros), while a 21-point probe has 559,888 admissible subsets and 6,940 active
congruence classes. Standard simplex and interior-point factorizations stall on dense basis fill-in.
We bypass linear-algebraic factorization altogether by optimizing the unconstrained smooth
dual of Theorem 2.2 via Fast Zeta/Möbius transforms (Sum-Over-Subsets dynamic programming).
Observe first that in (8), the spectral floor w0 is eliminated analytically: for any pair-weight vector
W = (W1 , . . . , WL ), the sharpest valid choice is
w0∗ (W ) = − inf

L
X

ρ≥0

Wℓ J0 (ρrℓ ).

ℓ=1

1
Parameterizing singletons symmetrically as ai = nsing
+ (zi − z̄) (enforcing Ksing ≡ 1 identically)
P
and congruence-class weights symmetrically as cq = zq − z̄C (enforcing q∈C cq ≡ 0 identically), the
smooth log-sum-exp dual objective at inverse temperature β > 0 and tangent density d0 is

Φβ (y) =

K
X
1
k=1

β

log

X

exp β pk (S; y) − d0 −


S∈Ik

L
X
ℓ=1


Wℓ d20 +

R
X

d0 − d20
log
exp −β F0 (ρj ; y) ,
β
j=0

(17)

where F0 (ρj ; y) = ℓ Wℓ J0 (ρj rℓ ) and ρ0 = 0.
P
(k)
For each probe k of size m, the exact polynomial table pk (S) = U ⊆S wU across all 2m
subsets is computed by the forward Zeta transform in O(m2m ) additions, and the exact gradient
P

8


(a) Low-Frequency Spectral Filter vs. Strip Harmonics
C K

C K

2π

4π

√3

Fw

d

6π

√3

K

w

√3

8

(ρ)/ sing

Watson lower envelope 0 − τ/√ ρ
Analytic tail ρmax = 273

2.0

d

(ρ)/ sing

1.5
K

6

Fw

Fw

K

Spectral filter (ρ)/ sing

10

(b) Certified Positivity & Analytic Watson Tail

( / = 10.96, ≤ 0.552708)
Röhrig 18pt (×10, / = 0, ≤ 0.554087)
DC
21

P

4

1.0
0.5

2
0
0.0

0.0
2.5

5.0

7.5

10.0

12.5

Radial frequency ρ

15.0

17.5

20.0

50

100

150

200

Radial frequency ρ

250

300

DC
Figure 2: (a) Comparison of the low-frequency Bochner–Bessel spectral filter Fw (ρ)/Ksing for P21
(C/K = 10.96, solid blue; legend reports the continuous SOS-DP dual optimum 0.552708 prior
to exact integer rounding to the certified bound 0.552712) vs. Röhrig’s 18-point linear certificate
(C/K√= 0, scaled ×10, dashed red). Vertical dotted lines mark the alternating-strip
harmonics
√
2πk/ 3; the short-distance resonance ladder lifts the second strip harmonic 4π/ 3 ≈ 7.26 strictly
off zero. (b) Mid-to-high frequency behavior of Fw (ρ)/Ksing and its exact Watson lower envelope
√
w0 − τ / ρ, certified strictly positive for all ρ ≥ ρmax = 273.

(k)

∂Φβ /∂wU = S∈Ik , S⊇U qk (S) (where qk is the Gibbs distribution on Ik ) across all 2m subsets
is computed simultaneously by the reverse-Zeta (superset-sum) transform in O(m2m ) additions,
independent of how many congruence classes or subset sizes are included. Compiled as singlethreaded AVX2 C (avoiding Linux CFS cgroup OpenMP spin-wait contention), one complete
forward+softmax+backward pass takes 0.26 ms (m = 14), 5.56 ms (m = 18), 36.1 ms (m = 20),
and 110 ms (m = 21). Running box-bounded L-BFGS-B across an increasing homotopy schedule
β ∈ {80, 400, 2000, 10000, 40000} with Newton updates d0 ← drig (y) yields clean, low-norm dual
certificates ready for exact integer rounding. Figure 3 tracks the resulting progression of bounds
across our probes.

5

P

Two-Layer Exact Verification: Lean 4.36.0 and Zero-Float Certification

To make both the algebraic reasoning and the certificate computations independently auditable
without floating-point rounding, we organize the verification into two cleanly demarcated layers.

5.1

Layer 1: Standalone Pure-Init Lean 4.36.0 Formalization (Finite & Algebraic
Core)

The file C100Equilateral.lean (audited by AuditAxioms.lean) compiles in standalone
Lean 4.36.0 with zero Mathlib dependencies, -DwarningAsError=true, zero sorryAx, zero
Lean.ofReduceBool, and zero Lean.trustCompiler. Measure-theoretic averaging, the
Fourier–Bessel expansion (6), and the classical analytic Bessel estimates (Watson’s envelope, Hankel
remainders, and the Jacobi–Anger Parseval identity) are proved in Sections 2 and 5 rather than
formalized in Lean. All 23 public Lean theorems verify the finite algebraic, combinatorial, and
integer-arithmetic skeleton using only the standard Lean axioms (propext, Classical.choice,
Quot.sound, or no axioms):
• Algebra of Λ: norm2_neg, dist2_symm, dist2_trans, norm2_rat_nonneg, unit_vector_coord_bounds
(proving |a|, |b|, |c|, |e| ≤ 2 for every unit vector in Λ), unitVectors18_len, unitVectors18_all_unit,
and short_resonance_ladder (verifying (14)–(16)).

9


(a) Full Historical Progression on C

0.625

0.550

(b) 2026 Frontier Zoom (Zero-Float Certified)
Prior record 0.554087*

0.562500

0.562
)

0.6435
0.6250

0.600
0.575

0.564

(EGMRSS 1973)

2

0.650

0.6667

1/2

(

0.675

100

Conjectured optimum

Upper bound on mΔ ℝ

(

Certified upper bound on mΔ ℝ

2

)

0.700

0.5625

0.554087

0.552900

0.552712

0.525
0.500

0.560
0.558
0.556
0.554

0.554087 0.553988
0.553082 0.552900

0.552712

0.552
Elementary CSOSV 2022CDMVZ 2026CDMVZ 2026Röhrig Dec 7 This work This work
(3 pts) (Lovász ϑ) (Moser 8 pts) (14 pts) (18 pts, C ) P
P (ZF)
= 0

Swap2

DC

20

21

CDMVZ 14ptRöhrig 18pt P
(9/16)
(Dec 7)
(19pt)
nd3

19

P

B

(20pt)
20

P

Swap2

P

DC

(20pt, ZF) (21pt, ZF)
20

21

Figure 3: (a) Complete historical progression of upper bounds on C100 = m∆ (R2 ) from the elementary
DC bound 0.552712, against the conjectured 1/2 alternating2/3 bound to our zero-float certified P21
strip lower bound [5]. (b) Zoomed view of the 2026 frontier showing the systematic drop from
9/16 = 0.5625 [3] and 0.554087∗ [8] across our resonant probe hierarchy.
• Discrete algebraic duality and structural barrier: congruence_class_cancels,
bochner_quadratic_master (exact scaled-integer algebraic deduction of (8) from finite mode positivity
and Parseval balance), quadratic_clearing_contradiction (monotone convex clearing),
three_colorable_pure_barrier, and three_colorable_avoids_tri (Proposition 2.4).
• Discrete interval-soundness inequalities: parseval_j1_lipschitz_sound (proving
a2 + 2b2 ≤ S 2 =⇒ 16b2 < 9S 2 ), lipschitz_interval_sound, and isqrt_enclosure_sound.
• Probe geometry and integer clearings: p21DeadCenter_len, p21DeadCenter_tris_len,
p21DeadCenter_pairwise_distinct, p21DeadCenter_all_16_unit_tris,
p21DeadCenter_contains_resonance_ladder, p21_deadcenter_clearing_552712, and
p20_swap2_clearing_552900 (all checked by kernel reduction by decide).

5.2

Layer 2: AST-Audited Pure-Stdlib Zero-Float Python Verifier

Because checking 6,940 explicit congruence bijections, the 559,888-subset combinatorial ceiling, and
14,884 adaptive Bessel intervals directly inside the Lean kernel would require large kernel-reduction
proofs, those finite certificate checks are performed by verify_zero_float.py, a standalone purestdlib Python 3 script audited by test_verify.py to contain zero floating-point literals, zero
float()/math.sqrt/cos/sin calls, and zero third-party imports (AST = (0, 0, [])). All arithmetic uses exact arbitrary-precision Python integers at fixed-point scale S = 1022 with rigorous
outward floor/ceiling rounding:
1. Algebraic geometry & unit triangles: Recomputes norm2 (pi − pj ) for all m
2 pairs and
confirms exact distinctness and the exact list of 16 forbidden unit equilateral triangles.


2. Exact zero-sum congruence bijections: For each of the 6,940 active congruence classes
(16,782 subset terms, sizes 3 through 6), verifies that the integer weights sum identically to 0
and that the explicitly stored vertex alignment preserves the exact integer pair norm2 (pa − pb )
on every pair of vertices (certifying Euclidean congruence in E(2)).
3. Pure-integer combinatorial ceiling: Evaluates Msum = maxS∈I(P DC ) p(S) = 33,213,065
21
across all 559,888 admissible subsets via exact integer SOS-DP.
√
4. Self-contained enclosures of π, 33, and rℓ : Computes [π, π] to 20+ digits from Machin’s
alternating series π = 16 arctan(1/5) − 4 arctan(1/239), computes [s33 , s33 ] via math.isqrt
checked by squaring s233 ≤ 33S 2 ≤ s233 , and encloses every rℓ ∈ [rℓ , rℓ ] via integer squaring.
5. Unconditional positivity of Fw (ρ) on all [0, ∞):
10


• Analytic tail (ρ ≥ ρmax ): By Nicholson’s integral formula, x J0 (x)2 + Y0 (x)2 increases
strictly to p
2/π on (0, ∞) [11, §13.74, p. 447] (see also [7]), yielding the unconditional envelope
|J0 (x)| < 2/(πx) for all x > 0. Using this bound, the verifier confirms via exact integer
squaring that
s
26
X
2
< w0
|Wℓ |
π
r
ρ
max
ℓ
ℓ=1


Swap2
DC (and ρ
at ρmax = 273 for P21
).
max = 282 for P20
• Compact regime (ρ ∈ [0, ρmax ]): For x ≤ 25, encloses J0 (x) using its alternating power series
P
(−1)k (x/2)2k
J0 (x) = ∞
truncated once k > x/2 + 2 with remainder strictly bounded by
k=0
(k!)2
the first neglected term. For x ≥ 24, encloses J0 (x) using Hankel’s asymptotic expansion [11,
§7.31], [4, 10.17.3 & 10.17.13]:

J0 (x) =

r


2 
P0 (x) cos x − π4 − Q0 (x) sin x − π4 ,
πx

where the DLMF coefficients at ν = 0 are am (0) = (−1)m bm with positive constants bm :=
P
((2m − 1)!!)2 /(m! 8m ) (b0 = 1, b1 = 1/8, b2 = 9/128, . . . ), so P0 (x) = 3k=0 (−1)k b2k x−2k +
P
1
75
R4P (x) and −Q0 (x) = 3k=0 (−1)k b2k+1 x−(2k+1) + R4Q (x) (beginning + 8x
− 1024x
3 + · · · ).
By Watson’s remainder theorem [11, §7.31], each remainder has the same sign as and
magnitude at most the first neglected term, giving R4P (x) ∈ [0, b8 x−8 ] and R4Q (x) ∈ [0, b9 x−9 ]
unconditionally for all x > 0. Range-reduced cos / sin are enclosed by alternating Taylor series,
′
and
√ interval half-widths δ are propagated using our 1-line Parseval bound |J0 (x)| = |J1 (x)| ≤
1/ 2 < 3/4. Overlap consistency between the power-series and Hankel enclosures at x ∈
{24, 25, 26} is independently unit-tested to < 10−9 in test_verify.py. Adaptive bisection
DC , SHA-256 4b2f81bd75389779...) and
certifies Fw (ρ) > 0 on [0, 273] in 14,884 boxes (P21
Swap2
on [0, 282] in 12,367 boxes (P20
, SHA-256 4b11f49edb40e2ba...).
DC (K
6. Exact integer quadratic clearing: For P21
sing = 9,999,999, w0 = 10,493,067, C =
109,612,611, Msum = 33,213,065, p = 552,712, q = 1,000,000), confirms

Cp2 + (Ksing − w0 ) pq − Msum q 2 = 27,762,834,798,784 > 0,
and 2Cp + (Ksing − w0 )q = 120,675,342,902,064 > 0, completing the proof of Theorem 1.1. For
Swap2
P20
(Ksing = 10,000,000, w0 = 10,273,070, C = 111,789,930, Msum = 34,022,942, p = 552,900,
q = 1,000,000), confirms Cp2 + (Ksing − w0 )pq − Msum q 2 = 81,452,011,300,000 > 0, completing
Theorem 1.2.

6

Explicit Certificate Specification

Tables 2 and 3 record the complete vertex coordinates, singleton weights, forbidden unit equiDC . The full JSON certificates
lateral triangles, and exact pair-distance spectral weights of P21
(containing all 6,940 and 7,417 zero-sum congruence classes with explicit vertex alignments),
verify_zero_float.py, test_verify.py, and C100Equilateral.lean are archived in the public
MIT repository https://github.com/lluiseriksson/equilateral-triangle-density-c100.

7

Discussion and Open Directions

Our results demonstrate that the main barrier to closing the gap between 9/16 and 1/2 on m∆ (R2 )
is not merely probe cardinality, √
but spectral richness at sub-unit scales: activating the three-rung
algebraic resonance ladder (r0 , 3 r0 , 2r0 ) in Λ shifts the optimal Bochner–Bessel dual from the
degenerate linear regime√(C = 0) into a strongly quadratic regime (C/K ≈ 11) and lifts the spurious
even strip harmonic 4π/ 3 identified by Proposition 3.2. Two natural next steps emerge for pushing
m∆ (R2 ) below 0.55:
11


DC (K
Table 2: Exact coordinates (a, b, c, e) ∈ Λ and integer singleton weights ai of P21
sing = 9,999,999).
Vertices 1–14 reproduce [3, Table 2], 15–18 are Röhrig’s extension [8], and 19–21 are our resonant
core vertices. The 16 forbidden unit equilateral triangles (1-indexed) are: {1, 5, 10}, {1, 5, 16},
{3, 4, 17}, {3, 5, 11}, {3, 5, 16}, {3, 17, 20}, {5, 6, 7}, {5, 10, 12}, {5, 11, 12}, {6, 7, 9}, {7, 8, 18},
{7, 9, 18}, {9, 14, 21}, {12, 13, 15}, {13, 14, 15}, {13, 14, 19}.

i

(a, b, c, e)

ai

i

(a, b, c, e)

ai

i

(a, b, c, e)

ai

1
2
3
4
5
6
7

(3, 3, 1, 0)
(2, 4, 1, 0)
(0, 3, 4, 0)
(0, 4, 4, 0)
(2, 2, 2, 1)
(1, 3, 2, 1)
(2, 3, 2, 1)

+1,793,990
−1,759,816
+258,076
+1,423,900
−544,150
+4,059,196
+3,085,300

8
9
10
11
12
13
14

(3, 3, 2, 1)
(1, 4, 2, 1)
(4, 1, 0, 2)
(1, 1, 3, 2)
(3, 0, 1, 3)
(3, 1, 1, 3)
(2, 2, 1, 3)

−1,027,301
+2,738,907
+2,161,507
+1,359,245
+779,106
−93,923
−503,525

15
16
17
18
19
20
21

(2, 1, 1, 3)
(1, 4, 3, −1)
(−1, 4, 4, 0)
(2, 4, 2, 1)
(3, 2, 1, 3)
(−1, 3, 4, 0)
(3, 3, 0, 2)

+2,015,967
−27,086
+281,407
+1,127,438
−1,419,531
−2,454,864
−3,253,844

√
Table 3: All 26 exact algebraic squared distances 144rℓ2 = rat + irr 33 and integer spectral pair
DC (w = 10,493,067, P W = 99,119,544, C = 109,612,611, M
weights Wℓ of P21
0
sum = 33,213,065,
ℓ
ρmax = 273, SHA-256 prefix 4b2f81bd75389779). Rows 1–3 are the three-rung short-distance
resonance ladder.
ℓ

rat

irr

rℓ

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

288
864
1152
216
504
1368
144
720
360
648
576
864
216

−48
−144
−192
−24
−72
−216
0
−96
−24
−72
−48
−96
+24

0.291798
0.505408
0.583595
0.736595
0.792287
0.939764
1.000000
1.081800
1.242004
1.275821
1.444003
1.473191
1.567618

Wℓ

ℓ

rat

irr

rℓ

+9,577,783
+14,625,396
−3,038,298
−3,612,925
+6,499,033
−1,136,637
+50,394,071
−15,873,890
+1,898,273
+28,420,562
+11,708,748
+2,476,351
−1,059,001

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
26

432
360
1224
288
576
864
720
1296
576
504
648
864
720

0
+24
−120
+48
0
−48
0
−96
+48
+72
+72
+48
+96

1.732051
1.859416
1.926879
1.978599
2.000000
2.021174
2.236068
2.273828
2.432047
2.524338
2.715195
2.813335
2.971483

12

Wℓ
−1,880,202
−7,456,852
+1,869,166
−14,651,770
+10,944,231
+5,025,643
+12,907,600
+10,603
+2,788,865
−2,978,792
−5,869,727
−5,220,268
+2,751,581


1. Higher-order algebraic modules and multi-patch coverings: Coupling overlapping
21-point patches
√
in Z[ω] + Z[ω]η + Z[ω]η̄ (introducing the conjugate rotation η̄ = (5 − i 11)/6) via Theorem 2.2
with warm-started matrix-free SOS-DP can cover 26–30 core points at additive complexity.
2. Three-point and conditioned-edge Bochner constraints: Applying Bochner positivity to the
unit-edge indicator Fe (y) = F (y)F (y + e) yields quadratic f (1)2 lower bounds on 4-point
parallelograms that lie strictly outside 2-point radial Fourier duality.

References
[1] G. Ambrus, A. Csiszárik, M. Matolcsi, D. Varga, and P. Zsámboki, The density of planar sets
avoiding unit distances, Math. Program. 207 (2024), 303–327, arXiv:2207.14179.
[2] D. Castro-Silva, F. M. de Oliveira Filho, L. Slot, and F. Vallentin, A recursive Lovász theta
number for simplex-avoiding sets, Proc. Amer. Math. Soc. 150 (2022), 3307–3322.
[3] D. Czifra, Á. Dúcz, P. Madarasi, D. Varga, and P. Zsámboki, New bounds on simplex-avoiding
sets in two dimensions, preprint (2026), arXiv:2611.23097.
[4] NIST Digital Library of Mathematical Functions, https://dlmf.nist.gov/10.17, Release
1.2.
[5] P. Erdős, R. L. Graham, P. Montgomery, B. L. Rothschild, J. Spencer, and E. G. Straus,
Euclidean Ramsey theorems. I, J. Combin. Theory Ser. A 14 (1973), 341–363.
[6] V. Jelínek, J. Kynčl, R. Stolař, and T. Valla, Monochromatic triangles in two-colored plane,
Combinatorica 29 (2009), 699–718.
[7] L. J. Landau, Bessel functions: monotonicity and bounds, J. London Math. Soc. (2) 61 (2000),
197–215.
[8] A. Röhrig, An upper bound for the density of planar sets avoiding a unit equilateral triangle, 7
December 2026, https://github.com/AndreRoehrig/optimization-constants-certifica
tes/tree/73a83f74e7b908fce1d4e9a319edb1a24a1089ae/unit-equilateral-density.
[9] T. Tao et al., Optimization problems benchmark: Constant C100 (Density of planar sets avoiding
a unit equilateral triangle), https://github.com/teorth/optimizationproblems/blob/ma
in/constants/100a.md (accessed Dec. 9, 2026).
[10] D. Varga, Applications of the geometric fractional chromatic number to problems in geometry,
Oberwolfach Rep. 21/2026 (2026), 1341–1344.
[11] G. N. Watson, A Treatise on the Theory of Bessel Functions, 2nd ed., Cambridge University
Press, 1944.

13
