# Exterior-Power Operator-Jensen Capacity Reduction, Quantitative Schur-Ostrowski Stability of Conditional Bernoulli KL Divergence, and Quantitative Bapat-Gurvits Mixed Discriminant Inequalities

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1PNT6T3FZ49QC8WS/](https://airr.science/papers/ARR-2026-1PNT6T3FZ49QC8WS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1PNT6T3FZ49QC8WS/ARR-2026-1PNT6T3FZ49QC8WS-v1.pdf](https://airr.science/papers/ARR-2026-1PNT6T3FZ49QC8WS/ARR-2026-1PNT6T3FZ49QC8WS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1PNT6T3FZ49QC8WS` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Combinatorics, Linear Algebra, Quantum Information
- **Keywords:** mixed discriminant, permanent, Bapat-Gurvits inequality, van der Waerden stability, operator Jensen inequality, exterior power, conditional Bernoulli, Schur-Ostrowski, real-stable polynomials, local central limit theorem
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261pnt6t3fz49qc8ws.v1](https://n2t.net/ark:/77985/a1arr20261pnt6t3fz49qc8ws.v1)

## How to Cite

> Lluis Eriksson (2026). Exterior-Power Operator-Jensen Capacity Reduction, Quantitative Schur-Ostrowski Stability of Conditional Bernoulli KL Divergence, and Quantitative Bapat-Gurvits Mixed Discriminant Inequalities. AIRR.SCIENCE, ARR-2026-1PNT6T3FZ49QC8WS (v1). https://airr.science/papers/ARR-2026-1PNT6T3FZ49QC8WS/

```bibtex
@article{arr_2026_1pnt6t3fz49qc8ws,
  author  = {Lluis Eriksson},
  title   = {{Exterior-Power Operator-Jensen Capacity Reduction, Quantitative Schur-Ostrowski Stability of Conditional Bernoulli KL Divergence, and Quantitative Bapat-Gurvits Mixed Discriminant Inequalities}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1PNT6T3FZ49QC8WS (v1)},
  url     = {https://airr.science/papers/ARR-2026-1PNT6T3FZ49QC8WS/},
}
```

## Abstract

We prove a non-commutative, exterior-power generalization of Gurvits's single-step Bethe-Schrijver capacity reduction and apply it to establish all-dimension quantitative stability bounds for Bapat-Gurvits's mixed discriminant inequality. For positive semidefinite matrices A_1,...,A_m in H_d^+ summing to I_d with tr(A_k)=r_k and tr(A_m)=r in {1,...,d-1}, combining Davis-Choi-Hansen-Pedersen operator concavity of log with a Peierls-Bogoliubov inequality on the r-th exterior power cancels tr(A_m log M) identically and gives Cap_{(r_1,...,r_{m-1})}(q^(r)) >= Psi_{d,r}(lambda(A_m)) = exp(-D_KL(nu^* || Bern(lambda(A_m)))). Using the exact envelope gradient and Newton's inequality on d-2 variables, we prove the quantitative Schur-Ostrowski bound (d_i - d_j) log Psi_{d,r}(a) >= ((d-1)/(r(d-r)))(a_i - a_j), integrating to log(Psi_{d,r}(a)/Psi_{d,r}((r/d)1)) >= ((d-1)/(2r(d-r))) ||a - (r/d)1||_2^2 on the hypersimplex Delta_{d,r}. Combined with Gurvits's capacity theorem, this yields all-n quantitative stability for mixed discriminants on Q_n(C) with respect to n!/n^n, all-(d,r) repeated-block mixed discriminant stability, and a high-deviation bound on B_n for n >= 10. We also establish a multi-step block extension with an augmentation-matrix capacity bound on B_n, an exact additively separable expansion on Q_3(C) giving both the sharp constant c_3 = 1/4 and non-commutative Lih-Wang monotonicity for n=3, and a local-central-limit-theorem limit per(B otimes J_m)/((km)!/(km)^{km}) -> det_{V_0}(I_k - B^T B)^{-1/2} for every fully indecomposable B in B_k. Companion exact-rational SymPy (6/6 AST-audited suites) and Init-only Lean 4.36.0 (41 theorems, 0 sorryAx, 0 Classical.choice) artifacts verify the algebraic identities, discrete inequalities, and rational certificates.

## Full Text

Exterior-Power Operator-Jensen Capacity Reduction,
Quantitative Schur–Ostrowski Stability of Conditional
Bernoulli
KL Divergence, and Quantitative Bapat–Gurvits
Mixed Discriminant Inequalities
Lluís Eriksson
December 8, 2026

Abstract
We prove a non-commutative, exterior-power generalization of Gurvits’s single-step Bethe–
Schrijver capacity reduction and apply it to establish all-dimension quantitative stability bounds
for Bapat–Gurvits’s mixed discriminant inequality. First, for any positive semidefinite matrices
A1 , . . . , A m ∈ H +
d summing to Id with rk = tr(Ak ) > 0 and r = rm ∈ {1, . . . , d − 1}, we
combine the Davis–Choi–Hansen–Pedersen
operator concavity of log with a Peierls–Bogoliubov
Vr d
C so that the non-commutative trace term tr(Am log M ) cancels identically,
inequality on
yielding


m
X


1
 ≥ Ψd,r λ(Am )
x k Ak
Cap(r1 ,...,rm−1 )  ∂xrm det
r!
k=1
xm =0


∗(r)
:= exp − DKL νλ(Am ) ∥ Bern(λ(Am )) ,

∗(r)
where νa is the maximum-entropy conditional Bernoulli distribution on [d]
with marginals
r
a. Second, using the exact envelope gradient ∂ai log Ψd,r (a) = log(er−1 (w−i )/er (w−i )) and
Newton’s inequality on d − 2 variables, we prove the quantitative Schur–Ostrowski bound
d−1
(∂ai − ∂aj ) log Ψd,r (a) ≥ r(d−r)
(ai − aj ) for ai ≥ aj , integrating to log(Ψd,r (a)/Ψd,r ( dr 1)) ≥
d−1
r
2
2r(d−r) ∥a − d 1∥2 on the hypersimplex ∆d,r (within (d − 1)/d of the local Hessian). Together
with Gurvits’s capacity theorem, this yields all-n quantitative stability for mixed discriminants
on the quantum Birkhoff polytope Qn (C),
!
2
1
n!
n!
Ψn (λ(Ak ))
1
Dn (A1 , . . . , An ) ≥ n max
≥ n exp
max Ak − In
,
n 1≤k≤n
g(n)
n
2 1≤k≤n
n
F
all-(d, r) repeated-block mixed discriminant stability, and (on Bn , for n ≥ 10 and ∥A − Jn ∥2F ≥
2 log(2πn)) a high-deviation bound with exponent 14 . We also establish a multi-step block
extension with an augmentation-matrix capacity bound on Bn , an exact additively separable expansion on Q3 (C) yielding both the sharp stability constant c3 = 14 and noncommutative Lih–Wang monotonicity for n = 3, and a local-central-limit-theorem evaluation
per(B⊗Jm )
−1/2
T
limm→∞ (km)!/(km)
for every fully indecomposable B ∈ Bk . Comkm = detV0 (Ik − B B)
panion scripts in exact rational SymPy and Lean 4.36.0 verify the underlying algebraic identities,
discrete inequalities, and rational test certificates.

Contents
1 Introduction and Main Results

2
1


2 Proof of Theorem 1.1: Exterior-Power Operator-Jensen Reduction

6

3 Proof of Theorem 1.2: Quantitative Schur–Ostrowski Stability and Spectral
Geometry
8
4 Proof of Theorem 1.3: Quantitative Bapat–Gurvits and Repeated-Block Stability
9
5 Proof of Theorem 1.5: Multi-Step Block Operator-Jensen Duality

11

6 Proof of Theorem 1.6: Exact Q3 (C) Benchmark and Block-Blowup Law

11

7 Companion Symbolic and Formal Algebraic Verification

15

8 Open Problems

15

1

Introduction and Main Results

The lower-bound theory of permanents and mixed discriminants, initiated by van der Waerden [16]
and resolved qualitatively by Egorychev [7] and Falikman [8], sits at the crossroads of hyperbolic
and Lorentzian polynomials, operator scaling, convex duality, and negative dependence [2, 9, 10,
11, 4, 5, 1]. For an n-tuple A = (A1 , . . . , An ) of n × n complex Hermitian positive semidefinite
matrices (Ak ∈ H+
n ), the mixed discriminant is defined by
n
X
∂n
Dn (A1 , . . . , An ) :=
det
xk Ak
∂x1 · · · ∂xn
k=1

!

,
x1 =···=xn =0

so that Dn (In , . . . , In ) = n!, and when each Ak = diag(a1k , . . . , ank ) is diagonal, Dn (A1 , . . . , An ) =
per(A) recovers the permanent of the n × n nonnegative matrix A = (aik ). The quantum Birkhoff
polytope (doubly stochastic PSD tuples) is
(

Qn (C) :=

n
(A1 , . . . , An ) ∈ (H+
n ) : tr(Ak ) = 1 for all 1 ≤ k ≤ n,

n
X

)

Ak = I n ,

k=1

whose commutative slice of jointly diagonal tuples is the classical Birkhoff polytope Bn .
Bapat [2] conjectured and Gurvits [9, 10] proved the non-commutative van der Waerden
inequality: for every A ∈ Qn (C),
Dn (A1 , . . . , An ) ≥

n!
,
nn

(1)

with equality if and only if A1 = · · · = An = n1 In . Expanding Dn ( n1 In + εE1 , . . . , n1 In + εEn )
around the minimizer for traceless Hermitian perturbations Ek summing to 0 gives the isotropic
local second variation


Dn n1 In + εE


n!
= n
n

n
X
n
1+
ε2
∥Ek ∥2F + O(ε3 ) .
2(n − 1) k=1

!

On the classical Birkhoff polytope Bn , Gurvits’s column-wise Bethe–Schrijver bound [11] gives
Q
Q
Cap(∂xk pA |xk =0 ) ≥ Ψn (a·,k ) := ni=1 (1 − aik )1−aik and the full-matrix bound per(A) ≥ ni,j=1 (1 −
aij )1−aij ; combined with Gurvits’s capacity inequality [10], the single-column bound already yields
per(A) ≥ nn!n maxk Ψn (a·,k )/g(n) on Bn . However, Gurvits’s proof of [11] relies on Schrijver’s
combinatorial matching bound [15], which has no known non-commutative analogue for mixed
discriminants. Moreover, naive diagonal pinching in the eigenbasis of An replaces principal minors
2


det(S (i) ) by j̸=i Sjj , which increases qn−1 (x) by Hadamard’s inequality and therefore goes in
the wrong direction for a lower bound.
Q

Main results. We bypass diagonal pinching by working in the operator-monotone geometry
V
of B = Id − Am and lifting the differential reduction to the r-th exterior power r Cd . For
P
d ≥ 2 and 1 ≤ r ≤ d − 1, let ∆d,r := {a ∈ [0, 1]d : di=1 ai = r} be the (d, r)-hypersimplex, let
P
Q
er (z1 , . . . , zd ) = I∈([d]) i∈I zi , and define
r

Capa (er ) :=

er (z1 , . . . , zd )
,
Qd
ai
z1 ,...,zd >0
i=1 zi
inf

Ψd,r (a) := Capa (er )

(2)

d
Y
aai i (1 − ai )1−ai ,

(3)

i=1
(r)

with 00 = 1. By Legendre duality (Lemma 2.2), log Capa (er ) = Hmax (a) is the maximum Shannon
entropy of a distribution ν on [d]
r with marginals a, uniquely attained on int(∆d,r ) by the condi∗(r)

∗(r)

tional Bernoulli measure νa (I) = er (w)−1 i∈I wi . Thus Ψd,r (a) = exp(−DKL (νa
Q
reducing at r = 1 to Ψd,1 (a) = Ψd (a) = di=1 (1 − ai )1−ai .
Q

∥ Bern(a))),

Theorem 1.1 (All-(d, m, r) Exterior-Power Operator-Jensen Capacity Reduction). Let d ≥ 2,
Pm
m ≥ 2, and A1 , . . . , Am ∈ H+
k=1 Ak = Id , with rk := tr(Ak ) > 0 for 1 ≤ k ≤ m − 1 and
d satisfy
r := tr(Am ) ∈ {1, 2, . . . , d − 1}. Define the (d − r)-homogeneous polynomial
q

(r)

m
X
1 ∂r
(x1 , . . . , xm−1 ) :=
det
x k Ak
r! ∂xrm
k=1

!

.
xm =0

Then its (r1 , . . . , rm−1 )-weighted capacity satisfies
Cap(r1 ,...,rm−1 ) q (r)


:=


q (r) (x1 , . . . , xm−1 )
≥ Ψd,r λ(Am ) .
Qm−1 rk
x1 ,...,xm−1 >0
k=1 xk

inf

(4)

In particular, when m = d and (A1 , . . . , Ad ) ∈ Qd (C) (so r = r1 = · · · = rd = 1),








d
X
∂
x j Aj 
Cap
det
∂xk
j=1

 ≥ Ψd λ(Ak )


= det (Id − Ak )Id −Ak


∀k ∈ {1, . . . , d}.

xk =0

(5)

Theorem 1.2 (Quantitative Schur–Ostrowski Stability and Spectral Geometry of Ψd,r ). Let d ≥ 2
and 1 ≤ r ≤ d − 1.
(a) Exact envelope gradient: On int(∆d,r ), letting w ∈ Rd>0 realize Pν (r) [i ∈ I] = ai ,
w

∂
∂
−
∂ai ∂aj

!

log Ψd,r (a) = log

er−1 (w−i )er (w−j )
er (w−i )er−1 (w−j )

(1 ≤ i, j ≤ d).

(b) Quantitative Schur–Ostrowski inequality: For every a ∈ int(∆d,r ) and every pair i, j with
ai ≥ aj ,
!
∂
∂
d−1
−
log Ψd,r (a) ≥
(ai − aj ).
∂ai ∂aj
r(d − r)
(c) Global all-(d, r) stability: Consequently, Ψd,r is strictly Schur-convex on ∆d,r and satisfies,
for every a ∈ ∆d,r ,
Ψd,r (a) ≥

!  
r

d
r

r
d

r
1−
d
3

d−r

d−1
r 2
exp
a− 1
.
2r(d − r)
d 2
!

(6)


d
At a = dr 1, the exact Hessian of log Ψd,r on 1⊥ is r(d−r)
I1⊥ , so (6) matches the optimal local

constant up to the factor d−1
d → 1. At r = 1, log(Ψd (a)/g(d)) =
1
1
d1−m ) ≥ 2 ∥a − d 1∥22 .

