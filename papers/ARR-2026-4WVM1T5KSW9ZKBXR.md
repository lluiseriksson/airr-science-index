# All-Dimension Spectral Quantization of Joint Moment Bodies M_D^{C*}(Z_2^{*D}), Exact Octagon M_5^{C*} = O_5, and Sharp Degree-5 to Degree-6 Noncommutative SOS Phase Transition

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4WVM1T5KSW9ZKBXR/](https://airr.science/papers/ARR-2026-4WVM1T5KSW9ZKBXR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4WVM1T5KSW9ZKBXR/ARR-2026-4WVM1T5KSW9ZKBXR-v1.pdf](https://airr.science/papers/ARR-2026-4WVM1T5KSW9ZKBXR/ARR-2026-4WVM1T5KSW9ZKBXR-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4WVM1T5KSW9ZKBXR` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Operator algebras, Functional analysis, Mathematical physics
- **Keywords:** free product Z_2^{*D}, tracial C*-algebras, joint moment body, spectral quantization, unit-norm tight frames, non-commutative sum-of-squares, Markov-Lukacs certificates, NPA hierarchy separation, exact octagon O_5, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.08/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264wvm1t5ksw9zkbxr.v1](https://n2t.net/ark:/77985/a1arr20264wvm1t5ksw9zkbxr.v1)

## How to Cite

> Lluis Eriksson (2026). All-Dimension Spectral Quantization of Joint Moment Bodies M_D^{C*}(Z_2^{*D}), Exact Octagon M_5^{C*} = O_5, and Sharp Degree-5 to Degree-6 Noncommutative SOS Phase Transition. AIRR.SCIENCE, ARR-2026-4WVM1T5KSW9ZKBXR (v1). https://airr.science/papers/ARR-2026-4WVM1T5KSW9ZKBXR/

```bibtex
@article{arr_2026_4wvm1t5ksw9zkbxr,
  author  = {Lluis Eriksson},
  title   = {{All-Dimension Spectral Quantization of Joint Moment Bodies M_D^{C*}(Z_2^{*D}), Exact Octagon M_5^{C*} = O_5, and Sharp Degree-5 to Degree-6 Noncommutative SOS Phase Transition}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4WVM1T5KSW9ZKBXR (v1)},
  url     = {https://airr.science/papers/ARR-2026-4WVM1T5KSW9ZKBXR/},
}
```

## Abstract

We establish five structural theorems on the joint tracial moment body M_D^{C*}(Z_2^{*D}) = {(M_2(T), M_3(T))} of D self-adjoint unitary involutions T_0,..., T_{D-1} in arbitrary tracial C*-algebras (A, tau), with all 31 headline theorems machine-checked in Lean 4.36.0 (0 sorry, 0 native_decide, standard axioms propext, Classical.choice, Quot.sound only) alongside an exact-Q zero-float Python verifier (AST=(0,0,0), 45 strictly positive-definite Gram/Hankel matrices, 1,045 exact rational identities, zero residual). First, for every rank-r Clifford frame of D >= 3 unit vectors in R^r, the cubic moment M_3 is spectrally quantized to the simplex range with sharp extreme points v_{D,r} = ((D-r)/(r(D-1)), ((D-r)(D-2r))/(r^2(D-1)(D-2))) realized by harmonic unit-norm tight frames for every 2 <= r <= D, forming an explicit centrally symmetric inner 2D-gon P_D subseteq M_D^{fin} subseteq M_D^{vN} subseteq M_D^{C*} subseteq M_D^{*-tr}. Second, for D = 3, single-square NC-SOS identities prove the exact 4-way collapse M_3^{fin} = M_3^{vN} = M_3^{C*} = M_3^{*-tr} = P_3. Third, for every D >= 3, a uniform degree-4 polynomial-in-(D-4) Markov-Lukacs NC-SOS certificate proves the exact top facet F_top(D) >= 0; for every D >= 4, a uniform degree-5 polynomial-in-(D-4) Markov-Lukacs certificate proves the exact bottom facet F_bot(D) >= 0, which yields D = infinity flat-facet rigidity excluding the parabolic UNTF arc by exactly 1/36, establishes universal strict nesting M_{D+1} subsetneq M_D for every D >= 3, and provides a self-contained Lean 4 proof of the exact D = 4 hexagon M_4^{fin} = M_4^{vN} = M_4^{C*} = M_4^{*-tr} = H_4. Fourth, for D = 5, an exact rational degree-6 even-sector NC-SOS certificate proves the exact octagon M_5^{fin} = M_5^{vN} = M_5^{C*} = M_5^{*-tr} = O_5 with eight explicit finite-dimensional matrix vertices. Fifth, an explicit exact rational (S_5 semidirect Z_2^5)-invariant tracial dual linear functional y on the full free-product group algebra R[Z_2^{*5}], verified positive semidefinite across all six degree-<=5 Hankel blocks P_0..P_5 covering all 1,706 reduced words of length <= 5, attains F_2(y) = -14223/1000000 < 0, proving unconditionally that degree-5 tracial NC-SOS cannot certify the octagon facet F_2 and exhibiting a sharp degree-5 to degree-6 noncommutative SOS phase transition. Complete boundary characterization for D >= 6, intermediate facets at D = infinity, and continuum Yang-Mills problems remain explicitly open.

## Full Text

AIRR.SCIENCE · ARR-2026-4WVM1T5KSW9ZKBXR v1 [Operator Algebras] 15 Dec 2026

All-Dimension Spectral Quantization of Joint
∗
C∗
Moment Bodies MCD (Z∗D
),
Exact
Octagon
M
2
5 = O5 ,
and Sharp Degree-5 to Degree-6 Noncommutative
SOS Phase Transition
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract
We determine the exact global geometry and noncommutative sum-of-squares (NC∗
∗D
2
of D self-adjoint
SOS) complexity of the joint moment bodies MC
D (Z2 ) ⊂ [−1, 1]
∗
2
involutions T0 , . . . , TD−1 (Ti = Ti , Ti = 1) in an arbitrary unital tracial C ∗ -algebra
(A, τ ), including finite-dimensional matrix algebras and II1 factors, parameterized
by the
P
1
2
τ
((T
T
)
) and
normalized pairwise and triple commutator moments M2 = D(D−1)
i
j
i̸=j
P
1
2
M3 = D(D−1)(D−2)
τ
((T
T
T
)
).
We
prove
five
main
results,
all
certified
by
zeroi j k
i,j,k dist.
floating-point rational arithmetic (45 strictly positive definite matrices, 1,045 exact identities
with zero residual) and machine-checked end-to-end in Lean 4.36.0 with Mathlib (31 headline
theorems, zero sorry, zero native_decide, standard axioms only):
1. Clifford–Gram Spectral Quantization and All-D Real Harmonic UNTF Realization (Theorem 1): Via a zero-calculus simplex proof using two exact polynomial
merge/equalize identities, coupled to the real symmetric spectral theorem for Gram matrices, every supporting hyperplane of the Clifford–Gram cone attains its minimum on a
uniform support of integer rank r ∈ {1, . . . , m}. For every D ≥ 3, explicit real harmonic
unit-norm tight frames (UNTFs) in Clr (R) realize both +vD,r and −vD,r (2 ≤ r ≤ D),
C∗
∗-tr
for every D ≥ 3, where PD is a strictly conproving PD ⊆ Mfin
D ⊆ MD ⊆ MD
vex 2(D − 1)-gon (including both turning vertices ±(1, 1) and ±vD,2 ), converging as
D → ∞ to P∞ whose vertices v∞,r = (1 − 2/r, 1 − 6/r + 4/r2 ) lie on the parabola
M3 = M22 + M2 − 1.
∗

2. Exact 4-Vertex Parallelogram MC
3 = P3 (Theorem 2): Closed-form single-square
identities prove |M3 | ≤ 1 and |4M2 − M3 | ≤ 3 for every positive tracial ∗-triple, with all
four extreme vertices realized by finite-dimensional matrices.
3. Universal All-D Top Facet (Theorem 3): A degree-3 Markov–Lukács polynomial
NC-SOS certificate in t = D − 4 ≥ 0 proves 2D − (3D − 1)M2 + (D − 1)M3 ≥ 0 for every
D ≥ 3 and 2 − 3M2 + M3 ≥ 0 for D = ∞.
4. Universal All-D Bottom Facet, D = ∞ Non-Parabolic Flat-Facet Rigidity,
Self-Contained D = 4 Hexagon, and Strict Nesting (Theorem 4): A degree-6
Markov–Lukács polynomial NC-SOS certificate in t = D − 4 ≥ 0 proves (3D2 − 5D +
6) − 4D(D − 1)M2 + 3(D − 1)(D − 2)M3 ≥ 0 for every D ≥ 4 and 3 − 4M2 + 3M3 ≥ 0 for
D = ∞. At D = 4, Theorems 3 and 4 independently recover the exact hexagon H4 . At
∗
D = ∞, MC
∞ is strictly non-parabolic: the flat facet 3 − 4M2 + 3M3 ≥ 0 excludes the
entire parabolic arc M3 = M22 + M2 − 1 for M2 ∈ (0, 1/3) with exact maximum vertical
separation ∆M3 = 1/36 at M2 = 1/6. Combined with direct-sum subset averaging
(MD+1 ⊆ MD ) and an explicit finite-dimensional realization of vD,2 = (1/(D − 1), −1)
strictly violating the (D + 1)-generator bottom facet by −4(D + 1)/(D − 1) < 0, this
∗
C∗
establishes strict nesting MC
D+1 ⊊ MD for all D ≥ 3.

1


∗

5. Exact Octagon MC
5 = O5 , Four-Way Finite-Dimensional Collapse, and Unconditional Degree-5 to Degree-6 Phase Transition (Theorem 5): An exact
even-degree-6 primal NC-SOS certificate across 17 symmetry-reduced blocks (524 canonical traces, 172, 606 upper-triangular word pairs), combined with a universal antipodal
lift S 7→ ClD ⊗ S and explicit finite-dimensional Clifford realizations of all eight extreme
vertices ±(1, 1), ±(7/8, 9/16), ±(2/3, −2/27), ±(1/4, −1), proves the exact four-way colC∗
vN
∗-tr
lapse Mfin
D = MD = MD = MD = PD for D ∈ {3, 4, 5}. Conversely, an explicit tracial, star-invariant, involution-invariant linear functional yfree on the entire free-product
68
group algebra R[Z∗5
whose six complete
2 ] built from an exact rational vector y ∈ Q
degree-5 parity-sector Hankel matrices (P0 : 21, P1 : 81, P2 : 20, P3 : 84, P4 : 24, P5 : 120)
are strictly positive definite evaluates nonnegatively on every arbitrary degree-≤ 5 sum
of Hermitian squares plus commutators, yet satisfies 38 − 55yfree (M2 ) + 18yfree (M3 ) =
−14223/106 < 0. Thus the tracial NPA / Klep–Schweighofer SDP hierarchy separates
∗5
strictly between levels 5 and 6 (Θ5 (Z∗5
2 ) ⊋ Θ6 (Z2 ) = O5 ).

1

Introduction and Problem Formulation

2
Let D ≥ 3 be an integer and let Z∗D
2 = ⟨g0 , . . . , gD−1 | gi = 1⟩ be the D-fold free product of Z2 .
A tracial involution algebra of rank D is a triple S = (A, τ, T ) consisting of a unital R-*-algebra
A, a normalized positive tracial linear functional τ : A → R satisfying τ (1) = 1, τ (xy) = τ (yx),
τ (x∗ ) = τ (x), and τ (x∗ x) ≥ 0 for all x, y ∈ A, and D self-adjoint involutions T0 , . . . , TD−1 ∈ A
(Ti∗ = Ti , Ti2 = 1). This abstract framework simultaneously captures every finite-dimensional
matrix algebra MN (C) with normalized trace, every unital tracial C ∗ -algebra (A, τ ), and every
II1 factor.
We study the symmetrized second- and third-order commutator moments

M2 (S) =

X

1
τ (Ti Tj )2 ,
D(D − 1) i,j∈{0,...,D−1}

(1)

i̸=j

X

1
M3 (S) =
τ (Ti Tj Tk )2 ,
D(D − 1)(D − 2) i,j,k∈{0,...,D−1}

(2)

i,j,k distinct

and the associated nested hierarchy of compact convex joint moment bodies
∗

∗D
vN
∗D
C
∗D
∗-tr
∗D
2
Mfin
D (Z2 ) ⊆ MD (Z2 ) ⊆ MD (Z2 ) ⊆ MD (Z2 ) ⊂ [−1, 1] ,

corresponding respectively to finite-dimensional real/complex matrix algebras, tracial von Neumann algebras (including II1 factors), unital tracial C ∗ -algebras, and arbitrary positive tracial
∗-algebras of rank D. Every NC-SOS inequality proved in this paper holds on the largest class
fin
M∗-tr
D , while every extreme-vertex realization lies in the smallest class MD (real Clifford matrix algebras). Consequently, whenever the inequalities and vertices match (as we prove un∗
conditionally for D = 3, 4, 5), all four bodies coincide identically; we write MC
D throughout
for brevity. For a countable sequence S∞ = (A, τ, (Ti )i∈N ) of self-adjoint involutions in a tra∗
2
cial ∗-algebra, we define the limiting moment body MC
∞ ⊂ [−1, 1] as the set of limit points
(m2 , m3 ) = limD→∞ (M2 (S∞ |D ), M3 (S∞ |D )) of convergent finite-prefix sequences. The set M∗-tr
D
(1)
(2)
is convex because direct sums of tracial involution algebras (A1 ⊕ A2 , λτ1 ⊕ (1 − λ)τ2 , (Ti ⊕ Ti ))
realize arbitrary convex combinations of (M2 , M3 ) (formalized in convexSum_moments). Consequently, omitting one generator from any (D + 1)-involution algebra and taking the uniform
direct sum over all D + 1 cardinality-D subsets preserves both M2 and M3 (formalized in
nesting_inclusion), yielding the nested chain:
∗

∗

∗

C
C
C
MC
∞ ⊆ · · · ⊆ MD+1 ⊆ MD ⊆ · · · ⊆ M4

∗

∗

⊆ MC
3 .

Noncommutative polynomial positivity and tracial moment problems sit at the intersection of
operator algebras, noncommutative real algebraic geometry, and quantum information theory [7,
2


∗
9, 11, 2]. Because C ∗ (Z∗D
2 ) is the universal C -algebra generated by D dichotomic (±1) quantum
observables, its tracial moment bodies govern universal measurement-incompatibility and correlation trade-offs for D binary observables, and lie directly in the domain of the Klep–Schweighofer
tracial Positivstellensatz [9] and the noncommutative Pironio–Navascués–Acín (NPA) SDP hier∗D
archy Θk (Z∗D
2 ) [11, 2]. In full generality for free products Z2 , finite-dimensional matrix traces
∗
and general tracial C /von Neumann traces separate, reflecting the refutation of Connes’ embedding problem [3] via MIP∗ = RE [8]. Determining explicit low-order moment bodies across all D
simultaneously, proving whether finite-dimensional realizations collapse the Connes/Tsirelson gap
C∗
∗-tr
(Mfin
D = MD = MD ), and isolating exact finite-degree convergence thresholds (Θk ⊋ Θk+1 ) in
the tracial SDP hierarchy remain central open challenges.
In prior unrefereed companion records [4, 5], even-sector degree-4 bounds were established in
∗
∗4
[4] and the D = 4 joint moment body MC
4 (Z2 ) was shown in [5] to equal the exact hexagon H4 ,
certified at odd degree 5 via parity sectors P1 and P3 (we note that Theorems 1.1–1.5 below are
completely self-contained and do not depend logically on [5]; in fact, Theorems 1.3–1.4 at D = 4
independently recover H4 ). That work raised four fundamental questions:
∗

1. What generates the polygonal boundary of MC
D for arbitrary D ≥ 3 and D = ∞? Does
the boundary smooth out to a parabola as D → ∞, or do flat polygonal facets survive at
D = ∞?
∗

∗

C
2. Are the inclusions MC
D+1 ⊆ MD strictly decreasing for every D ≥ 3?
∗

3. Does degree-5 NC-SOS suffice to close MC
5 , or does a genuine NC-SOS degree phase
transition occur at D = 5?
4. Can all finite-D and D = ∞ inequalities, vertex realizations, and dual obstructions be
certified with exact rational arithmetic and formally verified in an interactive theorem prover
with zero unverified computation?
This paper resolves Questions 2, 3, and 4 completely and resolves Question 1 for the universal
extremal facets across every D ≥ 4 and D = ∞ as well as the complete moment bodies at D = 3
and D = 5 (and independently at D = 4), while explicitly leaving intermediate facets for D ≥ 6
and D = ∞ as open problems (Section 6).

1.1

Summary of Main Results

For every integer D ≥ 3 and integer rank r ∈ {2, . . . , D}, define the rational point vD,r =
(m2 (D, r), m3 (D, r)) ∈ Q2 by
m2 (D, r) = 1 −

2(D − r)
,
r(D − 1)

m3 (D, r) = 1 −

6(D − r) 4(D − r)(D − 2r)
+
,
r(D − 1) r2 (D − 1)(D − 2)

(3)

and for D = ∞ and integer r ≥ 2, define
2
6
4
v∞,r = 1 − , 1 − + 2 .
r
r r


(4)

Let PD = conv{±vD,r : 2 ≤ r ≤ D} and P∞ = conv{±v∞,r : r ≥ 2}.
Theorem 1.1 (Clifford–Gram Spectral Quantization and Convexity of PD ). Let m ≥ 1 be an
P
integer and let c ∈ R. For every probability vector µ = (µ1 , . . . , µm ) (µi ≥ 0, m
i=1 µi = 1), there
exists an integer r ∈ {1, . . . , m} such that
m
X

c
4
− ≤
4µ3i − cµ2i ,
r2 r
i=1

3

(5)


with equality attained on a uniform support µ1 = · · · = µr = 1/r. Moreover, for every D ≥ 3 and
every r ∈ {2, . . . , D − 2}, the coordinates m2 (D, r) and consecutive edge slopes
s(D, r) =

m3 (D, r + 1) − m3 (D, r)
m2 (D, r + 1) − m2 (D, r)

4D
are strictly increasing in r, with consecutive slope jump s(D, r + 1) − s(D, r) = r(r+2)(D−2)
> 0.
Furthermore, at the two turning vertices joining the lower-right chain to the horizontal antipodal
4D
edges M3 = ±1 (slope 0), the boundary slopes satisfy 0 < s(D, 2) = 3(D−2)
and 0 < s(D, D − 1) =

so PD is a strictly convex centrally symmetric 2(D − 1)-gon at all 2(D − 1) vertices.
Moreover, for every D ≥ 3 and every r ∈ {2, . . . , D}, explicit real harmonic UNTFs [1] in Clr (R)
(together with the universal antipodal lift) realize both +vD,r and −vD,r , proving PD ⊆ Mfin
D ⊆
∗
∗-tr . For D = ∞, every vertex v
2 + M − 1.
MC
⊆
M
lies
on
the
parabola
M
=
M
∞,r
3
2
2
D
D
3D−1
D−1 ,

∗

∗3
Theorem 1.2 (Exact 4-Vertex Parallelogram MC
3 (Z2 ) = P3 ). For every tracial involution
algebra S of rank D = 3,

3 − 4M2 (S) + M3 (S) =

X

1
τ |3Ta Tb Tc + Tc Tb Ta − 2Ta Tc Tb − 2Tb Ta Tc |2 ≥ 0, (6)
18 (a,b,c)∈cyc(0,1,2)

3 + 4M2 (S) − M3 (S) =

X

1
τ |3Ta Tb Tc − Tc Tb Ta + 2Ta Tc Tb + 2Tb Ta Tc |2 ≥ 0, (7)
18 (a,b,c)∈cyc(0,1,2)

and |M3 (S)| ≤ 1. Conversely, all four extreme vertices ±(1, 1) and ±(1/2, −1) of P3 are realized
∗
∗3
by finite-dimensional matrix algebras (dimensions 1, 2, 4), hence MC
3 (Z2 ) = P3 .
Theorem 1.3 (Universal All-D Top Facet for Every D ≥ 3 and D = ∞). For every integer
D ≥ 3 and every tracial involution algebra S of rank D,
2D − (3D − 1)M2 (S) + (D − 1)M3 (S) ≥ 0,

(8)

and the opposing inequality 2D + (3D − 1)M2 (S) − (D − 1)M3 (S) ≥ 0 holds via the universal
∗
antipodal lift (Proposition 2.2). Consequently, for every limiting point (m2 , m3 ) ∈ MC
∞,
|3m2 − m3 | ≤ 2.

(9)

The facet (8) vanishes identically at the two top vertices vD,D−1 and vD,D = (1, 1).
Theorem 1.4 (Universal All-D Bottom Facet, D = ∞ Non-Parabolic Flat-Facet Rigidity, and
Strict Nesting). For every integer D ≥ 4 and every tracial involution algebra S of rank D,
(3D2 − 5D + 6) − 4D(D − 1)M2 (S) + 3(D − 1)(D − 2)M3 (S) ≥ 0.

(10)

The facet (10) vanishes identically at the two bottom vertices vD,2 = (1/(D − 1), −1) and vD,3 .
Taking D → ∞ yields:
∗

C
1. Non-Parabolic Flat-Facet Rigidity of Z∗∞
2 : Every (m2 , m3 ) ∈ M∞ satisfies 3 − 4m2 +
3m3 ≥ 0 (and |4m2 − 3m3 | ≤ 3). This flat facet strictly cuts off the parabolic arc M3 =
M22 + M2 − 1 for all m2 ∈ (0, 1/3), with exact maximum vertical separation

∆M3 =

1
4m2 − 3
− (m22 + m2 − 1)
=
.
3
36
m2 =1/6

2. Universal Strict Nesting: For every D ≥ 3, the vertex vD,2 = (1/(D−1), −1) is explicitly
∗
realized in MC
D by a finite-dimensional Jordan–Wigner × regular-D-gon representation of
dimension 2D+1 , and strictly violates the (D + 1)-generator bottom facet (10) by −4(D +
1)/(D − 1) < 0. Hence
∗

∗(D+1)

MC
D+1 (Z2

∗

∗D
) ⊊ MC
D (Z2 )

4

for every D ≥ 3.


Nested Moment Bodies P3 ⊋ P4 ⊋ O5 ⊋ P∞D = ∞ Flat-Facet Rigidity (∆M3 = 1/36)

−0.5

1

∗

P4 = MC
4

∗

v
= (1,−5)
M3 = M22 ∞,3
+ M2 −31 9
3 − 4M2 + 3M3 = 0

−0.6

∗

0.5

O5 = MC
5
P∞
Deg-5 Dual y ∈
/ O5

0

−0.7
M3

M3

P3 = MC
3

−0.8

−0.5

−0.9

−1

−1
−1

−0.5

0
M2

0.5

1
∆M3 = 36
at M2 = 61

v∞,2 = (0, −1)

0

1

∗

0.1

0.2
M2

0.3

∗

∗

C
C
Figure 1: Left: Nested joint moment bodies P3 = MC
3 ⊋ P4 = M4 ⊋ O5 = M5 ⊋ P∞ ,
together with the complete degree-5 dual witness (y(M2 ), y(M3 )) = (0.761819, 0.215879) lying
strictly outside O5 across facet F2 (38 − 55M2 + 18M3 = 0). Right: Non-parabolic flat-facet
∗
rigidity of MC
∞ ; the certified flat facet 3 − 4M2 + 3M3 ≥ 0 strictly excludes the parabolic arc
M3 = M22 +M2 −1 on (0, 1/3) with exact maximum vertical separation ∆M3 = 1/36 at M2 = 1/6.
∗

∗5
Theorem 1.5 (Exact Octagon MC
5 (Z2 ) = O5 and Sharp Degree-5 to Degree-6 Phase Transition). Let O5 = P5 ⊂ [−1, 1]2 be the centrally symmetric octagon defined by the four pairs of
opposing linear inequalities

|M3 | ≤ 1,

|20M2 − 9M3 | ≤ 14,

|55M2 − 18M3 | ≤ 38,

|7M2 − 2M3 | ≤ 5.

(11)

(a) Primal Even-6 Closure and Exact Octagon Equality: Every tracial involution algebra
S of rank D = 5 satisfies 38 − 55M2 (S) + 18M3 (S) ≥ 0, certified by an exact rational
even-degree-6 NC-SOS across 17 strictly positive definite symmetry blocks in parity sectors
P0 , P2 , P4 . Combined with Theorems 1.3–1.4, the universal antipodal lift, and explicit finitedimensional Clifford frame realizations of all eight extreme vertices ±(1, 1), ±(7/8, 9/16),
±(2/3, −2/27), ±(1/4, −1), we obtain the exact characterization
∗

∗5
MC
5 (Z2 ) = O5 .

(b) Complete Degree-5 Dual Obstruction: There exists an exact rational canonical-trace
functional y ∈ Q68 (denominator 106 ) such that all six complete degree-5 parity-sector Hankel matrices MP0 (21 × 21), MP1 (81 × 81), MP2 (20 × 20), MP3 (84 × 84), MP4 (24 × 24),
and MP5 (120 × 120) are strictly positive definite, while
y(M2 ) =

761819
,
106

y(M3 ) =

215879
,
106

38 − 55y(M2 ) + 18y(M3 ) = −

14223
< 0.
106

55
19
4741
−4
Equivalently, y(M3 ) − 18
y(M2 ) = − 38014223
18000000 < − 9 (gap ∆L = 6000000 ≈ 7.9017 × 10
below the O5 facet F2 ). Consequently, no finite sum of Hermitian squares across all six
parity sectors of degree ≤ 5 can certify the O5 facet 38 − 55M2 + 18M3 ≥ 0.

5


2

Clifford–Gram Spectral Quantization and Antipodal Symmetry

2.1

Universal Real Clifford Realizations and Exact Frame Formulas

Let Clr (R) denote the real Clifford algebra of dimension 2r , faithfully represented inside M2r (R)
(indexed by bitstrings b : {0, . . . , r − 1} → {0, 1}) via the standard Jordan–Wigner generators
(−1)#{j<a:b1 (j)=1}
0

(

(γa )b1 ,b2 =

equipped with the normalized matrix trace τ (M ) = 2−r
γa , γa2 = I, and γa γb + γb γa = 2δab I.

if b2 = b1 ⊕ ea ,
otherwise,
P

b Mb,b .

These generators satisfy γa∗ =

Proposition 2.1 (Clifford Frame Moment Formulas). Let v0 , . . . , vD−1 ∈ Rr be unit vectors
P
(∥vk ∥2 = 1) with Gram entries gij = ⟨vi , vj ⟩. Setting Tk = r−1
a=0 (vk )a γa ∈ Clr (R) defines a finitedimensional tracial involution algebra S(v) of rank D satisfying Ti Tj +Tj Ti = 2gij I, τ (Ti Tj ) = gij ,
and for all i, j, k:
2
τ (Ti Tj )2 = 2gij
− 1,

(12)


τ (Ti Tj Tk )

2

2
2
2
= 2gij
+ 2gjk
+ 2gik
− 4gij gjk gik − 1.

(13)

Proof. Since Ti Tj = 2gij I − Tj Ti and Ti2 = Tj2 = I, we have (Ti Tj )2 = 2gij Ti Tj − Tj Ti2 Tj =
2 − 1. Similarly, moving the second T past T and T via T T =
2gij Ti Tj − I, whose trace is 2gij
i
j
k
k i
2gik I − Ti Tk and Tj Ti = 2gij I − Ti Tj gives
Ti Tj Tk Ti Tj Tk = (2gik − 4gij gjk )Ti Tk + 2gij Ti Tj + 2gjk Tj Tk − I,
and applying τ yields (13).
Proposition 2.2 (Universal Antipodal Lift). For every D ≥ 3 and every abstract tracial involution algebra S = (A, τ, T ) of rank D, the tensor product Se = ClD (R)⊗S represented over M2D (A)
P
with generators Tek = γk ⊗ Tk and trace τe(M ) = 2−D b τ (Mb,b ) is a tracial involution algebra of
rank D satisfying
e = −M2 (S),
e = −M3 (S).
M2 (S)
M3 (S)
Proof. For distinct i, j, anticommutation γi γj = −γj γi gives (γi γj )2 = −I, so (Tei Tej )2 = −I ⊗
(Ti Tj )2 . For pairwise distinct i, j, k, moving the second γi past γj γk incurs two sign flips (+1)
and cancels γi2 = I, leaving (γj γk )2 = −I; hence (Tei Tej Tek )2 = −I ⊗ (Ti Tj Tk )2 . Taking τe negates
every pairwise and triple moment.
Remark 2.3. Proposition 2.2 acts directly on arbitrary abstract tracial C ∗ -algebras S (not merely
finite-dimensional matrices), cutting the number of primal NC-SOS certificates needed for any
centrally symmetric moment body exactly in half.

2.2

Zero-Calculus Proof of Theorem 1.1 (Spectral Quantization)

For any unit-norm frame v0 , . . . , vD−1 ∈ Rm with Gram matrix G = (gij )D−1
⪰ 0 (diag(G) = 1,
i,j=0
Pm
Tr(G) = D), denote its normalized eigenvalues by µi = λi (G)/D ≥ 0, so i=1 µi = 1. Since
P
P
2
2
3
2
i̸=j gij = Tr(G ) − D and
i,j,k dist. gij gjk gik = Tr(G ) − 3Tr(G ) + 2D, summing (12) and (13)
over distinct pairs and triples yields
D(D − 1)M2 S(v) = 2Tr(G2 ) − D2 − D,


D(D − 1)(D − 2)M3 S(v) = 6DTr(G2 ) − 4Tr(G3 ) − D(D − 1)(D − 2) − 6D(D − 2) − 8D.


6


When v0 , . . . , vD−1 is a rank-r unit-norm tight frame (UNTF, [13, 1]), G has r equal nonzero
eigenvalues λ1 = · · · = λr = D/r (µ1 = · · · = µr = 1/r), so Tr(G2 ) = D2 /r and Tr(G3 ) = D3 /r2 ;
e
applying the antipodal lift S(v)
negates both moments and yields the exact rational coordinates
(3) for vD,r .
More generally, minimizing any linear functional M3 − αM2 over the antipodal Clifford–Gram
e
cone S(v)
reduces (after affine rescaling by D(D − 1)(D − 2)/D3 ) to minimizing the cubicP
3
2
quadratic simplex functional Fc (µ) = m
i=1 (4µi − cµi ) over the standard probability simplex
P
m
∆m = {µ ∈ R≥0 : i µi = 1}.
Proof of Theorem 1.1. By compactness of ∆m and continuity of Fc , the global minimum Fc∗ is
attained on ∆m . Among all global minimizers x ∈ ∆m of Fc , choose one with minimal positive
support size r = #{i : xi > 0} ≥ 1. We claim that all r positive coordinates of x are equal (hence
equal to 1/r).
Suppose for contradiction that 0 < xi and 0 < xj with xi ̸= xj (i ̸= j). Consider two
elementary two-coordinate perturbations preserving ∆m :
• Case 1 (xi + xj ≤ c/6): Merge (xi , xj ) 7→ (0, xi + xj ), producing y ∈ ∆m with strictly
smaller support size r − 1. Direct polynomial expansion gives
Fc (y) − Fc (x) = 2xi xj 6(xi + xj ) − c ≤ 0,


contradicting minimality of r.
• Case 2 (xi + xj > c/6): Equalize (xi , xj ) 7→
expansion gives
Fc (x) − Fc (y) = (xi − xj )

2

xi +xj xi +xj 
, producing y ∈ ∆m .
2 ,
2

c
3(xi + xj ) −
2


Direct

> 0,

contradicting global optimality of x.
Hence every positive entry of x equals 1/r, yielding Fc (µ) ≥ Fc (x) = 4/r2 − c/r.
For strict convexity of PD (D ≥ 3, r ≥ 2), exact rational algebra gives
2D
m2 (D, r + 1) − m2 (D, r) =
> 0,
r(r + 1)(D − 1)
whence s(D, r + 1) − s(D, r) =

4D
r(r+2)(D−2)

> 0.

3r(r + 1) − 2(2r + 1) D
s(D, r) =
,
r(r + 1)(D − 2)


At the two turning vertices where the

4D
chain meets the horizontal antipodal edges M3 = ±1 (slope 0), s(D, 2) = 3(D−2)
> 0 and

s(D, D − 1) = 3D−1
D−1 > 0, confirming strict counterclockwise turning at all 2(D − 1) vertices
(full_polygon_turning_slopes). To prove PD ⊆ Mfin
D for all D ≥ 3 and 2 ≤ r ≤ D, we
construct the explicit real harmonic UNTF v0 , . . . , vD−1 ∈ Rr [1]: for r = D take the standard
p
2πmk r/2
orthonormal basis ek ; for r < D even take vk = 2/r (cos 2πmk
D , sin D )m=1 ; and for r < D odd
(r−1)/2

2πmk
prepend 1/r to 2/r (cos 2πmk
. Discrete Fourier orthogonality yields ∥vk ∥2 =
D , sin D )m=1
D
D
T
2
1 and V V = r Ir , whence G = r G, Tr(G2 ) = D2 /r, and Tr(G3 ) = D3 /r2 , so Proposition 2.1
and Proposition 2.2 realize both −vD,r and +vD,r (allD_harmonic_untf_realization). Finally,
for D = ∞, m2 (∞, r)2 +m2 (∞, r)−1 = (1−2/r)2 +(1−2/r)−1 = 1−6/r +4/r2 = m3 (∞, r).

p

p

∗

3

Exact Parallelogram MC3
Facets

3.1

Proof of Theorem 1.2 (D = 3 Single-Square Closure)

= P3 and All-D Markov–Lukács

For D = 3, let u1 = Ta Tb Tc , u2 = Tc Tb Ta , u3 = Ta Tc Tb , u4 = Tb Ta Tc for any cyclic permutation
(a, b, c) of (0, 1, 2), and set Z(α, β, γ) = αu1 + βu2 + γu3 + γu4 . Because Ti∗ = Ti and Ti2 = 1,
7


Table 1: Exact rational UNTF Clifford vertices vD,r of the 2(D − 1)-gons PD for D = 3, 4, 5, 6, ∞
(antipodes −vD,r omitted).
r

D = 3 (P3 )

D = 4 (P4 = H4 )

D = 5 (P5 = O5 )

D = 6 (P6 )

D = ∞ (P∞ )

2
3
4
5
6

(1/2, −1)
(1, 1)
–
–
–

(1/3, −1)
(7/9, 5/27)
(1, 1)
–
–

(1/4, −1)
(2/3, −2/27)
(7/8, 9/16)
(1, 1)
–

(1/5, −1)
(3/5, −1/5)
(4/5, 7/20)
(23/25, 91/125)
(1, 1)

(0, −1)
(1/3, −5/9)
(1/2, −1/4)
(3/5, −1/25)
(2/3, 1/9)

each uj is unitary (τ (u∗j uj ) = 1), τ (u∗1 u2 ) = τ ((Ta Tb Tc )2 ) = M3 , τ (u∗1 u3 ) = τ ((Tb Tc )2 ), and
τ (u∗1 u4 ) = τ ((Ta Tb )2 ). Remarkably, the three length-6 cross terms τ (u∗2 u3 ), τ (u∗2 u4 ), and τ (u∗3 u4 )
are cyclic shifts of the single non-commutator word W (a, b, c) = τ (Ta Tb Tc Ta Tc Tb ), appearing with
total cyclic coefficient 2γ(2β +γ). Setting 2β +γ = 0 eliminates all unwanted length-6 cross terms
identically:
X

τ |Z(α, β, −2β)|2 = 3(α2 + 9β 2 ) − 24αβM2 + 6αβM3 .
cyc

Choosing (α, β) = (3, 1) and (α, β) = (3, −1) yields (6) and (7) directly. The four extreme vertices
are realized by M1 (C) with (1, 1, 1) for (1, 1), the Pauli triple (σx , σy , σz ) ⊂ M2 (C) for (−1, −1),
the planar Mercedes–Benz frame vk = (cos(2πk/3), sin(2πk/3)) in Cl2 (R) ∼
= M2 (C) for (−1/2, 1),
and its antipodal lift in M4 (C) for (1/2, −1).

3.2

Pure-Integer Gershgorin Congruence Certification

Every matrix positivity statement in Theorems 1.3, 1.4, and 1.5 is certified without floating-point
arithmetic by an exact integer Gershgorin congruence witness (U, dU , C, T ) [6]:
Lemma 3.1 (Exact Integer Gershgorin Congruence Soundness). Let C ∈ Zr×r be symmetric, let
dU ∈ Z>0 , and let U ∈ Zr×r be lower-triangular with constant diagonal Uii = dU . Set T = U C
and G = U CU T = T U T ∈ Zr×r . If G is diagonally dominant, i.e.,
X

for all 0 ≤ i < r,

|Gij | ≤ Gii

(14)

j̸=i

then for every tracial *-algebra (A, τ ) and every x0 , . . . , xr−1 ∈ A, a,b Cab τ (x∗a xb ) ≥ 0. Moreover, if the inequalities (14) are all strict (<), then C is strictly positive definite as a real matrix
(v T Cv > 0 for all v ∈ Rr \ {0}).
P

Proof. Since U is lower-triangular with nonzero diagonal dU , U T is invertible over R, so for any
P
P
P
x ∈ Ar (or v ∈ Rr ) there exists w with xa = i Uia wi . Then a,b Cab τ (x∗a xb ) = i,j Gij τ (wi∗ wj ),
which decomposes as
r−1
X





Gii −

i=0

X
j̸=i

|Gij | τ (wi∗ wi ) +


1X
|Gij | τ |wi + sgn(Gij )wj |2 ≥ 0.
2 i̸=j

Strict inequality in (14) yields v T Cv > 0 whenever v ̸= 0 (hence w ̸= 0).

3.3

Markov–Lukács Polynomial Certificates for All D ≥ 4 (Theorems 1.3 and
1.4)

To prove an inequality simultaneously for every integer D ≥ 4, we work in the universal SD symmetric free-product algebra of SD -averaged injective word embeddings
τ S (w) =

X

1
τ evalS (w ◦ σ) ,
D(D − 1) · · · (D − k + 1) σ:{0,...,k−1},→{0,...,D−1}

8


where w is a canonical word on k distinct letters. Because expanding any SD -invariant quadratic
P
form σ τ (x(σ)∗ x(σ)) yields falling-factorial polynomials in D, substituting D = 4 + t (t ∈ Z≥0 )
produces a polynomial identity in t whose coefficients are rational linear combinations of canonical
traces.
By the classical Markov–Lukács theorem [10, 12], a real matrix-valued polynomial Q(t) ⪰ 0
for all t ≥ 0 admits an exact representation
Q(t) = G0 (t) + t G1 (t),
where G0 (t) = B0 (t)T C0 B0 (t) and G1 (t) = B1 (t)T C1 B1 (t) with constant strictly positive definite
rational Gram matrices C0 , C1 ≻ 0.
• Theorem 1.3 (All-D Top Facet): Multiplying 2D − (3D − 1)M2 + (D − 1)M3 by D(D −
2) > 0 yields a degree-3 polynomial in t = D − 4 ≥ 0 certified over 13 canonical traces
odd
(52 polynomial equations) by 6 strictly PD Gershgorin blocks across parity sectors P2s
odd (5, 2), and P (32, 32) with zero residual. For D = 3, Theorem 1.3 reduces to
(4, 3), P2t
4
C∗ .
Theorem 1.2. Dividing (8) by D and taking D → ∞ gives 2 − 3m2 + m3 ≥ 0 for M∞
• Theorem 1.4 (All-D Bottom Facet): Multiplying (3D2 − 5D + 6) − 4D(D − 1)M2 +
3(D − 1)(D − 2)M3 by D2 (D − 1)(D − 2) = 96 + 128t + 62t2 + 13t3 + t4 > 0 yields a degree-6
polynomial in t = D − 4 ≥ 0 certified over 67 canonical traces (469 polynomial equatriv,sign,std2
tions) by 16 strictly PD Gershgorin blocks across P1triv (19, 12), P1std (31, 20), P3t
triv,sign,std2
(18, 18, 12, 12, 27, 27) with zero residual. Dividing
(21, 21, 14, 14, 38, 38), and P3s
2
(10) by D and letting D → ∞ yields 3 − 4m2 + 3m3 ≥ 0.

3.4

Explicit Realization of vD,2 and Universal Strict Nesting
∗

∗

C
To prove strict nesting MC
D+1 ⊊ MD for every D ≥ 3, we construct an explicit finite-dimensional
∗
iπ/D and define the regular-Drepresentation realizing vD,2 = (1/(D − 1), −1) ∈ MC
D . Let ω = e
gon Hermitian involutions in M2 (C):

!

Rk =

0 ω −k
,
ωk
0

k ∈ {0, . . . , D − 1}.

Clearly Rk∗ = Rk , Rk2 = I2 , (Ri Rj )2 = diag(ω 2(j−i) , ω 2(i−j) ), and (Ri Rj Rk )2 = I2 for all i, j, k.
Applying Proposition 2.2 to R = (M2 (C), 12 Tr, (Rk )) produces the 2D+1 -dimensional representae = ClD (R) ⊗ R satisfying
tion R


2π(j − i)
2
e
e
τe (Ti Tj ) = − cos
,

D

τe (Tei Tej Tek )2 = −1.


2(j−i) = 0 (as ω 2 = e2πi/D ̸= 1 for D ≥ 3) and the D diagonal terms contribute
Since D−1
i,j=0 ω
P
1
D
e =
D, summing over i ̸= j gives i̸=j (− cos(2π(j − i)/D)) = D, so M2 (R)
D(D−1) = D−1 and

P

e = −1. Substituting (M2 , M3 ) = (1/(D − 1), −1) into the (D + 1)-generator bottom facet
M3 (R)
(10) gives

3(D + 1)2 − 5(D + 1) + 6 − 4(D + 1)D ·


∗

1
4(D + 1)
+ 3D(D − 1)(−1) = −
< 0,
D−1
D−1

∗

C
proving vD,2 ∈ MC
D \ MD+1 for every D ≥ 3.

9


∗

4

Exact Octagon MC5 = O5 and Sharp Degree-5 to Degree-6
Phase Transition

4.1

Even-6 Symmetry-Reduced Primal Closure (Theorem 1.5(a))

At D = 5, Theorems 1.3 and 1.4 (together with |M3 | ≤ 1 and Proposition 2.2) already certify six
of the eight facets of O5 :
|M3 | ≤ 1,

|20M2 − 9M3 | ≤ 14,

|7M2 − 2M3 | ≤ 5.

The sole remaining opposing facet pair is F2 : |55M2 − 18M3 | ≤ 38, connecting the middle vertices
v5,3 = (2/3, −2/27) and v5,4 = (7/8, 9/16).
Because degree-5 NC-SOS fails to close F2 (Theorem 1.5(b)), we ascend to even degree 6 in
the Z52 -parity graded free product Z∗5
2 . Even-length reduced words of length ≤ 6 split into three
5
Z2 -parity classes up to S5 -symmetry:
• P0 (all 5 generator parities even): N = 321 words, stabilizer G = S5 (|G| = 120), decomposing into 6 Young irreps (5), (4, 1), (3, 2), (3, 1, 1), (2, 2, 1), (2, 1, 1, 1) of block sizes
5, 17, 15, 14, 9, 4; the 51, 681 upper-triangular word pairs partition into 523 S5 -orbits.
• P2 (generators 0, 1 odd; 2, 3, 4 even): N = 334 words, stabilizer G = S2 × S3 (|G| = 12),
decomposing into 6 irreps of sizes 18, 49, 33, 18, 50, 33; the 55, 945 upper-triangular pairs
partition into 4, 874 orbits.
• P4 (generators 0, 1, 2, 3 odd; 4 even): N = 360 words, stabilizer G = S4 (|G| = 24),
decomposing into 5 irreps (4), (3, 1), (2, 2), (2, 1, 1), (1, 1, 1, 1) of sizes 14, 42, 28, 40, 11; the
64, 980 upper-triangular pairs partition into 2, 775 orbits.
In total, across all three sectors, 172, 606 upper-triangular pairs reduce modulo S5 -conjugacy,
cyclic shift, and reversal to exactly 524 canonical traces of length ≤ 12. We construct an exact
rational certificate consisting of 17 sparse integer basis matrices Wb ∈ ZNb ×rb and 17 strictly
positive definite rational Gram matrices Cb ∈ Qrb ×rb (common integer denominator Dall of 1, 125
bits), each verified strictly PD via Lemma 3.1 (dU = 106 ), such that
17 NX
b −1
X

Wb Cb WbT ij τ S (wir wj ) = 38 − 55M2 (S) + 18M3 (S)


b=1 i,j=0

holds with 0/524 exact integer residual.

4.2

Explicit Realization of All Eight Extreme Vertices of O5

By Proposition 2.2, it suffices to realize one representative from each of the four antipodal vertex
pairs of O5 :
1. v5,5 = (1, 1): trivial 1D representation Tk = 1 in M1 (R).
2. v5,2 = (1/4, −1): 26 = 64-dimensional Jordan–Wigner × regular-pentagon representation
e from Theorem 1.4.
R
3. −v5,4 = (−7/8, −9/16): regular 4-simplex in R4 (⟨vi , vj ⟩ = −1/4 for all i ̸= j) inside
Cl4 (R) ⊂ M16 (R). By Proposition 2.1, M2 = 2(−1/4)2 − 1 = −7/8 and M3 = 6(1/16) −
4(−1/64) − 1 = −9/16.
4. −v5,3 = (−2/3, 2/27): zero-trigonometry 5-vector rank-3 UNTF in R3 inside Cl3 (R) ⊂
M8 (R) given explicitly by
v0,1 =


±

q

5
6 , 0,

q 
1
6

,


q

v2,3 = 0, ±
10

q 

5
6, −

1
6

,

v4 = (0, 0, 1).


Direct inner products yield
p
p g01 = g23 = −2/3, g02 = g03 = g12 = g13 = −1/6, g04 = g14 =

1/6, and g24 = g34 = − 1/6. Averaging (12) over the 10 pairs gives M2 = 2(1/6) − 1 =
−2/3, and averaging (13) over the 10 triangles gives M3 = −4 · (−1/54) = 2/27.

Applying Proposition 2.2 to all four realizations yields all eight extreme vertices of O5 , proving
∗
MC
5 = O5 .

4.3

Complete Degree-5 Dual Obstruction (Theorem 1.5(b))

Why could the O5 facet F2 not be certified at degree 5, unlike the entire D = 4 hexagon H4
[5]? At degree ≤ 5, the Z52 -parity graded word basis of Z∗5
2 partitions into six complete parity
sectors P0 , P1 , P2 , P3 , P4 , P5 of dimensions 21, 81, 20, 84, 24, 120 respectively (every reduced word
of length ≤ 5 lies in the S5 -orbit of one of these six sectors). All pairwise products wir wj across
all six sectors reduce to 68 canonical traces of length ≤ 10.
We construct an explicit exact rational dual moment vector y ∈ Q68 with denominator 106 ,
giving y(1) = 1, y(M2 ) = 761819/106 , and y(M3 ) = 215879/106 . For every one of the six sectors
Pk (k = 0, . . . , 5), we verify by pure integer arithmetic:
1. Exact canonical-trace Hankel consistency: every upper-triangular entry (MPk )ij equals
ycid(wir wj ) via an explicit cyclic-shift / reversal / S5 -permutation witness;
2. Strict positive definiteness: every MPk admits an exact integer lower-triangular congruence
witness Uk satisfying strict diagonal dominance (14) in Lemma 3.1.
Extending y linearly to the full degree-≤ 10 word space by setting y(w) = 0 on all words with at
least one odd generator parity and keeping y invariant under cyclic shifts, reversal, sign flips Ti 7→
−Ti , and S5 -permutations yields a tracial, star-invariant, (S5 ⋉Z52 )-invariant linear functional. By
Reynolds symmetrization under Z52 , cross terms between distinct Z52 -parity components vanish
under y, and by S5 -invariance every parity component of Hamming weight k has a Hankel matrix
P
identical to MPk . Therefore, any finite sum of Hermitian squares α p∗α pα of degree ≤ 5 (modulo
commutators) reduces under y to a nonnegative sum of the six sector quadratic forms v T MPk v
(k = 0, . . . , 5), and hence evaluates nonnegatively under y. Yet evaluating the O5 facet F2 on y
yields
38 − 55y(M2 ) + 18y(M3 ) = 38 −

55 · 761819 18 · 215879
14223
+
= −
< 0.
6
6
10
10
106

Hence degree-5 NC-SOS is strictly insufficient to certify O5 , whereas degree-6 NC-SOS closes O5
exactly, establishing a sharp degree-5 to degree-6 NC-SOS phase transition at D = 5.

5

Zero-Float Certificates and Formal Verification in Lean 4.36.0

All computational and formal artifacts are organized in a four-layer verification pipeline:
• Layer 1 (Zero-Float Exact Rational Verifier): src/verify_zero_float.py uses only
Python standard-library exact int and Fraction arithmetic, verified by AST inspection to
contain zero floating-point literals, zero float() casts, and zero numerical-library imports
(AST=(0,0,0)). It independently verifies all 45 strictly positive definite matrices and all
1,045 exact identities with zero residual.
• Layer 2 (Automated Regression and Negative-Control Suite): The test suite
tests/test_m4_paper9.py runs under pytest -W error (8/8 tests passing, zero warnings), including AST purity checks, exact rational vertex and slope tests, and adversarial
negative controls confirming that single-entry perturbations are rejected.

11


Table 2: Summary of the four exact rational certificates verified by Layer 1 (AST=(0,0,0)) and
Layer 3 (Lean 4.36.0 pure kernel). Total: 45 strictly PD matrices, 1,045 exact identities, 0
residual.
Certificate
cert_thm3_allD_top_exactQ.json
cert_thm4_allD_ge4_r23_exactQ.json
cert_D5_F2_even6_exactQ.json
cert_D5_F2_full5_P0toP5_dual_obstruction_exactQ.json
Total

Role

PD Matrices

Exact Identities

Residual

Thm 1.3 (∀D ≥ 4, ∞)
Thm 1.4 (∀D ≥ 4, ∞)
Thm 1.5(a) (D = 5 Even-6)
Thm 1.5(b) (D = 5 Deg-5 Dual)

6 (2–32)
16 (12–38)
17 (4–50)
6 (20–120)

52 (13 × 4)
469 (67 × 7)
524 (172,606 pairs)
68 traces, 6 Hankels

0 / 52
0 / 469
0 / 524
exact Q

Theorems 3–5

45 strictly PD

1,045 identities

0 / 1,045

• Layer 3 (End-to-End Formal Verification in Lean 4.36.0 + Mathlib): Every
theorem and bridge step in Theorems 1.1–1.5 is machine-checked end-to-end in Lean 4.36.0
with lake build –wfail, zero sorry, zero admit, and zero native_decide. To check
the 172, 606 upper-triangular pairs and 17 sparse blocks of Theorem 1.5(a) purely inside the Lean kernel without native_decide, we implemented a bit-packed hexadecimal
Nat.shiftRight/Nat.land stabilizer-orbit witness engine with non-recursive unrolled
binary-tree accessors (IdxTree.g0..g10) verified by decide +kernel. In addition,
CompleteBridges.lean formally verifies direct-sum convexity (convexSum_moments), universal nesting inclusion (nesting_inclusion and universal_strict_nesting_complete),
turning-vertex strict convexity (full_polygon_turning_slopes), explicit all-D real harmonic UNTF realizations (allD_harmonic_untf_realization), a self-contained proof
C ∗ = M∗-tr = H (thm_D4_hexagon_complete), and the spectral-theorem
of Mfin
4
4 = M4
4
Clifford–Gram simplex bridge (clifford_gram_simplex_quantization); and Thm5Free
AlgebraBridge.lean constructs the full tracial, star-invariant, involution-invariant functional yfree on R[Z∗5
2 ], verifies exhaustive sector coverage over all 1, 706 reduced words of
length ≤ 5, and proves thm5_unconditional_free_algebra_deg5_obstruction with zero
symmetry hypotheses on the polynomials and full commutator vanishing. Running #print
axioms (lean/Audit.lean) confirms that all 31 headline theorems depend exclusively on
Lean’s standard axioms (propext, Classical.choice, Quot.sound), with zero sorryAx,
Lean.ofReduceBool, or Lean.trustCompiler.

6

Scope Honesty and Open Problems

To preserve strict epistemic clarity, we explicitly delineate what is proved in this paper versus
what remains open:
1. Intermediate Facets for D ≥ 6 and D = ∞: We have proved the exact four-way
vN
C∗
∗-tr
collapse Mfin
D = MD = MD = MD = PD completely and self-containedly for D = 3
(Theorem 1.2), D = 4 (Theorems 1.3–1.4 and thm_D4_hexagon_complete, independently
recovering the unrefereed companion record [5]), and D = 5 (Theorem 1.5), together with
the lower inclusion PD ⊆ Mfin
D and the universal top and bottom facets for all D ≥ 4 and
∗
C
D = ∞. Whether MD = PD for finite D ≥ 6 (where PD possesses intermediate facets
∗
connecting vD,r and vD,r+1 for 3 ≤ r ≤ D − 2) and whether MC
∞ = P∞ across all infinitely
many facets r ≥ 3 remain open.
2. Minimal NC-SOS Degree Scaling: Theorem 1.5 proves a sharp degree-5 to degree-6
phase transition for the facet (D, r) = (5, 3) (connecting v5,3 and v5,4 ). Determining the
exact minimal NC-SOS degree dmin (D, r) for general (D, r) with 3 ≤ r ≤ D − 2, and in
particular whether dmin (∞, r) grows without bound as r → ∞, remains open.
3. Relation to Gauge Theory: While symmetrized involution commutator moments generalize Z2 lattice Wilson-loop positivity to arbitrary dimension D and arbitrary tracial
12


Table 3: Complete Lean 4.36.0 headline theorem audit (lean/Audit.lean, 31/31 audited theorems, 0 sorry, 0 native_decide, standard axioms only).
Module

Audited Lean 4.36.0 Theorem Identifier

Mathematical Content

SpectralQuantization
SpectralQuantization
SpectralQuantization
SpectralQuantization
SpectralQuantization

simplex_cubic_quantization
vertex_strict_convexity
vertexInf_on_parabola
nonparabolic_rigidity_gap
strict_nesting_violation

Thm 1.1: Integer rank quantization on ∆m
Thm 1.1: Interior slope monotonicity of PD
Thm 1.1: v∞,r on M3 = M22 + M2 − 1
Thm 1.4: Algebraic gap ∆M3 = 1/36 at 1/6
Thm 1.4: Violation −4(D + 1)/(D − 1) < 0

ParallelogramD3
ParallelogramD3
ParallelogramD3
ParallelogramD3

parallelogram_D3_pos_facet
parallelogram_D3_neg_facet
parallelogram_D3_forward_inclusion
parallelogram_D3_four_vertices_realized

Thm 1.2: Single-square 3 − 4M2 + M3 ≥ 0
Thm 1.2: Single-square 3 + 4M2 − M3 ≥ 0
Thm 1.2: M∗-tr
⊆ P3
3
Thm 1.2: All 4 vertices of P3 realized

AllDTopFacet
AllDTopFacet

thm3_allD_top_facet
thm3_inf_top_facet

Thm 1.3: Top facet for every D ≥ 3
Thm 1.3: D = ∞ top facet 2 − 3M2 + M3 ≥ 0

AllDBottomFacetAndInf
AllDBottomFacetAndInf
AllDBottomFacetAndInf
AllDBottomFacetAndInf

thm4_allD_bottom_facet
thm4_inf_bottom_facet
thm4_inf_nonparabolic_rigidity
thm4_strict_nesting

Thm 1.4: Bottom facet for every D ≥ 4
Thm 1.4: D = ∞ flat facet 3 − 4M2 + 3M3 ≥ 0
Thm 1.4: Non-parabolic exclusion ∆M3 = 1/36
Thm 1.4: Strict separation MD ̸⊆ MD+1

OctagonD5PhaseTransition
OctagonD5PhaseTransition
OctagonD5PhaseTransition
OctagonD5PhaseTransition

thm5_D5_F2_bound
antipodalLift_M2, antipodalLift_M3
thm5_D5_octagon_inclusion
thm5_D5_octagon_vertices_realized

Thm 1.5(a): Even-6 38 − 55M2 + 18M3 ≥ 0
Prop. 2.2: Universal ClD ⊗ S lift
Thm 1.5(a): M∗-tr
⊆ O5 (all 8 facets)
5
Thm 1.5(a): All 8 vertices of O5 realized

Thm5DualProof
Thm5DualProof
Thm5DualProof

thm5_degree5_sos_nonneg
thm5_degree5_cannot_certify_O5
thm5_degree5_sharp_obstruction

Thm 1.5(b): Positivity of P0 ..P5 deg-5 SOS
Thm 1.5(b): No deg-5 SOS certifies O5
Thm 1.5(b): Sharp L > −38014223/18000000 gap

CompleteBridges
CompleteBridges
CompleteBridges
CompleteBridges
CompleteBridges
CompleteBridges

convexSum_moments, nesting_inclusion
universal_strict_nesting_complete
full_polygon_turning_slopes
allD_harmonic_untf_realization
thm_D4_hexagon_complete
clifford_gram_simplex_quantization

Direct-sum convexity and MD+1 ⊆ MD
Both directions of MD+1 ⊊ MD (∀D ≥ 3)
Turning-vertex convexity at ±(1, 1), ±vD,2
Real harmonic UNTFs: PD ⊆ Mfin
D (∀D ≥ 3)
∗-tr = H
Self-contained Mfin
4
4 = M4
Spectral-theorem Gram-to-simplex bridge

Thm5FreeAlgebraBridge

thm5_unconditional_free_algebra_deg5_obstruction

Unconditional R[Z∗5
2 ] Reynolds obstruction

C ∗ -algebras, the results of this paper concern abstract free-product involution algebras Z∗D
2
and do not resolve the 4D continuum SU (N ) Yang–Mills existence and mass gap problem.

Reproducibility and Artifact Availability
All exact rational certificates (certs/), the zero-float verifier (src/verify_zero_float.py), the
pytest suite (tests/test_m4_paper9.py), and the complete Lean 4.36.0 formalization (lean/
Quantization9/, lean/Audit.lean, lean/run_lean_checks.sh) are released under the MIT
License at https://github.com/lluiseriksson/m4-paper9-all-d-quantization-lean4.

References
[1] J. J. Benedetto and M. Fickus, Finite normalized tight frames, Adv. Comput. Math. 18
(2003), 357–385.
[2] S. Burgdorf, I. Klep, and J. Povh, Optimization of Polynomials in Non-Commuting Variables,
SpringerBriefs in Mathematics, Springer, 2016.
[3] A. Connes, Classification of injective factors, Ann. of Math. 104 (1976), 73–115.
[4] L. Eriksson, Even-Sector Degree-4 Non-Commutative Sum-of-Squares, Tetrahedral Separation, Universal SU (2) Constant-Link Positivity, and Rank-3 Breakdown in Discrete Lattice
Yang–Mills, AIRR.SCIENCE record ARR-2026-6DN0P3P8QW8HK9N6, 2026.
[5] L. Eriksson, The Exact Hexagonal Joint Moment Body of Four Self-Adjoint Unitary Involutions, the SU (3) Spectral-Deltoid Identity, and Breaking the Two-Invariant 4D Lattice SU (3)
Floor Barrier, AIRR.SCIENCE record ARR-2026-7TJMMEVSNE8VC8N2, 2026.
13


[6] S. Gershgorin, Über die Abgrenzung der Eigenwerte einer Matrix, Izv. Akad. Nauk SSSR
Ser. Mat. 6 (1931), 749–754.
[7] J. W. Helton, “Positive” noncommutative polynomials are sums of squares, Ann. of Math.
156 (2002), 675–694.
[8] Z. Ji, A. Natarajan, T. Vidick, J. Wright, and H. Yuen, MIP∗ = RE, Commun. ACM 64
(2021), 131–138; arXiv:2001.04383.
[9] I. Klep and M. Schweighofer, Connes’ embedding conjecture and sums of Hermitian squares,
Adv. Math. 217 (2008), 1816–1837.
[10] F. Lukács, Verschärfung des ersten Mittelwertsatzes der Integralrechnung für rationale Polynome, Math. Z. 2 (1918), 295–305.
[11] S. Pironio, M. Navascués, and A. Acín, Convergent relaxations of polynomial optimization
problems with noncommuting variables, SIAM J. Optim. 20 (2010), 2157–2180.
[12] V. Powers and B. Reznick, Polynomials that are positive on an interval, Trans. Amer. Math.
Soc. 352 (2000), 4677–4692.
[13] L. R. Welch, Lower bounds on the maximum cross correlation of signals, IEEE Trans. Inform.
Theory 20 (1974), 397–399.

14
