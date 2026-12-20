# Exact Volume of the Polar Dual of the Derangement Polytope via Directed Spanning In-Arborescences, the e^{-2} Birkhoff Ratio, and Exact Mahler Products

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-09DGVFJ3GP9Z38ZF/](https://airr.science/papers/ARR-2026-09DGVFJ3GP9Z38ZF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-09DGVFJ3GP9Z38ZF/ARR-2026-09DGVFJ3GP9Z38ZF-v1.pdf](https://airr.science/papers/ARR-2026-09DGVFJ3GP9Z38ZF/ARR-2026-09DGVFJ3GP9Z38ZF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-09DGVFJ3GP9Z38ZF` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c49
- **AIRR-RATING-1.4 Screening:** 5.50/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202609dgvfj3gp9z38zf.v1](https://n2t.net/ark:/77985/a1arr202609dgvfj3gp9z38zf.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Volume of the Polar Dual of the Derangement Polytope via Directed Spanning In-Arborescences, the e^{-2} Birkhoff Ratio, and Exact Mahler Products. AIRR.SCIENCE, ARR-2026-09DGVFJ3GP9Z38ZF (v1). https://airr.science/papers/ARR-2026-09DGVFJ3GP9Z38ZF/

```bibtex
@article{arr_2026_09dgvfj3gp9z38zf,
  author  = {Lluis Eriksson},
  title   = {{Exact Volume of the Polar Dual of the Derangement Polytope via Directed Spanning In-Arborescences, the e^{-2} Birkhoff Ratio, and Exact Mahler Products}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-09DGVFJ3GP9Z38ZF (v1)},
  url     = {https://airr.science/papers/ARR-2026-09DGVFJ3GP9Z38ZF/},
}
```

## Abstract

Let = \M R_ 0^n n: M_ii = 0,\; M 1 = M^ 1 = 1\ be the derangement polytope (the zero-diagonal face of the Birkhoff polytope), of dimension D = n^2 - 3n + 1, and let ^ be its polar dual centered at the barycenter M_0 = 1n-1(J_n - I_n). We prove an exact, unconditional closed-form formula for the Euclidean volume of ^ for every integer n 3: \[ _eucl(^) = (n-1)^n^2-3n+1(n^2-3n+1)!\, (n-1)\,n^n-2\,(n-2)^n-1\, F(), \] where \[ F() = n!n^2\,[x^n]\! (1+x1-(n-1)x\,e^-nx) = n!n(n-1) _k=0^n (-n)^kk!(n-1)^n-k - (-n)^n-2n-1. \] The proof is completely elementary in four steps: (1)~determining the exact Laplacian spectrum \0^(1), (n-2)^(n-1), n^(n-1), (2n-2)^(1)\ of the bipartite graph K_n,n M_n, yielding (K_n,n M_n) = (n-1)n^n-2(n-2)^n-1 and total unimodularity of Gale duality; (2)~applying the canonical row-sum perturbation _r = (,,,-(n-1)), _c = 0, which places the valid bases converging to each derangement D_n in exact bijection with the spanning in-arborescences of the directed graph K_n (id ^-1) rooted at n; (3)~evaluating (K_n (id)) = 1n^2 _r=1^c ((n-1)^ _r - (-1)^ _r) explicitly via Tutte's directed Matrix-Tree theorem; and (4)~summing over all derangement cycle types via the exponential formula. As consequences we prove the exact asymptotic Birkhoff ratio _n F()/F() = e^-2, exact Mahler products M(D_3) = 4 and M(D_4) = 567/100 (M(D_4)/M(_5) = 7/4, (D_4) 0.728110 > 2/ via Machin's bound > 281476/89625 > 3), the Gaussian saddlepoint asymptotic law M_gauss()/M(_D) e^-3/2(en/(2))^n-3/2, and a companion formula for the symmetric derangement (fractional 2-matching) polytope (^sym)^. All finite algebraic, spectral, arborescence, and rational-bound claims are verified across four independent layers (AST=(0,0,0), 12 certificates, pytest -W error 10/10, pure- Init Lean~4.36.0 20/20, and three inspected 300-DPI figures).

