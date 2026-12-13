# Switch-Indexed Multigraph Matroid Intersection, Edmonds Duality, and Machine-Checked Certificates for Minimum-Weight Global-Con Switching

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-18H8TNNF498HXTTD/](https://airr.science/papers/ARR-2026-18H8TNNF498HXTTD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-18H8TNNF498HXTTD/ARR-2026-18H8TNNF498HXTTD-v2.pdf](https://airr.science/papers/ARR-2026-18H8TNNF498HXTTD/ARR-2026-18H8TNNF498HXTTD-v2.pdf)
- **AIRR Identifier:** `ARR-2026-18H8TNNF498HXTTD` (`v2`) · **Date:** `2026-12-04` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Computer and information sciences
- **Keywords:** Global-Con Switching, matroid intersection, Edmonds duality, switch-indexed multigraph, graphic matroid, partition matroid, Lean 4, zero-float verification
- **AIRR-RATING-1.4 Screening:** 4.60/10 (5★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24646507](https://doi.org/10.5281/zenodo.24646507) · **ARK:** [ark:/77985/a1arr202618h8tnnf498hxttd.v2](https://n2t.net/ark:/77985/a1arr202618h8tnnf498hxttd.v2)

## How to Cite

> Lluis Eriksson (2026). Switch-Indexed Multigraph Matroid Intersection, Edmonds Duality, and Machine-Checked Certificates for Minimum-Weight Global-Con Switching. AIRR.SCIENCE, ARR-2026-18H8TNNF498HXTTD (v2). https://airr.science/papers/ARR-2026-18H8TNNF498HXTTD/ https://doi.org/10.5281/zenodo.24646507

```bibtex
@article{arr_2026_18h8tnnf498hxttd,
  author  = {Lluis Eriksson},
  title   = {{Switch-Indexed Multigraph Matroid Intersection, Edmonds Duality, and Machine-Checked Certificates for Minimum-Weight Global-Con Switching}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-18H8TNNF498HXTTD (v2)},
  url     = {https://airr.science/papers/ARR-2026-18H8TNNF498HXTTD/},
  doi     = {10.5281/zenodo.24646507},
}
```

## Abstract

In minimum-weight Global-Con Switching, a finite vertex set V = {0,...,n-1} is equipped with k switches, each offering a finite set of weighted candidate edges; one must select exactly one edge per switch so that the resulting graph is connected and has total weight at most a budget lambda. This Version 2 manuscript performs a complete mathematical and formal reconstruction of ARR-2026-18H8TNNF498HXTTD, repairing four structural defects identified in Version 1: (i) the ill-defined shifted weight w'(e) = w(e) - w_min(s) on simple graphs whenever distinct switches share parallel endpoints (u,v), repaired via an explicit switch-indexed multigraph ground set; (ii) the omitted budget hypothesis w(c) <= lambda in Version 1's Eq. (2), repaired and demonstrated invalid without the budget condition via an explicit counterexample; (iii) duplicate theorem numbering and omitted proofs; and (iv) the lack of formal matroid-intersection duality and machine-checked verification. We establish twenty sequential theorems across four pillars, fully mechanized in standalone Lean 4.36.0 (ConnSwitchV2.lean, 1,287 lines, zero external dependencies, -DwarningAsError=true, zero sorry, zero native_decide, and an explicit 20-theorem #print axioms audit yielding 1 axiom-free theorem, 3 constructive [propext, Quot.sound] theorems, and 16 standard [propext, Classical.choice, Quot.sound] theorems), proving the partition matroid M2 axioms, the exact forest Euler identity comp(F) + |F| = n, the graphic matroid M1 rank bound, Edmonds' (1970) matroid intersection weak duality, the exact bi-directional shifted-weight Global-Con Switching equivalence, an Edmonds dual infeasibility certificate, and the transitive non-adjacency characterization of complete multipartite graphs. An accompanying AST-audited zero-float Python verifier (5,453 AST nodes, 0 violations) implements exact integer Edmonds weighted matroid intersection with tight dual extraction and cross-checks 9 named benchmarks and 20 deterministic stress trials across 13,628 valid switch configurations, backed by a 6/6 adversarial red-team test suite.

## Full Text

--- Page 1 ---
Switch-Indexed Multigraph Matroid Intersection,
Edmonds Duality, and Machine-Checked Certificates
for Minimum-Weight Global-Con Switching
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 4, 2026
Abstract
In minimum-weight Global-Con Switching, a finite vertex set V = {0, . . . , n −1} is
equipped with k switches S0, . . . , Sk−1, each offering a finite set of weighted candidate edges;
one must select exactly one edge per switch so that the resulting graph is connected and has
total weight at most a budget λ ∈N. This Version 2 manuscript performs a complete math-
ematical and formal reconstruction of ARR-2026-18H8TNNF498HXTTD, repairing four struc-
tural defects identified in Version 1: (i) the ill-defined shifted weight w′(e) = w(e) −wmin(s)
on simple graphs whenever distinct switches share parallel endpoints (u, v), repaired via an
explicit switch-indexed multigraph ground set; (ii) the omitted budget hypothesis w(c) ≤λ
in Version 1’s Eq. (2), repaired and demonstrated invalid without the budget condition
via an explicit counterexample; (iii) duplicate theorem numbering and omitted proofs; and
(iv) the lack of formal matroid-intersection duality and machine-checked verification.
We establish twenty sequential theorems across four pillars, fully mechanized in
standalone Lean 4.36.0 (ConnSwitchV2.lean,
1,287 lines,
zero external dependencies,
compiled with warnings treated as errors via -DwarningAsError=true, zero sorry, zero
native_decide, and an explicit 20-theorem #print axioms audit yielding 1 axiom-free
theorem, 3 constructive [propext, Quot.sound] theorems, and 16 standard [propext,
Classical.choice, Quot.sound] theorems).
In particular, we prove from first principles
the partition matroid M2 axioms, the exact forest Euler identity comp(F) + |F| = n,
the graphic matroid M1 rank bound, Edmonds’ (1970) matroid intersection weak duality
|I| ≤(n−comp(S))+partitionRank(T), the exact bi-directional equivalence between budget-
λ Global-Con Switching and minimum shifted-weight spanning trees in M1 ∩M2,
an Edmonds dual infeasibility certificate, and the transitive non-adjacency characteriza-
tion of complete multipartite graphs.
An accompanying AST-audited zero-float Python
verifier (5,453 AST nodes, zero violations) implements exact integer Edmonds weighted
matroid intersection with tight dual extraction and cross-checks 9 named benchmarks and
20 deterministic stress trials against exhaustive enumeration across 13,628 valid switch
configurations, backed by a 6/6 adversarial red-team test suite.
1
Introduction and Structural Repairs over Version 1
Network reconfiguration and switch-controlled connectivity problems ask whether a collection of
discrete switches, each selecting one active link from a prescribed candidate set, can be jointly
configured to maintain global graph connectivity within a cost budget.
Under the classical
reduction to matroid intersection [1, 4], an edge-selection instance with k switches induces two
matroids on the candidate edge set E: the graphic matroid M1 = (E, I1) of acyclic edge subsets
(forests), and the partition matroid M2 = (E, I2) restricting each switch to contribute at most
one edge.
1
AIRR.SCIENCE  ·  ARR-2026-18H8TNNF498HXTTD v2  [Computer and inform...]  4 Dec 2026


--- Page 2 ---
Version 1 of ARR-2026-18H8TNNF498HXTTD sketched this reduction and its connection to
the complete-multipartite dichotomy for bounded switch-graph families, but suffered from four
concrete mathematical and presentation defects that prevented acceptance:
1. Ambiguous shifted weight on parallel cross-switch edges. Defining w′(e) = w(e) −
wmin(s) over an unindexed simple edge set E ⊆
V
2

is ill-defined whenever two distinct
switches s1̸ = s2 contain parallel edges incident to the same vertex pair {u, v} with differing
switch minima wmin(s1)̸ = wmin(s2).
2. Omitted budget hypothesis in Eq. (2).
Version 1 asserted an upper bound
P
e∈T w′(e) ≤λ −P
s wmin(s) for an arbitrary connected configuration c without hy-
pothesizing w(c) ≤λ; as proved in Theorem 18 below, this unconditioned inequality is false
even on a 3-vertex, 2-switch path.
3. Missing proofs and duplicate numbering. Version 1 contained duplicate “Theorem 1”
labels and omitted rigorous proofs of the graphic rank identity, matroid intersection duality,
spanning-tree completion optimality, and the equivalence-relation structure of complete
multipartite graphs.
4. Absence of formal and computational certificates.
Version 1 provided neither
machine-checked proofs nor reproducible zero-float verification artifacts.
Table 1 summarizes every defect in Version 1 and the exact theorem and computational
artifact in Version 2 that resolves it.
Table 1: Exact structural repairs from Version 1 to Version 2 of ARR-2026-18H8TNNF498HXTTD.
Version 1 Defect
Version 2 Mathematical Repair
Lean 4 / Python Verification
Ill-defined w′(e) when two
switches share (u, v)
Explicit switch-indexed multigraph
records SwitchEdge n k carrying
(eid, u, v, sw, w)
Thm 4 (parallel_edges_distinct_
switches_well_defined) + Thm 19
Unconditioned
Eq.
(2)
missing w(c) ≤λ
Explicit budget hypothesis in
shifted-weight equivalence + explicit
counterexample (w(c) = 10 > λ = 5)
Thm 12, Thm 14, Thm 18
(repaired_eq2_
omitted_budget_counterexample)
Missing matroid-duality &
Euler-rank proofs
First-principles proofs of M2 axioms,
comp(F) + |F| = n, Edmonds weak
duality, and dual infeasibility
Thms 1–3, 6–10, 15, 20; 100% tight
duals in Python Edmonds solver
Duplicate Theorem 1 &
missing multipartite proof
Unified sequential Theorems 1–20;
equivalence-relation characterization +
C4, K1,3 vs. P4, 2K2
Thm 16 (axiom-free), Thm 17;
10-graph dichotomy check + 6/6
red-team tests
2
Formal Model:
Switch-Indexed Multigraphs and Matroid
Foundations
Let n, k ∈N denote the numbers of vertices and switches, indexed by Fin n = {0, . . . , n −1}
and Fin k = {0, . . . , k −1}.
Definition 1 (Switch-Indexed Multigraph and Configurations). A switch-indexed multigraph
edge is a 5-tuple e = (eid, u, v, sw, w) ∈N × Fin n × Fin n × Fin k × N, where eid is a unique
identifier, u, v are undirected endpoints, sw is the owning switch, and w ∈N is an exact integer
weight. Given a finite multigraph edge list E and a switch-minimum function wmin : Fin k →N,
the shifted weight of e is
w′(e) := e.w −wmin(e.sw) ∈N,
well-defined under natural-number subtraction whenever wmin(e.sw) ≤e.w.
A valid switch
configuration is a map c : Fin k →SwitchEdge n k such that c(s) ∈E and c(s).sw = s for every
s ∈Fin k. Its active edge list is conﬁgEdges(c) := [c(0), . . . , c(k −1)].
2


--- Page 3 ---
Because every edge explicitly carries its owning switch e.sw and identifier e.eid, two parallel
edges e1, e2 ∈E with {e1.u, e1.v} = {e2.u, e2.v} and e1.sw̸ = e2.sw remain distinct elements of
the ground set E and retain independent shifted weights w′(e1) and w′(e2).
2.1
Pillar 1: Partition Matroid M2 Axioms and Parallel Disambiguation
For any edge list I, define IsPartitionIndep(I) to hold iff the switch indices [e.sw | e ∈I] are
pairwise distinct (List.Nodup). Define the partition rank partitionRank(I) as the number of
switches s ∈Fin k such that some e ∈I satisfies e.sw = s.
Theorem 2 (Theorems 1–5: Partition Matroid M2, Parallel Disambiguation, and Configura-
tion Validity). Let n, k ∈N and let E be a finite list of switch-indexed edges.
1. (Theorem 1: Empty & Hereditary.)
The empty list satisfies IsPartitionIndep([ ]), and
whenever IsPartitionIndep(B) holds and every element of A occurs in B with Nodup(A) (or
A is a sublist of B), IsPartitionIndep(A) holds.
2. (Theorem 2: Augmentation / Exchange Axiom.) If I, J ∈I2 satisfy |I| < |J|, then there
exists e ∈J such that e /∈I and e :: I ∈I2.
3. (Theorem 3: Partition Rank Bound.)
For every I ∈I2 whose edges all lie in T ⊆E,
|I| ≤partitionRank(T).
4. (Theorem 4: Parallel Cross-Switch Well-Definedness.) If e1, e2 share endpoints e1.u = e2.u,
e1.v = e2.v with e1.sw̸ = e2.sw and e1.w −wmin(e1.sw)̸ = e2.w −wmin(e2.sw), then e1̸ = e2
and w′(e1)̸ = w′(e2).
5. (Theorem 5: Configuration Validity.) Every valid configuration c yields conﬁgEdges(c) ∈I2
of length exactly k.
Proof. (1) The empty list has no duplicates, and preserving distinct switch tags under sublist
restriction is immediate by list induction.
(2) Suppose for contradiction that every e ∈J
has e.sw ∈map (·.sw) I. Since map (·.sw) J is duplicate-free and contained in map (·.sw) I, the
pigeonhole length bound for duplicate-free lists yields |J| = |map (·.sw) J| ≤|map (·.sw) I| = |I|,
contradicting |I| < |J|. Hence some e ∈J has e.sw /∈map (·.sw) I, which simultaneously implies
e /∈I and IsPartitionIndep(e :: I). (3) Every switch tag in the duplicate-free list map (·.sw) I
lies in the filtered list of switches appearing in T, so |I| = |map (·.sw) I| ≤partitionRank(T). (4)
Unequal switch fields imply e1̸ = e2 by congruence on the sw projection, and the shifted-weight
inequality holds verbatim. (5) Since ﬁnRange k is duplicate-free of length k and c(s).sw = s,
mapping (·.sw) over conﬁgEdges(c) yields ﬁnRange k identically.
2.2
Pillar 2: Graphic Matroid M1, Exact Euler Identity, and Edmonds Weak
Duality
For any edge list E, let Reach(E, u, v) be the reflexive-symmetric-transitive closure of undirected
adjacency in E.
A vertex u ∈Fin n is the canonical minimum-index representative of its
connected component, written isCompRep(E, u) = true, iff no strictly smaller vertex w < u
satisfies Reach(E, w, u). We define the exact connected-component count as
comp(E) :=


{u ∈Fin n : isCompRep(E, u) = true}


.
An edge list F is a forest (IsForest(F)) iff, defined inductively, [ ] is a forest and e :: F is a forest
iff IsForest(F) and ¬Reach(F, e.u, e.v) (in particular, self-loops and parallel copies inside F are
automatically excluded).
Theorem 3 (Theorems 6–10: Exact Component Dynamics, Euler Forest Identity, Graphic
Rank Bound, and Edmonds Weak Duality). Let n, k ∈N.
3


--- Page 4 ---
1. (Theorem 6: Empty Component Count.) comp([ ]) = n.
2. (Theorem 7: Bridge-Merge vs. Cycle-Invariance.) For every edge list E and edge e:
comp(e :: E) =
(
comp(E),
if Reach(E, e.u, e.v),
comp(E) −1,
if ¬Reach(E, e.u, e.v).
3. (Theorem 8: Exact Forest Euler Identity.) For every forest F, comp(F) + |F| = n. In
particular, when n ≥1, |F| ≤n −1, and comp(F) = 1 ⇐⇒|F| = n −1.
4. (Theorem 9: Graphic Matroid Rank Bound.)
For every forest I whose edges all lie in
S ⊆E, |I| ≤n −comp(S).
5. (Theorem 10: Edmonds’ Matroid Intersection Weak Duality.) Let I ∈I1 ∩I2 be a common
independent set (a forest with at most one edge per switch), and let S, T cover I (every
e ∈I lies in S ∪T). Then
|I| ≤
n −comp(S)

+ partitionRank(T).
Proof. (Theorem 6) In the empty graph, Reach([ ], w, u) ⇐⇒w = u, so no w < u reaches u;
every vertex in Fin n is a canonical representative, giving comp([ ]) = n.
(Theorem 7) Every vertex x has a unique canonical representative rE(x) ∈Fin n reachable
from x in E (proved by strong induction on x.val). Adding edge e = (u, v) leaves reachability
unchanged when Reach(E, u, v), hence isCompRep(e :: E, x) = isCompRep(E, x) for all x and
comp(e :: E) = comp(E). When ¬Reach(E, u, v), let ru = rE(u) and rv = rE(v); they are
distinct canonical representatives in E, and without loss of generality ru < rv. Adding e merges
their components so that ru now reaches rv, turning isCompRep(e :: E, rv) from true to false,
while leaving isCompRep(·, x) strictly unchanged for every x̸ = rv. Removing exactly one true
entry from the indicator over Fin n yields comp(e :: E) + 1 = comp(E).
(Theorem 8) Induction on F. The base case F = [ ] gives comp([ ])+0 = n by Theorem 6. For
e :: F with IsForest(F) and ¬Reach(F, e.u, e.v), Theorem 7 gives comp(e :: F) + 1 = comp(F),
so comp(e :: F) + (|F| + 1) = comp(F) + |F| = n. Since n ≥1 guarantees at least one canonical
representative (namely vertex 0), comp(F) ≥1, whence |F| ≤n −1 and comp(F) = 1 ⇐⇒
|F| = n −1.
(Theorem 9) Because every edge of I belongs to S, Reach(I, w, u) implies Reach(S, w, u).
Contrapositively, every canonical representative in S remains a canonical representative in I,
so comp(S) ≤comp(I).
Combining this with Theorem 8 (comp(I) + |I| = n) yields |I| =
n −comp(I) ≤n −comp(S).
(Theorem 10) Partition the list I into IS := [e ∈I : e ∈S] and IT := [e ∈I : e /∈S]. Clearly
|I| = |IS|+|IT |. Because I is a forest, its sublist IS is also a forest contained in S, so Theorem 9
yields |IS| ≤n −comp(S). Because I ∈I2 and every e ∈IT satisfies e /∈S and e ∈S ∪T, every
e ∈IT lies in T and IT ∈I2, so Theorem 3 yields |IT | ≤partitionRank(T). Adding the two
bounds gives |I| ≤(n −comp(S)) + partitionRank(T).
3
Exact Shifted-Weight Global-Con Switching Equivalence
We now repair Version 1’s Eq. (2) and establish the exact bi-directional equivalence between
minimum-weight Global-Con Switching and minimum shifted-weight spanning trees in
M1 ∩M2.
Given an edge list E where every switch s ∈Fin k attains its minimum weight wmin(s) at
some witness edge minEdge(s) ∈E (so minEdge(s).sw = s, minEdge(s).w = wmin(s), and
4


--- Page 5 ---
wmin(e.sw) ≤e.w for all e ∈E), define:
sumWeights(L) :=
X
e∈L
e.w,
sumShifted(L) :=
X
e∈L
e.w −wmin(e.sw)

,
sumMinWeights :=
k−1
X
s=0
wmin(s).
Given any partition-independent list T ∈I2, define its canonical completion cT : Fin k →
SwitchEdge n k (written completeConfig in Lean) by selecting the unique e ∈T with e.sw = s
when switch s appears in T, and selecting minEdge(s) otherwise.
Theorem 4 (Theorems 11–15: Shifted-Weight Equivalence, Completion Optimality, and Dual
Infeasibility). Assume n ≥1 and wmin(e.sw) ≤e.w for all e ∈E, with minimum-edge witnesses
minEdge(s) ∈E.
1. (Theorem 11: Shifted-Weight Subset Lower Bound.) For every valid configuration c and
every subset T ⊆conﬁgEdges(c) with T ∈I2,
sumShifted(T) + sumMinWeights ≤sumWeights(conﬁgEdges(c)).
2. (Theorem 12: Repaired Eq. (2) Budget Bound.)
If c is a valid connected configuration
satisfying the explicit budget hypothesis sumWeights(conﬁgEdges(c)) ≤λ, then there exists
a spanning tree T ⊆conﬁgEdges(c) with T ∈I1 ∩I2, |T| = n −1, comp(T) = 1, and
sumShifted(T) + sumMinWeights ≤λ.
3. (Theorem 13: Optimal Spanning-Tree Completion.) For any spanning tree T ⊆E with
T ∈I1∩I2 and comp(T) = 1, the completed configuration c∗:= completeConﬁg(T, minEdge)
is valid, connected (comp(conﬁgEdges(c∗)) = 1), and achieves the exact weight identity
sumWeights(conﬁgEdges(c∗)) = sumShifted(T) + sumMinWeights.
4. (Theorem 14: Exact Global-Con Switching Equivalence.) For every integer budget λ ∈N,
there exists a valid connected configuration c with sumWeights(conﬁgEdges(c)) ≤λ if and
only if there exists a spanning tree T ⊆E with T ∈I1 ∩I2, |T| = n −1, comp(T) = 1, and
sumShifted(T) + sumMinWeights ≤λ.
5. (Theorem 15: Edmonds Dual Infeasibility Certificate.) If S, T cover E and satisfy
n −comp(S)

+ partitionRank(T) < n −1,
then NO valid connected switch configuration exists in E at any weight budget.
Proof. (Theorem 11) Every switch s ∈Fin k contributes c(s).w ≥wmin(s) to the total
weight sumWeights(conﬁgEdges(c)).
If s appears in T via its unique edge es ∈T, then
es
∈conﬁgEdges(c) forces es
= c(s) (since c has one edge per switch), contributing
es.w = (es.w −wmin(s)) + wmin(s). If s does not appear in T, it contributes c(s).w ≥wmin(s).
Summing over all s ∈Fin k yields the stated bound sumShifted(T) + sumMinWeights ≤
sumWeights(conﬁgEdges(c)).
(Theorem 12) Given a valid connected configuration c with sumWeights(conﬁgEdges(c)) ≤
λ,
greedily extract a spanning forest T
:=
extractForest(conﬁgEdges(c)) by scanning
conﬁgEdges(c) and retaining an edge e iff its endpoints are not already connected by
the retained forest.
By induction on the scan, T is a forest, T ⊆conﬁgEdges(c) (hence
T
∈I2 by Theorem 1), and T preserves exact vertex reachability of conﬁgEdges(c), so
5


--- Page 6 ---
comp(T) = comp(conﬁgEdges(c)) = 1. By Theorem 8, |T| = n −1. Applying Theorem 11 gives
sumShifted(T) + sumMinWeights ≤sumWeights(conﬁgEdges(c)) ≤λ.
(Theorem 13) By construction, c∗(s) ∈E and c∗(s).sw = s for every s, and every edge
e ∈T satisfies c∗(e.sw) = e (because T ∈I2 has at most one edge per switch). Thus T ⊆
conﬁgEdges(c∗), which preserves connectivity: comp(conﬁgEdges(c∗)) ≤comp(T) = 1, forcing
comp(conﬁgEdges(c∗)) = 1. For the weight identity, each switch s appearing in T contributes
es.w = (es.w −wmin(s)) + wmin(s), while each switch s outside T contributes minEdge(s).w =
wmin(s) with zero shifted excess; summing over s ∈Fin k yields exact equality.
(Theorem 14) The forward direction is Theorem 12; the backward direction is immediate
from Theorem 13.
(Theorem 15) Suppose for contradiction that a valid connected configuration c existed. Ex-
tracting its spanning forest F := extractForest(conﬁgEdges(c)) produces F ∈I1 ∩I2 with
comp(F) = 1, hence |F| = n −1 by Theorem 8. Because F ⊆E ⊆S ∪T, Theorem 10 forces
n −1 = |F| ≤(n −comp(S)) + partitionRank(T) < n −1, a contradiction.
4
Complete-Multipartite Dichotomy and Kernel-Certified Wit-
nesses
In the complexity literature on connectivity switching under restricted switch-graph structures
(such as {1∗}-bounded connectivity switching), complete multipartite graphs form the structural
boundary separating tractable cases from NP-hard instances induced by the co-path P 3 =
K2 ⊔K1.
Pillar 4 formalizes the exact algebraic characterization of complete multipartite
graphs together with three concrete kernel-certified witnesses.
Definition 5 (Complete Multipartite Graph). A finite simple graph (V, adj) with adj :
Fin n →Fin n →Bool is complete multipartite (IsCompleteMultipartite(adj)) iff it is loop-
less (∀u, adj(u, u) = false), symmetric (∀u, v, adj(u, v) = adj(v, u)), and has transitive
non-adjacency:
∀u, v, w ∈Fin n,
adj(u, v) = false ∧adj(v, w) = false =⇒adj(u, w) = false.
Theorem 6 (Theorems 16–20: Multipartite Dichotomy and Kernel Witnesses).
1. (Theorem 16:
Equivalence-Relation Characterization.)
A graph satisfies the predicate
IsCompleteMultipartite(adj) iff non-adjacency, (u, v) 7→(adj(u, v) = false), is an equiva-
lence relation on Fin n (whose equivalence classes are precisely the independent color parts).
2. (Theorem 17: Dichotomy Witnesses.) C4 = K2,2 and K1,3 satisfy IsCompleteMultipartite,
whereas P4 (via non-adjacent pairs (0, 3), (3, 1) with edge 0–1) and 2K2 (via (0, 2), (2, 1)
with edge 0–1) violate IsCompleteMultipartite.
3. (Theorem 18: Counterexample to Version 1’s Unconditioned Eq. (2).)
On the 3-vertex,
2-switch path T = [e0, e1] with e0 = (0–1, sw = 0, w = 6), e1 = (1–2, sw = 1, w = 4), and
wmin = (2, 1), we have T ∈I1 ∩I2, comp(T) = 1, and sumShifted(T) + sumMinWeights =
(4 + 3) + (2 + 1) = 10̸ ≤5 = λ. Thus omitting w(c) ≤λ renders Version 1’s Eq. (2) false.
4. (Theorem 19: Kernel-Certified Parallel-Edge Optimal Instance.) On the 4-vertex, 4-switch
multigraph exFeasE containing parallel edges on (0, 1) across switches 0 (w = 3, wmin =
3) and 1 (w = 4, wmin = 2), the spanning tree exFeasTree = [e0, e2, e6] ∈I1 ∩I2 has
sumShifted = 0, and its Theorem 13 completion achieves the exact global minimum weight
8 = sumMinWeights.
5. (Theorem 20: Kernel-Certified Edmonds Infeasibility Witness.) On the 4-vertex, 3-switch
multigraph exInfeasE = S ∪T where S = [(0, 1, sw = 0), (0, 1, sw = 1)] and T = [(1, 2, sw =
6


--- Page 7 ---
2), (2, 3, sw = 2)], we have (4 −comp(S)) + partitionRank(T) = (4 −3) + 1 = 2 < 3 = n −1,
certifying via Theorem 15 that no connected valid configuration exists at any budget.
Proof. Theorem 16 follows by case analysis on the two Booleans adj(u, v) and adj(v, u) without
invoking any classical axioms (its Lean 4 proof depends on no axioms whatsoever). Theorem 17
verifies looplessness, symmetry, and transitivity exhaustively on Fin 4 for C4 and K1,3, and
exhibits the explicit forbidden triples (0, 3, 1) in P4 and (0, 2, 1) in 2K2. Theorems 18–20 are
verified directly by exact finite kernel evaluation combined with Theorem 15.
5
Lean 4.36.0 Mechanization and Zero-Float Algorithmic Veri-
fication
All twenty theorems are formalized in a single standalone file lean/ConnSwitchV2.lean (1,287 lines)
with zero external imports (no Mathlib) and checked under Lean 4.36.0 with warnings treated
as errors (-DwarningAsError=true, exit code 0). Every theorem is audited via lean/AuditAxioms.lean
(#print axioms), confirming zero sorryAx, zero Lean.ofReduceBool, and zero custom axioms, with the
exact split: 1 axiom-free theorem (Theorem 16), 3 constructive [propext, Quot.sound] theorems
(Theorems 1, 4, 5), and 16 standard [propext, Classical.choice, Quot.sound] theorems. Table 2
provides the complete 1-to-1 symbol ledger.
Table 2: Complete 20-theorem Lean 4.36.0 ledger (lean/ConnSwitchV2.lean, -DwarningAsError=true,
exit 0). Axiom profiles: None = axiom-free; PQ = [propext, Quot.sound]; PCQ = [propext,
Classical.choice, Quot.sound].
#
Pillar
Lean 4 Theorem Symbol
Mathematical Statement
Axioms
1
P1
partitionMatroid_empty_and_
hereditary
M2 empty set & hereditary closure
PQ
2
P1
partitionMatroid_exchange_
axiom
M2 matroid augmentation axiom
PCQ
3
P1
partitionMatroid_rank_bound
|I| ≤partitionRank(T) for I ∈I2, I ⊆T
PCQ
4
P1
parallel_edges_distinct_
switches_well_defined
Distinct switches disambiguate parallel
(u, v)
PQ
5
P1
validConfig_isPartitionIndep
Valid configs are in I2 of length k
PQ
6
P2
empty_compCount_eq_n
Empty graph has comp([ ]) = n
PCQ
7
P2
add_edge_compCount_change
Bridge drops comp by 1; cycle preserves
comp
PCQ
8
P2
forest_euler_component_
identity
Exact Euler identity comp(F) + |F| = n
PCQ
9
P2
graphicMatroid_rank_bound
|I| ≤n −comp(S) for forest I ⊆S
PCQ
10
P2
edmonds_matroid_intersection_
weak_duality
|I| ≤(n −comp(S)) + partitionRank(T)
PCQ
11
P3
shifted_weight_subset_
lower_bound
sumShifted(T) + sumMinWeights ≤w(c)
PCQ
12
P3
repaired_eq2_budget_bound
Repaired Eq. (2) under explicit w(c) ≤λ
PCQ
13
P3
optimal_spanning_tree_
completion
Spanning tree completes to exact-weight
config
PCQ
14
P3
global_con_switching_exact_
min_equivalence
Budget-λ Global-Con ⇐⇒shifted min
tree
PCQ
15
P3
connectivity_switching_
infeasibility_certificate
(n −comp(S)) + partitionRank(T) <
n −1 =⇒infeas.
PCQ
16
P4
completeMultipartite_iff_
nonadj_equiv
Complete multipartite ⇐⇒non-adj.
equiv. rel.
None
17
P4
complete_multipartite_
dichotomy_witnesses
C4, K1,3 pass; P4, 2K2 fail transitivity
PCQ
18
P4
repaired_eq2_omitted_
budget_counterexample
Unconditioned Eq. (2) fails (10̸ ≤5)
PCQ
19
P4
kernel_certified_matroid_
intersection_feasible_instance
Parallel-edge feasible instance (opt = 8)
PCQ
20
P4
kernel_certified_edmonds_
infeasibility_witness
Edmonds dual (4 −3) + 1 = 2 < 3
witness
PCQ
To validate algorithmic exactness beyond the kernel-certified small instances, we implement
7


--- Page 8 ---
an AST-audited zero-float Python verifier (scripts/verify_connswitch_v2.py, 5,453 AST nodes,
0 float/division/banned-import violations) executing exact integer Edmonds (1970) weighted
matroid intersection via shortest augmenting paths (lexicographic integer Bellman–Ford in the
exchange digraph D(I)) together with an exact tight Edmonds dual extractor (S, T) = (E\R, R)
whenever |I∗| < n −1, where R is the set of vertices reachable from the M1-augmentable set
X1 in D(I∗).
Figure 1: Exact integer verification results from verification_report.json. (a) Shifted-weight
decomposition opt = P
s wmin(s)+P
e∈T w′(e) across all six feasible named benchmarks, match-
ing exhaustive brute-force enumeration verbatim on every brute-forced instance.
(b) Tight
Edmonds dual infeasibility certificates r1(S) + r2(T) < n −1 extracted automatically by the
exchange-digraph solver across all three infeasible named benchmarks.
Table 3 reports the exact verification outcomes across all 9 named benchmarks and 20 de-
terministic linear-congruential stress trials (n ∈{4, 5}, k ∈{n −1, n, n + 1}, all 20 containing
parallel cross-switch edges). Across all 13,628 valid switch configurations exhaustively enumer-
ated, Edmonds weighted matroid intersection matches brute force 100% on both feasibility and
exact minimum integer weight, and achieves exact tight duality r1(S) + r2(T) = |I∗| on 100%
of instances.
In addition, the complete-multipartite checker verifies 10/10 canonical graphs
(K4, C4, K1,3, K2,3, K2,2,2, K1,2,2 passing; P4, 2K2, C5, P5 failing with explicit non-transitivity
triples), and tests/test_redteam.py passes 6/6 adversarial red-team checks (AST tamper injection,
cycle/self-loop/duplicate-switch rejection, Eq. (2) counterexample and parallel cross-switch dis-
ambiguation, Edmonds infeasibility and non-multipartite barriers, live Lean 4.36.0 compilation
with 20-theorem axiom audit, and bit-for-bit reproducibility of verification_report.json).
Table 3: Exact zero-float benchmark ledger (verification_report.json). “Par.” indicates parallel
edges across distinct switches; “BF” indicates exhaustive brute-force cross-check over all valid
configurations.
Benchmark
n
k
m
Par.
∑wmin
min w′(T)
Opt
(r1, r2)
BF Configs
Check
lean_thm19_exFeasE
4
4
7
Yes
8
0
8
(3, 0)
8 (8 feas)
Exact
lean_thm20_exInfeasE
4
3
4
Yes
4
–
Infeas
(1, 1) < 3
2 (0 feas)
Exact
eq2_budget_cex_3v_2s
3
2
4
No
3
7
10
(2, 0)
4 (1 feas)
Exact
parallel_shift_5v_5s
5
5
10
Yes
9
7
16
(4, 0)
32 (18 feas)
Exact
dense_cycle_6v_7s
6
7
21
Yes
14
1
15
(5, 0)
2,187 (1,564)
Exact
bottleneck_infeas_6v_6s
6
6
12
Yes
9
–
Infeas
(2, 2) < 5
64 (0 feas)
Exact
tree_redundant_7v_8s
7
8
24
Yes
14
0
14
(6, 0)
6,561 (5,623)
Exact
star_switches_8v_10s
8
10
30
Yes
16
2
18
(7, 0)
310 (Edmonds)
Tight
cut_bottleneck_8v_7s
8
7
16
Yes
9
–
Infeas
(3, 2) < 7
288 (0 feas)
Exact
stress_suite_20 (15f/5i)
4–5 3–6
–
20/20
–
–
100%
20/20 tight
4,482
20/20
8


--- Page 9 ---
6
Epistemic Scope Boundary and Reproducibility
To maintain strict epistemic transparency, we delineate the exact boundary between what is
machine-checked in the Lean 4 kernel and what is verified computationally or cited as context:
• Machine-checked in Lean 4.36.0 (universal theorems): All twenty theorems in Ta-
ble 2 hold universally for arbitrary finite n, k ∈N (Theorems 1–16) or as exact finite kernel
certificates (Theorems 17–20), including the M2 axioms, the exact forest Euler identity, Ed-
monds weak duality, the exact shifted-weight Global-Con Switching equivalence, the
Edmonds dual infeasibility certificate, and the axiom-free complete-multipartite character-
ization.
• Verified computationally in zero-float Python:
Edmonds’ strong duality (the
existence of an augmenting path whenever |I| < minS∪T=E(r1(S) + r2(T))) and the
polynomial-time augmenting-path algorithm are implemented and cross-checked in scripts/
verify_connswitch_v2.py across 9 named benchmarks and 20 stress trials (13,628 exhaustively
checked configurations, 100% tight duals), rather than formally proved in Lean 4.
• External context (not proved here): NP-hardness reductions for {1∗}-bounded con-
nectivity switching on non-complete-multipartite base graphs are referenced from the sur-
rounding complexity literature to motivate Pillar 4; no Lean 4 NP-hardness reduction is
claimed in this paper.
Artifact Availability and AI Disclosure.
All Lean 4 proofs, the zero-float Python
certifier, the 6/6 red-team test suite, the figure generator, and
verification_report.json
are publicly archived under the MIT License at https://github.com/lluiseriksson/
connectivity-switching-matroid-certificates-v2
(release
v1.0.0,
with
automated
GitHub Actions CI verifying Lean 4.36.0 -DwarningAsError=true and all Python tests).
This
manuscript is released under CC-BY-4.0. Portions of the Lean 4 proof engineering, verification
harness, and manuscript drafting were assisted by Google Antigravity; all mathematical claims
are independently machine-checked by the Lean 4.36.0 kernel and deterministic zero-float
software.
References
[1] J. Edmonds. Submodular functions, matroids, and certain polyhedra. In Combinatorial
Structures and Their Applications, pages 69–87. Gordon and Breach, New York, 1970.
[2] E. L. Lawler. Matroid intersection algorithms. Mathematical Programming, 9(1):31–56, 1975.
[3] J. Oxley. Matroid Theory, 2nd edition. Oxford University Press, Oxford, 2011.
[4] A. Schrijver. Combinatorial Optimization: Polyhedra and Eﬀiciency, Volume B: Matroids,
Trees, Stable Sets. Springer, Berlin, 2003.
9
