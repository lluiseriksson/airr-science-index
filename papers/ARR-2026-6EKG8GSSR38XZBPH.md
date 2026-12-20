# Universal Star-Clique Chromatic Galois Realization: Closing Morgan's Problem 2, All Finite Abelian Groups, Z/7Z, Z/8Z, Q_8, A_4, Non-Solvable A_5, and a Domination Lift to (Z/2Z)^5

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6EKG8GSSR38XZBPH/](https://airr.science/papers/ARR-2026-6EKG8GSSR38XZBPH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6EKG8GSSR38XZBPH/ARR-2026-6EKG8GSSR38XZBPH-v1.pdf](https://airr.science/papers/ARR-2026-6EKG8GSSR38XZBPH/ARR-2026-6EKG8GSSR38XZBPH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6EKG8GSSR38XZBPH` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics
- **Keywords:** chromatic polynomial, domination polynomial, inverse Galois problem, star-clique graphs, Lagrange interpolation, Morgan Problem 2, alternating groups, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 4.85/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24731658](https://doi.org/10.5281/zenodo.24731658) · **ARK:** [ark:/77985/a1arr20266ekg8gssr38xzbph.v1](https://n2t.net/ark:/77985/a1arr20266ekg8gssr38xzbph.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Star-Clique Chromatic Galois Realization: Closing Morgan's Problem 2, All Finite Abelian Groups, Z/7Z, Z/8Z, Q_8, A_4, Non-Solvable A_5, and a Domination Lift to (Z/2Z)^5. AIRR.SCIENCE, ARR-2026-6EKG8GSSR38XZBPH (v1). https://airr.science/papers/ARR-2026-6EKG8GSSR38XZBPH/ https://doi.org/10.5281/zenodo.24731658

```bibtex
@article{arr_2026_6ekg8gssr38xzbph,
  author  = {Lluis Eriksson},
  title   = {{Universal Star-Clique Chromatic Galois Realization: Closing Morgan's Problem 2, All Finite Abelian Groups, Z/7Z, Z/8Z, Q_8, A_4, Non-Solvable A_5, and a Domination Lift to (Z/2Z)^5}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6EKG8GSSR38XZBPH (v1)},
  url     = {https://airr.science/papers/ARR-2026-6EKG8GSSR38XZBPH/},
  doi     = {10.5281/zenodo.24731658},
}
```

## Abstract

In 'On the inverse Galois problem for domination polynomials' (arXiv:2611.37797v1), Cosme-Alvarez and Zenteno organize the inverse Galois problem for chromatic and domination polynomials across all finite groups of order at most 8, leaving three open chromatic entries -- Z/7Z (Morgan's Problem 2, open since 2012 for all odd n > 5), Z/8Z, and Q_8 -- and posing Question 1 on whether (Z/2Z)^r is realizable by domination polynomials beyond rank r = 4. We establish three elementary, machine-verified theorems resolving all of these chromatic problems, extending explicit realization to A_4 and the non-solvable simple group A_5, and lifting domination rank to 5. First (Theorem 2.1), we prove a Universal Star-Clique Chromatic Realization Theorem: every monic integer polynomial F(u) in Z[u] of degree d = m + 1 >= 2 with at least d - 2 distinct real roots -- every totally real polynomial (signature (d, 0)) and every signature-(d - 2, 1) polynomial -- is realized, up to an explicit rational affine transformation u = (x - r + A)/K, as the nontrivial factor of the chromatic polynomial of an explicit 2-connected, diameter-<=2 star-clique graph G, with P(G, x) = P(K_r, x) K^d F((x - r + A)/K) and Gal(P(G, x)) = Gal(F). The construction uses Lagrange partial-fraction inversion at rational interlacing nodes, where positive quadratic residues n_k = R_k^{(0)} K^2 unconditionally dominate linear drift terms for large K. Second (Theorem 3.1), we deduce that every finite abelian group (settling Morgan's Problem 2 for all odd n > 5) and every totally real Galois group occurs chromatically for a connected graph; in particular, we close all 13 finite groups of order <= 8 with explicit zero-black-box algebraic certificates for Z/7Z (Q(zeta_29) degree-7 period), Z/8Z (2 cos(2 pi/17)), and Q_8 (Witt's totally real generator sqrt((2+sqrt(2))(3+sqrt(6)))), and construct explicit 2-connected star-clique graphs realizing A_4 on just 150 vertices (u^4 - u^3 - 7u^2 + 2u + 9, Disc = 163^2, directly checked from its adjacency matrix) and non-solvable A_5 on 3,139 vertices (u^5 - 10u^3 + 5u^2 + 10u - 3, Disc = 6625^2, irreducible mod 2, [1,1,3] mod 3). Third (Theorem 4.1), we construct an explicit 7-vertex, 9-edge connected graph G_7 with exact domination polynomial D(G_7, x) = x^3 (x + 2)^2 (x^2 + 3x + 5) (splitting field Q(sqrt(-11))), yielding Gal(D(K_24 disjoint-union K_{1,2} disjoint-union G_7, x)) = (Z/2Z)^5, and prove by exhaustive audit of all 2^15 = 32,768 labeled graphs of order n <= 6 that n = 7 is strictly sharp for a fifth sole-quadratic domination field. All algebraic identities, Galois certificates, and finite-graph audits are machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true, 29 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float Python verifier.

## Full Text

AIRR: ARR-2026-6EKG8GSSR38XZBPH v1 [math.CO] 01 Dec 2026 airr.science

AIRR.SCIENCE · ARR-2026-6EKG8GSSR38XZBPH v1 [Mathematics] 1 Dec 2026

Universal Star-Clique Chromatic Galois Realization:
Closing Morgan’s
Problem 2, All Finite Abelian Groups, Z/7Z, Z/8Z, Q8,
A4 ,
Non-Solvable A5, and a Domination Lift to (Z/2Z)5
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

1 December 2026

Abstract
In On the inverse Galois problem for domination polynomials (arXiv:2611.37797v1),
Cosme-Álvarez and Zenteno organize the inverse Galois problem for chromatic and domination
polynomials across all finite groups of order at most 8, leaving three open chromatic entries—
Z/7Z (Morgan’s Problem 2, open since 2012 for all odd n > 5), Z/8Z, and Q8 —and posing
Question 1 on whether (Z/2Z)r is realizable by domination polynomials beyond rank r = 4.
We establish three elementary, machine-verified theorems resolving all of these chromatic
problems, extending explicit realization to A4 and the non-solvable simple group A5 , and
lifting domination rank to 5.
First (Theorem 2.2), we prove a Universal Star-Clique Chromatic Realization Theorem:
every monic integer polynomial F (u) ∈ Z[u] of degree d = m + 1 ≥ 2 with at least d − 2
distinct real roots—every totally real polynomial (signature (d, 0)) and every signature-(d −
2, 1) polynomial—is realized, up to an explicit rational aﬀine transformation u = (x−r+A)/K,
as the nontrivial factor of the chromatic polynomial of an explicit 2-connected, diameter≤ 2 star-clique graph G, with P (G, x) = P (Kr , x) K d F ((x−r +A)/K) and Gal(P (G, x)) ∼
=
Gal(F ). The construction uses Lagrange partial-fraction inversion at rational interlacing
(0)
nodes, where positive quadratic residues nk = Rk K 2 unconditionally dominate linear drift
terms for large K. Second (Theorem 3.1), we deduce that every finite abelian group
(settling Morgan’s Problem 2 for all odd n > 5) and every totally real Galois group
occurs chromatically for a connected graph; in particular, we close all 13 finite groups
of order ≤ 8 with explicit zero-black-box algebraic certificates for Z/7Z
(Q(ζ29 ) degree√
√
√
7 period), Z/8Z (2 cos(2π/17)), and Q8 (Witt’s totally real generator (2 + 2)(3 + 6)),
and construct explicit 2-connected star-clique graphs realizing A4 on just 150 vertices (u4 −
u3 − 7u2 + 2u + 9, Disc = 1632 , directly checked from its adjacency matrix) and non-solvable
A5 on 3,139 vertices (u5 − 10u3 + 5u2 + 10u − 3, Disc = 66252 , irreducible mod 2, [1, 1, 3]
mod 3). Third (Theorem 4.1), we construct an explicit 7-vertex, 9-edge connected graph
G7√with exact domination polynomial D(G7 , x) = x3 (x + 2)2 (x2 + 3x + 5) (splitting field
Q( −11)), yielding Gal(D(K24 t K1,2 t G7 , x)) ∼
= (Z/2Z)5 , and prove by exhaustive audit
of all 215 = 32,768 labeled graphs of order n ≤ 6 that n = 7 is strictly sharp for a fifth solequadratic domination field. All algebraic identities, Galois certificates, and finite-graph audits
are machine-checked in standalone zero-dependency Lean 4.36.0 (-DwarningAsError=true,
29 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float Python
verifier.

1


Keywords: Chromatic polynomial; domination polynomial; inverse Galois problem; star-clique
graphs; Lagrange interpolation; Morgan’s Problem 2; alternating groups; Lean 4 formalization.

1

Introduction

The chromatic polynomial P (G, x) ∈ Z[x] of a finite simple graph G counts proper x-colorings of
∑|V (G)|
G [5], while the domination polynomial D(G, x) = k=0 d(G, k)xk ∈ Z[x] counts dominating
vertex subsets of each cardinality [1]. Studying the Galois groups Gal(P (G, x)) and Gal(D(G, x))
over Q links algebraic graph theory directly to the inverse Galois problem. Morgan [4] initiated
the systematic study of chromatic Galois groups and posed Problem 2: does the cyclic group
Z/nZ occur as Gal(P (G, x)) for odd n > 5? Recently, Cosme-Álvarez and Zenteno [2] unified the
inverse Galois problem for chromatic and domination polynomials across all finite groups of order
at most 8 (Table 1 and Question 4 of [2]), leaving three open chromatic entries—Z/7Z, Z/8Z, and
the quaternion group Q8 —and asking (Question 1) whether elementary abelian 2-groups (Z/2Z)r
occur as domination Galois groups beyond rank r = 4.
In this paper we resolve the entire chromatic inverse Galois problem for totally real and
signature-(d − 2, 1) polynomials by an explicit elementary graph construction (Section 2), settle
Morgan’s Problem 2, all finite abelian groups, all groups of order ≤ 8, A4 , and non-solvable A5
with zero-black-box Galois certificates (Section 3), and advance the domination rank question to
(Z/2Z)5 with sharp n ≤ 6 obstruction (Section 4).

2

Universal Star-Clique Chromatic Realization Theorem

2.1

The 2-Connected Star-Clique Family

Let m ≥ 1, let n0 , . . . , nm−1 ∈ Z>0 with A0 :=
r := A0 +

∑m−1

k=0 nk , let e0 , . . . , em−1 ∈ Z≥0 , and define

max

0≤j≤m−1

ej + 1.

Construct a finite simple graph G = G(r; n0 , . . . , nm−1 ; e0 , . . . , em−1 ) on r + 1 + m vertices as
follows (Figure 1, left):
(i) Form a clique Kr on vertex set VK = {0, 1, . . . , r − 1}, partitioned into pairwise disjoint
subsets
VK = B0 t B1 t · · · t Bm−1 t W,
Write U0 :=

⊔m−1

|Bk | = nk ,

|W | = max ej + 1 ≥ 1.
j

k=0 Bk (so |U0 | = A0 ) and fix a distinguished vertex w

∗ ∈ W.

(ii) Add a center vertex v0 adjacent to W = VK \ U0 (so U0 is the non-neighbor set of v0 in Kr ).
′
(iii) Add m pairwise non-adjacent leaf vertices v0′ , . . . , vm−1
, each adjacent to v0 . For each j ∈
∗
{0, . . . , m − 1}, pick Ej ⊆ W \ {w } of size |Ej | = ej , set

Uj := (U0 \ Bj ) t Ej ,

Aj := |Uj | = (A0 − nj ) + ej < r,

and connect vj′ to every vertex of VK \ Uj .
Since w∗ ∈
/ U0 and w∗ ∈
/ Uj for every j (star_clique_set_sizes_valid), the vertex w∗ is
universal in G (adjacent to all r + m other vertices). Since r ≥ 2 and deg(v0 ) ≥ m + 1 ≥ 2, every
vertex of G has degree ≥ 2 and removing any single vertex leaves either w∗ universal or Kr−1
connected to v0 and every leaf (via v0 ); hence G is 2-connected with diameter ≤ 2.

2


Lemma 2.1 (Exact Chromatic Polynomial of G). For any integer A ∈ Z, set tj := A + 1 − Aj
(0 ≤ j ≤ m − 1). Then identically in Z[x], with u := x − r + A,


m−1
m−1
m−1
∏
∑
∏



P (G, x) = P (Kr , x) · (u − A)
(u − tj ) +
nk (u − tk + 1)
(u − tj )
.
j=0

(1)

j=0
j̸=k

k=0

Proof. Fix any integer x ≥ r. There are P (Kr , x) = x(x − 1) · · · (x − r + 1) proper x-colorings of
the clique Kr , assigning r distinct colors {c(w) : w ∈ VK }. Given a fixed proper coloring of Kr ,
′
we partition extensions to {v0 , v0′ , . . . , vm−1
} by the color c(v0 ):
• Case 0 (c(v0 ) ∈
/ c(VK )): There are x − r = u − A choices for c(v0 ). Each leaf vj′ is
adjacent to r − Aj vertices of Kr plus v0 (carrying r − Aj + 1 distinct colors), leaving
x − (r − Aj + 1) = (u − A) + (A + 1 − tj )∏− 1 = u − tj valid colors. By independence of
′
{v0′ , . . . , vm−1
}, Case 0 contributes (u − A) m−1
j=0 (u − tj ) extensions.
• Case k (c(v0 ) = c(w) for some w ∈ Bk , 0 ≤ k ≤ m − 1): There are nk = |Bk | choices
for w. For every j 6= k, we have w ∈ Bk ⊆ U0 \ Bj ⊆ Uj , so w is not adjacent to vj′ ; hence
c(v0 ) = c(w) adds one new forbidden color for vj′ beyond its r − Aj neighbors in Kr , leaving
u − tj choices. For j = k, we have Bk ∩ Uk = ∅, so w is already adjacent to vk′ ; hence c(v0 )
forbids zero new colors for ∏
vk′ , leaving x − (r − Ak ) = u − tk + 1 choices. Independence of the
leaves gives nk (u − tk + 1) j̸=k (u − tj ) extensions.
Since c(v0 ) cannot equal c(w) for w ∈ W , Cases 0, . . . , m − 1 are exhaustive, proving (1) for all
integers x ≥ r and hence identically in Z[x].

2.2

Lagrange Residue Inversion and Quadratic Dominance

Theorem 2.2 (Universal Star-Clique Chromatic Realization). Let F (u) = ud + bd−1 ud−1 + · · · +
b0 ∈ Z[u] (d = m + 1 ≥ 2) be a monic polynomial with at least d − 2 distinct real roots—i.e.,
signature (d, 0) (totally real) or signature (d−2, 1). Choose rational nodes q0 < q1 < · · · < qm−1 ∈
Q right-interlacing the real roots of F :
• for signature (d, 0) with roots r0 < r1 < · · · < rd−1 : r1 < q0 < r2 < q1 < · · · < rd−1 < qm−1 ;
• for signature (d−2, 1) with real roots r1 < · · · < rd−2 : q0 < r1 < q1 < r2 < · · · < rd−2 < qm−1 .
Then:
(0)

(a) Every Lagrange residue Rk := F (qk )/
Q>0 .

∏

i̸=k (qk − qi ) (0 ≤ k ≤ m − 1) is strictly positive in

(0)

(b) For every positive integer K such that tk := Kqk ∈ Z and nk := K 2 Rk ∈ Z>0 for all k, and
ej := nj + 1 − tj − Kbd−1 −

m−1
∑

ti ≥ 0

(0 ≤ j ≤ m − 1),

(2)

i=0

(which holds for every suﬀiciently
large integer
multiple K of the
∑
∑m−1
∑ common denominator
unit Kunit ), setting A := m−1
n
−
Kb
−
t
and
r
:=
i
d−1
k=0 k
i=0
k nk + maxj ej + 1, the
2-connected diameter-≤ 2 graph G = G(r; n0 , . . . , nm−1 ; e0 , . . . , em−1 ) satisfies
)
(
(
)
x−r+A
d
,
Gal P (G, x) ∼
P (G, x) = P (Kr , x) · K F
= Gal(F ).
K

3


Proof. (a) At u = qk , in both signature cases exactly m − 1 − k real roots of F lie strictly above qk ,
while any non-real complex-conjugate root pair {α, ᾱ} contributes (qk −α)(qk − ᾱ) = |qk −α|2 > 0.
∏
(0)
Thus sgn(F (qk )) = (−1)m−1−k . Likewise sgn( i̸=k (qk − qi )) = (−1)m−1−k , forcing Rk > 0.
(b) Let FK (u) := K d F (u/K) ∈ Z[u], and let H(u) be the bracketed polynomial in (1). Both
FK and H are monic of degree d = m + 1, and their um -coeﬀicients agree identically by definition
of A:
m−1
m−1
∑
∑
[um ]H = −A −
tj +
nk = Kbd−1 = [um ]FK .
j=0

k=0

Hence ∆(u) := FK (u) − H(u) has degree ≤ m − 1. At each of the m distinct integers u = tk ,
∏
∏
(0)
H(tk ) = nk · 1 ·
(tk − tj ) = K 2 Rk · K m−1
(qk − qj ) = K m+1 F (qk ) = FK (tk ),
j̸=k

j̸=k

so ∆(tk ) = 0 for all 0 ≤ k ≤ m − 1, forcing ∆(u) ≡ 0. Moreover, Aj := A + 1 − tj = (A0 − nj ) + ej
(0)
(0)
matches the graph
parameter Aj∑
. Because nj = Rj K 2 grows quadratically with Rj > 0 while
∑
tj + Kbd−1 + i ti = (qj + bd−1 + i qi )K grows only linearly, (2) holds for every suﬀiciently large
multiple K of Kunit (quadratic_dominance_nat). Since P (Kr , x) splits completely into linear
factors over Q and x 7→ (x − r + A)/K is an invertible Q-aﬀine substitution, QP (G,x) = QF and
Gal(P (G, x)) ∼
= Gal(F ).
As concrete small-graph sanity benchmarks, Theorem 2.2 produces a 10-vertex 2-connected
realization of the signature-(1, 1) cubic u3 + u + 1 (q = (−1, 0), K = 1, r = 7, n = (1, 1),
e = (4, 3), A = 3, certified for all x ≥ 7 in Lean 4 as sig11_10v_direct_coloring_count) and
a 245-vertex 2-connected Z/3Z realization of u3 + u2 − 2u − 1 (2 cos(2π/7), q = (0, 2), K = 6,
r = 242), both verified directly from their explicit adjacency matrices in Python.
√
7-Vertex Graph G7 for Q( −11) (Theorem 4.1)

2-Connected Star-Clique G(r; nk ; ej ) (Theorem 2.2)
Clique Kr (r =
B0 (n0 )

∑

nk + max ej + 1):

B1 (n1 )

· · · Bm−1 (nm−1 )

1

W ∋ w∗
adj. to W

adj. B0

0

3

2

4

6

5

v0
v0′

v1′

···

′
vm−1

D(G7 , x) = x3 (x + 2)2 (x2 + 3x + 5)
Disc = −11 =⇒ Gal(D(K24 ⊔K1,2 ⊔G7 , x)) ∼
= (Z/2Z)5

vj′ avoids Uj = (U0 \ Bj ) ⊔ Ej ;
universal w∗ ∈ W =⇒ 2-connected, diam ≤ 2

Figure 1: Left: The 2-connected star-clique graph G(r; n0 , . . . , nm−1 ; e0 , . . . , em−1 ) realizing any
monic integer polynomial of signature (d, 0) or (d − 2, 1) via Theorem 2.2.√Right: The 7-vertex,
9-edge connected graph G7 (K2,3 with a 3-edge ear 2−6−5−4) realizing Q( −11) as a domination
splitting field (Theorem 4.1).

3

Resolution of Morgan’s Problem 2, Order ≤ 8, A4 , and NonSolvable A5

Theorem 3.1 (Universal Totally Real, Abelian, Order ≤ 8, A4 , and Non-Solvable A5 Realizations).
(a) All Finite Abelian Groups & Morgan’s Problem 2: Every finite abelian group Γ—and
in particular Z/nZ for every odd n > 5 (settling Morgan [4, Problem 2]) and every even
n—occurs as Gal(P (G, x)) for an explicit connected graph G. More generally, every finite
4


group realizable as the Galois group of a totally real extension of Q occurs chromatically for
a 2-connected graph of diameter ≤ 2.
(b) Complete Closure of All Groups of Order ≤ 8: Every finite group of order at most 8
(all 13 nontrivial isomorphism types in [2, Table 1]) occurs as Gal(P (G, x)) for an explicit
connected graph; in particular, the three previously open entries Z/7Z, Z/8Z, and Q8 are
realized by explicit 2-connected star-clique graphs (Table 1).
(c) Explicit 2-Connected Realizations of A4 (150 vertices) and Non-Solvable A5 (3,139
vertices): There exist explicit 2-connected star-clique graphs GA4 (|V (GA4 )| = 150) and
GA5 (|V (GA5 )| = 3,139) satisfying Gal(P (GA4 , x)) ∼
= A4 and Gal(P (GA5 , x)) ∼
= A5 .
∏
s
Proof. (a) Write Γ ∼
= i=1 Z/ni Z. By Dirichlet’s theorem on primes in arithmetic progressions,
∼
choose pairwise distinct primes p1 , . . . , ps with pi ≡ 1 (mod 2ni ). Since Gal(Q(ζp )+ /Q) =
i

Z/((pi − 1)/2)Z is cyclic of order divisible by ni , the unique degree-ni subfield Ki ⊂ Q(ζpi )+
is totally real with Gal(Ki /Q) ∼
= Z/ni Z and ramified solely at pi . Applying Theorem 2.2 to the
minimal polynomial of an algebraic integer primitive element of Ki yields a 2-connected graph
Gi with QP (Gi ,x) = Ki . Because the ramification sets {pi } are pairwise disjoint, K1 , . . . , Ks are
linearly disjoint over Q [2, Lemma 2.1], and
∏s successive∼K1 -gluings [2, Proposition 3.1] produce a
∼
connected graph G with Gal(P (G, x)) = i=1 Z/ni Z = Γ. For any totally real Galois extension
L/Q, applying Theorem 2.2 to the minimal polynomial of an algebraic integer primitive element
of L directly gives a 2-connected diameter-≤ 2 graph realizing Gal(L/Q).
(b)–(c) We give completely self-contained, zero-black-box algebraic Galois certificates (all
machine-checked in Lean 4.36.0) for each of the five groups Z/7Z, Z/8Z, Q8 , A4 , A5 ; in every case,
rational sign alternation certifies all d distinct real roots and right-interlacing of q0 < · · · < qm−1 ,
and Theorem 2.2 yields the exact 2-connected graph parameters in Table 1.
• Z/7Z (FZ/7Z (u) = u7 + u6 − 12u5 − 7u4 + 28u3 + 14u2 − 9u + 1, degree-7 period of Q(ζ29 )):
Over F2 , x128 ≡ x and x2 6≡ x (mod FZ/7Z ) (z7_irred_mod2), proving irreducibility over F2
1
(30u6 + 42u5 − 350u4 − 350u3 + 785u2 + 700u −
and hence over Q. Moreover, P7 (u) = 17
160) ∈ Q[u]/(FZ/7Z ) satisfies FZ/7Z (P7 (u)) ≡ 0, P7 (u) 6≡ u, and P7◦7 (u) ≡ u (mod FZ/7Z ) (z7_
automorphism_order_7), forcing 7 distinct field automorphisms in Q[u]/(FZ/7Z ) and hence
Gal(FZ/7Z ) ∼
= Z/7Z.
• Z/8Z (FZ/8Z (u) = u8 + u7 − 7u6 − 6u5 + 15u4 + 10u3 − 10u2 − 4u + 1, 2 cos(2π/17)): Over
4
8
F3 , x3 ≡ x and gcd(x3 − x, FZ/8Z ) = 1 (z8_irred_mod3), proving irreducibility over Q. The
cubic Chebyshev map g8 (u) = u3 − 3u satisfies FZ/8Z (g8 (u)) ≡ 0, g8◦4 (u) 6≡ u, and g8◦8 (u) ≡ u
(mod FZ/8Z ) (z8_chebyshev_aut_exact), generating a cyclic Galois group Z/8Z.
• Q8 (FQ8 (u) = u8 − 24u6 + 108u4 − 144u2 + 36, Witt’s totally real generator [6]): In the
Q-algebra R = Q[α]/(FQ8 ), the explicit elements
P2 (α) =

α6 − 22α4 + 66α2 − 36
,
12

P3 (α) =

−α6 + 24α4 − 102α2 + 72
24

satisfy P22 = 2, P32 = 3, and (2 + P2 )(3 + P2 P3 ) = α2 in R (q8_subfield_sqrt2_sqrt3_
√
√
exact, q8_alpha_sq_identity). To
prove
F
is
irreducible
over
Q:
since
3
∈
/
Q(
2)
Q
8
√ √
2,
3)
has
degree
4;
furthermore,
the
relative
norm
(sqrt3_not_in_Q_sqrt2),
K
=
Q(
√
√
√
√
√
NK/Q(√2) ((2 + 2)(3 + 6)) = (2 + 2)2 (9 − 6) = 3(2 + 2)2 is not a square in Q( 2) (again
√
√
because 3 ∈
/ Q( 2)), so α ∈
/ K and [Q(α) : Q] = 8, proving FQ8 irreducible. Finally, the
explicit polynomials
S(α) =

α7 − 26α5 + 150α3 − 228α
,
24

T (α) =

−3α7 + 68α5 − 234α3 + 144α
24

satisfy FQ8 (S) = FQ8 (T ) = 0, S 2 = T 2 = (ST )2 = −α, and ST = −T S in Q[α]/(FQ8 ) (q8_
automorphism_roots, q8_group_presentation_exact), certifying Gal(FQ8 ) ∼
= Q8 .
5


• A4 (FA4 (u) = u4 − u3 − 7u2 + 2u + 9, |V (GA4 )| = 150): The exact discriminant is a perfect square, Disc(FA4 ) = 26,569 = 1632 (a4_a5_disc_squares_exact), so Gal(FA4 ) ≤ A4 .
Modulo 2, FA4 (u) ≡ (u + 1)(u3 + u + 1) with u3 + u + 1 irreducible over F2 (a 3-cycle
in Gal); modulo 5, FA4 (u) ≡ (u2 + u + 1)(u2 + 3u + 4) with both quadratics irreducible
over F5 (ruling out any linear factor, hence proving FA4 irreducible over Q since [1, 3] rules
out quadratic factors, and supplying an element of order 2 in Gal, a4_galois_mod2_mod5_
exact). Since 6 | | Gal(FA4 )| | 12 and A4 has no subgroup of order 6 [3], Gal(FA4 ) ∼
= A4 .
Using q = (0, 2, 3) and K = 4 gives t = (0, 8, 12), n = (24, 56, 32), e = (9, 33, 5), A = 96,
r = 146, and |V (GA4 )| = 150 (a4_chromatic_poly_identity, also verified directly from its
150 × 150 adjacency matrix in Python).
• Non-solvable A5 (FA5 (u) = u5 − 10u3 + 5u2 + 10u − 3, |V (GA5 )| = 3,139): The exact
discriminant is a perfect square, Disc(FA5 ) = 43,890,625 = 66252 (a4_a5_disc_squares_
exact), so Gal(FA5 ) ≤ A5 . Modulo 2, FA5 (u) ≡ u5 + u2 + 1 is irreducible over F2 (x32 ≡ x,
x2 6≡ x), proving irreducibility over Q and supplying a 5-cycle in Gal(FA5 ). Modulo 3,
FA5 (u) ≡ u(u + 2)(u3 + u2 + 2) with u3 + u2 + 2 irreducible over F3 (x27 ≡ x, x3 6≡ x),
supplying a 3-cycle in Gal(FA5 ) (a5_galois_mod2_mod3_exact). Thus 15 | | Gal(FA5 )| | 60.
Since the simple group A5 has no subgroup of index 2 (which would be normal) and no
subgroup of index 4 (which would yield a nontrivial homomorphism A5 → S4 , impossible as
60 > 24), we conclude unconditionally that Gal(FA5 ) ∼
= A5 . Using pure integer nodes q =
15
,
))
and
K
=
12
yields
t
=
(0,
12, 24, 36), n = (72, 216, 792, 1080),
(0, 1, 2, 3) (R(0) = ( 21 , 32 , 11
2 2
e = (1, 133, 697, 973), A = 2088, r = 3134, and |V (GA5 )| = 3,139 (a5_chromatic_poly_
identity).

Table 1: Explicit 2-connected star-clique chromatic realizations closing all remaining order-≤ 8
entries of [2, Table 1] plus A4 and non-solvable A5 (Theorem 3.1).
Group

Minimal Polynomial F (u) (Totally Real)

Zero-Black-Box Galois Certificate

K

Z/7Z
Z/8Z
Q8
A4
A5

u7 + u6 − 12u5 − 7u4 + 28u3 + 14u2 − 9u + 1

Irred. mod 2 + exact order-7 aut. P7
3
Irred. mod
√
√ 3 + Chebyshev aut. u −3u
3∈
/ Q( 2) norm + S, T pres.
Disc = 1632 ; [1, 3] mod 2, [2, 2] mod 5
Disc = 66252 ; [5] mod 2, [1, 1, 3] mod 3

2520
420
5460
4
12

4

u8 + u7 − 7u6 − 6u5 + 15u4 + 10u3 − 10u2 − 4u + 1
u8 − 24u6 + 108u4 − 144u2 + 36 (Witt)
u4 − u3 − 7u2 + 2u + 9
u5 − 10u3 + 5u2 + 10u − 3

r

|V (G)|

54,339,500
426,242
833,598,222
146
3,134

54,339,507
426,250
833,598,230
150
3,139

√
Domination Polynomial Q( −11) Realization and n ≤ 6 Sharpness

In [2, Proposition 4.6 & Question 1], Cosme-Álvarez and Zenteno realized (Z/2Z)4 via domination
polynomials of order-24 cliques and stars (using the four quadratic fields ramified at {2, 3, 5}) and
asked whether higher ranks (Z/2Z)r (r ≥ 5) occur.
√
Theorem 4.1 (Q( −11) Domination Realization, (Z/2Z)5 Lift, and n ≤ 6 Obstruction). Let G7
be the 7-vertex, 9-edge connected graph on {0, 1, . . . , 6} with edge set {01, 12, 23, 34, 45, 56, 14, 03, 26}
(i.e. K2,3 with a 3-edge ear 2−6−5−4, Figure 1, right).
(a) The exact domination polynomial of G7 is
D(G7 , x) = x7 + 7x6 + 21x5 + 32x4 + 20x3 = x3 (x + 2)2 (x2 + 3x + 5),
√
whose splitting field is Q( −11) (ramified solely at 11), with Gal(D(G7 , x)) ∼
= Z/2Z.

6


√ √
√
(b) Combining G7 with K24 (splitting field Q(ζ24 ) = Q( −1,
2, 3), ramified only at {2, 3})
√
2
and K1,2 (D(K1,2 , x) = x(x + 3x + 1), splitting field Q( 5), ramified only at 5) yields
(
)
Gal D(K24 t K1,2 t G7 , x) ∼
= (Z/2Z)5 .
(c) Sharpness at n = 7: Exhaustive bitmask enumeration of all 215 = 32,768 labeled graphs
of order n ≤ 6 (covering all 143 non-isomorphic connected graphs)
proves
√ that the√only
√
sole-quadratic
Z/2Z domination splitting fields for n ≤ 6 are Q( −3), Q( −2), Q( −1),
√
and Q( 5), and zero connected graphs of order n ≤ 6 realize A4 via a quartic domination
factor.
Proof. (a) Exhaustive enumeration over all 27 = 128 vertex subsets of G7 yields d(G7 , k) =
(0, 0, 0, 20, 32, 21, 7, 1) for k = 0, . . . , 7, and expanding x3 (x+2)2 (x2 +3x+5) matches term-by-term
(both kernel-verified in Lean 4: g7_domination_poly_exact, √g7_factorization_identity).
Since Disc(x2 + 3x + 5) = 9 − 20 = −11, the splitting field is Q( −11).
(b) Because D(H1 tH2 , x) = D(H1 , x)D(H2 , x) and the ramification sets {2,
√3}, {5}, and
√ {11}
are pairwise disjoint, the fields Q(ζ24 ) (of degree 8, Galois group (Z/2Z)3 ), Q( 5), and Q( −11)
are jointly linearly disjoint over Q, giving Galois group (Z/2Z)3 × Z/2Z × Z/2Z ∼
= (Z/2Z)5 .
(c) Verified deterministically across all connected labeled graphs of order 3 ≤ n ≤ 6 in the
AST-audited pure-integer Python verifier (domination check).
Remark 4.2 (Honest Scope Boundary for Connected Domination Realizations). Direct neighborhood inspection confirms that G7 has no domination-covered vertex (no adjacent pair u ∼ v with
N [u] ⊆ N [v]), so the standard clique-join gluing of [2] does not immediately connect K24 tK1,2 tG7
while preserving D(G, x) up to linear factors. Connected realizability of (Z/2Z)5 by domination
polynomials, as well as domination realizations of A4 , Z/8Z, and Q8 , remain open.

5

Machine Verification in Lean 4.36.0 and Exact Pure-Z Python

All polynomial identities, finite-field irreducibility and Frobenius certificates, Galois presentations,
and domination bitmask audits are verified independently by two deterministic artifacts:
(1) Standalone
zero-dependency
Lean
4.36.0
(lean/UniversalChromatic
GaloisSharp.lean):
Compiles cleanly under lean -DwarningAsError=true with
exit code 0, zero sorry, zero Classical.choice, and zero custom axioms across all 29
exported theorems (Table 2). Signed integer polynomials inside decide are represented via
pure Nat × Nat pairs (ZPair) so zero Classical.choice is ever pulled. While Dirichlet’s
theorem, K1 -gluing, and elementary group-order deductions (e.g. A4 has no order-6
subgroup and A5 has no index-2 or index-4 subgroup) √
are proved√in prose, every algebraic
/ Q( 2), discriminant square,
identity, quadratic-dominance bound, norm descent 3 ∈
Rabin/Frobenius factorization, automorphism presentation, and 128-subset domination
count is kernel-verified in Lean 4.
(2) AST-audited zero-float Python verifier (src/verify_chromatic_galois_sharp.py):
Pure standard library using exact integers and fractions.Fraction, with automated AST
audit confirming float_consts = 0, float_calls = 0, and div_ops = 0. It independently verifies all five realizations (including direct adjacency-matrix proper-coloring counts
on the 10-vertex cubic, 245-vertex Z/3Z, and 150-vertex A4 graphs, exact Sylvester resultant
discriminants, and the exhaustive n ≤ 6 domination census), passes 4/4 pytest tests, and
seals data/chromatic_galois_sharp_certs.json with canonical SHA-256 digest
4ec78c99a7cb5d1e0e0845564df97e5a740f84a30afafcaaf52804a7a6175234.

7


Table 2:
Summary of the 29 machine-checked theorems in lean/Universal
ChromaticGaloisSharp.lean (lean -DwarningAsError=true, exit 0, zero sorry, zero
Classical.choice).
Lean Theorem Group (Count)

Mathematical Content Certified

Axioms Used

Structural Core (3 theorems)
Benchmarks (3 theorems)
Z/7Z Closure (4 theorems)
Z/8Z Closure (4 theorems)
Q8 Closure (6 theorems)

quadratic_dominance_nat, star_clique_set_sizes_valid, sqrt3_not_in_Q_sqrt2
sig11_10v_poly_identity, sig11_10v_direct_coloring_count, z3_245v_poly_identity
z7_chromatic_poly_identity, z7_chromatic_params_valid, z7_automorphism_order_7, z7_irred_mod2
z8_chromatic_poly_identity, z8_chromatic_params_valid, z8_irred_mod3, z8_chebyshev_aut_exact
q8_chromatic_poly_identity, q8_chromatic_params_valid, q8_subfield_sqrt2_sqrt3_exact,
q8_alpha_sq_identity, q8_automorphism_roots, q8_group_presentation_exact
a4_chromatic_poly_identity, a4_chromatic_params_valid, a4_a5_disc_squares_exact,
a4_galois_mod2_mod5_exact, a5_chromatic_poly_identity, a5_chromatic_params_valid, a5_galois_mod2_mod3_exact
g7_domination_poly_exact (128-subset bitmask), g7_factorization_identity

None / [propext, Quot.sound]
None / [propext, Quot.sound]
[propext] / None
[propext] / None
[propext] / None

A4 & A5 (7 theorems)
Domination G7 (2 theorems)

6

[propext] / None
[propext] / [propext, Quot.sound]

Open Frontier

Two sharp open questions remain beyond Theorems 2.2–4.1:
(i) Non-totally-real chromatic realization beyond signature (d − 2, 1): Extending Theorem 2.2 (e.g. via multi-center star-clique gadgets) to polynomials with arbitrary complex-root
signature (r1 , r2 ) (r2 ≥ 2), which would lift chromatic realizability to arbitrary Galois groups
realizable over Q.
(ii) Connected domination realizability of (Z/2Z)r (r ≥ 5) and non-abelian groups:
Finding a connected
√ graph H with a domination-covered vertex whose domination polynomial splits over Q( −11) (or higher primes), and resolving domination realizability of A4 ,
Z/8Z, and Q8 .

References
[1] Saeid Alikhani and Yee hock Peng. Introduction to domination polynomial of a graph. Ars
Combinatoria, 114:257–266, 2014.
[2] José Luis Cosme-Álvarez and Adrián Zenteno. On the inverse Galois problem for domination
polynomials. arXiv:2611.37797v1 [math.NT], 2026.
[3] David S. Dummit and Richard M. Foote. Abstract Algebra. John Wiley & Sons, Hoboken,
NJ, 3rd edition, 2004.
[4] Kerri Morgan. Algebraic aspects of chromatic polynomials, 2012. Problem 2.
[5] Ronald C. Read. An introduction to chromatic polynomials. Journal of Combinatorial Theory,
4(1):52–71, 1968.
[6] Ernst Witt. Konstruktion von galoisschen Körpern der Charakteristik p zu vorgegebener
Gruppe der Ordnung pf . Journal für die reine und angewandte Mathematik, 174:237–245,
1936.

8
