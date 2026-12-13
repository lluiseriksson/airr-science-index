# Treewidth-Packing Bounds, the Hereditary-Separator 1/(2-theta) Law, Universal O(n^{2/3}) Planar Scramble Bounds, and Exact Theta(n^{d/(d+1)}) Rigidity for Apex and Minor-Free Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7VSD5G2CSW93E8R4/](https://airr.science/papers/ARR-2026-7VSD5G2CSW93E8R4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7VSD5G2CSW93E8R4/ARR-2026-7VSD5G2CSW93E8R4-v1.pdf](https://airr.science/papers/ARR-2026-7VSD5G2CSW93E8R4/ARR-2026-7VSD5G2CSW93E8R4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7VSD5G2CSW93E8R4` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** Mathematics, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.82/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267vsd5g2csw93e8r4.v1](https://n2t.net/ark:/77985/a1arr20267vsd5g2csw93e8r4.v1)

## How to Cite

> Lluis Eriksson (2026). Treewidth-Packing Bounds, the Hereditary-Separator 1/(2-theta) Law, Universal O(n^{2/3}) Planar Scramble Bounds, and Exact Theta(n^{d/(d+1)}) Rigidity for Apex and Minor-Free Graphs. AIRR.SCIENCE, ARR-2026-7VSD5G2CSW93E8R4 (v1). https://airr.science/papers/ARR-2026-7VSD5G2CSW93E8R4/

```bibtex
@article{arr_2026_7vsd5g2csw93e8r4,
  author  = {Lluis Eriksson},
  title   = {{Treewidth-Packing Bounds, the Hereditary-Separator 1/(2-theta) Law, Universal O(n^{2/3}) Planar Scramble Bounds, and Exact Theta(n^{d/(d+1)}) Rigidity for Apex and Minor-Free Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7VSD5G2CSW93E8R4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7VSD5G2CSW93E8R4/},
}
```

## Abstract

The scramble number sn(G) of a finite graph G, introduced by Harp, Jackson, Jensen, and Speeter (2020), interpolates between treewidth and divisorial gonality via tw(G) ≤ sn(G) ≤ dgon(G). Whereas Connor et al.\ (2023) established sn(G) = O(√(Δ n)) for n-vertex planar graphs of maximum degree Δ, and Rivera Laboy (2026) established sn(G) = O(√n) for outerplanar and near-outerplanar graphs, no unconditional sublinear upper bound was known for arbitrary simple planar graphs without degree restrictions. We establish four main structural theorems. First, for every finite graph G with m = |E(G)| edges and treewidth w = tw(G), a greedy tree-decomposition hitting--packing inequality h(E) ≤ (w+1)ν(E) and a disjoint-egg edge-budget inequality ν(E) e(E) ≤ 2m (ν(E) ≥ 2) yield \[ \sn(G) \le \max\!\Big(w+1,\; \big\lfloor\sqrt{2m(w+1)}\big\rfloor\Big). \] This implies sn(G) ≤ √(2w(w+1)n) for simple tw(G) ≤ w graphs (in particular sn(G) ≤ √(12n-18) for all outerplanar and series--parallel graphs) and is sharp in both n and w for 2 ≤ w ≤ n^(1/3). Second, for every hereditary class with |E(G)| ≤ γ |V(G)| and α-balanced (c₀,θ)-separators (α ∈ [½,1), θ ∈ (0,1)), an α → ½ balancing reduction and an ancestor-separator hitting--packing bound yield sn(G) = O_(θ,α,c₀,γ)(n^(1/(2-θ))). At θ = ½, this gives the first unconditional sublinear bound for all simple planar graphs of arbitrary degree, sn(G) < 36.45 n^(2/3) < 37 n^(2/3) (n ≥ 1), plus O_g(n^(2/3)) for genus-g and O_h(n^(2/3)) for K_h-minor-free graphs. Third, our explicit 1-apex planar family A_r = (bigsqcup_(i=1)^r (P_2r square P_(r+1))) + u* on n = 2r³ + 2r² + 1 vertices (|E| < 3n, tw ≤ r + 2) satisfies sn(A_r) ≥ r² + r > 2^(-2/3)(n-1)^(2/3) for all r ≥ 1, determining the exact order Θ(n^(2/3)) for 1-apex planar, linklessly embeddable, and K_h-minor-free (h ≥ 6) graphs, establishing sn = Ω(tw²), and proving a separator barrier for the planar O(√n) problem. Fourth, via elementary canonical-path isoperimetry on [s]^d, we prove that the exponent d/(d+1) is sharp in every dimension d ≥ 2. Core steps are formalized in standalone Lean~4.36.0 (14 theorems, zero imports, zero sorry) and audited by a zero-float Python suite.

## Full Text

Treewidth–Packing Bounds, the Hereditary-Separator
1/(2 −θ) Law,
Universal O(n2/3) Planar Scramble Bounds, and Exact
Θ
nd/(d+1)
Rigidity for Apex and Minor-Free Graphs
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 5, 2026
Abstract
The scramble number sn(G) of a finite graph G, introduced by Harp, Jackson, Jensen,
and Speeter (2020), interpolates between treewidth and divisorial gonality via tw(G) ≤sn(G) ≤
dgon(G). Whereas Connor et al. (2023) established sn(G) = O(
√
∆n) for n-vertex planar graphs
of maximum degree ∆, and Rivera Laboy (2026) established sn(G) = O(√n) for outerplanar
and near-outerplanar graphs, no unconditional sublinear upper bound was known for arbitrary
simple planar graphs without degree restrictions.
We establish four main structural theorems. First, for every finite graph G with m = |E(G)|
edges and treewidth w = tw(G), a greedy tree-decomposition hitting–packing inequality h(E) ≤
(w + 1)ν(E) and a disjoint-egg edge-budget inequality ν(E)e(E) ≤2m (ν(E) ≥2) yield
sn(G) ≤max

w + 1,
p
2m(w + 1)

.
This implies sn(G) ≤
p
2w(w + 1)n for simple tw(G) ≤w graphs (in particular sn(G) ≤
√12n −18 for all outerplanar and series–parallel graphs) and is sharp in both n and w for
2 ≤w ≤n1/3.
Second, for every hereditary class with |E(G)| ≤γ|V (G)| and α-balanced
(c0, θ)-separators (α ∈[ 1
2, 1), θ ∈(0, 1)), an α →
1
2 balancing reduction and an ancestor-
separator hitting–packing bound yield sn(G) = Oθ,α,c0,γ
n1/(2−θ)
. At θ = 1
2, this gives the
first unconditional sublinear bound for all simple planar graphs of arbitrary degree, sn(G) <
36.45 n2/3 < 37 n2/3 (n ≥1), plus Og(n2/3) for genus-g and Oh(n2/3) for Kh-minor-free graphs.
Third, our explicit 1-apex planar family Ar =
 Fr
i=1(P2r□Pr+1)