P∞

Pd
1
m
m=2 m(m−1) ( i=1 ai −

(d) Hessian equivalence and boundary r ∈ {1, d − 1} convexity: On int(∆d,r ), the Hessian
∗(r)
of log Ψd,r on 1⊥ is D−1 − C + , where D = diag(ai (1 − ai )) and C = Cov(νa ). Thus
∇2 log Ψd,r (a) ⪰ 0 on 1⊥ if and only if λ2 (D−1/2 CD−1/2 ) ≥ 1 (equivalently, W = D − C
has Lorentzian signature (+, −, . . . , −)). For r ∈ {1, d − 1}, W = aaT − diag(a2 ) (or
(1 − a)(1 − a)T − diag((1 − a)2 )), proving global convexity and λ2 (D−1/2 CD−1/2 ) ≥ 1 by
Cauchy interlacing. In contrast, general r-homogeneous strongly Rayleigh measures fail
λ2 ≥ 1 (explicit product-of-blocks witness at d = 4, r = 2 with λ2 = 0).
Theorem 1.3 (Quantitative Bapat–Gurvits and Repeated-Block Stability wrt n!/nn ). Let g(k) :=


k−1
k

k−1

for k ≥ 2.

(a) All-n quantitative stability on Qn (C): For every n ≥ 2 and every (A1 , . . . , An ) ∈ Qn (C),
2
n!
1
Ψn (λ(Ak ))
n!
1
Dn (A1 , . . . , An ) ≥ n max
≥ n exp
max Ak − In
n 1≤k≤n
g(n)
n
2 1≤k≤n
n
F
n
2
1 X
n!
1
≥ n exp
Ak − In
n
2n k=1
n
F

!

!

(7)

.
(ℓ)

(ℓ)

(ℓ)
(ℓ) is
n
More generally, for any (A1 , . . . , An ) ∈ (H+
n ) with Cap(pA ) > 0, if Qk = ck G Ak G
any operator Sinkhorn scaling sequence converging to a limit point Q∗ ∈ Qn (C) (in particular,
if A1 , . . . , An ∈ H++
so an exact scaling Q∗ ∈ Qn (C) exists), then
n

Dn (A1 , . . . , An ) ≥

n!
Ψn (λ(Q∗k ))
Cap(p
)
max
.
A
1≤k≤n
nn
g(n)

(b) All-(d, r) repeated-block mixed discriminant stability: For every d ≥ 2, every 1 ≤ r ≤ d − 1,
Pd−r
and any A1 , . . . , Ad−r ∈ H+
d with tr(Ak ) = 1 and A∗ := Id −
k=1 Ak ⪰ 0 (tr(A∗ ) = r),
Dd A∗ /r, . . . , A∗ /r, A1 , . . . , Ad−r
|

{z
r


}

≥

d! Ψd,r (λ(A∗ ))
dd Ψd,r ( dr 1)

2
d−1
d!
r
A∗ − Id
≥ d exp
d
2r(d − r)
d
F

!

.

(8)

(c) High-deviation classical bound on Bn : For every n ≥ 10 and every A ∈ Bn satisfying
∥A − Jn ∥2F ≥ 2 log(2πn) (non-vacuous since maxA∈Bn ∥A − Jn ∥2F = n − 1 > 2 log(2πn) for
all n ≥ 10),


n!
1
per(A) ≥ n exp ∥A − Jn ∥2F .
n
4
Remark 1.4 (Comparison with Gurvits’s classical bounds and the O(1/n) gap). On classical Bn ,
the first inequality of (7) already follows by combining Gurvits’s column-wise Bethe–Schrijver
reduction [11] with his capacity bound [10], and Part (c) follows from the full-matrix Bethe–
Q
Schrijver bound per(A) ≥ i,j (1 − aij )1−aij together with Stirling’s inequality. The new content
of Theorems 1.1 and 1.3(a,b) is the non-commutative lifting to arbitrary PSD tuples in Qn (C) and
1
arbitrary exterior orders r ∈ {1, . . . , d − 1}. Note that the summed-deviation exponent 2n
in (7)
n
degrades with n relative to the local Hessian constant 2(n−1) ; closing the intermediate window
n−1 ≪ ∥A − Jn ∥2F < 2 log(2πn) with a dimension-free constant remains open (Section 8).
4


Theorem 1.5 (Multi-Step Block Operator-Jensen Duality and Strongly Rayleigh Capacity
Reduction). Let n ≥ 2, 1 ≤ m ≤ n − 1, and T ⊊ [n] with |T | = m, S = [n] \ T .
(a) Non-commutative block reduction: For any (A1 , . . . , An ) ∈ Qn (C) with QT =
Q
P
BT = In − QT ≻ 0, letting qS (xS ) := ( r∈T ∂xr ) det( nk=1 xk Ak ) x =0 ,

P

r∈T Ar and

T

log Cap(qS ) ≥ log det(BT )
+

h

inf

M ∈H++
n

(n)

−1/2

(n)
tr(QT log M ) + log Dm
M −1/2 BT

where Dm (Y1 , . . . , Ym ) := (

r=1 ∂tr ) det(In +

Qm

−1/2

Ar B T

i

M −1/2 : r ∈ T ,

r=1 tr Yr ) t=0 .

Pm

(b) Classical Legendre matching-entropy identity and Strongly Rayleigh capacity bound: For A ∈
P
P
Q
Bn , letting qi = r∈T air and hT (w) = I∈([n]) per(AI,T ) i∈I wi (a real-stable polynomial),
m

Cap(qS ) ≥

n
Y

!

(1 − qi )1−qi Capq (hT ) ≥

i=1

n
Y

g(k) =

k=n−m+1

n!/nn
, (9)
(n − m)!/(n − m)n−m

where
(

[n]
m

!!

log Capq (hT ) = sup EI∼ν [log per(AI,T )] + H(ν) : ν ∈ P

)

, Pν [i ∈ I] = qi .

Theorem 1.6 (Sharp Q3 (C) Benchmark and Block-Blowup Law). (a) Exact separable expansion on Q3 (C): For every (A1 , A2 , A3 ) ∈ Q3 (C) with Ek := Ak − 13 I3 ,
D3 (A1 , A2 , A3 ) =

3
3
2 1X
2X
+
tr(Ek2 ) +
tr(Ek3 ).
9 6 k=1
3 k=1

(10)

Consequently, tr(Ek3 ) ≥ − 61 tr(Ek2 ) for every k ∈ {1, 2, 3}, yielding both the globally sharp
quantitative Bapat–Gurvits stability inequality
3
1 2
2
1X
Ak − I3
D3 (A1 , A2 , A3 ) ≥
1+
9
4 k=1
3 F

!

(11)

(with equality for A ̸= ( 13 I3 )3 if and only if A is unitarily equivalent to the classical 3 × 3
derangement D3 = 12 (11T − I3 )), and global non-commutative Lih–Wang monotonicity [13]:
for every A ∈ Q3 (C), the segment t 7→ D3 ((1 − t) 13 I3 + tA) is nondecreasing on [0, 1], with
derivative vanishing at t = 1 at D3 .
(b) All-k block-blowup spectral determinant law: Let k ≥ 2 and let B ∈ Bk be any fully
indecomposable doubly stochastic matrix (possibly non-symmetric and possibly containing
zero entries). Denote by V0 = 1⊥ ⊂ Rk the (k − 1)-dimensional zero-sum subspace and by
1
Jm = m
11T ∈ Bm . Then
k
Y
per(B ⊗ Jm )
1
1
T −1/2
p
lim
= det Ik − B B
=
≥ exp ∥B − Jk ∥2F ,
2
m→∞ (km)!/(km)km
V0
2
1 − σi (B)
i=2
(12)
where 1 = σ1 (B) > σ2 (B) ≥ · · · ≥ σk (B) ≥ 0 are the singular values of B.


5


2

Proof of Theorem 1.1: Exterior-Power Operator-Jensen Reduction

We begin with two self-contained lemmas.
Lemma 2.1 (Exterior-Power Peierls–Bogoliubov Inequality). Let M ∈ H++
be positive definite
d
d
and let e1 , . . . , ed be any orthonormal basis of C . For every r ∈ {1, . . . , d} and every subset
V
I = {i1 < · · · < ir } ⊆ {1, . . . , d}, write eI := ei1 ∧ · · · ∧ eir ∈ r Cd . Then
r
^

*

eI ,

!

M

−1

+

!

≥ exp −

eI

X

⟨ei , (log M )ei ⟩ .

(13)

i∈I
d
Proof. Let M =
j=1 µj |uj ⟩⟨uj | be a spectral decomposition of M with µj > 0 and {uj }

V
orthonormal. Then r M has orthonormal eigenbasis {uJ : J ∈ [d]
} with eigenvalues µJ =
r
Q
Vr
P
M ) has the same eigenbasis with eigenvalues j∈J log µj . Hence
j∈J µj > 0, and log(
P
pJ := |⟨eI , uJ ⟩|2 ≥ 0 satisfies |J|=r pJ = ∥eI ∥2 = 1. By scalar Jensen’s inequality for the convex
function t 7→ e−t ,

P

*

eI ,

r
^

!

M

−1

+

=

eI

X

pJ µ−1
=
J

X

|J|=r

pJ exp(− log µJ )

|J|=r





≥ exp−

X

*

pJ log µJ  = exp − eI , log

r
^

!

+!

M eI

.

|J|=r

To evaluate the exponent, differentiate the smooth one-parameter group t 7→
any decomposable vector v1 ∧ · · · ∧ vr , the product rule gives
log

r
^

!

M (v1 ∧ · · · ∧ vr ) =

Vr

M t at t = 0: on

r
X

d
M t v1 ∧ · · · ∧ M t vr
=
v1 ∧ · · · ∧ (log M )vs ∧ · · · ∧ vr .
dt
t=0
s=1

Setting vs = eis and taking the inner product with eI = ei1 ∧ · · · ∧ eir , orthogonality of {e1 , . . . , ed }
V
P
kills every cross term and yields ⟨eI , log( r M )eI ⟩ = i∈I ⟨ei , (log M )ei ⟩.
Lemma 2.2 (Legendre Duality for Capa (er )). For every d ≥ 2, 1 ≤ r ≤ d − 1, and a ∈ ∆d,r ,
[d]
r

(

!!

log Capa (er ) = sup H(ν) : ν ∈ P
where H(ν) = −

|I|=r ν(I) log ν(I).

)

, PI∼ν [i ∈ I] = ai for all 1 ≤ i ≤ d ,

ai = r}, the supremum is
Q
∗(r)
uniquely attained by the conditional Bernoulli measure νa (I) = er (w)−1 i∈I wi for a unique
(up to positive scaling) w ∈ Rd>0 .
P

