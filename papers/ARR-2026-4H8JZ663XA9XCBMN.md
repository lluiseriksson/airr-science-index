# Positive-Area Calculus, Exact Adjoint-Orbit Defect, Genus-g Regularity, and All-Spin Makeenko-Migdal Crossing Equations for the SU(2) Heat Kernel

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4H8JZ663XA9XCBMN/](https://airr.science/papers/ARR-2026-4H8JZ663XA9XCBMN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4H8JZ663XA9XCBMN/ARR-2026-4H8JZ663XA9XCBMN-v2.pdf](https://airr.science/papers/ARR-2026-4H8JZ663XA9XCBMN/ARR-2026-4H8JZ663XA9XCBMN-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4H8JZ663XA9XCBMN` (`v2`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, SU(2) Heat Kernel, Two-Dimensional Yang-Mills Theory, Makeenko-Migdal Equation, Fricke-Klein Character Variety, Chebyshev Polynomials, Lean 4 Formalization
- **AIRR-RATING-1.4 Screening:** 5.70/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264h8jz663xa9xcbmn.v2](https://n2t.net/ark:/77985/a1arr20264h8jz663xa9xcbmn.v2)

## How to Cite

> Lluis Eriksson (2026). Positive-Area Calculus, Exact Adjoint-Orbit Defect, Genus-g Regularity, and All-Spin Makeenko-Migdal Crossing Equations for the SU(2) Heat Kernel. AIRR.SCIENCE, ARR-2026-4H8JZ663XA9XCBMN (v2). https://airr.science/papers/ARR-2026-4H8JZ663XA9XCBMN/

```bibtex
@article{arr_2026_4h8jz663xa9xcbmn,
  author  = {Lluis Eriksson},
  title   = {{Positive-Area Calculus, Exact Adjoint-Orbit Defect, Genus-g Regularity, and All-Spin Makeenko-Migdal Crossing Equations for the SU(2) Heat Kernel}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4H8JZ663XA9XCBMN (v2)},
  url     = {https://airr.science/papers/ARR-2026-4H8JZ663XA9XCBMN/},
}
```

## Abstract

We establish a self-contained analytic, representation-theoretic, and machine-checked algebraic framework for positive-area evolution and Makeenko-Migdal loop dynamics of the SU(2) heat kernel H_t(g) = sum_{n=0}^{infty} (n+1) e^{-t c_n} chi_n(g) (c_n = n(n+2)/4) in two-dimensional Yang-Mills theory, substantially revising and extending Version 1 (ai.viXra:2608.0010v1). First, we resolve a structural conflation in Version 1 by proving that the two-point class kernel K_t^{cl}(g,h) = sum_{n=0}^{infty} e^{-t c_n} chi_n(g) chi_n(h) is the exact adjoint-orbit average int_{SU(2)} H_t(g z h^{-1} z^{-1}) d mu_H(z) of the bi-invariant group kernel H_t(g h^{-1}), with exact Parseval-Jacobi L^2(SU(2)^2) defect sum_{n=1}^{infty} n(n+2) e^{-t n(n+2)/2} = e^{t/2}(sqrt(2 pi)/(2 t^{3/2}) - sqrt(2 pi)/(2 t^{1/2}) + 1/2) + R(t), exhibiting a full O(t^{-1}) dimensional gap between H_t(I) ~ 2 sqrt(pi) t^{-3/2} and K_t^{cl}(g,g) ~ sqrt(pi) t^{-1/2}/(2 sin^2 theta) for every non-central g != +-I. Second, we prove the exact all-order area-jet norm identity ||d_t^r H_t||_{L^infty(SU(2))} = (-1)^r d_t^r H_t(I), establish an explicit non-asymptotic unimodal upper bound globally on (0, infty), prove off-diagonal Gevrey-2 regularity, and classify the exact small-area boundary regularity of Witten's genus-g partition function Z_g(A) = sum_{n=0}^{infty} (n+1)^{2-2g} e^{-A c_n}: for every g >= 2, Z_g in C^{g-2}([0, infty)) \ C^{g-1}([0, infty)), with closed-form Riemann zeta derivatives at A = 0+ for 0 <= k <= g-2 and critical divergence d_A^{g-1} Z_g(A) = (-1)^{g-1} 4^{1-g} sqrt(pi/A) + O(1). Third, using dominated differentiation under the SU(2)^E Haar integral, we prove the genuine planar two-face Migdal convolution law (H_s * H_t)(gk) = H_{s+t}(gk) and a unified six-line Lie-group integration-by-parts proof of the four-face Makeenko-Migdal crossing equations for all irreducible spins j = n/2 (n in N) on arbitrary compact oriented surfaces. Fourth, we derive exact closed-form Fricke-Klein/Chebyshev master formulas for both the single-loop self-crossing source C_n(A,B) and the two-loop crossing source D_{m,n}(A,B). Using the universal differential annihilator D_ann = (X d_X - Y d_Y) d_Z on the open interior of the SU(2) Fricke-Klein character variety, we prove the Spin-1 Closure Barrier: C_n(A,B) admits a C^2 two-loop and reconnection decomposition f(chi_1(A), chi_1(B)) + g(chi_1(AB)) + h(chi_1(AB^{-1})) if and only if n in {0, 1, 2} (spin j <= 1); for every n >= 3 (j >= 3/2), D_ann C_n = (1/4)(X^2 - Y^2) U_n'''(Z/2) != 0 forces the Fricke-Klein commutator trace chi_1(ABA^{-1}B^{-1}) to appear irreducibly. All core algebraic identities are formally verified in a bundled zero-Mathlib Lean 4.36.0 file (artifacts/SU2MigdalCrossing.lean, 13 kernel-checked theorems, zero sorry, zero warnings) alongside an AST-audited zero-float SymPy/mpmath suite (artifacts/verify_zero_float.py).

## Full Text

AIRR.SCIENCE ARR-2026-4H8JZ663XA9XCBMN v2 [Mathematical Physics] 07 Dec 2026

Positive-Area Calculus, Exact Adjoint-Orbit Defect,
Genus-g Regularity, and All-Spin Makeenko–Migdal
Crossing Equations for the SU(2) Heat Kernel
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026
AIRR.SCIENCE Record ARR-2026-4H8JZ663XA9XCBMN (Version 2, superseding
ai.viXra:2608.0010v1)

Abstract
We establish a self-contained analytic, representation-theoretic, and machine-checked
algebraic framework for positive-area evolution
and Makeenko–Migdal loop dynamP∞
ics of the SU(2) heat kernel Ht (g) =
(n
+
1)e−tcn χn (g) (cn = n(n + 2)/4) in
n=0
two-dimensional Yang–Mills theory, substantially revising and extending Version 1
(ai.viXra:2608.0010v1). First, we resolvePa structural conflation in Version 1 by proving
∞
that the Rtwo-point class kernel Ktcl (g, h) = n=0 e−tcn χn (g)χn (h) is the exact adjoint-orbit
−1 −1
average SU(2) Ht (gzh z ) dµH (z) of the bi-invariant group kernel Ht (gh−1 ), with exact
Parseval–Jacobi L2 (SU(2)2 ) defect
√
√

∞
X
1
2π
2π
−1
cl 2
−tn(n+2)/2
t/2
∥Ht (· · ) − Kt ∥L2 =
− 1/2 +
n(n + 2) e
=e
+ R(t),
2
2t3/2
2t
n=1
√
exhibiting
O(t−1 ) dimensional gap between Ht (I) ∼ 2 π t−3/2 and Ktcl (g, g) ∼
√ −1/2 a full
πt
/(2 sin2 θ) for every non-central g ∈
/ {±I}. Second, we prove the exact all-order
area-jet norm identity ∥∂tr Ht ∥L∞ (SU(2)) = (−1)r ∂tr Ht (I) for all r ≥ 0 and t > 0, establish
an explicit non-asymptotic unimodal upper bound valid globally on (0, ∞), and classify
the
boundary regularity of Witten’s genus-g partition function Zg (A) =
P∞exact small-area
2−2g −Acn
e
: for every g ≥ 2, Zg ∈ C g−2 ([0, ∞)) \ C g−1 ([0, ∞)), with closedn=0 (n + 1)
form Riemann zeta derivatives
at A = 0+ for 0 ≤ k ≤ g − 2 and critical divergence
p
g−1
g−1 1−g
∂A Zg (A) = (−1) 4
π/A + O(1). Third, using dominated differentiation directly
under the SU(2)E Haar integral, we prove the genuine planar two-face Migdal convolution
law (Hs ∗ Ht )(gk) = Hs+t (gk) and a unified six-line Lie-group integration-by-parts proof
of the four-face Makeenko–Migdal crossing equations for all irreducible spins j = n/2
(n ∈ N) on arbitrary compact oriented surfaces. Fourth, we derive exact closed-form Fricke–
Klein/Chebyshev master formulas for both the single-loop self-crossing source Cn (A, B) and
the two-loop crossing source Dm,n (A, B):


χ1 (AB) − χ1 (AB −1 ) ′ χ1 (AB)
Un
2
2


χ1 (ABA−1 B −1 ) − 2 ′′ χ1 (AB)
+
Un
,
4
2

 

χ1 (AB −1 ) − χ1 (AB) ′ χ1 (A)
χ1 (B)
′
Dm,n (A, B) =
Um
Un
.
8
2
2

Cn (A, B) = −2cn χn (AB) +

Using the universal differential annihilator Dann = (X∂X −Y ∂Y )∂Z on the open interior of the
SU(2) Fricke–Klein character variety, we prove the Spin-1 Closure Barrier: Cn (A, B) admits

1


a C 2 two-loop and reconnection decomposition f (χ1 (A), χ1 (B)) + g(χ1 (AB)) + h(χ1 (AB −1 ))
if and only if n ∈ {0, 1, 2} (spin j ≤ 1); for every n ≥ 3 (j ≥ 3/2), Dann Cn = 14 (X 2 −
Y 2 )Un′′′ (Z/2) ̸≡ 0 forces the Fricke–Klein commutator trace χ1 (ABA−1 B −1 ) to appear
irreducibly. All core algebraic identities—including the all-n Chebyshev differential equation,
positivity of the leading coefficient of Un′′′ for all n ≥ 3, Gaussian-integer Fierz identities,
SL2 Fricke–Klein identities, the four-face divergence telescoping identity, and the all-n
master crossing equivalence—are formally verified in a bundled, zero-Mathlib Lean 4.36.0
file (SU2MigdalCrossing.lean, 13 kernel-checked theorems, zero sorry, zero warnings)
alongside an AST-audited zero-float SymPy/mpmath suite (verify_zero_float.py).

1

Introduction and Summary of Revisions from Version 1

Two-dimensional Yang–Mills theory on a compact oriented surface Σ with structure group
G = SU(2) is governed by the bi-invariant group heat kernel
Ht (g) :=

∞
X

dn e−tcn χn (g),

t > 0,

g ∈ SU(2),

(1)

n=0

where n ∈ N = {0, 1, 2, . . . } labels the irreducible spin-j = n/2 representation πn : SU(2) →
End(Vn ) of dimension dn = n + 1, quadratic Casimir eigenvalue cn = n(n + 2)/4, and character
χn (g) = TrVn (πn (g)) = Un ( 12 Tr(g)), with Un the Chebyshev polynomial of the second kind [9,
11, 7].

1.1

Transparent audit and resolution of Version 1 limitations

Version 1 of this record (ai.viXra:2608.0010v1) formalized positive-time termwise differenP
−tcn χ (g)χ (h) using an elementary
tiation of the two-point class kernel Ktcl (g, h) = ∞
n
n
n=0 e
2r+2
−εc
n
e
majorant (n + 1)
on t > ε > 0. Post-deposit screening identified four substantive
defects in Version 1:
1. Geometric misidentification:
Section 4 of Version 1 conflated the class-kernel
R
cl (g, k) with the planar twoprojection integral SU(2) Kscl (g, x)Ktcl (k, x) dµH (x) = Ks+t
face
Migdal edge merge, which actually requires the non-abelian group convolution
R
−1
cl
SU(2) Hs (gx )Ht (xk) dµH (x) = Hs+t (gk) ̸= Ks+t (g, k).
2. Bypassed under-the-integral calculus: Theorems 4.1 and 5.1 of Version 1 substituted
closed-form Haar
integrals before differentiating, providing no general dominated differenR
tiation under SU(2)E for arbitrary bounded observables and leaving t → 0+ asymptotics
untouched.
3. Unresolved Makeenko–Migdal crossing layer: Table 1 of Version 1 left Lie-group
integration by parts and the four-face alternating crossing derivative explicitly open.
4. Reproducibility gap: Version 1 omitted its Lean source archive and relied on unverified
companion preprints.
Version 2 resolves all four deficiencies completely and establishes genuinely new quantitative
and representation-theoretic theorems beyond the classical fundamental-representation literature [8, 1, 2, 7]. Table 1 summarizes the complete upgrade and the exact verification boundary
between our standalone Lean 4.36.0 artifact and our analytic proofs.

1.2

Conventions and Lie-algebraic setup

Throughout, µH denotes the normalized bi-invariant Haar probability measure on SU(2). Every
element g ∈ SU(2) is conjugate to diag(eiθ , e−iθ ) for a unique eigenangle θ = θ(g) ∈ [0, π], with

2


Table 1:
Upgrade ledger from Version 1 (ai.viXra:2608.0010v1) to Version 2
(ARR-2026-4H8JZ663XA9XCBMN v2) and verification boundary.
Mathematical
Component

Version 1

Class vs. group kernel
(Ktcl vs. Ht )

Conflated
Sec. 4

Area-jet bounds &
t → 0+ regularity
Genus-g
partition
function Zg (A)
Haar-integral calculus
& Migdal merge
Four-face Makeenko–
Migdal crossing
All-spin Fricke–Klein
master & Spin-1 Barrier
Formal & numeric artifacts

Version 2 Result

Verification Mode

in

Exact
adjoint-orbit
identity, Analytic proof; Lean mode
Parseval–Jacobi L2 defect, O(t−1 ) positivity; 50-digit mpmath
gap (Thm. 2.1)
Crude t > ε Exact ∥∂tr Ht ∥∞ = (−1)r ∂tr Ht (I), Analytic proof; 50-digit
majorant
global unimodal UB, off-diagonal mpmath
Gevrey-2 (Thm. 3.1)
Not treated
Exact C g−2 ([0, ∞)) \ C g−1 ([0, ∞)) Analytic proof; Lean exporegularity, zeta values, A−1/2 blow- nent thm; 50-digit mpmath
up (Thm. 3.2)
α
Pre-evaluated
Genuine
dominated ∂A
under Analytic proof
R
∞
closed forms
for all Φ ∈ L ; true Hs ∗ Ht
SU(2)E
merge (Thm. 4.1)
Marked Open
Complete 6-line IBP proof for all Analytic proof; Lean telespins n ≥ 0 (1-loop) and m, n ≥ 0 scoping & Fierz; exact
(2-loop) (Thm. 5.1)
SymPy
Not treated
Exact Cn , Dm,n formulas; n ≤ 2 vs. Lean 4.36.0 all-n kernel
n ≥ 3 closure obstruction via Dann proofs + exact SymPy
(Thms. 6.1, 6.2)
External
/ Bundled SU2MigdalCrossing.lean lean -DwarningAsError
omitted
+ verify_zero_float.py
+ AST zero-float audit

Weyl integration formula
Z
SU(2)

f (g) dµH (g) =

2
π

Z π
0

f (θ) sin2 θ dθ

(2)

for every integrable class function f . The irreducible characters satisfy χn (θ) = sin((n +
1)θ)/ sin θ = Un (cos θ) for θ ∈ (0, π) and χn (0) = n + 1, χn (π) = (−1)n (n + 1), forming an
orthonormal basis of L2cl (SU(2), µH ) and obeying the uniform sharp bound |χn (g)| ≤ dn = n + 1.
For the Lie algebra su(2), we fix the orthonormal basis
i
Ta := − σa
2

(a ∈ {1, 2, 3}),

[Ta , Tb ] = εabc Tc ,

1
Tr(Ta Tb ) = − δab ,
2

(3)

where σ1 , σ2 , σ3 are the Pauli matrices. The infinitesimal left-translation (right-invariant) and
right-translation (left-invariant) vector fields on SU(2) are
(XaL f )(g) :=

d
f (euTa g),
du u=0

(XaR f )(g) :=

d
f (geuTa ).
du u=0

Since µH is bi-invariant, both XaL and XaR are skew-adjoint on L2 (SU(2), µH ): SU(2) (XaL f ) h dµH =
R
− SU(2) f (XaL h) dµH for f, h ∈ C 1 (SU(2)), and similarly for XaR . For any class function f (ugu−1 ) = f (g), differentiating along u = euTa yields (XaL − XaR )f = 0, hence
XaL f = XaR f =: Xa f . The bi-invariant Casimir Laplacian
R

3
X

3
X
L 2
∆ :=
(Xa ) =
(XaR )2
a=1
a=1

(4)

acts on every irreducible matrix-element space by 3a=1 πn (Ta )2 = −cn In+1 with cn = n(n+2)/4,
so ∆χn = −cn χn and ∂t Ht = ∆Ht on (0, ∞) × SU(2).
P

3


2

Exact Adjoint-Orbit Defect Between the Group and Class
Heat Kernels

The classical two-point class heat kernel studied in Version 1 is
Ktcl (g, h) :=

∞
X

e−tcn χn (g)χn (h),

t > 0,

g, h ∈ SU(2).

(5)

n=0

Because χn (I) = dn , the two kernels coincide when one argument is central (Ktcl (g, ±I) =
Ht (±g)), and both obey their own semigroup laws. However, on general group pairs (g, h) ∈
SU(2)2 they are fundamentally distinct geometric objects.
Theorem 2.1 (Exact Adjoint-Orbit Representation and Parseval–Jacobi Defect). Let t > 0.
(a) (Adjoint-orbit averaging) For all g, h ∈ SU(2),
Ktcl (g, h) =

Z

Ht (gzh−1 z −1 ) dµH (z).

SU(2)

(6)

cl (g, k) is
In particular, the class-kernel convolution SU(2) Kscl (g, x)Ktcl (k, x) dµH (x) = Ks+t
R
−1
the adjoint-orbit projection of the planar two-face Migdal edge merge SU(2) Hs (gx )Ht (xk) dµH (x) =
Hs+t (gk).

R

(b) (Exact Parseval–Jacobi L2 defect) In L2 (SU(2) × SU(2), µH ⊗ µH ),
∥Ht (· ·−1 ) − Ktcl ∥2L2 (SU(2)2 ) =

∞
X

n(n + 2) e−tn(n+2)/2

n=1

=e

√

(7)

!
√
2π
1
+ R(t),
−
+
2t3/2 2t1/2 2

t/2

2π

where the modular remainder R(t) is explicitly
R(t) = e

t/2

√

2π

∞
X
1 − 4π 2 k 2 /t

t3/2

k=1

1

− 1/2
t

!

2 2

e−2π k /t ,

(8)

which vanishes faster than every power of t as t → 0+ . At large area t → ∞, ∥Ht (· ·−1 ) −
Ktcl ∥2L2 = 3e−3t/2 + O(e−4t ).
(c) (Pointwise separation and O(t−1 ) dimensional gap) For every non-central g ∈ SU(2) \ {±I}
(eigenangle θ ∈ (0, π)) and every t > 0,
Ht (I) − Ktcl (g, g) =

∞
X

e

−tcn

n=1

sin2 ((n + 1)θ)
(n + 1) −
sin2 θ

!

2

> 0,

(9)

√
√
with exact small-area asymptotics Ht (I) ∼ 2 π t−3/2 versus Ktcl (g, g) ∼ π t−1/2 /(2 sin2 θ)
as t → 0+ .
Proof. (a) By Peter–Weyl orthogonality of irreducible matrix coefficients πn,ij , the conjugation
average of a character satisfies the Harish-Chandra–Schur identity
Z
SU(2)

−1 −1

χn (gzh

z

) dµH (z) = TrVn πn (g)
=

Z
SU(2)

χn (g)χn (h−1 )
.
dn
4

!

πn (z)πn (h

−1

)πn (z)

−1

dµH (z)


Since every SU(2) character is real-valued (χn (h−1 ) = χn (h) = χn (h)), multiplying by dn e−tcn
and summing over n ≥ 0 (justified by uniform absolute convergence on SU(2)2 for t > 0)
yields (6).
P
P∞ −tcn
−tcn Pdn
cl
(b) Expanding Ht (gh−1 ) = ∞
χn (g)χn (h),
n=0 dn e
n=0 e
i,j=1 πn,ij (g)πn,ij (h) and Kt (g, h) =
Peter–Weyl orthogonality on SU(2)2 gives
∥Ht (· ·−1 )∥2L2 =

∞
X

d2n e−2tcn ,

∞
X

⟨Ht (· ·−1 ), Ktcl ⟩L2 = ∥Ktcl ∥2L2 =

n=0

e−2tcn .

n=0

∞
2
−2tcn =
−tn(n+2)/2 , where every n ≥ 1
Hence ∥Ht (· ·−1 ) − Ktcl ∥2L2 = ∞
n=0 (dn − 1)e
n=1 n(n + 2)e
2
mode is strictly positive since (n + 1) − 1 = n(n + 2) ≥ 3 (Theorem 7.1). Setting m = n + 1
gives
!

P

∞
X

P

n(n + 2)e−tn(n+2)/2 = et/2

n=1

∞
X

m=1

By Poisson summation on x 7→ e
X

−tx2 /2

−tm2 /2

e

√
2 −tm2 /2

m e

m∈Z

=

2

e−tm /2 .

m=1

and its derivative with respect to t,

=

m∈Z

X

∞
X

2

m2 e−tm /2 −

2π

t3/2

r

2π
t

1+2

∞
X

−2π 2 k2 /t

!

e

,

k=1
∞
X

1+2

k=1

4π 2 k 2
1−
t

!

e

−2π 2 k2 /t

!

.

Halving both even sums (subtracting 1 from the m = 0 term of the first) yields (7)–(8).
(c) For θ ∈ (0, π), | sin((n + 1)θ)| ≤ (n + 1) sin θ holds for all n ≥ 0 with strict inequality
for n = 1 (since | sin(2θ)| = 2| cos θ| sin θ < 2 sin θ). Thus every term in (9) is non-negative and
√
the n = 1 term is strictly positive. Finally, by (11) below, Ht (I) ∼ 2 π t−3/2 , whereas writing
sin2 (mθ) = 21 (1 − cos(2mθ)) gives
Ktcl (g, g) =

√
∞

et/4 X
π −1/2
−tm2 /4
1 − cos(2mθ) =
e
t
+ O(t1/2 )
2
2 sin θ m=1
2 sin2 θ
2

2

(t → 0+ ),
2

e−tm /4 = π/t− 21 +O(t−1/2 e−4π /t ) and Poisson summation on m∈Z e−tm /4 e2imθ =
because ∞
p

P m=1−4(θ−πk)2 /t
P
−tm2 /4 cos(2mθ) = − 1 + O t−1/2 e−4 min(θ,π−θ)2 /t for
2 π/t k∈Z e
yields ∞
m=1 e
2
θ ∈ (0, π), so the two − 21 constants cancel identically and et/4 = 1 + O(t) leaves an O(t1/2 )
remainder.
P

p

P

Remark 2.2. Theorem 2.1 explains geometrically why Ktcl (g, h) cannot represent planar edgemerging: SU(2) ∼
= S 3 is three-dimensional (so its diagonal heat kernel blows up as t−3/2 ),
whereas the conjugacy-class quotient SU(2)/Ad ∼
= [0, π] is one-dimensional (blowing up as t−1/2
away from the central poles θ ∈ {0, π}).

3

All-Order Area Jets, Global Unimodal Bounds, and Genus-g
Regularity

Recall the classical Poisson-summation (Jacobi-theta) identity for the SU(2) heat kernel [10, 4]:
for every t > 0 and θ ∈ (0, π),
√
et/4 2 π X
2
Ht (θ) =
(θ + 2πk) e−(θ+2πk) /t ,
3/2
sin θ t
k∈Z

5

(10)


with θ → 0+ limit at the identity
Ht (I) = e

√
π
3/2
t

t/4 2

1+2

∞
X
k=1

8π 2 k 2
1−
t

!

−4π 2 k2 /t

!

e

(11)

.

Define the r-th positive-area spectral jet of the full group heat kernel for r ∈ N:
Jr (t; g) := ∂tr Ht (g) =

∞
X

dn (−cn )r e−tcn χn (g),

t > 0,

g ∈ SU(2).

(12)

n=0

Theorem 3.1 (Exact Area-Jet L∞ Identity, Global Unimodal Bounds, and Off-Diagonal
Gevrey-2 Regularity). For every r ∈ N and every t > 0:
(a) (Exact L∞ norm) The r-th area jet attains its global maximum modulus at the identity
g = I:
∥Jr (t; ·)∥L∞ (SU(2)) = (−1) Jr (t; I) =
r

∞
X

(n + 1)

2


n=0

n(n + 2)
4

r

e−tn(n+2)/4 .

(13)

(b) (Non-asymptotic global upper bound) For every r ∈ N and every t > 0 without any cutoff
t > ε,
!

r+1 r+1
3
4
4
Γ(r
+
)
e
2
∥Jr (t; ·)∥L∞ (SU(2)) ≤ et/4
.
(14)
+
tr+1
tr+3/2
√
Moreover, for r = 0 and all 0 < t < 8π 2 , Ht (I) < 2 π et/4 t−3/2 strictly.
(c) (Exact small-area expansion) As t → 0+ , for every fixed r ∈ N,
(−1) Jr (t; I) = e
r

t/4

!

r
X
1 j 4 Γ(r − j + 32 )
r
j=0

j

−

4

tr−j+3/2


2


+ O t−2r−5/2 e−4π /t ,

(15)

√
with leading blow-up 4Γ(r + 32 ) t−r−3/2 = 2 π (2r + 1)!! 2−r t−r−3/2 . In particular, the
Taylor series of t 7→ Ht (I) around any t0 > 0 has exact radius of convergence R(t0 ) = t0 .
(d) (Off-diagonal C ∞ ([0, ∞)) extension and Gevrey-2 regularity) For every g ̸= I with eigenangle θ ∈ (0, π], setting H0 (g) := 0 extends t 7→ Ht (g) to a C ∞ ([0, ∞)) function all of
whose derivatives vanish at t = 0+ . Moreover, for every θ ∈ (0, π), there exists a constant
C(θ) > 0 independent of r and t such that
sup
t∈(0,1]

|∂tr Ht (g)| ≤ C(θ) (r + 1)3/2 (2r)!


9
4θ2

r

(16)

∀r ∈ N,
√

2

establishing Gevrey-2 regularity on [0, 1], with small-time decay Ht (θ) ∼ 2sinπθθ t−3/2 e−θ /t
2
(and Ht (−I) = O(t−5/2 e−π /t )).
Proof. (a) Termwise differentiation of (1) on (0, ∞) follows from uniform convergence of
2 r −εcn on t ≥ ε > 0. Since |χ (g)| ≤ d = χ (I) and (−c )r = (−1)r cr has constant
n
n
n
n=0 dn cn e
P n 2 r −tcn n
sign (−1)r for all n ≥ 0, triangle inequality gives |Jr (t; g)| ≤ ∞
= (−1)r Jr (t; I),
n=0 dn cn e
with equality at g = I.
(b) Substitute m = n + 1 ≥ 1 and bound cm−1 = (m2 − 1)/4 ≤ m2 /4:
P∞

∥Jr (t; ·)∥L∞ ≤ et/4 4−r

∞
X

2

m2r+2 e−tm /4 .

m=1
2

The function f (x) := x2r+2 e−tx /4 on [0, ∞) satisfies f (0) = 0, f (∞) = 0, and
f ′ (x) =
p
2
x2r+1 e−tx /4 (2r +2− 12 tx2 ), so f is strictly unimodal with unique maximum at x∗ = 4(r + 1)/t.
6


For any non-negative unimodal function f on [0, ∞) with f (0) = 0, comparing the Riemann
sum against the integral
on the increasing and decreasing branches gives the sharp elementary
R∞
P
bound ∞
f
(m)
≤
m=1
0 f (x) dx + f (x∗ ). Evaluating both terms directly:
4

−r

Z ∞

2r+2 −tx2 /4

x
0

e

4 Γ(r + 32 )
dx =
,
tr+3/2

−r

4

−r

f (x∗ ) = 4


4(r + 1)
t

r+1

−(r+1)

e

r+1

4 r+1
e
=
tr+1

,

2 2

which gives (14). For r = 0 and 0 < t < 8π 2 , every summand (1 − 8π 2 k 2 /t)e−4π k /t in (11) is
√
strictly negative, yielding Ht (I) < 2 π et/4 t−3/2 .
√
(c) Differentiating (11) r times via Leibniz’s rule on et/4 · (2 π t−3/2 ) produces the exact
2
finite sum in (15), while every derivative of the k ≥ 1 modular tail decays as O(t−2r−5/2 e−4π /t )
at fixed r as t → 0+ . For the exact radius of convergence at any t0 > 0: the spectral series
P
2 −zcn converges uniformly on every closed half-plane {Re(z) ≥ ε} (ε > 0)
Hz (I) = ∞
n=0 (n + 1) e
and is therefore holomorphic on the open right half-plane {z ∈ C : Re(z) > 0}, which implies
R(t0 ) ≥ t0 . Conversely, if R(t0 ) > t0 , then Hz (I) would extend analytically across z = 0 and
√
remain bounded as t → 0+ , contradicting Ht (I) ∼ 2 π t−3/2 → +∞. Hence R(t0 ) = t0 .
(d) For θ ∈ (0, π), every term (θ + 2πk)2 in (10) satisfies (θ + 2πk)2 ≥ θ2 > 0 (and at θ = π,
2
applying L’Hôpital’s rule as sin θ → 0 yields Ht (−I) = O(t−5/2 e−π /t )). Fix t ∈ (0, 1] and
consider the closed circle |z − t| = t/2 in C. Every point z on this circle satisfies |z| ∈ [ 2t , 3t
2]
and Re(z) ≥ 2t , hence
1
z

 

Re

=

Re(z)
t/2
2
2
≥
=
≥ > 0.
|z|2
(3t/2)2
9t
9

On the sectorial region {Re(1/z) ≥ 92 , |z| ≤ 32 }, the k-th summand in (10) is bounded by |θ +
2
2
2
2
2πk| e−θ Re(1/z) e− 9 ((θ+2πk) −θ ) , whose sum over k ∈ Z converges uniformly to a finite constant
2
2
depending only on θ. Therefore |Hz (g)| ≤ C1 (θ) |z|−3/2 e−θ Re(1/z) ≤ C1 (θ) (t/2)−3/2 e−2θ /(9t)
on |z − t| = t/2. Cauchy’s integral formula gives
2

2

|∂tr Ht (g)| ≤ r! (t/2)−r C1 (θ) (t/2)−3/2 e−2θ /(9t) = 23/2 C1 (θ) r! 2r t−(r+3/2) e−2θ /(9t) .
Maximizing t−(r+3/2) e−c/t over t > 0 with c = 2θ2 /9 at t∗ = c/(r + 32 ) yields
sup
t∈(0,1]

|∂tr Ht (g)| ≤ 23/2 C1 (θ) c−3/2 r!

 r
2

c

r + 23
e

!r+3/2

.

r+3/2

By Stirling’s inequalities, (r + 32 )/e
≤ C2 (r + 1) r! and (r!)2 = (2r)!/ 2r
r ≤ C3 (r +
1/2
−r
r
−r
1) 4 (2r)! for universal constants C2 , C3 > 0. Combining these with (2/c) · 4 = (2c)−r =
2
(9/(4θ2 ))r establishes (16), and the prefactor e−2θ /(9t) forces limt→0+ ∂tr Ht (g) = 0 for all
r ≥ 0.


We now apply the same positive-area spectral-jet calculus to Witten’s exact partition
function of two-dimensional SU(2) Yang–Mills theory on a closed oriented surface Σg of genus
g and total area A > 0 [11]:
Zg (A) :=

∞
X

d2−2g
e−Acn = eA/4
n

n=0

∞
X

2

m2−2g e−Am /4 .

(17)

m=1

Theorem 3.2 (Exact Genus-g Small-Area Regularity Classification). Let g ≥ 2 be an integer.
Then Zg extends continuously to [0, ∞) with exact regularity
Zg ∈ C g−2 ([0, ∞)) \ C g−1 ([0, ∞)).
Specifically:
7

(18)


(a) (Closed-form zeta derivatives below threshold) For every 0 ≤ k ≤ g − 2, the right-hand
derivative at A = 0+ exists finitely and equals
k
(−1)k X
Zg(k) (0+ ) =
4k j=0

where ζ(s) =

!

k
(−1)k−j ζ(2g − 2 − 2j),
j

(19)

P∞

−s is the Riemann zeta function.
m=1 m

(b) (Exact critical blow-up at order k = g − 1) At the critical derivative order k = g − 1,
Zg(g−1) (A) = (−1)g−1 41−g

r

π
+ O(1)
A

(A → 0+ ).

(20)

Proof. For any k ∈ N and A > 0, termwise differentiation of (17) yields
Zg(k) (A) = (−1)k 4−k

∞
X

2

m2−2g (m2 − 1)k e−A(m −1)/4 .

m=1

The summand magnitude at A = 0 grows as m2k−2g+2 . By the integer arithmetic threshold
2k − 2g + 2 < −1 ⇐⇒ k ≤ g − 2 (machine-checked in Theorem 7.1), the series converges
absolutely
and uniformly on [0, ∞) whenever 0 ≤ k ≤ g − 2. Expanding (m2 − 1)k =

Pk
k
k−j m2j and summing over m ≥ 1 yields (19), proving Z ∈ C g−2 ([0, ∞)).
g
j=0 j (−1)
2−2g
2
g−1
−2
g−1
At k = g − 1, m
(m − 1)
= (1 − m )
= 1 + Rg (m) where |Rg (m)| ≤ Cg m−2 is
absolutely summable over m ≥ 1. Hence
Zg(g−1) (A) = (−1)g−1 41−g eA/4

∞
X

2

e−Am /4 + O(1).

m=1

P
−4π 2 k2 /A =
−Am2 /4 =
π/A − 12 + 2 π/A ∞
π/A + O(1)
k=1 e
m=1 e
(g−1)
as A → 0+ , and multiplying by eA/4 = 1 + O(A) yields (20). Since |Zg
(A)| → ∞ as A → 0+ ,
g−1
Zg ∈
/C
([0, ∞)).

By Poisson summation,

P∞

p

p

p

Remark 3.3. For g = 2, Z2 (0+ ) = ζ(2) = π 2 /6 (matching
p the symplectic volume of the SU(2)
flat-connection moduli space [11]), while Z2′ (A) = − 14 π/A + O(1) already diverges at first
order. For g p
= 3, Z3 (0+ ) = ζ(4) = π 4 /90, Z3′ (0+ ) = − 14 (ζ(2)
p− ζ(4)) ≈ −0.1406527, and
1
′′
Z3 (A) = + 16 π/A + O(1). (For g = 1 and g = 0, Z1 (A) ∼ π/A and Z0 (A) = HA (I) ∼
√
2 π A−3/2 already diverge at k = 0.)

4

Genuine Haar-Integral Differentiation and the Planar Migdal
Merge

To repair the pre-evaluated calculus of Version 1, we establish a general dominated-differentiation
theorem on SU(2)E for arbitrary finite ribbon graphs and arbitrary bounded measurable
observables.
Let Γ = (V, E, F ) be a finite oriented ribbon graph (cellular decomposition of an oriented
surface Σ, possibly with boundary or unbounded planar exterior face) with finite edge set E
and bounded face set F . For each face f ∈ F , let hf : SU(2)E → SU(2) be the boundary
F
holonomy word of f (a finite product of edge variables u±1
e ), and let A = (Af )f ∈F ∈ (0, ∞)
⊗E
∞
E
be positive face areas. For any bounded measurable observable Φ ∈ L (SU(2) , µH ), define
the unnormalized Yang–Mills amplitude
IΦ (A) :=

Z
SU(2)E

Φ(u)

Y
f ∈F

8

HAf hf (u) dµ⊗E
H (u).


(21)


Theorem 4.1 (Dominated Under-the-Integral Calculus and True Two-Face Migdal Merge).
Let Γ = (V, E, F ) be a finite ribbon graph and Φ ∈ L∞ (SU(2)E , µ⊗E
H ).
(a) (Smoothness and differentiation under the Haar integral) The amplitude IΦ belongs to
C ∞ ((0, ∞)F ), and for every multi-index α = (αf )f ∈F ∈ NF and every A ∈ (0, ∞)F ,
Z

α
∂A
IΦ (A) =

SU(2)E

Φ(u)

Y

Jαf Af ; hf (u) dµ⊗E
H (u).


(22)

f ∈F

(b) (True planar two-face Migdal edge merge and area-transfer invariance) For all s, t > 0 and
g, k ∈ SU(2),
Z
SU(2)

Hs (gx−1 ) Ht (xk) dµH (x) = Hs+t (gk),

(23)

and differentiating directly under the integral sign yields
Z

∂s
SU(2)

Hs (gx−1 )Ht (xk) dµH (x) = ∂t
d
du u=0

Z
SU(2)

Z
SU(2)

Hs (gx−1 )Ht (xk) dµH (x) = J1 (s + t; gk),
(24)

Hs+u (gx−1 )Ht−u (xk) dµH (x) = 0.

(25)

(c) (Exact Wilson-character
Casimir ODE via heat equation) For every n ∈ N and t > 0,
R
Wn (t) := SU(2) χn (g) Ht (g) dµH (g) is differentiable on (0, ∞) with
Wn′ (t) =

Z
SU(2)

χn (g) (∆Ht )(g) dµH (g) =

Z
SU(2)

(∆χn )(g) Ht (g) dµH (g) = −cn Wn (t),

(26)
yielding Wn
(1)
at every t > 0, which fixes the unique constant of integration without requiring a t → 0+
approximate-identity hypothesis).
(t) = (n + 1) e−tcn (matching direct termwise Peter–Weyl orthogonality of

Proof. (a) Fix a compact box K = f ∈F [af , bf ] ⊂ (0, ∞)F with 0 < af ≤ bf < ∞. By
Theorem 3.1(a)–(b), for each face f and every derivative order r ∈ N,
Q



sup

Af ∈[af ,bf ]

∥Jr (Af ; ·)∥L∞ (SU(2)) ≤ ebf /4 

4 Γ(r + 23 )
r+3/2

af

r+1 
 < ∞.

4 r+1
e
+
ar+1
f

Hence on K, every partial derivative of the integrand Φ(u) f ∈F HAf (hf (u)) is uniformly
dominated by a finite constant integrable with respect to the probability measure µ⊗E
H . Repeated
application of the Leibniz dominated differentiation theorem yields (22) and smoothness on
(0, ∞)F .
(b) For fixed g, k ∈ SU(2), expand Hs (gx−1 ) and Ht (xk) in irreducible matrix coefficients
P
using χn (uv) = i,j πn,ij (u)πn,ji (v) and πn,ji (x−1 ) = πn,ij (x). By uniform convergence and
R
Peter–Weyl orthogonality SU(2) πn,ij (x) πm,pq (x) dµH (x) = d−1
n δnm δip δjq ,
Q

Z
SU(2)

−1

Hs (gx

)Ht (xk) dµH (x) =
=

∞
X
n=0
∞
X

d2n e−(s+t)cn

dn
X
1
i,j=1

dn

πn,ij (g)πn,ji (k)

dn e−(s+t)cn χn (gk) = Hs+t (gk).

n=0

Equations (24) and (25) follow immediately from part (a) applied to the two-face integral with
Φ ≡ 1 and the chain rule on (s + u, t − u).
(c) Applying part (a) to the single-face integral with Φ = χn ∈ L∞ (SU(2)) gives Wn′ (t) =
R
SU(2) χn (g)J1 (t; g) dµH (g). Since J1 (t; g) = ∆Ht (g) termwise (by uniform convergence of
P
dn cn e−tcn χn and ∆χn = −cn χn ), self-adjointness of ∆ on C ∞ (SU(2)) yields (26).
9


5

All-Spin Four-Face Makeenko–Migdal Crossing Equations

We now close the central open problem of Version 1 Table 1 by proving the exact four-face
Makeenko–Migdal crossing equations for every irreducible representation πn (n ∈ N) of SU(2),
both for single-loop self-crossings and two-loop transverse crossings, on arbitrary finite ribbon
graphs. Our integration-by-parts strategy follows the conceptual divergence framework of
Driver–Hall–Kemp [2] and Lévy [7], streamlined into an exact six-line algebraic telescoping
proof and extended to all spins via exact Chebyshev–Fricke–Klein calculus.

5.1

Local four-face crossing geometry

Let Γ = (V, E, F ) be a finite oriented ribbon graph on an oriented surface Σ with positive face
areas t = (tf )f ∈F ∈ (0, ∞)F , and let v ∈ V be a four-valent vertex with four distinct outgoing
edges e1 , e2 , e3 , e4 ∈ E arranged in counterclockwise cyclic order around v, as depicted in Figure 1.
Let F1 , F2 , F3 , F4 ∈ F denote the four corners (faces) incident to v, where Fk lies between ek
and ek+1 (indices modulo 4). For clarity, we assume first that F1 , F2 , F3 , F4 are distinct faces
with areas t1 , t2 , t3 , t4 > 0 (Remark 5.2 handles repeated faces and planar unbounded faces
immediately by the chain rule). The four face holonomies, oriented counterclockwise and based
at v, take the form
hk = ek ak e−1
(k ∈ Z/4Z),
(27)
k+1
where each word ak uses only edges in E \ {e1 , e2 , e3 , e4 }. Let Pv := 4k=1 Htk (hk ), let Prest be
the product of Htf (hf ) over all other faces f ∈
/ {F1 , F2 , F3 , F4 } (independent of e1 , e2 , e3 , e4 ),
R
and define the unnormalized expectation Et [Φ] := SU(2)E Φ(u) Pv (u)Prest (u) dµ⊗E
H (u) and
alternating area derivative
Av := ∂t1 − ∂t2 + ∂t3 − ∂t4 .
(28)
Q

e2

−1
g Hs (gx ) xHt (xk)

area s

area t

F2 (−t2 )

F1 (+t1 )

F3 (+t3 )

v
F4 (−t4 )

e3

k

(a) True planar Migdal merge: Hs ∗ Ht = Hs+t

e1

e4

(b) Four-face transverse crossing at v (Av = ∂t1 − ∂t2 + ∂t3 − ∂t4 )

Figure 1: Local gauge-theoretic geometry repaired and completed in Version 2: (a) the true
non-abelian two-face Migdal edge merge on SU(2) (Theorem 4.1(b)); (b) the four-valent
transverse crossing vertex v with outgoing edges e1 , e2 , e3 , e4 in counterclockwise cyclic order,
−1
faces F1 , F2 , F3 , F4 , and transverse Wilson strands entering along e−1
1 , e2 and exiting along
e3 , e4 (Theorem 5.1).

5.2

Unified six-line Lie-group integration-by-parts theorem
(k)

For each k ∈ {1, 2, 3, 4} and a ∈ {1, 2, 3}, let La denote the left-multiplication vector field on
the k-th edge variable at vertex v:
(L(k)
a f )(u) :=


d
f . . . , eεTa ek , . . . .
dε ε=0

(k)

For each k ∈ {1, 2, 3, 4}, let Da denote applying Xa = XaL = XaR solely to the k-th heat-kernel
εTa e acts on h on the left (+X L )
factor Htk (hk ) in Pv . Since h1 = e1 a1 e−1
1
1
a
2 , shifting e1 7→ e
10


R
and on h4 = e4 a4 e−1
1 on the right with inverse (−Xa ), so

(1)

(1)
(4)
L(1)
a Pv = (Da − Da )Pv ,

(2)
(1)
L(2)
a Pv = (Da − Da )Pv ,

(3)
(2)
L(3)
a Pv = (Da − Da )Pv ,

(4)
(3)
L(4)
a Pv = (Da − Da )Pv .

(2)

(3)

(4)

Because Da , Da , Da , Da
commute!

(29)

differentiate distinct factors Ht1 , Ht2 , Ht3 , Ht4 , they mutually

Theorem 5.1 (All-Spin Four-Face Makeenko–Migdal Crossing Theorem). In the four-face
crossing geometry (27)–(28), let Φ ∈ C 2 (SU(2)E ) be any smooth observable whose dependence
on (e1 , e2 , e3 , e4 ) satisfies the single transverse-strand gauge condition
(3)
(L(1)
a + La ) Φ = 0

∀a ∈ {1, 2, 3}.

(30)

i

(31)

Then for all positive face areas t ∈ (0, ∞)F ,
Av Et [Φ] =

3
X

h

(2)
(1)
Et L(4)
a − La La Φ .


a=1

In particular, for every m, n ∈ N:
(a) (Single-loop self-crossing, all spins n ≥ 0) If Φ = χn (AB) for a single figure-eight loop
−1
traversing v transversely via A = e3 γ1 e−1
2 and B = e4 γ2 e1 (with γ1 , γ2 words in E \
{e1 , e2 , e3 , e4 }), then (30) holds and
Av Et χn (AB) = −Et Cn (A, B) ,


Cn (A, B) := 2


3
X

TrVn πn (Ta )πn (A)πn (Ta )πn (B) .


a=1

(32)

(b) (Two-loop transverse crossing, all spins m, n ≥ 0) If Φ = χm (A) χn (B) for two distinct
−1
loops traversing v transversely via A = e3 γ1 e−1
1 and B = e4 γ2 e2 , then (30) holds and
Av Et χm (A)χn (B) = −Et Dm,n (A, B) ,


Dm,n (A, B) := 2


3
X


(33)

TrVm πm (Ta )πm (A) TrVn πn (Ta )πn (B) .


a=1

Proof. By Theorem 4.1(a) and the heat equation ∂tk Htk =
Av Pv =

3 
X

(k) 2
a=1 (Da ) Htk ,

P3


(Da(1) )2 − (Da(2) )2 + (Da(3) )2 − (Da(4) )2 Pv .

a=1
(1)

(4)

Since Da , . . . , Da commute, the exact four-face telescoping identity (Theorem 7.1) combined
with (29) gives


h

i

(1)
(4)
(3)
(3)
(2)
(Da(1) )2 − (Da(2) )2 + (Da(3) )2 − (Da(4) )2 Pv = L(1)
a (Da + Da ) + La (Da + Da ) Pv .
(1)

(3)

Integrating by parts once with the skew-adjoint vector fields La , La (noting Prest is independent
(3)
(1)
of e1 , e2 , e3 , e4 ), then applying La Φ = −La Φ from (30), yields
Av Et [Φ] = −

3 Z
X

h

E
a=1 SU(2)

(1)
(4)
(L(1)
a Φ)(Da + Da )Pv

i

⊗E
(3)
(2)
+ (L(3)
a Φ)(Da + Da )Pv Prest dµH

=−

3 Z
X
E
a=1 SU(2)

h

i

⊗E
(1)
(4)
(3)
(2)
(L(1)
a Φ) (Da + Da ) − (Da + Da ) Pv Prest dµH .

11


(1)

(4)

(3)

(2)

By the second half of the four-face telescoping identity, (Da + Da ) − (Da + Da ) =
(2)
(1)
(4)
(3)
(2)
(4)
−(Da − Da ) + (Da − Da ) = (−La + La ) on Pv . Integrating by parts a second time with
(4)
(2)
(La − La ) gives (31):
Av Et [Φ] = −

3 Z
X

⊗E
(4)
(2)
(L(1)
a Φ) (La − La )Pv Prest dµH =


E
a=1 SU(2)

3
X

h

i

(2)
(1)
Et L(4)
a − La La Φ .


a=1
(1)

(1)

(3)

For (a), A = e3 γ1 e−1
and B = e4 γ2 e−1
satisfy La A = 0, La B = −BTa , La A =
2
1
(3)
(1)
Ta A, La B = 0. By cyclicity of trace, La χn (AB) = −TrVn (πn (A)πn (B)πn (Ta )) =
(3)
(2)
(2)
−TrVn (πn (Ta )πn (AB)) = −La χn (AB), verifying (30). Next, La A = −ATa , La B = 0,
(4)
(4)
La A = 0, La B = Ta B, so
(2)
(L(4)
a − La ) −TrVn (πn (Ta )πn (A)πn (B)) = −TrVn πn (Ta )πn (A)πn (Ta )πn (B)


− TrVn πn (Ta )πn (A)πn (Ta )πn (B) ,


summing to −Cn (A, B).
(1)
For (b), A = e3 γ1 e−1
and B = e4 γ2 e−1
satisfy La χm (A) = −TrVm (πm (Ta )πm (A)) =
1
2
(3)
(1)
(3)
(2)
(4)
−La χm (A) and La B = La B = 0, verifying (30). Since La , La act only on B with
(4)
(2)
La χn (B) = +TrVn (πn (Ta )πn (B)) = −La χn (B), we obtain
(2)
(1)
(L(4)
a − La )La χm (A)χn (B) = −2 TrVm πm (Ta )πm (A) TrVn πn (Ta )πn (B) ,


summing to −Dm,n (A, B).
Remark 5.2 (Repeated faces, unbounded planar face, and normalized expectations). If some of
the four corners F1 , F2 , F3 , F4 belong to the same face F∗ of Γ (as in a nested figure-eight loop
where F2 = F4 ), we first subdivide F∗ by inserting auxiliary chords across F∗ that do not appear
in Φ, assigning positive auxiliary area shares summing to t∗ so that the four corners at v belong
to four distinct sub-faces. By the Migdal convolution invariance of Theorem 4.1(b), integrating
out the auxiliary edges recovers the original face factor Ht∗ identically without changing Et [Φ];
applying Theorem 5.1 on the subdivided graph and using the chain rule replaces Av by the
P
signed multiplicity sum 4k=1 (−1)k−1 ∂tFk (with ∂t∞ ≡ 0 for an unbounded planar face where
the heat-kernel factor is replaced by 1). For a compact surface Σg , since the partition function
P
Zg (Atot ) depends only on the total area Atot = f ∈F tf and Av (Atot ) = 1 − 1 + 1 − 1 = 0, the
exact same identities (32)–(33) hold verbatim for normalized expectations Et [Φ]/Zg (Atot )!

6

Exact All-Spin Fricke–Klein Master Formulas and the Spin-1
Closure Barrier

We now evaluate the Lie-algebraic crossing sources Cn (A, B) and Dm,n (A, B) explicitly for all
spins m, n ∈ N in terms of fundamental traces and prove the Spin-1 Closure Barrier.
Let X := χ1 (A) = Tr(A), Y := χ1 (B) = Tr(B), Z := χ1 (AB) = Tr(AB), Z− :=
χ1 (AB −1 ) = Tr(AB −1 ), and K := χ1 (ABA−1 B −1 ) = Tr(ABA−1 B −1 ). By the classical
SL2 trace identities (all formally verified over Z in Theorem 7.1):
Z + Z− = XY,

Tr(A2 B 2 ) = XY Z − X 2 − Y 2 + 2,

K = X 2 + Y 2 + Z 2 − XY Z − 2. (34)

The fundamental SU(2) Fierz completeness relations for Ta = − 2i σa (also verified over Z[i] in
Theorem 7.1) read, for all 2 × 2 complex matrices M, N :
3
X

1
1
Tr(Ta M Ta N ) = − Tr(M )Tr(N ) + Tr(M N ),
2
4
a=1
3
X

1
1
Tr(Ta M )Tr(Ta N ) = − Tr(M N ) + Tr(M )Tr(N ).
2
4
a=1
12

(35)


Theorem 6.1 (All-Spin Fricke–Klein / Chebyshev Master Crossing Identities). For all A, B ∈
SU(2) and all m, n ∈ N,
Cn (A, B) = −2cn χn (AB) +

Dm,n (A, B) =

χ1 (AB) − χ1 (AB −1 ) ′ χ1 (AB)
Un
2
2


χ1 (ABA−1 B −1 ) − 2 ′′ χ1 (AB)
+
, (36)
Un
4
2


χ1 (AB −1 ) − χ1 (AB) ′ χ1 (A)
Um
8
2


Un′


χ1 (B)
.
2


(37)

In particular,
• For n = 1 (fundamental spin- 12 ): C1 (A, B) = −χ1 (A)χ1 (B) + 12 χ1 (AB) (recovering the
classical finite-N SU(2) Makeenko–Migdal source [2, 7]).
• For n = 2 (adjoint spin-1): C2 (A, B) = −2χ2 (A)χ2 (B) + 2χ2 (AB −1 ).
• Whenever A and B commute (ABA−1 B −1 = I), the third term of (36) vanishes identically
for all n ∈ N.
Proof. Set w(ε, δ) := 12 Tr(eεTa A eδTa B), so w(0, 0) = Z/2. Since χn (M ) = Un ( 12 Tr(M )) for all
M ∈ SU(2), differentiating twice along the one-parameter subgroups eεTa and eδTa gives
TrVn πn (Ta )πn (A)πn (Ta )πn (B) =


∂2
Un w(ε, δ)
∂ε ∂δ 0,0

= Un′


Z
2


∂2w
Z
+ Un′′
∂ε ∂δ 0,0
2


∂w
∂w
.
∂ε 0,0 ∂δ 0,0

Summing a = 1, 2, 3 and multiplying by 2:
1. By the first Fierz identity (35),
2

3
X
∂2w
a=1

∂ε ∂δ 0,0

=

3
X

1
1
Tr(Ta ATa B) = − XY + Z.
2
4
a=1

2. Since ∂ε w|0,0 = 12 Tr(Ta AB) and ∂δ w|0,0 = 12 Tr(ATa B) = 12 Tr(Ta BA), the second Fierz
identity (35) with M = AB and N = BA together with Tr(ABBA) = Tr(A2 B 2 ) and (34)
yields
3
∂w
1X
1
1
1
2
=
Tr(Ta AB)Tr(Ta BA) =
− Tr(A2 B 2 ) + Z 2
∂ε 0,0 ∂δ 0,0 2 a=1
2
2
4
a=1
3
X
∂w


2X 2 + 2Y 2 + Z 2 − 2XY Z − 4
K −2 1
=
=
+
1−
8
4
2


Z
2

2 !

.

Substituting the Chebyshev differential equation (1 − w2 )Un′′ (w) = 3wUn′ (w) − 4cn Un (w) at
w = Z/2 (proved for all n ∈ N in Theorem 7.1) gives
1
Z2
1−
2
4

!

Un′′


Z
2


3
Z
= Z Un′
4
2


− 2cn χn (AB).

−
Combining the two Un′ (Z/2) coefficients gives 14 Z + 34 Z − 12 XY = 2Z−XY
= Z−Z
by (34),
2
2
proving (36).
′ (X/2) and Tr (π (T )π (B)) = 1 Tr(T B) U ′ (Y /2).
For (37), TrVm (πm (Ta )πm (A)) = 12 Tr(Ta A) Um
a
Vn n a n
n
2
Summing a = 1, 2, 3 via the second Fierz identity (35) and XY − 2Z = Z− − Z yields

1
1
1
Dm,n (A, B) =
− Z + XY
2
2
4


′
Um


X
2


13

Un′


Y
2


Z− − Z ′ X
=
Um
8
2


Un′


Y
2


.


Notice a striking structural contrast in Theorem 6.1: for n = 1 (spin- 12 ) and n = 2 (spin-1),
the commutator invariant K = χ1 (ABA−1 B −1 ) disappears from Cn (A, B) (identically for n = 1
since U1′′ = 0, and by algebraic cancellation into χ2 (AB −1 ) for n = 2), leaving pure two-loop
and reconnected single-loop characters. Does any such decomposition persist for spin j ≥ 23
(n ≥ 3)? We now prove that it fails unconditionally—even over the entire infinite-dimensional
space of C 2 functions!
Let τ : SU(2)×SU(2) → R3 be the Fricke–Klein character map τ (A, B) := (χ1 (A), χ1 (B), χ1 (AB)).
Its image is the compact semi-algebraic Fricke–Klein character body [5, 6]
ΩSU(2) := (X, Y, Z) ∈ [−2, 2]3 : X 2 + Y 2 + Z 2 − XY Z − 4 ≤ 0 ,

(38)


whose open interior int(ΩSU(2) ) is nonempty (containing the open ball around (0, 0, 0), where
X 2 + Y 2 + Z 2 − XY Z − 4 = −4 < 0; concretely A = iσ1 , B = iσ2 yields τ (A, B) = (0, 0, 0)).
Theorem 6.2 (The Spin-1 Closure Barrier / Non-Abelian Commutator Obstruction). Fix
n ∈ N. The single-loop Makeenko–Migdal crossing source Cn (A, B) admits a C 2 two-loop and
reconnection decomposition of the form
Cn (A, B) = f χ1 (A), χ1 (B) + g χ1 (AB) + h χ1 (AB −1 )


∀(A, B) ∈ SU(2) × SU(2), (39)

with f ∈ C 2 ((−2, 2)2 ) and g, h ∈ C 2 ((−2, 2)), if and only if n ∈ {0, 1, 2} (spin j ∈ {0, 12 , 1}).
More precisely, let Dann := (X∂X − Y ∂Y )∂Z on int(ΩSU(2) ). Then:
(a) Dann annihilates every C 2 function of the form f (X, Y ) + g(Z) + h(XY − Z) on int(ΩSU(2) ).
(b) For every n ∈ N and every (X, Y, Z) ∈ int(ΩSU(2) ),
Dann Cn (X, Y, Z) =

1
Z
(X 2 − Y 2 ) Un′′′
4
2


(40)

,

which vanishes identically if n ∈ {0, 1, 2} and is a nonzero polynomial of exact degree n − 3
in Z with leading term 2n(n − 1)(n − 2) (X 2 − Y 2 ) Z n−3 for every n ≥ 3.
Proof. Sufficiency for n ∈ {0, 1, 2} is explicit from Theorem 6.1: C0 = 0, C1 = −XY + 12 Z, and
C2 = −2(X 2 − 1)(Y 2 − 1) + 2((XY − Z)2 − 1).
For necessity, suppose (39) holds on SU(2) × SU(2). Since τ (SU(2) × SU(2)) = ΩSU(2) and
χ1 (AB −1 ) = XY − Z, the identity
Cn (X, Y, Z) = f (X, Y ) + g(Z) + h(XY − Z)
holds on the nonempty open set int(ΩSU(2) ) ⊂ R3 . Apply Dann = (X∂X − Y ∂Y )∂Z to the
right-hand side:
• ∂Z f (X, Y ) = 0 =⇒ Dann f = 0;
• ∂Z g(Z) = g ′ (Z) is independent of (X, Y ) =⇒ (X∂X − Y ∂Y )g ′ (Z) = 0;
• ∂Z h(XY − Z) = −h′ (XY − Z), and (X∂X − Y ∂Y )(XY − Z) = XY − Y X = 0, so by the
chain rule (X∂X − Y ∂Y )(−h′ (XY − Z)) = 0.
This proves (a). Now apply Dann to the exact polynomial (36):
Cn (X, Y, Z) = −2cn Un


Z
2


2Z − XY ′ Z
+
Un
2
2


X 2 + Y 2 + Z 2 − XY Z − 4 ′′ Z
Un
+
4
2


14


.


Notice that (X∂X − Y ∂Y ) commutes with ∂Z , annihilates 1, Z, Z 2 , XY , and XY Z, and
satisfies (X∂X − Y ∂Y )(X 2 + Y 2 ) = 2(X 2 − Y 2 ). Hence every term of Cn is killed by Dann except
1
2
2
′′
4 (X + Y )Un (Z/2), giving
1
Z
Dann Cn (X, Y, Z) = · 2(X 2 − Y 2 ) ∂Z Un′′
4
2


1
Z
= (X 2 − Y 2 ) Un′′′
4
2


.

By Theorem 7.1 (chebU_deriv3_lead_pos), for every n ≥ 3 the polynomial Un′′′ (w) has strictly
positive leading term 2n n(n − 1)(n − 2) wn−3 . Substituting w = Z/2 into (40) yields the exact
leading term
1 n −(n−3)
·2 ·2
n(n − 1)(n − 2) (X 2 − Y 2 ) Z n−3 = 2n(n − 1)(n − 2) (X 2 − Y 2 ) Z n−3 ,
4
so Un′′′ (Z/2) is not identically zero on any open interval of Z. Since int(ΩSU(2) ) contains
a nonempty open ball around (0, 0, 0) on which X 2 − Y 2 ̸≡ 0, Dann Cn ̸≡ 0 on int(ΩSU(2) ),
contradicting (a).
Remark 6.3 (Physical interpretation of the Spin-1 Barrier). In the fundamental (n = 1)
and adjoint (n = 2) representations, the Makeenko–Migdal loop equation closes within the
algebra of reconnected Wilson loops (χk (A)χk (B), χk (AB), χk (AB −1 )). Starting at spin j = 32
(n = 3), the non-abelian commutator loop χ1 (ABA−1 B −1 ) enters the crossing source irreducibly
through Un′′ (χ1 (AB)/2), measuring the failure of the two loop petals A and B to commute at
the crossing vertex. By contrast, for two distinct loops χm (A)χn (B), equation (37) shows that
the commutator trace χ1 (ABA−1 B −1 ) never appears for any (m, n) ∈ N2 .

7

Self-Contained Lean 4.36.0 and Zero-Float Verification Artifacts

To ensure full independent reproducibility directly from the AIRR.SCIENCE record (remedying
the missing-repository limitation of Version 1), this deposit bundles two self-contained verification
artifacts:
1. artifacts/SU2MigdalCrossing.lean (zero Mathlib, zero external imports, compiled under
Lean 4.36.0 with lean -DwarningAsError=true, zero sorry, zero warnings, audited with
#print axioms to depend solely on the standard Lean axioms propext, Classical.choice,
Quot.sound).
2. artifacts/verify_zero_float.py (AST-audited to contain zero native Python floats or
float() conversions; verifies Cn for n = 0, . . . , 6, Dm,n for 0 ≤ m, n ≤ 4, the annihilator
Dann Cn for n = 0, . . . , 8, and the explicit four-face Makeenko–Migdal expectations on the
four-sector wheel graph for single-loop n = 1, . . . , 5 and two-loop 1 ≤ m, n ≤ 4 in exact
SymPy rational arithmetic, plus 50-digit mpmath checks of Theorems 2.1–3.2 to < 10−38 ).
Theorem 7.1 (Machine-Checked Algebraic Core Inventory). The standalone Lean 4.36.0
module SU2MigdalCrossing.lean kernel-checks the following 13 public theorems with zero
sorry and zero warnings:
• chebU_eval_one: ∀n ∈ N, Un (1) = n + 1.
• chebU_ode_eval: ∀n ∈ N, ∀w ∈ Z, (1 − w2 )Un′′ (w) − 3wUn′ (w) + n(n + 2)Un (w) = 0.
• chebU_deriv3_zero_le2 & chebU_deriv3_lead_pos: U0′′′ = U1′′′ = U2′′′ = 0, and ∀n ≥ 3,
coeff(Un′′′ , n − 3) > 0 (exact algebraic core of Theorem 6.2).
• su2_fierz_single_loop & su2_fierz_two_loop: exact scaled Fierz identities (35) over
Gaussian integers Z[i] for all 2 × 2 matrices A, B.
15


• sl2_trace_inv_sum, sl2_trace_sq_prod, sl2_fricke_klein_commutator: exact trace
identities (34) over Z for all unit-determinant 2 × 2 matrices.
• four_face_telescoping: exact four-face divergence telescoping identities for all
d1 , d2 , d3 , d4 ∈ Z (algebraic engine of Theorem 5.1).
• master_crossing_equivalence: exact all-n equivalence between the Fierz chain-rule crossing form and the three-term Fricke–Klein master formula (36) for all n ∈ N and X, Y, w ∈ Z.
• genus_regularity_threshold: ∀g ≥ 2, ∀r ∈ N, 2r − 2g + 2 < −1 ⇐⇒ r ≤ g − 2, with
2r − 2g + 2 = 0 at r = g − 1.
• parseval_defect_mode_pos: ∀n ≥ 1, (n + 1)2 − 1 = n(n + 2) ≥ 3.

8

Discussion and Open Directions

This Version 2 establishes a complete positive-area and all-spin Makeenko–Migdal crossing
framework for SU(2) two-dimensional Yang–Mills theory, resolving every analytical, geometric,
and reproducibility gap of Version 1. Three natural extensions remain open for future work:
1. Higher-rank groups SU(N ) (N ≥ 3): The character ring of two SU(N ) matrices is no
longer generated by three traces alone; characterizing the sharp representation-theoretic
closure barrier (analogous to Theorem 6.2) for higher Young diagrams in SU(N ) is an open
problem in invariant theory and loop dynamics.
2. Comparison with discrete lattice actions: Combining Theorem 5.1 with the nonasymptotic single-plaquette comparison between Wilson, heat-kernel, and Manton actions [3]
raises the question of quantitative Makeenko–Migdal defect bounds for the Wilson cosine
action at finite lattice spacing.
3. Full analytic formalization: Formalizing the measure-theoretic Haar integration by
parts and Poisson summation of Theorems 2.1–5.1 atop Mathlib’s Bochner integral and
compact Lie-group library would unite the algebraic Lean 4.36.0 core of Theorem 7.1 with
the analytic proofs into a single end-to-end mechanized proof.

References
[1] A. Dahlqvist, Free energies and fluctuations for the unitary Brownian motion, Probab.
Theory Relat. Fields 165 (2016), 591–648 (and Integration formula for Brownian motion
on classical compact Lie groups, Ann. Inst. H. Poincaré Probab. Stat. 53 (2017)).
[2] B. K. Driver, B. C. Hall, and T. Kemp, Three proofs of the Makeenko–Migdal equation for
Yang–Mills theory on the plane, Comm. Math. Phys. 351 (2017), 741–774.
[3] L. Eriksson, Exact All-Coupling Comparison of Wilson, Heat-Kernel, and Manton Actions in 2D SU(2) Lattice Yang–Mills Theory: Riccati Sub-Casimir Scaling, Weierstrass Super-Casimir Scaling, and Unique Crossing Couplings, AIRR.SCIENCE record
ARR-2026-3A2NH636EK9JHSCH (2026).
[4] H. D. Fegan, The heat equation on a compact Lie group, Trans. Amer. Math. Soc. 246
(1978), 339–345.
[5] R. Fricke and F. Klein, Vorlesungen über die Theorie der automorphen Functionen, Vol. 1,
Teubner, Leipzig, 1897.
[6] W. M. Goldman, Trace coordinates on Fricke spaces of some simple hyperbolic surfaces, in
Handbook of Teichmüller Theory, Vol. II, EMS, 2009, pp. 611–684.
16


[7] T. Lévy, The master field on the plane, Astérisque 388 (2017) (and Two-dimensional
Markovian holonomy fields, Astérisque 329 (2010)).
[8] Yu. M. Makeenko and A. A. Migdal, Exact equation for the loop average in multicolor
QCD, Phys. Lett. B 88 (1979), 135–137.
[9] A. A. Migdal, Recursion equations in gauge field theories, Sov. Phys. JETP 42 (1975),
413–418.
[10] H. Urakawa, The heat equation on compact Lie group, Osaka J. Math. 12 (1975), 285–297.
[11] E. Witten, On quantum gauge theories in two dimensions, Comm. Math. Phys. 141 (1991),
153–209.

17
