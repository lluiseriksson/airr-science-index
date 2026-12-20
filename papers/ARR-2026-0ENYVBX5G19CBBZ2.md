# Matrix-Forest Resolvent Monotonicity, Sharp Poisson-Binomial Ratios, and the Collins-Shor Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0ENYVBX5G19CBBZ2/](https://airr.science/papers/ARR-2026-0ENYVBX5G19CBBZ2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0ENYVBX5G19CBBZ2/ARR-2026-0ENYVBX5G19CBBZ2-v1.pdf](https://airr.science/papers/ARR-2026-0ENYVBX5G19CBBZ2/ARR-2026-0ENYVBX5G19CBBZ2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0ENYVBX5G19CBBZ2` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif17c1v2
- **AIRR-RATING-1.4 Screening:** 8.15/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260enyvbx5g19cbbz2.v1](https://n2t.net/ark:/77985/a1arr20260enyvbx5g19cbbz2.v1)

## How to Cite

> Lluis Eriksson (2026). Matrix-Forest Resolvent Monotonicity, Sharp Poisson-Binomial Ratios, and the Collins-Shor Conjecture. AIRR.SCIENCE, ARR-2026-0ENYVBX5G19CBBZ2 (v1). https://airr.science/papers/ARR-2026-0ENYVBX5G19CBBZ2/

```bibtex
@article{arr_2026_0enyvbx5g19cbbz2,
  author  = {Lluis Eriksson},
  title   = {{Matrix-Forest Resolvent Monotonicity, Sharp Poisson-Binomial Ratios, and the Collins-Shor Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0ENYVBX5G19CBBZ2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-0ENYVBX5G19CBBZ2/},
}
```

## Abstract

Let T be a tree of order n 3 with distance matrix D(T) and normalized Graham-Lovasz distance characteristic polynomial coefficients d_k(T) = (-1)^n-1 _k(T)/2^n-k-2 > 0 (0 k n-2). The Collins-Shor conjecture (Conjecture~9 of Collins~1989, attributed there to P.~Shor and stated without floor or ceiling; normalized form: Conjecture~1.2 of Aalipour et al.~2018) asserts that d_0(T),, d_n-2(T) is unimodal with peak between n/2 and n - n/ 5. Aalipour et al.\ proved unimodality and the bounds (n-2)/(1+d) M(T) 2n/3, where M(T) is the peak location and d is the diameter. We prove the upper half of the conjecture, in its ceiling form, for all trees of order n 3, with a -2/5 sharpening, together with an unconditional lower bound one integer below the conjectured floor: \[ n2 - 1 \; \; M(T) \; \; (1 - 1 5) n - 25 \; \; n - n 5. \] The proof has four parts. (i)~The matrix-forest functional (T) = n - ((I + L(T))^-1) strictly decreases under every nontrivial Csikvari generalized tree shift. The proof uses a rooted-tree Schur complement bound p_A'(1)/p_A(1) 1/2 and Fibonacci-Lucas d'Ocagne identities, and gives (S_n) (T) (P_n) = n - (n L_2n + 2 F_2n)/(5 F_2n) < (1 - 1/ 5)n - 2/5. (ii)~A Poisson-binomial ratio inequality (_k/ _k-1 (m-k+1)/(m-k) whenever p_i k) follows from Hoeffding's extreme-point argument; we claim no novelty for it. It yields the bracket (T) M(T) (T), where (T) is the Darroch mean. (iii)~The Graham-Lovasz inverse and Cauchy interlacing place (T) strictly inside ((T) - _n-1/(1+ _n-1),\, (T)). (iv)~On Star-of-Stars trees T(k,a,r), exact rational identities prove _k ((T(k,a,r)) - n/2) = -1/2 for every fixed a 1, r 0. Certified rational enclosures show that is not monotone under tree shifts at n = 11. The analytic proofs are the primary evidence. A pure- Init Lean~4 development (26 audited theorems, listed in Appendix~ app:lean) machine-checks the Fibonacci-Luc

## Full Text

AIRR.SCIENCE · ARR-2026-0ENYVBX5G19CBBZ2 v1 [Mathematics] 19 Dec 2026

Matrix-Forest Resolvent Monotonicity, Sharp
Poisson-Binomial Ratios, and the Collins-Shor
Conjecture
Lluis Eriksson
editor@airr.science

December 2026

Abstract
Let T be a tree of order n ≥ 3 with distance matrix D(T ) and normalized GrahamLovasz distance characteristic polynomial coefficients dk (T ) = (−1)n−1 δk (T )/2n−k−2 > 0
(0 ≤ k ≤ n − 2). The Collins-Shor conjecture (Conjecture 9 of Collins 1989, attributed there
to P. Shor and stated without floor or ceiling; normalized form: Conjecture 1.2 of Aalipour
√ et
al. 2018) asserts that d0 (T ), . . . , dn−2 (T ) is unimodal with peak between ⌊n/2⌋ and ⌈n − n/ 5⌉.
Aalipour et al. proved unimodality and the bounds ⌊(n − 2)/(1 + d)⌋ ≤ M (T ) ≤ ⌈2n/3⌉, where
M (T ) is the peak location and d is the diameter.
We prove the upper half of the conjecture, in its ceiling form, for all trees of order n ≥ 3,
with a −2/5 sharpening, together with an unconditional lower bound one integer below the
conjectured floor:


jnk
1
n
2
− 1 ≤ M (T ) ≤
1− √
≤ n− √ .
n−
2
5
5
5
The proof has four parts. (i) The matrix-forest functional Φ(T ) = n − tr((I + L(T ))−1 ) strictly
decreases under every nontrivial Csikvari generalized tree shift. The proof uses a rooted-tree
Schur complement bound p′A (1)/pA (1) ≥ 1/2 and Fibonacci-Lucas d’Ocagne
identities, and
√
gives Φ(Sn ) ≤ Φ(T ) ≤ Φ(Pn ) = n − (nL2n + 2F2n )/(5F2n ) < (1 − 1/ 5)n
P − 2/5. (ii) A
pi ≥ k) follows
Poisson-binomial ratio inequality (πk /πk−1 ≥ (m − k + 1)/(m − k) whenever
from Hoeffding’s extreme-point argument; we claim no novelty for it. It yields the bracket
⌊µDar (T )⌋ ≤ M (T ) ≤ ⌈µDar (T )⌉, where µDar (T ) is the Darroch mean. (iii) The Graham-Lovasz
inverse and Cauchy interlacing place µDar (T ) strictly inside (Φ(T ) − λn−1 /(1 + λn−1 ), Φ(T )).
(iv) On Star-of-Stars trees T (k, a, r), exact rational identities prove limk→∞ (µDar (T (k, a, r)) −
n/2) = −1/2 for every fixed a ≥ 1, r ≥ 0. Certified rational enclosures show that µDar is not
monotone under tree shifts at n = 11.
The analytic proofs are the primary evidence. A pure-Init Lean 4 development (26 audited
theorems, listed in Appendix A) machine-checks the Fibonacci-Lucas and Pell identities, the
rooted-tree recursion bound, and the scalar inequality steps. The matrix-level steps are not
formalized: the Graham-Lovasz inverse, interlacing, Sherman-Morrison, the Schur reduction,
and the Hoeffding and Darroch arguments. Eleven exact-Q/Z certificates complement the
proofs, including an exhaustive census of all 2,286 nonisomorphic trees of orders 3 to 13.

1

Introduction

Let T = (V, E) be a tree on n = |V | ≥ 3 vertices, and let D(T ) = (dT (u, v))u,v∈V be its distance
matrix. Write the distance characteristic polynomial as
det(D(T ) − xI) = (−1)n det(xI − D(T )) =

n
X
k=0

1

δk (T ) xk .


In their foundational 1978 memoir, Graham and Lovasz [7] proved that (−1)n−1 δk (T ) > 0 for
all 0 ≤ k ≤ n − 2 (with δn−1 (T ) = 0 and δn (T ) = (−1)n ), introduced the normalized integer
coefficients
(−1)n−1 δk (T )
dk (T ) :=
>0
(0 ≤ k ≤ n − 2),
2n−k−2
which count weighted subforests of T and satisfy d0 (T ) = n − 1 by the Graham-Pollak determinant
theorem [8], and conjectured that {dk (T )}n−2
k=0 is unimodal with its peak at ⌊n/2⌋.
Collins [4] disproved the peak-at-⌊n/2⌋ assertion by computing the distance polynomials of
stars Sn and paths Pn√
. The peak of Sn lies at ⌊n/2⌋ [4, Theorem 1], while the peak of Pn is
approximately (1 − 1/ 5)n ≈ 0.552786 n. The corrected peak envelope is Conjecture 9 of [4],
which Collins attributes to Peter Shor. We quote it in the normalized form of Aalipour et al. [1,
Conjecture 1.2] (arXiv version 3), verbatim:
Conjecture 1.1 (Collins-Shor [1, Conjecture 1.2]). “The [normalized] coefficients of the distance
characteristic polynomial for any tree T with n vertices are unimodal with peak between ⌊ n2 ⌋ and
⌈n − √n5 ⌉.”
Aalipour et al. note that Conjecture 9 of [4] is stated without the floor or the ceiling. They
also note that ⌊n/2⌋ is the intended lower bound (because of [4, Theorem 1]), and that the proof
of [4, Theorem 3] shows the ceiling is needed in the upper bound. The conjecture also appears
as Conjecture 2.6 of the survey [2], again without “normalized” and without floor and ceiling.
Throughout, M (T ) denotes a peak location, i.e. any element of arg max0≤k≤n−2 dk (T ), and we
work with the ceiling form
 


n
n
(1)
≤ M (T ) ≤ n − √ .
2
5
Our upper bound
√ is a bound on this ceiling form. It does not assert the unceilinged inequality
M (T ) ≤ n − n/ 5. Aalipour et al. report Sage computations that confirm Conjecture 1.1 for all
trees of order at most 20 [1].
Aalipour, Abiad, Berikkyzy, Hogben, Kenter, Lin, and Tait [1] proved that {dk (T )} is unimodal
and log-concave, using the real-rootedness of det(xI − D(T )) and Newton’s inequalities. Using
boundary coefficient ratios, they obtained the first general peak bounds [1, Theorems 3.3 (with
ρ = 0) and 3.6]:


 
n−2
2
≤ M (T ) ≤
n ,
(2)
1+d
3
where d = diam(T ) is the diameter
of T . Notice that the upper constant 2/3 ≈ 0.6667 leaves a
√
substantial gap above 1 − 1/ 5 ≈ 0.5528, while the lower bound ⌊(n − 2)/(1 + d)⌋ collapses to 0
on paths Pn and to O(1) on any tree family of linear diameter.

1.1

Main Results

In this paper we introduce a spectral-combinatorial framework connecting the Graham-Lovasz
inverse identity, the Chebotarev-Shamis matrix-forest resolvent [3], Csikvari’s Generalized Tree
Shift (GTS) poset [5], and a sharp Poisson-Binomial ratio theorem derived from Hoeffding’s
bilinear reduction [12]. Let L(T ) be the combinatorial Laplacian of T with eigenvalues 0 =
λ0 (T ) < λ1 (T ) ≤ · · · ≤ λn−1 (T ), and let D(T ) have eigenvalues µ1 (T ) > 0 > µ2 (T ) ≥ · · · ≥ µn (T )
(by Graham-Pollak inertia). Set e1 (T ) := µ1 (T )/2 > 0, sj (T ) := −µj (T )/2 > 0 for j = 2, . . . , n,
and define the matrix-forest functional Φ(T ) and the Darroch mean µDar (T ) by
Φ(T ) :=

n−1
X


λi (T )
= n − tr (I + L(T ))−1 ,
1 + λi (T )
i=1

µDar (T ) :=

n
X

1
.
1 + sj (T )
j=2

(3)

Let Fk and Lk denote the standard Fibonacci and Lucas numbers
(F0 = 0, F1 = 1; L0 = 2, L1 = 1;
√
Fk+2 = Fk+1 + Fk , Lk+2 = Lk+1 + Lk ), and let φ = (1 + 5)/2.
2


Theorem 1.2 (Matrix-Forest Extremality under Csikvari’s GTS). Every nontrivial Csikvari
Generalized Tree Shift T → T ′ along a path of arbitrary length ℓ ≥ 1 strictly decreases Φ:
Φ(T ′ ) < Φ(T ). Consequently, for every tree T of order n ≥ 3,
n
1
nL2n + 2F2n
,
−
= Φ(Sn ) ≤ Φ(T ) ≤ Φ(Pn ) = n −
2 n+1
5F2n

(4)

with unique extrema Sn and Pn for all n ≥ 4. Moreover, for every n ≥ 1,
2
1
2n
<
Φ(Pn ) = 1 − √ n − − √
5
5
5(φ4n − 1)


1
2
1− √ n− .
5
5


(5)

Theorem 1.3 (Exact Darroch Bracket for the Graham-Lovasz Peak). For every tree T of order
n ≥ 3, the sequence {dk (T )}n−2
k=0 is unimodal and every peak location M (T ) satisfies
⌊µDar (T )⌋ ≤ M (T ) ≤ ⌈µDar (T )⌉.

(6)

Theorem 1.4 (Complete Resolution of the Upper Half of Collins-Shor with −2/5 Sharpening).
For every tree T of order n ≥ 3, the Darroch mean satisfies the strict resolvent sandwich
Φ(T ) −

λn−1 (T )
< µDar (T ) < Φ(T ),
1 + λn−1 (T )

(7)

together with the exact Sherman-Morrison shift identity
Φ(T ) − µDar (T ) =

2
∥(I + L(T ))−1 τ ∥22
−
,
⊤
−1
(n − 1) − τ (I + L(T )) τ
µ1 (T ) − 2

(8)

where τv = 2 − degT (v). Consequently, every tree T of order n ≥ 3 satisfies
M (T ) ≤ ⌈Φ(Pn )⌉ ≤


1
2
1− √ n−
5
5


≤

n
n− √ .
5


(9)

Note√that the −2/5 offset in (9) is a strict improvement of 1 over Collins-Shor’s upper bound
⌈n − n/ 5⌉ on asymptotic density 2/5 = 40% of all positive integers n (39 of the 98 orders
n ∈ {3, . . . , 100}; see Figure 1).
Theorem 1.5 (Universal Linear Lower Bound Within One Integer and Exact Lower Frontier).
For every tree T of order n ≥ 3, we have µDar (T ) > n/2 − 1, and therefore unconditionally
n
− 1.
2

 

M (T ) ≥

(10)

Furthermore:
(a) Every tree T with Φ(T ) ≥ n/2 + 1 satisfies µDar (T ) > n/2 and hence the exact Collins-Shor
lower bound M (T ) ≥ ⌊n/2⌋.
(b) The exact Collins-Shor lower bound M (T ) ≥ ⌊n/2⌋ holds for all stars Sn (n ≥ 3), all balanced
double stars S(a, a) verified explicitly up to a = 50 (n = 102), and all 2,286 nonisomorphic
trees of orders n = 3 to 13 (Certificate C05).
(c) Consider the Star-of-Stars family T (k, a, r) with k, a ≥ 1 and r ≥ 0: a hub joined to k star
centers, each carrying a leaves, plus r hub leaves, of order n = 1 + k(a + 1) + r. For r = 0,
Φ(T (k, a, 0)) =

n 1
k+a+4
+ −
.
2 2 n+k+a+3

3

(11)


(a) Normalized Peak Bounds for Trees (n = 3 to 40)

0.8

(b) Exact Integer Sharpening Gain and Path Tightness
Strict gain ⌈(1 − 1/√ 5 )n⌉ − ⌈(1 − 1/√ 5 )n − 2/5⌉
Residual gap ⌈(1 − 1/√ 5 )n − 2/5⌉ − M(Pn)

0.6
0.5
0.4
Aalipour et al. (2018): ⌈2n/3⌉/n
Collins-Shor upper: ⌈(1 − 1/√ 5 )n⌉/n
Theorem 3: ⌈(1 − 1/√ 5 )n − 2/5⌉/n
Exact path peak M(Pn)/n
Star peak M(Sn)/n = ⌊n/2⌋/n
Theorem 4 lower: (⌊n/2⌋ − 1)/n
Aalipour et al. path lower: 0

0.3
0.2
0.1
0.0
5

10

15

20

25

Tree order n

30

35

Integer difference

Normalized peak M(T)/n

0.7
1

0

40

5

10

15

20

25

Tree order n

30

35

40

Figure 1: (a) Normalized peak envelope M (T )/n for trees of order n = 3 to 40: Aalipour et
al. [1] bounds (gray dashed), Collins-Shor upper bound (amber), Theorem 1.4 sharpened upper
bound (solid blue), exact path peaks M (Pn )/n (blue circles), star peaks M (Sn )/n = ⌊n/2⌋/n
(teal dotted), and Theorem 1.5 √
universal lower bound
(⌊n/2⌋ − 1)/n (solid crimson). (b) Exact
√
integer sharpening
gain ⌈(1 − 1/ 5)n⌉ − ⌈(1 − 1/ 5)n − 2/5⌉ ∈ {0, 1} alongside the residual path
√
gap ⌈(1 − 1/ 5)n − 2/5⌉ − M (Pn ) ∈ {0, 1}.
Hence limk→∞ (Φ(T (k, a, 0)) − n/2) = 1/2 − 1/(a + 2) for each fixed a, and Φ(T (k, a, 0)) −
n/2 → 1/2 as min(k, a) → ∞. For every fixed a ≥ 1 and r ≥ 0,
lim

k→∞


n
µDar (T (k, a, r)) −
2


1
=− ,
2

n−1
1
µDar (T (k, a, r)) −
= Oa,r
.
2
k
 

(12)

Finally, µDar is not monotone under Csikvari’s GTS. The single shift S(5, 4) → S11
along the central edge gives Φ(S11 ) = 65/12 < 185/34 = Φ(S(5, 4)), while µDar (S11 ) =
5.2875900959 . . . > 5.2865843035 . . . = µDar (S(5, 4)). The last inequality is certified by
disjoint rational enclosures of width 10−12 (Certificate C11).

2

Matrix-Forest Extremality under Csikvari’s Generalized Tree
Shift

For any tree T of order n, consider the spanning rooted forest generating polynomial
FT (x) := det(I + xL(T )) =

n−1
Y

(1 + xλi (T )).

i=1

By the matrix-forest theorem [3], FT (1) counts all spanning rooted forests of T , and logarithmic
differentiation at x = 1 yields
Φ(T ) =

2.1

n−1
X


λi (T )
F ′ (1)
= T
= n − tr (I + L(T ))−1 .
1 + λi (T )
FT (1)
i=1

Rooted-Tree Schur Complement Derivative Bound

Let (A, u0 ) be a finite tree rooted at u0 , and partition I + xL(A) with u0 first:
!

I + xL(A) =

1 + x degA (u0 )
−xc⊤
,
−xc
I + xHA
4

(13)


where HA is the Dirichlet Laplacian on V (A) \ {u0 } and c is the indicator vector of neighbors of
u0 in A. The Schur complement at u0 is SA (x) = 1 + pA (x), where
pA (x) := x degA (u0 ) − x2 c⊤ (I + xHA )−1 c.
For the trivial one-vertex rooted tree, pA (x) ≡ 0. Because HA is block-diagonal across the rooted
subtrees (A1 , v1 ), . . . , (Ad , vd ) attached to the children of u0 , applying the Schur complement
recursively on each child edge u0 vj produces an exact tree recursion.
Lemma 2.1 (Universal Rooted-Tree Schur Derivative Bound). Let (A, u0 ) be a rooted tree with
child subtrees (A1 , v1 ), . . . , (Ad , vd ) (d = degA (u0 )). Then
pA (x) =


d
X
x 1 + pAj (x)
j=1

1 + x + pAj (x)

(14)

.

In particular, pA (1) ≥ 0, p′A (1) ≥ 0, and for every nontrivial rooted tree (|V (A)| ≥ 2),
p′A (1)
1
≥ ,
pA (1)
2

(15)

with equality if and only if A is a star rooted at its center (pAj ≡ 0 for all j).
Proof. In the j-th branch attached to u0 through its child vj , eliminating V (Aj ) \ {vj } replaces
the diagonal entry at vj by 1 + x + pAj (x) (accounting for the edge u0 vj of weight x). Eliminating
vj then contributes

x 1 + pAj (x)
x2
gj (x) := x −
=
1 + x + pAj (x)
1 + x + pAj (x)
to pA (x), proving (14). We now prove pA (1) ≥ 0, p′A (1) ≥ 0, and 2p′A (1) ≥ pA (1) by structural
induction on |V (A)|. The base case |V (A)| = 1 gives pA (1) = p′A (1) = 0. For the inductive step,
let r = pAj (1) ≥ 0 and r′ = p′Aj (1) ≥ 0. Differentiating gj (x) at x = 1 gives
gj (1) =

1+r
> 0,
2+r

gj′ (1) =

(1 + r)2 + r′
> 0.
(2 + r)2

Therefore
2gj′ (1) − gj (1) =

2(1 + r)2 + 2r′ − (1 + r)(2 + r)
r(1 + r) + 2r′
=
≥ 0,
(2 + r)2
(2 + r)2

with equality if and only if r = r′ = 0 (meaning Aj is a single leaf). Summing over j = 1, . . . , d
yields 2p′A (1) ≥ pA (1), with equality if and only if every child vj is a leaf, i.e., A is a star rooted
at u0 .

2.2

Exact All-ℓ Path-Transfer Factorization and Fibonacci-Lucas Proof

Recall Csikvari’s Generalized Tree Shift (GTS) [5]: let u0 − u1 − · · · − uℓ (ℓ ≥ 1) be a path in a
tree T whose interior vertices u1 , . . . , uℓ−1 all have degree 2 in T , and let (A, u0 ) and (B, uℓ ) be
the rooted subtrees attached at the endpoints (each containing at least one edge outside the path
for a nontrivial shift). The shifted tree T ′ = GTS(T ; u0 , uℓ ) is obtained by detaching all edges of
B incident to uℓ and reattaching them to u0 . Csikvari [5] proved that the induced partial order
on trees of order n is graded with unique maximum Pn and unique minimum Sn .
Define the three families of tridiagonal path determinants for m ≥ 0:
U0 (x) = 1,

U1 (x) = 1 + 2x,

Um (x) = (1 + 2x)Um−1 (x) − x2 Um−2 (x)

(m ≥ 2),

V0 (x) = 1,

V1 (x) = 1 + x,

Vm (x) = (1 + x)Um−1 (x) − x Um−2 (x)

(m ≥ 2),

Wm (x) = (1 + x)Vm−1 (x) − x2 Vm−2 (x)

(m ≥ 2),

W1 (x) = 1,

2

so Wm (x) = det(I + xL(Pm )) is the spanning forest polynomial of Pm .
5


Lemma 2.2 (Path-Transfer Factorization and Exact Fibonacci-Lucas Evaluations). Let T → T ′
be a nontrivial GTS along a path u0 − · · · − uℓ (ℓ ≥ 1) with endpoint Schur functions p(x) = pA (x)
and q(x) = pB (x), and let NA (x) = det((I + xL(A)) \ u0 ), NB (x) = det((I + xL(B)) \ uℓ ). Then
FT (x)
= Wℓ+1 (x) + (p(x) + q(x))Vℓ (x) + p(x)q(x)Uℓ−1 (x),
NA (x)NB (x)
FT ′ (x)
= Wℓ+1 (x) + (p(x) + q(x))Vℓ (x).
NA (x)NB (x)

(16)

Moreover, for every ℓ ≥ 1, the values and derivatives at x = 1 are given in exact closed form by
Uℓ−1 (1) = F2ℓ ,

Vℓ (1) = F2ℓ+1 ,
Wℓ+1 (1) = F2ℓ+2 ,
′
5Uℓ−1 (1) = (5ℓ − 2)F2ℓ − ℓL2ℓ ,
10Vℓ′ (1) = (10ℓ + 1)F2ℓ+1 − (2ℓ + 1)L2ℓ+1 ,
′
5Wℓ+1
(1) = (5ℓ + 3)F2ℓ+2 − (ℓ + 1)L2ℓ+2 .

(17)
(18)

Proof. Eliminating V (A) \ {u0 } and V (B) \ {uℓ } from I + xL(T ) multiplies the determinant by
NA (x)NB (x) and leaves the (ℓ + 1) × (ℓ + 1) tridiagonal matrix with diagonal (1 + x + p(x), 1 +
2x, . . . , 1 + 2x, 1 + x + q(x)) and off-diagonal −x. Expanding linearly in the rank-1 diagonal
perturbations p(x) at u0 and q(x) at uℓ yields the first identity in (16); in T ′ , both A and B attach
at u0 , replacing the endpoint perturbations (p, q) by (p + q, 0), which gives the second identity.
At x = 1, the recurrence Um (1) = 3Um−1 (1)−Um−2 (1) with U0 (1) = 1 = F2 and U1 (1) = 3 = F4
yields Uℓ−1 (1) = F2ℓ since F2m+2 = 3F2m − F2m−2 . Then Vℓ (1) = 2F2ℓ − F2ℓ−2 = F2ℓ+1 and
Wℓ+1 (1) = 2F2ℓ+1 − F2ℓ−1 = F2ℓ+2 .
For Wn′ (1) (n = ℓ + 1), note that the diagonal entries of (I + L(Pn ))−1 follow from cofactor
expansion of the tridiagonal matrix I + L(Pn ): deleting row and column i (1 ≤ i ≤ n) splits Pn
into two single-end-perturbed paths of sizes i − 1 and n − i, whose determinants at x = 1 are
Vi−1 (1) = F2i−1 and Vn−i (1) = F2(n−i)+1 . Hence
tr (I + L(Pn ))−1 =


n
1 X
F2i−1 F2(n−i)+1 .
F2n i=1

Define S(n) := ni=1 F2i−1 F2(n−i)+1 . Using F2(n+1−i)+1 + F2(n−1−i)+1 = 3F2(n−i)+1 on 1 ≤ i ≤ n
and evaluating the boundary terms gives the exact recurrence
P

S(n + 2) + S(n) = 3S(n + 1) + F2n+2

(n ≥ 0).

Meanwhile, R(n) := nL2n + 2F2n satisfies R(0) = 0 = 5S(0), R(1) = 5 = 5S(1), and
R(n + 2) + R(n) − 3R(n + 1) = L2n+4 − L2n = 5F2n+2
by Lm+4 − Lm = 5Fm+2 . By induction, 5S(n) = nL2n + 2F2n for all n ≥ 0, which gives
′ (1) formula. Differentiating
Wn′ (1) = nWn (1)−S(n) = ((5n−2)F2n −nL2n )/5 and verifies the Wℓ+1
′ = 2U
′
′
′
′
the defining recurrences Um
m−1 + 3Um−1 − 2Um−2 − Um−2 and Vm = Um−1 + 2Um−1 −
′
2Um−2 − Um−2 at x = 1 and checking ℓ = 1, 2 establishes the remaining two formulas in (18) by
′ (1) = W ′ (1)).
the same two-step induction (and note Uℓ−1 (1) = Wℓ (1), Uℓ−1
ℓ
Proof of Theorem 1.2. Let FeT = FT /(NA NB ) and FeT ′ = FT ′ /(NA NB ). By (13) and (16), Φ(T ) >
Φ(T ′ ) is equivalent to the strict positivity of
∆ := FeT′ (1)FeT ′ (1) − FeT (1)FeT′ ′ (1).
′ (1), V = V (1), V ′ = V ′ (1), W = W
′
′
Write U = Uℓ−1 (1), U ′ = Uℓ−1
ℓ
ℓ+1 (1), W = Wℓ+1 (1),
ℓ
and p = pA (1) > 0, q = pB (1) > 0, p′ = p′A (1), q ′ = p′B (1). Because FeT = FeT ′ + pqU with
FeT ′ = W + (p + q)V , direct expansion gives the exact two-term decomposition

h

i

h

i

∆ = (p′ q + pq ′ )U W + pq(U ′ W − U W ′ ) + (p′ q 2 + p2 q ′ )U V + pq(p + q)(U ′ V − U V ′ ) .
6

(19)


(a) Exact Φ(T) vs μDar(T) Across All 235 Trees (n = 11)

5.6

0.4

Exact rational gap

Darroch mean μDar(T)

5.7

(b) Exact All-ℓ GTS Fibonacci Positivity Gaps (ℓ = 1 to 15)
0.5

All 235 trees (n = 11)
Resolvent ceiling μDar = Φ
Star S11 (unique min Φ)
Double star S(5, 4) (min μDar)
Path P11 (unique max Φ)

5.5
5.4

0.3
0.2
0.1

5.3

GTS reversal: Φ ↓ , μDar ↑

5.40

5.45

5.50

5.55

5.60

Matrix-forest functional Φ(T)

γℓ + 1 − αℓ = (L2ℓ + 2F2ℓ − 2ℓ)/(5F2ℓF2ℓ + 2)

Asymptote 1/√ 5 ≈ 0.4472
γℓ + 1/2 − βℓ = (L2ℓ + 1F2ℓ − 4ℓ)/(10F2ℓF2ℓ + 1)
Asymptote 1/(2√ 5) ≈ 0.2236

0.0
5.65

5.70

2

4

6

8

Path length ℓ

10

12

14

Figure 2: (a) Exact matrix-forest functional Φ(T ) versus Darroch mean µDar (T ) across all 235
nonisomorphic trees of order n = 11. While Φ is uniquely minimized at S11 and uniquely
maximized at P11 , the tree shift S(5, 4) → S11 decreases Φ yet increases µDar . (b) Exact rational
GTS
√ positivity√gaps γℓ + 1 − αℓ and γℓ + 1/2 − βℓ for ℓ = 1 to 15, converging exponentially to
1/ 5 and 1/(2 5).
By Lemma 2.1, p′ ≥ p/2 and q ′ ≥ q/2, so p′ q + pq ′ ≥ pq and p′ q 2 + p2 q ′ ≥ 21 pq(p + q). Since
U, V, W, p, q > 0, substituting these bounds into (19) gives
′

∆ ≥ pq U W + U W − U W

′

1
+ pq(p + q)
U V + U ′V − U V ′ .
2


Now substitute (17) and (18) and apply the exact d’Ocagne identities L2ℓ+2 F2ℓ −L2ℓ F2ℓ+2 = −2 and
2
L2ℓ+1 F2ℓ − L2ℓ F2ℓ+1 = −2 (both immediate consequences of Cassini’s identity F2ℓ−1
− F2ℓ−2 F2ℓ =
1):
L2ℓ+2 F2ℓ − 2ℓ
,
5
L2ℓ+1 F2ℓ − 4ℓ
1
U V + U ′V − U V ′ =
.
2
10

U W + U ′W − U W ′ =

(20)
(21)

For every ℓ ≥ 1, elementary induction gives F2ℓ ≥ ℓ, L2ℓ+2 ≥ L4 = 7, and L2ℓ+1 ≥ L3 = 4 (with
L2ℓ+1 ≥ L5 = 11 for ℓ ≥ 2). Therefore L2ℓ+2 F2ℓ − 2ℓ ≥ 5ℓ > 0 and L2ℓ+1 F2ℓ − 4ℓ ≥ 0 (strictly
positive for ℓ ≥ 2). Consequently ∆ > 0 for all ℓ ≥ 1 and all nontrivial rooted subtrees A, B,
proving Φ(T ′ ) < Φ(T ).
Because every tree T of order n ≥ 4 other than Sn admits a downward GTS toward Sn and every
tree other than Pn admits an upward inverse GTS toward Pn [5], we obtain Φ(Sn ) ≤ Φ(T ) ≤ Φ(Pn )
with unique extrema at Sn and Pn . For Sn , the Laplacian eigenvalues are 0, 1 (multiplicity n − 2),
and n, giving Φ(Sn ) = (n − 2)/2 + n/(n + 1) = n/2 − 1/(n + 1). For Pn , Lemma 2.2 gives
2 =4>0
Φ(Pn ) = Wn′ (1)/Wn (1) =√n − (nL2n + 2F2n )/(5F2n ). Finally, Pell’s equation
L22n − 5F2n
√
2n
−2n
implies L2n /(5F2n ) > 1/ 5, and Binet’s formulas F2n = (φ − φ
)/ 5 and L2n = φ2n + φ−2n
give
L2n
1 φ4n + 1
1
2
,
= √ · 4n
=√ +√
4n
5F2n
φ
−
1
5
5
5(φ − 1)
establishing (5).

7


3

Sharp Poisson-Binomial Ratio Theorem and the Exact Darroch
Bracket

We now connect the peak M (T ) of {dk (T )} directly to the Darroch mean µDar (T ). Let PT (t) :=
Qn
P
k
(t + sj ) = n−1
j=2
k=0 ck t (with cn−1 = 1, c−1 := 0). Because tr(D(T )) = 0, we have cn−2 =
Pn
j=2 sj = µ1 (T )/2 = e1 . Scaling Observation 3.1 of [1] gives the normalized polynomial
n−2
X
1
ℓT (x) := − n−2 det(2xI − D(T )) = 4(e1 − x)PT (x) = −4xn +
dk (T ) xk ,
2
k=0

so that

dk (T ) = 4 e1 ck − ck−1

(22)

(0 ≤ k ≤ n − 2).


(23)

Dividing PT (t) by PT (1) = j=2 (1 + sj ) turns the coefficients πk := ck /PT (1) into the probability
P
mass function of a Poisson-Binomial random variable X = nj=2 Ber(pj ) with success probabilities
P
pj := 1/(1 + sj ) ∈ (0, 1) and mean E[X] = nj=2 pj = µDar (T ).
Qn

Lemma 3.1 (Sharp Poisson-Binomial Ratio Inequality). Let m ≥ 2, let p1 , . . . , pm ∈ (0, 1), and
P
Qm
Pm
j
let m
j=0 πj t =
i=1 ((1 − pi ) + pi t). For every integer k ∈ {1, . . . , m − 1} satisfying
i=1 pi ≥ k,
πk
m−k+1
1
≥
= 1+
.
πk−1
m−k
m−k

(24)

Proof. First we show that πk /πk−1 is nondecreasing in each coordinate pi . Fix i and write
Q
P
j
r̸=i ((1 − pr ) + pr t) =
j Qj t . Then πk = pi Qk−1 + (1 − pi )Qk and πk−1 = pi Qk−2 + (1 − pi )Qk−1 .
Differentiating πk /πk−1 with respect to pi yields a numerator equal to
(Qk−1 − Qk )πk−1 − (Qk−2 − Qk−1 )πk = Q2k−1 − Qk−2 Qk ≥ 0,
by Newton’s log-concavity inequality for the real-rooted polynomial j Qj tj . Since i pi ≥ k,
P
P
the rescaled vector p̃ := (k/ i pi ) p lies in (0, 1)m , is coordinatewise ≤ p, and has i p̃i = k.
Decreasing the coordinates one at a time from p to p̃ can only decrease πk /πk−1 , so it suffices to
P
prove (24) when m
i=1 pi = k.
Next, consider the continuous multilinear function F (p1 , . . . , pm ) := (m−k)πk −(m−k +1)πk−1
P
on the compact polytope K = {p ∈ [0, 1]m : m
i=1 pi = k}. It suffices to show minK F ≥ 0. We use
Hoeffding’s extreme-point argument [12]. Fix indices i =
̸ j, keep the other coordinates fixed, and
set S := pi + pj and u := pi pj . Then
P

P

(1 − pi ) + pi t (1 − pj ) + pj t = (1 − S + u) + (S − 2u) t + u t2 ,


so along the segment {pi + pj = S} every πr , and hence F , is an affine function of u alone. As
(pi , pj ) ranges over [0, 1]2 ∩ {pi + pj = S}, u ranges over [max(0, S − 1), S 2 /4]. The left endpoint
corresponds to one of pi , pj lying in {0, 1}; the right endpoint corresponds to pi = pj . Among all
minimizers of F on K (a nonempty compact set), choose p∗ with the largest number of coordinates
in {0, 1}. Suppose p∗ had two coordinates p∗i ̸= p∗j in (0, 1). Then u = p∗i p∗j lies in the open interval
(max(0, S − 1), S 2 /4), because p∗i p∗j > 0, (1 − p∗i )(1 − p∗j ) > 0 and p∗i ̸= p∗j . An affine function of u
attaining its minimum at an interior point is constant. So moving u to max(0, S − 1) produces
another minimizer with strictly more coordinates in {0, 1}, a contradiction. Hence all coordinates
of p∗ in (0, 1) are equal, i.e.
p∗ = (1, . . . , 1, 0, . . . , 0, q, . . . , q ),
| {z } | {z } | {z }
a

b

r

with integers a, b, r ≥ 0, a + b + r = m, q ∈ (0, 1) if r ≥ 1, and a + rq = k.
8


If r = 0, then a = k, πk = 1, πk−1 = 0, and F (p∗ ) = m − k > 0. Otherwise r ≥ 1 and
q = (k − a)/r ∈ (0, 1), so a ≤ k − 1 and P (t) = ta ((1 − q) + qt)r is a shifted binomial distribution
with
πk
=
πk−1

r 
q
r−k+a+1
k−a
1
k−a
=
·
=1+
r  ·
1−q
k−a
r−k+a
m−b−k
k−a−1

≥ 1+

1
,
m−k

since a + r = m − b ≤ m. Hence minK F = F (p∗ ) ≥ 0, proving (24).
Remark 3.2 (Relation to prior work). Equality holds in (24) for the binomial law Bin(m, k/m).
So Lemma 3.1 says that, among Poisson-binomial laws with mean at least k, the binomial with
mean k minimizes the ratio πk /πk−1 . The method is Hoeffding’s [12]: linear functionals of the law
of X with fixed mean are extremized at probability vectors with at most one value outside {0, 1}.
The monotonicity step is Newton’s inequality. Closely related classical facts include the following:
• Darroch’s mode rule |mode − EX| < 1 [6], used in Theorem 1.3;
• Samuels’ comparison of Poisson-binomial and binomial tail and point probabilities [11];
• Pitman’s survey of coefficient bounds for real-rooted polynomials [10];
• ultra-log-concavity of Poisson-binomial laws, i.e. log-concavity of πk / m
k [9].


We did not find the exact ratio statement (24) in these sources. We nevertheless regard it as an
elementary consequence of the classical theory, claim no novelty for it, and include the complete
proof only to keep the argument self-contained. Our contribution is its use in the peak bracket of
Theorem 1.3.
Proof of Theorem 1.3. For n = 3, T = P3 has det(D(P3 ) − xI) = −x3 √
+ 6x + √
4, hence d0 =
4/2 = √2 and d1 = 6, so M (P3 ) = 1, while D(P3√
) has eigenvalues
1
+
3,
1
−
3, −2, giving
√
s2 = ( 3 − 1)/2, s3 = 1, and µDar (P3 ) = 2/(1 + 3) + 1/2 = 3 − 1/2 ≈ 1.23205, confirming
⌊µDar (P3 )⌋ = 1 = M (P3 ) ≤ 2 = ⌈µDar (P3 )⌉. Assume now n ≥ 4.
∗
Upper half (M (T ) ≤ ⌈µDar (T )⌉). Let kmin
be the leftmost mode of the strictly log-concave
n−1
∗
sequence {ck }k=0 . For every k with kmin ≤ k ≤ n − 3, we have ck+1 ≤ ck and strict log-concavity
ck−1 ck+1 < c2k (with c−1 = 0, so c−1 c1 = 0 < c20 when k = 0), as well as dk = 4(e1 ck − ck−1 ) > 0.
Multiplying by ck > 0 gives
ck (e1 ck+1 − ck ) = ck+1 (e1 ck − ck−1 ) − (c2k − ck−1 ck+1 ) < ck+1 (e1 ck − ck−1 ) ≤ ck (e1 ck − ck−1 ),
∗ , so every mode M (T ) satisfies
hence dk+1 < dk . Thus dk is strictly decreasing for k ≥ kmin
∗ . By Darroch’s theorem [6], k ∗
M (T ) ≤ kmin
min ≤ ⌈µDar (T )⌉, proving M (T ) ≤ ⌈µDar (T )⌉.
Lower half (M (T ) ≥ ⌊µDar (T )⌋). Let m = n − 1 ≥ 3 and consider any integer k with
1 ≤ k ≤ ⌊µDar (T )⌋. Note that k ≤ µDar (T ) < n − 1 = m because pj < 1 for all j, so 1 ≤ k ≤ n − 2.
By Lemma 3.1,

ck
ck−1

=

πk
n−k
1
≥
=⇒ ck − ck−1 ≥
ck−1 .
πk−1
n−1−k
n−1−k

By the Rayleigh quotient on the all-ones vector 1 and the minimality of the Wiener index
W (T ) ≥ W (Sn ) = (n − 1)2 among trees of order n,
µ1 (D(T ))
1⊤ D(T )1
W (T )
(n − 1)2
≥
=
≥
.
2
2n
n
n
Since (n − 1)2 − n(n − 1 − k) = n(k − 1) + 1 ≥ 1 > 0 for all k ≥ 1, we obtain
e1 =

e1 (ck − ck−1 ) ≥

(n − 1)2
ck−1 > ck−1 ≥ ck−1 − ck−2 ,
n(n − 1 − k)

and therefore dk = 4(e1 ck − ck−1 ) > 4(e1 ck−1 − ck−2 ) = dk−1 . Hence dk is strictly increasing on
∗
0 ≤ k ≤ ⌊µDar (T )⌋. Combining with log-concavity (or the descent above kmin
and unimodality of
{dk } [1]), every mode M (T ) satisfies ⌊µDar (T )⌋ ≤ M (T ) ≤ ⌈µDar (T )⌉.
9


4

Resolvent Sandwich, Complete Upper Resolution, and Lower
Bounds

We now couple Theorems 1.2 and 1.3 through the celebrated Graham-Lovasz inverse formula [7]:
for every tree T of order n ≥ 3 with τv := 2 − degT (v),
−2D(T )−1 = L(T ) −

1
τ τ ⊤.
n−1

(25)

Proof of Theorem 1.4. The eigenvalues of −2D(T )−1 are −1/e1 < 0 < r1 ≤ · · · ≤ rn−1 , where
ri := 1/sn+1−i > 0, while the eigenvalues of L(T ) are 0 = λ0 < λ1 ≤ · · · ≤ λn−1 . Because (25) is
a negative rank-1 perturbation of L(T ), Cauchy’s interlacing theorem yields
−

1
< λ0 = 0 < r1 ≤ λ1 ≤ r2 ≤ λ2 ≤ · · · ≤ rn−1 ≤ λn−1 .
e1

(26)

Since t 7→ t/(1 + t) is strictly increasing on (0, ∞) and 1/(1 + sn+1−i ) = ri /(1 + ri ), summing over
i = 1, . . . , n − 1 gives
Φ(T ) −

n−1
n−1
X ri
X λi (T )
λn−1 (T )
r1
≤ µDar (T ) =
≤
+
= Φ(T ).
1 + λn−1 (T ) 1 + r1
1 + ri
1 + λi (T )
i=1
i=1

Both inequalities in (7) are strict. The term r1 /(1 + r1 ) > 0 gives the strict lower inequality. For
the upper one, suppose µDar (T ) = Φ(T ). Since every summand inequality is termwise, ri = λi for
all 1 ≤ i ≤ n − 1, so the spectrum of B0 := −2D(T )−1 is that of L = L(T ) with the eigenvalue 0
replaced by −1/e1 . Let 0 = ν1 < ν2 < · · · < νp be the distinct eigenvalues of L whose eigenspaces
P
are not orthogonal to τ . Here ν1 = 0 occurs because 1⊤ τ = v (2−degT v) = 2 ̸= 0. By the secular
1
equation for the rank-one perturbation B0 = L − n−1
τ τ ⊤ , the spectrum of B0 arises from that of
L in two steps: remove one copy of each νj , then add p values ρ1 < ν1 < ρ2 < ν2 < · · · < ρp < νp .
Comparing multisets after cancelling ν1 = 0 gives {ρ1 , . . . , ρp } = {−1/e1 } ∪ {ν2 , . . . , νp }. This is
impossible if p ≥ 2, because every ρj < νp . Hence p = 1, so τ ∈ ker L = span(1) is constant. That
is impossible for n ≥ 3: leaves have τv = 1, and any vertex of degree ≥ 2 has τv ≤ 0.
To prove the Sherman-Morrison identity (8), let A := I + L(T ) ≻ 0 and B := I − 2D(T )−1 =
1
τ τ ⊤ . Because µ1 (T ) ≥ 2(n − 1)2 /n > 2 for all n ≥ 3, we have e1 > 1, so every eigenvalue
A − n−1
of B is strictly positive (1 − 1/e1 > 0 and 1 + ri > 1). Hence B ≻ 0, (n − 1) − τ ⊤ A−1 τ > 0, and
the Sherman-Morrison formula gives
tr(B −1 ) = tr(A−1 ) +

∥A−1 τ ∥22
.
(n − 1) − τ ⊤ A−1 τ

On the other hand, computing tr(B −1 ) from the eigenvalues of B gives
tr(B −1 ) =

n−1
X 1
1
1
2
+
=1+
+ (n − 1) − µDar (T ) = n − µDar (T ) +
.
1 − 1/e1 i=1 1 + ri
e1 − 1
µ1 (T ) − 2

Subtracting tr(A−1 ) = n − Φ(T ) yields (8). Finally, combining Theorems 1.2 and 1.3 with (7)
gives
M (T ) ≤ ⌈µDar (T )⌉ ≤ ⌈Φ(T )⌉ ≤ ⌈Φ(Pn )⌉ ≤


1
2
1− √ n−
5
5


n
n− √ ,
5


≤


completing the proof of Theorem 1.4.
Remark 4.1 (Exact Rational Identity for ℓ′T (1)/ℓT (1)). Differentiating ℓT (x) = 4(e1 − x)PT (x)
at x = 1 gives ℓ′T (1)/ℓT (1) = µDar (T ) − 1/(e1 − 1), so (8) takes the purely rational form
k dk (T ) − 4n
∥(I + L(T ))−1 τ ∥22
= Φ(T ) −
,
(n − 1) − τ ⊤ (I + L(T ))−1 τ
k=0 dk (T ) − 4

Pn−2

k=0
P
n−2

10


which holds identically in Q and is verified exactly across all 2,286 trees of orders n = 3 to 13
in Certificate C05. Equivalently, µDar (T ) = ℓ′T (1)/ℓT (1) + 2/(µ1 (T ) − 2), which is how µDar is
enclosed in exact arithmetic (Section 6).
Proof of Theorem 1.5. For every tree T of order n ≥ 3, L(T ) ⪯ L(Kn ) = nI − J, so λn−1 (T ) ≤ n
(with equality iff T = Sn ). Combining (4) and (7) gives
λn−1 (T )
n
µDar (T ) > Φ(T ) −
≥ Φ(Sn ) −
=
1 + λn−1 (T )
n+1


n
1
−
2 n+1


−

n
n
= − 1.
n+1
2

Whether n = 2m is even (µDar (T ) > m − 1) or n = 2m + 1 is odd (µDar (T ) > m − 1/2 > m − 1), we
obtain ⌊µDar (T )⌋ ≥ ⌊n/2⌋ − 1. Theorem 1.3 immediately yields M (T ) ≥ ⌊n/2⌋ − 1, proving (10).
Part (a) follows identically: if Φ(T ) ≥ n/2 + 1, then µDar (T ) > Φ(T ) − 1 ≥ n/2, so M (T ) ≥
⌊µDar (T )⌋ ≥ ⌊n/2⌋.
For Part (b), on stars Sn we have ℓSn (x) = (x + 1)n−2 ((n − 1) + 4(n − 2)x − 4x2 ), whose peak
is ⌊n/2⌋ for all n ≥ 3 [4]; on balanced double stars S(a, a) (n = 2a + 2), equitable
symmetry splits

1
3a
D(S(a, a)) into2a − 2 eigenvalues
−2, a symmetric 2 × 2 quotient 3 5a−2 , and an antisymmetric

−1 −a
2 × 2 quotient −1 −a−2 , giving the exact polynomial
ℓS(a,a) (x) = −(x + 1)2a−2 2x2 − (5a − 1)x − (2a + 1) 2x2 + (a + 3)x + 1 ,


certified to peak at a + 1 = n/2 for all a = 1, . . . , 50 in Certificate C07.
For Part (c), let T = T (k, a, r) with k, a ≥ 1, r ≥ 0 and n = 1 + k(a + 1) + r. The orbits of
Aut(T ) are V0 = {hub}, V1 (the k centers), V2 (the ka branch leaves), and, if r ≥ 1, V3 (the r
hub leaves). Let W ⊂ Rn be the space of vectors constant on each orbit. Every automorphism
preserves distances and degrees, so D = D(T ) and L = L(T ) map W into itself. Being symmetric,
they also map W ⊥ into itself.
Spectrum on W ⊥ .
• Twin leaves. If x, y are leaves of the same center, or two hub leaves, then d(x, z) = d(y, z) for
z∈
/ {x, y} and d(x, y) = 2. Hence D(ex − ey ) = −2(ex − ey ) and L(ex − ey ) = ex − ey . This
gives k(a − 1) + max(0, r − 1) independent eigenvectors with D-eigenvalue −2 (so s = 1)
and L-eigenvalue 1.
• Branch differences. Let β ∈ Rk with b βb = 0, and let (α, γ) ∈ R2 . Let v take the value αβb
at center b and γβb at every leaf of center b, and 0 elsewhere. Using d(centerb , centerb′ ) = 2,
P
d(centerb , leaf of b′ ) = 3 and d(leaf of b, leaf of b′ ) = 4 for b =
̸ b′ , together with b βb = 0,
one checks that Dv and Lv have the same shape. Their coefficients are BD (α, γ)⊤ and
BL (α, γ)⊤ , where
P

!

BD =

−2
−2a
,
−2 −2a − 2

!

BL =

a + 1 −a
.
−1
1

This gives 2(k − 1) dimensions. The scaled negatives s = −θ/2 of the eigenvalues of BD
1
+ +s−
solve s2 − (a + 2)s + 1 = 0, so s+ s− = 1 and 1+s
+ 1 = 2+s
2+s+ +s− = 1. The eigenvalues
+P 1+s−
of BL have sum a + 2 and product 1, so likewise λ/(1 + λ) = (a + 4)/(a + 4) = 1.
Since k(a − 1) + max(0, r − 1) + 2(k − 1) + dim W = n, these eigenvalues, together with the spectra
of D|W and L|W , exhaust the spectra of D and L with multiplicity. In the basis of orbit indicators,
D|W is the quotient matrix Q = Q(k, a, r), where
0
k
2ka


a(3k − 2)
Q(k, a, 0) = 1 2(k − 1)
,
2 3k − 2 2(a − 1) + 4(k − 1)a




11


and, for r ≥ 1,
0
k
2ka
r
1 2(k − 1)
a(3k − 2)
2r 


Q(k, a, r) = 
.
2 3k − 2 2(a − 1) + 4(k − 1)a
3r 
1
2k
3ka
2(r − 1)




The factorization of det(2xI − D) is checked coefficientwise against the full distance matrix in
Certificate C08.


k −k 0
The functional Φ (r = 0). On W, L acts by −1 a+1 −a , whose characteristic polynomial is
λ(λ2 − (k + a + 2)λ + n). For the roots λ

±

0 −1 1
2
of λ − σλ + ρ we have

λ+
λ−
σ+2ρ
1+λ+ + 1+λ− = 1+σ+ρ . The

part on W ⊥ contributes k(a − 1)/2 + (k − 1) = (n − 3)/2. Therefore
Φ(T (k, a, 0)) =

n − 3 2n + k + a + 2
n 1
k+a+4
+
= + −
,
2
n+k+a+3
2 2 n+k+a+3

which is (11). As a check, T (1, 1, 0) = P3 gives Φ = 2 − 6/8 = 5/4, in agreement with the Laplacian
spectrum {0, 1, 3} of P3 . Since n = 1 + k(a + 1), (k + a + 4)/(n + k + a + 3) → 1/(a + 2) as k → ∞
with a fixed, and it tends to 0 as min(k, a) → ∞. This proves the stated limits for Φ.
The Darroch mean. The Perron eigenvector of D is positive and unique up to scaling,
hence Aut(T )-invariant. So µ1 (T ) = 2e1 is the largest eigenvalue θ1 of Q. By the inertia of
tree distance matrices (one positive eigenvalue [8]), the other eigenvalues θj = −2σj of Q are
negative. Let g(y) := det(yI − Q). Since e1 ≥ W (T )/n ≥ (n − 1)2 /n > 1 (Rayleigh quotient and
W (T ) ≥ W (Sn )), y = 2 is not an eigenvalue of Q. Logarithmic differentiation gives
X 2
1
2g ′ (2)
2
1
=
=
−
= R(k, a, r) +
,
1 + σj
2 − θj
g(2)
2 − θ1
e1 − 1
j≥2
j≥2
X

R :=

2g ′ (2)
.
g(2)

Explicitly, for r = 0,
g(y) = y 3 − (4ak + 2k − 2a − 4)y 2 − (ak 2 + 4ak + 5k − 4)y − 2k(a + 1),
R(k, a, 0) =

ak 2 + 20ak − 8a + 13k − 32
,
ak 2 + 13ak − 4a + 10k − 16

and for r ≥ 1,
R(k, a, r) =

N (k, a, r)
,
∆(k, a, r)

N = 3ak 2 + 3akr + 53ak + 9ar − 20a + 36k + 36r − 80,
∆ = 2ak 2 + 2akr + 26ak + 5ar − 8a + 20k + 20r − 32.

Both denominators are positive for k, a ≥ 1, r ≥ 0. Adding the W ⊥ contributions, k(a − 1)/2 +
max(0, r − 1)/2 + (k − 1), gives the exact identities
n−1
7ak − 4a + 3k − 16
1
= 2
+
,
2
ak + 13ak − 4a + 10k − 16 e1 − 1
n−1
28ak + 3ar − 16a + 12k + 12r − 64
1
µDar (T (k, a, r)) −
=
+
2
2 ∆(k, a, r)
e1 − 1

µDar (T (k, a, 0)) −

(27)
(r ≥ 1).

(28)

By the Remark below, µDar (T )−1/(e1 −1) = ℓ′T (1)/ℓT (1) is rational. So (27) and (28) are equivalent
to the rational identities ℓ′T (1)/ℓT (1) = (n−3)/2+R(k, a, 0) and ℓ′T (1)/ℓT (1) = (n−4)/2+R(k, a, r).
Certificate C08 verifies these exactly against the full distance matrix on 16 parameter triples.
Finally, 0 < 1/(e1 − 1) ≤ n/((n − 1)2 − n). With a and r fixed, n = Θ(k), and the rational
terms in (27) and (28) are O(1/k). This proves (12). Certificate C08 also tabulates exact rational
enclosures of µDar − (n − 1)/2 for k up to 105 .
12


(a) Lower Frontier of μDar(T) − n/2 Across Extremal Families

(b) Exact Cancellation on Star-of-Stars T(k, 200, 0)
1.0

−0.2

0.8
0.6

Spectral offset

μDar(T) − n/2

−0.4
−0.6
−0.8
−1.0

Stars Sn ( → − 1/5)
Balanced double stars S(a, a)
Spiders T(k, 1, 0) ( → − 1/2)
Star-of-Stars T(k, 200, 0) ( → − 1/2)
Asymptotic barrier −1/2
Theorem 4 universal floor −1

101

102

103

0.4

Matrix-forest excess Φ(T) − n/2 → 1/2 − 1/202
Resolvent shift Φ(T) − μDar(T) → 1 − 1/202
Net Darroch offset μDar(T) − n/2 → − 1/2

0.2
0.0

−0.2
−0.4
104

Tree order n (log scale)

105

−0.6

106

101

102

103

Number of star branches k (log scale)

104

Figure 3: (a) Lower frontier of µDar (T ) − n/2 versus log10 (n) across stars Sn (→ −1/5), balanced
double stars S(a, a), spiders T (k, 1, 0), and Star-of-Stars T (k, 200, 0) (at k = 20,000, n = 4,020,001,
the value is within 4 × 10−4 of −1/2), compared against the asymptotic barrier −1/2 and
Theorem 1.5’s unconditional floor −1. (b) Exact cancellation decomposition on T (k, 200, 0):
Φ(T ) − n/2 → 1/2 − 1/202, resolvent shift Φ(T ) − µDar (T ) → 1 − 1/202, and net Darroch offset
µDar (T ) − n/2 → −1/2 as k → ∞ (Theorem 1.5(c) with a = 200).
As a by-product, g(0) = −2(n − 1) when r = 0, so det Q = 8e1 σ1 σ3 = 2(n − 1). In this notation,
the two negative quotient eigenvalues −2σ1 , −2σ3 satisfy σ3 = (n − 1)/(4e1 σ1 ). (Version 1 of this
manuscript misprinted the constant 4 as 2; the argument above does not use this relation.)
The n = 11 witness. S(5, 4) is the double star whose two adjacent centers carry 5 and 4
leaves. The GTS along the central edge moves the four leaves to the other center and produces
S11 ; Certificate C11 checks this exactly. Exact Gauss-Jordan inversion gives Φ(S11 ) = 65/12 and
Φ(S(5, 4)) = 185/34 = 5.44117 . . ., consistent with Theorem 1.2. For µDar we use the identity
µDar (T ) = ℓ′T (1)/ℓT (1) + 2/(µ1 (T ) − 2) with rational ℓ′T (1)/ℓT (1). The positive eigenvalue µ1 (T )
is the unique positive root of the integer polynomial det(xI − D(T )), which is negative on [0, µ1 )
and positive on (µ1 , ∞). Sign-certified bisection in exact rational arithmetic encloses µ1 in an
interval of width 10−12 , giving
µDar (S11 ) ∈ [5.28759009591, 5.28759009592],
µDar (S(5, 4)) ∈ [5.28658430358, 5.28658430359].
The enclosures are disjoint, so µDar (S11 ) > µDar (S(5, 4)) although Φ(S11 ) < Φ(S(5, 4)). (Version 1
printed Φ(S(5, 4)) ≈ 5.4394 and µDar (S11 ) ≈ 5.2866; both values were wrong, and the latter did
not establish the strict inequality.) The same certificate shows that S(5, 4) is the unique minimizer
of µDar among all 235 trees of order 11.

5

Exact Computational Atlas and Bounds Comparison

Table 1 summarizes the exact integer comparison between Aalipour et al. [1], the Collins-Shor
Conjecture [4], and Theorems 1.4 and 1.5, alongside the exhaustive census of all 2,286 nonisomorphic
trees of orders n = 3 to 13 (1 + 2 + 3 + 6 + 11 + 23 + 47 + 106 + 235 + 551 + 1301 = 2286;
Certificate C05 in exact Q/Z, independently cross-checked with NetworkX
in the test suite). Across
√
all 98 orders
n
∈
{3,
.
.
.
,
100},
our
sharpened
upper
bound
⌈(1
−
1/
5)n
−
2/5⌉ strictly improves
√
⌈n − n/ 5⌉ by 1 on 39 orders (39.8%, matching the asymptotic density 2/5), and for paths Pn
(n = 3 to 40) matches M (Pn ) with exact equality on over half of all orders and differs by at most
1 on the rest.
13


Table 1: Exhaustive tree census (n = 3 to 13, 2,286 trees) and exact integer bounds comparison (n =
3 to 100). Here Mmin , Mmax are the exact minimum and
all nonisomorphic
√ maximum peaks over √
trees of order n; UBAal = ⌈2n/3⌉, UBCS = ⌈n − n/ 5⌉, UBThm3 = ⌈(1 − 1/ 5)n − 2/5⌉, and
LBThm4 = ⌊n/2⌋ − 1.

6

n

#Trees

LBThm4

⌊n/2⌋

Mmin

Mmax

UBThm3

UBCS

UBAal

3
4
5
6
7
8
9
10
11
12
13

1
2
3
6
11
23
47
106
235
551
1,301

0
1
1
2
2
3
3
4
4
5
5

1
2
2
3
3
4
4
5
5
6
6

1
2
2
3
3
4
4
5
5
6
6

1
2
3
3
4
5
5
6
6
7
7

2
2
3
3
4
5
5
6
6
7
7

2
3
3
4
4
5
5
6
7
7
8

2
3
4
4
5
6
6
7
8
8
9

20
40
100

n/a
n/a
n/a

9
19
49

10
20
50

n/a
n/a
n/a

11 (P20 )
22 (P40 )
n/a

11
22
55

12
23
56

14
27
67

Discussion: The Exact Remaining Frontier of the Lower Half

Theorem 1.4 completely closes the upper half of Conjecture 1.1, and Theorem 1.5 reduces the
lower half from Aalipour et al.’s diameter-dependent bound ⌊(n − 2)/(1 + d)⌋ to a uniform 1-integer
gap ⌊n/2⌋ − 1 ≤ M (T ). Moreover, our Star-of-Stars analysis pinpoints the exact obstruction to
closing that final integer through pure matrix-forest bounds:
Conjecture 6.1 (Sharp Darroch Mean Floor). For every tree T of order n ≥ 3, µDar (T ) >
(n − 1)/2.
By Theorem 1.5(c), the constant (n − 1)/2 = n/2 − 1/2 is asymptotically sharp on T (k, a, r),
and Figure 3(b) reveals why Cauchy interlacing alone cannot reach it: on T (k, a, 0) with a fixed,
as k → ∞ the resolvent shift Φ(T ) − µDar (T ) tends to 1 − 1/(a + 2) while Φ(T ) − n/2 tends
to 1/2 − 1/(a + 2), so the net offset tends to −1/2 from above by (27); on Sn and S(a, a),
Φ(T ) − n/2 approaches 0, yet the smallest inverse eigenvalue r1 (T ) remains bounded away from 0,
keeping the shift below 1/2. Establishing Conjecture 6.1 would immediately close the Collins-Shor
lower bound for all odd n via Theorem 1.3 (since ⌊(n − 1)/2⌋ = ⌊n/2⌋ for odd n), leaving only
the regime µDar (T ) ∈ (m − 1/2, m) for even n = 2m. As evidence, Certificate C11√certifies
µDar (T ) − (n − 1)/2 > 0.23 for all 2,286 trees of orders 3 to 13 (the minimum margin, 3 − 3/2,
occurs at P3 ). The Star-of-Stars identities (27) and (28) show that the margin can tend to 0, so
the constant in Conjecture 6.1 cannot be improved.

7

Verification Architecture and Scope

Table 2 maps each result to the layer that supports it. The analytic proofs in Sections 2 to 4 are
the primary evidence. The formal and computational layers check specific components and are
described below exactly as far as they go.
Lean 4 scope. The Lean development (lean/CollinsShor.lean, 966 lines, imports only Lean’s
core Init) contains 26 audited public theorems, listed one by one in Appendix A. It formalizes:
• integer Fibonacci-Lucas identities (Cassini, Pell, d’Ocagne, the path trace sum 5S(n) =
nL2n + 2F2n );
14


• the gap positivity statements (20) and (21) for all ℓ ≥ 1;
• the rooted-tree recursion bound of Lemma 2.1, as a statement about the recursively defined
rational pairs over an inductive type of all finite rooted trees;
• several cleared-denominator scalar implications.
√
Pure Init has no real numbers. Statements involving 5 are therefore formalized in an equivalent
integer form. Specifically, theorem path_upper_sharpening_exact states: for all n ≥ 1 and k ∈ Z,
if m := 5n − 2 − 5k satisfies m ≤ 0 or m2 <√5n2 , then (5n − 2)F2n − nL2n <√5kF2n , i.e. Φ(Pn ) < k.
The
to k ≥ (1 − 1/ 5)n − 2/5. Indeed, k ≥ (1 − 1/ 5)n −√2/5 ⇐⇒ m ≤
√ hypothesis is equivalent
2 ≤ 5n2 ), and m2 = 5n2 is impossible for n ≥ 1 because
5 n ⇐⇒ (m ≤ 0 or m√
5 is irrational.
√
Applied to k = ⌈(1 − 1/ 5)n − 2/5⌉, this gives ⌈Φ(Pn )⌉ ≤ ⌈(1 − 1/ 5)n − 2/5⌉.
The following are not formalized:
• the Graham-Lovasz inverse formula (25);
• Cauchy interlacing and the Sherman-Morrison identity;
• the matrix-level Schur complement reduction linking I + xL(A) to the recursion (14);
• the path-transfer factorization (16);
• Lemma 3.1 and Darroch’s theorem;
• Csikvari’s poset theorem;
• the Star-of-Stars analysis.
The three theorems listed as items 21 to 23 in Appendix A (the GTS combination step and the
two peak-shift steps) are proved over Z for integer-valued inputs. They are formal checks of the
algebra used in the proofs of Theorems 1.2 and 1.3. They are not instantiated at the real (generally
irrational) quantities pA (1), e1 , ck ; that instantiation is the ordered-field argument given in the
text. Toolchain, build commands and source hashes are recorded in Appendix A.
Exact certificates. The script scripts/verify_zero_float.py uses only the Python standard
library. A self-audit of its own syntax tree reports zero float literals, zero float() calls, zero / and
** operators, and zero limit_denominator calls. The script regenerates the eleven certificates
C01 to C11 and a SHA-256 manifest, and every certificate carries assertion checks. Quantities that
are rational are compared exactly: Φ(T ), the dk (T ), ℓ′T (1)/ℓT (1), Sherman-Morrison terms, and
the quotient identities. The Darroch mean µDar (T ) is irrational in general and is never compared
as a number. Instead it is enclosed, as follows. The identity µDar (T ) = ℓ′T (1)/ℓT (1) + 2/(µ1 (T ) − 2)
(Remark 4.1) reduces µDar (T ) to one rational number plus a monotone function of µ1 (T ). Then
µ1 (T ) is enclosed by sign-certified bisection on the integer polynomial det(xI − D(T )), which
has exactly one positive root (Certificate C11). An independent pytest suite (27 tests, run with
-W error) re-derives the key values with NetworkX, NumPy/SciPy and 40- to 60-digit mpmath.
These checks support but do not replace the proofs.

References
[1] G. Aalipour, A. Abiad, Z. Berikkyzy, L. Hogben, F. H. J. Kenter, J. C.-H. Lin, and M. Tait,
Proof of a conjecture of Graham and Lovasz concerning unimodality of coefficients of the
distance characteristic polynomial of a tree, Electron. J. Linear Algebra 34 (2018), 373-380,
doi:10.13001/1081-3810.3493; arXiv:1507.02341 (version 3 quoted).

15


Table 2: Scope table mapping each result to its verification layer.
Result / Component

Layer

Exact scope

Fibonacci-Lucas recurrences,
2
Cassini, Pell L22n − 5F2n
= 4,
d’Ocagne, 5S(n) = nL2n +
2F2n

Lean (pure Init)

Universal in n, ℓ ∈ N (Appendix A, items
1 to 15).

Lemma 2.1

Lean + analytic + C03

Lean: bound for the recursion values on
all finite rooted trees. Analytic only: identification of the recursion with the matrix
Schur complement. C03: all 199 rooted
trees of orders 2 to 8, exact matrix computation.

Theorem 1.2

Analytic + Lean (scalar
part) + C01, C02, C05

Gap identities and positivity universal in
ℓ (Lean). Combination step over Z only
(Lean); real case analytic. Transfer factorization analytic, checked for ℓ ≤ 30. GTS
monotonicity checked on all GTS moves
for n = 5 to 9.

Analytic + Lean (integer form)

Integer reformulation and equivalence as
stated above.

Lemma 3.1, Theorem 1.3

Analytic
pytest

Scalar steps over Z in Lean; Hoeffding and
Darroch steps analytic only.

Graham-Lovasz inverse, interlacing, Sherman-Morrison
(Theorem 1.4)

Analytic + C05, C09

Not formalized.
Rational identities
checked exactly on all 2,286 trees of orders 3 to 13.

Theorem 1.5(b),(c)

Analytic + C05, C07,
C08, C11

Census of 2,286 trees, S(a, a) for a ≤ 50,
Star-of-Stars rational identities, certified
µDar enclosures at n = 11.

M (T ) ≥ ⌊n/2⌋ in general

Open (Conjecture 6.1)

Proved only down to ⌊n/2⌋ − 1.

√
Φ(Pn ) < (1 − 1/ 5)n − 2/5

+

C04

+

[2] M. Aouchiche and P. Hansen, Distance spectra of graphs: a survey, Linear Algebra Appl. 458
(2014), 301-386.
[3] P. Yu. Chebotarev and E. V. Shamis, The matrix-forest theorem and measuring relations in
small social groups, Autom. Remote Control 58 (1997), 1505-1514.
[4] K. L. Collins, On a conjecture of Graham and Lovasz about distance matrices, Discrete Appl.
Math. 25 (1989), 27-35.
[5] P. Csikvari, On a poset of trees, Combinatorica 30 (2010), 125-137.
[6] J. N. Darroch, On the distribution of the number of successes in independent trials, Ann.
Math. Statist. 35 (1964), 1317-1321.
[7] R. L. Graham and L. Lovasz, Distance matrix polynomials of trees, Adv. Math. 29 (1978),
60-88.
[8] R. L. Graham and H. O. Pollak, On the addressing problem for loop switching, Bell System
Tech. J. 50 (1971), 2495-2519.
[9] T. M. Liggett, Ultra logconcave sequences and negative dependence, J. Combin. Theory Ser.
A 79 (1997), 315-325.
[10] J. Pitman, Probabilistic bounds on the coefficients of polynomials with only real zeros, J.
Combin. Theory Ser. A 77 (1997), 279-303.
16


[11] S. M. Samuels, On the number of successes in independent trials, Ann. Math. Statist. 36
(1965), 1272-1278.
[12] W. Hoeffding, On the distribution of the number of successes in independent trials, Ann.
Math. Statist. 27 (1956), 713-721.

A

Lean 4 Theorem Inventory and Build Manifest

Toolchain and build. The file lean/lean-toolchain pins leanprover/lean4:v4.36.0; the
command lean with the version flag reports Lean version 4.36.0 (x86_64-unknown-linux-gnu,
commit 611c117bfaf7, Release). There are no external packages: lake-manifest.json lists
none, so Mathlib is not used. The build is driven by run_gates.sh in four steps: lake clean;
lake build with warnings promoted to errors (Lake option wfail); the kernel replay checker
leanchecker in fresh mode on module CollinsShor; and lake env lean AuditAxioms.lean.
All four steps succeed. The file AuditAxioms.lean runs #print axioms on each of the 26
theorems below. Every theorem reports exactly [propext, Quot.sound]: no sorryAx, no
Classical.choice, and no Lean.ofReduceBool. SHA-256 digests (first 16 hex digits) of the
sources:
• CollinsShor.lean: 36edcfb3d3bf75c3;
• AuditAxioms.lean: 3324fee9d3a0eb51;
• lean-toolchain: 582a63f8f9c51280;
• lakefile.toml: 8231300514dd00f3.
Full digests are in SHA256SUMS.
Inventory. Here Fn = fib n and Ln = luc n are defined by recursion on N, and identities with
subtraction are stated in Z.
1. luc_succ_eq_fib_add: Ln+1 = Fn + Fn+2 .
2. fib_step2: Fn+4 + Fn = 3Fn+2 .
3. luc_step2: Ln+4 + Ln = 3Ln+2 .
4. luc_add_eq_five_fib: Ln+2 + Ln = 5Fn+1 .
5. luc_step4_diff: Ln+4 = Ln + 5Fn+2 .
2
6. cassini_even: F2k+1
− F2k F2k+2 = 1.
2
7. pell_even: L22k − 5F2k
= 4.

8. docagne_step1: L2ℓ+1 F2ℓ − L2ℓ F2ℓ+1 = −2.
9. docagne_step2: L2ℓ+2 F2ℓ − L2ℓ F2ℓ+2 = −2.
10. fib_even_ge: F2ℓ ≥ ℓ.
11. gts_gap1_pos: ℓ ≥ 1 ⇒ L2ℓ+2 F2ℓ − 2ℓ > 0.
12. gts_gap2_nonneg: ℓ ≥ 1 ⇒ L2ℓ+1 F2ℓ − 4ℓ ≥ 0.
13. gts_gap2_pos: ℓ ≥ 2 ⇒ L2ℓ+1 F2ℓ − 4ℓ > 0.
14. pathTraceSum_rec: S(n + 2) + S(n) = 3S(n + 1) + F2n+2 , where S(n) =
(the S(n) of Lemma 2.2).

P

i<n F2i+1 F2(n−1−i)+1

15. path_trace_sum_identity: 5S(n) = nL2n + 2F2n .
16. validSchur_branch: for rationals r, r′ ≥ 0 (as integer pairs with positive denominators), g = 1+r
2+r
2

′

+r
satisfy g, g ′ ≥ 0 and 2g ′ ≥ g.
and g ′ = (1+r)
(2+r)2

17


17. validSchur_add: the property “p, p′ ≥ 0 and 2p′ ≥ p” is closed under addition.
18. rooted_tree_schur_deriv_ge_half: for every RootedTree, the pair (pA (1), p′A (1)) computed by
recursion (14) satisfies p, p′ ≥ 0 and 2p′ ≥ p.
19. gts_W_bracket_identity: 10U W + (10U ′ )W − U (10W ′ ) = 2(L2ℓ+2 F2ℓ − 2ℓ), with U, V, W and the
scaled derivatives given by the closed forms (17) and (18).
20. gts_V_bracket_identity: 5U V + (10U ′ )V − U (10V ′ ) = L2ℓ+1 F2ℓ − 4ℓ.
21. gts_all_ell_strict_monotonicity: for ℓ ≥ 1 and integers p, q > 0, dp ≥ p, dq ≥ q (playing the
role of 2p′ , 2q ′ ), the cleared-denominator form of (19) with the bounds substituted is > 0.
22. right_peak_shift_ineq: over Z, ck−1 ck+1 < c2k , ck+1 ≤ ck and ck−1 < e1 ck imply e1 ck+1 − ck <
e1 ck − ck−1 .
23. left_peak_shift_ineq: over Z, with e1 = enum /eden , (n − 1)2 eden ≤ nenum , (n − k)ck−1 ≤
(n − 1 − k)ck , 1 ≤ k ≤ n − 2 and n ≥ 3 imply dk−1 < dk (cleared denominators).
√
24. path_upper_sharpening_exact: the integer form of Φ(Pn ) < k for k ≥ (1 − 1/ 5)n − 2/5, stated
in Section 6.
25. star_floor_rational_identity: (n(n + 1) − 2) − 2n = (n − 2)(n + 1).
26. star_floor_integer_consequence: if µ = µnum /µden > n/2 − 1 and µ < k + 1, then ⌊n/2⌋ − 1 ≤ k.

18
