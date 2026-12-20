# Machine-Checked Rooted-Tree Majorants, Forced-Hole Fiber Bounds, and Critical-Boundary Catalan Ceilings for Polymer Expansions with Holes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-505NQZHR7P9TQ8SA/](https://airr.science/papers/ARR-2026-505NQZHR7P9TQ8SA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-505NQZHR7P9TQ8SA/ARR-2026-505NQZHR7P9TQ8SA-v2.pdf](https://airr.science/papers/ARR-2026-505NQZHR7P9TQ8SA/ARR-2026-505NQZHR7P9TQ8SA-v2.pdf)
- **AIRR Identifier:** `ARR-2026-505NQZHR7P9TQ8SA` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, cluster expansion, polymer expansion with holes, Catalan numbers, rooted plane trees, Penrose tree-graph inequality, Steiner metric, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 3.43/10 (3★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026505nqzhr7p9tq8sa.v2](https://n2t.net/ark:/77985/a1arr2026505nqzhr7p9tq8sa.v2)

## How to Cite

> Lluis Eriksson (2026). Machine-Checked Rooted-Tree Majorants, Forced-Hole Fiber Bounds, and Critical-Boundary Catalan Ceilings for Polymer Expansions with Holes. AIRR.SCIENCE, ARR-2026-505NQZHR7P9TQ8SA (v2). https://airr.science/papers/ARR-2026-505NQZHR7P9TQ8SA/

```bibtex
@article{arr_2026_505nqzhr7p9tq8sa,
  author  = {Lluis Eriksson},
  title   = {{Machine-Checked Rooted-Tree Majorants, Forced-Hole Fiber Bounds, and Critical-Boundary Catalan Ceilings for Polymer Expansions with Holes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-505NQZHR7P9TQ8SA (v2)},
  url     = {https://airr.science/papers/ARR-2026-505NQZHR7P9TQ8SA/},
}
```

## Abstract

We present a completely self-contained mathematical proof, standalone zero-Mathlib Lean 4.36.0 formalization (38 audited theorems, -DwarningAsError=true, 0 sorry, 0 warnings, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]), and AST-audited zero-float exact rational Python/SymPy verification suite (5 suites, 7/7 pytest -W error) for rooted-tree majorants of cluster expansions for polymer systems with excluded regions (holes) on the discrete torus (Z/LZ)^d. This v2 revision of ARR-2026-505NQZHR7P9TQ8SA removes every external upstream repository and Mathlib dependency of v1, supplies complete proofs of every combinatorial, geometric, and tree-graph step, and introduces five substantive sharpenings: (1) an exact forced-hole reconstruction lemma tightening the fiber cardinality bound from 2^((3^d+1)|S|) to 2^((3^d-1)|S|), paired with a depth-first plane-tree bound C_{m-1}(3^d-1)^{m-1} on rooted connected subsets, reducing the smallness-gate constant by exact factors 81/8 = 10.125x (d=2) and 729/26 = 28.04x (d=3) and expanding the admissible regime to kappa_0 > 9.011 (d=2) and kappa_0 > 22.6663 (d=3); (2) a self-contained zero-Mathlib bijective proof of the exact rooted child-factorial Catalan identity sum_{T in T(K_{n+1})} prod_v c_T(v)! = n! C_n via rigid labelled rooted plane trees, Dyck words, and Andre's reflection involution; (3) a general two-rate (kappa_1, kappa_2) leaf-peeling majorant (n+1) S#_{w,r}(n) <= C_n Sigma_1(d,kappa_1)^{n+1} kappa_2^{-n} with self-contained proof of Penrose's tree-graph inequality |phi^T(X)| <= tau(G(X)), improving the certified leaf ratio at (2,16) by >5.65e5x (symmetric split) and >1.15e11x (asymptotically optimal split kappa_2 = 1); (4) sharp spanning-tree Steiner superadditivity rho(Y) + 1 + n <= sum_j (rho(X_j)+1) (tight, with explicit equality witness on (Z/8Z)^2), yielding an extra e^{-beta n} factor and exact Catalan prefactor in the target-preserving bound T#_{w,Y}(n) <= e^{-beta n} W_beta(Y) C_n B^{n+1} K^n; and (5) an exact telescoping identity sum_{k=0}^N C_k/4^k = 2 - (2N+1)C_N/4^N < 2, closing the critical activity boundary |eps| = eps^* = (4BK)^{-1} with uniform pole-free sum <= 2B.

## Full Text

AIRR.SCIENCE · ARR-2026-505NQZHR7P9TQ8SA v2 [Mathematical Physics] 8 Dec 2026

Machine-Checked Rooted-Tree Majorants,
Forced-Hole Fiber Bounds, and Critical-Boundary
Catalan Ceilings for Polymer Expansions with Holes
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026
AIRR.SCIENCE Record ARR-2026-505NQZHR7P9TQ8SA (Version 2) ·
https://airr.science/papers/ARR-2026-505NQZHR7P9TQ8SA/

Abstract
We present a completely self-contained mathematical proof, standalone zero-Mathlib
Lean 4.36.0 formalization (38 audited theorems, -DwarningAsError=true, 0 sorry,
0 warnings, 0 native_decide, axioms strictly within [propext, Classical.choice,
Quot.sound]), and AST-audited zero-float exact rational Python/SymPy verification suite
(5 suites, 7/7 pytest -W error) for rooted-tree majorants of cluster expansions for polymer systems with excluded regions (holes) on the discrete torus (Z/LZ)d . This v2 revision of ARR-2026-505NQZHR7P9TQ8SA removes every external upstream repository and
Mathlib dependency of v1, supplies complete proofs of every combinatorial, geometric,
and tree-graph step, and introduces five substantive sharpenings: (1) an exact forcedhole reconstruction lemma proving that every hole-respecting polymer X admitting a
connected Steiner connector S is uniquely determined by S and its free holes touching
d
d
∂ext S = N [S] \ S, tightening the fiber cardinality bound from 2(3 +1)|S| to 2(3 −1)|S| ,
paired with a depth-first plane-tree bound Cm−1 (3d − 1)m−1 on rooted connected subsets,
which reduces the smallness-gate constant by exact factors 81/8 = 10.125× (d = 2) and
729/26 ≈ 28.04× (d = 3) and expands the admissible regime to κ0 > 9.011 (d = 2) and
κ0 > 22.666 (d = 3); (2) a self-contained
zero-Mathlib
bijective proof of the exact rooted
P
Q
child-factorial Catalan identity T ∈T (Kn+1 ) v cT (v)! = n! Cn via rigid labelled rooted
plane trees, Dyck words, and André’s reflection involution; (3) a general two-rate (κ1 , κ2 )
#
leaf-peeling majorant (n + 1)Sw,r
(n) ≤ Cn Σ1 (d, κ1 )n+1 κ−n
(with self-contained proof of
2
T
Penrose’s tree-graph inequality |φ (X)| ≤ τ (G(X))), improving the certified leaf ratio at
(d, κ0 ) = (2, 16) by > 5.65 × 105 × under symmetric splitting and > 1.15 × 1011 × under
the asymptotically optimal
split κ2 = 1; (4) sharp spanning-tree Steiner superadditivPn
ity ρ(Y ) + 1 + n ≤ j=0 (ρ(Xj ) + 1) (tight, with explicit equality witness on (Z/8Z)2 ),
yielding an extra exponential suppression factor e−βn and exact Catalan prefactor in the
#
target-preserving bound Tw,Y
(n) ≤ e−βn Wβ (Y )Cn B n+1 K n ; and (5) an exact telescoping
PN
identity k=0 Ck /4k = 2 − (2N + 1)CN /4N < 2, which closes the critical activity boundary
|ε| = ε∗ = (4BK)−1 with uniform pole-free sum ≤ 2B and eliminates the (1 − ε/ε∗ )−1 divergence of geometric 4n majorants. Scope is strictly restricted to finite-torus combinatorial
and cluster-expansion tree majorants; no continuum limit, infinite-volume Gibbs state, or
gauge-theoretic smallness verification is claimed.

1

Introduction and Summary of v2 Upgrades

Cluster (polymer) expansions express log-partition functions and connected correlations of lattice
statistical-mechanics and constructive field-theory models as absolutely convergent sums over
1


connected polymer tuples [11, 10, 3]. By tree-graph inequalities of Penrose type [12, 1], signed
Ursell coefficients are dominated by spanning-tree counts τ (G(X)) of the polymer incompatibility
graph. In Balaban–Dimock renormalization-group analyses of large-field regions [2, 4, 5, 6],
polymers live on the discrete cube torus (Z/LZ)d and must respect a separated family H of
excluded regions (holes), treating each hole as an atomic unit and measuring polymer size by
the Steiner length ρ(X) of the polymer skeleton inside X.
Version 1 of this record [7] announced five Lean 4 theorems embedded inside a monolithic
external Mathlib repository with pin drift, deferred the proofs of both the Penrose passage and
d
several geometric lemmas to upstream modules, relied on a conservative fiber entropy 2(3 +1)|S|
and a crude walk count (3d )2 per step, collapsed all analytic constants into a single maximum
P
−1
M = max(1, κ−1
j (ρ(Xj ) + 1),
0 , (1 − G) ), used the non-tight Steiner inequality ρ(Y ) + 1 ≤
and relied on floating/interval transcripts rather than exact rational certificates.
This v2 revision is a complete, self-contained mathematical and formal reconstruction that
eliminates every upstream dependency and improves all five core bounds:
1. Tightened forced-hole fiber bound and Catalan–DFS gate (Section 2). We
prove that for any polymer X with connected Steiner connector S (sk(X) ⊆ S ⊆ X), the
S
skeleton is uniquely fixed as sk(X) = S \ H, every hole intersecting S is forced into X,
and every hole in X disjoint from S must meet the exterior boundary ∂ext S = N [S] \ S
(Theorems 2.4–2.5). Consequently, the fiber cardinality over S is at most 2|∂ext S| ≤ 2∆|S|
d
with ∆ = 3d − 1, saving two binary entropy bits per cube over v1’s 2(3 +1)|S| . Combining
this with a depth-first plane-tree bound Cm−1 ∆m−1 on rooted connected subsets of size m
(Theorem 2.6) yields the sharpened smallness gate
d