+ u∗on n = 2r3 + 2r2 + 1
vertices (|E| < 3n, tw ≤r + 2) satisfies sn(Ar) ≥r2 + r > 2−2/3(n −1)2/3 for all r ≥1,
determining the exact order Θ(n2/3) for 1-apex planar, linklessly embeddable, and Kh-minor-
free (h ≥6) graphs, establishing sn = Ω(tw2), and proving a separator barrier for the planar
O(√n) problem. Fourth, via elementary canonical-path isoperimetry on [s]d, we prove that
the exponent
d
d+1 is sharp in every dimension d ≥2. Core steps are formalized in standalone
Lean 4.36.0 (14 theorems, zero imports, zero sorry) and audited by a zero-float Python suite.
1
Introduction
In tropical geometry and chip-firing theory on finite graphs, the divisorial gonality dgon(G) of a
connected graph G is the minimum degree of a positive-rank divisor in the Baker–Norine Riemann–
1
AIRR.SCIENCE · ARR-2026-7VSD5G2CSW93E8R4 v1 [math.CO] 2026-12-05


Roch framework [2].
Establishing sharp lower bounds on dgon(G) is notoriously diﬀicult: van
Dobben de Bruyn and Gijswijt [13] proved that treewidth always lower-bounds divisorial gonality,
tw(G) ≤dgon(G), via Seymour and Thomas’s bramble minimax theorem [11]. To tighten this lower
bound, Harp, Jackson, Jensen, and Speeter [6] introduced the scramble number sn(G), relaxing the
pairwise-touching requirement of brambles to arbitrary collections of connected subgraphs (eggs)
penalized by both hitting number and egg-cut size, and proved
tw(G) ≤sn(G) ≤dgon(G).
(1)
Subsequent work by Cenek et al. [3] introduced screewidth scw(G) via tree-cut decompositions to
upper-bound sn(G), and Connor, DiSilvio, Kononova, Morrison, and Singal [4] studied computa-
tional complexity, carton numbers, and vertex-congestion bounds on scw(G) and sn(G).
A central open problem highlighted in [4, 9] asks whether every n-vertex simple planar graph
satisfies sn(G) = O(√n), mirroring the classical Lipton–Tarjan bound tw(G) = O(√n) [7]. Using
vertex congestion, Connor et al. [4] proved sn(G) = O(
√
∆n) for planar graphs of maximum degree
∆, which degenerates to the trivial Θ(n) bound when ∆= Θ(n) (e.g., fans, wheels, and apices).
Very recently, Rivera Laboy [9] calculated exact scramble numbers for fan and wheel graphs and
proved sn(G) = O(√n) for simple outerplanar and near-outerplanar graphs. However, for arbitrary
simple planar graphs without degree restrictions—as well as for bounded-genus, 1-apex planar, and
Kh-minor-free graphs—no sublinear upper bound o(n) on sn(G) had been established.
1.1
Main Results
We resolve the asymptotic theory of scramble numbers across bounded-treewidth, hereditary-
separator, planar, 1-apex, minor-free, and higher-dimensional grid classes.
1. Treewidth–Packing Bound and (n, w) Tightness (Theorem 3.3, Proposition 5.4). For
every finite graph G = (V, E) with m = |E(G)| edges and treewidth w = tw(G),
sn(G) ≤max

w + 1,
p
2m(w + 1)

.
In particular, every simple n-vertex graph with tw(G) ≤w satisfies sn(G) ≤
p
2w(w + 1)n;
for all simple outerplanar and series–parallel graphs (w ≤2, m ≤2n −3), this yields sn(G) ≤
√12n −18 in six lines. Conversely, for every 2 ≤w ≤n1/3, the 1-apex rectangular-grid graph
A(p, w, p) has |E| < 3n, tw ≤w + 1, and sn(A(p, w, p)) ≥1
2
p
w(n −1), proving sharpness up to
an absolute factor in both n and w.
2. The Hereditary-Separator
1
2−θ Law and Unconditional Planar O(n2/3) Bound (The-
orem 4.4 & Corollary 4.5). If a graph G on n vertices has |E(G)| ≤γn and hereditary
α-balanced (c0, θ)-separators (α ∈[ 1
2, 1), c0 ≥1, θ ∈(0, 1)), then
sn(G) ≤max

c
1 −2−θ nθ,

C(θ, c) (2γ)1−θ
1
2−θ n
1
2−θ

,
where c = c0/(1 −αθ) and C(θ, c) = c

21−θ
21−θ−1 +
1
2θ−1

. For θ = 1
2, combining Lipton–Tarjan [7]
(c0 = 2
√
2, α = 2
3) with |E(G)| ≤3n −6 gives the first unconditional sublinear bound for all
simple planar graphs (arbitrary maximum degree):
sn(G) < 36.45 n2/3 < 37 n2/3
for every n ≥1.
The same theorem gives sn(G) = Og(n2/3) for genus-g graphs and sn(G) = Oh(n2/3) for Kh-
minor-free graphs.
2


3. Exact Θ(n2/3) Classification for 1-Apex and Kh-Minor-Free Graphs (h ≥6) and
the Planar Barrier (Theorem 5.3).
For every r ≥1, the 1-apex planar graph Ar =
 Fr
i=1(P2r□Pr+1)

+ u∗has n = 2r3 + 2r2 + 1 vertices, |E(Ar)| = 6r3 + 3r2 −r < 3n,
tw(Ar) ≤r + 2, and
sn(Ar) ≥r2 + r > 2−2/3(n −1)2/3,
with exact algebraic surplus 4(r2 + r)3 −(n −1)2 = 4r3(r + 1)2 > 0. Consequently, the extremal
scramble number of 1-apex planar graphs, linklessly embeddable graphs, and Kh-minor-free
graphs (h ≥6) is exactly Θ(n2/3). Moreover, sn(Ar) ≥(tw(Ar) −2)2 (and hence dgon(Ar) ≥
sn(Ar) = Ω(n2/3)), and Ar establishes a sharp structural barrier: any proof of the planar O(√n)
conjecture must use planarity strictly beyond hereditary O(√n) separators and O(n) edge count
(such as the outerplanarity of vertex neighborhoods).
4. Exact Θ
nd/(d+1)
Sharpness Across All Dimensions d ≥2 (Theorem 6.2). We prove an
elementary canonical-path vertex-isoperimetric bound on [s]d (Lemma 6.1: if every component
of [s]d \ H has size < 1
2sd, then |H| ≥sd−1/(8d)) and show that A(d)(4ds, s) =
 F4ds
