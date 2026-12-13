# Exact All-SU(N) Haar Exponential-Coordinate Jacobian Bounds, Gribov-Free Curved-Background Faddeev-Popov Ghost Positivity at m^2=0, and Full Wilson-Haar-Ghost Coupled Kotecky-Preiss Convergence on 4D Z^4 and tilde-D4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1FSA48XWQG8Z2TST/](https://airr.science/papers/ARR-2026-1FSA48XWQG8Z2TST/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1FSA48XWQG8Z2TST/ARR-2026-1FSA48XWQG8Z2TST-v1.pdf](https://airr.science/papers/ARR-2026-1FSA48XWQG8Z2TST/ARR-2026-1FSA48XWQG8Z2TST-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1FSA48XWQG8Z2TST` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, Balaban renormalization group, Haar Jacobian, Faddeev-Popov ghost determinant, Gribov copies, D4 root lattice, Kotecky-Preiss cluster expansion, constructive quantum field theory
- **AIRR-RATING-1.4 Screening:** 6.13/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261fsa48xwqg8z2tst.v1](https://n2t.net/ark:/77985/a1arr20261fsa48xwqg8z2tst.v1)

## How to Cite

> Lluis Eriksson (2026). Exact All-SU(N) Haar Exponential-Coordinate Jacobian Bounds, Gribov-Free Curved-Background Faddeev-Popov Ghost Positivity at m^2=0, and Full Wilson-Haar-Ghost Coupled Kotecky-Preiss Convergence on 4D Z^4 and tilde-D4. AIRR.SCIENCE, ARR-2026-1FSA48XWQG8Z2TST (v1). https://airr.science/papers/ARR-2026-1FSA48XWQG8Z2TST/

```bibtex
@article{arr_2026_1fsa48xwqg8z2tst,
  author  = {Lluis Eriksson},
  title   = {{Exact All-SU(N) Haar Exponential-Coordinate Jacobian Bounds, Gribov-Free Curved-Background Faddeev-Popov Ghost Positivity at m^2=0, and Full Wilson-Haar-Ghost Coupled Kotecky-Preiss Convergence on 4D Z^4 and tilde-D4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1FSA48XWQG8Z2TST (v1)},
  url     = {https://airr.science/papers/ARR-2026-1FSA48XWQG8Z2TST/},
}
```

## Abstract

In single-step b=2 Balaban renormalization-group (RG) control of four-dimensional SU(N) lattice Yang-Mills theory around curved non-Abelian small-field backgrounds U = {U_e in SU(N)} at zero infrared mass (m^2=0) and infinite volume (|V|=infinity), previous coupled Kotecky-Preiss (KP) bounds treated only the non-Gaussian Wilson remainder V_X(a), leaving open the SU(N) Haar exponential-coordinate Jacobian J_Haar(g0 a_e) and the curved-background Faddeev-Popov (FP) gauge-fixing ghost determinant det M_FP^Lambda(U, a). We resolve both problems via three constructive theorems backed by 24 outward-rounded rows across Tables 1-3 from a strict zero-float 35-digit interval certifier, a 7-test independent verification suite, and 5 zero-axiom Lean 4.36.0 Nat combinatorial checks. First (Theorem 2.1), from the exact Weyl-denominator formula J_Haar(g0 a_e) = prod_{r<s} sinc^2(g0(mu_r - mu_s)/2) and sharp spectral spread max_{r<s}|mu_r - mu_s| <= sqrt(2)||a_e||_F, we prove unconditional non-singularity on g0 R < sqrt(2) pi, an exact positive quadratic Casimir mass shift -ln J_Haar = (N/12) g0^2 ||a_e||_F^2 + R_{Haar,>=4}, and the sharp all-SU(N) remainder bound 0 <= R_{Haar,>=4} <= N g0^4 R^4 / (720(1 - g0^2 R^2/(2 pi^2))). Second (Theorem 3.1), deriving the exact nonlinear Maurer-Cartan gauge variation G_full(U, a) and using the exact isometry sqrt(gamma_Lambda) G(U) M_{FP,0}^{-1/2}, we certify zero Gribov copies in infinite volume at m^2=0 across explicit O(1) small-field radii g0 R < r_Gribov^Lambda(theta_max) (up to 0.496553 on Z^4 and 0.391492 on tilde-D4), strictly positive real determinant with |ln det(I + K_FP)| <= 15 d_G N_blk ln(1/(1-eta_FP)), and fast curved scalar ghost WN-FRD contraction (J_sc <= 38 on Z^4, <= 46 on tilde-D4). Third (Theorem 4.1), proving right-endpoint link ownership preserves N_{0,tot} = N_{0,W} (|N_0|=11, 19; q_1=23, 90; D_{cov,1}=323, 1093; total links 192, 566), we certify full combined Wilson-Haar-Ghost multi-block KP convergence on the coupled J=1 measure dmu_{C_{loc,1}(U)} at m^2=0 across SU(2), SU(3), and SU(4).

## Full Text

AIRR.SCIENCE · ARR-2026-1FSA48XWQG8Z2TST v1 [Mathematical Physics] 6 Dec 2026

Exact All-SU(N ) Haar Exponential-Coordinate Jacobian
Bounds, Gribov-Free Curved-Background
Faddeev–Popov Ghost Positivity at m2 = 0, and Full
Wilson–Haar–Ghost Coupled Kotecký–Preiss
Convergence on 4D Z4 and D̃4
Lluís Eriksson∗
December 6, 2026

Abstract
In single-step b = 2 Bałaban renormalization-group (RG) control of four-dimensional SU(N )
lattice Yang–Mills theory around curved non-Abelian small-field backgrounds U = {Ue ∈ SU(N )}
at zero infrared mass (m2 = 0) and infinite volume (|V | = ∞), previous coupled Kotecký–Preiss
(KP) bounds [7] treated only the non-Gaussian Wilson remainder VX (a), leaving open the two
non-Abelian measure factors essential to the path integral: (i) the SU(N ) Haar exponentialcoordinate Jacobian JHaar (g0 ae ); and (ii) the curved-background Faddeev–Popov (FP) gaugeΛ
fixing ghost determinant det MFP
(U, a) and its potential Gribov copies at m2 = 0. We resolve
both problems via three constructive theorems, verified across 24 outward-rounded rows in
Tables 1–3 by a strict zero-float 35-digit interval certifier, a 7-test independent verification
suite (including live SU(2)–SU(5) Haar, Maurer–Cartan, and curved FP operator checks),
and 5 zero-axiom Lean 4.36.0 Nat combinatorial checks. First (Theorem 2.1), from the exact
Q
Weyl-denominator formula JHaar (g0 ae ) = 1≤r<s≤N sinc2 ( g0 (µr2−µs ) ) and sharp spectral spread
√
√
maxr<s |µr − µs | ≤ 2∥ae ∥F , we prove unconditional non-singularity JHaar > 0 on g0 R < 2π,
N 2
an exact positive quadratic Casimir mass shift − ln JHaar (g0 ae ) = 12
g0 ∥ae ∥2F + RHaar,≥4 (g0 ae ),
N g 4 R4

and the sharp all-SU(N ) remainder bound 0 ≤ RHaar,≥4 (g0 ae ) ≤ 720(1−g2 0R2 /(2π2 )) (Table 1).
0
Second (Theorem 3.1), deriving the exact nonlinear Maurer–Cartan gauge variation Gfull (U, a)
√
−1/2
and exploiting the exact isometry γΛ G(U )MFP,0 , we prove that the curved hard-blocked FP
Λ
Λ
Λ
operator MFP
(U, a) = MFP,0
(U ) + δMFP
(U, a) on Hsc,0 (U ) = ker QΛ
sc (U ) satisfies ∥KFP (a)∥op ≤
cΛ

Λ
ηFP
(θmax ; g0 R) := √ Λ FP

λsc (θmax )

ψ( g√0 R
), certifying zero Gribov copies in infinite volume (|V | =
2

∞, all N ≥ 2, m2 = 0) across explicit O(1) small-field radii g0 R < rΛ
Gribov (θmax ) (up to
0.496553 on Z4 and 0.391492 on D̃4 ), real strictly positive determinant with | ln det(I + KFP )| ≤
15dG Nblk ln( 1−η1 FP ), and fast curved scalar ghost WN-FRD contraction (Jsc ≤ 38 on Z4 , ≤ 46
on D̃4 for 10−3 relative spectral error; Table 2). Third (Theorem 4.1), proving that adding the
block-localized Haar and FP ghost supports preserves the exact coarse-block neighborhoods
(N0,tot = N0,W , |N0 | = 11 on Z4 , 19 on D̃4 ; total links 192 vs. 566; q1 = 23, Dcov,1 = 323 vs.
q1 = 90, Dcov,1 = 1093), we certify full combined Wilson–Haar–Ghost multi-block KP convergence
on the off-block coupled measure dµCloc,1 (U ) at m2 = 0 across SU(2), SU(3), and SU(4) (Table 3).

1

Introduction

In Bałaban’s constructive renormalization-group (RG) framework for four-dimensional SU(N ) lattice
Yang–Mills theory [1, 2, 3, 5, 11], expanding the compact-group link variables Ue (a) = Ue eig0 ae
(ae ∈ su(N )) around a curved non-Abelian small-field background U under a b = 2 blocking
∗

Independent Researcher, Östersund, Sweden. Record ARR-2026-1FSA48XWQG8Z2TST (airr.science).

1


constraint introduces two non-Gaussian measure factors beyond the Wilson plaquette remainder
Q
VX (a): the SU(N ) Haar exponential-coordinate Jacobian e JHaar (g0 ae ) and the Faddeev–Popov [8]
Λ (U, a), which in non-Abelian theories faces
background-field gauge-fixing determinant det MFP
potential zero-eigenvalue Gribov copies [10] especially at zero infrared mass (m2 = 0).
In our companion paper [7], we established unconditional infinite-volume (|V | = ∞, all N ≥ 2,
all κ ∈ [10, ∞]) curved non-Abelian Bochner–Weitzenböck positivity on both 4D Z4 (θmax ≤ 0.06)
and the unit-volume D4 root lattice D̃4 = 2−1/4 D4 [4] (θmax ≤ 0.010), constructed an explicit
positive-semidefinite White-Noise Finite-Range Decomposition (WN-FRD) of the hard-blocking
m2 = 0 covariance CΛ (U ; ∞), and proved coupled J = 1 multi-block Kotecký–Preiss [12] convergence
for the Wilson remainder VX (a) alone. Three natural questions remained open:
1. All-SU(N ) Haar Jacobian bounds: What exact, closed-form, sharp all-SU(N ) nonsingularity and log-expansion bounds control − ln JHaar (g0 ae ) on the small-field ball ΩR :=
{∥ae ∥F ≤ R}?
2. Gribov-free curved Faddeev–Popov positivity at m2 = 0: Under b = 2 hard blocking at
m2 = 0 in infinite volume (|V | = ∞) around an arbitrary curved non-Abelian background U
Λ
(supp θ(Up ) ≤ θmax ), for what explicit radius g0 R < rGribov
(θmax ) is the full nonlinear Faddeev–
Λ
Popov operator MFP (U, a) unconditionally invertible with strictly positive real determinant
(zero Gribov copies)?
3. Combined Wilson–Haar–Ghost coupled KP convergence: How do the Haar Jacobian
and block-localized Faddeev–Popov ghost determinant enter the coupled J = 1 Finner–Chernoff
KP thresholds on dµCloc,1 (U ) at m2 = 0, and do they enlarge the coarse-block overlap graph
Gcov,1 ?
Scope. Theorems 2.1 and 3.1 hold unconditionally for every arbitrary non-uniform, non-Abelian
SU(N ) configuration U with supp θ(Up ) ≤ θmax (zero translation invariance, zero classical EOM
assumption), establishing global infinite-volume non-singularity of JHaar (g0 ae ) and global infiniteΛ (U, a). Theorem 4.1
volume Gribov-free invertibility of the full curved Faddeev–Popov operator MFP
certifies multi-block KP convergence at m2 = 0 around any Bałaban constrained small-field minimizer
U = U∗ (V ) on the off-block coupled J = 1 measure dµCloc,1 (U ) for the combined Wilson remainder
Q
+ exact Haar Jacobian + block-localized Faddeev–Popov determinant X det(I15dG + KFP,X (a)).
Off-block ghost determinant loops, nonlinear QΛ constraint Jacobians, uniform-in-J (J = ∞)
multi-scale RG flows, and continuum limits remain open for subsequent work.

Exact All-SU(N ) Haar Exponential-Coordinate Jacobian Bounds

2

G
Following [7], write each fluctuation variable as ae = dα=1
ae,α T α ∈ su(N ) (dG = N 2 − 1, HerP G 2
mitian generators Tr(T α T β ) = 12 δ αβ ), so ∥ae ∥2F = Tr(a2e ) = 12 dα=1
ae,α , with real coordinate
P
P
Λ (U ) =
inner product ⟨a, b⟩coord := e,α ae,α be,α = 2 e Tr(ae be ) = 2⟨a, b⟩F and Wilson action SW
√
Λ
P
4
cnorm
Z
D̃4
ig0 ae ,
p∈PΛ Re Tr(IN − Up ) (cnorm = 2, cnorm = 3 2). Under right-multiplication Ue (a) = Ue e
g2

P

0

left-invariance of Haar measure dUe on SU(N ) gives dUe = const · JHaar (g0 ae )
JHaar (g0 ae ) is the Jacobian determinant of exp : su(N ) → SU(N ) at ig0 ae .

QdG

α=1 dae,α , where

Theorem 2.1 (All-SU(N ) Weyl-Denominator Haar Jacobian, Positive Casimir Mass Shift, and
Sharp Remainder Bound). Let N ≥ 2, g0 > 0, R > 0, and let ae ∈ su(N ) satisfy ∥ae ∥F ≤ R with
P
PN
2
2
real eigenvalues µ1 , . . . , µN ( N
r=1 µr = 0,
r=1 µr = ∥ae ∥F ).
1. Exact Weyl-denominator formula and sharp injectivity radius.
JHaar (g0 ae ) = det

su(N )

I − e−ig0 adae
ig0 adae

!

=

Y
1≤r<s≤N

2

sinc

2


g0 (µr − µs )
,
2


sinc(x) :=

sin x
.
x
(1)


√
√
Moreover, max1≤r<s≤N |µr − µs | ≤ 2 ∥ae ∥F ≤ 2R √
(sharp√ for every N ≥ 2). Hence
JHaar (g0 ae ) > 0 unconditionally on ΩR whenever g0 R < 2π ( 2π > 4.442882).
2. Exact positive
√ quadratic Casimir mass shift and sharp quartic remainder. For
every g0 R < 2π,
− ln JHaar (g0 ae ) =

N 2
g ∥ae ∥2F + RHaar,≥4 (g0 ae ),
12 0

(2)

N g2 P

N 2
G
where the leading term + 12
g0 ∥ae ∥2F = + 240 dα=1
a2e,α ≥ 0 is a strictly positive mass shift,
and the remainder obeys the sharp all-SU(N ) enclosure

0 ≤ RHaar,≥4 (g0 ae ) ≤
0 ≤ − ln JHaar (g0 ae ) ≤

N g04 R4

g 2 R2 

0
720 1 − 2π
2

,

N g04 R4
N g02 R2
.
+
g 2 R2 
12
720 1 − 0

(3)

2π 2

All 8 rows of Table 1 hold unconditionally in 35-digit zero-float interval arithmetic.
−ig ada

Proof. Part 1. The differential of exp at ig0 ae is d expig0 ae (X) = eig0 ae I−eig0 ad0 a e (X). In an
e
eigenbasis of ae , the eigenvalues of adae on su(N ) ⊗ C are 0 (multiplicity N − 1, contributing factor 1)
−iθ
+iθ
2−2 cos θ
and ±(µr −µs ) for 1 ≤ r < s ≤ N . Pairing opposite roots gives 1−eiθ · 1−e
= sinc2 (θ/2)
−iθ =
θ2
P
2
2
with θ = g0 (µr − µs ), proving (1). For any r < s, (µr − µs )2 ≤ 2(µ2r + µ2s ) ≤ 2 N
e ∥F
k=1 µk = 2∥a
√
√
√
(equality for µ = (R/ 2, −R/ 2, 0, . . . , 0)), so |xrs | := g0 |µr2−µs | ≤ g√0 R
< π whenever g0 R < 2π,
2
ensuring sinc(xrs ) > 0.
Q
Part 2. For |x| < π, Euler’s infinite product sinc(x) = ∞
(1 − x2 /(k 2 π 2 )) yields the convergent
P
P∞ ζ(2m) 2m
P k=1
P
positive series −2 ln sinc(x) = 2 m=1 m π2m x . Since 1≤r<s≤N (µr −µs )2 = N r µ2r −( r µr )2 =
N g2

N g2

N ∥ae ∥2F , we have r<s x2rs = 4 0 ∥ae ∥2F . Using 2ζ(2)
= 13 yields the exact m = 1 term 13 · 4 0 ∥ae ∥2F =
π2
4
ζ(2m)
N 2
2
is strictly decreasing in m, so 2ζ(2m)
≤ ζ(4) = π90 , while
12 g0 ∥ae ∥F , proving (2). For m ≥ 2,
m
m
P

g02 R2 m−1 P
g02 R2 m−1 N g02 R2
2m
2
.
r<s xrs ≤ ( 2 )
r<s xrs ≤ ( 2 )
4
g02 R2
< 1 yields
2π 2

P

Summing the geometric series with ratio

∞
g02 R2
1 N g02 R2 g02 R2 X
0 ≤ RHaar,≥4 (g0 ae ) ≤
·
·
90
4
2 k=0 2π 2

!k

=

N g04 R4

g 2 R2 

0
720 1 − 2π
2

,

proving (3) and Table 1.

3

Gribov-Free Curved-Background Faddeev–Popov Ghost Positivity at m2 = 0

Let U = {Ue ∈ SU(N )} satisfy the gauge-invariant curved small-field bound supp∈PΛ θ(Up ) ≤ θmax <
π
4
2 on Λ ∈ {Z , D̃4 } (coordination number zZ4 = 8, zD̃4 = 24; physical Laplacian normalization
1
γZ4 = 1, γD̃4 = 3√
). Let QΛ
sc (U ) be the b = 2 scalar block-averaging map parallel-transporting
2
each 16-site block (24 hypercube on Z4 ; 16-site Voronoi cell on D̃4 ) along its spanning tree
L
TΛ [7], and let Πsc,0 (U ) = X∈BΛ Πsc,0,X (U ) be the block-diagonal orthogonal projection onto
Hsc,0 (U ) := ker QΛ
sc (U ) (15dG real scalar fluctuation modes per coarse block).
Theorem 3.1 (Exact Maurer–Cartan Ghost Perturbation, Zero Gribov Copies at m2 = 0, and
Curved Scalar Ghost WN-FRD). Let U satisfy supp∈PΛ θ(Up ) ≤ θmax (θmax ≤ 0.06 on Z4 , θmax ≤
4
0.010 on D̃4 ), with curved background scalar Neumann floor λZsc (θmax ) = 2−2λmax (Wcube ) sin θmax >
2λmax√
(Wvor )
4
0 (λmax (Wcube ) = 4.982204) and λD̃
sin θmax > 0 (λvor (0; 10) =
sc (θmax ) = λvor (0; 10) −
3 2

0.874467, λmax (Wvor ) = 11.350331).

3


Table 1:
Certified Table 1 (8 rows, 35-digit zero-float arithmetic, verbatim from
ym236_certified.json): exact all-SU(N ) Haar exponential-coordinate Jacobian bounds on
N 2 2
g0 R , sharp quar∥ae ∥F ≤ R (Theorem 2.1), showing positive quadratic Casimir mass shift 12
tic remainder ceiling R√
,
total
single-link
log-Jacobian
ceiling
−
ln
J
Haar,≥4
Haar , and sharp Weyl
non-singularity margin 2π − g0 R > 0.
Row

N 2 2
g R
12 0

Group & Small-Field Radius

RHaar,≥4
−6

− ln JHaar

√

2π − g0 R

1
2
3
4

SU(2), g0 R = 0.20
SU(3), g0 R = 0.20
SU(4), g0 R = 0.20
SU(5), g0 R = 0.20

0.006667
0.010001
0.013334
0.016667

4.454 × 10
6.681 × 10−6
8.907 × 10−6
1.114 × 10−5

0.006672
0.010007
0.013343
0.016678

4.242882
4.242882
4.242882
4.242882

5
6
7
8

SU(3), g0 R = 0.10
SU(3), g0 R = 0.50
SU(3), g0 R = 1.00
SU(3), g0 R = 2.00

0.002501
0.062500
0.250000
1.000000

4.169 × 10−7
2.638 × 10−4
4.390 × 10−3
8.361 × 10−2

0.002501
0.062764
0.254390
1.083610

4.342882
3.942882
3.442882
2.442882

1. Exact nonlinear Maurer–Cartan gauge variation and isometry-sharpened FP
norm bound. Under g(x; t) = eitω(x) , the exact infinitesimal gauge variation of ae in Ue eig0 ae
is δae = g10 (Gfull (U, a)ω)e with


Gfull (U, a) ω e = Φ(ig0 adae ) e−ig0 adae Ad(Ue∗ )ω(x) − ω(x + r) ,


Φ(z) :=

z
, (4)
1 − e−z

√
defined on all a ∈ ΩR with g0 R < 2π. Define the curved hard-blocked Faddeev–Popov
Λ (U, a) := γ Π
∗
Λ
Λ
operator MFP
Λ sc,0 (U )G(U ) Gfull (U, a)Πsc,0 (U ) = MFP,0 (U ) + δMFP (U, a) and its
−1/2

−1/2

Λ (U, a) M
symmetrized relative perturbation KFP (a) := MFP,0 δMFP
FP,0 . Then unconditionally
in every finite or infinite volume (|V | ≤ ∞) and for every N ≥ 2:

KFP (a) op ≤

cΛ
FP

g0 R
ψ √
,
2
λΛ
sc (θmax )

Λ
ηFP
(θmax ; g0 R) := q


ψ(x) :=

q

x2 + (1 − x cot x)2 ,
(5)

√
4
7/4 .
4
2γΛ zΛ takes the exact values cZFP = 4 and cD̃
where cΛ
FP :=
FP = 2

2. Unconditional Gribov-free invertibility and non-Hermitian log-determinant bound
Λ
Λ
at m2 = 0. Whenever g0 R < rΛ
Gribov (θmax ) (so ηFP (θmax ; g0 R) < 1; Table 2), MFP (U, a)
Λ (U, a)ω⟩
is strictly accretive and boundedly invertible on Hsc,0 (U ) (Re⟨ω, MFP
coord ≥ (1 −
Λ
Λ
2
2
ηFP )λsc ∥ω∥2 > 0, zero Gribov copies in infinite volume at m = 0). In any finite volume of
−1
Λ (U, a)) = det(I + K (a)) is strictly positive real and obeys
Nblk coarse blocks, det(MFP,0
MFP
FP

1
1
−1
Λ
ln det MFP,0
MFP
(U, a) ≤ 15dG ln
,
Λ
Nblk
1 − ηFP (θmax ; g0 R)
!

(6)

and the exact same bound holds per block X for the block-localized FP operator MFP,X (U, a) :=
γΛ Πsc,0,X G∗ Gfull Πsc,0,X , yielding |VFP,X (a)| := | ln det(I15dG + KFP,X (a))| ≤ 15dG ln( 1−η1 Λ ).
FP

3. Curved scalar ghost WN-FRD. For every curved background U , the background ghost
Λ (U ) ⪯
operator obeys the exact curvature-independent local sum-of-squares upper bound MFP,0
√
D̃4
Z4
ΛΛ
sc,ub IHsc,0 with Λsc,ub = 16 and Λsc,ub = 8 2, yielding an explicit PSD WN-FRD Csc (U ) =
(j)

(j)

∞
Λ (U )−1 =
Λ
Λ
Λ
MFP,0
j=0 (Csc,even +Csc,odd ) with contraction ρ̃sc = 1−λsc /Λsc,ub < 1 and truncation
2Jsc ≤ 10−3 for J ≤ 38 (Z4 ) and J ≤ 46 (D̃ ) (Table 2).
error ≤ (ρ̃Λ
sc
sc
4
sc )

P

2

Proof. Part 1. Differentiating Ue−1 eitω(x) Ue eig0 ae e−itω(x+r) = eig0 (ae +tδae +O(t )) at t = 0 and left−ig ada
multiplying by e−ig0 ae yields I−eig0 ad0 a e (ig0 δae ) = i(e−ig0 adae Ad(Ue∗ )ω(x) − ω(x + r)). Multiplying
e

4


Table 2:
Certified Table 2 (8 rows, 35-digit zero-float arithmetic, verbatim from
ym236_certified.json): curved non-Abelian hard-blocked Faddeev–Popov ghost floor λΛ
sc , exΛ
Λ
act Gribov-free small-field radius rGribov (θmax ) guaranteeing ηFP < 1 in infinite volume at
Λ
m2 = 0 (∀N ≥ 2), scalar ghost WN-FRD contraction ρ̃sc , and minimal truncation order Jsc
2Jsc ≤ 10−3 .
for (ρ̃Λ
sc )
Row

Lattice & Curved Band

λΛ
sc

rΛ
Gribov (θmax )

ρ̃sc

Λ

Jsc (10−3 )

1
2
3
4

Z4 , θmax ≤ 0.00
Z4 , θmax ≤ 0.02
Z4 , θmax ≤ 0.04
Z4 , θmax ≤ 0.06

2.000000
1.800725
1.601530
1.402494

0.496553
0.471490
0.444953
0.416673

0.875000
0.887455
0.899905
0.912345

26
29
33
38

5
6
7
8

D̃4 , θmax ≤ 0.000
D̃4 , θmax ≤ 0.002
D̃4 , θmax ≤ 0.006
D̃4 , θmax ≤ 0.010

0.874467
0.863766
0.842364
0.820962

0.391492
0.389109
0.384299
0.379425

0.922708
0.923654
0.925545
0.927437

43
44
45
46

√
by Φ(ig0 adae ) (invertible because ∥g0 adae ∥op ≤ 2g0 R < 2π) gives (4). Writing δG(U, a) :=
Gfull (U, a) − G(U ), we have (δG ω)e = Ψ− (ig0 adae ) Ad(Ue∗ )ω(x) − Ψ+ (ig0 adae )ω(x + r), where
y/2
g√
0R
Ψ± (iy) = ± iy
=: xmax < π and both x and
2 + ( tan(y/2) − 1) for real y ∈ (−2π, 2π). Since |y|/2 ≤
2
ζ(2m) 2m
1 − x cot x = 2 ∞
are nonnegative and strictly increasing on [0, π), ∥Ψ± (ig0 adae )∥op ≤
m=1 π 2m x
ψ(xmax ). Therefore, for every ω ∈ ℓ2 (V ; RdG ),

P

∥δG ω∥22 ≤

2 ψ(xmax )2 ∥ω(x)∥22 + ∥ω(x + r)∥22 = 2zΛ ψ(xmax )2 ∥ω∥22 ,

X


e=(x,r)

√

√
√
−1/2
−1/2
2zΛ ψ(xmax ). Factoring KFP (a) = ( γΛ G(U )MFP,0 )∗ ( γΛ δG(U, a)MFP,0 ), the
√
√
−1/2
−1/2
−1/2
−1/2
left factor satisfies ( γΛ GMFP,0 )∗ ( γΛ GMFP,0 ) = MFP,0 MFP,0 MFP,0 = IHsc,0 and hence is an
so ∥δG∥op ≤

−1/2

−1/2 , submultiplicativity immediately
exact isometry (operator norm 1). Because ∥MFP,0 ∥op ≤ (λΛ
sc )
gives (5).
Λ < 1, I + K (a) is boundedly invertible via its convergent Neumann
Part 2. When ηFP
FP
1/2
1/2
Λ (U, a)ω⟩
Λ )λΛ ∥ω∥2 >
series, and Re⟨ω, MFP
=
⟨MFP,0 ω, (I + Re KFP )MFP,0 ω⟩coord ≥ (1 − ηFP
coord
sc
2
0. In finite volume (d = 15dG Nblk ), every eigenvalue µk of the real matrix KFP (a) satisfies
Λ < 1, so 1 + µ lies in the open disk {|w − 1| ≤ η Λ } ⊂ {Re w > 0}.
|µk | ≤ ∥KFP (a)∥op ≤ ηFP
k
FP
Because non-real eigenvalues occur in complex-conjugate pairs, t 7→ det(I + tKFP (a)) is strictly
P
positive real on [0, 1] and ln det(I + KFP (a)) = dk=1 ln(1 + µk ) holds with zero 2πi winding

ambiguity. Bounding | ln(1 + µk )| = |

P∞

n=1

Λ )n
P
(ηFP
(−1)n−1 n
µk | ≤ ∞
= ln( 1−η1 Λ
n=1
n
n

FP

) and summing

over k = 1, . . . , d proves (6). For each individual block X, Dirichlet restriction obeys MFP,0,X =
Λ
Πsc,0,X MFP,0 Πsc,0,X ⪰ λΛ
sc I15dG , so the identical isometry factorization yields ∥KFP,X (a)∥op ≤ ηFP
1
and |VFP,X (a)| ≤ 15dG ln( 1−ηΛ ).
FP

Part 3. Each covariant scalar edge Laplacian obeys Le (U ) ⪯ 21e , so summing over the√zΛ
48
Λ (U ) ⪯ (2γ z )I
incident edges per site gives MFP,0
Λ Λ Hsc,0 with 2γZ4 zZ4 = 16 and 2γD̃4 zD̃4 = 3√2 = 8 2,
independent of U . Applying Theorem 3.1 of [7] gives the PSD WN-FRD and Table 2.

4

Full Wilson–Haar–Ghost Coupled Kotecký–Preiss Convergence
at m2 = 0

Around any Bałaban constrained small-field minimizer U = U∗ (V ) (supp θ(Up ) ≤ θmax , where the
Λ vanishes identically on H (U ) = ker Q (U )), define for each coarse block
first variation of SW
0
Λ
X ∈ BΛ the combined single-step non-Gaussian effective action
WX (a) := VX (a) + HHaar,X (a) + VFP,X (a),
5

(7)


where VX (a) = p∈P(X) Rp,≥3 (g0 a) is the Wilson plaquette remainder (96 squares on Z4 , 512
P
triangles on D̃4 ), HHaar,X (a) := − e∈Eown (X) ln JHaar (g0 ae ) sums over the nΛ
own links owned by
P

4

4
block X (nZown = 64, nD̃
own = 192 under right-endpoint ownership), and VFP,X (a) := − ln det(I15dG +
KFP,X (a)) is the block-localized Faddeev–Popov ghost action. Set f˜X (a) := χ̃R,X (a) e−WX (a) − 1,
Q
where χ̃R,X (a) = e∈Etot (X) 1{∥ae ∥F ≤R} enforces ∥ae ∥F ≤ R on all links touched by WX (a).

Theorem 4.1 (Overlap Preservation and Full Wilson–Haar–Ghost Coupled Multi-Block KP
Convergence at m2 = 0). Under right-endpoint link ownership and the off-block coupled J = 1
WN-FRD gauge measure dµCloc,1 (U ) supported on H0 (U ) [7]:
1. Exact coarse-block neighborhood preservation. Let Etot (X) = EW (X) ∪ Eown (X) ∪
EFP (X) be the union of links appearing in WX (a), and let N0,tot (X) ⊂ BΛ be the set of coarse
blocks owning links in Etot (X). Exhaustive integer enumeration proves
4

• on 4D Z4 : |EFP (0)| = 96, nZlnk,tot = |Etot (0)| = 192 (160 + 32 incoming links owned by
Z4 (0) = N Z4 (0) (|N | = 11), preserving q Z4 = 23 and D Z4
block 0), and N0,tot
0
1
cov,1 = 323
0,W
4
Z
(5Dcov,1 − 4 = 1611) identically;
4
• on 4D D̃4 : |EFP (0)| = 322, nD̃
lnk,tot = |Etot (0)| = 566 (463 + 103 incoming links owned by

D̃4
D̃4
D̃4
block 0), and N0,tot
(0) = N0,W
(0) (|N0 | = 19), preserving q1D̃4 = 90 and Dcov,1
= 1093
D̃4
(5Dcov,1
− 4 = 5461) identically.

2. Combined small-field action bound and Finner–Chernoff KP convergence. On
ΩR,X = {∥ae ∥F ≤ R ∀e ∈ Etot (X)} with g0 R < rΛ
Gribov (θmax ), Theorems 2.1 and 3.1 together
with the all-SU(N ) Wilson remainder bound [6, 7] give
sup |WX (a)| ≤

a∈ΩR,X

1
Λ
1 − ηFP

W X (g0 , R) := MVΛ (N )g0 R3 + 15dG ln

!





N g04 R4
N g02 R2
,

+
+ nΛ
own
g02 R2 
12
720 1 −

(8)

2π 2

√ p
p
4
with MVZ (N ) = 2048 (N − 1)/N and MVD̃4 (N ) = 6912 2 (N − 1)/N . Setting u :=
2
2λΛ
∞ R /dG and


1−u dG /2
ζfull := eW X − 1 + nΛ
)
lnk,tot (ue


1/q1Λ

(9)

,

for every 0 < g0 ≤ g Λ
(θ ; N ) certified in Table 3 (Rows 1–8) we have ζfull ≤ e(5DΛ1
KP,full max

cov,1 −4)

,

so the full multi-block Kotecký–Preiss condition Γ̸∼γ0 |ECloc,1 [ X∈Γ f˜X ]|e|Γ| ≤ |γ0 | holds
Λ < 10−9 (Z4 )
unconditionally at m2 = 0 across all polymer sizes |Γ| ≥ 1 on dµCloc,1 (U ) with ηFP
and < 10−11 (D̃4 ).
P

Q

Proof. Part 1. Under right-endpoint ownership, every link in Eown (0) belongs to block 0 ∈ N0,W (0).
Every link touching a site x in block 0 is either outgoing (x, r) (already an edge of a plaquette
owned by x ∈ block 0, hence in EW (0)) or incoming (x − r, r), whose right endpoint is x ∈ block 0
and which is therefore owned by block 0 ∈ N0,W (0)! Consequently N0,tot (0) = N0,W (0) identically
Λ
on both Z4 and D̃4 , so the J = 1 white-noise overlap multiplicities q1Λ and polymer degrees Dcov,1
4
of [7] are completely unchanged, while exhaustive link enumeration gives |Etot (0)| = 192 (Z ) and
566 (D̃4 ).
Part 2. Combining Theorem 2.1, Theorem 3.1, and |VX (a)| ≤ MVΛ (N )g0 R3 yields (8). Since
−1
dµCloc,1 (U ) is coordinate-normalized on H0 (U ) with Cloc,1 (U ) ⪯ λΛ
∞ (θmax ) IH0 , every link satisfies
2
2
1−u )dG /2 (u = 2λΛ R2 /d > 1). Applying
2λΛ
G
∞ ∥ae ∥F ⪯st χdG and hence PCloc,1 (∥ae ∥F > R) ≤ (ue
∞
Finner’s generalized Hölder inequality [9] on the exact J = 1 white-noise product space (without
6


Table 3:
Certified Table 3 (8 rows, 35-digit zero-float arithmetic, verbatim from
ym236_certified.json): full combined Wilson + Haar Jacobian + block-localized Faddeev–Popov
ghost multi-block KP convergence on coupled dµCloc,1 (U ) at m2 = 0, showing Finner–Chernoff cutoff
R∗ , combined Jacobian+ghost per-block budget H Haar,X + V FP,X at g KP,full , Gribov-free ratio
η FP ≪ 1, and certified coupling threshold g Λ
(θ ; N ) > 0.
KP,full max
Row Lattice, Curved Band & Group

R∗

H Haar,X + V FP,X

η FP

(θmax ; N )
gΛ
KP,full

1
2
3
4
5

Z4 , θmax ≤ 0.02, SU(2)
Z4 , θmax ≤ 0.02, SU(3)
Z4 , θmax ≤ 0.02, SU(4)
Z4 , θmax ≤ 0.04, SU(3)
Z4 , θmax ≤ 0.06, SU(3)

13.1671
13.8109
14.4243
17.2891
25.4462

4.312 × 10−8
9.047 × 10−8
1.466 × 10−7
6.123 × 10−8
3.022 × 10−8

9.582 × 10−10
7.539 × 10−10
6.513 × 10−10
5.103 × 10−10
2.518 × 10−10

3.452 × 10−11
2.589 × 10−11
2.142 × 10−11
1.320 × 10−11
4.142 × 10−12

6
7
8

D̃4 , θmax ≤ 0.002, SU(2)
D̃4 , θmax ≤ 0.002, SU(3)
D̃4 , θmax ≤ 0.006, SU(3)

37.6781
38.5975
49.6507

3.953 × 10−10
8.699 × 10−10
5.324 × 10−10

8.785 × 10−12
7.250 × 10−12
4.437 × 10−12

9.110 × 10−14
7.339 × 10−14
3.447 × 10−14

(a) Gribov-Free Radius (Table 2)

(b) Ghost WN-FRD Order (Table 2)
Ghost WN-FRD Jsc (10−3 )

2
rΛ
Gribov (θmax ) (|V | = ∞, m = 0)

4D Z4 (Table 2, Rows 1–4)

0.5

50

43

40

0.4

4D D̃4 (θmax ≤ 0.010)

30

0.3

44

46

38
26

29

20

0.2
zero Gribov copies: det MFP > 0

0.1
0
0

0.02

0.04

0.06

10

θmax

0

Z40 Z4.02 Z4.06

D0 D.002 D.01

Band

Figure 1: Visual synthesis of certified results. (a) Unconditional infinite-volume (|V | = ∞, m2 = 0,
4
all N ≥ 2) Gribov-free small-field radii rΛ
Gribov (θmax ) on curved 4D Z and 4D D̃4 (Table 2),
Λ
guaranteeing det MFP (U, a) > 0. (b) Certified curved scalar ghost WN-FRD truncation order Jsc
achieving 10−3 relative spectral error across curved Z4 and D̃4 backgrounds (Table 2).
Λ
differentiating χ̃R,X ) and Dyck-path spanning-tree enumeration ((4(Dcov,1
− 1))n−1 connected

polymers of size n containing a fixed block) yields
Certifying in 35-digit mpmath.iv proves Table 3.

5

P

Γ̸∼γ0 |zfull (Γ)|e

Λ
eDcov,1
ζfull
|Γ| ≤ |γ |
0 1−4e(DΛ −1)ζ
cov,1

full

≤ |γ0 |.

Independent Verification, Zero-Float Certification, and Lean 4
Checks

All quantitative and algebraic claims in Theorems 2.1–4.1 are verified by three independent reproducible layers:
1. Zero-float 35-digit interval certifier (src/certify_ym236.py). AST-audited to contain
zero IEEE-754 floating-point literals, zero float() calls, and no numpy, scipy, or math imports
(with strict outward rounding and both exponent guards in fmt_sci_dn/fmt_sci_up). Certifies all 24 rows of Tables 1–3 into artifacts/ym236_certified.json (CERTIFIED_YM236_OK,
rows=24): exact Haar mass shifts and quartic remainders; 16 × 16 real interval Cholesky
Λ
for λΛ
sc , interval binary search for r Gribov via exact ψ(x) enclosure, and curved scalar ghost
WN-FRD orders Jsc ; and full combined Wilson–Haar–Ghost coupled J = 1 KP convergence
thresholds.
7


2. Independent pytest verification suite (tests/test_ym236.py, 7/7 passing). Independently verifies: (i) strict zero-float AST audit; (ii) 24-row JSON schema and monotonicity;
(iii) live SU(2)–SU(5) adjoint-exponential Haar Jacobian vs. Weyl product (< 10−13 ) and
sharp 1/720 remainder enclosure; (iv) live SU(3) nonlinear Maurer–Cartan Gfull (U, a) finitedifference match (< 10−8 ) and live curved SU(2) blocked FP ghost operator MFP (U, a)
checking ∥KFP ∥op ≤ ηFP , det(I + KFP ) > 0, and non-Hermitian log-det bound; (v) live
4
curved SU(2) 4D Z4 34 torus verification of ΛZsc,ub = 16 and live curved 2D scalar WN-FRD
2J ) (< 10−13 ); (vi) independent geometric re-enumeration of comidentity Csc,J = Csc (I − K̃sc
bined Wilson–Haar–Ghost link supports (192 on Z4 , 566 on D̃4 ) and N0,tot = N0,W ; and
(vii) independent full multi-block KP verification across all 8 rows of Table 3.
3. Zero-axiom Lean 4.36.0 combinatorial checks (lean/Core.lean). Five standalone Nat
decide lemmas compiled under -DwarningAsError=true and checked via #print axioms
(does not depend on any axioms), verifying the underlying integer and combinatorial identities (not formalizing Lie groups, Hilbert-space operators, determinants, or Gaussian measures):
• ym236_haar_casimir_and_remainder_denominators,
• ym236_fp_ghost_coordination_and_block_modes,
• ym236_combined_link_supports,
• ym236_wnfrd_overlap_preservation,
• ym236_sun_dimensions_and_mv_constants.

6

Outlook

The three theorems proved here incorporate the exact SU(N ) Haar exponential-coordinate Jacobian
and Gribov-free curved-background Faddeev–Popov ghost operator directly into single-step m2 = 0
Bałaban RG analysis on 4D Z4 and D̃4 . Natural next steps include: (i) extending the block-localized
ghost factor in Theorem 4.1 to include off-block ghost determinant loops via the fast scalar ghost
WN-FRD of Theorem 3.1(3) (Jsc ≤ 46); (ii) incorporating nonlinear QΛ hard-blocking constraint
Jacobians; and (iii) combining the gauge and ghost WN-FRD hierarchies into multi-scale RG cluster
expansions across iterated b = 2 blocking scales [3, 5].

References
[1] Tadeusz Bałaban. Propagators and renormalization transformations for lattice gauge theories.
I. Communications in Mathematical Physics, 95:17–40, 1984.
[2] Tadeusz Bałaban. Renormalization group approach to lattice gauge field theories. I. generation
of effective actions in a small field approximation and a coupling constant renormalization in
four dimensions. Communications in Mathematical Physics, 109:249–301, 1987.
[3] Tadeusz Bałaban. Convergent renormalization expansions for lattice gauge theories. Communications in Mathematical Physics, 119:243–285, 1988.
[4] William Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review
D, 26:2955–2963, 1982.
[5] Jonathan Dimock. The renormalization group according to Bałaban – I. small fields. Reviews
in Mathematical Physics, 25:1330010, 2013.
[6] Lluís Eriksson. Exact covariant magnetic Bochner–Weitzenböck dominance on 4D D̃4 , κuniform coarse-block quadratic Combes–Thomas decay of the Savvidy-free Bałaban fluctuation
covariance at m2 = 0, and constructive non-Gaussian Kotecký–Preiss polymer convergence.
AIRR.SCIENCE record ARR-2026-5NZ6D0D3VB82AV3Q (cross-provider queue), 2026.
8


[7] Lluís Eriksson. Exact gauge-invariant non-Abelian curved-background Bochner–Weitzenböck
dominance on 4D Z4 and D̃4 , explicit PSD white-noise finite-range decomposition of the hardblocking m2 = 0 Bałaban covariance, and coupled finite-range Kotecký–Preiss convergence.
AIRR.SCIENCE record ARR-2026-4EB1CR1Q828SBTQ5, 2026.
[8] Ludvig D. Faddeev and Victor N. Popov. Feynman diagrams for the Yang–Mills field. Physics
Letters B, 25:29–30, 1967.
[9] Helmut Finner. A generalization of Hölder’s inequality and some probability inequalities. The
Annals of Probability, 20:1893–1901, 1992.
[10] Vladimir N. Gribov. Quantization of non-Abelian gauge theories. Nuclear Physics B, 139:1–19,
1978.
[11] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. In J. Carlson, A. Jaffe, and
A. Wiles, editors, The Millennium Prize Problems, pages 129–152. American Mathematical
Society, 2006.
[12] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103:491–498, 1986.

9
