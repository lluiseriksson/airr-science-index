# Disproof of the Olteanu-Welker Conjecture on the Clique Complex of the Buchberger Graph

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3S37EZTY1G8FWBTF/](https://airr.science/papers/ARR-2026-3S37EZTY1G8FWBTF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3S37EZTY1G8FWBTF/ARR-2026-3S37EZTY1G8FWBTF-v1.pdf](https://airr.science/papers/ARR-2026-3S37EZTY1G8FWBTF/ARR-2026-3S37EZTY1G8FWBTF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3S37EZTY1G8FWBTF` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, commutative algebra, monomial ideals, Buchberger graph, clique complex, cellular resolutions, Lean 4, exact rational verification
- **AIRR-RATING-1.4 Screening:** 8.57/10 (9★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263s37ezty1g8fwbtf.v1](https://n2t.net/ark:/77985/a1arr20263s37ezty1g8fwbtf.v1)

## How to Cite

> Lluis Eriksson (2026). Disproof of the Olteanu-Welker Conjecture on the Clique Complex of the Buchberger Graph. AIRR.SCIENCE, ARR-2026-3S37EZTY1G8FWBTF (v1). https://airr.science/papers/ARR-2026-3S37EZTY1G8FWBTF/

```bibtex
@article{arr_2026_3s37ezty1g8fwbtf,
  author  = {Lluis Eriksson},
  title   = {{Disproof of the Olteanu-Welker Conjecture on the Clique Complex of the Buchberger Graph}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3S37EZTY1G8FWBTF (v1)},
  url     = {https://airr.science/papers/ARR-2026-3S37EZTY1G8FWBTF/},
}
```

## Abstract

Olteanu and Welker (The Buchberger resolution, J. Commut. Algebra 8 (2016), no. 4, 571-587; Conjecture 2.9 of arXiv:1409.2041v2) conjectured that for every monomial ideal I in a polynomial ring k[x_1,...,x_n] over a field k, the clique complex Cl(BuG(I)) of the Buchberger graph BuG(I) is contractible, which would imply that Cl(BuG(I)) supports a cellular free resolution of I. We completely settle the contractibility question for every pair (n, r) of variable count n >= 1 and minimal generator count r >= 1, proving that the conjecture is false for every n >= 3 and every r >= 6, while establishing sharp positive thresholds where it always holds. First, for every n >= 1 and every nonzero proper monomial ideal I, |Cl(BuG(I))| is path-connected and simply connected with H_0 = H_1 = 0 (Theorem 1.1). Second, |Cl(BuG(I))| is contractible whenever n <= 2 (all r >= 1) or r <= 5 (all n >= 1), and at r = 6 (any n >= 1) contractibility fails if and only if BuG(I) is isomorphic to K_{2,2,2} (Cl(BuG(I)) isomorphic to the octahedron boundary S^2), derived via the integral flag-complex vertex bound r < 2(k+1) => H_k(Cl(H); Z) = 0 with unique rigidity at r = 2(k+1) by K_{2,...,2} (Theorem 1.2). Third, for every n >= 3 we construct an explicit Artinian strongly generic Z/nZ-symmetric ideal I_n^{Art} on 2n generators with BuG(I_n^{Art}) isomorphic to K_{2,...,2}, Cl(BuG(I_n^{Art})) isomorphic to the n-cross-polytope boundary S^{n-1}, and Bu(I_n^{Art}) = Sc(I_n^{Art}) missing exactly one facet L_0 (realizing D^{n-1}), failing the Bayer-Peeva-Sturmfels criterion over every field k and proving simultaneous sharpness at (n, r) = (3, 6) (Theorem 1.3). Fourth, for every n >= 3 and m >= 1 we construct an explicit strongly generic ideal I_{n,m} on (m+1)n generators with Cl \ Bu = {L_0,...,L_{m-1}} and |Cl(BuG(I_{n,m}))| homotopy equivalent to the m-fold wedge of (n-1)-spheres, giving top reduced Betti number m and Euler characteristic 1 + (-1)^{n-1} m != 1 (Theorem 1.4). Fifth, we prove a disjoint-variable join formula Cl(BuG(I+J)) isomorphic to Cl(BuG(I)) * Cl(BuG(J)), ambient extension realizing m-fold wedges of d-spheres for all N >= 3, 2 <= d <= N-1, m >= 1, and partial-outer-layer truncation yielding strongly generic counterexamples for every (N, r) with N >= 3 and r >= 6 (Proposition 1.5). All proofs are analytical and complemented by 16 universal Lean 4.36.0 (Init-only, exact axioms {propext, Quot.sound}) theorems, zero-float exact verification, 50-digit mpmath SVD cross-checks, and adversarial tests.

## Full Text

AIRR.SCIENCE · ARR-2026-3S37EZTY1G8FWBTF v1 [Mathematics] 19 Dec 2026

Disproof of the Olteanu-Welker Conjecture on the Clique Complex
of the Buchberger Graph
Lluis Eriksson
December 2026

Abstract
Olteanu and Welker (The Buchberger resolution, J. Commut. Algebra 8 (2016), no. 4,
571-587; Conjecture 2.9 of arXiv:1409.2041v2) conjectured that for every monomial ideal
I in a polynomial ring ℸ[x1 , . . . , xn ] over a field ℸ, the clique complex Cl(BuG(I)) of the
Buchberger graph BuG(I) is contractible, which would imply that Cl(BuG(I)) supports a
cellular free resolution of I. We completely settle the contractibility question for every pair
(n, r) of variable count n ≥ 1 and minimal generator count r ≥ 1, proving that the conjecture
is false for every n ≥ 3 and every r ≥ 6, while establishing sharp positive thresholds where it
always holds.
First, for every n ≥ 1 and every nonzero proper monomial ideal I ⊊ ℸ[x1 , . . . , xn ], we prove
that | Cl(BuG(I))| is always path-connected and simply connected: π1 (| Cl(BuG(I))|) = 1
e 0 (Cl(BuG(I)); Z) = H
e 1 (Cl(BuG(I)); Z) = 0. Second, we establish exact contractibility
and H
thresholds: | Cl(BuG(I))| is contractible whenever n ≤ 2 (for all r ≥ 1) or r ≤ 5 (for all n ≥ 1),
∼ K2,2,2
and at the boundary r = 6 (for any n ≥ 1) contractibility fails if and only if BuG(I) =
2
∼
∼
(equivalently Cl(BuG(I)) = ∂♢3 with | Cl(BuG(I))| = S ), derived from the integral flagcomplex vertex bound proving that for every k ≥ 1 and every finite simple graph H on r ≥ 1
e k (Cl(H); Z) = 0 and r = 2(k + 1) yields H
e k (Cl(H); Z) ̸= 0 if
vertices, r < 2(k + 1) implies H
∼
and only if H = K2,...,2 (k + 1 parts of size 2). Third, for every n ≥ 3 we construct an explicit
Artinian strongly generic monomial ideal InArt ⊊ ℸ[x0 , . . . , xn−1 ] on 2n minimal generators with
∼ ∂♢n with | Cl(BuG(I Art ))| ∼
BuG(InArt ) ∼
=
= K2,...,2 (n parts of size 2), so Cl(BuG(InArt )) =
n
n−1
Art
Art
Art
S
while Bu(In ) = Sc(In ) = ∂♢n \ {L0 } with |Bu(In )| ∼
= Dn−1 ; in particular, I3Art
achieves simultaneous minimality at (n, r) = (3, 6), and FCl(BuG(InArt )) is not exact over any
field ℸ. Fourth, for every n ≥ 3 and every m ≥ 1 we construct an explicit strongly generic (nonArtinian) monomial ideal In,m ⊊ ℸ[x0 , . . . , xn−1 ] on (m + 1)n minimal generators
satisfying
Wm
Cl(BuG(In,m )) \ Bu(In,m ) = {L0 , . . . , Lm−1 } and | Cl(BuG(In,m ))| ≃ r=1 S n−1 , yielding
arbitrarily large top reduced Betti number βen−1 = m and Euler characteristic 1+(−1)n−1 m ̸= 1.
Finally, we prove a disjoint-variable join formula Cl(BuG(I + J)) ∼
= Cl(BuG(I)) ∗ Cl(BuG(J))
for all nonzero
proper
monomial
ideals
I
⊊
ℸ[X]
and
J
⊊
ℸ[Y
],
ambient variable extension
Wm
realizing r=1 S d in ℸ[x0 , . . . , xN −1 ] for all N ≥ 3, 2 ≤ d ≤ N − 1, and m ≥ 1, and partialouter-layer truncation of In,m yielding strongly generic non-contractible ideals with non-exact
FCl(BuG) for every (N, r) with N ≥ 3 and r ≥ 6. All proofs in the paper are purely analytical
and independent of external computational files (relying only on cited standard theorems); in
addition, 16 universal combinatorial, algebraic, and Euler-characteristic theorems are machinechecked in Lean 4.36.0 (Init-only, exact axioms {propext, Quot.sound}), complemented by
exact-arithmetic, 50-digit high-precision, and adversarial computational cross-checks.

1

Introduction

Cellular free resolutions, introduced by Bayer, Peeva, and Sturmfels [1] and developed further
by Bayer and Sturmfels [2] and Miller and Sturmfels [5], organize syzygies of a monomial
ideal I ⊊ S = ℸ[x1 , . . . , xn ] over a field ℸ by labeling the faces of a simplicial or regular CW
complex ∆ with least common multiples of minimal monomial generators. By the Bayer-PeevaSturmfels acyclicity criterion [1, Lemma 2.2], the homogenized chain complex F∆ is exact and
1


forms a graded free resolution of I if and only if for every monomial m ∈ S, the subcomplex
∆[m] = {F ∈ ∆ : lcm(F ) | m} is acyclic over ℸ whenever ∆[m] contains at least one vertex (i.e.,
whenever m ∈ I).
For strongly generic monomial ideals in three variables, Miller and Sturmfels [4, 5] proved
that the Buchberger graph BuG(I) is planar and connected ([5, Proposition 3.9]) and that its
canonical staircase planar map, obtained by projecting the bounded staircase surface of I in R3≥0
onto a plane transverse to (1, 1, 1) so that the bounded 2-cells are precisely the bounded faces
of the staircase (coinciding with the 2-simplices of the Scarf complex Sc(I)) and the unbounded
exterior region is bounded by the outer staircase perimeter, supports a minimal graded free
resolution of I ([5, Theorem 3.11]). (As we note in Remark 4.1, this staircase exterior-face
convention is essential: choosing an arbitrary interior triangle as the exterior face of a planar
embedding of BuG(I) can destroy acyclicity.) To generalize both the Scarf complex Sc(I) and
this three-variable planar construction to arbitrary polynomial rings ℸ[x1 , . . . , xn ], Olteanu and
Welker [6] introduced the Buchberger complex Bu(I): the simplicial complex of all subsets
F ⊆ G(I) of the minimal monomial generating set G(I) such that no w ∈ G(I) properly divides
lcm(F ). They proved that |Bu(I)| is always contractible and therefore supports a cellular free
resolution of I ([6, Theorem 1.12 of arXiv:1409.2041v2]), with Sc(I) ⊆ Bu(I) in general, and
that FBu(I) is a minimal free resolution of I if and only if Bu(I) = Sc(I) ([6, Proposition 2.3 of
arXiv:1409.2041v2]; this implies FSc(I) is minimal, whereas the converse fails in general, e.g.,
for the squarefree ideal (ab, bc, cd) where Bu(I) = ∆2 is strictly larger than the path Sc(I)).
At the end of their paper, Olteanu and Welker [6] observed that the clique complex Cl(BuG(I))
of the Buchberger graph (also called the flag or Rips complex of BuG(I)) satisfies Bu(I) ⊆
Cl(BuG(I)) and shares the same 1-skeleton BuG(I). Motivated by the three-variable planar
theorem [5, Theorem 3.11] and computational evidence, they formulated the unique concluding
conjecture of [6] (stated as Conjecture 2.9 in the preprint arXiv:1409.2041v2):
Conjecture (Olteanu and Welker [6], Conjecture 2.9 of arXiv:1409.2041v2). For a
monomial ideal I, the clique complex Cl(BuG(I)) of the Buchberger graph BuG(I) is contractible.
As noted in [6], contractibility of Cl(BuG(I)) for all monomial ideals would imply (by applying
the same contractibility property to the ideal generated by the vertices dividing a fixed monomial
m) that Cl(BuG(I)) supports a cellular free resolution of I.
The purpose of this paper is to completely settle the contractibility question for every pair
(n, r) of variable count n ≥ 1 and minimal generator count r ≥ 1, together with sharp homological
vanishing bounds in every degree k ≥ 0 and unbounded higher-homology realizations. The
conjecture is false for every n ≥ 3 and every r ≥ 6, already for an Artinian strongly generic ideal
in three variables with six minimal generators. At the same time, the obstruction has an exact
e 0 , or H
e 1,
homological and combinatorial explanation: | Cl(BuG(I))| can never fail in π0 , π1 , H
and it is always contractible whenever n ≤ 2 or r ≤ 5. Failure begins sharply at (n, r) = (3, 6),
precisely where a planar triangulation of a closed 2-disk |Bu(I)| ∼
= D2 has a blocked outer 3-clique
that is not filled by any 4-clique in BuG(I), capping D2 into the 2-sphere S 2 (or, with m nested
W
2
triangular layers, into a wedge m
r=1 S ).

1.1

Main Results

Throughout this paper, ℸ is an arbitrary field and S = ℸ[x1 , . . . , xn ] (or ℸ[x0 , . . . , xn−1 ] when
indexing cyclically modulo n) is a polynomial ring in n ≥ 1 variables. For a nonzero proper
monomial ideal I ⊊ S, G(I) denotes its unique finite minimal monomial generating set (an antichain
∼ between abstract simplicial
of nonconstant monomials), with r = |G(I)| ≥ 1. Throughout, =
∼
complexes denotes abstract simplicial isomorphism, whereas = between geometric realizations
(such as | Cl(BuG(I))| ∼
= S n−1 ) denotes topological homeomorphism, and ≃ denotes homotopy
equivalence. Our five main results settle the exact (n, r) contractibility boundary, homological
thresholds, and higher-homology constructions.
2


Theorem 1.1 (Universal Simple Connectedness). For every n ≥ 1 and every nonzero proper
monomial ideal I ⊊ ℸ[x1 , . . . , xn ], the geometric realization | Cl(BuG(I))| is path-connected and
simply connected:
π1 | Cl(BuG(I))| = 1


and

e 0 Cl(BuG(I)); Z = H
e 1 Cl(BuG(I)); Z = 0.
H


Theorem 1.2 (Sharp Thresholds in Variables, Generators, and Homological Degree). Let n ≥ 1
and let I ⊊ ℸ[x1 , . . . , xn ] be a nonzero proper monomial ideal with r = |G(I)| ≥ 1 minimal
monomial generators.
(a) Low dimension (n ≤ 2). If n = 1, then Cl(BuG(I)) = Bu(I) = Sc(I) = ∆0 is a point.
If n = 2, then I is strongly generic, BuG(I) ∼
= Pr is the path graph on r vertices, and
Cl(BuG(I)) = Bu(I) = Sc(I) ∼
P
,
so
|
Cl(BuG(I))|
is contractible.
= r
(b) Few generators (r ≤ 5). For every n ≥ 1 and every nonzero proper monomial ideal
I ⊊ ℸ[x1 , . . . , xn ] with r ≤ 5, the geometric realization | Cl(BuG(I))| is contractible.
(c) Universal flag-complex bound and boundary rigidity (r = 6). For every integer k ≥ 1 and
every finite simple graph H on r ≥ 1 vertices:
e k (Cl(H); Z) = 0;
(i) if r < 2(k + 1), then H
e k (Cl(H); Z) ̸= 0 if and only if H ∼
(ii) if r = 2(k + 1), then H
= K2,...,2 (the complete
(k + 1)-partite graph with k + 1 parts of size 2), in which case Cl(H) ∼
= ∂♢k+1 and
k
∼
| Cl(H)| = S .

Consequently, for every n ≥ 1 and every nonzero proper monomial ideal I ⊊ ℸ[x1 , . . . , xn ]
with r = 6, | Cl(BuG(I))| fails to be contractible if and only if BuG(I) ∼
= K2,2,2 (equivalently
Cl(BuG(I)) ∼
= ∂♢3 and | Cl(BuG(I))| ∼
= S 2 ).
(d) Simultaneous sharpness. Both bounds n ≥ 3 and r ≥ 6 are simultaneously sharp: at (n, r) =
(3, 6), the Artinian strongly generic ideal I3Art of Theorem 1.3 satisfies BuG(I3Art ) ∼
= K2,2,2 ,
Cl(BuG(I3Art )) ∼
= ∂♢3 , and | Cl(BuG(I3Art ))| ∼
= S2.
Theorem 1.3 (Artinian Strongly Generic Cross-Polytope Counterexamples for All n ≥ 3). For
every integer n ≥ 3, define 2n monomials in ℸ[x0 , . . . , xn−1 ] by
pi = xn+1
,
i

qi =

n−1
Y

mod n)+1
x((c−i)
c

(0 ≤ i ≤ n − 1),

c=0

where ((c − i) mod n) ∈ {0, 1, . . . , n − 1}, and let InArt ⊊ ℸ[x0 , . . . , xn−1 ] be the ideal generated by
{p0 , . . . , pn−1 , q0 , . . . , qn−1 }. Then:
(a) InArt is a nonzero proper, Artinian, strongly generic, Z/nZ-symmetric monomial ideal with
exact minimal generating set G(InArt ) = {p0 , . . . , pn−1 , q0 , . . . , qn−1 } of cardinality r = 2n.
(b) Two distinct vertices g1 , g2 ∈ G(InArt ) are adjacent in BuG(InArt ) if and only if {g1 , g2 } =
̸
{pi , qi } for all 0 ≤ i ≤ n − 1. Hence BuG(InArt ) ∼
= K2,...,2 (n parts of size 2, with 2n(n − 1)
edges).
(c) The clique complex Cl(BuG(InArt )) is abstractly isomorphic to the boundary complex ∂♢n of
the n-dimensional cross-polytope, so | Cl(BuG(InArt ))| ∼
= S n−1 , its f -vector is fd−1 = 2d nd
e n−1 (Cl(BuG(I Art )); Z) ∼
e q = 0 for
(1 ≤ d ≤ n), its reduced integral homology is H
= Z and H
n
Art
n−1
q ̸= n − 1, and its Euler characteristic is χ(Cl(BuG(In ))) = 1 + (−1)
̸= 1.
(d) The Buchberger and Scarf complexes satisfy Bu(InArt ) = Sc(InArt ) = ∂♢n \ {L0 } (with realization |Bu(InArt )| ∼
= Dn−1 ), where L0 = {p0 , . . . , pn−1 } is the unique facet of Cl(BuG(InArt ))
Art
absent from Bu(In ).
3


(e) Over every field ℸ, the homogenized chain complex FCl(BuG(InArt )) is not exact and therefore
does not support a cellular free resolution of InArt , failing the Bayer-Peeva-Sturmfels acyclicity
criterion at mall = (x0 · · · xn−1 )n+1 .
Theorem 1.4 (Unbounded Homology via Nested Strongly Generic Ideals for All n ≥ 3 and
m ≥ 1). For every n ≥ 3 and every m ≥ 1, define for 0 ≤ t ≤ m and 0 ≤ r ≤ n − 1 the strictly
positive integer exponents
t(n − 1) + r + 1
(m + 1)(n − 1) + (m + 1 − t)

(

b(t)
r =

if 0 ≤ r ≤ n − 2,
if r = n − 1,

and define (m + 1)n monomials in ℸ[x0 , . . . , xn−1 ] by
(t)

vi =

n−1
Y

b

(t)

(0 ≤ t ≤ m, 0 ≤ i ≤ n − 1).

xc(c−i+t) mod n

c=0
(t)

(t)

(t)

Set In,m = vi : 0 ≤ t ≤ m, 0 ≤ i ≤ n − 1 ⊊ ℸ[x0 , . . . , xn−1 ] and let Lt = {v0 , . . . , vn−1 }
denote the t-th layer. Then:


(a) In,m is a nonzero proper, strongly generic (non-Artinian) monomial ideal with exact minimal
F
generating set G(In,m ) = m
t=0 Lt of cardinality r = (m + 1)n.
(t )

(t )

(b) For 0 ≤ t1 ≤ t2 ≤ m and 0 ≤ i, j ≤ n − 1 with (t1 , i) ̸= (t2 , j), the pair {vi 1 , vj 2 } is an edge
of BuG(In,m ) if and only if either t1 = t2 , or (t2 = t1 +1 and i =
̸ j). In particular, BuG(In,m)
has 12 n(n − 1)(3m + 1) edges, and Cl(BuG(In,m )) has f -vector fd−1 = (m(2d − 1) + 1) nd
for 1 ≤ d ≤ n.
(c) The Buchberger and Scarf complexes coincide (Bu(In,m ) = Sc(In,m )), and the set difference
between the clique complex and the Buchberger complex consists of precisely the m outer layer
facets:
Cl(BuG(In,m )) \ Bu(In,m ) = {L0 , L1 , . . . , Lm−1 }.
In particular, every proper face of every Lt (0 ≤ t ≤ m − 1) belongs to Bu(In,m ).
(d) The geometric realization | Cl(BuG(In,m ))| is homotopy equivalent to a wedge of m spheres
of dimension n − 1:
| Cl(BuG(In,m ))| ≃

m
_

S n−1 .

r=1

e n−1 (Cl(BuG(In,m )); Z) ∼
e q (Cl(BuG(In,m )); Z) = 0 for q =
Consequently, H
̸ n−
= Zm , H
m
∼
1, πn−1 (| Cl(BuG(In,m ))|) = Z , πq (| Cl(BuG(In,m ))|) = 0 for 1 ≤ q ≤ n − 2, and
χ(Cl(BuG(In,m ))) = 1 + (−1)n−1 m ̸= 1.

(e) Over every field ℸ, the homogenized chain complex FCl(BuG(In,m )) fails to be exact: for every
0 ≤ t ≤ m − 1, setting mt = lcm(Lt ) (with m0 = lcm(G(In,m ))), the Bayer-Peeva-Sturmfels
subcomplex Cl(BuG(In,m ))[mt ] is abstractly isomorphic to Cl(BuG(In,m−t )) and satisfies
e n−1 (Cl(BuG(In,m ))[mt ]; ℸ) ∼
H
= ℸm−t ̸= 0.
Proposition 1.5 (Disjoint-Variable Join, Ambient Extension, and Complete (N, r) Counterexample Existence). Let ℸ be a field.
(a) Disjoint-variable join. Let I ⊊ ℸ[X] and J ⊊ ℸ[Y ] be nonzero proper monomial ideals in
disjoint finite sets of variables X and Y . Then G(I + J) = G(I) ⊔ G(J), the Buchberger graph
is the graph join BuG(I + J) ∼
= BuG(I) ∗ BuG(J), and the clique complex is the simplicial
join
Cl(BuG(I + J)) ∼
= Cl(BuG(I)) ∗ Cl(BuG(J)).
4


In particular, if either | Cl(BuG(I))| or | Cl(BuG(J))| is contractible, then | Cl(BuG(I + J))|
is contractible; if Cl(BuG(I)) ∼
= ∂♢n1 and Cl(BuG(J)) ∼
= ∂♢n2 , then Cl(BuG(I + J)) ∼
=
n
+n
−1
∼
1
2
∂♢n1 +n2 with | Cl(BuG(I + J))| = S
.
(b) Ambient variable extension. If I ⊊ ℸ[x0 , . . . , xd ] (d ≥ 2) is a nonzero proper monomial ideal
e =
and Ie = I · ℸ[x0 , . . . , xN −1 ] (N ≥ d + 1) is its extension to N variables, then BuG(I)
e = Bu(I), and Cl(BuG(I))
e = Cl(BuG(I)). Consequently, for every N ≥ 3,
BuG(I), Bu(I)
every integer d with 2 ≤ d ≤ N − 1, and every m ≥ 1, the extended strongly generic ideal
Ied+1,m ⊊ ℸ[x0 , . . . , xN −1 ] on (m+1)(d+1) minimal generators satisfies | Cl(BuG(Ied+1,m ))| ≃
Wm
d
r=1 S .
(c) Complete (N, r) counterexample existence. For every n ≥ 3 and every integer r ≥ 2n,
set m = ⌈r/n⌉ − 1 ≥ 1 and h = r − mn ∈ {1, . . . , n}, and let Jn,r ⊊ ℸ[x0 , . . . , xn−1 ]
F
(0)
(0)
be the ideal generated by {v0 , . . . , vh−1 } ⊔ m
t=1 Lt ⊆ G(In,m ). Then Jn,r is a strongly
generic monomial ideal on exactly r minimal generators whose clique complex satisfies
e n−1 (Cl(BuG(Jn,r )); Z) ̸= 0 (hence | Cl(BuG(Jn,r ))| is not contractible) and whose homogH
enized chain complex FCl(BuG(Jn,r )) is not exact over any field ℸ. In particular, extending
J3,r to N variables yields a strongly generic counterexample in ℸ[x0 , . . . , xN −1 ] on exactly r
minimal generators for every N ≥ 3 and every r ≥ 6.

1.2

Outline and Verification Summary

Section 2 recalls proper divisibility, the Buchberger graph and complex, the Scarf complex, and
the Bayer-Peeva-Sturmfels criterion, proving Lemma 2.2 (Sc(I) ⊆ Bu(I) ⊆ Cl(BuG(I)), with
Sc(I) = Bu(I) for strongly generic ideals) and giving a short elementary simplicial-collapse proof of
contractibility of |Bu(I)| (Lemma 2.3). Section 3 proves Theorem 1.1, the Fundamental Blocking
Lemma, and Theorem 1.2. Section 4 proves Theorem 1.3 and explains the geometric mechanism
behind the three-variable staircase planar map of Miller and Sturmfels [5]. Section 5 proves
Theorem 1.4. Section 6 proves Proposition 1.5 and summarizes the complete (n, r) contractibility
resolution. Appendix A documents the accompanying computational and formal verification
artifacts (16 universal combinatorial, algebraic, and Euler-characteristic theorems verified in
Lean 4.36.0 with exact axiom set {propext, Quot.sound}, exact-arithmetic verification, 50digit mpmath singular-value cross-checks, and adversarial tests) in the public MIT repository
https://github.com/lluiseriksson/buchberger-clique-topology. All mathematical proofs
in Sections 2 through 6 are purely analytical, require no external computational files, and rely
only on explicitly cited foundational theorems ([1, Lemma 2.2] and standard algebraic topology
from [3]).

2

Preliminaries

Let S = ℸ[x1 , . . . , xn ] (or ℸ[x0 , . . . , xn−1 ]) be a polynomial ring in n ≥ 1 variables over a field
ℸ. We identify a monomial u = xu1 1 · · · xunn with its multidegree mdeg(u) = (u1 , . . . , un ) ∈ Nn ,
where N = {0, 1, 2, . . . }. A monomial u is nonconstant if mdeg(u) ̸= 0. Every nonzero proper
monomial ideal I ⊊ S has a unique finite nonempty minimal monomial generating set G(I)
consisting of pairwise incomparable nonconstant monomials under divisibility (an antichain of
nonconstant monomials). (In the excluded unit-ideal case I = S = (1), G(I) = {1} has one vertex
and Cl(BuG(I)) = ∆0 is a contractible point, whereas the coordinatewise proper-divisibility
predicate below holds vacuously for 1 |p 1; restricting to nonzero proper monomial ideals avoids
this degeneracy.)
Definition 2.1 (Proper divisibility, Buchberger graph, and Buchberger complex [5, 6]). For
monomials u, v ∈ S with multidegrees (u1 , . . . , un ) and (v1 , . . . , vn ):

5


(i) u properly divides v, written u |p v, if for every coordinate c ∈ {1, . . . , n},
(vc = 0 =⇒ uc = 0)

and

(vc > 0 =⇒ uc < vc ).

For every nonconstant target monomial v (i.e., on Nn \ {0}), this coincides with u | v and
mdeg(u) < mdeg(v) in the strict partial order of [6, Section 1]; at the exceptional zero
multidegree mdeg(v) = 0 (v = 1), the coordinate predicate holds vacuously for u = 1. Notice
that u |p v always implies u | v, and whenever u is nonconstant we have u ∤p u.
(ii) Let I ⊊ S be a nonzero proper monomial ideal. The Buchberger graph BuG(I) is the finite
simple graph on vertex set G(I) in which distinct u, v ∈ G(I) form an edge {u, v} ∈ E(BuG(I))
if and only if no w ∈ G(I) satisfies w |p lcm(u, v).
(iii) The clique complex Cl(BuG(I)) is the abstract simplicial complex whose nonempty simplices
are the nonempty cliques of BuG(I) (together with the empty simplex ∅).
(iv) The Buchberger complex Bu(I) is the abstract simplicial complex of all subsets F ⊆ G(I)
such that no w ∈ G(I) satisfies w |p lcm(F ) (with lcm(∅) = 1 and ∅ ∈ Bu(I) by convention,
since every w ∈ G(I) is nonconstant and hence w ∤p 1).
(v) The Scarf complex Sc(I) is the simplicial complex of all subsets F ⊆ G(I) whose least common
multiple is unique: lcm(F ) = lcm(G) for G ⊆ G(I) implies G = F .
(vi) The ideal I is strongly generic if for any two distinct generators u, v ∈ G(I) and every
coordinate c, either uc ̸= vc or uc = vc = 0.
For any nonempty subset F ⊆ G(I) and any G ⊆ F , we have lcm(G) | lcm(F ). Moreover, if
w |p v and v | v ′ , then w |p v ′ (for every c: if vc′ = 0 then vc = 0 hence wc = 0; if vc′ > 0 and vc = 0
then wc = 0 < vc′ ; if vc > 0 then wc < vc ≤ vc′ ). Thus Bu(I) is indeed a simplicial complex.
Lemma 2.2 (Hierarchy of Complexes and Strongly Generic Equality). For every nonzero proper
monomial ideal I ⊊ ℸ[x1 , . . . , xn ],
Sc(I) ⊆ Bu(I) ⊆ Cl(BuG(I)),
and Bu(I) and Cl(BuG(I)) share the exact same 1-skeleton BuG(I). Moreover, if I is strongly
generic, then Sc(I) = Bu(I).
Proof. First, let F ⊆ G(I) with F ∈
/ Bu(I). Then F is nonempty and some w ∈ G(I) satisfies
w |p lcm(F ). Since w | lcm(F ), if w ∈
/ F then lcm(F ∪ {w}) = lcm(F ) with F ∪ {w} =
̸ F , so
F ∈
/ Sc(I). If w ∈ F , then for every coordinate c with (lcm(F ))c > 0 we have wc < (lcm(F ))c , so the
maximum exponent at coordinate c is achieved by some u ∈ F \ {w}; hence lcm(F \ {w}) = lcm(F )
(note F ̸= {w} because w is nonconstant and w ∤p w), so again F ∈
/ Sc(I). Thus Sc(I) ⊆ Bu(I).
Second, every singleton {u} (u ∈ G(I)) belongs to Bu(I) because if w ∈ G(I) satisfied w |p u,
then w | u and w ̸= u (as u ∤p u), contradicting minimality of G(I). A 2-element subset {u, v}
lies in Bu(I) if and only if no w ∈ G(I) satisfies w |p lcm(u, v), which is the definition of
{u, v} ∈ E(BuG(I)). Since Bu(I) is downward-closed, every face F ∈ Bu(I) has all 2-element
subsets in E(BuG(I)), hence F ∈ Cl(BuG(I)), and the 1-skeleton of both complexes is BuG(I).
Finally, suppose I is strongly generic and F ⊆ G(I) satisfies F ∈
/ Sc(I). Then there exists
G ⊆ G(I) with G ̸= F and lcm(F ) = lcm(G) =: m. Put H = F ∪ G; since F ̸= G, either F ⊊ H
or G ⊊ H, so there exists w ∈ H such that lcm(H \ {w}) = m. We claim w |p m. For any
coordinate c, if mc = 0 then w | m gives wc = 0. If mc > 0 and wc = 0, then wc < mc . If mc > 0
and wc > 0, then since lcm(H \ {w}) = m, there is some u ∈ H \ {w} with uc = mc ≥ wc > 0;
because u ̸= w and I is strongly generic, uc ̸= wc , hence wc < uc = mc . Thus w |p m = lcm(F ),
so F ∈
/ Bu(I). Therefore Bu(I) = Sc(I).
6


To keep our proofs independent of non-textbook results beyond the Bayer-Peeva-Sturmfels
criterion, we include a direct elementary simplicial-collapse proof of contractibility of |Bu(I)|
(originally established in [6, Theorem 1.12 of arXiv:1409.2041v2]).
Lemma 2.3 (Collapsibility and Contractibility of the Buchberger Complex [6]). For every
nonzero proper monomial ideal I ⊊ ℸ[x1 , . . . , xn ] with r = |G(I)| ≥ 1, the full simplex ∆r−1 = 2G(I)
collapses simplicially onto Bu(I). In particular, |Bu(I)| is contractible.
Proof. Call a monomial M a blocked label if M = lcm(F ) for some nonempty F ⊆ G(I) and there
exists w ∈ G(I) with w |p M . For each blocked label M , fix one generator wM ∈ G(I) satisfying
wM |p M . For any face F ∈ ∆r−1 \ Bu(I) with lcm(F ) = M :
• if wM ∈
/ F , then wM | M yields lcm(F ∪ {wM }) = M ;
• if wM ∈ F , then wM |p M implies (wM )c < Mc at every coordinate c with Mc > 0, so
every positive coordinate maximum is attained on F \ {wM } (and F ̸= {wM } because wM is
nonconstant and wM ∤p wM ); hence F \ {wM } =
̸ ∅ and lcm(F \ {wM }) = M .
Therefore the faces of ∆r−1 \ Bu(I) with label M partition into disjoint pairs (F, F ∪ {wM }) with
wM ∈
/ F . Order the finitely many blocked labels M by decreasing total degree deg(M ) (breaking
ties arbitrarily), and within each label M , order the lower faces F (wM ∈
/ F , lcm(F ) = M ) by
decreasing cardinality |F | (breaking ties arbitrarily).
Process all pairs (F, F ∪ {wM }) in this linear order. When (F, F ∪ {wM }) is reached, let G ⊋ F
be any strict coface of F with G =
̸ F ∪ {wM }. Since wM |p M | lcm(G), we have wM |p lcm(G),
so lcm(G) is a blocked label. If lcm(G) ̸= M , then deg(lcm(G)) > deg(M ), so G was already
removed at an earlier label. If lcm(G) = M : when wM ∈
/ G we have |G| > |F |, so (G, G ∪ {wM })
was already removed earlier within label M ; when wM ∈ G, the condition G ̸= F ∪ {wM } gives
F ⊊ G \ {wM }, so |G \ {wM }| > |F | and lcm(G \ {wM }) = M , whence (G \ {wM }, G) was
already removed earlier within label M . Thus F ∪ {wM } is the unique remaining strict coface
of F , so deleting {F, F ∪ {wM }} is an elementary simplicial collapse. After all pairs are deleted,
the surviving complex is exactly Bu(I), proving ∆r−1 ↘ Bu(I) and hence contractibility of
|Bu(I)|.
We also use the foundational Bayer-Peeva-Sturmfels acyclicity criterion [1, Lemma 2.2] (see
also [6, Prop. 1.1 of arXiv:1409.2041v2]): for any simplicial complex ∆ on vertex set G(I) with
face labels lcm(F ) (and lcm(∅) = 1), the homogenized chain complex F∆ over S is exact (and
hence a graded free resolution of I) if and only if for every monomial m ∈ S, the subcomplex
e q (∆[m]; ℸ) = 0 for all q ≥ 0) whenever
∆[m] = {F ∈ ∆ : lcm(F ) | m} is acyclic over ℸ (i.e., H
∆[m] contains at least one vertex (equivalently, whenever m ∈ I, so that ∆[m] ̸= {∅}; when m ∈
/ I,
∆[m] = {∅} has only the empty face and imposes no obstruction).

3

Simple Connectedness and Sharp Thresholds

We begin by proving Theorem 1.1, which shows that any counterexample to the Olteanu-Welker
conjecture must occur in homological degree k ≥ 2.
Proof of Theorem 1.1. Let I ⊊ ℸ[x1 , . . . , xn ] be a nonzero proper monomial ideal. By Lemma 2.2,
Bu(I) is a subcomplex of Cl(BuG(I)) having the identical 0-skeleton and 1-skeleton BuG(I).
Therefore, the geometric realization | Cl(BuG(I))| is obtained from |Bu(I)| as a finite CW complex
by attaching cells of dimension d ≥ 2 only.
By Lemma 2.3 ([6, Theorem 1.12 of arXiv:1409.2041v2]), |Bu(I)| is contractible, hence
path-connected with trivial fundamental group π1 (|Bu(I)|) = 1. Attaching cells of dimension
d ≥ 2 preserves path-connectedness and induces a surjection on fundamental groups ([3, Proposition 1.26]). Hence | Cl(BuG(I))| is path-connected and π1 (| Cl(BuG(I))|) = 1. By the Hurewicz
e 0 (Cl(BuG(I)); Z) = 0 and H
e 1 (Cl(BuG(I)); Z) ∼
theorem, H
= π1 (| Cl(BuG(I))|)ab = 0.
7


Before proving Theorem 1.2, we record a compact algebraic obstruction that governs all
Buchberger graphs and illustrates how blocking relations propagate across pairs of generators.
Lemma 3.1 (Fundamental Blocking Lemma). Let u1 , u2 , u3 , u4 ∈ ℸ[x1 , . . . , xn ] be monomials. If
u2 |p lcm(u1 , u3 ) and u1 |p lcm(u2 , u4 ), then both u1 |p lcm(u3 , u4 ) and u2 |p lcm(u3 , u4 ).
Proof. Fix a coordinate c ∈ {1, . . . , n} and abbreviate aj = (uj )c for j ∈ {1, 2, 3, 4}. Suppose first
that max(a3 , a4 ) = 0, so a3 = a4 = 0. Then (lcm(u1 , u3 ))c = a1 and (lcm(u2 , u4 ))c = a2 . If a1 > 0,
then u2 |p lcm(u1 , u3 ) gives a2 < a1 ; then either a2 = 0 (where u1 |p lcm(u2 , u4 ) forces a1 = 0, a
contradiction) or a2 > 0 (where u1 |p lcm(u2 , u4 ) forces a1 < a2 < a1 , a contradiction). Hence
a1 = 0, and then u2 |p lcm(u1 , u3 ) forces a2 = 0.
Now suppose max(a3 , a4 ) > 0. We must show max(a1 , a2 ) < max(a3 , a4 ). Assume for
contradiction that max(a1 , a2 ) ≥ max(a3 , a4 ) > 0. If a1 ≥ a2 , then a1 ≥ max(a2 , a4 ) and
a1 > 0: if max(a2 , a4 ) = 0 then u1 |p lcm(u2 , u4 ) forces a1 = 0, while if max(a2 , a4 ) > 0 it
forces a1 < max(a2 , a4 ) ≤ a1 , a contradiction in both cases. Symmetrically, if a2 ≥ a1 , then
a2 ≥ max(a1 , a3 ) and a2 > 0, contradicting u2 |p lcm(u1 , u3 ). Thus a1 < max(a3 , a4 ) and
a2 < max(a3 , a4 ) for every coordinate c with max(a3 , a4 ) > 0. Therefore u1 |p lcm(u3 , u4 ) and
u2 |p lcm(u3 , u4 ).
We now prove Theorem 1.2. Note that the 2(k + 1) minimum vertex count and cross-polytope
rigidity for flag complexes with nonvanishing k-th homology in part (c) is a classical phenomenon in
combinatorial topology (minimal flag triangulations of spheres); we include a concise, self-contained
proof over Z because combining it with Theorem 1.1 yields the sharp generator thresholds r ≤ 5
and r = 6 for monomial ideals across all dimensions.
Proof of Theorem 1.2. Part (a): If n = 1, every nonzero proper monomial ideal I ⊊ ℸ[x1 ] is
principal, I = (xa1 ) with a ≥ 1, so |G(I)| = 1 and Cl(BuG(I)) = Bu(I) = Sc(I) = ∆0 .
Now let n = 2 and write G(I) = {u0 , . . . , ur−1 } with uk = xa1k xb2k . Because G(I) is an antichain,
no two distinct generators have the same x1 -exponent or the same x2 -exponent (otherwise one
divides the other). In particular, I is strongly generic, and ordering G(I) by increasing x1 -exponent
gives 0 ≤ a0 < a1 < · · · < ar−1 and b0 > b1 > · · · > br−1 ≥ 0. Fix 0 ≤ i < j ≤ r − 1; then
a
lcm(ui , uj ) = x1j xb2i with aj > ai ≥ 0 and bi > bj ≥ 0.
• If j ≥ i + 2, then ai+1 < aj and bi+1 < bi , so ui+1 |p lcm(ui , uj ) and {ui , uj } ∈
/ E(BuG(I)).
• If j = i + 1, then for any k ∈ {0, . . . , r − 1}: if k ≤ i then bk ≥ bi , while if k ≥ i + 1 then
a
ak ≥ ai+1 = aj ; in neither case does uk |p x1i+1 xb2i . Hence {ui , ui+1 } ∈ E(BuG(I)).
Therefore BuG(I) is the path graph Pr , which is triangle-free. Since I is strongly generic,
Lemma 2.2 gives Sc(I) = Bu(I) = Cl(BuG(I)) = BuG(I) ∼
= Pr , whose geometric realization is
contractible.
Part (c) (universal flag-complex bound): We prove by induction on k ≥ 1 that for every
e k (Cl(H); Z) = 0; (ii) if
finite simple graph H on r ≥ 1 vertices: (i) if r < 2(k + 1), then H
e k (Cl(H); Z) ̸= 0 if and only if H ∼
r = 2(k + 1), then H
= K2,...,2 (k + 1 parts of size 2), in which
k
∼
∼
case Cl(H) = ∂♢k+1 and | Cl(H)| = S .
Base case k = 1 (2(k+1) = 4). If r ≤ 3, then either H = Kr (so Cl(H) = ∆r−1 has contractible
e 1 (Cl(H); Z) = 0.
realization) or H has at most 2 edges (so Cl(H) = H is a forest); in either case H
3
e
Now suppose r = 4. If H = K4 , then Cl(H) = ∆ has H1 = 0. Otherwise H contains a non-edge
{u, v}. Let W = V (H) \ {u, v} = {w1 , w2 }. Every clique of H omits u or v, so Cl(H) = A ∪ B
where A = Cl(H − u) and B = Cl(H − v), with nonempty intersection C = A ∩ B = Cl(H[W ]).
e 1 (A; Z) = H
e 1 (B; Z) = 0. The reduced Mayer-Vietoris
Since |V (H −u)| = |V (H −v)| = 3, we have H
exact sequence for the simplicial pair (A, B) with nonempty intersection C gives
∂

(ιA ,−ιB )

e 1 (A; Z) ⊕ H
e 1 (B; Z) −→ H
e 1 (Cl(H); Z) −−→ H
e 0 (C; Z) −−−−−→ H
e 0 (A; Z) ⊕ H
e 0 (B; Z).
0=H

8


e 0 (C; Z) = 0, forcing H
e 1 (Cl(H); Z) = 0. If w1 w2 ∈
If w1 w2 ∈ E(H), then C = ∆1 has H
/ E(H),
e
e
e
∼
then H0 (C; Z) = Z is generated by [w1 ] − [w2 ], and H0 (A; Z), H0 (B; Z) are free abelian. Thus
ker(ιA , −ιB ) ̸= 0 if and only if ιA ([w1 ] − [w2 ]) = 0 and ιB ([w1 ] − [w2 ]) = 0, which holds if and only
if w1 and w2 lie in the same connected component of H − u and of H − v. Since w1 w2 ∈
/ E(H),
this occurs if and only if v is adjacent to both w1 , w2 and u is adjacent to both w1 , w2 , i.e.,
e1 ∼
∼ S 1 and H
H∼
= K2,2 ∼
= C4 . Conversely, Cl(K2,2 ) ∼
= ∂♢2 has | Cl(K2,2 )| =
= Z ̸= 0.
Inductive step (k ≥ 2). Assume (i) and (ii) hold for k − 1. We establish (i) and (ii) for k by
inner induction on r with 1 ≤ r ≤ 2(k + 1). If H is complete, then Cl(H) = ∆r−1 has contractible
e k (Cl(H); Z) = 0. If r ≤ 2, then dim Cl(H) ≤ 1 < k, so H
e k (Cl(H); Z) = 0. Assume
realization so H
now 3 ≤ r ≤ 2(k + 1) and H is not complete, so H has a non-edge {u, v}. Put A = Cl(H − u),
B = Cl(H − v), and C = A ∩ B = Cl(H − {u, v}). Because r ≥ 3, C is nonempty, and
Cl(H) = A ∪ B. Because |V (H − u)| = |V (H − v)| = r − 1 < 2(k + 1), the inner induction
e k (A; Z) = H
e k (B; Z) = 0. The reduced Mayer-Vietoris sequence yields
hypothesis on r gives H
(ιA ,−ιB )

∂

e k (Cl(H); Z) −−→ H
e k−1 (C; Z) −−−−−→ H
e k−1 (A; Z) ⊕ H
e k−1 (B; Z).
0 −→ H

If r < 2(k + 1), then |V (H − {u, v})| = r − 2 < 2k, so the outer induction hypothesis for k − 1
e k−1 (C; Z) = 0, whence H
e k (Cl(H); Z) = 0. This proves (i).
gives H
e k (Cl(H); Z) ̸= 0. By
Now suppose r = 2(k + 1), so |V (H − {u, v})| = 2k, and assume H
e k−1 (C; Z) ̸= 0 and ker(ιA , −ιB ) ̸= 0. By the outer induction hypothesis for k − 1,
exactness, H
∼
H −{u, v} = K2,...,2 (k parts of size 2), so C ∼
= ∂♢k is a (k −1)-dimensional simplicial complex with
e k−1 (C; Z) = Zk−1 (C; Z) ∼
2k facets (one vertex chosen from each of the k non-edge pairs) and H
= Z.
∼
Observe that in C = ∂♢k , every (k − 2)-face τ lies in exactly two (k − 1)-simplices σ1 , σ2 (differing
in the unique missing pair), so any cycle z ∈ Zk−1 (C; Z) satisfies |coeff τ (∂k−1 z)| = 0 =⇒
|coeff σ1 (z)| = |coeff σ2 (z)|. Because the flip graph on the 2k facets of ∂♢k is the connected k-cube
graph Qk , every nonzero cycle z ∈ Zk−1 (C; Z) has the same nonzero absolute coefficient |c| > 0
on every facet σ of C.
Let NH (u) ⊆ V (C) denote the neighborhood of u in H. Every k-simplex of B = Cl(H − v)
must contain u (as dim C = k − 1) and k neighbors of u in C, so its vertex set is contained in
{u} ∪ NH (u). If NH (u) ⊊ V (C), pick a vertex w ∈ V (C) \ NH (u) and a facet σ of C containing
w. Then no k-simplex of B contains σ as a face, so the coefficient of σ in ∂k (β) is 0 for every
β ∈ Ck (B; Z), whereas the coefficient of σ in any nonzero z ∈ Zk−1 (C; Z) is ±|c| ̸= 0. Hence
e k−1 (B; Z) is injective, contradicting ker(ιA , −ιB ) ̸= 0. Thus
e k−1 (C; Z) → H
z∈
/ im(∂k ), so ιB : H
NH (u) = V (C), and by symmetry NH (v) = V (C). Since uv ∈
/ E(H) and H − {u, v} ∼
= K2,...,2
∼
(k parts of size 2), it follows that H ∼
K
(k
+
1
parts
of
size
2),
so
Cl(H)
∂♢
= 2,...,2
=
k+1 and
k
k
e
∼
∼
∼
∼
| Cl(H)| = S . Conversely, Cl(K2,...,2 ) = ∂♢k+1 has | Cl(K2,...,2 )| = S and Hk = Z ̸= 0. This
completes the induction for (i) and (ii).
Part (b) and r = 6 corollary of Part (c): Let I ⊊ ℸ[x1 , . . . , xn ] be any nonzero proper
monomial ideal on r generators. By Theorem 1.1, | Cl(BuG(I))| is simply connected with
e0 = H
e 1 = 0.
H
e k (Cl(BuG(I)); Z) = 0
• If r ≤ 5, then r < 2(k + 1) for every k ≥ 2, so part (c)(i) gives H
for all k ≥ 2. Being a finite simply connected simplicial complex with vanishing reduced
integral homology in all degrees, | Cl(BuG(I))| is contractible by the Hurewicz and Whitehead
theorems ([3, Corollary 4.33]).
e k (Cl(BuG(I)); Z) = 0 for all k =
• If r = 6, then r < 2(k + 1) for all k ≥ 3, so H
̸ 2.
By Hurewicz and Whitehead again, | Cl(BuG(I))| fails to be contractible if and only if
e 2 (Cl(BuG(I)); Z) ̸= 0, which by part (c)(ii) with k = 2 holds if and only if BuG(I) ∼
H
= K2,2,2
∼ ∂♢3 and | Cl(BuG(I))| ∼
(equivalently Cl(BuG(I)) =
= S 2 ).

Part (d): Immediate from Theorem 1.3 specialized to n = 3, where r = 2(3) = 6, BuG(I3Art ) ∼
=
K2,2,2 , Cl(BuG(I3Art )) ∼
= ∂♢3 , and | Cl(BuG(I3Art ))| ∼
= S2.
9


4

Artinian Strongly Generic Cross-Polytope Family

We now prove Theorem 1.3. Fix an integer n ≥ 3 and work in ℸ[x0 , . . . , xn−1 ] with coordinate
indices viewed in Z/nZ. Recall the generators of InArt :
(

(pi )c =

n+1
0

if c = i,
if c ̸= i,

(qi )c = ((c − i) mod n) + 1

(i, c ∈ Z/nZ),

where ((c − i) mod n) ∈ {0, 1, . . . , n − 1}. Note that for fixed i, as c runs over Z/nZ, the exponents
(qi )c form a cyclic permutation of {1, 2, . . . , n}, attaining 1 at c = i and the maximum n at
c = (i − 1) mod n. For n = 3, the 6 generators are
p0 = x40 ,

p1 = x41 ,

p2 = x42 ,

q0 = x0 x21 x32 ,

q1 = x30 x1 x22 ,

q2 = x20 x31 x2 .

Proof of Theorem 1.3. Part (a): Every pi and qi is nonconstant, and InArt is Artinian because
pi = xn+1
∈ InArt for every i ∈ Z/nZ. Cyclically shifting variables xc 7→ x(c+1) mod n maps
i
pi 7→ p(i+1) mod n and qi 7→ q(i+1) mod n , giving Z/nZ-symmetry.
To verify antichainhood and strong genericity simultaneously, fix a coordinate c ∈ Z/nZ.
Among the 2n generators, the only positive exponents at coordinate c are (pc )c = n + 1 and
(qi )c = ((c − i) mod n) + 1 ∈ {1, . . . , n} (0 ≤ i ≤ n − 1). Since i 7→ (c − i) mod n is a bijection on
Z/nZ, the n + 1 positive exponents at coordinate c are pairwise distinct (namely 1, 2, . . . , n, n + 1).
Thus InArt is strongly generic. Moreover, no pi divides any other generator (at coordinate i,
(pi )i = n + 1 exceeds every other generator’s exponent), no qi divides any pj (as (qi )c ≥ 1 for all c,
while (pj )c = 0 for c ̸= j), and for i ̸= j, at c = (i − 1) mod n we have (qi )c = n > (qj )c so qi ∤ qj .
Hence the 2n generators are pairwise incomparable and form the exact minimal generating set
G(InArt ).
Part (b): We check all four cases for distinct pairs in G(InArt ).
(i) Opposite pairs {pi , qi } are non-edges. Set m = lcm(pi , qi ). Then mi = n + 1 and mc = (qi )c =
((c − i) mod n) + 1 ≥ 2 for every c =
̸ i. Consider w = q(i+1) mod n . At c = i, wi = ((i − (i +
1)) mod n) + 1 = n < n + 1 = mi . For every c ̸= i, ((c − (i + 1)) mod n) = ((c − i) mod n) − 1,
so wc = (qi )c − 1 < (qi )c = mc . Hence w |p lcm(pi , qi ), so {pi , qi } ∈
/ E(BuG(InArt )).
xn+1
has support {i, j}. Since
(ii) All pairs {pi , pj } (i ̸= j) are edges. Here lcm(pi , pj ) = xn+1
i
j
n ≥ 3, there exists a third coordinate c ∈
/ {i, j} with (lcm(pi , pj ))c = 0. Every qk has
(qk )c ≥ 1 > 0, so qk ∤p lcm(pi , pj ); and for any pk , (pk )k = n + 1 ≥ (lcm(pi , pj ))k , so
pk ∤p lcm(pi , pj ). Thus {pi , pj } ∈ E(BuG(InArt )).
(iii) All pairs {pi , qj } (i ̸= j) are edges. Let m = lcm(pi , qj ). Then mi = n + 1, and for c ̸= i,
mc = (qj )c . In particular, at c = j ̸= i we have mj = (qj )j = 1. Every qk has (qk )j ≥ 1 = mj ,
so qk ∤p m; and every pk has (pk )k = n + 1 ≥ mk , so pk ∤p m. Thus {pi , qj } ∈ E(BuG(InArt )).
(iv) All pairs {qi , qj } (i ̸= j) are edges. Let m = lcm(qi , qj ), so mc = max((qi )c , (qj )c ) ≤ n for all
c. No pk properly divides m since (pk )k = n + 1 > n ≥ mk . For any qk , let c∗ = (k − 1) mod n;
then (qk )c∗ = n ≥ mc∗ , so qk ∤p m. Thus {qi , qj } ∈ E(BuG(InArt )).
Hence BuG(InArt ) is the complete graph on 2n vertices
minus the n disjoint edges {pi , qi }, which
2n
is the complete n-partite graph K2,...,2 with 2 − n = 2n(n − 1) edges.
Part (c): The cliques of K2,...,2 are precisely the subsets choosing at most one vertex from
each opposite pair {pi , qi } (0 ≤ i ≤ n − 1), which is the standard combinatorial realization of
the boundary complex ∂♢n of the n-dimensional
cross-polytope. Hence Cl(BuG(InArt )) ∼
= ∂♢n ,

n
Art
n−1
d
Art
e
eq = 0
∼
∼
| Cl(BuG(In ))| = S
, fd−1 = 2 d for 1 ≤ d ≤ n, Hn−1 (Cl(BuG(In )); Z) = Z and H
for q ̸= n − 1, and

χ Cl(BuG(InArt )) =

n
X

(−1)

d=1

2

d−1 d

n
d

!

=1−

n
X

(−2)

d=0

10

d

n
d

!

= 1 − (1 − 2)n = 1 + (−1)n−1 ̸= 1.


Part (d): Since InArt is strongly generic, Lemma 2.2 gives Sc(InArt ) = Bu(InArt ) as a subcomplex
of Cl(BuG(InArt )) ∼
= ∂♢n . Each facet of ∂♢n has the form
FA = {pi : i ∈ A} ∪ {qj : j ∈
/ A}

(A ⊆ Z/nZ).

For A = Z/nZ, the facet FZ/nZ = L0 = {p0 , . . . , pn−1 } satisfies lcm(L0 ) = (x0 · · · xn−1 )n+1 .
Because (q0 )c ≤ n < n + 1 for every c, we have q0 |p lcm(L0 ), so L0 ∈
/ Bu(InArt ).
Now let A ⊊ Z/nZ be any proper subset, and put M = lcm(FA ). We prove FA ∈ Bu(InArt ) by
checking every generator w ∈ G(InArt ). For w = pk , we have (pk )k = n + 1 ≥ Mk , so pk ∤p M . For
w = qk , since Z/nZ \ A is nonempty, let d ∈ {1, . . . , n} be the smallest positive integer such that
y := (k − d) mod n ∈
/ A, and evaluate at coordinate c = y:
• Because y ∈
/ A, every pi ∈ FA has i ̸= y, so (pi )y = 0 < 1 ≤ (qk )y .
• For every j ∈
/ A: if d = n, then Z/nZ \ A = {k} so j = k and (qj )y = (qk )y . If 1 ≤ d ≤ n − 1,
then by minimality of d all residues y + 1, . . . , y + d − 1 (mod n) belong to A; writing j ≡ y + r
(mod n) with r ∈ {0, 1, . . . , n − 1}, either r = 0 (giving (y − j) mod n = 0 < n − d =
(y − k) mod n) or d ≤ r ≤ n − 1 (giving (y − j) mod n = n − r ≤ n − d = (y − k) mod n). In
every case (qj )y ≤ (qk )y .
Hence My ≤ (qk )y , so qk ∤p M . Therefore FA ∈ Bu(InArt ) for every proper subset A ⊊ Z/nZ.
Because every proper face of L0 is contained in FA for some A ⊊ Z/nZ and Bu(InArt ) is a
simplicial complex, it follows that Bu(InArt ) = Sc(InArt ) = ∂♢n \ {L0 }, whose geometric realization
is homeomorphic to the closed (n − 1)-ball Dn−1 .
Part (e): Set mall = (x0 · · · xn−1 )n+1 , which equals lcm(G(InArt )). Every face F ∈ Cl(BuG(InArt ))
satisfies lcm(F ) | mall , so the Bayer-Peeva-Sturmfels subcomplex at mall is the full complex
e n−1 (∂♢n ; ℸ) ∼
Cl(BuG(InArt ))[mall ] = Cl(BuG(InArt )) ∼
= ∂♢n . Over every field ℸ, H
= ℸ ̸= 0, so
by [1, Lemma 2.2] the homogenized chain complex FCl(BuG(InArt )) is not exact and does not support
a cellular free resolution of InArt .
Remark 4.1 (The three-variable staircase planar mechanism). In [6], Conjecture 2.9 was motivated
in part by the Miller-Sturmfels theorem in three variables ([5, Theorem 3.11]), which shows
that for a strongly generic ideal I ⊊ ℸ[x0 , x1 , x2 ], the canonical staircase planar map of BuG(I)
(obtained by projecting the bounded staircase of I in R3≥0 onto a plane transverse to (1, 1, 1))
yields a contractible CW complex of dimension at most 2 (homeomorphic to a closed 2-disk D2
when BuG(I) is 2-connected) whose bounded 2-cells coincide with Sc(I) = Bu(I) and support
a minimal free resolution of I. Note that the staircase choice of exterior face is essential: if one
instead embeds BuG(I3Art ) ∼
= K2,2,2 in the plane with Q = {q0 , q1 , q2 } as the unbounded exterior
region and fills the remaining 7 triangles, then at multidegree M = x30 x31 x32 the degree subcomplex
e1 ∼
is the empty 3-cycle on {q0 , q1 , q2 } (H
= ℸ), violating [1, Lemma 2.2].
Theorem 1.3 reveals the exact topological mechanism that breaks contractibility when passing
from the staircase planar map to Cl(BuG(I)): in I3Art , the canonical planar embedding of
K2,2,2 has 7 bounded triangular faces forming Bu(I3Art ) = Sc(I3Art ) (|Bu(I3Art )| ∼
= D2 ) and 1
unbounded outer triangular face L0 = {p0 , p1 , p2 } (Figure 1, left). Because L0 is a 3-clique in
BuG(I3Art ) and no 4-clique in K2,2,2 fills the resulting 2-sphere, passing to Cl(BuG(I3Art )) caps
D2 into S 2 . (By contrast, a blocked outer triangle alone does not force non-contractibility when
higher cliques fill it: for I = (x20 , x21 , x22 , x0 x1 x2 ), Bu(I) is a 2-disk with blocked outer triangle
{x20 , x21 , x22 }, yet BuG(I) ∼
= K4 and Cl(BuG(I)) ∼
= ∆3 is contractible.) More generally, in I3,m of
Theorem 1.4, m nested concentric triangles L0 , . . . , Lm−1 are cliques of BuG(I3,m ) absent from
the planar Buchberger disk |Bu(I3,m )| ∼
= D2 (Figure 1, right), with no 4-cliques present, producing
Wm
2
| Cl(BuG(I3,m ))| ≃ r=1 S .
Table 1 records the exact invariants of InArt for 3 ≤ n ≤ 7, matching the exact-arithmetic
certificate documented in Appendix A.
11


(a)

𝔅𝔲𝔊(I3Art) ≅ K2, 2, 2: 𝔅𝔲 ≅ D 2, Cl ≅ S 2

(b) Nested

̃

𝔅𝔲𝔊(I3, 2) (9 gens, 21 edges): β2 = 2, χ = 3
L0 (outer, blocked)

p0 = x04

L1 (shared, blocked)
q2 = x02x13x2

q1 = x03x1x22

L2

q0 = x0x12x23

p1 = x14

Outer triangle {p0, p1, p2}

p2 = x24

∈ Cl ∖ 𝔅𝔲 closes D 2 into S 2

Two cross-polytope shells glued along L1: Cl

≃ S2 ∨ S2

Figure 1: Left: Canonical staircase Schlegel projection of BuG(I3Art ) ∼
= K2,2,2 (6 generators, 12
edges); the 7 bounded triangles form Bu(I3Art ) = Sc(I3Art ) (|Bu(I3Art )| ∼
= D2 ), while the dashed
outer triangle L0 = {p0 , p1 , p2 } is blocked by q0 , q1 , q2 and caps D2 into | Cl(BuG(I3Art ))| ∼
= S2.
Right: Planar Buchberger graph BuG(I3,2 ) (9 generators, 21 edges) with two nested outer cliques
L0 , L1 ∈ Cl(BuG(I3,2 )) \ Bu(I3,2 ), yielding | Cl(BuG(I3,2 ))| ≃ S 2 ∨ S 2 .
Table 1: Exact combinatorial and topological invariants of the Artinian strongly generic family
InArt (Theorem 1.3) for 3 ≤ n ≤ 7, proved universally for all n ≥ 3 and cross-checked in
verify_zero_float.py (exact Q and F2 homology for n = 3, 4, 5; exact F2 homology for n = 6;
f -vector, χ, and |facets(Bu)| computed directly for n = 7, with βe6 = 1 from Theorem 1.3(c)).

5

n

r = 2n

|E(BuG)|

f -vector of Cl(BuG(InArt ))

χ

|facets(Bu)|

βen−1

3
4
5
6
7

6
8
10
12
14

12
24
40
60
84

(6, 12, 8)
(8, 24, 32, 16)
(10, 40, 80, 80, 32)
(12, 60, 160, 240, 192, 64)
(14, 84, 280, 560, 672, 448, 128)

2
0
2
0
2

7
15
31
63
127

1
1
1
1
1

Nested Strongly Generic Family with Arbitrarily Large Homology

We now prove Theorem 1.4. Fix integers n ≥ 3 and m ≥ 1. For 0 ≤ t ≤ m and 0 ≤ r ≤ n − 1,
recall the exponent table
b(t)
r =

t(n − 1) + r + 1
if 0 ≤ r ≤ n − 2,
(m + 1)(n − 1) + (m + 1 − t) if r = n − 1,

(t)

(t)

(

(t)

and the generators (vi )c = b(c−i+t) mod n (0 ≤ t ≤ m, i, c ∈ Z/nZ). Notice that bn−1 = (m+1)n−t,
so the (m + 1)n exponent values form a permutation of {1, 2, . . . , (m + 1)n} satisfying the strict
total ordering
(0)

(0)

(1)

(1)

(m)

(m)

(m−1)

1 = b0 < · · · < bn−2 < b0 < · · · < bn−2 < · · · < bn−2 < bn−1 < bn−1
(t)

(t)

(t )

(0)

< · · · < bn−1 .

(1)
(t )

1
Indeed, for each t, b0 < · · · < bn−2 strictly; for t1 < t2 , bn−2
= (t1 +1)(n−1) < t2 (n−1)+1 = b0 2 ;

(m)

at the transition between non-peak and peak values, bn−2 = (m + 1)(n − 1) < (m + 1)(n − 1) + 1 =
12


(m)

(t)

bn−1 ; and the peak values bn−1 = (m + 1)n − t decrease strictly with t. In particular, all (m + 1)n
(t)

values br are pairwise distinct positive integers.
For each layer 0 ≤ t ≤ m and each coordinate c ∈ Z/nZ, define the shifted coordinate index
pt (c) := (c + t + 1) mod n ∈ Z/nZ. Then:
(vi )c = b(pt (c)−1−i) mod n

(t)

(t)

(0 ≤ t ≤ m),

(2)

(t+1)

(t+1)

(0 ≤ t < m).

(3)

(vj
(t)

In particular, vi

)c = b(pt (c)−j) mod n
(t)

attains its unique peak value bn−1 at the unique coordinate c where pt (c) = i,
(t+1)

(t+1)

and for 0 ≤ t < m, vj
pt (c) = (j − 1) mod n.

attains its unique peak value bn−1 at the unique coordinate c where
(t)

Proof of Theorem 1.4. Part (a): Every vi has all exponents strictly positive, so In,m is nonzero,
proper, and non-Artinian (containing no pure power of any variable). To verify strong genericity,
(t )
(t )
suppose (vi11 )c = (vi22 )c at some coordinate c. By the strict total ordering (1), the pair (t, r) is
(t)

uniquely determined by br , so t1 = t2 and (c − i1 + t1 ) ≡ (c − i2 + t2 ) (mod n), forcing i1 = i2 .
Thus In,m is strongly generic. To verify antichainhood, take (t1 , i1 ) ̸= (t2 , i2 ):
(t )

(t )

(t )

1
• If t1 ≤ t2 , let c be the peak coordinate of vi11 . Then (vi11 )c = bn−1
. Since (t1 , i1 ) ̸= (t2 , i2 ),

(t )

(t )

1
strong genericity gives (vi22 )c ̸= bn−1
, and every exponent in layer t2 ≥ t1 is at most

(t )

(t )

(t )

(t )

(t )

(t )

2
1
bn−1
≤ bn−1
by (1); hence (vi11 )c > (vi22 )c , so vi11 ∤ vi22 .

(t )

• If t1 > t2 , let c be any coordinate where vi22 does not peak (exists since n ≥ 3). Then
(t )

(t )

(t )

(t )

(t )

(t )

2
(vi22 )c ≤ bn−2
< b0 1 ≤ (vi11 )c by (1), so vi11 ∤ vi22 .

Hence G(In,m ) =

t=0 Lt is the exact minimal generating set of size (m + 1)n.

Fm

(t )

(t )

Part (b): Fix 0 ≤ t1 ≤ t2 ≤ m and i, j ∈ Z/nZ with (t1 , i) ̸= (t2 , j), and put M = lcm(vi 1 , vj 2 ).
We treat the four cases for (t1 , t2 , i, j).
(s)
Case 1: t1 = t2 = t (so i ̸= j). Take any candidate blocker w = vk .
(s)

(t)

• If s ≤ t, let c be the peak coordinate of w. Then wc = bn−1 ≥ bn−1 ≥ Mc , so w ∤p M .
(t)

• If s > t, since n ≥ 3 there is a coordinate c that is neither the peak coordinate of vi
(t)
(t)
(s)
peak coordinate of vj . At this c, Mc ≤ bn−2 < b0 ≤ wc , so w ∤p M .
(t)

nor the

(t)

Hence {vi , vj } ∈ E(BuG(In,m )).
(t+1)

Case 2: t2 = t1 + 1 and i = j. Write t = t1 and consider w = v(i+1) mod n . We claim
(t)

(t+1)

w |p M = lcm(vi , vi

). Notice the modular identity

(c − (i + 1) + (t + 1)) mod n = (c − i + t) mod n.
Hence at every coordinate c ∈ Z/nZ, setting r = (c − i + t) mod n:
(t+1)

(t)

(t)

• If r = n − 1, then wc = bn−1 < bn−1 = (vi )c = Mc .
(t+1)

• If 0 ≤ r ≤ n − 2, then (c − i + t + 1) mod n = r + 1, so wc = br
(t)

(t+1)

(t+1)

< br+1 = (vi

)c ≤ Mc .

(t+1)

Therefore w |p M , so {vi , vi
}∈
/ E(BuG(In,m )).
(s)
Case 3: t2 = t1 + 1 and i ̸= j. Write t = t1 and take any candidate blocker w = vk .
(s)

(t)

• If s ≤ t, let c be the peak coordinate of w. Then wc = bn−1 ≥ bn−1 ≥ Mc , so w ∤p M .
13


(t)

• If s ≥ t + 2, since n ≥ 3 there is a coordinate c that is neither the peak coordinate of vi
(t+1)
(t+1)
(s)
that of vj
. At this c, Mc ≤ bn−2 < b0 ≤ wc , so w ∤p M .
(t+1)

• If s = t + 1, consider the coordinate c1 where vj

nor

(t+1)

, i.e., pt (c1 ) = j (by (3)).
(t)
(t)
(t+1)
(t)
(t+1)
Since i ̸= j, vi does not peak at c1 (by (2)), so (vi )c1 ≤ bn−2 < b0
= (vj
)c1 . Thus
(t+1)
Mc1 = b0
≤ wc1 , which implies w ∤p M .
(t)

(t+1)

Hence {vi , vj

achieves b0

} ∈ E(BuG(In,m )).
(t )

(t +1)

1
Case 4: t2 ≥ t1 + 2. Let c1 be the peak coordinate of vi 1 , and set w = v(i+1)
mod n (valid
since t1 + 1 < t2 ≤ m). By the modular identity (c − (i + 1) + (t1 + 1)) mod n = (c − i + t1 ) mod n,
the peak coordinate of w is also c1 . Check every coordinate c ∈ Z/nZ:

(t +1)

1
• If c = c1 , then wc1 = bn−1

(t +1)

1
• If c ̸= c1 , then wc ≤ bn−2

(t +1)

1
gives bn−2

(t )

(t )

1
< bn−1
= (vi 1 )c1 ≤ Mc1 .

(t )

(t )

< b0 2 ≤ (vj 2 )c ≤ Mc (since t2 ≥ t1 + 2 implies t1 + 1 < t2 , so (1)

(t )

< b0 2 ).
(t )

(t )

Thus w |p M , so {vi 1 , vj 2 } ∈
/ E(BuG(In,m )).

This completes the edge classification of BuG(In,m ). The edge count is (m+1) n2 +m·n(n−1) =
1
2 n(n − 1)(3m + 1). Every clique of BuG(In,m ) lies within Lt ∪ Lt+1 for some 0 ≤ t ≤ m − 1
(since no edges span ≥ 2 layers). For each 0 ≤ t ≤ m − 1, the induced subgraph on Lt ∪ Lt+1
(t) (t+1)
is isomorphic to K2,...,2 (opposite pairs {vi , vi
}), whose clique complex is a cross-polytope
∼
boundary Σt := Cl(Lt ∪ Lt+1 ) = ∂♢n . Consecutive slabs Σt−1 and Σt intersect in the (n − 1)simplex ∆(Lt ) on layer Lt , and non-consecutive slabs are disjoint. By inclusion-exclusion, for
every 1 ≤ d ≤ n,
!

fd−1 Cl(BuG(In,m )) = m · 2d


n
n
− (m − 1)
d
d

!

= m(2d − 1) + 1

 n

!

d

.

Part (c): By Lemma 2.2 and part (a), Sc(In,m ) = Bu(In,m ) ⊆ Cl(BuG(In,m )). By the slab
S
decomposition Cl(BuG(In,m )) = m−1
t=0 Σt , the facets (maximal cliques) of Cl(BuG(In,m )) are
precisely:
• the m + 1 single-layer facets L0 , L1 , . . . , Lm , and
(t)

(t+1)

• the mixed facets Ft,A = {vi : i ∈ A} ∪ {vj
proper subsets ∅ =
̸ A ⊊ Z/nZ.

:j ∈
/ A} for 0 ≤ t ≤ m − 1 and nonempty
(t)

First, for each 0 ≤ t ≤ m − 1, we have lcm(Lt ) = (x0 · · · xn−1 )bn−1 , while every coordinate of
(t+1)
(t+1)
(t)
(t+1)
v0
is at most bn−1 < bn−1 by (1). Thus v0
|p lcm(Lt ), proving Lt ∈
/ Bu(In,m ) for all
0 ≤ t ≤ m − 1.
Second, every nonempty proper subset S ⊊ Lt (0 ≤ t ≤ m − 1) is contained in the mixed facet
(t)
Ft,A with A = {i : vi ∈ S} (which satisfies ∅ ̸= A ⊊ Z/nZ). Because Bu(In,m ) is downwardclosed (and contains ∅), to show Cl(BuG(In,m )) \ Bu(In,m ) = {L0 , . . . , Lm−1 } it suffices to prove
that Lm ∈ Bu(In,m ) and Ft,A ∈ Bu(In,m ) for every 0 ≤ t ≤ m − 1 and every ∅ =
̸ A ⊊ Z/nZ.
(m)
(s)
Check for Lm : We have (lcm(Lm ))c = bn−1 for every c ∈ Z/nZ. Any w = vk ∈ G(In,m )
(s)

(m)

attains bn−1 ≥ bn−1 at its peak coordinate, so w ∤p lcm(Lm ). Hence Lm ∈ Bu(In,m ).
(s)

Check for Ft,A (0 ≤ t ≤ m − 1, ∅ =
̸ A ⊊ Z/nZ): Set M = lcm(Ft,A ) and test any w = vk ∈
G(In,m ):
(s)

(t)

• Subcase s ≤ t: At the peak coordinate c of w, we have wc = bn−1 ≥ bn−1 ≥ Mc (every
(t)

generator in Ft,A ⊆ Lt ∪ Lt+1 has all exponents ≤ bn−1 ), so w ∤p M .
14


• Subcase s ≥ t + 2: Because ∅ ̸= A ⊊ Z/nZ, there exists y ∈ Z/nZ with y ∈
/ A and
(t)
∗
∗
(y + 1) mod n ∈ A. Let c be the unique coordinate with pt (c ) = y. By (2), no vi ∈ Ft,A
(t+1)
peaks at c∗ (as y ∈
/ A); by (3), no vj
∈ Ft,A peaks at c∗ (as (y + 1) mod n ∈ A, so
(t+1)

(t+1)

(s)

v(y+1) mod n ∈
/ Ft,A ). Therefore Mc∗ ≤ bn−2 < b0 ≤ wc∗ by (1), so w ∤p M .
• Subcase s = t + 1: Because Z/nZ \ A ̸= ∅, let d ∈ {1, . . . , n} be the smallest positive integer
such that y := (k − d) mod n ∈
/ A, and let c be the unique coordinate with pt (c) = y. Since
(t)
(t+1)
(t)
(t)
≤ wc for all i ∈ A. For
y∈
/ A, by (2) no vi ∈ Ft,A peaks at c, so (vi )c ≤ bn−2 < b0
(t+1)

every j ∈
/ A, by (3) we have (vj

(t+1)

(t+1)

)c = b(y−j) mod n and wc = b(y−k) mod n . If d = n, then

(t+1)

Z/nZ \ A = {k}, so j = k and (vj
)c = wc . If 1 ≤ d ≤ n − 1, then by minimality of
d all residues y + 1, . . . , y + d − 1 (mod n) lie in A, so writing j ≡ y + r (mod n) with
r ∈ {0, . . . , n − 1}, either r = 0 (giving (y − j) mod n = 0 < n − d = (y − k) mod n) or
d ≤ r ≤ n − 1 (giving (y − j) mod n = n − r ≤ n − d = (y − k) mod n); in every case
(t+1)
(vj
)c ≤ wc . Therefore Mc ≤ wc , so w ∤p M .
Thus Ft,A ∈ Bu(In,m ), completing the proof that Cl(BuG(In,m )) \ Bu(In,m ) = {L0 , . . . , Lm−1 }.
Part (d): Let ∆ = Cl(BuG(In,m )) and B = Bu(In,m ) ⊊ ∆. Then (|∆|, |B|) is a finite CW
pair, and |B| is contractible by Lemma 2.3 ([6, Theorem 1.12 of arXiv:1409.2041v2]). By [3,
Proposition 0.17], the quotient map |∆| → |∆|/|B| is a homotopy equivalence. By part (c),
∆ \ B = {L0 , . . . , Lm−1 } consists of m distinct (n − 1)-simplices whose boundaries ∂L0 , . . . , ∂Lm−1
all lie in B and whose open interiors are pairwise disjoint and disjoint from B. Collapsing |B| to
a single basepoint ∗ sends each closed (n − 1)-simplex |Lt | to |Lt |/|∂Lt | ∼
= S n−1 , all wedged at ∗.
Hence
m
_
∼
|∆| ≃ |∆|/|B| =
S n−1 .
r=1

e n−1 (∆; Z) ∼
e q (∆; Z) = 0 for q =
Consequently, H
̸ n − 1, and χ(∆) = 1 + (−1)n−1 m ̸= 1.
= Zm , H
Wm
Since n − 1 ≥ 2, r=1 S n−1 is (n − 2)-connected, so πq (|∆|) = 0 for 1 ≤ q ≤ n − 2, and by the
∼ Hn−1 (∆; Z) ∼
Hurewicz theorem πn−1 (|∆|) =
= Zm .
(t)

Part (e): Fix 0 ≤ t ≤ m − 1 and set mt = lcm(Lt ) = (x0 · · · xn−1 )bn−1 . For any generator
(s)
(s)
(s)
vk ∈ G(In,m ), its maximum exponent is bn−1 , so by (1) we have vk | mt if and only if
(s)

(t)

bn−1 ≤ bn−1 , i.e., if and only if s ≥ t. A clique F ∈ ∆ satisfies lcm(F ) | mt if and only if
F
every v ∈ F divides mt , i.e., F ⊆ m
s=t Ls . FTherefore the Bayer-Peeva-Sturmfels subcomplex
∆[mt ] is the induced subcomplex of ∆ on m
L . By the edge characterization in part (b),
F s=t s
the induced subgraph of BuG(In,m ) on m
L
is isomorphic to BuG(In,m−t ) (via the layer
s
s=t
W
n−1 . Over every field ℸ,
shift s 7→ s − t), so ∆[mt ] ∼
= Cl(BuG(In,m−t )) and |∆[mt ]| ≃ m−t
r=1 S
e n−1 (∆[mt ]; ℸ) ∼
H
= ℸm−t ̸= 0 (and m0 = lcm(G(In,m )) gives ∆[m0 ] = ∆). By [1, Lemma 2.2], F∆
is not exact over any field ℸ.
Table 2 and Figure 2 summarize the exact invariants of In,m across the verified cases, illustrating
both the sharp (n, r) contractibility boundary and the linear growth of βen−1 = m with generator
ratio m/((m + 1)n) → 1/n.

6

Disjoint-Variable Joins, Extension, Truncation, and Conclusion

We now prove Proposition 1.5 and summarize the full resolution.
Proof of Proposition 1.5. Part (a): Let I ⊊ ℸ[X] and J ⊊ ℸ[Y ] be nonzero proper monomial
ideals on disjoint finite variable sets X and Y . Every u ∈ G(I) is nonconstant with support
contained in X, and every v ∈ G(J) is nonconstant with support contained in Y . Hence no element
of G(I) divides any element of G(J) and vice versa, so G(I + J) = G(I) ⊔ G(J).
15


Table 2: Exact invariants of the nested strongly generic family In,m (Theorem 1.4) across 10 pairs
(n, m), proved universally for all n ≥ 3 and m ≥ 1 and cross-checked in verify_zero_float.py
(exact Q and F2 homology plus BPS subcomplex ranks for the first 9 rows; exact F2 homology,
f -vector, χ, and | Cl \Bu| computed directly for (5, 2), with Q-homology and BPS vector (2, 1)
e q = 0 for q ̸= n − 1).
from Theorem 1.4(d)-(e); all H
(n, m)

r

|E(BuG)|

f -vector of Cl(BuG(In,m ))

χ

| Cl \Bu|

βen−1

e n−1 (∆[mt ])
dimℸ H

(3, 1)
(3, 2)
(3, 3)
(3, 4)
(3, 5)
(4, 1)
(4, 2)
(4, 3)
(5, 1)
(5, 2)

6
9
12
15
18
8
12
16
10
15

12
21
30
39
48
24
42
60
40
70

(6, 12, 8)
(9, 21, 15)
(12, 30, 22)
(15, 39, 29)
(18, 48, 36)
(8, 24, 32, 16)
(12, 42, 60, 31)
(16, 60, 88, 46)
(10, 40, 80, 80, 32)
(15, 70, 150, 155, 63)

2
3
4
5
6
0
−1
−2
2
3

1
2
3
4
5
1
2
3
1
2

1
2
3
4
5
1
2
3
1
2

(1)
(2, 1)
(3, 2, 1)
(4, 3, 2, 1)
(5, 4, 3, 2, 1)
(1)
(2, 1)
(3, 2, 1)
(1)
(2, 1)

Check the edges of BuG(I + J):
• Within G(I): For distinct u, u′ ∈ G(I), lcm(u, u′ ) has exponent 0 on all variables in Y . Because
every v ∈ G(J) has a positive exponent on some y ∈ Y , no v ∈ G(J) properly divides lcm(u, u′ ).
Thus {u, u′ } ∈ E(BuG(I + J)) if and only if {u, u′ } ∈ E(BuG(I)). Symmetrically for distinct
v, v ′ ∈ G(J).
• Between G(I) and G(J): Let u ∈ G(I) and v ∈ G(J). Then lcm(u, v) = uv agrees with u on X
and with v on Y . If some w ∈ G(I) satisfied w |p uv, then restricting to X would give w |p u,
whence w | u and w ̸= u (since u is nonconstant and u ∤p u), contradicting minimality of G(I).
Symmetrically, no w ∈ G(J) satisfies w |p uv. Thus {u, v} ∈ E(BuG(I + J)) for all u ∈ G(I)
and v ∈ G(J).
Hence BuG(I + J) ∼
= BuG(I) ∗ BuG(J). A subset A ⊔ B ⊆ G(I) ⊔ G(J) is a clique of the graph
join BuG(I) ∗ BuG(J) if and only if A is a clique of BuG(I) and B is a clique of BuG(J), which
gives Cl(BuG(I + J)) ∼
= Cl(BuG(I)) ∗ Cl(BuG(J)).
Since the join of any finite simplicial complex with a contractible finite simplicial complex
has contractible realization (as |K ∗ L| ≃ Σ(|K| ∧ |L|)), contractibility of either factor implies
contractibility of | Cl(BuG(I + J))|. On the other hand, since ∂♢n1 ∗ ∂♢n2 ∼
= ∂♢n1 +n2 , joining InArt
1
Art +I Art )) ∼ ∂♢
and InArt
in
disjoint
variables
gives
Cl(BuG(I
with
realization
homeomorphic
=
n
+n
n
n
1
2
2
1
2
to S n1 +n2 −1 .
Part (b): When I ⊊ ℸ[x0 , . . . , xd ] (d ≥ 2) is extended to Ie = I · ℸ[x0 , . . . , xN −1 ] (N ≥ d + 1),
e = G(I) is unchanged and all added variables xd+1 , . . . , xN −1
the minimal generating set G(I)
appear with exponent 0 in every generator and every least common multiple. By Definition 2.1(i),
e = BuG(I),
zero coordinates impose no additional constraint on proper divisibility, so BuG(I)
e = Bu(I), and Cl(BuG(I))
e = Cl(BuG(I)). Applying this to Id+1,m ⊊ ℸ[x0 , . . . , xd ] from
Bu(I)
Theorem 1.4 (valid since d + 1 ≥ 3 and m ≥ 1) produces a strongly generic monomial ideal
W
d
Ied+1,m ⊊ ℸ[x0 , . . . , xN −1 ] on (m+1)(d+1) minimal generators with | Cl(BuG(Ied+1,m ))| ≃ m
r=1 S .
Part (c): Fix n ≥ 3 and r ≥ 2n, and set m = ⌈r/n⌉ − 1 ≥ 1 and h = r − mn ∈ {1, . . . , n}. Let
F
(0)
(0)
Sgen = {v0 , . . . , vh−1 } ⊔ m
t=1 Lt ⊆ G(In,m ), of cardinality h + mn = r. Because Sgen is a subset of
the strongly generic antichain G(In,m ), it is the exact minimal generating set G(Jn,r ) of a nonzero
proper strongly generic ideal Jn,r ⊊ ℸ[x0 , . . . , xn−1 ].
We claim that BuG(Jn,r ) is precisely the induced subgraph of BuG(In,m ) on Sgen . First,
deleting generators can never introduce a new blocker, so every edge of BuG(In,m ) with both
16


(a) Exact (n, r) contractibility threshold (Theorem 1.2)

18

6

Non-contractible
realizable

14
12

Solid: βñ − 1 = m | Dashed: χ

Number of minimal generators r

16

(b) Exact homology and Euler characteristic of In, m

Always
contractible
(
)

n≤2

10
8

Sharp threshold

(n, r) = (3, 6)

6
4

r≤5

n≥1

Always contractible I(Art (r =, 2n,
all Cl ≅ S)n − 1)

n

2

n = 3: β2̃ = m, χ = 1 + m
n = 4: β3̃ = m, χ = 1 − m
n = 5: β4̃ = m, χ = 1 + m
Contractible Euler value χ = 1

4
2
0

−2

In, m (m ≥ 2, Cl ≃ ⋁S n − 1)
m

1

2

3

4

5

Number of variables n

6

7

8

6

8

10

12

14

16

Number of minimal generators r = (m + 1)n

18

Figure 2: Left: Exact (n, r) contractibility phase diagram for nonzero proper monomial ideals
I ⊊ ℸ[x1 , . . . , xn ]: universal contractibility holds for n ≤ 2 or r ≤ 5 (Theorem 1.2), boundary
rigidity holds at r = 6 (BuG(I) ∼
= K2,2,2 ), and strongly generic non-contractible ideals exist for
every (n, r) with n ≥ 3 and r ≥ 6 (Theorems 1.3-1.4 and Proposition 1.5(c)). Right: Growth of
top reduced Betti number βen−1 = m versus generator count r = (m + 1)n for In,m (n = 3, 4, 5).
endpoints in Sgen remains an edge of BuG(Jn,r ). Second, in Cases 2 and 4 of the proof of
(t ) (t )
Theorem 1.4(b), every non-edge {vi 1 , vj 2 } (0 ≤ t1 < t2 ≤ m) of BuG(In,m ) is blocked by
(t +1)

1
v(i+1)
mod n ∈ Lt1 +1 . Because t1 + 1 ≥ 1, the entire layer Lt1 +1 is retained in Sgen , so every
non-edge of BuG(In,m ) inside Sgen remains a non-edge of BuG(Jn,r ).
If h = n, then Jn,r = In,m and the result follows from Theorem 1.4(d)-(e). Assume now 1 ≤
h ≤ n−1; since r = mn+h ≥ 2n and h < n, we have mn > n, hence m ≥ 2. The last two complete
∼ ∂♢n inside
layers Lm−1 ∪Lm ⊆ Sgen induce the cross-polytope boundary Σm−1 := Cl(Lm−1 ∪Lm ) =
∆n,r := Cl(BuG(Jn,r )). Define a vertex map f : Sgen → Lm−1 ∪Lm by f (v) = v for v ∈ Lm−1 ∪Lm
F
(m−1)
and f (v) = v0
for v ∈ Sgen ∩ m−2
t=0 Lt . For any edge {u, v} of BuG(Jn,r ): if u, v ∈ Lm−1 ∪ Lm
F
(m−1)
then {f (u), f (v)} = {u, v} ∈ Σm−1 ; if u, v ∈ m−2
} ∈ Σm−1 ;
t=0 Lt then {f (u), f (v)} = {v0
Fm−2
and if one endpoint lies in t=0 Lt and the other in Lm−1 ∪ Lm , then (since no edge spans ≥ 2
layers) the second endpoint must lie in Lm−1 , so {f (u), f (v)} ⊆ Lm−1 is a vertex or edge of
Σm−1 because Lm−1 is a clique. Since Σm−1 is a flag complex, f defines a simplicial retraction
e n−1 (Σm−1 ; Z) → H
e n−1 (∆n,r ; Z) is a split
f : ∆n,r → Σm−1 with f ◦ ι = idΣm−1 . Hence ι∗ : H
e n−1 (∆n,r ; Z) contains a Z summand and |∆n,r | is not contractible. Moreover, at
injection, so H
(s)
mm−1 = lcm(Lm−1 ), the same divisibility check as Theorem 1.4(e) shows that a vertex vk ∈ Sgen
e n−1 (Σm−1 ; ℸ) ∼
divides mm−1 iff s ≥ m − 1, giving ∆n,r [mm−1 ] = Σm−1 ∼
= ∂♢n with H
= ℸ ̸= 0,
so F∆n,r is not exact over any field ℸ. Finally, for any N ≥ 3 and any r ≥ 6, applying part (b)
to J3,r ⊊ ℸ[x0 , x1 , x2 ] produces a strongly generic ideal Je3,r ⊊ ℸ[x0 , . . . , xN −1 ] on r minimal
e 2 ̸= 0 and non-exact F
generators with H
.
Cl(BuG(Je ))
3,r

Remark 6.1 (Necessity of excluding the unit ideal in Proposition 1.5(a)). If I = (1) is the
unit ideal, then I + J = (1) loses all generators of J, so Cl(BuG(I + J)) = ∆0 whereas
Cl(BuG(I)) ∗ Cl(BuG(J)) = ∆0 ∗ Cl(BuG(J)) is a cone on |G(J)| + 1 vertices. Thus excluding the
unit ideal (1) is necessary in Proposition 1.5(a). (By contrast, under the natural empty-complex
convention G(0) = ∅, the zero ideal acts as the combinatorial identity factor for the join formula.)

17


6.1

Concluding Summary

The contractibility conjecture of Olteanu and Welker ([6], Conjecture 2.9 of arXiv:1409.2041v2)
is completely settled for every pair (n, r) of variable count n ≥ 1 and generator count r ≥ 1,
together with sharp homological bounds and higher-homology realizations:
(1) For every n ≥ 1 and every nonzero proper monomial ideal I ⊊ ℸ[x1 , . . . , xn ], | Cl(BuG(I))|
e0 = H
e 1 = 0 (Theorem 1.1).
is simply connected with H
(2) | Cl(BuG(I))| is contractible whenever n ≤ 2 (for all r ≥ 1) or r ≤ 5 (for all n ≥ 1),
and at r = 6 (for any n ≥ 1) contractibility fails if and only if BuG(I) ∼
= K2,2,2 , i.e.,
Cl(BuG(I)) ∼
= ∂♢3 (Theorem 1.2).
(3) For every n ≥ 3, the Artinian strongly generic ideal InArt on 2n generators has clique complex
∼ ∂♢n (| Cl(BuG(I Art ))| ∼
Cl(BuG(InArt )) =
= S n−1 ) and Buchberger and Scarf complexes equal
n
Art
n−1
∼
to ∂♢n \ {L0 } (|Bu(In )| = D
), proving simultaneous sharpness at (n, r) = (3, 6) and
non-exactness of FCl(BuG(InArt )) over every field ℸ (Theorem 1.3).
(4) For every n ≥ 3 and every m ≥ 1, the strongly generic ideal In,m on (m + 1)n generators
W
n−1 ,
satisfies Cl(BuG(In,m )) \ Bu(In,m ) = {L0 , . . . , Lm−1 } and | Cl(BuG(In,m ))| ≃ m
r=1 S
e n−1 ∼
with H
= Zm , χ = 1 + (−1)n−1 m ̸= 1, and exactness failure over every field ℸ at every
mt = lcm(Lt ) (0 ≤ t ≤ m − 1) (Theorem 1.4).
(5) Disjoint-variable sums of nonzero proper monomial ideals correspond to simplicial joins
W
d
of clique complexes, variable extension realizes m
r=1 S in ℸ[x0 , . . . , xN −1 ] for all N ≥ 3,
2 ≤ d ≤ N − 1, and m ≥ 1, and partial-outer-layer truncation yields strongly generic
non-contractible counterexamples with non-exact FCl(BuG) for every (N, r) with N ≥ 3 and
r ≥ 6 (Proposition 1.5).

A

Verification and Reproducibility Specification

All mathematical proofs in Sections 2 through 6 are purely analytical and independent of external
computational files; they rely only on explicitly cited foundational theorems (the Bayer-PeevaSturmfels acyclicity criterion [1, Lemma 2.2] and standard algebraic topology from Hatcher [3]). To
provide independent machine-checked and finite computational cross-verification, the companion
public MIT repository
https://github.com/lluiseriksson/buchberger-clique-topology
(tagged release v1.0) contains four independent verification layers plus automated manuscript
parity checks and integrity manifests. Reference runtime environment: Python 3.12 with mpmath
and pytest, and Lean 4.36.0 (leanprover/lean4:v4.36.0 in lean/lean-toolchain). Text files
use LF line endings enforced via .gitattributes (* text=auto eol=lf; binary PDF figures
are excluded from text normalization), and artifact integrity is verified via sha256sum –check
SHA256SUMS.

A.1

Verification Scripts, Numerical Conventions, and Exact Finite Scope

Table 3 lists every verification script, its exact invocation command, operational conventions, and
exact finite scope. In certs/verification_cert.json, each entry records directly computed
fields from the explicit generator lists:
• Table 1 (InArt ): For n = 3, 4, 5, every column (including exact Q and F2 reduced Betti vectors
and BPS failure at mall ) is computed directly. For n = 6, r, |E|, f -vector, χ, |facets(Bu)|,
and exact F2 Betti numbers are computed directly (exact Q homology follows analytically
from Theorem 1.3(c)). For n = 7, r, |E|, f -vector, χ, and |facets(Bu)| are computed directly,
while βe6 = 1 comes from Theorem 1.3(c).
18


• Table 2 (In,m ): For the first 9 rows, every column (including exact Q and F2 reduced Betti
vectors and exact BPS subcomplex top Betti vectors bps_subcomplex_top_betti_at_Lt) is
computed directly. For row (5, 2), r, |E|, f -vector, χ, | Cl \Bu|, and exact F2 reduced Betti
vector [0, 0, 0, 0, 2] are computed directly, while exact Q homology and the BPS vector (2, 1)
follow analytically from Theorem 1.4(d)-(e).

A.2

Epistemic Boundaries and Lean 4.36.0 Formalization Scope

To keep the logical status of every claim transparent to a read-only referee, we separate four
distinct layers of justification:
(1) Proved analytically in Sections 2-6: Lemmas 2.2, 2.3, and 3.1, Theorems 1.1 through 1.4,
and Proposition 1.5.
(2) Imported standard mathematical theorems: The Bayer-Peeva-Sturmfels acyclicity criterion [1,
Lemma 2.2], and standard textbook algebraic topology from Hatcher [3] (cell-attachment
π1 -surjectivity Prop. 1.26, reduced Mayer-Vietoris, Hurewicz and Whitehead Cor. 4.33,
CW-quotient homotopy equivalence Prop. 0.17).
(3) Formally machine-checked in Lean 4.36.0: Exactly the 16 universal combinatorial, algebraic,
and Euler-characteristic theorems in Table 4, compiled in lean/BuchbergerClique.lean
using only Init with -DwarningAsError=true and kernel-checked by leanchecker –fresh
BuchbergerClique. Running lake env lean AuditAxioms.lean outputs, for each of the
16 theorems, the exact line
’BuchbergerClique.<name>’ depends on axioms:

[propext, Quot.sound]

with zero occurrences of Classical.choice, sorryAx, or Lean.ofReduceBool. Note that
nested_outer_layer_blocked proves only the blocking direction of Theorem 1.4(c) (that
each outer layer Lt with 0 ≤ t < m lies outside Bu(In,m )); the converse unblocked-facet
classifications, Theorem 1.1, the Mayer-Vietoris and Whitehead arguments in Theorem 1.2,
W
n−1 , and Proposition 1.5(c) are proved
the homotopy equivalence | Cl(BuG(In,m ))| ≃ m
r=1 S
analytically in the text and are not formalized in Lean.
(4) Finite computational cross-checks: The Python scripts in Table 3 cross-check numerical
consequences (exact homology, f -vectors, Euler characteristics, graph counts, and 2-variable
antichains) on the finite ranges listed; finite homology computations alone do not certify
simple connectedness, contractibility, or homotopy type.
Type-level Lean boundary conventions in Table 4: two_var_bug_is_path quantifies over r :
Nat (vacuous for r ∈ {0, 1} since indices have type Fin r with i.val < j.val); the nested_* theorems quantify over m : Nat (at m = 0 there is one layer L0 , and nested_outer_layer_blocked
has hypothesis t.val < m, vacuous at m = 0); and nested_euler_ne_one uses Lean’s truncated
natural subtraction n - 1 (at n = 0, 0 − 1 = 0 gives 1 + (−1)0 m = 1 + m ̸= 1 for m ≥ 1).

References
[1] D. Bayer, I. Peeva, and B. Sturmfels, Monomial resolutions, Math. Res. Lett. 5 (1998), 31-46.
[2] D. Bayer and B. Sturmfels, Cellular resolutions of monomial modules, J. Reine Angew. Math.
502 (1998), 123-140.
[3] A. Hatcher, Algebraic Topology, Cambridge University Press, Cambridge, 2002.

19


[4] E. Miller and B. Sturmfels, Monomial ideals and planar graphs, in: Applied Algebra, Algebraic
Algorithms and Error-Correcting Codes (Honolulu, HI, 1999), Lecture Notes in Comput. Sci.
1719, Springer, Berlin, 1999, pp. 19-28.
[5] E. Miller and B. Sturmfels, Combinatorial Commutative Algebra, Graduate Texts in Mathematics 227, Springer, New York, 2005.
[6] A. Olteanu and V. Welker, The Buchberger resolution, J. Commut. Algebra 8 (2016), no. 4,
571-587; preprint arXiv:1409.2041v2.

20


Table 3: Verification scripts in the companion repository, exact commands, operational rules, and
exact finite scope.
Script / Target

Command

Exact Operational Rule and Verified Finite
Scope

verify/verify_zero_float.py

python verify/verify_zero_
float.py

Self-AST audit counts (float_lits,
float_or_complex_names,
banned_float_imports) = (0, 0, 0) banning math,
cmath, numpy, scipy, mpmath, decimal,
statistics, random; all arithmetic uses only
Python int (F2 bitmasks and integer exponents)
and fractions.Fraction (the sole / operator
divides Fraction(1,1) by a nonzero Fraction
pivot in exact Q-elimination, instantiating zero
IEEE-754 floats). Checks 250 admissible
2-variable antichains in {0, . . . , 4}2 ; all
210 = 1,024 labeled graphs on r = 5 vertices (zero
e≥2 ̸= 0) and all 215 = 32,768 labeled
with H

e2 ̸= 0,
graphs on r = 6 vertices (exactly 15 with H
e≥3 ̸= 0); InArt
all isomorphic to K2,2,2 , zero with H
(n = 3, . . . , 7) and In,m (10 pairs) as specified in
the text; and 3 join/extension checks (I3Art + I3Art ,
I3Art + (x23 , x3 x4 , x24 ), and I3,2 extended to 5
variables). Emits
certs/verification_cert.json.
verify/hp_check.py

python verify/hp_check.py

50-digit mpmath (mp.mp.dps=50): checks
cross-polytope Euler-Poincaré sums for 1 ≤ n ≤ 25
(absolute tolerance < 10−45 ); computes
singular-value boundary-matrix ranks via
mp.svd_r with rank threshold tol=1e-35 and
mandatory spectral-gap assertion (sv < 1e-40 or
sv > 1e-5, failing on any ambiguous singular
value) for 4 cases, recovering exact boundary-rank
tuples (5, 7) for I3Art , (7, 17, 15) for I4Art , (8, 13)
for I3,2 , and (11, 19) for I3,3 and matching exact
Q-Betti numbers; checks Betti-to-generator ratios
m/((m + 1)n) and gaps
1/n − m/((m + 1)n) = 1/((m + 1)n) (absolute
tolerance < 10−48 ) for all 10 entries of Table 2.

tests/test_buchberger_
clique.py

pytest -v -W error

11 unit and adversarial tests: AST audit, n = 2
path checks, InArt and In,m properties, BPS
failure, squarefree positive control, adversarial
wrong divisibility predicate, adversarial
non-antichain rejection, adversarial unit ideal
breaking Proposition 1.5(a), all six r = 5
sub-ideals of I3Art having vanishing reduced
homology, and certificate parity.

verify/check_tex_parity.py

python verify/check_tex_
parity.py

Parses Tables 1 and 2 directly from
paper/main.tex against
certs/verification_cert.json; verifies all 16
Lean theorem names in Table 4 match
lean/AuditAxioms.lean and
lean/BuchbergerClique.lean; verifies canonical
author spelling; checks zero Unicode em-dash
(U+2014) and en-dash (U+2013) characters
anywhere in paper/main.tex; strips inline texttt
spans and CLI flags (–check, –fresh) before
asserting zero prose double-dash (–) tokens.

figures/make_figures.py

python
figures/make_figures.py

Deterministically regenerates Figures 1 and 2 from
certs/verification_cert.json using mpmath
coordinates.

lean/BuchbergerClique.lean

cd lean && lake build &&
lake env lean
AuditAxioms.lean && lake
env leanchecker –fresh
BuchbergerClique

Pure-Init Lean 4.36.0 (-DwarningAsError=true,
zero sorry, zero admit, zero native_decide)
kernel verification of 16 universal theorems
(Table 4) with exact axiom set {propext,
Quot.sound}.

21


Table 4: Verbatim inventory of all 16 audited theorems in lean/BuchbergerClique.lean
(Lean 4.36.0, Init-only). Every theorem has exact axiom set {propext, Quot.sound}.
Lean Theorem Name

Exact Universal Scope Formalized

Exact Axioms

pdiv_implies_div
pdiv_irrefl
fundamental_blocking_lemma
two_var_bug_is_path

u |p v =⇒ u | v (all n ∈ N)
NonConst(u) =⇒ ¬(u |p u) (all n ∈ N)
Lemma 3.1 for all n ∈ N and u1 , u2 , u3 , u4
Theorem 1.2(a): BuG(I) ∼
= Pr for ordered 2-variable
antichains (all r ∈ N)
Theorem 1.3(a): G(InArt ) is a nonconstant antichain (all
n ≥ 3)
Theorem 1.3(a): InArt is strongly generic (all n ≥ 3)
Theorem 1.3(b): BuG(InArt ) ∼
= K2,...,2 (all n ≥ 3)
Theorem 1.4(a): G(In,m ) is a nonconstant antichain (all
n ≥ 3, m ∈ N)
Theorem 1.4(a): In,m is strongly generic (all n ≥ 3,
m ∈ N)
Theorem 1.4(b): exact edge characterization of
BuG(In,m ) (all n ≥ 3, m ∈ N)
(t+1)
Theorem 1.4(c) (blocking direction): v0
|p lcm(Lt )
for all n ≥ 3, 0 ≤ t < m
Proposition 1.5(a): preservation of intra-factor edges in
I +J
Proposition 1.5(a): completeness of cross-factor edges in
IP
+J

n
d n = (−1)n (all n ∈ N)
d
d=0

P(−2)
n
1−
(−2)d n
̸= 1 (all n ∈ N)
d
d=0
1 + (−1)n−1 m ̸= 1 (all n ∈ N, m ≥ 1)

propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound

artinian_antichain
artinian_strongly_generic
artinian_bug_iff
nested_antichain
nested_strongly_generic
nested_bug_iff
nested_outer_layer_blocked
disjoint_sum_bug_left
disjoint_sum_bug_cross
altPrefix_full
cross_polytope_euler_ne_one
nested_euler_ne_one

22

propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