i=1[s]d
+ u∗
achieves sn = Ωd
nd/(d+1)
, matching Theorem 4.4 at θ = 1 −1/d in every dimension d ≥2.
2
Preliminaries
Throughout, G = (V, E) denotes a finite simple undirected graph (Theorems 3.3 and 4.4 also hold
verbatim for multigraphs with m = |E(G)| counting multiplicities). For S ⊆V , G[S] denotes
the subgraph induced by S, and ∂G(S) = EG(S, V \ S) denotes the set of edges with exactly one
endpoint in S.
Definition 2.1 (Scramble, order, and scramble number [6]). A scramble E on G is a nonempty
collection of nonempty vertex subsets E ⊆V (G) (called eggs) such that G[E] is connected for every
E ∈E.
• The hitting number h(E) is the minimum size of a vertex set H ⊆V (G) intersecting every E ∈E.
• An egg-cut of E is an edge subset F ⊆E(G) such that G \ F has at least two distinct connected
components that each contain an egg of E (equivalently, a bipartition (X, V \ X) with E1 ⊆X
and E2 ⊆V \ X for some E1, E2 ∈E, of cut size |EG(X, V \ X)|). The egg-cut number e(E) is
the minimum size of an egg-cut of E, with e(E) = +∞if no egg-cut exists.
• The packing number ν(E) is the maximum number of pairwise vertex-disjoint eggs in E.
• The order of E is ∥E∥= min(h(E), e(E)), and the scramble number of G is sn(G) = maxE ∥E∥.
Observe that an egg-cut exists if and only if ν(E) ≥2: if every two eggs intersect (ν(E) = 1),
no bipartition can place one egg on each side, so e(E) = +∞; conversely, if E1, E2 ∈E are disjoint,
then deleting ∂G(E1) leaves G[E1] as a connected component containing E1 and E2 inside a distinct
component of G[V \ E1], so ∂G(E1) is a valid egg-cut of E.
A tree decomposition of G is a pair (T, {Bt}t∈V (T)) where T is a tree and each bag Bt ⊆V (G)
satisfies: (i) S
t Bt = V (G); (ii) for every uv ∈E(G), there exists t ∈V (T) with {u, v} ⊆Bt; and
(iii) for every v ∈V (G), the set Tv = {t ∈V (T) : v ∈Bt} induces a connected subtree of T. Its
width is maxt |Bt| −1, and the treewidth tw(G) is the minimum width over all tree decompositions
of G.
3


3
Universal Treewidth–Packing and Edge-Budget Bounds
Lemma 3.1 (Treewidth–Packing Hitting Bound). Let (T, {Bt}t∈V (T)) be a tree decomposition of
G rooted at an arbitrary node r ∈V (T), and let E be any scramble on G. Then there exist q ≤ν(E)
pairwise vertex-disjoint eggs E1, . . . , Eq ∈E and corresponding tree nodes t1, . . . , tq ∈V (T) such
that H = Sq
i=1 Bti hits every egg in E. In particular,
h(E) ≤(tw(G) + 1) ν(E).
Proof. For every egg E ∈E, let TE = {t ∈V (T) : Bt ∩E̸ = ∅} = S
v∈E Tv. Each Tv is a nonempty
connected subtree of T, and for every edge uv of G[E], axiom (ii) yields a node t ∈Tu ∩Tv. Since
G[E] is connected, TE is a nonempty connected subtree of T, and therefore possesses a unique node
t∗(E) ∈TE of minimum distance depthT (t∗(E)) from the root r.
We construct (E1, t1), . . . , (Eq, tq) greedily. Initialize Erem = E and i = 1. While Erem̸ = ∅, select
Ei ∈Erem maximizing depthT (t∗(Ei)), set ti = t∗(Ei), remove from Erem all eggs intersecting Bti
(which removes Ei since ti ∈TEi), and increment i.
Because every egg in E is removed at some step i ∈{1, . . . , q}, the set H = Sq
i=1 Bti hits every
egg in E. We claim that E1, . . . , Eq are pairwise vertex-disjoint. Suppose for contradiction that
v ∈Ei ∩Ej for some 1 ≤i < j ≤q. Since Ej survived step i, we have Ej ∩Bti = ∅, so ti /∈TEj.
Pick any node u ∈Tv; then u ∈TEi ∩TEj, so both ti = t∗(Ei) and t∗(Ej) are ancestors of u in the
rooted tree T. Hence ti and t∗(Ej) are ancestor–descendant comparable. Since Ej was still in Erem
at step i, the greedy choice gives depthT (t∗(Ej)) ≤depthT (ti), so t∗(Ej) is an ancestor of ti. Thus
ti lies on the unique path in T between t∗(Ej) ∈TEj and u ∈TEj. By connectedness of TEj, we
conclude ti ∈TEj, a contradiction.
Thus q ≤ν(E). Choosing (T, {Bt}) of width w = tw(G) gives |Bti| ≤w + 1, whence h(E) ≤
|H| ≤(w + 1)q ≤(w + 1)ν(E).
Lemma 3.2 (Disjoint-Egg Edge-Budget Inequality). Let G = (V, E) be a finite graph with m =
|E(G)| edges, and let E be a scramble on G with ν(E) ≥2. Then
ν(E) e(E) ≤2m.
Proof. Let E1, . . . , Eν ∈E be pairwise vertex-disjoint eggs (ν = ν(E) ≥2). For each i ∈{1, . . . , ν},
pick any j̸ = i; then Ei and Ej are disjoint, so ∂G(Ei) is an egg-cut of E separating Ei from Ej,
giving e(E) ≤|∂G(Ei)|. Since E1, . . . , Eν are pairwise vertex-disjoint, each endpoint of any edge
e = uv ∈E(G) belongs to at most one egg Ei; consequently e belongs to at most two boundary
sets ∂G(Ei). Summing over i = 1, . . . , ν yields
ν e(E) ≤
ν
X
i=1
|∂G(Ei)| ≤2m.
Theorem 3.3 (Universal Treewidth–Edge Bound). For every finite graph G with m = |E(G)|
edges and treewidth w = tw(G),
sn(G) ≤max

w + 1,
p
2m(w + 1)

.
Proof. Let E be any scramble on G of order k = min(h(E), e(E)). If ν(E) = 1, Lemma 3.1 gives
k ≤h(E) ≤w + 1. If ν(E) ≥2, combining Lemmas 3.1 and 3.2 yields
k2 ≤h(E) e(E) ≤(w + 1) ν(E) e(E) ≤2m(w + 1),
so k ≤⌊
p
2m(w + 1)⌋.
4


Corollary 3.4 (Bounded-Treewidth, Outerplanar, and Series–Parallel Graphs). Let G be a simple
n-vertex graph with tw(G) ≤w.
(a) For all w ≥0 and n ≥w + 1, m ≤wn −
w+1
2

≤wn (strictly < wn for w ≥1), so
sn(G) ≤max
w + 1, ⌊
p
2w(w + 1)n⌋

= Ow(√n).
(b) For every simple outerplanar or series–parallel graph (w ≤2) on n ≥2 vertices (m ≤2n −3),
sn(G) ≤max
3, ⌊
√
12n −18⌋

