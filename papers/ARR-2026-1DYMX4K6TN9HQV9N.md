# Machine-Checked Graph-Level Cut-LP Duality, Pell-Convergent Denominator Optimality, and Graph-Linked Exact-Rational Certificates for Better-Than-3 Primal-Dual 2ECSS

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1DYMX4K6TN9HQV9N/](https://airr.science/papers/ARR-2026-1DYMX4K6TN9HQV9N/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1DYMX4K6TN9HQV9N/ARR-2026-1DYMX4K6TN9HQV9N-v2.pdf](https://airr.science/papers/ARR-2026-1DYMX4K6TN9HQV9N/ARR-2026-1DYMX4K6TN9HQV9N-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1DYMX4K6TN9HQV9N` (`v2`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** 2ECSS, primal-dual method, approximation algorithms, cut LP relaxation, survivable network design, Lean 4 formal verification, exact rational certificates
- **AIRR-RATING-1.4 Screening:** 5.13/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261dymx4k6tn9hqv9n.v2](https://n2t.net/ark:/77985/a1arr20261dymx4k6tn9hqv9n.v2)

## How to Cite

> Lluis Eriksson (2026). Machine-Checked Graph-Level Cut-LP Duality, Pell-Convergent Denominator Optimality, and Graph-Linked Exact-Rational Certificates for Better-Than-3 Primal-Dual 2ECSS. AIRR.SCIENCE, ARR-2026-1DYMX4K6TN9HQV9N (v2). https://airr.science/papers/ARR-2026-1DYMX4K6TN9HQV9N/

```bibtex
@article{arr_2026_1dymx4k6tn9hqv9n,
  author  = {Lluis Eriksson},
  title   = {{Machine-Checked Graph-Level Cut-LP Duality, Pell-Convergent Denominator Optimality, and Graph-Linked Exact-Rational Certificates for Better-Than-3 Primal-Dual 2ECSS}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1DYMX4K6TN9HQV9N (v2)},
  url     = {https://airr.science/papers/ARR-2026-1DYMX4K6TN9HQV9N/},
}
```

## Abstract

Upgrades ARR-2026-1DYMX4K6TN9HQV9N v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/TwoECSSPrimalDualV2.lean, 68/68 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_2ecss_primal_dual_v2.py, pytest -W error).

## Full Text

--- Page 1 ---
AIRR.SCIENCE · ARR-2026-1DYMX4K6TN9HQV9N v2 · arr:version:7fd0d43f-1c60-40cd-9fc0-54a5e5cbab50
Machine-Checked Graph-Level Cut-LP Duality,
Pell-Convergent Denominator Optimality, and
Graph-Linked Exact-Rational Certificates for
Better-Than-3 Primal-Dual 2ECSS
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
13 December 2026
Abstract
Danciu and Ibrahimpur [2] recently broke the longstanding primal-dual 3-approximation
barrier for the minimum-cost 2-edge-connected spanning subgraph (2ECSS) problem, attaining
approximation ratio
√
3+1 ≈2.73205 in a single primal-dual phase relative to the natural Cut-LP
relaxation by growing dual variables of leaves and isolated supernodes at rate 1 and nontrivial
connected components at rate β = (
√
3−1)/2. This v2 release provides a self-contained algorithmic
specification, a genuine graph- and forest-level pure Init-only Lean 4.36.0 formalization, an
all-k Pell-convergent denominator-optimality theory, a graph-linked exact-rational certificate
architecture (PRIMAL-DUAL-2ECSS-CERT-2.0), and separating empirical benchmarks up to n = 54
vertices.
First, in lean/TwoECSSPrimalDualV2.lean (zero external imports, lean -DwarningAsE
rror=true exit 0, 60 publicly audited theorems, 123 total constructive declarations, 11 zero-
axiom theorems, zero sorryAx, zero Classical.choice, zero Lean.ofReduceBool; full scope
delineated in the Trust Boundary, Table 1), we formalize: (i) finite multigraphs, proper cuts,
cut-incidence Fubini double counting P
e∈F ℓe = P
S |F ∩δ(S)|yS, genuine two-stage Cut-LP
weak duality Dual(y, z) ≤P
e∈F (ℓe −ze) ≤c(F), complementary slackness optimality, and a
sound executable dual-feasibility checker; (ii) inductive finite rooted trees and forests, Euler’s
formula |V (H)| = |E(H)|+κ(H), the Handshaking Lemma, the leaf lower bound |L| ≥2|C|, exact
potential descent of Φ(H) = |VH| + κ(H) from 2n to 2 under cross-component merges and k ≥2
cycle contractions (T ≤2n−2), and direct linkage into Lemma 3.4 and end-to-end c(F) ≤α OPT
via an explicit Thm12AugmentationHyp interface; and (iii) irrationality of
√
3 by infinite descent,
exact rational-domain optimality (α −1)2 ≥3 + 1/b2 over Q ∩[0, 1/2], and an all-k SL2(Z)
Pell-convergent duality theorem proving that every even-indexed (lower) convergent c2k and its
paired odd-indexed (upper) convergent c2k+1 =
1
2(1+c2k) yield the exact same minimum-excess
ratio α(c2k) = α(c2k+1) = ak/bk with (ak −bk)2 −3b2
k = 1, while c2k strictly halves denominator
bit-complexity (q2k+1 = 2(q2k + p2k) > 2q2k for all k ≥1).
Second, we present the complete Steps (S1)–(S6) of the exact-Q primal-dual solver—including
the exact ze tree-edge slack update preserving ℓe −ze = ce, deterministic smallest-index
tie-breaking, 2-cycle parallel-edge contraction, and reverse-delete—implemented in zero-float
Python (src/verify_2ecss_primal_dual_v2.py, AST_AUDIT = (0, 0, 0)). We upgrade the
verifier to PRIMAL-DUAL-2ECSS-CERT-2.0, eliminating v1’s unlinked Mode 4 traces by replaying
(Ht, VHt, EHt, It, Ct, Lt, yt, zt, payt, earnt) directly from the graph at every step and auditing exact
equality with Mode 1 totals across 24 canonical certificates and 90/90 adversarial pytest checks.
Third, we construct and formally analyze explicit parameterized separating families (Sk, simple
Ssimp
k
, simple primal-cost separating Pk, and near-tight Tk, n = 6–54): on Sk and Ssimp
k
, BCS20
(β = 0) reaches 3 −4/k (breaching
√
3 + 1 for all k ≥15 and hitting 71/25 = 2.840 at n = 50)
while β = 15/41 achieves 2.240; on Pk, every convergent β ∈[1/3, 1/2] reduces primal solution
cost from 48k to 25k + 56 (up to 40.6% cheaper at n = 50, ratio 1.032 vs. 1.778).
1