Gsharp (d, κ0 ) := 4(3d − 1) 23 −1 e−κ0 < 1,

(1)

d

which improves on v1’s gate Gv1 (d, κ0 ) = (3d )2 23 +1 e−κ0 by exact factors 81/8 = 10.125×
(d = 2) and 729/26 ≈ 28.0385× (d = 3), shifting the critical decay threshold κ∗ (2) from
11.3259 to 9.0109 and κ∗ (3) from 25.9998 to 22.6662. We also correct v1’s imprecise degree
statement by proving |{y : y ∼ x}| ≤ 3d − 1 for all L ≥ 1 (with equality for L ≥ 3).
2. Standalone zero-Mathlib bijective Catalan identity (Section 3). We give a com
plete, self-contained proof (and zero-Mathlib Lean 4.36.0 formalization) of (n + 1)Cn = 2n
n
via the left-child/right-sibling bijection, Dyck parenthesis encoding, and André’s reflection involution, followed by the rigid labelled rooted plane-tree bijection proving
P
Qn
T ∈T (Kn+1 ) v=0 cT (v)! = n! Cn (Theorems 3.2 and 3.3). This subsumes the standalone
Catalan note [9] with zero external dependencies.
3. Self-contained Penrose inequality, two-rate leaf peeling, and optimal splitting
(Section 4). We include a self-contained proof of Penrose’s tree-graph inequality |φT (X)| ≤
τ (G(X)) (Theorem 4.1) and separate the one-pin polymer sum B = Σsharp
(d, κ1 ) from the
1
−1
factorial moment constant K = κ2 for any weight w ≤ Wκ1 +κ2 (Theorem 4.3). Retaining
B and K separately eliminates the artificial max(1, . . . ) floor of v1, tightening the leaf
ratio at (2, 16) by > 5.65 × 105 × at symmetric split (κ0 , κ0 ) and by > 1.15 × 1011 × at the
asymptotically optimal split κ2 = 1, κ1 = 2κ0 − 1 (Proposition 4.4).
4. Sharp spanning-tree Steiner superadditivity and exponentially tightened target
preservation (Section 4.3). We prove the tight spanning-tree Steiner inequality ρ(Y ) +
P
P
1 + n ≤ nj=0 (ρ(Xj ) + 1), equivalently ρ(Y ) ≤ nj=0 ρ(Xj ) (Theorem 4.5), with a machinechecked equality witness on (Z/8Z)2 . This sharpens v1’s target-preserving bound by an
additional exponential factor e−βn and the exact Catalan factor Cn (Theorem 4.6).
5. Exact telescoping identity closing the critical activity boundary (Section 4.4).
Version 1 asserted that the Catalan factor Cn leaves boundary convergence unchanged and
2


disclaimed convergence at equality ε = ε∗ . We prove the exact identity
N
X
Ck
k=0

4k

=2−

(2N + 1)CN
<2
4N

(∀N ∈ N),

(2)

establishing absolute convergence of the Catalan majorant series at the critical boundary
|ε| = ε∗ = (4BK)−1 with uniform pole-free sum ≤ 2B and explicit truncation remainder
N
B (Theorem 4.7).
≤ (2N +1)C
4N
All 38 core combinatorial, geometric, ordered-field, rational-gate, and nonvacuity theorems are formally verified in standalone zero-Mathlib Lean 4.36.0
(lean/RootedTreeMajorants.lean), audited by lean/AuditAxioms.lean, and cross-checked
by an AST-audited zero-float exact rational Python/SymPy suite (src/exact_verify.py, 7/7
pytest -W error). Every verification boundary and non-claim is documented explicitly in
Section 7 and Appendix A.

2

Discrete Cube Geometry, Hole Families, and Exact ForcedHole Fiber Bounds

Fix integers d ≥ 1 and L ≥ 1, and set ∆ := 3d − 1.
Definition 2.1 (Discrete torus and sup-metric cube graph). The cube set is the finite discrete
torus Qd,L := (Z/LZ)d . Two cubes x, y ∈ Qd,L are adjacent, written x ∼ y, if x ̸= y and for
every coordinate i ∈ {1, . . . , d} we have xi − yi ∈ {0, 1, −1} (mod L). The closed neighborhood
S
of x is N [x] := {y ∈ Qd,L : y = x or y ∼ x}, and for S ⊆ Qd,L we define N [S] := x∈S N [x]
and the exterior boundary ∂ext S := N [S] \ S. A subset S ⊆ Qd,L is connected if any two cubes
u, v ∈ S are joined by a finite walk u = w0 , w1 , . . . , wk = v with wj ∈ S and wj ∼ wj+1 .
Lemma 2.2 (Uniform degree bound on Qd,L ). For all d ≥ 1, L ≥ 1, and every x ∈ Qd,L , we
have |N [x]| ≤ 3d and |{y ∈ Qd,L : y ∼ x}| ≤ 3d − 1 = ∆, with equality whenever L ≥ 3.
Proof. In each coordinate i ∈ {1, . . . , d}, the residues b ∈ Z/LZ satisfying b − xi ∈ {0, 1, −1}
(mod L) form a subset of {xi , (xi + 1) mod L, (xi + L − 1) mod L}, whose cardinality is
min(3, L) ≤ 3 (equal to 3 iff L ≥ 3). Taking the d-fold Cartesian product yields |N [x]| =
min(3, L)d ≤ 3d . Removing x ∈ N [x] gives |{y : y ∼ x}| = |N [x]| − 1 ≤ 3d − 1.
Note that Lemma 2.2 is proved abstractly in Lean 4 (cube_closed_nbr_card_le and
cube_strict_nbr_card_le), and all subsequent geometric theorems are formalized over an
arbitrary finite simple graph G = (V, E) of maximum degree at most ∆, of which Qd,L with
∆ = 3d − 1 is a direct instance.
Definition 2.3 (Separated hole family, polymers, and discrete modified metric). Let G = (V, E)
be a finite simple graph of maximum degree ∆.
1. A separated hole family H is a finite collection of subsets H ⊆ V such that: (i) every
H ∈ H is nonempty; (ii) distinct H1 , H2 ∈ H are disjoint (H1 ∩ H2 = ∅); and (iii) distinct
H1 , H2 ∈ H are edge-separated (no u ∈ H1 is adjacent to any v ∈ H2 ).
2. A subset X ⊆ V respects H if every H ∈ H satisfies either H ⊆ X or H ∩ X = ∅ (cf. [5,
S
eq. (149)]). Its skeleton is sk(X) := X \ H∈H H.
3. A polymer is a subset X ⊆ V that is connected, respects H, and has nonempty skeleton
sk(X) ̸= ∅. Let Ω = Ω(G, H) denote the finite set of polymers. Two polymers X, X ′ ∈ Ω
are incompatible, written X ̸∼ X ′ , iff sk(X) ∩ sk(X ′ ) ̸= ∅.
3


4. A Steiner connector of X ∈ Ω is a connected subset S ⊆ V with sk(X) ⊆ S ⊆ X. Since
X itself is connected, the family of Steiner connectors of X is nonempty, and the discrete
modified (Steiner) metric is
ρ(X) := min |S| − 1 : sk(X) ⊆ S ⊆ X, S connected ∈ N.


In particular, | sk(X)| ≤ |S| = ρ(X) + 1 for every minimal Steiner connector S of X.
5. For a decay rate κ ≥ 0, the hole exponential weight is Wκ (X) := e−κ(ρ(X)+1) .
We now prove the exact structural decomposition of the polymer fiber over a fixed Steiner
d
connector S, strictly sharpening v1’s 2(3 +1)|S| bound.
Theorem 2.4 (Forced-hole reconstruction and exterior boundary contact). Let H be a separated
hole family on G, let X ∈ Ω(G, H), and let S be any Steiner connector of X (sk(X) ⊆ S ⊆ X,
S connected). Then:
(i) sk(X) = S \

S

H∈H H, and every hole H ∈ H with H ∩ S ̸= ∅ satisfies H ⊆ X.

(ii) Every hole H ∈ H with H ⊆ X and H ∩ S = ∅ intersects the exterior boundary ∂ext S =
N [S] \ S.
(iii) Writing F(X, S) := {H ∈ H : H ⊆ X and H ∩ S = ∅} for the set of free holes of X relative
to S, we have