< 2
√
3n
(n ≥2),
while sn(K1) = 1 for n = 1.
Remark 3.5. Corollary 3.4(b) immediately recovers the O(√n) bound of Rivera Laboy [9] for
outerplanar graphs and extends it uniformly to all series–parallel (tw ≤2) and bounded-treewidth
graphs. In Proposition 5.4 below, we prove that Theorem 3.3 is sharp up to an absolute constant
factor simultaneously in both n and w across the entire range 2 ≤w ≤n1/3.
4
The Hereditary-Separator
1
2−θ Law and Unconditional Planar
Bounds
For graphs whose treewidth grows as w = Θ(√n) (such as planar and Kh-minor-free graphs),
Theorem 3.3 alone yields sn(G) = O(n3/4) because it charges the full root bag size w + 1 to
every one of the q disjoint eggs. We now break the n3/4 barrier down to the sharp exponent
1
2−θ
(giving O(n2/3) at θ = 1
2) by avoiding double-counting of shared ancestor separators in a recursive
1
2-balanced separator tree.
Definition 4.1 (Hereditary α-balanced (c, θ)-separator property). Let α ∈[ 1
2, 1), c ≥1, and
θ ∈(0, 1). A graph G has the hereditary α-balanced (c, θ)-separator property if every nonempty
induced subgraph H of G admits a vertex partition V (H) = A⊔C ⊔S such that there are no edges
between A and C in H, max(|A|, |C|) ≤α|V (H)|, and |S| ≤c |V (H)|θ.
Lemma 4.2 (α →1
2 Balancing Reduction). If G has the hereditary α-balanced (c0, θ)-separator
property (α ∈[ 1
2, 1), c0 ≥1, θ ∈(0, 1)), then G has the hereditary
1
2-balanced (c, θ)-separator
property with
c =
c0
1 −αθ .
Proof. Let H be a nonempty induced subgraph of G on N = |V (H)| vertices. Initialize A0 = C0 =
S0 = ∅and R0 = V (H). We inductively maintain a partition V (H) = Aj ⊔Cj ⊔Sj ⊔Rj with no
edges between distinct sets among Aj, Cj, Rj, max(|Aj|, |Cj|) ≤N/2, and |Rj| ≤αjN.
While Rj̸ = ∅: if |Rj| = 1, put Sj+1 = Sj ∪Rj, Aj+1 = Aj, Cj+1 = Cj, Rj+1 = ∅, and terminate
(noting |Rj| = 1 ≤c0|Rj|θ since c0 ≥1). Otherwise |Rj| ≥2; apply the α-balanced separator to
H[Rj] to partition Rj = Xj ⊔Yj ⊔Zj with no edges between Xj and Yj, |Xj| ≤|Yj| ≤α|Rj|, and
|Zj| ≤c0|Rj|θ. Note that |Xj| ≤1
2(|Xj| + |Yj|) ≤1
2|Rj| and |Yj| ≤α|Rj| < |Rj|. Without loss
of generality assume |Aj| ≤|Cj|; since Aj, Cj, Rj are disjoint subsets of V (H), we have 2|Aj| ≤
|Aj| + |Cj| ≤N −|Rj|, and hence
|Aj ∪Xj| = |Aj| + |Xj| ≤N −|Rj|
2
+ |Rj|
2
= N
2 .
5


Set Aj+1 = Aj ∪Xj, Cj+1 = Cj, Sj+1 = Sj ∪Zj, and Rj+1 = Yj. All invariants persist, and
|Rj+1| ≤α|Rj| ≤αj+1N. Upon termination at step L, RL = ∅, V (H) = AL ⊔CL ⊔SL has no edges
between AL and CL, max(|AL|, |CL|) ≤N/2, and
|SL| ≤
L−1
X
j=0
c0|Rj|θ ≤c0Nθ
∞
X
j=0
αθj =
c0
1 −αθ Nθ.
Lemma 4.3 (Ancestor-Separator Tree Hitting–Packing Bound). Let G be an n-vertex graph with
the hereditary 1
2-balanced (c, θ)-separator property (c ≥1, θ ∈(0, 1)). Then every scramble E on G
with packing number ν = ν(E) ≥1 satisfies
h(E) ≤C(θ, c) ν1−θ nθ,
C(θ, c) := c

21−θ
21−θ −1 +
1
2θ −1

.
(2)
Moreover, when ν(E) = 1, h(E) ≤
c
1−2−θ nθ.
Proof. Construct a rooted binary recursive separator tree T for G as follows. The root r carries
Vr = V (G). Recursively, at every node t ∈V (T) with nonempty Vt, apply the 1
2-balanced separator
to G[Vt] to obtain Vt = At ⊔Ct ⊔St with no edges between At and Ct, max(|At|, |Ct|) ≤|Vt|/2, and
|St| ≤c|Vt|θ. Create a left child tL with VtL = At if At̸ = ∅, and a right child tR with VtR = Ct
if Ct̸ = ∅.
By induction on d = depthT (t), we have |Vt| ≤2−dn and hence |St| ≤c(2−dn)θ;
furthermore, {St : t ∈V (T)} partitions V (G), so each v ∈V (G) belongs to a unique separator
St(v).
Define ancestor-separator bags Bt := S
a⪯t Sa, where a ⪯t means a is an ancestor of t in T
(including t itself). We verify that (T, {Bt}) is a tree decomposition of G: (i) v ∈St(v) ⊆Bt(v);
(ii) for any edge uv ∈E(G), let a be the lowest common ancestor of t(u) and t(v) in T: if
a /∈{t(u), t(v)}, then u and v lie in different child subtrees Aa, Ca of a, contradicting the absence
of edges between Aa and Ca; hence t(u) and t(v) are comparable, so {u, v} ⊆Bmax(t(u),t(v));
(iii) {t ∈V (T) : v ∈Bt} = {t ∈V (T) : t(v) ⪯t} is the full subtree rooted at t(v), hence
connected.
Apply Lemma 3.1 to (T, {Bt}) and E.
This yields q ≤ν(E) pairwise vertex-disjoint eggs
E1, . . . , Eq and nodes t1, . . . , tq ∈V (T) such that H = Sq
i=1 Bti = S
t∈T ′ St hits every egg in E,
where T ′ = Sq
i=1{a ∈V (T) : a ⪯ti}. Let Ld = {t ∈T ′ : depthT (t) = d}. Because T is binary and
T ′ is the union of q root-to-node paths, |Ld| ≤min(2d, q) for all d ≥0.
If q = 1, then |Ld| ≤1 for all d, giving |H| ≤P∞
d=0 c(2−dn)θ =
c
1−2−θ nθ. In general, set
d0 = ⌊log2 q⌋and x = 2d0/q ∈( 1
2, 1]. Splitting the depth sum at d0:
|H| ≤
d0
X
d=0
|Ld| c(2−dn)θ +
∞
X
d=d0+1
|Ld| c(2−dn)θ
≤c nθ
d0
X
d=0
21−θd + c q nθ
∞
X
d=d0+1
2−θd
= c nθ 2(1−θ)(d0+1) −1
21−θ −1
+ c q nθ 2−θ(d0+1)
1 −2−θ
< c q1−θ nθ