--- Page 2 ---
Contents
1
Introduction, Problem Formulation, and Version 2 Revision Notice
2
1.1
Contributions of Version 2 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
3
1.2
Version 2 Revision and Erratum Notice
. . . . . . . . . . . . . . . . . . . . . . . . .
3
2
Genuine Graph- and Forest-Level Lean 4.36.0 Kernel
4
2.1
Part I: Finite-Multigraph Cut-LP Weak Duality (Theorems 1–15) . . . . . . . . . . .
4
2.2
Part II: Inductive Rooted Trees, Forests, |L| ≥2|C|, and Lemma 3.1 Descent (Theorems
16–31) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
5
2.3
Part III: Explicit Theorem 1.2 Interface, Lemma 3.4, and End-to-End Approximation
(Theorems 32–41) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
6
3
Complete Self-Contained Exact-Q Primal-Dual Algorithm
6
4
Rational-Domain Optimality and All-k Pell-Convergent Duality
8
5
Graph-Linked Certificate Verifier (PRIMAL-DUAL-2ECSS-CERT-2.0)
8
6
Separating, Near-Tight, and Scaling Benchmark Atlas
10
6.1
Explicit Parameterized Benchmark Families . . . . . . . . . . . . . . . . . . . . . . .
10
6.2
Empirical Separation, Scaling, Bit-Length, and 90-Check Adversarial Audit . . . . .
10
7
Scope, Limitations, and Conclusion
11
A Verbatim Core Lean 4.36.0 Definitions and Theorem Signatures
12
1
Introduction, Problem Formulation, and Version 2 Revision
Notice
In the minimum-cost 2-edge-connected spanning subgraph (2ECSS) problem, we are given a 2-
edge-connected undirected multigraph G = (V, E) with n = |V | ≥2 vertices and nonnegative
rational edge costs c : E →Q≥0, and seek a minimum-cost edge subset F ⊆E such that (V, F)
is connected and bridgeless (every proper nonempty cut ∅̸= S ⊊V satisfies |F ∩δ(S)| ≥2).
Whereas 2-approximations are known via rooted 2-arborescences [7] and iterative rounding [6], all
primal-dual algorithms—including Frederickson–JáJá [4], Williamson–Goemans–Mihail–Vazirani [8],
and Beyer–Chimani–Spoerhase (BCS20) [1]—had stalled at approximation factor 3.
Danciu and Ibrahimpur [2] broke the primal-dual 3-barrier in a single phase relative to the
natural Cut-LP relaxation:
min
X
e∈E
cexe
s.t.
X
e∈δ(S)
xe ≥2 ∀∅̸= S ⊊V,
0 ≤xe ≤1 ∀e ∈E,
(1)
whose LP dual maximizes
Dual(y, z) := 2
X
S∈supp(y)
yS −
X
e∈E
ze
s.t.
yS ≥0, ze ≥0, ℓe −ze ≤ce ∀e ∈E,
(2)
where supp(y) := {∅̸= S ⊊V : yS > 0} is the finite sparse support of the cut dual y, and the dual
cut load on every edge e ∈E is explicitly defined as
ℓe :=
X
S∈supp(y)
e∈δ(S)
yS.
(3)
Here Constraint (3b) is ℓe −ze ≤ce for every e ∈E. By growing yVv at rate 1 for every leaf or
isolated supernode v ∈L ∪I of the contracted forest H = (VH, EH), growing yVC at rate β ∈[0, 1/2]
2

--- Page 3 ---
for every nontrivial connected component C ∈C whenever H is disconnected (κ(H) ≥2), and
maintaining exact tree-edge slacks ze on e ∈EH, Danciu and Ibrahimpur [2] prove the single-phase
guarantee
c(F) ≤α(β) Dual(y, z) ≤α(β) OPT,
α(β) := max
n
2 + 2β, 2 +
1
1 + β
o
,
(4)
uniquely minimized over [0, 1/2] at the irrational rate β∗= (
√
3 −1)/2 with α(β∗) =
√
3 + 1 ≈
2.7320508.
1.1
Contributions of Version 2
Because β∗= (
√
3 −1)/2 is irrational, exact-arithmetic implementations must instantiate rational
rates β ∈Q ∩(0, 1/2) to eliminate floating-point drift in tight-edge selection, cycle contraction, and
Constraint (3b) verification. This v2 paper makes four self-contained contributions:
1. Genuine Graph- and Forest-Level Lean 4.36.0 Kernel (§2, Appendix A): We construct
a 60-theorem pure Init-only Lean 4.36.0 development (lean/TwoECSSPrimalDualV2.lean, zero
external imports, zero warnings, 11 zero-axiom theorems, zero sorryAx, zero Classical.choice,
zero Lean.ofReduceBool) formalizing finite multigraph Cut-LP weak duality via Fubini cut-
incidence double counting, complementary slackness, a sound executable dual checker, inductive
finite trees and forests (Euler’s formula, Handshaking, |L| ≥2|C|, exact merge/contraction
potential descent 2n →2), Lemma 3.4 linked directly to inductive forests through an explicit
Thm12AugmentationHyp trust boundary, and end-to-end c(F) ≤α OPT.
2. Rational-Domain Optimality and All-k Pell-Convergent Duality (§4): Proving
√
3 /∈Q
inside pure Init Lean 4, we establish exact rational-domain optimality (a−b)2 ≥3b2 +1 for every
β ∈Q ∩[0, 1/2] and prove that the even (lower) convergents c2k and odd (upper) convergents
c2k+1 =
1
2(1+c2k) of [0; 2, 1] form exact iso-approximation pairs (α(c2k) = α(c2k+1) = ak/bk) hitting
the minimum Pell excess (ak −bk)2 −3b2
k = 1 for every k ≥0, while c2k strictly halves denominator
complexity (q2k+1 = 2(q2k + p2k) > 2q2k for k ≥1).
3. Self-Contained Exact-Q Algorithm & Graph-Linked PRIMAL-DUAL-2ECSS-CERT-2.0 (§3,
§5): We specify Steps (S1)–(S6) completely (including the exact ze tree-edge slack update,
tie-breaking, 2-cycle contraction, and reverse-delete), implement them with zero floating-point
operations (AST_AUDIT = (0, 0, 0)), and rebuild Mode 4 to verify full graph-linked execution
provenance against (G, c, F, y, z), verified by 24 canonical certificates and 90/90 adversarial pytest
checks.
4. Explicit Separating, Near-Tight, and Scaling Benchmark Atlas (§6): We construct four
parameterized families (Sk, simple Ssimp
k
, simple primal-cost separating Pk, and near-tight Tk,
n = 6–54), prove all-k analytical separation theorems in Lean 4.36.0, demonstrate both dual-ratio
separation (2.840 vs. 2.240) and strict primal-cost separation (48k vs. 25k + 56, up to 40.6%
cheaper), and empirically validate even-vs.-odd convergent bit-length savings.
1.2
Version 2 Revision and Erratum Notice
Version 1 (arr:version:6fa1c470-1594-4579-b484-305bb03fc96c) received two major-revision
referee audits identifying four substantive deficiencies and four minor exposition slips. Version 2
(arr:version:7fd0d43f-1c60-40cd-9fc0-54a5e5cbab50) resolves every item completely:
• MO #1 & MO #2 (Lean 4 Graph/Forest Scope & Omitted Signatures): Version 1’s 18-theorem
Lean file modeled only scalar/list arithmetic and overclaimed cut_lp_weak_duality_list as
Cut-LP weak duality without graphs, cuts, or forests. Version 2 replaces it with a 60-theorem
graph- and forest-level formalization proving genuine multigraph cut-incidence double counting,
Cut-LP weak duality, inductive forest combinatorics (|L| ≥2|C|, merge/contraction descent
2n →2), prints core Lean 4.36.0 definitions and signatures verbatim in Appendix A, and states
an explicit Trust Boundary (Table 1).
3

