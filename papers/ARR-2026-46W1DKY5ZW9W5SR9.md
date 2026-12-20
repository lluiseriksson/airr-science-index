# Uniform Rank-Independent Upper Bounds and Even-Characteristic Extensions for Vinroot's Character Degree Sum Conjecture

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-46W1DKY5ZW9W5SR9/](https://airr.science/papers/ARR-2026-46W1DKY5ZW9W5SR9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-46W1DKY5ZW9W5SR9/ARR-2026-46W1DKY5ZW9W5SR9-v1.pdf](https://airr.science/papers/ARR-2026-46W1DKY5ZW9W5SR9/ARR-2026-46W1DKY5ZW9W5SR9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-46W1DKY5ZW9W5SR9` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Group Theory, Representation Theory
- **Keywords:** finite classical groups, character degree sums, Vinroot conjecture, even characteristic, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.85/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202646w1dky5zw9w5sr9.v1](https://n2t.net/ark:/77985/a1arr202646w1dky5zw9w5sr9.v1)

## How to Cite

> Lluis Eriksson (2026). Uniform Rank-Independent Upper Bounds and Even-Characteristic Extensions for Vinroot's Character Degree Sum Conjecture. AIRR.SCIENCE, ARR-2026-46W1DKY5ZW9W5SR9 (v1). https://airr.science/papers/ARR-2026-46W1DKY5ZW9W5SR9/

```bibtex
@article{arr_2026_46w1dky5zw9w5sr9,
  author  = {Lluis Eriksson},
  title   = {{Uniform Rank-Independent Upper Bounds and Even-Characteristic Extensions for Vinroot's Character Degree Sum Conjecture}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-46W1DKY5ZW9W5SR9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-46W1DKY5ZW9W5SR9/},
}
```

## Abstract

Let G be a connected reductive algebraic group over an algebraic closure of F_q with connected center, defined over F_q, of dimension d and rank r, and let S(G) denote the sum of the degrees of the complex irreducible characters of G(F_q). Building on Vinroot (2010, Conjecture 7.1) and Jiang and Vinroot (2011, Theorem 5.1), which resolved the odd-characteristic classical families with rank-dependent factors (1 + q^{-2})^n, we prove elementary rank-independent uniform upper bounds: S(SO(2n+1, F_q)) <= q^{n^2+n} C_SO(q) < q^{n^2+n-1}(q+1) for all n >= 1 and odd q >= 3; S(GO^{pm,o}(2n, F_q)) < q^{n^2}(q+1) for all n >= 2 and odd q >= 3 (and < q^{4l^2+1}(1 - q^{-2}) when n = 2l); and quadratic bounds O_n(q) < q^{n^2+n-2}(q+1)^2 and R^{pm}(n,q) < q^{n^2-1}(q+1)^2 for all n >= 2 and integers q >= 2. Second, via coefficientwise comparisons of characteristic-two and odd-characteristic involution generating functions (Vinroot arXiv:1708.07176 and arXiv:1811.05343; Fulman, Guralnick, and Stanton arXiv:1602.03611), we extend the conjectured upper bound and rank-independent bounds to even-characteristic Sp(2n, F_q), GSp(2n, F_q), and GO^{pm,o}(2n, F_q) for all n >= 1 and even prime powers q >= 2. We also classify upper-bound equality within these families (attained solely by U(1, F_{q^2})), deduce a bound for disconnected-center SO^{pm}(4l, F_q), and establish fixed-n second-order asymptotics as q -> infinity. Secondary corroboration comprises a zero-float exact verifier, a 50-dps mpmath cross-check (non-proof), SymPy/LaTeX parity checks, and 35 Pure-Init Lean 4.36.0 theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-46W1DKY5ZW9W5SR9 v1 [Mathematics] 19 Dec 2026

UNIFORM RANK-INDEPENDENT UPPER BOUNDS AND
EVEN-CHARACTERISTIC EXTENSIONS FOR VINROOT’S CHARACTER
DEGREE SUM CONJECTURE
LLUIS ERIKSSON
Abstract. Let G be a connected reductive algebraic
P group over Fq with connected center, defined
over Fq , of dimension d and rank r, and let S(G) = χ∈Irr(G) χ(1) denote the sum of the degrees of
the complex irreducible characters of a finite group G. In 2010, C. R. Vinroot proved S(G(Fq )) ≥
q (d−r)/2 (q − 1)r in general and conjectured the symmetric upper bound S(G(Fq )) ≤ q (d−r)/2 (q + 1)r
(Conjecture 7.1). In 2011, F. Jiang and C. R. Vinroot resolved this conjecture for connected
classical groups with connected center in odd characteristic using rank-dependent bounds of the
2
2
2
form On (q) ≤ q n +n (1 + q −2 )n and En (q) ≤ q n (1 + q −2 )n (or 2q n −1 (1 + q −2 )n ).
This paper makes two contributions building on that work. First, via an elementary uniform qbinomial inequality and Gaussian geometric tail bounds, we eliminate the rank dependence from the
multiplicative constants across all five classical families: for every n ≥ 1 and every odd prime power
2
2
q ≥ 3, we prove S(SO(2n + 1, Fq )) ≤ q n +n CSO (q) < q n +n−1 (q + 1) (with relative error O(q −2 )
2
uniformly in n); for every n ≥ 2 and odd q ≥ 3, we prove S(GO±,◦ (2n, Fq )) < q n (q + 1) (and
2
2
< q 4l +1 (1 − q −2 ) when n = 2l is even); and the weaker quadratic bounds On (q) < q n +n−2 (q + 1)2
2
and R± (n, q) < q n −1 (q + 1)2 hold for all n ≥ 2 and all integers q ≥ 2. Second, using coefficientwise
comparisons of characteristic-two and odd-characteristic involution generating functions due to
Vinroot and to Fulman, Guralnick, and Stanton, we extend the same conjectured upper bound and
rank-independent bounds to the even-characteristic classical groups Sp(2n, Fq ), GSp(2n, Fq ), and
GO±,◦ (2n, Fq ) for all n ≥ 1 and all even prime powers q ≥ 2. We also classify upper-bound equality
within these families (attained solely by U(1, Fq2 )), deduce a rank-one bound for the disconnectedcenter groups SO± (4l, Fq ), and establish corrected fixed-n second-order asymptotic expansions as
q → ∞ for On (q), En (q), S(O± (2n, Fq )), and the upper reduction bound R± (n, q).
All main results are proved analytically, taking as given the cited exact character degree
sum formulas, generating functions, total-orthogonality theorems, and Clifford-theoretic upper
reduction lemma for GO±,◦ (2n, Fq ). Secondary computational corroboration consists of a pureinteger/rational verifier, a 50-decimal-place mpmath numerical cross-check (explicitly non-proof),
a SymPy/LaTeX parity checker covering every shifted polynomial certificate in Lemma 3.3, and
a Pure-Init Lean 4.36.0 formalization of 35 arithmetic theorems (available at the public MIT
repository cited in Appendix A).

1. Introduction
For a finite group G, let
S(G) :=

X

χ(1)

χ∈Irr(G)

denote the sum of the degrees of all complex irreducible characters of G. Bounds for S(G(Fq )),
where G is a connected reductive algebraic group defined over a finite field Fq , arise in arithmetic
sieving [8] and in the theory of Frobenius-Schur indicators and models of classical groups [4, 5, 7,
11, 12].
Let G be a connected reductive group over Fq with connected center, defined over Fq , of dimension
d = dim(G) and (absolute algebraic) rank r. By [13, Proposition 7.1], the multiplicity-freeness of
Date: December 19, 2026.
1


2

LLUIS ERIKSSON

the Gelfand-Graev character yields the universal lower bound
q (d−r)/2 (q − 1)r ≤ S(G(Fq ))

(1)

for every prime power q (including powers of 2). For upper bounds, Kowalski [8, Proposition 5.5]
proved that if G is a split connected reductive group with connected center and Weyl group W ,
then

2r|W |  (d+r)/2
S(G(Fq )) ≤ 1 +
q
q−1
|
(or the analogous bound in terms of the leading q-power; in particular carrying the factor 1+ 2r|W
q−1 ).
Vinroot [13, Theorem 6.1] showed that for connected classical groups with connected center in odd
characteristic, S(G(Fq )) ≤ (q + 1)(d+r)/2 , removing the extra multiplicative factor depending on
|W |. In [13, Section 7, Conjecture 7.1], Vinroot proposed the symmetric conjecture

q (d−r)/2 (q − 1)r ≤ S(G(Fq )) ≤ q (d−r)/2 (q + 1)r

(2)

for every connected reductive group G over Fq with connected center defined over Fq .
Prior results (2010 to 2026). In [13, p. 656], Vinroot verified (2) for GL(n, Fq ), U(n, Fq2 ), and
GSp(2n, Fq ) (q odd), leaving SO(2n + 1, Fq ) and GO±,◦ (2n, Fq ) (q odd) unchecked for general n.
Shortly thereafter, F. Jiang and C. R. Vinroot [6, Theorem 5.1] resolved (2) for all connected classical groups with connected center in odd characteristic, including SO(2n + 1, Fq ) and GO±,◦ (2n, Fq ).
Their proof established the rank-dependent intermediate bounds
2

2

On (q) ≤ q n −n (q 2 + 1)n = q n +n (1 + q −2 )n
([6, Proposition 5.1]) and
( 2
q n (1 + q −2 )n ,
En (q) ≤
2
2q n −1 (1 + q −2 )n ,

n even,
n odd

([6, Lemma 5.2]), whose multiplicative factors (1 + q −2 )n grow exponentially with n for fixed q.
For exceptional groups of Lie type, Spiga and Zalesski [10, Proposition 4.1 and Table 1] established computer-assisted upper bounds S(G) < C for adjoint isogeny types:
2 E (q)
G
G2 (q)
F4 (q)
E6 (q)
E7 (q)
E8 (q)
6
3 6
8
28
27
42
38
42
C
q + 2q
q +q
q +q
q + q 39
q 70 + q 67
q 128 + q 125
q (d−r)/2 (q + 1)r q 6 (q + 1)2 q 24 (q + 1)4 q 36 (q + 1)6 q 36 (q + 1)6 q 63 (q + 1)7 q 120 (q + 1)8

In every column, C < q (d−r)/2 (q + 1)r for all prime powers q ≥ 2 (for example, 1 + 23 q −2 <
1 + 2q −1 + q −2 for G2 , and 1 + q −1 < (1 + q −1 )4 for F4 ). Note that this relies on computer-assisted
results in [10] and does not by itself cover arbitrary mixed reductive groups combining exceptional
factors with central tori.
For characteristic two, Fulman, Guralnick, and Stanton [3] derived product generating functions for proportions of involutions in classical groups (and proved the fixed-q, n → ∞ limits
Q
Q
2
2
limn→∞ On (q)/q n +n = i≥1 (1 + q −2i )2 and limn→∞ S(O± (2n, Fq ))/q n = i≥1 (1 + q −(2i−1) )2 for
odd q). Vinroot subsequently proved total orthogonality (all Frobenius-Schur indicators equal to
1) for Sp(2n, Fq ) in characteristic two [14, Theorem 4.2] and for O± (2n, Fq ) and SO± (4m, Fq ) in
characteristic two [15, Theorems 8.2 and 8.3].
Contributions of this paper. We prove two main theorems. First, we replace the rank-dependent
bounds of [6] with elementary rank-independent uniform bounds valid for all n ≥ 1 and all q ≥ 2
(with linear (1 + 1/q) bounds for all q ≥ 3 and a (1 − q −2 ) bound for GO±,◦ (4l, Fq ) when q is odd).
Second, by a simple coefficientwise comparison of the generating functions of [3, 14, 15], we deduce
that the conjectured upper bound (2) and our rank-independent uniform bounds hold equally in
even characteristic for Sp(2n, Fq ), GSp(2n, Fq ), and GO±,◦ (2n, Fq ).


UNIFORM BOUNDS AND EVEN CHARACTERISTIC FOR VINROOT’S CONJECTURE

3

Theorem 1.1 (Main Theorem: Uniform Bounds in All Characteristics). Let n ≥ 1 be an integer,
and let G = G(Fq ) be any of the following finite classical groups arising from a connected classical
algebraic group G with connected center over Fq , of dimension d and rank r:
(1) GL(n, Fq ) (d = n2 , r = n), for every prime power q ≥ 2;
(2) U(n, Fq2 ) (d = n2 , r = n), for every prime power q ≥ 2;
(3) GSp(2n, Fq ) (d = 2n2 + n + 1, r = n + 1), for every prime power q ≥ 2;
(4) SO(2n + 1, Fq ) (d = 2n2 + n, r = n) for odd q ≥ 3, and Sp(2n, Fq ) (d = 2n2 + n, r = n) for
even q ≥ 2;
(5) GO±,◦ (2n, Fq ) (d = 2n2 − n + 1, r = n + 1), for every prime power q ≥ 2 (using the
characteristic-two connected component in even characteristic; see Section 5).
Then Vinroot’s conjectured inequality (2) holds:
q (d−r)/2 (q − 1)r ≤ S(G) ≤ q (d−r)/2 (q + 1)r .
Within these families, equality holds in the upper bound if and only if G = U(1, Fq2 ) (where
S(U(1, Fq2 )) = q + 1). (By contrast, equality holds in the lower bound for, e.g., GL(1, Fq ) and
GO+,◦ (2, Fq ).)
Moreover, the following rank-independent uniform upper bounds hold (in both odd and even characteristic):
• For family (4):
2

2

S(G) ≤ q n +n CSO (q) < q n +n−1 (q + 1)
S(G) ≤ q

n2 +n

CSO (q) < q

n2 +n−2

(q + 1)2

(n ≥ 1, q ≥ 3),

(3)

(n ≥ 2, q ≥ 2),

(4)

with S(G) ≤ O1 (q) = q 2 + 1 < q(q + 1) for n = 1 and all q ≥ 2.
2
• For family (3): S(GSp(2n, Fq )) ≤ q n (q − 1)(q + 1)n for odd q ≥ 3, and S(GSp(2n, Fq )) ≤
2
2
(q − 1)On (q) < q n +n−1 (q − 1)(q + 1) for even q ≥ 4 (and (q − 1)On (2) < 2n +n−2 · 9 for
q = 2, n ≥ 2).
• For family (5):
2

S(GO±,◦ (2n, Fq )) < q n (q + 1)
S(GO±,◦ (2n, Fq )) < q

n2 −1

(q + 1)2

(n ≥ 2, q ≥ 3),

(5)

(n ≥ 2, q ≥ 2),

(6)

and for even n = 2l ≥ 2 and odd q ≥ 3,
2

S(GO±,◦ (4l, Fq )) ≤ (q − 1)E2l (q) < q 4l +1 (1 − q −2 ).
6

4

2

(7)

−q +1
−2 + O(q −4 ) already
Note that in (3), the rational factor CSO (q) = q2q(q+q
2 −2)(q 2 +1) = 1 + 2q
achieves a uniform relative error of order q −2 for all n, while (5) improves the upper-bound slack
from (1 + 1/q)n+1 to (1 + 1/q) for all n ≥ 2 and q ≥ 3.

2. Preliminaries and Exact Formulas
For integers 0 ≤ k ≤ n and a real number x > 1, the Gaussian binomial coefficient is
 
k
k
Y
Y
n
xn−k+j − 1
1 − x−(n−k+j)
k(n−k)
=
x
:=
,
k x
xj − 1
1 − x−j
j=1

j=1


4

LLUIS ERIKSSON

with the empty product equal to 1 when k = 0. For every integer n ≥ 0 and every real q > 1,
define the two Gaussian polynomial sums
 
n
X
2k(n−k) n
En (q) :=
q
,
k q2
k=0
 
n
X
2k(n−k+1) n
On (q) :=
q
.
k q2
k=0

Note that E0 (q) = 1, E1 (q) = 2, E2 (q) = q 4 + q 2 + 2, and O1 (q) = q 2 + 1.
The algebraic group dimensions d and absolute ranks r are standard (see, e.g., [1, 2]; summarized
in [13, Section 6]). We recall the exact character degree sum formulas and reduction bounds from
the literature:
(1) General linear group ([7, Corollary 3.3], [9, Chapter IV, §6, Example 5, p. 290]; and [4]
for odd q): for all n ≥ 1 and all prime powers q ≥ 2,
S(GL(n, Fq )) =

n
Y


q i − εi ,

εi :=

i=1

1 − (−1)i
∈ {0, 1}.
2

(8)

(2) Unitary group ([11, Theorem 5.2]; quoted in [13, p. 654]): for all n ≥ 1 and all prime
powers q ≥ 2,
n
Y

S(U(n, Fq2 )) =
q i + εi .
(9)
i=1

(3) Symplectic similitude group, odd q ([12, Corollary 6.1]; quoted in [13, p. 656]): for all
n ≥ 1 and all odd prime powers q ≥ 3,
!
n
n
Y
Y

1 n(n+1)/2
(q − 1)
(q i + 1) +
q i + (−1)i .
(10)
S(GSp(2n, Fq )) = q
2
i=1

i=1

(4) Odd special orthogonal group, odd q ([13, Corollary 4.1]): for all n ≥ 1 and all odd
prime powers q ≥ 3,
S(SO(2n + 1, Fq )) = On (q).
(11)
(5) Even full orthogonal groups, odd q ([13, Theorem 4.1(2)]): for all n ≥ 1 and all odd
prime powers q ≥ 3,
S(O± (2n, Fq )) = En (q) + q n−1 (q n ∓ 1)En−1 (q).

(12)

(Note that the arXiv preprint arXiv:0908.2398v1, Theorem 4.1(2), and the centralizer
index computation in its proof confirm the paired sign q n ∓ 1, with − for O+ and + for
O− .)
(6) Connected even orthogonal similitude group, odd q ([13, Section 6, eqs. (6.1)
and (6.2), and Lemma 6.1]): for q odd, GO◦ (2n, Fq ) = {g ∈ GO(2n, Fq ) | det(g) = µ(g)n },
where µ is the similitude multiplier. Its Fq -forms GO±,◦ (2n, Fq ) satisfy the Clifford-theoretic
upper reduction bounds (not exact formulas):
S(GO±,◦ (2n, Fq )) ≤ (q − 1)S(SO± (2n, Fq )) ≤ (q − 1)S(O± (2n, Fq )).
(13)

Define R± (n, q) := (q − 1) En (q) + q n−1 (q n ∓ 1)En−1 (q) , so that S(GO±,◦ (2n, Fq )) ≤
R± (n, q) ≤ R− (n, q) for odd q.
(7) Even special orthogonal group in dimension 4l, odd q ([13, Corollary 4.2], using
[5, Theorems 1 and 2]): for all l ≥ 1 and all odd prime powers q ≥ 3, every irreducible
character of SO± (4l, Fq ) is real-valued, and
S(SO± (4l, Fq )) = E2l (q).

(14)


UNIFORM BOUNDS AND EVEN CHARACTERISTIC FOR VINROOT’S CONJECTURE

5

The lower bound in Theorem 1.1 holds in every case by [13, Proposition 7.1].
3. Elementary q-Binomial and Gaussian Sum Bounds
All inequalities in this section hold for real q ≥ 2 (or q ≥ 3 where stated), viewed purely as
statements about the Gaussian polynomials En (q) and On (q). Group-theoretic interpretations
require prime powers of the appropriate characteristic.
Lemma 3.1 (Uniform q-binomial bound). For every real number x > 2 and all integers 0 ≤ k ≤ n,
 
n
x−1
≤ xk(n−k)
.
(15)
k x
x−2
 
2 −1
In particular, for every real q ≥ 2 and all 0 ≤ k ≤ n, nk q2 ≤ q 2k(n−k) qq2 −2
.
Q
P
Proof. By induction on k, kj=1 (1 − aj ) ≥ 1 − kj=1 aj for all real a1 , . . . , ak ∈ [0, 1]: the case k = 0
P
is 1 ≥ 1, and for the step from k to k + 1, since 1 − ak+1 ≥ 0 and ak+1 kj=1 aj ≥ 0,
k+1
Y

k
k+1
k
k+1


X
X
X
X
(1 − aj ) ≥ 1 −
aj (1 − ak+1 ) = 1 −
aj + ak+1
aj ≥ 1 −
aj .

j=1

Setting aj

j=1

j=1

j=1

j=1

= x−j ∈ (0, 1) yields
k
Y

(1 − x−j ) ≥ 1 −

j=1

k
X

x−j = 1 −

j=1

x − 2 + x−k
x−2
1 − x−k
=
>
> 0,
x−1
x−1
x−1

since x > 2. In the numerator, 0 < 1 − x−(n−k+j) < 1 for every j. Therefore
 
k
Y
1 − x−(n−k+j)
n
x−1
= xk(n−k)
≤ xk(n−k)
.
k x
1 − x−j
x−2

□

j=1

Define the rational bounding functions
2q 4
,
(q 2 − 2)(q 2 + 1)
(q − 1)(q + 1)(q 3 + q 2 − q + 1)
CGO (q) :=
.
q 3 (q 2 − 2)

q4 + 1
,
(q 2 − 2)(q 2 + 1)
q6 + q4 − q2 + 1
,
CSO (q) := 2 2
q (q − 2)(q 2 + 1)

∗
(q) :=
Codd

Ceven (q) :=

Lemma 3.2 (Gaussian sum bounds). For every integer m ≥ 0 and every real q ≥ 2:
2

E2m (q) ≤ q (2m) Ceven (q),

(16)

2q 8
2
∗
< q (2m+1) −1 Codd
(q).
2
2
4
(q − 2)(q + 1)(q + 1)
For every integer n ≥ 0 and every real q ≥ 2:
2

E2m+1 (q) ≤ q (2m+1) −1

2

On (q) ≤ q n +n CSO (q).
q 2 −1

(17)

(18)
Pn

Proof. Write K(q) := q2 −2 . By Lemma 3.1, En (q) ≤ K(q) k=0 q 4k(n−k) and On (q) ≤
P
K(q) nk=0 q 4k(n−k)+2k .
Proof of (16). Let n = 2m and set k = m + t (−m ≤ t ≤ m). Then 4k(n − k) = n2 − 4t2 , and
2
4t ≥ 4|t| for |t| ≥ 1. Hence
2m
X
k=0

q

4k(2m−k)

≤q

n2


1+2

∞
X
t=1


4
2q + 1
.
q −4t = q n 4
q −1


6

LLUIS ERIKSSON

Multiplying by K(q) and cancelling q 2 − 1 from q 4 − 1 = (q 2 − 1)(q 2 + 1) yields (16).
Proof of (17). Let n = 2m + 1. Pair k = m − t and k = m + 1 + t for t ∈ {0, . . . , m}. Both give
4k(n − k) = 4m(m + 1) − 4t(t + 1) = n2 − 1 − 4t(t + 1). Since 4t(t + 1) ≥ 8t for all t ≥ 0,
2m+1
X

q

4k(2m+1−k)

≤ 2q

n2 −1

∞
X
t=0

k=0

q8
2
.
q −8t = 2q n −1 8
q −1

Multiplying by K(q) and cancelling q 2 − 1 from q 8 − 1 = (q 2 − 1)(q 2 + 1)(q 4 + 1) gives the first
inequality in (17). The second follows from q 8 /(q 4 + 1) < q 4 .
Proof of (18).
• If n = 2m, set k = m + t (−m ≤ t ≤ m): then 4k(n − k) + 2k = n2 + n − (4t2 − 2t). For
j ≥ 1, 4j 2 − 2j ≥ 4j − 2 (t = j) and 4j 2 + 2j ≥ 4j + 2 (t = −j).
• If n = 2m + 1, set k = m + 1 + t (−m − 1 ≤ t ≤ m): then 4k(n − k) + 2k = n2 + n − (4t2 + 2t).
For j ≥ 1, 4j 2 − 2j ≥ 4j − 2 (t = −j) and 4j 2 + 2j ≥ 4j + 2 (t = j).
2

In both parities, the t = 0 term is q n +n , and the remaining terms are bounded above by the
2
2
disjoint majorants q n +n−(4j−2) (at most once per j ≥ 1) and q n +n−(4j+2) (at most once per
j ≥ 1). Therefore,
n
X

∞

X

2
q 4k(n−k)+2k ≤ q n +n 1 +
q −(4j−2) + q −(4j+2)
j=1

k=0
2


= q n +n 1 +

6
4
2
q −2 + q −6 
n2 +n q + q − q + 1
=
q
.
1 − q −4
q 2 (q 4 − 1)

Multiplying by K(q) and cancelling q 2 − 1 gives (18).

□

Lemma 3.3 (Rational constant inequalities). All shifted polynomial identities below are verified
symbolically and parsed verbatim from this file by src/check tex parity.py.
(1) For every real q ≥ 2:

1 2
CSO (q) < 1 +
,
q


1 2
CGO (q) < 1 +
,
q


1 2
Ceven (q) < 1 +
.
q

(19)

(2) For every real q ≥ 3:
1
Ceven (q) < 1 + ,
q

∗ (q) 
C
1
1 
1−
(1 + q −3 )Ceven (q) + odd
<1+ .
q
q
q

1
CSO (q) < 1 + ,
q

(20)

Proof. All denominators are strictly positive for q ≥ 2. Write u := q − 2 ≥ 0 in part (1) and
v := q − 3 ≥ 0 in part (2).
Part (1). Direct clearing of denominators yields
1 2
2q 5 − q 4 − 2q 3 − 2q 2 − 4q − 3
2u5 + 19u4 + 70u3 + 122u2 + 92u + 13
− CSO (q) =
=
> 0,
q
q 2 (q 2 − 2)(q 2 + 1)
q 2 (q 2 − 2)(q 2 + 1)


(q + 1) q(q 2 − 4) + 1
1 2
(q + 1)(q 3 − 4q + 1)
1+
− CGO (q) =
=
> 0,
q
q 3 (q 2 − 2)
q 3 (q 2 − 2)

1 2
2(q 5 − q 3 − 2q 2 − 2q − 1)
2(u5 + 10u4 + 39u3 + 72u2 + 58u + 11)
1+
− Ceven (q) =
=
> 0.
q
q 2 (q 2 − 2)(q 2 + 1)
q 2 (q 2 − 2)(q 2 + 1)


1+


UNIFORM BOUNDS AND EVEN CHARACTERISTIC FOR VINROOT’S CONJECTURE

7

Part (2). Let D(q) := (q 2 − 2)(q 2 + 1). Clearing denominators yields

1
q 4 − q 3 − q 2 − 3q − 2
v 4 + 11v 3 + 44v 2 + 72v + 34
1+
− Ceven (q) =
=
> 0,
q
qD(q)
qD(q)

q 5 − 2q 4 − q 3 − q 2 − 2q − 1
v 5 + 13v 4 + 65v 3 + 152v 2 + 15
1
− CSO (q) =
=
1+
q
q 2 D(q)
q 2 D(q)

C ∗ (q) 
1 
1 
1+
− 1−
(1 + q −3 )Ceven (q) + odd
q
q
q
q 6 − 2q 5 − 2q 4 − q 3 − q + 1
=
q 4 D(q)
v 6 + 16v 5 + 103v 4 + 335v 3 + 558v 2 + 404v + 52
□
> 0.
=
q 4 D(q)


4. Low-Rank Identification for GO±,◦ (2, Fq )
Lemma 4.1. For every odd prime power q ≥ 3,
2
GO+,◦ (2, Fq ) ∼
= (F×
q ) ,

GO−,◦ (2, Fq ) ∼
.
= F×
q2

Consequently, S(GO+,◦ (2, Fq )) = (q − 1)2 and S(GO−,◦ (2, Fq )) = q 2 − 1, satisfying (q − 1)2 ≤
S(GO±,◦ (2, Fq )) < (q + 1)2 .


a b
Proof. Let g =
∈ GL(2, Fq ) with q odd.
c d


0 1
For the split form J =
, the condition g T Jg = µJ reads 2ac = 0, 2bd = 0, and ad+bc = µ.
1 0
Since q is odd, ac = bd = 0. Either b = c = 0 (det g = ad = µ) or a = d = 0 (det g = −bc = −µ).
As µ ̸= 0 and q is odd, det g = µ selects precisely the diagonal matrices diag(a, d) (a, d ∈ F×
q ), so
× )2 .
GO+,◦ (2, Fq ) ∼
(F
= q
× 2
T
2
2
For the non-split form B = diag(1, −δ) with δ ∈ F×
q \ (Fq ) , g Bg = µB reads a − δc = µ,
b2 − δd2 = −δµ, and ab − δcd = 0. Since µ ̸= 0, (a, c) ̸= (0, 0), so (b, d) = λ(δc, a) for some λ ∈ Fq .
Substituting gives λ2 = 1, hence λ = ±1 and det g√= λµ. Again det g = µ forces λ = 1, so d = a
.
and b = δc with a2 − δc2 ̸= 0. The map g 7→ a + c δ identifies GO−,◦ (2, Fq ) ∼
= F×
q2
2
2
2
Both groups are finite abelian, so S(G) = |G|, and (q − 1) < q − 1 < (q + 1) .
□
5. Even-Characteristic Comparison Theorem
In characteristic two, SO(2n + 1, Fq ) ∼
= Sp(2n, Fq ) as finite groups, and every element of F×
q has a
◦
unique square root. For a connected even-dimensional orthogonal group of similitudes GO (2n, Fq )
in characteristic two, the connected component is the kernel of the Dickson invariant on the simp
p
−1
ilarity quotient, and on Fq -points the unique square root map g 7→ ( µ(g), µ(g) g) gives the
direct-product decompositions
GSp(2n, Fq ) ∼
= F×
q × Sp(2n, Fq ),

±
GO±,◦ (2n, Fq ) ∼
= F×
q × SO (2n, Fq ),

(21)

where SO± (2n, Fq ) denotes the index-two Dickson-invariant-zero subgroup of O± (2n, Fq ) (the Fq points of the connected component SO◦2n ).


8

LLUIS ERIKSSON

Proposition 5.1 (Characteristic-two comparison bounds). For every integer n ≥ 1 and every even
prime power q ≥ 2:
S(Sp(2n, Fq )) ≤ On (q),

(22)

S(GSp(2n, Fq )) ≤ (q − 1)On (q),

(23)

S(O± (2n, Fq )) ≤ En (q) + q n−1 (q n ∓ 1)En−1 (q),
±,◦

S(GO

±

−

(2n, Fq )) ≤ R (n, q) ≤ R (n, q).

(24)
(25)

Proof. All formal power series comparisons below are coefficientwise (writing f ⪯ g if [z n ]f (z) ≤
[z n ]g(z) for all n ≥ 0). Define
Y
Y
Y
z 
z 
z 2 −1
A(z) :=
1 + 2i−1 ,
.
B(z) :=
1 + 2i ,
D(z) :=
1 − 2i
q
q
q
i≥1

i≥1

i≥1

Each of A(z), B(z), D(z), and (1−z)−1 has nonnegative coefficients and constant term 1. Moreover,
since q −(2i−1) > q −2i > 0 for every i ≥ 1, we have 1 ⪯ B(z) ⪯ A(z) and hence 0 ⪯ B(z)(B(z)−1) ⪯
A(z)(A(z) − 1).
Proof of (22) and (23). By [14, Lemma 2.1], for odd q,
n
Y

B(z)2 D(z)
On (q) =
(q 2i − 1) [z n ]
.
1−z
i=1

Since both sides are polynomials in q (with rational coefficients in z n matching identically for
infinitely many odd prime powers q), this identity holds for all real q > 1. For even q, [14,
Lemma 2.2 and Theorem 4.2] establish total orthogonality of Sp(2n, Fq ) and give
S(Sp(2n, Fq )) =

n
Y
i=1


B(z)D(z)
.
(q 2i − 1) [z n ]
1−z

B(z)2 D(z)

⪯
, proving (22). Then (23) follows immediately from
Since 1 ⪯ B(z), we have B(z)D(z)
1−z
1−z
×
(21), since S(Fq ) = q − 1.
Proof of (24) and (25). For e ∈ {1, 2}, define


A(z)e
±
e
Fe (z) := D(z)
± B(z) .
1−z
1+z
1
Adding equations (3.2) and (3.3) of [15] (citing [3] and using 1−z
2 = 1−z ), the involution count
2
I(G) = |{g ∈ G | g = I}| satisfies

[z n ]Fe± (z) =

I(O± (2n, Fq )) n2 −n
I(O± (2n, Fq ))
q
=
Qn−1 2i
| SO± (2n, Fq )|
(q n ∓ 1) i=1
(q − 1)

for all n ≥ 1, with e = 2 for odd q and e = 1 for even q. (In particular, the normalizing factor
Qn−1 2i
(q n ∓ 1) i=1
(q − 1) is the same polynomial in q for both even and odd q.) For e = 2, the


Q
2i
right-hand side equals En (q) + q n−1 (q n ∓ 1)En−1 (q) / (q n ∓ 1) n−1
i=1 (q − 1) for all odd prime
powers q by (12), and hence as a rational function of q for all q > 1.
We compare F1± (z) and F2± (z) coefficientwise:


A(z)(A(z) − 1)
+
+
F2 (z) − F1 (z) = D(z)
+ B(z)(B(z) − 1) ⪰ 0,
1−z


A(z)(A(z) − 1) − B(z)(B(z) − 1) z B(z)(B(z) − 1)
−
−
F2 (z) − F1 (z) = D(z)
+
⪰ 0.
1−z
1−z


UNIFORM BOUNDS AND EVEN CHARACTERISTIC FOR VINROOT’S CONJECTURE

9

Thus [z n ]F1± (z) ≤ [z n ]F2± (z) for all n ≥ 1. For even q, [15, Theorem 8.2] establishes that O± (2n, Fq )
Qn−1 2i
is totally orthogonal, so S(O± (2n, Fq )) = I(O± (2n, Fq )). Multiplying by (q n ∓ 1) i=1
(q − 1) > 0
yields (24).
Finally, for any finite group H and any subgroup K ≤ H of index 2, Clifford theory gives
S(K) ≤ S(H) (each ψ ∈ Irr(K) either extends to two characters of degree ψ(1) in H, contributing
ψ(1) < 2ψ(1), or forms an H-orbit of size 2 inducing to a single character of degree 2ψ(1) in H,
contributing 2ψ(1) = 2ψ(1)). Applying this to SO± (2n, Fq ) ≤ O± (2n, Fq ) and combining with (21)
and (24) gives
S(GO±,◦ (2n, Fq )) = (q − 1)S(SO± (2n, Fq )) ≤ (q − 1)S(O± (2n, Fq )) ≤ R± (n, q) ≤ R− (n, q),
proving (25).

□
6. Proof of Theorem 1.1

The lower bound q (d−r)/2 (q − 1)r ≤ S(G) holds in all five families by [13, Proposition 7.1]. We
prove the upper bounds and uniform estimates case by case.
Case 1: GL(n, Fq ) (n ≥ 1, q ≥ 2). Here d = n2 , r = n, (d − r)/2 = n(n − 1)/2. From (8), since
q − 1 < q at i = 1 and q i − εi ≤ q i for all i,
n
n
Y
Y
i
S(GL(n, Fq )) =
(q − εi ) <
q i = q n(n+1)/2 < q n(n−1)/2 (q + 1)n .
i=1

i=1

Case 2: U(n, Fq2 ) (n ≥ 1, q ≥ 2). Here d = n2 , r = n, (d − r)/2 = n(n − 1)/2. For every
i ≥ 1 and q ≥ 2, q i + εi ≤ q i + 1 ≤ q i−1 (q + 1), with strict inequality whenever i ≥ 2 (as
q i−1 ≥ q ≥ 2 > 1). Multiplying in (9) gives S(U(n, Fq2 )) ≤ q n(n−1)/2 (q + 1)n , with equality for
n = 1 and strict inequality for all n ≥ 2.
Case 3: GSp(2n, Fq ) (n ≥ 1, q ≥ 2). Here d = 2n2 + n + 1, r = n + 1, (d − r)/2 = n2 .
Q
Q
• For odd q ≥ 3, ni=1 (q i + (−1)i ) ≤ ni=1 (q i + 1) ≤ q n(n−1)/2 (q + 1)n as in Case 2. By (10),
2

2

S(GSp(2n, Fq )) ≤ q n(n+1)/2 (q − 1)q n(n−1)/2 (q + 1)n = q n (q − 1)(q + 1)n < q n (q + 1)n+1 .
• For even q ≥ 2, Proposition 5.1(23) gives S(GSp(2n, Fq )) ≤ (q − 1)On (q). Applying the
bounds on On (q) proved in Case 4 immediately yields (q − 1)O1 (q) = (q − 1)(q 2 + 1) <
2
2
q(q 2 − 1) < q(q + 1)2 , (q − 1)On (q) < q n +n−1 (q − 1)(q + 1) ≤ q n (q + 1)n+1 for q ≥ 4 and
2
2
2
n ≥ 1, and (2 − 1)On (2) < 2n +n−2 · 9 ≤ 2n · 3n < 2n · 3n+1 for q = 2 and n ≥ 2.
Case 4: SO(2n+1, Fq ) (q odd) and Sp(2n, Fq ) (q even). Here d = 2n2 +n, r = n, (d−r)/2 = n2 .
By (11) (for odd q) and (22) (for even q), S(G) ≤ On (q) in both characteristics.
For n = 1 and all q ≥ 2: O1 (q) = q 2 + 1 < q 2 + q = q(q + 1).
For n ≥ 2 and all q ≥ 2, (18) and (19) give
2

2

2

On (q) ≤ q n +n CSO (q) < q n +n−2 (q + 1)2 ≤ q n (q + 1)n .
For n ≥ 2 and all q ≥ 3, (18) and (20) give the sharper linear bound
2

2

2

On (q) ≤ q n +n CSO (q) < q n +n−1 (q + 1) ≤ q n (q + 1)n .
This establishes (3), (4), and strict inequality in (2) for all n ≥ 1 and all prime powers q ≥ 2.


10

LLUIS ERIKSSON

Case 5: GO±,◦ (2n, Fq ) (n ≥ 1, q ≥ 2). Here d = 2n2 − n + 1, r = n + 1, (d − r)/2 = n2 − n. By
(13) (odd q) and (25) (even q), we have S(GO±,◦ (2n, Fq )) ≤ R− (n, q) in both characteristics.
Subcase n = 1. For odd q ≥ 3, Lemma 4.1 gives S(GO±,◦ (2, Fq )) < (q + 1)2 . For even q ≥ 2,
2
(25) gives R− (1, q) = (q − 1)(q + 3) = q 2 + 2q − 3 < (q + 1)2 (and in fact GO+,◦ (2, Fq ) ∼
= (F×
q ) ,
−,◦
2
2
2
GO (2, Fq ) ∼
= F×
q × Cq+1 , with sums (q − 1) and q − 1, both strictly less than (q + 1) ).
2
2
Subcase n ≥ 2, quadratic bound (6) (all q ≥ 2). Using q n−1 (q n + 1)q (n−1) = q n (1 + q −n ) ≤
2
n
q (1 + q −2 ) and applying Lemma 3.2 to both parities of n gives the common bound

C ∗ (q) 
2
2
= q n +1 CGO (q),
R− (n, q) ≤ (q − 1)q n (1 + q −2 ) Ceven (q) + odd
q
3

2

∗ (q)/q = (q+1)(q +q −q+1) and cancelling q 2 + 1. By (19),
using Ceven (q) + Codd
(q 2 −2)(q 2 +1)

1 2
2
2
2
R− (n, q) < q n +1 1 +
= q n −1 (q + 1)2 ≤ q n −n (q + 1)n+1 .
q

Subcase n ≥ 2, linear bound (5) (all q ≥ 3).
• For n = 2: direct expansion gives

R− (2, q) = (q − 1) (q 4 + q 2 + 2) + 2q(q 2 + 1) = q 5 + q 4 − q 3 + q 2 − 2,
and q 4 (q + 1) − R− (2, q) = q 3 − q 2 + 2 = q 2 (q − 1) + 2 > 0 for all q ≥ 1.
∗ (q)/q for all q ≥ 3, since (q 4 +1)−2q 3 = q 3 (q−2)+1 > 0.
• For n ≥ 3: note that Ceven (q) ≥ Codd
Keeping the sharper factor 1 + q −n ≤ 1 + q −3 in front of the En−1 (q) term gives

∗ (q) 
Codd
R− (n, q)
−1
−3
≤
(1
−
q
)
(1
+
q
)C
(q)
+
even
2
q
q n +1
∗ (q)/q ≤ q −3 C
in both parities of n (since q −3 Codd
even (q) when n is even). By the third
2
−1
inequality of (20), this is strictly less than 1 + q , so R− (n, q) < q n (q + 1) for all n ≥ 3
and q ≥ 3.
Subcase n = 2l ≥ 2, bound (7) (odd q ≥ 3). Combining (13), (14), (16), and the first inequality
of (20) gives

1
2
2
2
= q 4l +1 (1 − q −2 ).
S(GO±,◦ (4l, Fq )) ≤ (q − 1)E2l (q) ≤ (q − 1)q 4l Ceven (q) < (q − 1)q 4l 1 +
q

Combining Cases 1 to 5, the upper bound in (2) is strict except for U(1, Fq2 ). This proves
Theorem 1.1.
□
7. A Disconnected-Center Corollary and Fixed-n Asymptotics
Although SO± (4l, Fq ) (l ≥ 1, q odd) has disconnected center {±I} and lies outside Conjecture 7.1
of [13], it satisfies a much stronger rank-one upper bound.
Corollary 7.1 (Disconnected-center SO± (4l, Fq )). For every integer l ≥ 1 and every odd prime
power q ≥ 3 (with d = 8l2 − 2l, r = 2l, (d − r)/2 = 4l2 − 2l),
2

2

2

2

q 4l −2l (q − 1)2l < q 4l ≤ S(SO± (4l, Fq )) = E2l (q) < q 4l −1 (q + 1) < q 4l −2l (q + 1)2l .
2

2

Proof. The lower bound follows from the central term k = l of E2l (q): E2l (q) ≥ q 4l > q 4l −2l (q −
2
1)2l . For the upper bound, (14), (16), and the first inequality of (20) yield E2l (q) ≤ q 4l Ceven (q) <
2
q 4l −1 (q + 1). Since 2l − 1 ≥ 1, q 2l−1 < (q + 1)2l−1 , completing the chain.
□
Finally, we record the exact fixed-n asymptotic expansions as q → ∞ (complementing the fixedq, n → ∞ limits in [3]). Note that part (3) below describes the full orthogonal groups O± (2n, Fq )
and the upper reduction bound R± (n, q), not the connected similitude group GO±,◦ (2n, Fq ) itself.


UNIFORM BOUNDS AND EVEN CHARACTERISTIC FOR VINROOT’S CONJECTURE

11

Proposition 7.2 (Fixed-n asymptotics as q → ∞). Set t := q −1 . For each fixed integer n as
q → ∞:
2

(1) O1 (q)/q 2 = 1 + t2 ; for all n ≥ 2, On (q)/q n +n = 1 + 2t2 + On (t4 ); and for all n ≥ 4,
2
On (q)/q n +n = 1 + 2t2 + 3t4 + On (t6 ).
(2) For all m ≥ 1,
E2m (q)
= 1 + t2 + Om (t4 ),
q 4m2

E2m+1 (q)
= 2t + 2t3 + Om (t5 ).
q (2m+1)2

(3) For all n ≥ 2 (along odd prime powers q),
S(O± (2n, Fq ))
R± (n, q)
2
3
=
1
+
2t
+
t
+
O
(t
),
= 1 + t − t2 + On (t3 ).
n
q n2
q n2 +1
Q
−(n−k+j)
Proof. For any integers 0 < k < n, expanding kj=1 1−x1−x−j
at x = q 2 = t−2 gives
 
−k(n−k) n
= 1 + cn,k,1 x−1 + cn,k,2 x−2 + On,k (x−3 ),
x
k x
where cn,k,1 = 1 for all 1 ≤ k ≤ n − 1, and


0, (n, k) = (2, 1),
cn,k,2 = 1, min(k, n − k) = 1 and n ≥ 3,


2, min(k, n − k) ≥ 2.

(For (n, k) = (2, 1), x−1 21 x = 1 + x−1 has zero x−2 coefficient; for min(k, n − k) = 1 and n ≥ 3,
 
x−(n−1) n1 x = 1 + x−1 + x−2 + · · · + x−(n−1) ; and for min(k, n − k) ≥ 2, the number of partitions
of 2 fitting in a k × (n − k) box is p(2) = 2.)
(1) For n = 1, O1 (q)/q 2 = 1 + t2 . For n ≥ 2, write the exponent of q 2k(n−k+1) · q 2k(n−k) as
2
n + n − ds as in the proof of Lemma 3.2 (using ds = 4s2 − 2s if n = 2m, and ds = 4s2 + 2s if
n = 2m + 1). The unique minimum is d0 = 0 at k0 = ⌈n/2⌉ ∈ [1, n − 1]. The unique second-smallest
deficit is 2, occurring at s = 1 (k1 = m + 1) if n = 2m, and at s = −1 (k1 = m) if n = 2m + 1. All
2
remaining deficits satisfy ds ≥ 6. Hence [t2 ](On /q n +n ) = cn,k0 ,1 + 1 = 2 for all n ≥ 2. When n ≥ 4,
2
we have min(k0 , n − k0 ) ≥ 2 and 1 ≤ k1 ≤ n − 1, so [t4 ](On /q n +n ) = cn,k0 ,2 + cn,k1 ,1 = 2 + 1 = 3.
2
(2) For E2m (q)/q 4m (m ≥ 1), the unique leading term is k = m ∈ [1, 2m − 1], contributing
2
1 + t2 + Om (t4 ), while all other terms are Om (t4 ). For E2m+1 (q)/q (2m+1) (m ≥ 1), the two central
terms k = m and k = m + 1 lie in [1, 2m] and contribute 2t(1 + t2 + Om (t4 )) = 2t + 2t3 + Om (t5 ),
while all other terms have exponent at most (2m + 1)2 − 9, contributing Om (t9 ).
(3) For n = 2, direct evaluation gives
S(O± (4, Fq ))
(q 4 + q 2 + 2) + 2q(q 2 ∓ 1)
=
= 1 + 2t + t2 ∓ 2t3 + 2t4 ,
q4
q4
and multiplying by (1 − t) yields R± (2, q)/q 5 = 1 + t − t2 + O(t3 ). For n ≥ 3, since q n−1 (q n ∓ 1) =
q 2n−1 (1 ∓ tn ) = q 2n−1 (1 + O(t3 )), substituting part (2) into (12) gives:
• If n = 2m ≥ 4 (so n − 1 = 2(m − 1) + 1 with m − 1 ≥ 1): (1 + t2 + On (t4 )) + (1 + O(t4 ))(2t +
2t3 + On (t5 )) = 1 + 2t + t2 + On (t3 ).
• If n = 2m + 1 ≥ 3 (so n − 1 = 2m with m ≥ 1): (2t + 2t3 + On (t5 )) + (1 + O(t3 ))(1 + t2 +
On (t4 )) = 1 + 2t + t2 + On (t3 ).
In all cases n ≥ 2, multiplying by (q − 1)/q = 1 − t yields (1 − t)(1 + 2t + t2 + On (t3 )) =
1 + t − t2 + On (t3 ).
□


12

LLUIS ERIKSSON

Appendix A. Computational Verification and Lean 4.36.0 Formalization
The accompanying public MIT-licensed reproduction repository is hosted at https://github.
com/lluiseriksson/vinroot-classical-degree-sums.
It contains all Python verification
scripts, JSON summaries, the test suite, the LaTeX/Lean parity checker, the Pure-Init Lean 4.36.0
formalization, the SHA256SUMS integrity manifest (LF line endings), and a GitHub Actions CI workflow that executes every check automatically.
A.1. Separation of Analytic Proofs, External Inputs, Exact Computation, Numerical
Checks, and Lean. Every theorem, lemma, proposition, and corollary in Sections 3 to 7 is proved
analytically above, taking as external inputs the exact character degree sum formulas (8) to (14),
the generating functions and total-orthogonality theorems of [3, 14, 15], and the Clifford-theoretic
upper reduction (13) from [13, Lemma 6.1 and eq. (6.2)]. Three secondary verification layers
corroborate the algebraic calculations:
(1) Exact zero-float Python verifier (src/verify zero float.py). Uses exclusively
Python integers and Fraction arithmetic (syntax-level AST check for float literals, truedivision nodes, and forbidden math/float names or imports returns (0, 0, 0)). Exact verification domains:
• Lemma 3.1: 0 ≤ k ≤ n ≤ 15, q ∈ Qall := {2, 3, 4, 5, 7, 8, 9, 11, 13, 16, 25, 27, 49, 101}
(1,904 instances).
• Closed formulas and bounds: 1 ≤ n ≤ 15 over Qall for GL (210), U (210), and algebraic On (q) (210, including linear bound for q ≥ 3); 1 ≤ n ≤ 15 over Qodd :=
{3, 5, 7, 9, 11, 13, 25, 27, 49, 101} for GSp (150), SO (150), R+ (n, q) (150), and R− (n, q)
(150, including linear bound for n ≥ 2); and 1 ≤ l ≤ 7 over Qodd for SO± (4l, Fq ) and
(q − 1)E2l (q) (70).
• Shifted polynomial certificates: exact equality and positivity of all u = q − 2 identities
for q ∈ [2, 199] and all v = q − 3 identities for q ∈ [3, 199].
• Small finite matrix group enumerations (q ∈ {3, 5, 7}, 15 groups): separate invariants
are verified for each family:
– For SO(3, Fq ) and O± (2, Fq ) (9 groups, all characters real with Frobenius-Schur
indicator +1 by [5]): brute-force matrix enumeration of |G| and the involution
count I(G) = |{g ∈ G | g 2 = I}| (matching O1 (q) and (12)).
– For GO+,◦ (2, Fq ) and GO−,◦ (2, Fq ) (6 groups, abelian with non-real characters
in general): brute-force matrix enumeration confirming exact abelian structure
and group order |G| = (q − 1)2 or q 2 − 1, hence S(G) = |G| (not I(G)).
(2) High-precision numerical cross-check (src/hp check.py). A 50-decimal-place mpmath
script cross-checks the rational bounding gaps for q ∈ {2, 3, 5, 7, 9, 11, 13, 25, 49, 101, 1009}
and finite sums for selected (n, q). This is a numerical cross-check only and does not prove
exactness.
(3) Symbolic
tests
and
LaTeX
parity
checker
(tests/test vinroot.py,
src/check tex parity.py). Verifies all SymPy rational and polynomial identities,
the fixed-n series expansions of Proposition 7.2 (including c2 (2, 1) = 0), exact cell-by-cell
parity of Table 1, verbatim parsing and SymPy verification of every shifted polynomial in
Lemma 3.3, and declaration-name parity of Table 2 against lean/AuditAxioms.lean.
A.2. Pure-Init Lean 4.36.0 Formalization. The file lean/VinrootClassical.lean compiles
in Lean 4.36.0 with warningAsError := true, zero Mathlib dependencies, zero sorry, and zero
native decide, and is replayed from scratch through Lean’s kernel via leanchecker in fresh mode
(note that fresh-mode replay validates the environment within Lean’s own kernel implementation).
Exact scope limitations. All Lean theorems are proved over Nat (not real q); theorems involving Gaussian binomial sums are quantified conditionally over any function b : N → N satisfying


UNIFORM BOUNDS AND EVEN CHARACTERISTIC FOR VINROOT’S CONJECTURE

13

Table 1. Exact sample values for S(SO(2n+1, Fq)) and the upper reduction bounds
SO =
R± (n, q) := (q − 1) En (q) + q n−1 (q n ∓ 1)En−1 (q) for GO±,◦ (2n, Fq ). Here Bquad
2

2

SO = q n (q + 1)n , and
q n +n−2 (q + 1)2 for n ≥ 2 (and q(q + 1) for n = 1), Bconj
2
GO = q n −n (q + 1)n+1 . Verified verbatim by src/check tex parity.py.
Bconj
n

q

S(SO)

SO
Bquad

SO
Bconj

R+ (n, q)

R− (n, q)

GO
Bconj

1
1
2
2
3
3
4
4

3
5
3
5
3
5
3
5

10
26
892
16876
664120
264484376
4406780944
103473643359376

12
30
1296
22500
944784
351562500
6198727824
137329101562500

12
30
1296
22500
1259712
421875000
11019960576
197753906250000

8
24
280
3568
72544
11339808
164001568
892684499008

12
32
304
3648
75856
11470208
165593920
893498251008

16
36
576
5400
186624
20250000
544195584
1898437500000

Q
Q
the defining identity b(k) kj=1 (xj − 1) = kj=1 (xn−k+j − 1); finite groups, character theory, the
generating-function comparisons of Section 5, Lemma 4.1, and Proposition 7.2 are not formalized
in Lean. Table 2 lists all 35 audited declaration names verbatim (column 2 summarizes each statement informally) together with the standard Lean axioms reported by lean/AuditAxioms.lean.
Notice that eight theorems use Classical.choice (a standard Lean foundational axiom, via
by cases/classical reasoning); the remaining 27 use only propext and Quot.sound.
References
[1] R. W. Carter, Finite Groups of Lie Type: Conjugacy Classes and Complex Characters, John Wiley & Sons, New
York, 1985.
[2] F. Digne and J. Michel, Representations of Finite Groups of Lie Type, London Math. Soc. Student Texts 21,
Cambridge Univ. Press, Cambridge, 1991.
[3] J. Fulman, R. Guralnick, and D. Stanton, Asymptotics of the number of involutions in finite classical groups,
arXiv:1602.03611 (2016).
[4] R. Gow, Properties of the characters of the finite general linear group related to the transpose-inverse involution,
Proc. London Math. Soc. (3) 47 (1983), no. 3, 493-506.
[5] R. Gow, Real representations of the finite orthogonal and symplectic groups of odd characteristic, J. Algebra 96
(1985), no. 1, 249-274.
[6] F. Jiang and C. R. Vinroot, A semi-recursion for the number of involutions in special orthogonal groups over
finite fields, Finite Fields Appl. 17 (2011), 532-551 (DOI: 10.1016/j.ffa.2011.03.002).
[7] A. A. Klyachko, Models for complex representations of the groups GL(n, q), Mat. Sb. (N.S.) 120(162) (1983),
no. 3, 371-386.
[8] E. Kowalski, The Large Sieve and Its Applications: Arithmetic Geometry, Random Walks and Discrete Groups,
Cambridge Tracts in Math. 175, Cambridge Univ. Press, Cambridge, 2008.
[9] I. G. Macdonald, Symmetric Functions and Hall Polynomials, 2nd ed., Oxford Univ. Press, New York, 1995.
[10] P. Spiga and A. Zalesski, A uniform upper bound for the character degree sums and Gelfand-Graev-like characters
for finite simple groups, arXiv:1302.1384 (2013).
[11] N. Thiem and C. R. Vinroot, On the characteristic map of finite unitary groups, Adv. Math. 210 (2007), no. 2,
707-732.
[12] C. R. Vinroot, Twisted Frobenius-Schur indicators of finite symplectic groups, J. Algebra 293 (2005), no. 1,
279-311.
[13] C. R. Vinroot, Character degree sums and real representations of finite classical groups of odd characteristic, J.
Algebra Appl. 9 (2010), no. 4, 633-658 (arXiv:0908.2398v1, DOI: 10.1142/S0219498810004166).
[14] C. R. Vinroot, Real representations of finite symplectic groups over fields of characteristic two, arXiv:1708.07176
(2017).
[15] C. R. Vinroot, Totally orthogonal finite simple groups, arXiv:1811.05343 (2018).


14

LLUIS ERIKSSON

Table 2. All 35 declaration names in VinrootClassical audited by
lean/AuditAxioms.lean (Pure-Init Lean 4.36.0, warnings-as-errors enabled,
replayed by leanchecker in fresh mode).
Declaration name (verbatim)
qbin upper bound cleared
qbin upper bound
denom lower bound
geom pow sum eq
tail step4 bound
tail step8 bound
so poly pos
even poly pos
go poly pos
c even lt target
c so lt target
c go lt target
c even lt one plus inv q
even v3 poly eq
c so lt one plus inv q
so sharp le conj
go sharp le conj
so n1 bound
go n1 plus bound
go n1 minus bound
gl bound all n q
u bound all n q
u eq iff n1
gsp bound all n q
even sum even bound
even sum odd bound
go n2 lin bound
go even 4l bound all ge1
so 4l bound all ge1
odd sum bound all ge2
so conj bound all ge1
so lin bound all ge1
go rhs bound all ge2
go conj bound all ge2
go lin bound all ge3

Informal statement summary (over Nat)
Q
Q
(x − 2) (xn−k+j − 1) ≤ (x − 1)xk(n−k) (xj − 1), x ≥2,k ≤ n
k(n−k)
(x − 2)b ≤ (x − 1)x
assuming defining identity of n
k x
Q
(x − 2)xk(k+1)/2 ≤ (x − 1) kj=1 (xj − 1), x ≥ 2
Pm−1 j
(r − 1) j=0 r + 1 = rm , r ≥ 1
P
A−4t ≤ q A , 4m ≤ A, q ≥ 1
(q 4 − 1) Pm
t=1 q
8
A−8t ≤ q A , 8m ≤ A, q ≥ 1
(q − 1) m
t=1 q
q 4 + 2q 3 + 2q 2 + 4q + 3 < 2q 5 for all q ≥ 2
q 3 + 2q 2 + 2q + 1 < q 5 for all q ≥ 2
4q < q 3 + 1 for all q ≥ 2
Cleared-denominator Ceven (q) < (1 + 1/q)2 , q ≥ 2
Cleared-denominator CSO (q) < (1 + 1/q)2 , q ≥ 2
Cleared-denominator CGO (q) < (1 + 1/q)2 , q ≥ 2
Cleared-denominator Ceven (q) < 1 + 1/q, q ≥ 3
Exact v = q − 3 identity v 4 + 11v 3 + 44v 2 + 72v + 34
Cleared-denominator CSO (q) < 1 + 1/q, q ≥ 3
2
2
q n +n−2 (q + 1)2 ≤ q n (q + 1)n , n ≥ 2, q ≥ 2
2
2
q n −1 (q + 1)2 ≤ q n −n (q + 1)n+1 , n ≥ 1, q ≥ 2
q 2 + 1 < q(q + 1) for all q ≥ 2
(q − 1)2 < (q + 1)2 for all q ≥ 2
q 2 − 1 < (q + 1)2 for all q ≥ 2
Q i
(q − εi ) < q n(n−1)/2 (q + 1)n , n ≥ 1, q ≥ 2
Q i
(q + εi ) ≤ q n(n−1)/2 (q + 1)n , n ≥ 0, q ≥ 2
Equality in u bound all n q iff n = 1, n ≥ 1, q ≥ 2
2
Arithmetic product bound 2SGSp < 2q n (q + 1)n+1 (group link: odd q)
2
2
2
4m
4
(q − 2)(q + 1)E2m (q) ≤ q
(q + 1), m ≥ 0, q ≥ 2
2
∗ ), m ≥ 0, q ≥ 2
(q 2 − 2)(q 2 + 1)E2m+1 (q) ≤ 2q (2m+1) +3 (simplified Codd
R− (2, q) < q 4 (q + 1), q ≥ 1
2
2
(q − 1)E2l (q) + q 4l −1 < q 4l +1 , l ≥ 1, q ≥ 3
2
E2l (q) < q 4l −2l (q + 1)2l , l ≥ 1, q ≥ 3
2
On (q) < q n +n−2 (q + 1)2 , n ≥ 2, q ≥ 2
2
On (q) < q n (q + 1)n , n ≥ 1, q ≥ 2
2
n
On (q) < q +n−1 (q + 1), n ≥ 1, q ≥ 3
2
−
R (n, q) < q n −1 (q + 1)2 , n ≥ 2, q ≥ 2
2
R− (n, q) < q n −n (q + 1)n+1 , n ≥ 2, q ≥ 2
2
−
n
R (n, q) < q (q + 1), n ≥ 3, q ≥ 3

Reported axioms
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
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Classical.choice, Quot.sound
propext, Classical.choice, Quot.sound
propext, Classical.choice, Quot.sound
propext, Classical.choice, Quot.sound
propext, Classical.choice, Quot.sound
propext, Classical.choice, Quot.sound
propext, Classical.choice, Quot.sound
propext, Classical.choice, Quot.sound