## Full Text

AIRR.SCIENCE · ARR-2026-09DGVFJ3GP9Z38ZF v1 [Mathematics] 19 Dec 2026

Exact Volume of the Polar Dual of the Derangement
Polytope
via Directed Spanning In-Arborescences, the e−2
Birkhoff Ratio,
and Exact Mahler Products
Lluis Eriksson
editor@airr.science
Protocol: AIRR-FOUNDER-1.0 · Series: MSI Frontier #16, Cycle 49

December 18, 2026

Abstract
∈ Rn×n
≥0

Let Dn = {M
: Mii = 0, M 1 = M ⊤ 1 = 1} be the derangement polytope (the
zero-diagonal face of the Birkhoff polytope Bn ), of dimension D = n2 − 3n + 1, and let Dn◦ be
1
(Jn − In ). We prove an exact, unconditional
its polar dual centered at the barycenter M0 = n−1
closed-form formula for the Euclidean volume of Dn◦ for every integer n ≥ 3:
2

Voleucl (Dn◦ ) =

(n − 1)n −3n+1
p
F (Dn ),
(n2 − 3n + 1)! (n − 1) nn−2 (n − 2)n−1

where
F (Dn ) =


n
X
1+x
n!
(−n)k
(−n)n−2
n! n
−nx
[x
]
e
=
(n − 1)n−k −
.
2
n
1 − (n − 1)x
n(n − 1)
k!
n−1
k=0

The proof is completely elementary in four steps: (1) determining the exact Laplacian spectrum
{0(1) , (n − 2)(n−1) , n(n−1) , (2n − 2)(1) } of the bipartite graph Kn,n \ Mn , yielding τ (Kn,n \ Mn ) =
(n − 1)nn−2 (n − 2)n−1 and total unimodularity of Gale duality; (2) applying the canonical rowsum perturbation εr = (η, . . . , η, −(n − 1)η), εc = 0, which places the valid bases converging to
each derangement π ∈ Dn in exact bijection with the spanning in-arborescences
of the directed
Qc
graph Kn \ (id ∪ π −1 ) rooted at n; (3) evaluating τ (Kn \ (id ∪ π)) = n12 r=1 ((n − 1)ℓr − (−1)ℓr )
explicitly via Tutte’s directed Matrix-Tree theorem; and (4) summing over all derangement cycle
types via the exponential formula. As consequences we prove the exact asymptotic Birkhoff
ratio limn→∞ F (Dn )/F (Bn ) = e−2 , exact Mahler products M (D3 ) = 4 and M (D4 ) = 567/100
(M (D4 )/M (∆5 ) = 7/4, Eff(D4 ) ≈ 0.728110 > 2/π via Machin’s bound π > 281476/89625 >
3), the Gaussian saddlepoint asymptotic law Mgauss (Dn )/M (∆D ) ∼ e−3/2 (en/(2π))n−3/2 , and
a companion formula for the symmetric derangement (fractional 2-matching) polytope (Dnsym )◦ .
All finite algebraic, spectral, arborescence, and rational-bound claims are verified across four
independent layers (AST=(0,0,0), 12 certificates, pytest -W error 10/10, pure-Init Lean 4.36.0
20/20, and three inspected 300-DPI figures).

1

Introduction

The derangement polytope Dn = {M ∈ Bn : Mii = 0 for all 1 ≤ i ≤ n} is the convex hull of the
!n derangement permutation matrices in Sn . As a face of the Birkhoff polytope Bn , it inherits total
unimodularity from the bipartite incidence matrix of Kn,n \ Mn (where Mn = {(i, i) : 1 ≤ i ≤ n} is
a perfect matching), while losing the vertex transitivity of Bn because derangements partition into
distinct cycle types (ℓ1 , . . . , ℓc ) with ℓr ≥ 2. In companion papers, we obtained exact all-n Euclidean
1


Table 1: Exact combinatorial and volumetric data for Dn◦ (3 ≤ n ≤ 10), from cert 01, cert 06, and
cert 12.
n

D

!n

τ (Kn,n \ Mn )

F (Dn )

F (Dn )/F (Bn )

3
4
5
6
7
8
9
10

