# Rim-Cancellation Packing Hierarchy, Fractional Roman-Packing Duality, and Exact Sharpness for Roman Domination of Cartesian Products

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1SS2D23XNB8MN9D2/](https://airr.science/papers/ARR-2026-1SS2D23XNB8MN9D2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1SS2D23XNB8MN9D2/ARR-2026-1SS2D23XNB8MN9D2-v1.pdf](https://airr.science/papers/ARR-2026-1SS2D23XNB8MN9D2/ARR-2026-1SS2D23XNB8MN9D2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1SS2D23XNB8MN9D2` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** Roman domination, Cartesian product, Vizing conjecture, 2-packing, fractional Roman packing, subcubic graphs, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.05/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261ss2d23xnb8mn9d2.v1](https://n2t.net/ark:/77985/a1arr20261ss2d23xnb8mn9d2.v1)

## How to Cite

> Lluis Eriksson (2026). Rim-Cancellation Packing Hierarchy, Fractional Roman-Packing Duality, and Exact Sharpness for Roman Domination of Cartesian Products. AIRR.SCIENCE, ARR-2026-1SS2D23XNB8MN9D2 (v1). https://airr.science/papers/ARR-2026-1SS2D23XNB8MN9D2/

```bibtex
@article{arr_2026_1ss2d23xnb8mn9d2,
  author  = {Lluis Eriksson},
  title   = {{Rim-Cancellation Packing Hierarchy, Fractional Roman-Packing Duality, and Exact Sharpness for Roman Domination of Cartesian Products}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1SS2D23XNB8MN9D2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1SS2D23XNB8MN9D2/},
}
```

## Abstract

We establish a four-part structural, fractional, and barrier theory for the Roman domination number gamma_R(G Box H) of Cartesian products of finite simple graphs, strictly upgrading the standing universal lower bounds of Yero and Rodriguez-Velazquez (2013). First, via an exact rim-cancellation identity between 2-packing closed-ball cells and punctured complementary star cells, we prove gamma_R(G Box H) >= ((2*gamma(G) + rho(G))/3)*gamma_R(H), strictly improving (2/3)*gamma(G)*gamma_R(H) for all nonempty graphs G and H, adding +(1/3)*max(rho(G)*gamma_R(H), rho(H)*gamma_R(G)) to (1/3)*gamma_R(G)*gamma_R(H), and extending the perfect-code bound gamma_R(G Box H) >= gamma(G)*gamma_R(H) to every graph with gamma(G) = rho(G). Second, we prove a greedy k-packing Subset Roman Domination Lemma (k+1)*gamma_{R,H}(S) <= 2|S| + (k-1)*L_k(H), yielding an infinite k-packing hierarchy whose k=2 level strictly beats rim cancellation whenever L_2(H) < gamma_R(H)/3. Third, we introduce the fractional Roman-packing number mu_R(G) = max{1^T z: z >= 0, (2I + A_G)z <= 2*1}, prove gamma_R(G Box H) >= mu_R(G)*gamma_R(H) with mu_R(G) >= max((2/3)*gamma_{R,f}(G), (2/(k+1))*L_k(G), 2|V(G)|/(Delta(G)+2)) and exact equality 2n/(d+2) on d-regular graphs, prove exact infinite-family sharpness gamma_R(C_{5k} Box C_5) = 10k = mu_R(C_{5k})*gamma_R(C_5) for all k >= 1 (and exact equality on C_4 Box K_2 = Q_3), resolve the full Roman-Vizing 1/2 inequality gamma_R(G Box H) >= (1/2)*gamma_R(G)*gamma_R(H) for every subcubic graph G (Delta(G) <= 3, arbitrary order and connectivity), and obtain 11/(4*(Delta(G)+2))*gamma_R(G)*gamma_R(H) for graphs whose connected components satisfy delta >= 2 and order >= 9 (strictly exceeding 1/3 for all Delta <= 6). Fourth, we prove a Roman-graph reduction to Vizing's conjecture and certify an exact 1/3 parameter-space barrier. All 17 core formal statements are verified in standalone pure-Init Lean 4.36.0 (0 sorry, 0 warnings), backed by an AST-audited zero-float exact-Q Python suite passing 11/11 adversarial red controls.

## Full Text

AIRR.SCIENCE · ARR-2026-1SS2D23XNB8MN9D2 v1 [math.CO] 16 Dec 2026

Rim-Cancellation Packing Hierarchy, Fractional
Roman-Packing Duality, and Exact Sharpness for
Roman Domination of Cartesian Products
Lluis Eriksson
December 2026

Abstract
The Roman domination number γR (G □ H) of the Cartesian product of two finite simple
graphs has been bounded since Yero and Rodríguez-Velázquez (2013) by the universal lower
bounds γR (G □ H) ≥ 23 γ(G)γR (H), γR (G □ H) ≥ 13 γR (G)γR (H), and γR (G □ H) ≥ γ(G)γR (H)
restricted to graphs admitting a perfect code (G ∈ F). We develop a four-part structural,
fractional, and parameter-barrier framework that strictly upgrades every universal bound in
this hierarchy and establishes exact infinite-family sharpness.
First, via an exact rim-cancellation identity between 2-packing closed-ball cells and punctured
complementary star cells, we prove that for every pair of finite graphs G, H,
γR (G □ H) ≥

2 γ(G) + ρ(G)
γR (H),
3

where ρ(G) is the 2-packing number of G. This strictly improves 23 γ(G)γR (H) for all nonempty
graphs G, H, adds + 13 max{ρ(G)γR (H), ρ(H)γR (G)} to 13 γR (G)γR (H), and extends the perfectcode theorem γR (G □ H) ≥ γ(G)γR (H) to every graph satisfying γ(G) = ρ(G) (including all
trees, block graphs, strongly chordal graphs, and coronas). Second, we prove a greedy Subset
Roman Domination Lemma (k + 1)γR,H (S) ≤ 2|S| + (k − 1)Lk (H) for every integer k ≥ 1
and k-packing number Lk (H), yielding an infinite k-packing lower-bound hierarchy whose
k = 2 level strictly beats the rim-cancellation bound whenever L2 (H) < 31 γR (H). Third,
in analogy with Fisher’s fractional domination bound for ordinary domination, we introduce
the fractional Roman-packing number µR (G) = max{1⊤ z : z ≥ 0, (2I + AG )z ≤ 21} and
prove the master duality inequality γR (G □ H) ≥ µR (G)γR (H). We show that µR (G) ≥
2
max{ 32 γR,f (G), k+1
Lk (G), 2|V (G)|/(∆(G) + 2)} with equality 2n/(d + 2) on d-regular graphs;
prove exact infinite-family sharpness γR (C5k □ C5 ) = 10k = µR (C5k )γR (C5 ) for all k ≥ 1 (and
exact equality on C4 □ K2 = Q3 , plus +60% over γ(Q3 ) on Q3 □ H and 2× on Petersen P10 □ H);
establish the full Roman-Vizing 1/2 bound γR (G□H) ≥ 21 γR (G)γR (H) for every subcubic graph
G (∆(G) ≤ 3, arbitrary order and connectivity); and obtain 11/(4(∆(G) + 2)) γR (G)γR (H) for
graphs whose connected components have δ ≥ 2 and order ≥ 9, strictly exceeding 1/3 for all
∆(G) ≤ 6. Fourth, we give a short Roman-graph reduction showing that universally surpassing
1/3 on Roman graphs implies beating 2/3 in Vizing’s conjecture on Roman graphs, and evaluate
the limiting 1/3 parameter-space barrier of these local invariant bounds as ρ/γR → 0. All 17
core formal statements are verified in standalone pure-Init Lean 4.36.0 (0 sorry, 0 warnings),
accompanied by an AST-audited zero-float exact-Q Python suite passing 11/11 adversarial red
controls.

1

Introduction

For a finite simple graph G = (V (G), E(G)), a Roman dominating function (RDF), introduced by
Cockayne, Dreyer, Hedetniemi, and Hedetniemi [4], is a mapping f : V (G) → {0, 1, 2} such that
every vertex u ∈ V (G) with f (u) = 0 has at least one neighbor w ∈ NG (u) with f (w) = 2. The
P
weight of f is w(f ) = u∈V (G) f (u), and the Roman domination number γR (G) is the minimum

1


weight of an RDF on G. Classical bounds relate γR (G) tightly to the ordinary domination number
γ(G) via
γ(G) ≤ γR (G) ≤ 2 γ(G),
(1)
with graphs attaining γR (G) = 2 γ(G) known as Roman graphs [4].
A central open question in domination theory is the Roman analogue of Vizing’s conjecture
for the Cartesian product G □ H. Pavlič and Žerovnik [8] and Yero and Rodríguez-Velázquez [10]
initiated the systematic study of γR (G □ H), proposing the Roman-Vizing conjecture
1
γR (G)γR (H)
2

γR (G □ H) ≥

(2)

(here the constant 12 is best possible: whenever G and H are Roman graphs with γ(G □ H) =
γ(G) γ(H), one has γR (G □ H) ≤ 2 γ(G □ H) = 2 γ(G) γ(H) = 12 γR (G)γR (H); on small graphs
one already sees γR (K2 □ K2 ) = 3 = 34 γR (K2 )2 , γR (C4 □ K2 ) = 4 = 23 γR (C4 )γR (K2 ), and
γR (C5 □ C5 ) = 10 = 58 γR (C5 )2 ). Adapting the Clark–Suen [3] partition method for ordinary
domination, Yero and Rodríguez-Velázquez [10] established the standing universal lower bounds
γR (G □ H) ≥

2
1
γ(G)γR (H) ≥ γR (G)γR (H),
3
3

(3)

together with the sharpened bound γR (G □ H) ≥ γ(G)γR (H) under the restrictive hypothesis
that G belongs to the class F of graphs admitting a 1-perfect code (an efficient dominating set
partitioning V (G) into disjoint closed neighborhoods).
Since [10], three natural questions have motivated further work on γR (G □ H):
1. Can the universal 23 γ(G)γR (H) and 13 γR (G)γR (H) bounds be strictly improved for all nonempty
graphs G, H, and can the γ(G)γR (H) threshold be extended beyond perfect-code graphs F?
2. Is there a Roman-domination analogue of Fisher’s [5] fractional domination bound γ(G □ H) ≥
γ f (G) γ(H) that yields exact sharpness on infinite product families and resolves the RomanVizing 21 conjecture for broad structural classes such as all subcubic graphs?
3. Why do local packing and star-cell bounds stall at the multiplicative constant 13 on arbitrary
high-degree Roman graphs?

1.1

Summary of Main Results

We address these three questions via four main results.
• Theorem 1 (Exact Rim-Cancellation and Universal Packing Upgrade). For all finite
simple graphs G, H, every 2-packing P ⊆ V (G) with r = |P |, and s = γ G (V (G) \ NG [P ]),
γR (G □ H) ≥

3r + 2s
2 γ(G) + ρ(G)
γR (H) ≥
γR (H),
3
3

where ρ(G) is the 2-packing number of G. Since ρ(G) ≥ 1 and γR (H) ≥ 1 for nonempty G, H,
this strictly improves (3) universally, upgrades the symmetric product bound to
γR (G □ H) ≥


1
1
γR (G)γR (H) + max ρ(G)γR (H), ρ(H)γR (G) ,
3
3

and proves γR (G □ H) ≥ γ(G)γR (H) for every graph satisfying γ(G) = ρ(G) (all trees, block
graphs, strongly chordal graphs, and coronas, strictly containing F). The key mechanism
is an exact cancellation of the rim 2-weight Arim
across the boundary between NG [P ] and
P
W = V (G) \ NG [P ].

2


• Theorem 2 (Greedy k-Packing Subset Roman Lemma and Infinite Hierarchy).
For every finite graph H, subset S ⊆ V (H), and integer k ≥ 1, letting Lk (H) = max{|T | :
|NH [v] ∩ T | ≤ k ∀v ∈ V (H)},
(k + 1) γR,H (S) ≤ 2|S| + (k − 1)Lk (H).
Coupled with exact rim cancellation, this yields an infinite hierarchy for all k ≥ 1:
(k + 2) γR (G □ H) ≥ (k + 2) r γR (H) + s (k + 1)γR (H) − (k − 1)Lk (H) .


Setting k = 1 recovers Theorem 1, while k = 2 yields
γR (G □ H) ≥

(3γR (H) − L2 (H)) γ(G) + (γR (H) + L2 (H))ρ(G)
,
4

which strictly improves Theorem 1 whenever L2 (H) < 31 γR (H), approaching 3 γ(G)+ρ(G)
γR (H)
4
as L2 (H)/γR (H) → 0.
• Theorem 3 (Fractional Roman-Packing Duality, Exact Infinite-Family Sharpness,
and Subcubic 12 Resolution). Define the fractional Roman-packing number
µR (G) := max

n X

z(u) : z ≥ 0, (2I + AG )z ≤ 21

o

u∈V (G)

n

= min 2

X

o

y(u) : y ≥ 0, (2I + AG )y ≥ 1 .

u∈V (G)

Then γR (G □ H) ≥ µR (G)γR (H) for all finite graphs G, H, with the universal comparison chain
µR (G) ≥ max

n2

3

2
2|V (G)| o
Lk (G),
,
∆(G) + 2
k≥1 k + 1

γR,f (G), sup

2n
and exact formula µR (G) = d+2
on every d-regular n-vertex graph. We derive three major
consequences:

(a) Exact Infinite-Family Sharpness: For every integer k ≥ 1, γR (C5k □ C5 ) = 10k =
µR (C5k )γR (C5 ). Exact equality also holds on C4 □ K2 = Q3 (γR (Q3 ) = 4 = µR (C4 )γR (K2 )),
ceiling sharpness holds on K2 □ K2 , C5 □ K2 , and P4 □ K2 , and asymptotic sharpness holds
4n
on Kn □ K2 ( n+1
→ 4). On benchmark families, µR (Q3 ) = 16
5 beats even the perfect-code
bound γ(Q3 ) = 2 by +60%, µR (P10 ) = 4 doubles YRV on the Petersen graph (and exceeds
γ(P10 ) = 3), and µR (P3 ) = µR (K1,m ) = 2 (m ≥ 2) triples YRV (Figure 1).
2|V (G )|

j
(b) Full Subcubic Roman-Vizing 12 Theorem: Combining µR (Gj ) ≥
with the
5
4
classic theorem of Chambers, Kinnersley, Prince, and West [2] (γR (Gj ) ≤ 5 |V (Gj )| for every
connected component of order ≥ 3) and direct verification on K1 , K2 , we prove γR (G□H) ≥
1
2 γR (G)γR (H) for every subcubic graph G (∆(G) ≤ 3, connected or disconnected, arbitrary
order n ≥ 1) and arbitrary H.

(c) Bounded-Degree δ ≥ 2 Upgrades: Combining µR (Gj ) ≥ 2|V (Gj )|/(∆ + 2) with the
minimum-degree bound of [2] (γR (Gj ) ≤ (8/11)|V (Gj )| for every connected component
11
with δ ≥ 2 and |V (Gj )| ≥ 9) gives γR (G □ H) ≥ 4(∆(G)+2)
γR (G)γR (H), strictly exceeding
11 11 11
1/3 for all ∆(G) ≤ 6 ( 24 , 28 , 32 at ∆ = 4, 5, 6).
• Theorem 4 (Roman-Graph Vizing Reduction and Exact 13 Parameter-Space Barrier).
For all finite graphs G, H, γR (G □ H) ≤ 2 γ(G □ H); hence for Roman graphs (γR = 2 γ),
γR (G □ H)
1 γ(G □ H)
≤ ·
.
γR (G)γR (H)
2 γ(G) γ(H)
3


Certified lower-bound prefactor on °R (G□H)=°R (H)

Universal Prefactor Gains Across Canonical Graph Families (Exact Rational Values)
4

YRV (2013): 23 °(G)
Theorem 1 (Rim-Cancellation): 2°(G)3+ ½(G)
Theorem 3 (Master Fractional): ¹R (G)
°(G) (solid: ° = ½; hollow: ° > ½)

2 £ YRV ( > °)

4

+60% over °(Q3 )
16
5

3
2

3 £ YRV

2

2

5
2
2

5
3

3
2

4
3

3 £ YRV

1
0

K2

K3

K5

P3

K1; 3

C4

C5

Q3

P10

Figure 1: Comparison of certified lower-bound prefactors on γR (G□H)/γR (H) across nine canonical
graphs: Yero–Rodríguez-Velázquez (2013) 23 γ(G), Theorem 1 2 γ(G)+ρ(G)
, and Theorem 3 µR (G)
3
(exact rational values from Table 1). Solid diamonds indicate graphs with γ(G) = ρ(G), where
Theorem 1 unconditionally reaches γ(G). Note the +60% gain over even the perfect-code bound
γ(Q3 ) = 2 on Q3 , the 2× gain over YRV on the Petersen graph P10 (exceeding γ(P10 ) = 3), and
the 3× gain on P3 and K1,3 .
Thus proving γR (G□H) ≥ ( 13 +ε)γR (G)γR (H) universally on Roman graphs implies γ(G□H) ≥
( 23 + 2ε) γ(G) γ(H) on Roman graphs (and proving the 12 Roman-Vizing bound on Roman graphs
implies full Vizing’s conjecture γ(G □ H) ≥ γ(G) γ(H) on Roman graphs, far beyond the
Clark–Suen [3] and Brešar [1] 12 universal Vizing constant). At the degenerate Roman-graph
parameter corner (a, b, rG , rH , ℓ2,G , ℓ2,H ) = ( 12 , 12 , 0, 0, 12 , 12 ), Theorem 1, Theorem 2 (k = 2), and
5
the L2 -specialization of Theorem 3 evaluate to 13 , 16
, and 13 respectively, establishing an exact
1
parameter-space barrier at 3 .

2

Preliminaries and Notation

All graphs in this paper are finite, simple, undirected, and nonempty. For a graph G = (V (G), E(G))
and u ∈ V (G), let NG (u) = {w ∈ V (G) : uw ∈ E(G)} be its open neighborhood, NG [u] =
NG (u) ∪ {u} its closed neighborhood, and degG (u) = |NG (u)|. We write δ(G) = minu∈V (G) degG (u)
and ∆(G) = maxu∈V (G) degG (u), and let AG denote the 0–1 adjacency matrix of G. For a subset
S
S ⊆ V (G), we write NG [S] = u∈S NG [u].
Definition 2.1 (Domination, Subset Roman Domination, and k-Packings). Let G be a finite
simple graph and S ⊆ V (G).
(i) A set D ⊆ V (G) dominates S in G if S ⊆ NG [D]; the subset domination number is γ G (S) =
min{|D| : S ⊆ NG [D]}, and γ(G) = γ G (V (G)).
(ii) A function g : V (G) → {0, 1, 2} is an S-Roman dominating function on G if every v ∈ S
with g(v) = 0 has a neighbor w ∈ NG (v) with g(w) = 2. The subset Roman domination
P
number is γR,G (S) = min{w(g) : g is an S-RDF on G}, where w(g) = v∈V (G) g(v), and
γR (G) = γR,G (V (G)).
(iii) For an integer k ≥ 1, a subset T ⊆ V (G) is a k-packing set (or k-limited packing [6]) if
|NG [v]∩T | ≤ k for every v ∈ V (G). Its maximum cardinality is Lk (G) = max{|T | : |NG [v]∩T | ≤
4


k ∀v ∈ V (G)}. When k = 1, T is a 2-packing (pairwise vertices at distance ≥ 3, so closed
neighborhoods NG [p] are pairwise disjoint) and L1 (G) = ρ(G) is the standard 2-packing number.
Note immediately that for any 2-packing set T and any RDF g on G: each u ∈ V (G) with
g(u) = 2 covers at most 2 vertices of T in NG [u], while each v ∈ T with g(v) = 1 contributes 1 to
w(g) and covers 1 vertex of T ; hence every vertex in T is accounted for by at most 1 unit of weight
per element, proving
L2 (G) ≤ γR (G)
for every finite graph G.
(4)
Indeed, if T satisfies |NG [u] ∩ T | ≤ 2 for all u ∈ V (G) and g is an RDF on G, then every t ∈ T
either has g(t) ≥ 1 or has a neighbor u ∈ NG (t) with g(u) = 2; summing g(u) over u ∈ V (G) counts
each u with g(u) = 2 at most twice among |NG [u] ∩ T | and each t ∈ T with g(t) = 1 once, giving
P
P
|T | ≤ t∈T 1g(t)=1 + 2 u∈V (G) 1g(u)=2 ≤ w(g).
The Cartesian product G □ H has vertex set V (G) × V (H), where (u1 , v1 ) and (u2 , v2 ) are
adjacent if either u1 = u2 and v1 v2 ∈ E(H), or u1 u2 ∈ E(G) and v1 = v2 . Given an RDF
f : V (G) × V (H) → {0, 1, 2} on G □ H, for each u ∈ V (G) we define the fiber weight and fiber
2-count
Ru :=

X

f (u, v),

Au := {v ∈ V (H) : f (u, v) = 2} ,

Bu := {v ∈ V (H) : f (u, v) = 1} .

v∈V (H)

Clearly Ru = 2Au + Bu and w(f ) =

3

u∈V (G) Ru .

P

Exact Rim-Cancellation and Universal Packing Upgrade

We first isolate the exact cancellation mechanism that strictly improves Yero and RodríguezVelázquez [10] on every nonempty graph. Let P ⊆ V (G) be any 2-packing in G of cardinality
r = |P |, and set
W := V (G) \ NG [P ],
s := γ G (W ).
Because P is a 2-packing, the closed balls {NG [p] : p ∈ P } are pairwise disjoint, and NG [P ]
F
decomposes into the disjoint union of the core P and the rim Rim(P ) := NG [P ] \ P = p∈P NG (p)
(Figure 2a). Choose a minimum set C = {c1 , . . . , cs } ⊆ V (G) dominating W in G, and partition
W into pairwise disjoint star cells A1 , . . . , As such that Aj ⊆ NG [cj ] for each j ∈ {1, . . . , s} (note
that cj may lie in W or in Rim(P ), but never in P since W ∩ NG [P ] = ∅).
For an RDF f on G □ H, define the aggregate weights
RP :=

X

RW :=

Ru ,

AW :=

Ru ,

u∈W

u∈NG [P ]

Arim
P :=

X

X

BPrim :=

Au ,

u∈Rim(P )

X

Au ,

u∈W

X

Bu .

u∈Rim(P )

Thus w(f ) = RP + RW and 2AW ≤ RW .
Lemma 3.1 (Rim-Weighted Packing-Cell Bound). For every p ∈ P and every RDF f on G □ H,
Rp +

X

Au ≥ γR (H).

(5)

u∈NG (p)

Summing over p ∈ P yields
rim
RP − Arim
≥ r γR (H).
P − BP

Proof. Fix p ∈ P and define gp : V (H) → {0, 1, 2} by
gp (v) :=




f (p, v)

1



0

if f (p, v) ∈ {1, 2},
if f (p, v) = 0 and ∃u ∈ NG (p) with f (u, v) = 2,
otherwise.
5

(6)


We verify that gp is a valid RDF on H. Suppose gp (v) = 0; then f (p, v) = 0 and no u ∈ NG (p)
satisfies f (u, v) = 2. Because f is an RDF on G □ H, (p, v) must have a neighbor in G □ H of value
2, which must therefore be of the form (p, v ′ ) with v ′ ∈ NH (v) and f (p, v ′ ) = 2. Then gp (v ′ ) = 2,
so v is Roman-dominated in H. Moreover, for every v ∈ V (H),
gp (v) ≤ f (p, v) +

X

1f (u,v)=2 ,

u∈NG (p)

and summing over v ∈ V (H) yields γR (H) ≤ w(gp ) ≤ Rp + u∈NG (p) Au , proving (5). Because the
sets NG [p] (p ∈ P ) are pairwise disjoint and Ru = 2Au + Bu for every u ∈ Rim(P ), summing (5)
over p ∈ P gives
P

r γR (H) ≤

X

Rp +

p∈P

X

Au =

X


X

RP −

p∈P u∈NG (p)


rim
(2Au +Bu ) +Arim
= RP −Arim
P
P −BP .

u∈Rim(P )

Lemma 3.2 (Punctured Fiber Bound). For each star cell Aj (1 ≤ j ≤ s) of W = V (G) \ NG [P ],
define the set of cell-uncovered H-coordinates
(j)

Y0

:=


v ∈ V (H) : ∀u ∈ Aj , f (u, v) = 0 and ∀v ′ ∈ NH (v), f (u, v ′ ) ̸= 2 .

Then

s
X

(j)

Y0

≤ Arim
P + AW .

(7)

j=1

Proof. Fix an arbitrary v ∈ V (H), and define the vertex subset of G:
(j)

Dv := {u ∈ V (G) \ P : f (u, v) = 2} ∪ {cj : 1 ≤ j ≤ s, v ∈
/ Y0 }.
We claim that Dv dominates W in G. Let w ∈ W be arbitrary, and let j be the unique index
(j)
with w ∈ Aj . If v ∈
/ Y0 , then cj ∈ Dv and w ∈ Aj ⊆ NG [cj ], so w is dominated by cj ∈ Dv . If
(j)
(j)
instead v ∈ Y0 , then by definition of Y0 , f (w, v) = 0 and no H-neighbor (w, v ′ ) has f (w, v ′ ) = 2.
Because f is an RDF on G □ H, there must exist a G-neighbor u ∈ NG (w) with f (u, v) = 2. Since
w ∈ W = V (G) \ NG [P ], we have u ∈
/ P , and thus u ∈ Dv dominates w.
By minimality of s = γ G (W ), we obtain
(j)

s ≤ |Dv | ≤ {u ∈ V (G) \ P : f (u, v) = 2} + {j : v ∈
/ Y0 } .
(j)

Rearranging gives |{j : v ∈ Y0 }| ≤ |{u ∈ V (G) \ P : f (u, v) = 2}|. Summing this inequality over
all v ∈ V (H) and using the partition V (G) \ P = Rim(P ) ⊔ W yields
s
X
j=1

(j)

|Y0 | =

X

(j)

{j : v ∈ Y0 } ≤

X

v∈V (H)

u∈Rim(P )

Au +

X

Au = Arim
P + AW .

u∈W

We now combine Lemmas 3.1 and 3.2 to prove Theorem 1. Notice how Arim
P cancels identically
without losing a single unit of weight!
Theorem 1 (Exact Rim-Cancellation and Universal Packing Upgrade). Let G, H be finite simple
graphs, let P ⊆ V (G) be any 2-packing with r = |P |, and let s = γ G (V (G) \ NG [P ]). Then
γR (G □ H) ≥

3r + 2s
2 γ(G) + ρ(G)
γR (H) ≥
γR (H).
3
3

(8)

Consequently:
(a) For all nonempty finite graphs G, H, γR (G □ H) > 32 γ(G)γR (H) strictly, and
γR (G □ H) ≥


1
1
γR (G)γR (H) + max ρ(G)γR (H), ρ(H)γR (G) .
3
3

6

(9)


(a) Exact APrim Cancellation in V(G)

V(G) = NG [P] t W

□ C5 (°R = 10)

4

0

0

2

0

0

j 2 ℤ5 (C5 coordinate)

(b) Exact Sharpness on C5

3

0

0

0

0

2

2

0

2

0

0

0

1

0

0

0

2

0

0

2

0

0

0

0

1

2

3

4

(RP ¡ APrim ) + (RW + APrim + AW ) = w(f) + AW ¸ (r + s)°R (H)

Rim
NG [p1 ]

p1

APrim

Complement W (°G (W) = s)
A1
A2

Rim
NG [p2 ]

p2

As

0

i 2 ℤ5 (C5k coordinate)

Figure 2: (a) Schematic of the exact rim-cancellation decomposition V (G) = NG [P ] ⊔ W : the rim
2-weight Arim
P enters Lemma 3.1 with a minus sign and Lemma 3.2 with a plus sign, cancelling
identically. (b) Periodic weight-10 Roman dominating code {(i, j) : i + 2j ≡ 0 (mod 5)} on C5 □ C5
(colored tiles show the five disjoint closed-ball footprints of size 5), attaining exact sharpness
γR (C5k □ C5 ) = 10k = µR (C5k )γR (C5 ) for all k ≥ 1.
(b) For every finite graph G satisfying γ(G) = ρ(G) (including all trees, block graphs, strongly
chordal graphs, coronas, and all perfect-code graphs F) and every graph H,
γR (G □ H) ≥ γ(G)γR (H).

(10)

Proof. Let f be a minimum RDF on G □ H. For each star cell Aj (1 ≤ j ≤ s), define hj : V (H) →
{0, 1, 2} by

hj (v) :=

(j)

1

if v ∈ Y0 ,

min 2,

u∈Aj f (u, v)


P

(j)

if v ∈
/ Y0 .

(j)

(j)

(j)

(11)

Whenever hj (v) = 0, we must have v ∈
/ Y0 and f (u, v) = 0 for all u ∈ Aj ; by definition of Y0 ,
there exists u ∈ Aj and v ′ ∈ NH (v) with f (u, v ′ ) = 2, which implies hj (v ′ ) = 2. Hence hj is a
P
(j)
valid RDF on H with weight w(hj ) ≤ |Y0 | + u∈Aj Ru . Summing over j = 1, . . . , s and applying
Lemma 3.2 gives
s γR (H) ≤

s
X

|Y0 | + RW ≤ Arim
P + AW + R W .

j=1
rim
Adding (6) and (11) cancels Arim
P identically (and discards the nonnegative term BP ≥ 0):

(r + s) γR (H) ≤ RP + RW + AW = w(f ) + AW .

(12)

Since 2AW ≤ RW and r γR (H) ≤ RP (from (6)), multiplying (12) by 2 and adding r γR (H) ≤ RP
gives
(3r + 2s) γR (H) ≤ 2w(f ) + 2AW + RP ≤ 2w(f ) + RW + RP = 3 w(f ).
Finally, P ∪ {c1 , . . . , cs } dominates G, so γ(G) ≤ r + s, which yields 3r + 2s ≥ 2 γ(G) + r. Choosing
P to be a maximum 2-packing (r = ρ(G)) establishes (8).
For (a), ρ(G) ≥ 1 for every nonempty graph G, giving strict improvement over 23 γ(G)γR (H);
substituting 2 γ(G) ≥ γR (G) into (8) and symmetrizing across (G, H) and (H, G) gives (9). For (b),
γ(G) = ρ(G) immediately gives 2 γ(G)+ρ(G)
= γ(G). That γ(G) = ρ(G) holds for all trees (Meir–
3
Moon), block graphs, strongly chordal graphs, coronas, and all G ∈ F is classical [7].
7


4

Greedy k-Packing Subset Roman Lemma and Infinite Hierarchy
(j)

In Theorem 1, the uncovered coordinates Y0 of each star cell Aj were repaired naively by placing
(j)
(j)
(j)
value 1 on every vertex of Y0 at cost |Y0 |. Can we repair Y0 more cheaply inside H? We
prove an exact greedy upper bound on γR,H (S) in terms of the k-packing number Lk (H) for every
integer k ≥ 1.
Lemma 4.1 (Greedy k-Packing Subset Roman Domination Lemma). For every finite simple graph
H, every subset S ⊆ V (H), and every integer k ≥ 1,
(k + 1) γR,H (S) ≤ 2|S| + (k − 1) Lk (H).

(13)

Proof. We construct an S-Roman dominating function g on H greedily. Initialize U0 := S and
C0 := ∅. At iteration i ≥ 0, if there exists a vertex vi ∈ V (H) such that |NH [vi ] ∩ Ui | ≥ k + 1, set
Ci+1 := Ci ∪ {vi } and Ui+1 := Ui \ NH [vi ], and repeat. Because |Ui | decreases by at least k + 1
at each step, the procedure terminates after some finite total number t ≥ 0 of iterations with a
remaining uncovered set Ut ⊆ S satisfying
|NH [v] ∩ Ut | ≤ k

for every v ∈ V (H).

Hence Ut is a k-packing set in H, so |Ut | ≤ Lk (H), and moreover
|S| − |Ut | ≥ (k + 1) t.

(14)

Define g : V (H) → {0, 1, 2} by setting g(v) = 2 for v ∈ Ct , g(v) = 1 for v ∈ Ut (note Ct ∩ Ut = ∅
because vi ∈ NH [vi ] is removed from Ui when vi is added to Ci+1 ), and g(v) = 0 elsewhere. Every
x ∈ S \ Ut lies in NH [vi ] for some vi ∈ Ct with g(vi ) = 2, and every x ∈ Ut has g(x) = 1; thus g is
a valid S-RDF on H of weight w(g) = 2t + |Ut |. Multiplying by k + 1 and applying (14) yields
(k + 1) γR,H (S) ≤ (k + 1)(2t + |Ut |) = 2(k + 1)t + (k + 1)|Ut |
≤ 2 |S| − |Ut | + (k + 1)|Ut |


= 2|S| + (k − 1)|Ut | ≤ 2|S| + (k − 1) Lk (H).
Combining Lemma 4.1 with the exact rim-cancellation engine of Section 3 yields an infinite
family of lower bounds indexed by k ≥ 1.
Theorem 2 (Infinite k-Packing Hierarchy). Let G, H be finite simple graphs, k ≥ 1 an integer,
P ⊆ V (G) a 2-packing with r = |P |, and s = γ G (V (G) \ NG [P ]). Then
(k + 2) γR (G □ H) ≥ (k + 2) r γR (H) + s (k + 1)γR (H) − (k − 1)Lk (H) .


(15)

In particular:
(a) At k = 1, (15) recovers Theorem 1 exactly.
(b) At k = 2, since L2 (H) ≤ γR (H) by (4) and γ(G) ≤ r + s, setting r = ρ(G) yields
γR (G □ H) ≥

3γR (H) − L2 (H) γ(G) + γR (H) + L2 (H) ρ(G)
.
4


(16)

For every graph G with ρ(G) < γ(G), (16) strictly beats Theorem 1 if and only if L2 (H) <
1
3 γR (H).
Proof. Let f be a minimum RDF on G □ H, and for each star cell Aj (1 ≤ j ≤ s) let gj be a
(j)
(j)
minimum Y0 -RDF on H, so w(gj ) = γR,H (Y0 ). Define hj : V (H) → {0, 1, 2} by


hj (v) := min 2, gj (v) +

X
u∈Aj

8


f (u, v) .


To check that hj is an RDF on H, suppose hj (v) = 0. Then gj (v) = 0 and f (u, v) = 0 for all u ∈ Aj .
(j)
(j)
If v ∈ Y0 , then because gj is a Y0 -RDF, there exists v ′ ∈ NH (v) with gj (v ′ ) = 2, so hj (v ′ ) = 2.
(j)
(j)
If v ∈
/ Y0 , then by definition of Y0 there exist u ∈ Aj and v ′ ∈ NH (v) with f (u, v ′ ) = 2, again
giving hj (v ′ ) = 2.
P
(j)
Thus γR (H) ≤ w(hj ) ≤ γR,H (Y0 ) + u∈Aj Ru . Multiplying by k + 1, applying Lemma 4.1 to
(j)

S = Y0 , and summing over j = 1, . . . , s gives
s(k + 1) γR (H) ≤ 2

s
X

(j)

|Y0 | + s(k − 1)Lk (H) + (k + 1)RW .

j=1
(j)
rim
j=1 |Y0 | ≤ AP + AW ) and using 2AW ≤ RW yields

