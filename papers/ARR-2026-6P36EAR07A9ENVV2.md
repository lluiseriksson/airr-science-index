# Antiblocking polar duals and Mahler products of symmetric slices of the bipartite subgraph polytope

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6P36EAR07A9ENVV2/](https://airr.science/papers/ARR-2026-6P36EAR07A9ENVV2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6P36EAR07A9ENVV2/ARR-2026-6P36EAR07A9ENVV2-v1.pdf](https://airr.science/papers/ARR-2026-6P36EAR07A9ENVV2/ARR-2026-6P36EAR07A9ENVV2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6P36EAR07A9ENVV2` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif15c10v2
- **AIRR-RATING-1.4 Screening:** 4.60/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266p36ear07a9envv2.v1](https://n2t.net/ark:/77985/a1arr20266p36ear07a9envv2.v1)

## How to Cite

> Lluis Eriksson (2026). Antiblocking polar duals and Mahler products of symmetric slices of the bipartite subgraph polytope. AIRR.SCIENCE, ARR-2026-6P36EAR07A9ENVV2 (v1). https://airr.science/papers/ARR-2026-6P36EAR07A9ENVV2/

```bibtex
@article{arr_2026_6p36ear07a9envv2,
  author  = {Lluis Eriksson},
  title   = {{Antiblocking polar duals and Mahler products of symmetric slices of the bipartite subgraph polytope}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6P36EAR07A9ENVV2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6P36EAR07A9ENVV2/},
}
```

## Abstract

For a graph G let (G) be the bipartite subgraph polytope and (G) its odd-cycle relaxation. Both are down-closed (antiblocking) polytopes, so each has an antiblocking polar and a Mahler product d!\, _d(P) _d(P^) 1, a scale-invariant quantity that registers missing facets both in P and in P^. We determine these objects exactly on automorphism-invariant slices for five families. (i) (K_4)= (K_4) with 6! _6=400, 6! _6^ =25/8. For K_k+1 under S_k the two-dimensional slices P_k satisfy K_ P_k k-1k-2K_ for an explicit limit body K_ whose polar is bounded by a line and a square-root arc glued C^1; the limit areas are 5/12 and 17/12. We give a closed form for the polar areas and prove, for every k 3, that 2!\, (P_k)<85/72 and 2!\, (P_2m 1)<2!\, (P_2m). (ii) For the circulants C_n(1,2) we prove ^D_n= ^D_n if and only if n 1 4, via a complete description of the cut-count pairs and of the odd-cycle types; for n=4t+1 we prove =6t and exhibit an explicit point of ^D_n beyond x_1+x_2 6t/n, for every t. (iii) For the Petersen graph, x(outer)+2x(spokes)+x(inner) 16 is a facet of in R^15 (fifteen affinely independent tight cuts); on the D_5 slice it removes from ^D_5 a simplex with 3! _3=4/375 and raises the Mahler product from 1253/1125 to 357/320. (iv) Exact slice formulas for wheels, prisms and M\"obius ladders. (v) Exact uniform gaps / _: 1 for P_5,P_9,P_13, 18/17 for P_17, exactly 10/7 for the Hoffman-Singleton graph, and an elementary spectral lower bound (a direct combination of known facts) that is unbounded on Lubotzky-Phillips-Sarnak graphs. All finite computations are reproduced by an exact rational verifier with complete polytope certificates, an independent floating-point test suite, and a Lean~4 file whose scope (finite enumerations and integer lemmas, not the geometric theorems) is stated precisely. SHA-256 digests of all artifacts are listed in Appendix~ app:hashes.

## Full Text

AIRR.SCIENCE · ARR-2026-6P36EAR07A9ENVV2 v1 [Mathematics] 20 Dec 2026

Antiblocking polar duals and Mahler products of
symmetric slices of the bipartite subgraph polytope
Lluis Eriksson
editor@airr.science

December 2026

Abstract
For a graph G let BIP(G) be the bipartite subgraph polytope and OC(G) its odd-cycle relaxation. Both are down-closed (antiblocking) polytopes, so each has an antiblocking polar and
a Mahler product d! Vold (P )Vold (P ◦ ) ≥ 1, a scale-invariant quantity that registers missing facets
both in P and in P ◦ . We determine these objects exactly on automorphism-invariant slices for
five families. (i) BIP(K4 ) = OC(K4 ) with 6!Vol6 = 400, 6!Vol◦6 = 25/8. For Kk+1 under Sk
k−1
K∞ for an explicit limit body K∞ whose
the two-dimensional slices Pk satisfy K∞ ⊆ Pk ⊆ k−2
polar is bounded by a line and a square-root arc glued C 1 ; the limit areas are 5/12 and 17/12.
We give a closed form for the polar areas and prove, for every k ≥ 3, that 2! M(Pk ) < 85/72
and 2! M(P2m±1 ) < 2! M(P2m ). (ii) For the circulants Cn (1, 2) we prove BIPDn = OCDn if and
only if n ̸≡ 1 (mod 4), via a complete description of the cut-count pairs and of the odd-cycle
types; for n = 4t + 1 we prove MaxCut = 6t and exhibit an explicit point of OCDn beyond
x1 + x2 ≤ 6t/n, for every t. (iii) For the Petersen graph, x(outer) + 2x(spokes) + x(inner) ≤ 16 is a
facet of BIP in R15 (fifteen affinely independent tight cuts); on the D5 slice it removes from OCD5
a simplex with 3!Vol3 = 4/375 and raises the Mahler product from 1253/1125 to 357/320. (iv)
Exact slice formulas for wheels, prisms and Möbius ladders. (v) Exact uniform gaps EB/EBOC :
1 for P5 , P9 , P13 , 18/17 for P17 , exactly 10/7 for the Hoffman-Singleton graph, and an elementary
spectral lower bound (a direct combination of known facts) that is unbounded on LubotzkyPhillips-Sarnak graphs. All finite computations are reproduced by an exact rational verifier with
complete polytope certificates, an independent floating-point test suite, and a Lean 4 file whose
scope (finite enumerations and integer lemmas, not the geometric theorems) is stated precisely.
SHA-256 digests of all artifacts are listed in Appendix A.

1

Introduction

Let G = (V, E) be a finite simple graph. An edge set F ⊆ E is bipartite if (V, F ) has no odd
cycle. The bipartite subgraph polytope BIP(G) = conv{χF : F bipartite} ⊆ [0, 1]E and its odd-cycle
relaxation
n
o
P
OC(G) = x ∈ [0, 1]E :
x
≤
|C|
−
1
for
every
odd
cycle
C
(1)
e∈C e
are classical objects of polyhedral combinatorics [3, 16]. A graph is weakly bipartite if BIP(G) =
OC(G); planar graphs are weakly bipartite (Grötschel and Pulleyblank [9]), more generally graphs not
contractible to K5 (Barahona [2]), and Guenin [10] characterised weakly bipartite graphs by excluding
an odd-K5 minor. Maximising 1⊤ x over BIP(G) is Max-Cut; we write EB(G) = |E|−MaxCut(G) for
the minimum number of edges whose deletion makes G bipartite (the edge bipartization or Min-UnCut
problem; not to be confused with Odd Cycle Transversal, which deletes vertices) and EBOC (G) =
|E| − maxx∈OC(G) 1⊤ x for its odd-cycle LP value.
Why Mahler products of slices. Both polytopes are down-closed in RE
≥0 and contain the unit
vectors, so they are full-dimensional antiblocking polytopes in the sense of Fulkerson [7]. For such a
body P ⊆ Rd≥0 its antiblocking polar is P ◦ = {y ≥ 0 : ⟨x, y⟩ ≤ 1 ∀x ∈ P }, and the normalised Mahler
product d! M(P ) := d! Vold (P )Vold (P ◦ ) satisfies d! M(P ) ≥ 1, with equality for instance for boxes
1


(Saint-Raymond [15], stated there for unconditional bodies, which are unions of 2d reflected copies
of antiblocking bodies). The quantity is invariant under positive rescaling of coordinates. When a
relaxation Q is tightened to P ⊊ Q, Vol(P ) decreases while Vol(P ◦ ) increases, so the Mahler product
records whether the missing inequalities remove more primal than polar volume. Full-dimensional
polytopes BIP(G) are out of reach for exact volume computation except for tiny G, so we work with
slices invariant under a group Γ ≤ Aut(G), which have dimension equal to the number of edge orbits.
We do not claim an application of these numbers; our aim is an exact, fully certified description of
a set of small but nontrivial examples, including several proofs for infinite families.
Contributions and positioning. Theorems 1 to 4 are exact slice computations. The new mathematical content is: the closed form and the all-k comparison results for the complete-graph slices
(Theorem 1(b)), the complete description of cut-count pairs and odd-cycle types of Cn (1, 2) that
yields the mod-4 dichotomy for every n (Theorem 2), and the facet of BIP of the Petersen graph
with its slice geometry (Theorem 3). Proposition 1 is not new in substance: it combines the feasibility of the uniform point (g − 1)/g with the eigenvalue bound for Max-Cut of Mohar and Poljak
[13] and Delorme and Poljak [6]. That the odd-cycle relaxation has unbounded integrality gap is
classical: the relation between the cycle (semimetric) bound and Max-Cut was analysed by Poljak
and Tuza [14], and logarithmic gaps of the odd-cycle LP for Min-UnCut on expanders underlie the
approximation literature [8, 1]. We include Proposition 1 only to organise exact small values (Paley
graphs, Hoffman-Singleton) and to give an explicit, correctly cited unbounded family.

2

Preliminaries

Slices. Let Γ ≤ Aut(G) have edge orbits E1 , . . . , Er . Write π(x)i = |Ei |−1 e∈Ei xe (orbit averages,
called densities) and let ι : Rr → RE put the value zi on every edge of Ei . For a Γ-invariant convex
1 P
set P the Reynolds average |Γ|
γ γx equals ι(π(x)) and lies in P , hence
P

P Γ := π(P ) = ι−1 (P ).

(2)

In particular BIP(G)Γ is the down-closure in [0, 1]r of the orbit-density vectors of cuts (every bipartite
P
edge set lies in a cut), and OC(G)Γ is cut out by the inequalities i ai (C)zi ≤ |C| − 1, where
ai (C) = |C ∩ Ei | is the orbit type of an odd cycle C. Both slices are full-dimensional antiblocking
polytopes. All volumes, polars and Mahler products of slices are taken in density coordinates; by
scale invariance the Mahler product does not depend on this normalisation. For planar slices we
report 2Area and 2! M = 2Area(P )Area(P ◦ ).
Lemma 1 (sandwich). Let H ⊆ [0, 1]r be a polytope defined by inequalities each of which is the orbittype inequality of some odd cycle (or a box inequality), and suppose every vertex of H is dominated
by the density vector of a cut. Then BIP(G)Γ = OC(G)Γ = H.
Proof. BIPΓ ⊆ OCΓ ⊆ H by (2), and H ⊆ BIPΓ because BIPΓ is convex and down-closed.
Lemma 2 (odd-cycle averaging). Let g be the odd girth of G and suppose every edge lies in the same
number λ ≥ 1 of odd cycles of length g. Then EBOC (G) = |E|/g.
Proof. The uniform point x ≡ (g − 1)/g lies in OC(G), since an odd cycle C has |C| ≥ g and
P
|C|(g − 1)/g ≤ |C| − 1; so EBOC ≤ |E|/g. Conversely, for x ∈ OC(G) summing e∈C (1 − xe ) ≥ 1
P
over the N = λ|E|/g shortest odd cycles gives λ e (1 − xe ) ≥ N .

3

Complete graphs

Write Kk+1 = K1 ∨ K
and let Sk permute the k clique vertices. The orbits are the k spokes
k
(density a) and the k2 clique edges (density b). Colouring the hub 0 and m clique vertices 1 gives
(a, b) = (m/k, bm ) with bm = 2m(k − m)/(k(k − 1)); since bm = bk−m , the slice is
↓

Pk := BIP(Kk+1 )Sk = conv{(m/k, bm ) : ⌊k/2⌋ ≤ m ≤ k} ∪ {(0, b⌊k/2⌋ )} .
2


Let K∞ = {(a, b) ∈ [0, 1] × [0, 12 ] : b ≤ 2a(1 − a) if a ≥ 21 }.
Theorem 1. (a) BIP(K4 ) = OC(K4 ). It has 41 vertices; its polar has 11 vertices, namely 0, the six
unit vectors and 21 χT for the four triangles T ; and 6!Vol6 (BIP(K4 )) = 400, 6!Vol6 (BIP(K4 )◦ ) =
25/8, 6! M = 125/72. For n ≥ 5, BIP(Kn ) ⊊ OC(Kn ).
2

10h −1
for k = 2h, and
(b) For every k ≥ 3, 2Area(Pk ) = 5(k+1)
for k odd and 6h(2h−1)
6k

1 8(k − 1)
2Area(Pk◦ ) = +
[k even] +
2

k(k + 2)

k−2
X

k 2 (k − 1)
.
m(m + 1)2 (m + 2)
m=⌊k/2⌋

(3)

Moreover K∞ ⊆ Pk ⊆ k−1
k−2 K∞ , so Pk → K∞ in the Hausdorff metric and Area(Pk ) →
5
◦
◦ ) = 17 , 2! M(P ) → 85 . The polar K ◦ is {(u, v) ≥ 0 :
Area(K∞ ) = 12 , Area(Pk ) → Area(K∞
k
∞
12
72
√
v ≤ 2, u ≤ 1 for v ≤ 12 , u ≤ 2 2v − 2v for 12 ≤ v ≤ 2}; the two boundary pieces meet with a
common tangent at (1, 12 ).
85
; and for every m ≥ 2: 2! M(P2m−1 ) < 2! M(P2m ) >
(c) For every k ≥ 3: 2! M(Pk ) < 72
169 83 12727 1469
85
2! M(P2m+1 ). The first values are 10
9 , 144 , 72 , 10800 , 1260 (k = 3, . . . , 7), and 72 − 2! M(Pk )
1
3
−4
−4
equals 24k2 + O(k ) for even k and 4k2 + O(k ) for odd k.
3
(d) For m ≥ 2, EB(K2m−1 )/EBOC (K2m−1 ) = EB(K2m )/EBOC (K2m ) = 3(m−1)
2m−1 , increasing to 2 .

Proof. (a) The odd cycles of K4 are its four triangles, so OC(K4 ) is given by the box and the four
inequalities x(T ) ≤ 2. Exact enumeration of all basic feasible solutions of this system (Section 8)
returns exactly the 41 incidence vectors of bipartite edge sets, hence OC(K4 ) = conv of them =
BIP(K4 ) (this also follows from planarity [9]). The polar is {y ≥ 0 : ⟨v, y⟩ ≤ 1} over the seven
maximal cuts v; enumeration of its basic feasible solutions returns the eleven listed points. The
volumes come from pulling triangulations (212 and 22 simplices) built from the certified vertex-facet
incidences, and agree with an independently
stored regular triangulation (321 simplices). For n ≥ 5,

x ≡ 32 lies in OC(Kn ) but 1⊤ x = 23 n2 > ⌊n2 /4⌋ = MaxCut(Kn ).
k
2a(1−a), so for ⌊k/2⌋ ≤ m ≤
(b) The points (m/k, bm ) lie on the strictly concave parabola b = k−1
k they are all on the boundary, the left part being the horizontal roof b ≤ b⌊k/2⌋ ; summing trapezoids
1
gives the stated areas. The polar vertices are 0, (1, 0), the normals nm = m(m+1)
k(2m+1−k), k(k−1)
2
of the chords from m to m + 1 (⌊k/2⌋ ≤ m ≤ k − 1; nk−1 = (1, 21 )), and for even k the roof
normal (0, 2(k−1)
) (for odd k the roof normal is n(k−1)/2 ). Fanning from the origin, det(nm+1 , nm ) =
k


k2 (k−1)
8(k−1)
, det((1, 0), nk−1 ) = 21 and det(nk/2 , (0, 2(k−1)
, which gives (3).
)) = k(k+2)
k
m(m+1)2 (m+2)
1
K∞ ⊆ Pk . The roof of Pk has height b⌊k/2⌋ > 2 and covers a ≤ 12 (for odd k the chord from
k−1
k+1
m
k
2k to 2k is horizontal). On a chord from am = k to am+1 , m ≥ ⌊k/2⌋, the chord of fk = k−1 f ,
2k
f (a) = 2a(1 − a), equals fk (a) − k−1
(a − am )(am+1 − a), and with a = m+θ
k , θ ∈ [0, 1], the inequality
chord ≥ f is equivalent to m(k − m) − 2mθ + (k − 1)θ2 ≥ 0; this convex quadratic is nonnegative at
m
θ = 0, 1 and has minimum mk(k−1−m)
≥ 0 at θ = k−1
.
k−1
k−1
Pk ⊆ λK∞ , λ = k−2 . λK∞ is down-closed with upper boundary b = λ2 for a ≤ λ2 and b =
k
2a(1 − a/λ) for λ2 ≤ a ≤ λ. For a parabola vertex with a ≥ 12 we need k−1
(1 − a) ≤ 1 − λa ; both
sides are affine in a, the inequality holds at a = 1, and it is an equality at a = 12 for this λ. The roof
k
k−1
satisfies b⌊k/2⌋ ≤ 2(k−1)
≤ 2(k−2)
= λ2 .
◦ ⊆ P ◦ ⊆ K◦ ,
Since antiblocking polarity reverses inclusion and (λK)◦ = λ−1 K ◦ , we get λ−1 K∞
∞
k
◦ : a nonnegative (u, v) is in
so all areas converge without appeal to any continuity theorem. For K∞
the polar iff v ≤ 2 (point (0, 21 )), u + v ≤ 2 (point ( 12 , 21 )) and maxa∈[1/2,1] ua + 2va(1 − a) ≤ 1. The
√
2
u
maximiser is a∗ = 12 + 4v
when u ≤ 2v, with value (u+2v)
, which is ≤ 1 iff u ≤ 2 2v − 2v; otherwise
8v
the maximum is u at a = 1. For v ≤ 12 the binding constraint is u ≤ 1, and u + v ≤ 2 is implied. At
√
p
R
◦ ) = 1 + 2 (2 2v − 2v) dv =
v = 12 the arc has value 1 and derivative 2/v − 2 = 0. Hence Area(K∞
1/2
2

 4√2 3/2
2
R1
15
17
1
5
1
+
− v 2 1/2 = 21 + 14
2
3 v
3 − 4 = 12 , and Area(K∞ ) = 4 + 1/2 2a(1 − a) da = 12 .

3


Pb

1
◦
j=a j 2 −1 telescopes. Hence 2Area(Pk ) is
P
an explicit rational function of k (per parity) minus k 2 (k − 1) bj=a j −2 with a = ⌊k/2⌋ + 1, b = k − 1.

(c) Put j = m + 1 in (3): (j−1)j12 (j+1) = j 21−1 − j12 , and

With
1
1
U (y) = y1 + 2y12 + 6y13 − 30y
5 + 42y 7 ,

1
L(y) = y1 + 2y12 + 6y13 − 30y
5,

one checks L(j) − L(j + 1) ≤ j −2 ≤ U (j) − U (j + 1) for all j ≥ 1: after clearing denominators and
substituting j = 1+s, both differences are rational functions of s whose numerators and denominators
P
have only positive coefficients. Telescoping gives L(a) ≤ j≥a j −2 ≤ U (a), hence two-sided rational
bounds M (k) ≤ 2! M(Pk ) ≤ M (k), separately for even k = 2m and odd k = 2m + 1. The four
85
claims reduce to 72
− M (2m) > 0 (m ≥ 2), 85
72 − M (2m + 1) > 0 (m ≥ 1), M (2m) − M (2m ± 1) > 0
(m ≥ 2). Each is a rational function of m (numerators of degree 18 to 35) which, after the substitution
m = m0 + s with m0 the stated lower limit, has numerator and denominator with coefficients of one
strict common sign; hence it is positive for all real s ≥ 0. These coefficient checks are carried out in
exact rational arithmetic (certificate C13), and the bounds are confirmed to bracket the exact values
for 3 ≤ k ≤ 40 (C01). The asymptotic constants are the leading terms of the series of M and M ,
which agree up to O(k −4 ).
(d) MaxCut(K n ) = maxa a(n − a) = ⌊n2 /4⌋. Every edge of Kn lies in n − 2 ≥ 1 triangles, so
EBOC (Kn ) = 13 n2 by Lemma 2. For n = 2m − 1: EB = (m − 1)2 , EBOC = 31 (m − 1)(2m − 1); for
n = 2m: EB = m(m − 1), EBOC = 13 m(2m − 1). Both ratios equal 3(m−1)
2m−1 .

◦ (area 17/12), whose boundary pieces
Figure 1: Theorem 1. (a) K∞ (area 5/12) and its polar K∞
1
meet tangentially at (1, 2 ). (b) 2! M(Pk ): even k above both odd neighbours, all values below 85/72
(proved for every k).

4

The circulants Cn (1, 2)

Cn (1, 2) (n ≥ 5) has vertex set Zn , step-1 edges {i, i + 1} (density x1 ) and step-2 edges {i, i + 2}
(density x2 ); the dihedral group Dn has these two edge orbits. For a colouring c : Zn → {0, 1} let
c1 , c2 be the numbers of cut step-1 and step-2 edges.
Lemma 3 (cut-count pairs). The set of pairs (c1 , c2 ) realised by colourings of Zn is
Λn = {(0, 0)} ∪ {(c1 , c2 ) ∈ (2Z)2 : 2 ≤ c2 ≤ 2c1 , 2c1 + c2 ≤ 2n} ∪ {(n, 0) : n even}.
Proof. A non-constant colouring splits the cycle 0, 1, . . . , n − 1 into an even number r of maximal
monochromatic runs; let p runs have length 1 and q = r − p length ≥ 2. Then c1 = r. A step-2
edge {i, i + 2} is uncut iff c(i) = c(i + 2), which happens iff i, i + 1, i + 2 lie in one run or i + 1 is a
4


run of length 1 (its two neighbours then carry the same colour). Hence the number of uncut step-2
P
edges is p + L≥2 (L − 2) = p + (n − p) − 2q, i.e. c2 = 2q. Thus (c1 , c2 ) = (p + q, 2q) with p + q even
and p + 2q ≤ n, which is the middle set (or (n, 0) when q = 0, forcing p = n even). Conversely such
(p, q) with q ≥ 1 are realised by choosing p runs of length 1 and q runs of lengths ≥ 2 summing to
n − p.
Lemma 4 (odd-cycle types). Let C be an odd cycle with a1 step-1 and a2 step-2 edges, and write
yi = 1 − xi . Then OC(Cn (1, 2))Dn is the set of x ∈ [0, 1]2 with
2x1 + x2 ≤ 2;

x2 ≤ n−2
(n ≡ 2 mod 4);
n

x1 , x2 ≤ n−1
and x1 + µx2 ≤ µ (n odd),
n

where µ = 2⌈ n−1
4 ⌉. For n ≡ 3 (mod 4) the last inequality is redundant.
Proof. The signed displacement S of C (sum of its steps ±1, ±2) is a multiple of n and S ≡ a1
(mod 2). The inequality of C reads a1 y1 + a2 y2 ≥ 1. If a1 ≥ 2 and a2 ≥ 1 it is implied by the triangle
{i, i + 1, i + 2} (2y1 + y2 ≥ 1). If a2 = 0, C is the outer n-cycle (odd only for odd n). If a1 = 0, C is
a cycle of step-2 edges: for odd n the unique one, of length n; for even n one of two cycles of length
n/2, odd iff n ≡ 2 (mod 4). If a1 = 1, S is odd, so n is odd and |S| ≥ n, i.e. 1 + 2a2 ≥ n, and a2
is even since |C| is odd; so a2 ≥ µ, and a2 = µ is attained by 0, 2, . . . , 2µ closed by one step-1 edge.
For even n, a1 is even, so a1 = 1 does not occur. For n = 4s + 3, µ = 2s + 2 and x1 + µx2 ≤ µ is
n−1
tight at the vertex ( n+1
2n , n ) of the other inequalities and valid at the remaining ones.
Lemma 5 (the corner). For n = 4t + 1, t ≥ 1, the point zt =
6t−2
6t
and zt · (1, 1) = 4t−1
> 4t+1
.

4t−2
2t
4t−1 , 4t−1


lies in OC(Cn (1, 2))Dn

1
Proof. Here y2 = 4t−1
and y1 = (2t − 1)y2 , so the inequality of a cycle reads (2t − 1)a1 + a2 ≥ 4t − 1.
By the proof of Lemma 4 each odd cycle has a1 ≥ 2, a2 ≥ 1 (giving ≥ 2(2t−1)+1), or (a1 , a2 ) = (0, n),
or (n, 0) (giving (2t − 1)(4t + 1) ≥ 4t + 1), or a1 = 1, a2 ≥ 2t; in all cases the inequality holds. Finally
(6t − 2)(4t + 1) − 6t(4t − 1) = 4t − 2 > 0.

Theorem 2. For n ≥ 5, BIP(Cn (1, 2))Dn = OC(Cn (1, 2))Dn if and only if n ̸≡ 1 (mod 4). More
precisely (vertices of the slice Bn := BIPDn and of its polar, omitting 0):
(a) n = 4t: Bn has vertices (1, 0), ( 21 , 1), (0, 1); polar (1, 0), (1, 12 ), (0, 1); 2Area = 2Area◦ = 32 ,
2! M = 89 .
t+1
2t
2t
(b) n = 4t + 2: Bn has vertices (1, 0), ( 2t+1
, 2t+1
), (0, 2t+1
); polar (1, 0), (1, 21 ), (0, 2t+1
2t ); 2Area =
2t(3t+2)
9
1
, 2Area◦ = 3t+1
2t , 2! M = 8 − 8(2t+1)2 .
(2t+1)2
n−1 2
2t+2 n−1
n−1
n
1
n
(c) n = 4t+3: Bn has vertices ( n−1
n , 0), ( n , n ), ( n , n ), (0, n ); polar ( n−1 , 0), (1, 2 ), (0, n−1 );
3(2t−1)
3n
2Area = 8(t+1)(3t+1)
, and 2! M = 98 + 8(4t+3)(2t+1)
, which is 87 at t = 1, 3, 63
, 2Area◦ = 4(2t+1)
55
n2
at t = 2 and strictly decreasing for t ≥ 2.

(d) n = 4t + 1: MaxCut(Cn (1, 2)) = 6t and
Bn = n1 conv{0, (4t, 0), (4t, 2), (2t + 2, 4t − 2), (2t, 4t), (0, 4t)}
n
n n
n
(a pentagon for t = 1, a hexagon for t ≥ 2), with polar vertices ( n−1
, 0), (1, 12 ), ( 6t
, 6t ), (0, n−1
)
2

and 2Area(Bn ) = 24t n+8t−4
. The inequality x1 + x2 ≤ 6t
2
n (which is x(E) ≤ MaxCut restricted to
the slice) is a facet of Bn and is violated by the point zt ∈ OCDn of Lemma 5; hence Bn ⊊ OCDn .
Proof. (a) to (c): by Lemma 4, OCDn is the polygon H whose vertices are listed; by Lemma 1 it
suffices that each vertex is dominated by a cut. The colourings (written as words c(0)c(1) · · · c(n−1))
and their (c1 , c2 ) are: n = 4t: (0011)t 7→ (2t, 4t), (01)2t 7→ (4t, 0); n = 4t + 2: (0011)t 01 7→ (2t + 2, 4t),
(01)2t+1 7→ (n, 0); n = 4t + 3: (0011)t 001 7→ (2t + 2, 4t + 2), (01)2t+1 0 7→ (4t + 2, 2). Each value
follows from c1 = r, c2 = 2q in Lemma 3. The remaining vertices lie on the axes below these points.
The polar vertices are obtained by intersecting consecutive lines ⟨v, y⟩ = 1; the areas follow by the
5


shoelace formula, and the products by multiplication (the identities 9(2t + 1)2 − 4(3t + 2)(3t + 1) = 1
and 24(t + 1)(3t + 1) − 9(4t + 3)(2t + 1) = 6t − 3 are also checked in Lean). For monotonicity in
2t−1
(c): with g(t) = (4t+3)(2t+1)
, (2t − 1)(4t + 7)(2t + 3) − (2t + 1)2 (4t + 3) = 16t2 − 24 > 0 for t ≥ 2, so
g(t + 1) < g(t).
(d) By Lemma 3, every cut has c1 ≤ 4t (c1 even, c1 ≤ n), c2 ≤ 4t (c2 ≤ min(2c1 , 2n − 2c1 ) ≤ n,
even), 2c1 + c2 ≤ 8t + 2, and, writing c1 = 2α, c2 = 2β, 2α + β ≤ 4t + 1 and β ≤ 2α, which force
α + β ≤ 3t (if α + β ≥ 3t + 1 then α ≤ 4t + 1 − (α + β) ≤ t and β ≤ 2α give α + β ≤ 3α ≤ 3t). So
Bn ⊆ n1 Ht with Ht = {0 ≤ c1 , c2 ≤ 4t, c1 +c2 ≤ 6t, 2c1 +c2 ≤ 8t+2}, whose vertices are the six listed
points. These are realised by (01)2t 0 7→ (4t, 2), (0011)t−1 00101 7→ (2t + 2, 4t − 2), (0011)t 1 7→ (2t, 4t)
(plus axis points), so Bn = n1 Ht and MaxCut = 6t. The edge from (2t + 2, 4t − 2) to (2t, 4t) lies on
c1 + c2 = 6t. Lemma 5 completes the proof.
All colourings above were also checked mechanically for every n ≤ 602, and the whole statement
for 5 ≤ n ≤ 16 by exhaustive enumeration of colourings and of odd cycles (n ≤ 13); see Section 8.

Figure 2: Theorem 2. (a) n = 9: OCD9 has the vertex z2 = ( 47 , 67 ), which the facet x1 + x2 ≤ 43 of
BIPD9 removes. (b) 2! M(BIP(Cn (1, 2))Dn ) for 5 ≤ n ≤ 16 by residue of n modulo 4.

5

The Petersen graph

Label the Petersen graph with outer cycle 0, . . . , 4, spokes {i, 5 + i} and inner pentagram {5 + i, 5 +
(i + 2)} (indices mod 5). The rotation i 7→ i + 1 and the reflection i 7→ −i generate a group D5
with three edge orbits; let r, s, t be the densities of outer, spoke and inner edges. For a colouring let
cout , cspk , cinn be the numbers of cut edges in the three orbits.
Theorem 3. (a) The inequality x(outer) + 2x(spokes) + x(inner) ≤ 16 is valid for BIP of the
Petersen graph and defines a facet of it in R15 . It is tight exactly at fifteen cuts, five each of
orbit types (cout , cspk , cinn ) = (4, 4, 4), (4, 5, 2), (2, 5, 4), and these fifteen incidence vectors are
affinely independent. It is the inequality obtained from the K5 inequality x(E(K5 )) ≤ 6 by uncontracting the five spokes (each spoke receives coefficient 2, the right-hand side increases by
2 · 5).
(b) The odd cycles are the 12 pentagons, of orbit types (5, 0, 0), (0, 0, 5) and five each of (2, 2, 1),
(1, 2, 2), and the 20 nonagons, of types (4, 2, 3), (3, 4, 2), (3, 2, 4), (2, 4, 3); there are no cycles
of length 7. The slice is
OCD5 = {0 ≤ s ≤ 1, 0 ≤ r, t ≤ 54 , 2r + 2s + t ≤ 4, r + 2s + 2t ≤ 4}
(the nonagon inequalities are redundant), with 11 vertices, among them ( 32 , 1, 23 ).
6


(c) BIPD5 = {0 ≤ s ≤ 1, 0 ≤ r, t ≤ 45 , r + 2s + t ≤ 16
5 }, with 10 vertices; it is obtained from
D5
2
2
2
4
4
OC by removing the simplex conv{( 3 , 1, 3 ), ( 5 , 1, 5 ), ( 45 , 1, 25 ), ( 45 , 45 , 45 )}, of 3!Vol3 = 375
. The
2
2
50
point ( 3 , 1, 3 ) has 5r + 10s + 5t = 3 , so the ratio of the right-hand side to the maximum of the
left-hand side over OCD5 is 24
25 . Exactly:
3!Vol3 (OCD5 ) = 1432
375 ,

3!Vol3 ((OCD5 )◦ ) = 47 ,

3! M(OCD5 ) = 1253
1125 ,

3!Vol3 (BIPD5 ) = 476
125 ,

225
3!Vol3 ((BIPD5 )◦ ) = 128
,

3! M(BIPD5 ) = 357
320 ,

5 5 5
the polars having vertices 0, 54 er , es , 54 et , ( 41 , 12 , 12 ), ( 12 , 21 , 14 ) and 0, 54 er , es , 54 et , ( 16
, 8 , 16 ) respectively.

(d) For uniform weights MaxCut = 12 and EB = EBOC = 3.
Proof. (a) Validity. Every bipartite edge set lies in a cut and the coefficients are nonnegative, so it
suffices to show cout + 2cspk + cinn ≤ 16 for every colouring c. The outer and inner 5-cycles are odd,
so cout , cinn ∈ {0, 2, 4}. If cspk ≤ 4 the left side is at most 4 + 8 + 4. If cspk = 5, then c(5 + i) = 1 − c(i)
for all i, so an inner edge {5 + i, 5 + i + 2} is cut iff c(i) ̸= c(i + 2): cinn counts the changes of c
along the pentagram order 0, 2, 4, 1, 3. If cout = 4, then up to rotation and reflection c = 00101 on
0, . . . , 4, which reads 0, 1, 1, 0, 0 along 0, 2, 4, 1, 3, so cinn = 2. Hence (cout , cinn ) = (4, 4) is impossible
and cout + cinn ≤ 6, giving at most 6 + 10. (The same statement is verified over all 1024 colourings in
Lean.) Facet. Enumerating all 215 edge sets, the bipartite ones attaining 16 are exactly the fifteen
cuts listed; the 15 × 16 matrix of their incidence vectors augmented by a column of ones has rank 15
over Q. Since BIP is full-dimensional in R15 , the tight face has dimension 14.
(b) By exhaustive cycle enumeration (cycle lengths 5, 6, 8, 9; this is consistent with the well-known
fact that the Petersen graph has no 7-cycle and is not Hamiltonian). By (2) the slice is cut out by
the type inequalities a · (r, s, t) ≤ |C| − 1 and the box; exact vertex enumeration shows that the eleven
vertices satisfy the nonagon inequalities, which are therefore redundant.
(c) Let H be the stated polytope. Its ten vertices (listed in certificate C05) are orbit averages of
bipartite edge sets found in the enumeration; e.g. ( 54 , 45 , 45 ), ( 45 , 1, 25 ), ( 25 , 1, 45 ) are the three tight cut
types. Conversely every orbit point of a bipartite edge set satisfies H: the box because cout , cinn ≤ 4,
D5
and r + 2s + t ≤ 16
= H. The pentagon inequalities hold on H: r + 2s + 2t ≤
5 by (a). Hence BIP
D5
16
2
2
violating r + 2s + t ≤ 16
5 + t ≤ 4. The only vertex of OC
5 is ( 3 , 1, 3 ), whose three neighbours on
D5
36
OC cut the hyperplane in the three listed points, giving the simplex; its volume is 16 | det | = 61 · 3375
.
Polars and volumes are computed with the complete certificate of Section 8.
(d) The cut of type (4, 4, 4) has 12 edges. Each of the 12 pentagons contains an uncut edge and
each edge lies in 4 pentagons, so every cut leaves at least 3 edges uncut and MaxCut = 12. Every
edge lies in exactly 4 pentagons, so EBOC = 15/5 = 3 by Lemma 2.
Remark 1. For the record, exhaustive enumeration finds 24,227 bipartite edge sets among the 215 ;
this count is not used in any proof and is reproduced independently by a breadth-first two-colouring
routine and by networkx.

6

Wheels, prisms and Möbius ladders

The wheel Wk (rim Ck plus a hub) has edge orbits rim (density r) and spokes (s) under Dk . The
prism Yk = Ck □K2 has edge orbits rims (r, 2k edges) and rungs (g, k edges) under Dk × Z2 . The
Möbius ladder M2k (cycle 0, . . . , 2k − 1 plus rungs {i, i + k}) has edge orbits rim (r, 2k edges) and
rungs (g, k edges) under D2k .
Theorem 4. Let k ≥ 3. All slices below equal the corresponding OC slices.
(a) Wk , k even: vertices (1, 0), (1, 21 ), (0, 1); polar (1, 0), ( 12 , 1), (0, 1); 2Area = 2Area◦ = 23 , 2! M =
9
2m
2m m+1
k
1
8 . Wk , k = 2m + 1: vertices ( k , 0), ( k , k ), (0, 1); polar ( 2m , 0), ( 2 , 1), (0, 1); 2Area =
2m(3m+2)
9
1
, 2Area◦ = 3m+1
2m , 2! M = 8 − 8k2 .
k2
7


(b) k even: Yk is bipartite ([0, 1]2 , 2! M = 1); BIP(M2k )D2k = {kr + g ≤ k} ∩ [0, 1]2 with vertices
◦
1
2k−1
k+1
k−1
(1, 0), ( k−1
k , 1), (0, 1), polar (1, 0), (1, k ), (0, 1), 2Area = k , 2Area = k , 2! M = 1 + 2k2 . k
2(k−1)
,
odd: M2k is bipartite; BIP(Yk )Dk ×Z2 = [0, k−1
k ] × [0, 1], a box, so 2! M = 1 (its 2Area is
k
i.e. k2 less than that of [0, 1]2 ).
Proof. We classify odd cycles by type and apply Lemma 1. Write y = 1 − x.
(a) A cycle of Wk is the rim (k rim edges) or consists of two spokes and a rim path with ℓ
edges, 1 ≤ ℓ ≤ k − 1, odd iff ℓ is odd. The inequality ℓyr + 2ys ≥ 1 is implied by the triangle
(ℓ = 1): r + 2s ≤ 2. The rim gives r ≤ k−1
k for odd k. Witnesses (hub coloured 0, rim colouring
c(0) · · · c(k − 1)): for even k, (01)k/2 cuts all rim edges and k/2 spokes, giving (1, 12 ), and 1k gives
m+1
(0, 1); for k = 2m + 1, 1(01)m cuts 2m rim edges and m + 1 spokes, giving ( 2m
k , k ). The polar
vertices are the intersections of consecutive lines ⟨v, y⟩ = 1; for odd k, 2mu + (m + 1)v = k and v = 1
meet at u = k−m−1
= 21 . Shoelace gives the areas.
2m
(b) Project a cycle of Yk or M2k to the rim cycle and let S be the signed displacement of its rim
steps (a rim edges, b rungs), a multiple of k (prism) or of 2k after adding bk (Möbius). Prism: b
is even, so an odd cycle has a odd, hence S ̸= 0, |S| ≥ k and a ≥ k; its inequality ayr + byg ≥ 1
is implied by the rim inequality kyr ≥ 1 (k odd). Möbius: S + bk ≡ 0 (mod 2k); for k odd this
forces a ≡ b (mod 2) (all cycles even); for k even it forces a even, so odd cycles have b odd, S ≡ k
(mod 2k), a ≥ k, and ayr + byg ≥ kyr + yg ≥ 1 is implied by the half-twist (k + 1)-cycle inequality
kr + g ≤ k. Witnesses: for the prism (k odd), colour the first rim (01)(k−1)/2 0 and the second
rim complementarily: 2k − 2 rim edges and all rungs are cut, giving ( k−1
k , 1). For M2k (k even),
c(i) = i mod 2 and c(i+k) = 1−c(i) for 0 ≤ i < k cuts 2k −2 rim edges and all rungs, giving ( k−1
k , 1);
the alternating colouring of the 2k-cycle gives (1, 0). The polar and areas follow as before.
Remark 2. Wheels and prisms are planar, hence weakly bipartite [9]; we do not use this. We make
no claim about weak bipartiteness of M2k for even k: for k ≥ 5 these graphs have K5 minors, so
Barahona’s theorem does not apply, and Theorem 4(b) concerns only the slice, which we proved
directly.

7

Uniform gaps and a spectral bound

Proposition 1 (combination of known bounds). Let G be a non-bipartite d-regular graph on n
vertices with odd girth g and least adjacency eigenvalue λmin . Then EB(G) ≥ n4 (d + λmin ) [13, 6],
EBOC (G) ≤ |E|
g (Lemma 2), and therefore
EB(G)
g
λmin 
≥
1+
.
EBOC (G)
2
d
Proof. For s ∈ {±1}V the number of uncut edges is 41
Divide by |E|/g = nd/(2g).

(4)

nd
1 ⊤
nd
n
uv∈E (1 + su sv ) = 4 + 4 s As ≥ 4 + 4 λmin .

P

Corollary 1. (a) Paley graphs Pq , q ≡ 1√ (mod 4) a prime power: Pq is strongly regular with
1+ q
A2 + A = q−1
4 (I + J) and λmin = − 2 . For q ≥ 9 the odd girth is 3 and every edge lies in
q−5
4 ≥ 1 triangles, so EBOC (Pq ) = |E|/3 exactly; together with MaxCut ≥ |E|/2,
√
3(q − 2 − q)
EB(Pq )
3
≤
≤ ,
2(q − 1)
EBOC (Pq )
2
so the ratio tends to 32 . The lower bound exceeds 1 iff (q −4)2 > 9q, i.e. (among admissible q) iff
q ≥ 17. Exhaustive Max-Cut gives the exact values: ratio 1 for P5 = C5 (EB = EBOC = 1), for
P9 = K3 □K3 (MaxCut = 12, EB = EBOC = 6) and for P13 (MaxCut = 26, EB = EBOC = 13),
68
and ratio 18
17 for P17 (MaxCut = 44, EB = 24, EBOC = 3 ). Thus P17 is the first Paley graph
with ratio > 1, and it is also
the first q at which (4) certifies a ratio > 1; for P17 , rounding the
√
17)
spectral bound EB ≥ 17(15−
≈ 23.1 up to an integer already gives the exact value 24.
8

8


(b) Hoffman-Singleton graph (n = 50, d = 7, g = 5, λmin = −3) [11]: MaxCut = 125, EB = 50,
175
3·50
EBOC = 35, ratio exactly 10
7 . Indeed MaxCut ≤ 2 + 4 = 125 by the proof of Proposition 1,
and in Robertson’s model (five pentagons and five pentagrams) the cut separating pentagon
vertices from pentagram vertices has 125 edges; the graph is triangle-free with odd girth 5 and
every edge lies in exactly 36 pentagons, so EBOC = 175/5 by Lemma 2.
(c) An unbounded family. Let p ̸= q be primes ≡ 1 (mod 4) with pq = 1. The Lubotzky-Phillips√
Sarnak graph X p,q is (p + 1)-regular, non-bipartite, Ramanujan (|λ| ≤ 2 p for every eigenvalue
λ ̸= p +1) and has girth at least 2 logp q [12, 5]. Since the odd girth is at least the girth, (4) gives


√
2 p

√

EB/EBOC ≥ (logp q) 1 − p+1 → ∞ as q → ∞ with p fixed (e.g. p = 5: slope 1 − 35 ≈ 0.255).
√

Note 1 − 2 dd−1 > 0 for every d ≥ 3, but non-bipartite Ramanujan families of growing girth are
known only for special degrees; we use only d = p + 1 as above.
6
9
The exact uniform ratios obtained are 1 (K4 , Petersen, P5 , P9 , P13 ) < 18
17 (P17 ) < 5 (K5 , K6 ) < 7
3
(K7 , K8 ) < 10
7 (Hoffman-Singleton) < 2 (supremum over Kn and Pq ).
Proof. (a) The strongly regular identity is checked exactly for q = 5, 9, 13, 17, 29 (for q = 9 over
q−5 q−1
F9 = F3 [i]); in general Pq is srg(q, q−1
2 , 4 , 4 ). The values of EBOC follow from Lemma 2 (P5 is a
√
3(q−2− q)

5-cycle), MaxCut by exhaustive enumeration of 2q−1 colourings. The threshold: 2(q−1) > 1 ⇐⇒
√
q − 4 > 3 q ⇐⇒ (q − 16)(q − 1) > 0 for q > 4. (b) The adjacency matrix of Robertson’s model
satisfies A2 + A − 6I = J exactly, so N = 5A + 15I − J satisfies N 2 = 25N , hence N ⪰ 0 and
s⊤ (A + 3I)s = 15 s⊤ N s + 51 (1⊤ s)2 ≥ 0 for all s; this is the bound λmin ≥ −3 used. (c) is a direct
substitution.

Figure 3: (a) Exact uniform ratios EB/EBOC (Theorem 1(d), Theorem 3(d), Corollary 1). (b) Mahler
products of the slices of Theorems 3 and 4.

8

Verification protocol and scope

The reproducibility bundle accompanying the manuscript contains the verifier, certificates, tests and
Lean source listed with their SHA-256 digests in Appendix A. The proofs above are complete as
written except where they explicitly invoke a finite computation; those computations are performed
in three independent ways.
Exact rational verifier. src/verify_zero_float.py uses only the Python standard library and
fractions.Fraction; a static audit (src/ast_audit.py) confirms that it contains no floating-point
literal, no / or ** operator and no numeric library import. It writes thirteen JSON certificates and
9


a manifest recording their digests and the digests of its inputs. For every polytope P ⊆ Rd≥0 whose
volume or polar is claimed (the 6-dimensional BIP(K4 ) and the 3-dimensional Petersen slices) the
certificate is complete:
(i) V = H. From the inequality system H (box and odd-cycle type inequalities, plus the facet
for BIPD5 ) all basic feasible solutions are enumerated exactly; this is the full vertex set of the
H-polytope. It is checked to coincide with (for K4 ), or to be contained in (for Petersen), the set
of realised points, and all realised points are checked to satisfy H. Hence P = conv(V ) = H.
(ii) Polar. Since P is down-closed, P ◦ = {y ≥ 0 : ⟨v, y⟩ ≤ 1 for maximal v ∈ V }. Its vertex set
is again obtained by exact enumeration of basic feasible solutions. This proves both inclusions
P ◦ = conv(W ), not merely conv(W ) ⊆ P ◦ .
(iii) Volume. From the certified vertex-facet incidences the verifier builds a pulling triangulation
[4]: each face is coned from its smallest-index vertex over those of its facets (computed as the
maximal proper intersections with facets of P of the right dimension, checked by exact rank)
that avoid that vertex. This is a triangulation of P by construction, so d!Vold (P ) is the sum
of the absolute values of exact determinants. The regular triangulations stored in data/ from
the first version of this work are kept only as a redundant cross-check (certificate C10): their
simplices are nondegenerate, adjacent simplices lie on opposite sides of shared ridges with a
consistent lifting, and their volumes agree with the pulling volumes.
Planar slices are handled by an exact monotone-chain convex hull and, for polars and H-polygons,
enumeration of all pairwise line intersections. The verifier also performs: exhaustive enumeration of
colourings and of odd cycle types for Cn (1, 2) (n ≤ 16, resp. n ≤ 13), wheels (k ≤ 9), prisms and
Möbius ladders (k ≤ 7), and the closed-form polygons and Mahler products of Theorem 4 for k ≤ 100;
the witness colourings of Theorem 2 for all n ≤ 602; the Petersen enumeration, tight-cut rank and
cycle census; the Paley and Hoffman-Singleton identities and cuts; the closed forms (3) against exact
hulls for k ≤ 40 together with the inclusions K∞ ⊆ Pk ⊆ λk K∞ ; and the polynomial positivity
certificates for Theorem 1(c), implemented with exact univariate rational-function arithmetic. The
full run takes about three seconds.
Independent floating-point tests. tests/test_adversarial.py (83 tests, run with pytest
-W error) recomputes the claims with SciPy convex hulls and halfspace intersections, HiGHS linear
programs, numerical quadrature, NumPy eigenvalues and ranks, and networkx graph constructions
and cycle enumeration, sharing no code with the exact verifier.
Lean 4 (scope). lean/EqPuzzleBipartite.lean is checked with Lean 4.36.0 using only the core
library (no Mathlib), with warnings treated as errors and a fresh leanchecker replay; #print
axioms reports only propext and Quot.sound (or no axioms) for all 43 theorems, and no sorryAx,
Classical.choice or Lean.ofReduceBool. Lean core has no polytopes, volumes, limits or spectra,
so none of Theorems 1 to 4 is formalised as a geometric statement. The file certifies exactly: (A)
finite statements by kernel evaluation (decide +kernel): the inequality of Theorem 3(a) together
with the impossibility of (cout , cspk , cinn ) = (4, 5, 4) for all 1024 colourings, the tight cut types, and
for C5 , C9 , C13 (1, 2) the necessary conditions of Lemma 3 and c1 + c2 ≤ 6t for all colourings, with
witnesses attaining 6t; (B) integer lemmas quantified over all parameters: the integer program in
the proof of Theorem 2(d), the case analysis of Lemma 5 for every t ≥ 1, and the feasibility of the
uniform point in Lemma 2; (C) the cross-multiplied rational identities and inequalities behind the
stated areas, Mahler products and ratios.

9

Summary

Table 1 collects the main values. Natural next steps are the circulants Cn (1, 2, 3), for which the runlength argument of Lemma 3 should extend to a description of cut-count triples, and the generalised
10


Table 1: Principal exact values (d!Vold , polar, d! M; densities as coordinates).
Polytope

d

d!Vold

d!Vol◦d

BIP(K4 )
6
400
25/8
K∞ (limit of Sk slices of Kk+1 ) 2
5/6
17/6
BIP(C4t (1, 2))Dn
2
3/2
3/2
BIP(C11 (1, 2))D11
2 168/121 33/20
BIP(C9 (1, 2))D9
2
4/3
57/32
OC(Petersen)D5
3 1432/375
7/4
BIP(Petersen)D5
3 476/125 225/128
3m+1
BIP(W2m+1 )D2m+1
2 2m(3m+2)
2m
(2m+1)2
D2k
2k−1
k+1
BIP(M2k )
, k even
2
k
k
2(k−1)
k
BIP(Yk )Dk ×Z2 , k odd
2
k
k−1

d! M

BIP = OC?

125/72
yes
85/72
no (k ≥ 4)
9/8
yes
63/55
yes
19/16
no
1253/1125 (relaxation)
357/320
no
9
1
yes
− 8(2m+1)
2
8
yes
1 + k−1
2k2
1
yes

Petersen graphs GP (2m + 1, 2), where the spoke-lifting of the K5 inequality in Theorem 3(a) has
natural analogues.

References
√
[1] A. Agarwal, M. Charikar, K. Makarychev and Y. Makarychev, O( log n) approximation algorithms for Min UnCut, Min 2CNF Deletion, and directed cut problems, Proceedings of the 37th
ACM Symposium on Theory of Computing (STOC), 2005, pp. 573 to 581.
[2] F. Barahona, The max-cut problem on graphs not contractible to K5 , Operations Research Letters
2 (1983), no. 3, pp. 107 to 111.
[3] F. Barahona, M. Grötschel and A. R. Mahjoub, Facets of the bipartite subgraph polytope, Mathematics of Operations Research 10 (1985), no. 2, pp. 340 to 358.
[4] J. A. De Loera, J. Rambau and F. Santos, Triangulations: Structures for Algorithms and Applications, Algorithms and Computation in Mathematics, Vol. 25, Springer, Berlin, 2010.
[5] G. Davidoff, P. Sarnak and A. Valette, Elementary Number Theory, Group Theory, and Ramanujan Graphs, London Mathematical Society Student Texts 55, Cambridge University Press,
2003.
[6] C. Delorme and S. Poljak, Laplacian eigenvalues and the maximum cut problem, Mathematical
Programming 62 (1993), no. 3, pp. 557 to 574.
[7] D. R. Fulkerson, Blocking and anti-blocking pairs of polyhedra, Mathematical Programming 1
(1971), no. 1, pp. 168 to 194.
[8] N. Garg, V. V. Vazirani and M. Yannakakis, Approximate max-flow min-(multi)cut theorems
and their applications, SIAM Journal on Computing 25 (1996), no. 2, pp. 235 to 251.
[9] M. Grötschel and W. R. Pulleyblank, Weakly bipartite graphs and the max-cut problem, Operations Research Letters 1 (1981), no. 1, pp. 23 to 27.
[10] B. Guenin, A characterization of weakly bipartite graphs, Journal of Combinatorial Theory, Series
B 83 (2001), no. 1, pp. 112 to 168.
[11] A. J. Hoffman and R. R. Singleton, On Moore graphs with diameters 2 and 3, IBM Journal of
Research and Development 4 (1960), no. 5, pp. 497 to 504.
[12] A. Lubotzky, R. Phillips and P. Sarnak, Ramanujan graphs, Combinatorica 8 (1988), no. 3,
pp. 261 to 277.

11


[13] B. Mohar and S. Poljak, Eigenvalues and the max-cut problem, Czechoslovak Mathematical
Journal 40 (1990), no. 2, pp. 343 to 352.
[14] S. Poljak and Zs. Tuza, The expected relative error of the polyhedral approximation of the max-cut
problem, Operations Research Letters 16 (1994), no. 4, pp. 191 to 198.
[15] J. Saint-Raymond, Sur le volume des corps convexes symétriques, Séminaire d’Initiation à
l’Analyse, Université Paris VI, 1980/81, Exp. 11.
[16] A. Schrijver, Combinatorial Optimization: Polyhedra and Efficiency, Algorithms and Combinatorics, Vol. 24, Springer, Berlin, 2003.

A

Artifact digests

SHA-256 digests of the files of the reproducibility bundle (the manuscript source itself excluded).
The certificate manifest additionally records the digests of the verifier and its input data.
File

SHA-256

certificates/C01.json
certificates/C02.json
certificates/C03.json
certificates/C04.json
certificates/C05.json
certificates/C06.json
certificates/C07.json
certificates/C08.json
certificates/C09.json
certificates/C10.json
certificates/C11.json
certificates/C12.json
certificates/C13.json
certificates/MANIFEST.json
data/triangulations_3d_6d_bip.json
src/verify_zero_float.py
src/ast_audit.py
src/generate_figures.py
src/make_artifact_table.py
tests/test_adversarial.py
lean/EqPuzzleBipartite.lean
lean/AuditAxioms.lean
lean/lakefile.toml
lean/lean-toolchain
run_gates.sh
build_pdf.sh

e51d35e1a14bf9ebce4fb7a7b946518cd98ac9ea676835e1415777297e0481fa
0ddf183de7286b9903a497e283449678e60750a830f6c014af312a7dcdb5027d
326b99bb63c135aa210afcc47ca28d9111dbd7d95f3794c7cb601f5e6f7aecf7
d45a4be1f7a47ec2a18db6d58e5abe099cf8dcb9e979bab33c6abffd55c84f40
2a929599d67b514c16f0a6dc08d678e9de095c193b32379dbf6be0f5a8abfae2
df663252e14ba89581c606665d7763316ad916114137c88b33db7dcb59715151
3ce1073a4da99824c5ba62764836b6c64c10b832603a3ddcf30dc1b74c1591c2
7e92e7009ce548e1ec9f3573535ce6145d7dd45e5d3465338382902042cdc0b6
fd0e3e19bb09e146ca254467488c5d68ab8f2894bd0ce0afcebf26a031a6cfdc
af4911c0746c5fa98a8931e6f64a5efc19837855a9dfe9e9c00bf574e5df248e
282b5c8df24023cf86fa755f701a3a7d94c9e48b842b693b78d8688497c487f7
d9e8f6e47b739476e295a67c5b2c210263412ec41fd04c71a5526944b606fe96
ae4a4498439c5e5ad97bf2965a5976cbd6af03504d8008c8e0fd364d6afe16ce
be1dd8c1ad231f31ef4c941af5200dbbc4b0d5c6f9c1b421048df917521489e4
1587317d9c03a84d8dce04b5b3bc2626e5b70a52b16b563d00804eb94211fd72
ef560af99f869b48908413f3bea9b88da20cdf71d109aac8d826f205f55cc2e1
a337e5cb333c50a3b6818eb42f8cf049584af523b9328f26edf8f66d4579a936
429997f89a286e2ef468bc0a330484ae0274cf93b8b03ea235831c009af1499e
d619586766f4dd78fc50bd7455db591410cd24283247f2c597cbec78b7a1f5ed
74c877e5aa47d167a91a45891ef7c15c723e66dfd674883f81367ea7dc9bf10d
7603becf72d24486a534264949fa8e5c16c49e96d1ead0e94a7c6d48ff31b8cd
28c4c2527a580e316acdcd2e9363160c1d85c20d10cd6430c222b14977725387
f352f125c41389b754814c19a56b6a8258acfd7d901959b3e15fb694305d9b4a
582a63f8f9c5128067b688778c1051cf1464c3ca9d57b9325025c051c29b774a
4a45e209179c2905e89c4ee1d64105d35e70743256c048b711f2d7a924bc332c
4645a412d247954fa552af17dd8784f4eddabd82a906ec47e5f4367e2d662158

12