1
5
11
19
29
41
55
71

2
9
44
265
1,854
14,833
133,496
1,334,961

6
384
40,500
6,635,520
1,575,656,250
513,684,799,488
2.2058 × 1014
1.2080 × 1017

2
42
1,764
112,920
10,461,030
1,323,668,304
219,613,596,552
4.6280 × 1013

0.111111
0.109375
0.117600
0.121013
0.123496
0.125233
0.126531
0.127536

Voleucl (Dn◦ )
√
2 6/3
√ ≈ 1.632993
567 6/320 ≈ 4.340190
≈ 9.210331 × 10−1
≈ 6.873356 × 10−3
≈ 1.098225 × 10−6
≈ 2.460490 × 10−12
≈ 5.447 × 10−20
≈ 8.829 × 10−30
2

polar dual volumes for the full Birkhoff polytope Bn◦ (Cycle 47: Voleucl (Bn◦ ) = (n − 1)! n(n−1) /((n −
1)2 )!, with Gale factor F (Bn ) = (n − 1)! nn−1 ) and for the symmetric Birkhoff polytope (Bnsym )◦
(Cycle 48).
Here we show that Dn◦ also admits an exact, unconditional closed-form Euclidean volume for every
n ≥ 3, driven by a remarkably clean interplay between directed spanning in-arborescences and the
exponential formula for derangements. Unlike Bn , different derangement cycle types carry strictly
distinct facet-cone volumes (e.g., at n = 6, cycle type (3, 3) contributes 441 arborescences whereas
(2, 2, 2) contributes only 384), yet their cycle-length weights factor multiplicatively across cycles and
collapse to a single rational generating function multiplied by e−nx .
Notation. Fix an integer n ≥ 3. Let En = {(i, j) ∈ [n]2 : i ̸= j} (m = n(n − 1) entries), let
Vn = {W ∈ Rn×n : Wii = 0, W 1 = W ⊤ 1 = 0} equipped with the Frobenius inner product ⟨W, X⟩ =
1
Tr(W ⊤ X), and let D = dim Vn = n(n−1)−(2n−1) = n2 −3n+1. Let M0 = n−1
(Jn −In ) ∈ relint(Dn )
1
be the barycenter of Dn , where every off-diagonal entry equals n−1 . The polar dual inside Vn is
Dn◦ = {W ∈ Vn : ⟨W, M − M0 ⟩ ≤ 1 ∀M ∈ Dn } .
The facet inequalities Me ≥ 0 (e ∈ En ) translate to ⟨−(n − 1)PV (Ee ), M − M0 ⟩ ≤ 1, where Ee = ei e⊤
j
E
(2n−1)×m
n
and PV : R
→ Vn is the orthogonal projection onto ker(A), with A ∈ R
the reduced
incidence matrix of Kn,n \ Mn (all n row sums and the first n − 1 column sums). Thus Dn◦ =
conv{we : e ∈ En } with we = −(n − 1)PV (Ee ).

2

Main Theorem

Theorem 1 (Exact polar dual volume of the derangement polytope). For every integer n ≥ 3, the
Euclidean volume of Dn◦ in the Frobenius-orthonormal subspace Vn of dimension D = n2 − 3n + 1 is
2

Voleucl (Dn◦ ) =

(n − 1)n −3n+1
p
F (Dn ),
(n2 − 3n + 1)! (n − 1) nn−2 (n − 2)n−1

(1)

where F (Dn ) is given equivalently by the exponential generating function and the finite sum


n
X
1+x
(−n)k
(−n)n−2
n! n
n!
−nx
F (Dn ) = 2 [x ]
e
=
(n − 1)n−k −
.
n
1 − (n − 1)x
n(n − 1)
k!
n−1

(2)

k=0

Table 1 records exact values for 3 ≤ n ≤ 10, comparing F (Dn ) with the full Birkhoff Gale factor
F (Bn ) = (n − 1)! nn−1 .

2


3

Spectrum, Gale Duality, and Directed In-Arborescences