21−θ
21−θ −1 x1−θ +
1
2θ −1 x−θ

.
6


Let A =
21−θ
21−θ−1 > 0, B =
1
2θ−1 > 0, and f(x) = Ax1−θ + Bx−θ. Its derivative
f′(x) = x−θ−1
A(1 −θ)x −Bθ

changes sign at most once on (0, ∞), from negative to positive, so f attains its maximum on [ 1
2, 1]
at an endpoint. Direct algebra shows the two endpoints are equal:
f
 1
2

=
1
21−θ −1 +
2θ
2θ −1 =

21−θ
21−θ −1 −1

+

1
2θ −1 + 1

= f(1).
Hence f(x) ≤f(1) for all x ∈[ 1
2, 1], establishing |H| ≤C(θ, c) q1−θnθ ≤C(θ, c) ν1−θnθ.
Theorem 4.4 (The Universal Hereditary-Separator
1
2−θ Law). Let G be an n-vertex graph satisfying
|E(G)| ≤γn (γ > 0) and the hereditary α-balanced (c0, θ)-separator property (α ∈[ 1
2, 1), c0 ≥1,
θ ∈(0, 1)). Set c = c0/(1 −αθ) and C(θ, c) = c

21−θ
21−θ−1 +
1
2θ−1

. Then
sn(G) ≤max

c
1 −2−θ nθ,

C(θ, c) (2γ)1−θ
1
2−θ n
1
2−θ

.
(3)
In particular, since
1
2−θ −θ = (1−θ)2
2−θ
> 0, we have sn(G) = Oθ,α,c0,γ
n
1
2−θ 
.
Proof. By Lemma 4.2, G satisfies the hereditary 1
2-balanced (c, θ)-separator property. Let E be any
scramble of order k = min(h(E), e(E)) ≥1. If ν(E) = 1, Lemma 4.3 yields k ≤h(E) ≤
c
1−2−θ nθ. If
ν(E) ≥2, Lemma 3.2 gives ν(E) ≤2|E(G)|/e(E) ≤2γn/k. Substituting into Lemma 4.3,
k ≤h(E) ≤C(θ, c)
2γn
k
1−θ
nθ = C(θ, c) (2γ)1−θ n kθ−1.
Multiplying by k1−θ gives k2−θ ≤C(θ, c) (2γ)1−θ n, yielding (3).
Corollary 4.5 (Unconditional O(n2/3) Bounds for Planar, Bounded-Genus, and Kh-Minor-Free
Graphs).
(a) Simple planar graphs (arbitrary maximum degree). Every simple planar graph G on
n ≥1 vertices satisfies
sn(G) < 36.45 n2/3 < 37 n2/3.
(b) Bounded-genus graphs. Every simple graph G embeddable on a surface of genus g ≥0
satisfies sn(G) = Og(n2/3).
(c) Kh-minor-free graphs. For every fixed h ≥3, every simple Kh-minor-free graph G on n
vertices satisfies sn(G) = Oh(n2/3).
Proof. (a) For 1 ≤n ≤9, the trivial hitting bound sn(G) ≤n already satisfies n < 36.45 n2/3
(since n ≤9 < 36.453). For n ≥10, every induced subgraph of G is planar, so Lipton–Tarjan [7]
provides 2
3-balanced separators of size at most c0
√
N with c0 = 2
√
2 ≥1, and Euler’s formula gives
|E(G)| ≤3n −6 < 3n (γ = 3). Applying Theorem 4.4 with θ = 1
2 and α = 2
3 gives
c =
2
√
2
1 −
p
2/3
= 6
√
2 + 4
√
3 ≈15.4135,
C
 1
2, c

= (3 + 2
√
2) c ≈89.8364,
7


and the ν ≥2 coeﬀicient is Kpl =
C( 1
2, c)
√
6
2/3 ∈(36.44, 36.45) (certified by exact rational
arithmetic in Section 7). The ν = 1 branch gives (2 +
√
2)c√n ≈52.625√n, which is strictly
smaller than 36.45 n2/3 for all n ≥10 (since (52.625/36.45)6 < 9.1 < 10). Hence sn(G) < 36.45 n2/3
for all n ≥1.
(b) Every genus-g graph (g ≥0) has |E(G)| ≤3n + 6g −6 = Og(n) and hereditary 2
3-balanced
separators of size O(
p
(g + 1)N) by Gilbert, Hutchinson, and Tarjan [5] (combining with part (a)
for g = 0); Theorem 4.4 at θ = 1
2 gives sn(G) = Og(n2/3).
(c) Every Kh-minor-free graph has |E(G)| = O(h√log h n) [12] and hereditary
2
3-balanced
separators of size at most h3/2√
N by Alon, Seymour, and Thomas [1]; Theorem 4.4 at θ = 1
2 gives
sn(G) = Oh(n2/3).
5
Exact Θ(n2/3) Rigidity for 1-Apex and Kh-Minor-Free Graphs
We now construct an explicit parametric 1-apex planar family proving that: (i) the exponent 2/3
in Corollary 4.5(c) is exact for all h ≥6 and for 1-apex planar graphs; (ii) Theorem 3.3 is sharp in
both n and w for all 2 ≤w ≤n1/3; and (iii) no argument using only hereditary O(√n) separators
and O(n) edges can prove sn(G) = O(√n) for planar graphs.
Definition 5.1 (1-Apex Rectangular-Grid Family A(p, w, s)). For positive integers p, w, s, let
A(p, w, s) be the simple graph obtained from the disjoint union of p copies G1, . . . , Gp of the
rectangular grid Pw□Ps (each with w rows indexed by {0, . . . , w −1} and s columns indexed by
{0, . . . , s −1}) by adding a single universal apex vertex u∗adjacent to every vertex of Fp
i=1 Gi.
Lemma 5.2 (Master Lower Bound on A(p, w, s)). For all integers p ≥1, 1 ≤r ≤w, and
s ≥w −r + 1:
(a) A(p, w, s) has n = pws + 1 vertices and m = p(3ws −w −s) = 3(n −1) −p(w + s) < 3n edges.
(b) A(p, w, s) is 1-apex planar, linklessly embeddable, K6-minor-free, and satisfies tw(A(p, w, s)) ≤
min(w, s) + 1.
(c) Its scramble number satisfies
sn(A(p, w, s)) ≥min
p(w −r + 1), rs + w −r

