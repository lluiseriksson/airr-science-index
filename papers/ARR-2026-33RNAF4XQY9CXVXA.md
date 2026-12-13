# Exact Tropical Kleene-Star Metric Geometry, Non-Asymptotic Maslov Dequantization Sandwiches, Critical-Edge Thresholds, and Assignment-Cycle Duality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-33RNAF4XQY9CXVXA/](https://airr.science/papers/ARR-2026-33RNAF4XQY9CXVXA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-33RNAF4XQY9CXVXA/ARR-2026-33RNAF4XQY9CXVXA-v2.pdf](https://airr.science/papers/ARR-2026-33RNAF4XQY9CXVXA/ARR-2026-33RNAF4XQY9CXVXA-v2.pdf)
- **AIRR Identifier:** `ARR-2026-33RNAF4XQY9CXVXA` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** tropical algebra, max-plus eigenvalue, Kleene star, Hilbert projective metric, Maslov dequantization, Perron-Frobenius, Newton identities, critical-edge thresholds, assignment-cycle duality, Lean 4, zero-float verification
- **AIRR-RATING-1.4 Screening:** 5.85/10 (6★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24653427](https://doi.org/10.5281/zenodo.24653427) · **ARK:** [ark:/77985/a1arr202633rnaf4xqy9cxvxa.v2](https://n2t.net/ark:/77985/a1arr202633rnaf4xqy9cxvxa.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Tropical Kleene-Star Metric Geometry, Non-Asymptotic Maslov Dequantization Sandwiches, Critical-Edge Thresholds, and Assignment-Cycle Duality. AIRR.SCIENCE, ARR-2026-33RNAF4XQY9CXVXA (v2). https://airr.science/papers/ARR-2026-33RNAF4XQY9CXVXA/ https://doi.org/10.5281/zenodo.24653427

```bibtex
@article{arr_2026_33rnaf4xqy9cxvxa,
  author  = {Lluis Eriksson},
  title   = {{Exact Tropical Kleene-Star Metric Geometry, Non-Asymptotic Maslov Dequantization Sandwiches, Critical-Edge Thresholds, and Assignment-Cycle Duality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-33RNAF4XQY9CXVXA (v2)},
  url     = {https://airr.science/papers/ARR-2026-33RNAF4XQY9CXVXA/},
  doi     = {10.5281/zenodo.24653427},
}
```

## Abstract

We establish a unified, self-contained, and machine-verified certificate framework for finite-dimensional max-plus (tropical) spectral theory over any linearly ordered abelian group (G,+,0,<=) (instantiated on Z, Q, and R) and its exact rational Maslov dequantization. Four algebraic pillars are proved in full generality and formally verified in standalone Lean 4.36.0 (TropicalKleeneV2.lean, 20 theorems, 4,139 lines, zero Mathlib, zero sorry, zero native_decide, zero compiler warnings under -DwarningAsError=true; AuditAxioms.lean: 13/20 constructive without Classical.choice and 7/20 standard classical): (1) universal walk telescoping and critical-edge potential tightness eliminating all v1 forward dependencies (thm02), Collatz-Wielandt eigenvector attainment (thm03), cycle-removal Kleene-star stabilization Abar (x) Abar* = Abar+ (thm04), exact critical-SCC zero-distance biconditional for d_A(i,j) = -((Abar*)_ij + (Abar*)_ji) (thm05), exact Hilbert-Kleene column distance identity ||(Abar*)_{.,i} - (Abar*)_{.,j}||_H = d_A(i,j) with a 2x2 reducible obstruction witness (thm19), and a sharp peaked attainment witness for the finite-entry Hilbert oscillation ceiling (thm06); (2) ell_k-ell_1 superadditivity, Hadamard-power submultiplicativity and Collatz-Wielandt monotonicity (thm07), diagonal similarity invariance and cycle lower bounds (thm08), exact entrywise and trace Maslov sandwiches for any monotone exponential homomorphism E (thm11, live-instantiated in thm20 via pow2Exp giving trace 9/4 in [1,8]), and rigorous resolution of the tight-subgraph S_inf vs. critical-subgraph A_crit discrepancy proving tr(S_inf^k) = tr(A_crit^k) for all k >= 1 and identical Newton characteristic polynomials alongside the explicit 2x2 counterexample [[0,0],[-1,0]] (thm09-thm10); (3) 1-Lipschitz walk stability and non-critical margin (thm12), walk-level division-free directional-perturbation isolation under eps*(2||Delta||_inf + 1) <= eta (thm13), and the complete biconditional single-edge Kleene threshold law delta*_{uv} = -(Abar_{uv} + (Abar*)_{vu}) uniformly covering off-diagonal edges and self-loops u = v with delta*_{uv} = 0 iff (u,v) in E^c (thm14-thm15); and (4) universal assignment-cycle duality sum_i A_{i,sigma(i)} <= n*mu(A) with exact critical-cycle-cover biconditional (thm16-thm17) and uniform power-growth envelopes with periodic critical attainment (thm18). Every result is independently verified by a hardened zero-float exact rational Python verifier (9,523 AST nodes, 0 violations) across 240 disaggregated benchmarks (120 sparse R_max^{n x n} + 120 dense Q^{n x n}, n=3..8; 227/240 = 94.6% exhibiting S_inf != A_crit with identical charpoly; 2,391 edge thresholds; 160 exact 0-residual directional derivatives), two verbatim 6x6 showcase matrices, and 6/6 adversarial red-team pytest suites.

## Full Text

Exact Tropical Kleene-Star Metric Geometry,
Non-Asymptotic Maslov Dequantization Sandwiches,
Critical-Edge Thresholds, and Assignment-Cycle
Duality
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
December 6, 2026
Abstract
We establish a unified, self-contained, and machine-verified certificate framework for
finite-dimensional max-plus (tropical) spectral theory over any linearly ordered abelian group
(G, +, 0, ≤) (instantiated on Z, Q, and R) and its exact rational Maslov dequantization. Four
algebraic pillars are proved in full generality and formally verified in standalone Lean 4.36.0
(20 theorems, 4,139 lines, zero Mathlib, zero sorry, zero native decide, zero compiler
warnings under -DwarningAsError=true; 13/20 constructive without Classical.choice
and 7/20 standard classical):
1. Kleene-Star Metric Geometry & Hilbert Oscillation: Starting from universal walk telescop-
ing and critical-edge potential tightness, we prove Collatz–Wielandt eigenvector attain-
ment, finite-n Kleene-star stabilization ¯A ⊗¯A∗= ¯A+, the exact critical-SCC zero-distance
biconditional for the symmetrized Kleene pseudometric dA(i, j) = −(( ¯A∗)ij + ( ¯A∗)ji), the
exact Hilbert–Kleene column distance identity ∥( ¯A∗)·,i −( ¯A∗)·,j∥H = dA(i, j), a sharp
peaked attainment witness for the finite-entry Hilbert oscillation ceiling ∥A ⊗x∥H ≤∆A,
and an explicit 2 × 2 reducible obstruction witness.
2. Non-Asymptotic Maslov Dequantization & Tight-Subgraph Trace Rigidity: We prove ℓk–ℓ1
superadditivity, Hadamard-power submultiplicativity (M ◦k)m ≤(M m)◦k, Hadamard-
power Collatz–Wielandt monotonicity, exact entrywise and trace Maslov sandwiches
E(W) ≤(M k
E)ij ≤nk−1E(W) and E(Lµ) ≤tr(M L
E) ≤nL+1E(Lµ) for any monotone
exponential homomorphism E, and resolve a subtle spectral discrepancy: the tight-edge
limit matrix S∞need not equal the critical-subgraph adjacency matrix Acrit entrywise
(certified by the explicit 2 × 2 counterexample [[0, 0], [−1, 0]] and occurring in 227/240 =
94.6% of strongly connected benchmarks), yet tr(Sk
∞) = tr(Ak
crit) for every k ≥1, forcing
identical Newton characteristic polynomials and spectra.
3. Perturbation Envelopes & Exact Single-Edge Kleene Thresholds: We prove 1-Lipschitz walk
stability, a division-free directional-perturbation isolation margin under ε(2∥∆∥∞+1) ≤η,
and the complete biconditional single-edge threshold law δ∗
uv = −( ¯Auv + ( ¯A∗)vu) valid
uniformly for off-diagonal edges and self-loops u = v (δ∗
uu = µ(A) −Auu), with δ∗
uv =
0 ⇐⇒(u, v) ∈Ec.
4. Assignment-Cycle Duality & Tropical Power-Growth Envelopes: We prove the universal
bijection-potential upper bound P
i Ai,σ(i) ≤nµ(A), its exact biconditional attainment iff
σ is a critical cycle cover in Gc(A), uniform power-growth envelopes (A⊗k)ij ≤kµ+∥u∥H,
and exact periodic critical attainment (A⊗mg)cc = mgµ.
Every analytical result is independently cross-checked by a hardened zero-float exact rational
Python verifier (9,523 AST nodes audited, 0 violations) across 240 disaggregated benchmarks
(120 sparse Rn×n
max and 120 dense Qn×n, n = 3, . . . , 8, 2,391 single-edge thresholds, 160
exact zero-residual directional derivatives, 160 full-permutation assignment checks, 96 base-2
Maslov sandwiches), two explicit 6 × 6 integer showcase matrices printed verbatim, and a
6-suite adversarial red-team test harness (canonical report SHA-256 744afbd6...c0e6d6).
1
AIRR.SCIENCE  ·  ARR-2026-33RNAF4XQY9CXVXA v2  [Mathematics]  6 Dec 2026


1
Introduction and Summary of Revision v2
Max-plus (tropical) linear algebra provides a canonical combinatorial-geometric mirror of nonneg-
ative Perron–Frobenius matrix theory, linking Karp’s maximum cycle mean [1], Kleene-star fixed
points [3, 7, 8], Collatz–Wielandt duality [6, 5], Friedland’s Hadamard-power spectral limit [2],
and Maslov dequantization [4]. While many classical ingredients of this theory are scattered
across monographs with differing conventions (reducible vs. irreducible matrices, finite-entry
Rn×n vs. extended-real Rn×n
max, asymptotic vs. non-asymptotic bounds), turning them into an
end-to-end exact certificate architecture exposes several subtle logical dependencies and edge
cases that must be handled with surgical precision.
Substantial Revision v2.
This version v2 of ARR-2026-33RNAF4XQY9CXVXA is a comprehen-
sive mathematical, formal, and computational upgrade addressing every structural gap identified
in v1:
1. Elimination of forward dependencies: In v1, the proof that every cycle in the critical
subgraph Gc(A) is critical was invoked inside Theorems 2.1(b) and 4.1(b) before being
justified. Here, Theorem 2.2 (thm02) proves universal walk telescoping, edge tightness, and
critical-subgraph cycle closure first, over any linearly ordered abelian group G.
2. Completion of Kleene-star stabilization, eigenvector attainment, and Hilbert
column identity: Theorems 2.3–2.6 (thm03–thm06) and Theorem 5.4 (thm19) supply
the omitted cycle-removal proof of ¯A ⊗¯A∗= ¯A+, explicit eigenvector attainment of the
Collatz–Wielandt min-max equality, the full zero-distance converse for dA(i, j) = 0, the exact
Hilbert–Kleene column distance identity ∥( ¯A∗)·,i −( ¯A∗)·,j∥H = dA(i, j), a constructive peaked
sharpness witness attaining the finite-entry oscillation ceiling ∥A ⊗x∗∥H = ∆A, and an
explicit 2 × 2 reducible matrix proving strong connectivity is necessary for finiteness of ¯A∗.
3. Rigorous correction of S∞vs. Acrit: In v1, Theorem 3.1(c) asserted that the diagonal-
similarity β →∞limit matrix S∞coincides with the critical-subgraph adjacency matrix
Acrit. In fact, off-cycle tight edges (linking critical SCCs or leaving non-critical vertices
toward a critical SCC) have entry 1 in S∞and 0 in Acrit. Theorems 3.3 and 3.4 (thm09,
thm10) prove that tr(Sk
∞) = tr(Ak
crit) for all k ≥1, hence S∞and Acrit share the exact same
characteristic polynomial and spectrum via Newton’s identities, while exhibiting the explicit
2 × 2 counterexample [[0, 0], [−1, 0]] where S∞̸ = Acrit. Remarkably, our exact audit shows
that S∞̸ = Acrit occurs in 227/240 (94.6%) of strongly connected benchmark matrices!
4. Self-loop thresholds and division-free directional isolation: Theorems 4.1–4.4 (thm12–
thm15) define ∥∆∥∞explicitly, prove a division-free positive isolation gap LcLncε > 0
whenever ε(2∥∆∥∞+ 1) ≤η, and prove the biconditional single-edge threshold formula
δ∗
uv = −( ¯Auv + ( ¯A∗)vu) uniformly for off-diagonal edges and self-loops u = v (δ∗
uu = −¯Auu =
µ(A) −Auu).
5. Full standalone Lean 4.36.0 formalization and exact zero-float audit: All 20 theorems
are machine-checked in lean/TropicalKleeneV2.lean (4,139 lines, zero Mathlib, zero sorry,
zero warnings). All float64 checks from v1 (which had negative roundoff slacks −1.07 × 10−14
and directional residual 1.27 × 10−10) are replaced by an AST-audited pure-integer/exact-
rational verifier (scripts/verify tropical v2.py, 9,523 AST nodes, 0 violations) over 120
sparse Rn×n
max and 120 dense Qn×n disaggregated benchmarks plus two verbatim 6 × 6 integer
showcase matrices, achieving exact zero residuals throughout.
Notation and Scope Distinction.
Throughout, (G, +, 0, ≤) denotes an arbitrary linearly
ordered abelian group (instantiated concretely on Z, Q, and R), and Gmax := G ∪{−∞}
denotes its tropical max-plus semiring with x ⊕y = max(x, y), x ⊗y = x + y, additive identity
−∞, and multiplicative identity 0.
For n ≥1, we distinguish carefully between extended
matrices A ∈Gn×n
max (allowing −∞entries, i.e., arbitrary directed graphs G(A) = (V, E) with
2


E = {(i, j) : Aij > −∞}) and finite-entry matrices A ∈Gn×n (complete directed graphs,
where finite-entry oscillation ceilings such as Theorem 2.6 apply). A matrix A ∈Gn×n
max is
irreducible if G(A) is strongly connected. For v ∈Gn, the Hilbert projective seminorm is
∥v∥H := maxi vi −mini vi. All public artifacts and CI runs reside at https://github.com/
lluiseriksson/tropical-kleene-maslov-certificates-v2.
2
Pillar 1: Walk Telescoping, Kleene-Star Metric Geometry,
and Hilbert Oscillation
Let A ∈Gn×n
max (n ≥1). For k ∈N, define A⊗0 = Imax (0 on the diagonal, −∞off-diagonal) and
A⊗(k+1) = A ⊗A⊗k. The Kleene star and Kleene plus are the finite truncations
A∗:=
n−1
M
k=0
A⊗k,
A+ :=
n
M
k=1
A⊗k.
A directed walk W = (v0, v1, . . . , vL) of length L ≥0 has weight wA(W) := PL−1
r=0 Avr,vr+1 ∈
Gmax (with wA(W) = 0 for L = 0). For a shifted matrix ¯A ∈Gn×n
max with no positive closed
walks, an edge (a, b) is critical in ¯A (written (a, b) ∈Ec( ¯A)) if it lies on at least one closed walk
of weight 0 in ¯A; the critical subgraph is Gc(A) = (V c, Ec).
Theorem 2.1 (Idempotent Semiring & Matrix Power Law — thm01). Over any linearly ordered
abelian group G, (Gmax, ⊕, ⊗, −∞, 0) is an idempotent commutative semiring whose operations
preserve the order ≤. For all n ≥1, A, B, C ∈Gn×n
max, and a, b ∈N, (A ⊗B) ⊗C = A ⊗(B ⊗C)
and A⊗(a+b) = A⊗a ⊗A⊗b.
The next theorem resolves the forward-dependency gap in v1 up front and serves as the
algebraic backbone of all four pillars (cf. [3, 8]).
Theorem 2.2 (Universal Walk Telescoping & Critical-Subgraph Cycle Closure — thm02). Let
A ∈Gn×n
max, u ∈Gn, and µ ∈G satisfy the potential ceiling Aab + ub −ua ≤µ for every finite
edge (a, b) ∈E. Then:
1. Every finite walk W of length L from i to j satisfies wA(W) + uj −ui ≤Lµ.
2. Every finite closed walk W of length L satisfies wA(W) ≤Lµ.
3. If a closed walk W achieves wA(W) = Lµ, then every edge (a, b) ∈W is tight: Aab+ub−ua =
µ.
4. Conversely, every closed walk W whose edges are all tight satisfies wA(W) = Lµ. In particular,
when µ = µ(A) and ¯A = A −µ, every closed walk formed from edges of Gc(A) is critical.
Proof. For any finite walk W = (v0, . . . , vL), summing the reduced-weight inequality Avr,vr+1 +
uvr+1−uvr ≤µ telescopes to wA(W)+uvL−uv0 ≤Lµ, giving (1) and, when vL = v0, (2). Equality
in a sum of terms each bounded by µ forces termwise equality Avr,vr+1+uvr+1−uvr = µ, giving (3).
Conversely, summing termwise equalities along any closed walk telescopes to wA(W) = Lµ,
proving (4). Since every critical edge belongs to a closed walk of weight Lµ, it is tight by (3),
so any closed walk in Gc(A) consists solely of tight edges and therefore achieves weight Lµ
by (4).
Theorem 2.3 (Collatz–Wielandt Duality & Eigenvector Attainment — thm03). Let A ∈Gn×n
max
(n ≥1) (cf. [1, 6, 5]).
1. Upper bound: If v ∈Gn and M ∈G satisfy Aab + vb −va ≤M for all (a, b) ∈E, then every
closed walk of length L has weight ≤LM.
2. Lower bound (finite pigeonhole): If v ∈Gn, m ∈G, and nxt : [n] →[n] satisfy Ai,nxt(i) +
vnxt(i) −vi ≥m for all i, then iterating nxt yields a closed walk C of length 1 ≤L ≤n with
wA(C) ≥Lm.
3


3. Exact eigenvector attainment: If u ∈Gn and µ ∈G satisfy A⊗u = µ+u, then Aij+uj−ui ≤µ
for all (i, j) ∈E and for every i there exists j with Aij + uj −ui = µ.
Theorem 2.4 (Kleene-Star Stabilization, Idempotence & Critical Eigenvector — thm04). Let
¯A ∈Gn×n
max (n ≥1) have no positive closed walks (w ¯
A(C) ≤0 for every closed walk C) (cf. [3, 8]).
Then:
1. Cycle-removal stabilization: Every walk can be shortened to length < n without decreasing its
weight; hence ¯A⊗k ≤¯A∗for every k ∈N.
2. Diagonal normalization & submultiplicativity: ( ¯A∗)ii = 0 and ( ¯A∗)ij ⊗( ¯A∗)jk ≤( ¯A∗)ik for
all i, j, k.
3. Idempotence & Kleene-plus identity: ¯A∗⊗¯A∗= ¯A∗and ¯A ⊗¯A∗= ¯A+.
4. Critical eigenvector theorem: If ( ¯A+)cc = 0 and column c of ¯A∗is finite (ui = ( ¯A∗)ic ∈G for
all i), then ¯A ⊗u = u.
Proof. If a walk W has length L ≥n, the pigeonhole principle finds a repeated vertex splitting
W = p · C · q with C closed; removing C decreases length while w ¯
A(C) ≤0 ensures w ¯
A(W) ≤
w ¯
A(p · q). Strong induction on L yields a walk of length < n, proving (1). Items (2)–(3) follow
immediately from (1) and semiring distributivity. For (4), ( ¯A ⊗u)i = ( ¯A ⊗¯A∗)ic = ( ¯A+)ic ≤
( ¯A∗)ic = ui by (1) and (3), while the reverse inequality holds termwise for k = 1, . . . , n −1 and
for k = 0 at i = c because ( ¯A+)cc = 0 = ( ¯A⊗0)cc.
Theorem 2.5 (Symmetrized Kleene Quotient Pseudometric & Critical-SCC Law — thm05).
Let ¯A ∈Gn×n
max (n ≥1) have no positive closed walks, finite Kleene star Kij := ( ¯A∗)ij ∈G
(guaranteed whenever ¯A is irreducible), and finite potential u ∈Gn with ¯Aab + ub −ua ≤0.
Define dA(i, j) := −(Kij + Kji). Then:
1. dA is a symmetric nonnegative pseudometric on [n]: dA(i, i) = 0, dA(i, j) = dA(j, i) ≥0, and
dA(i, k) ≤dA(i, j) + dA(j, k).
2. Exact zero-distance biconditional: For all i̸ = j, dA(i, j) = 0 if and only if i and j lie in the
same strongly connected component of Gc(A) (there exist non-empty walks P : i →j and
Q : j →i using only edges of Ec( ¯A)).
Proof. Nonnegativity follows from Kij + Kji ≤Kii = 0, and the triangle inequality follows
by negating (Kij + Kjk) + (Kkj + Kji) ≤Kik + Kki. For (2), if dA(i, j) = 0, concatenating
optimal walks P : i →j (weight Kij) and Q : j →i (weight Kji) gives a closed walk of weight
Kij +Kji = 0, so every edge of P and Q belongs to Ec( ¯A). Conversely, if P : i →j and Q : j →i
lie in Ec( ¯A), then by Theorem 2.2(3)–(4) every edge is tight w.r.t. u, hence w ¯
A(P · Q) = 0.
Writing w ¯
A(P) = wP ≤Kij and w ¯
A(Q) = wQ ≤Kji gives 0 = wP + wQ ≤Kij + Kji ≤0, so
dA(i, j) = 0.
Theorem 2.6 (Finite-Entry Hilbert Oscillation Ceiling, Non-Expansiveness & Sharpness —
thm06). Let A ∈Gn×n (n ≥1) be a finite-entry matrix with ∆A := maxi,j,k(Aik −Ajk). Then
(cf. [5, 7]):
1. Oscillation ceiling: For every x ∈Gn, ∥A ⊗x∥H ≤∆A.
2. Hilbert non-expansiveness: For all x, y ∈Gn, ∥A ⊗x −A ⊗y∥H ≤∥x −y∥H.
3. Sharp attainment witness: If (i0, j0, k0) attains Ai0,k0 −Aj0,k0 = ∆A and M ≥maxa,b(Aab −
Aa,k0), then the peaked vector x∗defined by x∗
k0 = M and x∗
k = 0 (k̸ = k0) satisfies (A⊗x∗)a =
Aa,k0 + M for all a, hence achieves exact equality ∥A ⊗x∗∥H = ∆A.
3
Pillar 2: Non-Asymptotic Maslov Sandwiches, Hadamard
Powers, and Tight-Subgraph Trace Rigidity
We work over the ordered field Q (formalized as the constructive-order quotient QField in Lean 4)
and note that every algebraic inequality below extends identically to R. For a nonnegative matrix
M ∈Qn×n
≥0
and k ≥1, let M◦k denote the k-th Hadamard (entrywise) power (M◦k)ij := Mk
ij.
4


Theorem 3.1 (ℓk–ℓ1 Superadditivity & Hadamard-Power Collatz–Wielandt Bracket — thm07).
For any n ≥1, M ∈Qn×n
≥0 , and integer k ≥1 (cf. [2]):
1. For every nonnegative list (a1, . . . , ar) ∈Qr
≥0, Pr
i=1 ak
i ≤
Pr
i=1 ai
k.
2. Entrywise Hadamard submultiplicativity: For every m ∈N and all i, j, ((M◦k)m)ij ≤
((Mm)ij)k.
3. Hadamard Collatz–Wielandt monotonicity: If v ∈Qn
≥0 and λ ≥0 satisfy Mv ≤λv entrywise,
then M◦k(v◦k) ≤λkv◦k entrywise; in particular ρ(M◦k)1/k ≤ρ(M) over R.
Theorem 3.2 (Diagonal Similarity, Row-Sum Ceiling & Cycle Lower Bound — thm08). Let
M ∈Qn×n
≥0 .
1. If d, d−1 ∈Qn satisfy did−1
i
= 1 and M′
ij = diMijd−1
j , then (M′m)ij = di(Mm)ijd−1
j
and
tr(M′m) = tr(Mm) for all m ∈N.
2. If every row sum of M is bounded by R ≥0, then for every m ∈N, every row sum and every
entry of Mm is ≤Rm, and tr(Mm) ≤nRm.
3. For every walk W of length L from i to j, the edge-weight product Q
e∈W Me ≤(ML)ij; for
every closed walk C at c, Q
e∈C Me ≤(ML)cc ≤tr(ML).
Next we resolve the subtle discrepancy between the tight-edge limit matrix S∞and the critical-
subgraph adjacency matrix Acrit that appeared in v1’s Theorem 3.1(c). Given ¯A = A−µ ∈Gn×n
max
and a potential u ∈Gn satisfying ¯Aab + ub −ua ≤0, define the {0, 1}-matrices
(S∞)ij := 1
 ¯Aij ∈G and ¯Aij + uj −ui = 0

,
(Acrit)ij := 1

(i, j) ∈Ec( ¯A)

.
When A ∈Rn×n
max, the diagonally rescaled Maslov matrix D−1
β Mβ( ¯A)Dβ with (Dβ)ii = eβui has
(i, j)-entry exp(β( ¯Aij + uj −ui)), which converges entrywise as β →∞to S∞—not necessarily
to Acrit!
Theorem 3.3 (Tight-Subgraph vs. Critical-Subgraph Trace Identity & Off-Cycle Counterexample
— thm09). Under the hypotheses above:
1. For every vertex c and every closed walk W at c, Q
e∈W (S∞)e = Q
e∈W (Acrit)e ∈{0, 1}.
2. For every k ∈N and every vertex c, (Sk
∞)cc = (Ak
crit)cc and therefore
tr(Sk
∞) = tr(Ak
crit)
(∀k ∈N).
3. Explicit 2 × 2 counterexample (S∞̸ = Acrit): For A =
 0
0
−1 0

with µ = 0 and u = (0, 0)⊤,
edge (0, 1) is tight ((S∞)01 = 1) yet not critical ((Acrit)01 = 0), because every closed walk
through (0, 1) must return via (1, 0) of weight −1. Thus S∞= ( 1 1
0 1 )̸ = ( 1 0
0 1 ) = Acrit, while
tr(Sk
∞) = tr(Ak
crit) = 2 for all k ≥1. (Note that S∞depends on the chosen potential u:
using the canonical Kleene column u = ( ¯A∗)·,0 = (0, −1)⊤, as in verification report.json,
makes edge (1, 0) tight instead and gives S∞= ( 1 0
1 1 )̸ = Acrit with the same traces.)
Proof. By Theorem 2.2(3)–(4), every critical edge is tight (so Acrit ≤S∞entrywise) and every
closed walk composed exclusively of tight edges has weight 0 in ¯A, forcing all its edges to
be critical. Thus a closed walk has product 1 in S∞iff it has product 1 in Acrit, giving (1).
Expressing (Mk)cc as the sum of Q
e∈W Me over all length-k closed walks at c gives (2). Item (3)
is verified directly by tracking walks from vertex 1 to vertex 0 (weight ≤−1).
Theorem 3.4 (Newton Identities & Equal-Traces Spectral Rigidity — thm10). Let e0(p) := 1
and (k + 1)ek+1(p) := Pk
j=0(−1)jek−j(p)pj+1 define Newton’s elementary symmetric coefficients
over Q from a trace sequence (pr)r≥1. If p(1)
r
= p(2)
r
for all 1 ≤r ≤n, then em(p(1)) = em(p(2))
for all 0 ≤m ≤n and the characteristic polynomials agree at every x ∈Q. Combining with
Theorem 3.3(2), S∞and Acrit have the exact same characteristic polynomial, identical nonzero
eigenvalues, and identical spectral radius ρ(S∞) = ρ(Acrit).
5


Theorem 3.5 (Exact Non-Asymptotic Maslov Dequantization Sandwich — thm11). Let E :
G →Q≥0 be any monotone exponential homomorphism (E(0) = 1, E(a + b) = E(a)E(b),
a ≤b ⇒E(a) ≤E(b), such as E(a) = Bβa for base B > 1) and define (ME)ij := E(Aij) (or 0
if Aij = −∞) (cf. [4, 2]). Then for every A ∈Gn×n
max:
1. Entrywise sandwich: For every k ≥1 and (i, j) with (A⊗k)ij = W ∈G,
E(W) ≤(Mk
E)ij ≤nk−1E(W).
2. Potential-rescaled trace & cycle sandwich: If Aab + ub −ua ≤µ for all (a, b) ∈E, then for all
k ∈N and i ∈[n], (Mk
E)ii ≤nkE(kµ) and tr(Mk
E) ≤nk+1E(kµ); moreover, for every critical
closed walk C of length L at c (wA(C) = Lµ),
E(Lµ) ≤(ML
E)cc ≤tr(ML
E) ≤nL+1E(Lµ).
In particular, over R with E(a) = eβa (β > 0), taking
1
kβ ln and letting k →∞along multiples
of L recovers the sharp non-asymptotic Perron–Frobenius bracket
µ(A) ≤1
β ln ρ(Mβ) ≤µ(A) + ln n
β ,
while diagonal similarity D−1
β Mβ( ¯A)Dβ →S∞together with Theorem 3.4 yields
lim
β→∞
ln ρ(Mβ) −βµ(A)

= ln ρ(S∞) = ln ρ(Acrit).
4
Pillar 3: Perturbation Envelopes, Directional Isolation, and
Single-Edge Kleene Thresholds
For matrices A, ∆∈Gn×n
max sharing the same finite edge support E, define the sup-norm ∥∆∥∞:=
max(i,j)∈E |∆ij| (when E̸ = ∅).
Theorem 4.1 (1-Lipschitz Stability & Non-Critical Circulation Margin — thm12). Let A, B ∈
Gn×n
max share support E.
1. If |Bab −Aab| ≤η (η ≥0) on E, then every walk W of length L satisfies |wB(W)−wA(W)| ≤
Lη, hence |µ(B) −µ(A)| ≤η.
2. If Aab + ub −ua ≤µ on E and a closed walk W of length L contains an edge e0 with
reduced-weight slack Ae0 + ue(2)
0
−ue(1)
0
≤µ −γ (γ ≥0), then wA(W) ≤Lµ −γ.
Theorem 4.2 (Division-Free Directional Perturbation Isolation Threshold — thm13). Let
A, ∆∈Qn×n
max share support E, with ∥∆∥∞≤D (D ≥0). Suppose µ ∈Q and η > 0. For
every critical closed walk C of length Lc ≥1 (with wA(C) = Lcµ), every non-critical closed walk
C′ of length Lnc ≥1 satisfying wA(C′) ≤Lnc(µ −η), and every ε ∈Q satisfying 0 < ε and
ε(2D + 1) ≤η:
Lc wA+ε∆(C′) + (LcLnc) ε ≤Lnc wA+ε∆(C).
Hence when η is the simple-cycle spectral gap of A, every non-critical simple cycle has strictly
smaller perturbed mean than every critical cycle, and the exact right directional derivative satisfies
µ′
+(A; ∆) = µ(A + ε∆) −µ(A)
ε
=
max
C⊆Gc(A)
w∆(C)
|C|

0 < ε ≤
η
2∥∆∥∞+ 1

.
For any ordered pair (u, v) ∈[n]2—explicitly including self-loops u = v—and weight wnew ∈G,
let ¯A[(u, v) ←wnew] denote ¯A with entry (u, v) replaced by wnew.
Theorem 4.3 (Exact Single-Edge Kleene Threshold & Self-Loop Law — thm14). Let ¯A ∈Gn×n
max
(n ≥1) have no positive closed walks and finite Kleene star Kij = ( ¯A∗)ij ∈G.
For any
(u, v) ∈[n]2 (including u = v), set w∗
uv := −Kvu.
6


1. Sub-threshold upper bound & plateau invariance: Whenever wnew ≤w∗
uv, the updated matrix
¯A[(u, v) ←wnew] still has no positive closed walks, so µ(A[(u, v) ←µ(A) + wnew]) ≤µ(A).
In particular, whenever Auv ∈G and 0 ≤δ ≤δ∗
uv := −( ¯Auv + Kvu), entrywise monotonicity
¯A ≤¯A + δeue⊤
v yields exact plateau invariance µ(A + δeue⊤
v ) = µ(A) (whereas δ < 0 can
decrease µ if (u, v) belongs to every critical cycle).
2. Exact threshold criticality: At wnew = w∗
uv, there exists a closed walk through (u, v) of length
1 ≤L ≤n with exact weight 0.
3. Super-threshold strict jump: Whenever wnew ≥w∗
uv, there exists a closed walk through (u, v)
of length 1 ≤L ≤n with weight ≥wnew −w∗
uv (strictly positive whenever wnew > w∗
uv), so
µ(A + δeue⊤
v ) ≥µ(A) + (δ −δ∗
uv)/n > µ(A) for every δ > δ∗
uv.
4. Self-loop specialization (u = v): Since Kuu = 0, w∗
uu = 0 identically, giving δ∗
uu = −¯Auu =
µ(A) −Auu.
Proof. For (1), induct on the multiplicity m ≥0 of edge (u, v) in any open walk W : a →b to
prove that w(W) ≤Kab when m = 0 and w(W) ≤Kau + wnew + Kvb when m ≥1 (splitting at
the first occurrence of (u, v) and using Kvu +wnew ≤0 to absorb repeated passes). For any closed
walk (b = a) with m ≥1, submultiplicativity Kva + Kau ≤Kvu yields w(W) ≤wnew + Kvu ≤0.
For (2)–(3), since ¯Auv ≤Kuv ≤−Kvu = w∗
uv ≤wnew, we have ¯A ≤¯A[(u, v) ←wnew] entrywise;
appending an optimal Kleene-star walk q : v →u of length < n (weight Kvu in ¯A) to edge (u, v)
produces a closed walk of length ≤n and weight ≥wnew + Kvu = wnew −w∗
uv. At wnew = w∗
uv,
combining with (1) forces exact weight 0. Item (4) follows immediately from Kuu = 0.
Theorem 4.4 (Zero-Threshold Critical-Edge Characterization — thm15). Under the hypotheses
of Theorem 4.3, every finite edge ¯Aab = w ∈G obeys δ∗
ab := −(w + Kba) ≥0, and δ∗
ab = 0 ⇐⇒
(a, b) ∈Ec( ¯A).
5
Pillar 4: Assignment-Cycle Duality, Power-Growth Envelopes,
and Hilbert–Kleene Column Identity
Theorem 5.1 (Universal Assignment-Cycle Upper Bound — thm16). Let A ∈Gn×n
max (n ≥1)
admit potential u ∈Gn and ceiling µ ∈G (Aab + ub −ua ≤µ). Then every permutation σ ∈Sn
with finite edge weights Ai,σ(i) ∈G satisfies Pn
i=1 Ai,σ(i) ≤nµ (cf. [8]).
Theorem 5.2 (Exact Assignment-Cycle Equality Biconditional — thm17). Under the hypotheses
of Theorem 5.1, letting ¯A := A −µ,
n
X
i=1
Ai,σ(i) = nµ ⇐⇒∀i ∈[n], (i, σ(i)) ∈Ec( ¯A)
(i.e., the cycle decomposition of σ is a vertex-disjoint critical cycle cover of [n] in Gc(A)).
Proof. Since P
i uσ(i) = P
i ui, P
i Ai,σ(i) = P
i(Ai,σ(i) + uσ(i) −ui) ≤nµ with equality iff every
edge (i, σ(i)) is tight. If equality holds, each vertex i lies in a finite orbit cycle of σ whose edges
are all tight, so by Theorem 2.2(4) every (i, σ(i)) ∈Ec( ¯A). Conversely, if every (i, σ(i)) ∈Ec( ¯A),
Theorem 2.2(3) forces every (i, σ(i)) to be tight, so the telescoped sum equals nµ.
Theorem 5.3 (Uniform Power-Growth Envelopes & Periodic Critical Attainment — thm18).
Let A ∈Gn×n
max admit potential u ∈Gn and ceiling µ ∈G. Then:
1. For every k ∈N and finite (A⊗k)ij = w, w ≤kµ + (ui −uj) ≤kµ + ∥u∥H.
2. For every k ∈N and finite (A⊗k)ii = w, w ≤kµ.
3. If a closed walk C of length g ≥1 at c attains wA(C) = gµ, then (A⊗(mg))cc = mgµ for every
m ∈N.
7


Theorem 5.4 (Exact Hilbert–Kleene Column Identity & Reducible Obstruction — thm19).
1. Hilbert–Kleene column distance identity: For any no-positive-cycle ¯A ∈Gn×n
max (n ≥1) with
finite Kleene star Kij = ( ¯A∗)ij ∈G, the symmetrized Kleene pseudometric equals the Hilbert
projective distance between the corresponding columns of ¯A∗identically:
∥( ¯A∗)·,i −( ¯A∗)·,j∥H = −(Kij + Kji) = dA(i, j)
(∀i, j ∈[n]).
2. Reducible obstruction witness: The 2 × 2 reducible matrix R =
0
1
−∞−1

has no positive
cycles (µ = 0) yet (R∗)10 = −∞, confirming strong connectivity is essential for finiteness of
dA.
Proof. By Theorem 2.4(2), Kri + Kij ≤Krj implies Kri −Krj ≤−Kij for all r, with equality
at r = i since Kii = 0; hence maxr(Kri −Krj) = −Kij. Symmetrically, Krj + Kji ≤Kri implies
Kri −Krj ≥Kji for all r, with equality at r = j since Kjj = 0; hence minr(Kri −Krj) = Kji.
Subtracting gives ∥K·,i −K·,j∥H = −Kij −Kji = dA(i, j).
Theorem 5.4(1) explains geometrically why dA vanishes on each critical SCC: columns of ¯A∗
indexed by vertices in the same critical SCC are tropical scalar multiples (additive translates) of
one another, hence projectively identical under ∥· ∥H. Finally, our witness atlas (thm20, Table 2)
certifies non-vacuity of all four pillars on explicit Z and Q witnesses.
6
Verbatim 6 × 6 Showcase Matrices, Exact Zero-Float Verifica-
tion, and Lean 4 Audit
To make every analytical identity transparently checkable by hand and by machine, we exhibit
two explicit 6 × 6 integer showcase matrices (indexed v0, . . . , v5) alongside our 240-matrix
disaggregated benchmark suite.
Example 6.1 (Sparse Dual-SCC Matrix M6,A ∈R6×6
max and Dense Cover Matrix M6,B ∈Z6×6).
M6,A =








−∞
2
−∞
−∞
−∞
−∞
2
−∞
2
−∞
−∞
0
−∞
−∞
−∞
3
−∞
−∞
−∞
−∞
−∞
−∞
1
−∞
−∞
−∞
2
−∞
−∞
1
1
−∞
−∞
−∞
−∞
−1








,
M6,B =








1
4
0
1
−1
0
2
0
1
0
0
−1
0
1
1
5
0
1
−1
0
1
0
1
0
1
−1
0
1
2
3
0
1
−1
0
3
1








.
Exact rational verification (verification report.json, SHA-256 744afbd6...c0e6d6) certi-
fies:
 M6,A (sparse, dual critical SCCs, S∞̸ = Acrit, no critical cover): µ(M6,A) = 2, two
critical SCCs {v0, v1} (2-cycle) and {v2, v3, v4} (3-cycle), non-critical vertex v5, eigenvector
u = ( ¯A∗)·,0 = (0, 0, −2, −3, −2, −1)⊤(∥u∥H = 3). The non-critical edges (v4, v5) and (v5, v0)
are tight for u, so S∞̸ = Acrit entrywise, yet both have identical trace sequence (0, 2, 3, 2, 0, 5)
and Newton characteristic coefficients e = (1, 0, −1, 1, 0, −1, 0) (characteristic polynomial
λ6 −λ4 −λ3 + λ = λ(λ2 −1)(λ3 −1)). Single-edge thresholds: δ∗
01 = 0 (critical, slope
1/2), δ∗
45 = 2 (non-critical, slope 1/6), δ∗
15 = 3 (non-critical, slope 1/3), and self-loop
δ∗
55 = µ −A55 = 3 (slope 1). Maximum assignment weight is 10 < 12 = 6µ (no critical cycle
cover). Directional derivative with ηgap = 1/3, D∞= 2, ε = 1/18 yields exact right derivative
1/2 with exact residual 0.
 M6,B (dense finite-entry, critical cover, sharp Hilbert ceiling): µ(M6,B) = 3, three
disjoint critical 2-cycles {v0, v1}, {v2, v3}, {v4, v5} forming a critical cycle cover achieving
exact assignment equality 18 = 6µ, eigenvector u = (0, −1, −2, −4, −2, −2)⊤(∥u∥H = 4),
S∞̸ = Acrit (four tight non-critical edges (3, 0), (3, 1), (3, 4), (4, 0)) with identical trace sequence
8


Figure 1: Visual summary of exact v2 certificates. (a) Exact Kleene-star quotient pseudometric
dA(i, j) = ∥( ¯A∗)·,i −( ¯A∗)·,j∥H on M6,A, exposing zero-distance critical SCC blocks {v0, v1} and
{v2, v3, v4} while (v4, v5), (v5, v0) are tight non-critical edges (S∞̸ = Acrit). (b) Exact single-edge
phase transitions µ(M6,A + δeue⊤
v ) illustrating plateau invariance and exact jump thresholds for
a critical edge (δ∗
01 = 0), non-critical edge (δ∗
45 = 2), and self-loop (δ∗
55 = 3). (c) Non-asymptotic
Maslov log-trace sandwiches (k = 6) for M6,A and M6,B. (d) Disaggregated 240-matrix exact
zero-float benchmark audit (n = 3, . . . , 8) and empirical frequency of S∞̸ = Acrit with identical
characteristic polynomial (227/240 = 94.6%).
(0, 6, 0, 6, 0, 6). Finite-entry Hilbert oscillation ceiling ∆M6,B = 5 is attained exactly by the
Theorem 2.6(3) peaked witness. Exact base-2 Maslov traces for k = 1, 2, 3 satisfy 8 ≤12 ≤288,
64 ≤449 ≤13824, and 512 ≤7629/2 ≤663552. Directional derivative across all 415 simple
cycles (ηgap = 3/5, ε = 1/10) has exact residual 0.
Hardened Zero-Float Verifier & 6-Suite Red-Team Tests.
All 240 benchmarks in
Table 1 are generated by a deterministic 64-bit integer linear congruential generator (IntLCG,
avoiding Python’s random module); to exercise multi-SCC tight-edge and exact-Maslov regimes
systematically, every 4th sparse instance (idx%4==0) plants two critical self-loops plus a tight
bridge and every 5th dense instance (idx%5==0) uses integer entries with planted critical self-
loops (which contributes alongside the canonical Kleene column potential u = ( ¯A∗)·,c0 to the
high 227/240 rate of S∞̸ = Acrit). Dense benchmarks verify all n self-loops plus 6 off-diagonal
thresholds per matrix (n + 6 edges, 1, 380 total), while both 6 × 6 showcases verify every finite
edge (10 in M6,A and 36 in M6,B). All 120/120 dense Qn×n benchmarks verified the exact Hilbert
oscillation ceiling, peaked sharpness attainment, and non-expansiveness, and all 96/96 integer-
entry benchmarks with n ≤6 (80 sparse + 16 dense) verified exact base-2 Maslov entrywise
9


Table 1: Disaggregated exact zero-float benchmark audit (scripts/verify tropical v2.py,
9,523 AST nodes, 0 violations; canonical report SHA-256 744afbd6...c0e6d6). Every instance
passed 100% of Kleene-star, Collatz–Wielandt, Hilbert–Kleene column identity, trace/Newton
charpoly, and tropical power-growth checks with exact rational slack ≥0 and exact 0 directional
residual.
Suite
Dim n Count
Pass S∞̸ = Acrit Edge Thresh. Dir. Deriv. (0 res.) Crit. Covers
Sparse Rn×n
max
3
20
20/20
13/20
124
20/20
7/20
Sparse Rn×n
max
4
20
20/20
18/20
170
20/20
2/20
Sparse Rn×n
max
5
20
20/20
20/20
169
20/20
0/20
Sparse Rn×n
max
6
20
20/20
20/20
181
20/20
0/20
Sparse Rn×n
max
7
20
20/20
20/20
181
—
—
Sparse Rn×n
max
8
20
20/20
20/20
186
—
—
Dense Qn×n
3
20
20/20
17/20
180
20/20
3/20
Dense Qn×n
4
20
20/20
19/20
200
20/20
1/20
Dense Qn×n
5
20
20/20
20/20
220
20/20
0/20
Dense Qn×n
6
20
20/20
20/20
240
20/20
0/20
Dense Qn×n
7
20
20/20
20/20
260
—
—
Dense Qn×n
8
20
20/20
20/20
280
—
—
Total
3–8
240 240/240
227/240
2,391
160/160
13/160
and trace sandwiches plus Hadamard-power submultiplicativity. The companion red-team test
suite (tests/test redteam.py, 6/6 suites passing via pytest on CI) executes live Lean 4.36.0
compilation and exact 20-theorem axiom-set auditing, tests 10 synthetic AST forgeries (float
literal, complex literal, float(), true division /, augmented true division /=, non-constant **,
negative **, negative pow(), import numpy, eval()), verifies bit-for-bit SHA-256 determinism,
and confirms rejection of forged Kleene stars, forged oscillation ceilings, forged critical adjacency
matrices, forged Maslov bounds, and forged edge thresholds.
7
Epistemic Scope Boundaries and Honest Positioning
To ensure strict scientific calibration, we state the exact scope of our claims and formalization
boundaries:
1. Novelty vs. unification: Classical max-plus foundations (Karp’s cycle mean [1], Kleene-star
eigenvectors [3, 8], Collatz–Wielandt duality [6, 5], Friedland’s Hadamard-power limit [2],
and Maslov dequantization [4]) are well established in the literature. Our contribution is
their self-contained, machine-checked unification over arbitrary linearly ordered abelian groups
together with quantitative tightenings and corrections: the explicit S∞̸ = Acrit trace/Newton
spectral rigidity theorem (Theorems 3.3–3.4), the explicit Hilbert–Kleene column distance
identity (Theorem 5.4), the constructive peaked sharpness witness for the oscillation ceiling
(Theorem 2.6(3)), the division-free directional-perturbation margin (Theorem 4.2), and the
unified off-diagonal and self-loop single-edge threshold theorem (Theorem 4.3).
2. Finite-dimensional, irreducibility, and existence boundaries: All matrix results apply
to finite dimension n ≥1. Extended-real matrices A ∈Gn×n
max require irreducibility (strong
connectivity) to guarantee finite Kleene star K ∈Gn×n and finite metric dA, as certified
by the reducible obstruction witness in Theorem 5.4(2). In Lean 4, Karp’s existence of
µ(A) and the graph-connectivity implication “irreducible ⇒finite Kleene star K” are not
separately formalized; instead, thm05, thm14, thm15, and thm19 take finiteness of K (and
no-positive-cycle ¯A) as explicit hypotheses, while the exact rational Python verifier computes
µ(A) and certifies strong connectivity and finiteness of K on every benchmark. The Hilbert
oscillation ceiling ∆A (Theorem 2.6) applies specifically to finite-entry matrices A ∈Gn×n.
10


Table 2:
Complete 1-to-1 Lean 4.36.0 formalization and exact #print axioms audit of
lean/TropicalKleeneV2.lean (4,139 lines, standalone zero-Mathlib, -DwarningAsError=true,
0 sorryAx, 0 Lean.ofReduceBool).
“C” denotes constructive ([propext] or [propext,
Quot.sound], zero Classical.choice, 13/20 theorems); “Cl” denotes standard classical
([propext, Classical.choice, Quot.sound], 7/20 theorems).
Ref.
Lean Theorem Name (TropicalKleeneV2.*)
Domain Ax. Core Verified Statement
Thm 2.1 thm01 trop idempotent semiring and monotone
Any G
C
Semiring laws, order monotonicity, A⊗(a+b) = A⊗a ⊗A⊗b
Thm 2.2 thm02 walk telescoping and critical edge potential
Any G
C†
Walk telescoping, tightness, Gc(A) cycle closure
Thm 2.3 thm03 collatz wielandt universal duality and eigenvector equality
Any G
C
CW upper/lower pigeonhole bounds & eigenvector eq.
Thm 2.4 thm04 kleene star no pos cycle stabilization and eigenvector
Any G
C
Cycle removal, ¯
A⊗k ≤¯
A∗, idemp., ¯
A ⊗¯
A∗= ¯
A+, eig.
Thm 2.5 thm05 kleene quotient pseudometric and critical scc characterization Any G
C
Pseudometric dA & dA(i, j) = 0 ⇐⇒same crit. SCC
Thm 2.6 thm06 hilbert oscillation ceiling and nonexpansiveness
Any G
C
Ceiling ∥A ⊗x∥H ≤∆A, non-exp., peaked witness
Thm 3.1 thm07 ell p superadditivity and hadamard collatz wielandt
QField
Cl
P ak
i ≤(P ai)k, (M◦k)m ≤(Mm)◦k, CW bracket
Thm 3.2 thm08 diagonal similarity row sum and cycle lower bound
QField
Cl
Diag. sim. trace inv., row-sum ceiling, walk lower bd.
Thm 3.3 thm09 tight subgraph trace identity and off cycle counterexample
G, Z
Cl
tr(Sk
∞) = tr(Ak
crit) + 2 × 2 S∞̸ = Acrit witness
Thm 3.4 thm10 newton identities equal traces equal charpoly
QField
Cl
Newton recurr., equal traces ⇒identical charPolyVal
Thm 3.5 thm11 exact maslov dequantization sandwich
G →Q
Cl
Entrywise nk−1 & trace nk+1 Maslov sandwiches
Thm 4.1 thm12 perturbation envelopes and lipschitz stability
Any G
C
1-Lipschitz walk envelope & non-crit. edge margin
Thm 4.2 thm13 directional perturbation noncritical isolation threshold
QField
C
Walk-level perturbed isolation gap under ε(2D + 1) ≤η
Thm 4.3 thm14 single edge kleene threshold and plateau invariance
Any G
C
Sub-thresh. NPC, threshold crit., jump, self-loop u = v
Thm 4.4 thm15 critical edge zero threshold and noncritical strict positivity
Any G
C
δ∗
ab ≥0 and δ∗
ab = 0 ⇐⇒(a, b) ∈Ec( ¯
A)
Thm 5.1 thm16 assignment cycle universal upper bound
Any G
C
Permutation sum P
i Ai,σ(i) ≤nµ
Thm 5.2 thm17 assignment cycle equality iff critical cover
Any G
Cl
P
i Ai,σ(i) = nµ ⇐⇒critical cycle cover
Thm 5.3 thm18 tropical power growth and periodic critical attainment
Any G
C
(A⊗k)ij ≤kµ + ∥u∥H & periodic (A⊗mg)cc = mgµ
Thm 5.4 thm19 hilbert kleene column identity and reducible obstruction
G, Z
C
∥K·,i −K·,j∥H = dA(i, j) + reducible 2 × 2 witness
Atlas
thm20 concrete nonvacuity witness atlas
Z, Q
Cl
Concrete witnesses incl. live maslovMat trace 9/4 ∈[1, 8]
† thm02 depends only on [propext] (not even Quot.sound).
3. Algebraic vs. determinant and transcendental boundaries: In Lean 4, thm10 for-
malizes the Newton recurrence and proves that equal trace sequences uniquely determine
the recursively defined characteristic polynomial charPolyVal, without formalizing the de-
terminant expansion det(xI −M) from scratch (connecting traces to det(xI −M) over
characteristic 0 is standard linear algebra). Likewise, thm07 and thm11 prove exact algebraic
inequalities over Q (for any monotone exponential homomorphism E : G →Q≥0, instantiated
live in thm20 via pow2Exp); the real-analytic spectral-radius corollaries ρ(M◦k)1/k ≤ρ(M),
µ ≤1
β ln ρ(Mβ) ≤µ + ln n
β , and the β →∞Perron–Frobenius limit sit outside the Lean 4
algebraic core.
References
[1] R. M. Karp, A characterization of the minimum cycle mean in a digraph, Discrete Mathe-
matics 23 (1978), 309–311.
[2] S. Friedland, Limit eigenvalues of nonnegative matrices, Linear Algebra and its Applications
74 (1986), 173–178.
[3] F. Baccelli, G. Cohen, G. J. Olsder, and J.-P. Quadrat, Synchronization and Linearity: An
Algebra for Discrete Event Systems, Wiley, 1992.
[4] G. L. Litvinov and V. P. Maslov, The correspondence principle for idempotent calculus and
some computer applications, in Idempotency, Cambridge University Press, 1998, 420–443.
[5] S. Gaubert and J. Gunawardena, The Perron–Frobenius theorem for homogeneous, monotone
functions, Transactions of the American Mathematical Society 356 (2004), 4931–4950.
[6] M. Akian, R. Bapat, and S. Gaubert, Max-plus algebra, in Handbook of Linear Algebra,
Chapman & Hall/CRC, 2006.
[7] B. Heidergott, G. J. Olsder, and J. van der Woude, Max Plus at Work: Modeling and Analysis
of Synchronized Systems, Princeton University Press, 2006.
11


[8] P. Butkoviˇc, Max-linear Systems: Theory and Algorithms, Springer Monographs in Mathe-
matics, Springer, 2010.
12
