# Sharp Geometric-Horizon Parameterization, Exact Pairwise Fredman Extremality, and Certified Global Comparison Optimization for Deterministic Linear-Time Minimum Spanning Trees

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7WEDP8EYRW9CEBB0/](https://airr.science/papers/ARR-2026-7WEDP8EYRW9CEBB0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7WEDP8EYRW9CEBB0/ARR-2026-7WEDP8EYRW9CEBB0-v2.pdf](https://airr.science/papers/ARR-2026-7WEDP8EYRW9CEBB0/ARR-2026-7WEDP8EYRW9CEBB0-v2.pdf)
- **AIRR Identifier:** `ARR-2026-7WEDP8EYRW9CEBB0` (`v2`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** minimum spanning tree, deterministic linear time, comparison complexity, Fredman maxima-vector theorem, geometric-horizon schedule, Boruvka contraction, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 5.48/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267wedp8eyrw9cebb0.v2](https://n2t.net/ark:/77985/a1arr20267wedp8eyrw9cebb0.v2)

## How to Cite

> Lluis Eriksson (2026). Sharp Geometric-Horizon Parameterization, Exact Pairwise Fredman Extremality, and Certified Global Comparison Optimization for Deterministic Linear-Time Minimum Spanning Trees. AIRR.SCIENCE, ARR-2026-7WEDP8EYRW9CEBB0 (v2). https://airr.science/papers/ARR-2026-7WEDP8EYRW9CEBB0/

```bibtex
@article{arr_2026_7wedp8eyrw9cebb0,
  author  = {Lluis Eriksson},
  title   = {{Sharp Geometric-Horizon Parameterization, Exact Pairwise Fredman Extremality, and Certified Global Comparison Optimization for Deterministic Linear-Time Minimum Spanning Trees}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7WEDP8EYRW9CEBB0 (v2)},
  url     = {https://airr.science/papers/ARR-2026-7WEDP8EYRW9CEBB0/},
}
```

## Abstract

Upgrades ARR-2026-7WEDP8EYRW9CEBB0 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/DeterministicMSTHorizonV2.lean, 50/50 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_mst_horizon_v2.py, pytest -W error).

## Full Text

--- Page 1 ---
AIRR.SCIENCE · ARR-2026-7WEDP8EYRW9CEBB0 v2 · arr:version:ef5742e1-4d53-4bd4-bf2f-23d5ff0f54b7
Sharp Geometric-Horizon Parameterization, Exact
Pairwise Fredman Extremality, and Certified Global
Comparison Optimization for Deterministic Linear-Time
Minimum Spanning Trees
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
13 December 2026
Abstract
Khanna, Putterman, and Song [8] recently resolved the deterministic comparison complexity
of minimum spanning forests, T ∗(m, n) = O(m), via a recursive portal-spoke certificate procedure
coupled with Pettie and Ramachandran’s optimal reduction [10]. Their analysis employs a
cubic depth schedule td = γd3, rd = 8t3
d and absorbs all recursion sums, Borůvka preprocessing
counts, and linear comparison constants inside Oε(·). In this version 2 revision we establish
four self-contained structural, algorithmic, and global-optimization theorems, accompanied by 50
publicly audited pure Init-only Lean 4.36.0 theorems (zero external imports, zero sorryAx, zero
Classical.choice, zero Lean.ofReduceBool), 18 zero-float exact-Z/Q cryptographic certificates
(AST_AUDIT = (0, 0, 0), manifest SHA-256 5c63492a92b0b0026285118e03338f6aac9222da5
05c6d51393ce3adcc1ab27b), and 62 adversarial pytest checks.
First, we sharpen the combinatorial and multigraph primitives: (i) in any t-block × t-round
monotone preference schedule, the exact maximum bad-round count is 2t −1 (attained for all
t ≥1); (ii) under the explicit hypotheses |V | ≤n and n ≥1, greedy frequency portal covering
satisfies |P ′| ≤2r2−2r+1
r3
n < 2n/r, directly permitting rd = 2κt3
d −1 inside the recursion; (iii) via
a self-contained five-line Eulerian-cycle multiset-injectivity proof, we establish |X(S1, . . . , Sm)| ≤
n+m−1
m

[3, 6] and determine the exact pairwise maximum M(n, 2) = ⌊(n2 + n + 1)/3⌋=
⌊(n2 + n + 2)/3⌋(n ≥3, with sharp 3|X| ≤n2 + n + 1), separating the multiset ceiling by an
asymptotic factor of 2/3; and (iv) we prove a telescoping Borůvka parallel-edge deduplication
bound (≤m comparisons total across all kBor phases) plus a Spoke-Walk Cycle Lemma for
ancestor-admissible projected parallel edges.
Second, we isolate every imported internal constant of [8] and Komlós [9] inside an explicit
Parametric Primitive Interface K—replacing v1’s unproved P |B| ≤m assertion with an ex-
plicit batch-multiplicity parameter Λbatch := m−1 P
B |B| (and proving a depth-inconsistency
obstruction showing md ≤m alone cannot bound P
d |Bd|)—and prove a base-case-free linear
selection-with-partition bound TSP(N) ≤17N for all N ≥1, cutting the per-batch constant from
192|B| to 136|B|.
Third, we expose the 1017–1022 factorial polylogarithmic blowup of cubic schedules
(P d21/4d−1 > 1.547 × 1017, P(d −1)d19.5/2d−1 > 5.662 × 1022, forcing CKPS
1/8 > 7.8820 × 1033
and kBor ≥230), prove that geometric-horizon schedules td = ⌈γρd−1⌉, rd = 2κt3
d −1 are jointly
stable if and only if 1 < ρ < κ1/13, and establish exact algebraic closed-form series bounds
(strictly rational whenever κ = τ 2, ρ = σ2, γ + 1 = s2).
Fourth, retracting v1’s refuted optimality claim at (θ, ε, κ, ρ, γ) = (1/2, 7/16, 32, 13/10, 80)
(kedge/(1 −θ) = 248, 944m), we prove universal continuous global lower bounds over the
entire 6-parameter closed-form domain via weighted AM–GM and unimodal optimization of
θ−1 −1 + ln θ: inf kedge/(1 −θ) > 175.80 and inf KMST(Λbatch = 1) > 507.60. Two perfect-
square rational schedules—(1/8, 17/160, 25, 81/64, 360) and (1/10, 7/80, 25, 81/64, 440)—achieve
kedge/(1−θ) = 1248/7 ≈178.29 (within 1.41% of the universal lower bound) and KMST(Λbatch) ≤
(3265+1360Λbatch)/9, giving KMST(1) ≤4625/9 < 514 (within 1.23% of the universal lower bound
1


--- Page 2 ---
and 45.6% below v1’s 944m, while explicitly budgeting parallel-edge deduplication), validated by
concrete multi-depth (d = 1, 2, 3) simulations on graphs up to n = 256.
Contents
1
Introduction, Main Results, and Version 2 Revision Notice
2
1.1
Version 2 Revision and Erratum Notice
. . . . . . . . . . . . . . . . . . . . . . . . .
3
2
Combinatorial Primitives, Multiset-Injective Maxima Vectors, and Multigraph
Deduplication
4
3
Parametric Primitive Interface K, Depth-Consistent Accounting, and Geometric-
Horizon Stability
7
4
Certified Global Comparison Optimization, Universal Lower Bounds, and Multi-
Depth Verification
11
5
Formal Verification Architecture and Lean 4.36.0 Trust Boundary
13
1
Introduction, Main Results, and Version 2 Revision Notice
Determining the worst-case deterministic comparison complexity T ∗(m, n) of computing a minimum
spanning forest (MSF) on an undirected n-vertex, m-edge graph with opaque real edge weights stood
open for a century after Borůvka’s 1926 algorithm [1, 11, 5, 2]. Komlós [9] proved that O(m) compar-
isons suffice to verify a candidate spanning forest, Karger, Klein, and Tarjan [7] achieved expected
linear time via random sampling and cycle-support filtering, Chazelle [2] reached O(mα(m, n)) deter-
ministically, and Pettie and Ramachandran [10] constructed a uniform deterministic pointer-machine
algorithm running in optimal O(T ∗(m, n)) time. In November 2026, Khanna, Putterman, and
Song [8] settled the comparison complexity unconditionally by proving T ∗(m, n) = O(m) through a
recursive portal-spoke certificate procedure producing an admissible forest F ⊆E(G), unsupported
edges U(F), and exact recursive MSF subproblems E1, . . . , Eℓobeying
|F| + |U(F)| +
ℓ
X
i=1
|Ei| ≤εm + Cε
√mn.
(1)
Preceding (1) by kBor Borůvka phases reduces the non-isolated vertex count to n′ ≤n/2kBor; choosing
kBor large enough that Cε
√
mn′ ≤(θ −ε)m yields a multi-branch linear contraction recurrence
T(m) ≤P
i T(mi) + Bm with P
i mi ≤θm (θ = 1/2 in [8]), whence T(m) ≤
B
1−θm.
While [8] settles the asymptotic complexity, its polynomial depth schedule td = γd3, rd = 8t3
d
hides all recursion sums, Borůvka phase counts, and linear comparison constants inside Oε(·). This
paper delivers a fully explicit, zero-O(·) structural, combinatorial, and global-optimization analysis
of the portal-spoke certification framework, anchored in four main theorems:
1. Exact Combinatorial Primitives and Multigraph Deduplication (Theorem 2.2, Propo-
sition 2.1, Lemmas 2.5–2.6). We prove the exact 2t −1 bad-round ceiling, the sharpened
greedy portal bound 2r2−2r+1
r3
n (under explicit |V | ≤n, n ≥1) together with its direct integration
rd = 2κt3
d −1, a self-contained five-line Eulerian-cycle proof of |X(S1, . . . , Sm)| ≤
n+m−1
m
 [3, 6]
alongside exact pairwise extremality M(n, 2) = ⌊(n2+n+1)/3⌋, telescoping Borůvka parallel-edge
deduplication in ≤m total comparisons across all kBor phases, and the Spoke-Walk Cycle Property
for ancestor-admissible projected parallel edges.
2. Parametric Interface K, Base-Case-Free TSP(N) ≤17N, and Sharp Geometric Stability
(Definition 3.1, Proposition 3.2, Lemma 3.3, Theorem 3.4). We isolate every imported
constant of [8] and [9] inside an explicit Parametric Primitive Interface K with explicit batch-
multiplicity Λbatch, prove a base-case-free 17N selection-with-partition theorem for all N ≥1,
2


--- Page 3 ---
expose the 1017–1022 factorial polylogarithmic blowup of cubic schedules, and prove that 1 < ρ <
κ1/13 is the exact necessary and sufficient joint stability domain for geometric-horizon schedules.
3. Certified
Perfect-Square
Schedules
and
Parametric
Master
Bound
(Theo-
rem 4.1).
At the perfect-square schedules (θ, ε, κ, ρ, γ) = (1/10, 7/80, 52, (9/8)2, 212 −1)
and (1/8, 17/160, 52, (9/8)2, 192 −1), every series sum is strictly rational (zero irrational roots in
qadm or γ13/2
+
), yielding kedge/(1−θ) = 1248/7 ≈178.29 and KMST(Λbatch) ≤(3265+1360Λbatch)/9
(KMST(1) ≤4625/9 < 514).
4. Universal Continuous Global Lower Bounds and Optimality Sandwiches (Theo-
rem 4.2). Over the entire 6-parameter continuous closed-form feasible domain (θ, ε, κ, ρ, γ, δtail),
pure weighted AM–GM and unimodality of h(θ) = θ−1 −1 + ln θ prove inf kedge/(1 −θ) > 175.80
and inf KMST(1) > 507.60, sandwiching our certified schedules within 1.41% and 1.23% of the
continuous global infima.
1.1
Version 2 Revision and Erratum Notice
This version 2 supersedes ARR-2026-7WEDP8EYRW9CEBB0 v1 (parent version arr:version:abde2f
93-db92-476a-9bc4-8320cdcc6337) and resolves all mathematical, attribution, and verification
defects identified in post-publication audit:
1. Retraction of unproved P |B| ≤m assertion (depth-consistent batch accounting).
Version 1 asserted without proof that each edge enters at most one Lemma 3.3 batch globally
(P |B| ≤m) while assuming only md ≤m at each recursion depth d ≥1. Proposition 3.2
explicitly proves that md ≤m alone cannot yield P
d |Bd| = O(m) over Θ(logκ n) depths; we
retract that unproved assertion and parametrize the master comparison bound explicitly as an
affine function of Λbatch := m−1 P
B |B| inside Interface K.
2. Explicit Parametric Primitive Interface K. Version 1 stated an unconditional zero-O(·)
bound T ∗(m, n) ≤944m while importing internal coefficients from [8] (Lemmas 3.3, 3.10,
Claim 3.12) and [9] (constant 5) without self-contained derivation. Section 3 isolates all imported
primitives cleanly inside Definition 3.1 and Table 1, rendering every subsequent theorem 100%
self-contained and machine-checkable from this paper conditional on K.
3. Retraction of false optimality claim for (1/2, 7/16, 32, 13/10, 80). Version 1 falsely claimed
that (θ, ε, κ, ρ, γ) = (1/2, 7/16, 32, 13/10, 80) minimized kBor/(1 −θ) = 248 (944m). Referee audit
refuted this immediately via (1/4, 3/16, 32, 13/10, 185) (kedge = 141, kedge/(1 −θ) = 188, ≤672m
in v1’s model) and κ = 64 (kjoint ≤128). We explicitly retract the v1 optimality claim, credit both
sharper points in Table 2, and establish true global lower bounds and 1.23%–1.41% optimality
sandwiches over the full continuous domain in Theorem 4.2.
4. Multigraph parallel-edge deduplication. We prove exact telescoping Borůvka parallel-edge
deduplication in ≤m total comparisons across all kBor phases (Lemma 2.5, budgeted explicitly as
+1m in B) and the Spoke-Walk Cycle Property for ancestor-admissible projected parallel edges
(Lemma 2.6).
5. Combinatorial, algebraic, and presentation fixes. We add explicit hypotheses |V | ≤n, n ≥1
to Theorem 2.2(b) (with an explicit counterexample when |V | > n) and integrate it directly into
Section 3 via rd = 2κt3
d −1; repair the intermediate algebra in Theorem 2.2(c) to the tighter
3(pq + sc + c) ≤n2 + n + 1 and cite both Fredman [3, 4] and Graham–Yao–Yao [6] alongside a
self-contained proof of
n+m−1
m
; retain the sharp qadm numerator in Theorem 3.4(c) and describe
it accurately as an exact algebraic closed form; enforce exact printed-digit ratio consistency
(7.8820 × 1033/1.6491 × 1017 > 4.7795 × 1016 > 4.779 × 1016); dispose explicitly of mc = 0 calls
before applying 1 ≤√mcnc; correct Figure 2(a)’s label to the dimensionless factor (1 −qmsf)−1;
add concrete multi-depth (d = 1, 2, 3) simulations up to n = 256; and bundle all Lean 4.36.0,
exact-Q Python, and pytest sources directly in the deposit.
3


--- Page 4 ---
2
Combinatorial Primitives, Multiset-Injective Maxima Vectors,
and Multigraph Deduplication
In the portal-spoke certification procedure [8], a call at depth d ≥1 runs t2 rounds organized into t
blocks of t rounds. Within each block, spokes remain fixed and forest connectivity only grows, so
each edge’s preferred action profile is monotone of the form P pbF t−pb (0 ≤pb ≤t) in block b ∈[t].
A round is bad for edge e if it is either the last P-round in its block or an F-round in the last
block b∗containing any F. For greedy portal covering, each active vertex v selects a subset Sv ⊆V
of r2 distinct admissible neighbor vertices; portals are picked greedily while some vertex hits ≥r
uncovered sets, followed by one vertex from each remaining uncovered set.
We first establish a self-contained five-line proof of the general maxima-vector bound attributed
to Fredman [3, 4] and appearing in the information-bound framework of Graham, Yao, and Yao [6],
so Section 3’s history-entropy bound does not depend on an external citation.
Proposition 2.1 (Multiset Injectivity of Maxima Vectors [3, 6]). Let n, m ≥1 and let S1, . . . , Sm ⊆
[n] be nonempty subsets. Define the reachable maxima-vector set
X(S1, . . . , Sm) :=
(max
π
S1, . . . , max
π
Sm) : π ∈Sn
	.
Then the map sending each vector v = (v1, . . . , vm) ∈X(S1, . . . , Sm) to its unordered multiset
{{v1, . . . , vm}} is injective. Consequently,
|X(S1, . . . , Sm)| ≤
 
n + m −1
m
!
.
(2)
Proof. Suppose two distinct vectors v = (v1, . . . , vm) (realized by π ∈Sn) and w = (w1, . . . , wm)
(realized by σ ∈Sn) in X(S1, . . . , Sm) share the same multiset: {{v1, . . . , vm}} = {{w1, . . . , wm}}.
Form the directed multigraph D on [n] with one directed arc vi →wi for each index i ∈[m] such
that vi ̸= wi. Because v ̸= w, D has at least one arc. For every u ∈[n], matching multiplicities of u
in v and w and subtracting common indices {i : vi = wi = u} gives outdegD(u) = indegD(u). Every
nonempty balanced directed multigraph contains a directed cycle u1 →u2 →· · · →uk →u1 (k ≥2).
Yet every arc vi →wi has vi = maxπ Si and wi ∈Si \ {vi}, so vi >π wi. Along the cycle this yields
u1 >π u2 >π · · · >π uk >π u1, a contradiction. Since there are exactly
n+m−1
m
 multisets of size m
drawn from [n], (2) follows.
Theorem 2.2 (Sharp Bad-Round Ceiling, Greedy Portal Bound, and Pairwise Fredman Extremality).
(a) (Exact 2t −1 bad-round ceiling; Lean thm01–thm04, Cert. C01). For every t ≥1 and every
monotone block profile (p1, . . . , pt) ∈{0, . . . , t}t, the bad-round count obeys
B(p1, . . . , pt) ≤2t −1 < 2t,
B(p1, . . . , pt)
t2
≤2t −1
t2
≤1,
(3)
with exact equality 2t −1 attained for every t ≥1 by (t, . . . , t, 0) (and for all t ≥2 also by
(t, . . . , t, 1)), strictly resolving the degenerate t = 1 case where 2t = 2 > t2 = 1.
(b) (Sharpened greedy portal bound; Lean thm05, Cert. C02). Let n ≥1, r ≥2, and let V be a
finite vertex set with |V | ≤n. For every collection S = {Sv : v ∈U} of at most n subsets
Sv ⊆V , each of size |Sv| = r2, greedy frequency covering selects a high-frequency portals (≥r
uncovered sets each) and u residual portals satisfying ar + u ≤n and ur2 ≤n(r −1), whence
the portal set P ′ satisfies
|P ′| ≤a + u ≤2r2 −2r + 1
r3
n =

1 −2r −1
2r2
 2n
r < 2n
r .
(4)
The hypothesis |V | ≤n is necessary: if |V | = 8, n = 2, r = 2, and S = {{1, 2, 3, 4}, {5, 6, 7, 8}},
then a = 0 and u = 2 violate both ur2 ≤n(r −1) (8 ≤2) and |P ′| < 2n/r (2 < 2).
4


--- Page 5 ---
(c) (Exact pairwise Fredman extremality; Lean thm11–thm18, Certs. C03–C04).
For any two
nonempty subsets S1, S2 ⊆[n] with p = |S1 \ S2|, q = |S2 \ S1|, and c = |S1 ∩S2|,
|X(S1, S2)| = pq + (p + q)c + c = |S1| |S2| −c(c −1).
(5)
Moreover, M(2, 2) = 2 <
3
2
 = 3, and for every n ≥3,
M(n, 2) :=
max
S1,S2⊆[n]
S1,S2̸=∅
|X(S1, S2)| =
$
n2 + n + 1
3
%
=
$
n2 + n + 2
3
%
,
lim
n→∞
M(n, 2)
n+1
2

= 2
3, (6)
with 3|X(S1, S2)| ≤n2 + n + 1 holding sharply (exact equality whenever n ≡1 (mod 3)).
Proof. (a) If no block contains F, each of the t blocks contributes at most one bad P-round, totaling
t ≤2t −1. Otherwise let b∗∈[t] be the last block containing an F-round and put f := t −pb∗∈[1, t].
Each block b ̸= b∗contributes at most 1 bad P-round and 0 bad F-rounds (at most t−1 total). Inside
b∗, if f = t then pb∗= 0, contributing 0 bad P-rounds and t bad F-rounds; if 1 ≤f ≤t −1, then b∗
contributes 1 bad P-round and f bad F-rounds, totaling 1 + f ≤t. Hence B ≤(t −1) + t = 2t −1,
attained by (t, . . . , t, 0) for all t ≥1 and by (t, . . . , t, 1) for all t ≥2.
(b) Each of the a greedy portals covers at least r previously uncovered sets in S, leaving u
uncovered sets, so ar + u ≤|S| ≤n. Upon termination of the greedy phase, every vertex x ∈V
belongs to at most r −1 remaining uncovered sets; counting vertex–set incidences using |V | ≤n
yields ur2 ≤|V |(r −1) ≤n(r −1). Multiplying ar + u ≤n by r2 and ur2 ≤n(r −1) by r −1 and
summing gives
(a + u)r3 = (ar3 + ur2) + ur2(r −1) ≤nr2 + n(r −1)2 = (2r2 −2r + 1)n < 2r2n
for all r ≥2 and n ≥1.
(c) A pair (x, y) ∈S1 × S2 belongs to X(S1, S2) if and only if either x = y ∈S1 ∩S2 (c diagonal
pairs, realized by placing x first in π) or x ̸= y and not both x, y ∈S1 ∩S2 (if x, y ∈S1 ∩S2 with
x ̸= y, whichever ranks higher dominates both sets; conversely, if x /∈S2, placing x above y above
all other elements realizes (x, y), and symmetrically if y /∈S1). Subtracting the c(c −1) ordered
distinct pairs in (S1 ∩S2)2 from |S1||S2| = (p + c)(q + c) proves (5).
For the upper bound, set s := p + q, so s + c ≤n. Two elementary AM–GM inequalities give
12pq ≤3s2 and 4(s + 2)c ≤(s + 2)2 + 4c2. Adding 8sc + 4c + 4 to their sum yields
12(pq +sc+c)+4 ≤3s2 +(s2 +4s+4+4c2)+8sc+4c+4 = 4
(s+c)2 +(s+c)+2
 ≤4(n2 +n+2).
Subtracting 4 and dividing by 4 gives the sharp inequality 3(pq + sc + c) ≤n2 + n + 1. Since
n2+n+2 ≡2, 1, 2 (mod 3) is never divisible by 3, ⌊(n2+n+1)/3⌋= ⌊(n2+n+2)/3⌋for every n ∈Z.
For n = 3k+r ≥3 (k ≥1, r ∈{0, 1, 2}), choosing (p, q, c) = (k, k, k), (k, k, k+1), and (k, k+1, k+1)
respectively satisfies p+q+c = n, p+c ≥1, q+c ≥1, and achieves pq+(p+q)c+c = ⌊(n2+n+1)/3⌋
across all three residue classes. Finally, for n = 2, testing all partitions p+q+c ≤2 with p+c, q+c ≥1
gives M(2, 2) = 2.
Remark 2.3 (Scope of Pairwise vs. General-m Maxima Bounds). While Theorem 2.2(c) is a
standalone exact extremal theorem for m = 2 exposing a 1/3 asymptotic slack in the multiset
ceiling, the general-m history cardinality bound in Section 3 relies on Proposition 2.1, which is now
self-contained and formally linked to (2).
Unlike v1—which left Theorem 2.2(b) unused in Section 3—we integrate (4) directly into the
recursion schedule:
Corollary 2.4 (Direct Integration of Theorem 2.2(b): rd = 2κt3
d −1 Feasibility). For every integer
contraction factor κ ≥2 and block parameter td ≥1, let Rd := 2κt3
d ≥4 and set rd := Rd −1 =
2κt3
d −1 ≥3. Then Theorem 2.2(b) guarantees
t3
d · 2r2
d −2rd + 1
r3
d
≤1
κ,
(7)
5


--- Page 6 ---
5
10
15
20
25
Ground-set size n
0
50
100
150
200
250
300
Maximum reachable pairs
(a) Pairwise Fredman Extremality (n ∈[3, 24])
Fredman multiset ceiling (n + 1
2 )
Exact M(n, 2) = ⌊(n2 + n + 1)/3⌋
Exact 1/3 asymptotic slack
2
4
6
8
10
12
Block parameter t
0.00
0.25
0.50
0.75
1.00
1.25
1.50
1.75
2.00
Worst-case bad-round fraction
t = 1: 2/t = 2 vs (2t −1)/t2 = 1
(b) Exact Monotone Bad-Round Fraction
Previous bound 2/t (exceeds 1 at t = 1)
Exact sharp ceiling (2t −1)/t2
Trivial probability ceiling 1
Figure 1: Exact combinatorial sharpenings (Theorem 2.2). (a) Exact pairwise maxima-vector
maximum M(n, 2) = ⌊(n2 + n + 1)/3⌋vs. Fredman’s multiset ceiling
n+1
2
 across n ∈[3, 24],
displaying the exact 1/3 asymptotic slack (Cert. C04). (b) Exact bad-round fraction (2t −1)/t2 vs.
2/t, highlighting the resolution of the t = 1 degeneracy where 2/t = 2 > 1 (Cert. C01).
achieving strict factor-κ vertex contraction across all t2
d child calls with strictly smaller portal
parameter rd = 2κt3
d −1 < 2κt3
d and strictly smaller portal-spoke exact MSF inputs tdr2
dnd < 4κ2t7
dnd
(Lean thm06, Cert. C02).
Proof. Setting R = 2κt3
d = k + 2 (k ≥0) and r = R −1 = k + 1, we have (2r2 −2r + 1)R =
(2k2 +2k +1)(k +2) = 2k3 +6k2 +5k +2 ≤2k3 +6k2 +6k +2 = 2r3. Dividing by 2κr3 yields (7).
We next resolve multigraph parallel edges produced by Borůvka contractions and portal projec-
tions with zero hidden comparison overhead.
Lemma 2.5 (Telescoping Borůvka Parallel-Edge Deduplication; Lean thm09, Cert. C14). Let
G0 = (V0, E0) be an undirected multigraph with n0 non-isolated vertices and m0 = m edges (with
deterministic edge-ID tie-breaking so weights are strictly ordered). Performing an initial parallel-edge
deduplication (deleting self-loops and retaining the unique minimum-weight edge per unordered vertex
pair {u, v} via linear-time radix grouping on [n0] using 0 weight comparisons) followed by kBor
Borůvka phases—each contracting Borůvka components (0 weight comparisons) and deduplicating
newly parallel edges and self-loops—satisfies:
(i) Exact MSF preservation: every discarded self-loop or heavier parallel edge is strictly cycle-heavy
in G0 and excluded from MSF(G0).
(ii) Exact vertex halving and simplicity: the resulting graph G′ = (V ′, E′) is strictly simple (no
self-loops, no parallel edges) with n′ ≤n0/2kBor non-isolated vertices and m′ ≤m edges.
(iii) Telescoping comparison budget: if mj denotes the surviving edge count after phase j (0 ≤j ≤
kBor), deduplication during phase j uses at most mj−1 −mj comparisons, so the cumulative
deduplication cost across initialization and all kBor phases telescopes to
kBor
X
j=0
C(j)
dedup ≤(m0 −m′
0) +
kBor
X
j=1
(m′
j−1 −m′
j) = m −m′ ≤m.
(8)
Combined with ≤2m comparisons per Borůvka minimum-incident-edge scan, all kBor phases
plus full simple-graph deduplication require at most (2kBor + 1)m comparisons.
Proof. Grouping edges by unordered endpoint pair {u, v} ∈
V
2
 uses only vertex indices and 0
edge-weight comparisons. Retaining the minimum of a parallel class of cardinality c ≥1 uses
exactly c −1 edge-weight comparisons and permanently deletes c −1 heavier parallel edges; deleting
self-loops uses 0 comparisons. Because deleted edges never reappear in later phases, the number
of comparisons in phase j is at most the net edge decrease m′
j−1 −m′
j, telescoping directly to (8)
6


--- Page 7 ---
(Lean thm09). Each discarded parallel edge e2 forms a cycle with the retained lighter parallel edge
e1 and internal Borůvka-tree paths (whose edges are lighter than both e1 and e2 by the cut property
of prior Borůvka selections), so e2 /∈MSF(G0).
Lemma 2.6 (Spoke-Walk Cycle Property for Ancestor-Admissible Projected Parallel Edges;
Cert. C15). Suppose two distinct non-spoke edges e1 = (u1, v1) and e2 = (u2, v2) with w(e1) < w(e2)
project onto the same unordered portal pair {p1, p2} (p1 ̸= p2) at depth d ≥2, and suppose both
e1 and e2 are ancestor-admissible at depths 1, . . . , d −1 (so every spoke along the projection paths
ui ⇝p1 and vi ⇝p2 has weight strictly less than w(ei)). Then e2 is strictly cycle-heavy in G and
cannot belong to MSF(G). Similarly, any ancestor-admissible edge projecting to a portal self-loop
p1 = p2 is strictly cycle-heavy and excluded from MSF(G).
Proof. Concatenating the projection paths u2 ⇝p1, p1 ⇝u1, the edge e1 = (u1, v1), v1 ⇝p2,
and p2 ⇝v2 yields a walk in G \ {e2} joining u2 to v2. Every edge on u2 ⇝p1 and p2 ⇝v2
has weight < w(e2), while every edge on p1 ⇝u1, e1, and v1 ⇝p2 has weight ≤w(e1) < w(e2).
Extracting a simple u2–v2 path from this walk places e2 as the unique strictly heaviest edge on a
cycle in G, excluding e2 from MSF(G). The self-loop case p1 = p2 follows identically from the walk
u2 ⇝p1 ⇝v2.
3
Parametric Primitive Interface K, Depth-Consistent Accounting,
and Geometric-Horizon Stability
To make every recursion bound, Borůvka phase count, and master comparison constant 100%
independently verifiable from this manuscript without hiding unproved constants from [8] or [9], we
formalize the exact interface separating self-proved primitives from imported algorithmic parameters.
Definition 3.1 (Parametric Portal-Spoke Primitive Interface K). A portal-spoke certification
instantiation on a simple m-edge, n-vertex root graph G′ (after Lemma 2.5) with depth schedule
(td, rd)d≥1 (rd = 2κt3
d −1, κ ≥2) obeys Parametric Primitive Interface
K = (Λbatch, σL3.3, cSP, αH, σadm, σfail, σest,1, σest,2, cKom)
if every call c at depth d ≥1 on (nc, mc) satisfies:
(K1) Depth-wise edge and vertex invariants: Across all calls at depth d ≥1, P
c at depth d mc =
md ≤m, and by Corollary 2.4, P
c at depth d nc = nd ≤n′/κd−1 (requiring distinct-neighbor
subsets |Sv| = r2
c of |Vc| ≤nc at each depth, guaranteed at d = 1 by Lemma 2.5 and at d ≥2
via simple-neighbor grouping / Lemma 2.6). Calls with mc = 0 require 0 comparisons and are
excluded from nonempty call sums.
(K2) Global batch-ingestion multiplicity Λbatch: The total size of all batches B passed to the
Lemma 3.3 selection primitive across the entire certificate recursion satisfies P
all batches B |B| ≤
Λbatch m, and each batch B uses at most σL3.3 cSP|B| selection-and-partition comparisons plus
at most tdnd spoke-update comparisons at depth d.
(K3) History entropy and error count (Lemma 3.10–Claim 3.12 of [8]): Each nonempty call
c (mc ≥1, nc ≥1) has history cardinality ln |Hc| ≤αHt2
c
√mcnc (grounding the maxima-vector
factor in Proposition 2.1), incurring at most Ec ≤αH
ln 2t2
c
√mcnc +
1 +
2
ln 2
 mc
tc routing errors
(using Theorem 2.2(a)’s (2tc −1)/t2
c < 2/tc).
(K4) Admissibility, sampling, and exact MSF inputs: Successful admissibility tests at depth
d cost at most σadmκ2(d −1)t13/2
d
κ−(d−1)/2√
mn′ comparisons; failed admissibility tests cost
σfaildEc comparisons per call c; Claim 3.12 per-round sampling with directed Komlós verification
costs at most (σest,1t3
d + σest,2t2
d)κ−(d−1)/2√
mn′ comparisons across nonempty calls (mc ≥
1, nc ≥1, so 1 ≤√mcnc holds strictly); and non-rejected exact MSF inputs across depth d
total at most (2t2
d + td + 4κ2t7
d)nd (strictly bounded using r2
d = (2κt3
d −1)2 < 4κ2t6
d).
7


--- Page 8 ---
Table 1: Parametric Primitive Interface K: explicit separation between self-proved primitives (proved
in full in this manuscript and formalized in Lean 4.36.0) and imported algorithmic parameters
from [8, 9].
Component / Parameter
Value in KKPS
Provenance
Verification
Bad-round fraction
(2t −1)/t2 < 2/t
βerr = 2
Self-proved (Thm. 2.2(a))
Lean thm01–04, C01
Portal covering & rd = 2κt3
d −1
(2r2 −2r + 1)/r3
Self-proved (Thm. 2.2(b), Cor. 2.4)
Lean thm05–07, C02
Maxima-vector bound n+m−1
m

Multiset injection
Self-proved (Prop. 2.1)
Cert. C03
Borůvka parallel-edge
deduplication
+1 m (telescoped)
Self-proved (Lem. 2.5)
Lean thm09, C14
Selection-with-partition TSP(N)
cSP = 17
Self-proved (Lem. 3.3)
Lean thm19–26,
C05–06
Batch-ingestion multiplicity
Λbatch
Parametric (≥1)
Interface assumption (Prop. 3.2)
Cert. C13
Lemma 3.3 halving-spine factor
σL3.3 = 8
Imported from [8, Lem. 3.3]
Interface K
History-entropy coeff. αH
2 + 3
√
2
Imported from [8, Lem. 3.10]
Lean thm49
(< 10 ln 2)
Admissibility / sampling coeffs.
32
√
2, 2, (64, 16)
Imported from [8, Lem. 3.11, Cl. 3.12]
Interface K
Directed verification constant
cKom
5
Imported from [9, Thm. 1]
Lean thm38
(K5) Directed tree verification [9]: Answering |Q| directed ancestor–descendant path-maximum
queries on an n′-vertex rooted forest (n′ ≥1, |Q| ≥0) requires at most cKomn′ + n′ log2(1 +
|Q|/n′) comparisons; splitting ≤m undirected outer verification queries at their LCA into
|Q| ≤2m directed queries plus 2m half-path comparisons costs at most 2m+cKomn′+n′ log2(1+
2m/n′).
The canonical KPS–Komlós instantiation KKPS(Λbatch) sets σL3.3 = 8, cSP = 17 (self-proved in
Lemma 3.3), αH = 2 + 3
√
2 (so αH/ ln 2 < 10 and 1 + 2/ ln 2 < 4, Lean thm49), σadm = 32
√
2,
σfail = 2, (σest,1, σest,2) = (64, 16), and cKom = 5 [9, Theorem 1].
Proposition 3.2 (Depth-Inconsistency Obstruction for Global Batch Accounting). Assume only the
per-depth edge bound md ≤m for every depth d ∈{1, . . . , D} (D = Θ(logκ n)). If every call at depth
d executes a batch-selection primitive costing ≥c0mc comparisons on all mc of its incident edges,
then in any execution where md = Ω(m) across D depths, total batch-selection comparisons satisfy
PD
d=1 c0md = Ω(Dm) = ω(m). Consequently, an O(m) comparison bound across all depths holds if
and only if the global batch-ingestion multiplicity Λbatch := m−1 P
all batches B |B| is bounded by an
O(1) constant (for instance, Λbatch = 1 under disjoint single-ingestion batching, or Λbatch = (1−β)−1
under geometric edge shrinkage md ≤βd−1m with β ∈(0, 1)).
Proof. Immediate by summing the per-batch lower bound c0|B| across all batches B: P
B c0|B| =
c0Λbatchm. Taking md = m for 1 ≤d ≤D gives Λbatch = D, which diverges with D = Θ(logκ n)
while satisfying md ≤m at every depth. Conversely, if md ≤βd−1m (β < 1), then P
d≥1 md ≤
(1 −β)−1m.
Next, we sharpen v1’s TPICK(N) ≤23N bound (which required an extra N −1 partition pass
per halving level, giving 24N and 8 · 24 = 192|B|) down to a self-contained, base-case-free 17N
selection-with-partition bound that eliminates the separate partitioning pass completely.
Lemma 3.3 (Base-Case-Free SELECT_PARTITION Bound TSP(N) ≤17N; Lean thm19–thm26,
Certs. C05–C06). Define the deterministic comparison algorithm SELECT_PARTITION(A, k) (1 ≤
k ≤N = |A|) returning the exact three-way partition (L, x∗, R) of A around its k-th smallest element
x∗as follows:
• For 1 ≤N < 550: sort A by top-down merge sort and slice (A[1..k −1], A[k], A[k + 1..N]).
• For N ≥550: divide A into g = ⌊N/5⌋five-tuples plus r = N −5g ≤4 leftover elements. On each
five-tuple, execute the exact 6-comparison decision tree med5Partition (pair (a, b) →a1 ≤b1 and
8


--- Page 9 ---
(c, d) →c1 ≤d1; compare (b1, d1) to exclude the larger winner above the median; pair its partner
with e to obtain u ≤v; compare (y1, v) to exclude the second element above the median; compare
the remaining two candidates) returning (li,1, li,2, mi, ri,1, ri,2) with li,1, li,2 ≤mi ≤ri,1, ri,2.
Recursively call SELECT_PARTITION on {m1, . . . , mg} to obtain (M<, p, M>) around the median-
of-medians p. Partition A around p exploiting the known five-tuple orders: 0 comparisons for the
pivot group; 2 comparisons each for ri,1, ri,2 when mi ∈M< (since li,1, li,2, mi ≤p); 2 comparisons
each for li,1, li,2 when mi ∈M> (since p ≤mi, ri,1, ri,2); and r ≤4 comparisons for leftovers,
costing at most 2(g −1) + r ≤2g + 2 comparisons. Recurse on the appropriate side (L or R) and
concatenate the untouched side directly.
Then SELECT_PARTITION(A, k) uses at most 17N comparisons for every N ≥1. Consequently,
in Interface KKPS (σL3.3 = 8), Lemma 3.3 batch selection requires at most 8 · 17|B| = 136|B|
comparisons per batch (saving 56|B| over v1’s 192|B|).
Proof. The 6-comparison med5Partition circuit is formally verified for all (a, b, c, d, e) ∈N5 in
Lean thm19–thm20 (order invariants and sum conservation, zero Classical.choice) and exhaus-
tively over all 5! = 120 permutations in Cert. C05. For base cases N < 550 < 210, the worst-case
merge-sort recurrence M(N) = M(⌊N/2⌋) + M(⌈N/2⌉) + N −1 satisfies M(N) ≤10N ≤17N
(Lean thm23–thm24). For N ≥550, at least 3⌈g/2⌉elements are guaranteed on each side of p, leaving
a recursive subproblem of size at most N −3⌈g/2⌉≤⌊7N/10⌋+3 (Lean thm21). By strong induction
(Lean thm22, thm25),
TSP(N) ≤6g + (2g + 2) + 17g + 17
⌊7N/10⌋+ 3
 = 25⌊N/5⌋+ 17⌊7N/10⌋+ 53 ≤17N
holds for all N ≥550, completing the proof for every N ≥1. Because SELECT_PARTITION returns
the exact partition (L, x∗, R) directly, no separate (N −1)-comparison partitioning pass is incurred
in Lemma 3.3, reducing the per-batch constant from 8 · 24 = 192 to 8 · 17 = 136 (Lean thm26).
Combining Interface K with Cauchy–Schwarz P
c at depth d
√mcnc ≤√mdnd ≤
√
mn′/κ(d−1)/2
and the non-isolated root bound n′ ≤2m =⇒nd ≤n′/κd−1 ≤
√
2mn′/κd−1 (Lean thm10), the
total edge budget (1) at KKPS obeys the explicit zero-O(·) inequality
|F| + |U(F)| +
ℓ
X
i=1
|Ei| ≤m
X
d≥1
8
td
+
√
mn′

√
2 + 20
X
d≥1
t2
d
κ(d−1)/2 +
√
2
X
d≥1
4κ2t7
d + 2t2
d + td
κd−1

, (9)
while the total non-MSF comparisons inside the certificate recursion (excluding mc = 0 calls, which
take 0 comparisons) obey
Ccert ≤

136 Λbatch +
X
d≥1
8d
td

m + Ccomp
√
mn′,
(10)
where
Ccomp := 32
√
2 κ2 X
d≥1
(d −1)t13/2
d
κ(d−1)/2
+ 20
X
d≥1
dt2
d
κ(d−1)/2 +
X
d≥1
64t3
d + 16t2
d +
√
2 td
κ(d−1)/2
.
(11)
Theorem 3.4 (Polylogarithmic Factorial Blowup vs. Sharp Geometric-Horizon Stability).
(a) (Factorial blowup of polynomial schedules; Lean thm32, Cert. C07). For any polynomial schedule
td = γdp, convergence of P
d≥1 d/td requires p ≥3 among integers. At the KPS parameters
(p, κ) = (3, 4) (td = γd3, rd = 8t3
d), the dominant MSF and successful-admissibility series obey
the exact rational lower bounds
X
d≥1
d21
4d−1 > 1.5473 × 1017 (peak d = 15),
X
d≥1
(d −1)d19.5
2d−1
> 5.6623 × 1022 (peak d = 30).
(12)
9


--- Page 10 ---
0
5
10
15
20
25
30
35
40
Recursion depth d
10−4
100
104
108
1012
1016
1020
1024
Dimensionless per-depth term (log scale)
(a) Factorial Polylog Blowup vs. Normalized Geometric Decay
KPS d3 adm.: (d −1)d19.5/2d −1 (peak d = 30)
KPS d3 MSF: d21/4d −1 (peak d = 15)
v2 geom. adm. ratio (d −1)qd −1
adm
v2 geom. MSF ratio qd −1
msf  (sum (1 −qmsf)−1 = 1.263)
0
10
20
30
40
50
60
70
Vertex contraction factor κ
1.0
1.1
1.2
1.3
1.4
1.5
1.6
1.7
1.8
1.9
Geometric growth ratio ρ
(b) Exact Geometric-Horizon Stability Phase Diagram
MSF-only boundary ρ = κ1/7
Sharp joint boundary ρ = κ1/13
Jointly stable region 1 < ρ < κ1/13
v2 optimal (25, 81/64)
v1 point (32, 13/10)
v2 θ = 1/2 sq. (36, 64/49)
Figure 2: Polylogarithmic factorial blowup vs. geometric-horizon stability (Theorem 3.4).
(a)
Dimensionless per-depth recursion terms across d ∈[1, 40]: KPS cubic terms surge past 1016
(MSF) and 1021 (admissibility), whereas our v2 perfect-square schedule (κ, ρ) = (25, 81/64) decays
geometrically with dimensionless MSF factor (1−qmsf)−1 = 1.263. (b) Exact stability phase diagram
showing the sharp critical curve ρ = κ1/13 vs. the MSF-only boundary ρ = κ1/7 (Cert. C08).
(b) (Sharp joint stability domain 1 < ρ < κ1/13; Lean thm27, Cert. C08). For the geometric-horizon
schedule td = ⌈γρd−1⌉(γ ∈Z≥1, ρ > 1) and rd = 2κt3
d −1 (κ ∈Z≥2), all recursion series
in (9)–(11) converge simultaneously if and only if
1 < ρ < κ1/13,
(13)
where the admissibility ratio qadm := ρ13/2/√κ < 1 strictly implies the MSF ratio qmsf :=
ρ7/κ < 1 and qj := ρj/√κ < 1 (j = 1, 2, 3).
(c) (Exact algebraic closed forms with sharp qadm numerator; Lean thm28–thm31). Writing γ+ :=
γ + 1 so that γρd−1 ≤td ≤γ+ρd−1 for all d ≥1, every series in (9)–(11) obeys an exact
algebraic closed-form upper bound:
X
d≥1
8
td
≤
8ρ
γ(ρ −1),
X
d≥1
8d
td
≤
8ρ2
γ(ρ −1)2 ,
X
d≥1
t7
d
κd−1 ≤
γ7
+
1 −qmsf
,
X
d≥1
(d −1)t13/2
d
κ(d−1)/2
≤γ13/2
+
qadm
(1 −qadm)2 .
(14)
Whenever (κ, ρ, γ+) are rational squares (κ = τ 2, ρ = σ2, γ+ = s2), qadm = σ13/τ ∈Q,
γ13/2
+
= s13 ∈Z, and every closed form in (14) is strictly rational without irrational square
roots.
Proof. (a) Convergence of P
d≥1 d1−p = ζ(p −1) requires p > 2, hence p ≥3 for integers. The
60-term exact rational partial sum for P d21/4d−1 and the 100-term exact integer-root partial
sum (⌊106√
d⌋/106 ≤
√
d) for P(d −1)d19.5/2d−1 are certified in Cert. C07; the individual peaks
1521/414 > 1016 and 292 · 3039/258 > 1042 are checked directly in Lean thm32.
(b) Since γρd−1 ≤td ≤γ+ρd−1 and ρ > 1, the series in (9)–(11) converge simultaneously if and
only if ρ−1 < 1, ρ3/√κ < 1, ρ7/κ < 1, and ρ13/2/√κ < 1. For ρ > 1, ρ13 < κ implies ρ7 < ρ13/ρ6 < κ
and ρ6 < ρ13 < κ (Lean thm27), so 1 < ρ < κ1/13 is both necessary and sufficient.
(c) Because ρd−1 ≥1, γρd−1 ≤⌈γρd−1⌉< γρd−1 + 1 ≤(γ + 1)ρd−1 = γ+ρd−1. Substituting into
P
d≥1 qd−1 = (1 −q)−1, P
d≥1 dqd−1 = (1 −q)−2, and P
d≥1(d −1)qd−1 = q/(1 −q)2 (finite partial
sums proved identically in Lean thm28–thm31) yields (14).
10


--- Page 11 ---
4
Certified Global Comparison Optimization, Universal Lower
Bounds, and Multi-Depth Verification
Given (9)–(11) with closed-form constants Cε and Ccomp, executing kjoint
Bor
:= max(kedge, kcomp)
Borůvka phases with telescoping parallel-edge deduplication (Lemma 2.5) reduces the non-isolated
vertex count to n′ ≤2m/2kjoint
Bor . Choosing
kedge :=
&
log2
 
2C2
ε
(θ −ε)2
!'
,
kcomp :=
&
log2
 
2C2
comp
δ2
tail
!'
(15)
simultaneously enforces Cε
√
mn′ ≤(θ −ε)m (so total recursive edge mass obeys P
i mi ≤θm)
and Ccomp
√
mn′ ≤δtailm. Adding outer directed Komlós verification of U(F) on G′ (at most
2 + 2(cKom + kjoint
Bor + 1)/2kjoint
Bor comparisons per edge by Interface (K5)), the per-level comparison
constant is
B(Λbatch) := 2kjoint
Bor + 1 + 136 Λbatch +
8ρ2
γ(ρ −1)2 + 2 + 2(5 + kjoint
Bor + 1)
2kjoint
Bor
+ δtail,
(16)
and the general rational contraction recurrence (Lean thm47–thm48) yields T ∗(m, n)
≤
KMST(Λbatch) m where KMST(Λbatch) := B(Λbatch)/(1 −θ).
Theorem 4.1 (Certified Perfect-Square Schedules and Parametric Master Comparison Bound).
Under Parametric Primitive Interface KKPS(Λbatch) (Definition 3.1):
(a) (Consistent θ = 1/2 compression ratio vs. KPS [8]; Lean thm50, Certs. C07–C08). At θ = 1/2,
the KPS cubic baseline (ε = 1/8, κ = 4, γ = 128) satisfies CKPS
1/8
> 7.8820 × 1033 and kKPS
Bor ≥
230 (even at its tightened γ = 77, C1/8 > 2.2475 × 1032 and kBor ≥219). By contrast, at
(1/2, 7/16, 32, 13/10, 80), Cgeom
7/16 < 1.6491 × 1017 and kedge = 124, giving a directly printed-
consistent compression ratio 7.8820 × 1033/1.6491 × 1017 > 4.7795 × 1016 > 4.779 × 1016 (exact
ratio > 4.7828 × 1016).
(b) (Borůvka-multiplier optimal perfect-square schedule; Lean thm33, thm35, thm40, Cert. C10).
At the perfect-square schedule (θ, ε, κ, ρ, γ, δtail) = (1/8, 17/160, 25, 81/64, 360, 1) (where κ = 52,
ρ = (9/8)2, γ + 1 = 192), all series sums are strictly rational (qmsf ≈0.2081, qadm ≈0.9247,
P 8/td ≤9/85 < 17/160), yielding kedge = kcomp = kjoint = 156 and
kedge
1 −θ = 156
7/8 = 1248
7
= 178.2857 · · · < 179
(17)
(strictly improving v1’s 248 by 69.71 and the θ = 1/4 refutation point’s 188 by 9.71).
(c) (Primary KMST-optimal perfect-square schedule; Lean thm33–thm34, thm36–thm39, thm48,
Cert. C09). At the perfect-square schedule (θ, ε, κ, ρ, γ, δtail) = (1/10, 7/80, 25, 81/64, 440, 1)
(where κ = 52, ρ = (9/8)2, γ + 1 = 212), we certify P 8/td ≤81/935 < 7/80, Cε < 1.4483 ×
1022 (kedge = 161), Ccomp < 7.1304 × 1023 (kcomp = 160 ≤161), failed-admissibility linear
term 6561/15895 < 0.4128 < 1/2, and outer Komlós overhead 334/2161 < 10−45. Therefore
B(Λbatch) < 326.5 + 136 Λbatch, and for all m-edge multigraphs without isolated vertices,
T ∗(m, n) ≤3265 + 1360 Λbatch
9
m =
362.7 + 151.1 Λbatch
 m.
(18)
In particular, under single-ingestion batching (Λbatch = 1),
T ∗(m, n) ≤4625
9
m = 513.8 m < 514 m,
(19)
cutting v1’s 944m by 45.6% while explicitly budgeting +1m for telescoping Borůvka deduplication.
11


--- Page 12 ---
(d) (Multigraph deduplication and concrete multi-depth d = 1, 2, 3 graph certificates; Certs. C14–
C16). Exact integer executions verify Lemma 2.5 on heavy parallel multigraphs (n ∈{16, 32, 64},
up to m0 = 1208 multiedges, 100% exact MSF preservation and Cdedup ≤m0), concrete 3-
depth portal-spoke recursion with Lemma 2.6 on n ∈{128, 192, 256} (r = 2, pruning 785,
1182, and 1581 cycle-heavy edges across depths d = 1, 2, 3 with 100% exact MSF preserva-
tion and Theorem 2.2(b) satisfied at every depth), and canonical cycle-support filtering on
K8, K12, K16, K20, K6,6, K8,8, K12,12 (53.6%–90.0% single-pass elimination).
Proof. Every rational inequality in parts (a)–(c) is verified in exact Q (zero floats) in Certs. C07–
C10, with the core stability, error-budget, kedge = 161, kcomp = 160, outer Komlós, and master-
recurrence steps formally machine-checked in Lean thm33–thm40 and thm48.
Specifically, at
(1/10, 7/80, 25, 81/64, 440, 1), √κ = 5, √ρ = 9/8, and √γ+ = 21 are exact integers/rationals,
so qmsf = 914/(25 · 814) and qadm = 913/(5 · 813) are exact fractions. Applying the general rational
contraction recurrence (Lean thm48) at θ = 1/10 (1 −θ = 9/10) to B(Λbatch) < 326.5 + 136Λbatch
yields (18)–(19). Part (d) is verified by exact integer executions in Certs. C14–C16.
We now prove that our perfect-square schedules in Theorem 4.1(b)–(c) are not merely heuristic
grid points: they sit within 1.23%–1.41% of the provable continuous global infimum over the entire
6-parameter feasible domain.
Theorem 4.2 (Universal Continuous Global Lower Bounds and Optimality Sandwiches). Consider
the entire 6-parameter continuous closed-form feasible domain
Ω:=
(θ, ε, κ, ρ, γ, δtail) : 0 < ε < θ < 1, κ > 1, 1 < ρ < κ1/13, γ+ >
8ρ
ε(ρ−1), δtail > 0
	,
which contains every geometric-horizon schedule satisfying either the closed-form error budget
8ρ
γ(ρ−1) ≤ε or even the exact discrete ceiling sum P
d≥1 8/⌈γρd−1⌉≤ε (since ⌈γρd−1⌉< γ+ρd−1
implies
8ρ
γ+(ρ−1) < ε). Under Interface KKPS(Λbatch) with closed-form upper bound Cε from (9)
and (14):
(a) (Separable AM–GM phase lower bound; Lean thm41–thm45, Cert. C12). For every point in Ω,
kedge > A0 + 16 log2
1
θ

,
A0 := 96 + 2 log2
 
3333
2626 · 77
!
−14 log2 7 > 105.9012.
(20)
(b) (Universal Borůvka-multiplier and master-constant sandwiches; Lean thm46, Cert. C12). For
every point in Ω,
175.8044 < inf
Ω
kedge
1 −θ ≤1248
7
= 178.2857 . . .
(relative gap 1.41%),
(21)
507.6002 < inf
ΩKMST(Λbatch = 1) ≤4625
9
= 513.8888 · · · < 514
(relative gap 1.23%). (22)
Proof. (a) Retaining only the dominant MSF term in (9) and (14) gives
Cε > 4
√
2 κ2γ7
+
1 −ρ7/κ > 4
√
2 κ2

8ρ
ε(ρ −1)
7
= 4
√
2 · 87 · κ2(ρ/(ρ −1))7
ε7
.
Because 1 < ρ < κ1/13, writing u := κ−1/13 ∈(0, 1) gives ρ/(ρ −1) = (1 −ρ−1)−1 > (1 −u)−1, so
κ2(ρ/(ρ −1))7 > u−26(1 −u)−7. By weighted AM–GM (proved constructively for all p, q, a, b ∈N in
Lean thm42 and thm44), u26(1−u)7 ≤262677/3333, hence κ2(ρ/(ρ−1))7 > ΦLB := 3333/(2626 ·77) >
2.5466 × 107. Independently, by weighted AM–GM (Lean thm43), ε7(θ −ε) ≤(77/88)θ8 for all
ε ∈(0, θ). Substituting both lower bounds into 2kedge ≥2C2
ε/(θ −ε)2 yields
2kedge > 2 · 32 · 814 · Φ2
LB ·
 
88
77θ8
!2
= 296 Φ2
LB
714 θ16 .
12


--- Page 13 ---
Table 2: Zero-O(·) cross-schedule audit (Certs. C07, C09–C11) under Λbatch = 1. KPS rows are
exact 60-term rational lower bounds; geometric rows are exact rational upper bounds. Rows marked
(v1) use v1’s 24N selection+partition (192m), no qadm numerator, and no deduplication; (v2) uses
Lemma 3.3 (136m), sharp qadm numerator, and +1m telescoping deduplication.
Schedule (model)
θ
ε
κ
ρ
γ
Cε
kedge
kedge
1−θ
KMST(1)
KPS d3 baseline [8]
1/2
1/8
4
—
128
> 7.882 × 1033
≥230
≥460
—
KPS d3 tight γ
1/2
1/8
4
—
77
> 2.247 × 1032
≥219
≥438
—
v1 refuted point (v1)
1/2
7/16
32
13/10
80
< 1.649 × 1017
124
248.00
937.76∗
Refutation point (v1)
1/4
3/16
32
13/10
185
< 5.550 × 1019
141
188.00
663.75∗
κ = 64 point (v1)
1/2
7/16
64
13/10
80
< 5.877 × 1017
128
256.00
905.76∗
v1 point (v2)
1/2
7/16
32
13/10
80
< 1.649 × 1017
124
248.00
827.76
Refutation point (v2)
1/4
3/16
32
13/10
185
< 5.550 × 1019
141
188.00
590.42
v2 θ = 1/2 sq. (v2)
1/2
7/16
36
64/49
80
< 2.046 × 1017
125
250.00
811.64
v2 Borůvka opt. (sq.)
1/8
17/160
25
81/64
360
< 3.568 × 1021
156
178.29
517.15
v2 primary opt. (sq.)
1/10
7/80
25
81/64
440
< 1.449 × 1022
161
178.89
513.79
Thm. 4.2 univ. LB
all (θ, ε, κ, ρ, γ, δtail) ∈Ω
—
—
> 175.80
> 507.60
∗Exact rational evaluation in Cert. C11; v1 rounded 169/90 < 2, Komlós < 3, and kjoint = 137, reporting 944 (672 for
refutation).
Taking log2 gives (20) (exact rational verification of A0 > 105.9012 in Cert. C12 and Lean thm45).
(b) For any constants A, c > 0, set b := c/ ln 2 and f(θ) := A+c log2(1/θ)
1−θ
= A−b ln θ
1−θ
on θ ∈(0, 1).
Differentiating gives f′(θ) =
A −b h(θ)
/(1 −θ)2, where h(θ) := θ−1 −1 + ln θ. Since h′(θ) =
−(1 −θ)/θ2 < 0 on (0, 1), limθ→0+ h(θ) = +∞, and h(1) = 0, f attains a unique global minimum at
the unique root θ∗∈(0, 1) of h(θ∗) = A/b, with exact minimum value f(θ∗) = b/θ∗= c/(θ∗ln 2).
Because h is strictly decreasing, any rational θu ∈(0, 1) obeying h(θu) < A/b certifies θ∗< θu and
hence infθ∈(0,1) f(θ) > c/(θu ln 2).
• For kedge/(1 −θ): (A, c) = (A0, 16). Exact rational atanh-series evaluation (Cert. C12) certifies
h(1313/10000) < A0 ln 2/16, proving θ∗< 0.1313 and infΩkedge/(1 −θ) > 16/(0.1313 ln 2) >
175.8044 (Lean thm46).
• For KMST(Λbatch = 1): since kjoint
Bor ≥kedge, B(1) > 2kedge+1+136+2 = (2A0+139)+32 log2(1/θ)
(dropping the strictly positive failed-admissibility, outer-Komlós residual, and δtail terms). Exact
rational evaluation (Cert. C12) certifies h(9095/100000) < (2A0 + 139) ln 2/32, proving θ∗<
0.09095 and infΩKMST(1) > 32/(0.09095 ln 2) > 507.6002 (Lean thm46).
Combining these universal lower bounds with Theorem 4.1(b)–(c) establishes (21)–(22).
Remark 4.3 (Exact Discrete Ceiling Series vs. Closed-Form Objective). Theorem 4.2 bounds the
closed-form certified objective Cε using td ≤γ+ρd−1. Even if one evaluates the exact discrete ceiling
series P
d≥1⌈γρd−1⌉7/κd−1 ≥γ7/(1 −qmsf), replacing γ7
+ by γ7 = (γ+ −1)7 reduces kedge by at most
14 log2(γ+/(γ+ −1)) < 0.05 phases whenever γ ≥400, leaving both optimality sandwiches intact to
within < 0.1%.
Remark 4.4 (Scope of Decision-Tree Bound and Pointer-Machine Translation). Equations (18)–(19)
bound edge-weight comparisons T ∗(m, n) conditional on Parametric Primitive Interface KKPS(Λbatch),
with zero hidden asymptotic factors inside the derivation. Translating T ∗(m, n) to uniform de-
terministic pointer-machine running time via Pettie and Ramachandran [10] multiplies by their
table-lookup overhead, which remains O(1) independently of (m, n).
5
Formal Verification Architecture and Lean 4.36.0 Trust Boundary
Unlike v1 (which hosted verification code externally), this v2 deposit bundles all formal and
computational verification artifacts directly inside the record:
• Layer 1 — Pure Init-Only Lean 4.36.0 Kernel (lean/DeterministicMSTHorizonV2.lean):
Fifty publicly audited theorems (thm01–thm50) compiled with lean -DwarningAsError=true
13


--- Page 14 ---
0.0
0.1
0.2
0.3
0.4
0.5
0.6
Target edge-contraction factor θ
500
600
700
800
900
1000
Master constant KMST
(a) Global Master Constant KMST(θ) (Λbatch = 1)
Feasible v2 curve (κ = 25, ρ = 81/64)
Theorem 4 universal lower bound (all κ, ρ, ε)
v2 primary opt. θ = 1/10 ( ≤514m)
Helium point θ = 1/4 (672m in v1)
v1 refuted point θ = 1/2 (944m)
0.0
0.1
0.2
0.3
0.4
0.5
0.6
Target edge-contraction factor θ
180
200
220
240
260
280
300
kedge/(1 −θ)
(b) Effective Borůvka Multiplier kedge/(1 −θ)
Feasible v2 curve (κ = 25, ρ = 81/64)
Theorem 4 universal lower bound ( > 175.80)
v2 Borůvka opt. θ = 1/8 (178.29)
Helium point θ = 1/4 (188.00)
v1 refuted point θ = 1/2 (248.00)
Figure 3: Global optimization landscape and universal continuous lower-bound sandwiches (Theo-
rem 4.2, Cert. C12). (a) Master comparison constant KMST(θ) (Λbatch = 1) showing v1’s refuted
θ = 1/2 (944m), the θ = 1/4 refutation (672m in v1), our v2 perfect-square optimum θ = 1/10
(≤514m), and the universal lower bound (> 507.60m, 1.23% gap). (b) Effective Borůvka multiplier
kedge/(1 −θ) sandwiched inside (175.80, 178.29] (1.41% gap).
(exit code 0, 0 warnings, 0 external imports), audited via #print axioms into data/lean_axioms_
audit.txt with zero sorryAx, zero Classical.choice, and zero Lean.ofReduceBool.
• Layer 2 — Zero-Float Exact-Z/Q Verifier (src/verify_mst_horizon_v2.py):
Pure
standard-library Python verifier strictly enforcing AST_AUDIT = (0, 0, 0) (zero float liter-
als/calls, zero true-division or power operators, zero floating-point math or limit_denominator),
emitting 18 SHA-256 certificates (C01.json–C18.json) indexed in data/certificates/
MANIFEST.json (SHA-256 5c63492a92b0b0026285118e03338f6aac9222da505c6d51393ce3adc
c1ab27b) and data/verification_report.json.
• Layer 3 — Adversarial Test Suite (tests/test_mst_horizon_v2.py): Sixty-two adver-
sarial pytest checks passing with pytest -W error (zero warnings, zero skips), including live
comparison-counted SELECT_PARTITION runs, multigraph deduplication stress tests, counterex-
amples for missing |V | ≤n, Spoke-Walk Cycle gadgets, and cryptographic manifest verification.
References
[1] Otakar Borůvka. O jistém problému minimálním. Práce Moravské přírodovědecké společnosti,
3(3):37–58, 1926.
[2] Bernard Chazelle. A minimum spanning tree algorithm with inverse-Ackermann type complexity.
Journal of the ACM, 47(6):1028–1047, 2000.
[3] Michael L. Fredman. How good is the information theory bound in sorting?
Theoretical
Computer Science, 1(4):355–361, 1976.
[4] Michael L. Fredman. New bounds on the complexity of the shortest path problem. SIAM
Journal on Computing, 5(1):83–89, 1976.
[5] Michael L. Fredman and Robert Endre Tarjan. Fibonacci heaps and their uses in improved
network optimization algorithms. Journal of the ACM, 34(3):596–615, 1987.
[6] Ronald L. Graham, Andrew C. Yao, and F. Frances Yao. Information bounds are weak in the
shortest distance problem. Journal of the ACM, 27(3):428–444, 1980.
[7] David R. Karger, Philip N. Klein, and Robert E. Tarjan. A randomized linear-time algorithm
to find minimum spanning trees. Journal of the ACM, 42(2):321–328, 1995.
14


--- Page 15 ---
1.0
1.5
2.0
2.5
3.0
3.5
4.0
4.5
5.0
Global batch-ingestion multiplicity Λbatch
400
600
800
1000
1200
1400
Certified master constant KMST
Λbatch = 1: ≤514m
(a) Parametric Master Constant KMST(Λbatch)
v1 selection+partition (23N + N = 24N, αsel = 192)
v2 SELECT_PARTITION (cSP = 17, αsel = 136)
Linear savings 62.2 Λbatch m
1
2
3
4
Certificate recursion depth d
0
50
100
150
200
250
Active vertex count nd
(b) Multi-Depth Portal-Spoke Contraction (d = 1, 2, 3, r = 2)
n = 128 (m = 1024, 785 cycle-pruned)
n = 192 (m = 1536, 1182 cycle-pruned)
n = 256 (m = 2048, 1581 cycle-pruned)
Figure
4:
(a)
Parametric
Interface
K
sensitivity
KMST(Λbatch)
comparing
v2’s
17N
SELECT_PARTITION (αsel = 136) against v1’s 24N selection+partition (αsel = 192) across Λbatch ∈
[1, 5] (Cert. C13). (b) Concrete multi-depth (d = 1, 2, 3) portal-spoke vertex contraction and Spoke-
Walk Cycle pruning on graphs n ∈{128, 192, 256} with r = 2 (Cert. C15).
[8] Sanjeev Khanna, Aaron Putterman, and Junkai Song. A deterministic linear time algorithm
for minimum spanning tree. Technical Report TR26-339 (also arXiv:2611.31187), Electronic
Colloquium on Computational Complexity (ECCC), November 2026.
[9] János Komlós. Linear verification for spanning trees. Combinatorica, 5(1):57–65, 1985.
[10] Seth Pettie and Vijaya Ramachandran. An optimal minimum spanning tree algorithm. Journal
of the ACM, 49(1):16–34, 2002.
[11] Andrew Chi-Chih Yao. An O(|E| log log |V |) algorithm for finding minimum spanning trees.
Information Processing Letters, 4(1):21–23, 1975.
15


--- Page 16 ---
Table
3:
Lean
4.36.0
Trust
Boundary
and
Multi-Layer
Verification
Matrix
(ARR-2026-7WEDP8EYRW9CEBB0, v2).
Claim / Component
Exact Scope Verified
Layer 1 (Lean
4.36)
Layer 2/3
(Python/pytest)
Thm. 2.2(a): 2t −1 bad
rounds
Universal over all t ≥1 & monotone lists
thm01–04
C01, test_09–14
Thm. 2.2(b) & Cor. 2.4
Portal bound + rd = 2κt3
d −1 + |V | ≤n
witness
thm05–07
C02, test_15–16
Lem. 2.5: Borůvka dedup
Exact halving + telescoping
P
(mj−1 −mj) ≤m0
thm08–10
C14, test_51–52
Prop. 2.1 & Thm. 2.2(c)
Exact pairwise M(n, 2), sharp
3|X| ≤n2 + n + 1; Prop. 2.1 in prose
thm11–18
C03–04, test_17–20
Lem. 3.3: TSP(N) ≤17N
6-cmp med5Partition (all N5), merge sort
< 550, strong ind. all N
thm19–26
C05–06, test_21–27
Thm. 3.4: Blowup &
stability
ρ13 < κ ⇒ρ7, ρ4 < κ; exact finite series; peak
lower bounds
thm27–32
C07–08, test_29–33
Thm. 4.1: Perfect-sq.
schedules
Exact stability, error/fail budgets, kedge = 161,
kcomp = 160, KMST(1) ≤514
thm33–40,
47–50
C09–11, C13, C15–17
Thm. 4.2: Univ. lower
bounds
Constructive general weighted AM–GM
(∀p, q, a, b ∈N), ΦLB, A0, θu certs; calculus
monotonicity of h(θ) in prose
thm41–46
C12, test_43–49
Interface K algorithms
Correctness of KPS Alg. 1 [8], Komlós [9],
Pettie–Ramachandran [10]
Imported
(Def. 3.1)
End-to-end tests
C14–16
16
