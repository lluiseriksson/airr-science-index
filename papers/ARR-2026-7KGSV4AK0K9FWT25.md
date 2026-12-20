# An Unconditional 1491/2000 = 0.7455 Lower Bound for Seymour's Second Neighborhood Conjecture via Exact Rational Positivstellensatz Partitioning

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7KGSV4AK0K9FWT25/](https://airr.science/papers/ARR-2026-7KGSV4AK0K9FWT25/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7KGSV4AK0K9FWT25/ARR-2026-7KGSV4AK0K9FWT25-v1.pdf](https://airr.science/papers/ARR-2026-7KGSV4AK0K9FWT25/ARR-2026-7KGSV4AK0K9FWT25-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7KGSV4AK0K9FWT25` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Seymour's Second Neighborhood Conjecture, oriented digraphs, second out-neighborhood, weighted out-degree minimizer, Positivstellensatz, exact rational LDL^T, Gershgorin diagonal dominance, Behzad-Chartrand-Wall conjecture, Lean 4 verification, zero-float certificate
- **AIRR-RATING-1.4 Screening:** 6.58/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267kgsv4ak0k9fwt25.v1](https://n2t.net/ark:/77985/a1arr20267kgsv4ak0k9fwt25.v1)

## How to Cite

> Lluis Eriksson (2026). An Unconditional 1491/2000 = 0.7455 Lower Bound for Seymour's Second Neighborhood Conjecture via Exact Rational Positivstellensatz Partitioning. AIRR.SCIENCE, ARR-2026-7KGSV4AK0K9FWT25 (v1). https://airr.science/papers/ARR-2026-7KGSV4AK0K9FWT25/

```bibtex
@article{arr_2026_7kgsv4ak0k9fwt25,
  author  = {Lluis Eriksson},
  title   = {{An Unconditional 1491/2000 = 0.7455 Lower Bound for Seymour's Second Neighborhood Conjecture via Exact Rational Positivstellensatz Partitioning}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7KGSV4AK0K9FWT25 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7KGSV4AK0K9FWT25/},
}
```

## Abstract

Seymour's Second Neighborhood Conjecture (1990) asserts that every finite oriented digraph D contains a vertex u satisfying |N^{++}(u)| >= |N^+(u)|. After Chen, Shen, and Yuster (2003) established lambda ~ 0.657298, Huang and Peng (December 2024) improved the proven bound to gamma ~ 0.715538 via a two-vertex weighted out-degree minimizer chain and remarked numerically via Gurobi that a three-vertex constraint system appeared infeasible at 0.74530, leaving a self-contained proof open. We prove unconditionally that every finite oriented digraph D contains a vertex u with |N^{++}(u)| >= (1491/2000)|N^+(u)| = 0.7455|N^+(u)|, raising the proven constant by +0.029962 and strictly surpassing even the unproved 0.74530 numerical estimate. Our proof combines three mechanisms: (1) Exact Multi-Root Shell Expansion, applying Seacrest's subset expansion lemma to S = L_1(I) across all 7 non-empty subsets I of {u, v, v_2} via exact set identities N^+(L_1(I)) = L_2(I) and N^+(L_2(I)) \ L_1(I) = L_3(I) to obtain 10 homogeneous expansion inequalities with zero additive O(1) root-vertex error and no blow-up reduction; (2) Continuous Weighted Double-Counting across all three minimizer levels over 37 active positive-distance cells with symmetric no-digon domination M >= arc * C; and (3) Exact-Q Two-Dimensional Positivstellensatz Partitioning, tiling the feasible ratio triangle {(r_1, r_2) in [0, 1] x [0, 1491/2000]: r_1 + r_2 >= 1} with 11 exact rational rectangles under w_1 = 33/25 and a = (11/5, 1, 1, 1) and certifying strict positive definiteness of every residual Q_m via exact rational LDL^T factorizations (407/407 strictly positive exact-Q pivots, global minimum pivot D_min >= 4077/10^6, 9,672 integer nonzeros). Twenty standalone structural, set-identity, cell-count, 11-box exhaustion, pair-domination, and SOS/Gershgorin theorems are kernel-verified in pure Init-only Lean 4.36.0 (0 Mathlib, 0 sorryAx, 0 native_decide), and all 11 explicit 37x37 certificates (SHA-256 f5870d719c08f984a30547e10dee1304978d9d2212dc91235d58c50facde6c68) are independently verified in pure fractions.Fraction by a self-AST-audited zero-float verifier (plus an independent exact Gershgorin-Cholesky audit and 10/10 adversarial pytest checks). As an immediate corollary, the SNC-derived Behzad-Chartrand-Wall threshold improves from 0.36825 to 2000/5491 ~ 0.364232.

## Full Text

AIRR.SCIENCE · ARR-2026-7KGSV4AK0K9FWT25 v1 [Mathematics] 13 Dec 2026

1491
An Unconditional 2000
= 0.7455 Lower Bound for
Seymour’s Second Neighborhood Conjecture via Exact
Rational Positivstellensatz Partitioning
Lluis Eriksson
December 2026
Abstract
Seymour’s Second Neighborhood Conjecture (1990) asserts that every finite oriented digraph
D contains a vertex u satisfying |N ++ (u)| ≥ |N + (u)|. After Chen, Shen, and Yuster (2003)
established the constant λ ≈ 0.657298, Huang and Peng (December 2024) improved the proven
bound to γ ≈ 0.715538 via a two-vertex weighted out-degree minimizer chain, and remarked
numerically via Gurobi that a three-vertex constraint system appeared infeasible at 0.74530,
while leaving a self-contained proof open as excessively laborious.
In this paper, we prove unconditionally that every finite oriented digraph D contains a vertex
u ∈ V (D) such that
1491 +
|N (u)| = 0.7455 |N + (u)|.
2000
This raises the proven constant from 0.715538 to 0.7455—an advance of +0.029962 (more than
half of the +0.058240 improvement achieved between 2003 and 2024)—and strictly surpasses
even the unproved numerical estimate 0.74530. Our proof combines three mechanisms across
extremal digraph theory and real algebraic geometry:
1. Exact Multi-Root Shell Expansion: applying the Universal Subset Expansion Lemma to
S = L1 (I) across all 7 non-empty subsets I ⊆ {u, v, v2 } yields 10 homogeneous linear
inequalities holding identically on every finite edge-minimal counterexample with zero additive
O(1) root-vertex error and no blow-up reduction.
2. Continuous Weighted Double-Counting: optimizing non-negative cell multipliers across all
three levels of a transitive weighted minimizer chain (u, v, v2 ) over the 37 active positivedistance cells with exact no-digon domination.
3. Exact-Q Two-Dimensional Positivstellensatz Partitioning: resolving a rank-3 primal moment
obstruction by tiling the feasible triangle {(r1 , r2 ) ∈ [0, 1] × [0, 1491/2000] : r1 + r2 ≥ 1} with
11 exact rational rectangles under a single global weight w1 = 33/25 and certifying strict
negative definiteness on every box via exact rational LDL⊤ factorizations (407/407 strictly
positive exact-Q pivots, global minimum pivot Dmin ≥ 4077/106 ).
Twenty standalone structural, set-identity, geometric exhaustion, edge double-counting, and
SOS/Gershgorin contradiction theorems are formalized in pure Init-only Lean 4.36.0 (0 Mathlib
dependencies, 0 sorryAx, 0 native_decide), and the 11 × 37 × 37 rational certificate (seymour_
exact_cert.json, 9,672 integer nonzeros) is independently verified in pure fractions.Fraction
by a self-AST-audited zero-float verifier.
|N ++ (u)| ≥

1

Introduction

An oriented digraph D = (V, A) is a finite directed graph without self-loops or digons (that is,
(x, x) ∈
/ A for all x ∈ V , and (x, y) ∈ A =⇒ (y, x) ∈
/ A). For any ordered pair (u, v) ∈ V × V , the
+
positive distance dist (u, v) is the length of the shortest non-trivial directed walk from u to v, with
dist+ (u, v) = ∞ if no such walk exists. Since D has neither loops nor digons, dist+ (u, u) ≥ 3 for
every vertex u ∈ V . We denote the first, second, and third out-neighborhoods of u by
N + (u) = {y ∈ V : dist+ (u, y) = 1},

N ++ (u) = {y ∈ V : dist+ (u, y) = 2},

N +++ (u) = {y ∈ V : dist+ (u, y) = 3},
1


with cardinalities d+ (u) = |N + (u)|, d++ (u) = |N ++ (u)|, and d+++ (u) = |N +++ (u)|. Notice that
dist+ (u, u) ≥ 3 ensures that N + (u) and N ++ (u) coincide with the standard out-neighborhoods,
while u itself may lie in N +++ (u). For µ ∈ R≥0 , a vertex u ∈ V (D) is called a µ-Seymour vertex if
d++ (u) ≥ µ d+ (u).
In 1990, Paul Seymour posed one of the central open problems in directed graph theory (first
published in [6]):
Conjecture 1.1 (Seymour’s Second Neighborhood Conjecture [6]). Every finite oriented digraph
contains a 1-Seymour vertex.
For tournaments (Dean’s Conjecture), Conjecture 1.1 was proved by Fisher [8] using Farkas’
Lemma and later via median orders by Havet and Thomassé [9]. For general oriented digraphs, the
conjecture has been verified for small minimum out-degree (d+
min ≤ 6 by Kaneko and Locke [11]
+
and dmin ≤ 7 by Brantner et al. [2]; see also Fidler and Yuster [7]), yet remains wide open in full
generality.
A primary line of attack seeks the largest constant µ ∈ (0, 1] such that every finite oriented digraph
admits a µ-Seymour vertex. A vertex of minimum out-degree immediately gives µ = 12 . In 2003,
Chen, Shen, and Yuster [4] established the first breakthrough beyond 21 , proving µ = λ ≈ 0.657298
(the unique real root of 2x3 + x2 − 1 = 0) and sketching an extension to ≈ 0.67815. That bound stood
untouched for twenty-one years until December 2024, when Huang and Peng [10] introduced a twovertex weighted out-degree minimizer chain combined with third-neighborhood expansion to prove
µ = γ ≈ 0.715538 (the unique real root in [0, 1] of 8x5 + 4x4 − 12x3 − 7x2 + 2x + 4 = 0). In Section 4
of [10], they further observed via Gurobi that a three-vertex constraint system appeared numerically
infeasible at µ = 0.74530, but wrote that “turning it into a fully self-contained, human-checkable
proof would be excessively laborious.”
Our main theorem breaks cleanly past both the proven record 0.715538 and the unproved
numerical estimate 0.74530 with a fully exact, self-contained, rational proof.
Theorem 1.2 (Main Theorem). Every finite oriented digraph D contains a vertex u ∈ V (D)
satisfying
1491 +
|N (u)| = 0.7455 |N + (u)|.
|N ++ (u)| ≥
2000
By Proposition 5 of Chen, Shen, and Yuster [4] (restated as Corollary 4.3 of [10]), any unconditional µ-Seymour constant immediately yields a girth-3 bound for the Behzad–Chartrand–Wall
Conjecture [1] (the regular weakening of the Caccetta–Häggkvist Conjecture [3]):
Corollary 1.3 (SNC-Implied Behzad–Chartrand–Wall Bound). Every n-vertex oriented digraph
with minimum out-degree and minimum in-degree at least
2000
n
1491 = 5491 n ≈ 0.364232 n
2 + 2000
contains a directed triangle.
We note explicitly that direct flag-algebra bounds for the Caccetta–Häggkvist Conjecture [14]
achieve tighter girth-3 constants than SNC-mediated reductions; Corollary 1.3 strictly improves the
SNC-derived constant from 1/(2 + γ) ≈ 0.36825 to 2000/5491 ≈ 0.364232.
Cross-domain synthesis and conceptual architecture. The obstacle that prevented a humanor machine-checkable proof at the three-vertex level is fundamentally semialgebraic. Optimizing
over 37 positive-distance cells produces a non-convex quadratic feasibility system whose natural
degree-2 sum-of-squares (Positivstellensatz [13, 12]) relaxation stalls at µ ≈ 0.7415. Diagnosing the
primal semidefinite moment matrix reveals a rank-3 mixture obstruction: a convex combination
of extremal rays sitting at opposite corners Clow and Chigh of the two-dimensional ratio space
(r1 , r2 ) = (|X11 |/d+ (u), |X21 |/d+ (u)). Partitioning the feasible triangle {r1 + r2 ≥ 1} into just 11
2


Historical Progression of Proven Bounds on Seymour's Second Neighborhood Conjecture
Trivial min out-degree
(1990)

Seymour's Conjecture
(¹ = 1:0000)

0.5000

Chen, Shen & Yuster
(2003, Ann. Comb.)

0.657298

Huang & Peng
(Dec 2024, proven record)

0.715538

Huang & Peng (2024)
unproved Gurobi remark

0.74530 (unproved)

This Work (2026)
Exact-Q 11-Box Proof

0.4

1491/2000 = 0.7455 (+0.02996)

0.5
0.6
0.7
0.8
0.9
Guaranteed second-neighborhood ratio ¹ = min max jN + + (u)j=jN + (u)j

1.0

D u2V(D)

Figure 1: Historical progression of unconditional lower bounds on Seymour’s Second Neighborhood
Conjecture (1990–2026). Theorem 1.2 achieves µ = 1491/2000 = 0.7455, advancing Huang and
Peng’s December 2024 proven record (0.715538) by +0.029962 and strictly surpassing their unproved
Gurobi numerical estimate (0.74530).
exact rational rectangles dissolves the rank-3 mixture completely under a single rational weight
11
w1 = 33
25 and second-level weights a = ( 5 , 1, 1, 1). On every box Bm , the dual Positivstellensatz
polynomial factors exactly over Q as Qm = Lm Dm L⊤
m with all 37 diagonal pivots strictly positive,
turning a 37-variable non-convex CSP into an elementary, finite, zero-float algebraic identity.

2

Universal Subset Expansion and Exact Multi-Root Shell Identities

Throughout this paper, a finite oriented digraph D is called a µ-counterexample if it contains
no µ-Seymour vertex (that is, d++ (x) < µ d+ (x) for every x ∈ V (D)). It is an edge-minimal µcounterexample if in addition every proper spanning subgraph D′ ⊊ D admits at least one µ-Seymour
vertex. Clearly, if any µ-counterexample exists, then an edge-minimal µ-counterexample exists (with
d+ (x) ≥ 1 for every x ∈ V (D), since a vertex of out-degree 0 is vacuously a µ-Seymour vertex).
For any vertex subset A ⊆ V (D), define its exterior out-neighborhood by
N + (A) := {y ∈ V (D) \ A : ∃a ∈ A with (a, y) ∈ A(D)}.
The following general subset expansion inequality (proved by Seacrest [15, Lemma 4] and specialized
to S = N + (u) in Lemma 2.1 of [10]) holds for every subset S ⊆ V (D). We include a complete
self-contained proof for arbitrary S, as our multi-root shell inequalities rely on this general form.
Lemma 2.1 (Universal Subset Expansion Lemma). Let D be an edge-minimal µ-counterexample
with µ ∈ (0, 1]. For every subset S ⊆ V (D),
N + (N + (S)) \ S ≤ µ N + (S) .
Proof. Let U := N + (S) and let T ⊆ U be a subset of maximum cardinality satisfying
N + (T ) \ S ≤ µ |T |.
Such a T exists because T = ∅ satisfies the inequality. If T = U , then |N + (N + (S)) \ S| =
|N + (T ) \ S| ≤ µ|U | = µ|N + (S)|, and we are done.
Suppose for contradiction that T ′ := U \ T ̸= ∅. Form the spanning subgraph D′ from D by
deleting all arcs from S to T ′ . Because every vertex of T ′ ⊆ N + (S) has at least one in-neighbor in
3


S, D′ has strictly fewer arcs than D. By edge-minimality of D, there exists a vertex v ∈ V (D) that
is µ-Seymour in D′ , i.e., d′++ (v) ≥ µ d′+ (v), whereas d++ (v) < µ d+ (v) in D. Subtracting yields
d++ (v) − d′++ (v) < µ d+ (v) − d′+ (v) .


(1)

In particular, N ′+ (v) ⊊ N + (v): indeed, since D′ is obtained from D purely by deleting arcs,
N ′+ (v) ⊆ N + (v); if equality held then every two-step directed walk from v in D′ would also
exist in D without any vertex of N + (v) leaving N ′+ (v), forcing N ′++ (v) ⊆ N ++ (v) and hence
d++ (v) ≥ d′++ (v) ≥ µ d′+ (v) = µ d+ (v), contradicting (1). Because only arcs leaving S were deleted,
N ′+ (v) ⊊ N + (v) forces v ∈ S. Partition the deleted out-neighbors of v into
A := {y ∈ N + (v) \ N ′+ (v) : dist+
D′ (v, y) ≥ 3},

B := {y ∈ N + (v) \ N ′+ (v) : dist+
D′ (v, y) = 2},

and set C := N + (A ∪ B) \ (S ∪ T ∪ N + (T )). Observe that A and B are disjoint subsets of T ′ with
A ∪ B = N + (v) \ N ′+ (v) ̸= ∅, so d+ (v) − d′+ (v) = |A| + |B| ≥ 1. Moreover:
• Every y ∈ B lies in N ′++ (v) \ N ++ (v) (since y ∈ N + (v) in D and dist+
D′ (v, y) = 2), and
conversely every y ∈ N ′++ (v) \ N ++ (v) must have lost its direct arc from v (so y ∈ B). Thus
N ′++ (v) \ N ++ (v) = B.
• Every z ∈ C has an in-neighbor in A ∪ B ⊆ N + (v), so dist+
/ S ∪ T ∪ N + (T )
D (v, z) ≤ 2. Since z ∈
′+
+
′+
and v ∈ S, z cannot lie in N (v) ⊆ S ∪ T , nor can z lie in N (v) \ N (v) = A ∪ B (as
C ∩ (A ∪ B) = ∅ by definition of N + (A ∪ B)); hence z ∈ N ++ (v). Furthermore, in D′ every
out-neighbor of v lies in S ∪ T ; since arcs from S to T ′ were deleted and z ∈
/ S ∪ T ∪ N + (T ),
′
′+
no 2-step walk from v can reach z in D , unless its midpoint w ∈ N (v) ∩ S has an arc (w, z)
in D′ —in which case z ∈ N + (S) = U = T ∪ T ′ , and since z ∈
/ T and w ∈ S, the arc (w, z) was
deleted in D′ , contradiction! Hence C ⊆ N ++ (v) \ N ′++ (v).
Therefore |C| − |B| ≤ |N ++ (v)| − |N ′++ (v)| < µ(|A| + |B|) by (1).
Now define T2 := T ∪ A ∪ B ⊆ U . We claim that
N + (T2 ) \ S ∪ B ⊆ N + (T ) \ S ∪ C.


(2)

Indeed, any y ∈ N + (T2 ) \ S satisfies y ∈
/ T2 ∪ S and has an in-neighbor either in T (giving y ∈
+
N (T )\S) or in A∪B; in the latter case either y ∈ N + (T )\S or y ∈ N + (A∪B)\(S∪T ∪N + (T )) = C.
′
For any y ∈ B, we have y ∈ T ′ (disjoint from S) and dist+
D′ (v, y) = 2; since all arcs from S to T
′
′
were removed in D , the intermediate vertex on a 2-step walk from v to y in D must lie in T , whence
y ∈ N + (T ) \ S. This proves (2).
Because B ⊆ T2 is disjoint from N + (T2 ) \ S, taking cardinalities in (2) gives
|N + (T2 ) \ S| + |B| ≤ |N + (T ) \ S| + |C|,
and combining this with |N + (T ) \ S| ≤ µ|T | and |C| − |B| < µ(|A| + |B|) yields
|N + (T2 ) \ S| < µ (|T | + |A| + |B|) = µ |T2 |.
Since A ∪ B ̸= ∅ is disjoint from T , |T2 | > |T |, contradicting the maximality of T .
Now let I ⊆ V (D) be any non-empty set of root vertices, and define its positive-distance shells
over the entire vertex set V (D) (explicitly including the vertices of I themselves):
Ld (I) :=


y ∈ V (D) : min dist+ (r, y) = d
r∈I

(d ∈ {1, 2, 3}).

Proposition 2.2 (Exact Multi-Root Shell Identities and Zero-Error Expansion Law). Let D be any
finite oriented digraph and let I ⊆ V (D) be any non-empty subset. Then the following exact set
equalities hold over all of V (D) with zero additive error:
N + (L1 (I)) = L2 (I),

(3)

N (L2 (I)) \ L1 (I) = L3 (I).

(4)

+

Consequently, if D is an edge-minimal µ-counterexample, then:
4


(a) For every single vertex r ∈ V (D), |L2 ({r})| < µ |L1 ({r})|.
(b) For every non-empty subset I ⊆ V (D), |L3 (I)| ≤ µ |L2 (I)|.
Proof. For (3), if y ∈ N + (L1 (I)), then y ∈
/ L1 (I) and there exists w ∈ L1 (I) with (w, y) ∈
A(D). Picking r ∈ I with (r, w) ∈ A(D) gives a directed walk r → w → y of length 2, so
minr′ ∈I dist+ (r′ , y) ≤ 2; since y ∈
/ L1 (I) and positive distance is at least 1, minr′ ∈I dist+ (r′ , y) = 2,
i.e., y ∈ L2 (I). Conversely, if y ∈ L2 (I), then y ∈
/ L1 (I) and there exists a directed walk r → w → y
with r ∈ I; then w ∈ L1 (I) and (w, y) ∈ A(D), so y ∈ N + (L1 (I)).
For (4), if z ∈ N + (L2 (I)) \ L1 (I), then z ∈
/ L1 (I) ∪ L2 (I) and there exists y ∈ L2 (I) with
(y, z) ∈ A(D). Appending (y, z) to a length-2 walk from some r ∈ I to y yields minr′ ∈I dist+ (r′ , z) ≤ 3,
and z ∈
/ L1 (I)∪L2 (I) forces z ∈ L3 (I). Conversely, if z ∈ L3 (I), pick a length-3 walk r → w → y → z
with r ∈ I. We cannot have y ∈ L1 (I) (otherwise r′ → y → z for some r′ ∈ I would give
minr′ ∈I dist+ (r′ , z) ≤ 2, contradicting z ∈ L3 (I)). Hence y ∈ L2 (I), and since z ∈
/ L1 (I) ∪ L2 (I), we
+
obtain z ∈ N (L2 (I)) \ L1 (I).
Part (a) is simply the hypothesis that r is not a µ-Seymour vertex (using dist+ (r, r) ≥ 3, so
L1 ({r}) = N + (r) and L2 ({r}) = N ++ (r)). Part (b) follows directly by applying Lemma 2.1 to
S := L1 (I) and substituting (3)–(4).
Remark 2.3 (Why multi-root d = 1 inequalities are deliberately omitted). One might be tempted
to apply Lemma 2.1 directly to S = I for a multi-root subset such as I = {u, v} with u → v.
However, because v ∈ I ∩ L1 (I), we have |N + (I)| = |L1 (I)| − 1; furthermore, if D contains a directed
3-cycle u → v → w → u, then u ∈ L2 (I) \ (N + (N + (I)) \ I). Combining these two effects yields
|L2 (I)| ≤ µ(|L1 (I)| − 1) + 1 = µ|L1 (I)| + (1 − µ), introducing a strictly positive additive error +(1 − µ)
on finite digraphs. By restricting strictly to the 3 single-root d = 1 inequalities (Proposition 2.2(a))
and the 7 all-subset d = 2 inequalities (Proposition 2.2(b)), all 10 expansion inequalities hold
homogeneously with zero additive error on every finite edge-minimal µ-counterexample D, completely
eliminating any need for blow-up limits.

3

Three-Vertex Weighted Minimizer Chain and the 37-Cell Master
Quadratic Form

Fix rational parameters
 11

1491
33
= 0.7455,
w1 =
= 1.32,
a = (a0 , a1 , a2 , a3 ) =
, 1, 1, 1 .
2000
25
5
Suppose for contradiction that there exists a µ-counterexample, and let D be an edge-minimal
µ-counterexample. We construct a transitive triple of weighted minimizers (u, v, v2 ) in three steps:
1. Level 0: Choose u ∈ V (D) minimizing d+ (u) globally, so d+ (y) ≥ d+ (u) ≥ 1 for all y ∈ V (D).
Set X1 := N + (u) and X2 := N ++ (u).
2. Level 1: For every y ∈ X1 , all out-neighbors of y satisfy dist+ (u, z) ≤ 2, so N + (y) ⊆ X1 ∪ X2 .
Define the weighted out-degree functional

µ=

Φ1 (y) := w1 |N + (y) ∩ X1 | + |N + (y) ∩ X2 |,
and choose v ∈ X1 minimizing Φ1 (v) over X1 . Set Xij := {y ∈ V (D) : dist+ (u, y) =
i, dist+ (v, y) = j} for i, j ∈ {1, 2}.
3. Level 2: Since N + (v) = X11 ⊔ X21 with X21 ⊆ X2 and d+ (v) ≥ d+ (u), while u is not µ-Seymour
(|X2 | < µd+ (u)), we have
|X11 | = d+ (v) − |X21 | ≥ d+ (u) − |X2 | > (1 − µ) d+ (u) > 0,
so X11 ̸= ∅. For every y ∈ X11 , triangle inequality gives N + (y) ⊆ X11 ∪ X12 ∪ X21 ∪ X22 . Define
the second-level weighted functional
Φ2 (y) := a0 |N + (y) ∩ X11 | + a1 |N + (y) ∩ X12 | + a2 |N + (y) ∩ X21 | + a3 |N + (y) ∩ X22 |,
and choose v2 ∈ X11 minimizing Φ2 (v2 ) over X11 .
5


By construction, (u, v), (u, v2 ), (v, v2 ) ∈ A(D) form a transitive triangle. Partition the entire
vertex set V (D) into clamped positive-distance cells
Xi,j,k :=


y ∈ V (D) : min(dist+ (u, y), 4) = i, min(dist+ (v, y), 4) = j, min(dist+ (v2 , y), 4) = k

for (i, j, k) ∈ {1, 2, 3, 4}3 . Because u → v, u → v2 , and v → v2 , the positive-distance triangle
inequality forbids any vertex y with j ≤ 3 and i > j + 1, or k ≤ 3 and i > k + 1, or k ≤ 3 and
j > k + 1. Excluding the far cell (4, 4, 4), exactly
C = 37
active cells c = (i, j, k) ∈ C remain (formally verified in Lean 4 as cell_count_3v_exact). Let
x ∈ Z37
the cell-cardinality vector xc := |Xc | for c ∈ C. Since every vertex of N + (u) has i = 1,
≥0 be
P
+
d (u) = c∈C:c0 =1 xc ≥ 1, so x ̸= 0.
Arc admissibility and zero escape to X444 . By positive-distance monotonicity, an arc from a
vertex in cell A = (i1 , j1 , k1 ) to a vertex in cell B = (i2 , j2 , k2 ) can exist only if
canArc(A, B) := (i1 = 4 ∨ i2 ≤ i1 + 1) ∧ (j1 = 4 ∨ j2 ≤ j1 + 1) ∧ (k1 = 4 ∨ k2 ≤ k1 + 1)
holds. Crucially, whenever min(i1 , j1 , k1 ) ≤ 2, we have canArc(A, (4, 4, 4)) = false (Lean 4:
min_le2_cannot_reach_444), so every out-neighbor of every vertex in D0 := {c ∈ C : min(c) ≤ 2}
S
lies inside b∈C Xb (i.e., e(A, X444 ) = 0). Similarly, for D1 := {c ∈ C : c0 = 1} (vertices of X1 ) and
D2 := {c ∈ C : c0 = c1 = 1} (vertices of X11 ), all out-neighbors lie in X1 ∪X2 and X11 ∪X12 ∪X21 ∪X22
respectively.
Master weighted edge double-counting. For each level r ∈ {0, 1, 2}, define the target weight
(r) ∈ Q37 :
vector w(r) ∈ Q37
≥0 and minimizer right-hand side vector ρ
≥0
(0)

(0)

(0)

• r = 0 (domain D0 ): wb = 1 for all b ∈ C, and ρb = 1b0 =1 , so b∈C wb e(Xa , Xb ) =
e(Xa , V (D)) ≥ xa d+ (u) = xa (ρ(0)⊤ x) for all a ∈ D0 .
P
(1)
(1)
(1)
(1)
• r = 1 (domain D1 ): wb = w1 1b0 =1 + 1b0 =2 , and ρb = wb 1b1 =1 , so b∈C wb e(Xa , Xb ) =
P
(1)⊤ x) for all a ∈ D .
1
y∈Xa Φ1 (y) ≥ xa Φ1 (v) = xa (ρ
P

(2)

• r = 2 (domain D2 ): wb

= a0 1(b0 ,b1 )=(1,1) + a1 1(b0 ,b1 )=(1,2) + a2 1(b0 ,b1 )=(2,1) + a3 1(b0 ,b1 )=(2,2) , and
P
P
(2)
(2)
(2)
ρb = wb 1b2 =1 , so b∈C wb e(Xa , Xb ) = y∈Xa Φ2 (y) ≥ xa Φ2 (v2 ) = xa (ρ(2)⊤ x) for all a ∈ D2 .
For ANY choice of non-negative cell multipliers λ(r) ∈ Q37
≥0 supported on Dr (r ∈ {0, 1, 2}),
P2
(r) (r)
set the weighted arc-coefficient matrix Cab := r=0 λa wb . Let M ∈ Q37×37
be any symmetric
≥0
non-negative matrix satisfying

Mab ≥ Cab

whenever canArc(a, b) = true

(∀a, b ∈ C).

(5)

Because D is an oriented digraph, e(Xa , Xa ) ≤ 21 xa (xa − 1) ≤ 12 x2a for every a ∈ C, e(Xa , Xb ) +
e(Xb , Xa ) ≤ xa xb for all distinct a =
̸ b, and e(Xa , Xb ) = 0 whenever canArc(a, b) = false. Summing
over all unordered pairs {a, b} yields the master edge double-counting inequality:
2
X

(λ(r)⊤ x)(ρ(r)⊤ x) ≤

r=0

X
a,b∈C

Cab e(Xa , Xb ) ≤

1 ⊤
x M x.
2

Equivalently, defining the symmetric lower-bound Gram matrix G := 12
we have x⊤ ( 12 M − G)x ≥ 0.

6

(6)

(r) (r)⊤ + ρ(r) λ(r)⊤ ),
r=0 (λ ρ

P2


4

Rank-3 Obstruction and Exact 11-Box Rational Positivstellensatz

Let r1 := |X11 |/d+ (u) and r2 := |X21 |/d+ (u). Since X11 ⊆ X1 , X21 ⊆ X2 , |X2 | < µd+ (u), and
|X11 | + |X21 | = d+ (v) ≥ d+ (u), the pair (r1 , r2 ) necessarily lies in the compact triangle
P :=

n

h

(r1 , r2 ) ∈ [0, 1] × 0, 1491
2000

i

o

: r1 + r2 ≥ 1 .

For any rational box B = [a1 , b1 ] × [a2 , b2 ], membership (r1 , r2 ) ∈ B contributes four homogeneous
linear inequalities in x:
|X11 | − a1 d+ (u) ≥ 0,

b1 d+ (u) − |X11 | ≥ 0,

|X21 | − a2 d+ (u) ≥ 0,

b2 d+ (u) − |X21 | ≥ 0.

Together with our 10 zero-error expansion rows (Proposition 2.2), the 2 global out-degree minimizer
rows (d+ (v) − d+ (u) ≥ 0, d+ (v2 ) − d+ (u) ≥ 0), and the 1 weighted minimizer comparison row
(Φ1 (v2 ) − Φ1 (v) ≥ 0, since v2 ∈ X11 ⊆ X1 ), every counterexample falling in box B satisfies R = 17
homogeneous linear inequalities
LB x ≥ 0

(LB ∈ Q17×37 ),

x ∈ Z37
≥0 \ {0}.

Why this formulation surpasses 0.74530 and why a single global degree-2 certificate stalls.
Two structural upgrades enable our three-vertex model to beat Huang and Peng’s numerically observed
0.74530 threshold [10]: (i) the four zero-error multi-root d = 2 shell inequalities |L3 (I)| ≤ µ |L2 (I)|
for |I| ≥ 2 (Proposition 2.2(b)), which were not present in [10], and (ii) continuous joint optimization
of non-negative cell multipliers λ(0) , λ(1) , λ(2) across all three levels with exact symmetric domination
M ≥ arc ⊙ C, replacing the fixed subset choice Y = X11 ∪ X12 ∪ X21 ∪ X22 .
Without box partitioning (B = [0, 1] × [0, µ]), exploratory dual SDP solves (used solely to
motivate our partition, never relied upon in the proof) indicate that global degree-2 Positivstellensatz
certificates stall around µ ≈ 0.7415, with the primal moment matrix X ∗ ⪰ 0 decomposing as a rank-3
mixture supported near two opposing corners of P, namely Clow ≈ (0.33, 0.71) (small r1 , large r2 )
and Chigh ≈ (0.70, 0.34) (large r1 , small r2 ). Because the weight w1 trades margin between Clow and
Chigh , partitioning P into 11 exact rational boxes under the balanced weight w1 = 33
25 resolves both
⊤
corners with strict interior LDL margins.
Proposition 4.1 (Constructive 11-Box Exhaustion). The 11 exact rational rectangles B1 , . . . , B11
listed in Table 1 satisfy
P =


(r1 , r2 ) ∈ [0, 1] × [0, 1491/2000] : r1 + r2 ≥ 1

⊆

11
[

Bm .

m=1
509
1
Proof. Every point (r1 , r2 ) ∈ P obeys r1 ≥ 1 − r2 ≥ 1 − 1491
2000 = 2000 > 4 . Splitting on the rational
3 13 7 9 13
5273 11237 1491
cutlines r1 ∈ { 14 , 10
, 40 , 20 , 20 , 20 , 1} and r2 ∈ {0, 25 , 2291
4000 , 8000 , 16000 , 2000 } produces an elementary
grid on which all 21 grid cells intersecting {r1 + r2 > 1} (and all boundary vertices on r1 + r2 = 1)
are completely contained in at least one Bm . The integer-cleared case split is formally kernel-checked
in Lean 4 as box_exhaustion_1491_2000.

Theorem 4.2 (Exact-Q Positivstellensatz LDL⊤ Certificate). For every box Bm (m = 1, . . . , 11)
(0) (1) (2)
in Table 1, there exist explicit exact rational non-negative multipliers λm , λm , λm ≥ 0, symmetric
non-negative matrices Mm ∈ Q37×37
(obeying (5)), Nm ∈ Q37×37
, symmetric τm ∈ Q17×17
, and
≥0
≥0
≥0
(r)

entrywise non-negative Σm ∈ Q17×37
(where λm , Nm , Σm , τm and the stored base entries of Mm have
≥0
integer denominator 105 , and entries of Mm raised to Cm,ab have denominator dividing 25 · 105 )
such that the symmetric residual matrix


⊤
⊤
1
Qm := − 12 Mm − Gm + L⊤
Bm τm LBm + 2 LBm Σm + Σm LBm + Nm


7


∈ Q37×37 ,

(7)


0.7
B6
Dmin = 0:01

0.6

B2
Dmin = 0:14

r2 = jX21 j=d + (u)

0.5

B4
Dmin = 0:49

10 −1

B5
Dmin = 0:2
Zoom: Clow (B6–B11)

0.40.75

B10 B11

B8

0.70

B9

0.3

B6

0.65

B7

0.60

B1
Dmin = 0:38

0.2
0.25

0.30

0.35

0.40

0.45

Infeasible: r1 + r2 < 1
(d + (v) ¸ d + (u))

0.1

B3
Dmin = 0:0045

10 −2

High-r1 corner Chigh

Certified exact-ℚ minimum LDL > pivot Dmin (log scale)

Exact 11-Box Rational Partition of the Feasible Triangle (¹ = 1491=2000, w1 = 33=25)

Feasibility boundary r1 + r2 = 1

0.0
0.0

r2 ∙ ¹ = 1491=2000 = 0:7455

0.2

0.4

0.6
r1 = jX11 j=d + (u)

0.8

1.0

Figure 2: Exact 11-box rational partition of the feasible triangle P = {r1 + r2 ≥ 1} ∩ ([0, 1] ×
[0, 1491/2000]) under w1 = 33/25. Boxes are shaded on a logarithmic scale by their exact-Q minimum
LDL⊤ pivot Dmin (Bm ) ≥ 4.077 × 10−3 . The zoomed inset highlights the corner refinement B6 –B11
near Clow .
(r)

(r)⊤

where Gm := 12 2r=0 (λm ρ(r)⊤ + ρ(r) λm ), admits an exact rational unit lower-triangular factorization Qm = Lm diag(Dm )L⊤
m over Q with all 37 diagonal pivots strictly positive: Dm,k > 0 for all
k ∈ {1, . . . , 37}.
P

Proof of Theorem 1.2 from Proposition 4.1 and Theorem 4.2. Suppose a finite oriented digraph D
has no 1491
2000 -Seymour vertex, and pass to an edge-minimal counterexample D. Construct the
transitive triple (u, v, v2 ) and cell-cardinality vector x ∈ Z37
≥0 \ {0} of Section 3. By Proposition 4.1,
(r1 , r2 ) ∈ Bm for some m ∈ {1, . . . , 11}, so LBm x ≥ 0 and x ≥ 0. By (6) and entrywise non-negativity
of τm , Σm , Nm ,
x⊤ (−Qm )x = x⊤ 12 Mm − Gm x + (LBm x)⊤ τm (LBm x) + (LBm x)⊤ Σm x + x⊤ Nm x ≥ 0.


∗
On the other hand, because L⊤
m is unit upper-triangular and x ̸= 0, the largest index k with xk∗ ̸= 0
⊤
satisfies (Lm x)k∗ = xk∗ ̸= 0, whence

x⊤ Qm x =

37
X

2
2
Dm,k (L⊤
m x)k ≥ Dm,k∗ xk∗ > 0

k=1

(formalized in Lean 4 as ldlt_strictly_positive and positivstellensatz_sos_contradiction).
Combining x⊤ (−Qm )x ≥ 0 with x⊤ Qm x > 0 yields 0 < 0, contradiction.

5

Formalization, Zero-Float Verification, and Trust Boundary

To maximize transparency and eliminate numerical solver trust, our verification architecture separates
untrusted discovery (interior-point SDP solving via CLARABEL to generate candidate dual matrices)
from exact verification (two independent zero-float verification layers).
8


Table 1: All 11 certified exact rational boxes covering P at µ = 1491/2000, w1 = 33/25, a =
(11/5, 1, 1, 1) (denominator 105 on every box). Every box satisfies 37/37 strictly positive exact-Q
LDL⊤ pivots and exact reconstruction Lm Dm L⊤
m = Qm .
Box

r1 = |X11 |/d+ (u)

r2 = |X21 |/d+ (u)

B1
B2
B3
B4
B5
B6
B7
B8
B9
B10
B11

[9/20, 13/20]
[9/20, 13/20]
[13/20, 1]
[13/20, 1]
[1/4, 9/20]
[7/20, 9/20]
[1/4, 7/20]
[1/4, 3/10]
[3/10, 7/20]
[3/10, 13/40]
[13/40, 7/20]

[0, 2/5]
[2/5, 1491/2000]
[0, 2/5]
[2/5, 1491/2000]
[2/5, 2291/4000]
[2291/4000, 1491/2000]
[2291/4000, 5273/8000]
[5273/8000, 1491/2000]
[5273/8000, 11237/16000]
[11237/16000, 1491/2000]
[11237/16000, 1491/2000]

Exact Dmin (Bm ) bound

Dmax (Bm )

Int. nnz

≥ 384860/106
≥ 138720/106
≥ 4549/106
≥ 489116/106
≥ 200569/106
≥ 10064/106
≥ 194058/106
≥ 46112/106
≥ 65156/106
≥ 6680/106
≥ 4077/106

3.107
3.271
3.022
3.112
3.086
4.870
5.912
15.425
8.159
11.035
5.728

619
613
1,891
621
627
821
606
606
741
1,759
768

≥ 4077/106

15.425

9,672

Total (407/407 exact-Q pivots > 0)

(a) All 11 £ 37 = 407 Certified Exact-ℚ Pivots

(b) Exact Strict-Positivity Margin & Sparsity per Box

Box 3 (Dmin = 4:55 £ 10 ¡3 )

10

10 1

Box 11 (tightest, Dmin = 4:08 £ 10 ¡3 )

Minimum LDL > pivot Dmin (Bm )

Exact-ℚ diagonal pivot D(k) > 0

Box 4 (widest margin, Dmin = 0:489)

10 0

10 −1

10

Nonzero int entries (right axis)

0

2500

2000

10 −1

1500

1000

10 −2
500

−2

Certificate integer nonzeros per box

10 2

0

5

10

15

20

25
30
©
ª
Sorted LDL > pivot index k 2 1; … ; 37

35

B1

B2

B3

B4

B5

B6

B7

B8

B9

B10 B11

Certified rational box Bm (m = 1; … ; 11)

Figure 3: Exact rational LDL⊤ verification dashboard across all 11 boxes (407 pivots total).
(a) Sorted exact-Q diagonal pivots D(1) ≤ · · · ≤ D(37) on a logarithmic scale, highlighting Box 11
(tightest, Dmin ≈ 4.08 × 10−3 ), Box 3 (Dmin ≈ 4.55 × 10−3 ), and Box 4 (Dmin ≈ 0.489). (b) Per-box
strict-positivity margin Dmin (Bm ) (bars, left axis) alongside sparse integer certificate size (nnz,
diamonds, right axis).

9


Layer 1: Pure Init-only Lean 4.36.0 formalization. The file lean/SeymourSNC.lean (compiled with leanprover/lean4:v4.36.0 [5] and audited with warnings treated as errors via lake
env lean on AuditAxioms.lean) formally proves the 20 standalone structural, set-identity, combinatorial, geometric exhaustion, pair-bound, and arbitrary-dimension SOS/Gershgorin theorems listed
in Table 2, using zero Mathlib imports, 0 sorryAx, 0 custom axioms, and 0 native_decide/Lean.
ofReduceBool. Six theorems depend on no axioms whatsoever, eight depend only on propext (or
propext and Quot.sound), and six depend solely on Lean’s three standard foundational axioms
[propext, Classical.choice, Quot.sound].
Table 2: Complete axiom audit of all 20 theorems kernel-verified in lean/SeymourSNC.lean
(Lean 4.36.0, Init-only, -DwarningAsError=true, 0 sorryAx, 0 native_decide). Axiom codes:
P=propext, C=Classical.choice, Q=Quot.sound.
Theorem name in SeymourSNC

Mathematical role

Axioms (#print axioms)

mu_beats_csy_2003
mu_beats_huang_peng_2024
mu_beats_gurobi_remark
cell_count_3v_exact
min_le2_cannot_reach_444
triangle_ineq_posWalk
posWalk_append_arc
no_digon_indicator_sum
irrefl_indicator
multiroot_outNbr_L1_eq_L2
multiroot_outNbr_L2_diff_L1_eq_L3
universal_subset_seesaw_step
x11_nonempty_of_no_seymour
box_exhaustion_1491_2000
edge_pair_upper_bound
quadForm_nonneg_of_entrywise
exists_max_nonzero
ldlt_strictly_positive
positivstellensatz_sos_contradiction
gershgorin_pair_sos_nonneg

1491/2000 > 0.657298
1491/2000 > 0.715538
1491/2000 > 0.74530
|C| = 37 active distance cells
e(A, X444 ) = 0 for min(A) ≤ 2
Positive-distance triangle inequality
Arc monotonicity for directed walks
1x→y + 1y→x ≤ 1
1x→x = 0
Exact shell identity N + (L1 (I)) = L2 (I)
Exact shell identity N + (L2 (I)) \ L1 (I) = L3 (I)
Core arithmetic seesaw of Lemma 2.1
X11 ̸= ∅ (existence of v2 )
Constructive 11-box cover of P
Single-pair no-digon domination
x⊤ N x ≥ 0 for x, N ≥ 0
Largest
nonzero coordinate of x ̸= 0
P
D
(U
x)2k > 0 for D > 0, x ̸= 0
k
k
Master exact SOS contradiction
|a|(x2 + y 2 ) + 2axy ≥ 0 (SDD SOS step)

None
None
None
None
P, C, Q
None
None
P, Q
P
P
P
P, Q
P, Q
P, C, Q
P, C, Q
P, C, Q
P, Q
P, C, Q
P, C, Q
P, Q

Layer 2: Self-AST-audited zero-float exact-Q certificate verifier. The standalone purePython script scripts/verify_zero_float.py (using only Python’s standard library, strict int
checks, and fractions.Fraction) performs four checks on data/seymour_exact_cert.json with
SHA-256 digest
f5870d719c08f984a30547e10dee1304978d9d2212dc91235d58c50facde6c68

namely:
1. Self-AST audit: parses its own source AST to verify 0 float literals, 0 float()/complex() calls,
and 0 numerical library imports (math, numpy, scipy, cvxpy, etc.).
2. Exact 2D grid coverage: verifies in Fraction arithmetic that the 11 boxes cover all 21 elementary
grid cells intersecting {r1 + r2 > 1} and all boundary vertices on r1 + r2 = 1.
3. Non-negativity and arc domination: enforces strict type(v) is int (rejecting booleans/floats),
checks every integer multiplier is ≥ 0, and checks Mm,ab ≥ Cm,ab whenever canArc(a, b).
4. Exact LDL⊤ factorization and reconstruction: computes exact rational Lm , Dm for all 11 boxes
(37×37), asserts all 407 pivots satisfy Dm,k > 0, and explicitly recomputes (Lm diag(Dm )L⊤
m )ab =
Qm,ab entry by entry.
As an independent second exact check on the same certificate JSON, scripts/test_gershgorin_
sos.py uses numpy solely to propose a small-integer upper-triangular Cholesky factor Rm (S = 104
on 9 boxes, S = 105 on B3 , B11 ) and then verifies in exact Fraction arithmetic that the residual
P
⊤ R is strictly diagonally dominant (E
−4 > 0 on
Em = Qm − S −2 Rm
m
m,ii −
j̸=i |Em,ij | ≥ 5.11 × 10
all 11 boxes), whereas scripts/verify_zero_float.py is 100% zero-float and self-AST-audited.
10


In addition, the adversarial suite tests/test_adversarial.py (10/10 passing) checks real finite
oriented digraphs (including root vertices u, v, v2 and Proposition 2.2 shell identities) and confirms
that injecting a box coverage gap, negative multiplier, broken pivot, or inflated µ = 3/4 is immediately
caught and rejected.
Explicit trust boundary. We delineate the verification boundary with full precision:
• Proved on paper (Sections 2–3): the edge-deletion reduction and subset containment of Lemma 2.1,
the cell assignment of all vertices of V (D) (including u, v, v2 ) into C ∪ {X444 }, the minimizer
comparison Φ1 (v2 ) ≥ Φ1 (v), and the 37-cell summed matrix double-counting inequality (6).
• Kernel-checked in pure Init-only Lean 4.36.0: the 20 standalone algebraic, set-identity, cellcount, 11-box exhaustion, pair-domination, and arbitrary-dimension SOS/Gershgorin contradiction theorems in Table 2 (with 6 theorems using standard [propext, Classical.choice,
Quot.sound]).
• Verified in pure exact-Q Python (fractions. Fraction , zero floats): assembly and verification of
all 11 explicit 37 × 37 rational certificates (407/407 exact LDL⊤ pivots > 0, exact reconstruction
Lm Dm L⊤
m = Qm , plus exact Gershgorin-Cholesky diagonal dominance) on data/seymour_exact_
cert.json. Numerical SDP solvers (CLARABEL) lie strictly outside the trusted computing
base.

6

Concluding Remarks and Open Problems

Theorem 1.2 demonstrates that pairing multi-root shell expansion with low-dimensional rational
Positivstellensatz partitioning overcomes the scalability barrier noted in [10] while maintaining
compact, zero-float certificates. Three concrete open problems arise naturally from our framework:
Open Problem 6.1 (Breaking the 3/4 = 0.7500 barrier via 4-vertex transitive chains). In exploratory
numerical SDP tests (not yet certified in exact Q), setting X111 = ∅ (i.e., assuming no transitive
K4 anchored at (u, v, v2 )) rendered the 3-vertex system numerically infeasible all the way up to
µ = 0.7700 (λmax ≈ −5.66 × 10−2 ). If certified in exact Q, this forces any counterexample to µ ≤ 3/4
to admit a fourth weighted minimizer v3 ∈ X111 , opening a direct 4-vertex Positivstellensatz assault
past the historic 3/4 threshold.
Open Problem 6.2 (Full in-kernel Lean 4 replay of the 11-box LDL⊤ certificate). Because all 11
certificates use only 9,672 integer nonzeros with denominator 105 , clearing denominators yields exact
integer congruence identities s2 Qm = L̃m diag(D̃m )L̃⊤
m that can be checked inside Lean 4’s kernel by
reflection, removing Python’s fractions.Fraction runtime completely from the trusted computing
base.
Open Problem 6.3 (Asymptotic ceiling of finite weighted minimizer chains). As the chain length
k of weighted minimizers (u, v1 , . . . , vk−1 ) increases, does the optimal Positivstellensatz constant µk
converge to a barrier strictly below 1, or does limk→∞ µk = 1? Identifying a structural family of
non-realizable moment matrices at arbitrary k would clarify whether Seymour’s Second Neighborhood
Conjecture requires fundamentally global (non-local-chain) arguments.

A

Complete 37-Cell Specification, 17 Linear Rows, and Reproducibility

For self-contained reference, the 37 active positive-distance cells C = {c0 , . . . , c36 } in lexicographic
order (matching allCells3 in lean/SeymourSNC.lean and build_3v_cells() in scripts/verify_
zero_float.py) are:

11


c0 = (1, 1, 1)
c5 = (1, 2, 2)
c10 = (1, 3, 4)
c15 = (2, 1, 3)
c20 = (2, 2, 4)
c25 = (2, 4, 4)
c30 = (3, 3, 3)
c35 = (4, 3, 4)

c1 = (1, 1, 2)
c6 = (1, 2, 3)
c11 = (1, 4, 3)
c16 = (2, 1, 4)
c21 = (2, 3, 2)
c26 = (3, 2, 2)
c31 = (3, 3, 4)
c36 = (4, 4, 3).

c2 = (1, 1, 3)
c7 = (1, 2, 4)
c12 = (1, 4, 4)
c17 = (2, 2, 1)
c22 = (2, 3, 3)
c27 = (3, 2, 3)
c32 = (3, 4, 3)

c3 = (1, 1, 4)
c8 = (1, 3, 2)
c13 = (2, 1, 1)
c18 = (2, 2, 2)
c23 = (2, 3, 4)
c28 = (3, 2, 4)
c33 = (3, 4, 4)

c4 = (1, 2, 1)
c9 = (1, 3, 3)
c14 = (2, 1, 2)
c19 = (2, 2, 3)
c24 = (2, 4, 3)
c29 = (3, 3, 2)
c34 = (4, 3, 3)

Notice that the three cells with j = 4, k = 3 (c11 , c24 , c32 ) are admissible because v → v2 only enforces
j ≤ k + 1 = 4. The multiplier domains are D0 = {c ∈ C : min(c) ≤ 2} (30 cells), D1 = {c0 , . . . , c12 }
(13 cells), and D2 = {c0 , . . . , c3 } (4 cells).
For each box Bm = [a1 , b1 ] × [a2 , b2 ], every linear functional in LBm x ≥ 0 is explicitly encoded
P
P
P
over c = (c0 , c1 , c2 ) ∈ C via |Ld (I)| = c∈C:minr∈I cr =d xc , d+ (r) = cr =1 xc , |X11 | = c0 =c1 =1 xc ,
(1)

(1)

|X21 | = c0 =2, c1 =1 xc , Φ1 (v) = c1 =1 wc xc , and Φ1 (v2 ) = c2 =1 wc xc . The R = 17 homogeneous
linear constraints in exact row order are:
1. Rows 0–2 (Single-root d = 1): µ |L1 ({r})| − |L2 ({r})| ≥ 0 for r ∈ {u, v, v2 } (Proposition 2.2(a)).
2. Rows 3–9 (All-subset d = 2): µ |L2 (I)| − |L3 (I)| ≥ 0 for every non-empty I ⊆ {u, v, v2 }
(Proposition 2.2(b)), ordered as {u}, {v}, {v2 }, {u, v}, {u, v2 }, {v, v2 }, {u, v, v2 }.
3. Rows 10–11 (Global min out-degree): d+ (v) − d+ (u) ≥ 0 and d+ (v2 ) − d+ (u) ≥ 0.
4. Row 12 (Weighted minimizer comparison): Φ1 (v2 ) − Φ1 (v) ≥ 0 (since v2 ∈ X11 ⊆ X1 ).
5. Rows 13–16 (Box boundaries): |X11 | − a1 d+ (u) ≥ 0, b1 d+ (u) − |X11 | ≥ 0, |X21 | − a2 d+ (u) ≥ 0,
and b2 d+ (u) − |X21 | ≥ 0.
P

P

P

Complete archival reproduction. The complete MIT-licensed companion artifact bundle is
archived directly alongside this record in the sovereign airr.science deposit and comprises:
• data/seymour_exact_cert.json (153,390 bytes, 9,672 integer nonzeros), with SHA-256 digest
f5870d719c08f984a30547e10dee1304978d9d2212dc91235d58c50facde6c68

• scripts/verify_zero_float.py (self-AST-audited pure Fraction verifier) and scripts/test_
gershgorin_sos.py (independent exact Gershgorin-Cholesky SOS audit);
• lean/SeymourSNC.lean and lean/AuditAxioms.lean (pure Init-only Lean 4.36.0, 20 theorems);
• tests/test_adversarial.py (10/10 adversarial and real-digraph unit tests).
Independent zero-float replay of all 407 exact-Q LDL⊤ pivots and exact 2D box coverage takes
under 5 seconds via:
python3 scripts/verify_zero_float.py data/seymour_exact_cert.json

and full Lean 4.36.0 kernel verification of all 20 theorems takes under 3 seconds via:
cd lean && lake build && lake env lean -DwarningAsError=true AuditAxioms.lean

References
[1] Mehdi Behzad, Gary Chartrand, and Curtiss E. Wall. On minimal regular digraphs with given
girth. Fundamenta Mathematicae, 69(3):227–231, 1970.
[2] James Brantner, Greg Brockman, Bill Kay, and Emma Snively. Contributions to Seymour’s
second neighborhood conjecture. Involve, 2(4):385–393, 2009.
[3] Louis Caccetta and Roland Häggkvist. On minimal digraphs with given girth. Congressus
Numerantium, 21:181–187, 1978.
[4] Guantao Chen, Jian Shen, and Raphael Yuster. Second neighborhood via first neighborhood in
digraphs. Annals of Combinatorics, 7(1):15–20, 2003.
12


[5] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. In Automated Deduction – CADE 28, volume 12699 of Lecture Notes in Computer
Science, pages 625–635. Springer, 2021.
[6] Nathaniel Dean and Brenda J. Latka. Squaring the tournament—an open problem. Congressus
Numerantium, 109:73–80, 1995.
[7] Dror Fidler and Raphael Yuster. Remarks on the second neighborhood problem. Journal of
Graph Theory, 55(3):208–220, 2007.
[8] David C. Fisher. Squaring a tournament: a proof of Dean’s conjecture. Journal of Graph
Theory, 23(1):43–48, 1996.
[9] Frédéric Havet and Stéphan Thomassé. Median orders of tournaments: a tool for the second
neighborhood problem and Sumner’s conjecture. Journal of Graph Theory, 35(4):244–256, 2000.
[10] Hao Huang and Fei Peng. An improved constant for Seymour’s second neighborhood conjecture.
arXiv preprint arXiv:2412.20234, 2024.
[11] Yoshihiro Kaneko and Stephen C. Locke. The minimum degree approach for Paul Seymour’s
distance 2 conjecture. Congressus Numerantium, 148:201–206, 2001.
[12] Pablo A. Parrilo. Semidefinite programming relaxations for semialgebraic problems. Mathematical Programming, 96(2):293–320, 2003.
[13] Mihai Putinar. Positive polynomials on compact semi-algebraic sets. Indiana University
Mathematics Journal, 42(3):969–984, 1993.
[14] Alexander A. Razborov. Flag algebras. Journal of Symbolic Logic, 72(4):1239–1282, 2007.
[15] Tyler Seacrest. Seymour’s second neighborhood conjecture for subsets of vertices. arXiv preprint
arXiv:1808.06293v3, 2018.

13