--- Page 4 ---
• MO #3 (Unlinked Mode 4 Traces & Mode 1/2 Wording): Version 1’s Mode 4 accepted stan-
dalone unlinked numeric traces. Version 2’s PRIMAL-DUAL-2ECSS-CERT-2.0 Mode 4 embeds
(G, c, β, F, y, z, trace), replays every contraction Ht and dual (yt, zt) from scratch, enforces
|VHt| ≥2, ∆t, payt, earnt ≥0, terminal Φ(HT ) = 2, and checks exact equality with Mode 1
totals; Mode 1 restricts yS > 0 to sparse supp(y), and Mode 2 verifies 2EC of H ∪A and
minimality of A relative to H.
• MO #4 (Algorithm Omissions & Non-Discriminating Benchmarks): Section 3 gives the complete
self-contained Steps (S1)–(S6) including the ze update rule; Section 6 adds four parameterized
separating, near-tight, and scaling families up to n = 54 where β > 0 strictly beats BCS20 (β = 0)
in both certified dual ratio and primal solution cost, with explicit OVH CPU specs and rational
bit-length measurements.
• Minor Exposition Fixes: ℓe is defined in Eq. (3) before any theorem; the connected-tree step
(κ = 1) explicitly notes invocation of Theorem 1.2 at effective β = 0; Figure 1(b) uses exact ticks
β2k and distinguishes even (lower) vs. odd (upper) convergents; β4 = 4/11 (α = 41/15) is included
in both Lean 4.36.0 (Theorem 54) and Table 2; rational-domain optimality over Q ∩[0, 1/2]
replaces v1’s overclaimed real optimality; and all verified artifacts are bundled directly inside the
v2 archive.
2
Genuine Graph- and Forest-Level Lean 4.36.0 Kernel
The entire formal kernel resides in lean/TwoECSSPrimalDualV2.lean (SHA-256 3e6030e75a0bdb5
6947a3d46c2ec9b57694b979e8c9ac22e3164c75115ac97dc), compiling under Lean 4.36.0 [3] with
lean -DwarningAsError=true (zero external imports, zero warnings, exit 0). Every one of its 60
public theorems is mechanically audited via #print axioms into data/lean_axioms_audit.txt (11
theorems depend on no axioms at all; the remaining 49 depend only on [propext, Quot.sound];
strictly 0 sorryAx, 0 Classical.choice, 0 Lean.ofReduceBool).
2.1
Part I: Finite-Multigraph Cut-LP Weak Duality (Theorems 1–15)
We represent an n-vertex finite multigraph edge as structure MEdge (n :
Nat) where u :
Fin
n; v :
Fin n; cost :
Int (supporting parallel edges natively), a cut as abbrev Cut (n :
Nat) := Fin n -> Bool, cut-incidence as inCut S e := S e.u != S e.v, a sparse dual table as
y :
List (CutDual n), and an annotated edge list encoding F ⊆E together with edge slacks ze
as E : List (SelEdge n) where each entry carries inF : Bool, edge :
MEdge n, and z :
Int.
Theorem 2.1 (Genuine Finite-Multigraph Cut-LP Weak Duality and Complementary Slackness;
Lean Thms. 7–15). Let n ∈N, let E be any finite multigraph edge list annotated with subgraph
indicator F ⊆E and slacks ze ∈Z, and let y = {(Sj, ySj)} be any finite sparse dual list with edge
load ℓe = P
j:e∈δ(Sj) ySj and Dual(y, z) = 2 P
j ySj −P
e∈E ze.
(a) (Cut-Incidence Fubini Double Counting, cut_incidence_double_counting):
P
e∈F ℓe =
P
j |F ∩δ(Sj)| ySj.
(b) (Two-Stage Cut-LP Weak Duality, cut_lp_weak_duality_graph): If ySj ≥0 and |F ∩δ(Sj)| ≥
2 for every (Sj, ySj) ∈y, ze ≥0 for every e ∈E, and ℓe −ze ≤ce for every e ∈E, then
2
X
j
ySj −
X
e∈E
ze ≤
X
e∈F
(ℓe −ze) ≤
X
e∈F
ce.
(c) (Complementary Slackness Tightness, cut_lp_complementary_slackness_exact): If |F ∩
δ(Sj)| = 2 for all j, ze = 0 for all e ∈E \ F, and ℓe −ze = ce for all e ∈F, then Dual(y, z) =
c(F).
(d) (Verified Checker Soundness, checkCutLPFeasible_sound): If the executable boolean predicate
checkCutLPFeasible y E evaluates to true, then Dual(y, z) ≤c(F).
4

--- Page 5 ---
Table 1: Lean 4.36.0 Trust Boundary for TwoECSSPrimalDualV2.lean (60 public audited theorems,
27 private lemmas, 36 constructive types/defs, 0 external imports, 0 sorryAx, 0 Classical.choice,
0 Lean.ofReduceBool).
Part / Scope
Verified / Modeled
Objects
Exact Trust Status
Part I (Thms. 1–15)
Finite multigraphs MEdge n,
Cut n, inCut, edgeLoad,
SelEdge n, Fubini double
counting, Cut-LP weak
duality, complementary
slackness, executable checker
checkCutLPFeasible.
Proved unconditionally in pure Init
Lean 4.36.0 for all n, all finite multigraphs E, all
F ⊆E, and all sparse duals (y, z) (cleared over
Z).
Part II (Thms. 16–31)
Inductive rooted trees RTree,
forests Forest, Euler formula,
Handshaking, |L| ≥2|C|,
mergeTrees, ForestStep,
ForestTrace, Lemma 3.1
(T ≤2n −2).
Proved unconditionally by structural
induction on RTree, Forest, and ForestTrace.
Cycle contractions are parameterized by cycle
order k ≥2 and vertex-count drop
|V (t′)| + (k −1) = |V (t)|.
Part III (Thms. 32–41)
Thm12AugmentationHyp,
Lemma 3.4 (disconnected &
connected), leaf
ze-cancellation, step dual
feasibility, telescoping,
end-to-end b · c(F) ≤a · c(F ∗).
Proved conditionally on
Thm12AugmentationHyp (explicit Lean predicate
encoding [2, Thm. 1.2]). General-forest induction
proving [2, Thm. 1.2] for arbitrary graphs is not
formalized in Lean; concrete instances are
independently audited in exact Q by Mode 2.
Part IV (Thms. 42–57)
√
3 /∈Q, exact
rational-domain optimality
(a −b)2 ≥3b2 + 1 over
Q ∩[0, 1/2], all-k SL2(Z) Pell
identity, even/odd iso-ratio
pairing, denominator
dominance, k = 1–5
evaluations (incl. β = 4/11).
Proved unconditionally for all k ∈N and all
rationals β = p/q ∈Q ∩[0, 1/2] (real-analysis
optimality over R is outside zero-import Init
scope).
Part V (Thms. 58–60)
Closed-form separation
inequalities for Sk (k ≥3,
BCS20 breach k ≥15) and Pk
(k ≥3).
Proved unconditionally for the closed-form
cost/dual formulas; concrete graph execution on
n = 6–54 is independently certified by
PRIMAL-DUAL-2ECSS-CERT-2.0 Mode 4 (external
Python verifier, not extracted from Lean).
2.2
Part II: Inductive Rooted Trees, Forests, |L| ≥2|C|, and Lemma 3.1 Descent
(Theorems 16–31)
We model finite acyclic connected components directly as the inductive type inductive RTree |
node :
List RTree -> RTree and finite forests as abbrev Forest := List RTree. Undirected
leaves treeLeaves distinguish isolated roots (0 leaves), degree-1 roots (1 + nonRootLeaves(c)), and
degree-≥2 roots (P
i nonRootLeaves(ci)).
Theorem 2.2 (Finite Forest Combinatorics and Contraction Potential Descent; Lean Thms. 17–31).
For every finite rooted tree T and every finite forest H = [T1, . . . , Tκ]:
(a) (Euler & Handshaking, rtree_euler_edges, rtree_handshaking, forest_euler_component
s): |V (T)| = |E(T)| + 1, P
v∈T degT (v) = 2|E(T)|, and |V (H)| = |E(H)| + κ(H).
(b) (Leaf Lower Bound & Partitions, forest_leaves_ge_two_nontrivial, Thms. 23–26):
|I(H)| + |C(H)| = κ(H), |I(H)| + 2|C(H)| ≤|V (H)|, |L(H)| + |I(H)| ≤|V (H)|, and |L(H)| ≥
2|C(H)|. Moreover, if κ(H) = 1 and |V (H)| ≥2, then |I(H)| = 0, |C(H)| = 1, and |L(H)| ≥2
(Thm. 31).
(c) (Lemma 3.1 Potential Descent, initForest_potential_and_counts, forest_merge_poten
5

--- Page 6 ---
tial_drop, forest_contraction_potential_drop, forest_termination_step_bound):
Defining Φ(H) := |V (H)| + κ(H), the initial forest H0 = initForest(n) satisfies Φ(H0) = 2n.
Every cross-component edge merge preserves |V (H)| and lowers κ(H) and Φ(H) by 1; every
k-node cycle contraction (k ≥2) preserves κ(H) and lowers |V (H)| and Φ(H) by k −1 ≥1.
Hence any execution trace ForestTrace (initForest n) [.node []] T terminating at the
single-supernode forest (Φ = 2) obeys T + 2 ≤2n, i.e., T ≤2n −2.
2.3
Part III: Explicit Theorem 1.2 Interface, Lemma 3.4, and End-to-End Ap-
proximation (Theorems 32–41)
Let Thm12AugmentationHyp F p q payCleared denote the denominator-cleared form of Danciu–
Ibrahimpur’s Theorem 1.2 [2] on a finite forest F at β = p/q ∈[0, 1/2]:
X
v∈L∪I
a(v) + β
X
C∈C
a(C) ≤2(1 + β)