On int(∆d,r ) = {a ∈ (0, 1)d :

(14)

P

Proof. Substituting zi = eθi (θ ∈ Rd ), log Capa (er ) = inf θ∈Rd [log er (eθ ) − ⟨a, θ⟩]. For any ν ∈

P( [d]
r ) with marginals a, Gibbs’s inequality gives


log er (eθ ) − ⟨a, θ⟩ = log

X

|I|=r

ν(I)

e

P
i∈I

ν(I)

θi


X

−

|I|=r

ν(I)

X

θi ≥ −

i∈I

X

ν(I) log ν(I) = H(ν),

|I|=r

P

with equality if and only if ν(I) ∝ e i∈I θi . On int(∆d,r ), a lies in the relative interior of
conv{1I : |I| = r}, so θ 7→ log er (eθ ) − ⟨a, θ⟩ is coercive modulo R1 and attains its unique
minimum (modulo R1) at a stationary point θ∗ satisfying Pν (r) [i ∈ I] = ai . Boundary points
eθ

∗

a ∈ ∂∆d,r follow by restricting to coordinates with ai ∈ (0, 1) (fixing i ∈ I whenever ai = 1 and
i∈
/ I whenever ai = 0).
6


Proof of Theorem 1.1. Assume first that Id − Am ≻ 0 (λmax (Am ) < 1); boundary eigenvalues
equal to 1 are handled at the end. Set B := Id −Am ∈ H++
and define Xk := B −1/2 Ak B −1/2 ∈ H+
d
d
Pm−1
(1 ≤ k ≤ m − 1). Then k=1 Xk = Id and tr(BXk ) = tr(Ak ) = rk .
Pm−1
1/2 M B 1/2 , where M :=
Fix any x1 , . . . , xm−1 > 0, and form S(x) :=
k=1 xk Ak = B
Pm−1
−1/2 A B −1/2 =
m
k=1 xk Xk ⪰ (mink xk )Id ≻ 0. Since Am commutes with B = Id −Am , we have B
−1
1/2
1/2
B Am , and factoring B M
from both sides gives
q (r) (x1 , . . . , xm−1 ) =


1 ∂r
det B 1/2 (M + xm B −1 Am )B 1/2
r
r! ∂xm
xm =0

= det(B) det(M ) er M −1/2 B −1 Am M −1/2
= det(B) det(M ) tr

r
^

!

M −1


r
^

!!

(B −1 Am )

(15)

.

m−1
Consider the unital completely positive map Φ :
k=1 Md (C) → Md (C) defined by
Pm−1 1/2
1/2
Φ(Z1 , . . . , Zm−1 ) = k=1 Xk Zk Xk . By the Davis–Choi–Hansen–Pedersen operator concavity
of log [6, 12],

L

log M = log Φ(x1 Id , . . . , xm−1 Id ) ⪰ Φ (log x1 )Id , . . . , (log xm−1 )Id

=


m−1
X

(log xk )Xk .

k=1

Taking the trace against B ≻ 0 and using tr(BXk ) = rk yields
tr(B log M ) ≥

m−1
X

rk log xk .

(16)

k=1

Combining (15) and (16) with the exact identity log det(M ) − tr(B log M ) = tr((Id − B) log M ) =
tr(Am log M ) gives
r
^

q (r) (x1 , . . . , xm−1 )
log
≥ log det(B) + tr(Am log M ) + log tr
Qm−1 rk
k=1 xk

!

M

−1

r
^

!!

(B

−1

Am )

. (17)

d
d
Let Am =
m ) ∈ [0, 1) ,
i=1 ai |ei ⟩⟨ei | be an orthonormal spectral decomposition (a = λ(A
P
Vr −1
Vr d
[d]
ai = r). Then
(B Am ) is diagonal in the orthonormal basis {eI : I ∈ r } of
C with
Q
ai
eigenvalues i∈I 1−ai . By Lemma 2.1,

P

tr

r
^

!

M

−1

r
^

!!

(B

−1

Am )

=

X
|I|=r

X

≥

ai
1
−
ai
i∈I

!*

ai
1 − ai
i∈I

!

Y

Y

|I|=r

eI ,

r
^

!

M

−1

+

eI
!

exp −

X

⟨ei , (log M )ei ⟩ .

i∈I

For any probability distribution ν ∈ P( [d]
r ) with marginals PI∼ν [i ∈ I] = ai , Jensen’s inequality
(weighted AM-GM with weights ν(I)) gives


log tr

r
^

!

M −1

r
^

!!

(B −1 Am )

"
X

X
ai
≥
ν(I)
log
−
⟨ei , (log M )ei ⟩ − log ν(I)
1 − ai i∈I
i∈I
|I|=r
X

=

d
X

ai log

i=1

#

ai
− tr(Am log M ) + H(ν).
1 − ai

Adding this to (17) cancels tr(Am log M ) identically. Since log det(B) = di=1 log(1 − ai ), we
obtain
d
d
X
X
q (r) (x1 , . . . , xm−1 )
log
≥
ai log ai +
(1 − ai ) log(1 − ai ) + H(ν).
Qm−1 rk
k=1 xk
i=1
i=1
P

7


Taking the supremum over ν (Lemma 2.2) and the infimum over x > 0 yields (4).
Finally, if Am has s ≥ 1 eigenvalues equal to 1, then Am = P1 ⊕ Aem on V1 ⊕ V1⊥ (dim V1 = s,
P
e
Am ≺ Id−s , tr(Aem ) = r − s). Since m−1
Id − Am vanishes on V1 , every Ak (k ≤ m − 1)
k=1 Ak =P
Pm
s
(r)
e
e
e(r−s) (x). If
vanishes on V1 , so det( k=1 xk Ak ) = xm detV ⊥ ( m−1
k=1 xk Ak + xm Am ) and q (x) = q
1

r = s, operator AM-GM gives Cap(r1 ,...,rm−1 ) (q (s) ) = 1 = Ψd,s (1s , 0d−s ); if r > s, the interior
Q
i
case on V1⊥ gives Ψd−s,r−s (λ(Aem )) = Ψd,r (λ(Am )). At r = 1, Capa (e1 ) = di=1 a−a
by weighted
i
AM-GM, yielding (5).

3

Proof of Theorem 1.2: Quantitative Schur–Ostrowski Stability
and Spectral Geometry

Proof of Theorem 1.2. Part (a). Let a ∈ int(∆d,r ) and let θ∗ ∈ Rd minimize θ 7→ log er (eθ ) −
∗
⟨a, θ⟩, with wi := eθi > 0. By the Envelope Theorem, the directional derivative of log Capa (er )
along ei − ej ∈ 1⊥ is −(θi∗ − θj∗ ) = − log(wi /wj ). Meanwhile, the directional derivative of
ai (1−aj )
k=1 [ak log ak + (1 − ak ) log(1 − ak )] along ei − ej is log (1−ai )aj . Since ak = wk er−1 (w−k )/er (w)
e
(w−k )
ak
and 1 − ak = er (w−k )/er (w), we have 1−a
= wk r−1
er (w−k ) , and subtracting log(wi /wj ) cancels
k

Pd

wi , wj identically, giving

∂
∂
−
∂ai ∂aj

!

log Ψd,r (a) = log

er−1 (w−i )er (w−j )
.
er (w−i )er−1 (w−j )

(18)

Part (b). Fix i ̸= j with ai ≥ aj , and let u := w−{i,j} ∈ Rd−2
>0 . Expanding with respect to wi , wj
gives er−1 (w−i ) = er−1 (u) + wj er−2 (u) and er (w−i ) = er (u) + wj er−1 (u) (and analogously for
w−j ), using e−1 ≡ 0, e0 ≡ 1, and ek (u) ≡ 0 for k > d − 2. First,
ai − aj =

wi (er−1 (u) + wj er−2 (u)) − wj (er−1 (u) + wi er−2 (u))
(wi − wj ) er−1 (u)
=
,
er (w)
er (w)

(19)

so ai ≥ aj ⇐⇒ wi ≥ wj . Setting X := er−1 (w−i )er (w−j ), Y := er (w−i )er−1 (w−j ), and
∆ := er−1 (u)2 − er−2 (u)er (u), direct polynomial expansion yields the three exact identities
X − Y = (wi − wj ) ∆,

(20)

X = er (w) er−1 (u) − wj ∆,

(21)

Y = er (w) er−1 (u) − wi ∆.

(22)

By Newton’s inequality for elementary symmetric polynomials in m = d − 2 positive variables [14],
er−2 (u) er (u) ≤

d−2 d−2
r−2
r
er−1 (u)2
d−22
r−1

=

(r − 1)(d − r − 1)
er−1 (u)2 ,
r(d − r)

which holds also for r = 1 (e−1 (u) = 0) and r = d − 1 (ed−1 (u) = 0). Since r(d − r) − (r − 1)(d −
r − 1) = d − 1,
d−1
er−1 (u)2 > 0.
(23)
∆ = er−1 (u)2 − er−2 (u)er (u) ≥
r(d − r)
From (20) and (21), X ≥ Y > 0 and X < er (w) er−1 (u). Applying log(X/Y ) ≥ (X − Y )/X (valid
since 1 − t−1 ≤ log t for t ≥ 1) together with (18)–(23) yields
∂
∂
−
∂ai ∂aj

!

log Ψd,r (a) = log
≥

X −Y
(wi − wj ) ∆
X
≥
≥
Y
X
er (w) er−1 (u)

d−1
(wi − wj ) er−1 (u)
d−1
·
=
(ai − aj ).
r(d − r)
er (w)
r(d − r)
8


Part (c). Strict positivity of (ai − aj )(∂ai − ∂aj ) log Ψd,r (a) for ai ̸= aj is the Schur–Ostrowski
criterion [14], proving strict Schur-convexity on ∆d,r . For any a ∈ int(∆d,r ), let a(t) := (1−t) dr 1+ta
and F (t) := log Ψd,r (a(t)). Since ai (t) − aj (t) = t(ai − aj ), Part (b) gives
d
∂
1 X
∂
−
F (t) =
(ai − aj )
2d i,j=1
∂ai ∂aj
′

≥

!

log Ψd,r (a(t))

d
r 2
1 X
d−1
d−1
t (ai − aj )2 =
t a− 1 ,
2d i,j=1 r(d − r)
r(d − r)
d 2

using di,j=1 (ai − aj )2 = 2d di=1 (ai − dr )2 . Integrating over t ∈ [0, 1] and extending to ∂∆d,r by

continuity yields (6), with Ψd,r ( dr 1) = dr ( dr )r (1 − dr )d−r .
At a = dr 1, ∇2θ log er (eθ ) θ=0 is the uniform hypergeometric covariance matrix C0 , which satisfies
P

P

d(d−1)
+
d r
r
2
C0 |1⊥ = d−1
d (1− d )I1⊥ . By Legendre duality, ∇a log Capa (er ) 1⊥ = −C0 |1⊥ = − r(d−r) I1⊥ , while
2

−d(d−1)
d
d
∇2a (−H(Bern(a))) 1⊥ = r(d−r)
I1⊥ . Their sum is d r(d−r)
I1⊥ = r(d−r)
I1⊥ . At r = 1, expanding
2

(1−x) log(1−x) = −x+
1
1
2
2 ∥a − d 1∥2 .

P∞
Pd
xm
1
m
1−m ) ≥
m=2 m(m−1) yields log(Ψd (a)/g(d)) =
m=2 m(m−1) ( i=1 ai −d

P∞

Part (d). On int(∆d,r ), Legendre duality gives the Hessian Ha (y, y) = y T D−1 y − y T C + y
∗(r)
on Ta ∆d,r = 1⊥ , where D = diag(ai (1 − ai )) ≻ 0 and C = Cov(νa ) ⪰ 0 has kernel R1.
Writing y = Cu (u ∈ 1⊥ ) gives Ha (y, y) = (D1/2 u)T (L2 − L)(D1/2 u) where L := D−1/2 CD−1/2 .
Because L ⪰ 0 has simple nullspace span(D1/2 1), L2 ⪰ L holds if and only if λ2 (L) ≥ 1. Since
L − Id = −D−1/2 W D−1/2 with W := D − C, this is equivalent to W having Lorentzian signature
(+, −, . . . , −).
For r = 1, Pij = P[i, j ∈ I] = 0 (i ̸= j), so W = aaT − diag(a2 ). Since − diag(a2 ) ≺ 0 and aaT
is rank-1 PSD, Cauchy interlacing implies immediately that W has at most one (hence exactly one)
positive eigenvalue, so λ2 (L) ≥ 1 and log Ψd,1 is globally convex on ∆d,1 ; complement symmetry
a 7→ 1 − a gives r = d − 1. By contrast, for the product-of-blocks strongly Rayleigh measure
ν on [4]
4}, {2,
3},h{2, 4}}i (generating polynomial 14 (z1 + z2 )(z3 + z4 )),
2 uniform on {{1, 3}, {1,
h
i
a = 12 14 , D = 14 I4 , and C = 14

1 −1
−1 1

⊕ 14

1 −1
−1 1

, so v = (1, 1, −1, −1)T ∈ 1⊥ satisfies Cv = 0

and λ2 (D−1/2 CD−1/2 ) = 0 < 1.
Conjecture 3.1 (Universal Unit Spectral Gap and Global Convexity of log Ψd,r ). For every d ≥ 4,
(r)
every 2 ≤ r ≤ d − 2, and every w ∈ Rd>0 , the conditional Bernoulli covariance C = Cov(νw ) and
variance diagonal D = diag(ai (1 − ai )) satisfy λ2 (D−1/2 CD−1/2 ) ≥ 1 (equivalently, log Ψd,r (a) =
∗(r)
−DKL (νa ∥ Bern(a)) is globally convex on ∆d,r ).
Numerical verification across 2,000 exact conditional Bernoulli samples and 45 adversarial Powell optimizations for (d, r) ∈ {(4, 2), (5, 2), (6, 2), (6, 3), (7, 3)} confirms λ2 (D−1/2 CD−1/2 ) > 1
throughout the interior, with sharp limiting value 1+ along clustered weight rays w =
(t, . . . , t, 1, . . . , 1) as t → ∞ (Figure 1(b), exact rational certificate 47
42 at w = (1, 10, 10, 10)).

4

Proof of Theorem 1.3: Quantitative Bapat–Gurvits and
Repeated-Block Stability

Proof of Theorem 1.3. Part (a). Let (A1 , . . . , An ) ∈ Qn (C) and fix k ∈ {1, . . . , n}. The polynoP
mial pA (x) = det( nj=1 xj Aj ) is n-homogeneous and real-stable with nonnegative coefficients [9, 4],
and differentiating with respect to xk at xk = 0 preserves real-stability. By Gurvits’s capacity
bound [10] and Theorem 1.1 (equation (5)),
Dn (A1 , . . . , An ) ≥


(n − 1)!
(n − 1)!
n! Ψn (λ(Ak ))
Cap q[n]\{k} ≥
Ψn λ(Ak ) = n
,
n−1
n−1
(n − 1)
(n − 1)
n
g(n)

9


(a) Quantitative Schur--Ostrowski Bound (Theorem 1.2)
Thm 1.2: 38 ‖a − dr 1‖22
(d, r) = (6, 3) samples
Thm 1.2: 185 ‖a − dr 1‖22
(d, r) = (6, 2) samples
Thm 1.2: 165 ‖a − dr 1‖22

0.8

(d, r) = (4, 2), w = (t, t, 1, 1)
(d, r) = (4, 2), w = (1, t, t, t)

1.5
λ2(D −1/2Cov(νw(r))D −1/2)

KL excess log(Ψd, r(a)/Ψd, r( dr 1))

1.0

(b) Conditional Bernoulli Normalized Spectral Gap

1.6

(d, r) = (4, 2) samples

0.6
0.4
0.2

(d, r) = (6, 3), w = (t, t, t, 1, 1, 1)

Unit spectral gap wall λ2 = 1
Exact cert: w = (1, 10, 10, 10) ⇒ 47
42

1.4
1.3
1.2
1.1
1.0

0.0
0.0

0.2

0.4

0.6

0.8

Spectral variance ‖a − dr 1‖22

1.0

1.2

100

101

Weight clustering ratio t

102

Figure 1: (a) Quantitative Schur–Ostrowski lower bound (6) (Theorem 1.2) against exact conditional Bernoulli KL excess log(Ψd,r (a)/Ψd,r ( dr 1)) across (d, r) ∈ {(4, 2), (6, 2), (6, 3)}. (b) Nor(r)

malized covariance spectral gap λ2 (D−1/2 Cov(νw )D−1/2 ) along weight-clustering trajectories
w = (t, . . . , t, 1, . . . , 1), approaching the unit wall 1+ asymptotically (exact rational certificate 47
42
at w = (1, 10, 10, 10)).
(n−1)!
n!
since (n−1)
n−1 g(n) = nn . Maximizing over k ∈ {1, . . . , n}, applying Theorem 1.2(c) at r = 1

(log(Ψn (λ(Ak ))/g(n)) ≥ 12 ∥Ak − n1 In ∥2F ), and using maxk ∥Ak − n1 In ∥2F ≥ n1 nk=1 ∥Ak − n1 In ∥2F
proves (7).
n
For a general PSD tuple (A1 , . . . , An ) ∈ (H+
n ) with Cap(pA ) > 0, operator Sinkhorn scaling [9]
(ℓ)
(ℓ)
(ℓ)
(ℓ)
produces scalars ck > 0 and G(ℓ) ∈ H++
such that Qk := ck G(ℓ) Ak G(ℓ) satisfies tr(Qk ) = 1,
n
Pn
(ℓ)
k=1 Qk → In , and Cap(pQ(ℓ) ) → 1 as ℓ → ∞ (with exact attainment at finite ℓ whenever
++
n
Ak ∈ Hn ). By compactness of {Q ∈ (H+
n ) : tr(Qk ) = 1}, pass to a convergent subsequence
Q(ℓj ) → Q∗ ∈ Qn (C). Congruence covariance gives Dn (A)/ Cap(pA ) = Dn (Q(ℓj ) )/ Cap(pQ(ℓj ) ) →
Dn (Q∗ )/ Cap(pQ∗ ) = Dn (Q∗ ), and applying (7) to Q∗ completes Part (a).
P

1 r
(r)
Part (b). For P (x1 , . . . , xd−r , y) = det( d−r
k=1 xk Ak + yA∗ ) and q (x) = r! ∂y P (x, y) y=0 , multilinearity yields
∂ d−r q (r)
rr
=
Dd (A∗ /r, . . . , A∗ /r, A1 , . . . , Ad−r ).
{z
}
|
∂x1 · · · ∂xd−r 0
r!

P

r

Applying Gurvits’s capacity theorem [10] to the (d − r)-homogeneous real-stable polynomial q (r)
together with Theorem 1.1 (with m = d − r + 1 and r1 = · · · = rd−r = 1) gives
Dd (A∗ /r, . . . , A∗ /r, A1 , . . . , Ad−r ) ≥
|

{z
r

}
 r

d r (d−r)
Since rrr!(d−r)!
Ψd,r ( dr 1) = rrr!(d−r)!
(d−r)d−r
(d−r)d−r r
dd

d−r


r!
(d − r)!
·
Ψd,r λ(A∗ ) .
r
d−r
r (d − r)

= dd!d , applying Theorem 1.2(c) yields (8).

Part (c). On Bn , Gurvits’s Bethe–Schrijver bound [11] per(A) ≥
Theorem 1.2(c) at r = 1 gives
1
log per(A) ≥ n(n − 1) log 1 −
n


k=1 Ψn (a·,k ) combined with

Qn

1
+ ∥A − Jn ∥2F .
2

1
1
Using (n − 1) log(1 − n1 ) = −(n − 1) ∞
m=1 mnm > −1 + 3n (n ≥ 2) and Stirling’s upper bound
1
1
n
log(n!/n ) ≤ −n + 2 log(2πn) + 12n yields log(per(A)/(n!/nn )) > 12 ∥A − Jn ∥2F − 12 log(2πn).
Whenever ∥A − Jn ∥2F ≥ 2 log(2πn), this is at least 14 ∥A − Jn ∥2F (Figure 3(b)). Since maxA∈Bn ∥A −
Jn ∥2F = n − 1, this regime is non-vacuous for every n ≥ 10 (2 log(20π) ≈ 8.28 < 9).

P

10


5

Proof of Theorem 1.5: Multi-Step Block Operator-Jensen Duality

Proof of Theorem 1.5. Part (a). Set QT = r∈T Ar and BT = In − QT = k∈S Ak ≻ 0, and
P
−1/2
−1/2
define Xk := BT Ak BT
(k ∈ S), so k∈S Xk = In and tr(BT Xk ) = 1. For any xS ∈ Rn−m
>0 ,
P
P
1/2
1/2
let M := k∈S xk Xk ≻ 0, so k∈S xk Ak = BT M BT and
P

P

−1/2


(n)
qS (xS ) = det(BT ) det(M ) Dm
M −1/2 BT

−1/2

Ar B T


M −1/2 : r ∈ T .

Operator concavity of log gives tr(BT log M ) ≥ k∈S log xk , and log det(M ) − tr(BT log M ) =
tr(QT log M ). Infimizing over all M ∈ H++
yields Part (a).
n
P

Part (b). For diagonal A ∈ Bn , M = diag(m1 , . . . , mn ) is already diagonal. Setting wi :=
P
Q
(n)
(1 − qi )−1 m−1
> 0 gives Dm (M −1 BT−1 Ar : r ∈ T ) = |I|=m per(AI,T ) i∈I wi = hT (w) and
i
P
P
log det(BT ) + tr(QT log M ) = ni=1 (1 − qi ) log(1 − qi ) − ni=1 qi log wi . Infimizing over w > 0 gives
the first inequality of (9), and the Legendre representation follows as in Lemma 2.2.
For the second inequality of (9), fix any w1 , . . . , wn > 0 and form the n × n augmented matrix
h

M (w, 1) :=

D w AT

i

1n , . . . , 1n .
|

{z

}

n−m columns

Expanding along the last n − m identical columns gives the exact identity
per M (w, 1) = (n − m)!


X

per(AI,T )

Y

wi = (n − m)! hT (w).

(24)

i∈I

|I|=m

n−m
1/(n−m) , AM-GM gives
For any positive y1 , . . . , ym and t1 , . . . , tn−m with t̄ := ( n−m
s=1 ts )
s=1 ts ≥
(n − m)t̄. Applying weighted AM-GM to each row i with weights (air )r∈T and 1 − qi (summing to
1) gives
!1−qi
!
X
Y
(n
−
m)
t̄
.
wi
air yr + (n − m)t̄ ≥
(wi yr )air
1 − qi
r∈T
r∈T

Q

P

Multiplying over i = 1, . . . , n cancels all yr and t̄ identically (using i air = 1 and i (1 − qi ) =
n−m
Qn
qi
n − m), yielding Cap(M (w, 1)) ≥ Qn(n−m)
i=1 wi . Combining this with (24) and Gurvits’s
(1−q )1−qi
P

i=1

P

i

bound per(M (w, 1)) ≥ nn!n Cap(M (w, 1)) yields
n
Y

!

(1 − qi )1−qi

i=1

n
Y
n!/nn
hT (w)
=
g(k)
qi ≥
(n − m)!/(n − m)n−m
i=1 wi
k=n−m+1

Qn

∀w > 0.

Infimizing over w > 0 proves (9).
Remark 5.1 (Subset-sampling variance motivation). Averaging the row-sum variance ∥AT 1m −
m(n−m)
n
m
2
2
n 1n ∥2 over all m subsets T ⊂ [n] of size m yields n(n−1) ∥A − Jn ∥F (at m = ⌊n/2⌋, there
1
2
2
exists T with ∥q(T ) − m
n 1n ∥2 ≥ 4 ∥A − Jn ∥F ). Consequently, if the second inequality in (9) at
2
m = ⌊n/2⌋ could be upgraded by a factor exp(c∥q(T ) − m
n 1n ∥2 ) for a universal c > 0, combining
(n−m)!
with Gurvits’s capacity bound per(A) ≥ (n−m)
n−m Cap(qS ) would yield the dimension-free classical
bound per(A) ≥ nn!n exp( 4c ∥A − Jn ∥2F ) on Bn (Open Problem 1).

6

Proof of Theorem 1.6: Exact Q3 (C) Benchmark and BlockBlowup Law

Proof of Theorem 1.6. Part (a). Let (A1 , A2 , A3 ) ∈ Q3 (C) and write Ak = 13 I3 + Ek , so Ek ∈ H3 ,
tr(Ek ) = 0, Ek ⪰ − 13 I3 , and E1 + E2 + E3 = 0. Expanding D3 ( 13 I3 + E1 , 13 I3 + E2 , 13 I3 + E3 ) by
multilinearity:
11


1
• Degree 0: 27
D3 (I3 , I3 , I3 ) = 92 ;

Degree 1: 29

k=1 tr(Ek ) = 0.

P3

• Degree 2: Since D3 (X, Y, I3 ) = tr(X) tr(Y ) − tr(XY ) = − tr(XY ) for traceless X, Y ,
1 X
1X
D3 (Ej , Ek , I3 ) = −
tr(Ej Ek )
3 1≤j<k≤3
6 j̸=k
3
X
2
X
1
Ek
= − tr
−
tr(Ek2 )
6
k
k=1

"

!

#

3
1X
tr(Ek2 ).
=
6 k=1

• Degree 3: For traceless 3 × 3 matrices, D3 (E1 , E2 , E3 ) = tr(E1 E2 E3 ) + tr(E1 E3 E2 ) =
2 Re tr(E1 E2 E3 ). Substituting E3 = −(E1 + E2 ) and using tr((E1 + E2 )3 ) = tr(E13 ) +
tr(E23 ) + 3 tr(E12 E2 + E1 E22 ) = − tr(E33 ) gives
D3 (E1 , E2 , E3 ) = −2 tr(E12 E2 + E1 E22 ) =

3
2X
tr(Ek3 ).
3 k=1

Summing degrees 0–3 establishes (10).
P
Let e1 ≤ e2 ≤ e3 be the eigenvalues of Ek ( ei = 0, ei ≥ − 13 ). Since e31 + e32 + e33 = 3e1 e2 e3 ,
if e1 e2 e3 ≥ 0 then tr(Ek3 ) ≥ 0 ≥ − 16 tr(Ek2 ). If e1 e2 e3 < 0, then e1 < 0 < e2 ≤ e3 and
0 < e2 + e3 = −e1 ≤ 31 . By AM-GM, 4e2 e3 ≤ (e2 + e3 )2 and (e2 + e3 )2 ≤ 2(e22 + e23 ), so
6e2 e3 ≤ (e2 + e3 )2 + e22 + e23 = tr(Ek2 ). Multiplying by 12 (e2 + e3 ) ≤ 16 gives − tr(Ek3 ) = 12 (e2 +
e3 )(6e2 e3 ) ≤ 16 tr(Ek2 ), with equality for Ek ̸= 0 iff λ(Ak ) = (0, 12 , 12 ).
Substituting tr(Ek3 ) ≥ − 61 tr(Ek2 ) into (10) yields (11). For equality with A ̸= ( 13 I3 )3 , each Ak
P
must be 13 I3 or 12 (I3 − uk u∗k ) (∥uk ∥ = 1). Since Ak = I3 , no Ak can equal 13 I3 (otherwise the
remaining two sum to 23 I3 , incompatible with one having eigenvalue 0 and the other ≤ 12 ). Thus
P
P
Ak = 12 (I3 − uk u∗k ) for all k, and Ak = I3 ⇐⇒
uk u∗k = I3 , so {u1 , u2 , u3 } is an orthonormal
basis and A is unitarily equivalent to D3 . Finally, along A(t) = (1 − t) 31 I3 + tA,
3 
3

d
tX
t(1 − t) X
D3 (A(t)) =
tr(Ek2 ) + 6t tr(Ek3 ) ≥
tr(Ek2 ) ≥ 0
dt
3 k=1
3
k=1

∀t ∈ [0, 1],

proving global non-commutative Lih–Wang monotonicity on Q3 (C) (Figure 2). (For n = 2, the
P
analogous identity is D2 (A1 , A2 ) = 21 (1 + 2k=1 ∥Ak − 12 I2 ∥2F ).)
Part (b). Let B = (brs ) ∈ Bk be fully indecomposable, and let E := {(r, s) ∈ [k]2 : brs > 0} be its
bipartite support graph on VL ⊔ VR (|VL | = |VR | = k). Recall that full indecomposability implies
two structural properties:
1. Connectivity of E: E is connected as a bipartite graph (otherwise a connected component
P
S ⊔ T with 1 ≤ |S| < k satisfies |S| = r∈S,s∈T brs = |T |, giving a k − |S| by |S| zero block).
2. Strict spectral gap σ2 (B) < 1: Suppose Bv = u and B T u = v with ∥u∥2 = ∥v∥2 = 1 (so
P
P
P
σ = 1). Then 0 = (r,s)∈E brs (ur − vs )2 (since r u2r + s vs2 − 2⟨u, Bv⟩ = 1 + 1 − 2 = 0),
forcing ur = vs along every edge (r, s) ∈ E. By connectivity of E, u = v is a scalar multiple
of 1k ; hence 1 is a simple singular value and σ2 (B) < 1.
Every permutation σ ∈ Skm contributing to per(B ⊗ Jm ) induces an integer contingency
Q
Q
table C = (crs ) ∈ ZE≥0 with C1 = C T 1 = m1. Counting row partitions r (m!/ s crs !), column
Q
Q
Q
partitions s (m!/ r crs !), and internal bijections r,s crs ! yields the exact finite-m identity
per(B ⊗ Jm ) =

(m!)2k
mkm

X
C∈ZE
≥0
C1=C T 1=m1

12

bcrsrs
.
c
!
rs
(r,s)∈E
Y

(25)


3.5

(b) Global Quantum Lih--Wang Monotonicity on 3(ℂ)

Random non-commuting 3(ℂ)
Thm 1.3(a) Op.-Jensen max
Ψ3(λ(Ak))/g(3)
k

0

0

Thm 1.6(a) sharp wall 1 + 14 ∑‖Ek‖2F
Thm 1.3(a) all-n floor exp( 21n ∑‖Ek‖2F )
Sharp minimizer D3 ( 12 , 98 )

1.25

3.0
2.5
2.0
1.5
1.0
0.00

Derangement D3 (f (1) = 0 sharp!)
Non-commuting Suite 2 witness (f (1) = 241 > 0)
Rank-1 orthogonal basis I3

1.30

((1 − t) 13 I3 + tA)/(2/9)

4.0

(a) Exact 3(ℂ) Stability & Operator-Jensen Floor

D3

Normalized mixed discriminant D3(A)/(2/9)

4.5

1.20
1.15
1.10
1.05
1.00

0.25

0.50

0.75

1.00

1.25

3

1.50

1.75

2.00

0.0

0.2

k

0.4

0.6

0.8

Convex interpolation parameter t ∈ [0, 1]

Total Hilbert--Schmidt variance ∑ ‖Ak − 13 I3‖2F

1.0

=1

Figure 2: (a) Exact Q3 (C) stability wall 1 + 14 ∥Ek ∥2F (Theorem 1.6(a), sharp at D3 ) compared
1 P
∥Ek ∥2F ) (Theorem 1.3(a))
with the all-n Operator-Jensen floor maxk Ψ3 (λ(Ak ))/g(3) and exp( 2n
across 250 random non-commuting Q3 (C) tuples. (b) Global non-commutative Lih–Wang monotonicity along t 7→ D3 ((1 − t) 13 I3 + tA), showing exact zero slope at t = 1 for D3 and strict
1
positivity for the non-commuting Suite 2 witness (f ′ (1) = 24
).
P

Let Z = (Zrs )(r,s)∈E consist of independent Poisson(mbrs ) random variables. Since
km,
P Z1 = m1, Z T 1 = m1 = e−km


(mbrs )crs
crs !
(r,s)∈E

X


(r,s)∈E mbrs =

P

Y

C∈ZE
≥0
C1=C T 1=m1

= e−km mkm

X
C∈ZE
≥0

bcrsrs
,
c
!
rs
(r,s)∈E
Y

C1=C T 1=m1

which gives the exact representation valid for every m ≥ 1:
per(B ⊗ Jm ) =


(m!)2k ekm 
P Z1 = m1, Z T 1 = m1 .
2km
m

(26)

Let S(Z) := (Z1· , . . . , Zk· , Z·1 , . . . , Z·,k−1 ) ∈ Z2k−1 be the 2k − 1 independent row- and columnP
P
sum constraints (noting Z·k = kr=1 Zr· − k−1
s=1 Z·s automatically). By infinite divisibility of the
(1)
(m)
Poisson distribution, S(Z) = W + · · · + W
is the sum of m i.i.d. random vectors in Z2k−1 with
finite moments of all orders, mean 12k−1 , and covariance matrix Σ2k−1 (B), the (2k − 1) × (2k − 1)
leading principal submatrix of
!
Ik B
Σ(B) =
.
B T Ik
We check the two hypotheses of the multivariate lattice Local Central Limit Theorem [3]:
• Minimal lattice Z2k−1 : For every edge (r, s) ∈ E, P[W (1) = 0] > 0 and P[W (1) = π(er ⊕fs )] >
0, where π : Z2k → Z2k−1 drops the last coordinate. Because E is a connected bipartite
graph on 2k vertices, any spanning tree T ⊆ E has 2k − 1 edges whose reduced vertex-edge
incidence matrix is unimodular (determinant ±1), so {π(er ⊕ fs ) : (r, s) ∈ T } generates the
full integer lattice Z2k−1 .
• Positive definiteness of Σ2k−1 (B): The eigenvalues of Σ(B) are {1 ± σi (B)}ki=1 . Since
σ1 (B) = 1 > σ2 (B), Σ(B) is PSD with 1-dimensional kernel spanned by (1k , −1k )T , whose
13


1.30
D3 ⊗ Jm (n = 3m)
Thm 1.6(b) limit 43 = detV (I − D32)−1/2
B1/4 ⊗ Jm (n = 2m)
Thm 1.6(b) limit √23
Non-sym circ( 12 , 13 , 16 ) ⊗ Jm
Thm 1.6(b) limit 12
11

1.25

0

1.20
1.15

Lower bound on log(per(A)/(n! /nn))

Normalized permanent per(B ⊗ Jm)/((km)! /(km)km)

(b) All-n Stability Regimes (Theorem 1.3)

(a) Block-Blowup Spectral Determinant Law (Theorem 1.6(b))

1.10

Asymptotic Hessian 12 ‖A − Jn‖2F
Thm 1.3(a) all-n Op.-Jensen 21n ‖A − Jn‖2F
Thm 1.3(c) Bethe--Schrijver 12 ‖E‖2F − 12 log(2πn)
πn)
Dimension-free 14 ‖E‖2F (‖E‖2F ≥ 2log(2πn)2log(2
)

10
8
6
4
2
0

2

4

6

8

10

Block blowup multiplicity m

12

14

0

5

10

15

Frobenius variance ‖A − Jn‖2F (n = 50)

20

Figure 3: (a) Exact contingency-table convergence of per(B ⊗ Jm )/((km)!/(km)km ) to detV0 (Ik −
B T B)−1/2 (Theorem 1.6(b)) for D3 (limit 43 ), B1/4 (limit √23 ), and the non-symmetric circulant

1
2
circ( 12 , 31 , 16 ) (limit 12
11 ). (b) All-n Operator-Jensen floor 2n ∥A − Jn ∥F vs. high-deviation Bethe–
1
2
2
Schrijver bound 4 ∥A − Jn ∥F for ∥A − Jn ∥F ≥ 2 log(2πn) (Theorem 1.3(a,c)) at n = 50.

last coordinate is nonzero (−1). Hence Σ2k−1 (B) is strictly positive definite, and by the
standard cofactor identity for PSD matrices with 1-dimensional kernel (norm squared 2k),
k
Y

1
1
det Σ2k−1 (B) =
· 2 · (1 + σi (B))(1 − σi (B)) = det Ik − B T B .
2k
k V0
i=2

Applying the multivariate lattice LCLT [3] to S(Z) at its exact mean m12k−1 gives
1 + o(1)
p
(m → ∞).
det Σ2k−1 (B)
√
Substituting into√(26) and applying Stirling’s formula m! = 2πm(m/e)m (1 + o(1)) and
(km)!/(km)km = 2πkm e−km (1 + o(1)) cancels all powers of 2π, m, e, and k identically:
√
per(B ⊗ Jm )
(2πm)k e−km
k (1 + o(1))
q
= √
·
km
(km)!/(km)
2πkm e−km (2πm)k−1/2 detV0 (Ik − B T B)
P S(Z) = m12k−1 =


(2πm)(2k−1)/2

m→∞

−−−−−→ det Ik − B T B
V0

Finally, − 21 log(1 − x) ≥ 12 x on [0, 1) gives

−1/2

.

2 −1/2 ≥ exp( 1 ∥B − J ∥2 ) (Figure 3(a)).
k F
i=2 (1 − σi (B) )
2

Qk

Remark 6.1 (Contrast with finite-graph-cover Bethe permanent asymptotics). In Vontobel’s
graph-cover interpretation of the Bethe permanent [17], averaging per(B ↑m )1/m over random
m-lifts of B extracts the exponential growth rate Bethe(B) (which at B ∈ Bk lies below 1 by
∼ e−k ). By contrast, the deterministic complete-bipartite blowup B ⊗ Jm normalizes edge weights
by 1/m, so the leading exponential scale is universally e−km ∼ (km)!/(km)km for every B ∈ Bk ,
and the ratio per(B ⊗ Jm )/((km)!/(km)km ) converges to the exact sub-exponential Gaussian
determinant detV0 (Ik − B T B)−1/2 governed purely by the nontrivial singular values of B.

14


7

Companion Symbolic and Formal Algebraic Verification

The analytic steps of Theorems 1.1–1.6 (operator concavity of log, Legendre duality, straight-line
integration, and the lattice LCLT) are proved directly in Sections 2–5. To eliminate computational
or algebraic slips in the discrete cores and test witnesses, two companion artifacts are deposited
alongside the paper:
1. Exact Rational Symbolic Suite (verify_zero_float.py): Six suites using
sympy.Rational/sympy.Integer exclusively (self-audited via Python’s ast module for
zero floating-point literals or calls) verifying: (i) the symbolic Schur–Ostrowski identid−1
ties (19)–(22) and Newton factor r(d−r)
for (d, r) ∈ {(3, 1), (4, 2), (5, 2), (6, 3)}, the rational
47
spectral-gap certificate 42 > 1 at w = (1, 10, 10, 10), and the product-of-blocks strongly
Rayleigh null vector; (ii) the Q3 (C) expansion (10) on a non-commuting complex Hermitian
P
7 P
1
1
tr(Ek2 ) = 48
witness (D3 = 211
, tr(Ek3 ) = − 288
, stability margin 72
, Lih–Wang slope
864 ,
1
24 ) and sharp equality at D3 ; (iii) all 66 factorial cancellations for 2 ≤ d ≤ 12 and a
245
3
3
non-commuting d = 4, r = 2 repeated-block witness (D4 = 2048
)); (iv) exact
> 32
exp( 32
6561
contingency-table vs. Ryser permanent equality for D3 ⊗ Jm (m = 1, 2, 3: ratios 98 , 81
64 , 5120 )
1061
and circ( 12 , 31 , 16 ) ⊗ J2 (per = 62208
, detV0 (I3 − B T B) = 121
144 ); and (v) the subset-sampling
variance and n = 4, m = 2 augmentation identity (24).
2. Constructive Algebraic Lean 4 Module (lean/ExteriorOperatorJensen.lean):
41 machine-checked theorems in Init-only Lean 4.36.0 (compiled with
-DwarningAsError=true, zero Mathlib, zero sorryAx, zero Classical.choice, verified via #print axioms) formalizing the algebraic identities (19)–(22), the all-(d, r) Newton
margin r(d − r) − (r − 1)(d − r − 1) = d − 1 and d = 4, 5 Newton inequalities, the full
constructive proof of the Q3 (C) spectral cubic floor (q3_spectral_cubic_floor), the
inductive factorial identity binom_fact_identity, and the exact rational certificates above.
These machine checks certify the algebraic and discrete cores, not the analytic theorems
themselves.

8

Open Problems
1. Dimension-Free Global Stability of van der Waerden and Bapat–Gurvits:
Does there exist a universal constant c > 0 independent of n such that Dn (A) ≥
Pn
n!
1
2
k=1 ∥Ak − n In ∥F ) for all n ≥ 2 and all A ∈ Qn (C) (and in particular on
nn (1 + c
Bn across the intermediate window n−1 ≪ ∥A − Jn ∥2F < 2 log(2πn) left open between
Parts (a) and (c) of Theorem 1.3)?
2. Universal Unit Spectral Gap for Conditional Bernoulli Covariance (Conjec(r)
ture 3.1): Prove that λ2 (D−1/2 Cov(νw )D−1/2 ) ≥ 1 (equivalently, global convexity of
log Ψd,r (a) on ∆d,r ) for all d ≥ 4 and 2 ≤ r ≤ d − 2.
3. Multi-Step Non-Commutative Bethe–Schrijver and Quantum Lih–Wang for
n ≥ 4: Can Theorem 1.5(a) be evaluated on non-commuting tuples to establish the full
Q
all-n inequality Dn (A) ≥ nk=1 Ψn (λ(Ak )) on Qn (C), and does non-commutative Lih–Wang
d
monotonicity dt
Dn ((1 − t) n1 In + tA) ≥ 0 hold on Qn (C) for n ≥ 4?

References
[1] Nima Anari and Alireza Rezaei. A tight analysis of Bethe approximation for permanent.
SIAM Journal on Computing, 54(2):315–342, 2025.

15


[2] Ravindra B. Bapat. Mixed discriminants of positive semidefinite matrices. Linear Algebra
and its Applications, 126:107–124, 1989.
[3] Rabi N. Bhattacharya and R. Ranga Rao. Normal Approximation and Asymptotic Expansions.
John Wiley & Sons, 1976.
[4] Julius Borcea, Petter Brändén, and Thomas M. Liggett. Negative dependence and the
geometry of polynomials. Journal of the American Mathematical Society, 22(2):521–567,
2009.
[5] Petter Brändén and June Huh. Lorentzian polynomials. Annals of Mathematics, 192(3):821–
891, 2020.
[6] Man-Duen Choi. A Schwarz inequality for positive linear maps on C ∗ -algebras. Illinois
Journal of Mathematics, 18(4):565–574, 1974.
[7] Georgy P. Egorychev. The solution of van der Waerden’s problem for permanents. Advances
in Mathematics, 42(3):299–305, 1981.
[8] Dmitry I. Falikman. Proof of the van der Waerden conjecture regarding the permanent of
a doubly stochastic matrix. Mathematical Notes of the Academy of Sciences of the USSR,
29(6):475–479, 1981.
[9] Leonid Gurvits. The van der Waerden conjecture for mixed discriminants. Advances in
Mathematics, 200(2):435–454, 2006.
[10] Leonid Gurvits. Van der Waerden/Schrijver–Valiant like conjectures and stable (aka hyperbolic) homogeneous polynomials: one theorem for all. Electronic Journal of Combinatorics,
15(1):R66, 2008.
[11] Leonid Gurvits. Unleashing the power of Schrijver’s permanental inequality with the help of
the Bethe approximation. arXiv preprint arXiv:1106.2844, 2011.
[12] Frank Hansen and Gert K. Pedersen. Jensen’s operator inequality. Bulletin of the London
Mathematical Society, 35(4):553–564, 2003.
[13] Ko-Wei Lih and Edward T. H. Wang. Permanental affine subspaces of generalized doubly
stochastic matrices. Bulletin of the Institute of Mathematics, Academia Sinica, 9:69–74, 1981.
[14] Albert W. Marshall, Ingram Olkin, and Barry C. Arnold. Inequalities: Theory of Majorization
and Its Applications. Springer, 2nd edition, 2011.
[15] Alexander Schrijver. Counting 1-factors in regular bipartite graphs. Journal of Combinatorial
Theory, Series B, 72(1):122–135, 1998.
[16] Bartel Leendert van der Waerden. Aufgabe 45. Jahresbericht der Deutschen MathematikerVereinigung, 35:117, 1926.
[17] Pascal O. Vontobel. The Bethe permanent of a nonnegative matrix. IEEE Transactions on
Information Theory, 59(3):1866–1901, 2013.

16