.
(4)
Proof. (a) Each grid Pw□Ps has ws vertices and w(s −1) + s(w −1) = 2ws −w −s edges; adding
u∗adds 1 vertex and pws edges, giving n = pws + 1 and m = p(3ws −w −s) < 3n.
(b) Deleting u∗leaves a disjoint union of planar grid graphs, so A(p, w, s) is 1-apex planar.
It is therefore K6-minor-free (deleting one vertex from a K6-minor yields a K5-minor in a planar
graph, contradicting Kuratowski–Wagner) and linklessly embeddable by Robertson, Seymour, and
Thomas [10]. Adding u∗to every bag of a width-min(w, s) tree decomposition of Fp
i=1(Pw□Ps)
gives tw(A(p, w, s)) ≤min(w, s) + 1.
(c) In each grid Gi (1 ≤i ≤p), define the collection Bi(r) of all vertex sets
E(i)
R,c := {(a, b) ∈{0, . . . , w −1} × {0, . . . , s −1} : a ∈R or b = c},
ranging over all r-element subsets R ⊆{0, . . . , w −1} and all columns c ∈{0, . . . , s −1}, and set
E = Sp
i=1 Bi(r). Every E(i)
R,c induces a connected subgraph of Gi (column c is a path meeting every
row a ∈R at (a, c)) and has cardinality


E(i)
R,c


 = rs + (w −r).
8


Hitting number.
Let H ⊆V (A(p, w, s)) hit every egg in E, and set Hi = H ∩V (Gi).
If
|Hi| ≤w −r for some i, then Hi meets at most w −r rows of Gi, leaving at least r untouched rows
(choose an r-subset R of them), and Hi meets at most w−r < s columns of Gi (since s ≥w−r+1),
leaving at least one untouched column c. Then E(i)
R,c ∩Hi = ∅, contradicting that H hits E. Hence
|Hi| ≥w −r + 1 for every i = 1, . . . , p, and by disjointness of G1, . . . , Gp,
h(E) ≥
p
X
i=1
(w −r + 1) = p(w −r + 1).
Egg-cut number. Let (X, Y ) be any bipartition of V (A(p, w, s)) with E1 ⊆X and E2 ⊆Y for
some E1, E2 ∈E (if p = 1, every two eggs intersect because r ≥1, so e(E) = +∞trivially). Either
u∗∈Y or u∗∈X. If u∗∈Y , every vertex of E1 ⊆X is directly adjacent to u∗∈Y , contributing
at least |E1| = rs + w −r edges to EG(X, Y ). Symmetrically, if u∗∈X, every vertex of E2 ⊆Y is
adjacent to u∗∈X, contributing at least |E2| = rs + w −r edges. Therefore e(E) ≥rs + w −r,
proving (4).
Theorem 5.3 (Exact Θ(n2/3) Extremal Classification and Planar Barrier). For every integer r ≥1,
let Ar := A(r, 2r, r + 1). Then Ar is a 1-apex planar, linklessly embeddable, K6-minor-free graph
on n = 2r3 + 2r2 + 1 vertices with |E(Ar)| = 6r3 + 3r2 −r < 3n, tw(Ar) ≤r + 2, and
dgon(Ar) ≥sn(Ar) ≥r2 + r > 2−2/3(n −1)2/3 ≈0.62996 (n −1)2/3,
(5)
certified by the exact identity 4(r2 + r)3 −(n −1)2 = 4r3(r + 1)2 > 0. Consequently:
(a) For every fixed h ≥6, the maximum scramble number of an n-vertex Kh-minor-free graph
(and likewise of an n-vertex 1-apex planar or linklessly embeddable graph) is exactly Θh(n2/3).
(b) Even within 1-apex planar graphs, scramble number and treewidth exhibit a quadratic separa-
tion: sn(Ar) ≥r2 + r ≥(tw(Ar) −2)2.
(c) Natural separator barrier. Since Ar has |E(Ar)| < 3n and hereditary 2
3-balanced separators
of size at most 2
√
2
√
N + 1, no argument using only hereditary O(√n) separators and O(n)
edge density can improve Corollary 4.5(a) below Θ(n2/3) for planar graphs.
Proof. Apply Lemma 5.2 with p = r, w = 2r, s = r+1, and parameter r: the condition s = r+1 =
w−r+1 holds with equality, yielding h(E) ≥r(r+1) = r2+r and e(E) ≥r(r+1)+r = r2+2r > r2+r,
so sn(Ar) ≥r2 + r. For the exact cubic surplus,
4(r2 + r)3 −(2r3 + 2r2)2 = 4r3(r + 1)2
(r + 1) −r

= 4r3(r + 1)2 > 0,
giving (5). Part (a) combines (5) with Corollary 4.5(c) (noting 1-apex planar graphs are K6-minor-
free, and for arbitrary n, padding Ar with isolated vertices or leaves preserves 1-apex planarity
and sn within a constant factor). Parts (b) and (c) follow immediately from tw(Ar) ≤r + 2 and
Lipton–Tarjan applied to Ar \ {u∗}.
Proposition 5.4 (Simultaneous (n, w) Sharpness of Theorem 3.3). For every integer w ≥2 and
every integer p ≥w, the 1-apex planar graph G = A(p, w, p) has n = p2w +1 vertices, |E(G)| < 3n,
tw(G) ≤w + 1, and
sn(G) ≥p
w + 1
2

≥1
2
p
w(n −1).
Thus Theorem 3.3 is tight up to an absolute constant factor in both n and w across the full treewidth
range 2 ≤w ≤n1/3.
9


