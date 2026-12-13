# A dimension-independent capacity bound for amplified determinants of Hermitian matrix tuples

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4E4SJ328XF98BSCJ/](https://airr.science/papers/ARR-2026-4E4SJ328XF98BSCJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4E4SJ328XF98BSCJ/ARR-2026-4E4SJ328XF98BSCJ-v1.pdf](https://airr.science/papers/ARR-2026-4E4SJ328XF98BSCJ/ARR-2026-4E4SJ328XF98BSCJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4E4SJ328XF98BSCJ` (`v1`) · **Date:** `2026-10-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Matrix analysis, Operator theory, Probability theory
- **Keywords:** amplified determinant, operator capacity, free probability, semicircular operators, finite auxiliary witnesses
- **AIRR-RATING-1.4 Screening:** 4.62/10 (5★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24655220](https://doi.org/10.5281/zenodo.24655220) · **ARK:** [ark:/77985/a1arr20264e4sj328xf98bscj.v1](https://n2t.net/ark:/77985/a1arr20264e4sj328xf98bscj.v1)

## How to Cite

> Lluis Eriksson (2026). A dimension-independent capacity bound for amplified determinants of Hermitian matrix tuples. AIRR.SCIENCE, ARR-2026-4E4SJ328XF98BSCJ (v1). https://airr.science/papers/ARR-2026-4E4SJ328XF98BSCJ/ https://doi.org/10.5281/zenodo.24655220

```bibtex
@article{arr_2026_4e4sj328xf98bscj,
  author  = {Lluis Eriksson},
  title   = {{A dimension-independent capacity bound for amplified determinants of Hermitian matrix tuples}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4E4SJ328XF98BSCJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-4E4SJ328XF98BSCJ/},
  doi     = {10.5281/zenodo.24655220},
}
```

## Abstract

For a matrix tuple, we maximize the geometric mean of the squared singular values of its linear pencil over auxiliary matrices with unit normalized Hilbert-Schmidt energy, allowing arbitrary auxiliary size. We compare this regularized optimum with an optimization of Gurvits capacity over coefficient covariance matrices. The capacity optimization is an upper bound for every tuple. If the coefficients are Hermitian and their real span contains a positive definite matrix, it also bounds the optimum from below up to the universal factor e. The lower bound combines the established Mai-Speicher free determinant formula with finite-dimensional regularization. An imaginary shift is represented inside the original coefficient tuple, and its energy cost is computed exactly. Real covariance suffices for the capacity optimum, giving normal auxiliary witnesses without size doubling. A separate dilation transfers general bounded moment approximants to feasible witnesses. Only convergence of a bounded, regularized logarithm is needed; convergence of unregularized Gaussian log determinants is not asserted. The result gives finite witnesses approaching the bound, without a quantitative dimension estimate. We state separately the unresolved extension to arbitrary matrix tuples and the question of an effective construction.

## Full Text

A dimension-independent capacity bound for amplified
determinants
of Hermitian matrix tuples
Lluis Eriksson
Independent researcher, Sweden
16 October 2026 — research draft, not peer reviewed
Abstract
F or a matrix tuple, we maximize the geometric mean of the squared singular values of
its linear pencil over auxiliary matrices with unit normalized Hilbert–Schmidt energy , al-
lowing arbitrary auxiliary size. W e compare this regularized optimum with an optimization
of Gurvits capacity over coeﬀicient covariance matrices. The capacity optimization is an
upper bound for every tuple. If the coeﬀicients are Hermitian and their real span contains
a positive definite matrix, it also bounds the optimum from below up to the universal fac-
tor e. The lower bound combines the established Mai–Speicher free determinant formula
with finite-dimensional regularization. An imaginary shift is represented inside the origi-
nal coeﬀicient tuple, and its energy cost is computed exactly . Real covariance suﬀices for
the capacity optimum, giving normal auxiliary witnesses without size doubling. A separate
dilation transfers general bounded moment approximants to feasible witnesses. Only conver-
gence of a bounded, regularized logarithm is needed; convergence of unregularized Gaussian
log determinants is not asserted. The result gives finite witnesses approaching the bound,
without a quantitative dimension estimate. W e state separately the unresolved extension to
arbitrary matrix tuples and the question of an effective construction.
1 The question and the precise scope
W riteτm = Tr /m. F or A = ( A1, . . . , As) 2 Md(C)s, define
Fm(A) = max∑
i τm(YiY ∗
i )=1


det
 X
i
Ai 
 Yi
!


2/(dm)
, (1)
F∞(A) = sup
m≥1
Fm(A). (2)
The coeﬀicient presentation and its Euclidean energy are part of the problem; replacing a tuple
by an arbitrary basis of the same span need not preserve this objective. The variables Yi may
be complex and need not be Hermitian.
F or a positive semidefinite s  s matrix Q of trace one, set
ΦQ(X) =
X
i,j
QijAiXA∗
j , (3)
cap(Φ) = inf
X>0
det X=1
det Φ(X), C(A) = max
Q≥0
TrQ=1
cap(ΦQ)1/d. (4)
Here capacity is the determinant invariant of a completely positive map, not quantum commu-
nication capacity . If Q = LL∗ and Bj = P
i LijAi, then ΦQ(X) = P
j BjXB∗
j , so the map is
completely positive even when Q is singular.
1

Theorem 1. F or every complex matrix tuple, F∞(A)  C(A). If each Ai = A∗
i and
X
i
biAi = D > 0 for some b 2 Rs,
then
C(A)
e  F ∞(A)  C (A). (5)
In the latter case C(A) > 0. F or every η > 0 there is a finite auxiliary size and a feasible tuple
whose objective is at least (1  η)C(A)/e.
Thus the logarithmic optimum is determined within one nat:
log C(A)   log F∞(A)   log C(A) + 1 .
The factor does not depend on d, s, or the coeﬀicients within the stated class. The witness size
can depend on all of them and on η. W e do not claim that e is optimal, that the covariance
optimization is exact, or that the proof yields a polynomial-time algorithm.
Earlier work on the same objective gives sharp special-family values and noise laws [ 4, 5].
In particular, the comparison in [ 5] is uniform over positive reweightings of a fixed pencil, with
constants depending on that pencil. The present comparison uses a different reference quantity
and a universal factor, under an additional Hermitian positivity hypothesis. The free determi-
nant identity used below is a theorem of Mai and Speicher [ 1]; the proposed contribution here
is its transfer to energy-constrained finite witnesses by a perturbation that stays in the given
tuple.
2 The capacity upper bound
The maximum in (4) exists. F or fixed X > 0, the function Q 7! det ΦQ(X)1/d is continuous and
nonnegative. Its infimum over det X = 1 is upper semicontinuous, so it attains a maximum on
the compact set of density matrices. It is finite since X = Id gives a finite upper bound. The
same observation and concavity of the determinant root show that this capacity root is concave
in Q. This does not justify interchanging the maximum and infimum in ( 4).
Proposition 2. Every feasible tuple Y in (1), with Qij = τm(YiY ∗
j ), satisfies


det
 X
i
Ai 
 Yi
!


2/(dm)
 cap(ΦQ)1/d.
Proof. The matrix Q is positive semidefinite and has trace one. Put H = P
i Ai 
 Yi. If
H is singular, the conclusion is immediate. Otherwise fix X > 0 with det X = 1 and put
M = H(X 
 Im)H∗ > 0. The normalized partial trace E = id Md 
τm gives E(M) = Φ Q(X).
A veraging conjugates of M by a unitary error basis on the auxiliary factor gives E(M) 
 Im.
Concavity and unitary invariance of log det therefore give
1
dm log det M  1
d log det E(M).
Since det M = jdet Hj2, exponentiation and the infimum over X prove the assertion.
Lemma 3 (Real covariance suﬀices) . If al l Ai are Hermitian, the maximum in (4) has a real
symmetric maximizer.
Proof. The Hilbert–Schmidt adjoint satisfies Φ∗
Q = Φ Q. Capacity is invariant under this adjoint;
see [1], immediately after Theorem 1.2. Consequently f(Q) = cap(Φ Q)1/d satisfies f(Q) = f(Q).
The matrix QR = ( Q+Q)/2 is real symmetric, positive semidefinite, and of trace one. Concavity
of f gives f(QR)  f(Q).
2

3 An exact finite-dimensional regularization
W e first assume that the positive direction is Id:
Ai = A∗
i ,
X
i
biAi = Id, b i 2 R. (6)
F or arbitraryYi 2 MN (C) and ε > 0, define
HN =
X
i
Ai 
 Yi, EN =
X
i
τN (YiY ∗
i ), (7)
Zi =
0 Yi
Y ∗
i 0

+ iεbiI2N , bZi = Zip
EN + ε2kbk2
2
. (8)
Lemma 4 (Finite witness identity). The tuple bZ is feasible at auxiliary size 2N, and its objective
equals


det
 X
i
Ai 
 bZi
!


1/(dN)
=
exp
 1
dN Tr log(H∗
N HN + ε2IdN )

EN + ε2kbk2
2
. (9)
Proof. The first summand in Zi is Hermitian. As bi is real, multiplication by its adjoint cancels
the two cross terms, giving
τ2N (ZiZ∗
i ) = τN (YiY ∗
i ) + ε2b2
i .
After permuting tensor factors, ( 6) gives
X
i
Ai 
 Zi '
 0 HN
H∗
N 0

+ iεI2dN .
The Hermitian block matrix has eigenvalues sj(HN ), including zeros. Hence


det
 X
i
Ai 
 Zi
!


=
dNY
j=1

sj(HN )2 + ε2
= det( H∗
N HN + ε2I).
Dividing every Zi by the square root of its total energy divides the objective by that energy .
This proves (9).
The shift has no uncharged coeﬀicient: its cost is exactly ε2kbk2
2. The construction also
changes the auxiliary size from N to 2N, which is permitted by the supremum in F∞.
If each Yi = Y ∗
i , doubling is unnecessary . In that case HN = H∗
N , and the normal matrices
Wi = Yi + iεbiINp
EN + ε2kbk2
2
(10)
are feasible and have the same right-hand side of ( 9), now as the objective at size N. This
follows directly from jdet(HN + iεI)j2 = det( H2
N + ε2I) and cancellation of the energy cross
terms. The dilation above remains useful for non-Hermitian Yi.
Proposition 5 (T ransfer from bounded moment approximants) . Assume (6). Let y1, . . . , ys
belong to a tracial von Neumann algebra (M, τ) with P
i τ(yiy∗
i ) = 1 . Suppose tuples Y (N)
converge to y in joint normalized -moments and satisfy supN,i kY (N)
i k < 1. Put
H =
X
i
Ai 
 yi, τ d = Tr /d 
 τ, ∆(H) = exp

τd(log jHj)

,
where the last expression is defined by decreasing positive regularization and may be zero. Then
F∞(A)  ∆(H)2.
3

Proof. Fix ε > 0. The matrices H∗
N HN have uniformly bounded spectra, and their normalized
moments converge to those of H∗H. Polynomial approximation to the continuous function
t 7! log(t + ε2) on a common compact interval gives
lim
N→∞
1
dN Tr log(H∗
N HN + ε2I) = τd

log(H∗H + ε2I)

.
Also EN ! 1. Lemma 4 therefore implies
F∞(A)  expfτd(log(H∗H + ε2I))g
1 + ε2kbk2
2
.
Letting ε # 0 yields the result, including when ∆(H) = 0 . The order of limits is fixed: first
N ! 1 for fixed ε, then ε # 0. No claim about det HN is used.
4 Proof of the universal factor in the stated class
W e use two established inputs. First, for free standard semicircular variables sj and arbitrary
fixed matrices Bj 2 Md(C), the Mai–Speicher formula gives
∆
0
@X
j
Bj 
 sj
1
A
2
= e−1 cap
0
@X 7!
X
j
BjXB∗
j
1
A
1/d
. (11)
This is [ 1, Theorem 1.2]. The identity and its constant are prior results.
Second, independent GUE matrices with normalized second moment converging to one have
realizations converging jointly in -moments to free standard semicircular variables, with uni-
formly bounded operator norms. These standard Gaussian approximation facts follow from
Gaussian asymptotic freeness and norm convergence; see [ 2, 3]. Only bounded norms and mo-
ment convergence are needed here.
Proof of Theorem 1. The upper bound was proved in Proposition 2. Under ( 6), Lemma 3 per-
mits us to choose a real maximizing Q  0 of trace one and factor Q = LLT with L real.
Set
yi =
X
j
Lijsj, B j =
X
i
LijAi.
Since τ(sjsk) = δjk, the energy of y is TrQ = 1 . T aking the same real linear combinations
of GUE approximants supplies Hermitian bounded moment approximants. The regularized
convergence argument in Proposition 5, using ( 10), and ( 11) imply
F∞(A)  ∆
 X
i
Ai 
 yi
!2
= e−1 cap(ΦQ)1/d.
Since Q is maximizing, this proves the bound when Id is in the real span, with normal auxiliary
witnesses and no doubling of the Gaussian approximation size.
F or the general hypothesis, let S = D−1/2 and eAi = SAiS. Then the eAi are Hermitian andP
i bi eAi = Id. Direct determinant scaling gives
Fm( eA) = det( D)−2/dFm(A), cap(eΦQ) = det( D)−2 cap(ΦQ). (12)
F or the second identity ,eΦQ(X) = SΦQ(SXS )S. As X runs through positive matrices of deter-
minant one, SXS runs through positive matrices of determinant det(D)−1; homogeneity of ΦQ
gives the stated factor. Thus both sides of ( 5) scale identically .
Finally , the scalar tuple Yi = bi/kbk2 has invertible pencil D/kbk2, so F1(A) > 0. Finite
witnesses arbitrarily near the asserted lower bound follow from the definition of the supremum,
or directly by first fixing a small ε in (9) and then taking a suﬀiciently large N.
4

5 Examples and checks on the scope
5.1 A single positive definite coeﬀicient
F ors = 1 and A1 = D > 0, direct separation of determinants and the arithmetic–geometric
mean inequality give
Fm(A) = F∞(A) = C(A) = det( D)2/d.
Equality is obtained with a unitary Y1. Thus the factor e is not an equality statement for every
tuple. Even in this case, the semicircular construction alone has limiting value C(A)/e.
5.2 Orthogonal projections
Let Ai = Pi be mutually orthogonal nonzero projections summing to Id, of ranks ri, and write
wi = ri/d. The pencil is block diagonal, and for ei = τm(YiY ∗
i ),


det
 X
i
Pi 
 Yi
!


2/(dm)

Y
i
ewi
i 
Y
i
wwi
i .
The choice Yi = pwiIm attains this value. Also ΦQ(Id) = P
i QiiPi, so C(A)  maxQ
Q
i Qwi
ii =Q
i wwi
i . The upper bound already proved shows
Fm(A) = F∞(A) = C(A) =
Y
i
wwi
i .
This example checks the coeﬀicient energy and normalized exponents.
5.3 A noncommuting family with a small positive direction
In dimension three take
A0 = δI3, A 1 = i(E12  E21)p
2 , A 2 = i(E23  E32)p
2 , A 3 = i(E31  E13)p
2 , δ > 0.
These are Hermitian, and ( 6) holds with b = ( δ−1, 0, 0, 0). The main theorem applies for every
positive δ, with the same factor e. The finite construction, however, pays ε2/δ2. It does not
supply a witness size uniform as δ # 0, nor does it prove a statement for the limiting traceless
tuple by simply setting δ = 0 .
More generally , the hypothesis cannot be replaced in this proof by an arbitrary change of
basis to a Hermitian spanning family: that change can alter the coeﬀicient energy . Hermiticity
is used to obtain the lower-left block H∗
N ; the positive direction is used to create an imaginary
scalar shift after congruence.
6 What this step establishes and what remains
Lemma 4 is an exact finite identity . Proposition 5 supplies a bridge from bounded moment
approximants to feasible witnesses. Combined with the existing free capacity formula, it gives a
universal approximation factor in the class of Theorem 1. It does not establish convergence of
centered Gaussian log determinants, a separate issue discussed in [ 1]. It also does not identify
optimal finite witnesses.
The next mathematical targets are:
1. Determine whether C(A)/e  F ∞(A) holds for arbitrary complex tuples, or find a coun-
terexample. The in-span Hermitian shift used here is unavailable in general.
5

2. Give quantitative auxiliary-size and computational bounds, with explicit dependence on
conditioning and target error.
3. Determine the optimal comparison constant and a concrete operational consequence for
the channel-testing model of [ 4].
The general extension is a research question, not a theorem of this manuscript. Claims about
practical importance require progress on these questions or another independently useful appli-
cation.
V erification and provenance. The accompanying executable checks the finite dilation iden-
tity and its energy normalization in exact arithmetic, and also checks the direct Hermitian
construction, adjoint covariance identity , and congruence scaling numerically . Such checks
test implementation and normalization; they do not replace the proof or certify novelty . The
manuscript was developed with assistance from OpenAI Codex. A GPT-6 Astra review with
shared development context suggested the real-covariance simplification; it is not a blind inde-
pendent review. The manuscript has not undergone human peer review or formal proof verifi-
cation. The imported free determinant formula and Gaussian approximation facts are explicitly
attributed.
References
[1] T. Mai and R. Speicher, F uglede–Kadison determinants of matrix-valued semicircular ele-
ments and capacity estimates , arXiv:2406.15922. https://arxiv.org/abs/2406.15922.
[2] D. V oiculescu,Limit laws for random matrices and free products , Inventiones Mathematicae
104 (1991), 201–220. https://doi.org/10.1007/BF01245072.
[3] U. Haagerup and S. Thorbjørnsen, A new application of random matrices: Ext(C∗
red(F2)) is
not a group , arXiv:math/0212265. https://arxiv.org/abs/math/0212265.
[4] L. Eriksson, Sharp determinant bounds for amplified antisymmetric channels and a noise law
for noncommutative rank, AIRR working paper ARR-2026-6FWR12DH3F8QBA5C, version
1 (2026). https://airr.science/papers/ARR-2026-6FWR12DH3F8QBA5C/versions/v1/ .
[5] L. Eriksson, Uniform tropical bounds for amplified determinants: finite phase witnesses and
multiscale quantum noise , AIRR working paper ARR-2026-4C11Z7N0BX8VP8P2, version 1
(2026). https://airr.science/papers/ARR-2026-4C11Z7N0BX8VP8P2/versions/v1/ .
6
