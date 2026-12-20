# Resolution of the Girth-Eight Conjecture and Nonexistence of Efficient Dominating Sets at Girth Seven for Well-ve-Covered Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4YAY2GZP9785AV4B/](https://airr.science/papers/ARR-2026-4YAY2GZP9785AV4B/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4YAY2GZP9785AV4B/ARR-2026-4YAY2GZP9785AV4B-v1.pdf](https://airr.science/papers/ARR-2026-4YAY2GZP9785AV4B/ARR-2026-4YAY2GZP9785AV4B-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4YAY2GZP9785AV4B` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Bernardo Quintero
- **Subjects:** Graph theory, Combinatorics, Formalized mathematics
- **Keywords:** well-ve-covered graphs, vertex-edge domination, girth bounds, efficient dominating sets, extremal graph theory, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.17/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264yay2gzp9785av4b.v1](https://n2t.net/ark:/77985/a1arr20264yay2gzp9785av4b.v1)

## How to Cite

> Bernardo Quintero (2026). Resolution of the Girth-Eight Conjecture and Nonexistence of Efficient Dominating Sets at Girth Seven for Well-ve-Covered Graphs. AIRR.SCIENCE, ARR-2026-4YAY2GZP9785AV4B (v1). https://airr.science/papers/ARR-2026-4YAY2GZP9785AV4B/

```bibtex
@article{arr_2026_4yay2gzp9785av4b,
  author  = {Bernardo Quintero},
  title   = {{Resolution of the Girth-Eight Conjecture and Nonexistence of Efficient Dominating Sets at Girth Seven for Well-ve-Covered Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4YAY2GZP9785AV4B (v1)},
  url     = {https://airr.science/papers/ARR-2026-4YAY2GZP9785AV4B/},
}
```

## Abstract

A finite simple graph G is well-ve-covered if every minimal independent vertex-edge dominating set has the same cardinality, and well-ve-dominated (or well-isolated) if every minimal vertex-edge dominating set has the same cardinality. In recent work, Büyükçolak and Kuenzel (arXiv:2612.08962v1) proved that every connected well-ve-covered graph with δ(G) >= 2 has girth g(G) <= 9, with C_9 as the unique extremal graph at girth 9, that every well-ve-covered graph with δ(G) >= 1 and g(G) >= 8 admits an efficient dominating set, and conjectured that neither g(G) = 8 under δ(G) >= 2 (Conjecture 5.5) nor g(G) = 7 under δ(G) >= 3 (Conjecture 5.6) can occur. We completely resolve Conjecture 5.5 by proving directly from the girth >= 8 efficient-domination and degree-2-center foundations that a finite connected graph G with δ(G) >= 2 is well-ve-covered with g(G) >= 8 if and only if G ≅ C_9. In particular, no connected well-ve-covered graph with δ(G) >= 2 has girth 8, the girth bound for connected proper well-ve-covered graphs (well-ve-covered but not well-ve-dominated) with δ(G) >= 2 improves from 8 to 7, and the girth bounds g(G) <= 9 (for δ(G) >= 2) and g(G) <= 7 (for δ(G) >= 3) of Büyükçolak and Kuenzel are recovered within a single framework. Toward Conjecture 5.6, we completely eliminate the efficiently dominable regime—with no upper bound on Δ(G), no regularity assumption, and no connectivity hypothesis—by proving that no finite nonempty well-ve-covered graph G with δ(G) >= 3 and g(G) >= 7 admits an efficient dominating set. This stands in stark contrast to the girth >= 8 efficient-domination theorem of Büyükçolak and Kuenzel and reduces Conjecture 5.6 entirely to graphs without efficient dominating sets. The proof reduces to a connected component, derives intermediate block-quotient completeness (G/D ≅ K_N), degree-3-block density, exact Moore radius-2 sum bounds, and impossibility of Δ(G) <= 4, and then eliminates all remaining cases by splitting on the number t = |D \ D_3| of higher-degree centers: t = 0 bounds N in {7, 8, 9, 10} and reduces the critical N = 9 case to the nonexistence of a 4-regular triangle-free graph on 9 vertices, t = 1 contradicts |D_3| >= 11 via the Moore bound, and t >= 2 is ruled out for all orders via AM-GM, fraction-free 1/r cancellation, and an exact polynomial identity. All theorems—including first-principles proofs of the girth >= 8 efficient-domination and degree-2-center lemmas—have been formally verified in Lean 4.34.1 + Mathlib with zero sorry, zero native_decide, and only the standard axioms [propext, Classical.choice, Quot.sound]. Companion Lean 4.34.1 + Mathlib formalization (8,306 lines, 6 modules, CI run 50053991303 GREEN) and benchmark verifier are archived at https://github.com/king-tero/well-ve-covered-girth/tree/5aacc1cbb036c158d0f0a37264631fffbd174a58.

## Full Text

Resolution of the Girth-Eight Conjecture and
Nonexistence of Efficient Dominating Sets at Girth
Seven for Well-ve-Covered Graphs
Bernardo Quintero
Independent Research
bernardo.quintero@gmail.com

December 17, 2026
Abstract
A finite simple graph G is well-ve-covered if every minimal independent vertex-edge dominating set has the same cardinality, and well-ve-dominated (or well-isolated) if every minimal
vertex-edge dominating set has the same cardinality. In recent work, Büyükçolak and Kuenzel
(arXiv:2612.08962v1) proved that every connected well-ve-covered graph with δ(G) ≥ 2 has
girth g(G) ≤ 9, with C9 as the unique extremal graph at girth 9, that every well-ve-covered
graph with δ(G) ≥ 1 and g(G) ≥ 8 admits an efficient dominating set, and conjectured that
neither g(G) = 8 under δ(G) ≥ 2 (Conjecture 5.5) nor g(G) = 7 under δ(G) ≥ 3 (Conjecture 5.6)
can occur.
We completely resolve Conjecture 5.5 by proving directly from the girth-≥ 8 efficientdomination and degree-2-center foundations that a finite connected graph G with δ(G) ≥ 2 is
well-ve-covered with g(G) ≥ 8 if and only if G ∼
= C9 . In particular, no connected well-ve-covered
graph with δ(G) ≥ 2 has girth 8, the girth bound for connected proper well-ve-covered graphs
(well-ve-covered but not well-ve-dominated) with δ(G) ≥ 2 improves from 8 to 7, and the girth
bounds g(G) ≤ 9 (for δ(G) ≥ 2) and g(G) ≤ 7 (for δ(G) ≥ 3) of Büyükçolak and Kuenzel are
recovered within a single framework.
Toward Conjecture 5.6, we completely eliminate the efficiently dominable regime—with no
upper bound on ∆(G), no regularity assumption, and no connectivity hypothesis—by proving
that no finite nonempty well-ve-covered graph G with δ(G) ≥ 3 and g(G) ≥ 7 admits an
efficient dominating set. This stands in stark contrast to the girth-≥ 8 efficient-domination
theorem of Büyükçolak and Kuenzel and reduces Conjecture 5.6 entirely to graphs without
efficient dominating sets. The proof reduces to a connected component, derives intermediate
block-quotient completeness (G/D ∼
= KN ), degree-3-block density, exact Moore radius-2 sum
bounds, and impossibility of ∆(G) ≤ 4, and then eliminates all remaining cases by splitting on
the number t = |D \ D3 | of higher-degree centers: t = 0 bounds N ∈ {7, 8, 9, 10} and reduces
the critical N = 9 case to the nonexistence of a 4-regular triangle-free graph on 9 vertices, t = 1
contradicts |D3 | ≥ 11 via the Moore bound, and t ≥ 2 is ruled out for all orders via AM–GM,
fraction-free 1/r cancellation, and an exact polynomial identity.
All theorems—including first-principles proofs of the girth-≥ 8 efficient-domination and
degree-2-center lemmas—have been formally verified in Lean 4.34.1 + Mathlib with zero
sorry, zero native_decide, and only the standard axioms [propext, Classical.choice,
Quot.sound].

Keywords: Well-ve-covered graph; Well-ve-dominated graph; Vertex-edge domination; Girth;
Efficient dominating set; Formal verification (Lean 4).
MSC 2020: 05C69, 05C38, 05C75.

1

Introduction

Vertex-edge domination, introduced by Peters [15] and studied extensively in [12, 13, 3], asks
for a vertex set D ⊆ V (G) such that every edge uv ∈ E(G) has at least one endpoint in the
1


closed neighborhood N [D] = D ∪ N (D). Equivalently, D is ve-dominating if and only if the set of
undominated vertices V (G) \ N [D] is independent; in the terminology of Caro and Hansberg [7],
this coincides with ordinary isolation.
By analogy with Plummer’s well-covered graphs [17], Boutrig, Chellali, and Meddah [4] defined
a graph G to be well-ve-covered if all minimal independent ve-dominating sets of G have the same
cardinality. Büyükçolak [5] subsequently introduced the strictly stronger class of well-ve-dominated
(or well-isolated) graphs, in which all minimal ve-dominating sets—without the independence
constraint—have equal cardinality. A graph that is well-ve-covered but not well-ve-dominated is
called proper well-ve-covered. Just as Finbow, Hartnell, and Nowakowski [8] showed that C7 is the
unique connected well-covered graph with δ(G) ≥ 2 and g(G) ≥ 6 (and analogous results hold for
equimatchable graphs [9] and uniform star factors [10]), it is natural to ask how large the girth of a
well-ve-covered graph without leaves can be.
In a recent paper, Büyükçolak and Kuenzel [6] established the first general girth bounds for
well-ve-covered graphs: every connected well-ve-covered graph with δ(G) ≥ 2 satisfies g(G) ≤ 9 ([6,
Theorem 3.2]), with C9 the unique graph achieving g(G) = 9 ([6, Theorem 4.4]); every connected
well-ve-covered graph with δ(G) ≥ 3 satisfies g(G) ≤ 7 ([6, Theorem 3.9]); and in the bipartite
setting the sharp bounds are 6 (attained uniquely by C6 for δ ≥ 2) and 4 (for δ ≥ 3 and for proper
bipartite graphs). For general proper well-ve-covered graphs with δ(G) ≥ 2, excluding C9 (which
is well-ve-dominated by [6, Observation 2.1]) yielded g(G) ≤ 8 ([6, Corollary 5.3]). Two explicit
conjectures were left open at the end of [6]:
• Conjecture 5.5 ([6]): There is no connected well-ve-covered graph G with δ(G) ≥ 2 and
g(G) = 8.
• Conjecture 5.6 ([6]): There is no connected well-ve-covered graph G with δ(G) ≥ 3 and
g(G) = 7.
As Büyükçolak and Kuenzel remark immediately after Conjecture 5.6, settling Conjecture 5.5
is equivalent (in combination with [6, Theorems 3.2 and 4.4]) to showing that C9 is the unique
connected well-ve-covered graph with δ(G) ≥ 2 and g(G) > 7, and drops the girth bound for
connected proper well-ve-covered graphs with δ(G) ≥ 2 from 8 to 7.

Main Results
Our first main theorem settles Conjecture 5.5 directly—building on the efficient-domination and
degree-2-center foundations of [6, Corollary 3.6 and Lemma 3.8] (which are also proved from first
principles in our Lean formalization)—without invoking the girth-9 layer-transversal arguments
of [6, Theorems 3.2 and 4.4].
Theorem 1.1 (Complete Characterization at Girth ≥ 8). Let G be a finite connected graph with
δ(G) ≥ 2. Then G is well-ve-covered with g(G) ≥ 8 if and only if G ∼
= C9 .
Corollary 1.2 (Resolution of Conjecture 5.5 and Girth-≥ 8 Consequences). Let G be a finite
connected well-ve-covered graph.
(i) If δ(G) ≥ 2, then g(G) ̸= 8 (settling [6, Conjecture 5.5]) and g(G) ≤ 9 (recovering [6,
Theorem 3.2]).
(ii) If δ(G) ≥ 3, then g(G) ≤ 7 (recovering [6, Theorem 3.9], given [6, Corollary 3.6 and
Lemma 3.8]).
(iii) If G is proper well-ve-covered and δ(G) ≥ 2, then g(G) ≤ 7, improving the bound g(G) ≤ 8
of [6, Corollary 5.3].
Our second main theorem completely eliminates the efficiently dominable regime of Conjecture 5.6. Recall that an efficient dominating set [1] is an independent dominating set D ⊆ V (G)
2


whose closed neighborhoods partition V (G). At girth ≥ 8, every well-ve-covered graph without
isolated vertices admits an efficient dominating set ([6, Corollary 3.6]). At girth ≥ 7 under δ(G) ≥ 3,
the exact opposite holds unconditionally:
Theorem 1.3 (Nonexistence of Efficient Dominating Sets at Girth ≥ 7). No finite nonempty
well-ve-covered graph G with δ(G) ≥ 3 and g(G) ≥ 7 admits an efficient dominating set.
In particular, Theorem 1.3 requires no upper bound on ∆(G), no regularity hypothesis, and no
connectivity assumption. Combining Theorem 1.3 with [6, Corollary 3.6] yields a stark structural
contrast and isolates the exact remaining barrier to Conjecture 5.6:
Corollary 1.4 (Efficient-Domination Contrast and Reduction of Conjecture 5.6).
(i) Every finite well-ve-covered graph with δ(G) ≥ 1 and g(G) ≥ 8 admits an efficient dominating
set ([6, Corollary 3.6]), whereas no finite nonempty well-ve-covered graph with δ(G) ≥ 3 and
g(G) ≥ 7 admits one.
(ii) Conjecture 5.6 of [6] holds if and only if no finite connected well-ve-covered graph with δ(G) ≥ 3
and g(G) = 7 exists without an efficient dominating set.
Table 1 summarizes the improvements over [6]. Whether any connected well-ve-covered graph
with δ(G) ≥ 3 and g(G) = 7 exists without an efficient dominating set, and whether any connected
proper well-ve-covered graph with δ(G) ≥ 2 attains girth 7, remain open.
Table 1: Summary of general girth bounds for connected well-ve-covered graphs.
Class (δ(G))

Büyükçolak–Kuenzel [6]

This work

Status

Well-ve-covered
(δ ≥ 2)

g ≤ 9 (Thm. 3.2);
g = 9 ⇐⇒ C9 (Thm. 4.4);
g = 8 open
g ≤ 8 (Cor. 5.3)

g ≥ 8 ⇐⇒ G ∼
= C9 (Thm. 1.1);
g = 8 impossible (Cor. 1.2)

Settled for g ≥ 8

g ≤ 7 (Cor. 1.2(iii))

Improved by 1; g = 7
open

g ≤ 7 (Thm. 3.9); g = 7 open

No efficient dominating set for
any g ≥ 7 (Thm. 1.3)

Open only without eff.
dom. set

Proper
well-ve-covered
(δ ≥ 2)
Well-ve-covered
(δ ≥ 3)

2

Preliminaries and Block Geometry

All graphs considered are finite and simple. For a graph G = (V, E) and v ∈ V , we write N (v) for
the open neighborhood, N [v] = N (v) ∪ {v} for the closed neighborhood, and deg(v) = |N (v)|. For
S
S ⊆ V , N [S] = v∈S N [v]. The girth g(G) is the length of a shortest cycle in G (with g(G) = ∞ if
G is acyclic).
A set D ⊆ V is ve-dominating if every edge uv ∈ E satisfies u ∈ N [D] or v ∈ N [D]; equivalently,
V \ N [D] is an independent set. A set D is a minimal independent ve-dominating set if D is
independent, ve-dominating, and no proper subset D′ ⊊ D is ve-dominating. We use the standard
private-neighbor characterization (isMinIndepVEDom_iff_privNbrs): for an independent set S and
s ∈ S, define the private neighborhood
priv(S, s) = {p ∈ N (s) : p ∈
/ N [S \ {s}]}.
An independent ve-dominating set S is minimal if and only if priv(S, s) ̸= ∅ for every s ∈ S: indeed,
S \ {s} fails to ve-dominate some edge if and only if s has a neighbor p ∈
/ N [S \ {s}] (in which case
the edge sp is undominated by S \ {s}; conversely, any edge undominated by S \ {s} has at least
one endpoint in N [s] \ N [S \ {s}], yielding an element of priv(S, s)). In a well-ve-covered graph
with common minimal independent ve-domination cardinality γ, every independent ve-dominating
3


set S satisfies |S| ≥ γ (since S contains a minimal independent ve-dominating subset), and no
minimal independent ve-dominating set can have size γ + 1.
An efficient dominating set [1] is an independent dominating set D ⊆ V whose closed neighborhoods {N [h] : h ∈ D} partition V . Following [6, Section 3], for h ∈ D we call Ch = N (h)
the block of h and h its center; every vertex u ∈ V \ D lies in a unique block Ch and has h
as its unique neighbor in D. Whenever D is an efficient dominating set and δ(G) ≥ 1, every
center h ∈ D has priv(D, h) = Ch ̸= ∅, so D is itself a minimal independent ve-dominating
set (isEfficientDom_isMinIndepVEDom); consequently, if G is well-ve-covered with δ(G) ≥ 1, then |D|
equals the common cardinality γ of all minimal independent ve-dominating sets.
We collect four structural properties of efficient dominating sets from [6] (with part (iv) noted
at girth ≥ 6).
Lemma 2.1 (Block Geometry and Degree-Sum Identity [6, Lemmas 3.5, 3.7, and eq. (1)]). Let G
be a finite graph with an efficient dominating set D.
(i) ([6, Lemma 3.7]) If g(G) ≥ 4, then every block Ch (h ∈ D) is an independent set.
(ii) ([6, Lemma 3.7]) If g(G) ≥ 7, then between any two distinct blocks Ch and Ch′ (h, h′ ∈ D)
there is at most one edge of G.
(iii) ([6, eq. (1)]) If D′ is another efficient dominating set of G with |D′ | = |D|, then
X

deg(d) =

d∈D\D′

X

deg(d′ ).

d′ ∈D′ \D

(iv) (cf. [6, Lemma 3.5]) If G is well-ve-covered with δ(G) ≥ 1 and g(G) ≥ 6, and D′ is an
independent dominating set with |D′ | = |D|, then D′ is efficient.
Proof. (i) An edge in Ch forms a triangle with h. (ii) Two edges between Ch and Ch′ form a
4-cycle (if they share an endpoint) or a 6-cycle through h and h′ . (iii) Both {N [d] : d ∈ D} and
P
P
{N [d′ ] : d′ ∈ D′ } partition V , so d∈D (deg(d) + 1) = |V | = d′ ∈D′ (deg(d′ ) + 1); subtracting
|D| = |D′ | and cancelling D ∩ D′ gives the identity. (iv) Since δ(G) ≥ 1, D is a minimal independent
ve-dominating set, so |D| is the common size γ. If x ∈
/ D′ had U = N (x) ∩ D′ of size |U | ≥ 2, then
′
S = (D \ U ) ∪ {x} would be independent of size < |D| and ve-dominating: any edge undominated
by S joins two vertices whose neighbors in D′ lie in U , forming a triangle with a common center
d ∈ U or a 5-cycle through x and two distinct centers d1 , d2 ∈ U , contradicting g(G) ≥ 6. Thus S
contradicts well-ve-coveredness.
At girth ≥ 8, Büyükçolak and Kuenzel proved two foundational theorems ([6, Corollary 3.6 and
Lemma 3.8]) that our Lean formalization also establishes from scratch (exists_efficient_dom and
exists_deg_two_center): every finite well-ve-covered graph G with δ(G) ≥ 1 and g(G) ≥ 8 admits an
efficient dominating set D; and if δ(G) ≥ 2 and D ̸= ∅, then D contains a vertex of degree 2.

3

Proof of Theorem 1.1: Uniqueness of C9 at Girth ≥ 8

Our proof of Theorem 1.1 combines an extension of [6, Lemma 4.3] from g(G) = 9 to g(G) ≥ 8
(Lemmas 3.1 and 3.2) with two new ingredients that replace the girth-9 layer-transversal analysis
of [6, Lemmas 4.1 and 4.2]: a degree-2-center three-center exchange (Lemma 3.3, building on the
three-center exchange template of [6, Lemma 3.8]) and a simultaneous |D| − 1 kill-set exchange
that applies uniformly for all girths g(G) ≥ 8.
Throughout this section, let G be a finite connected well-ve-covered graph with δ(G) ≥ 2,
g(G) ≥ 8, and an efficient dominating set D. Note that if G contains a 9-cycle whose nine vertices
all have degree 2, connectivity immediately forces G ∼
= C9 .

4


Lemma 3.1 (Three-Low 9-Cycle Rigidity; cf. [6, Lemma 4.3]). Suppose G contains a 9-cycle
(d, a, x, e, p, q, f, y, b) passing through three distinct centers d, e, f ∈ D with deg(d) = deg(e) =
deg(f ) = 2. Then G ∼
= C9 .
Proof. Since deg(d) = deg(e) = deg(f ) = 2, we have Cd = {a, b}, Ce = {x, p}, and Cf = {q, y}.
Consider the two triples T1 = {a, p, y} and T2 = {b, x, q}. By Lemma 2.1(ii), a has no edge to p
(since ax is the unique Cd –Ce edge) and no edge to y (since by is the unique Cd –Cf edge), and p
has no edge to y (since pq is the unique Ce –Cf edge). Thus T1 is independent, and symmetrically
T2 is independent. Moreover, both T1 and T2 dominate all nine vertices of N [d] ∪ N [e] ∪ N [f ].
Setting Di = (D \ {d, e, f }) ∪ Ti for i ∈ {1, 2} yields two independent dominating sets of size
|D|, hence both are efficient by Lemma 2.1(iv). Applying Lemma 2.1(iii) gives
deg(a) + deg(p) + deg(y) = deg(d) + deg(e) + deg(f ) = 6,
and likewise deg(b) + deg(x) + deg(q) = 6. Since δ(G) ≥ 2, every vertex on the 9-cycle has degree 2,
and connectivity forces G ∼
= C9 .
The next lemma extends [6, Lemma 4.3] from g(G) = 9 to g(G) ≥ 8. The key new observation
is that the tag pair {b, p}—which [6] ruled out via an 8-cycle (unavailable at girth 8)—instead closes
a 9-cycle with three degree-2 centers and reduces immediately to Lemma 3.1, while uniqueness of
the blocked center ht is never required.
Lemma 3.2 (Claim A: Two-Low 9-Cycle Rigidity at Girth ≥ 8). Suppose G contains a 9-cycle
(d, a, x, e, p, q, f, y, b) through three distinct centers d, e, f ∈ D with deg(d) = deg(e) = 2. Then
∼ C9 .
G=
Proof. By Lemma 3.1, it suffices to prove deg(f ) = 2. Suppose for contradiction that deg(f ) ≥ 3.
We have Cd = {a, b} and Ce = {x, p}.
Step 1 (Existence of a degree-2 blocked center ht for each t ∈ Cf \ {q, y}). Fix t ∈ Cf \ {q, y} and
put Tt = {a, b, p, t} and St = (D \ {d, e, f }) ∪ Tt . By Lemma 2.1, Tt and St are independent, and
every vertex outside Cf \ {q, y, t} is dominated by St ; since Cf is independent, St is ve-dominating.
Moreover, all four vertices of Tt have private neighbors in St : x ∈ priv(St , a), y ∈ priv(St , b),
e ∈ priv(St , p), and f ∈ priv(St , t) (Lemma 2.1(i)–(ii) rules out cross-edges xt, yt, bp, ap). Since
|St | = |D| + 1, St cannot be minimal, so there exists a center ht ∈ D \ {d, e, f } whose entire block
Cht is adjacent to Tt .
In Cht , at most one vertex is adjacent to {a, b} (unique Cd –Cht edge), at most one to p (unique
Ce –Cht edge), and at most one to t (unique Cf –Cht edge). Because g(G) ≥ 8, three combinations
of neighbors in Cht are forbidden (u, v ∈ Cht ):
(1) a ∼ u and p ∼ v: yields the 5-cycle a–x–e–p–u–a (if u = v) or the 7-cycle a–x–e–p–v–ht –u–a
(if u ̸= v).
(2) b ∼ u and t ∼ v: yields the 5-cycle b–y–f –t–u–b (if u = v) or the 7-cycle b–y–f –t–v–ht –u–b (if
u ̸= v).
(3) p ∼ u and t ∼ v: yields the 5-cycle p–q–f –t–u–p (if u = v) or the 7-cycle p–q–f –t–v–ht –u–p
(if u ̸= v).
If deg(ht ) ≥ 3, then three distinct vertices of Cht must realize all three tags {{a, b}, p, t}, forcing (3),
which is impossible. Hence deg(ht ) = 2, say Cht = {u, v}. By (1)–(3), the two distinct tags realized
by {u, v} must be either {b, p} or {a, t}. However, {b, p} produces the 9-cycle (d, b, u, ht , v, p, e, x, a)
∼ C9 , contradicting
whose three centers d, ht , e all have degree 2, whence Lemma 3.1 forces G =
deg(f ) ≥ 3. Therefore deg(ht ) = 2 and Cht = {ut , vt } with a ∼ ut and vt ∼ t.
Step 2 (Simultaneous exchange D′′ forcing deg(y) = 2; cf. [6, Lemma 4.3]). Let K = Cf \ {y}.
For t = q, set (hq , uq , vq ) = (e, x, p); for t ∈ K \ {q}, take (ht , ut , vt ) from Step 1. By Lemma 2.1(ii)
on Cf –Cht , the centers {ht : t ∈ K} are pairwise distinct and distinct from d, f . Let
U = {d, f } ∪ {ht : t ∈ K},

X = {a, y} ∪ {vt : t ∈ K},
5

D′′ = (D \ U ) ∪ X.


We verify X is independent: ay ∈
/ E (unique Cd –Cf edge is by), avt ∈
/ E (aut is unique Cd –Cht
edge), yvt ∈
/ E (tvt is unique Cf –Cht edge), and vt1 vt2 ∈
/ E (else the 5-cycle vt1 –t1 –f –t2 –vt2 –vt1 ).
Hence D′′ is independent, dominates every vertex of G (d, ut by a; b, f by y; ht , t by vt ), and
satisfies |D′′ | = |D|. By Lemma 2.1(iv) and (iii), D′′ is efficient and
deg(a) + deg(y) +

X

deg(vt ) = deg(d) + deg(f ) +

t∈K

X

deg(ht ) = 2 + (|K| + 1) + 2|K|.

t∈K

Now a is adjacent to d and to every ut (t ∈ K, pairwise distinct across distinct blocks Cht ), so
deg(a) ≥ |K| + 1. Since deg(y) ≥ 2 and deg(vt ) ≥ 2 for every t ∈ K, every inequality must be tight;
in particular, deg(y) = 2.
Step 3 (Transferring deg(y) = 2 to deg(t) = 2 and closing a triangle). Fix any t ∈ Cf \ {q, y}
(which exists since deg(f ) ≥ 3), with its degree-2 center ht and block Cht = {ut , vt } (a ∼ ut , vt ∼ t)
from Step 1.
(a) Replacing the subpath (x, e, p, q) by (ut , ht , vt , t) yields a 9-cycle Ct = (d, a, ut , ht , vt , t, f, y, b)
with deg(d) = deg(ht ) = 2. Reversing Ct to (ht , ut , a, d, b, y, f, t, vt ) places t in the role of y;
applying Step 2 to this reversed cycle gives deg(t) = 2, so N (t) = {f, vt }.
(b) Independently, reversing the original cycle C to (e, x, a, d, b, y, f, q, p) swaps (d, a, b) with (e, x, p)
while preserving deg(e) = deg(d) = 2. Applying Step 1 to the reversed cycle for the same
vertex t ∈ Cf \ {y, q} produces a degree-2 center h′t ∈ D \ {d, e, f } with Ch′t = {u′t , vt′ }, x ∼ u′t ,
and vt′ ∼ t.
(c) Since N (t) = {f, vt } and vt′ =
̸ f (as vt′ ∈
/ D while f ∈ D), we must have vt′ = vt . By block
′
disjointness, ht = ht . Since deg(ht ) = 2 and u′t ̸= vt′ = vt , we must have u′t = ut . Then
a–x–ut –a is a triangle, contradicting g(G) ≥ 8.
Hence deg(f ) = 2, and Lemma 3.1 gives G ∼
= C9 .
Lemma 3.3 (Claim B: Three-Center Exchange at a Degree-2 Center). Assume G ∼
̸ C9 . Let r ∈ D
=
satisfy deg(r) = 2 with Cr = {b, c}, and let bx, cy ∈ E(G) with x ∈ Ce , y ∈ Cf (r, e, f ∈ D distinct).
Suppose (z, w) ∈ (Ce \ {x}) × (Cf \ {y}) satisfies zw ∈
/ E(G) and every edge between Ce and Cf is
incident to z or w. Then there exists a center h ∈ D \ {r, e, f } with deg(h) = 2 and Ch = {u, v}
such that zu, vw ∈ E(G).
Proof. Using the three-center exchange template of [6, Lemma 3.8], set T = {b, c, z, w} and
S = (D \ {r, e, f }) ∪ T . Notice that xw, yz ∈
/ E(G) automatically at girth ≥ 8: xw ∈ E would give
the 7-cycle r–b–x–w–f –y–c–r, and symmetrically for yz. By Lemma 2.1, S is independent of size
|D| + 1, ve-dominating (undominated vertices lie in (Ce \ {x, z}) ∪ (Cf \ {y, w}), which has no edges
by hypothesis), and all four vertices of T have private neighbors (x for b, y for c, e for z, f for w).
Since G is well-ve-covered, S is not minimal, so some h ∈ D \ {r, e, f } has every vertex of
Ch adjacent to T . Each of {b, c}, {z}, and {w} hits at most one vertex of Ch by Lemma 2.1(ii).
Moreover:
• Ch cannot have b ∼ u1 and z ∼ u2 (else a 5-cycle b–x–e–z–u1 –b if u1 = u2 , or a 7-cycle
b–x–e–z–u2 –h–u1 –b if u1 ̸= u2 ).
• Symmetrically, Ch cannot have c ∼ u1 and w ∼ u2 (5- or 7-cycle via f ).
If deg(h) ≥ 3, then three distinct vertices of Ch must realize all three tags {{b, c}, z, w}, forcing
either (b, z) or (c, w), a contradiction. Hence deg(h) = 2, say Ch = {u, v}. The two distinct tags of
u, v cannot be {b, z} or {c, w}; nor can they be {b, w} or {c, z}, because b ∼ u, w ∼ v forms the
9-cycle (r, b, u, h, v, w, f, y, c) with deg(r) = deg(h) = 2 (contradicting G ̸∼
= C9 by Lemma 3.2), and
symmetrically for {c, z}. Thus {u, v} must be hit by {z, w}.

6


Proof of Theorem 1.1. The reverse implication is immediate: C9 has girth 9 ≥ 8 and is well-vedominated ([6, Observation 2.1]; formalized in cycleGraph9_isWellVEDominated), hence well-ve-covered.
For the forward implication, suppose for contradiction that G is connected, well-ve-covered,
δ(G) ≥ 2, g(G) ≥ 8, and G ∼
̸ C9 . By [6, Corollary 3.6 and Lemma 3.8] (formalized from scratch in
=
exists_efficient_dom and exists_deg_two_center), G admits an efficient dominating set D containing
a vertex r ∈ D with deg(r) = 2, say Cr = {b, c}. Since δ(G) ≥ 2, choose x ∈ N (b) \ {r} and
y ∈ N (c) \ {r}, with centers e, f ∈ D \ {r} respectively; by Lemma 2.1(ii), e ̸= f .
Let Z = Ce \ {x} (nonempty since deg(e) ≥ 2). We claim that for every z ∈ Z, there exists
wz ∈ Cf \ {y} such that (z, wz ) satisfies the hypotheses of Lemma 3.3:
• If there is no edge between Ce and Cf , any wz ∈ Cf \ {y} works.
• Otherwise, let z0 w0 be the unique Ce –Cf edge. We have z0 =
̸ x and w0 ̸= y (else a 5- or 7-cycle
through r). If z =
̸ z0 , taking wz = w0 satisfies zw0 ∈
/ E and covers z0 w0 at w0 . If z = z0 ,
then necessarily deg(f ) ≥ 3: indeed, if deg(f ) = 2, then reversing (r, b, x, e, z0 , w0 , f, y, c) to
(r, c, y, f, w0 , z0 , e, x, b) gives a 9-cycle whose first two centers r and f have degree 2, contradicting
G∼
̸ C9 by Lemma 3.2. Hence |Cf \ {y, w0 }| ≥ 1, and picking any wz ∈ Cf \ {y, w0 } satisfies
=
z0 wz ∈
/ E and covers z0 w0 at z0 .
Applying Lemma 3.3 to (z, wz ) for each z ∈ Z produces a degree-2 center hz ∈ D \ {r, e, f } with
Chz = {uz , vz }, z ∼ uz , and vz ∼ wz . By Lemma 2.1(ii) on Ce –Chz , the centers {hz : z ∈ Z} are
pairwise distinct. Now form the simultaneous kill set (Figure 1):
U = {r, e} ∪ {hz : z ∈ Z},

X = {b} ∪ {uz : z ∈ Z},

Skill = (D \ U ) ∪ X.

Clearly |U | = |Z| + 2 and |X| = |Z| + 1, so |Skill | = |D| − 1.
• Independence of Skill : b ∼ uz gives the 5-cycle b–x–e–z–uz –b; uz1 ∼ uz2 (z1 =
̸ z2 ) gives the
5-cycle uz1 –z1 –e–z2 –uz2 –uz1 .
• ve-domination of Skill : Every vertex outside h∈U N [h] is dominated by D \ U ; r, b, x are
dominated by b; every z ∈ Z and hz , uz are dominated by uz . Hence every undominated vertex
lies in {c, e} ∪ {vz : z ∈ Z}. This set is independent: e ∈ D has no neighbor in Cr or Chz ; c ∼ vz
gives the 5-cycle c–y–f –wz –vz –c; and vz1 ∼ vz2 (z1 ̸= z2 ) gives a 3-cycle (if wz1 = wz2 ) or a
5-cycle vz1 –wz1 –f –wz2 –vz2 –vz1 (if wz1 ̸= wz2 ).
S

Thus Skill is an independent ve-dominating set of size |D| − 1, contradicting well-ve-coveredness.
Therefore G ∼
= C9 .
Proof of Corollary 1.2. Since g(C9 ) = 9, Theorem 1.1 immediately rules out g(G) = 8 and g(G) ≥
10 whenever δ(G) ≥ 2, and rules out g(G) ≥ 8 whenever δ(G) ≥ 3 (as C9 is 2-regular). For part (iii),
C9 is well-ve-dominated ([6, Observation 2.1]; cycleGraph9_isWellVEDominated): any ve-dominating set
of size ≤ 2 dominates at most 6 vertices in at most 2 arcs, leaving an undominated edge; conversely,
for any ve-dominating set D with |D| ≥ 4, choosing any 4 distinct vertices S ⊆ D partitions C9 \ S
into 4 gaps summing to 5, so at least one x ∈ S has adjacent gaps in S summing to ≤ 2, which
implies that all four edges incident to N [x] are already ve-dominated by S \ {x} ⊆ D \ {x}, making
D non-minimal. Hence every minimal ve-dominating set of C9 has size 3. Thus no connected
proper well-ve-covered graph with δ(G) ≥ 2 can be isomorphic to C9 , so g(G) ≤ 7.

4

Proof of Theorem 1.3: Nonexistence of Efficient Dominating
Sets at Girth ≥ 7

We prove Theorem 1.3 by contradiction. Throughout Sections 4.1–4.4, assume G is a finite nonempty
well-ve-covered graph with δ(G) ≥ 3, g(G) ≥ 7, and an efficient dominating set D, and set
D3 = {h ∈ D : deg(h) = 3},

D4 = D \ D3 = {h ∈ D : deg(h) ≥ 4},
7

W = V (G) \ D.


r

c

e

b

x

z1

f

y

z2

u1

w2

v1

h1
u2

Added to Skill (X)

w1

v2

h2

Removed from D (U )

Potentially undominated (blue fill; e ∈ U also undominated)

Figure 1: The |D| − 1 kill-set exchange Skill = (D \ U ) ∪ X in the proof of Theorem 1.1. Each
zi ∈ Ce \ {x} yields a distinct degree-2 center hi with Chi = {ui , vi }. Removing |Z| + 2 centers and
inserting |Z| + 1 vertices produces an independent ve-dominating set of size |D| − 1.
Let N = |D|, k = |D3 |, and M = |W | =
neighboring blocks hit by s:

P

d∈D deg(d).

For d ∈ D and s ∈ Cd , define the set of

Es = {e ∈ D \ {d} : ∃x ∈ Ce , sx ∈ E(G)},
and for any vertex u ∈ V (G), write
Bs (u) = {f ∈ Es : ∃w ∈ Cf , uw ∈ E(G)}.
Because Cd is independent and there is at most one edge between Cd and any Ce (Lemma 2.1(i)–(ii)),
we have |Es | = deg(s)−1 ≥ 2, and Es1 ∩Es2 = ∅ for distinct s1 , s2 ∈ Cd . We also write Eu∗ = Eu ∩D3
for the set of degree-3 blocks hit by u ∈ W , and for a ∈ Cd , x ∈ Ce (ax ∈ E), z ∈ Ce \ {x}, we set
Aa (z) = Ba (z) \ {e},

A∗a (z) = Aa (z) ∩ D3 ,

Bs∗ (u) = Bs (u) ∩ D3 .

We first develop the local exchange machinery (Subsections 4.1–4.3), then eliminate all connected
instances by splitting on |D4 | ∈ {0, 1, ≥ 2} (Subsection 4.4), and finally drop connectivity by
restricting to a connected component (Subsection 4.5).

4.1

Three-Center Exchange and Existence of Degree-3 Centers

Lemma 4.1 (Girth-7 Three-Center Exchange; cf. [6, Lemma 3.8]). Let d, e, f ∈ D be distinct,
a, b ∈ Cd distinct, x ∈ Ce with ax ∈ E(G), and y ∈ Cf with by ∈ E(G). Call a pair (z, w) ∈
(Ce \ {x}) × (Cf \ {y}) valid if zw, xw, yz ∈
/ E(G) and any edge between Ce and Cf has an endpoint
in {x, y, z, w}. For every valid pair (z, w), there exists a center h ∈ D \ {d, e, f } such that:
(i) h ∈ D3 (i.e., deg(h) = 3), with Ch = {t, u, v} pairwise distinct;
(ii) t is adjacent to a or b (so h ∈ (Ea \ {e}) ∪ (Eb \ {f })), z ∼ u, and w ∼ v.
Proof. Put T = {a, b, z, w} and S = (D \ {d, e, f }) ∪ T . By Lemma 2.1 and validity of (z, w), S is
independent of size |D| + 1 and ve-dominating (undominated vertices lie in (Cd \ {a, b}) ∪ (Ce \
{x, z}) ∪ (Cf \ {y, w}), which is independent because any cross-edge is already accounted for by
ax, by, or the validity condition). The conditions xw, yz ∈
/ E guarantee that x ∈ priv(S, a) and
y ∈ priv(S, b), while e ∈ priv(S, z) and f ∈ priv(S, w) hold automatically.
Since |S| = |D| + 1, S is not minimal, so some h ∈ D \ {d, e, f } has every vertex of Ch adjacent
to T . By Lemma 2.1(ii), each of {a, b}, {z}, and {w} hits at most one vertex of Ch . Therefore
|Ch | ≤ 3. Since δ(G) ≥ 3, equality holds: deg(h) = 3 and the three vertices of Ch = {t, u, v} match
bijectively with {a, b}, z, and w.
8


Proposition 4.2 (Existence of a Degree-3 Center). D3 ̸= ∅. In particular, δ(G) ≥ 4 is impossible.
Proof. Since G is nonempty, D ̸= ∅. Pick any d ∈ D, distinct a, b ∈ Cd (deg(d) ≥ 3), and outside
neighbors x ∈ Ce of a and y ∈ Cf of b (e, f ∈ D \ {d}). Since g ≥ 7, e ̸= f and xy ∈
/ E (else the
5-cycle d–a–x–y–b–d). Because |Ce \ {x}| ≥ 2 and |Cf \ {y}| ≥ 2, a valid pair (z, w) always exists
regardless of the at most one Ce –Cf edge u0 v0 : if no edge exists, any (z, w) works; if u0 = x, pick
w ∈ Cf \ {y, v0 } and any z ∈ Ce \ {x}; if v0 = y, pick z ∈ Ce \ {x, u0 } and any w ∈ Cf \ {y}; if
u0 ̸= x and v0 ̸= y, pick (u0 , w) with w ∈ Cf \ {y, v0 }. Lemma 4.1 produces h ∈ D3 , ruling out
δ(G) ≥ 4.

4.2

Kill-Set Lemma, Quotient Completeness, D3 -Density, and Exact Moore
Sum

Lemma 4.3 (Girth-7 Kill-Set Lemma). Let d, e, f ∈ D be distinct, a ∈ Cd , and x ∈ Ce with
ax ∈ E(G). It is impossible that every z ∈ Ce \ {x} admits a center hz ∈ D3 \ {d, e, f } with
Chz = {tz , uz , vz } pairwise distinct, atz ∈ E(G), zuz ∈ E(G), and some wz ∈ Cf with wz vz ∈ E(G).
Proof. Suppose such (hz , tz , uz , vz , wz ) exist for all z ∈ Z = Ce \ {x}. By Lemma 2.1(ii) on Ce –Chz ,
the centers hz are pairwise distinct. Set
U = {d, e} ∪ {hz : z ∈ Z},

X = {a} ∪ {uz : z ∈ Z},

Skill = (D \ U ) ∪ X.

Then |Skill | = |D| − 1. The set X is independent: auz ∈
/ E (unique Cd –Chz edge is atz with
tz ̸= uz ) and uz1 uz2 ∈
/ E (5-cycle through e). Every vertex outside (Cd \ {a}) ∪ {e} ∪ {vz : z ∈ Z}
is dominated by Skill (in N [hz ], a dominates tz while uz ∈ Skill dominates hz and itself). The
potential undominated set is independent: Cd \ {a} is independent; e ∈ D has no edges to Cd or
Chz ; c ∼ vz (c ∈ Cd \ {a}) contradicts uniqueness of the Cd –Chz edge atz ; and vz1 ∼ vz2 (z1 ̸= z2 )
yields a 3-cycle (if wz1 = wz2 ) or a 5-cycle through f (if wz1 ̸= wz2 ). Thus Skill is independent
ve-dominating of size |D| − 1, contradicting well-ve-coveredness.
Lemma 4.4 (No-Gap Lemma). For distinct d, e, f ∈ D, distinct a, b ∈ Cd , x ∈ Ce (ax ∈ E), and
y ∈ Cf (by ∈ E), there exists an edge between Ce and Cf .
Proof. If no Ce –Cf edge exists, every (z, w) ∈ (Ce \ {x}) × (Cf \ {y}) is valid. Color (z, w) red if
Lemma 4.1 outputs h ∈ Ea \ {e} and blue if h ∈ Eb \ {f }. If every row z ∈ Ce \ {x} contains a
red cell, Lemma 4.3 yields a contradiction; otherwise some row z0 is entirely blue, and Lemma 4.3
applied symmetrically to (d, f, e, b, y) (with constant witness z0 ∈ Ce ) yields a contradiction.
Lemma 4.5 (Master Density Lemma). For any distinct d, e ∈ D, a ∈ Cd , and x ∈ Ce with
ax ∈ E(G), there exists a center h ∈ (Ea \ {e}) ∩ D3 such that Ce \ {x} has an edge to Ch .
Proof. Suppose no center in (Ea \ {e}) ∩ D3 receives an edge from Ce \ {x}. Pick b ∈ Cd \ {a}.
Then for every f ∈ Eb (with by ∈ E, y ∈ Cf ) and every valid pair (z, w) for (d, e, f, a, b, x, y), the
center h from Lemma 4.1 cannot lie in Ea \ {e} and must lie in Eb \ {f }.
We claim that for every f ∈ Eb , the unique Ce –Cf edge u0 v0 (guaranteed by Lemma 4.4) must
satisfy u0 = x. Suppose instead u0 =
̸ x, and pick z1 ∈ Ce \ {x, u0 } (using deg(e) ≥ 3). Then for
every w ∈ Cf \ {y}:
• if w = v0 , then (z1 , v0 ) is valid (covering u0 v0 at v0 );
• if v0 = y, then (z1 , w) is valid (covering u0 y at y);
• if w ̸= v0 and v0 ̸= y, then (u0 , w) is valid (covering u0 v0 at u0 ).

9


In all three cases, Lemma 4.1 gives hw ∈ (Eb \ {f }) ∩ D3 and a witness zw ∈ {z1 , u0 } ⊆ Ce ,
contradicting Lemma 4.3 applied to (d, f, e, b, y).
Hence for every f ∈ Eb , the Ce –Cf edge is xw0 with w0 ∈ Cf \ {y}. Fix one f ∈ Eb , pick
z ∈ Ce \ {x} and w ∈ Cf \ {y, w0 }. Then (z, w) is valid, so Lemma 4.1 returns h ∈ Eb \ {f } with
an edge zu (u ∈ Ch ). Yet our claim applied to h ∈ Eb produces an edge xw0′ between Ce and Ch
with x ̸= z, contradicting Lemma 2.1(ii).
Proposition 4.6 (Quotient Completeness, D3 -Density, and Exact Moore Identities).
(i) For every a ∈ W , |Ea∗ | = |Ea ∩ D3 | ≥ 2.
(ii) If G is connected, then between every two distinct blocks Cd and Cq (d, q ∈ D) there is a unique
edge of G (G/D ∼
= KN ). Consequently, for every d ∈ D,
X

(deg(u) − 1) = N − 1,

u∈Cd

X

|Eu∗ | = |D3 \ {d}|,

u∈Cd

which yields k ≥ 7 and 2 deg(d) ≤ k for every d ∈ D4 .
(iii) If G is connected, then letting Qd =
X
d∈D

Qd =

X

2
u∈Cd (deg(u) − 1) for d ∈ D,

P

(deg(x) − 1)2 ≤ (N − 1)M,

x∈W

deg(d) Qd ≥ (N − 1)2

(∀d ∈ D),

N 2 (N − 1) ≤ M 2 .

and

Proof. (i) Given a ∈ Cd , pick any e ∈ Ea (ax ∈ E). Lemma 4.5 at (d, e, a, x) gives h1 ∈
(Ea \ {e}) ∩ D3 (at1 ∈ E). Applying Lemma 4.5 a second time at (d, h1 , a, t1 ) gives a second center
h2 ∈ (Ea \ {h1 }) ∩ D3 , so |Ea∗ | ≥ 2.
(ii) Define the block quotient graph G/D on vertex set D by declaring distinct d, q ∈ D adjacent
(written d ∼G/D q) if there is an edge between Cd and Cq . Because G is connected, G/D is connected.
If G/D is not complete, walking along a path in G produces three distinct centers d, e, q ∈ D with
d ∼G/D e, e ∼G/D q, and d ̸∼G/D q. Let ax (a ∈ Cd , x ∈ Ce ) and we uq (we ∈ Ce , uq ∈ Cq ) be
the respective edges. By Lemma 4.4 at center e, we = x (else d ∼G/D q). Now apply Lemma 4.5
to (d, e, a, x) to obtain p ∈ Ea \ {e} (a ∼ t ∈ Cp ) with an edge zs (z ∈ Ce \ {x}, s ∈ Cp ). Note
p ̸= q since d ∼G/D p. Applying Lemma 4.4 at center e to (x, z) gives an edge vq vp between Cq
and Cp ; applying Lemma 4.4 at center p to (t, vp ) forces vp = t (else d ∼G/D q). Then a–x–uq –t–a
(if uq = vq ) is a 4-cycle, and a–x–uq –q–vq –t–a (if uq ̸= vq ) is a 6-cycle, contradicting g(G) ≥ 7.
Uniqueness of each inter-block edge follows from Lemma 2.1(ii).
Hence for every d ∈ D, the sets {Eu : u ∈ Cd } partition D \ {d} and {Eu∗ : u ∈ Cd }
partition D3 \ {d}, giving the two displayed sums. Taking any h0 ∈ D3 (Proposition 4.2) gives
P
P
k − 1 = u∈Ch |Eu∗ | ≥ 2 · 3 = 6, so k ≥ 7; and for d ∈ D4 , k = u∈Cd |Eu∗ | ≥ 2 deg(d).
0
S
(iii) For u ∈ W , let N1 (u) = N (u) ∩ W (so |N1 (u)| = deg(u) − 1) and N2 (u) = x∈N1 (u) (N1 (x) \
{u}). Since g(G) ≥ 7, for each fixed d ∈ D the radius-2 balls B(u) = {u} ∪ N1 (u) ∪ N2 (u) ⊆ W
(u ∈ Cd ) are pairwise disjoint (any collision creates a cycle of length ≤ 6 through d), and
P
|B(u)| = 1 + x∈N1 (u) |N1 (x)| (no 3- or 4-cycle). Hence for every d ∈ D,
X
u∈Cd

1+


|N1 (x)|

X

≤ M.

x∈N1 (u)

Summing over all d ∈ D and using that {Cd : d ∈ D} partitions W , double counting along edges of
G[W ] yields
M+

X
x∈W

(deg(x) − 1)2 ≤ N M,

so

X
d∈D

Qd =

X

(deg(x) − 1)2 ≤ (N − 1)M.

x∈W

Applying Cauchy–Schwarz to each block Cd (with u∈Cd (deg(u) − 1) = N − 1) gives deg(d) Qd ≥
P
(N − 1)2 , and applying Cauchy–Schwarz to W (with x∈W (deg(x) − 1) = N (N − 1)) gives
P
N 2 (N − 1)2 ≤ M x∈W (deg(x) − 1)2 ≤ (N − 1)M 2 , hence N 2 (N − 1) ≤ M 2 .
P

10


4.3

Strengthened Empty-A∗a (z) Forcing and Impossibility of ∆(G) ≤ 4

Lemma 4.7 (Strengthened Empty-A∗a (z) Forcing). Let d, e ∈ D be distinct, a ∈ Cd , x ∈ Ce with
ax ∈ E(G), and z ∈ Ce \ {x}. If A∗a (z) = ∅, then |Bb∗ (z)| ≥ 2 for every b ∈ Cd \ {a}. Consequently,
|Ez∗ | ≥ 2(deg(d) − 1),

and in particular

deg(z) ≥ 2 deg(d) − 1 ≥ 5.

Proof. Fix b ∈ Cd \ {a}. Observe first that for any f ∈ (Eb ∩ D3 ) \ Bb∗ (z) (with by ∈ E, y ∈ Cf ),
since f ∈ D3 and f ∈
/ Bb∗ (z) = Bb (z) ∩ D3 , we have f ∈
/ Bb (z), so z has no edge to Cf . Let u1 v1
be the unique Ce –Cf edge (Lemma 4.4); since u1 =
̸ z, taking w ∈ Cf \ {y, v1 } if u1 = x, any
w ∈ Cf \ {y} if v1 = y, and w = v1 otherwise makes (z, w) valid for (d, e, f, a, b, x, y). Applying
Lemma 4.1 to (z, w) produces h ∈ (Ea \ {e}) ∪ (Eb \ {f }) with h ∈ D3 and z adjacent to Ch ; since
A∗a (z) = ∅, we must have h ∈ Bb∗ (z), with Ch = {t, u, v} pairwise distinct, bt ∈ E, and zu ∈ E.
Now suppose |Bb∗ (z)| ≤ 1. By Proposition 4.6(i), |Eb ∩ D3 | ≥ 2, so we may pick f ∈ (Eb ∩
D3 ) \ Bb∗ (z) and obtain f0 ∈ Bb∗ (z) with Cf0 = {t0 , u0 , v0 }, bt0 ∈ E, and zu0 ∈ E. Then (z, v0 ) is
valid for (d, e, f0 , a, b, x, t0 ) (the unique Ce –Cf0 edge zu0 is incident to z, and t0 , u0 , v0 are pairwise
distinct). Lemma 4.1 applied to (z, v0 ) produces h′ ∈ D3 \ {d, e, f0 } in A∗a (z) ∪ Bb∗ (z) = Bb∗ (z)—a
second distinct element of Bb∗ (z), contradiction.
Hence |Bb∗ (z)| ≥ 2 for every b ∈ Cd \ {a}. Because the sets Bb∗ (z) ⊆ Eb ∩ D3 are pairwise
P
disjoint across b ∈ Cd \ {a} and all lie in Ez∗ , we obtain |Ez∗ | ≥ b∈Cd \{a} |Bb∗ (z)| ≥ 2(deg(d) − 1),
and hence deg(z) = 1 + |Ez | ≥ 1 + |Ez∗ | ≥ 2 deg(d) − 1 ≥ 5.
Proposition 4.8 (Impossibility of ∆(G) ≤ 4). It is impossible that ∆(G) ≤ 4. In particular, for
every r ≥ 3, G cannot be r-regular.
Proof. Suppose ∆(G) ≤ 4. For every edge ax (a ∈ Cd , x ∈ Ce , d ̸= e), every z ∈ Ce \ {x} has
deg(z) ≤ 4 < 5, so by Lemma 4.7 each z hits some block hz ∈ A∗a (z) ⊆ Ea \ {e}. By Lemma 2.1(ii),
z 7→ hz is injective, whence
deg(e) − 1 = |Ce \ {x}| ≤ |Ea \ {e}| = deg(a) − 2.
With 3 ≤ deg(e) and deg(a) ≤ 4, this forces deg(e) = 3 and deg(a) = 4. Since every block vertex
has an outside edge, G is strictly (3, 4)-biregular: deg(h) = 3 for all h ∈ D and deg(u) = 4 for all
u ∈ W.
Fix any d ∈ D (using nonemptiness) and write Cd = {a, b, c}. Pick e1 ∈ Ea (ax1 ∈ E, x1 ∈ Ce1 )
and write Ce1 = {x1 , z1 , z2 }. Since |Ea \ {e1 }| = deg(a) − 2 = 2, the injection z 7→ hz maps z1 , z2
bijectively onto Ea \ {e1 } = {e2 , e3 }, say z1 ∼ u2 ∈ Ce2 and z2 ∼ u3 ∈ Ce3 ; in particular, e2 is the
unique block in Ea \ {e1 } hit by z1 . Letting at2 ∈ E (t2 ∈ Ce2 ), we have t2 ̸= u2 (else the 5-cycle
a–x1 –e1 –z1 –u2 –a), so write Ce2 = {t2 , u2 , v2 }.
For each s ∈ {b, c}, we have |Es | = 3, and we establish a symmetric lower bound on |Bs (v2 )|:
(i) If |Bs (z1 )| = 0, then |Bs (v2 )| = 3. Indeed, for each f ∈ Es , z1 has no edge to Cf , so choosing
a valid pair (z1 , w) and applying Lemma 4.1 forces the blocked center h into Ea \ {e1 } (as
Bs (z1 ) = ∅), hence h = e2 ; since at2 , z1 u2 ∈ E, the third vertex v2 of Ce2 must be adjacent to
w ∈ Cf .
(ii) If |Bs (z1 )| = 1, say Bs (z1 ) = {f1 } (s ∼ y1 ∈ Cf1 , z1 ∼ p1 ∈ Cf1 ), then |Bs (v2 )| ≥ 2. Write
Es \ {f1 } = {f2 , f3 }. For each i ∈ {2, 3}, z1 has no edge to Cfi ; taking a valid pair (z1 , wi ) in
Lemma 4.1 forces the blocked center hi into {e2 , f1 }.
• If p1 = y1 , then hi =
̸ f1 (since t′ , u′ ∈ Chi must be distinct, whereas sy1 and z1 y1 share y1 ),
so h2 = h3 = e2 , yielding f2 , f3 ∈ Bs (v2 ).
• If p1 =
̸ y1 , write Cf1 = {y1 , p1 , q1 }. Then (z1 , q1 ) is valid for (d, e1 , f1 , a, s, x1 , y1 ), and its
blocked center h =
̸ f1 must be e2 , forcing v2 ∼ q1 , so f1 ∈ Bs (v2 ). If h2 = e2 or h3 = e2 ,
we immediately get |Bs (v2 )| ≥ 2. Otherwise h2 = h3 = f1 , forcing q1 to hit both Cf2 and
Cf3 ; by Lemma 2.1(ii), p1 ∈ Cf1 \ {y1 } then has no neighbor in Es \ {f1 } = {f2 , f3 }, so
Lemma 4.7 gives deg(p1 ) ≥ 5, contradicting ∆(G) ≤ 4.
11


Finally, count neighbors of z1 and v2 (both have degree 4): z1 is adjacent to e1 , to u2 ∈ Ce2 ,
and to distinct vertices across Bb (z1 ) and Bc (z1 ), so |Bb (z1 )| + |Bc (z1 )| ≤ 2; similarly, v2 is
adjacent to e2 , to at least one block in Ea \ {e2 } (by Lemma 4.7, since deg(v2 ) = 4 < 5), and
to distinct vertices across Bb (v2 ) and Bc (v2 ), so |Bb (v2 )| + |Bc (v2 )| ≤ 2. If |Bb (z1 )| = 0, then (i)
gives |Bb (v2 )| = 3 > 2; symmetrically |Bc (z1 )| ̸= 0. Thus |Bb (z1 )| = |Bc (z1 )| = 1, and (ii) gives
|Bb (v2 )| + |Bc (v2 )| ≥ 4 > 2, a contradiction. The nonexistence of r-regular graphs (r ≥ 3) follows
immediately from Proposition 4.2 (for r ≥ 4) and this result (for r = 3).

4.4

Elimination of All Connected Instances: t = 0, t = 1, and t ≥ 2

Assume now that G is connected, so Proposition 4.6(ii)–(iii) applies, and set t = |D4 | = N − k. We
first record two short auxiliary lemmas.
Lemma 4.9 (High-Degree Center Forces k ≥ 11). If D4 ̸= ∅ (i.e., t ≥ 1), then k = |D3 | ≥ 11.
Proof. Suppose for contradiction that d ∈ D4 (deg(d) ≥ 4) and k ≤ 10. By Proposition 4.6(ii),
P
∗
∗
∗
a∈Cd |Ea | = k ≤ 10 < 12 ≤ 3 deg(d), so some a ∈ Cd satisfies |Ea | ≤ 2, hence |Ea | = 2
∗
∗
by Proposition 4.6(i). Choose e ∈ Ea (a ∼ x ∈ Ce , deg(e) = 3). Then |Ea \ {e}| = 1 while
|Ce \ {x}| = 2. By Lemma 2.1(ii), at most one vertex of Ce \ {x} hits the unique center in Ea∗ \ {e},
so some z0 ∈ Ce \ {x} satisfies A∗a (z0 ) = ∅. By Lemma 4.7, |Ez∗0 | ≥ 2(deg(d) − 1) ≥ 6. Since the
other two vertices of Ce each have |Eu∗ | ≥ 2 (Proposition 4.6(i)), Proposition 4.6(ii) at e ∈ D3 yields
k−1 =

X

|Eu∗ | ≥ 6 + 2 + 2 = 10,

u∈Ce

whence k ≥ 11, contradiction.
Lemma 4.10 (No 4-Regular Triangle-Free Graph on 9 Vertices). No triangle-free simple graph H
on 9 vertices is 4-regular.
Proof. Suppose H is 4-regular and triangle-free on 9 vertices. Fix v0 ∈ V (H), let I = NH (v0 )
(|I| = 4) and R = V (H) \ ({v0 } ∪ I) (|R| = 4). Since H is triangle-free, I is independent; each
P
P
u ∈ I is adjacent to v0 and to 3 vertices of R, giving r∈R |NH (r) ∩ I| = u∈I |NH (u) ∩ R| = 12.
P
As every r ∈ R satisfies |NH (r) ∩ I| + |NH (r) ∩ R| = 4, summing over R yields r∈R |NH (r) ∩ R| =
16 − 12 = 4. Pick an edge r1 r2 inside H[R]. We claim |NH (r1 ) ∩ R| + |NH (r2 ) ∩ R| ≤ 3: otherwise
P
r∈R\{r1 ,r2 } |NH (r)∩R| = 0, which forces NH (r1 )∩R ⊆ {r2 } and NH (r2 )∩R ⊆ {r1 }, contradicting
|NH (r1 ) ∩ R| + |NH (r2 ) ∩ R| ≥ 4. Hence
|NH (r1 ) ∩ I| + |NH (r2 ) ∩ I| = 8 − |NH (r1 ) ∩ R| + |NH (r2 ) ∩ R| ≥ 5 > 4 = |I|,


so r1 and r2 share a neighbor u ∈ I, forming a triangle r1 –r2 –u–r1 .
We now eliminate all three cases t = 0, t = 1, and t ≥ 2.
Proposition 4.11 (Case t = 0). It is impossible that D4 = ∅ (i.e., deg(d) = 3 for all d ∈ D).
Proof. Suppose D3 = D, so k = N and M = 3N . By Proposition 4.6(ii)–(iii), 7 ≤ N and
N 2 (N − 1) ≤ M 2 = 9N 2 , whence N ∈ {7, 8, 9, 10}.
• N ∈ {7, 8}: For every d ∈ D and v ∈ Cd , u∈Cd (deg(u) − 1) = N − 1 ≤ 7 with each term ≥ 2,
forcing deg(v) − 1 ≤ 7 − 4 = 3, i.e., deg(v) ≤ 4. Thus ∆(G) ≤ 4, contradicting Proposition 4.8.
P

• N = 10: Here M = 30 and (N − 1)M = 270. For every d ∈ D, Proposition 4.6(iii) gives
3Qd ≥ 92 = 81, so Qd ≥ 27. By Proposition 4.8, some vertex v0 has deg(v0 ) ≥ 5; necessarily
v0 ∈ Cd0 for some d0 ∈ D. Writing x0 = deg(v0 ) − 1 ≥ 4 and x1 , x2 for deg(u) − 1 on Cd0 \ {v0 },
we have x0 + x1 + x2 = 9, and
2 x20 + x21 + x22 = (x1 − x2 )2 + 3(x0 − 4)2 + 6(x0 − 4) + 57 ≥ 57,


so Qd0 ≥ 29 (as Qd0 is an integer). Hence
contradicting Proposition 4.6(iii).

P

d∈D Qd ≥ 9 · 27 + 29 = 272 > 270 = (N − 1)M ,

12


• N = 9: Every block Cd satisfies |Cd | = 3 and u∈Cd (deg(u) − 1) = 8 with each term ≥ 2. First
observe that for any inter-block edge ax (a ∈ Cd , x ∈ Ce , d ̸= e) with deg(a) = 3, we have
|Ea \ {e}| = 1 and |Ce \ {x}| = 2, so by Lemma 2.1(ii) some z ∈ Ce \ {x} satisfies Aa (z) = ∅ (and
hence A∗a (z) = ∅). Lemma 4.7 forces deg(z) ≥ 5; since (deg(x)−1)+(deg(z)−1)+(deg(z ′ )−1) =
8 with deg(z) − 1 ≥ 4 and deg(x) − 1, deg(z ′ ) − 1 ≥ 2, this forces deg(x) = 3, deg(z) = 5, and
deg(z ′ ) = 3.
P

Now fix any d ∈ D. Since 3 · 3 = 9 > 8, Cd contains a vertex a of degree 3. Pick an outside
neighbor x ∈ Ce of a; the observation applied to (a, x) yields deg(x) = 3, and applied in reverse
to (x, a) forces Cd to contain a unique vertex vd of degree 5 (with the other two vertices of Cd
having degree 3). Letting V5 = {vd : d ∈ D} (|V5 | = 9), no vertex of degree 3 in W can be
adjacent to any v ∈ V5 (else the observation forces deg(v) = 3). Thus every v ∈ V5 has all 4
of its neighbors in W lying inside V5 , so G[V5 ] is a 4-regular triangle-free graph on 9 vertices,
contradicting Lemma 4.10.
Proposition 4.12 (Case t = 1). It is impossible that |D4 | = 1.
Proof. Suppose D4 = {d0 }, so N = k + 1. By Lemma 4.9, k ≥ 11, and by Proposition 4.6(ii),
2 deg(d0 ) ≤ k. Thus 2M = 2(3k + deg(d0 )) ≤ 7k. On the other hand, Proposition 4.6(iii) gives
3Qd ≥ (N − 1)2 = k 2 for every d ∈ D3 , so
k3 =

X

k2 ≤ 3

d∈D3

X

Qd ≤ 3

d∈D3

X

Qd ≤ 3(N − 1)M = 3kM.

d∈D

Hence 2k 2 ≤ 6M ≤ 21k, giving 2k ≤ 21 and k ≤ 10, contradicting k ≥ 11.
Proposition 4.13 (Case t ≥ 2). It is impossible that t = |D4 | ≥ 2.
Proof. Suppose t = |D4 | ≥ 2, and set S = d∈D4 deg(d), so M = 3k + S. By Lemma 4.9, k ≥ 11.
By Proposition 4.6(ii), 2 deg(d) ≤ k for every d ∈ D4 , and summing over D4 gives 2S ≤ kt.
Step A (Pairwise degree inequality on D4 ). Let d, e ∈ D4 be distinct (r = deg(d) ≥ 4,
deg(e) ≥ 4), and let ax (a ∈ Cd , x ∈ Ce ) be the unique Cd –Ce edge. Partition Z = Ce \ {x} into
Z1 = {z ∈ Z : A∗a (z) ̸= ∅} and Z0 = Z \ Z1 . Since e ∈
/ D3 , A∗a (z) ⊆ Ea∗ ; by Lemma 2.1(ii), picking
one center in A∗a (z) injects Z1 into Ea∗ , so |Z1 | ≤ |Ea∗ | and hence |Z0 | + |Ea∗ | + 1 ≥ deg(e). By
Lemma 4.7, every z ∈ Z0 satisfies |Ez∗ | ≥ 2r − 2 = 2 + (2r − 4), while every z ∈ Ce \ Z0 satisfies
|Ez∗ | ≥ 2 (Proposition 4.6(i)). Summing over Ce via Proposition 4.6(ii) gives
P

k =

X

|Ez∗ | ≥ 2 deg(e) + (2r − 4)|Z0 |.

z∈Ce

Multiplying |Z0 | + |Ea∗ | + 1 ≥ deg(e) by 2r − 4 ≥ 4 and adding 2 deg(e) yields
(2r − 2) deg(e) ≤ k + (2r − 4) |Ea∗ | + 1 .

(1)


Step B (Block AM–GM and fraction-free 1/r cancellation). Fix d ∈ D4 with r = deg(d) ≥ 4,
and for each a ∈ Cd let Ea′ = Ea ∩ D4 . Since G/D ∼
= KN , the sets {Ea′ : a ∈ Cd } partition D4 \ {d}
P
′
′
∗
(so a∈Cd |Ea | = t − 1), and |Ea | + |Ea | = |Ea | = deg(a) − 1 for every a ∈ Cd . Summing (1) over
all e ∈ D4 \ {d} gives
(2r − 2)(S − r) ≤ (k + 2r − 4)(t − 1) + (2r − 4)

X

|Ea′ | |Ea∗ |.

a∈Cd

By AM–GM, 4|Ea′ | |Ea∗ | ≤ (|Ea′ | + |Ea∗ |)2 = (deg(a) − 1)2 , so 4 a∈Cd |Ea′ | |Ea∗ | ≤ Qd . Multiplying
P
the displayed inequality by 2 and substituting 4 |Ea′ | |Ea∗ | ≤ Qd gives
P

4(r − 1)(S − r) ≤ 2(k + 2r − 4)(t − 1) + (r − 2)Qd .

13


Using the algebraic identity 4(r − 1)(S − r) − 2(k + 2r − 4)(t − 1) = 4(r − 2)(S − r − t + 1) + (2k −
4r) − (2kt − 4S) together with 2k − 4r ≥ 0, we obtain
4(r − 2)(S − r − t + 1) ≤ (r − 2)Qd + (2kt − 4S).
Now multiply this inequality by r(N − 1)2 > 0, multiply the block Cauchy–Schwarz inequality
(N − 1)2 ≤ rQd (Proposition 4.6(iii)) by 2(r − 2)(2kt − 4S) ≥ 0, and add. Because r ≥ 4 implies
2(r − 2) ≥ r, the term r(2kt − 4S)(N − 1)2 is absorbed into 2(r − 2)(2kt − 4S)(N − 1)2 (dropping
the nonnegative remainder (r − 4)(2kt − 4S)(N − 1)2 ), yielding
r(r − 2) · 4(N − 1)2 (S − r − t + 1) ≤ r(r − 2) · (N − 1)2 + 4kt − 8S Qd .


Cancelling r(r − 2) ≥ 8 > 0 gives, for every d ∈ D4 ,
4(N − 1)2 (S − deg(d) − t + 1) ≤ (N − 1)2 + 4kt − 8S Qd .

(2)


Step C (Global sum and Master Polynomial contradiction). Summing (2) over all d ∈ D4 (using
d∈D4 deg(d) = S) yields

P

4(N − 1)2 (t − 1)(S − t) ≤ (N − 1)2 + 4kt − 8S

 X

(3)

Qd .

d∈D4

Meanwhile, Proposition 4.6(iii) gives 3 d∈D3 Qd ≥ k(N − 1)2 and d∈D3 Qd +
(N − 1)(3k + S). Writing Q = 3S − k(k + t − 10) (with N = k + t), we obtain
P

3

X

P

P

d∈D4 Qd

≤

Qd ≤ 3(N − 1)(3k + S) − k(N − 1)2 = (N − 1)Q.

d∈D4

In particular, Q ≥ 0. Since (N − 1)2 + 4kt − 8S ≥ (N − 1)2 > 0 (as 2S ≤ kt), multiplying (3) by 3,
P
substituting 3 d∈D4 Qd ≤ (N − 1)Q, and cancelling N − 1 > 0 yields
12(N − 1)(t − 1)(S − t) ≤ (N − 1)2 + 4kt − 8S Q.


Multiplying by 3 and substituting 3S = Q + k(k + t − 10) and N = k + t produces the exact
polynomial identity


0 ≤ 3 (N − 1)2 + 4kt − 8S Q − 12(N − 1)(t − 1)(S − t)


= −8Q2 + c(k, t) Q − 12(k + t − 1)(t − 1) k(k + t − 10) − 3t ,

(4)


where c(k, t) = −5k 2 −2kt−9t2 +86k +18t−9. Note that k(k +t−10)−3t = k(k −10)+(k −3)t > 0
since k ≥ 11 and t ≥ 2, so the constant term in (4) is strictly negative.
• If t ≥ 6, then rewriting c(k, t) around (k, t) = (11, 6) gives


c(k, t) = − 5(k − 11)2 + 2(k − 11)(t − 6) + 9(t − 6)2 + 36(k − 11) + 112(t − 6) + 16


< 0,

so every term on the right-hand side of (4) is ≤ 0 and the last is < 0, a contradiction.
• If 2 ≤ t ≤ 5, then 0 ≤ 2Q = 6S − 2k(k + t − 10) ≤ 3kt − 2k(k + t − 10) = k(t − 2k + 20) forces
2k ≤ t + 20 ≤ 25, hence k ∈ {11, 12} and t ≥ 2k − 20. Writing Qmax = ⌊k(t − 2k + 20)/2⌋ and
C(k, t) = 12(k + t − 1)(t − 1)(k(k + t − 10) − 3t), only six integer pairs (k, t) remain:
(k, t)

c(k, t)

Qmax

C(k, t)

Upper bound c(k, t)Qmax − C(k, t)

(11, 2)
(11, 3)
(11, 4)
(11, 5)
(12, 4)
(12, 5)

288
239
172
87
135
48

0
5
11
16
0
6

3,888
10,920
21,672
36,720
32,400
52,992

−3,888 < 0
−9,725 < 0
−19,780 < 0
−35,328 < 0
−32,400 < 0
−52,704 < 0

In all six cases, the right-hand side of (4) is strictly negative, a contradiction.
14


4.5

Dropping Connectivity: Proof of Theorem 1.3

Proof of Theorem 1.3. Suppose for contradiction that G is a finite nonempty well-ve-covered graph
with δ(G) ≥ 3 and g(G) ≥ 7 admitting an efficient dominating set D. Pick any vertex v0 ∈ V (G),
let C = {v ∈ V (G) : v is reachable from v0 in G} be the vertex set of its connected component,
and set H = G[C], DC = D ∩ C, and Dout = D \ C.
(1) H is finite, nonempty (v0 ∈ C), and connected.
(2) Every cycle in H is a cycle of the same length in G, so g(H) ≥ g(G) ≥ 7.
(3) Because no edge of G crosses between C and V (G) \ C, degH (u) = degG (u) ≥ 3 for every
u ∈ C, and DC is an efficient dominating set of H.
(4) H is well-ve-covered: for any minimal independent ve-dominating set S of H, the disjoint
union S ∪ Dout is an independent ve-dominating set of G (no cross-edges exist, S ve-dominates
H, and Dout dominates V (G) \ C). Moreover, every u ∈ S retains its private neighbor in C,
while every d ∈ Dout has a neighbor p ∈ V (G) \ C (as degG (d) ≥ 3) whose unique neighbor
in Dout is d and which has no edge to C, so p ∈ privG (S ∪ Dout , d). By the private-neighbor
criterion, S ∪ Dout is a minimal independent ve-dominating set of G. Hence any two minimal
independent ve-dominating sets S1 , S2 of H satisfy |S1 | + |Dout | = |S2 | + |Dout |, so |S1 | = |S2 |.
Applying Propositions 4.11–4.13 to the connected graph H and its efficient dominating set DC
yields a contradiction in every case t ∈ {0, 1, ≥ 2}.

5

Canonical Examples and Benchmark Verification

To ground Theorems 1.1 and 1.3 in concrete classical graphs, our companion repository provides
a zero-dependency Python 3 verification script (verify_examples.py, run under python3 -O) at
https://github.com/king-tero/well-ve-covered-girth, analyzing six canonical benchmarks
(Table 2): the cycles C9 and C8 , the Petersen graph [16], the Heawood graph [11], the McGee
graph [14] (the unique (3, 7)-cage [19]), and the Coxeter graph [18, 2].
Table 2: Canonical benchmark graphs verified by verify_examples.py.
Graph

n

r

g

Eff. dom. sets

Min. indep.
ve-dom. sizes

Remarks

C9
C8
Petersen
Heawood
McGee
((3, 7)-cage)
Coxeter

9
8
10
14
24

2
2
3
3
3

9
8
5
6
7

3
0
0
0
0

{3}
{2, 3}
{3}
{3, 4}
⊇ {5, 6, 7}

Well-ve-dominated (Thm. 1.1)
Not well-ve-covered
Well-ve-dominated
Not well-ve-covered
Not well-ve-covered; no eff. dom. set

28

3

7

8 (|D| = 7)

⊇ {7, 8, 9}

Every G/D ∼
= K7 ; fails well-ve-cov.

Two cubic girth-7 benchmarks clarify the landscape around Theorem 1.3 and Corollary 1.4:
• The McGee graph (n = 24, unique (3, 7)-cage [14, 19]) is neither well-ve-covered nor efficiently
dominable (verified exhaustively by exact-cover backtracking); it illustrates that girth-7 graphs
with δ ≥ 3 need not admit efficient dominating sets, underscoring why the remaining open half
of Conjecture 5.6 (Corollary 1.4(ii)) lives strictly outside the efficiently dominable regime.
• The Coxeter graph (n = 28, 3-regular, g = 7, constructed via its standard Z7 -cyclic presentation [18, 2]) has exactly 8 efficient dominating sets, all of cardinality N = 7. For every one of these
sets D, the block quotient G/D is complete (K7 ) and satisfies N 2 (N − 1) = 294 ≤ 441 = M 2 .
15


Thus the intermediate block-geometry constraints of Propositions 4.2 and 4.6 are jointly realizable at girth 7 with δ = 3—yet, in agreement with Theorem 1.3, the Coxeter graph is not
well-ve-covered, admitting minimal independent ve-dominating sets of sizes 7, 8, and 9.

6

Formal Verification in Lean 4 and Disclosure

Every theorem, proposition, and lemma in Sections 2–4 has been formalized from scratch in
Lean 4.34.1 + Mathlib with autoImplicit = false, warningAsError = true, no sorry, and
no native_decide (https://github.com/king-tero/well-ve-covered-girth). Compile-time
#guard_msgs axiom checks in AxiomAudit.lean confirm that all 22 exported theorems and 2
core definition-bridge lemmas (24 guarded declarations total) depend solely on Lean’s standard
axioms [propext, Classical.choice, Quot.sound]. Table 3 lists the correspondence between
manuscript results and verified Lean declarations.
Table 3: Correspondence between manuscript results and Lean 4.34.1 declarations. All 22 exported
theorems and 2 core definition bridges are guarded in AxiomAudit.lean; key intermediate lemmas
are also listed.
Manuscript result

Lean module

Verified declaration(s)

Well-ve-dom. ⇒ well-ve-cov.; def.
bridge
Block uniqueness at g ≥ 7
(Lem. 2.1(ii))
Efficient dom. at g ≥ 8 ([6,
Cor. 3.6])
Degree-2 center at g ≥ 8 ([6,
Lem. 3.8])
Lemma 3.2 (Claim A, g ≥ 8)
Theorem 1.1
(g ≥ 8 ⇐⇒ G ∼
= C9 )
Corollary 1.2(i) (Conj. 5.5: g ̸= 8;
g ≤ 9)
Corollary 1.2(ii)
(δ ≥ 3 =⇒ g ≤ 7)
C9 well-ve-dom. / well-ve-cov.

Defs.lean
EfficientDom.lean

isWellVEDominated_imp_isWellVECovered,
isMinIndepVEDom_iff_indep_and_minVEDom
efficientDom_block_at_most_one_edge

EfficientDom.lean

exists_efficient_dom

EfficientDom.lean

exists_deg_two_center

GirthEight.lean
GirthEight.lean

nine_cycle_two_deg_two_iso_cycleGraph9
wellVECovered_girth_ge_eight_iso_cycleGraph9,
wellVECovered_girth_ge_eight_iff_iso_cycleGraph9
no_wellVECovered_girth_8,
no_wellVECovered_girth_ge_10
no_wellVECovered_delta3_girth_ge_8

Corollary 1.2(iii) (proper
=⇒ g ≤ 7)
Proposition 4.2 (D3 ̸= ∅; no
δ ≥ 4)
∼ K|D| ,
Proposition 4.6 (G/D =
D3 -dens., Moore)

GirthEight.lean

Lemma 4.7 (empty A∗a (z) forcing)
Proposition 4.8 (no ∆ ≤ 4; no
r-reg.)
Lemmas 4.9–4.10 (k ≥ 11; no
4-reg. 9-graph)
Propositions 4.11–4.13
(t = 0, 1, ≥ 2)
Theorem 1.3 (connected &
unconditional)

GirthEight.lean
GirthEight.lean

cycleGraph9_isWellVEDominated,
cycleGraph9_isWellVECovered
proper_wellVECovered_girth_le_7

GirthEight.lean

exists_deg_three_center_g7,
no_delta_ge_4_girth_7_efficient_dom
quotient_complete_g7, quotient_unique_edge_g7,
deg_three_density_g7, moore_block_identities_g7,
D3_card_bounds_g7, moore_cauchy_schwarz_g7
empty_Aa_star_lower_bound
no_max_deg_le_4_girth_7_efficient_dom,
no_regular_girth_7_efficient_dom
deg4_center_forces_k_ge_11,
no_triangle_free_4_regular_9
case_t_eq_zero_g7, case_t_eq_one_g7, case_t_ge_two_g7

GirthSeven.lean
GirthSeven.lean

GirthSeven.lean
GirthSeven.lean
GirthSeven.lean
GirthSeven.lean

no_connected_girth_7_efficient_dom,
no_girth_7_efficient_dom

GirthSeven.lean

AI-Assistance Disclosure
This research was developed with the assistance of Antigravity / Gemini, which aided in proof
exploration, Lean 4 formalization, benchmark scripting, and manuscript drafting. All mathematical
16


claims are independently machine-checked by Lean 4.34.1 (using only standard axioms) and
corroborated on canonical benchmark graphs by the standalone verification script. The author
accepts full responsibility for the accuracy of the manuscript.

References
[1] D. W. Bange, A. E. Barkauskas, and P. J. Slater, Efficient dominating sets in graphs, in
Applications of Discrete Mathematics (R. D. Ringeisen and F. S. Roberts, eds.), SIAM,
Philadelphia, 1988, pp. 189–199.
[2] N. Biggs, Three remarkable graphs, Canadian Journal of Mathematics 25 (1973), no. 2, 397–411.
[3] R. Boutrig, M. Chellali, T. W. Haynes, and S. T. Hedetniemi, Vertex-edge domination in
graphs, Aequationes Mathematicae 90 (2016), no. 2, 355–366.
[4] R. Boutrig, M. Chellali, and N. Meddah, Well ve-covered graphs, Communications in Combinatorics and Optimization 10 (2025), no. 1, 69–78.
[5] Y. Büyükçolak, Well-VE-dominated graphs, arXiv:2512.12231 [math.CO], 2025.
[6] Y. Büyükçolak and K. Kuenzel, Girth bounds for well-ve-covered graphs, arXiv:2612.08962v1
[math.CO], December 2026.
[7] Y. Caro and A. Hansberg, Partial domination — the isolation number of a graph, Filomat 31
(2017), no. 12, 3925–3944.
[8] A. Finbow, B. Hartnell, and R. J. Nowakowski, A characterization of well covered graphs of
girth 5 or greater, Journal of Combinatorial Theory, Series B 57 (1993), no. 1, 44–68.
[9] A. Frendrup, B. Hartnell, and P. D. Vestergaard, A note on equimatchable graphs, Australasian
Journal of Combinatorics 46 (2010), 185–190.
[10] B. L. Hartnell and D. F. Rall, On graphs having uniform size star factors, Australasian Journal
of Combinatorics 34 (2006), 305–311.
[11] P. J. Heawood, Map-colour theorem, Quarterly Journal of Pure and Applied Mathematics 24
(1890), 332–338.
[12] J. R. Lewis, Vertex-Edge and Edge-Vertex Parameters in Graphs, Ph.D. thesis, Clemson
University, 2007.
[13] J. R. Lewis, S. T. Hedetniemi, T. W. Haynes, and G. H. Fricke, Vertex-edge domination,
Utilitas Mathematica 81 (2010), 193–213.
[14] W. F. McGee, A minimal cubic graph of girth seven, Canadian Mathematical Bulletin 3 (1960),
no. 2, 149–152.
[15] K. W. Peters, Theoretical and Algorithmic Results on Domination and Connectivity, Ph.D.
thesis, Clemson University, 1986.
[16] J. Petersen, Sur le théorème de Tait, L’Intermédiaire des Mathématiciens 5 (1898), 225–227.
[17] M. D. Plummer, Some covering concepts in graphs, Journal of Combinatorial Theory 8 (1970),
no. 1, 91–98.
[18] W. T. Tutte, A non-Hamiltonian graph, Canadian Mathematical Bulletin 3 (1960), no. 1, 1–5.
[19] W. T. Tutte, Connectivity in Graphs, Mathematical Expositions, No. 15, University of Toronto
Press, Toronto, 1966.
17