|L| + 2|I| +
|C|
1 + β −2

.
(5)
Theorem 34 (lemma34_disconnected_from_forest) consumes any inductive F : Forest and
Thm12AugmentationHyp, discharges |L|
≥
2|C| directly from Theorem 2.2(b), and proves
b · payCleared ≤a · earnCleared whenever α = a/b dominates both branches 2 + 2β and 2 +
1
1+β.
Remark 2.3 (Connected-Tree Regime κ(H) = 1). When κ(H) = 1 and |VH| ≥2, the unique
component C ∈C spans the entire vertex set (VC = V ), which is not a proper cut and therefore
does not grow a dual variable (effective component growth rate βeff = 0). Invoking Eq. (5) at β = 0
with |I| = 0 and |C| = 1 yields P
v∈L a(v) ≤2(|L| + 1 −2) = 2|L| −2, while dual earning rate is |L|.
Theorem 35–37 prove b(2|L| −2) ≤a|L| directly for every α = a/b ≥2, and confirm that any α
dominating 2 + 2β (β ≥0) automatically satisfies α ≥2.
Finally, Theorem 41 (end_to_end_ratio_via_weak_duality) composes finite-multigraph Cut-
LP weak duality (Theorem 2.1(b)) with list telescoping (Theorem 40) to certify b · c(F) ≤a ·
Dual(y, z) ≤a · c(F ∗) against every 2-edge-connected spanning subgraph F ∗of G.
3
Complete Self-Contained Exact-Q Primal-Dual Algorithm
To make this manuscript 100% self-contained and auditable, we specify the complete deterministic
exact-Q primal-dual 2ECSS algorithm ([2], instantiated at any rational β = p/q ∈Q ∩[0, 1/2]) as
implemented in src/verify_2ecss_primal_dual_v2.py.
Definition 3.1 (Exact-Q Non-Uniform Primal-Dual 2ECSS Algorithm: Steps (S1)–(S6)). Given a
2-edge-connected multigraph G = (V, E) with V = {0, . . . , n −1}, indexed edges E = (e0, . . . , em−1)
where ei = (ui, vi, ci) (ui ̸= vi, ci ∈Q≥0), and rational rate β ∈Q ∩[0, 1/2]:
(S1) Initialization.
Set the supernode partition VH0 := {{0}, . . . , {n −1}} (supernode IDs sn[v] := v), forest
tree-edge map EH0 := ∅, selected edge list FH := [ ], sparse cut dual yS := 0 for all proper
cuts S, edge slacks ze := 0, and edge loads ℓe := 0 for all e ∈E. Set t := 0.
(S2) Forest Decomposition and Growth Rates.
While |VHt| ≥2: decompose the contracted forest Ht = (VHt, EHt) into connected com-
ponents Kt (κt := |Kt|), isolated supernodes It := {u ∈VHt : degHt(u) = 0}, nontrivial
components Ct := {C ∈Kt : |C| ≥2}, and leaves Lt := {u ∈VHt : degHt(u) = 1}. For every
edge e = (u, v, ce) ∈E with supernode endpoints (su, sv) = (sn[u], sn[v]), define its exact
rational dual growth rate rt(e) := 0 if su = sv, and otherwise
rt(e) := 1su∈Lt∪It + 1sv∈Lt∪It + 1κt≥2, comp(su)̸=comp(sv) · β
1|comp(su)|≥2 + 1|comp(sv)|≥2
.
(S3) Exact Step Size and Deterministic Tie-Breaking.
Let Ecand(Ht) := {e ∈E \ FH : su ̸= sv and rt(e) > 0}. (Since G is 2-edge-connected and
6

--- Page 7 ---
|VHt| ≥2, every isolated supernode or leaf u ∈Lt ∪It has |δG(Vu) \ EHt| ≥1, so Ecand(Ht)
is always nonempty for all β ∈[0, 1/2].) Compute in exact Q:
∆t :=
min
e∈Ecand(Ht)
ce −(ℓe −ze)
rt(e)
,
and select the unique tight edge et ∈arg mine∈Ecand(Ht)
ce−(ℓe−ze)
rt(e)
with smallest edge index
i ∈{0, . . . , m −1}.
(S4) Dual Variable and Exact ze Slack Update.
If ∆t > 0:
(i) For every u ∈Lt ∪It, update yVu ←yVu + ∆t.
(ii) If κt ≥2 and β > 0, for every nontrivial component C ∈Ct, update yVC ←yVC + β∆t,
where VC := S
u∈C Vu.
(iii) For every edge e ∈E with su ̸= sv, update ℓe ←ℓe + rt(e)∆t.
(iv) Exact ze tree-edge slack rule: For every tree edge e ∈EHt with supernode
endpoints (su, sv), let dLt(e) := |{su, sv} ∩Lt| ∈{0, 1, 2} be its number of leaf
endpoints in Ht, and update
ze ←ze + dLt(e) ∆t.
Edges e /∈EHt (unselected edges and previously contracted edges inside supernodes)
have ze unchanged.
(S5) Primal Edge Addition and k-Cycle Contraction.
Append et to FH. Let (su, sv) be its supernode endpoints in Ht:
• Cross-component merge (comp(su) ̸= comp(sv)): insert et into EH; |VH| is unchanged
and κ(H) drops by 1.
• Cycle contraction (comp(su) = comp(sv)): compute the unique tree path P between su
and sv in Ht (note: if et is parallel to an existing bridge e0 ∈EHt, P is the single edge
e0 forming a 2-cycle of k = 2 supernodes). Contract all k = |V (P)| ≥2 supernodes on P
into a single supernode labeled by min V (P), and delete all edges of P from EH; κ(H) is
unchanged and |VH| drops by k −1 ≥1.
Increment t ←t + 1 and return to (S2).
(S6) Deterministic Reverse-Delete.
Upon reaching |VHT | = 1 (Φ(HT ) = 2), initialize F := FH. Scan the edges of FH =
(e0, . . . , eT−1) in exact reverse insertion order j = T −1, T −2, . . . , 0: delete ej from F if
and only if (V, F \ {ej}) remains 2-edge-connected. Return (F, y, z).
Proposition 3.2 (Dual Feasibility, Exact Complementary Slackness, and Leaf Earning Cancellation).
Throughout Steps (S1)–(S6), every edge e ∈E maintains ℓe −ze ≤ce; every edge e ∈FH (hence
every e ∈F) satisfies exact complementary slackness ℓe −ze = ce; the dual objective grows at exact
Lemma 3.3 rate
earnt =
(|Lt| + 2|It| + 2β|Ct|
∆t,
κt ≥2,
|Lt| ∆t,
κt = 1,
and defining At := F \ FHt (edges of F inserted at or after step t), At is an inclusion-minimal
2-edge-connected augmentation of Ht with exact per-step payment payt = ∆t
P
v∈Lt∪It at(v) +
1κt≥2β P
C∈Ct at(C)
 summing to PT−1
t=0 payt = c(F) and PT−1
t=0 earnt = Dual(y, z).
Proof. At step t, an edge e ∈E \ FHt has ze = 0 and increases ℓe by rt(e)∆t ≤ce −ℓe by (S3),
preserving ℓe −ze ≤ce (Theorem 39a in Lean). A tree edge e ∈EHt lies strictly inside one component
C ∈Ct, so it crosses no component cut VC and crosses exactly dLt(e) leaf cuts Vu (u ∈Lt); thus ℓe
and ze both increase by dLt(e)∆t, preserving ℓe −ze = ce identically (Theorem 39b). Once contracted
inside a supernode, neither ℓe nor ze changes again. Summing dLt(e) over e ∈EHt equals |Lt| because
each leaf has degree 1 in Ht, giving ∆Dual = ∆t(2|It| + (2|Lt| −|Lt|) + 1κt≥22β|Ct|) (Theorem 38).
On the primal side, for any e ∈F ∩EHt, its +dLt(e)∆t contribution to ℓe cancels identically against
7

--- Page 8 ---
its −dLt(e)∆t contribution to −ze, while contracted edges in F ∩(FHt \ EHt) cross no cuts at step t;
hence only At = F \ FHt contributes to P
e∈F ∆(ℓe −ze) = payt. Finally, reverse-delete (S6) tests
edges of At before any edge of FHt, so every surviving e ∈At was indispensable even with all of FHt
present, making At inclusion-minimal relative to Ht.
4
Rational-Domain Optimality and All-k Pell-Convergent Duality
Because zero-import Init Lean 4 contains no real-number construction, we formulate and prove
exact optimality directly over the rational domain Q ∩[0, 1/2] and establish the complete algebraic
structure of the continued fraction (
√
3 −1)/2 = [0; 2, 1, 2, 1, . . . ] = [0; 2, 1] [5].
Theorem 4.1 (Rational-Domain Optimality and All-k SL2(Z) Pell-Convergent Duality; Lean
Thms. 43–57). Define the even-indexed (lower) convergents c2k = p2k/q2k of (
√
3 −1)/2 = [0; 2, 1]
recursively by (p0, q0) = (0, 1) and (p2(k+1), q2(k+1)) = (p2k + q2k, 2p2k + 3q2k) (via the unimodu-
lar matrix
 1 1
2 3
 ∈SL2(Z)), the paired odd-indexed (upper) convergents c2k+1 = p2k+1/q2k+1 :=
q2k
2(p2k+q2k) =
1
2(1+c2k), and ak := 3q2k + 2p2k, bk := q2k + p2k. Then:
(a) (Irrationality & Exact Rational Lower Bound, sqrt3_irrational_no_int_sol, rational_str
ict_excess_over_sqrt3_plus_1): No integers q > 0, m ∈Z satisfy 3q2 = m2. Consequently,
for every rational β = p/q ∈Q ∩[0, 1/2] and every rational α = a/b dominating both branches
(α ≥2 + 2β and α ≥2 + (1 + β)−1), the cleared squared excess over
√
3 + 1 satisfies
(a −b)2 ≥3b2 + 1,
i.e.,
(α −1)2 −3 ≥
1
b2 > 0.
(b) (All-k Minimum Pell Excess, convergent_pell_identity_all_k): For every k ∈N, the
invariant q2
2k −2p2kq2k −2p2
2k = 1 holds identically, whence (ak −bk)2 = 3b2
k + 1: every
convergent attains the exact minimum possible integer Pell excess +1 (matching part (a) with
equality).
(c) (All-k Even/Odd Iso-Approximation Pairing, convergent_even_odd_iso_ratio_all_k): For
every k ∈N, both c2k and c2k+1 attain the exact same approximation ratio α(c2k) = α(c2k+1) =
ak/bk (hitting equality on branch 2 + (1 + β)−1 at c2k and on branch 2 + 2β at c2k+1), and
α(c2(k+1)) < α(c2k) strictly (Thm. 52).
(d) (Denominator Optimality of Even Convergents, convergent_even_strictly_smaller_den
om_all_k): For every k ≥1, q2k+1 = 2(q2k + p2k) > 2q2k (and q1 = 2q0 at k = 0). Thus the
even-indexed lower convergents c2k strictly dominate their iso-approximation odd partners c2k+1
by more than a factor of 2 in exact rational denominator size.
Table 2: Exact even-indexed (lower) vs. paired odd-indexed (upper) continued-fraction convergents
of (
√
3 −1)/2 = [0; 2, 1], machine-checked in Lean 4.36.0 (Thms. 46, 47, 49–57, explicitly including
β4 = 4/11) and Mode 3 certificates.
k
Even c2k
Odd c2k+1
Shared αk = ak/bk
Decimal αk
Pell Excess b−2
k
Gap αk −(
√
3 + 1)
0
0 (0/1)
1/2
3 (3/1)
3.000000
1
2.68 × 10−1
1
1/3
3/8
11/4
2.750000
1/16
1.79 × 10−2
2
4/11
11/30
41/15
2.733333
1/225
1.28 × 10−3
3
15/41
41/112
153/56
2.732143
1/3136
9.20 × 10−5
4
56/153
153/418
571/209
2.732057
1/43681
6.61 × 10−6
5
209/571
571/1560
2131/780
2.732051
1/608400
4.74 × 10−7
6
780/2131
2131/5822
7953/2911
2.732051
1/8473921
3.41 × 10−8
5
Graph-Linked Certificate Verifier (PRIMAL-DUAL-2ECSS-CERT-2.0)
Our pure-stdlib solver and independent verifier reside in src/verify_2ecss_primal_dual_v2.py
(SHA-256 62b2ffafc55b9ea2b72c2917c8966aae571152a14ef1fd1c10306bfd4d83e1e9), passing a
8

--- Page 9 ---
0.0
0.1
0.2
0.3
0.4
0.5
Component dual growth rate β ∈[0, 1/2]
2.70
2.75
2.80
2.85
2.90
2.95
3.00
Certified approximation ratio α(β)
iso-ratio pair (1/3, 3/8)
α = 11/4
(a) Ratio Tradeoff & Even/Odd Iso-Approximation Pairs
2 + 2β
2 + (1 + β)−1
α(β) = max(⋅)
BCS20 barrier (3)
(β * , α * ) = (
√3 −1
2
, √3 + 1)
β0 = 0
β2 = 1
3
β4 = 4
11
β6 = 15
41
β8 = 56
153
β10 = 209
571
β12 = 780
2131
Even-indexed (lower) convergents β2k of (√3 −1)/2
10−7
10−6
10−5
10−4
10−3
10−2
10−1
100
Approximation gap / Pell excess (log scale)
2.68e-01
1.79e-02
1.28e-03
9.20e-05
6.61e-06
4.74e-07
3.41e-08
(b) Exponential Convergence (×(2 + √3)−1 per step)
Gap α(β2k) −(√3 + 1)
Exact Pell excess b−2
k
Figure 1: (a) Exact non-uniform ratio tradeoff α(β) = max{2 + 2β, 2 + (1 + β)−1} over [0, 1/2],
displaying horizontal iso-ratio tie-lines pairing even convergents c2k with odd convergents c2k+1 =
1
2(1+c2k). (b) Exponential decay of α(β2k)−(
√
3+1) and exact Pell excess b−2
k
across the even-indexed
(lower) convergents β2k ∈{0, 1/3, 4/11, 15/41, 56/153, 209/571, 780/2131} (fixing v1’s x-axis tick
labels).
self-enforced zero-float AST audit AST_AUDIT = (0, 0, 0) (zero float literals, zero float() calls,
zero floating-point module imports; timings use exact integer nanoseconds via time.perf_counter_
ns()). The JSON parser rejects floats, booleans in numeric slots, non-finite constants, non-string
keys, tuples, unreduced fractions, denominator-1 strings, leading zeros, and "-0".
Definition 5.1 (Four PRIMAL-DUAL-2ECSS-CERT-2.0 Verification Modes). 1. Mode 1 (primal_d
ual_2ecss_solution_exact_v2): Verifies exact 2-edge-connectivity and strict inclusion-
minimality of (V, F) (removing any single edge of F creates a bridge or disconnects V ); verifies
yS > 0 for every proper nonempty cut S ∈supp(y) stored in the sparse dual dictionary (no
duplicates); verifies ze ≥0 for all e ∈E; recomputes ℓe from scratch via Eq. (3); checks
Constraint (3b) ℓe −ze ≤ce on every e ∈E and exact complementary slackness ℓe −ze = ce on
every e ∈F; and certifies weak duality Dual(y, z) ≤c(F) and c(F) ≤α(β) Dual(y, z).
2. Mode 2 (thm12_minimal_augmentation_exact_v2): Verifies acyclicity of forest H via union-
find; extracts exact (L, I, C, κ); verifies 2-edge-connectivity of H∪A and strict inclusion-minimality
of A relative to H (for every e ∈A, (H ∪A) \ {e} is not 2-edge-connected; A itself need not
be connected); enforces effective β = 0 when κ = 1; and recomputes both sides of Theorem 1.2
Eq. (5) in exact Q.
3. Mode 3 (nonuniform_beta_ratio_optimality_exact_v2): Certifies interior β ∈(0, 1/2) ∩Q,
exact branches 2 + 2β and 2 + (1 + β)−1, α(β) < 3, exact Pell excess (α −1)2 −3 > 0, and for
convergent pairs (c2k, c2k+1), exact iso-approximation α(c2k) = α(c2k+1) and strict denominator
dominance q2k+1 > 2q2k.
4. Mode 4 (primal_dual_graph_linked_trace_exact_v2): Completely eliminates v1’s unlinked
numeric traces. Every Mode 4 certificate embeds (n, E, β, F, y, z, trace). The verifier runs Mode 1
on (n, E, β, F, y, z) and independently replays Steps (S2)–(S5) from (n, E) using only the recorded
chosen_edge at each step t = 0, . . . , T −1:
• Verifies pre-termination |VHt| ≥2, ∆t ≥0, payt ≥0, earnt ≥0, and exact equality of declared
(VHt, EHt, κt, Lt, It, Ct, Φt) with the replayed forest Ht;
• Verifies ∆t exactly tightens chosen_edge without violating dual feasibility on any edge e ∈E;
• Recomputes payt from At = F \ FHt on Ht and earnt from Lemma 3.3, enforcing payt ≤
α(β) earnt and strict descent Φt+1 < Φt with T ≤2n −2;
• Verifies terminal state |VHT | = 1, κT = 1, Φ(HT ) = 2, exact equality of replayed cumulative
duals (yreplay, zreplay) = (y, z), F ⊆FH, and exact telescoped totals P
t payt = c(F) and
P
t earnt = Dual(y, z).
9

--- Page 10 ---
6
Separating, Near-Tight, and Scaling Benchmark Atlas
All experiments, Lean builds, and pytest runs were executed on an OVH dedicated Linux compute
node (AMD Ryzen 7 5800X 8-core/16-thread x86_64, 128 GB ECC RAM, Linux 6.8.0, Python 3.12.3,
Lean 4.36.0) and logged verbatim in data/verification_report.json (SHA-256 81840967f5040
c648a8b227d4224be000da2ea6c6a94dca9168ba79aa7af1ee1).
6.1
Explicit Parameterized Benchmark Families
To resolve v1’s non-discriminating tiny-graph limitation, we construct four explicit parameterized
families (n = 10–54) alongside the four legacy v1 multigraphs (n = 6–9):
1. Dual-Separating Multigraph Family Sk (k ≥3, n = 2k, m = 4k −4): Vertices {ui, vi}k−1
i=0 ;
k bridge edges (ui, vi) of cost 0, k parallel closing edges (ui, vi) of cost 2, and the complete
bipartite graph K2,k−2 on {u0, u1} × {u2, . . . , uk−1} of cost 2. After k zero-step iterations forming
k disjoint K2 components, at β = 0 all 3k −4 cost-2 edges tighten simultaneously at ∆= 1,
yielding c(F0) = 6k −8, Dual0 = 2k, and ratio 3 −4/k. At any β > 0, the cross-component edges
K2,k−2 have rate 2 + 2β > 2 and tighten first at ∆1 = (1 + β)−1, contracting {ui} into a hub;
the remaining star leaves then tighten the parallel closing edges at ∆2 =
2β
1+β, raising the dual to
Dualβ = 2(1+2β)
1+β
k and reducing the certified ratio to
1+β
1+2β(3 −4/k). Lean Theorems 58–59 prove
strict improvement for all k ≥3, β > 0 and prove BCS20 breaches
√
3 + 1 for every k ≥15.
2. Simple-Graph Dual-Separating Family Ssimp
k
(k ≥3, n = 3k, m = 5k −4): Zero parallel
edges! Replace each cost-0 pair (ui, vi) of Sk with a 3-vertex cost-0 path ui −mi −vi and keep the
simple closing edge (ui, vi) (cost 2) plus K2,k−2 on {u0, u1} × {u2, . . . , uk−1} (cost 2). Achieves
the exact same 3 −4/k vs.
1+β
1+2β(3 −4/k) separation on simple graphs.
3. Primal-Cost Separating Simple-Graph Family Pk (k ≥3, n = 3k + 2, m = 6k): Zero
parallel edges, all integer costs {0, 14, 20, 25}. Take k cost-0 paths ui −mi −vi plus two hubs r0, r1;
add internal closing edges (ui, vi) of cost 20, cross-leaf cycle edges (vi, u(i+1) mod k) of cost 25, and
hub edges (r0, mi), (r1, mi) of cost 14. At β = 0, (ui, vi) tightens at t = 10 (before (vi, ui+1) at
t = 12.5), contracting each path into an isolated node whose hub edges then tighten at ∆= 2
(residual slack 4 < 5), trapping BCS20 in cost c(F0) = 20k + 28k = 48k (ratio 2 −
4
k+2). For every
convergent β ∈[1/3, 1/2], (vi, ui+1) has rate 2 + 2β ≥8/3 and tightens at t =
25
2+2β ≤9.375 < 10,
forming the cheap cycle first and connecting r0, r1 with only four hub edges: c(Fβ) = 25k + 56
(strictly cheaper for all k ≥3 by Lean Theorem 60, ratio 1 + O(1/k)).
4. Near-Tight Danciu–Ibrahimpur Simple-Graph Family Tk(p/q) (n = 3k, m = 5k −4):
Identical topology to Ssimp
k
with integer costs 0 on paths, 2q on (ui, vi), and 2(q + p) on K2,k−2
(here p/q = 15/41, costs {0, 82, 112}). All 3k −4 augmentation edges tighten simultaneously at
∆= 41 for β = 15/41, driving the certified ratio along 2 +
1
1+β −4
k →153
56 = 2.7321 (reaching
1265/504 = 2.5099 at k = 18, n = 54).
6.2
Empirical Separation, Scaling, Bit-Length, and 90-Check Adversarial Audit
Table 3 and Figures 2–4 report exact-Q measurements across all families.
Certificate Atlas, Brute-Force OPT, and 90-Check Adversarial Suite.
All 24 canonical
certificates (6 per mode) in data/certificates/ are locked under data/certificates/MANIFEST.j
son (SHA-256 7ac1e6d5e92d7b26b258670c603823039ebf8d6d6d89d285bcbd0bb2007f690a). On
prism6_weighted (n = 6, m = 11), exhaustive enumeration of all 211 = 2,048 subsets certifies OPT =
18 = c(F) = Dual(y, z) across every convergent. In tests/test_2ecss_primal_dual_v2.py,
pytest -W error passes 90/90 checks in 2.86 s on OVH Limburgo, rejecting 21 non-canonical/float
AST attacks, 16 Mode 1 forgeries (broken 2EC, redundant F-edges, zero/negative duals in supp(y),
Constraint (3b) and ze tampering, broken complementary slackness), 8 Mode 2 forgeries (cyclic
H, non-minimal A relative to H, nonzero β at κ = 1), 7 Mode 3 forgeries, and 18 Mode 4
graph-linked provenance attacks—explicitly verifying that v1-style unlinked numeric traces, forged
10

--- Page 11 ---
Table 3: Selected separating and near-tight exact-Q benchmark results (n = 10–54, AMD Ryzen 7
5800X; all runs Mode 4 graph-provenance verified). BCS20 (β = 0) is strictly beaten in dual ratio
on Sk, Ssimp
k
and in both primal cost and ratio on Pk.
Instance
n
m
c(F0)
Ratio (β = 0)
c(F15/41)
Ratio (β = 15/41)
Den. Bits
Time (ms)
S5 (multigraph)
10
16
22
11/5 = 2.200
22
616/355 = 1.735
6
2.64
S15 (multigraph)
30
56
82
41/15 = 2.733
82
2296/1065 = 2.156
6
29.7
S25 (multigraph)
50
96
142
71/25 = 2.840
142
56/25 = 2.240
6
81.5
Ssimp
16
(simple)
48
76
88
11/4 = 2.750
88
154/71 = 2.169
6
79.0
P4 (simple)
14
24
192
4/3 = 1.333
156
1.106
7
4.06
P12 (simple)
38
72
576
12/7 = 1.714
356
1.044
7
26.5
P16 (simple)
50
96
768
16/9 = 1.778
456
1.034
7
43.0
T14 (near-tight)
42
66
3836
2.446
3836
137/56 = 2.446
1
42.4
T18 (near-tight)
54
86
5060
2.510
5060
1265/504 = 2.510
1
76.3
5.0
7.5
10.0
12.5
15.0
17.5
20.0
22.5
25.0
Gadget count k (n = 2k on k; identical ratios on simple 
simp
k
)
1.8
2.0
2.2
2.4
2.6
2.8
3.0
Certified primal/dual ratio c(F)/Dual(y, z)
BCS20 breaches √3 + 1
at k = 15 (41/15 = 2.733)
71/25 = 2.840
vs 2.240
(a) Dual-Ratio Separation on k & 
simp
k
BCS20 (β = 0): 3 −4/k
β2 = 1/3 (α = 11/4)
β6 = 15/41 (α = 153/56)
√3 + 1 ≈2.7321 barrier
14
20
26
32
38
50
Vertex count n = 3k + 2 on simple-graph family k
0
100
200
300
400
500
600
700
800
Exact primal 2ECSS solution cost c(F)
-19%
-28%
-33%
-36%
-38%
-41%
(b) Strict Primal-Cost Separation on Simple Graphs k
BCS20 (β = 0): c(F0) = 48k
Convergents β ∈[1
3, 1
2]: c(Fβ) = 25k + 56
Figure 2: (a) Dual-ratio separation on Sk (n = 10–50, identical ratios on simple Ssimp
k
): BCS20
(β = 0) breaches
√
3 + 1 at k = 15 (41/15 = 2.733) and reaches 71/25 = 2.840, while β = 15/41
stays at 2.240 (gap 0.600). (b) Strict primal-cost separation on simple graphs Pk (n = 14–50): every
convergent β ∈[1/3, 1/2] reduces primal cost from 48k to 25k + 56 (saving 40.6% at n = 50).
(VH, EH, κ, L, I, C) counts, wrong ∆t, forged payt/earnt, truncated or post-termination traces, and
desynchronized (y, z) tables are all rejected with PrimalDual2ECSSCertError.
7
Scope, Limitations, and Conclusion
This work upgrades ARR-2026-1DYMX4K6TN9HQV9N from a scalar-arithmetic prototype to a self-
contained, graph- and forest-level formal verification, exact-Q algorithmic, and Pell-convergent analy-
sis framework for Danciu and Ibrahimpur’s better-than-3 primal-dual 2ECSS algorithm [2]. Two clear
boundaries remain for future work: (i) the general-forest minimal-augmentation induction proving [2,
Theorem 1.2] over arbitrary forests is kept as the explicit Lean interface Thm12AugmentationHyp
rather than proved inside Lean 4 (while concrete instances are audited in exact Q by Mode 2);
and (ii) the Python solver and Mode 4 verifier are independently tested rather than extracted from
Lean 4, although Lean Theorem 15 (checkCutLPFeasible_sound) provides a verified executable
Cut-LP weak-duality bridge. Within this transparently delineated scope, the 60-theorem pure
Init Lean 4.36.0 kernel, the all-k Pell-convergent denominator-optimality theory, the separating
families Sk, Ssimp
k
, Pk, and PRIMAL-DUAL-2ECSS-CERT-2.0 deliver complete, reproducible, zero-float
verification.
11

--- Page 12 ---
10
20
30
40
50
Graph order n = |V|
0
10
20
30
40
50
60
70
80
Exact-Q solver wall-clock time (ms)
(a) Exact-Q Solver Scaling (OVH AMD Ryzen 7 5800X)
k multigraph (β = 15/41)
k simple graph (β = 15/41)
k near-tight (β = 15/41)
k=1
(11/4)
k=2
(41/15)
k=3
(153/56)
k=4
(571/209)
Iso-approximation convergent pair index k (exact ratio αk)
0
2
4
6
8
10
12
Max exact-Fraction denominator bits
(b) Even vs. Odd Convergent Bit-Length (Thm. 51)
12 even c2k
12 odd c2k + 1
20 even c2k
20 odd c2k + 1
Figure 3: (a) Exact-Q solver runtime scaling up to n = 54 vertices on OVH AMD Ryzen 7 5800X
(< 85 ms at n = 50–54). (b) Empirical validation of Theorem 4.1(d) (Lean Thm. 51): across
convergent pairs k = 1–4, even convergents c2k strictly save 1–4 bits of maximum exact-Fraction
denominator precision over their iso-approximation odd partners c2k+1 on both P12 (n = 38) and
S20 (n = 40).
References
[1] Stephan Beyer, Markus Chimani, and Joachim Spoerhase. A simple primal-dual 3-approximation
algorithm for 2-edge-connected spanning subgraphs. In Proceedings of the 26th International
Computing and Combinatorics Conference (COCOON), volume 12273 of Lecture Notes in
Computer Science, pages 181–192. Springer, 2020.
[2] Ana Cezara Danciu and Sharat Ibrahimpur. Better-than-3 approximation for 2ECSS using the
primal-dual method. arXiv preprint arXiv:2611.32924, November 2026.
[3] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming language.
In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer Science, pages
625–635. Springer, 2021.
[4] Greg N. Frederickson and Joseph JáJá. Approximation algorithms for several graph augmentation
problems. SIAM Journal on Computing, 10(2):270–283, 1981.
[5] G. H. Hardy and E. M. Wright. An Introduction to the Theory of Numbers. Oxford University
Press, 6th edition, 2008.
[6] Kamal Jain. A factor 2 approximation algorithm for the generalized steiner network problem.
Combinatorica, 21(1):39–60, 2001.
[7] Samir Khuller and Uzi Vishkin. Biconnectivity approximations and graph carvings. Journal of
the ACM, 41(2):214–235, 1994.
[8] David P. Williamson, Michel X. Goemans, Milena Mihail, and Vijay V. Vazirani. A primal-dual
approximation algorithm for generalized steiner network problems. Combinatorica, 15(3):435–454,
1995.
A
Verbatim Core Lean 4.36.0 Definitions and Theorem Signatures
To ensure that every formalization claim is independently inspectable directly from the canonical
PDF, we reproduce the exact type signatures of the core graph, forest, Lemma 3.4, Pell-convergent,
12

--- Page 13 ---
Mode 1
Mode 2
Mode 3
Mode 4
10−1
100
101
Independent zero-float replay latency (ms, log)
(a) 24-Certificate Replay Latency (CERT-2.0)
Mode 1 (2ECSS + Dual)
Mode 2 (Thm. 1.2)
Mode 3 (Pell Conv.)
Mode 4 (Graph Trace)
10
20
30
40
50
Graph order n = |V|
20
40
60
80
100
Primal-dual iterations T
(b) Iteration Counts T ≤2n −2 Across All Families
Lemma 3.1 upper bound 2n −2
Legacy (n=6..9)
k (n=10..50)
k (n=14..50)
k (n=18..54)
Figure 4: (a) Independent zero-float replay latency across all 24 canonical PRIMAL-DUAL-2ECSS-CER
T-2.0 certificates (0.11–2.05 ms for Modes 2–3; 0.60–5.09 ms for Mode 1 up to n = 42; 1.23–17.41 ms
for full graph-linked Mode 4 provenance replay up to n = 32). (b) Primal-dual iteration counts T
strictly satisfying Lemma 3.1 (T ≤2n −2) across all benchmark families (n = 6–54).
and separation declarations from lean/TwoECSSPrimalDualV2.lean (all 60 public theorems au-
dited in data/lean_axioms_audit.txt with zero sorryAx, zero Classical.choice, and zero
Lean.ofReduceBool):
-- Part I: Finite Multigraphs, Proper Cuts, Fubini Double Counting & Cut-LP Weak Duality
structure MEdge (n : Nat) where u : Fin n; v : Fin n; cost : Int
abbrev Cut (n : Nat) := Fin n -> Bool
def inCut {n : Nat} (S : Cut n) (e : MEdge n) : Bool := S e.u != S e.v
structure CutDual (n : Nat) where cut : Cut n; val : Int
def edgeLoad {n : Nat} (y : List (CutDual n)) (e : MEdge n) : Int :=
sumInt (y.map (fun d => if inCut d.cut e then d.val else 0))
def cutDegList {n : Nat} (F : List (MEdge n)) (S : Cut n) : Int :=
sumInt (F.map (fun e => if inCut S e then (1 : Int) else 0))
structure SelEdge (n : Nat) where inF : Bool; edge : MEdge n; z : Int
def dualObjective {n : Nat} (y : List (CutDual n)) (E : List (SelEdge n)) : Int :=
2 * dualCutSum y - sumAllZ E
theorem cut_incidence_double_counting {n : Nat} (y : List (CutDual n)) (F : List (MEdge n)) :
sumInt (F.map (edgeLoad y)) = sumInt (y.map (fun d => cutDegList F d.cut * d.val))
theorem cut_lp_weak_duality_graph {n : Nat} (y : List (CutDual n)) (E : List (SelEdge n))
(hy : forall d in y, 0 <= d.val) (hz : forall s in E, 0 <= s.z)
(h2ec : forall d in y, 2 <= cutDegList (selectedEdges E) d.cut)
(hfeas : forall s in E, edgeLoad y s.edge - s.z <= s.edge.cost) :
dualObjective y E <= sumSelectedLoadMinusZ y E /\
sumSelectedLoadMinusZ y E <= sumSelectedCost E
theorem cut_lp_complementary_slackness_exact {n : Nat} (y : List (CutDual n)) (E : List (SelEdge n))
(h2tight : forall d in y, cutDegList (selectedEdges E) d.cut = 2)
(hz0 : forall s in E, s.inF = false -> s.z = 0)
(hcs : forall s in E, s.inF = true -> edgeLoad y s.edge - s.z = s.edge.cost) :
dualObjective y E = sumSelectedCost E
theorem checkCutLPFeasible_sound {n : Nat} (y : List (CutDual n)) (E : List (SelEdge n))
(h : checkCutLPFeasible y E = true) : dualObjective y E <= sumSelectedCost E
-- Part II: Inductive Rooted Trees, Forests, |L| >= 2|C|, and Lemma 3.1 Potential Descent
inductive RTree where | node : List RTree -> RTree
abbrev Forest := List RTree
theorem rtree_euler_edges (t : RTree) : rtreeVerts t = rtreeEdges t + 1
theorem rtree_handshaking (t : RTree) : treeSumDegrees t = 2 * rtreeEdges t
theorem forest_euler_components (F : Forest) : forestVerts F = forestEdges F + F.length
theorem forest_leaves_ge_two_nontrivial (F : Forest) : 2 * forestNontrivial F <= forestLeaves F
theorem forest_merge_potential_drop (pre mid post : Forest) (t1 t2 : RTree) :
let F := pre ++ (t1 :: mid) ++ (t2 :: post); let F’ := pre ++ (mergeTrees t1 t2 :: mid) ++ post
forestVerts F’ = forestVerts F /\ F’.length + 1 = F.length /\ forestPotential F’ + 1 = forestPotential F
theorem forest_contraction_potential_drop (pre post : Forest) (t t’ : RTree) (k : Nat)
13

--- Page 14 ---
(hk : 2 <= k) (hc : rtreeVerts t’ + (k - 1) = rtreeVerts t) :
let F := pre ++ (t :: post); let F’ := pre ++ (t’ :: post)
F’.length = F.length /\ forestPotential F’ + (k - 1) = forestPotential F /\ forestPotential F’ + 1 <=
forestPotential F
theorem forest_termination_step_bound (n T : Nat) (tr : ForestTrace (initForest n) [.node []] T) :
T + 2 <= 2 * n
-- Part III: Explicit Theorem 1.2 Interface, Forest-Linked Lemma 3.4 & End-to-End Ratio
def Thm12AugmentationHyp (F : Forest) (p q payCleared : Int) : Prop :=
payCleared <= 2 * (q + p) * ((forestLeaves F : Int) + 2 * (forestIsolated F : Int) - 2) +
2 * q * (forestNontrivial F : Int)
theorem lemma34_disconnected_from_forest (F : Forest) (p q a b payCleared : Int) ...
theorem end_to_end_ratio_via_weak_duality {n : Nat} (y : List (CutDual n)) (E_opt : List (SelEdge n)) ... :
b * costF <= a * dualObjective y E_opt /\ a * dualObjective y E_opt <= a * sumSelectedCost E_opt
-- Part IV & V: Irrationality of sqrt(3), Rational Optimality, All-k Pell Duality & Separation
theorem sqrt3_irrational_no_int_sol (q m : Int) (hq : 0 < q) : 3 * (q * q) /= m * m
theorem rational_strict_excess_over_sqrt3_plus_1 (p q a b : Int) ... : 3 * (b * b) + 1 <= (a - b) * (a - b)
theorem convergent_pell_identity_all_k (k : Nat) : let (a, b) := convAlpha k; (a - b) * (a - b) = 3 * (b * b)
+ 1
theorem convergent_even_odd_iso_ratio_all_k (k : Nat) : ... -- alpha(c_{2k}) = alpha(c_{2k+1}) = a_k/b_k
theorem convergent_even_strictly_smaller_denom_all_k (k : Nat) :
2 * (convEven k).2 <= (convOdd k).2 /\ (1 <= k -> 2 * (convEven k).2 < (convOdd k).2)
theorem sep_family_Sk_strict_improvement_all_k (k p q : Int) (hk : 3 <= k) (hp : 0 < p) (hq : 0 < q) : ...
theorem sep_family_Sk_bcs20_exceeds_sqrt3_plus_1 (k : Int) (hk : 15 <= k) : 3 * (k * k) < (2 * k - 4) * (2 *
k - 4)
theorem sep_family_Pk_primal_cost_dominance_all_k (k : Int) (hk : 3 <= k) : 25 * k + 56 < 48 * k
14
