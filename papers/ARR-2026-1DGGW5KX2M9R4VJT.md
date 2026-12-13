# A universal capacity bound for amplified determinants and polynomial witnesses in the Hermitian case

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1DGGW5KX2M9R4VJT/](https://airr.science/papers/ARR-2026-1DGGW5KX2M9R4VJT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1DGGW5KX2M9R4VJT/ARR-2026-1DGGW5KX2M9R4VJT-v1.pdf](https://airr.science/papers/ARR-2026-1DGGW5KX2M9R4VJT/ARR-2026-1DGGW5KX2M9R4VJT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1DGGW5KX2M9R4VJT` (`v1`) · **Date:** `2026-10-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Matrix analysis, Operator theory, Probability theory
- **Keywords:** amplified determinant, operator capacity, free probability, Ginibre matrices, polynomial auxiliary witnesses
- **AIRR-RATING-1.4 Screening:** 5.24/10 (5★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24655175](https://doi.org/10.5281/zenodo.24655175) · **ARK:** [ark:/77985/a1arr20261dggw5kx2m9r4vjt.v1](https://n2t.net/ark:/77985/a1arr20261dggw5kx2m9r4vjt.v1)

## How to Cite

> Lluis Eriksson (2026). A universal capacity bound for amplified determinants and polynomial witnesses in the Hermitian case. AIRR.SCIENCE, ARR-2026-1DGGW5KX2M9R4VJT (v1). https://airr.science/papers/ARR-2026-1DGGW5KX2M9R4VJT/ https://doi.org/10.5281/zenodo.24655175

```bibtex
@article{arr_2026_1dggw5kx2m9r4vjt,
  author  = {Lluis Eriksson},
  title   = {{A universal capacity bound for amplified determinants and polynomial witnesses in the Hermitian case}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1DGGW5KX2M9R4VJT (v1)},
  url     = {https://airr.science/papers/ARR-2026-1DGGW5KX2M9R4VJT/},
  doi     = {10.5281/zenodo.24655175},
}
```

## Abstract

For an arbitrary finite tuple of complex square matrices, we maximize the geometric mean of the squared singular values of its linear pencil over auxiliary matrices with unit normalized Hilbert-Schmidt energy and unrestricted size. We prove that this optimum lies between C/e and C, where C is the maximum, over coefficient covariances, of the dimension-normalized operator capacity. No Hermitian or positive-span assumption is imposed on this comparison. An invertible finite evaluation supplies a perturbation inside the original matrix space, subharmonicity selects its phase, and quantitative resolvent comparison, algebraic spectral regularity and Han’s least-singular-value theorem control the entire logarithmic tail. This transfers the Mai–Speicher free determinant formula to feasible finite witnesses. Separately, for Hermitian coefficients whose real span contains the identity, we give an explicit polynomial auxiliary-size bound and a Gaussian sampling guarantee. We do not assert an optimal constant or a general polynomial-time witness algorithm.

## Full Text

A universal capacity bound for amplified determinants
and polynomial witnesses in the Hermitian case
Lluis Eriksson
Independent researcher, Sweden
17 October 2026 — research draft, not peer reviewed
Abstract
F or an arbitrary finite tuple of complex square matrices, we maximize the geometric mean
of the squared singular values of its linear pencil over auxiliary matrices with unit normalized
Hilbert–Schmidt energy and unrestricted size. W e prove that this optimum lies between C/e
and C, where C is the maximum, over coeﬀicient covariances, of the dimension-normalized
operator capacity . No Hermitian or positive-span assumption is imposed on this compari-
son. An invertible finite evaluation supplies a perturbation inside the original matrix space,
subharmonicity selects its phase, and quantitative resolvent comparison, algebraic spectral
regularity and Han’s least-singular-value theorem control the entire logarithmic tail. This
transfers the Mai–Speicher free determinant formula to feasible finite witnesses. Separately ,
for Hermitian coeﬀicients whose real span contains the identity , we give an explicit polyno-
mial auxiliary-size bound and a Gaussian sampling guarantee. W e do not assert an optimal
constant or a general polynomial-time witness algorithm.
1 Statement and contribution
W riteτn = Tr /n. F or A = ( A1, . . . , As) 2 Md(C)s, put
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
The tuple presentation and its Euclidean energy are part of the data. F or Q  0 with TrQ = 1 ,
define
ΦQ(X) =
X
i,j
QijAiXA∗
j , (3)
cap(Φ) = inf
X>0, det X=1
det Φ(X), C(A) = max
Q≥0, TrQ=1
cap(ΦQ)1/d. (4)
Capacity is the invariant of a completely positive map, not a communication rate. If Q = LL∗,
then Bj = P
i LijAi are Kraus matrices for ΦQ.
Theorem 1 (Universal comparison). F or every complex square matrix tuple,
e−1C(A)  F∞(A)  C(A). (5)
F or every density matrix Q and every θ > 0 there are a finite m and a feasible tuple whose
objective is at least e−1−θ cap(ΦQ)1/d. The result includes tuples with no invertible scalar linear
combination.
1

The prior working paper [1] proved this comparison for Hermitian coeﬀicients with a positive
definite real linear combination. Theorem 1 removes both restrictions. The factor e−1 and the
free determinant identity are due to Mai and Speicher [ 3]. The contribution is their transfer to
feasible finite matrices in the unrestricted class; no new capacity identity or sharpness claim is
made.
F or the quantitative result suppose
Ai = A∗
i ,
X
i
biAi = Id, b 2 Rs, a 2 =
X
i
kAik2 , β = kbk2 . (6)
The norms in a are operator norms, and aβ  1.
Theorem 2 (Polynomial auxiliary size) . Under (6), for 0 < θ  1, every integer
m  max

2,

4d(aβ)4θ−3	
(7)
satisfies Fm(A)  e−1−θC(A). Witnesses can be chosen with every auxiliary matrix normal.
Section 5 gives a sharper covariance-dependent bound and a sampling probability.
This improves the very large finite-quotient construction in the unpublished intermediate
note [ 2], at the cost of dependence on d and a probabilistic existence argument. The general
complex theorem is qualitative in auxiliary size. Neither theorem establishes finite-bit complexity
or eﬀicient covariance optimization.
2 Capacity and the free comparison value
The capacity root is an infimum of continuous functions of Q, hence upper semicontinuous, so
the maximum in ( 4) exists on the compact density-matrix set. It is finite by taking X = Id. It
is concave: each det ΦQ(X)1/d is concave, and an infimum preserves concavity .
Proposition 3 (Upper bound) . F or a feasible tuple Y and Qij = τm(YiY ∗
j ), its objective is at
most cap(ΦQ)1/d.
Proof. Q is a positive Gram matrix of trace one. Put H = P
i Ai 
 Yi. If H is singular the
assertion is immediate. Otherwise, for X > 0 with det X = 1 , let M = H(X 
 Im)H∗ > 0. Its
normalized partial trace is ΦQ(X). Concavity of log det applied to auxiliary unitary averaging
gives
1
dm log det M  1
d log det ΦQ(X).
Use det M = jdet Hj2 and take the infimum over X.
W e separate three established inputs from the finite transfer below.
1. Mai–Speicher [3, Theorem 1.2] prove, for arbitrary complex Bj and free standard semicir-
cular variables sj,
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
. (8)
Here ∆(T) = exp( τ log jTj) uses normalized trace. The same identity holds for free stan-
dard circular variables cj: write cj = ( sj + itj)/
p
2 and use the doubled coeﬀicient list
Bj/
p
2, iBj/
p
2.
2

2. Positive operator capacity is equivalent to full noncommutative rank, hence an invertible
finite matrix evaluation [ 4]. Thus, if some ΦQ has positive capacity , there exist k and
Ti 2 Mk(C) such that
B =
X
i
Ai 
 Ti is invertible. (9)
Only existence is used, not a bound on k or the conditioning of B.
3. F uglede–Kadison determinants are multiplicative and z 7! log ∆(T  zI) is subharmonic
for bounded T in a finite tracial von Neumann algebra [ 8]. F actoring out an invertible
deterministic B gives subharmonicity of z 7! log ∆(H + zB).
W eak convergence of singular-value distributions does not justify integrating log t. The next
lemma supplies the additional control needed for our perturbation.
3 Aﬀine Ginibre pencils and the logarithmic tail
Fix D, R1, . . . , Rr 2 Mq(C), with D invertible. Let G(N)
j be independent complex Ginibre
matrices, with entry variance 1/N, and let cj be free standard circular variables. Set
PN = D 
 IN +
X
j
Rj 
 G(N)
j , P = D 
 1 +
X
j
Rj 
 cj.
Lemma 4 (Aﬀine determinant convergence). If ∆(P) > 0, then
1
qN log jdet PN j ! log ∆(P) in probability. (10)
Proof. W e give the tail argument explicitly .
Least singular value. Multiplication by D−1 
 IN reduces to Han [ 5, Theorem 1.5]. There is
a fixed b > 0 with
Pfsmin(PN ) < N −bg ! 0. (11)
Absorb fixed multiplicative constants by increasing b. The invertibility of D is essential to this
use of Han’s theorem.
F ree spectral regularity.Hermitize as
XN =
 0 PN
P∗
N 0

, X =
0 P
P∗ 0

.
X is a selfadjoint matrix polynomial in semicircular variables. Its scalar Cauchy transform is
algebraic by Shlyakhtenko–Skoufranis [ 7, Theorems 1.1 and 5.4]. Since ∆(P) > 0, its spectral
law has no atom at zero. The local Puiseux expansion gives constants C > 0 and 0 < α < 1
such that the singular-value law ν of P satisfies
ν([0, t])  Ctα (0 < t  1). (12)
If zero is outside the support this is immediate. Otherwise the integrable density branches have
Puiseux exponents greater than 1; integrate and, if necessary , reduce the positive exponent.
No exponent uniform over all pencils is asserted.
Comparison at a shrinking scale. F or the selfadjoint Gaussian series XN , its variance norm
σ2 =


E(XN  EXN )2

 is bounded, and its entry covariance norm v2 is O(N−1). Before
hermitization the latter covariance is, up to permutation,
N−1
0
@X
j
vec(Rj) vec(Rj)∗
1
A
 IN2 .
3

Hermitization increases this norm by at most two. The variance norm is bounded by the sumsPRjR∗
j and PR∗
j Rj.
The free counterpart in Bandeira–Boedihardjo–van Handel [ 6, Theorem 2.8] has the same
scalar law as X. Indeed its covariance, restricted to M2q 
 IN , acts by
η
U V
W Z

=
P
j RjZR∗
j 0
0 P
j R∗
j URj

, (13)
the circular hermitization covariance. The deterministic mean is also in this subalgebra. The
operator-valued Wick recursion starts at the identity and stays there, proving equality of all
matrix-valued moments and hence of compactly supported scalar laws. Therefore the scalar
Cauchy transforms obey
jEτ2qN ((iη  XN )−1)  (τ2q 
 τ)((iη  X)−1)j  C/(Nη5). (14)
The deterministic shift does not enter σ or v.
Let νN be the empirical singular-value law and FN (t) = νN ([0, t]). Hermitization gives
FN (t)  2
Z t2
t2 + x2 dνN (x).
Using (12), a dyadic decomposition of the free integral, and ( 14), we obtain
EFN (t)  Ctα + C
Nt4 (0 < t  1). (15)
Choose 0 < c < 1/(4 + α) and increase b so that b > c . F or t  N−c the second term is bounded
by Ctα. On GN = fsmin(PN )  N−bg, the expected logarithmic contribution from [N−b, N−c]
is at most Cb(log N)N−cα. F or [N−c, ε], integration by parts gives
E
"
1GN
Z
(0,ε]
jlog tjdνN (t)
#
 Cb(log N)N−cα + Cεα
jlog εj + α−1
. (16)
T ogether with (11), this controls the logarithmic lower tail in probability . It does not follow
from a minimum-singular-value estimate alone.
Gaussian asymptotic freeness gives weak convergence νN ! ν in probability , and the finitely
many Ginibre norms are bounded with probability tending to one [ 5]. T runcate log below, use
these facts, then let the truncation decrease to zero using ( 16) and Markov’s inequality . This
proves (10).
This lemma is a consequence of the cited estimates, not a general determinant approximation
theorem for arbitrary microstates or finite group quotients. The latter distinction matters in
view of [ 11]. W e do not assert convergence for unshifted singular-constant pencils.
4 Proof of the universal comparison
Proof of Theorem 1. The upper bound is Proposition 3. Fix Q = LL∗ with positive capacity
and set Bj = P
i LijAi. Choose B, Ti as in ( 9), and put
t0 =
X
i
τk(TiT∗
i ) > 0, H =
X
j
(Bj 
 Ik) 
 cj.
Normalized traces are unchanged by tensor amplification, so ( 8) yields
∆(H)2 = e−1 cap(ΦQ)1/d > 0. (17)
4

The function
u(z) = log ∆( H + zB) = log ∆( B) + log ∆( B−1H + zI)
is subharmonic and u(0) is finite. F or any r, δ > 0, its submean inequality supplies a phase
jzj = r with
u(z)  u(0)  δ > 1. (18)
Such phases form a set of positive measure; otherwise the mean would be smaller than u(0). The
value is bounded above by the logarithm of an operator norm, so is finite at the chosen phase.
F or this fixed z 6= 0 , set
V (N)
i = Ik 
0
@X
j
LijG(N)
j
1
A+ zTi 
 IN , (19)
eN =
X
i
τkN (V (N)
i V (N)∗
i ), W(N)
i = e−1/2
N V (N)
i . (20)
The pencil is zB 
 IN + P
j(Bj 
 Ik) 
 G(N)
j . Its constant is invertible and its free determinant
is positive by ( 18), so Lemma 4 applies. First and second Gaussian trace moments also give
eN  !1 + r2t0 in probability. (21)
The random quadratic term tends to TrLL∗ = 1 ; every cross term contains τN (G(N)
j ) ! 0. The
logarithmic objective of W(N) therefore tends to
2u(z)  log(1 + r2t0)  log cap(ΦQ)1/d  1  2δ  log(1 + r2t0).
Choose r, δ > 0 so that the last two losses sum to less than θ, and then choose N large enough
to obtain a sample attaining the claimed bound. The order is fixed: finite invertible evaluation,
radius and phase, then matrix size. No uniformity in z is required. Optimize over Q. If C(A) = 0 ,
the upper bound already implies F∞(A) = 0 .
5 Polynomial witnesses and sampling
Assume (6). Real covariances suﬀice: Φ∗
Q = Φ Q, capacity is adjoint invariant [ 3], and concavity
implies that (Q + Q)/2 has no smaller capacity . Fix real Q = LLT with trace one and set
Bj =
X
i
LijAi, v 0 =


X
j
B2
j


, g 0 =


X
j
vec(Bj) vec(Bj)∗


. (22)
V ectorization uses the unnormalized Hilbert–Schmidt inner product. W e have
X
j
kBjk2  a2 kLk2
HS = a2.
Consequently ,
v0  a2, g 0  da2. (23)
T ake independent normalizedmm GUE matrices Gj, and put Yi = P
j LijGj, Hm = P
j Bj 
Gj, Em = P
i τm(Y 2
i ). Then EEm = 1 . F or ε > 0 the normal matrices
Wi = Yi + iεbiImp
Em + ε2β2 (24)
have energy exactly one by cancellation of cross terms. Their logarithmic determinant objective
is
J = τdm log(H2
m + ε2I)  log(Em + ε2β2). (25)
5

Proposition 5 (Expected objective) . If cap(ΦQ) > 0, then
EJ  log cap(ΦQ)1/d  1  v0g0
2mε4  log(1 + ε2β2). (26)
Proof. Let S = P
j Bj 
 sj. In the Gaussian-series representation of Hm, the variance norm is
v0 and the entry covariance norm is g0/m. F or a real Hilbert–Schmidt orthonormal basis Fp of
Hermitian matrices,
Gj = m−1/2
m2
X
p=1
gjpFp,
X
p
FpUFp = Tr(U)Im.
As in (13), the free counterpart has scalar law S. Theorem 2.8 of [ 6] bounds the scalar resolvent
difference at it by v0g0/(mt5).
F orht(x) = log( x2 + t2), its derivative in t has trace equal to minus twice the imaginary
part of that resolvent. The difference of the log statistics tends to zero as t ! 1 , since 0 
log(1 + x2/t2)  x2/t2. Integrating from ε to infinity gives
jEτdmhε(Hm)  (τd 
 τ)hε(S)j  v0g0
2mε4 . (27)
The free term is at least 2 log ∆(S) = log cap(Φ Q)1/d 1 by (8). Jensen gives Elog(Em +ε2β2) 
log(1 + ε2β2). The shift bounds negative parts, and Gaussian second moments bound positive
parts, so these expectations are finite.
Proof of Theorem 2. Choose a real maximizing Q and put ε2 = θ/(2β2). If m  4v0g0β4θ−3,
the two losses in ( 26) are at most θ/2 each, strictly so for the logarithmic one. Some sample
therefore has J  log C(A)  1  θ. Use ( 23) for ( 7).
Proposition 6 (Sampling probability) . Fix real Q with positive capacity, 0 < θ  1, ε2 =
θ/(4β2) and an integer m  maxf2, 32v0g0β4θ−3g. One sample of (24) attains objective at least
e−1−θ cap(ΦQ)1/d except with probability at most
exp
 
 m2θ3
32(β
p
g0/d + 1)2
!
. (28)
Proof. F or standard real Gaussian coordinates g = ( gjp), the map δg 7! δHm has Hilbert–
Schmidt norm at most
p
g0/m kδgk2. Since supx jh′
ε(x)j = 1 /ε, differentiating under the trace
and applying Hilbert–Schmidt Cauchy–Schwarz gives Lipschitz constant
p
g0/d/(mε) for the
first term of ( 25). Also, up to coordinate ordering, Em = m−2gT (LT L 
 Im2 )g and kLk  1.
F orc = ε2β2,
krlog(Em + c)k2  2pEm
m(Em + c)  1
mpc.
Thus J is globally Lipschitz with LJ  (
p
g0/d + 1/β)/(mε). Gaussian concentration [ 9] yields
P(J < EJ  t)  exp(t2/(2L2
J )). The expected loss is at most θ/2; insert t = θ/2 to get
(28).
F or P
i biAi = D > 0, use D−1/2AiD−1/2 in this section. Both Fm and C acquire the
factor det(D)−2/d, so the relative guarantee is unchanged. The parameter aβ is computed
after normalization and may be large. The sampler assumes exact real Gaussian inputs; finite-
precision implementation needs a rounding analysis.
6

6 Scope checks and limitations
F or one coeﬀicient, unitary auxiliaries attain Fm(A1) = jdet A1j2/d = C(A1). The factor e−1
need not be attained. Conversely , the standard three 3  3 skew-symmetric generators span a
space with identically zero scalar determinant but an invertible Pauli 2  2 evaluation. Multi-
plication by i makes them Hermitian and traceless, so their real span has no positive definite
matrix. The universal theorem applies to this familiar example, whereas [ 1] does not. W e claim
no novelty for that matrix space.
The quantitative theorem provides polynomial auxiliary size only in the positive-span class.
The universal theorem allows every tuple but does not control the constants in Han’s estimate or
the algebraic exponent after phase selection. Combining them does not give a general polynomial-
size theorem. Neither proves convergence of unperturbed homogeneous Ginibre log determinants
at every fixed point.
Kargin’s recent variational formula [ 10] concerns free determinants with matrix shifts and
Brown potentials. That free problem is distinct from the finite energy-constrained transfer here.
W e use the older Mai–Speicher identity and classical subharmonicity; no shifted free determinant
formula is claimed as new. Broad source-index screening was followed by targeted reading of
the primary proof inputs. This is not a certificate of worldwide priority or a verification of every
screened preprint.
V erification and provenance. Accompanying checks examine covariance identities, normal-
ization, exact finite evaluations, parameter constants and numerical stress cases. They supple-
ment the proof without proving its infinite-dimensional inputs. OpenAI Codex assisted the
development and writing. GPT-6 Astra examined the proof in shared development context and
contributed to the transfer argument. This is not blind, independent, or human peer review.
No editorial acceptance or historical-impact claim is made.
References
[1] L. Eriksson, A dimension-independent capacity bound for amplified determinants of Her-
mitian matrix tuples , AIRR working paper ARR-2026-4E4SJ328XF98BSCJ (2026). https:
//airr.science/papers/ARR-2026-4E4SJ328XF98BSCJ/versions/v1/ .
[2] L. Eriksson, Explicit finite witnesses for Hermitian amplified determinants via finite quo-
tients of free groups , unpublished note, 16 October 2026. Not a proof input here.
[3] T. Mai and R. Speicher, F uglede–Kadison determinants of matrix-valued semicircular ele-
ments and capacity estimates , arXiv:2406.15922. https://arxiv.org/abs/2406.15922.
[4] A. Garg, L. Gurvits, R. Oliveira and A. Wigderson, Operator scaling: theory and applica-
tions, arXiv:1511.03730. https://arxiv.org/abs/1511.03730.
[5] Y. Han, Brown measure convergence for the spectrum of polynomials in Ginibre matrices ,
arXiv:2606.01664v1 (2026), Theorem 1.5. https://arxiv.org/abs/2606.01664.
[6] A. S. Bandeira, M. T. Boedihardjo and R. van Handel,Matrix concentration inequalities and
free probability, Invent. Math. 234 (2023), 419–487. https://arxiv.org/abs/2108.06312.
[7] D. Shlyakhtenko and P . Skoufranis, F reely independent random variables with non-atomic
distributions, T rans. Amer. Math. Soc. 367 (2015), 6267–6291. https://arxiv.org/abs/
1305.1920.
7

[8] U. Haagerup and H. Schultz, Invariant subspaces for operators in a general II 1-
factor, Publ. Math. IHES 109 (2009), 19–111, introduction. https://doi.org/10.1007/
s10240-009-0018-7 .
[9] G. W. Anderson, A. Guionnet and O. Zeitouni, An Introduction to Random Matrices ,
Cambridge University Press (2010), Gaussian concentration.
[10] V. Kargin, F uglede–Kadison determinants of shifted matrix semicircles , arXiv:2610.15180
(2026). https://arxiv.org/abs/2610.15180.
[11] H. Kammeyer, A counterexample to the determinant approximation conjecture ,
arXiv:2609.15567 (2026). https://arxiv.org/abs/2609.15567.
8
