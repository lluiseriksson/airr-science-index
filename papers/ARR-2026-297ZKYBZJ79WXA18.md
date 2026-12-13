# Matrix-Level Exact-Q Optimization Certification: LP Trichotomy, Complete Staircase Circuit-Imbalance Classification (kappa(H_n(M))=M^(n-1)), Pivoted LDL^T Convex QP and Monotone LCP, and General Multi-Value Mean-Payoff Games

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-297ZKYBZJ79WXA18/](https://airr.science/papers/ARR-2026-297ZKYBZJ79WXA18/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-297ZKYBZJ79WXA18/ARR-2026-297ZKYBZJ79WXA18-v2.pdf](https://airr.science/papers/ARR-2026-297ZKYBZJ79WXA18/ARR-2026-297ZKYBZJ79WXA18-v2.pdf)
- **AIRR Identifier:** `ARR-2026-297ZKYBZJ79WXA18` (`v2`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Linear programming, Circuit imbalance, Convex quadratic programming, Monotone linear complementarity, Mean-payoff games, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 4.47/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24648902](https://doi.org/10.5281/zenodo.24648902) · **ARK:** [ark:/77985/a1arr2026297zkybzj79wxa18.v2](https://n2t.net/ark:/77985/a1arr2026297zkybzj79wxa18.v2)

## How to Cite

> Lluis Eriksson (2026). Matrix-Level Exact-Q Optimization Certification: LP Trichotomy, Complete Staircase Circuit-Imbalance Classification (kappa(H_n(M))=M^(n-1)), Pivoted LDL^T Convex QP and Monotone LCP, and General Multi-Value Mean-Payoff Games. AIRR.SCIENCE, ARR-2026-297ZKYBZJ79WXA18 (v2). https://airr.science/papers/ARR-2026-297ZKYBZJ79WXA18/ https://doi.org/10.5281/zenodo.24648902

```bibtex
@article{arr_2026_297zkybzj79wxa18,
  author  = {Lluis Eriksson},
  title   = {{Matrix-Level Exact-Q Optimization Certification: LP Trichotomy, Complete Staircase Circuit-Imbalance Classification (kappa(H_n(M))=M^(n-1)), Pivoted LDL^T Convex QP and Monotone LCP, and General Multi-Value Mean-Payoff Games}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-297ZKYBZJ79WXA18 (v2)},
  url     = {https://airr.science/papers/ARR-2026-297ZKYBZJ79WXA18/},
  doi     = {10.5281/zenodo.24648902},
}
```

## Abstract

We construct and machine-check a unified, matrix-level exact-Q certification framework spanning linear programming trichotomy, complete staircase circuit-imbalance classification, pivoted LDL^T convex QP and monotone LCP optimality, and general multi-value deterministic Mean-Payoff Games, backed by a 23-theorem standalone Mathlib-free Lean 4.36.0 kernel (CertifiedOptimizationV2.lean, 2,362 lines, zero sorry, zero native_decide, zero custom axioms) and an AST-audited zero-float Python verifier (ZERO_FLOAT_AST_CLEAN, MAX_DIM=512). We prove matrix-transpose associativity and LP trichotomy exclusivity (Theorems 1-7); complete bidirectional classification and projective distinctness of all C(n+1, 2) circuits of H_n(M) = [L_n(M) | I_n] with exact circuit imbalance kappa(H_n(M)) = M^(n-1) (Theorems 8-11, 9b, 9c); pivoted LDL^T PSD soundness, matrix-level convex QP KKT optimality, matrix-level non-symmetric monotone LCP optimality, and quadratic-form symmetrization d^T M d = d^T M_sym d (Theorems 12-14, 14b); and finite-state stabilization, infinite-play liminf/limsup bounds, and global saddle-value uniqueness for general multi-value MPGs (Theorems 15, 15b, 16-19). The Python suite certifies instances up to n=256 (LP), n=64 (singular QP and non-symmetric LCP), and V=128 / W=10^24 (multi-value MPGs), while rejecting 74/74 live adversarial attacks with zero breaches.

## Full Text

Matrix-Level Exact-Q Optimization Certification: LP
Trichotomy, Complete Staircase Circuit-Imbalance
Classification (κ(Hn(M)) = M n−1), Pivoted LDL⊤Convex
QP and Monotone LCP, and General Multi-Value
Mean-Payoff Games
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 4, 2026
(Version 2 of ARR-2026-297ZKYBZJ79WXA18)
Abstract
Floating-point optimization solvers can silently fail on ill-conditioned polyhedra, rank-
deficient Hessians, non-symmetric complementarity operators, or large-weight turn-based
games where exact rational structure collapses below the 53-bit IEEE-754 significand bar-
rier. We construct and machine-check a unified, matrix-level exact-Q certification framework
spanning four coupled pillars of exact optimization, backed by a 23-theorem standalone,
Mathlib-free Lean 4.36.0 kernel (CertifiedOptimizationV2.lean, 2,362 lines, zero sorry,
zero native_decide, zero custom axioms) and a deterministic, AST-audited zero-float Python
verifier (verify_certified_opt_v2.py, ZERO_FLOAT_AST_CLEAN, zero / operators, MAX_DIM
= 512). First, we formalize matrix-transpose bilinear associativity (A⊤y) · x = y · (Ax) over
Q, matrix-level linear programming weak and strong duality, exact strict-complementarity
support partitioning, unconditional primal-dual trichotomy exclusivity (optimal vs. improving
ray; feasible vs. Farkas witness), and diagonal price-rescaling invariance ⟨Du, D−1v⟩= ⟨u, v⟩
(7 Lean theorems: Theorems 1–7). Second, for the standard-form staircase constraint matrix
Hn(M) = [Ln(M) | In] ∈Qn×2n (n ≥2, M ≥1), we prove the unique strictly complementary
LP optimum (x∗
j, y∗
j ) = (M j, M n−1−j) and establish the complete bidirectional classifica-
tion of all support-minimal circuits in ker(Hn(M)): a vector is a circuit if and only if it is
a nonzero scalar multiple of one of the
n+1
2

projectively distinct interval vectors indexed
by 0 ≤p ≤q < n, proving the exact Dadush–Huiberts–Natura–Végh circuit imbalance
κ(Hn(M)) = M n−1 (6 Lean theorems: Theorems 8–11, 9b, 9c), cross-checked by exhaustive
nullspace enumeration for n ∈{2, 3, 4, 5} and exact certification up to (n = 20, M = 1012)
(κ = 10228, 758 bits).
Third, we formalize exact pivoted LDL⊤positive-semidefiniteness
soundness (Q = P ⊤LDL⊤P, D ≥0
=⇒
v⊤Qv ≥0), matrix-level convex QP KKT global
optimality, true matrix-level monotone LCP optimality and variational inequality for general
(including non-symmetric) monotone matrices M, and the quadratic-form symmetrization
identity d⊤Md ≈d⊤Msymd (4 Lean theorems: Theorems 12–14, 14b), paired with an active
Schur-complement zero-pivot refutation engine in Python that catches singular indefinite matri-
ces. Fourth, we generalize turn-based deterministic Mean-Payoff Game certification to arbitrary
multi-value games with vertex-dependent value vector ν : Fin V →Q, proving monotonicity and
same-level potential telescoping for both players, finite-state value stabilization, full infinite-play
lim inf ≥ν(v0) and lim sup ≤ν(v0) bounds, and global saddle-value uniqueness ν1 = ν2 (6 Lean
theorems: Theorems 15, 15b, 16–19). The Python suite validates dense and sparse instances
up to n = 256 (LP), n = 64 (singular QP and non-symmetric monotone LCP), and V = 128 /
W = 1024 (multi-value MPGs), while rejecting 74/74 live adversarial attacks with zero breaches.
1
AIRR.SCIENCE  ·  ARR-2026-297ZKYBZJ79WXA18 v2  [Mathematics]  4 Dec 2026


1
Introduction and Summary of Upgrades from Version 1
Exact rational certification separates finding a candidate solution (which may rely on floating-point
interior-point steps, heuristic pivoting, or black-box solvers) from certifying its mathematical validity
beyond numerical doubt. In linear programming (LP), convex quadratic programming (QP), mono-
tone linear complementarity problems (LCP), and deterministic turn-based Mean-Payoff Games
(MPGs), polynomial-size rational witnesses exist whenever a problem admits an exact rational so-
lution, yet verifying those witnesses reliably requires exact arithmetic and machine-checked sound-
ness proofs that eliminate silent rounding, pivot instability, and unstated structural hypotheses
[1, 6, 8, 4].
Recent theoretical work on strongly polynomial LP, circuit-imbalance condition measures [4, 5],
and algorithmic reductions among LP, convex QP, monotone LCP, and MPGs motivates a clean,
self-contained certification standard that does not depend on any unreviewed algorithmic claims:
regardless of how a solver computes a candidate witness, a standalone exact-Q verifier backed by a
formal proof assistant can unconditionally guarantee global optimality, unboundedness, infeasibility,
positive semidefiniteness, monotonicity, or exact game values.
1.1
Resolution of All Version 1 Limitations
Version 1 of this record (ARR-2026-297ZKYBZJ79WXA18, November 2026) introduced an initial pro-
totype certifier, but blind adversarial review identified five substantive mathematical, formal, and
presentation gaps. Version 2 resolves every one of them completely:
1. True matrix-level Q Lean 4 formalization (replacing v1’s Z-list / scalar abstractions):
All LP, QP, and LCP theorems in CertifiedOptimizationV2.lean operate on genuine indexed
vectors Vec n := Fin n →Q and matrices Mat m n := Fin m →Fin n →Q via exact bilinear
associativity (A⊤y) · x = y · (Ax) (Theorem 2.1). Monotone LCP is now proved at full matrix
level for arbitrary (including non-symmetric) monotone M ∈Qn×n (Theorem 4.3).
2. Complete staircase circuit classification and exact κ(Hn(M)) = Mn−1: Version 1 proved
only a lower bound on a single staircase vector. Version 2 proves the complete characterization
of all support-minimal circuits of Hn(M) = [Ln(M) | In] (Theorem 3.3), establishing both the
exact upper bound κ(Hn(M)) ≤Mn−1 and exact attainment (Theorem 3.4), cross-verified by
exhaustive RREF enumeration of all
n+1
2

circuits for n ∈{2, 3, 4, 5}.
3. General multi-value Mean-Payoff Games with infinite-play semantics: Version 1 re-
stricted MPGs to a single global scalar value ν ∈Q and finite cycle averages. Version 2 for-
malizes general multi-value games with vertex-dependent value vector ν : Fin V →Q, proving
finite-state value stabilization, infinite-play lim inf ≥ν(v0) and lim sup ≤ν(v0) bounds, and
global saddle-value uniqueness ν1 = ν2 (Theorem 5.2).
4. Active Schur-complement zero-pivot PSD refutation and scaled sparse verification:
Version 2 implements complete zero-pivot active Schur checking in exact Q (rejecting singular
indefinite blocks such as
 0 1
1 0

and 4 × 4 embedded indefinite Schur complements), lifts the
verifier ceiling from 64 to MAX_DIM = 512, and certifies sparse LPs to n = 256, singular QPs and
non-symmetric monotone LCPs to n = 64, and 4-stratum MPGs to V = 128.
5. Independent framing and corrected complexity plot: Version 2 stands independently of
any unreviewed preprints and corrects a 10× vertical-axis plotting error in v1’s Figure 2(a) so
that n2 log2 M = 16 log2 M at n = 4, M = 1012 accurately reads 637.8 (Figure 1(b)).
1.2
Explicit Epistemic Boundary (Lean 4 vs. Zero-Float Python)
To maintain strict transparency, Table 1 delineates what is formally proved inside the Lean 4.36.0
kernel versus what is verified computationally by the AST-audited zero-float Python suite.
2


Table 1: Exact boundary between Lean 4.36.0 kernel theorems and zero-float Python verification.
Domain
Proved in Lean 4.36.0 (Univer-
sal)
Certified in Zero-Float Python
Exact Q Linear Algebra &
LP Trichotomy
Thms 1–7: transpose associativity,
weak/strong
duality,
strict
com-
plementarity partition, trichotomy
exclusivity,
diagonal
rescaling
(∀m, n, A, b, c).
Suite
A:
dense/sparse
exact-Q
instances
up
to
n=256, m=276;
exact
Gaussian
rank(A)
and
Carathéodory
support
| supp(y)| ≤rank(A) + 1.
Staircase Amplification &
Circuit Imbalance κ
Thms 8–11, 9b, 9c:
unique strict
optimum, full bidirectional classifi-
cation & projective distinctness of
all
n+1
2

circuits of Hn(M), exact
κ(Hn(M)) = M n−1 (∀n ≥2, M ≥
1).
Suite B: 10 staircase LP certificates
up to (n=20, M=1012, κ=10228); ex-
haustive RREF enumeration of all
n+1
2

circuits for 8 (n, M) pairs.
Pivoted LDL⊤PSD, Con-
vex QP & Monotone LCP
Thms 12–14, 14b:
pivoted LDL⊤
PSD soundness, matrix-level con-
vex QP KKT optimality, monotone
LCP optimality & variational in-
equality, symmetrization d⊤Md ≈
d⊤Msymd.
Suites
C–D:
pivoted
LDL⊤
fac-
torization
algorithm
with
active
Schur zero-pivot indefinite refuta-
tion; dense, singular, and n=64 non-
symmetric monotone LCP.
General Multi-Value Mean-
Payoff Games
Thms 15, 15b, 16–19:
Max/Min
ν-monotonicity,
same-level
tele-
scoping,
finite-state
stabilization,
infinite-play lim inf / lim sup sound-
ness, global uniqueness ν1 = ν2.
Suites E–F: 2-, 3-, and 4-stratum
multi-value MPGs (V ∈{6, 9, 128},
W=1024); 74/74 live adversarial at-
tacks rejected with 0 breaches.
2
Exact Rational Matrix Algebra and LP Trichotomy (Theorems
1–7)
In CertifiedOptimizationV2.lean, rational numbers are represented without external libraries as
pairs q = (num, den) ∈Z×Z>0 under the cross-multiplication equivalence a ≈b ⇐⇒a.num·b.den =
b.num · a.den and order a ≤q b
⇐⇒
a.num · b.den ≤b.num · a.den. Vectors and matrices are
total functions Vec n := Fin n →Q and Mat m n := Fin m →Fin n →Q, with exact finite
sum sumFinn(f) := Pn−1
i=0 f(i), inner product ⟨u, v⟩:= sumFinn(i 7→uivi), matrix-vector product
(Ax)i := ⟨Ai, x⟩, transpose (A⊤)ji := Aij, and quadratic form qM(x) := ⟨x, Mx⟩.
Theorem 2.1 (Matrix-Transpose Bilinear Associativity, mat_transpose_dot_assoc). For all m, n ∈
N, A ∈Mat m n, x ∈Vec n, and y ∈Vec m,
⟨A⊤y, x⟩≈⟨y, Ax⟩.
Proof outline. Pulling xj into the inner sum over Fin m (sumFin_mul_right), exchanging the
order of finite summation via double induction (sumFin_swap), applying rational multiplication
commutativity and associativity pointwise, and factoring yi out of the inner sum over Fin n
(sumFin_mul_left) establishes the identity identically over Q.
Applying Theorem 2.1 to the primal-dual linear program max{⟨c, x⟩: Ax ≤b} and its dual
min{⟨b, y⟩: A⊤y = c, y ≥0} yields the full matrix-level certification kernel:
Theorem 2.2 (Matrix-Level LP Duality, Strict Complementarity, and Trichotomy, Theorems 2–7).
For all m, n ∈N, A ∈Mat m n, b ∈Vec m, and c ∈Vec n:
1. Weak duality (lp_weak_duality): If Ax ≤b, y ≥0, and A⊤y ≈c, then ⟨c, x⟩≤q ⟨b, y⟩.
2. Strong optimality (lp_strong_duality_opt): If Ax∗≤b, y∗≥0, A⊤y∗≈c, and ⟨b −
Ax∗, y∗⟩≈0, then ⟨c, x⟩≤q ⟨c, x∗⟩for every feasible x (Ax ≤b).
3


3. Strict complementarity partition (lp_strict_complementarity_partition): If s, y ≥0,
⟨s, y⟩≈0, and si + yi >q 0 for all i ∈Fin m, then every coordinate satisfies (si >q 0 ∧yi ≈
0) ∨(si ≈0 ∧yi >q 0) exclusively.
4. Trichotomy exclusivity I (lp_trichotomy_excl_opt_ray): No dual-feasible y ≥0 with
A⊤y ≈c can coexist with an improving recession ray Ar ≤0, ⟨c, r⟩>q 0.
5. Trichotomy exclusivity II (lp_trichotomy_excl_feas_farkas): No primal-feasible x with
Ax ≤b can coexist with a Farkas witness y ≥0, A⊤y ≈0, ⟨b, y⟩<q 0.
6. Diagonal price-rescaling invariance (diagonal_price_rescaling_invariance): For any
positive diagonal scaling di >q 0 and any u, v ∈Vec m, ⟨Du, D−1v⟩≈⟨u, v⟩.
3
Staircase LP Amplification and Complete Circuit Classification
(Theorems 8–11)
To probe numerical ill-conditioning and circuit-imbalance amplification cleanly, consider for any
integers n ≥2 and M ≥1 the lower-bidiagonal staircase matrix Ln(M) ∈Qn×n defined by
(Ln(M)x)0 = x0,
(Ln(M)x)j = xj −Mxj−1
(1 ≤j < n),
together with the staircase LP max{xn−1 : Ln(M)x ≤e0} and its standard-form augmented con-
straint matrix
Hn(M) =

Ln(M)


 In

∈Qn×2n,
whose kernel consists of all pairs (u, v) ∈Qn × Qn satisfying u0 + v0 = 0 and uj −Muj−1 + vj = 0
for 1 ≤j < n.
Definition 3.1 (Elementary Vectors / Circuits and Circuit Imbalance κ). A nonzero vector g =
(u, v) ∈ker(Hn(M)) is a circuit (elementary vector) of Hn(M) if its support supp(g) = {k : gk̸ ≈0}
is inclusion-minimal among all nonzero vectors in ker(Hn(M)) [2, 4]. The circuit imbalance measure
of Hn(M) is
κ
Hn(M)

= max
 |ga|
|gb| : g is a circuit of Hn(M), a, b ∈supp(g)

.
For any integers 0 ≤p ≤q < n and nonzero scalar c ∈Q×, define the canonical interval vector
(u[p,q](c), v[p,q](c)) ∈Qn × Qn by
u[p,q]
j
(c) =
(
cM j−p
if p ≤j ≤q,
0
otherwise,
v[p,q]
j
(c) =





−c
if j = p,
cM q+1−p
if j = q + 1 < n,
0
otherwise.
(1)
Theorem 3.2 (Unique Staircase Optimum, staircase_lp_unique_strict_opt). For all n ≥2
and M ≥2, every feasible x of Ln(M)x ≤e0 satisfies xj ≤q Mj for all j ∈Fin n, with equality
xn−1 ≈Mn−1 if and only if xj ≈Mj for every j. Moreover, y∗
j = Mn−1−j satisfies exact dual
stationarity Ln(M)⊤y∗≈en−1 and strict complementarity (s∗= 0, y∗> 0).
Theorem 3.3 (Complete Bidirectional Circuit Classification for Hn(M)). (staircase_circuit_co
mplete_classification, staircase_block_is_circuit, staircase_blocks_projectively_distinct).
For all n ≥2 and M ≥1:
1. Every circuit (u, v) of Hn(M) is of the canonical interval form (1) for some endpoints 0 ≤p ≤
q < n and nonzero c = up̸ ≈0.
2. Conversely, for every 0 ≤p ≤q < n and every nonzero c ∈Q×, (u[p,q](c), v[p,q](c)) is a genuine
support-minimal circuit of Hn(M).
4


2
4
6
8
10
12
log10 M (staircase amplification factor)
0
100
200
300
400
500
600
700
800
Exact bit-length log2 κ(Hn(M)) = (n −1)log2 M
IEEE-754 float64 exact integer ceiling (53 bits)
Verified (n = 20, M = 1012)
κ = 10228 (758 bits)
(a) Exact Circuit-Imbalance Amplification log2 κ(Hn(M))
n = 4 (κ = M3)
n = 8 (κ = M7)
n = 12 (κ = M11)
n = 16 (κ = M15)
n = 20 (κ = M19)
2
4
6
8
10
12
log10 M (staircase amplification factor)
0
250
500
750
1000
1250
1500
1750
2000
Exact complexity measure (linear scale)
16log2 (1012) = 637.8
3log2 (1012) = 119.6
(b) Corrected Exact Bit-Complexity Scaling at n = 4
DHNV scaling n2log2 (κ + n) (n = 4)
Exact n2log2 M = 16log2 M (at 1012: 637.8)
Circuit bit-length log2 κ = 3log2 M (at 1012: 119.6)
Figure 1: Exact staircase circuit-imbalance amplification and corrected bit-complexity
scaling. (a) Exact bit-length log2 κ(Hn(M)) = (n −1) log2 M for n ∈{4, 8, 12, 16, 20}, crossing the
53-bit IEEE-754 float64 exact integer barrier and reaching κ = 10228 (758 bits) at the certified
instance (n=20, M=1012).
(b) Corrected complexity scaling at n = 4: n2 log2 M = 16 log2 M
accurately reaches 637.8 at M = 1012 (correcting v1’s 10× plotting error), compared alongside
log2 κ = 3 log2 M = 119.6 and the Dadush–Huiberts–Natura–Végh scaling n2 log2(κ + n).
3. Distinct intervals [p1, q1]̸ = [p2, q2] yield projectively distinct circuits (in fact distinct u-supports).
Hence, up to nonzero scalar multiples, Hn(M) has exact circuit count
n+1
2

.
Proof outline. For (1), u̸ ≈0 because u = 0 with Ln(M)u+v = 0 forces v = 0. Let p = min{j : uj̸ ≈
0} and let q ≥p be maximal such that uj̸ ≈0 on [p, q] (exists_min_fin, exists_max_block). Set-
ting (u′, v′) = (u[p,q](up), v[p,q](up)) gives a nonzero kernel vector (block_in_ker) with supp(u′, v′) ⊆
supp(u, v) (since vp = −up̸ = 0, and vq+1 = Muq̸ = 0 when q + 1 < n). Circuit minimality forces
supp(u, v) = supp(u′, v′), hence vj = 0 on p < j ≤q, uj = upMj−p inductively on [p, q], and (u, v) ≈
(u′, v′). For (2), any nonzero (u′, v′) ∈ker(Hn(M)) with supp(u′, v′) ⊆supp(u[p,q](c), v[p,q](c)) has
u′
j = 0 outside [p, q] and v′
j = 0 outside {p, q + 1}; kernel equations then force u′
p+d = u′
pMd
for 0 ≤d ≤q −p, v′
p = −u′
p, and v′
q+1 = Mu′
q (if q + 1 < n).
Thus u′
p = 0 would imply
(u′, v′) = 0; hence u′
p̸ = 0 and every coordinate of supp(u[p,q](c), v[p,q](c)) is nonzero in (u′, v′).
For (3), p and q are uniquely recovered as the minimum and maximum indices of supp(u[p,q](c)), so
u[p1,q1](c1) ≈u[p2,q2](c2) with c1, c2̸ = 0 implies (p1, q1) = (p2, q2).
Theorem 3.4 (Exact Circuit Imbalance κ(Hn(M)) = Mn−1, Theorems 10–11). For all n ≥2 and
M ≥1:
1. Upper bound (staircase_circuit_imbalance_upper): For every circuit (u, v) of Hn(M) and
every pair of entries a, b drawn from {ui, vi}i<n with b̸ ≈0, |a| ≤q Mn−1|b|.
2. Exact attainment (staircase_circuit_imbalance_attained): The spanning interval vector
(u[0,n−1](1), v[0,n−1](1)) is a genuine circuit of Hn(M) whose entries un−1 = Mn−1 and u0 = 1
attain |un−1| ≈Mn−1|u0|.
Hence κ(Hn(M)) = Mn−1 identically.
Remark 3.5 (Tightness of the Exponent n −1). Every nonzero entry of (u[p,q](c), v[p,q](c)) has
magnitude |c| Mk for some integer 0 ≤k ≤n −1: on the u-block, k = j −p ≤q −p ≤n −1; at vp,
k = 0; and at vq+1 (which exists only when q + 1 < n, i.e. q ≤n −2), k = q + 1 −p ≤n −1. Thus
the exponent n −1 is tight across all
n+1
2

circuits without exception, as visualized in Figure 2(a)
for H4(2) and verified exhaustively by exact-Q RREF enumeration in Table 2.
5


4
Pivoted LDL⊤PSD Soundness, Convex QP KKT, and True
Monotone LCP (Theorems 12–14, 14b)
A major weakness of naive quadratic-programming certifiers is assuming positive semidefiniteness
(PSD) as an unverified precondition or halting on zero diagonal pivots without inspecting the re-
maining Schur complement. We close both gaps across the Lean 4 kernel and the zero-float Python
engine.
Theorem 4.1 (Pivoted LDL⊤PSD Soundness, pivoted_ldlt_psd_soundness). Let Q, L ∈Mat n n,
π : Fin n →Fin n, and D ∈Vec n satisfy Dk ≥q 0 for all k and
Qij ≈
n−1
X
k=0
Lπ(i),k Dk Lπ(j),k
(∀i, j ∈Fin n).
Then for every v ∈Vec n, v⊤Qv ≈Pn−1
k=0 Dkz2
k ≥q 0, where zk := Pn−1
i=0 Lπ(i),kvi.
Theorem 4.2 (Convex QP KKT Global Optimality, convex_qp_kkt_global_optimality). Let
Q ∈Mat n n be symmetric (Qij ≈Qji) and PSD (∀d, d⊤Qd ≥q 0). If (x∗, y∗) is primal-dual feasible
(Ax∗≤b, y∗≥0) and satisfies ⟨b −Ax∗, y∗⟩≈0 and Qx∗+ c + A⊤y∗≈0, then x∗is feasible and
for every feasible x ∈Vec n (Ax ≤b),
1
2(x∗)⊤Qx∗+ ⟨c, x∗⟩≤q
1
2x⊤Qx + ⟨c, x⟩.
Proof outline. Writing d = x −x∗and using symmetry of Q gives the exact rational identity

1
2x⊤Qx + ⟨c, x⟩

−

1
2(x∗)⊤Qx∗+ ⟨c, x∗⟩

≈
1
2 d⊤Qd + ⟨y∗, b −Ax⟩,
derived directly from KKT stationarity ⟨d, Qx∗+ c + A⊤y∗⟩≈0 and Theorem 2.1. Both terms on
the right-hand side are nonnegative over Q.
Next, we upgrade Version 1’s scalar LCP lemma to the full matrix-level monotone LCP: given an
arbitrary (not necessarily symmetric) matrix M ∈Mat n n that is monotone (∀d ∈Vec n, d⊤Md ≥q
0) and q ∈Vec n, find z, w ∈Vec n with z ≥0, w = Mz + q ≥0, and ⟨z, w⟩= 0 [6].
Theorem 4.3 (Matrix-Level Monotone LCP Optimality, monotone_lcp_matrix_global_optimality).
Let M ∈Mat n n satisfy d⊤Md ≥q 0 for all d ∈Vec n. If (z∗, w∗) is feasible (z∗≥0, w∗≥0,
w∗≈Mz∗+ q) and satisfies ⟨z∗, w∗⟩≈0, then for every feasible pair (z, w) with z ≥0, w ≥0, and
w ≈Mz + q:
1. ⟨z∗, w∗⟩≤q ⟨z, w⟩(global complementarity optimality);
2. 0 ≤q ⟨z −z∗, w −w∗⟩≈(z −z∗)⊤M(z −z∗) (monotone variational inequality);
3. 0 ≤q ⟨z, w∗⟩+ ⟨z∗, w⟩≤q ⟨z, w⟩(exact nonnegative cross-complementarity bound).
Moreover, Lean Theorem 14b (quadForm_sym_part) proves the exact rational identity d⊤Md ≈
d⊤Msymd for every square matrix M ∈Mat n n and vector d ∈Vec n, where Msym := 1
2(M + M⊤).
In the Python verifier (verify_certified_opt_v2.py), monotonicity of a general (possibly non-
symmetric) matrix M is therefore certified by running exact pivoted LDL⊤on Msym, directly
discharging the monotonicity precondition of Theorem 4.3 via Theorems 4.1 and 14b. Whenever
all remaining diagonal entries of the active Schur complement S(k) vanish, the verifier scans all off-
diagonal entries S(k)
ij
(i < j): any nonzero S(k)
ij
immediately proves strict indefiniteness (witnessed
by ei −sgn(S(k)
ij )ej in permuted coordinates, yielding −2|S(k)
ij | < 0) and rejects the matrix.
6


5
General Multi-Value Mean-Payoff Games (Theorems 15, 15b,
16–19)
A finite deterministic turn-based Mean-Payoff Game (MPG) on vertex set Fin V is specified by
player ownership isMax : Fin V →Bool, directed edge relation hasEdge, and rational edge weights
w : Fin V →Fin V →Q [7, 8]. General MPGs are not ergodic: distinct vertices can possess distinct
optimal mean-payoff values ν(v) ∈Q.
Definition 5.1 (Multi-Value MPG Saddle Certificate, MPGSaddleCert). A multi-value saddle cer-
tificate (ν, ϕ, σmax, σmin) consists of value vector ν : Fin V →Q, potential ϕ : Fin V →Q, and
positional strategies σmax, σmin : Fin V →Fin V such that:
• For every Max vertex u: (u, σmax(u)) is a valid edge, ν(v) ≤q ν(u) for every outgoing edge
(u, v), ν(σmax(u)) ≈ν(u), w(u, σmax(u)) + ϕ(σmax(u)) −ϕ(u) ≥q ν(u), and every same-level edge
(ν(v) ≈ν(u)) satisfies w(u, v) + ϕ(v) −ϕ(u) ≤q ν(u).
• Symmetrically, for every Min vertex u: (u, σmin(u)) is a valid edge, ν(v) ≥q ν(u) for every
outgoing edge (u, v), ν(σmin(u)) ≈ν(u), w(u, σmin(u)) + ϕ(σmin(u)) −ϕ(u) ≤q ν(u), and every
same-level edge (ν(v) ≈ν(u)) satisfies w(u, v) + ϕ(v) −ϕ(u) ≥q ν(u).
Unlike v1’s constant-ν cycle telescoping, a general play under σmax can traverse finitely many
strictly upward stratum transitions before locking into a constant-ν stratum. We formalize this
entire infinite-play argument directly in Lean 4:
Theorem 5.2 (Multi-Value MPG Infinite-Play Soundness and Uniqueness, Theorems 15, 15b,
16–19). Let C = (ν, ϕ, σmax, σmin) be any valid MPGSaddleCert for a finite MPG G on Fin V , and
let S(p, t0, K) := PK−1
k=0 w(pt0+k, pt0+k+1).
1. Monotonicity and same-level telescoping (mpg_multivalue_max_monotone_and_telescop
ing, mpg_multivalue_min_monotone_and_telescoping): Along any infinite play p following
σmax, t 7→ν(pt) is non-decreasing; along any segment [t0, t0 + K] on which ν(pt0+k) ≈ν(pt0),
Kν(pt0) + ϕ(pt0) −ϕ(pt0+K) ≤q S(p, t0, K). The symmetric reversed inequalities hold for σmin.
2. Finite-state value stabilization (mpg_multivalue_finite_stabilization):
Any non-
decreasing sequence t 7→ν(pt) over the finite set Fin V stabilizes at a finite index T0 ∈N such
that ν(pt) ≈ν(pT0) for all t ≥T0 (proved by strong induction on countAbove(V, ν, ν(pt)) ≤V ).
3. Infinite-play lim inf and lim sup soundness (mpg_multivalue_infinite_liminf_bound,
mpg_multivalue_infinite_limsup_bound): For every play p following σmax and every ε >q 0,
there exists N0 ≥1 such that for all T ≥N0, T(ν(p0) −ε) ≤q S(p, 0, T). Symmetrically, for
every play following σmin and every ε >q 0, S(p, 0, T) ≤q T(ν(p0) + ε) for all T ≥N0.
4. Global saddle-value uniqueness (mpg_multivalue_saddle_uniqueness): If C1, C2 are any two
valid multi-value saddle certificates for G, then C1.ν(v0) ≈C2.ν(v0) for every vertex v0 ∈Fin V .
Proof outline for uniqueness. Suppose for contradiction that ν2(v0) <q ν1(v0). Set ε = 1
3(ν1(v0) −
ν2(v0)) >q 0 and construct the canonical play p := inducedPlay(G, C1.σmax, C2.σmin, v0). Because
p simultaneously follows C1.σmax and C2.σmin, Theorems 5.2(3) provide N1, N2 ≥1 such that at
T = N1 + N2 ≥2,
T(ν1(v0) −ε) ≤q S(p, 0, T) ≤q T(ν2(v0) + ε),
contradicting ν2(v0)+ε <q ν1(v0)−ε since (ν1(v0)−ε)−(ν2(v0)+ε) = 1
3(ν1(v0)−ν2(v0)) >q 0.
7


u0
u1
u2
u3
v0
v1
v2
v3
Coordinates (u0, … , u3 ∣v0, … , v3); red box attains κ = 23 = 8
[0, 0]
[0, 1]
[0, 2]
[0, 3]
[1, 1]
[1, 2]
[1, 3]
[2, 2]
[2, 3]
[3, 3]
Interval support [p, q]
1
0
0
0
-1
2
0
0
1
2
0
0
-1
0
4
0
1
2
4
0
-1
0
0
8
1
2
4
8
-1
0
0
0
0
1
0
0
0
-1
2
0
0
1
2
0
0
-1
0
4
0
1
2
4
0
-1
0
0
0
0
1
0
0
0
-1
2
0
0
1
2
0
0
-1
0
0
0
0
1
0
0
0
-1
(a) All (5
2) = 10 Circuits of H4(2) = [L4(2) ∣I4] (Thm 9)
Stratum ν = +11/3 (Max bridge v7 locks in here)
Stratum ν = 0 (Min bridge v8 locks in here)
Stratum ν = −7/2 (lowest cycle stratum)
Circle = Max vertex, Square = Min vertex; solid = optimal same-level (ν-preserving), dashed = strict cross-stratum
(b) Multi-Value MPG Strata & Saddle Certificate (Thms 15-19)
v6
v5
v4
v7
v3
v2
v8
v1
v0
+4
+4
+3
+10
+5
−5
0
−3
−4
+50 (down)
+99 (down)
−99 (up)
Figure 2: Complete staircase circuit classification and multi-value MPG architecture.
(a) All
5
2

= 10 support-minimal circuits of H4(2) = [L4(2) | I4], each supported on a contiguous
interval [p, q] with geometric entries uj = 2j−p and boundary slacks vp = −1, vq+1 = 2q+1−p; the red
box highlights the spanning [0, 3] circuit attaining κ(H4(2)) = 23 = 8. (b) Exact 3-stratum rational
multi-value MPG (Suite E2, V = 9, ν ∈{−7/2, 0, +11/3}) showing Max/Min vertices, optimal
ν-preserving same-level edges (solid), and strict cross-stratum suboptimal transitions (dashed).
6
Computational Verification and Adversarial Red-Team Results
All 23 Lean 4 theorems compile cleanly under Lean 4.36.0 with -DwarningAsError=true
and zero custom axioms, audited by lean/AuditAxioms.lean (only the standard Lean ker-
nel axioms [propext, Classical.choice, Quot.sound] appear).
The standalone verifier
scripts/verify_certified_opt_v2.py passes its built-in AST audit (ZERO_FLOAT_AST_CLEAN:
0 float literals, 0 float() calls, 0 banned numeric imports, 0 true-division / operators), enforces
strict runtime exact-Q sanitization across both dense and sparse entry paths (to_q_sparse_mat),
passes pytest (2/2 deterministic regression tests), and emits a deterministic certificate with master
SHA-256 41c772ed00a417ca8e8c5eaae28bc88550dd7b2318351c724d37946adf8e2543.
Table 2: Exhaustive exact-Q RREF enumeration of all circuits of Hn(M) = [Ln(M) | In] (Suite B).
(n, M)
Matrix shape
Subsets checked
Circuits found
n+1
2

Exact κ(Hn(M)) = M n−1
(2, 2)
2 × 4
exhaustive ≤3
3
3
2
(2, 7)
2 × 4
exhaustive ≤3
3
3
7
(3, 2)
3 × 6
exhaustive ≤4
6
6
4
(3, 5)
3 × 6
exhaustive ≤4
6
6
25
(4, 2)
4 × 8
exhaustive ≤5
10
10
8
(4, 3)
4 × 8
exhaustive ≤5
10
10
27
(5, 2)
5 × 10
exhaustive ≤6
15
15
16
(5, 3)
5 × 10
exhaustive ≤6
15
15
81
7
Limitations and Future Work
Three deliberate boundaries define the scope of this work:
1. Certification vs. solving: Our Lean 4 kernel and Python verifier certify the mathematical
correctness of candidate rational witnesses; they do not claim a new LP, QP, LCP, or MPG
solver algorithm or new worst-case solver complexity bounds.
2. Formalization boundary for algorithmic sub-routines: While pivoted LDL⊤soundness
(Theorem 4.1) is proved universally in Lean 4, the Gaussian rank routine (for Carathéodory
8


Table 3: Summary of exact-Q verification benchmarks (Suites A–F, MAX_DIM = 512, zero floats).
Suite / Instance
Dimensions & Exact Structure
Verified Outcome
A: LP Trichotomy
Dense
strict
opt,
unbounded
ray,
Farkas (rank =2, | supp |=2), diagonal
rescaling, sparse n ∈{128, 256}
100%
exact-Q
certified;
n=256, m=276
strict
opt
verified
B: Staircase LP
10 instances up to (n=20, M=1012) +
8 exhaustive circuit enumerations
Exact κ = 10228 (758 bits, 229
digits); all
n+1
2

circuits match
Eq. (1)
C: Convex QP KKT
Dense PD (n=3), singular zero-pivot
PSD (n=4, rank =2), large singular
PSD (n=64, rank =63)
Exact
pivoted
LDL⊤
recon-
struction + KKT optimality ver-
ified
D: Monotone LCP
Non-symmetric
monotone
M
(n=3, 64),
symmetric singular PSD
(n=3)
Exact Msym PSD certified (M̸ =
M ⊤supported!)
E: Multi-Value MPG
2-stratum (V =6), 3-stratum rational
(V =9),
W=1024 (V =6),
4-stratum
(V =128)
All vertex-dependent ν(v) strata
exact; immune to float64 col-
lapse
F: Red-Team Battery
74 live attacks (dense/sparse float
smuggling,
oob/duplicate/bool
in-
dices, LP/QP/LCP/MPG violations,
zero-pivot
indefinite
Schur,
10−20
perturbations)
74 / 74 rejected (0 breaches)
sparsity) and the active-Schur zero-pivot factorization procedure live in the AST-audited zero-
float Python engine rather than extracted Lean code.
3. Asymptotic rational bit-growth at extreme scale: Dense exact-Q pivoted LDL⊤has cubic
arithmetic cost with potential intermediate rational bit-growth; scaling exact-Q PSD certification
to n ≥103 dense Hessians would benefit from fraction-free Bareiss elimination or verified sparse
supernodal factorizations, which we leave for future work.
Reproducibility, Artifacts, and AI Assistance Disclosure
All source code, standalone Lean 4.36.0 proofs (lean/CertifiedOptimizationV2.lean, lean/AuditAx
ioms.lean), AST-audited zero-float verifier (scripts/verify_certified_opt_v2.py), deterministic
JSON certificate (results/verification_certificate.json, master SHA-256 41c772ed00a417ca8e8c
5eaae28bc88550dd7b2318351c724d37946adf8e2543), figure generator (scripts/generate_figures.py),
and pytest suite are publicly archived under the MIT license at https://github.com/lluiser
iksson/lp-trichotomy-circuit-imbalance-v2 (release v1.0.0) with continuous integration
verifying both Lean 4 compilation and Python regression tests.
AI Assistance and Governance.
This manuscript and its machine-checked artifacts were au-
thored by Lluis Eriksson with AI-assisted formal proof engineering, software verification, and tech-
nical editing using Google Antigravity. All theorems are independently verified by the Lean 4.36.0
kernel and zero-float Python suite. The author owns and administers AIRR; this v2 upgrade is
processed under AIRR-FOUNDER-1.0 with isolated dual-model blind screening.
References
[1] A. Schrijver, Theory of Linear and Integer Programming, Wiley-Interscience, Chichester, 1986.
[2] R. T. Rockafellar, “The elementary vectors of a subspace of RN,” in Combinatorial Mathematics
and its Applications, Univ. North Carolina Press, 1969, pp. 104–127.
9


[3] É. Tardos, “A strongly polynomial algorithm to solve combinatorial linear programs,” Operations
Research 34(2), 250–256 (1986).
[4] D. Dadush, S. Huiberts, B. Natura, and L. A. Végh, “A scaling-invariant algorithm for linear
programming whose running time depends only on the constraint matrix,” in Proceedings of the
52nd Annual ACM SIGACT Symposium on Theory of Computing (STOC), 2020, pp. 761–774.
[5] D. Dadush, B. Natura, and L. A. Végh, “Revisiting Tardos’s framework for linear programming:
Faster exact solutions using approximate solvers,” Mathematics of Operations Research 49(3),
1659–1691 (2024).
[6] R. W. Cottle, J.-S. Pang, and R. E. Stone, The Linear Complementarity Problem, Classics in
Applied Mathematics 60, SIAM, Philadelphia, 2009.
[7] A. Ehrenfeucht and J. Mycielski, “Positional strategies for mean payoff games,” International
Journal of Game Theory 8(2), 109–113 (1979).
[8] U. Zwick and M. Paterson, “The complexity of mean payoff games on graphs,” Theoretical
Computer Science 158(1–2), 343–359 (1996).
10
