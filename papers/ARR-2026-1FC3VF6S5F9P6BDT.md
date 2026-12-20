# Disproof of Lin's Eigenvalue Majorization Conjecture for Exponents Above Two and Exact Resolution of the Spectral-Norm, Low-Dimensional, and Low-Rank Cases

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1FC3VF6S5F9P6BDT/](https://airr.science/papers/ARR-2026-1FC3VF6S5F9P6BDT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1FC3VF6S5F9P6BDT/ARR-2026-1FC3VF6S5F9P6BDT-v1.pdf](https://airr.science/papers/ARR-2026-1FC3VF6S5F9P6BDT/ARR-2026-1FC3VF6S5F9P6BDT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1FC3VF6S5F9P6BDT` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem33
- **AIRR-RATING-1.4 Screening:** 8.05/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261fc3vf6s5f9p6bdt.v1](https://n2t.net/ark:/77985/a1arr20261fc3vf6s5f9p6bdt.v1)

## How to Cite

> Lluis Eriksson (2026). Disproof of Lin's Eigenvalue Majorization Conjecture for Exponents Above Two and Exact Resolution of the Spectral-Norm, Low-Dimensional, and Low-Rank Cases. AIRR.SCIENCE, ARR-2026-1FC3VF6S5F9P6BDT (v1). https://airr.science/papers/ARR-2026-1FC3VF6S5F9P6BDT/

```bibtex
@article{arr_2026_1fc3vf6s5f9p6bdt,
  author  = {Lluis Eriksson},
  title   = {{Disproof of Lin's Eigenvalue Majorization Conjecture for Exponents Above Two and Exact Resolution of the Spectral-Norm, Low-Dimensional, and Low-Rank Cases}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1FC3VF6S5F9P6BDT (v1)},
  url     = {https://airr.science/papers/ARR-2026-1FC3VF6S5F9P6BDT/},
}
```

## Abstract

In 2016, Minghua Lin conjectured that for all n n positive semidefinite matrices A, B and all p > 0, the additive eigenvalue majorization (A^2 + |BA|^p) (A^2 + |AB|^p) holds (Commun.\ Contemp.\ Math.\ 19(5), 2017, Conjecture~4.3). While the implied determinantal inequality (A^2 + |BA|^p) (A^2 + |AB|^p) was subsequently proved for all p 0, the majorization conjecture itself has remained open. We establish a sharp phase transition at p = 2 and resolve the conjecture across all regimes except intermediate Ky Fan sums (and unconditional bottom eigenvalues) in dimensions n 4 for 0 < p < 2. Specifically: (1) we disprove Lin's conjecture for every real exponent p > 2 and every dimension n 3, constructing two closed-form positive definite families for which the spectral-norm (top-eigenvalue) inequality and the bottom-eigenvalue (Ky Fan (n-1)-sum) inequality each fail, with exact hand-verifiable rational certificates at p = 4 correcting a published misquotation of Lin and Wolkowicz (2012, Corollary~2.3) for all even integers p = 2k 4; (2) using Hansen's operator inequality and a shifted Pick-function inversion lemma extending work of Ando and Uchiyama, we prove _1(A^2 + f(|BA|^2)) _1(A^2 + f(|AB|^2)) for every n 1 and every operator monotone function f, completely resolving the spectral-norm relaxation across all (n, p) (it holds for all n 1 if and only if 0 < p 2), and we exhibit an explicit rational 4 4 witness showing that scalar dual-convexity is strictly insufficient in dimensions n 4; (3) via a five-line isospectral XY/YX factorization, we prove full majorization for H E H + a^2 E^-1 - b^2 E + c I for all n 1, recovering the p = 2 case of Lin and Wolkowicz (2012), establishing the new negative-exponent counterpart p = -2, and yielding an exact characterization in dimension n = 3 (Lin's conjecture holds for n = 3 if and only if 0 < p 2); and (4) we prove full majorization

## Full Text

AIRR.SCIENCE · ARR-2026-1FC3VF6S5F9P6BDT v1 [Mathematics] 19 Dec 2026

Disproof of Lin’s Eigenvalue Majorization Conjecture for Exponents
Above Two and Exact Resolution of the Spectral-Norm,
Low-Dimensional, and Low-Rank Cases
Lluis Eriksson
December 2026
Abstract
In 2016, Minghua Lin conjectured that for all n × n positive semidefinite matrices A, B
and all p > 0, the additive eigenvalue majorization λ(A2 + |BA|p ) ≻ λ(A2 + |AB|p ) holds
(Commun. Contemp. Math. 19(5), 2017, Conjecture 4.3). While the implied determinantal
inequality det(A2 + |BA|p ) ≤ det(A2 + |AB|p ) was subsequently proved for all p ≥ 0, the
majorization conjecture itself has remained open. We establish a sharp phase transition at
p = 2 and resolve the conjecture across all regimes except intermediate Ky Fan sums (and
unconditional bottom eigenvalues) in dimensions n ≥ 4 for 0 < p < 2. Specifically: (1) we
disprove Lin’s conjecture for every real exponent p > 2 and every dimension n ≥ 3, constructing
two closed-form positive definite families for which the spectral-norm (top-eigenvalue) inequality
and the bottom-eigenvalue (Ky Fan (n − 1)-sum) inequality each fail, with exact hand-verifiable
rational certificates at p = 4 correcting a published misquotation of Lin and Wolkowicz (2012,
Corollary 2.3) for all even integers p = 2k ≥ 4; (2) using Hansen’s operator inequality and
a shifted Pick-function inversion lemma extending work of Ando and Uchiyama, we prove
λ1 (A2 + f (|BA|2 )) ≥ λ1 (A2 + f (|AB|2 )) for every n ≥ 1 and every operator monotone function
f , completely resolving the spectral-norm relaxation across all (n, p) (it holds for all n ≥ 1
if and only if 0 < p ≤ 2), and we exhibit an explicit rational 4 × 4 witness showing that
scalar dual-convexity is strictly insufficient in dimensions n ≥ 4; (3) via a five-line isospectral
XY /Y X factorization, we prove full majorization for HEH + a2 E −1 − b2 E + cI for all n ≥ 1,
recovering the p = 2 case of Lin and Wolkowicz (2012), establishing the new negative-exponent
counterpart p = −2, and yielding an exact characterization in dimension n = 3 (Lin’s conjecture
holds for n = 3 if and only if 0 < p ≤ 2); and (4) we prove full majorization for all p > 0
when n ≤ 2 or rank(B) ≤ 1, together with universal spectral-projection domination and the
Frobenius norm inequality ∥A2 + |BA|p ∥2 ≥ ∥A2 + |AB|p ∥2 for all n ≥ 1 and p > 0.

1

Introduction and Main Results

Motivated by geodesic comparison problems in diffusion tensor imaging, Audenaert [1] proved
that for all n × n positive semidefinite matrices A, B ∈ Mn (C),
det(A2 + |BA|) ≤ det(A2 + AB),
where |X| := (X ∗ X)1/2 denotes the matrix modulus. Lin [7] complemented Audenaert’s bound by
establishing det(A2 + |AB|) ≥ det(A2 + AB) and det(A2 + |AB|2 ) ≥ det(A2 + |BA|2 ), observing
that combining the first two bounds yields det(A2 + |AB|) ≥ det(A2 + |BA|). Seeking a unified
majorization explanation across all exponents p > 0, Lin posed the following conjecture.
Conjecture 1.1 (Lin [7], Section 4, Conjecture 4.3). Let A, B ∈ Mn (C) be positive semidefinite
matrices. Then
λ(A2 + |BA|p ) ≻ λ(A2 + |AB|p )
for all p > 0,
(1)
where λ(M ) = (λ1 (M ), . . . , λn (M )) denotes the eigenvalues of a Hermitian matrix M arranged in
P
P
non-increasing order, and x ≻ y denotes standard majorization ( ki=1 xi ≥ ki=1 yi for 1 ≤ k ≤
n − 1 with equality at k = n).
1


Regime

Spectral quantity

p > 2, n ≥ 3 (A, B > 0)
p = 4 (k = 2 in [7])
0 < p ≤ 2, all n ≥ 1 (op. mon. f )
0 < p ≤ 2, n ≥ 1 (λn (P ) > λ1 (ϕ))
n = 4, dual-convex non-op. mon. ϕ
All n ≥ 1, a2 E −1 − b2 E + cI
n = 3, all p > 0
n ≤ 2, all p > 0
rank(B) ≤ 1, all n ≥ 1, all p > 0
All n ≥ 1, all p > 0
n ≥ 4, 0 < p < 2, 2 ≤ k ≤ n − 1

Verdict

Result

Pn−1

λ1 and
λ
False for every p > 2
i=1 i
λ1 and λ1 + λ2
Exact rational SPD witnesses
λ1 (∥A2 + f (|BA|2 )∥∞ )
True (all-(n, p) iff at p ≤ 2)
Pn−1
λn ( i=1 λi )
True conditionally
λ1 over Hermitian H
False (exact 4 × 4 witness)
Full majorization ≻
True (p = 2 [8]; new p = −2)
Full majorization ≻
True iff 0 < p ≤ 2
Full majorization ≻
True (all non-decreasing f )
Full majorization ≻
True (single-crossing proof)
∥A2 + |BA|p ∥2 , Tr(A2 f (|BA|)) True (all non-decreasing f )
Intermediate sums & λn
Open (supported to n = 5)

Theorem 3.2
Proposition 3.3
Theorem 4.2
Proposition 4.4
Proposition 4.5
Theorem 5.1
Theorem 5.3
Theorem 5.4
Theorem 5.5
Theorem 5.4
Open Problem 6.1

Table 1: Complete resolution map for Lin’s Conjecture 4.3 across dimension n, exponent p, rank
of B, and Ky Fan index k.
Since the map x 7→ ni=1 log xi is Schur-concave on (0, ∞)n , relation (1) implies det(A2 +
|AB|p ) ≥ det(A2 + |BA|p ). That weaker determinantal inequality was subsequently proved for
all p ≥ 0 by Ghabries, Abbas, Mourad, and Assi [4, 5] in the Hermitian setting and extended to
arbitrary A and normal B by Ghabries [3], via log-majorization of A−1 |BA|p A−1 by A−1 |AB|p A−1 .
However, Conjecture 1.1 itself (additive eigenvalue majorization) has remained open.
In Section 4 of [7], Lin also remarked that “in [8, Corollary 2.3] the authors observed that for
any positive integer k, it holds λ(A2 + |BA|2k ) ≻ λ(A2 + |AB|2k ).” In fact, Corollary 2.3 of Lin
and Wolkowicz [8] states that for Hermitian A, B and every integer k ≥ 1,
P

λ A2 + (AB)k (BA)k ≻ λ A2 + (BA)k (AB)k .


At k = 1, (AB)(BA) = AB 2 A = |BA|2 and (BA)(AB) = BA2 B = |AB|2 , so the p = 2 case of (1)
is already contained in [8, Corollary 2.3]. For every k ≥ 2, however, (AB)k (BA)k differs from
|BA|2k = (AB 2 A)k whenever A and B do not commute. As Theorem 3.2 and Proposition 3.3
prove below, (1) is in fact false for every real p > 2 and every n ≥ 3, including every even integer
p = 2k ≥ 4.
Our analysis begins with an exact coordinate bijection (Proposition 2.1) that eliminates all
fractional matrix powers: for strictly positive definite A, B > 0, setting E = |BA|−2 > 0 and
H = V ∗ (ABA)V > 0 (where BA = U |BA|V ∗ is a singular value decomposition) converts (1) into
the comparison


λ HEH + ϕ(E) ≻ λ E 1/2 H 2 E 1/2 + ϕ(E) ,
(2)
with ϕ(e) = e−p/2 . More generally, λ(A2 + f (|BA|2 )) ≻ λ(A2 + f (|AB|2 )) corresponds to (2) with
ϕ(e) = f (1/e). Notably, our affirmative results in Sections 4 and 5 hold not only for H > 0 but
for all arbitrary (possibly indefinite) Hermitian matrices H = H ∗ .
Table 1 summarizes the complete resolution map established in this paper.

2

Exact Reduction to (H, E) Coordinates

Proposition 2.1 (Coordinate bijection). Let f : (0, ∞) → R be any function, and define ϕ(e) :=
f (1/e) for e > 0.
(a) Given any positive definite matrices A, B ∈ Mn (C), let BA = U DV ∗ be a singular value
decomposition with U, V unitary and D = diag(σ1 , . . . , σn ) > 0. Set E := D−2 > 0 and
H := V ∗ (ABA)V . Then H is positive definite, and
V ∗ A2 +f (|BA|2 ) V = HEH +ϕ(E),

U ∗ A2 +f (|AB|2 ) U = E 1/2 H 2 E 1/2 +ϕ(E). (3)


(b) Conversely, given any positive definite matrices H, E ∈ Mn (C), define A := (HEH)1/2 > 0
and B := A−1 HA−1 > 0. Then A and B are positive definite, |BA|2 = E −1 , and
A2 + f (|BA|2 ) = HEH + ϕ(E),

W ∗ A2 + f (|AB|2 ) W = E 1/2 H 2 E 1/2 + ϕ(E),


2

(4)


where W := A−1 HE 1/2 is unitary.
Proof. (a) Since A, B > 0, the matrix ABA is positive definite, hence H = V ∗ (ABA)V > 0.
Because BA = U DV ∗ , we have |BA|2 = (BA)∗ (BA) = V D2 V ∗ = V E −1 V ∗ and |AB|2 =
(BA)(BA)∗ = U D2 U ∗ = U E −1 U ∗ , so V ∗ f (|BA|2 )V = ϕ(E) and U ∗ f (|AB|2 )U = ϕ(E). Setting
G := V ∗ AU , we obtain
GD = V ∗ AU D = V ∗ A(BA)V = V ∗ (ABA)V = H.
Hence G = HD−1 = HE 1/2 , and since H and E are Hermitian,
V ∗ A2 V = GG∗ = HEH,

U ∗ A2 U = G∗ G = E 1/2 H 2 E 1/2 .

Adding V ∗ f (|BA|2 )V = ϕ(E) and U ∗ f (|AB|2 )U = ϕ(E) yields (3).
(b) Because H > 0 and E > 0, we have HEH > 0, so A = (HEH)1/2 > 0 and B =
−1
A HA−1 > 0 are well-defined positive definite matrices with A2 = HEH. Direct multiplication
gives
|BA|2 = AB 2 A = A(A−1 HA−2 HA−1 )A = HA−2 H = H(H −1 E −1 H −1 )H = E −1 ,
so A2 + f (|BA|2 ) = HEH + f (E −1 ) = HEH + ϕ(E). Next, for W := A−1 HE 1/2 ,
W ∗ W = E 1/2 HA−2 HE 1/2 = E 1/2 H(H −1 E −1 H −1 )HE 1/2 = I,
so W is unitary. Moreover, BA = A−1 H = W E −1/2 , whence
|AB|2 = (BA)(BA)∗ = W E −1 W ∗ ,

W ∗ f (|AB|2 )W = f (E −1 ) = ϕ(E),

and W ∗ A2 W = (E 1/2 HA−1 )A2 (A−1 HE 1/2 ) = E 1/2 H 2 E 1/2 . This proves (4).
Remark 2.2. For any Hermitian H and positive definite E, cyclicity of the trace yields
Tr(HEH) = Tr(E 1/2 H 2 E 1/2 ), and therefore Tr(HEH + ϕ(E)) = Tr(E 1/2 H 2 E 1/2 + ϕ(E)). In
Pn−1
P
particular, for n × n matrices, the Ky Fan (n − 1)-sum inequality n−1
i=1 λi (Q) is
i=1 λi (P ) ≥
equivalent to the minimum-eigenvalue inequality λn (P ) ≤ λn (Q).

3

Disproof of Lin’s Conjecture for All p > 2 and All n ≥ 3

We first record the elementary Haynsworth inertia criterion used to obtain rigorous asymptotic
eigenvalue comparisons in Theorem 3.2 without informal perturbation bounds.
Lemma 3.1 (Haynsworth inertia separation). Let M (R) ∈ M3 (R) be a family of real symmetric
matrices depending on R > 0.
!

αR2 + a0 RbT + cT
(a) Suppose M (R) =
with α > 0, a0 ∈ R, b, c ∈ R2 , and D = DT ∈
Rb + c
D
M2 (R), and set S∞ := D − α−1 bbT . For any fixed λ ∈ R not an eigenvalue of S∞ ,
the Schur complement SR (λ) := D − λI2 − (αR2 + a0 − λ)−1 (Rb + c)(Rb + c)T satisfies
∥SR (λ) − (S∞ − λI2 )∥∞ → 0 as R → ∞. Consequently, for all sufficiently large R,
λ3 (M (R)) > λ if S∞ − λI2 > 0, and λ3 (M (R)) < λ if S∞ − λI2 has a strictly negative
eigenvalue.
!

R2 I2 + D0 + E(R) g
(b) Suppose M (R) =
with D0 = D0T ∈ M2 (R), g ∈ R2 , d3 ∈ R,
gT
d3
and ∥E(R)∥∞ → 0 as R → ∞. For any fixed µ ∈ R not an eigenvalue of D0 , setting
λ(R) := R2 + µ, we have d3 − λ(R) < 0 for large R, and the Schur complement TR :=
D0 − µI2 + E(R) − (d3 − R2 − µ)−1 gg T satisfies ∥TR − (D0 − µI2 )∥∞ → 0. Consequently,
for all sufficiently large R, λ1 (M (R)) < R2 + µ if D0 − µI2 < 0, and λ1 (M (R)) > R2 + µ if
D0 − µI2 has a strictly positive eigenvalue.
3


Proof. By
! Haynsworth’s inertia additivity formula [2, Chapter 1], if a block symmetric matrix
X Y
has invertible X (resp. invertible Z), its inertia equals the sum of the inertias of X and
YT Z
Z − Y T X −1 Y (resp. of Z and X − Y Z −1 Y T ). In (a), for R large enough that αR2 + a0 − λ > 0, the
(1, 1) block of M (R) − λI3 has inertia (1, 0, 0), so M (R) − λI3 > 0 (i.e. λ3 (M (R)) > λ) if and only
if SR (λ) > 0, and M (R) − λI3 has a negative eigenvalue (i.e. λ3 (M (R)) < λ) if and only if SR (λ)
does. Since SR (λ) → S∞ − λI2 as R → ∞ and λ ∈
/ σ(S∞ ), the sign of the eigenvalues of SR (λ)
matches that of S∞ − λI2 for all large R. In (b), for R large enough that d3 − R2 − µ < 0, the
(3, 3) block of M (R) − λ(R)I3 has inertia (0, 1, 0), so M (R) − λ(R)I3 < 0 (i.e. λ1 (M (R)) < R2 + µ)
if and only if TR < 0, and M (R) − λ(R)I3 has a positive eigenvalue (i.e. λ1 (M (R)) > R2 + µ) if
and only if TR does. Since TR → D0 − µI2 and µ ∈
/ σ(D0 ), the claim follows.
We now disprove Conjecture 1.1 for every real exponent p > 2 and every dimension n ≥ 3. A
single explicit triple of orthogonal vectors whose coordinates are linear polynomials in θ := 2−p ∈
(0, 1/4) generates two strictly positive definite families: Family I violates the bottom-eigenvalue (Ky
Fan (n − 1)-sum) inequality, and Family II violates the top-eigenvalue (spectral-norm) inequality.
Theorem 3.2 (Global refutation for all p > 2 and all n ≥ 3). Let p > 2 be any real number and
let n ≥ 3 be any integer.
(a) There exist strictly positive definite matrices A, B ∈ Mn (C) such that
n−1
X

λi (A2 + |BA|p ) <

i=1

n−1
X

λi (A2 + |AB|p ),

i=1

equivalently λn (A2 + |BA|p ) > λn (A2 + |AB|p ).
(b) There exist strictly positive definite matrices A, B ∈ Mn (C) such that
∥A2 + |BA|p ∥∞ = λ1 (A2 + |BA|p ) < λ1 (A2 + |AB|p ) = ∥A2 + |AB|p ∥∞ .
In particular, Lin’s Conjecture 1.1 fails for every p > 2 and every n ≥ 3.
Proof. We first establish both parts for n = 3 in (H, E) coordinates via Proposition 2.1(b), and
then pad to arbitrary n ≥ 3. Fix any real p > 2 and set θ := 2−p ∈ (0, 1/4). Define
E := diag(1, 4, 16),

E 1/2 = diag(1, 2, 4),

K := E −p/2 = diag(1, θ, θ2 ).

Introduce the three nonzero vectors in R3 ,
z0 := (1, 1, 1)T ,

v0 := (θ, −(1 + θ), 1)T ,

u0 := v0 × z0 = (−(2 + θ), 1 − θ, 1 + 2θ)T .

Direct inspection confirms that {z0 , v0 , u0 } is an orthogonal basis of R3 and that v0T Kz0 =
θ − θ(1 + θ) + θ2 = 0. Let ẑ := z0 /∥z0 ∥, v̂ := v0 /∥v0 ∥, and û := u0 /∥u0 ∥ be the corresponding
unit vectors, where ∥z0 ∥2 = 3 and ∥v0 ∥2 = 2(θ2 + θ + 1). Since v̂ T K ẑ = 0, the compression of K
onto û⊥ = span{ẑ, v̂} is diagonal in the orthonormal basis {ẑ, v̂}, with eigenvalues
µ1 := ẑ T K ẑ =

1 + θ + θ2
,
3

µ2 := v̂ T K v̂ =

θ2 + θ(1 + θ)2 + θ2
.
2(θ2 + θ + 1)

Their difference factors as
µ1 − µ2 =

(1 − θ)2 (θ + 2)(2θ + 1)
>0
6(θ2 + θ + 1)

4

for all θ ∈ (0, 1).

(5)


Proof of (a) for n = 3 (Family I). Since E > 0 and û, v̂ are linearly independent,
the Cauchy
p
2
T
T
T
and Schwarz inequality gives γP := v̂ Ev̂ − (û Ev̂) /(û E û) > 0. Set c := (µ1 − µ2 )/γP > 0,
and for R > 0 and ϵ ≥ 0 define
HI (R, ϵ) := R ûûT + c v̂v̂ T + ϵ ẑ ẑ T .
Set PI (R) := HI (R, 0)EHI (R, 0) + K and QI (R) := E 1/2 HI (R, 0)2 E 1/2 + K.
In the orthonormal basis {û, v̂, ẑ}, PI (R) has the exact block form of Lemma 3.1(a) with
α = ûT E û > 0, b = c(ûT Ev̂)e1 , and D = K|û⊥ + c2 (v̂ T Ev̂)e1 eT1 , where e1 = (1, 0)T corresponds
to v̂. Its limiting Schur complement is
P⊥ = K|û⊥ + c

2

(ûT Ev̂)2
v̂ Ev̂ − T
û E û

!

e1 eT1 = diag(µ2 + c2 γP , µ1 ) = µ1 I2 .

T

For QI (R), since û ⊥ v̂, we have HI (R, 0)2 = R2 ûûT + c2 v̂v̂ T , so
QI (R) = R2 (E 1/2 û)(E 1/2 û)T + c2 (E 1/2 v̂)(E 1/2 v̂)T + K.
Set ũ := E 1/2 û/∥E 1/2 û∥. On ũ⊥ , define the unnormalized orthogonal vectors w2 := E −1/2 z0
and w1 := E 1/2 a, where a := (uT0 Eu0 )v0 − (uT0 Ev0 )u0 . Direct calculation gives uT0 Eu0 =
3(23θ2 + 20θ + 8), uT0 Ev0 = 3(θ2 + 10θ + 4), and
a = 6(θ2 + θ + 1) 4(3θ + 1), −(11θ + 6), 2 − θ

T

.

Moreover, w2T E 1/2 u0 = z0T u0 = 0, w2T E 1/2 v0 = z0T v0 = 0, w1T E 1/2 u0 = aT Eu0 = 0, and
w1T w2 = aT z0 = 0. Setting ŵj := wj /∥wj ∥, the projection of E 1/2 v̂ onto ũ⊥ lies along ŵ1 with
squared norm ∥E 1/2 v̂∥2 − ⟨E 1/2 v̂, ũ⟩2 = γP . Thus in the orthonormal basis {ũ, ŵ1 , ŵ2 }, QI (R) has
the block form of Lemma 3.1(a) with limiting Schur complement
Q⊥ = K|ũ⊥ + c2 γP ŵ1 ŵ1T = K|ũ⊥ + (µ1 − µ2 ) ŵ1 ŵ1T .
In the orthogonal basis {w1 , w2 }, the scaled shifted determinant ∥w1 ∥2 ∥w2 ∥2 det(Q⊥ −µ1 I2 ) equals
2 , where direct polynomial substitution yields
M11 M22 − M12
M11 = aT E(K − µ1 I)a + (µ1 − µ2 )(aT Ea)
= 72(θ − 1)(θ2 + θ + 1)(θ2 + 10θ + 4)(8θ3 − 15θ2 − 15θ − 2),
3
M22 = z0T E −1 (K − µ1 I)z0 = (1 − θ)(2θ + 3),
16
M12 = aT (K − µ1 I)z0 = 6(1 − θ)(θ2 + θ + 1)(θ2 + 10θ + 4).
2 gives the quartic combination
Factoring out (1 − θ)2 (θ2 + θ + 1)(θ2 + 10θ + 4) from M11 M22 − M12
63
3
2
2
2
− 27
2 (2θ + 3)(8θ − 15θ − 15θ − 2) − 36(θ + θ + 1)(θ + 10θ + 4) = − 2 (1 − θ)(1 − 4θ)(θ + 2)(2θ + 1),
and hence
2
∆I (θ) := M11 M22 − M12
=−

63
(1 − θ)3 (1 − 4θ)(θ + 2)(2θ + 1)(θ2 + θ + 1)(θ2 + 10θ + 4). (6)
2

For every θ ∈ (0, 1/4), every factor in parentheses is strictly positive, so ∆I (θ) < 0. Thus
det(Q⊥ − µ1 I2 ) < 0, so λ2 (Q⊥ ) < µ1 . Choosing λ∗ := 12 (µ1 + λ2 (Q⊥ )), we have P⊥ − λ∗ I2 =
(µ1 − λ∗ )I2 > 0 while Q⊥ − λ∗ I2 has a strictly negative eigenvalue. Lemma 3.1(a) therefore
guarantees λ3 (QI (R)) < λ∗ < λ3 (PI (R)) for all sufficiently large R. By continuity of eigenvalues,
choosing ϵ > 0 sufficiently small yields a strictly positive definite H = HI (R, ϵ) > 0 with
λ3 (Q) < λ3 (P ). By Proposition 2.1(b) and Remark 2.2, the resulting strictly positive definite
matrices A, B ∈ M3 (C) satisfy λ1 (A2 +|BA|p )+λ2 (A2 +|BA|p ) < λ1 (A2 +|AB|p )+λ2 (A2 +|AB|p ).
5


Proof of (b) for n = 3 (Family II). Let B0 := ẑ v̂


∈ R3×2 be the isometry onto û⊥ ,

and define the 2 × 2 positive definite matrix C := B0T EB0 > 0 and the diagonal matrix DK :=
B0T KB0 = diag(µ1 , µ2 ). Since C 1/2 > 0, the Lyapunov equation
C 1/2 A1 + A1 C 1/2 = diag(µ1 − µ2 , 0)
admits a unique symmetric solution A1 ∈ R2×2 . For R > 0 large enough that H2 (R) :=
R C −1/2 − R−1 A1 > 0 and for ϵ ≥ 0, define
HII (R, ϵ) := B0 H2 (R)B0T + ϵ ûûT .
Set PII (R) := HII (R, 0)EHII (R, 0) + K and QII (R) := E 1/2 HII (R, 0)2 E 1/2 + K.
For PII (R), expanding H2 (R)CH2 (R) gives
H2 (R)CH2 (R) = R2 I2 − C 1/2 A1 +A1 C 1/2 +R−2 A1 CA1 = R2 I2 −diag(µ1 −µ2 , 0)+R−2 A1 CA1 .


In the orthonormal basis {ẑ, v̂, û}, PII (R) has the exact block form of Lemma 3.1(b) with
D0 = DK − diag(µ1 − µ2 , 0) = µ2 I2 and E(R) = R−2 A1 CA1 → 0.
T B = C −1/2 (B T EB )C −1/2 = I
For QII (R), define BQ := E 1/2 B0 C −1/2 ∈ R3×2 . Then BQ
2
0
Q
0
T (E −1/2 û) = C −1/2 B T û = 0, so the columns of B form an orthonormal basis of w̃ ⊥ , with
and BQ
Q
0
w̃ := E −1/2 û/∥E −1/2 û∥. Since E 1/2 B0 = BQ C 1/2 , we obtain
T
BQ
E 1/2 HII (R, 0)2 E 1/2 BQ = C 1/2 H2 (R)2 C 1/2


= R2 I2 − A1 C 1/2 + C 1/2 A1 + R−2 C 1/2 A21 C 1/2


= R2 I2 − diag(µ1 − µ2 , 0) + R−2 C 1/2 A21 C 1/2 .
Thus, in the orthonormal basis formed by BQ and w̃, QII (R) also has the exact block form of
T KB − diag(µ − µ , 0) = M + µ I , where
Lemma 3.1(b) with D0 = BQ
1
2
2 2
Q
T
M := BQ
KBQ − DK = C −1/2 F C −1/2 − DK ,

Setting s := ∥z0 ∥∥v0 ∥ =


C=



6(θ2 + θ + 1), the entries of C and F are explicitly

p

3(4 − θ)

s
,
2
5θ + 8θ + 20 
2(θ2 + θ + 1)


7
3(4 − θ)
s

F := B0T EKB0 .

16θ2 + 4θ + 1


3
F =
 3θ(4θ − 1)
s


3θ(4θ − 1)


s
,
θ(4θ2 + 25θ + 4) 
2(θ2 + θ + 1)


2

2

+22θ+34
with τ := Tr(C) = 19θ
> 0 and δ := det(C) = 2(8θθ2+20θ+23)
> 0. By the 2 × 2 square-root
2(θ2 +θ+1)
+θ+1
q
√
√
√
identity C −1/2 = (adj(C) + δI2 )/( δ τ + 2 δ), expanding det(M ) = det(F )/δ + det(DK ) −
√
Tr(adj(DK )C −1/2 F C −1/2 ) and clearing the positive denominator δ(τ + 2 δ) gives
√
√
δ(τ + 2 δ) det(M ) = (det(F ) + δ det(DK ))(τ + 2 δ)
√
√

− Tr (adj(C) + δI2 ) adj(DK )(adj(C) + δI2 )F .
√
The coefficient of δ, namely 2(det(F ) + δ det(DK )) − Tr((adj(C) adj(DK ) + adj(DK ) adj(C))F ),
vanishes identically in θ, while the rational part factors completely as

√
(4 − θ)(1 − θ)4 (θ + 2)2 (2θ + 1)2 (1 − 4θ)
∆II (θ) := δ(τ + 2 δ) det(M ) = −
.
6(θ2 + θ + 1)3

(7)

For every θ ∈ (0, 1/4), every factor in the fraction is strictly positive, so ∆II (θ) < 0 and hence
det(M ) < 0, which forces λ1 (M ) > 0. Setting µ∗ := µ2 + 12 λ1 (M ), we have µ2 I2 − µ∗ I2 < 0
6


while (M + µ2 I2 ) − µ∗ I2 = M − 21 λ1 (M )I2 has strictly positive top eigenvalue 12 λ1 (M ) > 0.
Lemma 3.1(b) therefore gives λ1 (PII (R)) < R2 + µ∗ < λ1 (QII (R)) for all sufficiently large
R. Choosing ϵ > 0 sufficiently small preserves λ1 (P ) < λ1 (Q) for strictly positive definite
H = HII (R, ϵ) > 0, and Proposition 2.1(b) produces strictly positive definite A, B ∈ M3 (C) with
∥A2 + |BA|p ∥∞ < ∥A2 + |AB|p ∥∞ .
Extension to arbitrary n ≥ 3. Given strictly positive definite A3 , B3 ∈ M3 (C) violating (a)
or (b), set An := A3 ⊕ ηIn−3 > 0 and Bn := B3 ⊕ ηIn−3 > 0 for η > 0. Then A2n + |Bn An |p =
(A23 + |B3 A3 |p ) ⊕ (η 2 + η 2p )In−3 and A2n + |An Bn |p = (A23 + |A3 B3 |p ) ⊕ (η 2 + η 2p )In−3 . Choosing η
large enough that η 2 + η 2p > λ1 (A23 + |B3 A3 |p ) + λ1 (A23 + |A3 B3 |p ) preserves the bottom-eigenvalue
violation λn (A2n + |Bn An |p ) = λ3 (A23 + |B3 A3 |p ) > λ3 (A23 + |A3 B3 |p ) = λn (A2n + |An Bn |p ) for
part (a). Choosing η > 0 small enough that η 2 + η 2p < λ3 (A23 + |B3 A3 |p ) preserves the topeigenvalue violation λ1 (A2n +|Bn An |p ) = λ1 (A23 +|B3 A3 |p ) < λ1 (A23 +|A3 B3 |p ) = λ1 (A2n +|An Bn |p )
for part (b).
Proposition 3.3 (Explicit rational certificates at p = 4 and correction of [7]). Let p = 4
(k = 2 in the p = 2k claim of [7, Section 4]), E = diag(1, 4, 16), E 1/2 = diag(1, 2, 4), and
K = E −2 = diag(1, 1/16, 1/256).
(a) With the strictly positive definite matrix
3 3
2
1 

HII :=
3 9 −1 ,
10
2 −1 4








−2


wII := −17 ,
11

τ :=

83
,
20

21
3 9
the leading principal minors of HII are 10
, 50 , 1000
> 0, those of τ I − PII (where PII =

10167
722913
1/2 H 2 E 1/2 + K the Rayleigh
HII EHII + K) are 103
,
,
>
0,
and
for
Q
II = E
II
50 20000 128000000
T Q w /∥w ∥2 = 3665611 > 83 = 3665280 . Hence λ (P ) < 83 < λ (Q ), and
quotient is wII
1
1
II II
II
II
II
883200
20
883200
20
the positive definite pair A = (HII EHII )1/2 , B = A−1 HII A−1 satisfies ∥A2 + |BA|4 ∥∞ <
∥A2 + |AB|4 ∥∞ (with gap ≈ 3.7084 × 10−3 ).


(b) With the strictly positive definite matrix
27 −12 −14
1 

8
5 ,
HI :=
−12
20
−14
5
10








−2


wI := −19 ,
7

σ :=

27
,
100

9 157
the leading principal minors of HI are 27
20 , 50 , 8000 > 0, those of PI − σI (where PI =

51977
1758637
1/2 H 2 E 1/2 + K the Rayleigh
HI EHI + K) are 4733
I
400 , 160000 , 204800000 > 0, and for QI = E
78801
27
79488
27
quotient is wIT QI wI /∥wI ∥2 = 294400 < 100 = 294400 . Hence λ3 (QI ) < 100
< λ3 (PI ), so
λ1 (PI ) + λ2 (PI ) < λ1 (QI ) + λ2 (QI ) (with gap ≈ 6.6882 × 10−3 ).


Proof. Each stated minor and Rayleigh quotient is a direct finite rational calculation (also
checked in exact rational arithmetic in verify/verify_zero_float.py and in Lean 4.36.0 in
lean/LinConj43.lean). By Sylvester’s criterion and the Courant and Fischer variational principle,
T Q w /∥w ∥2 ≤ λ (Q ), and P − σI > 0 implies
τ I − PII > 0 implies λ1 (PII ) < τ < wII
1
II II
II
II
I
T
2
λ3 (QI ) ≤ wI QI wI /∥wI ∥ < σ < λ3 (PI ). Applying Proposition 2.1(b) yields strictly positive
definite A, B ∈ M3 (C) refuting the p = 4 case of Conjecture 1.1.

4

Complete Resolution of the Spectral-Norm Case via Hansen’s
Inequality and Pick Functions

We now show that the exponent p = 2 in Theorem 3.2(b) is sharp in every dimension n ≥ 1: for
all 0 < p ≤ 2, and more generally for every operator monotone function f , the top-eigenvalue
7


inequality holds for all n ≥ 1 and all Hermitian H. We recall that g : (0, ∞) → R is operator
monotone if 0 < X ≤ Y implies g(X) ≤ g(Y ) for Hermitian matrices of every size; we call ϕ
operator-decreasing if −ϕ is operator monotone. By Löwner’s theorem [2, Chapter V], g is operator
monotone on (0, ∞) if and only if it extends analytically to a Pick (Herglotz) function g : C+ → C+
on the open upper half-plane C+ := {z ∈ C : Im z > 0} with integral representation
g(z) = c + βz +


Z
[0,∞)

t
1
dµ(t),
−
2
1+t
z+t


c ∈ R, β ≥ 0, µ ≥ 0,

(8)

where [0,∞) (1 + t2 )−1 dµ(t) < ∞. Note also that f (s) = ϕ(1/s) is operator monotone on (0, ∞) if
and only if ϕ(e) = f (1/e) is operator-decreasing on (0, ∞) (since matrix inversion reverses the
Löwner order).
The following inversion lemma adapts to arbitrary shifted real-valued operator monotone
functions (which may change sign on (0, ∞)) the classical result of Ando and Uchiyama [9] that
the inverse of e 7→ eh(e) is operator monotone when h ≥ 0 is operator monotone.
R

Lemma 4.1 (Shifted Pick-function inversion lemma). Let g : (0, ∞) → R be operator monotone,
and let λ ∈ R satisfy λ + supe>0 g(e) > 0. Set e0 := inf{e > 0 : λ + g(e) > 0} ≥ 0. Then
x(e) := e(λ + g(e)) maps (e0 , ∞) strictly increasingly and bijectively onto (0, ∞), and its inverse
y : (0, ∞) → (e0 , ∞) extends continuously to an operator monotone function y : [0, ∞) → [e0 , ∞).
Proof. If g is constant, say g(e) ≡ c with λ + c > 0, then e0 = 0 and y(x) = x/(λ + c) is linear
with positive slope, hence operator monotone on [0, ∞). Assume therefore that g is non-constant,
so g is strictly increasing on (0, ∞) and Im g(z) > 0 on C+ . Then λ + g(e) > 0 for all e > e0 ,
with lime→e+ e(λ + g(e)) = 0 (if e0 > 0, then λ + g(e0 ) = 0; if e0 = 0, then λ + g(e) > 0 on
0
(0, ∞) and lime→0+ eg(e) = −µ({0}) ≤ 0 together with λ + g(e) > 0 forces µ({0}) = 0 and
lime→0+ e(λ + g(e)) = 0). Also x(e) → +∞ as e → ∞, and x′ (e) = λ + g(e) + eg ′ (e) > 0 on
(e0 , ∞), so x : (e0 , ∞) → (0, ∞) is a smooth bijection with continuous inverse y : [0, ∞) → [e0 , ∞),
y(0) = e0 .
To prove that y is operator monotone on (0, ∞) (and hence on [0, ∞) by continuity), consider
first a finite rational Pick approximant of the form
gm (z) = cm + βm z −

m
X

αj
,
z + tj
j=1

βm > 0, αj > 0, 0 < t1 < t2 < · · · < tm ,

and set
hm (z) := z(λ + gm (z)) = βm z 2 + (λ + cm )z −

m
X
αj z
j=1

z + tj

.

Let e0,m := inf{e > 0 : λ + gm (e) > 0} ≥ 0. Clearing denominators by multiplying hm (z) − w = 0
Q
by m
j=1 (z + tj ) gives a polynomial equation Pw (z) = 0 of exact degree m + 2 (leading coefficient
βm > 0). For every real x > 0, we count the real roots of hm (z) = x:
• On each open interval (−tj+1 , −tj ) (1 ≤ j ≤ m − 1), hm (z) → +∞ as z → −t+
j+1 (since
−
z < 0 and z + tj+1 > 0) and hm (z) → −∞ as z → −tj (since z < 0 and z + tj < 0), yielding
at least one root with h′m (z) ≤ 0.
• On (−∞, −tm ), hm (z) → +∞ as z → −∞ (since βm > 0) and hm (z) → −∞ as z → −t−
m,
yielding at least one root with h′m (z) ≤ 0.
• On (−t1 , 0), hm (z) → +∞ as z → −t+
1 and hm (0) = 0 < x, yielding at least one root with
′
hm (z) ≤ 0.
• On (e0,m , +∞), hm increases strictly from 0 to +∞ with h′m (z) > 0, yielding a unique root
ym (x) ∈ (e0,m , +∞).
8


This accounts for (m − 1) + 1 + 1 + 1 = m + 2 distinct real roots of the degree-(m + 2) polynomial
Px (z). Hence all m + 2 roots are simple for every x > 0, with h′m (ym (x)) > 0 and h′m (zr (x)) < 0
at each of the m + 1 negative roots z1 (x), . . . , zm+1 (x).
Now perturb w = x + iε with ε > 0 small. By the implicit function theorem, zr′ (x) =
1/h′m (zr (x)), so the root ym (x + iε) moves into C+ while all m + 1 remaining roots zr (x + iε)
move into C− . Furthermore, for any w ∈ C+ , no root of Pw (z) = 0 can lie on R, because
hm (z) ∈ R ∪ {∞} for all z ∈ R. Since C+ is connected and the roots depend continuously on w
(the leading coefficient βm > 0 is independent of w), the number of roots in C+ is constant on C+
and therefore equals 1 for every w ∈ C+ . Thus the unique root ym (w) ∈ C+ is single-valued and
holomorphic on C+ with Im ym (w) > 0, extending ym (x) on (0, ∞). By Löwner’s theorem, ym is
operator monotone on (0, ∞).
Finally, for any general operator monotone g represented by (8), set βm := β +1/m > 0, replace
the measure µ on [0, ∞) by a finite positive discrete measure µm supported on (0, m] (shifting
any atom at 0 to t1R = 1/m and taking
Riemann sums on (0, m] with mesh 1/m), and define

t
1
gm (e) := c + βm e + (0,m] 1+t2 − e+t dµm (t). By dominated convergence against (1 + t2 )−1 dµ(t)
on (0, ∞), gm (e) → g(e) and hence hm (e) = e(λ + gm (e)) → x(e) pointwise for every e > 0. To
verify that ym (x) → y(x) pointwise on (0, ∞), fix any x > 0 and any η ∈ (0, y(x) − e0 ), and
set e− := y(x) − η > e0 and e+ := y(x) + η. Because x(·) is strictly increasing on (e0 , ∞) with
λ + g(e− ) > 0, we have 0 < x(e− ) < x < x(e+ ). Since gm (e− ) → g(e− ) and hm (e± ) → x(e± ), for
all sufficiently large m we have λ + gm (e− ) > 0 (hence e0,m < e− ) and hm (e− ) < x < hm (e+ ).
Strict monotonicity of hm on (e0,m , ∞) then forces e− < ym (x) < e+ , i.e., |ym (x) − y(x)| < η.
Thus ym → y pointwise on (0, ∞). Since the cone of operator monotone functions on (0, ∞) is
closed under pointwise convergence, y is operator monotone on (0, ∞) and hence on [0, ∞).
Theorem 4.2 (Spectral-norm inequality for all operator-decreasing functions and all n ≥ 1).
Let n ≥ 1, let H ∈ Mn (C) be any Hermitian matrix, let E ∈ Mn (C) be positive definite, and let
ϕ : (0, ∞) → R be operator-decreasing (that is, −ϕ is operator monotone on (0, ∞)). Then
λ1 HEH + ϕ(E) ≥ λ1 E 1/2 H 2 E 1/2 + ϕ(E) .


(9)


Proof. Set P := HEH + ϕ(E) and Q := E 1/2 H 2 E 1/2 + ϕ(E). Since HEH ≥ 0, we have
λ1 (P ) ≥ λ1 (ϕ(E)). Fix any λ > λ1 (P ); then λ > λ1 (ϕ(E)), so λI − ϕ(E) > 0. Define the positive
definite matrices
D := λI − ϕ(E)

−1/2

> 0,

X := ED−2 = E λI − ϕ(E) > 0,


K := E 1/2 HD.

Since P ≤ λI, we have HEH ≤ λI − ϕ(E) = D−2 , which is equivalent to K ∗ K = DHEHD ≤ I,
i.e., ∥K∥∞ ≤ 1. Moreover, because D commutes with E,
KXK ∗ = (E 1/2 HD)(ED−2 )(DHE 1/2 ) = E 1/2 (HEH)E 1/2 ≤ E 1/2 D−2 E 1/2 = X.
Because g := −ϕ is operator monotone and λ + g(e) > 0 on the spectrum of E, Lemma 4.1
gives an operator monotone function y : [0, ∞) → [0, ∞) such that y(X) = E. Applying Hansen’s
inequality [6] (Ky(X)K ∗ ≤ y(KXK ∗ ) for every contraction K and every operator monotone
y : [0, ∞) → [0, ∞)) together with operator monotonicity of y yields
KEK ∗ = Ky(X)K ∗ ≤ y(KXK ∗ ) ≤ y(X) = E.
Conjugating by E −1/2 yields E −1/2 KEK ∗ E −1/2 ≤ I, that is, ∥E 1/2 K ∗ E −1/2 ∥∞ ≤ 1. Since H is
Hermitian and D commutes with E,
E 1/2 K ∗ E −1/2 = E 1/2 (DHE 1/2 )E −1/2 = DE 1/2 H.
Therefore (DE 1/2 H)(DE 1/2 H)∗ = DE 1/2 H 2 E 1/2 D ≤ I, which is equivalent to E 1/2 H 2 E 1/2 ≤
D−2 = λI − ϕ(E), i.e., Q ≤ λI. Thus λ1 (Q) ≤ λ. Letting λ ↓ λ1 (P ) establishes (9).
9


Corollary 4.3 (Complete all-(n, p) resolution of the spectral-norm case). Let n ≥ 1.
(a) For all positive definite A, B ∈ Mn (C) and every operator monotone function f : (0, ∞) → R,
λ1 A2 + f (|BA|2 ) ≥ λ1 A2 + f (|AB|2 ) .


If f : [0, ∞) → R is operator monotone and continuous at 0 (in particular f (s) = sp/2 for
0 < p ≤ 2), then the same inequality holds for all positive semidefinite A, B ∈ Mn (C); thus
∥A2 + |BA|p ∥∞ ≥ ∥A2 + |AB|p ∥∞ for all n ≥ 1 and all 0 < p ≤ 2.
(b) For every n ≥ 3, the inequality ∥A2 + |BA|p ∥∞ ≥ ∥A2 + |AB|p ∥∞ holds for all positive
semidefinite A, B ∈ Mn (C) if and only if 0 < p ≤ 2.
Proof. (a) For positive definite A, B > 0, apply Proposition 2.1(a) and Theorem 4.2 with ϕ(e) =
f (1/e), which is operator-decreasing because f is operator monotone on (0, ∞). When f is
continuous at 0, the positive semidefinite case follows by replacing A, B with A + εI, B + εI and
letting ε → 0+ . Part (b) combines part (a) with Theorem 3.2(b).
Proposition 4.4 (Dual minimum-eigenvalue inequality above max ϕ(E)). Under the hypotheses
of Theorem 4.2, if λn (HEH + ϕ(E)) > λ1 (ϕ(E)), then
λn HEH + ϕ(E) ≤ λn E 1/2 H 2 E 1/2 + ϕ(E) .


e := (λI − ϕ(E))1/2 > 0, and P ≥ λI
Proof. Fix any λ with λ1 (ϕ(E)) < λ < λn (P ). Then D
2
e
e := H −1 (Hermitian), E
e := E −1 ,
implies HEH ≥ D > 0, so H is invertible. Setting H
−1
−2
−1
1/2
e 2 is
e := E
eD
e
f := E
e H
e D,
e the condition HEH ≥ D
= (E(λI − ϕ(E))) = X , and K
X
eH
eE
eH
eD
e ≤ I, i.e., ∥K∥
f ∞ ≤ 1, and gives
equivalent to D
fX
eK
f∗ = E
e 1/2 H
eE
eH
eE
e 1/2 ≤ E
eD
e −2 = X.
e
K

With y from Lemma 4.1, define ye(s) := 1/y(1/s) for s > 0. Since matrix inversion reverses the
Löwner order, ye is operator monotone on (0, ∞) (extending continuously to [0, ∞) with ye(0) ≥ 0),
e = y(X)−1 = E −1 = E.
e By Hansen’s inequality, K
fE
eK
f∗ ≤ ye(K
fX
eK
f∗ ) ≤ E,
e hence
and ye(X)
1/2
1/2
∗
−1/2
1/2
2
1/2
2
e
e
e
e
f
e
e
∥DE H∥∞ = ∥E K E
∥∞ ≤ 1, which is equivalent to E H E
≥ D , i.e., Q ≥ λI.
Letting λ ↑ λn (P ) completes the proof.
In dimension n = 3, Theorem 5.3(b) below shows that (2) over Hermitian H is governed solely
by the scalar dual-convexity inequalities (11). The next proposition shows that in dimension
n = 4, scalar dual-convexity on every triple is strictly insufficient even for the top eigenvalue λ1 ,
demonstrating the genuine necessity of matrix-level operator monotonicity in Theorem 4.2.
Proposition 4.5 (Insufficiency of scalar dual-convexity in dimension n = 4). Let E4 :=
1/2
diag(1, 16, 256, 4096), E4 = diag(1, 4, 16, 64), and K4 := diag(270, 255, 15, 0). Then:
(a) Every three-point subset {i < j < m} ⊂ {1, 2, 3, 4} satisfies the sharp n = 3 dual-convexity
inequalities
−1
e−1
ej − ei
ki − kj
i − ej
≤
≤ −1
,
em − ej
kj − km
ej − e−1
m
yet no operator-decreasing function ϕ : (0, ∞) → R interpolates ϕ(ei ) = ki .
(b) For the real symmetric matrix
−5 70
0
0

1 
 70 −13 −16 1 
H4 :=

,
20  0 −16 −1 −6
0
1
−6 −2




10





−1
 17 
 
w4 :=   ,
 2 
10

τ4 := 503,


1/2

1/2

the matrices P4 = H4 E4 H4 + K4 and Q4 = E4 H42 E4 + K4 satisfy τ4 I − P4 > 0 (leading
10221 42984223 57771485749
principal minors 591
> 0) and w4T Q4 w4 /∥w4 ∥2 = 79570317
16 , 16 , 1250 ,
31250
157600 > 503 =
79272800
,
so
λ
(P
)
<
503
<
λ
(Q
)
(numerically
λ
(P
)
≈
501.9094
<
504.9803
≈ λ1 (Q4 )).
1 4
1
4
1 4
157600
Proof. (a) The four triples (1, 2, 3), (2, 3, 4), (1, 2, 4), (1, 3, 4) have ratios (ki −kj )/(kj −km ) equal to
1/16, 16, 1/17, and 17, lying respectively in the intervals [1/16, 16], [1/16, 16], [1/272, 256/17], and
[17/256, 272]. On the other hand, if g = −ϕ were operator monotone on (0, ∞) with g(ei ) = −ki ,
then g is concave on (0, ∞) and satisfies (g(16) − g(1))/(16 − 1) = 1 = (g(256) − g(16))/(256 − 16).
By the integral representation (8), any non-affine operator monotone function is strictly concave
on (0, ∞), so g would have to be affine (g(e) = e − 271), contradicting g(4096) = 0 ̸= 3825. (b) All
four leading principal minors of τ4 I − P4 and the Rayleigh quotient of Q4 at w4 are exact rational
identities (also checked in verify/verify_zero_float.py and lean/LinConj43.lean), yielding
λ1 (P4 ) < 503 < λ1 (Q4 ).

5

Master XY /Y X Majorization Theorem, Exact n = 3 Characterization, Low-Rank Rigidity, and Universal Frobenius Domination

We now establish full eigenvalue majorization (2) for the entire two-parameter affine-reciprocal
family ϕ(e) = a2 e−1 − b2 e + c in all dimensions n ≥ 1 via a five-line isospectral factorization, and
deduce exact global characterizations for n = 3, p = 2, p = −2, n ≤ 2, and rank(B) ≤ 1.
Theorem 5.1 (Master affine-reciprocal majorization theorem). Let n ≥ 1, let H ∈ Mn (C) be any
Hermitian matrix, let E ∈ Mn (C) be positive definite, and let a, b ≥ 0 and c ∈ R. Then
λ HEH + a2 E −1 − b2 E + cI ≻ λ E 1/2 H 2 E 1/2 + a2 E −1 − b2 E + cI .


(10)


Proof. Shifting both sides by −cI preserves majorization, so we may assume c = 0. Set P :=
HEH + a2 E −1 − b2 E and Q := E 1/2 H 2 E 1/2 + a2 E −1 − b2 E, and define
X := HE 1/2 + bE 1/2 + iaE −1/2 ,

Y := E 1/2 H − bE 1/2 − iaE −1/2 .

Direct expansion gives
XY + 2iabI = P + WP ,

WP := b(EH − HE),

Y X + 2iabI = Q + iWQ ,

WQ := a E 1/2 HE −1/2 − E −1/2 HE 1/2 .


Because H and E are Hermitian, WP∗ = −WP is skew-Hermitian, so Re(XY + 2iabI) = 12 ((XY +
2iabI) + (XY + 2iabI)∗ ) = P . Similarly WQ∗ = −WQ , so iWQ is Hermitian and therefore
Y X + 2iabI = Q + iWQ is Hermitian with all eigenvalues real. Since XY and Y X have identical
spectra, the eigenvalues of XY + 2iabI are identical to those of Q + iWQ (and in particular real).
Applying Schur’s inequality Re λ(M ) ≺ λ(Re M ) (which follows from Schur triangularization
M = U T U ∗ and the Schur and Horn theorem on Re T ) to M = XY + 2iabI yields
λ(Q + iWQ ) = Re λ(XY + 2iabI) ≺ λ Re(XY + 2iabI) = λ(P ).


Replacing a by −a leaves P and Q unchanged while negating iWQ , giving λ(Q − iWQ ) ≺ λ(P ).
Finally, since Q = 12 ((Q + iWQ ) + (Q − iWQ )), Ky Fan’s majorization inequality for sums of
Hermitian matrices gives
1
1
λ(Q) ≺ λ(Q + iWQ ) + λ(Q − iWQ ) ≺ λ(P ).
2
2
Corollary 5.2 (Global majorization at p = 2 and p = −2). Let n ≥ 1.
11


(a) For all positive semidefinite A, B ∈ Mn (C), λ(A2 + |BA|2 ) ≻ λ(A2 + |AB|2 ), recovering the
k = 1 case of Lin and Wolkowicz [8, Corollary 2.3].
(b) For all positive definite A, B ∈ Mn (C), λ(A2 − |BA|−2 ) ≻ λ(A2 − |AB|−2 ).
Proof. Apply Proposition 2.1(a) and Theorem 5.1 with (a, b, c) = (1, 0, 0) for (a) (extending to
singular A, B ≥ 0 by continuity) and (a, b, c) = (0, 1, 0) for (b).
Theorem 5.3 (Complete exact characterization in dimension n = 3). (a) In dimension n = 3,
Lin’s Conjecture 1.1 holds for all positive semidefinite matrices A, B ∈ M3 (C) if and only if
0 < p ≤ 2.
(b) More generally, let E = diag(e1 , e2 , e3 ) with 0 < e1 < e2 < e3 and K = diag(k1 , k2 , k3 ) with
k1 > k2 > k3 . Then λ(HEH + K) ≻ λ(E 1/2 H 2 E 1/2 + K) holds for every Hermitian matrix
H ∈ M3 (C) if and only if
k1 − k2
e−1 − e−1
e2 − e1
2
≤
≤ 1−1
.
e3 − e2
k2 − k3
e2 − e−1
3

(11)

Proof. (b) Sufficiency. Suppose (11) holds. Solve the 2 × 2 linear system
−1
k1 − k2 = α(e−1
1 − e2 ) + β(e2 − e1 ),

−1
k2 − k3 = α(e−1
2 − e3 ) + β(e3 − e2 ).

−1
−1
−1
Its determinant is (e−1
1 −e2 )(e3 −e2 )−(e2 −e3 )(e2 −e1 ) = (e2 −e1 )(e3 −e2 )(e3 −e1 )/(e1 e2 e3 ) > 0.
By Cramer’s rule, α ≥ 0 if and only if (k1 − k2 )(e3 − e2 ) ≥ (k2 − k3 )(e2 − e1 ), which is the left
−1
−1
−1
inequality of (11), and β ≥ 0 if and only if (k1 − k2 )(e−1
2 − e3 ) ≤ (k2 − k3 )(e1 − e2 ), which
−1
−1
is the right inequality of (11). Setting c := k1 − αe1 + βe1 yields K = αE − βE + cI with
α, β ≥ 0, and Theorem 5.1 gives λ(HEH + K) ≻ λ(E 1/2 H 2 E 1/2 + K) for all Hermitian H.
Necessity over Hermitian H. Consider the indefinite real symmetric tridiagonal matrix

0 x 0


H = x 0 y  ,
0 y 0




x2 = R(e3 − e2 ) + δ,

y 2 = R(e2 − e1 ),

with R > 0 large and δ ∈ R fixed. Both P = HEH + K and Q = E 1/2 H 2 E 1/2 + K decouple into
a 1 × 1 block at index 2 and a 2 × 2 block on indices {1, 3}:
!

P22 = x e1 + y e3 + k2 ,
2

2

Q22 = (x + y )e2 + k2 ,
2

2

P13 =

x2 e2 + k1
xye2
,
2
xye2
y e2 + k3

Q13 =

!
√
x2 e1 + k1 xy e1 e3
√
.
xy e1 e3 y 2 e3 + k3

Setting L := (e3 − e1 )e2 , exact quadratic-formula expansion of the 2 × 2 blocks P13 and Q13 as
R → ∞ gives
P22 = RL + δe1 + k2 ,

λ1 (P13 ) = RL + δe2 + cP + O(R−1 ),

Q22 = RL + δe2 + k2 ,

λ1 (Q13 ) = RL + δe1 + cQ + O(R−1 ),

where
cP :=

(e3 − e2 )k1 + (e2 − e1 )k3
,
e3 − e1

cQ :=

(e3 − e2 )e1 k1 + (e2 − e1 )e3 k3
.
(e3 − e1 )e2

Choose δ := (k2 −cP )/(e2 −e1 ), so that δe1 +k2 = δe2 +cP and hence λ1 (P ) = RL+δe1 +k2 +O(R−1 ).
Then:

12


2 )−(e2 −e1 )e3 (k2 −k3 )
> 0, so
• If the right inequality of (11) fails, then cQ − k2 = (e3 −e2 )e1 (k1 −k
(e3 −e1 )e2
−1
λ1 (Q) − λ1 (P ) ≥ λ1 (Q13 ) − λ1 (P ) = cQ − k2 + O(R ) > 0 for large R.
3 −e2 )(k1 −k2 )
• If the left inequality of (11) fails, then k2 − cP = (e2 −e1 )(k2 −ke33)−(e
> 0, so
−e1
−1
−1
λ1 (Q) − λ1 (P ) ≥ Q22 − λ1 (P ) = δ(e2 − e1 ) + O(R ) = k2 − cP + O(R ) > 0 for large
R. (For instance, at E = diag(1, 4, 16) and K = −E 2 = diag(−1, −16, −256), taking
x = 7, y = 3 yields 215I − P > 0 while Q22 = 216 > 215.)

Note that this tridiagonal family is indefinite and characterizes the wider Hermitian domain of
part (b); for positive definite (A, B) in part (a), necessity relies on the strictly positive definite
construction of Theorem 3.2.
(a) For 0 < p ≤ 2, e 7→ e−p/2 is convex in e and s 7→ sp/2 is concave in s = 1/e, so (11)
holds for every triple 0 < e1 < e2 < e3 (the case of repeated ei follows by continuity). By
Proposition 2.1(a) and part (b), (1) holds for all A, B > 0 in M3 (C), and hence for all A, B ≥ 0
by continuity. Conversely, for every p > 2, Theorem 3.2 disproves (1) for strictly positive definite
A, B ∈ M3 (C).
Theorem 5.4 (Universal spectral-projection domination, Frobenius inequality, and n ≤ 2). Let
A, B ∈ Mn (C) be positive semidefinite matrices.
(a) If A, B > 0 and BA = ni=1 σi ui vi∗ is a singular value decomposition with σ1 ≥ · · · ≥ σn > 0,
then for every k ∈ {1, . . . , n},
P

k
X

⟨vi , A2 vi ⟩ ≥

i=1

k
X

(12)

⟨uj , A2 uj ⟩.

j=1

(b) For all positive semidefinite A, B ∈ Mn (C) and every non-decreasing function f : [0, ∞) → R,
Tr A2 f (|BA|) ≥ Tr A2 f (|AB|) .


In particular, ∥A2 + |BA|p ∥2 ≥ ∥A2 + |AB|p ∥2 holds for all n ≥ 1 and all p > 0.
(c) For n ≤ 2 and every non-decreasing f : [0, ∞) → R, λ(A2 + f (|BA|)) ≻ λ(A2 + f (|AB|)); in
particular, Conjecture 1.1 holds for n ≤ 2 and all p > 0.
Proof. (a) With BA = U DV ∗ (D = diag(σ1 , . . . , σn ) > 0), we have BAvj = σj uj and ABui = σi vi .
Defining Gij := ⟨vi , Auj ⟩, Hermiticity of ABA yields
σj Gij = ⟨vi , A(BAvj )⟩ = ⟨vi , (ABA)vj ⟩ = ⟨vj , (ABA)vi ⟩ = σi Gji .
Hence for all 1 ≤ i < j ≤ n, since σi ≥ σj > 0, we have σj |Gij | = σi |Gji | and thus |Gij | ≥ |Gji |.
By Parseval’s identity in the orthonormal bases {uj } and {vi },
⟨vi , A2 vi ⟩ = ∥Avi ∥2 =

n
X

⟨uj , A2 uj ⟩ = ∥Auj ∥2 =

|Gij |2 ,

j=1

n
X

|Gij |2 .

i=1

Summing over 1 ≤ i ≤ k and cancelling the symmetric square 1 ≤ i, j ≤ k yields
k
X
i=1

⟨vi , A2 vi ⟩ −

k
X

⟨uj , A2 uj ⟩ =

j=1

k
n
X
X


i=1 j=k+1

(b) Assume first that A, B > 0. Because |BA| =
summation together with (12) gives
Tr A2 f (|BA|) − Tr A2 f (|AB|) =

|Gij |2 − |Gji |2 ≥ 0.

n−1
X

Pn
∗
∗
i=1 σi vi vi and |AB| =
j=1 σj uj uj , Abel

Pn

k
X

f (σk ) − f (σk+1 )

i=1

k=1

13

⟨vi , A2 vi ⟩ − ⟨ui , A2 ui ⟩ ≥ 0,


using ni=1 ⟨vi , A2 vi ⟩ = Tr(A2 ) = nj=1 ⟨uj , A2 uj ⟩. Now let A, B ≥ 0 be arbitrary positive
semidefinite matrices and let f : [0, ∞) → R be any (possibly discontinuous) non-decreasing
function. First select a continuous piecewise-linear non-decreasing function f˜: [0, ∞) → R
that agrees with f on the finite spectrum σ(|BA|) = σ(|AB|), so that f˜(|BA|) = f (|BA|) and
f˜(|AB|) = f (|AB|) identically. Next apply the positive definite inequality already established
to f˜ and the perturbations Aε := A + εI > 0, Bε := B + εI > 0, and let ε → 0+ ; continuity
of f˜ yields Tr(A2 f˜(|BA|)) ≥ Tr(A2 f˜(|AB|)), hence Tr(A2 f (|BA|)) ≥ Tr(A2 f (|AB|)). Setting
f (s) = sp (p > 0) and expanding ∥A2 + |BA|p ∥22 = Tr(A4 ) + Tr(|BA|2p ) + 2 Tr(A2 |BA|p ) yields
∥A2 + |BA|p ∥2 ≥ ∥A2 + |AB|p ∥2 since Tr(|BA|2p ) = Tr(|AB|2p ).
(c) For n = 2, P = A2 + f (|BA|) and Q = A2 + f (|AB|) have equal trace λ1 (P ) + λ2 (P ) =
λ1 (Q) + λ2 (Q), while part (b) gives λ1 (P )2 + λ2 (P )2 = Tr(P 2 ) ≥ Tr(Q2 ) = λ1 (Q)2 + λ2 (Q)2 ,
which is equivalent to (λ1 (P ) − λ2 (P ))2 ≥ (λ1 (Q) − λ2 (Q))2 , i.e., λ1 (P ) ≥ λ1 (Q) and hence
λ(P ) ≻ λ(Q).
P

P

Theorem 5.5 (Complete resolution for rank(B) ≤ 1, all n ≥ 1, all p > 0). Let A, B ∈ Mn (C) be
positive semidefinite matrices with rank(B) ≤ 1. Then
λ(A2 + |BA|p ) ≻ λ(A2 + |AB|p )

for all p > 0.

Proof. If B = 0 or AB = 0, then |BA| = |AB| = 0 and equality holds. Otherwise, write
B = bb∗ with b ∈ Cn \ {0} and Ab =
̸ 0. Then |BA|2 = AB 2 A = ∥b∥2 (Ab)(Ab)∗ and |AB|2 =
2
2
∗
BA B = ∥Ab∥ bb , both of rank 1 with common nonzero eigenvalue σ 2 := ∥b∥2 ∥Ab∥2 > 0. Setting
γ := σ p > 0 and the unit vectors u := b/∥b∥ and v := Ab/∥Ab∥, we have
A2 + |BA|p = A2 + γvv ∗ ,

A2 + |AB|p = A2 + γuu∗ .

By unitary invariance, work in an eigenbasis of A2 = diag(a1 , . . . , an ) with a1 ≥ · · · ≥ an ≥ 0. By
density and continuity of eigenvalues, it suffices to prove majorization when a1 > a2 > · · · > an > 0
P
P
and qi := |ui |2 > 0 for all i. Then ni=1 qi = 1, ā := ni=1 ai qi > 0, and ri := |vi |2 = ai qi /ā > 0.
Let µ1 > · · · > µn and ν1 > · · · > νn denote the eigenvalues of A2 + γvv ∗ and A2 + γuu∗ ,
respectively. By Cauchy interlacing, both µk and νk lie strictly inside the k-th open interval Ik
(where I1 = (a1 , ∞) and Ik = (ak , ak−1 ) for 2 ≤ k ≤ n), and are the unique roots in Ik of the
strictly increasing secular functions
fr (λ) :=

n
X

ri
1
=− ,
a −λ
γ
i=1 i

Because ai = (ai − λ) + λ and

fq (λ) :=

n
X

qi
1
=− .
a −λ
γ
i=1 i

i=1 qi = 1, we have the exact identity

Pn

fr (λ) =

n
1X
ai qi
1 + λfq (λ)
=
.
ā i=1 ai − λ
ā

Evaluating at λ = νk , where fq (νk ) = −1/γ, gives
fr (νk ) − fr (µk ) = fr (νk ) +

1
1 − νk /γ
1
γ + ā − νk
=
+ =
.
γ
ā
γ
āγ

Since fr is strictly increasing on Ik , it follows that µk ≥ νk if and only if νk ≥ γ + ā, and
µk ≤ νk if and only if νk ≤ γ + ā. Because ν1 > ν2 > · · · > νn is strictly decreasing (with
ν1 ≥ ⟨u, (A2 + γuu∗ )u⟩ = ā + γ), there exists a single index m ∈ {1, . . . , n} such that µk ≥ νk for
P
all k ≤ m and µk ≤ νk for all k > m. Together with the trace equality nk=1 (µk − νk ) = 0, this
Pk
single-crossing property implies i=1 (µi − νi ) ≥ 0 for k ≤ m (a sum of non-negative terms) and
Pk
Pn
i=1 (µi − νi ) = −
i=k+1 (µi − νi ) ≥ 0 for k > m (the negative of a sum of non-positive terms).
Hence µ ≻ ν.
14


6

Machine-Checked Verification and Remaining Open Problem

All exact algebraic factorizations, rational Sylvester-minor certificates, and high-precision numerical
checks accompanying this paper are publicly available in the companion MIT-licensed repository
and verified across five independent layers:
1. Zero-float symbolic and rational certification (verify/verify_zero_float.py, AST-checked
with zero float literals, zero float casts, and zero floating-point imports): verifies over Q and
Q[θ] the exact factorizations (5), (6), and (7), the general three-point reciprocal-concavity
factorization, the Sylvester minors and Rayleigh quotients of Propositions 3.3 and 4.5 and
the n = 3 lower-bound witness, the XY /Y X identities of Theorem 5.1, and the rank-1
secular identity of Theorem 5.5.
2. 50-digit arbitrary-precision verification (verify/hp_check.py): reconstructs (A, B) > 0
directly from HI , HII at p = 4, confirms Proposition 2.1 to < 10−45 , and tests Families I
and II across p ∈ {2.01, 2.05, 2.5, 3, 4, 6, 10} as well as the affirmative theorems in dimensions
up to n = 4.
3. Adversarial test suite (tests/test_lin_conj43.py): runs under pytest -W error with
AST zero-float enforcement and negative controls verifying threshold sensitivity, absence
of violation at p = 2, Löwner matrix indefiniteness for Proposition 4.5, and necessity of
Hermiticity of H in Theorem 5.1.
4. Lean 4.36.0 Init-only formalization (lean/LinConj43.lean, compiled under the flag
-DwarningAsError=true with zero sorry, zero admit, zero native_decide, and axioms
contained in {propext, Quot.sound}): mechanizes the universal 3 × 3 trace equality, the
spectral-projection kernel inequality, the universal strict negativity of ∆I (a/b) and ∆II (a/b)
for all positive integers a, b with 4a < b, the n = 3 dual-convexity cone non-negativity, and
all four cleared-denominator Sylvester-minor and Rayleigh certificates.
In light of Theorems 3.2, 4.2, 5.1, 5.3, 5.4, and 5.5, together with Proposition 4.4 (which
covers k = n − 1 conditionally when λn (P ) > λ1 (ϕ(E))), the sole remaining open regime of Lin’s
Conjecture 4.3 consists of intermediate Ky Fan sums 2 ≤ k ≤ n − 2 and the unconditional bottom
eigenvalue (k = n − 1 when λn (P ) ≤ λ1 (ϕ(E))) in dimensions n ≥ 4 for 0 < p < 2:
Open Problem 6.1. Let n ≥ 4, let H ∈ Mn (C) be Hermitian, let E ∈ Mn (C) be positive
definite, and let ϕ : (0, ∞) → R be operator-decreasing (in particular, ϕ(e) = e−p/2 for 0 < p < 2,
corresponding to Conjecture 1.1 via Proposition 2.1). Does the full eigenvalue majorization
λ(HEH + ϕ(E)) ≻ λ(E 1/2 H 2 E 1/2 + ϕ(E)) hold for all intermediate Ky Fan indices 2 ≤ k ≤ n − 1
(including k = n − 1 without the condition λn (P ) > λ1 (ϕ(E)) of Proposition 4.4)?
Extensive numerical optimization (with 50-digit checks up to n = 5 and spectral condition
ratios up to 106 ) supports an affirmative answer to Open Problem 6.1, while Proposition 4.5 shows
that any proof for n ≥ 4 must make essential use of operator monotonicity rather than three-point
dual-convexity.

References
[1] K. M. R. Audenaert, A determinantal inequality for the geometric mean with an application in
diffusion tensor imaging, arXiv:1502.06902v2 (2015).
[2] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics, vol. 169, Springer, New York,
1997.
[3] M. M. Ghabries, A log-majorization inequality for normal matrices with applications to
determinantal inequalities and geometric means, arXiv:2607.21163 (2026).
15


[4] M. M. Ghabries, H. Abbas, B. Mourad, and A. Assi, On a determinantal inequality of Lin,
Linear Algebra Appl. 605 (2020), pp. 66 to 75.
[5] M. M. Ghabries, H. Abbas, B. Mourad, and A. Assi, New log-majorization results concerning
eigenvalues of Hermitian matrices and some applications, Linear Multilinear Algebra 71 (2023),
pp. 1070 to 1082.
[6] F. Hansen, An operator inequality, Math. Ann. 246 (1980), pp. 249 to 250.
[7] M. Lin, On a determinantal inequality arising from diffusion tensor imaging, Commun.
Contemp. Math. 19(5) (2017), 1650044 (6 pp.); arXiv:1604.04141.
[8] M. Lin and H. Wolkowicz, An eigenvalue majorization inequality for positive semidefinite block
matrices, Linear Multilinear Algebra 60 (2012), pp. 1365 to 1368.
[9] M. Uchiyama, Operator monotone functions, positive definite kernels and majorization, Proc.
Amer. Math. Soc. 138 (2010), pp. 1985 to 1996.

16
