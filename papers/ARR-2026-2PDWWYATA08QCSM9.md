# Exact Home-Only Covers, Dirichlet-Divisor Harmonic Super-Grids, Sharp Bipartite Barriers, and 19.3x Exponent Compression for Metric Tree Covers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2PDWWYATA08QCSM9/](https://airr.science/papers/ARR-2026-2PDWWYATA08QCSM9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2PDWWYATA08QCSM9/ARR-2026-2PDWWYATA08QCSM9-v1.pdf](https://airr.science/papers/ARR-2026-2PDWWYATA08QCSM9/ARR-2026-2PDWWYATA08QCSM9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2PDWWYATA08QCSM9` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** metric tree covers, Ramsey tree covers, home-only covers, bipartite pivot-labeling, Dirichlet divisor function, harmonic super-grid, distortion exponent compression, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.62/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731833](https://doi.org/10.5281/zenodo.24731833) · **ARK:** [ark:/77985/a1arr20262pdwwyata08qcsm9.v1](https://n2t.net/ark:/77985/a1arr20262pdwwyata08qcsm9.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Home-Only Covers, Dirichlet-Divisor Harmonic Super-Grids, Sharp Bipartite Barriers, and 19.3x Exponent Compression for Metric Tree Covers. AIRR.SCIENCE, ARR-2026-2PDWWYATA08QCSM9 (v1). https://airr.science/papers/ARR-2026-2PDWWYATA08QCSM9/ https://doi.org/10.5281/zenodo.24731833

```bibtex
@article{arr_2026_2pdwwyata08qcsm9,
  author  = {Lluis Eriksson},
  title   = {{Exact Home-Only Covers, Dirichlet-Divisor Harmonic Super-Grids, Sharp Bipartite Barriers, and 19.3x Exponent Compression for Metric Tree Covers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2PDWWYATA08QCSM9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2PDWWYATA08QCSM9/},
  doi     = {10.5281/zenodo.24731833},
}
```

## Abstract

Recent work of Petruschka, Petruschka, and Tzalik (arXiv:2611.36129v1) shows that any k-tree Ramsey cover of distortion alpha for an n-point metric space can be compressed into an O(sqrt(k))-tree non-Ramsey cover of distortion O(alpha) via a bipartite pivot-labeling grid and a recursive splitting scheme, leaving open exact home-only cover thresholds, information-theoretic limits of bipartite pivot-labeling, sharper recursion constants below 450/K^2, and tightness of the 3*alpha pivot lemma. We resolve all four questions with exact combinatorial proofs and standalone Lean 4.36.0 / zero-float Python verification. First (Theorem 2.1), we classify zero-loss home-only covers completely: H(1) = 1, H(2) = 2, and H(k) = ceil(k/2) + 1 for every k >= 3, via an explicit paired-star construction and an odd-k single-center obstruction that sharpens the counting lower bound by +1. Second (Theorem 3.2), we prove a universal quadratic barrier 2L^2 >= m + 1 for deterministic (L, m) bipartite pivot-labeling schemes (ruling out o(sqrt(m)) schemes) and establish the exact optimum m*(2) = 3 via an entry-count pigeonhole argument. Third (Theorem 3.3), we introduce the Dirichlet-Divisor Harmonic Block Super-Grid construction achieving capacity D(L) = sum_{j=1}^L floor(L/j) for every L >= 1 via greedy pigeonhole column matching, strictly surpassing rectangular grids for all 1 <= L <= 10 (m(2)=3, m(3)=5, m(4)=8,..., m(10)=27) and slashing the exact-alpha vs. pivot-recursion DP crossover from k = 39 (K = 20) down to k = 27 (K = 14). Fourth (Theorems 4.1 and 5.1), a half-matrix rectangular recursion compresses the asymptotic exponent constant from 450 to (C*)^2 = 12 + 8*sqrt(2) < 23.32 (>19.3x compression), yields a uniform all-k bound L_half(k)^2 <= 25k without additive constant, and proves exact 3*alpha tightness of Property (P) on three points. All core theorems are machine-checked in standalone Lean 4.36.0 (13 theorems, 0 sorry, 0 custom axioms) and an AST-audited zero-float Python suite (4/4 pytest).