[
[
[
X= S\
H ∪
H∪
H.
H∈H

H∈H
H∩S̸=∅

H∈F (X,S)

Hence X is uniquely determined by S and F(X, S).
Proof. (i) If x ∈ sk(X), then x ∈ S (as sk(X) ⊆ S) and x ∈
/ H. Conversely, if x ∈ S \ H,
S
then x ∈ X (as S ⊆ X) and x ∈
/ H, so x ∈ sk(X). If H ∈ H meets S, then H ∩X ⊇ H ∩S ̸= ∅,
so H ⊆ X because X respects H.
(ii) Let H ∈ H satisfy H ⊆ X and H ∩ S = ∅. Since H ̸= ∅ and sk(X) ̸= ∅, choose u0 ∈ H
and v0 ∈ sk(X) ⊆ S. Since X is connected, there exists a walk u0 = w0 , w1 , . . . , wk = v0 in X.
Let j := max{i ∈ {0, . . . , k} : wi ∈ H}. Because wk = v0 ∈ S and H ∩ S = ∅, we have j < k, so
wj ∈ H, wj+1 ∈ X \ H, and wj ∼ wj+1 . By edge-separation of H, wj+1 cannot belong to any
S
other hole H ′ ∈ H \ {H}. Thus wj+1 ∈ X \ H = sk(X) ⊆ S, while wj ∈ H satisfies wj ∈
/ S.
Therefore wj ∈ H ∩ ∂ext S.
(iii) Every x ∈ X lies either in sk(X) or in a unique hole H ∈ H with H ⊆ X; the latter splits
disjointly into H ∩ S ̸= ∅ (forced by (i)) and H ∈ F(X, S). Uniqueness follows immediately.
S

S

Theorem 2.5 (Sharp forced-hole fiber bound). For any connected subset S ⊆ V of a finite
graph G of maximum degree ∆ and any separated hole family H, let Hext (S) := {H ∈ H :
H ∩ S = ∅ and H ∩ ∂ext S ̸= ∅}. Then:
|Hext (S)| ≤ |∂ext S| ≤ ∆|S|,

and

{X ∈ Ω(G, H) : sk(X) ⊆ S ⊆ X} ≤ 2|∂ext S| ≤ 2∆|S| .
d

In particular, on Qd,L with ∆ = 3d − 1, the fiber over S has cardinality at most 2(3 −1)|S| .
Proof. Each y ∈ ∂ext S has at least one neighbor x ∈ S, and each x ∈ S has at most ∆ neighbors
in G, so |∂ext S| ≤ ∆|S|. Choosing one witness yH ∈ H ∩ ∂ext S for each H ∈ Hext (S) yields
an injection Hext (S) ,→ ∂ext S by pairwise disjointness of H, whence |Hext (S)| ≤ |∂ext S|. By
Theorem 2.4(ii)–(iii), the map X 7→ F(X, S) ⊆ Hext (S) is injective on the fiber over S, giving
fiber cardinality at most 2|Hext (S)| ≤ 2|∂ext S| ≤ 2∆|S| .
Next we bound the number of rooted connected subsets S ⊆ V of size m containing a
fixed root r ∈ V using the exact same unlabelled plane trees that govern the Ursell tree-graph
majorants.
4


Theorem 2.6 (Catalan–DFS connected-subset bound). Let G = (V, E) have maximum degree
∆ and fix r ∈ V . For every m ≥ 1, the number of connected subsets S ⊆ V with r ∈ S and
|S| = m satisfies
#{S ⊆ V : S connected, r ∈ S, |S| = m} ≤ Cm−1 ∆m−1 ≤ (4∆)m−1 ,
1 2k
where Ck = k+1
k is the k-th Catalan number.


Proof. Fix a total ordering on V (so each vertex u has an ordered neighbor list of length
≤ ∆). Given any connected S with r ∈ S and |S| = m, run a deterministic depth-first search
(DFS) starting from r inside S, always advancing to the least unvisited neighbor in S. The
DFS produces a rooted spanning tree TS of S rooted at r, ordered by the DFS discovery
order of children at each vertex. Forgetting vertex labels gives an unlabelled rooted plane tree
t ∈ PlaneTrees(m − 1) on m nodes (Cm−1 choices by Proposition 3.1 below). Recording, for
each of the m − 1 tree edges (u → v) in preorder, the index of v in the neighbor list of u gives
a transcript c ∈ {0, . . . , ∆ − 1}m−1 (∆m−1 choices). Replaying (t, c) from r reconstructs the
exact vertex set S. Hence the replay map is surjective onto rooted connected subsets of size m,
yielding the bound Cm−1 ∆m−1 ≤ 4m−1 ∆m−1 .
Corollary 2.7 (Sharp one-pin polymer sum). On Qd,L with ∆ = 3d − 1, separated hole family
H, and decay rate κ1 > 0, define the sharpened smallness gate Gsharp (d, κ1 ) := 4∆2∆ e−κ1 . If
Gsharp (d, κ1 ) < 1, then for every cube r ∈ Qd,L ,
|Qd,L |

X
X∈Ω
r∈sk(X)

−κ1 (ρ(X)+1)

e

≤

X

Cm−1 ∆m−1 2∆m e−κ1 m ≤

m=1

2∆ e−κ1
=: Σsharp
(d, κ1 ). (3)
1
1 − Gsharp (d, κ1 )

Proof. Partition the sum by m := ρ(X) + 1 ≥ 1. Each polymer X with r ∈ sk(X) and
ρ(X) + 1 = m admits a connected minimal Steiner connector S with r ∈ sk(X) ⊆ S ⊆ X and
|S| = m. By Theorem 2.6 there are at most Cm−1 ∆m−1 such connectors S, and by Theorem 2.5
each connector S carries at most 2∆m polymers X. Bounding Cm−1 ≤ 4m−1 (Theorem 3.2)
P
m−1 ≤ a/(1 − G) for a = 2∆ e−κ1 and
and summing the finite geometric series via N
m=1 aG
G = Gsharp (d, κ1 ) < 1 yields (3).

3

Exact Catalan Child-Factorial Identity and Boundary Telescoping

Define the Catalan numbers recursively by Segner’s convolution: C0 := 1 and Cn+1 :=
Pn
i=0 Ci Cn−i .
Proposition 3.1 (Plane trees, binary trees, and Dyck words). For every n ∈ N:
(i) The left-child/right-sibling map Φ(node([])) = leaf, Φ(node(c :: cs)) =
branch(Φ(c), Φ(node(cs))) is a bijection between unlabelled rooted plane trees on n + 1
nodes and full binary trees on n internal nodes, both of cardinality Cn .
(ii) The parenthesis map Ψ(leaf) = ϵ, Ψ(branch(l, r)) = 1 Ψ(l) 0 Ψ(r) is a bijection between full
binary trees on n internal nodes and Dyck words of length 2n (binary words with n ones, n
zeros, and all prefix sums #1 − #0 ≥ 0).
Proof. Both bijections are proved by direct structural induction; the recursive decomposition of binary trees of size n + 1 into left subtree of size i and right subtree of size n − i
matches Segner’s recurrence for Cn+1 . Both bijections and their mutual inverses are formalized
directly in Lean 4 (planeToBin_binToPlane, binToPlane_planeToBin, planeTrees_length,
binToDyck_injective, dyck_surjective).
5


Theorem 3.2 (Central binomial identity, recurrence, and 4n bound). For every n ∈ N:
2n
,
n
!

(n + 1) Cn =

(n + 2) Cn+1 = (4n + 2) Cn ,

(n + 1) Cn ≤ 4n ,

C n ≤ 4n .

hold directly. For n ≥ 1, let W2n,n be the set of binary words of
Proof. For n = 0 all claims

length 2n with n ones ( 2n
words).
Words in W2n,n split disjointly into Dyck words (Cn words
n
by Proposition 3.1) and non-Dyck words. Every non-Dyck word w ∈ W2n,n has a unique first
index j where #0 > #1 (attaining balance −1 on a 0). Flipping all bits strictly after index j
defines André’s reflection map R: the suffix after j had s1 ones and s0 = s1 − 1 zeros, so flipping
changes the total number of ones from n to n − 1. Conversely, every word in W2n,n−1 has final
balance −2 < 0, hence hits balance −1 for a unique first time, and R is an
involution
mapping
2n 
2n
non-Dyck words in W2n,n bijectively onto W2n,n−1 . Therefore Cn + n−1 = n . Using Pascal

2n 
absorption (n + 1) n−1
= n 2n
n gives
2n
2n
(n + 1)Cn = (n + 1)
− (n + 1)
n
n−1
!

!

2n
2n
= (n + 1)
−n
n
n
!

2n
.
n

!

!

=

2n
Applying Pascal’s identity twice yields (n + 1) 2n+2
n+1 = (4n + 2) n , whence (n + 2)Cn+1 =


P
2n
2n
2n = 4n gives (n + 1)C ≤ 4n and C ≤ 4n .
(4n + 2)Cn . Finally, 2n
n
n
k=0 k = 2
n ≤


Theorem 3.3 (Exact rooted child-factorial Catalan identity). Let T (Kn+1 ) denote the set of
spanning trees of the complete graph on {0, 1, . . . , n}, each rooted at 0, and let cT (v) be the
number of children of vertex v in T . For every n ∈ N,
X

n
Y

cT (v) ! = n! Cn ,


equivalently

T ∈T (Kn+1 ) v=0

X
n+1
(n + 1)! T ∈T (K

n
Y

cT (v) ! = Cn ≤ 4n .


n+1 ) v=0

(4)

Proof. Identify each rooted spanning tree T ∈ T (Kn+1 ) with its parent map p : {0, . . . , n} →
{0, . . . , n} satisfying p(0) = 0 and pn (v) = 0 for all v. A child ordering σ on p assigns to each
vertex v a linear ordering (permutation) of its child set {w ̸= 0 : p(w) = v}; there are exactly
Qn
v=0 cp (v)! child orderings for each p, so the left-hand side of (4) counts pairs (p, σ).
Given (p, σ), recursively build the labelled rooted plane tree t(p, σ) starting at 0 using the
ordered child lists σ(v) (guaranteed finite since pn ≡ 0). Its unlabelled shape s = shape(t)
belongs to PlaneTrees(n) (Cn shapes), and reading the non-root labels of t in preorder produces
a permutation π of {1, . . . , n} (n! permutations). Conversely, given (s, π) ∈ PlaneTrees(n) × Sn ,
labelling s in preorder with (0, π1 , . . . , πn ) uniquely determines a labelled rooted plane tree t,
from which reading parent pointers recovers p ∈ T (Kn+1 ) and reading direct child lists recovers
σ. Because plane trees are rigid (every node has a unique preorder position), these two maps
P
Q
are mutual inverses. Therefore p∈T (Kn+1 ) v cp (v)! = |PlaneTrees(n)| · |Sn | = Cn · n!.
Theorem 3.4 (Exact critical-boundary telescoping identity). For every N ∈ N,
N
X
Ck
k=0

4k

=2−

(2N + 1) CN
< 2.
4N

Consequently, for every N ∈ N and every r ∈ [0, 1],

(5)

k
k=0 Ck (r/4) ≤ 2.

PN

k
Proof. Set bk := 2(k+1)C
. By Theorem 3.2, (k + 2)Ck+1 = (4k + 2)Ck , so
4k

bk − bk+1 =

8(k + 1)Ck − 2(k + 2)Ck+1
(8k + 8 − 8k − 4)Ck
Ck
=
= k.
4k+1
4k+1
4

Summing from k = 0 to N telescopes to b0 − bN +1 = 2 −

2(N +2)CN +1
4N +1

+2)CN
= 2 − 2(4N
=
4N +1

N
2 − (2N +1)C
. Since (2N + 1)CN > 0, the sum is strictly below 2, and monotonicity on r ∈ [0, 1]
N
P4N
P
k
gives k=0 Ck (r/4)k ≤ N
k=0 Ck /4 < 2.

6


4

Penrose Inequality, Two-Rate Leaf Peeling, and Sharp Target
Preservation

4.1

Self-Contained Penrose Tree-Graph Inequality

For a tuple X = (X0 , . . . , Xn ) ∈ Ωn+1 , let G(X) be the incompatibility graph on {0, . . . , n}
with edge {i, j} iff sk(Xi ) ∩ sk(Xj ) ̸= ∅, let τ (X) be the number of spanning trees of G(X), and
let
X
φT (X) :=
(−1)|E(H)|
H⊆G(X)
H conn. spanning

be the signed Ursell (Mayer) coefficient of X (with φT (X) = 1 for n = 0, and φT (X) = 0 if
G(X) is disconnected).
Theorem 4.1 (Penrose tree-graph inequality [12]). For every tuple X ∈ Ωn+1 , |φT (X)| ≤ τ (X).
Proof. If G(X) is disconnected, both sides vanish. Otherwise, for each connected spanning
subgraph H ⊆ G(X), construct its canonical breadth-first search (BFS) spanning tree T = P (H)
rooted at vertex 0: let dH (v) be the graph distance from 0 to v in H, and for each v ̸= 0, connect
v to the smallest-labelled neighbor u of v in H having dH (u) = dH (v) − 1. Then T = P (H) is
a spanning tree of H with the same BFS distances dT (v) = dH (v).
For any spanning tree T ⊆ G(X), define the enlarged edge set EPen (T ) ⊆ E(G(X)) consisting
of E(T ) together with all edges {u, v} ∈ E(G(X)) \ E(T ) such that either: (a) dT (u) = dT (v),
or (b) dT (v) = dT (u) + 1 and u > pT (v) (where pT (v) is the parent of v in T ). Observe that
P (H) = T if and only if E(T ) ⊆ E(H) ⊆ EPen (T ): indeed, adding any edge of EPen (T ) \ E(T )
changes neither distances from 0 nor any vertex’s minimum-index parent at distance dT (v) − 1,
whereas adding any edge outside EPen (T ) either strictly shortens a distance or creates a
smaller-index parent. Partitioning connected spanning subgraphs by P (H) = T yields
φT (X) =

(−1)|E(T )|

X
T ⊆G(X) span. tree

because

4.2

(−1)|F | = (−1)n

X

F ⊆EPen (T )\E(T )

X

1,

T ⊆G(X) span. tree
EPen (T )=E(T )

|F | = 1
T
A=∅ . Taking absolute values gives |φ (X)| ≤ τ (X).
F ⊆A (−1)

P

Marked-Root Majorants, Two-Rate Splitting, and Optimal Rate Allocation

For any nonnegative polymer weight w : Ω → R≥0 , root cube r ∈ V , and target subset Y ⊆ V ,
define the marked-root and fixed-target tree-graph majorants:
#
Sw,r
(n) :=

#
Tw,Y
(n) :=

1
(n + 1)!
1
(n + 1)!

X

τ (X)

n
Y

X∈Ωn+1
r∈sk(X0 )

j=0

X

τ (X)

n+1
SX∈Ω
n

w(Xj ),

n
Y

(6)
w(Xj ).

j=0

X =Y
j=0 j

# (n) and T # (n) dominate the corresponding signed Ursell sums with
By Theorem 4.1, Sw,r
w,Y
|φT (X)| in place of τ (X).

Lemma 4.2 (Leaf-peeling bound for a fixed rooted tree). Suppose w : Ω → R≥0 satisfies the
one-pin moment bound with constants B, K ≥ 0:
∀y ∈ V, ∀c ∈ N,

| sk(X)|c w(X) ≤ c! B K c .

X
X∈Ω
y∈sk(X)

7

(7)


Then for every n ∈ N, every r ∈ V , and every rooted spanning tree T ∈ T (Kn+1 ),




X

Y


X∈Ωn+1

1sk(Xu )∩sk(Xv )̸=∅ 

n
Y

w(Xj ) ≤ B n+1 K n

cT (v) !.


(8)

v=0

j=0

{u,v}∈E(T )

n
Y

r∈sk(X0 )

Proof. Because 1sk(Xu )∩sk(Xv )̸=∅ ≤ y∈sk(Xu ) 1y∈sk(Xv ) whenever v is a child of u in T , the
left-hand side of (8) is bounded by the recursive subtree sum Z(T, r), defined inductively on
any rooted tree T with root u and child subtrees T1 , . . . , Tc (c = cT (u)) by
P

Z(T, y) :=

w(Xu )

X
Xu ∈Ω
y∈sk(Xu )

c
Y

X

Z(Ti , z).

i=1 z∈sk(Xu )

We prove by induction on |T | that Z(T, y) ≤ B |T | K |T |−1 v∈T cT (v)! for all y ∈ V . For
P
|T | = 1 (c = 0), (7) at c = 0 gives Z(T, y) =
B. For |T | > 1,
y∈sk(Xu ) w(Xu ) ≤
P
applying the induction hypothesis to each child subtree Ti yields
z∈sk(Xu ) Z(Ti , z) ≤
Q
|T
|
|T
|−1
c
i
i
| sk(X
v∈Ti cT (v)!. Multiplying over i = 1, . . . , c extracts | sk(Xu )| times
P u )| B
P K Q
B |Ti | K |Ti |−c v̸=u cT (v)!. Summing over Xu pinned at y and applying (7) at exponent c
P
P
multiplies by c! B K c . Since 1 + ci=1 |Ti | = |T | and c + ( ci=1 |Ti | − c) = |T | − 1, the induction
closes. Applying the bound at T ∈ T (Kn+1 ) (|T | = n + 1) and y = r yields (8).
Q

Theorem 4.3 (Two-rate Catalan and geometric marked-root majorants). Let H be a separated
hole family on Qd,L , let κ1 , κ2 > 0 with Gsharp (d, κ1 ) < 1, and let w : Ω → R≥0 satisfy
w(X) ≤ Wκ1 +κ2 (X) = e−(κ1 +κ2 )(ρ(X)+1) pointwise. Set B := Σsharp
(d, κ1 ) as in (3) and
1
K := κ−1
.
Then
(7)
holds,
and
for
every
r
∈
Q
and
every
n
∈
N:
d,L
2
#
(n + 1) Sw,r
(n) ≤ Cn B n+1 K n ≤ B (4BK)n .

(9)

−1
In particular, at symmetric splitting κ1 = κ2 = κ0 , setting M := max(1, κ−1
0 , (1 − Gv1 ) )
n
#
2n+1
2
recovers v1’s bounds (n + 1)Sw,r (n) ≤ Cn M
≤ M (4M ) as strictly weaker corollaries
whenever Gv1 (d, κ0 ) < 1.

Proof. For every x ≥ 0 and c ∈ N, xc ≤ c!

k
x
k=0 x /k! ≤ c! e , so taking x = κ2 (ρ(X) + 1) gives

Pc

−κ1 (ρ(X)+1)
| sk(X)|c w(X) ≤ (ρ(X) + 1)c e−κ2 (ρ(X)+1) e−κ1 (ρ(X)+1) ≤ c! κ−c
.
2 e

Summing over X ∈ Ω with y ∈ sk(X) and applying Corollary 2.7 verifies (7) with B =
P
Q
Σsharp
(d, κ1 ) and K = κ−1
T ∈T (Kn+1 ) {u,v}∈E(T ) 1Xu ̸∼Xv , swapping sums,
1
2 . Writing τ (X) =
applying Lemma 4.2, and substituting Theorem 3.3 yields
#
(n + 1) Sw,r
(n) ≤

X
n+1
(n + 1)! T ∈T (K

B n+1 K n

n
Y

cT (v)! = Cn B n+1 K n ≤ B (4BK)n .

v=0

n+1 )

Finally, since Gsharp < Gv1 , 2∆ e−κ0 < 1 when Gv1 < 1, and B ≤ (1 − Gv1 )−1 ≤ M , K = κ−1
0 ≤
M , the v1 bounds follow by monotonicity.
Proposition 4.4 (Asymptotically optimal two-rate splitting). Fix a total decay budget κtot =
κ1 + κ2 with κtot > κ∗sharp (d) + 1. The leaf ratio Λ(κ1 , κ2 ) := 4 Σsharp
(d, κ1 )/κ2 satisfies
1
Λ(κ1 , κtot − κ1 ) =

4 · 2∆ e−κtot
eκ2
·
.
1 − Gsharp (d, κ1 ) κ2

In the regime Gsharp (d, κtot − 1) ≪ 1, minimizing eκ2 /κ2 over κ2 > 0 selects κ2 = 1 (giving
eκ2 /κ2 = e, K = 1, and κ1 = κtot − 1).
Proof. Immediate from dκd 2 (eκ2 /κ2 ) = eκ2 (κ2 − 1)/κ22 = 0 ⇐⇒ κ2 = 1, with positive second
derivative eκ2 ((κ2 − 1)2 + 1)/κ32 > 0.
8


4.3

Sharp Spanning-Tree Steiner Superadditivity and Target Preservation

Theorem 4.5 (Sharp spanning-tree Steiner superadditivity). Let X = (X0 , . . . , Xn ) ∈
Ω(G, H)n+1 be a polymer tuple whose incompatibility graph G(X) admits a spanning tree
S
S
T ∈ T (Kn+1 ), and set Y := nj=0 Xj . Then Y ∈ Ω(G, H) is a polymer, sk(Y ) = nj=0 sk(Xj ),
and
n
n
ρ(Y ) + 1 + n ≤

X

ρ(Xj ) + 1 ,


equivalently

ρ(Y ) ≤

j=0

X

ρ(Xj ).

(10)

j=0

Proof. For each j ∈ {0, . . . , n}, pick a minimal Steiner connector Sj of Xj , so sk(Xj ) ⊆ Sj ⊆ Xj ,
Sj is connected, and |Sj | = ρ(Xj ) + 1. We prove by induction on |T | along the rooted tree T that
S
S
for every subtree T ′ ⊆ T with vertex set V ′ , the unions UV ′ := j∈V ′ Sj and XV ′ := j∈V ′ Xj
are connected and satisfy
X
|UV ′ | + |V ′ | ≤
|Sj | + 1.
j∈V ′

For |V ′ | = 1 (V ′ = {v}), this reduces to |Sv | + 1 ≤ |Sv | + 1. For |V ′ | > 1, peel a child subtree
Tw (vertex set Vw ) from its parent v ∈ Vrem := V ′ \ Vw . Since {w, v} ∈ E(T ), there exists
x0 ∈ sk(Xw ) ∩ sk(Xv ) ⊆ Sw ∩ Sv ⊆ UVw ∩ UVrem . Because two intersecting connected sets have
a connected union and satisfy |A ∪ B| + 1 ≤ |A| + |B|, the induction hypothesis gives
|UV ′ |+|V ′ | = |UVw ∪UVrem |+|Vw |+|Vrem | ≤ (|UVw |+|Vw |)+(|UVrem |+|Vrem |)−1 ≤

X

|Sj |+1.

j∈V ′

Applying this to V ′ = {0, . . . , n} (|V ′ | = n + 1) shows that Y = XV ′ is connected (and respects
S
H since each Xj respects H, with sk(Y ) = j sk(Xj ) ̸= ∅) and that U = UV ′ is a Steiner
P
connector of Y with |U | + n ≤ nj=0 |Sj |. Since ρ(Y ) + 1 ≤ |U | and |Sj | = ρ(Xj ) + 1, (10)
follows.
Theorem 4.6 (Exponentially sharpened target-preserving Catalan bound). Under the hypotheses of Theorem 4.3, let β ≥ 0 and suppose w, u : Ω → R≥0 satisfy u ≤ Wκ1 +κ2 and
w(X) ≤ Wβ (X) u(X) pointwise. Let Y ⊆ Qd,L be any finite cube set with sk(Y ) ̸= ∅. Then for
every n ∈ N,
#
Tw,Y
(n) ≤ e−βn Wβ (Y ) Cn B n+1 K n ,
(11)
−βn ≤ 1, C ≤ 4n , and B, K ≤ M recovers
where B = Σsharp
(d, κ1 ) and K = κ−1
n
1
2 . Dropping e
#
2
n
v1’s bound Tw,Y (n) ≤ M Wβ (Y ) (4M ) .
#
Proof. Pick any r ∈ sk(Y ). Every tuple X ∈ Ωn+1 contributing nontrivially to Tw,Y
(n) satisfies
Sn
Pn
=
Y
and
τ
(X)
>
0,
so
G(X)
has
a
spanning
tree.
By
Theorem
4.5,
(ρ(X
X
j ) + 1) ≥
j=0 j
j=0
ρ(Y ) + 1 + n, whence
n
Y

w(Xj ) ≤ e

−β

Pn
j=0

n
(ρ(Xj )+1) Y

j=0

u(Xj ) ≤ e−βn Wβ (Y )

j=0

n
Y

u(Xj ).

j=0

Furthermore, since r ∈ sk(Y ) = nj=0 sk(Xj ), at least one coordinate k ∈ {0, . . . , n} satisfies
Q
r ∈ sk(Xk ). By permutation invariance of τ (X) nj=0 u(Xj ) under swapping coordinate k with
0,
S

#
Tw,Y
(n) ≤ e−βn Wβ (Y ) ·

n
X
1
(n + 1)! k=0

X

τ (X)

X∈Ωn+1
r∈sk(Xk )

n
Y
j=0

# (n) yields (11).
Applying Theorem 4.3 to (n + 1) Su,r

9

#
u(Xj ) = e−βn Wβ (Y ) · (n + 1) Su,r
(n).


4.4

Critical-Boundary Activity-Series Convergence

Theorem 4.7 (Pole-free convergence up to and including the critical boundary). Under
Theorem 4.3, set ε∗ := (4BK)−1 = κ2 /(4Σsharp
(d, κ1 )). For every activity parameter ε ∈ C
1
with |ε| ≤ ε∗ (including the critical circle |ε| = ε∗ ), the marked-root activity series converges
absolutely with uniform pole-free ceiling and explicit truncation remainder:
∞
X

#
|ε|n (n + 1)Sw,r
(n) ≤ 2B,

n=0
∞
X

#
|ε|n (n + 1)Sw,r
(n) ≤

n=N +1

Similarly, under Theorem 4.6,

2B
(2N + 1)CN
B∼√
.
4N
πN

n #
β ∗
n=0 |ε| Tw,Y (n) ≤ 2B Wβ (Y ) for all |ε| ≤ e ε .

P∞

# (n) ≤ B C (r/4)n ≤
Proof. Set r := |ε|/ε∗ = 4BK|ε| ∈ [0, 1]. By Theorem 4.3, |ε|n (n + 1)Sw,r
n
(2N +1)CN
n
B Cn /4n . By Theorem 3.4, every partial sum N
is bounded above
n=0 Cn /4 = 2 −
4N
N
3
−1/2
N
by 2, and since CN /4 ∼ (πN )
by Stirling’s formula, (2N + 1)CN /4 → 0 as N → ∞,
P∞
P∞
N
n
giving n=0 Cn /4 = 2 and exact tail n=N +1 Cn /4n = (2N +1)C
. The target-preserving claim
4N
−β
follows identically with r = 4BKe |ε| ≤ 1.

P

5

Exact Zero-Float Constant Tables, Optimal Splitting, and
Regime Expansion

Every numerical entry in Tables 1–3 is certified in exact zero-float rational arithmetic by
src/exact_verify.py (using Python fractions.Fraction and sympy.Rational via rigorous
κK+1 K+2
Taylor enclosures LK (κ) < eκ < LK (κ) + (K+1)!
K+2−κ , with AST audit confirming zero float
literals or floating-point imports).
The exact rational gate-constant reduction factors are Cv1 (2)/Csharp (2) = 82,944/8,192 =
81/8 = 10.125 and Cv1 (3)/Csharp (3) = 195,689,447,424/6,979,321,856 = 729/26 ≈ 28.038462.
Rational bisection to width < 10−12 certifies the four critical crossovers:
κ∗v1 (2) = 11.3259209603 ± 10−10 ,

κ∗sharp (2) = 9.0109133473 ± 10−10 ,

κ∗v1 (3) = 25.9997947877 ± 10−10 ,

κ∗sharp (3) = 22.6662175937 ± 10−10 .

In
addition,
Lean
4
kernel
theorems
taylor_e_enclosure_cert,
gate_regime_expansion_d2_k10,
gate_regime_expansion_d3_k23,
and
gate_d2_k16_ratio_gain_cert
independently
certify
with
zero axioms
that
Gsharp (2, 10) < 2/5 < 1 < 3 < Gv1 (2, 10), Gsharp (3, 23) < 3/4 < 1 < 19 < Gv1 (3, 23),
and Λsharp (2, 16) < 10−5 < Λv1 (2, 16)/400,000.
Table 2 illustrates Proposition 4.4 at the registered reference points (2, 16) (κtot = 32) and
(3, 33) (κtot = 66): shifting decay from κ2 to κ1 down to κ2 = 1 yields a further certified
2.045 × 105 × gain in d = 2 and 2.393 × 1012 × gain in d = 3 over symmetric splitting.
Table 3 and Figure 2 quantify both the order-n Catalan coefficient reduction 4n /Cn ∼
√ 3/2
πn
and the critical-boundary partial sums (5), contrasting the pole-free Catalan ceiling 2
against the diverging geometric bound (1 − r)−1 .

6

Machine-Checked Non-Vacuity, Sharpness Witness, and
Brute-Force Verification

To rule out vacuous hypotheses and verify sharpness of our improved Steiner superadditivity
inequality (10), Section 6 of lean/RootedTreeMajorants.lean constructs the concrete torus
10


Table 1: Zero-float rational upper bounds on v1 vs. sharp DFS+fiber gates and symmetric-split
sharp
2 vs. Λ
(κ1 = κ2 = κ0 ) leaf ratios Λv1 = 4Mv1
/κ0 . All values are certified rigorous
sharp = 4Σ1
bounds from data/verification_certificates.json.
Ghi
sharp

Λhi
v1

Λhi
sharp

(ε∗sharp )lo

Gain Λv1 /Λsharp

1.0110 (fail)
0.6132 (pass)
0.3719 (pass)
0.1368 (pass)
0.0830 (pass)
0.0503 (pass)
0.00092 (pass)
3.09 × 10−7

—
—
—
—
156.7011
16.6343
4.0757
4.0000

—
2.086 × 10−2
7.402 × 10−3
1.801 × 10−3
9.836 × 10−4
5.521 × 10−4
7.209 × 10−6
1.611 × 10−9

—
47.94
135.10
555.18
1,016.62
1,811.28
1.387 × 105
6.208 × 108

—
new regime
new regime
new regime
> 1.59 × 105 ×
> 3.01 × 104 ×
> 5.65 × 105 ×
> 2.48 × 109 ×

54.5869 (fail)
1.9469 (fail)
20.0814 (fail)
0.7162 (pass)
2.7177 (fail)
0.0969 (pass)
0.9998 (pass)
0.0357 (pass)
0.1353 (pass)
0.00483 (pass)
0.00091 (pass) 0.000033 (pass)

—
—
—
9.500 × 107
5.3498
4.0073

—
4.220 × 10−3
1.651 × 10−4
5.470 × 10−5
6.661 × 10−6
3.790 × 10−8

—
236.95
6,055.98
18,281.89
1.501 × 105
2.639 × 107

—
new regime
new regime
> 1.73 × 1012 ×
> 8.03 × 105 ×
> 1.05 × 108 ×

Ghi
v1

d

κ0

2
2
2
2
2
2
2
2

9
10.2361 (fail)
19/2
6.2085 (fail)
10
3.7657 (fail)
11
1.3853 (fail)
23/2 0.8402 (pass)
12
0.5096 (pass)
16
0.00933 (pass)
24
3.13 × 10−6

3
3
3
3
3
3

22
23
25
26
28
33

*
*
Dimension d = 2 (κsharp
= 9.01 vs κv1
= 11.33)

103

v1 gate Gv1(d, κ0)
Sharp DFS+fiber gate Gsharp(d, κ0)
Admissibility threshold G = 1
Newly admissible regime

101
100
10−1

Lean witness κ0 = 10
(Gsharp = 0.37 < 1)

10−2
10−3
10−4
10−5

v1 gate Gv1(d, κ0)
Sharp DFS+fiber gate Gsharp(d, κ0)
Admissibility threshold G = 1
Newly admissible regime

102

Smallness gate G(d, κ0)

Smallness gate G(d, κ0)

102

*
*
Dimension d = 3 (κsharp
= 22.67 vs κv1
= 26.00)

103

101
100
10−1

Lean witness κ0 = 23
(Gsharp = 0.72 < 1)

10−2
10−3
10−4

8

10

12

Decay rate κ0

14

10−5

16

22

24

26

28

Decay rate κ0

30

32

34

Figure 1: Comparison of v1 smallness gate Gv1 (d, κ0 ) versus the sharpened Catalan–DFS
+ forced-hole gate Gsharp (d, κ0 ) for d = 2 and d = 3. Shaded intervals indicate the newly
admissible decay-rate regimes; circled markers denote the zero-axiom Lean 4 witnesses at (2, 10)
and (3, 23).

Table 2: Exact zero-float two-rate splitting (κ1 , κ2 ) with κ1 + κ2 = 2κ0 , certifying Proposition 4.4’s κ2 = 1 optimum.
d = 2, 2κ0 = 32
(κ1 , κ2 )
(16, 16)
(24, 8)
(30, 2)
(31, 1)

d = 3, 2κ0 = 66
∗ lo

hi

Λ

(κ1 , κ2 )

(ε )
−6

7.209 × 10
4.832 × 10−9
4.791 × 10−11
3.525 × 10−11

5

1.387 × 10
2.069 × 108
2.087 × 1010
2.837 × 1010

(33, 33)
(50, 16)
(64, 2)
(65, 1)

11

(ε∗ )lo

Gain vs. sym.
7

2.639 × 10
3.090 × 1014
4.646 × 1019
6.314 × 1019

1.00×
> 1.17 × 107 ×
> 1.76 × 1012 ×
> 2.39 × 1012 ×


Table 3: Exact Catalan reduction factor 4n /Cn and critical-boundary telescoping partial sums
PN
k
N
k=0 Ck /4 = 2 − (2N + 1)CN /4 .
n

Cn

4n /Cn

N

PN

1
2
5
10
20
30

1
2
42
16,796
6,564,120,420
3.81499 × 1015

4.0000
8.0000
24.3810
62.4301
167.5033
302.2085

1
2
5
10
20
40

1.2500000000
1.3750000000
1.5488281250
1.6636238098
1.7552286575
1.8243132151

k=0

(a) Order-n Catalan sharpening over 4n
Exact gain 4 /Cn
Asymptote √ π n
Lean linear lower bound n + 1

300
250

*

Geometric bound
(pole at r = 1)
Catalan bound − r√ − r ≤ 2
Uniform boundary ceiling = 2 (Thm. 26)
−1
(1 − r)

14

Normalized series sum /B

Coefficient reduction factor 4n/Cn

3/2

200
150
100
50

0.7500000000
0.6250000000
0.4511718750
0.3363761902
0.2447713425
0.1756867849

(b) Activity-series majorant as r = ε/ε ↑ 1

16

n

N
Exact tail (2N +1)C
4N

Ck /4k

1

1
/2

12
10
8

Critical boundary r = 1:

6

n=0

∞

∑ C /4 = 2 < ∞
n

n

4
2

0
0

5

10

15

Order n

20

25

30

0.0

0.2

0.4

0.6

Normalized activity r = 4BKε

0.8

1.0

√
Figure 2: (a) Exact order-n Catalan sharpening factor 4n /Cn alongside its π n3/2 asymptote
and Lean-certified linear floor n + 1. (b) Activity-series majorant normalized by B as r =
4BKε ↑ 1: the geometric bound (1 − r)−1 blows up, while the Catalan series converges uniformly
to 2 at the critical boundary r = 1 (Theorem 3.4).

12


Q2,8 = (Z/8Z)2 (torus8Graph on Fin 64, degree bound ∆ = 8) with the separated hole family
Hw = {{(0, 0)}, {(4, 4)}} (witnessHoleFamily, kernel-verified nonempty, pairwise disjoint, and
edge-separated) and the concrete hole-respecting polymers
X0 = {(0, 0), (1, 0), (2, 0)},

X1 = {(2, 0), (3, 0), (4, 0)},

Y = X0 ∪ X1 = {(0, 0), (1, 0), (2, 0), (3, 0), (4, 0)}.
Theorem witness_polymers_and_steiner_sharpness formally certifies in Lean 4 that
X0 , X1 ∈ Ω(Q2,8 , Hw ), their skeletons intersect at (2, 0), and their exact discrete modified
metrics are ρ(X0 ) = 1, ρ(X1 ) = 2, and ρ(Y ) = 3, attaining exact equality in (10):
ρ(Y ) + 1 + 1 = 5 = (ρ(X0 ) + 1) + (ρ(X1 ) + 1).
Complementing the Lean kernel proofs, Suites 1, 4, and 5 of src/exact_verify.py perform
exhaustive zero-float checks:
• Spanning-tree enumeration (n = 0, . . . , 5): all (n + 1)n−1 rooted spanning trees of Kn+1
P Q
(up to 1,296 trees at n = 5) are enumerated exhaustively, confirming T v cT (v)! = n! Cn
(e.g. 5040 = 5! · 42 at n = 5).
• Brute-force torus fiber and DFS check on (Z/4Z)2 : with separated holes
{(0, 0)}, {(2, 2)}, all rooted connected subsets at r = (1, 0) of sizes m = 1, 2, 3 are enumerated (1, 8, 60 sets versus DFS bounds 1, 8, 128), and every polymer fiber is verified against
2|∂ext S| ≤ 28|S| (max observed fiber size 4).
• Exact Penrose and majorant verification (Table 4): on a 5-polymer hole-respecting
sub-model on (Q2,8 , Hw ) with exact rational weights u(X) = 100−2(ρ(X)+1) and w(X) =
10−(ρ(X)+1) u(X) (B = 101/5000, K = 1/4), every single tuple up to order n = 3 (5 +
25 + 125 + 625 = 780 tuples) is checked for |φT (X)| ≤ τ (X) and for every inequality of
Theorems 4.3 and 4.6.
Table 4: Exhaustive zero-float Penrose and majorant audit on the 5-polymer (Q2,8 , Hw ) submodel (B = 101/5000, K = 1/4, βq = 1/10, target Y = {(0, 0), (1, 0), (2, 0), (3, 0)}, ρ(Y ) = 2).
All bounds hold strictly with zero exceptions across all 780 tuples.
Order n
0
1
2
3

7

Tuples

Ursell (n)
(n + 1)Su,r

#
(n + 1)Su,r
(n)

Catalan bound

Geometric bound

5
25
125
625

2.0002 × 10−4

2.0002 × 10−4

2.0200 × 10−2

4.0008 × 10−8
8.000 × 10−12
> 0 (< 10−14 )

4.0008 × 10−8
1.200 × 10−11
> 0 (< 10−14 )

1.0201 × 10−4
1.0303 × 10−6
1.3008 × 10−8

2.0200 × 10−2
4.0804 × 10−4
8.2424 × 10−6
1.6650 × 10−7

Formalization Boundary, Reproducibility, and Explicit NonClaims

To maintain complete audit transparency, Table 5 specifies the exact verification layer of every
mathematical claim in this paper.
Explicit non-claims. (1) This work formalizes finite-torus combinatorial and clusterexpansion tree majorants; it does not construct a continuum quantum field theory, an infinitevolume Gibbs state, or a 4D Yang–Mills mass gap, nor does it verify the physical smallness
assumptions of Balaban–Dimock renormalization steps (cf. [8] for a separate cluster-expansion
Wilson-loop study). (2) The Catalan factor Cn closes the critical boundary |ε| = ε∗ with uniform
ceiling 2B and eliminates the (1 − r)−1 pole, while leaving the asymptotic radius of convergence
13


Table 5: Exact formalization boundary for ARR-2026-505NQZHR7P9TQ8SA v2.
Mathematical result

Verification
layer

Exact artifact / prose scope

Catalan identity,
Dyck/André bijection,

(n + 1)Cn = 2n
,
n
telescoping (5)
Rooted child-factorial
identity
P Q
c (v)! = n!Cn
T
v T
Torus degree ≤ 3d − 1,
forced-hole fiber ≤ 2∆|S| ,
DFS bound, sharp
Steiner (10)
Leaf-peeling bound,
Catalan & geometric
marked-root,
target-preserving & v1
corollaries
Taylor moment inequality,
finite geometric ceiling,
boundary series ceiling ≤ 2
Rational gate expansion at
(2, 10), (3, 23) and
> 4 × 105 × gain at (2, 16)

Lean 4.36.0
(zero Mathlib)

catalan_central_binom, catalan_recurrence_mul,
catalan_boundary_telescoping

Lean 4.36.0 +
Exact Python

rooted_child_factorial_catalan_identity (all n);
brute-force n = 0, . . . , 5 in Suite 1

Lean 4.36.0 +
Exact Python

Full constant tables,
crossovers, two-rate
splitting
Non-vacuity & Steiner
equality witness on (Z/8Z)2
Penrose inequality
|φT (X)| ≤ τ (X)
Infinite-sum limit N → ∞,
Stirling asymptotics,
calculus optimality of
κ2 = 1, transcendental
ex /ln

Exact Python
(0 floats)

cube_strict_nbr_card_le,
fiber_card_le_two_pow_ext_boundary,
dfs_transcript_count_bound,
steiner_superadditivity_tree; Suite 4
leaf_peeling_ltree_bound,
marked_root_catalan_majorant,
target_preserving_catalan_bound; prose bridges
graph-tuple sum to subtreeSum and proves permutation
symmetry
taylor_moment_bound,
finite_geometric_one_pin_bound,
catalan_boundary_series_ceiling
taylor_e_enclosure_cert,
gate_regime_expansion_d2_k10,
gate_regime_expansion_d3_k23,
gate_d2_k16_ratio_gain_cert
src/exact_verify.py Suites 2–3;
data/verification_certificates.json

Lean 4.36.0 +
Prose bridge

Lean 4.36.0

Lean 4.36.0 (0
axioms!)

Lean 4.36.0 +
Exact Python
Prose + Exact
Python
Prose only

witnessHoleFamily,
witness_polymers_and_steiner_sharpness; Suite 4
Complete BFS partition proof (Thm. 4.1); verified on 780
tuples in Suite 5
Elementary analysis in Propositions 4.4 and Theorem 4.7;
finite-N partial sums and rational enclosures of eκ are
formally verified

14


ε∗ = (4BK)−1 unchanged; the quantitative increase in ε∗ comes from the sharper forced-hole
fiber bound, Catalan–DFS animal bound, and two-rate factorization. (3) As recorded in Table 5,
the infinite-sum passage N → ∞, the BFS Penrose partition proof, the DFS existence surjection
from an arbitrary connected set to a transcript, and the graph-sum to subtreeSum inequality
are proved in prose rather than inside Lean 4.
Reproducibility. The complete standalone artifact (zero Mathlib, zero external repositories) is archived under an MIT code license at https://github.com/lluiseriksson/
rooted-tree-majorants-holes-v2 (release tag v1.0.0) with green GitHub Actions CI running:
cd lean
lean -DwarningAsError=true -o RootedTreeMajorants.olean RootedTreeMajorants.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
python src/ast_zero_float_audit.py && python src/exact_verify.py
pytest -W error -v

References
[1] Abdelmalek Abdesselam and Vincent Rivasseau. Trees, forests and jungles: a botanical
garden for cluster expansions. In Vincent Rivasseau, editor, Constructive Physics, volume
446 of Lecture Notes in Physics, pages 7–36. Springer, Berlin, 1995.
[2] Tadeusz Bałaban. Renormalization group approach to lattice gauge field theories. I.
Generation of effective actions in a small field approximation and a coupling constant
renormalization in four dimensions. Communications in Mathematical Physics, 109(2):249–
301, 1987.
[3] David C. Brydges. A short course on cluster expansions. In Phénomènes critiques,
systèmes aléatoires, théories de jauge (Les Houches 1984), pages 129–183. North-Holland,
Amsterdam, 1986.
[4] Jonathan Dimock. The renormalization group according to Balaban, I. Small fields. Reviews
in Mathematical Physics, 25(7):1330010, 2013.
[5] Jonathan Dimock. The renormalization group according to Balaban, II. Large fields.
Journal of Mathematical Physics, 54(9):092301, 2013.
[6] Jonathan Dimock. The renormalization group according to Balaban, III. Convergence.
Annales Henri Poincaré, 15(11):2133–2175, 2014.
[7] Lluis Eriksson. Machine-checked rooted-tree majorants for polymer expansions with
holes (version 1). AIRR.SCIENCE record ARR-2026-505NQZHR7P9TQ8SA (v1), https:
//airr.science/papers/ARR-2026-505NQZHR7P9TQ8SA/, 2026.
[8] Lluis Eriksson. A machine-checked volume-uniform Wilson-loop area law via a formalized
cluster expansion. AIRR.SCIENCE record ARR-2026-2ZQ6F57N2H8MG91V (v1), https:
//airr.science/papers/ARR-2026-2ZQ6F57N2H8MG91V/, 2026.
[9] Lluis Eriksson.
A machine-verified bijective proof of the rooted child-factorial
Catalan identity over spanning trees of the complete graph.
AIRR.SCIENCE
record ARR-2026-70YEZS0RW882CVNM (v1), https://airr.science/papers/
ARR-2026-70YEZS0RW882CVNM/, 2026.
[10] Roberto Fernández and Aldo Procacci. Cluster expansion for abstract polymer models. New
bounds from an old approach. Communications in Mathematical Physics, 274(1):123–140,
2007.
15


[11] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.
[12] Oliver Penrose. Convergence of fugacity expansions for classical systems. In T. A. Bak,
editor, Statistical Mechanics: Foundations and Applications, pages 101–109. Benjamin,
New York, 1967.

A

Verbatim Standalone Zero-Mathlib Lean 4.36.0 Definitions
and 38 Audited Theorem Signatures

Every
theorem
below
compiles
cleanly
in
standalone
Lean
4.36.0
(lean/RootedTreeMajorants.lean, imports Init.Grind.Ring and Init.Grind.Ordered
only, -DwarningAsError=true, 0 sorry, 0 warnings, 0 native_decide) and is audited
by lean/AuditAxioms.lean to depend only on subsets of [propext, Classical.choice,
Quot.sound].

Core Definitions
def catalan : Nat -> Nat
| 0 => 1
| n + 1 => ((List.finRange (n + 1)).map (fun i =>
catalan i.val * catalan (n - i.val))).sum
inductive BinTree where | leaf | branch : BinTree -> BinTree -> BinTree
inductive PlaneTree where | node : List PlaneTree -> PlaneTree
def catalanBoundaryNum (N : Nat) : Nat :=
((List.range (N + 1)).map (fun k => catalan k * 4 ^ (N - k))).sum
def isRootedTree (n : Nat) (p : Fin (n + 1) -> Fin (n + 1)) : Bool :=
(p (root0 n) == root0 n) &&
(List.finRange (n + 1)).all (fun v => iterN p n v == root0 n)
def prodChildFact (n : Nat) (p : Fin (n + 1) -> Fin (n + 1)) : Nat :=
((List.finRange (n + 1)).map (fun v => fact (childCount p v))).prod
structure FinGraph (V : Nat) where
adj : Fin V -> Fin V -> Bool
adj_irrefl : forall u, adj u u = false
adj_symm : forall u v, adj u v = adj v u
maxDeg : Nat
deg_le : forall u, ((List.finRange V).filter (fun v => adj u v)).length <= maxDeg
structure HoleFamily {V : Nat} (G : FinGraph V) where
holes : List (VSet V); nodup : holes.Nodup
nonempty : forall H in holes, exists x, H x = true
disjoint : forall H1 in holes, forall H2 in holes, H1 != H2 ->
forall x, not (H1 x = true /\ H2 x = true)
edgeSep : forall H1 in holes, forall H2 in holes, H1 != H2 ->
forall u v, H1 u = true -> H2 v = true -> G.adj u v = false
def isPolymer (G : FinGraph V) (Hfam : HoleFamily G) (X : VSet V) : Prop :=
(exists x, skeleton Hfam X x = true) /\ isConnected G X /\ respectsHoles Hfam X
def isSteinerConnector (G : FinGraph V) (Hfam : HoleFamily G) (S X : VSet V) : Prop :=
vSubset (skeleton Hfam X) S /\ vSubset S X /\ isConnected G S
noncomputable def discreteModifiedMetric (G : FinGraph V) (Hfam : HoleFamily G)
(X : VSet V) : Nat :=
minNatFrom (fun m => exists S, isSteinerConnector G Hfam S X /\ vCard S - 1 = m) 0 V

All 38 Audited Theorem Signatures
-- Layer 1: Catalan Combinatorics, Plane Trees, & Critical-Boundary Telescoping (11)
1. choose_mul_succ (n k : Nat) : (k + 1) * choose n (k + 1) = (n - k) * choose n k
2. sum_choose_range (n : Nat) : ((List.range (n + 1)).map (choose n)).sum = 2 ^ n
3. choose_two_n_le_four_pow (n : Nat) : choose (2 * n) n <= 4 ^ n

16


4. planeToBin_binToPlane (b : BinTree) : planeToBin (binToPlane b) = b
5. binToPlane_planeToBin (t : PlaneTree) : binToPlane (planeToBin t) = t
6. planeTrees_length (n : Nat) : (planeTrees n).length = catalan n
7. catalan_central_binom (n : Nat) : (n + 1) * catalan n = choose (2 * n) n
8. catalan_recurrence_mul (n : Nat) : (n + 2) * catalan (n + 1) = (4 * n + 2) * catalan n
9. succ_mul_catalan_le_four_pow (n : Nat) : (n + 1) * catalan n <= 4 ^ n
10. catalan_le_four_pow (n : Nat) : catalan n <= 4 ^ n
11. catalan_boundary_telescoping (N : Nat) :
catalanBoundaryNum N + (2 * N + 1) * catalan N = 2 * 4 ^ N
-- Layer 2: Rooted Spanning Trees of K_{n+1} & Exact Child-Factorial Identity (3)
12. rooted_child_factorial_catalan_identity (n : Nat) :
((allRootedTrees n).map (prodChildFact n)).sum = fact n * catalan n
13. normalized_rooted_child_factorial_catalan (n : Nat) :
(n + 1) * ((allRootedTrees n).map (prodChildFact n)).sum = fact (n + 1) * catalan n
14. normalized_rooted_child_factorial_four_pow (n : Nat) :
(n + 1) * ((allRootedTrees n).map (prodChildFact n)).sum <= fact (n + 1) * 4 ^ n
-- Layer 3: Torus Degree, Forced-Hole Fiber, DFS Bound, & Sharp Steiner Superadditivity (10)
15. cube_closed_nbr_card_le (d L : Nat) (x : Cube d L) :
((allChoiceFuns d (fun _ => List.finRange L)).filter (cubeClosedAdj x)).length <= 3^d
16. cube_strict_nbr_card_le (d L : Nat) (x : Cube d L) :
((allChoiceFuns d (fun _ => List.finRange L)).filter (cubeAdj x)).length <= 3^d - 1
17. skeleton_eq_connector_diff_holes (hconn : isSteinerConnector G Hfam S X) :
skeleton Hfam X = (fun x => S x && !inAnyHole Hfam x)
18. hole_meeting_connector_subset_polymer (hpol) (hconn) (hH) (hmeet) : vSubset H X
19. free_hole_touches_ext_boundary (hpol) (hconn) (hH) (hHX) (hdisj) :
exists y, H y = true /\ extBoundary G S y = true
20. polymer_eq_of_same_connector_and_free_holes (hp1) (hp2) (hc1) (hc2) (hfree) : X1 = X2
21. fiber_card_le_two_pow_ext_boundary (hnd) (hpol) :
fiber.length <= 2 ^ (G.maxDeg * vCard S)
22. skeleton_card_le_metric_add_one (hpol) :
vCard (skeleton Hfam X) <= discreteModifiedMetric G Hfam X + 1
23. steiner_superadditivity_tree (hpol) (hp : p in allRootedTrees n) (htree) :
isPolymer G Hfam Y /\ discreteModifiedMetric G Hfam Y + 1 + n <=
((List.finRange (n + 1)).map (fun j => discreteModifiedMetric G Hfam (X j) + 1)).sum
24. dfs_transcript_count_bound (hnd) (hreal) : sets.length <= catalan m * G.maxDeg ^ m
-- Layer 4: Ordered-Field Leaf-Peeling & Marked-Root / Target-Preserving Majorants (6)
25. leaf_peeling_ltree_bound (hw) (hB) (hK) (hmom) (t) (y) :
subtreeSum P w t y <= powF B (ltreeNodeCount t) *
powF K (ltreeNodeCount t - 1) * natF (ltreeChildFactProd t)
26. marked_root_catalan_majorant (hB) (hK) (hpeel) :
natF (n + 1) * (sumF ((allRootedTrees n).map treeSum) / natF (fact (n + 1))) <=
natF (catalan n) * powF B (n + 1) * powF K n
27. marked_root_geometric_majorant (hB) (hK) (hpeel) :
natF (n + 1) * (sumF ((allRootedTrees n).map treeSum) / natF (fact (n + 1))) <=
B * powF (natF 4 * B * K) n
28. marked_root_v1_unified_corollaries (hB) (hK) (hBM) (hKM) :
natF (catalan n) * powF B (n+1) * powF K n <= natF (catalan n) * powF M (2*n+1) /\
natF (catalan n) * powF M (2*n+1) <= M * powF (natF 4 * M * M) n
29. target_preserving_catalan_bound (hW_nn) (hW_mul) (hT_extract) (hS_bound) :
T_w <= W n * W (rhoY + 1) * natF (catalan n) * powF B (n + 1) * powF K n
30. target_preserving_v1_corollary (hW_nn) (hW_le1) (hB) (hK) (hBM) (hKM) (hsharp) :
T_w <= M * W (rhoY + 1) * powF (natF 4 * M * M) n
-- Layer 5: Taylor Moment, Geometric Ceiling, Boundary Ceiling, & Gate Certs (7)
31. taylor_moment_bound (x : F) (hx : 0 <= x) (c : Nat) :
powF x c <= natF (fact c) * sumF ((List.range (c+1)).map (fun k => powF x k / natF (fact k)))
32. finite_geometric_one_pin_bound (ha) (hG0) (hG1) (N) :
sumF ((List.range N).map (fun m => a * powF G m)) <= a / (1 - G)
33. catalan_boundary_series_ceiling (hr0) (hr1) (N) :
sumF ((List.range (N+1)).map (fun k => natF (catalan k) * powF (r / natF 4) k)) <= natF 2
34. taylor_e_enclosure_cert : -- 0 axioms: 2718281828/10^9 < e < 2718281829/10^9
35. gate_regime_expansion_d2_k10 : -- 0 axioms: G_sharp(2,10) < 2/5 and G_v1(2,10) > 3
36. gate_regime_expansion_d3_k23 : -- 0 axioms: G_sharp(3,23) < 3/4 and G_v1(3,23) > 19
37. gate_d2_k16_ratio_gain_cert : -- 0 axioms: G_sharp < 1/1000, Lambda_sharp(2,16) < 10^-5
-- Layer 6: Concrete Non-Vacuity & Sharp Steiner Witness on (Z/8Z)^2 (1)
38. witness_polymers_and_steiner_sharpness :
isPolymer torus8Graph witnessHoleFamily witnessX0 /\
isPolymer torus8Graph witnessHoleFamily witnessX1 /\
(exists x, skeleton ... witnessX0 x = true /\ skeleton ... witnessX1 x = true) /\
rho(X0) = 1 /\ rho(X1) = 2 /\ rho(Y) = 3 /\ rho(Y) + 1 + 1 = (rho(X0)+1) + (rho(X1)+1)

17