Proof. Set r = ⌊(w + 1)/2⌋. Then 1 ≤r ≤w, w −r + 1 ≥r, 2r ≥w, and s = p ≥w ≥w −r + 1.
Lemma 5.2 gives h(E) ≥p(w −r + 1) ≥pr and e(E) ≥rp + (w −r) ≥pr, so sn(G) ≥pr. Since
4(pr)2 = p2(2r)2 ≥p2w2 = w(n −1), we obtain sn(G) ≥1
2
p
w(n −1).
6
Sharpness of the
d
d+1 Exponent Across All Dimensions d ≥2
To show that the entire curve θ 7→
1
2−θ in Theorem 4.4 is sharp across every Euclidean dimension
d ≥2 (θ = 1 −1
d,
1
2−θ =
d
d+1), we first give a completely self-contained eight-line proof of vertex
isoperimetry on the d-dimensional grid [s]d := {0, . . . , s −1}d.
Lemma 6.1 (Elementary Canonical-Path Vertex Isoperimetry on [s]d). Let d ≥2, s ≥2, and let
H ⊆[s]d be any vertex subset such that every connected component of [s]d \ H has strictly fewer
than 1
2sd vertices. Then
|H| ≥sd−1
8d .
Proof. Set M = sd. If 4|H| ≥M, then since s ≥2 and d ≥2 we immediately have 8d|H| ≥2dsd ≥
4sd > sd−1.
Assume henceforth that 4|H| < M. Let C1, . . . , Ct be the connected components of [s]d \ H,
ordered by size c1 ≥c2 ≥· · · ≥ct, so Pt
i=1 ci = M −|H| > 3
4M and c1 < 1
2M. We partition
the components into two unions A and B (with no edges between A and B in [s]d) satisfying
1
4M ≤|A| < 1
2M: if c1 ≥1
4M, take A = C1 and B = S
i≥2 Ci; otherwise c1 < 1
4M, so choosing the
minimal index ℓwith Pℓ
i=1 ci ≥1
4M and setting A = Sℓ
i=1 Ci, B = S
i>ℓCi yields 1
4M ≤|A| < 1
2M.
In either case, |A|+|B| = M −|H| > 3
4M, so 4|B| ≥3M −4|A|. Combined with the nonnegative
product (4|A| −M)(M −2|A|) ≥0, i.e., 6M|A| −8|A|2 ≥M2, we obtain
8|A||B| ≥2|A|(3M −4|A|) = 6M|A| −8|A|2 ≥M2 = s2d.
(6)
For each pair (x, y) ∈A × B, define the canonical monotone path P(x, y) in [s]d that walks from x
to y by adjusting coordinate 1 from x1 to y1, then coordinate 2 from x2 to y2, and so on through
coordinate d. Because x ∈A, y ∈B, and H separates A from B, every path P(x, y) must visit
at least one vertex z ∈H during some coordinate-adjustment stage j ∈{1, . . . , d}. At stage j,
the vertex z has the form (y1, . . . , yj−1, t, xj+1, . . . , xd), which fixes j −1 coordinates of y and
d −j coordinates of x, leaving at most sj · sd−j+1 = sd+1 pairs (x, y) ∈[s]d × [s]d. Summing over
j ∈{1, . . . , d} and z ∈H gives
|A||B| ≤d sd+1 |H|.
Combining with (6) yields s2d ≤8dsd+1|H|, and dividing by sd+1 gives |H| ≥sd−1/(8d).
Theorem 6.2 (Sharpness of the
d
d+1 Exponent for All d ≥2). For every fixed dimension d ≥2
and every integer s ≥2, let A(d)(p, s) :=
 Fp
i=1[s]d
+ u∗with p = 4ds, on n = 4dsd+1 + 1 vertices.
Then:
(a) A(d)(4ds, s) has |E| < (d+1)n and satisfies the hereditary 1
2-balanced (Od(1), 1−1/d)-separator
property; hence Theorem 4.4 gives sn
A(d)(4ds, s)

= Od
n
d
d+1 
.
(b) Conversely,
sn
A(d)(4ds, s)

≥
sd
2

≥
1
2(4d)
d
d+1
(n −1)
d
d+1 = Ωd
n
d
d+1 
.
10


Proof. (a) Each [s]d has dsd−1(s −1) < dsd edges and sd edges to u∗, so |E| < (d + 1)n. For any
nonempty induced subgraph H of A(d)(4ds, s) on N vertices, delete u∗(if present, contributing
at most 1 to the separator) to leave disjoint induced subgraphs H1, . . . , Hp ⊆[s]d with total size
N′ = Pp
i=1 |Hi| ≤N. If maxi |Hi| ≤1
2N, order the components by |H1| ≥|H2| ≥· · · ≥|Hp|: if
|H1| ≥1
3N′, put A = V (H1) and C = S
i≥2 V (Hi) (so |A| ≤1
2N and |C| ≤2
3N′ ≤2
3N); otherwise
|H1| < 1
3N′, so choosing the minimal index ℓwith Pℓ
i=1 |Hi| ≥1
3N′ and setting A = Sℓ
i=1 V (Hi),
C = S
i>ℓV (Hi) gives 1
3N′ ≤|A| < 2
3N′ and |C| ≤2
3N′ ≤2
3N. Thus max(|A|, |C|) ≤2
3N < d+1
d+2N
(for all d ≥2) with separator size at most 1.
Otherwise some unique Hi0 satisfies |Hi0| >
1
2N.
By the sphere-packing separator theo-
rem of Miller, Teng, Thurston, and Vavasis [8], Hi0 admits a d+1
d+2-balanced separator S0 of size
Od(|Hi0|1−1/d) = Od(N1−1/d) partitioning V (Hi0) = X ⊔Y ⊔S0 with |X| ≤|Y | ≤d+1
d+2|Hi0| ≤
d+1
d+2N and no edges between X and Y .
Setting R = S
i̸=i0 V (Hi), we have |X| ≤
1
2|Hi0| and
|R| = N′ −|Hi0| ≤N −|Hi0|, so
|X ∪R| ≤1
2|Hi0| + (N −|Hi0|) = N −1
2|Hi0| < 3
4N ≤d + 1
d + 2N
(∀d ≥2).
Hence V (H) = (X ∪R) ⊔Y ⊔(S0 ∪({u∗} ∩V (H))) is a d+1
d+2-balanced separator of size Od(N1−1/d).
Lemma 4.2 converts this to a hereditary 1
2-balanced separator of size Od(N1−1/d), and Theorem 4.4
yields sn = Od(nd/(d+1)).
(b) In each copy Gi ∼= [s]d, let Bi be the family of all connected vertex subsets E ⊆V (Gi)
with |E| ≥⌈sd/2⌉, and let E = Sp
i=1 Bi. By Lemma 6.1, any hitting set H for E must satisfy
|H ∩V (Gi)| ≥sd−1/(8d) for every i = 1, . . . , p, so
h(E) ≥p · sd−1
8d
= 4ds · sd−1
8d
= sd
2 ,
and since h(E) is an integer, h(E) ≥⌈sd/2⌉. As in Lemma 5.2(c), every bipartition (X, Y ) placing
E1 ⊆X and E2 ⊆Y cuts all edges between u∗and the egg on the opposite side of u∗, so e(E) ≥
⌈sd/2⌉. Since n −1 = 4dsd+1, we have s =
(n −1)/(4d)
1/(d+1), yielding part (b).
7
Formal Lean 4.36.0 and Zero-Float Python Verification
All core combinatorial, graph-cut, and algebraic steps were independently verified at two levels:
1. Standalone Lean 4.36.0 (lean/OV84ScrambleNumber.lean): Fourteen theorems compiled
with -DwarningAsError=true -j 1, zero external imports, and zero sorry (axiom audit logged
in data/lean_axioms_audit.txt, depending solely on core axioms propext, Quot.sound, and
Classical.choice). These formalize the graph edge-budget double count, algebraic closure
kernels, constructive grid row–column pigeonhole and apex-cut lower bounds, and isoperimetric
algebra (while the tree-decomposition/separator-tree constructions in Lemmas 3.1 and 4.3 and
the canonical-path injection in Lemma 6.1 are proved analytically in Sections 3–6 and tested
computationally below):
• Lemma 3.2 disjoint-egg edge-budget double count (disjoint_egg_edge_budget);
• Theorem 3.3 and Corollary 3.4(b) algebraic kernels:
treewidth_edge_bound_sq, outerplanar_series_parallel_bound_sq;
11