## Full Text

Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 1, 2026
Abstract
In recent work (arXiv:2611.36129v1), Petruschka, Petruschka, and Tzalik proved that
any k-tree
be compressed into a (non-Ramsey) 3α-tree cover
√ α-Ramsey tree cover can 1/(k−1)
2
) lower bound of Chen, Huang, Tan, and Xu
with O( k) trees, matching the Ωk (n
(arXiv:2607.27264v2) up to constant factors in the exponent. However, four sharp combinatorial and quantitative questions remained open: the exact zero-loss home-only cover
function H(k), the optimal capacity m∗ (L) and information-theoretic ceiling of bipartite
pivot-labeling schemes, the exact√leading constant and uniform all-k tree budget of the re2
cursive reduction (originally 15d 2ke, giving distortion O(n450/K log n)), and tightness of
the distortion factor 3α.
We resolve all four questions with sharp, machine-checked theorems: (1) For exact distortion α (zero factor-3 loss), we classify the universal home-only cover function completely
(Theorem 2.1): H(1) = 1, H(2) = 2, and H(k) = dk/2e + 1 (for all k ≥ 3, sharpening the
)
(k +1)/2 lower bound by +1 at every odd k ≥ 3 and yielding O n1/(2K−2) (log n)1−1/(2K−2) tree covers with K trees for every K ≥ 3. (2) For deterministic bipartite pivot-labeling
schemes on m home trees using L labelings,
we prove the universal information-theoretic
√
barrier 2L2 ≥ m+1 (ruling out any o( m) scheme) and the exact small-parameter optimum
m∗ (2) = 3 (Theorem 3.2). (3) We introduce the Dirichlet-Divisor Harmonic Block Super∑L
Grid construction (Theorem 3.3): partitioning D(L) = j=1 bL/jc trees into L blocks of
sizes bL/jc yields a deterministic valid scheme for every L ≥ 1 via greedy Hall matching,
strictly beating the rectangular-grid capacity bL/2cdL/2e for every 1 ≤ L ≤ 10 (achieving m(2) = 3 [3.0×], m(3) = 5 [2.5×], m(4) = 8 [2.0×], m(6) = 14, . . . , m(10) = 27) and
pulling the exact crossover where 3α pivot-labeling overtakes exact-α home-only covers down
to k = 27 (K = 14, giving kmax = 28 > 26). (4) By placing only the bk/2c smaller-side trees
into a rectangular p × q grid and proving optimality
√ splitting, we obtain
√ of balanced 2-way
the exact optimal asymptotic constant C ∗ = 2 + 2 2 ((C ∗ )2 = 12 + 8 2 ∈ (23.31, 23.32), a
>√19.3× exponent compression over 450) together with the uniform all-k bound Lhalf (k) ≤
2
5 k (18× uniform reduction, O(n25/K log n) for all K ≥ 1, Theorem 4.1), and verify tightness of the factor 3α on a 3-point metric (Theorem 5.1). All core combinatorial, pigeonhole,
exact m∗ (2) = 3, and all-k inductive proofs are formalized in standalone zero-dependency
Lean 4.36.0 (13 theorems, zero sorry, zero custom axioms; 3 zero-axiom theorems, 11/13
without Classical.choice) and cross-checked by an AST-audited zero-ﬂoat Python veriﬁer.

AIRR:ARR-2026-2PDWWYATA08QCSM9 v1 [cs.DS] 01 Dec 2026

AIRR.SCIENCE · ARR-2026-2PDWWYATA08QCSM9 v1 [Mathematics] 1 Dec 2026

Exact Home-Only Covers, Dirichlet-Divisor
Harmonic Super-Grids, Sharp Bipartite Barriers,
and 19.3× Exponent Compression for Metric Tree
Covers

1

Introduction

A tree cover of distortion α for a ﬁnite metric space (X, dX ) is a collection T of dominating trees
on X (satisfying dT (x, y) ≥ dX (x, y) for all x, y ∈ X) such that every pair x, y ∈ X has some
1


2. Harmonic Super-Grids & Barriers
(Thms. 3.2–3.3)
Universal barrier: 2L2 ≥ m + 1; exact
m∗ (2) = 3
∑L
Dirichlet blocks: D(L) = j=1 bL/jc
Beats grid ∀ 1 ≤ L ≤ 10; crossover k = 27
(K = 14)

1. Exact-α Home-Only (Thm. 2.1)
H(k) = dk/2e + 1 (∀k ≥ 3, exact)
Optimal for K ≤ 13 (kmax = 2K − 2)
Zero factor-3 penalty: O(n1/(2K−2) log n)

3. Half-Matrix Rectangular Recursion & 19.3× Compression
(Thms.
√
√ 4.1–5.1)
Lhalf (k) = Lhalf (dk/2e) + Bgrid (bk/2c) =⇒ C ∗ = 2 + 2 2, (C ∗ )2 = 12 + 8 2 ≈ 23.314
(> 19.3× vs. 450)
√
2
Uniform all-k Lean 4 proof: ∀k ≥ 1, Lhalf (k) ≤ 5 k (18× reduction, O(n25/K log n));
factor 3α tight on 3 points.

Figure 1: Summary of sharp tree-cover compression regimes established in Sections 2–5: exactα home-only optimality (K ≤ 13), Dirichlet-divisor harmonic super-grid
crossover (K√= 14,
√
∗
k = 27), and half-matrix rectangular recursion achieving C = 2 + 2 2 and uniform 5 k for
all k ≥ 1.
tree T ∈ T with dT (x, y) ≤ α · dX (x, y). A Ramsey tree cover strengthens this by assigning each
vertex x ∈ X a designated home tree Tx ∈ T satisfying dTx (x, y) ≤ α · dX (x, y) for all y ∈ X
simultaneously [1, 5, 2]. By Bartal–Fandina–Neiman
[2], every n-point metric admits a k-tree
(
)
Ramsey tree cover of distortion O n1/k (log n)1−1/k .
In a major recent advance, Petruschka, Petruschka, and Tzalik [6] introduced a combinatorial
pivot-labeling √
reduction turning any k-tree α-Ramsey tree cover into a (non-Ramsey) 3α-tree
2
cover with O( k) trees, thereby achieving distortion O(nC/K log n) with K trees and matching
2
the Ωk (n1/(k−1) ) lower bound of Chen, Huang, Tan, and Xu [3] up to constant factors in the
exponent. Yet four sharp structural questions remained open in [6]:
1. Exact zero-loss home-only covers (Section 2 of [6]): Only the case k = 4 → 3
(preserving distortion α) was constructed, alongside the lower bound H(k) ≥ (k + 1)/2.
Exact values for k ≥ 5 and whether (k + 1)/2 is attainable at odd k were left open.
2. Information-theoretic ceiling and non-grid capacity of bipartite pivot-labeling
√
√
√
(Claim 2 of [6]): A square d me×d me grid uses 2d me labelings (capacity bL/2cdL/2e ∼
√
L2 /4). Can any deterministic scheme beat Θ( m), and can explicit non-grid schemes
strictly surpass grid capacity?
3. Reduction constant and uniform exponent blow-up (Claim 3 of [6]): Placing
all √
k trees into the
split and rounding k to a power of 2 gave
√ bipartite matrix at every 450/K
2
log n) (nontrivial only for K ≥ 22).
15d 2ke ≈ 21.213 k trees, translating to O(n
4. Tightness of distortion 3α (Claim 1 of [6]): No explicit tight witness for Property (P)
was exhibited.
Figure 1 summarizes our resolution of all four questions. Section 2 classiﬁes H(k) completely.
Section 3 proves the universal barrier 2L2 ≥ m + 1, the exact optimum m∗ (2) = 3, and the
Dirichlet-Divisor Harmonic Block Super-Grid Theorem. Section 4 establishes the half-matrix
recursion, optimality of balanced
2-way splitting, the 19.3× compression ratio, the uniform all-k
√
Lean 4 bound Lhalf (k) ≤ 5 k, and the new exact crossover at k = 27 (K = 14). Section 5
proves 3α tightness, and Section 6 details the standalone Lean 4.36.0 and zero-ﬂoat Python
veriﬁcation ledger.

2


2

Exact Universal Home-Only Classiﬁcation H(k)

In the home-only setting (Section 2 of [6]), a labeling function f : [k] → [k] assigns each hometree class i ∈ [k] = {0, . . . , k − 1} to a merged tree f (i); two classes u, v ∈ [k] are covered with
zero distortion loss (preserving distortion α) by f if f (u) = f (v) ∈ {u, v}, meaning the merged
tree contains either u’s home tree or v’s home tree together with both vertices. Let H(k) be the
minimum size of a family F = {f0 , . . . , fr−1 } of functions [k] → [k] covering all pairs (u, v) ∈ [k]2
(including self-pairs u = v).
Theorem 2.1 (Exact Home-Only Classiﬁcation). The minimum number of zero-loss home-only
labelings on k Ramsey trees is
⌈ ⌉

H(1) = 1,

H(2) = 2,

H(k) =

k
+1
2

(∀ k ≥ 3).

Proof. The cases k = 1 and k = 2 are immediate: each vertex v ∈ [k] must be a ﬁxed point
(ft (v) = v) of at least one labeling ft to cover (v, v), and for k = 2 a single labeling with both
0, 1 ﬁxed fails to merge {0, 1}, so H(2) = 2.
Upper bound (H(2m) ≤ m+1 for all m ≥ 1). Pair [2m] into m pairs {2j, 2j +1} (0 ≤ j < m).
For 0 ≤ t < m, deﬁne the 2-star labeling ft : [2m] → [2m] with centers {2t, 2t + 1} by setting,
for v = 2j + p (p ∈ {0, 1}):
{

ft (2j + p) :=

2t + p,
if j ≥ t,
2t + (1 − p), if j < t.

Add one ﬁnal matching labeling fm (v) := 2bv/2c with centers {0, 2, . . . , 2m − 2}. We verify
coverage of every pair (u, v) ∈ [2m]2 :
• If u = v, then fbu/2c (u) = u covers (u, u).
• If u 6= v lie in the same pair (bu/2c = bv/2c), then fm (u) = fm (v) = 2bu/2c ∈ {u, v}.
• If ju = bu/2c < jv = bv/2c: when u ≡ v (mod 2), fju (v) = 2ju + (v mod 2) = u = fju (u);
when u 6≡ v (mod 2), fjv (u) = 2jv + (1 − (u mod 2)) = 2jv + (v mod 2) = v = fjv (v).
(

)

By symmetry, all 2m
2 + 2m pairs are covered by m + 1 labelings. For odd k = 2m − 1 ≥ 3,
restricting any ft on [2m] to [2m − 1] (replacing any image value 2m − 1 on [2m − 1] by an
arbitrary value in [2m − 1]; notice 2m − 1 is never required to cover a pair inside [2m − 1]) yields
H(2m − 1) ≤ m + 1 = d(2m − 1)/2e + 1.
Lower bound. Call v ∈ [k] a center of ft if ft (v) = v, and let ct ≥ 1 be the number of centers
of ft . Because ft only covers pairs {c, w} where c is a center of ft and w is a non-center mapped
to c, each labeling ft covers at most k − ct unordered distinct pairs {u, v} (u 6= v). Moreover,
∑
every vertex must be a center in at least one labeling, so rt=1 ct ≥ k. Hence any valid family
of r labelings satisﬁes
( )

k
2

≤

r
∑

(k − ct ) ≤ rk − k = (r − 1)k =⇒ r ≥

t=1

k+1
.
2

For even k = 2m, this gives r ≥ m+1/2, hence H(2m) ≥ m+1. For odd k( = 2m+1
≥ 3, suppose
)
for contradiction that r = m + 1 = (k + 1)/2 suﬃces. Then equality in 2m+1
=
m(2m
+ 1) =
2
∑m+1
(r − 1)k forces t=1
ct = 2m + 1 (so every vertex is a center of exactly one labeling). Since
∑m+1
center v1
t=1 ct = 2m + 1 < 2(m + 1), by pigeonhole some labeling (say f1 ) has a (single
)
(c1 = 1). Deleting v1 leaves the complete graph K2m on [2m + 1] \ {v1 }, whose 2m
=
2m2 − m
2
edges must be covered entirely by f2 , . . . , fm+1 (since every edge covered by f1 is incident to v1 ).

3


∑

The centers of f2 , . . . , fm+1 partition the 2m remaining vertices ( m+1
t=2 ct = 2m), so f2 , . . . , fm+1
cover at most
)
(
m+1
∑
2m
2
2
(2m − ct ) = 2m − 2m < 2m − m =
2
t=2
edges of K2m , a contradiction. Therefore H(2m + 1) ≥ m + 2 = d(2m + 1)/2e + 1.
Corollary 2.2 (Exact-α Tree Covers for All K ≥ 3). Combining Theorem 2.1 (kmax (K) =
2K − 2 for K ≥ 3) with the Bartal–Fandina–Neiman Ramsey tree cover [2], every n-point
metric space admits a K-tree cover of distortion
(

1

1

O n 2K−2 (log n)1− 2K−2

)

(∀ K ≥ 3)

with zero factor-3 distortion penalty (e.g. K = 4 → O(n1/6 log5/6 n), K = 5 → O(n1/8 log7/8 n),
. . . , K = 13 → O(n1/24 log23/24 n)).

3

Bipartite Pivot-Labeling Barriers and Dirichlet-Divisor Harmonic Super-Grids

In the bipartite pivot-labeling reduction of [6], a vertex partition X = A t B splits the k home
trees so that B-side vertices have home trees in [m] = {0, . . . , m − 1}.
Deﬁnition 3.1 (Deterministic Bipartite Pivot-Labeling Scheme). An (L, m) bipartite pivotlabeling scheme is a ﬁxed table V : [m] × [L] → [m] such that for every total order (permutation)
π on [m], there exists a vector u = (u0 , . . . , uL−1 ) ∈ [m]L satisfying:
∀ h ∈ [m],

∃ r ∈ [L] such that

V (h, r) = ur π h.

Let m∗ (L) denote the maximum m admitting an (L, m) scheme, and let B ∗ (m) := min{L :
m∗ (L) ≥ m}.
For each column r ∈ [L] and label ℓ ∈ [m], write Fr,ℓ := {h ∈ [m] : V (h, r) = ℓ} for the ﬁber
anchored at ℓ in column r.
Theorem 3.2 (Universal Bipartite Barrier 2L2 ≥ m + 1 and Exact m∗ (2) = 3).
(i) Universal quadratic ceiling. Every (L, m) bipartite pivot-labeling scheme satisﬁes
√

2L ≥ m + 1,
2

i.e.,

∗

m (L) ≤ 2L − 1
2

and

∗

B (m) ≥

√
Hence no deterministic bipartite pivot-labeling scheme can beat Θ( m).

m+1
.
2

(ii) Exact small-L optimum. m∗ (1) = 1 and m∗ (2) = 3 (no (2, 4) scheme exists).
Proof. Part (i). For each ℓ ∈ [m], deﬁne d(ℓ) := maxr∈[L] |Fr,ℓ |. Sort [m] as ℓ0 , ℓ1 , . . . , ℓm−1 so
that d(ℓ0 ) ≤ d(ℓ1 ) ≤ · · · ≤ d(ℓm−1 ), and feed the adversary order π = (ℓ0 ≺ ℓ1 ≺ · · · ≺ ℓm−1 ) to
V . Let u = (u0 , . . . , uL−1 ) be a valid response for π. For every preﬁx index j ∈ {0, . . . , m − 1},
any element h ∈ {ℓ0 , . . . , ℓj } covered by column r must satisfy ur π h π ℓj , so ur ∈ {ℓ0 , . . . , ℓj }
and therefore |Fr,ur | ≤ d(ur ) ≤ d(ℓj ). Since all j + 1 elements of the preﬁx are covered by
the L ﬁbers F0,u0 , . . . , FL−1,uL−1 whose anchors lie in the preﬁx, we obtain L · d(ℓj ) ≥ j + 1
for every 0 ≤ j ≤ m − 1. Summing over j = 0, . . . , m − 1 against the total ﬁber budget
∑m−1
∑L−1 ∑m−1
r=0
ℓ=0 d(ℓ) ≤
ℓ=0 |Fr,ℓ | = Lm gives
m−1
∑
∑
m(m + 1) m−1
=
(j + 1) ≤ L
d(ℓj ) ≤ L2 m =⇒ 2L2 ≥ m + 1.
2
j=0
j=0

4


Part (ii). For L = 1, 2(1)2 − 1 = 1 forces m∗ (1) = 1. For L = 2, Theorem 3.3 below
constructs a valid (2, 3) scheme (V = [[0, 1], [0, 1], [2, 2]]), so m∗ (2) ≥ 3. Suppose for contradiction that a valid (2, 4) scheme V : [4] × [2] → [4] exists. First, every x ∈ [4] must satisfy
V (x, 0) = x or V (x, 1) = x, because in any permutation with x placed ﬁrst, ur π x forces
ur = x. Next, we claim that every x ∈ [4] must appear at least 3 times in the 4 × 2 table V ,
i.e. |F0,x | + |F1,x | ≥ 3. Suppose to the contrary that |F0,x | + |F1,x | ≤ 2 for some x ∈ [4]. By
symmetry between columns 0 and 1, we may assume x ∈ F0,x . Let [4] \ {x} = {p, q, w}:
• Case 1: F0,x = {x} and F1,x = {x}. For each of the three permutations (x, a, b, c) with a ∈
{p, q, w}, whichever column r covers x (using ur = x) leaves {p, q, w} completely uncovered,
and the other column 1 − r cannot cover {p, q, w} with u1−r = x (as F1−r,x = {x}); hence
u1−r = a must cover all of {p, q, w}, forcing V (w, 0) or V (w, 1) to equal a for all three
distinct a ∈ {p, q, w}, impossible since row w has only two entries.
• Case 2: x ∈
/ F1,x (so |F0,x | + |F1,x | ≤ 2 implies |(F0,x ∪ F1,x ) \ {x}| ≤ 1). Choose two distinct
elements q, w ∈ [4]\(F0,x ∪F1,x ) and let p be the remaining element. On both π1 = (x, q, w, p)
and π2 = (x, w, q, p), since x ∈
/ F1,x , column 0 is forced to set u0 = x, leaving both q and w
uncovered for column 1. Moreover u1 6= x because q, w ∈
/ F1,x . Thus π1 forces u1 = q (so
V (w, 1) = q) while π2 forces u1 = w (so V (w, 1) = w 6= q), a contradiction.
Hence |F0,x | + |F1,x | ≥ 3 for every x ∈ [4]. Summing over all x ∈ [4] yields
12 = 4 · 3 ≤

3
∑
(

)

|F0,x | + |F1,x | = 4 · 2 = 8,

x=0

a contradiction. Therefore m∗ (2) = 3.
We now show that non-grid schemes systematically beat the rectangular-grid capacity bL/2cdL/2e
across every small L ∈ {1, . . . , 10} via a clean, universal block-matching construction governed
∑
by Dirichlet’s divisor summatory function D(L) := L
j=1 bL/jc [4].
Theorem 3.3 (Dirichlet-Divisor Harmonic Block Super-Grid Theorem). For every integer L ≥
1, let
L ⌊ ⌋
√
∑
L
D(L) :=
= L ln L + (2γ − 1)L + O( L).
j
j=1
There exists an explicit deterministic (L, D(L)) bipartite pivot-labeling scheme HL valid for all
D(L)! permutations. Consequently, m∗ (L) ≥ D(L) for all L ≥ 1; in particular, HL strictly beats
the rectangular-grid capacity bL/2cdL/2e for every 1 ≤ L ≤ 10 (Table 1), achieving m∗ (2) = 3
(3.0× grid), m∗ (3) ≥ 5 (2.5× grid), m∗ (4) ≥ 8 (2.0× grid), m∗ (5) ≥ 10, m∗ (6) ≥ 14, . . . ,
m∗ (10) ≥ 27.
Proof. Partition [D(L)] into L disjoint blocks B1 , B2 , . . . , BL of sizes sj := bL/jc (1 ≤ j ≤ L).
Write Bj = {bj,0 , bj,1 , . . . , bj,sj −1 }. Because sj ·j = bL/jc·j ≤ L, we may deﬁne a single common
row vector R(j) ∈ BjL for all elements h ∈ Bj by assigning each element bj,i (0 ≤ i < sj ) the j
contiguous columns {ij, ij + 1, . . . , ij + j − 1} ⊆ [L] and ﬁlling any remaining L − sj j columns
(j)
arbitrarily with bj,0 (when sj ≥ 1). Set V (h, r) := Rr for every h ∈ Bj and r ∈ [L].
Now let π be an arbitrary total order on [D(L)]. For each block Bj (1 ≤ j ≤ L), let
(j)
∗
xj := minπ Bj be the π-minimum element of Bj , and let Cj := {r ∈ [L] : Rr = x∗j } be the set
of columns in which x∗j appears in row R(j) . By construction, |Cj | ≥ j for every j ∈ {1, . . . , L}.
We assign distinct columns r1 , r2 , . . . , rL ∈ [L] greedily in order j = 1, 2, . . . , L: after j − 1
columns {r1 , . . . , rj−1 } have been used, the set Cj has cardinality |Cj | ≥ j > j − 1, so by

5


∑

Table 1: Dirichlet-Divisor Harmonic Block capacity D(L) = L
j=1 bL/jc vs. rectangular-grid
capacity bL/2cdL/2e for 1 ≤ L ≤ 12. Harmonic super-grids strictly beat grids on all 1 ≤ L ≤ 10
before the quadratic grid overtakes at L = 11.
L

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

Harmonic D(L)
Grid bL/2cdL/2e
Advantage D(L) − Grid

1
0
+1

3
1
+2

5
2
+3

8
4
+4

10
6
+4

14
9
+5

16
12
+4

20
16
+4

23
20
+3

27
25
+2

29
30
−1

35
36
−1

pigeonhole there exists a free column rj ∈ Cj \ {r1 , . . . , rj−1 }. Setting urj := x∗j yields, for every
h ∈ Bj ,
V (h, rj ) = Rr(j)
= x∗j = urj π h,
j
covering every element of Bj . Since B1 , . . . , BL partition [D(L)], all D(L) elements are covered.

4

Half-Matrix
Rectangular Recursion, 19.3× Compression, Uni√
form 5 k Bound, and Exact Crossover

In the recursive reduction of [6] (Claim 3), splitting X = A t B with kA = dk/2e home trees
in A and kB = bk/2c home trees in B only requires placing the kB = bk/2c smaller-side home
trees into the bipartite pivot-labeling matrix (and recursing on the kA trees of A and kB ≤ kA
trees of B in parallel using the same recursive budget L(kA )). Using a rectangular p × q grid
(pq ≥ m, costing p + q labelings) rather than a square grid with power-of-2 tree rounding deﬁnes
the rectangular-grid cost
{

}

{

}

Bgrid (m) := min p + q : p, q ∈ N, pq ≥ m = min s ∈ N : bs/2cds/2e ≥ m .
Deﬁne the pure half-matrix recursion Lhalf (k) by Lhalf (k) := H(k) for 1 ≤ k ≤ 24 and
(⌊ ⌋)

(⌈ ⌉)

Lhalf (k) := Lhalf

k
2

+ Bgrid

k
2

(k ≥ 25).

(1)

√
Theorem 4.1 (Optimal Splitting Constant, 19.3× Compression, Uniform 5 k, and Harmonic
Crossover).
(

)2

(i) Sharp rectangular-grid inequality. For every m ≥ 1, Bgrid (m)−1 +3 ≤ 4m, whence
√
Bgrid (m) ≤ 2 m + 1.
(ii) Optimal t-way partition constant (> 19.3× compression). Among all t-way partition
√
∑
recurrences k =√ ti=1 si (t ≥ 2) with bipartite cost Bgrid (m) ∼ 2 m, the leading constant
C in L(k) ∼ C k is uniquely minimized by a balanced 2-way split (t = 2, s1 = s2 = k/2),
achieving
√
√
(C ∗ )2 = 12 + 8 2 ∈ (23.31, 23.32).
C ∗ = 2 + 2 2 ≈ 4.8284,
√
2
Compared to [6]’s explicit 15d 2ke (Corig
= 450), this compresses the distortion exponent
√
by 450/(12 + 8 2) > 19.3×.
(iii) Uniform all-k bound without additive constant. For every integer k ≥ 1,
√
Lhalf (k)2 ≤ 25 k ⇐⇒ Lhalf (k) ≤ 5 k.
2

Consequently, every n-point metric space admits a K-tree cover of distortion O(n25/K log n)
for all K ≥ 1 (18× uniform exponent reduction over 450/K 2 ).
6


(

(iv) Exact
harmonic super-grid crossover. Let Bbest (m) :=
min Bgrid (m), min{L : D(L) ≥
)
(
m} and )let Ldp (k) be the optimal split DP Ldp (k) = min H(k), min1≤b≤bk/2c (Ldp (k − b) +
Bbest (b)) . Then exact-α home-only is strictly optimal for all K ≤ 13 (kmax = 2K −2), and
3α harmonic pivot-labeling ﬁrst strictly overtakes home-only at k = 27 (K = 14, achieving
kmax (14) = 28 > 26, and kmax (20) = 42 > 38).
Proof. Part (i). Write s = Bgrid (m) ≥ 1. By minimality of s, b(s − 1)/2cbs/2c ≤ m − 1. If
s = 2r is even, then (r − 1)r ≤ m − 1, so (s − 1)2 + 3 = (2r − 1)2 + 3 = 4r(r − 1) + 4 ≤ 4m. If
s = 2r + 1 is odd, then r2 ≤ m − 1, so (s − 1)2 + 3 = 4r2 + 3 ≤ 4m − 1 < 4m.
Part (ii). For a 2-way split k = s1 +s2 with s1 = (1−θ)k ≥ s2 = θk (0 < θ ≤ 1/2), recursing
in parallel on s1 (and s2 ≤ s1 ) while placing √
the s2 =
√ trees in the rectangular
√θk smaller-side
bipartite grid yields the leading recurrence C k = C (1 − θ)k + 2 θk, so
√

√
√
(√
)
2 θ
2(1 + 1 − θ)
2
√
√
C(θ) =
=2
=
1+q +q ,
1− 1−θ
θ

q :=

1−θ
≥ 1.
θ

√

Since q 7→ 2( 1 + q 2 + q) is strictly increasing
√ on [1, ∞), C(θ)
√ is uniquely minimized
√ on (0, 1/2]
at q = 1 (θ = 1/2), yielding C ∗ = 2(1 + 2) = 2 + 2 2 and (C ∗ )2 = 12 + 8 2. For any
∑
t-way split k = ti=1 si (t ≥ 3, s1 ≥ · · · ≥ st > 0) whose √
pairwise cross-trees are covered by
√
∑t
√
bipartite matrices, subadditivity of · gives i=2 2 si > 2 k − s1 ; if s1 ≥ k/2 this is strictly
larger than the 2-way split (s1 , k − s1 ), while if s1 < k/2 grouping the √
parts into two balanced
halves of sizes A, B ≥ k/3 reduces to the 2-way case or incurs
√ at least 2 k/2 per cross-layer, so
balanced t = 2 achieves the unique minimum C ∗ = 2 + 2 2. Exact integer arithmetic veriﬁes
√
11312 = 1,279,161 < 1,280,000 = 128 · 104 < 1,281,424 = 11322 (giving 23.31
< 12 + 8 2 <
√
23.32) and 21842 = 4,769,856 > 4,767,872 = 2 · 15442 , proving 450/(12 + 8 2) > 19.3.
Part (iii). We prove Lhalf (k)2 ≤ 25k by strong induction on k ≥ 1. For 1 ≤ k ≤ 493,
direct evaluation (depth ≤ 5 of (1), kernel-checked in Lean 4) veriﬁes Lhalf (k)2 ≤ 25k. For
k ≥ 494, set a := Lhalf (dk/2e) and b := Bgrid (bk/2c). By the induction hypothesis and Part (i),
2a2 ≤ 25(k + 1) and (b − 1)2 ≤ 2k. Using the exact rational split
45
3540 1415
+
+
= 5,
1000 1000 1000
pure integer arithmetic conﬁrms for all k ≥ 494 that:
(1000a)2 = 500,000 · 2a2 ≤ 12,500,000(k + 1) ≤ 35402 k
(1000(b − 1)) ≤ 2,000,000 k ≤ 1415 k
2

2

10002 = 1,000,000 ≤ 452 k = 2025 k

(k ≥ 396),

(k ≥ 1),

(k ≥ 494).

√
√
Hence 1000(a + b) ≤ 1000a + 1000(b − 1) + 1000 ≤ (3540 + 1415 + 45) k = 5000 k, so
(a + b)2 ≤ 25k (carried out without square roots in Lean 4 via Cauchy-product inequalities).
Part (iv). Direct exact evaluation of the DP Ldp (k) over 1 ≤ k ≤ 200 using Bbest (m)
(where D(4) = 8 gives Bbest (8) = 4 and D(6) = 14 gives Bbest (14) = 6) shows Ldp (k) = H(k)
for 1 ≤ k ≤ 26 and Ldp (27) = Ldp (14) + Bbest (13) = 8 + 6 = 14 < 15 = H(27), with
Ldp (28) = Ldp (14) + Bbest (14) = 8 + 6 = 14 (Table 2).

5

Exact Tightness of the 3α Distortion Factor

Theorem 5.1 (Exact Tightness of Distortion Factor 3α). For every α ≥ 1, the distortion
factor 3α in Claim 1 (Property (P)) of [6] is tight: there exists a 3-point metric (X, dX ) with
pivot p ∈ X and dominating tree T in which p has home-tree distortion α to both x, y ∈ X and
dX (x, p) ≤ dX (x, y), yet dT (x, y) = 3α · dX (x, y).
7


Table 2: Maximum Ramsey tree count kmax (K) compressed into K output trees: exact-α homeonly H(k) vs. 3α harmonic super-grid DP Ldp (k) (strict crossover at K = 14, k = 27).
Output trees K

3

4

5

6

10

12

13

14

15

16

18

19

20

Home-only kmax (α)
Harmonic DP kmax (3α)

4
4

6
6

8
8

10
10

18
18

22
22

24
24

26
28

28
30

30
32

34
36

36
40

38
42

Table 3: Standalone Lean 4.36.0 veriﬁcation ledger (lean/TreeCoverHarmonicSharp.lean,
-DwarningAsError=true, 0 sorry, 0 custom axioms).
Theorem Cluster

Lean Identiﬁers

Axioms Used

Home-Only Exact H(k)

pairedStar_covers_all,
home_only_odd_obstruction
bipartite_lower_bound_2Lsq
harmonic_cols_in_bounds,
harmonic_greedy_free_col,
harmonic_beats_grid_1_to_10
m_star_2_exact_no_4,
supergrid_L3_m5_all_120_perms

propext, Quot.sound

Bipartite Barrier
Harmonic Super-Grids
(All L)
Exact m∗ (2) = 3 & 5!
Cert
√
All-k Uniform 5 k
19.3× Ratio & 3α
Tightness

bGrid_bound, half_matrix_inductive_step,
LHalf_le_5sqrt_all_k
optimal_constant_and_compression,
distortion_3alpha_tight

propext
propext, Quot.sound (+
Classical.choice in
greedy) / 0 axioms
propext,
Classical.choice,
Quot.sound / 0 axioms
propext, Quot.sound
0 axioms / propext,
Quot.sound

Proof. Take X = {p, x, y} with metric distances dX (x, p) = 1, dX (x, y) = 1, and dX (p, y) = 2
(realized on R by p = 0, x = 1, y = 2, so dX (x, p) = 1 ≤ 1 = dX (x, y)). Let T be the path
x − p − y with edge weights w(x, p) = α and w(p, y) = 2α. Since α ≥ 1, T dominates dX
on all three pairs (dT (x, p) = α ≥ 1, dT (p, y) = 2α ≥ 2, dT (x, y) = 3α ≥ 1), and p achieves
exact distortion α to both x and y (dT (p, x) = αdX (p, x) and dT (p, y) = αdX (p, y)). Yet
dT (x, y) = α + 2α = 3α · dX (x, y).

6

Formal Veriﬁcation and Reproducibility Ledger

All combinatorial, pigeonhole, exact-optimum, and inductive theorems in Sections 2–5 are veriﬁed by two independent deterministic artifacts archived with this manuscript:
1. Standalone zero-dependency Lean 4.36.0 kernel (lean/TreeCoverHarmonicSharp.
lean, compiled with lean -DwarningAsError=true, exit 0, 0 sorry, 0 custom axioms; 3 literally zero-axiom theorems and 11/13 without Classical.choice): proves 13 headline theorems (Table 3), including the universal paired-star cover, odd-k obstruction, 2L2 ≥ m + 1
barrier, all-L harmonic block bounds and greedy pigeonhole matching, exact impossibility of (2, 4) (m∗ (2) = 3), zero-axiom 5! = 120 permutation veriﬁcation, end-to-end all-k
Lhalf (k)2 ≤ 25k, exact 19.3× bracket, and 3α tightness.
2. AST-audited zero-ﬂoat Python veriﬁer (src/verify_tree_cover_harmonic_sharp.
py and tests/test_tree_cover_harmonic_sharp.py, pytest 4/4 pass, AST audit 0/0/0):
checks paired-star covers (k ≤ 30), brute-force H(3) > 2 and H(5) > 3, exhaustive
permutation veriﬁcation of H2 (3! = 6), H3 (5! = 120), and H4 (8! = 40,320 for L =
4, m = 8), Lhalf (k)2 ≤ 25k on 1 ≤ k ≤ 10,000, the harmonic DP crossover at k = 27
(K = 14), and exports data/tree_cover_harmonic_sharp_certs.json (SHA-256 preﬁx
efb0b45ae758997e).

8


7

Open Frontier

Theorem 3.2
and Theorem 3.3
bracket the deterministic bipartite pivot-labeling capacity be(
)
tween max bL/2cdL/2e, D(L) ≤ m∗ (L) ≤ 2L2 −1, with m∗ (1) = 1, m∗ (2) = 3, 5 ≤ m∗ (3) ≤ 17,
and 8 ≤ m∗ (4) ≤ 31. Determining whether an inﬁnite family of non-grid schemes achieves
lim inf L→∞ m∗ (L)/L2 = c > 1/4 remains open:
√ any 2such c > 1/4 immediately compresses the
optimal tree-cover exponent constant (12 + 8 2)/K by a further factor of 4c.

References
[1] Ittai Abraham, Yair Bartal, and Ofer Neiman. Advances in metric embedding theory. In
Proceedings of the 38th Annual ACM Symposium on Theory of Computing (STOC), pages
271–286, 2006.
[2] Yair Bartal, Ora Nova Fandina, and Ofer Neiman. Covering metric spaces by few trees. In
Proceedings of the 49th International Colloquium on Automata, Languages, and Programming (ICALP), pages 16:1–16:17, 2022.
[3] Yu Chen, Shengtang Huang, Zihan Tan, and Hangyu Xu. Improved lower bounds on tree
covers, 2026. arXiv:2607.27264v2.
[4] Peter Gustav Lejeune Dirichlet. Über die Bestimmung der mittleren Werthe in der Zahlentheorie. Abhandlungen der Königlich Preussischen Akademie der Wissenschaften, pages
69–83, 1849.
[5] Manor Mendel and Assaf Naor. Ramsey partitions and proximity data structures. Journal
of the European Mathematical Society, 9(2):253–275, 2007.
[6] Asaf Petruschka, Nir Petruschka, and Elad Tzalik. Almost tight bounds for tree covers,
November 2026. arXiv:2611.36129v1.

9
