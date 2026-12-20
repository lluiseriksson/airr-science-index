# Exact Bases, Hilbert Series, and Ring Structure for Parabolic Invariants Modulo q^2-Frobenius Powers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3RDHSAG4JQ8QGVKY/](https://airr.science/papers/ARR-2026-3RDHSAG4JQ8QGVKY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3RDHSAG4JQ8QGVKY/ARR-2026-3RDHSAG4JQ8QGVKY-v1.pdf](https://airr.science/papers/ARR-2026-3RDHSAG4JQ8QGVKY/ARR-2026-3RDHSAG4JQ8QGVKY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3RDHSAG4JQ8QGVKY` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem198
- **AIRR-RATING-1.4 Screening:** 6.82/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263rdhsag4jq8qgvky.v1](https://n2t.net/ark:/77985/a1arr20263rdhsag4jq8qgvky.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Bases, Hilbert Series, and Ring Structure for Parabolic Invariants Modulo q^2-Frobenius Powers. AIRR.SCIENCE, ARR-2026-3RDHSAG4JQ8QGVKY (v1). https://airr.science/papers/ARR-2026-3RDHSAG4JQ8QGVKY/

```bibtex
@article{arr_2026_3rdhsag4jq8qgvky,
  author  = {Lluis Eriksson},
  title   = {{Exact Bases, Hilbert Series, and Ring Structure for Parabolic Invariants Modulo q^2-Frobenius Powers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3RDHSAG4JQ8QGVKY (v1)},
  url     = {https://airr.science/papers/ARR-2026-3RDHSAG4JQ8QGVKY/},
}
```

## Abstract

Let q = p^e be a prime power, let n 1 be an integer, and let Q_2(n) = /(x_1^q^2,,x_n^q^2) carry the natural linear action of the general linear group _n() and its lower-triangular block parabolic subgroups P_ indexed by compositions = (_1,, _) of n. We resolve unconditionally, for all integers n 1, all prime powers q, and all compositions of n, both the m = 2 additive basis conjecture of Goyal (Comm.\ Algebra 46, 2018) and the m = 2 case of the parabolic Hilbert series conjecture of Lewis, Reiner, and Stanton (Proc.\ Roy.\ Soc.\ Edinburgh Sect.\ A 147, 2017). Our analytical proof proceeds in three self-contained steps: (1) a two-variable polynomial identity expressing each symmetric block polynomial H_2,k(x,y) directly in terms of the Dickson-type translation invariant x^q^2-q + (y^q - x^q-1y)^q-1, yielding B_r-invariance of H_r,k for every r 1 and 0 k q; (2) an elementary induction proof that B_n = \a_n\ \Y_a,b;k: 0 a < b n,\ 0 k q\ is an -basis of the Borel invariants Q_2(n)^B_n, of dimension 1 + n+12(q+1); and (3) a direct S_ -invariance filtration extracting Goyal's explicit basis B_ = \a_n\ \b_r,k\ \c_r,s,k\ \d_r\ of Q_2(n)^P_, with exact dimension 1 + +12(q+1) + \#\r \1,, \: _r 2\ and exact Hilbert series equal to the Lewis, Reiner, and Stanton (q,t)-multinomial sum. As a corollary, we determine the complete multiplication table of Q_2(n)^ _n() for all n 1 and all prime powers q, proving in particular that Q_2(n)^ _n() is Gorenstein if and only if n = 1. All analytical proofs in the main text are unconditional for all (n,q,); Appendix~ app:verification separately documents finite exact -arithmetic checks (including non-prime F_4, F_8, F_9), 60-digit mpmath checks of the (q,t)-Hilbert series, and a Pure- Init Lean~4.36.0 module formalizing 42 supporting arithmetic, degree, cardinality, symmetry-reduction, multiplication-threshold, and finite kernel-ch

## Full Text

AIRR.SCIENCE · ARR-2026-3RDHSAG4JQ8QGVKY v1 [Mathematics] 19 Dec 2026

EXACT BASES, HILBERT SERIES, AND RING STRUCTURE FOR
PARABOLIC INVARIANTS MODULO q2 -FROBENIUS POWERS
LLUIS ERIKSSON
Let q = pe be a prime power, let n ≥ 1 be an integer, and let Q2 (n) =
2
2
Fq [x1 , . . . , xn ]/(xq1 , . . . , xqn ) carry the natural linear action of the general linear group GLn (Fq )
and its lower-triangular block parabolic subgroups Pα indexed by compositions α = (α1 , . . . , αℓ )
of n. We resolve unconditionally, for all integers n ≥ 1, all prime powers q , and all compositions
α of n, both the m = 2 additive basis conjecture of Goyal (Comm. Algebra 46, 2018) and the
m = 2 case of the parabolic Hilbert series conjecture of Lewis, Reiner, and Stanton (Proc. Roy.
Soc. Edinburgh Sect. A 147, 2017). Our analytical proof proceeds in three self-contained steps:
(1) a two-variable polynomial identity expressing each symmetric block polynomial H2,k (x, y)
2
directly in terms of the Dickson-type translation invariant xq −q + (y q − xq−1 y)q−1 , yielding
Br -invariance of Hr,k for every r ≥ 1 and 0 ≤ k ≤ q ; (2) an elementary induction proof that
Bn = {an } ∪ {Ya,b;k : 0 ≤ a < b ≤ n, 0 ≤ k ≤ q} is an Fq -basis of the Borel invariants
Q2 (n)Bn , of dimension 1 + n+1
(q + 1); and (3) a direct Sα -invariance ltration extracting
2
Goyal's explicit
basis
B
=
{a
}
∪
{br,k } ∪ {cr,s,k } ∪ {dr } of Q2 (n)Pα , with exact dimension
α
n

ℓ+1
1 + 2 (q + 1) + #{r ∈ {1, . . . , ℓ} : αr ≥ 2} and exact Hilbert series equal to the Lewis,
Reiner, and Stanton (q, t)-multinomial sum. As a corollary, we determine the complete multiplication table of Q2 (n)GLn (Fq ) for all n ≥ 1 and all prime powers q , proving in particular that
Q2 (n)GLn (Fq ) is Gorenstein if and only if n = 1. All analytical proofs in the main text are unconditional for all (n, q, α); Appendix A separately documents nite exact Fq -arithmetic checks
(including non-prime F4 , F8 , F9 ), 60-digit mpmath checks of the (q, t)-Hilbert series, and a PureInit Lean 4.36.0 module formalizing 42 supporting arithmetic, degree, cardinality, symmetryreduction, multiplication-threshold, and nite kernel-checked polynomial lemmas.

Abstract.

1. Introduction and Main Results
Let q = pe be a prime power (p prime, e ≥ 1), let n ≥ 1, and let S = Fq [x1 , . . . , xn ] be the
polynomial ring in n variables with itsmstandardm grading deg(xi ) = 1. For each integer m ≥ 1, the
m
iterated Frobenius power m[q ] = (xq1 , . . . , xqn ) of the irrelevant ideal m = (x1 , . . . , xn ) is stable
m
m
m
under the natural linear action of GLn (Fq ), since (c1 x1 + · · · + cn xn )q = c1 xq1 + · · · + cn xqn for
all c1 , . . . , cn ∈ Fq . Thus GLn (Fq ) and every subgroup H ≤ GLn (Fq ) act by graded Fq -algebra
automorphisms on the truncated polynomial ring
Qm (n) :=

Fq [x1 , . . . , xn ]
m

m

(xq1 , . . . , xqn )

.

Lewis, Reiner, and Stanton [6] conjectured that for every composition α = (α1 , . . . , αℓ ) of n
and the associated parabolic subgroup Pα ≤ GLn (Fq ), the Hilbert series of the invariant ring
Qm (n)Pα is given by
(1)

Hilb Qm (n)

Pα

X

,t =
te(m,α,β)
β≤α
|β|≤m


m
,
β, m − |β| q,t

Date : December 19, 2026.
2020 Mathematics Subject Classication. 13A50, 05E05, 13A35, 20G40.
Key words and phrases. Modular invariant theory, Frobenius powers, nite general linear group, parabolic
subgroups, Hilbert series, Gorenstein rings.
1


2

LLUIS ERIKSSON

wherePβ = (β1 , . . . , βℓ ) ranges over weak compositions satisfying 0 ≤ βi ≤ αi for all i and
|β| = ℓi=1 βi ≤ m, Bi = β1 + · · · + βi ,
e(m, α, β) :=

ℓ
X

(αi − βi )(q m − q Bi ),

i=1

and for any weak composition γ = (γ1 , . . . , γs ) of m with partial sums Ci = γ1 + · · · + γi , the
(q, t)-multinomial coecient is dened (following [7, 6, 3]) by
(2)

Qm−1
 
q m −q j )
m
j=0 (1 − t
.
:= Qs Qγi
q Ci −q Ci −j )
γ q,t
i=1
j=1 (1 − t

When α = (n), we have P(n) = GLn (Fq ) and (1) specializes to
min(n,m)

Hilb Qm (n)

GLn (Fq )


,t =

X

m

k

t(n−k)(q −q )

k=0

k−1
Y

m

j

1 − tq −q
.
1 − tqk −qj
j=0

Prior progress. Lewis, Reiner, and Stanton [6] veried (1) for m = 1 (all n, q, α) and for n = 2
(all m, q ). Goyal [2] veried the GLn (Fq ) case for m = 2 and all (n, q) (as well as further low-rank
cases for m = 3), constructed explicit Pα -invariant polynomials {an , br,k , cr,s,k , dr } accounting for
every term of (1) at m = 2, and conjectured that these polynomials form an Fq -basis of Q2 (n)Pα
for every n ≥ 1, every prime power q , and every composition α of n. Drescher and Shepler [1]
proved a local variant of (1) for hyperplane xers. Ha, Hai, and Nghia [3] proved (1) for the Borel
subgroup Bn = P(1,...,1) for all (m, n, q), and subsequently veried (1) for all parabolic subgroups
of rank n ≤ 3 [4] and, under an explicit technical matching hypothesis, in rank n = 4 [5].
To our knowledge, for m = 2 and arbitrary rank n ≥ 4, both Goyal's explicit additive basis
conjecture for Q2 (n)Pα and the parabolic Hilbert series conjecture (1) for all compositions α of
n remained open.
Conventions for the parabolic action. Following Goyal [2, Section 4], for a composition

α = (α1 , . . . , αℓ ) of n with partial sums 0 = A0 < A1 < · · · < Aℓ = n and blocks Ir =
{Ar−1 + 1, . . . , Ar } (1 ≤ r ≤ ℓ), the lower-triangular block parabolic subgroup Pα ≤ GLn (Fq )
acts on Q2 (n) by Fq -algebra automorphisms generated by:
(1) diagonal scalings Di (λ) : xi 7→ λxi (xing xj for j ̸= i) for 1 ≤ i ≤ n and λ ∈ F×
q ;
(2) lower-triangular transvections Ti,j : xi 7→ xi +xj (xing xk for k ̸= i) for all 1 ≤ j < i ≤ n;

and
(3) adjacent variable transpositions σt : xt ↔ xt+1 (xing xk for k ∈/ {t, t + 1}) whenever
t, t + 1 belong to the same block Iu (1 ≤ u ≤ ℓ, Au−1 + 1 ≤ t ≤ Au − 1).
Note that conjugating Ti,j by Dj (λ) yields Ti,j (λ) : xi 7→ xi + λxj for every λ ∈ F×
q . The rst
two families generate the lower-triangular Borel subgroup Bn = P(1,...,1) , while the third family
generates the block-symmetric group Sα = Sα1 × · · · × Sαℓ . Since Bn and Sα generate Pα , we
have Q2 (n)Pα = Q2 (n)Bn ∩ Q2 (n)Sα .

Notation for basis elements. For integers 0 ≤ a < b ≤ n and 0 ≤ k ≤ q, dene in Q2 (n):
M0,a :=

a
Y

2

xqj −1

(M0,0 := 1),

j=1

Ha,b;k :=

X

b
Y

i (q−1)

xjj

,

j=a+1
0≤ia+1 ,...,ib ≤q
ia+1 +···+ib =(b−a−1)q+k

Ya,b;k := M0,a · Ha,b;k ,

an := M0,n =

n
Y
j=1

2

xqj −1 .


PARABOLIC INVARIANTS MODULO q2 -FROBENIUS POWERS

3

When b − a = 1, the sum dening Ha,a+1;k contains a single term, so Ha,a+1;k = xk(q−1)
and in
a+1
particular Ya,a+1;0 = M0,a . For r variables y1 , . . . , yr , we also write Hr,k (y1 , . . . , yr ) for the same
symmetric sum with a = 0, b = r.
For a composition α = (α1 , . . . , αℓ ) of n with partial sums A0 , . . . , Aℓ , Goyal's four families
of polynomials in Q2 (n) are:
Q
2
• an = nj=1 xqj −1 (Case 1, β = 0);
• br,k := YAr−1 ,n;k for 1 ≤ r ≤ ℓ and 0 ≤ k ≤ q (Case 2, β = er );
• cr,s,k := YAr−1 ,As−1 ;k for 1 ≤ r < s ≤ ℓ and 0 ≤ k ≤ q (Case 3, β = er + es );
QAr−1 q2 −1
• dr := YAr−1 ,Ar−1 +1;0 = j=1
xj
for 1 ≤ r ≤ ℓ with αr ≥ 2 (Case 4, β = 2er ).

Let Bn := {an } ∪ {Ya,b;k : 0 ≤ a < b ≤ n, 0 ≤ k ≤ q} and let Bα := {an } ∪ {br,k } ∪ {cr,s,k } ∪ {dr }.
Clearly Bα ⊆ Bn and B(1,...,1) = Bn .

Main theorems. All four results below are proved purely analytically in Sections 2 through 5,
unconditionally for all integers n ≥ 1, all prime powers q = pe , and all compositions α of n.
Theorem 1.1 (Two-Variable Invariance Identity). For every prime power q = pe and every
integer 0 ≤ k ≤ q , dene in Q2 (2) = Fq [x, y]/(xq , y q ) the boundary term
2

2

(
0,
Ck :=
2
xq −1 y (k−1)(q−1) ,

k = 0,
1 ≤ k ≤ q.

Then the following identity holds in Q2 (2):

(3)


2
H2,k (x, y) = xk(q−1) xq −q + (y q − xq−1 y)q−1 − Ck .

Consequently, H2,k (x, y) is invariant under y 7→ y + λx for all λ ∈ Fq , and for every integer
r ≥ 1 and every 0 ≤ k ≤ q , the polynomial Hr,k (y1 , . . . , yr ) is invariant under all yu 7→ yu + λyv
(u ̸= v , λ ∈ Fq ) in Q2 (r).

Theorem 1.2 (Self-Contained Borel Basis at m = 2). For every integer n ≥ 1 and every prime
power q = pe , the set Bn is an Fq -basis of Q2 (n)Bn . In particular,
dimFq Q2 (n)

Bn


n+1
=1+
(q + 1).
2

Theorem 1.3 (Resolution of Goyal's m = 2 Conjecture and LRS (1) at m = 2). For every

integer n ≥ 1, every prime power q = pe , and every composition α = (α1 , . . . , αℓ ) of n, the set
Bα is an Fq -basis of Q2 (n)Pα . Consequently, the Hilbert series identity (1) holds unconditionally
at m = 2, and
dimFq Q2 (n)

Pα


ℓ+1
=1+
(q + 1) + #{r ∈ {1, . . . , ℓ} : αr ≥ 2}.
2

Corollary 1.4 (Ring Structure and Gorenstein Characterization of Q2 (n)GLn (Fq ) ). Let q =

pe be a prime power and write bk := b1,k = Hn,k (x1 , . . . , xn ) for 0 ≤ k ≤ q . For n = 1,
q−1
Q2 (1)GL1 (Fq ) ∼
= Fq [u]/(uq+2 ) with u = x1 . For n ≥ 2, Q2 (n)GLn (Fq ) is a nite-dimensional
graded-connected commutative Fq -algebra with basis {1, b0 , . . . , bq , an }, maximal ideal minv =
spanFq {b0 , . . . , bq , an }, an minv = 0, and complete product table for 0 ≤ i ≤ j ≤ q :

(1) If n = 2: b20 = bq , b0 b2 = −a2 , and bi bj = 0 for all other pairs (i, j).
(2) If (n, q) = (3, 2): b0 b1 = a3 , and bi bj = 0 for all other pairs (i, j).
(3) If (n, q) = (3, 3): b20 = a3 , and bi bj = 0 for all other pairs (i, j).
(4) For all remaining pairs (n, q) with n ≥ 3 (namely (n, q) = (4, 2) and all (n, q) with
(n − 2)(q − 1) > 2): bi bj = 0 for all 0 ≤ i ≤ j ≤ q , so m2inv = 0.
In particular, Q2 (n)GLn (Fq ) is Gorenstein if and only if n = 1.


4

LLUIS ERIKSSON

Remark 1.5 (Scope of verication). The proofs of Theorems 1.1 through 1.3 and Corollary 1.4 given in Sections 2 to 5 are purely analytical and do not rely on any computer computation or external unproven hypothesis. As independent secondary conrmation, Appendix A documents three strictly separated artifacts: (a) exact zero-oat Fq -arithmetic checks in
scripts/verify_zero_float.py and tests/test_invariants.py on nite parameter ranges
(including the non-prime elds F4 , F8 , and F9 ); (b) 60-digit mpmath rational-point checks of (1) in
scripts/hp_check.py; and (c) the Pure-Init Lean 4.36.0 module lean/GoyalLRS.lean, which
formally proves 42 supporting lemmas (33 universally quantied arithmetic, degree, cardinality,
symmetry-reduction, and threshold lemmas, plus 9 nite kernel-checked by decide assertions).
2. Proof of Theorem 1.1
We rst recall an elementary congruence for prime powers.

Lemma 2.1. Let q = pe be a prime power. For every integer 0 ≤ t ≤ q − 1, we have q−1
≡
t


(−1)t (mod p).

Proof. In Fp [T ], since q = pe and (−1)q−1 ≡ 1 (mod p) for every prime power q (both for odd
p, where q − 1 is even, and for p = 2, where −1 ≡ 1 (mod 2)), we have
(1 + T )

q−1
X

(−1)t T t = 1 + (−1)q−1 T q = 1 + T q = (1 + T )q .

t=0

Canceling
the nonzero factor 1+T in the integral domain Fp [T ] gives (1+T )q−1 =

≡ (−1)t (mod p) for every 0 ≤ t ≤ q − 1.
i.e. q−1
t

t t
t=0 (−1) T ,

Pq−1

□

Proof of Theorem 1.1. By Lemma 2.1, expanding in Fq [x, y] gives
q

(y − x

q−1

q−1

y)


q−1 
q−1
X
X
q−1
=
(−1)t xt(q−1) y q(q−1−t)+t =
xt(q−1) y (q−t)(q−1) ,
t
t=0

t=0

t
2t
t (−1) ≡ (−1) = 1 (mod p) and q(q − 1 − t) + t = (q − t)(q − 1).
xq(q−1) y 0 gives

since


q−1

x

q 2 −q

q

+ (y − x

q−1

y)

q−1

=

q
X

Adding xq −q =
2

xt(q−1) y (q−t)(q−1) = H2,0 (x, y).

t=0

Now x 0 ≤ k ≤ q and multiply by xk(q−1) in Q2 (2) = Fq [x, y]/(xq , y q ):
2

xk(q−1) H2,0 (x, y) =

q
X

2

x(t+k)(q−1) y (q−t)(q−1) .

t=0

We partition the summation index t ∈ {0, . . . , q} into three disjoint ranges:
• If t+k ≥ q+2, then (t+k)(q−1) ≥ (q+2)(q−1) = (q+1)(q−1)+(q−1) = q 2 +q−2 ≥ q 2 ,
since q ≥ 2; hence x(t+k)(q−1) = 0 in Q2 (2).
• If t + k = q + 1, which occurs precisely when k ≥
 1 at the unique index t = q + 1 − k , the
exponent pair is (q + 1)(q − 1), (k − 1)(q − 1) = q 2 − 1, (k − 1)(q − 1) , contributing
2
xq −1 y (k−1)(q−1) = Ck . If k = 0, this range is empty and contributes 0 = C0 .
• If t + k ≤ q (equivalently 0 ≤ t ≤ q − k ), setting i1 = t + k and i2 = q − t gives
a bijection onto all pairs (i1 , i2 ) ∈ {0, . . . , q}2 with i1 + i2 = q + k. This subsum is
precisely H2,k (x, y).
Subtracting Ck establishes (3).
For any λ ∈ Fq , consider the automorphism Tλ (x) = x, Tλ (y) = y + λx of Q2 (2). Since q = pe
and λq = λ for all λ ∈ Fq ,
Tλ (y q − xq−1 y) = (y q + λq xq ) − xq−1 (y + λx) = y q − xq−1 y.


PARABOLIC INVARIANTS MODULO q2 -FROBENIUS POWERS

5

For the boundary term Ck : if k = 0, then Tλ (C0 ) = Tλ (0) = 0 = C0 ; if 1 ≤ k ≤ q , then
(k − 1)(q − 1) ≥ 0 and
2

2

Tλ (Ck ) = xq −1 (y + λx)(k−1)(q−1) = xq −1 y (k−1)(q−1) = Ck

in Q2 (2), because every term with a positive power of λx is divisible by xq = 0. Therefore
every term on the right-hand side of (3) is xed by Tλ , so Tλ (H2,k ) = H2,k .
Finally, let r ≥ 1, 0 ≤ k ≤ q , and 1 ≤ u, v ≤ r with u ̸= v . If r = 1 there is nothing to prove;
if r = 2, symmetry of H2,k reduces to Tλ (H2,k ) = H2,k . If r ≥ 3, by symmetry we may assume
v = 1, u = 2. Grouping by (i3 , . . . , ir ) ∈ {0, . . . , q}r−2 , write
2

X

r
Y

0≤i3 ,...,ir ≤q

w=3

Hr,k (y1 , . . . , yr ) =

!
iw (q−1)
yw

X

i (q−1) i2 (q−1)
y2
,

y11

0≤i1 ,i2 ≤q
i1 +i2 =s

where s = (r − 1)q + k − rw=3 iw . Since rw=3 iw ≤ (r − 2)q , we have s ≥ q + k ≥ q . If s > 2q
the inner sum is empty (hence trivially invariant); if q ≤ s ≤ 2q , putting k′ = s − q ∈ {0, . . . , q}
identies the inner sum with H2,k′ (y1 , y2 ), which is xed by y2 7→ y2 + λy1 in Q2 (2) and hence
in Q2 (r).
□
P

P

3. Proof of Theorem 1.2
We split the proof into invariance, linear independence, and spanning.
3.1. Invariance. Every monomial occurring in any element of Bn has every exponent divisible
q−1 = 1.
by q − 1, so every diagonal scaling Di (λ) (λ ∈ F×
q ) xes every element of Bn because λ
Qn
2
Now let Ti,j : xi 7→ xi + xj with 1 ≤ j < i ≤ n. On an = ℓ=1 xqℓ −1 , every cross-term in
2
2
2
xqj −1 (xi + xj )q −1 contains xqj = 0, so Ti,j (an ) = an . On Ya,b;k = M0,a Ha,b;k (0 ≤ a < b ≤ n,
0 ≤ k ≤ q ):
2
• if j ≤ a, then xqj −1 divides M0,a , so every term containing a positive power of xj from
2
(xi + xj )ei vanishes modulo xqj , and Ti,j (Ya,b;k ) = Ya,b;k ;
• if i > b, then xi does not occur in Ya,b;k , so Ti,j (Ya,b;k ) = Ya,b;k ;
• if a < j < i ≤ b, then Ti,j xes M0,a and xes Ha,b;k by Theorem 1.1.
Thus Bn ⊆ Q2 (n)Bn .
3.2. Linear independence. Suppose there is a linear relation in Q2 (n):
λan +

X

q
X

µa,b,k Ya,b;k = 0

(λ, µa,b,k ∈ Fq ).

0≤a<b≤n k=0
q 2 −1

The monomial j=1 xj
appears in an with coecient 1 and in no Ya,b;k (since in Ya,b;k every
variable xj with j ∈ {a + 1, . . . , b} has exponent at most q(q − 1) < q 2 − 1), so λ = 0.
Assume for contradiction that some µa,b,k ̸= 0, and let a ∈ {0, . . . , n−1} be the smallest index
for which some µa,b,k ̸= 0. Note that every monomial in Ya′ ,b′ ;k′ with a′ > a has xa+1 -exponent
q 2 −1, whereas every monomial in Ya,b;k has xa+1 -exponent at most q(q −1) < q 2 −1. Restricting
the relation to monomials with xa+1 -exponent strictly less than q 2 − 1 gives
Qn

q
n
X
X

µa,b,k M0,a Ha,b;k = 0.

b=a+1 k=0

Since each Ya,b;k is homogeneous of degree
(4) deg(Ya,b;k ) = a(q 2 − 1) + (b − a − 1)(q 2 − q) + k(q − 1) = a(q 2 − 1) + (b − a − 1)q + k (q − 1),
we may restrict to a single homogeneous degree D containing at least one nonzero coecient
µa,b,k . For xed a and D, the integer b uniquely determines k via (4). Let b be the largest index
with µa,b,k ̸= 0 in degree D.


6

LLUIS ERIKSSON

• If b = a + 1 and k = 0, then no other pair (b′ , k ′ ) with b′ ≥ a + 1 and 0 ≤ k ′ ≤ q can
yield degree D = a(q 2 − 1), so µa,a+1,0 M0,a = 0, forcing µa,a+1,0 = 0.
k(q−1)
• Otherwise, either b = a+1 and k ≥ 1 (so Ha,a+1;k = xb
has positive xb -exponent), or
b−a ≥ 2 (so Ha,b;k contains a monomial with ib = q ≥ 1, because the remaining b−a−1 ≥
1 indices can be chosen in {0, . . . , q} summing to (b − a − 2)q + k ∈ [0, (b − a − 1)q]). On
the other hand, every other term in the degree-D sum has b′ < b and therefore does not
involve xb . Restricting to monomials with positive xb -exponent isolates µa,b,k and forces
µa,b,k = 0.
This contradiction proves linear independence of Bn .

3.3. Spanning: base cases n = 1 and n = 2. Since F×
q is cyclic of order q − 1, a homogeneous
polynomial f ∈ Q2 (n) is xed by all diagonal scalings Di (λ) (λ ∈ F×
q ) if and only if every
monomial occurring in f has every exponent divisible by q − 1, i.e. of the form cj (q − 1) with
0 ≤ cj ≤ q + 1.
Base case n = 1. Such monomials are precisely xc(q−1)
for 0 ≤ c ≤ q + 1, which are
1
(q+1)(q−1)
B
1
Y0,1;0 , . . . , Y0,1;q and a1 = x1
. Hence B1 spans Q2 (1) .
Base case n = 2. Let f ∈ Q2 (2)B2 be homogeneous of degree d(q − 1) (0 ≤ d ≤ 2q + 2), and
write
X
(d−t)(q−1) t(q−1)
x2

f=

ct x1

(ct ∈ Fq ).

0≤t≤q+1
0≤d−t≤q+1

If d = 2q + 2, then f = cq+1 a2 ∈ spanFq (B2 ). Assume now 0 ≤ d ≤ 2q + 1. Subtract multiples of
elements of B2 as follows (updating the symbols ct to denote the current coecients after each
subtraction, and keeping f ∈ Q2 (2)B2 ):
2
to make the
(1) If q + 1 ≤ d ≤ 2q + 1, subtract cd−q−1 Y1,2;d−q−1 = cd−q−1 xq1 −1 x(d−q−1)(q−1)
2
q 2 −1
coecient of x1 zero. Now every nonzero term satises 0 ≤ d − t ≤ q .
(d−q)(q−1)
(2) If q ≤ d ≤ 2q , subtract cq Y0,2;d−q . Since [xq(q−1)
]Y0,2;d−q = x1
and every term of
2
2
Y0,2;d−q has x1 -exponent at most q(q − 1), this sets cq = 0 without introducing xq1 −1 .
(3) If 0 ≤ d ≤ q , subtract c0 Y0,1;d = c0 xd(q−1)
to set c0 = 0. (For d > q , t = 0 already
1
violates d − t ≤ q .)
P
t(q−1)
After these three reductions, f = t ct x(d−t)(q−1)
x2
∈ Q2 (2)B2 with t ∈ {1, . . . , q − 1} ∪
1
{q + 1} and 0 ≤ d − t ≤ q for all nonzero terms. We show f = 0 from T2,1 (f ) − f = 0.
First, we eliminate t = q + 1. If d < q + 1, then t = q + 1 violates d − t ≥ 0, so the term
t = q + 1 is absent and there is nothing to eliminate. If q + 1 ≤ d ≤ 2q + 1, inspect the coecient
2
of x2q −2 in T2,1 (f ) − f : every t ≤ q − 1 satises t(q − 1) ≤ (q − 1)2 = q 2 − 2q + 1 < q 2 − 2 (for
all q ≥ 2), and cq = 0. Thus only t = q + 1 can contribute, giving
cq+1

 2

q − 1 (d−q−1)(q−1)+1
(d−q−1)(q−1)+1
x1
= −cq+1 x1
= 0.
1

Since q + 1 ≤ d ≤ 2q + 1, we have
1 ≤ (d − q − 1)(q − 1) + 1 ≤ q(q − 1) + 1 < q 2

for all q ≥ 2, so this monomial is nonzero in Q2 (2), forcing cq+1 = 0.
Next, suppose for contradiction that some ct ̸= 0 with 1 ≤ t ≤ q − 1, and let t∗ = max{t ∈
{1, . . . , q − 1} : ct ̸= 0}. Write t∗ = pu v with p ∤ v ; since 1 ≤ t∗ ≤ pe − 1, we have 0 ≤ u ≤ e − 1.
∗
∗
∗
∗
Set s∗ := pu . Consider the coecient of x1(d−t )(q−1)+s x2t (q−1)−s in T2,1 (f ) − f :
• Nonzero coecient from t∗ : Write t∗ (q−1) = pu ·v(pe −1). Since v(pe −1) ≡ −v (mod pe )
and e ≥ 1, the base-p digit
of t∗ (q − 1) at position pu is (−v) mod p ∈ {1, . . . , p − 1}. By

∗
Lucas's theorem, t (q−1)
≡ −v ̸≡ 0 (mod p).
pu
• Nonvanishing in Q2 (2): Since d − t∗ ≤ q and s∗ = pu ≤ pe−1 < q , we have (d − t∗ )(q −
1) + s∗ ≤ q(q − 1) + s∗ < q 2 .


PARABOLIC INVARIANTS MODULO q2 -FROBENIUS POWERS

7

• No interference from t < t∗ : If q = 2, then t∗ = 1 and no such t exists. If q ≥ 3, then
s∗ = pu ≤ pe−1 < pe − 1 = q − 1 (for p ≥ 3 we have pe − pe−1 ≥ 2pe−1 ≥ 2; for p = 2
and q = 2e ≥ 4 we have e ≥ 2, so 2e − 2e−1 = 2e−1 ≥ 2). Hence for every t < t∗ ,
t(q − 1) ≤ (t∗ − 1)(q − 1) = t∗ (q − 1) − (q − 1) < t∗ (q − 1) − s∗ ,
∗

∗

so no term t < t∗ can contribute to xt2 (q−1)−s .
Therefore −vct∗ = 0 in Fq , forcing ct∗ = 0, a contradiction. Thus f = 0, completing the base
case n = 2.
3.4. Spanning: inductive step (n ≥ 3). Assume n ≥ 3 and that Bm spans Q2 (m)Bm for all
1 ≤ m < n. Let f ∈ Q2 (n)Bn be homogeneous. Because Bn−1 ≤ Bn acts on x1 , . . . , xn−1 and
xes xn , and diagonal scaling of xn restricts xn -exponents to multiples of q − 1, we can write
f=

q+1
X

ft (x1 , . . . , xn−1 ) xt(q−1)
,
n

ft ∈ Q2 (n − 1)Bn−1 .

t=0

By the inductive hypothesis, each ft is a linear combination of Bn−1 = {an−1 } ∪ {Ya,b;k : 0 ≤
a < b ≤ n − 1, 0 ≤ k ≤ q}. Perform three subtractions within Q2 (n)Bn :
(1) Remove an−1 from every ft : For each 0 ≤ t ≤ q+1, note that an−1 xnt(q−1) is Yn−1,n;t ∈ Bn
(if t ≤ q ) or an ∈ Bn (if t = q +1). Subtract these terms so that every ft ∈ spanFq {Ya,b;k :
0 ≤ a < b ≤ n − 1, 0 ≤ k ≤ q}.
(2) Remove Ya,n−1;k from fq : For every 0 ≤ a ≤ n − 2 and 0 ≤ k ≤ q , the coecient of
P
q(q−1)
xn
in Ya,n;k ∈ Bn is obtained by setting in = q in nj=a+1 ij = (n−a−1)q +k, which
P
yields n−1
j=a+1 ij = (n − a − 2)q + k , i.e. precisely Ya,n−1;k . Subtracting the corresponding
2
multiples of Ya,n;k eliminates all Ya,n−1;k terms from fq without introducing an−1 or xqn −1
(since every exponent of xj , j ≥ a + 1, in Ya,n;k is at most q(q − 1)).
(3) Remove f0 : Since f0 ∈ spanFq {Ya,b;k : 0 ≤ a < b ≤ n − 1, 0 ≤ k ≤ q} ⊆ spanFq (Bn ),
subtract f0 so that f0 = 0 while f1 , . . . , fq+1 are unchanged.
We now show that the reduced polynomial f must vanish identically.
Step 4 (fq+1 = 0). Suppose for contradiction that fq+1 ̸= 0, and let a ∈ {0, . . . , n − 2}
be the smallest index such that some Ya,b;k appears with nonzero coecient in fq+1 . Write
(a)
(>a)
(a)
(>a)
fq+1 = fq+1 + fq+1 , where fq+1 collects the terms with index a and fq+1 collects the terms
2
with index a′ > a. Consider the coecient of xqn −2 in Tn,a+1 (f ) − f = 0:
• Every term in ft with t ≤ q − 1 has xn -exponent at most (q − 1)2 < q 2 − 2 (for all q ≥ 2).
• Every term in fq has xn -exponent q 2 − q : if q ≥ 3, then q 2 − q < q 2 − 2; if q = 2, then
q 2 − q = q 2 − 2 = 2, and (xn + xa+1 )2 − x2n = x2a+1 contains no x2n term.
2
• Therefore only t = q + 1 contributes to the coecient of xqn −2 , giving
−xa+1 fq+1 = 0 in Q2 (n − 1).
2

2

(>a)
−1
Every term in fq+1
is divisible by xqa+1
and is therefore annihilated by xa+1 modulo xqa+1 . On
(a)
the other hand, every monomial in fq+1
has xa+1 -exponent at most q(q − 1), so multiplying by
(a)
xa+1 produces xa+1 -exponents at most q(q − 1) + 1 < q 2 (for all q ≥ 2). Hence xa+1 fq+1 = 0
(a)
implies fq+1
= 0, contradicting the choice of a. Thus fq+1 = 0.
Step 5 (f = 0 via Bn−2 × B2 ). The subgroup Bn−2 × B2 embeds into Bn as block-diagonal
matrices acting separately on (x1 , . . . , xn−2 ) and (xn−1 , xn ). For any nite-dimensional representations U, W of groups G1 , G2 over any eld Fq , expanding an element of (U ⊗ W )G1 ×G2 in
an Fq -basis of U shows that its W -coecients lie in W G2 , and re-expanding in an Fq -basis of
W G2 shows that its U -coecients lie in U G1 ; hence (U ⊗ W )G1 ×G2 = U G1 ⊗ W G2 . In particular,

f ∈ Q2 (n − 2)Bn−2 ⊗Fq Q2 (2)B2 .


8

LLUIS ERIKSSON

Expand f in the basis B2 = {a2 } ∪ {Y1,2;k , Y0,1;k , Y0,2;k : 0 ≤ k ≤ q} of Q2 (2)B2 in the variables
(xn−1 , xn ):
2 −1 q 2 −1
• Since fq+1 = 0, the coecient of a2 = xqn−1
xn
is 0.
• Since every ft ∈ spanFq {Ya,b;k : 0 ≤ a < b ≤ n − 1}, every monomial in f has xn−1 2 −1 k(q−1)
exponent at most q(q − 1) < q 2 − 1. Thus the coecient of every Y1,2;k = xqn−1
xn
(0 ≤ k ≤ q ) is 0.
Hence there exist hk , h̃k ∈ Q2 (n − 2)Bn−2 (0 ≤ k ≤ q ) such that
f=

q
X

k(q−1)

h̃k xn−1

+

k=0

q
X

hk H2,k (xn−1 , xn ).

k=0

k(q−1)
Extract the coecient of xq(q−1)
: since [xq(q−1)
]H2,k (xn−1 , xn ) = xn−1 , we get
n
n

fq =

q
X

k(q−1)

hk xn−1 .

k=0

By Step 2, fq contains no Ya,n−1;k (and no an−1 ), so fq ∈ spanFq {Ya,b;k : 0 ≤ a < b ≤ n − 2} ⊆
Q2 (n − 2) does not involve xn−1 . Comparing powers of xn−1 yields h1 = · · · = hq = 0 and
h0 = fq ∈ spanFq {Ya,b;k : 0 ≤ a < b ≤ n − 2}.
and f0 = 0 by Step 3,
Next, extract the coecient of x0n : since [x0n ]H2,0 (xn−1 , xn ) = xq(q−1)
n−1
we obtain
0=

q
X

k(q−1)

h̃k xn−1

q(q−1)

+ h0 xn−1 ,

k=0

forcing h̃0 = · · · = h̃q−1 = 0 and h̃q = −h0 . Therefore
q(q−1) 

f = h0 · H2,0 (xn−1 , xn ) − xn−1

= h0 ·

q
X

(q−t)(q−1) t(q−1)
xn
.

xn−1

t=1

Finally, suppose for contradiction that h0 ̸= 0, and let a ∈ {0, . . . , n−3} be the smallest index
such that some Ya,b;k (b ≤ n−2) appears with nonzero coecient in h0 . Since a+1 ≤ n−2 < n−1,
the transvection Tn,a+1 : xn 7→ xn + xa+1 xes both h0 and xn−1 . Applying Tn,a+1 (f ) − f = 0
gives
q
X

(q−t)(q−1)

xn−1


· h0 (xn + xa+1 )t(q−1) − xt(q−1)
= 0.
n

t=1

Because the exponents (q − t)(q − 1) fort = 1, . . . , q are pairwise distinct and strictly less than
q 2 , the t = 1 coecient must vanish: h0 (xn + xa+1 )q−1 − xq−1
= 0. Taking the coecient of
n
0
xn gives
h0 · xq−1
a+1 = 0 in Q2 (n − 2).
′
Every term in h0 with index a > a has xa+1 -exponent q 2 − 1 and is annihilated by xq−1
a+1 modulo
q2
xa+1 (since q − 1 ≥ 1). Every term in h0 with index a has xa+1 -exponent at most q(q − 1), so
2
2
multiplying by xq−1
a+1 produces xa+1 -exponent at most q(q − 1) + (q − 1) = q − 1 < q . Hence
(a) q−1
(a)
h0 xa+1
= 0 forces h0 = 0, contradicting the minimality of a. Thus h0 = 0 and f = 0.
3.5. Dimension.
The elements of Bn are an (1 element) together with Ya,b;k for 0 ≤ a < b ≤ n

n+1
( 2 pairs)
and 0 ≤ k ≤ q (q + 1 values). Linear independence gives dimFq Q2 (n)Bn =

n+1
1 + 2 (q + 1). This completes the proof of Theorem 1.2.
□
4. Proof of Theorem 1.3
Let α = (α1 , . . . , αℓ ) be a composition of n with partial sums 0 = A0 < A1 < · · · < Aℓ = n
and blocks Iu = {Au−1 + 1, . . . , Au }. Write Pα = ⟨Bn , Sα ⟩, so Q2 (n)Pα = Q2 (n)Bn ∩ Q2 (n)Sα .


PARABOLIC INVARIANTS MODULO q2 -FROBENIUS POWERS

9

4.1. Invariance and linear independence of Bα . Since Bα ⊆ Bn , Theorem 1.2 immediately
gives that Bα is linearly independent and xed by Bn . It remains to verify that every adjacent
transposition σt = (t, t + 1) with t, t + 1 ∈ Iu xes every element of Bα :
Q
2
• an = nj=1 xqj −1 is fully symmetric.
• For YAr−1 ,b;k with b ∈ {A1 , . . . , Aℓ } (covering all br,k and cr,s,k ), both Ar−1 and b are
partial sums of α. Since t ∈ Iu \ {Au } satises Au−1 < t < Au , the index t is never a
partial sum, so either t + 1 ≤ Ar−1 (both in M0,Ar−1 ), or Ar−1 + 1 ≤ t < t + 1 ≤ b (both
in the symmetric polynomial HAr−1 ,b;k ), or t ≥ b + 1 (neither appears). In all three cases
σt xes YAr−1 ,b;k .
QAr−1 q2 −1
• For dr = j=1
xj
(αr ≥ 2), t ̸= Ar−1 , so either both t, t + 1 ≤ Ar−1 or neither
appears. Thus σt xes dr .
Hence Bα ⊆ Q2 (n)Pα .
4.2. Spanning: Sα -reduction on Bn . Let f ∈ Q2 (n)Pα = Q2 (n)Bn ∩ Q2 (n)Sα . By Theorem 1.2, write uniquely
f = λan +

X

q
X

µa,b,k Ya,b;k

(λ, µa,b,k ∈ Fq ).

0≤a<b≤n k=0

Step 1 (Eliminating a ∈/ {A0 , . . . , Aℓ−1 }). Let a ∈ {1, . . . , n − 1} \ {A1 , . . . , Aℓ−1 }. Then there
is a unique block Iu with Au−1 + 1 ≤ a ≤ Au − 1, so both a and a + 1 lie in Iu and σa ∈ Sα . In
the expansion of f :
2
2 −1
• an and every Ya′ ,b′ ;k′ with a′ ≥ a + 1 have both xqa −1 and xqa+1
, hence are xed by σa ;
• every Ya′ ,b′ ;k′ with a′ < a has xa -exponent and xa+1 -exponent both at most q(q − 1) <
2 −1
;
q 2 − 1, so neither it nor its image under σa contains xqa+1
• every Ya,b;k (a < b ≤ n, 0 ≤ k ≤ q ) has xa -exponent q 2 − 1 and xa+1 -exponent at most
q(q − 1) < q 2 − 1.
Therefore, in σa (f )−f = 0, the subsum of monomials with xa+1 -exponent q 2 −1 and xa -exponent
strictly less than q 2 − 1 is exactly
q
n
X
X

µa,b,k σa (Ya,b;k ) = 0.

b=a+1 k=0

Since σa is invertible and Bn is linearly independent, µa,b,k = 0 for all b > a and all 0 ≤ k ≤ q .
Step 2 (Eliminating b ∈/ {A1 , . . . , Aℓ } except du ). The term λan is fully symmetric and
hence xed by every σt . Every remaining term in f has the form YAr−1 ,b;k with 1 ≤ r ≤ ℓ,
Ar−1 < b ≤ n, and 0 ≤ k ≤ q . Let t ∈ {1, . . . , n − 1} \ {A1 , . . . , Aℓ−1 }, and let Iu be the unique
block containing t and t + 1 (so Au−1 + 1 ≤ t ≤ Au − 1 and σt ∈ Sα ). For every remaining term
YAr−1 ,b;k :
• if b < t, neither xt nor xt+1 appears, so σt xes YAr−1 ,b;k ;
• if b > t and r ≤ u, then Ar−1 ≤ Au−1 < t < t + 1 ≤ b, so both xt and xt+1 lie in the
symmetric factor HAr−1 ,b;k , and σt xes YAr−1 ,b;k ;
• if b > t and r > u, then t < t + 1 ≤ Au ≤ Ar−1 , so both xt and xt+1 occur in the
saturated monomial M0,Ar−1 with equal exponent q 2 − 1, and σt xes YAr−1 ,b;k ;
• if b = t, then 1 ≤ r ≤ u (since Ar−1 < t < Au ), and YAr−1 ,t;k does not involve xt+1 .
Hence σt (f ) − f = 0 simplies to
q
u X
X


µAr−1 ,t,k σt (YAr−1 ,t;k ) − YAr−1 ,t;k = 0.

r=1 k=0

Observe that YAr−1 ,t;k is independent of xt precisely when t = Ar−1 + 1 and k = 0. Since r ≤ u
and Au−1 + 1 ≤ t ≤ Au − 1, this occurs if and only if
r = u,

t = Au−1 + 1,

αu ≥ 2,

k = 0,


10

LLUIS ERIKSSON

in which case YAu−1 ,Au−1 +1;0 = du . Let St denote the set of all remaining pairs (r, k) with
1 ≤ r ≤ u, 0 ≤ k ≤ q , and (r, t, k) ̸= (u, Au−1 + 1, 0). For every (r, k) ∈ St , the part
YAr−1 ,t;k xt >0 consisting of monomials with positive xt -exponent is nonzero (for t = Ar−1 + 1
; for t ≥ Ar−1 + 2 it contains a monomial with xq(q−1)
since
and k ≥ 1 it is M0,Ar−1 xk(q−1)
t
t
0 ≤ k ≤ q ). Extracting the monomials with positive xt+1 -exponent from σt (f ) − f = 0 gives
X


µAr−1 ,t,k σt YAr−1 ,t;k xt >0 = 0.

(r,k)∈St

Suppose for contradiction that some µAr−1 ,t,k ̸= 0 with (r, k) ∈ St , and let r be the smallest
such index.
• If r < u, then Ar−1 + 1 ≤ Ar ≤ Au−1 < t, so σt xes xAr−1 +1 . Every term with r′ > r
has xAr−1 +1 -exponent q 2 − 1, while every term with r′ = r has xAr−1 +1 -exponent at
most q(q − 1) < q 2 − 1. Restricting to xAr−1 +1 -exponent strictly less than q 2 − 1 isolates
index r, and the distinct values of k ∈ {0, . . . , q} yield distinct homogeneous degrees
Ar−1 (q 2 − 1) + [(t − Ar−1 − 1)q + k](q − 1). Thus µAr−1 ,t,k = 0 for all k .
• If r = u, no r′ > u exists, and the distinct values of k for (u, k) ∈ St again have distinct
homogeneous degrees, forcing µAu−1 ,t,k = 0 for all (u, k) ∈ St .
Hence every surviving term belongs to Bα , so Bα spans Q2 (n)Pα .
4.3. Disjointness, dimension, and Hilbert series (1). The elements of Bα are indexed by
pairwise distinct elements of Bn : an is distinct from all Ya,b;k ; br,k = YAr−1 ,n;k has b = n;
cr,s,k = YAr−1 ,As−1 ;k has b = As−1 < n; and when αu ≥ 2, du = YAu−1 ,Au−1 +1;0 has b =
Au−1 + 1 ∈
/ {A1 , . . . , Aℓ }. Counting them gives
dimFq Q2 (n)Pα = 1+ℓ(q +1)+

 


ℓ
ℓ+1
(q +1)+#{r : αr ≥ 2} = 1+
(q +1)+#{r : αr ≥ 2}.
2
2

Finally, evaluate (1) at m = 2 by enumerating the four types of weak compositions β ≤ α with
|β| ≤ 2:
2
(1) β = (0, . . . , 0): e(2, α, 0) = n(q 2 − 1) = deg(an ) and 0,2
= 1.
q,t
(2) β = er (1 ≤ r ≤ ℓ): Bi = 0 for i < r and Bi = 1 for i ≥ r, so e(2, α, er ) = Ar−1 (q 2 −
1) + (n − Ar−1 − 1)(q 2 − q), and from (2),

q
2
2
2
(1 − tq −1 )(1 − tq −q )
2
1 − tq −1 X k(q−1)
=
=
=
t
.
er , 1 q,t
1 − tq−1
(1 − tq−1 )(1 − tq2 −q )
k=0
 
P
Thus te(2,α,er ) er2,1 = qk=0 tdeg(br,k ) .


q,t

(3) β = er + es (1 ≤ r < s ≤ ℓ): Bi = 0 for i < r, Bi = 1 for r ≤ i < s, and Bi = 2 for i ≥ s
(where q 2 − q 2 = 0), so e(2, α, er + es ) = Ar−1 (q 2 − 1) + (As−1 − Ar−1 − 1)(q 2 − q), and
2
 2 
 2 
Pq
Pq
1−tq −1
k(q−1) . Thus te(2,α,er +es )
deg(cr,s,k ) .
=
=
t
q−1
k=0
k=0 t
er +es ,0 q,t =
er +es ,0 q,t
1−t
(4) β = 2er (1 ≤ r ≤ ℓ with αr ≥ 2): Bi = 0 for i < r and Bi = 2 for i ≥ r, so
e(2, α, 2er ) = Ar−1 (q 2 − 1) = deg(dr ) and 2e2r ,0
= 1.
q,t
Summing these four contributions equals
proof of Theorem 1.3.

P

g∈Bα t

deg(g) = Hilb Q (n)Pα , t . This completes the
2


□

5. Proof of Corollary 1.4
Setting α = (n) (ℓ = 1) in Theorem 1.3 gives:
• For n = 1: basis {b0 , . . . , bq , a1 } = {1, xq−1
}, giving the truncated
1 , . . . , x1
GL
(F
)
q+2
∼
q
1
polynomial ring Q2 (1)
= Fq [u]/(u ) (Gorenstein, with 1-dimensional socle
spanFq {a1 }).
(q+1)(q−1)


PARABOLIC INVARIANTS MODULO q2 -FROBENIUS POWERS

11

• For n ≥ 2: basis {1, b0 , . . . , bq , an } of dimension q + 3, where bk = Hn,k (x1 , . . . , xn ) has
degree (n − 1)q + k (q − 1) and an has degree n(q + 1)(q − 1) (the unique top degree
in Q2 (n)).

For n ≥ 2, every product an g (g ∈ minv ) has total degree exceeding n(q + 1)(q − 1) and hence
vanishes. For 0 ≤ i ≤ j ≤ q , the product bi bj lies in the homogeneous component of degree

deg(bi ) + deg(bj ) = 2(n − 1)q + i + j (q − 1),

and the identity 2(n − 1)q + 2 = n(q + 1) + (n − 2)(q − 1) gives the degree excess
(5)

deg(bi ) + deg(bj ) − deg(an )
= (n − 2)(q − 1) − 2 + i + j.
q−1

We analyze the four cases:
(1) n = 2 (all prime powers q = pe ). Here deg(bi ) + deg(bj ) = (2q + i + j)(q − 1) and
deg(a2 ) = (2q + 2)(q − 1).
• For i + j ≥ 3, deg(bi ) + deg(bj ) > deg(a2 ), so bi bj = 0.
• For (i, j) = (0, 1), deg(b0 ) + deg(b1 ) = (2q + 1)(q − 1) is not the degree of any basis
element of Q2 (2)GL2 (Fq ) (whose degrees are {0, q, q + 1, . . . , 2q, 2q + 2}(q − 1)), so
b0 b1 = 0.
Pq
(t1 +t2 )(q−1) (2q−t1 −t2 )(q−1)
• For (i, j) = (0, 0), in b20 =
x2
, a term survives
t1 ,t2 =0 x1
2
2
q
q
modulo (x1 , x2 ) i q − 1 ≤ t1 + t2 ≤ q + 1. The counts of pairs (t1 , t2 ) ∈ {0, . . . , q}2
with sum q − 1, q, q + 1 are q, q + 1, q respectively, which reduce modulo p to 0, 1, 0.
q(q−1)
Hence b20 = xq(q−1)
x2
= bq .
1
• For (i, j) = (0, 2), deg(b0 ) + deg(b2 ) = deg(a2 ), and [a2 ](b0 b2 ) counts (t1 , t2 ) with
0 ≤ t1 ≤ q , 2 ≤ t2 ≤ q , and t1 + t2 = q + 1. For each t2 ∈ {2, . . . , q}, t1 = q + 1 − t2 ∈
{1, . . . , q − 1} is valid, giving q − 1 ≡ −1 (mod p) pairs. Thus b0 b2 = −a2 .
• For (i, j) = (1, 1), deg(b1 ) + deg(b1 ) = deg(a2 ), and [a2 ](b21 ) counts (t1 , t2 ) ∈
{1, . . . , q}2 with t1 + t2 = q + 1, giving q ≡ 0 (mod p) pairs. Thus b21 = 0.
The socle Soc = {g ∈ minv : gminv = 0} is spanFq {b1 , a2 } of dimension 2 when q = 2,
and spanFq {a2 , b1 , b3 , . . . , bq } of dimension q ≥ 3 when q ≥ 3.
(2) (n, q) = (3, 2). By (5), deg(bi ) + deg(bj ) − deg(a3 ) = i + j − 1. Thus bi bj = 0 for
i + j ≥ 2; deg(b0 ) + deg(b0 ) = 8 is not a basis degree (the basis degrees are 0, 4, 5, 6, 9),
so b20 = 0; and [a3 ](b0 b1 ) counts
(i1 , i2 , i3 ) ∈ {0, 1, 2}3 with sum 4 and 3 − ir ∈ {0, 1, 2}

(i.e. ir ∈ {1, 2}), giving 31 = 3 ≡ 1 (mod 2), so b0 b1 = a3 . Here Soc = spanFq {b2 , a3 }
has dimension 2.
(3) (n, q) = (3, 3). By (5), deg(bi )+deg(bj )−deg(a3 ) = 2(i+j), so bi bj = 0 for i+j ≥ 1. For
(0, 0), [a3 ](b20 ) counts (i1 , i2 , i3 ) ∈ {1, 2, 3}3 with sum 6; shifting ar = ir − 1 ∈ {0, 1, 2}
with sum 3 yields 52 − 3 = 7 ≡ 1 (mod 3), so b20 = a3 . Here Soc = spanFq {b1 , b2 , b3 , a3 }
has dimension 4.
(4) Remaining cases (n ≥ 3). If (n − 2)(q − 1) > 2, then (5) is strictly positive for all 0 ≤
i ≤ j ≤ q , so bi bj = 0. The only remaining pair with n ≥ 3 is (n, q) = (4, 2), where (5)
equals i + j , so bi bj = 0 for i + j ≥ 1; for (0, 0), [a4 ](b20 ) counts (i1 , i2 , i3 , i4 ) ∈ {1, 2}4
with sum 6, giving 42 = 6 ≡ 0 (mod 2), so b20 = 0. Thus m2inv = 0 and Soc = minv has
dimension q + 2 ≥ 4.
Since a nite-dimensional graded-connected commutative Fq -algebra is a zero-dimensional local ring, it is Gorenstein if and only if its socle has Fq -dimension 1. The counts above show
dimFq Soc ≥ 2 for every n ≥ 2 and dimFq Soc = 1 for n = 1.
□

Remark 5.1. In Goyal [2, Section 4], the proof of Case 2 contains a minor notational typo

(j < r ≤ i in place of j ≤ Ar−1 < i), and in the illustrative example for (q, n, m, α) =
(3, 6, 2, (2, 1, 3)) the nal term of b3,1 is printed as x24 x66 rather than x24 x65 x66 (corresponding
to index tuple (i4 , i5 , i6 ) = (1, 3, 3), sum 7, degree 14). Neither aects the statement of the
conjecture resolved by Theorem 1.3.


12

LLUIS ERIKSSON
Appendix

A. Verification Artifacts and Lean 4.36.0 Declaration Inventory

The repository accompanies the unconditional analytical proofs above with three independent,
strictly separated verication layers.
A.1. Exact zero-oat Python verication. The scripts scripts/verify_zero_float.py
and tests/test_invariants.py are written using only exact integer and nite-eld arithmetic.
The syntactic audit scripts/check_ast_zero_float.py veries counts (0, 0, 0) across three
groups of Python AST checks: (1) oating-point or complex literals; (2) calls to float, complex,
or transcendental attributes (sqrt, log, exp, sin, cos), true-division nodes (/), and ** nodes
with negative literal exponents; and (3) imports from numpy, scipy, mpmath, cmath, decimal,
torch, or jax. All 7 pytest -W error tests pass:
• Theorem 1.1 identity and Tλ -invariance: veried for all 45 pairs (q, k) across q ∈
{2, 3, 4, 5, 7, 8, 9} (including non-prime F4 = F2 [u]/(u2 + u + 1), F8 = F2 [u]/(u3 + u + 1),
and F9 = F3 [u]/(u2 + 1)) and all λ ∈ Fq .
• Theorems 1.2 and 1.3 exact linear-algebra equality: in every homogeneous degree divisible
by q − 1, invariance of Bα , full rank of Bα , and the degree-by-degree nullity of the linear
system encoding Ti,j (λ) and within-block swaps over exact Fq conrm spanFq (Bα ) =
Q2 (n)Pα and agreement with (1) in all 20 cases covering all compositions α for (q, n) ∈
{(2, 1), (2, 2), (2, 3), (3, 1), (3, 2), (3, 3), (4, 1), (4, 2), (5, 1), (5, 2)}.
• Exact (q, t)-multinomial polynomial identity: veried in Z[t] across all 504 pairs (q, α)
with q ∈ {2, 3, 4, 5, 7, 8, 9, 11} and 1 ≤ |α| ≤ 6, together with the t = 1 dimension
formula.
• Corollary 1.4 multiplication table: veried for all 89 pairs (k1 , k2 ) with 0 ≤ k1 ≤ k2 ≤ q
across (q, n) ∈ {(2, 2), (2, 3), (2, 4), (3, 2), (3, 3), (4, 2), (4, 3), (5, 2)}.
A.2. High-precision mpmath check. The script scripts/hp_check.py evaluates the rational function (1) directlyP
at t ∈ {1/2, 1/3, 2/3, 3/5, 5/7} at 60-digit precision against the exact
Fraction evaluation of g∈Bα tdeg(g) across all 775 triples (q, α, t) with q ∈ {2, 3, 4, 5, 7} and
1 ≤ |α| ≤ 5, achieving maximum absolute error 6.223 × 10−61 .
A.3. Pure-Init Lean 4.36.0 formalization. The module lean/GoyalLRS.lean imports zero
external libraries (Pure-Init only), compiles with warningAsError = true via lake build,
passes independent kernel re-checking via leanchecker (fresh mode), and is audited by
lean/AuditAxioms.lean. Table 1 provides an inventory of all 42 audited declaration names
together with summarized mathematical scopes and reported axiom footprints (the full formal
theorem types and proof terms reside in lean/GoyalLRS.lean; every declaration uses a subset
of {propext, Classical.choice, Quot.sound}). Note explicitly that GoyalLRS.lean formalizes
the supporting arithmetic, degree, cardinality, symmetry-reduction, multiplication-threshold,
and nite kernel-checked polynomial-identity lemmas listed below; it does not formalize the full
group-theoretic invariant-ring quotient Q2 (n)Pα or the complete spanning proof of Theorem 1.2
in Lean.
References

[1] C. Drescher and A. V. Shepler, Invariants of polynomials mod Frobenius powers, J. Algebra 556 (2020),
908-935, MR4088444.
[2] P. Goyal, Invariant theory of nite general linear groups modulo Frobenius powers, Comm. Algebra 46 (2018),
no. 10, 4511-4529, arXiv:1701.06329.
[3] L. M. Ha, N. D. H. Hai, and N. V. Nghia, A proof of the Lewis, Reiner and Stanton conjecture for the Borel
subgroup, Trans. Amer. Math. Soc. (2024), arXiv:2407.14339.
[4] L. M. Ha, N. D. H. Hai, and N. V. Nghia, On modular invariants of truncated polynomial rings in low ranks,
J. Algebra (2025), arXiv:2408.16250.
[5] L. M. Ha, N. D. H. Hai, and N. V. Nghia, On modular invariants of the truncated polynomial ring in rank
four, preprint (2025), arXiv:2510.11464.
[6] J. B. Lewis, V. Reiner, and D. Stanton, Invariants of GLn (Fq ) in polynomials modulo Frobenius powers, Proc.
Roy. Soc. Edinburgh Sect. A 147 (2017), no. 4, 831-873, arXiv:1403.6521.
[7] V. Reiner and D. Stanton, (q, t)-analogues and GLn (Fq ), J. Algebraic Combin. 31 (2010), no. 3, 411-454.


PARABOLIC INVARIANTS MODULO q2 -FROBENIUS POWERS

13

Inventory of all 42 audited declarations in lean/GoyalLRS.lean
(Lean 4.36.0, Pure-Init), with summarized mathematical scopes and reported
axiom footprints.

Table

1.

Declaration

Summarized scope

Axioms

thm_q2_sub_1_fact
thm_q_mul_sub_1_lt_q2_sub_1
thm_step4_exp_bound
thm_step5_exp_bound
thm_base_exp_eq
thm_pow_mono_lt
thm_base_digit_bound
thm_step7_x_exp_bound
thm_two_var_deg_match
thm_two_var_trunc_bound
thm_two_var_boundary_eq
thm_n_geom_sum_deg
thm_n2_k_overlap_deg
thm_H_inner_range
thm_degA_eq_expLRS
expLRS_tail_B2
expLRS_tail_B1
thm_degB_eq_expLRS
thm_degC_eq_expLRS
thm_degD_eq_expLRS
dvd_two_mul_succ
thm_countPairs_eq_choose2
thm_dimBorel_card
countGe2_replicate_one
thm_dimParabolic_eq_Borel_of_all_ones
thm_dimParabolic_gl_one
thm_dimParabolic_gl_ge2
mem_partialSumsFrom_ge
thm_perm_kills_non_partial_sum
thm_perm_b_survival
thm_d_disjoint_from_bc
thm_gl_mul_threshold
thm_gl_b0_sq_q_eq_2_n_4
thm_gl_b0_sq_q_eq_3_n_3
thm_gl_b0_b1_q_eq_2_n_3
thm_gl_n2_b0_b2_coeff
thm_h2k_identity_check_q2
thm_h2k_identity_check_q3
thm_h2k_identity_check_q4
thm_h2k_invariant_check_q2
thm_h2k_invariant_check_q3
thm_h2k_invariant_check_q4

∀q ≥ 1, q 2 − 1 = (q + 1)(q − 1)
∀q ≥ 2, q(q − 1) < q 2 − 1
∀q ≥ 2, q(q − 1) + 1 < q 2
∀q ≥ 1, q(q − 1) + (q − 1) = q 2 − 1
∀1 ≤ b ≤ q , (b − 1)q + (q − b) = b(q − 1)
∀p ≥ 2, u < e, pu ≤ pe−1
∀p ≥ 2, e ≥ 1, u < e, pe ≥ 3, pu < pe − 1
∀q ≥ 2, s < q , q(q − 1) + s < q 2
∀t ≤ r ≤ q , degree match for H2,k
∀q ≥ 2, u + 2 ≤ k, (q + k − u)(q − 1) ≥ q 2
∀q, k ≥ 1, (q + k − (k − 1))(q − 1) = q 2 − 1
∀q ≥ 1, a, b, k, degree rewrite of Ya,b;k
∀a < b (b < P
n in Q2 (n)), deg(Y
Pa,b;q ) = deg(Ya,b+1;0 )
∀r ≥ 3, q, k, iw ≤ (r − 2)q ,
iw + q ≤ (r − 1)q + k
∀q, α, deg(an ) = e(2, α, 0)
∀q, α, tail contribution is 0 for B = 2
∀q, α, tail contribution for B = 1
∀q, α, 1 ≤ r ≤ ℓ, 0 ≤ k ≤ q (αr ≥ 1), deg(br,k ) = e(2, α, er ) + k(q − 1)
∀q, α, 1 ≤ r < s ≤ ℓ, 0 ≤ k ≤ q (αr ≥ 1), deg(cr,s,k ) = e(2, α, er + es ) + k(q − 1)
∀q, α, 1 ≤ r ≤ ℓ (αr ≥ 2 for dr ), deg(dr ) = e(2, α, 2er )
∀k, 2 | k(k + 1)

∀n, #{(a, b) : 0 ≤ a < b ≤ n} = n+1
2

∀n, q , |Bn | = 1 + n+1
(q
+
1)
2
∀n, #{a ∈ 1n : a ≥ 2} = 0
∀n, q , |B(1n ) | = |Bn |
∀q , |B(1) | = q + 2
∀n ≥ 2, q , |B(n) | = q + 3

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
propext
propext
propext
propext, Quot.sound
propext, Quot.sound
propext
propext
propext, Quot.sound
propext, Quot.sound
propext
propext
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Quot.sound
propext, Classical.choice, Quot.sound

Lower bound for partial sums
Step 1 non-partial-sum exclusion
Step 2 exact survival i for du
Disjointness of du from br,k , cr,s,k
∀n, q ≥ 2, n(q + 1) < 2(n − 1)q ⇐⇒ 2 < (n − 2)(q − 1)
4
mod 2 = 0 (decide)
2 
( 52 − 3) mod 3 = 1 (decide)
3
mod 2 = 1 (decide)
1
∀q ≥ 1, (q − 1) + 1 = q
Thm. 1.1 identity, q = 2 (decide)
Thm. 1.1 identity, q = 3 (decide)
Thm. 1.1 identity, q = 4 (decide)
T -invariance of H2,k , q = 2 (decide)
T -invariance of H2,k , q = 3 (decide)
T -invariance of H2,k , q = 4 (decide)

Email address : research@airr.science

none
none
none

propext

none
none
none
none
none
none
