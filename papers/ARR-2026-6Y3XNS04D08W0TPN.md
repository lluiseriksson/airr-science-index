# Exact All-Center Polar Dual Volume of the Doubly Substochastic Polytope, Exact Algebraic Santalo Point, and Birkhoff Pinch Limit

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6Y3XNS04D08W0TPN/](https://airr.science/papers/ARR-2026-6Y3XNS04D08W0TPN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6Y3XNS04D08W0TPN/ARR-2026-6Y3XNS04D08W0TPN-v1.pdf](https://airr.science/papers/ARR-2026-6Y3XNS04D08W0TPN/ARR-2026-6Y3XNS04D08W0TPN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6Y3XNS04D08W0TPN` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c51
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266y3xns04d08w0tpn.v1](https://n2t.net/ark:/77985/a1arr20266y3xns04d08w0tpn.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-Center Polar Dual Volume of the Doubly Substochastic Polytope, Exact Algebraic Santalo Point, and Birkhoff Pinch Limit. AIRR.SCIENCE, ARR-2026-6Y3XNS04D08W0TPN (v1). https://airr.science/papers/ARR-2026-6Y3XNS04D08W0TPN/

```bibtex
@article{arr_2026_6y3xns04d08w0tpn,
  author  = {Lluis Eriksson},
  title   = {{Exact All-Center Polar Dual Volume of the Doubly Substochastic Polytope, Exact Algebraic Santalo Point, and Birkhoff Pinch Limit}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6Y3XNS04D08W0TPN (v1)},
  url     = {https://airr.science/papers/ARR-2026-6Y3XNS04D08W0TPN/},
}
```

## Abstract

Let = \M R_ 0^n n: M 1 1,\; M^ 1 1\ be the doubly substochastic (partial permutation) polytope of full dimension D = n^2, with n^2 + 2n facets and _k=0^n nk^2 k! extreme points. For every integer n 1 and every symmetric interior center cJ_n with c (0, 1/n), setting a = 1/c and b = 1/(1 - nc), we prove the exact, unconditional closed-form polar dual volume align* n^2!\, \! ((- cJ_n)^) &= _k=0^n nk^2 k!\,W(n, k; a, b), \\ W(n, k; a, b) &= cases a^n^2, & k = 0, \\ a^n^2 - 2k\,b^k\, (a + (n-k)b)\,(a + nb)^k-1, & 1 k n. cases align* The proof decomposes (- cJ_n)^ into pyramids over its dual facets, exposes an exact k-dimensional totally unimodular Gale matrix at every rank-k partial permutation vertex, identifies the positive-cone bases with signed rooted spanning forests of K_k, and evaluates the resulting sum in closed form via the Tak\'acs-Cayley forest count k-1r-1k^k-r and the binomial theorem. As corollaries we obtain: (1)~the exact uniform-slack sequence F() = 2, 15, 268, 8945, 484446, 38888647, at c = 1/(n+1); (2)~the exact unique Santal\'o point c_n^* J_n as the root in (0, 1/n) of a degree-(2n-1) integer polynomial (cubic 5c^3-7c^2+5c-1=0 for n=2, quintic for n=3); (3)~the exact second-order modified-Bessel asymptotic expansion n c_n^* = 1 - 2n + c_2n^2 + o(n^-2) with c_2 = 7 - I_1(4)I_0(4)+I_1(4) 6.536618; (4)~exact boundary limits recovering the corner simplex as c 0^+ and the Birkhoff pinch coefficient n!\,n^n(n-1) as c 1/n^-; and (5)~exact Mahler products and -free / Machin-Taylor proofs that () > 2/ for n = 1, 2, 3 (including M(DS_2, 1/3) = 135/16 and (DS_3, c_3^*) 0.660952 > 2/). All finite algebraic, combinatorial, triangulation, and rational-bound claims are verified across four independent layers (AST=(0,0,0), 12 certificates, pytest -W error 10/10, pure- Init Lean~4.36.0 20/20 with leanchecker --fresh, and three inspected 300-DPI figures).

## Full Text

AIRR.SCIENCE · ARR-2026-6Y3XNS04D08W0TPN v1 [Mathematics] 19 Dec 2026

Exact All-Center Polar Dual Volume of the Doubly
Substochastic
Polytope, Exact Algebraic Santaló Point, and Birkhoff
Pinch Limit
Lluis Eriksson
editor@airr.science
Protocol: AIRR-FOUNDER-1.0 · Series: MSI Frontier #16, Cycle 51

December 19, 2026

Abstract
Let DS n = {M ∈ Rn×n
≥0 : M 1 ≤ 1,

⊤

M 1 ≤ 1} be the doubly substochastic (partial permu2
Pn
tation) polytope of full dimension D = n2 , with n2 + 2n facets and k=0 nk k! extreme points.
For every integer n ≥ 1 and every symmetric interior center cJn with c ∈ (0, 1/n), setting a = 1/c
and b = 1/(1 − nc), we prove the exact, unconditional closed-form polar dual volume
n2 ! Vol((DS n − cJn )◦ ) =

n  2
X
n

k

k=0

(
W (n, k; a, b) =

k! W (n, k; a, b),

2

an ,
k = 0,

n2 −2k k
k−1
a
b a + (n − k)b (a + nb)
, 1 ≤ k ≤ n.

The proof decomposes (DS n − cJn )◦ into pyramids over its dual facets, exposes an exact kdimensional totally unimodular Gale matrix at every rank-k partial permutation vertex, identifies the positive-cone bases with signed rooted spanning forests of Kk , and evaluates the
k−r
resulting sum in closed form via the Takács-Cayley forest count k−1
and the binor−1 k
mial theorem. As corollaries we obtain: (1) the exact uniform-slack sequence F (DS n ) =
2, 15, 268, 8945, 484446, 38888647, . . . at c = 1/(n + 1); (2) the exact unique Santaló point c∗n Jn
as the root in (0, 1/n) of a degree-(2n − 1) integer polynomial (cubic 5c3 − 7c2 + 5c − 1 = 0
for n = 2, quintic for n = 3); (3) the exact second-order modified-Bessel asymptotic expansion
I1 (4)
≈ 6.536618; (4) exact boundary limits recovnc∗n = 1 − n2 + nc22 + o(n−2 ) with c2 = 7 − I0 (4)+I
1 (4)
ering the corner simplex as c → 0+ and the Birkhoff pinch coefficient n! nn(n−1) as c → 1/n− ; and
(5) exact Mahler products and π-free / Machin-Taylor proofs that Eff(DS n ) > 2/π for n = 1, 2, 3
(including M (DS 2 , 1/3) = 135/16 and Eff(DS 3 , c∗3 ) ≈ 0.660952 > 2/π). All finite algebraic,
combinatorial, triangulation, and rational-bound claims are verified across four independent layers (AST=(0,0,0), 12 certificates, pytest -W error 10/10, pure-Init Lean 4.36.0 20/20 with
leanchecker --fresh, and three inspected 300-DPI figures).

1

Introduction

The doubly substochastic polytope


n
n


X
X
M
≤
1
∀j
DS n = M ∈ Rn×n
:
M
≤
1
∀i,
ij
ij
≥0


j=1

i=1

is the natural full-dimensional relaxation of the Birkhoff polytope Bn [2]. It has dimension D = n2 ,
n2 + 2n facets (Mij ≥ 0, row sums ri ≤ 1, column sums cj ≤ 1), and its extreme points are
the partial permutation matrices of rank k ∈ {0, 1, . . . , n} (equivalently, matchings in Kn,n ), giving
1


n 2
k=0 k k! vertices. While the primal volumes of Birkhoff and transportation polytopes have a vast

Pn


literature [8, 3], and exact polar dual volumes for the Birkhoff, symmetric Birkhoff, derangement,
and fractional perfect 2-matching polytopes were derived in Cycles 47-50, no closed-form expression
for the polar dual volume Vol((DS n − cJn )◦ ) appears to be known in the literature.
Here Jn is the n × n all-ones matrix, and by Sn × Sn and transpose invariance the interior
symmetric centers form the open segment {cJn : 0 < c < 1/n}, which contains the unique Santaló
point c∗n Jn of DS n . Remarkably, the polar dual volume admits a completely elementary, exact
formula simultaneously for all orders n ≥ 1 and all symmetric centers c ∈ (0, 1/n). Moreover, the
excess vectors in the normal cone at every rank-k extreme point depend only on k and n, yielding a
totally unimodular Gale matrix whose positive-cone triangulation is enumerated by rooted spanning
forests on Kk .
Organization. Section 2 proves the main all-(n, c) formula via exact Gale duality and the TakácsCayley forest theorem. Section 3 derives the uniform-slack sequence, the exact algebraic Santaló
equations, the modified-Bessel second-order asymptotic law, and the corner and Birkhoff pinch limits.
Section 4 presents exact primal triangulations, barycenters, Mahler products, and π-free / Machin
proofs of Eff(DS n ) > 2/π for n = 1, 2, 3. Section 5 documents the four-layer verification and
Lean 4.36.0 formalization scope.

2

Exact All-Center Polar Dual Volume Formula

For any polytope P ⊂ RD containing the origin in its interior, its polar dual is P ◦ = {W ∈ RD :
⟨W, M ⟩ ≤ 1 ∀M ∈ P }. Let Eij denote the standard matrix units in Rn×n , and let
Ri =

n
X

Eij ,

Cj =

j=1

n
X

Eij

(1 ≤ i, j ≤ n)

i=1

denote the row-sum and column-sum indicator matrices.
For c ∈ (0, 1/n), set a = 1/c > 0 and b = 1/(1 − nc) > 0. The n2 + 2n defining inequalities of
DS n − cJn take the normalized form ⟨v, M − cJn ⟩ ≤ 1 with exact facet normals

N (a, b) = −aEij (1 ≤ i, j ≤ n), bRi (1 ≤ i ≤ n), bCj (1 ≤ j ≤ n) .
(1)
Thus (DS n − cJn )◦ = conv(N (a, b)), and its boundary decomposes into one (D − 1)-dimensional dual
facet FP for each extreme point P of DS n , given by the convex hull of the facet normals in N (a, b)
that are tight at P . Summing the pyramid volumes Vol(conv(0, FP )) gives
X
n2 ! Vol((DS n − cJn )◦ ) =
W (P ; a, b),
P ∈vert(DS n )

where W (P ; a, b) = n2 ! Vol(conv(0, FP )). By Sn × Sn symmetry, W (P ; a, b) depends only on the
2
rank k = rank(P ) ∈ {0, 1, . . . , n}, and there are exactly nk k! partial permutations of rank k.
Theorem 1 (Exact all-center polar dual volume of DS n ). For every integer n ≥ 1 and every
c ∈ (0, 1/n), with a = 1/c and b = 1/(1 − nc),
2

◦

n ! Vol((DS n − cJn ) ) =

n  2
X
n

k! W (n, k; a, b),

(2)


2
W (n, k; a, b) = an −2k bk a + (n − k)b (a + nb)k−1 .

(3)

k=0

k

2

where W (n, 0; a, b) = an and, for every 1 ≤ k ≤ n,

2

In particular, at k = n the formula reduces to W (n, n; a, b) = a(n−1) bn (a + nb)n−1 .
2


P
Proof. Fix a rank-k partial permutation P = ki=1 Eii and set m = n − k. For k = 0 (P = 0), the
tight facets are precisely the n2 coordinate inequalities Mij ≥ 0, with normals −aEij . These form a
2
single orthogonal simplex with the origin, so W (n, 0; a, b) = | det(−aIn2 )| = an .
Assume now 1 ≤ k ≤ n. The tight facets at P are:
(i) the (n − k)2 = m2 lower-right entries −aEij (i, j > k),
(ii) the k(k − 1) off-diagonal entries −aEij (i ̸= j, 1 ≤ i, j ≤ k),
(iii) the 2km border entries −aEij (i ≤ k < j or j ≤ k < i),
(iv) the k row sums bRi (1 ≤ i ≤ k) and the k column sums bCi (1 ≤ i ≤ k).
2

Total count: n2 + k vectors in Rn . Notice that the m2 vectors in (i) are supported on the disjoint
coordinate block {i, j > k} and are completely orthogonal to all remaining dk + k = (n2 − m2 ) + k
vectors (here dk = 2km+k 2 ). They therefore factor out cleanly as a multiplicative determinant factor
2
am , reducing the computation to the dk -dimensional coordinate block Ik = {(i, j) : min(i, j) ≤ k},
where the remaining dk + k vectors form a matrix Vk ∈ Rdk ×(dk +k) of full row rank dk (since the dk
vectors in (ii), (iii), and the k vectors bRi span RIk ).
Step 1: Exact k-dimensional totally unimodular Gale matrix. Write each column of Vk as
sℓ uℓ , where uℓ is the unscaled {−1, 0, 1}-matrix (−Eij , Ri , or Ci ) and sℓ ∈ {a, b} is its positive scale.
For each i ∈ {1, . . . , k},
X
X

Ri − Ci =
(Eij − Eji ) =
(−Eji ) − (−Eij ) ,
j̸=i

P

j̸=i

P

so Ri − Ci + j̸=i (−Eij ) − j̸=i (−Eji ) = 0. Since these k relations are linearly independent (only
relation i involves Ri and Ci ) and dim ker(Vkunsc ) = k, the matrix Gk ∈ Rk×(dk +k) encoding these
relations is a Gale transform of the unscaled configuration Uk = {uℓ }. Explicitly, denoting by
e1 , . . . , ek the standard basis of Rk , the columns of Gk are:
 +ei for Ri (scale b, multiplicity 1) and for each border −Eij with j > k (scale a, multiplicity
m);
 −ei for Ci (scale b, multiplicity 1) and for each border −Eji with j > k (scale a, multiplicity m);
 ei − ej for each off-diagonal −Eij with 1 ≤ i ̸= j ≤ k (scale a, multiplicity 1).

Every basis B of Gk (a k-element subset of columns forming an invertible k×k matrix GB ) corresponds
to a rooted spanning forest of Kk with one signed root vector ±er per connected component. Repeated
leaf deletion reduces GB to a diagonal matrix with entries ±1, so | det(GB )| = 1: the matrix Gk
is totally unimodular. Since the restriction of Uk to the dk coordinates excluding the k diagonal
entries (i, i) and using Ri yields a unimodular basis of determinant ±1, exact Gale duality [10, 4]
gives | det(UB c )| = | det(GB )| = 1 for every basis B of Gk . Restoring the column scales yields
| det(VB c )| =

Y

sℓ =

ℓ∈B
/

a2km+k(k−1) b2k
Q
.
ℓ∈B sℓ

(4)

Step 2: Positive-cone chamber and rooted-forest enumeration. Because scaling columns of
Vk by positive constants sℓ > 0 preserves the signs of all linear dependencies (equivalently, divides
columns of Gk by sℓ > 0 without altering any positive-cone membership y ∈ pos(GB )), the Gale-dual
formula [4] for the normalized volume of the pyramid conv(0, FP ) is
W (n, k; a, b)
=
am2

X

| det(VB c )|

B:y∈int(pos(GB ))

for any generic vector y ∈ Rk lying in a full-dimensional chamber of the Gale arrangement. (Indeed,
the normal cone of the unscaled dual facet satisfies the exact positive-combination identity since
3


every vertex of FP lies on the hyperplane ⟨W, P − cJn ⟩ = 1, and our choice y = 1 = (1, . . . , 1) is
strictly generic.)
P
Choose y = (1, . . . , 1) ∈ Rk>0 . Let B be a basis of Gk with ℓ∈B αℓ gℓ = 1. Since B is a spanning
forest of Kk with one signed root ±erT per connected component T :
 Summing the coordinates over all vertices i ∈ T annihilates every edge eu − ev inside T , leaving
±αrT = |T | ≥ 1. Hence αrT > 0 if and only if the root vector is +erT (coming from RrT or one
of the m border vectors −ErT ,j with j > k), and 1 never lies on a root-omitting wall.
 Removing any edge e of T splits off a nonempty subtree Te ⊂ T not containing rT . Summing
the coordinates over i ∈ Te yields ±αe = |Te | ≥ 1, so αe > 0 if and only if e = eu − ev is oriented
from Te toward rT (unique in-arborescence orientation, since both eu − ev and ev − eu appear in
Gk ).

Therefore 1 lies in the interior of pos(GB ) if and only if the underlying combinatorics of B is a
rooted spanning forest on [k] with r ∈ {1, . . . , k} components, each root choosing either Ri (factor
1/b in (4)) or one of m border vectors (factor m/a), and each of the k − r edges choosing its unique
in-arborescence orientation (factor 1/a).
Step 3: Takács-Cayley summation. By the Takács-Cayley formula [9, 6], the
of rooted
 number
k−r . Substituting
k
spanning forests on k labeled vertices with exactly r connected components is k−1
r−1
this count into (4) gives


  
k 
X
W (n, k; a, b)
k − 1 k−r 1 m r 1 k−r
2km+k(k−1) 2k
=a
b
k
+
r−1
b
a
a
am2
r=1


k
X
k−1
= a2km+k(k−2) bk
(kb)k−r (a + mb)r
r−1
r=1
k−1
2km+k(k−2) k
=a
b (a + mb) a + (m + k)b
.
2

Multiplying by am and using m2 + 2km + k(k − 2) = (m + k)2 − 2k = n2 − 2k (Lean thm01) and
m = n − k establishes (3).
Remark 2 (Independence of the Gale chamber). For m = n − k, the direct Gale-matrix enumeration
in certificate 02 verifies that y = (1, . . . , 1), a generic perturbation y = (100, 101, . . .), and the
opposite chamber y = (−100, −101, . . .) all produce the exact same polynomial W (n, k; a, b) with
all | det(GB )| = 1 for every (k, m) tested up to n = 4. For n = 2 the total simplifies to P2 (a, b) =
(a + b)4 − b4 = a(a + 2b)(a2 + 2ab + 2b2 ) (Lean thm04-thm05), and for n = 3 to P3 (a, b) = a4 (a +
3b)(a4 + 6a3 b + 18a2 b2 + 24ab3 + 18b4 ) (Lean thm06-thm07).

3

Uniform-Slack Sequence, Exact Santaló Point, and Boundary
Limits

1
Corollary 3 (Uniform-slack sequence). At the unique center c = n+1
where all n2 + 2n facets sit at
1
equal slack c = 1 − nc = n+1 (so a = b = n + 1),

◦ 
1
2
2
n ! Vol DS n −
Jn
= (n + 1)n F (DS n ),
n+1
n  2
X
n
F (DS n ) = 1 +
k! (n + 1 − k) (n + 1)k−1 .
k
k=1

The first ten values are (cert 04, Lean thm08-thm09):
2, 15, 268, 8945, 484446, 38888647, 4346202680,
646002504513, 123331619987290, 29427635417120831.
4


Proposition 4 (Exact algebraic Santaló point). For every n ≥ 1, the unique Santaló point of DS n
is c∗n Jn , where c∗n is the unique root in (0, 1/n) of a primitive integer polynomial Qn (c) of degree
2n − 1:
Q1 (c) = 2c − 1,

c∗1 = 21 ,

Q2 (c) = 5c3 − 7c2 + 5c − 1,

c∗2 ∈ (0.297680, 0.297681),

c∗3 ∈ (0.221909, 0.221910).
R
1
Proof. For any convex body K ⊂ RD , the polar volume x 7→ Vol((K − x)◦ ) = D
S D−1 (hK (u) −
⟨x, u⟩)−D dσ(u) is strictly convex on int(K) (since t 7→ t−D is strictly convex on (0, ∞)) and diverges
at ∂K [7, 5]. Because DS n is invariant under row permutations, column permutations, and transposition, the unique minimizer of x 7→ Vol((DS n − x)◦ ) must be fixed by this group, hence has the form
c∗n Jn for a unique c∗n ∈ (0, 1/n). Setting a = 1/c and b = 1/(1 − nc) in (2) gives a rational function
2
of c with denominator cn (1 − nc)2n−1 ; differentiating and clearing denominators produces Qn (c) of
degree 2n − 1 (cert 07, Lean thm16-thm17).
Q3 (c) = 90c5 − 125c4 + 92c3 − 40c2 + 10c − 1,

Theorem 5 (Modified-Bessel second-order asymptotic law for c∗n ). Write nc∗n = 1 − αn∗ /n. Then
αn∗ → 2 and, more precisely,
αn∗ = 2 −

c2
+ o(n−1 ),
n

c2 = 3 + 2

S ′ (2)
I1 (4)
=7−
≈ 6.53661812,
S(2)
I0 (4) + I1 (4)

(5)

where S(α) = I0 (2α) + I1 (2α) and Iν denotes the modified Bessel function of the first kind.
Proof. Set c = n1 (1 − αn ) with α ∈ (0, n), and re-index (2) by j = n − k. The j = 0 (k = n) term
2
is Tn (α) = n! nn +n−1 (1 − α/n)−n(n−1) α−(2n−1) , whose own minimizer satisfies (n − 1)(1 − nc) =
3
2
−3 ) (Lean thm19). For 0 ≤ j ≤ n, the exact term
(2n − 1)c, i.e., nc = nn(n−1)
2 +n−1 = 1 − n + n2 + O(n
ratio is

j 

Tn−j (α)
n!
α2
1 − α/n
= 2
1+j
.
Rn,j (α) =
Tn (α)
j! (n − j)! nj 1 − α/n
α
On any compact interval [a0 , b0 ] ⊂ (0, ∞) and for n > 2b0 , each term and its α-derivative are
n!
dominated by a summable series of order O((2b20 )j (1 + j)2 /j!2 ) since (n−j)!n
j ≤ 1. By dominated
convergence, uniformly on [a0 , b0 ],
n
X

Rn,j (α) −→ S(α) =

j=0
d
and dα
ln

Pn

′
j=0 Rn,j (α) → S (α)/S(α).

∞
X
α2j

∞
X

j=0

j=1

+
j!2

α2j−1
= I0 (2α) + I1 (2α),
j!(j − 1)!

Since I0′ (z) = I1 (z) and I1′ (z) = I0 (z) − I1 (z)/z, we have

S ′ (α) = 2I0 (2α) + (2 − 1/α)I1 (2α), so S ′ (2)/S(2) =

2I0 (4)+ 32 I1 (4)
I0 (4)+I1 (4)

I1 (4)
= 2 − 2(I0 (4)+I
and hence
1 (4))

I1 (4)
3 + 2S ′ (2)/S(2) = 7 − I0 (4)+I
.
1 (4)
P
Differentiating ln fn (α) = ln Tn (α) + ln nj=0 Rn,j (α) yields
n

X
n(n − 1) 2n − 1
d
d
ln fn (α) =
−
+
ln
Rn,j (α).
dα
n−α
α
dα
j=0

−1
Fix any ε > 0 and evaluate at α± = 2− c2n∓ε (note α− < α+ ). Expanding n(n−1)
n−α± = n−1+2 +O(n )
c2 ∓ε
1
−1
and − 2n−1
α± = −(n − 2 + 2 ) + O(n ) gives

d
3 − c2 ± ε S ′ (2)
ε
ln fn (α± ) =
+
+ o(1) = ± + o(1).
dα
2
S(2)
2
Thus for all sufficiently large n, fn′ (α− ) < 0 < fn′ (α+ ). By strict convexity of c 7→ Vol((DS n − cJn )◦ )
(hence unimodality of fn ), the unique global minimizer satisfies α− < αn∗ < α+ , proving (5).
5


Figure 1: (a) Normalized polar dual volume Vol((DS n − cJn )◦ )/ Volmin across θ = nc ∈ (0.32, 0.90)
for n = 1, 2, 3, 4, showing exact Santaló minima (•) and uniform-slack centers c = 1/(n + 1) (■).
(b) Convergence of n(2 − n(1 − nc∗n )) to the modified-Bessel constant c2 = 7 − I1 (4)/(I0 (4) + I1 (4)) ≈
6.5366 (Theorem 5), compared against the dominant k = n approximation (→ 3).

Figure 2: (a) Exact share of F (DS n ) contributed by rank-k partial permutations (k = n, n−1,
n−2, ≤
 k−r
n − 3) for n = 2, 3, 4, 5 (cert 01). (b) Exact Takács-Cayley component distribution k−1
k
/(k +
r−1
k−1
1)
of rooted spanning forests on [k] for k = 2, . . . , 8 (cert 03).
Corollary 6 (Corner simplex and Birkhoff pinch limits). For every n ≥ 1:
2

(a) P
As c → 0+ , limc→0+ cn n2 ! Vol((DS n − cJn )◦ ) = 1, matching the corner simplex {M ≥ 0 :
Mij ≤ 1}◦ dominated by P = 0.
(b) As c → 1/n− , limc→1/n− (1−nc)2n−1 n2 ! Vol((DS n −cJn )◦ ) = n! nn(n−1) , where the codimension(2n−1) pinch onto the Birkhoff polytope Bn is dominated solely by the n! full permutation vertices
2
(k = n), factoring as n! · nn−1 · n(n−1) (cert 08, Lean thm11-thm12).
Table 1 summarizes exact dimensions, vertex/facet counts, F (DS n ), uniform-slack polar volumes,
Santaló points, and Birkhoff pinch coefficients for n = 1, . . . , 6 (all values copied verbatim from zerofloat cert 12).

6


Table 1: Exact invariants of DS n and (DS n − cJn )◦ for n = 1, . . . , 6 (source: cert 12, rounded
decimals via qdec).
n

D = n2

|V (DS n )|

|F (DS n )|

F (DS n )

Vol◦unif

c∗n

n(1 − nc∗n )

1
2
3
4
5
6

1
4
9
16
25
36

2
7
34
209
1546
13327

3
8
15
24
35
48

2
15
268
8945
484446
38888647

4.00000000
50.62500000
193.60282187
65.23502310
0.88793455
0.00027722

0.5000000000
0.2976807024
0.2219099160
0.1787707686
0.1503024558
0.1299233816

0.500000
0.809277
1.002811
1.139668
1.242439
1.322758

Table 2: Exact Mahler products and efficiencies of DS n for n = 1, 2, 3 (source: cert 09; 2/π ≈
0.636620).

4

n

D

Vol(DS n )

Munif

Mbar

MSantalo

MSan /M (∆D )

Eff San

1
2
3

1
4
9

1
1/6
107/60480

4
135/16 = 8.437500
917632/2679075

4.000000
7.769633
0.262505

4.000000
7.767048
0.261919

1.000000
1.431622
3.448999

1.000000
0.751500
0.660952

Exact Primal Triangulations, Mahler Products, and Cube
Threshold

Using zero-float Bareiss determinant summation and exact interior/boundary facet pairing over integer 0/1 triangulations (cert 06, independently cross-checked by scipy in pytest test 07), we obtain
the exact primal volumes and barycenters bn Jn :
 n = 1 (D = 1): Vol(DS 1 ) = 1, b1 = 1/2 = c∗1 .
 n = 2 (D = 4, 4 simplices, 4 interior / 12 boundary facets): Vol(DS 2 ) = 4/4! = 1/6, b2 =
3/10 = 0.300000 (vs. c∗2 ≈ 0.297681).
 n = 3 (D = 9, 607 simplices, 1809 interior / 2452 boundary facets): Vol(DS 3 ) = 642/9! =
107/60480, b3 = 721/3210 ≈ 0.224611 (vs. c∗3 ≈ 0.221910).

Table 2 reports the exact Mahler products M (DS n , c) = Vol(DS n ) Vol((DS n − cJn )◦ ) and Santaló2 )1/D (source: cert 09). In every case the Blaschke-Santaló
Mahler efficiencies Eff(K) = (M (K)/ωD
1
∗
ordering M (cn ) ≤ M (bn ) ≤ M ( n+1 ) holds strictly for n ≥ 2.
Proposition 7 (Strict cube-limit dominance for n = 1, 2, 3). For n = 1, 2, 3, both the uniform-slack
and Santaló-point efficiencies satisfy Eff(DS n ) > 2/π:
(a) For n = 2 (D = 4), ω42 = π 4 /4, so at c = 1/3, Eff(DS 2 , 1/3)4 = 135/(4π 4 ) > 16/π 4 since
135 > 64 (π-free; Lean thm15); at c∗2 , MSan > 4 likewise gives Eff > 2/π (π-free).
7169
π > 1.
(b) For n = 3 (D = 9), ω92 = (32π 4 /945)2 , so Eff(DS 3 , 1/4)9 > (2/π)9 ⇐⇒ 12288
By Machin’s formula and alternating Taylor truncation, π > 4(4(1/5 − 1/375) − 1/239) =
281476/89625 > 3, and 7169 · 3 = 21507 > 12288 (cert 10, Lean thm20). At the Santaló
minimum c∗3 , Eff(DS 3 , c∗3 ) ≈ 0.660952 > 2/π (cert 09).

5

Four-Layer Verification and Formalization Scope

Every computable claim and every table entry in this paper is backed by four independent layers
executed on Linux (ovh-compute):
1. Zero-float exact arithmetic (scripts/verify zero float.py). Passes AST AUDIT=(0,0,0)
and generates 12 SHA-256-indexed JSON certificates (data/MANIFEST.json), including pureinteger Bareiss triangulation certificates for DS 2 and DS 3 .
7


Figure 3: (a) Santaló-Mahler efficiency Eff(DS n ) for n = 1, 2, 3 (uniform slack and Santaló point)
versus the simplex ∆D , the cube limit 2/π ≈ 0.6366, and the simplex limit e/(2π) ≈ 0.4326. (b) Convergence to the Birkhoff pinch limit n! nn(n−1) as ε = 1 − nc → 0+ for n = 1, 2, 3, 4 (Corollary 6).
Table 3: Exact formalization scope of EqPuzzleDoublySubstochastic.lean (20/20 pure-Init, finite
algebraic/combinatorial identities).
Lean theorems

Exact machine-checked statement

thm01-thm02, thm12, thm19
thm03
thm04-thm07
thm08-thm11
thm13-thm15
thm16-thm18
thm20

All-(m, k) and all-n exponent and dominant-minimizer
identities
 k−r
P
k
=
(k
+
1)k−1 (k = 1, . . . , 6)
Takács-Cayley rooted-forest totals r k−1
r−1
4
4
Exact P2 (1, b) = (1 + b) − b , P3 (1, b), and factorizations
Exact F (DS n ) (n = 1, . . . , 8), |V (DS n )| (n = 1, . . . , 6), pinch coeffs (n = 1, . . . , 5)
Exact Vol◦unif (n = 2, 3), M (DS 2 , 1/3) = 135/16, π-free 135 > 64
Rational brackets for Q2 , Q3 roots and beats-uniform certificates
Machin π > 281476/89625 > 3 ⇒ Eff(DS 3 , 1/4) > 2/π

2. Independent pytest suite (tests/test all.py). All 10 tests pass under pytest -v -W
error (1.58 s), independently verifying ConvexHull dual volumes (n = 2, 3 across multiple
centers), direct cycle-free rooted-forest enumeration (k = 1, . . . , 5), Gale rank, primal hulls and
barycenters, Santaló convexity, and Bessel convergence at n = 400.
3. Pure-Init Lean 4.36.0 (lean/EqPuzzleDoublySubstochastic.lean). Compiles under
-DwarningAsError=true (497 ms) with bundled lean/lean-toolchain (v4.36.0); all 20 theorems pass AuditAxioms.lean (16 with no axioms, 1 with [propext], 3 with [propext,
Quot.sound]; zero Classical.choice, zero sorry, zero ofReduceBool/native decide) and
leanchecker --fresh.
4. Visual and typographic audit. All three 300-DPI figures were visually inspected; clean A4
PDF with zero errors, zero hyperref warnings, zero overfull boxes, zero bad Unicode, and zero
leaks.
Table 3 gives the exact scope of the Lean formalization: all 20 theorems check finite algebraic,
combinatorial, or rational-bound identities. The Gale-duality geometry, Takács-Cayley proof, strict
convexity of the Santaló functional, and dominated-convergence Bessel proof are established in prose
above and are not formalized in Lean.

6

Open Problems and Disclosures

◦
1. Symmetric doubly substochastic polytope (DS sym
Our preliminary probe yields
n ) .
sym
1
◦
D
D! Vol((DS n − n+1 Jn ) ) = (n + 1) · {2, 6, 28} for n = 1, 2, 3 (D = n+1
2 ). Determine
the exact all-n formula via signed Type-B forests (target for Cycle 52).

8


2. Cube crossover for DS n . Determine the smallest n∗ such that Eff(DS n∗ , c∗n∗ ) < 2/π.
3. Rectangular partial permutations DS ◦m,n . Extend Theorem 1 to m×n matrices with m < n
and general centers cJm,n (and arbitrary row/column capacities).
AI assistance and conflict disclosure. Protocol: AIRR-FOUNDER-1.0. operator conflict:
true. This research, proof derivation, exact verification software, Lean 4.36.0 formalization, figures,
and manuscript were produced with AI assistance from Google Antigravity under the direction of
Lluis Eriksson (editor@airr.science).

References
[1] A. Barvinok and J. A. Hartigan, Maximum entropy Gaussian approximations for the number of
integer points and volumes of polytopes, Adv. Appl. Math. 45 (2010), 252-289.
[2] G. Birkhoff, Tres observaciones sobre el álgebra lineal, Univ. Nac. Tucumán Rev. Ser. A 5 (1946),
147-151.
[3] J. A. De Loera, F. Liu, and R. Yoshida, A generating function for all semi-magic squares and
the volume of the Birkhoff polytope, J. Algebraic Combin. 30 (2009), 113-139.
[4] J. A. De Loera, J. Rambau, and F. Santos, Triangulations: Structures for Algorithms and
Applications, Springer, 2010.
[5] M. Meyer and S. Reisner, Shadow systems and volumes of polar convex bodies, Mathematika 53
(2006), 129-148.
[6] J. Pitman, Coalescent random forests, J. Combin. Theory Ser. A 85 (1999), 165-193.
[7] L. A. Santaló, An affine invariant for convex bodies of n-dimensional space, Portugaliae Math.
8 (1949), 155-161.
[8] R. P. Stanley, Linear homogeneous Diophantine equations and magic labelings of graphs, Duke
Math. J. 40 (1973), 607-632.
[9] L. Takács, On Cayley’s formula for counting forests, J. Combin. Theory Ser. A 53 (1990),
321-323.
[10] G. M. Ziegler, Lectures on Polytopes, Springer, 1995.

9