Lemma 2 (Exact Laplacian spectrum and spanning trees of Kn,n \ Mn ). For every n ≥ 3, the
Laplacian matrix L of the bipartite graph Kn,n \ Mn has exact spectrum
n
o
spec(L) = 0(1) , (n − 2)(n−1) , n(n−1) , (2n − 2)(1) .
Consequently, det(AA⊤ ) = τ (Kn,n \Mn ) = (n−1) nn−2 (n−2)n−1 , and every spanning-tree submatrix
AT (|T | = 2n − 1) satisfies | det(AT )| = 1.
Proof. In the bipartition [n] ⊔ [n], the Laplacian has block form


(n − 1)In −(Jn − In )
L=
.
−(Jn − In ) (n − 1)In
Decomposing Rn = span(1) ⊕ 1⊥ :
 On span(1), Jn − In acts as n − 1, so L reduces to
2n − 2.


n−1 −(n−1)
−(n−1) n−1


, with eigenvalues 0 and

 On each of the n−1 orthogonal directions v ∈ 1⊥ , Jn −In acts as −1, so L reduces to
with eigenvalues n − 2 and n.

n−1 1
1 n−1


,

By Kirchhoff’s Matrix-Tree theorem, the number of spanning trees is
τ (Kn,n \ Mn ) =

1
· (2n − 2) · (n − 2)n−1 · nn−1 = (n − 1) nn−2 (n − 2)n−1 .
2n

Because Kn,n \ Mn is bipartite, its incidence matrix A is totally
P unimodular, so | det(AT )| = 1 for
every spanning tree T , and Cauchy-Binet gives det(AA⊤ ) = T | det(AT )|2 = τ (Kn,n \ Mn ).
Lemma 3 (Gale duality and canonical perturbation bijection). Let W ∈ RD×m have columns we =
−(n − 1)PV (Ee ) in an orthonormal basis of Vn .
(a) For every spanning tree T of Kn,n \ Mn with complement T c = En \ T ,
(n − 1)D
| det(WT c )| = p
.
τ (Kn,n \ Mn )

(3)

(b) Fix a small parameter η > 0 and define the balanced row/column perturbation g(η) = (1 +
εr ; 1 + εc ) by
εr,i = +η

(1 ≤ i ≤ n − 1),

εr,n = −(n − 1)η,

εc,j = 0

(1 ≤ j ≤ n).

Then g(η) is generic (no basic feasible solution of Ax = g(η) has a zero entry), every valid
basis T satisfies limη↓0 xT = Pπ for a unique derangement π ∈ Dn , and for each fixed π ∈ Dn
the valid bases converging to Pπ are in exact bijection with the spanning in-arborescences of the
directed graph Kn \ (id ∪ π −1 ) rooted at vertex n.
1
W form an orthonorProof. (a) Since PV projects orthogonally onto ker(A), the rows of QV = − n−1
mal basis of ker(A). By the
orthogonal-complement
determinant
identity
(Jacobi/Plücker-Gale),
p
| det((QV )T c )| = | det(AT )|/ det(AA⊤ ) for every (2n − 1)-subset T ⊂ En . Using | det(AT )| = 1 and
Lemma 2, and scaling
P all D columns by −(n − 1), yieldsP(3).
(b) Note that ni=1 εr,i = (n − 1)η − (n − 1)η = 0 = nj=1 εc,j (verified in Lean thm18). Let T be
any spanning tree of Kn,n \ Mn with solution xT = A−1
T g(η). As η ↓ 0, if xT > 0 then xT converges
to a basic feasible solution of Ax = 1, x ≥ 0, which is a vertex Pπ of Dn for a unique derangement
π ∈ Dn . Hence T must contain the n edges Mπ = {(i, π(i)) : 1 ≤ i ≤ n}, plus n − 1 extra edges
H ⊆ En \ Mπ .

3


Relabel columns via j 7→ π −1 (j). This maps Mπ to the identity matching {(i, i)} and maps
the forbidden diagonal Mn to {(i, π −1 (i))}. Writing xii = 1 + yi on the matching edges and ze on
e ∈ H, the graph H projected onto vertex set [n] (by contracting each pair (ri , ci ) into vertex i) is an
undirected spanning tree of Kn with edges oriented from row index to column index, avoiding both
self-loops (i, i) and forbidden arcs (i, π −1 (i)). At each vertex i ∈ [n], the row and column equations
read
X
X
yi +
ze = εr,i ,
yi +
ze = εc,i .
e∈δ − (i)