θ
Exponent
0
1
2
2
3
1
1
2
2
3
3
4
1
Treewidth θ
Naive 1+θ
2
1
2−θ law
(Thms. 4.4–6.2)
Planar / Apex
( 1
2 , 2
3 )
u∗
G1
G2
Gr
· · ·
r disjoint copies Gi ∼
= P2r□Pr+1 plus 1 apex u∗: n = 2r3 + 2r2 + 1,
h(E) ≥r2 + r, e(E) ≥r2 + 2r, sn(Ar) > 2−2/3(n −1)2/3
Figure 1: Left: The universal hereditary-separator exponent curve θ 7→
1
2−θ (Theorem 4.4), strictly
improving the naive treewidth–edge exponent 1+θ
2
and exactly realized across θ = 0 (bounded
treewidth), θ = 1
2 (1-apex/K6-minor-free), and θ = 1 −1
d (1-apex [s]d). Right: Structure of the
extremal 1-apex planar family Ar with a highlighted row–column egg ER,c in G1.
• Lemma 4.2 step invariant and Theorem 4.4 exponent gap:
balancing_step_invariant, separator_exponent_gap;
• Lemma 5.2, Theorem 5.3, and Proposition 5.4 kernels (edge density, egg size, constructive
row–column hitting lower bound, apex egg-cut lower bound, exact 2−2/3 cubic surplus, and
(n, w) sharpness):
apex_grid_edge_density, apex_grid_egg_cardinality,
apex_grid_hitting_lower_bound, apex_egg_cut_lower_bound,
apex_family_exact_n23_surplus, treewidth_regime_sharpness;
• Lemma 6.1 and Theorem 6.2 isoperimetry and d-grid scaling kernels:
bipartition_product_lower_bound, canonical_path_isoperimetric_bound,
apex_dgrid_scaling_identity.
2. Zero-float pure-stdlib Python (src/verify_ov84.py, tests/test_ov84.py): Audited by
an AST check confirming zero floating-point literals, zero float() calls, and zero true-division
/ operators (AST=(0,0,0)), passing 4/4 pytest -W error checks in 3.83s with deterministic
digest cff6392fab750d66.
The suite verifies: (i) greedy rooted tree-decomposition hitting–
packing on P2□P4, P3□P4, P3□P5 and fan graphs F5, . . . , F16; (ii) exact Fraction certification of
Kpl ∈(36.44, 36.45) and n ≥1 validity of Corollary 4.5(a); (iii) exhaustive hitting-set verification
on A1, A2, independent Edmonds–Karp min-cut verification across all 324 cross-grid egg pairs
of A2 and 20 spread cross-grid pairs of A3 (Table 1), and 900 (w, p) pairs for Proposition 5.4;
and (iv) exact all-pairs canonical-path congestion audits on [s]d (Table 2).
8
Discussion and Open Directions
Theorem 5.3 sharpens the planar scramble-number question into a precise dichotomy.
Any 1-
apex planar graph can reach sn(G) = Θ(n2/3) precisely because the single apex u∗may connect
to all interior vertices of multiple large grids simultaneously.
In a genuinely planar graph, by
12


Table 1: Verified parameters and independent Edmonds–Karp cross-grid min-cut checks for Ar =
A(r, 2r, r + 1) (exhaustive over all 324 cross-grid egg pairs for r = 2; 20 spread cross-grid pairs for
r = 3).
r
n = 2r3+2r2+1
|E(Ar)|
tw ≤
|ER,c|
k = r2+r
Min-cut (pairs)
4k3−(n−1)2
1
5
8
3
3
2
—
16
2
25
58
4
8
6
12 (all 324)
288
3
73
186
5
15
12
21 (20 pairs)
1,728
4
161
428
6
24
20
—
6,400
Table 2: Exact all-pairs canonical-path vertex congestion on [s]d vs. Lemma 6.1’s bound dsd+1.
(d, s)
M = sd
Max path load
Bound dsd+1
Mid-slice |H|
Exponent
d
d+1
(2, 3)
9
33
54
3
2/3
(2, 4)
16
72
128
4
2/3
(2, 5)
25
145
250
5
2/3
(3, 2)
8
20
48
4
3/4
(3, 3)
27
135
243
9
3/4
(4, 2)
16
48
128
8
4/5
contrast, the neighborhood NG(u) of every single vertex u induces an outerplanar graph (hence
tw(G[NG(u)]) ≤2), forbidding a single high-degree vertex from shielding a high-treewidth bramble
of large eggs. Resolving whether the true extremal order for simple planar graphs is Θ(√n) or
strictly between √n and n2/3 therefore hinges on exploiting facial-neighborhood outerplanarity
alongside separator structure.
References
[1] N. Alon, P. Seymour, and R. Thomas, A separator theorem for nonplanar graphs, J. Amer.
Math. Soc. 3 (1990), no. 4, 801–808.
[2] M. Baker and S. Norine, Riemann–Roch and Abel–Jacobi theory on a finite graph, Adv. Math.
215 (2007), no. 2, 766–788.
[3] L. Cenek, L. Ferguson, E. Gebre, C. Marcussen, J. Meintjes, R. Morrison, L. Ostermeyer, S. Ra-
makrishna, and B. Weber, Scramble number and tree-cut decompositions, arXiv:2209.01459
[math.CO] (2022).
[4] S. Connor, S. DiSilvio, S. Kononova, R. Morrison, and K. Singal, On the size and complexity
of scrambles, arXiv:2311.17342 [math.CO] (2023).
[5] J. R. Gilbert, J. P. Hutchinson, and R. E. Tarjan, A separator theorem for graphs of bounded
genus, J. Algorithms 5 (1984), no. 3, 391–407.
[6] M. Harp, E. Jackson, D. Jensen, and N. Speeter, A new lower bound on graph gonality,
arXiv:2006.01020 [math.CO] (2020).
[7] R. J. Lipton and R. E. Tarjan, A separator theorem for planar graphs, SIAM J. Appl. Math.
36 (1979), no. 2, 177–189.
13


[8] G. L. Miller, S.-H. Teng, W. Thurston, and S. A. Vavasis, Separators for sphere-packings and
nearest neighbor graphs, J. ACM 44 (1997), no. 1, 1–29.
[9] D. Rivera Laboy, The scramble number of outerplanar graphs, arXiv:2609.03755 [math.CO]
(2026).
[10] N. Robertson, P. Seymour, and R. Thomas, Sachs’ linkless embedding conjecture, J. Combin.
Theory Ser. B 64 (1995), no. 2, 185–227.
[11] P. D. Seymour and R. Thomas, Graph searching and a min-max theorem for tree-width, J.
Combin. Theory Ser. B 58 (1993), no. 1, 22–33.
[12] A. Thomason, The extremal function for complete minors, J. Combin. Theory Ser. B 81 (2001),
no. 2, 318–338.
[13] J. van Dobben de Bruyn and D. Gijswijt, Treewidth is a lower bound on graph gonality, Algebr.
Comb. 3 (2020), no. 4, 941–953.
14
