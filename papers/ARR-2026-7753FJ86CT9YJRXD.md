# Graphs whose Randić index equals their radius

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7753FJ86CT9YJRXD/](https://airr.science/papers/ARR-2026-7753FJ86CT9YJRXD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7753FJ86CT9YJRXD/ARR-2026-7753FJ86CT9YJRXD-v2.pdf](https://airr.science/papers/ARR-2026-7753FJ86CT9YJRXD/ARR-2026-7753FJ86CT9YJRXD-v2.pdf)
- **AIRR Identifier:** `ARR-2026-7753FJ86CT9YJRXD` (`v2`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Gonzalo Ruiz Utrilla
- **Subjects:** Graph theory
- **Keywords:** Randic index, graph radius, Fajtlowicz conjecture, Graffiti conjecture, extremal graph theory, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.57/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267753fj86ct9yjrxd.v2](https://n2t.net/ark:/77985/a1arr20267753fj86ct9yjrxd.v2)

## How to Cite

> Gonzalo Ruiz Utrilla (2026). Graphs whose Randić index equals their radius. AIRR.SCIENCE, ARR-2026-7753FJ86CT9YJRXD (v2). https://airr.science/papers/ARR-2026-7753FJ86CT9YJRXD/

```bibtex
@article{arr_2026_7753fj86ct9yjrxd,
  author  = {Gonzalo Ruiz Utrilla},
  title   = {{Graphs whose Randić index equals their radius}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7753FJ86CT9YJRXD (v2)},
  url     = {https://airr.science/papers/ARR-2026-7753FJ86CT9YJRXD/},
}
```

## Abstract

Ilić recently proved that R(G) ≥ rad(G) for every connected graph G other than the even paths P_{2s}, s ≥ 2, where R is the Randić index, and asked for a classification of the graphs attaining equality; the expected answer is K₁, P₂ and the even cycles. We show that every further equality graph, if one exists, must contain a leaf, all its bridges must be pendant edges, all its degrees must be perfect squares, no two leaves can share a neighbour, and deleting its leaves leaves a bridgeless core F of minimum degree at least 3 with rad(F) = rad(G) − 1 and rad(F) < R(F) < rad(F) + 1. Combining this structure with a summed edge-deletion inequality and a distance-three packing argument, we show that no such graph exists. Hence, assuming Ilić's theorem, R(G) = rad(G) holds exactly for K₁, P₂ and the even cycles.

## Full Text

GRAPHS WHOSE RANDIĆ INDEX EQUALS THEIR
RADIUS
GONZALO RUIZ UTRILLA
Abstract. Ilić recently proved that R(G) ≥ rad(G) for every connected graph G other than the even paths P2s , s ≥ 2, where R is
the Randić index, and asked for a classification of the graphs attaining equality; the expected answer is K1 , P2 and the even cycles. We
show that every further equality graph, if one exists, must contain a
leaf, all its bridges must be pendant edges, all its degrees must be
perfect squares, no two leaves can share a neighbour, and deleting its
leaves leaves a bridgeless core F of minimum degree at least 3 with
rad(F ) = rad(G) − 1 and rad(F ) < R(F ) < rad(F ) + 1. Combining this
structure with a summed edge-deletion inequality and a distance-three
packing argument, we show that no such graph exists. Hence, assuming
Ilić’s theorem, R(G) = rad(G) holds exactly for K1 , P2 and the even
cycles.

1. Introduction
P
For a graph G with degrees dv , the Randić index is R(G) = uv∈E(G) (du dv )−1/2 .
Fajtlowicz (Graffiti) conjectured R(G) ≥ rad(G) − 1, and Caporossi and
Hansen [2] conjectured the stronger R(G) ≥ rad(G) for all connected graphs
other than the even paths. Partial results were obtained earlier, for instance
for graphs of maximum degree at most 4 [5] and for trees and graphs of
small cyclomatic number [4]. Ilić [3] proved the full conjecture, using among
other tools the diameter bound of [6]:
Theorem 1 (Ilić). If G is connected√and G ̸= P2s for s ≥ 2, then R(G) ≥
rad(G). Moreover R(P2s ) = s − 23 + 2 for s ≥ 2.
Equality holds for K1 , P2 and C2k (k ≥ 2). Ilić reports that exhaustive
search through order eight finds no other equality graph and leaves the
classification open. We confirmed by exhaustive search (nauty) that there
are no other equality graphs on at most 10 vertices. Our main results are
the following; Theorem 14 in Section 7 shows that the graphs described in
Theorem 2 do not exist, which answers Ilić’s question.
Theorem 2. Let G be connected with R(G) = rad(G), and G ∈
/ {K1 , P2 } ∪
{C2k : k ≥ 2}. Then:
(1) G contains a cycle and a leaf;
Date: December 2026.
1


2

GONZALO RUIZ UTRILLA

(2) every bridge of G is incident with a leaf;
(3) every degree of G is a perfect square, so every non-leaf has degree at
least 4;
(4) no two leaves have a common neighbour;
(5) the core F = G − L obtained by deleting the set L of leaves is connected, bridgeless, has δ(F ) ≥ 3, and satisfies rad(F ) = rad(G) − 1
and rad(F ) < R(F ) < rad(F ) + 1.
Corollary 3. If G is connected with δ(G) ≥ 2, then R(G) = rad(G) if and
only if G is an even cycle.
Corollary 4. The classification R(G) = rad(G) ⇐⇒ G ∈ {K1 , P2 , C2k }
holds for trees and for unicyclic graphs.
For trees this also follows from Deng, Tang and Zhang [4], who proved,
1
using the harmonic index, that R(T ) > rad(T ) + 15
for every tree T other
than K1 and the even paths, and that R(G) ≥ rad(G) for unicyclic G. Our
proof is independent of theirs. For a unicyclic graph the core F of Theorem 2
would be a cycle, contradicting δ(F ) ≥ 3.
Throughout, G is a finite simple connected graph and eccG (x) = maxy dG (x, y).
2. Edge and leaf deletion
Lemma 5. Let uv ∈ E(G) with a = du ≥ 2, b = dv ≥ 2, and suppose
dx ≥ b for all x ∈ N (u) \ {v} and dy ≥ a for all y ∈ N (v) \ {u}. Then
R(G − uv) < R(G). The two neighbourhood inequalities hold whenever uv
minimises du + dv over all edges.
Proof. Only edges at u or v change. With ∆ = R(G − uv) − R(G),
 1
 1
1
1  X
1  X
1
1
√ + √
p .
−√
−√
∆ = −√ + √
a
dx
a−1
b−1
ab
b y∈N (v)\u dy
x∈N (u)\v
(A common neighbour of u and v keeps its degree,√so the formula is valid in
the presence of
ab ∆ ≤ −1 + f (a) + f (b)
ptriangles.) Using the hypotheses,
1 2
with f (t) = t(t − 1) − (t − 1). Since (t − 2 ) − t(t − 1) = 14 , we have
f (t) < 12 , so ∆ < 0. If uv minimises the degree sum and x ∈ N (u) \ v, then
du + dx ≥ du + dv , so dx ≥ b; symmetrically for v.
□
Lemma 6. Let z be a leaf whose
 neighbour u has degree a ≥ 2. Then
1
√
R(G) − R(G − z) ≥ a 1 − f (a) > 0.
Proof. R(G) − R(G − z) = √1a −
dx ≥ 1.

√1
− √1a
a−1

−1/2
, and each
x∈N (u)\z dx

P

□

3. An arithmetic restriction
Lemma 7. If G is connected with at least two vertices and R(G) ∈ Q, there
is a squarefree q with dv = q m2v for all v. In particular, if R(G) = rad(G)


RANDIĆ INDEX EQUAL TO RADIUS

3

and G has a leaf, all degrees are perfect squares, and G cannot contain both
a vertex of degree 1 and a vertex of degree 2.
P √
Proof. Write du dv = suv t2uv with suv squarefree, so that R(G) = s cs s
with rational cs ≥ 0, and cs > 0 whenever some edge has suv = s. Square
roots of distinct squarefree positive integers are linearly independent over
Q (Besicovitch [1]), so cs = 0 for s > 1: every du dv is a square, i.e. adjacent vertices have degrees with the same squarefree part. Connectivity
propagates this.
□
4. Leaves in an equality graph
Lemma 8. Let R(G) = rad(G), G ̸= P2 , and let z be a leaf. Then rad(G −
z) = rad(G) − 1, and no other leaf has the same neighbour as z.
Proof. By Lemma 7 the neighbour u of z has degree a ≥ 4, so G − z is not a
path. By Lemma 6 and Theorem 1, rad(G) = R(G) > R(G−z) ≥ rad(G−z).
Since dG (x, z) = dG (x, u) + 1, we have eccG−z (x) ≥ eccG (x) − 1 for every
x ̸= z, so rad(G − z) = rad(G) − 1.
Suppose a second leaf w is adjacent to u. In G−z we have ecc(u) ≤ ecc(w),
so some centre c of G − z differs from w. Then dG (c, z) = dG (c, w) ≤
eccG−z (c), hence eccG (c) = eccG−z (c) and rad(G) ≤ rad(G − z), a contradiction.
□
Corollary 9. The only trees with R(T ) = rad(T ) are K1 and P2 .
Proof. Let T be another such tree and v0 v1 · · · vD a longest path. All neighbours of v1 except v2 are leaves, and dv1 ≥ 4 by Lemma 7, so v1 has at least
three leaf neighbours, contradicting Lemma 8.
□
5. Bridges
Lemma 10. Let A be connected, u ∈ V (A), h = eccA (u) ≥ 1, and a =
dA (u) + 1. Let S(A, u) denote the sum of (dˆx dˆy )−1/2 over the edges xy of
A, where dˆu = a and dˆx = dA (x) otherwise. If A is not a path having u as
an end vertex, then
S(A, u) ≥

1
1
h 3
+ −√ −√ .
2 2
2
2a

Proof. Attach to u a new path u = w0 , w1 , . . . , wh+1 to obtain A∗ . If z ∈
V (A) has dA (u, z) = h, then dA∗ (z, wh+1 ) = 2h + 1, so rad(A∗ ) ≥ h + 1; and
eccA∗ (u) = h + 1. Thus rad(A∗ ) = h + 1. A∗ is a path only if A is a path
ending at u, so Theorem 1 gives R(A∗ ) ≥ h + 1. The new edges contribute
√1 + h−1 + √1 , and the edges of A contribute S(A, u).
□
2
2a
2
Lemma 11. Let uv be a bridge with sides A ∋ u and B ∋ v, and h =
eccA (u) ≤ j = eccB (v). Let G′ be obtained by replacing A by a pendant path
of length h + 1 at v. Then rad(G′ ) = rad(G).


4

GONZALO RUIZ UTRILLA

Proof. For x ∈ B, eccG (x) = max{eccB (x), dB (x, v) + 1 + h} = eccG′ (x).
Choose y ∈ B with dB (v, y) = j. Every x ∈ A has eccG (x) ≥ dA (x, u) + 1 +
j ≥ j + 1 ≥ max{j, h + 1} = eccG (v), and the same holds for the vertices
of the new path in G′ . So both radii are attained on B, where eccentricities
agree.
□
Lemma 12. In the setting of Lemma 11, assume h ≥ 1, a = dG (u) ≥ 2,
b = d√G (v) ≥ 2, and that A is not a path ending at u. Then R(G) − R(G′ ) ≥
3
2 − 2 > 0.
Proof. Edges inside B keep their contributions (the degree of v is unchanged).
A and the bridge contribute S(A, u)+ √1ab to R(G); the new path contributes
√1 + h−1 + √1
2
2
2b
(0, 2−1/2 ],

to R(G′ ). By Lemma 10, with x = a−1/2 , y = b−1/2 ∈

 1
 3 √
√ x+y
3 √  1
R(G)−R(G′ ) ≥ 2− 2− √ +xy = − 2+ √ −x √ −y ≥ − 2.
2
2
2
2
2
□
Theorem 13. If R(G) = rad(G), then every bridge of G is incident with a
leaf.
Proof. Let uv be a bridge with du , dv ≥ 2, oriented so that h ≤ j as in
Lemma 11; then h, j ≥ 1. If A were a path ending at u, then dG (u) = 2
while the other end of A is a leaf, contradicting Lemma 7. If G′ were an even
path, then B would be a path ending at v, so dG (v) = 2 and G again has
a leaf, the same contradiction.
Hence, by Theorem 1 and Lemmas 11–12,
√
□
R(G) ≥ R(G′ ) + 32 − 2 > rad(G′ ) = rad(G).
6. Proofs of the main results
We first prove Corollary 3 directly from Theorem 13, independently of
Theorem 2, and then use it to prove Theorem 2.
Proof of Corollary 3. By Theorem 13, G is bridgeless. Let uv minimise
du + dv . By Lemma 5, R(G − uv) < R(G), and since uv is not a bridge,
rad(G − uv) ≥ rad(G). If G − uv is not an even path, Theorem 1 gives
R(G) > R(G − uv) ≥ rad(G − uv) ≥ rad(G). So G − uv = P2s ; as δ(G) ≥ 2,
uv joins the two ends, and G = C2s . Conversely R(C2s ) = s = rad(C2s ). □
Proof of Theorem 2. By Corollary 3 and the tree corollary, G has a leaf and
a cycle. Items 2–4 are Theorem 13, Lemma 7 and Lemma 8. Let S be
the set of neighbours of leaves. Then dF (v) = dG (v) − 1 ≥ 3 for v ∈ S and
dF (v) = dG (v) ≥ 4 otherwise. A bridge of F would be a bridge of G between
two non-leaves, so F is bridgeless; it is connected because only leaves were
removed.
For x ∈ F , distances between vertices of F are the same in F and in
G, so eccF (x) ≤ eccG−z (x) for any leaf z, and eccG (x) ≤ eccF (x) + 1. A
centre of G − z may be taken in F (a leaf never has smaller eccentricity


RANDIĆ INDEX EQUAL TO RADIUS

5

than its neighbour). Hence rad(G) − 1 ≤ rad(F ) ≤ rad(G − z) = rad(G) − 1
by Lemma 8. Deleting the leaves one at a time strictly decreases R by
Lemma 6, so R(F ) < R(G) = rad(F )+1; and R(F ) > rad(F ) by Theorem 1
(as δ(F ) ≥ 3, F is not a path) together with Corollary 3 (as δ(F ) ≥ 3, F is
not a cycle).
□
7. The remaining case
Throughout this section G is a connected graph with R(G) = rad(G) =: r
and G ∈
/ {K1 , P2 } ∪ {C2k : k ≥ 2}. By Theorem 2, G has a leaf; let F , S
be its core and the set of support vertices (neighbours of leaves). We write
av = dG (v), εv = 1 if v ∈ S and εv = 0 otherwise, so that dF (v) = av − εv
for v ∈ V (F ). Let N = |V (F )| and ∆ = ∆(G). By Theorem 2, every av
(v ∈ V (F )) is a perfect square at least 4, F is connected and bridgeless with
δ(F ) ≥ 3, and rad(F ) = r − 1. We derive a contradiction, which proves:
Theorem 14. Assuming Theorem 1, a connected graph G satisfies R(G) =
rad(G) if and only if G ∈ {K1 , P2 } ∪ {C2k : k ≥ 2}.
p
For an edge e put Ae = R(G − e) − R(G), and ta = a/(a − 1) − 1, so
that (a − 1)ta = f (a) with f as in Lemma 5.
Lemma 15. Ae ≥ 0 for every e ∈ E(F ).
Proof. Since F is bridgeless, G − e is connected; it still contains a cycle
(δ(F ) ≥ 3 forces cyclomatic number at least 2), so it is not a path, and
rad(G−e) ≥ rad(G). By Theorem 1, R(G−e) ≥ rad(G−e) ≥ r = R(G). □
P
−1/2
a
< 3 . Consequently at most two vertices s ∈ S
Lemma 16.
s∈S
P s −1 23
have as = 4, and s∈S as < 4 .
Proof. Delete the leaves one at a time. When the leaf at s is deleted, s still
has degree as (leaves are private) and every other neighbour of s is a core
vertex of current degree at least dF ≥ 3. As in Lemma 6, the decrease of R
is at least
1
1 
1  f (as ) 
1 
1 
2
1
as − 1 
√
√
√
√
−
−
=
1−
>
1−
> √ .
√
√
√
√
as
a
a
a
3
as
a
−
1
3
3
2 3
s
s
s
s
P −1/2
Summing, R(G) − R(F ) > 23 S as , while R(G) − R(F ) < 1 by Theo−1/2

1
rem 2. The consequences follow from as ≥ 4, i.e. a−1
s ≤ 2 as

.

□

Lemma 17. If v ∈ V (F ) \ S has av = 4, then R(G − v) < R(G).
Proof. For u ∈ N (v) write a = au ≥ 2 (v has no leaf neighbour). The edge
1
uv contributes 2√
to R(G). The surviving edges whose weight increases are
a
−1/2

those at the neighbours of v; for such an edge xy with old weights α = dx ,
−1/2
β = dy
and new weights α′ ≥ α, β ′ ≥ β we have the identity α′ β ′ − αβ =
′
(α −α)β+α′ (β ′ −β), and we charge each term to the corresponding endpoint.


6

GONZALO RUIZ UTRILLA


1
1
The total charge to u is at most √a−1
< 2√
, since
− √1a (a − 1) = f√(a)
a
a
every new weight is at most 1. Summing over u ∈ N (v) gives the claim. □
Lemma 18. If v ∈ V (F ) has av = 4, then v ∈ S. Hence at most two
vertices of F have av = 4, all others have av ≥ 9, and ∆ ≥ 9.
Proof. Suppose v ∈
/ S and av = 4, so dF (v) = 4.
(i) v has a neighbour in S. Otherwise let u ∈ N (v) minimise au . Then
dy ≥ au for all y ∈ N (v) \ u, and since u ∈
/ S, every x ∈ N (u) \ v is a core
vertex with dx ≥ 4 = av . Lemma 5 gives Auv < 0, contradicting Lemma 15.
So let s ∈ N (v) ∩ S with leaf z. Since F is bridgeless, each component
of F − v sends at least two edges to v, so either F − v is connected or it
has exactly two components C1 , C2 , each joined to v by two edges. (Leaves
attach only to vertices of S, so the same holds for G − v.)
(ii) G − v connected. For x ∈ V (G − v) \ {z} we have dG (x, v) ≤
dG (x, s) + 1 = dG (x, z), so eccG (x) is attained at a vertex other than v,
and eccG−v (x) ≥ eccG (x) ≥ r. The leaf z is not a centre of G − v, its
eccentricity exceeding that of s. Thus rad(G − v) ≥ r. Also s keeps degree as − 1 ≥ 3, so G − v is not a path. By Lemma 17 and Theorem 1,
r = R(G) > R(G − v) ≥ rad(G − v) ≥ r, a contradiction.
(iii) Two components. Say s ∈ C1 , and let Di be the component of G − v
containing Ci (it consists of Ci and the leaves attached to it). Each Ci
contains a core vertex yi with dG (v, yi ) ≥ 2: otherwise Ci consists of the
at most two F -neighbours of v in Ci , which would have dF ≤ 2. Note that
yi ̸= z (it is a core vertex) and dG (v, z) = 2 (via s), so dG (x, z) ≤ dG (x, v)+2
for every x. For x ∈ V (G) \ {z} choose i with x ∈
/ Di ; every x–yi path
passes through v (trivially if x = v), so dG (x, yi ) = dG (x, v) + dG (v, yi ) ≥
dG (x, v) + 2 ≥ dG (x, z). Thus eccG (x) is attained at a vertex other than
z, and deleting z does not decrease ecc(x). Hence rad(G − z) ≥ rad(G),
contradicting Lemma 8.
The remaining statements follow from Lemma 16 and the fact that every
av is a perfect square; ∆ ≥ 9 because N ≥ 4.
□
Lemma 19. Let T =

P

uv∈E(F ) (au av )

−1/2 a−1 + a−1 . Then T < 6.
u
v


Proof. By the formula in the proof of Lemma 5, Auv is −wuv plus tau times
the weight of each other edge at u, plus the analogous terms at v, where
wxy = (dx dy )−1/2 . Summing over e ∈ E(F ) and collecting by edges: a core
edge uv is deleted once and gains at u under the deletion of the dF (u) − 1
other core edges at u (similarly at v); a leaf edge at s gains under the deletion
of the as − 1 core edges at s. Hence
(1)
X
X

 X (as − 1)tas
.
Ae =
wuv −1+(au −1−εu )tau +(av −1−εv )tav +
√
as
e∈E(F )

uv∈E(F )

s∈S


RANDIĆ INDEX EQUAL TO RADIUS

7

1/4
1
√
> 8a
. So each bracket is
a− 12 + a(a−1)
less than − 8a1u − 8a1v , and each leaf term is less than 2√1as . By Lemmas 15
P
and 16, 0 ≤ e Ae < − T8 + 12 · 32 , so T < 6.
□

Now 12 − f (a) = a − 21 −

p
a(a − 1) =

(As a sanity check, identity (1) was also compared with direct computation on random graphs; the script is in the repository.)
√
Lemma 20. (N − 1)2 < 12r∆ and r ≥ (3N − 2)/(2 ∆).
P −1/2 P
−1/2
Proof. Writing R as a sum over oriented edges, 2r = 2R(G) = v dv
≥
u∈N (v) du
P
P
P
√
−3/2 P
−1/2
−1/2
−1/2
∆
≥∆
v∈V (F ) av . Similarly T =
v∈V (F ) av
u∈NF (v) au
v∈V (F ) (1−
−1/2

εv /av )av . By Cauchy–Schwarz and Lemma 19, with all sums over v ∈
V (F ),
 X p
2  X √  X 1 − ε /a 
√
√
v
v
1 − εv /av ≤
av
< 2r ∆ · 6 ∆.
√
av
v
v
v∈V (F )

√
P −1 2
2
Since 1 − x ≥ 1 − x, the left side is at least (N − P
S as√ ) > (N − 1) by
Lemma 16. For the second bound, Lemma 18 gives v av ≥ 3(N − 2) +
2 · 2.
□
Lemma 21. There are x0 , . . . , xℓ ∈ V (F ) with ax0 = ∆, pairwise at F distance at least 3, each xi (i ≥ 1) at F -distance exactly 3 from some earlier
xj , and every vertex of F within F -distance 2 of some xi . For any such
family,
N ≥ ∆ + 4ℓ,

N ≥ ∆ + 9ℓ − 10,

r ≤ ⌈3ℓ/2⌉ + 3.

Proof. Start with a vertex of maximum degree (it is a core vertex). While
some vertex is at distance at least 3 from the chosen set, connectivity gives
one at distance exactly 3; add it. The closed neighbourhoods NF [xi ] are
pairwise disjoint; |NF [x0 ]| = ∆ − εx0 + 1 ≥ ∆ and |NF [xi ]| ≥ 4, which gives
the first bound. By Lemma 18, |NF [xi ]| = axi − εxi + 1 ≥ 9 except for at
most two indices, where it is at least 4; this gives the second. For the third,
if ℓ = 0 take c = x0 . Otherwise join each xi (i ≥ 1) to an earlier xj by a
path of length 3 in F ; the union J of these paths is connected with at most
3ℓ edges, so a spanning tree of J has diameter at most 3ℓ and a centre c at
distance at most ⌈3ℓ/2⌉ from every xi . Every core vertex is within 2 of some
xi and every leaf within 1 of a core vertex, so eccG (c) ≤ ⌈3ℓ/2⌉ + 3.
□
Proof of Theorem 14. The graphs listed satisfy equality. Suppose G is another equality graph; by Theorem 2 we are in the situation of this section.
Take the family of Lemma 21.
If ℓ ≥ 5, then by Lemma 21 and AM–GM, (N − 1)2 ≥ (∆ + 9ℓ − 11)2 ≥
7
4∆(9ℓ − 11), while Lemmas 20 and 21 give (N − 1)2 < 12∆( 3ℓ
2 + 2) =
(18ℓ + 42)∆. But 36ℓ − 44 > 18ℓ + 42 for ℓ ≥ 5.


8

GONZALO RUIZ UTRILLA

√
√
If 1 ≤ ℓ ≤ 4, then r ≥ 3∆+12ℓ−2
≥ 36ℓ − 6 by AM–GM, that is r >
2 ∆
5, 8, 10, 11 for ℓ = 1, 2, 3, 4, whereas r ≤ 5, 6, 8, 9 respectively.
25
3x2 −2
√
≥
If ℓ = 0, then r ≤ 3, but N ≥ ∆ ≥ 9 gives r ≥ 3∆−2
,
as
x
→
7
6
2x
2 ∆
is increasing.
□
Declaration of AI usage
The author found the proofs with the help of large language models
(OpenAI GPT-6.3 Astra and Anthropic Claude), which proposed and crosschecked the arguments; computational checks used nauty. A Lean 4 formalization (https://github.com/gruizu/randic-radius-equality) verifies Corollary 3
in the form “δ(G) ≥ 2 and R(G) = rad(G) imply that G is 2-regular”, with
Ilić’s theorem as an explicit hypothesis; the leaf part of Theorem 2 and Section 7 are not yet formalized. Adversarial reviews by GPT-6.3 Astra found
three minor inaccuracies in Sections 2–6 and five minor presentation issues in
Section 7; a third, hostile review of the whole note found no counterexample
and one false statement about prior work (on the harmonic index), all corrected; the AI screening reports of AIRR (ARR-2026-7753FJ86CT9YJRXD)
pointed out uncited references and two places needing more detail, corrected
in this version.
References
[1] A. S. Besicovitch, On the linear independence of fractional powers of integers, J. London Math. Soc. 15 (1940) 3–6.
[2] G. Caporossi, P. Hansen, Variable neighborhood search for extremal graphs. 1. The
AutoGraphiX system, Discrete Math. 212 (2000) 29–44.
[3] A. Ilić, The Randić index and the radius of a graph, preprint, arXiv:2612.21083 (2026).
[4] H. Deng, Z. Tang, J. Zhang, On a conjecture of Randić index and graph radius, Filomat
29 (2015) 1369–1375; arXiv:1210.2543.
[5] M. Cygan, M. Pilipczuk, R. Škrekovski, On the inequality between radius and Randić
index for graphs, MATCH Commun. Math. Comput. Chem. 67 (2012) 451–466.
[6] Z. Dvořák, B. Lidický, R. Škrekovski, Randić index and the diameter of a graph,
European J. Combin. 32 (2011) 434–442.
Madrid, Spain