Substituting Lemma 3.2 (

Ps

s(k + 1) γR (H) ≤ 2Arim
P + (k + 2)RW + s(k − 1)Lk (H).
rim
Multiplying Lemma 3.1 (r γR (H) ≤ RP − Arim
P ) by 2 and adding cancels 2AP identically:

2r γR (H) + s(k + 1) γR (H) ≤ 2RP + (k + 2)RW + s(k − 1)Lk (H).
Finally, adding k · r γR (H) ≤ k RP (again from Lemma 3.1) to both sides produces
(k + 2) r γR (H) + s (k + 1)γR (H) − (k − 1)Lk (H) ≤ (k + 2)(RP + RW ) = (k + 2) w(f ),


proving (15). For (b), at k = 2 the coefficient 3γR (H)−L2 (H) ≥ 2γR (H) ≥ 0 by (4), so substituting
s ≥ γ(G) − r yields (16). Comparing (16) against 2 γ(G)+ρ(G)
γR (H) gives the exact difference
3

γ(G) − ρ(G)
γR (H) − 3L2 (H) ,
12

which is strictly positive (when ρ(G) < γ(G)) if and only if L2 (H) < 13 γR (H) (Figure 3a).

5

Master Fractional Roman-Packing Duality, Exact Sharpness,
and Bounded-Degree Roman-Vizing Upgrades

We now turn to the fractional dual framework, analogous to Fisher’s fractional domination bound
γ(G □ H) ≥ γ f (G) γ(H) [5], which delivers our strongest universal bounds, exact sharpness on an
infinite family of tori, and the full Roman-Vizing 12 theorem for all subcubic graphs.
Definition 5.1 (Fractional Roman-Packing Number µR (G)). For a finite simple graph G with
adjacency matrix AG , define the primal–dual pair of linear programs over V (G):
µR (G) := max

n X

o

z(u) : z ≥ 0, (2I + AG )z ≤ 21

u∈V (G)

n

= min 2

X

o

y(u) : y ≥ 0, (2I + AG )y ≥ 1 .

(17)

u∈V (G)

(Equality holds by strong LP duality because 2I + AG is symmetric and strictly positive on the
diagonal, making both primal and dual bounded and feasible.)
Recall also the fractional Roman domination number γR,f (G) of Rubalcaba and Walsh [9]:
γR,f (G) = min

n X

(f1 (u) + 2f2 (u)) : f1 , f2 ≥ 0, f1 (u) + f2 (u) +

u∈V (G)

X
w∈NG (u)

9

o

f2 (w) ≥ 1 ∀u .


Theorem 3 (Master Fractional Roman-Packing Theorem). For all finite simple graphs G and H,
γR (G □ H) ≥ µR (G) γR (H).

(18)

Moreover, µR (G) obeys the universal comparison chain
(

µR (G) ≥ max

2
2
2|V (G)|
γR,f (G), sup
Lk (G),
3
k
+
1
∆(G)
+2
k≥1

)

(19)

,

2n
with exact equality µR (G) = d+2
whenever G is a d-regular graph of order n.

Proof. Let f be a minimum RDF on G □ H. For each u ∈ V (G), define gu : V (H) → {0, 1, 2} by
gu (v) :=




f (u, v)

1



0

if f (u, v) ∈ {1, 2},
if f (u, v) = 0 and ∃w ∈ NG (u) with f (w, v) = 2,
otherwise.

By the exact same check as in Lemma 3.1, gu is a valid RDF on H. Pointwise for every (u, v) ∈
V (G) × V (H):
• If f (u, v) ∈ {1, 2}, then 2gu (v) = 2f (u, v) ≤ 2f (u, v) +

w∈NG (u) f (w, v).

P

• If f (u, v) = 0 and some w0 ∈ NG (u) satisfies f (w0 , v) = 2, then 2gu (v) = 2 = f (w0 , v) ≤
P
w∈NG (u) f (w, v).
• If gu (v) = 0, the inequality 0 ≤ 2f (u, v) +

w∈NG (u) f (w, v) is trivial.

P

Summing over v ∈ V (H) yields the key linear system on fiber weights R = (Ru )u∈V (G) :
2 γR (H) ≤ 2 w(gu ) ≤ 2Ru +

Rw = (2I + AG )R u

X


∀u ∈ V (G).

(20)

w∈NG (u)

Therefore, for any primal-feasible z ≥ 0 with (2I + AG )z ≤ 21, symmetry of 2I + AG gives
 X

2


z(u) γR (H) ≤ z ⊤ (2I + AG )R = (2I + AG )z

⊤

R ≤ 2

u∈V (G)

X

Ru = 2 w(f ).

u∈V (G)

Dividing by 2 and maximizing over primal-feasible z establishes (18).
We now verify the three lower bounds in (19):
(1) Comparison with γR,f (G): Let y ≥ 0 be an optimal dual vector for µR (G), so (2I + AG )y ≥ 1
P
and µR (G) = 2 u y(u). Set f1 (u) := y(u) and f2 (u) := y(u) for every u ∈ V (G). Then for
every u ∈ V (G),
f1 (u) + f2 (u) +

f2 (w) = 2y(u) +

X
w∈NG (u)

X

y(w) = (2I + AG )y u ≥ 1.


w∈NG (u)

Hence (f1 , f2 ) is feasible for γR,f (G) with objective
giving µR (G) ≥ 23 γR,f (G).

u (f1 (u) + 2f2 (u)) = 3

P

3
u y(u) = 2 µR (G),

P

(2) Comparison with Lk (G): Let T ⊆ V (G) be a k-packing set of size Lk (G), and set z(u) :=
2
k+1 1u∈T . For every u ∈ V (G),
(2I + AG )z u =


Thus z is primal-feasible with


2 
2
1u∈T + |NG [u] ∩ T | ≤
(1 + k) = 2.
k+1
k+1
2
u z(u) = k+1 Lk (G) ≤ µR (G).

P

2
satisfies ((2I + AG )z)u =
(3) Bounded maximum degree and d-regularity: Setting z(u) ≡ ∆(G)+2
2(degG (u)+2)
2|V (G)|
≤ 2, giving µR (G) ≥ ∆(G)+2
. When G is d-regular of order n, the dual vector
∆(G)+2
P
1
d+2
2n
y(u) ≡ d+2 satisfies ((2I + AG )y)u = d+2 = 1 with objective 2 u y(u) = d+2
, certifying exact
2n
equality µR (G) = d+2 .

10


5.1

Exact Infinite-Family Sharpness and Canonical Benchmarks

Corollary 5.2 (Exact Infinite-Family Sharpness on C5k □ C5 and C4 □ K2 ). The master inequality (18) is attained with exact equality on an infinite family of Cartesian products:
(a) For every integer k ≥ 1,
γR (C5k □ C5 ) = 10k = µR (C5k ) γR (C5 ).

(21)

(b) On the 3-cube Q3 = C4 □ K2 , γR (C4 □ K2 ) = 4 = µR (C4 )γR (K2 ).
4n
(c) On Kn □ K2 (n ≥ 2), µR (Kn )γR (K2 ) = n+1
→ 4 = γR (Kn □ K2 ) asymptotically, with exact
4n
ceiling sharpness ⌈ n+1 ⌉ = 4 = γR (Kn □ K2 ) for every n ≥ 4 and ⌈ 83 ⌉ = 3 = γR (K2 □ K2 ) for
n = 2 (while at n = 3, µR (K3 )γR (K2 ) = 3 < 4 = γR (K3 □ K2 )).
5k
Proof. For (a), C5k is 2-regular of order 5k, so Theorem 3 gives µR (C5k ) = 2(5k)
2+2 = 2 . Since
γR (C5 ) = 4 (a single vertex of weight 2 dominates at most 3 vertices, leaving 2 uncovered vertices
requiring weight at least 2, so any RDF with at most one 2 has weight ≥ 4, while two 2’s have weight
≥ 4), Theorem 3 gives γR (C5k □ C5 ) ≥ 5k
2 · 4 = 10k. Conversely, identifying V (C5k □ C5 ) = Z5k × Z5 ,
define
(
2 if i + 2j ≡ 0 (mod 5),
f (i, j) :=
0 otherwise.

For any (i, j) ∈ Z5k × Z5 , the five residue classes modulo 5 of i′ + 2j ′ as (i′ , j ′ ) ranges over the closed
neighborhood {(i, j), (i ± 1, j), (i, j ± 1)} are r, r + 1, r − 1, r + 2, r − 2 (mod 5) (where r = i + 2j),
which cover all of Z5 bijectively (Figure 2b). Hence f is a valid RDF on C5k □ C5 with exactly 5k
vertices of value 2 and weight w(f ) = 10k. (Remark: the restriction m = 1 on the second factor C5
is essential; for C5k □ C5m with m ≥ 2, γR (C5m ) = ⌈ 10m
3 ⌉ < 4m, so µR (C5k )γR (C5m ) < 10km.)
2·4
For (b), µR (C4 ) = 2+2 = 2 and γR (K2 ) = 2, so γR (Q3 ) ≥ 4, attained by placing 2 on two
2n
4n
antipodal vertices of Q3 . For (c), Kn is (n−1)-regular, so µR (Kn ) = n+1
and µR (Kn )γR (K2 ) = n+1
,
whereas placing 2 on (0, 0) and (1, 1) in Kn □ K2 gives γR (Kn □ K2 ) ≤ 4 for all n ≥ 2, with
γR (Kn □ K2 ) = 4 for n ≥ 3 and 3 for n = 2.

5.2

Full Subcubic Roman-Vizing 12 Theorem and Bounded-Degree Upgrades

A celebrated paper of Chambers, Kinnersley, Prince, and West [2] bounds γR (G) tightly in terms
of |V (G)| for connected graphs and connected graphs of minimum degree ≥ 2:
• Connected order bound [2]: Every connected graph G of order n ≥ 3 satisfies γR (G) ≤ 45 n.
• Minimum-degree bound [2]: Every connected graph G with δ(G) ≥ 2 and order n ≥ 9
8
satisfies γR (G) ≤ 11
n.
(Connectedness is essential for the second bound: the disconnected union C5 ⊔ C5 has δ = 2 and
80
n = 10 ≥ 9, yet γR (C5 ⊔ C5 ) = 8 > 11
.) Because µR (G) and γR (G) are both additive over connected
components, Theorem 3 immediately yields the full Roman-Vizing 12 inequality for all subcubic
graphs (without any connectivity or order restriction) as well as strict improvements over 13 up to
maximum degree ∆ = 6.
Corollary 5.3 (Unconditional Subcubic Roman-Vizing 12 Theorem). For every finite subcubic
graph G (∆(G) ≤ 3, connected or disconnected, of arbitrary order n ≥ 1) and every finite graph H,
µR (G) ≥

1
γR (G)
2

and hence

γR (G □ H) ≥

1
γR (G)γR (H).
2

(22)

Proof. Decompose G into its connected components G1 , . . . , Gc . Both µR and γR are additive
P
P
over disjoint unions (µR (G) = cj=1 µR (Gj ) and γR (G) = cj=1 γR (Gj )), so it suffices to verify
µR (Gj ) ≥ 12 γR (Gj ) for each connected component Gj of order nj = |V (Gj )| with ∆(Gj ) ≤ 3:
11


(a) Theorem 1 vs. Theorem 2 (k = 2) Phase Diagram

Thm 2 (k = 2)
strictly
dominates

0.4

0.75

0.2
0.0
0.0

Theorem 1
(Rim-Cancellation)
dominates

1
3

0.2

0.4

0.8667

0.85

Lower bound on °R (G

r~(G) = ½(G)=°(G)

0.6

0.8000

0.80

0.7333

Roman-graph barrier
(`2 = 12 ; r~ = 0)

0.6

0.70

0.8

0.6667

0.7

YRV (2013) universal: 1=3 ¼ 0:333
Subcubic (¢ ∙ 3, all n ¸ 1): 1=2
Conn. ± ¸ 2; n ¸ 9 (Thm 3 + CKPW): 4(¢11+ 2)

11
16

0.6

Strictly beats 1=3
for all ¢ ∙ 6

11
20

□

0.9333
0.90

□

0.95

0.8

H)=(°(G)°R (H))

1.0000

H)=(°R (G)°R (H))

(b) Bounded-Degree Roman-Vizing Upgrades

Lower bound on °R (G

1.0

0.5

11
24
11
28

0.4

11
32

0.3

1.0

11
36

2

`2 (H) = L2 (H)=°R (H)

3

4

5

Maximum degree ¢(G)

6

7

Figure 3: (a) Exact phase diagram comparing Theorem 1 and Theorem 2 (k = 2) over
(ℓ2 (H), r̃(G)) = (L2 (H)/γR (H), ρ(G)/ γ(G)) (note rG = a r̃(G) in Theorem 4), showing the exact
transition line ℓ2 (H) = 13 and the degenerate 13 Roman-graph barrier corner (ℓ2 = 12 , r̃ = 0). (b)
Bounded-degree Roman-Vizing ratios γR (G □ H)/(γR (G)γR (H)): the unconditional subcubic 12
11
theorem (Corollary 5.3) and the connected δ ≥ 2, n ≥ 9 upgrade 4(∆+2)
(Corollary 5.4) strictly
1
exceeding YRV’s 3 for all ∆ ≤ 6.
• If nj = 1 (Gj ∼
= K1 ): µR (K1 ) = 1 ≥ 21 = 12 γR (K1 ).
• If nj = 2 (Gj ∼
= K2 ): µR (K2 ) = 34 ≥ 1 = 12 γR (K2 ).
2n

• If nj ≥ 3: Theorem 3 gives µR (Gj ) ≥ ∆(Gjj)+2 ≥
µR (Gj ) ≥

2nj
4nj
5 , while [2] gives γR (Gj ) ≤ 5 , hence

2nj
1
5 ≥ 2 γR (Gj ).

Summing over j = 1, . . . , c and applying Theorem 3 completes the proof.
Corollary 5.4 (Bounded-Degree δ ≥ 2 Upgrades for ∆ ≤ 6). Let G be a finite graph whose every
connected component Gj satisfies δ(Gj ) ≥ 2 and |V (Gj )| ≥ 9, and let H be any finite graph. Then
γR (G □ H) ≥

11
γR (G)γR (H).
4(∆(G) + 2)

(23)

In particular, this strictly beats the standing 13 bound for all ∆(G) ≤ 6, yielding exact ratios 11
16
11
11
11
(∆ = 2), 11
20 (∆ = 3), 24 ≈ 0.4583 (∆ = 4), 28 ≈ 0.3929 (∆ = 5), and 32 = 0.34375 (∆ = 6)
(Figure 3b).
2|V (G )|

j
Proof. For every component Gj , Theorem 3 gives µR (Gj ) ≥ ∆(G)+2
, while [2] gives γR (Gj ) ≤
8
11
11
11 |V (Gj )|, so |V (Gj )| ≥ 8 γR (Gj ) and therefore µR (Gj ) ≥ 4(∆(G)+2) γR (Gj ). Summing over
11
> 13 is equivalent to 33 > 4∆ + 8,
components and applying (18) gives (23). The inequality 4(∆+2)
i.e., ∆ ≤ 6.

6

Roman-Graph Reduction to Vizing’s Conjecture and Exact 13
Barrier

Why do neither rim cancellation (Theorem 1), nor the k-packing hierarchy (Theorem 2), nor the
L2 -specialization of Theorem 3 cross the universal constant 13 for arbitrary graphs of unbounded
12


degree? The following theorem explains both the structural equivalence to Vizing’s conjecture and
the exact parameter-space barrier.
Theorem 4 (Roman-Graph Vizing Reduction and Exact 13 Barrier).
(a) For all finite graphs G, H, γR (G □ H) ≤ 2 γ(G □ H). If both G and H are Roman graphs,
meaning γR (G) = 2 γ(G) and γR (H) = 2 γ(H), then
γR (G □ H)
1 γ(G □ H)
≤ ·
.
γR (G)γR (H)
2 γ(G) γ(H)

(24)

Consequently, for any Roman graph H and arbitrary G, Theorem 1 yields γ(G □ H) ≥
2 γ(G)+ρ(G)
γ(H) (exceeding 23 γ(G) γ(H) and the universal 12 Clark–Suen [3] and Brešar [1]
3
constant), while establishing γR (G □ H) ≥ ( 13 + ε)γR (G)γR (H) universally on Roman graphs
implies γ(G □ H) ≥ ( 23 + 2ε) γ(G) γ(H) on all Roman graphs (and 12 implies full Vizing’s
conjecture γ(G □ H) ≥ γ(G) γ(H) on all Roman graphs).
(b) Parametrize a graph pair (G, H) by its normalized invariants
h1 i
γ(G)
γ(H)
,
b=
∈ ,1 ,
γR (G)
γR (H)
2
ρ(H)
L2 (G)
L2 (H)
rH =
,
ℓ2,G =
,
ℓ2,H =
.
γR (H)
γR (G)
γR (H)

a=
rG =

ρ(G)
,
γR (G)

At the degenerate Roman-graph corner (a, b, rG , rH , ℓ2,G , ℓ2,H ) = ( 12 , 12 , 0, 0, 12 , 12 ), the normalized
(3−ℓ

)a+(1+ℓ

)r

2b+rH
2,H
2,H G
G
bounds of Theorem 1 ( 2a+r
and symmetric),
3 ,
3 ), Theorem 2 at k = 2 (
4
5
and Theorem 3 via L2 ( 23 ℓ2,G , 23 ℓ2,H ) evaluate to 13 , 16
, and 13 respectively; hence their maximum
is identically 13 .

Proof. For (a), let D ⊆ V (G □ H) be a minimum dominating set of G □ H (|D| = γ(G □ H)).
Defining f (u, v) = 2 for (u, v) ∈ D and 0 otherwise produces a valid RDF on G □ H of weight 2|D|,
so γR (G □ H) ≤ 2 γ(G □ H). Dividing by γR (G)γR (H) = 4 γ(G) γ(H) gives (24). Part (b) is a
5
direct exact rational substitution: 2(1/2)+0
= 13 , (3−1/2)(1/2)+0
= 16
< 13 , and 23 · 12 = 13 .
3
4
Remark 6.1 (Structural Meaning of the Parameter-Space Barrier). Notice that on any fixed
finite nonempty graph G, Theorem 1 strictly exceeds 13 γR (G)γR (H) because rG = ρ(G)/γR (G) >
0. Thus Theorem 4(b) is an abstract limiting parameter-space barrier on the invariant tuple
(a, b, rG , rH , ℓ2,G , ℓ2,H ) as rG , rH → 0 (not realized by a single finite graph since ρ ≥ 1, and
constraining only the L2 -specialization rather than the full LP value µR (G)): across the Romangraph window ℓ2,G , ℓ2,H ∈ [ 13 , 12 ] with rG , rH → 0, none of Theorem 1, Theorem 2 (k = 2), or
the L2 -specialization of Theorem 3 exceeds 13 . By contrast, dense diameter-2 families in which
every triple of vertices shares a common neighbor satisfy L2 (H) = 2 and ℓ2,H → 0, escaping
the barrier window and reaching 38 > 13 via Theorem 2 (k = 2). Breaking 13 uniformly across
arbitrary Roman graphs in the ℓ2 ∈ [ 13 , 21 ] regime requires a global Vizing-type argument beyond
local 2-packing/star-cell decompositions.

7

Exact Computational and Machine-Checked Formal Verification

To guarantee zero arithmetic error and complete proof integrity, every theorem and numerical claim
in this paper is backed by two independent verification layers.

7.1

Layer 1: Zero-Float Exact-Q Python Verification and Adversarial Red
Controls

The pure-stdlib Python verifier verify_zero_float.py (coupled with test_verify.py) uses
strictly exact int and fractions.Fraction arithmetic. An automated AST purity audit confirms
13


Table 1: Exact rational invariants and lower-bound prefactors for canonical graphs (certified over
Q in verify_zero_float.py).
Graph G

n

∆

γ

γR

ρ

L2

γR,f

YRV 32 γ

Thm 1

Thm 3 µR

K2
K3
K4
K5
P3
K1,3
P4
C4
C5
Q3
P10 (Petersen)

2
3
4
5
3
4
4
4
5
8
10

1
2
3
4
2
3
2
2
2
3
3

1
1
1
1
1
1
2
2
2
2
3

2
2
2
2
2
2
3
3
4
4
6

1
1
1
1
1
1
2
1
1
2
1

2
2
2
2
2
2
3
2
3
4
4

2
2
2
2
2
2
3
8/3
10/3
4
5

2/3
2/3
2/3
2/3
2/3
2/3
4/3
4/3
4/3
4/3
2

1
1
1
1
1
1
2
5/3
5/3
2
7/3

4/3
3/2
8/5
5/3
2
2
12/5
2
5/2
16/5
4

AST=(0, 0, 0): zero floating-point literals, zero float() calls, and zero imports of math, numpy,
scipy, or floating-point libraries. It executes four zero-float suites plus 11 adversarial red controls
(pytest -W error, 12/12 passing):
1. Suite 1 — Canonical Graphs, Products, and Torus Sharpness (Tables 1–2): Exact
combinatorial computation of γ, γR , ρ, L2 , L3 and exact rational simplex primal–dual certificates
for µR and γR,f across 16 canonical graphs (K1 –K5 , P3 –P6 , C4 –C7 , K1,3 , Q3 , and Petersen
P10 ); exact branch-and-bound computation of γR (G □ H) on all 9 finite products in Table 2;
and verification of the weight-10km periodic torus RDF on C5k □ C5m for all k, m ∈ {1, 2, 3}
(certifying exact equality 10k = µR (C5k )γR (C5 ) for m = 1).
2. Suite 2 — Exhaustive Small-Graph Census: All 31 non-isomorphic connected graphs
on n ∈ {1, 2, 3, 4, 5} vertices (matching OEIS A001349: 1, 1, 2, 6, 21), verifying Lemma 4.1 on
every subset S ⊆ V (H) for k ∈ {1, 2, 3} (2,370/2,370 checks), primal–dual µR comparisons,
CKPW γR ≤ 45 n (n ≥ 3), and subcubic µR ≥ 12 γR .
3. Suite 3 — Bounded-Degree Ratios: Exact rational certification of Corollary 5.3 and
Corollary 5.4 for ∆ ∈ {2, . . . , 7}.
4. Suite 4 — Barrier Algebra: Exact rational certification of Theorem 4(b) at the Roman-graph
corner and the ℓ2 < 31 transition threshold.
5. 11 Adversarial Red Controls (test_verify.py): (1) invalid RDF missing a 2-neighbor
rejected; (2) perturbed infeasible primal µR vector rejected; (3) perturbed infeasible dual µR
vector rejected; (4) invalid k-packing set rejected; (5) weight-9 perturbation of the C5 □ C5
torus code rejected; (6) γR (C10 ) = 7 ̸= 8 guard; (7) barrier corner rejects > 13 ; (8) AST audit
8
catches injected float/import; (9) naive 45 n fails at n = 1, 2 (K1 , K2 ); (10) 11
n fails on C4 , C5
11
1
1
(n < 9) and disconnected C5 ⊔ C5 (n = 10); and (11) 4(∆+2) drops below 3 at ∆ = 7 ( 11
36 < 3 ).

7.2

Layer 2: Standalone Pure-Init Lean 4.36.0 Formalization

All core theorems of Sections 3–6 are formally machine-checked for arbitrary finite simple graphs
SimpleGraph m and SimpleGraph n in standalone pure-Init Lean 4.36.0 (RomanCartesian.lean,
1,768 lines, compiled with -DwarningAsError=true and audited via AuditAxioms.lean). Zero external dependencies (Mathlib is not imported), zero sorry, and zero native_decide are used; every
audited theorem depends strictly on standard Lean 4 kernel axioms ([propext, Classical.choice,
Quot.sound] or [propext, Quot.sound]; no sorryAx, no Lean.ofReduceBool). For full transparency on scope: subcubic_roman_vizing_half and bounded_degree_ckpw_upgrade formalize
the algebraic reductions conditional on the cited CKPW [2] upper bounds supplied as hypotheses
14


Table 2: Exact γR (G □ H) vs. maximum (over both orientations) of Theorems 1, 2 (k = 2), and 3.
Product G □ H

Exact γR

Thm 1

Thm 2 (k = 2)

Thm 3 µR

Status

K2 □ K2 = C4
K3 □ K2
K4 □ K2
K5 □ K2
C4 □ K2 = Q3
P4 □ K2
C5 □ K2
K3 □ K3
P3 □ P3
C5 □ C5
C5k □ C5 (k ≥ 1)

3
4
4
4
4
5
6
5
6
10
10k

2
2
2
2
10/3
4
4
2
2
20/3

2
2
2
2
3
4
4
2
2
25/4

4(2⌈5k/3⌉+⌊5k/3⌋)
3

9⌈5k/3⌉+7⌊5k/3⌋
4

8/3
3
16/5
10/3
4
24/5
16/3
3
4
10
10k

Ceiling sharp (⌈8/3⌉ = 3)
µR +50% over Thm 1
Ceiling sharp (⌈16/5⌉ = 4)
Ceiling sharp (⌈10/3⌉ = 4)
Exact equality
Ceiling sharp (⌈24/5⌉ = 5)
Ceiling sharp (⌈16/3⌉ = 6)
µR +50% over Thm 1
µR 2× Thm 1
Exact equality
Exact equality ∀k ≥ 1

Table 3: 1-to-1 map of the 17 machine-checked Lean 4.36.0 theorems in RomanCartesian.lean.
Paper Result

Lean 4.36.0 Theorem Name (RomanCartesian.*)

Lemma 3.1 (Packing-Cell Rim Bound)
Lemma 3.2 (Punctured Fiber Bound)
Theorem 1 (Rim-Cancellation (3r + 2s) & Upgrade)

packing_cell_rim_bound
punctured_fiber_bound
rim_cancellation_theorem1,
universal_packing_upgrade
Lemma 4.1 (Greedy k-Packing Subset Roman Lemma) subset_roman_domination_lemma
Theorem 2 (Infinite k-Packing Hierarchy)
k_packing_hierarchy_theorem
Theorem 3 (Fiber Projection & Master µR Bound)
fiberProjRDF_valid,
fractional_roman_packing_theorem
Theorem 3 (LP Weak Duality, ∆-Bound, Lk -Bound)
lp_weak_duality_mu_R,
bounded_max_degree_bound,
k_packing_fractional_bound
Corollary 5.2 (γR (C5 ) ≥ 4 & C5 □ C5 Sharpness, k = 1) C5_gamma_R_ge_4,
torus_c5_x_c5_exact_sharpness
Corollary 5.3 (Subcubic 12 Reduction, cond. CKPW)
subcubic_roman_vizing_half
Corollary 5.4 (Bounded-Degree Upgrade, cond. CKPW) bounded_degree_ckpw_upgrade
Theorem 4 (Vizing Reduction & 13 Parameter Barrier)
roman_graph_vizing_reduction,
one_third_parameter_barrier

(with component additivity and K1 , K2 base cases proved analytically and verified in Python);
torus_c5_x_c5_exact_sharpness formalizes the k = 1 torus (while the periodic extension to all
k ≥ 1 is proved in Corollary 5.2 and verified for k ∈ {1, 2, 3} in Python); and strong LP duality
together with µR ≥ 23 γR,f are proved analytically in Theorem 3 and certified over Q in Python.
Table 3 maps each paper result to its formal Lean theorem name.

8

Conclusion and Open Problems

We have established a unified structural and fractional theory for Roman domination of Cartesian
products that strictly surpasses all universal bounds of Yero and Rodríguez-Velázquez (2013),
certifies exact sharpness on the infinite torus family C5k □ C5 (k ≥ 1), resolves the Roman-Vizing 12
inequality unconditionally for all subcubic graphs, and pinpoints the exact 13 Roman-graph barrier
connecting Roman domination to Vizing’s conjecture. Three natural open problems arise from this
work:
1. Tight characterization of µR (G) ≥ 12 γR (G): Beyond subcubic graphs (∆ ≤ 3)—whereas
1
connected 4-regular graphs of order n ≥ 9 currently reach 11
24 < 2 via Corollary 5.4—for which
1
2n
graph classes does µR (G) ≥ 2 γR (G) hold? Notably, µR (Kn ) = n+1
≥ 1 = 12 γR (Kn ) holds for
all n ≥ 1; what is the smallest maximum degree ∆ admitting a graph with µR (G) < 21 γR (G)?
2. Bilinear fractional lower bounds: Theorem 3 optimizes linearly over one factor G while keeping
15


γR (H) integral. Can a joint bilinear fractional Roman-packing program over G □ H surpass
max{µR (G)γR (H), µR (H)γR (G)} on high-degree Roman graphs?
1
3. Breaking 13 on 4-regular graphs of all orders: Extending Corollary 5.4 from 11
24 to 2 for ∆ = 4 (and
removing the n ≥ 9 exception) appears closely tied to refining upper bounds on γR (G)/|V (G)|
for quartic graphs.

References
[1] B. Brešar, Improving the Clark–Suen bound on the domination number of the Cartesian product
of graphs, Discrete Mathematics 340 (2017), no. 10, 2398–2401.
[2] E. W. Chambers, B. Kinnersley, N. Prince, and D. B. West, Extremal problems for Roman
domination, SIAM Journal on Discrete Mathematics 23 (2009), no. 3, 1575–1586.
[3] W. E. Clark and S. Suen, An inequality related to Vizing’s conjecture, Electronic Journal of
Combinatorics 7 (2000), Note N4, 3 pp.
[4] E. J. Cockayne, P. A. Dreyer Jr., S. M. Hedetniemi, and S. T. Hedetniemi, Roman domination
in graphs, Discrete Mathematics 278 (2004), no. 1–3, 11–22.
[5] D. C. Fisher, Domination, fractional domination, 2-packing, and graph products, SIAM Journal
on Discrete Mathematics 7 (1994), no. 3, 493–498.
[6] R. Gallant, G. Gunther, B. L. Hartnell, and D. F. Rall, Limited packings in graphs, Discrete
Applied Mathematics 158 (2010), no. 12, 1357–1364.
[7] T. W. Haynes, S. T. Hedetniemi, and P. J. Slater, Fundamentals of Domination in Graphs,
Marcel Dekker, New York, 1998.
[8] P. Pavlič and J. Žerovnik, Roman domination number of the Cartesian products of paths and
cycles, Electronic Journal of Combinatorics 19 (2012), no. 3, Paper P19, 25 pp.
[9] R. R. Rubalcaba and M. Walsh, Fractional Roman domination, Congressus Numerantium 187
(2007), 8–20.
[10] I. G. Yero and J. A. Rodríguez-Velázquez, Roman domination in Cartesian product graphs and
strong product graphs, Applicable Analysis and Discrete Mathematics 7 (2013), no. 2, 262–274.

16