e∈δ + (i)

Subtracting cancels yi identically and yields the net-flow system
(
X
X
+η
ze = δi ,
δi =
ze −
−(n − 1)η
e∈δ − (i)
e∈δ + (i)

1 ≤ i ≤ n − 1,
i = n.

(4)

For any edge e ∈ H, deleting e from the underlying tree splits [n] into a component S ⊆ [n − 1] not
containing n and its complement [n] \ S containing n. Summing (4) over i ∈ S cancels all internal
edges and yields
X
±ze =
δi = |S| η > 0,
i∈S

with a plus sign if and only if e is directed from S toward n. Thus no entry ze is ever zero, and ze > 0
for all e ∈ H holds if and only if every edge of H points toward n, i.e., H is a spanning in-arborescence
of Kn \ (id ∪ π −1 ) rooted at n. Conversely, for any such in-arborescence, ze = |S|η > 0 for all e ∈ H,
and back-substitution gives xii = 1 + yi = 1 + O(η) > 0 for all sufficiently small η > 0.
Lemma 4 (Exact arborescence count byP
cycle type). For every n ≥ 3 and every derangement π ∈ Dn
c
with cycle lengths (ℓ1 , . . . , ℓc ) (ℓr ≥ 2,
r=1 ℓr = n), the number of spanning in-arborescences of
−1
Kn \ (id ∪ π ) rooted at n is
c

τ (π) := τ Kn \ (id ∪ π

−1


1 Y
) = 2
(n − 1)ℓr − (−1)ℓr .
n


(5)

r=1

Proof. Since π and π −1 have the same cycle type, we may work with Kn \ (id ∪ π). Its out-degree
Laplacian is
Lπ = (n − 2)In − (Jn − In − Pπ ) = (n − 1)In + Pπ − Jn ,
where Pπ is the permutation matrix of π. Both Lπ 1 = 0 and 1⊤ Lπ = 0. By Tutte’s directed
Matrix-Tree theorem, τ (π) equals any (n − 1) × (n − 1) principal cofactor of Lπ , which equals n1
times the product of P
theQn − 1 nonzero eigenvalues of Lπ (since the adjugate equals cof · Jn , so
tr(adj Lπ ) = n · cof = i j̸=i λj , and λ0 = 0).
Because Pπ commutes with Jn and fixes 1, the eigenvalues of (n − 1)In + Pπ are:
 the trivial eigenvalue (n − 1) + 1 = n on span(1), which −Jn shifts to λ0 = 0;
 all remaining eigenvalues of (n − 1)In + Pπ on 1⊥ , unchanged by −Jn .

For each cycle of length ℓr , the eigenvalues of Pπ are ωℓkr = e2πik/ℓr (k = 0, . . . , ℓr − 1), whose product
after adding n − 1 is
ℓY
r −1

(n − 1) + ωℓkr


ℓr

= (−1)

ℓY
r −1


−(n − 1) − ωℓkr = (−1)ℓr (−(n − 1))ℓr − 1 = (n − 1)ℓr − (−1)ℓr .

k=0

k=0

Multiplying over r = 1, . . . , c includes the single trivial eigenvalue n on span(1) once, so
c 
Y


Y
(n − 1)ℓr − (−1)ℓr = n
λ(Lπ ) = n2 τ (π).

r=1

λ̸=0

4


Proof of Theorem 1. For small η > 0, let Dn (η) = {x ≥ 0 : Ax = g(η)} be translated by the
η
perturbed interior point M0 (η) ∈ relint(Dn (η)) obtained by adding n−2
adjustments so that M0 (η) →
εr,i
εr,j
1
1
M0 = n−1
(Jn − In ) as η ↓ 0 (explicitly, M0 (η)ij = n−1
+ n−2
− (n−1)(n−2)
for i ̸= j, which has
1
exact row sum 1 + εr,i , exact column sum 1, and every off-diagonal entry n−1 + O(η) > 0). By
Lemma 3(b), Dn (η) is simple, so its polar dual Dn (η)◦ (taken in Vn about M0 (η)) is simplicial and
triangulated by cones from 0 to the facets conv{we (η) : e ∈ T c } over all valid spanning trees T , where
1
we (η) = (n−1)M
we . By Lemma 3(a),
0 (η)e
Voleucl (Dn (η)◦ ) =

X Y
1
(n − 1)D
p
.
D! τ (Kn,n \ Mn ) T valid e∈T c (n − 1)M0 (η)e

As η ↓ 0, Dn (η) − M0 (η) → Dn − M0 in Hausdorff distance (with 0 uniformly in the interior), so
Voleucl (Dn (η)◦ ) → Voleucl (Dn◦ ), while every factor ((n − 1)M0 (η)e )−1 → 1. Because the valid
P basis set
depends only on the sign of η > 0, Lemma 3(b) and Lemma 4 yield (1) with F (Dn ) = π∈Dn τ (π).
To evaluate F (Dn ), apply the exponential formula to permutations whose cycles all have length
ℓ ≥ 2, weighted by (n − 1)ℓ − (−1)ℓ :


X (n − 1)ℓ − (−1)ℓ
n2 F (Dn ) = n! [xn ] exp
xℓ 
ℓ
ℓ≥2

n

= n! [x ] exp(− ln(1 − (n − 1)x) − (n − 1)x + ln(1 + x) − x)


1+x
−nx
n
e
.
= n! [x ]
1 − (n − 1)x
1+x
n
1
1
Finally, the partial-fraction decomposition 1−(n−1)x
= n−1
· 1−(n−1)x
− n−1
gives


1+x
[x ]
e−nx
1 − (n − 1)x
n

n


=

n X (−n)k
(−n)n
(n − 1)n−k −
.
n−1
k!
(n − 1)n!
k=0

Multiplying by n!/n2 yields the finite sum in (2).

4

The e−2 Birkhoff Ratio, Exact Mahler Products, and Asymptotics

Corollary 5 (Exact e−2 asymptotic Birkhoff ratio). Let F (Bn ) = (n − 1)! nn−1 be the full Birkhoff
Gale factor from Cycle 47. Then
lim

F (Dn )

n→∞ F (Bn )

= e−2 ≈ 0.1353352832.

Proof. Divide the finite sum in (2) by (n − 1)! nn−1 :
F (Dn )
n
=
F (Bn )
n−1


 n

k
1 nX 1
n
(−1)n−2
1−
−
−
.
n
k!
n−1
(n − 1) · (n − 1)! · n
k=0

n
The tail term vanishes as O(1/(n · n!)). For the main term, n−1
→ 1, (1 − 1/n)n → e−1 , and the
P
k
truncated exponential sum converges uniformly to e−n/(n−1) → e−1 (since k>n 2k! → 0). Thus the
limit is e−1 · e−1 = e−2 .

4.1

Exact Mahler products for n = 3, 4

1
Proposition 6 (Exact Mahler products and efficiency bound). With Dn centered at M0 = n−1
(Jn −
In ):

5


Figure 1: (a) Exact Euclidean polar dual volumes Voleucl (Dn◦ ) (Theorem 1, peaking at n = 4),
compared with (Bnsym )◦ (Cycle 48) and Bn◦ (Cycle 47). (b) Convergence of the exact Gale-sum ratio
F (Dn )/F (Bn ) to e−2 ≈ 0.135335 (Corollary 5).

Figure 2: (a) Relative arborescence counts τ (π)/τ̄n across all derangement cycle types for n = 4, 5, 6, 7
(Lemma 4); odd-cycle derangements carry strictly higher weight than all-2-cycle derangements.
(b) Exact four-level Laplacian spectrum of Kn,n \ Mn for n = 3, . . . , 10 (Lemma 2).
√
6, Vol(D3◦ ) = 2 6/3, and M (D3 ) = 4 = M (∆1 ) = M ([−1, 1]).
√
(b) For n = 4 (D = 5):√ Vol(D4 ) = 8 6/15 (verified by exact 9-vertex convex hull in
pytest), Vol(D4◦ ) = 567 6/320, M (D4 ) = 567/100 = 5.67, M (D4 )/M (∆5 ) = 7/4 = 1.75,
M (D4 )/M ([−1, 1]5 ) = 1701/2560, and Eff(D4 ) ≈ 0.728110 > 2/π.

(a) For n = 3 (D = 1): Vol(D3 ) =

√

Proof. The polar volumes follow from Theorem 1. For n = 3, D3 is the segment joining the √
two
3-cycle permutation matrices P(123) and P(132) , whose Frobenius distance is ∥P(123) − P(132) ∥F = 6.
For n = 4 (D = 5), ω5 = 8π 2 /15, so ω52 = 64π 4 /225 and
567/100
5103
32
Eff(D4 ) =
=
> 5 =
4
4
64π /225
256π
π
5

 5
2
⇐⇒ 5103π > 8192.
π

By Machin’s formula and alternating Taylor truncation, π > 4(4(1/5 − 1/375) − 1/239) =
281476/89625 > 3, and 5103 · 3 = 15309 > 8192 (cert 09, Lean thm17).

6


Figure 3: (a) Super-simplicial Mahler ratio M (K)/M (∆D ): exact values for Dn (n = 3, 4), Gaussian
proxy and e−3/2 (en/2π)n−3/2 asymptote (n = 3, . . . , 12), and full Birkhoff exact values from Cycle 47.
(b) Santaló-Mahler efficiency Eff(K) against the simplex ∆D , the cube limit 2/π, and the universal
simplex limit e/(2π).

4.2

Gaussian saddlepoint proxy and super-simplicial scaling

Consider the maximum-entropy independent exponential model Mij ∼ Exp(n − 1) for all (i, j) ∈ En .
1
⊤
⊤
The row/column sum vector R = AM has covariance ΣR = (n−1)
2 AA , so det(ΣR ) = det(AA )/(n−
p
p
1)2(2n−1) and the factor det(AA⊤ ) = τ (Kn,n \ Mn ) cancels identically in the Jacobian ratio.
With constant density p(M ) = (n − 1)n(n−1) e−n(n−1) on Dn , the Gaussian saddlepoint volume proxy
simplifies to
en(n−1)
Volgauss (Dn ) =
,
(2π)n−1/2 (n − 1)n2 −3n+1
and the factor (n − 1)D cancels identically when multiplied by (1):
Mgauss (Dn ) = Volgauss (Dn ) Voleucl (Dn◦ ) =

en(n−1) F (Dn )
p
.
(2π)n−1/2 D! (n − 1) nn−2 (n − 2)n−1

By Corollary 5 and Stirling’s formula, as n → ∞ (cert 10, pytest test 09),


 en n−3/2
Mgauss (Dn )
∼ e−3/2
,
M (∆n2 −3n+1 )
2π

Mgauss (Dn )
M (B2D )

1/D
−→

e
≈ 0.432628.
2π

(We do not prove the asymptotic Edgeworth factor limn→∞ ln(Voleucl (Dn )/ Volgauss (Dn )) here; exact
ratios at n = 3, 4 are 1.2017 and 1.2128.)
Remark 7 (Companion symmetric derangement corollary). Applying the same loop-deletion step to
the symmetric Birkhoff polytope (Cycle 48) yields the fractional 2-matching / symmetric derangement
polytope Dnsym = {M ∈ Bnsym : Mii = 0} (D = n(n − 3)/2, n ≥ 4), whose Gale factor satisfies
2
F (Dnsym ) = n! [y n ] (1 + y)e−y+(n−1)y /2 (= 2, 6, 84, 520 for n = 3, 4, 5, 6; cert 11, Lean thm19).

5

Four-Layer Verification and Formalization Scope

Every computable claim is verified across four independent layers executed on Linux (ovh-compute):
1. Zero-float exact arithmetic (scripts/verify zero float.py). Passes AST AUDIT=(0,0,0)
and generates 12 SHA-256-indexed JSON certificates (data/MANIFEST.json).

7


Table 2: Exact formalization scope of EqPuzzleDerangementDual.lean (20/20 pure-Init theorems,
0 sorry).
Lean theorems

What is machine-checked

thm01-thm03
thm04-thm06
thm07-thm10
thm11-thm12
thm13, thm18
thm14-thm17
thm19-thm20

All-n dimension, Laplacian trace/rank, and τ (Kn,n \ Mn ) algebraic identities
Exact τ (Kn,n \ Mn ) (n = 3, . . . , 7) and τ (π) cycle formulas (n = 3, . . . , 7)
Exact cycle-type sums and finite-sum F (Dn ) values (n = 3, . . . , 8)
Exact squared polar volumes (n = 3, 4) and F (Dn )/F (Bn ) (n = P
3, 4, 5)
All-n Gaussian exponent cancellation and perturbation balance
δi = 0
M (D3 ) = 4, M (D4 ) = 567/100, 7/4, 1701/2560, π > 3 ⇒ Eff(D4 ) > 2/π
Symmetric derangement values (2, 6, 84, 520) and summary table (n = 3, . . . , 8)

Analytic steps in prose (not in Lean): Kirchhoff/Tutte Matrix-Tree, Hausdorff continuity, EGF, e−2 limit, Stirling asymptotics.

2. Independent pytest suite (tests/test all.py). All 10 tests pass under pytest -v -W
error (2.39 s), including independent ConvexHull polar/primal volume checks at n = 3, 4,
Laplacian spectrum checks, random Gale-ratio checks at n = 5, SymPy EGF checks, and asymptotic verification at n = 500.
3. Pure-Init Lean 4.36.0 (lean/EqPuzzleDerangementDual.lean).
Compiles under
-DwarningAsError=true with bundled lean/lean-toolchain (v4.36.0); all 20 theorems pass
AuditAxioms.lean with zero sorry, zero ofReduceBool/native decide, and pass leanchecker
--fresh.
4. Visual and typographic audit. All three 300-DPI figures were visually inspected after generation; clean A4 PDF with zero errors, zero hyperref warnings, zero overfull boxes, zero bad
Unicode, and zero path leaks.
Table 2 calibrates the exact boundary between machine-checked Lean statements and prose analytic proofs.

6

Open Problems and Disclosures

1. Edgeworth constant for Dn . Determine cder = limn→∞ ln(Voleucl (Dn )/ Volgauss (Dn )) rigorously via local central limit / saddlepoint methods [3, 1].
2. Exact cube crossover for Dn . Identify the smallest n∗ with Eff(Dn∗ ) < 2/π (the Gaussian
proxy places the crossing between n = 5 and n = 6).
3. General k-forbidden-matching faces. Establish exact closed-form polar volumes for Bn with
k forbidden diagonal entries (0 < k < n), bridging Cycle 47 (k = 0) and Cycle 49 (k = n).
AI assistance and conflict disclosure. Protocol: AIRR-FOUNDER-1.0. operator conflict:
true. This research, proof derivation, exact verification software, Lean 4.36.0 formalization, figures,
and manuscript were produced with AI assistance from Google Antigravity under the direction of
Lluis Eriksson (editor@airr.science).

References
[1] A. Barvinok and J. A. Hartigan, Maximum entropy Gaussian approximations for the number of
integer points and volumes of polytopes, Adv. Appl. Math. 45 (2010), 252-289.
[2] M. Beck and D. Pixton, The Ehrhart polynomial of the Birkhoff polytope, Discrete Comput. Geom.
30 (2003), 623-637.
[3] E. R. Canfield and B. D. McKay, The asymptotic volume of the Birkhoff polytope, Online J. Anal.
Comb. 4 (2009), 1-4.
8


[4] P. Flajolet and R. Sedgewick, Analytic Combinatorics, Cambridge University Press, 2009.
[5] R. Schneider, Convex Bodies: The Brunn-Minkowski Theory, 2nd ed., Cambridge University
Press, 2014.
[6] R. P. Stanley, Enumerative Combinatorics, Vol. 1, Cambridge University Press, 1997.
[7] W. T. Tutte, The dissection of equilateral triangles into equilateral triangles, Proc. Cambridge
Philos. Soc. 44 (1948), 463-482.

9
