# The Action–Memory Diamond: Exact Resource Regions for Passive Matrix Networks

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1CYF5ZA33T9A2AD6/](https://airr.science/papers/ARR-2026-1CYF5ZA33T9A2AD6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1CYF5ZA33T9A2AD6/ARR-2026-1CYF5ZA33T9A2AD6-v2.pdf](https://airr.science/papers/ARR-2026-1CYF5ZA33T9A2AD6/ARR-2026-1CYF5ZA33T9A2AD6-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1CYF5ZA33T9A2AD6` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, rational inner matrix, Wigner-Smith delay, McMillan degree, Blaschke-Potapov product, boundary Nevanlinna-Pick interpolation
- **AIRR-RATING-1.4 Screening:** 3.60/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261cyf5za33t9a2ad6.v2](https://n2t.net/ark:/77985/a1arr20261cyf5za33t9a2ad6.v2)

## How to Cite

> Lluis Eriksson (2026). The Action–Memory Diamond: Exact Resource Regions for Passive Matrix Networks. AIRR.SCIENCE, ARR-2026-1CYF5ZA33T9A2AD6 (v2). https://airr.science/papers/ARR-2026-1CYF5ZA33T9A2AD6/

```bibtex
@article{arr_2026_1cyf5za33t9a2ad6,
  author  = {Lluis Eriksson},
  title   = {{The Action–Memory Diamond: Exact Resource Regions for Passive Matrix Networks}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1CYF5ZA33T9A2AD6 (v2)},
  url     = {https://airr.science/papers/ARR-2026-1CYF5ZA33T9A2AD6/},
}
```

## Abstract

A passive lossless network pays two coupled costs when it rotates a signal subspace over a frequency arc: a continuous Wigner–Smith trace action and an integer McMillan memory. Classical Grassmannian length bounds and rational-inner degree identities constrain these resources separately. Within the stated class of N×N (N ≥ 1) finite rational inner transfer matrices regular on the unit circle T, we determine their joint attainable region exactly. Fix 1 ≤ k ≤ N and two k-planes X, Y in Gr(k, N) with principal angles β₁ ≥ … ≥ βₖ ≥ 0, set B = Σⱼ βⱼ, and let r = #{j: βⱼ > 0}. For an arc I = [θ₀, θ₁] of length 0 < θ₁ − θ₀ < 2π (ζₘ = e^{iθₘ}) and a finite rational inner S of McMillan degree at most d ∈ ℕ₀ satisfying S(ζ₀)X = X and S(ζ₁)X = Y, define the arc action A_I(S) = ∫_I tr Q(θ) dθ, where Q(θ) = −i S(e^{iθ})* ∂_θ S(e^{iθ}) ⪰ 0. If B > 0, the exact feasible set of pairs (A, d) is d ≥ r and 2B ≤ A ≤ 2πd − 2B. Both faces are attained. Equivalently, for A ≥ 2B, d_min(A) = max{r, ⌈(A + 2B)/(2π)⌉}. The upper face is a quantized return cost: the complementary arc must rotate the subspace back, while the full-circle trace action is exactly 2π times the McMillan degree. Sufficiency is proved constructively by an explicit closed-form compiler of normalized rank-one Blaschke–Potapov gates realizing every interior point and both faces, including rank-deficient and orthogonal cases. When the endpoint subspaces coincide (B = 0), the attainable action set changes discontinuously to {0} for d = 0 and [0, 2πd) (upper endpoint open) for d ≥ 1; the trivial edge case k = 0 obeys the same B = 0 law. We further derive fail-closed one-sided noisy degree certificates under explicit nonnegative lower angle bounds and exhibit a multi-frequency boundary warning using classical tangential boundary Nevanlinna–Pick theory: three mutually orthogonal target lines at cube roots of unity each admit degree-one pairwise interpolants yet jointly require minimum degree two, witnessed both by an exact positive semidefinite Pick completion with spectrum (2, 1, 0) and gauge-independent cycle phase arg(P₀₁P₁₂P₂₀) = π/2 and by an explicit two-factor Blaschke–Potapov realization. The order-theoretic and algebraic diamond equivalences, the greedy surplus phase allocator, the Potapov intersection-dimension induction, the algebraic monotonicity of the noisy certificates (conditional on Theorem 3.1), and the exact Z[√3, i] three-node Pick spectrum and rank-1 obstruction are machine-checked in standalone zero-Mathlib Lean 4.36.0 (0 sorry, 0 warnings, 0 custom axioms), complemented by an AST-audited zero-float SymPy script and a separated numerical campaign archived at https://github.com/lluiseriksson/action-memory-diamond-passive-networks-v2 (release v1.0.6).

## Full Text

AIRR.SCIENCE · ARR-2026-1CYF5ZA33T9A2AD6 v2 [Mathematical Physics] 5 Dec 2026

The Action–Memory Diamond:
Exact Resource Regions for Passive Matrix Networks
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

5 December 2026

Abstract
A passive lossless network pays two coupled costs when it rotates a signal subspace over
a frequency arc: a continuous Wigner–Smith trace action and an integer McMillan memory.
Classical Grassmannian length bounds and rational-inner degree identities constrain these
resources separately. Within the stated class of N × N (N ≥ 1) finite rational inner transfer
matrices regular on the unit circle T, we determine their joint attainable region exactly. Fix
1 ≤ k ≤ N and two k-planes X, Y ∈ Gr(k, N ) with principal angles β1 ≥ · · · ≥ βk ≥ 0, set
Pk
B = j=1 βj , and let r = #{j : βj > 0}. For an arc I = [θ0 , θ1 ] of length 0 < θ1 − θ0 < 2π
(ζm = eiθm ) and a finite rational inner S of McMillan degreeR at most d ∈ N0 satisfying
S(ζ0 )X = X and S(ζ1 )X = Y , define the arc action AI (S) = I tr Q(θ) dθ, where Q(θ) =
−iS(eiθ )∗ ∂θ S(eiθ ) ⪰ 0. If B > 0, the exact feasible set of pairs (A, d) is
d ≥ r,

2B ≤ A ≤ 2πd − 2B.

Both faces are attained. Equivalently, for A ≥ 2B,

 
A + 2B
dmin (A) = max r,
.
2π
The upper face is a quantized return cost: the complementary arc must rotate the subspace
back, while the full-circle trace action is exactly 2π times the McMillan degree. Sufficiency is
proved constructively by an explicit closed-form compiler of normalized rank-one Blaschke–
Potapov gates realizing every interior point and both faces, including rank-deficient and
orthogonal cases. When the endpoint subspaces coincide (B = 0), the attainable action set
changes discontinuously to {0} for d = 0 and [0, 2πd) (upper endpoint open) for d ≥ 1; the
trivial edge case k = 0 obeys the same B = 0 law.
We further derive fail-closed one-sided noisy degree certificates under explicit nonnegative
lower angle bounds and exhibit a multi-frequency boundary warning using classical tangential
boundary Nevanlinna–Pick theory: three mutually orthogonal target lines at cube roots of
unity each admit degree-one pairwise interpolants yet jointly require minimum degree two,
witnessed both by an exact positive semidefinite Pick completion with spectrum (2, 1, 0)
and gauge-independent cycle phase arg(P01 P12 P20 ) = π/2 and by an explicit two-factor
Blaschke–Potapov realization. The order-theoretic and algebraic diamond equivalences, the
greedy surplus phase allocator, the Potapov intersection-dimension induction, the algebraic
√
monotonicity of the noisy certificates (conditional on Theorem 3.1), and the exact Z[ 3, i]
three-node Pick spectrum and rank-1 obstruction are machine-checked in standalone zeroMathlib Lean 4.36.0 (0 sorry, 0 warnings, 0 custom axioms), while the analytic Grassmann
geodesic, Blaschke–Potapov, and boundary Pick pillars are proved analytically in the text
and the closed-form trigonometric synthesis formulas and exact unitary realizations are
verified symbolically by an AST-audited zero-float SymPy script alongside a separated
numerical campaign archived at https://github.com/lluiseriksson/action-memory-d
iamond-passive-networks-v2 (release v1.0.6).

1


(a) Action--Memory Diamond (β = (π/3, π/6, 0))

Attainable region (B, r)
Upper return face 2πd − 2B
Lower forward face 2B
Compiled interior (d = 3, A = 4π)

30
25
20

2.0

Eigenvalue of P

35

Attainable arc action A

(b) 3-Node Cyclic Obstruction (rank = 2)

Forbidden
(d < r = 2)

15
10

P01P12P20 =

1.5

arg = π/2

i
3√ 3

⇒ rank P ≥ 2

1

1.0
0.5

5
0

2

1

2

3

4

McMillan degree budget d

5

6

0.0

0
λ1

λ2

3-node cyclic Pick eigenvalue

λ3

Figure 1: (a) Exact Action–Memory Diamond D(B, r) for β = (π/3, π/6, 0) (B = π/2, r = 2).
The lower face A = 2B is the forward Grassmann trace cost and the upper face A = 2πd − 2B
reserves the same cost for the complementary return arc. (b) Exact three-node cyclic Grassmann–
Pick completion P of Proposition 9.1: spectrum (2, 1, 0) and rank 2, even though every pair
has minimum degree 1; its gauge-invariant cycle product has phase π/2.
Keywords: rational inner matrix; Wigner–Smith delay; McMillan degree; Blaschke–Potapov
product; Grassmannian; passive network; boundary Nevanlinna–Pick interpolation; formal
verification.

1

One routing event, two coupled resources

For a passive lossless (conservative, finite-dimensional, discrete-time) network, the boundary
transfer matrix S(eiθ ) ∈ U (N ) is unitary on the unit circle T = {z ∈ C : |z| = 1} and its
Wigner–Smith proper-delay matrix
Q(θ) = −i S(eiθ )∗

d
S(eiθ )
dθ

(1)

is Hermitian positive semidefinite (Q(θ) ⪰ 0). The arc integral of tr Q measures a continuous
dwell-time or phase-action resource. The McMillan degree degMcM S counts the minimal internal
state-space dimension of a conservative realization and is integer valued [9, 7].
These two resources cannot be chosen independently. Rotating a k-dimensional signal
subspace over an observed frequency arc costs forward trace action. Less obviously, periodicity
of S(eiθ ) on T forces the same passive network to return the subspace on the complementary arc.
Because the total full-circle trace action is quantized by determinant winding to 2π degMcM S,
the forward and return journeys share a finite phase budget. This coupling converts two classical
one-sided bounds into the exact closed diamond shown in Figure 1(a).
Grassmannian symmetric-gauge metrics and optimal unitary/Grassmann paths are classical [11, Thm. 1], [2, Thms. 16 and 20]; see also the recent projector differential formulation [8,
Sec. IV.4]. Rank-one Blaschke–Potapov factorization and tangential boundary all-pass interpolation are likewise classical [10], [1, Thm. 3.1], [5, Thms. 4.7, 5.1, and 8.2], [4, Thm. 1 and Sec. 4.4].
General rational matrix interpolation with stability and minimum-degree constraints is also
classical [3]. Table 1 summarizes the exact scope distinction against these closest precedents,
and Table 2 records the theorem-level non-overlap with the immediately preceding paper [6].
What is and is not claimed. Theorem 3.1 applies strictly to square (N × N , N ≥ 1)
finite rational inner transfer matrices regular on T. It does not cover lossy or active networks,
2


Precedent

Established ingredient

Not addressed there

Qiu–Zhang–Li [11]

Symmetric-gauge
Grassmann metrics
Optimal unitary and
Grassmann paths

Positive delay, rational degree, and complementaryarc budget
Inner analyticity, winding quantization, and converse synthesis

Rank-one factorization and
degree
Matrix tangential boundary
interpolation
Stability and McMillan
degree for rational
interpolants
All-pass design with
nodewise group-delay
optimization

Exact joint action–degree region under endpoint
subspace data
Arc-integrated action and forward/return geometry
Inner subspace endpoints and prescribed arc-action
region

Antezana–
Larotonda–
Varela [2]
Potapov; Alpay et
al. [10, 1]
Bolotnikov–Dym [5]
Ball–Kim [3]
Bharath et al. [4]

Closed action–degree diamond and explicit twoface compiler

Table 1: Closest literature precedents and scope distinction. Each cited source supplies the
listed ingredient; within these sources we did not locate an exact joint attainable-region theorem
coupling arc-integrated trace delay and McMillan degree under endpoint subspace constraints.
Question

Preceding paper [6]

Present paper (v2)

Continuous
two-node data

Exact modal region 2β ≺w q for
absolutely continuous
positive-generator paths
Minimum degree r and
construction on the lower face
A = 2B
Pick–Wigner–Smith Gram/rank
theorem for unitary values and
local derivatives
Separate lower certificates for
modal action and hidden-state
rank

No new modal-profile claim; scalar trace action
in the finite rational-inner class

Rational two-node
memory
Multi-node
information
Robust and formal
certification

Complete iff region in (A, d), including the
upper return face, all interior points, and the
discontinuous B = 0 limit
Gauge-quotiented subspace corollary and exact
three-line cyclic obstruction (no new general
Pick theorem)
Joint feasibility/falsification for (A, d) with
explicit β j ≥ 0, cycle-product witness,
Lean 4.36.0 and zero-float SymPy audit

Table 2: Theorem-level non-overlap with the immediately preceding paper [6]. The earlier
modal theorem is finer in spectral profile; the present theorem is stronger specifically in its
exact coupling of total arc action to integer McMillan degree.
singular inner factors, nonrational continuous-time propagation delays, or non-Markovian
baths. The quantity AI (S) is integrated Wigner–Smith trace delay, not thermodynamic work.
Proposition B.1 in Appendix B is a gauge-quotient corollary of classical tangential boundary
Nevanlinna–Pick theory [5], used here solely to establish the concrete three-node separation in
Proposition 9.1. In Section 10, we separate what is machine-checked in Lean 4.36.0 (all algebraic
diamond equivalences, Minkowski-sum compiler soundness, Potapov intersection induction,
noisy certificates, and the exact 3-node Pick spectrum and obstruction) from the classical
analytic ingredients proved in Sections 4–6 and Appendices A–B.

2

Setup and notation

Let N ≥ 1 be an integer, let I = [θ0 , θ1 ] ⊂ R be a proper positively oriented arc satisfying
0 < θ1 − θ0 < 2π, write ζ0 = eiθ0 and ζ1 = eiθ1 , and let d ∈ N0 = {0, 1, 2, . . . } be a degree
budget. Let S be an N × N finite rational inner matrix function, i.e., a rational matrix function
analytic on the closed unit disk D with S(z)∗ S(z) = IN for all z ∈ T. (By boundedness on D,
3


every rational inner matrix function is automatically analytic on D and hence regular on T; we
retain the phrase “regular on T” only to keep boundary evaluation and smoothness of Q(θ)
explicit.) Its McMillan degree is denoted n = degMcM S ∈ N0 .
Fix a subspace dimension k with 1 ≤ k ≤ N (the trivial edge case k = 0 is recorded explicitly
in Theorem 3.1 and Section 6). Fix X ∈ Gr(k, N ) and set Y0 = S(ζ0 )X and Y1 = S(ζ1 )X. Let
π
≥ β1 ≥ β2 ≥ · · · ≥ βk ≥ 0
2
be the canonical (principal) angles between Y0 and Y1 , and define
B=

k
X

r = #{j ∈ {1, . . . , k} : βj > 0} = k − dim(Y0 ∩ Y1 ).

βj ,

(2)

j=1

Note that 0 ≤ r ≤ min(k, N − k) and 0 ≤ B ≤ π2 r. The arc action of S on I is
AI (S) =

Z θ1
θ0

tr Q(θ) dθ.

(3)

For every finite rational inner S regular on T, Q(θ) ⪰ 0 everywhere on T and the full-circle
trace action satisfies the classical winding–degree quantization identity
Z 2π
0

tr Q(θ) dθ = 2π wind(det S) = 2π degMcM S,

(4)

which follows directly from a minimal rank-one Blaschke–Potapov factorization S(z) =
F1 (z) · · · Fn (z)U0 [10], [1, Thm. 3.1] (for square finite rational inner matrices, the minimal
Blaschke–Potapov factor count n, the determinant winding wind(det S), and the McMillan
degree degMcM S all coincide; see Appendix A.3).

3

The exact action–memory diamond

Theorem 3.1 (Exact action–memory diamond). Let N ≥ 1, let I = [θ0 , θ1 ] be a proper arc
(0 < θ1 − θ0 < 2π), let d ∈ N0 , and let X, Y ∈ Gr(k, N ) with 1 ≤ k ≤ N have principal-angle
invariants (B, r) defined by (2).
1. If B > 0 (which implies 1 ≤ r ≤ min(k, N − k) and hence N ≥ 2), there exists an N × N
finite rational inner matrix S, regular on T, satisfying
S(ζ0 )X = X,

S(ζ1 )X = Y,

degMcM S ≤ d,

AI (S) = A,

if and only if
d≥r

2B ≤ A ≤ 2πd − 2B.

and

(5)

2. If B = 0 (i.e., Y = X), the exact attainable set of (A, d) is
(d ≥ 0 and A = 0)

or

(d ≥ 1 and 0 < A < 2πd).

(6)

Equivalently, for d = 0 the attainable action set is {0}, and for d ≥ 1 it is the half-open
interval [0, 2πd).
3. In the trivial edge case k = 0 (X = Y = {0}, B = 0, r = 0), the subspace constraints hold
vacuously and the attainable (A, d) region is again exactly (6).
For both items 1 and 2, realizing an arbitrary prescribed pair of endpoint k-planes (Y0 , Y1 )
(with canonical angles βj ) reduces to the normalized statement above: choose any constant
unitary U0 ∈ U (N ) with U0 X = Y0 , apply the theorem to (X, U0∗ Y1 ) (which shares the same
canonical angles βj ), and left-multiply the resulting transfer by U0 ; this leaves degMcM S and
Q(θ) unchanged while achieving S(ζ0 )X = Y0 and S(ζ1 )X = Y1 .
4


Corollary 3.2 (Exact least memory at prescribed action). Under the hypotheses of Theorem 3.1:
1. If B > 0 and A ≥ 2B, the minimum McMillan degree realizing arc action A is


dmin (A) = max r,


A + 2B
2π


.

(7)

A > 0.

(8)

2. If B = 0 (including k = 0), then dmin (0) = 0 and
A
+ 1,
dmin (A) =
2π


Three structural features stand out. First, both faces in (5) are closed and attained,
including when some or all angles are orthogonal (βj = π/2). Second, an arbitrarily small
positive angle forces at least one unit of memory (for a single positive principal angle, r = 1 and
B = β > 0, one has dmin (2β) = 1 for every β > 0), whereas at B = 0, A = 0 the degree drops
discontinuously to zero. Third, the open upper endpoint in (6) is sharp: every nonconstant
finite rational inner matrix has strictly positive trace delay at every point of the nonempty
complementary arc, so A = 2πd is unattainable when B = 0 and d ≥ 1.

4

Necessity: the return arc spends the missing action

We begin with a self-contained trace version of the positive-generator Grassmann speed limit.
Lemma 4.1 (Positive-generator subspace speed). Let U : [a, b] → U (N ) be a piecewise-C 1 (more
generally, absolutely continuous) unitary path with generator H(t) = −iU (t)∗ U̇ (t) ⪰ 0 almost
everywhere. Fix a reference k-plane X0 ∈ Gr(k, N ) (1 ≤ k ≤ N ) and set X(t) = U (t)X0 for
t ∈ [a, b]. If β1 , . . . , βk are the canonical angles between the endpoint subspaces X(a) = U (a)X0
and X(b) = U (b)X0 , then
2

k
X

βj ≤

Z b
a

j=1

tr H(t) dt.

(9)

Proof. Let P0 be the orthogonal projector onto X0 and set P (t) = U (t)P0 U (t)∗ , which is the
orthogonal projector onto X(t) = U (t)X0 . Differentiating yields Ṗ (t) = iU (t)[H(t), P0 ]U (t)∗ .
Write H(t) in block form relative to the fixed decomposition P0 ⊕ (I − P0 ) as
!

H(t) =

H11 (t) K(t)
K(t)∗ H22 (t)

⪰0

(equivalently, write the left generator H̃(t) = U (t)H(t)U (t)∗ = −iU̇ (t)U (t)∗ relative to P (t) ⊕
(I − P (t))). Since U (t) is unitary, the trace norm of Ṗ (t) equals
∥Ṗ (t)∥1 = ∥[H(t), P0 ]∥1 =

0
−K(t)
K(t)∗
0

!

= 2∥K(t)∥∗ .
1

By positive semidefiniteness of H(t) (verified in full in Appendix A.1),
2∥K(t)∥∗ ≤ tr H11 (t) + tr H22 (t) = tr H(t).
To convert this pointwise bound into (9) directly for any absolutely continuous path without
appealing to Finsler geodesic uniqueness or unitary mollification, recall that d1 (E, F ) =
Pk
j=1 βj (E, F ) is a metric on Gr(k, N ) [11, Thm. 1] (satisfying the triangle inequality) and that

5


∥PE − PF ∥1 = 2 kj=1 sin δj (E, F ) by the CS decomposition of two rank-k projectors. For any
partition a = t0 < t1 < · · · < tM = b, the triangle inequality gives
P

2

k
X


βj X(a), X(b) ≤

M
X

2 d1 X(tm−1 ), X(tm ) .


m=1

j=1

By uniform continuity of P on [a, b], the maximum adjacent principal angle ηM = maxm,j δm,j
satisfies ηM → 0 as the mesh maxm (tm − tm−1 ) →
0. If ηM = 0 then P is constant on the
Rb
partition (so βj = 0 and (9) holds trivially as 0 ≤ a tr H(t) dt); for sufficiently fine partitions
with ηM ∈ (0, π/2), the elementary bound δ ≤ sinηMηM sin δ on [0, ηM ] and the fundamental
theorem of calculus for absolutely continuous P give
2

k
X
j=1

βj ≤

M
ηM X
ηM
∥P (tm ) − P (tm−1 )∥1 ≤
sin ηM m=1
sin ηM

Z b
a

∥Ṗ (t)∥1 dt ≤

ηM
sin ηM

Z b
a

tr H(t) dt.

Letting the mesh shrink to 0 sends ηM / sin ηM → 1 and yields (9) directly (matching the
trace-norm Finsler length bound of [2, Thm. 20]).
Proof of necessity in Theorem 3.1. Let S be an N × N finite rational inner matrix regular on T
of McMillan degree n = degMcM S ≤ d, satisfying S(ζ0 )X = X, S(ζ1 )X = Y , and AI (S) = A.
Case B > 0. Applying Lemma 4.1 to U (θ) = S(eiθ ) with reference subspace X0 = X
on I = [θ0 , θ1 ] (endpoints X(θ0 ) = S(ζ0 )X = X and X(θ1 ) = S(ζ1 )X = Y ) immediately
gives A ≥ 2B. On the complementary positively oriented arc I c = [θ1 , θ0 + 2π], applying
Lemma 4.1 to the same path U (θ) = S(eiθ ) with the same reference subspace X0 = X connects
X(θ1 ) = S(ζ1 )X = Y back to X(θ0 + 2π) = S(ζ0 )X = X, which has the same canonical angles
β1 , . . . , βk . By (4), its arc action on I c is 2πn − A. Hence Lemma 4.1 on I c gives
2πn − A ≥ 2B.

(10)

Since n ≤ d, we obtain A ≤ 2πn − 2B ≤ 2πd − 2B.
To show n ≥ r, write the Blaschke–Potapov factorization of S [10, 1] with the constant
unitary placed on the right:
S(z) = Pn (z) U0 ,

Pn (z) = F1 (z)F2 (z) · · · Fn (z),

U0 ∈ U (N ),

where each Fj (z) = IN + (bj (z) − 1)uj u∗j is a rank-one Blaschke–Potapov factor (bj a scalar
degree-one Blaschke factor, ∥uj ∥ = 1). Define the partial products Pj (z) = F1 (z) · · · Fj (z)
(with P0 (z) = IN ) and the transport unitaries Rj = Pj (ζ1 )Pj (ζ0 )∗ . Because U0 cancels in the
right-factored product,
S(ζ1 )S(ζ0 )∗ = Pn (ζ1 )U0 U0∗ Pn (ζ0 )∗ = Pn (ζ1 )Pn (ζ0 )∗ = Rn
maps Y0 = S(ζ0 )X = X to Y1 = S(ζ1 )X = Y . (If one instead places the constant unitary on
the left as S(z) = U0 P̃n (z), then S(ζ1 )S(ζ0 )∗ = U0 R̃n U0∗ is unitarily conjugate to R̃n , which
preserves the rank-one-gate decomposition below.) Now observe the exact recursion
Rj = Pj−1 (ζ1 ) Fj (ζ1 )Fj (ζ0 )∗ Pj−1 (ζ1 )∗ Rj−1 .


Because Fj (ζ1 )Fj (ζ0 )∗ = IN + (bj (ζ1 )bj (ζ0 ) − 1)uj u∗j is a rank-one unitary gate, its unitary
conjugate in brackets is also a rank-one gate IN + (λj − 1)vj vj∗ with |λj | = 1 and ∥vj ∥ = 1. By
Appendix A.2, each rank-one gate decreases the intersection dimension of two k-planes by at
most 1, so by induction dim(X ∩ Y ) = dim(X ∩ Rn X) ≥ k − n. Since r = k − dim(X ∩ Y ), it
follows that d ≥ n ≥ r.
Case B = 0 (including k = 0). Since Q(θ) ⪰ 0, we have A ≥ 0. If n = 0, then S is constant,
so Q ≡ 0 and A = 0. If n ≥ 1 (which requires d ≥ 1), then by Appendix A.3 the trace delay
tr Q(θ) is strictly positive at every θ ∈ T. Since both I and I c have strictly positive length,
0 < A < 2πn ≤ 2πd. This proves necessity in all cases of Theorem 3.1.
6


5

Two exact one-gate lemmas

Sufficiency rests on two elementary exact gate constructions. We state both with complete
hypotheses and closed-form parameters.
Lemma 5.1 (Any proper-arc scalar phase). For a proper arc I = [θ0 , θ1 ] of half-width γ =
(θ1 − θ0 )/2 ∈ (0, π) and every δ ∈ (0, 2π), there exists a scalar degree-one Blaschke factor b
regular on T such that
b(ζ0 ) = 1,

Z

b(ζ1 ) = eiδ ,

I

−i b(eiθ ) ∂θ b(eiθ ) dθ = δ.

Proof. Rotate the frequency coordinate by the arc midpoint θc = (θ0 + θ1 )/2 so that I becomes
[−γ, γ]. For bρ (z) = (z − ρ)/(1 − ρz) with real zero ρ ∈ (−1, 1), the boundary phase derivative
is the Poisson kernel pρ (θ) = (1 − ρ2 )/|eiθ − ρ|2 > 0, whose exact antiderivative on (−π, π) is
1+ρ
2 arctan 1−ρ
tan(θ/2) . Thus the unwrapped phase advance over [−γ, γ] is
1+ρ
γ
,
δρ = 4 arctan
tan
1−ρ
2


(11)

which increases strictly and continuously from 0 to 2π as ρ ranges over (−1, 1). Inverting (11)
gives the unique closed-form real zero
ρ=

tan(δ/4) − tan(γ/2)
∈ (−1, 1).
tan(δ/4) + tan(γ/2)

(12)

Setting b(z) = bρ (e−iγ )−1 bρ (e−iθc z) (where bρ (e−iγ )−1 = bρ (e−iγ ) since |bρ (e−iγ )| = 1) normalizes b(ζ0 ) = 1 and achieves b(ζ1 ) = eiδ with unwrapped arc integral equal to δ.
Lemma 5.2 (Exact rank-one line gate). Let N ≥ 2, let x, y ∈ CN be unit vectors spanning two
lines with canonical angle α ∈ (0, π/2] (so |⟨x, y⟩| = cos α), and let δ ∈ [0, 2π]. There exists a
unit vector v ∈ CN such that the rank-one unitary gate
W = IN + (eiδ − 1)vv ∗
maps Cx onto Cy (i.e., W x ∈ Cy) if and only if
2α ≤ δ ≤ 2π − 2α.

(13)

Proof. Adjusting y by a unimodular scalar, write y = cos α x + sin α x⊥ where x⊥ ∈ CN is a
unit vector orthogonal to x.
Necessity. Suppose W x = x + (eiδ − 1)⟨v, x⟩v ∈ Cy for some unit vector v ∈ CN . Because
α > 0, the vectors x and y are linearly independent, so W x ∈
/ Cx. Consequently (eiδ −1)⟨v, x⟩ =
̸
iδ
0, which forces both e ̸= 1 and ⟨v, x⟩ =
̸ 0. Solving directly for v gives
v=

Wx − x
(eiδ − 1)⟨v, x⟩

∈ span{x, y} = span{x, x⊥ }.

Multiplying v by a unimodular phase leaves vv ∗ invariant, so we may write v = cos η x +
eiφ sin η x⊥ with η ∈ [0, π/2] and φ ∈ R. Direct expansion gives
h

i

(14)

|⟨x, W x⟩|2 = cos2 (δ/2) + sin2 (δ/2) cos2 (2η) = 1 − sin2 (δ/2) sin2 (2η).

(15)

W x = eiδ/2 cos(δ/2) + i sin(δ/2) cos(2η) x + ieiφ sin(δ/2) sin(2η) x⊥ ,


and therefore

7


Since W x ∈ Cy implies |⟨x, W x⟩|2 = cos2 α = 1 − sin2 α, we obtain sin2 (δ/2) sin2 (2η) = sin2 α,
whence sin α ≤ | sin(δ/2)|. Because δ ∈ [0, 2π] implies sin(δ/2) ≥ 0 and α ∈ (0, π/2], this is
equivalent to (13).
Sufficiency. Conversely, assume (13); since α > 0, we have δ ∈ (0, 2π) and sin(δ/2) ≥
sin α > 0. Define η ∈ (0, π/2) explicitly by
t = cos η =
2

1−

q

1 − sin2 α/ sin2 (δ/2)
√

2

,

q

cos(2η) = 2t−1 = − 1 − sin2 α/ sin2 (δ/2). (16)

(The opposite sign + · is equally valid.) Then sin(2η) = sin α/ sin(δ/2) > 0 and | cos(δ/2) +
i sin(δ/2) cos(2η)| = cos α. If α ∈ (0, π/2), choose the unit phase eiφ explicitly by
eiφ = −i

cos(δ/2) + i sin(δ/2) cos(2η)
;
cos α

(17)

if α = π/2, then (13) forces δ = π, t = 1/2, cos(2η) = 0, and any φ ∈ R (e.g., φ = 0) works.
Substituting (16)–(17) into (14) aligns the x- and x⊥ -components to exact ratio cos α : sin α,
yielding W x ∈ Cy in all cases, including both boundary equalities δ = 2α and δ = 2π − 2α.

6

Sufficiency: compiling every point of the diamond

Proof of sufficiency in Theorem 3.1 and Corollary 3.2. Case B > 0 (1 ≤ k ≤ N ). By the
CS decomposition of the pair (X, Y ), there exist orthonormal vectors x1 , . . . , xr ∈ X and
⊥
⊥ spanning r mutually orthogonal two-dimensional principal planes such
x⊥
1 , . . . , xr ∈ X
that X = (X ∩ Y ) ⊕ span{x1 , . . . , xr } and Y = (X ∩ Y ) ⊕ span{y1 , . . . , yr }, where yj =
cos βj xj + sin βj x⊥
j for j = 1, . . . , r. Only the r positive angles require gates.
Fix an integer n with r ≤ n ≤ d and any A satisfying
2B ≤ A ≤ 2πn − 2B.

(18)

Choose positive integers q1 , . . . , qr ≥ 1 summing to n, and subdivide each principal angle βj
into qj positive increments βj = αj1 + · · · + αjqj with 0 < αjℓ ≤ π/2 (for example, equal
subdivisions αjℓ = βj /qj ). Along the j-th principal geodesic, define intermediate unit vectors
P
P
wj,ℓ = cos( m≤ℓ αjm ) xj + sin( m≤ℓ αjm ) x⊥
j for ℓ = 0, . . . , qj , so wj,0 = xj , wj,qj = yj , and
the angle between wj,ℓ−1 and wj,ℓ is αjℓ .
By Lemma 5.2, the phase δjℓ assigned to step (j, ℓ) may take any value in the nonempty
interval [2αjℓ , 2π − 2αjℓ ] ⊂ (0, 2π). The Minkowski sum of these n intervals is
qj
r X
X





[2αjℓ , 2π − 2αjℓ ] = 2

j=1 ℓ=1

X

αjℓ , 2πn − 2

j,ℓ

X

αjℓ  = [2B, 2πn − 2B].

j,ℓ

Hence phases δjℓ ∈ [2αjℓ , 2π − 2αjℓ ] exist with j,ℓ δjℓ = A. For each (j, ℓ), Lemma 5.1 yields
a normalized scalar Blaschke factor bjℓ with bjℓ (ζ0 ) = 1, bjℓ (ζ1 ) = eiδjℓ , and arc action δjℓ ;
Lemma 5.2 yields a unit vector vjℓ ∈ span{xj , x⊥
j } whose gate maps Cwj,ℓ−1 to Cwj,ℓ . Define
the rank-one Blaschke–Potapov factor
P

∗
Bjℓ (z) = IN + (bjℓ (z) − 1) vjℓ vjℓ
,

and multiply the factors in physical order along each principal plane:
S(z) =

r 
Y


Bj,qj (z) · · · Bj,1 (z) .

j=1

Because the r principal planes are mutually orthogonal and orthogonal to X ∩ Y , the plane
blocks commute pairwise and act as the identity on X ∩ Y . At ζ0 , every factor equals IN ,
8


so S(ζ0 ) = IN and S(ζ0 )X = X. At ζ1 , Bj,qj (ζ1 ) · · · Bj,1 (ζ1 ) carries Cxj sequentially through
Cwj,1 , . . . , Cwj,qj = Cyj , so S(ζ1 )X = Y .
The product S is finite rational inner and regular on T. Its delay matrix Q(θ) is a sum of
∗ , so tr Q(θ) = P p (θ −θ )
unitary conjugates of the positive rank-one delays pρjℓ (θ −θc )vjℓ vjℓ
c
j,ℓ ρjℓ
P
Q
and AI (S) = j,ℓ δjℓ = A. Its determinant is det S(z) = j,ℓ bjℓ (z), which has winding n,
so degMcM S = n ≤ d by (4). Taking the union of (18) over r ≤ n ≤ d covers the entire
diamond (5).
Case B = 0 (1 ≤ k ≤ N or k = 0). If A = 0, the constant transfer S(z) ≡ IN has
degMcM S = 0 ≤ d and AI (S) = 0. If d ≥ 1 and 0 < A < 2πd, set n = ⌊A/(2π)⌋ + 1 ∈ {1, . . . , d}
and δ = A/n ∈ (0, 2π). Pick a unit vector v0 ∈ X when k ≥ 1, or any unit vector v0 ∈ CN
when k = 0 (which always exists since N ≥ 1). Using Lemma 5.1 for phase δ, define
S(z) = (IN + (b(z) − 1)v0 v0∗ )n = IN + (b(z)n − 1)v0 v0∗ . Then S(ζ0 ) = IN , S(ζ1 ) acts on
Cv0 by a scalar phase and fixes v0⊥ (hence preserves X for k ≥ 1 and vacuously for k = 0),
degMcM S = n ≤ d, and AI (S) = nδ = A.
Finally, Corollary 3.2 follows directly from the equivalence A ≤ 2πd − 2B ⇐⇒ d ≥
⌈(A + 2B)/(2π)⌉ for B > 0 and A < 2πd ⇐⇒ d ≥ ⌊A/(2π)⌋ + 1 for B = 0, A > 0 (both
machine-checked in Lean 4.36.0).
Remark 6.1 (Closed-form greedy compiler). The proof of Theorem 3.1 is directly algorithmic
and requires no numerical optimization. Given any feasible (A, d) with B > 0, take n = d,
set q1 = 1 + (n − r) and qj = 1 for j ≥ 2, and use equal subdivisions αjℓ = βj /qj . Initialize
every gate phase at its lower bound 2αjℓ and greedily distribute the surplus A − 2B across gate
capacities 2π − 4αjℓ . Equations (12), (16), and (17) then return every Blaschke zero ρjℓ and
unit vector vjℓ in closed form (with Lemma 5.2’s explicit orthogonal branch δjℓ = π, t = 1/2,
φ = 0 whenever αjℓ = π/2, avoiding the 0/0 denominator in (17)).

7

Sharp examples and discontinuities

A collapsed diamond. For a single orthogonal pair (β1 = π/2, r = d = 1), the lower and
upper faces coincide: 2B = π = 2πd − 2B, forcing A = π. More generally, r = d mutually
orthogonal principal lines force A = πr: half of the determinant winding is spent on the forward
arc and half on the complementary return.
Extra memory widens the upper face by 2π. For β = (π/3, π/6, 0), we have B = π/2
and r = 2. Degree d = 2 yields A ∈ [π, 3π]; degree d = 3 yields A ∈ [π, 5π] (Figure 1(a)).
Adding an internal state never lowers the forward geometric floor 2B, but enlarges the upper
return-compatible action ceiling by exactly 2π.
Topological jump at zero motion. For a single positive principal angle (r = 1, B = β > 0),
one has dmin (2β) = 1 for every β > 0 however small (and in general dmin (2B) ≥ r ≥ 1 whenever
B > 0), whereas at B = 0 and A = 0, dmin (0) = 0 (Figure 2(a)). Continuous action can
vanish along a sequence of nontrivial rotations while integer memory remains strictly at least
1. Conversely, when B = 0 and A → (2πd)− , every finite rational inner realization of degree
n ≤ d with Blaschke–Potapov zeros a1 , . . . , an ∈ D satisfies
n Z
X

n
X
1 − |aj |2
1 − |aj |
c
2πn − A =
dθ ≥ |I |
,
iθ
2
c
|e − aj |
1 + |aj |
j=1 I
j=1

which forces n = d and |aj | → 1− for every zero aj universally across all realizations, even
though the endpoint subspace never moves.

9


(b) Fail-Closed Cycle Witness (ε = 0.015)
100

4

Rank-1 null controls (0/1024 false pos.)
Noisy rank-2 cycle (1024/1024 certified)
Certification threshold (0)

80

3

Trial count

Minimum McMillan degree dmin (A)

(a) Quantized Degree Staircase & B = 0 Jump

2
1
Jump: dmin (0) = 0

0

B
B

0

1

2

Prescribed arc action A/π

4

40
20

= π/2, r = 2: max{r, ⌈(A + 2B)/(2π)⌉}
= 0: ⌊A/(2π)⌋ + 1 (A > 0)

3

60

0

5

−0.10 −0.05 0.00 0.05 0.10 0.15
Witness margin |Im(p1̂ p2̂ p3̂ )| − 3ε(M + ε)2

Figure 2: (a) Quantized minimum-degree staircase dmin (A) of Corollary 3.2 for B = π/2, r = 2
(solid blue) compared against the discontinuous B = 0 limit (dashed red), highlighting the
jump from dmin (0) = 0 to dmin (0+ ) = 1 and the open upper endpoints at 2πd. (b) Fail-closed
cycle-witness margins across 1,024 noisy rank-2 trials (1,024/1,024 certified) and 1,024 rank-1
null controls (0/1,024 false positives) at ε = 0.015.

8

Fail-closed inference from noisy data

Suppose a projector experiment supplies certified nonnegative lower bounds 0 ≤ β j ≤ βj
(j = 1, . . . , k) and an action measurement supplies A ∈ [A, A]. Put
B=

k
X

β j ≥ 0,

r = #{j ∈ {1, . . . , k} : β j > 0}.

j=1

The explicit nonnegativity hypothesis β j ≥ 0 ensures B ≥ 0 and prevents negative entries from
cancelling positive angle bounds in B, while β j ≤ βj gives B ≤ B and r ≤ r.
Corollary 8.1 (Robust memory certificate). Suppose 0 ≤ β j ≤ βj for all j = 1, . . . , k and
A ∈ [A, A].
1. Whenever B > 0, every compatible finite rational inner model satisfies


degMcM S ≥ max r,


A + 2B
2π


,

(19)

and a proposed degree budget d ∈ N0 is falsified if A < 2B or A > 2πd − 2B.
2. Unconditionally (even if B = 0), whenever A > 0, every compatible model satisfies
degMcM S ≥ ⌊A/(2π)⌋ + 1.
Proof. Because 0 ≤ β j ≤ βj , we have 0 ≤ B ≤ B and r ≤ r. If B > 0, then B > 0, so
Theorem 3.1 implies d = degMcM S ≥ r ≥ r and A + 2B ≤ A + 2B ≤ 2πd, yielding (19);
similarly 2B ≤ 2B ≤ A ≤ A and A ≤ A ≤ 2πd − 2B ≤ 2πd − 2B establish the falsifier.
For part 2, if A > 0 then A ≥ A > 0, which immediately forces degMcM S ≥ 1 (since
n = 0 implies constant S and A = 0); hence both branches of Theorem 3.1 yield the strict
inequality A < 2π degMcM S (as 2B > 0 when B > 0, and (6) is strict when B = 0), giving
A < 2π degMcM S and degMcM S ≥ ⌊A/(2π)⌋ + 1.
The certificate is deliberately one-sided: it never substitutes point estimates for uncertainty
intervals and therefore cannot overstate the required McMillan degree when the stated error
10


bounds hold. Concretely, suppose an experiment supplies estimated rank-k orthogonal projectors
P̂0 , P̂1 (with canonical angles β̂1 ≥ · · · ≥ β̂k ) satisfying operator-norm error bounds ∥PYm −
P̂m ∥op ≤ ηm (m = 0, 1). By the CS decomposition of two rank-k orthogonal projectors,
the ordered singular values of PY0 − PY1 satisfy σ2j−1 (PY0 − PY1 ) = σ2j (PY0 − PY1 ) = sin βj
for 1 ≤ j ≤ meff = min(k, N − k) (while βj = 0 identically for j > meff ), and likewise for
P̂0 − P̂1 . Weyl’s singular-value inequality at index 2j − 1 therefore yields | sin βj − sin β̂j | ≤

∥(PY0 − P̂0 ) − (PY1 − P̂1 )∥op ≤ η0 + η1 , so β j = arcsin max(0, sin β̂j − η0 − η1 ) (for 1 ≤ j ≤ meff ,
and β j = 0 for j > meff ) furnishes valid nonnegative lower bounds 0 ≤ β j ≤ βj directly [6].

9

Beyond two nodes: a three-node degree separation

Theorem 3.1 completely resolves one arc with two endpoint subspaces. It does not imply that
the maximum over individual two-node subproblems determines multi-frequency realizability.
The exact classical object for L distinct boundary nodes ζ1 , . . . , ζL ∈ T is a gauge-quotiented
tangential boundary Pick completion.
Fix an isometric input frame X ∈ CN ×k , distinct nodes ζ1 , . . . , ζL ∈ T, isometric target
frames Y1 , . . . , YL ∈ CN ×k , and unitary frame gauges V1 , . . . , VL ∈ U (k). Put Wi = Yi Vi and
prescribe the off-diagonal Pick blocks
Pij =

Ik − Wi∗ Wj
,
1 − ζ i ζj

i ̸= j,

(20)

leaving the Hermitian diagonal blocks Pii ∈ Ck×k free. By classical tangential boundary
Nevanlinna–Pick theory [5, Thms. 4.7, 5.1, and 8.2] (recorded in self-contained gauge-quotient
form in Proposition B.1 of Appendix B), the minimum McMillan degree of a square finite
rational inner S, regular at the nodes and satisfying S(ζi ) ran X = ran Yi , equals the minimum
rank of a positive semidefinite completion P ⪰ 0 obeying (20), minimized over the gauges
Vi ∈ U (k).
Proposition 9.1 (Three-node cyclic memory). Let N = 3, k = 1, fix any unit input vector
x ∈ C3 (spanning the input line X = Cx), set ω = e2πi/3 , and consider the three boundary nodes
ζ0 = 1, ζ1 = ω, ζ2 = ω 2 with three mutually orthogonal target lines Ce0 , Ce1 , Ce2 ⊂ C3 . Every
two-node subproblem has minimum McMillan degree 1, whereas the joint three-node problem
has minimum McMillan degree 2.
Proof. Because the target lines are mutually orthogonal, Wi∗ Wj = 0 for every i ̸= j independently of all unimodular frame gauges Vi ∈ U (1). With
a=

1
1
i
= + √ ,
1−ω
2 2 3

1
|a|2 = ,
3

the off-diagonal entries of (20) are P01 = P12 = P20 = a and P10 = P21 = P02 = a. Choosing
the diagonal P00 = P11 = P22 = 1 produces the Hermitian circulant matrix
1 a a


P = a 1 a ,
a a 1




det(λI3 − P ) = λ(λ − 1)(λ − 2),

spec(P ) = (2, 1, 0).

(21)

Indeed, P has exact eigenvectors (1, 1, 1)T , (1, ω 2 , ω)T , and (1, ω, ω 2 )T with eigenvalues 2, 1, 0,
respectively, giving P ⪰ 0 and rank P = 2. By Proposition B.1, a degree-2 regular rational
inner interpolant exists.
On the other hand, if a positive semidefinite rank-1 completion existed, it would factor as
Pij = f i fj for scalars f0 , f1 , f2 ∈ C, forcing the cycle product P01 P12 P20 = |f0 f1 f2 |2 to be real
and nonnegative. Instead,
i
P01 P12 P20 = a3 = √ ,
(22)
3 3
11


√
which has purely imaginary phase arg(a3 ) = π/2 and nonzero imaginary part 1/(3 3). Hence no
rank-1 positive semidefinite completion exists, so by Proposition B.1 the joint minimum degree
√
is exactly 2. For any two-node subset {i, j}, choosing diagonal entries Pii = Pjj = |Pij | = 1/ 3
(or Pii = 1, Pjj = 1/3) gives a positive semidefinite rank-1 completion, so every pairwise
minimum degree is 1.
Proposition 9.1 exhibits the strict separation between joint realizability and the maximum
over individual two-node subproblems,
(3 nodes)

dmin

(i,j)

= 2 > max dmin = 1,
i̸=j

and admits an elementary explicit degree-2 realization. Setting F3 = √13


1 1 1
1 ω ω2
1 ω2 ω


, u1 =

√1 (0, 1, 1)T , and choosing any constant unitary U0 ∈ U (3) with U0 x = e0 , the two-factor
2

Blaschke–Potapov transfer

S(z) = F3∗ I3 + (z − 1)e2 e∗2


I3 + (z − 1)u1 u∗1 F3 U0


(23)

is finite rational inner with det S(z) = z 2 det U0 (degMcM S = 2) and satisfies S(z)x = 13 (1 +
z + z 2 , 1 + ω 2 z + ωz 2 , 1 + ωz + ω 2 z 2 )T , whence S(ω m )x = em for m = 0, 1, 2 directly.
(3 nodes)
We emphasize two complementary viewpoints on why√dmin
= 2 here. Algebraically,
the gauge-invariant Pick cycle product P01 P12 P20 = i/(3 3) has phase π/2, which directly
obstructs any rank-1 positive semidefinite completion and yields the noise-tolerant witness (24)
(i,j)
below. Geometrically, although each individual pair has dmin = 1, summing the three pairwise
Grassmann arc lower bounds of Lemma 4.1 across the three arcs partitioning T also yields
2π degMcM S ≥ 2(π/2 + π/2 + π/2) = 3π > 2π (forcing degMcM S ≥ 2), and any degree-1
transfer maps x into an at-most-2-dimensional subspace span{U0 x, v}, which cannot contain
three linearly independent target lines. Thus Proposition 9.1 separates joint degree from the
maximum of individual pairwise degrees, while illustrating how the Pick cycle phase captures
the obstruction algebraically from off-diagonal boundary data alone.
A robust cycle witness. Suppose three measured scalar cross-entries p̂1 , p̂2 , p̂3 satisfy
|pj − p̂j | ≤ ε with M = maxj |p̂j |. Telescoping the product difference yields
3
Y

pj −

j=1

Consequently,

3
Y

p̂j ≤ 3ε(M + ε)2 .

j=1



Im

3
Y



p̂j  > 3ε(M + ε)2

(24)

j=1

certifies Im(p1 p2 p3 ) ̸= 0 and therefore excludes any rank-1 positive semidefinite completion
without selecting diagonal blocks or solving a rank minimization. For mutually orthogonal
target lines (Wi∗ Wj = 0 for i ̸= j), the cross-entries pj are strictly gauge-independent, so (24)
certifies subspace minimum degree at least 2 uniformly over all frame gauges Vi ∈ U (1). For
general non-orthogonal tangential data with fixed phase-calibrated frames Wi , (24) certifies
minimum degree at least 2 for that fixed-frame interpolation problem (without minimizing over
free frame gauges Vi ).

12


10

Formal machine verification and reproducible audit

The proofs in Sections 4–9 and Appendices A–B are self-contained and analytic. To eliminate
algebraic slips, cross-reference gaps, and hidden implementation errors, we accompany this
revision with a three-layer verification stack archived publicly under the MIT license at
https://github.com/lluiseriksson/action-memory-diamond-passive-networks-v2
(release v1.0.6):
1. Standalone zero-Mathlib Lean 4.36.0 formalization (lean/ActionMemoryDia
mond/, compiled under lean -DwarningAsError=true with 0 sorry, 0 warnings, 0
native_decide, and 0 custom axioms verified by AuditAxioms.lean):
• DiamondAlgebra.lean: defines an abstract OrderedPeriodModel (witnessed constructively on Z with zero global axioms; real-valued analysis is not constructed in
Lean) and machine-checks the abstract order-theoretic equivalence of (5) and (7),
monotonicity in d, the collapsed orthogonal diamond A = πr, the discontinuous
B = 0 characterization (6)–(8), the open upper endpoint, the topological jump at
zero motion, the unconditional A > 0 bound, the exact soundness of Remark 6.1’s
greedy surplus allocator, and both parts of Corollary 8.1 under explicit β j ≥ 0.
• PotapovRankBound.lean: machine-checks the Grassmann subspace-intersection
induction of Appendix A.2 (dim(M0 ∩ Mn ) ≥ k − n and r ≤ n).
√
• PickObstruction.lean: represents
the
exact
integer
ring
Z[
3, i] with denomina√
√
tors cleared (2ω = −1 + i 3, 6a = 3 + i 3, P6 = 6P ) with zero floats, proves
(2ω)3 = 8, (2 − 2ω)(6a) = 12, det(λ6 I3 − P6 ) = λ6 (λ6 − 6)(λ6 − 12) (hence
spec(P ) = (2, 1, 0)), exact eigenvectors, the exact rank-2 Gram decomposition
2P6 = 8u2 u∗2 + (2u1 )(2u1 )∗ (i.e. 3P = 2u2 u∗2 + u1 u∗1 ), positivity of the leading 2 × 2
minor, pairwise rank-1 feasibility, universal rank-1 impossibility over any complexified commutative ring whenever Im(P01 P12 P20 ) ̸= 0, and the telescoping witness
inequality (24).
Scope boundary of Lean 4: The Lean 4 modules machine-check the complete algebraic,
combinatorial, order-theoretic, and spectral core; the analytic Grassmann geodesic theorem [11, 2], Blaschke–Potapov factorization [10, 1], and de Branges–Rovnyak Pick
converse [5] remain analytic proofs in the text.
2. AST-audited zero-float exact symbolic verifier (src/python/verify_action_mem
ory_diamond_v2.py): Verified by an automated Python AST check to contain 0 floatingpoint literals, 0 float() casts, and 0 floating-point libraries (numpy/scipy/math). Using
exact SymPy and fractions.Fraction, it symbolically proves Lemma 5.1 (Eq. (12) and
exact Poisson antiderivative), Lemma 5.2 (Eqs. (15)–(17) across 9 face, interior, and
orthogonal cases), the full Remark 6.1 compiler across 11 exact algebraic regimes (including
k = 0 and noncommuting order-reversal control), Corollary
8.1 (including rejection of

A B ∈ U (2 + 3) for Proposition 9.1 with
β j < 0), and an exact 5 × 5 unitary colligation C
D
strictly stable A and exact interpolation at 1, ω, ω 2 .
3. Separated floating-point numerical campaign and pytest -W error suite
(src/python/generate_figures_and_numerical_audit.py and tests/test_a
ction_memory_diamond_v2.py): Reproduces the randomized numerical diagnostics
summarized in Table 3 with deterministic seed 20261205: 512 scalar phase inversions,
2,048 rank-one gate identities, 128 randomized diamonds (r ∈ {1, 2, 3, 4}), the flagship
point β = (0.92, 0.47, 0.18) (B = 1.57, A = 15.25, d = 3), and 1,024 noisy rank-2 cycle
trials vs. 1,024 rank-1 null controls (ε = 0.015). Across the entire campaign, all frozen
tolerances pass with multiple orders of magnitude of margin; all 1,024 noisy rank-2 trials
13


Interface / diagnostic (seed 20261205)
Scalar phase (12) vs. adaptive Poisson integral (512 trials)
Rank-one gate (16)–(17) alignment / unit-norm (2,048
trials)
Potapov boundary unitarity / min λ(Q) (128 diamonds)
Arc compiler action / principal angles (128 diamonds)
R 2π
Full-circle action 0 tr Q dθ = 2πn (128 diamonds)
Flagship (β = (0.92, 0.47, 0.18), A = 15.25, d = 3): angle /
arc / full
Exact 5 × 5 Pick colligation unitarity and 3-node interpolation
Noisy cycle witness (ε = 0.015): rank-2 cert. / rank-1 false
pos.

Observed max error

Frozen tol.

3.55 × 10−15
4.76 × 10−15 / 2.22 × 10−16

2 × 10−9
5 × 10−8

2.03 × 10−15 / −9.20 × 10−16
4.97 × 10−14 / 2.14 × 10−15
2.49 × 10−14
−16
2.22 × 10
/ < 10−15 / < 10−15

2 × 10−8
2 × 10−7
5 × 10−7
−14
10
/ 10−11

0 (exact SymPy)

exact

1,024/1,024 | 0/1,024

1,024 | 0

Table 3: Summary of exact symbolic and floating-point verification interfaces reproduced by
pytest -W error in the public repository (v1.0.6). Exact numerical telemetry is recorded
verbatim in the repository verification output.
are certified and 0/1,024 rank-1 null controls trigger false positives (Figure 2(b)). These
numerical figures are reproducible diagnostics complementing, not replacing, the analytic
and Lean 4 proofs.

11

Physical reading and falsifiers

The lower face A = 2B represents the direct geometric routing cost of rotating a signal subspace
across the observed frequency arc. The upper face A = 2πd − 2B is equally physical: a finite
passive network has a quantized total phase budget 2πd, and the unobserved frequencies must
retain at least 2B of action to unwind the subspace loop back to its starting plane. Adding one
internal memory state enlarges the admissible upper action ceiling by exactly 2π, predicting a
quantized staircase in minimum realization order as arc dwell time increases at fixed endpoint
geometry (Figure 2(a)).
The main claims are directly falsifiable within the stated class. A square finite rational inner
matrix regular on T violating d ≥ r, A ≥ 2B, or A ≤ 2πd−2B (for B > 0), or achieving A = 2πd
at B = 0, d ≥ 1, would refute necessity. Any feasible point (A, d) for which Remark 6.1’s
explicit compiler fails to produce a regular rational inner realization would refute sufficiency.
Lossy, active, or nonrational devices fall outside the hypotheses and are not counterexamples;
real-rational transfers constrained by conjugate symmetry S(z) = S(z) (which pairs nonreal
poles) are likewise outside Lemma 5.1’s single complex-zero Blaschke construction; and repeated
boundary nodes require confluent Pick data not covered by (20).

12

Conclusion

Continuous Wigner–Smith trace action and discrete McMillan memory form a single exact
resource region. For every nontrivial subspace transfer (B > 0), the forward and complementary
return arcs each pay the same Grassmann trace cost 2B out of the quantized winding budget
2πd, and normalized rank-one Blaschke–Potapov gates compile every boundary and interior
point in closed form. When the endpoint subspaces coincide (B = 0), the region jumps
discontinuously to {0} at d = 0 and [0, 2πd) at d ≥ 1.
Proposition 9.1 marks the boundary of the two-point theory: individual pairwise two-node
bounds do not determine joint multi-node realizability, and the three-node Pick cycle phase
provides a direct algebraic and noise-tolerant obstruction to degree-1 completion. Characterizing
which multi-node cycle holonomies raise the minimum positive-completion rank beyond arc-sum
14


Grassmann bounds for general matrix-valued subspace data remains an open direction beyond
classical tangential boundary interpolation.

Data and code availability
All LATEX sources, standalone Lean 4.36.0 formal proofs, AST-audited zero-float SymPy verifiers,
numerical campaign scripts, vector figures, and pytest -W error tests are publicly archived
under the MIT license at
https://github.com/lluiseriksson/action-memory-diamond-passive-networks-v2
(release tag v1.0.6)
with canonical AIRR.SCIENCE record at
https://airr.science/papers/ARR-2026-1CYF5ZA33T9A2AD6/.

A

Proof details omitted from the main line

A.1

The positive-block trace inequality

Let
H=

H11 K
K ∗ H22

!

⪰0

on a finite-dimensional orthogonal sum H1 ⊕ H2 . Write the polar decomposition K = V |K|
with V : H2 → H1 a partial isometry satisfying V ∗ V equal to the orthogonal
! projector onto
IH1
(ker K)⊥ and V V ∗ ⪯ IH1 . Testing H ⪰ 0 against the block operator
yields
−V ∗


0 ⪯ IH1

−V

 H
11

K∗

K
H22

!

IH1
−V ∗

!

= H11 − KV ∗ − V K ∗ + V H22 V ∗ .

Taking the trace and using tr(V H22 V ∗ ) = tr(V ∗ V H22 ) ≤ tr H22 and tr(KV ∗ ) = tr(V ∗ K) =
tr |K| = ∥K∥∗ gives
2∥K∥∗ ≤ tr H11 + tr H22 = tr H.
(25)
For the projector path P (t) = U (t)P0 U (t)∗ with U̇ = iU H, direct differentiation gives Ṗ =
iU [H, P0 ]U ∗ . Relative to P0 ⊕ (I − P0 ), the commutator [H, P0 ] has off-diagonal blocks −K
and K ∗ , so ∥Ṗ ∥1 = ∥[H, P0 ]∥1 = 2∥K∥∗ . Combining (25) with the polygonal triangle-inequality
argument in the proof of Lemma 4.1 establishes (9) directly for any absolutely continuous
unitary path.

A.2

Why one Potapov factor changes at most one support direction

Let R = IN + (λ − 1)vv ∗ (|λ| = 1, ∥v∥ = 1) and let M ∈ Gr(k, N ). Every vector in M ∩ v ⊥ is
fixed by R, so dim(M ∩ RM ) ≥ dim(M ∩ v ⊥ ) ≥ k − 1. For a chain of k-planes Mj = Rj Mj−1
(j = 1, . . . , n), the Grassmann modular inequality for subspaces E, F, G ⊂ CN ,
dim(E ∩ G) ≥ dim(E ∩ F ) + dim(F ∩ G) − dim F,
applied inductively to (M0 , Mj−1 , Mj ) yields dim(M0 ∩ Mn ) ≥ k − n (formally proved in
PotapovRankBound.lean). Thus r = k − dim(M0 ∩ Mn ) ≤ n. In particular, even an arbitrarily
small positive principal angle requires at least one full rank-one factor.

15


A.3

Endpoint regularity and strict positivity off the observed arc

A scalar Blaschke factor ba (z) = eiψ (z − a)/(1 − az) with zero a ∈ D has boundary phase
derivative equal to the Poisson kernel
pa (θ) =

1 − |a|2
>0
|eiθ − a|2

(∀θ ∈ R),

whose full-circle integral is 02π pa (θ) dθ = 2π. A rank-one Potapov factor F (z) = IN + (ba (z) −
1)uu∗ has delay matrix QF (θ) = pa (θ)uu∗ ⪰ 0 with tr QF (θ) = pa (θ) > 0. By the product rule,
the delay matrix of S(z) = F1 (z) · · · Fn (z)U0 is a sum of unitary conjugates of the individual
factor delays:
R

QS (θ) =

n
X

U0∗ Fn (eiθ )∗ · · · Fj+1 (eiθ )∗ QFj (θ) Fj+1 (eiθ ) · · · Fn (eiθ ) U0 ⪰ 0.

j=1

Hence tr QS (θ) = j=1 paj (θ), which is strictly positive everywhere on T whenever n ≥ 1
and integrates to 2πn over [0, 2π]. Each scalar factor baj (z) is analytic on D (its pole lies at
1/aj strictly outside D when aj ̸= 0, and at ∞ when aj = 0), so every constructed transfer is
regular on D (in particular on T) and free of endpoint singularities. By the classical Potapov
factorization theorem for square finite rational inner matrices [10], [1, Thm. 3.1], the number n
of rank-one Blaschke–Potapov factors equals both wind(det S) and degMcM S.
Pn

B

A gauge-quotient boundary Pick corollary

We record the classical boundary Nevanlinna–Pick rank characterization used in Proposition 9.1
so that the degree separation can be audited directly.
Proposition B.1 (Boundary Pick rank after quotienting frames). Let ζ1 , . . . , ζL ∈ T be distinct,
fix an isometric input frame X ∈ CN ×k (1 ≤ k ≤ N ), and let Y1 , . . . , YL ∈ CN ×k be isometric
frames for prescribed target k-planes. For gauges Vi ∈ U (k) put Wi = Yi Vi and form the
off-diagonal blocks (20). Then the minimum McMillan degree of an N × N finite rational inner
S (necessarily regular on T, in particular at every node ζi ) satisfying S(ζi ) ran X = ran Yi for
all i = 1, . . . , L, equals
n

o

min rank P : P ⪰ 0, Pij obeys (20) for i ̸= j, Vi ∈ U (k) ,

(26)

where the Hermitian diagonal blocks Pii ∈ Ck×k are free.
Proof. This is a gauge-quotient formulation of classical matrix tangential boundary interpolation [5]. Unlike the boundary Carathéodory–Julia problem (where boundary angular derivatives
Q(θi ) are additionally prescribed and fix the diagonal blocks Pii ), here only endpoint subspaces
are prescribed, so the Hermitian diagonal blocks Pii remain free subject only to P ⪰ 0. Feasible
completions exist by adding sufficiently large positive diagonal blocks, and the minimum rank
in (26) is attained in {0, . . . , Lk}.
Necessity. Suppose S is a finite rational inner matrix of McMillan degree n, regular
on T, with S(ζi ) ran X = ran Yi . Then S(ζi )X = Yi Vi = Wi for unique unitary gauges
Vi ∈ U (k). By the discrete-time lossless bounded-real / minimal unitary realization theorem
for rational inner matrix functions [1, 5], after a state-space similarity S admits a minimal
unitary (conservative) realization S(z) = D + zC(In − zA)−1 B on Cn in the standard Euclidean
inner product; minimality and regularity on T imply that A has no eigenvalues on T, so
F (z) = (In − zA)−1 BX ∈ Cn×k is analytic on D. By the standard realization identity for

16


lossless rational transfers [5, Thms. 4.7 and 5.1], the compressed de Branges–Rovnyak kernel
factors for all z, w ∈ D (z ̸= w on T) as
KS (z, w) = X ∗

IN − S(z)∗ S(w)
X = F (z)∗ F (w),
1 − zw

extending continuously to the diagonal z = w = ζi = eiθi ∈ T as the compressed boundary
angular derivative KS (ζi , ζi ) = F (ζi )∗ F (ζi ) = X ∗ QS (θi )X ⪰ 0. Evaluating Pij = F (ζi )∗ F (ζj )
at the L boundary nodes therefore yields a positive semidefinite block matrix P ⪰ 0 obeying (20)
on all off-diagonal blocks with rank P ≤ n = degMcM S.
Sufficiency. Conversely, factor a minimum-rank feasible completion P ⪰ 0 of rank s as
Pij = Fi∗ Fj with Fi ∈ Cs×k . Multiplying (20) by 1 − ζ i ζj (and noting 1 − ζ i ζi = 0 on the
diagonal) is equivalent to equality of the Gram matrices of the block vectors
!

ζi Fi u
Xu

!

and

Fi u
Wi u

(i = 1, . . . , L, u ∈ Ck ).

(27)

Hence the linear correspondence mapping the left vectors to the right vectors is a well-defined
!
A B
s
N
isometry between subspaces of C ⊕ C , which extends to a unitary colligation
∈
C D
U (s + N ) satisfying
A(ζi Fi u) + B(Xu) = Fi u,

C(ζi Fi u) + D(Xu) = Wi u.

(28)

Let E ⊂ Cs be the span of all eigenvectors of the contraction A with unimodular eigenvalues.
If Av = λv with |λ| = 1, then unitarity of the colligation (A∗ A + C ∗ C = Is and AA∗ + BB ∗ =
Is ) gives ∥Cv∥2 = ∥v∥2 − ∥Av∥2 = 0, hence Cv = 0; moreover, since A is a contraction
and ⟨A∗ v, v⟩ = v ∗ Av = λ∥v∥2 , we have ∥A∗ v − λv∥2 = ∥A∗ v∥2 − 2 Re(λ⟨A∗ v, v⟩) + ∥v∥2 =
∥A∗ v∥2 − ∥v∥2 ≤ 0, whence A∗ v = λv and ∥B ∗ v∥2 = ∥v∥2 − ∥A∗ v∥2 = 0, so B ∗ v = 0.
Thus E reduces A, E ⊂ ker C, and ran B ⊂ E ⊥ . Let (A0 , B0 , C0 , D) be the compression
of the colligation to E ⊥ (dimension s0 ≤ s), which is unitary with spec(A0 ) ⊂ D, so its
transfer S0 (z) = D + zC0 (Is0 − zA0 )−1 B0 is finite rational inner, regular on T, and satisfies
degMcM S0 ≤ s0 ≤ s. Projecting (28) onto E ⊥ (using AE ⊂ E, AE ⊥ ⊂ E ⊥ , ran B ⊂ E ⊥ , and
E ⊂ ker C) yields (Is0 − ζi A0 )PE ⊥ Fi u = B0 Xu and ζi C0 PE ⊥ Fi u + DXu = Wi u; inverting the
nonsingular matrix Is0 − ζi A0 gives S0 (ζi )Xu = Wi u for every i = 1, . . . , L and u ∈ Ck , even if
A initially had an eigenvalue at ζ i . Combining necessity and sufficiency proves (26).

C

Compiler and verification contract

For a fixed feasible degree n ∈ {r, . . . , d} with B > 0, the deterministic compiler in src/python/
executes five closed-form steps:
1. Identify the r positive principal angles and allocate n − r extra subdivisions to the first
positive principal plane (q1 = 1 + n − r, qj = 1 for j ≥ 2).
2. Subdivide each βj into equal increments αjℓ = βj /qj ∈ (0, π/2].
3. Initialize δjℓ = 2αjℓ and greedily distribute the surplus A − 2B across gate capacities
2π − 4αjℓ .
4. Compute each scalar Blaschke zero ρjℓ from (12) and each rank-one gate vector vjℓ
from (16)–(17) (routing αjℓ = π/2 through Lemma 5.2’s orthogonal branch δjℓ = π, t =
1/2, φ = 0).
5. Multiply factors in physical order along each principal plane and evaluate analytic Wigner–
Smith derivatives Q(θ), never finite differences. Integrate regular cases adaptively and
use the exact phase antiderivative (11) whenever max |ρjℓ | ≥ 0.999 places a Poisson peak
below numerical quadrature resolution.
17


References
[1] Daniel Alpay, Palle Jorgensen, and Izchak Lewkowicz. Characterizations of rectangular
(para)-unitary rational functions. Opuscula Mathematica, 36(6):695–716, 2016.
[2] Jorge Antezana, Gabriel Larotonda, and Alejandro Varela. Optimal paths for symmetric
actions in the unitary group. Communications in Mathematical Physics, 328:481–497,
2014.
[3] Joseph A. Ball and Jeongook Kim. Stability and McMillan degree for rational matrix
interpolants. Linear Algebra and its Applications, 196:207–232, 1994.
[4] Agulla Surya Bharath, Devanshu Singh Gaharwar, Kumar Appaiah, and Debasattam Pal.
Design of discrete-time matrix all-pass filters using subspace Nevanlinna–Pick interpolation.
Signal Processing, 204:108839, 2023.
[5] Vladimir Bolotnikov and Harry Dym. On Boundary Interpolation for Matrix Valued Schur
Functions, volume 181 of Memoirs of the American Mathematical Society. American
Mathematical Society, 2006.
[6] Lluis Eriksson. Complete continuous delay regions, quantized passive memory, and Pick
tomography for quantum networks. AIRR.SCIENCE, ARR-2026-5GGH8B5GDA89RRHX,
https://airr.science/papers/ARR-2026-5GGH8B5GDA89RRHX/, 2026.
[7] John E. Gough and Guofeng Zhang. On realization theory of quantum linear systems.
Automatica, 59:139–151, 2015.
[8] Shin-Ming Huang. Quantum-state projectors on Grassmannian: Geometry, holonomy, and
topology. arXiv:2608.06777 [cond-mat.mes-hall], https://arxiv.org/abs/2608.06777,
August 2026.
[9] Brockway McMillan. Introduction to formal realizability theory—I. Bell System Technical
Journal, 31(2):217–279, 1952.
[10] V. P. Potapov. The multiplicative structure of J-contractive matrix functions. Trudy
Moskovskogo Matematicheskogo Obshchestva, 4:125–236, 1955. In Russian; English translation in AMS Translations, Series 2, Vol. 15 (1960), pp. 131–243.
[11] Li Qiu, Yanxia Zhang, and Chi-Kwong Li. Unitarily invariant metrics on the Grassmann
space. SIAM Journal on Matrix Analysis and Applications, 27(2):507–531, 2005.

18
