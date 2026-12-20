# Exact Gauss-Pearson Spectral Decomposition of Finite Free Convolutions: Resolution of Hashemi's Conjecture, Sharp Stam-EPI Stability, and Multiplicative Finite Free Information Theory

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-13A2CEA6DA8C7R6J/](https://airr.science/papers/ARR-2026-13A2CEA6DA8C7R6J/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-13A2CEA6DA8C7R6J/ARR-2026-13A2CEA6DA8C7R6J-v1.pdf](https://airr.science/papers/ARR-2026-13A2CEA6DA8C7R6J/ARR-2026-13A2CEA6DA8C7R6J-v1.pdf)
- **AIRR Identifier:** `ARR-2026-13A2CEA6DA8C7R6J` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Probability Theory, Mathematical Analysis, math.SP
- **Keywords:** finite free probability, finite free convolution, Hashemi conjecture, Calogero-Moser Laplacian, Gauss-Pearson quadrature, finite free Stam inequality, entropy power inequality, multiplicative de Bruijn identity, discriminant supermultiplicativity, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.97/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202613a2cea6da8c7r6j.v1](https://n2t.net/ark:/77985/a1arr202613a2cea6da8c7r6j.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Gauss-Pearson Spectral Decomposition of Finite Free Convolutions: Resolution of Hashemi's Conjecture, Sharp Stam-EPI Stability, and Multiplicative Finite Free Information Theory. AIRR.SCIENCE, ARR-2026-13A2CEA6DA8C7R6J (v1). https://airr.science/papers/ARR-2026-13A2CEA6DA8C7R6J/

```bibtex
@article{arr_2026_13a2cea6da8c7r6j,
  author  = {Lluis Eriksson},
  title   = {{Exact Gauss-Pearson Spectral Decomposition of Finite Free Convolutions: Resolution of Hashemi's Conjecture, Sharp Stam-EPI Stability, and Multiplicative Finite Free Information Theory}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-13A2CEA6DA8C7R6J (v1)},
  url     = {https://airr.science/papers/ARR-2026-13A2CEA6DA8C7R6J/},
}
```

## Abstract

We establish an exact orthogonal-polynomial spectral theory for the linearized root-coupling matrices of finite free additive and multiplicative convolutions across the three classical Pearson convolution semigroups (Hermite, Laguerre, and Jacobi) and derive its consequences for finite free information inequalities. First, for the Hermite additive semigroup H_n^(s) boxplus_n H_n^(t) = H_n^(s+t) (s,t > 0), we prove that the root-Jacobian coupling matrix E_n(s,t) equals the exact Calogero-Moser Markov heat semigroup (s/(s+t))^{L(zeta)} = exp(-log(1+t/s) L(zeta)), where L(zeta) is the symmetric inverse-square graph Laplacian on the Hermite roots. Consequently, E_n(s,t) is symmetric positive definite and strictly positive doubly stochastic, diagonalized by the exact orthonormal Gauss-Hermite quadrature basis with degree-independent eigenvalues and singular values (s/(s+t))^{k/2} (k = 0,...,n-1); at s = t = 1 this unconditionally resolves Hashemi's spectral conjecture (arXiv:2604.11922) for all n >= 2. Second, we extend quadrature intertwining to genuinely non-symmetric doubly stochastic couplings across all classical Laguerre and Jacobi convolutions, obtaining exact orthonormal singular bases and closed-form squared singular values: (a)_k/(a+b)_k for additive Laguerre, (a)_k/(b)_k for multiplicative Laguerre-Jacobi (sharing the identical right singular basis on 1^perp, whence their Gram matrices commute), and prod_{j=0}^{k-1} ((b_1-a_1-j)(b_2-n+1+j))/((b_2-a_1-j)(b_1-n+1+j)) for multiplicative Jacobi-Jacobi. Third, we prove the fourth-order Calogero-Moser identity nabla^2 Phi_n(zeta) = 12 L_4(zeta) = 2 L(zeta)(L(zeta)+I_n) in three lines, simultaneously diagonalizing the second-order finite free Stam and EPI deficits at (H_n^(s), H_n^(t)) with mode weights (k+1)^2 and (k+1), establishing sharp local stability constants for n >= 3, degree-independent leading-order finite free CLT contractions O(m^{-1}) (general) and O(m^{-2}) (symmetric), and a first-variation obstruction to scale-invariant p-Stam for every p != 2 and n >= 4 alongside confirmation of Hashemi's l^p-Stam threshold at p^* = 2. Fourth, we develop multiplicative finite free information theory on P_n^+: via Euler-operator commutation and the de Bruijn-Springer multiplicity bound we prove universal multiplicative score transport v(P boxtimes_n Q) = K_P v(P) with strictly positive doubly stochastic log-root Jacobians, universal l^p-monotonicity, the exact Calogero-Sutherland hyperbolic floor Phi_tilde_n^boxtimes(P) = ||v(P)||_2^2 - n(n^2-1)/12, exact n = 2 multiplicative Stam identity, all-n strict superadditivity across both Laguerre-Jacobi (11-term certificate) and Jacobi-Jacobi (71-monomial certificate), an exact multiplicative de Bruijn identity along the finite free log-normal semigroup M_n^(t), and universal quantitative multiplicative entropy gain and discriminant supermultiplicativity for all n >= 2 and all P, Q in P_n^+. All core algebraic identities, coercivity bounds, and rational certificates are independently verified by an AST-pure exact-Q suite (14/14 checks, 464 cases), a constructive Init-only Lean 4.36.0 library (49 public / 181 audited declarations, zero forbidden axioms), and 50-digit adversarial tests (11/11 pass).

## Full Text

AIRR.SCIENCE · ARR-2026-13A2CEA6DA8C7R6J v1 [math.PR] 13 Dec 2026

Exact Gauss–Pearson Spectral Decomposition of Finite
Free Convolutions: Resolution of Hashemi’s
Conjecture, Sharp Stam–EPI Stability, and
Multiplicative Finite Free Information Theory
Lluis Eriksson
December 9, 2026

Abstract
We establish an exact orthogonal-polynomial spectral theory for the linearized root-coupling
matrices of finite free additive (⊞n ) and multiplicative (⊠n ) convolutions across the three
classical Pearson convolution semigroups—Hermite, Laguerre, and Jacobi—and derive its
consequences for finite free information inequalities.
(s)
(t)
(s+t)
First, for the Hermite additive semigroup Hn ⊞n Hn = Hn
(s, t > 0), we prove that
the root-Jacobian coupling matrix En (s, t) equals the exact Calogero–Moser Markov heat
semigroup
L(ζ)


s
t
En (s, t) =
= exp − log 1 +
L(ζ) ,
s+t
s
where L(ζ) is the symmetric inverse-square graph Laplacian on the Hermite roots ζ1 < · · · < ζn .
Consequently, En (s, t) is symmetric positive definite and strictly positive doubly stochastic,
diagonalized by the exact orthonormal Gauss–Hermite quadrature basis v̂ (k) with degreeindependent eigenvalues and singular values λk = σk = (s/(s + t))k/2 (k = 0, . . . , n − 1). At
s = t = 1, this unconditionally resolves Hashemi’s spectral conjecture (arXiv:2604.11922) for
all n ≥ 2.
Second, we extend the quadrature-intertwining mechanism to non-symmetric doubly stochastic couplings across all classical Pearson convolutions, obtaining closed-form orthonormal
singular bases and exact squared singular values: σk2 = (a)k /(a + b)k for additive Laguerre
(a)
(b)
(b)
(a,b)
Ln ⊞n Ln , σk2 = (a)k /(b)k for multiplicative Laguerre–Jacobi Ln ⊠n Jn
(sharing the
identical right singular basis on 1⊥ , whence their Gram matrices commute), and

2
(b1 − a1 )k (b2 − n + 1)k
σk KnJac,⊠ (a1 , b1 , b2 ) =
·
(b2 − a1 )k (b1 − n + 1)k
(a ,b )

(b ,b )

for multiplicative Jacobi–Jacobi Jn 1 1 ⊠n Jn 1 2 .
Third, we prove the exact fourth-order Calogero–Moser identity ∇2 Φn (ζ) = 12L4 (ζ) =
2L(ζ)(L(ζ) + In ) in three lines, simultaneously diagonalizing the second-order finite free Stam
(s)
(t)
and entropy power (EPI) deficits at (Hn , Hn ) with mode weights (k + 1)2 and (k + 1),
respectively. This unconditionally establishes sharp local stability constants (72θ(1−θ)/(n2 (n−
1)2 ) for Stam and 6θ(1 − θ)Nn (Hen )/(n(n − 1)) for EPI, θ = s/(s + t), n ≥ 3) and uniformin-n finite free CLT convergence rates O(m−1 ) (general) and O(m−2 ) (symmetric) for the
standardized Fisher excess DFI (P ⊞m ). We also clarify both formulations of the p-Stam phase
transition at p∗ = 2, confirming ηp (En ) ≡ 2−1/2 against Hashemi’s threshold 21/p−1 and
proving a first-variation failure of scale-invariant p-Stam for every p ̸= 2 and n ≥ 4.
Fourth, we develop a multiplicative finite free information theory for positive-rooted polyd
nomials P, Q ∈ Pn+ . Using an Euler-operator intertwining identity for Θ = x dx
together with
the de Bruijn–Springer multiplicity bound, we prove universal multiplicative score transport
v(P ⊠n Q) = KP v(P ) = KQ v(Q) with strictly positive doubly stochastic log-root Jacobians,
yielding universal ℓp -monotonicity (1 ≤ p ≤ ∞). Via the Calogero–Sutherland cyclic identity,

1


P
zi zj
n(n2 −1)
2
e⊠
we isolate the exact hyperbolic floor Φ
= 2 i<j (zi −z
2 > 0, prove
n (P ) = ∥v(P )∥2 −
12
j)
an exact n = 2 multiplicative Stam identity, and establish all-n strict superadditivity across
both the Laguerre–Jacobi and Jacobi–Jacobi families with explicit positive-coefficient rational
(t)
certificates. Finally, introducing the finite free log-normal heat semigroup Mn ∈ Pn+ , we prove
(t)
(t)
d ⊠
an exact multiplicative de Bruijn identity dt χn (P ⊠n Mn ) = ∥v(P ⊠n Mn )∥22 and deduce
+
for all n ≥ 2 and all P, Q ∈ Pn the universal quantitative multiplicative entropy gain and
discriminant supermultiplicativity inequality
!
n−1
X
ek (Q)
⊠
⊠
> 0.
χn (P ⊠n Q) − χn (P ) >
log n
k/n
k |Q(0)|
k=1
All core algebraic identities, coercivity bounds, and rational certificates are independently
verified by an AST-pure exact-Q suite (14/14 checks, 464 rational cases), a constructive
Init-only Lean 4.36.0 library (181 audited declarations, zero forbidden axioms), and 50-digit
adversarial tests.

Contents
1 Introduction and Main Results
1.1 Statement of Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3

2 Proof of Theorem 1.1: Hermite Semigroup and Hashemi’s Conjecture

9

3 Proof of Theorem 1.2: Universal Gauss–Pearson SVD
3.1 Additive Laguerre Convolution (⊞n ) . . . . . . . . . . . . . . . . . . . . . . . . . .
3.2 Multiplicative Laguerre–Jacobi (⊠n ) and Cross-Operation Commutation . . . . . .
3.3 Multiplicative Jacobi–Jacobi Convolution (⊠n ) . . . . . . . . . . . . . . . . . . . .

11
11
13
14

4 Proof of Theorem 1.3: Calogero–Moser Identity, Stam–EPI Stability, and CLT 15
5 Proof of Theorem 1.4: Sharp p-Stam Phase Transition

17

6 Proof of Theorem 1.5: Multiplicative Finite Free Information Theory

19

7 Discussion and Open Problems

23

A Jacobi–Jacobi Positivity Certificate and Verification Summary
24
A.1 Self-Contained 71-Monomial Certificate for Theorem 1.5(iv) . . . . . . . . . . . . . 24
A.2 Independent Verification and Reproducibility Summary . . . . . . . . . . . . . . . 25

1

Introduction and Main Results

Finite free probability, introduced by Marcus, Spielman, and Srivastava [7] and developed systematically by Marcus [6] and Arizmendi–Perales [2], endows the space Pn of monic real-rooted
polynomials of degree n with two bilinear convolutions that act as exact finite-rank analogues of
Voiculescu’s free additive and multiplicative convolutions. Given monic polynomials
P (x) =

n
X
k=0

ak xn−k =

n
Y
(x − αi ),

Q(x) =

i=1

n
X
k=0

2

bk xn−k =

n
Y

(x − βj ),

j=1


with a0 = b0 = 1, their finite free additive convolution P ⊞n Q and finite free multiplicative
convolution P ⊠n Q are defined by


n
X
X (n − i)!(n − j)!

(P ⊞n Q)(x) =
ai bj  xn−k ,
(1.1)
n!(n − k)!
k=0

(P ⊠n Q)(x) =

i+j=k

n
X

(−1)k

ak bk n−k

.
n x

(1.2)

k

k=0

When P, Q ∈ Pn , we have P ⊞n Q ∈ Pn ; when P, Q belong to the open cone Pn+ of monic
polynomials with strictly positive simple roots, P ⊠n Q ∈ Pn+ (by Szegő–Walsh composition
and [7]).
Recently, Garza-Vargas, Srivastava, and Stier [4] established a finite free information theory for
⊞n , resolving conjectures of Shlyakhtenko and Gribinski by proving the finite free Stam inequality
and finite free entropy power inequality (EPI), with equality characterized uniquely by scaled
Hermite polynomials [4] (see also [5]). Specifically, for P ∈ Pn with simple roots α1 < · · · < αn ,
define the finite free score vector u(P ) ∈ Rn , finite free Fisher information Φn (P ), finite free
entropy χn (P ), and finite free entropy power Nn (P ) by
X
X
1
1
P ′′ (αi )
,
(1.3)
ui (P ) :=
=
,
Φn (P ) := ∥u(P )∥22 = 2
′
αi − αj
2P (αi )
(αi − αj )2
1≤i<j≤n
j̸=i


X
2
4
χn (P ) = |Disc(P )| n(n−1) . (1.4)
χn (P ) :=
log |αi − αj |,
Nn (P ) := exp
n(n − 1)
1≤i<j≤n

Then for all P, Q ∈ Pn with simple roots,
1
1
1
≥
+
,
Φn (P ⊞n Q)
Φn (P ) Φn (Q)

Nn (P ⊞n Q) ≥ Nn (P ) + Nn (Q).

(1.5)

In a subsequent study using deep generative optimization (FlowBoost), Hashemi [5] investigated
the linearization of ⊞n at the Hermite extremal pair (Hen , Hen ), exposing a doubly stochastic
coupling matrix En and formulating the following central spectral conjecture:
Conjecture (Hashemi [5]): The singular values of the doubly stochastic coupling matrix
En restricted to the mean-zero subspace 1⊥ ⊂ Rn are {2−k/2 : k = 1, . . . , n − 1},
independently of the degree n.
Conditional on this conjecture, Hashemi derived sharp local stability constants for the finite free
Stam inequality and uniform-in-n convergence rates for the finite free Central Limit Theorem
(CLT), and introduced a one-parameter family of ℓp -Stam inequalities exhibiting a phase transition
at p∗ = 2.
In this work we resolve Hashemi’s conjecture unconditionally for all n ≥ 2 and all variance
pairs (s, t) > 0, identify its underlying geometry as an exact Calogero–Moser Markov semigroup
and a universal Gauss–Pearson orthogonal-polynomial quadrature law across all classical additive
and multiplicative finite free convolutions, prove an exact fourth-order Calogero–Moser identity
that simultaneously diagonalizes both the Stam and EPI second-order stability landscapes, clarify
both formulations of the p-Stam phase transition, and develop the first systematic multiplicative
finite free information theory for ⊠n .

1.1

Statement of Main Theorems

Throughout, (x)k :=
(with (x)0

Qk−1

j=0 (x − j) and (x)

k :=

Qk−1

j=0 (x + j) denote the falling and rising factorials

= (x)0 = 1). Let
⌊n/2⌋

Hn(s) (x) :=


 s r
n!
x
n−2r
n/2
−
x
= s Hen √
(n − 2r)! r!
2
s
r=0

X

3


denote the monic scaled probabilists’ Hermite polynomial of variance parameter s > 0 (so
(1)
(s)
(t)
(s+t)
Hen = Hn satisfies He′′n − xHe′n + nHen = 0 and Hn ⊞n Hn = Hn
), and let ζ1 < · · · < ζn
be the roots of Hen . For any P, Q ∈ Pn with
simple
roots
α
<
·
·
·
<
αn and output roots
1
n
(s)
∂γℓ
γ1 < · · · < γn of R = P ⊞n Q, let JP = ∂αi
denote the root-map Jacobian; for P = Hn
ℓ,i=1
(t)
and Q = Hn , write En (s, t) := JH (s) and En := En (1, 1).
n

Theorem 1.1 (Resolution of Hashemi’s Conjecture and Calogero–Moser Semigroup Law). Let
n ≥ 2 and s, t > 0, and let L(ζ) ∈ Rn×n be the symmetric Hermite Calogero–Moser graph
Laplacian
X
1
1
L(ζ)ij := −
(i
=
̸
j),
L(ζ)
:=
.
(1.6)
ii
2
(ζi − ζj )
(ζi − ζj )2
j̸=i

Then:
(i) Exact Matrix Semigroup Law: The linearized coupling matrix satisfies

En (s, t) =

s
s+t

L(ζ)


t
= exp − log 1 +
L(ζ) .
s

(1.7)

(ii) Exact Gauss–Hermite Spectral Decomposition: En (s, t) is symmetric positive definite
and strictly positive doubly stochastic, with exact orthonormal eigenbasis
s
Hen−1−k (ζi )
n!
(k)
v̂i :=
(k = 0, 1, . . . , n − 1; i = 1, . . . , n),
(1.8)
(n − 1 − k)! He′n (ζi )
and degree-independent eigenvalues and singular values
k/2

s
,
λk (En (s, t)) = σk (En (s, t)) =
s+t

k = 0, 1, . . . , n − 1.

(1.9)

Moreover, L(ζ)v̂ (k) = k2 v̂ (k) for every k = 0, . . . , n − 1, with v̂ (0) = √1n 1 and v̂ (1) = √ 1

n(n−1)

ζ.

(iii) Resolution of Hashemi’s Conjecture: At s = t = 1, the singular values of En on 1⊥
are {2−k/2 : k = 1, . . . , n − 1} for all n ≥ 2.
The quadrature-intertwining mechanism of Theorem 1.1 extends far beyond symmetric matrices
and the Hermite family. Define the monic finite free Laguerre and Jacobi polynomials
 
 
n
n
X
X
(a)
k n
n−k
(a,b)
k n (a)k n−k
Ln (x) :=
(−1)
(a)k x
,
Jn (x) :=
(−1)
x
,
(1.10)
k
k (b)k
k=0

k=0

(a)

which belong to Pn+ whenever a > n − 1 (for Ln , orthogonal on (0, ∞) with weight xa−n e−x ) and
(a,b)
whenever a > n−1 and b > a+n−1 (for Jn , orthogonal on (0, 1) with weight xa−n (1−x)b−a−n ).
(a)
(b)
(a+b)
(b)
(a,b)
(a)
They form exact convolution semigroups: Ln ⊞n Ln = Ln
, Ln ⊠n Jn
= Ln , and
(a ,b )
(b ,b )
(a ,b )
Jn 1 1 ⊠n Jn 1 2 = Jn 1 2 . For multiplicative convolution R = P ⊠n Q with simple positive
roots z1 < · · · < zn of P and w1 < · · · < wn of R, define the log-root Jacobian
(KP )ℓi :=

∂ log wℓ
zi ∂wℓ
=
.
∂ log zi
wℓ ∂zi

(1.11)

Theorem 1.2 (Universal Gauss–Pearson Singular Value Decomposition). Let n ≥ 2. Across
all classical Laguerre and Jacobi finite free convolutions, the root or log-root coupling matrix is
strictly positive doubly stochastic and admits an explicit closed-form singular value decomposition
via Gauss–Pearson quadrature:
4


(a)

(b)

(i) Additive Laguerre (⊞n ): For a, b > n − 1, the root Jacobian EnLag,⊞ (a, b) of Ln ⊞n Ln =
(a+b)
Ln
is non-symmetric for n ≥ 3 (with n-dependent eigenvalues), yet its singular values
are independent of n:
s

(a)k
σk EnLag,⊞ (a, b) =
,
k = 0, 1, . . . , n − 1,
(1.12)
(a + b)k
(k)

(a−k)

(a)

with orthonormal right singular vectors v̂i (a) ∝ Ln−1−k (zi )/(Ln )′ (zi ) and left singular
(k)

(a+b−k)

(a+b) ′

vectors ûℓ (a + b) ∝ Ln−1−k (wℓ )/(Ln

) (wℓ ).

(ii) Multiplicative Laguerre–Jacobi (⊠n ) and Cross-Operation Commutation: For
(b)
(a,b)
(a)
b > a + n − 1 and a > n − 1, the log-root Jacobian KnLag,⊠ (b → a) of Ln ⊠n Jn
= Ln
has n-independent singular values
s

(a)k
σk KnLag,⊠ (b → a) =
,
k = 0, 1, . . . , n − 1.
(1.13)
(b)k
Moreover, on 1⊥ (k = 1, . . . , n − 1), KnLag,⊠ (b → a) and EnLag,⊞ (b, c) share the exact same
orthonormal right singular basis {v̂ (k) (b)}n−1
k=1 , so their Gram matrices commute identically
for all c > n − 1:
h
i
⊤
⊤
EnLag,⊞ (b, c) EnLag,⊞ (b, c), KnLag,⊠ (b → a) KnLag,⊠ (b → a) = 0.
(1.14)
(iii) Multiplicative Jacobi–Jacobi (⊠n ): For b2 > b1 +n−1, b1 > a1 +n−1, and a1 > n−1, the
(a ,b )
(b ,b )
(a ,b )
log-root Jacobian KnJac,⊠ (a1 , b1 , b2 ) of Jn 1 1 ⊠n Jn 1 2 = Jn 1 2 is diagonalized via the inter(a1 −1+k,b1 −1)
twined polynomials T ⊠(b1 ,b2 ) (δPk ) = bb12 δRk with δPk (x) = xk Jn−1−k
(x) and δRk (x) =
(a −1+k,b2 −1)

1
xk Jn−1−k

Jn

(k)

(x), defining orthogonal singular vectors ui (b) = −δPk (zi )/(zi Pn′ (zi ))

(a ,b)

(Pn = Jn 1 ), with exact squared singular values
2 (b1 − a1 )k (b2 − n + 1)k
σk KnJac,⊠ (a1 , b1 , b2 ) =
·
(b2 − a1 )k (b1 − n + 1)k
=

k−1
Y
j=0

(b1 − a1 − j)(b2 − n + 1 + j)
∈ (0, 1],
(b2 − a1 − j)(b1 − n + 1 + j)

(1.15)

for k = 0, 1, . . . , n − 1, strictly decreasing in k from σ0 = 1.
Returning to the Hermite equilibrium, En (s, t) simultaneously diagonalizes the Hessian of the
finite free Fisher information Φn , delivering complete second-order stability theorems for both
the Stam
and the EPI as well as uniform-in-n CLT rates. For any monic polynomial
Qinequality
n
P (x) = i=1 (x − αi ) ∈ Pn with simple roots and any root perturbation δα ∈ Rn , we denote by
P [εδα](x) :=

n
Y


x − (αi + ε δαi )

i=1
(s)

the root-perturbed polynomial (so Hn [εδα] has roots

√

s ζi + ε δαi ).

Theorem 1.3 (Fourth-Order Calogero–Moser Identity, Sharp Stam–EPI Stability, and Uniform
s
∈ (0, 1), and Φ0 := Φn (Hen ) = n(n−1)
.
CLT). Let n ≥ 2, s, t > 0, θ := s+t
4

5


(i) Exact Fourth-Order Calogero–Moser Identity: Let L4 (ζ) P
be the symmetric inverse−4
fourth-power Laplacian L4 (ζ)ij = −(ζi − ζj ) (i ̸= j), L4 (ζ)ii = j̸=i (ζi − ζj )−4 . Then for
every n ≥ 2,
∇2 Φn (ζ) = 12 L4 (ζ) = 2 L(ζ)(L(ζ) + In ) ,
(1.16)
so ∇2 Φn (ζ) commutes with L(ζ) and En (s, t), with eigenvalues k(k+2)
on v̂ (k) (k = 0, . . . , n−
2
n(n−1)(2n+5)
1) and exact trace Tr(12L4 (ζ)) =
.
12
P
(k) and δβ =
(ii) Exact Second-Order Stam and EPI Deficits: Expand δα = n−1
k=0 ak v̂
Pn−1
(s)
(t)
(k) around H
n and Hn , and set
k=0 bk v̂
2
Qk (a, b; θ) := a2 + b2 − θk/2 a + (1 − θ)k/2 b ,
∆Stam (P, Q) := Φn (P ⊞n Q)−1 − Φn (P )−1 − Φn (Q)−1 ,
∆EPI (P, Q) := Nn (P ⊞n Q) − Nn (P ) − Nn (Q).
Then as ε → 0:
n−1


∆Stam Hn(s) [εδα], Hn(t) [εδβ] =

X
4ε2
(k + 1)2 Qk (ak , bk ; θ) + O(ε3 ),
n2 (n − 1)2

 Nn (Hen ) ε
∆EPI Hn(s) [εδα], Hn(t) [εδβ] =
n(n − 1)

k=2
2 n−1
X

(k + 1) Qk (ak , bk ; θ) + O(ε3 ).

(1.17)

(1.18)

k=2

Let Πng be the orthogonal projection onto the non-Gaussian subspace span{1, ζ}⊥ (which
is nontrivial for n ≥ 3; for n = 2, ∆Stam = ∆EPI ≡ 0). Then for every n ≥ 3 and all
δα, δβ ∈ Rn with ∥Πng δα∥22 + ∥Πng δβ∥22 > 0,

(s)
(t)
∆Stam Hn [εδα], Hn [εδβ]
72 θ(1 − θ)
 ≥ 2
lim 2
,
2
2
ε→0 ε ∥Πng δα∥ + ∥Πng δβ∥
n (n − 1)2
2
2

(s)
(t)
∆EPI Hn [εδα], Hn [εδβ]
6 θ(1 − θ) Nn (Hen )
 ≥
lim 2
,
2
2
ε→0 ε ∥Πng δα∥ + ∥Πng δβ∥
n(n − 1)
2
2

(1.19)
(1.20)

with sharp equality if and only if Πng δα = a2 v̂ (2) , Πng δβ = b2 v̂ (2) , and (1 − θ)a2 = θb2 .
(iii) Uniform-in-n Finite Free CLT Decay: Define the scale-invariantPstandardized Fisher
n
1
2
excess DFI (P ) := σ 2 (P )Φn (P ) − Φ0 ≥ 0, where σ 2 (P ) := n(n−1)
i=1 (αi − ᾱ) . For
P
(k) and its m-fold additive convolution P ⊞m , for each
P = Hen [εδα] with δα = n−1
k=0 ak v̂
fixed m ≥ 1 as ε → 0,
n−1

DFI (P

⊞m

ε2 X
)=
(k + 1)2 m−(k−1) a2k + Om,n,δα (ε3 ),
4

(1.21)

k=2

⊞m

)
FI (P
yielding the degree-independent leading-order contractions limε→0 DD
≤ m−1 for genFI (P )
⊞m

)
FI (P
eral non-Gaussian perturbations and limε→0 DD
≤ m−2 whenever the skewness mode
FI (P )
vanishes (a2 = 0, in particular for all symmetric polynomials).

Theorem 1.1 also clarifies
formulations of the ℓp -Stam phase transition discovered
Pn both natural
p
in [5]. Let Φn,p (P ) := i=1 |ui (P )| = ∥u(P )∥pp for p > 0.
Theorem 1.4 (Spectral Confirmation of Hashemi’s ℓp -Threshold and Scale-Invariant p-Stam
Obstruction). Let n ≥ 2.

6


(i) Hashemi’s ℓp -Stam Threshold (p > 1): Consider Hashemi’s ℓp -Stam inequality Φn,p (P ⊞n
Q)−1/(p−1) ≥ Φn,p (P )−1/(p−1) + Φn,p (Q)−1/(p−1) . Because u(Hen ) = 12 ζ is an exact eigenvector of En with eigenvalue 2−1/2 , the Hermite ℓp -contraction ratio is identically
ηp (En ) :=

∥En u(Hen )∥p
= 2−1/2
∥u(Hen )∥p

∀ n ≥ 2, ∀ p > 0.

Comparing ηp (En ) = 2−1/2 against the threshold η ∗ (p) = 21/p−1 confirms the exact Hermite
trichotomy at p∗ = 2: the pair (Hen , Hen ) strictly violates Hashemi’s p-Stam inequality for
every p > 2, achieves equality at p = 2, and strictly satisfies it for every 1 < p < 2.
(ii) Scale-Invariant p-Stam Obstruction (p > 0): Consider the scale-invariant p-Stam
−2
−2
functional ∆n,p (P, Q) := ∥u(P ⊞n Q)∥−2
p −∥u(P )∥p −∥u(Q)∥p . Although ∆n,p (Hen , Hen ) =
0 identically for all p > 0, along any odd root perturbation (δα, δβ) (where the zero root
p
at i = n+1
2 for odd n remains identically zero and drops out of ∥u∥p ) its first variation at
(Hen , Hen ) is proportional to
(
√
|ζi |p−1 sgn(ζi ), ζi ̸= 0,
gp (ζ)i :=
gp (ζ), ( 2 En − In ) L(ζ)(δα + δβ) ,
0,
ζi = 0.
√
Since ker( 2En − In ) ∩ 1⊥ = span{ζ} by Theorem 1.1 and Hen has at least two distinct
positive roots for every n ≥ 4, gp (ζ) ∈
/ span{1, ζ} for every p ̸= 2. Consequently, for every
n ≥ 4 and every p =
̸ 2 (both p > 2 and p < 2), the first variation is strictly nonzero and the
scale-invariant p-Stam inequality fails.
Q
Finally, we initiate a multiplicative finite free information theory on Pn+ . For P (x) = ni=1 (x −
zi ) ∈ Pn+ with simple positive roots 0 < z1 < · · · < zn , define the multiplicative finite free score
vector v(P ) ∈ Rn and multiplicative finite free entropy χ⊠
n (P ) by


log zi − log zj
n−1
1 X zi + zj
1X
vi (P ) := zi ui (P ) −
=
coth
,
(1.22)
=
2
2
zi − zj
2
2
j̸=i

χ⊠
n (P ) :=

X
1≤i<j≤n

so that


|zi − zj |
log √
zi zj

j̸=i


X

=

1≤i<j≤n


log zi − log zj
,
log 2 sinh
2

(1.23)

∂χ⊠
n
i=1 vi (P ) = 0 identically and vi (P ) = ∂ log zi .

Pn

Theorem 1.5 (Multiplicative Finite Free Information Theory). Let n ≥ 2 and P, Q ∈ Pn+ have
simple positive roots.
(i) Universal Multiplicative Score Transport: The log-root Jacobians KP , KQ of P ⊠n Q
are strictly positive doubly stochastic matrices satisfying
v(P ⊠n Q) = KP v(P ) = KQ v(Q).

(1.24)

(ii) Universal
ℓp -Fisher Monotonicity:
For
 function ψ : R → R, one has
Pn
Pn
Pnevery convex
i=1 ψ(vi (P ⊠n Q)) ≤ min
i=1 ψ(vi (P )),
i=1 ψ(vi (Q)) . In particular, for all p ∈ [1, ∞],
∥v(P ⊠n Q)∥p ≤ min(∥v(P )∥p , ∥v(Q)∥p ) .

(1.25)

(iii) Calogero–Sutherland Hyperbolic Floor and Exact Pearson Energies: The squared
ℓ2 -score satisfies the exact decomposition
2

n(n − 1)
2
e⊠
Φ
=2
n (P ) := ∥v(P )∥2 −
12

X
1≤i<j≤n

zi zj
1
=
2
(zi − zj )
2

1

X
2
1≤i<j≤n sinh


log zi −log zj
2

 > 0,
(1.26)

7


e⊠
e⊠
e⊠
with Φ
n (P ⊠n Q) ≤ min(Φn (P ), Φn (Q)), and evaluates in closed form on the Laguerre and
Jacobi families as
2
∥v(L(a)
n )∥2 =

n(n − 1)
a,
4

n(n − 1) a(b − n + 1)
.
4
b−a−n+2

∥v(Jn(a,b) )∥22 =

(1.27)

(iv) Exact n = 2 Multiplicative Stam Identity and All-n Pearson Superadditivity: For
n = 2 and all P, Q ∈ P2+ ,
1
e ⊠ (P ⊠2 Q)
Φ
2

=

1
e ⊠ (P )
Φ
2

+

1
e ⊠ (Q)
Φ
2

+

1
e ⊠ (Q)
e ⊠ (P ) Φ
2Φ
2
2

>

1
e ⊠ (P )
Φ
2

+

1
e ⊠ (Q)
Φ
2

.

(1.28)

Moreover, for every n ≥ 2, the renormalized multiplicative Stam inequality
1
e ⊠ (P ⊠n Q)
Φ
n

>

1
e ⊠ (P )
Φ
n

+

1

(1.29)

e ⊠ (Q)
Φ
n
(b)

(a,b)

(a)

holds strictly across the entire Laguerre–Jacobi family Ln ⊠n Jn
= Ln (b > a + n − 1,
(a1 ,b1 )
(b ,b )
(a ,b )
a > n − 1) and across the entire Jacobi–Jacobi family Jn
⊠n Jn 1 2 = Jn 1 2 (b2 >
b1 + n − 1, b1 > a1 + n − 1, a1 > n − 1).
(v) Exact Multiplicative de Bruijn Identity: For every t > 0, the finite free log-normal
heat kernel
 
n
X
t
(t)
k n
Mn (x) :=
(−1)
e 2 k(n−k) xn−k
(1.30)
k
k=0

(s)

(t)

(s+t)

belongs to Pn+ and forms a multiplicative semigroup Mn ⊠n Mn = Mn
. Along the flow
(t)
Pt := P ⊠n Mn , the log-roots θi (t) := log zi (t) satisfy the Calogero–Sutherland gradient flow
θ̇i (t) = vi (Pt ), and the multiplicative entropy satisfies the exact de Bruijn identity

n(n2 − 1)
d ⊠
e⊠
χn P ⊠n Mn(t) = ∥v(Pt )∥22 = Φ
n (Pt ) +
dt
12

∀ t ≥ 0.

(1.31)

(vi) Universal Quantitative Multiplicative Entropy Gain and Discriminant Supermultiplicativity: Let ek (Q) > 0 denote the k-th elementary symmetric polynomial of the roots
of Q ∈ Pn+ (so en (Q) = |Q(0)|). For every n ≥ 2 and all P, Q ∈ Pn+ with simple positive
roots,
!
n−1
X
ek (Q)
⊠
⊠
χn (P ⊠n Q) − χn (P ) >
log n
> 0,
(1.32)
k/n
k |Q(0)|
k=1
and equivalently,
n−1

Disc(P ⊠n Q)
Disc(P ) Y
>
|P (0)Q(0)|n−1
|P (0)|n−1

k=1

e (Q)
 k
n
k/n
k |Q(0)|

!2
.

(1.33)

Conjecture 1.6 (Universal Renormalized Multiplicative Finite Free Stam Inequality). For every
n ≥ 2 and all P, Q ∈ Pn+ with simple positive roots,
1
e ⊠ (P ⊠n Q)
Φ
n

>

1
e ⊠ (P )
Φ
n

+

1
e ⊠ (Q)
Φ
n

,

with ratio approaching 1 in the small-dispersion Hermite limit zi = eεζi , ε → 0+ (which recovers (1.5)).

8


Table 1: Summary of exact Gauss–Pearson singular value decompositions (Theorems 1.1 and 1.2).
All four coupling matrices are strictly positive doubly stochastic.
Convolution Family
(s)

2

Coupling

(t)

Symmetry


s
s+t

L(ζ)

Symmetric PD

Hermite Hn ⊞n Hn

En (s, t) =

(a)
(b)
Laguerre Ln ⊞n Ln

EnLag,⊞ (a, b)

Non-symmetric

Laguerre ⊠n Jacobi

KnLag,⊠ (b → a)

Non-symmetric

Jacobi ⊠n Jacobi

KnJac,⊠ (a1 , b1 , b2 )

Non-symmetric

Exact σk2 (k = 0, . . . , n − 1)

k
s
(n-indep.)
s+t
(a)k
(a+b)k (n-indep.)
(a)k
(b)k (n-indep.)
(b1 −a1 )k (b2 −n+1)k
(b2 −a1 )k (b1 −n+1)k

Proof of Theorem 1.1: Hermite Semigroup and Hashemi’s
Conjecture

We begin with the constant-coefficient differential representation of ⊞n [6]. Let R≤n [x] be
the (n +
P1)-dimensional space of real polynomials of degree at most n. For a fixed monic
Q(x) = nj=0 bj xn−j ∈ R≤n [x], define the linear operator TQ⊞ : R≤n [x] → R≤n [x] by extending (1.1)
P
bilinearly to arbitrary F (x) = ni=0 fi xn−i ∈ R≤n [x] (allowing f0 = 0).
LemmaP2.1 (Constant-Coefficient Differential Representation). For every monic polynomial
Q(x) = nj=0 bj xn−j and every F ∈ R≤n [x],
TQ⊞ (F )(x) =

n
X
(n − j)!

n!

j=0

bj F (j) (x).

(2.1)
(t)

d
In particular, TQ⊞ commutes with ∂x = dx
on R≤n [x]. For Q = Hn , T ⊞(t) = exp(− 2t ∂x2 ) on
Hn

R≤n [x], and hence


(s)
(s+t)
= Hm
T ⊞(t) Hm

∀ m ∈ {0, 1, . . . , n}, ∀ s, t > 0.

Hn

(2.2)

Proof. Evaluating the right-hand side of (2.1) on the basis monomial F (x) = xn−i (0 ≤ i ≤ n)
gives
n−i
X
(n − j)!
(n − i)!
bj
xn−(i+j) ,
n!
(n − i − j)!
j=0

which coincides term-by-term with (1.1) upon setting k = i + j. Being a constant-coefficient
(t)
n!
polynomial in ∂x , TQ⊞ commutes with ∂x . For Q = Hn , b2r = (n−2r)!r!
(−t/2)r and b2r+1 = 0, so
r
r
P
t
s 2
2
⌊n/2⌋
(s)
(n−2r)!
(−t/2)
∂x2r = e− 2 ∂x on R≤n [x]. Since Hm = e− 2 ∂x xm , the
and T ⊞(t) = r=0 (−t/2)
n! b2r =
r!
r!
Hn

t

2

s

2

s+t

2

heat semigroup property e− 2 ∂x e− 2 ∂x = e− 2 ∂x yields (2.2).
Lemma 2.2 (Linearized Root-Map Formula). Let P, Q ∈ Pn be such that P has simple roots
z1 < · · · < zn and
P ⊞n Q has simple roots w1 < · · · < wn . For any δα ∈ Rn , let
PnR =
δαi
δP (x) := −P (x) i=1 x−z
∈ R<n [x] be the unique polynomial of degree at most n − 1 with
i
′
δP (zi ) = −P (zi )δαi . Then

TQ⊞ (δP ) (wℓ )
(JP δα)ℓ = −
(ℓ = 1, . . . , n).
(2.3)
R′ (wℓ )
Q
Proof. Set Pε (x) := ni=1 (x − (zi + εδαi )) = P (x) + εδP (x) + O(ε2 ). By bilinearity of ⊞n ,
Rε := Pε ⊞n Q = R + εTQ⊞ (δP ) + O(ε2 ). Expanding Rε (wℓ + εδγℓ + O(ε2 )) = 0 to first order in ε
gives R′ (wℓ )δγℓ + (TQ⊞ δP )(wℓ ) = 0, which is (2.3).
9


Proof of Theorem 1.1. Step 1: Exact eigenvectors and eigenvalues. Apply Lemma 2.2
√
√
(s)
(t)
(s+t)
with P = Hn , Q = Hn , R = Hn
, roots zi = s ζi and wℓ = s + t ζℓ , and derivatives
P ′ (zi ) = s(n−1)/2 He′n (ζi ), R′ (wℓ ) = (s + t)(n−1)/2 He′n (ζℓ ). For each k ∈ {0, 1, . . . , n − 1}, set
(s)
m := n − 1 − k and choose δP := Hm ∈ R<n [x]. The corresponding input root perturbation
vector u(k) ∈ Rn has entries
(s) √
m−(n−1) Hem (ζi )
Hen−1−k (ζi )
Hm ( s ζi )
(k)
= −s−k/2
.
ui = − (n−1)/2 ′
= −s 2
′
Hen (ζi )
He′n (ζi )
s
Hen (ζi )
(s)

(s+t)

By Lemma 2.1, T ⊞(t) (Hm ) = Hm
Hn

(k)

(En (s, t) u

, so (2.3) gives


k/2
(s+t) √
s
Hm ( s + t ζℓ )
(k)
−k/2 Hen−1−k (ζℓ )
=
)ℓ = −
uℓ .
= −(s + t)
′
′
(n−1)/2
s+t
Hen (ζℓ )
(s + t)
Hen (ζℓ )

Hence u(k) is an exact eigenvector of En (s, t) with eigenvalue (s/(s + t))k/2 .
Step 2: Exact Euclidean orthonormality via Gauss–Hermite quadrature. The monic
2
probabilists’ Hermite polynomials {Hem }m≥0 are orthogonal with respect to dγ(x) = √12π e−x /2 dx
R
with squared norms R Hem (x)2 dγ(x) = m! and satisfy He′n (x) = nHen−1 (x). By Gauss–Hermite
quadrature (Szegő [9], Theorem 3.4.1), the quadrature weights at ζ1 , . . . , ζn are
R
2
(n − 1)!
n!
R Hen−1 dγ
=
,
wi =
=
′
′
′
′
1
Hen (ζi )Hen−1 (ζi )
[Hen (ζi )]2
Hen (ζi ) · n Hen (ζi )
R
P
and ni=1 wi F (ζi ) = R F (x) dγ(x) holds identically for every polynomial F of degree at most
2n − 1. For any k, ℓ ∈ {0, . . . , n − 1}, deg(Hen−1−k Hen−1−ℓ ) = 2n − 2 − k − ℓ ≤ 2n − 2 < 2n, so
n
X
Hen−1−k (ζi )Hen−1−ℓ (ζi )
i=1

[He′n (ζi )]2
(k)

n

=

(n − 1 − k)!
1 X
wi Hen−1−k (ζi )Hen−1−ℓ (ζi ) =
δk,ℓ .
n!
n!
i=1

q

Hen−1−k (ζi )
n!
form an orthonormal eigenbasis of Rn for En (s, t)
(n−1−k)!
He′n (ζi )
with strictly positive eigenvalues (s/(s + t))k/2 . Therefore En (s, t) is symmetric positive definite
and its singular values coincide identically with its eigenvalues (1.9). For k = 0, He′n = nHen−1
(0)
gives v̂i = √1n ; for k = 1, the recurrence Hen (x) = xHen−1 (x) − (n − 1)Hen−2 (x) at ζi gives
(1)
Hen−2 (ζi )
ζi
= n(n−1)
, whence v̂i = √ ζi
.
He′n (ζi )
n(n−1)

Thus the unit vectors v̂i

=

Step 3: Exact Calogero–Moser semigroup law and strict doubly stochasticity. Fix
τ 2
(τ )
s > 0 and consider the backward heat flow Rτ (x) := P ⊞n Hn = e− 2 ∂x P (x) for τ ≥ 0 starting from
(s)
a smooth perturbation P of Hn . Then ∂τ Rτ = − 12 Rτ′′ , so the simple roots λ1 (τ ) < · · · < λn (τ )
of Rτ obey the deterministic Dyson flow
λ̇i (τ ) = −

X
(∂τ Rτ )(λi (τ ))
Rτ′′ (λi (τ ))
1
=
=
= ui (λ(τ )).
′
′
Rτ (λi (τ ))
2Rτ (λi (τ ))
λi (τ ) − λj (τ )
j̸=i

√
(s)
(s+τ )
At P = Hn , Rτ = Hn
has roots λ(τ ) = s + τ ζ. Differentiating the flow with respect to the
)
initial root vector λ(0) yields the variational matrix ODE for M (τ ) := En (s, τ ) = ∂λ(τ
∂λ(0) :
√
d
∂u
1
M (τ ) =
(λ(τ )) M (τ ) = −L( s + τ ζ) M (τ ) = −
L(ζ) M (τ ),
dτ
∂λ
s+τ

M (0) = In ,

∂ui
∂ui
using ∂λ
= (λi −λj )−2 = −L(λ)ij (i ̸= j), ∂λ
= −L(λ)ii , and (−2)-homogeneity of L. Integrating
j
i
from τ = 0 to τ = t gives (1.7):
 Z t


 
L(ζ)
dτ
t
s
En (s, t) = exp −
L(ζ) = exp − log 1 +
L(ζ) =
.
s
s+t
0 s+τ

10


Figure 1: Universal Gauss–Pearson singular value collapse across classical finite free convolutions
(Theorems 1.1 and 1.2). (a)p
Exact degree-independent singular values σk = 2−k/2 for Hermite
⊞n (n = 3, 5, 8) and σk = (a)k /(a + b)k for non-symmetric Laguerre ⊞n (a = 10, b = 16;
n = 4, 7). (b) Exact closed-form squared singular values (1.15) for multiplicative Jacobi ⊠n
(a1 = 10, b1 = 18, b2 = 30; n = 3, 5, 7) overlaid with numerical SVD.
Comparing spectral decompositions yields L(ζ)v̂ (k) = k2 v̂ (k) (an independent proof of the Ahmed–
Bruschi–Calogero–Olshanetsky–Perelomov spectrum [1]). Finally, because −L(ζ) is symmetric
with strictly positive off-diagonal entries (ζi − ζj )−2 > 0 and zero row/column sums, exp(−τ L(ζ))
is strictly positive doubly stochastic for every τ > 0. Setting s = t = 1 proves (iii).

3

Proof of Theorem 1.2: Universal Gauss–Pearson SVD

We now show that the quadrature-intertwining mechanism of Section 2 extends across all classical
Laguerre and Jacobi convolutions, even when the resulting doubly stochastic coupling matrix is
genuinely non-symmetric (Figure 1).

3.1

Additive Laguerre Convolution (⊞n )


P
(a)
Recall from (1.10) that Ln (x) = nk=0 (−1)k nk (a)k xn−k for a > n − 1. By Chu–Vandermonde’s

P
(a)
(b)
(a+b)
identity i+j=k ki (a)i (b)j = (a + b)k , (1.1) yields Ln ⊞n Ln = Ln
.
Lemma 3.1 (Laguerre Intertwining and Quadrature Weights). Let n ≥ 2 and a, b > n − 1.
(i) For every k ∈ {0, 1, . . . , n − 1} and m := n − 1 − k,


(a+b−k)
T ⊞(b) L(a−k)
= Lm
.
m

(3.1)

Ln

(a)

(ii) Ln is the monic Laguerre polynomial orthogonal on (0, ∞) with respect to wα (x) = xα e−x ,
R ∞ (m+α)
α = a − n > −1, with squared norm hm (α) = 0 [Lm
(x)]2 xα e−x dx = m! Γ(m + α + 1).
Its Gauss–Laguerre quadrature weights at its roots z1 < · · · < zn satisfy
wi =

n! Γ(a + 1)
(a)

zi [(Ln )′ (zi )]2

(i = 1, . . . , n).

(b)

Proof. For (i), apply Lemma 2.1 with Q = Ln : on any monomial xr (r ≤ n),
 
 
r
r
X
X
(n − j)!
n
r!
r
T ⊞(b) (xr ) =
(−1)j
(b)j
xr−j =
(−1)j
(b)j xr−j .
Ln
n!
j
(r − j)!
j
j=0

j=0

11

(3.2)


(a−k)

Applying this to Lm


T ⊞(b) L(a−k)
m
Ln


(x) =

Pm

i m
m−i and invoking Chu–Vandermonde gives
i=0 (−1) i (a − k)i x




  X  
m
X
m 
r
(a+b−k)
=
(−1)r
(a − k)i (b)j  xm−r = Lm
(x).
r
i
r=0

i+j=r

(a)

For (ii), comparing coefficients of xn−r shows that P = Ln satisfies the Laguerre ODE xP ′′ +
(a − n + 1 − x)P ′ + nP = 0 and the exact structure identity
 
n
X
r n
xP (x) − nP (x) =
(−r)(−1)
(a)r xn−r
r
r=1


n−1
X
(a−1)
j n−1
= na
(−1)
(a − 1)j xn−1−j = na Ln−1 (x).
j
′

j=0

(a−1)

Since Ln−1 is the monic orthogonal polynomial of degree n − 1 for the same weight xa−n e−x (as
′

(a−1)

(a − 1) − (n − 1) = a − n), evaluating at P (zi ) = 0 yields Ln−1 (zi ) = zi Pna(zi ) . Substituting into
(a−n)
the Christoffel–Darboux Gauss quadrature weight formula wi = ′ hn−1(a−1)
gives
P (zi )Ln−1 (zi )

wi =

(n − 1)! Γ(a)
′

P ′ (zi ) · zi Pna(zi )

=

n! Γ(a + 1)
.
zi [P ′ (zi )]2
(a−k)

Proof of Theorem 1.2(i). For each k ∈ {0, . . . , n − 1} and m = n − 1 − k, set δPk = Lm , giving
(k)
(a−k)
(a)
root vector vi (a) := −Lm (zi )/(Ln )′ (zi ). By Lemma 2.2 and (3.1), EnLag,⊞ (a, b) v (k) (a) =
(k)
(a+b−k)
(a+b) ′
v (k) (a + b) where vℓ (a + b) := −Lm
(wℓ )/(Ln
) (wℓ ). Computing the Euclidean inner
product via (3.2),
v

(k)

(a), v

(ℓ)

(a) =

(a−k)
(a−ℓ)
n
X
Ln−1−k (zi ) Ln−1−ℓ (zi )
(a)

i=1
(a−k)

[(Ln )′ (zi )]2

n

=

X
1
(a−k)
(a−ℓ)
wi zi Ln−1−k (zi ) Ln−1−ℓ (zi ).
n! Γ(a + 1)
i=1

(a−ℓ)

Because x Ln−1−k (x)Ln−1−ℓ (x) has degree 2n − 1 − k − ℓ ≤ 2n − 1, Gauss–Laguerre quadrature is
exact:
Z ∞
1
(a−k)
(a−ℓ)
(k)
(ℓ)
v (a), v (a) =
Ln−1−k (x) Ln−1−ℓ (x) xa−n+1 e−x dx.
n! Γ(a + 1) 0
(a−k)

For every k ∈ {0, . . . , n − 1}, the weight exponent of Ln−1−k is (a − k) − (n − 1 − k) = a − n + 1,
(a−k)

a−n+1 e−x . Hence
so {Ln−1−k }n−1
k=0 are mutually orthogonal for the single shifted weight x

v (k) (a), v (ℓ) (a) =

(n − 1 − k)! Γ(a − k + 1)
(n − 1 − k)!
δk,ℓ =
δk,ℓ .
n! Γ(a + 1)
n! (a)k

(3.3)

The identical orthogonality holds at parameter a+b, so the unit vectors v̂ (k) (a) = v (k) (a)/∥v (k) (a)∥2
and û(k) (a + b) = v (k) (a + b)/∥v (k) (a + b)∥2 form orthonormal bases of Rn satisfying
s
(a)k
∥v (k) (a + b)∥2 (k)
Lag,⊞
(k)
En
(a, b) v̂ (a) =
û (a + b) =
û(k) (a + b).
(k)
(a
+
b)
∥v (a)∥2
k
Strict positivity and doubly stochasticity of EnLag,⊞ (a, b) follow directly from additive root interlacing for all n ≥ 2: row sums equal 1 by translation
− c) ⊞n Q(x) = (P ⊞n Q)(x − c),
P invariance
P P (x P
column sums equal 1 by linearity of the trace ℓ wℓ = i zi + j yj , and for every fixed i and
+
λ ∈ R, Pλ (x) = (x − λ)Si (x) (Si (x) = P (x)/(x − zi ) ∈ Pn−1
) is real-rooted, so Rλ = Pλ ⊞n Q =
12


R + (zi − λ)TQ⊞ (Si ) is real-rooted for all λ ∈ R (by [7]), forcing TQ⊞ (Si ) to weakly interlace R and
hence (EnLag,⊞ )ℓi ≥ 0. For strict positivity across all n ≥ 2, note from Lemma 2.1 that for any
(n−1−j)! n−j
F ∈ R≤n−1 [x] we have TQ⊞ (F ) = F ⊞n−1 ( n1 Q′ ) (since (n−j)!
n! bj = (n−1)! · n bj ). Because Si and
1 ′
1 ′
⊞
n Q both have n − 1 simple positive roots, TQ (Si ) = Si ⊞n−1 ( n Q ) has simple roots for every
n ≥ 2 (in particular (TQ⊞ (Si ))′ (wℓ ) ̸= 0; at n = 2, TQ⊞ (Si )(x) = x − z3−i − b has derivative 1). If
TQ⊞ (Si )(wℓ ) = 0, choosing λ∗ := zi + R′ (wℓ )/(TQ⊞ (Si ))′ (wℓ ) would give Rλ∗ = Pλ∗ ⊞n Q a double
root at wℓ , contradicting the fact that Rλ∗ has simple roots for every λ∗ ∈ R (both by the additive
multiplicity bound mPλ∗ ⊞n Q ≤ max(1, mPλ∗ + mQ − n) ≤ max(1, 3 − n) = 1 for all n ≥ 2 [3, 7]
and directly from Nn (Pλ∗ ⊞n Q) ≥ Nn (Q) > 0 [4]). Finally, note that for n ≥ 3, EnLag,⊞ (a, b) is
non-symmetric and its eigenvalues depend on n (e.g., at a = 6, b = 8, λ1 (E3Lag,⊞ ) ≈ 0.651133
whereas λ1 (E4Lag,⊞ ) ≈ 0.647606), in sharp contrast with the exact n-independence of its singular
values (1.12).

3.2

Multiplicative Laguerre–Jacobi (⊠n ) and Cross-Operation Commutation

P
For any monic Q(x) = nj=0 bj xn−j ∈ Pn+ , extend (1.2) to the linear operator TQ⊠ : R≤n [x] →
R≤n [x] acting diagonally on monomials by
bj
TQ⊠ (xn−j ) = (−1)j n xn−j

(j = 0, 1, . . . , n).

(3.4)

j

Q
If Pε (x) = ni=1 (x − zi eεui ) = P (x) + εδP (x) + O(ε2 ), then δP (zi ) = −zi P ′ (zi )ui , so the log-root
Jacobian KP acts via

TQ⊠ (δP ) (wℓ )
(ℓ = 1, . . . , n).
(3.5)
(KP u)ℓ = −
wℓ R′ (wℓ )
(b)

(a,b)

Proof of Theorem 1.2(ii). Set P = Ln , Q = Jn

(a)

, and R = P ⊠n Q = Ln , so TQ⊠ (xn−j ) =

(a)j n−j
(b−1)
(b−1)
. For k = 0, take δP0 (x) := Ln−1 (x). Since xP ′ (x) − nP (x) = nb Ln−1 (x), evaluating
(b)j x
(0)
(b−1)
(a−1)
1
at zi gives ui = − nb
(proportional to 1), and TQ⊠ (Ln−1 ) = ab Ln−1 , which sends 1 7→ 1 with

σ0 = 1.

P
(b−k)
r m
For k ∈ {1, . . . , n − 1} and m := n − 1 − k, take δPk (x) := x Lm (x) = m
r=0 (−1) r (b −
k)r xn−k−r . Applying (3.4) with j = k + r and using (a)k+r = (a)k (a − k)r , (b)k+r = (b)k (b − k)r ,
the factor (b − k)r cancels identically:

 (a)
k
T ⊠(a,b) x L(b−k)
(x)
=
x L(a−k)
(x).
(3.6)
m
m
Jn
(b)k
(k)

Substituting δPk into ui

k (zi )
= − zδP
, the factor zi cancels identically, leaving
′
i P (zi )

(b−k)
Ln−1−k (zi )
(k)
(k)
ui = − (b)
= vi (b)
′
(Ln ) (zi )

(k = 1, . . . , n − 1),

which coincides identically with the additive Laguerre singular vector v (k) (b) of Theorem 1.2(i).
k
(k) (a). Applying the exact norm (3.3),
By (3.5) and (3.6), KnLag,⊠ (b → a) v (k) (b) = (a)
(b)k v
s
s
(k) (a)∥

(a)
∥v
(a)
(b)
(a)k
2
k
k
k
σk KnLag,⊠ (b → a) =
· (k)
=
·
=
.
(b)k ∥v (b)∥2
(b)k
(a)k
(b)k
Since EnLag,⊞ (b, c) and KnLag,⊠ (b → a) are both strictly positive doubly stochastic (the latter proved
in full generality in Theorem 1.5(i), Section 6, independently of the present SVD) and share the
⊥
identical orthonormal right singular basis {v̂ (k) (b)}n−1
k=1 on 1 , their symmetric Gram matrices
Lag,⊞ ⊤ Lag,⊞
Lag,⊠ ⊤ Lag,⊠
(En
) En
and (Kn
) Kn
are simultaneously diagonalized and therefore commute
identically.
13


3.3

Multiplicative Jacobi–Jacobi Convolution (⊠n )

We establish the exact xu−1 -weighted squared norm of monic Jacobi polynomials on [0, 1] via
Rodrigues’ formula.
Lemma 3.2 (Shifted-Weight Jacobi Norm Identity). For u > 0, v > −1, and m ∈ N, let
(u,v)
(u+m, u+v+2m)
Qm (x) := Jm
(x) be the monic Jacobi polynomial orthogonal on (0, 1) with respect
to xu (1 − x)v dx. Then
Z 1
 (u,v) 2 u−1
m! Γ(m + u + 1) Γ(m + v + 1) Γ(m + u + v + 1)
I(m, u, v) :=
Qm (x) x (1 − x)v dx =
.
u Γ(2m + u + v + 1)2
0
(3.7)
(u,v)

(u,v)

Proof. Write Qm (x) = Qm (0) + xRm−1 (x) with deg Rm−1 ≤ m − 1. By orthogonality of
(u,v)
Qm to Rm−1 against xu (1 − x)v dx,
Z 1
(u,v)
u−1
I(m, u, v) = Qm (0)
Q(u,v)
(1 − x)v dx.
m (x) x
0
(u,v)

From (1.10), Qm
(u,v)

on [0, 1], Qm

(u+m)m
(0) = (−1)m (u+v+2m)
= (−1)m Γ(u+m+1)Γ(u+v+m+1)
Γ(u+1)Γ(u+v+2m+1) . By Rodrigues’ formula
m
m

m

(−1)
d
m+u (1 − x)m+v ]. Integrating by parts m times
(x) = (u+v+2m)
x−u (1 − x)−v dx
m [x
m
m

d
−1 ) = (−1)m m!x−m−1
(all boundary terms vanish at 0 and 1 since u > 0 and v > −1) using dx
m (x
gives
Z 1
Z 1
(−1)m m!
(u,v)
u−1
v
Qm (x) x (1 − x) dx =
xu−1 (1 − x)m+v dx
(u + v + 2m)m 0
0
(−1)m m! Γ(u) Γ(m + v + 1) Γ(u + v + m + 1)
=
.
Γ(u + v + 2m + 1) Γ(m + u + v + 1)

Multiplying the two factors and using Γ(u)/Γ(u + 1) = 1/u gives (3.7).
(a ,b )

(b ,b )

(a ,b )

Proof of Theorem 1.2(iii). Set P = Jn 1 1 , Q = Jn 1 2 , and R = P ⊠n Q = Jn 1 2 . For any
(a ,b)
(α,β)
b > a1 + n − 1, Pn = Jn 1 = Qn
is monic Jacobi on (0, 1) with α = a1 − n > −1 and
2
β = b − a1 − n > −1, squared L -norm hm (α, β) = m! Γ(m+α+1)Γ(m+β+1)Γ(m+α+β+1)
, and standard
Γ(2m+α+β+1)Γ(2m+α+β+2)
Jacobi structure relation on [0, 1] (rescaling Szegő [9], (4.5.7)):
n(n + α)(n + β)(n + α + β)
Pn−1 (x)
(2n + α + β)2 (2n + α + β − 1)
n a1 (b − a1 )(b − n)
=
Pn−1 (x) (mod Pn (x)).
b2 (b − 1)

x(1 − x)Pn′ (x) ≡

(α,β)
Substituting into the Christoffel–Darboux Gauss–Jacobi weight formula wi = P ′ h(zn−1
yields
i )Pn−1 (zi )
n

wi =

Cn (a1 , b)
,
zi (1 − zi )[Pn′ (zi )]2

Cn (a1 , b) :=

n! Γ(a1 + 1) Γ(b − a1 + 1) Γ(b − n + 1)
.
Γ(b + 1)2

(3.8)

For each k ∈ {0, . . . , n − 1} and mk := n − 1 − k, define
 
mk
X
k (a1 −1+k, b1 −1)
j mk (a1 − 1 + k)j n−1−j
x
,
δPk (x) := x Jmk
(x) =
(−1)
j
(b1 − 1)j
j=0

(a −1+k, b −1)

(b )

(b −1)

2
and δRk (x) := xk Jmk1
(x). Since TQ⊠ (xn−1−j ) = (b12 )j+1
xn−1−j = bb12 (b12 −1)jj xn−1−j , the
j+1
factor (b1 − 1)j cancels term-by-term:

TQ⊠ (δPk ) =

b1
δRk
b2

∀ k = 0, . . . , n − 1.
14

(3.9)


(k)

k (zi )
Let ui (b) := − zδP
(with b = b1 for P and b = b2 for R). Then (3.5) and (3.9) give
′
i P (zi )
n

KnJac,⊠ (a1 , b1 , b2 ) u(k) (b1 ) = bb12 u(k) (b2 ).
n−1
We verify orthogonality of {u(k) (b)}k=0
in Rn . Using (3.8),
n

u(k) (b), u(ℓ) (b) =

X
1
(a1 −1+k, b−1)
(a1 −1+ℓ, b−1)
wi zik+ℓ−1 (1 − zi ) Jm
(zi ) Jm
(zi ).
k
ℓ
Cn (a1 , b)
i=1

(a −1+k, b−1)

(u ,v)

Set uk := a1 − n + 2k and v := b − a1 − n + 1, so Jmk1
= Qmkk . Whenever k <
ℓ, the exponent k + ℓ − 1 ≥ 0 is nonnegative and the summand is a polynomial of degree
(k + ℓ − 1) + 1 + mk + mℓ = 2n − 2 < 2n, so Gauss–Jacobi quadrature is exact:
u(k) (b), u(ℓ) (b) =

1
Cn (a1 , b)

Z 1
0

 ℓ−k−1 (u ,v)  u
k ,v)
Qmℓℓ (x) x k (1 − x)v dx = 0,
Q(u
mk (x) x

(u ,v)

because deg(xℓ−k−1 Qmℓℓ ) = (ℓ − k − 1) + (n − 1 − ℓ) = mk − 1 < mk .
(a1 −1,b−1)
For the diagonal norms: at k = 0, the identity xPn′ (x) − nPn (x) = n ab1 Jn−1
(x) =
 2 2
2)
2
b
/(na
(0)
a1
b
b
b
n b δP0 (x) gives ui (b) = − na1 , whence ∥u(0) (b)∥22 = na2 and σ02 = b12 b22 /(na12 ) = 1. For every
1

1

1

(u ,v)
k ∈ {1, . . . , n − 1}, 2k − 1 ≥ 1 so the summand zi2k−1 (1 − zi )[Qmkk (zi )]2 is a polynomial of degree

2n − 2 < 2n, and Gauss–Jacobi quadrature combined with Lemma 3.2 (noting 2mk + uk + v + 1 = b,
mk + uk = a1 + k − 1, mk + v = b − a1 − k, mk + uk + v = b − n + k, and Γ(b + 1)2 /Γ(b)2 = b2 )
yields
∥u(k) (b)∥22 =

I(mk , uk , v)
(n − 1 − k)! Γ(a1 + k)
Γ(b − a1 − k + 1) Γ(b − n + k + 1)
=
· b2 ·
.
Cn (a1 , b)
(a1 − n + 2k) n! Γ(a1 + 1)
Γ(b − a1 + 1) Γ(b − n + 1)
 2

∥u(k) (b2 )∥22
, both b2 and the b-independent prefactor cancel identically, leav∥u(k) (b1 )∥22
Strict positive doubly stochasticity of KnJac,⊠ is established for all P, Q ∈ Pn+ in

Taking σk2 =

b1
b2

ing (1.15).
Section 6. Finally, for every 0 ≤ j ≤ n − 2, the identity

(b2 − a1 − j)(b1 − n + 1 + j) − (b1 − a1 − j)(b2 − n + 1 + j) = (b2 − b1 )(a1 − n + 1 + 2j) > 0
shows that each factor in (1.15) lies strictly in (0, 1), so σk2 is strictly decreasing in k.

4

Proof of Theorem 1.3: Calogero–Moser Identity, Stam–EPI
Stability, and CLT

Proof of Theorem 1.3. Part (i): Three-line
proof of ∇2 Φn (ζ) = 12L4 (ζ) = 2L(ζ)(L(ζ) + In ).
P
From (1.3), differentiating Φn (λ) = 2 i<j (λi − λj )−2 twice gives (∇2 Φn (λ))ij = −12(λi − λj )−4
P
(i ̸= j) and (∇2 Φn (λ))ii = 12 j̸=i (λi − λj )−4 , i.e., ∇2 Φn (λ) = 12L4 (λ) everywhere. On the other
∂u
hand, writing Φn (λ) = ∥u(λ)∥22 and using ∂λ
= −L(λ) (symmetric), the gradient is
X ui (λ) − uk (λ)

(∇Φn )i (λ) = −2 L(λ) u(λ) i = −2
.
(λi − λk )2
k̸=i

Differentiating with respect to λj (j ̸= i) and evaluating at the Hermite equilibrium λ = ζ, where
u(ζ) = 12 ζ (so ui (ζ) − uk (ζ) = 12 (ζi − ζk )), produces exactly two terms:


2 · 12 (ζi − ζj )
∂(∇Φn )i
2
= 2 L(ζ)2 ij − 2 ·
= 2 L(ζ)2 ij −
= 2 L(ζ)2 + L(ζ) ij .
3
2
∂λj
(ζi − ζj )
(ζi − ζj )
λ=ζ

15


Because both ∇2 Φn (ζ) and 2(L(ζ)2 + L(ζ)) have zero row sums (by translation invariance
Φn (λ + c1) = Φn (λ)), the diagonal entries agree identically as well, establishing (1.16). Since
L(ζ)v̂ (k) = k2 v̂ (k) , the eigenvalues of 12L4 (ζ) are 2· k2 ( k2 +1) = k(k+2)
, whose sum over k = 0, . . . , n−1
2
n(n−1)(2n+5)
is
.
12
(s)

Part (ii): Exact second-order Stam and EPI deficits. Let Pε = Hn [εδα], Qε =
√
√
(t)
Hn [εδβ], and Rε = Pε ⊞n Qε with root vectors α(ε) = s ζ + εδα, β(ε) = t ζ + εδβ, and
√
2
γ(ε) = s + t ζ + εδγ + ε2 δ 2 γ + O(ε3 ). We first reduce directly and unconditionally (without
invoking global inequalities) to the non-Gaussian subspace δα, δβ ∈ span{1, ζ}⊥ . Decompose
δα = a0 v̂ (0) + a1 v̂ (1) + δα⊥ and δβ = b0 v̂ (0) + b1 v̂ (1) + δβ⊥ with δα⊥ , δβ⊥ ∈ span{1, ζ}⊥ . Because
ζ, the root vectors satisfy the exact decompositions
v̂ (0) = √1n 1 and v̂ (1) = √ 1
n(n−1)

p
p
εa0
εb0
α(ε) = √ 1 + s′ (ε) ζ + ε δα⊥ ,
β(ε) = √ 1 + t′ (ε) ζ + ε δβ⊥ ,
n
n
p
p
√
√
> 0 and t′ (ε) := t + √ εb1
> 0 for small ε. By exact
where s′ (ε) := s + √ εa1
n(n−1)

n(n−1)

εb0
√ 0 1 and √
translation invariance of ⊞n , Φn , and Nn , the shifts εa
1 cancel identically to all
n
n
(s′ (ε))

(t′ (ε))

orders. Thus ∆Stam (Pε , Qε ) = ∆Stam (Hn
[εδα⊥ ], Hn
[εδβ⊥ ]) (and identically for ∆EPI ).
⊥
3
Once (1.17)–(1.18) are proved on span{1, ζ} (with O(ε ) remainder uniform for (s′ , t′ ) in a coms′ (ε)
′
pact neighborhood of (s, t)), substituting θ′ (ε) := s′ (ε)+t
′ (ε) = θ + O(ε) gives Qk (ak , bk ; θ (ε)) =
Qk (ak , bk ; θ) + O(ε), so all pure and cross terms involving (a0 , a1 , b0 , b1 ) drop out at O(ε2 ) unconditionally. We may therefore assume a0 = a1 = b0 = b1 = 0.
First, compute the exact variance shift! For any mean-zero polynomial P with root vector
P
α, ni=1 αi2 = e1 (P )2 − 2e2 (P ) = −2e2 (P ), which is strictly additive under ⊞n (e2 (P ⊞n Q) =
e2 (P ) + e2 (Q) when e1 (P ) = e1 (Q) = 0). Since ⟨ζ, δα⟩ = 0 and ⟨ζ, δβ⟩ = 0, we have
∥α(ε)∥22 = s∥ζ∥22 + ε2 ∥δα∥22 ,

∥β(ε)∥22 = t∥ζ∥22 + ε2 ∥δβ∥22 ,

and therefore ∥γ(ε)∥22 = (s+t)∥ζ∥22 +ε2 (∥δα∥22 +∥δβ∥22 ) identically. Comparing the O(ε2 ) coefficients
√
2
in ∥γ(ε)∥22 = ∥ s + t ζ + εδγ + ε2 δ 2 γ∥22 yields the exact second-order dilation projection
√

s + t ⟨ζ, δ 2 γ⟩ = ∥δα∥22 + ∥δβ∥22 − ∥δγ∥22 .
(4.1)
Pn−1
(k) with c := θ k/2 a + (1 − θ)k/2 b , so
By Theorem 1.1, δγ = En (s,
t)δα
+
E
(t,
s)δβ
=
n
k
k
k
k=2 ck v̂
P
∥δα∥22 + ∥δβ∥22 − ∥δγ∥22 = n−1
Q
(a
,
b
;
θ).
k
k
k
k=2
√
√
Now expand Φn (Pε )−1 and Φn (Rε )−1 . At any scaled Hermite root r ζ, ∇Φn ( r ζ) =
√
√
√
−2L( r ζ)u( r ζ) = −2r−1 L(ζ)( 12 r−1/2 ζ) = − 12 r−3/2 ζ (using L(ζ)ζ = 12 ζ), and ∇2 Φn ( r ζ) =
r−2 ∇2 Φn (ζ). Since ⟨ζ, δα⟩ = 0,
n−1

Φ0
ε2 X k(k + 2) 2
Φn (Pε ) =
+ 2
ak + O(ε3 ),
s
2s
2
k=2
n−1
2
ε X

1
s
=
−
Φn (Pε )
Φ0 4Φ20

k(k + 2)a2k + O(ε3 ),

k=2

√
2
and analogously for Qε . For Rε , the second-order root variation ε2 δ 2 γ enters via ∇Φn ( s + t ζ) =
− 12 (s + t)−3/2 ζ:
"n−1
#
X k(k + 2)
√
Φ0
ε2
1
Φn (Rε ) =
+
c2k −
s + t ⟨ζ, δ 2 γ⟩ + O(ε3 ).
s + t 2(s + t)2
2
2
k=2

16


Inverting and substituting (4.1) gives
n−1

n−1

k=2

k=2

ε2 X
s+t
ε2 X
1
2
−
=
k(k
+
2)c
+
Qk (ak , bk ; θ) + O(ε3 ).
k
Φn (Rε )
Φ0
4Φ20
4Φ20
2

2

Subtracting Φn (Pε )−1 +Φn (Qε )−1 and using k(k+2)+1 = (k+1)2 and 4Φ20 = n (n−1)
yields (1.17)!
4
√
√
√
1
The EPI expansion (1.18) is completely parallel. At r ζ, ∇χn ( r ζ) = u( r ζ) = 2√
ζ and
r
√
1
2
∇ χn ( r ζ) = − r L(ζ). Hence for δα ⊥ span{1, ζ},
χn (Pε ) = χn (Hn(s) ) −

n−1

n−1

k=2

k=2

ε2 X 2
Nn (Hen ) ε2 X 2
kak + O(ε3 ) =⇒ Nn (Pε ) = sNn (Hen ) −
kak + O(ε3 ),
4s
n(n − 1)

√
√
2
ε2 Pn−1
ε2
s + t ⟨ζ, δ 2 γ⟩ = 4(s+t)
while for Rε , ∇χn ( s + t ζ) · ε2 δ 2 γ = 4(s+t)
k=2 Qk (ak , bk ; θ), giving
n−1

Nn (Rε ) = (s + t)Nn (Hen ) +


Nn (Hen ) ε2 X
Qk (ak , bk ; θ) − kc2k + O(ε3 ).
n(n − 1)
k=2

Subtracting Nn (Pε ) + Nn (Qε ) combines k + 1 to yield (1.18)!
Finally, for every mode k ≥ 2, Lagrange’s identity gives

2
Qk (a, b; θ) = 1 − θk − (1 − θ)k (a2 + b2 ) + (1 − θ)k/2 a − θk/2 b ≥ µk (θ)(a2 + b2 ),

(4.2)

where µk (θ) := 1 − θk − (1 − θ)k . Because θ, 1 − θ ∈ (0, 1), µk (θ) ≥ µ2 (θ) = 2θ(1 − θ) strictly for
all k ≥ 3. Multiplying by (k + 1)2 ≥ 9 (for Stam) and (k + 1) ≥ 3 (for EPI) gives the sharp lower
bounds (1.19) and (1.20), with equality iff ak = bk = 0 for all k ≥ 3 and (1 − θ)a2 = θb2 .
(0)
(1)
Part (iii): Uniform-in-n CLT rates. For general δα
p = a0 v̂ + a1 v̂ + δα
p⊥ with
εa
⊥
0
′
δα⊥ ∈ span{1, ζ} , the exact decomposition ζ + εδα = √n 1 + s (ε) ζ + εδα⊥ (where s′ (ε) =
1+ √ εa1
= 1+O(ε)) together with exact translation and scale invariance of DFI and equivariance
n(n−1)
p

of ⊞n yields DFI (P ⊞m ) = DFI (Hen [ε̃ δα⊥ ])⊞m with ε̃ := ε/ s′ (ε) = ε + O(ε2 ), so (a0 , a1 ) enters
P
ε2
ε2 P
2
2
only at O(ε3 ). Setting a0 = a1 = 0, we have σ 2 (P ) = 1 + n(n−1)
k≥2 ak = 1 + 4Φ0
k≥2 ak and
P
2
3
2
Φn (P ) = Φ0 + ε4
k≥2 k(k + 2)ak + O(ε ). Multiplying gives
DFI (P ) = σ 2 (P )Φn (P ) − Φ0 =

n−1

n−1

k=2

k=2

ε2 X
ε2 X
(k(k + 2) + 1)a2k + O(ε3 ) =
(k + 1)2 a2k + O(ε3 ).
4
4

For the m-fold convolution P ⊞m , rescaling roots by m−1/2 linearizes around Hen via the matrix m−1/2 · m En (1, m − 1) = m1/2 m−L(ζ) , which scales the k-th mode coefficient by m(1−k)/2 .
Substituting ak 7→ m(1−k)/2 ak immediately yields (1.21) (illustrated in Figure 2).

5

Proof of Theorem 1.4: Sharp p-Stam Phase Transition

√
n(n−1) (1)
Proof of Theorem 1.4. Part (i): For P = Q = Hen , u(Hen ) = 12 ζ =
v̂ , and by
2
(1)
−1/2
(1)
−1/2
Theorem 1.1(ii), En v̂ = 2
v̂ . Hence En u(Hen ) = 2
u(Hen ), so for every n ≥ 2 and
every p > 0,
∥En u(Hen )∥p
ηp (En ) =
= 2−1/2 .
∥u(Hen )∥p
(2)

Evaluating Hashemi’s ℓp -Stam functional Φn,p (R)−1/(p−1) at R = Hen ⊞n Hen = Hn
(2)
Φn,p (Hn ) = ηp (En )p Φn,p (Hen ) = 2−p/2 Φn,p (Hen ), so
(2)

p
2−p
Φn,p (Hn )−1/(p−1)
−1
2(p−1)
2(p−1) ,
=
2
=
2
2 Φn,p (Hen )−1/(p−1)

17

gives


Figure 2: Exact Stam–EPI stability spectrum and uniform-in-n CLT decay (Theorem 1.3). (a)
Normalized stability eigenvalues (k + 1)2 µk (θ) (Stam) and (k + 1)µk (θ) (EPI) across non-Gaussian
modes k ≥ 2 for θ = 0.5 and θ = 0.25, highlighting the sharp k = 2 skewness floor. (b)
Standardized Fisher excess DFI (P ⊞m )/ε2 for n = 4, 6, 8 showing exact collapse onto the degreeindependent asymptotes 49 m−1 (k = 2) and 4m−2 (k = 3, symmetric).
which is < 1 for p > 2, = 1 for p = 2, and > 1 for 1 < p < 2 (equivalently comparing ηp = 2−1/2
with η ∗ (p) = 21/p−1 ).
−2
Part (ii): For the scale-invariant functional ∆n,p (P, Q) = ∥u(P ⊞n Q)∥−2
p − ∥u(P )∥p −
(2)

−1/2 u(He ) yields ∆
∥u(Q)∥−2
n
n,p (Hen , Hen ) = 0 for every p > 0. Consider
p , scaling u(Hn ) = 2
(2)

Pε = Hen [εδα] and Qε = Hen [εδβ] with Rε = Hn [εEn (δα + δβ) + O(ε2 )]. Note that the Hermite
roots ζi are all nonzero when n is even; when n ≥ 5 is odd, we restrict to odd root perturbations
δα, δβ (i.e., δαn+1−i = −δαi , so δα(n+1)/2 = 0 and the perturbed polynomials Pε , Qε , Rε remain
odd/even-symmetric with 0 as an exact root for all ε). Along any odd perturbation, the middle
coordinate satisfies u(n+1)/2 (Pε ) = u(n+1)/2 (Qε ) = u(n+1)/2 (Rε ) ≡ 0 identically, so the |u(n+1)/2 |p
term vanishes identically and drops out of ∥u∥pp before differentiating, while on all remaining
coordinates ζi ̸= 0 the function x 7→√ |x|p is C ∞ for every p > 0. Then δu(P ) = −L(ζ)δα,
δu(Q) = −L(ζ)δβ, and δu(R) = −L( 2 ζ)En (δα + δβ) = − 12 L(ζ)En (δα + δβ). Differentiating
P
−p−2
∥u∥−2
= ( i:ζi ̸=0 |ui |p )−2/p at u0 = 12 ζ (using ∇(∥u∥−2
gp (u) with gp (u)i =
p
p ) = −2∥u∥p
p−1
|ui | sgn(ui ) for ui ̸= 0 and gp (0) := 0) and using L(ζ)En = En L(ζ) gives
√
d
∆n,p (Pε , Qε )
= 2 ∥u0 ∥−p−2
g
(u
),
(
2 En − In ) L(ζ)(δα + δβ) .
p
0
p
dε
ε=0
√
(2)
(2)
(Here ∥u(Hn )∥−p−2
gp (u(Hn )) · 12 = 2(p+2)/2 2−(p−1)/2 · 12 ∥u0 ∥−p−2
gp (u0 ) = 2 ∥u0 ∥−p−2
gp (u0 ).)
p
p
p
√
(1−k)/2
By Theorem 1.1(ii), the symmetric operator ( 2 En − In )L(ζ) has eigenvalues (2
− 1) k2 on
√

(k)
v̂ , which vanish if and only if k ∈ {0, 1}, i.e., ker ( 2En − In )L(ζ) = span{1, ζ}.
Now let n ≥ 4. Because Hen is even/odd with n distinct real roots symmetric around 0, it has
⌊n/2⌋ ≥ 2 distinct positive roots 0 < ζa < ζb . On these two coordinates, for any p ̸= 2,
gp (ζ)b
gp (ζ)a
= ζbp−2 ̸= ζap−2 =
,
ζb
ζa
√
while gp (ζ) is odd (so orthogonal to 1). Hence gp (ζ) ∈
/ span{1, ζ}, so w := ( 2En − In )L(ζ)gp (ζ)
is a nonzero odd vector. Choosing δα = δβ = −w (note w(n+1)/2 = 0 whenever n is odd, so the
d
zero root stays fixed to all orders along odd perturbations) yields dε
∆n,p (Pε , Qε )|ε=0 < 0, proving
that ∆n,p (Pε , Qε ) < 0 for all sufficiently small ε > 0.

18


Figure 3: The p-Stam phase transition and multiplicative finite free Stam superadditivity (Theorems 1.4 and 1.5). (a) Exact crossing of Hashemi’s threshold η ∗ (p) = 21/p−1 with the constant
Hermite contraction ratio ηp (En ) ≡ 2−1/2 at p∗ = 2, overlaid with the scale-invariant first-variation
norm |∂v̂(3) ∆n,p | (n = 4, 6), which vanishes uniquely at p = 2. (b) Renormalized multiplicative
e ⊠ (P ⊠n Q)(Φ
e ⊠ (P )−1 + Φ
e ⊠ (Q)−1 ) ≤ 1 across random log-normal P + root ensembles
Stam ratio Φ
n
n
n
n
with log-root standard deviation σlog = std(log z) (n = 2, 3, 4, 5) and the exact Laguerre–Jacobi
(b)
(5,b)
(5)
curve L4 ⊠4 J4
= L4 .

6

Proof of Theorem 1.5: Multiplicative Finite Free Information
Theory

Proof of Theorem 1.5. Part (i): Four-line Euler-operator proof of score transport and
d
doubly stochasticity. Let Θ := x dx
be the Euler operator on R≤n [x]. Because Θ(xn−j ) =
n−j
⊠
(n − j)x
and TQ acts diagonally in the monomial basis (3.4), TQ⊠ commutes identically with Θ:
TQ⊠ ◦ Θ = Θ ◦ TQ⊠

on R≤n [x].

(6.1)

Consider the degree-dropping operator Ln := Θ2 − nΘ. Since Ln (xn ) = (n2 − n2 )xn = 0, the
polynomial FP := Ln (P ) has degree at most n − 1. At each root zi of P , using Θ2 P (x) =
xP ′ (x) + x2 P ′′ (x) and P ′′ (zi ) = 2ui (P )P ′ (zi ),

FP (zi ) = zi P ′ (zi ) + zi2 P ′′ (zi ) − nzi P ′ (zi ) = zi P ′ (zi ) 2zi ui (P ) − (n − 1) = 2 zi P ′ (zi ) vi (P ).
By Lagrange interpolation on the distinct roots z1 , . . . , zn of P ,
FP (x) =

n
X
i=1

n

X
P (x)
P (x)
FP (zi )
.
=
2
vi (P ) zi
(x − zi )P ′ (zi )
x − zi
i=1

Applying TQ⊠ to both sides, using (6.1) to write TQ⊠ (FP ) = Ln (TQ⊠ P ) = Ln (R) = FR , and evaluating
at each simple root wℓ of R = P ⊠n Q gives
′

2 wℓ R (wℓ ) vℓ (R) = 2

n
X

vi (P ) zi TQ⊠

i=1


n
X
P (x)
′
(wℓ ) = 2 wℓ R (wℓ )
(KP )ℓi vi (P ),
x − zi
i=1

T ⊠ (P/(x−zi ))(wℓ )

P (x)
where (KP )ℓi = wziℓ Q R′ (wℓ )
by (3.5) with δP (x) = −zi x−z
. Dividing by 2wℓ R′ (wℓ ) ̸= 0
i
establishes v(R) = KP v(P ) (and v(R) = KQ v(Q) by symmetry of ⊠n ).
To prove KP is strictly positive doubly stochastic:

19


 Simplicity of R = P ⊠n Q: By the de Bruijn–Springer / Malo–Schur–Szegő multiplicity
bound for multiplicative composition (see [3] and Rahman–Schmeisser [8], Theorem 5.5.4), if a
degree-n polynomial F has all real roots of maximum multiplicity mF and G has all positive
roots of maximum multiplicity mG , then every nonzero root of F ⊠n G has multiplicity at
most max(1, mF + mG − n). Since P, Q ∈ Pn+ have simple positive roots (mP = mQ = 1 and
1 + 1 = 2 ≤ n + 1), R = P ⊠n Q ∈ Pn+ has n simple positive roots 0 < w1 < · · · < wn .
P
P (x)
 Row sums = 1: Apply TQ⊠ to (Θ − n)P (x) = xP ′ (x) − nPP
(x) = ni=1 zi x−z
Pi (which has degree
n
′
′
≤ n − 1). Evaluating at wℓ yields wℓ R (wℓ ) = wℓ R (wℓ ) i=1 (KP )ℓi , so i (KP )ℓi = 1.
Q
Q
 Column P
sums = 1: From
(1.2), wePhave R(0) = (−1)n P (0)Q(0) = (−1)n ( i zi )( j yj ),
P
n
n
n
whence
ℓ=1 log wℓ =
i=1 log zi +
j=1 log yj . Differentiating with respect to log zi gives
Pn
(K
)
=
1.
P
ℓi
ℓ=1
P (x)
+
∈ Pn−1
 Strict positivity (KP )ℓi > 0: Fix i and set Si (x) := x−z
(simple positive roots).
i
For every λ ∈ R, the polynomial Pλ (x) := (x − λ)Si (x) has all real roots, and P = Pzi .
x ′
P
Q(x)− n
Q (x)
+
Let q̃1 := n1 nj=1 yj = − bn1 > 0, Qder (x) := n1 Q′ (x) ∈ Pn−1
, and Qpol (x) :=
=
−q̃1
Pn−1 (r+1)br+1 n−1−r
x
. Expanding (1.2) directly on xSi (x) and Si (x) gives
r=0
b1

Rλ (x) := (Pλ ⊠n Q)(x) = x A(x) − λ q̃1 B(x) = R(x) + (zi − λ) q̃1 B(x),
+
+
where A(x) := (Si ⊠n−1 Qder )(x) ∈ Pn−1
and B(x) := q̃1−1 TQ⊠ (Si )(x) = (Si ⊠n−1 Qpol )(x) ∈ Pn−1
are monic degree-(n − 1) polynomials (note Qder and Qpol both have simple positive roots, since
Q(x) − nx Q′ (x) is the polar derivative of Q at 0, whose n − 1 roots strictly interlace the roots
of Q by Laguerre’s theorem). By Szegő’s composition theorem (see [8], Theorem 5.5.4; [7]),
Rλ = Pλ ⊠n Q has all real roots for every λ ∈ R. Applying the Hermite–Kakeya–Obreschkoff
theorem to the real-rooted pencil {R + tq̃1 B : t ∈ R} implies that the roots of B weakly
interlace those of R. Since both R and q̃1 B have positive leading coefficients (1 and q̃1 > 0)

and zi , wℓ > 0, weak interlacing yields (KP )ℓi = wziℓ
ℓ = 1, . . . , n.

⊠ (S )(w )
TQ
i
ℓ
R′ (wℓ )

ℓ)
= wziℓ q̃R1 B(w
≥ 0 for every
′ (w )
ℓ

To prove strict positivity, suppose for contradiction that (KP )ℓi = 0 for some ℓ. Then
B(wℓ ) = 0, and since 0 = R(wℓ ) = wℓ A(wℓ ) − zi q̃1 B(wℓ ) with wℓ > 0, we also have A(wℓ ) = 0.
2y1 y2
2
For n = 2, Si (x) = x − z3−i , A(x) = x − y1 +y
2 z3−i , and B(x) = x − y1 +y2 z3−i ; these cannot
+
1 y2
2
share a root because 0 < y1 < y2 =⇒ y2y1 +y
< y1 +y
2 . For n ≥ 3, A, B ∈ Pn−1 have simple
2
roots by the multiplicity bound (mSi + mQder = 2 ≤ n and mSi + mQpol = 2 ≤ n), so A′ (wℓ ) ̸= 0
′

(wℓ )
and B ′ (wℓ ) ̸= 0. Setting λ∗ := wq̃1ℓBA′ (w
∈ R gives both Rλ∗ (wℓ ) = wℓ A(wℓ ) − λ∗ q̃1 B(wℓ ) = 0
ℓ)
′
′
and Rλ∗ (wℓ ) = A(wℓ ) + wℓ A (wℓ ) − λ∗ q̃1 B ′ (wℓ ) = 0, so Rλ∗ = Pλ∗ ⊠n Q has a double root
at wℓ > 0. Yet Pλ∗ (x) = (x − λ∗ )Si (x) has all real roots of maximum multiplicity mPλ∗ ≤ 2,
while mQ = 1, so mPλ∗ + mQ ≤ 3 ≤ n + 1 for all n ≥ 3, contradicting the de Bruijn–Springer
multiplicity bound! Therefore (KP )ℓi > 0 for all ℓ, i.

Part (ii): Universal ℓp -monotonicity. Since KP is doubly stochastic, by Birkhoff’s theorem
KP is a convex combination of permutation matrices, so v(P ⊠n Q) = KP v(P ) is majorized by
v(P ) (and byP
v(Q)). By Karamata’s
inequality P
(or directly Jensen’s inequality row-by-row summed
P
over ℓ using ℓ (KP )ℓi = 1), nℓ=1 ψ(vℓ (R)) ≤ ni=1 ψ(vi (P )) for every convex ψ : R → R. Taking
ψ(t) = |t|p (1 ≤ p < ∞) and letting p → ∞ gives (1.25).
Part (iii): Calogero–Sutherland floor and exact Pearson energies. Write vi =
zi +zj
1P
2
j̸=i zi −zj and expand ∥v∥2 :
2
1
∥v∥22 =
4

X  zi + zj 2
i̸=j

zi − zj

n

+

1 X X zi + zj zi + zk
.
4
zi − zj zi − zk
i=1 j,k̸=i
j̸=k

20


P
4zi zj
zi zj
z +z 2
n(n−1)
In the first sum, zii −zjj = 1 + (zi −z
+ 2 i<j (zi −z
2 , contributing
2 . In the second sum,
4
j)
j)
group unordered triples {i, j, k}: each triple appears 6 times (3 choices of vertex × 2 orderings of
the remaining two) and satisfies the exact Calogero–Sutherland cyclic identity
x+yx+z y+zy+x z+xz+y
+
+
=1
x−yx−z y−zy−x z−xz−y
(cleared denominator: (x + y)(x + z)(y − z) + cyc = −(x − y)(y − z)(z − x)). Thus each of the
unordered triples contributes 14 · 2 · 1 = 21 , yielding the constant floor

n
3


 
n(n − 1)(3 + n − 2)
n(n − 1) 1 n
n(n2 − 1)
=
+
=
,
4
2 3
12
12
e ⊠ is immediate from (1.25) at p = 2.
which proves (1.26). Monotonicity of Φ
n
For the exact Pearson energies (1.27):
′′

(a)

n−1
i P (zi )
= 12 (zi −a).
 Laguerre Ln : The ODE zi P ′′ (zi )+(a−n+1−zi )P ′ (zi ) = 0 yields vi = z2P
′ (z ) − 2
i

Pn
n
From (1.10), e1 = na and e2 = 2 a(a − 1), so i=1 (zi − a)2 = e21 − 2e2 − na2 = n(n − 1)a,
(a)

giving ∥v(Ln )∥22 = n(n−1)
a.
4
(a,b)

 Jacobi Jn

: The ODE zi (1 − zi )P ′′ (zi ) + ((a − n + 1) − (b − 2n + 2)zi )P ′ (zi ) = 0 yields
vi =

(b − n + 1)zi − a
(b − 2n + 2)zi − (a − n + 1) n − 1
−
=
.
2(1 − zi )
2
2(1 − zi )


1
n (a,b)
−1
Write yi := 1−z
; then vi = 12 (b−a−n+1)yi −(b−n+1) . Setting Q(t)
i
P := t Jn (1−t
P ), the
roots of Q are y1 , . . . , yn with elementary symmetric sums s1 (y) =
yi and s2 (y) = i<j yi yj
(a,b)

determined directly by the symmetry Jn
Jn(a,b) (1 − u) = (−1)n

(b−a, b)

(1 − x) = (−1)n Jn

(x):

 
n
n
X
X
b−n+1
k n (b − a)k n−k
(−1)
u
=⇒
,
yi = n
k
(b)k
b−a−n+1
i=1

k=0

 (b−n+1)(b−n+2)
Pn
n
1
2
2
2
i<j yi yj = 2 (b−a−n+1)(b−a−n+2) . Evaluating
i=1 vi = 4 (b − a − n + 1) s1 (y) −
 1
a(b−n+1)
2s2 (y) − 4 n(b − n + 1)2 simplifies directly to n(n−1)
4
b−a−n+2 .
and

P

Part (iv): Exact n = 2 multiplicative Stam identity and all-n Pearson superadditivity. For n = 2, let P (x) = (x − r1 )(x − r2 ) and Q(x) = (x − s1 )(x − s2 ) (r1 , r2 , s1 , s2 > 0, r1 =
̸ r2 ,
(r1 +r2 )(s1 +s2 )
2
2
s1 ̸= s2 ). Then (P ⊠2 Q)(x) = x −
x + r1 r2 s1 s2 , and for any quadratic x − Sx + Π
2
2w1 w2
2Π
⊠
e
with roots w1 , w2 > 0, Φ2 = (w1 −w2 )2 = S 2 −4Π . Thus
1
e ⊠ (P ⊠2 Q)
Φ
2

=

(r1 + r2 )2 (s1 + s2 )2 − 16 r1 r2 s1 s2
.
8 r1 r2 s1 s2

Applying the elementary identity (r1 + r2 )2 (s1 + s2 )2 − 16r1 r2 s1 s2 = 4r1 r2 (s1 − s2 )2 + 4s1 s2 (r1 −
r2 )2 + (r1 − r2 )2 (s1 − s2 )2 and dividing by 8r1 r2 s1 s2 yields (1.28).
(b)
(a,b)
(a)
For general n ≥ 2 on the Laguerre–Jacobi family Ln ⊠n Jn
= Ln , reparametrize the open
domain a > n − 1, b > a + n − 1 by m := n − 2 ≥ 0, x := a − (n − 1) > 0, y := b − a − (n − 1) > 0.
Substituting (1.27) into (1.26) and simplifying the exact rational difference gives
1
1
1
NLJ (m, x, y)
−
−
=
, (6.2)
(a)
(b)
(a,b)
⊠
⊠
⊠
n(n
−
1)(2m
+
3x)(5m
+ 3x + 3y + 3) DLJ (m, x, y)
e
e
e
Φn (Ln ) Φn (Ln ) Φn (Jn )

21


where every monomial in both the numerator and denominator has a strictly positive integer
coefficient:
NLJ (m, x, y) = 108m3 + 216m2 x + 60m2 y + 168m2 + 108mx2 + 72mxy
+ 180mx + 108my + 108m + 108xy + 108x > 0,
DLJ (m, x, y) = 3m2 + 6mx + 2my + 5m + 3x2 + 3xy + 6x > 0.
(a ,b )

(b ,b )

(a ,b )

Similarly, on the Jacobi–Jacobi family Jn 1 1 ⊠n Jn 1 2 = Jn 1 2 , reparametrizing by m =
n − 2 ≥ 0, x = a1 − (n − 1) > 0, y = b1 − a1 − (n − 1) > 0, and z = b2 − b1 − (n − 1) > 0
expresses the P
exact rational Stam excess as a quotient of an explicit 71-monomial polynomial
numerator 12 5d=0 cd (x, y, z)md over five positive factors n(n − 1)d1 d2 d3 , where every coefficient
is a strictly positive integer; the complete self-contained algebraic certificate is recorded verbatim
in Appendix A.1.
(t)
Part (v): Exact multiplicative de Bruijn identity. We first verify that Mn ∈ Pn+
(s)
(t)
(s+t)
for every t P
> 0. By (1.2),
Mn ⊠P
holds identically for all s, t > 0. Write
n Mn = Mn

m (α = 1, |α | ≤ 2n nm /m!). Using the Gaussian
(eu −1)n = nk=0 (−1)k nk e(n−k)u = ∞
α
u
n
m
m
m=n √
R
t
2
characteristic identity √12π R e(n−k)(u+nt/2+i tξ) e−ξ /2 dξ = e 2 k(n−k) e(n−k)u term-by-term gives
1
Mn(t) (eu ) = √
2π

Z

√
n 2
nt
eu+ 2 +i tξ − 1 e−ξ /2 dξ.

R

√ m
P
nt
nt
Expanding (eu+ 2 +i tξ − 1)n = ∞
m=n αm (u + 2 + i tξ) and interchanging sum and integral
R
by Fubini’s theorem (justified by the absolute convergence bound below, using √12π R (w +
√
2
iξ)m e−ξ /2 dξ = Hem (w)), setting u = t y yields
√

−n/2

t

∞
X


√
n√ 
Mn(t) (e t y ) = Hen y +
t +

Using |Hem (w)| ≤ √12π

2

m=n+1


n√ 
αm t(m−n)/2 Hem y +
t .
2

m −ξ 2 /2 dξ ≤ 2m (|w|m +
R (|w| + |ξ|) e

√

m!) and |αm | ≤ 2n nm /m!, the
√
tail converges absolutely and is O( t) uniformly
on compact subsets of C as t → 0+ . Because
√
(t)
ty
Hen has n simple real roots and Mn (e ) is real on R (so
non-real zeros come in conjugate
√
(t)
t
y
pairs), Hurwitz’s theorem yields t0 (n) > 0 such that Mn (e
) has n distinct real zeros—hence
(t)
+
Mn ∈ Pn —for all t ∈ (0, t0 (n)]. For arbitrary t > 0, choosing an integer N ≥ t/t0 (n) gives
(t)
(t/N ) ⊠n N
Mn = (Mn
)
∈ Pn+ by closure of Pn+ under ⊠n (Part (i)).
P
t
(t)
Now set Pt (x) := (P ⊠n Mn )(x) = nk=0 ak e 2 k(n−k) xn−k ∈ Pn+ for t ≥ 0. Differentiating termby-term gives the exact multiplicative heat PDE ∂t Pt = − 12 (Θ2 − nΘ)Pt = − 12 FPt . Differentiating
Pt (zi (t)) = 0 with θi (t) = log zi (t) (żi = zi θ̇i ) and substituting FPt (zi ) = 2zi Pt′ (zi )vi (Pt ) from
Part (i) yields

0 = (∂t Pt )(zi ) + zi Pt′ (zi )θ̇i = zi Pt′ (zi ) θ̇i − vi (Pt ) =⇒ θ̇i (t) = vi (Pt ).
R

⊠

n
Since ∂χ
∂θi = vi (Pt ), the chain rule immediately delivers (1.31):

n

n

i=1

i=1

2
X ∂χ⊠
X
d ⊠
n
e ⊠ (Pt ) + n(n − 1) .
χn (Pt ) =
θ̇i (t) =
vi (Pt )2 = ∥v(Pt )∥22 = Φ
n
dt
∂θi
12

Part (vi): Quantitative multiplicative entropy
gain and discriminant supermulP
tiplicativity. Fix P, Q ∈ Pn+ and write P (x) = nk=0 (−1)k ek (P )xn−k (e0 (P ) = 1, ek (P ) > 0).
P
t
(t)
Consider the large-t root asymptotics of Pt = P ⊠n Mn = nj=0 (−1)j ej (P )e 2 j(n−j) xn−j . For

22


ek (P )
n+1−2k
each k ∈ {1, . . . , n}, set ck := ek−1
. Substituting x = ck eγk t (1 + w) and
2
(P ) > 0 and γk :=
noting the exact exponent identity

 

(n − k)(n + 1 − k) − j(n − j) + (n + 1 − 2k)(n − j) = (j − k)(j − k + 1),

which vanishes for j ∈ {k − 1, k} and is at least 2 for every j ∈
/ {k − 1, k}, normalizing by
n−k+1 2t (n−k)(n+1−k)
k−1
yields
(−1) ek−1 (P )ck
e
Pet,k (w) = (1 + w)n−k+1 − (1 + w)n−k + O(e−t ) = w(1 + w)n−k + O(e−t )
uniformly on |w| ≤ 21 , where the O(e−t ) remainder is bounded by Mk e−t for a constant Mk
independent of t. Applying Rouché’s theorem on the shrinking circle |w| = Ck e−t with Ck :=
2n−k+1 Mk + 1 (where |w(1 + w)n−k | ≥ 2−(n−k) Ck e−t > Mk e−t for all sufficiently large t) shows
that Pt has a unique simple root zn+1−k (t) = ck eγk t (1 + O(e−t )) for each k = 1, . . . , n, so the
ordered positive roots 0 < z1 (t) < · · · < zn (t) satisfy
θn+1−k (t) := log zn+1−k (t) = log ek (P ) − log ek−1 (P ) +

n + 1 − 2k
t + O(e−t )
2

(k = 1, . . . , n).

θ −θ

θ −θ


Hence every gap θj (t) − θi (t) ≥Pt − O(1) → ∞ (j >
so log(2 sinh j 2 i ) = j 2 i + O(e−t ).
Pi),
n
Summing over 1 ≤ i < j ≤ n via 1≤i<j≤n (θj − θi ) = k=1 (n + 1 − 2k)θn+1−k and applying exact
P
P
summation by parts nk=1 (n + 1 − 2k)(Lk − Lk−1 ) = 2 n−1
k=1 Lk − (n − 1)Ln (with Lk := log ek (P ),
L0 = 0) gives
n(n
χ⊠
n (Pt ) =

2 − 1)

12

−t

t + C∞ (P ) + O(e ),
(t)

n−1
X

ek (P )
log
C∞ (P ) :=
en (P )k/n
k=1

.

(6.3)

(t)

⊠
′
Now define g(t) := χ⊠
n (P ⊠n Q ⊠n Mn ) − χn (P ⊠n Mn ) for t ≥ 0. By Part (v), g (t) =
∥v(Pt ⊠n Q)∥22 − ∥v(Pt )∥22 . Since v(Pt ⊠n Q) = KPt v(Pt ) with KPt strictly positive doubly
2
P
stochastic (Part (i)) and v(Pt ) non-constant ( i vi (Pt ) = 0 while ∥v(Pt )∥22 > n(n12−1) > 0), strict
convexity of s 7→ s2 in Jensen’s inequality gives g ′ (t)
 < 0 strictly for all t ≥ 0. Integrating from
t = 0 to ∞ and using ek (P ⊠n Q) = ek (P )ek (Q)/ nk , en (P ⊠n Q) = en (P )en (Q) yields

⊠
χ⊠
n (P ⊠n Q) − χn (P ) = g(0) > lim g(t) = C∞ (P ⊠n Q) − C∞ (P ) =
t→∞

n−1
X
k=1

log

e (Q)
 k
n
k/n
k |Q(0)|

!
.

Strict
positivity of each summand follows from the strict AM–GM inequality applied to the

n
products
of k distinct roots of Q ∈ Pn+ (which are not all equal since Q has simple roots),
k

Disc(P )
⊠
2χ⊠
n (P ) =
giving (1.32). Exponentiating 2 χ⊠
yields (1.33).
n (P ⊠n Q) − χn (P ) and noting e
|P (0)|n−1

7

Discussion and Open Problems

Our results unify the linearized geometry of finite free additive and multiplicative convolutions
around a single Gauss–Pearson quadrature principle, simultaneously resolving Hashemi’s spectral
conjecture [5], furnishing exact second-order stability constants for both the finite free Stam
and EPI inequalities, and establishing the foundational score-transport and monotonicity laws of
multiplicative finite free information theory. Three natural open problems arise immediately:
OP1. All-n Proof of Conjecture 1.6: Prove the renormalized multiplicative finite free Stam
−1 > Φ
−1 + Φ
−1 for all n ≥ 3 and all P, Q ∈ P + . Unlike the
e⊠
e⊠
e⊠
inequality Φ
n (P ⊠n Q)
n (P )
n (Q)
n
⊤
⊤
additive setting where JP JP + JQ JQ ⪯ In on 1⊥ yields Stam directly via Cauchy–Schwarz,
23


⊤ can exceed I on 1⊥ , reflecting the nontrivial
the log-root matrix sum KP KP⊤ + KQ KQ
n
2

hyperbolic floor n(n12−1) . Combining the multiplicative de Bruijn / Calogero–Sutherland
flow of Theorem 1.5(v) with a multiplicative analogue of the convexity argument in [4] offers
a promising route.
OP2. Unitary Finite Free Information Theory on T: On the unit circle T (roots eiθj
under unitary finite free convolution ⊠n ), the hyperbolic identity coth2 u − 1 = csch2 u
becomes the trigonometric identity cot2 u + 1 = csc2 u, reversing the sign of the floor to
e T (P ) = ∥v T (P )∥2 + n(n2 −1) = 1 P csc2 θi −θj . Determining the sharp unitary Stam/EPI
Φ
n
2
i<j
12
2
2
inequalities and circular Jacobi coupling spectra remains open.
OP3. Global Quantitative Stability of Additive Finite Free Stam and EPI: Theorem 1.3
6θ(1−θ)Nn (Hen )
establishes the sharp local coercivity constants n72θ(1−θ)
(EPI).
2 (n−1)2 (Stam) and
n(n−1)
Extending these local bounds to global dimension-free Wasserstein-W2 stability bounds for
arbitrary P, Q ∈ Pn is an open problem of central interest for quantitative finite free CLTs.

A

Jacobi–Jacobi Positivity Certificate and Verification Summary

A.1

Self-Contained 71-Monomial Certificate for Theorem 1.5(iv)
(a ,b )

(b ,b )

(a ,b )

On the Jacobi–Jacobi semigroup Jn 1 1 ⊠n Jn 1 2 = Jn 1 2 (n ≥ 2, a1 > n − 1, b1 > a1 + n − 1,
b2 > b1 + n − 1), set m := n − 2 ≥ 0, x := a1 − (n − 1) > 0, y := b1 − a1 − (n − 1) > 0, and
n(n2 −1)
2
e⊠
z := b2 − b1 − (n − 1) > 0. Substituting (1.27) into Φ
yields the exact rational
n = ∥v∥2 −
12
identity
P
12 5d=0 cd (x, y, z) md
1
1
1
,
−
−
=
(a1 ,b2 )
(a1 ,b1 )
(b1 ,b2 )
n(n − 1) d1 (m, x, y) d2 (m, x, y, z) d3 (m, x, y, z)
e⊠
e⊠
e⊠
Φ
) Φ
) Φ
)
n (Jn
n (Jn
n (Jn
(A.1)
where the three quadratic denominator factors are strictly positive on R≥0 × R3>0 ,
d1 = 3m2 + 6mx + 2my + 5m + 3x2 + 3xy + 6x,
d2 = 5m2 + 9mx + 2my + 2mz + 7m + 3x2 + 3xy + 3xz + 9x,
d3 = 12m2 + 12mx + 12my + 5mz + 23m + 3x2 + 6xy + 3xz + 12x + 3y 2 + 3yz + 12y + 3z + 9,
and the six m-grouped numerator blocks (totalling 1 + 4 + 10 + 18 + 26 + 12 = 71 monomials,
every coefficient strictly positive) are given explicitly by
c5 = 36,
c4 = 108x + 36y + 36z + 126,
c3 = 117x2 + 90xy + 90xz + 297x + 9y 2 + 29yz + 92y + 9z 2 + 92z + 155,
c2 = 54x3 + 72x2 y + 72x2 z + 225x2 + 18xy 2 + 54xyz + 162xy + 18xz 2 + 162xz
+ 261x + 5y 2 z + 14y 2 + 5yz 2 + 62yz + 84y + 14z 2 + 84z + 88,
c1 = 9x4 + 18x3 y + 18x3 z + 54x3 + 9x2 y 2 + 24x2 yz + 69x2 y + 9x2 z 2 + 69x2 z
+ 105x2 + 6xy 2 z + 15xy 2 + 6xyz 2 + 75xyz + 96xy + 15xz 2 + 96xz + 99x
+ 9y 2 z + 9y 2 + 9yz 2 + 45yz + 36y + 9z 2 + 36z + 27,
c0 = 9x2 yz + 9x2 y + 9x2 z + 9x2 + 9xy 2 z + 9xy 2 + 9xyz 2 + 45xyz + 36xy
+ 9xz 2 + 36xz + 27x.
Since m ≥ 0 and x, y, z > 0, both c0 > 0 and every cd ≥ 0, d1 , d2 , d3 > 0, establishing strict
positivity of (A.1) unconditionally for all n ≥ 2.
24


A.2

Independent Verification and Reproducibility Summary

All analytical identities and bounds in this paper are independently verified across three complementary computational and formal layers in the MIT-licensed repository gauss-pearsonfinite-free-svd (see Table 2).
Table 2: Summary of the 14 AST-pure exact-Q certificates (scripts/verify zero float.py,
SHA-256 prefix fb1dd779, 0 floats, 0 float divisions, 0 power operators, 464 total exact rational
cases).
ID
C01
C02
C03
C04
C05
C06
C07
C08
C09
C10
C11
C12
C13
C14

Verified Identity / Theorem

Cases Method (Exact Q, zero root-finding)

(s)
(s+t)
⊞
Hermite intertwining TH
(Hm ) = Hm
P Hem Hetm′
m!
= n! δm,m′
Gauss–Hermite
(He′n )2
2
Laguerre ⊞n SVD σk = (a)k /(a + b)k
Laguerre ⊠n Jacobi σk2 = (a)k /(b)k

Jacobi ⊠n Jacobi SVD formula (1.15)
⊞
⊠
Intertwining [∂x , TQ
] = 0, [Θ, TQ
]=0
Closed-form Fisher energies (Her, Lag, Jac)
Exact trace Tr(12L4 (ζ)) = n(n−1)(2n+5)
12
Stam/EPI coercivity floors ∀k ∈ [2, 14]
Calogero–Sutherland floor identity (1.26)
n = 2 mult. Stam & Lag–Jac (6.2)
Scale-inv. p-Stam obstruction (p = 4, 6, 8)
Jacobi–Jacobi 71-monomial identity (A.1)
Mult. de Bruijn telescoping & n = 2 disc. gain

105
139
18
18
21
6
30
9
117
5
39
15
32
10

Exact Q[x] convolution (n = 2 . . . 8)
Companion trace Tr(f (CP )[P ′ (CP )]−2 )
Exact Q[x] + companion trace (n = 3 . . . 6)
Exact Q[x] + CP−2 trace (n = 3 . . . 6)
Exact Q[x] + CP−2 trace (n = 3 . . . 5)
Exact Q[x] generic (n = 2 . . . 7)
Companion-matrix trace (n = 2 . . . 7)
Newton power sums in CHen (n = 2 . . . 10)
1
9
Exact Q inequalities (θ = 10
. . . 10
)
Exact Q rational root sets (n = 2 . . . 6)
Exact Q identity & positivity (n = 2 . . . 7)
Trace ⟨ζ 2r−1 , u(3) ⟩ > 0 (n = 4 . . . 8)
Exact Q identity & positivity (n = 2 . . . 5)
Exact Q summation (n = 2 . . . 9)

1. Layer 1 (AST-Pure Exact-Q Verification): The script scripts/verify zero float.py
enforces AST purity (zero floating-point literals, zero / or ** operators, zero numerical libraries)
and certifies all 14 identities in Table 2 without computing a single irrational root, evaluating
all quadrature innerproducts and Fisher traces via exact rational companion-matrix traces
Tr g(CP )[P ′ (CP )]−2 ∈ Q. Output: ALL VERIFIED=True (14/14 pass, 464 cases).
2. Layer 2 (Constructive Init-Only Lean 4.36.0 Formalization of Algebraic Certificates): The module lean/GaussPearsonFiniteFree.lean formalizes 49 public constructive
theorems (181 audited kernel declarations in lean/AuditAxioms.lean) certifying the algebraic
identities, spectral factorizations, coercivity inequalities, and rational positivity certificates
underlying the main theorems (specifically: Lagrange mode coercivity and equality characterization, PSD-Hessian tangent-nullspace elimination, all-k mode monotonicity for Stam and EPI
floors, exact all-n induction for the Calogero–Moser L2 and L4 traces, Jacobi and Laguerre
singular-value contraction factorizations, the Calogero–Sutherland cyclic identity, the n = 2 multiplicative Stam and discriminant-gain identities, all-n positivity of the 11-term Laguerre–Jacobi
and 71-term Jacobi–Jacobi Stam certificates, p-Stam exponent trichotomy, dilation-eigenvalue
uniqueness, and CLT decay bounds; analytic limits and matrix exponentials are verified in Layers 1 and 3). Compiled with -DwarningAsError=true and audited via Lean.collectAxioms,
it outputs LEAN_VERIFIED=true with 181 audited theorems and zero forbidden axioms (no
sorry, Classical.choice, Lean.ofReduceBool, or Lean.trustCompiler).
3. Layer 3 (Adversarial Numerical & 50-Digit mpmath Suite): The test suite tests/test_
adversarial.py runs 11 independent adversarial tests (T01–T11) including direct matrixexponential verification of En (s, t) = (s/(s + t))L(ζ) to 10−11 , non-symmetric Laguerre and
Jacobi SVD checks, cross-operation Gram commutation (1.14), direct verification that L6 (ζ)
does not commute with L2 (ζ) for n ≥ 4 (highlighting the uniqueness of L4 ), unequal-variance
Stam/EPI Hessians, uniform CLT decay, p-Stam first variations, universal multiplicative score
transport, 50-digit mpmath checks of Conjecture 1.6, and verification of the multiplicative de
Bruijn identity (1.31) and quantitative entropy gain (1.32) to 10−11 (11/11 passed in 2.44 s).
25


References
[1] S. Ahmed, M. Bruschi, F. Calogero, M. A. Olshanetsky, and A. M. Perelomov, Properties of
the zeros of the classical polynomials and of the Bessel functions, Il Nuovo Cimento B 49
(1979), 173–199.
[2] O. Arizmendi and D. Perales, Cumulants for finite free convolution, J. Combin. Theory Ser.
A 155 (2018), 244–266.
[3] N. G. de Bruijn and T. A. Springer, On the zeros of composition-polynomials, Nederl. Akad.
Wetensch., Proc. 50 (1947), 895–903.
[4] J. Garza-Vargas, N. Srivastava, and Z. Stier, Finite Free Information Inequalities,
arXiv:2602.15822 [math.PR], 2026.
[5] B. Hashemi, Spectral Structure in Finite Free Information Inequalities and p-Stam Phase
Transitions, arXiv:2604.11922 [math.PR], 2026.
[6] A. W. Marcus, Polynomial convolutions and (finite) free probability, Preprint, 2021.
[7] A. W. Marcus, D. A. Spielman, and N. Srivastava, Finite free convolutions of polynomials,
Probab. Theory Related Fields 182 (2022), 807–848.
[8] Q. I. Rahman and G. Schmeisser, Analytic Theory of Polynomials, London Mathematical
Society Monographs, New Series, Vol. 26, Oxford University Press, 2002.
[9] G. Szegő, Orthogonal Polynomials, 4th ed., American Mathematical Society Colloquium
Publications, Vol. 23, Providence, RI, 1975.

26
