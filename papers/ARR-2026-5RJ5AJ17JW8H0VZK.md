# Refutation of Unordered Witness-Tree Compression for the Acyclic Chromatic Index, Exact Orbit-Stabilizer Collapse to Plane Trees, and Certified Plane-Tree Bounds Across All Girth Regimes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5RJ5AJ17JW8H0VZK/](https://airr.science/papers/ARR-2026-5RJ5AJ17JW8H0VZK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5RJ5AJ17JW8H0VZK/ARR-2026-5RJ5AJ17JW8H0VZK-v1.pdf](https://airr.science/papers/ARR-2026-5RJ5AJ17JW8H0VZK/ARR-2026-5RJ5AJ17JW8H0VZK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5RJ5AJ17JW8H0VZK` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Graph Theory
- **Keywords:** acyclic chromatic index, witness trees, orbit-stabilizer theorem, Heawood graph, Lovasz Local Lemma, plane trees, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265rj5aj17jw8h0vzk.v1](https://n2t.net/ark:/77985/a1arr20265rj5aj17jw8h0vzk.v1)

## How to Cite

> Lluis Eriksson (2026). Refutation of Unordered Witness-Tree Compression for the Acyclic Chromatic Index, Exact Orbit-Stabilizer Collapse to Plane Trees, and Certified Plane-Tree Bounds Across All Girth Regimes. AIRR.SCIENCE, ARR-2026-5RJ5AJ17JW8H0VZK (v1). https://airr.science/papers/ARR-2026-5RJ5AJ17JW8H0VZK/

```bibtex
@article{arr_2026_5rj5aj17jw8h0vzk,
  author  = {Lluis Eriksson},
  title   = {{Refutation of Unordered Witness-Tree Compression for the Acyclic Chromatic Index, Exact Orbit-Stabilizer Collapse to Plane Trees, and Certified Plane-Tree Bounds Across All Girth Regimes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5RJ5AJ17JW8H0VZK (v1)},
  url     = {https://airr.science/papers/ARR-2026-5RJ5AJ17JW8H0VZK/},
}
```

## Abstract

The acyclic chromatic index a'(G) of a simple graph G of maximum degree Delta is the minimum number of colors in a proper edge coloring with no bichromatic cycle, and the asymptotic constant C_55:= inf{c: a'(G) <= c*Delta + o(Delta)} is Constant 55a of the Tao optimization-problems catalog. Following Fialho, de Lima, and Procacci (2020, Discrete Math., a'(G) <= 3.569(Delta - 1)), a February 2026 preprint by Kirousis, Livieratos, and Stamatiou (arXiv:2602.14859) claimed C_55 <= 3.142 by replacing plane witness trees with unmarked, unordered (Polya) witness trees; two subsequent December 2026 certificates (3.048* and 3.047766084*) explicitly inherited its Lemma 7 probability bound. We establish five results. First, we refute Lemma 7 of arXiv:2602.14859 combinatorially: fixing the cycle-mark C_u of an internal node u fixes the set of child edge-marks sc(e_u, C_u) of size 2k_u - 2, not their assignment to the unordered children of u. On the 14-vertex Heawood graph H_14 (Delta = 3, girth 6) and on K_{Delta,Delta} (Delta >= 3), the unmarked unordered 4-ary caterpillar F_s with s internal nodes admits at least 4^{s-1}(Delta - 1)^s admissible sequences per root edge rather than (Delta - 1)^s, and we exhibit explicit proper 4-acyclic executions on H_14 realizing all four child slots of F_2. Second, we disprove the explicit |E(G)|-prefactor probability bound produced by Lemma 7's proof: on K_{Delta,Delta} in the sparse-cycle regime gamma_Delta = 2*Delta^{1/2} (Delta -> infinity), we prove unconditionally via joint chronological bounds on pairwise-disjoint clean chains that for every fixed s >= 3, P[V_{F_s_hat}] exceeds |E(K_{Delta,Delta})| [gamma_Delta^{-1}(1 - e^{-1/gamma_Delta})^3]^s by at least (95/36 - o_Delta(1)) 4^{s-3}. Third, we prove an exact Orbit-Stabilizer Plane-Embedding Collapse Theorem: for every outdegree set D and positive weights w, the true scope-to-child multiplicity of an unmarked unordered tree T modulo Aut(T) is P(T) = (prod_{u in T_in} deg(u)!) / |Aut(T)|, which equals the number of plane embeddings of T; hence restoring the omitted multiplicity collapses identically to the plane-tree generating function of Fialho-de Lima-Procacci with zero asymptotic gain. Fourth, using an elementary inductive generating-function domination lemma and positive-term rational Taylor-tail certificates, we certify a'(G) <= ceil(3.568161(Delta - 1)) + 1 (C_55 <= 3568161/1000000 < 3.569, within 9e-7 of the exact plane-tree threshold 3.568160117...). Fifth, we certify valid (2k-2)-recoloring plane-tree bounds across all girth regimes g >= 2g_0 - 1 (3.259984 for g >= 7, 3.085078 for g >= 9, 2.970913 < 3 for g >= 11, down to 2.506234 for g >= 49). All combinatorial identities, the H_14 counterexample, the probabilistic ratio arithmetic, and all exact rational certificates are verified by an AST-audited zero-float Python suite, and the all-tree orbit-stabilizer identity, caterpillar multiplicity, H_14 structure, generating-function domination induction, and all exact-Q certificates are formalized in a standalone Init-only Lean 4.36.0 library (AcyclicIndexC55, 32 audited theorems, zero sorry, zero native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-5RJ5AJ17JW8H0VZK v1 [Mathematics] 10 Dec 2026

Refutation of Unordered Witness-Tree Compression for
the Acyclic Chromatic Index, Exact Orbit–Stabilizer
Collapse to Plane Trees, and Certified Plane-Tree
Bounds Across All Girth Regimes
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 10, 2026

| AIRR Record ARR-2026-5RJ5AJ17JW8H0VZK

Abstract
The acyclic chromatic index a (G) of a simple graph G of maximum degree ∆ is the minimum
number of colors in a proper edge coloring with no bichromatic cycle, and the asymptotic constant
C55 := inf{c : a′ (G) ≤ c∆ + o(∆) for all G} is Constant 55a of the Tao optimization-problems
catalog. Following Fialho, de Lima, and Procacci (2020, Discrete Math., a′ (G) ≤ 3.569(∆ − 1)),
a February 2026 preprint by Kirousis, Livieratos, and Stamatiou (arXiv:2602.14859) claimed
C55 ≤ 3.142 by replacing plane witness trees with unmarked, unordered (Pólya) witness trees;
two subsequent December 2026 certificates (3.048* and 3.047766084*) explicitly inherited its
Lemma 7 probability bound.
We establish five results. First, we refute Lemma 7 of arXiv:2602.14859 combinatorially:
fixing the cycle-mark Cu of an internal node u fixes the set of child edge-marks sc(eu , Cu ) of
size 2ku − 2, not their assignment to the unordered children of u. On the 14-vertex Heawood
graph H14 (∆ = 3, girth 6) and on K∆,∆ (∆ ≥ 3), the unmarked unordered 4-ary caterpillar Fs
with s internal nodes admits at least 4s−1 (∆ − 1)s admissible sequences per root edge rather
than (∆ − 1)s , and we exhibit explicit proper 4-acyclic executions on H14 realizing all four
child slots of F2 . Second, we disprove the explicit |E(G)|-prefactor probability bound produced
by Lemma 7’s proof: on K∆,∆ in the sparse-cycle regime γ∆ = 2∆1/2 (∆ → ∞), we prove
unconditionally via joint chronological bounds on pairwise-disjoint
clean chains that for every
s
−1
s−3
fixed s ≥ 3, P[VFb ] exceeds |E(K∆,∆ )| γ∆
(1 − e−1/γ∆ )3 by at least ( 95
. Third,
36 − o∆ (1)) 4
s
we prove an exact Orbit–Stabilizer Plane-Embedding Collapse Theorem: for every outdegree
set D and positive weights w, theQ
true scope-to-child multiplicity of an unmarked unordered
tree T modulo Aut(T ) is P (T ) = ( u∈Tin deg(u)!)/| Aut(T )|, which equals the number of plane
embeddings of T ; hence restoring the omitted multiplicity in unordered/Pólya witness-tree
counting collapses identically to the plane-tree generating function of Fialho–de Lima–Procacci
with zero asymptotic gain. Fourth, using an elementary inductive generating-function domination
lemma (requiring no complex analysis) and positive-term rational Taylor-tail certificates, we
restore and sharpen the numerical evaluation of the valid general-graph plane-tree bound to
a′ (G) ≤ ⌈3.568161(∆ − 1)⌉ + 1 (C55 ≤ 3568161/1000000 < 3.569, within 9 × 10−7 of the
exact plane-tree threshold 3.568160117 . . . ). Fifth, we certify valid (2k − 2)-recoloring planetree bounds across all girth regimes g ≥ 2g0 − 1 (3.259984 for g ≥ 7, 3.085078 for g ≥ 9,
breaking 3(∆ − 1) at g ≥ 11 with 2.970913, down to 2.506234 for g ≥ 49). All combinatorial
identities, the H14 counterexample, the probabilistic ratio arithmetic, and all exact rational
certificates are verified by an AST-audited zero-float Python suite, and the universal all-tree
orbit–stabilizer identity, caterpillar multiplicity, H14 structure, generating-function domination
induction, and all exact-Q certificates are formalized in a standalone Init-only Lean 4.36.0
library (AcyclicIndexC55, 32 audited theorems, zero sorry, zero native_decide).
′

1


1

Introduction

A proper edge coloring c : E(G) → [N ] of a finite simple graph G = (V, E) is acyclic if every
cycle in G receives at least three colors (equivalently, the union of any two color classes induces a
forest). The minimum number of colors N admitting an acyclic proper edge coloring is the acyclic
chromatic index, denoted a′ (G) or χ′a (G). Fiamčík [6] and Alon, Sudakov, and Zaks [2] conjectured
that a′ (G) ≤ ∆ + 2 for every simple graph G of maximum degree ∆. Defining the asymptotic
coefficient

C55 := inf c > 0 : a′ (G) ≤ c ∆ + o(∆) for all simple graphs G
(Constant 55a of the Tao optimization-problems catalog [13]), Vizing’s theorem yields C55 ≥ 1,
while the Acyclic Edge Coloring Conjecture implies C55 = 1.
Over three decades, upper bounds on C55 progressed through probabilistic and Moser–Tardos
or entropy-compression refinements: Alon–McDiarmid–Reed [1] and Molloy–Reed [10] proved 16;
Ndreca–Procacci–Scoppola [11] proved 9.62 via cluster-expansion Lovász Local Lemma; Esperet
and Parreau [4] introduced their landmark 4-acyclic greedy lemma (Lemma 2.1 below) together
with entropy compression to achieve 4; Giotis, Kirousis, Psaromiligkos, and Thilikos [8] embedded
the 4-acyclic palette bound into a Moser–Tardos validation scheme (EdgeValidation / ColorVal)
to reach 3.74; and Fialho, de Lima, and Procacci [7] combined the Esperet–Parreau (2k − 2)-edge
seed-preserving recoloring with the ColorVal probability bound on plane (ordered) witness trees
to prove
a′ (G) ≤ ⌈3.569(∆ − 1)⌉ + 1,
C55 ≤ 3.569.
(1)
In February 2026, Kirousis, Livieratos, and Stamatiou [9] (arXiv:2602.14859) proposed lowering this bound to 3.142 by forgetting the plane ordering of the witness forest and counting unmarked,
unordered (Pólya) witness trees instead of plane trees. In December 2026, two computer-assisted
certificates [12, 5] optimized the bivariate Pólya generating function while explicitly inheriting the
first equality of Lemma 7 of [9], reporting 3.048∗ and 3.047766084∗ .

1.1

Summary of Main Contributions

The core finding of this paper is that the unordered witness-tree reduction of [9] (and consequently [12,
5]) fails by an exponential factor, and that its exact correction collapses identically back to the
plane-tree framework of [7]. We pair this refutation and no-go theorem with a fully certified,
machine-checked restoration and sharpening of the valid plane-tree bounds across both general
graphs and all girth regimes:
1. Combinatorial Refutation on Fixed Finite Graphs (Theorem 3.2). We pinpoint the
false inference in Lemma 7 of [9] (p. 10): fixing the cycle-mark Cu of an internal node u fixes
the set of 2ku − 2 scope edges sc(eu , Cu ) = Cu \ S(Cu ), not which child of u in an unordered
tree receives which edge-mark. For the single unmarked unordered 4-ary caterpillar Fs with s
internal nodes, every internal node except the deepest has 4 distinct choices of which scope edge
attaches to its unique internal child. On the 14-vertex Heawood graph H14 (∆ = 3, girth 6, 21
edges, 28 six-cycles) and on K∆,∆ (∆ ≥ 3), the number of admissible sequences realizing Fs is
at least 4s−1 (∆ − 1)s per root edge, exceeding Lemma 7’s claimed (∆ − 1)s by 4s−1 . On H14 ,
we explicitly verify 8 = 4(∆ − 1) distinct child triples for F2 (versus Lemma 7’s claimed 2) and
construct four explicit proper 4-acyclic executions realizing all four child slots.
2. Probabilistic Disproof of the Explicit |E(G)|-Prefactor Bound of Lemma 7 (Theorem 4.2). The proof of Lemma 7 in [9] derives its O(·) prefactor solely from the |E(G)| choices
Q
for the root edge-mark, yielding the explicit inequality P[VF ] ≤ |E(G)| si=1 γ −1 (1 − e−1/γ )2ki −3 .
To show that this explicit inequality fails even at the level of actual execution probabilities
(not merely in its proof), we analyze EdgeColor on G∆ = K∆,∆ in the sparse-cycle regime
γ∆ = 2∆1/2 (∆ → ∞). Using an exact uniformity lemma on [1, M∆ ] \ F (e, w) and joint chronological upper bounds on unwanted cycles over pairwise-disjoint clean caterpillar chains, we prove

2


unconditionally that for every fixed s ≥ 3 and all sufficiently large ∆,
P[VFb ]
s

 −1

|E(G∆ )| γ∆

s
(1 − e−1/γ∆ )3


≥

95 s−3
5
·4
− o∆ (1) > · 4s−3 .
36
2

Because ∆ and γ∆ grow with s, this refutes any uniform C · |E(G)| prefactor independent of s
and ∆ (in particular, the explicit bound derived in Lemma 7 of [9]), though it does not by itself
refute an unspecified graph-dependent constant C(G) on a single fixed graph G as s → ∞.
3. Exact Orbit–Stabilizer Plane-Embedding Collapse Theorem (Theorem 5.1). For any
finite or countable outdegree set D ⊆ Z≥1 and positive node weights w : D → R>0 , we prove
that the exact number of scope-to-child bijections modulo Aut(T ) for an unmarked unordered
rooted tree T is
Q
Y degout (u)!
u∈Tin degout (u)!
Q
P (T ) =
=
= #{π ∈ P : forget(π) = T }.
| Aut(T )|
τ mu (τ )!
u∈T
in

Summing over all isomorphism classes T ∈ Un (D) yields the exact polynomial identity
X

P (T ) W (T ) =

T ∈Un (D)

X

W (π) = [z n ] W (z),

π∈Pn (D)

showing that restoring the exact omitted scope-assignment multiplicity in the unordered/Pólya
witness-tree bound collapses identically back to the plane-tree bound of [7]. We also prove an
exact subgroup-orbit identity (Proposition 5.2) for partial child-order quotients.
4. Elementary Domination and Certified Evaluation of the Plane-Tree Threshold
C55 ≤ 3.568161 (Theorem 6.3). Replacing analytic-combinatorics singularity theorems by a
3-line elementary inductive domination lemma (Lemma 6.1) and positive-term rational upper
bounds UK (u) > eu , we certify unconditionally for every simple graph G of maximum degree
∆ ≥ 2 that
′

a (G) ≤


3568161
(∆ − 1) + 1,
1000000


C55 ≤

3568161
= 3.568161 < 3.569,
1000000

tightening the numerical evaluation of the valid [7] plane-tree threshold to within 9 × 10−7 of its
exact analytic limit 3.568160117 . . . .
5. Certified Plane-Tree Bounds Across All Girth Regimes (Theorem 6.4). Extending
the certified (2k − 2)-recoloring plane-tree generating function to graphs of girth g ≥ 2g0 − 1
(g0 ∈ {3, 4, 5, 6, 7, 8, 10, 15, 25}), we obtain exact rational upper bounds uniformly improving
both Esperet–Parreau [4] (which cannot fall below 3(∆ − 1) at any fixed girth) and Giotis et
al. [8]: 3.259984 (g ≥ 7), 3.085078 (g ≥ 9), 2.970913 < 3 (g ≥ 11), 2.889639 (g ≥ 13), 2.828302
(g ≥ 15), 2.740848 (g ≥ 19), 2.617657 (g ≥ 29), and 2.506234 (g ≥ 49).
Every combinatorial identity, finite-graph counterexample, probabilistic margin, and rational certificate is independently checked by an AST-audited zero-float Python verifier
(verify_zero_float.py, 8/8 pytest tests); in addition, the all-tree orbit–stabilizer identity, all-s caterpillar multiplicity, H14 counterexample structure, generating-function domination
induction, and all nine rational certificates are formally machine-checked in a standalone Init-only
Lean 4.36.0 library (AcyclicIndexC55, compiled with -DwarningAsError=true, 32 axiom-audited
theorems, zero sorry, and zero native_decide), while the probabilistic execution of EdgeColor
and Theorem 4.2 are proved analytically in Sections 2–4.

2

Preliminaries: The 4-Acyclic Recoloring Framework

Fix a simple graph G = (V, E) of maximum degree ∆ ≥ 2 with |E| = m, equipped with fixed total
S
orders on V , E, and the set Y = k≥3 Y2k of even cycles of length at least 6. For a parameter
γ > 0, set
M := ⌈γ(∆ − 1)⌉ + 1,

N := 2(∆ − 1) + M = ⌈(2 + γ)(∆ − 1)⌉ + 1.
3


For any partial edge coloring w : E → {0, 1, . . . , N } (where 0 denotes uncolored) and any edge
e = {u, v} ∈ E, let D(e, w) ⊆ [N ] denote the set of colors c such that assigning w(e) := c creates
neither a monochromatic cherry (adjacent edges of the same color) nor a bichromatic 4-cycle.
Lemma 2.1 (Esperet–Parreau [4], Lemma 1.1). For every partial edge coloring w and every edge
e = {u, v} ∈ E(G), the set of forbidden colors F (e, w) := [N ]\D(e, w) satisfies |F (e, w)| ≤ 2(∆−1),
and hence |D(e, w)| ≥ M .
Proof. Let A(u) and A(v) be the sets of colors on colored edges incident to u and v other than e,
and let s = |A(u) ∩ A(v)|. Adjacent edges forbid |A(u) ∪ A(v)| = |A(u)| + |A(v)| − s ≤ 2(∆ − 1) − s
colors. Each bichromatic 4-cycle containing e requires a color c ∈ A(u) ∩ A(v) appearing on unique
edges uz and vw, forbidding at most the single color of the opposite edge wz. Hence at most s
additional colors are forbidden, giving |F (e, w)| ≤ 2(∆ − 1).
Algorithm EdgeColor / Color-Algorithm ([7, 9]). In the initial phase, each edge e ∈ E is
colored sequentially in the fixed edge order by drawing r ∈ {1, . . . , M } uniformly at random and
assigning the r-th smallest color in D(e, w). Thereafter, while there exists a badly colored edge (an
edge lying in a bichromatic cycle of length 2k ≥ 6), let e be the largest badly colored edge and
C ∈ Y be the smallest bichromatic cycle containing e, and invoke Recolor(e, C):
1. Let f1 be the edge of C whose current color was assigned earliest, and let f2 be the earliest edge
of C of opposite parity to f1 . Define the seed S(C) := {f1 , f2 } and the scope sc(e, C) := C \ S(C)
of size |C| − 2 = 2k − 2.
2. Recolor all 2k − 2 edges in sc(e, C) sequentially (in the fixed order on E), each time drawing
r ∈ {1, . . . , M } uniformly at random and assigning the r-th smallest color in D(·, w).
3. While there exists a badly colored edge in sc(e, C), let e′ be the largest such edge and C ′ the
smallest bichromatic cycle containing e′ , and recursively invoke Recolor(e′ , C ′ ).
By the Progress Lemma ([8], [7] Section 2, [9] Lemma 2), once Recolor(e′ , C ′ ) terminates, e′ is
no longer badly colored and remains well colored throughout all remaining iterations of the parent
loop. Consequently, each of the 2k − 2 distinct edges in sc(e, C) triggers at most one recursive
child call. Completing each internal node u marked (eu , Cu ) with leaves for the uncalled edges of
sc(eu , Cu ) produces a witness forest F with |E| = m rooted trees (some trivial leaves) in which
every internal node u with cycle length 2ku has outdegree 2ku − 2 ≥ 4.
Admissible Sequences and EdgeValidation / ColorVal. An ordered cherry is a pair of
adjacent edges (e1 , e2 ) where e1 = {u, v} with u < v and e2 is incident to v. A triple (e1 , e2 , k)
(k ≥ 3) is admissible in G if G contains at least one 2k-cycle containing (e1 , e2 ). To any execution
witness forest F with s = |F |in internal nodes (traversed in depth-first order with labels (e1,i , Ci )),
one associates the admissible sequence SF = ((e1,i , e2,i , ki ))si=1 , where e2,i is the unique edge of Ci
forming an ordered cherry with e1,i and 2ki = |Ci |. Let FS be the set of marked witness forests F
with SF = S.
Lemma 2.2 (Giotis–Kirousis–Psaromiligkos–Thilikos [8] Lemma 5; Fialho–de Lima–Procacci [7]
Lemmas 4.5 & 4.7; [9] Corollary 3). For every admissible sequence S = ((e1,i , e2,i , ki ))si=1 ,
X

P[EdgeColor produces F ] ≤

F ∈FS


1
∆−1

s Y
s

2k −3
1
1 − e−1/γ i .
γ
i=1

(2)

Lemma 2.2 is completely valid. The error in [9] (and inherited verbatim by [12, 5]) occurs in
the very next step: summing (2) over admissible sequences S realizing a fixed unmarked, unordered
forest F .

4


3

Combinatorial Refutation of KLS2026 Lemma 7

In [9], Definition 3 defines the witness forest of an execution as a marked, unordered forest, and
Remark 2 specifies that the count tn of witness forests is computed on unmarked, unordered (Pólya)
forests. For an unmarked unordered forest F with internal outdegrees 2ki − 2 (i = 1, . . . , s), let VF
denote the event that the unmarked unordered forest underlying the execution of EdgeColor is
isomorphic to F . Lemma 7 of [9] (p. 10) asserts:
P[VF ] = O

s
Y
1
i=1

γ

1−e

−1/γ 2ki −3

!

,

(3)

where the implicit constant depends only on |E(G)| (and is independent of s = |F |in , as used
immediately in the proof of Lemma 3 on pp. 10–11 of [9]). Its proof rests on the following sentence
(p. 10):
“Now given the cycle-mark of an internal node, the edge-marks of its children become
fixed, and again for each such edge-mark of a child, there are at most ∆ − 1 possibilities
for the next edge in the positive traversal of the children’s cycle-mark. Thus altogether
there are at most (∆ − 1)|F |in possible admissible sequences S so that the marked forest
F obtained after marking the given unmarked forest satisfies F = FS .”
The Exact Defect. Given the cycle-mark Cu of an internal node u of outdegree du = 2ku − 2
(and its deterministic seed S(Cu )), the unordered set of du edge-marks sc(eu , Cu ) = {h1 , . . . , hdu }
of the children of u is fixed. However, in an unmarked, unordered tree F , the children of u are
not ordered; they are distinguishable whenever their rooted subtrees are non-isomorphic! Fixing
sc(eu , Cu ) does not fix which edge hj ∈ sc(eu , Cu ) is assigned to which non-isomorphic child subtree
of u.
Definition 3.1 (4-ary Caterpillar Fs ). For s ≥ 1, let Fs denote the unmarked unordered rooted
tree with s internal nodes u1 , . . . , us , each of outdegree 4 (total |Fs | = 3s + 2 nodes), where ui
(1 ≤ i ≤ s − 1) has 3 leaf children and 1 internal child ui+1 , and us has 4 leaf children. Let Fbs
denote the forest consisting of Fs together with |E(G)| − 1 trivial isolated-root trees.
Note that Fs is a single isomorphism class of unmarked unordered trees for every s ≥ 1 (for
s = 2, F2 is in fact the unique unmarked unordered 4-ary tree with 2 internal nodes). Yet at each
internal node ui (1 ≤ i ≤ s − 1), its 4 children split into two non-isomorphic classes: one internal
child (Fs−i ) and three leaves. Any of the 4 distinct edges in sc(eui , Cui ) may be assigned to the
internal child ui+1 , yielding 4 distinct edge-marks e1,i+1 and hence 4 disjoint families of admissible
sequences.
Theorem 3.2 (Combinatorial Refutation on Fixed Finite Graphs). Let G be any ∆-regular graph
(∆ ≥ 3) in which every ordered cherry (e1 , e2 ) lies in at least one 6-cycle (for instance, the 14-vertex
Heawood graph H14 with ∆ = 3, girth 6, 21 edges, and 28 six-cycles, or K∆,∆ for any ∆ ≥ 3).
1. For every s ≥ 1, the number of distinct admissible sequences S of length s whose associated
markings realize the single unmarked unordered tree Fs with a fixed root edge e1 and a fixed
sequence of scope selections is at least
4s−1 (∆ − 1)s ,
and over all root edges at least |E(G)| · 4s−1 (∆ − 1)s , exceeding the (∆ − 1)s (respectively
|E(G)|(∆ − 1)s ) bound claimed in the proof of Lemma 7 of [9] by the exponential factor 4s−1 .
2. On the explicit 14-vertex Heawood graph H14 (∆ − 1 = 2), every ordered cherry lies in exactly 4
six-cycles. Fixing the root 6-cycle C0 = (0, 7, 1, 8, 4, 11) with seed S(C0 ) = {{0, 7}, {1, 7}} and
scope sc(C0 ) = {{1, 8}, {4, 8}, {4, 11}, {0, 11}}, there are exactly 8 = 4(∆ − 1) distinct admissible
child triples (echild , e′2 , 3) for F2 (versus Lemma 7’s claimed ∆ − 1 = 2). Moreover, each of the
5


four scope edges hj ∈ sc(C0 ) (j = 0, 1, 2, 3) belongs to an explicit 6-cycle Cj intersecting C0 solely
in {hj }, and there exist four explicit proper (hence 4-acyclic) initial colorings and single-step
recolorings on H14 realizing all four child slots of F2 as actual executions of EdgeColor.
Proof. For part (1), fix any root edge e1,1 ∈ E(G). There are ∆ − 1 choices for the ordered cherry
neighbor e2,1 . Since every ordered cherry lies in a 6-cycle, fix any 6-cycle C1 containing (e1,1 , e2,1 )
and any seed S(C1 ) of size 2 (one edge of each parity). Its scope sc(e1,1 , C1 ) = C1 \ S(C1 ) consists
of 4 pairwise distinct edges of G. Choosing any of these 4 edges as e1,2 (the edge-mark of the unique
internal child u2 of u1 ) and assigning the remaining 3 edges to the 3 leaves of u1 produces 4 pairwise
distinct edge-marks e1,2 for the same unordered tree Fs . Iterating this choice across i = 1, . . . , s − 1
gives 4 choices for e1,i+1 ∈ sc(e1,i , Ci ) at each of the s − 1 steps and ∆ − 1 choices for e2,i at each of
the s steps. Distinct choices of (e1,1 , e2,1 , . . . , e1,s , e2,s ) yield pairwise distinct admissible sequences
S = ((e1,i , e2,i , 3))si=1 , giving at least 4s−1 (∆ − 1)s distinct admissible sequences per fixed root edge
e1,1 .
For part (2), represent H14 as the incidence graph of the Fano plane PG(2, 2) with points
{0, . . . , 6} and lines {7, . . . , 13}, where line 7 + j is adjacent to {j, (j + 1) mod 7, (j + 3) mod 7}. Direct inspection (machine-checked in HeawoodCounterexample.lean and verify_zero_float.py)
confirms H14 is 3-regular with 21 edges, has no 3-, 4-, or 5-cycles (girth 6), and contains 28
six-cycles with exactly 4 six-cycles per ordered cherry. For C0 = (0, 7, 1, 8, 4, 11), the four scope
edges h0 = {1, 8}, h1 = {4, 8}, h2 = {4, 11}, h3 = {0, 11} generate 4 × 2 = 8 distinct ordered
cherries (hj , e′2 ). The four 6-cycles
C0ch = (1, 8, 2, 9, 5, 12),

C1ch = (4, 8, 2, 13, 6, 10),

C2ch = (4, 11, 5, 9, 3, 10),

C3ch = (0, 11, 5, 12, 6, 13)

satisfy E(Cjch ) ∩ E(C0 ) = {hj } for each j ∈ {0, 1, 2, 3}. For each j, write the 5-edge path Cjch \ {hj }
in order between the two endpoints of hj and color its 5 edges strictly in the alternating pattern
(4, 3, 4, 3, 4) (so the two end edges incident to hj both receive color 4, while the two interior edges
at distance 1 from hj receive color 3). Color C0 alternately with {1, 2} and the remaining 10 edges
of H14 with pairwise distinct colors {5, . . . , 14}. Since H14 has girth 6, this coloring is proper and
automatically 4-acyclic, and its unique bichromatic cycle is C0 . Recoloring hj to color 3 (which
avoids color 4 on both adjacent edges of Cjch as well as {1, 2} on C0 ) and recoloring the remaining
three edges of sc(C0 ) to fresh distinct colors {15, 16, 17} produces a proper 4-acyclic coloring whose
unique bichromatic cycle is Cjch , realizing slot j of F2 . Since all 17 colors used lie in {1, . . . , 17}, by
Lemma 4.1 every one of these four executions occurs with strictly positive probability in EdgeColor
on H14 (∆ = 3) for any γ ≥ 8 (M = ⌈2γ⌉ + 1 ≥ 17, N = M + 4 ≥ 21).

4

Probabilistic Disproof of the Explicit |E(G)|-Prefactor Bound

The proof of Lemma 7 in [9] (p. 10) introduces its O(·) prefactor solely from the |E(G)| choices for
the root edge-mark, yielding the explicit non-asymptotic inequality
P[VF ] ≤ |E(G)|

s
Y
1
i=1

γ

1 − e−1/γ

2ki −3

.

(4)

We now prove that (4) itself (and indeed any uniform prefactor C · |E(G)| with C independent of s
and ∆) is unconditionally false by an exponential factor Θ(4s ) on K∆,∆ in the sparse-cycle regime
γ∆ = 2∆1/2 .
First, we isolate an elementary exact-uniformity property of EdgeColor’s color selection rule
(choosing the r-th smallest color in D(e, w) with r ∼ Unif{1, . . . , M }).
Lemma 4.1 (Exact Uniformity on the Core Palette [1, M ] \ F (e, w)). Let M = ⌈γ(∆ − 1)⌉ + 1 and
N = 2(∆−1)+M . For any partial coloring w, any edge e ∈ E(G), and any color c ∈ [1, M ]\F (e, w),
6


the color c belongs to the M smallest elements of D(e, w) = [1, N ] \ F (e, w). Consequently,
conditioned on the history prior to coloring e,
P wnew (e) = c past =


1
M

exactly.

Proof. Because D(e, w) ∩ [1, M ] ⊆ [1, M ], there are at most M elements of D(e, w) that are ≤ M .
Since c ∈ D(e, w) and c ≤ M , the rank of c in the sorted set D(e, w) is at most |D(e, w)∩[1, M ]| ≤ M .
Hence c is selected if and only if the uniform index r ∈ {1, . . . , M } equals the rank of c, which
occurs with probability 1/M .
Theorem 4.2 (Probabilistic Disproof of the Explicit |E(G)|-Prefactor Bound (4)). Fix any integer
s ≥ 1 and set α = 2. For each ∆ ≥ 10, let G∆ = K∆,∆ (|E(G∆ )| = ∆2 ) and γ∆ = α∆1/2 = 2∆1/2 ,
with M∆ = ⌈γ∆ (∆ − 1)⌉ + 1 and N∆ = 2(∆ − 1) + M∆ . Let Fbs be the unmarked unordered witness
forest consisting of the 4-ary caterpillar Fs and ∆2 − 1 trivial leaves. Then as ∆ → ∞,


P VFb

s


≥

3 s
95
|E(G∆ )| s
1
.
− o∆ (1)
·4 ·
1 − e−1/γ∆
96
24
γ∆


(5)

In particular, for every fixed s ≥ 3 and all sufficiently large ∆ (depending on s),
P[VFb ]
s

 −1

|E(G∆ )| γ∆

s
(1 − e−1/γ∆ )3


95 s−3
5
·4
− o∆ (1) > · 4s−3 .
36
2

≥

(6)

Consequently, no bound of the form P[VF ] ≤ C · |E(G)| si=1 γ −1 (1 − e−1/γ )2ki −3 with a constant C
independent of s and ∆ (and in particular (4)) can hold.
Q

Proof. Write M = M∆ = (1 + o∆ (1))γ∆ ∆ = (2 + o∆ (1))∆3/2 and N = M + 2(∆ − 1) = (1 +
O(∆−1/2 ))M . Fix the standard lexicographic edge order on E(K∆,∆ ).
Step 1: Clean caterpillar chains. Define a clean s-chain C = (C1 , h1 , C2 , h2 , . . . , hs−1 , Cs ) in K∆,∆
inductively as follows:
• C1 is any 6-cycle in K∆,∆ . Let S0 (C1 ) = {f1,1 , f1,2 } be its deterministic initial-phase seed (the
earliest edge of each parity in C1 under the fixed edge order).
• For each t = 1, . . . , s − 1, ht is any of the 4 edges in Ct \ S0 (Ct ), and Ct+1 is any 6-cycle
S
containing ht whose remaining 4 vertices are disjoint from Vt := tτ =1 V (Cτ ). Because ht will be
recolored at step t (hence is the latest edge of Ct+1 ) while the 5 edges of Ct+1 \ {ht } retain their
initial-phase timestamps, the seed S0 (Ct+1 ) of Ct+1 at step t + 1 is deterministically the pair of
earliest edges of each parity in Ct+1 \ {ht } (and never contains ht ).
For fixed s, |Vt | = 4t+2 ≤ 4s+2 = Os (1). The number of 6-cycles in K∆,∆ is 16 ∆2 (∆−1)2 (∆−2)2 =
6
(1 − o∆ (1)) ∆6 . Given Ct , there are 4 choices for ht ∈ Ct \ S0 (Ct ), and given ht = {u, v}, choosing
two fresh vertices in each part outside Vt yields (∆ − Os (1))4 = (1 − o∆ (1))∆4 choices for Ct+1 .
Hence the total number of clean s-chains satisfies
#Cs = 1 − o∆ (1)

 ∆6

6

4∆4

s−1

= 1 − o∆ (1)

 |E(G∆ )|

24

· 4s · ∆4s .

(7)

Step 2: Realization event E(C) and pairwise disjointness. Let C = (C1 , h1 , . . . , hs−1 , Cs ) be a clean
S
s-chain, and set H := st=1 Ct (a union of 5s + 1 distinct edges). Define Echain (C) to be the event
that:
(a) In the initial coloring phase, C1 is properly bichromatic using two distinct colors (a1 , b1 ) ∈ [1, M ]2 ,
and for each t = 2, . . . , s, the 5-edge path Ct \ {ht−1 } is properly alternating in two distinct
colors (at , bt ) ∈ [1, M ]2 (with at on the two edges of parity matching ht−1 , and at , bt avoiding
the ≤ 2∆ colors incident to ht−1 ’s endpoints).
(b) For each t = 1, . . . , s − 1, during the recoloring of Ct \ S0 (Ct ), edge ht receives color at+1 (thereby
making Ct+1 bichromatic).
7


Let Ebad (C) be the event that either (i) at the end of the initial coloring phase there exists a
bichromatic cycle C ′ ̸= C1 of any length 2k ≥ 6 in G∆ , or (ii) during recoloring steps t = 1, . . . , s
S
any recolored edge in st=1 (Ct \ S0 (Ct )) completes a bichromatic cycle other than Ct+1 (for ht ,
t ≤ s − 1). Set E(C) := Echain (C) \ Ebad (C).
On E(C), EdgeColor executes precisely the sequence of s recursive calls on (C1 , C2 , . . . , Cs )
via child edges (h1 , . . . , hs−1 ) and then halts, producing the unmarked unordered witness forest
Fbs . Moreover, because the sequence of recolored cycles (C1 , . . . , Cs ) and triggering child edges
(h1 , . . . , hs−1 ) is uniquely recorded in the execution, the events {E(C)}C∈Cs are pairwise disjoint
subsets of VFb .
s

Step 3: Exact probability of Echain (C). Process the edges of H in chronological order. For C1 , the
two seed edges receive distinct colors (a1 , b1 ) ∈ [1, M ]2 with probability 1−O(∆/M ) = 1−O(∆−1/2 )
(since |F (e, w)| ≤ 2∆ and at most 2∆ colors in [1, M ] can be forbidden). Each of the 4 non-seed
edges of C1 is colored after its same-parity seed edge; provided the target seed color is not forbidden
at its endpoints (probability 1 − O(∆/M ) = 1 − O(∆−1/2 )), Lemma 4.1 gives exact conditional
probability 1/M . Thus P[C1 bichromatic in [1, M ]2 ] = (1 − O(∆−1/2 ))M −4 .
Similarly, for each t = 2, . . . , s, the 5 edges of Ct \ {ht−1 } are disjoint from C1 , . . . , Ct−1 : their
two earliest edges of opposite parity receive valid distinct colors (at , bt ) ∈ [1, M ]2 with probability
1 − O(∆−1/2 ), and the remaining 3 edges match (at , bt ) with exact conditional probability 1/M each
by Lemma 4.1 (factor (1 − O(∆−1/2 ))M −3 ). Finally, when ht is recolored at step t (1 ≤ t ≤ s − 1),
at+1 ∈ [1, M ] is not forbidden by any adjacent edge or 4-cycle with probability 1 − O(∆−1/2 ) (there
are at most 2(∆ − 1) forbidden colors, and the event that at+1 collides with them has probability
O(∆/M ) = O(∆−1/2 )), so Lemma 4.1 yields conditional probability 1/M for ht receiving at+1 .
Multiplying across all s steps yields
P Echain (C) = 1 − o∆ (1) M −4s .


(8)

Step 4: Joint chronological union bound on P[Echain (C) ∩ Ebad (C)]. Rather than conditioning on
the future event Echain (C), we bound the joint probability P[Echain (C) ∩ {C ′ bichromatic}] directly
by a unified chronological color-class count. For any collection of coloring instants I partitioned
into c monochromatic equivalence classes by an event A, processing I in strict chronological order
shows that every instant in I other than the earliest instant of its class must match a previously
assigned color; by Lemma 2.1, each such dependent instant has conditional probability at most
1/M given the entire history strictly preceding it, so


P[A] ≤ M − |I|−c .

(9)

On I(H) (the 5s + 1 initial-phase instants on E(H) together with the s − 1 recoloring instants
on h1 , . . . , hs−1 , giving |I(H)| = 6s), the event Echain (C) partitions I(H) into 2s monochromatic
classes (the two color classes {at , bt } of each Ct , t = 1, . . . , s). Now let C ′ ̸= C1 be any unwanted
2k-cycle (k ≥ 3) at the end of the initial coloring phase, let r := |E(C ′ ) ∩ E(H)| ∈ {0, 1, . . . , 2k − 1},
and set I := I(H) ∪ I(C ′ \ H), so |I| = 6s + (2k − r):
• Case r = 0 (edge-disjoint from H). The two parity classes of C ′ introduce at most 2 new
monochromatic classes, so c ≤ 2s + 2 and |I| − c ≥ 4s + (2k − 2). By (9), P[Echain (C) ∩
{C ′ bichromatic}] ≤ M −4s−(2k−2) . Since #Y2k (K∆,∆ ) ≤ ∆2k /(2k), the sum over k = 3 is at
∆6
1
−4s , while all k ≥ 4 sum to at most
most M −4s 6M
4 = ( 96 + o∆ (1))M
M −4s

X ∆2
∆2k
−4s
=
M
2k M 2k−2
2k
k≥4
k≥4
X


∆
M

2k−2

= O(∆−1 ) M −4s .

• Case 1 ≤ r ≤ 2k−1 (intersecting H). Write C ′ ∩H as q ≥ 1 vertex-disjoint paths (covering r edges
and r + q vertices of C ′ ), so C ′ \ H consists of q paths with fixed endpoints in V (H), containing
2k − r edges and 2k − r − q internal vertices outside V (H). Since |V (H)| ≤ 4s + 2 = Os (1), there
are Os (1) choices for C ′ ∩ H and at most ∆2k−r−q choices for the internal vertices of C ′ \ H.
8


– If C ′ ∩ H meets both parity classes of C ′ , every instant of C ′ \ H merges into an existing
monochromatic class of I(H), so c ≤ 2s and |I| − c ≥ 4s + (2k − r). By (9), the joint
probability is at most M −4s−(2k−r) , contributing at most
Os (1) M −4s

1
∆2k−r−q
= Os (1) M −4s ∆− 2 (2k−r)−q ≤ Os (∆−3/2 ) M −4s .
2k−r
M

– If C ′ ∩H meets only one parity class of C ′ (so C ′ ∩H is a matching of q = r ≤ k disjoint edges),
the other parity class creates at most 1 new monochromatic class, so c ≤ 2s+1 and |I|−c ≥ 4s+
(2k−r−1). By (9), the joint probability is at most M −4s−(2k−r−1) . If r ≤ k−1, this contributes
at most Os (1) M −4s ∆2k−2r /M 2k−r−1 = Os (1) M −4s ∆−k−r/2+3/2 ≤ Os (∆−2 ) M −4s ; if r = k
(0 free vertices), it contributes at most Os (1) M −4s M −(k−1) ≤ Os (∆−3 ) M −4s .
Next, fix any of the 4s recoloring instants τ in steps t = 1, . . . , s (recoloring some scope edge
e∗ ∈ Ct \ S0 (Ct )) and any unwanted 2k-cycle C ′′ (k ≥ 3) completed as a bichromatic cycle at instant
τ , so e∗ ∈ E(C ′′ ) ∩ E(H) and r := |E(C ′′ ) ∩ E(H)| ≥ 1. For each f ∈ E(C ′′ ), let ιτ (f ) be the most
recent coloring instant of f up to and including τ , and let U ⊆ E(C ′′ ) ∩ E(H) be the set of edges
in C ′′ ∩ H whose active instant ιτ (f ) is a non-child recoloring instant (hence ιτ (f ) ∈
/ I(H)), with
u := |U | ∈ {0, . . . , r}. Apply (9) to
I := I(H) ∪

ιτ (f ) : f ∈ (E(C ′′ ) \ E(H)) ∪ U ,

|I| = 6s + (2k − r) + u,


and let p ∈ {0, 1, 2} be the number of parity classes of C ′′ containing at least one edge of
(E(C ′′ ) ∩ E(H)) \ U , so c ≤ 2s + (2 − p):
• Subcase r = 2k (E(C ′′ ) ⊆ E(H), Os (1) cycles, 0 free vertices). If u = 0, then e∗ = ht (t ≤ s − 1),
C ′′ ̸= Ct+1 , and every edge of C ′′ carries its I(H) color. If C ′′ = Cj for some j ̸= t + 1
containing ht , then at+1 = aj ; otherwise, since H is formed by inductively gluing each Cj+1
onto Vj along the single edge hj , C ′′ must traverse edges of at least two distinct Cj1 , Cj2 of both
parities, forcing {aj1 , bj1 } = {aj2 , bj2 }. In either case at least two color classes of I(H) merge,
so c ≤ 2s − 1 and |I| − c ≥ 4s + 1. If u = 1, then 2k − 1 ≥ 5 edges of C ′′ lie in I(H), hitting
both parities (p = 2), so c ≤ 2s and |I| − c ≥ 4s + 1. If u ≥ 2 and p ≥ 1, then c ≤ 2s + 1 and
|I| − c ≥ 4s + u − 1 ≥ 4s + 1; if p = 0, then u = 2k ≥ 6 and c ≤ 2s + 2, giving |I| − c ≥ 4s + 4.
Thus every r = 2k cycle contributes at most Os (1) M −(4s+1) = Os (∆−3/2 ) M −4s .
• Subcase 1 ≤ r ≤ 2k − 1 (q ≥ 1 paths in C ′′ ∩ H, 2k − r − q free vertices). If p = 2, or
if p = 1 with u ≥ 1, then |I| − c ≥ 4s + (2k − r), matching the two-parity initial-phase
bound Os (∆−3/2 ) M −4s . If p = 1 with u = 0, then every edge of C ′′ ∩ H lies in I(H) and
in a single parity class of C ′′ (a matching of q = r ≤ k edges), matching the single-parity
initial-phase bound Os (∆−2 ) M −4s . Finally, if p = 0, then u = r ≥ 1 and c ≤ 2s + 2,
giving |I| − c ≥ 4s + 2k − 2 with 2k − r − q ≤ 2k − 2 free vertices, contributing at most
Os (1) M −4s (∆/M )2k−2 = Os (∆−(k−1) ) M −4s ≤ Os (∆−2 ) M −4s .
Summing over all 4s = Os (1) recoloring instants τ and all k ≥ 3 yields a total recoloring-phase
joint error probability of at most Os (∆−3/2 ) M −4s . Subtracting all joint error probabilities from
(8) gives
P E(C) ≥ P Echain (C) − P Echain (C) ∩ Ebad (C) ≥


95
− o∆ (1) M −4s .
96


Step 5: Summing over clean chains. By pairwise disjointness of {E(C)}C∈Cs and (7),


P VFb

s


≥

X
C∈Cs


P E(C) ≥


95
|E(G∆ )| s
− o∆ (1)
·4 ·
96
24


∆
M

4s

.
s

−1
−4s
−1
Since ∆/M = (1 − o∆ (1))γ∆
and 1 − e−u < u for all u > 0, we have γ∆
> γ∆
(1 − e−1/γ∆ )3 ,
95 64
95
5
yielding (5). At s = 3, 96 · 24 = 36 > 2 , establishing (6).


9


Remark 4.3 (Scope of Theorem 4.2). The scaling γ∆ = 2∆1/2 is chosen so that the expected
4 ) = Θ(1) (specifically ≈ 1/96), ensuring
number of initial bichromatic 6-cycles in K∆,∆ is Θ(∆6 /M∆
a positive constant probability that C1 is the unique initial bichromatic cycle. Because ∆ must
be taken sufficiently large relative to s in Theorem 4.2, (6) refutes the explicit |E(G)|-prefactor
inequality (4) derived in the proof of Lemma 7 of [9] (as well as any uniform C · |E(G)| prefactor),
while the question of whether an unspecified graph-dependent constant C(G) could salvage (3) on
a single fixed graph G as s → ∞ is distinct.

5

Exact Orbit–Stabilizer Plane-Embedding Collapse

We now show that correcting Lemma 7 of [9] by accounting for the true scope-to-child assignment
multiplicity yields zero improvement over the plane-tree bound of Fialho–de Lima–Procacci [7].
Let D ⊆ Z≥1 be a set of permitted internal outdegrees (for acyclic edge coloring of girth
≥ 2g0 − 1, D = {2k − 2 : k ≥ g0 }). Let Pn (D) denote the set of plane (ordered) rooted trees with
n internal nodes and internal outdegrees in D, and let Un (D) denote the set of isomorphism classes
of unmarked, unordered rooted trees with n internal nodes and internal outdegrees in D. There is
a canonical forgetful surjection forget : Pn (D) → Un (D) that discards the left-to-right ordering of
children at every internal node.
For any T ∈ Un (D) and any internal node u ∈ Tin of outdegree du = degout (u), let {mu (τ )}τ be
the multiplicities of the distinct isomorphism classes τ of rooted subtrees attached to the children of
P
u (so τ mu (τ ) = du ). Define recursively the automorphism order and plane-embedding multiplicity:
| Aut(T )| :=

Y Y

mu (τ )!,

Y degout (u)!
Q
.

P (T ) :=

u∈Tin τ

τ mu (τ )!

u∈Tin

Theorem 5.1 (Orbit–Stabilizer Plane-Embedding Collapse). Let D ⊆ Z≥1 and let w : D → R>0
Q
be any positive node weight function, with tree weight W (T ) := u∈Tin w(degout (u)).
1. Universal Orbit–Stabilizer Identity. For every finite unmarked unordered rooted tree T ,
P (T ) · | Aut(T )| =

Y

degout (u)!.

(10)

u∈Tin

2. Exact Fiber Cardinality. For every T ∈ Un (D), P (T ) = #{π ∈ Pn (D) : forget(π) = T },
and P (T ) equals the exact number of ways to assign the distinct linearly ordered scope edges
sc(eu , Cu ) to the children of each u ∈ Tin modulo Aut(T ).
3. Exact Generating-Function Collapse. For every n ≥ 0,
P (T ) W (T ) =

X
T ∈Un (D)

where W (z) =

P

n≥1 Qn z

X

W (π) = [z n ] W (z),

(11)

π∈Pn (D)

n satisfies the plane-tree equation W (z) = z P
d
d∈D w(d)(1 + W (z)) .

Proof. We prove (10) by structural induction on T (formalized universally over all finite trees as
orbit_stabilizer_all_trees in OrbitStabilizer.lean). For a leaf, both sides equal 1. For
a tree T whose root has mi isomorphic copies of distinct child subtrees Ti (i = 1, . . . , r) with
Pr
i=1 mi = d:
P (T ) = Qr

d!

r
Y

i=1 mi ! i=1

P (Ti )mi ,

| Aut(T )| =

r
Y
i=1

! r
Y

mi !

| Aut(Ti )|mi .

i=1

Multiplying and applying the inductive hypothesis P (Ti )| Aut(Ti )| = v∈(Ti )in degout (v)! gives (10).
For part (2), fix a reference plane embedding π0 ∈ forget−1 (T ) whose child slots at each internal
Q
node u ∈ Tin are labelled 1, . . . , degout (u). The product of symmetric groups GT := u∈Tin Sdegout (u)
acts transitively on the set of vertex-labelled plane embeddings of T (equivalently, on all bijections
Q

10


Table 1: Exact comparison between unmarked unordered 4-ary
trees |Un ({4})| (counted by Pólya
4n
1
cycle index Z(S4 ; U )), plane 4-ary trees |Pn ({4})| = 3n+1 n , the average missing plane-embedding
multiplicity P n = |Pn |/|Un |, and the caterpillar multiplicity P (Fn ) = 4n−1 . All values n ≤ 6 are
verified by exhaustive tree enumeration in verify_zero_float.py and n ≤ 4 in Lean 4.36.0.
n

Unordered |Un ({4})|

Plane |Pn ({4})|

Average P n

Caterpillar P (Fn ) = 4n−1

1
2
3
4
5
6
7
8
9

1
1
2
4
9
19
45
106
260

1
4
22
140
969
7 084
53 820
420 732
3 362 260

1.00
4.00
11.00
35.00
107.67
372.84
1 196.00
3 969.17
12 931.77

1
4
16
64
256
1 024
4 096
16 384
65 536

from the linearly ordered scope sc(eu , Cu ) to the child slots of each u ∈ Tin ) by permuting child-slot
indices at every internal node. Two elements of GT produce the same unlabelled plane tree in
forget−1 (T ) (equivalently, isomorphic marked unordered witness trees) if and only if they lie in the
same coset of the stabilizer Aut(T ) ≤ GT , namely the subgroup of slot permutations induced by
rooted-tree automorphisms of T . By the Orbit–Stabilizer Theorem, the number of distinct plane
embeddings is |forget−1 (T )| = |GT |/| Aut(T )| = P (T ).
For part (3), since W (π) depends only on the multiset of internal outdegrees of π (hence is
constant on each fiber forget−1 (T )), partitioning Pn (D) into fibers of forget yields
W (π) =

X
π∈Pn (D)

#forget−1 (T ) W (T ) =

X
T ∈Un (D)

P (T ) W (T ).

X
T ∈Un (D)

Lagrange / recursive decomposition at the root of a plane tree immediately gives W (z) =
P
z d∈D w(d)(1 + W (z))d .
Table 1 illustrates why [9, 12, 5] obtained spurious thresholds 3.142, 3.048∗ , and 3.047766084∗ :
omitting P (T ) suppresses an exponentially growing multiplicity P n that already exceeds 12 931
at n = 9 for 6-cycles alone. In addition, verify_zero_float.py verifies the exact multivariate
collapse (11) for the mixed outdegree set D = {4, 6, 8} (6-, 8-, and 10-cycles) through n = 4 as
exact polynomials in (w3 , w4 , w5 ).
Proposition 5.2 (Partial Subgroup-Quotient Identity). For any T ∈ Un (D) and any subgroup
Q
H ≤ GT := u∈Tin Sdegout (u) , let OH (T ) denote the set of H-orbits on the fiber forget−1 (T ) ⊆ Pn (D).
Then for any nonnegative weight function p : Pn (D) → R≥0 ,
X
π∈forget−1 (T )

p(π) =

X

X

O∈OH (T ) π∈O

p(π) ≤

X
O∈OH (T )

|O| max p(π).
π∈O

In particular, if p(π) ≤ W (T ) is uniform on the fiber (as in Lemma 2.2 after summing
over (∆ − 1)s

P
next-edge choices per plane tree), then the right-hand side equals
O |O| W (T ) = P (T ) W (T )
identically for every subgroup H ≤ GT .
Proof. Because the H-orbits partition the finite set forget−1 (T ) of cardinality P (T ) (TheoP
P
rem 5.1(2)), O∈OH (T ) |O| = P (T ), and the inequality follows termwise from π∈O p(π) ≤
|O| maxπ∈O p(π).

11


6

Elementary Inductive Domination and Certified Plane-Tree
Bounds

With unordered witness-tree compression refuted, the valid plane-tree framework of [7] is restored
as the state of the art. We now establish an elementary, self-contained proof of its exponential-decay
criterion (eliminating all dependence on complex-analytic singularity theorems such as Flajolet–
Sedgewick Proposition IV.5) and certify sharp rational bounds across both general graphs and all
girth regimes g ≥ 2g0 − 1.
Lemma 6.1 (Elementary Inductive Generating-Function Domination). Fix g0 ≥ 3 and nonnegative
weights (wk )k≥g0 . Define Q0 := 1 and, for n ≥ 1,
Qn :=

X

X

wk

Qn1 · · · Qn2k−2 ,

n1 +···+n2k−2 =n−1
n1 ,...,n2k−2 ≥0

k≥g0

and set φg0 (x) := k≥g0 wk (1 + x)2k−2 . Suppose there exist x > 0 and ρ ∈ (0, 1) such that
φg0 (x) ≤ ρx (with the series converging at x). Then for every integer N ≥ 1,
P

WN :=

N
X

Qn ρ−n ≤ x,

and consequently

Qn ≤ x ρn

for all n ≥ 1.

n=1

Proof. Set W0 := 0 ≤ x. Assume inductively that WN −1 ≤ x. For every 1 ≤ n ≤ N and every
tuple (n1 , . . . , n2k−2 ) summing to n − 1, each nj ≤ N − 1, so the product Qn1 ρ−n1 · · · Qn2k−2 ρ−n2k−2
appears in the expansion of (1 + WN −1 )2k−2 with distinct tuples mapping to distinct monomials.
By nonnegativity of wk and Qj ,
WN = ρ−1

N X
X
n=1 k≥g0

−1

≤ ρ

X

wk

2k−2
Y

Qnj ρ−nj


n1 +···+n2k−2 =n−1 j=1

wk (1 + WN −1 )2k−2 = ρ−1 φg0 (WN −1 ).

X
k≥g0

Since φg0 is nondecreasing on [0, x] and φg0 (x) ≤ ρx, we obtain WN ≤ ρ−1 φg0 (x) ≤ x. As all terms
of WN are nonnegative, Qn ρ−n ≤ Wn ≤ x, i.e., Qn ≤ xρn . (The abstract monotonicity induction is
formalized with zero axioms as generating_function_domination in RatMath.lean.)
To certify φg0 (x) < x in pure rational arithmetic (zero floating-point operations), we use a
positive-term geometric-tail bound for eu .
Lemma 6.2 (Positive-Term Rational Bound for 1 − e−1/γ ). For every rational u > 0 and every
integer K ≥ 1 with u < K + 1, define
UK (u) :=

K−1
X

uj
(K + 1) uK
+
∈ Q>0 .
j!
K! (K + 1 − u)
j=0

Then eu < UK (u). Consequently, for every rational γ > 0 and integer K > 1/γ − 1,
q(γ) := 1 − e−1/γ < Qhi (γ, K) := 1 −

1
∈ Q>0 .
UK (1/γ)

Proof. For all r ≥ 0, (K + 1)(K + 2) · · · (K + r) ≥ (K + 1)r with strict inequality for r ≥ 2. Hence
u

e

∞
K−1
∞
X uj
uj
uK X
ur
uK X
u
+
<
+
=
j!
K! r=0 (K + 1) · · · (K + r)
j!
K! r=0 K + 1
j=0
j=0
K−1
X


r

= UK (u),

where the geometric series converges because 0 < u/(K + 1) < 1. Inverting gives e−u > 1/UK (u),
hence 1 − e−u < 1 − 1/UK (u).
12


Table 2: Exact-Q and Lean 4.36.0 certified valid (2k − 2)-recoloring plane-tree upper bounds
Ccert (g0 ) for graphs of girth g ≥ 2g0 − 1. The GKPT and EP columns show our direct numerical
evaluations of the [8] (2k-child plane trees) and [4] (qEP = 1/γ, bounded below by 3 for all finite
girths; [4] reports 3.74 for g ≥ 7 and 3.14 for g ≥ 53) plane-tree thresholds, whereas [7] treated only
general graphs (g0 = 3). For girths growing with ∆, Alon–Sudakov–Zaks [2] and Cai–Perarnau–
Reed–Watts [3] achieve (1 + o(1))∆ for g = Ω(∆ log ∆) and g = Ω(log ∆) respectively; the bounds
below hold for fixed constant girth uniformly over all ∆ ≥ 2.
g0 Girth ≥ Certified Ccert (g0 )
3
4
5
6
7
8
10
15
25

Witness xcert ρhi upper GKPT [8] EP [4] Lean 4.36.0 Theorem

5 3568161/1000000 = 3.568161 1233/5000
7 3259984/1000000 = 3.259984 197/1250
9 3085078/1000000 = 3.085078 1157/10000
11 2970913/1000000 = 2.970913 457/5000
13 2889639/1000000 = 2.889639 189/2500
15 2828302/1000000 = 2.828302 129/2000
19 2740848/1000000 = 2.740848 499/10000
29 2617657/1000000 = 2.617657 319/10000
49 2506234/1000000 = 2.506234 93/5000

0.999997
0.999995
0.999995
0.999996
0.999999
0.999990
0.999988
0.999997
0.999984

3.7309
3.3259
3.1204
2.9929
2.9047
2.8393
2.7475
2.6204
2.5073

4.0000 cert_general_3568161
3.7369 cert_girth_7_3259984
3.5900 cert_girth_9_3085078
3.4958 cert_girth_11_2970913
3.4299 cert_girth_13_2889639
3.3809 cert_girth_15_2828302
3.3125 cert_girth_19_2740848
3.2205 cert_girth_29_2617657
3.1437 cert_girth_49_2506234

Combining Lemmas 2.2, 6.1, and 6.2 for a graph G of girth g ≥ 2g0 − 1 (so every even cycle has
length 2k ≥ 2g0 ): with wk = γ −1 q(γ)2k−3 , if Qhi := Qhi (γ, K) satisfies Qhi (1 + x) < 1 and the pure
rational polynomial inequality
0 −3
Q2g
(1 + x)2g0 −2 < γ x 1 − Q2hi (1 + x)2 ,
hi


(12)

then φg0 (x) < ρx for an explicit rational ρ < 1. By (1) and Lemma 6.1, the probability that
P
EdgeColor runs for n steps is at most n1 +···+nm =n Qn1 · · · Qnm ≤ (n + 1)m max(1, x)m ρn → 0 as
n → ∞, so EdgeColor terminates almost surely and outputs a valid acyclic proper edge coloring
using N = ⌈(2 + γ)(∆ − 1)⌉ + 1 colors.
Theorem 6.3 (Certified General-Graph Bound C55 ≤ 3.568161). For every finite simple graph G
of maximum degree ∆ ≥ 2,
′

a (G) ≤


3568161
(∆ − 1) + 1,
1000000


and hence

C55 ≤

3568161
= 3.568161 < 3.569.
1000000

Proof. Set g0 = 3, γ = 1568161/1000000, x = 1233/5000, and K = 14. Both Qhi (γ, 14)(1 +
x) < 1 and the exact rational inequality (12) are verified in verify_zero_float.py (yielding ρhi ≤ 999997/1000000 < 1) and kernel-checked by decide as cert_general_3568161 in
CertifiedBounds.lean. The exact plane-tree analytic threshold is 2 + γ ∗ = 3.568160117 . . . , so
the certified rational bound is tight to < 9 × 10−7 .
Theorem 6.4 (Certified Valid Plane-Tree Bounds Across All Girth Regimes). For every g0 ∈
{3, 4, 5, 6, 7, 8, 10, 15, 25} and every simple graph G of maximum degree ∆ ≥ 2 and girth g(G) ≥
2g0 − 1,


a′ (G) ≤ Ccert (g0 ) (∆ − 1) + 1,
where the exact rational constants Ccert (g0 ) = 2 + γcert (g0 ) and witnesses xcert (g0 ) are given in
Table 2. In particular, a′ (G) ≤ ⌈2.970913(∆ − 1)⌉ + 1 < 3∆ already holds for all graphs of girth
g ≥ 11, and as g0 → ∞, γ ∗ (g0 ) → 0 (so a′ (G) ≤ (2 + og (1))(∆ − 1) uniformly in ∆).
Proof. Every row of Table 2 satisfies (12) with Qhi (γcert , K) (K = 14 for g0 ≤ 10, and two-step
intermediate rational upper bounds Qhi (γcert , 16) < 8019076/107 for g0 = 15 and < 8612902/107
for g0 = 25), verified in both verify_zero_float.py and CertifiedBounds.lean. For the
large-girth limit, for any fixed γ > 0, q = 1 − e−1/γ < 1; setting x = (1 − q)/(2q) > 0 gives
((1+q)/2)2g0 −2
q(1 + x) = (1 + q)/2 < 1, whence φg0 (x)/x = γxq(1−((1+q)/2)
2 ) → 0 as g0 → ∞.
13


7

Formal Verification and Reproducibility

All computational and formal artifacts are released under the MIT license at https://github.
com/lluiseriksson/acyclic-index-c55:
• AST-Audited Zero-Float Exact-Q Suite: The scripts verify_zero_float.py and
test_acyclic_c55.py (8/8 pytest tests pass in 0.16 s; self-AST audit confirms (0, 0, []), with
zero float literals, zero float() calls, and zero math, numpy, or scipy imports) verify the H14
graph structure, all four realized child-slot colorings of F2 , exhaustive orbit–stabilizer collapse
for D = {4} (n ≤ 6) and D = {4, 6, 8} (n ≤ 4), Pólya counts (n ≤ 12), Theorem 4.2 margins,
and all nine rational certificates in Table 2.
• Standalone Init-Only Lean 4.36.0 Library (AcyclicIndexC55): Five modules (RatMath,
OrbitStabilizer, HeawoodCounterexample, CertifiedBounds, AuditAxioms) compiled with
-DwarningAsError=true and zero external dependencies (no Mathlib). AuditAxioms.lean
checks 32 core theorems—including the universally quantified orbit_stabilizer_all_trees,
caterpillar4_plane_multiplicity, generating_function_domination, all H14 structural
theorems, and all rational certificates—confirming zero sorryAx, zero Lean.ofReduceBool, and
zero native_decide.

8

Open Problems

Since our Orbit–Stabilizer Collapse Theorem rules out any gain from unordered/Pólya witness-tree
compression on the EdgeValidation/ColorVal framework, breaking the valid plane-tree barrier
3.568160117 . . . on C55 requires a genuinely new mechanism:
1. Breaking the 2(∆ − 1) worst-case palette floor: In a typical random proper 4-acyclic
coloring with N = (2 + γ)∆ colors, the shared color set A(u) ∩ A(v) reduces |A(u) ∪ A(v) ∪ F4 (e)|
strictly below 2(∆ − 1) even on K∆,∆ . Can a multi-stage or nibble-based 4-acyclic coloring
harness this average-case palette slack without incurring ∆2 -edge dependency blowup in witness
trees?
2. Sharper cycle-closing probabilities: The ColorVal factor q = 1 − e−1/γ treats every step
e3 , . . . , e2k−1 against worst-case |D(e, w)| = γ(∆ − 1) + 1. Can correlated degree-tracking or
cluster-expansion weighting improve wk strictly below γ −1 (1 − e−1/γ )2k−3 for general graphs?

References
[1] N. Alon, C. McDiarmid, and B. Reed, Acyclic coloring of graphs, Random Structures &
Algorithms 2(3) (1991), 277–288.
[2] N. Alon, B. Sudakov, and A. Zaks, Acyclic edge colorings of graphs, J. Graph Theory 37(3)
(2001), 157–167.
[3] X. S. Cai, G. Perarnau, B. Reed, and A. B. Watts, Acyclic edge colourings of graphs with large
girth, Random Structures & Algorithms 50(4) (2017), 511–533.
[4] L. Esperet and A. Parreau, Acyclic edge-coloring using entropy compression, European J.
Combin. 34(6) (2013), 1019–1027.
[5] K. Feng, Sharper rational supersolution for weighted unordered witness forests (Constant 55a),
GitHub repository kelvinfkr/tao-55a-certificate-20261208, Dec. 8, 2026 (unrefereed).
[6] J. Fiamčík, The acyclic chromatic class of a graph (Russian), Math. Slovaca 28 (1978), 139–145.
[7] P. M. S. Fialho, B. N. B. de Lima, and A. Procacci, A new bound on the acyclic edge chromatic
number, Discrete Math. 343(11) (2020), 112062; arXiv:1912.04436.

14


[8] I. Giotis, L. Kirousis, K. I. Psaromiligkos, and D. M. Thilikos, Acyclic edge coloring through the
Lovász local lemma, Theoret. Comput. Sci. 665 (2017), 40–50; corrigendum arXiv:1407.5374.
[9] L. Kirousis, J. Livieratos, and Y. C. Stamatiou, An improvement on the bound for the acyclic
chromatic index, arXiv:2602.14859, Feb. 2026 (unrefereed preprint).
[10] M. Molloy and B. Reed, Further algorithmic aspects of the local lemma, Proc. 30th ACM
STOC (1998), 524–529.
[11] S. Ndreca, A. Procacci, and B. Scoppola, Improved bounds on coloring of graphs, European J.
Combin. 33(4) (2012), 592–609.
[12] R. M. Hall, Weighted unordered witness-forest bound for the acyclic chromatic index (Constant 55a), GitHub repository rexmhall09/acyclic-chromatic-index-bound, Dec. 1, 2026
(unrefereed).
[13] T. Tao et al., Optimization Problems Catalog — Constant 55a: Coefficient of the
acyclic chromatic index, https://teorth.github.io/optimizationproblems/constants/
55a.html (accessed Dec. 10, 2026).

15
